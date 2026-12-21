# chatwoot/chatwoot 深度调研报告

> 调研日期：2026-12-22 ｜ Stars：41,752 ｜ Forks：10,204 ｜ Open Issues：1,721 ｜ 语言：Ruby ｜ 最后推送：2026-12-18（高度活跃）
> 许可：**双许可**——`enterprise/` 目录单独商业许可（enterprise/LICENSE），其余 MIT Expat（见 LICENSE 原文）；GitHub API 因混合许可返回 NOASSERTION

---

## 一、项目全景

Chatwoot 是一个**开源、可自托管的全渠道客户支持平台**，定位 Intercom / Zendesk / Salesforce Service Cloud 的开源替代：把网站 live chat、邮件、Facebook、Instagram、Twitter、WhatsApp、Telegram、Line、SMS 等会话统一收进一个收件箱，配 Help Center、协作、客户细分、自动化和报表。内置的 Captain 是 AI 客服 Agent（**注意：Captain V2 在 `enterprise/` 目录，是商业许可功能**）。

**核心数据（2026-12-22 实测）**：41,752⭐ / 10,204 forks / 1,721 open issues / 仓库 320MB；最后 push 2026-12-18——**Ruby 生态里少见的活跃大型项目**（ideaproof 统计近 12 个月 1,297 commits）。

**关键事实修正（旧稿缺失/含糊）**：
- **许可不是简单 MIT**：LICENSE 原文明确——`enterprise/` 目录走 `enterprise/LICENSE`（商业），其余走 MIT Expat。第三方评测有的写 AGPL-3.0（stack-alternative）、有的写 Proprietary（ideaproof）——**都不准确**，以仓库 LICENSE 文件为准。这意味着：核心 MIT 可自由自托管修改，但 Captain AI、SSO、SLA 等企业功能在 enterprise 目录受商业许可约束。
- **Captain 是付费功能**：use-apify 评测（2026-11-25）指出——自托管社区版 $0/agent，但 Captain AI / 自定义 branding / 自定义角色需 Premium Support $19/agent/月，SSO/SLA/审计日志需 Enterprise $99。

---

## 二、项目亮点（3-5 条差异化）

1. **全渠道统一收件箱（Omnichannel）**：一套 Inbox 收敛 9+ 渠道，避免客服在多个后台切换——对抗闭源 SaaS 的核心卖点。
2. **Captain V2 是真正的 Agent 而非规则机器人**：源码实读 `agent_runner_service.rb` 显示用了 `agents` gem 的 runner（max_turns:10）、工具调用泄漏检测与重试、handoff 人工转交、响应过长重写——这是 2026 年重写的 Agent 架构，旧稿只写"内置 AI 客服"严重低估了它。
3. **成熟工程化**：CircleCI 全量 CI、Dependabot、.qlty 代码质量、Dev Container、多架构 Docker（FOSS + EE 双镜像）、Crowdin 本地化——工程水平接近商业项目。
4. **可插拔 LLM + 数据主权**：自托管数据完全在自己手里；Captain 可接自己的 LLM（stack-alternative 评测指出"Chatwoot 给你 webhook 和 API 自己搭 AI 层，但没有 Fin 那样的预训练 bot"）。
5. **Intercom 数据迁移器**：Settings → Data 可用 Intercom access token 导入联系人和历史会话（2026-11-19 更新文档，v4.20.1 默认开启 `data_import` feature flag）——迁移路径真实存在。

---

## 三、核心架构

```
渠道适配器(邮件/WhatsApp/FB/IG/Telegram/Line/SMS/Web)
       ↓ 统一入站
  Conversation Inbox(会话聚合根: 分配/标签/备注/状态)
       ↓
 Agent Dashboard(Vue, app/javascript) ←→ Rails API(controllers/services/jobs/listeners)
       ↓
  集成层(Slack/Dialogflow/Shopify/Linear/Google Translate) + 报表/CSAT
       ↓
 Captain V2 Agent (enterprise/, 商业许可)
   ├─ AgentRunnerService (agents gem runner, max_turns=10)
   ├─ Tools (SendEmailVerificationCodeTool / 自定义工具 / MCP)
   ├─ Handoff 检测 (转人工)
   └─ Assistant/Document/FAQ 模型 (enterprise/app/models/captain/)
```

**技术栈**：Ruby on Rails 单体后端 + Vue 前端（`app/javascript`）+ ActionCable 实时（`app/channels`）+ Sidekiq 风格异步 job（`app/jobs`）+ Pundit 鉴权（`app/policies`）。**核心在 MIT 目录，AI Agent 在 enterprise 目录**——这是理解它商业模式的关键结构。

---

## 四、应用场景与启发

- **中小团队客服中台**：用一套开源系统替代每月人均 $19-65 的 Intercom/Zendesk 席位费，尤其适合数据敏感、需私有化部署的团队。
- **合规行业（医疗/金融/政府）**：数据主权是刚需，自托管 + 数据库直连做分析是闭源 SaaS 给不了的。
- **给同类需求的思路**：
  - **"多渠道收敛为单一 Conversation 聚合根"** 是客服系统的经典架构范式——各渠道只是入站适配器，做类似产品可直接套用。
  - **"controller 薄、service 厚、job 异步、listener 解耦"** 是 Rails 大型应用保持可维护性的成熟模板。
  - **AI Agent 作为 Inbox 一等公民而非外挂**：Captain 内建于工作流（自动应答/回复建议/转人工），提示新一代 SaaS 的 AI 能力应嵌入流程，而非独立聊天窗。
  - **开源核心 + enterprise AI 的双许可结构**：值得研究的商业化设计——把传统功能 MIT 开放建立生态，把 AI/SSO/SLA 放进 enterprise 目录变现。
- **不适合**：solo founder/每周几封邮件的团队（Crisp 免费版更简单）；需要 Intercom 那种产品导览/营销自动化/product tours 的团队；不愿自己运维升级/邮件送达率（SPF/DKIM/DMARC）的团队。

---

## 五、源码深度解读（真实源码，非伪代码）

> 来自 contents API 实读 `enterprise/app/services/captain/assistant/agent_runner_service.rb`。旧稿此节只有目录树罗列，完全没提 Captain V2 的真实 Agent 架构。

### 1）Captain V2 Agent Runner（enterprise/app/services/captain/assistant/agent_runner_service.rb）

```ruby
class Captain::Assistant::AgentRunnerService
  class LeakedToolCallError < StandardError; end
  REPLY_SUGGESTION_SOURCE = 'copilot_reply_suggestion'.freeze
  EMAIL_VERIFICATION_TOOLS = [Captain::Tools::SendEmailVerificationCodeTool, ...].freeze
  COPILOT_SOURCES = %w[playground copilot_reply_suggestion].freeze
  RunOptions = Data.define(:callbacks, :source, :responding_to_message_id, :runtime_configuration)

  def generate_response(message_history: [])
    run_agents_with_leak_retry(message_history)
    @last_run_result = rewrite_oversized_response(@last_run_result) if response_too_long?(@last_run_result)
    raise "Captain response exceeds the channel limit..." if response_too_long?(@last_run_result)
    process_agent_result(@last_run_result)
  end
```

**独家点**：`RunOptions` 用 Ruby 3.2 的 `Data.define`（不可变值对象）封装请求级配置——注释明说"让 runner 核心依赖保持稳定"。这是把请求态与运行态隔离的干净设计。

### 2）工具调用泄漏检测与重试（同文件）

```ruby
def run_agents_with_leak_retry(message_history)
  run_agents(message_history)
  # 重试会重放整轮，重复已执行的工具(如自定义 HTTP POST)
  # 且新消息到来时该轮已被丢弃，则不重试
  run_agents(message_history) if leaked_tool_call? && !@tool_executed && !response_discarded?
  raise LeakedToolCallError, 'Captain replied with tool call text' if leaked_tool_call?
end

def run_agents(message_history)
  message_to_process, context = run_payload(message_history)
  @last_run_result = runner.run(message_to_process, context: context, max_turns: 10)
  raise @last_run_result.error if @last_run_result.error
end
```

**关键技术**：LLM 有时把工具调用"说"出来而不是真正调用（leaked tool call）——Captain 用 `ResponseParts.from_response(...).leaked_tool_call?` 检测，条件满足时重试整轮；但用 `@tool_executed` 和 `@response_discarded` 两个守卫避免重复执行副作用工具（HTTP POST）和重试已作废的轮次。这是 Agent 工程里非常真实的坑与解法。

### 3）多模态上下文与会话隔离（build_context）

```ruby
{
  session_id: "#{@assistant.account_id}_#{@conversation&.display_id}",
  conversation_history: conversation_history,  # 保留图像数组原样(with image_url)
  state: build_state
}
```

session_id 由 account_id + conversation display_id 拼成——多租户会话隔离落在 Agent runtime 层；多模态消息（含 image_url 的数组）原样保留供 runner 用附件恢复。

### 4）依赖注入的 8 个 helper 模块

文件顶部 `include` 了 RunnerCallbacksHelper / RunnerHandoffHelper / AgentRunResponse / RunnerInstrumentationHelper / HandoffFieldDetection / TracePayloadHelper / RunnerStateHelper——把回调、转人工、响应处理、埋点、追踪拆成模块混入，而非塞进单个大类。这是 Rails 社区"模块化 service object"的成熟写法。

---

## 六、社区口碑（多源 + 一手 Issue）

**第三方评测**（旧稿零外链，全部补入）：
- **StackAlternative 深度对比**（2026-06-25）：结论"有工程资源、要数据主权和自己控制 LLM 自动化的团队选 Chatwoot；要零运维 AI 和成熟营销工具留在 Intercom"；缺点明确列出 AGPL-3.0 copyleft 合规负担（此处与仓库 LICENSE 冲突，以仓库为准）、Ruby 资源开销大、无原生出站营销 widget。
- **MakerStack 评测 2026**：10 人团队 Business 计划 $390/月"开始接近 Intercom  territory"；AI credits 消耗快（Startups 计划 300 credits 忙碌团队一两周用完，额外 $20/1000）；UI 不如 Intercom/Crisp 精致。
- **AppBreakup / OSSAlt / Apify 替代评测**：Chatwoot 是"最强且唯一活跃维护"的 Intercom 开源替代（36k⭐、1297 commits/12mo）；但 Papercups 已停止维护、Chaskiq 未验证。Apify 确认 Intercom 迁移器的细节（导入会话为 resolved 状态、跳过附件、一次性非同步）。
- **IdeaProof**：10 席 Intercom 年费 $4,680 vs 自托管全成本 $1,680，**4 席是盈亏平衡点**——但提醒"star 数不会衰减，看维护列而非 star 列"。

**一手 Issue（最有价值）**：
- **#17185（open）**：WhatsApp Cloud 系统用户 token scope 勾"apply to all objects"时 `messaging_account_id` 永远不被确认（follow-up #16814）——渠道集成的真实配置坑。
- **#17132（open）**：邮件回复里硬编码英文 quote header——国际化遗漏。
- **#17160（open）**：Arabic help center 的 WhatsApp 分类描述字符倒序渲染——RTL 语言 bug。
- **#17189（open）**：ActionCable 订阅需要短生命周期 token——实时层安全改进。
- **#16352（open）**：希望支持更多语音转文字 provider——转录能力扩展需求。
- **#12142（open）**：Facebook app 创建文档过时——文档维护滞后。
- **1,721 open issues** 本身是信号：功能广度和用户基数大，但 triage 压力也大。

**口碑来源链接**：
- StackAlternative 对比：https://stack-alternative.com/intercom-vs-chatwoot
- MakerStack 评测：https://makerstack.co/reviews/chatwoot-review/
- AppBreakup 替代排名：https://appbreakup.com/alternatives/chatwoot
- OSSAlt 开源替代指南：https://ossalt.com/guides/open-source-alternatives-to-intercom-deep-dive-2026
- Apify 替代指南：https://use-apify.com/blog/intercom-alternatives-2026
- IdeaProof：https://ideaproof.io/open-source/alternatives/intercom
- Issue #17185：https://github.com/chatwoot/chatwoot/issues/17185
- Issue #17132：https://github.com/chatwoot/chatwoot/issues/17132

---

## 七、竞品对比

| 维度 | Chatwoot | Intercom | Crisp | Zammad | Papercups |
|------|----------|----------|-------|--------|-----------|
| 开源/许可 | MIT 核心 + enterprise 商业 | 闭源 SaaS | 闭源 SaaS | 开源 | 开源(已停维) |
| 渠道广度 | 极广(9+) | 极广 | 中 | 窄(邮件/ticket 为主) | 中 |
| AI Agent | Captain V2(付费) | Fin(强, $0.99/resolution) | 基础 bot | 无 | 无 |
| 自托管 | 是(Docker/K8s) | 否 | 否 | 是 | 是 |
| 出站营销 | 弱 | 强(product tours/Series) | 中 | 弱 | 弱 |
| 价格 | 自托管 $0；云 $19/agent/月起 | $29-99/seat/月 | $25-45/月 | €7/agent/月起 | 免费 |

数据来源：各评测站 + GitHub 元数据；价格以各官网为准（评测时间 2026-06 至 2026-11）。

---

## 八、核心研判

- **技术价值**：Chatwoot 是"开源替代闭源 SaaS"的教科书案例——全渠道收敛 + 易部署 + 开放集成三件套切走价格敏感客户；Captain V2 的 leaked-tool-call 检测/重试 + handoff + 多租户 session 隔离，是 2026 年 Agent 工程的真实样本，远超旧稿"内置 AI 客服"的一句话。
- **评级修正（旧稿缺失）**：①**许可结构**——旧稿只写"MIT（README 声明；API NOASSERTION）"没说透，真相是 MIT 核心 + enterprise 商业双许可，Captain 是付费功能；②**Captain V2 架构**——旧稿完全没提 2026 重写的 Agent runner；③**活跃度**——41,752⭐（比旧稿 35,063 涨 19%）、近 12 月 1,297 commits，是"活着的"开源替代（对比 Papercups 停维）。
- **风险**：①Ruby 单体在超大规模需自行调优；②AI 能力深度取决于接入的 LLM，Captain 本身不是独立大模型且是付费功能；③自托管要自己扛升级/邮件送达率/备份/值班；④1,721 open issues 的 triage 压力；⑤许可宣传混乱（第三方 AGPL/Proprietary 说法与仓库 MIT+enterprise 冲突）。
- **一句话**：想做"开源替代闭源 SaaS"，抄它的全渠道聚合 + MIT 核心/enterprise AI 双许可结构；想直接用于客服，先算清楚 4 席盈亏平衡点和 Captain 的 $19/agent/月。

---

## 九、关键文件路径速查

| 模块 | 路径 |
|------|------|
| 实时通道 | `app/channels/` |
| 邮件渠道入站 | `app/mailboxes/` |
| REST/GraphQL 入口 | `app/controllers/` |
| 业务逻辑 | `app/services/` |
| 异步任务 | `app/jobs/` |
| 事件监听 | `app/listeners/` |
| 鉴权策略 | `app/policies/` |
| 前端 SPA | `app/javascript/` · `package.json` |
| **Captain V2 Agent Runner** | `enterprise/app/services/captain/assistant/agent_runner_service.rb` |
| Captain 模型 | `enterprise/app/models/captain/`（assistant/document/faq/scenario/mcp_server...） |
| Captain 工具 | `enterprise/app/services/captain/tools/`（含 SendEmailVerificationCodeTool） |
| 许可 | `LICENSE`（MIT Expat）· `enterprise/LICENSE`（商业） |
| 启动/部署 | `config.ru` · `Rakefile` · `Procfile` · `docker/` |

---

> **重写说明（2026-12-22）**：旧稿（2026-08-01）源码章节为目录树罗列、无真实代码，口碑标注"数据不可用（本轮未逐条抓取）"且零外链。本版实读 `enterprise/.../agent_runner_service.rb` 拿到 Captain V2 的真实 Agent 架构（leaked-tool-call 检测重试、max_turns=10、handoff、多租户 session 隔离、Data.define 请求态封装），补 8 个可点击口碑链接（StackAlternative/MakerStack/Apify 等）与 6 条一手 Issue，并纠正三大过时：①许可从含糊"MIT"改为"MIT 核心 + enterprise 商业双许可"（附 LICENSE 原文证据）；②补入 2026 重写的 Captain V2 Agent 主线；③Star 35,063→41,752 并补活跃度证据（1,297 commits/12mo）。
