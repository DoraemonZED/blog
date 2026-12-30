---
title: "第 19 课：MiniMind 项目结构与配置参数"
date: "2026-12-30"
updatedAt: "2026-12-30T03:37:21Z"
author: "Admin"
summary: "MiniMind 大模型训练系列第 19 课 · MiniMind 源码阅读：MiniMind 项目结构与配置参数。涵盖原理、源码或代码实践及知识检查。"
tags: "MiniMind,大模型训练,PyTorch,MiniMind 源码阅读"
---

**第三阶段：阅读 MiniMind 模型源码**

# 第 19 课：MiniMind 项目结构与配置参数

总课程进度

**19 / 63 课**

前面 18 节课，我们从最简单的神经元，一直学习到了完整的 GPT 架构。

从今天开始，我们正式进入真实的大模型项目。

你会发现，MiniMind 的模型核心代码并没有想象中那么神秘。之前学习的 Attention、FFN、RMSNorm、RoPE、残差连接，最终都对应着 Python 中的类、函数和矩阵运算。

本课目标：

- 搭建 MiniMind 源码学习环境。
- 理解整个项目的目录结构。
- 找到模型定义、训练入口和推理入口。
- 理解模型配置参数如何决定网络结构。
- 学会计算一个大模型的参数量。
- 实例化一个随机初始化的 MiniMind 模型。

## 一、MiniMind 是什么？

MiniMind 是一个开源的小型语言模型及其训练项目。

它不仅提供训练好的模型，还提供从模型架构定义、数据处理、预训练、监督微调到推理部署的一系列实现。

官方项目地址：

[GitHub：jingyaogong/minimind](https://github.com/jingyaogong/minimind)

我们学习它的目的不是单纯运行一个别人训练好的模型，而是搞清楚：

```text
定义神经网络结构
       ↓
准备训练数据
       ↓
随机初始化模型参数
       ↓
前向传播
       ↓
计算 Loss
       ↓
反向传播
       ↓
更新模型参数
       ↓
保存模型权重
       ↓
微调与推理
```

这套流程与大型商业语言模型的基础训练原理是相通的，只是在模型规模、数据质量、分布式训练、架构细节和工程复杂度方面存在巨大差异。

## 二、下载 MiniMind 源码

我这里以官方仓库的 `master` 分支为参考。MiniMind 一直在迭代，所以从本节开始，我们需要区分教学示例与真实源码，部分参数也会与前面课程的示例不同。

你使用的是 Windows + NVIDIA 显卡，我们以 PowerShell 为操作环境。

### 1. 克隆项目

```powershell
git clone https://github.com/jingyaogong/minimind.git

cd minimind

code .
```

建议记录一下当前 Git 提交版本，方便后续对照源码：

```powershell
git rev-parse HEAD
```

### 2. 创建 Python 虚拟环境

建议使用 Python 3.10 或 3.11。

```powershell
python -m venv .venv

.\.venv\Scripts\Activate.ps1
```

安装项目依赖：

```powershell
python -m pip install --upgrade pip

pip install -r requirements.txt
```

### 3. 检查 CUDA

```python
import torch

print("PyTorch:", torch.__version__)
print("CUDA 可用:", torch.cuda.is_available())
print("CUDA 版本:", torch.version.cuda)

if torch.cuda.is_available():
    print("显卡:", torch.cuda.get_device_name(0))
    print(
        "显存:",
        torch.cuda.get_device_properties(0).total_memory
        / 1024**3,
        "GB"
    )
```

如果 CUDA 可用返回 `True`，说明 PyTorch 已经能够使用 NVIDIA 显卡。

如果返回 `False`，需要检查显卡驱动和 PyTorch 安装版本，可以参考 [PyTorch 官方安装页面](https://pytorch.org/get-started/locally/)。

本节暂时不需要下载训练数据，也不需要下载已经训练好的模型权重。

## 三、MiniMind 项目目录结构

下面是我们学习过程中主要关注的目录和文件，并非仓库所有文件的完整清单。

**minimind/**

**model/**

模型架构与 Tokenizer

model_minimind.py

tokenizer.json

tokenizer_config.json

**dataset/**

数据集加载与处理

lm_dataset.py

**trainer/**

各种训练算法的入口

train_pretrain.py

train_full_sft.py

train_lora.py

trainer_utils.py

**scripts/**

辅助脚本、模型转换等

eval_llm.py

requirements.txt

README.md

不同版本还会包含强化学习、蒸馏等其他训练脚本，以及训练后生成的权重和检查点目录。

### 各目录的职责

| 文件或目录 | 作用 |
| --- | --- |
| `model/` | 定义神经网络结构 |
| `dataset/` | 将训练文本转换成模型需要的 Tensor |
| `trainer/` | 实现训练流程、Loss、参数更新等 |
| `scripts/` | 辅助工具与模型转换 |
| `eval_llm.py` | 模型推理入口 |
| `out/` | 通常用于保存训练后的模型权重 |
| `checkpoints/` | 用于保存断点续训所需的状态 |
| `requirements.txt` | Python 依赖配置 |

如果用你熟悉的 Java Spring Boot 项目来类比，`model/` 有点像核心业务模块，`trainer/` 是负责组织和执行训练流程的模块，而 `dataset/` 是数据处理模块。

当然，这只是职责上的类比，并不是说它们具有相同的软件架构。

## 四、整个项目是如何协作的？

我们以预训练为例。

**train_pretrain.py**

训练程序入口

![课程示意图](./db560fe40e78ee6f565c.svg)

**Config**

模型配置

**Model**

神经网络

**Dataset**

训练数据

![课程示意图](./be5cc351b1807f1c0ec2.svg)

**Training Loop**

前向传播 → Loss → 反向传播 → 参数更新

**模型权重 .pth**

训练程序首先读取配置，根据配置创建神经网络，然后加载数据，最后进入训练循环。

核心逻辑可以抽象成下面几行代码：

```python
config = MiniMindConfig()

model = MiniMindForCausalLM(config)

dataset = PretrainDataset(...)

optimizer = torch.optim.AdamW(model.parameters())

for input_ids, labels in dataloader:

    optimizer.zero_grad()

    output = model(input_ids, labels=labels)

    loss = output.loss

    loss.backward()

    optimizer.step()
```

这段是教学伪代码，不是官方训练脚本的完整复制。

你应该已经能够看懂大部分内容了，因为它与第一阶段的 MNIST 训练本质上是一样的。

真实训练入口还会处理混合精度、分布式训练、学习率、梯度累积和权重保存等工程细节。

GitHub

## 五、最重要的文件：model_minimind.py

打开：

[model/model_minimind.py 官方源码](https://github.com/jingyaogong/minimind/blob/master/model/model_minimind.py)

这个文件是我们第三阶段的核心学习对象。

主要结构可以整理成下面这张表：

| 类或函数 | 对应前面课程 |
| --- | --- |
| `MiniMindConfig` | 模型配置 |
| `RMSNorm` | 第 16 课：归一化 |
| `precompute_freqs_cis` | 第 11 课：RoPE |
| `apply_rotary_pos_emb` | 第 11 课：旋转 Q、K |
| `repeat_kv` | GQA 注意力机制 |
| `Attention` | 第 12～14 课：注意力 |
| `FeedForward` | 第 15 课：FFN |
| `MOEFeedForward` | 混合专家网络 |
| `MiniMindBlock` | 第 17 课：Transformer Block |
| `MiniMindModel` | Transformer 主体 |
| `MiniMindForCausalLM` | 第 18 课：完整语言模型 |

GitHub

是不是已经有很多熟悉的名字了？

前面花那么多时间学习数学原理，就是为了现在看到这些类时，不只是知道代码怎么写，还能知道为什么这样写。

### 类之间的关系

![课程示意图](./c007ac928bf7e2f4e7ca.svg)

主要类的包含关系，省略了部分归一化、缓存及 MoE 组件。

特别注意两个名字：

```python
MiniMindModel
```

和：

```python
MiniMindForCausalLM
```

它们不是同一个东西。

`MiniMindModel` 负责生成最终隐藏状态。

`MiniMindForCausalLM` 在它的基础上增加 LM Head、语言模型 Loss 和生成能力。

## 六、MiniMindConfig：模型的配置中心

如果把模型看作一栋建筑，那么 Config 就是建筑设计图中的规格参数。

例如：

```python
from model.model_minimind import MiniMindConfig

config = MiniMindConfig(
    hidden_size=512,
    num_hidden_layers=8,
    use_moe=False
)
```

这里还没有创建真正的神经网络权重，只是创建了一个配置对象。

当你执行：

```python
model = MiniMindForCausalLM(config)
```

模型才会根据这些配置创建 Embedding、Attention、FFN 等网络层，并初始化参数。

### 1. 认识主要配置参数

下面以本课程选择的 512 维 Dense 模型为例，不代表仓库所有版本的默认配置。

| 参数 | 示例值 | 含义 |
| --- | --- | --- |
| `vocab_size` | 6400 | 词表大小 |
| `hidden_size` | 512 | 隐藏向量维度 |
| `num_hidden_layers` | 8 | Block 数量 |
| `num_attention_heads` | 8 | Q Head 数量 |
| `num_key_value_heads` | 4 | K、V Head 数量 |
| `head_dim` | 64 | 每个 Head 的维度 |
| `intermediate_size` | 1664 | FFN 中间维度 |
| `hidden_act` | silu | 激活函数 |
| `rms_norm_eps` | 1e-6 | 归一化稳定项 |
| `rope_theta` | 1000000 | RoPE 基础频率参数 |
| `max_position_embeddings` | 32768 | 位置编码配置上限 |
| `dropout` | 0.0 | 随机丢弃比例 |
| `tie_word_embeddings` | True | 输入输出权重共享 |
| `use_moe` | False | 是否使用混合专家 |

官方源码会持续变化，实际值以你克隆的版本打印结果为准。

下面逐个理解这些重要参数。

## 七、hidden_size：模型的隐藏维度

```python
hidden_size = 512
```

代表每个 Token 在 Transformer 主干网络中使用一个 512 维向量表示。

假设输入 5 个 Token：

```text
Embedding 输出：[1, 5, 512]

Block 1 输出：  [1, 5, 512]

Block 2 输出：  [1, 5, 512]

Block 8 输出：  [1, 5, 512]
```

如果将 hidden_size 改成 1024：

```text
Embedding 输出：[1, 5, 1024]

Block 1 输出：  [1, 5, 1024]

Block 8 输出：  [1, 5, 1024]
```

每个 Token 的表示空间变大了。

但有一个非常重要的事情：

**hidden_size 增加一倍，模型参数量不一定只增加一倍。**

例如一个普通的线性投影矩阵：

$$
W\in\mathbb{R}^{512\times512}
$$

参数量：

$$
512\times512=262144
$$

如果变成 1024：

$$
1024\times1024=1048576
$$

参数量变成原来的 4 倍。

**单个方形投影矩阵的参数量**

![课程示意图](./8290293580fc3cfc3edd.svg)

这也是为什么增大模型宽度会显著增加训练成本。

## 八、num_hidden_layers：模型深度

```python
num_hidden_layers = 8
```

代表创建 8 个 Transformer Block。

教学等价代码：

```python
self.layers = nn.ModuleList([
    MiniMindBlock(i, config)
    for i in range(config.num_hidden_layers)
])
```

### ModuleList 是什么？

你可能会想，为什么不用普通 Python List？

```python
self.layers = [
    MiniMindBlock(i, config)
    for i in range(8)
]
```

普通 List 虽然可以保存对象，但 PyTorch 不会因此自动注册里面的子模块。

这会影响：

- `model.parameters()` 获取参数。
- `model.to("cuda")` 移动模型。
- `model.state_dict()` 保存权重。
- 优化器更新模型参数。

而 `nn.ModuleList` 会正确注册其中的神经网络模块。

前向传播时，再通过循环依次调用：

```python
for layer in self.layers:
    x = layer(x)
```

这里是简化的数据流示例，真实 MiniMind Block 还需要位置编码、缓存等参数。

所以增加 `num_hidden_layers`，实际上就是增加网络的串联深度。

## 九、num_attention_heads 和 num_key_value_heads

这是 MiniMind 与前面标准 MHA 教学示例的一个重要区别。

前面我们学习的标准 Multi-Head Attention 是：

```python
num_attention_heads = 8
```

Q、K、V 都有 8 个 Head。

但 MiniMind 可以采用 GQA（Grouped Query Attention，分组查询注意力）。

例如：

```python
num_attention_heads = 8

num_key_value_heads = 4
```

意味着：

```text
Q：8 个 Head
K：4 个 Head
V：4 个 Head
```

每两个 Q Head 共享一组 K、V Head。

![课程示意图](./7656775206ece0cdcf22.svg)

KV 方块代表一组 K Head 和 V Head。

### 为什么要这么做？

主要是为了减少 K、V 投影参数，以及推理时 KV Cache 的显存占用。

假设：

```python
hidden_size = 512
num_attention_heads = 8
num_key_value_heads = 4
head_dim = 64
```

那么 Q、K、V 的线性层分别是：

```python
q_proj = nn.Linear(512, 512, bias=False)

k_proj = nn.Linear(512, 256, bias=False)

v_proj = nn.Linear(512, 256, bias=False)
```

因为：

$$
8\times64=512
$$

$$
4\times64=256
$$

所以 K、V 的投影维度只有 Q 的一半。

| 投影层 | MHA 参数量 | GQA 参数量 |
| --- | --- | --- |
| Q | 262144 | 262144 |
| K | 262144 | 131072 |
| V | 262144 | 131072 |
| O | 262144 | 262144 |
| 合计 | 1048576 | 786432 |

Attention 投影参数减少了 25%。

GQA 的完整实现我们会在第 24 课深入分析。

## 十、intermediate_size：FFN 中间维度

前面学习 FFN 时，我们使用过：

```text
512 → 2048 → 512
```

而 SwiGLU 有三个投影矩阵：

```python
gate_proj
up_proj
down_proj
```

因此 `intermediate_size` 不一定是 hidden_size 的 4 倍。

本课选择：

```python
hidden_size = 512
intermediate_size = 1664
```

对应：

```text
                  输入 512 维
                  /        \
                 /          \
          gate_proj        up_proj
            1664             1664
              ↓                │
             SiLU              │
              └────── × ───────┘
                      ↓
                    1664
                      ↓
                  down_proj
                      ↓
                     512
```

FFN 参数量为：

$$
P_{FFN}=3\times C\times I
$$

其中 C 是 hidden_size，I 是 intermediate_size。

代入：

$$
3\times512\times1664
$$

$$
=2555904
$$

一个 Block 中，光 FFN 就有约 256 万个参数。

所以不要以为 Transformer 的大部分参数都在 Attention 中。对于很多 Dense Transformer，FFN 反而占据了大部分参数。

## 十一、其他配置参数

### 1. vocab_size

```python
vocab_size = 6400
```

决定两个重要矩阵的尺寸：

```python
embedding = nn.Embedding(6400, 512)

lm_head = nn.Linear(512, 6400, bias=False)
```

一个负责 Token ID 转向量，一个负责向量转词表分数。

### 2. tie_word_embeddings

```python
tie_word_embeddings = True
```

这就是之前提到的 Weight Tying（权重共享）。

教学等价写法：

```python
lm_head.weight = embedding.weight
```

两个模块使用同一个参数对象，而不是各自维护一个独立矩阵。

![课程示意图](./f161be13ec717e8f1ae6.svg)

如果不共享：

$$
6400\times512\times2=6553600
$$

如果共享：

$$
6400\times512=3276800
$$

直接减少约 328 万个参数。

### 3. rope_theta

```python
rope_theta = 1000000
```

用于控制 RoPE 的不同旋转频率。

频率计算的基本形式：

$$
\omega_i=\frac{1}{\theta^{2i/d}}
$$

它不是通过反向传播学习的普通权重，而是控制位置编码计算的配置参数。

### 4. max_position_embeddings

```python
max_position_embeddings = 32768
```

用于位置编码等相关配置。

但需要注意：

**配置支持 32768 个位置，不代表模型经过训练后就一定能有效理解 32768 Token 的上下文。**

实际长上下文能力还与训练序列长度、数据、RoPE 扩展方式等因素有关。

### 5. rms_norm_eps

```python
rms_norm_eps = 1e-6
```

对应 RMSNorm 公式中的 $\epsilon$：

$$
y=\gamma\frac{x}{\sqrt{mean(x^2)+\epsilon}}
$$

避免分母为零，并提高数值稳定性。

### 6. use_moe

```python
use_moe = False
```

表示使用普通 Dense FFN。

如果开启 MoE，就会引入多个专家网络和路由机制，让不同 Token 选择部分专家进行计算。

我们在第 51 课专门学习 MoE，现在先保持关闭。

## 十二、计算 MiniMind 模型参数量

现在我们已经知道所有主要配置，可以自己计算一个模型有多少参数了。

假设：

```python
vocab_size = 6400
hidden_size = 512
num_hidden_layers = 8
num_attention_heads = 8
num_key_value_heads = 4
intermediate_size = 1664
tie_word_embeddings = True
```

### 第一步：Embedding

$$
6400\times512=3276800
$$

### 第二步：单个 Block 的 Attention

$$
512^2+512\times256
$$

$$
+512\times256+512^2
$$

$$
=786432
$$

### 第三步：单个 Block 的 FFN

$$
3\times512\times1664
$$

$$
=2555904
$$

### 第四步：归一化参数

假设包含两个 Block RMSNorm，以及 Q、K 各自的 Head RMSNorm：

$$
2\times512+2\times64=1152
$$

### 第五步：单个 Block 总参数

$$
786432+2555904+1152
$$

$$
=3343488
$$

### 第六步：8 个 Block

$$
3343488\times8=26747904
$$

### 第七步：整个模型

加上共享 Embedding 和 Final RMSNorm：

$$
26747904+3276800+512
$$

$$
=\boxed{30025216}
$$

约 30M 参数。

这是基于上述明确配置的估算，不是所有 MiniMind 版本的固定参数量。

模型参数构成

**30.03M**

![课程示意图](./5cdb49ac4e18b81ea0f9.svg)

FFN

68.1%

Attention 投影

21.0%

Embedding

10.9%

Norm

0.03%

你可以看到，在这个模型中，FFN 占据了约 68% 的参数。

## 十三、动手调整模型配置

用一份可重新计算的参数表代替失效的网页组件。第19课所用 Dense 模型的基准配置为：

| 配置项 | 值 |
|---|---:|
| hidden_size | 512 |
| vocab_size | 6400 |
| Q Heads / KV Heads | 8 / 4 |
| Block 数量 | 8 |
| FFN 升维倍率 | 约 3.14（向上对齐64） |
| head_dim / intermediate_size | 64 / 1664 |
| Embedding 与 LM Head | 共享 |

| 参数部分 | 估算参数（M） | 比例 |
|---|---:|---:|
| FFN | 20.447 | 68.1% |
| Attention 投影 | 6.291 | 21.0% |
| Embedding / LM Head | 3.277 | 10.9% |
| RMSNorm（含 Q/K Norm） | 0.010 | 约 0.03% |
| 合计 | 30.025216 | 100% |

| 对照实验 | 参数数量 |
|---|---:|
| 基准 | 30,025,216 |
| Block 数减至4 | 16,651,264 |
| 取消词表权重共享 | 33,302,016 |
| KV Heads 改为8（MHA） | 32,122,368 |

基准 FP32 权重约 114.5 MiB、FP16/BF16 约 57.3 MiB。

下面这个 Python 小函数仅适用于本课假设的无偏置 Dense 架构及两组主干 Norm、Q/K head Norm、末端 Norm 布局。可修改参数、重新打印估算值；请以实际源码为准。

```python
def count(v=6400, c=512, blocks=8, hq=8, hkv=4, inner=1664, tied=True):
    assert c % hq == 0 and hq % hkv == 0
    d = c // hq
    embed = v * c * (1 if tied else 2)
    attention = 2 * c * c + 2 * c * hkv * d
    ffn = 3 * c * inner
    norms = 2 * c + 2 * d
    return embed + blocks * (attention + ffn + norms) + c

assert count() == 30_025_216
for cfg in ({}, {"blocks":4}, {"tied":False}, {"hkv":8}):
    n = count(**cfg)
    print(cfg, n, "FP32 MiB:", round(n*4/2**20, 2))
```

仅计算 Dense 模型权重，不包含训练梯度、优化器状态、中间激活和 KV Cache 的显存占用。

建议你试一下：

把 hidden_size 从 512 改成 1024，再把层数从 8 改成 16。

观察哪个参数对模型规模的影响更大。

## 十四、实践：真正创建一个 MiniMind 模型

现在不再自己手写 GPTModel，而是直接调用 MiniMind 的真实模型类。

在项目根目录新建：

```text
minimind/
    model/
    dataset/
    trainer/
    study_19.py    ← 新建这个文件
```

写入以下代码。

```python
import torch

from model.model_minimind import (
    MiniMindConfig,
    MiniMindForCausalLM
)

# 1. 选择设备
device = "cuda" if torch.cuda.is_available() else "cpu"

# 2. 定义模型配置
config = MiniMindConfig(
    hidden_size=512,
    num_hidden_layers=8,
    vocab_size=6400,
    num_attention_heads=8,
    num_key_value_heads=4,
    intermediate_size=1664,
    tie_word_embeddings=True,
    use_moe=False
)

# 3. 创建模型
model = MiniMindForCausalLM(config).to(device)

# 4. 查看模型配置
print("模型配置：")
print(config)

# 5. 查看模型结构
print("模型结构：")
print(model)

# 6. 统计模型参数
total_params = sum(
    p.numel() for p in model.parameters()
)

trainable_params = sum(
    p.numel()
    for p in model.parameters()
    if p.requires_grad
)

print("总参数量:", total_params)
print("可训练参数量:", trainable_params)
print("参数量(M):", total_params / 1e6)

# 7. 构造模拟 Token IDs
input_ids = torch.tensor(
    [[101, 205, 309, 412]],
    dtype=torch.long,
    device=device
)

# 8. 执行前向传播
model.eval()

with torch.no_grad():
    output = model(input_ids)

# 9. 获取 Logits
logits = output.logits

print("输入形状:", input_ids.shape)
print("输出形状:", logits.shape)

# 10. 获取下一个 Token
next_token = logits[:, -1, :].argmax(dim=-1)

print("预测 Token ID:", next_token.item())
```

执行：

```powershell
python study_19.py
```

预期核心输出：

```text
输入形状: torch.Size([1, 4])
输出形状: torch.Size([1, 4, 6400])
预测 Token ID: 某个整数
```

如果源码结构和本课参数量假设一致，总参数量应该在 30M 左右。

### 为什么预测出来的 Token 没有意义？

因为我们刚才只执行了：

```python
model = MiniMindForCausalLM(config)
```

并没有加载已经训练好的权重，也没有执行训练。

模型参数还处于初始化状态。

它虽然已经具备：

```text
Embedding
Attention
RoPE
FFN
RMSNorm
LM Head
```

但它还没有通过训练学习语言规律。

**架构决定模型如何计算，训练决定模型学到了什么。**

这是大模型训练中非常重要的区别。

## 十五、查看真实的模型权重

继续在刚才的代码后面添加：

```python
for name, param in model.named_parameters():
    print(
        name,
        param.shape,
        param.numel()
    )
```

你将看到类似下面的内容：

```text
model.embed_tokens.weight
torch.Size([6400, 512])

model.layers.0.self_attn.q_proj.weight
torch.Size([512, 512])

model.layers.0.self_attn.k_proj.weight
torch.Size([256, 512])

model.layers.0.self_attn.v_proj.weight
torch.Size([256, 512])

model.layers.0.self_attn.o_proj.weight
torch.Size([512, 512])

model.layers.0.mlp.gate_proj.weight
torch.Size([1664, 512])

model.layers.0.mlp.up_proj.weight
torch.Size([1664, 512])

model.layers.0.mlp.down_proj.weight
torch.Size([512, 1664])
```

这里就是大模型真正的参数。

你甚至可以直接查看第一个 Block 的 Q 投影矩阵：

```python
weight = model.model.layers[0].self_attn.q_proj.weight

print(weight.shape)

print(weight[:3, :5])
```

输出可能类似：

```text
tensor([
    [ 0.0123, -0.0251,  0.0182, ...],
    [-0.0031,  0.0212, -0.0101, ...],
    [ 0.0082,  0.0012,  0.0312, ...]
])
```

这些浮点数就是我们第一课学习的神经元权重 $w$，只不过现在它们以大型矩阵的形式存在。

大模型训练，就是通过 Loss、反向传播和优化器，不断调整这些可训练参数。

### 验证 Embedding 权重共享

```python
embedding_weight = model.model.embed_tokens.weight

lm_head_weight = model.lm_head.weight

print(embedding_weight is lm_head_weight)
```

如果权重共享成功：

```text
True
```

注意这里使用的是 `is`，验证的是两个变量是否引用同一个参数对象，而不只是两个矩阵的数值是否相等。

## 十六、Config、Parameter、Hyperparameter 的区别

这三个概念很容易混淆。

| 类型 | 示例 | 是否通过反向传播更新 |
| --- | --- | --- |
| 模型配置 | hidden_size、层数 | 否 |
| 模型参数 | WQ、WK、Embedding 权重 | 是 |
| 训练超参数 | learning_rate、batch_size | 否 |
| 固定计算配置 | rope_theta、rms_norm_eps | 否 |

模型配置和训练配置通常都属于广义上的超参数。

例如：

```python
config.hidden_size = 512
```

这是人为选择的结构配置。

```python
q_proj.weight
```

这是模型训练过程中学习的参数。

```python
learning_rate = 0.0005
```

这是人为设置的训练超参数。

训练过程中，优化器不会自动把 8 层 Transformer 变成 9 层，也不会自动把 512 维变成 1024 维。

它主要更新已经定义好的可训练权重。

## 十七、本课知识总结

| 知识点 | 核心内容 |
| --- | --- |
| MiniMindConfig | 决定模型结构 |
| MiniMindModel | Transformer 主干网络 |
| MiniMindForCausalLM | 完整因果语言模型 |
| ModuleList | 注册多个神经网络子模块 |
| hidden_size | 模型宽度 |
| num_hidden_layers | 模型深度 |
| GQA | 多个 Q Head 共享 K、V Head |
| intermediate_size | FFN 中间维度 |
| Weight Tying | Embedding 与 LM Head 共享权重 |
| model.parameters() | 获取模型参数 |
| param.numel() | 获取 Tensor 元素数量 |
| 随机初始化 | 有模型结构，但尚未学会语言 |

本课最重要的是理解这三行代码：

```python
config = MiniMindConfig(...)

model = MiniMindForCausalLM(config)

output = model(input_ids)
```

第一行定义模型规格。

第二行创建神经网络和参数。

第三行执行前向传播。

后面我们会逐步拆开第三行，看看它内部究竟执行了哪些计算。

本课已参考官方仓库，但没有在你的本地 Windows 环境执行代码，因此具体依赖兼容性、模型参数量和运行结果需要你实际验证。

## 十八、知识小测

**第 19 课自测**

先独立作答，再核对本节参考答案。

**1. 创建 MiniMindConfig 时，是否已经创建了所有模型权重？**

- 是
- 否，只创建配置对象

**2. hidden_size 从 512 增加到 1024，方形 Q 投影矩阵参数量变成几倍？**

- 2 倍
- 4 倍
- 8 倍

**3. Q 有 8 个 Head，KV 有 4 个 Head，属于什么结构？**

- 标准 MHA
- GQA
- MQA

**4. 为什么使用 nn.ModuleList 而不是普通 List 保存 Block？**

- 为了自动注册神经网络子模块
- 为了自动执行 Attention
- 为了减少 Token 数量

**5. Weight Tying 的作用是什么？**

- 让所有 Block 共享参数
- 让 Embedding 和 LM Head 共享权重
- 让 Q 和 K 完全相同

**6. 随机初始化的模型为什么不能正常回答问题？**

- 因为没有 LM Head
- 因为没有经过训练学习语言规律
- 因为不能执行前向传播

### 参考答案与解析

1. 否，只创建配置。2. 4倍。3. GQA。4. 自动注册子模块。5. 共享 Embedding 和 LM Head 权重。6. 尚未通过训练学习语言规律。

## 下一课：第 20 课——MiniMind Tokenizer 与数据编码源码

下一节正式开始追踪真实的数据流。

我们会学习：

- `tokenizer.json` 内部究竟保存了什么。
- `tokenizer_config.json` 有什么作用。
- `AutoTokenizer.from_pretrained()` 是如何加载 Tokenizer 的。
- MiniMind 如何将中文、英文转换成 Token ID。
- BOS、EOS、PAD 等特殊 Token。
- Chat Template 的初步认识。
- `encode()`、`decode()` 和 `tokenizer()` 的区别。
- `input_ids` 和 `attention_mask` 是如何生成的。

并且直接使用 MiniMind 自带的 Tokenizer，对真实文本进行编码和解码。

---

[全系列目录](/blog/minimind/course-guide) · [上一课：第 18 课](/blog/minimind/lesson-eighteen) · [下一课：第 20 课](/blog/minimind/lesson-twenty)
