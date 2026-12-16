---
title: "CLIP Lab Notes (2): Walking Through a Handwritten PyTorch Dual-Encoder Project"
linkTitle: "CLIP Lab (2): Engineering & Code"
description: "Writing an experiment plan before building the skeleton with AI, then breaking down model.py, dataset.py, train_batch64.py, and metrics.py—including a data-pipeline bottleneck and a TensorBoard logging pitfall."
date: 2026-12-14
draft: false
tags: [deep learning, CLIP, PyTorch, DataLoader, TensorBoard]
---

For my first relatively complete deep learning project, I did not type every boilerplate file from a blank editor. Instead, I **wrote a concrete experiment plan first, used AI to scaffold a runnable codebase, read through every core module myself to understand how it worked, and then ran the controlled experiments in the cloud**.

Going through that loop left me with a clear takeaway: AI is genuinely useful for getting off the ground fast so you can spend your time understanding the design and building a global mental model. One step, however, cannot be skipped—**before letting AI write code, lock down the exact experiment details in a plan**: which dataset to use, how validation metrics are computed, and which exact TensorBoard scalars and images to log. Once a cloud GPU run starts and takes hours per round, discovering missing metrics or broken logs is painful to fix mid-flight.

[Part 1](../clip-coco-concepts/) covered how CLIP aligns images and text. This post opens the project and walks through the four core files—model, data, training loop, and evaluation—to see what actually keeps a 118k-image run stable.

![CLIP engineering cover: data pipeline, model training with AMP and LR schedule, and R@1 retrieval evaluation](cover.png)

## Project Layout and File Roles {#project-layout}

Although `clip-coco-lab` contains around a dozen helper scripts, four core files carry the entire experiment logic:

| File | Responsibility |
| --- | --- |
| `model.py` | `DualEncoderCLIP`: loads pretrained ViT-B/32 and DistilBERT, adds linear projections, L2 normalization, similarity matrix, and symmetric contrastive loss (**154.61 M** trainable parameters) |
| `dataset.py` | Loads COCO 2017 (118,287 train images / 5,000 val images / 25,014 val captions), applies transforms, and packages batches |
| `train.py` / `train_batch64.py` | Training loop, AMP mixed precision, Warmup + Cosine LR schedule, Early Stopping, and TensorBoard logging |
| `metrics.py` | Full-gallery bidirectional `R@1 / R@5` and in-batch positive/negative cosine similarity (evaluation only, no gradients) |

## `model.py`: Core Handwritten Alignment Logic {#model-core}

Because we did not call `openai-clip` or `open_clip` for training, the handwritten alignment block in `model.py` is compact—only a few dozen lines—yet three small details matter a lot for beginners.

### Removing ViT's Classification Head {#drop-head}

`torchvision`'s `vit_b_32(weights=ViT_B_32_Weights.IMAGENET1K_V1)` ends with a 1000-class ImageNet head. We want the 768-D semantic feature before classification:

```python
image_dim = self.image_encoder.heads.head.in_features  # 768
self.image_encoder.heads = nn.Identity()
```

`nn.Identity()` passes its input through untouched, so the image encoder directly outputs `[B, 768]`. On the text side, taking `out.last_hidden_state[:, 0]` (the `[CLS]` token) from `DistilBertModel` gives the matching `[B, 768]` tensor.

### Small-Variance Projection Initialization {#proj-init}

Both encoders start from pretrained weights, whereas `image_proj` and `text_proj` (`nn.Linear(768, 512)`) start random. Initializing them carefully avoids shocking the pretrained backbones in the opening steps:

```python
nn.init.normal_(self.image_proj.weight, std=0.02)
nn.init.zeros_(self.image_proj.bias)
nn.init.normal_(self.text_proj.weight, std=0.02)
nn.init.zeros_(self.text_proj.bias)
```

Keeping initial weight variance small (`std=0.02`) and biases at zero prevents noisy gradients from propagating back and disrupting pretrained visual and language representations right out of the gate.

### Normalization, Temperature, and Symmetric Loss {#sim-and-loss}

After projecting both sides to 512 dimensions and applying `F.normalize(feats, dim=-1)`, the forward pass exponentiates and clamps `logit_scale`, then computes the symmetric loss in six lines:

```python
logit_scale = self.logit_scale.exp().clamp(max=100.0)
logits = logit_scale * image_features @ text_features.t()

n = logits.size(0)
labels = torch.arange(n, device=logits.device)
loss_i2t = F.cross_entropy(logits, labels)
loss_t2i = F.cross_entropy(logits.t(), labels)
loss = 0.5 * (loss_i2t + loss_t2i)
```

Reading the code makes the math concrete: `@` produces the `[B, B]` cosine similarity matrix, `*` scales it, and cross-entropy runs once on `logits` and once on `logits.t()` against the diagonal labels `[0, 1, ..., n-1]`.

## `dataset.py`: Caption Sampling and the Tokenization Pipeline {#dataset-pipeline}

Each COCO image normally comes with five human-written English captions. Inside `CocoCaptionsDataset.__getitem__()`, every training read picks one caption via `random.choice(sample["captions"])` so the same image sees varied wording across epochs.

Training images use `RandomResizedCrop(224, scale=(0.8, 1.0))`, random horizontal flip, and ImageNet normalization; validation uses deterministic `Resize(224) + CenterCrop(224)` so every epoch is evaluated on identical crops.

### Main-Process Tokenization Bottleneck and Fix {#tokenization-bottleneck}

While watching the first baseline run (`train.py`, `batch=256` on an RTX 3090), one timing pattern stood out: each training step took about **0.8 seconds**, yet the actual GPU forward and backward compute took only **0.24 seconds**.

Checking the code exposed why: `train.py` used `collate_captions`, which stacked image tensors in worker processes but handed raw caption strings to the main process. Every step, the main process had to copy images to GPU and run **DistilBERT tokenization for 256 sentences on CPU** while the GPU sat idle. On top of that, validation read 5,000 images one by one on the main process and re-encoded them again to render retrieval figures, stretching validation to roughly 3 minutes per epoch.

Rather than interrupting the running baseline, I kept the model, loss, augmentations, and hyperparameters identical and put the data-path fixes into `train_batch64.py` for the second run:

![Data pipeline comparison between train.py and train_batch64.py](data-pipeline-compare.png)
{caption="train_batch64.py moves DistilBERT tokenization into DataLoader workers and reuses validation image features for retrieval visuals"}

Three targeted changes did the work:

1. Added `collate_captions_tokenized` so `DataLoader` CPU workers run DistilBERT tokenization and batch padding ahead of time, while the training step transfers tensors with `pin_memory=True` and `non_blocking=True`.
2. Switched validation image reading to a multi-worker `DataLoader`.
3. Returned `image_features` and `image_tensor` directly from `evaluate_retrieval` so `log_retrieval_visuals` draws Top-5 grids and 16×16 heatmaps without re-reading disk or re-running ViT.

## `train_batch64.py`: Three Pieces That Keep Training Stable {#training-loop}

A minimal PyTorch step is five lines (`zero_grad` → forward → `backward` → `step`), yet training a 154M-parameter dual encoder smoothly for 20 epochs on a 24GB GPU depends on three supporting mechanisms.

### Mixed-Precision Training (AMP) {#amp}

Running 154M parameters at `batch 256` in full FP32 wastes memory and compute. With AMP enabled:

- **`autocast('cuda')`** runs matrix multiplications in FP16 for speed and lower VRAM, while keeping numerically sensitive ops like Softmax and cross-entropy in FP32.
- **`GradScaler`** scales up the loss before `.backward()` so small FP16 gradients do not underflow to zero, unscales them before updating weights, and skips an update automatically if overflow (`NaN`/`Inf`) occurs.

### Warmup + Cosine Learning Rate Schedule {#lr-schedule}

Using `AdamW` (`lr = 1e-4`, `weight_decay = 0.05`), the learning rate updates smoothly on every `global_step`:

- **First epoch linear warmup**: ramps from near 0 to `1e-4` while the random projection layers settle and AdamW's moment estimates stabilize.
- **Remaining 19 epochs cosine decay**: decays smoothly down to `0` so weights settle cleanly without late-stage oscillation.

![Warmup and Cosine learning rate curves in TensorBoard](tb-lr-curve.png)
{caption="Both runs finish 20 epochs; because batch 64 takes 4x as many steps per epoch as batch 256, the x-axis ends around 9.2k steps vs. 37k steps"}

### Early Stopping and a TensorBoard Logging Pitfall {#tb-pitfall}

Checkpointing and early stopping (`patience = 5`) do not watch training loss; they track the **validation average R@1** (`0.5 * (t2i R@1 + i2t R@1)`), stopping early if five consecutive epochs fail to beat the best score.

This is also where my earlier point about nailing down TensorBoard tags in the plan proved itself—we ran straight into two real logging glitches:

- **Pitfall 1**: startup tried `writer.add_graph` to export the model graph, but dynamic control flow inside `transformers` failed PyTorch's trace sanity checks and skipped graph logging.
- **Pitfall 2**: every 50 training steps, the loop logged batch similarity to `similarity/positive` and `similarity/negative` using `global_step` as the x-axis; then at the end of each epoch, validation wrote to the **exact same tags** using `epoch` (`1..20`). Mixing two x-axis scales under one tag makes TensorBoard draw horizontal zig-zags back to the left edge every epoch:

![TensorBoard zig-zag lines caused by mixing global_step and epoch under one tag](tb-sim-bug.png)
{caption="Writing thousands of global_step points and epoch 1–20 points to the same tag pulls the plotted line back to the left after every epoch"}

In future scripts, training and validation similarity belong under separate tags (such as `similarity/train_pos` vs. `similarity/val_pos`), never mixing `step` and `epoch`. Likewise, the `temperature` tag actually logs `logit_scale` (starting around `14.29` and rising) rather than the decimal temperature `0.07`, which is easy to misread if you do not check the code.

## `metrics.py`: Global Retrieval Evaluation {#metrics-judge}

One of the easiest beginner traps in contrastive learning is trusting a lower `train_loss` across different batch sizes:

- At `batch 64`, training cross-entropy picks 1 match out of **64** candidates.
- At `batch 256`, training cross-entropy picks 1 match out of **256** candidates.

Because a 64-way choice is far easier than a 256-way choice, `batch 64` naturally shows a much lower training loss without being a better retrieval model.

The fair judge sits in `metrics.py` (`retrieval_recall()`). At the end of every epoch, with the model frozen (`model.eval()` + `@torch.no_grad()`), we rank across **all 5,000 validation images and 25,014 validation captions**:

- **`text_to_image R@1 / R@5`**: given a caption, how often its true image ranks #1 or within Top-5 out of 5,000 images (random guessing is **0.02%** for R@1 and **0.10%** for R@5).
- **`image_to_text R@1 / R@5`**: given an image, how often **any one** of its five ground-truth captions lands in Top-K out of 25,014 captions.

This full-gallery ranking mirrors real search and stays completely independent of training batch size. In the final post, we move to the cloud GPUs and read what 40 total epochs of TensorBoard curves and visuals revealed: [CLIP Lab Notes (3): Cloud Training and TensorBoard Review](../clip-coco-experiments/).
