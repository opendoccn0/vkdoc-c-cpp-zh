# 32. C标准库简介

C 编译器附带了许多有用的函数和宏，称为`C 标准库`。这些函数定义在标准库头文件中。要使用 C 标准库函数，我们只需在程序中包含相应的头文件。以下是一些 C 标准库头文件：

| *所有 C 标准均可用：* |
| --- |
| `<assert.h>` | 断言宏 |
| `<ctype.h>` | 单个字符的工具函数 |
| `<errno.h>` | 报告错误条件的宏 |
| `<float.h>` | 浮点类型限制 |
| `<limits.h>` | 基本类型的大小 |
| `<locale.h>` | 本地化工具函数 |
| `<math.h>` | 数学函数 |
| `<setjmp.h>` | 跳转函数 |
| `<signal.h>` | 信号函数 |
| `<stdarg.h>` | 可变参数 |
| `<stddef.h>` | 通用宏 |
| `<stdio.h>` | 输入和输出函数 |
| `<stdlib.h>` | 内存、字符串和程序流程的通用工具 |
| `<string.h>` | 字符串操作函数 |
| `<time.h>` | 时间和日期 |
| `<wchar.h>` | 多字节和宽字符工具 |
| `<wctype.h>` | 宽字符类型 |
| `<iso646.h>` | 替代运算符拼写的宏 |
| *自 C99 起可用：* |
| `<complex.h>` | 复数算术 |
| `<fenv.h>` | 浮点环境 |
| `<inttypes.h>` | 整数类型的格式转换 |
| `<stdbool.h>` | 布尔类型 |
| `<stdint.h>` | 固定宽度整数类型 |
| `<tgmath.h>` | 通用数学和复数宏 |
| *自 C11 起可用：* |
| `<threads.h>` | 线程库 |
| `<stdalign.h>` | `alignas` 和 `alignof` 宏 |
| `<stdatomic.h>` | 原子类型 |
| `<stdnoreturn.h>` | noreturn 宏 |
| `<uchar.h>` | UTF-16 和 UTF-32 工具 |
| *自 C23 起可用：* |  |
| `<stdbit.h>` | 位和字节工具 |
| `<stdckdint.h>` | 检查整数算术 |

以下章节描述了库中一些最常用的函数。

## 32.1 字符串操作

在这里，我们描述一些用于操作字符数组（字符串）的有用函数。

### 32.1.1 strlen

`strlen` 函数返回一个以空字符结尾的字符数组中的字符数，不包括空终止字符。该函数的签名如下：

```
sizet_t strlen (const char* str);
```

要使用此函数，我们包含 `<string.h>` 头文件，并提供一个字符数组作为参数。示例：

```
#include <stdio.h>
#include <string.h>

int main(void)
{
    const char str[] = "How many characters here?";
    size_t myStrLength = strlen(str);
    printf("The string contains %zu characters.\n", myStrLength);
}
```

*输出：*

```
The string contains 25 characters.
```

我们可以重写前面的示例，使用一个指向字符串的 `const char *p` 指针：

```
#include <stdio.h>
#include <string.h>

int main(void)
{
    const char *p = "How many characters here?";
    size_t myStrLength = strlen(p);
    printf("The string contains %zu characters.\n", myStrLength);
}
```

*输出：*

```
The string contains 25 characters.
```

### 32.1.2 strcmp

`strcmp` 函数比较两个字符串。如果字符串相等，函数返回值 0。如果字符串不相等，函数返回一个小于 0 或大于 0 的值。该函数逐个字符地比较字符串。当左侧字符串中的字符与右侧字符串中的字符不匹配时，函数可以：

*   如果左侧不匹配字符在字典序中位于右侧字符之前，则返回一个小于 0 的值
*   如果左侧不匹配字符在字典序中位于右侧字符之后，则返回一个大于 0 的值

大多数情况下，我们会检查两个字符串是否相等。示例：

```
#include <stdio.h>
#include <string.h>

int main(void)
{
    const char *str1 = "Hello World!";
    const char *str2 = "Hello World!";
    if (strcmp(str1, str2) == 0)
    {
        printf("The strings are equal.\n");
    }
    else
    {
        printf("The strings are not equal.\n");
    }
}
```

*输出：*

```
The strings are equal.
```

### 32.1.3 strcat

`strcat` 函数连接两个字符串。它将 `source` 字符串追加到 `destination` 字符串的末尾。该函数的签名如下：

```
char *strcat(char *destination, const char *source);
```

要连接两个字符串，我们编写：

```
#include <stdio.h>
#include <string.h>

int main(void)
{
    char destination_str[30] = "Hello ";
    char source_str[30] = "World!";
    strcat(destination_str, source_str);
    printf("The concatenated string is: %s\n", destination_str);
}
```

*输出：*

```
The concatenated string is: Hello World!
```

目标字符串数组必须足够大，以容纳连接后的字符串。

### 32.1.4 strcpy

`strcpy` 函数用于将一个字符串复制到另一个字符串。它将 `source_str` 字符串中的字符复制到 `destination_str` 字符串中。函数签名如下：

```
char *strcpy(char *destination, const char *source);
```

要将一个字符串复制到另一个字符串，我们编写：

```
#include <stdio.h>
#include <string.h>

int main(void)
{
    char destination_str[30];
    char source_str[30] = "Hello World!";
    strcpy(destination_str, source_str);
    printf("The copied string is: %s\n", destination_str);
}
```

*输出：*

```
The copied string is: Hello World!
```

目标数组必须足够大，以容纳被复制的字符，包括（不可见的）空终止字符。

### 32.1.5 strstr

`strstr` 函数用于在一个字符串中搜索子串。它返回子串首次出现的位置。该函数的签名如下：

```
char *strstr(const char* string, const char* substring);
```

要在一个字符串中搜索子串，我们编写：

```
#include <stdio.h>
#include <string.h>

int main(void)
{
    char myString[] = "Hello World!";
    char mySubstring[] = "World";
    if (strstr(myString, mySubstring))
    {
        printf("Substring found.\n");
    }
    else
    {
        printf("Substring not found.\n");
    }
}
```

*输出：*

```
Substring found.
```

要打印出子串被发现的位置，我们将原始字符串的地址从 `strstr` 函数的返回值中减去，如 `posFound - myString`。请记住，数组名在用作函数参数时会转换为指针。指针相减能给出子串的位置。

```c
#include 
#include 
int main(void)
{
char myString[] = "Hello World!";
char mySubstring[] = "World";
char *posFound = strstr(myString, mySubstring);
if (posFound)
{
printf("Substring found at position: %ld.\n", posFound - myString);
}
else
{
printf("Substring not found.\n");
}
}
```

*输出：*

```
Substring found at position: 6.
```

## 32.2 内存操作函数

C 标准库提供了几个函数，允许我们操作内存块中的字节。例如，这些函数允许我们设置整个内存块的值、将字节从一个内存块复制到另一个、比较内存块等等。请注意，`unsigned char` 类型可用于表示单个字节。

### 32.2.1 memset

通过 `malloc` 获得的内存是未初始化的。分配的内存块不包含有意义的值。尝试读取未初始化的内存会导致*未定义行为*。之前，我们使用 `calloc` 函数来分配并将内存块初始化为零。

另一种初始化内存的方式是通过 `<string.h>` 头文件中声明的 `memset` 函数。该函数的签名如下：

```
void *memset(void *destination, int value, size_t N);
```

该函数接受一个指向已分配内存的指针（此处称为 `destination`）、用于填充已分配字节的 `value`，以及内存块的大小（以字节为单位，此处命名为 `N`）。

要为五个整数分配空间，然后用零填充整个内存块（即已分配内存中的所有字节），我们编写：

```
#include 
#include 
#include 
int main(void)
{
int *p = malloc(5 * sizeof(int));
if (p)
{
memset(p, 0, 5 * sizeof(int));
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
0 0 0 0 0
```

### 32.2.2 memcpy

`memcpy` 函数将 `N` 个字节/字符从 `source` 指向的内存位置/块复制到 `destination` 指向的内存区域。该函数的签名如下：

```
void* memcpy( void *dest, const void *source, size_t N );
```

该函数将内存字节解释为 `unsigned char`。该函数定义在 `<string.h>` 头文件中。例如，要将 5 个字节从一个字符串数组复制到另一个字符串数组，我们编写：

```
#include 
#include 
int main(void)
{
char source[] = "Hello World.";
char destination[5];
memcpy(destination, source, sizeof destination);
printf("The source is: %s\n", source);
printf("The destination after copying 5 characters is:\n");
// 使用 putchar() 函数逐个写入字符
for (size_t i = 0; i < sizeof destination; i++)
{
putchar(destination[i]);
}
}
```

*输出：*

```
The source is: Hello World.
The destination after copying 5 characters is:
Hello
```

此示例将 5 个字符从 `source` 数组复制到 `destination` 数组，并使用 `putchar()` 函数逐个打印出 `destination` 中的字符。

要将一个元素数组复制到动态分配的内存块中，我们编写：

```
#include 
#include 
#include 
int main(void)
{
int myArr[] = {10, 20, 30, 40, 50};
// 为 5 个整数分配空间
int *p = malloc(5 * sizeof(int));
// 将字节从数组复制到已分配的空间
memcpy(p, myArr, 5 * sizeof(int));
printf("Copied bytes from an array to an allocated space. The values are:\n");
for (int i = 0; i < 5; i++)
{
printf("%d ", p[i]);
}
free(p);
}
```

*输出：*

```
Copied bytes from an array to an allocated space. The values are:
10 20 30 40 50
```

要将一个结构体数据对象复制到另一个结构体对象，我们编写：

```
#include 
#include 
typedef struct
{
char c;
int x;
double d;
} MyStruct;
int main(void)
{
MyStruct source, destination;
source.c = 'a';
source.x = 123;
source.d = 456.789;
memcpy(&destination, &source, sizeof(destination));
printf("The result after copying bytes from source to destination:\n");
printf("Member destination.c has a value of: %c\n", destination.c);
printf("Member destination.x has a value of: %d\n", destination.x);
printf("Member destination.d has a value of: %f\n", destination.d);
}
```

*输出：*

```
The result after copying bytes from source to destination:
Member destination.c has a value of: a
Member destination.x has a value of: 123
Member destination.d has a value of: 456.789000
```

这里，我们声明了两个 `MyStruct` 类型的变量，名为 `source` 和 `destination`。我们填充 `source` 结构体的数据，然后使用 `memcpy` 函数将 `source` 的各个字节复制到 `destination`。由于 `memcpy` 函数接受指针，我们使用了结构体的地址：`&destination` 和 `&source`。现在，两个结构体拥有相同的数据。

### 32.2.3 memcmp

`memcmp` 函数将 `p1` 指向的内存块的前 `N` 个字节与 `p2` 指向的前 `N` 个字节进行比较。如果字节值匹配，则函数返回 0。该函数的签名如下：

```
int memcmp( const void* p1, const void* p2, size_t N );
```

要使用 `memcmp` 逐字节比较两个数组，我们编写：

```
#include 
#include 
int main(void)
{
int arr1[] = {10, 20, 30, 40, 50};
int arr2[] = {10, 20, 20, 40, 50};
int myResult = memcmp(arr1, arr2, 5 * sizeof(int));
if (myResult == 0)
{
printf("The arrays values match.\n");
}
else
{
printf("The arrays values do not match.\n");
}
}
```

*输出：*

```
The arrays values do not match.
```

此示例比较了 `arr1` 和 `arr2` 的各个字节。它比较了两个数组的前 20 个字节。请记住，`int` 的大小是 4，乘以 5 个元素，总共 20 个字节，这个数字是通过 `5 * sizeof(int)` 表达式计算得出的。由于数组不相等，函数返回一个非零值。

如果字节不匹配，`memcmp` 函数可能返回以下值之一：

* `<0` – 如果第一个不匹配的字节在 `p1` 中的值小于在 `p2` 中的值
```

# 32.2.4 `memchr`

`memchr`函数在由`p`指向的内存块的前`N`个字符中搜索特定的字节`c`。该函数声明在`<string.h>`头文件中，其签名如下：

```c
void* memchr( const void* p, int c, size_t N );
```

该函数搜索`c`的首次出现位置，如果找到该字节/字符，则返回指向`c`所在位置的指针。如果未找到该字节值，则返回`NULL`。在内部，`c`字节被解释为`unsigned char`。以下示例在`"Hello World!"`字符数组中搜索值为`'W'`的字节：

```c
#include 
#include 
int main(void)
{
char mystr[] = "Hello World!";
char *pfound = memchr(mystr, 'W', strlen(mystr));
if (pfound != NULL)
{
printf("Character/byte found at: %s\n", pfound);
}
else
{
printf("Character/byte not found: %s\n", pfound);
}
}
```

*输出：*

```
Character/byte found at: World!
```

## 32.3 数学函数

C标准库提供了一组有用的数学函数。这些函数定义在不同的头文件中。这里，我们讨论一些最常用的函数。

### 32.3.1 `abs`

`abs`函数返回整数参数的绝对值。该函数定义在`<stdlib.h>`头文件中。示例：

```c
#include 
#include 
int main(void)
{
int x = -123;
int y = 456;
printf("The absolute value of x is: %d\n", abs(x));
printf("The absolute value of y is: %d\n", abs(y));
}
```

*输出：*

```
The absolute value of x is: 123
The absolute value of y is: 456
```

还有`labs`和`llabs`函数，分别返回`long`和`long long`参数的绝对值。

### 32.3.2 `fabs`

`fabs`函数返回`double`参数的绝对值。该函数定义在`<math.h>`头文件中。示例：

```c
#include 
#include 
int main(void)
{
double x = -123.456;
double y = 789.101;
printf("The absolute value of x is: %f\n", fabs(x));
printf("The absolute value of y is: %f\n", fabs(y));
}
```

*输出：*

```
The absolute value of x is: 123.456000
The absolute value of y is: 789.101000
```

还有`fabsf`和`fabsl`版本，分别返回`float`和`long double`参数的绝对值。

### 32.3.3 `pow`

`pow`函数返回*底数*的*指数*次幂的值。该函数的语法如下：

```c
double pow(double base, double exponent);
```

该函数声明在`<math.h>`头文件中。示例：

```c
#include 
#include 
int main(void)
{
printf("The value of 2 to the power of 10 is: %f\n", pow(2, 10));
printf("The value of 2 to the power of 20 is: %f\n", pow(2, 20));
}
```

*输出：*

```
The value of 2 to the power of 10 is: 1024.000000
The value of 2 to the power of 20 is: 1048576.000000
```

还有`powf`和`powl`变体，分别接受`float`和`long double`参数。

### 32.3.4 `round`

`round`返回将浮点参数四舍五入到最接近整数的结果，对于恰好位于中间的值，则向远离0的方向舍入。该函数声明在`<math.h>`头文件中，语法如下：

```c
double round(double argument);
```

示例：

```c
#include 
#include 
int main(void)
{
double d = 1.5;
printf("The result of rounding the %f is: %f\n", d, round(d));
d = 1.49;
printf("The result of rounding the %f is: %f\n", d, round(d));
}
```

*输出：*

```
The result of rounding the 1.500000 is: 2.000000
The result of rounding the 1.490000 is: 1.000000
```

要在Linux上运行此示例，我们还需要在编译字符串中提供`-lm`标志以链接数学库。

还有`roundf`和`roundl`版本，分别接受`float`和`long double`参数。

要使用返回整数类型的舍入函数，我们使用`lround`函数。示例：

```c
#include 
#include 
int main(void)
{
double d = 1.5;
printf("The result of rounding the %f is: %ld\n", d, lround(d));
d = 1.49;
printf("The result of rounding the %f is: %ld\n", d, lround(d));
}
```

*输出：*

```
The result of rounding the 1.500000 is: 2
The result of rounding the 1.490000 is: 1
```

### 32.3.5 `sqrt`

`sqrt`函数返回参数的平方根。该函数声明在`<math.h>`头文件中，语法如下：

```c
double sqrt(double argument);
```

示例：

```c
#include 
#include 
int main(void)
{
double d = 64.;
printf("The square root of %f is: %f\n", d, sqrt(d));
d = 256.00;
printf("The square root of %f is: %f\n", d, sqrt(d));
}
```

*输出：*

```
The square root of 64.000000 is: 8.000000
The square root of 256.000000 is: 16.000000
```

对于`float`类型，我们使用`sqrtf`变体；对于`long double`类型，我们使用`sqrtl`变体。

## 32.4 字符串转换函数

C标准库中提供了一些函数，允许我们将字符串转换为数字，反之亦然。这里，我们讨论用于将字符串转换为数字的`strtol`函数，以及用于将数字转换为字符串的`snprintf`函数。

### 32.4.1 `strtol`

`strtol`函数允许我们将字符串转换为`long int`类型的数字。该函数定义在`<stdlib.h>`头文件中，语法如下：

```c
long strtol(const char *restrict str, char **restrict str_end, int base);
```

> **注意**
> `restrict`关键字是在C99中引入的。它有助于编译器优化代码。同时，它也表明函数列表中没有其他参数会指向这个地址/对象。

`strtol`函数会从`str`中尽可能多地提取字符，以构成一个基数为`base`的整数。`base`表示所解释整数的基数，其取值范围为2到36。

该函数还可以将`str_end`所指向的指针设置为指向最后一个被解释字符之后的位置。我们也可以通过传递一个空指针来忽略这个指针。要将字符串转换为基数为10的整数，并忽略`str_end`指针，我们可以这样写：

### 32.4.1 strtol

`strtol` 函数可以将字符串转换为长整型数字。

```c
#include <stdio.h>
#include <stdlib.h>
int main(void)
{
    const char * str = "123 to a number.";
    long result = strtol(str, NULL, 10);
    printf("The result is: %ld\n", result);
}
```

输出：
```
The result is: 123
```

要将字符串转换为整数并获取无法转换的字符串剩余部分，我们可以这样写：

```c
#include <stdio.h>
#include <stdlib.h>
int main(void)
{
    const char * str = "123 to a number.";
    char* str_end;
    long result = strtol(str, &str_end, 10);
    printf("The result is: %ld\n", result);
    printf("The remainder of the string is: %s\n", str_end);
}
```

输出：
```
The result is: 123
The remainder of the string is:  to a number.
```

### 32.4.2 snprintf

`snprintf` 函数允许我们将数字转换为格式化字符串。`printf` 是写入标准输出，而 `snprintf` 则是写入一个字符数组。该函数声明在 `<stdio.h>` 头文件中，语法如下：

```c
int snprintf(char *restrict str_buffer, size_t buffer_size,
              const char *restrict format, ... );
```

该函数将结果写入由 `str_buffer` 指向的字符串缓冲区。`buffer_size` 是要写入的最大字符数。该函数最多写入 `buffer_size - 1` 个字符，外加自动添加的空终止字符。要将单个整数 `x` 转换为由 `strbuffer` 指向的字符串缓冲区，而不检查返回值，我们可以这样写：

```c
#include <stdio.h>
#include <stdlib.h>
int main(void)
{
    int x = 123;
    char strbuffer [100];
    snprintf(strbuffer, sizeof strbuffer, "%d", x);
    printf("The result is: %s\n", strbuffer);
}
```

输出：
```
The result is: 123
```

如果成功，`snprintf` 函数返回写入的字符数（不包括空终止符）。如果转换不成功，该函数返回一个负数。要将单个整数转换为字符串并检查写入了多少个字符，我们可以这样写：

```c
#include <stdio.h>
#include <stdlib.h>
int main(void)
{
    int x = 123;
    char strbuffer [100];
    int nc = snprintf(strbuffer, sizeof strbuffer, "%d", x);
    printf("The result is: %s\n", strbuffer);
    printf("The number of characters written is: %d\n", nc);
}
```

输出：
```
The result is: 123
The number of characters written is: 3
```

要使用 `int` 和 `double` 值构成更具描述性的字符串，我们可以使用带有格式说明符的字符串常量。同时，我们还需要传入逗号分隔的数字列表。示例：

```c
#include <stdio.h>
#include <stdlib.h>
int main(void)
{
    int x = 123;
    double d = 456.789;
    char strbuffer[100];
    int nc = snprintf(strbuffer, sizeof strbuffer, "int: %d, double: %g", x, d);
    printf("%s\n", strbuffer);
    printf("The number of characters written is: %d\n", nc);
}
```

输出：
```
int: 123, double: 456.789
The number of characters written is: 25
```