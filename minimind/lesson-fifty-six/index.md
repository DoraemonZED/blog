---
title: "第 56 课：分布式训练：DDP、ZeRO 与数据并行"
date: "2026-12-30"
updatedAt: "2026-12-30T03:37:21Z"
author: "Admin"
summary: "MiniMind 大模型训练系列第 56 课 · 进阶训练技术：分布式训练：DDP、ZeRO 与数据并行。涵盖原理、源码或代码实践及知识检查。"
tags: "MiniMind,大模型训练,PyTorch,进阶训练技术"
---

# 第 56 课：分布式训练：DDP、ZeRO 与数据并行

**第六阶段：进阶训练技术 · 56/63**

## 本课目标

理解多 GPU 训练的梯度同步、分片、通信与 global batch。

![DDP：完整模型副本，各自处理不同数据](./p56-ddp.svg)

## 一、单卡训练的瓶颈

第37课用小 batch、混合精度等方式在单卡上节省显存。如果要增加吞吐或训练更大模型，我们需要多GPU或多机。先区分两个目标：
- 同一个模型在多张卡上同时处理不同数据（提高吞吐）。
- 一张卡放不下模型或状态，需要把模型/状态拆开（降低单卡容量需求）。

第一个常见做法是数据并行，第二个涉及参数、优化器状态或张量/流水线分片。

## 二、DDP（DistributedDataParallel）如何训练

假设两张卡上有相同参数 w=2。GPU0 用样本 x=1,y=0，GPU1 用 x=3,y=0，损失都是 1/2(wx-y)^2。

- 第0张卡梯度 (2×1-0)×1=2。
- 第1张卡梯度 (2×3-0)×3=18。

平均梯度为10，以 lr=0.1 更新得到 w'=1。这与将两个样本合为一批、平均 loss 的结果相同。DDP 通常在反向时通过 collective 通信（如 AllReduce）同步各 rank 的梯度，因此各 GPU 下一次 optimizer.step 更新到一致的参数。

```python
import torch
w=torch.tensor(2.,requires_grad=True)
x=torch.tensor([1.,3.])
loss=((x*w)**2/2).mean()
loss.backward()
print(w.grad.item())  # 10
print(w.item()-0.1*w.grad.item()) # 1
```

如果各 rank 有效 token 数不同但各自先做 mean、再平均梯度，不一定等价于全局有效 token 均值。实现时要统一 mask 和权重分母。

## 三、完整的数据流

```text
             全局训练集
               /     \
         sampler0   sampler1
          GPU0        GPU1
       Model replica Model replica
         forward       forward
        backward       backward
               \     /
            all-reduce 梯度
             step     step
```

概念：
- rank：全局进程编号；local rank：该机器的进程/设备编号。
- world size：总 rank 数。
- DistributedSampler：给各进程分配训练数据子集，epoch开始调用 set_epoch(epoch) 让各轮 shuffle 改变。
- 每卡 batch_size = microbatch；全局 batch = microbatch×world_size×accumulation_steps（相同微批、全部 rank 的理想情况）。
- 通常只让 rank0 写公共 checkpoint 和日志，避免竞争；但分片 checkpoint 可能要求所有 rank 参与，按具体框架实现。

## 四、CPU 可跑的两进程教学示例

以下不依赖 NVIDIA，利用 PyTorch Gloo 后端在本机用两进程模拟 DDP。保存为 ddp_demo.py，前提是系统安装的 PyTorch 提供 distributed/Gloo。仅使用本地默认 rendezvous 连接。

```python
import os
import torch
import torch.distributed as dist
from torch import nn
from torch.nn.parallel import DistributedDataParallel as DDP

def main():
    dist.init_process_group("gloo")
    rank=dist.get_rank()
    net=nn.Linear(1,1,bias=False)
    with torch.no_grad():
        net.weight.fill_(2.)
    ddp=DDP(net)
    opt=torch.optim.SGD(ddp.parameters(),lr=0.1)
    x=torch.tensor([[1.+2*rank]])
    y=torch.zeros_like(x)
    opt.zero_grad()
    loss=(ddp(x)-y).square().mean()/2
    loss.backward()
    print("rank",rank,"grad",net.weight.grad.item(),flush=True)
    opt.step()
    print("rank",rank,"weight",net.weight.item(),flush=True)
    dist.destroy_process_group()

if __name__=="__main__":
    main()
```

在同一虚拟环境运行：
```bash
torchrun --standalone --nproc_per_node=2 ddp_demo.py
```

预期每个 rank 都打印 gradient≈10、weight≈1。如果 torchrun 不在 PATH，可用 `python -m torch.distributed.run --standalone --nproc_per_node=2 ddp_demo.py`。若平台不提供 distributed 支持，请先只运行本课单进程手算；不需为本课更换电脑。

真正多GPU训练常用 CUDA+NCCL（平台支持条件不同；Windows 不能假定原生 NCCL 可用，通常需核对 WSL/Linux 与驱动）。根据实际硬件选择，不依赖猜测。

## 五、为什么 DDP 不一定省显存？

每张卡有完整模型副本与普通优化器状态，即使全局 batch 增大，单卡仍要装下一个副本。大模型通常进一步采用：
| 方法 | 如何拆分 | 主要取舍 |
|---|---|---|
| DDP | 数据分片，模型完整复制 | 通信梯度，实现直接 |
| ZeRO-1 | 优化器状态分片 | 降低优化器状态 |
| ZeRO-2 | 优化器状态和梯度分片 | 更低单卡状态成本 |
| ZeRO-3 / FSDP 类方法 | 进一步分片参数 | 更多参数收集和通信 |
| Tensor parallel | 拆同一张矩阵的计算 | 层内通信 |
| Pipeline parallel | 不同GPU执行不同层 | 流水调度和气泡 |

这些是概念层级；真实 FSDP 策略不应简单等同于任意 ZeRO 配置，具体需看文档和通信策略。参考 [PyTorch DDP 文档](https://pytorch.org/docs/stable/generated/torch.nn.parallel.DistributedDataParallel.html)、[ZeRO 原始论文](https://arxiv.org/abs/1910.02054)。

## 六、读 MiniMind 训练入口

在固定提交 [trainer/train_pretrain.py](https://github.com/jingyaogong/minimind/blob/6c774d858ac7069e89c45c9968420438df8d0bb8/trainer/train_pretrain.py) 找 distributed 初始化、sampler、device、DDP 封装、sampler.set_epoch、保存条件。支持的参数以 `--help` 实际输出为准。先确认单卡正确，再用两进程最小数据作对照。

## 七、检查题

1. 每卡 microbatch=2、world_size=4、累积8次，全局有效 batch 为64条（若没有余数）。
2. DDP 是否让每卡只存四分之一的权重？不会，普通 DDP 完整复制。
3. 为什么只让 rank0 写常规 checkpoint？避免多进程竞争和覆盖。同一状态应正确保存一次。
4. 多卡一定快四倍吗？不一定，通信、数据加载、负载不平衡等都会影响效率。
5. 单卡先调到能正确学习为何更重要？多卡会增加通信复杂度，不能修正标签、Loss 和模型的逻辑错误。

下一阶段：不再更新参数，研究模型怎样高效生成内容并部署服务。

---

[全系列目录](/blog/minimind/course-guide) · [上一课：第 55 课](/blog/minimind/lesson-fifty-five) · [下一课：第 57 课](/blog/minimind/lesson-fifty-seven)
