---
title: PuddingAgent 产品定位与架构基线（2026-11-30）
author: hyfree
date: 2026-11-30
last_reviewed: 2026-11-30
status: active
description: "确立 PuddingAgent 的最高产品与架构基线：优先服务个人重度场景（当前 Windows 工作站、远期 Linux NUC 7x24 Headless Bot），以事件驱动替代聊天/心跳驱动，构建涵盖记忆/Skill、自主插件开发与 Core 源码改造的三层 RSI 能力，并给出廉价主模型（DeepSeek Flash）下防目标漂移、防空转烧 Token 与分层路由的平衡方案。"
categories: [docs, architecture]
tags: [product-positioning, baseline, event-driven, rsi, linux-ready, drift-control, plugins]
related_docs: [Docs/12_features/ADR-Desktop-Shell-WebUI-Separate-Core-2026-09-29.md, Docs/12_features/核心组件与插件公共API规划-2026-11-04.md, Docs/07_architecture/112ADR-098Core事件驱动与严格分层基础设施ADR.md, Docs/07_architecture/89ADR-074Goal持久目标自主续行与自动压缩ADR.md, Docs/14_reports/2026-11-30-Core瘦身Linux就绪与事件驱动防漂移工程盘点.md]
related_files: [AGENTS.md, code_map.md, Source/PuddingHost/Extensions/PuddingServiceCollectionExtensions.Platform.cs, Source/PuddingGoalPolicy/GoalContinuationPolicy.cs]
slug: architecture-product-positioning-and-baseline-2026-11-30
draft: false
---

# PuddingAgent 产品定位与架构基线

> 本文件确立 PuddingAgent 的产品边界、技术路线取舍与演进红线，作为后续需求筛选、组件瘦身与 Agent 自我改造（RSI）的统一对照依据。
> 与本基线配套的源码级现状证据见 [2026-11-30 工程盘点报告](../14_reports/2026-11-30-Core瘦身Linux就绪与事件驱动防漂移工程盘点.md)。

## 1. 产品定位与目标形态

**一句话定位**：PuddingAgent 是优先服务个人重度场景的、**事件驱动的 24 小时全能长程管家与可自我演进（RSI）个人 Agent 底座**。

### 1.1 服务对象与部署形态演进

| 阶段 | 部署形态 | 核心职责 |
|---|---|---|
| **当前主力** | 本机 Windows 工作站（`PuddingDesktop.exe` WinUI 3 薄壳 + WebView2 + 独立 Core 子进程 + `Guardian`） | 跨渠道日常管家 + 带登录态的人机共视浏览器 + 本地桌面/文件手脚 + 编排外部编码 Agent + 自我 RSI 迭代 |
| **远期演进** | Linux NUC（7×24 Headless Core Bot + 无头守护） | 全天候在线承接飞书/Slack/钉钉/事件驱动长程任务与巡检；Windows 桌面按需作为交互前端或带浏览器/桌面手脚的远端执行节点 |

- **明确不做**：不以“大众开箱即用聊天壳”或“替代 Cursor/Claude Code 的日常业务 IDE”为第一目标；优先把个人高频长程闭环做深、做稳。

### 1.2 核心能力边界：总管家 + 外部编排 + 自有 Code 能力

1. **个人全能长程管家（主战场）**：跨渠道收发（飞书 / Slack / 钉钉）、人机共视可控浏览器、本地日常事务处理、长期记忆与可溯源历史证据。
2. **外部强编码 Agent 编排**：通过统一消息总线与适配器（如 Codex Chat HTTP / Pudding Bus）委派重型研发、大范围探索与业务开发任务，Pudding 负责长期背景供给、进度监督、独立验收与跨渠道汇报。
3. **自有 Code 能力（为 RSI 服务）**：保留精干、确定性优先的代码读改、检索、受控测试与诊断工具链，核心目标是支撑系统自我诊断、插件开发与安全代码改造，而非与通用编程 IDE 竞争交互体验。

## 2. 竞品坐标与 C#（.NET 10）路线裁定

### 2.1 与同类产品的本质差异

| 维度 | Hermes Agent（开源 Python） | OpenClaw（开源 TS/Node） | Claude Code / Codex（闭源） | **PuddingAgent（.NET 10）** |
|---|---|---|---|---|
| 驱动范式 | CLI + 多渠道网关 + Cron | 聊天网关常驻 Daemon | 人工会话驱动编码 | **事件驱动长程 Goal + 持续推进** |
| 自进化层次 | 软进化（`USER.md`/`MEMORY.md`/Skill）+ RL 轨迹 | 社区 Skill 安装 | 无内置跨天自进化 | **三层 RSI（软配置 + 自主开发热插拔插件 + Core 源码改造/Guardian 回滚）** |
| 工程治理 | 文件回滚 + 子代理 | 轻脚本优先 | 聚焦单任务代码质量 | **强类型契约、预算账本、独立 Review 验收、可诊断因果码、进程/程序集回滚** |
| 桌面手脚 | 弱（偏 Linux/macOS CLI） | 通用脚本 | 无内置人机共视浏览器 | **Windows 原生 WebView2 人机共视浏览器 + UIA + Job Object 隔离** |

### 2.2 为什么坚持 C#（.NET 10），以及 C# 的边界

- **不可替代的优势**：
  1. Windows 原生系统控制主场（WinUI 3、WebView2、UIA、Job Object、同用户 Named Pipe ACL、DPAPI）；
  2. 重状态常驻底座的编译期工程纪律（强类型契约、真实多线程并发、低内存占用、单机零外部基础设施 SQLite + 自包含交付）；
  3. 独立 `Guardian` 与插件 `Worker` 进程隔离天然契合 .NET 生态。
- **必须正视的边界（防自造轮子陷阱）**：
  - AI/工具长尾生态以 Python / TypeScript 为主。**C# 只用于守住“稳定不可变内核 + OS 宿主”，绝不用 C# 重写全世界生态**；长尾工具与垂类能力统一通过 **插件 Worker、MCP 与外部 Agent 总线** 接入。

## 3. 三层自我进化（RSI）模型与权限分级

PuddingAgent 的自进化覆盖由轻到重的三层，必须按影响半径分级治理：

| 层级 | 进化对象 | 生效方式 | 验收与安全红线 |
|---|---|---|---|
| **L1 软进化** | `USER.md` / `MEMORY.md`、Agent 提示词、Skill 文本、日常规则 | 即时写盘，下一轮刷新 | 事实与历史证据分离，不覆盖用户显式纠正；保留可追溯记录 |
| **L2 插件进化** | Agent 自主开发、改进可执行工具插件 DLL（`plugin_import` / `load` / `unload`） | 独立 Worker 进程热加载，不重启 Core | 独立编译与单元测试通过；受宿主权限/能力白名单与代际租约约束 |
| **L3 硬代码进化** | Core / Runtime / Platform 源码与工具契约修复 | `bootstrap_reboot` → `Guardian` 隔离构建 + 健康探针 + 稳定观察期 | 强制走“只读取证 → 定向单测 + 变异取红 → 仓内门禁 → Guardian 灰度验收 / 失败自动回滚” |

- **防自我内耗铁律**：RSI 属于赋能手段而非主业，必须受独立预算闸门（每日 token / 轮次配额上限）约束，禁止 Agent 沉迷于循环修自身边缘问题而挤占用户主线任务。

## 4. 核心范式跃迁：从「聊天/心跳驱动」到「事件驱动」

这是 PuddingAgent 从“聊天工具”转向“24 小时常驻 Bot”的根本改造（详见 [ADR-098](112ADR-098Core事件驱动与严格分层基础设施ADR.md) 与 [ADR-074](89ADR-074Goal持久目标自主续行与自动压缩ADR.md)）：

- **不再依赖用户发消息或心跳定时器去“碰运气唤醒一轮”**：任务立项、工具/子代理终态、外部消息入站、插件产物提交、验收结果回投，全部持久化为 canonical 事件 / outbox，由事件分发器与 `GoalContinuationWorker` 连续驱动下一轮推进。
- **心跳的退位**：心跳降级为低频巡检、过期租约回收与异常兜底，而非正常任务续跑的前提。

## 5. 廉价主模型（DeepSeek Flash）下的三大挑战与平衡方案

事件驱动一旦跑通，“连续自动执行”与“廉价主力模型（DeepSeek Flash 深度思考与复杂代码能力有限）”叠加，会放大三个致命问题：
1. **目标漂移（Goal Drift）**：长程多轮执行后，Agent 被中间报错、顺手探索或次要分支带偏，逐渐偏离原始目标。
2. **无效空转烧 Token**：一旦走偏或陷入重复试错，连续续跑会持续消耗 Token 却无朝向目标的实质产出。
3. **成本与智力两难**：全程换昂贵强模型（如高配推理模型 / 旗舰编码模型）个人日常不可持续；全用 Flash 又极易走偏卡死。

### 5.1 四道工程防线 + 分层模型路由方案

核心思路：**不是靠昂贵模型硬撑全程，而是用“确定性状态机 + 不可变验收合同 + 低频强模型裁判 + 按需精准升级”把 Flash 关在轨道里。**

| 角色 / 阶段 | 推荐模型层级 | 触发频率 | 核心职责 |
|---|---|---|---|
| **日常执行与事件消费（主循环）** | **廉价主力（DeepSeek Flash）** | 高频（80%+ 轮次） | 事件响应、信息检索、常规工具调用、按已冻结合同执行清晰子步骤 |
| **立项与验收合同冻结（Contract）** | **中/强模型（按需一次）** | 每个 Goal 仅立项/修订时 1 次 | 把模糊需求固化为不可中途偷换的 `GoalAcceptanceContract`（目标 + 机械可验检查项 + 预算上限） |
| **独立裁判与漂移审计（Review 槽位）** | **强思考模型（经 `ReviewModelRouter`）** | 低频（每 N 轮、里程碑或无进展时） | 脱离执行上下文，仅看“原始合同 + 实际产物/检查证据”判定 `Satisfied / NeedsWork / Drifted / NeedsUser` |
| **重编码与卡点脱困（Escalation）** | **强编码模型 / 外部 Codex Bus** | 仅升级触发 | 当 Flash 连续失败 ≥2 轮、或涉及 L3 Core 源码复杂改动时，直接升级强模型或委派外部编码 Agent，完成后切回 Flash |

### 5.2 必须合闸的四项确定性止损规则（不依赖模型自觉）

1. **预算硬闸门（Hard Budget Gate）**：每个 Goal / Work 必须绑定 `MaxCost / MaxOutputTokens / MaxCalls / MaxRounds`，耗尽立即 `Stop(BudgetExhausted)`，不允许模型自行续费。
2. **无进展看门狗（No-Progress Watchdog）**：由宿主统计每轮客观变化（文件/产物指纹变化、通过的检查数增量、新工具错误签名去重）。连续 `NoProgressLimit` 轮无实质增量 → 确定性判定 `Stop(NoProgress)` 或触发升级/人工介入，严禁“再想想重试”。
3. **合同锚定防改题**：续跑 Prompt 每轮由宿主从 `GoalAcceptanceContract` 权威注入原始目标与未满足验收项，Agent 无权静默修改原始目标版本。
4. **失败即停与显式求助**：遭遇环境缺口、权限不足、连续两次同类失败或语义漂移判定时，主动进入 `NeedsUser` 并经渠道发简明阻塞卡片，绝不静默空转。

## 6. Core 瘦身边界与 Linux-Ready 红线

### 6.1 Core 不可变硬核（只保留 6 项）

延续[核心组件与插件公共 API 规划](../12_features/核心组件与插件公共API规划-2026-11-04.md)，Core 长期只保留 6 项不可下放的职责，其余垂类与特定业务一律经插件 / MCP / 外部适配器接入：

1. **身份、权限、审批防火墙与预算账本**；
2. **canonical 会话事件、六层记忆与可溯源证据检索**；
3. **事件总线、Goal/Task 持久调度与防漂移/验收闭环**；
4. **LLM 多协议网关、分层模型路由与前缀缓存压缩**；
5. **插件宿主（Worker 生命周期、代际租约、Hook/Event/Slot 扩展点）**；
6. **可诊断基础设施与 RSI 自愈回路（含 Guardian 控制契约）**。

### 6.2 面向未来 Linux NUC 的 4 条红线（自本日起执行）

1. **Core 零 `net10.0-windows` TFM 污染**：任何进入 Core 依赖闭包的项目必须保持纯 `net10.0`。
2. **OS 专用实现必须位于端口之后**：插件隔离（Windows Job/Named Pipe vs Posix cgroup/UDS）、本机凭据密封（DPAPI vs Linux 0600/systemd-creds）、桌面截屏/UIA 均须经抽象接口按平台装配，禁止 `PuddingRuntime` 直接写死 `win-x64` 或硬引用 Windows-only 实现。
3. **路径与 Shell 零硬编码假设**：所有存储路径经 `PuddingDataPaths`，不假设盘符或大小写不敏感；Shell 解析走 `HostShellResolver` 跨平台分支。
4. **Guardian 支持 Headless Core-Only 模式**：Linux NUC 场景无 WinUI 窗口探针，Guardian 只负责 Core 隔离编译、`/health/ready` 稳定期验收与程序集回滚（或与 `systemd` 协同）。

## 7. 三阶段演进路线

| 阶段 | 目标 | 关键交付与退出标准 |
|---|---|---|
| **M1：事件驱动与防漂移合闸（当前最高优先）** | 让 Flash 在事件驱动下“跑得久但不乱烧、偏了能刹住” | 合闸 `PuddingGoalPolicy`（含 `NoProgressLimit`）、启用 `ManagedWorkBudget` 预算账本、为高风险/长程 Goal 启用独立 `ReviewModelRouter` 强模型裁判、托管 `PluginEventDispatchWorker` |
| **M2：Core 瘦身合轨与受控 RSI 飞轮** | 压降维护复杂度，让 L2 插件与 L3 源码 RSI 稳定运转 | 垂类模块（金融/家居等）迁出 Core 编译闭包；清理零生产引用/双轨组件；落地 RSI 每日巡检雷达与独立预算闸门 |
| **M3：Linux NUC 7×24 Headless Bot** | 同一份 Core 在 Linux NUC 上 7×24 稳定常驻 | 解除 `win-x64` 插件校验硬编码、补齐 Posix 插件 Worker 与非 DPAPI 凭据密封、实现 Headless Guardian，并在 Linux NUC 上完成飞书/Slack + 事件驱动长程验收 |
