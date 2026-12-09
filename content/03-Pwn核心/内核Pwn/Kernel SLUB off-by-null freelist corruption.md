# Kernel SLUB off-by-null freelist corruption

## 一句话结论

`Kernel SLUB off-by-null freelist corruption` 指的是：利用内核堆对象末尾的 1 字节 `\x00` 越界写，破坏相邻空闲对象中的 SLUB freelist 指针低字节，从而影响后续分配结果，制造 UAF、对象重叠或更强的读写 primitive。

## 常见叫法

- `Kernel heap off-by-null exploitation`
- `SLUB freelist corruption via off-by-null`
- `Off-by-null to UAF / overlap in SLUB allocator`
- `Kernel heap off-by-one null byte overflow`

## 前置知识

SLUB allocator 按大小管理 cache，例如：

```text
kmalloc-32
kmalloc-64
kmalloc-96
kmalloc-128
kmalloc-192
kmalloc-256
...
```

同一个 cache 里的对象大小一致。空闲对象会被组织进 freelist。关键点是：

```text
空闲对象的 freelist 指针通常存放在对象内容区域内
```

因此，如果一个已分配对象能向后越界写 1 字节，并且相邻对象处于 free 状态，就可能改写相邻 free object 中 freelist 指针的最低字节。

## 为什么 1 字节 NULL 有用

假设相邻 free object 中保存了下一个空闲对象指针：

```text
0xffff88800e8c7f90
```

off-by-null 清低字节后可能变成：

```text
0xffff88800e8c7f00
```

这样后续 `kmalloc` 可能从被篡改的位置返回对象，导致：

```text
对象重叠
UAF reclaim 错位
可控对象覆盖敏感对象
```

## 基本利用模型

```text
1. heap feng shui，让 vulnerable object 后面紧邻一个 free object
2. 触发 off-by-null，清掉相邻 free object 的 freelist 指针低字节
3. 后续 kmalloc 从被污染的 freelist 取对象
4. 让可控对象和目标对象 overlap
5. 通过 overlap 泄露地址或覆盖函数指针
```

## freelist 链表变化细化

可以把 SLUB 的 per-cache freelist 类比成 glibc 里的 fastbin/tcache 链，但它不是 glibc bin。更准确说，它是某个 cache 的空闲对象链，例如：

```text
kmalloc-128 freelist
```

空闲对象开头通常保存下一个 free object 指针。

正常状态：

```text
freelist -> A -> B -> C -> NULL
```

内存中：

```text
A[0:8] = B
B[0:8] = C
C[0:8] = NULL
```

执行 `kfree(X)` 后，SLUB 通常把 `X` 插入 freelist 头部：

```text
freelist -> X -> A -> B -> C -> NULL
```

即：

```text
X[0:8] = old_freelist_head
freelist_head = X
```

### off-by-null 污染前后

如果 `A` 的 next 指针原本是：

```text
A[0:8] = A + 0x80
```

一次 off-by-null 清低字节后可能变成：

```text
A[0:8] = A
```

链表从：

```text
freelist -> A -> A+0x80 -> ...
```

变成：

```text
freelist -> A -> A -> A -> ...
```

于是后续 `kmalloc(0x80)` 可能多次返回同一块 `A`，导致：

```text
double allocation
object overlap
UAF-like primitive
```

### 为什么 free_note() 后还要继续分配

假设：

```text
N = 原 note chunk
A = note 后面的 free object，已被污染为 A -> A
```

执行：

```c
free_note();
```

freelist 可能变成：

```text
freelist -> N -> A -> A -> ...
```

随后：

```c
msgsnd(..., 0x50, ...);
```

申请一个 `kmalloc-128` 的 `msg_msg`，通常拿到 `N`：

```text
msg_msg = N
freelist -> A -> A -> ...
```

再执行：

```c
alloc_note(0x80);
```

让：

```text
g_note = A
freelist -> A -> ...
```

再触发另一个 `kmalloc-128` 对象，例如：

```c
socket(22, AF_INET, 0); // subprocess_info
```

可能得到：

```text
subprocess_info = A
```

最终形成：

```text
g_note == subprocess_info
```

此时 `read_note()` 读到的不是普通 note 内容，而是 `subprocess_info` 的结构体内容，可用于泄露 kernel 函数指针。

## 和普通用户态 poison null byte 的区别

用户态 glibc heap 的 poison null byte 常攻击 chunk size / prev_inuse 等 metadata。

Kernel SLUB 中没有 ptmalloc 那种相邻 chunk header。它更常见的攻击面是：

```text
free object 内部的 freelist 指针
内核对象自身字段
函数指针 / ops 指针
链表指针 / size 字段
```

所以利用思路不是“改 chunk size 合并”，而是“改分配器 freelist 或目标对象字段”。

## 常用配合对象

| 对象 | 作用 |
|---|---|
| `msg_msg` | heap spray、heap leak、object overlap、构造 fake message header |
| `seq_operations` | kmalloc-32，包含函数指针，常用于 RIP control |
| `subprocess_info` | kmalloc-128，可泄露 `call_usermodehelper_exec_work`，辅助算 kernel base |
| `tty_struct` | kmalloc-1024，`ops` 可泄露/劫持 |
| `pipe_buffer` | 常用于 page-level read/write 或 dirty pipe 类技巧 |

## 典型 CTF 利用链

```text
off-by-null
-> freelist corruption
-> object overlap
-> leak kernel base / heap address
-> overwrite function pointer or ops pointer
-> kernel ROP / commit_creds
-> return to userland shell
```

## 在 Shared House 里的体现

`note.ko` 中：

```c
copy_from_user(g_note, req.buf, req.size);
g_note[req.size] = '\0';
```

检查允许：

```c
req.size <= g_size
```

因此：

```c
alloc_note(0x80);
write_note(buf, 0x80);
```

会对 `kmalloc-128` 中相邻对象写入 1 字节 `\x00`。

由于驱动只能管理一个 note chunk，所以需要借助内核原生对象：

```text
msg_msg spray
subprocess_info leak
seq_operations RIP control
```

## 调试观察点

在 GDB 中建议固定记录：

```text
module_base
g_note
g_size
off-by-null instruction
```

断在越界写指令前后：

```gdb
set $note = *(unsigned long*)g_note_addr
x/32bx $note+0x70
si
x/32bx $note+0x70
```

目标是确认：

```text
$note + allocated_size
```

被写成 `0x00`。

## 容易误解的点

- 1 字节 `\x00` 不是弱漏洞；在 SLUB freelist 指针低字节可控时非常强。
- 不是所有相邻对象都适合攻击，必须选同 cache、可喷射、可观测或可触发的对象。
- 是否能打通强依赖内核版本和配置，例如 `SLAB_FREELIST_HARDENED`、freelist randomization、KASLR、SMEP、SMAP。
- 没有越界读写不代表不能利用；可以通过 allocator 状态转换构造 UAF / overlap。

## 推荐阅读

- Vitaly Nikolenko: `CVE-2016-6187: Exploiting Linux kernel heap off-by-one`
- ptr-yudai: `ASIS CTF 2020 Quals - Shared House`
- HackTheBox: `CVE-2022-0185: A Case Study`
- Samsung KSPP: `Mitigating Heap Overflows`

## 相关概念

- [[msg_msg]]：System V message queue 对象，kernel heap spray 常用。
- [[seq_operations]]：包含函数指针的小对象，常用于控制 RIP。
- [[Kernel heap spray]]：通过 syscall 大量分配可控内核对象。
- [[Kernel ROP]]：SMEP 开启时常见的提权执行方式。
