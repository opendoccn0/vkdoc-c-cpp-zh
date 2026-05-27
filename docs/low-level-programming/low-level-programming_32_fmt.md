# 调用局部函数

`local_f();`

```assembly
4005ff: 48 b8 75 f5 df ff ff movabs rax,0xffffffffffdff575

400606: ff ff ff

400609: 48 8d 04 03 lea rax,[rbx+rax*1]

40060d: ff d0 call rax
```

`return 0;`

```assembly
40060f: b8 00 00 00 00 mov eax,0x0
}
```

## 第 15 章 共享对象与代码模型

```assembly
400614: 5b pop rbx

400615: 41 5f pop r15

400617: 5d pop rbp

400618: c3 ret
```

这个例子需要仔细研究。首先，我们要分解函数序言中的不寻常代码。

```assembly
400598: 41 57 push r15

40059a: 53 push rbx

40059b: 48 8d 1d f9 ff ff ff lea rbx,[rip+0xfffffffffffffff9]
```