ARM64嵌套虚拟化基本逻辑审查记录
===

-v0.1 2026.09.22 Sherlock init
-v0.2 2026.09.22 第一点用本地7.2-rc4内核代码佐证
-v0.3 2026.09.22 第一点细化为四类异常去向,区分硬件直投递类和转发类

简介:记录对virt/arm_kvm/ARM64嵌套虚拟化的基本逻辑.md(v0.8)的审查
结果,包括实质逻辑错误、事实性问题、开放问题的答案和表述问题。结论
经LWN补丁系列、ARM文档、QEMU实现和KVM代码核对,审查日期2026.09.22。


## 实质逻辑错误

1. vEL2异常处理例子把"转发类"异常当成了vEL2异常的一般流程

   NV2下L2触发的异常按去向分四类:

   - 硬件直投递类:硬件依据VNCR里的虚拟HCR自己路由进vEL2,L0完全
     不在路径上。代表是虚拟TGE=1时L2用户态(EL0)的异常(硬件自己
     读VNCR里的TGE路由,见代码佐证),架构上中断路由位(IMO/FMO)
     也按虚拟位路由
   - 转发类:L0收到trap后切进L1上下文,用kvm_inject_nested_sync把
     异常注入给L1,处理在L1,投递和上下文切换经L0。包括HVC/SMC
     和L1配置的各类trap(sysreg/FP/SVE/PAC/SVC/ERET等)
   - L2自身异常:L2用户态的SVC、S1缺页等,硬件用L2的VBAR_EL1直接
     投递给L2内核,与L1/L0都无关
   - 物理EL2异常:merged S2缺页、VNCR fault等,L0自己处理,或合成
     S2 fault注入给L1

   笔记例子的流程(trap到L0 → L0准备vEL2环境 → 注入进L1 → L1处理
   → eret再trap到L0)对转发类是正确描述;错在把它当成了vEL2异常
   的一般流程,漏了硬件直投递类。硬件直投递类的异常入口由硬件
   完成:L2的状态写入EL1别名寄存器(NV2把SPSR_EL2、ELR_EL2、
   ESR_EL2、FAR_EL2的访问重定义为对应EL1寄存器,SPSR_EL1.M报EL2),
   不存在"trap到L0准备环境"这一步。

   本地7.2-rc4内核代码佐证:

   - vhe/switch.c:50 NV_HCR_GUEST_EXCLUDE含HCR_TGE:L2运行时L1的
     TGE不折叠进物理HCR,EL0异常按虚拟TGE的路由由硬件依据VNCR
     自己执行;switch.c:399注释证明L0跟踪不到TGE的变化
   - vhe/switch.c的__compute_hcr注释:"as only an ERET instruction
     can kick us out of it, and we obviously trap that sucker"——
     L1(vEL2)上下文运行期间唯一回到L0的途径是ERET trap
   - handle_exit.c的exit handler表里没有"EL1异常投递到vEL2"对应
     的EC,硬件直投递类根本不产生exit。L0能看到的异常只有:merged
     S2缺页(IABT/DABT_LOW)、VNCR fault(DABT_CUR+VNCR位)、显式
     配置的trap(HVC/SMC/sysreg/FGT)
   - handle_exit.c的handle_svc注释:"SVC traps only for NV via
     HFGITR_EL2"——SVC默认投递给L2自己的内核;只有L1主动用
     HFGITR trap时,才trap到L0再转发给L1
   - handle_exit.c各handler(HVC/SMC/FP/SVE/PAC/sysreg/ERET/杂项)
     的kvm_inject_nested_sync调用点,即转发类的完整清单
   - nested.c的kvm_handle_vncr_abort:VNCR重定向访问唯一进L0的路径
     是内存fault(ESR带VNCR位),正常时MSR/MRS被硬件变换成内存
     访问、不trap

   上下文保存恢复的机制(L1/L2共用物理EL1寄存器,谁在场谁保存):

   - L0介入的切换(eret trap/转发类trap/vcpu调度):sysreg-sr.c的
     __sysreg_save_vel2_state/__sysreg_restore_vel2_state全量保存
     恢复共享寄存器,包括sp_el1<->SP_EL2、elr_el1<->ELR_EL2、
     spsr_el1<->SPSR_EL2等;kvm_emulate_nested_eret用
     kvm_arch_vcpu_put/load一对调用完成L1状态存ctxt、L2状态装进
     物理寄存器
   - 硬件直投递(L0不在场):异常状态寄存器靠EL2_REG_REDIR表的EL1
     别名重定向(SPSR_EL2/ELR_EL2/ESR_EL2/FAR_EL2即物理EL1同名
     寄存器),硬件把L2的trap状态直接写入;向量和栈从VNCR页取
     (VBAR_EL2、SP_EL2不是EL1重定向,SP_EL2在sys_regs表是NULL
     handler,L0从不trap它,只在vcpu切换时同步sp_el1),保证vEL2
     入口跑在L1自己的栈上
   - EL0源的直投递覆盖无损:被覆盖的ELR_EL1/SPSR_EL1原存的就是
     L2用户态的返回状态(L2内核eret到用户态时写入的),L2内核自身
     上下文在其内核栈上,不受影响;EL1源的异常都走L0转发路径,
     由L0做全量切换
   - GPR(x0-x30)硬件从不切换:L1的KVM入口汇编按普通guest trap
     ABI自己保存到L2的vcpu结构,与NV机制无关

   修正方向:例子限定为转发类(比如改成L2的HVC),并补一段硬件
   直投递类(TGE)的说明。后半段L1 eret返回L2时trap到L0的部分是
   正确的,可以保留。同时修正前文"触发异常硬件需要直接更新对应的
   vEL2寄存器"的细节:异常状态寄存器走EL1别名,不是写VNCR内存。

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
- 本地内核7.2-rc4: arch/arm64/kvm/hyp/vhe/switch.c、arch/arm64/kvm/handle_exit.c、arch/arm64/kvm/nested.c

## todo

1. 确认NV3的KVM支持是否已进入主线(2026.07.02的patch series去向)
