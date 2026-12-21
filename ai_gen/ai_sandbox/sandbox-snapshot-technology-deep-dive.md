# CubeSandbox 与 AgentENV 快照技术深潜

> 分析日期：2026-12-18。  
> 本地代码：`/Users/sherlock/CubeSandbox`（[commit `633db6e2a6ddd369642546aa46cbaaccdad41f4c`](https://github.com/TencentCloud/CubeSandbox/tree/633db6e2a6ddd369642546aa46cbaaccdad41f4c)，2026-12-17）和 `/Users/sherlock/AgentENV`（[commit `d16ce71a26618da4c97a961f6a4bb73dab1c8695`](https://github.com/kvcache-ai/AgentENV/tree/d16ce71a26618da4c97a961f6a4bb73dab1c8695)，2026-12-17）。  
> 口径：聚焦 ARM64/Linux 无关的通用快照机制；文中“快照”指运行中沙箱的内存 + 虚拟设备状态 + 可写磁盘/根文件系统的可复用持久化点。QEMU 的通用快照原语见另一份[综合对比](</Users/sherlock/Documents/deepseek-harness/default-workspace/sandbox-virtualization-comparison.md>)，本文只拆解 CubeSandbox 与 AgentENV。

> 注意：AgentENV 仓库不包含完整的 Firecracker VMM 源码，只包含适配层和 REST client；实际 Firecracker 来自其 `config/deps_manifest.toml` 固定的外部 release（KVM 模式 `v1.15.1-patch-v3`、PVM 模式 `v1.17.0-next.1`）。因此本文的 AgentENV 侧结论来自 AgentENV 编排代码与其 Firecracker API 调用，Firecracker 内部的寄存器/设备状态序列化不在本次源码范围内。



## 0. 一页结论

1. **两者都把快照做成了独立于源沙箱的一等对象。** 源沙箱继续运行、被暂停或被删除，已提交快照仍可启动新沙箱；Cube 还提供“同一个沙箱 ID 原地回滚”。
2. **AgentENV 的快照核心是一份 manifest 加多组 OverlayBD 层。** Firecracker 自己只生成 `vm_state.bin`（state-only diff snapshot）；AgentENV 从 Firecracker/KVM 取 dirty memory ranges，用 `process_vm_readv` 读 guest RAM，写成新的 OverlayBD 内存层；根文件系统和额外盘则把活动可写 upper 封成只读 lower，再重新打开新 upper。
3. **Cube 的快照核心是 CubeCow 存储对象加整机内存镜像。** 用户可见的 snapshot mode 只有 **`full`** 和 **`fs-only`**：前者含根文件系统 + guest 内存 + 元数据，后者只含文件系统。全量快照内部又按历史血统自动选择 **soft-dirty、pagemap_anon incremental、sparse-full、full** 四种内存捕获算法，外部都报 `full`。
4. **快照“零拷贝”主要指磁盘元数据和恢复时的只读内存基线共享。** 创建快照时，内存脏页仍要扫描、复制或写出，根文件系统也有提交成本；AgentENV 用 `process_vm_readv` 显式拷内存，Cube 的 soft-dirty 也要读 `/proc/self/pagemap` 并写回内存文件。
5. **恢复都是“共享只读基线 + 每个沙箱私有 CoW”。** AgentENV 把内存 OverlayBD 层做成引用计数的只读 ublk 设备，由 Firecracker 用 file backend `mmap(MAP_PRIVATE)`；Cube 直接用 `mmap(MAP_PRIVATE)` 映射内存快照文件，再叠加自己的 CoW 卷。两者都不是把整份内存镜像复制后再启动。
6. **发布和暂停的边界不同。** 两个系统都在源沙箱恢复运行后才继续提交/发布快照的仓库元数据；所以“暂停时长”和“创建快照的总 API 时长”不是一回事。AgentENV 的 `snapshot()` 先 capture 再 resume；Cube 的协调路径也是 capture、恢复 guest，再进行 package publish。
7. **只有 Cube 提供原位 rollback 和 fs-only 快照；两者都有同节点 fork 能力。** Cube 有 SDK 组装的 `clone` 和服务端 `fork`；AgentENV 的服务端 `/fork` 当前限定同节点。AgentENV 从快照启动新沙箱，但没有公开的“把当前沙箱原地回滚到某个快照”能力。

## 1. 快照的状态边界

| 状态类别 | CubeSandbox（当前源码） | AgentENV（当前源码） | 说明 |
|---|---|---|---|
| vCPU、vGIC、虚拟设备 | VMM 的 `state.json` + `config.json`，由 CubeHypervisor 的迁移/快照框架保存 | Firecracker `vm_state.bin`，由 `PUT /snapshot/create` 生成 state-only diff snapshot | CPU 寄存器、GIC、virtio 设备状态、机器配置都在这里 |
| Guest RAM | 一个完整的逻辑内存文件（稀疏文件/卷），写入 dirty 页/anon 页；恢复时 `MAP_PRIVATE` | `mem_image.json` + 多个 OverlayBD 内存层（LSMT 链），恢复时组成只读 ublk 设备 | 不是“只存差分补丁”；快照对象需要能独立恢复完整客人内存 |
| Rootfs | CubeCow 存储后端上的 rootfs 快照对象，和快照元数据、内存对象一起提交 | rootfs OverlayBD 层链（immutable lower + 新可写 upper） | 通过 reflink/层引用做到块级共享 |
| 额外盘、挂载卷 | 通过 snapshot spec / snapshot package 管理的客体内外存资源；不同 volume/后端语义不同 | `attached_drives` 层链、`SnapshotVolume` 固定层引用及挂载信息 | 需逐个看 backend，不能只看 rootfs |
| 启动/环境/资源元信息 | 快照 package / sandbox_spec / catalog，含 CPU、内存、启动配置等 | `SnapshotConfig`：`resources`、`context`、`startup`、`runtime_versions`、`virtualization_mode`、`image_configs`、`volume_snapshots`、`custom_extension_params` | 决定恢复后 CPU/内存、环境和 guest agent 版本 |
| 网络与外部状态 | 不保存网络连接本身；恢复到新沙箱时重建网络 | 不保存连接；恢复时用 `network_overrides` 换新 tap，刷新 MMDS | TCP 连接、DNS、外部数据库事务等不在快照边界内 |
| 时间、随机数、host mount | 取决于 VMM 和外部管理策略；时间/entropy 不保证完全一致 | 同上；host 文件、外部卷、设备直通不在普通快照语义内 | 快照不是“整台机器所有外部世界”的备份 |

**一致性操作顺序**：Cube 的现代路径先进入协调式 `SnapshotCapture`：暂停/冻结 guest，提交根文件系统，抓内存，再 resume；旧 shim 会走 legacy 路径（rootfs 先 commit，guest 仍在运行，再抓内存），并在产物里记为 `live` 而不是 `vm_paused`/`fs_frozen`。AgentENV 的顺序是：如有可写持久卷先通过 envd sync，然后暂停 Firecracker，写 VMM state，取 dirty ranges，封存内存层和 rootfs 层；capture 成功后由 `snapshot()` 恢复源 VM。

## 2. AgentENV：manifest + 分层内存 + ublk 共享

### 2.1 快照对象与元数据

AgentENV 在 `crates/domain/src/snapshot/record.rs` 把快照分成三层：

- **`SnapshotRecord`**：快照 ID、alias、placement（`local`/`distributed`）、owner、config、manifest、时间戳。
- **`SnapshotConfig`**：可恢复的沙箱配置（resources、context、startup、runtime_versions、virtualization_mode、image_configs、volume_snapshots 等）。
- **`SnapshotManifest`**：已发布制品的清单，包含 backend、memory_virtual_size、rootfs_virtual_size、rootfs_layers、attached_drives、memory_layers、磁盘发布记录等。

运行时还有一个 **`SnapshotRuntimeManifest`**，把一次捕获的本地文件映射为可恢复运行时对象：`vm_state_path`、memory 的 `image_config_path` + layer chain、rootfs 的 layer chain、attached drives、volume drive slots、startup pack 等。发布后这些 layer refs 变成 repository 中的内容寻址层，本地路径让位于内容摘要和下载位置。

**Local vs Distributed：**

- `Local`：源节点 owner 持有本地快照句柄；不发布 manifest，不能带 name/alias。它服务于同节点的临时快照、测试和快速恢复，节点/进程之外不可见。
- `Distributed`：提交 `snapshot.json` 和层对象到 POSIXFS 或 OSS 仓库，可由 scheduler 路由到其他节点恢复；支持 `promote` 将 local 提升为 distributed。

### 2.2 创建快照的调用链

入口是 `POST /sandboxes/{id}/snapshots`（`src/api/impls/sandbox.rs` 的 `sandboxes_sandbox_id_snapshots_post`）。以下顺序综合了该 API handler、Orchestrator 和 Firecracker 适配层的实现；关键源码行号见第 7 节：

1. API 解析 `snapshot_type` 得到 `Local`/`Distributed`，解析可选 alias；Local 不允许名字。
2. Orchestrator 的 `capture_snapshot()` 先用 CAS 把沙箱从 `Running` 改成 `Snapshotting`；状态冲突会拒绝并发快照/删除等操作。
3. `FirecrackerSandbox::capture_snapshot()` 若检测到可写持久卷，先通过 envd 让 guest 文件系统 sync；然后向 Firecracker 发 `pause()`。
4. `capture_state_and_dirty_memory()` 调 Firecracker 的 `PUT /snapshot/create`，只生成 state-only **diff snapshot**；随后 `GET /vm/dirty-memory-ranges` 获取本次自上次清脏以来被写过的内存范围（含 host 虚拟地址、guest 内存镜像偏移、长度、memory_size）。
5. `write_snapshot()` 并行做两件事：
   - 把 dirty 内存范围读出来写成 **OverlayBD memory 层**；
   - 序列化/封存 rootfs 的 OverlayBD 可写 upper，形成新的只读 lower，并重新打开一个干净的可写 upper；额外盘同样处理。
6. 形成 `SnapshotRuntimeManifest`，在本地快照目录落地 `vm_state.bin`、`mem_image.json`、rootfs/drive 的 `image.json` 和层文件。
7. `FirecrackerSandbox::snapshot()` 在捕获完成后调用 `resume()` 恢复源沙箱；Orchestrator 再把状态从 `Snapshotting` 改回 `Running`。
8. API 层收集 `volume_snapshots`，调用 `SnapshotManager::publish_snapshot()` 提交 Local 或 Distributed 记录；Distributed 才生成 `snapshot.json`、上传层内容、发布到 P2P。

因此，**快照 API 的返回时间包含发布；但 VM 暂停窗口只覆盖步骤 3–6。** 发布失败回滚的是快照记录，不会把已恢复运行的源沙箱再暂停。

### 2.3 内存快照：dirty ranges → OverlayBD 层

关键实现位于 `src/sandbox/memory_snapshot/capture.rs`：

- `MemoryCaptureMode` 有三种：
  - **Sparse**：用于 ephemeral fork 或普通 local snapshot，优先缩短暂停时间；按稀疏方式写入、不压缩、不算 digest。
  - **LocalPrecompressed**：local snapshot 预压缩，后续 promote 跳过重新编码。
  - **Distributed**：为发布而编码；可压缩、可计算 digest，并会被发布到共享层仓库。
- `dirty_ranges_to_segment_mappings()` 将 Firecracker 返回的 4 KiB dirty range 转成 OverlayBD SegmentMapping；在后台 worker 中把 host virtual address 送到 `process_vm_readv` 读取，然后写入内存层文件。这里没有“写时复制”魔法，**这是显式的跨进程内存复制**。
- 上一份快照的内存层链继续作为新层的 lower；新快照只增加 dirty delta 层。恢复时把完整层链组合成一个只读 ublk 设备，Firecracker 再以 `BackendType::File` 映射。
- `capture_memory_snapshot()` 还会对 runtime 层做 compaction/digest 等整理，并返回新的 `SnapshotImageArtifacts`。大范围 snapshot 会为发布准备可读的层，而本地 fork 则用更轻的 sparse 捕获。

**dirty-page 清空策略（容易被忽略的细节）**

`clear_dirty_pages` 默认 **false**。一旦开启，AgentENV 会在成功快照后、恢复源沙箱前调用 Firecracker 的 `PUT /vm/dirty-memory-ranges/clear`，让下一轮只抓最近的 dirty 页。策略不是每次无脑清：

- 若当前 dirty 页与上一轮清过的 dirty 页重叠 ≥ `0.75`（`clear_dirty_pages_max_overlap_ratio` 默认值），会**跳过这次 CLEAR**，下一次再恢复清除，避免在高度稳定的大脏集上“每次清掉又立刻全部重脏”的抖动。
- 脏页集合为空、CLEAR 关闭、或 Firecracker 不暴露该接口时不执行。
- CLEAR 只能在快照数据已持久保留后调用；失败可能意味着 KVM dirty log 只清了一部分，调用方按终止性错误处理。

配套的 `track_dirty_pages` 默认 **true**，但 PVM 模式自动禁用；这解释了为什么 AgentENV 的增量能力在 KVM 是主线，PVM 仍是另一条兼容路径。

### 2.4 恢复与共享内存

从快照启动新沙箱时：

1. 解析快照记录，校验 `virtualization_mode` 与当前节点一致；
2. `SnapshotManager` 解析 content-addressed layers，生成 node-local 可运行 manifest；
3. 通过一个全局引用计数的 **read-only ublk 内存设备** 把多层 OverlayBD 内存镜像暴露为块设备。多个从同一快照启动的沙箱共享同一个 ublk 设备，直到最后一个使用者释放；
4. rootfs/额外盘由 OverlayBD 层链导出为新的可写 ublk 设备；上层来自快照层，下层是 fresh writable upper；
5. 创建新网络 slot/netns/TAP，启动 Firecracker，`PUT /snapshot/load` 时把内存后端设为 `File`，传入新 TAP 的 `network_overrides`、`resume_vm=false`、`track_dirty_pages=true`；
6. 设置 MMDS、磁盘限速，重新对齐 guest 时钟/设备状态后 `resume()`；`envd` 重新接入。

Firecracker 的 file-backed memory 是 `mmap(MAP_PRIVATE)`：只读页留存在共享的 page cache 中，第一次写时内核做页级 COW 分配到沙箱私有匿名页。**因此快照文件永远不被写，多个沙箱共享的是未修改的基线，不是可写内存。**

`resume` 同一沙箱和 `start from snapshot` 不同：前者用暂停记录的 `paused_state` 恢复原实例；后者用快照记录启动一个新 ID。对于有可写持久卷的快照，`volume_snapshots` 记录 layers、size、mount path、mode；启动后会创建独立卷并重新挂载。

### 2.5 Fork、删除与 GC

- **Fork**（`/sandboxes/{id}/fork`）：源短暂进入 `Forking`，内部用 `MemoryCaptureMode::Sparse` 捕获临时 snapshot，然后**先恢复源 sandbox**，再并发启动子副本。子副本继承内存/文件系统、网络策略、安全模式与资源规格；只读卷共享，可写卷逐 child CoW fork。每个 child 独立成功/失败；当前只保证同节点。子副本共享一个只读内存 ublk 设备，因此同一父快照的 fork 能复用 page cache。
- **删除快照**：API 只允许删除 `sandbox` 来源的 snapshot；模板记录要走 template API。删除是 metadata 层面的 retire + 异步 GC，GC 通过 snapshot pins 和 layer refs 判断是否还能物理删除层。快照独立于源沙箱，删除沙箱不会删除已创建的 snapshot。
- **没有 in-place rollback API**：AgentENV 的选择是 `start <snapshot>` 创建新沙箱；旧快照保留，不覆盖当前沙箱。

## 3. CubeSandbox：CubeCow + 整机内存镜像

### 3.1 两种用户可见模式与多种内部算法

`pkgs/snapshotmode/mode.go` 把用户可见模式收紧为两种：

- **`full`**：rootfs + guest memory + metadata。
- **`fs-only`**：rootfs + metadata，不含内存；用来做“文件系统冷启动”的快照，不能 rollback，也不作为下一轮增量内存的 base。

但内部传给 hypervisor 的 **`snapshot_type`** 还有四种：`soft-dirty`、`incremental`、`sparse-full`、`full` 以及（fs-only 的）无内存路径。它们不是用户可选的 mode，而是 `prepareCommitMemoryArtifact` 根据内存 lineage 自动选择的捕获算法。这一点很关键：**API 文档里的 Full / fs-only 和内部增量算法是两层概念**。

Cube 还有两条“拍快照”入口：

- **`CommitSandbox`**：从运行中沙箱创建可复用 snapshot/template。当前 shim 支持协调式 `SnapshotCapture` 时，冻结 VM → 提交 rootfs → 捕获内存 → resume；旧 shim 回退 legacy 路径，产物被记录为 `capture=live`。
- **Pause/AutoPause 的 `PauseToSnapshot`**：暂停路径（`UpdateCubeSandbox` 的 `pauseCow`）会为暂停生成一个 `pause_snapshot` 包，捕获内存和 rootfs 后停止 VM；resume 之后仍然回到同一个沙箱 ID。这是“暂停恢复”，不是“从快照启动新沙箱”。

**数据一致性标记**（`pkgs/snapshotmode/capture.go`）：`fs_frozen`（guest 冻结文件系统）、`vm_paused`（协调全量快照，VM 已暂停）、`live`（legacy 路径，rootfs 可能是在 guest 写入时 clone）。后者的 rootfs 在 JFS/Cubestor 上不能当作可冷启动的一致镜像。

### 3.2 内存快照：四层（实际是五档）退化

源码 `snapshot_base_memory.go` 的 `prepareCommitMemoryArtifact` 写得很清楚：

| Tier | 基对象 | `snapshot_type` | 触发条件 / 语义 |
|---|---|---|---|
| 1 | 上一次 snapshot 的内存对象 | `soft-dirty` | 正常增量路径：`FICLONE`/reflink base → 写 anon ∩ soft-dirty 页 → 得到完整逻辑镜像 |
| 2 | 最近一次 restore 的 base | `incremental` | 上一个 runtime snapshot 的 base 丢了，但“VM 上次从哪个 snapshot 恢复”的绑定还在 |
| 2b | 旧的沙箱自有内存盘 | `incremental` | 暂停 catalog 丢失但 legacy own volume 仍被证明是当前 restore base；只为迁移/旧版本兼容 |
| 3 | 新建空卷 | `sparse-full` | 没有任何可用 base：VMM 跳过未映射页与全零块，生成稀疏的完整镜像 |

最终写出的 `memory file` 都是**完整的 guest 内存镜像**：先 reflink/克隆 base（或者新空文件），再把本轮的 dirty 页覆盖进去；不是“只保存差分的补丁盘”。

#### soft-dirty 的真正细节

Cube 的 `soft_dirty.rs`/`memory_manager.rs` 比公开博客说的更细：

- soft-dirty 并不是在 boot/restore 时就 armed。`clear_refs(4)` 会遍历全部 PTE，在数 GiB guest 上是可观的暂停成本；因此第一次 snapshot 采用 **pagemap_anon 全集**（所有 CoW anonymous 页）写出，之后才 `probe + clear_refs(4)`，把下一轮窗口 arm 起来。
- 后续窗口里只导 **anon ∩ soft-dirty**：先排除 file-backed/未修改页，再用 soft-dirty bit55 过滤“自上次清零后写过”的页。没有 armed 就退化回 pagemap_anon。
- 若内核无 `CONFIG_MEM_SOFT_DIRTY`，探测失败就静默退到 pagemap_anon，不在用户 API 上变成错误。
- `pagemap_anon` 不是看“整个 pagemap 集合”：它从 `map_private` 恢复后的页里区分 file map page 与私有 CoW 匿名页，只有匿名页可能偏离 base。

注意：这个优化意味着 **第一张 full snapshot 的内存写入量可能大于后续 soft-dirty 轮次**；“增量”从第二轮才有真正的 per-cycle delta 意义。

### 3.3 磁盘与 VMM 状态

VMM 层（`hypervisor/vmm/src/vm.rs`）把 snapshot 拆成：

- `config.json`：VM 配置（CPU、内存、设备、磁盘/内存 URL）。
- `state.json`：整个 VMM 的迁移快照（vCPU/vGIC/virtio 等虚拟设备状态）。
- 内存镜像：由 VMM 的 `memory_manager` 按 `snapshot_type` 写：`full`、`sparse-full`、`pagemap_anon`/`incremental`、`soft-dirty`。
- 根文件系统：CubeCow 的 rootfs 快照对象。
- 用户态元数据：`sandbox_spec.json`、快照目录的目录结构、catalog 记录、资源信息和模板配置。

**协调式快照** 由 CubeShim `SnapshotCapture` 处理：在 Cubelet 准备 rootfs 提交的同时，Shim 冻结/pause VMM，并在整个 rootfs commit 期间保持冻结；Cubelet 用每 10 秒一次的 `snapshotFreezeLease` 续租，防止 shim 自行恢复。rootfs commit 完成后才 resume VM。协调式路径可以避免 legacy 路径里“rootfs 在 guest 仍在写时被 clone”的 torn 状态。

**fs-only**：不创建内存对象，不修改 memory lineage；改为进入 guest 冻结文件系统、提交 rootfs、thaw。代码用 `snapshotmode.Mode` 验证“fs-only 的产物里不能有 `state.json`/memory”。它更适合“只固化文件系统环境”的模板，不适合依赖运行中进程/内存状态的恢复。

### 3.4 恢复、回滚、克隆

- **从快照启动新沙箱**：从 snapshot catalog/rootfs/memory 对象解析并 clone 出独立 rootfs 工作卷；内存 VM 以只读快照文件 `MAP_PRIVATE` 映射。首次写页触发 CoW，后续写回到独立内存页；恢复的 vCPU/设备状态来自 `state.json`。
- **原地 rollback**：同一个 sandbox ID 回退到指定快照，rootfs 与内存恢复到点；可用于撤回失败的一步。`fs-only` snapshot 不能 rollback。
- **Clone / Fork**：
  - SDK `clone(n)` 是“snapshot(source) → create × N”的组合；
  - `fork(count)` 是服务端一次捕获、N 个从该捕获点启动的子沙箱；
  - 磁盘 extent / 内存文件页都由 CoW 共享，首次写时分裂；
  - 失败语义有区别：clone 倾向于整体失败并清理，fork 允许部分成功。
- **销毁与快照存活**：删除沙箱不删除用户显式创建的 snapshot；快照按引用/TTL/GC 回收。暂停态沙箱的 `pause_snapshot` 是另一类快照，可随暂停沙箱生命周期被清理。
- **跨节点**：本地 XFS 的 FICLONE 仅本机可见；跨节点需要 JuiceFS/Cubestor 等共享后端，并用快照的 `remote_status`/同步状态判断是否可恢复。Cubestor 下快照的 memory/rootfs 还有本地缓冲到共享层的上传与按需读取语义。

### 3.5 快照链、引用与 GC 的关键点

- 文档写“flat snapshot namespace”，指的是 **CubeCow 快照对象没有必须递归解析的 snap-of-snap 文件链**；但内存捕获内部仍有“上一次 snapshot”“上一次 restore base”这类 **lineage 绑定**，所以不是“每个 full snapshot 完全独立、无 base 也可达到同样的增量效率”。
- 删除快照对象要区分目录/catalog 删除与实际物理块释放：XFS/CubeCow 的 extent refcount 要等所有引用者失效；运行中的 sandbox 和 pause 包也会保持引用。
- Cube 的 snapshot TTL 到期时也不能无视运行中沙箱的引用；文档强调“过期不代表立刻释放磁盘空间”。AgentENV 同理：snapshot retire 和 layer GC 是两阶段。

## 4. 并排比较

| 维度 | CubeSandbox | AgentENV |
|---|---|---|
| 快照对象核心 | 快照目录 + catalog 条目 + CubeCow memory/rootfs 对象 + VMM state/config | `SnapshotRecord` + `SnapshotConfig` + `SnapshotRuntimeManifest`/`SnapshotManifest` + OverlayBD layers |
| 用户可见模式 | `full` / `fs-only` | placement: `local` / `distributed`（没有 fs-only 模式） |
| 内存捕获 | VMM 写完整内存镜像；内部 `soft-dirty`/`pagemap_anon`/`sparse-full` 自动选路 | Firecracker 只输出 state-only diff snapshot；AgentENV 取 dirty ranges 后 `process_vm_readv` 写 OverlayBD memory layer |
| 内存恢复 | 内存快照文件 `MAP_PRIVATE`，页级 CoW | 共享只读 ublk OverlayBD 设备 + Firecracker File backend → `MAP_PRIVATE` 页级 CoW |
| 根文件系统 | CubeCow snapshot（XFS reflink；JuiceFS/Cubestor 等后端各有 clone 语义） | OverlayBD rootfs 层链，seal live upper + open fresh upper |
| 暂停窗口 | 冻结 VM + rootfs commit + 内存写；协调式/legacy 两种顺序 | Firecracker pause + state snapshot + dirty 读取/写层 + rootfs 封存 |
| 原位回滚 | 支持，同 sandbox ID | 无公开 in-place rollback；从 snapshot 新建沙箱 |
| Clone/fork | SDK `clone`（组合）；服务端 `fork` | 服务端 `/fork`；Sparse 临时捕获后并发恢复子沙箱 |
| 跨节点 | XFS 本地；JuiceFS/Cubestor 共享后端 | 仓库（POSIX/OSS）+ scheduler；本地快照不可跨节点 |
| 发布/回收 | catalog、template center、snapshot TTL/GC；Cubestor 后台上传 | SnapshotManager 的 commit/promote/retire、pins、Repository GC、P2P 加速 |
| 外部状态 | 网络/凭据等需外部重建 | 网络用 `network_overrides` 重绑，MMDS 刷新；其他外部状态不在快照内 |

**两种路线各自强调的优化点：**

- **Cube：文件系统 + VMM 集成。** 根文件系统和内存镜像都尽量利用 XFS reflink/JuiceFS 的块级 CoW；snapshot 捕获与 CubeShim 的 freeze lease 配合，显式处理 rootfs/memory 的一致顺序。
- **AgentENV：块层 + 内容寻址。** 所有快照内容都归约成 OverlayBD layer digests 和 manifest，便于跨节点分发、压缩、去重和从任意历史层恢复。内存恢复用 ublk 共享设备，目标是把多个同源沙箱的只读 page cache 复用起来。

## 5. 真正的时间成本在哪里

### 5.1 暂停关键路径

从代码看，`capture_snapshot` 的暂停区间包含：

1. `pause()` 本身（vCPU 退出、设备暂停）；
2. 产生 Firecracker state-only snapshot（`vm_state.bin`）或 Cube `state.json`；
3. 读 dirty ranges / 扫描 pagemap，`process_vm_readv` 或内存文件写入；
4. 封存 rootfs upper、额外盘/卷，构建层/manifest；
5. 解冻/resume（AgentENV `snapshot()` 中显式 resume；Cube 协调路径类似）。

**不在暂停区间**：snapshot record 的仓库发布、对象存储上传、P2P 广告、数据 GC；这些都要等源沙箱恢复后异步/顺序做。因此“创建快照 API 延迟”应拆成 `pause_time + publish_time`。用“API 返回 100ms”来描述快照时，要确认测的是哪一段。

### 5.2 “零拷贝”的准确边界

- **时间上最便宜**的是目录操作、reflink 的 extent 元数据、OverlayBD 层引用、copy-on-write mapping 建立；
- **非零成本**的是内存脏页扫描、`process_vm_readv` 拷贝、压缩编码/digest、把上层封存并重新打开、`fsync`/sync，以及 rootfs/JuiceFS 的元数据操作；
- **恢复后首次写**会产生缺页/CoW，这就是为什么“克隆后立刻写巨量内存”与“只读启动”表现不同；
- 多个克隆共享 page cache 是收益，但如果某个 clone 大量写，会把共享页复制成私有页，宿主内存使用量上升。

### 5.3 性能实验应该怎么拆

- **pause time**：`pause → memory captured → disk sealed → resume`；分别记录 memory scan、memory copy、rootfs commit、state snapshot 时间。Cube 的 `pauseStageTimings` 源码里已有 `VMMPauseWriteSyncMS`、`RootfsCloneMS`、`MemoryFreezeMS` 等细分字段，可直接观测。
- **publication time**：层压缩/digest、S3/POSIX 写入、`snapshot.json` 提交、P2P 广播。
- **restore TTFR**：snapshot load、rootfs 打开、memory ublk 设备复用、Firecracker mmap、首次缺页。
- **fork fanout**：source 暂停窗口、子副本并发启动 p95、page-cache 命中、共同 layer 的 I/O 复用。
- **长期 checkpoint**：开启 `clear_dirty_pages` 前后的 dirty 页数量、磁盘增量、CLEAR 耗时和 overlap policy 的抖动。

## 6. 重要边界与风险

1. **网络、时钟、秘密**：快照包含内存中的 secret/token；恢复后网络连接不会保留，AgentENV 通过 network_overrides 给新 tap，Cube 需要新网络配置。guest 时间、RNG、外部数据库的一致性不属于“快照正确性”的自动保证。
2. **完整一致性的前提**：full snapshot 必须暂停 guest 后再提交 rootfs 与 memory；如果使用 Cube 的 legacy/live 路径，产物会标记 `live`，在 JFS/Cubestor 上不能当作可冷启动的一致根文件系统。
3. **增量路径依赖 base 的真实身份**：Cube 用 runtime base、restore base 等 lineage 记录，防止“复用了一个已经不属于当前 VM 的 base”；AgentENV 用 memory layer chain，`clear_dirty_pages` 必须与“当前 baseline 是否已持久保留”严格同步。任意一侧删除/回滚/重启后失去 binding，必须降级 full/anon 捕获。
4. **Local snapshot 不是持久共享快照**：AgentENV local snapshot 绑定 owner node/进程，`promote` 前不能跨节点；不要把 local 的快速结果当成跨机备份。
5. **`SnapshotConfig` 里的 runtime_versions / virtualization_mode 是恢复契约的一部分**：版本不一致、KVM/PVM 模式不一致时不能直接恢复；snapshot 不是纯粹的文件系统镜像。
6. **物理 GC 是两阶段**：删 snapshot 记录与删 layer 数据不是同一个动作；运行中的 sandbox、pause 包、模板、共享 base 都可能 pin 住 layer，必须看 pin/refcount 而不是只看到目录消失。
7. **快照不是备份**：本地 XFS/CubeCow 快照与源数据分享故障域；AgentENV 的 Distributed 才是把对象提交到仓库并供跨节点使用的模式，但仍需考虑仓库自身的复制/备份策略。

## 7. 关键代码导读（截至上述 commit）

| 主题 | 位置 | 看什么 |
|---|---|---|
| AgentENV 快照 API | `src/api/impls/sandbox.rs` L2126–L2275 | 选择 placement、调 capture、发布 snapshot |
| AgentENV 生命周期 | `src/orchestrator/service.rs` L2010–L2161 | Snapshotting 状态、并发与失败处理 |
| AgentENV VMM 快照接口 | `src/sandbox/firecracker/instance.rs` L549–L645 | state-only diff snapshot、dirty ranges、`snapshot/load` |
| AgentENV 捕获主流程 | `src/sandbox/firecracker/sandbox.rs` L952–L1295 | pause、write_snapshot、resume、dirty ranges、rootfs seal |
| AgentENV 内存层 | `src/sandbox/memory_snapshot/capture.rs` L93–L120、L329–L610 | 三种捕获模式、dirty range→OverlayBD layer、process_vm_readv |
| AgentENV dirty 策略 | `src/sandbox/firecracker/clear_policy.rs` L1–L64 | 75% overlap threshold、清 KVM dirty log 的时机 |
| AgentENV 恢复 | `src/sandbox/firecracker/sandbox.rs` L1880–L2012、L2249–L2308 | ublk 内存设备、snapshot load、network override、resume |
| AgentENV Fork | `src/sandbox/firecracker/sandbox.rs` L371–L439 | Sparse 捕获、源 resume、子副本启动 |
| AgentENV 对象模型 | `crates/domain/src/snapshot/record.rs` L93–L199；`src/snapshot/manifest.rs` L23–L58 | SnapshotConfig、SnapshotManifest、RuntimeManifest |
| Cube 模式定义 | `pkgs/snapshotmode/mode.go` L19–L25、L68–L73；`capture.go` L12–L88 | full/fs-only；capture live/fs_frozen/vm_paused |
| Cube 用户快照主流程 | `Cubelet/services/cubebox/template_ops.go` L32–L440 | CommitSandbox、协调路径、resume、publish |
| Cube 内存退化策略 | `Cubelet/services/cubebox/snapshot_base_memory.go` L348–L480 | 四档/五条路径的选择与 fallback |
| Cube 软脏实现 | `hypervisor/vmm/src/soft_dirty.rs` L7–L55；`memory_manager.rs` L2360–L2622 | lazy arm、anon ∩ soft-dirty、pagemap_anon、clear_refs(4) |
| Cube VMM 快照 | `hypervisor/vmm/src/vm.rs` L2940–L3012 | config.json/state.json 写入、memory snapshot 触发 |
| Cube pause 路径 | `Cubelet/services/cubebox/pause_cow.go` L374–L822 | PauseToSnapshot、冻结、rootfs clone、catalog 发布 |
| Cube 冻结协调 | `Cubelet/services/cubebox/snapshot_shim.go` L115–L164、L210–L227 | SnapshotCapture payload、freeze lease |
| Cube 快照说明 | `docs/zh/guide/snapshot-rollback-clone.md`；`docs/zh/blog/posts/2026-06-25-cubesandbox-snapshot-clone-rollback-deep-dive.md` | 用户 API 与设计概述 |
| AgentENV 文档/架构 | `docs/src/internals/architecture.md`；`docs/src/concepts/snapshots/` | 分层存储、ublk 共享内存恢复、快照语义 |

## 8. 主要参考

- [CubeSandbox 快照、回滚与克隆指南](https://docs.cubesandbox.com/zh/guide/snapshot-rollback-clone)
- [CubeSandbox 快照/克隆/回滚技术深潜](https://docs.cubesandbox.com/zh/blog/posts/2026-06-25-cubesandbox-snapshot-clone-rollback-deep-dive)
- [CubeSandbox v0.9.0 更新日志](https://github.com/TencentCloud/CubeSandbox/blob/master/docs/zh/changelog/v0.9.0.md)
- [CubeSandbox Cubestor 跨节点存储架构](https://docs.cubesandbox.com/zh/architecture/cubestor-storage)
- [AgentENV 架构文档：OverlayBD、ublk、内存快照恢复](https://kvcache-ai.github.io/AgentENV/latest/internals/architecture.html)
- [AgentENV Snapshot 文档](https://kvcache-ai.github.io/AgentENV/latest/concepts/snapshots/index.html)
- [AgentENV 固定 Firecracker 版本](https://github.com/kvcache-ai/AgentENV/blob/d16ce71a26618da4c97a961f6a4bb73dab1c8695/config/deps_manifest.toml)
- [Firecracker Snapshotting 文档](https://github.com/firecracker-microvm/firecracker/blob/main/docs/snapshotting/snapshot-support.md)
