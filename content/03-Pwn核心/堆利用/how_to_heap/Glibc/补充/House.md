## house of corrosion[#](https://www.cnblogs.com/LynneHuan/p/17822162.html#29-house-of-corrosion)

### 漏洞成因[#](https://www.cnblogs.com/LynneHuan/p/17822162.html#%E6%BC%8F%E6%B4%9E%E6%88%90%E5%9B%A0-8)



堆溢出、`use after free`

### 适用范围[#](https://www.cnblogs.com/LynneHuan/p/17822162.html#%E9%80%82%E7%94%A8%E8%8C%83%E5%9B%B4-8)

- `2.23`——至今
- 任意大小分配
- 可以修改`global_max_fast`
- 不需要泄露地址

### 利用原理[#](https://www.cnblogs.com/LynneHuan/p/17822162.html#%E5%88%A9%E7%94%A8%E5%8E%9F%E7%90%86-8)

一个非常`tricky`的方法，可以绕过`aslr`，不需要泄露地址都能达成`rce`，可以很很多方法结合起来应用。先说利用原理：

- 使用`unsortedbin attack/largebin attack`等方法，成功修改`global_max_fast`的值为很大的值。如果使用`unsortedbin attack`，不需要泄露地址，爆破`1/16`即可
- 申请任意大小的`chunk`，这些`chunk`都会被视为`fastbin chunk`，然后利用这些`chunk`来进行读和写

此时的计算公式为：

`chunk size = (chunk addr - &main_arena.fastbinsY) x 2 + 0x20`

读原语：

- 假设对应的地址`X`上存储着`Y`，现在的目的是泄露出`Y`
- 根据偏移计算出来`chunk size`，修改`chunk A`的`size`为计算出来的值，释放`chunk A`到地址`X`处
- 此时，`A->fd`就被写入了`Y`
- 通过打印即可泄露出`Y`的信息

写原语`1`：

- 假设对应的地址`X`上存储着`Y`，现在的目的是修改地址`X`存储的`Y`为其他值
- 根据偏移计算出来`chunk size`，修改`chunk A`的`size`为计算出来的值，释放`chunk A`到地址`X`处
- 此时，`A->fd`就被写入了`Y`
- 修改`A->fd`为目标值
- 分配一次`chunk A`就可以把地址`X`存储的值为任意值

写原语`2`：

- 假设地址`X`上存储着`Y`、地址`M`上存储着`N`，现在的目的是把`N`写到地址`X`处
- 根据偏移计算`chunk size1`，先释放`chunk A`到地址`X`处，此时有地址`X`处存储`chunk A`地址，`chunk A->fd`为`Y`
- 根据偏移计算`chunk size2`，再次释放`chunk A`到地址`M`处，此时有地址`M`处存储`chunk A`地址，`chunk A->fd`为`N`
- 修正`chunk A`的大小为`chunk size1`，分配`1`次`chunk`即可使得`N`转移到地址`X`处，当然在转移的过程中可以适当的修改`N`

显然，借助写原语`2`，即可在不需要泄露地址的前提下将`__malloc_hook`等写为`one_gadget`，爆破的概率是`1/4096`。

### 相关技巧[#](https://www.cnblogs.com/LynneHuan/p/17822162.html#%E7%9B%B8%E5%85%B3%E6%8A%80%E5%B7%A7-8)

- 虽然至今都能使用`house of corrosion`，但是在`glibc-2.37`版本中，`global_max_fast`的数据类型被修改为了`int8_u`，进而导致可控的空间范围大幅度缩小。
- `house of corrosion`也可以拓展到`tcachebin`上
- 适当控制`global_max_fast`的大小，把握控制的空间范围
- 可以和`IO_FILE`结合起来泄露信息

### 利用效果[#](https://www.cnblogs.com/LynneHuan/p/17822162.html#%E5%88%A9%E7%94%A8%E6%95%88%E6%9E%9C-8)

- `glibc`上的地址泄露
- 执行`one_gadget`
## house of fishing

### 利用结果
!!! **无泄露libc作用**
!!! **任意地址分配chunk**

### 利用情形
+ glibc>=2.27 存在tcache bin
+ malloc功能:
	1. 至少能分配largebin
	2. 可分配chunk数量足够多
+ 无show功能（**若有show功能不必考虑这种house方法**)

+ 存在UAF或者至少能够修改freed chunk的 fd,bk,fd_nextsize,bk_nextsize 指针内容

### 利用方法

先来谈谈其利用了什么关键的基础Heap方法
1. **largebin** **attack**
2. **tcachebin stashing unlink**

**步骤简要**:
1. 分配并释放来填满Tcachebin(chunk至少属于smallbin)
2. 额外申请至少4个同大小的chunk并释放（中间要分配小chunk来隔离)
3. 申请1个size<chunk_size从而将剩余3个chunk 放到smallbin中
4. 利用largebin attack修改 target_addr->bk指针为largebin chunk p2
!!! 若largebin attack使用p1,p2 且size(p2)<size(p1),edit(p1)时除了将bk_nextsize设置为target_addr-0x20+0x8外，还需要将bk指针随便设置一个位置（不为NULL即可)
5. 修改smallbin中第一个chunk的bk指针为target_addr-0x10
![[PixPin_2026-05-08_19-59-20.png]]
6. 清空Tcachebin后（若有calloc则不必清空),申请chunk使剩余2个chunk进入Tcachebin，此时会从smallbin链尾通过bk指针逐个将其放入TcacheBin当中，若轮到第一个chunk进入TcacheBin中后会查找bk(此时为target_addr-0x10),则将其放入tcache bin当中，还会再往前找，之后就找到p2，随后找到p1，继续找p1->bk（所以这里不能为0，不然会出问题)
![[PixPin_2026-05-08_20-03-36 1.png]]
问题所在-> bck->fd=bin ,所以bck不能为NULL

7. 连着申请知道申请到target_addr即可

例题:[[]]