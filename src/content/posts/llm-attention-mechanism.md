---
title: "LLM 注意力机制与架构演进"
description: "从 KV Cache 的内存墙出发，按压缩对象梳理 MHA/MQA/GQA/MLA、SWA/DSA、线性注意力、DeepSeek-V4/V4.1-Flash 与推理系统优化，并用四把尺子解释每项技术的代价。"
publishedAt: "2026-08-22"
updatedAt: "2026-12-19"
category: "学习笔记"
tags:
  - LLM
  - Transformer
  - Attention
  - KV Cache
  - 推理优化
draft: false
---

Llama-2 7B 在 128K 上下文下，单是 KV Cache 就要 64 GB，比它约 13 GB 的 FP16 权重还大。到 2026 年，DeepSeek-V4-Flash 在 1M 上下文下把单 token 推理 FLOPs 和 KV Cache 压到 DeepSeek-V3.2 的 10% 和 7%，V4.1-Flash 又把全局 KV 压到每 token 890 字节。注意力机制的许多设计，都在这笔越来越贵的账上做取舍。

## 材料与口径

- 本地 `paper/` 目录里的六份技术报告：DeepSeek-V2、DeepSeek-V3.2、DeepSeek-V4、DeepSeek-V4.1-Flash、GLM-5、MiniMax-M4。
- 原始论文：MHA、GQA、MLA、SWA、FlashAttention、PagedAttention、Mamba、Gated DeltaNet、KDA、KIVI、KVQuant、TurboQuant、H₂O、StreamingLLM、SnapKV、PyramidKV、Ring Attention、DistServe、Mooncake、Preble 等，按首次出现顺序编号 [1]–[61]。
- 在线书籍《大模型原理与架构》（LLM Internals）[61]：四把尺子、软查表、softmax 稀释和“每生成一个 token 读多少字节”的讲法参考了该书。
- 官方与公开资料：LMSYS Unified Radix Cache 与 DeepSeek-V4 Day-0 博客 [57][58]，Gemma 2/3/4 报告 [54][55][56]，Qwen4 发布博客与模型页 [47][59]，Kimi K3 API 文档 [48]，DeepSeek API 价格公告 [60]。
- 没有复现论文实验。加速比、显存数字都取自论文或官方报告；硬件 roofline 算例为简化量级估算。Qwen4-35B-A3B 尚无官方完整技术报告，其架构与部署数据部分来自第三方 H100 部署分析 [46]，正文会注明。

## 从文本到注意力

### 三条路线与因果掩码

2017 年的 Transformer 是 Encoder-Decoder 结构：Encoder 用双向注意力看完整输入，Decoder 用因果掩码遮住未来 token 做自回归 [1]。后续演化出三条路线：Encoder-Only 的 BERT 擅长理解与分类，Encoder-Decoder 的 T5/BART 适合翻译摘要，Decoder-Only 的 GPT、Llama、DeepSeek、Qwen、GLM 成为当前大语言模型的主流 [2]。

Decoder-Only 把输入输出拼成一个长序列，训练时一次并行计算所有位置，用因果掩码控制可见范围。因果掩码是一个上三角为 $-\infty$、下三角为 0 的矩阵，第 $i$ 个 token 只能看到 $j \le i$ 的位置；softmax 遇到 $-\infty$ 会把对应权重压到 0。推理时仍然逐 token 生成。

![图 1 三条 Transformer 路线的可见范围对比，Decoder-Only 通过下三角因果掩码同时获得训练并行和自回归生成](/img/llm-attention-mechanism/fig-01.svg)

### 一个 Pre-Norm Block

一个 Transformer Block 的数据流是：输入表示先过 RMSNorm，再进 Self-Attention，残差相加；再过 RMSNorm 和 FFN，再残差相加。现代大模型大多采用 Pre-Norm，残差走恒等路径，训练更稳定 [8]。FFN 在现代 LLM 里通常使用 SwiGLU [10]。

层数随模型规模增加：LLaMA-2 7B 是 32 层，DeepSeek-V3 是 61 层，DeepSeek-V4-Flash 是 43 层，V4-Pro 是 61 层 [42]。

![图 2 一个 Pre-Norm Transformer Block 的数据流，RMSNorm、Attention、FFN 和两条残差路径依次连接](/img/llm-attention-mechanism/fig-02.svg)

### 文本、Token 与嵌入

模型不认识文字。入口先做 BPE 分词，把文本切成子词 token；常见词表规模在 3 万到 25 万之间，Llama 3 约 12.8 万，Qwen 约 15 万，Gemma 约 25.6 万，DeepSeek-V4 仍沿用 128K 词表 [42]。每个 token 对应一个整数 ID，嵌入层是一张可学习的查找表，行数是词表大小，列数是 $d_{\text{model}}$。给定 ID 就取对应行作为初始向量。

嵌入矩阵的大小是词表大小乘以 $d_{\text{model}}$ 再乘每元素字节数。128000 × 4096 × 2 bytes 约 1 GB（FP16）。嵌入层和输出头是否共享权重因模型而异：Gemma 等模型共享，Llama、Qwen 等并不共享，省掉的是可选的参数量。

![图 3 文本先经 Tokenizer 切成 token，再按 ID 从嵌入矩阵取行，最后加上位置编码送入 Transformer](/img/llm-attention-mechanism/fig-03.svg)

### Q/K/V：一张可微的软查表

每个 token 的隐状态会投影成 Query、Key、Value 三个向量。当前 token 用自己的 Q 和所有历史 token 的 K 做点积，softmax 把分数变成权重，再对 V 加权求和：

$$\mathrm{Attention}(Q,K,V)=\mathrm{softmax}\left(\frac{QK^\top}{\sqrt{d_k}}\right)V$$

可以把注意力看成一个可微的软查表：Q 是查询，K 是索引，V 是内容，整个操作可导 [61]。

直接用隐状态做点积时，分数矩阵必然对称，每个位置会把自己排最高。引入不同的 $W_Q$、$W_K$ 后，模型实际学习的是 $W_Q(W_K)^\top$ 与 $W_V W_O$ 这两组乘积，从而把 query 和 key 对齐到合适的子空间 [61]。

除以 $\sqrt{d_k}$ 的原因是点积方差随 $d_k$ 线性增长，标准差约为 $\sqrt{d_k}$。$d_k=128$ 时未缩放分数的标准差约 11，softmax 会接近 one-hot；其雅可比 $a_i(1-a_i)$ 接近 0，梯度几乎消失。缩放保证的是与 head 宽度无关的初始化尺度，并不是精确的单位方差；训练中 Q、K 会漂移，所以实践中还会用 QK-Norm 等方法维持稳定 [61][9]。

长上下文还有一个容易忽略的困难：softmax 稀释。softmax 的权重比只取决于分数差，$w_i \propto e^{\Delta_i}$。当候选数 $N$ 增大时，固定的领先优势会被稀释。一个 token 领先 5 分、其余相同时，它在 $N=512$ 时权重约 22.5%，$N=8K$ 时约 1.8%，$N=128K$ 时约 0.1%。要保持相同的集中度，logit 差距需随 $\ln N$ 增长 [61]。长上下文的难点因此不止 O(N²) 计算，还包括在更多候选里保持选择性。

多头注意力把 $d_{\text{model}}$ 拆成 $h$ 个头，每个头通常 64–128 维，独立做一次注意力，再拼接后经输出投影 $W_O$ 融合 [1]。不同头可以学到不同的关系模式；多头基本不改变参数量级和计算量，只是把一次加权平均换成多个子空间并行加权 [61]。

![图 4 缩放点积注意力的形状变化，Q 与 Kᵀ 相乘得到分数，softmax 归一化后对 V 加权求和](/img/llm-attention-mechanism/fig-04.svg)

## 几个容易被跳过的组件

### 位置编码

Self-Attention 对输入顺序是置换等变的，没有位置信号时分不清谁在前、相隔多远。常见方案有原始 Transformer 的正弦余弦位置编码 [1]、可学习的绝对位置编码、RoPE 旋转位置编码 [3]、NoPE [4] 和面向长上下文外推的 YaRN [5]。

RoPE 通过旋转 Q、K 把相对位置编码进内积，让注意力分数直接依赖相对距离，成为 Llama、Qwen、DeepSeek 等现代模型的主流选择。DeepSeek-V4 的 CSA/HCA 也对最后 64 维使用部分 RoPE，并在核心注意力输出上做反向旋转，以保持相对位置信息 [42]。

![图 5 没有位置编码时两个不同顺序的句子在模型看来是同一组向量；加上位置编码后顺序信息才被注入](/img/llm-attention-mechanism/fig-05.svg)

### 归一化

LayerNorm 对一个 token 的隐藏维度减均值、除标准差，再缩放平移 [6]。RMSNorm 只做均方根缩放，不减均值也没有偏置，计算更省，成为现代 LLM 的常用选择 [7]。归一化放在子层前还是子层后影响深层网络的可训练性，现代模型基本采用 Pre-Norm [8]。QK-Norm 对 Q、K 做归一化，防止注意力 logits 随训练变大而失稳 [9]；DeepSeek-V4 对 Q 和压缩后的 KV 头做逐头 RMSNorm [42]。

![图 6 LayerNorm 与 RMSNorm 的公式对比，以及 Post-Norm 和 Pre-Norm 两种子层组织方式](/img/llm-attention-mechanism/fig-06.svg)

### FFN 与 MoE

每个 token 经过 Attention 后还会独立通过一个 FFN，通常是升维、激活、降维的两层 MLP，中间维度约 4 倍 $d_{\text{model}}$；使用 SwiGLU 时通常取约 8/3 倍以对齐参数量 [10]。常见激活函数包括 GELU [12]、SiLU [13] 和 Swish [14]，现代 LLM 更常用 SwiGLU [10]。FFN 通常占每层参数的大头，可以理解成模型的记忆库。

MoE 把单个 FFN 换成多个专家 FFN 加一个 Router，每个 token 只路由到少数几个专家，计算时只激活一部分参数，但所有专家权重都要存进显存。稀疏门控 MoE 最早由 Shazeer 等人提出 [20]，Switch Transformer 每个 token 只选 1 个专家 [21]，DeepSeekMoE 用细粒度专家加共享专家提升专业化 [22]。DeepSeek-V3 总参数 671B，每 token 激活约 37B，由 1 个共享专家和 256 个路由专家组成，每个 token 选 8 个路由专家。

MoE 省的是计算量，不省权重显存。专家激活是 per-token 的：小 batch 只激活少数专家，大 batch 下大数定律会让多数专家被激活，权重显存和通信压力反而更突出。

![图 7 MoE 的 Router 为每个 token 选择少数几个路由专家，所有专家权重仍要常驻显存](/img/llm-attention-mechanism/fig-07.svg)

### 残差连接

残差连接 $x = x + F(x)$ 给梯度提供恒等通路，是深层网络可训练的基础 [11]。Hyper-Connections 把残差流加宽，学习不同深度之间的连接强度 [23]；mHC 给 HC 的残差映射矩阵加双随机矩阵流形约束，使谱范数不超过 1，并用 Sinkhorn-Knopp 迭代投影，提高多层堆叠时的数值稳定性 [24]。DeepSeek-V4 使用 $n_{hc}=4$、Sinkhorn 迭代 20 次 [42]；V4.1-Flash 把输入混合系数错位一个 block，做成 Single-Pass mHC，并配 Mega-mHC kernel 把激活访存减半 [43]。Kimi 团队的 Attention Residuals 则把固定相加改成对历史层输出的自适应加权 [25]。

## 四把尺子

先别急着记结构，用几把尺子量每个设计，能把“某某模型用了某某注意力”还原成可计算的量 [61]。

| 尺子         | 要回答的问题                    | 在注意力里的落点                       |
| :----------- | :------------------------------ | :------------------------------------- |
| 信息路径长度 | 两个位置之间要经过几步？        | RNN 需 \|m−n\| 步；Attention 只需 1 步 |
| 串行步数     | 哪些步骤不能并行？              | Prefill 并行；Decode 逐 token 串行     |
| 主导项与尺度 | N、d、head_dim 谁大时哪项主导？ | 注意力 O(N²·d)，投影 O(N·d²)           |
| 容量与带宽   | 是装不下还是读不快？            | 长上下文看 KV 容量；Decode 看显存带宽  |

算几笔账：

- KV Cache：LLaMA-2 7B（32 层、32 头、head_dim 128，FP16）每 token 512 KB，128K tokens 就是 64 GB。Llama-3 8B 换成 GQA（8 个 KV 头）后降到 128 KB/token，128K 约 16 GB。
- Decode 算术强度：Llama-3 8B 的 BF16 权重约 16 GB，H100 显存带宽约 3.35 TB/s，读一遍权重约 4.8 ms，对应单请求 decode 的理论上限约 209 tokens/s。每读 2 字节权重只做约 2 次浮点运算，算术强度约 1 FLOP/Byte，远低于 H100 的 roofline 拐点（约 300 FLOPs/Byte）。算术单元大量空闲，瓶颈在显存带宽。这是简化估算，忽略 KV 读取与中间激活 [61]。
- softmax 稀释：领先 5 分的 token，权重从 $N=512$ 的 22.5% 降到 $N=8K$ 的 1.8%、$N=128K$ 的 0.1% [61]。

## 为什么慢：Prefill、Decode 与 KV Cache

### 两个阶段的瓶颈不同

训练和 Prefill 一次并行处理 N 个 token，注意力计算量为 O(N²·d)，主要受算力限制；Decode 每步只处理 1 个 token，但要把整份 KV Cache 从 HBM 读出，主要受显存带宽限制。

| 阶段           | 处理量          | 主要瓶颈 | 关注指标 |
| :------------- | :-------------- | :------- | :------- |
| 训练 / Prefill | 并行 N 个 token | 算力     | TTFT     |
| Decode         | 每步 1 个 token | 显存带宽 | TPOT     |

### KV Cache 的大小

历史 token 的 K、V 只依赖当时的隐状态和固定的投影权重，生成后续 token 时不会改变，所以只需计算一次并缓存。KV Cache 的内存公式是：

$$\text{Memory} = 2 \times L \times H_{kv} \times d_h \times b \times T \times B$$

其中 2 表示 K 和 V 各一份，$L$ 是层数，$H_{kv}$ 是 KV 头数，$d_h$ 是 head_dim，$b$ 是每元素字节数（FP16 为 2），$T$ 是序列长度，$B$ 是并发数。

以 FP16、128K 序列为例：

- LLaMA-2 7B（MHA，32 层、32 KV 头、head_dim 128）：每 token 512 KB，128K 约 64 GB，权重约 13 GB；
- Llama-3 8B（GQA，32 层、8 KV 头）：每 token 128 KB，128K 约 16 GB，权重约 16 GB；
- LLaMA-1 65B（MHA，80 层、64 KV 头）：每 token 2.5 MB，128K 约 320 GB，权重约 130 GB。

这些数字构成了内存墙。长上下文和高并发最容易先撞上的是容量限制，而不是算力限制。

### KV Cache 与 Prefix Cache

KV Cache 复用的是单次请求内的计算结果：Decode 每步读缓存，不重算历史 K、V。请求结束后，这份 KV 通常会被丢弃。

Prefix Cache 复用的是跨请求的存储结果。若 1000 个用户共用同一段 2000 token 的 System Prompt，每秒 1000 个请求就是每秒 200 万 token 的重复 Prefill。第一个请求算完并缓存后，后续请求命中相同前缀就跳过这部分计算 [49][57]。服务端一般不保存对话历史，完整上下文由客户端每次发送；Prefix Cache 缓存的是前缀对应的 K、V 计算结果。

![图 8 KV Cache 在 Prefill 阶段写入，Decode 阶段每一步计算新 token 的 QKV，追加 K/V 并读取全部缓存](/img/llm-attention-mechanism/fig-08.svg)

## 压缩技术先分类

常见的标题会写成“SWA → DSA”“线性注意力 → Mamba → Gated DeltaNet / KDA”，仿佛它们是一条前后代谱系。实际并非如此。SWA 是固定局部窗口，DSA 是内容驱动的 Top-k 检索；Mamba 来自选择性状态空间，Gated DeltaNet / KDA 来自线性注意力与 Delta 规则。只有 Gated DeltaNet 到 KDA 是直接改进关系，Mamba 更像并行家族。

按压缩或替代的对象，可以分成七类，再加一类组合示例：

| 类别           | 动的是什么              | 代表技术                                     |
| :------------- | :---------------------- | :------------------------------------------- |
| A 通道压缩     | 每 token 存多少份 K/V   | MHA、MQA、GQA、MLA                           |
| B 序列压缩     | 每层回看多少 token      | SWA、局部-全局、CSA、HCA                     |
| C 序列稀疏     | 实际参与计算的 KV 条目  | DSA、CSA top-k、MSA2                         |
| D 层间复用     | 层与层之间的重复存储    | CSA2、IndexCache、YOIO                       |
| E 精度压缩     | 每个数字用多少 bit      | FP8、FP4、KIVI、KVQuant                      |
| F 固定状态递推 | 能否不保留线性增长的 KV | Linear Attention、Mamba、Gated DeltaNet、KDA |
| G 运行时淘汰   | 推理时保留哪些 KV 条目  | H₂O、StreamingLLM、SnapKV                    |

B、C、D 经常组合出现：CSA 先做 B 的 token 合并压缩，再做 C 的 Top-k 选择；CSA2 在 CSA 上加入 D 的跨层复用；V4.1 再叠加 E 的 FP4 KV。G 是推理时动态丢弃，和架构级压缩不同。

![图 9 注意力与 KV Cache 压缩技术按压缩对象分成 A 到 G 七类，CSA、CSA2、V4.1 展示 B、C、D、E 的组合方式](/img/llm-attention-mechanism/fig-09.svg)

## 通道压缩：MHA、MQA、GQA 与 MLA

这一组都在压缩每个 token 存多少份 K/V、每份多宽。机制并不相同：MQA/GQA 共享 KV 头，MLA 做低秩联合压缩。

![图 10 MHA、MQA、GQA-8、MLA 的 KV 共享方式与每 token 缓存量对比，MLA 用 576 维潜向量替代完整 K/V](/img/llm-attention-mechanism/fig-10.svg)

### MHA 与 MQA

MHA 每个头有独立的 K、V。LLaMA-2 7B 是 32 层 × 32 头 × 128 维 × 2 × 2 bytes = 512 KB/token，每层每 token 要缓存 64 份向量（32 个 K 加 32 个 V），Decode 每步都要读取全部。

Multi-Query Attention（MQA）让所有查询头共享同一组 K/V [15]。32 个头共享 1 份后 KV Cache 缩小 32 倍，Decode 带宽大幅降低；代价是表征多样性下降，长代码、多步推理、密集文档分析上可能出现精度退化。PaLM、Falcon-7B 等使用过 MQA。

### GQA

GQA 把查询头分成 G 组，组内共享 K/V [16]。32 个查询头分成 8 组，KV Cache 减为 1/4，精度损失通常很小，成为行业标配：Llama 3、Qwen2、Gemma 2、Mistral 等都有采用。训练好的 MHA 模型可以用约 5% 的原始预训练计算量 uptrain 成 GQA，不必从头训练 [16]。

每 token KV 公式为 $2 \times L \times G \times d_h \times b$，G 是 KV 组数；MHA 时 G 等于头数，MQA 时 G 等于 1。G 是手工超参，需要在精度和 KV 体积之间按模型规模与硬件调参。

### MLA

MHA、MQA、GQA 都在问“存多少份 K/V”。MLA 换了个问题：能不能不存完整的 K 和 V，只存一个更紧凑的表示 [17]。

MLA 先把隐状态降到低维潜向量 $c_t^{KV} = W_{DKV} h_t$（DeepSeek-V2 中 $d_c=512$），推理时只缓存潜向量加解耦的 RoPE key（$d_h^R=64$），每 token 每层缓存 576 个元素。K、V 通过上投影矩阵 $W_{UK}$、$W_{UV}$ 重建；Q 也做低秩压缩。推理时可以把 $W_{UK}$ 离线吸收进 Q 的投影、$W_{UV}$ 吸收进输出投影，直接在压缩空间做点积，数据搬运量接近 MQA，表达能力却接近 MHA [17]。

DeepSeek-V2 报告 MLA 的 KV Cache 仅相当于 GQA 的 2.25 组（576 个元素对每组 128 维 K+V = 256 个元素），相对 DeepSeek 67B（GQA）把 KV Cache 缩小 93.3%，最高生成吞吐提升 5.76× [17]。DeepSeek-V3 有 61 层，每层 576 维，FP16 下约 70 KB/token。

引用 93.3% 时要带上基线。如果和同架构 MHA 假设对比，每层 MHA 是 128 头 × 128 维 × 2 = 32768 维，576/32768 约 1.8%，约缩小 98%。

MLA 也不是无条件优于 GQA。GLM-5 团队发现在 Muon 优化器下，576 维 MLA 在部分基准上落后于 GQA-8：BBH 48.9 对 53.3，HumanEval 33.5 对 38.5。他们通过 Muon Split 按头拆分投影矩阵做正交化，并用 MLA-256（head_dim 192→256、头数减少 1/3）弥补差距 [44]。注意力和优化器、硬件的 roofline 需要一起看。

![图 11 DeepSeek-V2 论文的 MLA 结构，K/V 被联合压缩成潜向量，推理时只缓存潜向量和 RoPE key](/img/llm-attention-mechanism/fig-11.png)

![图 12 DeepSeekMoE 与 MLA 的结构示意，带斜线的张量是推理时需要缓存的部分](/img/llm-attention-mechanism/fig-12.png)

## 序列维度：局部窗口、稀疏检索与压缩

![图 13 四种序列维度注意力模式，Full 看全部历史，SWA 只看最近窗口，Local+Global 保留全局 token，DSA 用索引器和 Top-k 做稀疏选择](/img/llm-attention-mechanism/fig-13.svg)

### SWA 与局部-全局交替

滑动窗口注意力让每层只关注最近 w 个 token（Mistral 7B 中 w=4096）[18]；Longformer 探索过局部窗口加全局 token [19]。计算量从 O(N²) 降到 O(N×w)，KV Cache 有固定上限。Mistral 7B 用 32 层堆叠，信息理论上可以跨约 131K token 传播（4K×32）[18]。单层看不到窗口外，长距离精确检索能力受限。

![图 14 Mistral 7B 论文的滑动窗口注意力示意，每层只关注最近固定数量的 token](/img/llm-attention-mechanism/fig-14.png)

局部与全局交替是另一种做法：Gemma 2 每隔一层放一个全局层，比例 1:1 [54]；Gemma 3 每 6 层中放 1 个全局层，比例 5:1 [55]；Gemma 4 31B 的局部窗口为 1024，局部滑窗与全局注意力交替，最后一层固定为全局，支持 256K 上下文，官方模型卡没有给出固定比例 [56]。

### DSA：按内容挑 token

DeepSeek Sparse Attention 由闪电索引器和细粒度 token 选择两部分组成 [41]。闪电索引器为每个 query token 计算它与历史 token 的索引分数：

$$I_{t,s} = \sum_j w_{t,j}^I \cdot \mathrm{ReLU}(q_{t,j}^I \cdot k_s^I)$$

索引器头数少、维度低、可用 FP8 实现；然后只保留 Top-k 分数对应的 KV 条目（DeepSeek-V3.2 中 k=2048）做核心注意力，并实例化在 MLA 的 MQA 模式上 [41]。

训练分两阶段：先用 1000 步、每步 16 条 128K 序列（约 2.1B tokens）做 Dense Warm-up，冻结主模型只训练索引器，用 KL 散度对齐主注意力分布；再放开全部参数，用 15000 步、每步 480 条 128K 序列（约 943.7B tokens）做 Sparse Training [41]。

核心注意力的复杂度从 O(L²) 降到 O(L·k)，但索引器本身仍然是 O(L²)，只是头数少、FP8 实现、开销远小于原来的 MLA 注意力 [41]。DSA 与 V3.1-Terminus 在标准基准和人类偏好评测上基本持平，长上下文 AA-LCR 高 4 分，DeepSeek API 价格下降 50% 以上 [41][60]。

稀疏注意力主要减少读取和核心计算，未被选中的 KV 仍然占显存；被跳过的 N² 计算没有消失，而是搬到了更便宜的索引器支路 [61]。当 batch 与 context 的乘积不够大时，注意力读取相对权重读取仍可能很小，稀疏化的收益要在真实负载上量 [61]。

![图 15 DeepSeek-V3.2 论文的 DSA 结构，绿色部分是相对 MLA 新增的 Lightning Indexer 和 Top-k Selector](/img/llm-attention-mechanism/fig-15.png)

### CSA 与 HCA

DeepSeek-V4 把压缩和稀疏组合成两条注意力路径：CSA 先把每 m 个 token 的 KV 压缩成 1 个条目，再做 DSA 的 Top-k 选择；HCA 用更大的压缩率 m'=128，压缩后直接做稠密注意力。两者还各自带一个最近 128 个原始 token 的滑动窗口分支，以及 attention sink logits、Q/K RMSNorm 和部分 RoPE [42]。具体配置和效果在后面的 DeepSeek-V4 小节展开。

## 固定状态：线性注意力、Mamba 与 KDA

这一类不压缩已有的 KV Cache，而是换一种不保留线性增长 KV 的记忆形式：用固定大小的状态做递推。线性注意力来自核方法，Mamba 来自选择性状态空间，Gated DeltaNet 和 KDA 来自线性注意力与 Delta 规则，它们不是一条直系演化链。

### 线性注意力与 Mamba

线性注意力用核函数 $\phi(\cdot)$ 替换 softmax，把注意力改写成 $\phi(Q)(\phi(K)^\top V)$：先算 $S = \phi(K)^\top V$ 这个固定大小的状态，新 query 到来时只需计算 $\phi(q)^\top S$ [32]。复杂度从 O(N²) 降到 O(N)，状态大小不随序列长度增长。

Mamba 让状态转移参数随输入变化，打破线性时不变系统的限制，并设计硬件感知的并行扫描算法 [29]。论文报告推理吞吐比 Transformer 高 5×，序列长度线性扩展，可处理百万级序列；Mamba-3B 匹配同尺寸 Transformer 并媲美 2 倍尺寸模型 [29]。

![图 16 Mamba 在部分合成检索任务上可以外推到远超训练长度的序列，来源是 Mamba 论文](/img/llm-attention-mechanism/fig-16.png)

### Gated DeltaNet 与 KDA

Gated DeltaNet 用 Delta 规则更新记忆，只修正当前输入与记忆预测之间的误差，并加入门控控制保留与遗忘 [30]。Kimi Linear 的 KDA 在此基础上引入更细粒度的门控，设计 chunkwise 并行算法和专门的 Diagonal-Plus-Low-Rank 转移矩阵变体，使用 KDA 与 MLA 3:1 的逐层混合架构，总参数 48B、激活 3B [31]。

Kimi Linear 报告最高减少 75% KV Cache，1M 上下文下最高 6× 解码吞吐，并在相同训练配方下超过全 MLA [31]。Kimi-K3（2026）也采用 KDA 混合线性注意力，官方 API 文档标注规模为 2.8 万亿参数 [48]。

线性注意力的边界来自容量。固定状态矩阵的秩受 head_dim 限制，门控只能改变遗忘和写入方式，绕不过秩上限，精确拷贝和超长程检索会最先失效 [61]。即使与全注意力混合，GLM-5 的消融也显示 GDN/SimpleGDN 在长上下文检索上仍有明显精度缺口 [44]。另外，没有 KV Cache 不等于零成本：Kimi Linear 3:1 混合把 KV Cache 降约 75%（32 层中约 8 层保留 KV），24 个线性层每请求仍有固定的状态开销，约 25 MB 量级 [61][31]。

![图 17 Gated DeltaNet 的 Delta Rule 状态更新机制，来源是 Gated Delta Networks 论文](/img/llm-attention-mechanism/fig-17.png)

## 2026 年的几个典型模型

纯线性模型有容量上限：固定隐状态面对精确拷贝和超长程检索会溢出；纯全注意力模型在长上下文下内存暴涨。2026 年的前沿模型基本都在层与层之间分配不同的记忆和检索职责。

大模型架构画廊里的混合方式多样：

|                                                                                                |                                                                                              |
| :--------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------- |
| ![图 18 模型架构画廊中的一种注意力与状态空间混合结构](/img/llm-attention-mechanism/fig-18.png) | ![图 19 模型架构画廊中的另一种局部与全局注意力组合](/img/llm-attention-mechanism/fig-19.png) |
| ![图 20 模型架构画廊中的线性注意力与全注意力混合结构](/img/llm-attention-mechanism/fig-20.png) | ![图 21 模型架构画廊中的稀疏注意力结构](/img/llm-attention-mechanism/fig-21.png)             |
| ![图 22 模型架构画廊中的混合层结构](/img/llm-attention-mechanism/fig-22.png)                   | ![图 23 模型架构画廊中的另一种混合架构](/img/llm-attention-mechanism/fig-23.png)             |
| ![图 24 模型架构画廊中的注意力与状态混合方案](/img/llm-attention-mechanism/fig-24.png)         | ![图 25 模型架构画廊中的混合架构示例](/img/llm-attention-mechanism/fig-25.png)               |

### DeepSeek-V4：CSA + HCA

V4 要解决的是 1M 上下文下的计算量和 KV 存储。V3.2 的 DSA 已经把核心注意力降到 O(L·k)，但索引器仍是 O(L²)，KV Cache 仍随 token 数线性增长，单 token 推理 FLOPs 也随上下文增长 [41][42]。

V4 提出 CSA 与 HCA 的混合注意力 [42]：

- CSA 的 token 级压缩器把每 m 个原始 token 的 KV 压成 1 个条目。它同时计算两组候选和压缩权重，相邻压缩条目共享重叠的 2m 个源条目，经 row-wise softmax 加权求和，把序列长度压缩到 1/m（V4-Flash 中 m=4）。
- CSA 用 Lightning Indexer 对压缩后的 KV 条目打分，选 Top-k（V4-Flash k=512，V4-Pro k=1024）。索引对象从所有 token 变成所有压缩块，索引与核心注意力的规模都下降。
- 每个压缩 KV 条目同时充当 Key 和 Value，所有查询头共享；输出侧用 grouped output projection 降低大 $c \cdot n_h$ 的投影开销。Q 和压缩 KV 头做 RMSNorm，最后 64 维施加部分 RoPE，并在输出上做反向旋转以保留相对距离。
- HCA 同样做 KV 压缩，压缩率 m'=128，不做重叠压缩，压缩后直接做稠密注意力；同样带共享 KV 的 MQA、分组输出投影和滑动窗口分支。
- 前两层：V4-Flash 是纯 SWA，V4-Pro 是 HCA；之后 CSA 与 HCA 交错排列。
- 精度方面：RoPE 维度用 BF16，其余 KV 维度用 FP8，相对纯 BF16 KV 缩小约一半；Lightning Indexer 的 QK 用 FP4（QAT），路由专家权重也用 FP4 [42]。

V4-Flash 是 43 层、hidden 4096、284B 总参数、13B 激活；V4-Pro 是 61 层、hidden 7168、1.6T 总参数、49B 激活 [42]。1M 上下文下，相对 DeepSeek-V3.2，V4-Pro 的单 token FLOPs 为 27%、KV Cache 为 10%；V4-Flash 为 10% 和 7% [42]。以 BF16 GQA-8 为基线，V4 系列在 1M 上下文下的 KV Cache 可降到约 2% [42]。

V4 还要处理异构 KV Cache：CSA/HCA 的压缩 KV、未压缩尾块、SWA KV、索引器 KV 尺寸和更新规则都不同，传统 PagedAttention 的假设被打破。V4 用 state cache 单独管理 SWA 与未压缩尾块，按 $\mathrm{lcm}(m,m')$ 对齐块大小，并在磁盘 KV 上提供 Full SWA Caching、Periodic Checkpointing、Zero SWA Caching 三种策略 [42]。

### DeepSeek-V4.1-Flash：CED、CSA2 与 FP4 KV

Agent 类工作负载越来越输入重，prefill 仍然昂贵；V4 的全局 KV 占 HBM，persistent KV 占 SSD；V4 的 SWA KV 约占持久化 KV 的一半，但复用窗口只有会话内的分钟级，精确恢复需要回放 $L \times n_{win}$ 个 token [43]。V4.1-Flash 从架构、精度、部署三层继续压缩。

Causal Encoder-Decoder（CED）把 40 层分成 20 层 causal encoder 和 20 层 decoder。decoder 的全局 KV 不再由本层隐状态生成，而是直接从 encoder 最后一层的隐状态投影得到：$C_l = H_{L/2}W_l^{KV}$，$Z_l = H_{L/2}W_l^Z$（$l > L/2$）。prefill 时全局 KV 只需计算前一半层，复杂度从 O(NL) 降到约 O(NL/2)；decoder 的局部 SWA 仍用有界回放处理。这个设计让 prefill 每 token 激活 8B，decode 激活 16B [43]。

CSA2 不再用 HCA，只用压缩稀疏注意力，并引入三种静态模式 [43]：

| 模式    | 本层计算                                        | 复用内容           |
| :------ | :---------------------------------------------- | :----------------- |
| Full    | 算 main KV、indexer K 和 Indexer Q，做索引      | 无                 |
| Reindex | 复用 main KV 和 indexer K，只算自己的 indexer Q | main KV、indexer K |
| Reuse   | 直接复用最近的 main KV 和 Top-K 索引            | 全部复用           |

所有层仍计算自己的 Q 和 SWA KV。encoder 的 18 个 CSA2 层用 m=2，分 3 组，每组 1 层 Full 加 5 层 Reuse；decoder 的 20 个 CSA2 层用 m=1，分 5 组，第一组 1 层 Full 加 3 层 Reuse，其余 4 组各 1 层 Reindex 加 3 层 Reuse。所有 CSA2 层 top-k=512 [43]。

CSA2 还简化了压缩器：去掉 CSA 的重叠压缩和绝对位置嵌入，indexer K 直接由 main KV 投影。decoder 用 Hierarchical Sparse Indexer，第一个 Full Mode 层对全上下文打分，按块选最多 2048 个块、每块 8 个位置，构成最多 16384 个候选位置，后续 Reindex 层只在候选池里重新打分并选 Top-512；后续层每 query 的索引计算量对上下文长度是常数，第一个 Full 层仍要扫全上下文 [43]。

FP4 主 KV 使用 E2M1 数据加每 16 通道一个 E4M3 scale，通过 QAT 训练，在 RoPE 之后量化；主 KV 用 FP4，SWA KV 保留 FP8。相对 V4 的 FP8 主 KV 再省约一半存储。全局 KV 为 890 bytes/token，约为 V4-Flash 的 1/4 [43]。

部署侧用 SWA Bounded Replay：精确恢复 L 层 SWA KV 需要回放 $L \times n_{win}$ 个 token，V4.1 只回放最近 128 个 token 并截断 SWA 窗口，接受近似状态。编码器侧前缀命中的全局 KV 直接复用，缺失的 SWA KV 回放最后 $n_{win}$ 个 token；解码器侧 prefill 先让编码器处理全 prompt，再用最后 $n_{win}$ 个 token 回放得到 decoder SWA KV。SWA KV 不再持久化，放在每台机器 10% host DRAM 的分布式内存池中，分钟级 TTL；全局 KV 仍持久化，保留至少 72 小时。persistent KV 因此降到 V4-Flash 的约 1/8 [43]。

其他配套包括 Single-Pass mHC、196B 参数的 Engram conditional memory 模块、DSpark 投机解码和 EPD 分离。V4.1-Flash 在 45T 多模态 tokens 上预训练，从 64K 序列直接训练稀疏注意力，34T tokens 时扩展到 1M [43]。

| 指标      | DeepSeek-V4-Flash        | DeepSeek-V4.1-Flash                                  |
| :-------- | :----------------------- | :--------------------------------------------------- |
| 结构      | 43 层单一 stack          | 40 层，20 encoder + 20 decoder                       |
| 参数      | 284B / 13B 激活          | 552B backbone + 196B Engram，prefill 8B / decode 16B |
| 注意力    | CSA(m=4)+HCA(m'=128)+SWA | 纯 CSA2，m=2/1，SWA Bounded Replay                   |
| KV 精度   | RoPE 维 BF16，其余 FP8   | 主 KV FP4，SWA KV FP8                                |
| 全局 KV   | 约 4 倍 V4.1             | 890 bytes/token                                      |
| 持久化 KV | 包含 SWA KV              | 约 1/8 V4-Flash                                      |

V4.1 的代价是近似：SWA 有界回放和层次索引都可能在未测试边界下退化，报告自己提示了长上下文稀疏检索和状态恢复边界的风险 [43]。

![图 26 DeepSeek-V4 与 V4.1-Flash 的关键架构与压缩策略对比，V4 用 CSA+HCA，V4.1 用 CED+CSA2+FP4 KV 和 SWA 有界回放](/img/llm-attention-mechanism/fig-26.svg)

### GLM-5 的注意力消融

GLM-5 扩展到 256 个专家、80 层，总参数 744B、每 token 激活 40B。它使用 MLA，但发现 576 维 MLA 在 Muon 下不如 GQA-8，于是提出 Muon Split 与 MLA-256 [44]。

DSA 的适配成本不高：从 mid-training 后的 base model 出发，1000 步 warm-up 后做 20B token 稀疏适配，长上下文基准就接近原 MLA 模型（MV-NIAH-128k 95.5→97.0，SQuAD-128k 79.7→86.0，HotpotQA-128k 66.3→63.0）[44]。

GLM-9B 上的 continual-train 对比（190B tokens、64K）给出了更直接的对照 [44]：

| 方法             | RULER@64K | RULER@128K |
| :--------------- | :-------- | :--------- |
| Full Attention   | 85.35     | 75.28      |
| SWA 固定交替     | 65.94     | 44.93      |
| SWA 搜索式层选择 | 83.72     | 69.59      |
| GDN              | 76.76     | 64.00      |
| SimpleGDN        | 81.76     | 67.03      |

固定交替 SWA 在 128K 上掉 30.35 分，搜索式 SWA 和 GDN 也仍存在信息丢弃。GLM-4.7-Flash 上的 DSA 实验则显示，warm-up-only 在 128K 从 79.21 降到 71.35，150B token 联合训练后回到 78.86，只低 0.35 分，16K/32K/64K 分别提升 0.86/0.49/1.72 [44]。

### MiniMax-M4 的 MSA2

MiniMax-M4 是 2.74T 总参数、66B 激活、1M 上下文的多模态 MoE [45]。MSA2 做了四项改动：128 个 query 头共享 1 个 KV 头，Value 只取 192 个非旋转维度；块稀疏采用 $B_k=16$、$k=128$ 块，保持 2048 token 预算但选择粒度更细；索引器有 16 个 query 头、1 个 key 头，key 序列做 4 倍压缩；Indexer Lookahead 提前 2 层计算块选择，与 MoE 通信和 SSD/host KV 预取重叠 [45]。MFlashKV 支持把 KV Cache 直接 offload 到 SSD。

### Qwen4-35B-A3B：线性加稀疏

Qwen 在 2026-12-04 开源 Qwen4-35B-A3B，Apache-2.0 许可，35B 总参数、约 3B 激活，支持文本、图像、视频输入和 1M 上下文 [47][59]。

第三方 H100 部署分析给出的架构信息是：混合注意力把 Gated DeltaNet 线性注意力与稀疏注意力结合，256 个专家的稀疏 MoE，20.5 GB 的 n-gram embedding 表（可放 host 内存，GPU 上语言模型权重约 39.7 GB），内置 MTP 头 [46]。

单卡 H100 NVL 的部署结果 [46]：

- vLLM + MTP 单用户 355 output tokens/s，64 并发下 4,050 tokens/s；
- MTP 在 vLLM、SGLang、TokenSpeed 上提升单用户速度 15–88%，在 llama.cpp 上无效；固定长度负载的高并发下反而可能降低吞吐；
- 单请求 decode 速度在 256K prompt 内保持平坦；
- prefix caching 在共享前缀、64 并发下带来 2.5 倍吞吐提升；
- NVFP4 KV 池容纳的 token 数是 BF16 的 2.1 倍，但 NVFP4 prefill 比 FP8 慢 5–9%。

截至写作时，Qwen4 还没有官方完整技术报告，上述架构细节主要来自公开模型卡、平台信息和第三方部署分析 [46][47][59]，线性层与稀疏层的配比、稀疏选择算法等仍待官方披露。

其他 2026 架构速览：Kimi-K3 使用 KDA 混合线性注意力，官方 API 文档标注 2.8 万亿参数 [48]；GLM-5.3-Flash 混用 mHC、线性注意力、稀疏注意力、MoE 和 MTP，并用索引器与 4× 池化压缩长上下文成本。

![图 27 GLM-5.3-Flash 的架构示意，线性注意力、稀疏注意力、MoE、mHC 与 MTP 层混用，右侧对比了每层 KV Cache 与注意力计算随序列长度的增长](/img/llm-attention-mechanism/fig-27.png)

## 精度与 token 淘汰

### KV 量化

标准 KV Cache 用 FP16，每个元素 2 bytes；量化把它压到 2 到 8 bit。K 和 V 的离群值模式不同：Key 的特定通道容易产生大值，Value 的特定 token 容易产生尖峰。量化轴要匹配离群轴，否则低比特误差会集中到少数离群值上。

| 方法       | 位数 K/V | 内存缩减 | 质量           |
| :--------- | :------- | :------- | :------------- |
| INT8       | 8/8      | 2×       | 通常可忽略     |
| KIVI       | 2/2      | 8×       | 近零损失       |
| KVQuant    | 3/3      | 5×       | PPL < 0.1      |
| TurboQuant | 2.5–3.5  | 4.6–6.4× | 3.5 bit 近无损 |

KIVI 让 Key 按通道量化、Value 按 token 量化，匹配各自的离群轴，无需训练或微调；论文报告峰值内存降低 2.6 倍、批大小乘 4、吞吐提升 2.35 到 3.47 倍 [33]。KVQuant 在 RoPE 前量化 Key，结合非均匀桶和稠密稀疏分解，单卡 A100-80GB 可支持 100 万上下文 [34]。TurboQuant 用随机旋转、最优标量量化器和 1-bit QJL 残差，数据无关、无需校准，3.5 bit 时质量中性，2.5 bit 时只有轻微退化 [35]。

工业模型的精度选择更复杂：DeepSeek-V4 对 RoPE 维度用 BF16、其余 KV 维度用 FP8，Indexer QK 用 FP4 QAT [42]；V4.1-Flash 把主 KV 压到 FP4，但 SWA KV 保留 FP8 [43]；Qwen4 的部署测试显示 NVFP4 KV 池能装 2.1 倍的 BF16 token 数，但 prefill 比 FP8 慢 5–9% [46]。

权重位宽和 KV Cache 位宽是两件事。即使模型权重只有 1 bit，前向算出的 K/V 仍是激活值；KV Cache 大小由层数、KV 头数、head_dim 和序列长度决定。权重低比特化不能替代 KV 量化。

### 运行时 token 淘汰

另一条路是推理时只保留部分 KV 条目。H₂O 保留累计注意力最高的 heavy hitters 和最近窗口，保留 20% 即可，论文报告相对 DeepSpeed Zero-Inference 和 HF Accelerate 最高 29 倍吞吐提升 [36]。StreamingLLM 发现开头 token 是 attention sinks，保留 sinks 加滑动窗口可以稳定运行 400 万 token [38]。SnapKV 在 prefill 阶段用尾部观察窗口选重要 token，16K 输入下生成速度 3.6 倍、内存效率 8.2 倍 [39]。PyramidKV 按层分配不同缓存预算，LongBench 只留 12% 接近全量 [40]。Scissorhands 利用重要性的持续性，KV 压缩 5 倍无损，叠加 4-bit 量化可达 20 倍 [37]。

这些方法都是语义上的有损压缩，省显存和带宽的同时可能损伤长程精确检索。它们和 DSA/CSA 的检索式稀疏也不同：淘汰是永久丢弃，后者每次 query 动态选择。

## 硬件与系统

### FlashAttention

标准注意力会计算完整的 N×N 分数矩阵并物化到 HBM，再读回做 softmax，瓶颈在 HBM 读写访问。FlashAttention 把注意力矩阵切成能放进 SRAM 的 tile，每个分块在 SRAM 内完整算完（Q·Kᵀ、在线 softmax、乘 V），只把最终结果写回 HBM，注意力矩阵不落地 [27]。

FlashAttention-1 在 GPT-2 上快 3 倍、Long Range Arena 上快 2.4 倍，显存从注意力矩阵的 O(N²) 降到 O(N)；FlashAttention-2 相对 FA1 约快 2 倍，在 A100 上达到 50–73% 的峰值算力，最高 225 TFLOPs/s [27][28]。它减少的是 HBM 访问和中间矩阵显存，不减少 O(N²) 的浮点运算量。

![图 28 FlashAttention 的 IO-aware 分块，左侧是 GPU 存储层次，右侧对比标准实现的 N×N 矩阵物化与 FlashAttention 的 SRAM tile 计算](/img/llm-attention-mechanism/fig-28.svg)

### PagedAttention 与 RadixAttention

vLLM 之前，服务系统为每个请求预分配连续显存，按最大可能长度计算，浪费 60%–80% 的 GPU 内存 [26]。PagedAttention 借鉴操作系统虚拟内存，把 KV Cache 拆成固定大小的块（通常 16 或 32 token），按需分配，用块表把逻辑块映射到非连续物理块；跨请求共享前缀时用 Copy-on-Write。吞吐比 FasterTransformer 和 Orca 高 2–4 倍，内存浪费降到 4% 以下 [26]。

![图 29 PagedAttention 把请求的逻辑 KV 块通过块表映射到非连续物理块，块 0、1、2 分别落在物理块 7、1、3](/img/llm-attention-mechanism/fig-29.svg)

RadixAttention 把 KV Cache 组织成 token 序列的前缀树：请求从最长匹配前缀继续，共享节点不重复存，分叉处追加子节点，LRU 逐出叶子节点 [49]。SGLang 论文在 agent、JSON 解码、RAG、多轮对话等负载上最高取得 6.4 倍吞吐提升 [49]。2026 年 LMSYS 提出 Unified Radix Cache，用一棵 token 树统一 FULL、SWA、MAMBA 等组件的复用语义，解决 DeepSeek-V4 的 FULL+SWA、Kimi-K3 的 FULL+MAMBA 前缀复用边界不一致的问题 [57][58]。

![图 30 RadixAttention 把 KV Cache 组织成前缀树，多个请求共享 system prompt 前缀，在分叉处追加自己的后缀](/img/llm-attention-mechanism/fig-30.svg)

### PD 分离与 AF 分离

同一块 GPU 同时处理 Prefill 和 Decode 会互相干扰：Prefill 计算密集、一次大写入 KV；Decode 带宽密集、每步读完整 KV。新请求的 Prefill 抢占正在 Decode 的 GPU，延迟现有用户或让新用户等首 token。

PD 分离让 Prefill 集群构建 KV，通过 NVLink/InfiniBand 传给 Decode 集群 [50]。DistServe 在满足 90% 请求延迟约束时，可服务 7.4 倍更多请求或支持 12.6 倍更严格 SLO [50]；Mooncake 把 KV Cache 作为一级资源做池化传输和调度，模拟中最高 525% 吞吐提升，真实负载多处理 75% 请求 [51]；Ring Attention 用序列并行支持超单卡容量的长上下文 [52]。V4.1-Flash 又把 PD 扩展成 Encoder–Prefill–Decode 三段分离 [43]。

![图 31 PD 分离把 Prefill 集群和 Decode 集群拆到不同 GPU 集群，中间通过 NVLink 或 InfiniBand 传输 KV Cache](/img/llm-attention-mechanism/fig-31.svg)

AF 分离处理的是 MoE 的显存矛盾：Attention 要存 KV Cache，Expert 要存海量专家权重，两者挤在同一块 GPU 上。AF 分离把两者拆到 Attention Cluster 和 Expert Cluster，按各自比例独立扩缩容。代价是每层输出都要跨集群往返，通信变成 M-to-N 的小包高频通信，目前仍以研究探索为主，Preble 等分布式调度工作也在探索 KV 复用与负载均衡 [53]。

![图 32 AF 分离把 Attention 和 Expert 拆成两个集群，中间是每层输出与 FFN 结果的高频跨节点通信](/img/llm-attention-mechanism/fig-32.svg)

## 演进时间线与五条主线

| 时间 | 代表工作                                     | 变化                              |
| :--- | :------------------------------------------- | :-------------------------------- |
| 2017 | Transformer / MHA                            | 自注意力替代 RNN                  |
| 2019 | MQA                                          | 所有头共享 1 份 K/V               |
| 2020 | Linear Attention、Longformer                 | 核函数线性化、局部全局稀疏        |
| 2022 | FlashAttention                               | IO-aware 分块                     |
| 2023 | GQA、PagedAttention、SWA、Mamba、H₂O         | 分组共享、分页、窗口、状态、淘汰  |
| 2024 | MLA、Gated DeltaNet、KIVI、SnapKV、DistServe | 低秩压缩、量化、语义压缩、PD 分离 |
| 2025 | DSA、Kimi Linear、mHC、TurboQuant            | 稀疏检索、KDA、流形约束残差       |
| 2026 | DeepSeek-V4 / V4.1、GLM-5、MiniMax-M4、Qwen4 | 混合稀疏、CED、FP4 KV、线性加稀疏 |

五条主线：

1. 每个 token 少存一点：MHA、MQA、GQA、MLA，再到 CSA2 的跨层共享和 CSA/HCA 的序列压缩。
2. 每个 token 少看一点：SWA、局部全局交替、DSA Top-k、CSA 压缩块检索。
3. 每个数字小一点：FP16 到 FP8/INT8，再到 2–4 bit KV 量化和 FP4 QAT。
4. 存得少、搬得快、少重复算：PagedAttention、FlashAttention、Prefix Cache、RadixAttention、CSA2 Reuse、SWA Bounded Replay。
5. 换一种记忆方式：线性注意力、Mamba、Gated DeltaNet、KDA 用固定状态替代增长的 KV，并与全注意力或稀疏注意力按层混合。

## 常见误区与选型判断

1. Attention 永远 O(N²)。训练和 Prefill 的注意力计算量是 O(N²)，有 KV Cache 后 Decode 每步只有 O(N) 注意力计算，但每步要读完整 KV，瓶颈常在显存带宽。FlashAttention 减少的是 HBM 访问，不减少 FLOPs。
2. DSA 把复杂度降到 O(Lk)，所以索引器也是线性。DSA 的核心注意力是 O(Lk)，闪电索引器本身仍是 O(L²)，只是头少、FP8、开销低 [41]。
3. KV Cache 省显存。KV Cache 省的是计算，代价是占显存；Prefix Cache 省的是重复 Prefill 计算，也需要额外存储和 I/O。
4. MLA 的 93.3% 对所有基线通用。93.3% 是相对 DeepSeek 67B（GQA）的口径，按同架构 MHA 折算约 98% 缩减 [17]。MLA 也不是无条件优于 GQA，GLM-5 的 Muon 实验就是一个反例 [44]。
5. 线性注意力全面优于全注意力。固定状态是有损记忆，GLM-5 的消融显示 GDN 和 SimpleGDN 在 RULER@128K 上仍比全注意力低 11.28 和 8.25 分 [44]。Kimi Linear、Qwen4 都选择混合，而非纯线性化 [31][46]。
6. 1-bit 权重就是 1-bit KV Cache。权重位宽和 KV 位宽是两件事，K/V 是激活值，需要独立的 KV 量化方案。V4.1 使用 FP4 主 KV 时仍保留 SWA KV 为 FP8 [43]。
7. 加速比可以相乘。论文里的 4×、8×、6.4× 来自不同模型、基线、硬件；端到端收益取决于瓶颈，不能直接相乘。
8. Prefix Cache 命中等于免费。命中省掉前缀 Prefill 计算，查表、兼容性校验、KV 从存储搬回 GPU 和逐出策略都有成本。混合注意力下还要处理 SWA 和压缩 KV 的语义 [57]。

选型时问四个问题：

1. 当前瓶颈是什么？算力、显存带宽、显存容量，还是调度和网络？V4.1 针对 prefill 计算与 HBM/SSD KV 容量，所以同时采用 CED、CSA2、FP4 KV 和 SWA Bounded Replay [43]。
2. 工作负载是什么？长上下文检索、RAG、多轮对话、代码 Agent 的共享前缀比例、平均长度和输入输出比例完全不同。Agent 负载通常输入重，prefill 优化比 decode 优化更重要 [43][46]。
3. 怎么量化？同时看 TTFT、TPOT/ITL、吞吐、显存占用、持久化存储/带宽和精度/业务指标。只给加速倍数、不给基线、模型和精度变化的数字都要打问号。
4. 成本账本转移到了哪里？每项架构创新都能看成一笔成本转移：它消掉了哪种随规模增长的成本，新成本记在哪里，在什么 N、batch、任务下不再划算 [61]。线性注意力把线性增长的 KV 读取转到固定状态容量；稀疏注意力把 N² 从核心注意力转到索引器；PD 分离把干扰成本转到 KV 传输。

## 几条可以带走的判断

- 长上下文的主要成本有两层：Prefill 的 O(N²) 注意力计算和 Decode 的 KV 显存与带宽。只看 FLOPs 会漏掉后者，只看显存容量会漏掉带宽和算术强度。
- 2026 年旗舰模型的共同选择是层间混合，而非单一注意力：局部窗口、稀疏检索、线性状态和少量全注意力各管一段。配比仍主要靠人工设计和消融，还没有通用的自动方案。
- 判断一项技术是否值得用，先把它放到四把尺子上量：信息路径长度、串行步数、主导项与尺度、容量与带宽。再看它的成本账本转移和适用边界，最后用自己的负载做端到端实测。

## 参考资料

[1] Vaswani, A., Shazeer, N., Parmar, N., et al. Attention Is All You Need. NeurIPS 2017. https://arxiv.org/abs/1706.03762

[2] Zhao, W. X., Zhou, K., Li, J., et al. A Survey of Large Language Models. 2023. https://arxiv.org/abs/2304.13712

[3] Su, J., Lu, Y., Pan, S., et al. RoFormer: Enhanced Transformer with Rotary Position Embedding. 2021. https://arxiv.org/abs/2104.09864

[4] Kazemnejad, A., Padhi, I., Natesan Ramamurthy, K., et al. The Impact of Positional Encoding on Length Generalization in Transformers. 2023. https://arxiv.org/abs/2305.19466

[5] Peng, B., Quesnelle, J., Fan, H., et al. YaRN: Efficient Context Window Extension of Large Language Models. 2023. https://arxiv.org/abs/2309.00071

[6] Ba, J. L., Kiros, J. R., Hinton, G. E. Layer Normalization. 2016. https://arxiv.org/abs/1607.06450

[7] Zhang, B., Sennrich, R. Root Mean Square Layer Normalization. 2019. https://arxiv.org/abs/1910.07467

[8] Xiong, R., Yang, Y., He, D., et al. On Layer Normalization in the Transformer Architecture. 2020. https://arxiv.org/abs/2002.04745

[9] Henry, A., Dachapally, P. R., Pawar, S., et al. Query-Key Normalization for Transformers. 2020. https://arxiv.org/abs/2010.04245

[10] Shazeer, N. GLU Variants Improve Transformer. 2020. https://arxiv.org/abs/2002.05202

[11] He, K., Zhang, X., Ren, S., Sun, J. Deep Residual Learning for Image Recognition. CVPR 2016. https://arxiv.org/abs/1512.03385

[12] Hendrycks, D., Gimpel, K. Gaussian Error Linear Units (GELUs). 2016. https://arxiv.org/abs/1606.08415

[13] Elfwing, S., Uchibe, E., Doya, K. Sigmoid-Weighted Linear Units for Neural Network Function Approximation in Reinforcement Learning. 2017. https://arxiv.org/abs/1702.03118

[14] Ramachandran, P., Zoph, B., Le, Q. V. Searching for Activation Functions. 2017. https://arxiv.org/abs/1710.05941

[15] Shazeer, N. Fast Transformer Decoding: One Write-Head is All You Need. 2019. https://arxiv.org/abs/1911.02150

[16] Ainslie, J., Lee-Thorp, J., de Jong, M., et al. GQA: Training Generalized Multi-Query Transformer Models from Multi-Head Checkpoints. EMNLP 2023. https://arxiv.org/abs/2305.13245

[17] DeepSeek-AI. DeepSeek-V2: A Strong, Economical, and Efficient Mixture-of-Experts Language Model. 2024. https://arxiv.org/abs/2405.04434

[18] Jiang, A. Q., Sablayrolles, A., Mensch, A., et al. Mistral 7B. 2023. https://arxiv.org/abs/2310.06825

[19] Beltagy, I., Peters, M. E., Cohan, A. Longformer: The Long-Document Transformer. 2020. https://arxiv.org/abs/2004.05150

[20] Shazeer, N., Mirhoseini, A., Maziarz, K., et al. Outrageously Large Neural Networks: The Sparsely-Gated Mixture-of-Experts Layer. ICLR 2017. https://arxiv.org/abs/1701.06538

[21] Fedus, W., Zoph, B., Shazeer, N. Switch Transformers: Scaling to Trillion Parameter Models with Simple and Efficient Sparsity. 2022. https://arxiv.org/abs/2101.03961

[22] Dai, D., Deng, C., Zhao, C., et al. DeepSeekMoE: Towards Ultimate Expert Specialization in Mixture-of-Experts Language Models. 2024. https://arxiv.org/abs/2401.06066

[23] Zhu, D., Huang, H., Huang, Z., et al. Hyper-Connections. 2024. https://arxiv.org/abs/2409.19606

[24] Xie, Z., Wei, Y., Cao, H., et al. mHC: Manifold-Constrained Hyper-Connections. 2025/2026. https://arxiv.org/abs/2512.24880

[25] Kimi Team. Attention Residuals. 2026. https://arxiv.org/abs/2603.15031

[26] Kwon, W., Li, Z., Zhuang, S., et al. Efficient Memory Management for Large Language Model Serving with PagedAttention. SOSP 2023. https://arxiv.org/abs/2309.06180

[27] Dao, T., Fu, D. Y., Ermon, S., et al. FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness. NeurIPS 2022. https://arxiv.org/abs/2205.14135

[28] Dao, T. FlashAttention-2: Faster Attention with Better Parallelism and Work Partitioning. 2023. https://arxiv.org/abs/2307.08691

[29] Gu, A., Dao, T. Mamba: Linear-Time Sequence Modeling with Selective State Spaces. 2023. https://arxiv.org/abs/2312.00752

[30] Yang, S., Kautz, J., Hatamizadeh, A. Gated Delta Networks: Improving Mamba2 with Delta Rule. 2024. https://arxiv.org/abs/2412.06464

[31] Moonshot AI (Kimi Team). Kimi Linear: An Expressive, Efficient Attention Architecture. 2025. https://arxiv.org/abs/2510.26692

[32] Katharopoulos, A., Vyas, A., Pappas, N., Fleuret, F. Transformers are RNNs: Fast Autoregressive Transformers with Linear Attention. ICML 2020. https://arxiv.org/abs/2006.16236

[33] Liu, Z., Yuan, J., Jin, H., et al. KIVI: A Tuning-Free Asymmetric 2bit Quantization for KV Cache. ICML 2024. https://arxiv.org/abs/2402.02750

[34] Hooper, C., Kim, S., Zhao, H., et al. KVQuant: Towards 10 Million Context Length LLM Inference with KV Cache Quantization. NeurIPS 2024. https://arxiv.org/abs/2401.18079

[35] Zandieh, A., Daliri, M., Hadian, M., Han, I. TurboQuant: Online Vector Quantization with Near-optimal Distortion Rate. 2025. https://arxiv.org/abs/2504.19874

[36] Zhang, Z., Sheng, Y., Zhou, T., et al. H2O: Heavy-Hitter Oracle for Efficient Generative Inference of Large Language Models. NeurIPS 2023. https://arxiv.org/abs/2306.14048

[37] Liu, Z., Desai, A., Liao, F., et al. Scissorhands: Exploiting the Persistence of Importance Hypothesis for LLM KV Cache Compression at Test Time. NeurIPS 2023. https://arxiv.org/abs/2305.17118

[38] Xiao, G., Tian, Y., Chen, B., et al. Efficient Streaming Language Models with Attention Sinks. ICLR 2024. https://arxiv.org/abs/2309.17453

[39] Li, Y., Huang, Y., Yang, B., et al. SnapKV: LLM Knows What You are Looking for Before Generation. NeurIPS 2024. https://arxiv.org/abs/2404.14469

[40] Cai, Z., Zhang, Y., Gao, B., et al. PyramidKV: Dynamic KV Cache Compression based on Pyramidal Information Funneling. 2024. https://arxiv.org/abs/2406.02069

[41] DeepSeek-AI. DeepSeek-V3.2: Pushing the Frontier of Open Large Language Models. 2025. https://arxiv.org/abs/2512.02556

[42] DeepSeek-AI. DeepSeek-V4: Towards Highly Efficient Million-Token Context Intelligence. 2026. https://arxiv.org/abs/2606.19348

[43] DeepSeek-AI. DeepSeek-V4.1-Flash: Pushing the Limits of KV Cache Compression. 2026. https://arxiv.org/abs/2609.19969

[44] GLM-5 Team. GLM-5: from Vibe Coding to Agentic Engineering. 2026. https://arxiv.org/abs/2602.15763

[45] MiniMax. MiniMax-M4: Scaling Model Intelligence Under Compute Constraints. 2026. https://arxiv.org/abs/2612.11484

[46] Yadav, D. K. Qwen4-35B-A3B on One H100: A Deployment-Centric Analysis of a Hybrid Linear/Sparse-Attention Mixture-of-Experts Model. 2026. https://arxiv.org/abs/2612.17856

[47] Qwen Team. Welcome Qwen 4: Cutting-edge intelligence on-device. Hugging Face Blog, 2026-12-04. https://huggingface.co/blog/qwen4

[48] Moonshot AI. Kimi K3 Quickstart. Kimi API Docs, 2026. https://platform.kimi.com/docs/guide/kimi-k3-quickstart

[49] Zheng, L., Yin, L., Xie, Z., et al. SGLang: Efficient Execution of Structured Language Model Programs. 2023. https://arxiv.org/abs/2312.07104

[50] Zhong, Y., Liu, S., Chen, J., et al. DistServe: Disaggregating Prefill and Decoding for Goodput-optimized Large Language Model Serving. OSDI 2024. https://arxiv.org/abs/2401.09670

[51] Qin, R., Li, Z., He, W., et al. Mooncake: A KVCache-centric Disaggregated Architecture for LLM Serving. 2024. https://arxiv.org/abs/2407.00079

[52] Liu, H., Zaharia, M., Abbeel, P. Ring Attention with Blockwise Transformers for Near-Infinite Context. 2023. https://arxiv.org/abs/2310.01889

[53] Srivatsa, V., et al. Preble: Efficient Distributed Prompt Scheduling for LLM Serving. 2024. https://arxiv.org/abs/2407.00023

[54] Gemma Team (Google DeepMind). Gemma 2: Improving Open Language Models at a Practical Size. 2024. https://arxiv.org/abs/2408.00118

[55] Gemma Team (Google DeepMind). Gemma 3 Technical Report. 2025. https://arxiv.org/abs/2503.19786

[56] Gemma Team (Google DeepMind). Gemma 4 Technical Report. 2026. https://arxiv.org/abs/2607.02770

[57] LMSYS Org. Unified Radix Cache. Blog, 2026-08-11. https://www.lmsys.org/blog/2026-08-11-unified-radix-cache

[58] LMSYS Org. DeepSeek-V4 Day-0 Support. Blog, 2026-04-25. https://www.lmsys.org/blog/2026-04-25-deepseek-v4

[59] Qwen. Qwen4-35B-A3B Model Page. 2026. https://www.qianwenai.com/models/qwen4-35b-a3b

[60] DeepSeek. DeepSeek-V3.2-Exp Release: API Price Update. 2025-09-29. https://api-docs.deepseek.com/news/news250929

[61] yeasy. 大模型原理与架构（LLM Internals）. https://baohua.ai/books/llm_internals/ （CC BY-NC-SA 4.0）
