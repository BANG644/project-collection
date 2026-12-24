# tashfeenahmed/freellmapi 深度调研

> 重写日期：2026-12-25｜原调研：2026-08-30｜Stars：22,155 → **68,637**（+210%）｜Forks：3,102 → **10,520**｜Open Issues：57（历史累计 Issue/PR 2,533）｜语言：TypeScript / Node 20+｜许可：MIT｜最后推送：2026-12-24｜创建：2026-04-21
>
> **重写说明**：旧稿主机数据停留在「34 家 / 7.4B tokens / 6 策略」，源码章节标题直写「源自 README CONTRIBUTING」、只罗列文件路径，口碑自承「未覆盖权威第三方横向评测」、零外链。四个月内仓库从 22k⭐ 涨到 68.6k⭐、文件数达 1,727，演进为含决策路由、置信度配额账本、提示词压缩、Ed25519 签名目录与商业直播源的完整网关。本次实读 `README.md`（80KB）、`server/src/services/` 核心源码与 10 条一手 Issue，结合 5 篇中文/英文评测全文重写。

## 1. 项目定位（一句话）

**FreeLLMAPI 是本地优先的「免费 LLM 额度聚合网关」**：把 87 家厂商的 1,313 个免费模型端点（约 10.1B tokens/月，736 个模型家族）与自建 OpenAI 兼容端点收拢到一个 `/v1` 入口，用置信度配额账本、决策路由、自动冷却故障转移与 Ed25519 验签的动态目录，让 Claude Code / Codex / Cursor 等客户端只认一把统一密钥；路由器本体 MIT 永久免费，付费的 `$19/年` 仅解锁「当日实时目录」（免费安装拿到滞后 30 天的月快照）。

## 2. 项目亮点（差异化）

1. **把「免费额度会变」当作一等架构问题**：模型目录不是硬编码，而是每天两次从 `freellmapi.co` 拉取、按固定 Ed25519 公钥验签后写入本地 SQLite；厂商下线/改配额/修 wire 格式无需 `git pull`。免费版 30 天延迟（当前落后约 303 个模型）与 Premium 当日推送构成「新鲜度收费」而非功能阉割。
2. **带置信度的配额账本，而非简单计数**：`provider-quota.ts` 对不同来源的额度观测打 `confidence`（响应头 = 1、429/402 `error_body` = 0.55、其余 = 0.1），`HEADROOM_MIN_CONFIDENCE = 0.7` 才允许正向估算余量，且 upsert 条件阻止旧余额覆盖新观测——把「免费档额度口径混乱」变成可排序的工程信号。
3. **用决策模型选路由策略（decision routing）**：`routing-decision.ts` 让一个小决策模型在 4 个预设（smartest / fastest / balanced / reliable）间做单次选择，1.5s 超时 / 置信度 < 0.5 / 无可用模型一律回退 Balanced，并按用户轮次缓存 30 分钟；对 1 次/分钟限制的 BeatAPI 直接跳过，避免决策调用本身成为瓶颈。
4. **协议层深度兼容而非只做 chat**：同一端口同时讲 OpenAI `/v1`（chat / responses / completions / images / videos / audio / embeddings / models）、Anthropic `/v1/messages`、Gemini `/v1beta`、可选 Ollama 模拟与 MCP gateway；并公开澄清 **Claude 模型名只是路由别名，默认由池中免费模型作答，并不代表 Anthropic 托管 Claude 生成**（`X-Routed-Via` 回报真实 provider/model）。
5. **可选提示词压缩流水线**：`compression/pipeline.ts` 提供 off/lossless/standard/aggressive 四档与 8 个引擎，对重复系统提示词按 SHA-256 出现 ≥3 次即冻结（`stablePrefixIndexes`），fail-open 设计避免压缩故障阻断请求——在免费 token 预算下直接省成本。
6. **多端分发与 Agent 一行接入**：server(928 文件) / client(360) / docs(191) / desktop(103) / cli(34) 五工作区，提供 Docker、macOS/Windows 托盘、Microsoft Store、Google Play、App Store，`npx freellmapi setup-claude` 等先备份再合入配置。

## 3. 核心架构

- **请求链路**：客户端 → Express 核心（`:3001`）→ 可选压缩流水线（去重/工具输出过滤/JSON 紧凑/老化裁剪）→ 路由决策与策略评分 → 统一模型组与 fallback chain（最长 20 次尝试）→ 按 `(platform, model, key)` 查 RPM/RPD/TPM/TPD 余量 → AES-256-GCM 解密单把上游 key 于内存 → 调用 provider → 429/5xx 冷却该 key 并顺延，响应头附 `X-Routed-Via`。
- **状态与持久化**：`better-sqlite3` 存模型目录、配额观测、密钥健康、路由链与用量统计；启动时跑版本化迁移（例如 #2615 的 `20261224_000001_remove_logfare_provider` 删除已关停厂商的 key/模型/路由条目并保留在 setting 中）。
- **签名目录信任模型**：`catalog-sync.ts`（1,490 行）负责拉取、验签、筛选与落库；目录服务器只提供模型与配额元数据，不接触提示词、补全或 provider key。
- **多协议适配层**：`server/src/providers/openai-compat.ts` 为新 provider 模板基类，`server/src/providers/index.ts` 注册装配；`anthropic-map.ts` / `gemini-map.ts` / `fusion.ts` / `media-*.ts` 分别承担协议映射、多模型并行合成与图像/语音/视频路由。
- **安全边界**：provider key 静态 AES-256-GCM 加密，磁盘备份需同时保存 `runtime/.encryption-key`（0600，64 位十六进制）；云端部署用 `FREEAPI_BLOCK_PRIVATE_PROVIDER_URLS=true` 拦截私网 SSRF；但默认无外部鉴权，**必须绑定 127.0.0.1 或前置反向代理鉴权**。

## 4. 应用场景与启发

- **适用**：① 学生/独立开发者的零成本编码 Agent 接入（Claude Code、Codex CLI、Cursor、Cline、OpenCode、Zed 等）；② 个人脚本、RAG 原型需要 chat+embedding+语音统一入口，避免多套 SDK；③ 把本地 Ollama / vLLM / llama.cpp 混进免费云池做「云+本地」混合路由；④ 教学与实验「带置信度的配额调度 / 决策路由 / 签名目录更新」的网关工程。
- **可复用架构思路**：① **「签名远程目录 + 本地不可变开关」**解决外部供给高频变动，且用付费直播源为目录维护供血，比纯社区自愿维护更可持续；② **按证据来源分置信度、禁止低置信度观测提升 key 评级**（#2625 进一步把 `error_body` 耗尽观测纳入降序），是处理不完美遥测的通用范式；③ **决策模型只对单轮请求做一次轻量分类，超时/低置信即回退默认策略**，把「智能」限定在不会放大故障的边界内；④ 压缩流水线把系统前缀冻结与 fail-open 结合，可直接迁移到任何 Agent 网关。
- **不适用 / 边界**：README 明写「personal experimentation and learning, not production」，无 SLA、无前沿模型、晚高峰头部模型触顶后整体智能下降；多实例共享同一批上游 key 若无共享用量存储会超额；上游 ToS 合规由用户逐家自担；目录 feed 是单点信任（Ed25519 验签只防篡改，不防签名方自身策略变化）。

## 5. 源码深度解读（真实片段）

### 5.1 决策路由的失败安全边界（`server/src/services/routing-decision.ts`，265 行）

文件头注释说明 #1354 的契约：决策模型只重排本轮 4 个预设的 bandit 权重，所有能力门禁与 fallback 链完全不变；任一异常都落到 Balanced。

```ts
export const DECISION_PRESETS: readonly PresetStrategy[] = ['smartest', 'fastest', 'balanced', 'reliable'];
export const DEFAULT_MIN_PROBABILITY = 0.5;
export const DECISION_TIMEOUT_MS = 1500;
const CACHE_TTL_MS = 30 * 60_000;
const CACHE_MAX = 500;
// BeatAPI's free routes allow one successful call a minute per account
const AUTO_SKIP_PLATFORMS: ReadonlySet<string> = new Set(['beatapi']);
```

把「自动选策略」约束在 1.5s / 一次每轮 / 有明确降级态内，是 Agent 路由里少见的克制设计；`setDecisionRoutingSettings()` 还显式拒绝 `text-sentiment-analyzer` 与 `sentimentanalysis` 这类情绪专用模型被误设为路由模型。

### 5.2 配额余量的置信度门槛（`server/src/services/provider-quota.ts`，630 行）

`DEFAULT_CONFIDENCE[source]` 区分响应头与错误体；`getKeyQuotaHeadroom()` 用内存缓存 5s，只采信 `confidence >= 0.7` 且 `remaining_value IS NOT NULL` 的记录：

```ts
// 349-359: 429 / 402 error body 只作低置信度证据，不覆盖响应头额度
confidence: 0.55,
notes: response.status === 402 ? 'upstream payment/credit exhaustion' : 'rate limited',
...
const HEADROOM_MIN_CONFIDENCE = 0.7;
const HEADROOM_TTL_MS = 5_000;
```

#2625 正针对其盲区：当 `limit_value IS NULL` 但已明确出现耗尽（`remaining_value <= 0`, `confidence >= 0.5`）时，旧逻辑把「盲平台」当作 no-op，导致已耗尽 key 与未知 key 同序；拟新增 `HEADROOM_EXHAUSTION_MIN_CONFIDENCE = 0.5`，把已知耗尽排到未知与健康之后，同时**禁止低置信度观测把过期窗口提升回 1**。

### 5.3 提示词压缩的稳定前缀冻结（`server/src/services/compression/pipeline.ts`，273 行）

四档模式映射引擎集合，系统提示词重复出现 3 次即冻结不再裁剪，避免多轮 Agent 反复改动同一系统前缀破坏缓存：

```ts
const MODE_ENGINES: Record<CompressionMode, Set<string>> = {
  off: new Set(),
  lossless: new Set(['dedup', 'lite', 'jsoncompact']),
  standard: new Set(['dedup', 'lite', 'read-lifecycle', 'toolfilter', 'jsoncompact']),
  aggressive: new Set(['dedup','lite','read-lifecycle','toolfilter','jsoncompact','relevance','aging','hard-budget']),
};
// stablePrefixIndexes(): sha256(system content) 出现 >=3 次 -> frozen.add(index)
```

## 6. 社区口碑（含立场标注与来源链接）

### 6.1 一手 Issue：免费供给的「实时崩塌」是最有信息量的口碑

| Issue | 揭示的真实问题 |
|---|---|
| [#2625](https://github.com/tashfeenahmed/freellmapi/issues/2625)（12-24，open） | `error_body` 耗尽观测在配额余量排序中被忽略，已耗尽 key 未排到未知/健康 key 之后 |
| [#2622](https://github.com/tashfeenahmed/freellmapi/issues/2622) / [#2624](https://github.com/tashfeenahmed/freellmapi/issues/2624)（12-24） | Google Gemini Flash 旧 ID 被自动重定向到新 ID，目录中两条同时启用会虚增 fallback 多样性 |
| [#2621](https://github.com/tashfeenahmed/freellmapi/issues/2621) / [#2620](https://github.com/tashfeenahmed/freellmapi/issues/2620)（12-24） | SiliconFlow 国际定价与「免费 FLUX.1-schnell」文档矛盾；Speka 宣传「$1/月共享额度」实为需绑卡的 3 天试用、之后 $19/月 |
| [#2619](https://github.com/tashfeenahmed/freellmapi/issues/2619) / [#2617](https://github.com/tashfeenahmed/freellmapi/issues/2617)（12-24） | IteraCompute Qwen3.8-27B 退役后 key picker 仍写「30M 免费 tokens/月」；百度千帆「免费 ERNIE」标签与空目录矛盾 |
| [#2615](https://github.com/tashfeenahmed/freellmapi/issues/2615)（12-24，已合并） | Logfare 于 2026-12-17 关停，新增启动时迁移删除其 key/模型/路由/测试 |
| [#2616](https://github.com/tashfeenahmed/freellmapi/issues/2616)（12-24，open） | 社区提议改用 MIT + NO CLAUDE（MITNC-1.0）禁止 Anthropic 使用，反映「免费额度套利」与上游厂商的紧张关系 |
| [#2310](https://github.com/tashfeenahmed/freellmapi/pull/2310) / [#2309](https://github.com/tashfeenahmed/freellmapi/issues/2309)、[#2320](https://github.com/tashfeenahmed/freellmapi/pull/2320) / [#2257](https://github.com/tashfeenahmed/freellmapi/issues/2257) | 跨模型冷却修复与「真实服务模型回报」贡献，均由社区 PR 驱动 |

**结论**：项目issue流本身构成一份「免费 tier 实时变动日志」——目录再怎么签名，也挡不住上游一个月内连续关停、改价、重定向；这是所有免费聚合器无法回避的运营成本。

### 6.2 第三方评测（立场标注）

| 来源 | 关键判断 | 立场 |
|---|---|---|
| [腾讯云开发者社区：6.5w 星 FreeLLMAPI](https://cloud.tencent.com/developer/article/2810415) | 详细拆解 87 家/1,313 端点/60 语言/v0.16.72、Ed25519 双更与 Sealos 部署；提醒备份必须成对保存 `freeapi.db` 与 `runtime/.encryption-key`，云端须设 `FREEAPI_BLOCK_PRIVATE_PROVIDER_URLS=true` | 技术社区实测教程（含平台推广段落） |
| [zuobiaodaohang：16 家免费 LLM API 聚合器](https://github.zuobiaodaohang.com/?p=6265) | 65,852⭐（2026-12-16）时点；**指出密钥加密只防磁盘被盗、运行时内存明文，Web UI 无登录/外部鉴权，建议只绑 127.0.0.1**；指出免费版目录滞后 1 个月是「新鲜度收费」 | 独立中文技术解读 |
| [gitread.org：FreeLLMAPI 深度解析](https://www.gitread.org/repo/tashfeenahmed/freellmapi) | 「额度套利基础设施，不是生产网关」：目录过时会导致「以为可用、实际已下线」的静默失败；多实例共享 key 需共享用量存储；升级前备份卷，勿直接 `pull latest` | AI 辅助社区长评 |
| [HotRepo：freellmapi](https://hotrepo.ai/zh/tashfeenahmed/freellmapi) | 记录 2026-12-23 v0.16.83、TypeScript 月榜第 5；警示「完全建立在别家善意之上」、远程 catalog feed 是单点信任，「聪明的便利层，不是基础设施」 | 榜单/AI 点评 |
| [INSIDE：16 家免费 LLM 聚合平台](https://www.inside.com.tw/article/41668-free-llm-aggregator-16-providers) | 早期 16 家 / 约 1.7B tokens/月报道，提醒数据经过第三方路由的隐私与 ToS 风险 | 科技媒体（历史基线，已被项目迭代超越） |

## 7. 竞品对比 + 核心研判

| 维度 | **FreeLLMAPI** | LiteLLM Proxy | OpenRouter | Portkey |
|---|---|---|---|---|
| 核心目标 | 免费 tier 最大化聚合 | 生产级多模型协议转换与预算治理 | 托管统一付费端点 | 企业级可观测与治理 SaaS |
| 目录/额度机制 | Ed25519 签名远程目录 + 置信度 per-key 用量账本 | 静态配置 + 成本追踪 | 平台托管 | 托管 |
| 鉴权/多租户 | 单用户、默认无外部鉴权（须自加） | 企业级 | 托管账号/API Key | 企业级 |
| 智能路由 | 七种策略 + 决策模型 + Fusion + 提示词压缩 | 路由/回退/负载均衡 | 内置 | 内置 |
| 协议覆盖 | OpenAI 全表面 + Anthropic Messages + Gemini /v1beta + Ollama 模拟 + MCP | 极全 | OpenAI 兼容 | OpenAI 兼容 |
| 许可 / 部署 | MIT，本地/Docker/桌面/移动 | MIT（核心），自托管 | 闭源托管 | 商业 SaaS |

**研判**：
- **优势**：把「免费额度聚合」从脚本级玩具做成有签名目录、置信度账本、决策路由与压缩流水线的完整网关；MIT、多端分发与一行式 Agent 接入显著降低试错成本；README 对 alias/非生产/ToS 的诚实披露值得肯定。
- **风险**：① 上游供给结构性不稳定（#2615/#2619/#2620/#2621 一周内多起），免费版目录再滞后 30 天；② 默认无鉴权 + 内存明文密钥，公网暴露即泄露全部上游 key；③ 68.6k⭐ 在 8 个月内暴涨，更新节奏极快（12-24 一天内数十 issue/PR），生产实例 `pull latest` 风险高；④ 商业直播源成为持续运维的资金与单点信任依赖；⑤ #2616 折射出与上游厂商条款的潜在冲突。
- **趋势**：免费 tier 聚合正从「薅羊毛工具」演化为「带遥测与商业数据订阅的网关产品」，但能力天花板与合规灰区不会随star增长消失。
- **给 AI/读者的启发**：① 设计依赖外部不稳定供给的系统时，应把「目录新鲜度」显式参数化并配签名与失败安全降级，而不是假装静态可用；② 遥测按证据置信度分级、禁止低置信度正向上调，是比单纯计数器更稳健的调度基础；③ 任何本地密钥网关都应在默认配置上强制 loopback + 鉴权，把安全默认值写进部署模板；④ 选型时区分「额度套利层」与「生产基础设施层」，不要因为 star 高就替代 OpenRouter / LiteLLM 的 SLA 角色。

## 8. 关键文件路径速查

| 路径 | 作用 |
|---|---|
| `server/src/services/routing-decision.ts`（265 行） | 决策模型选 4 预设策略、1.5s 超时/0.5 置信度回退、30 分钟缓存 |
| `server/src/services/provider-quota.ts`（630 行） | 配额观测置信度、5s headroom 缓存与排序、upsert 防旧值覆盖 |
| `server/src/services/compression/pipeline.ts`（273 行） | 四档压缩模式、8 引擎、系统前缀 SHA-256 冻结 |
| `server/src/services/catalog-sync.ts`（1,490 行） | Ed25519 验签目录同步、模型/配额/兼容补丁落库 |
| `server/src/services/router.ts` / `scoring.ts` / `fusion.ts` / `decision.ts` | 七策略路由、实时评分、多模型并行合成、决策模型调用 |
| `server/src/providers/openai-compat.ts` / `index.ts` | 新 provider 模板基类与注册装配入口 |
| `cli/src/mcp/{gateway,server,tools}.ts` | CLI 内的 MCP gateway 与 Agent 工具面 |
| `client/` / `desktop/` / `docs/en/architecture/00-high-level-index.md` | 61 语言控制台、原生托盘 App、架构与 ToS 审阅文档 |
| `README.md`（80KB） / `README.zh-cn.md` | 官方能力、目录规模、Premium 与免责声明 |

*调研方法：GitHub API 元数据与 1,727 文件树 + raw 源码直读 + 一手 Issue 正文 + WebSearch 多源交叉；全程未执行仓库代码。*
