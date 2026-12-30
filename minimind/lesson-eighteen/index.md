---
title: "第 18 课：GPT 类 Decoder-only Transformer 完整架构"
date: "2026-12-30"
updatedAt: "2026-12-30T03:37:21Z"
author: "Admin"
summary: "MiniMind 大模型训练系列第 18 课 · Transformer 原理：GPT 类 Decoder-only Transformer 完整架构。涵盖原理、源码或代码实践及知识检查。"
tags: "MiniMind,大模型训练,PyTorch,Transformer 原理"
---

**第二阶段：Transformer 原理**

# 第 18 课：GPT 类 Decoder-only Transformer 完整架构

第二阶段最后一课

前面我们已经把 Transformer 的各个组件拆开学习了。

今天要做一件很重要的事：**把所有组件组合起来，完整理解 GPT 是如何把一句话变成下一句话的。**

学完这一课，你应该能从整体架构上看懂 MiniMind 模型。

## 一、GPT 的完整架构

先看一张整体结构图。

![Decoder-only 语言模型结构（原创示意）](./blog-gpt.svg)

[medium.com](https://medium.com/%40lmpo/decoder-only-transformer-models-a-comprehensive-overview-c54dc3286d71)

GPT 的核心结构可以简化成：

```text
用户输入文本
     │
     ↓
  Tokenizer
     │
     ↓
   Token IDs
     │
     ↓
  Embedding
     │
     ↓
┌─────────────────────┐
│ Transformer Block 1 │
└─────────────────────┘
     │
     ↓
┌─────────────────────┐
│ Transformer Block 2 │
└─────────────────────┘
     │
     ↓
         ...
     │
     ↓
┌─────────────────────┐
│ Transformer Block N │
└─────────────────────┘
     │
     ↓
  Final RMSNorm
     │
     ↓
    LM Head
     │
     ↓
    Logits
     │
     ↓
  预测下一个 Token
     │
     ↓
  Tokenizer 解码
     │
     ↓
    输出文本
```

你可以看到，GPT 本质上就是：

**Embedding + 多层 Transformer Block + 输出层。**

下面逐个理解。

## 二、为什么 GPT 叫 Decoder-only？

先认识 Transformer 的三种经典结构。

![Encoder-only 结构（原创示意）](./blog-encoder.svg)

**1. Encoder-only**

代表：BERT。

可以同时看到前后文，适合理解文本、分类、提取信息等任务。

![Encoder-Decoder 结构（原创示意）](./blog-encoder-decoder.svg)

**2. Encoder-Decoder**

代表：T5。

Encoder 理解输入，Decoder 根据输入生成输出，常用于翻译、文本转换等任务。

![Decoder-only 生成结构（原创示意）](./blog-decoder.svg)

**3. Decoder-only**

代表：GPT、LLaMA。

使用带因果掩码的 Self-Attention，只根据前面的 Token 预测下一个 Token。

### Decoder-only 为什么能生成文本？

假设输入：

```text
我 喜欢
```

模型需要预测：

```text
苹果
```

它不能提前看到答案，只能根据已经出现的 Token 预测下一个 Token。

这就是自回归（Autoregressive）。

GPT 每次预测一个 Token，再把预测出来的 Token 接到输入后面，继续预测。

```text
我 喜欢
   ↓ 预测
我 喜欢 苹果
   ↓ 预测
我 喜欢 苹果 手机
   ↓ 预测
我 喜欢 苹果 手机。
```

这就是 GPT 文本生成的基本机制。

## 三、GPT 的输入：Token ID 如何进入模型？

假设用户输入：

```text
我喜欢人工智能
```

经过 Tokenizer，假设得到：

```python
input_ids = [101, 205, 309, 412]
```

这里的 ID 只是示意。

假设模型配置：

```python
vocab_size = 6400
hidden_size = 512
num_hidden_layers = 8
num_attention_heads = 8
```

Embedding 矩阵形状：

$$
E\in\mathbb{R}^{6400\times512}
$$

每个 Token ID 都从这个矩阵中查出对应的 512 维向量。

输入：

```text
[1, 4]
```

输出：

```text
[1, 4, 512]
```

这里：

- 1：Batch Size。
- 4：Token 数量。
- 512：每个 Token 的特征维度。

注意：模型不是直接理解汉字，而是把 Token 转换成向量，再通过神经网络处理这些向量。

## 四、经过多个 Transformer Block

Embedding 输出：

$$
X\in\mathbb{R}^{B\times T\times C}
$$

这里：

- B：批次大小。
- T：序列长度。
- C：隐藏维度。

然后依次经过多个 Block：

$$
X_1=Block_1(X)
$$

$$
X_2=Block_2(X_1)
$$

$$
X_3=Block_3(X_2)
$$

一直到：

$$
X_N=Block_N(X_{N-1})
$$

假设有 8 层 Block：

```text
Embedding
   ↓ [1,4,512]
Block 1
   ↓ [1,4,512]
Block 2
   ↓ [1,4,512]
Block 3
   ↓ [1,4,512]
...
Block 8
   ↓ [1,4,512]
```

每层都会进一步处理 Token 特征。

**重要：每个 Block 都不会改变 Token 数量和 hidden_size。**

所以最终仍然是：

$$
X_N:[1,4,512]
$$

## 五、Final RMSNorm：为什么最后还要归一化？

经过所有 Transformer Block 后，还会进行一次最终归一化：

$$
H=RMSNorm(X_N)
$$

例如：

```text
输入：[1,4,512]
输出：[1,4,512]
```

它和 Block 内部的 RMSNorm 不同。

Block 内部通常有两次 RMSNorm，而模型末尾还有一个 Final RMSNorm。

它的作用是对最终隐藏状态再做一次归一化，为输出预测提供更稳定的特征表示。

## 六、LM Head：隐藏向量如何变成词表分数？

这是今天最重要的新知识之一。

之前我们学习 MNIST 时，模型最后一层是：

```python
nn.Linear(128, 10)
```

因为 MNIST 只有 10 个类别。

GPT 也需要一个输出层，只不过它的分类数量不是 10，而是整个词表大小。

假设：

```python
hidden_size = 512
vocab_size = 6400
```

LM Head 就是：

```python
lm_head = nn.Linear(512, 6400, bias=False)
```

数学表达：

$$
Logits=HW_{head}^T
$$

形状变化：

```text
H：[1,4,512]
       ↓ LM Head
Logits：[1,4,6400]
```

什么意思？

每个 Token 位置都会得到 6400 个分数。

这 6400 个分数分别对应词表里的 6400 个 Token。

例如：

**最后一个位置的预测分数（示意）**

**苹果**

8.2

**香蕉**

5.6

**手机**

3.1

**电脑**

1.8

**汽车**

-0.5

这里只展示 6400 个 Token 中的 5 个，数值是虚构的 Logits。

Logits 是原始分数，不是概率。

分数越高，代表模型越倾向于预测这个 Token。

### 1. Logits 如何转换成概率？

使用 Softmax：

$$
P_i=\frac{e^{z_i}}{\sum_j e^{z_j}}
$$

例如三个 Token 的 Logits：

```python
logits = [2.0, 1.0, 0.1]
```

经过 Softmax 后：

```text
苹果：0.659
香蕉：0.242
手机：0.099
```

概率加起来等于 1。

### 2. 选择下一个 Token

最简单的方式是选择概率最大的 Token：

```python
next_token = torch.argmax(logits, dim=-1)
```

这叫 Greedy Decoding（贪心解码）。

实际生成时，还可以使用 Temperature、Top-K、Top-P 等采样策略，第五阶段后面的推理部分会专门深入讲解。

## 七、一个容易忽略的重点：为什么只取最后一个位置？

假设输入：

```text
我 喜欢 苹果 手机
```

经过 LM Head，输出：

```text
位置1：[6400个分数]
位置2：[6400个分数]
位置3：[6400个分数]
位置4：[6400个分数]
```

每个位置都预测它后面的 Token：

| 输入位置 | 训练时要预测 |
| --- | --- |
| 我 | 喜欢 |
| 喜欢 | 苹果 |
| 苹果 | 手机 |
| 手机 | 下一个 Token |

如果我们正在进行正常的文本生成，已经输入了完整的：

```text
我 喜欢 苹果 手机
```

那么当前最需要的是：

**最后一个位置的输出，因为它负责预测接下来出现的 Token。**

```python
last_logits = logits[:, -1, :]
```

形状：

```text
[1, 6400]
```

再进行 Softmax 和采样，得到下一个 Token ID。

这就是 GPT 为什么能够一轮一轮生成文本。

## 八、完整生成过程：从输入到输出

假设用户输入：

```text
今天天气
```

假设 Tokenizer 编码后：

```python
input_ids = [101, 205, 309]
```

模型执行：

**第一轮**

```text
输入：[101, 205, 309]
预测：412（很好）
```

**第二轮**

```text
输入：[101, 205, 309, 412]
预测：513（适合）
```

**第三轮**

```text
输入：[101, 205, 309, 412, 513]
预测：614（出门）
```

**第四轮**

```text
输入：[101, 205, 309, 412, 513, 614]
预测：EOS
```

EOS 表示序列结束（如果模型和生成模板使用了这个结束 Token）。

最后 Tokenizer 将 ID 解码为文字：

```text
今天天气很好，适合出门。
```

**自回归生成流程**

1. **输入 Prompt**

   用户提供初始文本。
2. **模型前向计算**

   经过 Embedding 和所有 Transformer Blocks。
3. **得到 Logits**

   取最后一个位置的词表分数。
4. **选择下一个 Token**

   Greedy 或采样。
5. **追加 Token**

   将新 Token 加入输入序列。
6. **重复计算**

   直到达到停止条件。

注意：上面是概念上的完整流程。真实推理一般会使用 KV Cache，避免每次都重新计算所有历史 Token。这个我们后面专门学习。

## 九、训练和推理有什么区别？

这是理解 GPT 非常关键的地方。

### 训练阶段

假设训练文本：

```text
我 喜欢 苹果 手机
```

模型输入：

```text
我 喜欢 苹果
```

训练标签：

```text
喜欢 苹果 手机
```

这就是 Next Token Prediction。

模型一次性处理整个序列，通过 Causal Mask 保证每个位置不能看到未来 Token。

然后计算预测结果与真实标签之间的 Cross Entropy Loss。

例如：

| 模型输入 | 预测目标 |
| --- | --- |
| 我 | 喜欢 |
| 我 喜欢 | 苹果 |
| 我 喜欢 苹果 | 手机 |

训练过程中，所有位置都可以贡献 Loss。

### 推理阶段

用户输入：

```text
我 喜欢
```

模型预测：

```text
苹果
```

然后继续：

```text
我 喜欢 苹果
```

预测：

```text
手机
```

推理阶段没有真实标签，因此不会计算训练 Loss，也不会进行反向传播和参数更新。

| 对比 | 训练 | 推理 |
| --- | --- | --- |
| 输入 | 训练文本 | 用户 Prompt |
| 标签 | 有 | 没有 |
| Loss | 计算 | 通常不计算 |
| 反向传播 | 有 | 没有 |
| 更新参数 | 有 | 没有 |
| 预测方式 | 整个序列并行计算 | 逐 Token 生成 |

## 十、完整 GPT 架构代码

下面给出一个教学版 GPT 主体代码。

前面课程已经实现过 RMSNorm、Attention、SwiGLU，这里重点展示它们如何组合成完整模型。

```python
import torch
import torch.nn as nn


class GPTModel(nn.Module):

    def __init__(
        self,
        vocab_size=6400,
        hidden_size=512,
        num_layers=8,
        num_heads=8,
        intermediate_size=1365
    ):
        super().__init__()

        # Token ID → 向量
        self.embedding = nn.Embedding(
            vocab_size,
            hidden_size
        )

        # 多层 Transformer Block
        self.layers = nn.ModuleList([
            TransformerBlock(
                hidden_size,
                num_heads,
                intermediate_size
            )
            for _ in range(num_layers)
        ])

        # 最终归一化
        self.norm = nn.RMSNorm(hidden_size)

        # 隐藏向量 → 词表分数
        self.lm_head = nn.Linear(
            hidden_size,
            vocab_size,
            bias=False
        )

    def forward(self, input_ids):

        # [B,T] → [B,T,C]
        x = self.embedding(input_ids)

        # 依次通过 Transformer Blocks
        for layer in self.layers:
            x = layer(x)

        # Final RMSNorm
        x = self.norm(x)

        # [B,T,C] → [B,T,Vocab]
        logits = self.lm_head(x)

        return logits


# 创建模型
model = GPTModel()

# 假设输入 1 个句子，4 个 Token
input_ids = torch.tensor([
    [101, 205, 309, 412]
])

logits = model(input_ids)

print(logits.shape)
```

预期输出：

```text
torch.Size([1, 4, 6400])
```

这里的代码仍然是教学版：

- Attention 需要包含 Causal Mask。
- 尚未接入完整 RoPE。
- 没有 KV Cache。
- 没有 Chat Template。
- 没有完整训练逻辑。

真实 MiniMind 的实现会在这些地方增加更多细节。

## 十一、现在认识 MiniMind 的模型配置

当你打开 MiniMind 项目时，通常会看到类似下面的模型配置：

```python
@dataclass
class MiniMindConfig:
    vocab_size: int = 6400
    hidden_size: int = 512
    num_hidden_layers: int = 8
    num_attention_heads: int = 8
    intermediate_size: int = 1365
```

不同版本和模型规模可能有差异。

这些参数对应的含义：

| 配置 | 含义 |
| --- | --- |
| vocab_size | 词表大小 |
| hidden_size | 每个 Token 的隐藏维度 |
| num_hidden_layers | Transformer Block 数量 |
| num_attention_heads | Attention Head 数量 |
| intermediate_size | FFN 中间层维度 |

这些参数决定了模型的结构和规模。

例如：

- 增大 hidden_size：每个 Token 的特征维度增加。
- 增加 num_hidden_layers：堆叠更多 Block。
- 增大 intermediate_size：FFN 的中间维度增加。
- 增大 vocab_size：输出分类数量增加，Embedding 和 LM Head 通常也会变大。

## 十二、本课总结：GPT 究竟是什么？

把今天的知识压缩成一句话：

**GPT 是一个接收 Token ID，通过多层 Transformer 网络提取上下文特征，再通过 LM Head 预测下一个 Token 的自回归语言模型。**

完整流程：

```text
文本
 ↓
Tokenizer
 ↓
Token IDs
 ↓
Embedding
 ↓
Transformer Blocks × N
 ↓
Final RMSNorm
 ↓
LM Head
 ↓
Logits
 ↓
Softmax / Sampling
 ↓
下一个 Token
 ↓
循环生成
```

你现在已经学习了：

- 神经元、梯度、反向传播。
- MLP 和 MNIST。
- Tokenizer、Embedding。
- RoPE、Self-Attention、QKV。
- Multi-Head Attention。
- FFN、SwiGLU。
- Residual、RMSNorm。
- Transformer Block。
- GPT Decoder-only 完整架构。

这意味着你已经从零理解了一个 GPT 模型的基本组成。

## 十三、本阶段综合测试

**第二阶段综合测试**

先独立作答，再核对本节参考答案。

**1. GPT 的 Decoder-only 主要使用什么注意力机制？**

- 双向 Self-Attention
- 带 Causal Mask 的 Self-Attention
- Cross-Attention

**2. 假设 hidden_size=512、vocab_size=6400，LM Head 的输出维度是多少？**

- 512
- 6400
- 8

**3. 输入有 4 个 Token，模型输出 Logits 的形状通常是什么？**

- [B,4,6400]
- [B,512]
- [B,6400,4]

**4. 为什么生成时通常取 logits[:, -1, :]？**

- 因为第一个位置不能计算
- 因为最后一个位置负责预测当前序列后面的 Token
- 因为前面的位置没有 Logits

**5. 训练 GPT 时，为什么可以一次处理多个 Token？**

- 因为训练不使用 Attention
- 因为 Causal Mask 保证每个位置不看未来
- 因为模型可以提前知道答案

**6. 推理阶段生成下一个 Token 后，通常会怎样做？**

- 直接结束
- 把 Token 追加到序列，再继续预测
- 重新初始化模型参数

**7. LM Head 输出的 Logits 是什么？**

- 原始分数
- 已经归一化的概率
- Token ID

### 参考答案与解析

1. 带 Causal Mask 的 Self-Attention。2. 6400。3. [B,4,6400]。4. 最后位置预测序列之后的 token。5. Causal Mask 保障各位置不读未来。6. 把新 token 追加并继续预测。7. 原始分数。

**第二阶段完成！**

**Transformer 原理**

18 / 18 完成

从神经网络基础一路走到了完整 GPT 架构。

## 下一阶段：阅读 MiniMind 模型源码

接下来不再只是学习抽象原理，而是开始接触真实项目代码。

第三阶段共 11 节：

| 课程 | 内容 |
| --- | --- |
| 第 19 课 | MiniMind 项目结构、配置参数 |
| 第 20 课 | Tokenizer 与数据编码 |
| 第 21 课 | Embedding 层源码 |
| 第 22 课 | RMSNorm 源码 |
| 第 23 课 | RoPE 源码 |
| 第 24 课 | Attention 源码 |
| 第 25 课 | KV Cache 源码 |
| 第 26 课 | FFN / SwiGLU 源码 |
| 第 27 课 | Transformer Block 源码 |
| 第 28 课 | MiniMind 完整前向传播 |
| 第 29 课 | Logits 与下一个 Token 预测 |

**第 19 课：MiniMind 项目结构与配置参数。**

我们会从项目目录开始，弄清楚模型代码、训练代码、数据集和配置文件分别负责什么，再逐步进入源码。不会跳过任何核心模块。

---

[全系列目录](/blog/minimind/course-guide) · [上一课：第 17 课](/blog/minimind/lesson-seventeen) · [下一课：第 19 课](/blog/minimind/lesson-nineteen)
