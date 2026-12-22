---
title: "把 SWE-bench 接进 Argus：一个独立服务、一个 Runner 和一路踩过的坑"
description: "SWE-bench Verified 有 500 道题、500 个镜像，Argus 的 Runner 却是一个镜像一个 Pod。记录把评测拆成独立服务、把解题和判分并进单个 Runner 的设计取舍，以及真实集群里暴露出的问题和它们的根因。"
publishedAt: "2026-12-22"
category: 项目笔记
tags:
  - Argus
  - SWE-bench
  - Kubernetes
  - LLM 性能测试
  - 架构设计
draft: false
featured: true
---

SWE-bench Verified 有 500 道题，每道题一个预构建镜像。官方那套镜像的压缩层合计约 621 GiB，我们实际用的压缩镜像集下载只要 5 GB，落盘约 12 GB。Argus 的 Runner 是另一套模型：一个注册镜像、一个 Job、一个 Pod，单个 Task 最多 200 个 runner 且严格串行。

把链路搭通只花了一半时间。另一半花在真实集群暴露出来的一串问题上：权限少一个 verb、一次 SQLite 锁等待、一个第三方 SDK 的调试横幅，都会让一批实例静默变成 infra failure。

## 一、运行原理

Argus 是一个 LLM 服务测试编排平台。提交一个 Task，平台按 `runner.yaml` 创建 Job，Runner 跑完把 `result.json` 写进共享存储，平台归档并在页面上展示。

SWE-bench 的评测单位是实例。每个实例有自己的镜像、自己的测试脚本、自己的判分结果。上游 harness 用线程池并行跑实例，命令行参数 `max_workers` 默认 4，单实例超时默认 1800 秒。

接入之后的形态是一个 Runner 加一个独立服务。

![图 1 一次 Task 的调用关系：Runner 只发 HTTP 和模型请求，K8s 对象全部由 swe-bench-service 创建](/img/041-argus-swe-bench/fig-01.svg)

Runner 在一次执行里做三件事。

| 动作 | 在哪执行         | 产物                     |
| ---- | ---------------- | ------------------------ |
| 解题 | 实例 rollout Pod | `predictions.jsonl`      |
| 判分 | 实例 eval Job    | `raw/results.json`       |
| 观测 | Runner 内嵌代理  | `raw/llm-requests.jsonl` |

解题用 mini-swe-agent。它每一步都要在环境里执行一条 bash 命令再看输出，所以服务提供 `rollout-sessions` 接口：建一个实例镜像的 Pod，然后通过 `pods/exec` 执行每条命令。

判分交给同一个服务。Runner 把 predictions 提交过去，服务为每个实例建一个 Job 跑官方测试，用固定版本的上游 harness 判分。

观测靠 Runner 进程内的性能代理。它只监听回环地址，把流式模型请求转发到真实模型网关，顺手记下 TTFT、TPOT 和 token 用量。

## 二、材料与口径

下面提到的位置都能对回仓库。

- 上游源码：SWE-bench 仓库固定快照 `02e7a74ffd0b707aab73d203fe87bdc7c76afc8e`（v5.0.2）的 `swebench/harness/run_evaluation.py` 与 `docs/reference/harness.md`。
- 数据集：`SWE-bench/SWE-bench_Verified`，revision `78f471bf655a3137b2e8a75af1501690ec009ec3`，500 行，parquet 6,304,616 字节。
- 官方 `swebench/` 实例镜像在镜像站的实测（2026-12-21）：500 个实例镜像里读到 488 个 manifest，12 个被限流；压缩层中位 1.16 GB，合计 606.3 GiB，按均值外推到 500 个约 621 GiB。
- 实例镜像来源：LogicStar 的 [SWE-Bench-Verified-Compressed](https://huggingface.co/LogicStar/SWE-Bench-Verified-Compressed)。上游 README 写的口径是 5 GiB 传输、31 GiB 存储，官方镜像是约 100 GiB 传输、206 GiB 存储；镜像名沿用 `sweb.eval.x86_64.<repo>_1776_<instance>`，仓库名换成 `logicstar/`。我们环境实测下载约 5 GB、落盘约 12 GB，和 README 的 31 GiB 差在哪里没有核对。
- Argus 侧：`docs/research/` 下三份调研（可行性、服务设计、性能代理），`docs/runbook/release-0.18.0.md` 到 `release-0.19.5.md`，以及 issue #415 到 #427。
- 本机探针：kind 7 节点 v1.33.1，Podman 6.2.1。

没有复现的部分单独写清楚。

- 真实 Verified 500 题与官方 harness 的逐实例等价性没有验收，压缩镜像集和官方镜像的逐实例差异也没有单独比对。
- 公开镜像站匿名拉取官方实例镜像被限流，实例镜像要走内网镜像仓。
- 真实内网只验证了单实例任务和并发任务，500 实例全量跑停在解题阶段。

## 三、场景：三条裸路各自撞在哪里

![图 2 左边是试过的三条裸方案，中间是撞上的失败，右边是对应的解法和落点](/img/041-argus-swe-bench/fig-02.svg)

第一条路是每个实例注册成一个 Runner，再用一个 Task 串起来。500 个实例要 500 个注册定义，单 Task 上限 200 个 runner，而且平台没有实例级的状态、重试和汇总。这是把数据集实例硬塞进平台的管理对象。

第二条路是在 Runner Pod 里跑 Docker 或 Podman。本机 kind 上做了四组探针。

| 探针            | 结果                             |
| --------------- | -------------------------------- |
| privileged DinD | restricted 策略直接拒绝          |
| rootless Podman | 无法 re-exec，退出码 125         |
| 放宽 seccomp    | 缺 subuid 范围，内层镜像解包失败 |
| 换镜像自带 UID  | `newuidmap` 被禁                 |

这四组探针说明的是默认 Runner 安全边界下走不通。实例镜像以 root 运行、要写 `/testbed`，上游当前版本还加了 `SYS_ADMIN`，跟只读根、非 root、禁止提权的基线直接冲突。

第三条路是给 Runner 发 K8s 凭据，让它自己建 Pod。实例镜像来自数据集，评测时执行的代码是模型生成的补丁，两者都属于不可信执行物。把控制面权限交给它们，等于让被测代码决定自己能不能跑。

三条路撞在同一个地方：执行单位是实例，管理单位是 Task，权限不能落到执行侧。

## 四、产品设计：从失败点推能力

把失败点翻译成能力清单。

1. 一个 Task 仍然只对应一个 runner 执行记录和一份 `result.json`。
2. K8s 权限只在一个组件手里，限定在专用 namespace 和一组固定的 verbs。
3. 实例级状态、重试和清理放在服务里，平台表结构不动。
4. 解题和判分在同一个 Runner 内串起来，不跨 Runner 传递文件。
5. LLM 性能指标和 SWE-bench 质量指标进同一份结果。
6. rollout Pod 在 Runner 异常退出后要有补偿清理。
7. 服务地址和凭据由管理员维护，提交 Task 的人不感知。

工程约束有三条。服务 API 要稳定，Runner 只依赖 HTTP 契约，以后换实现不影响 Runner。两侧都要能脱离真集群测试，Runner 用 stub 服务，服务用假的 K8s 后端。起步要能跑，单副本加 SQLite 就够，Chart 里默认关闭，按需开启。

明确的非目标也写下来：不改 Argus 的状态机、表结构和 Executor，不做服务多副本与选主，不把 500 个实例暴露成 500 个 runner，不在平台里再建一套监控系统。

验收标准要能逐条断言。

| 场景                      | 期望                                  |
| ------------------------- | ------------------------------------- |
| 只填 runner input 的 Task | 不需要 env 和 secrets 就能跑          |
| rollout                   | 每条命令在实例 Pod 的 `/testbed` 执行 |
| 评测                      | 每实例一个 Job，默认 4 个并行         |
| 实例 Pod                  | 拿不到 SA token                       |
| 取消                      | Job 和 Pod 清空                       |
| 结果                      | 一份 `result.json` 两种指标           |
| 重启服务                  | 已完成实例不重跑，残留 Pod 被回收     |

## 五、架构设计：每一层从约束推导

![图 3 四层调用自上而下：平台编排、Runner、服务、执行，K8s API 只出现在服务层](/img/041-argus-swe-bench/fig-03.svg)

### 5.1 权限切一刀

如果把 K8s 凭据发给 Runner，所有 Runner 镜像都获得了建 Pod 的能力，平台现有的权限边界就没了。所以服务独占 K8s API，Runner 只调 HTTP。

判断标准有两条。把服务的 Role 删掉，Runner 一步也走不下去；把 Runner 的 SA token 关掉，整条链路照跑。

### 5.2 解题也走服务

一次性评测可以用 initContainer 把脚本注入共享卷，主容器自己跑完。解题不行，mini-swe-agent 是交互式的，每一步都要看上一条命令的输出。服务因此提供 `pods/exec`，这条权限是显式接受的，范围限定在专用 namespace。

### 5.3 观测内嵌进 Runner

第一版把性能代理做成独立部署，Runner 把模型请求发给它，它再转发到上游。问题在于多一个 Deployment、多一套鉴权、多一个 upstream 配置，trace 还要跨进程取。

第二版把代理放进 Runner 进程，监听回环地址的随机端口。这样每个 Runner 只看得到自己的请求，`AG_SERVED_URL` 直接填真实模型网关，鉴权由 Runner 原样转发。

判断标准是删掉它会怎样。删掉内嵌代理，`llm_*` 指标就没了；删掉独立部署，链路不受影响。

### 5.4 默认值归管理员

中间有一版把服务地址和 token 做成提交期必填，缺了就报校验错误。这两个值不随 Task 变化，让每个提交的人都填一遍没有意义。

现在控制面多了一个管理员配置 `AG_RUNNER_ENV_DEFAULTS_JSON`，Chart 启用服务时自动生成默认地址。token 由管理员登记一次凭据引用，平台在提交时自动绑定。Task 级的 env 仍然可以覆盖，留给排障用。

### 5.5 并发

服务每个调度周期按 `running < max_parallel` 循环建 Job。默认 4，全局 Pod 上限和请求上限后来都提到 500。

要区分两个阶段。解题在单个 Runner 里逐实例串行，评测才并行。默认 4 指的是评测阶段。

### 5.6 报告

报告是自包含 HTML，没有脚本和外部字体，平台用 `sandbox=""` 的 iframe 预览。500 个实例的报告有 303 KB，所以主要区块都要能折叠。iframe 里的相对链接没有 base，也不带鉴权头，所以产物链接在服务端改写成短时签名链接。

## 六、实现：版本顺序即依赖顺序

| 版本   | 主题                     | 关键选择           |
| ------ | ------------------------ | ------------------ |
| 0.18.0 | 服务与两个 Runner        | 先把评测链路做通   |
| 0.18.1 | 合并成单个 Runner        | 不跨 Runner 传文件 |
| 0.18.2 | 解题改走 K8s Pod         | 用 `pods/exec`     |
| 0.18.3 | 更名 `swe-bench`         | 参数收敛           |
| 0.18.4 | 读 Job 主资源            | 绕开 `jobs/status` |
| 0.19.0 | 代理内嵌、实时日志流     | 少一个部署         |
| 0.19.1 | 提交期校验等五项         | 问题拦在提交阶段   |
| 0.19.2 | 日志噪声、并发回归       | 抑制调试横幅       |
| 0.19.3 | 管理员默认值             | 用户不填 env       |
| 0.19.4 | RBAC、探针根因、500 并发 | WAL 只设一次       |
| 0.19.5 | GC、折叠、签名链接       | 服务端改写链接     |

几个关键选择补一句原因。

服务的状态用 SQLite 起步，评测用幂等键 `task_id:attempt_no:runner_seq`，重试请求命中已有记录就不会重复建 Pod。

每个实例的脚本包用 ConfigMap 挂进去，上限 900000 字节。设计文档里留了换成共享卷的口子，大数据集下 ConfigMap 不合适。

判分在服务侧做，不在实例容器里。被测代码不可信，不能让它决定自己是否 resolved。

实例镜像的仓库前缀由服务统一改写成内网镜像仓，Runner 只传一个可选的前缀参数。压缩镜像集的命名规则与官方一致，只换了仓库名，前缀重写不用改。

Runner 镜像的构建上下文改成仓库根目录，把性能代理的包打进去。

![图 4 一次运行经过的六站，每站下方是这一步留下的产物；解题逐实例串行，评测并行](/img/041-argus-swe-bench/fig-04.svg)

## 七、验证

### 设置

本地验证的对象是完整的真实链路：kind 集群、真实的服务镜像、真实的 Runner 容器、真实的模型网关（`deepseek-v4-flash`）。命令如下。

```powershell
python -m unittest discover -s tools/swe-bench-service/tests -p 'test_*.py'
$env:SWE_BENCH_TEST_TOKENIZER='<本地 tokenizer 目录>'
python runners/swe-bench/tests/test_runner.py -v
python runners/swe-bench/tests/test_report.py -v
python tools/swe-bench-perf-proxy/tests/test_proxy.py -v
cd server; go test ./internal/orchestrator ./internal/api
helm lint deploy/charts/argus -f deploy/charts/argus/values-production.example.yaml
```

观察四个指标：resolved 与 infra failure 的比例、被代理记录的模型请求数、探针有没有失败事件、namespace 里有没有残留 Pod。

### 过程

先跑服务单测，因为改动集中在调度、状态库和 rollout 管理这三处，fake 后端就能覆盖。Runner 的宿主端到端测试用 stub 服务和 mock 模型，专门验证内嵌代理和评测合并。kind 上的真实链路验证 `pods/exec`、Job 创建和官方判分。Helm 渲染单独跑一遍，因为 RBAC 和默认值只存在于模板里，代码测试看不到。

### 结果

| 验证                           | 结果                                        |
| ------------------------------ | ------------------------------------------- |
| 本地 kind 加真实模型（0.18.4） | 3 个合成任务 3/3 resolved，17 次模型请求    |
| 真实内网（0.19.4）             | 单任务与两个并发任务各 resolved 1/1，无 403 |
| 500 实例全量（0.19.0）         | 解题阶段提交 26/500，报告 303 KB            |
| 服务单测（0.19.5）             | 30 项通过，2 项跳过                         |
| PR #428 的 CI                  | 9 个 job 全绿                               |

PR #428 的 CI 耗时取自 Actions 的 run 记录。

| Job                              | 结果 | 耗时  |
| -------------------------------- | ---- | ----- |
| go build / vet / test（含真 PG） | pass | 3m3s  |
| web 类型检查 / 构建 / Playwright | pass | 6m3s  |
| 契约（spec 侧）                  | pass | 23s   |
| gofmt / 契约工具构建             | pass | 25s   |
| Helm chart lint / 渲染           | pass | 7s    |
| 本地 kind 清单可渲染             | pass | 7s    |
| 构建验证（amd64，不推送）        | pass | 5m21s |
| 构建验证（swe-bench Runner）     | pass | 1m11s |
| 发现 Runner 与镜像矩阵           | pass | 6s    |

### 成本

本地 kind 那次真实模型运行记录了 17 次模型请求。真实内网的三次任务和 500 实例全量跑的请求数与费用没有记录，这里不估算。存储上最大的一项是实例镜像：官方那套压缩层约 621 GiB，我们用的压缩镜像集下载约 5 GB、落盘约 12 GB，存储占用小了一个数量级以上，同步到内网镜像仓的成本可以接受。

## 八、复盘：几个共同的错误假设

![图 5 左栏是真实集群里暴露的问题和根因，右栏是修法和落点文件](/img/041-argus-swe-bench/fig-05.svg)

### 权限声明等于实际调用

两次 RBAC 故障都是这一类。

0.18.3 的服务读 Job 状态时调 `read_namespaced_job_status`，Role 里只有 `jobs` 的 get，没有 `jobs/status` 子资源权限。真实集群上 reconcile 一直报错，评测永远停在 running。改读主资源 `read_namespaced_job` 就够了，权限不用加。

0.19.3 的服务建 ConfigMap 时被拒，理由是 `cannot list configmaps`。Role 里写了 create、get、update、delete，少了 list。补上之后评测恢复正常，同时加了一个读 Chart 模板的断言测试。

本机 kind 加 `kubectl auth can-i` 全部通过，真实集群照样拒绝。RBAC 要按客户端实际调用的资源和动词逐条核对，模板层面要有测试兜住。

### async 路由不会阻塞

0.19.1 把 `/readyz` 改成异步路由，把日志读取挪进线程池。真实集群上探针仍然报 `context deadline exceeded`。

根因在状态库。每次新建 SQLite 连接都执行 `PRAGMA journal_mode=WAL`，后台调度线程持有写事务时这条语句会等锁，而调用点在 uvicorn 的事件循环上。事件循环一卡，`/healthz` 和 `/readyz` 一起没有响应。

修法分三层。WAL 只在初始化时设一次。探针走独立线程池，等待有界。遇到短暂 busy 时返回 200 并标注 `db=busy`，只有真实故障才返回 503。

事件循环上不能留任何可能等锁的调用。探针对瞬时争用要降级，不能把它报成故障。

### 第三方 SDK 的默认行为无害

三个问题都出在 litellm 的默认行为上。

模型请求 404：上游地址末尾带 `/v1` 时被拼成 `/v1/v1`。规范化 upstream base 之后两种写法都能用。

错误率虚高：流式响应已经收到 `finish_reason`，litellm 正常关闭连接，代理把这次请求记成 `client_disconnected`。识别到完成信号后按正常完成记录，错误统计才回到真实值。

日志噪声：provider 解析失败时 litellm 直接往 stdout 打印 `Provider List` 横幅，日志里反复出现。关掉调试信息后横幅消失。

只验证 happy path 会漏掉这些。SDK 的默认输出和默认错误分类要逐个核对。

### 平台替用户做完了决定

把服务地址和 token 标成必填，是替用户做了一个不该做的决定。真实的评测用户只需要填模型服务和 runner input。这两个值改成管理员维护之后，提交阶段的校验错误也变成了管理员该处理的配置缺失。

并发默认值也有类似的问题。默认 4 指的是评测并发，解题是串行的。500 实例那次全量跑只提交了 26 个实例，瓶颈在解题。把评测并发调大对全量吞吐没有帮助。

### 收尾动作一定会发生

rollout Pod 没有 ownerReference，清理只靠 Runner 显式调 DELETE。Runner 崩溃、DELETE 返回错误、服务重启，三种情况都会留下永久残留。现在服务按标签列出托管的 rollout Pod，超过空闲 TTL 的删掉，启动时先扫一遍。

平台侧采集 Runner 日志也是同样的形状。原来只在 Job 终态后读一次 stdout，运行中的任务在页面上看不到日志。现在启动时就挂一个 follower 边跑边写，终态时不再重复采集。

报告里的相对链接同理。iframe 用 `srcDoc` 渲染，相对链接没有 base，普通链接也不带平台的鉴权头。服务端在返回报告时把相对链接改写成短时签名链接，只授权单个文件，15 分钟过期。

### 报告再长也能滚

500 个实例的报告有 303 KB，原来只有逐请求明细能折叠。现在实例、质量评测、性能、逐请求、运行信息各自是一个折叠区块，大列表默认收起，KPI 留在顶部。

## 九、收尾

评测侧已经能并行，默认 4，上限 500。真正的瓶颈在解题：单个 Runner 逐实例跑，500 实例那次只提交了 26 个。要提高全量吞吐，要动的是解题并行（多个 Runner，或者服务侧并行解题），评测并发再调大也没有用。

500 题与官方 harness 的逐实例等价性还没有验收，这条仍然是上线前的 Go/No-Go 项。
