# VulnClaw 深度调研（仓库已迁移至 Netw0rkNoob/VulnClaw）

> 调研日期：2026-12-17 ｜ 数据来源：GitHub API 实时抓取（`gh api`，2026-12-17）+ 源码原文（`solver.py` 843 行、`team.py` 627 行、`subagent/solve.py` 240 行、`context_vault.py` 538 行）+ 源码树（888 路径）+ 近期 Issue
> ⚠️ **仓库迁移**：旧地址 `Unclecheng-li/VulnClaw` 已重定向到 **`Netw0rkNoob/VulnClaw`**（本报告按新地址抓取；文件名沿用旧名以保持索引稳定）
> 星标 **4,094**（旧报告记 1.1k，已大幅增长）｜ Fork 578 ｜ Open Issues 17 ｜ MIT ｜ Python ｜ 创建 2026-04-18 ｜ 最近推送 2026-10-30 ｜ PyPI 标 v0.4.1

## 1. 项目定位（一句话）

面向**授权安全测试**的 AI 渗透 CLI/Agent——自然语言输入后由 LLM 主导完成"信息收集 → 漏洞发现 → 验证 → 报告"；核心是"目标驱动求解引擎"（黑板图 + 证据闸门），并在新版加入角色团队（team）与子代理（subagent）并行求解。

## 2. 项目亮点（差异化）

- **三种引擎可选**：`session.engine` 支持 `solve`（模型主导的目标驱动，默认）/ `team`（角色团队分工）/ `rounds`（旧固定轮数，回退）——从 README 配置项实测确认，比旧报告的"只有 solve"更完整。
- **角色团队 + 子代理并行（`team.py` 627 行、`subagent/`）**：`TeamRole` 分 adviser / researcher / developer / executor 四角色，`TeamPlan` 带 `depends_on` 依赖，`TeamDecision` 支持 continue/replan/stop；子代理有独立的 budget/merge/tooling/solve 模块——这是 v0.4 之后最大的架构演进。
- **证据闸门 + 独立验证**：所有工具输出录制为唯一可信证据，声称的 flag 必须与真实输出匹配；近期 Issue #307/#306 显示新增"结构化漏洞上报 + 强制独立验证 + 证据审计"，反幻觉持续加强。
- **HackerOne scope-guard**：README 有 `hackerone` provider 条目（scope-guard），并对 `codex-redteam-mode` 明确"jailbreak/拒绝绕过/会话 patch 等破限内容未导入"——在同类 AI 渗透工具里少见地强调授权边界。
- **运行时差分探测（`runtime_diff_probe`）**：用于"正则/字符串过滤器与运行时解析器不一致"的验证（如 PHP 序列化过滤器绕过），把 PHP5 signed length 候选标记必须远程验证，避免本地新版误杀——是很有深度的领域专门化设计。

## 3. 核心架构

新仓 888 路径，`vulnclaw/agent/` 下有 40+ 模块，已从旧版 solver/blackboard 两件套扩展为完整 Agent 平台：

- **求解层**：`agent/solver.py`（843 行，solve 主引擎）、`agent/team.py`（627 行，角色团队规划与自适应委派）、`agent/subagent/`（service/solve/merge/budget/tooling/models/integration 六个模块）。
- **状态与上下文**：`agent/agent_graph.py`（AgentGraph/AgentOutcome/FanOutCaps）、`agent/context_vault.py`（538 行，上下文保管库）、`agent/context_budget.py`、`agent/agent_state.py`、`agent/runtime_state.py`、`agent/reasoning_state.py`。
- **约束与安全**：`agent/constraint_policy.py`、`agent/exec_gate.py`、`agent/hackerone_scope.py`、`agent/anti_loop.py`、`agent/correction_layer.py`——把"授权边界/执行闸门/反循环/纠错层"做成独立模块。
- **能力与工具**：`agent/builtin_tools.py`、`recon_tools.py`、`network_scan.py`、`finding_parser.py`、`finding_similarity.py`、`llm_client.py`、`streaming.py`、`think_filter.py`、`token_counter.py`；内置工具含 `http_probe_batch` / `python_execute` / `shell_command` / `source_extract` / `runtime_diff_probe` / `nmap_scan` / `crypto_decode` / `brute_force_login` / `evidence_list/search/view`。
- **代码审计子系统**：`vulnclaw/codescan/`（scanner/rules/report/stream）——从"网络目标渗透"扩展到"源码静态审计"。
- **入口**：`cli/`（main/tui/wizard/config_panel/user_intent/approval_channel/experience_ops 等）+ `frontend/`（TS/Vite Web 端）。

## 4. 应用场景与启发（重点章节）

- **授权渗透测试 / CTF / SRC 赏金**：CTF Web/Crypto/Misc 专项 skill + 赏金 scope-guard；配合 `session.engine=team` 可做多角色协同摸底。
- **代码审计**：`codescan/` 子系统把能力从网络目标延伸到源码静态扫描，扩大适用范围。
- **给同类需求的思路**：
  - **"引擎可切换"的架构很值得借鉴**：solve/team/rounds 三种引擎共存、默认用最强的、旧的留作回退——给 Agent 系统做架构升级时，用配置项保留旧引擎降级路径，比直接替换更稳。
  - **"角色团队 + 依赖图 + 预算"**（TeamStep.depends_on + FanOutCaps + subagent budget）是把单 Agent 扩展到多 Agent 协同的通用骨架，可迁移到任何需要并行分工的 Agent 任务（调研、代码审查、数据分析）。
  - **"证据闸门 + 独立验证"**是所有"Agent 报告关键结果"场景的必需品——财务、医疗、代码审查都应让结论与实际工具输出交叉验证，而非采信 Agent 自述。

## 5. 源码深度解读（真实源码，克制代码量）

**① 角色团队规划（`vulnclaw/agent/team.py`，真实代码结构）**

```python
TeamRole = Literal["adviser", "researcher", "developer", "executor"]
TeamDecisionAction = Literal["continue", "replan", "stop"]

@dataclass(frozen=True)
class TeamStep:
    role: TeamRole
    objective: str
    done_when: str
    depends_on: tuple[int, ...] | None = None
```
`TeamPlan` 带 `fallback_used` 标记，`TeamRunResult` 记录 `worker_results` / `adviser_decisions` / `replans_used` / `stopped_by_adviser`——adviser 可中途 stop 整轮，把"人类主管"的判断力注入多 Agent 循环。

**② 求解引擎（`vulnclaw/agent/solver.py`，843 行）**

从旧版 OODA 黑板图扩展而来，配合 `agent_graph.py` 的 `AgentGraph` 与 `FanOutCaps`（扇出上限）控制并行度；证据闸门逻辑在真实代码中由 `evidence_search/view` 等工具与执行闸门 `exec_gate.py` 配合实现。

**③ 上下文保管库（`vulnclaw/agent/context_vault.py`，538 行）**

大块工具输出不直接塞进上下文，而是存入 vault 按需检索（`evidence_list/search/view`），配合 `context_budget.py` 做预算管理——这是长会话 Agent 防止上下文爆炸的关键工程手段。

## 6. 社区口碑

- **规模增长**：4.1k⭐（较旧报告 1.1k 增长明显）/ 578 fork / 17 open issues，中文安全社区活跃。
- **一手 Issue 画像**（`gh api` 拉取的真实 issue）：
  - `#309 [open]` "Completion gate accepts any WORD{...} as verified flag → false 'Goal achieved' (ENV{HTTP_REFERER} case)"——**证据闸门被绕过的真实 bug**，社区发现"任意 WORD{} 都被当成 flag"，直指反幻觉机制的边界；
  - `#311 / #313 [open]` "moonshot 预设 kimi-k3 请求总带 temperature，Kimi 接口会拒绝"——模型参数兼容问题，同类 AutoFigure 的 #35 也遇到，反映国产新模型对接的共性坑；
  - `#310 [open]` "--stream 收尾对 verified_claims 切片崩溃：get_summary() 返回 int"——流式收尾的类型 bug；
  - `#315/#316 [open]` 支持 OpenRouter/OpenCode Zen 免费模型目录——国内用户降本诉求；
  - `#307 [closed]` "structured finding submission with mandatory independent verification"——结构化漏洞上报与强制独立验证已合并。
- **定位声明**：README 明示 `Scope-Authorized_Only`，强调仅授权测试；作者响应积极（已修多个 issue），但核心复杂度上升后，边界类 bug（#309 证据闸门绕过）值得持续关注。

## 7. 竞品对比 + 核心研判

| 维度 | VulnClaw | PentestGPT | burpgpt (PortSwigger) |
|------|---------|-----------|---------------------|
| 核心定位 | 独立 CLI/Web AI 渗透 Agent | ChatGPT 辅助渗透 | Burp Suite 插件 |
| 引擎 | solve/team/rounds 三态 + subagent | 固定对话 | 固定 |
| 多 Agent | ✅ team 角色团队 + 子代理 | ❌ | ❌ |
| 授权边界 | ✅ hackerone scope-guard / 执行闸门 | 弱 | 依赖 Burp |
| 代码审计 | ✅ codescan 子系统 | ❌ | ❌ |
| 反幻觉 | ✅ 证据闸门 + 独立验证 | ❌ | ❌ |

**研判**：VulnClaw 已从"单一 AI 渗透 CLI"演进为"多引擎 + 多角色 + 证据治理"的 Agent 平台，架构完整度显著高于同类；**但能力越强越依赖授权边界**——README 明确只做授权测试、未导入破限内容，使用者须自行确保合规。**风险**：Issue #309 暴露"证据闸门接受任意 WORD{...} 作为 flag"的误判 bug（ENV{HTTP_REFERER} 场景），说明反幻觉仍需打磨；多个内置工具 + 多 provider 的参数兼容（如 temperature）也需按模型调参。**适用**：授权红队、CTF、SRC 赏金、代码审计；不建议用于任何未授权目标。

## 8. 关键文件路径速查

- `vulnclaw/agent/solver.py`（843 行）— solve 主引擎
- `vulnclaw/agent/team.py`（627 行）— 角色团队规划与委派（本报告源码依据）
- `vulnclaw/agent/subagent/` — 子代理（solve/merge/budget/tooling/service/models/integration）
- `vulnclaw/agent/agent_graph.py` · `agent_graph` 的 `AgentGraph`/`AgentOutcome`/`FanOutCaps` — 图与扇出控制
- `vulnclaw/agent/context_vault.py`（538 行）· `context_budget.py` — 上下文保管与预算
- `vulnclaw/agent/{constraint_policy,exec_gate,hackerone_scope,anti_loop,correction_layer}.py` — 约束/执行闸门/授权边界/反循环/纠错
- `vulnclaw/agent/{builtin_tools,recon_tools,network_scan,finding_parser,runtime_diff_probe}.py` — 能力与工具
- `vulnclaw/codescan/` — 源码静态审计子系统
- `vulnclaw/cli/` · `frontend/` — CLI/TUI 与 Web 前端
- README（新仓 `Netw0rkNoob/VulnClaw`）— 引擎配置、工具清单、安全声明
