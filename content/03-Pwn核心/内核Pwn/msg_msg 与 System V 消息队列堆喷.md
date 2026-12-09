# msg_msg 与 System V 消息队列堆喷

## 一句话结论

`msgsnd()` 表面是在向 System V 消息队列发送消息，kernel pwn 中常把它当作一种可控的 kernel heap allocation primitive：通过控制消息正文长度，让内核分配指定大小的 `struct msg_msg`，从而喷射某个 `kmalloc-XX` cache。

## 基本接口

```c
int msgget(key_t key, int msgflg);
int msgsnd(int msqid, const void *msgp, size_t msgsz, int msgflg);
ssize_t msgrcv(int msqid, void *msgp, size_t msgsz, long msgtyp, int msgflg);
```

典型消息结构：

```c
struct msgbuf80 {
    long mtype;
    char mtext[0x80];
};
```

发送：

```c
qid = msgget(IPC_PRIVATE, 0666 | IPC_CREAT);
msg.mtype = 1;
memset(msg.mtext, 'M', sizeof(msg.mtext));
msgsnd(qid, &msg, 0x50, 0);
```

参数含义：

```text
qid     消息队列 ID
&msg    用户态消息结构地址
0x50    消息正文 mtext 长度，不包括 mtype
0       默认阻塞发送
```

## 为什么 msgsz=0x50 会进 kmalloc-128

内核中的 `msg_msg` 头部约为：

```text
0x30
```

传入 `msgsz = 0x50` 时，实际对象大小约为：

```text
0x30 + 0x50 = 0x80
```

因此会进入：

```text
kmalloc-128
```

这正好可以和：

```c
kmalloc(0x80, GFP_KERNEL)
```

分到同一个 SLUB cache。

## msg_msg 头部特征

内存中常见布局：

```text
+0x00 list.next
+0x08 list.prev
+0x10 m_type
+0x18 m_ts
+0x20 next
+0x28 security
+0x30 mtext[]
```

如果喷射内容为 `'M'`，GDB 中可能看到：

```text
+0x10 = 1
+0x18 = 0x50
+0x30 = 0x4d4d4d4d4d4d4d4d
```

## 在利用中的作用

`msgsnd(qid, &msg, 0x50, 0)` 的利用意义不是通信，而是：

```text
申请一个 kmalloc-128 的 msg_msg 对象
```

它可用于：

```text
heap spray
占坑
消耗 freelist
reclaim UAF chunk
制造 object overlap
泄露 heap pointer
构造 fake msg_msg header
```

## 在 Shared House 中的作用

对于 `note.ko`：

```c
alloc_note(0x80);
write_note(payload, 0x80); // off-by-null
free_note();
msgsnd(qid, &msg, 0x50, 0);
```

如果 `free_note()` 将原 note chunk 放回 `kmalloc-128` freelist 头部，那么随后的 `msgsnd()` 很可能让 `msg_msg` reclaim 原 note chunk。

后续再配合被污染的 freelist：

```text
alloc_note(0x80)
socket(22, AF_INET, 0)
```

可能制造：

```text
g_note == subprocess_info
```

从而通过 `read_note()` 泄露 `subprocess_info` 中的 kernel 函数指针。

## 相关概念

- [[Kernel SLUB off-by-null freelist corruption]]
- [[Kernel heap spray]]
- [[seq_operations]]
- [[subprocess_info]]
