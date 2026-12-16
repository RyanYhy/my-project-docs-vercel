---
title: "CLIP Lab Notes (1): How CLIP Teaches Images and Text to Recognize Each Other"
linkTitle: "CLIP Lab (1): Motivation & Concepts"
description: "Why I picked COCO image-text contrastive learning for my first full PyTorch deep learning experiment, and how dual encoders, projection alignment, and symmetric contrastive loss actually work."
date: 2026-12-11
draft: false
tags: [deep learning, CLIP, PyTorch, multimodal, study notes]
---

A recent course assignment asked for a PyTorch deep learning experiment using `DataLoader` and TensorBoard monitoring. Rather than running another standard fixed-category image classifier, I chose to build a **CLIP-style image-text contrastive learning model** on **MS COCO Captions** (118,000 real images and nearly 600,000 English captions). The reason was straightforward: CLIP shows up constantly when I read VLN (Vision-and-Language Navigation) papers, and seeing the name everywhere without having trained one left a gap. With a course deadline pushing me, this felt like the right chance to actually get a core piece of modern multimodal learning running end to end.

Whether you have only heard a few deep learning buzzwords, or you know a bit of theory and want to run your first real project, this post skips heavy derivations and focuses on one question: **CLIP is not doing classification—how does it teach images and text to recognize each other?**

![CLIP dual-encoder cover: image and text aligned through contrastive learning](cover.png)

## Why Move Beyond Image Classification {#why-clip}

A traditional image classifier works like a fixed multiple-choice quiz. Its final classification head outputs a preset list of categories (cats, dogs, cars, and so on). The moment you want it to recognize a new concept it never saw during training, you have to label new data, change the head, and retrain.

CLIP takes a different approach: **instead of hard-coding class IDs, it maps images and text into the same vector space and measures how close they land.**

Picture that vector space as a high-dimensional map. After training, a photo of a brown bear's face lands right next to the sentence “a close up of a brown bear's face,” and far away from “a bright dining room with a wooden table.”

That unlocks two capabilities a fixed classifier head cannot offer:

- **Bidirectional retrieval**: search an image gallery with a text description, or find the best-fitting caption for a photo.
- **Zero-shot classification**: turn class names into short prompts (like `a photo of a dog`) and pick whichever text lands closest to the image.

Conceptually, that connects closely to VLN—where a robot has to match natural-language instructions to what its camera sees—though this course experiment focuses strictly on image-text alignment, not navigation or image generation.

## Why Not Train From Scratch: Pretraining and Fine-Tuning {#pretrain-finetune}

Initializing every weight randomly and training from scratch forces the model to learn edges, textures, objects, and English grammar all at once. On roughly 118k images, training from zero barely gets off the ground.

A far more practical path is starting from **pretrained models**:

- **Image encoder (`ViT-B/32`)**: initialized with ImageNet weights, so it already knows how to extract visual features.
- **Text encoder (`DistilBERT`)**: initialized with Hugging Face's `distilbert-base-uncased` weights—a 6-layer distilled version of BERT that already understands English semantics.

Neither encoder is frozen in this experiment. Both keep updating through backpropagation on the COCO task, which is **fine-tuning**. Fine-tuning does not erase what the models already know; it adapts their existing visual and language representations toward image-text matching—though an overly aggressive learning rate can still disrupt pretrained features, which is why the next post looks closely at how to protect them.

## How the Dual Encoders Read Images and Text {#dual-encoders}

Here is the full forward data flow of `DualEncoderCLIP` in one diagram so every component below has a clear place:

![DualEncoderCLIP forward data flow and symmetric contrastive loss](clip-architecture.png)
{caption="Images and text pass through separate Transformers to produce 768-D features, enter a shared 512-D space via handwritten linear projections and L2 normalization, and train with symmetric contrastive loss over an N×N matrix"}

Even though the two sides handle completely different modalities, both rely on the **Transformer** architecture. Leaving detailed formulas aside, each Transformer layer does two main things:

1. **Multi-Head Self-Attention**: splits the input into a sequence of tokens. Each token produces Query (Q), Key (K), and Value (V) vectors to score how much attention to pay to every other token. Both encoders here use 12 attention heads (64 dimensions per head, 768 total), letting the model examine relationships from 12 learned perspectives in parallel.
2. **Feed-Forward MLP (`768 → 3072 → 768` with GELU)**: attention mixes information across tokens, while the MLP transforms each token's combined representation nonlinearly. Residual connections (helping gradients flow) and LayerNorm (keeping values stable) wrap around both blocks.

With those two pieces in mind, seeing how images and text enter their respective Transformers is straightforward.

### Image Tower: How ViT Turns a Photo Into a “Sentence” {#vit-tower}

A Transformer expects a sequence of tokens, so how do you feed in a `224×224` RGB photo? `ViT-B/32` slices it into squares (**Patch Embedding**):

- Divide the `224×224` image into `32×32` patches: `7 × 7 = 49` patches per image.
- Run a convolution with kernel size `32×32`, stride `32`, and `768` output channels across the image. Each patch becomes a 768-dimensional vector, and the same 768 filters are shared across all 49 positions.
- Flattening and transposing reshapes `[B, 3, 224, 224]` into `[B, 49, 768]`—to a Transformer, that looks identical to a 49-word sentence.

Two additions complete the input:

- **`[CLS]` token**: a learnable placeholder prepended to the 49 patches, turning the sequence into `[B, 50, 768]`. It does not belong to any single image region; across 12 layers of self-attention it gathers a global summary of the whole picture.
- **Positional embeddings**: a learnable `[1, 50, 768]` tensor added element-wise to the tokens. Addition injects spatial order (“top-left vs. bottom-right”) without expanding the 768-D width.

After 12 Encoder layers, we strip off the ImageNet 1000-class head and take the final `[CLS]` vector of shape `[B, 768]` as the image representation.

### Text Tower: How DistilBERT Compresses a Sentence Into One Vector {#text-tower}

The text branch mirrors the same pattern:

1. **WordPiece tokenization**: splits an English caption (such as `A dog is running.`) into subword tokens wrapped with `[CLS]` and `[SEP]`, then maps them to vocabulary IDs.
2. **Token + positional embeddings**: converts each ID to a 768-D vector and adds positional embeddings—crucial for language, since “A dog bites a man.” and “A man bites a dog.” share the exact same words in opposite order.
3. **6 Transformer layers + `[CLS]`**: after 6 layers of contextual mixing, taking position 0 (`[CLS]`) yields a `[B, 768]` vector for the whole sentence.

At this point, both 49 image patches and variable-length captions have become matching `[B, 768]` tensors.

## Why Two 768-D Vectors Cannot Be Compared Directly {#projection-norm}

Since both towers output 768 dimensions, why not take their dot product right away? Because their coordinate systems have nothing in common.

ViT's 768 dimensions grew out of ImageNet classification; DistilBERT's grew out of English books and Wikipedia. Having the same length is pure coincidence—multiplying them directly makes no more sense than multiplying temperatures by prices.

Instead of calling an off-the-shelf `openai-clip` package, we write the alignment layers ourselves in three steps:

1. **Two learnable linear projections**: `image_proj` and `text_proj` map each 768-D vector into a shared 512-D space, giving both sides room to rotate and align into one semantic coordinate system.
2. **L2 normalization (`F.normalize(feats, dim=-1)`)**: rescales every 512-D vector to unit Euclidean length, placing all images and captions on the same unit hypersphere. That removes magnitude noise so only semantic direction matters, and makes the **dot product equal to cosine similarity**—so an entire batch of pairs computes in one matrix multiplication.
3. **Learnable temperature (`logit_scale`)**: cosine similarity sits inside `[-1, 1]`, which is too narrow for Softmax to separate clearly. CLIP multiplies scores by `1 / temperature` (initialized around `1 / 0.07 ≈ 14.29`). Storing the parameter in log space (`log(1 / 0.07)`) and taking `exp().clamp(max=100.0)` during the forward pass guarantees the scale stays strictly positive so training can never flip signs and collapse.

## How Contrastive Loss Teaches Matching {#contrastive-loss}

Suppose a training batch holds `N = 64` paired images and captions. Multiplying the `[64, 512]` image features by the transposed `[512, 64]` text features and scaling by `logit_scale` yields a `64 × 64` score table:

```text
logits = logit_scale * image_features @ text_features.t()   # shape [64, 64]
```

Everything contrastive learning does lives in that table (shown below with 4 pairs):

![4x4 CLIP contrastive similarity matrix illustration](contrastive-matrix.png)
{caption="Diagonal entries are true image-text pairs (positives) pushed higher; off-diagonal entries are automatic negatives from the rest of the batch pushed lower"}

- **The 64 diagonal entries**: image `i` paired with caption `i`—these are the **positives**, whose scores we want to push up.
- **The remaining `64 × 63` off-diagonal entries**: image `i` paired with the other 63 captions in the batch—automatic **in-batch negatives** that require zero extra labeling, whose scores we want to push down.

We train on this matrix with **Symmetric Contrastive Loss (InfoNCE)**—simply two cross-entropy losses averaged together:

- **Image-to-Text**: read the matrix row by row; each row is a 64-way choice whose right answer sits on the diagonal (`labels = [0, 1, ..., N-1]`).
- **Text-to-Image**: transpose the matrix (`logits.t()`) and read column by column; each caption faces the same 64-way choice with the same diagonal labels.
- **Average both directions**: `loss = 0.5 * (loss_i2t + loss_t2i)`. One transpose doubles the supervision signal and constrains both encoders symmetrically.

Notice an immediate consequence: **larger batches give every image more negatives per step** (255 negatives at `batch 256` vs. 63 at `batch 64`). That exact trade-off is what the two cloud training runs in Part 3 test directly.

With the concepts clear, the next post dives into the codebase and walks through the engineering pieces needed to train smoothly on 118k COCO images: [CLIP Lab Notes (2): Walking Through a Handwritten PyTorch Dual-Encoder Project](../clip-coco-code/).
