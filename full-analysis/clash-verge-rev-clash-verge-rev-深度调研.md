# 🔬 clash-verge-rev/clash-verge-rev — 全方位深度调研

> 调研日期：2026-12-13 ｜ 星标：163,963 ⭐ ｜ Fork：11,772 ｜ 开放 Issue：588 ｜ 语言：TypeScript（前端）+ Rust（Tauri 后端）｜ 协议：GPL-3.0 ｜ 默认分支：`dev` ｜ 创建：2023-11-21 ｜ 最近推送：2026-12-12 ｜ 最新 Release：v2.6.0-rc（2026-12-12）
>
> **本次为全文重写**（旧稿 2026-09-01，源码标注"伪代码"、口碑三段空话零外链零 Issue）。本版实读 `dev` 分支真实源码 + 2026-12 一手 Issue + 中英文口碑，补齐旧稿全缺的证据链。

## 📌 一句话定位

基于 **Tauri（Rust + 系统 WebView）** 的跨平台代理 GUI 客户端，驱动 **Mihomo（Clash Meta）** 内核，把订阅管理、规则分流、系统代理、TUN 虚拟网卡、DNS 覆写做成一套现代桌面体验——是 Clash for Windows 归档停更后最主流的开源继承者之一。

> **核心判断**：它的本质是"Mihomo 内核的桌面外壳 + 一层严谨的配置编译/校验/加密管线"。真正干网络活的是被它拉起（sidecar）的 `verge-mihomo` 二进制；这个仓库的价值不在"自研代理协议"，而在**如何安全、可验证地生成并管理那份交给内核的 YAML**——这是旧稿完全没讲到的主线。

## ⭐ 项目亮点（差异化）

1. **Tauri 而非 Electron**：Rust 后端 + 系统自带 WebView，不打包 Chromium，体积/内存远低于 Electron 同类。网易一篇从 Electron 迁 Tauri 的实战把 Clash Verge 列为三个代表性 Tauri 应用之一（与 ChatBox、ChatGPT 桌面端并列），核心论据是"不打包 Chromium 所以包体极小"+Rust 内存安全（来源见口碑）。
2. **"壳 / 内核"严格分离**：前端 React 只管配置与交互，Rust workspace 管进程、系统代理、TUN、权限、配置编译；mihomo 作为独立 sidecar 进程被拉起与守护。理解这条边界，就不会把它误读成"自己实现了代理协议"。
3. **真实的配置加密管线**：`config/encrypt.rs` 用 **AES-256-GCM + 每次 12 字节随机 nonce**，并把 nonce 前置拼在密文前；用 **tokio `task_local!` + `Cell<bool>`** 让"是否加密"随异步任务跨线程传递，而非全局标志——见源码解读。旧稿完全没提这一层。
4. **配置验证是可观测状态机**：`cmd/validate.rs` 把验证结果（FileMissing/YamlSyntax/ScriptMissingMain/CoreRejected/Timeout/Busy…）按"目标（Runtime/Merge/Script）× 错误类型"映射到具体 `NoticeStatus`，验证失败/跳过都弹用户可见通知，而非静默吞掉。
5. **命名管道外部控制器**：默认关闭 TCP 外部控制器，改用 Windows 命名管道 `\\.\pipe\verge-mihomo` 暴露 mihomo 控制 API——这是安全默认值，也是第三方脚本必须绕过的坑（见口碑）。

## 🏗️ 核心架构全景

### 目录结构 + 设计哲学

仓库 952 个文件（tree 实抓），前端 `src/` 是标准 React SPA，后端 `src-tauri/src/` 是一套分层清晰的子系统：

```
src/                          React + TypeScript 前端
  pages / components / hooks / services / types / utils
  └─ 通过 Tauri invoke / events 与 Rust 通信
src-tauri/src/                Rust 后端
  cmd/        ─ 前端可调用的 Tauri 命令（app/profile/proxy/validate/service/webdav…）
  config/     ─ 配置模型与编译（clash/mihomo_yaml/encrypt/profiles/snapshot/verge…）
  core/       ─ 运行时能力（service/lighterweight/network_watch/proxy_control/
                 manager{lifecycle,state,config}/runstate{health,probe,owner}/
                 tray/speed_task/updater/auto_backup/validate…）
  utils/      ─ 平台差异（linux/workarounds、macos_launch_guard、win_uwp、schtasks…）
crates（workspace）── clash-verge-media-unlock / logging / signal / i18n /
                        limiter / sysinfo plugin …
        │ sidecar 拉起 / 守护
        ▼
mihomo（Clash Meta）内核二进制 ─ mixed-port / TUN / 规则分流 / 外部控制
```

设计哲学可归纳为三条：**① 配置先行**（一切系统行为都编译成 YAML 交给内核，Rust 端不碰数据包）；**② 验证前置**（任何配置变更先过 validate 状态机，失败不落到运行内核）；**③ 平台差异隔离**（linux/macos/windows 的特殊处理各自成文件，不污染主流程）。

### 技术栈 & 依赖图谱

| 层 | 关键实现 | 职责 |
|---|---|---|
| 前端 | React + TypeScript + Vite | 配置 UI、profile 编辑、节点/规则展示 |
| IPC | Tauri invoke / events | 前后端命令与事件桥 |
| 后端 | Rust（workspace 多 crate） | 配置编译、进程守护、系统代理/TUN、权限 |
| 配置 | serde + serde_yaml + aes-gcm + base64 | 配置序列化、AES-GCM 加解密 |
| 内核 | mihomo（sidecar） | 实际网络代理 / 分流 / DNS |

## 💡 应用场景与启发（重点章节）

### 典型使用场景
- **需要一个"控制本地/第三方二进制"的轻量桌面壳**：Tauri + Rust workspace + sidecar 是比 Electron 更省的成熟范式，Rust 端只管进程/权限/系统，前端管交互。
- **需要"配置驱动 + 可验证"的工具**：把"远程订阅 + 本地覆盖 + 脚本转换 + 校验"统一成一份可版本化的 profile，比让用户直接改大 YAML 友好得多。
- **需要给敏感配置做透明加密**：`encrypt.rs` 展示 how-to——让序列化器按"当前任务上下文"决定明文/密文，而不用改每一处调用点。

### 可借鉴的解决方案模式
- **"验证结果 → 用户可见状态"的映射表**（`notice_key` 的 const fn）：把内部错误类型显式映射到 UI 提示码，避免"验证失败但用户啥也不知道"。任何配置类产品都该有一张这样的映射表。
- **task-local 上下文开关**：需要"某段异步流程内启用某行为、且不污染全局、跨线程跟随"时，`tokio::task_local!` + `Cell` 是比 thread-local 或全局 Atomic 更正确的选择。
- **安全默认值**：外部控制器默认关 TCP、只开命名管道，减少本机端口暴露面——这是"默认最小权限"的具体落地。

### 同类需求的可参考思路
如果你的痛点是"做一个 GUI 去管理一个复杂命令行内核"，clash-verge 的答案不是"把内核逻辑重写进 GUI"，而是：把内核当黑盒 sidecar → GUI 只负责生成一份正确、经过校验的配置 → 用信号让内核热重载。这套"外壳只管编译配置、内核只管执行"的分工，可复用到任何"GUI + 引擎"型工具（数据库客户端、渲染器前端、编译器 IDE 插件）。

### 可复用片段
- `notice_key` 那张 `const fn` 映射表：编译期即可求值的错误码映射，零运行时开销。
- `with_encryption` 包装器：一个 async 函数把"加密开关"限定在任务作用域内，退出自动失效。

## 🧠 核心源码解读（克制代码量，实读 dev 分支）

### 1) 配置加密 — `src-tauri/src/config/encrypt.rs`（96 行，实读）
关键设计是"nonce 前置 + task-local 开关"：

```rust
const NONCE_LENGTH: usize = 12;
tokio::task_local! { static ENCRYPTION_ACTIVE: Cell<bool>; }  // 随异步任务跨线程

pub fn encrypt_data(data: &str) -> Result<String, Box<dyn Error>> {
    let cipher = Aes256Gcm::new_from_slice(&get_encryption_key()?)?;
    let mut nonce = [0u8; NONCE_LENGTH];
    getrandom::fill(&mut nonce)?;                 // 每次随机 nonce
    let ciphertext = cipher.encrypt((&nonce).into(), data.as_bytes())?;
    let mut combined = nonce.to_vec();
    combined.extend(ciphertext);                  // nonce 前置拼 12B + 密文
    Ok(STANDARD.encode(combined))
}
fn is_encryption_active() -> bool {
    ENCRYPTION_ACTIVE.try_with(|c| c.get()).unwrap_or(false)  // 默认 false，fail-safe
}
```
`serialize_encrypted` / `deserialize_encrypted` 两个 serde 适配器只在 `is_encryption_active()` 为真时加/解密，否则按明文处理——**同一套 struct 的 Serializer 能按任务上下文切换明文/密文**，这是旧稿完全没有的隐藏能力。`try_with().unwrap_or(false)` 保证任务作用域外默认不加密，不会误触发。

### 2) 配置验证通知 — `src-tauri/src/cmd/validate.rs`（53 行，实读）
把内部 `ValidationOutcome` 显式映射成用户可见通知：

```rust
const fn notice_key(kind: ValidationErrorKind, target: ValidationNoticeTarget) -> NoticeStatus {
    match kind {
        ValidationErrorKind::FileMissing => NoticeStatus::ConfigValidateFileNotFound,
        ValidationErrorKind::YamlSyntax => match target {   // 同类错误按目标分流
            ValidationNoticeTarget::Merge  => NoticeStatus::ConfigValidateMergeSyntaxError,
            ValidationNoticeTarget::Script => NoticeStatus::ConfigValidateScriptError,
            _                              => NoticeStatus::ConfigValidateYamlSyntaxError,
        },
        ValidationErrorKind::CoreRejected | ValidationErrorKind::Timeout
            => NoticeStatus::ConfigValidateError,
        _ => /* … */
    }
}
```
`Busy` / `Skipped` 也走 `notice` 告知用户（而非静默），`Valid` 才什么都不做——验证链路"成功静默、异常必提示"。

### 3) 配置模型规模 — `src-tauri/src/config/profiles.rs`（1232 行）
单文件 1232 行说明 profile 是这个仓库真正的复杂度中心：订阅 YAML、本地覆盖、脚本处理器、规则集自动更新都压在这里。配合 `config/snapshot.rs`（配置快照）、`config/mihomo_yaml.rs`（内核 YAML 编译），构成"输入 → 合并 → 校验 → 快照 → 下发内核"的完整管线。旧稿把这一层简化成"Profiles 即核心抽象"一句话，严重低估了实现体量。

> 边界说明：本报告只做技术架构研究，不涉及任何节点获取与配置教程，使用请遵守所在地区法律法规。

## 📐 架构决策与设计哲学

- **验证即门禁**：所有配置变更先过 `core/validate`，失败不落到运行内核。这与 Issue #8879 的痛点形成张力——验证本身会 fork 临时进程，处理不当就留僵尸（见口碑）。
- **平台差异下沉**：`utils/linux/workarounds.rs`、`utils/macos_launch_guard.rs`、`utils/win_uwp.rs`、`utils/schtasks.rs` 把各平台独有的启动/权限/计划任务逻辑隔离，主流程保持平台无关。
- **可观测运行态**：`core/runstate/{health,probe,owner}.rs` + `core/network_watch.rs` 表明它把"内核是否健康、网络是否变化、谁是 owner"做成独立状态机，而非散落的布尔标志。

## 🌐 全网口碑画像

**好评 / 技术共识**
- 网易《从 Electron 迁移到 Tauri，安装包体积减少 91%、内存占用下降 50%》把 Clash Verge 列为 Tauri 标杆应用之一，用它论证"不打包 Chromium + Rust 内存安全"的迁移收益（https://www.163.com/dy/article/JIR1BPL10511CUMI.html）。
- 中文技术社区（微信公众号深度长文）对 TUN + fake-ip 的分析很到位：**系统代理的覆盖率是各应用遵守概率的连乘，一个零因子就结构性失效**；TUN 在网络层凭空造虚拟网卡、把默认路由指向自己，"把概率问题变成确定性问题"，fake-ip（198.18.0.0/16 取号）把 DNS 提问拦在门内。这是社区对其核心能力最精确的技术描述（单源长文，涉及个人实测已标注，链接不可直接访问）。
- Clash for Windows 2023-11 归档后，社区普遍把 clash-verge-rev 视为主流继承者之一，Tauri 轻量 + mihomo 内核跟进快是主要加分项。

**差评 / 踩坑高发区（一手 Issue，2026-12 仍 open）**
- **#8879 macOS 服务模式僵尸进程**：特权内核 `verge-mihomo` 连续运行 12 天累积 **16 个 `<defunct>` 僵尸子进程**；Issue 作者逐条比对发现**每个僵尸的创建时间都与一次配置操作吻合**（`[Validate] 生成临时配置文件用于验证` / 订阅更新 / set-unset DNS），多数 Δ=0~2 秒——直指验证链路 fork 临时进程未回收（https://github.com/clash-verge-rev/clash-verge-rev/issues/8879）。这正是"验证即门禁"设计的副作用。
- **#8873 TUN 退出后节点全 timeout**：TUN 模式退出后下次启动大概率所有节点 timeout/error，退出 TUN 恢复正常——系统代理/TUN 状态切换的回归 bug。
- **#6615 IPv6 回环**：TUN 开启 IPv6 后 auto-detect-interface 未把内核自身 IPv6 出站绑定到物理接口，导致回环，`interface-name` 也无解。
- **#8707 change port error / #8237 窗口控制按钮消失 / #8893 Intel+NVIDIA 混合显卡禁用 DMA-BUF 致动画卡顿**：端口切换、窗口壳、Linux 图形栈三类长尾问题并存。
- **第三方脚本视角的坑**（微信公众号实测）：默认配置 TCP 外部控制器是关的（`external-controller: ''`），只开命名管道 `\\.\pipe\verge-mihomo`；`netstat` 只看得到 mixed-port 一个监听端口。脚本要调控制 API 必须自己拼 HTTP 报文走管道，还要处理 `Connection: close`、chunked 分块、GUI 占用管道重试（单源技术实测）。

**维护者响应**：Issue 区中英双语并存、维护者对 bug 有编号追踪；v2.6.0-rc（2026-12-12）仍在高频迭代，属活跃期项目。

## ⚔️ 竞品对比

| 方案 | 技术栈 | 优势 | 风险/短板 |
|---|---|---|---|
| **clash-verge-rev** | Tauri(Rust)+React / mihomo | 轻量、跨平台、配置编译+验证+加密严谨、更新快 | GPL-3.0、TUN/僵尸进程长尾 bug、命名管道控制器对第三方不友好 |
| **FlClash** | Tauri / mihomo | 同样轻量、界面简洁 | 社区规模略小 |
| **NekoBox** | Qt / sing-box | 多内核、协议广 | UI 偏技术向 |
| **v2rayN** | .NET / Windows | Windows 上极成熟 | 仅 Windows |
| **Stash / Surge** | iOS 原生 / 商业闭源 | 平台体验最佳 / 功能全家桶 | 仅 iOS / 贵且闭源 |

**选择建议**：要跨平台轻量 + 强配置管理 → clash-verge-rev；仅 Windows 重度用户可看 v2rayN；iOS 看 Stash。技术选型上，它最值得学的不是代理本身，而是"配置编译 + 验证门禁 + 透明加密"这条管线。

## 🎯 核心研判

- **项目优势**：① Tauri 轻量桌面范式的成熟落地；② "GUI 只编译配置、内核只执行"的清晰边界；③ 配置层 AES-GCM 透明加密 + 验证状态机 + 快照，工程严谨度高于多数 GUI 客户端；④ 社区继承 Clash for Windows 生态，迭代活跃。
- **项目风险**：① **验证链路的进程副作用**——Issue #8879 实锤验证/订阅/DNS 操作与僵尸进程强相关，是"验证即门禁"的设计债；② TUN 状态切换（#8873/#6615）仍是稳定性重灾区；③ 默认命名管道控制器虽安全，但对自动化/第三方集成有摩擦；④ GPL-3.0 分发修改版需开源。
- **适用场景**：跨平台、轻量、需要强配置管理的 mihomo 桌面客户端；**不适用场景**：追求零长尾 bug 的生产网关（当前 TUN/进程回收仍不稳）。
- **趋势判断**：**活跃上升期**。fork 11.7k、每日 push、v2.6 迭代中，是 Clash for Windows 停更后的事实继承者；但 588 个 open issue + 僵尸进程类系统级 bug 说明"轻量壳 + 复杂内核"的集成成本正在显现。
- **一句话**：clash-verge-rev 的精髓不是"自研代理"，而是用 Tauri 把 Mihomo 内核包成现代桌面壳，并建了一条严谨的配置编译/验证/加密管线；这条管线是同类"GUI + 引擎"工具最值得抄的作业，而它的验证副作用（僵尸进程）则是最值得引以为戒的坑。

## 📂 关键文件路径速查

| 路径 | 作用 |
|---|---|
| `src-tauri/src/config/encrypt.rs` | AES-256-GCM 透明加密 + task-local 开关（96 行，核心隐藏能力） |
| `src-tauri/src/cmd/validate.rs` | 验证结果→NoticeStatus 状态映射（53 行） |
| `src-tauri/src/config/profiles.rs` | Profile 编译中心（1232 行，复杂度核心） |
| `src-tauri/src/config/mihomo_yaml.rs` · `snapshot.rs` | 内核 YAML 编译 / 配置快照 |
| `src-tauri/src/core/service.rs` · `lightweight.rs` | mihomo 内核服务拉起 / 轻量模式 |
| `src-tauri/src/core/manager/{lifecycle,state,config}.rs` | 内核生命周期 / 状态 / 配置管理 |
| `src-tauri/src/core/runstate/{health,probe,owner}.rs` | 内核健康探测 / 网络探针 / owner 判定 |
| `src-tauri/src/core/network_watch.rs` · `proxy_control.rs` | 网络变化监听 / 系统代理控制 |
| `src-tauri/src/utils/{linux,macos_launch_guard,win_uwp,schtasks}*` | 平台差异隔离 |
| `src/services/` · `src/pages/` · `src/components/` | 前端 invoke 封装与 UI |

## 🧪 研究方法与数据来源
- GitHub API 元数据（stars 163,963 / forks 11,772 / open issues 588 / GPL-3.0 / dev 分支 / pushed 2026-12-12）；Releases API（v2.6.0-rc 2026-12-12）。
- `git/trees` 实抓 952 文件；`contents` 实读 `cmd/validate.rs`（53 行）、`config/encrypt.rs`（96 行）、`cmd/lightweight.rs`、`config/profiles.rs`（1232 行）。
- Issues API（按 updated 排序取 25 条）+ Issue #8879/#8873/#6615 原文实读。
- 全网口碑：网易 Tauri 迁移实战、微信公众号 TUN/fake-ip 深度长文（含命名管道控制器实测）；均标注单一来源/个人实测性质。
- 全程未执行任何仓库代码；技术架构研究，不涉及节点获取与配置教程。
