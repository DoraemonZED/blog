---
title: "第 37 课：混合精度、梯度累积与显存预算"
date: "2026-12-30"
updatedAt: "2026-12-30T03:37:21Z"
author: "Admin"
summary: "MiniMind 大模型训练系列第 37 课 · 从零预训练：混合精度、梯度累积与显存预算。涵盖原理、源码或代码实践及知识检查。"
tags: "MiniMind,大模型训练,PyTorch,从零预训练"
---

# 第 37 课：混合精度、梯度累积与显存预算

**第四阶段：从零预训练 · 37/63**

## 本课目标

理解 FP32、FP16、BF16 及如何在有限显存上训练。

![FP16 AMP 梯度处理顺序](./p37-amp-cycle.svg)

## 一、为什么模型可以加载却不一定能训练

第19课的模型约30M参数。若只保存 FP32 权重，约30,025,216×4 字节≈114.5 MiB。但真正训练还需要梯度、AdamW 的一阶和二阶状态、前向激活、临时矩阵、框架与 CUDA 分配器空间。即便权重本身放得下，训练仍可能 OOM。

在典型全部 FP32 的 AdamW 情形，仅参数、梯度、两个动量就粗略需要16字节/参数，大约458 MiB。不含激活、工作区和可能另存的 master weights。激活通常随 batch、序列长度、层数变化，普通注意力分数还随长度平方增长。

## 二、FP32、FP16、BF16 的差别

| 类型 | 总位宽 | 指数位 | 尾数位（不含隐含位） | 特点 |
|---|---:|---:|---:|---|
| FP32 | 32 | 8 | 23 | 精度较高 |
| FP16 | 16 | 5 | 10 | 表示范围较窄 |
| BF16 | 16 | 8 | 7 | 范围接近 FP32，精度更粗 |

FP16 的最大有限值为65504。两个较大激活相乘容易上溢；很小的梯度也可能下溢。BF16 保留8位指数，因此通常更不容易溢出，但同一区间刻度更粗。不能笼统说 BF16 在所有运算上更精确。

```python
import torch
for dtype in [torch.float32,torch.float16,torch.bfloat16]:
    info = torch.finfo(dtype)
    print(dtype,"max:",info.max,"eps:",info.eps,"tiny:",info.tiny)
    print(torch.tensor([1.0,1.0001,1e-8,1e5],dtype=dtype))
```

这一实验可在CPU运行。你会看到同一个数学值，因格式不同得到不同的存储值。

## 三、AMP（Automatic Mixed Precision）是什么

自动混合精度不会把所有运算强制改成某种 dtype。它根据操作类型，选择适合的低精度或保留较高精度。矩阵乘通常适合低精度加速，而归一化、Loss 等操作需要关注数值稳定性。FP16 训练通常配合 gradient scaling，先放大 Loss，使很小的梯度在反向传播中不容易下溢，然后在参数更新前恢复正确的梯度尺度。如果发现 inf/NaN，scaler 可以跳过不安全更新并调整 scale。

PyTorch [AMP 官方说明](https://pytorch.org/docs/stable/amp.html)。版本不同，GradScaler 构造签名可能变化；以下按常见 torch.amp API 编写。

```python
import torch
from torch import nn
device = "cuda" if torch.cuda.is_available() else "cpu"
# 在不支持 BF16 的显卡上选择 FP16；CPU 回退 FP32
amp = device=="cuda"
dtype = torch.bfloat16 if amp and torch.cuda.is_bf16_supported() else torch.float16
fp16 = amp and dtype==torch.float16

model=nn.Sequential(nn.Linear(8,32),nn.SiLU(),nn.Linear(32,2)).to(device)
optimizer=torch.optim.AdamW(model.parameters(),lr=1e-3)
scaler=torch.amp.GradScaler("cuda", enabled=fp16)
optimizer.zero_grad(set_to_none=True)
x=torch.randn(4,8,device=device)
y=torch.tensor([0,1,0,1],device=device)
with torch.autocast(device_type=device,dtype=dtype,enabled=amp):
    logits=model(x)
    loss=nn.functional.cross_entropy(logits,y)
scaler.scale(loss).backward()
scaler.unscale_(optimizer)
torch.nn.utils.clip_grad_norm_(model.parameters(),1.0)
scaler.step(optimizer)
scaler.update()
print(device,dtype,loss.item())
```

Loss scaling 的正确顺序：scale → backward → unscale → clip → step → update。梯度裁剪应在 unscale 后，否则会错误裁剪放大后的梯度。

## 四、梯度累积

如果 batch=16 放不下，但 batch=4 能放下，可以将4个微批的梯度累计后更新一次。设每批有效 token 数相同，Loss 均值除以 K=4，相当于全批平均梯度。

$$
\nabla L = \frac14\sum_{j=1}^{4}\nabla L_j
$$

重要：每个 microbatch 内可能有效目标数不同。真实语言模型训练要检查 loss reduction 与 labels=-100，如果想严格等价于一次大 batch 的逐 token 平均，应按有效目标数加权。另一个差别是 dropout、浮点顺序、BatchNorm（语言模型通常不用）等因素。

```python
import torch
from torch import nn
torch.manual_seed(42)
model=nn.Linear(3,1)
x=torch.randn(12,3); y=torch.randn(12,1)

# 一次性 batch 梯度
model.zero_grad()
(model(x)-y).square().mean().backward()
full=model.weight.grad.detach().clone()

# 3 个微批，每批4个样本
model.zero_grad()
for a,b in zip(x.split(4),y.split(4)):
    loss=(model(a)-b).square().mean()/3
    loss.backward()
assert torch.allclose(model.weight.grad,full,atol=1e-6)
print("一致",full)
```

若一轮只剩2个微批，不能仍无条件除以4来宣称与大 batch 完全等价。可按实际有效 token 数或实际组大小归一化，具体行为读固定训练脚本。

## 五、Windows 与 NVIDIA GPU 环境

```powershell
nvidia-smi
python -c "import torch; print(torch.cuda.is_available(), torch.version.cuda)"
```

不要先猜显卡支持 BF16。确认可用后执行 `torch.cuda.is_bf16_supported()`。再用 `torch.cuda.reset_peak_memory_stats()` 与 `torch.cuda.max_memory_allocated()` 做小实验，记录激活峰值；allocated 与 reserved 的含义不同。

遇到 OOM 优先依次缩小 microbatch、max_seq_len、模型宽度/深度；在相近有效 batch 下考虑 accumulation。Gradient checkpointing 则是删除部分中间激活，反向传播重新计算，牺牲时间换显存，不等同于第36课的磁盘 checkpoint。

对照 MiniMind [train_pretrain.py](https://github.com/jingyaogong/minimind/blob/6c774d858ac7069e89c45c9968420438df8d0bb8/trainer/train_pretrain.py)，找 autocast、scaler、accumulation_steps、grad_clip 的使用位置，记下当前版本的实际参数。

## 六、检查题

- 4个微批每批 2 条、两个 GPU，累积4次，全局 batch 16条（若数据并行每张卡均为2条）。
- 为什么 FP16 不意味着训练总显存减半？优化器、梯度、激活、缓冲区可能保留高精度或有额外存储。
- clip 应在何时？反传完成、unscale 后、step 前。
- 能否为省显存每次累积都 zero_grad？不能，会删除上一批的梯度。

下一课建立验证曲线，区分训练损失降低和真正学到规律。

---

[全系列目录](/blog/minimind/course-guide) · [上一课：第 36 课](/blog/minimind/lesson-thirty-six) · [下一课：第 38 课](/blog/minimind/lesson-thirty-eight)
