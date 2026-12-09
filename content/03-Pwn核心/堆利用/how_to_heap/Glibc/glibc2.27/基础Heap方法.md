## 1-Fastbin

### 1-1 fastbin dup
#### 利用情形
+ 存在double free，但不能直接 `free(A); free(A)`
+ 目标大小需要落入fastbin
+ 若同尺寸有tcache，必须先把tcache填满，free才会真正进入fastbin
#### 利用结果
+ 同一个物理chunk被分配两次
#### 原理
fastbin只会拦截“当前链表头再次被free”的情况，因此 `free(A); free(B); free(A)` 仍然能形成 `A->B->A`。带tcache的版本里，如果不先把tcache填满，那么free会先落入tcache，根本不会进入fastbin。
#### 利用方法
+ 先申请7个同尺寸chunk，用于填满对应tcache
+ 再申请目标chunk `A,B,C`
+ 依次释放那7个chunk，把tcache填满
+ 执行 `free(A); free(B); free(A)`，使fastbin链变成 `A->B->A`
+ 连续申请3次同尺寸chunk，返回顺序为 `A,B,A`
+ 最终得到两个指向同一地址的活跃指针

### 1-2 fastbin_dup_consolidate
#### 利用情形
+ 能触发 `malloc_consolidate`
+ 能先把目标chunk送入fastbin
#### 利用结果
+ 两个活跃指针同时指向同一块物理内存
#### 原理
先把fastbin chunk放进fastbin，再用大申请触发 `malloc_consolidate`，使这块内存与top合并并重新分配出来。旧指针没有失效，而新的大chunk指针又指向同一位置，于是形成重复引用。
#### 利用方法
+ 先填满对应tcache，确保目标free时真正进入fastbin
+ 申请一个fastbin chunk `p1` 并free它
+ 申请一个足够大的chunk触发 `malloc_consolidate`
+ 新的大chunk会从原 `p1` 所在区域返回
+ 此时旧指针和新指针重合，可继续围绕这块区域做重复利用

### 1-3 fastbin_dup_into_stack
#### 利用情形
+ 已有fastbin dup原语
+ 能改写已取回chunk中的 `fd`
#### 利用结果
+ 在stack或其他可控非heap区域分配Chunk
#### 原理
先利用 `A->B->A` 拿到仍然留在fastbin链中的 `A` 的一个可写副本，再把 `A->fd` 改成目标地址前的fake chunk header。后续连续分配时，glibc会把这个目标地址当成下一个可分配chunk返回。
#### 利用方法
+ 先填满同尺寸tcache，再对 `A,B,C` 执行 `free(A); free(B); free(A)`
+ 第一次申请取回 `A`，此时仍可改写它的用户区内容
+ 在目标地址前伪造一个合法的fake chunk头，常见是 `target_addr-0x20`
+ 把 `A->fd` 改成这个fake chunk位置
+ 再申请两次同尺寸chunk把目标挂到链头
+ 下一次申请即可返回目标地址

### 1-4 fastbin_reverse_into_tcache
#### 利用情形
+ 能改写fastbin空闲chunk的 `fd/next`
+ 目标前通常还要可伪造一个合法size
#### 利用结果
+ 向任意地址写入一个heap指针，并最终把该地址当作chunk取回
#### 原理
当tcache为空、fastbin非空时，glibc会把fastbin里的chunk逆序搬运到tcache。若某个fastbin节点被污染成目标地址，那么回填时目标会被当作tcache节点使用，一方面被写入heap指针，另一方面下一次分配还能直接返回它。
#### 利用方法
+ 先申请并释放7个同尺寸chunk填满tcache
+ 再释放victim和若干同尺寸chunk到fastbin
+ 在目标地址前布置一个合法size，避免后续检查崩溃
+ 通过UAF把victim的 `fd/next` 改成目标位置
+ 先申请7次同尺寸chunk把tcache取空
+ 再次申请时触发fastbin向tcache回填，目标地址被写入一个heap指针并成为新的tcache节点
+ 再申请一次同尺寸chunk，直接返回目标地址

## 2-LargeBin

### 2-1 large_bin_attack
#### 利用情形
+ 能改写largebin chunk的 `bk_nextsize`
+ 需要两个同一largebin范围、但大小不同的large chunk
#### 利用结果
+ 向目标地址写入一个largebin chunk地址
#### 原理
largebin在按size插入时会更新 `victim->bk_nextsize->fd_nextsize`。只要提前把已在largebin中的旧chunk的 `bk_nextsize` 改成 `target-0x20`，那么下一次插入更小chunk时，这个写操作就会落到目标地址。
#### 利用方法
+ 申请两个large chunk `p1,p2`
+ 释放 `p1` 并通过更大的申请把它整理进largebin
+ 释放 `p2`，让它先停在unsorted
+ 改写 `p1->bk_nextsize = target - 0x20`
+ 再触发 `p2` 插入largebin
+ 插入过程中会把 `p2` 地址写到目标位置

## 3-Mmap

### 3-1 mmap_overlapping_chunks
#### 利用情形
+ 能改写mmapped chunk的 `size`
+ 能申请足够大的chunk走mmap路径
#### 利用结果
+ 新映射覆盖旧映射，形成重叠区域
#### 原理
mmap chunk释放时本质是按chunk头中的长度执行 `munmap`。若把后一个mmap chunk的size改大到覆盖前一个映射，那么free时会把两段区域一起释放，后续再申请更大的mmap chunk即可重新占回原区域，造成重叠。
#### 利用方法
+ 申请多个足够大的chunk，确保它们都通过mmap分配
+ 选择较高地址的那个mmap chunk，改大它的 `size`
+ free这个被改大的chunk，触发过量 `munmap`
+ 再申请一个更大的mmap chunk，把刚刚释放的区域重新映射回来
+ 用新旧指针互相读写，验证它们已经重叠

## 4-Overlap

### 4-1 overlapping_chunks
#### 利用情形
+ 能改写free状态chunk的size
+ 后方存在仍在使用的chunk
#### 利用结果
+ 申请出一个覆盖后方在用chunk的新chunk
#### 原理
先把一个即将从unsorted取回的空闲chunk的size伪造成更大值，再按这个伪造后的大小重新分配，glibc就会把覆盖范围扩展到后面的仍在使用的chunk，形成overlap。
#### 利用方法
+ 分配相邻的 `A,B,C`
+ 通过溢出把 `B->size` 改大到能覆盖 `C`
+ free `B`，让它进入unsorted bin
+ 再申请一个与伪造后大小相匹配的新chunk
+ 此时新chunk的用户区会覆盖 `C`

## 5-Null Byte

### 5-1 poison_null_byte
#### 利用情形
+ 存在off by null
+ 能提前布置相邻chunk和fake chunk环境
#### 利用结果
+ 通过错误的backward consolidate制造重叠chunk
#### 原理
off by null会清掉下一块size低位里的 `PREV_INUSE`，glibc随后会误判“前一块已经free”。只要再配合可控的 `prev_size` 或 fake chunk 布局，free目标块时就会错误地向前合并。
#### 利用方法
+ 先准备几个相邻chunk，并保留一个可作为fake前驱的布局
+ 利用off by null清掉目标chunk的 `PREV_INUSE`
+ 同时确保 `prev_size` 指向伪造区域，或直接在前一个chunk内部伪造fake chunk
+ free目标chunk，触发错误的backward consolidate
+ 从合并后的大chunk重新分配，得到与原chunk重叠的新区域

## 6-Top Chunk

### 6-1 sysmalloc_int_free
#### 利用情形
+ 能修改top chunk的size
+ 能申请比当前剩余top更大的chunk
#### 利用结果
+ 不显式调用free也能把旧top送入bins
#### 原理
当top被伪造成过小且又无法和新申请到的内存直接合并时，`sysmalloc` 会把旧top当成普通chunk交给 `_int_free`。
#### 利用方法
+ 先靠近top chunk，并越界改小它的size
+ 新size要保持页对齐
+ 再申请一个比当前伪造top更大的chunk，强制走 `sysmalloc`
+ 在扩堆过程中，旧top会被 `_int_free` 放入unsorted或对应bin
+ 后续再按对应大小申请，就能重新取回这块旧top区域

## 7-Tcache

### 7-1 tcache_poisoning
#### 利用情形
+ 能改写tcache空闲chunk的 `next`
+ glibc2.27下还没有safe-linking
#### 利用结果
+ `malloc` 返回到任意可写地址
#### 原理
tcache本质就是单链表。只要你能把空闲chunk的 `next` 直接改成目标地址，那么下一次分配会先取走当前头节点，再把目标地址当成下一个tcache节点返回。
#### 利用方法
+ 选择一个16字节对齐的目标地址
+ 申请两个同尺寸chunk `a,b`
+ 执行 `free(a); free(b)`，此时tcache链为 `b -> a`
+ 通过UAF把 `b->next` 直接改成目标地址
+ 第一次同尺寸 `malloc` 取回 `b`
+ 第二次同尺寸 `malloc` 直接返回目标地址

### 7-2 tcache_metadata_poisoning
#### 利用情形
+ 能直接读写 `tcache_perthread_struct`
+ tcache已经被初始化
#### 利用结果
+ 直接伪造entries完成任意地址分配
#### 原理
tcache的各个bin完全由 `counts[]` 和 `entries[]` 控制。只要把某个bin的count改成非零，再把对应entry改成目标地址，后续这个size的 `malloc` 就会直接返回目标。
#### 利用方法
+ 先free一个小chunk，确保tcache metadata已经被分配出来
+ 定位 `tcache_perthread_struct`
+ 选择目标size对应的 `idx`
+ 把 `counts[idx]` 改成非零
+ 把 `entries[idx]` 改成目标地址
+ 再次malloc对应大小chunk，直接返回目标地址

### 7-3 tcache_stashing_unlink_attack
#### 利用情形
+ 能改写smallbin victim的 `bk`
+ 需要 `calloc` 触发smallbin向tcache stashing
+ fake chunk后方还要有可写地址通过链表检查
#### 利用结果
+ 把fake chunk送进tcache，并顺带得到一次libc指针写入
#### 原理
当 `calloc` 从smallbin取块时，glibc会顺手把同size的剩余smallbin chunk搬进tcache。若smallbin链里的 `bk` 被改成fake chunk，那么这个fake chunk也会一起被当作合法smallbin成员stash到tcache里。
#### 利用方法
+ 在stack或目标区域准备fake chunk，并让fake `bk` 指向一个可写地址
+ 先申请足够多的同尺寸chunk，填满对应tcache，再让目标victim进入smallbin
+ 通过更大的申请把victim从unsorted整理进smallbin
+ 取走部分tcache chunk，给stashing留下空间
+ 改写smallbin victim的 `bk = fake_chunk`
+ 调用 `calloc` 触发smallbin取块和stashing
+ fake chunk被送进tcache，后续再malloc同尺寸chunk即可取回它

## 8-Unlink

### 8-1 unsafe_unlink
#### 利用情形
+ 能伪造fake chunk
+ 能改写后继chunk的 `prev_size` 和 `PREV_INUSE`
#### 利用结果
+ 获得一次定向写，并把已知指针改向目标附近
#### 原理
当glibc在free时发现前一块“空闲”，会对前块执行unlink。只要fake chunk的 `fd/bk` 能通过完整性检查，这个unlink过程就会把两个指针字段按你的布局写回去。
#### 利用方法
+ 申请两个相邻的大chunk，避免它们走tcache/fastbin
+ 在前一个chunk内部伪造fake chunk，并设置好 `fd/bk`
+ 让 `fd->bk == fake` 且 `bk->fd == fake`
+ 溢出修改后一个chunk的 `prev_size` 指向fake chunk
+ 同时清掉后一个chunk size中的 `PREV_INUSE`
+ free后一个chunk，触发backward consolidate并执行unlink

## 9-UnsortedBin

### 9-1 unsorted_bin_attack
#### 利用情形
+ 能修改unsorted bin chunk的 `bk`
#### 利用结果
+ 向目标地址写入一个main_arena附近的大值
#### 原理
从unsorted bin取chunk时，glibc会执行 `victim->bk->fd = unsorted_bin_head`。因此只要把 `bk` 改成 `target-0x10`，这次摘链就会把一个libc地址写入目标处。
#### 利用方法
+ 申请一个大chunk，并保留后方guard chunk防止它与top合并
+ free这个大chunk，使其进入unsorted bin
+ 通过UAF/溢出把 `victim->bk = target - 0x10`
+ 再次申请同尺寸chunk，触发unsorted bin摘链
+ 目标地址被写入main_arena附近的值

### 9-2 unsorted_bin_into_stack
#### 利用情形
+ 能伪造stack上的fake chunk
+ 能同时修改unsorted chunk的 `size` 和 `bk`
#### 利用结果
+ `malloc` 直接返回到stack上的fake chunk
#### 原理
只要把unsorted bin里的chunk的 `bk` 改到stack上的fake chunk，并让fake chunk头部满足最小size和合法范围检查，glibc就会在后续分配时把它当成真正的空闲chunk处理。
#### 利用方法
+ 在stack上准备fake chunk，写入合法的 `size`
+ 申请victim和guard chunk，然后free victim进入unsorted bin
+ 修改victim的 `size` 和 `bk`，让 `bk` 指向stack上的fake chunk
+ 确保fake chunk的size满足最小检查
+ 再次malloc对应大小chunk，返回值就会落在stack上
