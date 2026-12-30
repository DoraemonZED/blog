---
title: "第 11 课：位置编码与 RoPE"
date: "2026-12-30"
updatedAt: "2026-12-30T03:37:21Z"
author: "Admin"
summary: "MiniMind 大模型训练系列第 11 课 · Transformer 原理：位置编码与 RoPE。涵盖原理、源码或代码实践及知识检查。"
tags: "MiniMind,大模型训练,PyTorch,Transformer 原理"
---

# 第二阶段：Transformer 原理

# 第 11 课：Positional Encoding 与 RoPE——模型如何知道文字的位置？

上一课我们学了 Embedding。

现在，大模型已经可以把文字转换成向量了：

```text
我喜欢你
   ↓ Tokenizer
[12, 35, 68]
   ↓ Embedding
[
  [0.12, 0.35, ...],
  [0.21, 0.42, ...],
  [0.51, 0.16, ...]
]
```

但是，这里出现了一个非常重要的问题：

**模型怎么知道这些 Token 的先后顺序？**

例如：

```text
我喜欢你
你喜欢我
```

这两句话包含的 Token 完全相同，只是顺序不同。

如果模型只拿到三个向量，却不知道它们原本的位置，就很难正确理解句子的结构。

今天我们就来解决这个问题。

---

## 一、为什么 Transformer 需要位置编码？

先回忆一下传统神经网络。

假设输入：

```text
[1, 2, 3]
```

和：

```text
[3, 2, 1]
```

顺序不同，通常会影响计算结果。

但 Transformer 中的 Self-Attention 有一个特殊性质：

**如果不额外提供位置信息，Self-Attention 本身并不知道 Token 原来的顺序。**

我们用一个简单例子理解。

假设三个 Token 的 Embedding 分别是：

```text
我   → A
喜欢 → B
你   → C
```

输入：

```text
[A, B, C]
```

交换位置后：

```text
[C, B, A]
```

如果注意力机制只根据这些向量之间的内容关系计算，它并没有一个天然的机制告诉自己：

- A 原本在第一个位置。
- C 原本在第三个位置。

因此，我们需要额外给模型提供位置信息。

这就是 **Positional Encoding（位置编码）**。

![同样的词元，不同的排列顺序](./p11-position.svg)

## 二、最直观的方式：直接给每个位置一个向量

假设我们有三个 Token：

```text
我 喜欢 你
```

Embedding 后：


$$
X=
\begin{bmatrix}
0.1&0.2&0.3\\
0.4&0.5&0.6\\
0.7&0.8&0.9
\end{bmatrix}
$$


我们额外准备一张位置编码矩阵：


$$
P=
\begin{bmatrix}
0.01&0.02&0.03\\
0.04&0.05&0.06\\
0.07&0.08&0.09
\end{bmatrix}
$$


然后直接相加：


$$
X'=X+P
$$


得到：


$$
X'=
\begin{bmatrix}
0.11&0.22&0.33\\
0.44&0.55&0.66\\
0.77&0.88&0.99
\end{bmatrix}
$$


现在每个 Token 的向量里，不仅包含了 Token 自身的信息，还混入了它所在位置的信息。

例如：

```text
第 1 个 Token = Embedding + 位置 1
第 2 个 Token = Embedding + 位置 2
第 3 个 Token = Embedding + 位置 3
```

这就是最基础的位置编码思路。

但是，位置编码还有不同的实现方式。

## 三、经典方案：Sinusoidal Positional Encoding

Transformer 最初论文《Attention Is All You Need》使用了正弦、余弦函数构造位置编码。

名字叫：

**Sinusoidal Positional Encoding（正弦位置编码）**

听起来有点数学，但原理其实很简单。

它使用不同频率的正弦和余弦波，给不同位置生成不同的向量。

公式：


$$
PE(pos,2i)=
\sin\left(
\frac{pos}{10000^{2i/d}}
\right)
$$



$$
PE(pos,2i+1)=
\cos\left(
\frac{pos}{10000^{2i/d}}
\right)
$$


先别急着记公式，我们拆开看。

| 符号 | 含义 |
|--------|--------|
| pos | Token 所在位置 |
| i | 向量维度的索引 |
| d | Embedding 维度 |
| sin | 正弦函数 |
| cos | 余弦函数 |

为什么同时使用 sin 和 cos？

因为它们可以生成规律变化的数值，并且不同维度使用不同频率。

这样：

- 低维可能变化得比较快。
- 高维可能变化得比较慢。
- 不同位置会形成不同的向量模式。

![不同频率的正弦曲线提供位置特征](./p11-frequencies.svg)

可以把它理解为：

**用不同频率的波形，为每个位置生成一个独特的数字指纹。**

### Python 看看它长什么样

```python
import torch
import math
import matplotlib.pyplot as plt

def positional_encoding(max_len, d_model):
    pe = torch.zeros(max_len, d_model)

    position = torch.arange(
        0, max_len
    ).unsqueeze(1)

    div_term = torch.exp(
        torch.arange(0, d_model, 2)
        * (-math.log(10000.0) / d_model)
    )

    pe[:, 0::2] = torch.sin(
        position * div_term
    )

    pe[:, 1::2] = torch.cos(
        position * div_term
    )

    return pe

pe = positional_encoding(100, 64)

plt.figure(figsize=(12, 5))
plt.imshow(pe.numpy(), aspect="auto")
plt.xlabel("Embedding Dimension")
plt.ylabel("Position")
plt.colorbar()
plt.show()
```

这里生成了：

```text
100 个位置
每个位置 64 维
```

最终矩阵形状：

```python
[100, 64]
```

不过，这种方式只是经典 Transformer 的位置编码方案。

现代 GPT 类模型还有另一种很重要的方式。

---

## 四、现代大模型常用：RoPE 旋转位置编码

(重点)

RoPE 全称：

**Rotary Position Embedding**

中文通常叫旋转位置编码。

很多现代 Decoder-only Transformer 使用 RoPE。

它和刚才的经典位置编码有一个重要区别：

- 传统位置编码：把位置向量加到 Embedding 上。
- RoPE：在 Attention 计算中，对 Query 和 Key 向量进行旋转。

也就是说，RoPE 不是简单地给 Embedding 加一个位置向量。

它改变的是 Attention 中参与计算的 Q、K。

先别急，我们从二维向量开始。

### 1\. 什么叫旋转？

你应该知道二维坐标：


$$
(x,y)
$$


例如：


$$
(1,0)
$$


它可以看作平面上的一个点。

![二维旋转：从 (1,0) 开始](./p11-rotation.svg)

如果把这个点绕原点旋转一个角度 $\theta$，就会得到新的坐标：


$$
x'=x\cos\theta-y\sin\theta
$$



$$
y'=x\sin\theta+y\cos\theta
$$


写成矩阵：


$$
\begin{bmatrix}
x'\\
y'
\end{bmatrix}
=
\begin{bmatrix}
\cos\theta&-\sin\theta\\
\sin\theta&\cos\theta
\end{bmatrix}
\begin{bmatrix}
x\\
y
\end{bmatrix}
$$


这个矩阵叫旋转矩阵。

它能让一个向量在二维平面上旋转。

### 2\. RoPE 把这个思想用到 Token 向量上

假设某个 Token 的 Query 向量是：


$$
q=
\begin{bmatrix}
1\\
0
\end{bmatrix}
$$


如果它位于第 0 个位置，我们让它旋转 0 度：


$$
R(0)q=
\begin{bmatrix}
1\\
0
\end{bmatrix}
$$


如果它位于第 1 个位置，让它旋转 30 度：


$$
R(30^\circ)q=
\begin{bmatrix}
0.866\\
0.5
\end{bmatrix}
$$


如果它位于第 2 个位置，让它旋转 60 度：


$$
R(60^\circ)q=
\begin{bmatrix}
0.5\\
0.866
\end{bmatrix}
$$


于是：

同一个向量，在不同位置会产生不同的旋转结果。

这就把位置信息注入了向量。

![同一向量在不同位置旋转不同角度](./p11-rope-positions.svg)

### 3\. 为什么 RoPE 要作用于 Q 和 K？

这是最关键的地方。

先回忆 Attention 的核心计算：


$$
Attention(Q,K,V)
=
Softmax\left(
\frac{QK^T}{\sqrt{d_k}}
\right)V
$$


其中：

- Q：Query，查询向量。
- K：Key，键向量。
- V：Value，值向量。

我们现在重点看：


$$
QK^T
$$


它实际上是在计算 Query 和 Key 之间的相似程度。

假设：

- 第 2 个 Token 的 Query。
- 第 5 个 Token 的 Key。

如果我们分别对它们进行旋转：


$$
q'=R(2\theta)q
$$



$$
k'=R(5\theta)k
$$


计算内积：


$$
(q')^Tk'
$$


利用旋转矩阵的性质：


$$
R(a)^TR(b)=R(b-a)
$$


可以得到：


$$
(q')^Tk'
=
q^TR(3\theta)k
$$


注意这里出现了：


$$
5-2=3
$$


也就是说，两个向量旋转之后的内积，和它们的位置差有关。

**RoPE 的核心价值：让 Attention 的计算能够感知两个 Token 之间的相对位置。**

这比单纯记住某个位置的编号更有意义。

### 4\. 为什么要多个旋转频率？

刚才我们只演示了二维向量。

真实 Transformer 的 Head Dimension 通常远大于 2。

假设：

```text
head_dim = 8
```

RoPE 会把它分成 4 组二维向量：

```text
[x0, x1]
[x2, x3]
[x4, x5]
[x6, x7]
```

每一组使用不同的旋转频率。

这样模型就能同时获得不同尺度的位置变化信息。

它的核心公式可以写成：


$$
\theta_i=10000^{-2i/d}
$$


对于位置 $pos$，旋转角度：


$$
\alpha_{pos,i}=pos\cdot\theta_i
$$


每一组二维向量都根据自己的角度旋转。

真实模型也可能调整基频、频率缩放方式等参数，例如不同版本的 RoPE 变体。

---

## 五、RoPE 的 Python 实验

我们自己写一个简单版本。

先不涉及多头注意力，只看二维向量旋转。

```python
import torch
import math

def rotate_2d(x, position, theta):
    angle = position * theta

    cos = math.cos(angle)
    sin = math.sin(angle)

    rotation = torch.tensor([
        [cos, -sin],
        [sin,  cos]
    ], dtype=torch.float32)

    return rotation @ x

q = torch.tensor([1.0, 0.0])

theta = math.pi / 6  # 30 度

for position in range(4):
    result = rotate_2d(q, position, theta)

    print(
        f"位置 {position}:",
        result.tolist()
    )
```

你会看到：

```text
位置 0: [1.0, 0.0]
位置 1: [0.866, 0.5]
位置 2: [0.5, 0.866]
位置 3: [0.0, 1.0]
```

这里我们让每个位置多旋转 30 度。

实际 RoPE 不会只使用一个固定角度，而是不同二维维度使用不同频率。

### 再看一下 RoPE 的输入输出形状

假设：

```python
q.shape = [2, 4, 8]
k.shape = [2, 4, 8]
```

可以理解为：

- Batch Size = 2。
- 序列长度 = 4。
- Head Dimension = 8。

RoPE 处理后：

```python
q_rotated.shape = [2, 4, 8]
k_rotated.shape = [2, 4, 8]
```

**形状没有变化，只是里面的数值发生了旋转。**

这点非常重要。

---

## 六、RoPE 和传统位置编码对比

| 对比 | Sinusoidal PE | RoPE |
|--------|--------|--------|
| 位置处理 | 生成位置向量 | 旋转 Q、K |
| 主要操作 | Embedding + PE | Q、K 旋转 |
| 是否影响 Attention | 间接影响 | 直接影响 QK 计算 |
| 位置关系 | 编码绝对位置 | Attention 中体现相对位置 |
| 常见场景 | 原始 Transformer | 现代 GPT 类模型 |

注意：RoPE 也依赖位置索引，并不是完全不使用绝对位置。它通过位置相关的旋转，让注意力内积体现相对位置信息。

## 七、结合 MiniMind：我们后面会看到什么？

后面阅读 MiniMind 源码时，你大概率会看到类似这样的代码：

```python
# 伪代码：展示核心思路，并非 MiniMind 原始实现

q = apply_rotary_emb(q, cos, sin)
k = apply_rotary_emb(k, cos, sin)

scores = q @ k.transpose(-2, -1)
```

你现在应该能看懂它在做什么了：

1. 先计算 Q、K。
2. 根据 Token 位置准备 cos、sin。
3. 对 Q、K 应用旋转位置编码。
4. 再计算 Q 和 K 的相似度。
5. 进入 Softmax 和 Value 加权计算。

这就是 RoPE 在 Transformer 中的位置。

---

## 八、本课知识总结

今天建立三个关键认知：

**第一：为什么需要位置编码？**

因为 Self-Attention 本身没有天然的顺序感知机制，需要额外提供位置信息。

**第二：传统位置编码怎么做？**

生成位置向量，然后加到 Token Embedding 上。

**第三：RoPE 怎么做？**

把 Q、K 的向量分成二维小组，根据 Token 位置进行旋转，使 Attention 的内积能够感知相对位置。

完整流程：

Token IDs

Embedding

Transformer Block

**Attention**

**Q**

旋转

**K**

旋转

**V**

不旋转

Q、K 旋转后参与注意力计算

---

## 九、知识小测

**第 11 课离线自测（补写）**

1. 为何普通 Self-Attention 还需要位置信息？
2. 传统位置编码怎样作用于输入？
3. (1,0) 逆时针转90°是什么？
4. RoPE 一般作用于哪两个向量？
5. 为何旋转频率存在多组？
6. 缓存已有5个位置，追加一个 token 的零基位置？

### 参考答案与解析

1. 它对词元顺序没有独立的绝对位置编码，模型需要位置关系。
2. 通常把位置向量加到 token embedding。
3. (0,1)。
4. Q、K，不直接旋转V。
5. 不同频率让不同维度表达不同尺度的位置关系。
6. 5，不应重置为0。


---

## 下一课：第 12 课——Self-Attention 注意力机制

这是 Transformer 最核心的部分之一。

我们会从一个问题开始：

**当模型读到「苹果」时，它怎么判断当前应该关注前面的哪些 Token？**

下一课会完整讲解：

1. Attention 到底在计算什么？
2. Q、K、V 分别代表什么？
3. 为什么要计算 Q 和 K 的相似度？
4. Softmax 在 Attention 中起什么作用？
5. Attention 最终如何根据权重组合 V？

然后再专门拆解 Q、K、V 的数学计算。

---

[全系列目录](/blog/minimind/course-guide) · [上一课：第 10 课](/blog/minimind/lesson-ten) · [下一课：第 12 课](/blog/minimind/lesson-twelve)
