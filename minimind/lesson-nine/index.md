---
title: "第 09 课：Tokenizer：文字如何转换成 Token"
date: "2026-12-30"
updatedAt: "2026-12-30T03:37:21Z"
author: "Admin"
summary: "MiniMind 大模型训练系列第 09 课 · Transformer 原理：Tokenizer：文字如何转换成 Token。涵盖原理、源码或代码实践及知识检查。"
tags: "MiniMind,大模型训练,PyTorch,Transformer 原理"
---

# 第二阶段：Transformer 原理

# 第 09 课：Tokenizer——文字如何转换成 Token？

上一阶段我们用 MNIST 训练了一个神经网络。

还记得 MNIST 的输入吗？

一张 28×28 的图片，最终变成了 784 个数字，组成一个 Tensor，送进神经网络。

但现在换成大语言模型：

用户输入：

> 我喜欢学习人工智能。

神经网络能直接接收这句话吗？

**不能。神经网络处理的是数字，不是中文字符串。**

所以，在文字进入 Transformer 之前，必须先经过一个重要组件：**Tokenizer（分词器）**。

![Token 化流程：字符串、片段、词元编号](./p09-tokenizer-flow.svg)

## 一、Tokenizer 到底做什么？

先看完整流程：

**原始文本**

我喜欢学习人工智能

Tokenizer：切分文本

**Tokens（文本片段）**


$$"我", "喜欢", "学习", "人工", "智能"$$


仅为示意，实际切分由具体 Tokenizer 决定

查词表，转换为整数

**Token IDs（数字编号）**


$$101, 205, 306, 407, 508$$


数字仅为示意

Embedding：下一课学习

**向量 Tensor**


`[0.12, -0.35, …]`（向量的部分坐标，仅为示例）

进入 Transformer 网络

Tokenizer 主要完成两件事：

1. 把文本切分成 Token。
2. 把每个 Token 转换成词表中的数字 ID。

反过来也可以将 Token ID 解码回文本。

## 二、Token 到底是什么？

这是本课最重要的概念之一。

很多人会认为：

- 一个汉字就是一个 Token。
- 一个英文单词就是一个 Token。
- 一个标点符号就是一个 Token。

其实都不一定。

**Token 是模型词表中的一个基本文本单元。**

一个 Token 可能是：

| 类型 | 示例 |
|--------|--------|
| 单个汉字 | 我 |
| 多个汉字 | 人工智能 |
| 英文单词 | apple |
| 单词的一部分 | learn、ing |
| 标点 | ， |
| 其他字符组合 | 数字或特殊符号 |

例如：

`unbelievable`

可能被切成：

```text
["un", "believ", "able"]
```

而不一定是一个完整单词。

中文也是一样：

```text
"我喜欢机器学习"
```

可能被切成：

```text
["我", "喜欢", "机器", "学习"]
```

也可能切成其他组合。

这取决于模型使用的 Tokenizer 和它训练出来的词表。

### 词表（Vocabulary）是什么？

可以把它理解为一本字典。

假设我们有一个极其简单的词表：

| Token | Token ID |
|--------|--------|
| 我 | 0 |
| 喜欢 | 1 |
| 机器 | 2 |
| 学习 | 3 |
| 人工智能 | 4 |
|
$$UNK$$
 | 5 |

那么：

```text
我喜欢机器学习
```

就可以转换为：

```python
[0, 1, 2, 3]
```

这里：

- Vocabulary：整个词表。
- Token：词表中的文本单元。
- Token ID：这个单元对应的数字编号。
- Vocab Size：词表大小，这里是 6。

注意：Token ID 只是编号。

ID 为 1000 的 Token，并不比 ID 为 100 的 Token 更重要，也不代表它们的语义大小。

## 三、为什么不直接按单词切分？

假设我们直接使用完整单词作为词表。

训练语料中有：

```text
我喜欢机器学习
```

词表里有：

```text
我、喜欢、机器、学习
```

但后来用户输入：

```text
我喜欢深度学习
```

如果词表里没有「深度」，就可能出现未知词问题。

这就是纯粹的词级分词面临的一个问题。

解决方案之一就是：**子词算法（Subword Tokenization）**。

目前很多大语言模型采用子词或字节级别的 Tokenizer。

常见算法包括：

- BPE（Byte Pair Encoding）
- WordPiece
- Unigram

MiniMind 使用什么实现，我们后面会结合它的真实源码来看。

## 四、BPE 是怎么工作的？

我们重点学习 BPE。

它的核心思想很简单：

**不断把语料中经常相邻出现的符号合并，逐渐形成更大的 Token。**

举个简化例子。

假设训练语料是：

```text
low
lower
newest
```

第一步：拆成基础字符。

```text
l o w
l o w e r
n e w e s t
```

第二步：统计相邻字符组合的出现频率。

例如：

```text
l + o
o + w
w + e
e + r
e + s
s + t
```

第三步：找到频率较高的组合，进行合并。

假设先合并：

```text
l + o → lo
```

再合并：

```text
lo + w → low
```

于是：

```text
low
```

就可能变成一个完整 Token。

继续合并，词表逐渐扩大。

![BPE 合并示意：优先合并频繁相邻片段](./p09-bpe-merge.svg)

实际 BPE 还有预分词、字节处理、合并规则排序等细节。这里先理解核心原理即可。

### BPE 有什么好处？

1. 常见词可以作为一个 Token，减少 Token 数量。
2. 生僻词可以拆成多个子词，不必把所有单词都提前加入词表。
3. 词表大小可控。
4. 可以处理训练时没完整出现过的新词。

这就是为什么大语言模型通常不直接使用「一个完整单词对应一个 ID」的方案。

## 五、Token 数量为什么重要？

假设用户输入了 1000 个汉字。

它不一定对应 1000 个 Token。

实际 Token 数量取决于 Tokenizer。

Token 数量会影响很多东西：

| 影响 | 原因 |
|--------|--------|
| 上下文长度 | 模型通常按 Token 计算上下文窗口 |
| 推理速度 | 处理的 Token 越多，通常计算量越大 |
| KV Cache | 保存历史 Token 对应的注意力缓存 |
| 推理成本 | 很多模型服务按输入、输出 Token 计费 |
| 模型参数量 | 词表大小会影响 Embedding 和输出层参数 |

这里先记住：

**大语言模型预测的是下一个 Token，而不是直接预测下一个汉字或单词。**

例如模型收到：

```text
今天天气
```

它不是直接计算「明天」这个汉字或词语，而是先计算词表中所有 Token 对应的预测分数，再选择或采样下一个 Token。

后面学习 Logits 和生成过程时会深入讲解。

## 六、特殊 Token 是什么？

除了普通文本 Token，模型还会有一些特殊 Token。

| 名称 | 作用 |
|--------|--------|
| BOS | 表示一段序列开始 |
| EOS | 表示一段序列结束 |
| PAD | 补齐序列长度 |
| UNK | 表示未知 Token |

不同模型不一定全部使用这些 Token，具体名称和 ID 也可能不同。

另外，聊天模型还可能有表示角色和消息边界的特殊标记。

例如：

```text
<user>你好</user>
<assistant>你好！</assistant>
```

这里只是示意。真实模型可能采用专门的消息边界 Token 和 Chat Template。

这些内容在后面的 SFT 阶段还会专门学习。

## 七、Tokenizer 和 Embedding 有什么区别？

这是一个非常重要的分界线。

| 组件 | 输入 | 输出 | 本质 |
|--------|--------|--------|--------|
| Tokenizer | 字符串 | 整数 ID | 文本编码 |
| Embedding | 整数 ID | 浮点向量 | 向量查表 |

例如：

```text
"机器学习"
    ↓ Tokenizer
[1234, 5678]
    ↓ Embedding
[
  [0.12, -0.35, 0.28, ...],
  [0.45,  0.17, 0.62, ...]
]
```

注意：

Tokenizer 不负责学习语义向量。

Embedding 才会把 Token ID 映射到模型可以计算的向量。

下一课我们会讲：

**为什么一个整数 ID 能通过 Embedding 变成几百维甚至几千维的向量？**

---

## 八、Python 实战：自己训练一个 BPE Tokenizer

这次我们不下载现成的大模型，而是自己训练一个小型 Tokenizer。

这样能真正看到 Tokenizer 是怎么建立词表、切分文本的。

### 1\. 安装依赖

在上一课的 Python 虚拟环境中执行：

```bash
pip install tokenizers
```

这里使用 Hugging Face 的 `tokenizers` 库，但我们训练的是自己的小型 BPE，不是 MiniMind 的 Tokenizer。

### 2\. 准备训练语料

```python
corpus = [
    "我喜欢机器学习",
    "我喜欢人工智能",
    "人工智能正在改变世界",
    "机器学习是人工智能的重要基础",
    "I like machine learning",
    "I like deep learning",
    "machine learning is interesting",
    "deep learning is powerful",
]
```

这些文本就是 Tokenizer 学习词表的材料。

### 3\. 训练 Tokenizer

```python
from tokenizers import Tokenizer, models, trainers
from tokenizers import pre_tokenizers, decoders

# 创建 BPE 模型
tokenizer = Tokenizer(
    models.BPE(unk_token="[UNK]")
)

# 使用 ByteLevel 预分词
tokenizer.pre_tokenizer = (
    pre_tokenizers.ByteLevel(add_prefix_space=False)
)

tokenizer.decoder = decoders.ByteLevel()

# 定义训练器
trainer = trainers.BpeTrainer(
    vocab_size=300,
    min_frequency=2,
    special_tokens=[
        "[UNK]",
        "[BOS]",
        "[EOS]",
        "[PAD]"
    ],
    initial_alphabet=pre_tokenizers.ByteLevel.alphabet()
)

# 训练
tokenizer.train_from_iterator(corpus, trainer)

print("词表大小：", tokenizer.get_vocab_size())
```

这里有几个关键点：

- `models.BPE()`：选择 BPE 算法。
- `BpeTrainer()`：负责训练词表和合并规则。
- `vocab_size=300`：希望词表规模最多达到 300 左右，不保证一定达到。
- `min_frequency=2`：组合至少出现一定次数才考虑合并。
- `special_tokens`：预先加入特殊 Token。
- `ByteLevel`：以字节级别的方式处理文本，能避免普通字符词表遇到很多未知字符的问题。

### 4\. 编码与解码

```python
text = "我喜欢学习人工智能"

# 文本 → Token
encoding = tokenizer.encode(text)

print("原文：", text)
print("Tokens：", encoding.tokens)
print("Token IDs：", encoding.ids)

# Token ID → 文本
decoded = tokenizer.decode(encoding.ids)

print("解码结果：", decoded)
```

运行后，你会看到：

- Tokens：文本被拆成了哪些片段。
- Token IDs：每个片段对应的数字。
- 解码结果：把数字还原成文本。

具体输出会根据训练语料和库版本有所不同，不要把某一次输出当成固定规则。

### 5\. 保存和加载

```python
# 保存
tokenizer.save("my_tokenizer.json")

# 加载
loaded_tokenizer = Tokenizer.from_file(
    "my_tokenizer.json"
)

result = loaded_tokenizer.encode("机器学习")

print(result.tokens)
print(result.ids)
```

(实战重点)

我们现在已经自己训练出了一个 Tokenizer。

但有一个非常重要的注意事项：

**不能拿自己训练的 Tokenizer 去加载 MiniMind 的模型权重进行推理。**

因为 MiniMind 的 Embedding 矩阵中，每一行都对应它自己 Tokenizer 的某个 Token ID。

如果 Token ID 的映射关系不同，模型就会把数字理解成完全不同的 Token。

所以：

**Tokenizer 和模型权重必须匹配。**

---

## 九、本课知识总结

今天需要建立这条完整认知：

## 文本进入大模型的第一步

原始文本 String

Tokenizer

Token IDs（整数）

Embedding（向量）

Transformer

## 十、知识小测

试着自己回答下面 6 道题，看看是否真正理解了。

**第 09 课离线自测（补写）**

1. Token ID 是模型预测概率吗？
2. BPE 如何增加子词词表？
3. 一个汉字一定是一个 Token 吗？
4. BOS、EOS、PAD 分别是什么？
5. Tokenizer 与 Embedding 的区别？
6. 词表大小一样是否可以任意换 tokenizer？

### 参考答案与解析

1. 不是，是词表中的离散编号。
2. 统计并合并频繁的相邻片段，形成有顺序的合并规则。
3. 不一定，取决于分词规则。
4. 序列开始、结束、补位等特殊标记，具体ID由分词器配置确定。
5. 前者将文本映射为 ID，后者将 ID 映射为可训练向量。
6. 不可以，ID 与权重行的对应也必须一致。


---

## 下一课预告

**第 10 课：Embedding——Token ID 如何变成向量？**

我们会从一个简单的矩阵开始，逐步弄明白：

1. 为什么一个整数 ID 能变成几百维向量？
2. Embedding 矩阵长什么样？
3. `vocab_size × hidden_size` 是什么意思？
4. PyTorch 的 `nn.Embedding()` 是怎么工作的？
5. Embedding 中的向量是怎么通过反向传播训练出来的？

这节课结束后，我们就真正进入 Transformer 的数字计算世界了。

---

[全系列目录](/blog/minimind/course-guide) · [上一课：第 08 课](/blog/minimind/lesson-eight) · [下一课：第 10 课](/blog/minimind/lesson-ten)
