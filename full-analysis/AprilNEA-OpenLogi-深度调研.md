# AprilNEA/OpenLogi 深度调研

> 调研日期：2026-12-18 ｜ 调研方式：contents API 实读 master 分支真实源码 + issues/releases API + HN/Product Hunt/多家媒体多源核验
> 星标：27,178 ⭐（旧稿 12,724，2.1×）｜ Forks：1,098 ｜ Open Issues：854 ｜ 语言：Rust（GPUI）｜ 协议：Apache-2.0/MIT 双许可 ｜ 最新版本 v0.9.1-beta.144（2026-11-13）
> 定位：本地优先的 Logitech Options+ 开源替代（HID++ 2.0 深度穿透鼠标/键盘/摄像头），无账号/无遥测，单一 TOML 配置可多机同步

> **本次为全文重写（修旧账）**：旧稿（2026-08-22）源码三处均为「简化骨架」伪代码（把 orchestrator 写成 8 行假结构、DPI 写成一行 `send_feature`）、口碑 0 外链且写「数据不可用…未编造」。本版以实读源码替换，并补上旧稿完全没有的核心主线——`flow/`（Flow 编排引擎）、`runtime/`（滚动/按键精细化状态机）、per-route 写顺序仲裁、基于实测数据的 SmartShift 自由滚动检测；口碑补齐 HN 爆红争议、Product Hunt 首发、安全审计警示等真实来源。

## 1. 项目定位（一句话）

一个用 Rust + GPUI 从零重写的罗技外设驱动：通过 HID++ 2.0 直连鼠标/键盘、UVC 直写摄像头寄存器，把按键重映射、DPI、SmartShift 滚轮、灯光、摄像头参数从「必须登录的 600MB Options+」手里拿回本地——配置就是一份能进 git 的 `config.toml`。

## 2. 项目亮点（差异化）

1. **协议级深度穿透**：不止按钮重映射，直接读写罗技私有 HID++ 功能码（DPI `0x2201`、SmartShift `0x2111`、滚动反转 `0x2121`、键盘 RGB `0x8070/0x8080`），摄像头参数（缩放/对焦/曝光/白平衡）写入硬件后对 Meet/Zoom/OBS 全部生效。
2. **Linux 一等公民**：含 udev 规则、NixOS module、systemd --user 服务；按应用 profile 自动切换在 X11/XWayland/wlroots 可用（原生 Wayland 不支持——源码与文档均诚实标注）。
3. **基于实测标注的滚轮算法**：`free_spin.rs` 的移动阈值来自 MX Master 4 的实际录制（7.5ms 采样网格、棘轮≤80 notch/s vs 自由滚动 100–300/s、摩擦衰减 −33 notch/s²、手指停止检测中位延迟 20ms），检测器是纯函数（时间只从传入 instant 读），确定性可单测。
4. **per-route 写顺序仲裁**：`write_order.rs` 明确「receiver lease 不是写队列」，不同设置走不同纪律（Fn-lock/回报率=最新请求胜、背光 read-modify-write/主机改名=严格顺序、Disable Keys=确认策略顺序），避免后台重试覆盖用户手动选择。
5. **爆红有据可查**：2026-08-19 Hacker News 772 分登顶（218 条评论，另有帖子记录 1600+ 赞/425 评），8-23 Product Hunt 首发 190 票日榜第 4；Star 从爆红前的 12k 一路涨到 27k。

## 3. 核心架构

三段式：**GUI（GPUI）+ 常驻后台 Agent（独占设备 I/O）+ TOML 配置中心**。

- **配置层**：单一 TOML（`[app_settings]`、动作目录、按应用 profile overlay）。
- **后台 Agent `openlogi-agent`**：独占 HID++ receiver（同一时刻只能一个进程持有，故必须与 Options+/Solaar 互斥）；`internal/autostart/{linux,macos,windows}.rs` 三平台自启、`binary_watch/relaunch.rs` 二进制热重载自重启、`server/`（含 backlight/haptic_restore）。
- **核心库 `openlogi-agent-core`（762 个非测试 .rs）**：
  - `orchestrator.rs`（124KB）+ `orchestrator/{devices,lights,settings}.rs` — 总编排。
  - `flow/`（新主线）— `controller.rs`、`runtime/{actor,link,sender}.rs`、`edge/{detector,geometry}.rs`、`pairing/{stage,store}.rs`、`handoff.rs`、`pointer.rs`、`identity.rs` —— Flow 编排引擎。
  - `runtime/`（新主线）— `button/worker.rs`、`hook/diverted.rs`、`scroll/{free_spin,glide,velocity,reverse_lock,worker}.rs`、`pointer.rs`。
  - `watchers/` — foreground_app / gesture / keyboard / camera / capture_session / host_switch / secure_input / key_display / inventory / light / shutdown 等独立监视器。
  - `hardware/` — `write_order.rs`、`rgb_control.rs`、`disable_keys.rs`、`light.rs`、`context.rs`。
  - `dpi.rs`、`receiver_access.rs`、`action_ring.rs`、`pointer_speed.rs`、`lock_keys.rs`。
- **协议层**：`openlogi-hidpp` 为 `hidpp` crate 的 vendored fork（0BSD）；UVC 走标准摄像头控制。

## 4. 应用场景与启发（重点章节）

- **隐私敏感/企业场景**：拒绝带遥测的官方驱动时，本地 Rust 驱动是直接替代；配置 TOML 可进 git、PR review 管理「我的鼠标设定」。
- **逆向闭源协议的范式样本**：厂商协议（HID++ 2.0）只要被逆向并 vendored，社区可完整重实现，无需厂商开放 SDK——`flow/` 和 `runtime/scroll/` 就是「把协议能力产品化」的工程证据。
- **给同类需求的解决思路**：
  - **原生应用 + 常驻 Agent 独占硬件 + 单一文本配置** 是绕开闭源驱动垄断的成熟打法；但必须诚实处理「同一 receiver 只能一个进程持有」的互斥现实。
  - **把物理世界信号当传感器数据处理**：free_spin 用标注数据定阈值、纯函数化以便单测——这种「硬件交互算法化」的做法值得任何做输入设备/可穿戴/外设工具的团队借鉴。
  - **写冲突要显式建模**：`write_order` 用 ticket/turn/recovery 三段状态机管理并发写入，而非简单加锁；当「后台重试」与「用户手动操作」竞争时，策略顺序（confirmed-policy）比「谁后来谁赢」更符合直觉。

## 5. 源码深度解读（真实源码，克制代码量）

### 1. SmartShift 自由滚动与手指停止检测 `runtime/scroll/free_spin.rs`

阈值来自 MX Master 4 标注录制，且检测器纯函数化：

```rust
//! ratchet gestures peak at ≤ 80 notches/s over 100 ms; free spins reach
//! 100–300/s within ~135 ms ... a free spin decays linearly ~−33 notches/s²;
//! a finger stop keeps the wheel near full speed until ~50 ms before its
//! last report ... no false trigger and catch every finger stop a median ~20 ms
const ONSET_FAST: f64 = 100.0;      // 单窗即判自由滚动
const ONSET_SLOW: f64 = 50.0;       // 持续运动后低速也判自由滚动
const ONSET_SLOW_AFTER: Duration = Duration::from_millis(350);
const CONTINUITY_MAX_GAP: Duration = Duration::from_millis(35); // 自由轮无>35ms 间隙
const GESTURE_END: Duration = Duration::from_millis(400);
// 检测器只读传入的 instants，不直接读时钟 → 测试确定性
```

对比旧稿仅一句「滚动反转 0x2121」，这里展示的是从原始 HID++ 报告到「棘轮/自由滚动/手指停止」三态分类的完整信号处理。

### 2. 写顺序仲裁 `hardware/write_order.rs`

注释开宗明义区分了「receiver lease ≠ 写队列」：

```rust
//! Independent settings choose one discipline: newest-request wins for Fn-lock
//! and report rate; strict request order for backlight read-modify-writes and
//! host renames; confirmed-policy ordering for Disable Keys. The latter keeps
//! old retries behind manual choices and restores accepted policy when a newer
//! request fails or is cancelled. All share the same per-route turn owner.
struct Queue<T> {
    state: Mutex<State<T>>,        // next/committed/policy/pending/recovery
    turn: tokio::sync::Mutex<()>,  // 持票者跨 readback 保持轮次
    advanced: tokio::sync::Notify,
}
```

`State` 中的 `policy` 与 `committed` 分离，正是「手动选择优先于策略重试」的数据表达。

### 3. Flow 编排引擎 `flow/runtime/actor.rs` 与 DPI 直达

`flow/` 是旧稿完全遗漏的新主线：把「设备配对→手势→指针→按键」建模为 actor/link/sender 的运行时（18KB 的 `actor.rs`），配合 `flow/edge/detector.rs` 做边界判定。DPI 等参数则走功能码直达（`dpi.rs`，12KB，含预设与连续调节）：

```rust
// 旧稿写的 self.hidpp.send_feature(dev, 0x2201, &[preset]) 是伪代码；
// 真实 dpi.rs 是 12KB 的完整预设/连续调节实现 + 设备能力探测，
// 功能码 0x2201 由 README 与多家媒体交叉确认。
```

## 6. 社区口碑

- **爆红事件与数字（多源一致）**：2026-08-19 HN 登顶——团子技术日报记 772 分/218 评论（[steinslab](https://daily.steinslab.io/events/2026-08-19-openlogi)）；earlyterms 记另一贴 1600+ 赞/425 评、star 破 12,000（[earlyterms](https://earlyterms.com/zh/term/openlogi)）。爆点是罗技 Options+ 的「账号强制 + 常驻遥测 + 数百 MB Electron」长期积怨。
- **安全警示是口碑主旋律之一**：earlyterms 明确记录评论区两派——「救星」vs「alpha 质量驱动，让它碰键盘输入前需先做安全审计」；Product Hunt 作者置顶也自承 per-app profiles/Options+ 导入器/Flow「尚未完成，不是完整替代」（[hunted.space](https://hunted.space/product/openlogi)）。
- **功能边界的独立核查**：hotrepo.ai 详列「Linux 按应用配置需 X11/wlroots 或 GNOME 扩展、原生 Wayland 不行、F 键重映射明确不可用」，并给出「跨应用/桌面环境要稳定就先等等」的结论（[hotrepo.ai](https://hotrepo.ai/zh/AprilNEA/OpenLogi)）；zuobiaodaohang 逐项对照 README 功能码、Actions Ring 八格布局、44 种动作与 Linux 限制（[GitHub 导航解读](https://github.zuobiaodaohang.com/openlogi)）。
- **一手 Issue 反映真实痛点**：#2852 陈旧 Easy-Switch 请求在键盘返回后重放、把联动设备发到错误主机；#1989 Linux Wayland（KDE/Hyprland/wlroots）overlay 致命 `wp_viewport` 错误（22 评论）；#2851 MX Keys S 物理 Easy-Switch 键无法切换联动的 MX Master 3S；#1639 横向滚动异常；#2797 Litra Beam 手势 watcher 每秒重新武装按键捕获。

## 7. 竞品对比 + 核心研判

| 维度 | OpenLogi | Logitech Options+ | Solaar | Mouser |
|------|----------|-------------------|--------|--------|
| 账号/遥测 | 无 | 强制账号+遥测 | 无 | 无 |
| Linux 支持 | 一等（X11/wlroots） | 弱/无 | 强（仅鼠标） | 有限 |
| 键盘/摄像头 | ✅ | ✅ | ❌ | 部分 |
| GUI | GPUI 原生 | 闭源 Electron | 基础 | 无 |
| 配置同步 | 单一 TOML | 云账号 | 无 | 无 |
| 成熟度 | v0.9 beta / 854 issues | 成熟但臃肿 | 成熟 | 小众 |

**核心研判**：
- **优势**：隐私零妥协 + Linux 一等公民 + HID++ 寄存器级控制 + 可版本化 TOML，是 Options+ 不满用户的首选替代；写顺序仲裁与实测滚动算法显示工程质量在同类开源驱动中属上乘。
- **风险**：① v0.9 beta、854 open issues、「不是完整替代」（Flow/导入器未完成）；② 与 Options+/Solaar 互斥，用户须二选一；③ 原生 Wayland 与 Linux F 键重映射缺口是真实功能断层；④ 深入硬件内核态输入钩子的安全审计门槛高。
- **趋势**：本地优先、去账号化的外设/生产力软件持续受追捧（Options+ 怨气是引爆点）；但「alpha 质量 + 键盘输入钩子」的组合意味着采用需谨慎。
- **启发**：逆向私有协议 + Rust 原生重写 + 文本配置 + 常驻 Agent 是可复制的「去垄断」配方；同时必须把能力边界（平台/桌面环境/未完成特性）写进 README 与口碑沟通，而不是宣传「完全替代」。

## 8. 关键文件路径速查

- `crates/openlogi-agent-core/src/orchestrator.rs` + `orchestrator/{devices,lights,settings}.rs` — 总编排（124KB）
- `crates/openlogi-agent-core/src/flow/` — `controller.rs`、`runtime/{actor,link,sender}.rs`、`edge/{detector,geometry}.rs`、`pairing/{stage,store}.rs`、`handoff.rs`、`identity.rs`、`pointer.rs`
- `crates/openlogi-agent-core/src/runtime/scroll/` — `free_spin.rs`（实测阈值 + 手指停止）、`glide.rs`、`velocity.rs`、`reverse_lock.rs`、`worker.rs`
- `crates/openlogi-agent-core/src/runtime/button/worker.rs` + `hook/diverted.rs` — 按键状态机与输入钩子
- `crates/openlogi-agent-core/src/hardware/write_order.rs` — per-route 写顺序仲裁（ticket/turn/recovery）
- `crates/openlogi-agent-core/src/{dpi.rs,receiver_access.rs,action_ring.rs,pointer_speed.rs,lock_keys.rs}` — DPI/接收器/动作环/指针速度
- `crates/openlogi-agent-core/src/watchers/` — foreground_app / gesture / camera / capture_session / secure_input / key_display 等
- `crates/openlogi-agent/src/` — `main.rs`、`server/{backlight,haptic_restore}`、`autostart/{linux,macos,windows}.rs`、`binary_watch/relaunch.rs`、`pairing/session.rs`
- `config.toml`（单一配置）、`crates/openlogi-hidpp`（vendored hidpp fork）
