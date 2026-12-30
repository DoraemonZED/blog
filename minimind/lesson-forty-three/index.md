---
title: "第 43 课：Chat Template 与对话格式源码"
date: "2026-12-30"
updatedAt: "2026-12-30T03:37:21Z"
author: "Admin"
summary: "MiniMind 大模型训练系列第 43 课 · SFT 监督微调：Chat Template 与对话格式源码。涵盖原理、源码或代码实践及知识检查。"
tags: "MiniMind,大模型训练,PyTorch,SFT 监督微调"
---

# 第 43 课：Chat Template 与对话格式源码

**第五阶段：SFT 监督微调 · 43/63**

## 本课目标

使用同一模板训练与推理，检查角色和生成前缀。

> 本课源码解析基于课程使用的 MiniMind 固定提交 6c774d858ac7；上游版本会变化，运行前先检查 git rev-parse HEAD 与脚本参数。原理示例和练习不代表已在你的电脑上完成训练。

同一条消息，在训练时写成“用户问，助手答”，上线后改成“问，答”。人眼几乎不受影响，模型却开始把提问原样复述出来。怎样确认推理时递给它的最后一个词元，正好对应训练时即将开始作答的位置？

## 模型收到的是一条有顺序的序列

我们在程序里用列表表达对话，第一条写规则，第二条摆出公告，第三条是回答。模型的输入张量里没有一列叫 `role`。这些角色信息要先变成一段可以编码的文本，和消息内容一同进入注意力层。负责完成这项转换的规则叫作聊天模板。

打开 [`model/tokenizer_config.json`](https://github.com/jingyaogong/minimind/blob/6c774d858ac7069e89c45c9968420438df8d0bb8/model/tokenizer_config.json)，先看 `bos_token` 和 `eos_token`。本版本把 `<|im_start|>` 用作消息开始，把 `<|im_end|>` 用作消息结束。角色名紧接着开始标记，随后有换行，接着才是正文。一条对话里可以出现多组起止标记。不要因为字段名里有“开始”，就误以为整段只能出现一次。

对不带工具和额外内容的简单消息，完整模板的渲染结果可以长成下面这样。为了看清空行，这里把换行显示成 `\n`，每个物理行代表一条消息。

```text
<|im_start|>system\n只依据公告回答。<|im_end|>\n
<|im_start|>user\n北馆周六 9 点开门。几点开门？<|im_end|>\n
<|im_start|>assistant\n<think>\n\n</think>\n\n9<|im_end|>\n
```

最后一条里有一对空标签，来自这份模板的默认渲染规则。即使编辑只填了一个数字，编码之前也可能出现这些额外字符。**原始消息、模板文本、实际输入编号**是三个可以分别打印和核对的对象。

![训练与推理共享同一段回答前缀　·　简化示意。消息列表，模板安排边界，分词器编码，最后位置预测](./expanded-31.svg)

*图：训练时完整答案已经在序列里。推理时只送到回答之前，再让模型产生第一个新词元。*

## 先找到两个序列分开的那一格

把上述三条消息一起交给 `apply_chat_template`，`add_generation_prompt=False`，适合生成带答案的训练文本。推理时应当拿走最后一条完整回答，只提供前两条，再令 `add_generation_prompt=True`。模板会补上助手的起始部分，让序列停在可以开始写内容的位置。若把答案也交进去，你测到的可能是让模型接着别人已经给出的解答再写一轮。

暂时用单字母代替若干完整编号，令 U、A 为用户和助手的头部，E 为结束，N 为换行，Q 为问题，X 为答案。省略系统消息与空标签后，训练序列是 `U Q E N A X E N`。推理前缀是 `U Q E N A`，长度为 5，最后一格下标是 4。训练时第 4 格的输出学习预测第 5 格的 X。推理时读取的也是第 4 格的输出。这个对齐关系要落实到分词后的编号。

假如助手头部后本来带一个换行，却在推理端被 `strip()` 顺手删掉，最后一格可能就从换行移到了角色名。模型此时很可能先预测换行。如果你只允许生成一个词元，屏幕上就会像什么也没输出。这个例子也解释了为什么排查格式问题时要用 `repr` 看原始字符串。

## 写一个最小渲染器，亲手制造一次错位

以下程序仅覆盖本课的普通文本消息。它保留默认的空标签，刻意不实现工具调用等额外分支。观察两个字符串第一次不同的位置，比只比较字符串总长度更有帮助。

```python
start, end = "<|im_start|>", "<|im_end|>"
empty = "<think>\n\n</think>\n\n"

def render(messages, generate=False):
    out = []
    for role, body in messages:
        head = start + role + "\n"
        if role == "assistant":
            head += empty
        out.append(head + body + end + "\n")
    if generate:
        out.append(start + "assistant\n" + empty)
    return "".join(out)

dialog = [("system", "只依据公告回答。"),
          ("user", "北馆周六 9 点开门。几点开门？")]
train = render(dialog + [("assistant", "9")])
prompt = render(dialog, generate=True)
assert train == prompt + "9" + end + "\n"
bad = prompt.rstrip("\n")
for text in (prompt, bad):
    print("末尾", repr(text[-20:]))
    print("下一个字符", repr(train[len(text)]))
assert train[len(bad)] == "\n"
```

两段前缀都能通过 `train.startswith(text)`，但第一段后面就是 9，第二段后面还有换行。检查“是不是开头的一部分”还不够，必须确认**下一个要预测的目标**。本实验按字符切片，实际词元可能覆盖多个字符，分开的字符串分别编码再拼接也可能与整段编码不同。

## 让本地分词器给出可检查的证据

在已安装项目依赖的仓库根目录运行下例。它选择模板保留空标签的分支，对完整序列和提示分别编码。若断言失败，先输出分歧附近的编号和解码结果，检查版本、空白字符及是否重复添加了特殊词元。

```python
from transformers import AutoTokenizer
tok = AutoTokenizer.from_pretrained("model", local_files_only=True)
user = {"role": "user", "content": "北馆周六 9 点开门。几点开门？"}
answer = {"role": "assistant", "content": "9"}
def encode(messages, generate):
    text = tok.apply_chat_template(messages, tokenize=False,
                                   add_generation_prompt=generate,
                                   open_thinking=False)
    return tok(text, add_special_tokens=False).input_ids

p = encode([user], True)
t = encode([user, answer], False)
print(p[-8:], t[len(p)-8:len(p)+4])
assert t[:len(p)] == p
print(repr(tok.decode(t[len(p):], skip_special_tokens=False)))
```

在 [`dataset/lm_dataset.py`](https://github.com/jingyaogong/minimind/blob/6c774d858ac7069e89c45c9968420438df8d0bb8/dataset/lm_dataset.py) 里还要往下追一步。`SFTDataset` 对普通消息可能随机补入系统提示，模板后处理又会以约八成概率移除固定的空标签片段。于是同一份原始材料经过两次取样，序列长度可能不同。比较训练和推理时，应固定样本、控制随机分支，并在模板后处理结束后再比较。`eval_llm.py` 的 `open_thinking` 开关也会改变助手头部的结尾。

把这条检查保存为回归用例。每次更换分词器，先用不含工具的固定问答核对一轮，再试一条有历史的对话。后一条尤其能暴露历史助手答案缺少结束标记的问题。

例如第二轮只问“那几点闭馆”，单看最后一条，连哪一家馆都无法确定。回看渲染结果时，应能依次找到上一轮公告、上一轮的答复和本轮的追问。若前两段都不在，缺失的是历史消息，换一种结束标记也无法让模型补回公告。

## 边界检查

### 用户的上一轮提问已结束，当前问题也已结束，为什么仍需要助手起始部分？

结束标记只表明上条消息关闭。再加入助手头部，才把“下一段由助手发言”作为已知条件。分别打印两种情况下的最后几个编号，看模型下一步需要预测的是角色标记还是答复内容。

### 完整序列有 27 个词元，助手正文从下标 21 开始。只想让模型自己写正文，应该保留多少个输入词元？

保留下标 0 到 20，共 21 个。用最后一格也就是下标 20 的输出预测正文的第一格。若保留 22 个，参考答案的首个词元已经泄漏进提示。

### 完整对话在屏幕上看起来相同，分词后的长度却多了一个，应先检查哪里？

先用 `repr` 比较末尾换行，再检查编码函数是否在模板已经放好起止标记的情况下又添加了一次。最后找出第一个不同的编号，单独解码它附近的一小段，比对位置差从哪个角色开始累积。

## 补充实验与检查

对同一组 messages 执行 `apply_chat_template(messages, tokenize=False, add_generation_prompt=False)` 与 `True`，并打印末尾可见差别。不要重复拼接 assistant header 或重复插 EOS；推理前缀必须与训练中的角色边界一致。


## 源码与延伸阅读

项目链接固定到同一次提交。文中的演算和练习为教学示例，运行条件见各代码块。

- [model/tokenizer_config.json](https://github.com/jingyaogong/minimind/blob/6c774d858ac7069e89c45c9968420438df8d0bb8/model/tokenizer_config.json)

- [dataset/lm_dataset.py　行 61–123](https://github.com/jingyaogong/minimind/blob/6c774d858ac7069e89c45c9968420438df8d0bb8/dataset/lm_dataset.py#L61-L123)

---

[全系列目录](/blog/minimind/course-guide) · [上一课：第 42 课](/blog/minimind/lesson-forty-two) · [下一课：第 44 课](/blog/minimind/lesson-forty-four)
