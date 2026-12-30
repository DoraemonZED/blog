---
title: "第 39 课：实战：从零训练 MiniMind 小模型"
date: "2026-12-30"
updatedAt: "2026-12-30T03:37:21Z"
author: "Admin"
summary: "MiniMind 大模型训练系列第 39 课 · 从零预训练：实战：从零训练 MiniMind 小模型。涵盖原理、源码或代码实践及知识检查。"
tags: "MiniMind,大模型训练,PyTorch,从零预训练"
---

# 第 39 课：实战：从零训练 MiniMind 小模型

**第四阶段：从零预训练 · 39/63**

## 本课目标

用独立小语料从随机权重跑通全流程并保存。

> 本课源码解析基于课程使用的 MiniMind 固定提交 6c774d858ac7；上游版本会变化，运行前先检查 git rev-parse HEAD 与脚本参数。原理示例和练习不代表已在你的电脑上完成训练。

这次亲手回答一个问题。只给一套随机初始化的网络几十句短文，它能否在见过的句型上降低下一枚词元的预测误差？我们用一份自己生成的观察记录，从空白网络开始，跑通训练、保存、重新载入和留出集评估。

## 把目标缩小到能查清每一步

本实验沿用仓库自带的分词器，随机初始化语言模型的全部可训练权重。固定分词规则能把实验变量集中在网络上。为了在普通电脑上也能尝试，我们把宽度从前几课的 512 降到 128，层数从八层降为两层。注意力仍用 8 个查询头、4 个键值头，每头宽度 16。前馈中间宽度按配置计算为 $64\lceil128\pi/64\rceil=448$。

按第 19 课的账单，单层注意力投影有 49,152 个权重，前馈有 172,032 个，两组主干和两组头内归一化共 288 个。再加入共享词表、两层计算块和末尾归一化，得到以下独立参数量。

$$
6400\times128+2(49\,152+172\,032+288)+128=1\,262\,272.
$$

![训练的对照基线　·　若对所有词元给出均匀概率。生成 64 条短句，留出 8 条，两层模型训练，重载并复评](./expanded-28.svg)

*图：先用结构和样本都很小的实验验证整条训练路径。上图以均匀分布作参照，图下的规模是实验设计，不代表大规模预训练的效果。*

**实验边界。** 下文提供按指定提交设计的复现步骤。参数量、批次数和文件路径来自代码推算。完整训练耗时、损失和续写质量应以本次实际日志为准。这样的小语料只能检查训练流程与简单句型学习，无法支撑通用问答能力。

## 先准备隔离的项目环境

建议用 Python 3.11、Git 和独立虚拟环境，先从 CPU 路径开始。为依赖和缓存留出数 GB 空间。首次取源码与安装依赖需要联网，不需要下载预训练权重。下面按空的工作目录、单进程和普通终端编写，避免在已有实验目录误覆盖同名文件。

```bash
git clone https://github.com/jingyaogong/minimind.git minimind-lab
cd minimind-lab
git checkout --detach 6c774d858ac7069e89c45c9968420438df8d0bb8
git rev-parse HEAD
python -m venv .venv
```

Windows PowerShell 中用 `.\.venv\Scripts\Activate.ps1` 激活环境，macOS 或 Linux 的 Bash 中用 `source .venv/bin/activate`。如果系统命令是 `python3`，创建环境时用它代替 `python`。激活后执行下面命令，核对解释器路径指向新环境。

```bash
python -c "import sys; print(sys.executable, sys.version)"
python -m pip install --upgrade pip
python -m pip install torch==2.6.0 transformers==4.57.6 datasets==3.6.0 numpy==1.26.4 "pyarrow>=15,<26" jinja2==3.1.2
python -c "import datasets, torch, transformers; print(torch.__version__, transformers.__version__)"
```

这里只安装本次预训练路径涉及的主要依赖。版本参考仓库的 [`requirements.txt`](https://github.com/jingyaogong/minimind/blob/6c774d858ac7069e89c45c9968420438df8d0bb8/requirements.txt)，完整工程还包含其他用途的工具。如果系统没有相应的 PyTorch 安装包，先核对 Python 版本、操作系统和处理器架构。若要切换到显卡，另按硬件环境配置匹配的 PyTorch 并验证其可用性，再改训练命令的设备参数。

## 用标准库生成语料，先核对再写盘

将下面的程序保存在仓库根目录，文件名为 `make_weather.py`。先运行 `python make_weather.py`，检查样本数量和第一条训练文本。需要正式写入时运行 `python make_weather.py --write`。文件按独占创建方式打开，若同名文件已经存在，应先检查它的内容和来源。

```python
from itertools import product
from pathlib import Path
import json
import sys

hours = ["清晨", "正午", "傍晚", "夜里"]
sites = ["河边", "桥头", "坡上", "湖畔"]
events = ["起了薄雾", "吹起微风", "落下小雨", "飘起细雪"]
train, valid = [], []
for i, j, k in product(range(4), repeat=3):
    line = f"{hours[i]}，{sites[j]}{events[k]}。"
    dest = valid if i == j and k % 2 == 0 else train
    dest.append(line)

assert (len(train), len(valid)) == (56, 8)
assert not set(train).intersection(valid)
print(len(train), len(valid), train[0])
if "--write" in sys.argv:
    for name, rows in [("train", train), ("valid", valid)]:
        path = Path("dataset") / f"weather_{name}.jsonl"
        with path.open("x", encoding="utf-8") as out:
            for text in rows:
                out.write(json.dumps({"text": text}, ensure_ascii=False) + "\n")
```

共有四种时间、四处地点和四种天气，组合出 $4^3=64$ 句。留出的条件是时间编号等于地点编号，而且天气编号为偶数，因此有 $4\times2=8$ 条。验证句的组成片段在训练中都出现过，具体组合没有出现。这个设计适合观察相同句型的重新组合，不能代替独立来源的自然文本评估。

## 先量随机网络，再启动训练

同样在根目录保存下方程序为 `check_weather.py`。先运行 `python check_weather.py`，记录随机初始化时的两列损失。这里直接复用数据集和模型，不需要手工移动标签。按每批有效预测目标数加权，避免给补位计分。

```python
import sys
import datasets  # 与仓库入口保持导入顺序一致
from dataset.lm_dataset import PretrainDataset
import torch
from torch.utils.data import DataLoader
from transformers import AutoTokenizer
from model.model_minimind import MiniMindConfig, MiniMindForCausalLM

tok = AutoTokenizer.from_pretrained("./model", local_files_only=True)
torch.manual_seed(42)
cfg = MiniMindConfig(hidden_size=128, num_hidden_layers=2)
net = MiniMindForCausalLM(cfg)
assert sum(p.numel() for p in net.parameters()) == 1_262_272
if len(sys.argv) > 1:
    state = torch.load(sys.argv[1], map_location="cpu", weights_only=True)
    net.load_state_dict(state, strict=True)
net.eval()
with torch.no_grad():
    for part in ("train", "valid"):
        ds = PretrainDataset(f"dataset/weather_{part}.jsonl", tok, 64)
        total, count = 0.0, 0
        for x, y in DataLoader(ds, batch_size=4, shuffle=False):
            n = int((y[:, 1:] != -100).sum())
            if n:
                total += float(net(x, labels=y).loss) * n
                count += n
        assert count > 0
        print(part, len(ds), count, total / count)
```

这个随机基线固定了一个种子，但不保证与训练脚本分配权重时的随机状态逐位一致。要严格比较同一网络的起点，可以在训练入口首次更新前额外保存一次初始化权重，再用同一个评估程序读取。

现在进入 `trainer` 子目录。这里的相对路径与 [`trainer/train_pretrain.py`](https://github.com/jingyaogong/minimind/blob/6c774d858ac7069e89c45c9968420438df8d0bb8/trainer/train_pretrain.py#L74-L132) 和模型初始化工具保持一致。训练命令写成一整行，避免不同终端续行符的差异。

```bash
cd trainer
python train_pretrain.py --device cpu --num_workers 0 --hidden_size 128 --num_hidden_layers 2 --use_moe 0 --max_seq_len 64 --data_path ../dataset/weather_train.jsonl --epochs 3 --batch_size 4 --accumulation_steps 2 --learning_rate 0.001 --warmup_ratio 0.1 --grad_clip 1.0 --log_interval 1 --save_interval 8 --save_weight weather_lab --from_weight none --from_resume 0 --seed 42
```

`--from_weight none` 让初始化工具跳过已有模型权重，`--from_resume 0` 关闭旧进度恢复。每轮 56 条、每批 4 条，得到 14 个微批。两批累积一次，三轮共 42 个微批，计划更新 21 次。预热比例为 0.1，按源码取整后覆盖前四个微批。若第一轮分母不是 14，先核对输入路径和行数。

## 文件写出来之后再做一次独立验证

正常完成后回到根目录，先检查普通权重和恢复文件均存在，再把这一轮的普通权重交给先前的评估程序。只加载由本次实验自行产生的文件。

```bash
cd ..
python -c "from pathlib import Path; print(Path('out/weather_lab_128.pth').is_file(), Path('checkpoints/weather_lab_128_resume.pth').is_file())"
python check_weather.py out/weather_lab_128.pth
```

比较训练前后两次报告。若有效目标数量变了，先解决分词或数据版本差异。若训练损失降低而验证损失上升，检查是否过度记忆了有限组合。若都下降，可以说这次模型在两份指定数据上的平均负对数似然有所改善。只有这几个数字，还不足以对日常对话的表现作判断。

如果中途停机且已有恢复文件，在原来的 `trainer` 目录用原命令重跑，只把 `--from_resume 0` 改成 `--from_resume 1`。观察跳过提示和后续批号。若要独立重做实验，应换一个未使用的保存前缀，保留上一轮的权重与实验记录。

## 实验后再回答

### 为什么明明用了现成的分词器，还能称为从零训练？

这里从零指语言模型的权重随机初始化，没有载入已训练的网络参数。分词规则沿用仓库版本。若研究目标是词表学习，还要单独从原始语料训练分词器并重新对齐模型词表。

### 只把批大小改为 8，计划更新多少次？

每轮有七个微批，前六批组成三组，最后一批在轮末再提交一次。三轮共十二次。最后一组仍按配置除以二，比较实验时也要记录这个变化。

### 验证损失下降后，能否直接把模型当成天气助手？

这些样本只教过短句的延续，没有真实天气观测输入，也没有指令与回复配对。要做助手还要解决任务数据、对话模板和回答监督等问题，这正是下一阶段开始讨论的内容。

## 补充实验与检查

如果使用 Windows + NVIDIA GPU 环境，先按本章 CPU 小规模方案建立可复现基线，成功后再选择 CUDA，运行 `python -c "import torch; print(torch.cuda.is_available())"` 验证。显卡型号和显存未知，先保持模型和 batch 小，再逐渐增大；训练前保留仓库提交、参数和数据哈希。


## 源码与延伸阅读

项目链接固定到同一次提交。文中的演算和练习为教学示例，运行条件见各代码块。

- [trainer/train_pretrain.py](https://github.com/jingyaogong/minimind/blob/6c774d858ac7069e89c45c9968420438df8d0bb8/trainer/train_pretrain.py)

- [trainer/trainer_utils.py　行 141–156](https://github.com/jingyaogong/minimind/blob/6c774d858ac7069e89c45c9968420438df8d0bb8/trainer/trainer_utils.py#L141-L156)

---

[全系列目录](/blog/minimind/course-guide) · [上一课：第 38 课](/blog/minimind/lesson-thirty-eight) · [下一课：第 40 课](/blog/minimind/lesson-forty)
