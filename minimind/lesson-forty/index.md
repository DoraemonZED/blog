---
title: "第 40 课：训练故障定位：Loss、NaN、OOM 与性能"
date: "2026-12-30"
updatedAt: "2026-12-30T03:37:21Z"
author: "Admin"
summary: "MiniMind 大模型训练系列第 40 课 · 从零预训练：训练故障定位：Loss、NaN、OOM 与性能。涵盖原理、源码或代码实践及知识检查。"
tags: "MiniMind,大模型训练,PyTorch,从零预训练"
---

# 第 40 课：训练故障定位：Loss、NaN、OOM 与性能

**第四阶段：从零预训练 · 40/63**

## 本课目标

用小样本过拟合、有限值检查与峰值显存隔离故障。

![训练故障按数据流逐层隔离](./p40-debug.svg)

## 一、第一原则：从最小可重复问题开始

你刚完成第39课训练流程。工程上，模型训练失败时不要先改十个超参数。像调试 Spring Boot 服务一样，把问题定位在输入数据、模型前向、Loss、梯度、优化器或硬件资源之一。先用固定4～16个样本、单进程、短序列、CPU 或单GPU复现。

```text
数据 → Tokenizer → Dataset/labels → Forward/logits
                                  ↓
                           Loss → Backward → Step
                                  ↓
                           Checkpoint → Evaluate
```

故障分析的核心是找到第一个不符合预期的环节，而不是只看末尾错误。

## 二、Loss 一直不下降

先确认：
1. labels 与 input_ids 对齐方式。MiniMind 实现可能在模型内部 shift；Dataset若已经移动，则不能再次 shift。
2. 模型是否拥有 requires_grad=True 的参数。LoRA 场景应核对具体哪些参数可训练。
3. Loss 是否有限、有效 token 数是否非零，模型梯度是否有非零值。
4. 参数有没有真正改变，optimizer.step() 是否实际执行。
5. LR 太小、每步刚清零就没更新、冻结错了层、训练数据乱码等。

下面是单个教学分类网络的最小过拟合实验。它不是语言模型性能测试，而用于验证训练机制。

```python
import torch
from torch import nn
torch.manual_seed(42)
x=torch.tensor([[0.,0.],[0.,1.],[1.,0.],[1.,1.]])
y=torch.tensor([0,1,1,0])  # XOR
net=nn.Sequential(nn.Linear(2,16),nn.Tanh(),nn.Linear(16,2))
opt=torch.optim.AdamW(net.parameters(),lr=0.03)
for step in range(200):
    opt.zero_grad()
    z=net(x)
    loss=nn.functional.cross_entropy(z,y)
    loss.backward()
    opt.step()
    if step % 50 == 0:
        print(step,float(loss))
print(net(x).argmax(-1).tolist())
```

固定四条数据都无法学习，应先查训练代码；对于大语言模型，则构造小而干净的短文本，观察是否能把该批 loss 明显下降。此时过拟合是为了验证管线，并非最终目标。

## 三、Loss/梯度出现 NaN

原因可能包括过大的 lr、FP16 上溢、数据标签越界、所有监督位置被忽略，以及掩码导致全为负无穷后 softmax。先在异常批保存其样本 ID 与模型配置（避免保存在日志里的敏感原始文本），不要继续训练破坏 checkpoint。

```python
import torch
def check_finite(model, loss):
    if not torch.isfinite(loss):
        raise RuntimeError("Loss 非有限")
    for name,p in model.named_parameters():
        if p.grad is not None and not torch.isfinite(p.grad).all():
            raise RuntimeError(f"nonfinite grad: {name}")
```

在 FP16 下先进行 scaler.unscale_ 后再检查实际梯度，注意 GradScaler 自身可跳过含 inf 的更新。可短暂关闭 AMP 使用 FP32 回放异常批，判断是数据逻辑还是精度问题。必要时对小实验使用 `torch.autograd.detect_anomaly()` 帮助追踪反向路径，不建议长期打开（开销较大）。

稳妥处理 softmax：对不允许访问的位置加负无穷，确保至少一个合法 key，或使用能够正确处理全 mask 行的接口；不要把 NaN 全替换成0掩盖问题。

## 四、CUDA Out Of Memory

模型权重占用只是显存一部分。先确认没有其他程序持有显存，用 nvidia-smi 看模型运行时显卡状态，使用：

```python
import torch
if torch.cuda.is_available():
    print(torch.cuda.get_device_name(0))
    print("allocated",torch.cuda.memory_allocated()/2**20,"MiB")
    print("reserved",torch.cuda.memory_reserved()/2**20,"MiB")
    print("peak",torch.cuda.max_memory_allocated()/2**20,"MiB")
```

建议优先次序：
- 降低 microbatch size，使用适当累积维持有效 batch。
- 降低序列长度，观察注意力与激活成本。
- 合适时启用 AMP 或 activation checkpointing。
- 减少模型宽度、层数；微调可考虑低秩适配。
- 若 Python 代码保存了每一步的 output 或 loss Tensor，检查它是否保留计算图。记录 loss.item() 或 detached 值，而不是把计算图存入列表。

清空 CUDA cache 只可能释放未使用的缓存，不会释放仍由 Tensor 引用的内存，不能当作根治。

## 五、为什么 GPU 利用率低？

观察每一步的数据加载与 GPU 运算耗时：

```python
import time, torch
def measure(fn):
    if torch.cuda.is_available():
        torch.cuda.synchronize()
    t=time.perf_counter()
    fn()
    if torch.cuda.is_available():
        torch.cuda.synchronize()
    return time.perf_counter()-t
# 在真实训练循环中分别包装一次数据读取、前向、反向与优化器
```

GPU 操作通常异步，没 synchronize 时简单计时可能低估实际耗时。先预热数轮再记录稳定值，分别统计有效 tokens/s 与显存。Windows DataLoader 先从 num_workers=0 验证，再谨慎增加 worker；不要盲目提高数量。

## 六、记录实验而不是只保留最后一次运行

建议每次记录：
- Git commit、配置、语料文件哈希/数量、tokenizer 版本。
- seed、精度、batch、序列长度、optimizer 与 LR。
- 出现异常的 step、样本 ID、当前 loss、grad norm、峰值显存。
- 修改的单一变量、复现命令、验证结果。

若训练中断，先检查第36课的续训文件完整性与保存步数。不能仅因为文件存在就认定它可恢复。

## 七、故障自测

A. loss≈ln(vocab_size) 且从未下降。答：先检查目标对齐、参数更新和有效梯度，做小样本过拟合。
B. 五百步时仅一个 batch NaN。答：记录并重放该批、检查 labels/mask/精度，使用旧 checkpoint 比对。
C. 每步显存持续增加。答：检查是否保存计算图、hook 输出未 detach、梯度保留及缓存增长。
D. 验证异常好。答：检查训练与验证的文档重复、过于简单的任务、错误计入 padding 等。

下一阶段：让只有续写能力的预训练模型学习对话和指令。

---

[全系列目录](/blog/minimind/course-guide) · [上一课：第 39 课](/blog/minimind/lesson-thirty-nine) · [下一课：第 41 课](/blog/minimind/lesson-forty-one)
