# 46. 静态全局名称

当我们在文件/全局作用域内定义变量或函数时，它们默认具有*外部链接*。它们可以从其他 .c 文件/翻译单元中引用。在全局作用域中，变量和函数前面的 `static` 关键字将它们标记为仅对当前源文件/翻译单元（即声明/定义它们的单元）可见。我们说 `static` 说明符使它们具有*内部链接*。因此，我们不想与其他 .c 文件共享的全局变量应标记为 `static`。全局变量 `globalx` 和函数 `globalfn()` 都定义在 `source.c` 文件中，并且也可以从其他 `.c` 文件中引用：

```c
#include <stdio.h>
// 全局作用域
int globalx = 123;
void globalfn(void)
{
    printf("全局变量的值为: %d\n", globalx);
}
int main(void)
{
    // 局部作用域
    int localx = 456;
    globalfn();
    printf("局部变量的值为: %d\n", localx);
}
```

*输出：*

```
全局变量的值为: 123
局部变量的值为: 456
```

相反，我们可以选择静态全局声明，使我们的 `globalx` 和 `globalfn()` 全局变量仅对 `source.c` 文件/翻译单元可见：

```c
#include <stdio.h>
// 全局作用域
static int globalx = 123;
static void globalfn(void)
{
    printf("全局变量的值为: %d\n", globalx);
}
int main(void)
{
    // 局部作用域
    int localx = 456;
    globalfn();
    printf("局部变量的值为: %d\n", localx);
}
```

*输出：*

```
全局变量的值为: 123
局部变量的值为: 456
```

现在，`static` 说明符应用于我们的全局变量，使它们对其他翻译单元不可见。我们说这些名称现在具有*内部链接*，使它们仅对当前翻译单元/源文件可见。