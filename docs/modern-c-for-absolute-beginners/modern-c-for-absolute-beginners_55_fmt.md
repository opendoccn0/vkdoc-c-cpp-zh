# 位运算符

到目前为止，我们都是以字节为单位来讨论数据。一个*字节*是内存/数据存储中可寻址的最小区域。我们通过变量和指针来访问和操作这块内存。一个字节可以用来表示单个 `char` 变量的值。四个字节可以用来表示单个 `int` 的值。

一个字节通常由八个更小的部分组成，称为*位*。一个位可以有两个值之一，我们象征性地将其称为 0 和 1。表示十进制数 1 的单个字节可以具有以下位表示：

![](img/502111_2_En_50_Fig1_HTML.jpg)

一个 8 位的数组示意图。依次为 0, 0, 0, 0, 0, 0, 0, 1。

图 C-1

表示十进制数 1 的八个位

表示十进制值 10 的单个字节（通常，取决于实现和字节序）具有以下位：

![](img/502111_2_En_50_Fig2_HTML.jpg)

一个 8 位的数组示意图。依次为 0, 0, 0, 0, 1, 0, 1, 0。

图 C-2

表示十进制数 10 的八个位

位运算符允许我们以多种方式操作一个或多个字节的各个位。我们讨论的第一个位运算符是按位取反运算符 `~`。

## 按位非运算符 ~

按位非运算符 `~`，也称为*一元补码运算符*，返回对表达式中的每个位进行转换/翻转后的结果。该运算符具有以下签名：

```
~integral_type_expression
```

每个位的值 1 变为 0，值 0 变为 1。以下示例翻转整数常量 10 的位，并将结果存储到我们的 `char` 变量中：

```c
#include <stdio.h>
int main(void)
{
    char c = 10;
    printf("The value is: %d\n", c);
    printf("Applying the bitwise ~ operation...\n");
    c = ~10; // 按位非
    printf("The value is: %d\n", c);
}
```

*输出：*

```
The value is: 10
Applying the bitwise ~ operation...
The value is: -11
```

此示例首先将值 10 赋值给我们的 `char` 变量 `c`。请记住，我们可以将数字和字符常量都赋值给 char 变量。十进制值 `10` 等于二进制值 `00001010`。现在，我们的字节可能看起来像这样：

![](img/502111_2_En_50_Fig3_HTML.jpg)

一个 8 位的数组示意图。它依次读取 0、0、0、0、1、0、1 和 0。

图 C-3

表示十进制值 10 的八个位

接下来，我们使用 `~10` 表达式对整数常量 `10` 执行按位非运算，并将结果赋值给我们的 `char` 变量。所有位都被翻转，结果字节现在看起来像这样：

![](img/502111_2_En_50_Fig4_HTML.jpg)

一个 8 位的数组示意图。它依次读取 1、1、1、1、0、1、0 和 1。

图 C-4

表示十进制值 -11 的八个位

我们的变量 `c` 现在保存十进制值 `-11`，二进制表示为 `11110101`。

## 按位移位运算符 << 和 >>

按位移位运算符 `<<` 和 `>>` 返回将整数表达式的位向左/右移动 N 位后的结果。按位操作数具有以下签名：

*   `integral_expression << n_places` – 将位向左移动 *n_places* 位
*   `integral_expression >> n_places` – 将位向右移动 *n_places* 位

要将位向左移动四位，我们编写：

```c
#include <stdio.h>
int main(void)
{
    char c = 10;
    printf("The value before the bit shifting is: %d\n", c);
    c = c << 4;
    printf("The value after the bit shifting is: %d\n", c);
}
```

*输出：*

```
The value before the bit shifting is: 10
The value after the bit shifting is: -96
```

此示例将十进制值 10 赋值给我们的 `char` 变量。然后，它执行左移四位，并将结果赋值给同一个变量。向左移位时，空出的位用零填充。左移前，值为 10 的字节看起来像这样：

![](img/502111_2_En_50_Fig5_HTML.jpg)

一个 8 位的数组示意图。它依次读取 0、0、0、0、1、0、1 和 0。

图 C-5

表示数字 10 的八个位

左移四位后，字节看起来像这样：

![](img/502111_2_En_50_Fig6_HTML.jpg)

一个 8 位的数组示意图。它依次读取 1、0、1、0、0、0、0 和 0。

图 C-6

表示值 -96 的八个位

二进制值 `10100000` 等于十进制值 `-96`。

如果我们想将位向右移动四位，我们使用右移运算符 `>>`。示例：

```c
#include <stdio.h>
int main(void)
{
    char c = 10;
    printf("The value before the bit shifting is: %d\n", c);
    c = c >> 4;
    printf("The value after the bit shifting is: %d\n", c);
}
```

*输出：*

```
The value before the bit shifting is: 10
The value after the bit shifting is: 0
```

在此示例中，我们执行了向右移动四位的右移操作。在这种情况下，空出的位用零填充。

当对有符号整数执行右移时，空出的位根据具体实现用 0 或符号位填充。以下是一个将有符号数的位移动四位的示例：

```c
#include <stdio.h>
int main(void)
{
    char c = -10;
    printf("The value before the bit shifting is: %d\n", c);
    c = c >> 4;
    printf("The value after the bit shifting is: %d\n", c);
}
```

*输出：*

```
The value before the bit shifting is: -10
The value after the bit shifting is: -1
```

这里，我们执行向右移动四位的位移操作。空出的位用符号位值填充（空出的位用 1 填充），结果得到十进制值 -1。移位前，十进制值为 -10 的字节看起来像这样：

![](img/502111_2_En_50_Fig7_HTML.jpg)

一个 8 位的数组示意图。它依次读取 1、1、1、1、0、1、1 和 0。

图 C-7

表示值 -10 的八个位

将所有位向右移动四位并用 1 填充空出的位后，字节看起来像这样：

![](img/502111_2_En_50_Fig8_HTML.jpg)

一个 8 位的数组示意图。它依次读取 1、1、1、1、1、1、1 和 1。

图 C-8

表示数字 -1 的八个位

提示

尝试移动小于 -16 的值的位，以观察除 -1 之外的其他结果。

以下示例将无符号值 256u 向右移动四位：

```c
#include <stdio.h>
int main(void)
{
    unsigned x = 256u;
    printf("The value before the bit shifting is: %d\n", x);
    x = x >> 4;
    printf("The value after the bit shifting is: %d\n", x);
}
```

*输出：*

```
The value before the bit shifting is: 256
The value after the bit shifting is: 16
```

在此示例中，我们使用了一个 `unsigned int` 类型的变量，其十进制值为 256u。由于 `unsigned` 可以是 4 字节长，十进制数 256 可以有以下二进制表示：

```
00000000 00000000 00000001 00000000
```

将所有位向右移动四位后，二进制值可能看起来像这样：

```
00000000 00000000 00000000 00010000
```

前面的位表示十进制值 16。

注意

多字节类型中字节的顺序取决于字节序。

字节序是多字节数据/内存中字节的顺序（字节序列）。大端序将最高有效字节存储在开头。小端序将最高有效字节存储在多字节内存区域的末尾。

## 按位与运算符 &

按位与运算符 `&` 返回对左侧表达式的位与右侧参数对应位执行*逻辑与*运算的结果。`&` 运算符的语法如下：

```
left_integral_expression & right_integral_expression
```

# 按位与运算

如果左侧和右侧表达式的位均为 1，则结果为 1，否则为 0。下表展示了按位与运算的结果：

| X | Y | X & Y |
|---|---|-------|
| 1 | 1 | `1`   |
| 0 | 1 | `0`   |
| 1 | 0 | `0`   |
| 0 | 0 | `0`   |

一个使用 1111 和 1010 模式进行逻辑与按位运算的示例：

```c
#include <stdio.h>
int main(void)
{
    unsigned x = 255;
    printf("按位与运算前的值: %d\n", x);
    x = x & 0xffff; // 0xffff 对应 1111 模式
    printf("使用 1111 掩码进行按位与运算后的值: %d\n", x);
    unsigned y = 255;
    printf("按位与运算前的值: %d\n", y);
    y = y & 0xaaaa; // 0xaaaa 对应 1010 模式
    printf("使用 1010 掩码进行按位与运算后的值: %d\n", y);
}
```

*输出：*

```
按位与运算前的值: 255
使用 1111 掩码进行按位与运算后的值: 255
按位与运算前的值: 255
使用 1010 掩码进行按位与运算后的值: 170
```

此示例对其两个操作数应用按位 `&` 运算符。首先，它使用十六进制常量 `0xffff` 作为其右侧表达式。`0xffff` 的值对应 1111 模式。`255 & 0xffff` 表达式的结果与原始值 255 相同。接下来，我们对 `y` 的位与十六进制常量 `0xaaaa` 的位执行按位与运算。`0xaaaa` 的值对应 `1010` 模式，`255 & 0xaaaa` 表达式的结果是十进制数 170。

## 其他按位运算符

请注意，还有其他按位运算符。它们是：

*   按位或 `|`
*   按位异或 `^`
*   复合左移赋值 `>>=`
*   复合右移赋值 `<<=`