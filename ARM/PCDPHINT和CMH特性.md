-v0.1 2026.8.27 Sherlock init
-v0.2 2026.12.21 Sherlock 补充FEAT_CMH和公共代码接入分析
-v0.3 2026.12.21 Sherlock 按Armv9.7 spec重写FEAT_CMH分析
-v0.4 2026.12.22 Sherlock 按80字符对齐换行

简介：分析ARM PCDPHINT特性和CMH特性的基本逻辑。


FEAT_PCDPHINT的基本逻辑
------------------------

ARM9.6新增可选扩展FEAT_PCDPHINT(Producer-Consumer Data Placement Hints)，
提供STSHH和PRFM IR 两条hint指令，为类似"生产者 store -> 消费者轮询"模式提供硬件
级定向转发能力，硬件的可能实现就是把cache保留在本core或者推向目的core。

STSHH可以加KEEP或者STRM参数，KEEP表示留住本地的cache，STRM表示把信息推向目的core
cache。PRFM IR通过参数指定预取的地址，也有类似的KEEP/STRM参数，同时PRFM IR还有其
它参数控制预取的cache level和地址地址属性。

想象下硬件可能的实现原理。先只看STSHH STRM和PRFM KEEP的使用场景，PRFM可以先指定
要预取的地址，硬件把这个地址在cache系统里做标记，当有STSHH STRM的hint时，cache
系统会识别到这个地址，然后把这个地址上的数据发到对应核的cache上。
```
  stshh strm         prfm keep, addr  
  store x0, addr     load x1, addr 

  core0              core1

  local cache        local cache

          share cache 
```
比如，如上的场景中，core1上的指令触发share cache标记addr这个地址，当core0上的
store x0, addr相关请求访问到share cache，触发addr的这个标记，硬件把x0的值直接发
送到core1的local cache，core0的local cache标记成invalid。

FEAT_CMH的基本逻辑
-------------------

ARM9.7新增可选扩展Contention Management Hints，特性位在ID_AA64ISAR3_EL1.LSCSHINT。
它和PCDPHINT同属"hint指令+紧跟的内存访问"这一族，但解决的问题不同：PCDPHINT做生产
者和消费者间的定向数据转发，CMH做多个PE争抢同一地址(锁字、引用计数、队列head)时的
争抢管理，提供SHUH和STCPH两条hint指令。

SHUH(Shared Update Hint)放在紧跟的下一条指令前面，告诉内存系统：下一条指令这次mem
ory effect的目标地址之后很可能还会被别的线程更新，并且让这些后续更新以最小延迟完成
有性能收益；代价是本PE自己后续再访问这个地址可能变慢。

SHUH可以带可选参数PH(SHUH PH)，此时同时给出STCPH的hint。(todo)

STCPH(Store Concurrent Priority Hint)同样修饰紧跟的下一条指令：有性能收益的是让这
次写效应在coherence order上排在别的线程对同一地址的访问之前；对原子指令，对应的读
效应也同理。简单说，SHUH是"这个地址别人还要改，请照顾后来的更新"，STCPH是"这次访问
请优先排前面"。

想象下硬件可能的实现原理。多个core反复改同一个地址时，这条cache line在core之间来回
迁移，coherency系统按到达顺序仲裁各core对这地址的请求。hint相当于给紧跟的那笔访问
贴个意向标签，比如引用计数和放锁：
```
  引用计数(大家都改)             放锁(希望自己的store排前面)
  shuh                           stcph
  stadd x0, refcnt               stlr wzr, lock
```
SHUH等于说"这笔写完后别人还要改它"，硬件可能因此不在本core留独占副本(本PE后续访问
变慢就是这个代价)，让line更快交到下一个人手里；STCPH等于说"请先处理我这笔"，硬件可
能在仲裁点把它在coherence order里的位置提前。和PCDPHINT的定向转发不同，CMH不知道消
费者是谁，只把"这里有争抢"告诉coherency系统。

可能的优化点
-------------

- C库的锁

- 内核的spinlock，futex，rwlock

- KVM PV spinlock，unlock的release store配合kick唤醒，被唤醒后的第一次load在关键路径上

- 无锁队列的实现。e.g. DPDK无锁队列

公共代码如何加入ARM hint指令
-----------------------------

内核里架构无关的公共代码(如qspinlock、mcs_spinlock)不能直接写ARM指令，已有的机制是
公共代码只留语义hook，架构在私有头文件里提供实现:

- 弱定义override: 公共头文件用#ifndef包住默认实现，arm64可以整段重写，如smp_cond_
  load_acquire被arm64重写成LDXR+WFE等待，qspinlock公共代码不动

- 架构hook: MCS锁的arch_mcs_spin_lock_contended、arch_mcs_spin_unlock_contended给
  架构留了口子，arm32用wfe实现过

- 纯性能hint的先例: qspinlock里已有prefetchw(next)，arm64实现成prfm pstl1keep

- 默认空宏: spin_begin、spin_cpu_relax、spin_end这类位置默认全空，powerpc用来做SM
  T优先级提示

具体到PCDPHINT要注意几点:

1. STSHH只对紧跟的下一条store生效，C语句之间编译器可能插指令，hint和store要写在同
   一个内联汇编块里，或用编译器内建(如GCC的__arm_atomic_store_with_hint)保证相邻，
   不能做成独立的hint宏

2. 未实现该特性的CPU上STSHH/PRFM IR架构保证解码为NOP，可以无条件发射，不需要cpuca
   p加alternative打补丁；担心老核上多一条NOP的取指开销时，再加ARM64_HAS_PCDPHINT和
   alternative做运行时替换

3. 新助记符老汇编器不一定认(stshh是2025年binutils才加的)，内核惯例是写hint #0x30/
   hint #0x31的编码形式(PSB CSYNC、CSDB都这么写)；PRFM IR不在HINT空间，用.inst

落点上，生产者侧走架构hook或override(如queued_spin_unlock、MCS移交)，消费者侧PRFM
IR加在arm64已私有化的smp_cond_load_*里，公共代码零改动。如果确实要加通用接口，做成
hint+store合一的原语(如smp_store_release_shared)，不要设计成独立的hint宏。

(todo: 直接选个场景做个patch吧，给出测试代码。场景是：1. PCDPHINT优化内核spinlock,
       2. 优化futex，3. 优化rwlock，4. 优化用户态spinlock)




