# QEMU、Cube Sandbox、AgentENV：底层虚拟化与沙箱生命周期机制对比

> 口径：把“地层虚拟化”按“底层虚拟化”理解。资料核对时间：2026-12-17。  
> 版本：QEMU upstream 文档（master，文档页标注 11.2.50）；CubeSandbox v0.9.0（2026-12-11）；AgentENV v0.2.7（2026-12-04）及其最新文档/主线源码。2026-12-17 补记 ARM64 CPU 特性、外设直通与硬件联合优化专题。
> 说明：三者不在完全相同的产品层级。QEMU 是通用 VMM/虚拟化工具箱；CubeSandbox 和 AgentENV 是已经封装了调度、存储、网络、API 和快照的沙箱平台。

## 1. 结论摘要

1. **QEMU 提供的是机制，不是沙箱对象模型。** 它有磁盘 CoW（qcow2 backing file）、qcow2 内部快照、块设备快照、VMState/迁移流和 qemu-img，但没有“模板”“沙箱”“快照仓库”“克隆策略”这些一等对象。模板和完整生命周期要由 libvirt、云平台或自研编排层组合。
2. **CubeSandbox 是“快照优先”的全栈沙箱。** 模板本质上是预热后的整机快照；启动主要是在 KVM MicroVM 中恢复该快照；磁盘用 XFS reflink（新版本还有 Cubestor），内存用 `mmap(MAP_PRIVATE)` 的文件页共享，并用 pagemap/soft-dirty 做增量内存快照。克隆就是“一次快照 + N 次从快照创建”，另有服务端 `fork`。它还把回滚做成原地 API。
3. **AgentENV 是“Firecracker + OverlayBD + ublk”的快照/分叉运行时。** 模板被定义为一个已提交快照的别名。快照时 Firecracker 只导出 VM 状态差分，AgentENV 通过 KVM dirty tracking 得到脏内存范围，用 `process_vm_readv` 读出并压成 OverlayBD 层；恢复时多个沙箱共享一个只读内存 ublk 设备，Firecracker 以 file-backed memory `MAP_PRIVATE` 映射，写时产生私有页。`fork` 是同机一等 API。
4. **真正的分水岭是“内存状态”能不能被共享、增量和复制。** 三者的磁盘快照/克隆都可以接近 O(1) 元数据操作；但 QEMU 的标准路径是把 RAM/VMState 写成迁移流或 qcow2 内部快照，Cube 和 AgentENV 则把 RAM 做成了可共享基线 + 页级 CoW + 分层增量的持久对象。
5. **“零拷贝”不等于没有成本。** 首次写触发缺页/CoW，快照链需要压缩和 GC，跨节点需要传输 dirty blocks；XFS reflink 的父文件和子文件是不同 inode，旧 inode 的热 page cache 不能自动复用，这也是 Cube 的 Cubestor 设计 `FOLLOW` 的原因。

## 2. 三者所处的层次

| 项目 | 当前口径 | 虚拟化基座 | 在生命周期中的角色 |
|---|---|---|---|
| QEMU | upstream 文档，2026-12-17；master 文档标注 11.2.50 | KVM/TCG + QEMU 设备模型；qemu-img、QMP、QGA | 通用机器模拟器和 VMM 原语；上层自己做模板、调度、快照目录、生命周期与 GC |
| CubeSandbox | v0.9.0；源码 master 提交 `3cc39f6` | KVM + CubeHypervisor（Rust VMM，Cloud Hypervisor/rust-vmm 系）、CubeCoW/Cubestor、CubeVS/eBPF、containerd shim | E2B 兼容沙箱平台，有完整 Template/Snapshot/Sandbox/Rollback/Fork 对象 |
| AgentENV | v0.2.7；源码 main 提交 `505d16e` | Firecracker microVM（KVM；可选 PVM）、OverlayBD + ublk、envd | E2B 兼容运行时，有 Template（快照别名）、Snapshot、Fork；偏重存储分层和规模化分发 |

QEMU 官方把自己描述为“通用开源机器模拟器和虚拟化器”：可纯软件模拟整台机器，也可配合 KVM、Xen、Hypervisor.Framework 让 guest 直接跑在 CPU 上。CubeSandbox 和 AgentENV 则都基于 Linux KVM，把“恢复一个已经预热过的 MicroVM 快照”当成热启动主路径。

## 3. 六类操作的横向对照

| 生命周期操作 | QEMU（原语层） | CubeSandbox | AgentENV |
|---|---|---|---|
| **模板创建** | 无模板对象。典型做法：基础 qcow2 镜像 + backing overlay、cloud-init/sysprep；若要连内存一起保存，用 `savevm` 或 block snapshot + migration | OCI 镜像 → rootfs → 临时 MicroVM 启动 → HTTP 探针 2xx → 暂停并保存整机快照 → 发布模板；也支持从运行中沙箱提交模板 | OCI 拉取或 Dockerfile（BuildKit 在临时 microVM 内）→ 启动并执行/等待 ready 命令 → 捕获快照 → 模板 ID 作为快照别名；`--cold` 可直接从 OCI 启动 |
| **沙箱启动** | 冷启动走 KVM/VMM 初始化并引导 guest；热启动用 `-loadvm`、`-incoming`/`migrate-incoming` 载入状态；无调度器、无沙箱对象 | CubeMaster 调度 → Cubelet 派生 rootfs → CubeShim/containerd 创建 → CubeHypervisor 恢复快照；本地 XFS 用 FICLONE，Cubestor 用本地 COW 视图 + 共享层按需拉取 | API → orchestrator → Firecracker；rootfs/extra drives 经 ublk+OverlayBD；内存经只读共享 ublk 设备作 file backend；`snapshot/load` 后改网卡名再 resume |
| **创建快照** | qcow2 内部快照（切换 active L1，可选 VMState）或外部块快照 + 迁移流；Linux 上可另加 QGA `fsfreeze`。全盘/全内存一致性由上层串起来 | 暂停 VM；磁盘 XFS reflink；内存把“基线 + 脏页”写成新层，支持 Full/Incremental/SoftDirty 及 fs-only；Cubestor 下先本地返回，再后台增量上传共享层 | 暂停 VM；Firecracker 差分状态快照；KVM dirty tracking + `process_vm_readv` → OverlayBD 内存层；rootfs/磁盘 seal 出只读层并重开可写 upper |
| **从快照恢复** | 内部快照 `loadvm`；或新 QEMU 加载磁盘 overlay + 迁移流；机器类型、设备拓扑、CPU、RAM 必须匹配。没有对象化的快照仓库 | 从快照新建沙箱（新 ID，rootfs clone + 内存 COW 基线），或对同一沙箱 `rollback`；跨节点要求 `remote_status=ready` 且 CPU/内核兼容 | 从快照新建沙箱，或 `resume` 同一个 paused 沙箱；多个沙箱共享只读内存 ublk 设备，Firecracker 私有映射 COW；加载时覆盖网卡名并刷新网络/MMDS |
| **沙箱销毁** | QMP `quit`、`device_del`、`blockdev-del` 等；overlay、backing 链、网络设备和快照清理都由上层负责，没有内置生命周期策略 | `kill`/DELETE 进入不可逆销毁；停 VMM、释放 TAP/eBPF/网络资源、删除可写 COW 卷；快照独立存活并按引用/GC 清理；暂停态删除不唤醒 VM | 删除状态锁、停 VMM（SIGTERM，超时 SIGKILL）、释放 ublk/TAP/网络命名空间及内存引用；快照独立存活；未引用的 OverlayBD 层由 GC 回收 |
| **沙箱克隆** | qcow2 overlay 给每个克隆一份可写磁盘，但每个 VM 要自己载入 VMState/RAM；没有内建的“运行中整机 fork”；block jobs 可做复制/合并 | `clone` = 快照 + N 次 create，SDK 侧编排；`fork` 是服务端一次调用；磁盘 extent 与内存页 CoW 共享；支持并发，失败语义可全成全败或逐子项独立 | `fork` 同节点服务端调用：一次捕获，N 个子沙箱并行恢复；共享只读内存层；可写卷分别 COW，只读卷共享；子项独立成败 |

## 4. 分项机制分析

### 4.1 模板创建

**QEMU：没有“模板”这个 API。**

qcow2 的 backing file 是 QEMU 原生且最常用的“基础镜像 + 写时复制覆盖层”：`qemu-img create -f qcow2 -b base.qcow2 -F qcow2 overlay.qcow2` 产生的 overlay 只记录相对 base 的差异。读未分配簇时回落到 backing file；当共享簇引用计数大于 1 时，写入先做 CoW。该机制廉价、成熟，但它只解决**磁盘**模板。

若要“模板自带运行态”，可用 qcow2 内部快照（`savevm`/`snapshot-save`）连同 RAM 和虚拟设备状态一起保存，或把块快照和迁移流组合成外部快照。但 QEMU 不负责模板版本、分发、预热、去重、过期和调度。实际平台通常用 cloud-init/sysprep 准备基础盘，或基于 libvirt 的卷/快照 API 自建模板层。

**CubeSandbox：模板是“预热后的整机时间点”。**

官方流程是：拉取并展开 OCI 镜像为 rootfs；启动一个临时 MicroVM，按镜像入口启动应用；**等 HTTP 探针返回 2xx**（不是进程一启动就拍）；暂停 VM，同时保存内存和磁盘状态；注册为模板。这样创建返回时探测端口已经能服务，不需要调用方再等应用初始化。因为模板包含内存/设备状态，所以模板创建不只是 `docker export` 或 ext4 打包。

Cube 也支持把运行中的沙箱直接提交为模板。模板制品由 Template Center 管理，v0.9 进一步收窄 rootfs 内容指纹、跳过重复 hash 并支持经 S3 预签名 URL 直传节点。最终模板可以有不同 CPU/内存/启动命令版本，但来自同一 rootfs 时可以复用底层制品。

**AgentENV：template 是 API 层，snapshot 是持久层。**

AgentENV 文档明确说“Templates are stored as snapshots；template ID 是解析到一个已提交快照的别名”。`aenv pull` 从 OCI 制作模板；`aenv build` 在临时 MicroVM 中运行 BuildKit，构建、转换并捕获模板。两种路径都支持启动/就绪命令：在临时沙箱内执行启动命令，轮询 ready 命令成功后，再捕获完整快照（内存、VM 状态、rootfs）。`aenv start --cold <oci-image>` 则绕过模板，直接从镜像冷启。

**对比要点：** QEMU 的模板默认是磁盘基镜像；Cube 和 AgentENV 的模板默认是已提交的整机快照（AgentENV 在实现上直接把它叫 snapshot）。因此后两者“创建沙箱”天然等价于“恢复模板快照”。

### 4.2 沙箱启动

**QEMU：冷启动是完整机器引导，热启动是状态装载。**

普通启动由 QEMU 创建 KVM VM、分配 RAM slot、创建 vCPU、建立 virtio/模拟设备并引导 guest。KVM 让 guest CPU 直接执行；不开启 KVM 时则用 TCG 软件模拟。

热启动有两条典型路线：

- 内部快照：`-loadvm <tag>` 或 QMP/HMP 的 load 动作；
- 外部快照：新 QEMU 进程挂上位于快照点的磁盘 overlay，同时用 `-incoming defer` + `migrate-incoming` 载入 VMState/迁移流。migration stream 包含 RAM、CPU 和设备状态。

这条路径没有“选节点、准备 rootfs、拿内存基线、换新 TAP、刷新元数据”的产品化流程。QEMU 也提供越来越好的“按需恢复”：master 文档的 Fast Snapshot Load 用 **mapped-ram + postcopy + userfaultfd**，先恢复必要设备状态，RAM 页在 guest 首次访问时从快照文件加载；当前限制包括仅 Linux、不支持 vhost-user、与 multifd 不兼容。

**CubeSandbox：启动的主路径是“复制卷元数据 + 恢复内存快照”。**

API → CubeMaster → Cubelet → CubeShim（containerd Shim v2）→ CubeHypervisor。Cubelet 从模板准备 rootfs 的独立工作卷；本地 XFS 后端通过 CubeCoW/FICLONE 做 O(1) 克隆，CubeHypervisor 再恢复预热的 vCPU/设备/RAM 状态。内存镜像用 `mmap(MAP_PRIVATE, fd=memory_image)` 建立映射，不先 `read` 整份 RAM；只有 guest 真正访问才缺页，首次写才分裂成该 VMM 的匿名私有页。

使用 Cubestor 时，热路径拆成两层：运行时读写落在节点本地 XFS，模板/快照完整基线在共享存储；首次读 miss 按块拉取并回填本地缓存。同节点恢复还会保留内存块设备、用 `FOLLOW` 通过父卷文件描述符读取未改写块来复用父 inode 的页缓存。跨节点前必须确认快照已 `remote_status=ready`，且目标节点 CPU/内核兼容。

**AgentENV：启动同样以“恢复”为主，但存储走 OverlayBD/ublk。**

模板启动时，rootfs 被接成 ublk 暴露的 OverlayBD 设备，只读下层 + 新可写 upper。内存则创建一个只读 ublk 设备，内容由多个 OverlayBD 内存层叠成，作为 Firecracker 的 `BackendType::File` memory backend；Firecracker mmap 它并按 `MAP_PRIVATE` 做 CoW。相同快照产生的多个沙箱通过引用计数共享同一个内存 ublk 设备和宿主 page cache。

恢复顺序包括：创建 rootfs/额外盘设备、准备新网络 slot、在目标 netns 启动 Firecracker、`snapshot/load` 时提供新 TAP 的 `network_overrides`、重设 MMDS、重新对齐磁盘限速，最后 `resume`。可选优化是预启动的 Firecracker 进程/网络 slot 热池和 ublk 设备热池。冷启动 OCI 是另一条路径：直接引导 guest，并用 overlaybd 按需加载镜像块。

**对比要点：** Cube 和 AgentENV 的“从模板启动”已经把 CPU、内存、设备和已预热应用状态都恢复到某个时间点；QEMU 需要你组合 `-loadvm`/`-incoming`、磁盘 overlay 和外部调度。QEMU 的通用性使其可恢复任意设备模型，代价是快照兼容性更强依赖 machine type/device topology。

### 4.3 创建快照

这一节的关键不是“写一份 RAM”，而是让**可写磁盘、guest RAM、vCPU/设备状态**处于同一个逻辑时间点，并能被存储引擎廉价复用。

**QEMU：两条标准路线。**

1. **qcow2 内部快照。** qcow2 的“snapshot”本质是切换 active L1 table 并保留另一套映射；复制 L1 表、增加所有可达 L2/簇的引用计数，之后 guest 写共享簇会触发 CoW。`savevm`/`snapshot-save` 还会把 VMState（RAM、CPU、虚拟设备）写入镜像。QMP `snapshot-save` 要指定 `vmstate` 所在的块节点，**强烈建议** `devices` 包含全部可写设备节点，并提醒保存期间 guest CPU 可能停止。它要求磁盘格式支持内部快照，qcow2 是最典型选择。
2. **外部快照。** `blockdev-snapshot`/`blockdev-snapshot-sync` 把新的 qcow2 overlay 安装为当前活动层，旧的顶层成为 backing；块层快照只覆盖磁盘。内存/设备状态再经迁移流写到文件（例如 `migrate file:/path` + mapped-ram），再用新 VM 载入。QEMU 的 migration 使用 dirty tracking 做迭代传输，`mapped-ram` 还能让每页在文件中有固定偏移、跳过零页并支持并行写；但这些是内存快照的存储/传输格式，不等于 Cube/AgentENV 那种跨快照共享的持久内存图层。

一致性需要编排层把各盘纳入同一快照点，暂停 vCPU，在需要时通过 QEMU Guest Agent `guest-fsfreeze-freeze` 冻结文件系统、刷盘，再快照，最后解冻。QEMU 自身没有自动把“暂停 → 所有盘 → 内存 → 释放”做成一个原子产品事务。

**CubeSandbox：文件级 reflink + 页表级增量内存。**

- **磁盘**：XFS `FICLONE` 只复制 extent 元数据并增加引用计数，不在快照时复制几十 GiB 数据。CubeCow 还把快照做成扁平命名空间：快照文件放在祖先卷目录、`origin_volume` 指向最终祖先，不形成需要递归解析的 snap-of-snap 链；删除中间快照只是 unlink，物理块由 XFS refcount 决定何时释放。
- **内存**：VMM 的 RAM 是快照内存文件的 `MAP_PRIVATE` 映射。只读访问停留在共享文件页；首次写产生该 VMM 私有的匿名页。因而进程的匿名页集合就近似“从该快照启动后写过的页”。
  - **Incremental**：读 `/proc/<pid>/pagemap`，选 present ∧ anonymous 的页；它反映累计写过的页，可能随运行时间变大。
  - **SoftDirty**：在上述集合上再要求 soft-dirty bit55=1；快照后写 `/proc/<pid>/clear_refs`（4）重置，从而得到“自上次复位以来写过”的页。要求 `CONFIG_MEM_SOFT_DIRTY`，复位需要暂停 guest 以免漏记，代价是全量页表扫描；不支持时降级到 Incremental，再不行降级 Full。
  - v0.9 还对全量内存快照跳过未映射页和全零页。快照的内存文件仍保留完整 guest 物理地址布局，未覆盖的偏移继承基线层。
- **fs-only 快照**：不保存内存，用冻结/解冻文件系统的路径拍照，调用期间 guest 继续运行；从它启动是冷启动，不能 rollback 到 fs-only。
- **Cubestor**：本地快照点和元数据先完成并让 API 很快返回，同时将状态标为 `remote_status=inprogress`；后台只同步真正改写的块到共享层，完成后才是 `ready`。销毁沙箱不走这次上传。

**AgentENV：VMM 脏日志 → OverlayBD 层。**

- 先暂停 Firecracker。Firecracker 生成 **state-only diff snapshot**（`vm_state.bin`）；在启动时开启 `track_dirty_pages`，通过 KVM dirty tracking 获得本 VM 已写过的内存范围。AgentENV 通过扩展接口取 dirty memory ranges，再用 `process_vm_readv` 从 VMM 进程虚拟地址读取这些范围，按 4 KiB 页/512 B 扇区映射写成 **OverlayBD memory layer**；之前的 snapshot 层继续作为只读下层。因此“增量”发生在内存层，不是全盘复制。
- 根文件系统和额外盘调用 `capture_disk_snapshot`：把活动的 OverlayBD 可写 upper seal 成新的只读 lower，再打开一个新的可写 upper（“restack”），从根上实现磁盘快照/后续写入隔离。
- 快照最终由 runtime manifest 和快照配置共同描述：manifest 记录 `vm_state.bin`、内存层链、rootfs 层链、attached drives 和卷设备槽位；快照配置另行保存启动命令、环境、资源和卷挂载等。产物提交到节点本地或共享快照仓库（POSIXFS 或 OSS；可选 P2P 加速）。
- 一个容易误读的点：当前主线配置中 `clear_dirty_pages` 默认 **false**。只有开启后，才在内存快照提交后清 KVM dirty log 并推进运行时基线，使下一次只导出新的脏页；开启前，脏日志会累积。也就是说“架构上的分层增量能力”和“默认是否每次只传增量”要分开看。

**对比要点：** QEMU 以 qcow2/迁移流为中心，适合通用 VM，但快照内存通常是完整镜像或文件流；Cube 以 XFS reflink + Linux 页表语义识别增量；AgentENV 以 FC/KVM dirty ranges + 用户态 OverlayBD 层 + ublk 为中心。后两者的内存快照是可长期保存、可堆叠、可跨节点复用的持久块层。

### 4.4 从快照恢复

先区分两个容易混淆的动作：**从快照新建一个实例**，以及**把已有沙箱原地回滚**。

**QEMU**：内部快照可以用 `loadvm` 原地恢复；外部快照要在新 QEMU 进程上挂 overlay，并用迁移流恢复状态。恢复不是“把某个文件解压回来”这么简单：机器类型、CPU 型号/特性、设备拓扑、RAM 大小、ROM/固件和快照版本必须匹配，否则 VMState 可能无法加载。每恢复一份都要有独立的可写盘层和独立的 RAM 映射。QEMU 自身没有快照仓库、引用计数、租约、跨节点分发和权限模型。

**CubeSandbox**：从快照 `Sandbox.create(template=snapshot_id/name)` 会产生**新** sandbox ID。Cubelet 为它派生 rootfs 工作卷（reflink 或 Cubestor clone），内存以只读快照文件/MAP_PRIVATE 作为共享基线；恢复后写入只影响该沙箱的私有匿名页和 rootfs 可写上层。`rollback(snapshot)` 则是在**同一个沙箱 ID**上原地回到快照点的文件系统和内存状态。

跨节点恢复依赖共享后端：默认本地 XFS 不具备跨节点共享；JuiceFS 或 Cubestor 才提供共享基线。Cubestor 下还要经过待完成恢复占用/`remote_status`、CPU/内核兼容、`prepare` 节点、clone rootfs、按需 fetch 等步骤。任何节点只要没有释放旧 VM 的引用，GC 就不能简单回收快照。

**AgentENV**：`start <snapshot>` 是新建独立 sandbox，`resume` 是恢复同一个 paused sandbox（保留 ID）。在 `from_snapshot` 路径里，内存层被组合为只读 ublk 设备，多个子实例可共享该设备并由内核页缓存共享；Firecracker 以 file memory backend 映射并做私有 CoW；rootfs 按快照的层链创建新可写 upper。恢复时必须替换/重连新网卡（`eth0` 对应新 `tap0`）并刷新 MMDS，因为快照里的网络设备名或宿主 TAP 在另一个节点/另一个时间点通常已失效。公开文档没有提供 Cube 那种通用的原地 rollback API；旧快照的主要用途是从它派生新沙箱。

**对比要点：** 三者恢复都要解决“磁盘可写层隔离”。Cube 和 AgentENV 把**不可变只读内存基线共享、页表/块层写时复制**做成产品核心；QEMU 的标准路径是把迁移流写回每个 VM 的私有 RAM。QEMU 新主线的 Fast Snapshot Load 已在用 userfaultfd 补齐大快照的按需换页，但仍不是“多个沙箱共享一份内存基线”的快照仓库。

### 4.5 沙箱销毁

**QEMU**：QMP `quit` 让 QEMU 进程退出；热拔出设备用 `device_del`、`blockdev-del` 等。QEMU 不会自动清理你创建的 overlay、backing 链、网络 tap 或外部快照文件；`qemu-img` 文档还特别警告不能修改正在被 VM 使用的镜像。哪些层被谁引用、何时可删，是上层的事。这是“原语型”与“平台型”差异最明显的一处。

**CubeSandbox**：`kill`/DELETE 是不可逆的。运行态直接停止 VMM 并释放 CPU/内存、TAP/eBPF/网络映射、可写 COW 卷和本地工作目录；已暂停沙箱的 DELETE 不唤醒 VM，只清理暂停快照和元数据。用户显式创建的 snapshot 生命周期独立，源沙箱被删不会使快照失效；快照由引用计数 + TTL/GC 回收，活跃沙箱会阻碍物理释放。Cubestor 文档明确：直接销毁不触发向共享层同步，避免为将删数据做无谓上传。

**AgentENV**：删除路径把状态从 Running/Paused 切到 Killing，停止上层 handle，并释放 volume owner、ublk 设备、TAP/网络命名空间、内存映射和镜像 cache pin；然后移除元数据。运行态若有可写卷，删除前需要 freeze/snapshot volumes。`stop()` 先 SIGTERM，超时后 SIGKILL；暂停态删除直接删持久化记录和运行时 artifacts，不重启 Firecracker。已创建 snapshot 不受影响，仍由 SnapshotManager/GC 按引用回收。

**对比要点：** QEMU 只有“退出进程和删设备”的机制；Cube/AgentENV 把销毁定义成带引用释放的资源事务，并且都区分“删除沙箱”与“删除快照”。

### 4.6 沙箱克隆

**QEMU**：

- 磁盘的廉价克隆用 qcow2 overlay（backing file）实现；多个克隆分别有独立可写层，共享只读基础层，写时 CoW。
- 需要独立副本时，用 `qemu-img convert`；在线数据搬运有 block-stream/commit/mirror/backup。`blockdev-backup` 的 point-in-time 是命令启动时刻；dirty bitmap 可做增量备份；`block-commit` 把 overlay 合入 base，`block-stream` 把 base 拉进活动层；注意文档强调原始 overlay 不会被自动删除。
- **运行中整机克隆不是 QEMU 的现成原语**。你需要先得到磁盘快照 + VMState 快照，然后为每个副本启动一个新 QEMU 并分别加载状态/RAM。可以借迁移流做到，但每个副本的 RAM 是独立加载的，QEMU 没有把“所有克隆共享同一份只读内存基线”的 API 化设计。

**CubeSandbox**：

- 低层可以理解为 `snapshot(source) → create × N`。SDK 的 `clone(n)` 就是这样编排的客户端侧组合；临时快照在最后一个克隆被杀后清理；失败语义是全成全败（回滚已建兄弟）。
- 当前文档还提供 `fork(count)` 的服务端原语：一次 RPC、对源只捕获一次临时快照、由服务端派生 N 个沙箱。每个子项独立成败，部分成功保留成功项。`count` 当前为 1–100。
- 克隆的初始内存/文件和源在克隆点一致：rootfs 共享 XFS extent（或 Cubestor COW 视图）；内存共享 reflink 的内存文件，恢复后通过 `MAP_PRIVATE` 把写入分裂为页级私有。源沙箱在捕获期间短暂暂停，捕获完成后继续运行；新子沙箱是独立 ID、独立网络。
- v0.9 的 Cubestor 在跨节点时还靠本地 clone + 后台增量 sync + 其他节点按需拉块来支持跨机克隆。

**AgentENV**：

- `POST /sandboxes/<id>/fork` 是运行中沙箱的服务端分叉：源短暂暂停 → 捕获一次临时 snapshot（优先 sparse 捕获，减少暂停时间）→ 源 resume → 在**同一节点**并发恢复多个子沙箱。
- 子沙箱继承父的文件系统、内存、网络策略、安全模式、CPU/内存/磁盘配置。共享只读内存层和只读卷；每个可写卷得到独立的 CoW fork，挂载到相同 guest 路径。子沙箱独立启动、独立成功/失败，沙箱 ID 都是新的。
- 因为子实例共享只读内存 ublk 设备，同一个父快照的 N 个子沙箱可以复用 page cache，而每个子沙箱的写入只会落到自己的私有页和可写层。这是它服务大规模 agent rollout 的核心原因。
- 当前 fork 仅保证同节点调度；跨节点扩展靠把快照发布到共享仓库后再恢复。超过单节点并发/容量上限的子项会失败，不会影响已成功的子项。

**对比要点：** 三者都能做到磁盘层的 CoW 克隆；Cube 与 AgentENV 把“运行中内存状态克隆”也变成成熟原语。QEMU 需要上层组合快照+恢复，且通常要为每个副本完整载入一份 RAM。

## 5. 关键技术与设计取舍

| 关注点 | QEMU | CubeSandbox | AgentENV |
|---|---|---|---|
| 隔离单元 | QEMU 机器（KVM 硬件加速时）；设备模型大而全 | KVM MicroVM；CubeHypervisor 设备面更小，eBPF 网络卸载 | Firecracker MicroVM，设备面极简；PVM 可选（非主线上游内核） |
| 磁盘 CoW | qcow2 backing chain、内部/外部快照、block jobs | XFS FICLONE；Cubestor 本地层+共享基线；JuiceFS 路径 | OverlayBD LSMT 层；ublk 暴露块设备；可压缩、按需远程读取 |
| 内存 CoW/共享 | 标准路径是 VMState/迁移流写回私有 RAM；新 Fast Snapshot Load 用 uffd 按需加载，但仍以单 VM 为主 | `mmap(MAP_PRIVATE)` 共享基线；Cubestor 下可保留设备/FOLLOW 复用父 inode 页缓存 | 只读共享 ublk 设备（引用计数）+ Firecracker file backend MAP_PRIVATE |
| 增量内存识别 | migration dirty tracking、mapped-ram 文件、稀疏写；无持久图层概念 | `/proc/<pid>/pagemap` 匿名页；soft-dirty bit55 + clear_refs；三级降级 | Firecracker/KVM dirty ranges；`process_vm_readv`；可选 dirty clear 推进基线 |
| 快照对象与 GC | 无统一对象；文件/外部流，引用清理靠上层 | CubeMaster 快照对象、TTL、引用/GC；本地/远端状态 | SnapshotManager、清单、引用 pin、OSS/POSIX 仓库、P2P、GC |
| 跨节点 | 手工迁移/共享存储，block migration 等 | Cubestor/JuiceFS 共享层；后台增量 sync + 按需读 | OSS/POSIX 共享仓库；scheduler；可选 P2P 传输 |
| 版本/兼容性 | machine type、设备拓扑、CPU feature、QEMU 版本 | 快照记录内核/镜像/hypervisor/agent 版本；跨机检查 CPU/内核 | 快照记录 KVM/PVM 模式、runtime versions；跨模式拒绝恢复 |

补充三点判断：

1. **一致性的核心是“把 CPU、内存和所有可写盘停在同一个点”。** Cube/AgentENV 都把这一步封装进 snapshot API；QEMU 的 `snapshot-save` 能联动多盘和 vmstate，但通常仍要编排层负责暂停、文件系统冻结、错误恢复和版本策略。
2. **增量内存快照带来链式依赖，也带来 GC/压缩问题。** Cube 用扁平命名空间和三级降级控制链；AgentENV 用 OverlayBD 层压缩和可选 dirty clear 控制增量大小；QEMU 要用 commit/stream/rebase 合并或改写 backing。删中间层、改 backing 路径或恢复时，处理不当都会破坏旧快照。
3. **快照兼容性是运行时组合约束，不只是磁盘格式问题。** Cube 的快照会记录内核、镜像、hypervisor/agent 版本，跨节点还要 CPU/内核兼容；AgentENV 把 KVM/PVM 模式写入快照并拒绝跨模式恢复；QEMU 的 VMState 更依赖 machine type/设备拓扑。快照跨版本迁移前一定要做兼容性矩阵和冒烟测试。

## 6. 选型建议

- **需要通用虚拟机、任意 guest OS、复杂设备/PCI 直通 → QEMU。** 它的通用设备模型和迁移能力最强，但把“模板、快照仓库、回收、克隆 API”当成自己的工程任务；如果目标是给 Agent 用，通常还需套一层 Kata/libvirt/自研控制器。
- **需要开箱即用的 E2B 兼容平台，并且非常看重“快照/回滚/运行态克隆”作为产品能力 → CubeSandbox。** 它的对象模型最完整（Template、Snapshot、Rollback、Fork、TTL、跨节点 Cubestor），代价是组件多、对 XFS reflink/内核配置/共享存储有要求，需要理解 clone 与 fork 的失败语义以及本地/远端快照可见性的差别。
- **需要 Firecracker 的小设备面、大规模并发 rollout 和高效镜像/快照分层 → AgentENV。** OverlayBD + ublk + 共享内存设备的组合对 page cache 复用和快照分发很友好，`fork` 也为并行 agent 工作流设计；但要接受 Linux 6.8+/ublk、KVM/PVM 兼容性、同节点 fork 以及共享快照仓库的前置条件。

一句话概括：**QEMU 给的是可组合的虚拟化积木；CubeSandbox 给的是从模板到回滚的完整“时间机器”；AgentENV 给的是面向 Firecracker 的、可分层分发和复用的快照/分叉底座。** 它们性能宣传中的毫秒数字依赖硬件、内存大小、模板惰性/预热状态、并发和存储后端，不能脱离条件直接横向比较。

## 7. ARM64 硬件专题

> 口径：以下均指 ARM64 Linux guest。“guest 可见”指 guest 内 `/proc/cpuinfo` 的 `Features` 或 HWCAP 能看到、能合法执行；宿主芯片支持不代表 guest 自动可用。

**平台基线：** QEMU 是通用 ARM64 VMM，可配置 CPU、GIC、设备和 VFIO，但不是完整沙箱平台，GICv5 模拟仍是实验性、无完整 ITS/迁移路径。CubeSandbox 从 v0.5.0 起 ARM64 全栈支持（hypervisor、guest agent、shim、BPF、构建和部署），但 ARM 上 PVM 不支持、需裸金属或宿主原生 KVM，热迁移仍为 x86_64 专属；其 hypervisor 基线为 Cloud Hypervisor 28.0.0，ARM vCPU 初始化只设置 PSCI、POWER_OFF 和可选 PMUv3。AgentENV 基于 Firecracker，有 ARM64 构建/运行路径，但无面向用户的 ARM CPU template，集群 CPU 交集明确为 x86_64 only；当前固定 Firecracker `1.15.1-patch-v3`（PVM 为 `v1.17.0-next.1`），其 GICv2/GICv3 快照不能跨 GIC 版本恢复。

### 7.1 可优化沙箱的 ARM64 硬件特性

| 优化目标 | ARM64 特性 | 作用机理 | 优先级 / 落地判断 |
|---|---|---|---|
| Stage-2 内存脏页跟踪 | **FEAT_HAFDBS + FEAT_HDBSS** | HAFDBS 让 stage-2 页表硬件维护访问位/脏位；Armv9.5 的 HDBSS 在每 vCPU 的硬件缓冲中记录脏页，VM exit 时批量刷入 KVM dirty bitmap/ring。当前 Cube 用 pagemap + soft-dirty，AgentENV 用 KVM dirty log，QEMU 用写保护 dirty logging。 | **P0。** 减少页表扫描、写保护缺页、大页拆分和 vCPU trap，让增量内存快照、fork 和频繁 checkpoint 更便宜。HAFDBS 已有硬件；基于 HDBSS 的 KVM 补丁 2026 年仍在评审，需做硬件检测与软件降级。 |
| 清脏与下一轮增量 | **FEAT_HACDBS + FEAT_TLBIW** | HACDBS 用硬件扫描 HDBSS 条目，把 PTE 从 writable-dirty 批量改回 writable-clean，对应 Cube 的 soft-dirty 复位和 AgentENV 的 `clear_dirty_pages`。TLBIW（`TLBI VMALLWS2E1` 等）按 VMID 失效 TLB 项中缓存的 stage-2 dirty state，避免清脏后残留可写缓存，同时不必做整 VM 的 stage-2 TLB 全量刷新；它不是 TLBIRANGE 那种按地址范围失效。 | **P0 配套。** HDBSS 记录、HACDBS 清页表、TLBIW 清 TLB 到齐，才形成高频增量快照的完整硬件闭环。TLBIW 只影响“清脏后恢复/下一轮记录”的窗口，对一次性快照、模板创建和复制带宽无明显帮助，不宜单独投入；KVM 侧支持仍在评审或更早阶段。 |
| 中断密集的启动/恢复/克隆 | **GICv5** | IRS、VM/VPE 表、resident VPE、doorbell 和 PPI/SPI/LPI 直接注入减少 EL2 trap。快照难点是 vGICv5 的 IST、VM/VPE 表不是普通内存镜像，规范允许硬件缓存/写回 transient state，不能当 guest RAM 直接拷贝。Linux 7.4-rc7 已有 vGICv5 的 IRS/IST save/restore 接口；QEMU 模拟仍实验性、无 ITS/迁移，Firecracker 仅 GICv2/v3。 | **P0/下一代。** 可把 vGICv5 状态导出/恢复纳入下一代 VMM 的快照格式，降低高密度 microVM 中断路径开销；当前不宜当作生产可用能力。 |
| 设备直通 + 快照/克隆 | **SMMUv3 + HTTU** | SMMUv3 的 per-VM stage-2 DMA 翻译隔离设备 DMA；HTTU 跟踪设备写脏页，并配合写保护/CoW 解决“设备绕过 KVM CPU dirty log”的问题。QEMU 的 VFIO PCI、virtio-iommu、vfio-user 最成熟；Cube 只有底层/内部 VFIO 网卡、磁盘路径；AgentENV 尚未接入 Firecracker 的 VFIO Developer Preview。 | **条件项。** 只在 GPU/NPU/RDMA 直通沙箱中有现实意义；对 Cube 和 AgentENV 当前标准 virtio 路径不是近期收益点。QEMU 是最先值得评估的场景。 |
| 快照数据面 | **FEAT_MOPS** | Armv8.8/9.3 的标准 `CPY*`/`SET*` 指令，标准化 memcpy/memmove/memset；主机 VMM、libc 和 guest 代码均可受益。 | **P1。** 可能优化快照的内存复制、零页清零、压缩、校验和上传；建议先在真实 ARM 主机做微基准，不改变快照语义。 |
| Stage-2 批量失效 | **FEAT_TLBIRANGE + FEAT_S2FWB** | 按地址范围失效 TLB，配合 S2FWB 批量处理 stage-2 大范围 unmap；KVM 已有支持。 | **P1。** 优化销毁、恢复和重保护的大范围 stage-2 操作，减少逐页 TLB flush；与 TLBIW 的“dirty state 失效”用途不同。 |
| 多核 TLB 失效广播 | **FEAT_TLBID** | 把 TLB 失效限制在实际运行该 VM 的 CPU/TLBI domain，而不是广播到整个 Inner Shareable 域。KVM/arm64 的 TLBID 虚拟化仍在推进。 | **P1。** 对上百核、高密度、多 vCPU 的沙箱集群可减少 broadcast 成本。 |
| 大页拆分 / Stage-2 重映射 | **FEAT_BBML2 / FEAT_BBML3**（常简写 BBM2/BBM3） | 修改 block 与 table 映射尺寸时的 break-before-make 规则逐级放宽：BBML2 进一步减少 break 阶段所需的失效/同步；BBML3（Armv9.7）进一步保证更改映射尺寸时不会因未遵循传统 BBM 序列产生 TLB Conflict Abort。对应 dirty logging 开关、大页拆分/合并和 stage-2 重保护的高频页表改动。 | **P1（近期可验证）。** 和 HDBSS 互补，不依赖硬件脏页缓冲；Linux/KVM 已有按 FEAT_BBM 放宽 BBM 的补丁，需核对宿主 BBML level 及 KVM 是否利用了它。 |
| 权限切换 / 细粒度隔离 | **FEAT_S1PIE / FEAT_S2PIE；FEAT_S1POE / FEAT_S2POE** | PIE 将 PTE 权限字段改为系统寄存器中权限表的索引，减少大范围权限切换时的 PTE 重写；POE 提供 overlay，允许同一套页表按上下文渐进收紧权限，S2POE 则对不同 EL1&0 上下文共享的 stage-2 表提供不同权限集。 | **预研。** guest 侧 S1PIE/S1POE 可用于快速 W^X/MPK 风格内存域；S2PIE/S2POE 可优化 stage-2 权限与隔离。S2PIE 的 KVM 支持仍不成熟；Cube/AgentENV 都没有使用。 |
| 页表访问追踪 | **FEAT_HAFT** | Armv8.9/v9.4 把硬件 access flag 更新从 leaf 扩展到 table descriptors；Linux 已有支持，需 `TCR2_EL1.HAFT` 启用。 | **P2。** 减少页表级 access flag 的软件维护，有利于页表回收、页表级冷热判断；不直接缩短快照。 |
| 超高密度 VM 标识 | **FEAT_VMID16** | Armv8.1 可选 16-bit VMID（65536 个；8-bit 为 256 个），KVM/arm64 可使用。 | **P2/规模化。** 减少大量沙箱创建、销毁时的 VMID 回收、IPI 与全量 TLB flush；常规密度收益小，不是新扩展。 |
| 嵌套虚拟化 | **FEAT_NV2 → NV2p1 / NV3** | NV2 减少嵌套 trap；KVM/arm64 7.3 已合并 NV2p1/NV3 支持，NV3 可避免部分 ERET/TLBI 陷入 EL2；目前主要 FVP 验证，量产硬件尚未到位。 | **长期部署前提。** 决定 ARM 云主机上能否高密度跑 Cube/AgentENV，以及沙箱内再跑 VM 的性能；不是近期性能开关。 |
| 安全控制流 | **FEAT_GCS** | 硬件 shadow stack 保护返回地址，防 ROP/控制流劫持；KVM guest 支持 v21 仍在评审。 | **安全路线。** 面向不可信 Agent 生成的原生代码；GCS 状态需进入 vCPU 快照，不直接改善吞吐。 |
| 内存安全 | **MTE2/MTE3 + FEAT_MTE_PERM** | 新版 MTE 降低 tag check 开销；MTE_PERM 允许未启用标签的共享/文件映射内存（NoTagAccess）配合使用。MTE 标签需进入内存快照。 | **安全路线。** 为 agent 生成代码提供越界/UAF 检测；需 VMM 暴露 MTE 和 tag-aware 快照，当前 Cube/AgentENV 都没有做。 |
| 资源治理 / QoS | **MPAM、PMUv3/AMU、SPE** | MPAM 做 cache/内存带宽分区；PMU/AMU 提供利用率和活跃信息；SPE 可采样热点。均有硬件与 KVM 支持前提。 | **P1/P2。** 高密度 fork 的 noisy-neighbor 隔离、活跃度检测、热页识别和自动暂停，属于资源治理层。 |
| 机密多租户 | **RME/CCA + FEAT_MEC** | RME Realm 内存对 Normal-world host/hypervisor 不可读；MEC 为 Realm 内不同 VM 提供独立内存加密上下文。 | **独立安全路线。** 强隔离但会使 host 侧内存快照/克隆失效，需要 Realm 内导出并加密、attestation、密钥重封装；MEC 还会让跨 VM 共享/克隆更复杂。 |
| 大内存 | **FEAT_LPA2 / FEAT_D128** | 支持 52/56-bit 物理地址。 | **专项。** 面向超大内存 guest；对常规沙箱主要不是性能优化项。 |
| AI 数值负载 | **Armv9.6 FP8、SME2p2、SVE2p2** | FP8 矩阵和更新的 SVE/SME 扩展加速沙箱内数值计算。 | **workload 优化。** 不属于生命周期优化；依赖先启用 SVE/SME，且扩展向量状态会增大快照。 |
| Guest 内核效率 | **FEAT_LSUI** | 特权级访问用户内存时无需反复切换 `PSTATE.PAN`。 | **P2。** 对系统调用/文件 I/O 等 guest 内核路径有小幅收益；依赖 Armv9.6 硬件与内核适配。 |
| 内存粒度 / TLB | **64K 页、Hugepage/THP、hugetlb** | 64K 宿主页与 4K guest 页混合部署；大页提高 TLB 覆盖，但首次写保护和 dirty logging 可能拆大页，需与 HAFDBS/HDBSS 配合。 | **P1 调优。** 影响脏页粒度、快照写放大和大内存恢复；按宿主内核页大小单独基准。 |

**排期建议：** 先在真实 ARM 主机上微基准 FEAT_MOPS、FEAT_TLBIRANGE，以及 BBML2 在 dirty logging 大页拆分场景的效果；跟进 HAFDBS → HDBSS/HACDBS/TLBIW；调研 S1PIE/S2PIE+S1POE/S2POE 的权限切换和 VMID16 的高密度收益；预研 GICv5 快照状态；SMMUv3/HTTU 等 VFIO 正式落地后再投；NV3、GCS、MTE 随云化和安全路线单独立项；LPA2、MEC、AI、HAFT 按场景评估。

### 7.2 Guest 内 ARM64 特性的支持现状与可扩展空间

> 下表固定比较 CubeSandbox 与 AgentENV 的默认 guest。QEMU guest 的 CPU/GIC 暴露由所选 CPU 模型与机器配置决定，不列固定值；QEMU 的可配置性更高。

| Guest 特性 | CubeSandbox | AgentENV | 进一步支持的空间 / 建议 |
|---|---|---|---|
| **NEON / Advanced SIMD + FP** | 支持，AArch64 架构基线 | 支持，AArch64 架构基线 | 无需额外支持；guest 内应能看到 `asimd`。 |
| **其他可选基础 ISA**（CRC32、AES/PMULL、SHA、LSE Atomics、FP16、BF16、I8MM、DotProd、RNG 等） | 随宿主 CPU/KVM 暴露，没有固定统一清单 | 同样随宿主；Firecracker CPU template 可屏蔽，但 AgentENV 无 ARM 模板入口 | 建立跨节点的 ARM CPU baseline 与节点兼容标签，把“靠宿主”变成可预期策略。 |
| **SVE / SVE2** | 默认不支持。vCPU 初始化未设置 `KVM_ARM_VCPU_SVE`；Cloud Hypervisor 28.0.0 基线无 SVE 路径（上游 v42 才加入向 guest 透传）。 | 默认不支持。Firecracker 已有 SVE finalize、寄存器与快照保存代码，但需 custom CPU template 显式启用；AgentENV 未开放 ARM 模板。 | **可进一步支持（中高投入）。** Cube 可补 Cloud Hypervisor 的 SVE 路径；AgentENV 可开放 ARM CPU template 和集群交集；两者都需把 SVE 状态纳入快照。 |
| **SME / SME2** | 不支持 | 不支持 | Linux/KVM 的 SME 支持本身仍在推进；需先有 KVM，再补 VMM 暴露和状态快照，当前不可用。 |
| **MTE** | 默认未启用；guest 内核编译 `CONFIG_ARM64_MTE=y` 不等于 VMM 向 guest 暴露 MTE | 默认未启用 | 可支持：VMM 暴露 `KVM_ARM_VCPU_MTE` 并保存/恢复内存标签（KVM 有 MTE 标签复制接口）；结合 MTE2/MTE3、MTE_PERM 降低开销。 |
| **Pointer Authentication / BTI** | 默认未启用 | 默认未启用；Firecracker custom template 可配置部分相关 feature，但 AgentENV 没有开放 | AgentENV 有底层入口，可增加 ARM CPU template 的 `vcpu_features`/ID 寄存器配置；Cube 需先补同样入口；PAuth 状态应进入 vCPU 快照。 |
| **PMUv3** | 主机支持时暴露；KVM 初始化失败会退回无 PMU | 不支持；Firecracker 明确拒绝 `KVM_ARM_VCPU_PMU_V3` | Cube 已具备；AgentENV 可补 Firecracker 的 PMU 初始化与设备树通告。 |
| **GIC（GICv2/GICv3）** | GICv3 + ITS，并保存/恢复其快照状态 | GICv2/GICv3 快照，跨 GIC 版本不能恢复 | GIC 版本应纳入快照兼容清单；不同节点强制同 GIC 版本。 |
| **GICv4 / GICv5** | 不支持 | 不支持 | GICv4/5 的直接注入需要 VMM vGIC 新实现；GICv5 还应联合设计 vGICv5 的 IST/IRS 状态导出/恢复。 |
| **FEAT_GCS** | 不支持 | 不支持 | KVM 的 guest GCS 支持仍在评审；落地后 VMM 需暴露 GCS 并在 vCPU 快照中保存 GCS 状态。 |
| **Armv9.6 FP8、SME2p2、SVE2p2** | 不支持 | 不支持 | 先满足 SVE/SME 的暴露与快照门槛，再按 AI workload 需求逐项开放；需评估大向量状态对快照/迁移的影响。 |
| **FEAT_BBML2 / FEAT_BBML3** | 未见专门配置或验证；取决于宿主 ID 寄存器、KVM 和 guest 内核 | 同左；Firecracker CPU template 可裁剪 ID 寄存器，但 AgentENV 未向 ARM 暴露模板入口 | 在 ARM CPU baseline 中显式测试；BBML2 对大页拆分的 dirty logging 尤其值得测，BBML3 需 Armv9.7 硬件。 |
| **FEAT_S1PIE/FEAT_S1POE；FEAT_S2PIE/FEAT_S2POE** | 未验证。S1PIE/S1POE 属 guest stage 1，可随 KVM/guest 内核暴露；S2PIE/S2POE 属 stage 2，需 VMM/KVM 侧实现 | 同左；没有 ARM CPU template 入口 | 先确认 KVM/guest 内核支持，再决定 baseline 是否暴露；可用于快速权限切换和 MPK 风格隔离；S2 版本目前不适合当默认能力。 |
| **FEAT_HAFT** | 未验证；硬件、`TCR2_EL1.HAFT` 和 guest 内核需同时支持 | 同左；无专门配置 | guest 内核支持后可随 CPU baseline 暴露；用于页表级访问追踪，非快照主链路。 |
| **FEAT_VMID16** | host KVM 的 VMID 分配能力，guest 不可见 | 同左 | 确保 host KVM 使用 16-bit VMID、避免回退 8-bit；在单机超高密度沙箱场景收益更明显。 |
| **CPU 特性裁剪 / template** | 没有看到通用 ARM CPU template；vCPU 初始化只设置 PSCI、POWER_OFF、可选 PMUv3 | 有 Firecracker CPU template 机制，但 AgentENV 的集群交集是 x86_64 only，未向 ARM 暴露 | 建统一的 ARM CPU baseline/template：可屏蔽高风险/不可移植特性，也提升模板与快照跨 Neoverse 世代的可移植性。 |

## 8. 主要来源

### QEMU

- [About QEMU：通用机器模拟器/虚拟化器](https://www.qemu.org/docs/master/about/index.html)
- [Qcow2 Image File Format：L1/L2、refcount、backing file、内部快照](https://www.qemu.org/docs/master/interop/qcow2.html)
- [QEMU disk image utility：create/convert/commit 等](https://www.qemu.org/docs/master/tools/qemu-img.html)
- [Live Block Device Operations：backing chain、stream、commit、mirror、backup](https://www.qemu.org/docs/master/interop/live-block-operations.html)
- [QEMU QMP Reference：snapshot-save/load/delete、migrate-incoming](https://www.qemu.org/docs/master/interop/qemu-qmp-ref.html)
- [QEMU Monitor：savevm/loadvm/delvm](https://www.qemu.org/docs/master/system/monitor.html)
- [Mapped-ram：迁移文件作为快照](https://www.qemu.org/docs/master/devel/migration/mapped-ram.html)
- [Fast Snapshot Load：mapped-ram + postcopy + userfaultfd](https://www.qemu.org/docs/master/devel/migration/fast-snapshot-load.html)
- [QEMU Guest Agent Protocol Reference：guest-fsfreeze-freeze 等](https://www.qemu.org/docs/master/interop/qemu-ga-ref.html)

### CubeSandbox

- [架构概览](https://docs.cubesandbox.com/zh/architecture/overview)
- [模板概览：OCI → MicroVM 预热快照 → 模板](https://docs.cubesandbox.com/zh/guide/templates)
- [快照、回滚与克隆：clone/fork/rollback、fs-only、TTL](https://docs.cubesandbox.com/zh/guide/snapshot-rollback-clone)
- [沙箱生命周期](https://docs.cubesandbox.com/zh/guide/lifecycle)
- [Cubestor 跨节点存储架构：local + share、FOLLOW、异步 sync](https://docs.cubesandbox.com/zh/architecture/cubestor-storage)
- [Cubestor 配置与使用](https://docs.cubesandbox.com/zh/guide/cross-node-snapshot/cubestor)
- [官方深潜：几十 GiB 快照秒回、克隆零拷贝](https://docs.cubesandbox.com/zh/blog/posts/2026-06-25-cubesandbox-snapshot-clone-rollback-deep-dive)
- [v0.9.0 更新日志](https://github.com/TencentCloud/CubeSandbox/blob/master/docs/zh/changelog/v0.9.0.md)
- [源码（本报告核对版本提交 3cc39f6）](https://github.com/TencentCloud/CubeSandbox/tree/3cc39f64a706412ad6cbf2a2051864faa3a8f442)

### AgentENV

- [AgentENV 文档：Overview](https://kvcache-ai.github.io/AgentENV/latest/getting-started/overview.html)
- [AgentENV Architecture：OverlayBD、ublk、内存快照恢复](https://kvcache-ai.github.io/AgentENV/latest/internals/architecture.html)
- [Snapshots：快照保留内容与生命周期](https://kvcache-ai.github.io/AgentENV/latest/concepts/snapshots/index.html)
- [Working with Sandboxes：Pause、Resume、Fork](https://kvcache-ai.github.io/AgentENV/latest/concepts/sandboxes/working.html)
- [Creating Templates：OCI pull 与 BuildKit build](https://kvcache-ai.github.io/AgentENV/latest/concepts/templates/creating.html)
- [Volumes in Sandbox Forks and Snapshots：可写卷 COW、只读卷共享](https://kvcache-ai.github.io/AgentENV/latest/concepts/volumes/sandbox-forks-and-snapshots.html)
- [AgentENV v0.2.7 Release](https://github.com/kvcache-ai/AgentENV/releases/tag/v0.2.7)
- [Firecracker 适配：diff state-only snapshot、dirty ranges、snapshot load](https://github.com/kvcache-ai/AgentENV/blob/505d16e49a4bd051c6c136a93208c6c56b9dff26/src/sandbox/firecracker/instance.rs#L549-L645)
- [Fork 实现（一次捕获、N 子实例、源恢复）](https://github.com/kvcache-ai/AgentENV/blob/505d16e49a4bd051c6c136a93208c6c56b9dff26/src/sandbox/firecracker/sandbox.rs#L371-L439)
- [内存快照到 OverlayBD 层的实现：dirty ranges → process_vm_readv → 层文件](https://github.com/kvcache-ai/AgentENV/blob/505d16e49a4bd051c6c136a93208c6c56b9dff26/src/sandbox/memory_snapshot/capture.rs#L329-L610)
- [Template Builder：构建 VM → startup/ready → snapshot → publish](https://github.com/kvcache-ai/AgentENV/blob/505d16e49a4bd051c6c136a93208c6c56b9dff26/src/template/builder.rs#L83-L142)
- [配置参考：track_dirty_pages 默认 true；clear_dirty_pages 默认 false](https://github.com/kvcache-ai/AgentENV/blob/505d16e49a4bd051c6c136a93208c6c56b9dff26/docs/src/configuration/reference.md#L740-L746)

### ARM64 / GICv5 / KVM 专题

- [CubeSandbox v0.5.0：ARM64 全栈支持与已知限制](https://docs.cubesandbox.com/zh/changelog/v0.5.0)
- [CubeSandbox ARM 官方支持博客](https://docs.cubesandbox.com/blog/posts/2026-07-08-cubesandbox-arm-support)
- [Cube ARM64 vCPU 初始化：仅 PSCI/POWER_OFF/PMUv3](https://github.com/TencentCloud/CubeSandbox/blob/3cc39f64a706412ad6cbf2a2051864faa3a8f442/hypervisor/vmm/src/cpu.rs#L426-L463)
- [Cube Hypervisor 基于 Cloud Hypervisor 28.0.0](https://github.com/TencentCloud/CubeSandbox/blob/3cc39f64a706412ad6cbf2a2051864faa3a8f442/hypervisor/Cargo.toml#L1-L4)
- [Cube VFIO 网络/磁盘注解定义](https://github.com/TencentCloud/CubeSandbox/blob/3cc39f64a706412ad6cbf2a2051864faa3a8f442/CubeShim/shim/src/sandbox/device.rs#L10-L15)
- [Cube 直通/PVDMA 设计博客](https://docs.cubesandbox.com/zh/blog/posts/2026-05-22-from-serverless-to-agent)
- [Cloud Hypervisor 快照限制：VFIO 不在范围内](https://github.com/TencentCloud/CubeSandbox/blob/3cc39f64a706412ad6cbf2a2051864faa3a8f442/hypervisor/docs/snapshot_restore.md#L96-L99)
- [Cloud Hypervisor v42：AArch64 SVE/SVE2 透传](https://www.cloudhypervisor.org/blog/cloud-hypervisor-v42.0-released/)
- [AgentENV 固定 Firecracker 版本](https://github.com/kvcache-ai/AgentENV/blob/505d16e49a4bd051c6c136a93208c6c56b9dff26/config/deps_manifest.toml#L1-L10)
- [AgentENV CPU config：非 x86_64 不做交集](https://github.com/kvcache-ai/AgentENV/blob/505d16e49a4bd051c6c136a93208c6c56b9dff26/src/sandbox/firecracker/config.rs#L146-L153)
- [AgentENV 调度器：ARM CPU template 不支持](https://github.com/kvcache-ai/AgentENV/blob/505d16e49a4bd051c6c136a93208c6c56b9dff26/services/scheduler/internal/cpu_template.go#L8-L14)
- [AgentENV 默认 boot args 带 `pci=off`](https://github.com/kvcache-ai/AgentENV/blob/505d16e49a4bd051c6c136a93208c6c56b9dff26/src/cfg.rs#L183-L185)
- [Firecracker v1.15.1：SVE vCPU finalize 与快照寄存器处理](https://github.com/kvcache-ai/firecracker/blob/v1.15.1-patch-v3/src/vmm/src/arch/aarch64/vcpu.rs#L306-L315)
- [Firecracker 文档：ARM CPU templates 与 vcpu_features](https://github.com/firecracker-microvm/firecracker/blob/main/docs/cpu_templates/cpu-templates.md)
- [Firecracker 文档：VFIO Device Passthrough（Developer Preview）](https://github.com/firecracker-microvm/firecracker/blob/main/docs/device-passthrough.md)
- [Firecracker 文档：挂 VFIO 设备时不能快照](https://github.com/firecracker-microvm/firecracker/blob/main/docs/snapshotting/snapshot-support.md)
- [Linux/KVM vGICv5：IST/IRS save/restore 接口](https://docs.kernel.org/virt/kvm/devices/arm-vgic-v5.html)
- [LKML：KVM arm64 FEAT_HDBSS stage-2 dirty tracking（v5）](https://lkml.iu.edu/hypermail/linux/kernel/2609.3/12241.html)
- [Arm 开发者博客：FEAT_MOPS 的 memcpy/memset 指令](https://developer.arm.com/community/adp-cn/b/developer-blogs/posts/arm-feat_5f00_mops-memcpy-memset-64941110)
- [LKML：KVM arm64 硬件清脏页 HACDBS 系列（v3）](https://lkml.iu.edu/2607.3/10287.html)
- [LKML：TLBIW（stage-2 dirty state TLB invalidation）说明](https://lkml.indiana.edu/2404.1/03561.html)
- [LKML：KVM arm64 FEAT_TLBIRANGE（v6）](https://lore.kernel.org/all/20230715005405.3689586-12-rananta@google.com/)
- [LKML：KVM arm64 FEAT_TLBID 虚拟化](https://lore.kernel.org/linux-arm-kernel/20261001110655.461473-10-kristina.martsenko@arm.com/)
- [KVM arm64：用 FEAT_BBM 放宽 break-before-make](https://lore.kernel.org/linux-arm-kernel/ZINI8KpQsrSOW0I5@linux.dev/t/)
- [KVM arm64：S1PIE/S1POE 的 guest 暴露与 ID 寄存器校验](https://lore.kernel.org/all/20261020064306.1542865-1-fuad.tabba@linux.dev/)
- [KVM arm64：FEAT_HAFT 支持](https://lore.kernel.org/linux-arm-kernel/Zxjt62hKsNu06OrD@arm.com/T/)
- [Linux arm64 KVM：16-bit VMID 支持提交](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=20475f784d29991b3b843c80c38a36f2ebb35ac4)
- [KVM arm64 FEAT_NV3 支持与嵌套虚拟化收益](https://lwn.net/Articles/1084204/)
- [LKML：KVM arm64 guest GCS 支持（v21）](https://lkml.iu.edu/hypermail/linux/kernel/2609.3/17126.html)
- [GCC：Armv9.6-A 与 2024 架构扩展列表（FP8/SVE2p2/SME2p2/LSUI 等）](https://gcc.gnu.org/pipermail/gcc-patches/2025-November/699486.html)
- [Arm CCA 内核文档：Realm 与 RME](https://docs.kernel.org/arch/arm64/arm-cca.html)
- [GICv5 架构专题分析（本地）](gicv5/GICv5-architecture-analysis-zh.md)
