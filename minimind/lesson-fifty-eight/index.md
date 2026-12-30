---
title: "第 58 课：KV Cache：缓存机制与推理加速"
date: "2026-12-30"
updatedAt: "2026-12-30T03:37:21Z"
author: "Admin"
summary: "MiniMind 大模型训练系列第 58 课 · 推理与部署：KV Cache：缓存机制与推理加速。涵盖原理、源码或代码实践及知识检查。"
tags: "MiniMind,大模型训练,PyTorch,推理与部署"
---

# 第 58 课：KV Cache：缓存机制与推理加速

**第七阶段：推理与部署 · 58/63**

## 本课目标

区分 prefill 与 decode 的计算和显存，验证缓存输出。

> 本课源码解析基于课程使用的 MiniMind 固定提交 6c774d858ac7；上游版本会变化，运行前先检查 git rev-parse HEAD 与脚本参数。原理示例和练习不代表已在你的电脑上完成训练。

阅读一篇长文后让模型再写一句话。写第二个词元时，第一段里每个词元的键和值都要再算一遍吗？从旧位置究竟能看见什么出发，我们可以推导哪些数能复用、能省下什么，以及为什么缓存会吃掉显存。

## 因果掩码给出的复用条件

单个注意力头在位置 $t$ 的输出为

$$
o_t=\sum_{i=1}^{t}\alpha_{ti}v_i,\quad
\alpha_{ti}=\frac{\exp(q_t^\mathsf{T}k_i/\sqrt{d_h})}
{\sum_{j=1}^t \exp(q_t^\mathsf{T}k_j/\sqrt{d_h})}.
$$

固定模型、前缀、掩码和位置编码规则，在评估模式下追加 $t+1$。旧位置 $i$ 原本只能看到 $1$ 到 $i$，追加的内容不会进入旧位置的计算。第一层的旧输出因而保持一致。把同一推理应用到下一层，沿网络逐层往后推，每层旧位置的 K、V 都可以留下。

新查询 $q_{t+1}$ 仍然要与旧键比较，分母里也会多一项。旧注意力权重无法替代新一行的权重。旧查询已经完成自己的工作，生成新行时只读新查询。因此我们按层存 K 和 V。若中途改动了提示词的第 20 个位置，从该位置开始的缓存都要重新评估。

![增量推理　·　前三个位置直接复用，新位置单独计算。旧 K、V 共 3 行，新位置投影，沿时间轴拼接，新 Q 读 4 行](./expanded-42.svg)

*图：每一层都维护自己的历史。单步的查询只有一行，键和值则覆盖包括当前位置在内的整个前缀。*

## 把形状和内存逐项算清楚

打开 `Attention.forward`。当前 K 先经过归一化和 RoPE，再与历史 K 沿维度 1 拼接。V 也在时间轴追加。代码在调用 `repeat_kv` 之前保存 `past_kv`，因此 GQA 在缓存中只需存键值头，计算时再与查询头对齐。

以教学配置为例，层数 $L=8$，查询头数为 8，键值头数 $H_{kv}=4$，头宽 $d_h=64$。批量 $B=1$、已处理长度 $T=1024$，每个数 $s=2$ 字节。单层一个张量形状为 `[1, 1024, 4, 64]`。全网缓存的理论净字节数为

$$
M=2LBTH_{kv}d_hs=2\times8\times1\times1024\times4\times64\times2=8\,388\,608.
$$

开头的 2 表示 K、V 两份，末尾的 2 表示每个数占两个字节。每追加一个位置需要 8192 字节，即 8 KiB。1024 个位置是 8 MiB。若四个请求各有 4096 个位置，净缓存为 128 MiB。这个估计没有计入模型权重、临时拼接空间、分配器预留和对齐填充。

## 少做多少计算

设提示长度是 $P$，随后生成 $N$ 个词元。每次把完整前缀重新送入模型，要投影的总位置数是 $NP+N(N-1)/2$。保留缓存后只需预填充 $P$ 个位置，再送入 $N-1$ 个新位置。最后选出的词元还没用于下一轮，所以要减 1。

 | 提示 100 个词元，输出 5 个 | 处理的位置数 | 合计 |
| --- | --- | --- |
 | 重新计算 | 100 + 101 + 102 + 103 + 104 | 510 |
 | 增量计算 | 100 + 1 + 1 + 1 + 1 | 104 |

位置数减少接近五倍，耗时却未必按同一比例下降。最后一步的新查询仍然要读 104 个位置的 K、V。长序列上，读取显存和反复拼接张量都需要时间。把投影次数直接当吞吐倍数会高估收益。

## 写一个会检查结果的缓存

用标量作头宽为 1 的查询与键。第 $i$ 个位置的输入是 $x_i$，定义 $q_i=k_i=x_i$，$v_i=2x_i+1$。两条实现必须对每个前缀给出相同输出。

```python
from math import exp, isclose

def attend(q, keys, values):
    scores = [q*k for k in keys]
    peak = max(scores)
    weights = [exp(s-peak) for s in scores]
    return sum(a*b for a, b in zip(weights, values)) / sum(weights)

xs = [1., -1., 0., 2.]
ks, vs = [], []
for t, x in enumerate(xs, 1):
    prefix = xs[:t]
    full = attend(x, prefix, [2*u+1 for u in prefix])
    ks.append(x)
    vs.append(2*x+1)
    cached = attend(x, ks, vs)
    assert isclose(full, cached, abs_tol=1e-12)
    print(t, round(cached, 5))
assert len(ks) == len(vs) == 4
```

第三步的查询为零，三个分数都等于零，注意力均分。三个值是 3、−1、1，因此输出应为 1。若误把当前值放在读取之后追加，第二步就会与完整计算不符。

**回到真实模型排错**在 `MiniMindModel.forward` 检查 `start_pos` 是否与已缓存长度相等，防止新位置重复使用零号角度。在相同权重和前缀下，先比较两条路径的最后一行 logits，容许浮点误差。随机抽出的词不同，单独看文字很难定位原因。

## 练习与解答

### 保留八个查询头，把键值头数从四改成八，哪些量会翻倍？

其余配置不变时，每层存储的 K、V 元素数翻倍，例中的 8 MiB 变为 16 MiB。查询头数和查询向量宽度保持不变，整个模型的参数量不会跟着翻倍。

### 能把上一次请求的缓存直接套到下一次相似提问上吗？

只在模型权重、词元前缀、位置、掩码及处理规则都一致时复用相同前缀的部分。两个句子意思接近仍然可能有不同编号。先找出最长相同前缀，再从第一次不同的位置继续算。

## 补充实验与检查

假设8层、4个KV头、每头64、BF16、batch=1、1024 token，KV 占 2×8×4×64×1024×2=8 MiB，不含权重、分配器和其他开销。把 Hkv 改8，缓存翻倍；不要把 Q 缓存也算进去。


## 源码与延伸阅读

项目链接固定到同一次提交。文中的演算和练习为教学示例，运行条件见各代码块。

- [model/model_minimind.py　行 86–134](https://github.com/jingyaogong/minimind/blob/6c774d858ac7069e89c45c9968420438df8d0bb8/model/model_minimind.py#L86-L134)

- [model/model_minimind.py　行 214–236](https://github.com/jingyaogong/minimind/blob/6c774d858ac7069e89c45c9968420438df8d0bb8/model/model_minimind.py#L214-L236)

- [PagedAttention 与键值缓存管理](https://arxiv.org/abs/2309.06180)

---

[全系列目录](/blog/minimind/course-guide) · [上一课：第 57 课](/blog/minimind/lesson-fifty-seven) · [下一课：第 59 课](/blog/minimind/lesson-fifty-nine)
