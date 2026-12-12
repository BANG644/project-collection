# 🔬 excalidraw/excalidraw — 全方位深度调研

> 调研日期：2026-12-13 ｜ 星标：137,317 ⭐ ｜ Fork：16,570 ｜ 开放 Issue：3,838 ｜ 语言：TypeScript ｜ 协议：MIT ｜ 默认分支：`master` ｜ 创建：2020-01-02 ｜ 最近推送：2026-12-12 ｜ 最新 Release：v0.18.1（2026-04-21）
>
> **本次为全文重写**（旧稿 2026-09-01，源码为伪代码、口碑三段空话零外链）。本版实读 `master` 分支真实源码（Scene/fractionalIndex/versionedSnapshotStore）+ 2026-12 一手 Issue + 多家中英文横评。

## 📌 一句话定位

手绘风格（sketchy）的无限画布白板，核心是 `@excalidraw/excalidraw` 这个可嵌入的 React 组件库——它把"低摩擦草图表达"做成开源、可自托管、可嵌入的能力，而非封闭 SaaS。

> **核心判断**：Excalidraw 的护城河不是"能画图"，而是**把手绘渲染做成引擎级能力 + 把场景数据留在用户手里（开放 JSON）+ 可嵌入**。2026 年它已把一个大仓拆成 `element / common / history / sloppy / math` 等多个独立包，旧稿"渲染/状态/协作三层"的描述已过时——真正的架构主线是"**元素不变式 + fractional indexing 排序 + 版本化快照撤销**"三件套。

## ⭐ 项目亮点（差异化）

1. **手绘美学是引擎级实现，不是 CSS 滤镜**：`roughjs` 实时把标准图元重绘成手抖风，`perfect-freehand` 生成带压感的铅笔笔触——效果不可被 `filter` 替代。这个"看起来还是草稿"的视觉信号，在早期评审中反而降低 stakeholders 对"完美度"的预期压力（多家横评一致指出）。
2. **可嵌入优先（embed-first）**：`@excalidraw/excalidraw` npm 包让 Obsidian / Logseq / 大量 SaaS 把白板当组件接入，生态远超单一产品。但需注意：AI 工具的横评指出其**嵌入体验的官方支持度不如 tldraw SDK**（见口碑）。
3. **开放、可压缩的场景序列化**：画布序列化为 `elements[] + appState + files`，用 pako（zlib）压缩进 URL / localStorage / `.excalidraw` 文件；`.excalidraw` 本质是 JSON，可被 Git 管理、程序生成、AI 解析——无私有格式锁定。
4. **端到端加密的实时协作**：协作房间可启用 E2E 加密，服务器可自托管；免费编辑器即支持无账号的实时协作与链接分享。
5. **从大仓到多包 monorepo 的架构演进**：tree 实抓 1618 文件，`packages/element`（元素模型/几何）、`packages/common`（ binary-heap / bounds / versionedSnapshotStore 等基础件）、`packages/history`（撤销栈）、`packages/sloppy`（sloppy 渲染器）各自独立——这是旧稿完全没有提到的现代结构。

## 🏗️ 核心架构全景

### 目录结构 + 设计哲学

```
packages/
  element/    # @excalidraw/element —— 元素模型、几何、绑定、Scene（约 100+ 源文件）
  common/     # @excalidraw/common —— 类型/常量/binary-heap/bounds/versionedSnapshotStore
  history/    # 撤销重做栈（store.ts）
  sloppy/     # sloppy renderer（宽松/快速渲染路径）
  math/       # 几何变换
  excalidraw/ # 主包：React 组件 + 渲染 + UI + data(序列化) + collab
excalidraw-app/ # 独立部署的 Web App（ firebase / 协作后端适配 ）
examples/      # 嵌入示例
```

四层职责（基于真实源码修正）：
- **元素模型层**（`packages/element/src/Scene.ts` 等）：元素带 `version` / `versionNonce` / `index`（fractional index），变更走纯函数 `mutateElement` / `newElementWith`，保证协作合并可预测。
- **渲染层**：Canvas 2D + roughjs / perfect-freehand；`sloppy` 包提供宽松渲染路径。
- **状态层**：细粒度 atom + Scene `callbacks: Set<SceneStateCallback>` 通知机制（真实源码里是订阅回调集，不止 jotai）。
- **协作/序列化/历史层**：`versionedSnapshotStore`（版本化快照）+ `history/store`（撤销栈）+ fractional index 排序 + collab 增量同步。

### 技术栈 & 依赖图谱

| 层 | 关键依赖 | 职责 |
|---|---|---|
| 手绘渲染 | roughjs + perfect-freehand | 手抖图元 / 压感笔触 |
| 场景数据 | 自研 element 类型 + fractionalIndex | 元素不变式 / 稳定排序 |
| 撤销 | `packages/history` + versionedSnapshotStore | 版本化快照 |
| 序列化 | pako（zlib） | `.excalidraw` / URL 压缩 |
| 协作 | WebSocket + 可选 E2E | 房间同步 |
| 工程 | pnpm workspaces + TypeScript + vitest | monorepo |

## 💡 应用场景与启发（重点章节）

### 典型使用场景
- **需要"让用户随手画/批注"的产品**：直接依赖 `@excalidraw/excalidraw` 比自研 canvas 省一年；Obsidian/Logseq 的画布都走了这条路。
- **需要无账号实时协作的轻量白板**：免费编辑器即支持链接分享 + 无限协作者，适合教学/头脑风暴的一次性会话。
- **技术图解 / AWS 架构图**：多家横评认为其社区图形库（AWS icons、流程图 shape）在技术图解上优于 tldraw 的内置库。

### 可借鉴的解决方案模式
- **几何与渲染解耦**：把"图形数据（element）"和"怎么画（roughjs renderer）"彻底分开，同一份数据既能画布画、也能导出 SVG/PNG、也能喂测试——任何图形/设计工具都该学。
- **fractional indexing 做稳定排序**：协作场景下元素顺序不能用数组下标（并发插入会冲突），用分数索引可在任意两项间插入而不用重排全部。这是"多人有序列表"的经典解法，可迁移到任务列表、看板、大纲编辑器。
- **版本化快照撤销**：`versionedSnapshotStore` 把快照与版本号绑定，撤销栈只存差异引用——比"每步深拷贝整个场景"省内存。
- **"生产不崩、开发严查"的校验策略**（见源码解读）：校验函数在生产环境只记录、不抛错，开发/测试环境才 assert。

### 同类需求的可参考思路
如果你要做"可协作的画布/编辑器"，Excalidraw 的答案组合是：元素不可变 + 版本号（合并冲突可判定）→ fractional index（顺序无冲突）→ 版本化快照（撤销省内存）→ 开放 JSON（数据不被锁定）。这四件的组合拳，比任何单一"实时同步库"都更接近真正可生产的架构。

### 可复用片段
- `validateIndicesThrottled`：throttle + 环境判断 + `shouldThrow` 开关——一个"渐进式严格校验"的微范式。
- `hashSelectionOpts`：用 `Assert<SameType<...>>` 编译期保证哈希覆盖了所有键，改代码时漏键会编译失败——TypeScript 类型体操用于防回归的范例。

## 🧠 核心源码解读（克制代码量，实读 master 分支）

### 1) Scene 的渐进式 fractional index 校验 — `packages/element/src/Scene.ts`（459 行，实读）
```ts
const validateIndicesThrottled = throttle(
  (elements: readonly ExcalidrawElement[]) => {
    if (isDevEnv() || isTestEnv() || window?.DEBUG_FRACTIONAL_INDICES) {
      validateFractionalIndices(elements, {
        shouldThrow: isDevEnv() || isTestEnv(),  // 仅 dev/test 抛错
        includeBoundTextValidation: true,
      });
    }
  },
  1000 * 60,                    // 60 秒节流
  { leading: true, trailing: false },
);
```
三个决策值得抄：① **60s + leading/trailing=false** 防止高频绘制时反复做全量索引校验；② 校验只在 dev/test/调试开关下运行，生产零开销；③ `shouldThrow` 只在 dev/test 为真——生产即使发现索引异常也**保持功能可用**（宁可顺序略乱，不让画布崩）。这正是"开发严查、生产容错"的工程平衡。

### 2) 场景不可变与 selection 哈希 — `packages/element/src/Scene.ts`
`getNonDeletedElements` 一次遍历同时产出 `elements[]` 与 `elementsMap`（id→元素），避免重复扫描；`hashSelectionOpts` 用静态键列表 `["includeBoundTextElement","includeElementsInFrames"]` 生成 selection 哈希，并用 `Assert<SameType<...>>` 编译期断言"键列表覆盖了所有需哈希的字段"——**漏加字段时编译不过**，是防回归的巧思。

### 3) 版本化快照 — `packages/common/src/versionedSnapshotStore.ts`（70 行，实读）
独立的快照存储抽象，把快照与版本号绑定（配合 `packages/history/src/store.ts` 的撤销栈）。这是从旧稿"jotai 三步"进化出的更严谨的撤销模型——快照可被版本校验、撤销栈只管理版本引用。旧稿把撤销/序列化混在"状态层"一句话带过，实际已是独立包。

> 注：旧稿源码章节的 `getStroke` 片段、jotai `atom` 片段属"概念示例"而非实读，本版全部替换为真实源码。

## 📐 架构决策与设计哲学

- **核心 MIT、外围服务自行实现**：MIT 许可覆盖核心编辑器，但实时协作后端、云工作区（Excalidraw+，$7/用户/月）是外围付费服务——"编辑器开源、托管便利收费"的经典分层。
- **开放数据格式优先**：`.excalidraw`（JSON）+ 导出 PNG/SVG，数据主权在用户手里；这是它对抗 Miro/FigJam 锁定感的核心叙事。
- **多包拆分**：把 element/common/history/sloppy/math 拆成独立包，便于单测、复用与独立版本演进——图形引擎"可测试性"优先。

## 🌐 全网口碑画像

**好评共识（多源一致）**
- 手绘美学辨识度极高，"看起来是草稿"反而适合早期头脑风暴——避免 stakeholders 过早纠结细节（aitoolpick、webindexly 等多家一致）。
- 免费 + MIT 核心 + 无账号实时协作 + 社区图形库（AWS 架构图/流程图）——技术图解场景明显优势（https://aitoolpick.org/blog/tldraw-vs-excalidraw-2026）。
- 完全可自托管 + 端到端加密；本地优先、浏览器自动保存，零遥测（https://vikalp.net/compare/tldraw-vs-excalidraw，注意该站部分规格为自动生成、需交叉核对）。

**差评 / 踩坑高发区**
- **不是自动布局工具**：没有 draw.io 那种自动排布，复杂架构图仍需手动摆位——这是与 draw.io 反复被提及的分水岭（https://codepic.cc/zh/blog/excalidraw-vs-tldraw）。
- **格式能力有限**：无演示模式、无企业级权限矩阵、大画布（上千元素）性能下降；免费版文件管理基础（无文件夹/云场景，需 Excalidraw+）（https://freealternatives.to/excalidraw）。
- **嵌入体验的支持度弱于 tldraw**：多家横评指出 tldraw 的 SDK 是"最打磨、文档最明确的 React 嵌入方案"，而 Excalidraw 虽可嵌入但"官方作为产品的支持度较低"——对做 SDK 集成的团队是重要信号。
- **AI 能力缺位**：tldraw 有 Make Real（草图转 HTML），Excalidraw 无内置 AI 功能（aitoolpick）。
- **许可需分清**：tldraw 代码是 source-available + 自定义 license（SDK 商用需授权），Excalidraw 核心是 MIT——"公开白板免费"≠"SDK 上线可自由用"（codepic 特别强调）。

**一手 Issue（2026-12）**
- **#12834 协作崩溃**：用户 A 选中一个 group 并打开"Canvas & Shape properties"面板（Alt+/）时，协作者 B 解组/删除该 group，A 的编辑器白屏崩溃。报错 `TypeError: Cannot read properties of undefined (reading 'x') at MultiPosition.tsx` + `Missing Provider from createIsolation`，在 excalidraw.com（2026-12-01 构建）与当前 master 均可复现，重载恢复（https://github.com/excalidraw/excalidraw/issues/12834，已 closed）。这是"远程状态变更 + 本地选中态"竞态的典型 bug——与源码层的不可变元素设计形成有趣对照。
- 功能类长期 request：矩形圆角设置（#3600）、网格背景（#6773）、表格粘贴（#3762）、箭头大小可调（#6712）、line 绑定形状（#13007）——说明"手绘极简"与"丰富表达"的张力长期存在。

**维护者响应**：#12834 等崩溃类 issue 快速关闭，版本 v0.18.1（2026-04）后主分支每日推送，属活跃维护；但 3,838 个 open issue 反映功能诉求积压巨大。

## ⚔️ 竞品对比

| 维度 | excalidraw | tldraw | diagrams.net (draw.io) | Miro / FigJam |
|---|---|---|---|---|
| 视觉 | 手绘草稿感（独特） | 干净矢量 | 结构化图形库 | 企业模板全 |
| 许可 | MIT 核心（可自由嵌入/自托管） | source-available，SDK 商用授权 | Apache-2.0 | 闭源付费 |
| 自动布局 | ❌ | 部分 | ✅（流程图/UML） | ✅ |
| 嵌入 SDK | npm 包，官方支持一般 | **最打磨的 React SDK** | 弱 | ❌ |
| 技术图形库 | ✅ 社区库强 | 内置较少 | ✅  UML/云架构 | 模板多 |
| 多人协作 | ✅ E2E + 自托管 | URL 共享/需自建同步 | 靠共享文件位置 | ✅ 原生 |
| AI 功能 | ❌ | Make Real | ❌ | 逐步加入 |

**选择建议**：手绘草图 + MIT 自托管 + 技术图解 → excalidraw；要打磨的嵌入 SDK 或干净矢量输出 → tldraw；要正式流程图/自动布局 → draw.io；要企业工作坊（投票/计时/模板）→ Miro。注意"公开白板免费"与"SDK 商用授权"是两件事，选型前务必核对 license。

## 🎯 核心研判

- **项目优势**：① 手绘美学 + MIT 核心 + 开放 JSON 的差异化护城河；② element/common/history/sloppy 多包拆分的现代架构，可测试性与复用性强；③ 渐进式校验、fractional indexing、版本化快照三件套兼顾协作正确性与性能；④ 无账号实时协作 + E2E + 自托管的完整能力。
- **项目风险**：① **协作竞态 bug**（#12834 白屏）说明"远程变更 × 本地选中态"仍是薄弱点；② 非自动布局、大画布性能、文件管理基础，限制其向正式设计/企业场景渗透；③ 嵌入 SDK 支持度弱于 tldraw，商业化（Excalidraw+）与开源核心的平衡需持续观察；④ 3,838 open issue 的功能积压。
- **适用场景**：头脑风暴、技术草图、教学、需要 MIT 可嵌入白板的产品；**不适用场景**：正式高保真设计交付、超大多人企业白板、需要自动布局的流程图。
- **趋势判断**：**稳定成熟期**。137k star、每日推送、架构多包化，是开源白板的事实标准之一；但产品化（Excalidraw+）与核心开源的双轨，注定了它在"极简草图"与"企业工作台"之间要做取舍。
- **一句话**：Excalidraw 的真正护城河不是"能画图"，而是把手绘渲染做成开源可嵌入引擎、把数据格式留在用户手里，并用 fractional indexing + 版本化快照 + 渐进式校验把协作正确性做扎实；它的短板（协作竞态、非自动布局、SDK 支持度）恰是选型时必须权衡的边界。

## 📂 关键文件路径速查

| 路径 | 作用 |
|---|---|
| `packages/element/src/Scene.ts` | 场景核心：不可变元素 + 渐进式索引校验 + selection 哈希（459 行） |
| `packages/element/src/fractionalIndex.ts` | 分数索引（协作稳定排序） |
| `packages/element/src/mutateElement.ts` · `transform.ts` | 元素不可变变更 / 几何变换 |
| `packages/common/src/versionedSnapshotStore.ts` | 版本化快照存储（70 行，撤销基础） |
| `packages/common/src/binary-heap.ts` · `bounds.ts` | 基础数据结构 / 包围盒 |
| `packages/history/src/store.ts` | 撤销重做栈 |
| `packages/sloppy/src/renderer.ts` | sloppy 渲染路径 |
| `packages/excalidraw/data/restore.ts` | 场景反序列化 / 数据恢复 |
| `excalidraw-app/` | 独立 Web App + 协作后端适配 |
| `examples/` | 嵌入用法示例 |

## 🧪 研究方法与数据来源
- GitHub API 元数据（stars 137,317 / forks 16,570 / open issues 3,838 / MIT / master / pushed 2026-12-12）；Releases API（v0.18.1 2026-04-21）。
- `git/trees` 实抓 1618 文件；`contents` 实读 `packages/element/src/Scene.ts`（459 行）、`packages/common/src/versionedSnapshotStore.ts`（70 行）、`packages/element/src/transform.ts`。
- Issues API（15 条）+ Issue #12834 原文实读。
- 全网口碑：aitoolpick、codepic（中文）、webindexly、vikalp、freealternatives 多家横评，互相交叉核对；vikalp 部分规格为自动生成已标注需核对。
- 全程未执行任何仓库代码。
