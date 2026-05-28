# 19. const 限定符

为了使对象成为只读对象，我们在其声明中应用 `const` 限定符。一旦初始化，这些对象就变为只读，我们称其为常量。尝试更改它们的值会导致编译时错误。让我们编写一个定义几个简单常量的示例：

```c
#include <stdio.h>
int main(void)
{
    const char c = 'a';
    const int x = 123;
    const double d = 456.789;
    printf("我们定义了三个常量。\n");
    printf("它们的值分别是：%c, %d, %.3f。\n", c, x, d);
}
```

输出：

```text
我们定义了三个常量。
它们的值分别是：a, 123, 456.789。
```

此示例定义了三种不同类型的三个常量：`const char`、`const int` 和 `const double`。这三个名称现在是常量，并且是只读的。从现在开始，任何更改其值的尝试都将导致编译时错误。示例：

```c
#include <stdio.h>
int main(void)
{
    const char c = 'a';
    const int x = 123;
    const double d = 456.789;
    c = 'b';     // 编译时错误
    x = 124;     // 编译时错误
    d = 457.789; // 编译时错误
    printf("定义了三个常量。\n");
    printf("它们的值分别是：%c, %d, %.3f。\n", c, x, d);
}
```

在此示例中，我们尝试更改常量的值。这会导致三个编译时错误，类似于：

```text
error: assignment of read-only variable ‘c’
error: assignment of read-only variable ‘x’
error: assignment of read-only variable ‘d’
```

我们也可以将 `const` 限定符应用于指针类型。但对于指针，我们有两样东西：指针变量本身和指向的对象。要使指针变量只读，我们使用 `some_type* const` 语法将 `const` 限定符放在类型名称之后：

```c
#include <stdio.h>
int main(void)
{
    int x = 123;
    int *const p = &x; // 常量指针
    printf("定义了一个常量指针。\n");
    printf("指针值为：%p\n", (void *)p);
    printf("指向的对象值为：%d\n", *p);
}
```

输出：

```text
定义了一个常量指针。
指针值为：0x7fff8cb8dc7c
指向的对象值为：123
```

如果我们现在尝试更改指针的值，例如使用 `p = NULL;`，我们会得到一个编译时错误，因为 `p` 是一个常量。

要使指向的对象成为只读对象，我们使用 `const some_type*` 语法将 `const` 限定符放在指针类型名称之前。示例：

```c
#include <stdio.h>
int main(void)
{
    int x = 123;
    const int *p = &x; // 指向常量的指针
    printf("定义了一个指向常量的指针。\n");
    printf("指针值为：%p\n", (void *)p);
    printf("指向的对象值为：%d\n", *p);
}
```

输出：

```text
定义了一个指向常量的指针。
指针值为：0x7ffdce8d2cac
指向的对象值为：123
```

如果我们现在尝试使用 `*p = 456;` 更改指向对象的值，我们会得到一个编译时错误，因为 `*p` 是一个常量。这仅使得在通过解引用指针尝试修改其值时，指向的对象成为只读对象。但是，我们仍然可以使用变量 `x` 来更改该对象的值。

要使指针和指向的对象都只读，我们使用 `const some_type* const` 语法将 `const` 限定符放在指针类型名称之前和之后。示例：

```c
#include <stdio.h>
int main(void)
{
    int x = 123;
    const int *const p = &x; // 常量指针和指向常量的指针
    printf("定义了一个常量指针和指向常量的指针。\n");
    printf("指针值为：%p\n", (void *)p);
    printf("指向的对象值为：%d\n", *p);
}
```

输出：

```text
定义了一个常量指针和指向常量的指针。
指针值为：0x7ffd3c1cc12c
指向的对象值为：123
```

如果我们现在尝试更改指针值或指向对象的值，我们会得到一个编译时错误。

与使变量成为常量类似，我们也可以拥有常量函数参数。声明一个常量函数参数可以确保函数无法更改该参数的值。一个具有常量参数的函数示例：

```c
#include <stdio.h>
void myfunction(const int *myparam)
{
    printf("使用一个常量函数参数。\n");
    printf("指针值为：%p\n", (void *)myparam);
    printf("指向的对象值为：%d\n", *myparam);
}
int main(void)
{
    int x = 123;
    int *p = &x;
    myfunction(p);
}
```

输出：

```text
使用一个常量函数参数。
指针值为：0x7fff605a268c
指向的对象值为：123
```

此示例定义了一个函数，该函数声明了一个名为 `myparam` 的常量参数。拥有一个常量参数可以确保函数不会更改参数的值。

请注意，`const` 限定符是一个类型限定符，因此 `int` 和 `const int` 应被视为两种不同的类型。