---
title: "第 28 课：模型完整前向传播：Forward"
date: "2026-12-30"
updatedAt: "2026-12-30T03:37:21Z"
author: "Admin"
summary: "MiniMind 大模型训练系列第 28 课 · MiniMind 源码阅读：模型完整前向传播：Forward。涵盖原理、源码或代码实践及知识检查。"
tags: "MiniMind,大模型训练,PyTorch,MiniMind 源码阅读"
---

# 第 28 课：模型完整前向传播：Forward

**第三阶段：MiniMind 源码阅读 · 28/63**

## 本课目标

从 input_ids 一直追踪到整个模型输出与缓存。

> 本课源码解析基于课程使用的 MiniMind 固定提交 6c774d858ac7；上游版本会变化，运行前先检查 git rev-parse HEAD 与脚本参数。原理示例和练习不代表已在你的电脑上完成训练。

只给模型一句话，它却返回了一张每列代表一个词元的巨大表格，还附带八组缓存和一个损失字段。到底哪一行适合续写？如果只是想检查第三层算出的向量，又该从哪里下手？

## 先区分同名的两个 forward

在 [`model/model_minimind.py`](https://github.com/jingyaogong/minimind/blob/6c774d858ac7069e89c45c9968420438df8d0bb8/model/model_minimind.py#L201-L258) 中可以同时找到 `MiniMindModel.forward` 和 `MiniMindForCausalLM.forward`。调用外层对象时，代码先把整数编号交给内部主干。主干返回每个位置的特征，外层再把它们映射到词表。输入进来时是整数，主干内部是浮点向量，最后得到的是对每个候选词元的打分。

用一个具体任务贯穿整个调用。我们构造一批两行、每行五个有效位置的编号，关闭专家模式，主干宽度为 512。暂时不提供标签，请网络为五个位置都计算分数。即使使用完全随机的初始权重，这个实验也能帮助检查张量维度和数据依赖。

![沿前向路径检查三条轴　·　只有末轴的含义改变。编号 2×5，嵌入 2×5×512，八个计算块，分数 2×5×6400](./expanded-19.svg)

*图：前两个轴保存样本号和位置号。末轴从特征编号切换成候选词元编号时，才进入语言模型的输出空间。*

### 查表之后，时间从哪里开始算

主干先读出批大小和这次输入的长度，再确定旧缓存中已经有几个位置。初次调用，旧缓存为空，位置从 0 开始。每个编号只用来选择嵌入矩阵的一行，整个批次一共取出十行，每行 512 个数。经过嵌入后的随机丢弃层，形状依旧是 [2,5,512]。

旋转位置编码的正弦、余弦表在构造时预先计算，作为缓冲区随模型移动。这里按本次需要截取第 0 至第 4 行。若上一轮已缓存了五个位置，这次只输入第六个编号，就应该从表的第 5 行开始取。读代码时要时刻分开「本次送入的长度」与「从开头累计的长度」。

## 进入循环，八份缓存各归其主

找到 `self.layers`。其中存着八个结构相同、权重独立的计算块。构造时用 `ModuleList` 注册，模型才能统一收集它们的参数、移动设备和切换训练状态。前向循环每次取出一个块和它自己的历史键值。新的隐藏状态沿层号向上走，缓存则按层号保存在另一个列表里。

拿第一层举例。进入它的是查表得到的向量。走完两条残差路径后，输出仍是 [2,5,512]。若启用缓存，还会保存一对形状均为 [2,5,4,64] 的键和值。第二层接收的是第一层产生的隐藏向量，它要用自己的投影重新计算键和值。如果跨层复用第一层的缓存，维度未必报错，语义却变了。

主干最后还有一次归一化。稠密模型的专家辅助损失为零。若使用专家网络，调用者还需要关注各层额外产生的均衡项。上层接收的是**最终隐藏状态、逐层缓存和辅助损失**。变量名叫 `hidden_states` 并不保证里面有每一个中间层，当前实现返回的是末端张量。

## 最后一张矩阵为何有 6400 列

语言模型头的每一行权重代表一个候选词元。设最后一层的某个行向量为 $h$，输出权重为 $W$，候选 $j$ 的分数是 $h$ 与第 $j$ 行的点积。按行向量的写法，整个批次可以一次乘完。

$$
Z=HW^\mathsf{T},\qquad [2,5,512]\times[512,6400]\longrightarrow[2,5,6400].
$$

假设临时把词表缩成四个编号，每行只有两个坐标。让嵌入和预测共用同一张表。输入第 1 号词元时，查表只需读取第 1 行。预测时，却要拿处理后的向量和四行分别求内积。这就是一套权重能同时承担两种职责的原因。

```python
table = [[1, 0], [0, 1], [1, 1], [-1, 0]]
ids = [1, 2, 0]
hidden = [table[i][:] for i in ids]

# 用因果前缀求和代替八层网络，只检查接口及位置关系
def toy_block(rows):
    a = b = 0
    out = []
    for x, y in rows:
        a, b = a + x, b + y
        out.append([a, b])
    return out

def project(h):
    return [sum(x * w for x, w in zip(h, row)) for row in table]

features = toy_block(hidden)
scores = [project(h) for h in features]
print(features, scores)
assert scores[-1] == project(features[-1]) == [2, 2, 4, -2]
```

第三个位置的特征是 $[2,2]$。它和第 2 号权重 $[1,1]$ 相乘相加得到 4，因此最后一行最高分出现在第 2 列。把输入的最后一个编号换成 3，前两行仍然不变。建立这样的可手算对照，能分清哪部分现象来自因果结构，哪部分才需要看训练出的权重。

## 让真实模型报告中间形状

在仓库根目录运行下列实验。钩子在第三个块执行完之后读取返回元组的第一个成员。记录完成后移除钩子，避免以后每次调用都额外打印一次。这里不设置标签，因而不会计算语言模型的交叉熵。

```python
import torch
from model.model_minimind import MiniMindConfig, MiniMindForCausalLM

cfg = MiniMindConfig(hidden_size=512, num_hidden_layers=8)
net = MiniMindForCausalLM(cfg).eval()
ids = torch.tensor([[1, 10, 11, 12, 13], [1, 20, 21, 22, 23]])
def inspect_block(module, args, out):
    print("third block", tuple(out[0].shape))

hook = net.model.layers[2].register_forward_hook(inspect_block)
with torch.no_grad():
    full = net(ids, use_cache=True)
    last = net(ids, logits_to_keep=1)
hook.remove()
print(full.hidden_states.shape, full.logits.shape, full.loss)
print(len(full.past_key_values), full.past_key_values[0][0].shape)
torch.testing.assert_close(last.logits, full.logits[:, -1:, :],
                           atol=1e-5, rtol=1e-4)
```

第二次调用把 `logits_to_keep` 设为 1。程序仍要计算整个前缀的隐藏状态，最后只选末尾位置进入预测头。两条五词元样本的分数个数由 64,000 降到 12,800。这个选项节省输出投影的开销，不会替你保存前一轮的计算。

**先确认最后一列有没有补位。** 上面的输入全部有效。右侧补齐的批次中，短句的末尾可能是补位，直接取末尾就会读错位置。此时先保留完整输出，再按有效长度索引。下一课会具体解释如何选行。

参数冻结和推理模式也要分开看。这里的 `eval()` 决定随机丢弃等层按推理方式工作，`no_grad()` 让本次计算不必记录反向传播需要的中间过程。只调用前者仍然可以计算梯度。若把后者放进训练循环的前向步骤，随后就无法沿着那次运算回传误差。

## 沿着调用栈反推

### 第三层应写 layers[3] 吗？钩子为何取 out[0]？

层号从零计数，第三层对应索引 2。单层返回隐藏状态与缓存两个成员，前者位于元组第 0 项。若再取一次第 0 项，就只剩第一条样本。

### 一个位置的缓存由四个键头和四个值头组成，八层每条序列共保存多少个数？

每层一对键值，每个有 4 乘 64 个数。八层合计 2 乘 4 乘 64 乘 8，得到 4096 个数。半精度存储约需 8 KiB，尚未计入额外管理开销。

### 把 logits_to_keep 设为 1，再传入完整五列标签做训练，哪里会出问题？

损失函数还要从分数中去掉最后一行，再与右侧四个目标配对。只剩一行时去掉末行就没有预测可用，数量对不上。完整训练时保留全部位置的分数。

## 补充实验与检查

输入 `[[1, 2, 3, 4]]` 时，先把四个位置的输出都留给训练。用 `model.eval()` 和 `torch.no_grad()` 做两个 forward，第二次将第4个位置编号改掉；前3个位置的 logits 在容许的浮点误差内应相同。


## 源码与延伸阅读

项目链接固定到同一次提交。文中的演算和练习为教学示例，运行条件见各代码块。

- [model/model_minimind.py　行 201–258](https://github.com/jingyaogong/minimind/blob/6c774d858ac7069e89c45c9968420438df8d0bb8/model/model_minimind.py#L201-L258)

---


---

## 综合实战：全模型 Hook 与参数清点（完整保留原第29课练习）

## 一、本课要做什么

现在已经读过 MiniMind 的模型配置、分词器、Embedding、RMSNorm、RoPE、Attention、FFN、Block 和 LM Head。我们不再增加新数学概念，而是像调试一个 Java 项目那样，写一份可以实际查看数据形状的工具，验证自己有没有真正理解整个 forward。

实验不需要训练数据和现成权重。随机初始化的小模型可以验证形状和因果遮挡，不能用于判断语言能力。

## 二、先写一份预期形状

以词表 V=6400，隐藏维 C=512，Q头8、KV头4、head_dim=64，输入 [B,T]=[1,4] 为例：

| 节点 | Shape |
|---|---|
| input_ids | [1,4] |
| Embedding | [1,4,512] |
| Q Linear | [1,4,512] |
| K/V Linear | [1,4,256] |
| Q reshape | [1,4,8,64] |
| K/V reshape | [1,4,4,64] |
| attention scores（普通实现） | [1,8,4,4] |
| Attention 输出 | [1,4,512] |
| FFN gate/up | [1,4,I] |
| FFN down | [1,4,512] |
| repeat Block | [1,4,512] |
| LM Head | [1,4,6400] |

在 PyTorch 中 register_forward_hook 类似在模块调用结束时记录实参和返回值；普通张量运算如 reshape、sin、softmax 不是独立 Module，hook 并不能自动看到它们，仍可用断点或临时局部打印。

## 三、实践：trace_forward.py

将下面文件保存到你克隆的 MiniMind 根目录（固定提交参考 6c774d858ac7；不修改上游源码）。若环境未装依赖，先完成第19课。用 CPU 即可。

```python
import torch
from torch import nn
from model.model_minimind import MiniMindConfig, MiniMindForCausalLM

def shapes(obj):
    if isinstance(obj, torch.Tensor):
        return f"{list(obj.shape)} {str(obj.dtype).split('.')[-1]}"
    if isinstance(obj,(list,tuple)):
        return [shapes(v) for v in obj]
    if isinstance(obj,dict):
        return {k:shapes(v) for k,v in obj.items()}
    return type(obj).__name__

def hook(name):
    def observe(module, args, output):
        print(f"{name:<48} {shapes(args)} -> {shapes(output)}")
    return observe

torch.manual_seed(42)
cfg = MiniMindConfig(hidden_size=512, num_hidden_layers=2, use_moe=False)
model = MiniMindForCausalLM(cfg).eval()

handles = []
for name,module in model.named_modules():
    if isinstance(module,(nn.Linear,nn.Embedding)) or \
        "RMSNorm" in type(module).__name__:
        handles.append(module.register_forward_hook(hook(name)))

ids = torch.tensor([[1,2,3,4]],dtype=torch.long)
try:
    with torch.no_grad():
        z = model(ids).logits
    print("logits:", z.shape)
    print("last predicted:", z[0,-1].argmax().item())
finally:
    for h in handles:
        h.remove()
```

执行 `python trace_forward.py`。先与上表比对，再使用 VS Code 调试，在源码 Q/K 的 reshape、repeat_kv 和 attention scores 处单步。若底层 fused attention 不生成独立分数矩阵，可检查固定配置是否能关闭 flash attention；不要认为看不到矩阵就说明模型不存在 Attention。

## 四、验证因果遮挡

把前四个词元看成前三个已知、最后一个将来的。正确的 decoder-only mask 不允许前3个位置看到第4个位置：

```python
import torch
with torch.no_grad():
    a = model(torch.tensor([[1,2,3,4]])).logits
    b = model(torch.tensor([[1,2,3,5]])).logits
diff = (a[:,:3] - b[:,:3]).abs().max().item()
print("前3位置最大差异:",diff)
assert torch.allclose(a[:,:3],b[:,:3],atol=1e-5,rtol=1e-4)
```

浮点内核可能存在小误差，所以比较容差。模型必须 eval() 以关闭训练阶段 dropout。若断言失败，先确认模型不是训练模式、mask 的方向和输入位置完全相同，然后定位首个出现差异的 Block。

## 五、参数检查

参数总数是独立 Parameter 元素个数，不是运行过程所有 Tensor 元素之和。用以下代码统计，按子系统归类：

```python
from collections import defaultdict
groups=defaultdict(int)
for name,p in model.named_parameters():
    if "embed" in name or "lm_head" in name:
        group="token embedding / head"
    elif "norm" in name:
        group="normalization"
    elif any(k in name for k in ("q_proj","k_proj","v_proj","o_proj")):
        group="attention"
    elif any(k in name for k in ("gate_proj","up_proj","down_proj")):
        group="FFN"
    else:
        group="other"
    groups[group] += p.numel()
for g,n in groups.items(): print(g,n)
print("total:",sum(groups.values()))
assert sum(groups.values())==sum(p.numel() for p in model.parameters())
```

固定提交第19课配置的8层、共享词表、Q/K Norm等条件合计30,025,216；本实验仅2层，参数量不同。再向配置指定 vocab_size、intermediate_size、num_attention_heads、num_key_value_heads 后核对理论值。

## 六、给自己画出真实调用关系

从 MiniMindForCausalLM.forward 开始列出每个调用的输入、返回值、是否增加参数。用表记录每个 tensor 是 weight、activation、logits 还是 cache。对每个 ModuleList 循环写出层数；对每个 view 写出元素总数不变的验证。

验收条件：
- 能从 Token ID 解释完整 shape 变化；
- 能解释同样 [B,T,C] 的不同层输出数值为何不同；
- 对比 Attention 的 KV 头和 FFN 中间宽度；
- 知道参数共享为何需要去重；
- 理解 forward 输出并不等于 gradient 或采样后的文本。

下一课继续研究 Logits、词表分数和下一个 Token 的选择。

---

[全系列目录](/blog/minimind/course-guide) · [上一课：第 27 课](/blog/minimind/lesson-twenty-seven) · [下一课：第 29 课](/blog/minimind/lesson-twenty-nine)
