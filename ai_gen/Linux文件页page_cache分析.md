Linux文件页page cache分析
===

-v0.1 2026.12.16 Sherlock init

简介：分析Linux文件页page cache的机制。从address_space出发，走读
read/write/mmap/reclaim路径上page cache的查找、插入、回写、回收过程。
代码基于linux 7.2-rc4源码，结论给出file:line。


## 概述

page cache是内核拿空闲内存缓存文件内容的一组页。文件被read一次后，
数据留在内存里，后续read直接从内存copy到用户缓冲区，不再走块层和磁盘。
不管是read/write还是mmap，内核访问文件内容时都在page cache里按文件
偏移查对应的内存页。

核心机制一句话：每个inode有一个address_space，它的i_pages是一棵
以文件页号为键的xarray，value是folio。文件页号index = 文件偏移 >>
PAGE_SHIFT，指向文件内第index个PAGE_SIZE字节块。

- 读: 按index在i_pages里查folio。命中且uptodate，直接copy到用户态；
  未命中，分配folio挂入i_pages，a_ops->read_folio提交磁盘IO，
  完成后置uptodate。
- 写: 按index在i_pages里查/创建folio，用户数据copy进folio，置dirty
  并给xarray打DIRTY tag，write()即可返回。落盘由writeback延后完成。
- mmap: VMA的fault回调filemap_fault同样查i_pages，命中后把folio物理页
  填进进程页表，之后用户态读写该页就是读写page cache本身。
- 回收: 内存紧张时遍历file LRU，把clean folio从i_pages摘除释放；
  dirty folio先回写再释放。

## 数据结构

### struct address_space

include/linux/fs.h:472

```c
struct address_space {
	struct inode		*host;        // 所属inode
	struct xarray		i_pages;      // index -> folio
	struct rw_semaphore	invalidate_lock; // truncate与fault/create互斥
	gfp_t			gfp_mask;
	atomic_t		i_mmap_writable;
	struct rb_root_cached	i_mmap;      // 映射本文件的所有VMA
	unsigned long		nrpages;      // cache中的页数
	pgoff_t			writeback_index;
	const struct address_space_operations *a_ops; // 文件系统回调
	unsigned long		flags;
	errseq_t		wb_err;
	spinlock_t		i_private_lock;
	struct rw_semaphore	i_mmap_rwsem;
} __attribute__((aligned(sizeof(long)))) __randomize_layout;
```

file->f_mapping指向inode的i_mapping，read/write/mmap都从file
拿到同一个address_space。

### xarray与三个tag

i_pages的key是文件页号，value是folio。xarray上还挂了三个tag，
回写和回收按tag批量找页，不必遍历所有folio:

- PAGECACHE_TAG_DIRTY: folio被写过未回写 (include/linux/fs.h:496)
- PAGECACHE_TAG_WRITEBACK: folio正在回写
- PAGECACHE_TAG_TOWRITE: 本轮writeback已挑选待写的页

### struct folio与关键状态位

page cache的单位是folio，一个folio是1到多个物理连续页(order 0..n)。
旧代码操作base page，现在都用folio，一个folio的所有子页共享锁和状态。
关键状态位:

| 状态 | 含义 |
|------|------|
| PG_locked | folio正在被读入或修改，持有者独占 |
| PG_uptodate | 内容与磁盘一致，读路径可以直接用 |
| PG_dirty | 内容被改过尚未回写 |
| PG_writeback | 正在回写 |
| PG_readahead | 预读窗口末尾标记，读到它触发下一轮预读 |
| PG_workingset | 近期被访问过，用于识别refault |

folio->mapping指向所属address_space，最低bit为1表示anon folio
(include/linux/page-flags.h:711)。folio->index是文件页号。
folio->private在ext4上挂buffer_head。

### address_space_operations

文件系统实现数据操作，page cache通用层调用它们:

```c
struct address_space_operations {
	int (*read_folio)(struct file *, struct folio *);   // 读入整页
	int (*writepages)(struct address_space *, ...);      // 批量回写
	int (*write_begin)(...);  // 写前准备: 查页/分配块
	int (*write_end)(...);    // 写完: 标uptodate/dirty
	bool (*dirty_folio)(...); // 标脏
	int (*direct_IO)(...);
	void (*invalidate_folio)(...);
};
```

## 读路径

### 系统调用入口

read(fd, buf, count) -> ksys_read -> vfs_read -> f_op->read_iter。
ext4: ext4_file_read_iter(fs/ext4/file.c:130) 在非DAX非O_DIRECT时调
generic_file_read_iter(mm/filemap.c:2965)，再调filemap_read
(mm/filemap.c:2777)。

### filemap_read: 查cache并copy

```
filemap_read(iocb, iter)
  |
  +-> index = iocb->ki_pos >> PAGE_SHIFT
  |
  +-> filemap_get_pages(iocb, count, &fbatch)   // mm/filemap.c:2676
  |     |
  |     +-> filemap_get_read_batch(mapping, index, last, fbatch)
  |     |     |  rcu_read_lock, xas_load(&mapping->i_pages)
  |     |     |  folio_try_get() 加引用, xas_reload 复核
  |     |     \-> 命中多个连续folio填入fbatch发回
  |     |
  |     +-> miss: page_cache_sync_ra() 预读, 再取一次batch
  |     |
  |     +-> 仍miss: filemap_create_folio()      // :2609
  |     |     +-> 分配folio + filemap_add_folio() 挂入i_pages
  |     |     \-> filemap_read_folio() 提交读IO并等完成
  |     |
  |     \-> folio在cache但!uptodate:
  |           filemap_update_page() -> filemap_read_folio()
  |
  +-> 逐个folio copy_folio_to_iter() -> copy_page_to_iter()
  |     用户buf填好后 folio_mark_accessed() 更新LRU活性
  |
  \-> iocb->ki_pos += 已copy字节数, 返回
```

单页查找函数filemap_get_entry(mm/filemap.c:1893)也是同样的
rcu + xas_load + folio_try_get模式，供filemap_get_folio使用。

### 页读入: filemap_read_folio

mm/filemap.c:2500:

```
filemap_read_folio(file, filler=a_ops->read_folio, folio)
  |
  +-> filler(file, folio)      // ext4_read_folio fs/ext4/readpage.c:394
  |     |
  |     +-> mpage_read_folio: 查块映射, 组bio, submit_bio
  |     |     |
  |     |     +-> 块层 -> 驱动 -> 磁盘DMA写该folio内存
  |     |     \-> 完成中断 -> bio end_io -> folio_end_read
  |     |           置uptodate + 解锁, 唤醒等待者
  |     |
  |     \-> (读请求与bio提交异步, 函数返回时IO在途)
  |
  \-> folio_wait_locked_killable(folio) // 睡在PG_locked上等IO完成
        |
        \-> folio_test_uptodate()为真返回0; 否则-EIO
```

要点: 读IO发起前folio已加锁(PG_locked)，DMA完成后才置uptodate并解锁
(mm/filemap.c:1529 folio_end_read)。另一个进程读同一页命中cache但
未uptodate，会进filemap_update_page等PG_locked，不会重复发IO。
IO完成后大家读的是同一块内存。

### 预读readahead

每个struct file有file_ra_state(include/linux/fs.h:1208):
start, size, async_size, ra_pages, prev_pos。

miss时page_cache_sync_ra(mm/readahead.c:577):
- 顺序访问(index - prev_index <= 1): 窗口从1页放大，
  get_init_ra_size每次x4/x2直到ra_pages上限
  (默认128KiB, include/linux/pagemap.h:1366)
- 随机访问: 只读请求的页数，不建立预读状态
- 窗口末尾folio打PG_readahead; 读到它时filemap_readahead调
  page_cache_async_ra发起下一轮异步预读

一次read的等待只覆盖第一页的磁盘IO，后续页由内核提前异步读入。

### mmap: filemap_fault

mmap只建VMA。访问地址缺页 -> do_fault -> vma->vm_ops->fault =
filemap_fault(mm/filemap.c:3540):

1. filemap_get_folio(mapping, index)查page cache
2. 命中且uptodate: 返回vmf->page与VM_FAULT_LOCKED，
   上层finish_fault写PTE指向该folio的物理页
3. 未命中: do_sync_mmap_readahead -> __filemap_get_folio(FGP_CREAT)
   分配并入cache; 未uptodate则filemap_read_folio读入
4. 缺页返回后CPU重执行访存指令，PTE已装好，正常读写内存

此时同一物理页有两个入口: 文件偏移 -> mapping->i_pages -> folio，
进程虚拟地址 -> PTE -> 物理页。通过mmap写文件就是直接写page cache，
PTE变脏时由fault/writeprotect路径folio_mark_dirty标脏。

## 写路径

### generic_perform_write

write(fd, ...) -> vfs_write -> ext4_file_write_iter(fs/ext4/file.c:706)
-> ext4_buffered_write_iter(:302) -> generic_perform_write
(mm/filemap.c:4330):

```
generic_perform_write() 每轮处理一个folio范围:
  |
  +-> balance_dirty_pages_ratelimited(mapping) // page-writeback.c:2111
  |     脏页超dirty_background_ratio(10%)唤醒flusher
  |     超vm_dirty_ratio(20%)本进程睡眠被限速
  |
  +-> a_ops->write_begin(iocb, mapping, pos, bytes, &folio, &fsdata)
  |     ext4_write_begin(fs/ext4/inode.c:1288) -> block_write_begin
  |     -> grab_cache_page_write_begin -> __filemap_get_folio
  |        (FGP_CREAT|FGP_LOCK|FGP_WRITE) 查/建folio
  |     -> ext4_get_block 分配磁盘块, buffer_head挂folio->private
  |     -> 若folio原本不在cache, 块未覆盖部分先读入
  |
  +-> copy_folio_from_iter_atomic(folio, offset, bytes, i)
  |     用户buf -> folio内核页
  |
  +-> a_ops->write_end(...)
  |     标folio uptodate, folio_mark_dirty()
  |       -> a_ops->dirty_folio = filemap_dirty_folio
  |          (mm/page-writeback.c:2714)
  |       -> folio_test_set_dirty
  |       -> __folio_mark_dirty(:2674)
  |            xa_set_mark(i_pages, index, PAGECACHE_TAG_DIRTY)
  |       -> __mark_inode_dirty(inode, I_DIRTY_PAGES) 进wb列表
  |
  \-> pos += copied, 更新i_size
```

write返回时数据只在page cache里，未写盘。同机其他进程read/mmap
立即能看到。并发写同一文件由inode的i_rwsem串行化。

### 回写writeback

谁触发回写:

| 触发者 | 入口 | 条件 |
|--------|------|------|
| 周期flusher | wb_workfn(fs/fs-writeback.c:2460) | 每5s |
| 脏页超后台阈值 | balance_dirty_pages | dirty > 可回收的10% |
| 写者限速 | balance_dirty_pages | dirty > 可回收的20% |
| fsync/sync/msync | filemap_fdatawrite_range(mm/filemap.c:409) | 显式同步 |
| 内存回收 | shrink_folio_list(mm/vmscan.c) | 内存紧张 |
| O_SYNC/O_DIRECT前 | generic_write_sync / filemap_write_and_wait_range | 语义要求 |

写回单页的状态转换(mm/page-writeback.c):

```
dirty folio (PG_dirty, xarray DIRTY tag)
  |
  +-> folio_clear_dirty_for_io(:2872) 清dirty, 清DIRTY tag
  +-> __folio_start_writeback(:2995)  置PG_writeback, 置WRITEBACK tag
  +-> a_ops->writepages建bio提交, 磁盘DMA读folio内存
  |     ext4_writepages(fs/ext4/inode.c:3026)
  |     iomap_writepages(fs/iomap/buffered-io.c:2036)
  |
  \-> 完成中断 -> bio end_io -> __folio_end_writeback(:2958)
        清PG_writeback, 清WRITEBACK tag, 唤醒fsync等待者
        回写期间又被写脏的folio保留dirty标记, 下一轮再写
```

fsync流程: filemap_fdatawrite_range提交回写并等WRITEBACK tag清空，
再由ext4_sync_file提交journal/元数据落盘。writeback只保证数据写出，
fsync才保证断电不丢。

## 回收与淘汰

page cache占内存但可回收。内存紧张时kswapd或直接回收走
shrink_folio_list(mm/vmscan.c)。file cache folio挂在per-node的
LRU_FILE链表(active/inactive两档)，新folio经folio_add_lru
进inactive(file)链表。

```
shrink_folio_list 扫LRU链表
  |
  +-> 有PTE映射的folio: try_to_unmap解除映射, 刷TLB
  |
  +-> 有引用/pinned: folio_check_references(:860) -> 保留或激活
  |
  +-> dirty folio: pageout()发起回写, 回写完成后下次扫描再回收
  |     (或标PG_reclaim由writeback完成时直接回收)
  |
  +-> clean且无引用: __remove_mapping(mm/vmscan.c:679)
  |     |
  |     +-> folio_ref_freeze检查引用计数, 失败则放弃
  |     +-> folio_test_dirty检查, 脏则放弃
  |     +-> workingset_eviction在xarray留shadow条目
  |     +-> __filemap_remove_folio(mm/filemap.c:221)
  |     |     page_cache_delete: xarray擦除index, nrpages减
  |     \-> 释放folio回buddy, NR_FILE_PAGES减
  |
  \-> 回收后再访问: 重新从磁盘读入; 命中shadow计refault
```

truncate_inode_pages_range(mm/truncate.c:366)和
echo 3 > /proc/sys/vm/drop_caches(fs/drop_caches.c:51)
同样删除xarray条目并释放folio。

## 特殊情形

### direct IO绕过page cache

O_DIRECT的读写走a_ops->direct_IO，用户buf经bio直接DMA到磁盘，
不建folio。写前filemap_write_and_wait_range先把该范围脏页回写并
等完，避免缓存里的旧数据和DIO新数据乱序落盘。

### shmem/tmpfs

tmpfs文件也在page cache里，同样走address_space和i_pages。区别是
folio标swapbacked，没有磁盘backing，内存紧张时回写到swap而不是
走文件系统writepages(mm/shmem.c shmem_aops)。

### 观测

- /proc/meminfo的Cached = NR_FILE_PAGES - swapcache - bufferram
  (fs/proc/meminfo.c:48); Buffers另列
- /proc/vmstat: nr_file_pages, nr_dirty, nr_writeback
- tracepoint: mm_filemap_add_to_page_cache, mm_filemap_get_pages,
  mm_filemap_fault
- echo 3 > /proc/sys/vm/drop_caches清cache
- /sys/block/<dev>/queue/read_ahead_kb改预读窗口

## 注意事项

1. page cache大小不固定，内核用空闲内存做cache，回收时让出。
   free显示的MemFree小不代表内存不足。
2. write()返回不代表落盘，持久化要fsync(fd)。
3. read返回的数据来自page cache内存，write后同机read立即可见，
   因为读写的是同一组folio。
4. 并发读写由folio lock与inode i_rwsem串行化; mmap写通过PTE
   dirty进入folio dirty。
5. 现代内核以folio为粒度，一个folio覆盖多个连续页，xarray一项
   对应一个folio，子页共享状态与锁。
6. page cache与buffer cache不是两套内存。buffer_head是块设备侧
   元数据，ext4文件页内嵌buffer_head(私有)，同一物理页既算Cached
   也可能牵涉Buffers，meminfo计算时做了扣减。

## 参考文件

- mm/filemap.c: filemap_get_entry/filemap_get_read_batch/
  filemap_get_pages/filemap_read/filemap_read_folio/
  filemap_fault/generic_perform_write/folio_end_read
- mm/readahead.c: page_cache_sync_ra/page_cache_async_ra/
  get_init_ra_size
- mm/page-writeback.c: filemap_dirty_folio/__folio_mark_dirty/
  folio_clear_dirty_for_io/__folio_start_writeback/
  __folio_end_writeback/balance_dirty_pages_ratelimited
- mm/vmscan.c: shrink_folio_list/__remove_mapping/folio_check_references
- mm/truncate.c: truncate_inode_pages_range
- include/linux/fs.h: struct address_space/struct file_ra_state
- include/linux/pagemap.h: VM_READAHEAD_PAGES
- fs/fs-writeback.c: wb_workfn/wb_writeback/writeback_sb_inodes
- fs/ext4/file.c, fs/ext4/inode.c, fs/ext4/readpage.c
