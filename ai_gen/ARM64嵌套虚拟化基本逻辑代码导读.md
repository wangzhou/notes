ARM64嵌套虚拟化基本逻辑代码导读
===

-v0.1 2026.09.22 Sherlock init

简介:对应virt/arm_kvm/ARM64嵌套虚拟化的基本逻辑.md的代码导读,基于
本地7.2-rc4内核,按笔记的章节顺序梳理每个逻辑点对应的代码实现和
调用关系,建立"逻辑->代码"的映射。代码位置用arch/arm64/kvm/下的
相对路径:行号标注。机制细节的争议点参考ai_gen/ARM64嵌套虚拟化
基本逻辑审查记录.md。


## 总入口与关键数据结构

### 上下文谓词

所有NV代码的分支几乎都从这两个谓词开始(include/asm/kvm_emulate.h):

- is_hyp_ctxt() (kvm_emulate.h:226): vcpu_is_el2 || (E2H&&TGE) || TGE,
  即L1的hypervisor上下文(InHost)
- is_nested_ctxt() (kvm_emulate.h:255): vcpu_has_nv && !is_hyp_ctxt,
  即L2
- vcpu_el2_e2h_is_set() (kvm_emulate.h:196): L1是否VHE

### 关键数据结构

- kvm_s2_mmu (kvm_host.h:153): 每个翻译上下文一个,内含自己的
  kvm_vmid——L1/L2各自独立VMID的落点
- kvm->arch.nested_mmus[] (kvm_host.h:325): shadow S2池,每vcpu两个
  (S2_MMU_PER_VCPU, nested.c:45)
- ctxt.vncr_array (kvm_host.h:732): VNCR内存的主机侧数组
- ___ctxt_sys_reg() (kvm_host.h:1171): VNCR区间的寄存器读写自动落到
  vncr_array
- vcpu->arch.hw_mmu (kvm_host.h:861): 下次进硬件时用的S2
- vncr_tlb (nested.c:21): VNCR页的伪TLB,缓存gva->hpa和权限

### 初始化与运行循环

- arm.c:1577 无ARM64_HAS_NESTED_VIRT则清HAS_EL2 feature
- arm.c:1645 vcpu_has_nv时调kvm_vcpu_init_nested() (nested.c:69):
  分配vncr_array,按vcpu数建nested_mmus池
- arm.c:226 kvm_init_nested()
- 运行循环三件套:
  arm.c:1292 进guest前kvm_nested_flush_hwstate() (nested.c:1961)
  arm.c:1393 出guest后kvm_nested_sync_hwstate() (nested.c:1970)
  arm.c:1364 is_hyp_ctxt时kvm_timer_sync_nested()


## vEL2寄存器模拟

### HCR折叠: __compute_hcr (hyp/vhe/switch.c:52)

L1分支(is_hyp_ctxt):
- hcr |= HCR_NV | HCR_NV2 | HCR_AT | HCR_TTLB (switch.c:68)
- guest_hcr从0起——L1运行无trap
- VNCR_EL2直接指向ctxt.vncr_array

L2分支:
- 折叠guest HCR,排除NV_HCR_GUEST_EXCLUDE (switch.c:50, 即
  HCR_TGE|HCR_API|HCR_APK|HCR_FIEN——硬件自管或L0转发的位)
- VNCR_EL2指向fixmap页(经kvm_map_l1_vncr建立)

结尾统一: hcr | (guest_hcr & ~NV_HCR_GUEST_EXCLUDE) (switch.c:110)

### trap表: sys_regs.c

- EL2_REG_REDIR (sys_regs.c:3776起): SPSR_EL2/ELR_EL2/ESR_EL2/
  FAR_EL2——重定向到EL1别名
- EL2_REG_VNCR (sys_regs.c:3790): VSESR_EL2等——重定向到VNCR内存
- EL2_REG(VBAR_EL2, access_rw) (sys_regs.c:3816): trap+模拟
- EL2_REG(SP_EL2, NULL) (sys_regs.c:3879): 纯VNCR内存,从不trap
- EL12条目共45处: NV2下由硬件重定向到VNCR的EL1槽位

### trap分诊: triage_sysreg_trap (emulate-nested.c:2542)

调用点: kvm_handle_sys_reg (sys_regs.c:5305)。
逻辑: get_trap_config查表 -> FGT禁止则该功能UNDEF -> 非NV本地处理
-> InHost且非EL0本地处理 -> 其余按trap_behaviour
(BEHAVE_FORWARD_*, emulate-nested.c:20)转发给L1
(kvm_inject_nested_sync)或本地处理。

### 寄存器装卸: hyp/vhe/sysreg-sr.c

- __vcpu_load_switch_sysregs (sysreg-sr.c:232): is_hyp_ctxt分支调
  __sysreg_restore_vel2_state (sysreg-sr.c:85)
- __vcpu_put_switch_sysregs (sysreg-sr.c:278): 同分支调
  __sysreg_save_vel2_state (sysreg-sr.c:18)
- vel2 state内容: sp_el1<->SP_EL2 (sysreg-sr.c:77/142), elr/spsr/
  esr/far的EL1<->EL2, VBAR_EL1<->VBAR_EL2, SCTLR/TCR/TTBR按E2H
  兼容直接复制或translate
- 装载链: kvm_vcpu_load_vhe (switch.c:214) ->
  __vcpu_load_switch_sysregs + __vcpu_load_activate_traps +
  __load_stage2(vcpu->arch.hw_mmu) (switch.c:222)

### VNCR机制: nested.c

- kvm_map_l1_vncr (nested.c:1547): 把L1的VNCR页(经L1的S1+S2翻译)
  装进fixmap,校验ASID(TR_EL20);注释明确"a transformed MSR/MRS
  will generate the fault"——正常MSR/MRS被硬件变换成内存访问,
  只有fault才进L0
- kvm_handle_vncr_abort (nested.c:1487): VNCR内存fault(ESR带VNCR
  位)的入口,翻译失败注入回L1;handle_vncr_perm处理权限fault

### 异常注入与eret

- kvm_inject_nested_sync (emulate-nested.c:2924): 合成vEL2同步
  异常,所有转发类trap的公共出口
- kvm_inject_s2_fault (nested.c:946): 写好虚拟FAR_EL2/HPFAR_EL2
  再注入
- kvm_emulate_nested_eret (emulate-nested.c:2782): L1的eret trap,
  kvm_arch_vcpu_put/load一对完成L1/L2全量切换
- kvm_handle_eret (handle_exit.c:271): 两分支——EL2上下文则模拟
  eret进L2;EL1(L2)则重新注入给L1


## vEL2 Stage2页表管理

### 缺页主路径: kvm_handle_guest_abort (mmu.c:2247)

嵌套分支 (mmu.c:2320-2341):
- is_nested_s2_mmu且nested_stage2_enabled时,调kvm_walk_nested_s2
  (mmu.c:2323)软件遍历L1的S2表
- walk失败 -> kvm_inject_s2_fault给L1 (mmu.c:2331,缺IPA->IPA')
- walk成功 -> ipa=kvm_s2_trans_output,即IPA',按普通路径走memslot
  查找+user_mem_abort,补IPA'->PA和merged S2的IPA->PA
- 权限fault: kvm_s2_handle_perm_fault (nested.c:924)判断是否转发

### 软件遍历: kvm_walk_nested_s2 (nested.c:489)

setup_s2_walk -> walk_nested_s2_pgd: L0纯软件遍历L1的S2页表
(四级walk,检查粒度/边界/权限),输出IPA'和fault描述(kvm_s2_trans)。

### shadow S2生命周期

- kvm_nested_s2_flush: 刷掉shadow S2 (mmu.c:383调用)
- kvm_nested_s2_unmap: TLBI ALLE1时drop全部shadow S2
  (sys_regs.c:3950)
- kvm_nested_s2_wp: 写保护 (mmu.c:1281/1348)

### S2装载

switch.c:222 __load_stage2(vcpu->arch.hw_mmu): VTCR/VTTBR/VMID从
hw_mmu装进物理寄存器。进L2装merged S2,进L1装guest2的普通S2。


## TLBI

- 恒定trap: __compute_hcr里HCR_TTLB|HCR_AT (switch.c:68)
- 快路径: kvm_hyp_handle_tlbi_el2 (switch.c:390): L1的EL2 S1 TLBI
  (E2H+TGE)在hyp直接处理不退出。注释(switch.c:399)说明TTLB必须
  trap的原因——NV2不trap HCR_EL2写,L0跟踪不到TGE变化
- 慢路径: sys_regs.c:3922起,S12系列(handle_alle1is ->
  kvm_nested_s2_unmap),IPAS2系列(范围解码,失效对应shadow S2)
- 指令trap配置: emulate-nested.c:742 SR_TRAP(OP_TLBI_*,
  CGT_HCR_TTLB)


## vtimer

- kvm_timer_vcpu_load_nested_switch (arch_timer.c:747): vEL2<->vEL1
  切换时timer_map变化,direct/emul timer的物理irq映射换绑
  (vgic_map/unmap_phys_irq),即L1/L2复用EL1 vtimer的落点
- timer_set_traps (arch_timer.c:781): is_nested_ctxt时按L1的
  CNTHCTL(VNCR里的值)算EL1 timer的trap位(EL1PCEN/EL1PCTEN/
  EL1NVVCT/EL1NVPCT)
- kvm_timer_sync_nested (arch_timer.c:956): 注释明确NV2下L1的EL1
  timer访问被重定向到VNCR页,"Any guest action taken on the timer
  is postponed until the next exit";VHE L1的EL2 timer状态直接放在
  宿主EL1 timer里,模拟的EL1状态在VNCR页。调用点arm.c:1364


## vIRQ

嵌套vGIC集中在vgic/vgic-v3-nested.c:

- shadow_if (vgic-v3-nested.c:37): per-CPU的LR映射表
  (lr_map_idx_to_shadow_idx)
- vgic_v3_flush_nested (line 271): 进L2前把L1的ICH_HCR_EL2(VNCR)
  折叠进物理ICH_HCR
- vgic_v3_sync_nested (line 278): 出L2后物理LR状态回写L1的虚拟
  ICH_LRn,HW中断去激活模拟,更新MI
- vgic_v3_load_nested/put_nested (line 341/363): shadow state装卸
- vgic_v3_handle_nested_maint_irq (line 389): 嵌套maintenance
  interrupt处理
- vgic_state_is_nested (line 118): 状态判断


## 一条完整路径串讲: L2缺页

```
L2访问VA
    |
    v
硬件PTW走merged S2缺页,异常到物理EL2(EC DABT_LOW)
    |
    v
handle_exit -> kvm_handle_guest_abort (mmu.c:2247)
    |
    v
kvm_walk_nested_s2 (nested.c:489) 失败(无IPA->IPA')
    |
    v
kvm_inject_s2_fault (nested.c:946) + kvm_inject_nested_sync
    |
    v
回到arm.c运行循环,下次进入L1:
  vcpu_load -> __vcpu_load_switch_sysregs(vel2 state)
            -> __compute_hcr L1分支
            -> __load_stage2(L1的S2)
    |
    v
L1的KVM处理S2 fault,建立IPA->IPA',eret
    |
    v
eret trap到L0 -> kvm_handle_eret -> kvm_emulate_nested_eret
  put/load对: L1状态存ctxt,L2状态装物理寄存器
  __compute_hcr L2分支(VNCR fixmap) + __load_stage2(merged S2)
    |
    v
回L2重试同一地址
    |
    v
再次缺页进L0,这次walk成功拿到IPA'
    |
    v
memslot查找 + user_mem_abort补IPA'->PA和merged S2映射
    |
    v
回L2继续执行
```


## 参考

- 笔记: virt/arm_kvm/ARM64嵌套虚拟化的基本逻辑.md
- 审查记录: ai_gen/ARM64嵌套虚拟化基本逻辑审查记录.md
- 代码: 本地7.2-rc4内核arch/arm64/kvm/
