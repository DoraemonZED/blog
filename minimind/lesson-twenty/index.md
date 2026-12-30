---
title: "第 20 课：MiniMind Tokenizer 与数据编码源码"
date: "2026-12-30"
updatedAt: "2026-12-30T03:37:21Z"
author: "Admin"
summary: "MiniMind 大模型训练系列第 20 课 · MiniMind 源码阅读：MiniMind Tokenizer 与数据编码源码。涵盖原理、源码或代码实践及知识检查。"
tags: "MiniMind,大模型训练,PyTorch,MiniMind 源码阅读"
---

# 第 20 课：MiniMind Tokenizer 与数据编码源码

**第三阶段：MiniMind 源码阅读 · 20/63**

## 本课目标

在真实词表上逐个检查编号、特殊标记和补位；对照 AutoTokenizer 的加载与调用。

> 本课源码解析基于课程使用的 MiniMind 固定提交 6c774d858ac7；上游版本会变化，运行前先检查 git rev-parse HEAD 与脚本参数。原理示例和练习不代表已在你的电脑上完成训练。

你把模型和分词器都换成「6400 个词元」的版本，程序顺利跑完，但给「河面」续写出来的字全乱了。两个词表大小一致，究竟还差了什么？用一张只有八行的词表就能重现这个故障。

## 先让编号和含义错一次位

假设有这样一份教学词表。前面三个编号留给特殊符号，后面存普通文本片段。为了把错误看得更清楚，我们先规定遇到重叠的片段总取最长者。这只是本节玩具编码器的规则。

 | 编号 | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
 | 片段 | 补位 | 开头 | 结束 | 河 | 面 | 结冰 | 河面 | 了 |

读到「河面结冰了」时，最开始能匹配「河」和「河面」。按约定选择后者，指针前进两个字符。接着匹配「结冰」和「了」。五个汉字变成三枚词元 $[6,5,7]$。把第 5 行与第 6 行对调，再拿旧编号去新表解码，得到的竟是「结冰河面了」。

这也会发生在输入端。嵌入矩阵的第六号行已经通过训练，学会在「河面」出现时提供一组特征。新分词器却把「结冰」送去了同一行。张量形状没有变化，程序没有理由报告矩阵维度错误。**模型权重与分词规则、编号顺序共同构成可复用的模型版本。**

![按本课玩具词表读取三行　·　编号与词表顺序绑定。原文五个字，匹配三个片段，查表得 6 5 7，取出三行向量](./expanded-16.svg)

*图：本例的数字只服务于手算。真实编号应由课程指定的本地分词器打印，不能凭汉字顺序猜测。*

## 项目启动时加载了哪些信息

跟进 [`trainer/trainer_utils.py`](https://github.com/jingyaogong/minimind/blob/6c774d858ac7069e89c45c9968420438df8d0bb8/trainer/trainer_utils.py#L141-L156) 的 `init_model`。默认分词器路径是 `../model`，因为训练脚本按从 `trainer` 目录启动来约定相对路径。在仓库根目录单独做实验，路径应写成 `./model`。路径指错时，优先打印工作目录，确认实际打开的是哪份文件。

[`model/tokenizer.json`](https://github.com/jingyaogong/minimind/blob/6c774d858ac7069e89c45c9968420438df8d0bb8/model/tokenizer.json) 保存编码器运行所需的分词模型和处理规则。检查其中的 `model`、`pre_tokenizer` 与 `decoder`，分别回答「怎样组合已有片段」「进入组合前怎样分段」「怎样恢复文字」。真实的 BPE 通过训练得到的合并优先级决定片段，不能用本节的最长匹配替代它。处理中文时，有时几枚编号才能拼回一个完整字符，逐枚单独解码可能出现替代字符。

[`model/tokenizer_config.json`](https://github.com/jingyaogong/minimind/blob/6c774d858ac7069e89c45c9968420438df8d0bb8/model/tokenizer_config.json) 补充 Transformers 包装器需要的设置，包括要使用的类、特殊标记和对话模板。当前版本把编号 0 的 `<|endoftext|>` 用于补位，编号 1 的 `<|im_start|>` 作开头，编号 2 的 `<|im_end|>` 作结束。名称容易让人误读，数据管线实际读取的是各个角色对应的 ID。

## 把词表故障做成一项检查

```python
pieces = ["[PAD]", "[BOS]", "[EOS]", "河", "面", "结冰", "河面", "了"]
text = "河面结冰了"
ids = []
i = 0
while i < len(text):
    choices = [j for j in range(3, len(pieces))
               if text.startswith(pieces[j], i)]
    if not choices:
        raise ValueError(f"未覆盖字符，位置 {i}")
    j = max(choices, key=lambda k: len(pieces[k]))
    ids.append(j)
    i += len(pieces[j])

def decode(table, seq):
    return "".join(table[j] for j in seq)

assert decode(pieces, ids) == text
swapped = pieces.copy()
swapped[5], swapped[6] = swapped[6], swapped[5]
print(ids, decode(swapped, ids))
print([1, *ids, 2, 0, 0])
```

把输入临时换成「河面结冰了！」。此时失败发生在感叹号处，说明这张手制词表覆盖不足。若为了让程序不报错而默默丢弃感叹号，解码结果就无法复原原始文本。保留空格、换行、标点和中英文混排的测试句，能让这类问题在训练之前暴露出来。

## 回到 MiniMind 核验一条真实样本

下列代码从仓库根目录运行。先只编码正文，再看短句如何补位，最后观察相同文字作为用户消息时增加了哪些角色和边界符号。请同时观察打印的原始编号与解码字符串。

```python
from transformers import AutoTokenizer

tok = AutoTokenizer.from_pretrained("./model", local_files_only=True)
s = "河面结冰了。"
ids = tok.encode(s, add_special_tokens=False)
print(len(tok), tok.vocab_size, max(tok.get_vocab().values()))
print(tok.pad_token_id, tok.bos_token_id, tok.eos_token_id)
print(ids, tok.convert_ids_to_tokens(ids))
print(tok.decode(ids, clean_up_tokenization_spaces=False))
batch = tok([s, "河"], padding=True, add_special_tokens=False,
            return_tensors="pt")
print(batch.input_ids, batch.attention_mask)
msg = [{"role": "user", "content": s}]
print(repr(tok.apply_chat_template(msg, tokenize=False,
                                   add_generation_prompt=True)))
```

短句为了和长句堆叠，需要补到同样长度。`input_ids` 里放实际编号，`attention_mask` 里通常用 1 标记正文、0 标记补位。看二者的对应关系，再比较 `len(tok)` 与基础词表大小。新增符号可能使两者不同，必须保证实际会送进模型的所有编号都落在嵌入表的行号范围内。

对话模板还会插入角色、换行和回复起点。调试时保留 `repr` 的结果，空白符也属于输入。若先渲染成字符串再另行编码，应核查边界标记是否已经由模板生成，防止重复添加。预训练课将由数据集显式补上首尾，普通语料不必先伪装成用户提问。

### 设计一份可以随权重一起保存的检查记录

挑四条有意刁钻的文本。第一条在「河面」前加空格，第二条在中间插入换行，第三条写成「温度−2°C」，第四条在段首放一个真实的表情符号。为每一条保留输入原样、编号列表、完整解码和是否应用模板四列。以后迁移机器或更新依赖时，用旧分词器的记录对照新环境，哪怕只有一个编号变化也要先定位原因。

还要单独测试一条含有字面特殊标记的文本。例如技术文档里可能原样写出了结束符。若它被识别成控制编号，正文中就会混进提前结束的信号。此时要根据语料用途决定是否保留、转写为普通文字或单独移出训练集合。不要无条件清掉所有尖括号，那会同时破坏数学表达与网页示例。分词器给你提供了观察依据，最后的处理规则需要和训练目标一致。

建议把检查记录与分词器文件一同保存。以后更换模型时，把同一组测试句同时交给两个版本，先比较能否还原，再比较每个片段占用的编号。

## 判断错误属于哪一层

### 两个分词器各自都能完美往返，能否证明它们兼容同一套权重？

各自编码再解码只验证内部一致。两个表同时交换编号也能各自还原。应固定测试文本，比较两者的 ID 序列和特殊符号映射，再对照模型保存时归档的文件。

### 给教学序列加开头、结束，再补到七个位置，掩码是什么？

三个正文词元加首尾得到五个有效位置。右侧放两个补位，编号为 [1,6,5,7,2,0,0]，掩码为 [1,1,1,1,1,0,0]。结束符本身有效。

### 模型有 6400 行，新增符号的 ID 为 6400，会发生什么？

从零编号的最大合法行号是 6399。访问第 6400 号行会越界。需要同步调整嵌入和输出投影，并训练新增行。仅修改配置文件中的词表数字不能替现有权重增加一行。

## 补充实验与检查

请先实际运行 `ids = tok.encode("我喜欢苹果", add_special_tokens=False)`，用 `zip(ids, tok.convert_ids_to_tokens(ids))` 打印每项。不要预设编号。再 `tok(["你好", "我喜欢苹果和香蕉"], padding=True, return_attention_mask=True)`，对比两行的 mask。注意 padding mask 与因果 mask 是两回事。


## 源码与延伸阅读

项目链接固定到同一次提交。文中的演算和练习为教学示例，运行条件见各代码块。

- [model/tokenizer_config.json](https://github.com/jingyaogong/minimind/blob/6c774d858ac7069e89c45c9968420438df8d0bb8/model/tokenizer_config.json)

- [trainer/trainer_utils.py　行 141–156](https://github.com/jingyaogong/minimind/blob/6c774d858ac7069e89c45c9968420438df8d0bb8/trainer/trainer_utils.py#L141-L156)

---

[全系列目录](/blog/minimind/course-guide) · [上一课：第 19 课](/blog/minimind/lesson-nineteen) · [下一课：第 21 课](/blog/minimind/lesson-twenty-one)
