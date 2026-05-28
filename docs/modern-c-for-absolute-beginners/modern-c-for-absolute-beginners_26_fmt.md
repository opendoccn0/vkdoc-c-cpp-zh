# 25. 动态内存分配

到目前为止，我们使用的指针都指向常规的、静态分配的变量。我们使用取地址运算符 `&` 将现有对象的地址赋给指针。例如：

```c
#include <stdio.h>
int main(void)
{
    int x = 123;
    int *p = &x;
    printf("所指向对象的值为：%d\n", *p);
}
```

*输出：*

```
所指向对象的值为：123
```

我们还展示了指针如何指向数组：

```c
#include <stdio.h>
int main(void)
{
    int arr[] = {10, 20, 30, 40, 50};
    int *p = arr;
    printf("第一个数组元素为：%d\n", *p);
}
```

*输出：*

```
第一个数组元素为：10
```

或者指向字符串常量：

```c
#include <stdio.h>
int main(void)
{
    char *p = "Hello World!";
    printf("字符串常量：%s\n", p);
}
```

*输出：*

```
字符串常量：Hello World!
```

到目前为止，我们仅将指针用作内存中现有对象的另一层间接引用。

我们还可以用另一种方式使用指针。在程序执行期间，我们可以*动态地*分配所需内存，使用它，然后释放它。为此，我们需要使用一些函数和一个指针。本章讨论动态内存分配所涉及的函数和技术。

## 25.1 malloc

`malloc` 函数从系统中分配 `n` 字节的内存，并返回一个指向新分配内存的指针。该函数的签名如下：

```c
void* malloc(size_t size_in_bytes);
```

使用此函数时，我们需要包含 `<stdlib.h>` 头文件。为了学习如何使用此函数，我们从简单、不完整的代码示例开始，逐步增加复杂度，直到涵盖所有概念。

要为单个整数分配内存，我们编写：

```c
#include <stdio.h>
#include <stdlib.h>
int main(void)
{
    int *p = malloc(sizeof(int));
    *p = 123;
    printf("值为：%d\n", *p);
}
```

*输出：*

```
值为：123
```

这里，`malloc` 函数为单个整数分配内存。指针 `p` 现在指向分配内存块的起始位置。我们使用 `sizeof(int)` 表达式来确定单个整数需要多少字节：

![](img/502111_2_En_25_Fig1_HTML.jpg)

两个方块表示单个整数的字节。指针 `p` 指向分配的内存块。

图 25-1

指向单个未初始化内存块的指针，该内存块代表一个未初始化的整数数据对象

我们为单个整数分配了空间。假设我们机器上 `int` 的大小为 4 字节，那么我们就分配了 4 字节的内存：

![](img/502111_2_En_25_Fig2_HTML.jpg)

两个方块表示单个整数的字节。指针 `p` 指向包含 4 字节的分配内存块。

图 25-2

指向单个未初始化内存块的指针，该内存块代表一个未初始化的整数数据对象。例如，单个未初始化的整数数据对象可能占用 4 字节内存

当我们解引用指针并将值 123 赋给所指向的整数对象时，图像变为：

![](img/502111_2_En_25_Fig3_HTML.jpg)

两个方块。指针 `p` 指向值 123。

图 25-3

指向单个已初始化内存块的指针，该内存块代表一个已初始化的整数数据对象，其值为 123

如果我们检查各个字节及其十六进制值，并假设为大端序，图像可能如下所示：

![](img/502111_2_En_25_Fig4_HTML.jpg)

两个方块。指针 `p` 指向十六进制值。十六进制值如下：`0x00`、`0x00`、`0x00`、`0x7B`。

图 25-4

指向单个已初始化内存块的指针，该内存块代表一个已初始化的整数数据对象，并显示底层字节值

如果分配失败，该函数返回 `NULL`。使用 `if` 语句检查 `malloc` 的返回结果是一种良好的实践：

```c
#include <stdio.h>
#include <stdlib.h>
int main(void)
{
    int *p = malloc(sizeof(int));
    if (p)
    {
        *p = 123;
        printf("值为：%d\n", *p);
    }
}
```

*输出：*

```
值为：123
```

如果我们想检查内存分配的结果是否为 `NULL`，可以这样写：

```c
#include <stdio.h>
#include <stdlib.h>
int main(void)
{
    int *p = malloc(sizeof(int));
    if (p == NULL)
    {
        printf("分配内存时出错。正在退出。");
        return -1;
    }
    *p = 123;
}
```

注意

前面的示例缺少一段重要的代码，即对 `free` 函数的调用。

表达式 `sizeof(int)` 可以重写为 `sizeof *p`，这样我们就不必重复类型名称。类型 `size_t` 代表一种无符号整数类型，常用于索引和循环计数器。它也是 `sizeof` 运算符的返回类型。

一旦分配了内存，我们在使用完毕后**必须**手动释放（free）它。我们通过使用 `free()` 函数来实现，该函数接收 `malloc` 返回的指针作为参数，例如 `free(p);`。如果省略了 `free` 这一步，就会导致所谓的*内存泄漏*。这意味着动态分配的内存（使用 `malloc`）从未被释放。我们正在泄漏可用的内存，它无法被再次分配。因此，未能释放动态分配内存的情况被称为*内存泄漏*。牢记这一点，现在让我们编写一个完整的示例：

```c
#include <stdio.h>
#include <stdlib.h>
int main(void)
{
    int *p = malloc(sizeof(int));
    if (p)
    {
        *p = 123;
        printf("The value is: %d\n", *p);
    }
    free(p);
}
```

*输出：*

```
The value is: 123
```

有一种观点认为，在释放内存后将指针设置为 `NULL` 是一种良好的实践。虽然在现代 C 语言中可能并非必须如此，但我们还是提供一个简单的示例：

```c
#include <stdio.h>
#include <stdlib.h>
int main(void)
{
    int *p = malloc(sizeof(int));
    if (p)
    {
        *p = 123;
        printf("The value is: %d\n", *p);
    }
    free(p);
    p = NULL;
}
```

*输出：*

```
The value is: 123
```

除了使用 `sizeof(type_name)` 表达式，我们也可以使用解引用指针的大小 `sizeof *p`，两者是等价的。示例：

```c
#include <stdio.h>
#include <stdlib.h>
int main(void)
{
    int *p = malloc(sizeof *p);
    if (p)
    {
        *p = 123;
        printf("The value is: %d\n", *p);
    }
    free(p);
}
```

*输出：*

```
The value is: 123
```

让我们编写一个示例，为五个整数分配空间，设置所有五个成员的值，并在使用完毕后释放内存：

```c
#include <stdio.h>
#include <stdlib.h>
int main(void)
{
    int *p = malloc(5 * sizeof(int));
    if (p)
    {
        p[0] = 10;
        p[1] = 20;
        p[2] = 30;
        p[3] = 40;
        p[4] = 50;
        printf("Allocated an array of 5 integers.\n");
        // 打印数组
        for (int i = 0; i < 5; i++)
        {
            printf("%d ", p[i]);
        }
    }
    free(p);
}
```

*输出：*

```
Allocated an array of 5 integers.
10 20 30 40 50
```

在这个示例中，我们使用 `malloc` 函数和 `5 * sizeof(int)` 表达式为五个整数分配了空间。这个表达式计算出的字节数足以容纳五个整数。然后，我们为每个（数组）元素赋值并打印出这些值。

简而言之，工作流程如下：

-   使用 `malloc` 函数从系统分配（预留/借用）足够的堆（自由存储）内存。
-   使用指针访问和操作这块内存。
-   使用 `free` 函数释放内存，该函数会将之前分配的内存释放（归还）给系统，以便它可以被再次分配。

我们可以类似地为 `char` 分配内存：

```c
#include <stdio.h>
#include <stdlib.h>
int main(void)
{
    char *p = malloc(sizeof(char));
    if (p)
    {
        *p = 'A';
        printf("The value is: %c\n", *p);
    }
    free(p);
}
```

*输出：*

```
The value is: A
```

要为结构体动态分配内存空间，我们编写如下代码：

```markdown
# 内存管理函数

我们声明了一个名为 `MyStruct` 的结构体。该结构体有三个字段：`char c`、`int x` 和 `double d`。然后，我们使用 `malloc` 函数为 `MyStruct` 类型的一个数据对象分配内存空间。该函数返回一个指针 `p`。我们使用这个指针访问内存中的对象，并通过*通过指针访问成员*的 `->` 运算符填充字段。我们打印出这些值，最后释放内存。

这种 `struct`–`malloc` 组合常用于在内存中创建数据结构，例如*链表*、*二叉树*等。

```c
#include <stdio.h>
#include <stdlib.h>

typedef struct
{
    char c;
    int x;
    double d;
} MyStruct;

int main(void)
{
    MyStruct *p = malloc(sizeof(MyStruct));
    if (p)
    {
        p->c = 'A';
        p->x = 123;
        p->d = 456.789;
        printf("The value is: %c\n", p->c);
        printf("The value is: %d\n", p->x);
        printf("The value is: %f\n", p->d);
    }
    free(p);
}
```

*输出：*

```
The value is: A
The value is: 123
The value is: 456.789000
```

## 25.2 calloc

`calloc` 函数定义在 `<stdlib.h>` 头文件中，它为 *n* 个大小为 *some_size* 的对象分配空间，并将所有字节初始化为零。使用 `malloc` 分配的内存块是*未初始化*的。该内存块内的字节不包含任何有意义的值。如果我们需要分配一个初始化为零的空间，则应使用 `calloc` 函数。与 `malloc` 不同，此函数接受两个参数，其签名如下：

```c
void* calloc(size_t number_of_objects, size_t size_of_the_object)
```

要为单个整数分配空间并将分配的内存填充为零，我们编写如下代码：

```c
#include <stdio.h>
#include <stdlib.h>

int main(void)
{
    int *p = calloc(1, sizeof(int));
    if (p)
    {
        printf("The initial value is: %d\n", *p);
    }
    free(p);
}
```

*输出：*

```
The initial value is: 0
```

`calloc` 函数分配所需的内存空间，并将所有分配的字节初始化为零：

![](img/502111_2_En_25_Fig5_HTML.jpg)

两个块。指针 `p` 指向十六进制值。十六进制值如下：0 乘以 00。

图 25-5

一个指针指向一个单一的、零初始化的内存块，该内存块表示一个已初始化的整数数据对象及其底层字节值

要为单个整数分配空间，用零填充内存，然后更改内存中指针所指向数据对象的值，我们编写如下代码：

```c
#include <stdio.h>
#include <stdlib.h>

int main(void)
{
    int *p = calloc(1, sizeof(int)); // 或 (1, sizeof *p)
    if (p)
    {
        printf("The initial value is: %d\n", *p);
        *p = 123;
        printf("The new value is: %d\n", *p);
    }
    free(p);
}
```

*输出：*

```
The initial value is: 0
The new value is: 123
```

要为包含五个整数的数组分配空间，我们编写如下代码：

```c
#include <stdio.h>
#include <stdlib.h>

int main(void)
{
    int *p = calloc(5, sizeof(int));
    if (p)
    {
        printf("Initial values:\n");
        for (int i = 0; i < 5; i++)
        {
            printf("%d ", p[i]);
        }
        // 设置一些值并打印出来
        printf("\nNew values:\n");
        for (int i = 0; i < 5; i++)
        {
            p[i] = (i + 1) * 10;
            printf("%d ", p[i]);
        }
    }
    free(p);
}
```

*输出：*

```
Initial values:
0 0 0 0 0
New values:
10 20 30 40 50
```

## 25.3 realloc

一旦我们使用 `malloc` 或 `calloc` 分配了空间，在释放该内存之前，我们可以使用 `realloc` 来增大或缩小该内存空间。该函数定义在 `<stdlib.h>` 头文件中。`realloc` 函数具有以下签名：

```c
void *realloc(void *pointer, size_t new_size_in_bytes)
```

该函数接受两个参数。第一个是原始指针，第二个是新的内存大小。该函数返回一个指向新分配/重新分配的内存块的指针。现在，让我们从一个简单但*不完整*且省略了错误检查的示例开始：

```c
#include <stdio.h>
#include <stdlib.h>

int main(void)
{
    int *p = malloc(sizeof(int));
    printf("已分配 %zu 字节。\n", sizeof *p);
    printf("正在调整已分配内存的大小...\n");
    int *pnew = realloc(p, 10 * sizeof(int));
    printf("该内存块现在长度为 %zu 字节。\n", 10 * sizeof(int));
}
```

*输出：*

```
已分配 4 字节。
正在调整已分配内存的大小...
该内存块现在长度为 40 字节。
```

通过使用 `malloc` 函数，此示例分配了足够容纳一个整数的内存块。然后，它将这个新分配的内存块的地址赋给指针 `p`。接着，我们将此指针作为第一个参数传递给 `realloc` 函数。第二个参数是内存块的新大小。我们希望通过 `10 * sizeof(int)` 表达式将内存块扩展为容纳十个整数。

现在，让我们编写一个包含错误检查和正确放置 `free` 函数的完整示例：

```c
#include <stdio.h>
#include <stdlib.h>

int main(void)
{
    int *p = malloc(sizeof(int));
    if (p)
    {
        printf("已分配 %zu 字节。\n", sizeof *p);
    }
    int *pnew = realloc(p, 10 * sizeof(int));
    if (pnew)
    {
        printf("正在调整已分配内存的大小...\n");
        printf("该内存块现在长度为 %zu 字节。\n", 10 * sizeof(int));
        // 重新分配成功，释放新指针
        free(pnew);
    }
    else
    {
        // 如果重新分配失败，释放原始指针
        free(p);
    }
}
```

*输出：*

```
已分配 4 字节。
正在调整已分配内存的大小...
该内存块现在长度为 40 字节。
```

此示例为单个整数分配空间，然后重新分配/扩展空间，使其能够容纳十个整数。如果重新分配成功，则返回一个新指针，并且旧/原始指针失效。我们需要使用 `free(pnew)` 释放这个新的/重新分配的指针。如果重新分配失败，该函数返回 `NULL`，并且旧/原始指针得以保留，因此我们必须使用 `free(p)` 释放原始内存/指针。
```