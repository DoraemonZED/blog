---
title: "第 60 课：推理量化：INT8、INT4 与 GGUF"
date: "2026-12-30"
updatedAt: "2026-12-30T03:37:21Z"
author: "Admin"
summary: "MiniMind 大模型训练系列第 60 课 · 推理与部署：推理量化：INT8、INT4 与 GGUF。涵盖原理、源码或代码实践及知识检查。"
tags: "MiniMind,大模型训练,PyTorch,推理与部署"
---

# 第 60 课：推理量化：INT8、INT4 与 GGUF

**第七阶段：推理与部署 · 60/63**

## 本课目标

理解量化标尺、误差与工具格式，不把文件大小当运行显存。

![对称线性量化：浮点到离散刻度，再恢复近似](./p60-quantize.svg)

## 一、为什么需要量化

推理时不需要反向传播和 Adam 状态，但仍需要把模型权重、KV cache 与临时激活存入设备内存。一款8B参数模型若只按 BF16 权重算，需要约16GB（十进制）。用 Int8 理想权重存储约8GB，Int4约4GB，实际文件还包含量化尺度、分组元数据、未量化层与其他信息。

量化不是简单把所有浮点数取整，而是为一定范围的数值约定一套映射，实现有限离散值的近似。

## 二、对称线性量化：手算一次

使用有符号的 8 bit 对称量化，取整数范围 [-127,127]，权重为 [-1.0,-0.3,0.25,0.8]。选择：

$$s=\frac{\max |w|}{127}=\frac1{127},\quad
q=\operatorname{clip}(\operatorname{round}(w/s),-127,127)$$

得到 [-127,-38,32,102]。反量化 $\hat w=sq$ 约为 [-1.0,-0.2992,0.2520,0.8031]。差异由舍入造成。若4 bit 对称简化为 [-7,7]，s=1/7，同样的数容易合到更粗的刻度上，误差往往更大。

实际方案可能使用非对称量化（带 zero point）、不同整数范围、非均匀码本例如 NF4、分组或混合精度。不能把本课教学函数当成任何真实 GGUF 格式的精确编码器。

```python
import torch

def quant_sym(x,bits):
    qmax=2**(bits-1)-1
    scale=x.abs().max().clamp_min(1e-12)/qmax
    q=(x/scale).round().clamp(-qmax,qmax)
    recon=q*scale
    return q.to(torch.int8),scale,recon

w=torch.tensor([-1.0,-0.3,0.25,0.8])
for bits in (8,4):
    q,s,recon=quant_sym(w,bits)
    print(bits,"q",q.tolist(),"scale",float(s))
    print("recon",recon.tolist(),"max_error",float((recon-w).abs().max()))
```

4bit 示例用 int8 Tensor 保存整数，仅模拟4bit精度。实际要把两个4bit值打包到一个字节，正确处理元数据并使用配套 kernels，才能达到预期存储节省。

## 三、为什么分组量化通常更有效？

假设一张矩阵的一行含有非常大的值10，而其他值均小于0.1。如果共用一份 scale，大值会控制刻度，小值大多四舍五入成0。将权重按行/列或每组固定大小分别量化，局部 scale 能更好匹配各组范围，但增加元数据和反量化操作。

```python
import torch
a=torch.tensor([[10.,-5.,2.,1.],[0.01,0.02,-0.05,0.08]])
q,s,whole=quant_sym(a,4)
grouped=torch.stack([quant_sym(row,4)[2] for row in a])
print("whole",whole)
print("row-wise",grouped)
print("errors", (whole-a).abs().mean(),(grouped-a).abs().mean())
```

真实模型还要考虑激活 outlier、校准语料、层敏感性。不同算法使用不同方法选择保留哪些层的高精度或估计量化误差。

## 四、权重量化、激活量化、KV cache 量化是三个事情

- Weight only：只压缩权重存储，矩阵乘可能在计算时反量化到高精度或使用专门低精度 kernel。
- Weight and activation：权重和激活都量化，对内核和校准要求不同。
- KV cache quantization：减少上下文和并发导致的缓存显存，与权重不是同一部分。

低 bit 一定更快吗？不一定。硬件是否有量化计算内核、反量化开销、模型大小、并发、prefill/decode 带宽瓶颈都有关。必须测量而不是只比较文件大小。

## 五、.pth、safetensors、GGUF 是文件而不是模型架构

PyTorch .pth 通常是参数字典或检查点；safetensors 是张量序列化格式；GGUF 是常用于 llama.cpp 等推理生态的权重和元数据容器。格式转换必须让目标引擎理解该模型结构、权重命名、tokenizer、RoPE 配置与模板。GGUF 本身没有固定某一种量化类型，不是每个 GGUF 都是4bit。

MiniMind 的已有转换与兼容脚本以 [固定提交仓库](https://github.com/jingyaogong/minimind/tree/6c774d858ac7069e89c45c9968420438df8d0bb8) 为准；先查 `git ls-files | grep -Ei 'convert|gguf|quant'`。不能简单地把后缀从 .pth 改成 .gguf 就交给推理引擎。

如果使用其他工具，检查其实际支持架构和量化格式，参考 [llama.cpp 项目文档](https://github.com/ggml-org/llama.cpp)。不同版本命令参数可能更新，不要随意照搬旧教程的命令。

## 六、部署之前的量化评估方案

建立同一基础模型参考：
1. 原 FP32/BF16 模型用固定 tokenizer、模板与贪心生成。
2. 以同一 tokenizer、配置和验证输入运行转换后的高精度模型，确保转换本身正确。
3. 再测试 int8、int4 的量化变体，各自保存新文件。核对文件 hash、大小。
4. 比较验证集 NLL/PPL（推理引擎若能提供所需概率）、任务准确率、第一 token 时间、decode tokens/s、峰值显存与输出格式。上下文长度和硬件一致。

可以保存如下实验表，填写实测：
| 模型 | 文件大小 | 峰值显存 | TTFT | tokens/s | 质量 |
|---|---|---|---|---|---|
| BF16 reference | 待测 | 待测 | 待测 | 待测 | 待测 |
| INT8 | 待测 | 待测 | 待测 | 待测 | 待测 |
| INT4 | 待测 | 待测 | 待测 | 待测 | 待测 |

不应在未经验证时覆盖原模型。模型能被成功加载，仍需对转换后词表、模板以及生成结果进行回归验证。

## 七、复习

1. 8B 参数 INT4 理想权重字节数？8×10^9×0.5=4×10^9 字节（约3.73GiB），不含元数据。
2. 为什么 QLoRA 与部署量化不同？QLoRA 是训练适配器时针对底座的低精度存储及计算策略；部署量化关注推理体积、速度和质量。
3. 量化是训练参数还是存储编码？基本部署量化多是对已有参数重新编码与近似；QAT 等可以在训练时模拟误差。
4. 模型文件10GB，运行显存一定10GB吗？不一定，KV cache、临时激活、CPU/GPU offloading、内核和 allocator 都有影响。

下一课：理解 Ollama 如何配合兼容模型格式、模板和 API 完成本地推理。

---

[全系列目录](/blog/minimind/course-guide) · [上一课：第 59 课](/blog/minimind/lesson-fifty-nine) · [下一课：第 61 课](/blog/minimind/lesson-sixty-one)
