---
title: "第 08 课：MNIST 手写数字识别实战"
date: "2026-12-30"
updatedAt: "2026-12-30T03:37:21Z"
author: "Admin"
summary: "MiniMind 大模型训练系列第 08 课 · 神经网络基础：MNIST 手写数字识别实战。涵盖原理、源码或代码实践及知识检查。"
tags: "MiniMind,大模型训练,PyTorch,神经网络基础"
---

# 第 08 课：MNIST 手写数字识别实战

(第一阶段综合实战)

前面 7 节课，我们已经学过神经元、激活函数、损失函数、反向传播、梯度下降和多层神经网络。

今天把这些知识全部组合起来，亲手训练一个能够识别手写数字的神经网络。

最终效果是：给模型一张手写数字图片，它能够判断图片里面是 0～9 中的哪个数字。

![手写数字识别：从像素到类别](./p08-mnist-steps.svg)

今天不只是运行代码，我们还要搞清楚每一行代码对应什么原理。

## 一、MNIST 是什么？

MNIST 是一个经典的手写数字识别数据集。

它包含：

- 训练集：60,000 张手写数字图片。
- 测试集：10,000 张手写数字图片。
- 图片尺寸：28 × 28 像素。
- 图片类型：灰度图。
- 分类数量：10 类，分别是数字 0～9。

一张图片有：


$$
28\times28=784
$$


个像素。

每个像素是一个数字，表示该位置的亮度。

例如：

![28×28 灰度矩阵如何变为 Tensor](./p08-pixel-grid.svg)

可以把它理解成一个 28 行、28 列的数字矩阵：


$$
X=
\begin{bmatrix}
0&0&0&\cdots&0\\
0&0.1&0.8&\cdots&0\\
0&0.5&1.0&\cdots&0\\
\vdots&\vdots&\vdots&\ddots&\vdots
\end{bmatrix}
$$


其中：

- 0 表示黑色。
- 1 表示白色。
- 0～1 之间表示不同灰度。

**模型实际上并没有看到数字 7，它看到的只是 784 个数字。**

这就是图像转换成神经网络输入的过程。

## 二、准备 Python 环境

你之前选择的学习环境是 Windows + NVIDIA CUDA 显卡 + Python 基础。

我们继续使用 PyTorch。

建议新建一个目录：

```text
minimind-learning/
└── lesson08-mnist/
```

进入目录，创建虚拟环境：

```powershell
python -m venv .venv
```

激活：

```powershell
.venv\Scripts\activate
```

安装 PyTorch。

如果需要使用 NVIDIA GPU，建议根据你的 CUDA 驱动情况，从 PyTorch 官方安装页面选择对应命令：

[PyTorch 官方安装页面](https://pytorch.org/get-started/locally/)

然后安装 torchvision 和 Pillow：

```powershell
pip install torchvision pillow matplotlib
```

验证环境：

```python
import torch

print("PyTorch:", torch.__version__)
print("CUDA 是否可用:", torch.cuda.is_available())

if torch.cuda.is_available():
    print("GPU:", torch.cuda.get_device_name(0))
```

可能输出：

```text
PyTorch: 2.x.x
CUDA 是否可用: True
GPU: NVIDIA ...
```

如果 CUDA 显示 False，也可以先使用 CPU 完成课程，只是训练速度可能慢一些。

**这里理解一个概念：**

PyTorch 不会自动把所有计算都放到 GPU。

我们需要明确告诉它，模型和数据应该放在哪个设备上。

例如：

```python
device = torch.device(
    "cuda" if torch.cuda.is_available() else "cpu"
)
```

后面会用到：

```python
model.to(device)
images.to(device)
```

这样模型参数和输入数据才能在同一个设备上计算。

---

## 三、加载 MNIST 数据集

先看数据集加载代码：

```python
from torchvision import datasets, transforms
from torch.utils.data import DataLoader

# 图片预处理
transform = transforms.Compose([
    transforms.ToTensor(),
    transforms.Normalize((0.1307,), (0.3081,))
])

# 下载训练集
train_dataset = datasets.MNIST(
    root="./data",
    train=True,
    download=True,
    transform=transform
)

# 下载测试集
test_dataset = datasets.MNIST(
    root="./data",
    train=False,
    download=True,
    transform=transform
)

# 创建 DataLoader
train_loader = DataLoader(
    train_dataset,
    batch_size=64,
    shuffle=True
)

test_loader = DataLoader(
    test_dataset,
    batch_size=64,
    shuffle=False
)
```

第一次运行会自动下载数据集。

### 1\. ToTensor() 做了什么？

原始图片可以理解为：

```text
28 × 28 的像素矩阵
```

执行：

```python
transforms.ToTensor()
```

会把图片转换成 PyTorch Tensor。

它主要做两件事：

1. 把图片转换为 Tensor。
2. 把 0～255 的像素值缩放到 0～1。

同时增加一个通道维度。

所以一张图片的形状从：

```text
[28, 28]
```

变成：

```text
[1, 28, 28]
```

这里的 1 表示灰度图只有一个通道。

### 2\. Normalize() 做了什么？

代码：

```python
transforms.Normalize((0.1307,), (0.3081,))
```

它执行的计算是：


$$
x'=\frac{x-\mu}{\sigma}
$$


其中：

- $\mu=0.1307$：MNIST 图片的平均像素值。
- $\sigma=0.3081$：MNIST 图片像素值的标准差。

为什么要标准化？

因为把输入数据调整到更合适的数值范围，通常有助于训练稳定性和优化效率。

注意：标准化之后，像素值不再是 0～1，而是可能出现负数。

### 3\. DataLoader 做了什么？

```python
batch_size=64
```

表示每次取 64 张图片。

一张图片是：

```text
[1, 28, 28]
```

64 张图片组合起来：

```text
[64, 1, 28, 28]
```

这就是 Batch。

`shuffle=True` 表示每个 Epoch 开始时打乱训练数据顺序，避免模型总是按照固定顺序接触样本。

测试集通常不需要打乱，所以设置为 False。

---

## 四、观察真实数据

在训练之前，我们先看看模型到底拿到了什么。

```python
images, labels = next(iter(train_loader))

print("图片形状:", images.shape)
print("标签形状:", labels.shape)

print("第一张图片标签:", labels[0].item())
```

预期：

```text
图片形状: torch.Size([64, 1, 28, 28])
标签形状: torch.Size([64])
```

这里：

- images：64 张图片。
- labels：64 个真实数字标签。

例如：

```text
labels = [7, 2, 1, 0, 4, ...]
```

标签就是图片对应的真实数字。

我们还可以把图片画出来：

```python
import matplotlib.pyplot as plt

image = images[0]

plt.imshow(
    image.squeeze(),
    cmap="gray"
)

plt.title(f"Label: {labels[0].item()}")
plt.axis("off")
plt.show()
```

这里：

```python
image.squeeze()
```

会去掉尺寸为 1 的通道维度。

原来：

```text
[1, 28, 28]
```

变成：

```text
[28, 28]
```

这样 Matplotlib 就能直接显示。

---

## 五、构建 MLP 神经网络

现在进入核心部分。

我们使用上一节学习的多层神经网络。

网络结构：

**MNIST MLP 网络结构**

![MNIST MLP 的张量维度](./p08-mlp-architecture.svg)

| 位置 | 维度 | 操作 |
|---|---:|---|
| 输入 | 784 | 展平 |
| 第一隐藏层 | 256 | Linear + ReLU |
| 第二隐藏层 | 128 | Linear + ReLU |
| 输出 | 10 | 0～9 对应的 logits |

代码：

```python
import torch
from torch import nn

class MNISTModel(nn.Module):

    def __init__(self):
        super().__init__()

        self.network = nn.Sequential(
            nn.Linear(784, 256),
            nn.ReLU(),

            nn.Linear(256, 128),
            nn.ReLU(),

            nn.Linear(128, 10)
        )

    def forward(self, x):

        # 展平图片
        x = x.reshape(x.size(0), 784)

        # 经过神经网络
        x = self.network(x)

        return x
```

### 1\. 为什么需要展平图片？

原始输入：

```text
[64, 1, 28, 28]
```

但是我们定义的第一层是：

```python
nn.Linear(784, 256)
```

它希望每条样本有 784 个特征。

所以需要：

```python
x = x.reshape(x.size(0), 784)
```

变成：

```text
[64, 784]
```

这里：

```python
x.size(0)
```

表示保留 Batch Size。

如果有 64 张图片，就变成：

```text
[64, 784]
```

如果只有 1 张图片，就变成：

```text
[1, 784]
```

### 2\. 为什么输出层是 10？

因为我们要识别 10 种数字。

每个神经元负责输出一个类别对应的分数：

```text
output[0] → 数字 0 的分数
output[1] → 数字 1 的分数
...
output[9] → 数字 9 的分数
```

注意，这里只是十个 Logits，不是概率。

我们可以通过：

```python
probabilities = torch.softmax(output, dim=1)
```

把它们转换成概率。

例如：

```text
数字 0：0.01
数字 1：0.02
数字 2：0.03
数字 3：0.90
...
```

模型最终预测数字 3。

### 3\. 为什么最后一层没有 ReLU？

因为分类输出需要保留任意大小的分数，包括负数。

后面的 CrossEntropyLoss 会处理 Logits，不需要我们在模型最后添加 Softmax 或 ReLU。

---

## 六、计算模型参数量

这一步很值得学习。

模型结构：

```text
784 → 256 → 128 → 10
```

第一层：


$$
784\times256+256=200960
$$


其中：

- 784 × 256 是权重。
- 256 是偏置。

第二层：


$$
256\times128+128=32896
$$


第三层：


$$
128\times10+10=1290
$$


总参数量：


$$
200960+32896+1290
$$



$$
\boxed{235146}
$$


也就是说，这个模型一共有 235,146 个可训练参数。

可以用代码验证：

```python
model = MNISTModel()

total_params = sum(
    p.numel()
    for p in model.parameters()
    if p.requires_grad
)

print("参数量:", total_params)
```

输出：

```text
参数量: 235146
```

你会发现：

一个简单的神经网络，实际上已经包含了几十万个需要训练的数字。

这些数字就是模型最终学到的参数。

---

## 七、正式开始训练

现在把前面所有知识组合起来。

训练代码：

```python
import torch
from torch import nn
from torch.optim import AdamW

device = torch.device(
    "cuda" if torch.cuda.is_available() else "cpu"
)

model = MNISTModel().to(device)

criterion = nn.CrossEntropyLoss()

optimizer = AdamW(
    model.parameters(),
    lr=0.001
)

epochs = 5

for epoch in range(epochs):

    model.train()

    total_loss = 0

    for images, labels in train_loader:

        # 数据放到 GPU 或 CPU
        images = images.to(device)
        labels = labels.to(device)

        # 1. 清空历史梯度
        optimizer.zero_grad()

        # 2. 前向传播
        outputs = model(images)

        # 3. 计算 Loss
        loss = criterion(outputs, labels)

        # 4. 反向传播
        loss.backward()

        # 5. 更新参数
        optimizer.step()

        total_loss += loss.item()

    avg_loss = total_loss / len(train_loader)

    print(
        f"Epoch [{epoch + 1}/{epochs}], "
        f"Loss: {avg_loss:.4f}"
    )
```

你应该能认出这段代码的核心：

```python
optimizer.zero_grad()

outputs = model(images)

loss = criterion(outputs, labels)

loss.backward()

optimizer.step()
```

它就是我们前面学过的完整训练流程。

### 1\. `model.train()` 是什么？

```python
model.train()
```

告诉 PyTorch 当前处于训练模式。

有些层，例如 Dropout 和 BatchNorm，在训练模式和推理模式下行为不同。

当前的 MLP 没有使用它们，但仍然建议养成这个习惯。

### 2\. `loss.item()` 是什么？

Loss 本身是一个 Tensor：

```python
loss
```

而：

```python
loss.item()
```

会把只有一个元素的 Tensor 转换成普通 Python 数字。

方便统计和打印。

### 3\. 训练完成后应该看到什么？

训练 Loss 通常会逐渐下降，例如：

```text
Epoch [1/5], Loss: 0.25
Epoch [2/5], Loss: 0.10
Epoch [3/5], Loss: 0.07
Epoch [4/5], Loss: 0.05
Epoch [5/5], Loss: 0.04
```

具体数字会因为随机初始化、运行环境和数据顺序而不同。

重点是观察整体趋势，而不是要求每轮都严格下降。

---

## 八、测试模型准确率

Loss 下降并不代表模型一定识别准确。

所以我们需要使用测试集，检查模型面对没参与训练的数据时表现如何。

```python
def evaluate(model, test_loader, device):

    model.eval()

    correct = 0
    total = 0

    with torch.no_grad():

        for images, labels in test_loader:

            images = images.to(device)
            labels = labels.to(device)

            outputs = model(images)

            # 选择分数最大的类别
            predictions = outputs.argmax(dim=1)

            correct += (predictions == labels).sum().item()
            total += labels.size(0)

    accuracy = correct / total

    return accuracy
```

运行：

```python
accuracy = evaluate(
    model,
    test_loader,
    device
)

print(f"测试准确率: {accuracy * 100:.2f}%")
```

对于这个简单的 MLP，训练正常时，测试准确率通常可以达到约 97% 左右，具体结果会有所不同。

### 这里有几个新知识

**`model.eval()`**

切换到推理模式。

**`torch.no_grad()`**

告诉 PyTorch 当前不需要计算梯度。

训练时需要记录计算图，用来反向传播。

推理时只需要计算结果，不需要反向传播，因此可以关闭梯度记录，减少内存开销。

**`argmax(dim=1)`**

找出每张图片十个类别分数中最大的那个类别。

例如：

```python
outputs = torch.tensor([
    [0.1, 0.2, 0.8, 0.3],
    [0.9, 0.1, 0.2, 0.3]
])

predictions = outputs.argmax(dim=1)

print(predictions)
```

输出：

```text
tensor([2, 0])
```

表示：

- 第一张图片预测为 2。
- 第二张图片预测为 0。

---

## 九、保存和加载模型

训练完成后，模型参数已经学到了数字识别的规律。

我们不希望每次启动程序都重新训练。

所以需要保存模型。

### 1\. 保存参数

```python
torch.save(
    model.state_dict(),
    "mnist_model.pth"
)
```

这里保存的是模型参数，而不是整个 Python 模型类。

### 2\. 加载参数

```python
model = MNISTModel().to(device)

state_dict = torch.load(
    "mnist_model.pth",
    map_location=device,
    weights_only=True
)

model.load_state_dict(state_dict)

model.eval()
```

注意一个重要区别：

保存参数时：

```python
model.state_dict()
```

只保存模型学到的权重和偏置。

加载时必须先创建相同结构的模型：

```python
model = MNISTModel()
```

再把参数加载进去。

**模型结构和模型参数是两回事。**

- 模型结构：定义有哪些层、每层多少个神经元。
- 模型参数：训练过程中学到的权重和偏置。

这两个概念在后面学习大模型时非常重要。

---

## 十、让模型识别一张图片

现在我们已经有一个训练好的模型。

接下来让它识别单独的一张图片。

先从测试集拿一张图片：

```python
images, labels = next(iter(test_loader))

image = images[0]
true_label = labels[0].item()

model.eval()

with torch.no_grad():

    image = image.unsqueeze(0).to(device)

    output = model(image)

    probabilities = torch.softmax(output, dim=1)

    prediction = output.argmax(dim=1).item()

    confidence = probabilities[0, prediction].item()

print("真实数字:", true_label)
print("预测数字:", prediction)
print("预测置信度:", confidence)
```

这里出现了：

```python
image.unsqueeze(0)
```

原来的图片：

```text
[1, 28, 28]
```

增加 Batch 维度后：

```text
[1, 1, 28, 28]
```

因为我们的模型输入始终需要一个 Batch 维度。

### 进一步：使用自己写的图片

你可以用画图工具写一个数字，保存为 `my_digit.png`。

不过有一个非常容易踩的坑：

MNIST 的图片是：

- 黑色背景。
- 白色笔画。

而普通画图软件通常是：

- 白色背景。
- 黑色笔画。

这两个方向正好相反。

因此需要进行预处理：

```python
from PIL import Image, ImageOps
from torchvision import transforms

# 读取图片
image = Image.open("my_digit.png").convert("L")

# 如果是白底黑字，需要反色
image = ImageOps.invert(image)

# 缩放到 28 × 28
image = image.resize((28, 28))

# 预处理必须与训练时保持一致
transform = transforms.Compose([
    transforms.ToTensor(),
    transforms.Normalize((0.1307,), (0.3081,))
])

image_tensor = transform(image)

# 增加 Batch 维度
image_tensor = image_tensor.unsqueeze(0).to(device)

# 模型预测
model.eval()

with torch.no_grad():
    output = model(image_tensor)
    prediction = output.argmax(dim=1).item()

print("识别结果:", prediction)
```

注意：真实手写图片还可能需要居中、裁剪和调整笔画大小。这里只做了基础预处理，不能保证所有图片都能得到很好的识别结果。

---

## 十一、完整训练流程复盘

现在把今天的过程串起来：

1. **准备数据**

   MNIST 图片 → Tensor → Normalize
2. **加载 Batch**

   DataLoader 每次取 64 张图片
3. **前向传播**

   784 → 256 → 128 → 10
4. **计算 Loss**

   CrossEntropyLoss 比较预测和真实标签
5. **反向传播**

   `loss.backward()` 计算所有参数梯度
6. **更新参数**

   `optimizer.step()` 更新权重和偏置
7. **评估模型**

   使用测试集计算准确率
8. **保存模型**

   保存 `state_dict`，供后续推理使用

## 十二、这次实战和 MiniMind 有什么关系？

你可能会觉得：我们花了这么多时间训练一个只能识别数字的模型，和大语言模型有什么关系？

其实底层训练流程非常相似。

| MNIST | 大语言模型 |
|--------|--------|
| 图片像素 | Token 对应的向量 |
| 784 个输入特征 | Embedding 向量 |
| MLP 隐藏层 | Transformer Block |
| 10 个输出类别 | 词表中的所有 Token |
| 数字真实标签 | 下一个 Token 的真实标签 |
| CrossEntropyLoss | CrossEntropyLoss |
| Backpropagation | Backpropagation |
| AdamW | AdamW |

最大的区别在于模型结构、数据形式和任务目标。

MNIST 是：


$$
图片\rightarrow数字分类
$$


GPT 类语言模型是：


$$
前面的Token\rightarrow预测下一个Token
$$


但是它们都需要：

1. 前向传播。
2. 计算 Loss。
3. 反向传播。
4. 优化器更新参数。

这就是为什么我们先学习 MNIST，再进入 Transformer 和 MiniMind。

---

## 十三、本节动手任务

这一节不要求只看完代码就算完成，建议你实际运行一次。

**MNIST 实战清单**

- [ ] 安装依赖、下载训练集和测试集，查看 Tensor 的形状。
- [ ] 构建 MLP，确认最后输出十个 logits。
- [ ] 完成训练并记录 train loss、测试集准确率。
- [ ] 保存 state_dict，并在独立程序重新加载。
- [ ] 尝试自己的手写数字图像，记录成功或失败案例。

## 十四、知识检查

**第 08 课离线自测（补写）**

1. 28×28 灰度图展平后是多少个特征？
2. batch=32 时输入 Linear(784,256) 输出什么形状？
3. 十分类 LM-like 分类头输出的是什么？
4. 为什么不先做 Softmax 再传 CrossEntropyLoss？
5. eval() 与 no_grad() 有何不同？
6. 保存 state_dict 后重新加载时必须一致的东西是什么？

### 参考答案与解析

1. 784。
2. [32,256]。
3. 每条样本十个原始分数 logits。
4. 它已将 log-softmax 和负对数似然结合。
5. eval 切换层行为；no_grad 不记录反向计算图。
6. 模型结构和权重对应关系，外加匹配的输入预处理。


---

## 第一阶段完成！

**第一阶段：神经网络基础**

(8/8)

你已经从单个神经元出发，学习了损失函数、梯度、反向传播、优化器、多层网络，并通过 MNIST 完成了一个完整的神经网络训练流程。

## 下一阶段：Transformer 原理

第二阶段我们正式进入大语言模型的核心架构。

下一课是：

**第 09 课：Tokenizer——文字如何转换成 Token？**

我们会从一句简单的中文开始，理解：

- 为什么大模型不能直接处理文字？
- 什么是 Token？
- Token ID 是什么？
- BPE 分词算法是怎么工作的？
- 为什么一个汉字不一定对应一个 Token？
- 词表大小为什么会影响模型输出层参数量？

这节会把你刚才学到的 MNIST 输入数据，和大语言模型的文本输入连接起来。

---

[全系列目录](/blog/minimind/course-guide) · [上一课：第 07 课](/blog/minimind/lesson-seven) · [下一课：第 09 课](/blog/minimind/lesson-nine)
