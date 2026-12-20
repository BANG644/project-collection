# strelov1/freehire 深度调研

> 调研日期：2026-12-21 ｜ 星标：4,070 ⭐（旧稿 2,253，+81%）｜ 语言：Go + SvelteKit ｜ 许可：MIT ｜ 默认分支：main ｜ 40 open issues
> 重写说明：旧稿（2026-10-22）源码为「伪代码示意」，口碑 0 外链，且把匹配模块写成 `internal/cvmatch`（真实路径是 `internal/candidate/cvmatch`）。本版全部替换为 contents API 实读的真实源码路径与行为、Product Hunt/HN 一手口碑与可点击外链。

## 一、一句话定位

freehire 是自托管的开源求职搜索引擎——从公司 ATS 源头直采职位、去重归一后提供多维分面检索，并用「确定性评分 + 可选 LLM 分析 + agent 友好 API」串起求职闭环，主打「无注册墙、无付费墙、无 lock-in」。

## 二、项目亮点（差异化）

1. **源头直采 + 单一 schema 去重**：Product Hunt 官方口径为 98 个 ATS 平台（Greenhouse/Lever/Ashby/Workday/Personio）+ 聚合器，索引 3M+ 实时职位；HN Weekly 明确提示「3M+ 是发布时宣传口径，非固定数量」，作者自陈去重靠工程经验+监控+告警+用户反馈，仍会出错。
2. **Agent-first 设计**：API-first + MCP server + CLI + 浏览器扩展 + ChatGPT Actions，明确「一半聚合器屏蔽 AI agent」是痛点，让 AI 助手代替用户扫全市场。
3. **确定性评分与「不编造」纪律**：CV↔职位匹配分是确定性、免费、不调用模型（`cv_job_match.go` 注释明确 "no model is called, so nothing here is metered"），LLM 只做可选拟合分析；职位 feed 重排则用可关闭的 Jev 外部排序器（有 key 才启用）。
4. **严格的工程纪律作为 README 内容**：`AGENTS.md` 把「付费 AI middleware、邮件接管防御、所有者隔离」列为改动前必读约束；公开计数走快照、SQL 改动不改已应用迁移、Go 提交前必跑 gofmt/vet/test——这种「把治理写进仓库」的做法在同类项目里罕见。
5. **多端 + 自托管**：Docker Compose 一键起，2026-09 已上架 App Store（freehire: open job search），本地 SvelteKit 前端 + Chrome 侧栏扩展。

## 三、核心架构

- **服务层**：Go + Fiber v2，`internal/api/handler/` 承载 HTTP 端点（`cv_job_match.go` / `job_match.go` / `match_analysis*.go` / `feed_rank.go` 等，均有对应 `_test.go` / `_integration_test.go`）。
- **数据层**：PostgreSQL + pgvector、sqlc（SQL 生成类型安全访问，无 ORM）、Meilisearch（全文+分面）、Redis（限流/扇出）、S3 兼容对象存储；`migrations/` 为 schema 源。
- **Worker 模型**：`cmd/` 下独立一次性 worker（ingest/enrich/embed/reindex/tg-ingest 等），cron 调度；`harvest/` 目录承载抓取。
- **领域包**：`internal/candidate/`（cv / cvmatch / matchanalysis / jevrank）、`internal/ingest/sources/`（ATS adapter + aggregators，每个 adapter 带 `*_test.go` 与 testdata）、`internal/search/`（feed/search）、`internal/dict/`（skilltag 字典）。
- **前端**：`web/`（SvelteKit）、`extension/`（Chrome 侧栏）、`design-system/`；`openspec/` `plans/` `docs/superpowers/` 存放设计文档。

> 注：旧稿把匹配模块写成 `internal/cvmatch` 与 `internal/matchanalysis`，真实源码在 `internal/candidate/cvmatch` 与 `internal/candidate/matchanalysis`。

## 四、应用场景与启发

- **求职/招聘闭环**：搜索 → 简历定制 → 申请追踪 → 面试演练；「免费托管站 + 自托管」双路径，个人用户零成本试、团队可控数据。
- **「公共数据聚合 + 私有 AI 增强」范式**：从多源抓取/归一/实时索引到 AI 辅助申请，可复用到房产、招标、论文等任何「公共数据 + 私有增强」场景。
- **确定性优先的混合评分设计**：底层可复现的确定性分、上层可选 LLM 分析且不编造——既享 LLM 表达力又保可审计，是「可信 AI 应用」的纪律样板。
- **Agent 友好 API 的价值**：把「给人看的搜索页」和「给 agent 调用的 API/MCP」同时做，是 2026 年数据类产品的必备双入口。

## 五、源码深度解读（contents API 实读）

**1) `internal/api/handler/cv_job_match.go` —— 可审计的确定性匹配**
真实实现揭示三个旧稿完全没有的边界处理：

```go
// GetCVJobMatch: cookie-only + owner-scoped；外来 id 与不存在同答 404
// 两种「无 vacancy」必须区分，否则调用方无法处理
if !tailored.IsTailored {
    return nil, fiber.NewError(fiber.StatusConflict, "this is a base CV...")
}
if tailored.JobID == 0 {
    return nil, fiber.NewError(fiber.StatusConflict, "the vacancy ... no longer exists")
}
analysis, hasAnalysis := h.fit.Optional(ctx, userID, tailored.JobID)
// 缺失分析只降级 Requirements Coverage，不让整个读取失败
```

关键行为：匹配基于渲染后 PDF 的文本层、只针对绑定 vacancy；确定性、免费、不调用模型；外部 id 与缺失 id 同样 404（所有权隔离）；分析缺失时「三分类分数」仍返回，因为「部分分数比拒绝更有用」。

**2) `internal/api/handler/feed_rank.go` —— 可关闭、可回退的重排器**
```go
func newFeedReranker(key string, c cache.Cache) *feed.Reranker {
    if key == "" { return nil }   // 无 Jev key → 关闭 re-rank
    return feed.NewReranker(jevrank.New(key), c, feed.DefaultBudget, feed.DefaultTTL)
}
```
`rerankCards` 的纪律更值得借鉴：①任何失败保持 skill 顺序（注释标 AD-11 决策），卡片内容不变只改顺序；②用 CV 的 `ID + UpdatedAt.UnixNano()` 做 version，避免简历更新后缓存不失效；③`meta.ranking` 回报实际使用的策略（skills / rerank / fallback），让结果可解释。

**3) `internal/ingest/sources/` —— adapter 注册与测试同仓**
目录实读显示 `aarivi.go` / `adp.go` / `academictransfer.go` 等每个 adapter 都配 `*_test.go`，`aggregators/` 下有 indeed / careerjet / eures / nofluffjobs 等 10+ 聚合器及 `testdata/`；新增来源 = 一个 adapter + 注册行。旧稿的「新 adapter + 一行注册」叙事方向正确，但未给出真实路径与测试纪律。

## 六、社区口碑（一手外链）

- **Product Hunt 发布**：[产品页](https://www.producthunt.com/products/freehire) 5.0/5（4 reviews，71 followers），2026-08-26 上线；作者 Ilya Strelov 自述「我正在求职，一半聚合器屏蔽 agent、强行注册、重复 recycling、甚至付费才能看职位」；评论 Jesse Clark 称「免费开源就给到 CV 定制+AI 改进+申请追踪，比收 $40/月的工具还全」；作者 2026-09-23 更新 [App Store 上架](https://apps.apple.com/us/app/freehire-open-job-search/id6801885119)。
- **HN 一手讨论（关键负面）**：[HN Weekly 中文整理](http://hnweekly.cn/issues/816/46-freehire-open-source-search-3m) 汇总四条实测问题——①去重可靠性被追问，作者承认系统仍会出错；②登录/上传简历的首次体验令人困惑，移动端需改善；③用户 ctrix 发现已关闭岗位仍显示开放，**搜索结果应回招聘方页面确认**；④driftnet 质疑抓取企业页面是否获得许可，帖子未给出充分核实答案。这是 README 完全不提、但决定生产可用性的核心风险。
- **一手 Issue 主题**（GitHub API 实读，按评论数）：[#4998](https://github.com/strelov1/freehire/issues/4998) 一批 10 个 source adapter（wave 2）、[#5004](https://github.com/strelov1/freehire/issues/5004) 支持韩语/越南语职位标题、[#5597](https://github.com/strelov1/freehire/issues/5597) 邮件一次性验证码登录、[#5048](https://github.com/strelov1/freehire/issues/5048) 公开职位搜索工具、[#5501](https://github.com/strelov1/freehire/issues/5501) 外部申请纳入追踪看板——反映「扩来源 + 降登录摩擦 + 扩追踪闭环」是当前主线。

## 七、竞品对比 + 核心研判

| 项目 | 类型 | 差异 |
|---|---|---|
| **freehire** | 开源 + 自托管 | 源头直采 + 去重 + 确定性评分 + MCP/CLI/Agent 入口 |
| LinkedIn / Indeed | 商业 job board | 闭源、含 repost/死链、屏蔽 agent |
| Huntr | 商业求职追踪 | 侧重追踪看板，无开源数据底座 |
| ai-job-search / career-ops | agent 工作流 | 偏申请自动化，非数据底座 |

**研判**：freehire 的硬优势是 MIT + 自托管 + agent-first，Liu 已把它做成「招聘数据底座」而非又一个求职 App。但两个风险必须正视：①数据新鲜度与去重可靠性（HN 实测有 closed job 仍显示 open），且抓取授权问题未充分回应——这是自托管采集类项目的共性合规灰区；②产品仍早期（Product Hunt 4 条评论、5k issue 中大量功能请求），接口与 schema 稳定性有限。对「要看可控数据/接自有 agent」的用户价值最大；对「纯看职位」的用户，免费托管站已是够用入口。

## 八、关键文件路径速查

- `internal/api/handler/cv_job_match.go` —— CV↔职位确定性评分（所有权隔离、双 409、分析缺失降级）
- `internal/api/handler/feed_rank.go` —— 可关闭的 Jev 重排器、version 缓存、回退策略
- `internal/api/handler/match_analysis*.go` —— 可选 LLM 拟合分析端点族
- `internal/candidate/cvmatch/` / `matchanalysis/` / `jevrank/` —— 评分、分析、重排核心包
- `internal/ingest/sources/` / `aggregators/` —— ATS adapter + 聚合器（每 adapter 带测试与 testdata）
- `internal/search/` / `internal/dict/` —— Meilisearch 检索、技能字典
- `cmd/` / `harvest/` —— 独立 worker 入口与抓取逻辑
- `AGENTS.md` / `AGENT-REFERENCE.md` / `.out-of-scope/` —— 治理约束、模块索引、明确不做的方向
- `web/` / `extension/` / `design-system/` —— SvelteKit 前端、Chrome 侧栏、设计系统
