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

# 7-house_of_roman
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

# 8-house_of_storm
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

## 扩展适用方法
+ `house_of_orange`，适用 `2.23-2.26`，详见 [[glibc2.23/House系列#7-house_of_orange]]
+ `house_of_rabbit`，适用 `2.23-2.28`，详见 [[glibc2.23/House系列#10-house_of_rabbit]]
+ `house_of_corrosion`，适用 `2.23-至今`，详见 [[glibc2.23/House系列#11-house_of_corrosion]]
+ `house_of_husk`，适用 `2.23-至今`，详见 [[glibc2.23/House系列#12-house_of_husk]]
+ `house_of_fun`，适用 `2.23-2.30`，详见 [[glibc2.23/House系列#15-house_of_fun]]
+ `house_of_muney`，适用 `2.23-至今`，详见 [[glibc2.23/House系列#16-house_of_muney]]
+ `house_of_banana`，适用 `2.23-至今`，详见 [[glibc2.23/House系列#20-house_of_banana]]
+ `house_of_kiwi`，适用 `2.23-2.36`，详见 [[glibc2.23/House系列#21-house_of_kiwi]]
+ `house_of_emma`，适用 `2.23-至今`，详见 [[glibc2.23/House系列#22-house_of_emma]]
+ `house_of_pig`，适用 `2.23-至今`，详见 [[glibc2.23/House系列#23-house_of_pig]]
+ `house_of_obstack`，适用 `2.23-至今`，详见 [[glibc2.23/House系列#24-house_of_obstack]]
+ `house_of_apple1`，适用 `2.23-至今`，详见 [[glibc2.23/House系列#25-house_of_apple1]]
+ `house_of_apple2`，适用 `2.23-至今`，详见 [[glibc2.23/House系列#26-house_of_apple2]]
+ `house_of_apple3`，适用 `2.23-至今`，详见 [[glibc2.23/House系列#27-house_of_apple3]]
