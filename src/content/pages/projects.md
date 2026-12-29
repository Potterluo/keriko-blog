---
title: 项目
description: 我在做的开源项目：LLM 服务评测编排平台 Argus、制品摆渡平台 MirrorX，以及压测与工具链。
---

这里列出我主要在做的项目。大部分围绕 LLM 推理基础设施：怎么把评测编排成一条流水线，怎么把镜像和模型制品搬进内网，怎么在没有 GPU 的地方压测推理栈。

---

## 主力项目

### Argus

[ucm-system/Argus](https://github.com/ucm-system/Argus) · Go · [文档](https://ucm-system.github.io/Argus/)

LLM 服务评测编排平台，原名 TestPlane。提交一个 Task，平台按 `runner.yaml` 创建 Kubernetes Job，Runner 跑完把 `result.json` 写进共享存储，平台归档并在页面上展示。测试算法归 Runner，资源调度归 Kubernetes，平台只编排和记录事实。

- Task 编排：deploy 与 service 二选一，Runner 严格串行，支持预检、取消、整 Task 重试和清理重放
- Runner Registry：周期扫描 `runner.yaml`，版本内容钉死，输入支持 JSONL、YAML、text
- Agent 接口：REST 加 SSE、`argus` CLI、17 个 MCP 工具，PAT 机器凭据加统一 RBAC
- 部署：Helm 是受支持的生产形态，kustomize 清单用于本地 kind 调试

SWE-bench Verified 的 500 道题已经接进同一条流水线，一路踩过的坑写在[把 SWE-bench 接进 Argus](/posts/041-argus-swe-bench-integration)里。v2 把 deploy 和 clean 赶出平台的过程见[Argus v2](/posts/034-argus-v2-design-evolution)，认证从抠 Cookie 换成 PAT 的过程见[Argus 的认证演进](/posts/039-argus-auth-pat)。

---

### MirrorX

[ucm-system/mirrorx](https://github.com/ucm-system/mirrorx) · Python + TypeScript · [GHCR 镜像](https://github.com/ucm-system/mirrorx/pkgs/container/mirrorx)

基于 skopeo 的统一制品摆渡平台。最初只做镜像同步，现在管三类制品：镜像、模型、离线镜像包。

- 同步：单次、cron 定时、仓库级批量（与目标侧增量对比，逐标签展开子任务）
- 慢链接：断点续传、推送前预检、进程组级取消、多网卡出口代理
- 模型制品库：Hugging Face 与 ModelScope 双平台发现、下载、异步完整性校验
- 离线镜像包：探测架构后导出 tar 加 OCI layout 加 sidecar，只导出、不回推
- 部署：单容器 All-in-one，发布 linux/amd64 与 linux/arm64 双架构镜像

---

## 评测与压测

### GPT-Zero

[Potterluo/GPT-Zero](https://github.com/Potterluo/GPT-Zero) · Python · [PyPI](https://pypi.org/project/openai-mock/) · [文档](https://potterluo.github.io/GPT-Zero/)

纯离线的 mock 推理服务。一套引擎同时支持 OpenAI Chat Completions、OpenAI Responses、Anthropic Messages 三种调用形式，JSON 与 SSE 都覆盖，每个协议都有真实的 fake 工具调用。

它复现的是可观测行为：token 计数、TTFT 与 TPOT、排队、缓存命中、工具调用帧、成功率。推理栈、网关、调度器和监控面板因此可以在没有 GPU 的环境里被压测和回归。

---

### ClawPerf

[ucm-system/ClawPerf](https://github.com/ucm-system/ClawPerf) · Python · [PyPI](https://pypi.org/project/clawperf/) · [文档](https://ucm-system.github.io/ClawPerf/)

面向 Agent 场景的 LLM 服务压测工具，基于 EvalScope 的 perf 基础设施。七个模式：`scenario` 多轮长上下文、`hitrate` 受控前缀命中率、`slo` 延迟预算下的最大用户数、`agent` 真实工具调用、`trace` 块级前缀缓存模拟加真实回放、`record` 录制代理、`replay` 按 live 历史回放。

这几种搬法各自把成本付在哪，写在[同一份会话，三种搬法](/posts/033-agentx-vs-clawperf)里。

---

## 其他项目

- [docker-pull-tar](https://github.com/Potterluo/docker-pull-tar)：不装 Docker 和 Python 也能拉镜像，断点续传、多架构、SHA256 校验。[详细介绍](/posts/docker-pull-tar)
- [KVCache-calculator-Skill](https://github.com/Potterluo/KVCache-calculator-Skill)：KV Cache 显存计算，支持 MLA、GQA、MHA、Hybrid，输入模型参数就能算清部署要多少显存
- [API2MCP](https://github.com/Potterluo/API2MCP)：把任意 REST API 封装成标准 MCP 服务，带 Web 管理界面和 SSE 流式
- [MCPS2ONE](https://github.com/Potterluo/MCPS2ONE)：用小模型挑出最相关的 MCP 工具，给主模型省下约 90% 的 token
- [MultiUserClaw](https://github.com/Potterluo/MultiUserClaw)：多用户 LLM 聊天 Bot，支持微信、钉钉、飞书，带权限和额度管理
- [PrefixBench 数据集](https://modelscope.cn/datasets/keriko/PrefixBench)：长序列前缀复用评测，31,255 条样本覆盖 8K 到 128K 五个级别。[设计说明](/posts/006-prefix-bench)

KV Cache 这条线上还有 [unified-cache-management](https://github.com/ModelEngine-Group/unified-cache-management)（上游 ModelEngine-Group，我在里面有 22 次提交），持久化与复用的设计演进在[UCM 系列](/posts/018-ucm-v2-interface-design)里逐篇写过。

---

## 项目矩阵总览

| 项目                     | 类型     | 核心解决的问题       |
| ------------------------ | -------- | -------------------- |
| Argus                    | 平台     | LLM 服务评测编排     |
| MirrorX                  | 平台     | 镜像与模型制品摆渡   |
| GPT-Zero                 | 服务     | 离线 mock 推理服务   |
| ClawPerf                 | CLI 工具 | Agent 场景压测       |
| docker-pull-tar          | CLI 工具 | 无 Docker 环境拉镜像 |
| KVCache-calculator-Skill | 工具     | KV Cache 显存计算    |
| API2MCP                  | 服务     | REST API 转 MCP      |
| MCPS2ONE                 | 服务     | MCP 工具 token 优化  |
| MultiUserClaw            | Bot      | 多用户 LLM 聊天      |
| PrefixBench              | 数据集   | 前缀复用性能评估     |

---

更多项目可以在我的 [GitHub](https://github.com/Potterluo) 找到。欢迎提 Issue 和 PR，一起让它们更好用。
