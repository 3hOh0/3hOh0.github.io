# gnote
## ko 模块分析

### gnote_write
```c
__int64 __fastcall gnote_write(__int64 a1, _DWORD *a2, __int64 a3)
{
  unsigned __int64 n0x10000; // rdi
  __int64 *v5; // rbx
  __int64 v6; // rax

  mutex_lock(p_lock: &lock);
  switch ( *a2 )
  {
    case 1:
      if ( (unsigned __int64)cnt <= 7 )
      {
        n0x10000 = (unsigned int)a2[1];
        v5 = &notes[2 * cnt];
        *v5 = n0x10000;
        if ( n0x10000 <= 0x10000 )
        {
          v6 = _kmalloc(n0x10000, n6291648: 6291648);
          ++cnt;
          v5[1] = v6;
        }
      }
      break;
    case 2:
      printk(_proc_gnote_created_n: "Edit Not implemented\n");
      break;
    case 3:
      printk(_proc_gnote_created_n: "Delete Not implemented\n");
      break;
    case 4:
      printk(_proc_gnote_created_n: "Copy Not implemented\n");
      break;
    case 5:
      if ( (unsigned int)a2[1] < (unsigned __int64)cnt )
        selected = (unsigned int)a2[1];
      break;
    default:
      break;
  }
  mutex_unlock(p_lock: &lock);
  return a3;
}
```
分析:
+ **case** **1**：
### gnote_read
```C
unsigned __int64 __fastcall gnote_read(__int64 a1, __int64 a2, unsigned __int64 a3)
{
  __int64 *v4; // rcx

  mutex_lock(p_lock: &lock);
  if ( selected == -1 )
  {
    mutex_unlock(p_lock: &lock);
    return 0;
  }
  else
  {
    v4 = &notes[2 * selected];
    if ( *v4 <= a3 )
      a3 = *v4;
    copy_to_user(unk: a2, unk: v4[1], unk: a3);
    selected = -1;
    mutex_unlock(p_lock: &lock);
    return a3;
  }
}
```

