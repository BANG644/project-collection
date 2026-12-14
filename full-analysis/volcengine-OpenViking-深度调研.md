# 🔬 volcengine/OpenViking 全方位深度调研（全文重写升级）

> 调研日期：2026-12-15 ｜ 星标：43,653 ⭐（旧稿 30,052）｜ Fork：~2,700 ｜ Open issues：1,893 ｜ 语言：Python（核心）+ Rust CLI ｜ 协议：AGPL-3.0（分组件例外见第七节）
> 版本：v0.4.15（旧稿）→ **v0.5.9**（本次）；数据来源：gh contents API 实读 `context_assembler/` 等真实源码 + gh issues + 第三方评测/CVE 数据库交叉验证
> 重写说明：旧稿口碑以「第三方数据源不可用」收尾、架构停留在 v0.4.15。本次补齐 v0.5 全新上下文装配子系统、一手可靠性 Issue、两个 CVE 与第三方横评；旧稿的目录树/Context 模型等仍有效内容予以保留。

## 📌 一、项目定位（一句话）

字节跳动火山引擎开源的「面向 AI Agent 的自演化上下文数据库」：用一套 `viking://` 虚拟文件系统把 **Agent Memory（记忆）、Knowledge RAG（知识）、Skills（技能）** 统一成可 `ls/tree/find` 的同类对象，以「L0/L1/L2 分层加载 + 目录递归检索 + 会话自动沉淀 + 单次请求上下文装配」让 Agent 像操作文件一样管理自己的上下文。源自 VikingMem 论文（arXiv:2605.29640，VLDB 2026）。

## 🏆 二、项目亮点（差异化）

1. **三层上下文统一为「虚拟文件系统」**：记忆、资源、技能都映射成 `viking://` URI，Agent 用确定性文件原语（而非黑盒向量库调用）定位与操作上下文——这是与「再写一个 vector store wrapper」类方案的本质区别。
2. **L0/L1/L2 三级分层加载**：写时即生成 L0 摘要（~100 token）、L1 概览（~2k token）、L2 原文，检索时按需下钻（官方称省 34%–91% 输入 token，属厂商自测口径）。
3. **v0.5 新增「单次请求上下文装配（context assembly）」**：把过去每个 Agent 插件各自跑的「分类搜索→逐条读」多轮循环，收敛成**一次 HTTP round trip**，`assemble_context()` 统一做扩展→召回→rerank→预算→分层降级→渲染→去重，所有插件一次性继承预算与跨轮去重能力（旧稿完全没有这条主线）。
4. **会话即记忆、案例可演化成技能**：会话提交后异步抽取偏好/实体/事件/案例，再从「cases→experiences/trajectories→session skills」自动沉淀，形成自演化闭环（且门控：无 case 不训练，避免噪声入库）。
5. **分发面广 + 生态伙伴**：Claude Code / Codex / OpenClaw / Hermes / Cursor / TRAE / OpenCode / LangChain 原生集成 + MCP + Python/TS SDK + Rust CLI；生态含 deer-flow、NoKV、Hermes Agent。

## 🏗️ 三、核心架构（v0.5.9，contents API 实读）

系统五层：Client → Service（FS/Search/Session/Resource/Pack/Debug）→ 三大引擎（Retrieve/Session/Parse）→ Compressor → Storage（AGFS 内容层 + Vector Index 索引层）。存储「内容/索引」分离：AGFS 存 L0/L1/L2 全文（已用 Rust 重写 RAGFS，支持 localfs/s3fs/memory + 多写备份），Vector Index 只存 URI/向量/稀疏向量/元数据、不含文件内容。

三类上下文共用同一棵树与同一套 `Context` 模型（`core/context.py`）：`ContextType = {skill, memory, resource}`、`ContextLevel = {ABSTRACT:0, OVERVIEW:1, DETAIL:2}`，类型与归属由 URI 推断（`context_type_for_uri`/`owner_fields_for_uri`），加一类上下文近乎零侵入。预设目录 `viking://user/<id>/{memories/{preferences,entities,events,cases,patterns,tools,skills,trajectories,experiences}, resources/, skills/}` + 共享 `viking://resources/`。

**v0.5 新增的上下文装配管线**（`openviking/retrieve/context_assembler/`）：

```
pipeline.py        assemble_context() —— 单次请求的编排总入口
  ├─ expansion.py          expand_queries()        查询扩展
  ├─ gather.py             gather_candidates()     多源召回 → Candidate
  ├─ rerank_scoring.py     Reranker                 精排（图像/纯过滤查询跳过文本 rerank）
  ├─ budget.py             plan_entries()          token 预算 + 先广后深分层填充
  ├─ tiers.py              needs_content/prefetch_contents  L0→L1→L2 分层降级
  ├─ render.py             render_context()        渲染
  └─ rewrite.py            rewrite_context()       服务端可选重写（默认关）
  + ledger.py RecallLedger（跨轮去重）、params.py 参数归一化
```

设计哲学（源码 doc 原文要点）：「分数集中在一个窄带内，把全部预算押在 top hit 上是坏赌注；每个候选先按其类别默认 tier 放置，有余量才下钻；超大的 tier 回退到上一级而不是截断」。

## 💡 四、应用场景与启发（重点章节）

- **统一「记忆/RAG/技能」的上下文数据库**：核心启发是把三者「降级为同一棵树上的不同节点」——用 URI 命名空间代替多后端拼接，新增上下文类型只加 `context_type` 与预设目录，不必重构接入层。同类需求应优先问「能否用一个命名空间 + 一个索引统一所有上下文」。
- **分层加载是省 token 的廉价杠杆**：相关性判断在 100 token 内完成、必要时读 2k 概览、最后才读全文——先做扎实「摘要层」比堆长上下文窗口划算（但 34%–91% 是厂商自测，需自行复现）。
- **目录递归检索带来「上下文完整」**：先定位目录再下钻，结果自带兄弟/父级上下文，适合代码仓库、文档树等天然分层数据；每次检索保留浏览轨迹便于生产 debug。
- **「单次请求装配」是 v0.5 最值得借鉴的工程模式**：当多个 Agent 插件各自实现「搜索→读取」循环时，把预算/降级/去重/渲染收敛到一个服务端入口，既减少 round trip 又让所有插件统一继承策略——这是「横切关注点下沉到服务层」的典型范例。
- **让记忆「长出技能」是质变点**：设计「案例→模式→技能」蒸馏通道，能力随使用累积，而非只做相似度召回；但必须像它一样做 case 门控 + `memory_policy` 白名单 + self/peer 隔离，否则记忆越多越脏。
- **不适用/需谨慎**：简单单查询 RAG（纯向量库更轻）、需要双时序查询（Zep/Graphiti 更强）、TypeScript/Go 一等 SDK 缺失、闭源商用改源码做服务（AGPL，见第七节）、对写入延迟敏感（commit 阶段 LLM 调用有成本/延迟）。

## 🧠 五、源码深度解读（3 个核心模块，v0.5.9 真实源码）

### 1) `openviking/retrieve/context_assembler/pipeline.py` — 一次请求装配总入口

```python
"""Single-request context assembly: retrieve, budget, render, optionally digest.
One HTTP round trip replaces the per-type search-then-read loops each harness
plugin used to run, so every plugin inherits budgeting, tier degradation and
cross-turn dedup from one implementation."""
async def assemble_context(*, service, ctx, ...):
    session = await _load_session(service, ctx, session_id, auto_create=...)
    reranker = _context_reranker(service, params)  # 无文本/image_url 查询直接跳过
    ...  # expand -> gather -> rerank -> budget -> tier -> render -> rewrite
```

要点：`_load_session` 与 `_context_reranker` 都是**降级式**设计——session 不可用（NotFoundError/任意异常）就记 `degraded:True` 后继续装配，图像查询或无文本查询不启用文本 rerank。这是生产级「局部失败不拖垮整请求」的写法，旧稿的检索章节完全没有这一层。

### 2) `openviking/retrieve/context_assembler/budget.py` — token 预算的「先广后深」

```python
SEPARATOR_TOKENS = 1
def per_entry_cap(max_tokens: int, candidate_count: int) -> int:
    """Twice the average share, guiding the first pass rather than the total."""
    return max(1, max_tokens // max(1, candidate_count) * 2)

def _tiers_down_from(candidate, tier):
    order = list(reversed(TIER_ORDER[: TIER_RANK[tier] + 1]))
    if tier == "abstract" and abstract_substitute(candidate) == "overview":
        order.insert(1, "overview")   # abstract==全文时，overview 是更便宜的替代
    return order
```

要点：`per_entry_cap` 取「平均份额的 2 倍」而非总量，用于第一轮广度填充；`abstract_substitute` 处理「某候选的 abstract 其实就是全文」的退化情形，把 overview 插为更便宜的替身，而不是让它占满预算。这些都是 README 不会写的预算细节。

### 3) `openviking/session/compressor_v3.py` + `session.py` — 自演化闭环的门控

会话 `commit` 先落盘归档 `messages.jsonl` 再删活动历史（可恢复），封装 `SessionCommitMsg` 入队由异步 Processor 抽取。真正「自演化」在 `extract_long_term_memories`：普通抽取产出 `cases` 后，**仅当至少一个 case 存在**才触发 `train_from_extracted_cases`（experiences/trajectories/skills）；关闭 evolution 时走 `extract_session_skills` 只抽技能不产 evolution 记忆；`MemoryIsolationHandler.calculate_memory_uris` 按 self/peer 安全与否逐条决定落库 URI。**门控 + 隔离**是这套自演化不污染长期记忆的关键（也正因如此，第五节 Issue #4345 的队列风暴才危害巨大）。

## 🌐 六、全网口碑画像（第三方具名来源 + 一手 Issue）

- **AIFoss 独立评测（2026-10-11）**：https://aifoss.dev/blog/openviking-agent-memory-context-database-review-2026 。**纠正许可认知**：多数报道称 Apache-2.0，实际主仓 AGPLv3（仅 `crates/ov_cli` 与 `examples/` 为 Apache-2.0、Hermes 插件 MIT），另有付费 Self-Managed 商业版（open-core）。结论「内部用 AGPL 不吃亏」，但单 chatbot RAG 用普通向量库更省事。
- **Tekai 安全审计（2026-04）**：https://tekai.dev/catalog/openviking 。**两个月内两个 CVE**：CVE-2026-22207（CVSS **9.8**，省略 `root_api_key` 时未认证获得 ROOT——「insecure by default」）、CVE-2026-28518（`.ovpack` 导入路径穿越）；另指出文件名冲突设计缺陷（URI 用文件名非全路径）、重工具链（Python 3.10+/Go 1.22+/GCC 9+）、与 kimi-k2.5 等分离 reasoning 字段模型不兼容。
- **Not A Tech Guy（2026，4 万星报道）**：https://www.notatechguy.com/bytedance-s-openviking-agent-context-database-hits-40-000-github-stars 。核心批评「benchmark 全部自报」——LoCoMo/tau2-bench 跑在字节自家 Doubao 2.0 Pro 上，无同行评审/第三方审计，「4 万星衡量的是关注度不是证据」。
- **Harness Hub 对抗性评测（2026-10-29）**：https://www.harness-hub.org/projects/openviking 。记录用户报告的记忆抽取脆弱（llama.cpp 返回 list 而非 dict → 空记忆）、数据完整性 bug（L0 摘要未生成、任务显示完成但对象存储无文件）、大批量 PDF 瓶颈，并指出「中文社区外几乎无讨论（1 条 HN 帖/1 评论）、pre-1.0」。
- **AgentMemoryBook 横评**：https://github.com/A7um/AgentMemoryBook/blob/main/chapters/providers/openviking.md 。对比 OpenClaw 基线 35.65%→52.08% 任务完成、token 24.6M→4.3M；对比 OpenClaw+LanceDB 44.55%/51.6M——即 +17% 完成率、比朴素向量 RAG 少 92% token（该页面把许可写成 Apache-2.0，与 AIFoss/仓库 LICENSE 冲突，**以 AGPL 为准**）。局限：alpha 成熟度、无双时序查询、commit 时 LLM 成本。
- **一手 Issue（最硬信号，多为本次新抓）**：
  - #4345（https://github.com/volcengine/OpenViking/issues/4345）：多个 Phase 2 commit 排队时，后到的.commit 在前置仍 pending 时被出队，`resume_queued_commit()` 返回 False 后**无延迟/退避/去重/上限地立即重入队**，形成热 dequeue/ack/requeue 风暴。与 #9360「allow_ownerless_ready=true 后任务永远 running + SessionCommit ~1/s 热循环」同源——直接命中第五节的队列架构。
  - #7350（https://github.com/volcengine/OpenViking/issues/7350）：`FileStore.get()` 把权限错误/Windows 共享锁/IO 错误一律吞成 `None`，`PersistentDict` 误判「无数据」后**把原文件覆写成 `{}`**——本可恢复的临时不可读变成永久数据丢失（修复 PR #7157）。
  - #5632：ollama/qwen3:14b 下 **97/97 归档存了空记忆操作**，`errors=[]` 且 `finish_reason=stop`（解析器静默丢弃未知顶层 key）；#5164：skill 沉淀在路径锁冲突时 0ms 超时静默失败、留空目录但 dashboard 仍计入技能数；#9364：Go 目录上传把 dot segment 当 source name。
  - 迁移风险：Hermes 插件 PR #46326 记录跨 memory-URI 变更升级时**旧记忆被静默搁浅**（磁盘有数据但 search 返回 0）。
- **中文社区**：CSDN/掘金/蘑菇博客多篇（如 https://adg.csdn.net/6a85221110ee7a33f29cb10d.html ），批评 AGPL 商用限制、百 GB 级扩展性未证、缺多租户权限隔离、embedding API 成本低估、LoCoMo/tau2 基线是「无记忆原生 Agent」故优势被最大化。以上均为第三方口径。

## ⚔️ 七、竞品对比 + 核心研判

| 维度 | OpenViking | Mem0 / Honcho | Zep / Graphiti | claude-mem | 朴素向量库(RAG) |
|---|---|---|---|---|---|
| 统一对象 | Memory+RAG+Skills 统一 `viking://` | 记忆层为主 | 知识图谱+双时序 | Claude 会话长期记忆 | 仅文档片段 |
| 检索 | 目录递归 + 单次装配 + rerank | 相似度召回为主 | 图遍历+时序 | 向量/文件 | 向量检索 |
| 自演化 | cases→experiences→skills 门控沉淀 | 有巩固概念 | 图谱沉淀 | 主要「记住」 | ❌ |
| 双时序查询 | ❌ | ❌ | ✅ 强项 | ❌ | ❌ |
| 许可 | **AGPL-3.0** + 组件 Apache | 多为主流宽松 | 各异 | 见其仓库 | 各异 |

**核心研判**：OpenViking 的抽象层级确实高于「再包一层向量库」——文件系统隐喻 + 统一命名空间 + 分层加载 + 案例→技能蒸馏，在天然分层的长会话/代码仓/文档树场景有结构性优势；v0.5 的「单次请求装配」把横切策略下沉到服务端，是明显成熟化信号。**但四条硬风险必须 weighed in**：① **许可**——主项目 AGPL-3.0，内部/调用不触发开源义务，但「改源码并以网络服务对外」会触发 AGPL §13；组件例外（ov_cli/examples Apache-2.0）需按路径逐一确认。② **安全**——两月内 CVE-2026-22207（CVSS 9.8 "insecure by default"）+ -28518，部署前必须设 `root_api_key` 并审计 `.ovpack` 导入。③ **数据可靠性**——#7350 静默覆写元数据造成永久丢失、#5632 小模型下 97/97 空记忆、#5164 技能沉淀静默失败但 dashboard 假成功，说明「自演化」链路的可观测性远未达标；#4345/#9360 的队列热循环在并发提交下会放大问题。④ **证据质量**——所有性能数字（80%+ 准确率、token↓91%）均为厂商自测、无独立复现；社区讨论高度集中在中文圈、pre-1.0。结论：适合愿意投入自测与运维、且内部使用（规避 AGPL 风险）的团队做 Agent 记忆基础设施；不适合对开箱即用数据可靠性/双时序查询/TS SDK 有硬要求的场景。采纳前务必用自己的模型与语料复现 recall 与记忆抽取成功率。

## 📂 八、关键文件路径速查

- `openviking/retrieve/context_assembler/pipeline.py` — **v0.5 单次请求装配总入口**（本次独家）
- `openviking/retrieve/context_assembler/budget.py` — token 预算「先广后深」+ tier 降级（本次独家）
- `openviking/retrieve/context_assembler/{expansion,gather,ledger,render,rewrite,tiers,params}.py` — 装配各阶段
- `openviking/retrieve/hierarchical_retriever.py` — 分层递归检索 `HierarchicalRetriever`
- `openviking/retrieve/intent_analyzer.py` — LLM 查询改写为 0–5 个 TypedQuery
- `openviking/core/context.py` / `directories.py` / `skill_loader.py` — 统一 Context 模型、预设目录树、SKILL.md 解析
- `openviking/session/session.py` / `compressor_v3.py` — 会话 commit 入队 + case→skill 自演化门控
- `openviking/storage/vectordb/store/file_store.py` — `FileStore.get()`（#7350 静默覆写根因）
- `docs/design/session-memory-extraction-flow.md` / `docs/en/concepts/{05-storage,06-extraction,07-retrieval}.md` — 设计文档
- 一手 Issue：#4345/#9360（队列热循环）、#7350（数据丢失）、#5632（空记忆）、#5164（技能静默失败）、#9364

## 🧪 研究方法与数据来源

gh contents API 实读 v0.5.9 的 `context_assembler/pipeline.py`/`budget.py` 等真实源码；gh tags 确认 v0.4.15→v0.5.9 演进；gh issues 抓取 #4345/#9360/#9364/#7350/#5632/#5164；WebSearch 交叉 AIFoss（许可纠正）、Tekai（CVE）、Not A Tech Guy（基准自报质疑）、Harness Hub、AgentMemoryBook 与中文社区评测。所有第三方数字标注来源与立场，厂商自测数字明确标注，未编造数据。
