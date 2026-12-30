---
title: "第 61 课：Ollama 与本地模型推理"
date: "2026-12-30"
updatedAt: "2026-12-30T03:37:21Z"
author: "Admin"
summary: "MiniMind 大模型训练系列第 61 课 · 推理与部署：Ollama 与本地模型推理。涵盖原理、源码或代码实践及知识检查。"
tags: "MiniMind,大模型训练,PyTorch,推理与部署"
---

# 第 61 课：Ollama 与本地模型推理

**第七阶段：推理与部署 · 61/63**

## 本课目标

理解模型格式转换、Modelfile、模板和本地 API。

> 本课源码解析基于课程使用的 MiniMind 固定提交 6c774d858ac7；上游版本会变化，运行前先检查 git rev-parse HEAD 与脚本参数。原理示例和练习不代表已在你的电脑上完成训练。

本地已经有训练完的 MiniMind 权重，还有一个能在 Ollama 中运行的聊天模型。把两个文件放到同一个文件夹里，能否用相同的命令加载？先把文件、加载器和请求协议拆开，再做一次可以复核的本地推理。

## 一个回答背后的三层约定

权重文件记录了很多张矩阵，却未必描述如何连接它们。推理引擎要知道层数、注意力头数、RoPE 参数、归一化位置以及如何解释每个权重名。分词器还要把输入映射到训练时的编号。最后，对话模板要把用户消息和助手开头拼成训练时见过的形式。

![同一组模拟请求的两种时间口径。用户消息，套对话模板，编码后推理，解码新词元](./expanded-44.svg)

*图：把一次回答分成四段。排查异常时，先确定是输入前缀不同、模型计算不同，还是返回字段读错。*

设训练词表把「蓝」放在第 31 行，另一个分词器却把它编成 47。即使两张词表恰好都有 6400 行，读取的向量仍不同。更隐蔽的是，词表相同而助手起始标记缺失，模型可能继续模仿用户发言。先对照一条短句的完整输入编号，比盲目调温度更能缩小范围。

## 先检查 MiniMind 能走哪条加载路径

本书指定提交的 `scripts/convert_model.py` 中有两种有用的导出思路。`convert_torch2transformers_minimind` 保留项目自己的模型类；`convert_torch2transformers` 尝试按稠密或专家结构构造对应的 Qwen3 系列对象。先查看实际配置和权重映射。把文件后缀改成 `.gguf` 不会产生新格式。

Ollama 的导入文档描述了通过 `Modelfile` 引用兼容的 GGUF 或受支持的模型目录。一个转换成功的 Transformers 目录仍需验证目标引擎是否识别架构、分词器和量化格式。这里分成两步实验。先用本机已有、能够运行的模型验证 HTTP 调用，再在具备兼容导出文件时核对自己的模型。

 | 手里的材料 | 下一项检查 | 通过的依据 |
| --- | --- | --- |
 | MiniMind 的 .pth | 用相符配置在原项目加载 | 权重键、形状与前向结果一致 |
 | 已导出的模型目录 | 核对架构、词表、特殊编号和模板 | 相同输入得到可解释的候选排序 |
 | 已注册的本地模型 | 查看名称和版本，再发一条短请求 | 有响应、能结束，字段和模板符合预期 |

## 一次可控的本地调用

下面的客户端要求本机已运行 Ollama，并且已有一个本地聊天模型。在终端设置环境变量 `LOCAL_MODEL`，值要与本机模型清单中的完整名称相同。此例没有拉取模型的步骤。请求只包含一道无敏感信息的算术题。

```python
import json, os
from urllib.request import Request, urlopen

base = "http://127.0.0.1:11434/api/"
def ask(endpoint, payload=None):
    raw = None if payload is None else json.dumps(payload).encode()
    req = Request(base + endpoint, data=raw,
                  headers={"Content-Type": "application/json"})
    with urlopen(req, timeout=90) as r:
        return json.load(r)

name = os.environ["LOCAL_MODEL"]
items = ask("tags")["models"]
if name not in {m.get("name") or m.get("model") for m in items}:
    raise ValueError("请先核对本机模型清单")
reply = ask("chat", {
    "model": name, "stream": False,
    "messages": [{"role": "user", "content": "只写出 7 加 5 的结果"}],
    "options": {"temperature": 0, "num_predict": 32}
})
print(reply["message"]["content"], reply.get("done_reason"))
```

`/api/chat` 接收消息数组，答案在 `message.content`。若使用 `/api/generate` 传入一个提示字符串，常规生成文本位于 `response`。这里关闭流式返回，让客户端一次解析完整 JSON。启用流式输出时需要逐条收集消息片段，再读最后的统计字段。

## 拆开冷启动与逐词速度

模型刚载入时总耗时可能主要花在读权重。记录冷请求，再在模型仍驻留时重复同样的提示。用生成数量除以生成耗时，得到解码速度。Ollama 的耗时字段以纳秒计。以下输入完全手造，只用来练习统计。

```python
def rate(count, duration_ns):
    if duration_ns <= 0:
        return None
    return count * 1_000_000_000 / duration_ns

sample = dict(eval_count=24, eval_duration=800_000_000,
              total_duration=2_400_000_000)
decode = rate(sample["eval_count"], sample["eval_duration"])
overall = rate(sample["eval_count"], sample["total_duration"])
assert decode == 30 and overall == 10
assert rate(1, 0) is None
print(decode, overall)
```

同一组数字得到每秒 30 和 10 个词元。前者关注解码，后者把装载、提示处理等时间也放进分母。若问题很长而答案极短，用户可能更在意等多久才看到第一个字。测首个有效输出的等待时间要用流式客户端计时，不能从一份非流式最终响应精确还原。

## 练习与解答

### 模型可以回答，却反复打印角色标签，先查什么？

对照训练时的对话模板，检查消息是否已被手动序列化后又套了一遍模板。再核对助手起始符、结束编号和解码时是否保留特殊词元。

### 用现成模型跑通接口，能证明 MiniMind 权重可导入吗？

这只验证了本机服务、请求格式与客户端解析。还需确认目标模型架构可加载，再对照固定输入的分词、首步候选和停止条件。

### 首次总耗时 6 秒，再次为 2 秒，能否说逐词速度提升了三倍？

还缺两次的实际输出数和生成耗时。若它们相同，变化可能只在模型载入或提示缓存。分项报告冷启动、预填充和解码才能判断。

## 补充实验与检查

先通过固定输入在 PyTorch 原模型中记录输出，再转换为推理引擎支持的兼容格式；确认架构、词表映射与 chat template 被保留。Ollama 能运行多个模型格式不是把任意 .pth 文件直接当可用模型。


## 源码与延伸阅读

项目链接固定到同一次提交。文中的演算和练习为教学示例，运行条件见各代码块。

- [scripts/convert_model.py](https://github.com/jingyaogong/minimind/blob/6c774d858ac7069e89c45c9968420438df8d0bb8/scripts/convert_model.py)

- [Ollama 模型导入与支持范围](https://docs.ollama.com/import)

- [列出已有模型](https://docs.ollama.com/api/tags)

- [对话请求](https://docs.ollama.com/api/chat)

- [生成请求与计时字段](https://docs.ollama.com/api/generate)

---

[全系列目录](/blog/minimind/course-guide) · [上一课：第 60 课](/blog/minimind/lesson-sixty) · [下一课：第 62 课](/blog/minimind/lesson-sixty-two)
