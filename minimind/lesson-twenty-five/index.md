---
title: "第 25 课：KV Cache 源码：从 Prefill 到 Decode"
date: "2026-12-30"
updatedAt: "2026-12-30T03:37:21Z"
author: "Admin"
summary: "MiniMind 大模型训练系列第 25 课 · MiniMind 源码阅读：KV Cache 源码：从 Prefill 到 Decode。涵盖原理、源码或代码实践及知识检查。"
tags: "MiniMind,大模型训练,PyTorch,MiniMind 源码阅读"
---

# 第 25 课：KV Cache 源码：从 Prefill 到 Decode

**第三阶段：MiniMind 源码阅读 · 25/63**

## 本课目标

在真实模型中定位缓存的生成、保存、读取和拼接位置；验证带缓存的增量 forward 与完整前缀 forward 的结果一致。第58课将继续讨论缓存的显存成本、速度和部署策略，本课优先读代码。

## 一、为什么模型无需每次重算历史 K、V？

前面第24课已经知道，对单个查询，Attention 计算是

$$
\operatorname{Attn}(q_t,K,V)=\operatorname{softmax}\left(\frac{q_tK^T}{\sqrt{d_h}}\right)V.
$$

Decoder-only 的因果 mask 保证位置 i 无法读取位置 i+1 及其之后的内容。推理模式下，当在相同前缀后追加词元，之前所有位置的隐藏状态和每层已经计算的键值保持一致（忽略正常浮点误差）。不需要重算旧 K、V。

但旧查询 q_i 已经完成自己的工作，新的 q_t 依然必须与整个历史的 K 比较，并聚合对应 V。这就是为什么保存 K、V 而不是保存 Q 或上一轮 Softmax 分数。

![MiniMind KV Cache：每层保留紧凑的历史 K、V，再拼接当前词元](./p25-kv-cache-source.svg)

## 二、分清当前长度与累计长度

假设 B=1、前缀长度3、8个Q头、4个KV头、每头64维。

| 对象 | 首次送3个词元 | 追加1个词元 |
|---|---|---|
| 当前输入 ID | [1,3] | [1,1] |
| 当前 Q | [1,3,8,64] | [1,1,8,64] |
| 当前 K/V（每个张量） | [1,3,4,64] | [1,1,4,64] |
| 缓存 K/V（追加后） | [1,3,4,64] | [1,4,4,64] |
| Attention 分数（按 Q 头） | [1,8,3,3] | [1,8,1,4] |

首次调用称 prefill，后续输入新词元的过程称 decode。每一层有自己的 K、V，不能把第一层缓存交给第二层使用。GQA 在调用 repeat_kv 扩展头数之前保存紧凑缓存；若先扩展再保存，虽然可能还能计算，但浪费内存。

## 三、逐段定位 MiniMind 源码

参考固定提交的 [model/model_minimind.py](https://github.com/jingyaogong/minimind/blob/6c774d858ac7069e89c45c9968420438df8d0bb8/model/model_minimind.py#L86-L134) 和 [MiniMindModel 的前向代码](https://github.com/jingyaogong/minimind/blob/6c774d858ac7069e89c45c9968420438df8d0bb8/model/model_minimind.py#L201-L258)，先核对本机 Git 提交。

1. MiniMindModel.forward 收到 input_ids、past_key_values、use_cache；计算当前长度及缓存已处理的位置数 start_pos。
2. 主干根据 start_pos 截取 RoPE 的 cos、sin。这很关键：已经缓存3个位置时，新位置是3，不是0。
3. 当前层用自己的投影矩阵生成当前段的 Q、K、V，并对 Q、K 施加归一化/位置旋转。
4. 若已有缓存，在时间轴（这里是 dim=1）拼接 old_k 与 current_k、old_v 与 current_v。
5. 把紧凑 K、V 保存为新的 past_kv；为注意力计算按需要调用 repeat_kv，再执行因果 attention。
6. Block 返回隐藏状态及本层的新缓存；主干把所有层缓存收集为列表，外层 CausalLM 返回 logits 与 past_key_values。
7. 下一轮只输入新词元，并传回上一轮返回的缓存。

教学伪代码只突出前后顺序：

```python
# 概念示意，变量和实际接口以源码为准。
q, k, v = project(current_hidden)
q, k = apply_rope(q, k, start_pos)
if old_cache is not None:
    old_k, old_v = old_cache
    k = torch.cat([old_k, k], dim=1)
    v = torch.cat([old_v, v], dim=1)
new_cache = (k, v) if use_cache else None
# GQA：只在实际 attention 计算时展开 K/V 头
out = attention(q, repeat_kv(k), repeat_kv(v), mask)
```

因果 mask 需要围绕序列中的绝对位置建立。若旧缓存长3，本次追加2个位置，则第一个新查询允许访问前4个键，第二个允许访问全部5个键。不能将整个 2×5 分数矩阵简单当成普通的 2×2 上三角。

## 四、实战：比较完整前缀与增量调用

从固定提交仓库根目录运行下面脚本，无需训练权重，CPU即可。随机初始化模型用于验证结构及缓存逻辑，不用它判断生成语言质量。

```python
import torch
from model.model_minimind import MiniMindConfig, MiniMindForCausalLM

torch.manual_seed(42)
cfg = MiniMindConfig(hidden_size=512, num_hidden_layers=2, use_moe=False)
model = MiniMindForCausalLM(cfg).eval()
prefix = torch.tensor([[1, 12, 23]])
new_ids = torch.tensor([[45]])

with torch.no_grad():
    a = model(prefix, use_cache=True)
    cached = model(new_ids, past_key_values=a.past_key_values, use_cache=True)
    full = model(torch.cat([prefix, new_ids], dim=1), use_cache=False)

print("prefill logits", tuple(a.logits.shape))
print("增量 logits", tuple(cached.logits.shape))
for i, (k, v) in enumerate(cached.past_key_values):
    print("layer", i, "K", tuple(k.shape), "V", tuple(v.shape))
    assert k.shape[1] == 4 and v.shape[1] == 4

diff = (cached.logits[:, -1] - full.logits[:, -1]).abs().max()
print("最大差异", diff.item())
torch.testing.assert_close(cached.logits[:, -1], full.logits[:, -1],
                           atol=1e-5, rtol=1e-4)
```

若所用 PyTorch 内核或当前配置不同，可能存在小浮点差异；检查 eval()、相同模型权重、因果遮挡、位置切片、cache 元组布局及 dtype。一旦差异明显，用第24课的 Attention 断点逐层比较。实际模型可能提供不同 cache API，先打印签名和输出而不是随意改动源代码。

## 五、源码实验：多 token 追加的遮挡

把 new_ids 改为 [[45,56]]，同时比较 cached.logits 与 full.logits 的最后两行，缓存长度应为5。

```python
with torch.no_grad():
    two = torch.tensor([[45, 56]])
    cached2 = model(two, past_key_values=a.past_key_values, use_cache=True)
    full2 = model(torch.cat([prefix, two], dim=1), use_cache=False)
    torch.testing.assert_close(cached2.logits, full2.logits[:, -2:, :],
                               atol=1e-5, rtol=1e-4)
```

这里 a 是初始 prefix 缓存，不能复用已包含 token 45 的 cached 缓存又输入 45，避免重复计算位置。观察分数形状 [B,8,2,5]，并检查第一条新查询看不见第二条新词元。这种实验很适合发现只有单步 decode 时未必暴露的 mask bug。

## 六、知识检查

1. 为什么缓存 K/V 不缓存 Q？旧查询已算过自己的输出；新查询只需要历史键和值。
2. 缓存长3，当前输入2，新的 K/V 长度是多少？5；Q 当前长度仍为2。
3. 缓存是否改变模型参数或学习到新知识？不会，缓存是推理临时状态。
4. 修改前缀中第二个词元，旧缓存能否整段沿用？不能。从变化位置起重新计算，且需保证模型和处理规则一致。
5. 为什么保存未 repeat_kv 的 K/V？GQA 以较少的 KV 头保存历史，计算时再按需共享对应头。
6. 如何验证实现？同一模型、相同前缀及新 token，对比缓存和完整输入对应位置的 logits，不只看随机抽样出的文字。

下一课：FFN/SwiGLU 源码，把每个位置的特征通过并联门控映射处理后交还主干。

---

[全系列目录](/blog/minimind/course-guide) · [上一课：第 24 课](/blog/minimind/lesson-twenty-four) · [下一课：第 26 课](/blog/minimind/lesson-twenty-six)
