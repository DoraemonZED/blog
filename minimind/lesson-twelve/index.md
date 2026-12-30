---
title: "第 12 课：Self-Attention：注意力机制"
date: "2026-12-30"
updatedAt: "2026-12-30T03:37:21Z"
author: "Admin"
summary: "MiniMind 大模型训练系列第 12 课 · Transformer 原理：Self-Attention：注意力机制。涵盖原理、源码或代码实践及知识检查。"
tags: "MiniMind,大模型训练,PyTorch,Transformer 原理"
---

# 第二阶段：Transformer 原理

# 第 12 课：Self-Attention——注意力机制到底在计算什么？

前面三节课，我们已经解决了三个问题：

1. Tokenizer：文字如何转换成数字？
2. Embedding：数字如何转换成向量？
3. RoPE：模型如何获得 Token 的位置信息？

现在，向量已经进入 Transformer。

接下来就是 Transformer 最核心的机制之一：

**Self-Attention（自注意力机制）。**

先看一个句子：

> 小明把苹果放在桌子上，因为它很重。

这里的「它」指什么？

我们需要结合前面的上下文，判断「它」指的是苹果，而不是桌子。

人类理解语言时，会根据上下文建立不同词语之间的联系。

Self-Attention 做的事情也有点类似：

**让每个 Token 根据当前任务，从其他 Token 中获取有用的信息。**

---

## 一、先理解 Attention 在做什么

假设模型收到：

```text
我 喜欢 学习 人工智能
```

Tokenizer 将它转换成 Token ID，再经过 Embedding 得到向量：

```text
我       → X1
喜欢     → X2
学习     → X3
人工智能 → X4
```

现在我们只关注「学习」这个 Token。

它可能需要关注：

- 「我」：谁在学习？
- 「喜欢」：对学习是什么态度？
- 「人工智能」：学习的对象是什么？

Attention 就是让「学习」这个 Token 从其他 Token 中获取相关信息。

![Self-Attention：当前词元从上下文聚合信息](./p12-attention-context.svg)

注意：

这不是说模型真的理解了中文语法规则，而是它通过训练，学习到了如何根据上下文计算信息之间的关联。

### Self-Attention 为什么叫自注意力？

因为参与计算的 Token 都来自同一段输入序列。

例如：

```text
输入：我喜欢学习人工智能

Q：来自这段输入
K：来自这段输入
V：来自这段输入
```

它们都是由同一组输入向量计算得到的。

所以叫 Self-Attention。

---

## 二、Attention 的整体流程

先把完整公式放出来：


$$
Attention(Q,K,V)
=
Softmax\left(
\frac{QK^T}{\sqrt{d_k}}
\right)V
$$


先不要被公式吓到。

它其实只有四个主要步骤：

**第一步：计算 Q 和 K 的相似程度**


$$
QK^T
$$


**第二步：缩放分数**


$$
\frac{QK^T}{\sqrt{d_k}}
$$


**第三步：Softmax 转换成注意力权重**


$$
Softmax(\cdot)
$$


**第四步：根据权重组合 V**


$$
Attention\ Weight\times V
$$


最终得到新的向量。

这个新向量不仅包含原来 Token 自己的信息，还融合了其他 Token 提供的信息。

接下来我们逐步手算一次。

## 三、用一个最简单的例子理解 Attention

为了方便计算，我们假设只有三个 Token：

```text
我 喜欢 你
```

每个 Token 先用一个二维向量表示：


$$
X=
\begin{bmatrix}
1&0\\
0&1\\
1&1
\end{bmatrix}
$$


对应：

| Token | 向量 |
|--------|--------|
| 我 |
$$1, 0$$
 |
| 喜欢 |
$$0, 1$$
 |
| 你 |
$$1, 1$$
 |

这里只是为了演示数学计算，不代表真实模型的 Embedding。

### 第一步：计算 Q、K、V

我们先假设经过三个线性变换，得到：


$$
Q=XW_Q
$$



$$
K=XW_K
$$



$$
V=XW_V
$$


为了简化计算，假设三个权重矩阵都是单位矩阵：


$$
W_Q=W_K=W_V=I
$$


所以：


$$
Q=K=V=X
$$


也就是：


$$
Q=
\begin{bmatrix}
1&0\\
0&1\\
1&1
\end{bmatrix}
$$



$$
K=
\begin{bmatrix}
1&0\\
0&1\\
1&1
\end{bmatrix}
$$



$$
V=
\begin{bmatrix}
1&0\\
0&1\\
1&1
\end{bmatrix}
$$


为什么真实模型要分别计算 Q、K、V？

因为三个矩阵的权重通常不同，它们会学习不同的信息表示。

这一部分下一课会详细拆开讲。

### 第二步：计算 Q 和 K 的相似程度

公式：


$$
Scores=QK^T
$$


首先转置 K：


$$
K^T=
\begin{bmatrix}
1&0&1\\
0&1&1
\end{bmatrix}
$$


然后矩阵相乘：


$$
Scores=
\begin{bmatrix}
1&0\\
0&1\\
1&1
\end{bmatrix}
\begin{bmatrix}
1&0&1\\
0&1&1
\end{bmatrix}
$$


得到：


$$
Scores=
\begin{bmatrix}
1&0&1\\
0&1&1\\
1&1&2
\end{bmatrix}
$$


这个矩阵非常重要。

它表示每个 Token 对其他 Token 的原始关注分数。

例如：

第一行：


$$
[1,0,1]
$$


代表第一个 Token「我」分别与：

- 「我」的分数是 1。
- 「喜欢」的分数是 0。
- 「你」的分数是 1。

第三行：


$$
[1,1,2]
$$


代表第三个 Token「你」分别与三个 Token 的分数。

**分数越高，通常意味着当前 Query 对应的 Key 越匹配。**

不过，这还不是最终的注意力权重。

### 第三步：缩放分数

公式：


$$
Scores'=
\frac{QK^T}{\sqrt{d_k}}
$$


这里：


$$
d_k=2
$$


所以：


$$
\sqrt{d_k}=\sqrt2\approx1.414
$$


将原来的矩阵除以 1.414：


$$
Scores'\approx
\begin{bmatrix}
0.707&0&0.707\\
0&0.707&0.707\\
0.707&0.707&1.414
\end{bmatrix}
$$


为什么需要除以 $\sqrt{d_k}$？

因为向量维度越来越大时，点积结果的数值通常也会变大。

如果分数过大，Softmax 可能变得非常极端，导致梯度不容易训练。

除以 $\sqrt{d_k}$ 可以让数值尺度更加稳定。

### 第四步：Softmax 转换成注意力权重

现在我们得到：


$$
Scores'=
\begin{bmatrix}
0.707&0&0.707\\
0&0.707&0.707\\
0.707&0.707&1.414
\end{bmatrix}
$$


对每一行分别做 Softmax。

回忆一下 Softmax：


$$
Softmax(x_i)=
\frac{e^{x_i}}{\sum_j e^{x_j}}
$$


第一行：


$$
[0.707,0,0.707]
$$


计算后约为：


$$
[0.401,0.198,0.401]
$$


第二行：


$$
[0,0.707,0.707]
$$


得到：


$$
[0.198,0.401,0.401]
$$


第三行：


$$
[0.707,0.707,1.414]
$$


得到：


$$
[0.248,0.248,0.504]
$$


于是最终注意力矩阵：


$$
A\approx
\begin{bmatrix}
0.401&0.198&0.401\\
0.198&0.401&0.401\\
0.248&0.248&0.504
\end{bmatrix}
$$


你可以观察到：

每一行的数字加起来都是 1。

这就是注意力权重。

**注意力权重可视化**

行代表当前 Token，列代表它关注的 Token。

| **当前 Token** | **我** | **喜欢** | **你** |
|--------|--------|--------|--------|

注意：这些数字只是我们这个玩具例子的计算结果，不代表真实模型对这句话的注意力分布。

### 第五步：使用注意力权重组合 V

前面我们已经得到：


$$
A\approx
\begin{bmatrix}
0.401&0.198&0.401\\
0.198&0.401&0.401\\
0.248&0.248&0.504
\end{bmatrix}
$$


而：


$$
V=
\begin{bmatrix}
1&0\\
0&1\\
1&1
\end{bmatrix}
$$


最终：


$$
Output=A V
$$


我们先算第一行：


$$
[0.401,0.198,0.401]
$$


分别乘以 V 的三行再相加：


$$
\begin{aligned}
Output_1
&=0.401[1,0]\\
&+0.198[0,1]\\
&+0.401[1,1]\\
&=[0.802,0.599]
\end{aligned}
$$


同样计算其他两行：


$$
Output\approx
\begin{bmatrix}
0.802&0.599\\
0.599&0.802\\
0.752&0.752
\end{bmatrix}
$$


这就是 Self-Attention 的输出。

现在，每个 Token 都获得了根据注意力权重，从整个序列中汇总的信息。

**原本每个 Token 只有自己的向量，现在每个 Token 都有机会融合其他 Token 的信息。**

---

## 四、为什么要用 V，而不是直接用 Q、K？

我们先建立一个直觉：

- Q：我现在想寻找什么信息？
- K：我这里有什么特征，可以与 Q 匹配？
- V：如果你关注我，我实际提供什么信息？

计算过程：

```text
Q 和 K
   ↓
计算匹配程度
   ↓
得到注意力权重
   ↓
用权重加权 V
   ↓
得到新的表示
```

Q 和 K 负责决定关注程度。

V 负责提供真正被聚合的信息。

这个分工是理解 Attention 的关键。

不过，这只是帮助理解的类比。真实的 Q、K、V 是通过可学习的线性矩阵计算出来的，并没有人为指定的固定语义。

---

## 五、真实 Transformer 还有一个重要机制：Causal Mask

刚才我们计算注意力时：

第一个 Token 可以关注第二个、第三个 Token。

但 GPT 这种自回归语言模型有一个要求：

**预测下一个 Token 时，不能提前看到未来的 Token。**

例如：

```text
我 喜欢 学习 人工智能
```

当模型处理「喜欢」时：

它可以看到：

```text
我 喜欢
```

但不能看到：

```text
学习 人工智能
```

否则训练时就可能直接偷看答案。

所以 GPT 使用 Causal Mask（因果掩码）。

它会把未来位置的注意力分数设置成负无穷：


$$
Scores=
\begin{bmatrix}
s_{11}&-\infty&-\infty\\
s_{21}&s_{22}&-\infty\\
s_{31}&s_{32}&s_{33}
\end{bmatrix}
$$


经过 Softmax：


$$
A=
\begin{bmatrix}
1&0&0\\
a_{21}&a_{22}&0\\
a_{31}&a_{32}&a_{33}
\end{bmatrix}
$$


这样：

- 第一个 Token 只能看自己。
- 第二个 Token 可以看前两个。
- 第三个 Token 可以看前三个。

![Decoder 因果遮挡：当前位置不能读取未来](./p12-causal-mask.svg)

注意：这里讲的是 GPT 类 Decoder 的因果注意力。某些 Encoder 模型使用双向注意力，可以同时关注前后 Token。

---

## 六、Python 实现完整 Self-Attention

现在我们把刚才的计算过程写成 PyTorch。

```python
import torch
import torch.nn.functional as F
import math

# 3 个 Token，每个 2 维
X = torch.tensor([
    [1.0, 0.0],
    [0.0, 1.0],
    [1.0, 1.0]
])

# 为了方便理解，Q、K、V 直接等于 X
Q = X
K = X
V = X

# 1. 计算 QK^T
scores = Q @ K.T

# 2. 缩放
scores = scores / math.sqrt(2)

# 3. Softmax
attention_weights = F.softmax(
    scores,
    dim=-1
)

# 4. 加权 V
output = attention_weights @ V

print("Attention Weights:")
print(attention_weights)

print("Output:")
print(output)
```

这里最重要的是：

```python
scores = Q @ K.T
```

矩阵乘法，得到每个 Token 对其他 Token 的匹配分数。

```python
attention_weights = F.softmax(scores, dim=-1)
```

把每一行的分数变成权重。

```python
output = attention_weights @ V
```

根据权重对 V 做加权求和。

### 再加上 Causal Mask

```python
seq_len = X.size(0)

mask = torch.triu(
    torch.ones(seq_len, seq_len),
    diagonal=1
).bool()

scores = scores.masked_fill(
    mask,
    float("-inf")
)

attention_weights = F.softmax(
    scores,
    dim=-1
)

output = attention_weights @ V

print(attention_weights)
```

这里：

```python
torch.triu(..., diagonal=1)
```

创建上三角矩阵。

上三角部分就是未来 Token 的位置。

通过 `masked_fill` 将这些位置设为负无穷，Softmax 后它们的权重就会变成 0。

---

## 七、真实 Attention 的输入输出形状

前面的例子为了方便计算，只用了一个二维向量。

真实 Transformer 的形状更复杂。

假设：

```python
batch_size = 2
seq_len = 4
hidden_size = 512
num_heads = 8
head_dim = 64
```

输入：

```text
X: [2, 4, 512]
```

经过 Q、K、V 线性变换：

```text
Q: [2, 4, 512]
K: [2, 4, 512]
V: [2, 4, 512]
```

拆成 8 个注意力头：

```text
Q: [2, 8, 4, 64]
K: [2, 8, 4, 64]
V: [2, 8, 4, 64]
```

注意力分数：

```text
Q @ K.T
```

形状：

```text
[2, 8, 4, 4]
```

经过 Softmax，再乘以 V：

```text
Attention Output: [2, 8, 4, 64]
```

最后合并多个头：

```text
[2, 4, 512]
```

我们下一课会详细学习这些形状以及 Q、K、V 的生成方式。

---

## 八、本课知识总结

今天只要真正理解这几个概念就够了：

| 概念 | 作用 |
|--------|--------|
| Q | 查询信息 |
| K | 计算匹配程度 |
| V | 提供被聚合的信息 |
| QKᵀ | 计算注意力分数 |
| √dₖ | 缩放分数，稳定数值 |
| Softmax | 将分数变成权重 |
| Attention × V | 根据权重汇总信息 |
| Causal Mask | 阻止模型看到未来 Token |

完整公式：


$$
\boxed{
Attention(Q,K,V)=
Softmax\left(
\frac{QK^T}{\sqrt{d_k}}
\right)V
}
$$


一句话总结：

**Self-Attention 就是让每个 Token 计算自己应该关注其他 Token 的程度，然后按照这个程度汇总其他 Token 的信息。**

---

## 九、知识小测

**第 12 课离线自测（补写）**

1. Q、K、V 各有什么作用？
2. 为何得分要除以 $\sqrt{d_k}$？
3. 若两个分数都为0，Softmax 权重是多少？
4. 权重 [0.25,0.75]、值 [2,10]，输出多少？
5. Causal Mask 的作用是什么？
6. Q形状[3,4]、K形状[3,4]，QKᵀ形状？

### 参考答案与解析

1. Q查询、K匹配、V提供加权的信息。
2. 缓和点积尺度增长，使 Softmax 不至于过早饱和。
3. 各0.5。
4. 0.25×2+0.75×10=8。
5. 阻止当前位置读取未来位置。
6. [3,3]，每行查询对应三个键的得分。


---

## 下一课：第 13 课——Q、K、V 的由来和计算

这一课我们先理解了 Attention 的整体工作原理。

下一课专门解决一个核心问题：

**Q、K、V 到底是怎么从 Embedding 向量计算出来的？**

我们会从三个可训练的权重矩阵 $W_Q、W_K、W_V$ 开始，逐步手算矩阵乘法、理解每个向量的维度，以及为什么三个矩阵需要分开学习。

---

[全系列目录](/blog/minimind/course-guide) · [上一课：第 11 课](/blog/minimind/lesson-eleven) · [下一课：第 13 课](/blog/minimind/lesson-thirteen)
