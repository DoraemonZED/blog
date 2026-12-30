---
title: "第 59 课：Temperature、Top-K、Top-P 与生成控制"
date: "2026-12-30"
updatedAt: "2026-12-30T03:37:21Z"
author: "Admin"
summary: "MiniMind 大模型训练系列第 59 课 · 推理与部署：Temperature、Top-K、Top-P 与生成控制。涵盖原理、源码或代码实践及知识检查。"
tags: "MiniMind,大模型训练,PyTorch,推理与部署"
---

# 第 59 课：Temperature、Top-K、Top-P 与生成控制

**第七阶段：推理与部署 · 59/63**

## 本课目标

用可重复概率实验理解采样的实际作用。

> 本课源码解析基于课程使用的 MiniMind 固定提交 6c774d858ac7；上游版本会变化，运行前先检查 git rev-parse HEAD 与脚本参数。原理示例和练习不代表已在你的电脑上完成训练。

同一段提示，模型有时只会重复最熟悉的词，有时又会突然跑题。先冻结模型，拿四个候选做一组可手算的实验。你会看到温度改变概率的比例，Top-K 和 Top-P 决定哪些候选还能参与抽样。

## 温度控制分数差有多重要

设最后一行分数是 $z_i$，把它们除以正温度 $T$，再做 softmax。单看两个候选的比值，会比直接看分母更直观。

$$
p_i(T)=\frac{\exp(z_i/T)}{\sum_j\exp(z_j/T)},\qquad
\frac{p_i(T)}{p_j(T)}=\exp\left(\frac{z_i-z_j}{T}\right).
$$

选一个便于算数的词表。候选 A、B、C、D 在温度 1 下的概率分别为 0.5、0.3、0.15、0.05。取这些概率的自然对数为 logits。温度降到 0.5 后，相当于把四个概率各自平方再归一化。分母为 $0.25+0.09+0.0225+0.0025=0.365$。

 | 温度 | A | B | C | D |
| --- | --- | --- | --- | --- |
 | 0.5 | 68.49% | 24.66% | 6.16% | 0.68% |
 | 1 | 50% | 30% | 15% | 5% |
 | 2 | 约 37.90% | 约 29.36% | 约 20.76% | 约 11.98% |

正温度不会改变分数的先后次序。降低温度放大了优势，升高温度则把概率拉近。若需要每次都选最高分，直接选择贪心解码。MiniMind 这版 `generate` 在开启采样时要求温度有限且大于零，传入零会报错。

## 保留几个候选，还是保留多少概率

Top-K 保留分数排在前面的 K 项。取 $K=2$，A 与 B 的原始质量是 0.8。重新归一化后，两者分别为 0.625 和 0.375。Top-P 则从高到低累加，直到覆盖规定的概率质量。取 $P=0.85$，温度为 1 且不做 Top-K 时，前两项合计 0.8，还要留下 C 才够。

![按概率从大到小排列　·　Top-P = 0.85。A 0.50，加 B 得 0.80，加 C 得 0.95，舍弃 D 再归一](./expanded-43.svg)

*图：当阈值为 0.85，C 使累计值首次超过阈值。把跨过阈值的项一起保留，才能覆盖目标概率质量。*

若换成概率为 [0.92, 0.04, 0.03, 0.01] 的下一步，同样的 Top-P 只保留第一项，而 Top-K 仍留下两项。候选个数随上下文改变，就是核采样的要点。

## 按 MiniMind 的顺序复算

在 `MiniMindForCausalLM.generate` 中，先缩放分数，再根据已出现的编号应用重复惩罚，随后执行 Top-K，最后才用过滤后的概率执行 Top-P。被排除的分数写为负无穷，指数就变成零。最后的 `torch.multinomial` 从重新归一化的分布抽一个编号。

设重复惩罚为 1，温度为 1，$K=3$，$P=0.82$。Top-K 去掉 D 后 A、B 合计为 $0.8/0.95\approx0.8421$，已经跨过阈值。若跳过 Top-K，A、B 的合计只有 0.8，C 会被留下。两个开关有先后关系。

```python
from math import exp, log, isfinite, isclose
from random import Random

def distribution(logits, temp, k, p):
    assert isfinite(temp) and temp > 0 and 0 < p <= 1
    order = sorted(range(len(logits)), key=logits.__getitem__,
                   reverse=True)
    if k > 0:
        cutoff = logits[order[min(k, len(order))-1]]
        order = [i for i in order if logits[i] >= cutoff]
    m = logits[order[0]]
    w = [exp((logits[i]-m)/temp) for i in order]
    keep, total = [], 0.0
    for idx, a in zip(order, w):
        keep.append((idx, a))
        total += a
        if total > p*sum(w):
            break
    return {i: a/total for i, a in keep}

z = [log(v) for v in (.5, .3, .15, .05)]
d = distribution(z, 1, 3, .82)
assert set(d) == {0, 1} and isclose(d[0], .625)
rng = Random(7)
print(d, rng.choices(list(d), list(d.values()), k=8))
```

代码刻意采用严格大于。此版本的源码先找累计概率大于阈值的位置，再右移屏蔽标记。若前两项的累计值恰好等于阈值，第三项也可能被保留。浮点舍入也会影响边界。Top-K 用第 K 大的值作门槛，分数并列时保留数可能超过 K。

**怎样比较两组解码设置**固定权重、提示、最大生成长度和停止规则。先用贪心生成一条参照，再只变温度，每个设置试多个种子。记录任务正确率、重复片段比例和生成长度。一次读起来流畅的回答无法说明整体更可靠。

## 练习与解答

### 把上例温度降到 0.5，关闭 Top-K，Top-P 仍为 0.82，保留谁？

A 的概率约 0.6849，单独不够。加 B 约为 0.9315，因此留下 A、B。重新归一化后 A 占 $0.25/(0.25+0.09)\approx0.7353$。

### 为什么对严格最高分的候选设置 Top-K 为 1，改温度看不出区别？

正温度保序。在没有其他改变排名的处理时，唯一最高分仍为同一个编号。其余候选被移除后，唯一剩下的一项概率为 1。

### 为什么相同随机种子仍可能生成不同文本？

先比较分词编号和第一步的概率分布，再比较随机数发生器、软件版本和计算精度。候选边界附近很小的数值差异就会改变集合，第一次选错位以后，后面的条件也随之不同。

## 补充实验与检查

固定 logits 和随机种子，先分别用 temperature 0.5、1、2 打印 softmax，而不是只看随机生成的一句。Top-K 限制候选数量；Top-P 按累积概率从高到低保留；先过滤再归一化。贪心选择用 argmax，避免 temperature=0 的除零。


## 源码与延伸阅读

项目链接固定到同一次提交。文中的演算和练习为教学示例，运行条件见各代码块。

- [model/model_minimind.py　行 262–292](https://github.com/jingyaogong/minimind/blob/6c774d858ac7069e89c45c9968420438df8d0bb8/model/model_minimind.py#L262-L292)

- [核采样与开放式文本生成](https://arxiv.org/abs/1904.09751)

---

[全系列目录](/blog/minimind/course-guide) · [上一课：第 58 课](/blog/minimind/lesson-fifty-eight) · [下一课：第 60 课](/blog/minimind/lesson-sixty)
