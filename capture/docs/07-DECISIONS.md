# Capture — 决策记录 (ADR-lite)

记录重大产品/技术决策。格式：编号-标题、状态、背景、决策、后果、日期。

---

## ADR-001 — 平台与形态：macOS DSH Bundle 插件

- 状态：已接受
- 日期：2026-11-01
- 决策：构建为 DSH 0.2.2-alpha.2 bundle，先 mac 桌面端，Host + Client 双半边。
- 后果：不可独立运行；必须借助 profile 安装；智能体可访问。

## ADR-002 — 对话优先（Dialogue-first）

- 状态：已接受
- 决策：创作与编辑的主要入口是聊天；面板负责可视化/结构化编辑。
- 后果：智能体工具是一等公民；UI 必须支持差异优先（diff-first）。

## ADR-003 — 全局项目存储（非会话派生）

- 状态：已接受（S1 已验证，2026-11-07）
- 背景：DSH 默认状态按会话；但项目应跨会话可见。
- 决策：项目数据存宿主 `ctx.storageDomain` 的 `capture` 域（插件自有），会话仅存项目指针。
- 验证：S1 确认存储域为项目主存储（`capture/docs/spikes/S1-storage.md`）；插件不自建文件树与手动原子写入，耐久性由 domain 层单写链保证。
- 风险：重放/撤销语义；日志需设计。MVP 阶段接受。

## ADR-004 — 资产为中心的一致性

- 状态：已接受
- 决策：角色/道具/场景/风格是一等实体；生成时注入身份锁定（identity lock）。
- 后果：阶段 1 强制资产增删改查 + 绑定。

## ADR-005 — 不新增会话事件类型

- 状态：已接受
- 决策：严格遵守 DSH 实践 #22；插件仅使用已有事件 + 插件存储。
- 后果：建议编辑通过工具结果 + 宿主记录；除必要外不使用 `plugin:`。

## ADR-006 — 渐进保真度（Progressive fidelity）

- 状态：已接受
- 决策：文本 → 镜头 → 静帧 → 片段 → 预告片；每层独立可编辑/可重新生成。

## ADR-007 — 生成以作业异步、可取消

- 状态：已接受
- 决策：所有生成走作业 + 进度；UI 不阻塞。

## ADR-008 — 智能体差异优先编辑（Diff-first edits by agent）

- 状态：已接受
- 决策：智能体编辑以提案形式，用户接受/拒绝/修改；不静默覆盖。
- 后果：提议/应用工具对（propose/apply tool pair）。

## ADR-009 — 原生 UI 组件（不导入 ui-primitives 模块）

- 状态：已接受（按实践 #34）
- 决策：客户端半边自写控件 + 主题 token；不 `require('@deepseek-ai/dsh-client-ui-primitives')`。
- 后果：工作量更多，但安全。

## ADR-010 — 数据文件路径：由 storage-domain 后端决定

- 状态：已接受（S1 已解，2026-11-07）
- 决策：不自建 `$DSH_HOME/capture/` 文件树，也不手动做原子写入；项目数据一律通过 `ctx.storageDomain.open(CaptureSpec)` 落到 profile 已配置的存储后端，路径由后端决定。
- 后果：数据位置随 profile 的存储路由变化；插件代码不感知具体路径，也不得直接读写存储文件。

## ADR-011 — 提供商抽象（MediaProvider）

- 状态：已接受
- 决策：接口化；模拟/HTTP/本地提供商可插；不内嵌密钥。

## ADR-012 — 右侧侧边栏工作区页面（rightbar），保留侧边栏轻量入口

- 状态：已接受（槽位能力已由 S2 确认，2026-11-11；右侧侧边栏布局待阶段 1+ 实现）
- 决策：Capture 工作室作为右侧侧边栏工作区页面（`rightbar` / `sidebar.right.pane.tab`，key 为 `capture`），通过左侧全局导航 `sidebar.panellist` 的 "Capture" 图标打开/关闭。中间对话框（`conversation`）保持可见，右侧侧边栏随 DSH 窗口缩放。
- 验证：`cordis_inspect_query Slots.listSubTree` 确认 `rightbar` 为 `kind: single, scope: root`，子槽位 `rightbar.session` 为 `kind: single, scope: session`，`sidebar.right.pane.tab` 为 `kind: keyed, scope: session`，keyDomain 为 open，未被占用。右侧侧边栏页面的具体布局待在阶段 1+ 实现 `StudioPanel` 时确认。

## ADR-013 — ffmpeg 兜底合成预告片

- 状态：已接受
- 决策：最终 MP4 通过 ffmpeg 拼接/裁剪/转码，提供商仅提供片段。

## ADR-014 — 命名包 `@local/capture`

- 状态：已接受（发布前可能改名）
- 决策：本地开发与阶段 1 使用 @local 范围；发布时改为 registry 范围，可能 `@deepseek-ai`/作者范围。

更新：新增决策追加到此文件并更新 PROGRESS.md。
---

## ADR-015 — Host exposure via webServer exact routes, not Typert, for Phase 1/2
- 状态：Accepted
- 日期：2026-11-07
- 决策：Capture Phase 1/2 的 Host API 使用 `ctx.webServer` 的 `/api/capture/*` exact routes + dsh-archived trust gate；不采用 `@Remote` / Typert build pipeline。Typert/二进制与 stream 通道延后到 Phase 3+ 需要时再评估。
- 后果：客户端用 same-origin `fetch`，mutation 返回 payload 供 optimistic update； progress 采用 polling；remote/proxy 复杂度显著降低。

## ADR-016 — 所有注册必须经 `ctx.effect` 托管（systemPrompt section 崩溃修复）

- 状态：已接受
- 日期：2026-11-11
- 背景：`ctx.systemPrompt.section()` 返回一个 disposer，用于在插件卸载时注销该章节。阶段 1 骨架最初丢弃了这个返回值。
- 问题：`PromptLayer.sections.insert` 对同名 section 会抛 `prompt section "capture" is already registered`。插件重载 / HMR 时旧章节未被注销，第二次 `apply` 直接抛出，**整个 Host 插件激活失败**（P0）。
- 决策：任何注册 API 的返回值（disposer）都必须通过 `ctx.effect(disposer, label)` 托管；插件内的注册一律不例外——工具、路由、systemPrompt 章节、存储域句柄全部如此。
- 后果：插件可安全重载/HMR；卸载时按注册逆序注销。同类遗漏可在 review 中按“注册即 effect”规则直接识别。
- 修复提交：`12a685e49a fix(capture): register systemPrompt section disposer via ctx.effect`
- 验证：重载不再崩溃；`cordis_inspect_query Service.listService` 确认 `systemPrompt.section(section)` 返回 disposer。

## ADR-017 — 客户端—宿主数据流：同源 `fetch` 调用 webServer exact route

- 状态：已接受（S2 已验证，2026-11-07；端到端冒烟通过，2026-11-11）
- 背景：客户端需要读取/修改宿主项目数据；Typert 需要 `@Remote` + 构建期生成 descriptors/codec，对无编译流程的 plain bundle 成本过高。
- 决策：Host 通过 `ctx.webServer.register({ kind: "exact", path, handler })` 暴露 `/api/capture/*` JSON 路由；Client 用 `fetch(path, { credentials: "same-origin" })` 调用。所有路由执行 trust gate（`Sec-Fetch-Site: cross-site` 拒绝、`Origin: null` 拒绝、有 `Origin` 则比对 `host`、缺席放行）与 method gate，统一返回 `{ ok, ... }` 信封。
- 后果：无 Typert/remote/proxy 复杂度；阶段 3 需要二进制或流式时再重新评估 `@Remote`。
- 验证：`GET http://127.0.0.1:<port>/api/capture/state` → `HTTP 200 {"ok":true,"projects":[]}`；Web GUI composer dock 面板显示 "Capture 0 project(s)"，证明客户端 fetch 路由无网络障碍。

## ADR-018 — 模型面向工具使用 snake_case 命名

- 状态：已接受
- 日期：2026-11-11
- 背景：阶段 1 骨架最初使用点分式工具名（如 `capture.project.create`）。
- 问题：DSH 工具名校验只接受 `a-z` / `A-Z` / `0-9` / `_` / `-`；点分名不被接受，注册失败。
- 决策：所有工具名使用 `capture_<实体>_<动作>` 形式，例如 `capture_project_create`、`capture_project_list`；实体/动作均用小写 snake_case。
- 后果：工具名与 DSH 校验一致；后续 `capture_chapter_*`、`capture_shot_*`、`capture_asset_*` 等沿用同一规则。
- 修复提交：`c1e7dee24d 最小 Host/Client 骨架 bug fix`

## ADR-019 — 插件包不依赖 DSH 内部 bundle 与 zod

- 状态：已接受
- 日期：2026-11-11
- 背景：阶段 1 骨架最初从 `@deepseek-ai/dsh-storage-domain` 导入 `defineDomain`/`domainTable`，并用 `zod` 定义实体 schema。
- 问题：`@deepseek-ai/dsh-storage-domain` 是 DSH 内部 bundle，`zod` 也不是插件包可解析的 pnpm 依赖；插件以 `link:` 安装后这些导入无法解析，加载失败。
- 决策：`defineDomain` / `domainTable` 在插件内联（逻辑极小，仅做命名与版本校验并返回 spec 对象）；schema 位置先用 passthrough `{ parse: (v) => v }` 保证 `storageDomain.loadAll()` / `put()` 可用，真正的记录校验留待后续阶段以可解析的方式补上。
- 后果：插件零第三方运行时依赖，安装面最小；代价是阶段 1 无字段级校验，写入非法记录不会被存储层拒绝。
- 修复提交：`c1e7dee24d 最小 Host/Client 骨架 bug fix`
- 后续：若需要真实校验，优先在插件自己的 `execute`/route handler 内做显式字段校验，而不是引入 zod。

## ADR-020 — 阶段 1 不拆分 `host/` 子模块

- 状态：已接受（临时）
- 日期：2026-11-12
- 背景：实现文档早期规划了 `host/storage.js`、`models.js`、`services.js`、`tools.js`、`agents.js` 的拆分布局。
- 决策：阶段 1 全部逻辑内联在 `index.js`，不建 `host/` 目录；当实体（章节/镜头/资产）与工具数量增长到单文件难以维护时再拆分，拆分时保持 `package.json` 的 `files` 与 `exports` 同步更新。
- 后果：当前骨架单文件易读、安装面最小；拆分时机由下一轮扩展决定。

## ADR-021 — 阶段 1 UI 实施：优先复用 `@deepseek-ai/dsh-client-ui-primitives`，先 UI 壳再绑 Host API

- 状态：已接受
- 日期：2026-11-20
- 背景：阶段 1 骨架已完成并安装验证通过；下一步扩展 `StudioPanel`（右侧 Capture工作室页面）的项目列表、新建项目弹窗、资产网格、分镜脚本表格等 UI。
- 决策：客户端半边沿用 `client.js` 已有风格——`window.__ModuleLoader__.load` 工厂、React `createElement` 手写组件。基础控件（按钮、输入框、模态框、标签/徽章、状态点、下拉菜单等）**一律优先复用 `@deepseek-ai/dsh-client-ui-primitives`**，它是 DSH Web Shell 的平台种子模块，运行时始终可 `require`，无需写入 `package.json` 任何依赖字段，也无需加入 `dsh.client.inject`。全部使用 `--dsw-*` 主题 token，避免硬编码颜色；`safeJson` 护栏 + `active` 标志防止卸载后 setState；对话框使用 primitives 的 `Modal`（自带焦点锁定、Esc 关闭、焦点恢复），不再手写 `div` 覆盖层。
- 实施顺序：先扩展 `StudioPanel` UI 壳（项目列表/新建弹窗先绑定现有 `POST /api/capture/projects`；章节/镜头/资产先用本地 Mock 数据渲染），待 Host 侧补齐 `capture_chapter_*`/`capture_shot_*`/`capture_asset_*` 工具与 `/api/capture/*` 路由后再打通数据。
- 后果：UI 可先于 Host API 完成验证；Mock 数据阶段不持久化，刷新后重置，需在代码中标注为占位。ADR-009（不导入 ui-primitives 作为运行时模块）已被本 ADR 替代：primitives 作为平台种子模块可直接 `require`，不构成运行时依赖。

## ADR-022 — Capture 包内动态 chunk 命名与加载

- 状态：已接受
- 日期：2026-11-21
- 背景：把 TopBar 从入口内联拆出后，`require("./client/components/TopBar.chunk.js")` 和目录式异步路径会让客户端工厂抛异常，使侧栏入口等注册失效。
- 决策：包内动态 chunk 放在包根，按 `client.<name>.js` 命名；入口 `factory(require)` 保持同步，由组件 `React.lazy` 调用 `require.async("./client.<name>.js")`；chunk 注册声明 `id: "@local/capture"` 与 `chunk: "client.<name>.js"`。同步相对依赖、目录式 chunk 名和异步入口 factory 均不受模块系统支持。
- 后果：新增 chunk 时必须同步更新 `package.json` 的 `exports`、`files` 和发布清单，并保留入口工厂的基础注册可用性。

## ADR-023 — 阶段 1 MVP 数据结构：Project → Beat[] 扁平结构，章作为可选预留

- 状态：已接受
- 日期：2026-11-25
- 背景：阶段 1 原计划采用 Project → Chapter → Beat 的层级结构，但短剧/漫剧创作篇幅短、节奏快，不需要“章”这一中间层。直接 Project → Beat[] 扁平结构更符合创作直觉，也能减少 UI 复杂度。
- 决策：阶段 1 MVP 采用扁平结构 `Project → Beat[]`，Beat 直接挂在 Project 下。`chapterId` 作为 Beat 的可选预留字段，不强制分章。节拍多了以后，可在节拍表里加“按章分组”视图或新增 Chapter 实体。
- 后果：
  - Capture工作室右侧故事板顶部章节选择器在 MVP 中隐藏，不显示任何章节切换控件。
  - 左侧顶部保留“项目 / 资产”切换器，增加通用“新建”图标按钮。
  - Capture工作室右侧故事板主体按“选中项目 / 选中节拍”两种状态切换。
  - 导出 Markdown 阶段 1 不分章节，直接列出所有节拍。
  - 后续如需分章，可在节拍表里加“按章分组”视图或新增 Chapter 实体，不影响现有数据。

## ADR-024 — 阶段 1 导出：客户端生成 Markdown，浏览器直接下载，Host 不新增导出路由

- 状态：已接受
- 日期：2026-12-10
- 背景：子任务 9.1 需要在左侧项目列表增加“导出 Markdown”按钮，生成项目基本信息 + 节拍表的 Markdown 文件，由浏览器直接下载。阶段 1 节拍数据为客户端 Mock，Host 存储域仅持久化 `projects` 表，服务端无完整节拍数据可导出。
- 决策：阶段 1 导出完全在客户端（`client.studiopanel.js` 的 `StudioPanel`）完成：读取已有的 `projects` + `beats` 状态，本地拼接 Markdown 字符串，通过 `Blob` + `URL.createObjectURL` + 隐藏 `<a download>` 触发浏览器下载；**不新增 Host `POST /api/capture/exports` 路由**，不写本地文件，不触碰文件系统。该路由留待阶段 1+/2 与持久化节拍数据打通时再实现。
- 后果：导出不经过 Host，无服务端持久化；刷新页面后 Mock 节拍重置，导出内容以当前客户端内存状态为准；符合 ADR-010（插件不自建文件树、不直接读写存储文件）和 ADR-021（先 UI 壳再绑 Host API）。

## ADR-025 — 节拍数据结构与版本管理（三张表分离，禁止混用）

- 状态：已接受
- 日期：2026-12-16
- 背景：Capture 阶段 1 需要引入节拍（Beat）数据，支持从 `catslinc.com` 接口拉取理论数据，并提供兜底默认数据和用户真实数据三层分离，避免数据污染。
- 决策：
  1. **三张表彻底分开**：`beats_theory`（公网接口理论数据）、`beats_theory_default`（兜底默认数据）、`beats_data`（用户真实节拍）。严禁混在一张表。
  2. **版本管理**：引入 `CURRENT_THEORY_VERSION` 作为代码中唯一使用的当前生效版本号；开发时 `CURRENT_THEORY_VERSION = CURRENT_THEORY_VERSION_DEV`（`"1.0.0-dev"`），上线时改为 `CURRENT_THEORY_VERSION_RELEASE`。`beats_theory_default` 版本 = `CURRENT_THEORY_VERSION`；`beats_theory` 版本取 `catslinc.com` 接口返回值；`beats_data` 新增 `source_version` 字段记录创建项目时依据的 theory 版本号。
  3. **版本比较**：仅当 `beats_theory_default` 表版本 `< CURRENT_THEORY_VERSION` 时重新种子；同版本号下正式版覆盖开发版；`FORCE_UPDATE_DEFAULT`（通过 `cordis.yml` config 动态控制，初始值 `false`）为 `true` 时强制重新种子。
  4. **数据更新**：Host 启动后异步拉取 `catslinc.com` 接口；若接口返回版本高于 `beats_theory_default`，则更新 `beats_theory_default`；若接口无 `version` 字段，打印 Host 日志，Debug 版下弹窗提示。
  5. **创建项目导入优先级**：`beats_theory`（接口版本） > `beats_theory_default` > Host 内存硬编码兜底。用户已有真实数据保持不变，不自动升级。
  6. **接口预留**：`GET /api/capture/beats/theory?version=xxx` 支持拉取指定版本（当前第一期暂无历史数据）。
- 后果：Host 需新增只读代理路由供客户端同源 `fetch`；三张表需在 storage domain spec 中声明；阶段 1 暂不引入 Skill / MCP，仅用 `ctx.tools.register` 工具路径。
