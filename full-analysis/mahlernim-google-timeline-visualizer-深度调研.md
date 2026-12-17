# mahlernim/google-timeline-visualizer 深度调研

> 调研日期：2026-12-18 ｜ 调研方式：contents API 实读 main 分支真实源码 + issues/releases API + 多源口碑交叉核验
> 星标：3,081 ⭐（旧稿 2,154）｜ Forks：416 ｜ 语言：Kotlin（Android）+ Python（桌面）｜ 协议：MIT ｜ 当前版本 v3.1.3（2026-12-13）
> 定位：把 Google Timeline 导出变成可分享的本地旅行动画视频，并内置 Travel Journal 持久化已解析行程，对抗 Google「详情只留 3 个月」的数据消失

> **本次为全文重写（修旧账）**：旧稿（2026-08-22）源码章节三处均为「简化骨架」伪代码、口碑写「数据不可用…未编造」且 0 外链。本版以实读源码替换，并补上旧稿完全遗漏的核心主线——`journal/`（本地行程库）、`trips/`（出行检测）、`presets/`、`update/` 自更新机制。

## 1. 项目定位（一句话）

一个**本地优先的 Google 位置历史二次创作工具**：导入你自己的 `Timeline.json`，在设备上渲染出带相机运动的 MP4 旅行动画（Android App / iPhone Safari PWA / 桌面 Python 三端），同时把解析出的行程沉淀进本地 Travel Journal——因为 Google 已把 Timeline 详情的默认自动删除期缩短到 3 个月、并把存储迁到设备端，这个 Journal 实质是「用户自己的位置记忆备份层」。

## 2. 项目亮点（差异化）

1. **从「视频生成器」升级为「位置记忆持久化层」**：v3 引入 `journal/` 数据库 + import/route/reminder 三套子系统，导入新导出时会把历史行程累积保存，`JournalFreshnessPolicy` 在 14/24/29/30 天分档提醒用户「详情即将过期、快重新导出」——这是旧稿完全没提的核心叙事。
2. **保守到近乎偏执的离群点过滤**：`LocationOutlierFilter` 只删除同时满足「≤3 点窗口 + 进出跳≥500km + 重连≤200km + 速度>1300km/h + 时窗≤12h」的孤立往返坐标，原始 JSON 永不改动。
3. **本地行程检测（TripDetector）**：0.5° 网格投票找「家」、离家≥120km 判定出行、≥250km + 前后夹逼判 STRONG 置信、stride 采样把任意大文件压到 1 万点以内，结果用 SHA-256 前 8 字节做稳定 ID 以支持增量去重。
4. **跨三年的持续发布纪律**：单维护者自 2026-05 起连发 80+ 版（v2.2.0→v3.1.3），APK 与 Google Play 双渠道 + `update.json` 清单 + `.sha256` 校验和供客户端自更新。
5. **隐私叙事可被代码核验**：Timeline JSON 不出设备，唯一网络请求是地图瓦片（会向 CARTO 暴露「查看区域」），SVG/矢量底图缓存 `VectorMapCache` 进一步减少外联。

## 3. 核心架构

Android 主工程 `app/src/main/java/dev/mahlernim/timelinevisualizer/` 已由旧稿的 6 层扩到 **10 个包**：

- **data/** — `TimelineParser`（多格式解析）、`RawSignalProcessor`、`LocationOutlierFilter`（离群过滤）、`TileRepository`、`VectorMapCache`、`CartoAuthentication`、`TimelineCache`/`TimelineSourceStore`。
- **model/** — `TimelineModels`、`TitleTemplate`（`{year}`/`{name}`）、`VideoDuration`（10–300s）。
- **render/** — `TimelineAnimation`、`TimelinePainter`、`CameraSettings`、`JourneyTiming`、`VectorBasemapRenderer`、`DurationRecommendation`、`DistanceUnit`。
- **export/** — `VideoExportService`、`Mp4Exporter`、`MapTilePreparer`、`VideoEncoderSupport`、`ExportEtaEstimator`、`VideoExportFailure`、`VideoExportRequest/State/ViewModel`。
- **journal/**（新主线）— Room 数据库 `JournalDatabase`/`JournalDao`/`JournalEntities` + `JournalRepository`，`importer/`（导入协调 + Timeline 适配），`route/`（`JournalRouteService` 路线融合，41KB），`reminder/`（新鲜度策略 + 通知 + Worker），`onboarding/`。
- **trips/**（新主线）— `TripDetector`、`TripProject`、`TripsStore`、`TripCoverage`、`RecapPeriodRules`、`OfflineDestinationNameResolver`。
- **presets/** / **update/** / **ui/** / **videos/** — 视频预设、`update.json` 自更新分发（`DistributionUpdateManager` 有 play/github/journalLab 三 flavor）、设置 UI、生成视频库。

桌面端 `visualizer.py` 与 Android/网页共享同一套解析、相机与隐私行为。`app/src/{github,play,journalLab}/` 三套 sourceSet 对应三种分发渠道。

## 4. 应用场景与启发（重点章节）

- **对抗「云数据消失」的个人档案**：Google 2023-12 起把 Timeline 迁到设备端、新用户默认自动删除从 18 个月缩到 3 个月；本项目把每次导出的行程增量沉淀到本地 Journal，是「平台只留短期、用户自己留长期」的典型应对范式。
- **隐私敏感数据可视化的合规模板**：敏感文件不出设备、网络请求最小化且透明告知、过滤算法可单测（`androidTest` 有 `LargeTimelineImportDeviceTest`/`VideoFormatDeviceTest`/`JournalDatabaseMigrationTest`）——可直接复用到医疗/财务轨迹类工具。
- **给同类需求的解决思路**：
  - **「导出即备份」设计**：不要只把用户导入当作一次性渲染输入，而是解析后持久化成结构化库（这里用 Room），后续导出做增量融合（`JournalRouteService.fuseAcrossFiles`），igest 越用越完整。
  - **用确定性算法代替显式配置**：TripDetector 不让你手填「家在哪」，而是用 0.5° 网格投票推断；这种「零配置但可解释」的做法适合面向非技术用户的个人工具。
  - **稳定性优先于花哨**：离群过滤的六个硬阈值、动画的 `coerceIn(0f,1f)` 与溢出安全的 `incrementSafely`（`value == Long.MAX_VALUE` 时不再加）体现的是「长期运行不崩」的工程取向，比功能数量更值得借鉴。

## 5. 源码深度解读（真实源码，克制代码量）

### 1. 行程检测 `trips/TripDetector.kt`（真实实现）

家 = 所有「每日中心点」在 0.5° 网格里出现最多的格子；连续离家日按 ≤2 天间隔聚类成一次出行。

```kotlin
private const val AWAY_DISTANCE_KM = 120.0
private const val STRONG_DISTANCE_KM = 250.0
private const val MAX_DETECTION_POINTS = 10_000
val stride = ((relevantPointCount + MAX_DETECTION_POINTS - 1) / MAX_DETECTION_POINTS).coerceAtLeast(1)
// 家：round(lat*2)/2 网格投票
val homeCell = days.values.groupingBy {
    Cell(round(it.latitude * 2.0) / 2.0, round(it.longitude * 2.0) / 2.0)
}.eachCount().maxByOrNull { it.value }?.key ?: return emptyList()
// 前后都非离家日(bracketed) 且最远 >=250km → STRONG
val confidence = if (bracketed && maxDistance >= STRONG_DISTANCE_KM)
    SuggestionConfidence.STRONG else SuggestionConfidence.POSSIBLE
```

`stableId()` 取 `${start}|${end}|纬度.2f|经度.2f` 的 SHA-256 前 8 字节——用日期+目的地坐标而非原始点数做身份，保证同一趟行程多次导出仍是同一个 id。

### 2. 数据新鲜度 `journal/reminder/JournalFreshnessPolicy.kt`（真实实现）

六态机 + 静默提醒时间，直接对应「Google 详情 30 天窗口」：

```kotlin
const val GENTLE_DAY = 14L
const val FIRST_REMINDER_DAY = 24L
const val FINAL_REMINDER_DAY = 29L
const val OBSERVED_WINDOW_LAST_DAY = 30L
val QUIET_REMINDER_TIME: LocalTime = LocalTime.of(10, 0)
val state = when {
    ageDays < GENTLE_DAY -> CURRENT
    ageDays < 21L -> GENTLE
    ageDays < 27L -> UPDATE_DUE
    ageDays <= OBSERVED_WINDOW_LAST_DAY -> AT_RISK
    else -> OVERDUE
}
```

`reminderTargetEpochMillis()` 把提醒锚定到「导出日 + N 天的 10:00」，而非「上次打开 App」，避免用户拖到过期才收到提醒。

### 3. 离群点过滤 `data/LocationOutlierFilter.kt`（真实实现）

只删除「快速飞出又快速飞回、且整簇挤在 200km 内」的可疑往返，六个常量缺一不可：

```kotlin
private const val MAX_OUTLIER_RUN_POINTS = 3        // 最多连续 3 点
private const val MIN_OUTLIER_HOP_KM = 500.0        // 进出跳各≥500km
private const val MAX_REJOIN_DISTANCE_KM = 200.0    // 前后锚点重连≤200km
private const val MAX_OUTLIER_CLUSTER_SPAN_KM = 200.0
private const val MAX_PLAUSIBLE_SPEED_KMH = 1_300.0 // 超过此速度才判可疑
private val MAX_EXCURSION_DURATION = Duration.ofHours(12)
```

配合 `TimelineAnimation.frameAtElapsedSeconds()` 把 1.5s 片尾从行程时长中切出、用 `coerceIn(0f,1f)` 防止进度越界，构成完整渲染时序。

## 6. 社区口碑

- **爆红有明确事件锚点**：2026-08-19/20 发布 v2.2.0（新增 9 语言选择器 + 格式预设）后登上 GitHub Trending；remio.ai 中英双文复盘指出「真正的竞争不是与另一款旅行视频 App，而是本地可检视处理 vs 把私密位置档案交给托管服务」，并强调 APK 直分发、外部瓦片、复杂导出格式让「隐私优势」不能被简单宣称（[remio.ai 中文复盘](https://www.remio.ai/zh/post/google-mahlernim-timeline-visualizer-goes-viral-but-local-privacy-still-requi-zh)）。
- **数据现实被反复引用**：CSDN 技术解读与 remio 都点明 Google 2024 年底把 Timeline 迁到设备端、Web 可视化下线、新用户默认自动删除缩到 3 个月——直接解释了本项目 Journal + 过期提醒的产品逻辑（[CSDN 解读](https://blog.csdn.net/design1985/article/details/163936538)）。
- **生态横评定位**：mygit.top 记录单维护者三个多月连发 81 版、Star 3,077/Fork 417、APK+Play 双渠道 + `update.json` 自更新；同类 Dawarich 主打交互地图/热力图（可处理 15 年 63 万点），本项目差异化在「可分享视频 + Journal 持久化」（[mygit.top](https://mygit.top/repository/1117327913)）。
- **注意事项（负向）**：Google Play 上架仍有国家/设备限制；iPhone 端要求 Safari 16.4+ 且标签页必须保持开启；大圆插值是「演示用平滑」而非真实 GPS 记录，remio 明确提醒观看者不要把生成路径当精确轨迹。

## 7. 竞品对比 + 核心研判

| 维度 | google-timeline-visualizer | Dawarich | Google 原生 Timeline 回放 | 托管型行程视频服务 |
|------|---------------------------|----------|--------------------------|-------------------|
| 数据处理 | 本地，JSON 不出设备 | 本地/自托管 | Google 云/设备端 | 上传到服务器 |
| 行程持久化 | ✅ Journal + 过期提醒 | ✅ 自托管数据库 | ⚠️ 默认 3 个月自动删 | 取决于服务方 |
| 输出形态 | MP4 动画 + 月/年回顾 | 交互地图/热力图/活动分析 | 仅地图回放 | 视频/相册 |
| 出行检测 | ✅ TripDetector 本地推断 | 部分 | ❌ | 少见 |
| 开源/协议 | ✅ MIT | ✅ | ❌ 闭源 | ❌ |

**核心研判**：
- **优势**：踩准「Google 降低桌面可达性 + 缩短保留期」的痛点窗口，从单一视频工具进化为「个人位置记忆层」，Journal + 提醒机制形成留存闭环；算法全本地可核验，MIT 许可易复用。
- **风险**：① 强依赖 Google 导出格式，Google 再改结构即可能 break（已用多格式兼容缓解）；② 单维护者 bus factor=1；③ 「隐私优势」被外部瓦片请求与 APK 侧载削弱，需诚实披露。
- **趋势**：本地优先（local-first）+ 平台数据过期对抗是长期赛道；Journal 方向若补齐「轨迹编辑/配乐/字幕模板」会更接近消费级产品。
- **启发**：任何「用户从大厂导出个人数据」的工具，都应把「导入即沉淀、过期有提醒、身份可去重」三件事做进架构——这是从一次性玩具变成长期工具的临界点。

## 8. 关键文件路径速查

- `app/src/main/java/dev/mahlernim/timelinevisualizer/data/` — `TimelineParser.kt`、`LocationOutlierFilter.kt`、`RawSignalProcessor.kt`、`TileRepository.kt`、`VectorMapCache.kt`、`CartoAuthentication.kt`、`TimelineCache.kt`
- `app/src/main/java/.../journal/` — `JournalDatabase.kt`/`JournalDao.kt`/`JournalEntities.kt`/`JournalRepository.kt`；`importer/`（导入协调）、`route/JournalRouteService.kt`（41KB，路线融合）、`reminder/JournalFreshnessPolicy.kt`（新鲜度分档）、`onboarding/`
- `app/src/main/java/.../trips/` — `TripDetector.kt`、`TripProject.kt`、`TripsStore.kt`、`TripCoverage.kt`、`RecapPeriodRules.kt`、`OfflineDestinationNameResolver.kt`
- `app/src/main/java/.../render/` — `TimelineAnimation.kt`、`TimelinePainter.kt`、`CameraSettings.kt`、`JourneyTiming.kt`、`VectorBasemapRenderer.kt`
- `app/src/main/java/.../export/` — `VideoExportService.kt`、`Mp4Exporter.kt`、`MapTilePreparer.kt`、`VideoEncoderSupport.kt`、`ExportEtaEstimator.kt`
- `app/src/main/java/.../presets/` — `PresetRepository.kt`、`VideoPreset.kt`；`update/` — `UpdatePromptPolicy.kt`、`UpdateCheckResult.kt`、`AvailableAppUpdate.kt`
- `app/src/{github,play,journalLab}/.../update/DistributionUpdateManager.kt` — 三分发渠道自更新
- `app/src/androidTest/java/.../` — `LargeTimelineImportDeviceTest.kt`、`VideoFormatDeviceTest.kt`、`JournalDatabaseMigrationTest.kt`
- `visualizer.py` + `requirements.txt` — 桌面 Python 入口
