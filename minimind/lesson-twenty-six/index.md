---
title: "第 26 课：FFN 源码：SwiGLU 与门控升降维"
date: "2026-12-30"
updatedAt: "2026-12-30T03:37:21Z"
author: "Admin"
summary: "MiniMind 大模型训练系列第 26 课 · MiniMind 源码阅读：FFN 源码：SwiGLU 与门控升降维。涵盖原理、源码或代码实践及知识检查。"
tags: "MiniMind,大模型训练,PyTorch,MiniMind 源码阅读"
---

# 第 26 课：FFN 源码：SwiGLU 与门控升降维

**第三阶段：MiniMind 源码阅读 · 26/63**

## 本课目标

从两个并联投影到门控乘法、输出投影及参数估算。

![SwiGLU：两个并联投影的门控](./p26-swiglu.svg)

## 一、Attention 处理词元之间的关系，FFN 处理每个词元内的特征

第24课已经让一个词元从其他位置获取信息。接下来每个位置还要进一步变换自己的特征。FeedForward 没有沿 T 求和，不负责直接把位置1的信息搬到位置2；它对每个位置做同一种可训练的非线性映射。

标准 FFN：

$$y=W_2 f(W_1x+b_1)+b_2$$

而现代模型常用 SwiGLU 的门控方式。MiniMind 的 Dense FFN 可以概括为：

$$
g=W_g x,\quad u=W_u x,\quad
h=\operatorname{SiLU}(g)\odot u,\quad
y=W_d h.
$$

这里 $\odot$ 是逐元素乘，不是矩阵乘。两个并联投影从同一个 x 计算：gate 和 up。不是先跑完一个再把它交给另一个。

## 二、具体计算两个神经元

取二维输入 x=[2,1]，让 gate_proj 输出 [2,0]，up_proj 输出 [3,4]。例如 gate 权重为 [[1,0],[0,0]]，up 权重为 [[1,1],[2,0]]。

SiLU(t)=t/(1+exp(-t))，故 SiLU(g)≈[1.7616,0]。相乘得到 [5.2848,0]。如果 down 权重为 [[1,1],[0.5,1]]，输出约 [5.2848,2.6424]。

第二个中间特征恰好被门控制为0。SiLU 的门不是0或1的硬开关，它是连续值，可以为负或大于1，因此不应把它理解成严格概率。两个分支既决定生成哪些特征，也决定如何调制特征。

## 三、MiniMind 的张量形状与参数计算

设 $C=512,I=1664$，输入 [2,4,512]。

| 步骤 | 输出大小 | 可训练矩阵 |
|---|---|---|
| gate_proj | [2,4,1664] | [1664,512] |
| up_proj | [2,4,1664] | [1664,512] |
| SiLU 与乘法 | [2,4,1664] | 无 |
| down_proj | [2,4,512] | [512,1664] |

若无 bias，参数量是 3CI=2,555,904。8个 Block 共20,447,232个 FFN 参数。中间宽度通常根据模型配置以及对齐粒度决定，不必固定4倍。

若改成普通两投影 FFN，保持相近参数预算可选更大的中间维度，但结构和实际计算能力不等价。

## 四、用 PyTorch 写一个同结构教学版

```python
import torch
from torch import nn
import torch.nn.functional as F

class SwiGLUFFN(nn.Module):
    def __init__(self, d, i):
        super().__init__()
        self.gate_proj = nn.Linear(d, i, bias=False)
        self.up_proj = nn.Linear(d, i, bias=False)
        self.down_proj = nn.Linear(i, d, bias=False)

    def forward(self, x):
        gate = self.gate_proj(x)
        up = self.up_proj(x)
        h = F.silu(gate) * up
        y = self.down_proj(h)
        print("x", x.shape, "gate", gate.shape, "up", up.shape,
              "h", h.shape, "y", y.shape)
        return y

m = SwiGLUFFN(4, 6)
x = torch.randn(2, 3, 4)
out = m(x)
assert out.shape == x.shape
assert sum(p.numel() for p in m.parameters()) == 3*4*6
out.square().mean().backward()
for name,p in m.named_parameters():
    print(name,p.grad.norm().item())
```

这里两个并联线性层都收到上游梯度，不能在 gate 路径 detach，否则门控权重不会学习。

## 五、怎么手算门控梯度

中间单个位置：

$$h=\operatorname{SiLU}(g)\cdot u$$

如果上游 Loss 对 h 的梯度为 $\delta$，则：

$$
\frac{\partial L}{\partial u}=\delta\operatorname{SiLU}(g),\quad
\frac{\partial L}{\partial g}=\delta u\operatorname{SiLU}'(g).
$$

SiLU(x)=x·sigmoid(x)，导数为 sigmoid(x)+x·sigmoid(x)(1−sigmoid(x))。

特别地 g=0 时，SiLU(0)=0，但导数等于0.5。因此即使当前门的输出为0，gate 的参数可能仍有非零梯度。这与 ReLU 在负区间梯度为0的情况不同。

## 六、对应 MiniMind 代码

阅读 [FeedForward 源码](https://github.com/jingyaogong/minimind/blob/6c774d858ac7069e89c45c9968420438df8d0bb8/model/model_minimind.py)，找 gate_proj、up_proj、down_proj 和配置 hidden_act、intermediate_size 等。实际中间宽度以实例为准；如果开启 use_moe，会进入不同专家结构，第51课研究。

使用 `model.named_modules()` 找到 FeedForward 实例，打印三张矩阵的形状，与本课公式核对。可用：

```python
from model.model_minimind import MiniMindConfig, MiniMindForCausalLM
m = MiniMindForCausalLM(MiniMindConfig(hidden_size=512,
                                       num_hidden_layers=1,
                                       use_moe=False))
for name, module in m.named_modules():
    if name.endswith(("gate_proj","up_proj","down_proj")):
        print(name, tuple(module.weight.shape))
```

## 七、实验和复习

1. 对教学版 m，修改 x 的最后一个位置，只比较前面的 out；关闭随机丢弃后前面位置应该完全不受影响。
2. C=1024，I=3328，FFN 参数是多少？3×1024×3328=10,223,616，是512/1664配置的4倍。
3. 可以移除激活吗？如果没有非线性，普通两层线性可合并；SwiGLU 中保留乘法本身已有非线性，但将改变门控结构和训练行为。
4. 升维是否增加信息？单纯线性升维不能凭空创造独立输入信息，非线性映射让后续层可以表达更复杂的特征组合。

下一课：结合两种子层和两条残差，阅读 Transformer Block。

---

[全系列目录](/blog/minimind/course-guide) · [上一课：第 25 课](/blog/minimind/lesson-twenty-five) · [下一课：第 27 课](/blog/minimind/lesson-twenty-seven)
