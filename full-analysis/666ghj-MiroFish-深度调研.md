# 666ghj/MiroFish 深度调研

> 重写日期：2026-12-23｜原调研：2026-08-08｜Stars：70,409 → **88,631**（+26%）｜Forks：13,420｜Open Issues：279｜语言：Python / Vue｜许可：AGPL-3.0｜最后推送：2026-10-16｜官网：https://mirofish.ai
>
> **重写说明**：旧稿源码章节三处为「概念骨架（源自 README 工作流）」，口碑零外链、未覆盖一手工程 Issue。本次通过 GitHub contents API 实读 `backend/app/services/` 下 7 个核心服务（总计 6,000+ 行）与 2026 年一手 Issue、独立实测文章全量重写；同时纠正「预测引擎」叙事的边界与项目维护节奏。

## 1. 项目定位（一句话）

把非结构化种子材料（新闻、公告、小说）经 Zep 时序 GraphRAG 抽成实体图谱，再用 CAMEL-AI OASIS 在 Twitter/Reddit 双平台跑成千上万个有独立人格的 Agent 社交演化，最后由 ReportAgent 产出**可交互、可追问的推演报告**——本质是「社会博弈的沙盘预演」，而非校准过的数值预测器。

## 2. 项目亮点（差异化）

1. **五阶段流水线被工程化为独立服务**：`graph_builder` → `ontology_generator` / `oasis_profile_generator` → `simulation_config_generator` → `simulation_runner` → `report_agent`，不是 Prompt 串联，而是有状态机、IPC 与落盘日志的后端系统。
2. **LLM 生成仿真配置 + 截断 JSON 自修复**：`simulation_config_generator.py`（993 行）让模型按预测需求生成时间/事件/平台/逐 Agent 行为参数，并用 `_fix_truncated_json()` 兜底长输出被 max_tokens 截断的常见故障。
3. **文件系统 IPC 解耦 Flask 与仿真子进程**：`simulation_ipc.py` 用 `commands/`、`responses/` 目录轮询实现采访任一 Agent、批量采访、关闭环境三类控制命令，无需消息队列基础设施。
4. **行为日志异步汇入 Zep 时序记忆**：`zep_graph_memory_updater.py` 把 Agent 的 12+ 类动作（create_post/like/repost/quote/comment/search/mute…）翻译为 episode 文本，按平台分批、按字符上限切包写入 Zep，且明确「持锁不跨网络 I/O」。
5. **真实热度与真实争议并存**：88.6k⭐ / 13.4k fork，盛大集团战略孵化（媒体报道陈天桥 3000 万元投资，官方 README 仅确认「strategic support and incubation」），但最后代码推送停在 2026-10-16，且一手 Issue 暴露 CI、安全与死循环缺陷。

## 3. 核心架构

- **前端**：`frontend/`（Vue 3 + Vite），五步向导 `Step1GraphBuild.vue` → `Step5Interaction.vue`，后端 API 在 `frontend/src/api/`。
- **后端**：`backend/app/`（Python 3.11–3.12，Flask + uv），`api/` 暴露 graph / simulation / report 三组路由；`services/` 为业务核心；`utils/` 封装 LLM 客户端、Zep 分页与生命周期、重试与本地化。
- **外部依赖三件套**：任意 OpenAI 兼容 LLM API（README 推荐 Qwen-plus）+ Zep Cloud（必须，图谱与长期记忆）+ CAMEL-AI OASIS（底层双平台社交仿真引擎，Twitter 6 种 / Reddit 12 种动作）。
- **状态分层**：`SimulationStatus` 9 态（created → preparing → ready → running → stopping/paused → stopped/completed/failed），双平台启用开关 `enable_twitter` / `enable_reddit`，`SimulationRunState` 落盘保存轮次、动作与时间线。

## 4. 应用场景与启发

- **适用**：公关/政策/新品发布前的「舆论话术预演」；多 Agent 系统教学与 GraphRAG 工程样例；小说/剧本人物关系的假设推演。价值不是「算出未来」，而是**列出公告发出后会被质疑的点**。
- **可复用架构思路**：① 把「仿真配置」当作 LLM 生成的结构化产物而非硬编码——同一套引擎可适配不同文本博弈结构；② 「生成 JSON 被截断 → 括号配平 + 控制字符清洗」是长输出 LLM 应用的低成本韧性设计；③ 子进程与 Web 后端用文件系统 IPC，在小团队项目里比引入 broker 更容易排障。
- **不适用**：股价/销量等需数值校准的预测（无历史回测、无真实订单流）；AGPL-3.0 下对外提供修改版 SaaS 需先过法务。

## 5. 源码深度解读（真实片段）

### 5.1 仿真状态机与双平台编排（`backend/app/services/simulation_manager.py`，564 行）

`SimulationState` 是准备阶段的真相源，把「实体数 / 人设数 / 配置是否生成 / 配置推理理由」全部显式化，便于前端分步展示与失败重试：

```python
class SimulationStatus(str, Enum):
    CREATED = "created"; PREPARING = "preparing"; READY = "ready"
    RUNNING = "running"; STOPPING = "stopping"; PAUSED = "paused"
    STOPPED = "stopped"      # 模拟被手动停止
    COMPLETED = "completed"  # 模拟自然完成
    FAILED = "failed"
```

### 5.2 Agent 行为到 Zep 时序记忆的异步批量写入（`zep_graph_memory_updater.py`，791 行）

`_worker_loop` 按平台维护缓冲区，凑够 `BATCH_SIZE` 才发网络请求，且注释硬性规定 **"Never hold the buffer lock across network I/O or sleep"**；`_build_episode_payloads` 按 `MAX_EPISODE_CHARS` 把多条活动拼成 episode，超长单条截断并打 `[truncated by MiroFish]` 标记：

```python
if len(self._platform_buffers[platform]) >= self.BATCH_SIZE:
    batch = self._platform_buffers[platform][:self.BATCH_SIZE]
    self._platform_buffers[platform] = self._platform_buffers[platform][self.BATCH_SIZE:]
# Never hold the buffer lock across network I/O or sleep.
if batch:
    self._send_batch_activities(batch, platform)
    time.sleep(self.SEND_INTERVAL)
```

### 5.3 LLM 配置生成器的截断修复（`simulation_config_generator.py`，993 行）

`_fix_truncated_json()` 用大括号/方括号计数差的朴素配平 + 补齐未闭合引号；`_try_fix_config_json()` 再抽取首个 `{...}`、压平字符串内换行、剔除控制字符二次解析。这是「LLM 输出长 JSON 经常触顶」的实用兜底，也侧面印证配置生成是重 Prompt 链路：

```python
open_braces = content.count('{') - content.count('}')
open_brackets = content.count('[') - content.count(']')
if content and content[-1] not in '",}]':
    content += '"'
content += ']' * open_brackets
content += '}' * open_braces
```

## 6. 社区口碑（附可点击来源）

- **增长曲线**：git.zoyku 星标观测站记录 47 天净增 +4.8k⭐（峰值单日 +195，2026-11-08），截至 2026-12-22 为 88.6k⭐ / 13.4k fork，全站历史榜 #190；[星标观测](https://git.zoyku.com/en/repo/666ghj/mirofish)。
- **独立实测（正面价值边界）**：[yanchen.app 用 122 行 Python 复刻 MiniFish](https://yanchen.app/blog/mirofish-swarm-intelligence-minifish-poc) 实测「8 Agent × 3 轮」购买概率 49%→55%，结论是适合公告话术预演，**「数字是 AI 自评，别当市调」**；且验证 Zep Cloud Key 无法绕过（建图 API 强制检查）、原版需稳定 function calling，本机 `qwen2.5:7b` 跑 17 分钟但报告变空泛。
- **独立实测（负面批评）**：[AI星球全面实测](https://www.aixq.cc/14549.html) 部署并跑完「贾乃亮舆论」与「全职猎人结局」两案，称其为「有想象力的壳」——工作流固定、场景切换配置几乎不变、49 Agent × 40 轮烧光两张 API 卡耗时 6 小时，「报告空洞、没有预测，只是态度模拟」。
- **认识论质疑**：[Clauday 深度评论](https://clauday.com/article/3eb368d0-5d09-4bfd-bde9-ccfdac64e55f) 直指「一千个 agent 复现的是模型关于人类行为的先验，规模放大 + 言之凿凿的散文；缺批评者与验证环节」，并特别标注「最后真实提交 9 月 3 日」的星标曲线注脚。
- **媒体报道与团队背景**：[南方都市报转载](https://www.kpcq.org.cn/kitchen/6/419037506.shtml) 报道创始人郭航江（BaiFu，北邮大四学生）与盛大 3000 万元投资；[SegmentFault 拆解](https://segmentfault.com/a/1190000047733688) 提到 500 字符窗口/50 字符 overlap 切片与 200 Agent 对 Polymarket 的对照实验；[GitHub Trending Omega 评测](https://github-trending-omega.vercel.app/repo/666ghj/MiroFish.html) 汇总能力边界与 AGPL 合规提示。
- **一手工程 Issue（旧稿完全缺失）**：
  - `#942`（open，8 评论）API 错误响应泄漏完整 Python traceback，且 CORS 通配、无限流；
  - `#1025`（open）句子分隔符落在 overlap 窗口内时文本切块死循环，Graph build 永不结束；
  - `#1041`（open）PR 不跑任何 CI 检查，lint/测试回归静默合入；
  - `#1005`（open）报告分节 Prompt 与三处截断模型输出未做保护；
  - `#1036`（closed）用户误把个人站点 `index.html` 贴进 Issue 后请求删除——反映公开 Issue 区大量无关灌水（#1046/#1044/#1039 等）与内容治理压力。

## 7. 竞品对比 + 核心研判

| 维度 | MiroFish | CAMEL-AI OASIS | BettaFish（同作者） | 传统舆情/预测模型 |
|------|----------|----------------|---------------------|-------------------|
| 定位 | 种子→图谱→双平台仿真→报告 | 百万级 Agent 社交仿真底座 | 多 Agent 舆情采集与分析 | 统计/时序数值预测 |
| 核心增量 | Ontology、配置生成、Zep 记忆、ReportAgent | 平台与动作空间 | 数据采集、情感与辩论 | 可回测校准 |
| 输出 | 因果链 + 可交互世界 | 仿真日志 | 舆情分析报告 | 概率/数值 |
| 校准与回测 | **无公开基准** | 研究框架 | 无 | 有 |

**研判**：MiroFish 的真正工程价值在「把非结构化文本转成可交互博弈沙盘」的封装层，而不是「预测万物」的口号；底层 OASIS 与 Zep 均为外部依赖，护城河在 Ontology + 配置生成 + 报告交互的产品形态。但 88k⭐ 与 2026-10-16 后停更、无 CI、API 安全缺陷并存，**星标热度不能当作生产可用性背书**。适合作为预演/教学/头脑风暴工具；把它当预报器，会在「种子有偏 → 封闭仿真放大偏差」中被漂亮地误导。

## 8. 关键文件路径速查

| 路径 | 作用 |
|------|------|
| `backend/app/services/graph_builder.py`（879 行） | Zep 批量建图、批次状态对账与 `validate_batch_chunks` 限额校验 |
| `backend/app/services/simulation_config_generator.py`（993 行） | LLM 生成时间/事件/逐 Agent 配置 + 截断 JSON 修复 |
| `backend/app/services/simulation_manager.py`（564 行） | 9 态仿真状态机与双平台准备流程 |
| `backend/app/services/simulation_runner.py`（2,033 行） | 子进程监控、动作日志解析、停止/清理、采访与最终化锁 |
| `backend/app/services/simulation_ipc.py`（394 行） | 文件系统命令/响应 IPC（interview / batch_interview / close_env） |
| `backend/app/services/zep_graph_memory_updater.py`（791 行） | 12+ 类动作 → episode，按平台缓冲异步写入 Zep |
| `backend/app/services/ontology_generator.py`（732 行） | 从种子材料生成定制本体 |
| `backend/app/api/{graph,simulation,report}.py` | Flask 三组 HTTP 路由 |
| `frontend/src/components/Step1GraphBuild.vue` … `Step5Interaction.vue` | 五步向导前端 |
| `.env.example` / `docker-compose.yml` | 必填 LLM_API_KEY + ZEP_API_KEY，3000/5001 双端口 |
