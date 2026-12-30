---
title: "第 21 课：Embedding 与 LM Head 权重共享"
date: "2026-12-30"
updatedAt: "2026-12-30T03:37:21Z"
author: "Admin"
summary: "MiniMind 大模型训练系列第 21 课 · MiniMind 源码阅读：Embedding 与 LM Head 权重共享。涵盖原理、源码或代码实践及知识检查。"
tags: "MiniMind,大模型训练,PyTorch,MiniMind 源码阅读"
---

# 第 21 课：Embedding 与 LM Head 权重共享

**第三阶段：MiniMind 源码阅读 · 21/63**

## 本课目标

从词表参数查表，追踪共享参数与梯度。

![共享词表权重：查表和词表投影是两个用途](./p21-weight-sharing.svg)

## 一、先区分 Token、ID 和 Embedding

上一课的 tokenizer 只把文字转成整数序列。编号 37 并不比编号 3 更重要，它们只是词表中的两个地址。神经网络真正处理的是数值特征，因此需要一张可训练的表。

设词表大小 $V=5$，隐藏维度 $C=3$。我们人为定义一张很小的表：

$$
E=\begin{bmatrix}
0.1&0.2&0.3\\
0.4&0.5&0.6\\
0.7&0.8&0.9\\
1.0&1.1&1.2\\
1.3&1.4&1.5
\end{bmatrix}
$$

输入 ID 是 [1,3,1]，Embedding 的输出就是取第1、3、1行（从0开始）：

$$
X=\begin{bmatrix}0.4&0.5&0.6\\1.0&1.1&1.2\\0.4&0.5&0.6\end{bmatrix}
$$

这一步不是让编号乘以一个固定系数。两个相同 ID 初始 embedding 完全相同，后面 Attention 才根据上下文、位置信息产生不同的表示。真实 MiniMind 词表大小与隐藏维度从 config 获取，不要凭示例猜编号。

## 二、它是不是一种全连接神经网络？

如果把 ID=1 写成 one-hot 向量 [0,1,0,0,0]，则：

$$x=e_1^TE$$

结果正好是 E 的第1行。数学上等价于无偏置线性层乘 one-hot，但实际查表避免构造一个 6400 维的稀疏向量，并且更直观。

当输入 $[B,T]$ 代表批大小和序列长度，Embedding 输出 $[B,T,C]$，参数表本身只有 $[V,C]$。增加 T 不会新增参数；增加词表 V 或隐藏维 C，则会改变参数表大小。

## 三、Embedding 的参数如何被训练？

假设本次有三个位置，两个 ID=1，另一个 ID=3。若这三个位置回传至 embedding 的梯度分别是 [1,2,3]、[4,5,6]、[7,8,9]，那么表第1行的梯度是 [8,10,12]，第3行是 [4,5,6]。没有被查到的行在这个仅查表的例子中梯度为零。

```python
import torch
from torch import nn

e = nn.Embedding(5, 3)
ids = torch.tensor([[1, 3, 1]])
v = e(ids)
print(v.shape)             # [1, 3, 3]

g = torch.tensor([[[1.,2.,3.], [4.,5.,6.], [7.,8.,9.]]])
# 模拟上游已经算好的梯度，不需要再手写链式法则
v.backward(g)
print(e.weight.grad)
assert torch.allclose(e.weight.grad[1], torch.tensor([8.,10.,12.]))
assert torch.allclose(e.weight.grad[3], torch.tensor([4.,5.,6.]))
```

这里的 v.backward(g) 与上一阶段学到的反向传播一致。g 代表 Loss 对 v 的导数；PyTorch 把它继续传播到权重表。

## 四、LM Head 为什么也是 V×C？

最后一个 Block 输出 H，形状仍为 [B,T,C]。但是模型需要为词表的每个候选词给出 logit：

$$Z=HW_{lm}^{T},\quad W_{lm}\in\mathbb R^{V\times C}$$

输出变成 [B,T,V]。例如 h=[1,2,3]，上面 E 第一行的内积就是 1×0.1+2×0.2+3×0.3=1.4。这是 logit 不是概率。

Embedding 将 ID 变成向量，LM Head 将向量变成词表分数，两者对称。因此许多语言模型共享两张表：`lm_head.weight = embedding.weight`。不是复制一份数值，而是让两个模块拥有同一个 Parameter 对象。此时共享表会同时收到来自查表路径和输出投影路径的梯度；即使词元未出现在输入，仍可能通过输出交叉熵更新对应行。

```python
import torch
from torch import nn
embedding = nn.Embedding(5, 3)
head = nn.Linear(3, 5, bias=False)
head.weight = embedding.weight
print(head.weight is embedding.weight)  # True
logits = head(embedding(torch.tensor([[1, 3, 1]])))
print(logits.shape)  # [1, 3, 5]
params = list(nn.Sequential(embedding, head).parameters())
assert sum(p.numel() for p in params) == 15
```

以第19课的 6400×512 为例，一份表有 3,276,800 个参数。不共享则两份共 6,553,600，共享节省3,276,800。BF16仅权重节省约6.25 MiB，训练中还要考虑梯度和优化器状态。

## 五、对照 MiniMind 源码

打开 model/model_minimind.py，寻找 MiniMindModel 内的 Embedding，以及 MiniMindForCausalLM 中的 LM Head 和权重共享设置。对应源码查看 [固定提交](https://github.com/jingyaogong/minimind/blob/6c774d858ac7069e89c45c9968420438df8d0bb8/model/model_minimind.py)。

从仓库根目录，在已经安装 PyTorch 与 Transformers 的环境中保存如下实验：

```python
import torch
from model.model_minimind import MiniMindConfig, MiniMindForCausalLM

cfg = MiniMindConfig(hidden_size=512, num_hidden_layers=2, use_moe=False)
m = MiniMindForCausalLM(cfg).eval()
emb, head = m.get_input_embeddings(), m.get_output_embeddings()
print("Embedding:", tuple(emb.weight.shape))
print("Head:", tuple(head.weight.shape))
print("共享:", emb.weight is head.weight)
ids = torch.tensor([[1, 2, 3]])
with torch.no_grad():
    print("Embedding输出:", emb(ids).shape)
    print("模型logits:", m(ids).logits.shape)
```

若你的提交没有实现上述 Hugging Face getter，检查 `print(m)` 后直接定位模型中的 Embedding 与 lm_head；不要随意重命名源代码属性。模型是随机初始化的，生成结果不具有语言意义。

## 六、知识检查

1. 输入序列从4个词元增加到8个，Embedding 参数量翻倍吗？不变，增加的是激活张量的行数。
2. 两个相同 token 在 Embedding 阶段相同，那整层 Transformer 输出必相同吗？不一定，位置及上下文不同。
3. LM Head 共享时为什么不能只数每个模块打印的参数量再相加？同一参数会被数两次；应使用模型的去重参数迭代。
4. 两个位置回传至同一行时，梯度为何相加？该参数参与两条计算路径，链式法则将所有贡献求和。

下一课：归一化。Embedding 进入 Block 后，数值尺度会影响每一步计算。

---

[全系列目录](/blog/minimind/course-guide) · [上一课：第 20 课](/blog/minimind/lesson-twenty) · [下一课：第 22 课](/blog/minimind/lesson-twenty-two)
