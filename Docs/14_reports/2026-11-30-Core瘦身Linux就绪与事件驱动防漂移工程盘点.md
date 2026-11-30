---
title: 2026-11-30 Core 瘦身、Linux 就绪与事件驱动防漂移工程盘点
author: hyfree
date: 2026-11-30
last_reviewed: 2026-11-30
status: active
description: "基于仓库 201 个 .csproj 依赖闭包、Windows API 静态扫描与 PuddingHost DI 接线实测的只读工程盘点：量化 Core 闭包（73 工程全为纯 net10.0）、列出 6 类 Windows 运行期耦合点、盘点仍焊在 Core 的垂类与 28 个零生产引用非测试库，并定位事件驱动/防漂移/预算/独立评审的 5 个『最后一公里未合闸开关』。"
categories: [docs, reports]
tags: [audit, slimming, linux-ready, event-driven, drift-control, plugins, architecture]
related_docs: [Docs/07_architecture/PuddingAgent产品定位与架构基线-2026-11-30.md, Docs/12_features/核心组件与插件公共API规划-2026-11-04.md, Docs/14_reports/2026-11-06-基础设施组件化评估与接入缺口.md]
related_files: [Source/PuddingHost/Extensions/PuddingServiceCollectionExtensions.Platform.cs, Source/PuddingHost/Extensions/PuddingServiceCollectionExtensions.ManagedWorkBudget.cs, Source/PuddingHost/Extensions/PuddingServiceCollectionExtensions.PluginEvents.cs, Source/PuddingGoalPolicy/GoalContinuationPolicy.cs, Source/Pudding.ToolPlugins.Runtime/PluginValidation.cs, Source/PuddingSecretReferences/BootstrapSecretFile.cs, Source/PuddingDesktop.Guardian/GuardianBuilder.cs]
slug: reports-2026-11-30-core-slimming-linux-ready-event-driven-audit
draft: false
---

# Core 瘦身、Linux 就绪与事件驱动防漂移工程盘点

> 取证日期：2026-11-30（基线提交 `11b6be6`）。全部结论来自 `.csproj` 传递依赖图解析、`git grep` 源码扫描与 `PuddingHost` 注册代码直读（只读盘点，未改任何代码）。
> 产品定位与红线见 [PuddingAgent 产品定位与架构基线](../07_architecture/PuddingAgent产品定位与架构基线-2026-11-30.md)。

## 1. 工程依赖闭包基线

解析 `Source/*/*.csproj` 共 **201 个工程**（含测试/探针/CLI/基准工程），四条生产入口的传递依赖闭包如下：

| 入口工程 | 传递依赖闭包数 | 目标框架现状 |
|---|---|---|
| `PuddingAgent`（Core 入口） | **73** | **0 个 `net10.0-windows` TFM**（全部为纯 `net10.0` / BCL） |
| `PuddingDesktop`（WinUI 3 Shell） | 18 | Windows-only（按设计隔离） |
| `PuddingDesktop.Guardian`（独立守护） | 1 | `net10.0`（含 Windows P/Invoke 与 DPAPI） |
| `Pudding.ToolPlugins.Worker`（插件进程） | 7 | `net10.0` |

**核心好消息**：由于早期严格执行了 WinUI 壳与 Core 进程隔离，Core 闭包内**没有任何 `net10.0-windows` 编译期锁定**；迁移 Linux NUC 的障碍集中在明确可控的 6 类运行期依赖，而非重写架构。

## 2. 审计一：Core 对 Windows 的 6 类真实耦合点（Linux NUC 阻塞清单）

| 编号 | 耦合点与精确源码位置 | 性质 | 阻塞程度 | 迁移 Linux NUC 解法 |
|---|---|---|---|---|
| **W1** | `Source/Pudding.ToolPlugins.Runtime/PluginValidation.cs:15` 硬编码 `Rid: "win-x64"` | 插件准入硬写平台 | **高**（Linux 无法加载任何自建插件） | 改为按当前运行平台 RID（`win-x64` / `linux-x64` / `any`）校验 |
| **W2** | `Source/Pudding.ToolPlugins.Windows/`（`CreateJobObjectW`、`GetNamedPipeClientProcessId`）被 `PuddingRuntime` 直接引用 | 插件 Worker 监督强绑 Win32 | **高** | 在 `PuddingRuntime` 仅依赖抽象工厂端口，新增 `Pudding.ToolPlugins.Posix`（进程组/cgroup + UDS）按 OS 装配 |
| **W3** | `Source/PuddingSecretReferences/BootstrapSecretFile.cs:42,52` 与 `Source/PuddingHost/Secrets/DpapiSecretProtector.cs:36,46` 直调 `ProtectedData.Protect/Unprotect` | 启动凭据与 KeyVault 依赖 DPAPI | **高**（Linux 运行时抛 `PlatformNotSupportedException`） | 抽象本机密钥密封端口；Windows 走 DPAPI，Linux 走 `0600` 密钥文件 / `systemd-creds` |
| **W4** | `Source/PuddingDesktop.Guardian/GuardianBuilder.cs:30,42`（`cmd.exe /d /c pnpm.cmd`、`-r win-x64`）与 `GuardianRuntime.cs:240`（`CreateToolhelp32Snapshot`） | Guardian 编译与进程探针强绑 Windows | **高**（Linux 无法自编译/自回滚） | 拆分平台执行器 + Headless Core-Only 模式（Linux 用 `pnpm`、`-r linux-x64`、`/proc` PID 核验与 `/health/ready`） |
| **W5** | `PuddingComputer.Windows` 被 `PuddingHost` / `PuddingRuntime` 直引；`ComputerInputTool.cs` 与 `WindowsScreenCaptureBackend.cs` 含 `user32.dll`/`kernel32.dll` P/Invoke | 桌面自动化焊在 Core 闭包 | **中**（运行期有 `OperatingSystem.IsWindows()` 守卫，不崩但多余） | 改为 Windows-only 可选能力包 / 外部节点，Core 无头模式不挂载 |
| **W6** | `Source/PuddingRuntime/runtimes/win-x64/native/Everything64.dll`、`FileSearchTool.cs:813`、`HostShellResolver.cs` | 辅检索与 Shell 解析 | **低**（已有 `IsOSPlatform(OSPlatform.Windows)` / `which` 守卫） | 确认 Linux 发布不强依赖 win-x64 原生资产，并补一条 Linux CI 编译+单测烟雾校验 |

## 3. 审计二：Core 瘦身与「零生产引用」组件盘点

### 3.1 仍焊在 Core 编译闭包里的垂类 / 非内核模块

尽管 `Source/PuddingHost/ToolPackages/` 已有 20 份声明式包清单（含 `finance.json`、`home.json`、`computer.json`、`browser.json`），以下模块的程序集目前仍通过 `<ProjectReference>` 直接编译进 Core 闭包：

| 模块 | 当前引用方 | 瘦身建议 |
|---|---|---|
| `PuddingFinance` | `PuddingRuntime` 直引 | 典型垂类业务，迁出 Core 改为独立可执行插件包（配合现有插件 Worker） |
| `PuddingHomeAssistant` | `PuddingHost` 直引 | 典型垂类业务，迁出 Core 改为独立插件或 MCP Server |
| `PuddingDeepSeekWeb` | `PuddingRuntime` 直引 | 搜索提供方适配，中期可归入插件/可插拔 Search Provider |
| `PuddingComputer.Windows` | `PuddingHost` + `PuddingRuntime` | Windows 桌面专用手脚，Linux NUC 无头模式解耦为可选能力 |
| `PuddingSlack` / `PuddingDingTalk` | `PuddingHost` 直引 | 渠道连接器，当前保留可用，待 Connector 插件口稳定后按需外置 |
| `HarnessAgent.Core` | `PuddingHost` 直引 | 核实是否仍有主线生产依赖；若仅用于历史对照实验，考虑移出 Core 闭包 |

### 3.2 非测试库中的「零生产引用」组件（共 28 个）

脚本扫描出 28 个不在 `PuddingAgent` / `PuddingDesktop` / `PuddingDesktop.Guardian` / `Pudding.ToolPlugins.Worker` 任一生产闭包内的非测试库，可分为四类，不能一刀切：

1. **架构 A 阶段核心组件——已独立造完、尚未完成 S5 合轨（12 个）**：
   - `PuddingGoalPolicy`（⚠️ **高优先合轨**：`PuddingPlatform` 只引了 `.Contracts`，纯决策引擎尚未接进生产！）
   - `PuddingAuthorization` + `.Contracts`
   - `PuddingCapabilityCatalog` + `.Contracts`
   - `PuddingContext` + `.Contracts`
   - `PuddingMcp` + `.Contracts`
   - `PuddingTools`（`PuddingPlatform` 只引了 `.Contracts`）
   - `PuddingWorkspace` + `.Contracts`
2. **能力/检索组件——仅被探针或测试引用，生产未接线（6 个）**：
   - `PuddingGrep`（`SearchGrepTool` 仍自带实现，语义未统一）
   - `PuddingSsh`（仅 `PuddingSsh.Probe` 与测试引用，未接进 Core）
   - `PuddingVectorIndex`、`PuddingIndexChunking`、`PuddingRetrievalEval`、`PuddingRetrievalEvalProbe`（仅检索评测链路使用）
   - `PuddingMemoryGraph`（仅测试引用）
3. **工具 / 独立进程 / 历史归档（不预期进 Core 闭包，属正常，7 个）**：
   - `PuddingDesktop.ExitObserver`（独立运行观察器）、`PuddingDesktop.WpfArchive` + `PuddingBrowser.WebView2`（历史基线）、`Pudding.Rpc.IpcProbe`、`PuddingComputer.Benchmark`、`PuddingComputer.UIAutomation`（基准/独立适配）、`PuddingFinance.Documents`（仅 `PuddingFinanceTests` 引用）。
4. **疑似遗留空壳或已替代模块（需确认去留，3 个）**：
   - `PuddingGit.Tools`（零引用，实现已在 Runtime）、`PuddingCodexService`（仅单测引用，当前 Codex 接入已走 `Tools/CodexPlugins/plugins/chat-http`）。

## 4. 审计三：事件驱动、预算与防漂移的「最后一公里未合闸开关」

这是本次盘点**收益最高的发现**：应对“事件驱动 24 小时运行 + DeepSeek Flash 易漂移烧 Token”的核心零件，**大半已经在仓库里实现并通过单测，但目前停在 Host 层的默认关闭或未合闸状态**：

| 序号 | 机制 | 仓库现状（精确证据） | 当前为何未生效 | 合闸收益 |
|---|---|---|---|---|
| **G1** | **防空转 / 防无限续跑纯策略引擎** | `Source/PuddingGoalPolicy/GoalContinuationPolicy.cs` 已完整实现 `BudgetExhausted`、`MaxRoundsReached`、`RepairExhausted`、`ConsecutiveNoProgress >= NoProgressLimit → Stop(NoProgress)`、`ReviewRequired → Wait` | `PuddingGoalPolicy` **零生产引用**，未接入 `GoalContinuationWorker` / `GoalSettlementWorker` | 直接补齐确定性“无进展即刹停”与续跑硬围栏 |
| **G2** | **独立强模型验收评审（Review 槽位）** | `PuddingServiceCollectionExtensions.Platform.cs:730-747` 已完整注册 `ReviewModelRouter` → `ReviewEvaluationBinder` → `ReviewExecutor` → `ReviewJobWorker` → `ReviewWorkerHostedService` → `ReviewOutboxDispatcherWorker` | 同文件 `:250` 注册的是 `NoGoalReviewRequirementPolicy`（全放行、不触发强制评审） | 把“Flash 干活 + 低频强模型裁判”立刻变成现成运行机制 |
| **G3** | **预算账本与模型尝试硬门禁** | `ExecutionBudgetStore`、`ModelAttemptBudgetGate`、`PlatformModelAttemptBudgetPort`、`ModelLeaseConcurrencyPort` 已全部接入 Host | `PuddingServiceCollectionExtensions.ManagedWorkBudget.cs:23` 的 `Pudding:ExecutionBudgets:ManagedWork:Enabled` 默认 `false`（Legacy 模式不扣账、不拦截） | 立刻给每个 Goal/Work 锁死 `MaxCost / MaxOutputTokens / MaxCalls` |
| **G4** | **事件驱动插件后台分发循环** | `PuddingServiceCollectionExtensions.PluginEvents.cs:18-30` 已注册 `OutboxCommittedEventLog`、`SubscriptionDispatcher`、`PluginEventDispatchWorker`、`PluginSubscriptionLifecycle` | 同文件 `:11,24` 明确注释：`PluginEventDispatchWorker` 只注册了 Singleton，**未挂 `AddHostedService`**；`Platform.cs:242` 的 `ExtensionRegistry/Pipeline` 也尚未接入 `PluginManager` | 打开后，事件提交即可真正唤醒插件消费者，摆脱轮询 |
| **G5** | **客观进度度量与语义漂移升级（真正的新增缺口）** | 尚无独立实现 | 现有 `GoalContinuationPolicy` 消费 `ConsecutiveNoProgress` 事实，但执行侧缺少“每轮产出指纹（文件变更/测试通过增量/重复错误去重）”自动采集，也缺少“Flash 连续卡壳 N 次自动升级强模型或 Codex Bus”的路由策略 | 补上这最后两块，才构成完整的 Flash 防漂移闭环 |

## 5. 按投入产出比排序的施工优先级建议（S1–S6）

1. **S1（最高 ROI · 防烧 Token 立竿见影）**：合闸 **G1 + G3**——将 `PuddingGoalPolicy` 接入 Goal 结算/续跑决策，并在个人配置中启用 `ManagedWorkBudget`（先 Shadow 观察 2 天再切 Enforced），为每个 Goal 锁定预算与轮次硬上限。
2. **S2（防 Flash 走偏核心）**：合闸 **G2 + 补 G5**——以可配置的 `IGoalReviewRequirementPolicy` 替换 `NoGoalReviewRequirementPolicy`（对长程/RSI Goal 启用低频强模型 `ReviewModelRouter` 裁判），并补齐 `ConsecutiveNoProgress` 客观产物指纹统计与连续失败自动升级（强模型 / Codex Bus）规则。
3. **S3（打通事件驱动插件闭环）**：合闸 **G4**——将 `PluginEventDispatchWorker` 托管为受控 `HostedService`（带开关与退避），并打通 `PluginManager` 加载/卸载时自动同步订阅。
4. **S4（Core 瘦身减负）**：将 `PuddingFinance`、`PuddingHomeAssistant` 从 Core 编译闭包迁移为标准可执行插件包；明确处置 `PuddingGit.Tools`、`PuddingCodexService` 等零引用遗留工程；对其余 A 阶段未合轨组件（Authorization/Context/Mcp/Workspace）按需排期，**不再新增半成品独立库**。
5. **S5（RSI 飞轮可控化）**：在每日只读巡检中增加“静默退化信号聚合”（`no_corpus`、`tool_failed` 飙升、无进展中止数），并给 RSI 任务配置独立每日预算上限。
6. **S6（Linux NUC 预备战）**：按 **W1 → W2 → W3 → W4** 顺序解耦 Windows 绑定（先改 `PluginValidation` RID 校验与凭据密封端口，再补 Posix Worker 与 Headless Guardian），最后在 Linux NUC 上跑通无头 7×24 验收。
