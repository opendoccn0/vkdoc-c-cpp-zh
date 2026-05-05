# 35. 即将发布的 C23 标准

在撰写本文时，一个新的 C 标准正在制定中，非正式地称为 C23 或 C2X。该标准可能会在 2024 年发布，目前已有工作草案。目前，我们可以安装 gcc 13 或更高版本以尝试一些 C23 特性。在针对 C23 标准编译时，我们需要在编译字符串中包含 `-std=c2x` 标志。

## 35.1 constexpr

从 C23 开始，标记为 `constexpr` 的对象是在编译期间确定其值的常量。`constexpr` 对象必须在声明点完全初始化。尽管 `constexpr` 对象占用内存并具有地址，但它们是只读的。以下示例将 `constexpr` 存储说明符应用于几个不同的对象：

```
#include 
int main(void)
{
constexpr int x = 123;
constexpr unsigned u = 456u;
constexpr char mystring[] = {"Hello."};
printf("The value of x is: %d\n", x);
printf("The value of u is: %u\n", u);
printf("The value of mystring is: %s\n", mystring);
}
```

*输出：*

```
The value of x is: 123
The value of u is: 456
The value of mystring is: Hello.
```

`constexpr` 对象也可以用作其他常量表达式中的初始化器。示例：

```
#include 
int main(void)
{
constexpr int x = 10;
enum
{
FIRST = x,
SECOND,
THIRD
};
constexpr int y = x;
static int myvar = x + 20;
int myarray[x]; // 有效，不是变长数组
printf("The value of x is: %d\n.", x);
printf("The value of y is: %d\n.", y);
printf("The value of myvar is: %d\n.", myvar);
printf("Declared an array of %d elements. Valid, not a VLA.\n", x);
}
```

*输出：*

```
The value of x is: 10
The value of y is: 10
The value of myvar is: 30
Declared an array of 10 elements. Valid, not a VLA.
```

此示例使用 `constexpr` 对象来初始化枚举器、另一个 `constexpr` 对象、静态变量以及数组声明内部。与在运行时确定值的常规常量不同，`constexpr` 对象的值在编译期间确定，并且可以安全地用于声明数组的大小，而不会参与创建变长数组。

## 35.2 二进制整数常量

C23 标准引入了二进制整数常量。二进制常量以 `0b` 或 `0B` 序列开头，后跟二进制数字 1 和/或 0。这允许我们使用二进制表示法来写出整数变量的值。示例：

```
#include 
int main(void)
{
int x = 0b1010;
printf("The value of the integer variable x is: %d\n", x);
}
```

*输出：*

```
The value of the integer variable x is 10
```

`0b1010` 整数常量是十进制数 10 的二进制表示。与以前的标准一样，如果需要，我们也可以向二进制常量添加整数后缀。让我们重写前面的示例以改用 `unsigned` 类型：

```
#include 
int main(void)
{
unsigned x = 0b1010u;
printf("The value of the unsigned variable x is: %u\n", x);
}
```

*输出：*

```
The value of the unsigned variable x is: 10
```

我们为整数常量添加了 `u` 后缀，以避免从 `int` 到 `unsigned` 的隐式转换。

现在让我们编写一个示例，该示例使用十进制、十六进制、八进制和二进制整数常量来表示相同的值 100：

```
#include 
int main(void)
{
int x1 = 100; // 十进制
int x2 = 0x64; // 十六进制
int x3 = 0144; // 八进制
int x4 = 0b01100100; // 二进制
printf("The value of the variable x1 is: %d\n", x1);
printf("The value of the variable x2 is: %d\n", x2);
printf("The value of the variable x3 is: %d\n", x3);
printf("The value of the variable x4 is: %d\n", x4);
}
```

*输出：*

```
The value of the variable x1 is: 100
The value of the variable x2 is: 100
The value of the variable x3 is: 100
The value of the variable x4 is: 100
```

## 35.3 true 和 false

从 C23 开始，我们不必包含任何特定的头文件来定义可以为其分配 `true` 或 `false` 值的 `bool` 变量。这些预定义的 `true` 和 `false` 常量现在已成为 C23 中的关键字。示例：

```
#include 
int main(void)
{
bool condition = true;
if (condition)
{
printf("The condition is true.\n");
}
else
{
printf("The condition is false.\n");
}
}
```

*输出：*

```
The condition is true
```

在 C23 之前，我们必须包含 `<stdbool.h>` 头文件才能使用 `bool` 类型。



## 35.4 nullptr

C23 引入了一个新关键字 `nullptr`，用于表示一个*空指针常量*。该值是底层 `nullptr_t` 类型的一个预定义常量。该类型定义在 `<stddef.h>` 头文件中。在 C23 之前，我们必须使用 `NULL`、`(void*)` 或 `0` 来将指针设置为空指针常量。

根据具体实现的不同，这可能会引发问题，因为 `NULL` 是一个宏。从 C23 开始，我们可以使用关键字 `nullptr` 将指针初始化为空指针常量。示例：

```
#include 
#include 
int main(void)
{
int *p1 = nullptr;
double *p2 = nullptr;
struct MyStruct *p3 = nullptr;
printf("The value of the p1 pointer is: %p.\n", (void*)p1);
printf("The value of the p2 pointer is: %p.\n", (void*)p2);
printf("The value of the p3 pointer is: %p.\n", (void*)p3);
}
```

*输出：*

```
The value of the p1 pointer is: (nil).
The value of the p2 pointer is: (nil).
The value of the p3 pointer is: (nil).
```

## 35.5 空初始化器 ={}

在 C23 中，我们可以使用 `={}` 语法（而非 `={0}`）为变量、数组和结构体使用空初始化器。当我们使用空初始化器显式初始化一个对象时，其底层值会被清零，我们无需再使用 `memset` 函数。示例：

```
#include 
int main(void)
{
int x = {};
struct MyStruct
{
int a;
double b;
} s = {};
int arr[5] = {};
printf("The value of x is: %d.\n", x);
printf("The value of s.a is: %d.\n", s.a);
printf("The value of s.b is: %f.\n", s.b);
printf("The array values are: ");
for (int i = 0; i < 5; i++)
{
printf("%d ", arr[i]);
}
}
```

*输出：*

```
The value of x is: 0.
The value of s.a is: 0.
The value of s.b is: 0.000000.
The array values are: 0 0 0 0 0
```

## 35.6 #embed

`#embed` 预处理指令用于在我们的程序/构建中包含二进制资源。

要使用 `#embed` 指令，用某个外部 *somefile.dat* 文件的内容初始化单个变量，我们可以这样写：

```
int main(void)
{
int x = {
#embed "somefile.dat"
};
}
```

上述示例仅在 *somefile.dat* 只产生一个值时有效。

要使用 *somefile.dat* 初始化一个结构体，我们可以这样写：

```
#include 
int main(void)
{
struct MyStruct
{
int x;
double d;
};
struct MyStruct s = {
// 用逗号分隔的整型常量表达式初始化每个字段
#embed "somefile.dat"
};
}
```

在这个示例中，我们使用了 `#embed` 预处理指令来初始化一个结构体，因为该指令可以产生以下内容之一：

*   逗号分隔的整型常量表达式列表
*   单个整型常量表达式
*   无内容（以上都不是）

要使用二进制资源（例如外部图片）的内容初始化一个固定宽度的 `unsigned` 整型数组，我们可以这样写：

```
#include 
#include 
int main(void)
{
const uint8_t arr[] = {
#embed "somefile.jpg"
};
}
```

要使用文本文件的内容初始化一个字符数组，我们可以这样写：

```
#include 
#include 
int main(void)
{
const char arr[] = {
#embed "myfile.txt"
};
}
```

`#embed` 指令也可以带有参数。我们要讨论的第一个参数是 `if_empty` 参数。如果二进制资源为空（例如，文件是空的），则 `if_empty` 的内容会替换该指令。如果资源非空，则 `if_empty` 令牌的内容会被忽略。让我们修改前面的示例，检查文件是否为空，如果为空，则使用 `if_empty` 参数将一些内容放入我们的字符数组中。示例：

```
#include 
int main(void)
{
const char arr[] = {
#embed "myfile.txt" if_empty('N', 'o ', ' ', 'd', 'a', 't', 'a')
, '\0'};
}
```

在这个示例中，我们还添加了 `'\0'` 的值，这是一个空终止字符。

在需要初始化单个变量的场景中，`if_empty` 令牌可以简单地包含零：

```
#include 
int main(void)
{
int x = {
#embed "somefile.dat" if_empty(0)
};
}
```

如果我们只想嵌入资源的一部分，我们可以限制读取的资源元素数量（不是字节，而是资源元素）。一个只从外部资源嵌入前十个元素的示例：

```
#include 
int main(void)
{
const char arr[] = {
#embed "myfile.txt" limit(10)
};
}
```

现在，我们的数组应该只有十个元素。

## 35.7 属性

多年来，存在许多由实现定义的语言扩展。C23 中采用属性是为了提供一种统一的、标准的语法来指定这些扩展/属性。属性主要用于声明和定义中，并且可以关联到类型、变量、声明和代码。属性的语法是：

```
[[attribute-list]] what_the_attribute_relates_to
```

其中一个属性是 `[[deprecated]]`。它将声明标记为已弃用/过时，导致编译器发出警告。示例：

```
#include 
// 已弃用的定义
[[deprecated]]
void myoldfunction()
{
printf("This is a deprecated function.\n");
}
int main(void)
{
myoldfunction();
printf("Using deprecated code.\n");
}
```

其他一些属性包括：

*   `[[fallthrough]]` – 用于预期从前一个 case 中落空的情况
*   `[[maybe_unused]]` – 当我们想要抑制编译器对未使用名称的警告时
*   `[[nodiscard]]` – 当我们期望编译器在返回值被丢弃时发出警告时

## 35.8 无参数函数声明

我们现在可以声明一个不接受任何参数的函数，而无需在括号内包含 `void` 文本。我们现在可以确保函数的行为符合预期。示例：

```
#include 
void noparamsfn()
{
printf("This function does not accept parameters.\n");
}
int main(void)
{
noparamsfn();
}
```

*输出：*

```
This function does not accept parameters.
```

## 35.9 strdup 函数

`strdup` 函数返回一个指向字符串副本的指针。它的实现方式如同使用 `malloc` 为副本分配了空间。该函数在 `<string.h>` 头文件中声明，并具有以下语法：

```
char *strdup(const char* arg);
```

通过 `strdup` 获得的指针之后必须被释放。示例：

```
#include 
#include 
#include 
int main(void)
{
const char *s1 = "This will be duplicated.";
char *s2 = strdup(s1);
printf("The result is: %s\n", s2);
free(s2);
}
```

*输出：*

```
The result is: This will be duplicated.
```

还有一个 `strndup` 变体，它从源字符串复制 `N` 个字节，并具有以下语法：

```
char *strndup(const char* arg, size_t N);
```

示例：

```
#include 
#include 
#include 
int main(void)
{
const char *s1 = "This will be duplicated.";
char *s2 = strndup(s1, 17);
printf("The result is: %s\n", s2);
free(s2);
}
```

*输出：*

```
The result is: This will be dupl
```



## 35.10 memccpy 函数

`memccpy` 函数将数据从 *source* 指向的数据对象复制到 *destination* 指向的内存/对象。该函数在满足以下任一条件时停止复制：

*   已复制 N 个字符。
*   找到字符 c。

该函数在 `<string.h>` 头文件中声明，语法如下：

```
void *memccpy(void *restrict destination, const void *restrict source, int c, size_t N);
```

示例：

```
#include 
#include 
int main(void)
{
const char source[] = "Copy this until ~ is found.";
char destination[sizeof source];
const char stopchar = '~';
void *p = memccpy(destination, source, stopchar, sizeof destination);
if (p)
{
printf("找到终止字符。结果为：\n");
printf("%s\n", destination);
}
else
{
printf("未找到终止字符。结果为：\n");
printf("%s\n", destination);
}
}
```

*输出：*

```
找到终止字符。结果为：
Copy this until ~
```

如果找到终止字符 `stopchar`，该函数会返回一个指针，指向 `destination` 字符串中 `stopchar` 之后的下一个字符。如果未找到终止字符，则返回空指针。

