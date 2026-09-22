ARM64嵌套虚拟化基本逻辑审查记录
===

-v0.1 2026.09.22 Sherlock init

简介:记录对virt/arm_kvm/ARM64嵌套虚拟化的基本逻辑.md(v0.8)的审查
结果,包括实质逻辑错误、事实性问题、开放问题的答案和表述问题。结论
经LWN补丁系列、ARM文档、QEMU实现和KVM代码核对,审查日期2026.09.22。


## 实质逻辑错误

1. vEL2异常处理例子描述的是FEAT_NV(v8.3)的trap-and-emulate流程,
   不是NV2的流程

   笔记的例子说L2的vEL2异常先trap到L0,L0准备vEL2执行环境后再进L1。
   NV2的实际行为:L2(EL1)到vEL2的异常由硬件直接投递到L1,不经过L0。
   具体来说:

   - 硬件在异常入口把异常状态写入EL1别名寄存器。NV2把SPSR_EL2、
     ELR_EL2、ESR_EL2、FAR_EL2的访问重定义为对应的EL1寄存器,
     SPSR_EL1.M报EL2
   - 唯一会trap到物理EL2的例外:VNCR重定向内存访问fault,以带VNCR
     位(ESR bit13)的Data Abort进入EL2
   - 这个例子和笔记前文"在L2运行时,触发异常硬件需要直接更新对应
     的vEL2寄存器"自相矛盾,前文反而是对的(细节上,异常状态寄存器
     走EL1别名,不是写VNCR内存)

   修正方向:例子改成硬件直投递到L1。L0准备vEL2环境发生在vcpu_load
   边界(笔记自己的vcpu_load/vcpu_put表已经表达了这一点),不是每次
   异常。后半段L1 eret返回L2时trap到L0的部分是正确的,可以保留。

2. timer节的(todo)可以resolve,重定向不trap到L0

   笔记说L2访问EL1 vtimer寄存器会被重定向到VNCR内存区域,"触发trap
   到L0(todo)"。实际:重定向由硬件直接完成,不trap到L0,这正是NV2
   避免timer访问trap开销的卖点。KVM commit message原话:"With
   FEAT_NV2, the EL0 timer state is entirely stored in memory,
   meaning that the hypervisor can only provide a very poor
   emulation..."。L0的参与点在vcpu_load/vcpu_put时同步物理EL1
   vtimer寄存器,笔记下一句已经写对,删掉(todo)那句即可。

## 事实性问题

1. "主线直接支持了NV2和NV3"中NV3部分大概率不准确

   主线6.16合入的是NV2,官方表述是"NV support merged in Linux
   6.16, after 9 years",且合入的是FEAT_NV2 only。NV3的KVM支持
   2026.07.02才以patch series形式出现,是否已进主线需确认。

2. "FEAT_NV3的协议还没有完全release"已过时

   NV3的sysreg定义已进入2026-03的ARM架构JSON release,NV3补丁系列
   引用的就是它。

3. 特性列表漏了FEAT_NV2p1

   "目前为止ARM关于嵌套虚拟化的特性是FEAT_NV、FEAT_NV2和
   FEAT_NV3"还漏了FEAT_NV2p1(2026年新增,修复CNTHCTL_EL2和
   CPTR_EL2从EL1访问时缺stateful位的问题,hypervisor可以少设一批
   trap)。

4. "由于NV性能很差,Linux主线没有支持FEAT_NV"理由不准确

   上游v11 cover letter的官方理由是:现有带FEAT_NV的硬件都同时有
   FEAT_NV2,且架构已允许NV2-only实现,所以只支持NV2。性能差是
   结果,不是主线决策的依据。

5. vSGI注入的寄存器名疑似笔误

   "通过L1的GITS_SGIR给L2注入vSGI":GITS_SGIR是GICv4.1 ITS的SGIR
   寄存器。常规vSGI注入路径是虚拟distributor的GICD_SGIR,或
   ICV_SGI1R_EL1、ICH_LR。除非特意指ITS直发SGI的路径,否则应为
   GICD_SGIR。

## EL12开放问题的答案

笔记问EL12类型寄存器"是否也可以直接使用VNCR内存里的值?"。答案是
可以。NV2下x_EL12访问(NV1=1时)重定向到VNCR页0x100-0x160区间对应
的EL1寄存器槽位,EL12与EL1共享槽位,由NV1决定命中哪个。KVM已经把
NV2下EL12的trap描述符全删了(SCTLR_EL12、TCR_EL12、SPSR_EL12、
VBAR_EL12、ESR_EL12等都不再trap)。

## 表述不严谨

1. "注意,这里有三个页表基地址":VHE下TTBR0/1_EL1与TTBR0/1_EL2是
   同一物理寄存器(别名)。实为两个物理基址寄存器、三种逻辑页表
   (L2的S1、L1 host的S1、S2),当前指向哪个取决于跑的是L1还是L2。

2. "只能运行guest1/guest3/guest2-user三种状态之一":L1的hypervisor
   代码(vEL2,物理EL1)也运行在guest2的普通S2下,不在guest2-user
   里。按S2划分应为guest1、guest2(含L1 host+user)、guest3(merged
   S2)。

3. "通过PTW可以拿到IPA'":这里是L0软件遍历L1的S2页表拿IPA',不是
   硬件PTW,措辞可精确化。

4. changelog v0.8的日期2026.10.06在未来(审查日2026.09.22),疑似
   笔误。

5. 收回之前对"最新的v7.2内核"的怀疑:Linux 7.0稳定分支2026-05已
   存在,2026-08写"最新v7.2"成立,不是错别字。

## 核对无误的部分

- NV3机制整段描述(NVHCR_EL2、L1写HCR_EL2直写NVHCR、eret自用不
  trap而回L2仍trap、TLBI优化)与LWN的NV3系列一致
- TLBI第二点"NV2下EL1 TLBI必须trap,硬件分不清L1/L2的VMID"与KVM
  实现一致,原因确为L0无法跟踪L1对HCR_EL2.TGE的修改
- vtimer的CNTVOFF复合公式(L0需配置两段offset之和)逻辑自洽
- vPPI/vSGI/vLPI的两级转发模型方向正确

## 参考

- LWN KVM NV2p1/NV3系列: https://lwn.net/Articles/1081364/
- ARM NVHCR_EL2文档: https://developer.arm.com/documentation/ddi0601/2025-09/AArch64-Registers/NVHCR-EL2--Nested-Virtual-Hypervisor-Configuration-Register
- KVM NV2-only v11系列: https://lore.kernel.gnuweeb.org/kvm/e18700d4-061d-4489-8d8d-87c11b70eedb@os.amperecomputing.com/T/
- KVM Forum 2025 slides: https://gitlab.com/qemu-project/kvm-forum/-/raw/main/_attachments/2025/slides_iGndGjN.pdf
- QEMU VNCR offset实现: https://patchew.org/QEMU/20231218113305.2511480-1-peter.maydell@linaro.org/
- KVM删除EL12 VNCR trap: https://git.kernel.dk/cgit/linux/commit/arch/arm64/kvm/sys_regs.c?id=4d4f52052ba8357f1591cb9bc3086541070711af
- arch_timer.c NV2提交记录: http://git.armlinux.org.uk/cgit/linux/log/arch/arm64/kvm/arch_timer.c?showmsg=1

## todo

1. 确认NV3的KVM支持是否已进入主线(2026.07.02的patch series去向)
