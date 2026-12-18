# 🔬 apache/maka — 全方位深度调研

> 调研日期：2026-12-19 ｜ 数据源：GitHub API 实时抓取（README/ARCHITECTURE.md/源码树 9,268 路径/事件日志源码）+ Apache 孵化提案/邮件列表 + 中英文口碑多源
> 星标 **6,048**（旧稿 3,254，约 2×）｜ Fork 601 ｜ Open Issues 337 ｜ Rust 71.8% / TypeScript 23.1% ｜ Apache-2.0 ｜ Apache Incubating（2026-08-13 进入）
> 本文为**全文重写**：旧稿描述的是 TS 版（`packages/core`/`packages/runtime`/Electron，Event Sourcing），核心架构论断已被推翻——孵化期间整体重写为 Rust（语言占比 TS 92.1%→Rust 71.8%），新增两阶段操作账本、Apache 治理与 CLI executor 生态。

## 📌 一句话定位

把 Agent 的每一次消息、工具调用、权限决策、终止事件都写成**仅追加事件日志**的本地优先 Agent 运行时与工作台：`State(t) = Project(Log[0…t])`，UI、下一轮 prompt、崩溃恢复全部是日志的投影而非独立真相——"日志即运行时"。

## ⭐ 项目亮点（最具差异化）

1. **"日志即运行时"的强一致性**：日志之外没有第二份权威副本，会话/上下文/UI/恢复都可从日志重建；工具结果剪枝与 LLM 压缩只改变"下次推理看到什么"，不删原始记录——这是与"只存最终对话"的 Agent 应用的根本区别。
2. **两阶段操作账本 + 诚实的不确定性**：副作用发生前先记 `CallerIntent`（目标实例、方法、操作 UUID、请求指纹、契约摘要），回执在 `NotExecuted/Returned/Unknown` 结算；进程中途死掉 → `Unknown` → **阻塞自动重放**，宁可显式失败也不悄悄再执行一次副作用。这是生产级 Agent 最难做对的一点。
3. **孵化期完成 Rust 全栈重写**：TS 版与 Rust 版协议/存储不兼容、无法逐文件合并，经 Discussion #6366 lazy consensus 决定用 `git merge -s ours` 整体切换，2026-11-22 PR #7157 把 rust-preview 合入 main（0.3.0），旧 TS 代码存 `0.2.x` 分支——两份历史都保留。
4. **既当工作台又当执行器宿主**：桌面/TUI/CLI/Eval 是同一 Runtime Host 的客户端；同时内置 external executor 适配器，可把回合交给 Claude Code / Codex / Antigravity CLI，Maka 继续掌控持久化历史、审批、崩溃恢复。
5. **Apache 孵化治理**：29 位 committer、15 位 PPMC、6 位 mentor，决策从 GitHub 迁移到 `dev@maka.apache.org` 邮件列表，贡献政策要求"每笔贡献有记录的人类贡献者 + 生成式工具实质参与需披露 + 影响用户可见行为/契约/安全/许可的变更需独立人工评审"。

## 🏗️ 项目架构全景

### 三层分离（ARCHITECTURE.md 实读）
- **Platform**：包加载器、组合规划器、SQLite 持久化（`maka-event-log`）、Host 服务生命周期、V8/Python 沙箱、OS 进程隔离、Computer Use、NSH UI。
- **Plugins**：业务能力（`agent`/`workspace`/`skills`/`settings`/`interactions`）及其公开 wire 契约。
- **Products**：原生工厂注册、默认插件组合、共享 NSH workbench、CLI、ACP server、终端/桌面壳。

**关键边界**：plugin package（`package.ts`）是"部署单元"（host/ui/composition），Cargo crate 是"Rust 编译边界"，二者不 1:1——Agent 域跨多个 crate 且严格单向依赖。这与旧稿"packages/core→runtime→runtime-host"的 TS 包结构完全不同。

### 状态根与两阶段操作日志
`maka-event-log` 每个 State Root 一个独占 OS 文件锁（`RootOwner`）+ 一个 SQLite 库（`RootStore`），单写者队列串行化提交、独立读连接提供一致快照、后台 lane 维护 transcript 与 FTS 索引。领域 crate 在 `RootStore` 注册迁移而非各开数据库。持久插件状态按 `(Root, deployment, instance)` 键控，更新包字节或重启激活不产生新命名空间。

### 沙箱
原生工作区工具在 macOS Seatbelt、Linux bubblewrap 0.11+（含 network namespace）、Windows MXC（失败回退低权限 job account）下运行；Code Mode 在 V8 isolate / 受控 Python 子进程中执行。

## 💡 应用场景与启发（重点章节）

- **典型场景**：需要"可审计执行记录 + 崩溃后不盲目重放副作用 + 在同一历史里驱动 Claude Code/Codex"的研发团队；长任务、多轮审批、要能被评估/回放的 Agent 工作负载。
- **可借鉴的解决方案模式 ①——"意图与结算分离"**：`CallerIntent` 先落盘、业务 `Outcome` 与物理 `Cleanup` 各自单调推进、缺失回执永不证明"未执行"。这套账本可直接搬到任何"调用外部付费 API / 写数据库 / 发消息"的 Agent 系统，解决"重试到底会不会重复扣款/重复下单"的经典难题。
- **可借鉴的解决方案模式 ②——"压缩不删历史 + 稳定 RunId"**：一次逻辑运行跨审批、重试、压缩、Host 重启保持同一 RunId，分解为 StepId 与 ModelAttempt；Code Mode 只持久化 cell 生命周期与 SessionData，从不快照 V8/Python 堆、不重放脚本。这是"上下文管理"与"历史保真"两难的可复用答案。
- **可借鉴的解决方案模式 ③——"外部执行器≠同类竞争"**：Maka 把 Claude Code/Codex 当执行器而非替代品，自己保留会话/审批/恢复语义；反向又通过 ACP server 让自己成为编辑器的 agent。这种"宿主—执行器"双向关系，对做 Agent 平台的团队是架构定位的范本。
- **给同类需求的思路**：若你只是想"有个 Agent 聊天窗口"，Maka 太重；但若你要回答"这个 Agent 昨天那步到底做了什么、崩了能不能安全续跑"，它是目前少数直接针对这三点设计的项目。

## 🧠 核心源码解读（克制代码量，每段 5-15 行）

### 1. `platform/event-log/src/lib.rs` — 事件日志的模块边界与错误语义
```rust
pub mod applications; pub mod checkpoints; pub mod content;
pub mod effects; pub mod migration; pub mod plugins; pub mod projects;
pub mod root; pub mod root_store; pub mod sessions; pub mod workspace;
pub use root_store::{RootStore, SessionStore};
pub enum StoreError {
    EventConflict,
    RevisionConflict { expected: String, actual: String },
    SessionRevisionConflict { expected: u64, actual: u64 },
    ...
}
```
`EventLog` 结构体配套 `OpenPurpose` 枚举——按用途区分打开方式，注释明确"某种打开方式只服务于本次打开，不是通用只读 EventLog"；`RevisionConflict{expected,actual}` 把并发写的乐观锁冲突显式化，而非静默覆盖。

### 2. `platform/event-log` 两阶段账本（ARCHITECTURE.md 实读）
```text
CallerIntent: {目标实例, 方法, operation UUID, 请求指纹, 契约摘要}
Outcome:      NotExecuted → Returned | Unknown        （单调）
Cleanup:      Unconfirmed → Confirmed | Failed        （单调）
```
"诚实的不确定性"是关键：once caller intent is recorded，缺失回执永不证明未执行；in-flight 中断结算为 `Unknown` 阻塞自动重放，但仍接受迟到的权威完成（`OperationObserved`）而不重写历史切片。纯本地状态变更与 `Returned` 回执在同一 SQLite 事务提交，写锁内无网络/子进程 I/O。

### 3. Agent 域的单向 crate 依赖链
`facts/api/ports`（持久化记录类型、wire schema、执行 trait，无活 Host 句柄）→ `state`（SQLite 迁移、规范事实追加、事务内确定性投影：active run frontier、level-triggered waits、Code Mode cells、snapshots、Recall）→ `engine`（确定性 reconciler 与 turn driver）→ `authority/native`（活激活托管、工作区权限交集、模型/工具/执行器绑定、后台调度）。实时轮次、用户审批、模型重试、上下文压缩、冷启动恢复全部走同一个 frontier loop。

## 📐 架构决策与设计哲学

- **Rust 切换是破坏性变更**：TS 与 Rust 的 Host 协议、客户端、存储全不兼容，无法合并；切换条件写进 #6366（维护者日常使用≥2 周、长历史准备与冷重建成本关闭、与 Codex/OpenCode/Claude Code 同机对比发布、会话可导入）。旧数据不自动迁移，0.2 会话只读导入是后续增量项。
- **发布形态刻意分离**：官方发布只有签名源码压缩包（Apache release），`@maka-agent/cli` 是指向平台二进制的薄封装，nightly 明确标注"非官方、非 ASF release"；0.3.0 投票中 Justin Mclean 指出 CI 用 GitHub Actions 签发密钥、用个人 PAT/Apple 证书等合规问题仍在收尾。
- **贡献政策**：每笔贡献需记录的人类贡献者、生成式工具实质参与需披露、影响用户可见行为/公共契约/安全/许可/发布/治理的变更需独立人工评审——这是"AI-native 项目如何进 Apache"的样本。

## 🌐 全网口碑画像（多源交叉，旧稿口碑几乎空白）

### 好评共识
- **ReviewRamble（2026-12-04，3.6/5）**："任何开源 workspace 中更可信的执行记录"——意图先记、Unknown 不重放、OS 级 fail-closed 沙箱、provider 覆盖广。
- **同机基准（Discussion #6366，作者自报非并发上限排名）**：Rust 版 61 分钟创建 4,096 会话（3,536 个验证通过）；TS 版 55 分钟 50 会话（16 个验证通过）；Codex 0.164.0 创建 6,897 会话后触发 4GiB 内存保护停止；Claude Code 2.1.311 在 64 会话触发同样保护；OpenCode 停在 1,024 会话（MCP 超时）。作者自陈 Rust 版产生 655GiB 采样写入量，列为待调查成本。

### 差评共识 / 踩坑高发区
- **"大部分人还不能用正常方式安装"**（ReviewRamble）：官方只有源码包，二进制是未投票的 nightly，构建需 Rust+Node+just；Info Agent 评分 56/100、结论"值得观察、采用前对比"。
- **中文评测三坑（0.2.x/TS 版文档）**：升级丢旧对话（旧 JSONL 与 safeStorage 凭据不迁移）；API key 明文存于 `credential-vault.json` 靠 OS 文件权限保护；中断任务默认不自动续跑（需 `MAKA_RUNTIME_SAFE_BOUNDARY_RESUME=1`）。
- **当前版本一手问题**：#5968 长会话无自动压缩回退，上下文涨到 512k token 后输出退化为重复短语；#4712 `~/.cache/maka/runtime-hosts/` 从不回收，长期机器累积到 91,026 个目录；#5898 配代理时 `createProxiedFetchTransport().close()` 永不 resolve；#6827 Rust 线 scheduler 可能跳过 catch-up、丢失 deadline/retry 唤醒。
- **发布合规瑕疵**：0.4.0 RC 有非 binding -1 指出根 LICENSE 漏列第三方文件、部分 Rust 测试目标在 release commit 上不编译。

### 争议焦点（孵化投票）
IPMC 成员 mingcheng 投 -1（非 binding）：项目 5 月 20 日才起步、5 月 21 日单日约百次提交反常、贡献高度集中、AI 辅助初始导入的许可来源不明；建议写入独立性目标、时间盒、AI 内容披露、邮件列表决策。作者 Jie Wen 回应：密集提交来自单人 bootstrap 期且大量 AI 辅助，不代表社区多样性；初始 committer 来自 4 家公司、2 所高校、1 名独立贡献者。最终 5 个 binding +1 通过（2026-08-13）。孵化 Known Risks 自列：同质化开发者（实时协调多用中文）、开源经验不足、PODLINGNAMESEARCH 待完成、孵化期约两年。

### 一手 Issue 补充
- #5572：Desktop 任务刷新报不透明 `persistence_failed`，真实错误被丢弃。
- #7031：外部 executor 出错时原先只报固定句 "Could not read the state of the external agent task."，改为透传执行器自身错误。
- #6366：rust-preview 替换 main 的整个决策过程（9 条评论 + 5 条回复的 lazy consensus）。

### 口碑来源链接（可点击核验）
- 官方与治理：[Apache Maka 官网](https://maka.apache.org/)、[孵化状态页](https://incubator.apache.org/projects/maka.html)、[孵化提案](https://cwiki.apache.org/confluence/x/u4CWGg)、[入孵化投票结果（5 binding +1）](https://www.mail-archive.com/general%40incubator.apache.org/msg86912.html)
- 争议原始记录：[mingcheng 的 -1 理由](https://lists.apache.org/thread/ktdl61tk4kw68qfq1chm67hm7bbjsqp7)、[Rust 替换 main 的 Discussion #6366](https://github.com/apache/maka/discussions/6366)
- 第三方分析：[Zread 贡献者图谱（TS→Rust 语言占比变化）](https://zread.ai/apache/maka/7-about-contributors)
- 一手 Issue 见正文编号，可在 `github.com/apache/maka/issues/{编号}` 核验。

## ⚔️ 竞品对比

| 维度 | Maka | Claude Code / Codex CLI | Open WebUI / AnythingLLM | 通用 Agent 框架（LangGraph 等） |
|---|---|---|---|---|
| 核心 | 可审计执行日志 + 崩溃恢复 | 交互式编码/任务执行 | 聊天界面 + 知识库 | 编排库 |
| 状态真相 | append-only 日志（单一 Host） | 各自会话文件 | 数据库会话 | 由宿主决定 |
| 副作用安全 | Unknown 阻塞重放、不重复执行 | 依赖各自实现 | 少涉及 | 需自行实现 |
| CLI executor | 可当宿主驱动它们 | 自身即执行器 | 不适用 | 不适用 |
| 内置评测 | ✅ eval 原生（Experiment→Cell→Attempt→Result） | ❌ | ❌ | 需自建 |
| 安装 | 官方仅源码包，nightly 非 release | 官方二进制成熟 | 一键 Docker | 库 |
| 成熟度 | pre-1.0、Rust 线切换<1 月 | 生产级 | 生产级 | 生态成熟 |

**选择建议**：要"执行可审计 + 崩溃不重复副作用 + 同一历史驱动多 CLI"→ Maka（但需从源码构建、独立 State Root 试验）；要开箱即用的编码助手 → Claude Code/Codex；要聊天/知识库界面 → Open WebUI；要自己搭编排 → LangGraph 类库。**安全边界**：stdio MCP server 与外部 CLI executor 在沙箱外、以你的用户身份运行，应视为"与账户同等信任"。

## 🎯 核心研判

- **优势**：日志即运行时的强一致性设计；两阶段账本对"副作用不确定性"的处理是全行业难题的正解；Apache 治理 + 完整贡献政策；Rust 重写后同机基准显示长会话规模能力显著领先 TS 版与主流 CLI。
- **风险**：① pre-1.0，Rust 线刚切换不到一个月，跨版本数据迁移与发布合规仍在完善；② 官方只有源码发布、安装门槛高；③ 社区年轻、贡献集中（孵化 -1 的核心质疑）；④ 大量 PR 由 AI 生成，代码质量依赖人工评审纪律。
- **适用场景**：愿意从源码构建、把执行记录当一等公民、需要跨重启恢复长任务的研究/工程团队；**不适用场景**：要稳定二进制与成熟生态的生产部署、只想快速聊天问答的个人用户。
- **趋势判断**：观察期偏上升。技术方向独特（可审计 + 不重复副作用），但能否在 Apache 孵化框架内把社区多样性、发布合规、跨版本迁移补齐，决定它能否从"技术正确"走向"广泛采用"。
- **⚠️ 醒目风险**：0.2.x 会话凭据不自动迁移、API key 明文靠 OS 权限保护、外部 CLI executor 沙箱外运行——生产使用前务必独立 State Root 试验 + 最小权限密钥。

## 📂 关键文件路径速查

| 路径 | 作用 |
|---|---|
| `ARCHITECTURE.md` / `ARCHITECTURE.zh-CN.md` | 三层架构、两阶段账本、Agent 崩溃恢复权威说明 |
| `DESIGN.md` | 设计哲学补充 |
| `platform/event-log/src/lib.rs` | 事件日志模块边界、StoreError、EventLog/RootStore |
| `platform/event-log/` | applications/checkpoints/content/effects/migration/sessions/workspace 等子模块 |
| `platform/capabilities/src/{authorization,permissions,credentials}.rs` | 权限、凭据、能力边界 |
| `platform/computer-use/` `platform/sandbox/` `platform/js-runtime/` | OS 隔离与 Code Mode 沙箱 |
| `plugins/agent/`（facts/api/ports/state/engine/authority/native） | Agent 域单向依赖链 |
| `products/maka/` `products/eval/` | 二进制、NSH workbench、CLI、ACP server、Eval |
| `packages/plugin-sdk/` | 由 `maka-schema` 从 Rust 契约导出的 TS SDK |
| `AGENTS.md` `CONTRIBUTING.md` `DISCLAIMER` | 项目约定、贡献政策（AI 披露）、孵化免责声明 |
| `oracles/` | 基准与验证 |
