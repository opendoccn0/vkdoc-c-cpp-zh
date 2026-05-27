# `printf( "global: %d\n", global )` 的第二个参数

```
6f1: 48 8b 05 e0 08 20 00 mov rax,QWORD PTR [rip+0x2008e0]
6f8: 8b 00 mov eax,DWORD PTR [rax]
6fa: 89 c6 mov esi,eax
```