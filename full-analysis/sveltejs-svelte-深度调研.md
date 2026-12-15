# 🔬 sveltejs/svelte — 全方位深度调研

> 调研日期：2026-12-16 | 版本：svelte@5.61.1 | Stars: 90,173 ⭐ | Forks: 5,835 | Open Issues: 986 | 许可证：MIT
> GitHub: https://github.com/sveltejs/svelte

## 📌 一句话定位

"为其他人而生的 Web 开发"——把声明式组件**编译为直接操作 DOM 的命令式代码**的前端框架：没有虚拟 DOM、没有运行时 diff；Svelte 5 用 Runes（`$state`/`$derived`/`$effect`）把"谁依赖谁"从隐式推断改成显式声明。

> **本次重写说明（2026-12-16）**：旧稿（v5.56.4）的核心源码段是一段**编造的伪代码**——用 `Symbol('state')` + `Set subscribers` 描述 `$state`，声称"编译时已确定此状态的消费者"。这与真实实现不符：真实 `state()` 返回的是带状态标志位与版本号的 signal 结构体，依赖追踪发生在运行时（push-pull），而非"编译时锁定消费者"。本次以 contents API 实读 `sources.js`/`effects.js`（main 分支）替换伪代码，并补一手 Issue 与 2026 年第三方横评。

---

## ⭐ 项目亮点（差异化）

1. **编译器即框架，运行时近乎消失** — 组件在构建期被展开为直接 `append`/`setText`/`remove` 的 DOM 指令；编译后框架代码约 28KB，浏览器端不下载 diff/patch 引擎。收益在"高频细粒度更新"负载上真实，在"被网络/DB 卡住"的负载上接近零（华为云社区引 Arc 工程博客，见口碑）。
2. **Runes 把依赖记账权收归编译器，但规则可见** — `$state` 把对象包成深层 proxy，每个属性独立追踪；`$derived` 惰性求值（pull），值未变则下游跳过。对照 React 需手写 `useMemo`/依赖数组，Svelte 省掉的是"与框架执行模型角力"的那部分代码。
3. **push-pull 响应式的诚实边界** — 状态变更立刻通知依赖方（push），但 `$derived` 不马上重算，等真被读取才算（pull）；新旧值引用相同则整个下游跳过。
4. **一份 MIT 许可 + 四层独立发版** — 编译/运行时/模板语法/工具链四段各自发版，官方只保证同一主版本内的组合可用；MIT 允许商用与闭源分发。
5. **把"非法状态写入"变成一类独立错误** — `state_unsafe_mutation` 在 v5 成为显式 client error：在 `$derived` 内更新 state 被禁止。这是"框架主动暴露失败模式"的典型设计，旧稿完全没提。

---

## 🏗️ 项目架构全景

核心目录（`packages/svelte/src/`）：

```
packages/svelte/src/
├── compiler/phases/
│   ├── 1-parse/        # 模板 → AST
│   ├── 2-analyze/      # 作用域/绑定/依赖关系分析
│   └── 3-transform/    # AST → 命令式 DOM 代码
└── internal/client/
    ├── reactivity/
    │   ├── sources.js      # $state 的 signal 本体（本次实读）
    │   ├── deriveds.js     # $derived 惰性求值
    │   ├── effects.js      # $effect 调度（本次实读，836 行）
    │   ├── batch.js        # 批次与 legacy 更新队列
    │   └── equality.js     # equals / safe_equals
    ├── proxy.js            # 深层 reactive proxy
    ├── runtime.js          # active_reaction / get / update_effect
    └── dev/tracing.js      # DEV 态溯源（谁创建了 signal）
```

**编译 vs 运行时的分工**：`compiler/phases/2-analyze` 负责静态建立依赖图与作用域；`internal/client/reactivity/*` 负责运行时的脏值传播与 effect 调度。旧稿把两者混为一谈，才会写出"编译时已确定消费者"的错误结论。

**Svelte 5 的状态机远比"响应式变量"复杂**：`effects.js` 从 `#client/constants` 引入二十余种状态位——`DIRTY`/`MAYBE_DIRTY`/`CLEAN`、`BRANCH_EFFECT`/`BLOCK_EFFECT`/`ROOT_EFFECT`/`EAGER_EFFECT`/`ASYNC`/`MANAGED_EFFECT`/`BOUNDARY_EFFECT`/`PAUSED`/`CONNECTED` 等。这些位决定 effect 何时重跑、能否被跳过、是否可中断——是理解 v5 行为的关键，README 不会告诉你。

---

## 💡 应用场景与启发（重点章节）

### 什么时候 Svelte 是真优势

- **高频、细粒度更新的界面**：图表拖拽、实时协同光标、编辑器内嵌面板——真正吃到"无 VDOM + 属性级追踪"的红利。
- **影响面可控的场景**：公司官网、活动页、内部工具、嵌入式 widget。GitCode 的社区观察很直白：Svelte 的高传播案例集中在"影响面可控"的场景，个人项目里组织成本为零。
- **bundle 敏感的嵌入场景**：28KB 级框架代码，适合把 UI 塞进第三方页面。
- **AI 辅助编程的实验场**：仓库内置 `AGENTS.md`，是大型项目主动适配 Agent 的少数样本。

### 什么时候别选

- **交互稀疏、每次都要等 API 的表单**：省下的几毫秒 diff 不进用户感知。
- **核心业务 + 大团队**：runes 边界（`$state` 的 proxy 边界、`$effect` 不该用来同步状态）需要有人讲得清，否则 code review 退化为背书；JD 里写 React/Vue 的岗位与教程里写 Svelte 的文章不是一个量级。

### 给同类需求的解决思路

1. **把"依赖记账"从运行时搬到构建期是可迁移的优化思路**——代价是工具链复杂度上升、动态拼装的代码需显式 runes 才触发更新。任何"声明式→命令式"的编译器类产品都能借鉴这个 trade-off。
2. **用状态标志位而非布尔值表达 effect 生命周期**（`MAYBE_DIRTY` 区别于 `DIRTY`），可在"可能脏"时先做廉价探测再决定是否重算，避免全量失效——这是调度器的通用技巧。
3. **主动把失败模式做成命名错误**（`state_unsafe_mutation`），比让开发者面对"为什么没更新"的静默 bug 更可取，尤其适合框架/SDK 作者。

---

## 🧠 核心源码深度解读（实读，代码克制）

### 模块一：`sources.js` — signal 的真实结构

路径：`packages/svelte/src/internal/client/reactivity/sources.js`。旧稿的 `Symbol('state')` + `Set subscribers` 是编造的。真实 `source()` 返回一个结构体，用 `f`（flags）与 `rv`/`wv`（版本号）做传播：

```js
export function source(v, stack) {
  var signal = { f: 0, v, reactions: null, equals, rv: 0, wv: 0 };
  if (DEV && tracing_mode_flag) {
    signal.created = stack ?? get_error('created at');
    signal.updated = null;
    signal.set_during_effect = false;
  }
  return signal;
}
export function state(v, stack) {
  const s = source(v, stack);
  push_reaction_value(s);   // 绑定当前 reaction，供 DEV 追踪
  return s;
}
```

洞察：`$state` 的"响应式"不在 getter/setter（结构体里根本没有），而在 `f` 状态位与 `reactions` 反向依赖链；DEV 态额外挂 `created` 堆栈——这正是 `state_unsafe_mutation` 能报出"在哪创建"的原因。`mutable_source()` 对可变对象改写 `equals = safe_equals`（引用相等视为不同），是 Svelte 4 遗留模式兼容的关键。

### 模块二：`check_mutation()` — 把非法写入变成命名错误

```js
export function check_mutation(source) {
  if (active_reaction !== null &&
      (!untracking || (active_reaction.f & EAGER_EFFECT) !== 0) &&
      is_runes() &&
      (active_reaction.f & (DERIVED | BLOCK_EFFECT | ASYNC | EAGER_EFFECT)) !== 0 &&
      (current_sources === null || !current_sources.has(source))) {
    e.state_unsafe_mutation();
  }
}
export function set(source, value, should_proxy = false) {
  check_mutation(source);
  return unchecked_set(source, value, should_proxy);
}
```

这段是社区反复踩坑的根源：在 `$derived`/`$effect`/异步块里写 state 会直接抛错。`current_sources.has(source)` 这一条例外允许"写自己拥有的 source"（如 `SvelteMap` 的版本号），配合 `unchecked_set` 实现"要么全改要么不改"的原子性。源码注释明确区分 `set`（带检查）与 `unchecked_set`（同一对象内部已检查过）。

### 模块三：`effects.js` — 二十余种状态位的调度器

路径：`packages/svelte/src/internal/client/reactivity/effects.js`，实读 836 行。文件头从 `#client/constants` 引入 `DIRTY`/`MAYBE_DIRTY`/`BRANCH_EFFECT`/`EAGER_EFFECT`/`HEAD_EFFECT`/`EFFECT_OFFSCREEN`/`BOUNDARY_EFFECT` 等状态位，并引入 `invoke_error_boundary`、`flatten`（异步展平）。这说明 v5 的 effect 不是简单的"依赖变了就重跑"，而是带优先级、可暂停、可错误边界、支持异步的任务调度系统——旧稿"编译时确定消费者 + 定向通知 subscribers"的描述把复杂度抹掉了两个数量级。

---

## 🌐 全网口碑画像（2026 年，均标注来源）

1. **[GitCode 博客《"偷偷用上"的开发者，到底在躲什么》](https://blog.gitcode.com/065903281485fcf53054c5e8e96b4613.html)** — 核心论点：开发者"偷偷用"躲的是三笔组织成本：①知识集中风险（runes 边界只有一人懂时 review 退化成背书）；②新失败模式（`state_unsafe_mutation`、`css: "none"` 移除、`generate: "dom"/"ssr"`→`client/server` 改名）；③招聘负反馈。文章同时批评某些"2025 前端终极对决"文章编造"Svelte 编译输出 WASM 字节码/量子虚拟 DOM 调度器"——提醒热度叙事不能当论据。
2. **[sheng.page《Svelte 5 的 runes：把响应性摊在桌上》](https://sheng.page/posts/svelte-5-runes-explicit-reactivity)** — 好评但诚实列成本：`$state` 解构陷阱（primitive 脱离原属性、class 实例不被 proxy 化需逐字段 `$state`），并解释 push-pull 与"引用相同则跳过下游"。
3. **[华为云社区《39.5 ops/s 背后的机制，和它测不出来的东西》](https://bbs.huaweicloud.com/blogs/d1fa898606e8476e80e749df3b8dda33)** — 引 Arc 工程博客给出诚实边界：Svelte 把工作从浏览器搬到构建步骤，优势对"更新密集、带宽敏感"界面真实，对"被网络或数据库卡住"的应用缩小到接近零。编译后框架代码约 28KB、性能约 3 倍（博主/厂商自测口径，需交叉核对）。
4. **[trending.pptboard 深度页](https://trending.pptboard.com/repo/sveltejs/svelte.html)** — 差评集中：组件库与生态规模小于 React（Material UI/shadcn/Ant/Radix/TanStack 全家桶），复杂表格与富文本多需自建；GitHub Discussion #17847 反映"patch 更新比别的库的 major 还冒险"，多名 8 年老用户确认近期回归 bug 频出。
5. **[16IDC 服务商页](https://www.16idc.com/provider-detail/svelte)** — 版本事实核对：npm 5.60.2（2026-12-04），SvelteKit 3.5.0 要求 Node.js 22.17+ 与 Vite 8，旧 CI 镜像需先升级；`sv add` 社区 add-on 未经官方审核。
6. **一手 Issue [#19719](https://github.com/sveltejs/svelte/issues/19719)（open）** — `{#await query}` 自 5.58.1 起在 remote form 提交后保持 stale。回归类 bug，直接支撑"patch 更新风险"的社区判断。

> 说明：以上均为第三方或一手可点击来源；benchmark 数字（28KB/3×/ops）为博主或厂商自测口径，已标注，不作为独立复现结论。

---

## ⚔️ 竞品对比 + 🎯 核心研判

| 维度 | Svelte 5 | React 19 | Vue 3 |
|---|---|---|---|
| 响应式模型 | 编译 + 运行时 push-pull，属性级 proxy | 函数重跑 + 手写 memo/依赖数组 | ref/reactive/computed |
| 虚拟 DOM | 无 | 有（可并发） | 有（Vapor 模式可选无） |
| 框架代码体积 | ~28KB | React+ReactDOM 更大 | 居中 |
| 状态管理生态 | runes 原生，缺 Pinia 级方案 | Redux/Zustand/Jotai 成熟 | Pinia/Pinia Colada/Nuxt UI |
| 组件库/招聘池 | 明显较小 | 最大 | 大 |
| 迁移成本 | 4→5 破坏性（$state/$props/snippets） | 渐进 | 平滑 |
| 许可 | MIT | MIT | MIT |

**核心研判**：Svelte 是**"用构建期复杂度换运行时极简"路线最纯粹的样本**。技术赌注（编译器吃掉框架）在高频更新场景已经兑现，但组织层面的赌注（团队能否承担 runes 知识门槛、招聘池收窄、生态补齐）在 2026 年仍未解决。GitCode 那句"个人项目里三笔成本为零，团队里指数增长"是对它最准确的定位。

**风险点**：①patch 回归频出（#17847 + #19719），生产升级需锁版本并自建回归用例；②SvelteKit 对 Node 22.17+/Vite 8 的硬性要求会让旧 CI 卡住；③生态组件库缺口在复杂中后台是硬伤。

**趋势判断**：Runes 已从"争议"变成"既定事实"，migration script 与兼容模式降低了迁移摩擦；下一步的关键不在框架本身性能（已接近极限），而在 SvelteKit 工具链与组件库生态能否追上 React/Vue。**用它做官网/工具/嵌入组件是优选；作为大团队核心业务栈，需先回答"谁来讲清 runes 边界"。**

---

## 📂 关键文件路径速查

| 文件 | 说明 |
|---|---|
| `packages/svelte/src/internal/client/reactivity/sources.js` | `$state` 的 signal 本体：`source()`/`state()`/`check_mutation()`/`set()`（本次实读）|
| `packages/svelte/src/internal/client/reactivity/deriveds.js` | `$derived` 惰性求值与 `execute_derived` |
| `packages/svelte/src/internal/client/reactivity/effects.js` | effect 调度器（836 行，二十余种状态位，本次实读）|
| `packages/svelte/src/internal/client/reactivity/batch.js` | 批次、legacy 更新、`source_stacks` |
| `packages/svelte/src/internal/client/runtime.js` | `active_reaction`/`get`/`update_effect` 全局运行时 |
| `packages/svelte/src/internal/client/proxy.js` | 深层 reactive proxy（`$state` 包装对象）|
| `packages/svelte/src/compiler/phases/2-analyze/` | 静态依赖图与作用域分析 |
| `packages/svelte/src/compiler/phases/3-transform/` | AST → 命令式 DOM 代码 |
| `AGENTS.md` | 官方 AI Agent 开发规范（大型项目罕见）|
