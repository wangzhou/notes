-v0.1 Sherlock 2026.11.26 init
-v0.2 2026.11.26 补齐 host 侧 TODO 分析（不含虚拟化/GICv4）

简介：本文分析Linux MSI中断框架，基于ARM64体系架构。只讨论host侧的中断分析，代码基线为v7.2-rc5。


硬件逻辑
---------

MSI相关的场景可以归为两大类：

1. wired 转 MSI（Hisilicon mbigen）外设只有一根 wired 中断线，自己不会发 MSI。
mbigen 把外设的线接到自己的 pin 上，pin 触发时代替外设向 ITS 的doorbell（GITS_TRANSLATER）
发起 MSI 写。消息内容来自 mbigen 每个 pin 的 VECTOR 寄存器：DevID + EventID。

2. 原生 MSI/MSI-X（PCIe 设备）设备自身具备 MSI 能力：MSI   ：地址/数据存放在配置
空间的 MSI Capability 中MSI-X ：每个向量一条表项，存放在设备的 BAR 内存中设备触发
中断时，向配置好的地址写入配置好的数据。

共同硬件通路：

MSI 写 → ITS doorbell（GITS_TRANSLATER）
              data = EventID
              源设备身份 = DeviceID
                （PCIe 用写事务的 RequesterID/StreamID；
                  mbigen 由 SoC 接线/固件预设）
          → ITS 用 (DeviceID, EventID) 查该设备的 ITT
          → 得到 { LPI 号, collection（目标 redistributor） }
          → redistributor 在 pending 表中置位 LPI
          → 向 CPU 发中断

关键硬件表（都在内存中，由 ITS 驱动建立）：
```
  Device Table（DTE） : 每个 DeviceID 一项，指向该设备的 ITT 物理地址
  ITT                 : 每个 EventID 一项，内容为 {LPI 号, collection}
  LPI property 表     : 每个 LPI 一个字节（优先级/group/enable）
  LPI pending 表      : 每个 redistributor 一份，按 LPI 置 pending 位
```

```
     +------+                   +------+  
     | core |                   | core |  
     +------+                   +------+  
        ^                          ^      
     +------+                   +------+  
     | GIC  |                   | GIC  |  
     +------+                   +------+  
        ^                          ^      
     +------+   +-------+       +------+   +-------+
     | ITS  |-->| table |       | ITS  |-->| table |
     +------+   +-------+       +------+   +-------+
        ^                          ^
     +--------+                 +------------+
     | mbigen |                 | PCI device |
     +--------+                 +------------+
        ^                      
     +--------+                
     | device |                
     +--------+                
```
上图补充说明：

- 图中 `table` 是 ITS 的 Device Table + ITT；(DeviceID, EventID) → LPI + collection。
- GIC 一侧还有 redistributor 的 LPI property/pending 表。
- mbigen 场景：一个 mbigen 硬件块下的每个 `interrupt-controller` 子设备
  （intc_usb/intc_sas0…）对应 ITS 里的**一个 DeviceID**；整个芯片的 pin
  寄存器被这些子设备按固件约定划分。
- PCIe 场景：每个 PCI 功能的 RequesterID（RID）经固件映射得到 DeviceID。


固件描述
---------

ACPI 下由三张表配合描述：

```
  MADT : GIC/ITS 等中断控制器硬件实例
  IORT : 拓扑与 ID 映射（谁向哪个 ITS 发 MSI、DeviceID 是多少）
  DSDT : 设备节点、寄存器资源、wired 中断资源
```

DT 的对照关系：`msi-parent`（找 ITS）、`msi-map`（RID→DevID）取代 IORT。

### 场景一：mbigen 及其外设

1) GIC/ITS 的 MADT 描述（示例）

```
  [GICC]   每个 CPU 一条
  [GICD]   GIC Distributor
  [GICR]   GIC Redistributor
  [GIC ITS] type = 0x0F            // Generic Translator
            GIC ITS ID = 1
            Base       = 0x0C600000
```

2) IORT：ITS Group + mbigen 的 Named Component（示例）

```
  ITS Group 节点（type = 0x00）
      Identifier = 1               // 与 MADT 的 GIC ITS ID 对应

  Named Component 节点（type = 0x01）   // mbigen
      HID = "HISI0152", UID = 0
      ID mapping:
          input_base       = 0x00000
          id_count         = 1
          output_base      = 0x40800       // 给 ITS 用的 DeviceID
          output_reference = ITS Group 节点
          flags            = SingleMapping
```

意义：Linux 建 mbigen 域时，`its_pmsi_prepare()` →
`iort_pmsi_get_msi_info()` 从这里取到 DevID=0x40800，交给 ITS 建 ITT。
同时 `acpi_configure_pmsi_domain()` 用同一映射找到 ITS 父域，写进
`mbigen 设备->dev.msi.domain`。

3) DSDT：mbigen 节点 + 外设节点（示例）

```
  Device (MBI0) {
      Name (_HID, "HISI0152")
      Name (_UID, Zero)
      Name (_CRS, ResourceTemplate () {
          Memory32Fixed (ReadWrite, 0xA0080000, 0x10000)
      })
      Name (_DSD, Package () {
          ToUUID("daffd814-6eba-4d8c-8a91-bc9bbf4aa301"),
          Package () {
              Package () { "num-pins", 378 }
          }
      })
  }

  Device (HNS0) {                        // 示例外设
      Name (_HID, "HISI00D1")
      Name (_CRS, ResourceTemplate () {
          Memory32Fixed (ReadWrite, 0xC5000000, 0x890000)
          Interrupt (ResourceConsumer, Level, ActiveHigh, Exclusive,
                     0, "\\_SB.MBI0") { 0x240, 0x241, 0x242 }
      })
  }
```

要点：

- `Interrupt()` 是 ACPI 的 Extended Interrupt 描述符；带 `ResourceSource`
  才会被解析到 mbigen 域，不带则按普通 GSI 注册到 GIC。
- 中断列表里的数字是 **mbigen 的 pin 号**（0x240 = 576），不是 GIC INTID。
- mbigen 只支持 `Level+ActiveHigh`（LEVEL_HIGH）和
  `Edge+ActiveHigh`（EDGE_RISING），其他会 `-EINVAL`。
- `num-pins` 是该 mbigen 域需要的中断/EventID 数量（不是 pin 编号上限），
  决定 ITS ITT 大小。

4) Linux 侧对应关系

```
  MADT          → GIC domain、每个 ITS hardware 的 ITS domain
  IORT          → (a) mbigen 设备->dev.msi.domain = ITS 父域
                  (b) 建域时取 DeviceID
  DSDT MBI0     → 驱动匹配 HISI0152 + num-pins + 寄存器窗口
  DSDT HNS0     → platform_get_irq 时由 ResourceSource 找到 mbigen 域
```

### 场景二：PCIe

1) GIC/ITS：同场景一的 MADT GIC ITS + IORT ITS Group。

2) IORT：PCI Root Complex 节点（type = 0x02）（示例）

```
  PCI Root Complex 节点
      ID mapping:
          input_base       = 0x00000000   // RID 输入范围基
          id_count         = 0x00010000   // 64K 个 RID
          output_base      = 0x00000000   // 输出 DeviceID 基（identity 示例）
          output_reference = ITS Group 节点
          flags            = SingleMapping
```

- 如果中间有 SMMU，IORT 里会是 RC → SMMU → ITS 的映射链。
- 映射可以是 identity，也可以用 output_base 做偏移；
  Linux 在 MSI 分配时按 (input_base,id_count) 匹配 RID 并算出 DevID。

3) DSDT：只描述 host bridge，不描述 MSI

```
  Device (PCI0) {
      Name (_HID, "PNP0A08")
      Name (_CRS, ResourceTemplate () {
          // bus range、MMIO、IO 窗口
      })
      // 设备下的 PCIe 设备由配置空间枚举发现
  }
```

- PCIe 设备的 MSI/MSI-X 能力在**设备配置空间**里，不需要 ACPI 中断资源
  描述；固件只负责 IORT 的 RID→DeviceID 映射和 ITS 拓扑。
- 传统 INTx 才需要 _PRT；MSI 不用。

4) Linux 侧对应关系

```
  host bridge 注册：
      pci_set_bus_msi_domain() → pci_host_bridge_acpi_msi_domain()
          → IORT 提供的 fwnode → irq_find_matching_fwnode(DOMAIN_BUS_PCI_MSI)
          → bus->dev.msi.domain = ITS 父域

  设备枚举：
      pci_device_add() → pci_set_msi_domain()
          → dev->msi.domain = 设备级域（若有固件覆盖）
                              否则继承 bus->dev.msi.domain

  MSI 分配：
      its_pci_msi_prepare() → pci_msi_domain_get_msi_rid()  // todo: its_pci_msi_prepare如下有说明
          → iort_msi_map_id(RID) → DeviceID
```


基本数据结构
-------------

### 1) Domain 树

```
  GIC domain (root)                      ← 全局唯一
    │  ops = gic_irq_domain_ops
    │  chip= gic_eoimode1_chip
    │  parent = NULL, root = 自己
    │
    ├── ITS nexus domain ×N              ← 每个 ITS 硬件块一个 // todo: ITS硬件快都改成ITS设备，ITS下面接的设备，都改成外设
    │     fwnode    = ITS 的 fwnode
    │     ops       = its_domain_ops
    │     host_data = msi_domain_info { ops=its_msi_domain_ops,
    │                                   data=its_node }
    │     msi_parent_ops = gic_v3_its_msi_parent_ops
    │     parent    = GIC domain
    │
    │       ┌──────────────┴─────────────────┐
    │       ▼                                ▼
    │   mbigen device domain            PCI device MSI/MSIX domain
    │   (OF:每个 intc 子节点一个;        (每个 pci_dev，MSI 使能时创建)
    │    ACPI:整个 chip 一个)
    │    fwnode = intc 子节点             fwnode = dev->fwnode
    │    chip_data = mbigen 寄存器基址     chip = PCI-MSI / PCI-MSIX
    │    chip = mbigen-v2
    └── ...
```

### 2) ITS 设备侧（两类场景共用）

```
  its_node
   ├─ base                          ITS 寄存器页
   ├─ cmd queue（CBASER/CREADR/CWRITER）
   ├─ tables[BASER] ──► Device Table（DTE，内存）
   ├─ collections[cpu] { col_id, target_address }
   └─ its_device_list
        └─ its_device
             ├─ device_id
             ├─ itt ──► ITT 内存
             └─ event_map {
                   lpi_map,      // 本设备占用的 LPI 位图
                   col_map,      // EventID → CPU
                   lpi_base,
                   nr_lpis
                }
```

### 3) 每个中断

```
  irq_desc(virq)
   ├─ irq_data#1（mbigen 或 PCI chip）
   │     └─ parent_data ─► irq_data#2（ITS chip）
   │                          └─ parent_data ─► irq_data#3（GIC chip）
   ├─ handle_irq = handle_fasteoi_irq
   ├─ action ──► irqaction ──► 驱动 handler
   └─ irq_common_data.msi_desc ──► msi_desc

  每层 domain 各自的 revmap：hwirq → irq_data
      mbigen 域：pin 号
      ITS/GIC 域：LPI 号

  dev->msi.data->__domains[0] = { domain, store(xarray) } // todo: 这里的dev表示什么？msi，data，__domains[]的语义是什么？
      store[msi_index] ──► msi_desc {
            irq, msi_index, nvec_used,
            data.icookie,          // mbigen：type<<32 | pin
            msg,                   // PCI：最后一次写入的消息（缓存）
            pci {                  // 仅 PCI
                msi_mask / msix_ctrl,
                mask_base,         // MSI-X 表映射基址
                msi_attrib,
            }
        }
```

### 4) 硬件表与软件对象的对应

```
  ITS DTE            ↔  its_node.tables[GITS_BASER_TYPE_DEVICE]
  ITS ITT            ↔  its_device.itt
  LPI property 表    ↔  gic_rdists.prop_table_va
  LPI pending 表     ↔  per-CPU redistributor 的 pend_page
  PCI MSI Cap        ↔  pci_dev->msi_cap（配置空间偏移）
  PCI MSI-X 表       ↔  pci_dev->msix_base（ioremap 的 BAR 内存）
                       msi_desc->pci.mask_base
```

### 5) 结构体一句话说明

```
  irq_domain       一层控制器的“翻译 + 操作”插件（hwirq↔virq、chip、revmap）
  irq_desc         每根 virq 的状态/action/flow handler
  irq_data         一根中断在某一层的视图（hwirq/chip/chip_data/domain）
  irq_chip         每层的硬件操作集（mask/eoi/set_type/write_msi_msg…）
  msi_domain_info  MSI 域的配置单（flags/hwsize/chip/chip_data/alloc_data）
  msi_domain_ops   MSI 语义钩子（prepare/set_desc/msi_translate…）
  msi_desc         每个 MSI 向量的描述（index/irq/icookie/msg/pci 属性）
  its_node         一个 ITS 硬件块
  its_device       一个 DeviceID 及其 ITT/LPI 预留
```


Domain创建
-----------

### GIC domain

```
  gic_init_bases()                          drivers/irqchip/irq-gic-v3.c
    └─ gic_data.domain = irq_domain_create_tree(handle,
                             &gic_irq_domain_ops, &gic_data)   :2019  // todo: 所有行号都去掉
         · root 域，parent = NULL
         · chip = gic_eoimode1_chip（运行时按 EOImode 选择）
         · hwirq 空间 = INTID（含 LPI 8192+）
```

### ITS domain

每个 ITS 硬件块（DT 节点 / ACPI MADT Generic Translator 条目）probe 一次：

```
  its_probe_one(its)                        drivers/irqchip/irq-gic-v3-its.c:5229
    └─ its_init_domain(its)                 :5321 → :5129
        └─ msi_create_parent_irq_domain(&dom_info,
                                        &gic_v3_its_msi_parent_ops)  :5147
             dom_info.fwnode    = its->fwnode_handle
             dom_info.ops       = &its_domain_ops
             dom_info.parent    = its_parent（= gic_data.domain）
             dom_info.host_data = msi_domain_info {
                                      ops  = its_msi_domain_ops,
                                      data = its_node }
```

要点：

- ITS 域是 **MSI parent（NEXUS）域**，不是设备域；每个 ITS 硬件一个。
- 设备级域（mbigen/PCI）都以它为 parent。
- ITS 的每根中断 irq_data 上的 chip 由 `its_irq_domain_alloc()` 设置为
  `its_irq_chip`（含 MAPTI/DISCARD/MOVI/compose 等回调）。

### mbigen device domain

```
  mbigen_device_probe()                     drivers/irqchip/irq-mbigen.c:313
    ├─ OF ：每个 interrupt-controller 子节点：
    │     of_platform_device_create()  → 子设备继承 msi-parent 指定的 ITS 域
    │     mbigen_create_device_domain(&child->dev, num_pins, base)   :222
    └─ ACPI：整个 chip 一个域：
          mbigen_create_device_domain(&pdev->dev, num_pins, base)
    └─ msi_create_device_irq_domain(dev, MSI_DEFAULT_DOMAIN,
                                    &mbigen_msi_template, num_pins,
                                    NULL, base)             kernel/irq/msi.c:1029
         · parent   = dev->msi.domain（ITS 域）
         · fwnode   = dev->fwnode（客户端 interrupt-parent 指向的节点）
         · chip     = mbigen-v2
         · hwsize   = num_pins
         · 内部：init_dev_msi_info() 让 ITS 接管 msi_prepare，
                 并在建域时建 ITS 设备/ITT/MAPD
```

### PCIe 设备如何找见 ITS domain

结论：**probe 阶段不创建任何 ITS 子域，只继承父域；per-device MSI 域
在 MSI 使能时才创建。** 过程如下：

```
  host bridge 注册：
    pci_register_host_bridge()
      └─ pci_set_bus_msi_domain(bus)              drivers/pci/probe.c:1050 → :961
          └─ pci_host_bridge_msi_domain(bus)      :930
              ├─ OF  : of_msi_get_domain(..., DOMAIN_BUS_PCI_MSI)
              └─ ACPI: pci_host_bridge_acpi_msi_domain()
                         → IORT fwnode → irq_find_matching_fwnode()
          → dev_set_msi_domain(&bus->dev, ITS 域)

  设备枚举：
    pci_device_add()                              drivers/pci/probe.c:2764
      └─ pci_set_msi_domain(dev)                  :2710
          ├─ 若固件提供设备级域（pci_msi_get_device_domain）则用
          └─ 否则继承 dev->bus->dev.msi.domain
          → dev_set_msi_domain(&dev->dev, ITS 域)
```

之后，驱动程序调用 `pci_alloc_irq_vectors()` 使能 MSI/MSI-X 时，才在
ITS 父域之上创建 per-device 域：

```
  __pci_enable_msi_range()                     drivers/pci/msi/msi.c
    └─ pci_setup_msi_device_domain(dev, nvec)  :457
         → pci_create_device_domain()          drivers/pci/msi/irqdomain.c:198
         → msi_create_device_irq_domain(dev, ..., &pci_msi_template, nvec)

  __pci_enable_msix_range()
    └─ pci_setup_msix_device_domain(dev, hwsize)   :846
         → msi_create_device_irq_domain(dev, ..., &pci_msix_template, hwsize)

  建域内部：
    its_pci_msi_prepare()                      irq-gic-its-msi-parent.c:67
      · RID → DeviceID（iort_msi_map_id / of_msi_xlate）
      · nvec 取整/最小值
    its_create_device()                        irq-gic-v3-its.c:3464
      · 分配 ITT、预留 LPI 区间、下发 MAPD
```

所以：

- 文档原 TODO 的猜测基本正确：**PCIe 设备在 probe 时没有自己的域创建，
  只是继承 ITS 父域**；真正的中断分配逻辑在 `pci_alloc_irq_vectors()`
  里，那里会先建 per-device MSI/MSI-X 域，再分配中断。
- 与 mbigen 的区别只是：mbigen 的域在 probe 时建；PCIe 的域在 MSI 使能
  时建，二者都是 ITS 域的子域。

### 域创建点汇总

```
  域                  创建函数                          时机            parent
  ------------------------------------------------------------------------------
  GIC domain          irq_domain_create_tree            GIC 初始化      无
  ITS domain          msi_create_parent_irq_domain      每个 ITS probe  GIC
  mbigen device域     msi_create_device_irq_domain      mbigen probe    ITS
  PCI device域        msi_create_device_irq_domain      pci_alloc_      ITS
                                                        irq_vectors
```


中断分配
---------

### 连接在 mbigen 下的设备

代码主链（客户端驱动 `platform_get_irq()` 触发）：

```
  platform_get_irq() / acpi_irq_get() / of_irq_get()
   └─ irq_create_fwspec_mapping()                    kernel/irq/irqdomain.c:913
       ├─ irq_find_matching_fwspec(DOMAIN_BUS_ANY)   :525
       │    → fwnode 相等匹配到 mbigen device domain
       ├─ mbigen_domain_translate()                  irq-mbigen.c:170
       │    → hwirq = pin，校验 64..1407 与触发类型
       ├─ irq_domain_is_msi_device() → 走 wired 专用分配
       └─ msi_device_domain_alloc_wired()            kernel/irq/msi.c:1576
           ├─ msi_desc = kzalloc + xarray 分配索引   :1494/:1503
           │    icookie = (type << 32) | pin
           ├─ mbigen_domain_set_desc()               irq-mbigen.c:195
           │    → alloc_arg.hwirq = pin
           └─ __irq_domain_alloc_irqs(mbigen, ...)   irqdomain.c:1698
               ├─ irq_desc + 每 CPU 统计 + 亲和掩码
               ├─ 父层 irq_data（ITS、GIC）
               ├─ ITS 分配：its_alloc_device_irq()   gic-v3-its.c:3554
               │    bitmap_find_free_region(lpi_map) → LPI 号
               │    EventID = LPI 号 - lpi_base
               ├─ GIC 层：irq_data + handle_fasteoi_irq
               ├─ mbigen 层：irq_data(pin/chip/base)
               └─ 三层 revmap[hwirq] = irq_data
```

- **触发硬件配置**：本阶段没有。ITS 设备/ITT 与 MAPD 在更早的建域
  阶段已经完成；ITT 中的 EventID→LPI 映射要等激活时的 MAPTI。
  唯一例外是 SMMU 场景：`iommu_dma_prepare_msi()` 会为该向量准备
  MSI IOVA（IOMMU 页表副作用），使设备后续写到 IOVA 而非物理门铃。
- **主要数据结构建立处**：
  - `msi_desc`：`msi_alloc_desc()`（msi.c:76）
  - xarray 索引：`msi_insert_desc()`（msi.c:102）
  - `irq_desc`：`alloc_desc()`（irqdesc.c:430）
  - 父层 `irq_data`：`irq_domain_insert_irq_data()`（irqdomain.c:1353）
  - revmap：`irq_domain_insert_irq()`（irqdomain.c:1322）
  - LPI 位图占用：`bitmap_find_free_region()`（its.c:3559）

### PCIe 设备

`pci_alloc_irq_vectors()` 触发，MSI 与 MSI-X 分开：

```
  __pci_enable_msi_range() / __pci_enable_msix_range()
   │
   ├─ 1. msi_setup_device_data(dev)                 kernel/irq/msi.c:310
   │       → dev->msi.data + 空 xarray
   │
   ├─ 2. pci_setup_msi_device_domain(dev, nvec)
   │    / pci_setup_msix_device_domain(dev, hwsize) drivers/pci/msi/irqdomain.c
   │       → msi_create_device_irq_domain(PCI-MSI / PCI-MSIX 模板)
   │       → its_pci_msi_prepare()（RID→DevID、nvec）
   │       → its_create_device()：ITT + LPI 区间 + MAPD    [硬件：MAPD]
   │
   ├─ 3. 建立 msi_desc
   │    MSI  ：msi_setup_msi_desc() → 一个 desc，nvec_used = nvec
   │    MSI-X：msix_map_region() ioremap 表
   │           msix_setup_msi_descs() → 每个表项一个 desc
   │           desc->pci.mask_base = dev->msix_base
   │
   ├─ 4. pci_msi_setup_msi_irqs()                   irqdomain.c:11
   │       → msi_domain_alloc_irqs_all_locked()
   │       → 对每个 desc：
   │           set_desc：arg->hwirq = desc->msi_index
   │           __irq_domain_alloc_irqs()
   │             ├─ ITS 分配 LPI/EventID
   │             ├─ GIC 层 irq_data
   │             ├─ PCI 层 irq_data（PCI-MSI / PCI-MSIX chip）
   │             └─ revmap
   │
   └─ 5. 早期激活（PCI 模板带 MSI_FLAG_ACTIVATE_EARLY）
           msi_init_virq → irq_domain_activate_irq
             ├─ ITS：MAPTI                          [硬件：ITT]
             ├─ compose：addr = GITS_TRANSLATER，data = EventID
             └─ PCI chip write_msi_msg
                  MSI  ：写配置空间 MSI Cap 的地址/数据  [硬件]
                  MSI-X：写 BAR 里 MSI-X 表项（先 mask）  [硬件]
       MSI  ：最后 pci_msi_set_enable(dev, 1)
       MSI-X：清 MASKALL 位；每个向量保持 masked 直到 startup
```

要点：

- **PCIe 的“分配”阶段已经包含激活**（ACTIVATE_EARLY），因此 MSI 地址/
  数据在 `pci_alloc_irq_vectors()` 里就写进了设备；这与 mbigen 场景
  “分配不写硬件、激活才写”明显不同。
- MSI 多向量只写一次消息（设备硬件在 data 低位加向量号）；
  MSI-X 每个表项独立写。
- **触发硬件配置/表建立处**：
  - ITS ITT 与 MAPD：建域阶段
  - ITT 的 EventID→LPI（MAPTI）：分配阶段的早期激活
  - PCI MSI Cap / MSI-X 表项：分配阶段的早期激活
- **主要数据结构建立处**：
  - per-device MSI domain：`msi_create_device_irq_domain()`
  - `msi_desc`（MSI 一个、MSI-X 每向量一个）：PCI 核心 msi_setup_msi_desc /
    msix_setup_msi_descs
  - MSI-X 表映射：`msix_map_region()` → `dev->msix_base`
  - `desc->pci.mask_base / msix_ctrl / msi_mask`
  - `desc->msg`：`__pci_write_msi_msg()` 中缓存（msi.c:263）


中断激活
---------

### 连接在 mbigen 下的设备

由客户端 `request_irq()` 触发：

```
  request_threaded_irq()
   └─ __setup_irq()
       ├─ __irq_set_trigger()
       │    └─ mbigen_set_type()                     irq-mbigen.c:128
       │         → 写 TYPE 寄存器（level/edge）        [硬件]
       ├─ irq_activate() → irq_domain_activate_irq()
       │    └─ __irq_domain_activate_irq()（先父后子）
       │        ├─ ITS：its_irq_domain_activate()     its.c:3717
       │        │    ├─ col_map[event] = cpu
       │        │    └─ MAPTI(DevID,EventID)→(LPI,col) [硬件：ITT]
       │        └─ mbigen：msi_domain_activate()
       │             ├─ compose（ITS 提供）：
       │             │    msg = {GITS_TRANSLATER, EventID}
       │             └─ mbigen_write_msi_msg()
       │                  → VECTOR[21:12] = EventID    [硬件]
       ├─ irq_startup()
       │    ├─ irq_enable → unmask
       │    │    └─ its_unmask_irq()
       │    │         → LPI property 使能 + INV         [硬件内存表]
       │    └─ irq_setup_affinity()
       │         └─ its_set_affinity → MOVI（需要时）   [硬件]
       └─ action 挂到 desc->action
```

- 顺序：TYPE → MAPTI → VECTOR → LPI 使能；
  LPI 在最后才 enabled，所以前几步的窗口不会产生假中断。

### PCIe 设备

PCIe 已在 `pci_alloc_irq_vectors()` 完成激活（ACTIVATE_EARLY）；
`request_irq()` 主要只做“放行”：

```
  request_threaded_irq()
   └─ __setup_irq()
       ├─ irq_activate()
       │    → 已激活（IRQD_ACTIVATED）→ 跳过，不重写消息
       ├─ irq_startup()
       │    ├─ pci_irq_startup_msi() / pci_irq_startup_msix()
       │    │    ├─ 清设备侧 mask
       │    │    │    MSI  ：清 MSI Mask Bits              [硬件]
       │    │    │    MSI-X：清 Vector Control 的 Mask 位  [硬件]
       │    │    └─ cond_startup_parent()
       │    │         → irq_chip_unmask_parent()
       │    │              → ITS：LPI property 使能 + INV   [硬件内存表]
       │    └─ affinity：ITS MOVI（ARM64 下消息不变）
       └─ action 挂到 desc->action
```

与 mbigen 的差别：

```
  步骤                mbigen                  PCIe
  ----------------------------------------------------------------
  设备消息写入        request_irq 时           pci_alloc_irq_vectors 时
  MAPTI（ITT）        request_irq 时           pci_alloc_irq_vectors 时
  设备侧 mask         ——                       request_irq 时清
  LPI property 使能   request_irq 时           request_irq 时
```

释放方向同理：`free_irq()` → deactivate → ITS DISCARD，PCI 侧把对应
向量重新 mask；消息本身不需要清除——ITS 侧的 (DevID, EventID) 映射
已经删除，残留消息不会再命中。


中断运行流程
-------------

### mbigen 及其外设

硬件路径：

```
  外设 pin 有效
   → mbigen 按 VECTOR 内容发起 MSI 写：
        地址 = 内建 doorbell（GITS_TRANSLATER）
        data = EventID
        源   = 预设 DeviceID
   → ITS 查 DTE[DevID] → ITT[EventID] → {LPI, collection}
   → 对应 redistributor 置 LPI pending
   → CPU 收到中断
```

软件路径：

```
  el1_irq → gic_handle_irq()                       irq-gic-v3.c:915
   ├─ gic_read_iar() 读 ICC_IAR1_EL1 → LPI 号
   │    （硬件清 pending、置 active）
   ├─ gic_complete_ack() → ICC_EOIR1_EL1（优先级下降）
   └─ generic_handle_domain_irq(GIC 域, LPI)
       └─ 查 GIC 域 revmap[LPI] → irq_desc
           └─ handle_fasteoi_irq()             // todo: 这个是哪一层的handler?
               ├─ 驱动 handler（action->handler）  // todo: 什么时候挂上的，这里的各层之间的逻辑关系是什么？
               └─ chip->irq_eoi = mbigen_eoi_irq()  // todo: 怎么拿到这个chip的？chip是外设还是mbigen？
                    ├─ 写 mbigen CLEAR 寄存器（清 pin 锁存）  [硬件]
                    └─ irq_chip_eoi_parent()  // todo: 为什么要一层一层eoi？
                         → ITS → GIC（LPI 无需 DIR，直接返回）
```

- 电平源未撤时，mbigen 会再次发 doorbell，形成再次中断；
  `CLEAR` 只清 mbigen 自身锁存，源由外设驱动清除。
- 边沿中断只触发一次。

### PCIe 设备

硬件路径：

```
  设备按 MSI Cap / MSI-X 表项发起写：
        地址 = ITS doorbell（或 SMMU 场景下的 IOVA）
        data = EventID
        源   = 设备 RID（经互连/SMMU 映射成 IORT 规定的 DevID）
   → ITS 查 ITT → LPI → redistributor → CPU
```

软件路径：与 mbigen 共用 GIC 入口，只是 `irq_desc` 的最外层 chip 不同：

```
  gic_handle_irq → IAR → revmap → handle_fasteoi_irq
   ├─ action->handler（PCI 驱动）
   └─ irq_eoi：
        PCI-MSI/PCI-MSIX chip 无自定义 eoi
          → msi_lib 补的 irq_chip_eoi_parent
          → ITS → GIC（LPI 无 DIR）
```

- mask/unmask：
  - MSI：写设备的 MSI Mask Bits（若支持）；
  - MSI-X：写表项 Vector Control 的 Mask 位（先 mask 再改表项）。
  - 父层 LPI 的 mask 由 startup/shutdown 的 `cond_startup_parent()`
    处理（`MSI_FLAG_PCI_MSI_MASK_PARENT`）。
- PCI 模板的 chip 带 `IRQCHIP_ONESHOT_SAFE`，线程化中断时省去 mask
  往返。
- 设备 MSI-X 表项更新必须先 mask，这是 PCI 规范要求；Linux 在
  `pci_write_msg_msix()` 中自动处理。

### 两类场景运行期对比

```
  项目                mbigen                      PCIe
  --------------------------------------------------------------------
  中断入口            GIC IAR + revmap            相同
  flow handler        handle_fasteoi_irq          相同
  EOI 实质动作        清 mbigen CLEAR 寄存器      无额外动作
  mask 手段           委托 ITS 改 LPI 属性        设备 mask 位/表项
  MSI 消息再次触发    电平未撤则重复              设备行为决定
```


附：关键代码索引
-----------------

```
  GIC domain 创建          drivers/irqchip/irq-gic-v3.c:2019
  ITS domain 创建          drivers/irqchip/irq-gic-v3-its.c:5129
  ITS 设备/ITT 创建        drivers/irqchip/irq-gic-v3-its.c:3464
  MAPC（collection）       drivers/irqchip/irq-gic-v3-its.c:3286
  ITS alloc/activate       drivers/irqchip/irq-gic-v3-its.c:3682 / 3717
  compose msi msg          drivers/irqchip/irq-gic-v3-its.c:1814
  mbigen domain 创建       drivers/irqchip/irq-mbigen.c:222
  mbigen translate/type    drivers/irqchip/irq-mbigen.c:170 / 128
  mbigen write_msi_msg     drivers/irqchip/irq-mbigen.c:150
  mbigen eoi               drivers/irqchip/irq-mbigen.c:116
  MSI 设备域创建           kernel/irq/msi.c:1029
  wired 分配               kernel/irq/msi.c:1576
  MSI 激活                 kernel/irq/msi.c:681
  irq_data 链/revmap       kernel/irq/irqdomain.c:1353 / 1322
  PCI device 域创建        drivers/pci/msi/irqdomain.c:239 / 272
  PCI 消息写入             drivers/pci/msi/msi.c:248
  MSI-X 表映射             drivers/pci/msi/msi.c:572
  RID→DeviceID             drivers/pci/msi/irqdomain.c:364
```
