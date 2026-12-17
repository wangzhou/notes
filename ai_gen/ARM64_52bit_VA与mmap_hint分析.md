# ARM64 52-bit VA 与 mmap hint 机制分析

> 分析基线：内核主线 v7.2-rc5（master，`248951ddc14d`，2026-07-21）
> 实测环境：openEuler 6.6.0-98（aarch64，4K 页，`CONFIG_ARM64_VA_BITS=48`、`CONFIG_ARM64_PA_BITS=48`）
> 相关：`Documentation/arch/arm64/memory.rst`（本次已翻译）；[[ARM64_KVM_Stage2_Contig_Hugetlb_设计文档]]
> 日期：2026-12-14

## 0. 结论 (TL;DR)

- **52-bit VA 是可选硬件特性，不是架构版本的必然结果**：64K 页走 FEAT_LVA（Armv8.2），4K/16K 页走 FEAT_LPA2（Armv8.7）。是否实现要看具体核心，架构版本推不出来。
- **Linux 内核已经"默认带上"了**：v6.9（`352b0395b505`）起 4K/16K 配置也能选 52-bit VA；defconfig 和 Kconfig 默认值都改成了 52（`5d101654226d`）。运行时无硬件能力则 boot 回退 48（`ARM64_HAS_VA52`，BOOT_CPU_FEATURE）。
- **但用户态默认拿不到 52-bit 地址**：`DEFAULT_MAP_WINDOW`（4K/64K 页 2^48，16K 页 2^47）把栈、堆、`mmap(NULL)` 全部钉在老窗口内。只有 hint **严格大于**该窗口的 mmap（或 `MAP_FIXED` 高地址、或 `CONFIG_ARM64_FORCE_52BIT` 调试内核）才进入 `[窗口, TASK_SIZE)` 的 52-bit 区间。
- **"用 hint 分出 52-bit VA"在代码上成立**：`arch_get_mmap_end()`/`arch_get_mmap_base()` 是唯一开关，默认布局保证高区无主，效果上 `[2^48, 2^52)` 成为只有高 hint 能进的专属区间。但它是 **per-call opt-in**，不改变进程整体布局；条件不满足时**静默降级**，必须靠返回值判断。
- **公开可确认的"量产且实际在用 52-bit VA"案例几乎没有**：鲲鹏官方文档明确其环境是 48-bit；飞腾/倚天无公开资料；Apple/Asahi 的 16K + LPA2 路径曾因 "FEAT_LPA2 support is broken" 回退。实际判断只能读 ID 寄存器/看 dmesg。
- **man 手册不提这个约定**：`mmap(2)` 只描述通用 hint 语义；52-bit opt-in 的正式文档只有 `Documentation/arch/arm64/memory.rst`（且其中 "only 64KB page size" 已过时）。

---

## 1. 背景：52-bit VA 的两条硬件路径

| 特性 | 架构版本 | 生效页大小 | 检测字段 | 备注 |
|---|---|---|---|---|
| FEAT_LVA | Armv8.2（可选） | **仅 64K granule** | `ID_AA64MMFR2_EL1.VARange == 1` | 64K 3 级表扩展到 52-bit VA |
| FEAT_LPA2 | Armv8.7（可选） | 4K / 16K granule | `ID_AA64MMFR0_EL1.TGran4 / TGran16` 的 52-bit 编码 | 5 级表（4K）/ 4 级表（16K）；引入新描述符格式与 `TCR.DS` |

要点：

- `VARange` 编码：`0b0000` = 48-bit；`0b0001` = FEAT_LVA（**仅定义 64K granule 下的 52-bit VA**，其他 granule 该字段不定义）；`0b0010` = VMSAv9-128（56-bit，FEAT_D128，另一回事）。
- LPA2 才使 4K/16K 页获得 52-bit VA/PA 能力；`TCR.TxSZ` 低于 16 需要 `TCR.DS`（即 52-bit PA），所以 **4K/16K 的 52-bit VA 必须同时启用 52-bit PA**（`352b0395b505` 提交说明明确这一点）。Kconfig 上表现为：选 `ARM64_VA_BITS_52`（4K/16K）后 `ARM64_PA_BITS_48` 不可选，`ARM64_PA_BITS_52` + `ARM64_LPA2` 被带上（`arch/arm64/Kconfig:1516-1544`）。
- 两者都是**可选**特性，不能从 "Armv8.2 / v9.2" 推断某核心实现了它们。

---

## 2. Linux 内核支持现状

### 2.1 时间线

| 提交 | 日期 | 内容 |
|---|---|---|
| `d2c68de192cf` | 2019-08-07 | memory.rst 增加 52-bit 布局与 mmap hint 说明（Steve Capper，v5.4 系列） |
| `352b0395b505` | 2024-02-14 | 允许 4K/16K 配置构建 52-bit VA（LPA2），`ARM64_HAS_VA52` 按页大小选检测字段 |
| `5d101654226d` | 2024-02-14 | defconfig 启用 LPA2；Kconfig 默认 VA_BITS 改为 52 |
| `62cffa496aac` | 2024-12 | 修复非 LPA2 硬件上 PARange/TCR.IPS 处理（`Fixes: 352b0395b505`） |
| `2b1283e1ea9b` | 2025-02-25 | 修复 Ampere Altra 上因上述 PARange 覆盖导致的 boot panic |
| `fd10f08cb57b` | 2025-01-13 | memory.rst 删除过时/冗余的虚拟内存图（文档最后一次变更） |

### 2.2 构建与运行时

- `arch/arm64/Kconfig:1473` `ARM64_VA_BITS_52`：**不再依赖 64K 页**；choice 默认值已是 52（`:1448`）。
- 页表级数（Kconfig:366-371）：
  - `64K + (48|52)` → 3 级
  - `16K + (48|52)` → 4 级
  - `4K + 52` → **5 级**（需要 LPA2）
- 运行时检测（`arch/arm64/kernel/cpufeature.c` `ARM64_HAS_VA52`，本树约 L3084）：
  - 64K 构建：desc "52-bit Virtual Addressing (LVA)"，匹配 `ID_AA64MMFR2_EL1.VARange`
  - 4K/16K 构建：desc "52-bit Virtual Addressing (LPA2)"，匹配 `ID_AA64MMFR0_EL1.TGran4/16` 的 52-bit 编码
  - 类型 `ARM64_CPUCAP_BOOT_CPU_FEATURE`，不支持则回退到 `VA_BITS_MIN`
- `vabits_actual`（`arch/arm64/include/asm/memory.h:237`）：`64 - ((read_tcr() >> 16) & 63)`，即从 `TCR_EL1.T1SZ` 反推的**运行时限宽**；构建的 `VA_BITS` 只是上限。
- `VA_BITS_MIN`（`memory.h:56-64`）：`VA_BITS > 48` 时，16K 页 = 47，其余（4K/64K）= 48；否则 = `VA_BITS`。

### 2.3 各页大小的构建矩阵

| 页大小 | 可选 VA_BITS | 52-bit VA 依赖 | 52-bit 时页表级数 |
|---|---|---|---|
| 4K | 39 / 48 / 52 | LPA2（+PA52，`TCR.DS`） | 5 |
| 16K | 36 / 47 / 52 | LPA2（+PA52） | 4 |
| 64K | 42 / 52 | LVA | 3 |

---

## 3. 用户态 VA 宽度由什么决定

三层因素：**构建**（`VA_BITS`）、**运行时**（`vabits_actual`）、**每次调用**（mmap hint）。

### 3.1 关键定义（`arch/arm64/include/asm/processor.h:55-57`）

```c
#define DEFAULT_MAP_WINDOW_64	(UL(1) << VA_BITS_MIN)   // 默认分配窗口
#define TASK_SIZE_64		(UL(1) << vabits_actual) // 任务 VA 上限
#define TASK_SIZE_MAX		(UL(1) << VA_BITS)
```

- 64-bit 任务：`TASK_SIZE = TASK_SIZE_64`；32-bit compat：4G 附近（`processor.h:65-75`）。
- `STACK_TOP_MAX = DEFAULT_MAP_WINDOW_64`、`TASK_UNMAPPED_BASE = PAGE_ALIGN(DEFAULT_MAP_WINDOW / 4)`（`:83-85`，非 `FORCE_52BIT` 时）。
- 默认 topdown 基准：`mmap_base = PAGE_ALIGN(STACK_TOP - gap - rnd)`（`mm/util.c:434-463`），`STACK_TOP` 即窗口顶部；`arch_pick_mmap_layout()`（`mm/util.c:465`）据此初始化 `MMF_TOPDOWN` / legacy 布局。

### 3.2 结论表

| 场景 | `mmap(NULL,…)` 返回范围 | 高 hint 时上限 |
|---|---|---|
| arm64 48-bit 内核（4K，如本机 openEuler 6.6） | < 2^48 | 仍 2^48（hint 无效） |
| 52-bit 构建，硬件无 LVA/LPA2（boot 回退） | < 2^48（16K: 2^47） | 仍 2^48（hint 无效） |
| 52-bit 构建 + 硬件支持，4K/64K | < 2^48 | 2^52 |
| 52-bit 构建 + 硬件支持，16K | < 2^47 | 2^52 |
| 32-bit compat 任务 | < 4G | — |
| `CONFIG_ARM64_FORCE_52BIT` 调试内核 | 2^52 空间（栈/堆全部上移） | — |

所以：**"52-bit VA"说的是地址空间上限，不是每个 mmap 返回值都有 52 个有效位**。48-bit 进程的典型地址是 `0x0000_7fxx_xxxx_xxxx`（47 位数值），栈在 `0x0000_7fff_ffff_fxxx` 附近；只有超过 2^48 的返回值才真正"用上了" 52-bit 空间。

---

## 4. mmap hint 机制代码分析（v7.2-rc5）

### 4.1 调用链

```
mmap() → vm_mmap_pgoff() → do_mmap() → get_unmapped_area()
  → __get_unmapped_area()                      mm/mmap.c:813
      arch_mmap_check()                        （arm64 无）
      len > TASK_SIZE → -ENOMEM                mm/mmap.c:825
      mm_get_unmapped_area_vmflags()           mm/mmap.c:802
        MMF_TOPDOWN → arch_get_unmapped_area_topdown()   → generic_get_unmapped_area_topdown()  :740
        否则       → arch_get_unmapped_area()            → generic_get_unmapped_area()          :694
      返回后: addr > TASK_SIZE - len → -ENOMEM mm/mmap.c:858   ← 最终上限
```

> 旧内核用 `mm->get_unmapped_area` 函数指针分派，语义相同；本树已改为 `MMF_TOPDOWN` 标志 + 通用分派。

### 4.2 窗口开关：`arch_get_mmap_end()` / `arch_get_mmap_base()`

`arch/arm64/include/asm/processor.h:97-103`：

```c
#define arch_get_mmap_end(addr, len, flags) \
		(((addr) > DEFAULT_MAP_WINDOW) ? TASK_SIZE : DEFAULT_MAP_WINDOW)

#define arch_get_mmap_base(addr, base) ((addr > DEFAULT_MAP_WINDOW) ? \
					base + TASK_SIZE - DEFAULT_MAP_WINDOW : \
					base)
```

语义：

- **严格大于**：`hint == DEFAULT_MAP_WINDOW` 不触发高窗口；
- 判断发生在 `PAGE_ALIGN(addr)` **之前**（`mmap_end` 在函数入口用原始 hint 计算），所以 `2^48 - 1` 这种"对齐后越界"的 hint 无效；
- 高 hint 时把 topdown 基准整体平移 `TASK_SIZE - DEFAULT_MAP_WINDOW`，搜索从 52-bit 空间顶部向下开始。

`FORCE_52BIT` 配置下这两个宏不定义，通用默认（`include/linux/sched/mm.h:173` 起）为 `arch_get_mmap_end = TASK_SIZE`；配合 `processor.h:79-81` 把 `STACK_TOP_MAX = TASK_SIZE_64`、`TASK_UNMAPPED_BASE = TASK_SIZE/4`，整个用户布局搬到 52-bit。

### 4.3 topdown（默认布局）的行为

`generic_get_unmapped_area_topdown()` 关键片段（`mm/mmap.c`）：

```c
const unsigned long mmap_end = arch_get_mmap_end(addr, len, flags);   // :746

if (addr) {                       // hint 本身合法且空闲 → 原样返回
	addr = PAGE_ALIGN(addr);
	vma = find_vma_prev(mm, addr, &prev);
	if (mmap_end - len >= addr && addr >= mmap_min_addr &&
	    (!vma || addr + len <= vm_start_gap(vma)) &&
	    (!prev || addr >= vm_end_gap(prev)))
		return addr;
}
...
info.low_limit = PAGE_SIZE;                                           // :765
info.high_limit = arch_get_mmap_base(addr, mm->mmap_base);            // :768
addr = vm_unmapped_area(&info);
// 失败回退 bottom-up 时 low_limit=TASK_UNMAPPED_BASE、high_limit=mmap_end  :776-788
```

行为总结：

- hint 在 `(窗口, TASK_SIZE)` 内且空闲 → **原样返回**（页对齐后）；这是"指定高地址"最可靠的方式（非 `MAP_FIXED` 下）。
- hint 不存在/占用 → 高窗口打开后从顶部附近（`≈ TASK_SIZE - gap - rnd`）向下找。
- `~0UL` 这类 **大于 TASK_SIZE 的 hint 合法**：精确值被忽略，只起"要高地址"的信号作用，返回仍受 `TASK_SIZE - len` 约束（:858）。
- 分配失败后的回退路径仍可能返回低地址 → **高 hint 不保证高地址**。

### 4.4 bottom-up（legacy / `ADDR_COMPAT_LAYOUT`）的行为

`generic_get_unmapped_area()` 中 `high_limit = mmap_end`（高 hint 时 = TASK_SIZE），但 `low_limit = mm->mmap_base`（窗口内，`:697-704`）。搜索从 `mmap_base` 向上：

- hint 本身命中 → 原样返回；
- 否则通常还是拿到低地址（`TASK_UNMAPPED_BASE` 以上第一个空档）。

所以 **legacy 布局下高 hint 不保证 52-bit VA**。默认 topdown 布局才稳定落在高区。

### 4.5 旁路

- `MAP_FIXED`：`generic_get_unmapped_area*` 直接返回 `addr`（`:702` / `:752`），最终仅由 `__get_unmapped_area` 检查 `addr ≤ TASK_SIZE - len`（`:858`）。因此**高地址 + MAP_FIXED 不需要 hint 窗口逻辑也能成功**（`MAP_FIXED_NOREPLACE` 更安全，避免覆盖已有映射）。
- `CONFIG_ARM64_FORCE_52BIT`（`depends on EXPERT`）：见 4.2，所有用户地址强制进 52-bit 空间，仅用于调试/压测。

---

## 5. "用 hint 分出 52-bit VA"——结论、条件与坑

### 5.1 结论

**代码上成立**：`[DEFAULT_MAP_WINDOW, TASK_SIZE)` 这段默认无人使用的区域，只能由以下三种方式进入：

1. `mmap` hint **严格大于** `DEFAULT_MAP_WINDOW`（默认 topdown 布局会稳定从高区顶部往下分配）；
2. `MAP_FIXED` / `MAP_FIXED_NOREPLACE` 指定 `[2^48, TASK_SIZE)` 内的地址（最终由 `:858` 的 `TASK_SIZE` 检查兜底）；
3. `CONFIG_ARM64_FORCE_52BIT` 调试内核（整个布局上移）。

默认路径（`mmap(NULL)`、`brk`、栈、glibc malloc）全部被 `DEFAULT_MAP_WINDOW` 钉在 48-bit（16K 页 47-bit）内，这就是"能分出来"的另一半。

### 5.2 条件（缺一不可）

| 条件 | 检查点 | 不满足的后果 |
|---|---|---|
| 构建 `CONFIG_ARM64_VA_BITS_52=y` | `Kconfig:1473` | 无高窗口，hint 完全无效 |
| 运行时 `vabits_actual == 52` | 硬件 LVA（64K）或 LPA2（4K/16K）；`cpufeature.c` `ARM64_HAS_VA52` | boot 回退 48，`TASK_SIZE == DEFAULT_MAP_WINDOW` |
| 4K/16K：`ARM64_PA_BITS_52` + `ARM64_LPA2`（`TCR.DS`） | `Kconfig:1516-1544` | 无法编程 <16 的 `TxSZ` |
| hint **严格大于** `DEFAULT_MAP_WINDOW` | `processor.h:98` | 如 `2^48` 恰好不触发 |
| 原始 hint 在页对齐前已越界 | `mmap.c:746` 入口处判断 | `2^48-1` 对齐后越界也无效 |

### 5.3 坑与边界

1. **静默降级**：48-bit 运行时/48-bit 内核里传高 hint 不会报错，只是拿到普通低地址；**必须检查返回值**（`(uintptr_t)p >> 48` 非零，16K 页用 `>> 47`）。
2. **hint ≠ 返回值**：非 `MAP_FIXED` 时 hint 只是提示；`~0UL` 可用但不精确；精确固定用 `MAP_FIXED_NOREPLACE`。
3. **per-call，不改变进程布局**：一次高 hint 之后，下一次 `mmap(NULL)`、`brk`、栈仍在 48-bit；glibc malloc 不会用高 hint；同一进程会同时有低、高两段 VMA。
4. **topdown 失败会回退低区**（`:776-788`）：即使窗口已打开，也不保证返回高地址。
5. **高区"无主"是有前提的**：默认配置下栈顶 = 2^48，高区无人使用；但 `FORCE_52BIT` 时栈在 2^52 顶部，且用户可以用 `MAP_FIXED` 往高区塞映射。
6. **PAC 代价**：`VA_BITS=52` + 指针认证时 PAC 从 7 bit 降为 3 bit（memory.rst NOTE），这是默认不把 52-bit 给普通程序的动机之一。
7. **THP 小优化不走**：匿名大页的 `thp_get_unmapped_area_vmflags` 路径只在 `!addr` 时启用（`__get_unmapped_area`，`mm/mmap.c:846-851`），高 hint 调用享受不到该对齐优化（不影响正确性）。
8. **mmap_min_addr/安全钩子只约束低端**：高地址返回不受 `mmap_min_addr` 影响（`security_mmap_addr()` 仅检查低于 `mmap_min_addr` 的情况）。

### 5.4 验证程序

```c
#include <stdio.h>
#include <stdint.h>
#include <sys/mman.h>

static int va_bits(const void *p)
{
	uintptr_t a = (uintptr_t)p;
	return a ? 64 - __builtin_clzll(a) : 0;
}

int main(void)
{
	size_t len = 4096;
	void *lo = mmap(NULL, len, PROT_READ | PROT_WRITE,
			MAP_PRIVATE | MAP_ANONYMOUS, -1, 0);
	void *hi = mmap((void *)~0UL, len, PROT_READ | PROT_WRITE,
			MAP_PRIVATE | MAP_ANONYMOUS, -1, 0);

	printf("lo=%p (%d-bit)\n", lo, va_bits(lo));
	printf("hi=%p (%d-bit)\n", hi, va_bits(hi));
	return 0;
}
```

预期：

- 普通 48-bit 机器/内核：`hi` 也在 48-bit 内（静默退化）——本机 openEuler 6.6 即如此；
- 52-bit 构建 + LVA/LPA2 硬件：`lo` 仍 < 2^48，`hi` 落在 `[2^48, 2^52)`（通常在 2^52 顶部附近）；
- 编译命令：`gcc -O2 test.c -o test && ./test`。

---

## 6. 文档现状：man page vs 内核文档

### 6.1 `mmap(2)` man 手册

本机 man-pages 6.05.01（openEuler）原文（DESCRIPTION）：

> If `addr` is not NULL, then the kernel takes it as a **hint** about where to place the mapping; on Linux, the kernel will pick a nearby page boundary (but always above or equal to the value specified by `/proc/sys/vm/mmap_min_addr`) and attempt to create the mapping there. If another mapping already exists there, the kernel picks a new address that **may or may not depend on the hint**.

`MAP_FIXED` 条目：

> Don't interpret `addr` as a hint: place the mapping at exactly that address.

全文搜 `52-bit` / `LVA` / `LPA2` / `TASK_SIZE` 无命中。man 手册只承诺通用 hint 语义，**不承诺**它会影响地址空间宽度。

### 6.2 正式出处

- `Documentation/arch/arm64/memory.rst:83-90`（commit `d2c68de192cf`）：
  > Software can "opt-in" to receiving VAs from a 52-bit space by specifying an mmap hint parameter that is larger than 48-bit.
  > `maybe_high_address = mmap(~0UL, size, prot, flags,...);`
- 实现：`arch/arm64/include/asm/processor.h:97-103` + `mm/mmap.c`。
- x86 同类机制（可对照）：`Documentation/arch/x86/x86_64/5level-paging.rst:37-48`——hint > 47-bit 才用 56-bit 空间；在不支持 5-level 的机器/老内核上"safe，hint 被忽略并回退"。**同样不在 man 手册里**。

### 6.3 可移植性提醒

依赖"高 hint 拿 52-bit VA"时，man 手册不背书；需要同时检查：内核构建配置、硬件能力（返回值/ID 寄存器），并接受"不支持时静默退化"的语义。

---

## 7. 厂商/产品采用情况调研（截至 2026-12）

### 7.1 硬件实现

- LVA/LPA2 均为**可选**特性。Arm 的 ID 寄存器文档（`VARange`/`TGran*`）是唯一权威判据；公开 TRM 中明确列出实现情况的资料很少。
- Arm 早期文档（support.arm.com 的 "Size of virtual addresses"）提到撰写时**没有 Cortex-A 处理器支持 52-bit VA**——这至少说明 LVA 长期有价无市。
- LPA2 自 Armv8.7 引入，是否随 Armv9.2 核心量产实现，需逐芯查 TRM/ID 寄存器；无法从架构版本推断。

### 7.2 国产服务器

| 厂商/型号 | 公开信息 | 52-bit VA 结论 |
|---|---|---|
| 鲲鹏 920 / openEuler | 鲲鹏 ExaGear 文档明确"当前服务器版本使用的虚拟地址长度是 48bit"；本机 openEuler 6.6 内核 `VA_BITS=48`、`PA_BITS=48` | **48-bit，未启用** |
| 飞腾 腾云 S5000C（FTC862，兼容 ARMv8.2） | 官网/渠道资料只提虚拟化、DDR5、PCIe 5.0，未提 LVA/LPA2 | 无公开证据，需实测 ID 寄存器 |
| 阿里 倚天 710（Neoverse N2 系） | 公开材料无地址位宽信息 | 无公开证据，需实测 |

注意：即使硬件支持，发行版内核（4K、48-bit 配置）也不会自动启用；本机就是例子。

### 7.3 海外/生态

- **Apple/Asahi（16K 页）**：AsahiLinux/linux 曾 partial revert 上游 `352b0395b505`（"FEAT_LPA2 support is broken"）和 `5d101654226d`（"This defconfig is very much broken."），把 `ARM64_VA_BITS_52`/`PA_BITS_52` 重新挂回 64K 依赖。上游后来用 `62cffa496aac` 修复了**非 LPA2 硬件**配 16K 的相关问题（PARange/TCR.IPS、页表折叠）。
  - 结论：Apple 16K 平台当时无法稳定使用 52-bit VA 路径；Apple 硬件是否 advertise LPA2 需读 `ID_AA64MMFR0_EL1` 确认，公开资料不足。
- **Linux 发行版**：上游 defconfig 默认开 52-bit VA，但发行版配置普遍是 4K + 48-bit（本机 openEuler 已验证）。用户进程不使用高 hint 时，52-bit 配置处于"就绪但未使用"状态。
- **总体**：没有找到公开确认的"厂商产品实际依赖 52-bit VA"的案例。更常见的 52-bit 需求在 **PA/IPA**（LPA/LPA2，超大内存服务器/虚拟化），而非 VA。

### 7.4 判定一台机器的方法

```sh
dmesg | grep "CPU features"    # "52-bit Virtual Addressing (LVA)" 或 "(LPA2)"
grep -E "ARM64_VA_BITS=|PA_BITS=|LPA2" /boot/config-$(uname -r)
```
- `ID_AA64MMFR2_EL1.VARange[19:16] == 1` → LVA（64K）
- `ID_AA64MMFR0_EL1.TGran4[15:12]` / `TGran16[19:16]` 为 52-bit 编码 → LPA2（4K/16K）
- 最实用：跑第 5.4 节的测试程序，看 `hi >> 48` 是否非零。

---

## 8. KVM 关联（ARM64 虚拟化视角）

### 8.1 IPA 上限

`arch/arm64/kvm/reset.c:286` `kvm_set_ipa_limit()`：

```c
mmfr0 = read_sanitised_ftr_reg(SYS_ID_AA64MMFR0_EL1);
parange = ...PARANGE...;
/*
 * IPA size beyond 48 bits for 4K and 16K page size is only supported
 * when LPA2 is available. So if we have LPA2, enable it, else cap to 48.
 */
if (!kvm_lpa2_is_enabled() && PAGE_SIZE != SZ_64K)
	parange = min(parange, (unsigned int)ID_AA64MMFR0_EL1_PARANGE_48);
...
kvm_ipa_limit = id_aa64mmfr0_parange_to_phys_shift(parange);
```

- 4K/16K 宿主：**没有 LPA2 时 IPA 上限被钳到 48**；有 LPA2 才能到 52。
- 64K 宿主：跟随 PARange（FEAT_LPA 可到 52）。
- `kvm_get_pa_bits()` 注释 "Fixed limit until we can configure ID_AA64MMFR0.PARange"：guest 可见 PARange 目前固定为 IPA limit。

### 8.2 52-bit stage-2 表

- `KVM_PGTABLE_FIRST_LEVEL = -1`、`LAST_LEVEL = 3`（`arch/arm64/include/asm/kvm_pgtable.h:14-15`）→ KVM stage-2 walker **支持 5 级**，即 4K + LPA2 的 52-bit IPA。
- 相关支持：`5da3a3b27a01` "KVM: arm64: Expand valid block mappings to FEAT_LPA/LPA2 support" 等。
- 52-bit PA 在 block 描述符里的 OA 编码（LPA/LPA2 格式）会影响 block mapping 合法性判断——与 stage-2 大页/contig 工作直接相关。

### 8.3 最新动态

- `8cba6c8b87c5`（2025-09-20，merge `kvm-arm64/52bit-at`）：S1 page-table walker 升级支持 52-bit PA；`PAR_EL1` 填充 52-bit 地址；S1PTW 故障层级上报（架构要求）；`AT` 指令与 LPA/LPA2 block mapping 合法性。
- 2026-09 LKML：`[PATCH v2 1/4] KVM: arm64: nv: Don't advertise FEAT_LPA2 for guest stage-1`——**nV guest 暂不暴露 LPA2**，需要 sanitize `ID_AA64MMFR0_EL1` 的 TGRAN 字段。说明嵌套虚拟化场景下 LPA2 仍在收敛。

### 8.4 对 stage-2 contig hugetlb 等工作的提示

- guest IPA 上限 = host `PARange`（4K/16K 需 LPA2）——host 跑 48-bit 内核/硬件时，guest 不可能拿到 52-bit IPA。
- 若目标平台启用 LPA2：注意 52-bit OA 的描述符格式、block mapping 合法性、contig 条目与 5 级 walker 的交互。

---

## 9. memory.rst 过时点与文档 patch 建议

当前树 `Documentation/arch/arm64/memory.rst` 存在两处已经与代码脱节：

1. **第 8-15 行**："AArch64 Linux uses either 3 levels or 4 levels ... with the 4KB page configuration, allowing 39-bit (512GB) or 48-bit (256TB)"。
   - 现在 4K + 52-bit VA 使用 **5 级**页表（`Kconfig:371`），16K 页配置也未提及。
2. **第 17-19 行**："ARMv8.2 adds optional support for Large Virtual Address space. This is only available when running with a 64KB page size..."
   - v6.9 起 4K/16K 通过 **FEAT_LPA2** 同样支持 52-bit VA（`352b0395b505`）；该句应改为区分 LVA（64K）与 LPA2（4K/16K）。
3. 第 36-64 行 "52-bit VA support in the kernel" 的 PAGE_OFFSET/kasan shadow 描述是以 64K+LVA 视角写的；LPA2 的 4K/16K 布局（5 级/4 级表、`PAGE_OFFSET` 取值）是否需要补充，可作为后续确认项。

建议：既然已翻译该文档，可顺手提一个 doc patch：更新级数说明 + 增加 LPA2 段落（附 mmap hint 语义不变）。文档 commit 参考 `fd10f08cb57b`（最后一次变更）与 `352b0395b505`（LPA2 使能）。

---

## 10. 待确认/开放问题

1. 各量产核心（Neoverse V2/N2、Cortex-X4/A720、Apple M 系、鲲鹏/飞腾新型号）对 LVA/LPA2 的实际实现情况——需 TRM 或 ID 寄存器实测。
2. Apple M 系列是否 advertise LPA2，以及 Asahi 当前是否已恢复 16K + 52-bit VA 支持。
3. LPA2 下 memory.rst 的 kernel VA 布局（`PAGE_OFFSET`、KASAN shadow、vmemmap）与 64K/LVA 的差异，是否需要在文档中单独成节。
4. man-pages 是否值得增加 arch-specific 说明（x86 5-level 已有内核文档先例，man-pages 通常不收）。

---

## 附录 A：源码索引（行号基于 v7.2-rc5）

| 位置 | 内容 |
|---|---|
| `arch/arm64/include/asm/processor.h:55-57` | `DEFAULT_MAP_WINDOW_64` / `TASK_SIZE_64` / `TASK_SIZE_MAX` |
| `arch/arm64/include/asm/processor.h:65-75` | 32-bit compat 的 `TASK_SIZE` / `DEFAULT_MAP_WINDOW` |
| `arch/arm64/include/asm/processor.h:79-85` | `FORCE_52BIT` 分支；`STACK_TOP_MAX`、`TASK_UNMAPPED_BASE` |
| `arch/arm64/include/asm/processor.h:97-103` | `arch_get_mmap_end()` / `arch_get_mmap_base()` |
| `arch/arm64/include/asm/memory.h:56-64` | `VA_BITS_MIN`（52 构建：16K=47，其余=48） |
| `arch/arm64/include/asm/memory.h:237-239` | `vabits_actual`（从 TCR 读取） |
| `arch/arm64/Kconfig:366-371` | 各页大小/VA_BITS 下的页表级数（4K+52 → 5） |
| `arch/arm64/Kconfig:1448/1473` | VA choice 默认 52；`ARM64_VA_BITS_52` |
| `arch/arm64/Kconfig:1516-1544` | `PA_BITS_48/52` 依赖；`ARM64_LPA2` def_bool |
| `arch/arm64/kernel/cpufeature.c`（约 L3084） | `ARM64_HAS_VA52`：LVA/LPA2 检测与回退 |
| `mm/mmap.c:694-704` | `generic_get_unmapped_area()`（bottom-up） |
| `mm/mmap.c:697, 746` | `mmap_end = arch_get_mmap_end(addr, ...)` |
| `mm/mmap.c:740-770` | topdown：hint 命中、`low_limit/high_limit`、`arch_get_mmap_base` |
| `mm/mmap.c:776-788` | topdown 失败回退 bottom-up |
| `mm/mmap.c:802-809` | `mm_get_unmapped_area_vmflags()`（MMF_TOPDOWN 分派） |
| `mm/mmap.c:813-861` | `__get_unmapped_area()`；`:825`/`:858` 上限检查 |
| `mm/util.c:434-463` | `mmap_base()`：`STACK_TOP - gap - rnd` |
| `mm/util.c:465-478` | `arch_pick_mmap_layout()`：topdown / legacy |
| `include/linux/sched/mm.h:173` 起 | `arch_get_mmap_end/base` 通用默认（`FORCE_52BIT` 时生效） |
| `arch/arm64/kvm/reset.c:281-330` | `get_kvm_ipa_limit()` / `kvm_set_ipa_limit()`（LPA2 钳制 48） |
| `arch/arm64/include/asm/kvm_pgtable.h:14-15` | KVM stage-2 支持 level -1..3（5 级） |

## 附录 B：参考

- 内核文档：`Documentation/arch/arm64/memory.rst`（[docs.kernel.org 版本](https://docs.kernel.org/arch/arm64/memory.html)）
- x86 对照：`Documentation/arch/x86/x86_64/5level-paging.rst`（[docs.kernel.org](https://docs.kernel.org/arch/x86/x86_64/5level-paging.html)）
- LPA2 使能：Ard Biesheuvel 系列 patch（[lore](https://lore.kernel.org/all/20240123145258.1462979-98-ardb+git@google.com/)），commit `352b0395b505`、`5d101654226d`
- Asahi 回退：<https://github.com/AsahiLinux/linux/commit/2db7f4e39c3d3cdc13146a958b6bef441b804e65>
- 非 LPA2 + 16K 问题与修复：`62cffa496aac`（"arm64/mm: Override PARange for !LPA2 and use it consistently"）；[lkml 讨论](http://yhbt.net/lore/lkml/CAMj1kXFi0sRVMRNhMVEnYBrLT4DycPoDMUa9VkP8wqqdf59eeA@mail.gmail.com/T/)
- Linux 6.9 arm64 更新报道：[Phoronix](https://www.phoronix.com/news/Linux-6.9-ARM64-AArch64)
- 鲲鹏 ExaGear 文档（48-bit 环境）：<https://www.hikunpeng.com/document/detail/zh/kunpengdevps/portingadvisor/usermanual/kunpengexagear_06_0046.html>
- nV LPA2 补丁（2026-09）：<https://lkml.iu.edu/hypermail/linux/kernel/2609.2/05776.html>
- Arm `ID_AA64MMFR2_EL1.VARange` / `ID_AA64MMFR0_EL1.TGran*` 寄存器说明：Arm Architecture Reference Manual（[support.arm.com](https://support.arm.com/documentation/ddi0487/maa/)）
- 延伸阅读（中文）：[Understanding 52-bit virtual address support in the Arm64 kernel](https://raw.githubusercontent.com/LCTT/TranslateProject/refs/heads/master/published/202101/20201216%20Understanding%2052-bit%20virtual%20address%20support%20in%20the%20Arm64%20kernel.md)
