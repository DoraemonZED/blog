---
title: "第 22 课：RMSNorm 源码与 Pre-Norm 数据流"
date: "2026-12-30"
updatedAt: "2026-12-30T03:37:21Z"
author: "Admin"
summary: "MiniMind 大模型训练系列第 22 课 · MiniMind 源码阅读：RMSNorm 源码与 Pre-Norm 数据流。涵盖原理、源码或代码实践及知识检查。"
tags: "MiniMind,大模型训练,PyTorch,MiniMind 源码阅读"
---

# 第 22 课：RMSNorm 源码与 Pre-Norm 数据流

**第三阶段：MiniMind 源码阅读 · 22/63**

## 本课目标

从手算归一化到在 MiniMind 中定位主干、Q/K 与末端的归一化。

![Pre-Norm 的第一条残差路径](./p22-rmsnorm.svg)

## 一、为什么需要归一化

假设两个输入向量的特征方向近似相同，但规模分别是 [3,4] 与 [30,40]。如果直接经过多层乘法、残差相加，激活值可能越来越大或者越来越小。归一化控制特征尺度，它既不是把所有参数变成一样，也不是每次求导时清空参数。

LayerNorm 先减平均值再除以标准差。RMSNorm 不减均值，而是根据均方根缩放：

$$
\operatorname{RMS}(x)=\sqrt{\frac1C\sum_{i=1}^C x_i^2+\epsilon},\qquad
y_i=\gamma_i\frac{x_i}{\operatorname{RMS}(x)}
$$

其中 $\gamma$ 是可训练向量，初始通常为1；$\epsilon$ 是防止分母为零的小常数，而不是学习到的权重。

## 二、手算一遍

令 x=[3,4]，gamma=[1,1]，先忽略极小 epsilon：

$$
\sqrt{(3^2+4^2)/2}=\sqrt{12.5}\approx3.5355
$$

输出 [0.8485,1.1314]，均方根约为1。令 gamma=[2,0.5]，则输出约 [1.6971,0.5657]。模型仍然能为不同特征学习相对缩放，而不是强制所有特征同等重要。

对于 [30,40]，在 epsilon 影响可忽略时输出几乎相同。这就是 RMSNorm 对整体正比例缩放的近似不变性。相比之下，LayerNorm([3,4])≈[-1,1]：它会去掉均值，RMSNorm 保留了中心偏移。

```python
import torch
from torch import nn
x = torch.tensor([[3., 4.], [30., 40.]])
rms = nn.RMSNorm(2, eps=1e-6)
layer = nn.LayerNorm(2, eps=1e-6)
print(rms(x))
print(layer(x))
print(rms(x).square().mean(-1))  # 约为 [1, 1]
loss = rms(x).sum()
loss.backward()
print(rms.weight.grad)           # gamma 也会得到梯度
```

若安装的 PyTorch 较旧没有 nn.RMSNorm，可用下面的教学实现：

```python
import torch
from torch import nn

class RMSNorm(nn.Module):
    def __init__(self, size, eps=1e-6):
        super().__init__()
        self.weight = nn.Parameter(torch.ones(size))
        self.eps = eps
    def forward(self, x):
        xf = x.float()
        normed = xf * torch.rsqrt(xf.square().mean(-1, keepdim=True) + self.eps)
        return (normed * self.weight.float()).to(x.dtype)

x = torch.tensor([[[3.,4.], [1.,2.]]])
print(RMSNorm(2)(x))
```

为什么先转 float32？半精度中平方、累加容易损失精度甚至上溢。源码的具体 dtype 转换以所用提交为准。正常训练仍由 autograd 对 gamma 和输入求梯度。

## 三、Pre-Norm 与残差路径

MiniMind 的 Dense Block 可以抽象成：

```text
x ────────────────┐
↓ RMSNorm          │
↓ Attention        │
+ 残差 ◀───────────┘
h ────────────────┐
↓ RMSNorm          │
↓ FFN              │
+ 残差 ◀───────────┘
↓
输出
```

公式：

$$
h=x+\operatorname{Attn}(\operatorname{Norm}_1(x)),
\quad y=h+\operatorname{FFN}(\operatorname{Norm}_2(h)).
$$

注意 Norm 位于子层前面，而 residual path 本身不直接被归一化。这是 Pre-Norm。另一种 Post-Norm 将相加后的结果送入 Norm。Pre-Norm 的直接残差路径让梯度有较短的传播路径；但不是所有模型都必须选它。

对于 [B,T,C]，RMSNorm 应沿最后一维 C 计算：每个 batch 的每个位置独立归一化。若错误地沿 T 求平均，就会让一个位置使用其他位置的信息，甚至产生因果泄漏风险。

## 四、从源码数参数

在 [model_minimind.py](https://github.com/jingyaogong/minimind/blob/6c774d858ac7069e89c45c9968420438df8d0bb8/model/model_minimind.py) 中查找 RMSNorm、input_layernorm、post_attention_layernorm（具体名称以源码为准）、q_norm、k_norm 及最终 norm。

主干每个 Block 两个 width=C 的 RMSNorm：2×512=1024 个参数。固定提交还在 Q、K 每头投影后归一化，其 gamma 长度是 head_dim=64，而不是 Q 总宽512或 KV 总宽256。因此每 Block 额外128，8层额外1024。最终主干 Norm 另有512。

```python
from model.model_minimind import MiniMindConfig, MiniMindForCausalLM
cfg = MiniMindConfig(hidden_size=512, num_hidden_layers=2)
m = MiniMindForCausalLM(cfg)
for name, module in m.named_modules():
    if "norm" in name.lower() and hasattr(module, "weight"):
        print(name, tuple(module.weight.shape), module.weight.numel())
```

如果实际参数与第19课估算不一致，记录当前提交、配置和代码打印结果，检查是否包括 Q/K Norm、是否共享词表权重。不要试图修改源码来“凑”课程数字。

## 五、手算和练习

1. x=[0,0] 时 RMSNorm 输出为何是0？分母约 sqrt(eps)，分子为0，不产生除零。
2. shape=[2,3,512] 有多少个独立均方根？6个，每个由512个特征决定。
3. Batch 变大时会增加 gamma 的参数吗？不会，gamma 仍是长度512的共享向量。
4. 为什么 Residual 与 RMSNorm 不能互相替代？前者提供信息及梯度通路，后者调节尺度；目的不同。
5. 将第二个 token 的值乘100，只检查第一个 token 的 RMSNorm 结果，应保持相同。写一个断言验证。

下一课：源码如何将位置信息通过 RoPE 注入 Q 和 K。

---

[全系列目录](/blog/minimind/course-guide) · [上一课：第 21 课](/blog/minimind/lesson-twenty-one) · [下一课：第 23 课](/blog/minimind/lesson-twenty-three)
