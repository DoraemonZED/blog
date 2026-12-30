---
title: "第 62 课：vLLM 与高性能推理"
date: "2026-12-30"
updatedAt: "2026-12-30T03:37:21Z"
author: "Admin"
summary: "MiniMind 大模型训练系列第 62 课 · 推理与部署：vLLM 与高性能推理。涵盖原理、源码或代码实践及知识检查。"
tags: "MiniMind,大模型训练,PyTorch,推理与部署"
---

# 第 62 课：vLLM 与高性能推理

**第七阶段：推理与部署 · 62/63**

## 本课目标

了解连续批处理、PagedAttention、吞吐与延迟的取舍。

> 本课源码解析基于课程使用的 MiniMind 固定提交 6c774d858ac7；上游版本会变化，运行前先检查 git rev-parse HEAD 与脚本参数。原理示例和练习不代表已在你的电脑上完成训练。

只有一位用户时，模型每秒能生成多少个词元很直观。现在三个人同时提问，分别只需要 2、5、1 个新词元。怎样才能让短回答及时返回，又让长回答继续生成？要同时考虑调度、缓存空间和请求的等待时间。

## 把调度单位缩短到解码轮次

假设设备只能同时处理两条序列，三个请求按 A、B、C 排队。先忽略提示词的预填充，假设每一轮都恰好用一个时间单位，每个活跃请求生成一个词元。静态组批先把 A 和 B 放在一起，等两者都完成之后才接收 C。

 | 时间段 | 静态批次 | 按轮接纳请求 |
| --- | --- | --- |
 | 第 1、2 轮 | A、B 同时运行 | A、B 同时运行 |
 | 第 3 轮 | B 继续，另一位置闲置 | B 继续，C 进入并完成 |
 | 第 4、5 轮 | B 继续，至第 5 轮结束 | B 继续，至第 5 轮结束 |
 | 第 6 轮 | C 完成 | 队列已清空 |

两种调度都产出 8 个词元。静态方式有 12 个槽位机会，利用率 $8/12$。按轮接纳有 10 个机会，利用率 $8/10$。C 的完成时刻从第 6 轮提前到第 3 轮。这里算的是理想调度，真实 GPU 的一轮耗时会受活跃序列数、上下文长度与预填充任务影响。

![连续组批　·　两个槽位、五轮解码。A、B 占用两槽，A 提前结束，C 补入空槽，B 继续解码](./expanded-45.svg)

*图：连续组批让已完成请求及时腾出容量。是否马上接入 C，还取决于新提示需要的计算预算和可用缓存块。*

## 为什么要把 KV 拆成块

第 58 课计算过 KV 的净大小。服务端还要决定这些数据在物理显存中放在哪里。若每个请求都预留最长序列所需的连续空间，短请求会浪费很多位置。PagedAttention 让逻辑上相邻的词元块可以落在不连续的物理块里，借助映射表定位。

为便于手算，设每块容纳 4 个位置。长度为 9 的请求需要 $\lceil 9/4\rceil=3$ 块，映射表为 [7, 2, 11]。从零开始数，第 5 个索引属于逻辑块 $5\div4$ 的整数部分 1，块内偏移为 $5\bmod4=1$，所以去物理块 2 的偏移 1 读取。长度再增加到 12 都可以沿用这三块，写入第 13 个位置时才需要下一块。

减小块长能降低最后一块没用满的空间，但会增加映射和调度工作。实际块大小受实现与硬件限制。这个例子讨论分配策略，与 GQA 通过减少键值头来缩小每个词元所需字节数属于两种可以叠加的优化。

## 写一个微型调度器

用 Python 标准库记录每个请求完成的轮次。先按顺序加入两个任务，只有某个任务归零时才回收它的位置。将等待队列中的任务放到下一轮空槽。

```python
from collections import deque

def simulate(lengths, slots, refill):
    assert slots > 0 and all(n > 0 for n in lengths)
    queue = deque(enumerate(lengths))
    active, done, t = {}, {}, 0
    while queue or active:
        if refill or not active:
            while queue and len(active) < slots:
                req, length = queue.popleft()
                active[req] = length
        t += 1
        for req in list(active):
            active[req] -= 1
            if active[req] == 0:
                done[req] = t
                del active[req]
    return t, done

slow = simulate([2, 5, 1], 2, False)
fast = simulate([2, 5, 1], 2, True)
assert slow == (6, {0: 2, 1: 5, 2: 6})
assert fast == (5, {0: 2, 1: 5, 2: 3})
print(slow, fast)
```

把三条长度都改成 5。前两条会同时结束，第三条仍要等到第 6 轮才能进入。两种方式的完成轮数相同。用这一组反例就能看出，不能把一种请求分布的收益当作通用的速度倍数。

## 从 MiniMind 走到 vLLM

固定版本的 `trainer/rollout_engine.py` 提供 Torch 与 SGLang 路径。这里另用 vLLM 学习服务调度，不把 SGLang 的调用参数套给它。若要部署自己的权重，先对照 `scripts/convert_model.py` 的转换路径，核验导出的配置类、权重、分词器以及当前 vLLM 后端的模型兼容表。

下面用本机已有、确认受支持的模型目录作为输入。要求终端已有 vLLM、可用计算设备和足够内存。目录指向兼容的完整模型，`2048` 是本次实验选择的总上下文上限，需在模型支持范围内。先查看本地版本的帮助，再决定参数。

```bash
vllm serve --help
vllm serve ./local-model --host 127.0.0.1 --port 8000 \
  --served-model-name study --max-model-len 2048
```

用相同的一批输入做两次实验。先逐条发送，再以固定并发发送。分别记录请求发出时刻、第一段有效输出时刻、结束时刻与生成词元数。首词等待时间包含排队和预填充。整体吞吐用所有输出词元之和除以从首个请求发出到最后一个完成的总时长。报告中同时写出中位数和慢请求的表现。

## 练习与解答

### 块长 16，三个请求分别保存 1、16、17 个位置，共分配多少？

需要 1、1、2 块。总空间 64 个位置，实际使用 34 个，空余 30 个。这里没有计算前缀共享和管理元数据。

### 三条请求都从第 0 秒发出，各输出 80 个词元，分别在 2、3、4 秒完成。整体吞吐是多少？

共 240 个词元，墙钟时间是 4 秒，整体吞吐为每秒 60 个词元。把三段时长相加会重复计算并发执行的时间。

### 吞吐变高而用户等第一字更久，矛盾吗？

更大的批次可能让设备一次处理更多词元，同时增加新请求等待凑批和处理长提示的时间。先将首词延迟与输出阶段分开，再决定是否限制并发与长提示。

## 补充实验与检查

在部署前先确认固定模型架构与当时引擎的支持范围。用同一批20条请求对比并发1与4，分别记录 TTFT、tokens/s、总吞吐和失败数量；吞吐更高不保证单请求延迟更低。


## 源码与延伸阅读

项目链接固定到同一次提交。文中的演算和练习为教学示例，运行条件见各代码块。

- [trainer/rollout_engine.py](https://github.com/jingyaogong/minimind/blob/6c774d858ac7069e89c45c9968420438df8d0bb8/trainer/rollout_engine.py)

- [连续推理中的缓存管理](https://arxiv.org/abs/2309.06180)

- [vLLM 服务参数](https://docs.vllm.ai/en/stable/cli/serve/)

- [支持的模型架构](https://docs.vllm.ai/en/stable/models/supported_models/)

---

[全系列目录](/blog/minimind/course-guide) · [上一课：第 61 课](/blog/minimind/lesson-sixty-one) · [下一课：第 63 课](/blog/minimind/lesson-sixty-three)
