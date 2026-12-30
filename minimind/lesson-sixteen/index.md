---
title: "第 16 课：残差连接与 LayerNorm _ RMSNorm"
date: "2026-12-30"
updatedAt: "2026-12-30T03:37:21Z"
author: "Admin"
summary: "MiniMind 大模型训练系列第 16 课 · Transformer 原理：残差连接与 LayerNorm _ RMSNorm。涵盖原理、源码或代码实践及知识检查。"
tags: "MiniMind,大模型训练,PyTorch,Transformer 原理"
---

**第二阶段：Transformer 原理**

# 第 16 课：残差连接与 LayerNorm / RMSNorm

前面我们已经学习了 Transformer 的两个核心组件：

- Attention：让 Token 之间交换信息。
- FFN：对 Token 的特征进行加工。

但还有两个重要问题：

1. Transformer 为什么要在网络中加入残差连接？
2. 为什么每一层还需要做归一化？

今天我们就来解决这两个问题。

## 一、为什么需要残差连接？

先看一个普通神经网络：

```text
输入 x
  ↓
神经网络 F(x)
  ↓
输出
```

假设输入是：

$$
x=2
$$

神经网络计算：

$$
F(x)=3x+1
$$

那么：

$$
F(2)=7
$$

最终输出就是 7。

这没什么问题。

但随着神经网络越来越深，会出现一个问题：

**每一层都在改变上一层的输出，原始信息可能逐渐丢失。**

例如：

```text
第 1 层：输入 → 处理
第 2 层：处理 → 再处理
第 3 层：再处理 → 继续处理
第 4 层：继续处理 → 继续处理
...
第 50 层
```

层数越多，信息就需要经过越多次变换。

训练深层网络时，梯度也需要经过很多层传播，可能出现梯度消失或梯度爆炸。

于是 ResNet 等架构引入了一个非常重要的设计：

**Residual Connection（残差连接）。**

## 二、残差连接是什么？

残差连接的公式：

$$
\boxed{y=F(x)+x}
$$

原来：

$$
y=F(x)
$$

现在变成：

$$
y=F(x)+x
$$

也就是：

**网络处理结果 + 原始输入。**

看一个简单例子。

假设：

$$
x=2
$$

$$
F(x)=3x+1=7
$$

普通网络：

$$
y=7
$$

残差网络：

$$
y=F(x)+x=7+2=9
$$

**普通网络**

输入 x = 2

F(x) = 7

**输出 = 7**

**残差网络**

输入 x = 2

原始输入直接绕过网络

F(x) = 7

原始输入 x = 2

**输出 = 9**

这条绕过网络的路径叫做 Shortcut（捷径）。

### 为什么这样有用？

关键在于：网络不必每次都重新学习完整的输出，只需要学习输入需要增加或调整的部分。

假设某一层只需要稍微调整输入：

$$
F(x)=0.1
$$

那么：

$$
y=x+0.1
$$

原始信息依然保留，只是在此基础上增加了一些变化。

如果网络认为不需要修改输入，理论上也可以让：

$$
F(x)=0
$$

那么：

$$
y=x
$$

这让深层网络更容易学习恒等映射。

### 残差连接还有一个重要作用：改善梯度传播

对公式：

$$
y=x+F(x)
$$

两边对 x 求导：

$$
\frac{dy}{dx}=1+\frac{dF(x)}{dx}
$$

注意这里多出来的 1。

即使 $F(x)$ 的梯度很小，残差连接仍然提供了一条直接的梯度传播路径。

这有助于缓解深层网络的梯度消失问题。

## 三、Transformer 中的残差连接

在 Transformer 中，Attention 和 FFN 通常都会使用残差连接。

简化结构：

![Transformer Block 两条残差路径（原创示意）](./blog-prenorm-block.svg)

可以写成：

第一次残差：

$$
x_1=x+Attention(x)
$$

第二次残差：

$$
x_2=x_1+FFN(x_1)
$$

这意味着：

```text
输入 x
  │
  ├────────────────────┐
  ↓                    │
Attention              │
  ↓                    │
  └────────── + ←──────┘
               │
               ↓
              x1
               │
  ├────────────────────┐
  ↓                    │
    FFN                │
  ↓                    │
  └────────── + ←──────┘
               │
               ↓
              x2
```

这里有一个重要细节：

**参与相加的两个 Tensor，形状必须一致。**

例如：

```text
输入：     [2, 4, 512]
Attention：[2, 4, 512]
相加结果： [2, 4, 512]
```

这也是为什么 Attention 和 FFN 最终都要映射回 hidden_size。

## 四、LayerNorm 是什么？

有了残差连接，我们还需要解决另一个问题：

神经网络经过很多次计算后，特征数值可能出现较大波动。

例如某个 Token 的隐藏向量：

$$
x=[2,4,6,8]
$$

另一个 Token 的隐藏向量：

$$
x=[200,400,600,800]
$$

它们的数值范围差别很大。

这种数值变化可能让网络训练变得不稳定。

于是我们引入归一化：

**Normalization（归一化）。**

LayerNorm 的作用就是对一个 Token 的隐藏向量进行标准化，再通过可学习参数进行缩放和平移。

### 1. 先计算均值

假设：

$$
x=[2,4,6,8]
$$

均值：

$$
\mu=\frac{2+4+6+8}{4}=5
$$

### 2. 计算方差

方差就是每个数字与均值的差值平方，再求平均：

$$
\sigma^2=
\frac{(2-5)^2+(4-5)^2+(6-5)^2+(8-5)^2}{4}
$$

$$
=\frac{9+1+1+9}{4}=5
$$

### 3. 标准化

公式：

$$
\hat{x}_i=
\frac{x_i-\mu}{\sqrt{\sigma^2+\epsilon}}
$$

其中：

- $x_i$：原始特征。
- $\mu$：均值。
- $\sigma^2$：方差。
- $\epsilon$：非常小的数，避免除以零。

先暂时忽略 ε：

$$
\sqrt{5}\approx2.236
$$

那么：

$$
\hat{x}=
[-1.342,-0.447,0.447,1.342]
$$

原本的：

$$
[2,4,6,8]
$$

经过标准化后，变成了均值约为 0、方差约为 1 的数据。

![LayerNorm 计算过程（原创示意）](./blog-normalization.svg)

### 4. 为什么还要乘 γ、加 β？

LayerNorm 不只是标准化，还会进行可学习的缩放和平移：

$$
\boxed{y=\gamma\hat{x}+\beta}
$$

其中：

- γ（gamma）：可学习的缩放参数。
- β（beta）：可学习的偏移参数。

为什么需要它们？

因为模型不一定希望所有特征永远保持均值 0、方差 1。

通过训练，模型可以自己学习合适的缩放和平移方式。

## 五、LayerNorm 是对谁进行归一化？

这是非常重要的细节。

假设：

```python
x.shape = [2, 3, 4]
```

含义：

- 2 个 Batch。
- 每个 Batch 有 3 个 Token。
- 每个 Token 4 个特征。

LayerNorm 通常对最后一个维度进行归一化：

```python
norm = nn.LayerNorm(4)
output = norm(x)
```

也就是：

```text
第 1 个 Batch
  Token 1：[4 个特征] → 单独归一化
  Token 2：[4 个特征] → 单独归一化
  Token 3：[4 个特征] → 单独归一化

第 2 个 Batch
  Token 1：[4 个特征] → 单独归一化
  Token 2：[4 个特征] → 单独归一化
  Token 3：[4 个特征] → 单独归一化
```

注意：

**LayerNorm 不会把不同 Token 混在一起计算均值和方差。**

每个 Token 都独立对自己的 hidden_size 维度进行归一化。

## 六、RMSNorm 是什么？为什么大模型喜欢用它？

你以后阅读 MiniMind、LLaMA 等模型源码时，经常会看到：

```python
RMSNorm
```

它是一种比 LayerNorm 更简单的归一化方法。

先回忆 LayerNorm：

$$
\hat{x}=\frac{x-\mu}{\sqrt{\sigma^2+\epsilon}}
$$

它需要：

1. 计算均值。
2. 计算方差。
3. 减去均值。
4. 除以标准差。

RMSNorm 的思路是：

**不计算均值，也不减去均值，只计算均方根。**

公式：

$$
\boxed{
RMS(x)=\sqrt{\frac{1}{n}\sum_{i=1}^{n}x_i^2+\epsilon}
}
$$

然后：

$$
\boxed{
y_i=\frac{x_i}{RMS(x)}\cdot\gamma_i
}
$$

注意，这里通常没有 LayerNorm 那种 β 偏移参数。

### 我们手算一次 RMSNorm

假设：

$$
x=[2,4,6,8]
$$

先平方：

$$
x^2=[4,16,36,64]
$$

求平均：

$$
\frac{4+16+36+64}{4}=30
$$

开平方：

$$
RMS(x)=\sqrt{30}\approx5.477
$$

然后除以 RMS：

$$
\hat{x}=
[0.365,0.730,1.095,1.461]
$$

最后乘以可学习的 γ。

假设暂时：

$$
\gamma=[1,1,1,1]
$$

那么输出不变。

你会发现：

LayerNorm 会先减去均值，RMSNorm 不会。

**LayerNorm**

$$
y=\gamma\frac{x-\mu}{\sqrt{\sigma^2+\epsilon}}+\beta
$$

- 计算均值。
- 计算方差。
- 减去均值。
- 标准化。
- 缩放和平移。

**RMSNorm**

$$
y=\gamma\frac{x}{\sqrt{mean(x^2)+\epsilon}}
$$

- 不计算均值。
- 不减去均值。
- 计算均方根。
- 缩放。

### 两者有什么区别？

| 对比 | LayerNorm | RMSNorm |
| --- | --- | --- |
| 计算均值 | 是 | 否 |
| 计算方差 | 是 | 否 |
| 减去均值 | 是 | 否 |
| 归一化依据 | 标准差 | 均方根 |
| 可学习缩放 γ | 通常有 | 有 |
| 可学习偏移 β | 通常有 | 通常没有 |

RMSNorm 计算更简单，在很多大语言模型中使用。

但不要理解成 RMSNorm 一定比 LayerNorm 效果好。它们是不同的设计选择，实际表现取决于模型架构和训练配置。

## 七、用 PyTorch 实现两种归一化

### 1. LayerNorm

```python
import torch
import torch.nn as nn

x = torch.tensor([
    [2.0, 4.0, 6.0, 8.0]
])

norm = nn.LayerNorm(4)

output = norm(x)

print(output)
```

### 2. RMSNorm

PyTorch 的新版本提供了：

```python
rms_norm = nn.RMSNorm(4)

output = rms_norm(x)

print(output)
```

为了理解原理，我们也可以自己实现：

```python
class RMSNorm(nn.Module):

    def __init__(self, hidden_size, eps=1e-6):
        super().__init__()

        self.eps = eps

        self.weight = nn.Parameter(
            torch.ones(hidden_size)
        )

    def forward(self, x):

        rms = torch.sqrt(
            x.pow(2).mean(
                dim=-1,
                keepdim=True
            ) + self.eps
        )

        return x / rms * self.weight
```

重点看：

```python
x.pow(2).mean(dim=-1, keepdim=True)
```

它就是：

$$
\frac{1}{n}\sum x_i^2
$$

然后：

```python
x / rms * self.weight
```

对应：

$$
\frac{x}{RMS(x)}\cdot\gamma
$$

这里的 `weight` 就是可学习参数 γ。

## 八、Pre-Norm 和 Post-Norm

还有一个非常重要的知识点。

你可能会在 Transformer 源码里看到：

```python
x = x + attention(norm(x))
```

也可能看到：

```python
x = norm(x + attention(x))
```

它们代表两种不同的结构。

### 1. Post-Norm

先计算 Attention，再残差相加，最后归一化：

$$
y=Norm(x+Attention(x))
$$

结构：

```text
输入 x
  ↓
Attention
  ↓
与原始 x 相加
  ↓
Norm
  ↓
输出
```

### 2. Pre-Norm

先对输入归一化，再进入 Attention，最后残差相加：

$$
y=x+Attention(Norm(x))
$$

结构：

```text
输入 x
  ├─────────────────────┐
  ↓                     │
 Norm                   │
  ↓                     │
Attention               │
  ↓                     │
  └────────── + ←───────┘
              ↓
             输出
```

两者最大区别：

| 结构 | 归一化位置 |
| --- | --- |
| Post-Norm | 残差相加之后 |
| Pre-Norm | Attention / FFN 之前 |

现代很多 GPT 类大语言模型采用 Pre-Norm 或类似变体。

它通常有利于深层网络的训练稳定性。

## 九、把 Attention、FFN、残差和 RMSNorm 组合起来

现在我们终于可以把之前学过的知识串起来了。

一个典型的 Pre-Norm Transformer Block 可以表示为：

![Pre-Norm Transformer Block（原创示意）](./blog-prenorm-block.svg)

公式：

第一部分：

$$
x_1=x+Attention(RMSNorm(x))
$$

第二部分：

$$
x_2=x_1+FFN(RMSNorm(x_1))
$$

对应代码：

```python
class TransformerBlock(nn.Module):

    def __init__(self, hidden_size):
        super().__init__()

        self.attention_norm = nn.RMSNorm(hidden_size)
        self.ffn_norm = nn.RMSNorm(hidden_size)

        self.attention = MultiHeadAttention(
            hidden_size,
            num_heads=8
        )

        self.ffn = SwiGLUFFN(
            hidden_size,
            intermediate_size=1365
        )

    def forward(self, x):

        # Attention + Residual
        x = x + self.attention(
            self.attention_norm(x)
        )

        # FFN + Residual
        x = x + self.ffn(
            self.ffn_norm(x)
        )

        return x
```

这里使用的是我们前面课程自己实现的 `MultiHeadAttention` 和 `SwiGLUFFN`。

真实 MiniMind 代码可能在 Attention、RoPE、缓存和归一化细节上有所不同，后面会逐个阅读。

## 十、本课知识总结

今天最重要的知识：

| 概念 | 作用 |
| --- | --- |
| Residual Connection | 保留原始信息，改善梯度传播 |
| LayerNorm | 减均值，再根据标准差归一化 |
| RMSNorm | 根据均方根进行归一化 |
| Pre-Norm | 先归一化，再进入子层 |
| Post-Norm | 子层输出与残差相加后再归一化 |

记住三个公式：

**残差连接：**

$$
\boxed{y=x+F(x)}
$$

**LayerNorm：**

$$
\boxed{
y=\gamma\frac{x-\mu}{\sqrt{\sigma^2+\epsilon}}+\beta
}
$$

**RMSNorm：**

$$
\boxed{
y=\gamma\frac{x}{\sqrt{mean(x^2)+\epsilon}}
}
$$

到这里，我们已经掌握了 Transformer Block 的四个核心组成：

- Attention
- FFN
- Residual
- Norm

## 十一、知识小测

**第 16 课自测**

先独立作答，再核对本节参考答案。

**1. 残差连接的核心公式是什么？**

- y=F(x)
- y=x+F(x)
- y=x×F(x)

**2. 残差连接为什么有利于深层网络训练？**

- 提供直接的信息和梯度传播路径
- 自动增加 hidden_size
- 让模型不需要反向传播

**3. LayerNorm 通常对什么维度进行归一化？**

- Batch 维度
- 序列长度维度
- 每个 Token 的 hidden_size 维度

**4. RMSNorm 与 LayerNorm 最主要的区别是什么？**

- RMSNorm 不减去均值
- RMSNorm 不需要任何参数
- RMSNorm 会改变 Token 数量

**5. Pre-Norm 的顺序是什么？**

- 先残差相加，再归一化
- 先归一化，再进入 Attention/FFN
- 不使用归一化

**6. 为什么 Attention 和 FFN 的输出需要与输入维度一致？**

- 为了能够进行残差相加
- 为了让 Softmax 更快
- 为了减少 Token 数量

### 参考答案与解析

1. y=x+F(x)。2. 提供直接的信息和梯度路径。3. 每个 Token 的 hidden_size 维度。4. RMSNorm 不减去均值。5. 先归一化再进入子层。6. 输出与输入维度一致才能残差相加。

## 下一课：第 17 课——Transformer Block 完整结构

下一课我们把所有知识拼起来：

1. Embedding 如何进入 Transformer Block？
2. RoPE 在 Attention 的哪个位置？
3. Q、K、V、Multi-Head Attention 如何组合？
4. RMSNorm、残差、FFN 如何连接？
5. 一个 Token 经过完整 Block 后发生了什么？
6. 多个 Transformer Block 如何堆叠？

学完第 17 课，你就能从整体上看懂一个 Transformer Block 的数据流了。

---

[全系列目录](/blog/minimind/course-guide) · [上一课：第 15 课](/blog/minimind/lesson-fifteen) · [下一课：第 17 课](/blog/minimind/lesson-seventeen)
