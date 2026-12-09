1. CTF Wiki kernel pwn
   
   https://ctf-wiki.org/pwn/linux/kernel-mode/
   这是最接近“从零到各种攻击方法分类”的中文资料。
2. lkmidas kernel pwn 系列
   
   https://lkmidas.github.io/posts/20210123-linux-kernel-pwn-part-1/
   非常适合从零开始，讲得比较系统。
3. ptr-yudai kernel exploit tech
   
   https://ptr-yudai.hatenablog.com/
   偏进阶，很多 CTF kernel 技巧总结得很好。
4. syst3mfailure kernel exploitation
   
   https://syst3mfailure.io/
   也有不错的 kernel exploitation 文章。
5. how2heap 的 kernel 版替代品
   
   没有完全等价的官方项目，但可以搜这些关键词：
   kernel pwn cheatsheet
   linux kernel exploitation techniques
   kernel exploitation ctf examples
   kernel pwn notes github
推荐你按这个路线学，比较像 heap 的分类方式：
一、基础环境
6. QEMU 启动 kernel 题目
7. initramfs/rootfs 解包和打包
8. bzImage、vmlinux、System.map
9. gdb 远程调试 kernel
10. ko 驱动加载和交互
11. dmesg、/proc/kallsyms、/dev/xxx
二、最基础利用链
12. 栈溢出
13. ret2usr
14. commit_creds(prepare_kernel_cred(0))
15. 保存用户态寄存器
16. swapgs_restore_regs_and_return_to_usermode
这是 kernel pwn 里的“hello world”。
三、保护机制
17. KASLR
18. SMEP
19. SMAP
20. KPTI
21. stack canary
22. FG-KASLR
23. CONFIG_SLAB_FREELIST_RANDOM
24. CONFIG_SLAB_FREELIST_HARDENED
四、常见攻击面
25. /dev/xxx 字符设备
26. ioctl
27. read/write
28. mmap
29. procfs
30. seq_file
31. netlink
32. eBPF
33. io_uring
34. filesystem
五、常见漏洞类型
35. kernel stack overflow
36. kernel heap overflow
37. UAF
38. double free
39. OOB read/write
40. race condition
41. arbitrary read/write
42. NULL pointer dereference
43. integer overflow
44. uninitialized object
六、常见利用目标
45. 覆盖函数指针
46. 覆盖 modprobe_path
47. 覆盖 cred
48. 覆盖 tty_struct
49. 覆盖 seq_operations
50. 覆盖 file_operations
51. 覆盖 pipe_buffer
52. 覆盖 msg_msg
53. 覆盖 sk_buff
54. ROP/JOP 到 commit_creds
七、常见利用技术
55. ret2usr
56. kernel ROP
57. modprobe_path 劫持
58. cred 结构体覆盖
59. tty_struct 劫持
60. seq_operations 劫持
61. pipe_buffer 任意文件写
62. msg_msg 堆喷
63. userfaultfd 卡页制造 race
64. FUSE 卡页制造 race
65. setxattr 堆喷
66. sendmsg / socket 堆喷
67. timerfd / eventfd 对象利用
68. cross-cache attack
69. Dirty Pipe
70. Dirty COW
71. eBPF verifier bug
我建议你的学习顺序是：
72. 先学 ret2usr
   
   不开 SMEP/SMAP/KPTI，只练最基础的控制 RIP。
73. 再学 kernel ROP
   
   开 SMEP 后不能跳用户态 shellcode，要用 kernel gadget。
74. 再学 KASLR bypass
   
   学信息泄露、/proc/kallsyms、dmesg、对象地址泄露。
75. 再学 modprobe_path
   
   这是 CTF kernel pwn 里最经典、最容易理解的任意写利用目标。
76. 再学 cred 覆盖
   
   直接把当前进程的 uid/gid 改成 0。
77. 再学 UAF + heap spray
   
   对象复用是 kernel pwn 的核心。
78. 再学常见对象
   
   tty_struct、seq_operations、msg_msg、pipe_buffer。
79. 最后学真实 CVE
   
   Dirty COW、Dirty Pipe、io_uring、eBPF。

80. [[ko模块代码分析]]


81. [[Kernel Pwn Test 环境调试笔记]]


82. [[Kernel H Exp 速查表]]
