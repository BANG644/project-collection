# 🔬 openinterpreter/openinterpreter 全方位深度调研（全文重写升级）

> 调研日期：2026-12-15 ｜ 星标：69,070 ⭐（旧稿 64,146）｜ 协议：Apache-2.0（旧稿时代由 AGPL 改来）｜ 语言：Rust（codex-rs 10653 文件）｜ 默认分支：main
> 版本：rust-v0.0.x，每几天一发版 ｜ 数据来源：gh contents API 实读 `FORK_DELTA.md`/`compat_endpoint.rs`/`noise_relay/harness.rs` 等真实源码 + gh issues + 第三方评测交叉验证
> 重写说明：旧稿第五节源码全部标注「示意（非精确源码，基于架构还原）」——是编造的伪代码，`Harness` enum 等在当前仓库不存在。本次以 contents API 实读的真实源码 + 一手 Issue + 第三方深评全量替换，并纠正「64K 星代表社区共识」的误导性叙事。

## 📌 一、项目定位（一句话）

现在的 Open Interpreter **不是** 2023 年那个「自然语言写 Python」的 Python 项目，而是 **OpenAI Codex（codex-rs）的深度 fork**：用 Rust 重写、定位「为低成本/开源模型（DeepSeek、Kimi、Qwen、GLM）优化的终端编码 Agent」，核心创新是 **Harness Emulation**——不去造自己的 Agent 标准，而是在 Codex 内核上把「已被验证的高性能 Agent（Claude Code/Kimi Code/Qwen Code/DeepSeek TUI…）的 system prompt + 工具调用模式」做成可运行时切换的模拟层，让便宜模型获得接近闭源 Agent 的体验。

## 🏆 二、项目亮点（差异化）

1. **不是「Codex 的替代品」而是「Codex 的方言」**：`FORK_DELTA.md` 白纸黑字记录基线 commit `6837a0f`，逐路径列出每个上游变更及理由——这是 fork 维护纪律的罕见透明度，旧稿只说"深度 fork"却没挖出这份关键文件。
2. **Harness Emulation + 多 Provider 兼容层**：`/harness` 运行时切换模拟对象；真实源码显示它同时加了 Chat Completions / Anthropic Messages 兼容端点（`codex-api/src/endpoint`、`sse/mod.rs`），让非 OpenAI 模型能走 Codex 的 request/authorization 门禁。
   - 关键 README 更新（今日抓取）：**Kimi K3 已用 Rust 重实现 Kimi Code 的 harness**，主打 K3 上的最佳表现——证明「跟着上游模型更新 harness」是它持续的技术路线。
3. **三 OS 原生沙箱（继承 Codex 并经生产验证）**：macOS `sandbox-exec`、Linux vendor 的 bubblewrap、Windows 自研 `windows-sandbox-rs`（ACL + WFP 防火墙 + DPAPI 隔离 + ConPTY）。
4. **Agent 远程执行的 Noise 加密中继**：`exec-server/src/noise_relay/harness.rs` 用 hybrid IK 握手对 executor 做认证、按 `stream_id` 路由、JSON-RPC 帧切成 Noise record 并记录 reorder——这是旧稿完全没提到的工程深度。
5. **原生 Goal 文档管理**：`ext/goal/` + `state/src/runtime/goals.rs` 给 thread 提供持久化的 Goal revision，用事务级 compare-and-set 保证文档一致性（FORK_DELTA 可见）。

## 🏗️ 三、核心架构（contents API 实读，克制版）

仓库**就是 codex-rs**（10653 个 `.rs`）+ Bazel/pnpm 混合构建，根目录有 `FORK_DELTA.md` 逐条列出 fork 相对上游 Codex `6837a0f` 的改动路径与理由。关键子系统：

```
codex-rs/codex-api/          Chat/Messages 兼容端点 + SSE 解码（provider 适配核心）
codex-rs/model-provider-info/  capabilities / compat_endpoint / gateway_oauth（模型能力声明）
codex-rs/core/               client.rs 请求分发 + config.schema.json（Chat/Messages + code-mode yield ceiling）
codex-rs/ext/goal/           native managed Goal 文档（持久化 revision + CAS）
codex-rs/state/              thread_goal.rs / runtime/goals.rs（事务级文档存储）
codex-rs/app-server*/        配置管理、provider setup/write、Goal 请求路由
codex-rs/exec-server/        noise_relay/harness.rs（加密中继）、bubblewrap vendor
codex-rs/windows-sandbox-rs/ Windows 沙箱（ACL/WFP/DPAPI/ConPTY）
.codex/skills/               继承 Codex 的技能系统
```

**关键架构事实**：`FORK_DELTA.md` 明确 fork 把上游 CI 全部限制到官方仓库（`Restrict upstream-only CI/runner/release jobs to the official upstream repository`），fork 自己要求 `public-ci` + `cargo-ci`（含格式化、全 workspace 构建、scoped provider/兼容性测试），但「全 workspace Nextest 仍是未验证的 Phase 2」。这种「 fork 边界纪律」是判断项目成熟度的真实信号。

## 💡 四、应用场景与启发（重点章节）

- **低成本模型编码**：为 DeepSeek/Kimi/Qwen/GLM 等开源或廉价模型提供接近闭源 Agent 的 harness 体验；README 直接绑定 Kimi K3。
- **系统操作 / 运维 / 办公自动化**：直接操作本地文件、跑 shell、处理 Word/Excel/PDF——对比 Aider（只做 git 化文件编辑）是 OI 独占的场景。
- **模型/harness 快速切换**：`/model` 与 `/harness` 在同一会话内切换，做多模型横评或故障降级。
- **ACP 编辑器集成**：`interpreter acp` 以 JSON-RPC 接入编辑器/CI。
- **给同类需求的解决思路**：
  - **「harness 模拟」路线**：不为每个模型重造 Agent，而是复刻已验证 harness 的 system prompt + 工具调用模式，运行时切换。代价是上游每次更新（Claude Code system prompt、Kimi tool schema）都要跟进——Tessera 明确指出这是「维护负担」。
  - **fork 大型上游的正确姿势**：用 `FORK_DELTA.md` 逐路径登记改动与理由、把上游 CI 锁死到官方仓库、自己只跑 scoped 测试——这套「可审计的 fork 治理」值得所有 fork 项目借鉴。
  - **provider 兼容层的安全边界**：`validate_compat_base_url` 拒绝 base_url 带 query（因为 wire 会追加请求路径），说明「兼容层」必须显式校验 URL 语义，否则易被注入。
- **不要用 OI 的场景**：大型代码库重构（无持久代码索引，每会话重新发现仓库——FAUN 评 62/100）、日常 IDE 补全（Cursor 更好）、精确 git 痕迹（Aider）、高安全生产（任意代码执行 + 小模型）。

## 🧠 五、源码深度解读（3 个核心模块，contents API 实读）

### 1) `codex-rs/model-provider-info/src/compat_endpoint.rs` — 兼容端点 URL 校验

```rust
/// Apply the same endpoint policy to configured and resolved Chat/Messages URLs.
/// Queries are not valid on a base URL to which the wire appends a request path.
pub fn validate_compat_base_url(value: &str) -> Result<(), String> {
    let url = codex_http_client::validate_endpoint_url(value, "base_url")?;
    if url.query().is_some() {
        return Err("base_url must not contain a query".to_string());
    }
    Ok(())
}
```

要点：只有 8 行，但揭示 OI 兼容层的核心约束——Chat/Messages 端点会在 base URL 后追加请求路径，因此 query 参数会造成歧义/注入，必须在配置与解析两条路径上用**同一个策略函数**校验。旧稿把 Provider 描述成泛泛的 `LlmProvider trait`，完全没触及真实实现。

### 2) `codex-rs/exec-server/src/noise_relay/harness.rs` — Agent 远程执行的加密中继

```rust
//! The rendezvous service routes frames by `stream_id`, but does not authenticate
//! the executor or see JSON-RPC plaintext. We claim a stream, complete hybrid IK
//! against the registry-provided executor key, and then expose the result as a
//! normal `JsonRpcConnection`. Outbound JSON-RPC is framed and split into Noise
//! records; inbound records are reordered before decryption and reassembly.
pub(crate) struct NoiseHarnessConnectionArgs {
    pub(crate) connection_label: String,
    pub(crate) environment_id: String,
    pub(crate) executor_registration_id: String,
    pub(crate) identity: NoiseChannelIdentity,
    pub(crate) responder_public_key: NoiseChannelPublicKey,
    pub(crate) harness_key_authorization: String,
}
```

要点：这是「不可信中继 + 端到端加密」的标准范式——rendezvous 只按 `stream_id` 路由、看不到明文也不做认证，认证在 harness 与 executor 之间用 hybrid IK 完成；入站 record 先 reorder 再解密重组。字段把「一个 harness websocket 绑定到哪次 executor 注册」显式绑成一组，避免多个字符串/密钥参数在调用点串错。

### 3) `FORK_DELTA.md` — 用文档治理 fork（非代码但最关键的架构决策）

逐条登记上游路径改动与理由，如 `codex-rs/core/src/client.rs | Dispatch Chat and Messages through existing request and authorization gates without using first-party workspace routing or metadata; apply the compatibility endpoint rule`。要点：这解释了 OI 如何在「复用 Codex 全部能力」与「支持非 OpenAI 模型」之间划界——兼容端点复用现有鉴权门禁、但绕开第一方路由/元数据；这类「边界决策」在 README 里一个字都没有，是 fork 可持续维护的真正骨架。

## 🌐 六、全网口碑画像（第三方具名来源 + 一手 Issue）

- **最关键的叙事纠正 — The Git Reporter（2026-07-23）**：https://thegitreporter.com/articles/2026-07-23-daily-the-67-000-star-repo-that-changed-what-it-was 。**约 95% 星标来自 Rust 重写之前**（2026-06-10 Python 主体时 63,851 星 → 07-21 66,999 星）；「67,000 星这个标签回答不了『现在里面那个编码 Agent 有多少人信任』」。并指出 Codex 作者出现在贡献者列表是 fork 保留历史所致（据 Codex 作者 Tibo Sottiaux 在 X 的说明），「是有用的来源信息，不是雇佣证据」。这意味着旧稿「64K 星=架构先进性/社区共识」的评级是错的。
- **FAUN 评测（74/100，11 项）**：https://faun.dev/toolbox/open-interpreter/review 。最低分 **Maturity & stability 36 分**——「今天发布的 Rust 代码 0.0.x 版本线从 2026-06 开始、每几天一发版」；Codebase context 62（「无持久代码索引，每会话重新发现大仓库」）、Documentation 66（「很多底层行为是 Codex 的，答案在上游文档里」）；最高是定价透明度 100、provider 选择 90。社区 dislike 高频词：「unclear errors / breaking changes / buggy」。
- **AgentBoards 多人格评审（约 5–6/10）**：https://agentboards.org/agent/open-interpreter 。Critic（6.0）：「最糟的是血统——两套代码库共用一个名字，给 A 提的 issue 可能在说 B，路线图一半属于 Codex 上游」；Investor（4.8）：68,200 星但「零变现，有分发没商业模式」；CTO（5.0）：「无厂商、无 SSO，我不会给 60 个席位铺」；并且「没发布任何 benchmark，所以『面向开源模型』是设计宣言而非结果」。
- **finds.dev**：https://finds.dev/repo/openinterpreter/openinterpreter 。「harness 抽象很聪明但仓库里几乎没有文档」；**Bazel + Cargo 混合构建「对贡献者是真痛点」**；computer use 依赖外部项目（agent-browser、trycua），维护状况不确定；「Codex 的设计决策对非 OpenAI 模型是否正确，规模上仍未验证」。
- **DataCamp 实操**：https://www.datacamp.com/tutorial/open-interpreter 。本地模型 `devstral-small-2` 单独吃 **26GB 内存**；配置 providers/context window/harness/sandbox 工作量大；「残留 Codex branding 与 Ollama 模型元数据警告」；强调 `pip install open-interpreter` 是**旧的 Python 版**、Rust 版走 curl/PowerShell 安装，「同名同仓库历史，极易混淆」——这正是旧稿场景描述里没提醒的坑。
- **MrKeyoor 沙箱（commit ac1fcc8, 2026-10-12）**：https://mrkeyoor.com/repos/openinterpreter 。检测到 Node/pnpm 路径、15s 装 1 个包（170MB）、跳过 build/test，Rust agent 运行未验证；Maturity 3/5；点名 #1942（本地/自定义 provider 不在登录菜单）、#1928（0.0.45 Gemini 拒绝请求字段，修复 PR #1939 未合并）。
- **王若风技术博客（中文实测）**：https://wangruofeng007.com/blog/2026-07/open-interpreter-codex-harness 。「安装简单但 Ollama 本地模型兼容性差、启动较慢」「64K 星但贡献者仅约 30 人，核心团队控制力强」。
- **一手 Issue（最硬信号）**：**#2047**（https://github.com/openinterpreter/openinterpreter/issues/2047）——流式 code block 解析器假设开头 fence 独占一个 chunk；若某个 delta 同时含围栏与正文，**围栏字符或整段散文会被当 shell 代码执行**（实测把 `Sure, I will create that file for you.` 当 bash 跑），shell 里留下未闭合反引号导致会话永久挂起。这是「chunk 边界由 provider 决定」与「解析器假设」冲突造成的代码执行级 bug，是整个仓库最值得警惕的一手证据。此外第三方还记录本地 provider 缺失（#1942）、Gemini 字段拒绝（#1928）等。

## ⚔️ 七、竞品对比 + 核心研判

| 维度 | Open Interpreter | Claude Code | Codex CLI | Aider | Cline |
|---|---|---|---|---|---|
| 血统 | Codex 深度 fork | Anthropic 官方 | OpenAI 官方 | 独立 | 独立 |
| 模型绑定 | 无（BYOM，主打开源/廉价） | 绑 Anthropic | 绑 OpenAI | 无 | 无 |
| harness 切换 | ✅ 核心创新（运行时） | ❌ | ❌ | ❌ | ❌ |
| 代码库索引 | ❌ 每会话重新发现 | ✅ | ✅ | Repository Map | 有限 |
| 沙箱 | OS 原生（继承 Codex） | 有限 | CLI 沙箱 | 仅 git 编辑 | VS Code |
|  benchmark | ❌ 无公开 | 有 | 有 | 有 | 有 |
| 星标可信度 | ⚠️ 95% 来自重写前 | 当前产品 | 当前产品 | 当前产品 | 当前产品 |

**核心研判**：OI 的真实价值是「把 Codex 整套成熟 Agent 基础设施（沙箱、ACP、技能、Goal 文档、provider 门禁）复刻过来，再用 harness emulation + Chat/Messages 兼容端点把它开放给非 OpenAI 模型」——这个组合确实独一无二，Kimi K3 专版 harness 是当前最具体的落地。但必须下调旧稿评级：其一，**星标是历史遗产**（95% 在重写前），不能当质量证据；其二，**成熟度是真短板**（0.0.x 日更、无 benchmark、无持久代码索引、Maturity 36/100）；其三，**安全不是装饰**——issue #2047 的代码执行 bug + 「任意 shell 权限 + 小模型」组合，使「高安全场景」仍是禁区；其四，**fork 治理的双刃剑**——FORK_DELTA 的纪律是可借鉴优点，但「上游一变就要跟」（harness 模拟）也是长期维护负担。结论：适合预算敏感、以开源/廉价模型做系统操作与脚本任务的个人/小团队；不适合需要代码库理解、企业 SSO/审计、或稳定 API 的生产场景。选型时应以「今天这个 Rust agent 的实际表现」而非「6.9 万星」做判断。

## 📂 八、关键文件路径速查

- `FORK_DELTA.md` — **逐路径登记 fork 相对 Codex 6837a0f 的改动与理由**（本次独家，理解整个项目的最短路径）
- `codex-rs/model-provider-info/src/compat_endpoint.rs` — Chat/Messages 兼容端点 URL 校验（本次独家）
- `codex-rs/exec-server/src/noise_relay/harness.rs` — Agent 远程执行的 Noise 加密中继（本次独家）
- `codex-rs/codex-api/src/{endpoint,sse,provider}.rs` — 兼容端点与 SSE 解码
- `codex-rs/core/src/client.rs` — 请求/鉴权门禁分发（FORK_DELTA 重点改动）
- `codex-rs/ext/goal/` + `state/src/runtime/goals.rs` — native managed Goal 文档 + CAS
- `codex-rs/windows-sandbox-rs/` / `vendor/bubblewrap/` — 三 OS 沙箱
- `codex-rs/app-server-protocol/schema/json/` — ACP 协议 schema
- `.codex/skills/` — 继承的 Codex 技能系统
- 一手 Issue：#2047（流式解析代码执行 bug）、#1942（本地 provider 缺失）、#1928（Gemini 字段拒绝）

## 🧪 研究方法与数据来源

gh contents API 实读 `compat_endpoint.rs`/`noise_relay/harness.rs`/`FORK_DELTA.md` 等真实源码；gh README 抓取确认 Kimi K3 harness 更新；gh issues 抓取 #2047 等；WebSearch 交叉 The Git Reporter（星标历史）、FAUN、AgentBoards、finds.dev、DataCamp、MrKeyoor、王若风博客。旧稿「Harness 枚举/LlmProvider trait/Sandbox trait」经核验为伪代码（仓库中不存在对应源码），已全部替换为真实文件；所有第三方数字标注来源与立场，未编造。
