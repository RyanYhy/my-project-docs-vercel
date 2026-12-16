---
title: "CLIP 实验笔记（二）：手写 PyTorch 双塔工程拆解"
linkTitle: "CLIP 实验（二）：工程与代码"
description: "先写清实验 plan 再借 AI 搭起工程骨架，逐个拆解 model.py、dataset.py、train_batch64.py 和 metrics.py 里的核心设计、数据管线优化与 TensorBoard 踩坑。"
date: 2026-12-14
draft: false
tags: [深度学习, CLIP, PyTorch, DataLoader, TensorBoard]
---

第一次动手做一个相对完整的深度学习实验，我并没有从空白 `.py` 文件一行行硬敲，而是 **先写好一份完整的实验 plan，再借 AI 搭出可运行的工程骨架，最后自己逐个文件通读拆解核心模块，再上云跑完对照**。

跑完这一圈后我有一个挺深的体会：现在完全可以借助 AI 快速上手，把宝贵的时间花在理解里面的设计、看懂每一步到底做了什么、建立全局概念上。但有一个前提绝对不能省——**让 AI 写代码之前，必须先通过 plan 把实验细节定死**：用什么数据集、验证指标怎么算、TensorBoard 具体要记哪些曲线。因为实验一旦租上云卡跑起来，动辄几个小时，中途再发现缺指标或记错了日志，改起来非常痛苦。

上一篇 [选题与原理](/blog/clip-coco-concepts/) 讲完了 CLIP 双塔怎么工作，这一篇直接进工程代码，按“模型 → 数据 → 训练循环 → 评测裁判”四个文件，拆清楚把这套实验真正跑稳需要解决哪些问题。

![PyTorch 双塔训练流水线：DataLoader 并行预处理、AMP 混合精度、学习率调度与 R@1 检索评测](cover.png)

## 工程结构与文件分工 {#project-layout}

整套 `clip-coco-lab` 工程虽然有十来个脚本，但真正决定实验逻辑的只有四个核心文件：

| 文件 | 负责的事情 |
| --- | --- |
| `model.py` | `DualEncoderCLIP`：加载预训练 ViT-B/32 和 DistilBERT，手写投影、L2 归一化、相似度矩阵与对称对比损失（可训练参数共 **154.61 M**） |
| `dataset.py` | 读取 COCO 2017（118,287 张训练图 / 5,000 张验证图 / 25,014 条验证描述），处理图像增强与 Batch 打包分词 |
| `train.py` / `train_batch64.py` | 训练循环、AMP 混合精度、Warmup + Cosine 学习率调度、Early Stopping 和 TensorBoard 日志写入 |
| `metrics.py` | 计算全量验证集上的双向 `R@1 / R@5` 和 batch 内正负样本平均相似度（只评估，不参与反向传播） |

## `model.py`：核心手写逻辑 {#model-core}

按实验要求，不能直接调用 `openai-clip` 或 `open_clip` 完成训练。拆开 `model.py` 会发现，真正手写的对齐逻辑非常紧凑，但有三个新手容易忽略的细节：

### 拆掉 ViT 分类头 {#drop-head}

`torchvision` 提供的 `vit_b_32(weights=ViT_B_32_Weights.IMAGENET1K_V1)` 默认最后带一个 1000 类的 ImageNet 分类头。我们不要分类结果，要的是分类前那份 768 维语义特征：

```python
image_dim = self.image_encoder.heads.head.in_features  # 768
self.image_encoder.heads = nn.Identity()
```

`nn.Identity()` 是一个恒等映射层——输入什么就原样输出什么。替换掉 `heads` 之后，图像塔前向传播就直接吐出 `[B, 768]`。文本塔那边更直接，拿 `DistilBertModel` 输出的 `last_hidden_state[:, 0]`（也就是 `[CLS]` 位置）同样得到 `[B, 768]`。

### 投影层小方差初始化 {#proj-init}

两个主干网络已经预训练好了，而我们手写的 `image_proj` 和 `text_proj`（都是 `nn.Linear(768, 512)`）是刚新建的随机层。代码里专门加了一段初始化：

```python
nn.init.normal_(self.image_proj.weight, std=0.02)
nn.init.zeros_(self.image_proj.bias)
nn.init.normal_(self.text_proj.weight, std=0.02)
nn.init.zeros_(self.text_proj.bias)
```

把权重标准差压到 `0.02`、偏置归零，是为了防止训练最开始的几个 step 里，随机投影层产生过大的梯度波动，反向传回去把原本已经练好的 ViT 和 DistilBERT 主干权重冲散。

### 归一化、温度与对称损失 {#sim-and-loss}

前向传播把两端投影后各做一次 `F.normalize(feats, dim=-1)`，再把可学习参数 `logit_scale` 取指数并限制上限：

```python
logit_scale = self.logit_scale.exp().clamp(max=100.0)
logits = logit_scale * image_features @ text_features.t()

n = logits.size(0)
labels = torch.arange(n, device=logits.device)
loss_i2t = F.cross_entropy(logits, labels)
loss_t2i = F.cross_entropy(logits.t(), labels)
loss = 0.5 * (loss_i2t + loss_t2i)
```

看代码比看公式直观得多：`@` 做矩阵乘法算出 `[B, B]` 余弦相似度矩阵，`*` 乘上缩放系数；接着对 `logits` 和转置后的 `logits.t()` 各算一次交叉熵，标签都是 `[0, 1, ..., n-1]`（主对角线），取平均就是完整的对称对比损失。

## `dataset.py`：数据抽样与分词管线 {#dataset-pipeline}

COCO Captions 的特点是每张图通常配了 5 条不同人写的英文描述。在 `CocoCaptionsDataset.__getitem__()` 里，每次读取一张训练图时，会用 `random.choice(sample["captions"])` 随机抽其中一条描述——同一个物体在不同 epoch 里会配到不同措辞，天然增加了文本侧的多样性。

图像增强这边，训练集走 `RandomResizedCrop(224, scale=(0.8, 1.0))` + 随机水平翻转 + ImageNet 均值方差归一化；验证集则固定成 `Resize(224) + CenterCrop(224)`，保证每轮评估尺度一致。

### 主进程分词瓶颈与优化 {#tokenization-bottleneck}

第一轮在 3090 上跑 `train.py`（`batch=256`）时，我盯日志发现一个挺有意思的现象：一个训练 step 总共要约 **0.8 秒**，但真正的 GPU 前向加反向计算只花了 **0.24 秒**。

顺着代码一查，原因很清楚：`train.py` 里的 `collate_captions` 只把图片堆成张量，把 256 条英文描述原封不动以字符串列表交给主进程；主进程拿到 batch 后，先拷图片到显存，再在 **CPU 主进程里现给 256 条句子做 DistilBERT 分词**，这期间 GPU 就只能干等。另外每轮结束跑验证检索时，验证集的 5,000 张图也是主进程一张张读，画检索样例图时还要再重新编码一遍，整段验证要拖到约 3 分钟。

当时 baseline 正在跑，为了不打断训练，我把优化单独放进了第二轮的 `train_batch64.py`（模型、损失、超参、增强全部保持一致，只改数据路径）：

![数据管线演进：train.py 与 train_batch64.py 对比](data-pipeline-compare.png)
{caption="train_batch64.py 把 DistilBERT 分词下沉到 DataLoader worker 并行执行，并复用验证阶段算好的图像特征画检索图"}

核心改动有三处：

1. 新增 `collate_captions_tokenized`：直接在 `DataLoader` 的多进程 worker（CPU）里完成 DistilBERT 分词与 padding，张量留在 CPU，训练步直接配合 `pin_memory=True` 和 `non_blocking=True` 搬进显存。
2. 验证集改用多进程 `DataLoader` 读图再送 GPU 批量编码。
3. `evaluate_retrieval` 把编码好的 `image_features` 和像素张量一并返回，后面的 `log_retrieval_visuals` 直接拿来画 Top-5 检索图和 16×16 热力图，不再重复读盘和前向计算。

## `train_batch64.py`：训练稳定三件套 {#training-loop}

一个标准的 PyTorch 训练步只有五句：`zero_grad` → 前向算 loss → `backward` → `step`。但要把 1.54 亿参数的双塔在 24GB 显存上又快又稳地训完 20 轮，还得靠下面三个工程组件托底。

### 混合精度训练（AMP） {#amp}

单卡跑 154M 参数加 `batch 256`，全用 FP32 既占显存又慢。开启 AMP 后，两样工具分工配合：

- **`autocast('cuda')`**：前向传播时自动把矩阵乘法这类不怕小误差的运算切到 FP16 提速省显存，而把 Softmax、交叉熵这类对数值敏感的运算保留在 FP32。
- **`GradScaler`**：FP16 表达范围窄，反向传播时很小的梯度容易直接下溢变成 0。`scaler.scale(loss).backward()` 先把 Loss 放大再算梯度，更新权重前再还原回真实大小；如果某一步真的出现溢出（NaN / Inf），`scaler.step(optimizer)` 会自动跳过这次更新并调小下次缩放倍数。

### Warmup + Cosine 学习率 {#lr-schedule}

优化器用 `AdamW`（`lr = 1e-4`，`weight_decay = 0.05`），学习率不是整个 epoch 死守一个数，而是每个 batch（按 `global_step`）平滑更新：

- **前 1 个 epoch 线性 Warmup**：学习率从接近 0 慢慢爬到 `1e-4`。此时投影层还是随机的、AdamW 内部的一阶/二阶矩统计量也还没稳，先用小步子试探，避免冲坏预训练主干。
- **剩余 19 个 epoch 余弦下降到 0**：前期步子大加速收敛，后期平滑缩小，让参数稳稳落进谷底。

![TensorBoard 中的 Warmup + Cosine 学习率调度曲线](tb-lr-curve.png)
{caption="两轮都跑满 20 个 epoch，因为 batch 64 每轮的迭代步数是 batch 256 的 4 倍，所以横坐标分别在约 9.2k 步和 37k 步平滑降到 0"}

### Early Stopping 与日志踩坑 {#tb-pitfall}

模型保存和早停（`patience = 5`）不看训练 Loss，而是看每轮验证集上 **两个方向 R@1 的平均值**：`0.5 * (t2i R@1 + i2t R@1)`，只要连续 5 轮不创新高就提前停。

说到这里，正好印证我开头那句“跑起来前一定要把 TensorBoard 指标定细”——这次我们自己就真踩了一个日志坑：

- **坑一**：启动时代码尝试调用 `writer.add_graph` 导出模型计算图，但因为 `transformers` 里的动态控制流导致 PyTorch Tracing 校验失败，直接跳过没画成。
- **坑二**：训练循环里每隔 50 个 `global_step` 往 `similarity/positive` 和 `similarity/negative` 写一次 batch 内相似度；结果每个 epoch 结束后，验证阶段又往 **完全相同的两个标签** 里按 `epoch`（`1..20`）写了一次。两个不同尺度的横坐标混在同一个 tag 里，TensorBoard 按时间顺序连线，直接把图画成了来回横穿的折线：

![混写 global_step 与 epoch 导致的 TensorBoard 折线回折](tb-sim-bug.png)
{caption="同一个 tag 下同时写入了上万步的 global_step 和 1–20 的 epoch，导致每跑完一轮折线就被拉回最左侧"}

以后再写训练脚本，训练和验证的相似度标签一定要拆开（例如 `similarity/train_pos` 与 `similarity/val_pos`），而且不要把 `step` 和 `epoch` 塞进同一个 tag。像 `temperature` 这个标签也同理——代码里实际记录的是放大倍数 `logit_scale`（约 `14.29` 往上走），而不是真正的小数温度 `0.07`，看图时如果忘了对应代码很容易读反。

## `metrics.py`：全局检索评测 {#metrics-judge}

新手最容易踩的一个认知坑，是盯着终端里的 `train_loss` 越降越低就以为模型越练越好。在对比学习里，**`train_loss` 绝对不能拿来跨 batch 比较**：

- `batch 64` 的训练损失是在 64 个样本里找 1 个正例（64 选 1）；
- `batch 256` 的训练损失是在 256 个样本里找 1 个正例（256 选 1）。

题目难度都不一样，64 选 1 天然更容易把交叉熵压低，所以 `batch 64` 的 `train_loss` 看着低一大截，根本不代表它比 `batch 256` 强。

真正公平的裁判写在 `metrics.py` 的 `retrieval_recall()` 里：**每轮结束，把模型冻住（`model.eval()` + `@torch.no_grad()`），拿全部 5,000 张验证图和 25,014 条验证描述做全局排序**，算四个检索召回率：

- **`text_to_image R@1 / R@5`**：拿一句描述去 5,000 张图里搜，正确原图排在第 1 名 / 前 5 名的比例。随机瞎猜的话，5,000 选 1 的 R@1 只有 **0.02%**，R@5 只有 **0.10%**。
- **`image_to_text R@1 / R@5`**：拿一张图去 25,014 条描述里搜。因为 COCO 一张图有 5 条人工描述，只要前 K 名里包含 **任意一条** 属于这张图的描述，就算命中。

这套全局排序既贴近真实搜索引擎的体验，也完全不受训练 batch 大小的影响。下一篇就正式上云，看看花 14 元租 3090 和 4090 跑完 40 个 epoch 之后，这组全局指标和 TensorBoard 图像给出了什么结果：[CLIP 实验笔记（三）：云端实训与 TensorBoard 复盘](/blog/clip-coco-experiments/)。
