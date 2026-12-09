# 1-house_of_spirit
#### 利用情形
+ 能伪造fake chunk并执行free
#### 利用结果
+ 将非heap区域伪装成chunk
#### 原理
fake chunk满足检查后可直接进入fastbin。
#### 利用方法
+ 伪造fake chunk
+ free后再次malloc取回

# 2-house_of_einherjar
#### 利用情形
+ 存在off by null
#### 利用结果
+ 制造overlap并继续利用
#### 原理
清掉PREV_INUSE后向前合并到fake chunk。
#### 利用方法
+ 布fake chunk
+ 修改prev_size和PREV_INUSE
+ free触发合并

# 3-house_of_force
#### 利用情形
+ 能修改top chunk size
#### 利用结果
+ 近似任意地址分配
#### 原理
把top size扩成极大值后推进到目标前。
#### 利用方法
+ 修改top size
+ 大申请推进top
+ 再次malloc取回target

# 4-house_of_lore
#### 利用情形
+ 能伪造smallbin fake chunk
#### 利用结果
+ 在fake chunk附近分配chunk
#### 原理
伪造smallbin双链表并通过完整性检查。
#### 利用方法
+ 让victim进入smallbin
+ 修改bk指向fake
+ 连续malloc两次

# 5-house_of_mind_fastbin
#### 利用情形
+ 能构造fake arena并修改NON_MAIN_ARENA位
#### 利用结果
+ 向任意地址写入heap指针
#### 原理
free会把victim当成非主arena的fastbin chunk处理。
#### 利用方法
+ 构造fake arena
+ 修改victim size位
+ free触发写入

# 6-house_of_storm
#### 利用情形
+ 能同时污染unsorted和largebin
#### 利用结果
+ malloc返回任意fake chunk
#### 原理
unsorted接目标，largebin补合法字段。
#### 利用方法
+ 修改unsorted bk
+ 修改largebin指针
+ 再次malloc返回target

# 7-house_of_tangerine
#### 利用情形
+ 能修改top chunk size
+ tcache可参与后续利用
#### 利用结果
+ 在现代glibc下实现任意地址分配
#### 原理
先让旧top进入bins，再把它当作tcache投毒跳板。
#### 利用方法
+ 缩小top size
+ 申请更大chunk触发sysmalloc
+ 污染旧top链表
+ 再次malloc取回target

# 8-tcache_house_of_spirit
#### 利用情形
+ 能伪造落在tcache范围内的fake chunk
#### 利用结果
+ 将fake chunk送进tcache并重新分配
#### 原理
tcache版本对fake chunk的检查比传统fastbin更宽松。
#### 利用方法
+ 伪造fake chunk
+ free进入tcache
+ malloc取回fake chunk

# 9-house_of_botcake
#### 利用情形
+ 能double free并制造overlap
#### 利用结果
+ 绕过tcache double free限制
#### 原理
先把victim送到unsorted，再借合并和重叠重新放入tcache。
#### 利用方法
+ 填满tcache
+ 释放victim并触发合并
+ 再次释放重叠区域
+ 继续做tcache poisoning

## 扩展适用方法
+ `house_of_gods`，适用 `2.23-2.27`，详见 [[glibc2.23/House系列#4-house_of_gods]]
+ `house_of_rabbit`，适用 `2.23-2.28`，详见 [[glibc2.23/House系列#10-house_of_rabbit]]
+ `house_of_corrosion`，适用 `2.23-至今`，详见 [[glibc2.23/House系列#11-house_of_corrosion]]
+ `house_of_husk`，适用 `2.23-至今`，详见 [[glibc2.23/House系列#12-house_of_husk]]
+ `house_of_atum`，适用 `2.26-2.30`，详见 [[glibc2.23/House系列#13-house_of_atum]]
+ `house_of_kauri`，适用 `2.26-2.32`，详见 [[glibc2.23/House系列#14-house_of_kauri]]
+ `house_of_fun`，适用 `2.23-2.30`，详见 [[glibc2.23/House系列#15-house_of_fun]]
+ `house_of_muney`，适用 `2.23-至今`，详见 [[glibc2.23/House系列#16-house_of_muney]]
+ `house_of_rust`，适用 `2.26-至今`，详见 [[glibc2.23/House系列#17-house_of_rust]]
+ `house_of_crust`，适用 `2.26-2.37`，详见 [[glibc2.23/House系列#18-house_of_crust]]
+ `house_of_io`，适用 `2.26-至今`，详见 [[glibc2.23/House系列#19-house_of_io]]
+ `house_of_banana`，适用 `2.23-至今`，详见 [[glibc2.23/House系列#20-house_of_banana]]
+ `house_of_kiwi`，适用 `2.23-2.36`，详见 [[glibc2.23/House系列#21-house_of_kiwi]]
+ `house_of_emma`，适用 `2.23-至今`，详见 [[glibc2.23/House系列#22-house_of_emma]]
+ `house_of_pig`，适用 `2.23-至今`，详见 [[glibc2.23/House系列#23-house_of_pig]]
+ `house_of_obstack`，适用 `2.23-至今`，详见 [[glibc2.23/House系列#24-house_of_obstack]]
+ `house_of_apple1`，适用 `2.23-至今`，详见 [[glibc2.23/House系列#25-house_of_apple1]]
+ `house_of_apple2`，适用 `2.23-至今`，详见 [[glibc2.23/House系列#26-house_of_apple2]]
+ `house_of_apple3`，适用 `2.23-至今`，详见 [[glibc2.23/House系列#27-house_of_apple3]]
