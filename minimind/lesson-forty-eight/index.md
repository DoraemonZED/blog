---
title: "第 48 课：LoRA：低秩适配与少量参数训练"
date: "2026-12-30"
updatedAt: "2026-12-30T03:37:21Z"
author: "Admin"
summary: "MiniMind 大模型训练系列第 48 课 · 进阶训练技术：LoRA：低秩适配与少量参数训练。涵盖原理、源码或代码实践及知识检查。"
tags: "MiniMind,大模型训练,PyTorch,进阶训练技术"
---

# 第 48 课：LoRA：低秩适配与少量参数训练

**第六阶段：进阶训练技术 · 48/63**

## 本课目标

理解矩阵增量 BA、缩放与哪些参数被冻结。

> 本课源码解析基于课程使用的 MiniMind 固定提交 6c774d858ac7；上游版本会变化，运行前先检查 git rev-parse HEAD 与脚本参数。原理示例和练习不代表已在你的电脑上完成训练。

图书馆和博物馆都想用同一个问答模型。前者要求只返回整点数字，后者要返回“上午九时”这样的文字。如果为每种表达习惯都保留一份三千万参数的完整副本，切换、传输和版本管理都会变重。能否让两个馆共用基础模型，各自只保留一小份改动？

## 从一张权重矩阵算起

假设一层把两个输入特征映射到三个输出特征。按列向量记法，原来的计算是 $y=Wx$，其中 $W$ 有三行两列。全量微调后，权重会变成 $W+\Delta W$。现在把原来的 $W$ 固定，看看怎样用更少的自由度描述变化量。

取一行向量 $A=(1,-1)$，再取一列向量 $B=(2,0,-1)^\mathsf{T}$。第一步把两个特征压成一个差值，第二步把这个差值按不同倍数分发给三个输出。把两步合并，得到

$$
BA=\begin{bmatrix}2\\0\\-1\end{bmatrix}
\begin{bmatrix}1&-1\end{bmatrix}
=\begin{bmatrix}2&-2\\0&0\\-1&1\end{bmatrix}.
$$

当输入为 $(3,1)^\mathsf{T}$，中间差值是 2，输出修正量是 $(4,0,-2)^\mathsf{T}$。当输入变成 $(4,4)^\mathsf{T}$，修正量全部变为零。这里每个输出都只能沿着同一个方向变化，矩阵的所有列也互为倍数。我们说这份非零更新的秩为 1。

![原投影与可训练的低秩更新读取同一输入。冻结原投影，A 提取少量特征，B 展开修正量，与原输出相加](./expanded-35.svg)

*图：实际前向有两条并行路径。原投影直接作用于输入，低秩支路也读取同一份输入，最后在输出端相加。*

## 一条窄支路能省下多少参数

[LoRA 论文](https://arxiv.org/abs/2106.09685)把这个办法用于大模型适配。若输入维度为 $d$，输出维度为 $m$，让 $A$ 有 $r$ 行、$d$ 列，$B$ 有 $m$ 行、$r$ 列。更新可以沿至多 $r$ 个独立方向变化。这个约束落在增量上，原矩阵仍可以保留高秩。带缩放系数的前向为

$$
y=Wx+sB(Ax),\qquad s=\alpha/r .
$$

原投影有 $md$ 个权重，支路只增加 $r(d+m)$ 个。取 $d=m=512$，原矩阵有 262,144 个数。秩取 16 时，适配器有 $16\times1024=16\,384$ 个数，等于原投影的 6.25%。这只是该矩阵的比例。若主干只选少数投影挂接适配器，整网新增比例还要更小。

 | 秩 | 单个 512 方阵新增参数 | 相对原矩阵 |
| --- | --- | --- |
 | 4 | 4,096 | 1.5625% |
 | 16 | 16,384 | 6.25% |
 | 64 | 65,536 | 25% |
 | 256 | 262,144 | 100% |

从最后一行可以看出，把秩不断增大也会失去参数优势。另一个容易混淆的量是缩放系数。若固定 $\alpha=16$，把秩从 8 增到 16，缩放因子从 2 降到 1。对比不同秩时，记得把这项变化一同记录。

## 验证两条路径可以合并

用最小的矩阵乘法实现上面的例子。先分别计算主干和支路，再把修正矩阵写入一份新的权重。两次输出应该一致。顺便观察不小心又挂一次适配器会多出什么。

```python
def matvec(matrix, x):
    return [sum(a*b for a, b in zip(row, x)) for row in matrix]

def add(u, v):
    return [a+b for a, b in zip(u, v)]

W = [[1, 0], [0, 1], [1, 1]]
A = [[1, -1]]
B = [[2], [0], [-1]]
x = [3, 1]
scale = 1.0
delta = [scale*v for v in matvec(B, matvec(A, x))]
separate = add(matvec(W, x), delta)
merged = [[W[i][j] + scale*B[i][0]*A[0][j] for j in range(2)]
          for i in range(3)]
print("原值", matvec(W, x), "改动", delta)
print("两路合成", separate, "错误地重复挂接", add(separate, delta))
assert separate == matvec(merged, x) == [7, 1, 2]
```

原输出是 $(3,1,4)$，加一次得到 $(7,1,2)$，重复加就变成 $(11,1,0)$。数学上两种计算次序等价，真实部署如果用半精度存储合并权重，可能出现少量舍入误差。测试时可以固定几份输入，比较合并前后的分数最大绝对差，再检查首选词元是否改变。

## 在 MiniMind 里到底改了哪些层

打开 [`model/model_lora.py`](https://github.com/jingyaogong/minimind/blob/6c774d858ac7069e89c45c9968420438df8d0bb8/model/model_lora.py) 的 `apply_lora`。本版本选择输入和输出维度相等的线性层。对于 512 维、8 个查询头、4 个键值头、每头 64 维的稠密模型，Q 和输出投影都是 512 方阵。K、V 只有 256 个输出，前馈的 1664 维中间层也不满足条件。于是每层选中两处，八层一共 16 处，秩为 16 时新增 $16\times16\,384=262\,144$ 个可训练参数。

`LoRA` 初始化时把 A 设为小的随机数，B 设为零。这样刚挂上去的输出与原模型一致。令传回输出的梯度为 $g$，则对 B 的梯度是 $s\,g(Ax)^\mathsf T$，即便 B 为零，它也可以先学习。对 A 的梯度含有 $B^\mathsf T g$，通常要等 B 更新后才开始变化。如果两边都置零，这两个梯度都会被堵住。

再读 [`trainer/train_lora.py`](https://github.com/jingyaogong/minimind/blob/6c774d858ac7069e89c45c9968420438df8d0bb8/trainer/train_lora.py)，脚本从基础权重创建模型，挂接支路，再设置哪些参数允许求梯度。默认基础权重前缀为 `full_sft`。若使用上一课的图书馆模型，就要明确指定 `library_sft`，分别记录基础权重、秩、缩放和目标层。没有对应的基础权重，单独的适配器文件无法完成对话。

冻结主干后可以省去它的参数梯度和优化器状态，但前向仍要读取主干，反向还得把信息传到前面各层的支路。若显存瓶颈恰好在主干权重本身，下一课的量化方法才会直接改变这一项。

## 用同一份基础权重做一次对照

如果第 46 课的数据文件和预训练权重都还在，可以从仓库的 `trainer` 目录运行下面的实验。这里刻意让两种方法从同一个预训练模型出发，数据、轮数和批量也保持一致。适配器单独保存，便于切换回原来那份全量微调结果。这里 LoRA 默认学习率为 0.0001，是第 46 课全量微调的十倍，比较时也要记下这个差别。

**沿用两层天气实验时**训练命令用 `--from_weight weather_lab --hidden_size 128 --num_hidden_layers 2`。下方检查程序的配置改成 `MiniMindConfig(hidden_size=128, num_hidden_layers=2)`，两份文件分别改为 `out/weather_lab_128.pth` 和 `out/library_rank16_128.pth`。这时共有四处 128 阶方阵挂接支路，新增参数量为 4 × 16 × 256 = 16,384。

```bash
python train_lora.py --from_weight pretrain --hidden_size 512 --num_hidden_layers 8 --lora_rank 16 --lora_name library_rank16 --data_path ../dataset/library_sft.jsonl --epochs 2 --batch_size 4 --max_seq_len 256 --num_workers 0
```

加载时让基础模型和适配器成对出现。尤其要注意，项目的交互脚本会根据基础权重的名字选择提示格式。若基础名称包含 `pretrain`，要在自己的比较程序中为两份模型明确使用同一聊天模板。脚本默认学习率也有差别，第一轮结果只能用来挑出需要继续调试的地方。

下面的对照程序从仓库根目录读取刚保存的适配器。先在没有适配器时记住一份输出，再加入零初始化的支路，最后加载训练后的增量。三次计算使用同一个问题和同一个前缀。前两次应当一致，第三次与第一次的差异能帮助确认文件确实改变了模型输出，答得是否更好还要看验收题。

```python
import torch
from transformers import AutoTokenizer
from model.model_minimind import MiniMindConfig, MiniMindForCausalLM
from model.model_lora import apply_lora, load_lora

tok = AutoTokenizer.from_pretrained("model", local_files_only=True)
model = MiniMindForCausalLM(MiniMindConfig(hidden_size=512))
model.load_state_dict(torch.load("out/pretrain_512.pth", map_location="cpu",
                                 weights_only=True))
messages = [{"role": "user", "content": "北馆九点开门。几点开门？只写数字。"}]
ids = tok.apply_chat_template(messages, add_generation_prompt=True,
                              tokenize=True, return_tensors="pt")

@torch.no_grad()
def scores():
    return model.eval()(ids).logits[0, -1].clone()

base = scores()
apply_lora(model, rank=16)
torch.testing.assert_close(base, scores())
load_lora(model, "out/library_rank16_512.pth")
print((scores() - base).abs().max().item())
```

## 适配器设计题

### 输入 512、输出 256 的 K 投影若手动挂上秩 8 的适配器，需要多少个参数？

A 需要 $8\times512=4096$，B 需要 $256\times8=2048$，合计 6144。还要修改项目筛选层的条件，单改秩不会选中这张长方形矩阵。

### 秩是 8，未传入 lora_alpha，为什么缩放不会变成八分之一？

本版本省略这个参数时取 $\alpha=r$。因此分子和分母同时为 8，缩放为 1。加载旧文件时还应检查保存的缩放值与项目版本。

### 合并后回答风格过强，怎样区别重复挂接和一般舍入误差？

先在相同精度下留存原始输出与支路修正量。若合并后偏差接近一整份修正量，检查是否又在合并模型上加载了适配器。若只差很小的尾数，再逐步切换精度定位误差。

## 补充实验与检查

在一个 16×16 的 Linear 上取 r=2，LoRA 两个矩阵各32参数，比直接更新256少75%；PyTorch 中 W 的布局是 [out,in]，令 A=[r,in]、B=[out,r]。初始化一边为零使 BA=0，避免破坏初始模型。


## 源码与延伸阅读

项目链接固定到同一次提交。文中的演算和练习为教学示例，运行条件见各代码块。

- [model/model_lora.py](https://github.com/jingyaogong/minimind/blob/6c774d858ac7069e89c45c9968420438df8d0bb8/model/model_lora.py)

- [trainer/train_lora.py](https://github.com/jingyaogong/minimind/blob/6c774d858ac7069e89c45c9968420438df8d0bb8/trainer/train_lora.py)

---

[全系列目录](/blog/minimind/course-guide) · [上一课：第 47 课](/blog/minimind/lesson-forty-seven) · [下一课：第 49 课](/blog/minimind/lesson-forty-nine)
