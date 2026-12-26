# storytold/artcraft 深度调研

> 调研/重写日期：2026-12-27 ｜ 数据核验：GitHub API + 实读 `_database/sql/...create_tasks_table.sql` / `NOTICE` / `midjourney_client/.../submit_job.rs` / `persist_storyteller_cookies_task.rs` + 一手 Issue/PR + 多家第三方实测
> 许可证：**MIT OR Apache-2.0**（2026-10-10 PR #2043 起；**旧稿「Fair Source / NOASSERTION」已失效**）｜ 形态：Rust（Tauri 桌面）+ TypeScript/React Nx monorepo
>
> **重写说明**：旧稿（2026-10-09）仅 5.9KB、7,146⭐、许可写「NOASSERTION（实为 Fair Source 自定义许可）」，把 Fair Source 当成值得借鉴的「开源引流 + 商业护城河」范例，源码只贴一段端点 struct 和旧 `LICENSE.md` 引文，口碑 0 条外链、0 条 Issue，「详细舆情数据不可用」，竞品只列泛泛一行。本版核验当前 **44,338⭐ / 6,706 Fork / 998 Open Issues / 5,870 文件 / 最后推送 2026-12-26**，**纠正最大事实错误：许可已于 PR #2043 改为 MIT OR Apache-2.0**，但 `NOTICE` 明确排除任天堂音效等第三方素材、后端 `artcraft-services` 无开源许可；补 11 条外链与 10 条一手 Issue/PR，并完整重做口碑与研判。

## 一、项目全景

| 项 | 值（2026-12-27 实测） |
|---|---|
| 仓库 | `storytold/artcraft`（创建 2022-03-31，最后推送 **2026-12-26**） |
| 星标 / Fork / Open Issues | **44,338 ⭐ / 6,706 / 998**（旧稿 7,146 ⭐，约 +520%）；5,870 个 blob |
| 许可证 | **MIT OR Apache-2.0**（`LICENSE-MIT` / `LICENSE-APACHE` + `NOTICE`）；GitHub 标 Apache-2.0 |
| 最新版本 | `artcraft-v0.41.1`（2026-11-07）；官方自述 **early alpha** |
| 作者 / 背景 | Brandon Thomas（曾任 Square 工程师，约 10 年 Rust），大量代码由 Claude Opus 5.5 协助生成 |
| 定位 | 「The IDE for artists」：先在 2D/3D 舞台摆好构图、机位与角色，再交给 62 个外部模型渲染 |

**一句话**：把 AI 图像/视频生成从「反复抽 prompt」改造成「导演式创作台」的开源客户端——同一画布聚合 62 个模型，**但开源的是客户端，生成算力与后端服务仍走云端/付费额度**。

## 二、项目亮点（差异化）

1. **「先搭景、后生成」的心智模型**：2D 图层合成 + 3D 场景 staging（`PageScene` / `PageStoryboard` / `Stage3D.tsx`）+ 时间线，把角色一致性、机位控制做成默认功能，而非 ComfyUI 里要自组 IPAdapter/ControlNet/LoRA 的插件活。
2. **62 模型目录 + 9 个供应商客户端 crate**：图像 16 / 视频 25 / 音乐音效 5 / 3D 网格 11 / 世界与高斯泼溅 5；`crates/api_clients/` 下 Midjourney、Sora、Grok、World Labs、FAL、Kinovi、GmiCloud 等各有专属客户端，前端 `frontend/libs/model-list` 统一类型安全注册表。
3. **统一异步任务语义**：所有厂商的生成作业归一到一张 SQLite `tasks` 表（`task_type / model_type / provider / provider_job_id / queue_status_url / on_complete_*`），前端只订阅统一任务状态，不感知供应商差异。
4. **一源多应用的 Crafting Apps 矩阵**：同一 org 下约 44 个仓库、官网列 18 款 Craft 应用（PhotoCraft / FilmCraft / LightCraft / FigCraft / VectorCraft …），共享命令表、CLI/JSON 控制通道与 MCP 入口（PhotoCraft 官方称 500+ 命令统一注册）。
5. **许可从 Fair Source 切到宽松双许可**：2026-10-10 PR #2043 删除自定义「非真正法律许可证」的 `LICENSE.md`，改为 MIT OR Apache-2.0，与兄弟应用对齐。

## 三、核心架构

```
crates/                                  ← Rust workspace（3,392 文件）
├─ api_clients/artcraft/artcraft_api_defs/ 每端点一模块强类型 API + utoipa schema
├─ api_clients/{midjourney,fal,grok,sora,worldlabs,kinovi,gmicloud}_client/
├─ desktop/artcraft/src/core/threads/    主窗口线程、凭据持久化、IPC 边界
├─ lib/{cookie_store,cloudflare_mitigation,browser_emulation,jwt_light,files,...}
└─ schema/{public,database} + .sqlx/     SQLx 编译期 SQL 校验缓存
frontend/                                ← Nx monorepo（2,323 文件，TypeScript/React）
├─ apps/artcraft/                       主应用；libs/{pagedraw,pagescene,video-editor,model-list,...}
_database/sql/artcraft_migrations/       SQLite 任务表与版本迁移
_docs/artcraft_omni_api.md               Omni API（HTTP 端点驱动生成）
NOTICE / LICENSE-MIT / LICENSE-APACHE    许可与第三方素材排除清单
```
**关键边界**：`artcraft-services`（后端服务与网站构建）在**独立仓库且无被认可的开源许可**；默认生成路径仍使用 ArtCraft 托管额度，也可自带 Midjourney/Grok/Sora/World Labs 账号或 FAL API Key。

## 四、应用场景与启发（重点）

- **适用**：已有图像/视频模型付费账号、希望减少工具切换并强化构图/分镜控制的内容创作者；需要 CLI/MCP/HTTP Omni API 批量驱动生成的自动化流水线；想研究「多供应商 API 客户端 + 统一异步任务表 + 浏览器级第三方服务适配」的工程团队。
- **不适用**：要求完全本地离线推理、强合规审计（后端不开源、仓库内有许可未覆盖素材）、追求成熟专业修图/剪辑（PhotoCraft README 明言「还不是能日常专业工作的 Photoshop 替代品」「菜单项接上命令 ≠ 行为正确」）。
- **可迁移范式 1：把 N 家异构异步服务归一成一张任务表**。`tasks` 表用 `provider + provider_job_id + queue_status_url + on_complete_*` 统一语义，新增供应商只需加一个客户端 crate 与一种 `provider` 枚举值，前端订阅逻辑不动。任何「多 LLM / 多支付 / 多渲染后端」系统都可直接照搬这张表结构。
- **可迁移范式 2：凭据跨 IPC 边界的隔离**。`persist_storyteller_cookies_task.rs` 从 Tauri HTTP 插件的 cookie jar 提取签名会话 Cookie，写入原生凭据管理器，避免 `HttpOnly + Secure` Cookie 穿越 IPC 暴露给前端 JS——这是 Electron/Tauri 类桌面应用处理登录态的教科书级边界设计（代价是启动期还得绕一个 5 秒竞态 hack）。
- **可迁移范式 3：许可证不是 README 的一句话**。`NOTICE` 逐项列出第三方素材、商标与「不在 MIT/Apache 覆盖范围内」的目录，给所有做开源分发的项目上了一课：**双许可 ≠ 仓库内每个字节都可商用**，fork 前必须按 NOTICE 清理资产；同时把「宣传口径」与「许可文本」分开取证，能避开旧稿这类事实性误判。
- **给 AI 大规模生成代码的警示**：约 3,876/5,031 次提交标注 Claude Opus 5.5 共同作者，换来「8 天 13 款应用」的速度，也换来 HN「very broken software produced by AI」与「能运行 ≠ 能用」的两极化口碑；速度红利不能替代边界条件测试与发布质量门禁。

## 五、源码深度解读（实读核心文件）

**1. 统一任务表迁移脚本（`_database/sql/artcraft_migrations/20250708000000_create_tasks_table.sql`）**

```sql
-- NB: This version needs to be bumped even if just adding or changing comments!
--  Failure to do so will cause Windows to segfault at start. (This is horrible!)
-- Migration history: tasks_v1.sqlite ... tasks_v7.sqlite
CREATE TABLE tasks (
  id TEXT NOT NULL PRIMARY KEY,
  task_status TEXT NOT NULL,       -- pending / started / complete_success / dead
  task_type TEXT NOT NULL,         -- image_generation / video_generation
  model_type TEXT,                 -- flux_1_dev / veo_2 ...
  provider TEXT,                   -- artcraft / fal / sora ...
  provider_job_id TEXT,
  prompt_token TEXT,
  frontend_caller TEXT,
  frontend_subscriber_id TEXT,
  frontend_subscriber_payload TEXT,
  queue_status_url TEXT, queue_response_url TEXT,
  on_complete_batch_token TEXT, on_complete_primary_media_file_cdn_url TEXT, ...
);
```
开头注释自曝「仅改注释也必须升迁移号，否则 Windows 启动段错误」——这是版本化 SQLite 与原生应用启动校验耦合的真实坑；`frontend_subscriber_payload` 让前端订阅者透传不透明上下文，是任务完成回调的轻量扩展点。

**2. 第三方网页服务的浏览器级仿真（`crates/api_clients/midjourney_client/src/endpoints/submit_job.rs`）**

```rust
pub struct SubmitJobArgs<'a> {
  pub request: SubmitJobRequest<'a>,
  pub cookie_header: &'a str,
  pub hostname: Option<&'a MidjourneyHostname>,
  pub browser: Option<BrowserProfile>,  // 默认 BrowserProfile::default()
}
pub enum MidjourneySubmitErrorType {
  SubscriptionRequired,           // "subscription_required" → 引导用户订阅
  Other(String),                  // 未知错误原样保留，保证 match 穷举安全
}
```
把 `sec-fetch-*` / `Referrer-Policy` / `x-csrf-protection` 等浏览器指纹伪装与 Cloudflare 错误过滤（`filter_cloudflare_errors`）下沉到 Rust 层，前端只拿干净的 `job_id`；这是「只能网页交互的第三方服务接入统一工作台」时付出的工程代价。

**3. 凭据持久化与启动竞态（`crates/desktop/artcraft/src/core/threads/main_window_thread/persist_storyteller_cookies_task.rs`）**

```rust
const AVT_COOKIE_NAME: &str = "visitor";
const SESSION_COOKIE_NAME: &str = "session";
const RACE_CONDITION_WAIT_TIME: TimeDelta = TimeDelta::milliseconds(5000);
// 注释记录：启动后数毫秒内 dump webview cookies 会死锁 → 整个 webview 空白卡死
pub async fn persist_storyteller_cookies_task(...) -> AnyhowResult<()> {
  let http = app.try_state::<Http>().ok_or_else(|| anyhow!("No HTTP plugin found"))?;
  match http.cookies_jar.store.lock() {
    Ok(cookie_jar) => sync_tauri_credentials(&cookie_jar, storyteller_credential_manager, &storyteller_cookie_url(app)?),
    Err(_) => Err(anyhow!("Failed to lock cookie jar")),
  }
}
```
5 秒竞态等待的代码已被注释掉但仍留在源码中作为事故记录；`sync_tauri_credentials` 先比对旧凭据再决定是否覆盖，避免无谓写盘。

**4. `NOTICE`：许可覆盖边界的一手证据**

明确排除任天堂游戏音效（`Golden Sun / Metroid Prime / Ocarina of Time / Super Mario RPG`）、meme 图片、第三方天空盒、Lumine VMD 动作数据、Mixamo 动画渲染 GIF，并注明「These assets will be phased out of ArtCraft over time」；品牌 Logo 属各自商标。

## 六、全网口碑（11 条外链 + 一手 Issue/PR）

- **许可变更一手 PR**：[storytold/artcraft#2043（2026-10-10，Relicense under MIT OR Apache-2.0）](https://github.com/storytold/artcraft/pull/2043) 删除 WIP fair-source `LICENSE.md`，新增 `LICENSE-MIT` / `LICENSE-APACHE` / `NOTICE`，PR 自承第三方素材「仍需另开 PR 替换或删除」且标注 `Generated with Claude Code`。
- **变更前争议存档**：[The Terminal《ArtCraft Gained 2,103 Stars in a Day. Its Licence Says Personal Use Only》](https://theterminal.space/software/artcraft-open-source-label-fair-source-license) 记录官网「open-source studio」与「仅限个人私密用途」文本自相矛盾、GitHub 标 NOASSERTION；[alishangtian 深度拆解（2026-10-08）](https://alishangtian.com/article/user-627a33da47) 亦详述旧许可与 62 模型目录。
- **变更后第三方实测**：[andrew.ooo《ArtCraft Review: The Open-Source AI IDE for Artists》](https://andrew.ooo/posts/artcraft-review-open-source-ai-ide-for-artists)（31,078⭐ 时点）结论「prompting is not directing 的最有意思答案，但开源的主要是客户端，别指望本地离线工作室」；[GitCode《ComfyUI 之外的第二选择：ArtCraft 与 ComfyUI 的创作者体验横评》](https://blog.gitcode.com/32a83d923d9d7e872e4a33f712dd24c1.html) 从源码对比任务表、Stage3D 与 Omni API，给出「80% 时间调生成参数选 ComfyUI，80% 时间做构图分镜剪辑选 ArtCraft」的判据。
- **增长与维护指标**：[StarRank](https://starrank.dev/zh/repo/storytold/artcraft) 显示 44,041⭐、7 日 +396（日均 57，较 31 天前日均 106 放缓 60%）；[stard.armanckeser.com](https://stard.armanckeser.com/repo/storytold/artcraft) 健康分 8.2/10，但 **issues closed 仅 20%（子项 2.1）**、770 未关闭 issue；[findarepo.com](https://findarepo.com/repo/storytold/artcraft) 给出「Looks organic」与 62/100 可信度，Fork/Star ≈ 15%；[altsol.tw 深度报道](https://altsol.tw/artcraft-rust-apps-what-is-artcraft) 拆解 13 款应用 / 18 万星全家桶与 Mac mini M4 实测数据；[CSDN/微信公众号整理](https://github.com/wkjw/ai-news-kb/blob/master/02-tools/2026-10-09-artcraft-open-source-adobe-clones-opus55.md) 记录 HN 49958850（179 分 / 246 评论 / flagged）、Gizmodo「卡顿但真实的 Photoshop」及 Ars Technica 的 trade dress / 专利风险提示。
- **一手 Issue 取证（10 条）**：
  - [#2952](https://github.com/storytold/artcraft/issues/2952)（2026-12-08）：年付订阅 10-14 生效但 11-14 月度额度未刷新，退出重登、重启、升级均无效，且标注「Automated message. Not a maintainer decision.」；
  - [#3222](https://github.com/storytold/artcraft/issues/3222)（2026-12-26）：应用更新后可执行文件路径进入版本目录，用户自建快捷方式全部失效，同时每次更新重建开始菜单快捷方式且无关闭选项；
  - [#2230](https://github.com/storytold/artcraft/issues/2230)（3 评论）：请求官方发布 Web 构建与一键自托管 ArtCraft 云，指出 `artcraft-services` 虽有 `build/selfhost` docker-compose，但文件同步/浏览器使用这块连接层缺失；
  - [#2125](https://github.com/storytold/artcraft/issues/2125)（28 评论）：请求 AudioCraft（对标 Audition，含 `.sesx` 导入）；[#3029](https://github.com/storytold/artcraft/issues/3029)（9 评论）Proposal: WebCraft；[#2182](https://github.com/storytold/artcraft/issues/2182)（11 评论）跨 Craft 应用共享的 Craft Libraries；
  - [#1990](https://github.com/storytold/artcraft/issues/1990)：Windows MSI 静默崩溃、无安装向导与桌面图标；[#3218](https://github.com/storytold/artcraft/issues/3218) Kling 4.5 渲染报服务暂不可用；[#3219](https://github.com/storytold/artcraft/issues/3219) 希望支持 Rust 之外的语言开发；[#3223](https://github.com/storytold/artcraft/issues/3223) 安装/未安装筛选器失效。

## 七、竞品对比 + 核心研判

| 维度 | ArtCraft | ComfyUI | Figma / FigCraft | Affinity（Canva 旗下） |
|---|---|---|---|---|
| 许可 | **MIT OR Apache-2.0**（客户端；NOTICE 排除部分素材，后端另仓无许可） | 开源引擎 + 自定义节点生态 | 闭源 SaaS / FigCraft 同双许可 | 闭源免费（AI 需 Canva 计划） |
| 心智模型 | **搭创作台**：2D/3D 场景 + 统一任务 + 时间线 | **搭流程**：节点图、采样器/ControlNet/LoRA | 界面设计与原型 | 专业桌面修图/矢量/排版 |
| 模型覆盖 | 62 模型目录 / 9 供应商客户端 crate | 开源模型为主，自定义节点无上限 | — | — |
| 成熟度 | early alpha，998 open issues，issue 关闭率约 20% | 生态成熟、插件最丰富 | Figma 协作/插件/`.fig` 保真领先 | 打磨成熟、稳定 |
| 成本 | 软件免费；生成按 ArtCraft 额度（$10–60/月）或自带 key | 免费 + 云端付费选项 | 免费 Starter / 专业席位 $16/月 | 免费但闭源 |

**核心研判**：旧稿把「Fair Source 折中策略」当作亮点，是**已被 2026-10-10 PR #2043 推翻的过时结论**——项目已转向 MIT/Apache 双许可，44k⭐ 的爆发主要来自 10 月 11 日那一周（单周 +16,697）与「13 款 Crafting Apps」全家桶联动，而非主仓库本身的工程成熟度。当前应把它定位为**「可控构图的开源客户端 + 云端生成聚合层」**：与 ComfyUI 互补而非替代（前者强在生成后编辑与导演控制权，后者强在流程可编程与插件生态）；与 Adobe/Figma 尚不构成替代（官方自承 alpha、缺插件生态、真实文件往返未经充分验证）。**三大真实风险**：① `NOTICE` 排除素材与后端 `artcraft-services` 无许可，商用/fork 前必须逐项核对；② 订阅计费与快捷方式等工程细节仍在高频出 bug（#2952 / #3222）；③ 提交历史在 2026-09-11 被 `ArtCraft Desktop (fresh start)` 重置，公开记录无法审计演进过程。适合拿来学「多供应商任务归一化 + 凭据 IPC 隔离 + 浏览器级适配」，不适宜当下取消专业软件订阅。

## 八、关键文件路径速查

| 路径 | 作用 |
|---|---|
| `README.md` / `ROADMAP.md` | 62 模型目录、Crafting Apps 矩阵与「移除托管服务依赖」目标 |
| `NOTICE` / `LICENSE-MIT` / `LICENSE-APACHE` | 双许可与第三方素材排除清单（商用前必读） |
| `_database/sql/artcraft_migrations/20250708000000_create_tasks_table.sql` | 统一异步任务表与 v1–v7 迁移史 |
| `_docs/artcraft_omni_api.md` | Omni HTTP API（`/v1/omni_api/generate/video` 等） |
| `crates/api_clients/artcraft/artcraft_api_defs/src/` | 每端点一模块强类型请求/响应 + `utoipa` schema |
| `crates/api_clients/midjourney_client/src/endpoints/submit_job.rs` | 浏览器仿真请求头、Cloudflare 错误过滤、订阅态分类 |
| `crates/desktop/artcraft/src/core/threads/main_window_thread/persist_storyteller_cookies_task.rs` | HTTP cookie jar → 原生凭据管理器同步与启动竞态记录 |
| `frontend/libs/model-list/` / `pagedraw/` / `pagescene/` / `video-editor/` | 模型注册表、2D 画布、3D 舞台（`Stage3D.tsx`）、剪辑时间线 |
| `.sqlx/` / `crates/schema/` | SQLx 编译期 SQL 校验缓存与 schema |
