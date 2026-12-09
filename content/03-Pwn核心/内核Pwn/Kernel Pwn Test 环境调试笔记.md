# Kernel Pwn Test 环境调试笔记

日期：2026-06-05

## 背景

本次学习围绕 `kernelpwn/test/` 目录。目标不是写 exploit，而是跑通 kernel pwn 最小调试闭环：QEMU 启动、加载 `.ko`、用户态程序触发 `ioctl`、GDB 观察 `kmalloc` / `kfree` / slab chunk。

## test 目录内容

关键文件：

- `bzImage`：Linux 5.9.18 kernel image。
- `rootfs.cpio`：测试用 initramfs/rootfs。
- `init`：启动脚本，mount 基础 fs，`insmod /home/skb/hoge.ko`，设置 `/dev/hoge` 权限，进入 root shell。
- `hoge.c`：示例 kernel module，注册 miscdevice `/dev/hoge`。
- `test.c`：用户态触发程序，打开 `/dev/hoge`，调用 `ioctl(fd, 1, 0)`，后续用 SysV `msgsnd` 做 heap spray。
- `Makefile`：module build 模板，但路径是 placeholder，不适合直接 `make`。

## QEMU 启动命令

普通运行：

```bash
qemu-system-x86_64 \
  -kernel bzImage \
  -initrd rootfs.cpio \
  -append "console=ttyS0 nokaslr oops=panic panic=1 quiet" \
  -nographic \
  -m 256M \
  -no-reboot
```

GDB 调试运行：

```bash
qemu-system-x86_64 \
  -kernel bzImage \
  -initrd rootfs.cpio \
  -append "console=ttyS0 nokaslr oops=panic panic=1 quiet" \
  -nographic \
  -m 256M \
  -no-reboot \
  -s -S
```

参数含义：

- `-s`：监听 GDB remote，默认端口 `1234`。
- `-S`：CPU 启动后暂停，等 GDB `continue`。
- `nokaslr`：关闭 KASLR，地址更稳定。
- `oops=panic panic=1`：kernel oops 后 panic，方便复现。
- `console=ttyS0 -nographic`：串口输出到当前终端。

## GDB 连接

```gdb
target remote :1234
continue
```

GDB 显示 `Continuing` 正常。此时目标机继续跑，GDB 等 breakpoint、exception、或手动 `Ctrl-C`。

## module base

在 QEMU shell 中：

```sh
cat /proc/modules
```

本次得到：

```text
hoge 16384 0 - Live 0xffffffffc0000000 (O)
```

所以 `hoge.ko` module base：

```text
0xffffffffc0000000
```

实际反汇编显示 `hoge_ioctl` 入口就在：

```text
0xffffffffc0000000
```

## ioctl 参数

`hoge_ioctl` 原型：

```c
static long hoge_ioctl(struct file *filp, unsigned int cmd, unsigned long arg)
```

x86_64 kernel 调用约定：

```text
rdi = filp
rsi = cmd
rdx = arg
```

本次触发：

```c
ioctl(fd, 1, 0)
```

所以断下时：

```text
rsi = 1
rdx = 0
```

`cmd == 1` 分支进入 `kmalloc(0x80)` 测试逻辑。

## ni/si 不可靠

本次遇到 GDB/QEMU gdbstub 在 kernel module 里 `ni`/`si` 不动或假卡住。处理方式：少用单步，多用地址断点。

例：

```gdb
tbreak *0xffffffffc0000052
continue
```

或跳过 call：

```gdb
tbreak *0xffffffffc00000bc
continue
```

## kmalloc 观察

命中：

```asm
0xffffffffc00000b7 call 0xffffffff811af7b0 <kmem_cache_alloc_trace>
```

寄存器含义：

```text
rdi = slab cache 指针
rsi = GFP flags
rdx = 0x80
```

`rdx = 0x80` 说明分配大小是 128 字节，进入 `kmalloc-128` slab。

call 返回后：

```text
rax = 0xffff88800e031980
```

这个就是新分配 kernel heap chunk。

## rep stosb

关键指令：

```asm
mov ecx, 0x80
mov rdi, rax
mov qword ptr [rsp + rbx*8], rax
mov rsi, rax
mov eax, ebp
rep stosb byte ptr [rdi], al
```

含义：

```c
ptrs[ix] = chunk;
memset(chunk, 'A', 0x80);
```

`rep stosb` 等价：

```c
while (rcx--) {
    *(uint8_t *)rdi = al;
    rdi++;
}
```

本次：

```text
rdi = chunk
al  = 0x41 ('A')
rcx = 0x80
```

所以效果：

```c
memset(chunk, 0x41, 0x80);
```

GDB 验证：

```gdb
set $chunk=0xffff88800e031980
x/80bx $chunk
x/30gx $chunk
```

观察到前 `0x80` 字节为：

```text
0x4141414141414141 ...
```

注意：`x/30gx` 会看 `30 * 8 = 0xf0` 字节，超过 `0x80` chunk。`$chunk + 0x80` 后面属于相邻对象/其他内存，不能当成本 chunk 解释。

## kfree 观察

命中：

```asm
0xffffffffc00000ff call 0xffffffff811b03b0 <kfree>
```

寄存器：

```text
rdi = 0xffff88800e031980
```

即：

```c
kfree(0xffff88800e031980);
```

释放后再看：

```gdb
set $freed=0xffff88800e031980
x/30gx $freed
```

多数内容仍是：

```text
0x4141414141414141
```

结论：`kfree` 不会自动清空用户数据。freed chunk 仍残留旧数据，这是 UAF 观察基础。

## 本次已完成闭环

```text
QEMU boot
-> init 加载 hoge.ko
-> /dev/hoge 可访问
-> test 触发 ioctl(fd, 1, 0)
-> 进入 hoge_ioctl
-> kmalloc(0x80)
-> chunk 填 'A'
-> kfree(chunk)
-> freed chunk 数据残留
```

掌握点：

- QEMU 启动 kernel pwn 环境。
- GDB remote 连接 kernel。
- `/proc/modules` 找 module base。
- 用 breakpoint 替代不稳定 single-step。
- 根据 x86_64 调用约定读 `ioctl` 参数。
- 识别 `kmem_cache_alloc_trace` / `kfree`。
- 用 `x/gx`、`x/bx` 看 kernel heap chunk。
- 理解 `rep stosb` 如何实现 `memset`。
- 理解 freed chunk 数据残留。

## 可选下一步

继续 `test.c` 第二个 `WAIT` 后的 `msgsnd` spray：

```text
kfree freed chunk
-> msg_msg spray
-> 观察 freed chunk 是否被复用
```

单个 freed chunk 不一定被复用。更稳做法是记录多个前 `0x20` 个被释放 chunk，然后 spray 后批量检查。

## 下一章建议

读：

```text
technique/modprobe_path.zh.md
```

学习目标：

```text
覆盖 modprobe_path
-> 触发 unknown binary
-> kernel 以 root 执行伪 modprobe
-> 提权
```

## 相关链接

- [[Index]]
- [[ko模块代码分析]]
