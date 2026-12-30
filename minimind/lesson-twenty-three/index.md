---
title: "第 23 课：RoPE 源码：频率、旋转与相对位置"
date: "2026-12-30"
updatedAt: "2026-12-30T03:37:21Z"
author: "Admin"
summary: "MiniMind 大模型训练系列第 23 课 · MiniMind 源码阅读：RoPE 源码：频率、旋转与相对位置。涵盖原理、源码或代码实践及知识检查。"
tags: "MiniMind,大模型训练,PyTorch,MiniMind 源码阅读"
---

# 第 23 课：RoPE 源码：频率、旋转与相对位置

**第三阶段：MiniMind 源码阅读 · 23/63**

## 本课目标

通过两维旋转理解频率表、位置切片与 KV Cache 中的坐标。

![RoPE 示例：不同位置的向量产生相对旋转](./p23-rope-relative.svg)

## 一、为什么 RoPE 只旋转 Q、K

在注意力中，查询 q 与键 k 的内积决定取信息的比例。如果没有位置，不带顺序的集合很难表征“我喜欢你”和“你喜欢我”。Transformer 的因果遮挡能够表示可见顺序，但仍需要对位置进行编码。RoPE 的思路是对每个 token 的 Q、K 做与位置相关的旋转，让两者的内积包含相对位置信息；V 保存待聚合内容，不需要同样的旋转。

## 二、两维向量手算

二维旋转矩阵：

$$
R(\theta)=\begin{bmatrix}\cos\theta&-\sin\theta\\\sin\theta&\cos\theta\end{bmatrix}
$$

q=[1,0]，k=[1,0]，q位于0、k位于1，假设每个位置旋转90°：

- q 在位置0：[1,0]。
- k 在位置1：[0,1]。
- 点积从1变成0。
- 若 q 移到位置1、k移到位置2，两个旋转后向量为 [0,1]、[-1,0]，点积仍为0。

数学原因是：

$$
(R_m q)^T(R_n k)=q^T R_m^T R_n k=q^T R_{n-m}k.
$$

所以相同相对距离产生相同的旋转关系。实际 q、k 已包含上下文变化，不代表整张 attention 分数在所有绝对位置一定相同。

```python
import math
def rotate(v, angle):
    a,b = v
    c,s = math.cos(angle), math.sin(angle)
    return a*c - b*s, a*s + b*c
def dot(a,b):
    return sum(x*y for x,y in zip(a,b))
q,k = (1,0),(1,0)
for m,n in [(0,1), (1,2), (2,2)]:
    print(m, n, round(dot(rotate(q,m*math.pi/2),rotate(k,n*math.pi/2)), 6))
```

输出约 0、0、1。

## 三、64维如何旋转

每头维度 d=64，可看成32组二维坐标。不同组采用不同的频率：

$$
\omega_i = \theta^{-2i/d},\qquad
\phi_{p,i}=p\omega_i,\quad i=0,\dots,d/2-1.
$$

$\theta$ 是 rope_theta，一个配置常数。在同一头的不同二维组里，旋转快慢不同；频率低的组在较远距离上变化较慢。这样模型得到不同尺度的位置关系。调大 rope_theta 并不能单独保证长上下文能力：训练长度、数据和外推方法同样重要。

固定提交 MiniMind 的 rotate_half 按前半与后半配对。如果向量是 [a,b,c,d]，结果为 [-c,-d,a,b]；配对是 (a,c) 与 (b,d)，并非相邻 (a,b)、(c,d)。权重布局与旋转方案必须匹配。

## 四、可执行的小实验：构造频率表

```python
import torch

def freqs(dim, length, theta=10000.):
    assert dim % 2 == 0
    inv = theta ** (-torch.arange(0, dim, 2, dtype=torch.float32) / dim)
    phases = torch.outer(torch.arange(length, dtype=torch.float32), inv)
    # 前后半使用相同角度
    phases = torch.cat([phases, phases], dim=-1)
    return phases.cos(), phases.sin()

def rotate_half(x):
    a,b = x.chunk(2, dim=-1)
    return torch.cat([-b,a], dim=-1)

def rope(x, cos, sin):
    # x: [B,T,H,D]; cos/sin: [T,D]
    cos,sin = cos[None,:,None,:],sin[None,:,None,:]
    return x*cos + rotate_half(x)*sin

cos,sin = freqs(4,3)
x = torch.tensor([[[[1.,2.,3.,4.]],[[1.,2.,3.,4.]],[[1.,2.,3.,4.]]]])
y = rope(x, cos, sin)
print(cos.shape, y.shape)
print(y[0,:,0,:])
assert torch.allclose(y.norm(dim=-1), x.norm(dim=-1), atol=1e-5)
assert torch.equal(x[:,0],y[:,0])
```

两个断言分别说明旋转保存向量的L2长度、位置0旋转是恒等变换。此处 theta=10000 是便于观察的教学值，模型实际配置以当前提交为准。

## 五、MiniMind 中的数据流

源码 [model_minimind.py](https://github.com/jingyaogong/minimind/blob/6c774d858ac7069e89c45c9968420438df8d0bb8/model/model_minimind.py) 中查找 precompute_freqs_cis、apply_rotary_pos_emb、rotate_half。名称可能随版本变化。

1. 模型构造时预计算频率及 sin、cos。
2. Forward 根据当前总位置和输入长度，选择所需位置的一段。
3. Attention 的 Q、K reshape 为 [B,T,H,D]，可能先做 Q/K RMSNorm。
4. 将相应位置的 cos、sin 广播至所有头，旋转 Q、K。
5. 将已旋转的新 K 和缓存中的历史 K 接起来。

假设 prefill 输入3个 token，则位置是0、1、2。Decode 加入1个 token，应使用位置3，而不是重新从0计算。历史 K 在上一次已旋转过，不应重复旋转。

## 六、练习：缓存位置偏移

将上一段实验修改：先对 x 的前两行用 cos[:2]、sin[:2]，再对第三行用 cos[2:3]、sin[2:3]。将结果 concat，验证与一次完整计算一致。然后故意把第三行切片改成 cos[:1]，断言应失败。

```python
a = rope(x[:,:2], cos[:2], sin[:2])
b = rope(x[:,2:], cos[2:], sin[2:])
assert torch.allclose(torch.cat([a,b],1),y)
wrong = rope(x[:,2:],cos[:1],sin[:1])
print("错误偏移差值", (wrong-b).abs().max())
```

这项检查不需要模型权重、训练数据或GPU。

## 七、知识检查

- RoPE 增加可训练参数吗？基本公式没有，频率表由配置计算。
- 为什么单个 head 要求维度为偶数？二维旋转需要成对坐标。
- 旋转后序列长度 T 会改变吗？不会，形状仍为 [B,T,H,D]。
- 为什么把 decode 的位置重置为0会出错？历史 K 与新 Q 使用的坐标系统不一致。

下一课：把投影、Q/K Norm、RoPE、GQA、因果 mask 放进完整 Attention 源码。

---

[全系列目录](/blog/minimind/course-guide) · [上一课：第 22 课](/blog/minimind/lesson-twenty-two) · [下一课：第 24 课](/blog/minimind/lesson-twenty-four)
