---
title: "在无外网的交付验收工具里塞进一个 Agent Harness：设计、取舍与踩坑"
description: "客户机房没有外网，排障全靠翻日志，但现场天然有被测的 OpenAI 兼容 LLM 接口。记录给 ucm-accept 2.0.0 加上内置纯 Python 排障 Harness、vdbench 慢盘分析以及 Docker 内置 pi / pi-web 工具箱的架构取舍与实机验证。"
publishedAt: "2026-12-31"
category: 项目笔记
tags:
  - Agent Harness
  - UCM
  - 离线排障
  - vdbench
  - Docker
draft: false
featured: true
---

客户机房绝大多数没有外网。交付 `ucm-accept` 做推理加速验收时，最消耗时间的环节往往发生在压测之前：宿主机代理把内网请求劫持成 502，容器访问宿主机忘了加 `host.docker.internal`，`/data/outputs` 对 uid 999 不可写，或者挂载的 NFS 共享存储延迟飙到 80 ms 把 KV Cache 落盘拖慢。

离线工具平时想接入 AI 排障没有条件，但 `ucm-accept` 有一个天然前提：它要测的对象本身就是一台 OpenAI 兼容的 LLM 推理服务（vLLM、SGLang 或 TGI）。模型接口就在手边，问题变成怎么把一个 Agent Harness 塞进交付验收工具里，同时不破坏客户机房的安全红线和现有的五端交付链。

本文基于 `ucm-accept` v2.0.0（提交 `34c9c31`）的实际实现与实机测试记录整理，参考了 [Potterluo/mini-agent-harness](https://github.com/Potterluo/mini-agent-harness) 的分层思路、[HKUDS/nanobot](https://github.com/HKUDS/nanobot) 的流式会话与平面记忆设计，以及 `@mariozechner/pi-coding-agent`（0.73.1）和 `@agegr/pi-web`（0.26.1）。

## 一、裸方案会在哪里撞墙

最直接的想法是把现成的轻量 Coding Agent（比如 `pi` 和 `pi-web`）直接打进验收工具，开机一起拉起来。推演一遍交付现场，这个裸方案会在四个地方直接撞墙。

第一，安全审计与指标污染。`pi` 的核心能力是把 `bash`、`write`、`edit` 交给模型。客户机房里跑的正式验收工具如果默认带着能执行任意 Shell 的 Agent，安全扫描和审计过不去。更隐蔽的问题在业务层：如果工程师在跑性能、SLA 或缓存命中率压测时顺手向同一个被测模型发排障对话，额外请求会直接污染并发槽位、TTFT 和 KV Cache 命中率。

第二，五端交付形态与运行时冲突。`ucm-accept` 目前是纯 Python 技术栈（FastAPI、EvalScope、PyInstaller），需要同时交付 Docker 镜像、Windows 单目录 exe、Linux deb/rpm、便携 tar 和离线 wheelhouse。`pi` 与 `pi-web` 是 Node.js 生态，强行塞进 Windows exe 和离线 wheelhouse 会带来内嵌 Node 运行时、Windows 下 Shell 工具兼容和杀软误报一连串维护成本。

第三，现网模型能力参差不齐。`pi` 强依赖模型的 Function Calling。客户现场启动 vLLM 时经常没有加 `--enable-auto-tool-choice` 和 `--tool-call-parser`，发带 `tools` 字段的请求会直接返回 HTTP 400。很多现网模型也是纯文本模型，把报错截图按 `image_url` 发过去同样会报 400。

第四，容器视野与深度排障需求并存。验收工具推荐用非 root 用户（uid 999）加资产只读挂载（`:ro`）跑在容器里。标准版必须克制，但现场排查网络丢包、SSH 跳板、Redis/PostgreSQL 连接和 NFS 慢盘时，工程师确实需要重工具。

## 二、双轨架构的取舍

围绕这四个硬约束，最终放弃了「全塞 `pi`」和「只做纯文本问答」两个极端，切成了双轨结构。

![图 1 现网四个硬约束与双轨架构的映射关系：左侧为客户离线机房的失败点，右侧为对应的两套落点与仓库文件](/img/ucm-accept-offline-harness/fig-01-dual-track.svg)

轨道一留在 `ucm-accept` 主体里，用纯 Python 写一层极简的分层诊断 Harness，不引入任何新运行时。Docker、Windows exe、Linux deb/rpm、wheelhouse 五种形态共享同一套代码，默认只读且全线兼容无 Tool Calling 的推理服务。

轨道二留在 Docker 交付镜像里。CI 构建时默认启用 `WITH_PI=1` 和 `WITH_VDBENCH=1`，通过多阶段构建把 Node 22、`pi`、`pi-web`、OpenJDK 17、`vdbench 50407`、常用网络与中间件排障工具以及两份 UCM 排障 Skill 打进镜像。容器默认启动行为不变，只有显式传入 `--with-pi`（或 `UCM_ENABLE_PI=1`）才在后台拉起 `pi-web`（8081 端口），也可以直接 `docker run ... ucm-accept pi` 进终端。需要最小化纯 Python 镜像时，构建参数传 `WITH_PI=0` 和 `WITH_VDBENCH=0` 即可剥离。

## 三、纯 Python Harness 的五层设计与护栏

`ucm_accept/harness/` 按依赖方向自下而上切成五层，每层只解决一个问题。删掉任意一层，上层都会被迫把状态管理、协议适配和业务逻辑揉在一起。

![图 2 纯 Python 排障 Harness 五层架构：依赖方向严格自上而下，Web SSE 与 CLI 回调共用同一套事件协议](/img/ucm-accept-offline-harness/fig-02-harness-layers.svg)

### 12 个工具的权限边界

把工具拆成三档，默认启用前两档（11/12），第三档默认关闭：

| 权限档位 | 工具清单                                                                                                                                                | 边界控制                                                  |
| :------- | :------------------------------------------------------------------------------------------------------------------------------------------------------ | :-------------------------------------------------------- |
| 只读诊断 | `check_network_connectivity`、`check_storage_mounts`、`run_doctor`、`read_recent_logs`、`read_file`、`read_acceptance_report`、`analyze_vdbench_result` | `read_file` 限定白名单目录并正则脱敏密钥                  |
| 受控闭环 | `export_diag_note`、`configure_acceptance`、`run_acceptance_test`、`run_vdbench`                                                                        | 仅写 `outputs/diagnostics/` 或经 `Config.validate()` 校验 |
| 高危执行 | `run_bash`                                                                                                                                              | 默认关闭，需在设置里手动开启或传 `--allow-bash`           |

`run_bash` 即使被手动开启，仍然带着两道硬护栏：单次命令超时上限 30 秒，以及正则拦截 `rm -rf /`、`mkfs`、`dd if=`、`shutdown`/`reboot` 和 Fork 炸弹。

### 同端点自动阻塞与两层降级

闭环验收的关键点在于 `run_acceptance_test`。当用户让助手「配置冒烟验收、跑测试并分析结果」时，`DiagnosticHarness.is_same_endpoint()` 会比对助手当前使用的 `base_url` 与被测服务 `base_url`。只要两者指向同一端点，`run_acceptance_test` 就会同步阻塞当前 Agent 循环，直到 `AcceptanceService.run_all()` 彻底跑完落盘，再把结构化结论和逐项指标交还给模型。测试期间不会有哪怕一条排障请求打到被测服务上。如果用户在左侧设置里配置了独立的辅助模型端点，告警和阻塞提示会自动解除。

针对现网模型的兼容性差异，核心循环里做了两层自动降级：

1. Tool Calling 降级：首轮带 `tools` 请求收到 HTTP 400/422 或 `auto-tool-choice`、`tool-call-parser` 报错时，循环不再重试带工具请求，而是自动在本地跑一遍确定性快照（网络探测 + 存储挂载检查 + 最近 60 行日志），把环境快照拼进 Prompt 走普通 `/v1/chat/completions` 单轮诊断。
2. 视觉降级：前端支持 `Ctrl+V` 和拖拽上传报错截图，后端按 OpenAI `image_url` 格式发送。若服务端返回 `image_url` 或 `multimodal` 不支持错误，直接返回可读提示引导改贴文字日志，不吐原始堆栈。

## 四、前端流式体验与 CLI 形态选择

### 为什么不引入 React 和 shadcn 构建链

第一版抽屉只有 540px 宽，没有 Markdown 渲染，也没有流式输出，体验确实简陋。最容易想到的做法是引入 React 和 shadcn/ui 重写前端。但 `ucm-accept` 的 Web UI 一直是单个零外链的 `ucm_accept/resources/web/index.html`，直接由 FastAPI 返回，PyInstaller 打包和离线 wheelhouse 不需要任何前端构建步骤。

最终保留了单文件零 CDN 的形态，把 shadcn/Zinc 的视觉规范直接落到原生 CSS 和 JS 里：

- 抽屉默认加宽到 `min(1040px, 96vw)`，支持左边缘拖拽调宽和一键全屏。左侧做成 264px 双标签侧边栏，「会话」标签负责多会话切换与磁盘持久化（`outputs/diagnostics/sessions/*.json`），「设置」标签放独立模型配置、「检测连通与工具支持」按钮、内置工具勾选列表和默认关闭的 `run_bash` 开关。
- 后端在 `ucm_accept/engine/chat.py` 补了原生标准库实现的 `ChatClient.chat_stream()`，FastAPI 暴露 `POST /api/assistant/chat/stream` 输出 SSE 事件流（`warning`、`tool_start`、`tool_done`、`delta`、`done`）。
- 前端遇到一个明显卡顿问题：如果每收到一个 SSE `delta` 就直接重写整段 `innerHTML`，长文本下会出现跳动和闪烁。改成 `pendingQueue` 配合 60fps 的 `requestAnimationFrame` 动态步速消费（缓冲短时每帧 2 到 3 字，积压时自动加速，24 ms 节流重绘），并内置一个单遍词法高亮器覆盖 `bash`、`powershell`、`yaml`、`json`、`python`，流畅度和可读性立刻上来。

### CLI 为什么选 `rich` 流式 REPL 而不是全屏 TUI

CLI 侧也同步支持了 `--assistant` 交互模式、`--ask` 单次提问和交互菜单 `[H]` 入口。对于要不要做成 `textual` 这类全屏 TUI，评估后放弃了全屏接管方案。客户现网的堡垒机、老旧 SSH 和 Windows 终端里，全屏 TUI 经常出现拖选复制命令断行、长日志滚屏困难和全角字符错位。而且需要图形化时已有宽屏 Web GUI，需要全屏 Coding TUI 时镜像里已有 `pi`。

折中方案是可选 `rich` 增强：运行时尝试导入 `rich`，装了就用 `Panel`、`Table` 和 `Live(Markdown(...))` 做彩色流式渲染，没装就零报错退回纯 ANSI 输出，再补齐 `/help`、`/new`、`/doctor`、`/probe`、`/tools`、`/bash on|off`、`/image`、`/export` 这组斜杠命令。

## 五、把 vdbench、OpenJDK 和 pi 打进双架构镜像

客户现网的存储问题光靠 `df -h` 和 `mount` 往往看不出瓶颈在哪里，最终还是要用 `vdbench` 压挂载目录。现网脚本 `run_vdbench.sh` 里有一个很典型的坑：`vdbench50407.zip` 默认只带 x86_64 的 `linux64.so`，在 ARM64 机器上跑必须现场解压源码包、装 gcc 和 JDK，修复 `vdbjni.h` 和 `vdblinux.c` 里重复定义的 `ptod_txt[256]`（改成 `extern` 并在 `vdbjni.c` 定义），再编译出 `aarch64.so`。

在 `Dockerfile` 里单独拆了一个 `vdbench-builder` 阶段，把这套流程前移到了 CI 构建期：

```dockerfile
FROM debian:bookworm-slim AS vdbench-builder
ARG WITH_VDBENCH=1
COPY packaging/vdbench /tmp/vdbench-pkg
RUN if [ "${WITH_VDBENCH}" = "1" ] && [ -f /tmp/vdbench-pkg/vdbench50407.zip ]; then \
      apt-get update && apt-get install -y --no-install-recommends unzip && \
      unzip -oq /tmp/vdbench-pkg/vdbench50407.zip -d /opt/vdbench50407 && \
      chmod +x /opt/vdbench50407/vdbench && \
      if [ "$(uname -m)" = "aarch64" ] && [ -f /tmp/vdbench-pkg/vdbench50407.src.zip ]; then \
        apt-get install -y --no-install-recommends gcc libc6-dev openjdk-17-jdk-headless && \
        # 解压源码、打 ptod_txt 补丁并编译产出 /opt/vdbench50407/linux/aarch64.so ...
      fi; \
    fi
```

最终运行阶段只安装 `openjdk-17-jre-headless` 并拷贝编译好的 `/opt/vdbench50407`，同时通过 `node:22-bookworm-slim` 阶段拷贝 `node` 二进制和预装好的 `pi`、`pi-web`（同样原生兼容 amd64 和 arm64）。排障工具包选了现网高频且体积克制的网络、存储与中间件客户端（`curl`、`wget`、`rsync`、`openssh-client`、`sshpass`、`telnet`、`net-tools`、`iproute2`、`iputils-ping`、`dnsutils`、`traceroute`、`netcat-openbsd`、`socat`、`nmap`、`tcpdump`、`redis-tools`、`postgresql-client`、`sqlite3`、`htop`、`lsof`、`strace`、`jq`、`tmux`），有意去掉了 `ffmpeg`、`imagemagick`、`pandoc`、`xvfb`、`libgtk-3-0` 这类会把离线镜像撑大超过 1.5 GB 的桌面和音视频包。

在 Python 侧，`ucm_accept/harness/vdbench.py` 封装了配置生成（支持 `w`/`r`/`rw`/`wr` 四种模式）、执行和 `summary.html` 解析，把吞吐均值/最小值、IOPS 和平均/P95/最大延迟直接转成瓶颈线索，配合内置的 `packaging/pi-skills/vdbench-storage/SKILL.md`，无论走内置 Harness 还是 `pi` 都能直接给出 NFS 挂载参数或并发调优建议。

## 六、实机验证与效果

### 设置

验证在 Windows 11（Python 3.11.9）本机执行，接入真实 OpenAI 兼容网关 `volcengine/deepseek-v4.1-flash`，同时在 GitHub Actions 原生 `ubuntu-latest`（amd64）和 `ubuntu-24.04-arm`（arm64）runner 上验证 `v2.0.0` 全量构建。

复现命令（API Key 通过环境变量或文件读取，不落盘）：

```powershell
# 启动实机 Web GUI
python -m ucm_accept --gui --host 127.0.0.1 --port 18080 --no-browser `
  --base-url "https://<gateway>/v1" --model "volcengine/deepseek-v4.1-flash" --api-key $k

# 启动实机 CLI 排障助手
python -m ucm_accept --assistant `
  --base-url "https://<gateway>/v1" --model "volcengine/deepseek-v4.1-flash" --api-key $k
```

观察指标：工具自主调用准确率、流式 Markdown 与代码高亮渲染、连通与工具探测耗时、本地全量单测、以及 CI 双架构 Docker 镜像的构建与容器内工具冒烟。

### 过程与结果

在 Web GUI 中打开右下角「AI 排障助手」，左侧切到「设置」点击「检测连通与工具支持」，返回 `✓ 服务连通（volcengine/deepseek-v4.1-flash） (458.5ms) · 工具调用可用`，`run_bash` 默认处于关闭状态。随后新建会话点击「检查存储挂载与权限」卡片，模型在单轮请求里连续自主调用了 7 次工具：`check_storage_mounts`（86 ms）、`run_doctor`（4025.2 ms）、`read_file`（3.8 ms），复核候选目录后还主动调用 `export_diag_note` 将诊断记录落盘到 `outputs/diagnostics/`。

![图 3 Web GUI 实机排障抽屉效果：左侧为持久化会话栏，顶部显示绿色实机模型徽标，主区域依次展示工具调用耗时卡片与流式渲染的 Markdown 诊断结论](/img/ucm-accept-offline-harness/fig-03-gui.png)

在 CLI 侧执行 `--ask` 实机提问，模型依次调用 `check_storage_mounts`（83.7 ms）、`run_doctor`（9608.0 ms）和 `read_file`（6.3 ms），识别出当前本机环境的 5 个真实问题（EvalScope `1.8.0 < 1.15.0`、Tokenizer 为联网模型 ID、未配置资产包导致两个多轮数据集缺失、网关 `/metrics` 返回 404、可用内存 10.4 GiB 低于 AgentX 12 GB 门槛）并给出可直接复制的修复命令。交互模式下 `/help`、`/tools`、`/bash on|off`、`/probe`、`/new` 均按预期工作。

![图 4 CLI 实机排障助手（rich 渲染）：顶部面板展示端点、模型、只读安全模式与工具数，下方依次输出工具耗时、结构化表格与 /probe 连通检测结果](/img/ucm-accept-offline-harness/fig-04-cli.svg)

回归与发版流水线结果：

- 本地 `ruff check ucm_accept tests scripts` 0 错误；`python -m pytest -q` 全量 243 项测试全部通过（含新增的 10 项 Harness 专项测试，覆盖密钥脱敏、路径白名单、Tool Calling 降级、视觉降级、SSE 流式、会话持久化、`run_bash` 危险命令拦截、同端点自动阻塞验收和 `vdbench` 慢盘分析）。
- GitHub Actions `v2.0.0`（Run `#52939273058`）：`docker image (amd64)` 耗时 6m18s 通过，`docker image (arm64)` 耗时 6m47s 通过（包含容器内校验 `curl`、`ping`、`dig`、`nc`、`ss`、`jq`、`java`、`vdbench`、`pi`、`pi-web` 全部可执行以及 `--mock --ask` 冒烟）；GitHub Pages（Run `#52939268240`）耗时 1m32s 完成新版截图采集与部署。

### 成本

- Web GUI 单次 7 步深度诊断（含 `run_doctor` 全量输出与导出报告）：总计消耗 27,727 tokens。
- CLI 单次 3 步诊断（`--ask`）：端到端耗时 28 秒，其中 `run_doctor` 占 9.6 秒。
- 仓库新增体积：`packaging/vdbench/` 两个压缩包合计 3.9 MB；`ucm_accept/harness/` 五个文件总计约 1,300 行纯 Python。

## 七、复盘：几个差点埋坑的错误假设

把这次从原型到发版撞出来的问题归类，背后其实是四个错误假设。

第一个是照搬想象里的内部 API。写第一版工具时凭记忆调用了 `Endpoint.from_config(cfg)`、`cfg.source_path`、`item.metrics` 和旧的 `perf.groups` 字段名 `min_prompt_length`。单测跑起来立刻暴露全都不存在，真实配置里 `perf.groups` 用的是 `input`/`output`，`accuracy` 的抽样条数挂在每个 dataset 下面而不是顶层 `accuracy.limit`。给新工具写单测时直接跑真实的 `Config.validate()` 和 `AcceptanceService`，把这类字段错位全部拦在了本地。

第二个是假设模型只在最后一轮吐文本。实机测试 `volcengine/deepseek-v4.1-flash` 时，模型在调用工具前会先输出一句「我先来取证检查存储…」，下一轮拿到工具结果后紧接着输出 `## 结论`。前端直接拼接字符串，结果变成 `判断能否直接接入。## 结论`，标题语法失效。在 `toolStart` 回调里检测到已有文本且末尾缺少空行时主动补 `\n\n`，才彻底解决。

第三个是低估跨平台和打包差异。Windows 下写 `packaging/entrypoint.sh` 容易带进 CRLF，进 Linux 容器会直接报 `set: Illegal option -`；多架构 Docker 构建如果照抄单架构脚本的 `x64` Node 压缩包或直接复用 `linux64.so`，ARM64 CI 必然挂掉。最终用 `.gitattributes` 锁死 `*.sh` 为 LF，Node 走 `node:22-bookworm-slim` 多架构官方镜像，`vdbench` 在 `aarch64` 构建阶段自动编译 `aarch64.so`，双架构一次跑绿。

第四个是把「能跑通」当成「能交付」。第一版 540px 抽屉加同步阻塞请求虽然功能全通，但真放到现场排障，没有代码高亮、不能复制命令、看不到实时工具进度、没法独立配置辅助模型，工程师宁愿切回终端敲命令。把设置、连通检测、流式打字机、同端点阻塞验收和 `vdbench` 慢盘分析补齐之后，这套 Harness 才算从玩具变成了能留在交付工具里的日常组件。
