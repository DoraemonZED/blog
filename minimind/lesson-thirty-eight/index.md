---
title: "第 38 课：验证集、Perplexity 与训练曲线"
date: "2026-12-30"
updatedAt: "2026-12-30T03:37:21Z"
author: "Admin"
summary: "MiniMind 大模型训练系列第 38 课 · 从零预训练：验证集、Perplexity 与训练曲线。涵盖原理、源码或代码实践及知识检查。"
tags: "MiniMind,大模型训练,PyTorch,从零预训练"
---

# 第 38 课：验证集、Perplexity 与训练曲线

**第四阶段：从零预训练 · 38/63**

## 本课目标

按有效词元评估语言模型并分析过拟合。

![困惑度必须按有效目标词元加权](./p38-ppl-weighted.svg)

## 一、训练损失低，模型就一定好吗？

预训练数据中见过的句子可能被模型直接记住。我们需要为训练集和验证集分别记录指标，以判断模型是否在未训练过的文本上也表现较好。验证集不参与梯度更新，也不能在每次评估后把失败样本全部塞回同一验证集再宣称泛化。

模型预测下一个 token，用真实目标词元的负对数似然衡量：

$$L=-\frac{1}{N}\sum_{i=1}^{N}\log p_\theta(t_i\mid t_{<i})$$

N 只包含有效目标词元，例如 labels=-100（忽略位置）不计入。

## 二、Perplexity（困惑度）

$$\operatorname{PPL}=\exp(L)$$

如果一个模型面对4种词元总是均匀分配0.25，并且每个真实目标概率均为0.25，那么 NLL=ln4≈1.3863，PPL=4。若真实目标获得0.5概率，NLL≈0.6931，PPL=2。

PPL 可以类比“有效候选数量”，但不是准确的候选个数，更不是准确率。一个词表更大的 tokenizer 可能将文本划成更少个 token；不同 tokenizer 的 PPL 不宜直接对比。

## 三、为什么不能直接对各 batch loss 求平均

记两个验证批次：
- 第1批有2个有效目标，平均 loss=0.5。
- 第2批有8个有效目标，平均 loss=1.0。

简单平均 (0.5+1)/2=0.75 不正确。所有目标的总损失=2×0.5+8×1=9，共10个目标，所以 loss=0.9，PPL≈2.4596。

```python
import math
batches=[(2,0.5),(8,1.0)]
loss_sum=sum(n*l for n,l in batches)
count=sum(n for n,_ in batches)
print(loss_sum/count,math.exp(loss_sum/count))
```

本质是 CrossEntropyLoss 的平均分母必须一致。SFT、padding、截断后的 batch 有效监督目标数都可能不同。

## 四、代码：验证一次语言模型

以下函数使用常见 CausalLM 输出接口，假设 loader 产出未平移的 ids 和 labels，模型内部根据当前位置预测下一位置。具体项目若 Dataset 已平移标签，必须改为对应方案，不可双重平移。

```python
import math
import torch

def evaluate(model, loader, device="cpu"):
    old_mode=model.training
    model.eval()
    total=0.0; count=0
    try:
        with torch.no_grad():
            for ids,labels in loader:
                ids=ids.to(device)
                labels=labels.to(device)
                # 该接口内部做shift，所以有效目标看 labels[:,1:]
                n=int((labels[:,1:]!=-100).sum().item())
                if n==0:
                    continue
                loss=model(ids,labels=labels).loss
                if not torch.isfinite(loss):
                    raise ValueError("验证损失出现非有限值")
                total+=float(loss)*n
                count+=n
        if count==0:
            raise ValueError("验证集没有有效目标")
        avg=total/count
        return {"tokens":count,"loss":avg,
                "ppl":math.exp(avg) if avg<700 else float("inf")}
    finally:
        model.train(old_mode)
```

如果是自定义模型得到 logits 但没返回 loss，则用 F.cross_entropy(logits[:,:-1,:].reshape(-1,V), labels[:,1:].reshape(-1), ignore_index=-100,reduction="sum") 获得总 NLL，再除有效目标数。忽略位置与 Attention mask 不同：被忽略目标仍可能是上下文的一部分。

## 五、如何阅读曲线

| 训练/验证走势 | 可能解释 | 下一步 |
|---|---|---|
| 两者都降低 | 在两份数据上学习改善 | 持续观察、记录最佳 checkpoint |
| 训练降低，验证升高 | 过拟合或分布不匹配 | 检查验证数据、早停或调整数据/LR |
| 两者都高且不下降 | 训练不足或实现错误 | 小数据过拟合测试、核对目标对齐 |
| Loss 突然变 NaN | 数值不稳定或数据问题 | 检查有效标签、dtype、梯度 |
| 验证异常低于训练 | 可能简单或泄漏 | 按文档哈希核对重复和 split |

训练曲线若因为数据顺序、随机性产生抖动，不应只根据一个 batch 判断。固定随机种子、验证集与 tokenizer，比较相同有效 token 数下的曲线。

## 六、从数据到报告：小型实验记录

先把原始文档分成 train 和 valid，之后再进行分词切片。这样一篇长文不会因切片被随机打散到两边。将验证样本保留，训练中只定期测量，保存每次 epoch 或固定 optimizer steps 的统计。

```python
from pathlib import Path
import json
record={"step":100,"train_loss":2.9,"valid_loss":3.1,
        "valid_tokens":5120}
# 以下仅为格式示意，并非实际训练结果
record["ppl"]=__import__("math").exp(record["valid_loss"])
# 独立实验目录，避免覆盖已有记录
path=Path("weather_eval_log.jsonl")
with path.open("a",encoding="utf-8") as f:
    f.write(json.dumps(record)+"\n")
```

下一课的小语料训练将先记录随机网络的结果，再加载训练后权重重评；两次使用完全相同的验证集与目标计数。对于 SFT，还要做人工可检查的回答正确性、指令遵循等评估。

## 七、自测

1. 平均 NLL 从3下降到2，PPL 由约20.09变为7.39，不能称准确率提高了某百分比。
2. 验证循环为何要 model.eval()？使 dropout 等模块完成评估模式切换；no_grad() 只控制梯度记录，两者作用不同。
3. 为什么 PPL 不宜直接跨 tokenizer 比较？token 粒度与分母不同。
4. 验证集可以反复用于调学习率，但最终泛化评估应另外使用未参与调参的测试集。

下一课：实际从随机初始化训练一个小型 MiniMind。

---

[全系列目录](/blog/minimind/course-guide) · [上一课：第 37 课](/blog/minimind/lesson-thirty-seven) · [下一课：第 39 课](/blog/minimind/lesson-thirty-nine)
