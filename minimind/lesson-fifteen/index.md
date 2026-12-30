---
title: "第 15 课：FFN——前馈网络、升维与降维、SwiGLU"
date: "2026-12-30"
updatedAt: "2026-12-30T03:37:21Z"
author: "Admin"
summary: "MiniMind 大模型训练系列第 15 课 · Transformer 原理：FFN——前馈网络、升维与降维、SwiGLU。涵盖原理、源码或代码实践及知识检查。"
tags: "MiniMind,大模型训练,PyTorch,Transformer 原理"
---

**第二阶段：Transformer 原理**

# 第 15 课：FFN——前馈网络、升维与降维、SwiGLU

前面我们已经学习了 Attention。

它解决的核心问题是：

**一个 Token 如何从其他 Token 获取信息？**

但 Transformer 还有一个重要组件：FFN（Feed Forward Network，前馈网络）。

今天我们要搞清楚：

1. Attention 输出之后，为什么还需要 FFN？
2. FFN 为什么要升维再降维？
3. 升维究竟增加了什么能力？
4. ReLU、GELU、SwiGLU 有什么区别？
5. MiniMind 中的 FFN 是怎么实现的？

## 一、Attention 和 FFN 分别做什么？

先看一个 Transformer Block 的简化结构：

![Transformer Block 两条残差路径（原创示意）](./blog-prenorm-block.svg)

可以先这样理解：

- Attention：让 Token 之间交换信息。
- FFN：对每个 Token 自己的特征进行进一步加工。

举个例子：

用户输入：

> 小明喜欢苹果，因为它很好吃。

Attention 让「它」能够关注「苹果」，从而获取上下文信息。

但是，获取信息不代表已经完成了特征处理。

FFN 接下来会对每个 Token 的向量进行非线性变换，提取和组合特征。

两者的区别：

| 组件 | 核心作用 |
| --- | --- |
| Attention | Token 与 Token 之间的信息交互 |
| FFN | 对每个 Token 的特征进行非线性加工 |

注意：FFN 通常对每个 Token 的向量独立应用相同的网络，不直接混合不同 Token 的位置。

## 二、FFN 最基础的结构是什么？

先看一个最简单的 FFN：

$$
FFN(x)=W_2\cdot ReLU(W_1x+b_1)+b_2
$$

它由两层线性变换和一个激活函数组成：

```text
输入 x
  │
  ▼
Linear 线性层
  │
  ▼
ReLU 激活函数
  │
  ▼
Linear 线性层
  │
  ▼
输出
```

例如：

```python
ffn = nn.Sequential(
    nn.Linear(512, 2048),
    nn.ReLU(),
    nn.Linear(2048, 512)
)
```

这里发生了什么？

**输入**

**512 维**

**Linear + 激活函数**

**2048 维**

升维 4 倍

**Linear**

**512 维**

降维

为什么要先升维，再降维？

这是今天最重要的问题。

### FFN 就是升维吗？从上一课的隐藏层连接到 Transformer FFN

**FFN（Feed Forward Network）是一整段前馈网络，升维只是 Transformer 里经典 FFN 的第一步。** 一般的前馈网络也不一定必须升维。经典 Transformer FFN 常见结构是：

$$
C\xrightarrow{\text{Linear}}F\xrightarrow{\text{ReLU / GELU}}F
\xrightarrow{\text{Linear}}C
$$

其中 $C$ 是 hidden size，$F$ 是 intermediate size，例如 $512\to2048\to512$。升维增加中间特征的数量；激活引入非线性；降维把组合后的新特征投回残差流的维度，便于与原输入相加。现代 MiniMind 的 SwiGLU 则增加一条并行投影与逐元素门控乘法，下文会详细展开。

![经典 FFN 对每个 Token 独立做 512→2048→512 变换，共享权重，不改 Token 数](./qa-ffn-tokenwise.svg)

如果一句话经过分词得到 5 个 Token，每个向量 512 维，则形状变化为 $[5,512]\to[5,2048]\to[5,512]$。FFN 同一组参数作用到每一个 Token，并不直接让这 5 个 Token 的位置相互交换数据；位置之间的信息交互由 Attention 负责。

还记得第 7 课的 $1\to2\to1$ ReLU 例子吗？那也是最小 FFN：隐藏层并联两个神经元分别保留正值、负值的幅度，再加起来输出绝对值。Transformer 只是在向量维度上将这个机制扩展到数百或数千个特征。

下面用相同权重对 5 个 Token 做 FFN，验证 Token 数不变；需要安装 PyTorch，但不要求 CUDA。

```python
import torch
from torch import nn

ffn = nn.Sequential(nn.Linear(512, 2048),
                    nn.ReLU(),
                    nn.Linear(2048, 512))
x = torch.randn(5, 512)
h = ffn[1](ffn[0](x))
y = ffn[2](h)
assert h.shape == (5, 2048)
assert y.shape == (5, 512)

# 一次传入5个Token与逐Token调用同一网络，结果一致
assert torch.allclose(y, torch.stack([ffn(v) for v in x]),
                      rtol=1e-4, atol=1e-5)
```

本文后续手算把单个输入向量写成行向量 $x$，即 $z=xW_1+b_1,\ y=aW_2+b_2$；本节开头的 $W_2\operatorname{ReLU}(W_1x+b_1)+b_2$ 采用列向量记法。本质相同，矩阵存放方向不同。PyTorch 的 `nn.Linear` 按行输入实现 $xW^\top+b$。

## 三、升维到底是什么意思？

先回忆之前学过的神经网络。

假设输入只有两个特征：

$$
x=
\begin{bmatrix}
2&3
\end{bmatrix}
$$

现在通过一个线性层：

$$
z=xW_1+b_1
$$

假设：

$$
W_1=
\begin{bmatrix}
1&0&2&1\\
0&1&1&2
\end{bmatrix}
$$

为了简单，先让偏置为 0。

那么：

$$
z=
\begin{bmatrix}
2&3
\end{bmatrix}
\begin{bmatrix}
1&0&2&1\\
0&1&1&2
\end{bmatrix}
$$

计算结果：

$$
z=
\begin{bmatrix}
2&3&7&8
\end{bmatrix}
$$

原来只有 2 个特征，现在变成了 4 个特征。

这就是升维。

### 为什么需要更多维度？

关键在于：每一个新维度都可以学习一种不同的特征组合。

例如：

| 新维度 | 计算方式 | 结果 |
| --- | --- | --- |
| 特征1 | 2×1 + 3×0 | 2 |
| 特征2 | 2×0 + 3×1 | 3 |
| 特征3 | 2×2 + 3×1 | 7 |
| 特征4 | 2×1 + 3×2 | 8 |

这些新特征并不是原始特征的简单复制。

它们是通过不同权重组合得到的。

你可以把它理解成：

原来只有两个观察角度，现在模型学习了四个不同的观察角度。

真实模型中，升维矩阵的权重由训练过程自动学习，不是人工规定每个维度代表什么。

### 但是，仅仅升维还不够

如果只有两层线性变换：

$$
FFN(x)=(xW_1)W_2
$$

根据矩阵乘法：

$$
(xW_1)W_2=x(W_1W_2)
$$

它们仍然可以合并为一个线性变换。

也就是说：

**单纯升维再降维，并没有真正增加非线性表达能力。**

因此需要激活函数。

## 四、为什么需要激活函数？

我们用 ReLU 举例：

$$
ReLU(x)=\max(0,x)
$$

假设升维结果：

$$
z=[2,3,7,8]
$$

经过 ReLU：

$$
a=[2,3,7,8]
$$

这次数值没有变化，因为全部大于 0。

如果升维结果是：

$$
z=[2,-3,7,-8]
$$

经过 ReLU：

$$
a=[2,0,7,0]
$$

部分特征被置零。

这意味着模型可以根据输入特征的数值，产生不同的非线性响应。

![常见激活函数曲线，包括 ReLU](./qa-activation-functions.svg)

再经过降维：

$$
y=aW_2+b_2
$$

最终又回到原来的维度。

所以 FFN 的核心过程是：

```text
原始特征
   ↓
升维：产生更多特征组合
   ↓
激活：引入非线性
   ↓
降维：重新映射回模型维度
   ↓
输出
```

这就是为什么 Transformer FFN 通常采用升维、激活、降维的结构。

## 五、为什么经常是升维 4 倍？

你可能会看到很多 Transformer 配置：

```python
hidden_size = 512
intermediate_size = 2048
```

为什么是 4 倍？

$$
2048=512\times4
$$

这是经典 Transformer FFN 的常见设计比例。

但它不是数学上的硬性规定。

不同模型可能使用：

- 2 倍
- 4 倍
- 8/3 倍左右（一些 SwiGLU 模型会这样调整）
- 其他比例

升维越大，通常意味着 FFN 可以使用更多中间特征，但参数量和计算量也会增加。

### 看一下参数量

假设：

```python
hidden_size = 512
intermediate_size = 2048
```

第一层：

$$
512\times2048=1,048,576
$$

第二层：

$$
2048\times512=1,048,576
$$

两层总计：

$$
2,097,152
$$

还没有计算 Bias。

这说明 FFN 实际上可能占据 Transformer Block 很大一部分参数量。

## 六、现代大模型常用 SwiGLU

前面我们学习了 ReLU 和 GELU。

但在很多现代大语言模型中，还会看到一种激活结构：

**SwiGLU。**

它和普通 FFN 有什么区别？

普通 FFN：

$$
FFN(x)=W_2\cdot GELU(W_1x)
$$

SwiGLU：

$$
FFN(x)=W_2\left(
SiLU(xW_1)\odot(xW_3)
\right)
$$

看起来复杂一些，我们拆开理解。

### 1. SwiGLU 多了一条分支

普通 FFN：

```text
         输入 X
           │
           ▼
          W1
           │
           ▼
         GELU
           │
           ▼
          W2
           │
           ▼
          输出
```

SwiGLU：

![SwiGLU 的并联门控和输出投影](./p26-swiglu.svg)

它会将输入同时送入两个线性层：

$$
A=xW_1
$$

$$
B=xW_3
$$

然后：

$$
C=SiLU(A)\odot B
$$

最后：

$$
Output=CW_2
$$

其中：

- $W_1$：第一条分支的权重。
- $W_3$：第二条分支的权重。
- SiLU：激活函数。
- $\odot$：逐元素相乘。
- $W_2$：输出投影。

### 2. 什么是 SiLU？

公式：

$$
SiLU(x)=x\cdot Sigmoid(x)
$$

而：

$$
Sigmoid(x)=\frac{1}{1+e^{-x}}
$$

举个例子：

假设 x=2：

$$
Sigmoid(2)\approx0.881
$$

那么：

$$
SiLU(2)=2\times0.881=1.762
$$

所以：

$$
SiLU(2)\approx1.762
$$

SiLU 和 ReLU 不同，它不会简单地把所有负数直接变成 0。

![SiLU 与 ReLU 对比曲线（原创示意）](./blog-silu-relu.svg)

### 3. 为什么要增加一条分支？

这就是 SwiGLU 最有意思的地方。

它不只是提取特征，还增加了一种门控机制。

可以这样理解：

- 第一条分支：产生一组特征。
- 第二条分支：产生另一组控制信号。
- 逐元素相乘：让模型学习哪些特征应该被增强，哪些应该被抑制。

例如：

假设：

$$
SiLU(A)=[0.8,0.2,0.9]
$$

$$
B=[2,5,1]
$$

逐元素相乘：

$$
C=[0.8\times2,\ 0.2\times5,\ 0.9\times1]
$$

得到：

$$
C=[1.6,1.0,0.9]
$$

这就是门控效果。

注意，门控值不一定限制在 0～1，因为第二条分支 B 可以是任意正负数。

## 七、SwiGLU 为什么需要三个线性层？

你可能会发现：

普通 FFN 需要两个线性层：

```text
W1 → 激活 → W2
```

SwiGLU 需要三个：

```text
W1 ── SiLU ──┐
             × ── W2
W3 ──────────┘
```

因为它需要两条并行分支。

假设：

```python
hidden_size = 512
intermediate_size = 1365
```

三个权重矩阵：

```text
W1: [512, 1365]
W3: [512, 1365]
W2: [1365, 512]
```

参数量大约是：

$$
3\times512\times1365
$$

约为 210 万。

你可能会问：

为什么 intermediate_size 不直接使用 2048？

因为 SwiGLU 有三组权重，而普通 FFN 只有两组。

为了控制参数量和计算量，很多模型会适当缩小中间维度。

经典做法大致是：

$$
intermediate\_size\approx\frac{8}{3}\times hidden\_size
$$

实际模型还会为了硬件计算效率，将它调整为方便的倍数。

## 八、用 PyTorch 实现两种 FFN

### 1. 普通 FFN

```python
import torch
import torch.nn as nn
import torch.nn.functional as F


class FeedForward(nn.Module):

    def __init__(self, hidden_size, intermediate_size):
        super().__init__()

        self.up_proj = nn.Linear(
            hidden_size,
            intermediate_size
        )

        self.down_proj = nn.Linear(
            intermediate_size,
            hidden_size
        )

    def forward(self, x):
        x = self.up_proj(x)
        x = F.gelu(x)
        x = self.down_proj(x)
        return x
```

### 2. SwiGLU FFN

```python
class SwiGLUFFN(nn.Module):

    def __init__(self, hidden_size, intermediate_size):
        super().__init__()

        self.gate_proj = nn.Linear(
            hidden_size,
            intermediate_size,
            bias=False
        )

        self.up_proj = nn.Linear(
            hidden_size,
            intermediate_size,
            bias=False
        )

        self.down_proj = nn.Linear(
            intermediate_size,
            hidden_size,
            bias=False
        )

    def forward(self, x):

        gate = F.silu(self.gate_proj(x))

        up = self.up_proj(x)

        x = gate * up

        x = self.down_proj(x)

        return x
```

测试：

```python
x = torch.randn(2, 4, 512)

ffn = SwiGLUFFN(
    hidden_size=512,
    intermediate_size=1365
)

output = ffn(x)

print(output.shape)
```

输出：

```text
torch.Size([2, 4, 512])
```

注意：

虽然中间维度变成了 1365，但输出仍然是 512 维。

这就保证了 FFN 输出可以与 Transformer Block 中的残差连接相加。

## 九、MiniMind 中的 FFN

接下来我们提前认识一下 MiniMind 中常见的 FFN 结构。

MiniMind 使用的实现思路属于 SwiGLU：

```python
class FeedForward(nn.Module):

    def __init__(self, config):
        super().__init__()

        self.gate_proj = nn.Linear(
            config.hidden_size,
            config.intermediate_size,
            bias=False
        )

        self.up_proj = nn.Linear(
            config.hidden_size,
            config.intermediate_size,
            bias=False
        )

        self.down_proj = nn.Linear(
            config.intermediate_size,
            config.hidden_size,
            bias=False
        )

    def forward(self, x):

        return self.down_proj(
            F.silu(self.gate_proj(x))
            * self.up_proj(x)
        )
```

重点看这一行：

```python
F.silu(self.gate_proj(x)) * self.up_proj(x)
```

它实际上就是：

$$
SiLU(xW_1)\odot(xW_3)
$$

然后：

```python
self.down_proj(...)
```

对应：

$$
W_2
$$

所以你以后看到源码中的：

- `gate_proj`
- `up_proj`
- `down_proj`

就知道它们分别是什么作用了。

不同 MiniMind 版本的具体命名和实现可能有差异，后续源码阅读课会以你的项目实际代码为准。

## 十、知识总结

今天最重要的是理解三个概念：

| 组件 | 作用 |
| --- | --- |
| Attention | 让 Token 之间交换信息 |
| FFN | 对每个 Token 的特征进行非线性加工 |
| SwiGLU | 通过两条分支和门控机制加工特征 |

普通 FFN：

$$
\boxed{FFN(x)=W_2\cdot GELU(W_1x)}
$$

SwiGLU：

$$
\boxed{FFN(x)=W_2(SiLU(xW_1)\odot xW_3)}
$$

最重要的理解：

**升维是为了提供更大的中间特征空间，激活函数引入非线性，降维则把特征重新映射回模型隐藏维度。**

## 十一、知识小测

**第 15 课自测**

先独立作答，再核对本节参考答案。

**1. Attention 和 FFN 最大的区别是什么？**

- Attention 负责 Token 间信息交互，FFN 负责特征加工
- 两者完全相同
- FFN 负责 Tokenizer

**2. 为什么 FFN 需要激活函数？**

- 为了让矩阵变大
- 为了引入非线性表达能力
- 为了增加 Token 数量

**3. 512 维升维到 2048 维，属于几倍升维？**

- 2 倍
- 4 倍
- 8 倍

**4. SwiGLU 的逐元素乘法主要体现什么？**

- 门控机制
- 矩阵转置
- 位置编码

**5. SwiGLU 中的 SiLU 是什么？**

- SiLU(x)=x×Sigmoid(x)
- SiLU(x)=max(0,x)
- SiLU(x)=x²

**6. 为什么 FFN 最终要降回 hidden_size？**

- 为了和模型其他层的维度保持一致
- 为了减少 Token 数量
- 为了删除激活函数

### 参考答案与解析

1. Attention 进行 Token 间交互，FFN 加工单个 Token 特征。2. 引入非线性。3. 4倍。4. 门控机制。5. SiLU(x)=x×Sigmoid(x)。6. 恢复主干隐藏维度以允许残差相加。

## 下一课：第 16 课——残差连接与 LayerNorm / RMSNorm

下一节我们要学习 Transformer 中另外两个非常重要的组件：

- 为什么需要残差连接？
- 为什么深层神经网络容易训练困难？
- LayerNorm 是怎么计算的？
- RMSNorm 和 LayerNorm 有什么区别？
- MiniMind 为什么使用 RMSNorm？

学完之后，Attention、FFN、残差连接和归一化就能组合起来，理解完整的 Transformer Block。

---

[全系列目录](/blog/minimind/course-guide) · [上一课：第 14 课](/blog/minimind/lesson-fourteen) · [下一课：第 16 课](/blog/minimind/lesson-sixteen)
