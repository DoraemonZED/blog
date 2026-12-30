---
title: "第 50 课：LoRA 权重保存、合并和多适配器实验"
date: "2026-12-30"
updatedAt: "2026-12-30T03:37:21Z"
author: "Admin"
summary: "MiniMind 大模型训练系列第 50 课 · 进阶训练技术：LoRA 权重保存、合并和多适配器实验。涵盖原理、源码或代码实践及知识检查。"
tags: "MiniMind,大模型训练,PyTorch,进阶训练技术"
---

# 第 50 课：LoRA 权重保存、合并和多适配器实验

**第六阶段：进阶训练技术 · 50/63**

## 本课目标

验证未合并与合并输出一致，了解适配器的保存和回滚。

![LoRA 合并：把低秩更新加到底座](./p50-lora-merge.svg)

## 一、LoRA 训练好的究竟是什么

第48课的 LoRA 并没有重新训练整张底座矩阵。对一个无偏置 Linear，底座权重 $W\in \mathbb R^{d_{out}\times d_{in}}$，可训练增量是：

$$
\Delta W=\frac{\alpha}{r}BA,\quad
A\in\mathbb R^{r\times d_{in}},\ B\in\mathbb R^{d_{out}\times r}
$$

对输入列向量 x，输出是 Wx+ΔWx。有的实现配置 dropout、scaling 或 rank-stabilized scaling，必须按保存 adapter 时的配置读取。训练完保存的 adapter 通常包含 A/B 矩阵和匹配配置信息，底座 W 并不在里面（除非另行存储）。

像 Java 应用中的 patch，补丁不是完整程序，必须与正确的底座版本配套。对于模型来说即使 shape 一样，不同权重或 tokenizer 也可能导致无效输出。

## 二、手算合并

取 W=[[1,2],[3,4]]，A=[[1,2]]，B=[[0.5],[-0.5]]，r=1，alpha=2。于是：

$$
BA=\begin{bmatrix}0.5&1\\-0.5&-1\end{bmatrix},
\quad W'=W+2BA=\begin{bmatrix}2&4\\2&2\end{bmatrix}.
$$

对 x=[1,1]，原输出 [3,7]，增量 [3,-3]，总输出 [6,4]。合并后 W'x 也为 [6,4]。这只是线性代数的分配律。适配器的训练已经结束，推理时不用为每一次 forward 单独计算两个额外投影。

## 三、PyTorch 验证

```python
import torch
import torch.nn.functional as F

W=torch.tensor([[1.,2.],[3.,4.]])
A=torch.tensor([[1.,2.]])
B=torch.tensor([[0.5],[-0.5]])
r=1
alpha=2
x=torch.tensor([[1.,1.],[2.,3.]])
s=alpha/r
unmerged = F.linear(x,W) + F.linear(F.linear(x,A),B)*s
merged_weight=W + s*(B@A)
merged = F.linear(x,merged_weight)
print("unmerged",unmerged)
print("merged",merged)
assert torch.allclose(unmerged,merged)
```

注意 nn.Linear 使用 batch 的行向量形式，内部通常执行 xW^T。正因为如此 PyTorch 的 weight 是 [out,in]，上面的 B@A 是正确形状。若 W 有 bias，合并不必新增一份 bias，除非 adapter 方案也训练了 bias。

训练中的 dropout 在 adapter 分支可能带来随机差异。进行合并一致性检查时应关闭 dropout、model.eval()；浮点精度差异允许容差。

## 四、保存什么，合并前检查什么

最小保存记录：
- 底座模型 ID 或本地权重 hash、配置 JSON、tokenizer hash。
- rank、alpha、dropout、目标模块名。
- A、B 的 tensor shape 与 dtype。
- 本次 adapter 的训练数据/训练步数/评估结果。

源项目见 [MiniMind 仓库固定提交](https://github.com/jingyaogong/minimind/tree/6c774d858ac7069e89c45c9968420438df8d0bb8)。查 trainer/train_lora.py 与 model 中的 LoRA 实现；不同提交路径及参数名称可能不同，先执行 `git grep -n -i lora`，不要凭空指定脚本参数。使用 PEFT 的另一套模型时，应通过它自身的保存与合并接口，二者文件命名、tensor布局可能不同。

教学版保存示例：

```python
from pathlib import Path
import torch
path=Path("toy_lora_adapter.pth")
# W 由底座独立提供；此文件只保存补丁
with path.open("xb") as f:
    torch.save({"A":A,"B":B,"rank":r,"alpha":alpha,
                "target":"toy_linear"},f)
# 只读取自己生成或可信来源的权重，核对加载参数
ckpt=torch.load(path,map_location="cpu",weights_only=True)
assert ckpt["rank"] == ckpt["A"].shape[0]
assert ckpt["B"].shape[1] == ckpt["rank"]
```

真实模型保存时结合项目 API，而非直接照搬此教学文件结构。合并输出写成新文件，不覆盖底座或 adapter，确保可以回滚。量化底座上直接合并可能需要反量化或重新量化，因此不保证逐元素一致；先用高精度参考测试。

## 五、多个 adapter 能否叠加？

假设同一底座用于领域A、领域B，分别训练了增量 ΔW_A 与 ΔW_B。有时可用 W+λ_AΔW_A+λ_BΔW_B 试验组合，但两个领域可能有冲突。简单平均两个低秩矩阵 A、B 再相乘一般不是平均增量：

$$
\frac{(B_1+B_2)(A_1+A_2)}4
$$

中包含 B1A2、B2A1 的交叉项。正确比较应在增量 ΔW 上操作，或者使用明确设计的 adapter 组合方法。即便能相加，也不代表组合效果必然好，仍需要独立评测。

## 六、实验验收

1. 固定一段 input_ids，分别计算未合并、合并后 logits，并记录 max absolute difference；比较逐步解码是否一致。
2. 保存 merged 与 base+adapter 两种交付，检查加载结果、文件大小、运行延迟。
3. 试两个独立 adapter，分别记录领域A/B 和通用测试，评估之后再考虑混合。
4. 故意换一个不同底座，检查加载器是否能拒绝不匹配的结构/版本；不要因为 shape 相同就认定可用。

下一课进入混合专家 MoE：这不是低秩补丁，而是把 FFN 部分设计为多个可选专家。

---

[全系列目录](/blog/minimind/course-guide) · [上一课：第 49 课](/blog/minimind/lesson-forty-nine) · [下一课：第 51 课](/blog/minimind/lesson-fifty-one)
