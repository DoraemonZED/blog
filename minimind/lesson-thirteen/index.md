---
title: "第 13 课：Q、K、V 的由来和计算"
date: "2026-12-30"
updatedAt: "2026-12-30T03:37:21Z"
author: "Admin"
summary: "MiniMind 大模型训练系列第 13 课 · Transformer 原理：Q、K、V 的由来和计算。涵盖原理、源码或代码实践及知识检查。"
tags: "MiniMind,大模型训练,PyTorch,Transformer 原理"
---

# 第二阶段：Transformer 原理

# 第 13 课：Q、K、V 的由来和计算

上一课我们学习了 Self-Attention 的完整公式：


$$
Attention(Q,K,V)=
Softmax\left(\frac{QK^T}{\sqrt{d_k}}\right)V
$$


我们知道：

- Q：Query，查询。
- K：Key，键。
- V：Value，值。

但还有一个关键问题没有解决：

**Q、K、V 到底是怎么来的？为什么需要三个不同的向量？**

今天我们从最基础的矩阵乘法开始，把它们彻底搞明白。

---

## 一、Q、K、V 都来自 Embedding

先回顾之前的流程：

```text
原始文本
   ↓
Tokenizer
   ↓
Token IDs
   ↓
Embedding
   ↓
Token 向量
   ↓
Self-Attention
```

假设用户输入：

```text
我 喜欢 你
```

经过 Embedding 后，我们得到三个向量：


$$
X=
\begin{bmatrix}
1&2&3\\
4&5&6\\
7&8&9
\end{bmatrix}
$$


为了方便手算，假设每个 Token 只有 3 维。

这里：

- 第一行代表「我」。
- 第二行代表「喜欢」。
- 第三行代表「你」。

那么：


$$
X\in\mathbb{R}^{3\times3}
$$


注意，真实大模型中通常有几百到几千维，我们现在只是用 3 维做演示。

### Q、K、V 是怎么产生的？

它们不是 Tokenizer 生成的，也不是 Embedding 直接提供的。

而是通过三个不同的线性变换得到：


$$
Q=XW_Q
$$



$$
K=XW_K
$$



$$
V=XW_V
$$


其中：

- $W_Q$：Query 的权重矩阵。
- $W_K$：Key 的权重矩阵。
- $W_V$：Value 的权重矩阵。

这三个矩阵都是模型需要训练的参数。

![同一词元表示，经三套不同参数投影](./p13-qkv.svg)

你可以先把它们理解成三个不同的加工器：

**输入 X：Token Embedding**

**WQ**

**Q**

**WK**

**K**

**WV**

**V**

同一个输入 X，经过不同权重矩阵，就会得到不同的结果。

## 二、为什么要分别计算 Q、K、V？

先用一个生活中的例子理解。

假设你去图书馆找资料。

- Q：你想找什么？
- K：每本书的标签、索引信息。
- V：书里真正的内容。

例如：

你想找「机器学习」相关资料。

Q 表示你的查询需求。

每本书的 K 表示它是否与查询匹配。

当某本书匹配程度高时，你就会重点读取它的 V，也就是书的实际内容。

映射到 Attention：

| 角色 | 作用 |
|--------|--------|
| Q | 表达当前 Token 的查询需求 |
| K | 提供用于匹配的特征 |
| V | 提供真正要聚合的信息 |

为什么不直接用同一个向量？

因为模型需要学习不同的表示方式：

- 什么样的信息适合拿来查询？
- 什么样的信息适合被匹配？
- 什么样的信息应该传递给其他 Token？

如果全部使用同一组权重，模型的表达能力就会受到限制。

**三个矩阵让模型能够分别学习查询、匹配和信息传递的表示。**

---

## 三、手算一次 Q、K、V

这是今天最重要的数学部分。

假设输入：


$$
X=
\begin{bmatrix}
1&2\\
3&4
\end{bmatrix}
$$


现在我们把维度简化为 2。

三个权重矩阵假设为：


$$
W_Q=
\begin{bmatrix}
1&0\\
0&2
\end{bmatrix}
$$



$$
W_K=
\begin{bmatrix}
1&1\\
0&1
\end{bmatrix}
$$



$$
W_V=
\begin{bmatrix}
2&0\\
0&1
\end{bmatrix}
$$


这些数字只是为了演示，真实训练中权重由优化器不断调整。

### 1\. 计算 Q

公式：


$$
Q=XW_Q
$$


代入：


$$
Q=
\begin{bmatrix}
1&2\\
3&4
\end{bmatrix}
\begin{bmatrix}
1&0\\
0&2
\end{bmatrix}
$$


矩阵乘法：

第一行：


$$
[1,2]\times W_Q=[1,4]
$$


第二行：


$$
[3,4]\times W_Q=[3,8]
$$


得到：


$$
Q=
\begin{bmatrix}
1&4\\
3&8
\end{bmatrix}
$$


### 2\. 计算 K

公式：


$$
K=XW_K
$$


代入：


$$
K=
\begin{bmatrix}
1&2\\
3&4
\end{bmatrix}
\begin{bmatrix}
1&1\\
0&1
\end{bmatrix}
$$


第一行：


$$
[1,2]\times W_K=[1,3]
$$


第二行：


$$
[3,4]\times W_K=[3,7]
$$


得到：


$$
K=
\begin{bmatrix}
1&3\\
3&7
\end{bmatrix}
$$


### 3\. 计算 V

公式：


$$
V=XW_V
$$


代入：


$$
V=
\begin{bmatrix}
1&2\\
3&4
\end{bmatrix}
\begin{bmatrix}
2&0\\
0&1
\end{bmatrix}
$$


得到：


$$
V=
\begin{bmatrix}
2&2\\
6&4
\end{bmatrix}
$$


现在我们得到了：


$$
Q=
\begin{bmatrix}
1&4\\
3&8
\end{bmatrix}
$$



$$
K=
\begin{bmatrix}
1&3\\
3&7
\end{bmatrix}
$$



$$
V=
\begin{bmatrix}
2&2\\
6&4
\end{bmatrix}
$$


到这里，Q、K、V 的来源就清楚了。

---

## 四、Q 和 K 如何计算注意力分数？

上一课我们讲过：


$$
Scores=QK^T
$$


现在直接代入刚才计算出来的 Q 和 K。

首先：


$$
K^T=
\begin{bmatrix}
1&3\\
3&7
\end{bmatrix}
$$


转置后：


$$
K^T=
\begin{bmatrix}
1&3\\
3&7
\end{bmatrix}
$$


这里这个矩阵恰好是对称的，所以转置前后看起来一样。

然后：


$$
QK^T=
\begin{bmatrix}
1&4\\
3&8
\end{bmatrix}
\begin{bmatrix}
1&3\\
3&7
\end{bmatrix}
$$


计算：

第一行第一列：


$$
1\times1+4\times3=13
$$


第一行第二列：


$$
1\times3+4\times7=31
$$


第二行第一列：


$$
3\times1+8\times3=27
$$


第二行第二列：


$$
3\times3+8\times7=65
$$


最终：


$$
Scores=
\begin{bmatrix}
13&31\\
27&65
\end{bmatrix}
$$


这就是每个 Token 的 Q 与其他 Token 的 K 之间的点积结果。

再经过：


$$
Attention=Softmax\left(
\frac{Scores}{\sqrt2}
\right)V
$$


就能得到最终的注意力输出。

你会发现：

**Q 和 K 负责决定关注谁，V 负责决定从对方那里获取什么信息。**

---

## 五、Q、K、V 的矩阵维度怎么理解？

现在进入实际大模型中的维度问题。

假设：

```python
batch_size = 2
seq_len = 4
hidden_size = 512
```

输入：


$$
X:[2,4,512]
$$


可以理解为：

- 2 个句子。
- 每个句子 4 个 Token。
- 每个 Token 512 维。

假设 Q、K、V 都映射到 512 维：

```python
W_Q.shape = [512, 512]
W_K.shape = [512, 512]
W_V.shape = [512, 512]
```

那么：


$$
Q=XW_Q
$$



$$
K=XW_K
$$



$$
V=XW_V
$$


输出形状都是：

```text
[2, 4, 512]
```

因为最后一个维度还是 512。

### 为什么矩阵形状是 512×512？

回忆一下之前学习的 `nn.Linear`：

```python
nn.Linear(512, 512)
```

PyTorch 内部的权重形状：

```text
[512, 512]
```

实际计算相当于：


$$
Y=XW^T+b
$$


而在数学公式中，我们经常把它写成：


$$
Y=XW
$$


只是矩阵存储和记号习惯不同。

另外，真实模型里的 Q、K、V 线性层通常还包含 Bias 或者不包含 Bias，取决于具体架构。

---

## 六、Q、K、V 是怎么训练的？

你可能已经发现：


$$
W_Q,\quad W_K,\quad W_V
$$


都是模型参数。

那它们怎么学会什么是好的查询、匹配和信息表示？

其实和前面学习的神经网络训练完全一样。

假设模型训练数据：

```text
输入：我喜欢
目标：学习
```

前向传播：

```text
Embedding
   ↓
计算 Q、K、V
   ↓
Attention
   ↓
Transformer
   ↓
预测下一个 Token
   ↓
Loss
```

反向传播：

```text
Loss
   ↓
计算梯度
   ↓
更新 WQ、WK、WV
```

更新公式：


$$
W_{new}=W_{old}-\eta\nabla W
$$


所以 Q、K、V 的权重不是人工写好的规则。

它们会随着大量训练数据不断调整。

**模型通过预测下一个 Token 的任务，逐渐学会怎样组织注意力。**

---

## 七、用 PyTorch 完整实现 Q、K、V

现在把前面的数学过程写成代码。

```python
import torch
import torch.nn as nn

# 2 个 Token，每个 Token 2 维
X = torch.tensor([
    [1.0, 2.0],
    [3.0, 4.0]
])

# 三个线性层
W_Q = nn.Linear(2, 2, bias=False)
W_K = nn.Linear(2, 2, bias=False)
W_V = nn.Linear(2, 2, bias=False)

# 手动设置权重，方便对照上面的计算
with torch.no_grad():
    W_Q.weight.copy_(torch.tensor([
        [1.0, 0.0],
        [0.0, 2.0]
    ]))

    W_K.weight.copy_(torch.tensor([
        [1.0, 0.0],
        [1.0, 1.0]
    ]))

    W_V.weight.copy_(torch.tensor([
        [2.0, 0.0],
        [0.0, 1.0]
    ]))

# 计算 Q、K、V
Q = W_Q(X)
K = W_K(X)
V = W_V(X)

print("Q:")
print(Q)

print("K:")
print(K)

print("V:")
print(V)
```

这里需要注意 PyTorch 的权重存储方式：

`nn.Linear(2, 2)` 的 `.weight` 形状是 `[2, 2]`，执行时相当于输入乘以权重的转置。

所以我们设置的矩阵是按照 PyTorch 实际存储方向填写的。

接下来完成 Attention：

```python
import torch.nn.functional as F
import math

scores = Q @ K.T

scores = scores / math.sqrt(K.size(-1))

weights = F.softmax(scores, dim=-1)

output = weights @ V

print("Attention Weights:")
print(weights)

print("Output:")
print(output)
```

到这里，我们就自己实现了：

1. 输入向量。
2. 三个独立线性层。
3. Q、K、V。
4. 注意力分数。
5. Softmax 权重。
6. V 加权输出。

---

## 八、本课最重要的知识总结

**Q、K、V 的完整产生过程**

**Embedding 输出 X**

$W_Q$

**Q**

$W_K$

**K**

$W_V$

**V**

---

**Attention 计算**


$$
Softmax\left(\frac{QK^T}{\sqrt{d_k}}\right)V
$$


Q、K 决定注意力权重，V 提供被加权汇总的信息。

记住这三个公式：


$$
\boxed{Q=XW_Q}
$$



$$
\boxed{K=XW_K}
$$



$$
\boxed{V=XW_V}
$$


它们就是 Q、K、V 的来源。

---

## 九、知识小测

**第 13 课离线自测（补写）**

1. Q、K、V 从哪里来？
2. 为什么三个投影矩阵不同？
3. X=[3,4]、W_Q=[4,2]，Q 形状？
4. 权重与 Q 向量是不是同一个张量？
5. QKᵀ 的一个标量表示什么？
6. Attention 如何最终使用 V？

### 参考答案与解析

1. 由同一输入 X 分别乘可训练矩阵 W_Q、W_K、W_V。
2. 查询、匹配和被汇总内容扮演不同角色，独立学习更灵活。
3. [3,2]。
4. 不是，Q 是当前输入和权重计算得到的激活。
5. 某查询与某键的点积；还要缩放、遮挡和归一化。
6. 把每个查询的概率权重乘对应 V 并求和。


---

## 下一课：第 14 课——Multi-Head Attention 多头注意力

现在我们知道了一个 Attention Head 是怎么工作的。

但为什么现代 Transformer 不只使用一个注意力头，而是使用多个？

下一课我们会学习：

1. 为什么需要多个 Attention Head？
2. 多个 Head 如何并行计算？
3. `hidden_size` 如何拆分成多个 `head_dim`？
4. 多头输出如何拼接？
5. PyTorch 如何实现 Multi-Head Attention？

这节课会把之前的 Q、K、V 和矩阵维度知识串起来。

---

[全系列目录](/blog/minimind/course-guide) · [上一课：第 12 课](/blog/minimind/lesson-twelve) · [下一课：第 14 课](/blog/minimind/lesson-fourteen)
