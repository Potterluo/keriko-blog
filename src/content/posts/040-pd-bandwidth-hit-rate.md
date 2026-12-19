---
title: "Mooncake 直传与 UCM 共享存储：PD 传输的命中率拐点"
description: "按 532 KB 块和两组实测带宽，把 Mooncake 全量拉取与 UCM 增量读取算成一张命中率账：纯传输的拐点在 72.92%，命中层、上下文长度、块大小与固定开销会移动这道线。"
publishedAt: "2026-12-19"
category: "技术分享"
tags:
  - KV Cache
  - PD 分离
  - Mooncake
  - UCM
  - 性能分析
draft: false
featured: true
---

一块 532 KB 的 KV Cache，Mooncake 从 P 的 HBM 拉到 D 的 HBM 约 25.45 µs，UCM 经过共享 Store 读一趟约 93.99 µs。按每字节算，UCM 慢 3.69 倍。换一个问法：如果 UCM 每次都只搬未命中的那块增量，命中率要多高，才能把这段差距追回来？

纯传输口径下的答案是 72.92%。这个数字只是起点。把它放回真实的数据路径，还会碰到三件事：命中块究竟留在哪一层，UCM 有没有额外的固定开销，以及上下文长度和每块大小会不会改变公式里的量。

## 材料与口径

文中的实测数字来自团队在昇腾 Atlas 800I A2 上的一组 532 KB KV 块传输测试：

| 项目                        | 数值                   |
| :-------------------------- | :--------------------- |
| 单块大小                    | 约 532 KB              |
| Mooncake 实测吞吐           | 20.9 GB/s              |
| UCM 实测吞吐                | 5.66 GB/s              |
| NPU PCIe x16（给定拓扑）    | 30 GB/s                |
| PCIe x8 到 RoCE（给定拓扑） | 15 GB/s                |
| RoCE 网卡                   | 双 100GE，线速 25 GB/s |

硬件侧可以对照华为的公开资料：[Atlas 800I A2 产品页](https://e.huawei.com/cn/products/computing/ascend/atlas-800i-a2)列出 8 路 NPU HCCS Full Mesh、整机互联带宽 392 GB/s、8×200GE RoCE v2 接口；[A2 推理解决方案 PDF](https://e.huawei.com/marketingcloud/pep/asset/20000001/Material/744857c25fe4438b97c85ed15fd79d1a/M3T1A669N1162432897309413660/%e5%a4%a7%e6%a8%a1%e5%9e%8b%e6%8e%a8%e7%90%86%e8%a7%a3%e5%86%b3%e6%96%b9%e6%a1%88R24_0-%e5%bd%a9%e9%a1%b5_25H2_.pdf)给出同样的双向 392 GB/s 与 8×200GE RoCE v2 规格，以及 32 GB / 64 GB 两档 HBM、800 / 1600 GB/s 的片上带宽。

你给的拓扑更细：NPU 的 PCIe x16 约 30 GB/s，PCIe x8 约 15 GB/s 接到双 100GE RoCE 网卡。这里有个口径要记下来：如果 15 GB/s 是双网卡合计的单向 PCIe 上限，20.9 GB/s 的实测值不可能越过它，所以它应当理解为每张 100GE 网卡各走一条 x8，或者实测值来自不同的计量口径。后面的账全部以实测有效吞吐为准，硬件数只用来找天花板。

代码侧读了 UCM 仓 `feature/ucm-pd` 分支的 `7769a03a`，以及 vllm-ascend `main` 的 `f5990484`：Mooncake 的 V1、Hybrid、V2 pull 连接器，UCM 的串行共享 Store 交接与 `--ucm-pd-parallel-load` 并行加载，还有 `Cache|Posix` 的加载路径。这些源码只用来确认数据怎么走、哪些搬运会省下来，没有在本机重跑集群测试。Mooncake Transfer Engine 的[设计文档](https://raw.githubusercontent.com/kvcache-ai/Mooncake/main/docs/source/design/transfer-engine/index.md)和 [TOS 2025 论文](https://madsys.cs.tsinghua.edu.cn/publication/mooncake-a-kvcache-centric-disaggregated-architecture-for-llm-serving/ToS2025-Qin.pdf)用来核对 RDMA 路径选择、切片与多网卡行为。下文按十进制换算：1 KB = 1000 B，1 GB/s = 10⁹ B/s，1 块 = 532 KB = 0.532 MB，`K` 为 prompt 的 KV 块数，`h` 为整块命中率。

## 来龙去脉：P 算完的 KV 怎么到 D

PD 分离把一次请求拆成两段：Prefill 节点（P）一次性算完 prompt 的 KV Cache，Decode 节点（D）拿着这些 KV 逐 token 往下生成。算力上 P 适合大 batch 的矩阵乘，D 对显存容量和延迟更敏感，分开部署能各自选硬件和并行度。问题落在中间那一段：KV 体积随 prompt 长度线性增长，怎么从 P 到 D。

![图 1 上排是 Mooncake 直传，一块 532 KB 的 KV 从 P 的 HBM 经 PCIe、RoCE、再经 D 的 PCIe 直达 D 的 HBM，线速 25 GB/s 是主要上限；下排是 UCM 共享存储，P 只把未命中增量写进共享 Store，D 再读回并经过 H2D。重点看下排的三个“命中层”：命中块在 D HBM、D Host Cache 还是共享 Store，决定了它还要不要再搬家](/img/040-pd-bandwidth-hit-rate/fig-01.svg)

### Mooncake：从 P 的 HBM 直接拉到 D 的 HBM

以 vllm-ascend 的 `MooncakeConnectorV1` 为例。proxy 先把同一个请求发给 P，P 正常跑完 prefill，采样 1 个 token 后返回 `kv_transfer_params`，里面带远端引擎和块表。proxy 拿到 P 的完整 HTTP 回包后才把 D 的请求发出去。D 的调度器先查自己的本地前缀缓存，`get_num_new_matched_tokens` 把尚未命中的 prompt token 数报给引擎并标记为异步加载；worker 的 `start_load_kv` 只是把任务放进 `KVCacheRecvingThread` 的队列，真正的拉取在独立接收线程里执行。线程按远端端口向 P 要元数据，拼好源地址、目的地址和长度列表，调用 Mooncake Transfer Engine 的 `batch_transfer_sync_read`，从 P 已经注册的 HBM 地址直接 RDMA 读进 D 的 KV 块。传输完成后，D 要等下一个调度步收走完成集合，才对最后一个 prompt token 做一次 forward，采样出第一个生成 token。P 侧在 `request_finished` 时把块延迟释放，等 D 的完成通知或租约超时。

Mooncake 生态里还有两个名字容易混。`MooncakeHybridConnector` 面向 Mamba、滑窗、多 KV group 的混合 attention 模型，源码已标记为废弃，建议迁到 `MooncakeConnectorV2` 的默认非逐层 pull。`MooncakeConnectorV2` 在注册表里实际落到 `MooncakeSFACompatibleConnector`，普通配置选 `MooncakePullConnector`，逐层 push 或稀疏 KV offload 才走另外的分支。它们的共同点与这条账有关：默认都是 pull，传输都要经过 P 的 HBM、P 的 PCIe 出口、RoCE 网卡、D 的 PCIe 入口、D 的 HBM。D 的本地前缀命中会按块减少拉取量；P 的本地命中只让 P 少算，P 返回的仍包含整段 prompt 的块表，D 照样拉。连续多次请求同一提示词，如果 D 没命中，KV 每次都要重拉一遍。

### UCM：共享 Store 当中间人

UCM 把中间那段换成一个所有 P、D 都能访问的共享 Store，典型实现是 `Cache|Posix` 这样的分层：主机内存里的 Cache 缓冲加下层 Posix 文件或共享文件系统。P 只把新算出来的 KV 增量写进 Store，已经存在的前缀不用重写。D 从 Store 查前缀并加载自己缺少的块，再解码。好处在架构上：P 写完就能释放 HBM，D 不必知道是哪台 P 算的，同一份前缀可以被任意 D 复用，P 和 D 可以独立扩缩容，某个 P 挂了也不影响已经写进 Store 的内容。

UCM 的 `--ucm-pd-parallel-load` 又把时间轴改了一点。proxy 同时发 P 和 D，D 在 P 还在算时就去 Store 加载可见的 90% 前缀；`ParallelLoads.match` 判定命中块数是否达到 `target`，然后 `allocate` 预留目标显存，进入 `prefix` 阶段。这个阶段只拉全注意力（FA）的可见前缀，跳过滑窗（WA）部分；等所有 rank 报 `pd_prefix_done` 后，`build_connector_meta` 里的 `pd_delta_visible` 检查最终 WA 快照与 FA 缺口是否可见，再进入 `delta` 阶段，补齐剩余 FA 与最终 WA。最后 `report` 把 `num_computed_tokens` 推进到 target，D 对尾部 `N−T` 个 token 做 forward 并采样。proxy 的 `_parallel_first_response` 会把 D 的首个有效输出先扣住，等 P 的 HTTP 成功之后才放行。源码里的这条链路说明：UCM 的传输量取决于命中块在哪一层，Store 的读取、可见性探测和尾部计算都要计入总延迟。

## 硬件先划一条天花板

把实测吞吐放到链路上，Mooncake 已经贴着物理上限：

- Mooncake 走的是 `P HBM → P PCIe x16（≤30 GB/s）→ RoCE 双 100GE（≤25 GB/s 线速）→ D PCIe x16（≤30 GB/s）→ D HBM`。端到端上限是 25 GB/s，实测 20.9 GB/s 相当于线速的 83.6%。532 KB 一块对应 25.45 µs。
- UCM 的 5.66 GB/s 只用了 NPU PCIe x16 的 19%，双 100GE 线速的 23%。每块 93.99 µs，比 Mooncake 多 68.54 µs。差距不在 PCIe、HBM 或 HCCS，而在 Store 路径和 532 KB 粒度下的软件开销：查找、Cache 缓冲、Posix/AIO、线程池、内存拷贝，命中块是否还要走 H2D。
- 节点内的 HCCS 392 GB/s 是 NPU 之间的全互联，跨节点 P→D 不经过它；Ascend 910B 的 HBM 带宽也在数百 GB/s 到 1.6 TB/s 量级，同样不构成瓶颈。

这组对比给出一个乐观信号：UCM 单位字节慢是当前实现的结果，离硬件上限还有 4 到 5 倍空间。如果 Store 路径优化到 10 GB/s，后文的平衡命中率会从 72.92% 降到 52.2%；到 15 GB/s 会降到 28.2%。

## 只在未命中时搬运：命中率账本

先把问题缩到最干净的形式：Mooncake 每次搬全部 `K` 块，UCM 每次只搬未命中的 `(1−h)K` 块，两边的有效带宽取实测值，忽略所有与传输无关的开销。

$$t_M=\frac{532\ \text{KB}}{20.9\ \text{GB/s}}\approx 25.45\ \mu s,\qquad t_U=\frac{532\ \text{KB}}{5.66\ \text{GB/s}}\approx 93.99\ \mu s$$

$$T_M(h)=K\cdot t_M,\qquad T_U(h)=(1-h)\cdot K\cdot t_U$$

令两者相等，`K` 和 `t_M` 的系数消掉，剩下一个只与带宽比有关的拐点：

$$T_U(h^*)=T_M \quad\Longrightarrow\quad h^*=1-\frac{t_M}{t_U}=1-\frac{5.66}{20.9}=72.92\%$$

也就是说，未命中块占比要低于 27.08%，UCM 的纯传输时间才开始占优。把不同命中率代进去：

| 命中率 h | UCM / Mooncake 时间 | 传输加速比 | UCM 等效总吞吐 | K=1024 时 UCM |
| :------- | :------------------ | :--------- | :------------- | :------------ |
| 0%       | 3.69×               | 0.27×      | 5.66 GB/s      | 96.25 ms      |
| 50%      | 1.85×               | 0.54×      | 11.32 GB/s     | 48.12 ms      |
| 60%      | 1.48×               | 0.68×      | 14.15 GB/s     | 38.50 ms      |
| 70%      | 1.11×               | 0.90×      | 18.87 GB/s     | 28.87 ms      |
| 72.92%   | 1.00×               | 1.00×      | 20.90 GB/s     | 26.07 ms      |
| 80%      | 0.74×               | 1.35×      | 28.30 GB/s     | 19.25 ms      |
| 85%      | 0.55×               | 1.81×      | 37.73 GB/s     | 14.44 ms      |
| 90%      | 0.37×               | 2.71×      | 56.60 GB/s     | 9.62 ms       |
| 95%      | 0.18×               | 5.42×      | 113.2 GB/s     | 4.81 ms       |
| 99%      | 0.04×               | 27.1×      | 566 GB/s       | 0.96 ms       |

“等效总吞吐”指每处理一个 prompt 块折算出的吞吐，等于 `5.66 / (1−h)`。90% 命中时它超过 30 GB/s 的 PCIe 带宽并不矛盾：命中的 90% 块没有经过搬运。真正在链路上流动的仍然只是 10% 的块，以 5.66 GB/s 搬。

90% 命中时，UCM 的传输时间是 Mooncake 的 36.9%，相当于 2.71 倍加速，省掉 63.1% 的传输时间。对 `K=1024` 块（约 0.545 GB），时间从 26.07 ms 降到 9.62 ms，省 16.44 ms。命中率继续往上，收益增长得很快：95% 时 5.42 倍，99% 时 27.1 倍。反过来，命中率低于 72.92% 时，UCM 即使只搬未命中部分，传输时间也比 Mooncake 直传全部块更长；70% 时慢 10.8%，50% 时慢 84.6%。

![图 2 左图是 K=1024 块时两种实现的传输时间随命中率变化，蓝色水平线是 Mooncake 的全量时间，橙色斜线是 UCM 只搬未命中的时间，两线交于 72.9%；右图是同一数据换成的加速比，曲线在 72.9% 处穿过 1×，90% 处为 2.71×，绿色区域是 UCM 更快的区间](/img/040-pd-bandwidth-hit-rate/fig-02.svg)

## 命中块在哪一层，决定公式怎么改

D 要解码，KV 最终必须完整落在 HBM 里。“UCM 只传未命中增量”这句话能否省下带宽，取决于命中的块位于哪一层。

### 命中在 D 本地 HBM

这是最理想的情况：vLLM 的本地前缀缓存（APC）命中，或者块此前已经加载进 D 的 HBM。命中的 `hK` 块已经在目的地，不需要任何搬运；只需要从 UCM 读未命中的 `(1−h)K` 块。前文的 72.92% 拐点对应的就是这一层。

Mooncake 在自己的 D 本地 APC 命中时也会按剩余块拉取，这时两边的传输量同时缩小，UCM 的单位字节劣势依然存在。前文的“Mooncake 传全部、UCM 只传未命中”是一个不对称前提，只在 Mooncake 的 D 没有本地命中时成立。

### 命中在 D 的 UCM Host Cache

UCM 的 `Cache` 层是 D 节点主机内存里的缓冲。这里命中能省掉 Posix 文件或远端读，但命中的块还要经过 NPU PCIe x16 做一次 H2D 拷贝，按 30 GB/s 计：

$$t_{h2d}=\frac{532\ \text{KB}}{30\ \text{GB/s}}\approx 17.73\ \mu s$$

$$ T_U(h)=K\left[h\cdot t_{h2d}+(1-h)\cdot t_U\right],\qquad h^*_{H2D}=\frac{t_U-t_M}{t_U-t_{h2d}}\approx 89.87\%$$

拐点从 72.92% 抬到约 89.9%。代入 90% 命中：`0.9×17.73 + 0.1×93.99 = 25.36 µs/块`，除以 Mooncake 的 25.45 µs，时间比是 0.996，几乎打平；95% 命中时是 1.18 倍加速，99% 时 1.38 倍，100% 时最多 `25.45/17.73 = 1.44` 倍。原因在于 H2D 的上限 30 GB/s 只比 Mooncake 的 20.9 GB/s 快 1.44 倍，命中再高也绕不过这段拷贝。

如果 Host Cache 的 H2D 有效带宽只有 20 GB/s，`t_h2d = 26.6 µs` 已经大于 `t_M = 25.45 µs`，`h*` 会超过 100%，UCM 即使 100% 命中也无法在纯传输时间上赢过 Mooncake。想拿回 72.9% 的优势，前提是命中的块已经在 D 的 HBM，或者 H2D 能与 Store 读、P 计算充分重叠。

### 命中在共享 Store 的 Posix / 远端

如果命中只发生在 Posix 文件或远端共享文件系统这一层，D 依然要把命中的块经 Store → Host → HBM 完整读一遍。搬运字节没有减少，单位字节仍是 5.66 GB/s 对 20.9 GB/s，UCM 始终慢 3.69 倍。`Cache|Posix` 还有个容易误解的点：源码里的 `prefetch` 只是更新热度的提示，不会把 KV 提前读进 Cache 或 HBM，不能把它当成省搬运的手段。

![图 3 三列分别对应命中块在 D HBM、D Host Cache、共享 Store。左列零搬运，平衡命中率 72.9%；中列命中块仍要按 30 GB/s 做 17.73 µs/块的 H2D，平衡点升到 89.9%；右列命中和未命中都走 Store 的 5.66 GB/s，字节不减少，平衡点不存在](/img/040-pd-bandwidth-hit-rate/fig-03.svg)

### 未命中增量还要 P 写一遍

前文把 5.66 GB/s 当成 UCM 端到端的有效吞吐。如果这组实测只覆盖 D 的读侧，P 把未命中增量写进 Store 还要额外花时间。设 P 的写带宽是 `W`，写和读串行时等效带宽是：

$$B_{eff}=\left(\frac{1}{5.66}+\frac{1}{W}\right)^{-1}$$

| P 写带宽 W    | 30 GB/s   | 20 GB/s   | 10 GB/s   |
| :------------ | :-------- | :-------- | :-------- |
| UCM 等效带宽  | 4.76 GB/s | 4.41 GB/s | 3.61 GB/s |
| 平衡命中率 h* | 77.2%     | 78.9%     | 82.7%     |

如果 Store 是远端共享存储，P 的写和 D 的读还要共享同一条双 100GE 链路，每块未命中增量在网络上经过两趟。按 25 GB/s 线速算，理想情况下每字节未命中增量的有效上限是 12.5 GB/s，对应的理想拐点是 `1 − 12.5/20.9 = 40.2%`。当前 5.66 GB/s 距离这个上限还有约 2.2 倍空间，说明软件路径值得先优化。若 5.66 GB/s 已经包含写和读的端到端时间，就不必再叠加。

### 并行加载改变了什么

`--ucm-pd-parallel-load` 把 P 的剩余计算和 D 的可见前缀加载放在同一段时间里。按“共享 Store 已有 90% 可见前缀、D HBM 冷、P 也只算剩余 10%”的设定，D 在 `prefix` 阶段搬 90% 的前缀 FA，P 同时算剩余 10% 并把新块 dump 进 Store；`pd_delta_visible` 至少要等到下一次 `build_connector_meta` 才探测，之后 `delta` 阶段再搬缺失的 10% FA 与最终 WA。关键路径变成：

$$\max\left(T_{D,prefix}(0.9),\ T_{P,load}+T_{P,compute}(0.1)+T_{P,dump}\right)+T_{delta}+T_{fwd}(N-T)+\cdots$$

90% 命中省掉的是 P 的计算量，并让 D 的 90% 前缀加载与它重叠；D 仍要把 90% 的前缀从 Store 搬进 HBM，最后那 10% 的 delta 仍排在可见性探测之后。P 的 HTTP 成功也不保证它的异步 dump 已经对 D 可见，proxy 还要等 D 的首个有效输出和 P 的回包都到齐。这些是总 TTFT 里的固定开销与步骤，会在下一节进入 `ΔA`。这里说的是 D HBM 冷、命中只在共享 Store 的情况；如果那 90% 的块已经在 D HBM，则 prefix 阶段不搬它们，只搬剩余 10% 的增量，回到 72.92% 的账本。

## 上下文长度会影响吗

在 `B_M`、`B_U` 固定的纯传输模型里，`K` 同时乘在两边，`T_U/T_M` 和 72.92% 的拐点都不随上下文长度变化。上下文长度改变的是另外两件事：总耗时被等比放大，以及每请求的固定开销被摊薄。

两边都有与传输量无关的每请求基础开销，记 Mooncake 为 `A_M`，UCM 为 `A_U`，差值 `ΔA = A_U − A_M`。Mooncake 的基础开销包括 proxy 前置、等 P 的完整 HTTP 回包与延迟释放、D 的入队与调度、首次 peer 的元数据握手、TE 提交与轮询、完成到下一个调度步、1-token forward 与采样等；UCM 的有 Store 查找与可见性轮询、prefix 到 delta 的探测步、多 rank 屏障、尾段 forward 与采样等。两边都不为零，`ΔA` 可正可负：UCM 的并行加载把 P 的计算藏进 D 的前缀加载时，UCM 的可见基础开销可能反而比 Mooncake 小。于是：

$$T_M(h)=A_M+K t_M,\qquad T_U(h)=A_U+K(1-h)t_U$$

$$h^*=1-\frac{t_M}{t_U}+\frac{A_U-A_M}{K t_U}=72.92\%+\frac{\Delta A}{K\cdot 93.99\ \mu s}$$

| 块数 K（约合 token） | ΔA=+1 ms | ΔA=+5 ms | ΔA=+10 ms |
| :------------------- | :------- | :------- | :-------- |
| 128（约 16K）        | 81.2%    | 114.5%   | 156.0%    |
| 256（约 32K）        | 77.1%    | 93.7%    | 114.5%    |
| 1024（约 128K）      | 74.0%    | 78.1%    | 83.3%     |
| 4096（约 512K）      | 73.2%    | 74.2%    | 75.5%     |

表里的 `ΔA` 是 UCM 比 Mooncake 多出的每请求基础开销，即 `A_U − A_M`。换算按每块 128 个 token 估算。K=1024 时，`ΔA=+5 ms` 把拐点从 72.9% 推到 78.1%；K=128 时推到 114.5%，意味着无论命中率多高都追不平这 5 ms。反过来，若 `A_M=10 ms`、`A_U=2 ms`，`ΔA=−8 ms`，K=1024 时拐点降到 `72.9% − 8.3% = 64.6%`。如果两边基础开销相同（例如各 5 ms），`ΔA=0`，拐点仍是 72.9%，只是绝对 TTFT 一起抬高。固定开销的绝对量决定总耗时，差值 `ΔA` 决定谁在命中率门槛上占便宜。长上下文让两次传输的绝对差变得很大，固定开销的占比随之变小；短 prompt 下，Mooncake 和 UCM 各自的基础开销都可能比节省的搬运时间还多。

命中粒度也会随块数变粗。命中按整块计，K 较小时能达到的命中率是离散的：

| 总块数 K           | 10    | 50    | 100   | 256   | 1024  | 4096  |
| :----------------- | :---- | :---- | :---- | :---- | :---- | :---- |
| 追平所需最少命中块 | 8     | 37    | 73    | 187   | 747   | 2987  |
| 对应命中率         | 80.0% | 74.0% | 73.0% | 73.0% | 72.9% | 72.9% |

K=10 时，按 72.9% 的连续值需要命中 7.3 块，实际只能取 8 块，命中率到 80% 才跨过门槛。

## 每块大小会影响吗

如果 `B_M`、`B_U` 已经固定，单块大小不会直接出现在公式里：两边都以同一块为单位统计，比值和拐点不变。真正的影响藏在两处。

第一处是有效带宽本身会随块大小变化。传输时间通常可拆成每块的固定开销和按字节计的传输时间：

$$t_M(B)=\alpha_M+\frac{B}{R_M},\qquad t_U(B)=\alpha_U+\frac{B}{R_U},\qquad h^*(B)=1-\frac{t_M(B)}{t_U(B)}=1-\frac{\alpha_M+B/R_M}{\alpha_U+B/R_U}$$

块越小，每块的固定开销占比越高，有效带宽被拉得越低；UCM 要经过 Store 查找、任务调度、Posix/AIO、可能的 H2D，`α_U` 通常比 Mooncake 的 RDMA 提交开销 `α_M` 大得多，所以小块的损失主要落在 UCM 身上。块越大，两边都趋向各自的极限带宽：块趋于无穷时 `h* → 1 − R_U/R_M`，块趋于零时 `h* → 1 − α_M/α_U`。

用一组示意参数看一下方向：取 `α_M = 4 µs`、`R_M = 24.8 GB/s`、`α_U = 50 µs`、`R_U = 12.09 GB/s`，这组数在 532 KB 处校准到实测的 25.45 µs 和 93.99 µs，只是模型假设，没有测过其他块大小。

| 每块大小 B  | 128 KB | 532 KB | 1 MB  | 2 MB  | →∞    |
| :---------- | :----- | :----- | :---- | :---- | :---- |
| 假设下的 h* | 84.9%  | 72.9%  | 66.6% | 60.7% | 51.2% |

在这组假设下，把块从 532 KB 缩到 128 KB，拐点从 72.9% 升到 84.9%；把块放大到 2 MB，拐点降到 60.7%。要把真实参数分离出来，得在至少两个块大小上重测吞吐，再对 `t(B) = α + B/R` 做线性拟合。

第二处是命中粒度变粗。块越大，能命中的最小单位越大：前缀只匹配半块时，剩下半块仍要重算或整块搬运；100% 之外的部分命中都以块为单位。块大小为 532 KB 时，命中率的一档是 `1/K`，块再大则单块失效造成的浪费和一次性内存突发都更大。源码里 532 KB 的块恰好是这种折中：既能让 RDMA 的启动开销摊薄，又不至于让前缀复用的粒度太粗。

![图 4 左图是固定带宽下，把两边的每请求基础开销差 ΔA = A_U − A_M 从 1 ms 加到 10 ms 后，平衡命中率随块数 K 的曲线：K 越小抬得越高，超过 100% 意味着即使全命中也无法追平；右图是示意性块大小模型，UCM 每块固定开销更大，块越小 h* 越高，块越大越接近带宽比极限 51%](/img/040-pd-bandwidth-hit-rate/fig-04.svg)

## 两条路的优劣

| 维度              | Mooncake 直传                       | UCM 共享存储                               |
| :---------------- | :---------------------------------- | :----------------------------------------- |
| 数据路径          | P HBM → RoCE → D HBM，一跳          | P → Store → D，多一次写与读                |
| 单位字节吞吐      | 20.9 GB/s，贴近线速                 | 5.66 GB/s，受 Store 软件路径限制           |
| 每次传输量        | 全部 KV 块（D 本地命中的除外）      | 只搬未命中增量（前提是命中块已就绪）       |
| P 的 HBM 生命周期 | 延迟释放到 D 拉完或租约到期         | P 写完增量即可释放                         |
| 跨请求复用        | 连接器自身不提供                    | 共享 Store 可跨请求、跨 D 复用前缀         |
| P 与 D 的耦合     | D 必须找到持有 KV 的 P              | D 不关心是哪个 P 算的，可独立扩缩          |
| 延迟确定性        | 路径短、固定开销小                  | 低命中时慢 3.69 倍，另有探测步与 Step 边界 |
| 扇出经济性        | 同一 prompt 给 N 个 D 要传 N 遍全量 | P 写一次，N 个 D 各自读取                  |
| 运维依赖          | P 在线、HBM 保留、RoCE 网络         | 共享存储的容量、带宽、GC 与可靠性          |

选择落在命中率和固定开销上。低命中、冷请求、短 prompt 或对尾延迟敏感的场合，Mooncake 的直传路径短、每字节快，几乎贴近 200GE 线速；UCM 在命中率超过 72.9% 且命中块无需再搬运时，纯传输开始反超，90% 时达到 2.71 倍。如果命中块停在 Host Cache、仍要 H2D，平衡点会升到约 90%，90% 命中只够打平，最大的加速也受制于 30 GB/s 与 20.9 GB/s 的比例（约 1.44 倍）。如果命中在共享 Store 的 Posix 层而 D 没有本地命中，字节数没有减少，UCM 的单位字节劣势原样保留。

长上下文会放大高命中带来的绝对收益，并把固定开销摊薄，对 UCM 有利；短 prompt 相反。大块有利于摊薄 UCM 每块的开销、降低平衡点，但命中粒度变粗、部分块浪费变大。真实系统的决定因素不止传输：UCM 的并行加载能把 P 的剩余计算藏进 D 的前缀加载里，这部分价值没有出现在 72.9% 的纯传输公式里，而最可能拖累 UCM 的也恰是每次请求的固定步骤与可见性粒度。

## 交互式算一算

下面的组件把前面的公式做成了可拖动的版本。默认值是实测的 Mooncake 20.9 GB/s、UCM 5.66 GB/s、命中率 90%、K=1024 块、两边的每请求基础开销都设 0 ms；拖动命中率和两条带宽，可以看到时间曲线、盈亏状态和加速比一起变化。勾选“命中块仍需 H2D”会切到 Host Cache 模型，把 30 GB/s 的 H2D 拷贝加进 UCM 曲线；拖动 K 和 `A_M`、`A_U` 能看到上下文长度如何摊薄基础开销，以及为什么门槛只取决于两者的差值。

<div class="pdbc" data-pd-calculator>
  <div class="pdbc-head">
    <div>
      <div class="pdbc-kicker">交互模型</div>
      <div class="pdbc-title">命中率、带宽与 KV 传输时间</div>
    </div>
    <button type="button" class="pdbc-reset" data-pd-reset>恢复默认</button>
  </div>
  <div class="pdbc-layout">
    <div class="pdbc-controls">
      <label class="pdbc-field">
        <span class="pdbc-label">命中率 h <em data-pd-out="hit">90.0%</em></span>
        <input data-pd-input="hit" type="range" min="0" max="100" step="0.5" value="90" aria-label="命中率" />
        <span class="pdbc-hint">命中的是整块 KV，按块粒度计算。</span>
      </label>
      <label class="pdbc-field">
        <span class="pdbc-label">Mooncake 有效带宽 <em data-pd-out="moon">20.9 GB/s</em></span>
        <input data-pd-input="moon" type="range" min="5" max="30" step="0.1" value="20.9" aria-label="Mooncake 有效带宽" />
        <span class="pdbc-hint">全量拉取；实测 20.9 GB/s 已接近双 100GE 线速。</span>
      </label>
      <label class="pdbc-field">
        <span class="pdbc-label">UCM 有效带宽 <em data-pd-out="ucm">5.66 GB/s</em></span>
        <input data-pd-input="ucm" type="range" min="0.5" max="20" step="0.05" value="5.66" aria-label="UCM 有效带宽" />
        <span class="pdbc-hint">未命中增量路径；提高到 10 GB/s 会把平衡命中率降到约 52%。</span>
      </label>
      <label class="pdbc-field">
        <span class="pdbc-label">Prompt KV 块数 K <em data-pd-out="blocks">1024 块（约 544.8 MB）</em></span>
        <input data-pd-input="blocks" type="range" min="16" max="8192" step="16" value="1024" aria-label="Prompt KV 块数" />
        <span class="pdbc-hint">只影响绝对耗时与固定开销的摊薄，不改变纯传输拐点。</span>
      </label>
      <label class="pdbc-field">
        <span class="pdbc-label">Mooncake 每请求基础开销 A_M <em data-pd-out="am">0.0 ms</em></span>
        <input data-pd-input="am" type="range" min="0" max="20" step="0.5" value="0" aria-label="Mooncake 每请求基础开销" />
        <span class="pdbc-hint">proxy 前置、等 P 的完整 HTTP 回包与延迟释放、D 调度、元数据与传输提交轮询、下一个调度步、1-token forward 与采样等。</span>
      </label>
      <label class="pdbc-field">
        <span class="pdbc-label">UCM 每请求基础开销 A_U <em data-pd-out="au">0.0 ms</em></span>
        <input data-pd-input="au" type="range" min="0" max="20" step="0.5" value="0" aria-label="UCM 每请求基础开销" />
        <span class="pdbc-hint">Store 查找与可见性轮询、prefix 到 delta 的探测步、多 rank 屏障、尾段 forward 与采样等；并行重叠省下的计算可以把它压到比 A_M 小。</span>
      </label>
      <label class="pdbc-check">
        <input type="checkbox" data-pd-input="h2d" aria-label="命中块仍需 H2D 拷贝" />
        <span>命中块仍需 H2D 拷贝（D Host Cache 命中，按 30 GB/s）</span>
      </label>
    </div>
    <div class="pdbc-result">
      <div class="pdbc-legend">
        <span><i class="pdbc-swatch pdbc-swatch-m"></i>Mooncake：全量 K 块 + A_M</span>
        <span><i class="pdbc-swatch pdbc-swatch-u"></i>UCM：未命中块 + A_U</span>
      </div>
      <svg class="pdbc-chart" data-pd-chart viewBox="0 0 640 330" role="img" aria-label="Mooncake 与 UCM 的 KV 传输时间随命中率变化的曲线"></svg>
      <div class="pdbc-cards">
        <div class="pdbc-card"><span>平衡命中率（含 A_M、A_U 与命中层）</span><strong data-pd-out="breakEven">72.9%</strong></div>
        <div class="pdbc-card"><span>纯传输平衡命中率（A_M=A_U=0）</span><strong data-pd-out="breakEvenPure">72.9%</strong></div>
        <div class="pdbc-card"><span>UCM / Mooncake 时间比</span><strong data-pd-out="ratio">0.37×</strong></div>
        <div class="pdbc-card"><span>传输加速比 Mooncake / UCM</span><strong data-pd-out="speedup">2.71×</strong></div>
        <div class="pdbc-card"><span>UCM 等效总吞吐（不含基础开销）</span><strong data-pd-out="effective">56.6 GB/s</strong></div>
        <div class="pdbc-card"><span>K 块总时间（Mooncake / UCM，含基础开销）</span><strong data-pd-out="times">26.07 / 9.62 ms</strong></div>
      </div>
      <p class="pdbc-verdict" data-pd-out="verdict" aria-live="polite"></p>
      <p class="pdbc-note">模型假设：Mooncake 每次搬全部 K 块，耗时 A_M + K·t_M；UCM 只搬未命中 (1−h)·K 块，耗时 A_U + K·(1−h)·t_U；每块 532 KB。A_M、A_U 是两边各自列出的每请求基础开销，平衡拐点只取决于差值 A_U − A_M；把二者设成相同值，绝对时间一起抬高而拐点不变。勾选 H2D 后，命中的 hK 块改按 30 GB/s 做 H2D 拷贝。图表为线性坐标，仅反映该模型，不代表实测。</p>
    </div>
  </div>
</div>

<style>
  .pdbc {
    margin: 2rem 0;
    padding: 1.25rem;
    border: 1px solid var(--color-border);
    border-radius: var(--radius-lg);
    background: var(--color-surface);
    color: var(--color-text);
    font-size: 0.875rem;
    line-height: 1.6;
  }
  .pdbc p {
    margin: 0;
  }
  .pdbc-head {
    display: flex;
    align-items: flex-start;
    justify-content: space-between;
    gap: 1rem;
    margin-bottom: 1rem;
  }
  .pdbc-kicker {
    color: var(--color-accent-strong);
    font-size: 0.75rem;
    font-weight: 600;
  }
  .pdbc-title {
    margin-top: 0.25rem;
    color: var(--color-text);
    font-size: 1.125rem;
    font-weight: 700;
  }
  .pdbc-reset {
    flex: none;
    padding: 0.3rem 0.8rem;
    border: 1px solid var(--color-border-strong);
    border-radius: 9999px;
    background: var(--color-surface);
    color: var(--color-text-soft);
    font-size: 0.78rem;
    cursor: pointer;
  }
  .pdbc-reset:hover {
    border-color: var(--color-accent);
    color: var(--color-accent-strong);
  }
  .pdbc-layout {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 1.25rem;
    align-items: start;
  }
  .pdbc-controls {
    display: flex;
    flex-direction: column;
    gap: 0.9rem;
    min-width: 0;
  }
  .pdbc-field {
    display: flex;
    flex-direction: column;
    gap: 0.3rem;
    color: var(--color-text);
    font-size: 0.82rem;
  }
  .pdbc-label {
    display: flex;
    align-items: baseline;
    justify-content: space-between;
    gap: 0.75rem;
  }
  .pdbc-label em {
    color: var(--color-accent-strong);
    font-style: normal;
    font-weight: 700;
    font-variant-numeric: tabular-nums;
    text-align: right;
  }
  .pdbc input[type="range"] {
    width: 100%;
    margin: 0;
    accent-color: var(--color-accent);
    cursor: pointer;
  }
  .pdbc-hint {
    color: var(--color-muted);
    font-size: 0.72rem;
    line-height: 1.5;
  }
  .pdbc-check {
    display: flex;
    align-items: flex-start;
    gap: 0.5rem;
    padding-top: 0.2rem;
    color: var(--color-text-soft);
    font-size: 0.8rem;
    line-height: 1.5;
    cursor: pointer;
  }
  .pdbc-check input {
    margin-top: 0.25rem;
    accent-color: var(--color-accent);
  }
  .pdbc-result {
    display: flex;
    flex-direction: column;
    gap: 0.65rem;
    min-width: 0;
  }
  .pdbc-legend {
    display: flex;
    flex-wrap: wrap;
    gap: 0.35rem 0.9rem;
    align-items: center;
    color: var(--color-text-soft);
    font-size: 0.75rem;
  }
  .pdbc-swatch {
    display: inline-block;
    width: 18px;
    height: 0;
    margin-right: 0.35rem;
    border-top: 2px solid;
    vertical-align: middle;
  }
  .pdbc-swatch-m {
    border-color: var(--color-info);
  }
  .pdbc-swatch-u {
    border-color: var(--color-warm);
  }
  .pdbc-chart {
    display: block;
    width: 100%;
    height: auto;
    margin: 0;
    border: 0;
    border-radius: 0;
    overflow: visible;
  }
  .pdbc-chart text {
    font-family: inherit;
  }
  .pdbc .pdbc-grid-line {
    stroke: var(--color-border);
    stroke-width: 1;
  }
  .pdbc .pdbc-axis-line {
    stroke: var(--color-border-control);
    stroke-width: 1;
  }
  .pdbc .pdbc-axis-text {
    fill: var(--color-muted);
    font-size: 11px;
  }
  .pdbc .pdbc-axis-title {
    fill: var(--color-text-soft);
    font-size: 11px;
  }
  .pdbc .pdbc-line-m {
    fill: none;
    stroke: var(--color-info);
    stroke-width: 2.4;
  }
  .pdbc .pdbc-line-u {
    fill: none;
    stroke: var(--color-warm);
    stroke-width: 2.4;
  }
  .pdbc .pdbc-area {
    fill: var(--color-success-soft);
  }
  .pdbc .pdbc-dash {
    fill: none;
    stroke: var(--color-muted);
    stroke-width: 1;
    stroke-dasharray: 4 4;
  }
  .pdbc .pdbc-dot-m {
    fill: var(--color-info);
  }
  .pdbc .pdbc-dot-u {
    fill: var(--color-warm);
  }
  .pdbc .pdbc-dot-x {
    fill: var(--color-text);
  }
  .pdbc .pdbc-chart-label {
    fill: var(--color-text);
    font-size: 11px;
    font-weight: 600;
  }
  .pdbc .pdbc-chart-sub {
    fill: var(--color-text-soft);
    font-size: 10.5px;
  }
  .pdbc-cards {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
    gap: 0.55rem;
  }
  .pdbc-card {
    padding: 0.55rem 0.7rem;
    border: 1px solid var(--color-border);
    border-radius: var(--radius-md);
    background: var(--color-page);
  }
  .pdbc-card span {
    display: block;
    color: var(--color-muted);
    font-size: 0.7rem;
    line-height: 1.45;
  }
  .pdbc-card strong {
    display: block;
    margin-top: 0.15rem;
    color: var(--color-text);
    font-size: 0.95rem;
    font-weight: 700;
    line-height: 1.45;
    font-variant-numeric: tabular-nums;
  }
  .pdbc-verdict {
    padding: 0.6rem 0.75rem;
    border-left: 3px solid var(--color-accent);
    border-radius: 0 var(--radius-md) var(--radius-md) 0;
    background: var(--color-accent-soft);
    color: var(--color-text);
    font-size: 0.82rem;
    line-height: 1.65;
  }
  .pdbc-note {
    color: var(--color-muted);
    font-size: 0.72rem;
    line-height: 1.65;
  }
</style>

<script>
  (() => {
    "use strict";

    const BLOCK_MB = 0.532;
    const H2D_GBPS = 30;
    const DEFAULTS = { hit: 90, moon: 20.9, ucm: 5.66, blocks: 1024, am: 0, au: 0, h2d: false };

    const fmt = (value, digits) =>
      new Intl.NumberFormat("zh-CN", {
        minimumFractionDigits: digits,
        maximumFractionDigits: digits,
      }).format(value);

    const fmtTime = (value) => {
      if (!Number.isFinite(value)) return "∞";
      if (value >= 1) return fmt(value, 2);
      return fmt(value, 3);
    };

    const fmtBreakEven = (value) => {
      if (!Number.isFinite(value)) return "无法追平";
      if (value <= 0) return "0% 起即胜";
      if (value > 1) return ">100%";
      return fmt(value * 100, 1) + "%";
    };

    const fmtRatio = (value) => {
      if (!Number.isFinite(value)) return "∞";
      return fmt(value, value >= 10 ? 1 : 2) + "×";
    };

    const compute = (state) => {
      const volumeMb = state.blocks * BLOCK_MB;
      const tmBase = volumeMb / state.moon;
      const tuBase = volumeMb / state.ucm;
      const th = volumeMb / H2D_GBPS;
      const h = state.hit / 100;
      const tmTotal = tmBase + state.am;
      const ucmPure = state.h2d ? th * h + tuBase * (1 - h) : tuBase * (1 - h);
      const ucmTotal = ucmPure + state.au;
      const denom = state.h2d ? tuBase - th : tuBase;
      const numerator = tuBase - tmBase + state.au - state.am;
      let breakEven = Infinity;
      if (denom > 0) breakEven = numerator / denom;
      else if (numerator <= 0) breakEven = -Infinity;
      const breakEvenPure = denom > 0 ? (tuBase - tmBase) / denom : tuBase - tmBase <= 0 ? -Infinity : Infinity;
      return {
        volumeMb,
        tmBase,
        tuBase,
        tmTotal,
        th,
        h,
        ucmPure,
        ucmTotal,
        breakEven,
        breakEvenPure,
        ratio: ucmTotal / tmTotal,
        speedup: ucmTotal > 0 ? tmTotal / ucmTotal : Infinity,
        effective: ucmPure > 0 ? volumeMb / ucmPure : Infinity,
      };
    };

    const drawChart = (svg, state, data) => {
      const W = 640;
      const H = 330;
      const L = 58;
      const R = 620;
      const T = 18;
      const B = 282;
      const u0 = state.au + data.tuBase;
      const u1 = state.au + (state.h2d ? data.th : 0);
      const topValue = Math.max(data.tmTotal, u0, u1, 1e-9);
      const niceStep = (raw) => {
        const exp = Math.pow(10, Math.floor(Math.log10(raw)));
        const f = raw / exp;
        const nice = [1, 1.5, 2, 2.5, 3, 4, 5, 6, 8, 10].find((c) => f <= c) ?? 10;
        return nice * exp;
      };
      const step = niceStep((topValue * 1.08) / 4);
      const ymax = step * 4;
      const px = (h) => L + (R - L) * h;
      const py = (v) => B - (B - T) * Math.min(v, ymax) / ymax;
      const parts = [];
      const n = (v) => v.toFixed(1);

      if (data.breakEven < 1) {
        const start = Math.max(0, data.breakEven);
        if (start < 1) {
          parts.push(
            `<rect class="pdbc-area" x="${n(px(start))}" y="${T}" width="${n(px(1) - px(start))}" height="${B - T}"/>`,
          );
        }
      }

      for (let i = 0; i <= 4; i += 1) {
        const v = step * i;
        const y = py(v);
        parts.push(`<line class="pdbc-grid-line" x1="${L}" y1="${n(y)}" x2="${R}" y2="${n(y)}"/>`);
        parts.push(
          `<text class="pdbc-axis-text" x="${L - 8}" y="${n(y + 4)}" text-anchor="end">${v === 0 ? "0" : fmtTime(v)}</text>`,
        );
      }
      for (const q of [0, 0.25, 0.5, 0.75, 1]) {
        const x = px(q);
        parts.push(`<line class="pdbc-axis-line" x1="${n(x)}" y1="${B}" x2="${n(x)}" y2="${B + 5}"/>`);
        parts.push(
          `<text class="pdbc-axis-text" x="${n(x)}" y="${B + 20}" text-anchor="middle">${Math.round(q * 100)}%</text>`,
        );
      }
      parts.push(`<line class="pdbc-axis-line" x1="${L}" y1="${T}" x2="${L}" y2="${B}"/>`);
      parts.push(`<line class="pdbc-axis-line" x1="${L}" y1="${B}" x2="${R}" y2="${B}"/>`);
      parts.push(`<text class="pdbc-axis-title" x="${(L + R) / 2}" y="${B + 38}" text-anchor="middle">命中率 h</text>`);
      parts.push(`<text class="pdbc-axis-title" x="${L}" y="${T - 5}" text-anchor="start">传输时间 (ms)</text>`);

      parts.push(
        `<line class="pdbc-line-m" x1="${px(0)}" y1="${n(py(data.tmTotal))}" x2="${px(1)}" y2="${n(py(data.tmTotal))}"/>`,
      );
      parts.push(
        `<line class="pdbc-line-u" x1="${px(0)}" y1="${n(py(u0))}" x2="${px(1)}" y2="${n(py(u1))}"/>`,
      );

      if (data.breakEven > 0 && data.breakEven < 1) {
        const bx = px(data.breakEven);
        parts.push(`<line class="pdbc-dash" x1="${n(bx)}" y1="${T}" x2="${n(bx)}" y2="${B}"/>`);
        parts.push(`<circle class="pdbc-dot-x" cx="${n(bx)}" cy="${n(py(data.tmTotal))}" r="4"/>`);
        const labelX = data.breakEven > 0.55 ? bx - 8 : bx + 8;
        const anchor = data.breakEven > 0.55 ? "end" : "start";
        parts.push(
          `<text class="pdbc-chart-label" x="${n(labelX)}" y="${n(py(data.tmTotal) - 12)}" text-anchor="${anchor}">h* ${fmt(data.breakEven * 100, 1)}%</text>`,
        );
      } else if (data.breakEven <= 0) {
        parts.push(`<text class="pdbc-chart-sub" x="${L + 8}" y="${T + 16}">UCM 全程更快</text>`);
      } else {
        parts.push(`<text class="pdbc-chart-sub" x="${L + 8}" y="${T + 16}">当前参数下 UCM 全程更慢</text>`);
      }

      const cx = px(data.h);
      parts.push(`<line class="pdbc-dash" x1="${n(cx)}" y1="${T}" x2="${n(cx)}" y2="${B}"/>`);
      parts.push(`<circle class="pdbc-dot-m" cx="${n(cx)}" cy="${n(py(data.tmTotal))}" r="4.2"/>`);
      parts.push(`<circle class="pdbc-dot-u" cx="${n(cx)}" cy="${n(py(data.ucmTotal))}" r="4.2"/>`);
      const labelAnchor = data.h > 0.72 ? "end" : "start";
      const labelX = data.h > 0.72 ? cx - 8 : cx + 8;
      parts.push(
        `<text class="pdbc-chart-sub" x="${n(labelX)}" y="${T + 16}" text-anchor="${labelAnchor}">h=${fmt(data.h * 100, 1)}%</text>`,
      );

      svg.setAttribute("viewBox", `0 0 ${W} ${H}`);
      svg.innerHTML = parts.join("");
    };

    const setup = (root) => {
      const state = { ...DEFAULTS };
      const output = (name) => root.querySelector(`[data-pd-out="${name}"]`);
      const inputs = {};
      root.querySelectorAll("[data-pd-input]").forEach((el) => {
        inputs[el.dataset.pdInput] = el;
      });
      const chart = root.querySelector("[data-pd-chart]");

      const syncInputs = () => {
        inputs.hit.value = state.hit;
        inputs.moon.value = state.moon;
        inputs.ucm.value = state.ucm;
        inputs.blocks.value = state.blocks;
        inputs.am.value = state.am;
        inputs.au.value = state.au;
        inputs.h2d.checked = state.h2d;
      };

      const render = () => {
        const data = compute(state);
        output("hit").textContent = fmt(state.hit, 1) + "%";
        output("moon").textContent = fmt(state.moon, 1) + " GB/s";
        output("ucm").textContent = fmt(state.ucm, 2) + " GB/s";
        output("blocks").textContent = `${state.blocks} 块（约 ${fmt(data.volumeMb, 1)} MB）`;
        output("am").textContent = fmt(state.am, 1) + " ms";
        output("au").textContent = fmt(state.au, 1) + " ms";
        output("breakEven").textContent = fmtBreakEven(data.breakEven);
        output("breakEvenPure").textContent = fmtBreakEven(data.breakEvenPure);
        output("ratio").textContent = fmtRatio(data.ratio);
        output("speedup").textContent = fmtRatio(data.speedup);
        output("effective").textContent = Number.isFinite(data.effective)
          ? fmt(data.effective, 1) + " GB/s"
          : "∞";
        output("times").textContent = `${fmtTime(data.tmTotal)} / ${fmtTime(data.ucmTotal)} ms`;

        const diff = Math.abs(data.tmTotal - data.ucmTotal);
        const hText = fmt(state.hit, 1) + "%";
        let verdict;
        if (data.ucmTotal <= data.tmTotal) {
          if (Math.abs(data.ratio - 1) < 0.004) {
            verdict = `当前 h=${hText}：UCM ${fmtTime(data.ucmTotal)} ms，Mooncake ${fmtTime(data.tmTotal)} ms，基本持平（UCM / Mooncake = ${fmtRatio(data.ratio)}）。`;
          } else {
            verdict = `当前 h=${hText}：UCM ${fmtTime(data.ucmTotal)} ms，Mooncake ${fmtTime(data.tmTotal)} ms，省 ${fmtTime(diff)} ms（${fmtRatio(data.speedup)} 加速）。`;
          }
        } else {
          let need;
          if (!Number.isFinite(data.breakEven) || data.breakEven > 1) {
            need = "按当前模型即使 100% 命中也无法追平，需要降低 A_U − A_M、提高 UCM 带宽，或让命中块留在 D HBM";
          } else if (data.breakEven <= 0) {
            need = "检查输入";
          } else {
            need = `按当前模型命中率不低于 ${fmtBreakEven(data.breakEven)} 才能追平`;
          }
          verdict = `当前 h=${hText}：UCM ${fmtTime(data.ucmTotal)} ms，比 Mooncake 的 ${fmtTime(data.tmTotal)} ms 多 ${fmtTime(diff)} ms；${need}。`;
        }
        output("verdict").textContent = verdict;
        drawChart(chart, state, data);
      };

      Object.entries(inputs).forEach(([key, el]) => {
        el.addEventListener("input", () => {
          if (key === "h2d") {
            state.h2d = el.checked;
          } else {
            state[key] = Number(el.value);
          }
          render();
        });
      });

      const reset = root.querySelector("[data-pd-reset]");
      if (reset) {
        reset.addEventListener("click", () => {
          Object.assign(state, DEFAULTS);
          syncInputs();
          render();
        });
      }

      syncInputs();
      render();
    };

    const init = () => {
      document.querySelectorAll("[data-pd-calculator]").forEach(setup);
    };

    if (document.readyState === "loading") {
      document.addEventListener("DOMContentLoaded", init);
    } else {
      init();
    }
  })();
</script>

默认值下，组件的结论和上面手算一致：72.92% 的纯传输拐点；90% 命中时 UCM 传输时间为 9.62 ms，Mooncake 为 26.07 ms，2.71 倍加速。把 UCM 带宽拖到 10 GB/s，拐点降到 52.2%；勾选 H2D 后，90% 命中从 2.71 倍缩到几乎打平。把块数 K 拖到 128，给 UCM 设 `A_U=5 ms`、Mooncake 保持 `A_M=0`，拐点会升到 114.5%，此时 100% 命中也无法在模型里追平；若把 `A_M` 和 `A_U` 都设成 5 ms，绝对时间各多 5 ms，但拐点仍在 72.9%。这些交互值都由同一组公式即时计算，可以拿来对参数做灵敏度检查。

## 几条可以带走的判断

1. 按“Mooncake 全量拉取、UCM 只搬未命中增量”的口径，纯传输的盈亏平衡命中率是 `1 − 5.66/20.9 = 72.92%`。90% 命中对应 2.71 倍传输加速、省 63.1% 传输时间；80% 只有 1.35 倍；70% 时 UCM 反而慢 10.8%。
2. Mooncake 的 20.9 GB/s 已到双 100GE 线速的 84%，靠硬件继续提速的空间很小。UCM 的 5.66 GB/s 只用了 PCIe x16 的 19%，瓶颈在 Store 软件路径与 532 KB 粒度的开销。UCM 有效吞吐提到 10 GB/s，拐点降到 52.2%；提到 15 GB/s，降到 28.2%。
3. 72.92% 只在命中块已经位于 D 的 HBM、无需再搬运时成立。命中块如果停在 D 的 Host Cache，仍要走 30 GB/s 的 H2D，拐点抬到约 89.9%，90% 命中仅约打平，最大加速约 1.44 倍；如果命中只在共享 Store 的 Posix 层，字节没有减少，UCM 单位字节始终慢 3.69 倍。若 Mooncake 的 D 也有本地 APC 命中，两边的传输量同时缩减，这个不对称拐点也不再直接适用。
4. 上下文长度不改变固定带宽模型下的 72.92%，但两边各自的每请求基础开销 `A_M`、`A_U` 让拐点变成 `72.92% + (A_U − A_M)/(K × 93.99 µs)`。Mooncake 的基础开销并不为零，只是决定门槛的是差值；两边相等时拐点不变、绝对时间一起抬高。长上下文把差值摊薄到接近 72.9%，短 prompt 可能把拐点推到 100% 以上；命中还按整块计，K 小时命中率呈离散台阶。
5. 单块大小会改变有效带宽：`t = α + B/R`，UCM 的每块固定开销 `α_U` 更大，小块对 UCM 更不利，大块能摊薄开销、降低拐点，代价是命中粒度变粗和部分块浪费。这需要用至少两个块大小实测来分离 `α` 与 `R`。

## 参考资料

- [Mooncake Transfer Engine 设计文档](https://raw.githubusercontent.com/kvcache-ai/Mooncake/main/docs/source/design/transfer-engine/index.md)：Segment/BatchTransfer、拓扑感知选路、RDMA 切片、多网卡并发。
- [Mooncake: A KVCache-centric Disaggregated Architecture for LLM Serving (TOS 2025)](https://madsys.cs.tsinghua.edu.cn/publication/mooncake-a-kvcache-centric-disaggregated-architecture-for-llm-serving/ToS2025-Qin.pdf)：传输引擎在不同网卡配置下的带宽（4×200Gbps 约 87 GB/s，8×400Gbps 约 190 GB/s，GPU 平台数据）。
- [Atlas 800I A2 推理服务器产品页](https://e.huawei.com/cn/products/computing/ascend/atlas-800i-a2)与[昇腾 AI 大模型推理解决方案](https://e.huawei.com/marketingcloud/pep/asset/20000001/Material/744857c25fe4438b97c85ed15fd79d1a/M3T1A669N1162432897309413660/%e5%a4%a7%e6%a8%a1%e5%9e%8b%e6%8e%a8%e7%90%86%e8%a7%a3%e5%86%b3%e6%96%b9%e6%a1%88R24_0-%e5%bd%a9%e9%a1%b5_25H2_.pdf)：8×200GE RoCE v2、HCCS Full Mesh 392 GB/s、800 / 1600 GB/s 片上带宽。
- [DeepSeek-V4.1-Flash vLLM recipe](https://recipes.vllm.ai/deepseek-ai/DeepSeek-V4.1-Flash)：Mooncake RDMA、per-tensor FP8 KV cache 的部署参照。
- UCM 仓库 `feature/ucm-pd` 分支 `7769a03a`：`ucm/pd/ucm_pd_disaggregation_example.py`、`ucm/integration/vllm/pd_parallel_load.py`、`ucm/integration/vllm/hma_connector.py`、`ucm/integration/vllm/ucm_connector.py`；vllm-ascend `main` `f5990484`：`vllm_ascend/distributed/kv_transfer/kv_p2p/mooncake_connector.py`、`mooncake_hybrid_connector.py`、`mooncake/pull_worker.py`、`mooncake_sfa/`。
