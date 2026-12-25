# alchaincyf/huashu-design 深度调研

> 调研/重写日期：2026-12-26 ｜ 数据核验：GitHub API + 实读 6 个核心脚本/策略文件 + 一手 Issue + 第三方多轮实测
> 许可证：**MIT**（2026-05-14 起取消企业商用授权限制）｜ 形态：HTML-native Agent Skill（Claude Code / Codex / Cursor / WorkBuddy 等）
>
> **重写说明**：旧稿（2026-10-27）停留在 26,656⭐、84 种风格、最近推送 2026-10-23，源码解读只摘 `SKILL.md` 里的三方向门与 Gate 表（未读 `scripts/` 任何实现），口碑 0 条外链且写明「主观评价数据不可用：精确用户满意度无第三方评测」。本版核验当前 **32,837⭐ / v4.1.0 / 92 风格 / 497 文件 / 2026-12-25 仍有推送**，实读 `design_lint.py`（48.7KB）、`learn.py`、`design-gate-hook.sh`、`SECURITY.md`、`SKILL.md`、`marketplace.json`，补 8 条第三方实测与 10 条一手 Issue。

## 一、项目全景

| 项 | 值（2026-12-26 实测） |
|---|---|
| 仓库 | `alchaincyf/huashu-design`（`master`，创建 2026-04-19，最后推送 **2026-12-25**） |
| 星标 / Fork / Open Issues | **32,837 ⭐ / 3,385 / 1**（旧稿 26,656 ⭐）；MIT；497 文件 |
| 版本 | `SKILL.md metadata.version = 4.1.0`，最新 tag `v4.1.0` |
| 风格库 | **92 种** / 6 分区（web 20、ppt 20、info 20、app 12、east 12、xhs 8）+ 7 张样张总览图 |
| 作者 | 花叔（`alchaincyf`）；自述逆向 Anthropic Claude Design 思路并加入自有设计探索，自称"80 分的 skill，不是 100 分的产品" |

**一句话**：一套把**设计品味与验收标准工程化为可审计控制面**的 Agent Skill——用三方向门、外观账本、可测量体检与 Gate 文件，约束 Agent 产出网页 / App 原型 / 可编辑 PPTX / 动画 / 信息图 / 小红书图文 / App Store 物料。

## 二、项目亮点（差异化）

1. **把"AI 味"从形容词编译成可执行判据**：`design_lint.py` 用 OKLab/LCH 色板距离、32×20 版式向量相关性、对比度/字号/裂图/空洞红灯，以及一长串"模板装饰"清单，把 Claude 的默认审美（暖奶油底、高反差衬线标题、陶土色点缀、斜体强调词、等宽小标签、胶囊按钮、01/02/03 编号）变成机器可检的黄灯。
2. **三方向门 + Gate 文件物化**：任何新视觉任务先出三个骨架/气质不同的真实初稿供选，指定风格或品牌也不豁免；`direction-approved.md`、`brand-spec.md`、`导演稿.md` 不在即视为环节未做，≥45s 长片渲染由 PreToolUse hook 硬拦（exit 2），`SKIP_DESIGN_GATE=1` 留可审计逃生门。
3. **外观账本 + 两层经验记忆**：`~/.huashu-design/ledger.jsonl` 记录已交付作品的"外观指纹"避免连着几次同一张脸；`learn.py` 将用户品味分 `preference / observed / verified / superseded` 四类，本机私有经验永不随 skill 分发。
4. **安全与数据流完全声明（SECURITY.md）**：穷举每个网络目标、凭据触点、子进程与删除行为；核心渲染链 100% 本地零网络零密钥，云端脚本隔离在 `scripts/cloud/` 并需 `--yes` / `HUASHU_CLOUD_OK=1` 同意门；背景音乐下载校验 SHA-256，TTS 主机名白名单。
5. **坦诚承认模型依赖并给出弱模型护栏**：v3.3.0 起提供"稳健轨道"（样张起步、逐屏草拟、polish 循环拦截占位符缩略图），直接回应"我的模型跑不出演示效果"。

## 三、核心架构

```
SKILL.md (YAML frontmatter + 7 条窄桥 + allowed-tools 仅限 hd.py / polish.py)
  ├─ references/ (40+ 手册：modules/{web,deck,infographic,app-prototype,motion,
  │    xiaohongshu,appstore,miniprogram}、design-styles、brand-asset-protocol、
  │    materials、directions、polish-loop、SECURITY 等，渐进披露)
  ├─ scripts/ (40+ 可执行工具)
  │   ├─ 门禁/体检：design-gate-hook.sh、design_lint.py、polish.py
  │   ├─ 记忆/路由：learn.py、hd.py、style.py、capabilities.py、ref_board.py
  │   └─ 渲染导出：render-video*.js、html2pptx.js、pptx_from_rendered.py、export_deck_*.mjs
  ├─ assets/ (92 风格样张、jsx 设备框、pptx_kit.py、BGM/SFX)
  └─ .claude-plugin/{plugin.json,marketplace.json}  ← 插件分发入口
```

## 四、应用场景与启发（重点）

- **适用**：立项前原型对齐、路演/汇报 PPT 初稿、自媒体图文封面与信息图、App Store 上架物料、宣传动效短片、设计稿审美评审。不适合生产级 Web App/需后端系统、3D 建模与照片级渲染、Framer Motion 级复杂物理动画、5 页以上品牌 VI 手册、图层级拖入 Keynote/Figma 逐元素编辑。
- **最强可迁移范式：把"主观要求"做成不可绕过的机器不变量**。三方向门 → `direction-approved.md` → PreToolUse hook exit 2 → 外观账本指纹比对 → polish 循环逐屏看真实截图，整条链路把"AI 内容需可控/可复核"从口号变成可审计检查点。任何报告/PPT/UI/营销素材自动生成系统都可照搬这套控制面：
  - **Gate 文件 = 流程物化**（文件不在即环节未做，弱模型也绕不过）；
  - **外观账本 = 跨项目去重**（用数值指纹而非文字记忆防"每张都长一个样"）；
  - **体检只量事实**（裂图、字号、对比度、空洞），把审美争论先降级为可修复的硬错误。
- **给 Agent Skill 工程化的三点警示**：① 效果上限由运行它的底层模型决定，演示必须标注模型，否则制造"装依赖就能复现"的误解（#41 → #67）；② 分发卫生与安装完整性（#47 早期安装器只同步 `SKILL.md`、#64 `package.json` 版本漂移、`sharp` 原生依赖导致 pnpm 11 安装失败）会和能力本身一样决定口碑；③ 消费自己的输出做自校验的流水线，会继承自身的盲区（"静默失败"）。

## 五、源码深度解读（实读核心脚本）

**1. "AI 味"的量化体检（`scripts/design_lint.py`，48.7KB）**

```python
def similar(a, b, brand=False, ignore_layout=False):
    pd = palette_distance(a['palette'], b['palette'])   # OKLab/LCH 距离
    lc = corr(a['layout'], b['layout'])                 # 32×20 版式向量相关系数
    if pd < 0.06 and not brand and not accents_differ(...):
        hits.append(f'色板几乎相同（距离 {pd}）')
    if lc > 0.55 and not ignore_layout:
        hits.append(f'版式骨架高度相似（相关 {lc:.2f}）')
```

`fingerprint()` 输出底色类别/hex、衬线与否、正文字体、主色与布局向量；`judge()` 产出红黄灯：裂图、空着的大框（`holes`）、控制台报错、正文字号低于 14px/标签低于 12px、对比度 <3(常规)/<2(大字且无描边)、相对路径图片须 base64 内嵌；黄灯专抓模板装饰（≥3 个全大写拉字距 eyebrow、`A · B · C` 中点、`WORD — 片段`、按钮尾 `→`、≥4 处等宽小字、标题单字换色/斜体、非序列却用 `01/02/03`、`Inter/Roboto/Arial` 当展示字体、一排等大手机展示板）。这些判据与 `SKILL.md` 窄桥 5 的禁令一一对应，是"规则可执行化"的范本。

**2. 长片渲染硬门禁（`scripts/design-gate-hook.sh`）**

```bash
echo "$CMD" | grep -qE "hyperframes(@[0-9.]+)? +render|render-video(-seek)?\.js|render-narration\.sh|npm +run +render\b" || exit 0
echo "$CMD" | grep -q "SKIP_DESIGN_GATE=1" && exit 0
# 从 --duration= 或 index.html 的 data-duration 取时长；<45s 或取不到即放行
for d in "$DIR" "$DIR/.." "$DIR/../.."; do [ -f "$d/direction-approved.md" ] && exit 0; done
exit 2   # 阻止长片渲染并打印原因
```

细节可见工程成熟度：显式放行 `echo/printf/grep/cat/ls/head/tail/wc/sed/awk` 防"谈论命令"被误拦（注释标 "QA Bug1"）；定位目录优先取命令里的 `cd` 目标再回退 hook cwd；脚本自称不会被自动安装、无网络无写入无删除，边界写入 `SECURITY.md`。

**3. 本机私有经验层与数据流声明（`scripts/learn.py` + `SECURITY.md`）**

```python
KINDS = {
  'preference': '用户亲口说的——必须引用原话；对这个用户一直成立，直到他改口',
  'observed':   '只在一个项目里见过——是线索，不是规则',
  'verified':   '两个以上项目复现，或测量过——通用的那些最终进 references/experience.md',
  'superseded': '已经不成立——保留条目，写清被什么取代',
}
```

`learn.py` 区分随 skill 分发的通用 `references/experience.md` 与本机 `~/.huashu-design/experience.md`（沙箱不可写时落到当前目录 `.huashu-design/` 并自带 `.gitignore`）。`SECURITY.md` 的诚实度高于一般 skill：明确列出 `ref_board.py` **不过滤 URL**（给本地文件/localhost 也会用无头 Chromium 打开），以及 `npx hyperframes init` 会向 `~/.agents/skills/` 全局安装 6 个文档技能；云端脚本必须 `--yes`/`HUASHU_CLOUD_OK=1`，内置 BGM 从本仓 Release 下载且须匹配硬编码 SHA-256，TTS 端点做 `*.bytedance.com`/`*.volces.com` 主机名白名单防篡改 `.env` 重定向密钥。

## 六、社区口碑（一手 Issue + 第三方实测）

- **第三方多轮实测**：302.AI 从 2.0/3.0 一路测到 3.5（多角色轮值、三版初稿、导出稳定性、图文/小程序原型）；知乎《火速实测花叔Design做PPT》10 页幻灯片约 20 分钟出初稿，赞"反 slop 规矩立住了""动工前 5 个问题问得恰到好处"，但记录 **Agent 下载 Anthropic logo 拿到 59KB 的 404 HTML 页面却存成 SVG 继续跑（静默失败）**、`html2pptx` 需找不到注册入口的 API key 而回退 `python-pptx` 导致保真度受损、CSS 动画/渐变/阴影在 PPTX 只能近似还原；GitCode《装完就翻车》总结五坑（只装半套、字体/图片路径塌方、少说尺寸/格式/受众、导出损耗、跳过三方向门）。
- **Issue 深度分析**：zread.ai 对 issue 跟踪器的专题分析指出「HTML→PPTX 导出流水线是最棘手 bug 聚集地，'静默失败'是反复出现的大反派」，并逐条列出 #55（`html2pptx.js` 中 SVG `className` 为 `SVGAnimatedString`，`.includes` 抛 TypeError）、#56（`pptx_from_rendered.py` 同时含 `<svg>` 与裸文字时静默丢弃裸文字，连文档自带机械校验都抓不到）、#51（`SKILL.md` 放仓库根导致 vendor 时把 `.env.example`/`package-lock.json`/两份 README 全拖走，提案关闭且未见重构）、#41（hermes Agent 用户质疑效果不如演示）；同时肯定社区 PR #59/#60/#61/#62 与 v3.3.0 稳健轨道形成真实反馈闭环。
- **一手 Issue（2026-12-26 实测）**：
  - **#67**（open，2026-12-04）：「是不是只能用 Claude 系列模型」——试了 Codex 与国内多家均达不到 README 效果，文档未标明例子所用模型；与 #41 同源，说明模型依赖沟通仍是未关闭的信任缺口。
  - **#64**（closed）：tag `v3.4.2`、`SKILL.md metadata.version=3.4.2`，但 `package.json` 停在 `3.3.0`，`npx skills add` 用户被误导；当前 `SKILL.md` 已到 `4.1.0`。
  - **#65**（closed）：Windows 测试夹具 PATH 用 `:` 硬编码与 `os.pathsep` 不匹配；**#66**（closed）：1VR 技能静态体检报告结论「提示」，检出依赖/安装指令信号。
  - **#56 / #55 / #47**（closed）：导出静默丢文本、SVG className TypeError、安装器只同步主文件丢子目录；**#12**（commercial licence enquiry）对应 2026-05-14 改 MIT。
- **维护节奏**：2026-10 至 12 月连发 `v3.4.x → v3.5 → v3.6 → v4.0 → v4.1`，Issue 响应与版本迭代是三份报告中闭环最健康的。
- **证据来源直链**：[zread.ai：Issue 跟踪器深度分析](https://zread.ai/alchaincyf/huashu-design/6-issues-and-feedbacks) ｜ [GitCode：五个真实翻车坑](https://blog.gitcode.com/22a33905c80e7fc8ec3ba2ac17ab1084.html) ｜ [302.AI：3.5 版全套实测](https://302.ai/blog/302-ai-best-practice-how-to-use-huashu-design-3-5) ｜ [1VR 静态技能体检报告](https://1vr.com/skills/123) ｜ [Issue #67 模型依赖](https://github.com/alchaincyf/huashu-design/issues/67) ｜ [#64 版本号漂移](https://github.com/alchaincyf/huashu-design/issues/64) ｜ [#65 Windows PATH 夹具](https://github.com/alchaincyf/huashu-design/issues/65) ｜ [#66 1VR 体检邀请](https://github.com/alchaincyf/huashu-design/issues/66) ｜ [#56 静默丢弃裸文本](https://github.com/alchaincyf/huashu-design/issues/56) ｜ [#55 SVG className TypeError](https://github.com/alchaincyf/huashu-design/issues/55) ｜ [#51 vendor 打包提案](https://github.com/alchaincyf/huashu-design/issues/51) ｜ [#41 弱模型效果质疑](https://github.com/alchaincyf/huashu-design/issues/41)

## 七、竞品对比

| 维度 | huashu-design | diagram-design / hyperframes | 通用"一句话出图/做 PPT" |
|---|---|---|---|
| 产出 | 网页/App 原型/可编辑 PPTX/动画/信息图/小红书/App Store 物料 | 图表或动效单片为主 | 单图或不可编辑整页截图 |
| 反 slop 机制 | 三方向门 + Gate 文件 + 数值外观账本 + `design_lint` 体检 | 部分方向选择 | 弱 |
| 本机经验 | `learn.py` 四层证据 + 本机私有记忆 | 少 | 无 |
| 安全声明 | `SECURITY.md` 穷举外联/同意门/哈希校验 | 参差 | 少 |
| 主要短板 | 导出保真度与静默失败、强依赖底层模型、打包卫生 | 覆盖面窄 | 交付不可用 |
| 许可 | MIT | 多 MIT | 各异 |

## 八、核心研判

- **它是目前 Agent 设计类 Skill 里"控制面工程化"最完整的一个**：价值不在 92 种风格，而在于把三方向门、Gate 文件、外观账本、`design_lint.py` 量化判据、`SECURITY.md` 数据流声明和 `learn.py` 私有记忆做成一套可审计、可迁移的制度。读完报告应能立刻回答："下次做 AI 生成内容要可控，去抄它的 Gate 文件 + 外观指纹 + 事实体检三件套。"
- **三条真实边界**：① 效果上限由底层模型决定，演示未标模型造成 #41/#67 反复误解，弱模型需走稳健轨道；② HTML→PPTX 导出保真度与静默失败仍未根治，严格品牌管控/像素级商务幻灯片"远远不够"，要保真出 PDF、要能改字出真文本框 PPTX，两者分开交付；③ 打包与文档债务（vendor 体积、版本漂移、过期 `.env.example`、风格数在文档中滞后于 92）需用户安装后自查目录完整性与版本。
- **采用建议**：直接装 MIT 版用于 20 分钟级初稿与原型对齐；把 `design-gate-hook.sh`、`design_lint.py` 的判据与 `learn.py` 的证据分层抽出来，复用到自己的报告/UI 生成 Agent 中；生产交付前必做导出物逐页验收。

## 九、关键文件路径速查

| 路径 | 作用 |
|---|---|
| `SKILL.md` | 入口、7 条窄桥（事实先于假设 / 真资产 / 三方向门 / 画面先行 / 可读性 / 看截图 / Gate 文件），`metadata.version=4.1.0` |
| `scripts/design_lint.py` | `fingerprint` / `judge` / `similar` / `ledger`：OKLab 色板距离、版式相关、模板装饰红黄灯、外观账本 |
| `scripts/design-gate-hook.sh` | PreToolUse(Bash) ≥45s 长片硬门禁，`direction-approved.md` 或 `SKIP_DESIGN_GATE=1` 放行 |
| `scripts/learn.py` | 本机私有经验层与四层证据类型（preference/observed/verified/superseded） |
| `SECURITY.md` | 网络目标/密钥/子进程/删除全清单、云端同意门、SHA-256 与主机名白名单、已知风险自曝 |
| `scripts/hd.py` / `polish.py` | `allowed-tools` 仅放行这两个入口；`polish.py` 逐屏真实截图检查占位符 |
| `references/design-styles.md` | 92 风格 6 分区索引与 `style.py --draw` 秒数轮盘用法 |
| `.claude-plugin/{plugin.json,marketplace.json}` | Claude 插件分发元数据 |
