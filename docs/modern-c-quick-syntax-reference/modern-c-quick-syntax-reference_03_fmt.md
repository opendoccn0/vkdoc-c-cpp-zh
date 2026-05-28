# 3. 变量

变量用于在程序执行期间存储数据。

## 数据类型

根据你需要存储的数据类型，C 语言中有几种不同的内置数据类型。下表列出了所谓的简单类型或基本类型。它们包括四种整数类型、三种浮点类型以及 `char` 类型。

| 数据类型 | 大小（字节） | 描述 |
| --- | --- | --- |
| `char` | 1 | 整数或字符 |
| `short` `int` `long` `long long` | 2, 4, 4 或 8 | 整数 |
| `float` `double` `long double` | 4, 8, 8 或 16 | 浮点数 |

在 C 语言中，数据类型的确切大小不是固定的。上表显示的大小是 32 位和 64 位系统上常见的大小。C 标准仅指定了保证支持的最小范围。`char` 的最小大小为 8 位，`short` 和 `int` 为 16 位，`long` 为 32 位，而 `long long` 必须至少包含 64 位。大多数现代编译器将 `int` 设为 32 位，这几乎普遍意味着 4 个字节。表中的每个整数类型也必须至少与前一个类型一样大。浮点类型也是如此，每个类型必须至少提供与前一个类型相同的精度。

## 声明变量

在使用变量之前，必须先声明（创建）它。要声明变量，首先指定变量要保存的数据类型，后跟一个标识符，即变量的名称。

```
int myInt;
```

标识符可以由字母、数字和下划线组成，但不能以数字开头。它也不能包含空格或特殊字符，并且不能是保留关键字。

```
int _myInt32; /* 允许 */
int 32Int;    /* 不正确（以数字开头） */
int my Int;   /* 不正确（包含空格） */
int Int@32;   /* 不正确（包含特殊字符） */
int int;      /* 不正确（保留关键字） */
```

请注意，C 语言是一种区分大小写的编程语言，因此大写和小写字母具有不同的含义。

## 赋值变量

要为已声明的变量赋值，请使用等号，即赋值运算符（`=`）。这被称为赋值或初始化变量。

```
myInt = 50;
```

声明和赋值可以合并为一条语句。当变量被赋值后，它就变成了*已定义*的。

```
int myInt = 50;
```

如果需要创建多个相同类型的变量，有一种使用逗号运算符（`,`）的简写方法。

```
int x = 1, y = 2, z;
```

一旦变量被定义（声明并赋值），你可以通过直接引用变量名来使用它。例如，要将值复制给另一个变量，可以使用以下方法。

```
int a = x;
```

## 打印变量

除了字符串，`printf` 函数还可用于将值和变量打印到标准输出流。这是通过将格式说明符嵌入到字符串中要打印值的位置来实现的。每个说明符必须与 `printf` 中相应类型的一个参数匹配，如下例所示。

```
#include <stdio.h>
int main() {
    int x = 5;
    printf("x is %d and 2+3 is %d", x, 2+3);
}
```

`%d` 说明符用于显示 `char`、`short` 或 `int` 类型的整数。其他常用的格式说明符见下表。

| 说明符 | 输出 |
| --- | --- |
| `%d` 或 `%i` | `char`、`short` 或 `int` |
| `%c` | 字符 |
| `%s` | 字符串 |
| `%f` | `float` 或 `double` |
| `%Lf` | `long double` |
| `%ld` | `long int` |
| `%lld` | `long long int` |
| `%u` | 无符号 `char`、`short` 或 `int` |
| `%lu` | 无符号 `long int` |
| `%llu` | 无符号 `long long int` |
| `%p` | 指针地址 |

有关 `printf` 和其他标准库函数的更多信息，请访问 [`cplusplus.com`](http://cplusplus.com) 上的 C 库参考。^(⁴)

## 整数类型

根据变量需要存储的数字大小，有四种原生整数（整型）类型可供使用。这里给出了在 32 位和 64 位系统上的典型范围。

```
char  myChar  = 0; /* -128   to +127 */
short myShort = 0; /* -32768 to +32767 */
int   myInt   = 0; /* -2³¹  to +2³¹-1 */
long  myLong  = 0; /* -2³¹  to +2³¹-1 */
```

C99 增加了对 `long long` 数据类型的支持，该类型保证至少为 64 位。

```
long long myLL = 0; /* -2⁶³ to +2⁶³-1 */
```

要确定数据类型的精确大小，可以使用 `sizeof` 运算符。该运算符返回该类型在你所编译的系统上占用的字节数。返回的类型是 `size_t`，它是整数类型的别名。C99 引入了说明符 `%zu`，作为使用 `printf` 格式化此类型的可移植方式。Visual Studio 不支持此说明符，而是使用 `%Iu`。

```
#include <stdio.h>
int main(void) {
    size_t s = sizeof(int);
    printf("%zu", s); /* "4" (C99) */
    printf("%Iu", s); /* "4" (Visual Studio) */
}
```

除了标准的十进制表示法，整数还可以使用八进制或十六进制表示法进行赋值。以下值都表示同一个数字，即十进制表示法中的 50。

```
int myDec = 50;   /* decimal notation */
int myOct = 062;  /* octal notation (0) */
int myHex = 0x32; /* hexadecimal notation (0x) */
```

## 有符号与无符号

默认情况下，C 语言中的所有整数类型都是有符号的，因此可以包含正数和负数。这可以使用 `signed` 关键字显式指定。

```
signed char  myChar;   /* -128   to +127 */
signed short myShort;  /* -32768 to +32767 */
signed int   myInt;    /* -2³¹  to +2³¹-1 */
signed long  myLong;   /* -2³¹  to +2³¹-1 */
signed long long myLL; /* -2⁶³  to +2⁶³-1 */
```

如果只需要存储正值，可以将整数类型声明为 `unsigned`，以将其上限范围扩大一倍。

```
unsigned char  uChar;   /* 0 to 255 */
unsigned short uShort;  /* 0 to 65535 */
unsigned int   uInt;    /* 0 to 2³²-1 */
unsigned long  uLong;   /* 0 to 2³²-1 */
unsigned long long uLL; /* 0 to 2⁶⁴-1 */
```

当打印无符号值时，对于无符号的 `char`、`short` 和 `int` 类型，使用说明符 `%u`。无符号 `long` 类型使用 `%lu` 指定，无符号 `long long` 使用 `%llu` 指定。

```
unsigned int uInt = 0;
printf("%u", uInt); /* "0" */
```

`signed` 和 `unsigned` 关键字可以单独用作类型，此时编译器会假定为 `int` 类型。

```
unsigned uInt; /* unsigned int */
signed sInt;   /* signed int */
```

同样，`short` 和 `long` 数据类型是 `short int` 和 `long int` 的缩写。

```
short myShort; /* short int */
long myLong;   /* long int */
```

## 定长整数

如前所述，整数类型的实际大小取决于具体实现。为了更精确地指定大小，C99 标准引入了一些精确宽度的整数类型。可以通过包含 `stdint.h` 标准头文件来启用它们。

```
#include <stdint.h>
/* Signed exact-width integers */
int8_t  iSmall;  /* 8 bits */
int16_t iMedium; /* 16 bits */
int32_t iLarge;  /* 32 bits */
int64_t iHuge;   /* 64 bits */
```

这些类型的无符号版本也可用。与有符号版本一样，这些精确宽度的整数类型保证在所有实现中具有相同的位数。

```
## 无符号精确宽度整数

```c
/* Unsigned exact-width integers */
uint8_t  uSmall;  /* 8 bits */
uint16_t uMedium; /* 16 bits */
uint32_t uLarge;  /* 32 bits */
uint64_t uHuge;   /* 64 bits */
```

建议在可用时使用定长整数，以便更容易地跟踪整数变量的范围，并增强程序的可移植性。符合 C99 之前标准的编译器可能提供具有不同类型名称的定长整数。例如，Visual Studio 内置支持以下有符号精确宽度整数。

```c
/* Visual Studio signed exact-width integers */
__int8  iSmall;  /* 8 bits */
__int16 iMedium; /* 16 bits */
__int32 iLarge;  /* 32 bits */
__int64 iHuge;   /* 64 bits */
```

## 浮点类型

浮点类型可以存储不同精度的实数。

```c
float myFloat;    /* ~7 digits */
double myDouble;  /* ~15 digits */
long double myLD; /* typically same as double */
```

这里显示的精度指的是总位数。`float` 可以精确表示大约 7 位数字，而 `double` 可以处理大约 15 位数字。

```c
float myFloat = 12345.678;
printf("%f", myFloat); /* "12345.677734" */
```

打印浮点数时，你可以将小数位数限制为，例如，两位，如下所示。

```c
printf("%.2f", myFloat); /* "12345.68" */
```

浮点数可以使用十进制、指数或十六进制表示法表示。指数（科学）表示法通过添加 `E` 或 `e` 后跟十进制指数来使用，而十六进制浮点表示法使用 `P` 或 `p` 来指定二进制指数。对十六进制表示法的支持直到 C99 才标准化。

```c
double fDec = 1.23;
double fExp = 3e2;   /* 3*10² = 300 */
double fHex = 0xAp2; /* 10*2² = 40 */
```

## 字面量后缀

整数字面量（常量）通常被编译器视为 `int` 类型，如果数值过大则会使用更大的类型。可以通过在字面量后添加后缀来改变这一规则。对于整数，后缀可以是 `U` 和 `L` 的组合，分别代表无符号和 `long` 类型。C99 标准还为 `long long` 类型增加了 `LL` 后缀。这些字母的顺序和大小写无关紧要。

```c
int i = 10;
long l = 10L;
unsigned long ul = 10UL;
```

浮点字面量被视为 `double` 类型。可以使用 `F` 或 `f` 后缀来指定该字面量为 `float` 类型。同样，`L` 或 `l` 后缀用于指定 `long double` 类型。

```c
float f = 1.23F;
double d = 1.23;
long double ld = 1.23L;
```

编译器会隐式地将字面量转换为所需的任何类型，因此通常不需要对字面量进行这种类型区分。如果为 `float` 变量赋值时省略了 `F` 后缀，编译器可能会发出警告，因为从 `double` 到 `float` 的转换会损失精度。

## 字符类型

`char` 类型通常用于表示 ASCII 字符。此类字符常量用单引号括起来，可以存储在 `char` 类型的变量中。

```c
char c = 'x'; /* 赋值为 120 (x 的 ASCII 码) */
```

当使用 `%c` 格式说明符打印 `char` 时，会显示其对应的 ASCII 字符。

```c
printf("%c", c); /* "x" */
```

使用 `%d` 说明符则可以显示其数值。

```c
printf("%d", c); /* "120" */
```

## 布尔类型

C99 引入了 `_Bool` 类型以增强与 C++ 的兼容性。此类型的变量可以存储布尔值，即只能为 1（真）或 0（假）的值。

```c
_Bool b = 0; /* 假值 */
```

`_Bool` 类型通常通过标准头文件 `stdbool.h` 定义的别名 `bool` 来访问。该头文件还定义了宏 `true` 和 `false`，作为 1 和 0 的别名。

```c
#include <stdbool.h>
bool b = true; /* 真值 */
```

## 变量作用域

变量的作用域指的是程序中可以使用该变量的代码区域。C 语言中的变量既可以全局声明，也可以局部声明。全局变量声明在任何代码块之外，声明后可在程序的任何位置访问。而局部变量声明在函数内部，仅能在声明它的函数内访问。局部变量的生命周期也是有限的。全局变量在程序运行期间一直保持分配状态，而局部变量在其函数执行完毕后会被销毁。

```c
int globalVar; /* 全局变量 */
int main(void) {
    int localVar; /* 局部变量 */
}
```

这些变量的默认值也不同。全局变量会被编译器自动初始化为零，而局部变量则完全不会被初始化。因此，未初始化的局部变量将包含该内存位置中已有的任意垃圾值。

```c
int globalVar; /* 初始化为 0 */
int main(void) {
    int localVar; /* 未初始化 */
}
```

使用未初始化的变量是一种常见的编程错误，可能导致意外结果。因此，在声明局部变量时始终为其赋予初始值是一个好习惯。

```c
int main(void) {
    int localVar = 0; /* 初始化为 0 */
}
```

在 C89 中，局部变量必须在其作用域内的任何其他语句之前声明。后来的 C99 标准改变了这一规则，允许变量在函数作用域内的任何位置声明，这更加直观。

```c
int main(void) {
    int var1;
    /* 其他语句 */
    int var2; /* 仅限 C99 */
}
```

脚注 1
```