---
title: 关于
description: 关于 Keriko：技术方向、开源项目与联系方式。
---

我是一名 LLM 基础设施工程师。欢迎来到「行星观察笔记」，这里记录技术探索、开源旅程和偶尔发呆。

技术是我的望远镜，而好奇心是我的引力。我相信每一行代码都是一次对话，每一次开源都是一次握手。

---

## 技术方向

我主要关注 LLM 基础设施。下面几个方向是每天都在打交道的东西。

### 评测编排

一次评测要经过部署、探活、测试、清理四步，每一步都有人写死过一次。我在做 [Argus](https://github.com/ucm-system/Argus)，把这些步骤变成可插拔的 Runner：平台只编排和记录事实，测试算法归 Runner，资源调度归 Kubernetes。SWE-bench Verified 的 500 道题已经跑在这条流水线上。

### KV Cache 优化

这是我最着迷的领域之一。LLM 推理的瓶颈常常不在计算，而在内存。我研究 KV Cache 的持久化与复用，探索在有限的显存中榨出更多性能。从 PagedAttention 到 MLA，从 prefix caching 到跨请求复用，每一项优化都像在解开一道精巧的谜题。

> 当你发现一个请求可以复用上一个请求的缓存，推理延迟从秒级降到毫秒级，那种成就感，懂的人都懂。

### 制品摆渡

内网环境里分发镜像和模型是一个经典痛点。[MirrorX](https://github.com/ucm-system/mirrorx) 用 skopeo 把制品在任意 Registry 之间摆渡，慢链接上靠断点续传、推送前预检和进程组级取消兜住。技术应该让人省心。

### LLM 性能基准测试

如何量化一个 LLM 服务的性能？TTFT、TPOT、Throughput，这些指标背后是真实用户体验的映射。[ClawPerf](https://github.com/ucm-system/ClawPerf) 把 Agent 场景的压测做成一条命令，[GPT-Zero](https://github.com/Potterluo/GPT-Zero) 让推理栈在没有 GPU 的环境里也能被回归。

### 开源工具开发

把工作中遇到的问题变成可复用的解决方案，这是开源对我的意义。下一个人遇到同样问题时能少走一段弯路，stars 只是副产品。

---

## 开源贡献者

我在 GitHub 上维护了 36 个公开仓库，大部分围绕 LLM 推理、评测和容器工具链。开源不只是代码分享，更是一种「问题 → 解决方案 → 共享」的习惯。

### 代表项目

| 项目                                               | 简介                                          |
| :------------------------------------------------- | :-------------------------------------------- |
| [Argus](https://github.com/ucm-system/Argus)       | LLM 服务评测编排平台，Task 编排加 Runner 管道 |
| [MirrorX](https://github.com/ucm-system/mirrorx)   | 统一制品摆渡平台，镜像与模型都能搬            |
| [GPT-Zero](https://github.com/Potterluo/GPT-Zero)  | 离线 mock 推理服务，三种协议一套引擎          |
| [ClawPerf](https://github.com/ucm-system/ClawPerf) | Agent 场景的 LLM 服务压测工具                 |

更多项目可以在我的 [GitHub](https://github.com/Potterluo) 找到，也可以在[项目页](/projects)查看完整列表。如果你在用其中任何一个，欢迎提 issue 或 PR，让我知道它帮到了你。

---

## 个人理念

> "May the world be less steeped in bias and inequity, may we both embrace a spirit unbound by societal norms, seeking the essence of self"
>
> 愿世界少一些偏见与不公，愿我们都能拥抱不被社会规训束缚的精神，寻找自我的本质。

这是我写在 GitHub bio 里的一句话。技术之外，我常常在想：

- 偏见：算法有偏见，因为训练数据有偏见。人有偏见，因为社会有偏见。保持清醒，是最小单位的抵抗。
- 自由：自由不是随心所欲，而是有能力选择自己想要承担的代价。
- 自我：我们都在社会规训的模具里长大，偶尔停下来问问自己，这是我想要的吗？

技术让我看清世界的复杂性，也让我有工具去做出一点改变。哪怕只是让一个部署脚本跑得更顺畅，让一个推理延迟下降几毫秒，这些微小的改进也是我抵抗混乱的方式。

---

## 技能栈

```text
编程语言    Python ████████████░░ Go ████████░░░░░░ Shell ███████░░░░░░░ Rust ████░░░░░░░░░░
基础设施    Docker / Kubernetes / Linux / Network
LLM 接触    vLLM / Transformers / KV Cache / Ascend NPU / FlashInfer
工具链      pytest / Git / Makefile / CI-CD / Prometheus
其他        Hugo / Markdown / 稍微会一点前端
```

我是个务实的工程师：先解决问题，再追求优雅。能跑起来的代码才是好代码，能被别人读懂的代码才是更好的代码。

---

## 联系方式

如果你想和我交流技术、开源、或者聊点别的，可以通过这些方式找到我：

- GitHub：[Potterluo](https://github.com/Potterluo)，最活跃的地方
- 个人网站：[keriko.fun](https://keriko.fun/)
- 邮箱：可以通过 GitHub 联系我

我不常在线社交，但会认真回复每一条有诚意的信息。

---

## 关于这个博客

「行星观察笔记」这个名字，源于一个想法：

> 我们都是漂浮在宇宙中的行星，技术是我们观察世界的方式。每一次技术探索，都是一次引力弹弓。

这个博客记录三样东西：

- 技术探索的笔记，不追求完美，追求真实
- 开源项目的旅程，从 0 到 1 的过程比结果更有价值
- 偶尔的思考与发呆，技术之外的风景也值得记录

感谢你的访问。如果你在这里找到了一点有用的东西，或者共鸣了一句话，那就是我最大的开心。

---

> _"代码是暂时的，思想是永恒的。但写代码的过程，就是思考变成永恒的过程。"_
