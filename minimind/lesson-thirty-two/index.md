---
title: "第 32 课：Dataset、DataLoader 与 Batch"
date: "2026-12-30"
updatedAt: "2026-12-30T03:37:21Z"
author: "Admin"
summary: "MiniMind 大模型训练系列第 32 课 · 从零预训练：Dataset、DataLoader 与 Batch。涵盖原理、源码或代码实践及知识检查。"
tags: "MiniMind,大模型训练,PyTorch,从零预训练"
---

# 第 32 课：Dataset、DataLoader 与 Batch

**第四阶段：从零预训练 · 32/63**

## 本课目标

用真实 Dataset 的 getitem 理解 Batch 与 Tensor。

> 本课源码解析基于课程使用的 MiniMind 固定提交 6c774d858ac7；上游版本会变化，运行前先检查 git rev-parse HEAD 与脚本参数。原理示例和练习不代表已在你的电脑上完成训练。

某次训练只有七条样本，日志却只有三个批次。你把加载进程从零调到四，日志依然只有三个批次。接着你想从第二批恢复训练，发现程序又把第一条样本读了一遍。究竟谁负责决定样本顺序，谁负责把数据拼起来？

## 沿着一次取数请求走

把每条样本想成一对等长整数向量。给定编号 4，`PretrainDataset` 会取出第 5 条记录并完成分词、补齐和标签制作。它并不知道自己今天是第几个被读到的。当前批次还有谁参与、下一批从哪个编号开始，这些问题由上游的采样过程决定。

看看 [`trainer/train_pretrain.py`](https://github.com/jingyaogong/minimind/blob/6c774d858ac7069e89c45c9968420438df8d0bb8/trainer/train_pretrain.py#L151-L161)。在单进程训练中，每轮开始时先根据种子生成一次随机排列。排列只是一串整数，生成它时无需把所有样本都堆进显存。程序将索引序列交给 [`trainer/trainer_utils.py`](https://github.com/jingyaogong/minimind/blob/6c774d858ac7069e89c45c9968420438df8d0bb8/trainer/trainer_utils.py#L158-L183) 里的 `SkipBatchSampler`。该对象负责按给定大小分组，还能在需要恢复时跳过已经完成的整批。

![一个批次三条记录　·　相同位置沿批次轴对齐。排列样本编号，每三个分一组，逐条读取样本，叠成两张表](./expanded-23.svg)

*图：采样对象先确定本批有哪些记录，数据集按编号制作样本，加载器将输入和标签分别堆叠。*

举个具体例子。七个编号的顺序暂定为 [4,1,6,0,2,5,3]。每批三个，第一组读第 4、1、6 号，第二组读第 0、2、5 号，最后只剩第 3 号。这个版本的采样器会交付最后一小批。若把「跳过一批」误写为「跳过第一个编号」，就会把剩下的记录重新组合，得到与原来不同的训练历史。

## 把两条样本放到同一张纸上

上一课每条样本的最大长度为 8。为了便于画表，先把本课的长度改为 6。假设第一条正文有三枚，第二条有两枚。分别经过数据集后，都已经带上开头、结束和补位。

 | 内容 | 位置 0 | 位置 1 | 位置 2 | 位置 3 | 位置 4 | 位置 5 |
| --- | --- | --- | --- | --- | --- | --- |
 | 第一条输入 | 1 | 6 | 5 | 7 | 2 | 0 |
 | 第二条输入 | 1 | 4 | 8 | 2 | 0 | 0 |
 | 第一条标签 | 1 | 6 | 5 | 7 | 2 | −100 |
 | 第二条标签 | 1 | 4 | 8 | 2 | −100 | −100 |

加载器默认的整理逻辑会沿新的批次维，把两个输入张量堆叠为 [2,6]，再把两个标签张量堆叠为另一个 [2,6]。输入和标签按成员分别归组，各自的列序不会变化。若你拿到的是十二项的一维长向量，很可能误用了拼接，丢掉了样本边界。

这一步也解释了定长补齐的实用意义。若两条输入分别长五和四，直接堆叠就没有整齐的矩形可用。可以在取出每一条时固定补齐，也可以等看到同一批次的所有样本后再补到本批最长。后者需要自定义整理逻辑，使输入、标签以及可能使用的掩码一起对齐。

## 数清一轮里有几个批次

设样本数为 $N$，每批计划拿 $B$ 条。把 $N$ 除以 $B$，商是完整批次数，余数表示最后是否还有样本。保留尾批时，总批次数就是向上取整。断点里记着此前跳过的 $s$ 批，实际还需要读取的数量就相应减少。

$$
M=\left\lceil N/B\right\rceil,\qquad M_{\text{剩余}}=\max(0,M-s).
$$

本例中 $N=7,B=3$，所以 $M=3$。跳过一批后剩下两批，第一批三条、第二批一条，共四条。四条记录与两批数据是两个不同的计量单位。若把前者直接当作循环次数，进度条和后面的学习率都会错位。

## 在标准库里重演采样和堆叠

下面故意固定排列，排除不同随机数生成器带来的差异。样本的第二个坐标直接记录它来自哪一行，因此即使在批次拼好后，也能追溯到原始编号。

```python
from math import ceil

order = [4, 1, 6, 0, 2, 5, 3]
def sample(i):
    x = [1, 10 + i, 2, 0]
    y = [t if t else -100 for t in x]
    return x, y

def batches(indices, size, skip=0):
    for start in range(skip * size, len(indices), size):
        group = indices[start:start + size]
        xs, ys = zip(*(sample(i) for i in group))
        yield group, list(xs), list(ys)

all_batches = list(batches(order, 3))
resumed = list(batches(order, 3, 1))
for group, xs, ys in all_batches:
    print(group, (len(xs), len(xs[0])), xs, ys)
assert len(all_batches) == ceil(len(order) / 3)
assert resumed == all_batches[1:]
assert sorted(i for g, _, _ in all_batches for i in g) == list(range(7))
```

试着将组大小从 3 改成 4，同时在恢复分支仍然跳过一批。原先已经处理的是三个编号，新设置却会跳过四个。哪一条记录被漏掉了？把两次执行的 `group` 并排看，就能找出这条不该跳过的记录。这也是为什么复现训练需要保存批大小和数据顺序。

## 调整加载进程之前，先定位真正的等待

在真实的 `DataLoader` 中，`num_workers=0` 便于单进程调试，格式错误通常能直接追到出错的样本。增大这个数后，多个工作进程可以准备接下来要用的数据。它们不会把一个模型变成多个模型，也不会直接改变每批的目标条数。

测量时，先排除第一个批次里可能发生的文件读取、缓存构建和进程启动。随后分别记录取下一批所等待的时间、设备传输时间和模型计算时间。若模型计算已经占去了绝大多数时间，继续提高读取并发未必有收益。反过来，若取数等待很长，先检查分词、磁盘访问与重复解析。

多设备训练时，当前项目还会使用分布式采样器给不同进程分配样本。此时应按各进程实际收到的编号数量计算本地批次，遇到不能均分的训练集，还要留意为对齐进程而出现的重复项。先把单进程的七条记录跑清楚，再尝试多个进程，是查清这些细节的好办法。

## 用编号检查恢复逻辑

### 十三条记录，每批五条，跳过两批后还读到几条？

先得到 5、5、3 三组。前两组共十条已经处理，因此剩下的是一批三条。若代码总按固定批大小创建张量，尾批就可能形状不匹配。

### 采样顺序不变，加载进程数增加，理论上会多出几次优化器更新？

在这里的确定性数据集和有序交付设置下，批次划分没有变化。若训练循环和累积设置也不变，就不会因此增加更新次数。

### 上表两条样本在移位后各有几个有效目标？

先忽略第一列标签，再数剩余列中非 −100 的项，第一条有四个，第二条有三个。这个批次共有七个有效预测目标。它与批大小为二、每行六列可以同时成立。

## 补充实验与检查

用 `DataLoader(ds,batch_size=2,shuffle=False,num_workers=0)` 取第一批，打印 `type(batch)` 和每项的 `.shape`、`.dtype`。在 Windows 上先关闭多进程，等逻辑正确后再增加 worker；多进程入口用 `if __name__ == '__main__':` 保护。


## 源码与延伸阅读

项目链接固定到同一次提交。文中的演算和练习为教学示例，运行条件见各代码块。

- [trainer/train_pretrain.py　行 151–161](https://github.com/jingyaogong/minimind/blob/6c774d858ac7069e89c45c9968420438df8d0bb8/trainer/train_pretrain.py#L151-L161)

- [trainer/trainer_utils.py　行 158–183](https://github.com/jingyaogong/minimind/blob/6c774d858ac7069e89c45c9968420438df8d0bb8/trainer/trainer_utils.py#L158-L183)

---

[全系列目录](/blog/minimind/course-guide) · [上一课：第 31 课](/blog/minimind/lesson-thirty-one) · [下一课：第 33 课](/blog/minimind/lesson-thirty-three)
