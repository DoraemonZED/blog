---
title: "第 54 课：GRPO：组内奖励、策略更新与验证"
date: "2026-12-30"
updatedAt: "2026-12-30T03:37:21Z"
author: "Admin"
summary: "MiniMind 大模型训练系列第 54 课 · 进阶训练技术：GRPO：组内奖励、策略更新与验证。涵盖原理、源码或代码实践及知识检查。"
tags: "MiniMind,大模型训练,PyTorch,进阶训练技术"
---

# 第 54 课：GRPO：组内奖励、策略更新与验证

**第六阶段：进阶训练技术 · 54/63**

## 本课目标

亲手计算同一 prompt 多回答的相对优势、概率比和奖励漏洞。

![GRPO：同一 Prompt 组内比较，而非跨题排名](./p54-grpo.svg)

## 一、PPO 与 GRPO 的关联和差别

第53课的 PPO 通过奖励和价值模型估计优势 A，再利用旧策略概率与新策略概率之比优化生成动作。价值模型本身也要训练，成本较高。

GRPO（Group Relative Policy Optimization）使用同一个 prompt 采样多条回答，比较组内奖励，得到相对优势，通常不再单独训练价值模型。这是一种训练方法；模型部署后的 agent 可能调用工具、搜索或验证，但不是每个 inference 都自动进行 GRPO 更新。

## 二、从一道数学题计算组内优势

问题：3+4 等于多少？同一策略采样4种回答，评分器分别给出：

| 回复 | 奖励 |
|---|---:|
| 7 | 2 |
| 7，解释很长 | 1 |
| 6 | 0 |
| 7，格式满足 | 2 |

均值=1.25，总体方差=0.6875，标准差≈0.8292。令：

$$
A_i=\frac{r_i-\overline r}{\sigma_r+\epsilon}
$$

得到约 [0.9045,-0.3015,-1.5076,0.9045]。正优势回答在组内比平均好，负优势则较差。真实实现可能使用不同的标准差约定、归一化/损失变体，需查训练脚本。

同一组全为2时，分子均为0，没有比较信号。此时梯度也可能仍来自 KL 等额外项，而不是意味着整个训练永远停止。

## 三、概率比和裁剪

对于一个回答的每个有效 token，计算新旧策略在相同前缀和相同目标 token 的概率比：

$$\rho_{it}=\exp(\log\pi_\theta(a_{it}|s_{it})-\log\pi_{old}(a_{it}|s_{it}))$$

基本裁剪策略目标与 PPO 相似：

$$
J_{it}=\min(\rho_{it}A_i,\operatorname{clip}(\rho_{it},1-\epsilon,1+\epsilon)A_i).
$$

为了最小化 Loss，用 -J。实际还可能加参考模型 KL 正则，限制策略偏离参考分布。old policy 是 rollout 时的行为，reference policy 通常固定，两者不应混淆。

设 A=1，概率比1.4，epsilon=0.2，目标取 min(1.4,1.2)=1.2，继续增加概率不能从这项获得更多收益。A=-1 时取 min(-1.4,-1.2)=-1.4，错误动作概率上升仍受惩罚。

## 四、用一行数据模拟 GRPO 的梯度

```python
import torch
r=torch.tensor([2.,1.,0.,2.])
adv=(r-r.mean())/(r.std(unbiased=False)+1e-6)
old_logp=torch.log(torch.tensor([0.25,0.25,0.25,0.25]))
new_logp=torch.nn.Parameter(old_logp.clone())
ratio=(new_logp-old_logp).exp()
clipped=ratio.clamp(0.8,1.2)
objective=torch.minimum(ratio*adv,clipped*adv)
loss=-objective.mean()
loss.backward()
print("advantage",adv)
print("loss",loss.item(),"logp grad",new_logp.grad)
```

这个例子把每条候选的一个 log probability 当成独立可训练量，用来观察梯度方向。它不是完整语言模型，真实策略的 log_probs 由 logits 经 log_softmax 后根据真实采样 ID gather，且完整概率分布受归一化约束。训练更新网络参数，不是单独修改每个记录里的 logp。

如果有 B 道题，每道 G 个生成答案，形状可看成 [B,G,T_response]。沿 G 计算各题的奖励均值，不把不同题混在一起。最后对回答有效 token 做 mask，prompt 和 padding 不应作为 rollout 动作。

## 五、评分器是整个过程的核心

简单数学题可以使用可验证目标判断；格式严格的任务先检查是否满足格式，再判断答案。科研问题往往没有简单的自动唯一奖赏，因此需要可信的验证过程、人工反馈或其他可靠评估设计，不能将一个模型自我认可当作事实验证。

```python
import re
def reward(reply, expected="7"):
    text=reply.strip()
    exact = text==expected
    # 不因为含有正确数字就直接视为正确
    if exact: return 2.0
    # 形式练习：数字开头+解释，且唯一数字等于答案，得部分分
    nums=re.findall(r"\d+",text)
    if nums==[expected] and text.startswith(expected): return 1.0
    return 0.0

for answer in ["7","7，因为加法","6","7 或 8","输入7但答案6"]:
    print(repr(answer),reward(answer))
```

上面的评分器只适用于本课极小的格式约束任务，不是通用数学正确性判断。实际训练前应该写对抗样例：重复字符、格式投机、含多个互相矛盾的答案、空答等，防止模型善于讨好评分器而不是解决任务。

## 六、对应 MiniMind 源码

阅读固定提交 [trainer/train_grpo.py](https://github.com/jingyaogong/minimind/blob/6c774d858ac7069e89c45c9968420438df8d0bb8/trainer/train_grpo.py)，定位：
1. prompt 数据与 rollout 采样数；
2. 评分函数 calculate_rewards；
3. 组内优势标准化及有效回答 mask；
4. new/old/reference log probability；
5. loss_type 和 clipping/KL 分支；
6. optimizer 和参数保存。

固定提交中默认 loss_type 可能使用 CISPO 而非基本 GRPO 裁剪目标，因此实际复现时运行 `python train_grpo.py --help` 并检查实现，不要把该章公式机械套进另一分支。无需一开始就运行昂贵强化学习，只用小奖励和已知分数验证公式。

## 七、知识检查

- 为什么 GRPO 一道题要生成多份回答？没有组内变化就无法估计相对好坏，代价是额外 rollout。
- 采样答案中所有得分一样，要怎么办？检查评分区分度与任务难度，不能凭空制造优势。
- 能否让每道题的3个答案和其他题答案一起标准化？不应，题目难度基线不同。
- RL 需要先有能生成一定质量答案的策略吗？通常先从有语言能力的基础模型/SFT模型开始，这样探索才有足够的有效信号。
- 为什么正优势并不等于绝对正确？它只代表相对本组更高奖励；评分器错误时可能强化错误行为。

下一课：不用自己生成很多探索答案，而是向更强教师模型学习概率或示范。

---

[全系列目录](/blog/minimind/course-guide) · [上一课：第 53 课](/blog/minimind/lesson-fifty-three) · [下一课：第 55 课](/blog/minimind/lesson-fifty-five)
