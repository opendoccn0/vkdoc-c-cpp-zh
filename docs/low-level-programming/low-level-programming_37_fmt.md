# 调用全局函数

调用`global_f()`。

```
4005ed: 49 89 df mov r15,rbx
4005f0: 48 b8 56 f5 df ff ff movabs rax,0xffffffffffdff556
4005f7: ff ff ff
4005fa: 48 01 d8 add rax,rbx
4005fd: ff d0 call rax
```

## 15.10.6 中型 PIC 代码模型

中型代码模型，与非 PIC 代码一样，是大型和小型代码模型的混合体。

我们可以将其视为小型 PIC 代码模型，并额外添加了独立存在的大型数组。

```c
int main(void) {
    40057a: 55 push rbp
    40057b: 48 89 e5 mov rbp,rsp
}
```