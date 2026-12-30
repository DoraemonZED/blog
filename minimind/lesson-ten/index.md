---
title: "第 10 课：Embedding：Token ID 如何变成向量"
date: "2026-12-30"
updatedAt: "2026-12-30T03:37:21Z"
author: "Admin"
summary: "MiniMind 大模型训练系列第 10 课 · Transformer 原理：Embedding：Token ID 如何变成向量。涵盖原理、源码或代码实践及知识检查。"
tags: "MiniMind,大模型训练,PyTorch,Transformer 原理"
---

# 第二阶段：Transformer 原理

# 第 10 课：Embedding——Token ID 如何变成向量？

上一课我们学了 Tokenizer。

它把用户输入的文字：

```text
我喜欢机器学习
```

转换成数字：

```python
[12, 35, 108, 206]
```

但这里有一个问题：

**为什么这些整数就能被神经网络理解？**

例如，数字 12 和数字 206，本身并没有任何语义。

模型怎么知道 12 代表什么，206 又代表什么？

这就要靠今天的主角：**Embedding（嵌入层）**。

## 一、先理解 Embedding 在做什么

Embedding 的核心作用：

**把离散的 Token ID，转换成连续的向量。**

例如：

```text
Token ID：12
      ↓
Embedding
      ↓
[0.12, -0.35, 0.28, 0.91]
```

原来一个 Token 只有一个整数，现在变成了一个包含多个数字的向量。

为什么要这样做？

因为神经网络擅长处理向量和矩阵运算，而不是直接处理离散的编号。

而且，向量有一个非常重要的特点：

它可以通过训练逐渐学习到有用的特征。

![Embedding：编号选择权重表中的行](./p10-embedding-lookup.svg)

## 二、Embedding 本质上就是查表

我们先不讲复杂的神经网络，直接看一个例子。

假设词表只有 5 个 Token：

| Token ID | Token |
|--------|--------|
| 0 | 我 |
| 1 | 喜欢 |
| 2 | 机器 |
| 3 | 学习 |
| 4 | 人工智能 |

假设我们希望每个 Token 对应一个 3 维向量。

那么 Embedding 就是一张矩阵：


$$
E\in\mathbb{R}^{5\times3}
$$


其中：

- 5：词表大小 `vocab_size`。
- 3：向量维度 `embedding_dim`。

例如：


$$
E=
\begin{bmatrix}
0.1&0.2&0.3\\
0.4&0.5&0.6\\
0.7&0.8&0.9\\
0.2&0.3&0.4\\
0.5&0.6&0.7
\end{bmatrix}
$$


这就是 Embedding 矩阵。

每一行对应一个 Token ID。

**Embedding 矩阵 E**

5 个 Token，每个 Token 对应 3 个数字

| **Token ID** | **对应向量** |
|--------|--------|

假设输入：

```python
[2]
```

Embedding 就取矩阵的第 2 行：


$$
E[2]=[0.7,0.8,0.9]
$$


这就是所谓的 **Embedding Lookup（向量查表）**。

注意：这里的 Token ID 是从 0 开始的，所以 ID 为 2 对应第三行。

## 三、为什么要升维？

你可能会问：

原来一个 Token 只有一个整数，为什么要变成 3 维、768 维甚至 2048 维？

因为一个整数只能表示一个编号，无法充分表达 Token 在模型中需要学习的特征。

我们可以把向量理解为一组可学习的特征坐标。

例如，假设只有 3 个维度：

```text
[0.8, 0.1, 0.6]
```

这三个维度可以被模型逐渐调整，用来表达不同的特征。

但注意：

- 第一个维度不一定代表某种固定语义。
- 第二个维度也不一定代表某个具体概念。
- 不能简单地认为某个维度就是「情感」或「动物」。

它们通常是模型在训练中自动学出来的分布式表示。

为什么维度越多通常越有表达能力？

因为模型有更多可以调整的参数空间，能够学习更丰富的表示。

不过，维度越大也意味着更多参数、显存和计算开销，并不是无限增大就一定更好。

### 用 MNIST 做个类比

上一阶段，我们输入一张 MNIST 图片：

```text
784 个像素
```

经过第一层：

```python
nn.Linear(784, 256)
```

就得到 256 维向量。

而 LLM 的流程不同：

```text
Token ID
   ↓
Embedding Lookup
   ↓
hidden_size 维向量
```

MNIST 是通过矩阵乘法把 784 个像素映射到 256 维。

Embedding 则是根据 ID 直接取出对应的一行向量。

这两种方式不要混淆。

## 四、Embedding 矩阵是怎么训练出来的？

这是本课最关键的部分。

刚才我们举例的矩阵：


$$
E=
\begin{bmatrix}
0.1&0.2&0.3\\
0.4&0.5&0.6\\
0.7&0.8&0.9\\
0.2&0.3&0.4\\
0.5&0.6&0.7
\end{bmatrix}
$$


这些数字从哪里来？

**最开始通常是随机初始化的，然后通过训练不断更新。**

举个简单例子。

假设：

```text
输入 Token ID = 2
```

查表得到：

```text
[0.7, 0.8, 0.9]
```

这个向量进入 Transformer，最终模型预测下一个 Token。

假设真实答案是 Token ID 4，但模型预测错误，产生了 Loss。

反向传播时，梯度会沿着计算图传回来。

其中就包括 Embedding 向量的梯度。

于是优化器会更新对应的参数：


$$
E_{new}=E_{old}-\eta\nabla E
$$


这里：

- $E_{old}$：原来的 Embedding 矩阵。
- $\eta$：学习率。
- $\nabla E$：Loss 对 Embedding 参数的梯度。

例如某一行原来是：


$$
[0.7,0.8,0.9]
$$


对应梯度是：


$$
[0.1,-0.2,0.3]
$$


学习率为 0.1，那么更新后：


$$
\begin{aligned}
E_{new}
&=[0.7,0.8,0.9]\\
&-0.1[0.1,-0.2,0.3]\\
&=[0.69,0.82,0.87]
\end{aligned}
$$


这样，Embedding 就参与了模型训练。

当然，真实模型中还有很多层，梯度需要经过整个 Transformer 的反向传播才能计算出来。

**Embedding 不是提前写好语义的字典，而是一组通过训练学习出来的参数。**

## 五、用 PyTorch 实际操作

PyTorch 提供了专门的 Embedding 层：

```python
nn.Embedding(num_embeddings, embedding_dim)
```

两个参数分别是：

- `num_embeddings`：词表大小。
- `embedding_dim`：每个 Token 的向量维度。

我们直接运行一个小例子。

### 1\. 创建 Embedding

```python
import torch
import torch.nn as nn

# 词表大小 5，每个 Token 对应 3 维向量
embedding = nn.Embedding(
    num_embeddings=5,
    embedding_dim=3
)

print(embedding.weight)
```

这里：

```python
embedding.weight.shape
```

输出：

```text
torch.Size([5, 3])
```

这就是刚才讲的 5×3 矩阵。

### 2\. 输入 Token ID

```python
token_ids = torch.tensor([0, 2, 4])

vectors = embedding(token_ids)

print(vectors)
print(vectors.shape)
```

输出形状：

```text
torch.Size([3, 3])
```

为什么是 `[3, 3]`？

因为：

- 输入有 3 个 Token。
- 每个 Token 对应 3 维向量。

所以最终得到 3 行、每行 3 个数字。

### 3\. 输入一个句子

假设一句话经过 Tokenizer 后：

```python
token_ids = torch.tensor([
    [0, 1, 2, 3],
    [2, 3, 4, 1]
])
```

这里有两个句子，每个句子 4 个 Token。

执行：

```python
vectors = embedding(token_ids)

print(vectors.shape)
```

输出：

```text
torch.Size([2, 4, 3])
```

这三个维度非常重要：

**Embedding 输出 Tensor**

#
$$2, 4, 3$$


---

**2** Batch Size：2 个句子

**4** Sequence Length：每句 4 个 Token

**3** Embedding Dimension：每个 Token 3 维

以后我们学习 Transformer 的 Attention 时，会频繁看到类似的 Tensor 形状。

## 六、真实大模型的 Embedding 有多大？

现在把刚才的玩具例子换成大模型。

假设某个模型配置：

```python
vocab_size = 6400
hidden_size = 512
```

那么 Embedding 矩阵就是：


$$
E\in\mathbb{R}^{6400\times512}
$$


参数量：


$$
6400\times512=3,276,800
$$


也就是说，仅 Embedding 就有约 328 万个参数。

如果每个参数使用 FP32（4 字节）：


$$
3,276,800\times4
=13,107,200\text{ Bytes}
$$


大约是 12.5 MiB。

如果使用 BF16 或 FP16，则参数本身约占一半空间。

这也解释了为什么词表大小和向量维度会直接影响模型规模。

## 七、一个容易忽略的知识：输入 Embedding 和输出层

我们现在已经知道：

```text
Token ID
   ↓
Embedding
   ↓
向量
   ↓
Transformer
```

那么模型最后怎么预测下一个 Token？

模型最终会产生一个向量，经过输出层转换成词表大小的 Logits。

假设词表大小为 6400：

```text
Transformer 输出
      ↓
Linear(hidden_size, 6400)
      ↓
6400 个 Logits
      ↓
Softmax
      ↓
6400 个 Token 的概率
```

有些 GPT 类模型会让输入 Embedding 矩阵和输出层权重共享，这叫 **Weight Tying（权重绑定）**。

但不是所有模型都这样做。

后面我们学习 MiniMind 源码时，会检查它是否共享这部分参数。

---

## 八、本课知识总结

今天最重要的是理解这张图：

**Token IDs**


$$12, 35, 108, 206$$


**Embedding 矩阵**

$E\in\mathbb{R}^{vocab\_size\times hidden\_size}$

**Embedding Vectors**

每个 Token 对应一个 hidden\_size 维向量

**Transformer**

记住四句话：

1. Embedding 本质上是一张可训练的矩阵。
2. Token ID 是行索引，Embedding 通过查表取出对应向量。
3. 向量维度通常就是模型的 `hidden_size`。
4. Embedding 参数会通过反向传播不断更新。

## 九、知识小测

**第 10 课离线自测（补写）**

1. 词表6400、hidden_size=512，Embedding 形状？
2. ID=12 如何得到向量？
3. 输入 [2,4] 经过 Embedding 输出什么形状？
4. 同一 ID 在两个位置的初始 embedding 是否相同？
5. Embedding 权重是谁学习的？
6. Weight Tying 是什么？

### 参考答案与解析

1. [6400,512]。
2. 读取 Embedding 权重的第12行（零基索引）。
3. [2,4,512]，假设隐藏宽512。
4. 在纯查表阶段相同，后续位置与上下文会使表示改变。
5. 梯度通过反向传播抵达词表中的相关参数，优化器更新。
6. Embedding 与 LM Head 共享同一个参数矩阵，减少独立参数。


---

## 下一课：第 11 课——Positional Encoding / RoPE

我们已经解决了两个问题：

- 文字怎么变成数字？Tokenizer。
- 数字怎么变成向量？Embedding。

但还剩一个关键问题：

假设有两个句子：

```text
我喜欢你
你喜欢我
```

它们包含的 Token 都一样，只是顺序不同。

**模型怎么知道哪个 Token 在前面，哪个 Token 在后面？**

下一课我们学习位置编码，以及现代大语言模型广泛使用的 RoPE（旋转位置编码）。

---

[全系列目录](/blog/minimind/course-guide) · [上一课：第 09 课](/blog/minimind/lesson-nine) · [下一课：第 11 课](/blog/minimind/lesson-eleven)
