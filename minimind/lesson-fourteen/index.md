---
title: "第 14 课：Multi-Head Attention 多头注意力"
date: "2026-12-30"
updatedAt: "2026-12-30T03:37:21Z"
author: "Admin"
summary: "MiniMind 大模型训练系列第 14 课 · Transformer 原理：Multi-Head Attention 多头注意力。涵盖原理、源码或代码实践及知识检查。"
tags: "MiniMind,大模型训练,PyTorch,Transformer 原理"
---

# 第二阶段：Transformer 原理

# 第 14 课：Multi-Head Attention（多头注意力）

上一课我们已经知道：


$$
Q=XW_Q,\quad K=XW_K,\quad V=XW_V
$$


然后通过：


$$
Attention(Q,K,V)=Softmax\left(\frac{QK^T}{\sqrt{d_k}}\right)V
$$


得到注意力输出。

但这里有一个问题：

**为什么 Transformer 不只使用一个 Attention，而是要使用多个 Attention Head？**

这就是今天要解决的问题。

## 一、单头注意力有什么局限？

假设输入一句话：

> 小明用苹果手机拍了一张苹果树的照片。

这里有两个「苹果」：

- 苹果手机：苹果是品牌。
- 苹果树：苹果是水果。

模型理解这句话时，可能需要关注不同关系：

- 「苹果手机」中的苹果与手机有什么关系？
- 「苹果树」中的苹果与树有什么关系？
- 「小明」与「拍照」有什么关系？

如果只有一个 Attention Head，它需要在同一套 Q、K、V 表示空间中完成所有注意力计算。

这当然可以学习复杂关系，但表达能力和学习方式会受到限制。

于是 Transformer 使用多个 Head：

![多头注意力：在不同表示子空间并行计算](./p14-multihead.svg)

可以把它理解为：

- Head 1：学习一种信息关系。
- Head 2：学习另一种信息关系。
- Head 3：学习另一种信息关系。
- Head 4：学习另一种信息关系。

每个 Head 都有自己独立的 Q、K、V 投影参数。

注意：这只是帮助理解的例子。实际模型不会人为规定某个 Head 专门负责语法或语义，而是通过训练自行形成不同的关注模式。

## 二、多个 Head 是怎么计算的？

假设：

```python
hidden_size = 8
num_heads = 4
```

那么每个 Head 分到的维度是：


$$
head\_dim=\frac{hidden\_size}{num\_heads}
$$


代入：


$$
head\_dim=\frac{8}{4}=2
$$


也就是说：

原本每个 Token 有 8 个特征维度，现在拆成 4 组，每组 2 维。

**一个 Token 的 8 维向量**

**拆成 4 个 Head，每个 2 维**

这里只是展示向量维度的拆分方式，不代表真实模型会按这种特征顺序分组。

每个 Head 都会独立执行一次 Attention：


$$
Head_i=Attention(Q_i,K_i,V_i)
$$


例如：


$$
Head_1=Attention(Q_1,K_1,V_1)
$$



$$
Head_2=Attention(Q_2,K_2,V_2)
$$


一直到：


$$
Head_4=Attention(Q_4,K_4,V_4)
$$


最后把所有 Head 的结果拼接起来：


$$
MultiHead=Concat(Head_1,Head_2,\ldots,Head_4)
$$


再经过一个输出投影矩阵：


$$
Output=MultiHead\cdot W_O
$$


这就是多头注意力的核心结构。

## 三、为什么每个 Head 不需要完整的 512 维？

这是一个非常重要的问题。

假设真实模型：

```python
hidden_size = 512
num_heads = 8
```

那么：


$$
head\_dim=\frac{512}{8}=64
$$


每个 Head 只处理 64 维。

8 个 Head 并行工作：

**输入 X**

# 512 维

**Concat 拼接**

# 512 维

**输出投影 Wₒ**

# 512 维

为什么这样设计？

因为多头注意力希望同时学习不同的信息关系，又不希望每个 Head 都使用完整的 512 维。

如果每个 Head 都使用 512 维，8 个 Head 的计算和参数成本会大幅增加。

采用 64 维拆分后，所有 Head 的总维度仍然是：


$$
8\times64=512
$$


因此，在常见的标准 MHA 配置下，Q、K、V 的投影总维度仍然是 hidden\_size。

## 四、完整的张量形状变化

这一部分在以后阅读 MiniMind 源码时非常重要。

假设：

```python
B = 2       # Batch Size
T = 4       # Token 数量
C = 512     # Hidden Size
H = 8       # Head 数量
D = 64      # Head Dim
```

### 第一步：输入


$$
X:[B,T,C]
$$


实际形状：

```text
[2, 4, 512]
```

### 第二步：生成 Q、K、V


$$
Q=XW_Q
$$



$$
K=XW_K
$$



$$
V=XW_V
$$


三个结果都是：

```text
[2, 4, 512]
```

### 第三步：拆分 Head

把最后一个 512 维拆成：

```text
8 个 Head × 每个 Head 64 维
```

形状变成：

```text
[2, 4, 8, 64]
```

### 第四步：交换维度

为了方便批量计算 Attention，需要把 Head 维度移动到前面：

```text
[2, 4, 8, 64]
       ↓ transpose
[2, 8, 4, 64]
```

现在：

- 2：Batch。
- 8：Head。
- 4：Token 数量。
- 64：每个 Head 的向量维度。

### 第五步：计算注意力分数


$$
Scores=QK^T
$$


注意这里的 K 需要对最后两个维度转置。

形状：

```text
Q: [2, 8, 4, 64]
K: [2, 8, 4, 64]
Kᵀ:[2, 8, 64, 4]
```

相乘：

```text
[2, 8, 4, 64]
          ×
[2, 8, 64, 4]
          ↓
[2, 8, 4, 4]
```

为什么最后是 `[4,4]`？

因为 4 个 Token 要分别计算与另外 4 个 Token 的注意力分数。

### 第六步：乘以 V


$$
Output=Softmax(Scores)V
$$


形状：

```text
[2, 8, 4, 4]
       ×
[2, 8, 4, 64]
       ↓
[2, 8, 4, 64]
```

### 第七步：合并 Head

先把 Head 和向量维度合并：

```text
[2, 8, 4, 64]
       ↓
[2, 4, 8, 64]
       ↓
[2, 4, 512]
```

最后经过输出投影：

```text
[2, 4, 512]
```

整个过程可以总结为：

---

## 五、用 PyTorch 实现 Multi-Head Attention

现在我们自己写一个多头注意力模块。

先看完整代码：

```python
import torch
import torch.nn as nn
import torch.nn.functional as F
import math

class MultiHeadAttention(nn.Module):

    def __init__(self, hidden_size, num_heads):
        super().__init__()

        assert hidden_size % num_heads == 0

        self.hidden_size = hidden_size
        self.num_heads = num_heads
        self.head_dim = hidden_size // num_heads

        # Q、K、V 投影
        self.q_proj = nn.Linear(hidden_size, hidden_size)
        self.k_proj = nn.Linear(hidden_size, hidden_size)
        self.v_proj = nn.Linear(hidden_size, hidden_size)

        # 输出投影
        self.o_proj = nn.Linear(hidden_size, hidden_size)

    def forward(self, x):

        B, T, C = x.shape

        # 1. 生成 Q、K、V
        Q = self.q_proj(x)
        K = self.k_proj(x)
        V = self.v_proj(x)

        # 2. 拆分 Head
        Q = Q.view(B, T, self.num_heads, self.head_dim)
        K = K.view(B, T, self.num_heads, self.head_dim)
        V = V.view(B, T, self.num_heads, self.head_dim)

        # 3. 交换维度
        Q = Q.transpose(1, 2)
        K = K.transpose(1, 2)
        V = V.transpose(1, 2)

        # 4. Attention
        scores = Q @ K.transpose(-2, -1)
        scores = scores / math.sqrt(self.head_dim)

        # GPT 使用因果掩码，禁止看到未来 Token
        mask = torch.triu(
            torch.ones(T, T, device=x.device, dtype=torch.bool),
            diagonal=1
        )

        scores = scores.masked_fill(mask, float("-inf"))

        weights = F.softmax(scores, dim=-1)

        output = weights @ V

        # 5. 合并 Head
        output = output.transpose(1, 2).contiguous()
        output = output.view(B, T, C)

        # 6. 输出投影
        output = self.o_proj(output)

        return output
```

运行测试：

```python
x = torch.randn(2, 4, 512)

attention = MultiHeadAttention(
    hidden_size=512,
    num_heads=8
)

output = attention(x)

print(output.shape)
```

输出：

```text
torch.Size([2, 4, 512])
```

### 这里有三个细节需要注意

**1\. 为什么要使用 `transpose()`？**

因为我们需要把：

```text
[B, T, H, D]
```

变成：

```text
[B, H, T, D]
```

这样每个 Head 就能独立执行矩阵乘法。

**2\. 为什么使用 `contiguous()`？**

`transpose()` 通常只改变 Tensor 的维度访问方式，不一定重新排列底层内存。

`view()` 要求内存布局满足连续性条件，所以这里先使用 `contiguous()`，确保可以安全地 reshape。

**3\. 为什么最后还需要 `o_proj`？**

多个 Head 拼接之后，虽然又回到了 512 维，但这些向量还需要经过一次可训练的线性变换。


$$
Output=Concat(Head_1,\ldots,Head_H)W_O
$$


这个 $W_O$ 也是模型训练的参数。

---

## 六、真实模型中还有一种变体：GQA

你以后阅读 MiniMind 或其他大模型源码时，可能会看到：

- MHA：Multi-Head Attention。
- MQA：Multi-Query Attention。
- GQA：Grouped-Query Attention。

它们的区别主要在于 Q、K、V 的 Head 数量。

| 类型 | Q Head | K/V Head |
|--------|--------|--------|
| MHA | 8 | 8 |
| MQA | 8 | 1 |
| GQA | 8 | 2 或 4 |

为什么要这样设计？

因为推理时，模型需要缓存之前 Token 的 K、V，也就是 KV Cache。

如果 K、V 的 Head 数量减少：

- KV Cache 占用的显存更少。
- 读取 KV Cache 的带宽需求降低。
- 通常可以提高推理效率。

GQA 可以看作 MHA 和 MQA 之间的折中方案。

先记住名字和区别即可，KV Cache 我们会在后续课程深入学习。

---

## 七、本课知识总结

今天需要掌握的重点：

1. Multi-Head Attention 就是多个 Attention 并行计算。
2. 每个 Head 有自己的 Q、K、V 投影参数。
3. `head_dim = hidden_size / num_heads`。
4. 多个 Head 的输出通过 Concat 拼接。
5. 拼接后还要经过输出投影 $W_O$。
6. GQA、MQA 是减少 K/V Head 数量的注意力变体。

最核心的公式：


$$
\boxed{
MultiHead(Q,K,V)=Concat(Head_1,\ldots,Head_H)W_O
}
$$


其中：


$$
Head_i=Attention(Q_i,K_i,V_i)
$$


---

## 八、知识小测

**第 14 课离线自测（补写）**

1. hidden_size=512、num_heads=8，head_dim 是多少？
2. 为什么多个 Head 并行？
3. 8头各输出64维，拼接宽度？
4. 拼接后为什么还有输出投影？
5. MHA、MQA、GQA 区别？
6. 若 KV 头数8降为4，不改其他维度，KV Cache 净元素数怎样变化？

### 参考答案与解析

1. 64。
2. 在不同可学习的表示子空间进行注意力，增加表达能力。
3. 512。
4. 把来自不同头的特征混合到主干隐藏空间。
5. 分别是 Q 与 KV 同头数、多个Q共用单个KV头、多个Q按组共享KV头。
6. 减半；不代表整个模型参数或运行内存减半。


---

## 下一课：第 15 课——FFN：前馈网络、升维与降维、SwiGLU

下一节我们要解决一个问题：

**Attention 已经把 Token 之间的信息融合了，为什么 Transformer 还需要 FFN？**

我们会深入学习：

- FFN 在 Transformer 中的作用。
- 为什么要把 512 维升到 2048 维？
- 升维到底增加了什么能力？
- GELU、ReLU、SwiGLU 的区别。
- MiniMind 中 FFN 的实际实现。

这节非常重要，它会让你真正理解 Transformer Block 为什么由 Attention 和 FFN 两大部分组成。

---

[全系列目录](/blog/minimind/course-guide) · [上一课：第 13 课](/blog/minimind/lesson-thirteen) · [下一课：第 15 课](/blog/minimind/lesson-fifteen)
