# 5. 异常处理

在讨论计算机程序为何失败时，许多人会区分用户错误和开发者/程序员错误（即 bug）。但在我看来，这种区分并不明确。例如，假设一个程序要求用户在输入字段中输入日期，有人输入了一个负数作为月份中的天数，然后程序崩溃了。用户确实犯了错误，但程序本应能够识别并处理此类输入错误。界限究竟在哪里？

显然，开发者不可能编写出能应对所有可能情况的代码。首先，甚至无法预见所有可能发生的事情。此外，处理极不可能发生的事件很可能会将程序速度拖慢到无法接受的程度。

总而言之，每个开发者都必须在健壮性和性能之间做出权衡。一个好的策略是专注于健壮性、简洁性、清晰度等方面，对程序执行进行性能分析（即测量程序在哪些地方花费了执行时间），并优化最关键的部分。通常，由于我们人类（假设你是我们中的一员！）在许多方面比计算机慢，你可以对用户输入进行充分的检查。

话虽如此，如果你足够细心，你也可以花费 CPU 时间来处理那些你认为很少或永远不会发生的情况。例如，在 `switch` 语句的 `default` 子句中做一些有意义的事情，而不是写下注释 `/* 这绝不应该发生 */`，这绝不会影响程序性能，并且可以为你节省大量追踪棘手 bug 的时间。

比用户错误与程序员错误更有用的错误类型区分，是可恢复错误与不可恢复错误。其中，不可恢复错误实际上除了真正的不可恢复错误外，还包括那些你认为恢复所需的工作量和/或增加的复杂性过高的错误。无论如何，在运行时发生的、介于用户错误和 bug 之间的灰色地带错误被称为异常。这些是预计不会经常发生（或根本不会发生）的错误。异常的好例子包括访问文件时的写入错误或内存分配失败（两者都可能是不可恢复的），但也包括打开文件失败或除以零（两者都可能是可恢复的）。

在 Java 中，异常是对象，并且其处理机制已直接内置于语言中。在 C 语言中，正如你将看到的，你可以使用 `assert` 机制来构建自己的异常处理。这正是本章要讨论的内容。

让我们先看看与异常相关的基本操作：

*   **抛出**异常。也就是说，你可以导致异常发生，或者更准确地说，你可以调用一个与异常关联的处理函数。这可能仅仅意味着向用户提供一些信息并优雅地终止程序。
*   **捕获**异常。如果你认为某个操作或函数可能导致特定异常，你可以决定捕获该异常并显式处理它，而不是忽略它并任其发展。为此，你需要标识一个或多个你想要尝试的语句。
*   **尝试**执行。也就是说，在不允许操作系统处理异常的情况下执行它们（如果异常发生的话）。例如，如果你认为磁盘访问可能失败，你可以尝试它，捕获异常，并处理这种情况，而不是简单地让操作失败。

还有其他操作，但抛出、尝试和捕获是最重要的。在本章的剩余部分，你将学习如何在 C 语言中实现它们。

## 长跳转

如果你已经了解标准 C 函数 `setjmp()` 和 `longjmp()` 的工作原理，可以随意跳过这一小节。我在这里描述它们是因为许多程序员可能不熟悉它们。

Kernighan 和 Ritchie 所著的《C 程序设计语言》一书中指出：

> “<setjmp.h> 中的声明提供了一种避免常规函数调用和返回序列的方法，通常用于允许从深层嵌套的函数调用中立即返回。”

该机制的工作原理如下：在你的代码中的某处，执行以下操作：

```
jmp_buf env;
int retval = setjmp(env)
```

函数和 `jmp_buf` 类型都在 `setjmp.h` 中定义。

有趣且容易引起混淆的一点是，`setjmp()` 会以两种不同的方式返回！第一次是像上面那样直接调用它时，第二次是当你执行以下操作时：

```
int val = a_non_zero_number;
longjmp(env, val);
```

是的，你没理解错：你调用了 `longjmp()`，程序会从 `setjmp()` 最初调用之后的位置恢复执行。但是，当直接调用时 `setjmp()` 总是返回 `0`，而当它因你使用相同的 `env` 执行 `longjmp()` 而返回时，它会返回 `val` 的值。这让你能够清晰地区分这两种返回：

```
jmp_buf env;
if (setjmp(env) == 0) {
// setjmp() 第一次返回时到达这里
}
else if (setjmp(env) == 1) {
// 如果你执行 longjmp(env, 1)，setjmp() 会返回并到达这里
}
else {
// 如果你执行 longjmp(env, n) 且 n 大于 1，setjmp() 会返回并到达这里
}
```

显然，除了在不同的地方用不同的值执行 `longjmp()` 之外，你还可以设置多个跳转环境。

在本章后面，你将看到如何使用 `setjmp()`/`longjmp()` 机制来捕获异常。

## 抛出

让我们从一个抛出异常的简单示例开始。清单 5-1 展示了一个实现此功能的小程序。

```
1\. /* Try_catch: main.c
2\.  *
3\.  * Copyright (c) 2016 by Giulio Zambon.  All rights reserved.
4\.  *
5\.  */
6\. #include 
7\. #include 
8\. #include "exception.h"
9.
10\. int main(void) {
11\.   for (int k = 0; k < 20; k++) {
12\.     switch(k) {
13\.       case 0:
14\.       case 1 … 9:
15\.         printf(" %d", k);
16\.         break;
17\.       default:
18\.         THROW("Invalid number");
19\.         break;
20\.       }
21\.     }
22\.   printf("\n");
23\.   return EXIT_SUCCESS;
24\.   }
清单 5-1.
一个抛出异常的程序
```

如你所见，该程序由一个包含 `switch` 语句的循环组成。循环的控制变量 `k` 从 0 到 19，但 `switch` 只处理 0 到 9。当 `k` 达到 10 时，`switch` 的 `default` 分支抛出一个异常。

这个程序没什么特别的意义，但它用于演示如何抛出异常。程序的输出如下所示：

```
Uncaught exception "Invalid number" thrown from ../src/main.c:18 0 1 2 3 4 5 6 7 8 9
```

异常文本出现在数字列表之前，因为它被发送到了 `stderr`，而 `stderr` 的优先级高于 `stdout`。`THROW` 是在 `exception.h` 中定义的宏，如下所示：

```
#define THROW(e) exception_throw(e, __FILE__, __LINE__)
```

函数 `exception_throw()` 将异常打印到 `stderr` 并中止程序。话虽如此，正如你稍后将看到的，它还能做更多的事情。



## Try 和 Catch

未捕获异常所产生的错误信息是用户不喜欢的消息类型。虽然它不包含十六进制数字且使用纯英文，但它有两个问题：首先，信息量不足；其次，它会中止程序，而这可能并非必要。也就是说，抛出异常仅适用于不可恢复的错误。

让我们捕获异常并以更优雅的方式报告问题。为此，你需要修改程序，如代码清单 5-2 所示。

```
1\. /* Try_catch: main.c
2\.  *
3\.  * Copyright (c) 2016 by Giulio Zambon.  All rights reserved.
4\.  *
5\.  */
6\. #include 
7\. #include 
8\. #include "exception.h"
9.
10\. int main(void) {
11\.   char *default_exception = "Invalid number";
12\.   for (int k = 0; k < 20; k++) {
13\.     TRY
14\.       switch(k) {
15\.         case 0:
16\.         case 1 ... 9:
17\.           printf(" %d", k);
18\.           break;
19\.         default:
20\.           THROW(default_exception);
21\.           break;
22\.         }
23\.     CATCH(default_exception);
24\.       fprintf(stderr, "%s: switched on %d while 0 to 9 are foreseen\n",
25\.           default_exception,k);
26\.     TRY_DONE;
27\.     }
28\.   printf("\n");
29\.   return EXIT_SUCCESS;
30\.   }
代码清单 5-2.
一个捕获异常的程序
```

唯一的变化已用粗体标出。第 11 行将异常文本存储到一个变量中。这让你可以在 `THROW`（第 20 行）、`CATCH`（第 23 行）以及显示错误信息时（第 24 和 25 行）引用它，而无需重新输入异常文本。第 13、23 和 26 行是 `exception.h` 中定义的三个宏，它们让你能够处理默认异常而不会导致程序中止。这次，程序的输出更长，因为执行没有被中止。因此，`for` 循环得以完成：

```
0 1 2 3 4 5 6 7 8 9
Invalid number: switched on 10 while only 0 to 9 are foreseen
Invalid number: switched on 11 while only 0 to 9 are foreseen
Invalid number: switched on 12 while only 0 to 9 are foreseen
Invalid number: switched on 13 while only 0 to 9 are foreseen
Invalid number: switched on 14 while only 0 to 9 are foreseen
Invalid number: switched on 15 while only 0 to 9 are foreseen
Invalid number: switched on 16 while only 0 to 9 are foreseen
Invalid number: switched on 17 while only 0 to 9 are foreseen
Invalid number: switched on 18 while only 0 to 9 are foreseen
Invalid number: switched on 19 while only 0 to 9 are foreseen
```

代码清单 5-3 展示了 `exception.h`。

```
1\. /* exception.h
2\.  *
3\.  * Copyright (c) 2016 by Giulio Zambon.  All rights reserved.
4\.  */
5\. #ifndef EXCEPTION
6\. #define EXCEPTION
7\. #include 
8.
9\. #define EXCEPTION_STATUS_INITIAL  0
10\. #define EXCEPTION_STATUS_THROWN   1
11\. #define EXCEPTION_STATUS_HANDLED  2
12.
13\. typedef struct Exception Exception;
14\. struct Exception {
15\.   char      *name;
16\.   jmp_buf    env;
17\.   char      *file;
18\.   int        line;
19\.   Exception *prev;
20\.   };
21.
22\. #define THROW(e) exception_throw(e, __FILE__, __LINE__)
23.
24\. #define TRY {                                                            \
25\.     volatile int exception_status;                                       \
26\.     Exception exception;                                                 \
27\.     exception.prev = exception_stack;                                    \
28\.     exception_stack = &exception;                                        \
29\.     exception_status = setjmp(exception.env);                            \
30\.     if (exception_status == EXCEPTION_STATUS_INITIAL) {
31.
32\. #define CATCH(e)                                                         \
33\.     if (exception_status == EXCEPTION_STATUS_INITIAL)                    \
34\.         exception_stack = exception_stack->prev;                         \
35\.     }                                                                    \
36\.     else if (exception.name == (e)) {                                    \
37\.       exception_status = EXCEPTION_STATUS_HANDLED;
38.
39\. #define TRY_DONE                                                         \
40\.     if (exception_status == EXCEPTION_STATUS_INITIAL)                    \
41\.         exception_stack = exception_stack->prev;                         \
42\.     }                                                                    \
43\.     if (exception_status == EXCEPTION_STATUS_THROWN)                     \
44\.         exception_throw(exception.name, exception.file, exception.line); \
45\.     }
46.
47\. extern Exception *exception_stack;
48.
49\. void exception_throw(char *e, char *file, int line);
50.
51\. #endif
代码清单 5-3.
exception.h
```

它看起来相当复杂（嗯，实际上确实如此！），但随着你阅读本章，它会变得清晰。

异常通过一个 `Exception` 结构体（第 15 至 19 行）来表示。`name` 组件用于存储异常的文本（例如 `"Invalid number"`）；你使用 `env` 来设置并执行一个实现异常抛出的长跳转；`file` 和 `line` 存储抛出异常时的源文件名和行号；`prev` 则链接到当前异常之前抛出的异常。

当你执行宏 `TRY` 时，你定义了变量 `exception_status` 来跟踪异常相关的情况（代码清单 5-3 的第 25 行）。它会被自动初始化为 0，对应 `EXCEPTION_STATUS_INITIAL`（第 9 行）。当你使用 `CATCH()` 捕获异常时（第 36 和 37 行），异常状态会变为 `EXCEPTION_STATUS_HANDLED`。最后，状态 `EXCEPTION_STATUS_THROWN` 表示异常已发生，并确保当你 `CATCH()` 它时，会执行代码清单 5-3 第 36 行的 `else` 分支。

代码清单 5-4 展示了 `exception.c`。



```
1\. /* exception.c
2\.  *
3\.  * 版权所有 (c) 2016 Giulio Zambon。保留所有权利。
4\.  */
5\. #include 
6\. #include 
7\. #include "exception.h"
8.
9\. Exception *exception_stack = NULL;
10.
11\. void exception_throw(char *e_name, char *file, int line) {
12\.   Exception *p = exception_stack;
13\.   if (p == NULL) { // 无栈 -> 无 TRY -> 异常未被捕获
14\.     fprintf(stderr, "未捕获的异常 ");
15\.     if (e_name) fprintf(stderr, "\"%s\"", e_name);
16\.     else fprintf(stderr, "%p", e_name);
17\.     if (file) {
18\.       fprintf(stderr, " 从 %s 抛出", file);
19\.       if (line) fprintf(stderr, ":%d", line);
20\.       }
21\.     fflush(stderr);
22\.     abort();
23\.     }
24\.   p->name = e_name; // 栈存在 -> 跳转以捕获异常
25\.   p->file = file;
26\.   p->line = line;
27\.   exception_stack = exception_stack->prev;
28\.   longjmp(p->env, EXCEPTION_STATUS_THROWN);
29\.   }
清单 5-4.
exception.c
```

要了解后续情况，请查看清单 5-5，它展示了清单 5-2 的程序，但其中的宏已被展开。通过以下命令，你可以让编译器在 C 源代码经过预处理器处理后列出其内容：

```
gcc -E -nostdinc main.c > main_after_pp.txt
```

但我编辑了输出文件，根据宏展开情况调整了缩进。为了方便起见，我还将宏重新输入到它们原始位置，添加了与清单 5-2 匹配的行号，并用字母标记了宏展开的行。

```
10\. int main(void) {
11\.   char *default_exception = "无效数字";
12\.   for (int k = 0; k < 11; k++) {
13\. TRY
a         {
b         volatile int exception_status;
c         Exception exception;
d         exception.prev = exception_stack;
e         exception_stack = &exception;
f         exception_status = setjmp(exception.env);
g         if (exception_status == EXCEPTION_STATUS_INITIAL) {
14\.         switch (k) {
15\.           case 0: case 1: case 2: case 3: case 4:
16\.           case 5: case 6: case 7: case 8: case 9:
17\.             printf("%d", k);
18\.             break;
19\.           default:
20\. THROW(default_exception)
a             exception_throw(default_exception, __FILE__, __LINE__);
21\.           }
22\. CATCH(default_exception)
a         }
b       else if (exception.name == default_exception) {
c         exception_status = 2;;
24\.         fprintf(stderr, "%s: 在 %d 上切换，但只预见了 0 到 9\n",
25\.             default_exception, k);
26\.     TRY_DONE;
a         if (exception_status == 0) exception_stack = exception_stack->prev;
b         }
c       if (exception_status == 1) exception_throw(exception.name,
d           exception.file, exception.line);
e       };
27\.     }
28\.   printf("\n");
29\.   return EXIT_SUCCESS;
30\.   }
清单 5-5.
一个捕获异常的程序（宏已展开）
```

为了限制在 `exception.h` 宏中定义的所有变量的作用域，`TRY` 以一个左花括号开始（第 13a 行），而 `TRY_DONE` 以对应的右花括号结束（第 26e 行）。

顺便提一下，第 26e 行末尾的分号是因为第 26 行以一个不必要的分号结束。但是，让 C 代码行不以分号结尾看起来很奇怪，而且这个多余的分号没有负面影响。同样的考虑也适用于第 23d 行出现的第二个分号。你可以从 `exception.h`（清单 5-3）的第 37 行中删除分号，但那一行看起来会很奇怪。

`TRY` 内的第一个操作是定义变量 `exception_status`（第 13b 行）。它必须是 `volatile` 类型，因为由长跳转引起的上下文切换可能会导致对非 volatile 变量的更改丢失。

`TRY` 内的第二个操作是定义类型为 `Exception` 的变量 `exception`（第 13c 行）。

全局变量 `exception_stack` 在 `exception()` 中定义并初始化为 `NULL`（`exception.c` 的第 9 行），并在 `exception.h` 的第 47 行导出。它是一个指向 `Exception` 类型变量的指针。展开后的 main 函数的第 13d 和 13e 行实现了将新异常（即第 13d 行定义的异常）压入 `exception_stack` 的操作。也就是说，在将 `exception_stack` 设置为新异常的地址之前，`exception_stack` 的值被保存在新异常的 `prev` 组件中。

此时，`prev` 是新异常中唯一非 `NULL` 的组件。

在第 13f 行，新异常的 `env` 组件由 `setjmp()` 设置，同时 `exception_status` 被设置为 `setjmp()` 的返回值。当直接调用 `setjmp()` 时，该返回值始终为 `0`。因此，第 13g 行的 `if` 语句成功（因为在 `exception.h` 的第 30 行，`exception_status` 与 `EXCEPTION_STATUS_INITIAL` 进行比较，后者在 `exception.h` 的第 9 行被设置为 `0`），并执行从第 14 行开始的 `switch` 语句。

由于第 12 行的 `for` 循环从 `k` 设置为 `0` 开始，`switch` 找到了匹配的 `case`，并且没有执行其 `default`。因此，第 20 行的 `THROW()` 不会被执行，第 23a 行的 `if` 成功，新异常通过以下方式从 `exception stack` 中弹出：

```
exception_stack = exception_stack->prev;
```

在这个例子中，这意味着 `exception_stack` 恢复为其原始值 `NULL`。

请注意，第 23b 行的右花括号关闭了从第 13g 行开始的块语句。由于第 13g 行的 `if` 成功，第 23c 行开头的 `else` 之后的内容被跳过，执行继续到第 23c 行。

第 23c 行的 `if` 失败，因为如你所见，`exception_status` 仍然保持其初始值 `0`。这意味着 `for` 循环的第一次迭代在第 27 行完成，执行在 `k` 设置为 `1` 的情况下从第 13 行恢复。

对于 `k = 0` 发生的情况，对于 `k` 直到并包括 `9` 的所有后续值都会重复。当 `k` 变为 `10` 时，`switch` 执行其 `default`，并在第 20a 行调用 `exception_throw()`，其第一个参数为 `"Invalid number"`（由 `default_exception` 指向的字符串）。

此时，`exception_stack` 与循环的前九次迭代一样，指向在 `TRY` 宏内的第 13c 行创建的新异常。在异常结构中，只有两个组件被设置：`prev`（在第 13d 行设置为 `NULL`）和 `env`（由第 13f 行的 `setjmp()` 设置）。

如果你查看清单 5-4，你会看到第 13 行的 `if` 失败，因为 `p`（等同于 `exception_stack`）不是 `NULL`，因为它指向新异常。因此，`exception_throw()` 在返回之前所做的全部工作是：

```
24\.   p->name = e_name;
25\.   p->file = file;
26\.   p->line = line;
27\.   exception_stack = exception_stack->prev;
28\.   longjmp(p->env, EXCEPTION_STATUS_THROWN);
```

在第 24 行，它将异常名称的地址（即存储在 `main` 第 11 行的 `default_exception` 中并作为第一个参数传递给 `exception_throw()` 的相同值）保存到异常结构中（如你所知，该结构位于异常栈的顶部）。在第 25 和 26 行，它保存了抛出异常的文件名和行号。

在第 27 行，它将异常从栈顶移除。这是为了避免多次处理同一个异常所必需的。

最后，在第 28 行，`exception_throw()` 为存储在异常中的 `jmp_buf` 环境执行 `longjmp()`（请注意，尽管异常不再位于栈上，但 `p` 仍然指向它）。作为第二个参数，它将值 `EXCEPTION_STATUS_THROWN` 传递给 `longjmp()`，该值在 `exception.h` 的第 10 行被定义为 `1`。

因此，当 `exception_throw()` 在栈顶找到一个异常时，它永远不会返回。相反，通过执行长跳转，它强制系统在 `setjmp()` 执行的位置恢复 `main` 的上下文，并以 `1` 从 `setjmp()` “返回”。换句话说，执行在清单 5-5 的第 13g 行恢复，此时 `exception_status` 被设置为 `1`。



第二次执行时，第 13g 行的`if`条件不成立。但第 23c 行的`if`条件成立，因为`exception.name`确实与`default_exception`相同。请注意，`if`条件比较的是字符串地址，而非字符串本身。这是少数几种你无需关心字符串内容，而只需检查两个字符串是否为同一个字符串（而非包含相同文本）的情况之一。显然，你可以使用`strcmp()`，但这有两个缺点：第一，它会阻止你定义具有相同文本的不同异常；第二，执行时间会更长。虽然差别不大，但比较字符串地址无疑是更好的选择。

第 24 和 25 行向用户显示消息，而第 23 行将异常状态设置为`2`（即`EXCEPTION_STATUS_HANDLED`）。除了`0`和`1`之外，任何值都可以。事实上，对于你在`exception.h`第 9 至 11 行定义的`EXCEPTION_STATUS_INITIAL`、`EXCEPTION_STATUS_THROWN`和`EXCEPTION_STATUS_HANDLED`，唯一的要求是它们彼此不同。

`TRY_DONE`宏中的两个`if`语句（第 26a 和 26c 行）都不成立，因为`exception_status`为`2`。实际上，这就是定义`EXCEPTION_STATUS_HANDLED`的唯一原因。

你可能会好奇第 26a 行的目的是什么。毕竟，`exception_status`在第 23d 行被设置为 2，之后保持不变。那么，在第 26a 行中，`exception_status`永远不会是`0`，对吧？

假设出于测试目的，你注释掉了第 23 至 25 行的`CATCH`及其相关的`fprintf()`。那么，经过 C 预处理器处理后的`main.c`将如代码清单 5-6 所示。

```
10\. int main(void) {
11\.   char *default_exception = "Invalid number";
12\.   for (int k = 0; k prev;
b         }
c       else if (exception.name == default_exception) {
d         exception_status = 2;;
24\.         fprintf(stderr, "%s: switched on %d while only 0 to 9 are foreseen\n",
25\.             default_exception, k);
26\.     TRY_DONE;
a         if (exception_status == 0) exception_stack = exception_stack->prev;
b         }
c       if (exception_status == 1) exception_throw(exception.name,
d           exception.file, exception.line);
e       };
27\.     }
28\.   printf("\n");
29\.   return EXIT_SUCCESS;
30\.   }
代码清单 5-6.
一个捕获异常的程序（CATCH 被注释掉）
```

有`CATCH`时，第 23b 行的右花括号结束了`TRY`宏（第 13g 行）中开启的块语句，而`TRY_DONE`（第 26b 行）中的右括号则关闭了`CATCH`（第 23c 行）内开启的块语句。但现在，`CATCH`被移除后，`TRY`（第 13g 行）中开启的块语句在`TRY_DONE`（第 26b 行）中关闭。你需要第 26a 行来将未抛出的异常从栈中弹出，就像有`CATCH`时第 23a 行所做的那样。

但如果没有`CATCH`，程序会如何运行？很简单，它会以如下信息结束：

```
Uncaught exception "Invalid number" thrown from ../src/main.c:20 0 1 2 3 4 5 6 7 8 9
```

这是因为`CATCH`不再存在，无法将`exception_status`从`1`改为`2`（第 23d 行）。因此，当控制流到达`TRY_DONE`时，第 26c 和 26d 行会使用与第 20a 行相同的参数再次执行`exception_throw()`。

不过，这次异常栈是空的，因为`exception_throw()`在`THROW`中第一次执行时已经将异常从栈中弹出（代码清单 5-4 的第 27 行）。因此，`exception_throw()`会执行第 18 至 26 行（代码清单 5-4）来显示未捕获异常的消息并中止程序。

到目前为止，你已经了解了`TRY`、`THROW`、`CATCH`和`TRY_DONE`如何协同处理异常，以及如果抛出异常但不捕获会发生什么。但是，如果你不打算捕获异常，为什么还要在代码中包含`TRY`和`TRY_DONE`呢？简单的答案是：你不需要！再看一下代码清单 5-6，想象一下移除`TRY`和`TRY_DONE`。没有`TRY`（并且你必须同时移除`TRY_DONE`，否则代码无法编译），`exception_stack`保持为`NULL`。因此，`exception_throw()`总是显示未捕获异常的消息并中止程序。

## 多重捕获

代码清单 5-7 展示了一个包含多个异常和多个捕获的示例程序。

```
1\. /* Try_catch: main.c
2\.  *
3\.  * Copyright (c) 2016 by Giulio Zambon.  All rights reserved.
4\.  *
5\.  */
6\. #include 
7\. #include 
8\. #include "exception.h"
9.
10\. int main(void) {
11\.   char *exception_1 = "Exception #1";
12\.   char *exception_2 = "Exception #2";
13.
14\.   TRY
15\.     fprintf(stderr, "Throwing exception 1\n");
16\.     THROW(exception_1);
17\.     fprintf(stderr, "Throwing exception 2 for the first time\n");
18\.     THROW(exception_2);
19\.     fprintf(stderr, "Throwing exception 2 for the second time\n");
20\.     THROW(exception_2);
21\.   CATCH(exception_1)
22\.     fprintf(stderr, "This is the catch of 1\n");
23\.   CATCH(exception_2);
24\.     fprintf(stderr, "This is the first catch of 2\n");
25\.   CATCH(exception_2);
26\.     fprintf(stderr, "This is the second catch of 2\n");
27\.   TRY_DONE;
28\.   fprintf(stderr, "Done!\n");
29\.   return EXIT_SUCCESS;
30\.   }
代码清单 5-7.
一个包含多个异常和捕获的程序
```

该程序在第 11 和 12 行定义了两个异常。然后，它抛出异常 1 一次，异常 2 两次，并捕获异常 1 一次，异常 2 两次。执行时，你会得到如下输出：

```
Throwing exception 1
This is the catch of 1
Done!
```

当异常 1 在第 16 行被抛出时，`exception_throw()`导致程序跳过`TRY`的其余部分（第 17 至 20 行），并从第 21 行的`CATCH()`处恢复执行。因此，异常 2 从未被抛出。

如果你将第 17 和 18 行与第 15 和 16 行互换，使得异常 1 在两次抛出异常 2 之间被抛出，你会得到：

```
Throwing exception 2 for the first time
This is the first catch of 2
Done!
```

如果你保持抛出顺序不变，而是通过将第 24 和 25 行移到第 21 行之前来交换捕获顺序，你会得到与交换捕获之前相同的报告：

```
Throwing exception 1
This is the catch of 1
Done!
```

这很合理，因为起决定作用的是异常发生的顺序，而不是你捕获它们的顺序。

你应该清楚，第 25 和 26 行是无关紧要的，因为在同一个`TRY`中，每个异常只能被捕获一次。执行永远不会到达第二个`CATCH`。



## 多重 TRY

清单 5-8 展示了一个包含多个 `TRY` 的程序示例。

```
1\. /* Try_catch: main.c
2\.  *
3\.  * Copyright (c) 2016 by Giulio Zambon.  All rights reserved.
4\.  *
5\.  */
6\. #include 
7\. #include 
8\. #include "exception.h"
9.
10\. int main(void) {
11\.   char *exception_1 = "Exception #1";
12\.   char *exception_2 = "Exception #2";
13.
14\.   TRY
15\.     fprintf(stderr, "Throwing exception 1\n");
16\.     THROW(exception_1);
17\.   CATCH(exception_1)
18\.     fprintf(stderr, "Exception 1 caught\n");
19\.     fprintf(stderr, "Throwing exception 2\n");
20\.     THROW(exception_2);
21\.   CATCH(exception_2);
22\.     fprintf(stderr, "Exception 2 caught\n");
23\.   TRY_DONE;
24\.   fprintf(stderr, "Done!\n");
25\.   return EXIT_SUCCESS;
26\.   }
清单 5-8.
一个无法按预期工作的程序
```

它在第 16 行抛出异常 1。当它在第 17 行捕获该异常时，它又抛出了异常 2（在第 20 行），随后在第 21 行捕获了异常 2。以下是其输出：

```
Throwing exception 1
Exception 1 caught
Throwing exception 2
Uncaught exception "Exception #2" thrown from ../src/main.c:20
```

也就是说，第 21 行的 `CATCH()` 并未捕获到异常 2，程序因此中止，这一点从字符串 `"Done!\n"` 未被打印出来可以得到证实。你能看出这是为什么吗？

问题在于，异常 2 是在异常 1 的 `CATCH()` 内部抛出的，而不是在 `TRY` 内部。当你看到宏展开后的代码时，这一点就变得清晰了（见清单 5-9）。

```
10\. int main(void) {
11\.   char *exception_1 = "Exception #1";
12\.   char *exception_2 = "Exception #2";
13.
14\.     TRY
a     {
b       volatile int exception_status;
c       Exception exception;
d       exception.prev = exception_stack;
e       exception_stack = &exception;
f       exception_status = setjmp(exception.env);
g       if (exception_status == 0) {
15\.         fprintf(stderr, "Throwing exception 1\n");
16\.         THROW(exception_1);
a         exception_throw(exception_1, "main.c", 16);
17\.     CATCH(exception_1)
a         if (exception_status == 0) exception_stack = exception_stack->prev;
b         }
c       else if (exception.name == exception_1) {
d         exception_status = 2;;
18\.         fprintf(stderr, "Exception 1 caught\n");
19\.         fprintf(stderr, "Throwing exception 2\n");
20\.       THROW(exception_2);
a         exception_throw(exception_2, "main.c", 20);
21\.     CATCH(exception_2);
a         if (exception_status == 0) exception_stack = exception_stack->prev;
b         }
c       else if (exception.name == exception_2) {
d         exception_status = 2;;
22\.         fprintf(stderr, "Exception 2 caught\n");
23\.     TRY_DONE;
a         if (exception_status == 0) exception_stack = exception_stack->prev;
b         }
c       if (exception_status == 1) exception_throw(exception.name,
d           exception.file, exception.line);
e       };
24\.   printf("Done!\n");
25\.   return EXIT_SUCCESS;
26\.   }
清单 5-9.
一个无法按预期工作的程序（宏展开后）
```

对于异常 1，一切按预期工作：第 14f 行的 `setjmp()` 函数返回了两次，第一次返回 `0`，导致执行第 15 到 17a 行；第二次返回 `1`，导致第 14g 行的 `if` 条件失败。第 17c 行的 `if` 条件成功，因此执行了第 17d 到 21a 行。

当在第 20 行抛出异常 2 时，异常栈是空的，因为之前在第 14e 行（在 `TRY` 内部）压入栈的异常，在第 16a 行执行 `exception_throw()` 时已被弹出（参见清单 5-4 的第 17 行）。结果，为异常 2 执行的 `exception_throw()`（清单 5-9 的第 20a 行）打印了未捕获消息并中止了程序。

你需要在异常 1 的 `CATCH()` 内部为异常 2 添加一个 `TRY`，如清单 5-10 所示。

```
1\. /* Try_catch: main.c
2\.  *
3\.  * Copyright (c) 2016 by Giulio Zambon.  All rights reserved.
4\.  *
5\.  */
6\. #include 
7\. #include 
8\. #include "exception.h"
9.
10\. int main(void) {
11\.   char *exception_1 = "Exception #1";
12\.   char *exception_2 = "Exception #2";
13.
14\.   TRY
15\.     fprintf(stderr, "Throwing exception 1\n");
16\.     THROW(exception_1);
17\.   CATCH(exception_1)
18\.     fprintf(stderr, "Exception 1 caught\n");
19\.     TRY
20\.       fprintf(stderr, "Throwing exception 2\n");
21\.       THROW(exception_2);
22\.     CATCH(exception_2);
23\.       fprintf(stderr, "Exception 2 caught\n");
24\.     TRY_DONE;
25\.   TRY_DONE;
26\.   fprintf(stderr, "Done!\n");
27\.   return EXIT_SUCCESS;
28\.   }
清单 5-10.
一个包含嵌套 TRY 的程序
```

这次，程序打印出：

```
Throwing exception 1
Exception 1 caught
Throwing exception 2
Exception 2 caught
Done!
```

你可能会担心内部 `TRY` 重新定义了外部 `TRY` 中已定义的变量 `exception_status` 和 `exception` 会导致问题。但你无需担心，因为第二次定义仅限于内部 `TRY` 的作用域。这就是为什么在 `TRY` 开始时打开、在 `TRY_DONE` 结束时关闭花括号的原因。如果你不完全信服，可以添加

```
char *a_string = "TRY 1";
```

紧接在第一个 `TRY` 之前，并添加

```
char *a_string = "TRY 2";
fprintf(stderr, "%s\n", a_string);
```

紧接在第二个 `TRY` 之后。最后，添加

```
fprintf(stderr, "%s\n", a_string);
```

紧接在第一个 `TRY` 之后，并在两个 `TRY_DONE` 之间。程序将打印出：

```
TRY 1
Throwing exception 1
Exception 1 caught
TRY 2
Throwing exception 2
Exception 2 caught
TRY 1
Done!
```

如你所见，在内部 `TRY` 的作用域内定义了第二个 `a_string`，这并不会影响第一个 `a_string`，它在内部 `TRY` 执行期间保持其值不变。无论如何，如果重新定义 `a_string` 存在问题，编译器会报错。



## 示例

在结束本章关于异常的内容之前，我想向你展示几个简单实用的例子。总的来说，只要遇到那些若被忽略就会导致程序终止或崩溃的情况，你都可以应用本章介绍的异常机制。至少，在所有粗心的程序员传统上会写下臭名昭著的注释“这不可能发生！”的地方，你都可以使用 `THROW()`。

我想展示的第一个例子涉及内存块分配失败。有些程序员调用 `malloc()` 后，懒得检查它是否返回非 `NULL` 指针。部分原因是 `malloc()` 在正常情况下很少失败：何必浪费时间编写可能永远用不到的代码呢？但是，尽管 `malloc()` 失败的情况很少见，但一旦发生，除非你捕获它，否则它可能会在分配之后很久导致神秘的灾难性故障。最佳策略是编写一个函数来捕获 `malloc()` 失败，并在每次需要分配内存时使用它。请查看清单 5-11 和 5-12。

```
/* allocate.h
*/
#ifndef ALLOCATE
#define ALLOCATE
#include "exception.h"
extern char *allocate_exception;
void *allocate(unsigned n_bytes);
#endif
清单 5-11.
allocate.h
```

```
/* allocate.c
*/
#include 
#include 
#include "exception.h"
char *allocate_exception = "Allocation failed";
void *allocate(unsigned n_bytes) {
void *p = (n_bytes > 0) ? malloc(n_bytes) : NULL;
if (!p) THROW(allocate_exception);
return p;
}
清单 5-12.
allocate.c
```

`allocate()` 函数易于使用。与其编写如下代码：

```
char *buf = malloc(4096);
```

不如编写：

```
char *buf = allocate(4096);
```

清单 5-13 展示了一个捕获分配异常的程序。

```
#include 
#include 
#include "exception.h"
#include "allocate.h"
int main(void) {
char *buf;
unsigned int n = 4096;
TRY
buf = allocate(n);
CATCH(allocate_exception)
fprintf(stderr, "couldn't allocate a buffer of %d\n", n);
exit(EXIT_FAILURE);
TRY_DONE;
free(buf);
return EXIT_SUCCESS;
}
清单 5-13.
如何捕获分配异常
```

要查看分配失败时会发生什么，你只需将 `n` 设置为 `0`。然后你会在控制台上看到类似这样的消息：

```
couldn't allocate a buffer of 0
```

另一个异常使用的例子是在执行文件 I/O 时。清单 5-14 展示了清单 5-13 中程序的扩展版本，它使用分配的缓冲区来复制文件。

```
1\. #include 
2\. #include 
3\. #include "exception.h"
4\. #include "allocate.h"
5\. int main(void) {
6\. #define BUF_SIZE 128
7\. #define CLEAN_UP() {            \
8\.     if (filin) fclose(filin);   \
9\.     if (filout) fclose(filout); \
10\.     if (buf) free(buf);         \
11\.     }
12\.   char *open_file_exception = "could not be opened";
13\.   char *write_file_exception = "I/O error when writing file";
14\.   char *filename = NULL;
15\.   FILE *filin = NULL;
16\.   FILE *filout = NULL;
17\.   char *buf = NULL;
18\.   size_t n = 0;
19.
20\.   TRY
21\.     filename = "in.txt";
22\.     filin = fopen(filename, "r");
23\.     if (!filin) THROW(open_file_exception);
24.
25\.     filename = "out.txt";
26\.     filout = fopen(filename, "w");
27\.     if (!filout) THROW(open_file_exception);
28.
29\.     buf = allocate(BUF_SIZE);
30.
31\.     do {
32\.       n = fread(buf, 1, BUF_SIZE, filin);
33\.       if (n > 0 && fwrite(buf, 1, n, filout) != n) THROW(write_file_exception);
34\.       } while (n > 0);
35.
36\.   CATCH(open_file_exception)
37\.     printf("File %s %s\n", filename, open_file_exception);
38\.     CLEAN_UP();
39\.     return EXIT_FAILURE;                                                  //-->
40\.   CATCH(write_file_exception)
41\.     printf("File %s %s\n", write_file_exception, filename);
42\.     CLEAN_UP();
43\.     return EXIT_FAILURE;                                                  //-->
44\.   CATCH(allocate_exception)
45\.     printf("couldn't allocate a buffer of %d\n", BUF_SIZE);
46\.     CLEAN_UP();
47\.     return EXIT_FAILURE;                                                  //-->
48\.   TRY_DONE;
49\.   CLEAN_UP();
50\.   return EXIT_SUCCESS;
51\.   }
清单 5-14.
如何捕获文件 I/O 异常
```

你在第 21 到 23 行打开输入文件，在第 25 到 27 行打开输出文件，在第 29 行分配缓冲区，并在第 31 到 34 行将输入文件的内容复制到输出文件。如你所见，三个 `CATCH`——用于捕获文件打开、文件写入和缓冲区分配失败——都放在一边，紧挨在 `TRY_DONE` 之前。注意使用 `CLEAN_UP()` 来确保没有文件保持打开状态，并且缓冲区被释放。

## 总结

在本章中，你学习了如何使用 C 语言的远跳转来实现一个处理异常的机制。

我详细地讲解了代码，因为宏（如远跳转）既微妙又令人困惑。这造就了一段复杂的代码，但我相信你会发现异常机制既实用又易于应用。

