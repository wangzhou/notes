-v0.1 Sherlock 2026.11.26 init
-v0.2 Sherlock 2026.11.26 补齐host侧TODO分析
-v0.3 Sherlock 2026.12.12 ...

简介：本文分析Linux MSI中断框架，基于ARM64体系架构。只讨论host侧的中断分析，代码基线为v7.2-rc5。

硬件逻辑
---------

MSI相关的场景可以归为两大类：

1. PCI/PCIe设备可以发出MSI。对于MSI，地址/数据存放在配置空间的MSI Capability中，
   对于MSI-X，每个向量一条表项，存放在设备的BAR内存中。PCI/PCIe设备触发中断时，
   向配置好的地址写入配置好的数据。

2. 线中断转MSI。外设把自己的线中断连到可以发出MSI的中断控制器，这个中断控制器根据
   配置把线中断转成MSI发送给ITS。海思的mbigen以及GICv5里的IWB都是具体的例子。

   mbigen把外设的线接到自己的pin上，pin触发时代替外设向ITS的doorbell(GITS_TRANSLATER)
   发起MSI写。消息内容来自mbigen每个pin的VECTOR寄存器：DevID + EventID。

两种场景下，硬件个部件间的示意图如下：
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
ITS/GIC详细逻辑可以参考[这里](https://wangzhou.github.io/ARM-GIC硬件逻辑总结/)。device MSI中断的信息包括哪个设备、设备上的哪个中断、
以及发给哪个ITS。设备信息一般是硬件定死的，通过ACPI/DTS把这个信息告诉内核，设备
上的中断信息以及发送目的ITS信息，需要软件配置到设备或者mbigen上，PCI设备(PCIe/PCI)
和通过mbigen发送MSI的情况，这里的配置有所不同。

固件描述
---------

这里只看ACPI的描述方式，ACPI下由三张表配合描述：

```
  MADT : GIC/ITS等中断控制器硬件实例
  IORT : 拓扑与ID映射(谁向哪个ITS发MSI、DeviceID是多少)
  DSDT : 设备节点、寄存器资源、线中断资源
```

### 场景一：mbigen及其外设

1) GIC/ITS的MADT描述(示例)
```
  [GICC]   每个CPU一条
  [GICD]   GIC Distributor
  [GICR]   GIC Redistributor
  [GIC ITS] type = 0x0F
            GIC ITS ID = 1
            Base       = 0x0C600000
```

2) IORT：ITS Group + mbigen的Named Component(示例)

```
  ITS Group节点(type = 0x00)
      Identifier = 1                        // 与MADT的GIC ITS ID对应

  Named Component节点(type = 0x01)          // mbigen
      HID = "HISI0152", UID = 0
      ID mapping:
          input_base       = 0x00000
          id_count         = 1
          output_base      = 0x40800        // 给ITS用的DeviceID
          output_reference = ITS Group节点
          flags            = SingleMapping
```
意义：Linux建mbigen域时，`its_pmsi_prepare()` → `iort_pmsi_get_msi_info()`从这里
取到DevID=0x40800，交给ITS建ITT。同时`acpi_configure_pmsi_domain()`用同一映射找到
ITS父域，写进`mbigen设备->dev.msi.domain`。(todo)

3) DSDT：mbigen节点 + 外设节点(示例)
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
_SB.MBI0表示HNS0接到如上定义的mbigen，中断列表里的数字是mbigen的pin号。mbigen节点
中的num-pins是该mbigen支持需要中断数量，决定ITS ITT大小。

4) Linux侧对应关系
```
  MADT          → GIC domain、每个ITS hardware的ITS domain
  IORT          → (a) mbigen设备->dev.msi.domain = ITS父域
                  (b) 建域时取DeviceID
  DSDT MBI0     → 驱动匹配HISI0152 + num-pins + 寄存器窗口
  DSDT HNS0     → platform_get_irq时由ResourceSource找到mbigen设备
```

### 场景二：PCIe

1) GIC/ITS：同场景一的MADT GIC ITS + IORT ITS Group。

2) IORT：PCI Root Complex节点(type = 0x02)(示例)

```
  PCI Root Complex节点
      ID mapping:
          input_base       = 0x00000000   // RID输入范围的起始
          id_count         = 0x00010000   // 64K个RID
          output_base      = 0x00000000   // 输出DeviceID基(identity示例)
          output_reference = ITS Group节点
          flags            = SingleMapping
```
如果中间有SMMU，IORT里会是RC → SMMU → ITS的映射链。映射可以是identity，也可以用
output_base做偏移，就是RID按input_base和output_base的关系做一一映射。Linux在MSI
分配时按(input_base,id_count)匹配RID并算出DevID。

3) DSDT：只描述host bridge，不描述MSI
```
  Device (PCI0) {
      Name (_HID, "PNP0A08")
      Name (_CRS, ResourceTemplate () {
          // bus range、MMIO、IO窗口
      })
      // 设备下的PCIe设备由配置空间枚举发现
  }
```
PCIe设备的MSI/MSI-X能力在设备配置空间里，不需要ACPI中断资源描述。固件只负责IORT的
RID→DeviceID映射和ITS拓扑。

4) Linux侧对应关系
```
 host bridge注册：
     pci_set_bus_msi_domain() → pci_host_bridge_acpi_msi_domain()
       → IORT提供的fwnode → irq_find_matching_fwnode(DOMAIN_BUS_PCI_MSI)
       → bus->dev.msi.domain = ITS父域

 设备枚举：
     pci_device_add() → pci_set_msi_domain()
       → dev->msi.domain = 外设自己的域(若有固件覆盖)，否则继承bus->dev.msi.domain

 MSI分配：
     its_pci_msi_prepare()
       |─ 校验dev_is_pci()
       |─ 处理DMA alias：
       |  pci_for_each_dma_alias()找到实际出现在总线上的RID(桥后设备/多功能设备
       |  可能共用同一个RID)。若alias设备不是自己，统计其下所有外设的向量数，
       |  并把该ITS DevID标记为共享(MSI_ALLOC_FLAGS_PROXY_DEVICE)
       |─ pci_msi_domain_get_msi_rid() → iort_msi_map_id(RID) → 固件映射后的DeviceID
       |─ nvec = max(nvec, alias_count)，向上取2的幂，DeviceID为0(DevID未接线的系统)时至少32
       └─ 调ITS父域的msi_prepare：建/复用its_device、ITT、预留LPI区间
```

基本数据结构
-------------

### 1) Domain树
```
  GIC domain (root)                      ← 全局唯一
    │  ops = gic_irq_domain_ops
    │  chip= gic_eoimode1_chip
    │  parent = NULL, root = 自己
    │
    ├── ITS domain ×N                    ← 每个ITS设备一个
    │     fwnode    = ITS的fwnode
    │     ops       = its_domain_ops
    │     host_data = msi_domain_info { ops=its_msi_domain_ops,
    │                                   data=its_node }
    │     msi_parent_ops = gic_v3_its_msi_parent_ops
    │     parent    = GIC domain
    │       ┌──────────────┴─────────────────┐
    │       ▼                                ▼
    │   mbigen外设域                     PCI外设MSI/MSIX域
    │   (OF:每个intc子节点一个;          (每个PCIe外设，MSI使能时创建)
    │    ACPI:整个chip一个)
    │    fwnode = intc子节点              fwnode = dev->fwnode
    │    chip_data = mbigen寄存器基址      chip = PCI-MSI / PCI-MSIX
    │    chip = mbigen-v2
    └── ...
```
todo：mbigen domain和PCI domain有点怪异，整体搞成树状结构吧。

### 2) ITS内部数据结构(两类场景共用)
```
  its_node                        // 每个its_node对应一个ITS硬件实例
   ├─ base                        // ITS寄存器基地址
   ├─ cmd queue(CBASER/CREADR/CWRITER)
   ├─ tables[BASER] ──► Device Table(DTE，内存)
   ├─ collections[cpu] { col_id, target_address }
   └─ its_device_list
        └─ its_device             // 发给这个ITS MSI的外设，也就是PCI设备或者mbigen
             ├─ device_id
             ├─ itt ──► ITT内存
             └─ event_map {
                   lpi_map,       // 本设备占用的LPI位图
                   col_map,       // EventID → CPU
                   lpi_base,
                   nr_lpis
                }
```

### 3) 每个中断
```
  irq_desc(virq)
   ├─ irq_data#1(mbigen或PCI chip)
   │     └─ parent_data ─► irq_data#2(ITS chip)
   │                          └─ parent_data ─► irq_data#3(GIC chip)
   ├─ handle_irq = handle_fasteoi_irq
   ├─ action ──► irqaction ──► 驱动handler
   └─ irq_common_data.msi_desc ──► msi_desc

每层domain各自的revmap：hwirq → irq_data，各个domain的hwirq是：mbigen域为pin号，
ITS/GIC域为LPI号。

  dev->msi.data->__domains[0] = { domain, store(xarray) }
      store[msi_index] ──► msi_desc {
            irq, msi_index, nvec_used,
            data.icookie,          // mbigen：type<<32 | pin
            msg,                   // PCI：最后一次写入的消息(缓存)
            pci {                  // 仅PCI
                msi_mask / msix_ctrl,
                mask_base,         // MSI-X表映射基址
                msi_attrib,
            }
        }
      msi.domain                   // 父域
```

说明(dev / msi / data / __domains的语义)：
(todo：这些内容整合到如上的数据结构中, 比如msi.domain就在上面直接加上)

  dev
      本MSI域所属外设的设备对象：
        · mbigen场景：OF下intc子节点对应的platform_device；
          ACPI下MBI0对应的platform_device
        · PCIe场景：pci_dev内嵌的struct device

  dev->msi
      struct dev_msi_info，每个设备一份，两个字段：
        .domain  父域(固件/总线继承来的ITS域)
        .data    本设备的MSI记账数据

  dev->msi.data
      struct msi_device_data，由msi_setup_device_data()通过devres
      分配，设备销毁时自动回收。内容：
        .mutex        保护下面所有内容
        .__domains[]  按domain id索引的数组

  __domains[0]
      MSI_DEFAULT_DOMAIN(0号域)，类型struct msi_dev_domain：
        .domain  建在此设备上的per-device MSI域
                 (mbigen外设域 / PCI-MSI(X)外设域)
        .store   xarray：msi_index → msi_desc

  两条链要分清：
      dev->msi.domain                      → 共享的父域(ITS域)
      dev->msi.data->__domains[0].domain   → 本外设自己的域

### 4) 结构体总结
```
  irq_domain       一层控制器的“翻译 + 操作”插件(hwirq↔virq、chip、revmap)
  irq_desc         每根virq的状态/action/flow handler
  irq_data         一根中断在某一层的视图(hwirq/chip/chip_data/domain)
  irq_chip         每层的硬件操作集(mask/eoi/set_type/write_msi_msg…)
  msi_domain_info  MSI域的配置单(flags/hwsize/chip/chip_data/alloc_data)
  msi_domain_ops   MSI语义钩子(prepare/set_desc/msi_translate…)
  msi_desc         每个MSI向量的描述(index/irq/icookie/msg/pci属性)
  its_node         一个ITS设备(硬件实例)
  its_device       ITS内部一个DeviceID的条目(ITT/LPI预留的载体)
```

Domain创建
-----------

### GIC domain
```
  gic_init_bases()                          drivers/irqchip/irq-gic-v3.c
    └─ gic_data.domain = irq_domain_create_tree(handle,
                             &gic_irq_domain_ops, &gic_data)
         · root域，parent = NULL
         · chip = gic_eoimode1_chip(运行时按EOImode选择)
         · hwirq空间 = INTID(含LPI 8192+)
```

### ITS domain
每个ITS设备(ACPI MADT Generic Translator条目)probe一次：
```
  its_probe_one(its)                        drivers/irqchip/irq-gic-v3-its.c
    └─ its_init_domain(its)
        └─ msi_create_parent_irq_domain(&dom_info, &gic_v3_its_msi_parent_ops)  
             dom_info.fwnode    = its->fwnode_handle
             dom_info.ops       = &its_domain_ops
             dom_info.parent    = its_parent(= gic_data.domain)
             dom_info.host_data = msi_domain_info {
                                      ops  = its_msi_domain_ops,
                                      data = its_node }
```

要点：

- ITS域是**MSI parent(NEXUS)域**，不是设备域；每个ITS硬件一个。
- 外设域(mbigen/PCI)都以它为parent。
- ITS的每根中断irq_data上的chip由`its_irq_domain_alloc()`设置为
  `its_irq_chip`(含MAPTI/DISCARD/MOVI/compose等回调)。

### mbigen device domain
```
  mbigen_device_probe()                     drivers/irqchip/irq-mbigen.c
    |─ ACPI：整个chip一个域：
    |     mbigen_create_device_domain(&pdev->dev, num_pins, base)
    └─ msi_create_device_irq_domain(dev, MSI_DEFAULT_DOMAIN,
                                    &mbigen_msi_template, num_pins,
                                    NULL, base)             kernel/irq/msi.c
         · parent   = dev->msi.domain(ITS域)
         · fwnode   = dev->fwnode(客户端interrupt-parent指向的节点)
         · chip     = mbigen-v2
         · hwsize   = num_pins
         · 内部：init_dev_msi_info()让ITS接管msi_prepare，并在建域时建its_device/ITT/MAPD
```

### PCIe设备如何找见ITS domain

结论：probe阶段不创建任何ITS子域，只继承父域；per-device MSI域在MSI使能时才创建。
过程如下：
```
  host bridge注册：
    pci_register_host_bridge()
      └─ pci_set_bus_msi_domain(bus)              drivers/pci/probe.c → 
          └─ pci_host_bridge_msi_domain(bus)      
              ├─ OF  : of_msi_get_domain(..., DOMAIN_BUS_PCI_MSI)
              └─ ACPI: pci_host_bridge_acpi_msi_domain()
                         → IORT fwnode → irq_find_matching_fwnode()
          → dev_set_msi_domain(&bus->dev, ITS域)

  设备枚举：
    pci_device_add()                              drivers/pci/probe.c
      └─ pci_set_msi_domain(dev)                  
          ├─ 若固件提供外设自己的域(pci_msi_get_device_domain)则用
          └─ 否则继承dev->bus->dev.msi.domain
          → dev_set_msi_domain(&dev->dev, ITS域)
```

之后，驱动程序调用`pci_alloc_irq_vectors()`使能MSI/MSI-X时，才在
ITS父域之上创建per-device域：
```
  __pci_enable_msi_range()                     drivers/pci/msi/msi.c
    └─ pci_setup_msi_device_domain(dev, nvec)  
         → pci_create_device_domain()          drivers/pci/msi/irqdomain.c
         → msi_create_device_irq_domain(dev, ..., &pci_msi_template, nvec)

  __pci_enable_msix_range()
    └─ pci_setup_msix_device_domain(dev, hwsize)   
         → msi_create_device_irq_domain(dev, ..., &pci_msix_template, hwsize)

  建域内部：
    its_pci_msi_prepare()                      irq-gic-its-msi-parent.c
      · RID → DeviceID(iort_msi_map_id / of_msi_xlate)
      · nvec取整/最小值
    its_create_device()                        irq-gic-v3-its.c
      · 分配ITT、预留LPI区间、下发MAPD
```

所以：

- 文档原TODO的猜测基本正确：**PCIe设备在probe时没有自己的域创建，
  只是继承ITS父域**；真正的中断分配逻辑在`pci_alloc_irq_vectors()`
  里，那里会先建per-device MSI/MSI-X域，再分配中断。
- 与mbigen的区别只是：mbigen的域在probe时建；PCIe的域在MSI使能
  时建，二者都是ITS域的子域。

中断分配
---------

### 连接在mbigen下的设备
代码主链(客户端驱动`platform_get_irq()`触发)：
```
  platform_get_irq() / acpi_irq_get() / of_irq_get()
   └─ irq_create_fwspec_mapping()                    kernel/irq/irqdomain.c
       ├─ irq_find_matching_fwspec(DOMAIN_BUS_ANY)   
       │    → fwnode相等匹配到mbigen device domain
       ├─ mbigen_domain_translate()                  irq-mbigen.c
       │    → hwirq = pin，校验64..1407与触发类型
       ├─ irq_domain_is_msi_device() → 走wired专用分配
       └─ msi_device_domain_alloc_wired()            kernel/irq/msi.c
           ├─ msi_desc = kzalloc + xarray分配索引
           │    icookie = (type << 32) | pin
           ├─ mbigen_domain_set_desc()               irq-mbigen.c
           │    → alloc_arg.hwirq = pin
           └─ __irq_domain_alloc_irqs(mbigen, ...)   irqdomain.c
               ├─ irq_desc + 每CPU统计 + 亲和掩码
               ├─ 父层irq_data(ITS、GIC)
               ├─ ITS分配：its_alloc_device_irq()    gic-v3-its.c
               │    bitmap_find_free_region(lpi_map) → LPI号
               │    EventID = LPI号 - lpi_base
               ├─ GIC层：irq_data + handle_fasteoi_irq
               ├─ mbigen层：irq_data(pin/chip/base)
               └─ 三层revmap[hwirq] = irq_data
```

- **触发硬件配置**：本阶段没有。its_device/ITT与MAPD在更早的建域
  阶段已经完成；ITT中的EventID→LPI映射要等激活时的MAPTI。
  唯一例外是SMMU场景：`iommu_dma_prepare_msi()`会为该向量准备
  MSI IOVA(IOMMU页表副作用)，使设备后续写到IOVA而非物理门铃。
- **主要数据结构建立处**：
  - `msi_desc`：`msi_alloc_desc()`(msi.c)
  - xarray索引：`msi_insert_desc()`(msi.c)
  - `irq_desc`：`alloc_desc()`(irqdesc.c)
  - 父层`irq_data`：`irq_domain_insert_irq_data()`(irqdomain.c)
  - revmap：`irq_domain_insert_irq()`(irqdomain.c)
  - LPI位图占用：`bitmap_find_free_region()`(its.c)

### PCIe设备

`pci_alloc_irq_vectors()`触发，MSI与MSI-X分开：

```
  __pci_enable_msi_range() / __pci_enable_msix_range()
   │
   ├─ 1. msi_setup_device_data(dev)                 kernel/irq/msi.c
   │       → dev->msi.data + 空xarray
   │
   ├─ 2. pci_setup_msi_device_domain(dev, nvec)
   │    / pci_setup_msix_device_domain(dev, hwsize) drivers/pci/msi/irqdomain.c
   │       → msi_create_device_irq_domain(PCI-MSI / PCI-MSIX模板)
   │       → its_pci_msi_prepare()(RID→DevID、nvec)
   │       → its_create_device()：ITT + LPI区间 + MAPD     [硬件：MAPD]
   │
   ├─ 3. 建立msi_desc
   │    MSI  ：msi_setup_msi_desc() → 一个desc，nvec_used = nvec
   │    MSI-X：msix_map_region() ioremap表
   │           msix_setup_msi_descs() → 每个表项一个desc
   │           desc->pci.mask_base = dev->msix_base
   │
   ├─ 4. pci_msi_setup_msi_irqs()                   irqdomain.c
   │       → msi_domain_alloc_irqs_all_locked()
   │       → 对每个desc：
   │           set_desc：arg->hwirq = desc->msi_index
   │           __irq_domain_alloc_irqs()
   │             ├─ ITS分配LPI/EventID
   │             ├─ GIC层irq_data
   │             ├─ PCI层irq_data(PCI-MSI / PCI-MSIX chip)
   │             └─ revmap
   │
   └─ 5. 早期激活(PCI模板带MSI_FLAG_ACTIVATE_EARLY)
           msi_init_virq → irq_domain_activate_irq
             ├─ ITS：MAPTI                          [硬件：ITT]
             ├─ compose：addr = GITS_TRANSLATER，data = EventID
             └─ PCI chip write_msi_msg
                  MSI  ：写配置空间MSI Cap的地址/数据    [硬件]
                  MSI-X：写BAR里MSI-X表项(先mask)       [硬件]
       MSI  ：最后pci_msi_set_enable(dev, 1)
       MSI-X：清MASKALL位；每个向量保持masked直到startup
```

要点：

- **PCIe的“分配”阶段已经包含激活**(ACTIVATE_EARLY)，因此MSI地址/
  数据在`pci_alloc_irq_vectors()`里就写进了设备；这与mbigen场景
  “分配不写硬件、激活才写”明显不同。
- MSI多向量只写一次消息(设备硬件在data低位加向量号)；
  MSI-X每个表项独立写。
- **触发硬件配置/表建立处**：
  - ITS ITT与MAPD：建域阶段
  - ITT的EventID→LPI(MAPTI)：分配阶段的早期激活
  - PCI MSI Cap / MSI-X表项：分配阶段的早期激活
- **主要数据结构建立处**：
  - per-device MSI domain：`msi_create_device_irq_domain()`
  - `msi_desc`(MSI一个、MSI-X每向量一个)：PCI核心msi_setup_msi_desc /
    msix_setup_msi_descs
  - MSI-X表映射：`msix_map_region()` → `dev->msix_base`
  - `desc->pci.mask_base / msix_ctrl / msi_mask`
  - `desc->msg`：`__pci_write_msi_msg()`中缓存(msi.c)


中断激活
---------

### 连接在mbigen下的设备

由客户端`request_irq()`触发：

```
  request_threaded_irq()
   └─ __setup_irq()
       ├─ __irq_set_trigger()
       │    └─ mbigen_set_type()                     irq-mbigen.c
       │         → 写TYPE寄存器(level/edge)          [硬件]
       ├─ irq_activate() → irq_domain_activate_irq()
       │    └─ __irq_domain_activate_irq()(先父后子)
       │        ├─ ITS：its_irq_domain_activate()     its.c
       │        │    ├─ col_map[event] = cpu
       │        │    └─ MAPTI(DevID,EventID)→(LPI,col) [硬件：ITT]
       │        └─ mbigen：msi_domain_activate()
       │             ├─ compose(ITS提供)：
       │             │    msg = {GITS_TRANSLATER, EventID}
       │             └─ mbigen_write_msi_msg()
       │                  → VECTOR[21] = EventID    [硬件]
       ├─ irq_startup()
       │    ├─ irq_enable → unmask
       │    │    └─ its_unmask_irq()
       │    │         → LPI property使能 + INV          [硬件内存表]
       │    └─ irq_setup_affinity()
       │         └─ its_set_affinity → MOVI(需要时)   [硬件]
       └─ action挂到desc->action
```

- 顺序：TYPE → MAPTI → VECTOR → LPI使能；
  LPI在最后才enabled，所以前几步的窗口不会产生假中断。

### PCIe设备

PCIe已在`pci_alloc_irq_vectors()`完成激活(ACTIVATE_EARLY)；
`request_irq()`主要只做“放行”：
```
  request_threaded_irq()
   └─ __setup_irq()
       ├─ irq_activate()
       │    → 已激活(IRQD_ACTIVATED)→ 跳过，不重写消息
       ├─ irq_startup()
       │    ├─ pci_irq_startup_msi() / pci_irq_startup_msix()
       │    │    ├─ 清设备侧mask
       │    │    │    MSI  ：清MSI Mask Bits               [硬件]
       │    │    │    MSI-X：清Vector Control的Mask位      [硬件]
       │    │    └─ cond_startup_parent()
       │    │         → irq_chip_unmask_parent()
       │    │              → ITS：LPI property使能 + INV    [硬件内存表]
       │    └─ affinity：ITS MOVI(ARM64下消息不变)
       └─ action挂到desc->action
```

与mbigen的差别：

```
  步骤                mbigen                  PCIe
  ----------------------------------------------------------------
  设备消息写入        request_irq时            pci_alloc_irq_vectors时
  MAPTI(ITT)        request_irq时            pci_alloc_irq_vectors时
  设备侧mask          ——                       request_irq时清
  LPI property使能    request_irq时            request_irq时
```

释放方向同理：`free_irq()` → deactivate → ITS DISCARD，PCI侧把对应
向量重新mask；消息本身不需要清除——ITS侧的(DevID, EventID)映射
已经删除，残留消息不会再命中。


中断运行流程
-------------

### mbigen及其外设

硬件路径：
```
  外设pin有效
   → mbigen按VECTOR内容发起MSI写：
        地址 = 内建doorbell(GITS_TRANSLATER)
        data = EventID
        源   = 预设DeviceID
   → ITS查DTE[DevID] → ITT[EventID] → {LPI, collection}
   → 对应redistributor置LPI pending
   → CPU收到中断
```

软件路径：
```
  el1_irq → gic_handle_irq()                       irq-gic-v3.c
   ├─ gic_read_iar()读ICC_IAR1_EL1 → LPI号
   │    (硬件清pending、置active)
   ├─ gic_complete_ack() → ICC_EOIR1_EL1(优先级下降)
   └─ generic_handle_domain_irq(GIC域, LPI)
       └─ 查GIC域revmap[LPI] → irq_desc
           └─ handle_fasteoi_irq()
               ├─ 驱动handler(action->handler)
               └─ chip->irq_eoi = mbigen_eoi_irq()
                    ├─ 写mbigen CLEAR寄存器(清pin锁存)      [硬件]
                    └─ irq_chip_eoi_parent()
                         → ITS → GIC(LPI无需DIR，直接返回)
```

关于这几个问题的说明：

- handle_fasteoi_irq是**irq_desc的flow handler**，不属于某一层domain。
  它在分配中断时由GIC域设置(gic_irq_domain_map →
  irq_domain_set_info(..., handle_fasteoi_irq))，存放在
  irq_desc->handle_irq；入口generic_handle_domain_irq()查到desc后
  调用它。三层domain共用同一个irq_desc，所以“哪一层的handler”
  没有意义；层次体现在desc->irq_data.chip链上。

- 驱动handler(action)由外设驱动调用request_irq()注册：
  request_threaded_irq → __setup_irq → 最后*old_ptr = new把action
  挂到desc->action。handle_fasteoi_irq → handle_irq_event()遍历
  desc->action链调用它。它与irq_domain层无关，是中断处理的终点。

- handle_fasteoi_irq里的chip来自desc->irq_data.chip，即**最外层
  irq_data的chip**：mbigen场景是mbigen-v2 chip，PCI场景是
  PCI-MSI / PCI-MSIX chip。外设本身没有irq_chip；chip在分配阶段由
  msi_init → irq_domain_set_hwirq_and_chip()装到对应层的irq_data上。

- 一层一层EOI是分层中断的通用契约：每层可能都有自己的收尾动作。
  mbigen层清自己的锁存；ITS层只是转发；GIC层对LPI无需DIR
  (优先级下降已在入口ICC_EOIR1_EL1完成)，对SPI等非LPI中断
  才做deactivate。跳过某一层就可能漏掉该层的硬件状态清理。

- 电平源未撤时，mbigen会再次发doorbell，形成再次中断；
  `CLEAR`只清mbigen自身锁存，源由外设驱动清除。
- 边沿中断只触发一次。

### PCIe设备

硬件路径：
```
  设备按MSI Cap / MSI-X表项发起写：
        地址 = ITS doorbell(或SMMU场景下的IOVA)
        data = EventID
        源   = 设备RID(经互连/SMMU映射成IORT规定的DevID)
   → ITS查ITT → LPI → redistributor → CPU
```

软件路径：与mbigen共用GIC入口，只是`irq_desc`的最外层chip不同：
```
  gic_handle_irq → IAR → revmap → handle_fasteoi_irq
   ├─ action->handler(PCI驱动)
   └─ irq_eoi：
        PCI-MSI/PCI-MSIX chip无自定义eoi
          → msi_lib补的irq_chip_eoi_parent
          → ITS → GIC(LPI无DIR)
```

- mask/unmask：
  - MSI：写设备的MSI Mask Bits(若支持)；
  - MSI-X：写表项Vector Control的Mask位(先mask再改表项)。
  - 父层LPI的mask由startup/shutdown的`cond_startup_parent()`
    处理(`MSI_FLAG_PCI_MSI_MASK_PARENT`)。
- PCI模板的chip带`IRQCHIP_ONESHOT_SAFE`，线程化中断时省去mask
  往返。
- 设备MSI-X表项更新必须先mask，这是PCI规范要求；Linux在
  `pci_write_msg_msix()`中自动处理。

### 两类场景运行期对比

```
  项目                mbigen                      PCIe
  --------------------------------------------------------------------
  中断入口            GIC IAR + revmap            相同
  flow handler        handle_fasteoi_irq          相同
  EOI实质动作         清mbigen CLEAR寄存器        无额外动作
  mask手段            委托ITS改LPI属性            设备mask位/表项
  MSI消息再次触发     电平未撤则重复              设备行为决定
```


附：关键代码索引
-----------------

```
  GIC domain创建           drivers/irqchip/irq-gic-v3.c
  ITS domain创建           drivers/irqchip/irq-gic-v3-its.c
  its_device/ITT创建       drivers/irqchip/irq-gic-v3-its.c
  MAPC(collection)       drivers/irqchip/irq-gic-v3-its.c
  ITS alloc/activate       drivers/irqchip/irq-gic-v3-its.c
  compose msi msg          drivers/irqchip/irq-gic-v3-its.c
  mbigen domain创建        drivers/irqchip/irq-mbigen.c
  mbigen translate/type    drivers/irqchip/irq-mbigen.c
  mbigen write_msi_msg     drivers/irqchip/irq-mbigen.c
  mbigen eoi               drivers/irqchip/irq-mbigen.c
  MSI设备域创建            kernel/irq/msi.c
  wired分配                kernel/irq/msi.c
  MSI激活                  kernel/irq/msi.c
  irq_data链/revmap        kernel/irq/irqdomain.c
  PCI device域创建         drivers/pci/msi/irqdomain.c
  PCI消息写入              drivers/pci/msi/msi.c
  MSI-X表映射              drivers/pci/msi/msi.c
  RID→DeviceID             drivers/pci/msi/irqdomain.c
```

