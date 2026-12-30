---
title: "第 17 课：Transformer Block 完整结构"
date: "2026-12-30"
updatedAt: "2026-12-30T03:37:21Z"
author: "Admin"
summary: "MiniMind 大模型训练系列第 17 课 · Transformer 原理：Transformer Block 完整结构。涵盖原理、源码或代码实践及知识检查。"
tags: "MiniMind,大模型训练,PyTorch,Transformer 原理"
---

**第二阶段：Transformer 原理**

# 第 17 课：Transformer Block 完整结构

前面我们已经分别学习了 Transformer 的核心组件：

- Embedding：Token ID 转换成向量。
- RoPE：给 Attention 提供位置信息。
- Attention：Token 之间交换信息。
- FFN：对 Token 特征进行加工。
- RMSNorm：归一化。
- Residual：残差连接。

今天我们把它们全部组合起来。

目标是：**搞清楚一个 Token 从进入 Transformer Block 到离开，究竟经历了什么。**

## 一、先看完整的 Transformer Block

现代 GPT 类模型通常采用 Pre-Norm 结构。

![Pre-Norm Transformer Block（原创示意）](./blog-prenorm-block.svg)

先不看复杂细节，可以把它简化成：

```text
             输入 X
               │
               ├─────────────────────┐
               ↓                     │
            RMSNorm                  │
               ↓                     │
           Self-Attention            │
               ↓                     │
               └──────── + ←─────────┘
                         │
                         ↓
                        X1
                         │
               ┌─────────┴───────────┐
               │                     │
               ↓                     │
            RMSNorm                  │
               ↓                     │
              FFN                    │
               ↓                     │
               └──────── + ←─────────┘
                         │
                         ↓
                        输出
```

可以看出，一个 Block 有两次主要的信息处理：

1. Attention：跨 Token 信息交互。
2. FFN：对每个 Token 的特征进行加工。

每次处理都配有 Norm 和 Residual。

## 二、从输入开始：Embedding 输出什么？

假设用户输入：

```text
我 喜欢 苹果
```

经过 Tokenizer：

```text
[101, 205, 309]
```

再经过 Embedding：

```text
Token 101 → [0.2, 0.5, 0.1, ...]
Token 205 → [0.3, 0.8, 0.4, ...]
Token 309 → [0.7, 0.2, 0.6, ...]
```

假设：

```python
batch_size = 1
seq_len = 3
hidden_size = 512
```

那么 Embedding 输出：

$$
X:[1,3,512]
$$

这里的含义：

- 1：一个句子。
- 3：三个 Token。
- 512：每个 Token 512 维。

可以把它理解为一个三行、512 列的矩阵。

每一行代表一个 Token 的特征向量。

**Embedding 输出 X**

示意：每一行是一个 Token 的 512 维向量

**我**

512 维（这里只画出一小部分）

**喜欢**

512 维（这里只画出一小部分）

**苹果**

512 维（这里只画出一小部分）

注意：在使用 RoPE 的模型中，通常不会像传统 Positional Encoding 那样直接把位置向量加到 Embedding 上。

位置信息会在后面的 Attention 阶段处理。

## 三、第一步：RMSNorm

进入 Attention 之前，先进行归一化：

$$
X_{norm}=RMSNorm(X)
$$

假设：

```text
X.shape = [1, 3, 512]
```

经过 RMSNorm：

```text
X_norm.shape = [1, 3, 512]
```

形状没有变化。

它只是对每个 Token 的 512 维特征进行归一化。

为什么不直接使用原始 X？

因为归一化有助于稳定网络中间激活的数值范围，让深层模型更容易训练。

注意，这里是 Pre-Norm：

**先 Norm，再 Attention。**

## 四、第二步：进入 Self-Attention

这是整个 Block 中比较复杂的部分。

### 1. 计算 Q、K、V

$$
Q=X_{norm}W_Q
$$

$$
K=X_{norm}W_K
$$

$$
V=X_{norm}W_V
$$

假设：

```python
hidden_size = 512
num_heads = 8
head_dim = 64
```

那么：

```text
Q: [1, 3, 512]
K: [1, 3, 512]
V: [1, 3, 512]
```

### 2. 拆分多个 Head

将 512 维拆成：

```text
8 个 Head × 64 维
```

形状变化：

```text
[1, 3, 512]
       ↓
[1, 3, 8, 64]
       ↓ transpose
[1, 8, 3, 64]
```

### 3. RoPE 在这里发挥作用

还记得第 11 课吗？

RoPE 不是直接添加到 Embedding，而是作用于 Q、K。

因此这里要对 Q、K 应用旋转位置编码：

$$
Q'=RoPE(Q)
$$

$$
K'=RoPE(K)
$$

V 不进行 RoPE 旋转。

这样 Q、K 在计算匹配分数时，就能体现 Token 的位置信息。

**RoPE 的位置**

Q、K、V 投影

**Q**

RoPE

**K**

RoPE

**V**

不旋转

这里展示的是常见 RoPE Attention 的流程。

### 4. 计算 Attention

现在使用：

$$
Attention=Softmax\left(
\frac{Q'K'^T}{\sqrt{64}}
\right)V
$$

因为：

$$
\sqrt{64}=8
$$

所以：

$$
Attention=Softmax\left(\frac{Q'K'^T}{8}\right)V
$$

GPT 是自回归模型，因此还需要 Causal Mask，阻止当前位置看到未来 Token。

例如三个 Token：

**因果注意力矩阵示意**

绿色表示允许关注，灰色表示禁止关注未来 Token。

我

喜欢

苹果

我

喜欢

苹果

最后得到 Attention 输出：

```text
[1, 8, 3, 64]
```

合并 Head：

```text
[1, 3, 512]
```

经过输出投影 $W_O$，形状仍然是：

```text
[1, 3, 512]
```

## 五、第三步：第一次残差连接

现在我们有：

- 原始输入 X。
- Attention 输出。

执行：

$$
X_1=X+Attention(RMSNorm(X))
$$

也就是：

```python
x = x + attention(norm1(x))
```

为什么要加回 X？

因为 Attention 是在原始特征基础上进行信息交互。

残差连接保留原始信息，同时加入 Attention 学到的新信息。

注意两个张量都是：

```text
[1, 3, 512]
```

所以可以直接相加。

## 六、第四步：第二次 RMSNorm

Attention 处理完成后，进入 FFN 之前，还需要一次归一化：

$$
X_{1,norm}=RMSNorm(X_1)
$$

形状仍然是：

```text
[1, 3, 512]
```

这里的 RMSNorm 通常有自己独立的一组可学习参数，不会与 Attention 前面的 RMSNorm 共用参数。

## 七、第五步：进入 FFN（SwiGLU）

还记得第 15 课吗？

MiniMind 使用的 FFN 思路是 SwiGLU。

公式：

$$
FFN(x)=W_2(SiLU(xW_1)\odot xW_3)
$$

假设：

```python
hidden_size = 512
intermediate_size = 1365
```

那么：

```text
输入：[1, 3, 512]
       ↓
gate_proj
       ↓
[1, 3, 1365]

up_proj
       ↓
[1, 3, 1365]

SiLU(gate) × up
       ↓
[1, 3, 1365]

down_proj
       ↓
[1, 3, 512]
```

最终 FFN 输出重新回到 512 维。

注意 FFN 是对三个 Token 分别处理的，不会在这个过程中直接交换 Token 之间的信息。

## 八、第六步：第二次残差连接

现在把 FFN 的输出加回它的输入：

$$
\boxed{
X_2=X_1+FFN(RMSNorm(X_1))
}
$$

对应代码：

```python
x = x + ffn(norm2(x))
```

最终：

```text
输入：[1, 3, 512]
输出：[1, 3, 512]
```

一个完整的 Transformer Block 就运行结束了。

## 九、完整的数据流汇总

现在把所有步骤串起来：

**Embedding 输出 X**

## [1, 3, 512]

RMSNorm

**Multi-Head Attention**

Q / K / V 投影 → 拆分 Head → Q、K 应用 RoPE → Causal Mask → Attention → 合并 Head → 输出投影

**第一次残差：X + Attention 输出**

RMSNorm

**SwiGLU FFN**

Gate / Up 投影 → SiLU 门控 → 逐元素乘法 → Down 投影

**第二次残差：X₁ + FFN 输出**

**Transformer Block 输出**

## [1, 3, 512]

你会发现：

**输入和输出的形状完全一致。**

这非常重要，因为 Transformer 可以把多个 Block 直接堆叠起来。

## 十、为什么要堆叠很多个 Transformer Block？

假设一个模型有 8 层 Transformer Block：

```text
Embedding
   ↓
Transformer Block 1
   ↓
Transformer Block 2
   ↓
Transformer Block 3
   ↓
Transformer Block 4
   ↓
Transformer Block 5
   ↓
Transformer Block 6
   ↓
Transformer Block 7
   ↓
Transformer Block 8
   ↓
最终隐藏状态
```

每个 Block 都会继续加工上一层产生的特征。

可以这样理解：

- 前面的 Block 开始处理基础信息和上下文关系。
- 中间的 Block 继续组合、转换特征。
- 后面的 Block 进一步形成适合预测下一个 Token 的表示。

但不要把它理解为固定的分工。不同层学习什么，取决于训练过程。

### 多层 Block 的参数是否共享？

通常不共享。

例如：

```text
Block 1：WQ1、WK1、WV1、WFFN1
Block 2：WQ2、WK2、WV2、WFFN2
Block 3：WQ3、WK3、WV3、WFFN3
```

每层有自己独立的参数。

因此模型层数越多，通常参数量也越大。

## 十一、动手实现一个完整 Transformer Block

我们把前面学习的组件组合起来。

下面是一个简化的 Pre-Norm Block。

这里使用前面课程实现的 `MultiHeadAttention` 和 `SwiGLUFFN`。

```python
import torch
import torch.nn as nn


class TransformerBlock(nn.Module):

    def __init__(
        self,
        hidden_size,
        num_heads,
        intermediate_size
    ):
        super().__init__()

        self.attention_norm = nn.RMSNorm(hidden_size)

        self.attention = MultiHeadAttention(
            hidden_size,
            num_heads
        )

        self.ffn_norm = nn.RMSNorm(hidden_size)

        self.ffn = SwiGLUFFN(
            hidden_size,
            intermediate_size
        )

    def forward(self, x):

        # 第一部分：Attention + Residual
        x = x + self.attention(
            self.attention_norm(x)
        )

        # 第二部分：FFN + Residual
        x = x + self.ffn(
            self.ffn_norm(x)
        )

        return x


# 创建模型
block = TransformerBlock(
    hidden_size=512,
    num_heads=8,
    intermediate_size=1365
)

# 输入：2 个句子，每个句子 4 个 Token
x = torch.randn(2, 4, 512)

output = block(x)

print("输入形状：", x.shape)
print("输出形状：", output.shape)
```

预期输出：

```text
输入形状：torch.Size([2, 4, 512])
输出形状：torch.Size([2, 4, 512])
```

这里有一个重要区别：

这份代码是教学版组合实现。它尚未把 RoPE、KV Cache 等接入 Attention；真实 MiniMind 源码中会有这些细节。

## 十二、本课知识总结

今天你应该能够回答：

| 问题 | 答案 |
| --- | --- |
| 一个 Block 有什么核心组件？ | Attention、FFN、Norm、Residual |
| RoPE 在哪里使用？ | Q、K 投影之后 |
| 为什么有两次残差？ | Attention 和 FFN 各有一次 |
| 为什么 FFN 要降维？ | 保持 hidden_size，便于残差相加 |
| 多个 Block 如何连接？ | 前一个 Block 输出作为下一个 Block 输入 |
| 不同 Block 参数是否共享？ | 通常不共享 |

最核心的两个公式：

$$
X_1=X+Attention(RMSNorm(X))
$$

$$
X_2=X_1+FFN(RMSNorm(X_1))
$$

把这两个公式理解透彻，你就掌握了现代 Pre-Norm Transformer Block 的基本数据流。

## 十三、知识小测

**第 17 课自测**

先独立作答，再核对本节参考答案。

**1. 一个典型 Pre-Norm Transformer Block 中，最先执行什么？**

- Attention
- RMSNorm
- FFN

**2. RoPE 通常作用于哪些向量？**

- Q 和 K
- Q、K、V 全部
- 只作用于 V

**3. 第一次残差连接的公式是什么？**

- X₁ = Attention(X)
- X₁ = X + Attention(RMSNorm(X))
- X₁ = RMSNorm(Attention(X))

**4. FFN 为什么需要输出 hidden_size 维度？**

- 为了与输入相加进行残差连接
- 为了增加 Token 数量
- 为了计算 RoPE

**5. 多个 Transformer Block 堆叠时，通常是否共享参数？**

- 所有 Block 共用一套参数
- 每个 Block 有独立参数
- 只共享 FFN 参数

**6. 一个 Block 的输入形状是 [2,4,512]，输出形状通常是什么？**

- [2,4,2048]
- [2,8,4,64]
- [2,4,512]

### 参考答案与解析

1. RMSNorm。2. Q和K。3. X₁=X+Attention(RMSNorm(X))。4. 保持残差相加的形状。5. 各 Block 通常权重独立。6. [2,4,512]。

## 下一课：第 18 课——GPT 类 Decoder-only Transformer 完整架构

这是第二阶段的最后一课。

下一节我们会把视角从单个 Block 拉到整个 GPT 模型：

1. Tokenizer 到 Embedding 的完整流程。
2. 多个 Transformer Block 如何堆叠。
3. 最后的 RMSNorm 和 LM Head 是什么？
4. Logits 如何变成下一个 Token 的预测？
5. GPT 为什么叫 Decoder-only？
6. 一次完整的文本生成究竟发生了什么？

学完第 18 课，就可以正式进入第三阶段：阅读 MiniMind 源码。

---

[全系列目录](/blog/minimind/course-guide) · [上一课：第 16 课](/blog/minimind/lesson-sixteen) · [下一课：第 18 课](/blog/minimind/lesson-eighteen)
