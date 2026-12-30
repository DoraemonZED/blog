---
title: "第 63 课：综合实战：量化、API 服务部署与最终验收"
date: "2026-12-30"
updatedAt: "2026-12-30T03:37:21Z"
author: "Admin"
summary: "MiniMind 大模型训练系列第 63 课 · 推理与部署：综合实战：量化、API 服务部署与最终验收。涵盖原理、源码或代码实践及知识检查。"
tags: "MiniMind,大模型训练,PyTorch,推理与部署"
---

# 第 63 课：综合实战：量化、API 服务部署与最终验收

**第七阶段：推理与部署 · 63/63**

## 本课目标

将权重、配置、分词器、推理服务和可复现评估串起来。

> 本课源码解析基于课程使用的 MiniMind 固定提交 6c774d858ac7；上游版本会变化，运行前先检查 git rev-parse HEAD 与脚本参数。原理示例和练习不代表已在你的电脑上完成训练。

现在有一份可以回答问题的权重。把 16 位权重压成 4 位，磁盘会小多少？输出会变多少？程序能通过 API 返回一句话以后，怎样确认它用的是自己刚验证过的模型？这一课把数值误差、文件格式和服务验收接在一起。

## 先量化一行权重

取四个数 $w=[-1.4,-0.3,0.2,1.0]$。为了手算方便，用对称整数范围 $[-7,7]$，留一个 4 位编码不用。把绝对值最大的权重映射到 7，刻度 $s=1.4/7=0.2$。编码要先除以刻度、四舍五入、裁剪到范围内，解码再乘回刻度。

$$
q_i=\operatorname{clip}(\operatorname{round}(w_i/s),-7,7),\qquad \tilde w_i=sq_i.
$$

负数刚好在半格时，舍入规则会影响答案。本例约定半格向远离零的方向取整，因此 −0.3 对应 −2。重建得到 $[-1.4,-0.4,0.2,1.0]$。没有截断时，每个数的绝对误差至多半个刻度。若一整组权重都是零，可约定刻度为 1，全部编码为零。

![对称量化　·　刻度为 0.2，半格远离零取整。浮点权重 −0.3，除以 0.2，取整为 −2，重建为 −0.4](./expanded-46.svg)

*图：刻度供同一组共享。可以把它理解为每个整数代表的实际数值间距。单个异常大值会把整组的刻度拉宽。*

## 权重误差怎样影响一个输出

令输入 $x=[1,2,-1,0.5]$，原始点积为 −1.7，量化后为 −1.9。第二个权重少了 0.1，输入的第二个分量为 2，刚好把差异放大到 0.2。对任意一行，只要没有裁剪，就有

$$
|\tilde w^\mathsf T x-w^\mathsf T x|\le \sum_i|\tilde w_i-w_i||x_i|\le\frac{s}{2}\sum_i|x_i|.
$$

把这个上界和实际误差区分开。不同项的误差有时会抵消。更有用的测试是在代表性输入上比较层输出、最后一行分数和关键任务的正确率。若最高两个候选本来就很接近，细小的扰动也可能改变下一个词元。

```python
from decimal import Decimal as D, ROUND_HALF_UP

w = list(map(D, ["-1.4", "-0.3", "0.2", "1.0"]))
x = list(map(D, ["1", "2", "-1", "0.5"]))
s = max(map(abs, w)) / 7 or D(1)
q = [max(-7, min(7, int((v/s).to_integral_value(
     rounding=ROUND_HALF_UP)))) for v in w]
restored = [s*i for i in q]
def dot(a, b):
    return sum(u*v for u, v in zip(a, b))
error = abs(dot(restored, x) - dot(w, x))
assert q == [-7, -2, 1, 5]
assert error == D("0.2")
assert error <= s * sum(map(abs, x)) / 2
print(s, q, restored, error)
```

这里特意用标准库 `Decimal` 保持十进制半格。程序演示数值变化，整数仍然存放在 Python 对象里。真正的低位权重需要按格式打包，并由匹配的算子读取。若先全部还原成高精度矩阵再计算，运行时内存与时延可能没有改善。

## 给 3000 万参数的模型算容量

沿用第 19 课教学配置的 30,025,216 个参数。假设每 64 个数共用一个 16 位刻度，分组整齐，全部权重都参与量化。平均每个权重消耗 $4+16/64=4.25$ 位。下面统一用 $1\,\mathrm{MiB}=2^{20}$ 字节。

 | 存储口径 | 计算 | 理论大小 |
| --- | --- | --- |
 | FP16 | 参数量 × 2 字节 | 57.27 MiB |
 | 只看 4 位编码 | 参数量 ÷ 2 字节 | 14.32 MiB |
 | 另加分组刻度 | 参数量 × 4.25 ÷ 8 字节 | 15.21 MiB |

实际文件还可能保存零点、填充、词表和未量化层。权重、激活和 KV 缓存分别选择精度。若服务主要被长上下文的缓存占满，只压缩权重仍可能装不下目标并发。

## 把模型接到本地请求上

固定提交的 `scripts/serve_openai_api.py` 提供 `/v1/chat/completions`。先读 `init_model`，原生路径用配置建模并严格加载检查点。另一条路径交给 Transformers 加载。脚本没有把上面自定义的四位整数列表还原成可运行模型的逻辑。先用已验证的原精度权重建立对照，再交给明确支持目标格式的后端验证量化版。

准备本地实验时只使用可信的本地模型。项目脚本末尾的监听地址为 `0.0.0.0`，在自己的实验副本中改用 `127.0.0.1` 后再启动，端口沿用 8998。若从 `scripts` 目录按默认的原生权重规则加载 512 维八层模型，先确认 `../out/full_sft_512.pth` 与配置匹配。

```bash
python serve_openai_api.py --load_from ../model --hidden_size 512 \
  --num_hidden_layers 8 --weight full_sft --device cpu
```

在另一个终端运行下列客户端，先关掉流式传输。用确定性问题验证消息结构、响应字段和中止条件。请求里的 `model` 字符串并不能证明服务加载了哪一份权重，仍要核对服务端的启动记录。

```python
import json
from urllib.request import Request, urlopen
payload = {"model": "minimind", "stream": False,
           "temperature": 0, "max_tokens": 32,
           "messages": [{"role": "user", "content": "只写出 3 加 4 的结果"}]}
req = Request("http://127.0.0.1:8998/v1/chat/completions",
              data=json.dumps(payload).encode(),
              headers={"Content-Type": "application/json"})
with urlopen(req, timeout=60) as r:
    answer = json.load(r)["choices"][0]["message"]
assert answer["role"] == "assistant"
print(answer["content"])
```

## 最后一次对照实验

准备一小组固定问题，覆盖数字、中文标点、长输入、结构化输出和提前终止。记录权重版本、量化方式、提示编号、解码参数、峰值内存、首词等待时间和任务结果。原精度与量化版使用相同测试条件，先排除模板和分词差异，再追究精度问题。若只有客户端而没有目标服务，就只报告数值实验。

## 练习与解答

### 把组长从 64 改为 32 会发生什么？

每个权重分摊的刻度由 0.25 位增至 0.5 位，平均 4.5 位。更短的分组可能把离群值隔开，提高局部精度。实际收益要用同一批输入检查。

### API 成功返回 200，答案却多出一遍提示，应该撤回量化版吗？

先看模板是否重复包裹、生成返回值是否切掉前缀、客户端是否又拼接输入。若原精度版本也复现，优先修复共有的调用路径。只在相同输入编号下出现差异时再定位权重或算子。

### 作为结课作品，怎样证明从训练到服务指向同一份成果？

将训练配置、检查点标识、转换参数、分词器版本和启动命令关联到一次实验。对同一个短提示保存原模型与服务的输出。即使部署失败，也可指出最后一个验证通过的环节和下一次要测的具体条件。

## 补充实验与检查

最终交付记录包括 git commit、模型配置、tokenizer hash、训练数据与验证数据版本、模型文件 hash、推理后端及参数、启动命令、固定验收样例与结果。先在本机回环地址测试，不默认开放到互联网；确认超时、上下文上限、请求大小等约束。


## 源码与延伸阅读

项目链接固定到同一次提交。文中的演算和练习为教学示例，运行条件见各代码块。

- [scripts/serve_openai_api.py](https://github.com/jingyaogong/minimind/blob/6c774d858ac7069e89c45c9968420438df8d0bb8/scripts/serve_openai_api.py)

- [GPTQ 的训练后量化方法](https://arxiv.org/abs/2210.17323)

- [vLLM 量化方案与硬件支持](https://docs.vllm.ai/en/stable/features/quantization/)

---

[全系列目录](/blog/minimind/course-guide) · [上一课：第 62 课](/blog/minimind/lesson-sixty-two)
