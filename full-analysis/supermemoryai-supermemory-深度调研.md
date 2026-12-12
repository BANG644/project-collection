# 🔬 supermemoryai/supermemory — 全方位深度调研

> 调研日期：2026-12-13 ｜ 星标：32,180 ⭐ ｜ Fork：2,823 ｜ 开放 Issue：82 ｜ 语言：TypeScript ｜ 协议：MIT ｜ 默认分支：`main` ｜ 创建：2024-02-27 ｜ 最近推送：2026-12-12 ｜ 最新 Release：server-v0.0.9（2026-10-12）
>
> **本次为全文重写**（旧稿 2026-09-01，源码全"概念"伪代码、口碑三段空话零外链）。本版实读 `main` 分支真实源码（MCP server / RBAC / Durable Object / MCP tools）+ 2026-11~12 一手 Issue + 多家 memory 层横评。

## 📌 一句话定位

面向 AI Agent 的"记忆 / 上下文引擎 + Memory API"——把长期记忆、文档检索（RAG）、用户 profile、connector 收进一套 API，可托管调用，也可用单二进制自托管；定位是"上下文基础设施"，而非又一个向量库。

> **核心判断**：旧稿"Cloudflare Workers + Drizzle/Postgres + 多 SDK"的描述只说对了底座的一角。2026 年主线已扩张为**一个完整的 MCP server（`apps/mcp/`）+ memory-graph canvas 引擎 + 本地 server（0.0.9）+ 多租户 RBAC/space 作用域**，仓库 990 文件、215MB。真正值得学的不是"向量检索"，而是它**如何把"记忆"产品化成一套带权限边界、带写入引导、带一次性上传会话的开发者接口**——以及本地版暴露出的严重可靠性债。

## ⭐ 项目亮点（差异化）

1. **memory + RAG + profile + connector 一 API 打通**：Memro 横评指出，supermemory 的差异化是"one API that bundles memory, document search (RAG), user profiles and connectors"；相比之下 Mem0 主打纯记忆 SDK、Zep 主打时序知识图谱（https://memro.co/blog/mem0-vs-supermemory.html）。
2. **完整的 MCP server + 20+ 工具**：`apps/mcp/src/server/tools/` 下有 add-memory / search-memory / get-profile / memory-graph / guided-save / upload-file / select-space 等一整套 tool，还有 `skills/supermemory/SKILL.md`——把记忆能力直接接进 Claude Code 等编码 Agent。这是旧稿完全没写到的 2026 主线。
3. **真实的多租户权限收敛**：`auth/rbac.ts` 的 `effectiveNamespaceAccess` 实现三级权限降级（restricted 会话默认 read / scope.permission=read 全局压制 / scoped token 不在白名单 namespace 降级 read）——不是"有 RBAC"一句空话（见源码解读）。
4. **Durable Object 管理一次性上传会话**：`space-state.ts` 用 SHA-256 hash token 存储、alarm 做 TTL 自动清理、transaction 内 consume 后即删——把"上传凭证"做成安全的一次性对象（见源码解读）。
5. **本地可运行 + 离线可用**：`npx supermemory local` 或 Docker Compose 起单二进制本地 server，配 Ollama 可离线——IT 之家式"代码不出内网"的场景可用（本地版细节见 Issue 与口碑）。

## 🏗️ 核心架构全景

### 目录结构 + 设计哲学

```
apps/
  mcp/        # MCP server（/src/server）：auth/rbac、tools/*、resources/*、space 作用域、widgets
  web / docs / browser-extension ...
packages/
  memory-graph/  # 记忆图 canvas 引擎：simulation / spatial-index / version-chain / renderer
  SDKs: openai-sdk / ai-sdk / python / pipecat-sdk / cartesia-sdk / tools ...
skills/supermemory/  # SKILL.md + references（api/architecture/sdk/use-cases）
server-v0.0.9 本地版：embedded Bun + ingest 队列 + workflow runtime（rivet）
```
设计哲学：**记忆即服务**（开发者不自己拼 embedding+向量库+检索）+ **作用域隔离**（namespace/space/scope token 决定谁能读写哪份记忆）+ **本地优先可自托管**（MIT + 单二进制）。

### 技术栈 & 依赖图谱

| 层 | 关键实现 | 职责 |
|---|---|---|
| 托管后端 | Cloudflare Workers + KV + Durable Objects | 边缘运行 / 缓存 / 会话状态 |
| 存储 | Drizzle ORM + Postgres + 向量 | 记忆 / 文档 / embedding 持久化 |
| MCP | `apps/mcp` + zod schema | Agent 工具接口（20+ tools） |
| 记忆图 | `packages/memory-graph` canvas | 记忆关系可视化 / 版本链 |
| 本地版 | embedded Bun + ingest queue + workflow runtime | 单机部署 / 离线（配 Ollama） |
| SDK | TS / Python / OpenAI / Vercel AI / pipecat | 多框架接入 |

## 💡 应用场景与启发（重点章节）

### 典型使用场景
- **给编码 Agent 接长期记忆**：Claude Code / Cursor 通过 MCP server 记住用户偏好、项目上下文；`skills/supermemory/SKILL.md` 直接可用。
- **聊天伴侣 / 个人知识库**：用 profile endpoint 维护用户画像，用 memory search 做语义召回——比自建向量库省事。
- **文档 RAG + 记忆共用一套索引**：supermemory 把 document ingestion 与 memory 放一个索引（memro 指出这是其"one API"的核心）。
- **本地 / air-gapped 场景**：单二进制 + Ollama 离线运行，代码与数据不出内网。

### 可借鉴的解决方案模式
- **分级权限的默认收敛**：`effectiveNamespaceAccess` 展示如何把"会话类型 × scope 权限 × 命名空间白名单"组合成一个读/写决策——默认最小权限（restricted→read、越界→read），任何"AI 写记忆"系统都该有这层。
- **一次性上传会话**：SHA-256 hash token + TTL + 事务消费 + 用完即删——可迁移到任何"免登录上传/临时授权链接"场景。
- **写入引导 tool（guided-save）**：当用户没给最终内容时，不直接存，而是打开一个交互表单让用户 review/选目标 space——"AI 不擅自落库"的产品化做法。
- **软删除 + 显式遗忘**：supermemory 的 forget 是 soft-delete；横评提醒"soft-delete ≠ 从所有存储层永久擦除"——这是做记忆产品必须向用户讲清的边界。

### 同类需求的可参考思路
如果你要做"给 AI 应用接记忆"，supermemory 的答案是：优先选**托管 API + 多 SDK**快速上线；要数据主权就用**单二进制本地版**；务必自己实现"谁能读写哪份记忆"的授权（scoped key / 服务端 authz），因为"profile 被检索出来"和"profile  accompany 每次搜索"是两回事（supermemory 官方对比博客自己承认这一点）。

### 可复用片段
- `effectiveNamespaceAccess` 的三级降级逻辑：一个纯函数把复杂权限规则收敛成决策，易测易审。
- `SpaceState.consumeUploadSession`：Durable Object transaction + hash 比对 + 过期清理 + 一次性消费，是"安全临时凭证"的教科书片段。

## 🧠 核心源码解读（克制代码量，实读 main 分支）

### 1) 多租户权限收敛 — `apps/mcp/src/server/auth/rbac.ts`（36 行，实读）
```ts
export function effectiveNamespaceAccess(namespaces: string[], session: SessionInfo) {
  const memberAccess = new Map((session.namespaces ?? [])
    .map(a => [a.namespace, a.permission]));
  const scoped = new Set(session.scope?.tags ?? (session.scope?.tag ? [session.scope.tag] : []));
  return namespaces.map(namespace => {
    let permission: "read"|"write" = "write";
    if (session.accessType === "restricted") permission = memberAccess.get(namespace) ?? "read";
    if (session.scope?.permission === "read") permission = "read";           // 全局压制
    else if (session.scope?.type === "scoped" && scoped.size > 0 && !scoped.has(namespace))
      permission = "read";                                                    // 越界降级
    return { namespace, permission };
  });
}
```
三级收敛：默认 write → restricted 会话按成员表查（查不到=read）→ scope 级 read 或越界=read。**任何降级都朝 read**，没有反向提权路径——这是良好权限设计的标志。

### 2) 一次性上传会话 — `apps/mcp/src/server/space-state.ts`（78 行，实读）
```ts
export class SpaceState extends DurableObject {
  async createUploadSession(token, session) {
    await this.ctx.storage.put(UPLOAD_SESSION_KEY,
      { ...session, tokenHash: await hashUploadToken(token) });  // token 只存 SHA-256
    await this.ctx.storage.setAlarm(session.expiresAt);           // TTL 自动清理
  }
  async consumeUploadSession(token) {
    const h = await hashUploadToken(token);
    return this.ctx.storage.transaction(async tx => {
      const s = await tx.get(UPLOAD_SESSION_KEY);
      if (!s || s.expiresAt <= Date.now()) { await tx.delete(...); return undefined; }
      if (s.tokenHash !== h) return undefined;
      await tx.delete(UPLOAD_SESSION_KEY);                        // 用后即删，一次性
      return { bearerToken: s.bearerToken, namespace: s.namespace, expiresAt: s.expiresAt };
    });
  }
}
```
三个安全决策：token 不明文落盘、Durable Object `setAlarm` 做 TTL、transaction 内 hash 比对后删除——并发下也只能消费一次。存储 key 保留旧名 `activeContainerTag` 以兼容老用户（迁移友好）。

### 3) 写入引导 tool — `apps/mcp/src/server/tools/guided-save.ts`（64 行，实读）
`register()` 注册的 `guided-save` tool：当用户"想存但没给最终内容"或"要 review 后再存"时，并行拉取 activeNamespace / namespaces / session，经 `spaceWriteTargets` 算出可写目标（含 `writeBlockedReason`），返回一个 `view:"save"` 的表单（`ViewMessage` + `withLegacyView` 兼容旧视图）。关键设计：**AI 不擅自把模糊内容落库**，而是把"存哪里、存什么"的决定权交回用户——这是记忆类产品避免"存错/存脏"的产品级护栏。

### 4) memory-graph canvas 引擎（新主线）
`packages/memory-graph/src/canvas/` 下有 `simulation.ts / spatial-index.ts / version-chain.ts / hit-test.ts / viewport.ts`，还有 `graph-data-utils`、`version-chain` 的专门测试——说明它把"记忆关系图"做成了一个带物理仿真、空间索引、版本链可视化的前端引擎。旧稿"记忆图=publish-memory-graph"的一句话严重低估了这条主线。

## 📐 架构决策与设计哲学

- **作用域是一等公民**：namespace / space / scope token / container tag 反复出现在代码与 tool 名里——多租户隔离是架构核心，不是附加功能。
- **托管与本地双轨**：托管版用 Cloudflare 边缘 + Durable Objects；本地版（0.0.9）用 embedded Bun + 进程内 ingest 队列——**两套运行时能力不对等**（见口碑/风险），选型时要分清。
- **事实可变的处理**：官方横评自称"新事实自动 supersede 旧事实 + 显式遗忘"；第三方横评指出 Mem0 2026-04 起改 ADD-only、Zep/Graphiti 用双时间轴记录事实有效期——supermemory 走的是"自动消解矛盾"的中间路线（厂商自述，需实测验证）。

## 🌐 全网口碑画像

**正面 / 能力共识**
- **LongMemEval 成绩亮眼（厂商自报，需谨慎）**：官方博客称 GPT-4o 配置 + k=15 达 95%，另列 GPT-5 84.6%、Gemini 3 Pro 85.2%——**不同配置不可互换比较**；第三方 weavai 评测引 85.4%。多家横评一致提醒"vendor-reported until reproduced"（https://supermemory.ai/blog/supermemory-vs-mem0/、https://www.getlockstep.dev/blog/mem0-vs-zep-vs-letta-vs-supermemory）。
- **定位差异化获认可**：memro 与 Lockstep 都把它概括为"memory + document search + profiles in one MIT API，本地一条命令起"，与 Mem0（Apache-2.0，最大生态）、Zep（时序图谱）、Letta（stateful agent 平台）形成清晰四分（https://memro.co/blog/mem0-vs-supermemory.html）。
- **编码 Agent 场景卡位**：多家提到其 MCP + Claude Code / OpenCode 双 plugin，主打编码代理记忆层（weavai 评测，注意为 SEO 评测站，数字需交叉核对）。

**差评 / 踩坑高发区（一手 Issue，2026-11~12，价值最高）**
本地 server-v0.0.9 存在一整套可靠性问题，Issue #1885~#1994 密集爆发：
- **#1887 ingest 队列进程内存，重启即永久丢失**：文档状态 `queued` 存在 store 里，但准入队列是内存数组（`[ingest] N running · M queued` 就是 `RX.length`）；进程重启后无代码重读 `queued` 文档，`runtime_id` 只写不清，导致 doc 永远卡在 queued。作者实测重启前 91 queued，重启后 91 个再没恢复，六天后仍 `content:null`；且删除被拒（"Document is still processing"），只能删整个 namespace（https://github.com/supermemoryai/supermemory/issues/1887）。
- **#1985 workflow 引擎启动失败但 API 假装健康**：约五次启动有一次，服务绑定端口、`GET /namespaces` 返回 200、打印含 `workflow rivet` 的 ready banner，但**从不跑任何 workflow**；`Restart=on-failure` 永不触发（主进程是健康的），从外部看与卡队列无法区分（https://github.com/supermemoryai/supermemory/issues/1985）。
- **#1988 memory agent 每文档 30-85 分钟**、无 batch/并发控制、完成文档不再挖掘；**#1984 embedding worker pool>1 时预热失败后管线静默停止**；**#1986 ingest 管线死锁直到删 `~/.supermemory/runtime/rivet`**；**#1983 SIGILL = ud2 崩溃陷阱 + AVX2 主机 bmalloc double free**。这一组指向本地版 workflow runtime 的成熟度问题。
- **#1994 集成命名空间污染**：Mastra/VoltAgent 集成中 namespace 按 agent 实例固定，共享 agent 会把所有用户的记忆读写到同一 namespace——这正是本报告 RBAC 章节强调"作用域隔离"的反面案例。
- **#1991 / #1851 / #1990**：Agent Framework middleware 存对话丢 assistant 回复、`$fetch` 静默丢弃 dreaming、batch 端点对嵌套 metadata 返回 400 空 body。
- **第三方评测的缺点清单**（weavai）：Pro 3M tokens 对中型 SaaS 偏少、时序推理不如 Zep Graphiti 双时间轴、主要锁定编码代理场景、Scale $399 偏贵、超用 $0.01/1K tokens 高频写入成本、SDK 偏重 TS/Node、EU AI Act 合规需 DPIA。

**维护者响应**：Issue 区大量 0.0.9 自托管问题被 closed（如 #1887/#1891/#1985 中部分），说明维护者在跟进；但 #1983~#1994 一批仍 open，本地版稳定性是明显短板。

## ⚔️ 竞品对比

| 维度 | supermemory | Mem0 | Zep / Graphiti | Letta (MemGPT) |
|---|---|---|---|---|
| 定位 | 记忆+RAG+profile 一 API | 记忆层 SDK/平台 | 时序知识图谱 | stateful agent 平台 |
| 许可 | MIT | Apache-2.0 | Graphiti Apache-2.0 / Zep 商业 | Apache-2.0 |
| 事实变化 | 自动 supersede + 显式遗忘（自述） | 2026-04 起 ADD-only，靠检索排序 | 双时间轴（能问"当时什么是真的"） | agent 自管记忆 |
| 本地自托管 | 单二进制/Ollama 离线 | docker compose + 20+ 向量库 | Graphiti + Neo4j/FalkorDB | 自托管 |
| MCP | hosted MCP + SKILL.md | hosted MCP + OpenMemory | Graphiti MCP（实验性） | 自有 coding agent |
| 稳定性信号 | 本地版 0.0.9 一堆可靠性 Issue | 社区最大（68k star 级） | 图库运维重 | 平台承诺重 |

**选择建议**：要 MIT + 一 API 打包 + 编码 Agent MCP → supermemory（托管版优先）；要最大社区 + 多向量库选择 → Mem0；要严格时序推理/审计"何时为真" → Zep/Graphiti；要平台托管 agent 状态 → Letta。**若选 supermemory 本地版，务必先压测 ingest 可靠性**（见风险）。

## 🎯 核心研判

- **项目优势**：① memory+RAG+profile+connector 一 API 的产品完整度；② MCP server + 20+ tools + SKILL.md 的编码 Agent 卡位；③ 真实的多租户 RBAC + 一次性上传会话 + 写入引导护栏，工程细节扎实；④ MIT + 单二进制 + 离线可用。
- **项目风险**：① **本地版 0.0.9 可靠性债极重**——ingest 队列进程内存、重启丢文档、workflow 启动失败假装健康、SIGILL/double free、30-85 分钟/文档，这批 Issue 是选择本地部署的最大警示；② 命名空间按 agent 实例固定导致共享 agent 记忆串户（#1994）；③ LongMemEval 数字多为厂商自报、配置不一，不可直接横向比较；④ 软删除≠永久擦除，GDPR/EU AI Act 合规需自行验证；⑤ 主要锁定编码 Agent 场景、SDK 偏 TS/Node。
- **适用场景**：托管 Memory API 快速接入、编码 Agent 长期记忆、需要 MIT 自托管的中小场景；**不适用场景**：对 ingest 可靠性零容忍的生产本地部署（当前 0.0.9 不稳）、需要严格时序审计的场景（选 Zep）、多用户共享单 agent 实例（有串户 bug）。
- **趋势判断**：**产品上升、本地版阵痛期**。32k star、每日推送、MCP 生态扩张，方向正确；但 server 0.0.9 的一批可靠性 Issue 说明"本地自托管"承诺尚未兑现——**托管版成熟度 > 本地版**，这是选型的关键分水岭。
- **一句话**：supermemory 把"AI 记忆"做成了一 API 的上下文基础设施，靠 MCP + SKILL + 多租户护栏抢编码 Agent 场景；它值得学的是权限收敛、一次性上传会话、写入引导这三处工程细节，而本地版 0.0.9 的队列丢失与假健康则是"别急着自托管"的明确信号。

## 📂 关键文件路径速查

| 路径 | 作用 |
|---|---|
| `apps/mcp/src/server/auth/rbac.ts` | 多租户权限三级收敛（36 行，核心） |
| `apps/mcp/src/server/space-state.ts` | Durable Object 一次性上传会话 / TTL（78 行） |
| `apps/mcp/src/server/tools/guided-save.ts` | 写入引导 tool（64 行） |
| `apps/mcp/src/server/tools/{add,search,forget}-memory.ts` 等 20+ tools | MCP 工具集 |
| `apps/mcp/src/server/resources/` | namespace / profile / widget 资源 |
| `packages/memory-graph/src/canvas/{simulation,spatial-index,version-chain}.ts` | 记忆图引擎（新主线） |
| `skills/supermemory/SKILL.md` + `references/` | Agent 技能入口与 API/architecture 文档 |
| `AGENTS.md` · `CLAUDE.md` | 项目级约定（必读） |

## 🧪 研究方法与数据来源
- GitHub API 元数据（stars 32,180 / forks 2,823 / open issues 82 / MIT / main / pushed 2026-12-12）；Releases API（server-v0.0.9 2026-10-12）。
- `git/trees` 实抓 990 文件；`contents` 实读 `auth/rbac.ts`（36 行）、`space-state.ts`（78 行）、`tools/guided-save.ts`（64 行）。
- Issues API（25 条）+ Issue #1887/#1985 原文实读，并归纳 #1983~#1994 本地版问题簇。
- 全网口碑：supermemory 官方对比博客（厂商立场已标注）、memro.co、getlockstep.dev、alignify.co（中文）、weavai（SEO 评测站，数字已标注需交叉核对）。
- 全程未执行任何仓库代码。
