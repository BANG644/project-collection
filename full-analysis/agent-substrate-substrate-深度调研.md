# agent-substrate/substrate 深度调研

> 调研日期：2026-12-18 ｜ 调研方式：contents API 实读 main 分支真实源码 + issues/releases API + 官方博客/CNCF/腾讯新闻多源核验
> 星标：9,128 ⭐（旧稿 1,571，5.8×）｜ Forks：1,042 ｜ Open Issues：1,110 ｜ 语言：Go ｜ 协议：Apache-2.0 ｜ 当前版本 v1.1.0（2026-12-15）
> 归属：Google 发起，**已捐赠 CNCF**（2026 KubeCon NA 宣布，与 gVisor 同批）；`go.ate.dev/substrate` 模块路径，官网 ate.dev

> **本次为全文重写（修旧账）**：旧稿（2026-08-22）源码仅一段「简化骨架」伪代码 + 两节目录罗列、口碑「数据不可用…未编造」且 0 外链。本版以实读源码替换，并纠正三大过时：①定位从「早期 runtime」升级为「zero-trust 百万级 agent 运行时」；②架构从 8 个 cmd 扩到 12,002 个 Go 文件、新增 workflow/CSI/egress 凭证注入/SPIFFE 身份；③治理从「非官方支持产品」变为 CNCF 中立项目 + GKE 官方集成。

## 1. 项目定位（一句话）

一个构建在 Kubernetes 之上的**零信任 Agent 执行运行时**：把大量「mostly-idle」的有状态 agent（actor）挂到少量预热 worker 上，空闲时快照出内存、请求到达时 <500ms 恢复；每个 actor 关在 gVisor 或 Cloud Hypervisor microVM 里、持短生命周期 SPIFFE 身份，凭证由外部 egress 网关注入，未受信代码拿不到任何密钥。

## 2. 项目亮点（差异化）

1. **密度经济学**：官方实测 250 个有状态 actor 跑在 8 个物理 pod（30x+ oversubscription），秒级 suspend/resume 且 >500 次/秒激活——把「虚拟内存超分配」思路搬到 agent 调度，空闲 actor 不占 CPU/RAM。
2. **凭证永不出沙箱（zero credentials）**：actor 不持有 JWT/证书/API key；`atenet-egress` 在沙箱外的出站请求上注入凭证，被 prompt injection 攻陷的 agent 无可窃取之物。这是与「在 Pod 里挂 Secret」的根本区别。
3. **默认拒绝网络 + 外部 PEP**：每 actor 私有网络栈、无入站路径（只能经 ingress router）、无横向互访；egress 网关是可替换的策略执行点，可外接你自己的授权/DLP/提示注入扫描。
4. **控制平面旁路 K8s**：自带控制面 + 数据库处理数据感知调度，数千次/秒 activate/suspend/resume 不新建 Pod、不打 etcd——这是 GKE 官方明确点出的「把标准控制面移出关键路径」设计。
5. **框架无关 + CNCF 中立**：跑标准 OCI 镜像，托管 ADK/LangChain/Claude Code/Codex/Hermes/MCP server；2026 已由 Google 捐赠给 CNCF，并与 gVisor、OpenRL 组成 agentic 基础设施三层栈。

## 3. 核心架构

12,002 个 Go 文件中，真正的骨架是这些命令与内部包：

- **控制面 `cmd/ateapi/`**：`internal/controlapi/`（actor/worker/atespace 生命周期真相源，含 `actor.go`、`workflow_suspend.go`/`workflow_resume.go`/`workflow_revert.go`、`worker_assignments.go`、`preconditions.go`、`csi_driver.go`、`access_policy.go`）、`internal/scheduling/scheduling.go`（Actor→Worker 分配 + capabilities）、`internal/store/`（`atepg` Postgres、`dockerenv`，`storecontract/contract.go` 定义多后端契约）。
- **节点面 `cmd/atelet/`**：DaemonSet，监督 worker pod；`internal/snapshottracker/`（upload/detach 双队列 + generation 版本仲裁）、`internal/sparsefile/`（copy_range 稀疏拷贝）、`internal/filecache/`（预热镜像层缓存）、`worker_actor_jwt.go`。
- **网络面 `cmd/atenet/`**：`internal/router/`（Envoy xDS dataplane + drain）、`egress/`（credentials 注入、`actorjwt/`、`tokenexchange/`、`clientcert.go`、`provider.go`）、`extproc/`（ext_proc 属性分派）。
- **控制器 `cmd/atecontroller/`**：调谐 WorkerPool/ActorTemplate CRD（`api/infra/k8s/ate/v1/`），外加 `egressmitmtrust_controller.go`。
- **沙箱 helper**：`cmd/ateom-gvisor`（runsc checkpoint/restore）、`cmd/ateom-microvm`（Cloud Hypervisor）；CRD 定义在 `api/infra/k8s/ate/v1/workerpool_types.go`、`sandboxconfig_types.go`。
- **工具链**：`cmd/kubectl-ate`（CLI）、`cmd/ate-setup`（部署/升级）、`cmd/ate-idp-server`（身份）、`benchmarking/atunnel/`（Locust 风格压测）、`demos/`（counter/sandbox/parking 等）。

## 4. 应用场景与启发（重点章节）

- **大规模 coding agent 平台**：同时托管成百上千个 Claude Code/Codex 会话，跨会话保留文件系统状态、空闲回收算力——Nous Research 已基于 Substrate 构建 Hermes（自称 OpenRouter 上用量第一的 agent），Solo.io 把它集成进 kagent 作可选运行时。
- **不可信代码的安全执行**：LLM 生成的代码、浏览器自动化、RL rollout 沙箱，默认 VM 级隔离 + 网络白名单 + 凭证外置，避免多租户节点逃逸和密钥外泄。
- **训练/推理/部署共池**：因建在 K8s 上，agentic、inference、training（OpenRL）可共享一套基础设施并整体优化。
- **给同类需求的解决思路**：
  - **凭证外置是零信任的枢纽**：不要让沙箱内进程持有任何长期密钥；把「注入」放到外部网关，等于把攻击面从「每个 agent」收敛到「一个可审计 PEP」。
  - **空闲即快照、按需唤醒** 是突破「每会话一容器」成本墙的通用范式；关键是快照要包含 RAM + 文件系统全状态，且恢复走预热 worker 而非重新调度。
  - **控制面旁路 K8s 而非替代 K8s**：复用 Pod/autoscaling/NetworkPolicy 做资源层，只在 agent 专属维度（快照、亚秒恢复、按 actor 路由）做加法——这是「站在成熟编排肩膀上」的务实架构。

## 5. 源码深度解读（真实源码，克制代码量）

### 1. actor JWT 铸造 `cmd/atenet/internal/router/egress/actorjwt/actorjwt.go`

egress 策略按需为出站请求铸造 actor JWT。三段工程设计缺一不可：

```go
type Minter struct {
    client ateapi.ControlClient
    tokens *cache.Expiring          // 缓存到 token 剩余 1/3 生命周期
    flight singleflight.Group       // 并发同 key 合并为一次铸造
}
// 铸造脱离调用方取消：leader 走了也不能拖垮 join 的调用者
ch := m.flight.DoChan(key, func() (any, error) {
    return m.mint(context.WithoutCancel(ctx), key, ref, req)
})
reuseFor := time.Until(resp.GetExpireTime().AsTime()) -
    time.Duration(req.GetExpirationSeconds())*time.Second/3
m.tokens.Set(key, resp.GetActorJwt(), reuseFor)
// 缓存 key = Deterministic proto.Marshal(req)
b, _ := proto.MarshalOptions{Deterministic: true}.Marshal(req)
```

注意源码注释自陈的边界：token 按 actor **name** 缓存，因此同名重建的 actor 在该窗口内会拿到前任的 token——这是设计权衡而非 bug，理解它才能正确评估身份隔离。

### 2. 快照后台的上传/卸载双队列 `cmd/atelet/internal/snapshottracker/tracker.go`

注释明确写了 9 条不变量，核心是两条独立队列防止互相拖累：

```
// uploads and detaches ... each drained by a fixed pool of workers of its
// own, so slow uploads cannot hold up a due detach, nor detaches an upload.
// 3. A worker uploads the LatestLocal of when it runs, so snapshots
//    superseded while the actor waits for its upload are never uploaded.
// 6. A Run or Restore unschedules the actor's detach as it begins ...
//    only the actor's next checkpoint schedules a detach again.
```

配合 generation 版本（`BeginCheckpoint`/`BeginPromote` 拒绝 stale generation）、`CommittedCheckpointState` 报告持久化，构成「快照必须最终一致、且不能上传已被覆盖的旧状态」的保证。

### 3. 挂起工作流与凭证注入的两处 fail-closed

`workflow_suspend.go` 的 `suspendModeFromOptions` 默认走 async（后台上传），sync 模式才在返回前落盘；`ensureMarkedSuspending` 先把 actor 标 SUSPENDING 并铸造 in-progress 快照 URI，之后所有步骤以该快照为准（source version 权威）。源码里留着 `TODO(#2734): An async suspend should skip detaching here, since the actor can resume on the same node.`——真实工程债。

`egress/credentials.go` 的 `applyEffects` 逐条处理 `ReplaceHeaders`：无对应凭证的条目会 deny 整个请求（`Fail closed: a credential the policy required but we could not fetch`），且支持 actorJWT / tokenExchange / credential-provider 三种来源；`validateInjectHeader` 防止注入非法 header 名。

```go
case inj.GetCredentialUri() != "":
    secret, err = h.providerCredential(ctx, ref, dest, inj.GetCredentialUri())
    if err != nil { return nil, fmt.Errorf("fetching credential ...") }
```

## 6. 社区口碑

- **Google 官方重押**：GKE 官方博客（2026）宣布 Agent Substrate 上线 GKE，给出「百万沙箱、10x 密度、<500ms resume、>500 次/秒激活」的可核验指标，并点名 Nous Research/Hermes、kagent 已在用（[Google Cloud Blog](https://cloud.google.com/blog/products/containers-kubernetes/agent-substrate-available-on-gke)）。
- **捐赠 CNCF、三层开源栈叙事**：Google 官方公告把 Substrate + gVisor + OpenRL 定位为「安全隔离层 / Agent 运行时层 / 训练编排层」，KubeCon NA 2026 专设 ATEcon 日程（Tim Hockin 等），社区在 CNCF Slack `#substrate-dev/#substrate-user`（[CNCF 捐赠公告](https://google.com/goto?url=CAESkwEBxCJF1x3SzZsW_ZRGaM2gpatR6fQ3yW4i3f4VodzsBGokIDRHSFQ96sJjzXOvmX6QHkXMP3Yy897PbtztSPxRNTeG8iAznplMCgtN7skz03fJTLtACC7ld3hs5Nk0_ht1jjjKepVlZPriJiC81cnJprsx6JP4nItEqo0QSJ1-vhGNFK7-8Yk4Pk4TzklKamT34CU)）。
- **中文深度解读把类比讲透**：腾讯新闻《Kubernetes 统治了容器时代…》把它比作「把虚拟内存超分配搬到计算调度」，并厘清 Substrate（actor 运行时）与 Agent Sandbox（Pod 沙箱）不是竞争而是分层协同（[腾讯新闻](https://news.qq.com/rain/a/20260730A07NN000)）。
- **GKE 官方文档给出硬对比**：Substrate vs Agent Sandbox 在调度单元、快照恢复（<1s vs 3–5s）、身份模型（per-actor SPIFFE vs Pod ServiceAccount）、密钥管理（egress 注入 vs Pod Secret）等维度逐项列出，且注明「CPU-only worker、需 1.37+ 标准集群、不要在 worker 节点开 GKE Sandbox 污点」（[GKE 文档](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/machine-learning/agent-workloads)）。
- **一手 Issue 暴露真实工程债**（非厂商自评）：#4519 egress 下载在远端断连时静默截断、#4644 gVisor actor CPU limit<10m 无法启动、#4634 imagecache 解包含 named pipe 的 OCI 层失败、#4469 flaky CI tracking、#4373 调度 `bookingFor` 每 worker 分配 `*Resources` 的性能问题；1,110 open issues 本身说明项目活跃但成熟度仍在打磨。

## 7. 竞品对比 + 核心研判

| 维度 | Agent Substrate | E2B | Agent Sandbox (GKE) | Fly.io / 自研调度 |
|------|----------------|-----|--------------------|------------------|
| 定位 | 零信任高密度 actor 运行时 | 代码执行沙箱 | Pod 级 agent 沙箱 | 通用部署 |
| 状态快照 | ✅ <500ms 全状态 | ✅ Firecracker | ✅ 3–5s（仅 gVisor） | 需自研 |
| 超额订阅 | 30x+ 核心能力 | 中 | 无（一 agent 一 Pod） | 弱 |
| 凭证隔离 | ✅ egress 外部注入 | 部分 | Pod Secret/CSI | 取决于实现 |
| 身份 | per-actor SPIFFE X.509 + JWT | 弱 | Pod ServiceAccount | 无 |
| 成熟度 | v1.1.0 / 1,110 open issues | 较成熟 | GKE 托管 | 成熟 |

**核心研判**：
- **优势**：把「agent 基础设施」抽象为独立层且站上 K8s + CNCF 中立治理，凭证外置/默认拒绝网络/per-actor 身份三条构成真正的安全差异化；密度与恢复延迟有官方可核验数字。
- **风险**：① 重绑定 GKE/K8s（CPU-only、1.37+、裸金属或嵌套虚拟化），落地成本高；② 1,110 open issues + 源码 TODO(#2734) 显示仍在快速演进，API 稳定性需评估；③ 同名 actor token 复用窗口是需理解的安全权衡。
- **趋势**：agent 规模化后「基础设施层」从各家公司自研走向标准件（Substrate + gVisor + OpenRL），CNCF 捐赠是这一趋势的强信号。
- **启发**：做 Agent 平台时，优先把「凭证外置 + 空闲快照 + 请求停泊 + per-actor 身份」四件事设计进调度层，远比「每会话一容器 + 无上限堆机器」可持续、安全。

## 8. 关键文件路径速查

- `cmd/ateapi/internal/controlapi/` — `actor.go`、`workflow_suspend.go`/`workflow_resume.go`/`workflow_revert.go`、`worker_assignments.go`、`preconditions.go`、`csi_driver.go`、`egress_policy.go`、`access_policy.go`
- `cmd/ateapi/internal/scheduling/scheduling.go` + `capabilities.go` — Actor→Worker 分配
- `cmd/ateapi/internal/store/` — `atepg/`（Postgres）、`dockerenv/`、`storecontract/contract.go`（多后端契约）
- `cmd/atelet/internal/snapshottracker/` — `tracker.go`（upload/detach 双队列 9 不变量）、`detach.go`、`upload.go`、`localcheckpoints.go`
- `cmd/atelet/internal/{sparsefile,filecache,credentialprovider,atomicfile}/` — 稀疏快照、镜像层缓存、凭证 provider、原子写
- `cmd/atenet/internal/router/egress/` — `credentials.go`（ReplaceHeaders + fail-closed）、`actorjwt/actorjwt.go`（singleflight + 1/3 生命周期缓存）、`tokenexchange/`、`clientcert.go`
- `cmd/atenet/internal/router/extproc/` + `dataplane.go` + `drain.go` — Envoy xDS 数据面与 ext_proc
- `cmd/atecontroller/internal/controllers/egressmitmtrust_controller.go` — egress MITM 信任控制器
- `api/infra/k8s/ate/v1/` — `workerpool_types.go`、`sandboxconfig_types.go`（CRD）
- `cmd/kubectl-ate/`、`cmd/ate-setup/`、`cmd/ate-idp-server/`、`benchmarking/atunnel/`、`demos/`
