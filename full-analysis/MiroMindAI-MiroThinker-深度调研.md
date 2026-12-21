# MiroMindAI/MiroThinker 深度调研报告

> 调研日期：2026-12-22 ｜ Stars：8,463 ｜ Forks：653 ｜ Open Issues：7 ｜ 语言：Python ｜ 协议：Apache-2.0 ｜ 最后推送：2026-11-30
> 模型系列：MiroThinker-1.7（含 1.7-mini 30B / 1.7 / 私有 H1），基于 Qwen3 系列训练
> 团队：MiroMind（陈天桥——盛大集团创始人、代季峰——前旷视科技首席科学家）

---

## 一、项目全景

MiroThinker 是一个**把"深度研究"做成可复现开源基线的 Agent 框架 + 模型系列**：核心主张是 interactive scaling（交互式扩展）——让 Agent 在难题上自主多搜多想，而不是固定轮数跑完就交卷。它既是能跑的 Agent（`apps/miroflow-agent`），也是造 Deep Research 模型的数据管线（`apps/collect-trace` 从 Claude/Codex/Qwen 收集轨迹做 SFT/DPO）。

**核心数据（2026-12-22 实测）**：8,463⭐ / 653 forks / 仅 7 个 open issues / 仓库 14.6MB；最后代码推送 2026-11-30，但 README 停在 2026-03-23——**代码与文档节奏脱节，这是一个要警惕的信号**（见口碑章节 #176 停更质疑）。

**Benchmark 主线（注意口径）**：
- 官方 README 首页写 1.7 在 BrowseComp 达 **88.2**（这是带工具/私有 H1 的最优配置），仓库描述写 74.0/75.3（BrowseComp EN/ZH）。
- 2026-01-05 的 1.5 版本：235B 在 HLE-Text 39.2 / BrowseComp 69.8 / BrowseComp-ZH 71.5 / GAIA-Val-165 80.8；30B 版以 1/30 参数在 BrowseComp-ZH 超 Kimi-K2-Thinking。
- 2026-03-11 的 1.7-mini（30B）BrowseComp-ZH 72.3，官方称开源模型 SOTA。

⚠️ 口径提醒：官方宣传的 88.2 与 74.0 差异源于配置（是否联网工具、是否 H1 私有 agent），且大量对比模型的分数"来自各自论文/官网而非统一复现"——README 自己标注了这一点，引用时不要当成同台竞技数据。

---

## 二、项目亮点（3-5 条差异化）

1. **把"交互次数"当作第三个 scaling 维度**：不同于堆参数/堆上下文，它训练模型在不确定时主动多轮检索、验证、修正——官方博客明确区分"增加交互轮数"与"增加有效交互"，后者才是它强调的（大量无效轮次只会放大噪声、累积错误）。
2. **源码层有完整的"回滚—防重复—防拒答"工程三件套**：旧稿完全没提。真实 `orchestrator.py`（1,202 行）里有 MCP 格式错误回滚、重复查询检测、拒答关键词回滚，统一 5 次连续回滚上限，外加 200 次尝试缓冲。这是它能在 600 次工具调用的长轨迹里不崩的关键。
3. **sub-agent 作为工具暴露**：`expose_sub_agents_as_tools` 配置 + `_list_tools` 惰性缓存闭包，把子 Agent 包装成主 Agent 可调用的工具，实现分层研究（主 Agent 规划、子 Agent 并行查证）。
4. **训练数据闭环**：不止推理——`collect-trace` 从强模型收集工具调用轨迹，转 ChatML 格式反哺 SFT/DPO，是"造自己的深搜模型"的方法论级产出。
5. **工具链可插拔且默认开源**：E2B（代码沙箱）+ Serper（搜索）+ Jina（抓取）是默认，但提供 `tool-vqa-os`/`tool-transcribe-os` 等开源本地替代，YAML 声明式组合。

---

## 三、核心架构

```
main.py (Hydra/OmegaConf 配置入口)
  └─ pipeline.execute_task_pipeline()          # 单任务全生命周期
       ├─ ClientFactory → LLM clients          # 多后端(SGLang/vLLM/商业API)
       ├─ ToolManager (main + sub)             # 工具注册/定义/调用
       └─ Orchestrator (1,202 行核心)          # 主/子 Agent 执行循环
            ├─ run_main_agent()                # 主循环 + boxed answer 提取
            ├─ run_sub_agent()                 # 子 Agent(作为工具,惰性缓存定义)
            ├─ _handle_response_format_issues()# MCP 标签/拒答回滚
            ├─ _check_duplicate_query()        # 重复查询检测回滚
            └─ AnswerGenerator / StreamHandler # 答案汇总 / 流式事件

配置: conf/agent/*.yaml (max_turns / keep_tool_result / tools)
工具: libs/miroflow-tools/  (E2B/Serper/Jina/VQA/语音/推理)
数据: apps/collect-trace/   (Claude/Codex/Qwen 轨迹 → SFT/DPO)
评测: apps/miroflow-agent/benchmarks/ (GAIA/HLE/BrowseComp/WebWalkerQA...)
```

**关键设计**：Agent 与模型解耦——权重用 SGLang/vLLM 自托管，Agent 逻辑在 `apps/miroflow-agent`，换模型只改 `llm=qwen-3|claude-3-7|gpt-5`。

---

## 四、应用场景与启发

- **深度研究自动化**：市场/竞品/学术调研中"多轮搜索+交叉验证+长链推理"的任务，可直接跑框架（配 Qwen3-235B 或 Claude）。
- **造自己的深搜模型**：`collect-trace` + SFT/DPO 把强模型轨迹蒸馏到小模型，是"小模型也能做深搜"的可行路径。
- **给同类需求的思路**：
  - **"动态预算 + 故障回滚 + 防重复查询"三件套应作为长 Agent 的默认设计**。很多自研 Agent 只会 `while step < max_turns`，遇到模型格式错误/拒答/重复搜索就崩或空转——MiroThinker 的 5 次连续回滚 + 200 次缓冲 + 查询去重，正是长轨迹不崩的工程答案。
  - **"把子 Agent 暴露为工具"** 比自建消息总线简单，且能复用现有工具调用/流式/日志设施。
  - **警惕"交互量=能力"陷阱**：官方博客明确反对只堆轮数，强调每步质量——做 Agent 评测时应看"有效交互占比"而非总调用数。
- **不适合的场景**：需要实时/低延迟的问答（它是 deliberate slow thinking，官方直言"not built for speed"）；完全无商业 API 且本地工具能力不足时，性能会明显下降。

---

## 五、源码深度解读（真实源码，非伪代码）

> 以下均来自 contents API 实读，路径真实存在。旧稿此节为概念伪代码（`orchestrator.run(task): while step < max_turns:`），已全部废弃。

### 1）故障回滚三件套（apps/miroflow-agent/src/core/orchestrator.py，1,202 行）

文件顶部常量定义了安全阈值：

```python
DEFAULT_LLM_TIMEOUT = 600
DEFAULT_MAX_CONSECUTIVE_ROLLBACKS = 5      # 连续回滚上限
EXTRA_ATTEMPTS_BUFFER = 200                # 总尝试缓冲(在 max_turns 之外)
```

`_handle_response_format_issues()` 处理两类格式故障——响应里混入 MCP 标签（模型把工具调用文本直接吐出来）或命中拒答关键词：

```python
if any(mcp_tag in assistant_response_text for mcp_tag in mcp_tags):
    if consecutive_rollbacks < self.MAX_CONSECUTIVE_ROLLBACKS - 1:
        turn_count -= 1                       # 回退轮次(不计入有效轮)
        consecutive_rollbacks += 1
        if message_history[-1]["role"] == "assistant":
            message_history.pop()             # 撤掉坏消息
        return True, False, turn_count, consecutive_rollbacks, message_history
    else:
        return False, True, ...               # 连续 5 次后彻底结束
# 拒答关键词走完全相同的回滚逻辑，并记录 matched_keywords
```

**独家点**：回滚不是无限重试，而是"连续 5 次即放弃"——防止模型卡在格式错误里烧钱。

### 2）重复查询检测（同文件 `_check_duplicate_query`）

```python
query_str = self.tool_executor.get_query_str_from_tool_call(tool_name, arguments)
self.used_queries.setdefault(cache_name, defaultdict(int))
count = self.used_queries[cache_name][query_str]
if count > 0:
    if consecutive_rollbacks < self.MAX_CONSECUTIVE_ROLLBACKS - 1:
        message_history.pop(); turn_count -= 1; consecutive_rollbacks += 1
        return True, True, ...                 # 判定重复并回滚
    else:
        return False, False, ...               # 5 次后"允许重复",避免死循环
```

用 `defaultdict(int)` 按 cache_name 分组计数，重复查询强制回退；但连续回滚耗尽后**主动放行**——这是个反直觉但正确的设计：宁可让它重复搜一次，也不要卡死在"永远判定重复"的死锁里。

### 3）主循环与 boxed answer（同文件 `run_main_agent`）

```python
max_attempts = max_turns + EXTRA_ATTEMPTS_BUFFER   # 200 次缓冲
while turn_count < max_turns and total_attempts < max_attempts:
    turn_count += 1; total_attempts += 1
    if consecutive_rollbacks >= self.MAX_CONSECUTIVE_ROLLBACKS: break
    (text, should_break, tool_calls, message_history) = \
        await self.answer_generator.handle_llm_call(...)
    boxed_content = self.output_formatter._extract_boxed_content(text)
    if boxed_content:
        self.intermediate_boxed_answers.append(boxed_content)  # 中间答案也留档
```

**关键点**：`max_turns` 与 `max_attempts` 双计数——轮次用于业务逻辑，attempts 用于兜底防无限循环；每轮抽取的 `\boxed{}` 答案存进 `intermediate_boxed_answers`，即使主循环中断也有可交付的中间结果。这解释了为什么 Issue #158 用户会问"输出默认为 \box{} 精简答案，如何复现官网研究报告格式"——boxed 是框架默认抽取逻辑。

### 4）任务级编排（apps/miroflow-agent/src/core/pipeline.py）

`execute_task_pipeline()` 返回的是四元组 `(final_summary, final_boxed_answer, log_file_path, failure_experience_summary)`——**失败经验摘要是显式返回值**，用于重试时把"上次哪里错了"喂回模型，这是 interactive scaling 在框架层的落地。

---

## 六、社区口碑（多源 + 一手 Issue）

**正面来源**：
- **官方技术博客**（miromind.ai，2026-03）：1.7-H1 主打"heavy-duty research agent"，在 BrowseComp/ZH、FrontierScience、FinSearchComp 上称 SOTA；核心论点"scaling effective interactions, not interaction volume"。立场：厂商自评，需与第三方交叉验证。
- **HM.AI 深度文**（haomings.com，2026-01-06）：1.5-30B 单次调用 $0.07，是 Kimi-K2-Thinking 的 1/20；把范式概括为"考生模式→科学家模式"（从死记硬背到主动验证）。立场：第三方解读，数字来自官方 benchmark。
- **Starlog 深度文章**（Issue #160 提及）：有第三方媒体主动发文分析该项目。
- GitHub 8.5k⭐、仅 7 个 open issues（ Issue 管理积极或提问入口在官网/Discord）。

**负面 / 风险信号（一手 Issue，最有价值）**：
- **#180（2026-09-25，open）**：用户订阅付费后跑 deep research，"卡在 verification 阶段超过 24 小时"，问"是 bug 吗？能退费吗？"——直接暴露 H1 验证链的实用性问题，且 0 人回复。
- **#179（open）**：中文用户"提问不输出结果，扣了费用没有积分到账，反馈无人回应"——付费/积分问题无响应。
- **#176（open，3 评论）**："还是 1.7，好久没升级了，这个 repo 也没怎么更新了，是遇到什么问题了？"——社区已感知到迭代停滞。与"最后 push 2026-11-30、README 停在 3 月"相互印证。
- **#158（closed）**：默认输出 `\boxed{}` 精简答案，用户问如何复现官网完整研究报告格式——产品体验与框架默认行为有落差。
- **#119（closed）**：移动端 cookie 同意弹窗挡住 "What's new" 弹窗无法接受——官网前端细节问题。

**口碑来源链接**：
- 官方博客：https://www.miromind.ai/blog/miromind-1.7-h1-towards-heavy-duty-research-agents-via-verification
- GitHub 仓库：https://github.com/MiroMindAI/MiroThinker
- 第三方评测：https://www.haomings.com/ai/30b-parameter-mirothinker
- MiroMind 研究站：https://research.miromind.ai
- Issue #180：https://github.com/MiroMindAI/MiroThinker/issues/180
- Issue #176：https://github.com/MiroMindAI/MiroThinker/issues/176
- Issue #158：https://github.com/MiroMindAI/MiroThinker/issues/158

---

## 七、竞品对比

| 维度 | MiroThinker | OpenAI Deep Research | Gemini Deep Research | Kimi-Researcher | WebDancer/WebSailor |
|------|------------|---------------------|---------------------|-----------------|---------------------|
| 开源权重 | 是（模型+代码+数据管线） | 否 | 否 | 部分 | 是 |
| Interactive Scaling | 是（核心创新，含回滚/防重复） | 内部实现 | 内部实现 | — | 固定预算 |
| BrowseComp(EN/ZH) | 74.0/75.3（1.7） | 51.5/42.9（早期对比表） | — | — | WebSailor-32B 10.5/25.5 |
| 长上下文 | 256K + keep_tool_result 近因 | 内部 | 内部 | — | 弱 |
| 训练数据闭环 | 是（collect-trace→SFT/DPO） | 否 | 否 | 否 | 否 |
| 工具本地化 | 提供开源替代 | 商业 API 绑定 | 商业绑定 | — | 学术实现 |

数据来源：官方 README benchmark 表（其明确标注其他 Agent 数字来自各自论文，非同台复现）——**跨模型分数不可直接比较**。

---

## 八、核心研判

- **技术价值**：把"交互式扩展"从口号做成了可复现基线——1,202 行编排器里的回滚/防重复/双计数 + 数据闭环，是 Deep Research Agent 工程化少见的完整样本。做长链 Agent 时，这套"故障回滚三件套"值得直接借鉴。
- **评级修正（旧稿缺失）**：旧稿给的是"优质基线"的静态好评，但当前状态是**代码仍在推、README 停在 3 月、社区质疑停更、付费用户报 24h 卡死无响应**——技术资产仍在，但产品化与维护节奏存在明显裂痕。选型时要把它当"研究基线/参考实现"而非"开箱即用的生产服务"。
- **风险**：①模型效果强依赖 Qwen3-235B/Claude 等强基座 + E2B/Serper/Jina 商业工具，全本地化性能下降；②付费入口（官网）与开源仓库割裂，Issue 无人回应的体验会劝退用户；③benchmark 数字来自不同来源，宣传的 88.2 与仓库描述 74.0 口径不一，引用需谨慎。
- **一句话**：想学"怎么把 Deep Research Agent 做得不崩"，读它的 orchestrator；想直接当服务用，先看看 #180 和 #176 再决定。

---

## 九、关键文件路径速查

| 模块 | 路径 |
|------|------|
| 编排主循环（1,202 行） | `apps/miroflow-agent/src/core/orchestrator.py` |
| 任务流水线 | `apps/miroflow-agent/src/core/pipeline.py` |
| 工具执行 | `apps/miroflow-agent/src/core/tool_executor.py` |
| 答案生成 | `apps/miroflow-agent/src/core/answer_generator.py` |
| 流式输出 | `apps/miroflow-agent/src/core/stream_handler.py` |
| 工具管理 | `libs/miroflow-tools/manager.py` |
| 配置 | `apps/miroflow-agent/conf/agent/*.yaml`（`mirothinker_1.7_keep5_max200` 等） |
| 轨迹收集（训练） | `apps/collect-trace/`（converters/ + merge_chatml_msgs_to_one_json.py） |
| 评测 | `apps/miroflow-agent/benchmarks/`（GAIA/HLE/BrowseComp/WebWalkerQA...） |
| 入口/部署 | `apps/miroflow-agent/main.py` · `apps/gradio-demo/` · `.env.example` |

---

> **重写说明（2026-12-22）**：旧稿（2026-08-01）源码全为概念伪代码（`orchestrator.run(task): while step < max_turns:` 等），口碑标注"数据不可用（本轮未逐条抓取）"且零外链。本版全文实读 `orchestrator.py`（1,202 行）拿到回滚/防重复/双计数真实机制，补 7 条一手 Issue（含 #180 24h 卡死、#176 停更质疑）与 7 个可点击口碑链接，并纠正"88.2 vs 74.0"benchmark 口径、补充团队背景（陈天桥/代季峰）与"代码活跃但 README 停滞"的维护裂痕研判。
