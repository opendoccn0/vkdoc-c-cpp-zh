# 6. 字符串与文本应用

在本章中，你将通过探索如何使用字符数组来表示字符串，来扩展你对数组的知识。你经常需要将文本字符串作为一个整体来处理。C 语言没有提供字符串数据类型。相反，C 语言使用 `char` 类型的元素数组来存储字符串。本章将向你展示如何创建和使用存储字符串的变量，以及标准库函数如何极大地简化字符串处理（包括 C 库扩展 1）。

在本章中，你将学习

* 如何创建字符串变量

* 如何将两个或多个字符串连接成一个字符串

* 如何比较字符串

* 如何使用字符串数组

* 有哪些库函数可用于处理字符串以及如何应用它们

## 什么是字符串？

你已经见过许多字符串常量的例子。字符串常量（字符串字面量是该数据结构的另一个同义词）是指一对双引号之间的字符或符号序列。编译器会将一对双引号之间的任何内容解释为字符串，包括任何特殊字符和嵌入的空格。每次你使用 `printf()` 函数显示消息时，你都将该消息定义为一个字符串常量。以下语句说明了这一点：

```
printf("This is a string.");
printf("This is on\ntwo lines!");
printf("For \" you write \\\".");
```

前面代码中使用的三个字符串如图 6-1 所示。存储在内存中的字符代码的十进制值显示在字符下方。

![img/311070_7_En_6_Fig1_HTML.png](img/311070_7_En_6_Fig1_HTML.png)

一组三个字符串示意图。顶部示意图标题为“this is a string”，包含各种字母和句点序列，每个序列分配了不同的值。中间示意图标题为“this is on or two lines”，包含几个字母和值的序列。底部示意图标题为“for you write with quotations”，内容相同。

图 6-1

内存中的字符串示例

第一个字符串是一个简单的字母序列，后跟一个句点。`printf()` 函数将输出此字符串为：

```
This is a string.
```

第二个字符串中嵌入了一个换行符，因此该字符串将显示在两行上：

```
This is on
two lines!
```

第三个字符串可能看起来有点令人困惑，但输出应该能使其更清晰：

```
For " you write \".
```

你必须在字符串中将双引号指定为转义序列 `\"`，因为编译器会将没有反斜杠前缀的显式双引号解释为字符串分隔符。当你想在字符串中包含反斜杠时，还必须使用转义序列 `\\`，因为字符串中的反斜杠总是向编译器发出转义序列开始的信号。

如图 6-1 所示，每个字符串的末尾都会添加一个代码值为 0 的特殊字符，以标记其结束位置。此字符称为空字符，你将其写为 `\0`。字符串总是以空字符结尾，因此字符串的长度总是比字符串中的字符数多一。

警告
不要将空字符与 `NULL` 混淆。空字符是字符串终止符，而 `NULL` 是一个符号，表示不引用任何内容的内存地址。

没有什么能阻止你显式地在字符串末尾添加一个 `\0` 字符，但如果你这样做，最终会得到两个空字符。你可以通过一个简单的例子了解空字符的工作原理。请看以下程序：

```
// Program 6.1 Displaying a string
#include <stdio.h>
int main(void)
{
    printf("The character \0 is used to terminate a string.");
    return 0;
}
```

如果你编译并运行此程序，你将得到以下输出：

```
The character
```

这可能不是你期望的结果：只显示了字符串的第一部分。输出在前两个单词后结束，因为函数在遇到第一个空字符时停止输出字符串。字符串末尾还有另一个 `\0`，但它永远不会被到达。在字符序列中找到的第一个 `\0` 总是标记字符串的结束。

## 存储字符串的变量

C 语言在其语法中没有为存储字符串的变量提供特定规定，并且由于没有字符串变量类型，因此语言中也没有用于处理字符串的特殊运算符。不过，这不成问题，因为标准库提供了大量用于处理字符串的函数。首先，让我们看看如何创建表示字符串的变量。

正如我在本章开头所说，你使用 `char` 类型的数组来保存字符串。这是最简单的字符串变量形式。你可以像这样声明一个数组变量：

```
char saying[20];
```

此变量可以容纳最多包含 19 个字符的字符串，因为你必须为终止字符留出一个元素。当然，你也可以使用此数组存储 20 个不是字符串的字符。

警告
请记住，当你指定打算用于存储字符串的数组维度时，它必须至少比要存储的字符串中的字符数大一。编译器会自动在每个字符串常量的末尾添加 `\0`。

你可以在声明时初始化字符串变量：

```
char saying[] = "This is a string.";
```

在这里，你没有显式定义数组维度。编译器将分配一个足以容纳初始化字符串常量的维度值。在这种情况下，它将是 18，即字符串中的字符占 17 个元素，再加上一个用于终止符 `\0` 的额外元素。你可以显式指定维度，但如果你让编译器来计算，你可以确保它是正确的。

你可以用字符串初始化 `char` 类型元素数组的一部分，例如：

```
char str[40] = "To be";
```

编译器将用字符串常量的字符初始化前五个元素 `str[0]` 到 `str[4]`，而 `str[5]` 将包含空字符 `'\0'`。当然，会为数组的所有 40 个元素分配空间，并且它们都可以以任何你想要的方式使用。

将 `char` 数组初始化为常量是处理标准消息的好方法：

```
const char message[] = "The end of the world is nigh.";
```

因为你将 `message` 声明为 `const`，所以它受到保护，不会在程序中被显式修改。任何修改它的尝试都会导致编译器报错。这种定义标准消息的技术在程序中多处使用这些消息时特别有用。它可以防止在程序的其他部分意外修改此类常量。当然，如果你确实需要能够更改消息，那么你不应该将数组指定为 `const`。

当你想引用存储在数组中的字符串时，只需单独使用数组名。例如，要使用 `printf()` 函数输出存储在 `message` 中的字符串，你可以这样写：

```
printf("\nThe message is: %s", message);
```

`%s` 格式说明符用于输出以空字符结尾的字符串。在作为第一个参数的字符串中 `%s` 出现的位置，`printf()` 函数将插入来自 `message` 数组的连续字符，直到遇到 `'\0'` 字符（该字符不会被插入）。当然，`char` 类型元素的数组的行为方式与任何其他类型元素的数组完全相同，因此你可以以完全相同的方式使用它。只有特殊的字符串处理函数对 `'\0'` 字符敏感，因此除此之外，保存字符串的数组实际上并没有什么特别之处。

如果你使用单个 `char` 数组来存储多种不同的字符串，就必须声明一个足够大的维度，以容纳你可能需要处理的最大字符串长度。在大多数情况下，典型的字符串长度会略小于最大值，因此确定字符串的长度非常重要，尤其是当你想要向其中添加内容时。让我们通过一个示例来看看如何实现这一点。

### 动手试一试：找出字符串的长度

在这个示例中，你将初始化两个字符串，然后找出每个字符串中有多少个字符（不包括空字符）：

```
// 程序 6.2 字符串的长度
#include <stdio.h>
int main(void)
{
    char str1[] = "To be or not to be";
    char str2[] = ",that is the question";
    unsigned int count = 0;                // 存储字符串长度
    while (str1[count] != '\0')            // 递增 count，直到遇到
        ++count;                             //  终止字符。
    printf("The length of the string \"%s\" is %d characters.\n", str1, count);
    count = 0;                             // 重置 count 以处理下一个字符串
    while (str2[count] != '\0')            // 计算第二个字符串中的字符数
        ++count;
    printf("The length of the string \"%s\" is %d characters.\n", str2, count);
    return 0;
}
```

该程序将输出以下内容：

```
The length of the string "To be or not to be" is 18 characters.
The length of the string ",that is the question" is 21 characters.
```

### 工作原理

首先，你需要声明将要使用的变量：

```
char str1[] = "To be or not to be";
char str2[] = ",that is the question";
unsigned int count = 0;                // 存储字符串长度
```

你声明了两个 `char` 类型的数组，每个数组都用一个字符串初始化。编译器会将每个数组的大小设置为能够容纳该字符串（包括其终止空字符）。你声明并初始化了一个计数器 `count`，用于记录字符串的长度。

接下来，你使用一个 `while` 循环来确定第一个字符串的长度：

```
while (str1[count] != '\0')            // 递增 count，直到遇到
    ++count;                             //  终止字符。
```

你使用 `count` 来遍历 `str1` 数组中的元素。为了找出 `str1` 的长度，只要尚未遇到标记字符串结尾的空字符，你就在 `while` 循环中递增 `count`。当循环结束时，`count` 将包含字符串中的字符数（不包括终止空字符）。

`while` 循环的条件将 `str1[count]` 元素的值与 `'\0'` 进行比较。不过，这个循环通常写成这样：

```
while(str1[count])
    ++count;
```

`'\0'` 字符的 ASCII 码值为零，对应布尔值 `false`。所有其他 ASCII 码值都非零，因此对应布尔值 `true`。因此，这个版本的循环会一直持续，只要 `str1[count]` 不等于 `'\0'`，这与之前的版本相同。

注意 你可能会想把循环写成这样：

```
while (str1[count++] != '\0');     // 错误！
```

你使用后缀运算符递增 `count` 的值，因此它是在其值被用于表达式之后才递增的。然而，这会产生错误的结果。因此，在这种情况下，即使循环条件为 `false`，`count` 也会被递增，导致其值比实际值大 1。

一旦确定了长度，你就可以使用以下语句显示字符串：

```
printf("The length of the string \"%s\" is %d characters.\n", str1, count);
```

这会显示字符串中包含的字符数（不包括终止空字符）。你使用了之前见过的新的格式说明符 `%s` 来输出字符串。它会从字符串中输出字符，直到遇到终止空字符。如果没有终止空字符，该函数会继续输出字符，直到在内存中的某个位置找到空字符。这可能会导致大量输出，甚至程序可能会崩溃。你使用了 `\"` 转义序列来在字符串中包含双引号。如果你没有在双引号字符前加上反斜杠，编译器会认为它标记了作为 `printf()` 函数第一个参数的字符串的结尾，并且该语句将无法编译。你以完全相同的方式找出第二个字符串的长度并显示结果。

## 字符串数组

你可能已经想到，可以使用一个元素类型为 `char` 的二维数组来存储字符串，其中每一行存放一个独立的字符串。通过这种方式，你可以存储大量字符串，并通过单个变量名引用其中任意一个，如下例所示：

```
char sayings[3][32] = {
"Manners maketh man.",
"Many hands make light work.",
"Too many cooks spoil the broth."
};
```

这个定义创建了一个包含三行、每行 32 个字符的数组。花括号中的字符串将按顺序分配给数组的三行：`sayings[0]`、`sayings[1]` 和 `sayings[2]`。注意，你不需要为每个字符串单独加上花括号。编译器会推断每个字符串用于初始化数组的一行。第一个维度指定了数组可以存储的字符串数量。第二个维度指定为 32，这刚好足以容纳最长的字符串，包括其结尾的 `\0` 字符。

从上一章你会记得，当引用数组元素时，例如 `sayings[i][j]`，第一个索引 `i` 标识数组中的行，第二个索引 `j` 标识行内的字符。当你想引用包含某个字符串的完整行时，只需在方括号内使用单个索引值。例如，`sayings[1]` 引用数组中的第二个字符串 `"Many hands make light work."`。

尽管在字符串数组中必须指定第二个维度，但你可以让编译器自行确定字符串的数量。你可以将之前的定义写成：

```
char sayings[][32] = {
"Manners maketh man.",
"Many hands make light work.",
"Too many cooks spoil the broth."
};
```

由于有三个初始化字符串，编译器会将第一个数组维度设为 3。当然，你仍然需要确保第二个维度足够大，以容纳最长的字符串，包括其结尾的空字符。

你可以使用以下代码输出这三句谚语：

```
for(unsigned int i = 0 ; i < sizeof(sayings)/ sizeof(sayings[0]) ; ++i)
printf("%s\n", sayings[i]);
```

你使用 `sizeof` 运算符来确定数组中的字符串数量。你在上一章已经了解了其工作原理。`char` 数组与其他类型的数组并无不同。在这个例子中，`sayings` 是一个一维数组的数组。你使用表达式 `sayings[i]` 中的单个索引来引用数组的一行。这会访问 `sayings` 数组中索引位置为 `i` 的一维数组。

### 动手试一试：字符串数组

让我们修改之前的例子，使其能够找出二维数组中字符串的数量以及每个字符串的长度：

```
// 程序 6.3 字符串数组
#include 
int main(void)
{
char str[][70] =  {
"Computers do what you tell them to do, not what you want them to do.",
"When you put something in memory, remember where you put it.",
"Never test for a condition you don't know what to do with.",
};
unsigned int count = 0;                              // 字符串长度
unsigned int strCount = sizeof(str)/sizeof(str[0]);  // 字符串数量
printf("共有 %u 个字符串。\n", strCount);
// 找出字符串的长度
for(unsigned int i = 0 ; i < strCount ; ++i)
{
count = 0;
while (str[i][count])
++count;
printf("字符串：\n    \"%s\"\n 包含 %u 个字符。\n", str[i], count);
}
return 0;
}
```

该程序的输出为：
```
共有 3 个字符串。
字符串：
"Computers do what you tell them to do, not what you want them to do."
包含 68 个字符。
字符串：
"When you put something in memory, remember where you put it."
包含 60 个字符。
字符串：
"Never test for a condition you don't know what to do with."
包含 58 个字符。
```

### 工作原理

你声明了一个二维 `char` 数组，其中第一个维度由初始化字符串决定：

```
char str[][70] =  {
"Computers do what you tell them to do, not what you want them to do.",
"When you put something in memory, remember where you put it.",
"Never test for a condition you don't know what to do with.",
};
```

第二个索引值必须足以容纳最长字符串中的字符数，再加上结尾的 `\0` 所占的 1 个字符。第一个初始化字符串存储时第一个索引值为 0，第二个存储时第一个索引值为 1，第三个存储时第一个索引值为 2。当然，你可以在花括号中添加任意数量的初始化字符串，编译器会调整第一个数组维度来容纳它们。

第一个维度是 `str` 数组中字符串的数量，你使用 `sizeof` 运算符计算这个值并将其存储在 `strCount` 中。字符串长度在一个嵌套循环中计算：

```
for(unsigned int i = 0 ; i < strCount ; ++i)
{
count = 0;
while (str[i][count])
++count;
printf("字符串：\n    \"%s\"\n 包含 %u 个字符。\n", str[i], count);
}
```

外层 `for` 循环遍历字符串，内层 `while` 循环遍历由第一个索引值 `i` 选定的当前字符串中的字符。`while` 循环结束后，输出该字符串及其包含的字符数。这种方法显然适用于数组中任意数量的字符串。这种方法的一个缺点是，如果你的字符串包含的字符数远少于第二个数组维度提供的空间，那么数组中会浪费相当多的内存。在下一章中，你将学习如何避免这种情况，并以最高效的方式存储每个字符串。

## 字符串操作

前面的例子展示了查找字符串长度的代码，但在实践中你其实不需要编写这样的代码。标准库提供了一个函数来完成这项工作，此外还有许多其他用于处理字符串的函数。要使用这些函数，你必须在源文件中包含 `string.h` 头文件。

以下面向任务的章节重点介绍 C11 标准中引入的新字符串函数。这些新函数比你可能习惯使用的传统函数更安全、更健壮。它们能更好地防止缓冲区溢出等错误。然而，这种保护依赖于仔细且正确的编码。

### 检查 C11/C23 支持

标准库提供的默认字符串处理函数集并不安全。它们为代码中引入错误提供了相当大的可能性，有时这些错误还难以发现。更大的问题是，当这些函数在网络环境中使用时，它们会使程序容易被恶意代码攻击。这些问题之所以会发生，主要是因为函数没有验证数组是否足够大以容纳操作。基于这些原因，C23（自 C11 起）标准包含了可选的字符串处理函数版本，这些版本更安全且更不易出错，因为会检查数组的维度以确保其足够大。编写安全且不易出错的代码至关重要，因此我将重点介绍这些对数组进行边界检查的可选字符串处理函数。在我看来，任何合格的 C23 编译器都应该实现这些可选的字符串函数。所有可选函数的名称都以 `_s` 结尾。

本章至关重要，其主要目的是通过使用标准库中扩展了边界检查功能的现有函数，来提供安全的代码；从而，我们能够获得更安全的编码方式。

本章中我们主要需要使用 Pelles C，因为当前版本的 gcc/clang 尚未实现这些扩展的标准库。

要判断你的 C 编译器自带的库是否支持这些可选函数很容易。只需编译并执行以下代码：

```
// 程序 6.1a 检查 C11/C23 版本
#include 
int main(void)
{
// 这行代码在 MS Visual Studio 中不应编译，如有必要请注释掉
printf("__STDC_VERSION__ = %d\n", __STDC_VERSION__);
//printf("__STDC_VERSION_STRING_H__ = %ld\n", __STDC_VERSION_STRING_H__);  // gcc/clang/PellesC 中未实现
printf("__STDC_VERSION_MATH_H__ = %ld\n", __STDC_VERSION_MATH_H__);  // gcc/clang 中未实现，但 PellesC 中实现了
#if defined __STDC_LIB_EXT1__
printf("可选函数已定义。\n");
#else
printf("可选函数未定义。\n");
#endif
return 0;
}
```

`__STDC_VERSION__` 宏在 Pelles C 中应返回 202311，在 gcc 和 clang 中应返回 202000。

一个根据 C11/C23 标准实现了可选函数的编译器会定义符号 `__STDC_LIB_EXT1__`（C 库扩展 1）。这段代码使用预处理指令，根据符号 `__STDC_LIB_EXT1__` 是否被定义，插入两个 `printf()` 语句之一。如果该符号被定义，代码将输出以下消息：

```
可选函数已定义。
```

如果符号 `__STDC_LIB_EXT1__` 未被定义，你将看到以下输出：

```
可选函数未定义。
```

我在这里使用的预处理指令（即那些以 `#` 开头的行）的工作原理与你熟悉并喜爱的 `if` 语句非常相似。我将在第 13 章更详细地解释预处理指令。

要在 `string.h` 中使用可选函数，你必须在源文件中，在 `string.h` 的 `include` 指令之前，将 `__STDC_WANT_LIB_EXT1__` 符号定义为值 1，如下所示：

```
#define __STDC_WANT_LIB_EXT1__ 1     // 使函数的可选版本可用
#include                   // 字符串函数的头文件
```

如果你不将此符号定义为 1，则只有标准的字符串处理函数集可用。你可能会想，为什么需要如此复杂的机制才能使用这些可选的字符串函数。原因是为了不破坏在 C11 标准出现之前编写的旧代码。显然，旧代码可能使用了这些新函数名中的一个或多个。特别是，许多程序员过去曾实现过自己的更安全的字符串处理函数，因此这很容易与 C11/C23 库产生名称冲突。当发生冲突时，可以通过将 `__STDC_WANT_LIB_EXT1__` 定义为 0 来使用 C11/C23 编译器编译旧代码，这会禁止可选函数的可用性。

GCC/Clang 尚未实现这个新的 C11/C23 特性；与此同时，Microsoft Windows 编译器和 Pelles C 则实现了。因此，需要检查它是默认实现的，还是有必要使用外部库。

### 查找字符串长度

`strnlen_s()` 函数返回字符串的长度，它需要两个参数：字符串的地址（即一维 `char` 数组的数组名）和数组的大小。知道数组的大小使得该函数能够在没有终止的 `\0` 字符时避免访问超出最后一个元素的内存。

该函数以 `size_t` 类型的整数值返回字符串的长度。如果第一个参数是 `NULL`，则返回 0。如果第一个参数指定的数组在第二个参数指定的元素个数内不包含 `\0` 字符，则返回第二个参数的值作为字符串的长度。

我们可以重写程序 6.3 中的循环，使用 `strnlen_s()` 函数来获取字符串的长度：

```
for(unsigned int i = 0 ; i < strCount ; ++i)
{
printf("字符串：\n    \"%s\"\n 包含 %zu 个字符。\n",
str[i], strnlen_s(str[i], sizeof(str[i])));
}
```

和之前一样，`for` 循环遍历二维 `str` 数组的第一维，因此它依次选择每个字符串。原来的内部 `while` 循环不再需要，循环体现在只有一个语句。`printf()` 的第三个参数调用 `strnlen_s()` 函数来获取 `str[i]` 中字符串的长度。对 `str[i]` 应用 `sizeof` 运算符为 `strnlen_s()` 提供了第二个参数值。

**注意**

获取字符串长度的标准函数是 `strlen()`。它只需要字符串的地址作为参数。当没有 `\0` 时，此函数会越界访问字符串末尾。

不幸的是，你不能像对 `int` 和 `double` 变量那样，使用赋值运算符将字符串从一个变量复制到另一个变量。要实现与字符串的算术赋值等效的操作，必须将一个变量中的字符串逐元素复制到另一个变量中。事实上，对字符串变量执行的任何操作都与你目前看到的对数值变量执行的算术运算非常不同。让我们探讨一些你可能想要对字符串执行的常见操作，以及如何使用库函数来执行这些操作。

### 复制字符串

`strcpy_s()` 函数可实现将一个字符串变量的内容赋值给另一个字符串变量的效果。第一个参数指定复制操作的目标地址，第二个参数是一个整数，用于指定第一个参数的大小，第三个参数是源字符串。了解目标地址的长度能使该函数避免覆盖目标字符串最后一个字符之后的内存区域。当源字符串长度超过目标地址大小时，就可能发生这种覆盖情况。该函数返回一个整数：一切正常时返回零，出现错误时返回非零值。示例如下：

```
char source[] = "Only the mediocre are always at their best.";
char destination[50];
if(strcpy_s(destination, sizeof(destination), source))
printf("An error occurred copying the string.\n");
```

`if` 语句的条件是一个表达式，它调用 `strcpy_s()` 将 `source` 数组的内容复制到 `destination` 数组。该表达式的值就是 `strcpy_s()` 的返回值。如果复制成功，该值为 0；如果失败，则为非零值。非零整数值对应 `true`，因此在这种情况下，会执行 `printf()` 调用来输出错误信息。

**注意**

标准复制函数是 `strcpy()`。该函数将第二个参数指定的字符串复制到第一个参数指定的位置。它不会检查目标地址的容量。

`strncpy_s()` 函数提供了将源字符串的一部分复制到目标地址的可能性。与 `strcpy_s()` 相比，其名称中多出的 `n` 表示最多可以复制指定数量的 `n` 个字符。前三个参数与 `strcpy_s()` 相同，第四个参数指定要从第三个参数标识的源字符串中复制的最大字符数。如果在复制达到指定最大字符数之前，在源字符串中遇到了 `\0`，则复制停止，并将 `\0` 追加到目标字符串末尾。

以下是使用 `strncpy_s()` 的方法：

```
char source[] = "Only the mediocre are always at their best.";
char destination[50];
if(strncpy_s(destination, sizeof(destination), source, 17))
printf("An error occurred copying the string.\n");
```

最多会从 `source` 复制 17 个字符到 `destination`。由于 `source` 的前 17 个字符中没有出现 `\0`，因此所有 17 个字符都会被复制，函数会将 `\0` 作为 `destination[18]` 处的字符追加进去，最终 `destination` 将包含 `"Only the mediocre"`。

C23 引入了一个引人入胜的新函数，它是对现有 `memset <string.h>` 函数的升级。这个函数是 `memset_explicit()`，用于删除敏感数据，尽管（与 `memset` 相比）存在性能问题。

`memset_explicit` 的行为与 `memset` 相同，但如前所述，它会在过程结束时删除敏感数据。

`void *memset_explicit(void *s, int ch, size_t n);`

以下是这些函数的一个简单源代码示例：

```
// Program 6.4a memset_explicit
#include 
#include 
#include 
int main(void)
{
char msg[] = "Welcome1# is my password";
printf("before: %s\n", msg);
//memset_explicit(msg, '.', 9);  //gcc-13 still doesn't implement it
memset(msg, '.', 9);
printf("after : %s\n", msg);
return 0;
}
```

还有两个用于字符串复制的新函数。它们是来自 `<string.h>` 头文件的 `strdup()` 和 `strndup()`。根据标准定义，`strdup` 函数会在通过调用 `malloc` 分配的空间中创建 `s` 所指向字符串的副本。然后它返回一个指向复制后字符串的指针，如果没有剩余空间则返回空指针。记得要释放复制后的字符串。

```
char *strdup(const char *s);
char *strndup(const char *s, size_t size);
```

以下是 `strdup` 的示例：

```
// Program 6.4c strdup
#include   // strdup
#include    // printf
#include   // free
int main(void)
{
const char *hello = "Hello Gregorio!";
char *hola = strdup(hello);
printf("duplicated string = \"%s\"\n", hola);
free(hola);
}
```

正如我们提到的，还有 `strndup()`。这个函数接受第二个参数：要从输入字符串复制的长度。

```
// Program 6.4d strndup
#include   // strndup
#include    // printf
#include   // free
int main(void)
{
const char *hello = "Hello Gregorio!";
int n = 5;
char *hola = strndup(hello, n);
printf("new duplicated string (%d) = \"%s\"\n", n, hola);
free(hola);
}
```

### 连接字符串

*连接* 是将一个字符串连接到另一个字符串末尾的术语。这是一个常见需求。例如，你可能想将两个或多个字符串组合成一条消息。你可以在程序中将错误消息定义为几个基本文本字符串，然后附加各种不同的字符串，使消息特定于某个错误。

当你将一个字符串复制到另一个字符串的末尾时，若要确保操作安全，需要确认两件事：第一，不能超出目标字符串的可用空间——否则可能会覆盖其他数据甚至代码；第二，最终组合成的字符串末尾必须有一个 `\0` 字符。`string.h` 中的可选函数 `strcat_s()` 满足了这一要求。

`strcat_s()` 需要三个参数：要被追加的目标字符串的地址、第一个参数所能存储的最大字符串长度，以及要追加到第一个参数末尾的源字符串的地址。该函数返回一个 `errno_t` 类型的整数错误码，`errno_t` 是一个依赖于编译器的整数类型。

以下是使用 `strcat_s()` 的示例：

```
char str1[50] = "To be, or not to be, ";
char str2[] = "that is the question.";
int retval = strcat_s(str1, sizeof(str1), str2);
if(retval)
printf("There was an error joining the strings. Error code = %d",retval);
else
printf("The combined strings:\n%s\n", str1);
```

字符串 `str1` 和 `str2` 需要组合在一起，因此这段代码使用 `strcat_s()` 将 `str2` 追加到 `str1` 末尾。该操作将 `str2` 复制到 `str1` 的末尾，覆盖 `str1` 中的 `\0`，然后追加一个最终的 `\0`。当一切正常工作时，`strcat_s()` 返回 0。如果 `str1` 不够大，无法容纳追加的 `str2`，或者存在其他阻止操作执行的条件，返回值将为非零值。

与 `strncpy_s()` 类似，还有一个可选函数 `strncat_s()`，用于将一个字符串的一部分连接到另一个字符串。它也多了一个参数，用于指定要连接的最大字符数。用法如下：

```
char str1[50] = "To be, or not to be, ";
char str2[] = "that is the question.";
int retval = strncat_s(str1, sizeof(str1), str2, 4);
if(retval)
printf("There was an error joining the strings. Error code = %d",retval);
else
printf("The combined strings:\n%s\n", str1);
```

因为 `strncat_s()` 的第四个参数是 4，所以这段代码会将 `str2` 中的 `"that"` 追加到 `str1` 末尾，并添加 `\0`。如果在复制达到最大字符数之前，`str2` 中出现了 `\0`，则会终止该过程。

让我们通过一个示例来看看复制和连接字符串是如何工作的。

**动手试一试：连接字符串**

这个示例将四个字符串组合成一个字符串：

```
// 程序 6.4 连接字符串
#define __STDC_WANT_LIB_EXT1__ 1       // 使函数的可选版本可用
#include                     // 字符串函数头文件
#include 
int main(void)
{
char preamble[] = "笑话如下：\n\n";
char str[][60] = {
"我的狗没有鼻子。\n",
"那你的狗怎么闻东西呢？\n",
"我的狗闻起来很臭。\n",
// 来自 C11 标准脚注的笑话，在 C17 中已删除：
"原子对象既不活跃也不具有放射性\n",
"除此之外，原子变量不应衰减\n"
};
unsigned int strCount = sizeof(str)/sizeof(str[0]);
// 计算 str 中所有字符串的总长度
unsigned int length = 0;
for(unsigned int i = 0 ; i < strCount ; ++i)
length += strnlen_s(str[i], sizeof(str[i]));
// 创建用于容纳所有组合字符串的数组
char joke[length + strnlen_s(preamble, sizeof(preamble)) + 1];
if(strncpy_s(joke, sizeof(joke), preamble, sizeof(preamble)))
{
printf("将 preamble 复制到 joke 时出错。\n");
return 1;
}
// 在 joke 中连接字符串
for(unsigned int i = 0 ; i < strCount ; ++i)
{
if(strncat_s(joke, sizeof(joke), str[i], sizeof(str[i])))
{
printf("复制字符串 str[%u] 时出错。", i);
return 2;
}
}
printf("%s", joke);
return 0;
}
```

该程序的输出如下：

```
笑话如下：
我的狗没有鼻子。
那你的狗怎么闻东西呢？
我的狗闻起来很臭。
```

**工作原理**

请注意源文件开头对 `__STDC_WANT_LIB_EXT1__` 符号的定义。如果没有这个定义，可选的字符串函数将无法使用。

`preamble` 数组包含要组装成单个字符串的四个字符串中的第一个，而二维数组 `str` 包含另外三个字符串。`str` 数组中字符串的总长度由 `for` 循环确定：

```
for(unsigned int i = 0 ; i < strCount ; ++i)
length += strnlen_s(str[i], sizeof(str[i]));
```

这里使用 `strnlen_s()` 来获取每个字符串中的字符数。第二个参数是包含字符串的数组的长度，它可以防止函数访问超出最后一个元素的内存。

用于容纳连接所有四个字符串结果的 `joke` 数组的大小，在运行时根据 `preamble` 数组中字符串的长度以及 `str` 数组中所有三个字符串的总长度来确定：

```
char joke[length + strnlen_s(preamble, sizeof(preamble)) + 1];
```

请注意维度说明中的 `+1`，这是为了给末尾的 `\0` 提供空间。你必须始终记得为终止符 `\0` 预留空间。

`preamble` 中的字符串通过 `strncpy_s()` 复制到 `joke`，如下所示：

```
if(strncpy_s(joke, sizeof(joke), preamble, sizeof(preamble)))
{
printf("将 preamble 复制到 joke 时出错。\n");
return 1;
}
```

`strncpy_s()` 的第四个参数确保复制的字符数不超过源字符串 `preamble` 的容量。如果 `strncpy_s()` 返回的值非零，则表示某种错误阻止了复制完成。例如，如果 `joke` 太小而无法容纳该字符串，就会出现这种情况。在这种情况下，`if` 条件将为 `true`，`printf()` 调用将输出一条错误消息，程序将以返回码 1 结束。

**注意** 你不能将字符串连接到一个不包含字符串的数组。如果你想使用 `strcat_s()` 或 `strncat_s()` 将 `preamble` 复制到 `joke`，你需要将 `joke` 初始化为一个空字符串。当数组维度在运行时确定时，编译器不允许你在声明语句中初始化数组。要将 `joke` 初始化为空数组，你可以使用赋值语句将 `'\0'` 存储到 `joke[0]` 中。

下一步是在 `for` 循环中将 `str` 数组中的字符串连接到 `joke`：

```
for(unsigned int i = 0 ; i < strCount ; ++i)
{
if(strncat_s(joke, sizeof(joke), str[i], sizeof(str[i])))
{
printf("复制字符串 str[%u] 时出错。", i);
return 2;
}
}
```

与 `strncpy_s()` 类似，在 `if` 语句的条件中调用 `strncat_s()` 函数以检查返回值。如果出现问题，将显示一条错误消息，程序以返回码 2 结束。

最后，程序输出 `joke` 中组合后的字符串，输出结果显示一切顺利。

**注意**

任何非零的返回值都表示程序异常结束。通过对异常返回使用不同的非零值，你可以识别代码中发生异常结束的位置。

在 `string.h` 同一组函数中，另一个可以考虑的函数是 `memccpy()`，用于*高效地*连接字符串。

```
void *memccpy(void * restrict dest, const void * restrict src, int c, size_t n);
```

该函数将数据对象从*源*复制到*目标*，并在找到提供的 `c` 字符或达到声明的最大大小时停止。如果要复制的对象重叠，则行为是未定义的。

```
// 程序 6.4b memccpy
#include   // strdup
#include    // printf
int main(void)
{
const char src[] = "来自索尔福德的快乐小分队看不到这个。";
char dest[sizeof src];
const char stopper = '！';
void* ptr = memccpy(dest, src, stopper, sizeof dest);
char *is_found;
is_found = ptr ? "" : "未";
printf("字符 %s 找到：%s\n", found, dest);
return 0;
}
```

### 比较字符串

标准库提供了用于比较字符串并判断一个字符串是大于还是小于另一个字符串的函数。将“大于”和“小于”这样的术语应用于字符串听起来可能有点奇怪，但结果的计算方式却非常简单。两个字符串中连续对应的字符会根据其字符代码的数值进行比较。图 6-2 以图形方式展示了这一机制，其中字符串 `str1` 和 `str2` 中的字符代码以十六进制值显示。

![](img/311070_7_En_6_Fig2_HTML.png)

图 6-2 比较两个字符串

如果两个字符串完全相同，那么它们当然相等。两个字符串中第一对不同的对应字符决定了第一个字符串是小于还是大于第二个字符串。例如，如果第一个字符串中字符的字符代码小于第二个字符串中字符的字符代码，则第一个字符串小于第二个字符串。这种比较两个字符串的机制通常与你按字母顺序排列字符串时的预期相符。

> **注意**
>
> 没有可选的字符串比较函数。

标准函数 `strcmp(str1, str2)` 用于比较两个字符串 `str1` 和 `str2`。它返回一个 `int` 类型的值，该值小于、等于或大于 0，具体取决于 `str1` 是小于、等于还是大于 `str2`。你可以用以下代码片段来表示图 6-2 中所示的比较：

```c
char str1[] = "The quick brown fox";
char str2[] = "The quick black fox";
if(strcmp(str1, str2) > 0)
printf("str1 is greater than str2.\n");
```

只有当 `strcmp()` 函数返回一个正整数时，`printf()` 语句才会执行。当 `strcmp()` 函数在两个字符串中找到一对不匹配的对应字符，并且 `str1` 中的字符代码大于 `str2` 中的字符代码时，就会发生这种情况。

`strncmp()` 函数用于比较两个字符串中最多指定数量 `n` 的字符。前两个参数与 `strcmp()` 函数相同，要比较的字符数量由第三个参数指定，该参数是 `size_t` 类型的整数。如果你正在处理带有前缀（例如，表示零件号或序列号的十个字符）的字符串，这个函数会很有用。你可以使用 `strncmp()` 函数仅比较两个字符串的前十个字符，以确定哪个应该排在前面：

```c
if(strncmp(str1, str2, 10) <= 0)
printf("\n%s\n%s", str1, str2);
else
printf("\n%s\n%s", str2, str1);
```

这些语句根据字符串的前十个字符，按升序输出字符串 `str1` 和 `str2`。

让我们通过一个实际示例来尝试比较字符串。

#### 试一试：比较字符串

我可以通过一个示例来演示字符串比较的用法，该示例仅比较你从键盘输入的两个单词。这个示例还将介绍 `scanf()` 函数的一个可选更安全的替代方案，用于键盘输入：`scanf_s()`，它在 `stdio.h` 中声明：

```c
// Program 6.5 Comparing strings
#define __STDC_WANT_LIB_EXT1__ 1     // Make optional versions of functions available
#include <stdio.h>
#include <string.h>
#define MAX_LENGTH 21                // Maximum char array length
int main(void)
{
char word1[MAX_LENGTH];                                  // Stores the first word
char word2[MAX_LENGTH];                                  // Stores the second word
printf("Type in the first word (maximum %d characters): ", MAX_LENGTH - 1);
int retval = scanf_s("%s", word1, sizeof(word1));        // Read the first word
if(EOF == retval)
{
printf("Error reading the word.\n");
return 1;
}
printf("Type in the second word (maximum %d characters): ", MAX_LENGTH - 1);
retval = scanf_s("%s", word2, sizeof(word2));            // Read the second word
if(EOF == retval)
{
printf("Error reading the word.\n");
return 2;
}
// Compare the words
if(strcmp(word1,word2) == 0)
printf("You have entered identical words");
else
printf("%s precedes %s\n",
(strcmp(word1, word2) < 0) ? word1 : word2,
(strcmp(word1, word2) < 0) ? word2 : word1);
return 0;
}
```

该程序将读取两个单词，然后告诉你哪个单词在字母顺序上排在前面。输出结果如下所示：

```
Type in the first word (maximum 20 characters): Eve
Type in the second word (maximum 20 characters): Adam
Adam precedes Eve
```

`工作原理`

比较函数是 `string.h` 中的标准函数，因此你不需要为它们定义 `__STDC_WANT_LIB_EXT1__`，但你需要将其定义为 1，以便在 `stdio.h` 中访问 `scanf()` 的更安全替代函数。在 `#define` 指令之后，你包含了标准输入输出库和字符串处理库的头文件的 `#include` 指令：

```c
#define __STDC_WANT_LIB_EXT1__ 1   // Make optional versions of functions available
#include <stdio.h>
#include <string.h>
```

你还为程序代码定义了一个符号：

```c
#define MAX_LENGTH 21                  // Maximum char array length
```

该符号指定了用于存储输入的最大数组大小，因此可以输入的最大单词长度为 `MAX_LENGTH-1`。在代码中使用此符号，只需更改此符号的值即可更改程序的输入长度。

在 `main()` 函数体中，你声明了两个字符数组来存储将从键盘读取的单词：

```c
char word1[MAX_LENGTH];                  // Stores the first word
char word2[MAX_LENGTH];                  // Stores the second word
```

你将数组的大小设置为 `MAX_LENGTH`。*你*有责任检查用户输入是否超过数组容量。函数 `scanf_s()` 将有助于此。以下是你提示并读取第一个输入单词的方式：

```c
printf("Type in the first word (maximum %d characters): ", MAX_LENGTH - 1);
int retval = scanf_s("%s", word1, sizeof(word1));   // Read the first word
if(EOF == retval)
{
printf("Error reading the word.\n");
return 1;
}
```

由 `printf()` 调用产生的提示显示 `MAX_LENGTH-1` 作为可以输入的最大单词长度。这为终止符 `\0` 留出了空间。`scanf_s()` 函数要求为每个使用 `%s` 输入规范读取的值提供两个参数。第一个参数是输入要存储的地址，第二个参数是最大字符数。你提供 `word1` 和 `sizeof(word1)` 作为与 `%s` 格式规范对应的参数。请注意，你只使用了数组名称 `word1`，而没有使用 `&` 作为输入要存储的起始地址。你在第 5 章中看到，数组名称本身即是数组的起始地址。实际上，`word1` 等同于 `&word[0]`，因此你可以使用其中任何一个。我将在下一章中对此进行更多解释。

`scanf_s()` 函数返回一个整数值，如果超出字符限制，该值将为符号 `EOF`。`stdio.h` 头文件定义了 `EOF`。当超出最大输入限制时，`if` 语句会输出一条消息并终止程序。你以基本相同的方式读取 `word2` 的输入，并重用 `retval` 变量来存储 `scanf_s()` 返回的值。

当你使用 `scanf_s()` 函数通过 `%c` 转换说明读取字符时，它还需要为格式字符串中的每个 `%c` 提供两个参数。要读取单个字符，你可以这样编写代码：

```c
char ch;
scanf_s("%c", &ch, sizeof(ch));
```

到目前为止，你只使用 `%c` 读取单个字符，但你也可以用它来将多个字符读入 `char` 数组。这时最大输入字符数就变得很重要，例如：

```c
char ch[5];
if(EOF == scanf_s("%c", ch, sizeof(ch)))
printf("读取字符时出错。\n");
```

`scanf_s()` 函数最多会在 `ch` 数组中存储五个字符。不会添加 `\0`。如果你输入 `abcde`，每个字符将依次存储在 `ch` 的连续元素中。如果你输入超过五个字符，操作将失败，函数会返回 `EOF`。而标准的 `scanf()` 函数在输入字符超过最大值时，会愉快地覆盖 `ch` 数组末尾之后的内存。

请注意，`scanf_s()` 函数需要为格式字符串中的每个 `%` 转换说明提供两个参数。此说明读取必须来自给定集合的字符，这在附录 D 中有解释。

最后，在示例中，你使用了 `strcmp()` 函数来比较输入的两个单词：

```c
if(strcmp(word1,word2) == 0)
printf("你输入了相同的单词");
else
printf("%s 排在 %s 之前\n",
(strcmp(word1, word2) < 0) ? word1 : word2,
(strcmp(word1, word2) < 0) ? word2 : word1);
```

如果 `strcmp()` 函数返回的值为 0，则两个字符串相等，你会显示一条相应的消息。如果不相等，你会输出一条消息，指明哪个单词排在另一个之前。你通过条件运算符来指定先输出哪个单词，后输出哪个单词。

### 搜索字符串

`string.h` 头文件声明了几个字符串搜索函数。在深入探讨这些函数之前，我们先预览一下下一章的主题，即指针。你需要了解指针的基础知识，才能理解如何使用这些搜索字符串的函数。

#### 指针的概念

正如你将在下一章中详细了解的那样，C 语言提供了一种非常有用的变量类型，称为指针。*指针* 是一个存储地址的变量——也就是说，它的值是内存中另一个可以包含值的存储位置的地址。你在使用 `scanf()` 和 `scanf_s()` 函数时已经使用过地址。名为 `pNumber` 的指针变量由以下两条语句中的第二条定义：

```c
int Number = 25;
int *pNumber = &Number;
```

你声明了一个值为 25 的变量 `Number`，以及一个包含 `Number` 地址的指针 `pNumber`。现在，你可以在表达式 `*pNumber` 中使用变量 `pNumber` 来获取 `Number` 中包含的值。`*` 是解引用运算符，其作用是指针指定地址处存储的数据。

图 6-3 说明了执行这两条语句时发生的情况。

![](img/311070_7_En_6_Fig3_HTML.png)

图 6-3 指针示例

图 6-3 中 `Number` 和 `pNumber` 的内存地址是任意的。`&Number` 的值是 `Number` 所在位置的地址，该值用于在第二条语句中初始化 `pNumber`。

在此引入指针概念的主要原因是，我将在后续章节中讨论的函数会返回指针，因此如果这里完全没有解释，你可能会对它们感到困惑。如果你最终还是感到困惑，别担心——下一章会阐明一切。

## 在字符串中搜索字符

`strchr()` 函数用于在给定字符串中搜索指定字符。该函数的第一个参数是要搜索的字符串（即一个 `char` 数组的地址），第二个参数是你要查找的字符。函数将从字符串开头开始搜索，并返回一个指向字符串中首次出现该字符位置的指针。该指针是内存中该位置的地址，类型为 `char*`，即“指向 `char` 的指针”。因此，要存储返回的值，你必须创建一个能够存储字符地址的变量。如果未找到该字符，函数会返回一个特殊值 `NULL`，如你所知，这相当于指针的零值，表示一个不指向任何内容的指针。

你可以像这样使用 `strchr()` 函数：

```
// 程序 6.5a 搜索字符串
const char str[] = "The quick brown fox";    // 要搜索的字符串
char ch = 'q';                         // 我们要查找的字符
char *pGot_char = NULL;                // 指针初始化为 NULL
pGot_char = strchr(str, ch);           // 存储找到 ch 的地址
```

`strchr()` 的第一个参数是要搜索的第一个位置的地址。这里，它是 `str` 的第一个元素。第二个参数是要查找的字符，因此在本例中它是 `ch`，类型为 `char`。`strchr()` 函数期望其第二个参数的类型为 `int`，因此编译器会在将 `ch` 的值传递给函数之前将其转换为该类型。

你也可以像这样将 `ch` 定义为 `int` 类型：

```
int ch = 'q';                          // 用字符 q 的字符码初始化
```

函数通常实现为将字符作为 `int` 类型的参数传递，因为处理 `int` 类型比处理 `char` 类型更简单。这是因为表示文件结束的 `EOF` 字符是一个负整数，而如果 `char` 类型是无符号类型，则无法表示负整数。

图 6-4 展示了使用 `strchr()` 函数进行此搜索的结果。

![](img/311070_7_En_6_Fig4_HTML.png)

一个字符串的示意图包含若干字母和空格的序列。字符串中的字符 T 和 q 被标记为 s t r、s t r + 4 和 p got underscore c h a r，其中 p got 等于 s t r c h r s t r, c h 在括号内，后加分号。图中还有 c h a r c h = q 在双引号内，后加分号。

图 6-4

搜索字符

字符串中第一个字符的地址由数组名 `str` 给出。由于 `'q'` 是字符串中的第五个字符，其地址将是 `str + 4`，即距第一个字符 4 字节的偏移量。因此，变量 `pGot_char` 将包含地址 `str + 4`。

在表达式中使用变量名 `pGot_char` 将访问其包含的地址。如果你想访问存储在该地址的字符，则必须解引用该指针。要解引用指针，你需要在指针变量名前加上解引用运算符 `*`，例如：

```
printf("找到的字符是 %c。", *pGot_char);
```

我将在下一章更详细地介绍解引用运算符的使用。

当然，你搜索的字符可能并不在字符串中，因此你应该确保不要尝试解引用 `NULL` 指针。如果你尝试解引用 `NULL` 指针，程序将会崩溃。使用 `if` 语句很容易避免这种情况，如下所示：

```
if(pGot_char)
printf("找到的字符是 '%c'。", *pGot_char);
```

`NULL` 指针值会转换为 `bool` 值 `false`，而非 `NULL` 指针值会转换为 `true`。如果 `pGot_char` 是 `NULL`，则 `if` 表达式为 `false`，因此不会调用 `printf()` 函数。现在，只有当 `pGot_char` 不为 `NULL` 时，你才执行 `printf()` 语句来输出字符。此代码片段的输出将是：

```
找到的字符是 'q'。
```

当然，`pGot_char` 包含以 `ch` 开头的子字符串的地址，因此你可以使用以下语句输出它：

```
printf("以 '%c' 开头的子字符串是: \"%s\"\n", ch, pGot_char);
```

该语句将产生输出：

```
以 'q' 开头的子字符串是: "quick brown fox"
```

你可以使用以下代码轻松搜索字符的多次出现：

```
// 程序 6.5b 搜索字符串
char str[] = "Peter piper picked a peck of pickled pepper.";    // 要搜索的字符串
char ch = 'p';                             // 我们要查找的字符
char *pGot_char = str;                     // 指针初始化为字符串起始位置
int count = 0;                             // 找到的次数
while(pGot_char = strchr(pGot_char, ch))   // 只要不返回 NULL...
{                                          // ...就继续循环。
++count;                                 // 递增计数
++pGot_char;                             // 移动到下一个字符地址
}
printf("字符 '%c' 在以下字符串中找到了 %d 次:\n\"%s\"\n",
ch, count, str);
```

你的编译器可能会发出警告，提示在循环条件中使用了 `=` 运算符。许多编译器会发出此警告，因为这通常是一个错误，表示应该是 `==`，但在此例中并非如此。此代码片段产生的输出是：

```
字符 'p' 在以下字符串中找到了 8 次:
"Peter piper picked a peck of pickled pepper."
```

`pGot_char` 指针被初始化为字符串 `str` 的地址。搜索发生在 `while` 循环条件中。调用 `strchr()` 函数从 `pGot_char` 中的地址开始搜索 `ch`，最初该地址是 `str` 的起始位置。返回值被存回 `pGot_char`，因此该值决定了循环是否继续。如果找到 `ch`，`pGot_char` 将被赋值为字符串中找到该字符的地址，并且循环将继续。在循环体中，你递增找到该字符的次数计数。你还递增 `pGot_char`，使其包含的地址指向找到 `ch` 位置之后的下一个字符。因此，下一次循环迭代将从这个新地址开始搜索。当 `strchr()` 返回 `NULL` 时，循环结束。

`strrchr()` 函数在操作上与 `strchr()` 函数基本相似，并且期望相同的两个参数：第一个参数是要搜索的字符串的地址，第二个参数是要查找的字符。然而，区别在于 `strrchr()` 从字符串末尾开始反向搜索字符。因此，它将返回字符串中该字符*最后*一次出现的地址，如果未找到该字符，则返回 `NULL`。终止符 `\0` 被视为字符串的一部分。

在 C23 之前，返回限定符类型始终是非 `const` 类型，尽管传递的参数是 `const` 限定类型。现在，它将根据参数返回 `const` 或非 `const` 类型。这样，代码更加一致。

因此，根据调用者的不同，这些函数有两种返回类型：

```
char *strchr( const char *str, int ch );
QChar *strchr( QChar *str, int ch );
```

`QChar` 指的是限定类型 `char` (`const`)。

受影响的函数包括 `bsearch()`、`bsearch_s()`、`memchr()`、`strchr()`、`strpbrk()`、`strrchr()`、`strstr()`，以及将在第 14 章中检查的宽字符对应函数。

话虽如此，我们需要记住，为了向后兼容，旧版本的 C 没有“`const`”；因此，`strchr()` 使用非 `const` 参数工作，而现在随着 C23 的推出，所有这些变体都已规范化。

### 在字符串中搜索子串

`strstr()` 函数可能是所有搜索函数中最有用的一个。它在一个字符串中搜索子串首次出现的位置，并返回一个指向第一个字符串中该子串所在位置的指针。如果未找到匹配项，则返回 `NULL`。因此，如果此处返回的值不是 `NULL`，你就可以确信所使用的搜索函数已找到了它要搜索的内容。该函数的第一个参数是要被搜索的字符串，第二个参数是你要查找的子串。

以下是一个如何使用 `strstr()` 函数的示例：

```
char text[] = "Every dog has his day";
char word[] = "dog";
char *pFound = NULL;
pFound = strstr(text, word);
```

这段代码在 `text` 中搜索存储在 `word` 中的字符串首次出现的位置。由于字符串 `"dog"` 从 `text` 的第七个字符开始出现，因此 `pFound` 将被设置为地址 `text + 6`。搜索是区分大小写的，所以如果你在 `text` 字符串中搜索 `"Dog"`，将不会找到。

动手试一试：搜索字符串

以下是我刚才所讲内容的一些实际应用：

```
// Program 6.6 A demonstration of seeking and finding
#include 
#include 
int main(void)
{
char str1[] = "This string contains the holy grail.";
char str2[] = "the holy grail";
char str3[] = "the holy grill";
// Search str1 for the occurrence of str2
if(strstr(str1, str2))
printf("\"%s\" was found in \"%s\"\n",str2, str1);
else
printf("\n\"%s\" was not found.", str2);
// Search str1 for the occurrence of str3
if(!strstr(str1, str3))
printf("\"%s\" was not found.\n", str3);
else
printf("\nWe shouldn't get to here!");
return 0;
}
```

该程序产生以下输出：

```
"the holy grail" was found in "This string contains the holy grail."
"the holy grill" was not found.
```

**工作原理**

当你想使用任何字符串处理函数时，都需要包含 `string.h` 的 `#include` 指令。你定义了三个字符串：`str1`、`str2` 和 `str3`：

```
char str1[] = "This string contains the holy grail.";
char str2[] = "the holy grail";
char str3[] = "the holy grill";
```

在第一个 `if` 语句中，你使用库函数 `strstr()` 来搜索第二个字符串在第一个字符串中的出现：

```
if(strstr(str1, str2))
printf("\"%s\" was found in \"%s\"\n",str2, str1);
else
printf("\n\"%s\" was not found.", str2);
```

通过测试 `strstr()` 的返回值，你显示一条与结果相对应的消息。如果返回的值不是 `NULL`，则表明在 `str1` 中找到了 `str2`。在这种情况下，`if` 表达式转换为 `true`，因此执行第一个 `printf()`。如果在 `str1` 中未找到 `str2`，则 `if` 表达式为 `NULL`，它转换为 `false`，因此执行 `else`。在这种情况下，会显示一条消息，指示未找到该字符串。

然后，你在第二个 `if` 语句中重复该过程，并检查第三个字符串在第一个字符串中的出现：

```
if(!strstr(str1, str3))
printf("\"%s\" was not found.\n", str3);
else
printf("\nWe shouldn't get to here!");
```

在这种情况下，`str3` 没有出现在 `str1` 中，因此 `strstr()` 将返回 `NULL`。表达式 `!NULL` 转换为 `true`，因此第一个 `printf()` 语句将被执行。如果你从程序中的最后一个 `printf()` 得到了输出，那就说明出了严重问题。

## 标记化字符串

`标记`是字符串中由某些预定义分隔符字符界定的字符序列。例如，将这句话视为一个字符串，单词由空格、逗号和句点分隔。

将句子分解成单词称为`标记化`。标准库提供了`strtok()`函数用于标记化字符串。它需要两个参数：要标记化的字符串和一个包含所有可能分隔符字符的字符串。还有一个可选的标记化函数`strtok_s()`，它比标准函数使用起来更安全，因此我将介绍它的工作原理。由于它是一个可选的标准函数，你需要将`__STDC_WANT_LIB_EXT1__`符号定义为1才能使用它。

`strtok_s()`的工作方式有点复杂，因为它提供了多次调用该函数以在单个字符串中查找连续标记的可能性。我将首先解释你必须提供的参数，然后解释该函数的操作。

`strtok_s()`函数需要四个参数：

（C17和Microsoft Visual Studio的`strtok_s`具有不同的签名。C17多了一个参数。）

*   `str`：要标记化的字符串的地址，或者在第一次之后对同一字符串进行第二次及后续标记化操作时为`NULL`。

*   `str_size`：一个整型变量的地址，该变量包含存储第一个参数的数组的大小。该函数会更新此变量，因此它存储的是在当前搜索之后，要标记化的字符串中剩余待搜索的字符数。（此参数在Microsoft实现中不存在，且不得写入。）

*   `delimiters`：一个字符串的地址，该字符串包含所有可能的标记分隔符。

*   `pptr`：一个指向`char*`类型变量的指针，该函数将在其中存储信息，以便在找到第一个标记后能够继续搜索后续标记。

注意
指向`char*`类型变量的指针将是`char**`类型。你将在下一章中了解更多相关信息。当然，对于一个`char*`类型的变量`ptr`，指向它的指针是`&ptr`。

该函数返回一个`char*`类型的指针，该指针指向一个标记的第一个字符，如果未找到标记则返回`NULL`，这意味着字符串为空或完全由分隔符组成。在搜索多个标记时，`strtok_s()`的操作过程如下：

*   在第一次使用非`NULL`的`str`调用函数时，会搜索`str`以找到第一个不是分隔符的字符。如果未找到这样的字符，则字符串中没有标记，函数返回`NULL`。如果找到了非分隔符字符，函数会继续搜索后续字符以找到分隔符字符。当找到这样的分隔符时，它会被替换为`\0`以终止该标记，然后你可以再次以`NULL`作为第一个参数调用该函数以查找另一个标记。

*   在第二次及后续对给定字符串的搜索调用中，第一个参数必须为`NULL`，并且第二个和第四个参数必须与第一次函数调用中使用的参数相同。如果你清楚自己在做什么，可以提供不同的`delimiters`字符串参数。该函数从`str`中上一个插入的`\0`之后的位置开始搜索非分隔符字符。如果未找到这样的字符，则返回`NULL`。如果找到了这样的字符，则会在`str`中搜索后续字符，以找到`delimiters`中的分隔符。如果找到了分隔符，它会被替换为`\0`以终止该标记，然后你可以再次以`NULL`作为第一个参数调用该函数以查找另一个标记。

如果`strtok_s()`的操作看起来仍有些令人困惑，一个实际的例子会有所帮助。但要在键盘输入的文本中使用它，你需要一种读取字符序列的方法。`stdio.h`中的`gets_s()`函数就是实现这一目的的一种方式。这是一个可选函数，因为它取代了现已弃用的`gets()`，因此你不应再使用它。（当然，在旧代码中仍可能找到它。）我们需要记住，扩展库（大多以`_s()`后缀结尾）仅在Windows编译器（如Pelles C或Visual Studio）中实现；此外，你需要将`__STDC_WANT_LIB_EXT1__`符号定义为1才能使用它。

`gets_s()`函数需要两个参数。第一个是数组的地址，例如`str`，用于存储读取的字符；第二个是数组的大小。该函数从键盘读取最多比数组大小少一个字符的输入，包括空格。如果在`str`中存储了最大数量的字符后还有更多字符输入，这些字符将被丢弃。按下回车键会终止输入。该函数会在读取的最后一个字符后追加`\0`。如果你直接按回车而不输入任何字符，则`str[0]`会被设置为`\0`。如果一切正常，`gets_s()`会返回`str`；否则返回`NULL`。你将在下一个示例中看到它的实际应用，该示例对你输入的文本进行分词。

### 动手试一试：对字符串进行分词

该程序将从你输入的文本中提取所有单词：

```c
// 程序 6.7 查找所有单词
// 扩展库（大多以 _s() 后缀结尾）仅在 Windows 编译器（如 Pelles C 或 Visual Studio）中实现
#define __STDC_WANT_LIB_EXT1__ 1   // 使函数的可选版本可用
#include <stdio.h>
#include <string.h>
int main(void)
{
    char delimiters[] = " \".,;:!?)(";       // 散文分隔符
    char buf[100];                           // 键盘输入行的缓冲区
    char str[1000];                          // 存储待分词的散文
    char* ptr = NULL;                        // strtok_s() 使用的指针
    str[0] = '\0';                           // 将第一个字符设置为空
    size_t str_len = sizeof(str);
    size_t buf_len = sizeof(buf);
    printf("请输入少于 %zd 个字符的散文。\n"
           "输入空行以终止输入：\n", str_len);
    // 从键盘读取多行散文
    while(true)
    {
        if(!gets_s(buf, buf_len))               // 读取一行输入
        {
            printf("读取字符串时出错。\n");
            return 1;
        }
        if(!strnlen_s(buf, buf_len))            // 空行结束输入
            break;
        if(strcat_s(str, str_len, buf))         // 将该行连接到 str
        {
            printf("超过最大允许输入长度。\n");
            return 1;
        }
    }
    printf("你输入的散文中的单词是：\n");
    // 查找并列出散文中的所有单词
    unsigned int word_count = 0;
    char * pWord = strtok_s(str, &str_len, delimiters, &ptr);  // 查找第一个单词
    // 对于 Microsoft 编译器，请改用此行：
    // char * pWord = strtok_s(str, delimiters, &ptr);  // 查找第一个单词
    if(pWord)
    {
        do
        {
            printf("%-18s", pWord);
            if(++word_count % 5 == 0)
                printf("\n");
            pWord = strtok_s(NULL, &str_len, delimiters, &ptr);  // 查找后续单词
            // 对于 Microsoft 编译器，请改用此行：
            //pWord = strtok_s(NULL, delimiters, &ptr);    // 查找后续单词
        }while(pWord);                               // NULL 结束分词
        printf("\n 共找到 %u 个单词。\n", word_count);
    }
    else
        printf("未找到任何单词。\n");
    return 0;
}
```

以下是该程序的一些输出示例：

```
请输入少于 1000 个字符的散文。
输入空行以终止输入：
My father's family name being Pirrip, and my Christian name Philip,
my infant tongue could make of both names nothing longer
or more explicit than Pip.
So, I called myself Pip, and came to be called Pip.
你输入的散文中的单词是：
My                father's          family            name              being
Pirrip            and               my                Christian         name
Philip            my                infant            tongue            could
make              of                both              names             nothing
longer            or                more              explicit          than
Pip               So                I                 called            myself
Pip               and               came              to                be
called            Pip
共找到 37 个单词。
```

### 工作原理

分隔符集合有些随意，但它包含了在散文中通常用于分隔单词的大多数字符：

```c
char delimiters[] = " \".,;:!?)(";       // 散文分隔符
```

声明了两个数组：`buf`用于存储一行输入，`str`用于保存待分词的完整散文。下一个变量用于分词过程：

```c
char* ptr = NULL;                        // strtok_s() 使用的指针
```

`ptr`变量保存一个字符串地址，`strtok_s()`函数将用它来记录正在被分词的字符串中的位置，以便下次调用时使用。为了让函数更新`ptr`，它需要访问其内存地址。`ptr`的地址是`&ptr`，这将作为第四个参数传递给函数。

你将`str`的第一个元素初始化为`\0`，这样它就包含一个空字符串。这是为了允许将第一个输入字符串连接到`str`。

在提示输入后，在一个循环中读取一行或多行输入：

```c
while(true)
{
    if(!gets_s(buf, buf_len))               // 读取一行输入
    {
        printf("读取字符串时出错。\n");
        return 1;
    }
    if(!strnlen_s(buf, buf_len))            // 空行结束输入
        break;
    if(strcat_s(str, str_len, buf))         // 将该行连接到 str
    {
        printf("超过最大允许输入长度。\n");
        return 1;
    }
}
```

`while`循环持续执行，直到循环体中的`break`语句被执行。我们使用`gets_s()`来读取输入，因为它可以读取包含空格的字符串，而`scanf_s()`则不能。`gets_s()`函数会读取最多`buf_len-1`个字符到`buf`中，并追加一个`\0`。与任何输入或输出操作一样，可能会出现错误。如果某种错误阻止了`gets_s()`函数成功读取输入，它将返回`NULL`（正常情况下，它返回作为参数传递的地址，即本例中的`buffer`）。因此，你使用`if`语句检查读取操作是否成功。如果读取操作因任何原因失败，这将输出一条消息并结束程序。键盘输入错误相对罕见，因此在后续示例中从键盘读取时，我不会总是包含此检查，但如果你从文件读取，验证读取是否成功至关重要。

当输入空行时，`buf`中字符串的长度将为0，这会导致执行`break`语句，从而终止输入操作并结束循环。每行输入通过`strcat_s()`函数连接到`str`的当前内容。当操作可能超过`str`的容量时，该函数返回一个非零值，这将导致输出一条消息，并通过返回1终止程序。

第一个标记由以下语句查找并提取：

```c
char * pWord = strtok_s(str, &str_len, delimiters, &ptr);  // 查找第一个单词
// 若使用 Microsoft 编译器，请改用以下代码行：
// char * pWord = strtok_s(str, delimiters, &ptr);  // 查找第一个单词
```

调用`strtok_s()`查找第一个标记时，第一个参数为`str`。后续查找更多标记的调用必须将第一个参数设为`NULL`，以告知函数这是连续操作。返回的地址会在`if`语句中进行测试，以确保在尝试查找更多标记之前至少存在一个标记。当未找到标记时，`strtok_s()`返回`NULL`。

在找到第一个标记后，对输入进行分词的操作在`do-while`循环中完成：

```c
do
{
    printf("%-18s", pWord);
    if(++word_count % 5 == 0)
        printf("\n");
    pWord = strtok_s(NULL, &str_len, delimiters, &ptr);  // 查找后续单词
    // 若使用 Microsoft 编译器，请改用以下代码行：
    //pWord = strtok_s(NULL, delimiters, &ptr);    // 查找后续单词
}while(pWord);                                         // NULL 表示分词结束
```

循环体中输出上一次调用`strtok_s()`找到的标记，并再次调用该函数查找下一个标记。如果返回值为`NULL`，循环将结束。`word_count`中记录的计数值用于控制输出，因此每行最多显示五个标记。每当计数值是五的倍数时，输出一个换行符。标记的转换说明`%-18s`会在宽度为18个字符的字段中左对齐输出标记（因为使用了`-`）。我选择这个字段宽度是为了让五列能容纳在本书页面的宽度内，而非作为容纳大多数单词的合适宽度。

此外，根据定义，`strtok`和`strchr`可以用`strpbrk`（字符串指针中断）替代：成功完成后，`strpbrk()`应返回一个指向字节的指针，如果`s1`中未出现`s2`中的任何字节，则返回空指针。

换句话说，它将返回一个指向所提供的任意分隔符字符首次出现位置的指针。

## 将换行符读入字符串

程序6.7存在一个问题。每行输入通过按Enter键结束，这会输入一个换行符，但`gets_s()`不会将其存储在输入数组中。这意味着，如果你没有在一行末尾或下一行开头添加空格，一行的最后一个单词将与下一行的第一个单词连接在一起，仿佛它们是一个单词。这使得输入过程相当不自然。你可以使用`fgets()`函数更好地实现输入过程，该函数会将换行符存储在用于结束输入操作的字符串中。这是一个更通用的输入函数，可用于读取文件以及键盘输入。你将在第12章学习文件输入和输出。

`fgets()`函数需要三个参数：输入数组的地址（例如`str`）；要读取的最大字符数（通常为`str`的大小）；以及输入源（对于键盘而言是`stdin`）。该函数最多读取第二个参数指定字符数减一个字符，并追加`\0`。按Enter键会导致`\n`被存储在`str`中。这会结束输入操作，因此还会存储一个`\0`来终止字符串。程序6.7的另一个版本将演示此操作。

### 动手试一试：读取换行符

与程序6.7的先前版本相比，只需更改三行代码。`delimiters`数组现在包含一个`\n`字符，输入操作调用`fgets()`而非`gets_s()`，并且结束输入循环的条件现在检测`buf`中的第一个字符是否为`\n`：

```c
// 程序 6.7A 读取换行符
#define __STDC_WANT_LIB_EXT1__ 1   // 使函数的可选版本可用
#include <stdio.h>
#include <string.h>
int main(void)
{
    char delimiters[] = " \n\".,;:!?)(";     // 散文分隔符
    // 其他声明同程序 6.7...
    printf("请输入少于 %zd 个字符的散文。\n"
           "输入空行以结束输入：\n", str_len);
    // 从键盘读取多行散文
    while(true)
    {
        if(!fgets(buf, buf_len, stdin))        // 读取一行输入
        {
            printf("读取字符串时出错。\n");
            return 1;
        }
        if(buf[0] == '\n')                     // 空行结束输入
            break;
        if(strcat_s(str, str_len, buf))        // 将该行连接到 str
        {
            printf("超过最大允许输入长度。");
            return 1;
        }
    }
    // 其余代码同程序 6.7...
    return 0;
}
```

### 工作原理

该程序的工作方式与之前基本相同，只是更加用户友好。换行符被存储在输入中并作为分隔符，从而消除了先前版本程序中出现的问题。当你输入空行时，换行符被存储在`buf`的第一个元素中。这用于决定何时结束输入循环。你也可以在`buf`中的字符串长度为1时结束循环。

# 分析与转换字符串

你可以使用 `ctype.h` 头文件中声明的库函数来检查字符串中的字符，该头文件已在第 3 章中介绍过。这些函数提供了一系列非常灵活的分析功能，使你能够测试字符的类型。它们的另一个优点是独立于你所使用计算机的字符编码。为方便你回顾，表 6-1 列出了用于测试各种字符类别的函数。

### 表 6-1 字符分类函数

| 函数 | 测试内容 |
| --- | --- |
| `islower()` | 小写字母 |
| `isupper()` | 大写字母 |
| `isalpha()` | 大写或小写字母 |
| `isalnum()` | 大写或小写字母或数字 |
| `iscntrl()` | 控制字符 |
| `isprint()` | 任何可打印字符（包括空格） |
| `isgraph()` | 任何可打印字符（不包括空格） |
| `isdigit()` | 十进制数字（`'0'`–`'9'`） |
| `isxdigit()` | 十六进制数字（`'0'`–`'9'`、`'A'`–`'F'`、`'a'`–`'f'`） |
| `isblank()` | 标准空白字符（空格、`'\t'`） |
| `isspace()` | 空白字符（空格、`'\n'`、`'\t'`、`'\v'`、`'\r'`、`'\f'`） |
| `ispunct()` | 对于 `isspace()` 和 `isalnum()` 均返回 `false` 的可打印字符 |

函数的参数是要测试的字符。如果字符属于被测试的集合，所有这些函数都会返回一个非零的 `int` 类型值；否则返回零。当然，这些返回值分别可以转换为 `true` 和 `false`，因此你可以将它们用作布尔值。接下来，我们看看如何使用这些函数来测试字符串中的字符。

## `动手试一试：字符分类`

下面的示例用于统计从键盘输入的字符串中数字、字母和标点符号的数量：

```c
// 程序 6.8 测试字符串中的字符
#define __STDC_WANT_LIB_EXT1__ 1   // 使函数的可选版本可用
#include <stdio.h>
#include <ctype.h>
#define BUF_SIZE 100
int main(void)
{
    char buf[BUF_SIZE];            // 输入缓冲区
    int nLetters = 0;              // 输入中的字母数量
    int nDigits = 0;               // 输入中的数字数量
    int nPunct = 0;                // 输入中的标点符号数量
    printf("请输入一个有趣的字符串，长度不超过 %d 个字符：\n", BUF_SIZE);
    if(!gets_s(buf, sizeof(buf)))  // 将字符串读入缓冲区
    {
        printf("读取字符串时出错。\n");
        return 1;
    }
    size_t i = 0;                  // 缓冲区索引
    while(buf[i])
    {
        if(isalpha(buf[i]))
            ++nLetters;                // 增加字母计数
        else if(isdigit(buf[i]))
            ++nDigits;                 // 增加数字计数
        else if(ispunct(buf[i]))
            ++nPunct;
        ++i;
    }
    printf("\n 您的字符串包含 %d 个字母、%d 个数字和 %d 个标点符号。\n",
           nLetters, nDigits, nPunct);
    return 0;
}
```

以下是该程序的典型输出：

```
请输入一个有趣的字符串，长度不超过 100 个字符：
I was born on the 3rd of October 1895, which is long ago.
您的字符串包含 38 个字母、5 个数字和 2 个标点符号。
```

### `工作原理`

这个示例相当简单。你在以下 `if` 语句中将字符串读入数组 `buf`：

```c
if(!gets_s(buf, sizeof(buf)))  // 将字符串读入缓冲区
{
    printf("读取字符串时出错。\n");
    return 1;
}
```

你输入的字符串通过可选的标准库函数 `gets_s()` 读入 `buf` 数组。之所以能使用该函数，是因为你将 `__STDC_WANT_LIB_EXT1__` 定义为 1。`gets_s()` 函数的优点是，只要 `buf` 数组有足够的元素，它就能读取从键盘输入的所有字符（包括空格），直到你按下回车键。字符串末尾会自动追加一个 `'\0'`。

分析字符串的语句如下：

```c
while(buf[i])
{
    if(isalpha(buf[i]))
        ++nLetters;                // 增加字母计数
    else if(isdigit(buf[i]))
        ++nDigits;                 // 增加数字计数
    else if(ispunct(buf[i]))
        ++nPunct;
    ++i;
}
```

在 `while` 循环中，输入字符串被逐个字符地测试。只要 `buf[i]` 不包含 `'\0'`，循环就会继续。在 `if` 语句中检查字母字符、数字和标点符号。当找到匹配项时，相应的计数器就会递增。在检查完 `buf[i]` 后，索引 `i` 会递增，以便在下一次迭代中检查下一个字符。

# 转换字符大小写

你已经看到，标准库还包含两个可通过 `ctype.h` 访问的转换函数。`toupper()` 函数将小写字母转换为大写，而 `tolower()` 函数则执行相反操作。这两个函数都会返回转换后的字符，如果字符已经是正确的大小写或无法转换（如标点符号），则返回原字符。因此，你可以使用以下语句将字符串转换为大写：

```c
for(int i = 0 ; (buf[i] = (char)toupper(buf[i])) != '\0' ; ++i);
```

这个循环会逐个字符遍历 `buf` 数组中的整个字符串，将小写字母转换为大写，同时保持大写字母和不可转换字符不变，从而将整个字符串转换为大写。当遇到字符串终止字符 `'\0'` 时，循环停止。这种将所有操作都放在循环控制表达式中的模式在 C 语言中相当常见。之所以需要强制转换为 `char` 类型，是因为 `toupper()` 返回的是 `int` 类型。如果没有这个强制转换，编译器会发出警告。

让我们通过一个实际示例来演示如何将这些函数应用于字符串。

## `试一试：转换字符`

你可以将 `toupper()` 函数与 `strstr()` 函数结合使用，以忽略大小写的方式查找一个字符串是否出现在另一个字符串中。请看以下示例：

```c
// 程序 6.9 查找一个字符串在另一个字符串中的出现位置
#define __STDC_WANT_LIB_EXT1__ 1       // 使函数的可选版本可用
#include <stdio.h>
#include <string.h>
#include <ctype.h>
#define TEXT_LEN 100                   // 最大输入文本长度
#define SUBSTR_LEN 40                  // 最大子字符串长度
int main(void)
{
    char text[TEXT_LEN];                 // 用于存储待搜索字符串的输入缓冲区
    char substring[SUBSTR_LEN];          // 用于存储待查找子字符串的输入缓冲区
    printf("请输入待搜索的字符串（少于 %d 个字符）：\n", TEXT_LEN);
    gets_s(text, TEXT_LEN);
    printf("\n 请输入待查找的子字符串（少于 %d 个字符）：\n", SUBSTR_LEN);
    gets_s(substring, SUBSTR_LEN);
    printf("\n 输入的第一个字符串：\n%s\n", text);
    printf("输入的第二个字符串：\n%s\n", substring);
    // 将两个字符串都转换为大写。
    for(int i = 0 ; (text[i] = (char)toupper(text[i])) != '\0' ; ++i);
    for(int i = 0 ; (substring[i] = (char)toupper(substring[i])) != '\0' ; ++i);
    printf("第二个字符串%s 在第一个字符串中找到。\n",
           ((strstr(text, substring) == NULL) ? "未" : "已"));
    return 0;
}
```

该示例的典型运行结果如下：

```
请输入待搜索的字符串（少于 100 个字符）：
Cry havoc, and let slip the dogs of war.
请输入待查找的子字符串（少于 40 个字符）：
The Dogs of War
输入的第一个字符串：
Cry havoc, and let slip the dogs of war.
输入的第二个字符串：
The Dogs of War
第二个字符串已在第一个字符串中找到。
```

### `工作原理`

该程序包含三个不同的阶段：读取输入字符串、将两个字符串转换为大写、在第一个字符串中查找第二个字符串的出现位置。

首先，使用 `printf()` 提示用户输入，并使用 `gets_s()` 函数将输入读入 `text`：

```c
printf("请输入待搜索的字符串（少于 %d 个字符）：\n", TEXT_LEN);
gets_s(text, TEXT_LEN);
```

以相同的方式将待查找的子字符串读入 `substring` 数组。这里的 `gets_s()` 函数会从键盘读取任何字符串，包括空格，输入在按下回车键时终止。输入过程仅允许第一个字符串 `text` 输入 `TEXT_LEN-1` 个字符，第二个字符串 `substring` 输入 `SUBSTR_LEN-1` 个字符。如果输入的字符超过此限制，超出的部分将被忽略，因此程序运行是安全的。

当然，如果输入超出限制，字符串将被截断，结果可能不正确。以下语句会打印出两个字符串，从而可以清楚地看到这一点：

```c
printf("\n 输入的第一个字符串：\n%s\n", text);
printf("输入的第二个字符串：\n%s\n", substring);
```

两个字符串的大小写转换通过以下语句完成：

```c
// 将两个字符串都转换为大写。
for(int i = 0 ; (text[i] = (char)toupper(text[i])) != '\0' ; ++i);
for(int i = 0 ; (substring[i] = (char)toupper(substring[i])) != '\0' ; ++i);
```

使用 `for` 循环进行转换，所有工作都在循环的控制表达式中完成。第一个 `for` 循环将 `i` 初始化为 0，然后在循环条件中将 `text` 的第 `i` 个字符转换为大写，并将结果存回 `text` 的同一位置。只要第二个循环控制表达式中存储在 `text[i]` 中的字符代码非零（即除 `NULL` 之外的任何字符），循环就会继续。索引 `i` 在第三个循环控制表达式中递增。第二个循环以完全相同的方式工作，将子字符串转换为大写。

将两个字符串都转换为大写后，无论原始字符串中字符的大小写如何，都可以测试 `substring` 是否出现在 `text` 中。该测试在报告结果的输出语句内部完成：

```c
printf("第二个字符串%s 在第一个字符串中找到。\n",
       ((strstr(text, substring) == NULL) ? "未" : "已"));
```

条件运算符根据 `strstr()` 函数是否返回 `NULL`，选择 `"未"` 或 `"已"` 作为输出字符串的一部分。你之前已经看到，当第二个参数指定的字符串在第一个字符串中未找到时，`strstr()` 函数返回 `NULL`。否则，它会返回找到子字符串的地址。

## 将字符串转换为数值

`stdlib.h` 头文件声明了一些函数，可用于将字符串转换为数值。表 6-2 中的每个函数都需要一个参数，该参数是一个指向字符串的指针，或是一个包含表示数值的字符串的 `char` 类型数组。

表 6-2 将字符串转换为数值的函数

| 函数 | 返回值 |
| --- | --- |
| `atof()` | 从字符串参数生成的 `double` 类型值。字符串 `"INF"` 或 `"INFINITY"`（字符可大写或小写）被识别为 `double` 类型的无穷大，字符串 `"NAN"`（大写或小写）被识别为“非数值” |
| `atoi()` | 从字符串参数生成的 `int` 类型值 |
| `atol()` | 从字符串参数生成的 `long` 类型值 |
| `atoll()` | 从字符串参数生成的 `long long` 类型值 |

对于所有这四个函数，开头的空白字符（`isspace()` 返回 `true` 的字符）会被忽略。数值的字符表示之后任何不能构成该数值一部分的字符也会被忽略。

尽管这些函数自 C99 起就已定义，但从 C17 开始，其定义被固定（为清晰起见重新定义），使得 `nan`、`nanf` 和 `nanl` 函数根据以下规则转换指向的字符串。调用 `nan("n-char-sequence")` 等价于 `strtod("NAN(n-char-sequence)", (char**) NULL)`；调用 `nan("")` 等价于 `strtod("NAN()", (char**) NULL)`，其中 `n-char-sequence` 是一系列字母数字字符。

这些函数非常易于使用。以下是程序 6.9a 中的一个示例代码片段：

```c
char value_str[] = "98.4";
double value = atof(value_str);         // 将字符串转换为浮点数
```

`value_str` 数组包含一个 `double` 类型值的字符串表示。你将数组名作为参数传递给 `atof()` 函数，将其转换为 `double` 类型。其他三个函数的使用方式类似。

当你需要以字符串格式读取数值输入时，这些函数特别有用。当数据输入的序列不确定时，就可能出现这种情况，因此你需要分析字符串以确定其内容。一旦你确定了字符串表示的数值类型，就可以使用相应的库函数进行转换。

你还可以使用一些更复杂的函数，它们可以将字符串中的多个子字符串转换为浮点数值。这些函数如表 6-3 所示。

表 6-3 将子字符串转换为浮点数值的函数

| 函数 | 返回值 |
| --- | --- |
| `strtod()` | 从第一个参数指定的字符串的初始部分生成一个 `double` 类型的值。第二个参数是一个指向 `char*` 类型变量（例如 `ptr`）的指针，函数将在该变量中存储被转换为 `double` 值的子字符串之后第一个字符的地址。如果未找到可以转换为 `double` 类型的字符串，则变量 `ptr` 将包含作为第一个参数传递的地址 |
| `strtof()` | 返回一个 `float` 类型的值。在其他所有方面，其工作方式与 `strtod()` 相同 |
| `strtold()` | 返回一个 `long double` 类型的值。在其他所有方面，其工作方式与 `strtod()` 相同 |

这些函数能识别“INF”、“INFINITY”和“NAN”，正如本节前面讨论的函数那样。它们能识别带或不带指数、十进制或十六进制形式的浮点数值。十六进制值必须以 `0x` 或 `0X` 开头；根据我的经验，十六进制浮点常量非常罕见。以下是如何从单个字符串中将多个子字符串转换为 `double` 值的示例，代码片段来自程序 6.9b：

```c
double value = 0;
char str[] = "3.5 2.5 1.26";      // 要转换的字符串
char *pstr = str;                 // 指向要转换的字符串的指针
char *ptr = NULL;                 // 指向转换后字符位置的指针
while(true)
{
    value = strtod(pstr, &ptr);     // 从 pstr 开始转换
    if(pstr == ptr)                 // 如果未进行转换，则存储 pstr...
        break;                        // ...因此我们完成了
    else
    {
        printf("  %f", value);        // 输出结果值
        pstr = ptr;                   // 为下一次转换存储起始位置
    }
}
```

执行此片段将输出字符串中的三个浮点数值。当 `strtod()` 将你作为第一个参数传递的地址存储到 `ptr` 中时，表示未找到可以转换的字符序列。因此，`pstr` 最初指向 `str` 的开头。当转换一个子字符串时，该函数会将子字符串之后第一个字符的地址存储到 `ptr` 中。由于你将此地址存储到 `pstr` 中，它便成为下一个要转换的子字符串的起始地址。

你也有用于转换整数值的函数。`strtol()` 函数返回从子字符串生成的 `long` 值。它需要三个参数：
*   第一个参数是要转换的子字符串的地址。
*   第二个参数是一个指向 `char*` 类型变量（例如 `ptr`）的指针，函数将在该变量中存储被转换为 `long` 值的子字符串之后第一个字符的地址。如果未找到可以转换为 `long` 类型的字符串，则 `ptr` 将包含作为第一个参数传递的地址。
*   第三个参数是一个 `int` 类型的值，用于指定整数的数基。该值可以为 0，用于指定带或不带符号的十进制、八进制或十六进制整数常量。它也可以是从 2 到 36 的值，用于指定值的基数。对于基数为 16 的情况，子字符串可以选择以 `0x` 或 `0X` 开头。对于基数为十或更大的数基，超过九的数字由字母序列表示，从大写或小写的 a 开始。

对于 C23 的 `strtol*()` 函数，存在可选前缀 `0b` 或 `0B`，用于更明确地设置语义（如果使用基数 0 或 2）。

你还可以使用函数 `strtoll()`、`strtoul()` 和 `strtoull()`，它们分别将子字符串转换为 `long long`、`unsigned long` 和 `unsigned long long` 类型的值。这些函数的工作方式与 `strtol()` 基本相同。

上述所有函数的名称都带有基于每个函数可以转换的数据类型的后缀：`u` 表示无符号，`l` 表示长整型，`d` 表示双精度浮点型，`f` 表示单精度浮点型。因此，例如，我们可以推断 `strtold` 是转换为 `long double` 类型。

以下是如何转换字符串中多个值的示例，代码片段来自程序 6.9c：

```c
char str[] = "123 234 0xAB 111011 0b111";char *pstr = str;
char *ptr = NULL;
long a = strtol(pstr, &ptr, 0);            // 转换十进制值       a = 123
pstr = ptr;                                // 起始位置为下一个字符
unsigned long b = strtoul(pstr, &ptr, 0);  // 转换十进制值       b = 234L
pstr = ptr;                                // 起始位置为下一个字符
long c = strtol(pstr, &ptr, 16);           // 转换十六进制值     c = 171
pstr = ptr;                                // 起始位置为下一个字符
long d = strtol(pstr, &ptr, 2);            // 转换二进制值       d = 59
pstr = ptr;                                                                        // 起始位置为下一个字符
//(使用可选前缀 0b 或 0B)，基数 0 或 2
long e = strtol(pstr, &ptr, 0);                                // 转换二进制值         e = 7
```

对于 C23，返回值为 7。对于旧版本，上述代码中变量“e”将返回 0。

存储的值显示在注释中。即使没有开头的 `0x`，十六进制子字符串也能被正确转换。因为它有开头的 `0x`，你可以将基数指定为 0。

## 设计一个程序

你即将完成本章的学习。剩下的内容是通过一个较大的示例来运用目前所学的知识。

### 问题描述

你将开发一个程序，该程序从键盘读取任意长度的文本段落，并统计每个单词在文本中出现的频率（不区分大小写）。段落的长度并非完全任意，因为你必须在程序中为数组大小设定某个限制，但你可以将存储文本的数组设置得足够大。

### 分析过程

为了从键盘读取段落，你需要能够读取任意长度的输入行，并将它们拼接成一个包含整个段落的字符串。你也不希望行被截断，因此 `fgets()` 函数是输入操作的不错选择。如果在代码开头定义一个符号来指定存储段落的数组大小，那么你就可以通过修改该符号的定义来改变程序的容量。

文本中会包含标点符号，因此你需要以某种方式处理它们，以便能够将单词分隔开。如果每个单词之间由一个或多个空格分隔，那么从文本中提取单词就会很容易。你可以通过将所有不属于单词的字符替换为空格来实现这一点。你将移除所有标点符号以及文本中存在的任何其他特殊字符。我们不需要保留原始文本，但如果你需要，可以在移除标点符号之前复制一份。

分离单词将变得简单。你只需将每个连续的非空格字符序列作为一个单词提取出来。你可以将单词存储在另一个数组中。由于要统计单词出现次数且不区分大小写，你可以将每个单词以小写形式存储。当你发现一个新单词时，必须将其与所有已找到的单词进行比较，以确定它是否之前出现过。只有当该单词尚未存在时，你才将其存储到数组中。为了记录每个单词的出现次数，你需要另一个数组来存储单词计数。这个数组需要能够容纳与程序中预设单词数量相等的计数。

### 解决方案

本节概述了解决问题所需的步骤。该程序归结为一个简单的步骤序列，这些步骤或多或少相互独立。目前，实现该程序的方法将受到你目前所学知识的限制，等到你学习第 9 章时，你将能够更高效地实现它。

#### 步骤 1

第一步是从键盘读取段落。由于输入行数任意，因此需要使用一个不定循环。以下是实现该功能的初始代码：

```c
// 程序 6.10 分析文本
#define __STDC_WANT_LIB_EXT1__ 1            // 使函数的可选版本可用
#include <stdio.h>
#include <string.h>
#define TEXT_LEN  10000                     // 文本最大长度
#define BUF_SIZE  100                        // 输入缓冲区大小
#define MAX_WORDS   500                     // 不同单词的最大数量
#define WORD_LEN     12                     // 单词最大长度

int main(void)
{
    char delimiters[] = " \n\".,;:!?)(";      // 单词分隔符
    char text[TEXT_LEN] = "";                 // 存储完整文本
    char buf[BUF_SIZE];                       // 存储一行输入
    char words[MAX_WORDS][WORD_LEN];          // 存储文本中的单词
    int nword[MAX_WORDS] = {0};               // 单词出现次数
    int word_count = 0;                       // 已存储的单词数量

    printf("请在任意数量的行上输入文本。");
    printf("\n 输入空行以结束输入：\n");

    // 读取任意数量的文本行
    while(true)
    {
        // 仅包含换行符的空字符串表示输入结束
        fgets(buf, BUF_SIZE, stdin);
        if(buf[0] == '\n')
            break;
        // 拼接新字符串并检查是否有空间容纳最新输入
        if(strcat_s(text, TEXT_LEN, buf))
        {
            printf("文本容量已超出。程序终止。\n");
            return 1;
        }
    }

    // 在 text 数组中查找单词的代码...
    // 输出单词的代码...

    return 0;
}
```

如果你愿意，可以编译并运行这段代码。`delimiters` 数组是一个字符串，标识了所有可能的单词分隔符。符号 `TEXT_LEN` 和 `BUF_SIZE` 分别指定了 `text` 和 `buf` 数组的容量。`text` 数组将存储整个段落，而 `buf` 数组存储一行输入。`text` 数组初始化为空字符串，因为你将把输入行追加到其中。

符号 `MAX_WORDS` 和 `WORD_LEN` 分别定义了可容纳的最大单词数量和单词的最大长度。我选择 `WORD_LEN` 的值是出于页面宽度的考虑，而非根据单词可能出现的长度。单词将存储在二维数组 `words` 中。`nword` 数组的每个元素存储了 `words` 数组对应行中单词的出现次数。`nword` 的所有元素都初始化为 0。`word_count` 变量将存储已找到的不同单词的数量，并作为 `words` 和 `nword` 数组的索引。

为了表示输入操作结束，用户输入一个空行。`fgets()` 函数会在输入数组中存储一个换行符，因此仅按 Enter 键会得到字符串 `"\n"`，所以 `buf` 中的第一个字符将是 `\n`。`fgets()` 函数从 `stdin` 读取最多 `BUF_SIZE - 1` 个字符。如果用户输入的行超过此长度，实际上也没关系。超出 `BUF_SIZE - 1` 的字符将留在输入流中，并在下一次循环迭代时被读取。你可以通过将 `BUF_SIZE` 设置为 10 并输入超过十个字符的行来验证这一点。

如果拼接无法完成，`strcat_s()` 函数会返回一个非零整数。在这种情况下，失败的原因可能是 `text` 数组中没有足够的未使用空间来容纳最新输入，因此你可以利用 `strcat_s()` 的返回值来检测这种情况。此时，程序会在输出一条消息后异常结束。

以下是执行此输入操作后输出的示例：

```
请在任意数量的行上输入文本。
输入空行以结束输入：
玛丽有只小羊羔，
它的脚黑如煤灰，
它把脚伸进玛丽的果酱面包，
黑乎乎的脚丫子。
```

# 本章小结

在本章中，你将前几章学到的技巧应用到了处理字符串这一通用问题上。与数值数据类型相比，字符串带来了不同且可能更复杂的挑战。

本章大部分内容涉及使用数组处理字符串，但我也介绍了指针。指针将为你处理字符串及其他许多事务提供更大的灵活性，你将在下一章中发现这一点。不过，首先请通过一些练习来巩固所学知识。

## 步骤 2

下一步是从 `text` 数组中提取单词，并将它们存储在 `words` 数组中。每找到一个单词，代码必须检查该单词之前是否已被找到。如果已被找到，则必须递增 `nword` 中该单词的计数。如果找到的是新单词，则将该单词复制到 `words` 数组的下一个可用行，并将 `nword` 中对应的计数设置为 1。由于 `strtok_s()` 的工作方式，你会在找到其余单词之前先找到第一个单词。以下是实现此功能的代码：

```c
size_t len = TEXT_LEN;
char *ptr = NULL;
char* pWord = strtok_s(text, &len, delimiters, &ptr);    // 找到第一个单词
// 对于 Microsoft 编译器，请改用此行：
//char* pWord = strtok_s(text, delimiters, &ptr);    // 找到第一个单词
if(!pWord)
{
    printf("未找到任何单词。程序结束。\n");
    return 1;
}
strcpy_s(words[word_count], WORD_LEN, pWord);
++nword[word_count++];
```

`len` 和 `ptr` 变量被 `strtok_s()` 函数用来记录数据，这些数据将在查找 `text` 中由 `delimiters` 数组中的字符分隔的单词时使用。由于该函数需要修改这些变量中存储的值，你必须将变量的地址作为参数传递，而不是变量本身。`strtok_s()` 函数返回找到的单词的地址，这肯定非 `NULL`，因为这是第一个单词。确认 `pWord` 不为 `NULL` 后，你将单词复制到 `words` 数组中，将对应的 `nword` 元素的值从 0 递增到 1，并将 `word_count` 递增到 1。因为你使用了后缀版本的递增运算符，`word_count` 将在其当前值被用于索引 `nword` 数组之后才递增。因此，`words[0]` 将包含第一个单词，而 `nword[0]` 将为 1。

现在你需要找到 `text` 中的其余单词：

```c
bool new_word = true;                               // 对于已存在的单词为 false
while(true)
{
    pWord = strtok_s(NULL, &len, delimiters, &ptr);   // 找到后续单词
    // 对于 Microsoft 编译器，请改用此行：
    //pWord = strtok_s(NULL, delimiters, &ptr);        // 找到后续单词
    if(!pWord)
        break;                                          // NULL 表示分词结束
    // 检查是否已存在该单词
    for(int i = 0 ; i < word_count ; ++i)
    {
        if(strcmp(pWord, words[i]) == 0)
        {
            ++nword[i];                                 // 已存在，递增计数
            new_word = false;                           // 标记为重复单词
            break;
        }
    }
    if(new_word)                                        // 如果是新单词
    {
        if(word_count >= MAX_WORDS)
        {
            printf("存储单词的容量已超出。\n");
            return 1;
        }
        strcpy_s(words[word_count], WORD_LEN, pWord);   // 存储新单词
        ++nword[word_count++];                          // 计数置为 1，并递增单词数
    }
    else
        new_word = true;                                // 重置标志为 true
}
```

当找到的单词是重复的时，`new_word` 变量将被设置为 `false`。单词的搜索在不定 `while` 循环中进行。`strtok_s()` 的第一个参数为 `NULL` 表示该调用是在之前传递给该函数的字符串中查找单词。如果返回 `NULL`，则没有更多单词，因此你退出循环。当找到一个单词时，`for` 循环将该单词与之前存储在 `words` 数组中的单词进行比较。如果该单词已存在于 `words` 数组中，则递增 `nword` 数组中对应的值，并将 `new_word` 设置为 `false`，以表明该单词是重复的，无需存储。在 `for` 循环之后，你在 `if` 语句中检查 `new_word`。如果其值为 `true`，则 `pWord` 指向一个新单词，因此你将其复制到 `words` 中的下一个空闲元素，并递增 `nword` 中对应的元素。后一个操作也会递增 `word_count`。如果 `new_word` 为 `false`，表明找到了重复单词，你只需将其重置为 `true`，为 `while` 循环的下一次迭代做好准备。在每次循环迭代结束时，我们检查是否超出了 `words` 和 `nword` 数组的边界。

## 步骤 3

你需要添加的最后一段代码将输出单词及其出现频率。以下是程序的完整清单，包含了步骤 2 中的附加代码，并且此步骤的代码以粗体字体突出显示：

```c
// 程序 6.10 分析文本
#define __STDC_WANT_LIB_EXT1__ 1            // 使函数的可选版本可用
#include <stdio.h>
#include <string.h>
#include <stdbool.h>
#define TEXT_LEN  10000                     // 文本的最大长度
#define BUF_SIZE 100                        // 输入缓冲区大小
#define MAX_WORDS   500                     // 不同单词的最大数量
#define WORD_LEN     12                     // 单词的最大长度

int main(void)
{
    char delimiters[] = " \n\".,;:!?)(";      // 单词分隔符
    char text[TEXT_LEN] = "";                 // 存储完整的文本
    char buf[BUF_SIZE];                       // 存储一行输入
    char words[MAX_WORDS][WORD_LEN];          // 存储文本中的单词
    int nword[MAX_WORDS] = {0};               // 单词出现次数
    int word_count = 0;                       // 已存储的单词数量

    printf("在任意数量的行上输入文本。");
    printf("\n 输入空行以结束输入：\n");
    // 读取任意数量的文本行
    while(true)
    {
        // 仅包含换行符的空字符串
        // 表示输入结束
        fgets(buf, BUF_SIZE, stdin);
        if(buf[0] == '\n')
            break;
        // 连接新字符串并检查是否有空间容纳最新输入
        if(strcat_s(text, TEXT_LEN, buf))
        {
            printf("文本的最大容量已超出。程序终止。\n");
            return 1;
        }
    }

    // 找到第一个单词
    size_t len = TEXT_LEN;
    char *ptr = NULL;
    char* pWord = strtok_s(text, &len, delimiters, &ptr);    // 找到第一个单词
    // 对于 Microsoft 编译器，请改用此行：
    //char* pWord = strtok_s(text, delimiters, &ptr);    // 找到第一个单词
    if(!pWord)
    {
        printf("未找到任何单词。程序结束。\n");
        return 1;
    }
    strcpy_s(words[word_count], WORD_LEN, pWord);
    ++nword[word_count++];

    // 找到其余的单词
    bool new_word = true;                                // 对于已存在的单词为 false
    while(true)
    {
        pWord = strtok_s(NULL, &len, delimiters, &ptr);    // 找到后续单词
        // 对于 Microsoft 编译器，请改用此行：
        //pWord = strtok_s(NULL, delimiters, &ptr);        // 找到后续单词
        if(!pWord)
            break;                                           // NULL 表示分词结束
        // 检查是否已存在该单词
        for(int i = 0 ; i < word_count ; ++i)
        {
            if(strcmp(pWord, words[i]) == 0)
            {
                ++nword[i];                                 // 已存在，递增计数
                new_word = false;                           // 标记为重复单词
                break;
            }
        }
        if(new_word)                                        // 如果是新单词
        {
            if(word_count >= MAX_WORDS)
            {
                printf("存储单词的容量已超出。\n");
                return 1;
            }
            strcpy_s(words[word_count], WORD_LEN, pWord);   // 存储新单词
            ++nword[word_count++];                          // 计数置为 1，并递增单词数
        }
        else
            new_word = true;                                // 重置标志为 true
    }

    // 列出单词
    for(int i = 0; i < word_count ; ++i)
    {
        printf("  %-13s  %3d", words[i], nword[i]);
        if((i + 1) % 4 == 0)
            printf("\n");
    }
    printf("\n");
    return 0;
}
```

单词及其对应频率在一个遍历单词数量的 `for` 循环中输出。循环代码通过当 `i+1` 的值是 4 的倍数时向 `stdout` 写入一个换行符，来安排每行输出四个单词及其频率。

当你学完完整的 C 语言后，你会以非常不同的方式组织这个程序，将代码分割成几个更短的函数。到第 9 章时，你将能够做到这一点，我鼓励你在学完第 9 章后重新审视这个示例。以下是完整程序的一个输出示例：

```
在任意数量的行上输入文本。
输入空行以结束输入：
When I makes tea I makes tea, as old mother Grogan said.
And when I makes water I makes water.
Begob, ma'am, says Mrs Cahill, God send you don't make them in the same pot.
When             1  I                4  makes            4  tea              2
as               1  old              1  mother           1  Grogan           1
said             1  And              1  when             1  water            2
Begob            1  ma'am            1  says             1  Mrs              1
Cahill           1  God              1  send             1  you              1
don't            1  make             1  them             1  in               1
the              1  same             1  pot              1
```

## 练习

以下练习旨在让你实践本章所学内容。如果遇到困难，请回顾本章内容寻求帮助。若仍无法解决，你可以从 Apress 网站的源代码/下载部分（[`www.apress.com`](http://www.apress.com)）下载解答，但这应是最后的手段。

**练习 6-1.** 编写一个程序，提示用户从键盘输入一个小于 1000 的正整数，然后创建并输出一个字符串，该字符串为该整数的英文单词形式。例如，如果输入 `941`，程序将生成字符串 `"Nine hundred and forty one"`。

**练习 6-2.** 编写一个程序，允许输入一个由逗号分隔的单词列表，然后提取这些单词并逐行输出，同时移除任何前导或尾随空格。例如，如果输入为

```
John  ,  Jack ,   Jill
```

则输出应为

```
John
Jack
Jill
```

**练习 6-3.** 编写一个程序，从至少五个你自选的思考主题中随机输出一条“今日思考”。

**练习 6-4.** 回文是指忽略空格和标点后，正读反读都相同的短语。例如，“Madam, I’m Adam”和“Are we not drawn onward, we few? Drawn onward to new era?”都是回文。编写一个程序，判断从键盘输入的字符串是否为回文。