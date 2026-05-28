# 23. 预处理器

当我们编译程序时，许多步骤会按顺序发生。在这里，我们将了解三个主要阶段：`预处理`、`编译`和`链接`。

`预处理`是预处理器以多种方式修改源文件内容的过程。然后，编译器`编译`源代码并将其转换为`目标文件`。链接器随后将目标文件`链接`在一起，生成可执行文件或库。

当我们启动编译过程时，预处理器工具会在编译开始前修改文件的源代码。它通过使用各种`预处理器指令`来实现这一点。指令以 `#` 符号开头，并且不以分号结尾。指令不是语句。虽然当我们阅读代码时，它们对我们人类来说看起来像语句，但它们是对预处理器的指示，告诉它如何在编译阶段开始前修改我们源代码的内容。还记得 `#include <stdio.h>` 的用法吗？那也是一条预处理器指令。让我们从 `#include` 指令开始。

## 23.1 #include

`#include` 指令将指定文件的内容包含/插入到我们的源文件中。要包含的文件通常是扩展名为 (`.h`) 的头文件。该指令的语法如下：

```c
#include <filename.ext>
以及：
#include "filename.ext"
```

当我们需要包含标准库中的文件时，我们将文件名括在尖括号 `< >` 中。这告诉编译器在预定的标准库位置搜索该文件。

我们可以创建自己的头文件，并将其称为`用户自定义头文件`。要包含用户自定义头文件，我们将文件名括在双引号 (`" "`) 中。现在，编译器会在我们的源代码文件所在的同一目录中搜索该文件。如果在那里找不到，它也会在标准库位置搜索。

让我们创建一个包含几个标准库文件的示例：

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
int main(void)
{
    printf("包含了几个标准库头文件。\n");
}
```

*输出：*

```
包含了几个标准库头文件。
```

这个示例包含了多个标准库头文件。这使我们能够在主程序中使用这些头文件中声明的功能。我们将在第 2 部分更详细地讨论标准库。

现在，让我们创建自己的头文件，将其命名为 `myheaderfile.h`，并放在我们的 `source.c` 文件所在的同一文件夹中。该头文件目前可以为空，因为我们仅用它来演示如何将用户自定义头文件包含到我们的源文件中。我们的 `source.c` 文件的内容是：

```c
#include <stdio.h>         // 标准库头文件
#include "myheaderfile.h" // 用户自定义头文件
int main(void)
{
    printf("包含了一个标准库头文件和一个用户自定义头文件。\n");
}
```

*输出：*

```
包含了一个标准库头文件和一个用户自定义头文件。
```

第一个 `#include` 指令包含了名为 `stdio.h` 的标准库头文件，第二个 `#include` 指令将我们名为 `myheaderfile.h` 的用户自定义头文件包含到了 `source.c` 文件中。

因此，我们无需手动复制头文件内容然后粘贴到源文件中，只需使用 `#include` 指令，它就会为我们完成这项工作。

## 23.2 #define

`#define` 指令创建一个宏名称。其语法如下：

```c
#define some_identifier replacement_text
```

`#define` 指令用`替换文本`替换源代码中的`标识符`。当编译开始时，预处理器会用`替换文本`替换源代码中所有出现的`标识符名称`。示例：

```c
#include <stdio.h>
#define MAX 100
int main(void)
{
    printf("符号标识符 MAX 是：%d\n", MAX);
}
```

*输出：*

```
符号标识符 MAX 是：100
```

这个示例定义了一个符号名称 `MAX`，我们可以在程序中使用它。该标识符每次出现都会被文本 `100` 替换。按照惯例，宏标识符名称全部大写。我们可以将此宏用作变量的初始化器：

```c
#include <stdio.h>
#define MAX 100
int main(void)
{
    int x = MAX;
    printf("x 的值是：%d\n", x);
}
```

*输出：*

```
x 的值是：100
```

或者在数组声明和循环中使用：

```c
#include <stdio.h>
#define ARRAY_ELEMENTS 3
int main(void)
{
    int arr[ARRAY_ELEMENTS];
    arr[0] = 10;
    arr[1] = 20;
    arr[2] = 30;
    for (int i = 0; i < ARRAY_ELEMENTS; i++)
    {
        printf("%d\n", arr[i]);
    }
}
```

*输出：*

```
10
20
30
```

请记住，这里的标识符 `ARRAY_ELEMENTS` 只是一个文本宏，在编译开始时会被`展开`为其他文本。该名称本身不是一个占用内存的变量/对象。预处理器只是在编译开始时将每次出现的 `ARRAY_ELEMENTS` 替换为 `3`。对我们来说，使用符号名称 `ARRAY_ELEMENTS` 而不是魔法数字 `3` 更有意义。

我们也可以定义一个表示字符值的宏：

```c
#include <stdio.h>
#define MY_NEW_LINE '\n'
#define MY_SPACE ' '
int main(void)
{
    printf("这个示例%c 使用了%c 宏。", MY_SPACE, MY_NEW_LINE);
}
```

*输出：*

```
这个示例使用了
宏。
```

## 23.3 #undef

当我们不再需要一个宏，或者想要重新定义一个宏时，我们使用 `#undef` 指令来`取消定义`一个宏名称。一个取消定义宏的示例：

```c
#include <stdio.h>
#define MY_MAX 123
int main(void)
{
    int x = MY_MAX;
    printf("值是：%d\n", x);
    #undef MY_MAX
    printf("宏已取消定义。名称 MY_MAX 不再存在。\n");
}
```

*输出：*

```
值是：123
宏已取消定义。名称 MY_MAX 不再存在。
```

在我们可以`重新定义`一个宏之前，必须先`取消定义`它。示例：

```c
#include <stdio.h>
#define MY_MAX 123
int main(void)
{
    int x = MY_MAX;
    printf("值是：%d\n", x);
    #undef MY_MAX
    printf("宏已取消定义。名称 MY_MAX 不再存在。\n");
    #define MY_MAX 456
    printf("宏 MY_MAX 已重新定义并再次存在。\n");
    x = MY_MAX;
    printf("值是：%d\n", x);
}
```

*输出：*

```
值是：123
宏已取消定义。名称 MY_MAX 不再存在。
宏 MY_MAX 已重新定义并再次存在。
值是：456
```

这个示例用新值`重新定义`了 `MY_MAX` 宏。工作流程如下：定义一个宏，使用它，取消定义它，然后用新值再次定义它。如果我们省略了 `#undef` 步骤，编译器会发出警告。

## 23.4 条件编译

我们也可以编译源代码的某些部分（片段、章节、区域）而排除其他部分。我们通过使用一些`条件指令`来实现这一点。

### 23.4.1 #if

`#if` 指令的语法如下：

```c
#if some_condition_that_is_constant_expression
我们的源代码
#endif
```

被 `#if` 和 `#endif` 指令包围的代码部分，在条件为真时会被编译。

`#if` 指令检查一个条件（即常量表达式）的值。它标记了我们想要编译的源代码的开始。每个 `#if` 指令都与一个 `#endif` 指令配对。`#endif` 指令标记了 `#if` 块的结束，也就是我们想要编译的源代码块的结束。如果 `#if` 指令检查的条件为真，则该部分代码会被编译。否则，它会被跳过。示例：

```c
#include <stdio.h>
#define MY_FLAG 123
int main(void)
{
    #if MY_FLAG < 123
        printf("这部分代码 (A)\n");
        printf("将不会被编译。\n");
    #endif
    printf("这部分代码 (B)\n");
    printf("将会被编译。\n");
}
```

*输出：*

```
这部分代码 (B)
将会被编译。
```

这里，我们定义了一个名为 `MY_FLAG` 的宏，它展开为一个值为 123 的常量表达式。然后我们使用 `#if` 指令检查宏表达式是否`小于` 123。由于条件不成立，被 `#if` 和 `#endif` 指令包围的代码部分将不会被编译——它会被跳过。

### 23.4.1 多条件分支（#if/#elif/#else/#endif）

我们还可以在 `#if` `#endif` 块内包含额外的 `#else` 和 `#elif` 指令，以创建多个分支或检查多个条件。示例：

```
#include 
#define MY_FLAG 123
int main(void)
{
#if MY_FLAG < 123
printf("这部分代码 (A)\n");
printf("将不会被编译。\n");
#elif MY_FLAG == 123
printf("这部分代码 (B)\n");
printf("将会被编译。\n");
#else
printf("这部分代码 (C)\n");
printf("也将被跳过。\n");
#endif
}
```

*输出：*

```
这部分代码 (B)
将会被编译。
```

在这个例子中，只有 `#elif` 部分/分支中的源代码会被编译，因为只有 `MY_FLAG == 123` 这个条件求值为真。

### 23.4.2 #ifdef

`#ifdef` 指令检查一个宏名称是否已被定义。该指令的语法如下：

```
#ifdef macro_name
我们的源代码
#endif
```

我们使用 `#ifdef` 指令，通过检查某个宏是否先前已被定义，来有条件地编译部分源代码。如果为真，则该部分源代码会被编译。示例：

```
#include 
#define MY_MACRO
int main(void)
{
#ifdef MY_MACRO
printf("这部分代码 (A)\n");
printf("将会被编译。\n");
#endif
#ifdef NON_EXISTING_MACRO
printf("这部分代码 (B)\n");
printf("将不会被编译。\n");
#endif
}
```

*输出：*

```
这部分代码 (A)
将会被编译。
```

解释：在这个例子中，我们使用 `#define MY_MACRO` 语句定义了一个名为 `MY_MACRO` 的宏（没有指定替换值，这是可以的；我们可以用 `#define` 这样做）。然后，我们使用 `#ifdef MY_MACRO` 预处理命令检查这个宏是否已定义。由于它已被定义，该源代码块被编译。

接着，我们使用 `#ifdef NON_EXISTING_MACRO` 命令检查一个名为 `NON_EXISTING_MACRO` 的不存在的宏是否已定义。它没有被定义，因为之前没有定义过名为 `NON_EXISTING_MACRO` 的宏，因此接下来的源代码被排除在编译之外。

### 23.4.3 #ifndef

`#ifndef` 指令检查一个宏名称*是否未被定义*。该指令使用以下语法：

```
#ifndef macro_name
我们的源代码
#endif
```

该指令检查给定的宏名称是否*未被定义*，如果是，则编译以 `#endif` 指令结尾的那部分源代码。示例：

```
#include 
#define MY_MACRO
int main(void)
{
#ifndef MY_MACRO
printf("这部分代码 (A)\n");
printf("将不会被编译。\n");
#endif
#ifndef NON_EXISTING_MACRO
printf("这部分代码 (B)\n");
printf("将会被编译。\n");
#endif
}
```

*输出：*

```
这部分代码 (B)
将会被编译。
```

这个例子定义了一个名为 `MY_MACRO` 的宏，然后检查这个宏是否*未*被定义。由于该宏在前面已被定义，这部分源代码被跳过，不会被编译。

然后，该例子检查 `NON_EXISTING_MACRO` 是否未被定义。这是真的——该宏确实没有被定义，因此接下来的源代码被编译。

我们可以利用这个指令，在宏尚未被定义时定义它。示例：

```
#include 
int main(void)
{
#ifndef MY_MACRO
#define MY_MACRO
printf("宏已定义。\n");
#endif
}
```

*输出：*

```
宏已定义。
```

这个例子检查 `MY_MACRO` 是否未被定义。由于它未被定义，我们继续在后续代码中定义它。这段代码也被称为*代码守卫*，常用于头文件中以避免多次包含文件。我们将在后续章节中更详细地讨论代码守卫。

## 23.5 内置宏

有一些我们可以使用的内置宏。例如，`__LINE__` 内置宏会给出使用该宏的语句所在的行号：

```
#include 
int main(void)
{
printf("当前源代码行是：%d\n", __LINE__);
printf("这条语句在第：%d 行\n", __LINE__);
}
```

*输出：*

```
当前源代码行是：5
这条语句在第：6 行
```

`__FILE__` 宏会给出（展开为）源代码文件的名称：

```
#include 
int main(void)
{
printf("这个源代码文件名为：%s\n", __FILE__);
}
```

*输出：*

```
这个源代码文件名为：source2.c
```

还有 `__TIME__` 和 `__DATE__` 宏，它们会展开为预处理器被使用的时间和日期。另一个内置宏是 `__STDC_VERSION__`，它展开为一个代表用于编译的 `C` 标准的常量整数值。

`__func__` 字符串返回调用函数的名称。示例：

```
#include 
void myfunction()
{
printf("这个函数的名字是：%s\n", __func__);
}
int main(void)
{
myfunction();
}
```

*输出：*

```
这个函数的名字是：myfunction
```

## 23.6 类函数宏

还有一些更复杂的宏可以接受参数。这些被称为*类函数宏*。我们调用这些宏的方式与调用函数相同。

让我们编写一个简单的类函数宏，它接受两个参数并展开为表示这两个参数之和的文本：

```
#include 
#define MY_SUM(x, y) ((x) + (y))
int main(void)
{
int mysum = MY_SUM(10, 20);
printf("结果是：%d\n", mysum);
}
```

*输出：*

```
结果是：30
```

这个例子定义了一个类函数宏，它有两个参数 `x` 和 `y`。然后该宏*展开*为使用相同参数的 `((x) + (y))` 文本。我们在宏展开中的参数周围使用了*额外的括号*，以避免任何运算符优先级问题。在主程序中，我们像调用函数一样调用这个宏，并提供了两个任意参数 `10` 和 `20`。此时，预处理器将 `MY_SUM(10, 20)` 文本替换为 `((10) + (20))` 文本。我们也可以说宏 `MY_SUM(10, 20)` *展开为* `((10) + (20))` 文本。

我们也可以使用前面的宏来对两个浮点数求和：

```
#include 
#define MY_SUM(x, y) ((x) + (y))
int main(void)
{
double mysum = MY_SUM(123.456, 789.101);
printf("结果是：%.3lf\n", mysum);
}
```

*输出：*

```
结果是：912.557
```

这个例子使用了相同的宏 `MY_SUM`，但参数类型不同。这里，我们使用该宏对两个 `double` 类型的参数求和。

虽然类函数宏和宏编程乍一看可能很有用，但出于几个原因应该避免使用它们。类函数宏会被求值两次，不保留类型安全性，更难阅读，并且会引入不必要的复杂性。

注意

优先使用真正的函数，而不是类函数宏。