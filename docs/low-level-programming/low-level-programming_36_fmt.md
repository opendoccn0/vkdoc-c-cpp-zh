# 调用局部函数

`local_f();`

```
4005ff: 48 b8 75 f5 df ff ff movabs rax,0xffffffffffdff575
400606: ff ff ff
400609: 48 8d 04 03 lea rax,[rbx+rax*1]
40060d: ff d0 call rax
```

调用全局函数的方式则更为传统。使用其 `PLT` 条目，该条目的地址也计算为相对于已知 `GOT` 位置的固定偏移量。