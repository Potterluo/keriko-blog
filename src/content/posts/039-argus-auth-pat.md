---
title: "Argus 的认证演进：从抠 Cookie 到 PAT"
description: "Agent 调 API 卡在登录上。记录 PAT 的选型、角色快照在 D-82 下的改法，以及 rebase 时撞上的三个编号冲突。"
publishedAt: "2026-12-02"
category: 项目笔记
tags:
  - Argus
  - 认证鉴权
  - PAT
  - OIDC
  - 架构设计
draft: false
featured: true
---

Agent 要调 Argus 的 API，卡在登录上。生产环境的 Web 用户走 OIDC，拿到的是 8 小时的 `ag_session` Cookie；服务间调用走身份源签发的 JWT，可企业 IdP 不给普通用户非交互签发的口子。有人从浏览器开发者工具里把 Cookie 抠出来，塞进 `--token`。能用，但每次过期都得重来一遍。

这篇记录这件事怎么收口的：为什么最后做的是 PAT，身份源改造时角色快照怎么改的，以及一次 rebase 撞出来的三个编号冲突。

## 一、运行原理：两条通道，一套 RBAC

Argus 的鉴权原本只有两条通道，分别服务两种调用方。

![图 1 两条原有凭据通道的细节不同，最后都汇进同一套 RBAC 判定，差异只在凭据形态和防伪方式](/img/039-argus-auth-pat/fig-01.svg)

Web UI 这一路是 authorization code 加 PKCE。换到会话后下发 `ag_session`，值是 HMAC-SHA256 签名令牌，不是 JWT，属性是 `HttpOnly; Secure; SameSite=Lax`，默认 8 小时过期。写操作额外要求 `X-CSRF-Token`，值由 `GET /me` 下发，跟会话绑定。这个值只存在前端内存里，不落 localStorage。

服务间这一路是 `Authorization: Bearer <JWT>`。平台用 JWKS 验签，要求 `aud` 等于 clientId，`exp` 和 `nbf` 容许 60 秒偏移。RoleMapper 从 claims 的 `groups` 映射出角色。

两条通道最后落到同一处：`Identity{User, Role, Groups, Via}` 注入请求上下文，后面的 handler 只认这套身份。`Via` 字段决定 CSRF 检查，会话是 `cookie`，要查双提交；Bearer 是 `bearer`，天然免疫。角色只有三档：`viewer` 只读，`operator` 能提交和取消，`admin` 加管理面。

开发模式是第三条暗线。`AG_AUTH_MODE=dev` 时 `Bearer <subject>` 直接当身份，角色固定 admin。它只允许 `AG_ENV=dev|local`，其它环境启动即拒。

边界来自早先的调研。Genet 只有两类身份：浏览器侧的企业 OAuth 会话 Cookie，机器侧的 Open API Key（打 `/api/open/*`，key 绑定唯一 namespace）。它没有 client_credentials，也没有 PAT。Argus 走独立 OIDC client，跟 Genet 共用企业统一身份源，但不共享会话。

## 二、材料与口径

下面提到的位置都能对回仓库。

- 规约：`design/views/07-api.md` §2、`design/ARCHITECTURE.md` 的 D-48、D-51、D-82、D-83。
- 代码：Argus 分支 `feat/pat-access-token`，PR #147，两个提交。`dccc2fe` 是实现，`978a50a` 是端点基线。
- 验证：CI run `46562620094` 失败，run `46563121986` 全绿。本地用 docker 里的 `argus-pg`，测试库名以 `argus_test_` 开头。

没有复现的部分写清楚。生产 IdP 和 Genet 的 OIDC Provider 都不在本地，PAT 分支的测试用一个只配了必填字段的假 IdP，鉴权路径不触网。真实浏览器登录链路不在本文验证范围内。dev 模式不消费 PAT，行为保持原样。

## 三、场景：三条裸路都走不通

把 Agent 的处境具体化。它拿到平台地址，要提交一个 Task。`argus` CLI 和 MCP 都支持 `--token` 或 `$AG_TOKEN`，缺的只是这个值从哪来。

![图 2 左边三条裸方案各自撞上失败点，右边从失败点反推出机器凭据必须满足的四条需求](/img/039-argus-auth-pat/fig-02.svg)

第一条路是抠 Cookie。浏览器 Cookie 是 HttpOnly，正常读不到，只能开开发者工具复制。它是会话凭据，8 小时过期，写操作还要配一个页面内存里的 CSRF token。拿它当机器凭据，等于让 Agent 依赖一个浏览器会话的生命周期。

第二条路是让 IdP 签 JWT。企业 IdP 面向人做交互式登录，普通用户没有 client_credentials，也没有 device flow 的口子。服务账号能用那条路，Agent 不能用。

第三条路是签一个不过期的 JWT。它确实省事，代价是吊销。JWT 无状态，一旦签发就只能等过期。Genet 的会话 JWT 就是现成的反例：登出只清 Cookie，泄露的令牌在 24 小时内一直有效。角色和权限还烤在 claims 里，改组、改权限都不生效。

三条路都撞在同一个地方：机器凭据需要长期有效，又必须能随时收回来，还要走同一套 RBAC。

## 四、产品设计：从失败点推能力

把上面的失败点翻译成能力清单：

1. 长期可用，但有上界，默认 90 天，可配置上限。
2. 随时吊销，吊销后下一次请求就失效。
3. 明文只在创建时出现一次，服务端只存哈希。
4. 走同一套 RBAC，不设后门，不新增仅 Agent 可用的端点。
5. Agent 侧零改动，继续用 `--token` 和 `$AG_TOKEN`。

工程约束有三条。凭据校验要可替换，IdP 侧以后开了口子能换实现；鉴权分支要可测试，不依赖真 IdP 和真数据库也能验分流；明文不能进日志和审计，这两处是最容易漏的地方。

明确的非目标也写下来：不做 device flow，不做凭据代理，不做永久 JWT，不做刷新令牌轮换。这些都能做，但当前没有解决的痛点更靠前。

验收标准是可以逐条断言的：

| 场景       | 期望                             |
| ---------- | -------------------------------- |
| 创建令牌   | 201 返回明文，列表里查不到       |
| 列出令牌   | 无明文无哈希，只有前 12 字符预览 |
| 吊销令牌   | 再次使用返回 401                 |
| 过期令牌   | 返回 401                         |
| 吊销他人   | 返回 404                         |
| PAT 写操作 | 不带 CSRF 头也成功               |
| 审计记录   | 只带预览，无明文                 |

## 五、架构设计：每一层从约束推导

### 5.1 查库令牌

如果令牌是自验签的 JWT，吊销就得靠黑名单或者很短的过期时间。黑名单还是一次查库，短过期时间又把 Agent 拉回频繁换凭据的老路。既然吊销即时生效是硬要求，那就直接查库。

判断标准很直接：吊销之后，下一次请求是否被拒。查库方案天然满足，JWT 方案需要额外设施。

### 5.2 凭据分流

如果让 `Authorization` 头一律走 JWKS 验签，PAT 会被当成 JWT 拒掉。给 PAT 一个固定前缀 `ag_pat_`，`FromRequest` 看前缀就能分流，不必先查库猜类型。

![图 3 FromRequest 按凭据形态分三路，只有 ag_pat_ 前缀进入查库分支，三路最后汇到同一个 RBAC](/img/039-argus-auth-pat/fig-03.svg)

分流顺序是会话 Cookie、Bearer JWT、PAT。Bearer 内部再按前缀分一次。`Via` 分别记成 `cookie`、`bearer`、`pat`，CSRF 检查只对第一种生效。

### 5.3 角色快照在 D-82 下改了一次

这是实现过程中真正需要重新想的一处。角色快照最初的设计是存创建时的 `groups`，鉴权时用当前的 `AG_ROLE_MAP` 现算。这样组映射改了不用换令牌。

后来 main 上合了 D-82（PR #134），身份源改成 Genet 的 OIDC Provider，同一套账户体系。Genet 侧有个硬约束：ID token 不含 `groups`，admin 靠 `AG_ADMIN_USERS` 用户名白名单兜底。

原来的快照方案在这里会失效。白名单命中的用户拿 PAT 鉴权，快照里的 `groups` 是空的，经映射算出来是 viewer，admin 就这么悄悄降权了。改成快照创建时会话解析出的最终角色，列类型从 `text[]` 变成 `text`，加 `CHECK role IN ('viewer','operator','admin')`。两种身份形态都能覆盖。

代价是 `AG_ROLE_MAP` 或组成员变了，要重建令牌。快照腐化由 90 天的 TTL 兜底，这个取舍写进了设计文档。

### 5.4 auth 包不写 SQL

如果 auth 包直接查 `api_tokens` 表，它就依赖 store 包，包边界被打破，鉴权单测也要起数据库。改成注入一个 `PATLookup` 回调，由 api 层提供实现，auth 包只负责分流和调用。

检验方式是删掉注入看谁变形：把 api 层的 `identityFromPAT` 去掉，auth 包的单测用假的 lookup 还能跑，说明边界切对了。

### 5.5 落点

最后落出来的形状是：一张表，一个 repo，一个路由组，一个前端弹层。凭据解析在认证中间件里完成，失败直接返回 401，handler 根本进不去。

## 六、实现：提交顺序即依赖顺序

实现按依赖顺序提交，每一步都能单独验证。

第一步是迁移表。`api_tokens` 存 `token_hash`（SHA-256，UNIQUE）、`preview`（明文前 12 字符）、`name`、`user_sub`、`role`，以及创建、最近使用、过期、吊销四个时间。吊销是 UPDATE，`revoked_at` 置位，行保留给审计。

第二步是 repo。`GetByHash` 把不存在、已吊销、已过期统一返回 `ErrNotFound`，上层统一映射 401，不泄露区分。`Revoke` 用 `COALESCE` 保持首次吊销时间，重复吊销幂等。`TouchLastUsed` 的 WHERE 条件限定一小时以上才回写，避免鉴权热路径每次请求都写库。`ListAll` 给 admin 用游标分页。

第三步是鉴权分支。`FromRequest` 看到 `ag_pat_` 前缀就调 `PATLookup`，成功后构造 `Identity{User, Role, Via: "pat"}`。这里直接用快照角色，不再经 RoleMapper 现算。

第四步是五个端点。自查三个，admin 两个。创建和吊销都用 `InAuditedTx`，业务变更和审计写在同一个事务里，审计失败整体回滚。审计 detail 只带 `token_id` 和 `preview`，没有明文。`expires_in_days` 被 clamp 到 `[1, AG_PAT_MAX_TTL_DAYS]`，缺省取上限。

![图 4 一把 PAT 从生成到请求的四个站点，每站下方标出实际留下的产物或状态](/img/039-argus-auth-pat/fig-04.svg)

第五步是前端。入口放在顶栏用户下拉，只在 OIDC 会话里显示，dev 模式不出现。点开是弹层，不做独立路由页。生成成功的明文放在一次性警示块里，一键复制，关闭弹层就清。列表有手动刷新按钮，不自动轮询。吊销是两段确认，点一下变「确认吊销」，3 秒不动复原。

第六步是契约和文档。OpenAPI 加五个 operation 和三个 schema，静态镜像同步。07-api.md 加 §2.5，03-data-view.md 加表和审计枚举，control-plane.md 加表清单、端点表和配置。

## 七、验证

### 设置

对象是 Argus 控制面的 PAT 通道，环境是本地 docker 的 PostgreSQL 16 加 CI 的 ubuntu runner。本地跑全量测试的命令：

```powershell
$env:AG_TEST_DATABASE_URL='postgres://argus:argus@127.0.0.1:5432/argus?sslmode=disable'
cd server
go test ./...
```

观察三个指标：集成测试是否全绿，契约检查是否过，CI 的每个 job 是否 pass。

### 过程

第一次跑全量测试，`api` 包自己的 PAT 用例过了，`store` 和 `report` 包挂了一片。报错是迁移记录冲突：`0003_shared_mount_alias_paths.sql` 的 `schema_migrations` 主键重复。测试库跨运行复用，旧的 schema 已经记过 0003，新文件不会再应用。重置四个测试库的 public schema 后重跑，全绿。

CI 那边挂了两个 job。契约检查报 `design_endpoint_baseline` 失败，设计端点 66 个，基线还是 61 个，集合哈希也对不上。基线是反向锚点，用来防止设计文档悄悄漂移，新增端点必须显式更新。跑仓库自带的 `design-baseline.ps1` 重新生成，加上一行注明这次新增的五个端点，再推一次。

### 结果

CI 第二轮全绿：

| Job                              | 结果 | 耗时  |
| -------------------------------- | ---- | ----- |
| go build / vet / test（含真 PG） | pass | 2m31s |
| web 类型检查 / 构建 / Playwright | pass | 4m30s |
| 契约（spec 侧）                  | pass | 18s   |
| gofmt / 契约工具构建             | pass | 19s   |
| Helm chart lint / 渲染           | pass | 6s    |
| 本地 kind 清单可渲染             | pass | 9s    |
| 构建验证（amd64，不推送）        | pass | 26s   |

契约检查从 16/17 变成 17/17。本地 `contract --mode spec` 独立复验一次也是 17/17。`go test ./...` 在重置测试库后和 rebase 之后各跑过一次，都是全绿。

### 成本

CI 单个 job 的耗时如上表，取自 GitHub Actions 的 run 记录。本地全量测试跑了三轮：第一轮迁移冲突失败，重置后第二轮全绿，rebase 后第三轮全绿。没有统计 token 和费用，本地运行记录里没有这项数据。

## 八、复盘：三个错误的共同假设

把踩到的坑按错误假设归类，比逐条列更有用。

### 编号是本地的事

三个冲突都来自同一个想法。D-79 这个决策号是我先写进设计文档的，main 上 #133 已经用它指代 exist-deploy；迁移文件叫 0003，main 的 0003 是 shared_mount_alias_paths；还有一次更彻底的，我基于过期基线做了 D-78 的提交并推了分支，那个改动早就由 #110 合进了 main，整张 PR 白开。

编号是全局资源。开工之前先看一眼 main 的当前状态，比写完再批量改号便宜得多。这次批量改号碰到 D-79 在文档里出现二十多处，迁移号、PR 标题、代码注释全跟着动了一遍。

### 凭据模型和角色模型互不相关

D-82 改的是身份源和角色兜底方式，看起来跟机器凭据是两件事。实际上 PAT 快照的是角色，身份源一改，快照的语义就得跟着改。原方案把中间量 `groups` 存下来再现算，等于把自己绑在一种身份形态上。快照最终结果，对上游怎么算出来的不假设，这个耦合就断了。

跨模块改动的检查点在这里：如果上游的输入形态变了，我存的是输入还是输出。存输出通常更稳。

### 测试通过等于契约通过

本地 `go test ./...` 全绿，CI 的契约检查还是挂了。原因是文档里的端点集合有一个反向锚点，新增端点必须显式更新基线。测试覆盖的是代码行为，基线守住的是文档和代码的一致性。两者是两套检查。

同一类还有 openapi 的静态镜像和 lint。它们不参与 go test，但会在 CI 里拦人。把这些检查拉到本地跑一遍，比等 CI 回环快。

## 九、收尾

PAT 合进之后，Agent 的登录只剩一步：在用户下拉里生成一把令牌，复制进 `$AG_TOKEN`。浏览器里不再需要开开发者工具。

平台多了一张表、一次查库和五个端点，换来的是吊销能即时生效，以及身份源改造时机器凭据不被一起带走。D-82 那次改动就是现成的例子，快照最终角色之后，上游怎么换 IdP 都不影响这条路径。

device flow 仍然没做。等企业 IdP 真的开了非交互签发的口子，可以再换一种凭据形态，查库这一层和 RBAC 这一层都不用动。
