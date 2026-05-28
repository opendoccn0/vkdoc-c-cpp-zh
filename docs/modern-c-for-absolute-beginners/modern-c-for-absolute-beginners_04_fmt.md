# 3. 类型与声明

在本章中，我们将学习 C 语言中的内置类型和变量声明。

## 3.1 声明

*声明*用于声明一个（变量）名称。当我们声明一个变量时，需要指定其类型和变量名，编译器会为变量预留内存。这个被占用的空间在内存中被称为*对象*或*数据对象*。这些数据对象通过我们称之为*变量*的名称来访问。在使用变量之前，必须先声明它。声明变量时，我们将`type_name`放在`variable_name`之前，并以分号`;`结束整个语句。声明的伪代码如下所示：

```c
type_name variable_name;
```

我们可以通过逗号分隔来声明多个相同类型的变量：

```c
type_name variable_name1, variable_name2, variable_name3;
```

变量名可以包含字母和数字，但不能以数字开头。C 语言是区分大小写的语言，因此`myvar`和`MyVar`是两个不同且独立的名称。变量名不应以下划线开头，例如`_myvar`或`__myvar`。

## 3.2 简介

什么是*类型*？类型是一种属性，它描述了一个值的范围以及对这些值允许的操作。类型的实例被称为*对象*或*数据对象*。当我们声明一个变量时，就是在创建一个实例。

C 语言中有不同的内置类型。例如，一种类型可以容纳（存储）字符，另一种类型可以容纳整数，还有一些类型可用于存储浮点值。部分内置类型包括：

*   `char` – 存储字符值

*   `int` – 存储整数

*   `float` – 存储单精度浮点值

*   `double` – 存储双精度浮点值

我们的程序数据存储在计算机内存中。计算机内存是一个由称为*位*的内存单元组成的数组。一个位可以有两种状态，我们象征性地将其称为 1 和 0。一组 8 个位通常被称为一个*字节*。一个字节的内存有其自己的标签/编号，我们称之为*地址*。

我们可以将一个字节可视化为一个矩形区域，即内存中带有地址的已占用空间。这个地址是一个数字，通常用十六进制数表示：

![一个标有“0 乘以 10”的方形结构，用于说明字节。](img/502111_2_En_3_Fig1_HTML.jpg)

图 3-1 一个带有地址的字节

类型具有不同的大小。由不同类型变量表示的数据在内存中占用的字节数不同。例如，`char`类型的大小为*一个*字节。我们说它*长度为一个字节*，可用于存储单个字符。其他类型具有不同的大小。例如，`int`类型的大小可以是 4 个字节。

每种类型能容纳的值都有*下限*和*上限*，即类型可以存储的最小值或最大值。

有一些特殊的*限定符*可以应用于上述类型，例如*long*和*unsigned*。我们将在后续章节中更详细地讨论每种类型。

## 3.3 字符类型

`char`类型允许我们存储单个字符。要在`main`函数体内声明一个`char`类型的变量，我们编写：

```c
int main(void)
{
    char mychar;
}
```

语句`char mychar;`是一个*变量声明*。简单来说就是：*从现在开始，将有一个名为* `mychar` *的* `char` *类型变量*。我们也说`mychar`*是* `char` *类型*。

在函数`main`内部声明的变量也称为*局部变量*。它对于`main`函数来说是局部的。局部变量默认不会被初始化，并且包含随机值。一旦声明，我们就可以访问该变量。例如，我们可以使用赋值运算符为其赋值：

```c
int main(void)
{
    char mychar;
    mychar = 'a';
}
```

`main`函数体内的第一行声明了一个变量，第二行为其赋值为`'a'`。我们使用字符常量`'a'`，通过`=`赋值运算符为变量赋值。字符常量用单引号`''`括起来。字符常量的示例包括'a'、'A'和'z'。某些字符常量必须使用反斜杠字符`\`进行*转义*。一些转义序列字符包括：

*   *换行符* `'\n'`

*   *单引号字符* `'\''`

*   *双引号字符* `'\"'`

*   *制表符* `'\t'`

字符类型`char`也是一种整型。我们可以说它是一个小整数。在`char`类型中，每个字符常量都由*编码表*中对应的数字表示。这个编码表被称为*字符集*，根据实现的不同，它可能是 ASCII 或其他表。例如，前面的字符常量`'a'`在 ASCII 表中由数字`97`表示。因此，我们可以将值`97`赋给我们的`mychar`变量，底层的字节值将是相同的：

```c
int main(void)
{
    char mychar;
    mychar = 97;
}
```

它使用不同的常量表示相同的字节值，要么使用字符常量`'a'`，要么使用整数常量`97`。在大多数情况下，我们将使用字符常量为`char`变量赋值。

我们也可以将`char`类型视为一种小整数类型。

除了先声明变量再为其赋值，我们也可以*初始化*变量：

```c
int main(void)
{
    char mychar = 97;
}
```

要打印出变量的值，我们将使用`printf`函数。要打印单个变量的值，我们使用以下语法调用`printf`函数：

```c
printf("%格式说明符", 变量名);
```

如果要打印多个变量，我们将在双引号中使用多个格式说明符/占位符，后跟一个逗号分隔的变量列表：

```c
printf("%格式说明符 1 %格式说明符 2", 变量名 1, 变量名 2);
```

`%格式说明符 1`部分是变量`变量名 1`值的占位符和格式说明符。格式说明符指定了当我们将变量发送到输出/控制台窗口时，应如何格式化/解释该变量。`%格式说明符 2`是变量`变量名 2`值的占位符，以此类推。格式说明符也称为*转换说明符*。

要将字符变量作为实际字符打印出来，我们可以使用`c`格式说明符：

```c
#include <stdio.h>
int main(void)
{
    char mychar;
    mychar = 'a';
    printf("%c", mychar);
}
```

*输出：*

```
a
```

解释：`printf()`函数将数据写入*标准输出*，即我们的控制台窗口。`printf`函数可以接受多个参数。第一个参数是双引号括起来的文本。在双引号文本内部，有一个用于我们变量的占位符。这个占位符由一个起始的百分号**%**后跟*格式说明符*组成，在我们的例子中是**c**。不同的类型有不同的格式说明符。这些说明符决定了变量的值在引号文本中如何呈现/打印。

要打印字符变量的整数值，我们使用 `%d` 或 `%i` 格式说明符：

```c
#include <stdio.h>
int main(void)
{
    char mychar;
    mychar = 'a';
    printf("%d", mychar);
}
```

*输出：*

```
97
```

`char` 类型的大小为一个字节。这意味着 `mychar` 正好占用一个字节的内存存储空间。我们可以使用 `sizeof` 运算符来检查对象的大小。`sizeof` 运算符返回对象或类型的大小（以字节为单位）：

```c
#include <stdio.h>
int main(void)
{
    char mychar;
    mychar = 'a';
    printf("The size of a character object is %zu byte(s).", sizeof(mychar));
}
```

*输出：*

```
The size of a character object is 1 byte(s).
```

`%zu` 格式说明符用于 `sizeof` 运算符的返回类型。`char` 类型的范围因实现而异，但通常在 -128 到 +127 之间。

可以对整型（包括 `char` 类型）应用特殊的 `unsigned` 限定符。此限定符意味着该类型只能保存正值和零。内存大小仍为一个字节，但现在该类型可以保存两倍的正值。`unsigned char` 的最大值通常为 255。示例：

```c
#include <stdio.h>
int main(void)
{
    unsigned char mychar = 255;
    printf("The value of mychar is: %d", mychar);
}
```

*输出：*

```
The value of mychar is: 255
```

即使是像 `char` 类型这样简单的东西，也涉及相当多的理论，但我们不必担心。每个部分都附有大量的源代码示例和练习。

## 3.4 整型

整型 `int` 用于存储整数（整型）数值，并对其执行某些操作。要声明一个整型变量，我们编写 `int variable_name;`。让我们编写一个程序，声明一个整型变量并为其赋值：

```c
int main(void)
{
    int x;
    x = 123;
}
```

我们可以将不同的*整型常量*赋值给 `int` 变量。

## 整型类型与常量

第一种是`十进制整型常量`，由负数和正数表示，例如 `-256`、`0`、`128` 等。第二种是`八进制常量`。八进制常量以零 `0` 开头，后跟从 `0` 到 `7` 的数字。八进制常量的一个示例是 `012`，它等于十进制值 `10`。第三种是`十六进制常量`。此常量以 `0x` 或 `0X` 开头，后跟从 `0` 到 `9` 的符号和从 `A` 到 `F` 的字母。十六进制值 `0xA` 表示十进制数 `10`。让我们编写一个程序，使用十进制、八进制和十六进制表示法将值 `10` 赋值给三个不同的整型变量：

```c
int main(void)
{
int x;
x = 10;  // 十进制常量
int y;
y = 012; // 八进制常量
int z;
z = 0xA; // 十六进制常量
}
```

在此示例中，`x`、`y` 和 `z` 都具有相同的值 `10`（十），由三个不同的常量表示。所有这些常量都是 `int` 类型。

我们可以使用不同的格式说明符打印整数值，`%d` 用于十进制，`%o` 用于八进制，`%x` 或 `%X` 用于十六进制表示：

```c
#include <stdio.h>
int main(void)
{
int x;
x = 10;
printf("Decimal: %d Octal: %o Hexadecimal: %X", x, x, x);
}
```

`输出：`

```
Decimal: 10 Octal: 12 Hexadecimal: A
```

这里，我们打印出相同的值，但使用了三种不同的表示形式。

根据硬件和实现的不同，`int` 类型在内存中通常为 4 字节宽。它可以保存至少从 -32768 到 +32767 的值，但在我们的计算机上，此范围通常是从 -2147483648 到 +2147483647。

可以对 `int` 类型应用一些`修饰符`或`限定符`。它们是 `signed`、`unsigned`、`short` 和 `long`。整数默认是 `signed`（有符号）的，因此我们通常不写 `signed int`，而直接写 `int`。`unsigned` 限定符表示 `int` 类型只能保存正值和零。该类型的大小相同。无符号整数现在可以保存的正数是常规（有符号）`int` 的两倍。

`unsigned int` 的示例如下：

```c
#include <stdio.h>
int main(void)
{
unsigned int x = 123456789u;
printf("The value of an unsigned integer is: %u", x);
}
```

`输出：`

```
The value of an unsigned integer is: 123456789
```

我们可以重写前面的示例，省略 `int` 部分：

```c
#include <stdio.h>
int main(void)
{
unsigned x = 123456789u;
printf("The value of an unsigned integer is: %u", x);
}
```

`输出：`

```
The value of an unsigned integer is: 123456789
```

`注意`
在 `int` 类型上使用这些说明符中的任何一个时，我们可以省略 `int` 部分，只写说明符的名称。

无符号整型常量带有 `u` 或 `U` 后缀，例如我们的 `123456789u` 值。我们使用 `%u` 说明符来打印无符号整数的值。

可以应用的其他说明符是 `short` 和 `long`。这些说明符会改变整型的长度。`short` 类型通常长度为 `2` 字节，`long` 类型长度至少为 `4` 字节。以下是一个演示 `short` 和 `long` 类型使用的源代码示例：

```c
#include <stdio.h>
int main(void)
{
short x;
x = 1234;
printf("The value of a short integer is: %d\n", x);
long y;
y = 123456789l;
printf("The value of a long integer is: %ld\n", y);
}
```

`输出：`

```
The value of a short integer is: 1234
The value of a long integer is: 123456789
```

第一部分声明了一个 `short` 整数 `x`，并使用 `%d` 格式打印其值。`%d` 占位符后面的 `\n` 只是一个换行符，不是说明符的一部分。第二部分声明了一个 `long` 整数 `y`。长整型常量带有 `l` 或 `L` 后缀，例如我们的 `123456789l` 值。我们使用 `%ld` 格式来打印 `long` 整数的值。

这些类型说明符可以链接在一起，这样我们就可以拥有一个 `unsigned short`：

```c
#include <stdio.h>
int main(void)
{
unsigned short x;
x = 1234u;
printf("The value of an unsigned short integer is: %hu\n", x);
}
```

`输出：`

```
The value of an unsigned short integer is: 1234
```

这里，我们使用 `%hu` 格式说明符来格式化和打印 `unsigned short` 的值。我们的 `1234u` 常量也带有 `u` 后缀，因为它属于 `unsigned` 类型。`short` 类型没有特定的后缀。

要声明并打印 `unsigned long` 值，我们编写：

```c
#include <stdio.h>
int main(void)
{
unsigned long y;
y = 123456789ul;
printf("The value of an unsigned long variable is: %lu\n", y);
}
```

`输出：`

```
The value of an unsigned long variable is: 123456789
```

我们使用 `%lu` 格式来打印 `unsigned long` 的值。请注意，我们的 `123456789ul` 常量现在同时带有 `u` 和 `l` 后缀，因为它属于 `unsigned long` 类型。

从 C99 标准开始，还有一种 `long long` 整型，其长度至少为 `8` 字节。它的常量带有 `ll` 或 `LL` 后缀。要打印 `long long` 类型的值，我们使用 `%lld` 或 `%lli` 格式说明符：

```c
#include <stdio.h>
int main(void)
{
long long x;
x = 123456789ll;
printf("The value of a long long integer is: %lld", x);
}
```

请记住，至少要为 C99、C11、C17 或 C23 标准进行编译，使用以下命令行编译字符串：

```
gcc -Wall -std=c99 -pedantic source.c && ./a.out
```

或：

```
gcc -Wall -std=c11 -pedantic source.c && ./a.out
```

从 C99 开始，还可以有 `unsigned long long` 类型。它的常量带有 `ull`、`ULL`、`llu` 或 `LLU` 后缀。我们使用 `%llu` 格式说明符来打印该值：

```c
#include <stdio.h>
int main(void)
{
unsigned long long x;
x = 123456789llu;
printf("The value of an unsigned long long integer is: %llu", x);
}
```

## 3.5 浮点类型

有三种类型用于表示浮点数。第一种称为 `float`，第二种称为 `double`，第三种称为 `long double`。

### 3.5.1 float

`float` 类型是一种用于存储单精度浮点数的类型。该类型宽度为 4 字节。浮点数也称为`实数`。在诸如 `123.456` 这样的浮点数中，包含`整数部分` (123)、`小数点` (.) 和`小数部分` 456。要声明一个 `float` 类型的变量，我们这样写：

```c
int main(void)
{
float myfloat;
myfloat = 123.456f;
}
```

我们将描述两种用于表示浮点值的浮点常量。`浮点常量`，例如 `123.456f`，带有后缀 `f` 或 `F`，这使其成为 `float` 类型。同一个值用`指数常量`表示的形式为 `123456e-3f`。它表示 *123456* *乘以* *10* 的 *-3* *次方*。要使用指数常量表示数字 `100`，我们可以写成 `1e2f`。要使用十进制常量表示值 `0.123`，我们也可以写成 `.123`，省略前导的 `0`。

要打印出 `float` 类型的值，我们使用 `%f` 格式说明符：

```c
#include 
int main(void)
{
float myfloat;
myfloat = 123.456f;
printf("The value of a floating-point variable is: %f", myfloat);
}
```

`输出：`

```
The value of a floating-point variable is: 123.456001
```

这个示例打印出值 `123.456001`，因为 `%f` 格式说明符的默认精度是 `6`，所以它也会添加（不精确的）`001` 部分。要只打印出三位小数，我们使用 `%.3f` 格式：

```c
#include 
int main(void)
{
float myfloat;
myfloat = 123.456f;
printf("The value of a floating-point variable is: %.3f", myfloat);
}
```

现在输出是 `123.456`，因为 `%.3f` 说明符使用三个位置（字符/位数）来显示浮点值的小数部分。我们也可以使用 `%3.3f` 格式说明符来显式指定整数和小数部分的长度。

### 3.5.2 double

另一种用于存储浮点值的类型是 `double` 类型。它宽度为 8 字节，与 `float` 类型相比，提供了更高的精度和更大的范围。要声明一个 `double` 类型的变量，我们这样写：

```c
int main(void)
{
double d;
d = 123.456;
}
```

不带后缀的浮点常量，例如我们的 `123.456`，默认是 `double` 类型。因此，对于 `double` 类型的简单十进制常量，我们写成 `123.456`；对于指数常量，我们写成 `123456e-3`。

要打印出 `double` 类型的值，我们在 `printf` 函数中使用 `%f` 或 `%lf` 格式说明符：

```c
#include 
int main(void)
{
double mydouble;
mydouble = 123.456;
printf("The value of a double variable is: %.3f", mydouble);
}
```

`输出：`

```
The value of a double variable is: 123.456
```

何时使用 `float`，何时使用 `double`？这取决于上下文、硬件和我们的需求。`float` 比 `double` 占用更少的内存，可能比 `double` 更快，但精度较低。当需要更高精度时，我们可以选择 `double`。

通常，我们应该优先选择 `double` 而非 `float`。

### 3.5.3 long double

第三种浮点类型称为 `long double`。该类型具有更高的精度和更大的范围。要声明这种类型的变量，我们这样写：

```c
int main(void)
{
long double mylongdouble;
mylongdouble = 123456.789l;
}
```

`long double` 常量带有 `l` 或 `L` 后缀。要打印出 `long double` 的值，我们使用 `%Lf` 格式说明符：

```c
#include 
int main(void)
{
long double mylongdouble;
mylongdouble = 123456.789l;
printf("The value of a long double variable is: %.3Lf", mylongdouble);
}
```

`输出：`

```
The value of a long double variable is: 123456.789
```