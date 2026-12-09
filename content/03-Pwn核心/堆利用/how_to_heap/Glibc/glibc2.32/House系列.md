# 1-house_of_spirit
#### 利用情形
+ 已知目标地址
+ 能在非heap区域布置两个连续fake region
+ 如有tcache，需要先让free走fastbin，再把tcache取空
#### 利用结果
+ 把stack/bss上的fake chunk当成正常chunk重新分配回来
#### 原理
传统house of spirit依赖fastbin路径。只要fake chunk本身size合法，后继fake region的size也能通过基本检查，glibc就会接受这次free，并把这块不属于heap的内存挂进fastbin。后续把tcache清空后再malloc，就能直接取回fake chunk。
#### 利用方法
+ 若目标size有tcache，先申请并free 7个同尺寸chunk，把对应tcache填满
+ 在目标内存中伪造两个连续的fake region：前一个是真正想取回的chunk，后一个只用于通过next chunk大小检查
+ 让fake chunk的user area满足16字节对齐，并把size设成合法fastbin size
+ 后继fake region也写入一个看起来合法的size，避免free时检查失败
+ 调用 `free(fake_chunk_user_ptr)`，让它进入fastbin
+ 再把同尺寸tcache取空
+ 重新申请同尺寸chunk，返回的就是fake chunk

# 2-house_of_einherjar
#### 利用情形
+ 存在off by null
+ 有heap leak，能精确布置fake chunk
+ 如要继续做tcache poisoning，目标地址还要对齐
#### 利用结果
+ 先制造overlap，再继续把链表打到任意地址
#### 原理
off by null的核心是清掉后继chunk size中的 `PREV_INUSE`，骗glibc相信前方存在空闲chunk。只要提前把前方fake chunk的 `fd/bk` 布置成自指并写好 `prev_size`，free后继chunk时就会向前错误合并到fake chunk，从而拿到一块从fake chunk开始的大chunk。
#### 利用方法
+ 在已知位置提前准备fake chunk，并让 `fd=bk=fake_chunk` 以通过unlink检查
+ 申请相邻chunk `b` 和 `c`，使 `c` 的size低字节可被null覆盖
+ 用off by null清掉 `c.size` 中的 `PREV_INUSE`
+ 在 `b` 尾部写入假的 `prev_size`，让它指向fake chunk
+ 如有tcache，先填满 `c` 对应size的tcache，避免 `free(c)` 直接进tcache
+ free `c`，触发向前合并到fake chunk
+ 再从合并后的大chunk重新分配，得到与原chunk重叠的区域

# 3-house_of_lore
#### 利用情形
+ 能改写smallbin victim的 `bk`
+ 能在stack上准备两个fake chunk
+ 需要先清空同尺寸tcache，避免smallbin分配被tcache拦截
#### 利用结果
+ smallbin分配直接返回到stack上的fake chunk
#### 原理
smallbin分配时不仅会检查 `bck->fd == victim`，下一次继续分配时还会检查新的smallbin尾部结构。因此PoC通常在栈上准备两个fake chunk：第一个用于通过当前unlink检查，第二个用于构成后续仍然看起来合法的小bin回路。
#### 利用方法
+ 在stack上准备 `fake1/fake2`，让 `fake1->fd = victim`，`fake1->bk = fake2`，`fake2->fd = fake1`
+ 申请一个smallbin大小的victim，并让它通过unsorted排序进入smallbin
+ 如有tcache，先把同尺寸tcache取空
+ 改写 `victim->bk = fake1`
+ 第一次同尺寸malloc先取回真实victim，同时smallbin尾指向栈上的fake chunk
+ 第二次同尺寸malloc时，glibc会把 `fake1` 当作合法smallbin chunk返回

# 4-house_of_mind_fastbin
#### 利用情形
+ 有heap leak
+ 能构造fake `heap_info` 和fake arena
+ 能单字节修改目标chunk size中的 `NON_MAIN_ARENA`
#### 利用结果
+ 向任意地址写入一个heap指针
#### 原理
只要把chunk伪装成“来自非主arena”，free时glibc就会按 `heap_info->ar_ptr` 去找arena。若这两个结构都是伪造的，那么free过程中写入fastbin链表时，目标地址就会落到你指定的fake arena字段上。
#### 利用方法
+ 先leak堆地址，计算伪造 `heap_info` 应位于哪个对齐页上
+ 在可控区域构造fake arena，并保证 `system_mem` 大于目标fastbin size
+ 让 `fake_heap_info->ar_ptr` 指向fake arena
+ 如有tcache，先填满对应size的tcache，确保free真正走fastbin
+ 单字节修改victim size，只置 `NON_MAIN_ARENA` 位，不破坏真实size
+ free victim，触发glibc把这个chunk写入fake arena的fastbin槽位

# 5-house_of_tangerine
#### 利用情形
+ 能多次正向越界到top chunk size
+ 最终还要能污染一个freed tcache chunk的next
+ safe-linking下需要heap leak
#### 利用结果
+ 不直接调用free也能制造tcache poisoning，最终实现任意地址分配
#### 原理
它本质上是tcache时代的House of Orange。先反复把top缩小并触发 `sysmalloc`，让旧top在没有显式free的情况下被 `_int_free` 送入bin；再把这些自动释放出来的chunk转进tcache，最后按普通tcache poisoning的方式把next改到目标地址。
#### 利用方法
+ 先选择一个16字节对齐的目标地址
+ 靠近top后把top size缩成页对齐的小值
+ 申请一个比当前剩余top更大的chunk，触发 `sysmalloc`，让旧top被 `_int_free`
+ 需要时再重复一轮，制造出多个可控的旧top空闲块
+ 通过后续smallbin/fastbin到tcache的迁移，把目标chunk放进tcache链
+ 计算safe-linking值并改写freed tcache chunk的next
+ 连续malloc两次，第二次返回目标地址

# 6-tcache_house_of_spirit
#### 利用情形
+ 能把某个将被free的指针改到fake chunk user area
+ fake chunk大小落在tcache范围内
+ fake chunk user area需要16字节对齐
#### 利用结果
+ 把非heap地址直接送进tcache并重新分配回来
#### 原理
tcache路径比传统fastbin版house of spirit检查更弱，不再强依赖后继fake chunk的配合。只要fake chunk本身size合法，free时就能直接进入tcache，下一次同尺寸malloc便会把它取回。
#### 利用方法
+ 先做一次正常malloc，确保allocator状态稳定
+ 在目标位置伪造一个合法tcache大小的fake chunk
+ 把程序中即将被free的指针改成指向fake chunk user area
+ 调用free，使fake chunk进入tcache
+ 再次申请同尺寸chunk，直接返回fake chunk
#### 例题
[[堆利用++#Pwn229]]
# 7-house_of_botcake
#### 利用情形
+ 只有double free，但直接tcache dup会被检测拦住
+ 能先制造overlap，再借overlap去改tcache next
+ safe-linking下需要写入poisoned next
#### 利用结果
+ 绕过tcache double free限制，最终完成任意地址分配
#### 原理
先把victim放进unsorted，再free它前面的chunk与之合并；此时victim逻辑上已经在大chunk里。接着从tcache腾出一个位置，再对这个“已经被合并掉的victim”再次free，把它重新送入tcache，于是就得到了一个与大chunk重叠的tcache节点。随后用重叠大chunk去改victim->next，即可继续做标准tcache poisoning。
#### 利用方法
+ 先申请7个同尺寸chunk，专门用于填满目标tcache
+ 再申请 `prev`、`victim(a)` 和一个padding chunk，防止向top继续合并
+ free那7个chunk，把tcache填满
+ free `a`，让victim因为tcache已满而进入unsorted
+ free `prev`，使其与victim向前合并
+ 再malloc一次同尺寸chunk，从tcache取走一个块腾出位置，然后再次free `a`
+ 从unsorted取回覆盖 `prev+a` 的大chunk，用它改写victim在tcache中的next，最后连续malloc两次得到目标地址

# 8-house_of_io
#### 利用情形
+ 仅适用于glibc2.31-2.33
+ 存在UAF到已经进入tcache的chunk
+ 该结构在 `+0x8` 处有可读写指针字段
#### 利用结果
+ 泄露并接管 `tcache_perthread_struct`
#### 原理
这些版本里，tcache entry中的 `key` 直接指向 `tcache_perthread_struct`。如果某个chunk已经free进tcache但程序仍能UAF读取它，那么就等于白拿到一根指向tcache metadata的指针，后续直接改 `counts/entries` 即可完成任意分配。
#### 利用方法
+ 申请一个在 `+0x8` 处有指针字段的结构体chunk
+ free它，让它进入tcache
+ 通过UAF读取 `+0x8` 位置，泄露 `tcache_perthread_struct` 地址
+ 选择目标size对应的bin
+ 修改该bin的 `counts[idx]` 和 `entries[idx]`
+ 再次malloc对应大小chunk，直接返回目标地址

# 9-house_of_water
#### 利用情形
+ 存在UAF或double free
+ 能控制smallbin链表的 `fd/bk`
+ 目标是拿到 `tcache_perthread_struct` 内部的fake chunk
#### 利用结果
+ 在无泄露或弱泄露条件下接管tcache metadata
#### 原理
先在tcache metadata附近布置几个smallbin chunk，再把smallbin首尾节点的 `fd/bk` 改到 `tcache_perthread_struct` 内部伪造出的fake chunk位置。清空tcache后触发smallbin出队和stash过程，glibc会把这个fake chunk当作合法smallbin成员搬进tcache，最后直接分配出来。
#### 利用方法
+ 准备 `small_start`、`relative_chunk`、`small_end` 三个smallbin chunk，并用guard chunk隔开
+ 填满对应size的tcache，确保这三个目标chunk后续会进入unsorted/smallbin而不是tcache
+ 在metadata附近伪造fake smallbin chunk，让smallbin首尾节点能指到这里
+ 释放三个smallbin chunk并触发一次大申请，把它们排序进smallbin
+ 用UAF改写 `small_start->fd` 和 `small_end->bk`，让smallbin链跨到metadata内部
+ 清空tcache并继续申请，触发smallbin把fake chunk送进tcache，最后再malloc取回这个metadata内部的fake chunk

## 扩展适用方法
+ `house_of_corrosion`，适用 `2.23-至今`，详见 [[glibc2.23/House系列#11-house_of_corrosion]]
+ `house_of_husk`，适用 `2.23-至今`，详见 [[glibc2.23/House系列#12-house_of_husk]]
+ `house_of_kauri`，适用 `2.26-2.32`，详见 [[glibc2.23/House系列#14-house_of_kauri]]
+ `house_of_muney`，适用 `2.23-至今`，详见 [[glibc2.23/House系列#16-house_of_muney]]
+ `house_of_rust`，适用 `2.26-至今`，详见 [[glibc2.23/House系列#17-house_of_rust]]
+ `house_of_crust`，适用 `2.26-2.37`，详见 [[glibc2.23/House系列#18-house_of_crust]]
+ `house_of_banana`，适用 `2.23-至今`，详见 [[glibc2.23/House系列#20-house_of_banana]]
+ `house_of_kiwi`，适用 `2.23-2.36`，详见 [[glibc2.23/House系列#21-house_of_kiwi]]
+ `house_of_emma`，适用 `2.23-至今`，详见 [[glibc2.23/House系列#22-house_of_emma]]
+ `house_of_pig`，适用 `2.23-至今`，详见 [[glibc2.23/House系列#23-house_of_pig]]
+ `house_of_obstack`，适用 `2.23-至今`，详见 [[glibc2.23/House系列#24-house_of_obstack]]
+ `house_of_apple1`，适用 `2.23-至今`，详见 [[glibc2.23/House系列#25-house_of_apple1]]
+ `house_of_apple2`，适用 `2.23-至今`，详见 [[glibc2.23/House系列#26-house_of_apple2]]
+ `house_of_apple3`，适用 `2.23-至今`，详见 [[glibc2.23/House系列#27-house_of_apple3]]
