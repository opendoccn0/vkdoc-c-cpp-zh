# 访问全局符号

```
glob_small[0] = 42;

4005af: 48 b8 e8 ff ff ff ff movabs rax,0xffffffffffffffe8

4005b6: ff ff ff

4005b9: 48 8b 04 03 mov rax,QWORD PTR [rbx+rax*1]

4005bd: c6 00 2a mov BYTE PTR [rax],0x2a
```