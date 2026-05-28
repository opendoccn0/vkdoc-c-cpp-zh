# 33. C11 标准简介

C11 标准，正式名称为`ISO/IEC 9899:2011`，是于 2011 年底采用的一项 C 标准。C11 标准取代了 C99 标准，随后又被 C17 标准所取代。C11 为 C 语言和 C 标准库引入了新特性，并修改了一些现有特性。这里，我们讨论其中一些值得注意的特性。

## 33.1 `_Static_assert`

`_Static_assert`在我们的程序启动之前，于编译时执行断言。静态断言的语法如下：

```
_Static_assert(expression, message);
```

静态断言在编译时计算常量*expression*。如果表达式的计算结果为`0（假）`，则会显示*message*，并且编译失败。如果表达式的计算结果不为 0，则不显示任何消息，也不会发生任何事情。例如，让我们使用静态断言检查`int`类型的大小是否等于`8`。很可能我们的`int`大小等于`4`，断言将会失败。示例：

```
int main(void)
{
_Static_assert(sizeof(int) == 8, "The size of int is not 8.\n");
}
```

如果我们使用`long`代替`int`，很可能不会出现错误消息，编译将继续进行。示例：

```
int main(void)
{
_Static_assert(sizeof(long) == 8, "The size of long is not 8.\n");
}
```

`_Static_assert`关键字可以被`<assert.h>`头文件中声明的`static_assert`宏所替代。示例：

```
#include 
int main(void)
{
static_assert(sizeof(int) == 8, "The size of int is not 8.\n");
}
```

简而言之，静态断言是一种在编译时强制执行断言并捕获错误的便捷方式。

## 33.2 `_Noreturn`函数说明符

`_Noreturn`函数说明符，当应用于函数声明时，指定该函数*不返回*。更准确地说，它指定该函数不会通过以下方式返回：

*   执行`return`语句

*   到达由右花括号（`}`）标记的函数块末尾

使用`_Noreturn`说明符可以抑制一些虚假警告，并进一步优化代码。示例：

```
#include 
#include 
_Noreturn void justExit()
{
printf("This function does not return. Exiting...\n");
exit(0);
}
int main(void)
{
justExit();
}
```

该说明符可以被`<stdnoreturn.h>`头文件中声明的等效`noreturn`宏所替代。示例：

```
#include 
#include 
#include 
noreturn void justExit()
{
printf("This function does not return. Exiting...\n");
exit(0);
}
int main(void)
{
justExit();
}
```

## 33.3 使用`_Generic`的类型泛型宏

`_Generic`提供了一种在编译时根据给定控制表达式的类型，从多个表达式中选择一个的方法。泛型表达式/宏的蓝图如下：

```
_Generic ( 控制表达式, 关联列表 )
```

*控制表达式*是一个表达式，其类型将与关联列表中列出的类型进行比较。关联列表是一个逗号分隔的列表，包含以下内容：

*   `类型 1 : 表达式 1,`

*   `类型 2 : 表达式 2,`

*   `default : 默认表达式`

控制表达式的类型会与列表中的类型进行比较。如果匹配其中一种类型，则泛型选择将变为冒号后面的表达式。

假设我们有多个接受不同类型参数的函数。我们希望在使用单个泛型宏名称时，根据参数类型选择合适的函数。在这种情况下，我们可以按如下方式使用`_Generic`选择：

```
#include 
#define myfn(X) _Generic((X), \
int : myfn_i, \
float : myfn_f, \
double : myfn_d, \
default : myfn_ld \
)(X)
void myfn_i(int x)
{
printf("打印 int: %d\n", x);
}
void myfn_f(float x)
{
printf("打印 float: %f\n", x);
}
void myfn_d(double x)
{
printf("打印 double: %f\n", x);
}
void myfn_ld(long double x)
{
printf("打印 long double: %Lf\n", x);
}
int main(void)
{
int x = 123;
float f = 456.789f;
double d = 101.112;
long double ld = 134.456l;
myfn(x);
myfn(f);
myfn(d);
myfn(ld);
}
```

*输出：*

```
打印 int: 123
打印 float: 456.789001
打印 double: 101.112000
打印 long double: 134.456000
```

此示例根据`X`的类型将`myfn`宏展开为相应的表达式。如果在关联列表中找不到匹配的类型，宏将展开为`default`表达式。在我们的例子中，默认表达式是`myfn_ld`函数。这种方法非常接近其他语言中的*函数重载*概念。

## 33.4 `_Alignof`运算符

`_Alignof`运算符返回类型的*对齐要求*。假设内存中有两个相同类型的数据对象，位于连续的内存地址中。对齐要求是对象的一个属性，它表示为了成功存储这些对象，这两个地址之间必须间隔多少字节。`_Alignof`运算符为我们获取这个数字，其蓝图如下：

```
_Alignof(类型名称)
```

示例：

```
#include 
struct S1
{
char c;
char d;
};
struct S2
{
char c;
int x;
};
int main(void)
{
printf("char 的对齐值: %zu\n", _Alignof(char));
printf("int 的对齐值: %zu\n", _Alignof(int));
printf("struct S1 的对齐值: %zu\n", _Alignof(struct S1));
printf("struct S2 的对齐值: %zu\n", _Alignof(struct S2));
}
```

*输出：*

```
char 的对齐值: 1
int 的对齐值: 4
struct S1 的对齐值: 1
struct S2 的对齐值: 4
```

在`<stdalign.h>`头文件中还有一个名为`alignof`的便捷宏，它会展开为我们的`_Alignof`运算符。

## 33.5 `_Alignas`说明符

`_Alignas`说明符在声明对象时修改对齐要求。`_Alignas`说明符有两种语法，一种接受一个计算结果为字节数的*表达式*，另一种接受一个*类型名称*：

*   `_Alignas (常量整数表达式)`

*   `_Alignas (类型名称)`

对齐表达式必须是 2 的正整数幂。例如，如果我们想强制结构体的特定对齐，可以这样写：

```
#include 
struct MyStruct
{
_Alignas(16) int x[4];
};
int main(void)
{
printf("MyStruct 的对齐值为: %zu 字节\n", _Alignof(struct MyStruct));
}
```

*输出：*

```
MyStruct 的对齐值为: 16 字节
```

在此示例中，`struct MyStruct`类型的每个对象都将按 16 字节边界对齐。我们也可以使用在`<stdalign.h>`头文件中定义的`alignas`宏。如果出现以下情况，编译器将报错：

*   该值不是 0 或 2 的正整数幂

*   该值超过了允许的最大对齐值

*   该值小于物理上可能的最小对齐值

## 33.6 匿名结构体和联合体

没有名称的结构体（或联合体）称为*匿名结构体*。当我们需要将一个结构体（或联合体）嵌套在另一个结构体（或联合体）内部时，它们会非常有用。示例：

# 33.6 匿名结构体

```c
#include <stdio.h>
struct MyStruct
{
    int a;
    struct // 匿名结构体
    {
        int b;
        int c;
    };
};
int main(void)
{
    struct MyStruct s;
    s.a = 123;
    s.b = 456;
    s.c = 789;
    printf("字段 a: %d\n", s.a);
    printf("内部字段 b: %d\n", s.b);
    printf("内部字段 c: %d\n", s.c);
}
```

*输出：*

```
字段 a: 123
内部字段 b: 456
内部字段 c: 789
```

在此示例中，我们使用了一个名为 `MyStruct` 的结构体。在该结构体内部，有一个名为 `a` 的整数字段和一个包含两个字段 `b` 和 `c` 的嵌套匿名结构体。要访问这些字段，我们只需使用 `s.b` 和 `s.c` 语法，因为匿名结构体的成员就是其外层结构体的成员。

## 33.7 对齐内存分配：aligned_alloc

C11 标准引入了 `aligned_alloc` 函数，用于分配具有指定对齐方式的内存块。其语法为：

```c
void *aligned_alloc(size_t alignment, size_t size);
```

该函数定义在 `<stdlib.h>` 头文件中。分配的内存不会被初始化，并且必须使用 `free` 释放或使用 `realloc` 重新分配。以字节为单位的大小必须是 `alignment` 的倍数。示例：

```c
#include <stdlib.h>
#include <stdio.h>
int main(void)
{
    int *p = aligned_alloc(512, 512 * sizeof *p);
    printf("已分配一个 512 字节对齐的内存块。\n");
    printf("地址为: %p\n", (void *)p);
    free(p);
}
```

*输出：*

```
已分配一个 512 字节对齐的内存块。
地址为: 0x55ca95945200
```

## 33.8 对 UTF-16 和 UTF-32 的 Unicode 支持

C11 标准提供了用于存储 UTF-16 和 UTF-32 编码字符串的类型。它们是 `char16_t` 和 `char32_t`。这两种类型以及 Unicode 转换函数都在 `<uchar.h>` 头文件中声明。示例：

```c
#include <uchar.h>
int main(void)
{
    char16_t arr16[] = u"我们的 16 位宽字符在此。\n";
    char32_t arr32[] = U"我们的 32 位宽字符在此。\n";
}
```

我们对 `char16_t` 字符数组使用 `u` 前缀，对 `char32_t` 字符数组使用 `U` 前缀。

`char16_t` 类型本身的宽度可能大于 16 位，但存储的值的宽度恰好是 16 位。类似地，对于 `char32_t` 类型，`char32_t` 类型本身的大小可能大于 32 位，但存储在该类型中的值的宽度恰好是 32 位。

## 33.9 边界检查与线程概述

虽然对以下特性的详细分析超出了本书的范围，但我们将简要提及 C11 标准中引入的两项额外内容。它们是*边界检查（安全）函数*和*线程支持库*。

### 33.9.1 边界检查函数

一些字符串和 I/O 函数可能会导致*缓冲区溢出*。C11 标准提供了一个可选扩展，其中包含所谓的*边界检查函数*，用于纠正此问题。这些函数也被称为安全函数，并带有 `_s` 后缀。其中一些函数包括 `gets_s`、`fopen_s`、`printf_s`、`scanf_s`、`strcpy_s` 和 `wcscpy_s`。编译器可能不提供这些函数，并且只有在定义了 `__STD_LIB_EXT1__` 宏时才可用。

### 33.9.2 线程支持

C11 标准提供了一个可选的线程支持库。这些函数定义在 `<threads.h>` 头文件中。这些函数为 C 语言带来了原生线程支持。它们允许创建和连接线程、创建互斥锁、同步访问、使用条件变量等。

以下示例创建了一个线程，该线程执行一个接受一个参数的函数中的代码：

```c
#include <stdio.h>
#include <threads.h>
int dowork(void *arg)
{
    thrd_t mythreadid = thrd_current();
    for (int i = 0; i < 5; i++)
    {
        printf("Thread id: %lu, counter: %d, code: %s\n", mythreadid, i, (char *)arg);
    }
    return 0;
}
int main(void)
{
    thrd_t mythread;
    // 创建一个执行函数代码的线程
    if (thrd_success != thrd_create(&mythread, dowork, "Hello from a thread!"))
    {
        printf("Could not create a thread.\n");
        return 1;
    }
    // 将线程连接到主线程
    thrd_join(mythread, NULL);
}
```

*输出：*

```
Thread id: 140647017862912, counter: 0, code: Hello from a thread!
Thread id: 140647017862912, counter: 1, code: Hello from a thread!
Thread id: 140647017862912, counter: 2, code: Hello from a thread!
Thread id: 140647017862912, counter: 3, code: Hello from a thread!
Thread id: 140647017862912, counter: 4, code: Hello from a thread!
```

此示例定义了一个将由我们的线程执行的函数。在 `main` 程序中，我们通过调用 `thrd_create` 函数来创建/生成线程，并向其传递本地 `mythread` 变量的地址、要执行的函数名称 `dowork` 以及一个表示函数参数的字符串。在用户定义的函数 `dowork` 内部，我们还打印了通过 `thrd_current()` 函数调用获取的当前线程 ID。

在 Linux 上编译多线程应用程序时，我们需要在编译字符串中添加 `-pthread` 标志：

```bash
gcc -Wall source.c -std=c11 -pedantic -pthread
```

请注意，`<threads.h>` 支持是可选的，并且在 GCC 中可能未完全实现。