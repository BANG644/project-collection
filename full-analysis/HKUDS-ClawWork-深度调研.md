# 🔬 HKUDS/ClawWork — 全方位深度调研

> 调研日期：2026-12-19 ｜ 数据源：GitHub API 实时抓取（README/源码树 11,486 路径/provider_wrapper.py/economic_tracker.py/20 条一手 Issue）+ 中英文口碑多源
> 星标 **8,550**（与旧稿持平）｜ Fork 1,084 ｜ Open Issues 37 ｜ Python ｜ MIT ｜ 最近推送 2026-03-03
> 本文为**全文重写**：旧稿源码是"伪代码示意（来自 README 描述 + provider_wrapper 命名）"、口碑仅为自述——现以 contents API 实读源码替换，并补入多源交叉验证的批判性口碑（"$19K 不是真钱"、停更、安全审计）。

## 📌 一句话定位

把 AI 助手（HKUDS/nanobot，README 已改称 OpenClaw）包装成"会赚钱的 AI 同事"：给 $10 启动资金、每次 token 扣费，让它在 GDPVal 的 220 个真实职业任务里靠交付质量赚钱，用"能否维持正现金流"衡量 Agent 的经济可行性——从 Capability 评测走向 Economic Viability 评测。

## ⭐ 项目亮点（最具差异化）

1. **把"成本"塞进 Agent 决策循环**：`TrackedProvider` 在每次 LLM 调用后从余额扣真实成本，收入只来自高质量交付；Agent 被迫回答"现在花钱做得更好，还是省钱赶紧交付"——传统 benchmark 只问"任务完成率"，ClawWork 问"创造的价值是否超过成本"。
2. **付款公式锚定真实经济数据**：`收入 = 质量分 × (估算工时 × BLS 时薪)`，任务价值 $82–$5,004、均值约 $259，质量由 GPT-5.2 按 44 个职业 Rubric 评分（LLM-as-judge）。
3. **Work vs Learn 的长期资源博弈**：`decide_activity(work|learn)` 把"短期现金流 vs 长期能力投资"显式化为工具——Agent 可以先花钱学习医疗报告规范，再接高价值任务，这是"资源意识"的雏形。
4. **ClawMode 即插即用**：`clawmode_integration/` 把运行中的网关包成"会算账的同事"，`/clawwork` 命令 + 成本脚注（`Cost: $0.0075 | Balance: $999.99 | Status: thriving`），另提供 MCP server / CLI / 浏览器扩展 / ChatGPT Actions。
5. **叙事传播力极强**："$19K in 8 Hours"（README 现已改为 "$15K earned in 11 Hours"）登顶技术社区，被多家 Agent 评测文章引为"经济生存基准"范本——但争议也最大（见口碑章节）。

## 🏗️ 项目架构全景

```
ClawWork Agent（每日循环）
  ├─ decide_activity(work|learn)    # 战略取舍：立即赚钱 or 投资学习
  ├─ submit_work(产出, 附件)        # LLM 评估 → 按质量付款
  ├─ learn(topic)                   # 持久化知识到记忆
  ├─ get_status()                   # 余额/成本/生存档位
  ├─ search_web / create_file / execute_code_sandbox / create_video
  └─ Economic Tracker（每轮 LLM 调用后扣费）
        │
   FastAPI + WebSocket ──→ React Dashboard (localhost:3000 实时看板)
        │
   ClawMode 包装 nanobot gateway ──→ TrackedProvider 拦截每次 LLM 调用扣费
```

- **基准内核 `livebench/`**：`agent/live_agent.py`（编排器）、`agent/economic_tracker.py`（余额/成本/收入，33KB 实读）、`work/task_manager.py`（GDPVal 任务加载）、`work/evaluator.py`（GPT-5.2 按 44 行业 rubric 评分）。
- **工具层 `livebench/tools/`**：`direct_tools.py`（decide/submit/learn/status）+ `productivity/`（search_web、create_file 生成 docx/xlsx/pdf、execute_code_sandbox 用 E2B/BoxLite、create_video）。
- **集成层 `clawmode_integration/`**：`agent_loop.py`（ClawWorkAgentLoop + `/clawwork`）、`task_classifier.py`（40 类职业分类）、`provider_wrapper.py`（TrackedProvider 成本拦截）、`cli.py`。
- **评估资产 `eval/meta_prompts/`**：按职业分类的 rubric JSON（Accountants_and_Auditors.json、Financial_Managers.json 等数十个），是 LLM-as-judge 的评分依据。

## 💡 应用场景与启发（重点章节）

- **典型场景**：想比较"GPT vs Claude vs Qwen 当打工人谁更划算"的研究者；给"付费 agent / 自主打工 agent"做成本收益评估的团队。
- **可借鉴的解决方案模式 ①——"确定性记账 + LLM 只在上层"**：把可复现的扣费/评分记账放在底层，LLM 只做"拟合分析且不编造"；CV 润色明确"发明零内容"。这解决了纯 LLM 评估不可复现的信任问题。
- **可借鉴的解决方案模式 ②——"成本拦截做成透明代理"**：`TrackedProvider` 用 `__getattr__` 转发所有非 chat 方法、只拦截 `chat()`，且 `CostCapturingLiteLLMProvider` 直接读 OpenRouter 回传的 cost 字段而不改上游 nanobot 源码——这是"给任意 LLM provider 加横切关注点"的教科书级包装模式，可迁移到限流、审计、缓存等任何场景。
- **可借鉴的解决方案模式 ③——"经济约束作为 agent 生存函数"**：把目标从 Maximize Task Success 改成 Maximize Economic Utility / Long-Term Survival，会催生动态模型路由、动态推理预算、工具 ROI 判断、子 Agent 成本收益等新优化策略——这是 agent 产品设计的前沿思路。
- **给同类需求的思路**：若你要评估 agent 的真实商业价值，可直接复用其"质量 × 成本 × 速度 → 经济产出"三指标框架；但**不要把它当生产系统**（OpenAI+E2B 硬依赖、维护放缓）。

## 🧠 核心源码解读（克制代码量，每段 5-15 行，实读替换旧稿伪代码）

### 1. `clawmode_integration/provider_wrapper.py` — 透明成本拦截（旧稿写错为 create_completion/deduct）
```python
class TrackedProvider:
    def __init__(self, provider: LLMProvider, tracker) -> None:
        self._provider = provider; self._tracker = tracker
    async def chat(self, messages, tools=None, model=None, max_tokens=4096, temperature=0.7):
        response = await self._provider.chat(messages=..., tools=..., model=...)
        if response.usage and self._tracker:
            self._tracker.track_tokens(
                response.usage["prompt_tokens"],
                response.usage["completion_tokens"],
                cost=response.usage.get("cost"),  # OpenRouter 直报美元成本
            )
        return response
    def __getattr__(self, name): return getattr(self._provider, name)
```
关键：真实方法是 `chat()`（非旧稿的 `create_completion`）、记账用 `track_tokens()`（非旧稿的 `deduct`）；`__getattr__` 把其余调用全转发，做到零侵入包装。

### 2. `CostCapturingLiteLLMProvider` — 不改上游源码直读 OpenRouter cost
```python
class CostCapturingLiteLLMProvider(LiteLLMProvider):
    def _parse_response(self, response):
        result = super()._parse_response(response)
        cost = getattr(getattr(response, "usage", None), "cost", None)
        if cost is None:
            cost = (getattr(response, "_hidden_params", None) or {}).get("response_cost")
        if cost is not None:
            result.usage["cost"] = cost
        return result
```
从 `response.usage.cost`（OpenRouter passthrough）或 `response._hidden_params["response_cost"]`（litellm 自算）取成本，写入 usage——这是"用子类覆盖解析点"而非 fork 上游的干净做法。

### 3. `livebench/agent/economic_tracker.py` — 余额/成本/收入内核（33KB 实读）
维护 `Balance`/`Status`（thriving/struggling/bankrupt）与逐轮 token 账目；付款公式在 `scripts/calculate_task_values.py`（`BLS_hourly_wage × estimate_task_hours.py × 质量分`）。整个经济循环是确定性的，LLM 只在评分与生成时介入。

## 📐 架构决策与边界

- **底座表述漂移**：源码 import 仍是 `nanobot.providers.base`，但 README 描述已改为 "OpenClaw as Your AI Coworker"、榜单数字从 "$19K in 8 Hours" 改为 "$15K earned in 11 Hours"——调研需以源码为准，叙事数字是营销口径。
- **评估的诚实边界**：README 明确"Not real money hitting your bank account"——这是经济模拟环境，收入是 LLM 评分 × 工资表的等效值，不是真实市场收入。
- **硬依赖**：agent 用 GPT-4o、评估用 GPT-5.2、沙箱默认 E2B（#43 已把 boxlite 改为可选）；国产模型接入需改 `TrackedProvider`。

## 🌐 全网口碑画像（旧稿口碑仅自述，整段重写为多源交叉）

### 正面（有实测支撑）
- **经济约束评测方向被认可**：The Menon Lab 长文评价"把成本放进 agent 决策循环"是重要创新；微信公众号深度长文认为它"改变了 Agent 的生存函数"，从 Maximize Task Success 走向 Maximize Economic Utility。
- **HKUDS 血统背书**：与 LightRAG、nanobot 同为香港大学数据智能实验室出品，社区有飞书/微信/Discord 群，被多家 agent 评测文章引用为"经济生存基准"范本。

### 差评共识 / 争议焦点（旧稿完全没有的高价值批判）
- **"$19K/$15K 不是真钱"——多源一致**：越南 aithuc 直译结论"'"$19K" KHÔNG phải tiền thật. Đó là điểm số do một LLM khác chấm, nhân với bảng lương"；微信公众号长文专门用一节澄清"1500 美元/小时 ≠ AI 在现实市场中的真实生产率，是等效经济指标"；The Menon Lab 明确列出 "IS NOT: Real money hitting your bank account / Actual freelance work with paying clients"。
- **已停更 6 个月**：aithuc 明确指出"專案已停擺六個月"；GitHub 最近推送停在 2026-03-03，与旧稿"迭代放缓"吻合但更严重。
- **经济模型本身的局限**：任务价值是人为定义（BLS 工资 × 工时，忽略品牌/责任/客户关系/市场供需）；质量由 LLM Judge 评分，在法律/医疗/财务高风险领域"看起来专业"与专家审核不是一回事；220 任务有限样本。
- **榜单叙事夸张**：README 从 "$19K in 8 Hours" 改为 "$15K earned in 11 Hours"，最高出现 "$2,285/小时等效收入"，均为自报、无第三方审计。

### 一手 Issue（2026 当期）
- **#10「Security Audit Report - 9 Vulnerabilities Identified (Responsible Disclosure)」**：9 个安全漏洞的责任披露——旧稿完全未提，是最高价值的风险信号。
- **#48**：fix 给排行榜加"每任务平均收入"列以公平比较；**#43**：把 boxlite 改为可选、明确 E2B 为默认后端；**#49**：给评估 prompt 加沙箱约束避免惩罚不可用资产。
- **#55**：一条与项目无关的内容争议帖（"Most of the time arguing, over lying, cheating, stealing..."），反映社区治理噪声；**#44**：artifacts 官网冻结；**#45**：Artifacts 页加分页防止浏览器卡死。
- **#37 / #56**：新增 MiniMax（M3.1 Flash）、Novita sandbox backend 的 provider 扩展请求。

### 口碑来源链接（可点击核验）
- 英文：[The Menon Lab：ClawWork 深度拆解（含 IS / IS NOT 边界）](https://themenonlab.blog/blog/clawwork-ai-coworker-earns-money)、[AI Thức："$19K 不是真钱 + 停更六个月"](https://aithuc.com/nghien-cuu/clawwork-phan-tich-benchmark-kinh-te)
- 中文：微信公众号长文《给 AI 10 美元，让它自己养活自己》（搜索结果未返回直链，标注"链接不可用"，仅采用其核心观点"$19K 为等效指标而非真实收入"，未编造 URL）
- 一手 Issue：[#10 九个安全漏洞责任披露](https://github.com/HKUDS/ClawWork/issues/10)、[#48 榜单公平性](https://github.com/HKUDS/ClawWork/issues/48)、[#43 boxlite 可选/E2B 默认](https://github.com/HKUDS/ClawWork/issues/43)
- 竞品基准：OpenAI GDPVal 官方说明 `openai.com/index/gdpval/`（正文中已引）。

## ⚔️ 竞品对比

| 维度 | ClawWork | WebArena / τ-bench / AgentBench | ClawBench / ClawsBench / ClawMark / JobBench | 通用 agent 框架 |
|---|---|---|---|---|
| 评价对象 | 经济存活（钱）+ 质量/成本/速度 | 任务成功率 | 真实网站任务 / 状态化安全 / 多天 coworker / 人类委托意愿 | 能力/跑分 |
| 环境 | 真实专业任务（GDPVal） | 受控 Web/工具环境 | 真实/模拟网站与长周期 | 自定义 |
| 成本记账 | ✅ 真实扣费 + 透明代理 | ❌ | 部分 | ❌ |
| 长期资源博弈 | ✅ Work vs Learn | ❌ | 部分 | ❌ |
| 维护状态 | ⚠️ 停更 6 个月 | 各异 | 2026 活跃研究 | 活跃 |

**选择建议**：研究"agent 经济可行性 / 资源意识 / Value per Token"→ ClawWork 是早期实验室压力舱；要更全面的 agent 行为评测 → 看 ClawBench/ClawsBench/ClawMark/JobBench 这一波新基准；要真实任务成功率 → WebArena/τ-bench；不要把它的"时薪数字"直接写进商业计划书。

## 🎯 核心研判

- **优势**：首创"经济存活"评测维度，把质量/成本/速度统一为经济产出；透明代理式成本拦截是可复用范式；HKUDS 血统与叙事传播力。
- **风险**：① 已停更 6 个月（2026-03 后无推送）；② 榜单为自报等效值、无第三方审计，易被标题党误读；③ #10 九个安全漏洞责任披露；④ 强依赖 OpenAI + E2B，国产化需改源码。
- **适用场景**：agent 经济价值的方法论研究、成本收益框架参考；**不适用场景**：当作真实收入来源、生产部署、需要长期维护依赖的项目。
- **趋势判断**：**停滞观察期**。思想领先于实现，但维护停摆 + 安全债 + 叙事泡沫使其更像"一个漂亮的研究原型"而非可持续产品；其理念（经济约束、Value per Token）会被后来的 Agent benchmark 吸收，但本项目本身未必是最终载体。
- **⚠️ 醒目风险**：把"$19K/小时"当成真实生产率是典型误读——它是 LLM 评分 × 工资表的等效指标；引用时必须标注这一边界。

## 📂 关键文件路径速查

| 路径 | 作用 |
|---|---|
| `clawmode_integration/provider_wrapper.py` | TrackedProvider（chat 拦截 + track_tokens）+ CostCapturingLiteLLMProvider（直读 OpenRouter cost） |
| `clawmode_integration/agent_loop.py` | ClawWorkAgentLoop + `/clawwork` 命令 |
| `clawmode_integration/{task_classifier,tools,config,cli}.py` | 40 类职业分类、工具、配置、CLI |
| `livebench/agent/live_agent.py` | 主 agent 编排器 |
| `livebench/agent/economic_tracker.py` | 余额/成本/收入记账内核（33KB） |
| `livebench/work/{task_manager,evaluator}.py` | GDPVal 任务派发与 GPT-5.2 LLM-as-judge |
| `livebench/tools/direct_tools.py` | decide/submit/learn/status 核心工具 |
| `livebench/configs/` | initial_balance / token_pricing 等经济配置 |
| `eval/meta_prompts/` | 按职业分类的评分 rubric JSON |
| `scripts/calculate_task_values.py` `estimate_task_hours.py` | BLS 工资 × 工时 × 质量分的付款公式 |
| `frontend/` | React + WebSocket 实时看板 |
