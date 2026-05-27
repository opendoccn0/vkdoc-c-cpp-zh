## 访问局部符号

```
`loc_small[0] = 42;`

4005d1: 48 b8 40 97 98 00 00 `movabs rax,0x989740`

4005d8: 00 00 00

4005db: c6 04 03 2a `mov BYTE PTR [rbx+rax*1],0x2a`
```