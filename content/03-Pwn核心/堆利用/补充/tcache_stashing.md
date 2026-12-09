### Def
当 `smallbin` 中存在超出 1 个的空闲块时，在分配堆块时会顺手将剩余的 `smallbin chunk` 搬进 `tcachebin` 当中，这个 **过程** 就叫做 `tcache_stashing`

### Loopholes

**Key**: `stash` 过程中会沿着 `bk` 链取 `chunk`，但是不像第一次 `smallbin unlink` 那样严格检查

简化后的逻辑:
```c
//简化逻辑
victim = last(bin);        // bin->bk
bck = victim->bk;

if (bck->fd != victim)
    error;                 // 这里只检查第一个 victim

unlink victim;
return victim;

while (tcache 未满 && smallbin 非空) {
    tc_victim = last(bin); // 继续取 bin->bk
    bck = tc_victim->bk;

    bin->bk = bck;
    bck->fd = bin;

    tcache_put(tc_victim);
}
```

可以看到后续将 `tc_victim` 放入 `tcache` 当中，但是若更改了 `tc_victim` 的 `bk` 指针，那么就会将修改后的 `bk` 指针内容当作 `tc_victim` 放入 `tcache` 当中，所以这就是 `tcache_stashing_unlink` 攻击方法的原理


