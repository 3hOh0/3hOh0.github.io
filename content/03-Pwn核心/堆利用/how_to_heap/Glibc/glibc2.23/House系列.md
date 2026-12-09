# 1-house_of_spirit
#### 利用情形
+ 已知目标地址
+ 能在非heap区域布置两个连续fake region
#### 利用结果
+ 把stack/bss上的fake chunk当成正常chunk重新分配回来
#### 原理
传统house of spirit依赖fastbin路径。只要fake chunk本身size合法，后继fake region的size也能通过基本检查，glibc就会接受这次free，并把这块不属于heap的内存挂进fastbin。
#### 利用方法
+ 在目标内存中伪造两个连续的fake region：前一个是真正想取回的chunk，后一个只用于通过next chunk大小检查
+ 让fake chunk的user area满足16字节对齐，并把size设成合法fastbin size
+ 后继fake region也写入一个看起来合法的size
+ 调用 `free(fake_chunk_user_ptr)`，让它进入fastbin
+ 重新申请同尺寸chunk，返回的就是fake chunk

# 2-house_of_einherjar
#### 利用情形
+ 存在off by null
+ 有heap leak，能精确布置fake chunk
#### 利用结果
+ 先制造overlap，再继续把链表打到任意地址
#### 原理
off by null的核心是清掉后继chunk size中的 `PREV_INUSE`，骗glibc相信前方存在空闲chunk。只要提前把前方fake chunk的 `fd/bk` 布置成自指并写好 `prev_size`，free后继chunk时就会向前错误合并到fake chunk。
#### 利用方法
+ 在已知位置提前准备fake chunk，并让 `fd=bk=fake_chunk` 以通过unlink检查
+ 申请相邻chunk `b` 和 `c`，使 `c` 的size低字节可被null覆盖
+ 用off by null清掉 `c.size` 中的 `PREV_INUSE`
+ 在 `b` 尾部写入假的 `prev_size`，让它指向fake chunk
+ free `c`，触发向前合并到fake chunk
+ 再从合并后的大chunk重新分配，得到与原chunk重叠的区域
#### 例题
[[堆利用++#Pwn230]]
# 3-house_of_force
#### 利用情形
+ 能修改top chunk size
+ 若直接照PoC覆盖GOT，需要目标程序关闭RELRO
#### 利用结果
+ 通过推进top chunk实现近似任意地址分配
#### 原理
把top chunk size改成极大值后，glibc会认为wilderness永远够大，从而不走mmap。此时只要精确计算一次超大malloc的请求值，就能把top推进到目标地址前，下一次分配就会直接落到目标位置。
#### 利用方法
+ 先申请一个靠近top的chunk，并定位top chunk头部
+ 越界把top chunk的size改成 `-1`
+ 计算 `evil_size = target - old_top - 4*sizeof(long)` 一类的偏移
+ 申请这个 `evil_size`，把top推进到目标地址前
+ 再申请一个小chunk，返回地址就会直接落在目标位置

# 4-house_of_gods
#### 利用情形
+ 仅适用于glibc<2.27
+ 需要heap/libc leak、unsorted chunk UAF和arena相关结构伪造
#### 利用结果
+ 劫持线程arena，后续malloc都在fake arena上执行
#### 原理
核心不是单次任意分配，而是通过binmap chunk和unsorted bin attack逐步改写 `main_arena.next`、`system_mem`、`narenas` 等关键字段。之后再连续触发arena选择逻辑，让线程切到你准备好的fake arena。
#### 利用方法
+ 先用smallbin/fastbin布局制造一个能覆盖 `main_arena` 部分字段的binmap chunk
+ 通过UAF改写unsorted chunk的 `bk`，触发一次定向写
+ 把 `main_arena.next` 改到fake arena附近，同时把 `system_mem`、`narenas` 等调到可用状态
+ 连续触发arena复用/切换逻辑
+ 让线程最终切到fake arena，后续分配全部由fake arena控制

# 5-house_of_lore
#### 利用情形
+ 能改写smallbin victim的 `bk`
+ 能在stack上准备两个fake chunk
#### 利用结果
+ smallbin分配直接返回到stack上的fake chunk
#### 原理
smallbin分配时不仅会检查 `bck->fd == victim`，下一次继续分配时还会检查新的smallbin尾部结构。因此PoC通常在栈上准备两个fake chunk：第一个用于通过当前unlink检查，第二个用于构成后续仍然看起来合法的小bin回路。
#### 利用方法
+ 在stack上准备 `fake1/fake2`，让 `fake1->fd = victim`，`fake1->bk = fake2`，`fake2->fd = fake1`
+ 申请一个smallbin大小的victim，并让它通过unsorted排序进入smallbin
+ 改写 `victim->bk = fake1`
+ 第一次同尺寸malloc先取回真实victim，同时smallbin尾指向栈上的fake chunk
+ 第二次同尺寸malloc时，glibc会把 `fake1` 当作合法smallbin chunk返回

# 6-house_of_mind_fastbin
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
+ 单字节修改victim size，只置 `NON_MAIN_ARENA` 位，不破坏真实size
+ free victim，触发glibc把这个chunk写入fake arena的fastbin槽位

# 7-house_of_orange
#### 利用情形
+ 仅适用于glibc2.23~2.25这类老版本
+ 能溢出到top chunk和旧top所在区域
+ 需要heap/libc leak
#### 利用结果
+ 劫持 `_IO_list_all` 并最终触发 `system("/bin/sh")`
#### 原理
先把top缩成页对齐且保留 `PREV_INUSE` 的小值，再申请更大的chunk，迫使 `sysmalloc` 扩堆并把旧top作为unsorted chunk释放。随后篡改旧top的 `bk`，利用unsorted bin attack把 `_IO_list_all` 改成指向伪造FILE结构；最后再通过一次堆错误触发abort，让 `_IO_flush_all_lockp` 遍历这条伪造链并调用你布置的函数指针。
#### 利用方法
+ 先申请一个靠近top的大chunk，并把top size改成页对齐的小值，如带 `PREV_INUSE` 的 `0xc01`
+ 再申请一个更大的chunk，触发 `sysmalloc`，使旧top进入unsorted bin
+ 根据旧top残留的 `fd/bk` 计算 `_IO_list_all` 地址，并把旧top的 `bk` 改成 `_IO_list_all-0x10`
+ 在旧top区域伪造FILE结构：开头写 `/bin/sh`，并把chunk size调整到后续会被整理进smallbin的值
+ 伪造 `_mode`、`_IO_write_ptr/_IO_write_base` 和fake vtable，使 `_IO_OVERFLOW` 指向 `system` 或等价函数
+ 再次触发一次malloc错误，进入abort路径，最终调用伪造FILE上的函数指针

# 8-house_of_roman
#### 利用情形
+ 适用于老版本
+ 能做相对覆写
+ 能组合fastbin与unsorted bin攻击
#### 利用结果
+ 在弱泄露甚至无完整泄露场景下逐步逼近 `__malloc_hook`
#### 原理
核心不是单一bin，而是一套组合拳：先让fastbin链逐步逼近带有libc指针残留的区域，再把这个libc指针继续相对改到 `__malloc_hook-0x23` 这类可伪造chunk头的位置。接着再用unsorted bin attack把 `main_arena` 附近的值写进去，最后继续相对覆写成 `system/one_gadget`。
#### 利用方法
+ 先做heap feng shui，让fastbin中出现一个能间接接触libc指针残留区域的chunk
+ 通过相对覆写把fastbin链改到该残留区域
+ 继续部分覆盖，把可分配位置逼近 `__malloc_hook-0x23`
+ 通过连续fastbin分配取回落在 `__malloc_hook` 附近的fake chunk
+ 再准备一个unsorted chunk，利用它把 `main_arena` 附近的值写到 `__malloc_hook` 一带
+ 最后再用已有的近邻写原语把它修正成 `system` 或 `one_gadget`

# 9-house_of_storm
#### 利用情形
+ 能同时改写unsorted bin chunk和largebin chunk
+ 已知目标地址，且能控制目标附近伪造chunk字段
#### 利用结果
+ 让malloc返回任意fake chunk
#### 原理
unsorted bin负责把目标地址接入分配链，largebin负责给目标补出“像合法chunk”的元数据。两者配合后，glibc会把原本不是chunk的地址错当成可分配chunk返回。
#### 利用方法
+ 准备一个unsorted bin chunk和一个largebin chunk，并用guard chunk防止合并
+ 改写unsorted chunk的 `bk = target-0x10`
+ 再改写largebin chunk的相关指针，使插入排序时能把堆地址错位写到目标处，伪造出合法size
+ 触发largebin插入和unsorted取块
+ 再次按对应大小malloc，glibc就会把target当成合法chunk返回

# 10-house_of_rabbit
#### 利用情形
+ 能控制fastbin chunk的 `fd` 或 `size`
+ 能触发 `malloc_consolidate`
+ 目标版本在 `2.23-2.28` 一类老版本
#### 利用结果
+ 把任意地址附近伪装成 bin 中的可分配 chunk
#### 原理
核心不是某个单独 bin，而是利用 `malloc_consolidate` 会把 fastbin 中的 chunk 取出并整理到 unsorted/smallbin/largebin。只要你把 fastbin 链污染到目标附近，并让 fake chunk 通过必要检查，后续整理流程就会把这个伪造地址纳入分配体系。
#### 利用方法
+ 先准备一个 fastbin victim 并释放，使其进入 fastbin
+ 通过 UAF 或溢出修改 victim 的 `fd` 或相关 `size`
+ 在目标地址附近伪造 fake chunk，确保不会在整理过程中立即崩溃
+ 触发 `malloc_consolidate`
+ 让 fake chunk 被送入后续 bin 中，再申请对应大小把它取回

# 11-house_of_corrosion
#### 利用情形
+ 能用 unsortedbin/largebin 等方法改写 `global_max_fast`
+ 目标程序允许任意大小 chunk 分配
+ 更适合老版本到中版本 glibc
#### 利用结果
+ 把本不属于 fastbin 的 chunk 也当成 fastbin 处理，构造读写原语
#### 原理
`global_max_fast` 决定了多大以内的 chunk 会走 fastbin。只要把它改大到异常范围，很多本来不该进 fastbin 的 chunk 就会被当成 fastbin chunk 操作，于是可以利用 fastbin 的单链行为把任意地址上的值转成“堆指针读写”。
#### 利用方法
+ 先通过其他 bin 攻击改大 `global_max_fast`
+ 计算目标地址与 `main_arena.fastbinsY` 的相对偏移
+ 伪造 chunk 的 `size`，让它被 free 到目标地址对应的 fastbin 槽位
+ 再通过分配/修改 `fd` 的方式，把任意地址上的值读出来或改写掉

# 12-house_of_husk
#### 利用情形
+ 能改写 `__printf_arginfo_table` 或 `__printf_function_table`
+ 程序会触发格式化字符串解析
#### 利用结果
+ 借助 `printf` 内部回调机制执行任意函数指针
#### 原理
glibc 在解析自定义格式化占位符时，会查询 `__printf_arginfo_table` 和 `__printf_function_table`。只要把这些全局表打到可控内存，再触发一次特定格式的 `printf`，glibc 就会把你写进去的函数指针当成回调执行。
#### 利用方法
+ 通过 largebin attack 等手段把 `__printf_arginfo_table` 或 `__printf_function_table` 改到可控 chunk
+ 在可控 chunk 中按目标占位符序号布置函数指针
+ 触发一次对应占位符的 `printf`
+ 让 glibc 调用到你布置的回调，实现控制流劫持

# 13-house_of_atum
#### 利用情形
+ `2.26-2.30` 一类早期 tcache 版本
+ 能编辑已 free 的 tcache chunk
+ 可以控制 `next` / `key`
#### 利用结果
+ 重新拿到 chunk 头附近区域，进一步修改原 chunk 的 `prev_size/size`
#### 原理
该技巧利用 tcache 与 fastbin 的衔接边界。通过把某个已 free chunk 反复送入 tcache/fastbin，并在合适时机修改其链表指针，可以把分配结果引到原 chunk 头之前，从而改写 chunk 元数据本身。
#### 利用方法
+ 先申请并释放一个 fastbin 范围 chunk 到 tcache
+ 继续释放/申请，制造它再次出现在 fastbin 的机会
+ 污染 `next` 指针到原 chunk 头部之前
+ 再次分配，把返回值落到 `chunk-0x10` 一类位置
+ 直接修改该 chunk 的 `prev_size/size`

# 14-house_of_kauri
#### 利用情形
+ 存在堆溢出
+ 可以改 tcache chunk 的 `size`
+ 常见于 `2.26-2.32`
#### 利用结果
+ 让同一个物理 chunk 被挂到错误大小的 tcache bin
#### 原理
这是一个很偏 tcache 基础的技巧：通过改 free chunk 的 `size`，让它在后续被当成另一种大小的 tcache chunk 处理。最终同一块物理内存可以从不同大小类被取回，给后续重叠和元数据利用做准备。
#### 利用方法
+ 释放目标 chunk 到 tcache
+ 修改它头部的 `size` 为另一个合法大小类
+ 再触发一次 free/alloc，让它进入错误大小的 tcache bin
+ 以后按两种不同大小申请，都可能间接作用到同一物理区域

# 15-house_of_fun
#### 利用情形
+ 能做 largebin attack
+ 目标版本在 `2.23-2.30`
#### 利用结果
+ 向任意地址写一个 largebin chunk 的地址
#### 原理
严格说它更像一条 largebin attack 的包装名字。核心还是利用 largebin 插入排序时对 `fd_nextsize/bk_nextsize` 的写入，把一个堆地址写到目标位置。
#### 利用方法
+ 准备两个 largebin chunk，控制其大小关系
+ 让其中一个先进入 largebin
+ 改写它的 `bk_nextsize`
+ 再让另一个 chunk 入链，触发 largebin 排序写入
+ 目标地址获得一个堆指针

# 16-house_of_muney
#### 利用情形
+ 能分配走 `mmap` 的大 chunk
+ 能修改 mmap chunk 的大小
#### 利用结果
+ 回收并重新占据 libc 上方或其他 mmap 区，进而控制符号表/重定位附近区域
#### 原理
该方法利用的是 `mmap` 区域与 libc 映射通常相邻的事实。若把一个 mmap chunk 的 size 改大，free 时会把相邻映射一并 `munmap`，随后再申请更大的 mmap chunk，就能重新占据被释放掉的那片区域。
#### 利用方法
+ 申请一个足够大的 mmap chunk，使其映射到 libc 上方附近
+ 修改它的 `size`，扩大到覆盖目标映射范围
+ free 该 chunk，触发更大范围的 `munmap`
+ 再申请相同或更大的 mmap chunk，把那片区域重新拿回来
+ 借此改写原本属于其他映射的数据

# 17-house_of_rust
#### 利用情形
+ 能做 tcache stash unlinking
+ 能做 largebin attack
+ 目标版本一般是 `2.26+`
#### 利用结果
+ 最终接管 `tcache_perthread_struct`，实现任意地址分配
#### 原理
这是一条组合链：先利用 `tcache stash unlinking` 把 smallbin 路径引到 tcache metadata 附近，再借 largebin attack 补出合法地址或关键指针，最终把 `tcache_perthread_struct` 内部区域当成 chunk 分配出来。
#### 利用方法
+ 准备一条会触发 smallbin->tcache stash 的 smallbin 链
+ 改写 smallbin 尾部或 `bk` 指针到 metadata 附近
+ 再用 largebin attack 写入必要的合法堆地址
+ 触发 stash，把 metadata 附近的 fake chunk 送进 tcache
+ 重新 malloc，拿到 `tcache_perthread_struct` 内部区域

# 18-house_of_crust
#### 利用情形
+ 能先完成 house of rust 风格的 metadata 控制
+ 能进一步改 `global_max_fast`
#### 利用结果
+ 在拿到 tcache metadata 后，把 fastbin/largebin 组合成更强的任意写原语
#### 原理
可以把它理解成 `house of rust + house of corrosion`。先通过 rust 路线拿到 tcache metadata 或更高层控制，再通过腐蚀 `global_max_fast` 的方式把更多 chunk 拉进 fastbin 逻辑，最终扩大读写范围。
#### 利用方法
+ 先通过 house of rust 路线控制 `tcache_perthread_struct`
+ 再构造写入，把 `global_max_fast` 调大
+ 让更多 chunk 走 fastbin
+ 继续用 fastbin 风格原语写目标地址或控制 stderr 等结构

# 19-house_of_io
#### 利用情形
+ 能控制 `tcache_perthread_struct`
+ 程序后续还会走 `malloc/free`
#### 利用结果
+ 直接操控 tcache entries，完成任意地址分配
#### 原理
本质上是围绕 `tcache_perthread_struct` 的攻击。只要把这个结构整体或局部重新作为 chunk 分配回来，就能直接修改 `entries[]` 和计数数组，让任何目标地址被下一次 `malloc` 返回。
#### 利用方法
+ 先通过 UAF、metadata poisoning 或其他方法拿到 `tcache_perthread_struct` 的可写能力
+ 选择目标大小类，改写其 `entries[idx]`
+ 视版本需要调整 `counts/num_slots`
+ 再次 malloc 对应大小，直接分配到目标地址

# 20-house_of_banana
#### 利用情形
+ 能做至少一次 largebin attack
+ 程序最终会执行 `exit`
#### 利用结果
+ 劫持 `_dl_fini` / `link_map` / fini_array 触发任意函数调用
#### 原理
exit 过程中，动态链接器会遍历 `link_map` 并调用各个模块的 fini 逻辑。只要通过 largebin attack 等方式改写 `link_map`、`l_addr`、`DT_FINI_ARRAY` 等关键字段，就能让程序在退出时调用你布置的函数指针。
#### 利用方法
+ 先用 largebin attack 把关键 `link_map` 指针改到可控区域
+ 伪造 `l_addr` 或 fini_array 指向你的 fake 数组
+ 让程序执行 `exit`
+ `_dl_fini` 过程中自动调用你布置的地址

# 21-house_of_kiwi
#### 利用情形
+ 程序会在 `malloc` 断言失败后走 `__malloc_assert`
+ 能修改 stderr 或相关 IO 结构
#### 利用结果
+ 借助 `fprintf/fflush` 等 IO 路径劫持控制流
#### 原理
老版本 glibc 的 `__malloc_assert` 会走 `fxprintf` / `fflush(stderr)`。若你提前控制了 stderr 或其 vtable/相关字段，那么只要制造一次堆断言失败，就能把控制流导向 IO 利用链。
#### 利用方法
+ 先修改 stderr 指针或其关键字段
+ 布置 fake FILE / fake jumps
+ 故意触发一次 `malloc` 断言失败
+ 在 `fxprintf/fflush` 流程中调用到你布置的函数指针

# 22-house_of_emma
#### 利用情形
+ 能做两次 largebin attack，或多次任意地址写堆指针
+ 程序会触发 `_IO_cookie_jumps` 一类回调
#### 利用结果
+ 借助 `_IO_cookie_file` 中的函数指针实现任意调用
#### 原理
`_IO_cookie_jumps` 路径里存在可控回调函数指针，例如 `read/write/seek/close`。只要通过堆利用把相关 cookie 结构和 callback 指针改成可控值，并满足指针保护/解密条件，就能在触发 IO 操作时跳到任意函数。
#### 利用方法
+ 先通过 largebin attack 等方式把 `_IO_cookie_file` 相关字段改到可控区域
+ 按需构造 cookie 和 callback
+ 解决 pointer guard / 指针加密问题
+ 触发一次 cookie 流操作，让 libc 调用你的回调

# 23-house_of_pig
#### 利用情形
+ 能控制较大 free chunk 的链表指针
+ 能构造与 IO / stderr 相关的后续利用
#### 利用结果
+ 组合多个大块链表原语，最终劫持控制流
#### 原理
该方法更偏组合型，核心不在单一语句，而在于先制造重叠或把堆指针写入目标，再借助标准 IO / malloc / free 相关结构继续放大成果，最终打到控制流。
#### 利用方法
+ 先通过大块链表攻击拿到 overlap 或堆指针写原语
+ 再把目标打到 IO / stderr / hook 一类结构附近
+ 修补必要字段以通过检查
+ 触发对应函数调用路径实现控制流劫持

# 24-house_of_obstack
#### 利用情形
+ 能触发 `_IO_obstack_jumps` 相关路径
+ 能修改对应 FILE / obstack 结构
#### 利用结果
+ 借助 obstack 的 IO 回调执行任意函数
#### 原理
这是围绕 `_IO_obstack_jumps` 的一条 IO 利用链。只要 fake FILE 和 obstack 对象被布置正确，并让程序触发对应的 flush/overflow 等动作，就能借现成的 jumps 表走到你想要的函数。
#### 利用方法
+ 先把 fake FILE 与 fake obstack 结构布置在可控内存中
+ 修正 `_mode`、buffer、lock、vtable 等必要字段
+ 让程序执行一次会调用 `_IO_obstack_jumps` 的动作
+ 在 jumps 处理过程中跳到目标函数

# 25-house_of_apple1
#### 利用情形
+ 能控制 FILE 结构的一部分字段
+ 目标 glibc 版本仍保留可利用的 IO 路径
#### 利用结果
+ 通过 Apple 系列技巧劫持 IO 执行链
#### 原理
Apple 系列本质是现代 glibc 下针对 FILE / wide_data / codecvt / jump table 等结构的细分 IO 利用路线。Apple1 更偏基础版本，重点在于找到一条仍然能把控制流引到函数指针的 IO 子路径。
#### 利用方法
+ 先准备 fake FILE 结构
+ 控制与 Apple1 路径相关的字段
+ 触发一次对应的 IO 行为
+ 借回调或表项跳到目标函数

# 26-house_of_apple2
#### 利用情形
+ 与 Apple1 类似，但控制字段和触发路径有所不同
#### 利用结果
+ 在较新 glibc 中继续利用 FILE 相关结构获得控制流
#### 原理
Apple2 是对 Apple1 的变体或扩展，主要区别在于使用的 IO 内部字段和调用路径不同，目的是适配更多版本下的保护机制或检查变化。
#### 利用方法
+ 先布置 fake FILE / 相关子结构
+ 按 Apple2 需要的字段修正内存布局
+ 触发对应 IO 操作
+ 让控制流走到可控函数指针

# 27-house_of_apple3
#### 利用情形
+ 仍能触发 FILE 相关内部处理流程
+ 可以控制足够多的 IO 结构字段
#### 利用结果
+ 作为 Apple 系列的进一步变体，完成任意函数调用
#### 原理
Apple3 继续沿着 FILE / wide_data / codecvt 等路线做文章，目标仍是借 glibc 内部复杂 IO 路径中的函数指针或回调拿到控制流，属于 IO 利用链细化后的版本。
#### 利用方法
+ 先构造满足版本检查的 fake FILE 结构
+ 再补齐 Apple3 需要的辅助子结构
+ 触发相应的 IO 处理流程
+ 执行你布置的函数指针

# 28-house_of_prime
#### 利用情形
+ 适用于非常老的堆利用背景知识补充
+ 需要两次 free 和可控 size
#### 利用结果
+ 修改 fastbin / `max_fast` 相关阈值，为后续任意写铺路
#### 原理
Prime 是较早期 Malloc Maleficarum 体系里的技巧之一，核心思路是通过伪造 chunk size 和 free 行为，影响 allocator 对 fastbin 上限或链表的判断，从而让本不该进入 fastbin 的东西进入错误路径。
#### 利用方法
+ 准备两个可控 size 的 chunk 并 free
+ 利用错误 size 影响 fastbin 处理
+ 改写或扩大 `max_fast` 一类阈值
+ 再继续利用被放大的 fastbin 原语

# 29-house_of_fishing
#### 利用情形
+ 常见于现代题目或扩展 writeup 名称
+ 通常是在缺少传统 leak 的场景下，用组合原语“钓”出目标地址或控制块
#### 利用结果
+ 借助多块布局与链表污染，把目标指针或控制块引到可利用位置
#### 原理
这不是 how2heap 官方主线里的经典名字，更像一道题或一类题的命名总结。其核心思想通常是：通过有限原语逐步把目标块、目标指针或元数据“钓”到攻击者能继续操作的位置，再接任意分配或任意写。
#### 利用方法
+ 先通过现有原语制造可重复利用的 chunk 布局
+ 逐步把目标链表节点或元数据块引到可控区域
+ 再结合 leakless / poisoning / largebin 等技术完成最终利用
