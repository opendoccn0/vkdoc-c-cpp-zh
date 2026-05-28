# 1. C 语言简介

C 编程语言诞生于 20 世纪 70 年代，但至今仍被广泛使用，并且是许多其他语言的基础。因此，我选择使用 C 语言来解决本书中演示的数值问题。

本书所使用的 C 语言水平足以解决这里的数值问题，但书末附有一个附录，展示了你可能希望在本书的解决方案中或将来使用 C 语言工作时用到的扩展功能。

如果你的计算机上还没有 C 语言开发环境，你可以从微软免费下载。你可以安装他们的微软软件开发工具包（SDK）。另一种使用 C 语言的方式是通过 Visual Studio。同样，也可以下载其某个版本。

### 注意

附录 A 包含两个开发环境的指南。

## 第一个程序

通常被认为是编程语言良好入门的方式是编写一段代码，仅仅在屏幕上打印一条简单的消息。

以下是一个示例。

```
/* 这是我的第一个 C 语言程序 */
int main()
{
printf("我的第一个程序\n");
return(0);
}
```

末尾的“`\n`”将光标返回到新的一行。请亲自尝试一下。打开记事本，输入代码，然后将文件保存到你想要保存程序的目录中。保存时，在文件名后加上“.c”（例如，如果你想把它命名为 myfirstprog，那么就命名为 myfirstprog.c）。

现在你需要编译它。通过输入“`cl myfirstprog.c`”来完成编译。编译会将你编写的代码转换为计算机硬件能够理解的“机器码”。它还会链接你的程序可能需要的任何其他软件。

`int main()` 将你的代码界定在 `{` 和 `}` 之间（尽管我们稍后会看到，你可以在 `main()` 部分之外编写独立的代码片段，并从 `main()` 部分调用它）。

代码中的“`printf`”告诉计算机打印每对双引号之间的任何内容。`return(0);` 表示你在调用 `printf` 时没有检测到任何错误。确保在语句后面加上分号 `;`。这告诉编译器指令到此结束。如果你不这样做，编译器会将紧随其后的任何内容（在本例中是 `return(0)`）视为同一指令的一部分。这将导致程序失败。

给你的程序起一个能描述其功能的名称是一个好习惯，这样当你列出目录中的所有程序时，你就知道该看哪一个了。在每个程序的开头添加注释来说明其功能也很重要。在代码中就是 `/* 这是我的第一个 C 语言程序 */`。注释通常也写在程序内部，用来描述一段代码或甚至单行代码的功能。编译器会忽略 `/*` 和 `*/` 之间的所有内容。但要小心。如果你忘记在注释末尾加上 `*/`，编译器会认为之后的所有内容都是注释。请亲自尝试一下。修改 myfirstprog 的代码，去掉注释结束标记（`*/`）。然后编译并运行它。你应该会得到一个“`fatal error`”。

## 获取并打印一个字符

既然我们可以向运行我们程序的人显示消息，我们就可以要求他们输入一个字符，然后读取该字符，并将其打印到屏幕上。实现此目的的一种方法是使用指令 `getchar` 和 `putchar`。以下是实现此功能的代码示例。

```
#include 
/* 读取并显示一个数字 */
int main () {
char c;
printf("输入字符: ");
c = getchar(); /* 读取字符 */
printf("输入的字符: ");
putchar(c); /* 写入字符 */
return(0);
}
```

`int main()`、`printf` 和 `return` 与你的第一个程序中的类似。`char c;` 意味着你在程序中预留了一个位置，用于存储读取的字符。然后 `c` 可以在你的程序中作为一个变量被引用。`getchar()` 读取运行你程序的人输入的字符，然后 `putchar()` 将该字符打印回屏幕。在代码 `c=getchar()` 中，`=` 号表示“赋值给”。所以这条指令的意思是获取字符并将其赋值给变量 c。

### 注意

变量只是我们想要使用的计算机内存中的一个区域。我们给这些区域命名，以便于访问。

稍后我们会看到一些代码，其中我们想知道一个变量（比如 x）是否等于另一个变量（比如 y）。在这种情况下，我们使用“`==`”来表示等于，例如，“if `x == y`”。尝试输入前面的程序。随意命名该程序，但同样，取一个有助于你记住程序功能的名称是好的做法。使用 `cl progname.c` 编译你的程序，然后输入 `progname` 运行它。尝试输入一个字符。你的程序应该会回复你输入的字符。尝试输入你的名字。会发生什么？`getchar()` 只读取一个字符，它只会将你输入的第一个字符存储到程序中的 `char c` 数据存储中。`#include <stdio.h>` 是一条命令，告诉编译器将执行 `getchar()` 和 `putchar()` 的代码附加到你的可执行程序中。`stdio` 指的是标准输入输出库。注意程序中告诉你正在发生什么的注释。这仅仅是为了你将来阅读程序时的方便。可以省略它们，程序运行结果完全相同。

## 两数相加

现在我们知道如何提示用户输入一个数字，我们可以扩展程序，让他们输入两个数字，然后在程序中将它们相加并显示结果。

以下是实现此功能的代码。

```
/* 读取两个整数，相加并显示结果 */
#define _CRT_SECURE_NO_WARNINGS
#include
int main()
{
int this_is_a_number1, this_is_a_number2, total;
printf("请输入一个整数:\n ");
scanf("%d", &this_is_a_number1); /* 读取数字 */
printf("你输入了 %d\n", this_is_a_number1);
printf("请输入另一个数字: \n");
scanf("%d", &this_is_a_number2); /* 读取数字 */
printf("你输入了 %d\n", this_is_a_number2);
total = this_is_a_number1 + this_is_a_number2;/* 两数相加 */
printf("总和是 %d\n", total);
return 0;
}
```

在这个程序中，我们读取最多 10 位的整数。我们使用程序开头所示的 `int` 为每个数字定义存储空间。我们还为相加后存储总和的位置指定了存储空间，即 `total`。请注意，只要它们都是 `int` 类型，我们就可以在 `int` 命令后将所有存储名称并列列出。

### 注意

类型是我们区分数据的方式，例如，整数是 `int` 类型，而像“A”、“$”和“?”这样的字符是 `char` 类型。关于数据类型的更多信息可以在附录 B 中找到。

在这个程序中，我们使用 `scanf` 从屏幕读取字符，而不是 `getchar()`。这是因为我们要相加的数字可能不止一个字符。`scanf` 和 `printf` 中的 `%d` 指定要读取或写入一个整数。在这里的 `printf` 中，要打印的结果存储在“`total`”中。

输入代码，并再次为你的程序起一个有意义的名称。尝试输入数字。检查你的答案。

输入正数和负数。检查你的答案。

请注意，你的数字必须是整数。

（但如果我们想加小数呢？）

## 两个十进制数相加

这段代码与两个整数相加的代码类似。在本例中，我们可以对十进制数进行加法运算。我们将这些数的存储类型定义为 `float`，即浮点数。

```
/*  两个浮点数相加 */
#define _CRT_SECURE_NO_WARNINGS
#include
int main()
{
float this_is_a_number1, this_is_a_number2, total;
printf("请输入一个数字：\n ");
scanf("%f", &this_is_a_number1); /* 读取十进制数 */
printf("您输入的是 %f\n", this_is_a_number1);
printf("请输入另一个数字：\n");
scanf("%f", &this_is_a_number2); /* 读取十进制数 */
printf("您输入的是 %f\n", this_is_a_number2);
total = this_is_a_number1 + this_is_a_number2;/* 将两个数相加 */
printf("总和是 %f\n", total);
return 0;
}
```

输入并编译此程序。使用十进制数（正数和负数）测试该程序。请注意，在我们的 `scanf` 和 `printf` 中，我们使用的是 `%f`，而不是之前程序中使用的 `%d`。`%d` 表示我们想要打印或读取一个整数，而 `%f` 表示我们想要读取或打印一个浮点数。

现在我们可以将两个数相加了。那乘法呢？

## 两个数相乘

# 乘法和除法

输入下面这段代码。除了乘号之外，它与上一段代码几乎完全相同。用合适的数字进行测试。

```c
#define _CRT_SECURE_NO_WARNINGS
#include <stdio.h>

/*  两个浮点数相乘 */
int main()
{
    float this_is_a_number1, this_is_a_number2, total;
    printf("请输入一个数字：\n ");
    scanf("%f", &this_is_a_number1); /* 读取数字 */
    printf("您输入的是 %f\n", this_is_a_number1);
    printf("请输入另一个数字：\n");
    scanf("%f", &this_is_a_number2); /* 读取数字 */
    printf("您输入的是 %f\n", this_is_a_number2);
    total = this_is_a_number1 * this_is_a_number2;/* 将两个数相乘 */
    printf("乘积是 %f\n", total);
    return 0;
}
```

这样我们就能进行加法和乘法运算了。你大概能猜到接下来要做什么了。或许你可以尝试在不看下一段文字的情况下，自己编写一个“两个数相除”的程序。

## 两个数相除

以下是你可能会编写的代码。

```c
/*  两个浮点数相除 */
#define _CRT_SECURE_NO_WARNINGS
#include <stdio.h>

/*  两个浮点数相除 */
int main()
{
    float this_is_a_number1, this_is_a_number2, total;
    printf("请输入一个数字：\n");
    scanf("%f", &this_is_a_number1); /* 读取数字 */
    printf("您输入的是 %f\n", this_is_a_number1);
    printf("请输入另一个数字：\n ");
    scanf("%f", &this_is_a_number2); /* 读取数字 */
    printf("您输入的是 %f\n", this_is_a_number2);
    total = this_is_a_number1 / this_is_a_number2;/* 将两个数相除 */
    printf("商是 %f\n", total);
    return 0;
}
```

如果你还没做……请输入代码，编译并测试它。由于这是除法运算，你可以尝试将其中一个测试用例设为除以零。

## For 循环

在我们编写两个数的程序时，如果要对十个类似的数做同样的操作，就会显得有些繁琐。我们可以通过重复编写十次类似的代码来实现。但我们可以通过编写一段代码，然后循环执行这段代码十次来简化操作。这被称为“for 循环”。

下面是一个示例，展示 for 循环如何帮助我们。

```c
#define _CRT_SECURE_NO_WARNINGS
#include <stdio.h>

/* 演示 for 循环 */
main()
{
    float this_is_a_number, total;
    int i;
    total = 0;
    /* for 循环执行 10 次 */
    for (i = 0;i < 10;i++)
    {
        printf("请输入一个数字：\n ");
        scanf("%f", &this_is_a_number); /* 读取数字 */
        total = total + this_is_a_number;
    }
    printf("总和是 = %f\n", total);
}
```

`for` 语句的格式是：`for`(初始值; 结束条件; 增量)。

要循环执行的代码包含在 `for` 语句后的 `{` 和语句后的 `}` 之间。

在 `for` 语句中，变量 `i` 被用作在循环过程中递增和测试的变量。`i` 的初始值为 0，如 `for` 语句的第一部分所示；然后每次循环内的代码执行完毕后，`i` 的值增加 1（这就是 `i++` 的作用）。每次循环后，都会测试 `i` 的值是否达到 10（这是 `i<10` 部分的作用）。当达到时，循环停止。因此，在本例中，循环内的代码被执行了十次。在代码中，用户被要求输入一个数字。每次循环中，这个数字都会被累加到 `total` 中，然后打印出最终值。

如果我们把 for 循环内的三行代码分别写出十次，也能得到相同的输出结果，但正如你所见，使用循环节省了时间和空间，并且代码易于理解。另外，想象一下，如果你想让循环执行 1000 次，你只需要将 `for` 命令中的 `i<10` 改为 `i<1000` 即可。

## 流程图

当你初次设计程序时，你可能会随手记下一些笔记来提醒自己该做什么以及何时做。有一些图表在这方面会很有帮助。这些图表被称为流程图。流程图是一个有用的工具，可以帮助你理解程序的逻辑顺序。

流程图中通常使用一组特定的形状。一些组织会为特定形状赋予特定含义。如果来自不同组织的人查看流程图，这将会很有用。因此，了解这些形状的含义是很有用的。通常，这些形状及其常见含义如图 1-1 所示。

![图 1-1 流程图符号的通用含义](img/480762_1_En_1_Fig1_HTML.png)

图 1-2 展示了一个示例。

![图 1-2 流程图逻辑示例](img/480762_1_En_1_Fig2_HTML.png)

这个 for 循环本可以用于你之前的程序。从顶部开始，沿着线条向下走。for 循环的逻辑应该与你程序的逻辑相同。

你还可以更进一步，在一个循环内部包含另一个循环。这被称为“嵌套 for 循环”。

请看这个程序。

```c
#define _CRT_SECURE_NO_WARNINGS
#include <stdio.h>

/* 演示嵌套 for 循环 */
main()
{
    float this_is_a_number, total;
    int i, j;
    total = 0;
    /* 外层 for 循环执行 10 次 */
    for (i = 0;i < 10;i++)
    {
        /* 内层 for 循环执行 2 次 */
        for (j = 0;j < 2;j++)
        {
            printf("请输入一个数字：\n ");
            scanf("%f", &this_is_a_number); /* 读取数字 */
            total = total + this_is_a_number;
        }
    }
    printf("总和是 = %f\n", total);
}
```

这与你之前的 for 循环程序类似，区别在于在原来的 for 循环内部，我们又嵌套了另一个循环。因此，每次程序进入外层循环时，都会执行内层循环的三行代码。外层循环执行十次，内层循环执行两次，所以总共会执行这三行代码 2*10 = 20 次。

图 1-3 展示了这个程序的流程图。

![图 1-3 嵌套 for 循环](img/480762_1_En_1_Fig3_HTML.png)

创建这个程序并测试它。你可能已经注意到，这里只需使用一个上限为 20 的 for 循环就能达到同样的效果。完全正确，但在实际应用中，我们通常会在外层循环中执行其他操作，同时保留内层循环。

## Do 循环

还有一种方法可以实现与 for 循环类似的功能，但其格式略有不同。该循环先执行“`do`”，然后在 `{}` 内包含一系列命令，最后以“`while` …”结尾，其中“…”是一个需要为真的条件。当条件不为真时，程序就会跳出循环。因此，我们使用“do”循环来实现与第一个 for 循环程序相同的功能。do 循环中的 `i++` 指令只是将 `i` 的当前值加 1。要减 1，则使用 `i--`。

```c
#define _CRT_SECURE_NO_WARNINGS
#include <stdio.h>

/* 演示 do 循环 */
main()
{
    float this_is_a_number, total;
    int i;
    total = 0;
    i = 0;
    /* do 循环会一直执行，直到 i 的值达到 10 */
    do {
        printf("请输入一个数字：\n ");
        scanf("%f", &this_is_a_number);
        total = total + this_is_a_number;
        i++;
    }while( i < 10);
    printf("总和 = %f\n", total);
}
```

你会发现，得到的结果与你的 for 循环程序相同。

## Switch 指令

C 语言中另一个有用的指令是 `switch`。它接收一个值，并根据该值跳转到代码中的相应位置。在下面的程序中，用户可以输入 1 到 5 之间的任意整数值。

`switch` 指令接收该值，如果值是 1，则跳转到 `case 1:`；如果是 2，则跳转到 `case 2:`，以此类推。如果输入的数字不是 1 到 5 之间的整数，则会跳转到 `default:` 分支，并输出一条错误信息。

# C语言条件语句与数组

## switch 语句

`switch` 操作示例：

```c
#define _CRT_SECURE_NO_WARNINGS
#include 
/* switch 操作示例 */
int main()
{
int this_is_a_number;
printf("请输入一个介于 1 和 5 之间的整数：\n ");
scanf("%d", &this_is_a_number);
switch (this_is_a_number)
{
case 1:
printf("情况 1：值为：%d", this_is_a_number);
break;
case 2:
printf("情况 2：值为：%d", this_is_a_number);
break;
case 3:
printf("情况 3：值为：%d", this_is_a_number);
break;
case 4:
printf("情况 4：值为：%d", this_is_a_number);
break;
case 5:
printf("情况 5：值为：%d", this_is_a_number);
break;
default:
printf("错误，值为：%d", this_is_a_number); /* 输入的数字不在 1 到 5 之间 */
}
return 0;
}
```

你也可以用特定字符代替数字来做类似的事情。然后使用字符作为 `case` 名称跳转到相应位置，例如，如果你输入 `a`，就会跳转到 `case a:`。

输入并测试以下程序。这段代码期望用户输入小写字母 a、b、c、d 或 e。任何其他输入都会进入 `default` 选项。

```c
#define _CRT_SECURE_NO_WARNINGS
#include 
/* 在字符上使用 switch 的示例 */
int main()
{
char this_is_a_character;
printf("请输入字符 a、b、c、d 或 e：\n ");
scanf("%c", &this_is_a_character);
switch (this_is_a_character)
{
case 'a':
printf("输入了 a");
break;
case 'b':
printf("输入了 b");
break;
case 'c':
printf("输入了 c");
break;
case 'd':
printf("输入了 d");
break;
case 'e':
printf("输入了 e");
break;
default:
printf("默认选项 ");
}
return 0;
}
```

## If Then Else

当程序中需要决定执行一个操作还是另一个操作时，我们使用 `if` 语句。这些语句相当直接。基本形式是：

```
if (某个条件为真)
执行一个任务
```

这是 `if` 的基本形式。我们可以将其扩展为：

```
if (某个条件为真)
执行一个任务
else
执行另一个不同的任务
```

以下是一些演示此功能的 C 代码。

```c
#include 
/* if 操作示例 */
int main()
{
int this_is_a_number;
printf( "请输入一个介于 1 和 10 之间的整数：\n " );
scanf( "%d", &this_is_a_number );
if (this_is_a_number <6)
printf( "这个数字小于 6；\n " );
printf( "请输入一个介于 10 和 20 之间的整数：\n " );
scanf( "%d", &this_is_a_number );
if (this_is_a_number <16)
printf( "这个数字小于 16\n " );
else
printf( "这个数字大于 15\n " );
return 0;
}
```

创建并测试你的程序。测试时，一个好的做法是测试每个边界值，甚至输入错误的数据。这里没有检查你是否真的输入了指定范围内的数字。你可以自己添加一个检查。

“`if` then `else`” 类型的命令有一个扩展。这就是 “`if` then `else if`”，你可以在其中添加额外的 `if` 层级。以下是你上一个程序的扩展，以添加此功能。

## If Then Else If

```c
#define _CRT_SECURE_NO_WARNINGS
#include 
/* if then else if 操作示例 */
int main()
{
int this_is_a_number;
printf("请输入一个介于 1 和 10 之间的整数：\n ");
scanf("%d", &this_is_a_number);
if (this_is_a_number < 6)
printf("这个数字小于 6；\n ");
printf("请输入一个介于 10 和 20 之间的整数：\n ");
scanf("%d", &this_is_a_number);
if (this_is_a_number < 16)
{
printf("这个数字小于 16\n ");
}
else if (this_is_a_number == 20)
{
printf("这个数字是 20\n ");
}
else
{
printf("这个数字大于 15\n ");
}
return 0;
}
```

该程序执行与上一个程序相同的 `if` 逻辑，但后面跟的不是简单的 `else`，而是 `else if` 来测试另一个选项。因此，这里它测试输入的数字是否小于 16。如果是，则打印“这个数字小于 16”；否则，它接着测试该数字是否等于 20。如果是，则打印“这个数字是 20”。否则，打印“这个数字大于 15 但不是 20”。

## 数据数组

在我们的程序中，除了使用单个变量存储数据外，还有另一种存储方式，称为“数组”。它们可以定义为“`int arr`”，表示数组中的所有元素都是整数。也可以定义为“`char arr`”，表示所有元素都是字符。还有其他类型，我们将在后面看到。我们定义一个整数数组时，需要将数组的长度放在方括号内，例如，`int arr[8]` 表示一个包含 8 个元素的数组。

下面的程序展示了如何读取 8 个整数并将它们存储在一个数组中。

```c
#define _CRT_SECURE_NO_WARNINGS
#include
/* 演示数组使用的程序 */
int main()
{
int arr1[8];/* 定义一个包含 8 个整数的数组 */
int i;
printf("请输入 8 个整数\n");
for (i = 0;i < 8;i++)
{
scanf("%d", &arr1[i]);/* 读取到 arr1[i] */
}
printf("您输入的 8 个数字是 \n");
for (i = 0;i < 8;i++)
{
printf("%d ", arr1[i]);
}
printf("\n");
}
```

创建并测试这个程序。它将读取您输入的八个字符，并将它们存储在数组“`arr1`”中。然后读取 `arr1` 并打印出其内容。

为了向数组中读写字符，我们将其定义为“`char arr`”，并注意在 `scanf` 和 `printf` 中使用 `%c`，因为 `%c` 期望的是字符，而 `%d` 期望的是整数。

```c
#define _CRT_SECURE_NO_WARNINGS
#include
/* 演示字符数组使用的程序 */
int main()
{
char arr2[10];/* 定义一个包含 10 个字符的数组 */
int i;
printf("请输入 10 个字符 \n");
for (i = 0;i < 10;i++)
{
scanf("%c", &arr2[i]);
}
printf("您输入的 10 个字符是 \n");
for (i = 0;i < 10;i++)
{
printf("%c ", arr2[i]);
}
printf("\n");
}
```

在编写解决数学问题的软件时，数组非常有用。我们可以扩展刚才学到的概念。如果说我们刚刚使用的整数数组是一维的（即一行数字），那么我们可以拥有二维数组（类似于矩阵中的数字）。

下面是一个允许您向二维数组输入数据的程序。它的一部分最多可以包含 8 个整数，另一部分最多可以包含 7 个整数。这里定义为 `int arr1[7][8]`。您可以将其想象成如下形式。

```
1     2     3    4    5    6    7    8
4     3     4    5    6    7    8    9
0     4     5    6    7    8    9   10
9     5     6    7    8    9   10   11
3     7     8    9   10   11   12   13
8     8     9   10   11   12   13   14
6     9    10   11   12   13   14   15
```

这可以称为一个 7x8 的数组（类似于数学中的 7x8 矩阵）。以下代码将数据读入该数组。

# C语言数组与函数示例

## 二维数组与数据校验

```c
#define _CRT_SECURE_NO_WARNINGS
#include
/* 二维数组测试示例 */
int main()
{
    int arr1[7][8];/* 二维数组 */
    int i, j, k, l;
    printf("请输入行数和列数（最大 7 行，最大 8 列） \n");
    scanf("%d %d", &k, &l);
    if (k > 7 || l > 8)
    {
        printf("错误 — 行数最多为 8，列数最多为 7 \n");
    }
    else
    {
        printf("请输入数组\n");
        for (i = 0;i < k;i++)
        {
            for (j = 0;j < l;j++)
            {
                scanf("%d", &arr1[i][j]);
            }
        }
        printf("您的数组是 \n");
        for (i = 0;i < k;i++)
        {
            for (j = 0;j < l;j++)
            {
                printf("%d ", arr1[i][j]);
            }
            printf("\n");
        }
    }
}
```

这个程序中有一些新概念。除了拥有二维数组之外，我们还看到了前面提到的嵌套 `for` 循环的示例。我们还看到了一种在程序中非常有用的东西，称为“数据校验”。如果您查看数组的定义，它的第一部分有 7 个整数，第二部分有 8 个整数。如果用户尝试输入超过 8 个，程序就会出错并失败。我们可以通过检查用户为每个部分输入的整数是否超过最大预期数量来防止这种情况。这就是第一个 `if` 语句的作用。程序的第一部分将“行”数存储到 `k` 中，将列数存储到 `l` 中。`if` 语句表示，如果行数大于 7 或列数大于 8，则输出错误消息并终止程序。符号 `||` 表示“或”。

二维数组是按行存储的。因此，如果您输入前面显示的数据并打印第一行，您应该得到 1 2 3 4 5 6 7 8。您可以编写一个快速测试程序来验证这一点。

```c
#define _CRT_SECURE_NO_WARNINGS
#include
/* 二维数组测试示例 */
int main()
{
    int arr1[7][8];
    int i, j, k, l;
    printf("请输入行数和列数（最大 7 行，最大 8 列） \n");
    scanf("%d %d", &k, &l);
    if (k > 7 || l > 8)
    {
        printf("错误 — 行数最多为 8，列数最多为 7 \n");
    }
    else
    {
        printf("请输入数组\n");
        for (i = 0;i < k;i++)
        {
            for (j = 0;j < l;j++)
            {
                scanf("%d", &arr1[i][j]);
            }
        }
        printf("您的数组是 \n");
        for (i = 0;i < k;i++)
        {
            for (j = 0;j < l;j++)
            {
                printf("%d ", arr1[i][j]);
            }
            printf("\n");
        }
    }
    printf("数组的第一行\n");
    for (j = 0;j < l;j++)
    {
        printf("%d ", arr1[0][j]);
    }
    printf("\n");
}
```

这与您的二维数组程序相同，只是在末尾多了一段代码。

```c
for(j=0;j<k;j++)
{
    printf("%d ",arr1[0][j]);
}
```

这段代码只是打印出 `arr[0][0], arr[0][1], arr[0][2], arr[0][3], arr[0][4], arr[0][5], arr[0][6], arr[0][7]`。这就是数据在二维数组中的存储方式。如果您想要第二行，只需将最后一个 `for` 循环中的 `printf("%d ",arr1[0][j]);` 改为 `printf("%d ",arr1[1][j]);` 即可。

在本书后续章节中，当您编写程序对矩阵执行运算时，二维数组将至关重要。

## 函数

有时在编写程序时，你可能会发现自己在程序的不同位置编写了相似的代码行。如果将这些相似的代码行放在一个独立的位置，并在需要时调用它们，可以使代码更易于编写，也便于他人理解你的代码逻辑。这个独立的代码块被称为函数。如果函数每次被调用时需要执行略有不同的操作，这也没问题，因为你可以每次调用时传入不同的参数。下面的代码将演示这一点。这是一个相当简单的代码片段，但足以说明问题。

### 函数定义与调用

```c
#define _CRT_SECURE_NO_WARNINGS
#include 
/* 这段代码演示了函数的作用 */
/* 这里的函数比较两个数字并指出哪个更大 */
/* 用户输入三个数字，程序会告知它们之间的大小关系 */
void myfunction(int a,int b); /* 函数及其参数的声明 */
int first , second, third;
main()
{
    printf( "请输入第一个整数: " );
    scanf( "%d", &first );
    printf( "请输入第二个整数: " );
    scanf( "%d", &second );
    printf( "请输入第三个整数: " );
    scanf( "%d", &third );
    myfunction(first , second);
    myfunction(first , third);
    myfunction(second , third);
}
void myfunction(int a,int b)
/* 该函数位于 main{} 程序部分之外 */
/* 函数仅比较两个参数 a 和 b，并指出哪个更大 */
{
    if(a>b)
        printf("%d 大于 %d\n", a,b);
    else if (a<b)
        printf("%d 大于 %d\n", b,a);
    else
        printf("%d 和 %d 相等\n", a,b);
}
```

这里的函数名为 `myfunction`。注意它是在 `main{}` 之外定义的，并在程序开头进行了声明。该函数接收两个数字 `a` 和 `b`，比较它们并指出哪个更大。在程序的主部分，提示用户输入三个数字，然后将这些数字作为参数传入主代码中对 `myfunction` 的调用中。

这是一个非常简单的代码片段，但它展示了如何使用函数。

### 函数示例：打印数组行

下面的代码也展示了函数的使用方式。这段代码基于你在本章二维数组部分编写的程序。它打印出二维数组的特定行。一次函数调用要求函数打印数组的第二行，另一次调用则要求打印第一行。

```c
#define _CRT_SECURE_NO_WARNINGS
#include
/* 函数示例 */
void printarow(int row, int cols, int arr[8][8]);
int main()
{
    int arr1[8][8];
    int i, j, rows, cols;
    printf("请输入行数和列数（最大 8 行，最大 8 列）\n");
    scanf("%d %d", &rows, &cols);
    if (rows > 8 || cols > 8)
    {
        printf("错误 - 行或列最多为 8\n");
    }
    else
    {
        printf("请输入数组\n");
        for (i = 0;i < rows;i++)
        {
            for (j = 0;j < cols;j++)
            {
                scanf("%d", &arr1[i][j]);
            }
        }
        printf("你的数组是\n");
        for (i = 0;i < rows;i++)
        {
            for (j = 0;j < cols;j++)
            {
                printf("%d ", arr1[i][j]);
            }
            printf("\n");
        }
    }
    printarow(2, cols, arr1);/* 此调用仅打印第 2 行（假设你至少有 2 行） */
    printf("\n");
    printarow(1, cols, arr1);/* 此调用仅打印第 1 行 */
    printf("\n");
}
void printarow(int row, int cols, int arr[8][8])
/* 这是一个可以从程序任何位置调用的函数 */
/* 并且可以根据需要多次调用 */
/* 如果你需要多次执行相同类型的操作，这可以节省 */
/* 重复编写相同代码的时间。你只需要 */
/* 调用该函数即可 */
{
    int j;
    printf("第 %d 行是 ", row);
    for (j = 0;j < cols;j++)
    {
        printf("%d ", arr[row - 1][j]);
    }
}
```

注意，函数中使用的数组名称不必与 `main{}` 中使用的名称相同。在指令 `if(rows>7 || cols>8)` 中，`||` 表示“或”。因此，这里的意思是，如果用户指定的行数超过 7 行或列数超过 8 列，则打印错误信息并停止程序。在本章末尾，列出了 C 语言中常用的算术和逻辑符号。

创建并测试这个程序。该代码假设你至少有 2 行。你可以修改代码，根据需要多次调用 `printarow`。

函数可以向调用者返回一个值。下面的代码演示了这一点。

# 返回结果的函数

```
/* 返回结果的函数 */
/* 找出学校某一年级中分数最高的学生 */
#include <stdio.h>
double getmarks(double pupils[]);
int main()
{
double pupil;
/* 班级分数数组在程序主部分预设 */
double marks[] = { 10.6, 23.7, 67.9, 93.0, 64.2, 33.8 ,57.5 ,82.2 ,50.7 ,45.7 };
/* 调用函数 getmarks。该函数返回最高分，然后存储在 pupil 中 */
pupil = getmarks(marks);
printf("最高分是 = %f", pupil);
return 0;
}
double getmarks(double pupils[])
{
int i;
double highest;
highest = 0;
/* 依次遍历所有学生，存储最高分 */
for (i = 0; i < 6; ++i)
{
if (highest < pupils[i])
highest = pupils[i];
}
return highest; /* 将 highest 的值返回给函数被调用的地方 */
}
```

该函数名为 `getmarks`。它将一个值返回给调用它的地方。在实际程序中，该函数可能会从程序的不同位置被多次调用。这种技术效率很高，并且使程序更易于理解。

## 字符串

C 语言中的字符串与我们之前看过的字符数组类似。主要区别在于字符串末尾有一个 NULL 字符。这只是为了标示字符串的结束位置，因为我们需要执行诸如比较两个字符串或查找字符串长度等操作。为了查找长度，`string.h` 库中为我们提供了一个函数，这要求字符串末尾必须有一个 NULL 字符。因此，如果我们将一个预设字符串定义为一个特定长度的字符数组，我们需要考虑到末尾的 NULL 字符。所以，如果我们的字符串包含“Borrow”，这个词有六个字符，那么我们的字符串数组在定义时就必须有七个字符，以便容纳末尾的 NULL 字符。当我们使用 `printf` 打印字符串时，我们使用 `%s` 来表示它是一个字符串（就像我们使用 `%d` 打印整数或 `%f` 打印浮点数一样）。

下面是一个程序，用于检查字符串长度（`strlen`）、复制到另一个字符串（`strcpy`）、连接两个字符串（`strcat`）以及比较两个字符串的内容（`strcmp`）。

连接两个字符串就是将其中一个字符串附加到另一个字符串的末尾。

```
#define _CRT_SECURE_NO_WARNINGS
#include <stdio.h>
#include <string.h>
/* 演示字符串操作 strlen, strcpy, strcat, strcmp 的程序 */
int main() {
char borrow[7] = { 'b', 'o', 'r', 'r', 'o', 'w','\0' };
char string1[32] = "This is string1";
char string2[16] = "This is string2";
char string3[16];
int  len;
/* 打印字符串的长度 */
len = strlen(string1);
printf("strlen(string1) :  %d\n", len);
len = strlen(string2);
printf("strlen(string2) :  %d\n", len);
len = strlen(string3);
printf("strlen(string3) :  %d\n", len);
/* 将 string1 复制到 string3 */
strcpy(string3, string1);
printf("strcpy( string3, string1) :  %s\n", string3);
len = strlen(string3);
printf("将 string1 复制到 string3 后 strlen(string3) :  %d\n", len);
/* 比较 string1 和 string3（它们应该相同）*/
if (strcmp(string1, string3) == 0)
printf("字符串相同\n");
/* 连接 string1 和 string2 */
strcat(string1, string2);
printf("strcat( string1, string2):   %s\n", string1);
/* 连接后 string1 的总长度 */
len = strlen(string1);
printf("将 string2 连接到 string1 后 strlen(string1) :  %d\n", len);
printf("作为预定义引号字符的字符串: %s\n", borrow);
return 0;
}
```

在 `strlen` 中，函数返回字符串的长度。

在 `strcpy` 中，函数将命令中的第二个字符串复制到第一个字符串。

在 `strcmp` 中，函数比较两个字符串的内容，如果相等则返回 0。

在 `strcat` 中，函数将第二个字符串附加到第一个字符串的末尾。

## 数学函数

在 C 语言中，你可以访问许多数学函数。这里列出的只是其中一部分示例。更全面的列表可以在附录中找到。这里展示的函数在大多数科学计算器中都可以找到。然而，我选择这些函数是为了说明如何在你程序中更复杂的计算中访问这些函数。

下面是一组常见的三角函数：余弦、正弦、正切及其反函数。我们包含了包含这些函数的 `math.h` 库。

```
#define _CRT_SECURE_NO_WARNINGS
#include <stdio.h>
#include <math.h>
/* 常见三角函数的演示 */
int main()
{
#define PI 3.14159265
double angle, radianno, answer;
/* 余弦函数 */
printf("余弦函数:\n ");
printf("请输入角度（度）:\n ");
scanf("%lf", &angle);
printf("你输入的是 %lf\n", angle);
radianno = angle * (2 * PI / 360);
answer = cos(radianno);
printf("cos(%lf) 的值是 %lf\n", angle, answer);
/* 正弦函数 */
printf("正弦函数:\n ");
printf("请输入角度（度）:\n ");
scanf("%lf", &angle);
printf("你输入的是 %lf\n", angle);
radianno = angle * (2 * PI / 360);
answer = sin(radianno);
printf("sin(%lf) 的值是 %lf\n", angle, answer);
/* 正切函数 */
printf("正切函数:\n ");
printf("请输入角度（度）:\n ");
scanf("%lf", &angle);
printf("你输入的是 %lf\n", angle);
radianno = angle * (2 * PI / 360);
answer = tan(radianno);
printf("tan(%lf) 的值是 %lf\n", angle, answer);
return 0;
}
```

下一个程序用于计算反余弦、反正弦和反正切。因此，用户需要输入一个角度的余弦值，程序计算出该角度，反正弦和反正切同理。程序使用的函数是 `arccos`、`arcsin` 和 `arctan`。同样，函数返回的角度值将是弧度。如果你愿意，可以将这个值显示给用户，但请确保在你的 `printf` 函数中打印出“弧度”。这里我们将角度转换为度并告知用户。

# C语言数学函数与结构体示例

## 反三角函数

```c
#define _CRT_SECURE_NO_WARNINGS
#include 
#include 
int main()
{
#define PI 3.14159265
double radianno, answer, arccos, arcsin, arctan;
/* 反余弦函数 */
printf("反余弦函数:\n ");
printf("请输入反余弦值:\n ");
scanf("%lf", &arccos);
printf("你输入的是 %lf\n", arccos);
radianno = acos(arccos);
answer = radianno * (360 / (2 * PI));
printf("arccos(%lf) 的度数结果是 %lf\n", arccos, answer);
/* 反正弦函数 */
printf("反正弦函数:\n ");
printf("请输入反正弦值:\n ");
scanf("%lf", &arcsin);
printf("你输入的是 %lf\n", arcsin);
radianno = asin(arcsin);
answer = radianno * (360 / (2 * PI));
printf("arcsin(%lf) 的度数结果是 %lf\n", arcsin, answer);
/* 反正切函数 */
printf("反正切函数:\n ");
printf("请输入反正切值:\n ");
scanf("%lf", &arctan);
printf("你输入的是 %lf\n", arctan);
radianno = atan(arctan);
answer = radianno * (360 / (2 * PI));
printf("arctan(%lf) 的度数结果是 %lf\n", arctan, answer);
return 0;
}
```

我们使用 `#define PI 3.14159265`。这类似于变量定义，区别在于我们预设了它的值，并且这个值在程序中作为常量使用。

这里的代码要求用户输入一个以度为单位的角度。用于计算角度余弦、正弦和正切的函数分别叫做 `cos`、`sin` 和 `tan`。这些函数期望角度以弧度为单位。在这里，用户可以输入以度为单位的角度，程序会将该值转换为弧度。

下一组函数用于计算一个数的指数（`e` 的该数次幂）、计算一个数的自然对数（`ln` 该数）以及计算一个数以 10 为底的对数（`log` 该数）。

在 C 语言中，自然对数函数是 `log`，以 10 为底的对数是 `log10`。

## 指数与对数函数

```c
#define _CRT_SECURE_NO_WARNINGS
#include 
#include 
/* 演示 exp、log 和 log10 函数的用法 */
int main()
{
double answer, expno, natlog, lb10;
/* 求输入数的指数 */
printf("指数函数：\n ");
printf("请输入数字：\n ");
scanf("%lf", &expno);
printf("您输入的是 %lf\n", expno);
answer = exp(expno);
printf("%lf 的指数是 %lf\n", expno, answer);
/* 求输入数的自然对数 */
printf("自然对数函数：\n ");
printf("请输入数字：\n ");
scanf("%lf", &natlog);
printf("您输入的是 %lf\n", natlog);
answer = log(natlog);
printf("%lf 的自然对数是 %lf\n", natlog, answer);
/* 求输入数以 10 为底的对数 */
printf("以 10 为底的对数函数：\n ");
printf("请输入数字：\n ");
scanf("%lf", &lb10);
printf("您输入的是 %lf\n", lb10);
answer = log10(lb10);
printf("%lf 以 10 为底的对数是 %lf\n", lb10, answer);
}
```

## 幂函数与绝对值

最后一个包含数学函数的程序用于求一个数的幂（您输入该数和想要计算的幂次）、一个数的平方根以及一个数的绝对值。使用幂函数 `pow` 时，可以指定负指数。因此 `x²` 应写为 `pow(x,2)`，`x⁵` 应写为 `pow(x,5)`。类似地，`1/x²`（也可写作 `x^(–2)`）应写为 `pow(x,-2)`。当函数包含系数（`x` 项前的数字）时，有时需要简化。例如，如果有 `3/4x³`，最好将其重写为 `0.75/x³`，这样就不必担心指定单独的数字（此处指 3 和 4）。

```c
#define _CRT_SECURE_NO_WARNINGS
#include 
#include 
/* 演示 pow、sqrt 和 fabs 函数的用法 */
int main()
{
double answer, pownum, power, sqroot, fabsno;
/* 求 x 的 y 次幂 */
printf("幂运算：\n ");
printf("请输入数字：\n ");
scanf("%lf", &pownum);
printf("您输入的是 %lf\n", pownum);
printf("请输入幂次：\n ");
scanf("%lf", &power);
printf("您输入的是 %lf\n", power);
answer = pow(pownum, power);
printf("%lf 的 %lf 次幂是 %lf\n", pownum, power, answer);
/* 求数的平方根 */
printf("平方根：\n ");
printf("请输入数字：\n ");
scanf("%lf", &sqroot);
printf("您输入的是 %lf\n", sqroot);
answer = sqrt(sqroot);
printf("%lf 的平方根是 %lf\n", sqroot, answer);
/* 求数的绝对值 */
printf("绝对值：\n ");
printf("请输入数字：\n ");
scanf("%lf", &fabsno);
printf("您输入的是 %lf\n", fabsno);
answer = fabs(fabsno);
printf("%lf 的绝对值是 %lf\n", fabsno, answer);
}
```

这个程序相当直接。在这四个程序中，测试时，请输入您已知正确答案的数据。再次强调，测试时（当您真正编写代码时）至关重要的是，要极限测试软件，即找出可能超出您预期范围的值并输入。您必须扮演“魔鬼代言人”的角色，从根本上说，要试图让程序失败。当您的软件在实际环境中长期使用时，这种情况迟早会发生，因此您要么预见到它并编写代码来避免（数据审查），要么向用户发出警告。

## 结构体

到目前为止使用的变量都是某种类型的单一命名变量。另一种变量类型是结构体。这是一种内部包含独立变量的变量。想象一个包含某学院学生详细信息的文件，每个学生的详细信息可能包括他们的姓名、学号以及可能的最后一次考试成绩。因此，在纸质文件中，这些信息可能如下所示：

| 学号 | 姓名 | 成绩百分比 |
| :--- | :--- | :--- |
| | | |

因此，文件中每个学生都会有这样一条记录。

下面是一个声明此类结构体的程序。然后它为变量名 `s1` 和 `s2` 分配了该类型的定义。接着为每个结构体赋值，最后将它们打印出来。

```c
/* 结构体示例程序 */
#define _CRT_SECURE_NO_WARNINGS
#include
#include
/* 定义结构体 */
struct Student {
int id;
char name[16];
double percent;
};
int main() {
/* 定义两个 "student" 类型的数据位置 */
struct Student s1, s2;
/* 为 s1 结构体赋值 */
s1.id = 56;
strcpy(s1.name, "Rob Smith");
s1.percent = 67.400000;
/* 打印结构体 s1 */
printf("\n 学号 : %d", s1.id);
printf("\n 姓名 : %s", s1.name);
printf("\n 成绩百分比 : %lf", s1.percent);
/* 为 s2 结构体赋值 */
s2.id = 73;
strcpy(s2.name, "Mary Gallagher");
s2.percent = 93.800000;
/* 打印结构体 s2 */
printf("\n 学号 : %d", s2.id);
printf("\n 姓名 : %s", s2.name);
printf("\n 成绩百分比 : %lf", s2.percent);
return (0);
}
```

这可以扩展，以便我们不必定义单个条目（`s1` 和 `s2`），而是可以在一个定义中定义更多数量。在下面的示例中，我们在数组 `year9` 中定义了五个项目。然后我们将第一个学生条目称为 `year9[0]`，第二个学生条目称为 `year9[1]`，依此类推。请看下面的代码。

## 结构体示例程序（扩展结构体）

```c
/* 结构体示例程序（扩展结构体）*/
#define _CRT_SECURE_NO_WARNINGS
#include
/* 定义结构体 */
struct Student {
int id;
char name[16];
double percent;
};
int main() {
int i;
/* 定义 5 个 "student" 类型的数据位置 */
struct Student year9[5];
for(i=0; i<5; i++)
{
/* 为结构体赋值 */
printf("输入学生学号\n");
scanf("%d",&year9[i].id);
printf("输入学生姓名\n");
scanf("%s",year9[i].name);
printf("输入学生成绩百分比\n");
scanf("%lf",&year9[i].percent);
}
for(i=0; i<5; i++)
{
/* 打印结构体 */
printf("\n 学号 : %d", year9[i].id);
printf("\n 姓名 : %s", year9[i].name);
printf("\n 成绩百分比 : %lf", year9[i].percent);
}
return (0);
}
```

当您设置文件并写入或读取文件时，这种结构体定义至关重要。您将在关于文件使用的章节中看到更多关于结构体的内容。

### 变量的大小

C 语言中有一个有用的函数，可以告诉您机器上变量的大小（以字节为单位）。有时，不同的编译器或软件开发工具对不同结构体的大小定义不同。这个函数叫做`sizeof`。您向它提供想要知道大小的变量类型，它会以字节数形式返回答案。

如果您不知道结构体的大小，也可以将结构体作为参数提供。

一个执行基本操作的程序如下所示。

```c
/* 演示 sizeof 命令用法的程序 */
#include 
#include 
#include 
int main() {
int sizeofint;
unsigned int sizeofunsint;
float sizeoffloat;
double sizeofdouble;
printf("int 的存储大小 : %d \n", sizeof(sizeofint));
printf("unsigned int 的存储大小 : %d \n", sizeof(sizeofunsint));
printf("float 的存储大小 : %d \n", sizeof(sizeoffloat));
printf("double float 的存储大小 : %d \n", sizeof(sizeofdouble));
return(0);
}
```

这将打印出`int`、`unsigned int`、`float`和`double`的大小。

### Goto 命令

在某些情况下，您可能希望跳出正常的代码序列，例如，当您在代码序列中发现错误时。在这种情况下，您可以定义一个标签，并从代码序列中跳转到该标签。

`goto`在编程中并不常用（实际上它被强烈不鼓励使用）。它很容易导致代码混乱且难以维护。但是，如果您想快速退出程序，可以使用它。

如下列代码所示。

```c
#include  /* 演示 goto 语句 */
int main()
{
int i, testvalue;
testvalue = 2;
for (i = 0; i < 10; i++)
{
if (testvalue == 2)
goto error;
}
printf("for 循环正常退出\n");
error:
printf("testvalue 是 %d\n", testvalue);
}
```

因此，这里的代码会跳转到`error`并输出`testvalue`是 2。

### 常用数学与逻辑符号

快速参考：

*   `=` 赋值
*   `==` 等于
*   `!=` 不等于
*   `<` 小于
*   `>` 大于
*   `<=` 小于或等于
*   `>=` 大于或等于
*   `&&` 逻辑与
*   `||` 逻辑或
*   `!` 逻辑非

### 练习

1.  修改你的两数相加程序，使其能读取并相加五个数。使用以下数字集进行测试：
    1.  2, 15, 213, 51, 8
    2.  1234, 2345, 1517, 2, 5205
    3.  –1234, –2345, –1517, –2, –5205
    4.  11994, –10000, –900, –90, –4
2.  修改你的两小数相加程序，使其能相减两个小数。使用以下数字集进行测试：
    1.  12.6, 11.3
    2.  11994, 11993.
3.  修改你的两数相乘程序，使其能相乘三个数。使用以下数字集进行测试：
    1.  8.0, 3.2, 7.6.
    2.  8.0, 2.5, –0.6
    3.  66975, 285, –0.0087
    4.  395434, 454, 0.00003
    5.  395454, –871, 0
4.  在你的两数相除程序中，将其改为读取两个数。将它们相加。然后读取另一个数，并将你的相加总和除以你的第三个数。使用以下数据集进行测试：
    1.  (10+ 35) / .15
    2.  (300030 + 4600) / 1486
    3.  (1610 + 2004) / 2365
5.  现在修改你在问题 4 中的程序，使其读取四个数。将前两个数相加，然后将后两个数相加。用你的第一个总和除以你的第二个总和。使用以下数据进行测试：
    (1610 + 2004) / (2005 + 360)
6.  对于你的 `for` 循环示例，在你的 `for` 循环程序中读取一个整数，并在你的 `for` 指令中将其用作循环的界限。通过向程序提供与你原始 `for` 循环程序相同的数字来测试你的修改。
7.  在你的嵌套 `for` 循环程序中，在你已有的两个循环内再添加一个嵌套的 `for` 循环。让你的新循环运行三次。测试你的修改。
8.  对于你的 `do` 循环程序，更改 `while` 语句，将你的 `do` 循环限制为 `i>10`。（确保你正确设置了 `i` 的初始值。你认为如果初始值是 10 会发生什么？）
9.  编写一个程序来扩展数据数组程序，以便你输入并存储两个独立的数组。然后打印出第一个数组的第一行和第二个数组的第一行。
10. 编写一个类似于从函数返回值的程序。在这种情况下，调用该函数是为了找出一组分数的平均值。在程序的主部分设置一个数组，并用九个值初始化它。调用你的函数来计算这些数字的平均值。你的函数应返回平均值，该值存储在主程序部分，然后打印出来。
11. 使用本章中的数学函数，编写一个程序来查找下图中 AC 的长度：
    ![../images/480762_1_En_1_Chapter/480762_1_En_1_Figa_HTML.png](img/480762_1_En_1_Figa_HTML.png)
12. 与上一个问题类似，查找下图中 YZ 的长度。
    ![../images/480762_1_En_1_Chapter/480762_1_En_1_Figb_HTML.png](img/480762_1_En_1_Figb_HTML.png)
13. 与上一个问题一样，查找下图中 MN 的长度。
    ![../images/480762_1_En_1_Chapter/480762_1_En_1_Figc_HTML.png](img/480762_1_En_1_Figc_HTML.png)
14. 在本章“结构”部分的“扩展结构”程序中，修改该程序，使其不再为两个单独案例输入数据，而是设置一个包含五次迭代的 `for` 循环。在第一次迭代中，为学生 1 输入数据。在第二次迭代中，为学生 2 输入数据，依此类推。然后设置另一个 `for` 循环来打印所有五个学生的数据。