# 🔬 Tencent/WeKnora — 全方位深度调研

> 调研日期：2026-12-19 ｜ 数据源：GitHub API 实时抓取（README/VERSION/CHANGELOG/源码树/agent 源码/20 条一手 Issue）+ 中英文口碑多源
> 星标 **39,685**（旧稿 19,206，约 2×）｜ Fork 5,690 ｜ Open Issues 1,639 ｜ Go ｜ MIT（GitHub 字段显示 Other）｜ VERSION **0.9.1** ｜ 最近推送 2026-12-18
> 本文为**全文重写**：旧稿基于 v0.7.1 的 `think.go/act.go/observe.go/finalize.go` 五文件骨架，口碑章节自承"数据不可用，本轮未做逐条抓取"——架构与口碑均已严重过时。

## 📌 一句话定位

把散落在飞书/Notion/语雀/RSS/本地文件里的文档，经统一流水线变成「能问答的 RAG + 会多步推理的 ReAct Agent + 自动生长的知识 Wiki」三态输出的**企业级知识引擎内核**（微信对话开放平台底层框架，MIT 开源）。

## ⭐ 项目亮点（最具差异化）

1. **三态共用一条知识流水线**：RAG 快问、ReAct 多步推理、Wiki 自维护不是三个产品，而是同一份"解析→切分→混合检索→图谱"底座的三种投影；这是它与"只在向量层"的 RAG 库、"只在编排层"的 Dify 的根本分野。
2. **2026-09 的 v0.9.0 是质变版本**：一次性补齐**多智能体协作**（持久化子任务、独立会话、live 进度）、**自动化调度**（一次性/周期、时区校验、misfire 策略）、**三级写入权限**（read-only / confirm-before-change / automatic-write）与**人在环路审批**（持久化 prompt、暂停运行、scoped grant）——旧稿"三引擎合一"完全没覆盖这条主线。
3. **上下文压缩做成可恢复的 Checkpoint**：`compaction` 子系统的摘要精确落在某个已存 turn 上，下一轮直接复用而非重复摘要全历史，且失败时降级为原始归档而非卡死（细节见源码章节）——这是 README 绝不会写的工程深度。
4. **检索栈是开源同类里最深的**：BM25 稀疏 + Dense 稠密 + GraphRAG 图谱三路融合，多向量库扇出（ParadeDB/pgvector、Milvus、Weaviate、Qdrant、Doris、腾讯云 VectorDB），RRF 融合 + Rerank + 父节点感知检索，社区横评公认"检索深度最强"。
5. **微信生态零代码接入 + MIT 可商用**：公众号/企业微信/小程序原生通道，是国产企业知识库里少见的"合规可私有化 + IM 触达"组合。

## 🏗️ 项目架构全景

### 顶层模块（源码树 7,351 路径实读）
`cli/ client/ cmd/ config/ docreader/ frontend/ internal/ mcp-server/ migrations/ deploy/ docker/ helm/ miniprogram/`。相较旧稿，`internal/agent/` 已从 5 个文件扩张为一整套子系统目录：`approval/`（审批门）、`compaction/`（上下文压缩）、`hitl/`（人在环路）、`collaboration/`（多智能体协作）、`background/`（后台任务）、`hostreview/`（宿主审查）、`checkpoint.go`、`calibration.go`。`docreader` 走 gRPC（TLS+Token）对接解析服务，支持 PDF/Word/图片/Excel/PPT/EPUB 与 VLM/ASR。

### 四种部署形态（官方安装文档）
| 形态 | 入口 | 数据库 | 队列 | 适用 |
|---|---|---|---|---|
| Compose 标准 | `docker-compose.yml` | ParadeDB（PG17，BM25+向量合一） | Redis+Asynq | 生产/团队（推荐，默认 5 容器） |
| Compose 开发 | `docker-compose.dev.yml` | 同上 | 同上 | 应用在宿主机运行 |
| Helm | `helm/` | chart 内置 ParadeDB | 内置 Redis | K8s ≥ 1.25 |
| Lite 单二进制 | `make build-lite` | SQLite（FTS5+sqlite-vec） | 内存（无 Redis） | 个人/离线/低资源 |

默认 5 容器（app/frontend/docreader/postgresql-ParadeDB/redis），无需另装向量库；官方起步配置 4 核 8G（不含本地模型内存）。

## 💡 应用场景与启发（重点章节）

- **典型场景**：企业制度/合同问答、中文研报与公文检索、私有化 AI 客服底座、微信生态知识服务、图文混合扫描件档案库。文档散在飞书/Confluence/GitLab、要企业微信触达、要私有化多空间 RBAC 时，WeKnora 是现成答案。
- **可借鉴的解决方案模式 ①——"权限即审批等级"**：把写操作分成 read-only / confirm-before-change / automatic-write 三档， destructive 操作与普通写走不同审批规则（`gate.go` 的 `policy.Risk` + `policy.Action` 在源码层判定）。任何"让 Agent 动真格"的产品都该抄这套"风险分级 + 持久化授权"而非一刀切开关。
- **可借鉴的解决方案模式 ②——"压缩不等于删除"**：`compaction` 把"下一次推理看到什么"与"历史上发生过什么"彻底解耦，摘要失败还能降级为原始归档。这解决了长会话 Agent 最痛的上下文爆炸与不可恢复两难，是可迁移到任何 Agent 框架的范式。
- **给同类需求的思路**：想自研"带 Agent 的知识库"，直接参考其 ReAct 循环 + 混合检索 + 任务队列 Worker 池 + 权限范围 API Key 的组合；若只是想用，它比 graphrag（纯库）开箱即用，比 Dify 更聚焦知识而非通用编排。
- **反直觉提醒**：社区实测结论是"九成问答翻车不是大模型的锅，而是嵌入/重排模型没配对或换模型后没重建索引"——选型时别只看功能表。

## 🧠 核心源码解读（克制代码量，每段 5-15 行）

### 1. `internal/agent/compaction/compactor.go` — 双触发原因与"无物可压"熔断
```go
const (
    ReasonThreshold Reason = "threshold" // 常规：上下文越过预算
    ReasonOverflow  Reason = "overflow"  // 修复：provider 因窗口满拒绝/截断
)
// ErrNothingToCompact：keep-recent 预算外已无可压内容，调用方必须当作停止信号
var ErrNothingToCompact = errors.New("compaction: nothing outside the keep-recent budget")
```
`Result` 除 `TokensBefore/After` 外还带 `Degraded`（摘要失败降级为原始归档）、`SplitTurn`（切点落在单轮中间则额外生成 turn-prefix 摘要）、`Checkpoint`（精确落在某个已存 turn 的摘要，下一轮直接加载，避免重复摘要同一段历史）。`maxSummarizationAttempts=2` 限制单次压缩的 LLM 往返，失败宁用原始归档也不卡死当前轮——这是"避免每轮摘要死循环"这个包存在的根本理由。

### 2. `internal/agent/approval/gate.go` — 审批决策的可修改参数与会话内授权
```go
type Decision struct {
    Approved        bool
    ModifiedArgs    json.RawMessage // 批准时可替换原始参数
    AllowInSession  bool            // 批准后同类后续调用一并放行
}
func (g *Gate) Verdict(ctx, tenantID, serviceID, tool) policy.Verdict {
    rules := policy.Rules{Level: types.AccessLevelFromContext(ctx)}
    ... // 结合 workspace 显式标记、MCP 风险策略判定
}
```
`PendingRequest` 同时带 MCP 工具名与注册表工具名（`mcp_svc_tool`）、`GrantRisk`；`Gate` 通过 `hitl.Broker.RegisterKind` 注册 Approval prompt，审批超时由 `ToolApprovalTimeoutSeconds` 控制，恢复时走 `ResumeDecision`。设计要点：审批不是简单 yes/no，而是"可改参数 + 可作用于整个会话"——把人工确认变成可复用的授权凭证。

### 3. `internal/agent/engine.go` — 主循环与迭代预算
`Execute()` / `executeLoop()` / `runReActIteration()` / `runRoundTools()` 构成主链；`withinIterationBudget()`、`loopGuards`、`finishStalledTurn()` 处理卡死回合；`forceCompaction()` 在超预算时主动压缩；`SetDesktopEnabled` / `SetWorkspaceLayout` 把桌面沙箱纳入上下文。相较旧稿的 5 文件示意，真实实现还包含图像描述（`describeToolImages`）、Langfuse span 埋点、流式答案关闭与截断处理。

## 📐 架构决策与版本演进

- **v0.9.0（2026-10-29）**：assistant 工作区助手、多智能体协作、automations、权限与审批、沙箱按用户复用、后台 shell、图片 OCR 流水线、RRF 与独立 JSON 知识图谱搜索 API；升级需跑 PG 迁移 000119–000134 / SQLite 000037–000051。
- **v0.9.1（未发布，VERSION 已写 0.9.1）**：个人凭证库（密码静态加密、仅 HTTPS + 双白名单域名）、每沙箱会话独立桌面与浏览器、父节点感知检索、可手动维护 Wiki、取消时停止压缩与知识文件准备；PG 迁移 134→137 / SQLite 51→53，**降级可能丢失已存凭证**。
- **设计红线**：0.x 语义，minor 约 21 天一版且每版常带 Breaking Changes（v0.8.0 移除 Local host-process 沙箱、Docker 沙箱默认关闭）；深度二开必须持续跟进上游。

## 🌐 全网口碑画像（旧稿"数据不可用"整段重写，多源交叉）

### 好评共识（有实测支撑）
- **跨文档综合问答"两个等级"差距**：CSDN 实测把 800+ 篇 Obsidian 笔记全量导入，"我在哪些笔记里提到过数据库索引优化"这类问题能整合成有逻辑的答案，全文搜索只能给碎片。
- **图谱与摘要开箱即得**：夜雨聆风实测 100+ 篇技术文档自动生成摘要 18 条、实体 97 个、图谱 500 节点 / 24 类型，带结构化信息卡；评价"不一定最强，但可能是开箱即得最完整的"。
- **检索深度公认第一**：Stellar DC 基于五项目源码阅读的横评判定"WeKnora 在检索深度维度上做得最深"（BM25+向量+图谱三路）；sumshare 14 平台横评里 RBAC/SSO/审计社区版全有的只有 WeKnora 与 Onyx。

### 差评共识 / 踩坑高发区
- **重**：默认 5 容器空转约 4GB 内存；`.env.example` 达 44KB；无 AVX2 指令集老 CPU 上 ParadeDB 启动失败（官方 2026-09-17 出修复镜像）——什么值得买、TokenFly 均点名。
- **问答翻车多为配置问题**：GitCode 专文指出三坑——换嵌入模型未重建索引、嵌入与重排模型不配对、盲目上更贵重排反而更差，"九成翻车不是大模型的锅"。
- **0.x 稳定性承诺弱**：GitCode《0.x 版本就敢标企业级》直指"企业级"是 README 营销话术，0.8.0 移除沙箱后端、0.9.0 强制数据库迁移；1,639 open issue 中含功能建议与开源任务，不能等同故障数。
- **无文件夹层级**：个人版实测吐槽"没有文件夹/文档分类概念"，与在线 IMA 体验有差距。

### 争议焦点（高价值信号）
- **星标增速异常**：Reporadar 记录多次无法归类的跃升，2026-09-14~30 约 +7.1k 星、峰值单日 1.1k，并标注"4 stars 已被 GitHub 移除"；TokenFly 判断增速更像中文自媒体集中推荐而非长期口碑自然累积。
- **Bus Factor 风险**：Reporadar 抽样显示三人贡献 80% 提交（NianJiuZst 38% / lyingbug 37%）；aireview 给出 **5.8/10**、"值得关注但带有真实维护风险"，并指许可证字段 NOASSERTION（主体 MIT + 第三方声明，需读完整清单）。
- **国际声量小**：Hacker News 唯一一次提交仅 2 分，知名度远低于星标数暗示。

### 一手 Issue（2026-12 当期）
- **#7113**：知识移动失败后文档永久卡死，无法删除/重建/再次移动（unfinished move 死锁）；#7114 为修复 PR。
- **#5534**：v0.9.0 中 `PATCH /api/v1/models` 静默忽略参数更新，API 返回 ok 但配置未变，受害者只能直接改库并重启——典型的"假成功"陷阱。
- **#4963 / #5916**：MinerU 结果 ZIP 解压图像硬编码 512MiB 上限，v0.8.3 能解析的 PDF 在 v0.9.0 直接失败；#4963 加了 `WEKNORA_MINERU_MAX_IMAGE_BYTES` 覆盖，但 #5916 指出 1GiB 下载/64MiB 单条目上限仍硬编码，环境变量救不了。
- **#6991**：MCP 按需发现后保持顶层 tools 稳定，减少 ReAct 多轮调用的前缀缓存未命中——印证"工具描述稳定性"是大模型缓存命中率的关键。

### 口碑来源链接（可点击核验）
- 中文横评：[中小企业开源 RAG 知识库怎么选：14 个平台实测横评](https://www.sumshare.cn/blog/2026/09/19/sme-rag-platforms)、[当文档堆成山：WeKnora 和那些想把知识用起来的开源平台](https://futurepicker.com/?p=4800)、[智柴网：WeKnora 三模一体与自维护闭环](https://zhichai.net/topic/178633546)
- 实测长文：[CSDN：Obsidian 800+ 笔记联动实测](https://blog.csdn.net/weixin_29061041/article/details/166973090)、[夜雨聆风：为什么可能是最完整的知识库 RAG 方案](https://www.yeyulingfeng.com/a/1086643.html)、[什么值得买：4 核 8G 老机器跑本地知识库](https://post.smzdm.com/p/ae6vwq53/)
- 踩坑与批评：[稀土掘金：WeKnora 的 8 个高频坑](https://juejin.cn/post/7708364179639828514)、[GitCode：0.x 就敢标企业级？](https://blog.gitcode.com/b50f337002b18af0d184ea8799ce0c1b.html)、[GitCode：重排与嵌入模型没配对的三个坑](https://blog.gitcode.com/b9c878ec5ac76ec7786635e12cf9567a.html)、[TokenFly 行业评价](https://tokenfly.club/zh-TW/products/weknora)
- 第三方评分：[AI Review Rating 5.8/10](https://aireviewrating.com/tools/weknora)、[RepoRadar 提交/星标分析](https://reporadar.ai/Tencent/WeKnora)
- 一手 Issue/PR：[#5534 PATCH /api/v1/models 静默忽略](https://github.com/Tencent/WeKnora/issues/5534)、[#4963 MinerU 图像预算覆盖](https://github.com/Tencent/WeKnora/pull/4963)、[#7113 知识移动死锁](https://github.com/Tencent/WeKnora/issues/7113)

## ⚔️ 竞品对比

| 维度 | WeKnora | Dify | RAGFlow | FastGPT / MaxKB | graphrag |
|---|---|---|---|---|---|
| 定位 | 知识引擎内核（RAG+Agent+Wiki） | 全栈 AI 应用编排 | 深度文档解析 | 轻量知识库/工作流 | 纯 GraphRAG 算法库 |
| 检索 | 三路（BM25+Dense+GraphRAG）+RRF+Rerank | 双路 | 双路+DeepDoc | 双路 | 图增强 |
| 文档解析 | anydoc/MinerU/OCR 模块化，复杂表格会丢结构 | 依赖第三方预处理 | DeepDoc 版面/表格最强 | 基础 | 弱 |
| RBAC/审计 | 社区版四级 RBAC+审计全有 | 社区版无 | 部分在付费版 | 部分在付费版 | 无 |
| 部署 | 5 容器 / K8s / Lite | 16 容器（实测） | 5 容器 | FastGPT 多含 Mongo | 库需自搭 |
| 许可证 | MIT（字段 Other） | 改版 Apache 附加条款 | Apache/SSPL 口径不一 | 改版 Apache / GPLv3 | MIT |

**选择建议**：复杂 PDF/表格为主 → RAGFlow；要把 AI 嵌进业务流程做 Agent 分支 → Dify；中文团队求快求稳 → FastGPT；知识来源分散 + 要微信/IM + 要私有化多空间治理 + 要自动 Wiki → WeKnora；已有 Dify/RAGFlow 工作流生态 → 不要迁移，把 WeKnora 当 MCP 知识召回挂进去即可。社区共识：别靠功能表拍板，拿自己的 20–50 份真实文档各跑一遍。

## 🎯 核心研判

- **优势**：三态一体的知识引擎内核定位清晰；检索栈最深；MIT 可商用 + 微信生态 + 企业 RBAC/审计；迭代极快（近 90 天 1.6k 次人提交、PR 中位合并 2 小时）。
- **风险**：① 0.x 阶段 Breaking Changes 与强制数据库迁移，深度二开成本高；② 提交高度集中（3 人 80%）的 Bus Factor；③ 星标异常跃升 + NOASSERTION 许可证字段带来的"成熟度错觉"；④ 资源重、配置敏感、安全需自己兜底（注册默认开放、沙箱与凭证边界）。
- **适用场景**：有专职运维、文档量大且来源分散、强合规 + 微信触达的团队；**不适用场景**：手机端轻量提问（移动适配未完成）、纯 SaaS 需求、不愿读源码做深度定制的小团队。
- **趋势判断**：上升期但带维护风险。v0.9.x 从"知识库"向"带审批与调度的 Agent 平台"扩张，方向正确；但能否把 Bus Factor 从 3 人降下来、把 0.x 稳定性承诺立住，是未来一年的关键观察点。

## 📂 关键文件路径速查

| 路径 | 作用 |
|---|---|
| `internal/agent/engine.go` | ReAct 主循环、迭代预算、卡死回合处理、Langfuse 埋点 |
| `internal/agent/compaction/compactor.go` | 上下文压缩：threshold/overflow 双触发、Checkpoint、降级归档 |
| `internal/agent/compaction/{cutpoint,fallback,overflow,prepare}.go` | 切点、失败回退、溢出修复、压缩准备 |
| `internal/agent/approval/{gate,tool_policy,mcp_risk,grants}.go` | 审批门、风险策略、会话内授权 |
| `internal/agent/hitl/{broker,store,reaper}.go` | 人在环路的 prompt 代理与存储 |
| `internal/agent/collaboration/` | 多智能体协作（绑定/父任务/恢复/状态） |
| `internal/agent/checkpoint.go` `calibration.go` | 检查点与校准 |
| `docreader/`（gRPC） | 多格式解析 + VLM/ASR，TLS+Token |
| `mcp-server/` `cli/` | MCP 服务与 CLI（供其他 AI 工具调用） |
| `CHANGELOG.md` `VERSION` | 版本演进（0.9.1 未发布）与升级迁移说明 |
| `docker-compose.yml` `helm/` `docs/subpath-deployment.md` | 部署与子路径反代 |
