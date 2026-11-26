-v0.1 Sherlock 2026.11.26 init

简介：本文分析Linux MSI中断框架，基于ARM64体系架构。


硬件逻辑
---------
todo: 简单描述两大类MSI相关的场景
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

固件描述
---------

todo: 简单描述如上两个场景下，ACPI节点如何描述各个部件之间的关系。主要描述：
1. GIC/ITS/mbigen/device的ACPI描述方式
2. ITS/PCI device的ACPI描述方式
每个举出具体的例子

基本数据结构
-------------

todo: 列出软件数据结构整体框图



Domain创建
-----------

todo: 列出各个domain初始化的起始代码，比如GIC domain、ITS domain、mbigen domain

todo: PCIe设备是怎么找见对应的ITS的domain的？是不是PCIe设备这里没有对应的domain
创建，直接在下面描述对应的中断分配逻辑就好?


中断分配
---------

todo: 连接在mbigen下的device中断分配的代码逻辑，列出主要代码逻辑、触发硬件配置以及table建立的地方、主要数据结构建立的地方

todo: PCIe device中断分配的代码逻辑，列出主要代码逻辑、触发硬件配置以及table建立的地方、主要数据结构建立的地方



中断激活
---------

todo: 连接在mbigen下的device中断激活的代码逻辑，列出主要代码逻辑、触发硬件配置以及table建立的地方、主要数据结构建立的地方

todo: pcie device做同样的分析

中断运行流程
-------------

todo:  mbigen以及相关device的中断运行逻辑，列出主要代码逻辑、触发硬件配置

todo: pcie device做同样的分析
