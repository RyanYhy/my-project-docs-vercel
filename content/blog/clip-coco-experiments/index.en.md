---
title: "CLIP Lab Notes (3): Cloud Training and TensorBoard Review"
linkTitle: "CLIP Lab (3): Experiments & Review"
description: "Training two 20-epoch COCO contrastive runs on rented RTX 3090 and 4090 GPUs, comparing batch 256 vs. batch 64 through TensorBoard curves, 16x16 heatmaps, and Top-5 retrieval grids."
date: 2026-12-16
draft: false
tags: [deep learning, CLIP, TensorBoard, experiment review, COCO]
---

After finishing two full 20-epoch CLIP contrastive runs on MS COCO, the most counterintuitive result jumped straight out of the numbers: **`batch 64` pushed training loss down to `0.1552`—less than half of `batch 256`'s `0.3673`—yet on the 5,000-image validation gallery, `batch 256` beat `batch 64` by 4.4 percentage points in average R@1 (31.16% vs. 26.73%).**

That contrast is one of the easiest traps for newcomers in contrastive learning. With [the concepts](../clip-coco-concepts/) and [the PyTorch codebase](../clip-coco-code/) out of the way, this post lays out the cloud GPU bill, full milestone numbers, and TensorBoard screenshots to show how the model went from random guessing to actually matching images and captions.

![CLIP experiments and review cover: cloud GPU, batch 256 vs 64 curve comparison, and retrieval review](cover.png)

## Cloud GPUs and the 14-Yuan Bill {#cloud-setup}

My laptop has an RTX 4050 (6GB), and neither of my other machines has a 12GB+ NVIDIA GPU. Rather than shrinking COCO into a tiny toy subset just to fit local VRAM, I set a budget under 50 yuan and rented hourly GPUs on AutoDL.

Running both full 20-epoch trainings **cost only 14 yuan in total**, well below budget:

- **Round 1 baseline (`batch 256`)**: on December 12 I rented a 24GB **RTX 3090** and ran `train.py`. Peak VRAM for the main training process was around **12.3 GB** (far from filling 24GB), and 20 epochs took roughly **3.8 hours** (13,628 seconds). One tiny early scare: seeing the workspace placed under `/root/autodl-tmp` made me worry data would vanish on shutdown, until I checked and found it is the faster data disk—persisted across power-offs, just excluded from saved images.
- **Round 2 comparison (`batch 64`)**: on December 13 the 3090 was out of stock, so I rented a 24GB **RTX 4090** and ran `train_batch64.py` with the optimized data path. Twenty epochs took roughly **2.6 hours** (9,395 seconds).

One strict control-variable boundary applies here: **because the two runs used different GPUs (3090 vs. 4090) and different data-loading code, training wall time and GPU utilization cannot be compared across runs.** Only the aligned **validation contrastive loss** and **5,000-image global R@1 / R@5** serve as model comparisons.

## Key Numbers From Both Runs {#results-table}

Before epoch 1, both scripts evaluated the untrained projection heads on the validation set and produced identical numbers: `val_loss = 5.6488`, `t2i R@1 = 0.02%`, `i2t R@1 = 0.06%`—right on top of the 1-in-5,000 random baseline (0.02%), confirming both rounds started from the exact same pretrained encoders and fresh projections.

After 20 full epochs (neither run triggered `patience = 5` early stopping), here is the direct head-to-head comparison:

| Metric | baseline (batch 256) | batch64 (batch 64) |
| --- | ---: | ---: |
| Best average R@1 | **31.16%** (E19) | **26.73%** (E20) |
| Best-epoch `val_loss` | **1.1021** | 1.2146 |
| `t2i R@1 / R@5` | **26.73% / 56.34%** | 22.84% / 50.44% |
| `i2t R@1 / R@5` | **35.60% / 65.82%** | 30.62% / 58.76% |
| Best-epoch `train_loss` | 0.3705 | 0.1552 |

And here is how `baseline` climbed across the 20 epochs (`batch 64` followed the same shape, consistently a notch lower):

| Epoch | `val_loss` | `t2i R@1` | `i2t R@1` | Avg R@1 |
| --- | ---: | ---: | ---: | ---: |
| Pretrain | 5.6488 | 0.02% | 0.06% | 0.04% |
| E01 | 1.7944 | 10.75% | 14.20% | 12.48% |
| E05 | 1.3167 | 19.80% | 25.92% | 22.86% |
| E10 | 1.1781 | 23.29% | 31.60% | 27.44% |
| E15 | 1.1265 | 25.65% | 34.58% | 30.12% |
| E19 (best) | 1.1021 | 26.73% | 35.60% | **31.16%** |

Honestly, watching **Epoch 01** print out was the most exciting moment of the whole project—just 11 minutes in, `t2i R@1` jumped straight from 0.02% random guessing to **10.75%**, and `i2t R@1` hit **14.20%**! Refreshing the log after almost every epoch after that showed steady gains. Reading textbooks and papers had always kept backprop and contrastive loss behind a veil; seeing a model I actually trained align photos and captions epoch by epoch finally clicked all those scattered concepts together.

## TensorBoard Curves and the Batch-Size Comparison {#tb-curves}

When a training run takes three or four hours, waiting blindly for a final terminal printout is not enough. Learning to actually use TensorBoard was one of the biggest wins of this lab—it lets you keep an eye on three things at once: **convergence and overfitting** (whether `loss/train` and `loss/val` drop together or diverge), **real task quality** (validation retrieval curves, heatmaps, and concrete search grids), and **hardware bottlenecks** (`gpu/utilization`, `time/data`, and `time/compute`, which exposed the main-process CPU tokenization stall).

One detail I wondered about: TensorBoard's GRAPHS tab normally displays the model architecture graph, yet it was missing here. Checking the startup log showed the code did not forget it—both `train.py` and `train_batch64.py` called `writer.add_graph()`, **but graph tracing failed at startup and was skipped** (`Tracing failed sanity checks! Graphs differed across invocations`). Under the hood, `add_graph` uses `torch.jit.trace` to run two forward passes and compare them; combining ViT and DistilBERT—which contain tensor-to-Python-boolean dynamic checks in masks/attention plus training-mode dropout—produced slightly different traced graphs, tripping PyTorch's sanity check so our `try/except` skipped it cleanly.

Loading both runs together in TensorBoard makes the comparison far clearer than tables alone.

### Training vs. Validation Loss Reversal {#loss-paradox}

![Training loss and validation loss comparison in TensorBoard](tb-loss-train-val.png)
{caption="On the left (loss/train), blue (batch 64) sits well below orange (batch 256); on the right (loss/val), the positions flip and orange stays clearly lower"}

Looking only at `loss/train` on the left, `batch 64` (blue) drops to 0.155 and looks much better than `batch 256` (orange, 0.367). Glance right at `loss/val`—evaluated identically on a fixed 256-pair validation batch for both runs—and **orange beats blue from start to finish**.

Two reasons from Part 1 explain the flip:

1. **Different loss scales**: training cross-entropy solves a 64-way choice at `batch 64` vs. a 256-way choice at `batch 256`. With a quarter as many distractors, achieving a lower numerical loss is much easier and does not mean stronger representations.
2. **In-batch negatives**: contrastive learning sharpens boundaries by pushing wrong pairs apart. At `batch 256`, every image competes against **255 negatives** per step, compared with only **63** at `batch 64`. Fewer negatives let the model take shortcuts that break down on a 5,000-image gallery.

### Four Bidirectional Retrieval Curves {#retrieval-curves}

![Four validation retrieval curves in TensorBoard](tb-retrieval-curves.png)
{caption="Across both image-to-text (top) and text-to-image (bottom), and both R@1 (left) and R@5 (right), orange baseline (batch 256) leads blue (batch 64) in every epoch"}

The four retrieval curves leave zero ambiguity: across all 20 epochs, `batch 256` leads `batch 64` in every direction and cutoff. You can also see that **image-to-text (i2t) always scores higher than text-to-image (t2i)**—each COCO image has five ground-truth captions, so hitting any one of them counts for i2t, whereas t2i has to retrieve one exact image out of 5,000.

## TensorBoard Image Panels {#tb-images}

If curves still feel abstract, TensorBoard's Images tab makes the alignment progress immediately visual.

### 16×16 Similarity Heatmap {#heatmap}

At each epoch, the script takes the first 16 validation images and their first captions, computes the `16 × 16` cosine similarity matrix, and min-max normalizes it to grayscale (brighter = higher relative similarity, darker = lower):

![16x16 similarity heatmap comparison between Epoch 1 and Epoch 20](tb-heatmap-compare.png)
{caption="Both matrices are from baseline. After 1 epoch a coarse diagonal already appears; by Epoch 20 the diagonal sharpens and off-diagonal mismatches darken noticeably"}

Because Epoch 1 has already swept 118,000 images, a bright diagonal already emerges early, though plenty of grayish false positives linger off the diagonal. By Epoch 20, the main diagonal stands out more crisply while the off-diagonal background darkens—visual proof that true pairs moved closer as mismatches were pushed apart.

### Top-5 Retrieval Examples {#retrieval-grid}

Even more telling is the retrieval grid below. It fixes the first 8 validation captions (5 descriptions of the same dining/living room, followed by 3 descriptions of a close-up brown bear). The leftmost column shows the **ground-truth image (GT)**, and the 5 columns to the right show the model's **Top-5 picks** out of all 5,000 validation images, with a bright green strip along the top edge whenever an exact GT hits:

![Top-5 retrieval grid comparison between Epoch 1 and Epoch 20](tb-queries-compare.png)
{caption="Leftmost column: ground-truth image (GT). Right 5 columns: Top-5 retrieved from 5,000 validation images; a green top border marks an exact GT hit"}

Side by side, the jump in precision is obvious:

- **Epoch 1 (left)**: the model already grasps coarse categories—room queries pull indoor rooms and bear queries pull bears—yet **not a single row shows a green bar**, meaning it cannot yet tell which specific bear or room matches the exact caption.
- **Epoch 20 (right)**: green bars show up repeatedly. Row 2 hits GT in Top-5, rows 6 and 7 hit GT at Top-3 and Top-4, and the bottom bear query lands the exact GT right at **Top-1**.

## Scope Boundaries and Reflections {#boundaries}

Wrapping up, two clear boundaries keep the results in perspective:

- **Dataset scale**: 118k COCO images is orders of magnitude smaller than OpenAI CLIP's 400M image-text pairs. This experiment validates dual-encoder contrastive learning and the in-batch negative effect, without expecting original-CLIP zero-shot numbers.
- **System metrics are for self-diagnosis only**: TensorBoard also logged `gpu/utilization`, `time/data`, and `time/compute`, which helped catch the CPU tokenization bottleneck—but since hardware and data code changed between rounds, those curves only answer “is data feeding the GPU,” never “which model is faster.”

One last honest reflection: spending December 10 to 16 away from blogging all went into this experiment. Looking back, learning really works best when anchored to a concrete deliverable—having a firm course deadline forced me to pull together the concepts, codebase, cloud GPUs, and debugging in one stretch, whereas reading casually at my own pace might have dragged out forever before I ever finished training a full neural network.
