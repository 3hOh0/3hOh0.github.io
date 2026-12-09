## kernel-only resources
内核资源
例如
`halt指令` : 停止 CPU，只能由硬件管理器（内核）执行
`in and out`: 分别用于输入输出，用于设置之间交互
`CR3寄存器`:指向页表，转换虚拟地址->物理地址,通过 `MOV` 命令访问，且只能由内核控制，控制它即可造成很多恶劣的结果
`MSR_LSTAR`:定义了 `syscall` 指令跳转的位置，使用 `wrmsr` 和 `rdmsr` 来操作

---

类似一个 OS 会追踪用户的 ID，CPU 执行过程中也会跟踪你当前的执行权限级别，这些权限级别被分成很多环,有些架构只用到了两个 **环**
而 `x86` 架构实际只用到了两个 **半环**

半个环被分成 3 个 "环":
`Ring3`:用户空间，直到现在我们正在操作的，限制非常多
`Ring2`:通常不被使用
`Ring1` :通常不被使用
`Ring0`: 内核，限制不严格，`Supervisor` 模式，在此模式下可以做任何事情甚至伤害 CPU

`monolithic kernel（单内核）` 是指运行在 `Ring0` 的二进制文件，例如 Linux,FreeBSD
`microkernel`,微内核
`hybrid kernel`

---

## Switching between rings
梗概:
1. 内核在 `Ring0` 的 `Supervisor` 模式下启动,并且设置 `MSR_LSTAR` 指向一个 `Enter Syscall` 的例程(负责处理系统调用)
2. 当用户(`Ring3`) 想要与内核进行交互会调用 ` Syscall ` 然后切换到的 ` Ring0 `,并将返回地址放在寄存器 ` rcx ` 上而非堆栈上，可以在 https://www.felixcloutier.com/x86/syscall 下看到`syscall`的伪代码
3. 当内核准备`return to`用户空间，会`calls`正确的返回指令`sysret for syscall`
    A. 特权级别切换到 `Ring3`
    B. 控制流跳转到`rcx`

## 内核与用户的关系
用户进程在低地址拥有它们的虚拟内存
内核拥有自己的虚拟内存空间，但是在**高地址**

`System calls`不会切换虚拟内存映射，但是内核内存仅切换到环`Ring0`

## Kernel Vulnerabilities
Kernel exploit 可以来自这些方向:
1. 来自网络
2. 来自用户空间: 由于`syscall and ioctl`,系统调用处理程序（内核接口)导致的
3.来自设备：例如USB硬件(https://www.pjrc.com/teensy/)

可以做到一系列的事情:
1. 在用户空间操作:
2. 获取权限来攻击系统的其他部分


