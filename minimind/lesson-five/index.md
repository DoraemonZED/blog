---
title: "第 05 课：反向传播（Backpropagation）"
date: "2026-12-30"
updatedAt: "2026-12-30T03:37:21Z"
author: "Admin"
summary: "MiniMind 大模型训练系列第 05 课 · 神经网络基础：反向传播（Backpropagation）。涵盖原理、源码或代码实践及知识检查。"
tags: "MiniMind,大模型训练,PyTorch,神经网络基础"
---

# **第 05 课：反向传播（Backpropagation）**

这一节非常重要。可以说，**反向传播是神经网络能够通过训练不断变好的核心机制之一。**

前面我们已经知道：

* 神经元通过 $xw+b$ 计算结果。
* 激活函数引入非线性。
* 损失函数衡量预测结果与真实结果的差距。
* 梯度告诉我们参数应该往哪个方向调整。

现在要解决一个关键问题：

**一个神经网络有很多层、很多参数，最终只得到一个 Loss，怎么知道每一个参数分别对这个 Loss 产生了多大影响？**

这就是反向传播要解决的问题。

## **一、先理解前向传播和反向传播**

假设有一个非常简单的神经网络：

**前向传播：从左向右计算**

**输入 x**

原始数据

**第一层神经元**

计算 z₁ = xw₁ + b₁

**第二层神经元**

计算 z₂ = hw₂ + b₂

**预测结果 ŷ**

**Loss**

衡量预测误差

**反向传播：从右向左计算梯度**

从 Loss 开始

**计算输出层梯度**

求 w₂、b₂ 的梯度

**把梯度传回第一层**

求 w₁、b₁ 的梯度

它们的区别：

| 过程 | 方向 | 做什么 |
| --- | --- | --- |
| 前向传播 | 输入 → 输出 | 计算预测结果和 Loss |
| 反向传播 | Loss → 输入 | 计算每个参数的梯度 |

注意：反向传播不是重新计算一次预测，而是利用前向计算建立的依赖关系，逐层计算梯度。

## **二、什么是计算图？**

先看一个简单的计算：


$$
z=xw+b
$$


假设：


$$
x=2,\quad w=3,\quad b=1
$$


计算过程：


$$
2\times3=6
$$



$$
6+1=7
$$


可以把这个过程画成：

**x = 2**

**w = 3**

**b = 1**

**乘法：x × w = 6**

**加法：6 + b = 7**

z = 7

这种记录变量和运算依赖关系的结构，就叫**计算图（Computational Graph）**。

神经网络的前向计算也可以拆成这样的计算图。

为什么需要计算图？

因为我们不光要知道最终结果是 7，还要知道：

* w 改变一点，z 会改变多少？
* b 改变一点，z 会改变多少？
* 如果 z 后面还有很多层，前面的参数又会怎样影响最终 Loss？

计算图就提供了这些依赖关系。

## **三、反向传播的核心：链式法则**

我们先从最简单的例子开始。


$$
z=xw+b
$$



$$
L=\frac12(z-y)^2
$$


假设：


$$
x=2,\quad w=3,\quad b=1,\quad y=10
$$


前向计算：


$$
z=2\times3+1=7
$$



$$
L=\frac12(7-10)^2=4.5
$$


现在我们要计算：


$$
\frac{\partial L}{\partial w}
$$


意思是：**w 变化一点点，最终 Loss 会变化多少？**

这里不能直接对 Loss 中的 w 求导，因为 Loss 并没有直接使用 w，而是通过 z 间接依赖 w。

所以需要链式法则：


$$
\frac{\partial L}{\partial w}
=
\frac{\partial L}{\partial z}
\times
\frac{\partial z}{\partial w}
$$


分别计算：

第一步，Loss 对 z 求导：


$$
\frac{\partial L}{\partial z}=z-y
$$


代入：


$$
7-10=-3
$$


第二步，z 对 w 求导：


$$
\frac{\partial z}{\partial w}=x=2
$$


第三步，把两者相乘：


$$
\frac{\partial L}{\partial w}
=(-3)\times2=-6
$$


这就是 w 的梯度。

同理：


$$
\frac{\partial L}{\partial b}
=
\frac{\partial L}{\partial z}
\times
\frac{\partial z}{\partial b}
=-3\times1=-3
$$


这里有一个重要规律：

**反向传播的基本规则**


$$
\text{上游梯度}\times\text{当前运算的局部导数}
$$


每经过一个运算节点，就乘上这个节点对应的局部导数。

这就是反向传播的数学基础。

## **四、重点：两个串联神经元，完整计算所有参数的梯度**

现在进入真正的重点。

前面只有一个神经元，参数只有 $w,b$。但实际神经网络通常有很多层。

我们用两个串联的神经元来模拟一个两层网络。

### **1. 建立网络结构**

**输入 x**

**2**

**第一个神经元**


$$
z\_1=xw\_1+b\_1
$$


w₁ = 0.5，b₁ = 0.1

**中间输出 h**

**第二个神经元**


$$
z\_2=hw\_2+b\_2
$$


w₂ = 2，b₂ = 0.2

**预测结果 ŷ**

**Loss**

真实值 y = 3

为了先看清梯度传递，这个例子暂时不使用激活函数，相当于 f(z)=z。

我们有四个需要学习的参数：


$$
w\_1,\ b\_1,\ w\_2,\ b\_2
$$


目标是计算它们各自的梯度。

### **2. 第一步：前向传播**

第一层：


$$
z\_1=xw\_1+b\_1
$$


代入：


$$
z\_1=2\times0.5+0.1=1.1
$$


由于没有激活函数：


$$
h=z\_1=1.1
$$


第二层：


$$
z\_2=hw\_2+b\_2
$$


代入：


$$
z\_2=1.1\times2+0.2=2.4
$$


预测结果：


$$
\hat y=2.4
$$


计算损失：


$$
L=\frac12(\hat y-y)^2
$$



$$
L=\frac12(2.4-3)^2=0.18
$$


至此，前向传播完成。

### **3. 第二步：从 Loss 开始反向传播**

我们从最后一层开始。

先计算 Loss 对预测结果的导数：


$$
\frac{\partial L}{\partial \hat y}=\hat y-y
$$


代入：


$$
2.4-3=-0.6
$$


这个 $-0.6$ 就是从 Loss 传回来的第一个梯度。

由于输出层没有激活函数，$\hat y=z\_2$，所以：


$$
\delta\_2=\frac{\partial L}{\partial z\_2}=-0.6
$$


这里的 $\delta\_2$ 可以理解为：Loss 对第二层线性计算结果的梯度。

### **4. 计算第二层参数 w₂、b₂**

第二层公式：


$$
z\_2=hw\_2+b\_2
$$


先计算 w₂ 的梯度：


$$
\frac{\partial L}{\partial w\_2}
=
\frac{\partial L}{\partial z\_2}
\times
\frac{\partial z\_2}{\partial w\_2}
$$


因为：


$$
\frac{\partial z\_2}{\partial w\_2}=h
$$


所以：


$$
\frac{\partial L}{\partial w\_2}
=\delta\_2h
=-0.6\times1.1
=\boxed{-0.66}
$$


再计算 b₂：


$$
\frac{\partial z\_2}{\partial b\_2}=1
$$


因此：


$$
\frac{\partial L}{\partial b\_2}
=\delta\_2
=\boxed{-0.6}
$$


第二层的两个参数已经计算完成。

### **5. 把梯度传回第一层**

这是本节最重要的地方。

第一层的输出是：


$$
h=z\_1
$$


第二层使用了 h：


$$
z\_2=hw\_2+b\_2
$$


所以我们要先计算：


$$
\frac{\partial L}{\partial h}
=
\frac{\partial L}{\partial z\_2}
\times
\frac{\partial z\_2}{\partial h}
$$


因为：


$$
\frac{\partial z\_2}{\partial h}=w\_2
$$


所以：


$$
\frac{\partial L}{\partial h}
=\delta\_2w\_2
$$


代入：


$$
=-0.6\times2=-1.2
$$


由于 $h=z\_1$，因此：


$$
\delta\_1=\frac{\partial L}{\partial z\_1}=-1.2
$$


看到了吗？

**第一层并没有直接连接 Loss，但第二层把梯度传回来了。**

现在我们已经得到了第一层需要使用的梯度。

### **6. 计算第一层参数 w₁、b₁**

第一层公式：


$$
z\_1=xw\_1+b\_1
$$


计算 w₁：


$$
\frac{\partial L}{\partial w\_1}
=
\frac{\partial L}{\partial z\_1}
\times
\frac{\partial z\_1}{\partial w\_1}
$$


因为：


$$
\frac{\partial z\_1}{\partial w\_1}=x
$$


所以：


$$
\frac{\partial L}{\partial w\_1}
=\delta\_1x
$$


代入：


$$
=-1.2\times2=\boxed{-2.4}
$$


计算 b₁：


$$
\frac{\partial z\_1}{\partial b\_1}=1
$$


所以：


$$
\frac{\partial L}{\partial b\_1}
=\delta\_1
=\boxed{-1.2}
$$


### **7. 最终计算结果**

**本次反向传播得到的全部梯度**

| 参数 | 梯度 |
| --- | --- |
| $w\_1$ | -2.4 |
| $b\_1$ | -1.2 |
| $w\_2$ | -0.66 |
| $b\_2$ | -0.6 |

**梯度传递路径**

Loss 梯度：-0.6

**第二层**

w₂ 梯度 -0.66，b₂ 梯度 -0.6

传回第一层：-1.2

**第一层**

w₁ 梯度 -2.4，b₁ 梯度 -1.2

这里要特别理解：


$$
\boxed{
\frac{\partial L}{\partial w\_1}
=
(\hat y-y)\times w\_2\times x
}
$$


为什么 w₁ 的梯度里面会有 w₂？

因为 w₁ 影响第一层输出，第一层输出又影响第二层输出，第二层输出最终影响 Loss。

所以 w₁ 对 Loss 的影响，需要经过整个后续计算链路。

这正是链式法则。

## **五、如果神经网络有激活函数呢？**

刚才为了方便计算，我们把激活函数暂时省略了。

实际上每层通常是：


$$
h=f(z\_1)
$$



$$
\hat y=f(z\_2)
$$


这时候反向传播只需要在链式法则中多乘一个激活函数的导数。

例如：


$$
\frac{\partial L}{\partial w\_1}
=
\frac{\partial L}{\partial \hat y}
\times
\frac{\partial \hat y}{\partial z\_2}
\times
\frac{\partial z\_2}{\partial h}
\times
\frac{\partial h}{\partial z\_1}
\times
\frac{\partial z\_1}{\partial w\_1}
$$


展开：


$$
=
(\hat y-y)
\times f'(z\_2)
\times w\_2
\times f'(z\_1)
\times x
$$


这就是带激活函数的两层神经网络梯度。

例如 ReLU：


$$
f'(z)=
\begin{cases}
1 & z>0\\
0 & z<0
\end{cases}
$$


因此，反向传播经过 ReLU 时，如果对应输入大于 0，梯度正常通过；如果小于 0，梯度会变成 0。

这也解释了为什么激活函数不仅影响前向计算，也影响反向传播。

### 进阶例题：带两个 ReLU 的串联网络，w₁、b₁、w₂、b₂ 全部怎么算？

接续第 2、4 课中的同一个例子：

$$
x=2,\quad y=10,\quad (w_1,b_1)=(3,-2),\quad (w_2,b_2)=(2,-3)
$$

**前向传播。** 每一层先线性计算再激活，第二个神经元的输入是 $a_1$：

$$
\begin{aligned}
z_1&=3\times2-2=4,\quad a_1=\operatorname{ReLU}(4)=4\\
z_2&=2\times4-3=5,\quad a_2=\operatorname{ReLU}(5)=5\\
L&=\tfrac12(a_2-y)^2=\tfrac12(5-10)^2=12.5
\end{aligned}
$$

下面沿计算图从右向左求导。把 $\delta_i=\frac{\partial L}{\partial z_i}$ 记作这一层线性计算结果收到的损失梯度。

![串联 ReLU 计算图，前向保存中间值与反向传递梯度](./qa-backprop-chain.svg)

**第一步：算第二层的 w₂ 和 b₂。**

因为 $z_2>0$，所以 $\operatorname{ReLU}'(z_2)=1$。

$$
\delta_2=\underbrace{(a_2-y)}_{-5}\underbrace{\operatorname{ReLU}'(z_2)}_{1}=-5
$$

权重和偏置在最后一个局部导数上不同：

$$
\begin{aligned}
\frac{\partial L}{\partial w_2}
&=\frac{\partial L}{\partial a_2}\frac{\partial a_2}{\partial z_2}\frac{\partial z_2}{\partial w_2}
=(-5)\times1\times a_1=-20\\
\frac{\partial L}{\partial b_2}
&=\frac{\partial L}{\partial a_2}\frac{\partial a_2}{\partial z_2}\frac{\partial z_2}{\partial b_2}
=(-5)\times1\times1=-5
\end{aligned}
$$

为什么求 $b_2$ 时最后乘 1，不乘 $a_1$？因为在 $z_2=w_2a_1+b_2$ 中，$a_1$ 与 $w_2$ 都视作常量，$b_2$ 每增加 1，$z_2$ 就增加 1。

**第二步：把梯度传回第一层，再算 w₁ 和 b₁。**

$$
\frac{\partial L}{\partial a_1}
=\delta_2\frac{\partial z_2}{\partial a_1}
=(-5)\times2=-10
$$

因为 $z_1=4>0$，第一层的 ReLU 导数也为 1：

$$
\delta_1=\frac{\partial L}{\partial a_1}\operatorname{ReLU}'(z_1)=(-10)\times1=-10
$$

现在将第一层公式 $z_1=w_1x+b_1$ 代入：

$$
\begin{aligned}
\frac{\partial L}{\partial w_1}
&=\underbrace{(a_2-y)}_{-5}
\underbrace{\operatorname{ReLU}'(z_2)}_{1}
\underbrace{w_2}_{2}
\underbrace{\operatorname{ReLU}'(z_1)}_{1}
\underbrace{x}_{2}
=-20\\[3pt]
\frac{\partial L}{\partial b_1}
&=\underbrace{(a_2-y)}_{-5}
\underbrace{\operatorname{ReLU}'(z_2)}_{1}
\underbrace{w_2}_{2}
\underbrace{\operatorname{ReLU}'(z_1)}_{1}
\times1=-10
\end{aligned}
$$

二者同一条后续链路，但权重经过输入 $x=2$，偏置的局部导数为 1。

| 参数 | 前向旧值 | $\frac{\partial L}{\partial \theta}$ |
| --- | ---: | ---: |
| $w_1$ | 3 | -20 |
| $b_1$ | -2 | -10 |
| $w_2$ | 2 | -20 |
| $b_2$ | -3 | -5 |

**第三步：用 PyTorch 验证。** 下列代码需安装 PyTorch，不依赖 GPU。

```python
import torch

x = torch.tensor(2.)
y = torch.tensor(10.)
w1 = torch.tensor(3., requires_grad=True)
b1 = torch.tensor(-2., requires_grad=True)
w2 = torch.tensor(2., requires_grad=True)
b2 = torch.tensor(-3., requires_grad=True)

z1 = w1 * x + b1
a1 = torch.relu(z1)
z2 = w2 * a1 + b2
a2 = torch.relu(z2)
loss = 0.5 * (a2 - y)**2
loss.backward()

print(a1.item(), a2.item(), loss.item())  # 4.0 5.0 12.5
grads = [p.grad.item() for p in (w1, b1, w2, b2)]
print(grads)  # [-20.0, -10.0, -20.0, -5.0]
assert grads == [-20., -10., -20., -5.]
```

如果把 $b_2$ 改成 -9，则 $z_2=-1$、$a_2=0$；尽管此时损失 $L=50$，第二层 ReLU 的局部导数却为 0，于是本例中全部四个参数的梯度都是 0。损失大不代表梯度一定大，梯度消失也可能在激活函数处发生。

**通用口诀（单个神经元）：** 一层的权重梯度 = 该层的 $\delta$ × 该层的输入；偏置梯度 = $\delta$。向前一层传递时，要再经过连接权重和前一层激活函数的局部导数。多个样本或多条路径共同作用时需按计算图的规则求和（或由损失的归约方式取平均）。

## **六、并联神经元是怎么反向传播的？**

前面讲的是串联：

纯文本

`输入 → 神经元1 → 神经元2 → Loss`

现在看并联：

纯文本

`→ 神经元1 →
输入 x → 汇总 → Loss
→ 神经元2 →`

假设：


$$
h\_1=xw\_1+b\_1
$$



$$
h\_2=xw\_2+b\_2
$$


两个神经元的输出汇总：


$$
\hat y=v\_1h\_1+v\_2h\_2+b
$$


最终计算 Loss。

这里有一个新现象：

**两个分支都会受到同一个 Loss 的影响。**

例如计算共享输入 x 的梯度：


$$
\frac{\partial L}{\partial x}
=
\frac{\partial L}{\partial h\_1}
\frac{\partial h\_1}{\partial x}
+
\frac{\partial L}{\partial h\_2}
\frac{\partial h\_2}{\partial x}
$$


为什么是加号？

因为 x 同时影响两个分支，最终 Loss 的变化是两个分支影响的总和。

这就是反向传播的另一个重要规则：

**分支汇合时，梯度相加。**

* 串联：梯度沿链路相乘。
* 并联：多个分支对同一变量的梯度贡献相加。

这在 Transformer 中非常重要。

例如残差连接：


$$
y=x+F(x)
$$


反向传播时，来自两个分支的梯度会在 x 处相加。这也是残差连接有助于梯度传播的原因之一。

## **七、用 PyTorch 验证刚才的手算结果**

前面手算了四个参数的梯度，现在让 PyTorch 自动计算一次。

Python

```
import torch

# 初始化参数
x = torch.tensor(2.0)

w1 = torch.tensor(0.5, requires_grad=True)
b1 = torch.tensor(0.1, requires_grad=True)

w2 = torch.tensor(2.0, requires_grad=True)
b2 = torch.tensor(0.2, requires_grad=True)

y = torch.tensor(3.0)

# 前向传播
z1 = x * w1 + b1
h = z1

z2 = h * w2 + b2
y_hat = z2

# 计算 Loss
loss = 0.5 * (y_hat - y) ** 2

print("预测值:", y_hat.item())
print("Loss:", loss.item())

# 反向传播
loss.backward()

# 查看梯度
print("w1.grad:", w1.grad.item())
print("b1.grad:", b1.grad.item())
print("w2.grad:", w2.grad.item())
print("b2.grad:", b2.grad.item())
```

预期输出：

纯文本

`预测值: 2.4
Loss: 0.18
w1.grad: -2.4
b1.grad: -1.2
w2.grad: -0.66
b2.grad: -0.6`

和我们手算的结果完全一致。

### **PyTorch 背后做了什么？**

重点看这行：

Python

```
loss.backward()
```

它大致完成了这些事情：

1. 前向计算时，PyTorch 记录张量之间的运算依赖关系。
2. 根据这些依赖关系形成计算图。
3. 从 Loss 开始计算梯度。
4. 按照链式法则，把梯度向前传递。
5. 把每个参数的梯度保存到 `.grad` 中。

例如：

Python

```
w1.grad
```

就是 Loss 对 w₁ 的偏导数。

注意：`.backward()` 只计算梯度，不会自动更新参数。

参数更新通常由优化器完成：

Python

```
optimizer.step()
```

而且 PyTorch 的梯度默认会累积，所以每轮训练通常还要：

Python

```
optimizer.zero_grad()
```

这几个操作要分清楚：

| 操作 | 作用 |
| --- | --- |
| `loss.backward()` | 计算梯度 |
| `w.grad` | 查看梯度 |
| `optimizer.step()` | 更新参数 |
| `optimizer.zero_grad()` | 清空梯度 |

## **八、反向传播和梯度下降有什么区别？**

这两个概念很容易混淆。

实际上，它们是训练过程中前后衔接的两个步骤。

**① 前向传播**

计算预测结果和 Loss

**② 反向传播**

计算所有参数的梯度

**③ 梯度下降 / 优化器**

根据梯度调整参数 w、b

**④ 下一轮训练**

用更新后的参数重新计算

不断重复，模型逐渐学会更准确地预测。

举个例子：

反向传播算出：


$$
\frac{\partial L}{\partial w\_1}=-2.4
$$


梯度下降才负责更新：


$$
w\_1^{new}=w\_1-\eta\frac{\partial L}{\partial w\_1}
$$


如果学习率 $\eta=0.1$：


$$
w\_1^{new}=0.5-0.1\times(-2.4)=0.74
$$


所以：

* 反向传播：告诉我们参数应该怎么调整。
* 梯度下降：真正执行参数调整。

**反向传播负责算，优化器负责改。**

## **九、这一节需要真正掌握的知识**

把今天的内容浓缩成四句话：

1. 前向传播：从输入开始，一层一层计算，最后得到 Loss。
2. 计算图：记录每个变量和运算之间的依赖关系。
3. 反向传播：从 Loss 开始，通过链式法则计算每个参数的梯度。
4. 梯度下降：根据梯度更新参数，让下一次预测更准确。

反向传播并没有什么神秘的地方，它本质上就是**把链式法则应用到整个神经网络中，并高效地计算所有参数的梯度**。

## **十、知识检查**

这次不急着进入下一节，先看看你是否真正理解了反向传播。

**第 05 课小测**

请在查看解析前独立完成六题。

**1. 前向传播和反向传播的方向分别是什么？**

都是从输入到输出

前向从输入到 Loss，反向从 Loss 往回

前向从 Loss 到输入，反向从输入到 Loss

**参考解析**

前向计算预测和 Loss，反向从 Loss 开始计算各个参数的梯度。

**2. 两个串联神经元中，为什么第一层的 w₁ 梯度会包含 w₂？**

因为 w₂ 比 w₁ 大

因为第一层输出会影响第二层，第二层又影响 Loss

因为所有层的权重必须相乘

**参考解析**

w₁ 通过第一层输出影响第二层，再影响 Loss，所以要沿整条链路使用链式法则。

**3. 反向传播计算梯度时，经过连续运算节点应该怎么做？**

把局部导数相加

把局部导数相乘

只取最后一个局部导数

**参考解析**

沿串联路径，使用链式法则，把上游梯度与当前节点的局部导数相乘。

**4. 两个并联分支汇合到同一个变量时，梯度贡献应该怎样处理？**

相加

相乘

只保留其中一个

**参考解析**

同一个变量影响多个分支时，总梯度等于各分支梯度贡献之和。

**5. PyTorch 中 loss.backward() 的作用是什么？**

更新模型参数

计算并保存参数梯度

清空之前的梯度

**参考解析**

backward() 计算梯度；optimizer.step() 才更新参数。

**6. 如果某个参数的梯度是 -2，学习率是 0.1，原参数是 1，那么更新后是多少？**

0.8

1.2

0.9

**参考解析**

新参数 = 1 - 0.1 × (-2) = 1.2。负梯度意味着沿负梯度方向更新时，参数会增大。

共6题，每题1分。独立完成后按参考解析自查。

下一节是 **第 06 课：梯度下降与优化器**。我们会继续解决一个问题：既然已经知道每个参数的梯度，究竟应该调整多少？为什么学习率太大模型反而可能训练失败？以及 SGD、Mini-Batch、Momentum、Adam 分别是怎么工作的。

---

[全系列目录](/blog/minimind/course-guide) · [上一课：第 04 课](/blog/minimind/lesson-four) · [下一课：第 06 课](/blog/minimind/lesson-six)
