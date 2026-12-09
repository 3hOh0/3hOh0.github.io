# ko模块代码分析

这篇笔记基于 `babydriver.ko` 的 `export-for-ai/` 反编译结果整理，重点记录 Linux kernel module 构建字符设备驱动时常见的函数和调用顺序。

## 反编译入口

`export-for-ai/function_index.txt` 中导出的本模块函数一共有 7 个：

| 函数                                   |      地址 | 作用                                         |
| ------------------------------------ | ------: | ------------------------------------------ |
| `babydriver_init` / `init_module`    | `0x171` | 模块加载入口，注册字符设备、初始化 `cdev`、创建 `/dev/babydev` |
| `babydriver_exit` / `cleanup_module` | `0x282` | 模块卸载入口，销毁 device/class/cdev，释放设备号          |
| `babyopen`                           |  `0x30` | `open` 回调，分配设备 buffer                      |
| `babyread`                           | `0x130` | `read` 回调，把内核 buffer 拷贝到用户态                |
| `babywrite`                          |  `0xf0` | `write` 回调，把用户态数据拷贝到内核 buffer              |
| `babyioctl`                          |  `0x80` | `ioctl` 回调，按命令重新分配 buffer                  |
| `babyrelease`                        |   `0x0` | `release/close` 回调，释放设备 buffer             |

## 模块加载流程

`babydriver_init()` 是这个 ko 的模块加载入口，也就是 `init_module`。

核心调用顺序：

```c
alloc_chrdev_region(&babydev_no, 0, 1, "babydev");
cdev_init(&cdev_0, &fops);
cdev_0.owner = &_this_module;
cdev_add(&cdev_0, babydev_no, 1);
babydev_class = class_create(&_this_module, "babydev");
device_create(babydev_class, 0, babydev_no, 0, "babydev");
```

这是一条很典型的字符设备驱动注册链：

1. `alloc_chrdev_region` 申请设备号。
2. `cdev_init` 把 `struct cdev` 和 `struct file_operations` 绑定。
3. `cdev_add` 把字符设备注册进内核。
4. `class_create` 创建 sysfs class。
5. `device_create` 创建设备节点，使用户态能访问 `/dev/babydev`。

如果中途失败，代码会按相反方向清理：

```c
class_destroy(babydev_class);
cdev_del(&cdev_0);
unregister_chrdev_region(babydev_no, 1);
```

## 模块卸载流程

`babydriver_exit()` 是模块卸载入口，也就是 `cleanup_module`。

对应清理顺序：

```c
device_destroy(babydev_class, babydev_no);
class_destroy(babydev_class);
cdev_del(&cdev_0);
unregister_chrdev_region(babydev_no, 1);
```

理解原则：加载时先注册底层资源，再暴露用户态入口；卸载时先撤掉用户态入口，再释放底层资源。

## 常见构建函数

### `alloc_chrdev_region`

作用：动态申请字符设备号。

典型形式：

```c
alloc_chrdev_region(dev_t *dev, unsigned baseminor, unsigned count, const char *name);
```

在本题中：

```c
alloc_chrdev_region(&babydev_no, 0, 1, "babydev");
```

含义：申请 1 个名为 `babydev` 的字符设备号，结果保存到全局变量 `babydev_no`。

### `unregister_chrdev_region`

作用：释放之前申请的设备号。

在本题中：

```c
unregister_chrdev_region(babydev_no, 1);
```

它通常和 `alloc_chrdev_region` 成对出现。

### `cdev_init`

作用：初始化 `struct cdev`，把字符设备对象和 `file_operations` 表绑定。

在本题中：

```c
cdev_init(&cdev_0, &fops);
```

`fops` 决定用户态对 `/dev/babydev` 执行 `open/read/write/ioctl/close` 时，内核会调用哪些函数。

### `cdev_add`

作用：把初始化好的 `cdev` 注册到内核。

在本题中：

```c
cdev_add(&cdev_0, babydev_no, 1);
```

注册成功后，这个字符设备才真正进入 VFS 可访问路径。

### `cdev_del`

作用：从内核中删除 `cdev`。

它和 `cdev_add` 成对出现，通常在模块卸载或者初始化失败清理时调用。

### `class_create`

作用：创建设备 class，用于配合 sysfs 和 devtmpfs 生成 `/dev/xxx` 设备节点。

在本题中：

```c
class_create(&_this_module, "babydev");
```

反编译中显示为 `_class_create(&_this_module, "babydev", &babydev_no)`，这是编译/反编译后的形态，核心语义仍然是创建名为 `babydev` 的 class。

### `class_destroy`

作用：销毁 `class_create` 创建的 class。

它和 `class_create` 成对出现。

### `device_create`

作用：创建设备对象，通常最终让用户态看到 `/dev/babydev`。

在本题中：

```c
device_create(babydev_class, 0, babydev_no, 0, "babydev");
```

如果 init 脚本里再执行：

```sh
chmod 777 /dev/babydev
```

普通用户就能直接打开这个设备。

### `device_destroy`

作用：销毁 `device_create` 创建的设备对象。

它和 `device_create` 成对出现。

### `printk`

作用：内核态打印日志，类似用户态的 `printf`，常用于驱动调试。

本题中的字符串包括：

```text
device open
device release
alloc done
alloc_chrdev_region failed
cdev init failed
create class failed
create device failed
```

在题目环境里通常可以通过 `dmesg` 或串口输出观察。

### `__this_module`

作用：当前模块的 `struct module` 对象。

常见用途：

```c
cdev_0.owner = &_this_module;
class_create(&_this_module, "babydev");
```

`owner` 用来标记对象属于哪个 module，防止模块在仍被使用时被卸载。

### `__fentry__`

作用：函数入口插桩，通常来自内核 tracing/ftrace 机制。

逆向时可以忽略它，它不是业务逻辑的一部分。

## `file_operations` 表

字符设备驱动的用户态接口由 `struct file_operations` 决定。

本题 `exports.txt` 中可以看到：

```text
0x8c0:fops
0x9c0:__this_module
0x282:cleanup_module
0x171:init_module
```

`memory/000008C0--00000998.txt` 中的 `fops` 数据能看到若干函数指针：

| 指针值 | 对应函数 |
|---:|---|
| `0x9c0` | `__this_module` |
| `0x130` | `babyread` |
| `0xf0` | `babywrite` |
| `0x80` | `babyioctl` |
| `0x30` | `babyopen` |

所以大致可以还原出：

```c
static struct file_operations fops = {
    .owner = THIS_MODULE,
    .read = babyread,
    .write = babywrite,
    .unlocked_ioctl = babyioctl,
    .open = babyopen,
    .release = babyrelease,
};
```

不同内核版本的 `struct file_operations` 字段偏移可能不同，逆向时不要只背偏移，要结合符号、重定位、内存表和触发行为确认。

## 设备回调函数

### `babyopen`

反编译逻辑：

```c
babydev_struct.device_buf = kmalloc(64, GFP_KERNEL);
babydev_struct.device_buf_len = 64;
printk("device open\n");
return 0;
```

作用：打开设备时分配默认 0x40 大小的 buffer。

关键点：`device_buf` 是全局的，不是每个 fd 独立保存的私有数据。

### `babyrelease`

反编译逻辑：

```c
kfree(babydev_struct.device_buf);
printk("device release\n");
return 0;
```

作用：关闭设备时释放全局 buffer。

危险点：释放后没有把 `device_buf` 置 NULL，也没有区分不同 fd 的所有权。

### `babyioctl`

反编译逻辑：

```c
if (command == 0x10001) {
    kfree(babydev_struct.device_buf);
    babydev_struct.device_buf = kmalloc(arg, GFP_KERNEL);
    babydev_struct.device_buf_len = arg;
    printk("alloc done\n");
    return 0;
}
return -EINVAL;
```

作用：通过 `ioctl(fd, 0x10001, size)` 重新分配 buffer 大小。

反编译文件里变量名有偏差，例如把 `arg` 还原成了不清晰的 `device_buf_len_1`，读这种反编译代码时要结合函数签名：第三个参数 `arg` 才是用户传进来的 size。

### `babyread`

反编译逻辑：

```c
if (!babydev_struct.device_buf)
    return -1;
if (babydev_struct.device_buf_len > length) {
    copy_to_user(buffer, babydev_struct.device_buf, length);
    return length;
}
return -2;
```

作用：从内核 buffer 读到用户态。

相关 API：`copy_to_user`。

### `babywrite`

反编译逻辑：

```c
if (!babydev_struct.device_buf)
    return -1;
if (babydev_struct.device_buf_len > length) {
    copy_from_user(babydev_struct.device_buf, buffer, length);
    return length;
}
return -2;
```

作用：从用户态写入内核 buffer。

相关 API：`copy_from_user`。

## 用户态拷贝函数

### `copy_to_user`

方向：内核态到用户态。

典型场景：驱动实现 `read`。

```c
copy_to_user(user_buf, kernel_buf, len);
```

如果存在 UAF 或越界读，`copy_to_user` 往往会变成信息泄露入口。

### `copy_from_user`

方向：用户态到内核态。

典型场景：驱动实现 `write` 或处理 ioctl 参数。

```c
copy_from_user(kernel_buf, user_buf, len);
```

如果目标指针已经悬空、长度检查错误或对象被复用，`copy_from_user` 往往会变成内核写入口。

## 内核堆分配函数

### `kmalloc` / `__kmalloc` / `kmem_cache_alloc_trace`

作用：从内核堆分配对象。

本题中：

```c
kmalloc(64, GFP_KERNEL);
kmalloc(arg, GFP_KERNEL);
```

反编译里 `babyopen` 显示为：

```c
kmem_cache_alloc_trace(kmalloc_caches[6], 37748928, 64);
```

这是 `kmalloc(64, GFP_KERNEL)` 编译后的底层形态。

### `kfree`

作用：释放内核堆对象。

本题中 `babyrelease` 和 `babyioctl` 都会调用 `kfree(babydev_struct.device_buf)`。

安全写法一般要考虑：

```c
kfree(ptr);
ptr = NULL;
```

但只置 NULL 也不一定足够，根因仍然是对象所有权是否清晰。

## 本题的漏洞信号

这个模块的关键问题不是注册流程，而是全局状态管理：

```c
babydev_struct.device_buf
babydev_struct.device_buf_len
```

所有 fd 共享同一个 `device_buf`。因此：

1. 第一次 `open` 分配全局 buffer。
2. 第二次 `open` 覆盖同一个全局指针。
3. `close(fd2)` 会释放全局 buffer。
4. `fd1` 仍然可以通过 `read/write` 操作这块已经释放的地址。

这就是 `babydriver` 题目里的 UAF 根因。

## 逆向时的判断顺序

拿到一个 ko 后，可以按这个顺序看：

1. 看 `exports.txt`：确认 `init_module`、`cleanup_module`、`fops`。
2. 看 `imports.txt`：确认用到了哪些内核 API。
3. 看 `function_index.txt`：确认每个本地函数调用了哪些外部函数。
4. 看 `init_module`：还原设备注册流程和设备名。
5. 看 `fops`：确认用户态能触发哪些回调。
6. 看 `open/release/read/write/ioctl`：确认对象生命周期、长度检查、用户态拷贝方向。
7. 找全局变量：如果多个 fd 共享同一指针，要重点检查 UAF、double free、越界访问。

## 常见函数速查表

| 函数 | 分类 | 逆向关注点 |
|---|---|---|
| `init_module` | 模块入口 | 注册了什么设备，设备名是什么 |
| `cleanup_module` | 模块出口 | 清理顺序是否完整 |
| `alloc_chrdev_region` | 设备号 | 动态申请 major/minor |
| `unregister_chrdev_region` | 设备号 | 释放设备号 |
| `cdev_init` | 字符设备 | 绑定 `cdev` 和 `fops` |
| `cdev_add` | 字符设备 | 设备正式注册进内核 |
| `cdev_del` | 字符设备 | 删除字符设备 |
| `class_create` | sysfs/devtmpfs | 创建 class，辅助生成 `/dev/xxx` |
| `class_destroy` | sysfs/devtmpfs | 销毁 class |
| `device_create` | 设备节点 | 创建 `/dev/xxx` |
| `device_destroy` | 设备节点 | 删除 `/dev/xxx` |
| `file_operations` | 用户态入口 | 定位 `open/read/write/ioctl/release` |
| `copy_to_user` | 用户态拷贝 | 内核读/信息泄露方向 |
| `copy_from_user` | 用户态拷贝 | 内核写/覆盖方向 |
| `kmalloc` | 内核堆 | 分配大小、slab class、是否可控 |
| `kfree` | 内核堆 | 是否存在 UAF/double free |
| `printk` | 调试输出 | 设备名、错误路径、状态提示 |
| `__fentry__` | tracing | 一般不是业务逻辑，可忽略 |

## 相关链接

[[Kernel基础]]
[[Kernel ROP]]
[[Index]]