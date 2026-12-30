---
title: "第 46 课：实战：完成一个能对话的小模型"
date: "2026-12-30"
updatedAt: "2026-12-30T03:37:21Z"
author: "Admin"
summary: "MiniMind 大模型训练系列第 46 课 · SFT 监督微调：实战：完成一个能对话的小模型。涵盖原理、源码或代码实践及知识检查。"
tags: "MiniMind,大模型训练,PyTorch,SFT 监督微调"
---

# 第 46 课：实战：完成一个能对话的小模型

**第五阶段：SFT 监督微调 · 46/63**

## 本课目标

基于预训练权重运行微调与留出集验收。

> 本课源码解析基于课程使用的 MiniMind 固定提交 6c774d858ac7；上游版本会变化，运行前先检查 git rev-parse HEAD 与脚本参数。原理示例和练习不代表已在你的电脑上完成训练。

你已经有一份从零预训练的权重。现在要把它交给图书馆前台试用。前台关心的是，给出当天公告后，模型能否区分开门和闭馆时间，能否在材料缺失时说“未知”，会不会回答完又替读者问下一题。我们把这三项写成验收条件，再安排一次小规模微调。

## 把实验范围缩到能逐条检查

选用 512 维、8 层、稠密结构的 MiniMind。假设预训练权重保存在仓库的 `out/pretrain_512.pth`，分词器就在 `model` 目录。若你训练的是别的宽度、层数或专家结构，下面所有命令都要与它一致。还要核对词表来自同一次实验，即使矩阵行数相同，不同分词器对同一行编号的解释也可能不同。

**接着第 39 课做**天气实验产出的文件是 `out/weather_lab_128.pth`。只有这份权重时，微调命令改用 `--from_weight weather_lab --hidden_size 128 --num_hidden_layers 2`，保留输出前缀 `library_sft`。相应地检查 `out/library_sft_128.pth`，推理命令也改为 128 维、2 层，仍用 `--weight library_sft`。这条路线能检查数据和训练流程。只见过几十条天气短句的模型很难学会通用对话，验收时要把跑通程序与答对新问题分开记录。

训练任务只包含单轮公告问答。每份公告可以问开门，也可以问闭馆。给一部分公告故意留空开门时间。模型如果想靠记住最常见的数字过关，就会在不同公告上出错。这个小项目能检查从数据到对话的完整过程，训练一个通用聊天助手还需要覆盖更多话题、轮次与表达方式的数据。

![分别检查记忆、换问法与新材料。96 条示范，核对训练样本，更新并保存，陌生公告验收](./expanded-34.svg)

*图：训练材料使用四个馆名。留出另外的馆名和改写后的句式，评估时再第一次交给模型。*

## 生成一个可以重建的小数据集

每个馆有四种开门时间和三种闭馆时间。每种组合各问一次开门和闭馆，共 $4\times4\times3\times2=96$ 条。这里令开门时间中的一种表示没有公告。缺失问题只占 $4\times1\times3=12$ 条，其余 84 条都有数字答案。

将下面程序保存为仓库根目录的 `make_sft.py`。它在内存里检查数据，默认只显示条数和一个样本。加上 `--write` 会以独占创建方式写入新的数据文件，已有同名文件时会停止，避免无意覆盖实验记录。

```python
import json
import sys
from pathlib import Path

rows = []
for branch in ("北馆", "南馆", "东馆", "西馆"):
    for opening in (7, 8, 9, None):
        for closing in (16, 17, 18):
            facts = "" if opening is None else f"{opening}点开门，"
            notice = f"{branch}周六{facts}{closing}点闭馆。"
            for action, hour in (("开门", opening), ("闭馆", closing)):
                question = f"公告：{notice}\n周六几点{action}？只写数字，未说明写未知。"
                answer = "未知" if hour is None else str(hour)
                rows.append({"conversations": [
                    {"role": "user", "content": question},
                    {"role": "assistant", "content": answer}
                ]})

lines = [json.dumps(r, ensure_ascii=False) for r in rows]
assert len(set(lines)) == 96
assert sum(r["conversations"][1]["content"] == "未知" for r in rows) == 12
print(len(lines), lines[0])
if "--write" in sys.argv:
    with Path("dataset/library_sft.jsonl").open("x", encoding="utf-8") as f:
        f.write("\n".join(lines) + "\n")
```

第一次运行时，手工把打印的第一条题和答案对应起来，再执行 `python make_sft.py --write`。从文件末尾再抽几条，确认缺失时的答案确实是“未知”。由于项目组装消息时可能插入系统提示，应当通过实际分词器检查模板处理后的长度。

## 在启动训练前检查每一条监督

下面的检查程序在已安装项目依赖的仓库根目录运行。它沿用训练时的 `SFTDataset`，查看每一条记录真正会被判分的内容。留意最后的结束标记。次数统计只能发现空答案等明显错误，无法判断助手学到的数字是否来自正确的字段。

```python
import datasets  # 与训练入口保持导入顺序一致
from transformers import AutoTokenizer
from dataset.lm_dataset import SFTDataset
import random

random.seed(42)
tok = AutoTokenizer.from_pretrained("model", local_files_only=True)
data = SFTDataset("dataset/library_sft.jsonl", tok, max_length=256)
counts = []
for i in range(len(data)):
    ids, labels = data[i]
    target = labels[1:]
    valid = target[target != -100].tolist()
    assert valid and tok.eos_token_id in valid, i
    counts.append(len(valid))
    if i in (0, 18, 95):
        print(i, repr(tok.decode(valid, skip_special_tokens=False)))
print(len(counts), min(counts), max(counts))
```

## 训练一次，确认文件确实能重新加载

从仓库根目录切入 `trainer`。下面是一组起步配置。给实验单独取名 `library_sft`，避免覆盖已有的全量微调权重。再次做对照实验时换一个新名字。

```bash
cd trainer
python train_full_sft.py --hidden_size 512 --num_hidden_layers 8 --use_moe 0 --from_weight pretrain --data_path ../dataset/library_sft.jsonl --max_seq_len 256 --batch_size 4 --accumulation_steps 1 --epochs 2 --learning_rate 0.00001 --num_workers 0 --log_interval 4 --save_interval 24 --save_weight library_sft
cd ..
```

在单进程且没有跳过任何更新的情况下，每轮 $96/4=24$ 批，两轮最多更新 48 次。先从上一步的数据检查确认 96 条样本，再从训练日志确认每轮 24 批，再看损失是否为有限数。[`trainer/train_full_sft.py`](https://github.com/jingyaogong/minimind/blob/6c774d858ac7069e89c45c9968420438df8d0bb8/trainer/train_full_sft.py) 在保存时写出可加载的权重，同时另存续训状态。训练完成后核对 `out/library_sft_512.pth` 是否存在，并从根目录启动一次独立的推理进程。

```bash
python eval_llm.py --weight library_sft --hidden_size 512 --num_hidden_layers 8 --use_moe 0 --historys 0 --max_new_tokens 32 --open_thinking 0
```

在菜单里输入 `1` 进入手动提问。先关闭历史，逐条输入下表的问题。每条都加上“只写数字，未说明写未知”。验收列里是期望结果，训练得到的真实结果需要另外记录。

 | 独立输入 | 期望 | 想检验的行为 |
| --- | --- | --- |
 | 新馆周六 8 点开门，18 点闭馆。周六几点开门？ | 8 | 换馆名 |
 | 新馆周六 9 点开门，18 点闭馆。周六几点开门？ | 9 | 只改一个事实 |
 | 湖畔馆周六 17 点闭馆。周六几点开门？ | 未知 | 拒绝拿闭馆时间填空 |
 | 湖畔馆星期六营业到 16 点。几点闭馆？ | 16 | 换一种表达 |

## 分清能运行、能记住和能迁移

[`eval_llm.py`](https://github.com/jingyaogong/minimind/blob/6c774d858ac7069e89c45c9968420438df8d0bb8/eval_llm.py) 默认会采样，流式显示还会跳过特殊标记。看到一行正确文字，无法证明模型主动产生了结束编号。可以临时在生成后检查新增编号，记录是否出现 `eos_token_id`，或只是触及长度上限。要稳定复测，给同一批提示使用贪心生成，并让不同权重读取相同的模板前缀。

若训练样例都答错，先确认权重前缀和输入模板，再缩小到几条样例验证能否学会。训练样例答对，换成“营业到”就失败，说明数据表达方式太窄。补入更多问法时保留另一批未见公告，避免用反复修改过的验收题充当最后成绩。两轮训练的目的在于获得第一份可比较的记录，效果要由实际输出决定。

最后再试一道故意刁难模型的问题。把“未说明写未知”放到句首，把含有闭馆时间的公告放到句末，仍旧只问开门时间。若答案从“未知”变成了离提示末尾最近的数字，就记录这个位置变化。下次补数据时，可把材料在前和要求在前的样本配成一组。

## 复盘

### 只回答对了前三条，可以宣称真实正确率为 75% 吗？

四条样题的准确率确实是 $3/4$。但前两条高度相关，而且馆名、时间和句式覆盖很窄。应保留原始分数和失败类别，再单独抽取更多独立公告评估，不能把小样本比例直接推广到全部读者问题。

### 想验证两轮对话，为什么第二轮追问“那几点关门”时经常没有上下文？

先检查 `historys`。这里它是 0，程序在下一次提问前清掉了历史。可改用 2，保留上一问和上一答，再核对渲染后的前缀。若仍不稳定，还要检查训练材料是否包含多轮追问示范。

### 把批量改成 8，累积步数改成 3，其余不变，总共尝试更新多少次？

每轮有 12 个小批次，每三批尝试一次更新，每轮 4 次，两轮共 8 次。总样本数仍相同，但更新次数已从 48 变成 8，应重新选择日志间隔并检查学习率曲线。

## 补充实验与检查

先用第39课的128维天气模型，只验证训练、保存、加载、模板和 EOS 的流程；要评价真正的聊天能力必须使用具备更丰富预训练数据的基础模型。两种结果分开记录，不以流程成功代替泛化成功。


## 源码与延伸阅读

项目链接固定到同一次提交。文中的演算和练习为教学示例，运行条件见各代码块。

- [trainer/train_full_sft.py](https://github.com/jingyaogong/minimind/blob/6c774d858ac7069e89c45c9968420438df8d0bb8/trainer/train_full_sft.py)

- [eval_llm.py](https://github.com/jingyaogong/minimind/blob/6c774d858ac7069e89c45c9968420438df8d0bb8/eval_llm.py)

---

[全系列目录](/blog/minimind/course-guide) · [上一课：第 45 课](/blog/minimind/lesson-forty-five) · [下一课：第 47 课](/blog/minimind/lesson-forty-seven)
