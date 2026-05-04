# 28. C 语言

如果你了解 C++，你几乎就了解了 C 语言。拥有 C 语言经验可以为你的简历增添另一项炫耀资本——它只有一个字符长，所以应该能放得下！C 语言在操作系统和嵌入式系统中很流行，并且有很多用 C 语言编写的库。

C 语言本质上是我们之前在学习类之前所涵盖的内容，但排除了以下内容：

*   SDL/SSDL

*   `cin` 和 `cout`

*   `&` 参数

*   `bool`（改用 `int`）

没有类、异常、重载运算符、模板或命名空间。`struct` 存在，但没有成员函数或 public/private/protected 部分（所有成员都是 public 的）。

还有一些较小的差异，包括：

*   类型转换的写法是：`(int) f`，而不是 `int (f)`。

*   `struct` `S {...};` 确实声明了一个名为 `S` 的 `struct`，但要声明该类型的变量，需要额外加一个关键字：

```
struct S myStruct;
```

cplusplus.com 和 cppreference.com，尽管名字如此，但也是关于 C 语言和 C++ 的优秀资源。



## 编译 C 语言

在 **Visual Studio** 中，你无法选择“C 文件”作为要添加到项目中的内容，但你可以选择 C++ 文件并将其命名为 `<something>.c`。编译器会将其视为 C 文件。照常编译和运行即可。

在 **Unix** 或 **MinGW** 中，将程序命名为 `<something>.c`，并使用 `gcc` 命令进行编译，该命令与 `g++` 类似，但仅适用于 C 文件。^(⁷⁸) 示例代码已将其内置到其 Makefile 中。

示例 28-1 是必不可少的“Hello, world!”。

```
/*
Hello, world! -- again!  This time in C.
from _C++ for Lazy Programmers_
*/
#include 
int main ()
{
printf ("Hello, world!\n");
return 0;
}
示例 28-1
C 语言中的“Hello, world!”
```

需要注意的几点：

*   C 语言中的注释是 `/*like this*/` 而不是 `//like this`。（Visual Studio 允许使用 `//` 注释，但这不符合标准。）

*   包含文件，无论是否属于系统，都以 `.h` 结尾。那些 C++ 从 C 继承而来的文件，去掉了开头的 `c`：是 `stdlib.h` 而不是 `cstdlib`；是 `math.h` 而不是 `cmath`。

*   我们使用 `printf` 进行打印；下一节将详细介绍。

## 输入/输出

所有这些 I/O 函数都在 `stdio.h` 中。

### `printf`

与 `cout >>` 不同，C 语言有函数 `printf`（“print-f”，意为“格式化打印”）。

```
printf ("Ints like %d, strings like %s, and floats like %f -- oh, my!\n",
12, "ROFL", 3.14159);                   /* %d 代表 "decimal" */
```

将输出

```
Ints like 12, strings like ROFL, and floats like 3.141590 -- oh, my!
```

`%` 序列是“格式字符串”（`"Ints like %d..."`）中的占位符，指示每个后续参数的位置。你可以拥有任意数量的参数。最常见的 `%` 序列是 `%d` 用于十进制整数，`%f` 用于定点浮点数，`%s` 用于字符串，即字符数组。`%%` 表示“仅 `%` 字符”。

你可以在其中添加修饰符；例如，`%.2f` 在小数点右侧显示 2 位数字。

### `scanf` 和取地址（`&`）运算符

`scanf`（“scan-f”）替代了 `cin >>`，用法如下：

```
scanf ("%f %s", &myDouble, myCharArray);
```

`&` 表示“取地址”。C 和 C++ 都有这个运算符，但 C 语言一直使用它。`scanf` 需要知道 `myDouble` 的位置才能修改它（下一节将详细介绍）。它不需要 `myCharArray` 的地址，因为 `myCharArray` *本身就是一个地址*。

如果你使用 `scanf` 或本章中的其他一些函数，Visual Studio 会给出警告，提示该函数不安全，就像它对某些 `cstring` 函数所做的那样（参见第 14 章）。示例 28-2 展示了一种禁用该警告的方法（如果你愿意的话）。

```
/*
Program to test C's major standard I/O functions
-- from _C++ for Lazy Programmers_
*/
#include 
/*Disable a warning about scanf, etc., in Visual Studio */
#ifdef _MSC_VER
#pragma warning (disable:4996)
#endif
int main ()
{
float number;           /* number we'll read in and print out  */
int   age;              /* your age                            */
enum {MAXSTR = 80};     /* array size                          */
char  name [MAXSTR];    /* your name                           */
/* A printf showing float, and use of % sign               */
printf ("%3.2f%% of statistics are made up on the spot!\n\n",
98.23567894);
/* printfs using decimal, hex, and char array              */
/* %02d means pad number to a width of 2 with leading 0's  */
printf ("%d is 0x%x in hexadecimal.\n\n", 16, 16);
printf ("\"%s\" is a $%d.%02d word.\n\n", "hexadecimal",
5, 0);
/* Scanf needs & for the variables it sets */
printf ("Enter a floating-point number:  ");
scanf ("%f", &number);
printf ("%g is %f in fixed notation and %e in scientific.\n",
number, number, number);
printf ("...in scientific with a precision of 2:  %.2e.\n\n",
number);
/* ...except arrays, since they're already addresses       */
printf ("Enter your name and age:  ");
scanf ("%s %d", name, &age);
printf ("%s is %d years old!\n\n", name, age);
return 0;
}
示例 28-2
printf 和 scanf
```

输出可能如下所示：

```
98.24% of statistics are made up on the spot!
16 is 0x10 in hexadecimal.
"hexadecimal" is a $5.00 word.
Enter a floating-point number: 2
2 is 2.000000 in fixed notation and 2.000000e+000 in scientific.
Here it is in scientific with a precision of 2: 2.00e+000.
Enter your name and age: Linus 7
Linus is 7 years old!
```

表 28-1 给出了 `printf` 和 `scanf` 的部分格式代码列表。

表 28-1

`printf` 和 `scanf` 的格式代码

| % 序列 | 含义 |
| --- | --- |
| `%d` | 十进制格式的整数 |
| `%o` | 无符号八进制整数 |
| `%x/%X` | 无符号十六进制整数。十六进制数 1f 将显示为 `0x1f/0X1F` |
| `%c` | 字符 |
| `%s` | 字符数组 |
| `%f` | 定点浮点数 |
| `%e/%E` | 科学记数法浮点数。如果使用 `%E`，则 `E` 将大写 |
| `%g/%G` | 类似于 %f 或 %e，取输出较短者。如果使用 `%G`，则 `E`（如果有）将大写 |
| `%p` | 指针 |
| `%%` | `%` 字符本身 |

### `fprintf` 和 `fscanf`；`fopen` 和 `fclose`

C 语言中的文件 I/O 使用 `printf` 和 `scanf` 的变体。考虑以下代码：

```
FILE* file = fopen ("newfile.txt", "w");            /* 打开文件 */
fprintf (file, "Avogadro's number is %.4e.\n", 6.023e+023);
fclose  (file);                                     /* 关闭文件  */
```

要打开文件进行写入，我们调用 `fopen`（“f-open”），为其提供文件名和 `"w"`，表示“写入”（到输出文件）。文件信息存储在类型为 `FILE*` 的指针中。

关闭文件只需将文件指针发送给 `fclose`，如上所示。

在两者之间，通过将 `file` 作为第一个参数添加，将你的 `printf` 调整为 `fprintf`。

如果你想读取而不是写入，请使用 `"r"`（表示“读取”）打开文件，并类似地调整 `scanf`：

```
file = fopen ("newfile.txt", "r");
fscanf (file, "%s %s %s %e", word1, word2, word3, &number);
fclose (file);
```

如果成功，`fscanf` 和 `scanf` 返回你提供的参数数量。如果数量不同，则说明出了问题。很可能你到达了文件末尾。可以像这样进行测试：

```
while (1)                            /* 当条件为真时 */
{
if (fscanf (file, "%d", number) != 1) break;
...
}
```

示例 28-3 说明了这些函数的用法。

```
/*
Program to test C's major standard file I/O functions
-- from _C++ for Lazy Programmers_
*/
#include 
/*Disable a warning about fopen, etc., in Visual Studio */
#ifdef _MSC_VER
#pragma warning (disable:4996)
#endif
int main ()
{
FILE* file;             /* a file to write to or read from     */
float number;           /* number we'll read in and print out  */
enum { MAXSTR = 80 };   /* array size                          */
char junk [MAXSTR];     /* a char array for reading in (and thus
discarding) a word            */
/* printing to file. The number gets 4 digits of precision */
file = fopen ("newfile.txt", "w");
printf  (      "Avogadro's number is %.4e.\n", 6.023e+023);
fprintf (file, "Avogadro's number is %.4e.\n", 6.023e+023);
fclose  (file);
/* reading from a file                                     */
file = fopen ("newfile.txt", "r");
fscanf (file, "%s %s %s %e", junk, junk, junk, &number);
/* Read in 3 words, then the number we want */
fclose (file);
printf ("Looks like Avogadro's number is still %.4e.\n", number);
return 0;
}
示例 28-3
fprintf, fscanf, fopen, 和 fclose
```

该文件将包含 `Avogadro's number is 6.0230e+023.`，屏幕上的输出将是

```
Avogadro's number is 6.0230e+023.
Looks like Avogadro's number is still 6.0230e+023.
```



### `sprintf` 与 `sscanf`；`fputs` 与 `fgets`

更多 I/O 函数

*   **sscanf**（“s-scan-f”）从字符数组中读取数据。如果 `myCharArray` 是 `"2.3 kg"`，我们可以这样写：

    ```
    sscanf (myCharArray, "%f %s", &myDouble, myWord);
    /* myDouble 得到 2.3，myWord 得到 "kg" */
    ```

    在 C++ 中，我们会这样写：

    ```
    sstream myStringStream (myCharArray);
    myStringStream >> myDouble >> myWord;
    ```

*   **sprintf** 向字符数组打印内容：

    ```
    sprintf (myCharArray, "%s %f", name, number);
    ```

    在 C++ 中，我们会这样写：

    ```
    sstream myStringStream;
    myStringStream << name << number;
    string myString = myStringStream.str();
    ```

*   **fputs** 与 **fgets**。`fputs (myCharArray, file);` 将给定的 `char` 数组打印到文件中。`fgets (myCharArray, max, file);` 从 `file` 中获取一行输入，最多不超过 `max` 个字符（包括 `'\0'`），并将其存储在 `myCharArray` 中。

如果你想使用键盘和显示器而不是文件，可以这样做：`fputs (myCharArray,` **stdin**`);` 和 `fgets (myCharArray, max,` **stdout**`);`。

示例 28-4 演示了这些函数的用法。

```
/*
测试 sprintf, sscanf, fgets, fputs 的程序
-- 摘自《C++ 给懒惰程序员》
*/
#include 
/* 在 Visual Studio 中禁用关于 scanf 等的警告 */
#ifdef _MSC_VER
#pragma warning (disable:4996)
#endif
int main ()
{
while (1)                  /* 永远循环，直到遇到 break... */
{
enum {MAXLINE=256};    /* 行的数组大小        */
char line [MAXLINE];   /* 一行文本             */
enum {MAXSTR = 80};    /* 单词的数组大小        */
char word [MAXSTR];    /* 你的单词                  */
int  number;           /* 要读取的数字        */
/* 使用 fgets 获取整行；遇到 EOF 则退出        */
printf("输入一行，包含一个单词和一个数字，输入 EOF 退出: ");
if (! fgets  (line, MAXSTR, stdin)) break;
/* 使用 fputs 重复显示该行                            */
printf("你输入了:  ");
fputs (line, stdout);
/* 使用字符数组作为两个参数的来源          */
if (sscanf (line, "%s %i", word, &number) != 2)
fputs ("那不是单词和数字的组合！\n", stdout);
else
{
/* 使用 sprintf 和 puts 打印                  */
sprintf(line, "名称是 %s，数字是 %i。\n",
word, number);
fputs  (line, stdout);
/*
如果这不是新函数的演示，我会这样写：
printf ("名称是 %s，数字是 %f。\n",
name, number);
*/
}
fputs ("\n", stdout);  /* 添加空行以分隔 */
}
fputs ("\n\n 再见！\n", stdout);
return 0;
}
示例 28-4
一个使用 sprintf, sscanf, puts 和 gets 的程序
```

示例输出：

```
输入一行，包含一个单词和一个数字，输入 EOF 退出:
你输入了:  Mila 18
名称是 Mila，数字是 18。
输入一行，包含一个单词和一个数字，输入 EOF 退出:
你输入了:  Catch 22
名称是 Catch，数字是 22。
输入一行，包含一个单词和一个数字，输入 EOF 退出:
再见！
```

### 总结

在表 28-2 中，如果我没有给出函数返回值的含义，那是因为对于该函数我们很少关心。对于 `fgets`、`fopen` 以及 `scanf` 系列函数，我们则需要关心。

表 28-2

C 语言中常见的 `stdio` 函数

| printf 及其变体 |
| --- |
| `int` `printf` `(const char* formatString,``...);` | 根据 `formatString` 的指定，将 `formatString` 之后的参数打印到屏幕 |
| `int` `fprintf` `(FILE* file,``const char* formatString, ...);` | 与 `printf` 相同，但打印到 `file` |
| `int` `sprintf` `(const char* str,``const char* formatString, ...);` | 与 `printf` 相同，但打印到 `str` |
| **scanf 及其变体** |
| `int` `scanf` `(const char* formatString,``...);` | 根据 `formatString` 的指定，读取 `formatString` 之后的参数。如果在读取任何参数之前遇到 `EOF`，则返回 `EOF`；否则返回成功读取的参数数量 |
| `int` `fscanf` `(FILE* file,``const char* formatString, ...);` | 与 `scanf` 相同，但从 `file` 读取 |
| `int` `sscanf` `(const char* str,``const char* formatString, ...);` | 与 `scanf` 相同，但从 `str` 读取 |
| **打开/关闭文件** |
| `FILE*` `fopen` `(const char* filename,``const char* fileMode);` | 打开由 `filename` 指定的文件，并返回指向该文件的指针。最常见的 `fileMode` 有 `"r"`（读取）、`"w"`（写入）和 `"a"`（追加） |
| `int` `fclose` `(FILE* file);` | 关闭文件 |
| **读取/写入字符串** |
| `int` `fputs` `(const char* str,``FILE* file);` | 将 `str` 打印到 `file` |
| `char*` `fgets` `(char* str, int max,``FILE* file);` | 从 `file` 读取 `str`，最多读取 `max-1` 个字符（因此 `str` 的大小应为 `max` 或更大）。失败时返回 `NULL`。 |

### 防错指南

*   **`scanf` 因缺少 `&` 而失败：**

```
scanf ("%f %s",  myDouble, myCharArray);
```

应该写成

```
scanf ("%f %s", &myDouble, myCharArray);
```

很容易忘记写 `&`，而编译器可能不会警告你。

## 使用 `*` 进行参数传递

C 语言没有 `&` 参数，但与 C++ 类似，它认为其他参数在函数调用后保持不变。哦，糟了。

```
void swap (int arg1, int arg2)
{
int temp = arg1; arg1 = arg2; arg2 = temp;
}
int main ()
{
int x, y;
...
swap (x, y);  /* x, y 不会被改变 */
...
}
```

相反，C 语言期望程序员发送参数的*地址*：

```
int main ()
{
int x, y;
...
swap ( & x, &y); /* 发送的是 x 和 y 的地址，而不是 x 和 y */
...
}
```

该函数接收该地址，并使用 `*` 来引用它指向的内容，而该内容*可以*被修改。

```
void swap (int* arg1, int* arg2)
{
int temp = *arg1; *arg1 = *arg2; *arg2 = temp;
}
```

它起作用了！但这很笨拙，并且引入了一个令人抓狂的常见错误：忘记写 `*`。

示例 28-5 使用了这种方法（并且没有忘记写 `*`）。

```
/*
对某些字符串进行统计的程序
-- 摘自《C++ 给懒惰程序员》
*/
#include   /*用于 printf, scanf*/
#include  /*用于 strlen       */
/* 在 Visual Studio 中禁用关于 scanf 等的警告 */
#ifdef _MSC_VER
#pragma warning (disable:4996)
#endif
void updateLineStats (char line[], unsigned int* length,
float* averageLineLength);
int main ()
{
printf ("输入一行，我会回复。");
printf ("输入文件结束符以结束。\n");
while (1)   /* 永远循环（或直到遇到 break）... */
{
enum { MAXSTRING = 256 };      /* 最大行长度    */
char line [MAXSTRING];         /* 该行           */
int  length;                   /* 当前长度       */
float averageLineLength;
/* 获取输入行 */
if (!fgets (line, MAXSTRING, stdin)) break;
/*进行统计。我们使用 & 发送地址，而不是变量*/
updateLineStats (line, &length, &averageLineLength);
/* 给出结果  */
printf ("该行的长度，");
printf ("以及到目前为止的平均值: %d, %.2f。\n",
length, averageLineLength);
}
return 0;
}
void updateLineStats (char line[], unsigned int* length,
float* averageLineLength)
{
static int totalLinesLength = 0;    /* 必须记住这些 */
static int linesSoFar = 0;          /*  以便下次使用        */
*length = (unsigned int) (strlen (line));
/*length 是一个指针，因此*/
/*  *length 就是长度*/
/* fgets 包含了末尾的 \n，但我不计算它：      */
--(*length);
++linesSoFar;
totalLinesLength += *length;
*averageLineLength = /* averageLineLength 也需要它的 * */
totalLinesLength / ((float) linesSoFar);
}
示例 28-5
在 C 语言中使用带 * 的参数传递的程序
```

输出：

```
输入一行，我会回复。输入文件结束符以结束。
alpha
该行的长度，以及到目前为止的平均值: 5, 5.00。
bet
该行的长度，以及到目前为止的平均值: 3, 4.00。
soup
该行的长度，以及到目前为止的平均值: 4, 4.00。
```



### 反调试

*   **“<variable> 的间接级别不同”或“无法从 <type> 转换为 <type>∗”或“未进行类型转换就将整数用作指针”。** 报错方式有很多种，但归根结底，问题在于很难记住在函数调用中加上 `&`，更别提在使用传入的变量时，*每次！* 都要记得加上 `*`。我从未找到过解决办法。至少你知道这很可能是出错的罪魁祸首；而且编译器似乎很擅长给我们发出警告。

## 动态内存

忘掉 `new`、`new []`、`delete` 和 `delete []` 吧：C 语言的动态内存更简单，尽管看起来更丑：

```
#include                 /* 用于 malloc, free          */
...
* myArray = malloc (myArraySize * sizeof ());
/* 分配一个包含 myArraySize 个元素的  数组 */
...使用该数组...
free (myArray);                    /* 释放内存                    */
```

没有析构函数来帮你记住释放内存——你得全靠自己。

示例 28-6 将之前使用动态内存的程序示例 14-3 改编成了 C 语言。

```
/*
生成随机数字密码的程序
-- 摘自《C++ 懒人编程指南》
*/
#include 
#include  /* 用于 srand, rand, malloc, free */
#include    /* 用于 time                      */
/* 禁用 Visual Studio 中关于 scanf 等的警告 */
#ifdef _MSC_VER
#pragma warning (disable:4996)
#endif
int main ()
{
srand ((unsigned int) time(NULL));/* 启动随机数生成器 */
/* 使用 NULL，而非 nullptr        */
int codeLength;                   /* 获取密码长度          */
printf ("我将生成你的秘密密码。"
"密码长度应为多少？ ");
scanf ("%d", &codeLength);
/* 分配数组         */
int* passcode = malloc(codeLength * sizeof(int));
for (int i = 0; i < codeLength; ++i)/* 生成密码      */
passcode[i] = rand () % 10;     /* 每个元素都是一个数字  */
printf ("密码如下：\n");           /* 打印密码         */
for (int i = 0; i < codeLength; ++i)
printf ("%d", passcode[i]);
printf("\n");
printf("不过我想它已经不再是秘密了！\n");
free (passcode);                    /* 释放数组       */
return 0;
}
示例 28-6
一个使用动态内存的 C 语言程序
```

### 练习

用 C 语言完成第 13 章和第 14 章中的练习，排除那些使用 SSDL 的练习。

脚注 1   2

