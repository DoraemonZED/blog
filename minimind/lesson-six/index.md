---
title: "第 06 课：梯度下降与优化器（Gradient Descent & Optimizers）"
date: "2026-12-30"
updatedAt: "2026-12-30T03:37:21Z"
author: "Admin"
summary: "MiniMind 大模型训练系列第 06 课 · 神经网络基础：梯度下降与优化器（Gradient Descent & Optimizers）。涵盖原理、源码或代码实践及知识检查。"
tags: "MiniMind,大模型训练,PyTorch,神经网络基础"
---

# **第 06 课：梯度下降与优化器（Gradient Descent & Optimizers）**

上一节我们学会了反向传播：给定一个 Loss，计算出每个参数的梯度。

但还有一个问题：

**算出梯度之后，究竟应该怎么修改参数？每次修改多少？**

这就是本节要解决的问题。

本节分为六部分：

1. 梯度下降的基本原理
2. 学习率 Learning Rate
3. Batch、Mini-Batch、Epoch、Step
4. SGD 随机梯度下降
5. Momentum 动量优化
6. Adam 优化器与 PyTorch 实战

## **一、先理解梯度下降到底在做什么**

先回忆一下前面学过的神经元：


$$
\hat y=xw+b
$$


我们希望模型预测结果尽可能接近真实值，因此定义损失函数：


$$
L=\frac12(\hat y-y)^2
$$


假设：


$$
x=2,\quad y=3,\quad b=0
$$


那么：


$$
L=\frac12(2w-3)^2
$$


现在，模型只有一个参数 $w$。

我们的目标是找到一个合适的 $w$，让 Loss 尽可能小。

### **1. 把 Loss 看成一座山**

可以把 Loss 想象成一座山的高度。

* 山顶：Loss 很大。
* 山谷：Loss 很小。
* 我们希望找到最低点。

![梯度下降到损失谷底（原创示意）](./blog-gradient-descent.svg)

[bradleyboehmke.github.io](https://bradleyboehmke.github.io/HOML/gbm.html)

假设当前参数是：


$$
w=0.5
$$


预测结果：


$$
\hat y=2\times0.5=1
$$


损失：


$$
L=\frac12(1-3)^2=2
$$


显然预测得不够准确。

我们想调整 w，让 Loss 下降。

### **2. 梯度告诉我们往哪个方向走**

先对 Loss 求 w 的导数：


$$
L=\frac12(2w-3)^2
$$


根据链式法则：


$$
\frac{dL}{dw}=2(2w-3)
$$


代入 $w=0.5$：


$$
\frac{dL}{dw}=2(1-3)=-4
$$


得到梯度：


$$
\boxed{gradient=-4}
$$


梯度是负数，说明在当前这个位置，如果 w 增大一点，Loss 就会下降。

所以我们应该增大 w。

这就是梯度的方向信息。

### **3. 梯度下降公式**

核心公式：


$$
\boxed{w\_{\text{new}}=w\_{\text{old}}-\eta\frac{dL}{dw}}
$$


其中：

| 符号 | 含义 |
| --- | --- |
| $w\_{\text{old}}$ | 当前参数 |
| $w\_{\text{new}}$ | 更新后的参数 |
| $\eta$ | 学习率 |
| $\frac{dL}{dw}$ | 当前参数的梯度 |

为什么公式中是减号？

因为梯度指向 Loss 增长最快的方向，而我们希望 Loss 下降，所以要沿着梯度的反方向移动。

这就是 Gradient Descent（梯度下降）。

## **二、学习率 Learning Rate**

现在我们知道：


$$
w\_{\text{new}}=w\_{\text{old}}-\eta gradient
$$


但这里有个关键参数：


$$
\eta
$$


它就是学习率。

**学习率决定每次参数更新的步子有多大。**

仍然使用刚才的例子：


$$
w=0.5,\quad gradient=-4
$$


### **1. 学习率太小**

假设：


$$
\eta=0.01
$$


更新：


$$
w=0.5-0.01\times(-4)=0.54
$$


只从 0.5 变成 0.54。

虽然方向正确，但是每次只移动一点点，可能需要很多轮才能收敛。

### **2. 学习率合适**

假设：


$$
\eta=0.1
$$


更新：


$$
w=0.5-0.1\times(-4)=0.9
$$


这次移动得更明显。

新的预测：


$$
\hat y=2\times0.9=1.8
$$


新的损失：


$$
L=\frac12(1.8-3)^2=0.72
$$


原来是 2，现在变成 0.72。

Loss 明显下降了。

### **3. 学习率太大**

假设：


$$
\eta=1
$$


更新：


$$
w=0.5-1\times(-4)=4.5
$$


新的预测：


$$
\hat y=9
$$


新的损失：


$$
L=\frac12(9-3)^2=18
$$


原来的 Loss 是 2，现在变成 18。

不仅没有变好，反而变得更差了。

**学习率对训练的影响**

太小

**收敛很慢**

每次更新幅度太小，训练效率低。

合适

**逐渐收敛**

能够稳定地接近较低的 Loss。

太大

**震荡甚至发散**

可能越过最低点，甚至越走越远。

大模型训练中，学习率是非常重要的超参数。

常见数量级可能是：

* $1e-3$：0.001
* $1e-4$：0.0001
* $1e-5$：0.00001

注意，这些只是常见起点，不代表所有模型都适用。

## **三、Batch、Mini-Batch、Epoch、Step 是什么？**

这几个词在训练大模型时经常出现，必须分清楚。

先假设我们有一个训练数据集：

纯文本

`1000 条训练样本`

例如训练 MNIST 手写数字识别，有 1000 张图片。

### **1. Batch：批次**

Batch 可以理解为一次拿出来参与训练的一批数据。

如果一次把 1000 条数据全部拿出来训练：

纯文本

`Batch = 1000`

如果每次拿 100 条：

纯文本

`Batch = 100`

### **2. Epoch：训练轮次**

一个 Epoch 表示模型完整看过一次训练数据集。

例如：

纯文本

`训练集：1000 条数据
Batch Size：100`

那么一个 Epoch 需要：


$$
1000\div100=10
$$


也就是 10 个 Batch。

完成这 10 个 Batch，模型就完整看过一遍训练集。

### **3. Step：训练步骤**

每处理一个 Batch，通常就进行一次：

1. 前向传播。
2. 计算 Loss。
3. 反向传播。
4. 更新参数。

这通常称为一个 Training Step，也叫一次迭代。

所以：


$$
Steps\ per\ Epoch=\frac{训练样本数量}{Batch\ Size}
$$


假设：

| 参数 | 数值 |
| --- | --- |
| 训练样本 | 1000 |
| Batch Size | 100 |
| 每个 Epoch 的 Step | 10 |
| Epoch 数量 | 5 |
| 总 Step | 50 |

**训练过程示意**

1000 条数据，Batch Size = 100

Batch 1

100 条

Batch 2

100 条

Batch 3

100 条

Batch 4

100 条

Batch 5

100 条

Batch 6

100 条

Batch 7

100 条

Batch 8

100 条

Batch 9

100 条

Batch 10

100 条

10 个 Batch = 1 个 Epoch

这里容易出现一个误区：

**一个 Epoch 不等于一次参数更新。**

如果一个 Epoch 有 10 个 Batch，那么通常会更新参数 10 次。

### **4. Batch Size 越大越好吗？**

不一定。

| Batch Size | 特点 |
| --- | --- |
| 小 Batch | 每次数据少，更新频繁，梯度噪声相对较大 |
| 大 Batch | 每次数据多，梯度更稳定，但显存占用更大 |
| 全量 Batch | 每次使用全部训练数据，计算成本可能很高 |

例如：

* Batch Size = 1：每次只用一条样本计算梯度。
* Batch Size = 32：每次用 32 条样本计算梯度。
* Batch Size = 1024：每次用 1024 条样本计算梯度。

实际训练中，通常使用 Mini-Batch。

大模型训练还会涉及梯度累积（Gradient Accumulation），后面在预训练阶段再详细讲。

## **四、SGD：随机梯度下降**

前面讲的梯度下降公式是：


$$
w\_{\text{new}}=w\_{\text{old}}-\eta
abla L
$$


但这里的 Loss 究竟是使用多少条数据算出来的？

这就引出了不同的梯度下降方式。

### **1. Batch Gradient Descent：批量梯度下降**

每次使用整个训练集计算 Loss 和梯度。

例如训练集有 1000 条数据：

纯文本

`1000 条数据
↓
全部参与前向传播
↓
计算平均 Loss
↓
反向传播
↓
更新参数一次`

特点：

* 梯度相对稳定。
* 一次更新需要处理大量数据。
* 数据集很大时，计算和显存开销可能很高。

### **2. Stochastic Gradient Descent：随机梯度下降**

SGD 严格来说是每次随机取一条训练样本计算梯度，然后更新参数。

例如：

纯文本

`第 1 条数据 → 计算梯度 → 更新参数
第 2 条数据 → 计算梯度 → 更新参数
第 3 条数据 → 计算梯度 → 更新参数
...`

它的特点：

* 更新频繁。
* 每次计算成本低。
* 单条样本的梯度可能有较大波动。

### **3. Mini-Batch Gradient Descent：小批量梯度下降**

实际深度学习中最常见的是 Mini-Batch。

例如 Batch Size = 32：

纯文本

`32 条数据
↓
计算平均 Loss
↓
计算平均梯度
↓
更新参数`

从概念上可以这样区分：

| 方法 | 每次使用的数据量 |
| --- | --- |
| Batch GD | 全部训练数据 |
| SGD | 1 条 |
| Mini-Batch GD | 一小批数据 |

实际 PyTorch 中，`torch.optim.SGD` 通常配合 DataLoader 使用 Mini-Batch，并不意味着必须每次只处理一条数据。

### **4. 为什么 Mini-Batch 通常更实用？**

假设一个数据集有 10000 条样本。

如果 Batch Size = 100：


$$
10000\div100=100
$$


每个 Epoch 有 100 次参数更新。

它在计算效率、显存使用和梯度稳定性之间取得了比较好的平衡。

## **五、Momentum：动量优化**

现在我们已经知道 SGD 如何更新参数。

但是普通 SGD 有一个问题：

**如果梯度方向不断变化，参数可能在下降过程中来回震荡。**

想象一个小球从山坡上滚下来：

* 普通 SGD：每次只根据当前位置的坡度决定下一步方向。
* Momentum：除了看当前坡度，还考虑之前积累的运动趋势。

![Momentum 更新流程（原创示意）](./blog-momentum.svg)

[ketanhdoshi.github.io](https://ketanhdoshi.github.io/Optimizer-Techniques/)

### **1. Momentum 的核心思想**

普通 SGD：


$$
w\_{t+1}=w\_t-\eta g\_t
$$


其中 $g\_t$ 是当前梯度。

Momentum 会增加一个速度变量：


$$
v\_t=\beta v\_{t-1}+g\_t
$$


然后：


$$
w\_{t+1}=w\_t-\eta v\_t
$$


这里：

* $v\_t$：累计的梯度趋势。
* $g\_t$：当前梯度。
* $\beta$：动量系数，常见值是 0.9。
* $\eta$：学习率。

你可以把它理解为：

当前梯度 + 之前积累的运动趋势 = 新的更新方向。

### **2. 用数字感受一下**

假设：


$$
\beta=0.9
$$


第一步梯度：


$$
g\_1=2
$$


初始速度：


$$
v\_0=0
$$


得到：


$$
v\_1=0.9\times0+2=2
$$


第二步梯度仍然是 2：


$$
v\_2=0.9\times2+2=3.8
$$


第三步：


$$
v\_3=0.9\times3.8+2=5.42
$$


你会发现，虽然当前梯度一直是 2，但速度逐渐积累起来了。

如果梯度方向持续一致，Momentum 就会加速沿着这个方向前进。

如果梯度方向突然改变，之前的速度也会影响更新，从而减少一些震荡。

### **3. PyTorch 使用**

Python

```
import torch

model = torch.nn.Linear(10, 2)

optimizer = torch.optim.SGD(
    model.parameters(),
    lr=0.01,
    momentum=0.9
)
```

只需要设置：

Python

```
momentum=0.9
```

PyTorch 就会帮我们维护动量状态。

## **六、Adam：现在非常常见的优化器**

终于来到大模型训练中非常重要的一个优化器：Adam。

Adam 的全称是：

**Adaptive Moment Estimation（自适应矩估计）**

它结合了两种思想：

1. Momentum：利用过去的梯度方向。
2. Adaptive Learning Rate：根据梯度历史调整每个参数的更新幅度。

### **1. 为什么需要 Adam？**

假设模型有两个参数：


$$
w\_1,\quad w\_2
$$


它们的梯度情况：

* $w\_1$ 的梯度一直比较大。
* $w\_2$ 的梯度一直比较小。

如果两个参数都使用完全相同的学习率，可能不够合适。

Adam 会为不同参数维护不同的梯度统计量，从而自适应地调整更新幅度。

### **2. Adam 的计算过程**

Adam 会维护两个状态：

**第一种：梯度的一阶矩估计**

可以先理解为梯度的移动平均：


$$
m\_t=\beta\_1m\_{t-1}+(1-\beta\_1)g\_t
$$


它主要记录梯度的方向和平均趋势。

**第二种：梯度的二阶矩估计**


$$
v\_t=\beta\_2v\_{t-1}+(1-\beta\_2)g\_t^2
$$


它主要记录梯度平方的移动平均，可以反映梯度的大小尺度。

然后进行偏差修正：


$$
\hat m\_t=\frac{m\_t}{1-\beta\_1^t}
$$



$$
\hat v\_t=\frac{v\_t}{1-\beta\_2^t}
$$


最终更新：


$$
\boxed{
w\_{t+1}
=
w\_t-
\eta\frac{\hat m\_t}{\sqrt{\hat v\_t}+\epsilon}
}
$$


其中：

| 参数 | 常见默认值 | 作用 |
| --- | --- | --- |
| $\beta\_1$ | 0.9 | 梯度平均的衰减系数 |
| $\beta\_2$ | 0.999 | 梯度平方平均的衰减系数 |
| $\epsilon$ | 1e-8 | 防止分母为 0 |
| $\eta$ | 0.001 | 学习率 |

这里不用急着背所有公式。

先记住：

* 一阶矩：看梯度的平均趋势。
* 二阶矩：看梯度的大小尺度。
* 偏差修正：修正训练初期统计量偏小的问题。
* 最终更新：结合这两个统计量调整参数。

### **3. Adam 和 SGD 有什么区别？**

| 对比 | SGD | Adam |
| --- | --- | --- |
| 梯度历史 | 基础 SGD 不使用 | 使用一阶、二阶矩 |
| 每个参数更新幅度 | 主要由统一学习率控制 | 会自适应调整 |
| 状态占用 | 较少 | 需要额外保存状态 |
| 使用难度 | 需要较仔细调参 | 通常比较容易上手 |

### **4. PyTorch 使用 Adam**

Python

```
optimizer = torch.optim.Adam(
    model.parameters(),
    lr=0.001
)
```

实际使用时，Adam 不需要自己手写上面的公式，PyTorch 会自动维护一阶矩、二阶矩和偏差修正。

### **5. AdamW 又是什么？**

在 Transformer 和大语言模型训练中，你还会经常看到：

Python

```
optimizer = torch.optim.AdamW(
    model.parameters(),
    lr=0.0001,
    weight_decay=0.01
)
```

AdamW 是 Adam 的改进版本，采用解耦的权重衰减（Weight Decay）。

它可以帮助控制参数规模，起到正则化作用。

先记住这个区别：

* Adam：使用自适应梯度更新。
* AdamW：在 Adam 更新之外，使用解耦的权重衰减。

后面阅读 MiniMind 训练代码时，我们会专门分析它为什么选择 AdamW，以及 `weight_decay` 如何影响训练。

## **七、学习率为什么还需要动态调整？**

前面讲过，学习率决定每次更新的步子有多大。

那么问题来了：

训练刚开始时，参数距离合适的位置可能很远；训练到后期时，参数可能已经接近比较好的位置。

这两个阶段是否应该使用相同的学习率？

通常不应该。

**常见做法是：前期学习率较大，后期逐渐减小。**

### **1. Learning Rate Scheduler**

学习率调度器就是用来动态调整学习率的。

例如：

纯文本

`训练开始：0.001
训练中期：0.0005
训练后期：0.0001`

常见策略有：

| 策略 | 作用 |
| --- | --- |
| StepLR | 每隔固定轮次降低学习率 |
| CosineAnnealingLR | 按余弦曲线逐渐降低 |
| Linear Decay | 按线性规律降低 |
| Warmup | 训练开始时逐渐增大学习率 |

### **2. Warmup 是什么？**

大模型训练中经常使用 Warmup。

例如最终学习率是：


$$
\eta=0.001
$$


训练刚开始不直接使用 0.001，而是逐渐增加：

示意学习率变化，并非真实训练配置。

* 0: 学习率 0
* 1: 学习率 0
* 2: 学习率 0
* 3: 学习率 0
* 4: 学习率 0
* 5: 学习率 0
* 6: 学习率 0
* 7: 学习率 0
* 8: 学习率 0
* 9: 学习率 0
* 10: 学习率 0

为什么要 Warmup？

因为训练初期模型参数通常是随机初始化的，梯度可能不稳定。如果一开始就使用较大的学习率，参数可能发生剧烈变化。

Warmup 让训练逐渐进入正常状态。

### **3. Cosine Learning Rate**

余弦学习率衰减也是大模型训练中常见的策略。

它的特点是学习率逐渐下降，曲线形状类似余弦函数。

例如：

Python

```
scheduler = torch.optim.lr_scheduler.CosineAnnealingLR(
    optimizer,
    T_max=1000,
    eta_min=1e-5
)
```

这里：

* `T_max=1000`：调度周期长度。
* `eta_min=1e-5`：最低学习率。

实际使用时，`scheduler.step()` 应该按照调度策略，在对应的训练步或 Epoch 后调用。后面训练 MiniMind 时，我们会把 Warmup 和 Cosine 组合起来。

## **八、动手实践：用 PyTorch 训练一个简单模型**

现在把本节学到的东西组合起来。

我们用一个非常简单的线性模型拟合数据：


$$
y=2x+3
$$


训练数据：

| x | y |
| --- | --- |
| 1 | 5 |
| 2 | 7 |
| 3 | 9 |
| 4 | 11 |
| 5 | 13 |

模型不知道真实规律，只知道：


$$
\hat y=xw+b
$$


我们希望它通过训练学到：


$$
w\approx2,\quad b\approx3
$$


### **1. 完整训练代码**

Python

```
import torch
from torch import nn
from torch.utils.data import TensorDataset, DataLoader

# 1. 准备训练数据
x = torch.tensor(
    [[1.0], [2.0], [3.0], [4.0], [5.0]]
)

y = torch.tensor(
    [[5.0], [7.0], [9.0], [11.0], [13.0]]
)

dataset = TensorDataset(x, y)

# 每次使用 2 条数据
loader = DataLoader(
    dataset,
    batch_size=2,
    shuffle=True
)

# 2. 定义模型
model = nn.Linear(1, 1)

# 3. 定义损失函数
criterion = nn.MSELoss()

# 4. 定义优化器
optimizer = torch.optim.Adam(
    model.parameters(),
    lr=0.01
)

# 5. 开始训练
epochs = 500

for epoch in range(epochs):

    for batch_x, batch_y in loader:

        # 前向传播
        pred = model(batch_x)

        # 计算 Loss
        loss = criterion(pred, batch_y)

        # 清空旧梯度
        optimizer.zero_grad()

        # 反向传播
        loss.backward()

        # 更新参数
        optimizer.step()

    if (epoch + 1) % 100 == 0:
        print(
            f"Epoch: {epoch + 1}, "
            f"Loss: {loss.item():.6f}"
        )

# 6. 查看学到的参数
w = model.weight.item()
b = model.bias.item()

print("学习到的 w:", w)
print("学习到的 b:", b)

# 7. 测试
test_x = torch.tensor([[6.0]])
print("预测 y:", model(test_x).item())
```

训练完成后，参数应该逐渐接近：

纯文本

`w ≈ 2
b ≈ 3`

输入：


$$
x=6
$$


模型预测应该接近：


$$
y=2\times6+3=15
$$


### **2. 把训练代码和原理对应起来**

| 代码 | 对应原理 |
| --- | --- |
| `DataLoader` | Mini-Batch |
| `model(batch_x)` | 前向传播 |
| `criterion()` | 损失函数 |
| `optimizer.zero_grad()` | 清空历史梯度 |
| `loss.backward()` | 反向传播 |
| `optimizer.step()` | 梯度下降与参数更新 |
| `for epoch` | 重复训练多个 Epoch |

这几行尤其重要：

Python

```
optimizer.zero_grad()

loss.backward()

optimizer.step()
```

它们就是一个标准的训练更新过程：

**清空梯度 → 计算梯度 → 更新参数。**

后面训练 MNIST、MiniMind，都会看到类似结构。

## **九、补充：为什么训练不一定能找到全局最低点？**

前面把 Loss 想象成一座山，但真实神经网络的 Loss 曲面远比一个简单的碗复杂。

可能存在：

* 局部极小值：附近已经很低，但不一定是全局最低点。
* 鞍点：某些方向向上，另一些方向向下。
* 平坦区域：梯度很小，参数变化缓慢。
* 梯度爆炸：梯度数值过大，导致参数更新剧烈。
* 梯度消失：梯度逐层变小，前面的层很难获得有效更新。

![链式局部导数连乘与梯度消失、爆炸（原创示意）](./blog-gradient-products.svg)

[tech.sina.com.cn](https://tech.sina.com.cn/roll/2018-07-15/doc-ihfhfwmv8903127.shtml)

这也是为什么深度学习不仅需要梯度下降，还需要：

* 合理的学习率。
* 合适的优化器。
* 激活函数设计。
* 残差连接。
* 梯度裁剪等训练技巧。

这些知识后面学习 Transformer 和 MiniMind 时都会再次遇到。

## **十、本节知识总结**

今天需要掌握的核心概念：

| 知识点 | 需要理解的内容 |
| --- | --- |
| Gradient Descent | 沿负梯度方向更新参数 |
| Learning Rate | 控制每次更新幅度 |
| Batch | 一次参与计算的数据批次 |
| Epoch | 完整遍历训练集一次 |
| Step | 一次训练更新 |
| SGD | 根据当前批次梯度更新 |
| Momentum | 利用过去梯度的趋势 |
| Adam | 一阶矩 + 二阶矩，自适应调整 |
| AdamW | Adam + 解耦权重衰减 |
| Warmup | 训练初期逐渐增大学习率 |
| Scheduler | 随训练进度调整学习率 |

特别记住这条训练主线：

**准备一个 Batch 数据**

**前向传播，得到预测结果**

**计算 Loss**

**反向传播，得到梯度**

**优化器更新参数**

重复 Step，直到完成所有 Epoch

## **十一、知识检查**

这次有 6 道题，重点检查你是否理解训练过程，而不是单纯记公式。

**第 06 课小测**

先独立作答，再核对本节参考答案。

**1. 梯度是 -4，当前参数是 0.5，学习率是 0.1，更新后的参数是多少？**

0.1

0.9

-0.4

**2. 训练集有 1000 条数据，Batch Size = 100，一个 Epoch 通常有多少个 Step？**

1

10

100

**3. SGD 和 Mini-Batch 的区别是什么？**

SGD 每次一条样本，Mini-Batch 每次一批样本

SGD 不需要梯度

Mini-Batch 不需要反向传播

**4. Momentum 最重要的作用是什么？**

自动增加模型层数

利用过去梯度积累更新趋势

把 Loss 直接变成 0

**5. Adam 与普通 SGD 相比，核心区别是什么？**

Adam 不需要反向传播

Adam 使用梯度的一阶矩和二阶矩调整更新

Adam 不需要学习率

**6. 为什么大模型训练经常使用 Warmup？**

让训练初期学习率逐渐增加，避免一开始更新过猛

让 Batch Size 自动变成 1

让模型不再计算 Loss

### 参考答案与解析

1. 0.9。2. 10 Step。3. 第一项（本课用单样本 SGD 与 mini-batch 对照）。4. 利用过去梯度积累更新趋势。5. 使用一阶矩、二阶矩调整更新。6. 训练初期逐渐提高学习率，减少突变。

## **下一节预告**

**第 07 课：多层神经网络（MLP）**

我们将把前面学过的神经元、激活函数、Loss、反向传播和优化器组合起来，真正理解一个多层网络：

* 输入层、隐藏层、输出层分别做什么？
* 多个神经元如何并联？
* 为什么隐藏层需要升维？
* 神经网络的矩阵运算是怎么回事？
* PyTorch 中 `Linear`、`Sequential` 背后到底做了什么？

这节结束后，就可以进入第 08 课 MNIST 手写数字识别实战，完成第一阶段。

---

[全系列目录](/blog/minimind/course-guide) · [上一课：第 05 课](/blog/minimind/lesson-five) · [下一课：第 07 课](/blog/minimind/lesson-seven)
