# bytebot-ai/bytebot 深度调研报告

> 调研日期：2026-12-22 ｜ Stars：11,092 ｜ Forks：1,517 ｜ Open Issues：73 ｜ 语言：TypeScript ｜ 协议：Apache-2.0
> 状态：**已归档（archived=true，只读）** ｜ 最后代码推送：2025-09-12 ｜ 出品方：Tantl Labs（Y Combinator 背景）

---

## 一、项目全景

Bytebot 是一个**自托管的开源 AI 桌面 Agent**——给 AI 一台"它自己的电脑"：一个容器化的 Ubuntu + XFCE 桌面（预装 Firefox/VS Code/文件管理器/密码管理器），让 Agent 像人一样看屏幕、动鼠标、敲键盘，跨浏览器/邮件/Office/IDE 完成多步任务。定位是"虚拟员工"而非只跑浏览器里的 RPA。

**当前状态（2026-12-22 实测，最重要的选型事实）**：
- GitHub API：`archived=true`（只读归档），最后代码推送 **2025-09-12**，73 个 open issues 永久不会再被官方修复。
- 注意日期口径：多个第三方站点（sandbox0.ai / AI星图）称"2026-03-07 归档"，这是**误传**——GitHub API 的 `archived_at` 字段并不公开返回，可验证的硬事实是"最后 push 2025-09-12 + 当前 archived=true"。旧稿写的 2025-09-12 正确。
- Issue #181（open）："Is this project dead?" 正文："See that it hasn't been maintained in a while and the Discord was just deleted."——**官方 Discord 已删除**，社区入口也没了。

**一句话定位**：一个完成度很高、但已停止维护的"桌面 Computer-Use Agent"开源范本——**它的架构比它的代码更值得学**。

---

## 二、项目亮点（3-5 条差异化）

1. **完整虚拟桌面而非浏览器沙箱**：自带 Ubuntu 桌面 + 持久文件系统，能登录网站（含 2FA，借助密码管理器）、下载整理文件、跨程序协作——这是 browser-use 类工具够不到的场景。
2. **Takeover 接管模式（源码级真实存在）**：人类可随时切入控制桌面，Agent 的中飞操作通过 `AbortController.abort()` 立即中止，人类操作完再 resume 让 Agent 接着跑——解决"Agent 卡住"的关键交互设计（详见第五节）。
3. **四组件一体 + 三端口解耦**：Virtual Desktop + AI Agent（NestJS）+ Task Web UI（Next.js）+ REST API；:9990 桌面控制 / :9991 任务 / :9992 UI 分离，可 Docker 一键起、可 Helm 上 K8s。
4. **多模型 + 密码管理器**：通过 LiteLLM 接 Anthropic/OpenAI/Gemini 及 100+ 提供商（含 Ollama 本地）；支持 1Password/Bitwarden 自动认证。
5. **每步截图可审查**：每个操作附前后截图，便于人工检查 Agent 行为——透明度设计优于纯黑盒 Agent。

---

## 三、核心架构

```
┌─────────── Virtual Desktop (Ubuntu 22.04 + XFCE) ───────────┐
│  Firefox / VS Code / 邮件 / 密码管理器(1Password/Bitwarden)  │
└────────────────────────┬────────────────────────────────────┘
                         │ 屏幕观测 + 键鼠动作 (computer-use)
     :9990 computer-use  :9991 tasks(REST)   :9992 Task Web UI(Next.js)
            │                  │                      │
            └────── NestJS Agent 服务(编排 AI + 桌面动作) ──────┘
                    AgentProcessor ─→ LiteLLM ─→ Anthropic/OpenAI/Google/Proxy
                         │
                    PostgreSQL(任务/消息) + 独立 Desktop 容器
```

**技术栈**：后端 NestJS（TypeScript）+ Prisma ORM + PostgreSQL，前端 Next.js，桌面层 Docker 容器 + VNC/XFCE。`packages/bytebot-agent/` 与 `packages/bytebot-agent-cc/` 双实现（cc 为 Claude Code 适配变体）。

**架构判断**：三端口 + NestJS 微服务拆分是"控制面/任务面/展示面"解耦的标准范式；任务/消息持久化在 PostgreSQL、桌面跑在独立容器——两层的持久化边界清晰（sandbox0.ai 的对比文也确认了这一点）。

---

## 四、应用场景与启发

- **跨应用办公自动化**：批量下载各供应商发票并归类、跨银行导出流水合并、CRM↔ERP 记录同步等"需要真登录+多系统"的流程。
- **可控可复现的 Agent 实验平台**：研究人员想要一个沙箱化、带截图审计的桌面 Agent 实验环境（AIProductHub 评测明确列出这是最适合的人群）。
- **给同类需求的思路**：
  - **"虚拟机 + 接管兜底"比纯 API 集成鲁棒**：遇到非常规 UI 时人类可兜底，这是桌面 Agent 产品化最关键的交互设计——直接可抄。
  - **takeover 用事件驱动 + AbortController**：`task.takeover` 事件中止在飞操作、`task.resume` 事件重建 controller 续跑——比"轮询检查标志位"干净得多，是可复用的 Agent 中断/恢复范式。
  - **长对话用摘要压缩**：processor 在 token 超阈值时调 `SummariesService` 做摘要，避免长任务上下文爆炸。
- **不适合**：想要轻量网页自动化（用 browser-use/Stagehand）、没有 Docker 运维能力、需要 Windows/Mac 专属软件、要求长期官方维护的团队——**归档状态是硬约束**。

---

## 五、源码深度解读（真实源码，非伪代码）

> 来自 contents API 实读 `packages/bytebot-agent/src/agent/agent.processor.ts`。旧稿只列了目录树，无一行真实代码。

### 1）Takeover 接管的事件驱动实现（同文件 handleTaskTakeover）

```typescript
@OnEvent('task.takeover')
handleTaskTakeover({ taskId }: { taskId: string }) {
  if (this.currentTaskId === taskId && this.isProcessing) {
    this.abortController?.abort();          // 立即中止 Agent 在飞操作
  }
  this.inputCaptureService.start(taskId);   // 开始捕获人类输入
}

@OnEvent('task.resume')
handleTaskResume({ taskId }: { taskId: string }) {
  if (this.currentTaskId === taskId && this.isProcessing) {
    this.abortController = new AbortController();  // 重建 controller
    void this.runIteration(taskId);                // 续跑
  }
}
```

**独家点**：接管不是简单地"暂停循环"，而是 abort 掉正在进行的 LLM 流/工具调用（signal 传到 runIteration 的 `this.abortController.signal`），同时启动输入捕获让人操作桌面；resume 时新建 controller 避免"同一 signal 累积 abort 监听器"（源码注释明说）。这是 Agent 人工接管的教科书级实现。

### 2）摘要压缩与消息拆分（processTask / runIteration）

```typescript
const latestSummary = await this.summariesService.findLatest(taskId);
const unsummarizedMessages = await this.messagesService.findUnsummarized(taskId);
// 用最新摘要 + 未摘要消息组装上下文
// 每轮检查 token 用量，超阈值触发 SUMMARIZATION_SYSTEM_PROMPT 摘要
```

长任务靠"摘要 + 未摘要增量"控制上下文，避免把几十步截图/动作全塞进窗口。

### 3）多模型服务注册

```typescript
this.services = {
  anthropic: this.anthropicService,
  openai: this.openaiService,
  google: this.googleService,
  proxy: this.proxyService,     // LiteLLM proxy → 100+ 提供商
};
```

四套服务统一成 `BytebotAgentService` 接口，模型可切换——这是"多模型 + 本地 Ollama"能在 Issue #175 里被用户尝试的基础。

---

## 六、社区口碑（多源 + 一手 Issue）

**第三方评测**（旧稿零外链，全部补入）：
- **AIProductHub 深度文**（aiproducthub.cn）：标题即"11,086 颗星、只读归档、无一个 Release"——把"给 AI 一台电脑做成开源范本，但别指望它替你维护"作为核心结论；列出典型场景（财务批量账单、法务 PDF 条款提取、跨浏览器 UI 回归）和不适合人群。（立场：第三方实测推荐）
- **OpenAlt 评分 67/100**（openalt.pro，2026-07-18）：功能性 53 / 易用性 53 / 性价比 78 / 生态 82 / 隐私 78 / UI 73；优点是自托管数据隐私、自然语言降低门槛；缺点是需 Docker+Linux 知识、无一键安装、仅限容器内 Linux。（立场：第三方自动评分，注意其正文还停留在"11,068 stars、社区活跃开发"的旧叙述，与归档事实矛盾）
- **sandbox0.ai 替代方案对比**：明确"官方仓库已归档只读"，把 Bytebot 定位为"完整桌面 Agent 应用"而非纯执行运行时；对比持久化边界（任务/消息在 PostgreSQL、桌面在独立容器）。（立场：竞品厂商，有导流倾向，但归档事实与 GitHub API 一致）
- **AI星图 / ifai.io**：确认归档状态、Apache-2.0 免费、替代品清单（Cline/Activepieces/browser-use/OpenClaw）。

**一手 Issue（最有价值）**：
- **#181（open）**："Is this project dead?"——"没维护了，Discord 也被删了"。
- **#175（open，3 评论）**：用户 Windows 11 + 64GB + RTX3070ti + Docker，Ollama 本地模型"全部完美工作"，但"Bytebot incapable of doing a single task correctly"——**本地模型能跑通 LLM 但 Agent 任务全失败**，暴露 computer-use 对模型能力的强依赖。
- **#192（open）**：查看任务时客户端崩溃 `TypeError: t.input.keys.join is not a function`。
- **#172（open）**：docker rebuild failure；**#102（open）**：Linux Docker 容器无法连宿主服务。
- **#174（open）**：LLM 驱动动作的安全与可靠性质疑。
- **#101/#182/#184（open）**：OpenRouter/Perplexity 集成请求——归档后这些永远不会官方实现。

**口碑来源链接**：
- AIProductHub：https://aiproducthub.cn/s/61759.html
- OpenAlt：https://openalt.pro/en/tools/bytebot-d08fe006
- sandbox0 对比：https://sandbox0.ai/alternatives/bytebot
- AI星图：https://www.aistarmap.com/en-US/aitool/bytebot
- Issue #181：https://github.com/bytebot-ai/bytebot/issues/181
- Issue #175：https://github.com/bytebot-ai/bytebot/issues/175
- Issue #192：https://github.com/bytebot-ai/bytebot/issues/192

---

## 七、竞品对比

| 维度 | bytebot（已归档） | trycua/cua | browser-use | UiPath/RPA |
|------|------------------|-----------|-------------|-----------|
| 运行环境 | 完整 Ubuntu 桌面 | 桌面/云 sandbox | 仅浏览器 | 原生/模拟 |
| 跨应用 | 是（任意桌面程序） | 是 | 否 | 视实现 |
| 人工接管 | 是（Takeover，事件驱动） | 部分 | 否 | 是（人写脚本） |
| 维护状态 | ❌ 归档（2025-09 最后 push） | 活跃 | 活跃 | 商业活跃 |
| 自托管 | 是（Docker/K8s） | 是 | 是 | 商业授权 |
| 截图审计 | 每步前后截图 | 视实现 | 部分 | 否 |

数据来源：GitHub 元数据 + 第三方评测 + 一手 Issue。

---

## 八、核心研判

- **评级修正（旧稿缺失的关键判断）**：旧稿已标注"已归档"，但没有 Discrimination——本版明确：**11k⭐ 是"历史遗产"，不是"活跃共识"**。73 个 open issues 永久无人修复、Discord 已删、无 Release——选型时 star 数完全没有参考价值。
- **技术价值仍在**：takeover 的事件驱动 abort/resume、摘要压缩、多模型服务注册，都是当前桌面 Agent 产品可直接抄的工程范式。AIProductHub 的总结很到位——"这个项目的设计本身，比它的代码更值得学"。
- **风险**：①归档=无安全更新/无模型适配/无 bug 修复；②仅支持容器内 Linux（Windows/Mac 专属软件用不了）；③对模型能力依赖极强（#175 证明本地小模型跑通 LLM 也做不好 computer-use）；④部署门槛高（Docker + Linux 知识 + API 密钥）。
- **一句话**：想学桌面 Agent 架构，读它的 `agent.processor.ts`；想真上手用，直接看活跃项目（trycua/cua 等）——**不要因为 11k⭐ 就忽略归档事实**。

---

## 九、关键文件路径速查

| 模块 | 路径 |
|------|------|
| Agent 核心处理器 | `packages/bytebot-agent/src/agent/agent.processor.ts` |
| 桌面控制 | `packages/bytebot-agent/src/agent/agent.computer-use.ts` |
| 输入捕获/接管 | `packages/bytebot-agent/src/agent/input-capture.service.ts` |
| 任务调度 | `packages/bytebot-agent/src/agent/agent.scheduler.ts` |
| 工具集 | `packages/bytebot-agent/src/agent/agent.tools.ts` |
| Claude Code 变体 | `packages/bytebot-agent-cc/src/agent/`（同名同构） |
| 多模型服务 | `src/anthropic/` · `src/openai/` · `src/google/` · `src/proxy/` |
| 数据层 | `src/prisma/`（Prisma + PostgreSQL） |
| 部署 | `docker/docker-compose.yml` · `helm/` |

---

> **重写说明（2026-12-22）**：旧稿（2026-08-01）源码章节只有目录树罗列、无一行真实代码，口碑标注"数据不可用（本轮未逐条抓取）"且零外链。本版实读 `agent.processor.ts` 拿到 takeover 的 `AbortController` 事件驱动实现、摘要压缩、多模型注册三段真实代码，补 7 个可点击口碑链接（AIProductHub/OpenAlt/sandbox0 等）与 8 条一手 Issue（#181 项目已死、#175 本地模型全失败等），并纠正"归档日期"口径争议（第三方称 2026-03-07 系误传，以 GitHub API 最后 push 2025-09-12 + archived=true 为准），强化"11k⭐ 是历史遗产而非活跃共识"的研判。
