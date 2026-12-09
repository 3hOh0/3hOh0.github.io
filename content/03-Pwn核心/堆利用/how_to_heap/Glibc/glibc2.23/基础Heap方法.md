## 1-Fastbin

### 1-1 fastbin dup
#### 利用情形
+ 存在double free，但不能直接连续free同一个fastbin头节点
+ 目标大小落在fastbin范围
#### 利用结果
+ 同一个物理chunk被分配两次
#### 原理
glibc2.23下fastbin的检查只会阻止“当前链表头再次被free”，因此 `free(A); free(B); free(A)` 仍然可以形成 `A->B->A`。后续按LIFO分配时，就会把同一个chunk返回两次。
#### 利用方法
+ 申请目标chunk `A,B,C`
+ 执行 `free(A); free(B); free(A)`，形成 `A->B->A`
+ 重新申请3次同尺寸chunk
+ 返回顺序为 `A,B,A`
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
+ 申请一个fastbin chunk `p1` 并free它
+ 申请一个足够大的chunk触发 `malloc_consolidate`
+ 新的大chunk会从原 `p1` 所在区域返回
+ 此时旧指针和新指针重合
+ 继续围绕旧指针free/alloc，可以再次制造多个指针指向同一区域

### 1-3 fastbin_dup_into_stack
#### 利用情形
+ 已有fastbin dup原语
+ 能修改已取回chunk中的 `fd`
#### 利用结果
+ 在stack或其他可控非heap区域分配Chunk
#### 原理
先利用 `A->B->A` 拿到仍然留在fastbin链中的 `A` 的一个可写副本，再把 `A->fd` 改成目标地址前的fake chunk header。后续连续分配时，glibc会把这个目标地址当成下一个可分配chunk返回。
#### 利用方法
+ 先对 `A,B,C` 执行 `free(A); free(B); free(A)`
+ 第一次申请取回 `A`，此时仍可改写它的用户区内容
+ 在目标地址前伪造一个合法的fake chunk头，常见是 `target_addr-0x20`
+ 把 `A->fd` 改成这个fake chunk位置
+ 再申请两次同尺寸chunk把目标挂到链头
+ 下一次申请即可返回目标地址

## 2-LargeBin

### 2-1 large_bin_attack
#### 利用情形
+ 能改写largebin chunk的 `bk_nextsize`
+ 需要两个同一largebin范围、但大小不同的large chunk
+ 中间最好有guard chunk防止合并
#### 利用结果
+ 向目标地址写入一个largebin chunk地址
#### 原理
largebin在按size插入时会更新 `victim->bk_nextsize->fd_nextsize`。只要提前把已在largebin中的旧chunk的 `bk_nextsize` 改成 `target-0x20`，那么下一次插入更小chunk时，这个写操作就会落到目标地址。
#### 利用方法
+ 申请两个large chunk `p1,p2`，要求 `p1 > p2` 且属于同一largebin范围
+ 释放 `p1`，再通过一次更大的申请把 `p1` 从unsorted整理进largebin
+ 释放 `p2`，让它暂时停在unsorted
+ 改写 `p1->bk_nextsize = target - 0x20`
+ 再申请一个足够大的chunk，迫使 `p2` 插入largebin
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
+ 保留 `IS_MMAPPED` 位，并确保整体仍像合法mmap chunk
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
+ 分配相邻的 `A,B,C`，其中 `B` 是后续要被伪造的中间chunk
+ 通过溢出把 `B->size` 改大到能覆盖 `C`
+ free `B`，让它进入unsorted bin
+ 再申请一个与伪造后大小相匹配的新chunk `D`
+ 此时 `D` 的用户区会覆盖 `C`

### 4-2 overlapping_chunks_2
#### 利用情形
+ 能修改in-use chunk的size
+ 需要后面还有真实free chunk与guard chunk配合
#### 利用结果
+ free时错误合并并制造重叠
#### 原理
把一个仍在使用的chunk size改成“跨过后继chunk”的大小后，glibc在free时会误判更远处那个free chunk才是它的后继，于是中间仍在使用的chunk也会被错误并入free chunk中。
#### 利用方法
+ 申请多个相邻chunk `p1...p5`，并保证最后有guard chunk防止向top合并
+ 先free远处那个真实free chunk
+ 溢出修改中间in-use chunk的 `size`，使其跨过中间chunk
+ free这个被改size的chunk，触发错误合并
+ 再申请一个足够大的chunk，从这个错误合并后的free chunk中切出
+ 新chunk会和中间仍在使用的chunk发生重叠

## 5-Null Byte

### 5-1 poison_null_byte
#### 利用情形
+ 存在off by null
+ 能提前布置相邻chunk和fake chunk环境
#### 利用结果
+ 通过错误的backward consolidate制造重叠chunk
#### 原理
off by null会清掉下一块size低位里的 `PREV_INUSE`，glibc随后会误判“前一块已经free”。只要再配合可控的 `prev_size` 或 fake chunk 布局，free目标块时就会错误地向前合并，最终把并不该合并的区域并到一起。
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
当top被伪造成过小且又无法和新申请到的内存直接合并时，`sysmalloc` 会把旧top当成普通chunk交给 `_int_free`。这样可以主动制造一个“原本没被free过”的可利用空闲chunk。
#### 利用方法
+ 先靠近top chunk，并越界改小它的size
+ 新size要保持页对齐，不然 `sysmalloc` 阶段会直接崩溃
+ 再申请一个比当前伪造top更大的chunk，强制走 `sysmalloc`
+ 在扩堆过程中，旧top会被 `_int_free` 放入unsorted或对应bin
+ 后续再按对应大小申请，就能重新取回这块旧top区域

## 7-Unlink

### 7-1 unsafe_unlink
#### 利用情形
+ 能伪造fake chunk
+ 能改写后继chunk的 `prev_size` 和 `PREV_INUSE`
#### 利用结果
+ 获得一次定向写，并把已知指针改向目标附近
#### 原理
当glibc在free时发现前一块“空闲”，会对前块执行unlink。只要fake chunk的 `fd/bk` 能通过完整性检查，这个unlink过程就会把两个指针字段按你的布局写回去，常见结果是把全局指针劫持到可控区域。
#### 利用方法
+ 申请两个相邻的大chunk，避免它们走fastbin
+ 在前一个chunk内部伪造fake chunk，并设置好 `fd/bk`
+ 让 `fd->bk == fake` 且 `bk->fd == fake`，保证通过unlink检查
+ 溢出修改后一个chunk的 `prev_size` 指向fake chunk
+ 同时清掉后一个chunk size中的 `PREV_INUSE`
+ free后一个chunk，触发backward consolidate并执行unlink
+ 利用被改写后的指针继续完成任意写

## 8-UnsortedBin

### 8-1 unsorted_bin_attack
#### 利用情形
+ 能修改unsorted bin chunk的 `bk`
+ 目标chunk大小不能被其他bin提前截走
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

### 8-2 unsorted_bin_into_stack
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
+ 确保fake chunk的size满足 `> 2*SIZE_SZ` 且小于 `system_mem`
+ 再次malloc对应大小chunk，返回值就会落在stack上
