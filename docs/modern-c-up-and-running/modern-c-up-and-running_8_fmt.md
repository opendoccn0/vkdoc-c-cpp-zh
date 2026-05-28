# 8. 杂项主题

## 8.1 概述

本章将介绍此前未涉及的库和主题，同时也会扩展和精炼之前章节的内容。例如，引入了用于快速多进程处理的灵活库函数 `system`；并对输入函数 `scanf` 进行了更深入的探讨。

本章从`正则表达式`开始，这是一种专为模式匹配而设计的语言，它使该语言非常适合验证输入。事实上，专业的数据验证依赖于正则表达式作为基础层级。接着，本章转向断言，它允许程序员在程序中表达并强制执行约束条件。随后是一节关于区域设置和国际化的内容。简短的代码示例和完整的程序将深入讲解细节。

`WebAssembly` 是一种专为高性能 Web 模块（例如，执行大量数值计算的模块）设计的语言。C 语言是最早一批（其他语言包括 C++ 和 Rust）能够编译成 `WebAssembly` 的语言之一。本节将通过一个完整的代码示例进行详细说明。

`信号`是一种低级但功能强大的进程间通信方式，C 语言拥有用于生成和处理信号的 API。关于信号的部分一如既往地以代码为导向。

本章最后一部分介绍了如何在 C 语言中构建静态库和动态库。用 C 语言编写的客户端可以调用同语言编写的库，这不足为奇，但几乎每种现代语言都能与 C 语言进行互操作。本节通过一个 `Python` 客户端调用一个从零构建的 `C` 库来强调这一点。

## 8.2 正则表达式

`正则表达式`语言，简称 `regex`，用于根据模式匹配字符串，甚至用于编辑字符串。使用诸如 `grep`（`grab regular expression` 的缩写）或 `rename` 等命令行工具的用户已经具备正则表达式的使用经验。在 Web 和其他应用程序中，使用正则表达式验证用户输入是最佳实践；现代编程语言通常都支持正则表达式。第一个代码示例提示用户输入员工 ID，然后检查输入的字符串是否匹配用于验证 ID 的模式。

```c
#include <stdio.h>
#include <regex.h>
#define MaxBuffer 64
void main() {
    char input[MaxBuffer];
    char error[MaxBuffer + 1]; /* 空字符终止符 */
    printf("Employee Id: ");
    scanf("%7s", input); /* 只读取 7 个字符 */
    const char* regex = "^[A-Z]{2}[1-9]{3}[a-k]{2}$"; /* 正则表达式作为字符串 */
    regex_t regex_comp;
    int flag;
    if ((flag = regcomp(&regex_comp, regex, REG_EXTENDED)) < 0) { /* 编译正则表达式 */
        regerror(flag, &regex_comp, error, MaxBuffer);
        fprintf(stderr, "Error compiling '%s': %s\n", regex, error);
        return;
    }
    if (REG_NOMATCH == regexec(&regex_comp, input, 0, NULL, 0)) /* 匹配？ */
        fprintf(stderr, "\n%s is an invalid employee ID.\n", input);
    else
        fprintf(stderr, "\n%s is a valid employee ID.\n", input);
    regfree(&regex_comp); /* 清理是个好习惯 */
}
```
**清单 8-1**
**用于检查员工 ID 的正则表达式**

`empId` 程序（参见清单 8-1）提示用户输入员工 ID，然后使用 `scanf` 读取输入的 ID：

```c
scanf("%7s", input); /* 只读取 7 个字符 */
```

格式字符串 `%7s` 中的 7 确保最多只有七个字符被扫描到名为 `input` 的缓冲区中，该缓冲区无论如何都有 64 个字符的空间。

然后，程序编译一个以字符串形式给出的正则表达式模式。这个模式是程序中最复杂的部分，因此值得仔细分析。该模式由三部分组成，每个部分又由一个`集合`和一个`计数`组成。暂时忽略起始字符 `^` 和结束字符 `$`；这些将在稍后介绍。

第一个集合/计数对是

```
[A-Z]{2}
```

方括号代表一个集合，即一组不重复且顺序无关紧要的项。例如，集合

```
[1234]
```

等同于集合

```
[2143]
```

在 `empId` 程序中，第一个集合的成员是大写字母 `A`、`B`、…、`Z`。这些字母可以在方括号中按任意顺序枚举——这是一项繁琐的工作。因此，正则表达式语言提供了一种快捷方式：`[A-Z]` 表示`从 A 到 Z 的大写字母`。

在集合 `[A-Z]` 之后紧跟着`计数`（`量词`），表示需要从该集合中选取多少个字符。计数放在花括号中：

```
[A-Z]{2} /* 恰好从集合 A-Z 中选取 2 个字母 */
```

计数可以是灵活的。例如，计数

```
[A-Z]{2,4} /* 从集合 A-Z 中选取 2 到 4 个字母 */
```

允许从该集合中选取两到四个字母。

模式的第二部分要求从集合 `[1-9]` 中恰好选取三个十进制数字：

```
[1-9]{3} /* 3 个数字，1 到 9 */
```

模式的第三部分要求两个小写字母，但范围是 `a` 到 `k`：

```
[a-k]{2} /* 2 个字母，a 到 k */
```

以下是其他量词选项的总结：

```
[A-Z]?   /* 从集合中选取零个或一个 */
[A-Z]*   /* 从集合中选取零个或多个 */
[A-Z]+   /* 从集合中选取一个或多个 */
```

员工 ID 应以大写字母开头，以小写字母结尾。员工 ID 两侧不应有任何其他字符，包括空白字符。为了表达这个要求，正则表达式使用了`锚点`：脱字符 `^` 是`左锚点`，美元符号 `$` 是`右锚点`。如果没有这些锚点，像

```
foobarAB123bb9876
```

这样的员工 ID 也会通过验证，因为子字符串 `AB123bb` 匹配了没有锚点的模式。添加锚点后的表达式要求 ID 必须以大写字母开头，并以小写字母结尾。

员工 ID 模式作为字符串，通过库函数 `regcomp` 进行编译，若成功则创建一个 `regex_t` 实例。编译后的模式用于匹配操作。`regcomp` 的最后一个参数是 `REG_EXTENDED`，它启用了原始正则表达式库的各种 POSIX 扩展。此外，还有一个支持 Perl 语法和特性的 `C` 库（参见 [`www.pcre.org/`](https://www.pcre.org/)），该库已成为正则表达式语法的事实标准。

模式编译完成后，可在调用 `regexec` 时使用，该函数将模式与输入字符串进行匹配。该调用接受五个参数：

```c
if (REG_NOMATCH == regexec(&pattern_comp, /* 模式 */
                            input,         /* 输入字符串 */
                            0,             /* 零个捕获组 */
                            NULL,          /* 无捕获数组 */
                            0))            /* 无特殊标志 */
```

前两个参数分别是编译后模式的地址和要测试的字符串（此处为用户输入）。接下来的两个参数 `0` 和 `NULL` 用于`捕获组`：待测试字符串的部分可以被`捕获`以供后续引用。在此示例中，不需要捕获选项；因此捕获组数量为 0，并用 `NULL` 代替用于保存捕获内容的数组。后续示例将演示捕获功能。最后一个参数由可选的整数标志组成，例如，用于在匹配字母时忽略大小写的标志。在此示例中，没有标志，用 0 表示。

`empId` 程序按预期工作。例如，它接受 `AQ431af` 作为员工 ID，但拒绝 `AQ431mf`（`m` 不在 `a` 到 `k` 之间，含边界）和 `AQ444kk7`（以数字结尾，而非字母）。

初次接触正则表达式语法可能令人望而生畏，但一个反问句能让我们正确看待这一挑战：是学习正则表达式更容易，还是从头编写一个实现 `empId` 示例功能的程序更容易？正则表达式并非总是直观易懂，但它们以其强大的功能和灵活性弥补了这一不足。

# 正则表达式与断言

## 正则表达式详解：员工ID验证

```c
#include <stdio.h>
#include <string.h>
#include <regex.h>
#define MaxBuffer 128
#define GroupCount  4 /* 默认情况下，整个表达式计为一个组 */
void main() {
    char error[MaxBuffer + 1];
    char* inputs[ ] = {"AABC123dd95", "Az4321jb81", "QQ987ii4",
        "QQ98ii4", "YTE987ef4", "ARNQ999kk6", NULL};
    const char* regex = "^([A-Z]{2,4})([1-9]{3})([a-k]{2})[0-9]+$";
    regex_t regex_comp;
    int flag;
    if ((flag = regcomp(&regex_comp, regex, REG_EXTENDED)) < 0) {
        regerror(flag, &regex_comp, error, MaxBuffer);
        printf("Regex error compiling '%s': %s\n", regex, error);
        return;
    }
    unsigned i = 0, j;
    while (inputs[i]) { /* 遍历输入 */
        regmatch_t groups[GroupCount]; /* 用于提取子字符串 */
        if (REG_NOMATCH == regexec(&regex_comp, inputs[i], GroupCount, groups, 0))
            fprintf(stderr, "\t%s 不是有效的员工 ID。\n", inputs[i]);
        else {
            fprintf(stdout, "\n 有效的员工 ID。以下为 %i 个部分：\n", GroupCount);
            for (j = 0; j < GroupCount; j++) {
                if (groups[j].rm_so < 0) break;
                write(1, inputs[i] + groups[j].rm_so, groups[j].rm_eo - groups[j].rm_so);
                write(1, "\n", 1);
            }
            printf("-----");
        }
        i++; /* 循环计数器 */
    }
    regfree(&regex_comp); /* 清理资源是个好习惯 */
}
```
代码清单 8-2: `empId`程序的修订版

`empId2`程序（见代码清单 8-2）在原始 `empId` 程序的基础上增加了功能。新增功能可总结如下：
- 员工 ID 可以以两到四个字母开头。在员工所属的虚构公司中，开头字母的数量代表安全级别：两个字母为低安全级别，三个字母为中安全级别，四个字母为高安全级别。
- 员工 ID 必须以一个或多个十进制数字结尾。
- `empId2`程序引入了*组*，即三个括号内的表达式，用于解析员工 ID。

修订后的正则表达式为：
```
^([A-Z]{2,4})([1-9]{3})([a-k]{2})[0-9]+$ ## [0-9]+ 表示一个或多个十进制数字
```

锚点保持不变，但结尾要求*一个或多个*十进制数字是新增的。另一个主要变化是使用了括号内的子表达式，每个子表达式代表一个*组*，该组会被捕获以供后续分析。

代码其余部分的主要变化与*组捕获*有关。代码声明了一个数组：
```c
regmatch_t groups[GroupCount]; /* 用于提取子字符串 */
```
`GroupCount`的值为 4，比正则表达式中括号内子表达式的数量（此处为 3）多 1。原因在于，要匹配的*整个*字符串计为一个组，实际上是第一个组。`regmatch_t`类型为：
```c
typedef struct {
    regoff_t rm_so; /* 起始偏移量 */
    regoff_t rm_eo; /* 结束偏移量 */
} regmatch_t;
```
这两个偏移量指示了在待匹配字符串中，不同组的起始和结束位置。在当前示例中，`groups`数组包含四个此类型的元素。对于第一个待匹配字符串 `AABC123dd95`，第一个子表达式的起始索引（结构体中的 `rm_so`）为 0，结束索引（`rm_eo`）为 4，紧接在第一个子表达式中最后一个字符 `C` 之后。

有了 `regmatch_t`，就可以直接打印有效员工 ID 中的捕获组。实际上，简单的方法是使用底层 I/O API。相关语句如下：
```c
write(1,                                  /* 标准输出 */
      inputs[i] + groups[j].rm_so,        /* 起始位置 */
      groups[j].rm_eo - groups[j].rm_so); /* 长度 */
```
`write`的第一个参数当然是标准输出。第二个参数取测试字符串的基地址（例如，`inputs[0]`是字符串 `AABC123dd95`）并加上起始偏移量（`rm_so`，分别为 0、4 或 7）。`write`的第三个参数是捕获部分的长度：结束索引（该部分结束位置的下一个索引）减去起始索引。解析前两个候选 ID 的输出为：
```
有效的员工 ID。以下为 4 个部分：
AABC123dd95
AABC

dd
Az4321jb81 不是有效的员工 ID。
```

用于正则表达式的标准 C 库涵盖了基本功能，但不包含诸如*前瞻断言*等较新的特性。这些特性使得模式匹配更简单或更高效，但即使没有它们，模式匹配仍然可以完成。前面提到的 `PCRE`（Perl 兼容正则表达式）库是使用这些较新特性的一个选择。

## 8.3 断言

*断言*用于检查程序在其执行过程中的某个指定点是否满足某个条件。有三种传统的断言类型可用于检查诸如 C 语言块之类的程序模块：
- 表达*前置条件*的断言，该条件必须在代码块开始时成立。
- 表达*后置条件*的断言，该条件必须在代码块结束时成立。
- 表达*不变式*的断言，该条件必须在整个代码块中始终成立。

C 语言通过 `assert`宏来实现断言，该宏接受一个任意的布尔表达式作为其参数。如果 `assert`求值为*真*（非零），程序继续执行；否则，程序中止并显示一条解释性的错误消息。

```c
#include <stdio.h>
#include <string.h>
#include <regex.h>
#include <assert.h>
#define MaxBuffer 64
#define MaxTries 3

unsigned check_id(const char* id, regex_t* regex) {
    return REG_NOMATCH != regexec(regex, id, 0, NULL, 0);
}

void main() {
    const char* regex_s = "^[A-Z]{2,4}[1-9]{3}[a-k]{2}[0-1]?$";
    regex_t regex_c;
    if (regcomp(&regex_c, regex_s, REG_EXTENDED) < 0) {
        fprintf(stderr, "Bad regex. Exiting.\n");
        return;
    }
    char id[MaxBuffer];
    unsigned tries = 0, flag = 0;
    assert(0 == tries);            /* 前置条件 */
    do {
        assert(tries < MaxTries);    /* 不变式 */
        printf("Employee Id: ");
        scanf("%10s", id);
        if (check_id(id, &regex_c)) {
            flag = 1;
            break;
        }
        tries++;
    } while (tries < MaxTries);
    assert(tries <= MaxTries);        /* 后置条件 */
    regfree(&regex_c); /* 清理 */
    if (flag) printf("%s verified.\n", id);
    else printf("%s not verified.\n", id);
}
```
代码清单 8-3: 使用断言跟踪登录尝试

`verifyEmp`程序（见代码清单 8-3）建立在之前的 `empId`程序基础之上，特别是使用正则表达式来验证员工 ID。正则表达式本身略有改动，以展示该语言的更多方面：
```
^[A-Z]{2,4}[1-9]{3}[a-k]{2}[0-1]?$ /* 新增部分为：[0-1]? */
```
此模式允许起始的大写字母数量在 2 到 4 个之间，并使末尾的一个数字（0 或 1）变为可选。函数 `check_id`接受两个参数：要验证的 ID 和编译后的正则表达式；如果候选 ID 与正则表达式匹配，则函数返回*真*，否则返回*假*。

该程序使用一个 `do while`循环来提示用户输入员工 ID。现在值得关注的是，员工最多只能有 `MaxTries`次机会来输入 ID。当然，类似的方法也用于登录/密码组合。循环条件是：
```c
while (tries < MaxTries)
```

# 断言与区域设置

其中 `tries` 在每次尝试时更新，`MaxTries` 是定义为 3 的宏。如果将此条件更改为
```c
while (tries < MaxTries + 1)
```
并且用户未能提供有效的 ID，程序将中止，来自失败断言的错误消息将是
```
empId3: empId3.c:24: main: Assertion 'tries < 3' failed.
```
24 代表源代码中的第 24 行，即紧跟在 `do` 之后的断言：
```c
assert(tries < MaxTries); /* 不变式 */
```

`verifyEmp` 程序有三个断言，每个都有不同的测试：

*   `前置条件` 出现在循环开始之前。它检查此时 `tries` 的值是否为零。如果 `tries` 根本没有初始化，那么——作为一个基于栈的变量——它的值将是随机的，并且可能已经大于 `MaxTries`。`前置条件` 只被求值一次，因为它出现在循环之前。

*   `后置条件` 出现在循环结束之后。它检查此时 `tries` 是否*小于或等于* `MaxTries` 的值。有两种可能性：
    *   假设候选 ID 在允许的三次尝试中的任何一次被验证通过。即使成功发生在第三次也是最后一次尝试时，`tries` 的值也仅为 2，因此仍然小于 `MaxTries`（即 3）。
    *   假设候选 ID 连续三次验证失败。由于循环测试要求 `tries` 的值严格小于 `MaxTries` 的值，控制流将退出循环：此时 `tries` 和 `MaxTries` 的值都为 3。循环测试已完成其工作，因此程序应继续正常运行。因此，`后置条件` 必须允许 `tries` 小于*或等于*常量 `MaxTries` 的值。

*   `不变式` 出现在循环内部，这是 `tries` 在初始化为零后唯一发生变化的地方。每次迭代，`tries` 增加 1。如果候选 ID 被验证通过，那么是 `break` 语句（而非循环测试）将控制流移出循环。如果 `tries` 增加到 3，那么是循环条件（而非 `break` 语句）应导致控制流退出循环。因此，`不变式` 检查 `tries` 是否始终*小于* `MaxTries`。

在 C 语言中，断言的语法很简单，但断言测试和断言放置背后的推理可能很复杂。即使是像 `verifyEmp` 这样相对简单的程序也证实了这一点。复杂性源于断言阐述了关于程序正确性的推理——而确定什么使程序正确是出了名的困难。

C 语言提供了一种便捷的方式来关闭断言，而无需注释掉 `assert` 语句或将其从源代码中删除。在包含断言的文件中，只需定义宏 `NDEBUG`：
```c
#define NDEBUG /* 关闭断言 */
```
随着代码开发从测试阶段进入生产阶段，通常的做法是关闭断言。

# 区域设置与国际化

日期、货币及其他信息应以符合区域设置的方式格式化，这是国际化编程的一部分，其中 `i18n` 是 `internationalization`（国际化）的缩写。（持怀疑态度的人可以数一下字母 `i` 和 `n` 之间的字母数量。）例如，考虑以下以北美常见格式表示的大数字：
```
1,234,567,891.234
```
在德国、意大利或挪威，预期的格式将是：
```
1 234 567.891,234
```
区域设置信息可作为本地系统`环境`的一部分获取。当 C 程序开始执行时，程序会继承关于区域设置及其他特性的环境变量，但这种区域设置继承*不*会扩展到程序可能调用的库函数。因此，一个感知区域设置的程序需要进行一些初始化。在查看代码中的初始化之前，先考虑 C 程序如何获取环境信息会很有帮助。
```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <locale.h>
extern char** environ; /* 声明 */
void main () {
    int i = 0;
    while (environ[i]) printf("%s\n", environ[i++]);
    printf("区域设置: %s\n", getenv("LANG")); /* en_US.UTF-8 */
    char cmd[32];
    strcpy(cmd, "locale -a");
    int status = system(cmd);
    printf("\n%s 退出状态为 %i\n", cmd, status);
}
清单 8-4
如何获取程序环境信息
```
`environ` 程序（见清单 8-4）展示了两种访问环境信息的方式。第一种方式使用 `extern` 变量 `environ`，它是一个字符串数组，每个字符串的格式为 `key=value`。例如，以下是我桌面系统中的两个条目：第一个键值对提供终端信息，第二个提供 `shell` 语言信息。
```
TERM=xterm
SHELL=/bin/bash
```
库函数 `getenv` 接受一个参数，即一个字符串形式的键，例如 `TERM` 或 `SHELL`。`printf` 调用以键 `LANG` 为例，它给出了一个标准缩写（`en_US` 表示*美国英语*）以及*字符编码*方案，此处为 `UTF-8`（Unicode 转换格式-8）。UTF-8 将多字节 Unicode 字符编码格式化为 8 位字节序列。

`environ` 程序的最后部分介绍了功能强大的 `system` 函数。该函数接受一个字符串参数，代表一个 *shell 命令*，即可以在命令行中给出的命令。`system` 函数启动另一个进程，然后阻塞直到该启动的进程终止。返回给 `system` 函数的 `int` 值就是该进程的*退出状态*。在此示例中，命令是 *locale -a*，这是一个实用程序（带有 *-a* 标志），用于列出系统上所有可用的区域设置。（*locale* 实用程序在类 Unix 系统以及通过 Cygwin 的 Windows 上可用。）

一个给定的系统支持某些区域设置，但不支持其他区域设置。系统管理员负责安装和管理区域设置信息。在命令行中，或通过前面展示的 `environ` 程序，区域设置的列表看起来像这样：
```
C
C.UTF-8
en_AG.utf8
en_AU.utf8
...
```
字符串 `en_AG.utf-8` 表示安提瓜的英语，而 `en_AU.utf8` 表示澳大利亚的英语。前两个条目 `C` 和 `C.UTF-8` 代表默认区域设置。在稍后研究的 `setlocale` 函数中，诸如 `C.UTF-8` 这样的条目可以用作参数。

以下是 `setlocale` 函数的声明：
```c
char* setlocale(int category, const char* locale);
```
如果第二个参数是 `NULL`，该函数充当*获取器*或查询：函数返回一个表示当前区域设置的字符串。如果第二个参数不是 `NULL`，该函数通过设置第二个参数（一个字符串）所表示的区域设置来充当*设置器*。（空字符串作为第二个参数也表示默认区域设置 `C`。）此外，从 `setlocale` 返回的字符串是*不透明的*，通常打印为 `(null)`。该字符串仅作为 `setlocale` 的第二个参数有用。该字符串的典型用法如下：
1.  检索当前区域设置，并将其保存为字符串。
2.  将区域设置设置为新的值，并执行适当的应用程序逻辑。
3.  通过将步骤 1 中的字符串作为 `setlocale` 的第二个参数，恢复保存的区域设置。

下一个代码示例说明了这一点。
```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <locale.h>
void main () {
    setlocale(LC_ALL, ""); /* 为库函数设置当前区域设置 */
    char* prev_locale = setlocale(LC_ALL, NULL);                       /* 使用 NULL，是获取器，不是设置器 */
    char* saved_locale = strdup(prev_locale);                                    /* 获取一个独立的副本 */
    if (NULL == saved_locale) {          /* 验证复制 */
        perror(NULL); /* 内存不足 */
        return;
    }
    const struct lconv* loc = localeconv(); /* 获取当前区域设置结构的指针 */
    printf("货币符号: %s\n", loc->currency_symbol);
    setlocale(LC_ALL, "en_GB.utf8"); /* 大不列颠的英语 */
    loc = localeconv();
    printf("货币符号: %s\n", loc->currency_symbol);
    setlocale(LC_ALL, saved_locale); /* 恢复保存的区域设置 */
    /*...*/
}
清单 8-5
介绍 setlocale 函数
```

`localeBasics`程序（见清单 8-5）以两次调用库函数`setlocale`开始，但这两次调用截然不同。第一次调用的第二个参数是空字符串，因此非`NULL`：

```c
setlocale(LC_ALL, ""); /* 为库函数设置当前区域设置 */
```

整数宏`LC_ALL`表示所有区域设置类别，空字符串表示默认区域设置。因为第二个参数是一个字符串，即使为空，这次对`setlocale`的调用也充当*设置器*而非*获取器*。

紧接着对`setlocale`函数的调用充当*获取器*：

```c
char* prev_locale = setlocale(LC_ALL, NULL);                          /* 使用 NULL 作为第二个参数，是获取器 */
```

然后程序使用`strdup`函数（*字符串复制*）制作该字符串的一个完全独立的副本，以防后续对`setlocale`的进一步调用。请注意，`setlocale`返回一个指向字符串的*指针*，而不是该字符串的副本。

程序最后将区域设置重置为`saved_locale`。保存/恢复模式在感知区域设置的程序中很常见。

在中间部分，`localeBasics`程序调用库函数`localeconv`来获取一个指向包含所有区域设置类别信息的结构的指针。该结构稍后会展示。现在，指针`loc`用于访问货币符号，首先是美国，然后是大不列颠。输出为：

```
货币符号: $ /* 默认区域设置，en_US */
货币符号: £ /* en_GB */
```

最后，程序将区域设置重置为原始设置：

```c
setlocale(LC_ALL, saved_locale); /* 恢复保存的区域设置 */
```

回想一下，`saved_locale`是原始区域设置的字符串副本，因此不是`NULL`。这次对`setlocale`的调用因此是一个*设置器*，它将区域设置恢复为原始设置。

```c
typedef struct {
char *decimal_point;
char *thousands_sep;
char *grouping;
char *int_curr_symbol;
char *currency_symbol;
char *mon_decimal_point;
char *mon_thousands_sep;
char *mon_grouping;
char *positive_sign;
char *negative_sign;
char int_frac_digits;
char frac_digits;
char p_cs_precedes;
char p_sep_by_space;
char n_cs_precedes;
char n_sep_by_space;
char p_sign_posn;
char n_sign_posn;
} lconv;
```
清单 8-6
包含区域设置信息的 `lconv` 结构体

区域设置信息存储在一个类型为`lconv`的结构体中（见清单 8-6），库函数`localeconv`返回一个指向该结构体通常为`static`实例的指针。这 18 个字段包含特定于区域的信息。例如，在加拿大，`decimal_point`是句点符号，而在德国，`decimal_point`是逗号符号。

表 8-1

`setlocale`的参数类别

| 类别 | 含义 |
| :--- | :--- |
| `LC_ALL` | 以下所有类别 |
| `LC_COLLATE` | 正则表达式字符串设置 |
| `LC_CTYPE` | 正则表达式、字符转换等 |
| `LC_MESSAGES` | 可本地化的自然语言消息 |
| `LC_MONETARY` | 货币格式 |
| `LC_NUMERIC` | 数字格式 |
| `LC_TIME` | 时间和日期格式 |

`lconv`结构体中的字段数量众多，且许多字段之间存在关联。这些关联可能并不明显。因此，这些字段被划分为七个类别，并使用宏来定义每个类别（见表 8-1）。这些类别使得设置相关的区域信息片段更加容易。

对函数`setlocale`的典型调用使用`LC_ALL`类别作为第一个参数：

```c
setlocale(LC_ALL, ""); /* 将所有类别设置为默认区域设置 */
```

然而，为了进行微调，可以使用特定的类别作为第一个参数：

```c
setlocale(LC_MONETARY, "en_GB.utf-8"); /* 英国的货币类别 */
```

下一个代码示例展示了`LC_MONETARY`类别的使用。该程序首先将所有区域类别（`LC_ALL`）设置为本地设置。然后，程序仅重置`LC_MONETARY`，以获取来自全球六个英语区域的特定于区域的货币信息。

```c
#include 
#include 
#include 
void main () {
setlocale(LC_ALL, ""); /* 将所有类别设置为默认区域设置 */
char* regions[ ] = {"en_AU.utf-8", "en_CA.utf-8", "en_GB.utf-8",
"en_US.utf-8", "en_NZ.utf-8", "en_ZM.utf-8", NULL};
int i = 0;
while (regions[i]) {
setlocale(LC_MONETARY, regions[i]); /* 更改区域设置 */
const struct lconv* loc = localeconv();
printf("区域: %s 货币符号: %s 国际货币符号: %s\n",
regions[i], loc->currency_symbol, loc->int_curr_symbol);
i++;
}
}
```
清单 8-7
使用 `LC_MONETARY` 类别

`locMonetary`程序（见清单 8-7）将数组`regions`初始化为全球六个英语区域的标准代码。对于每个区域，在`while`循环中打印`currency_symbol`和`int_curr_symbol`（*国际货币符号*）之前，会先设置`LC_MONETARY`类别。调用库函数`localeconv`以获取指向存储所需信息的`lconv`结构体的指针。

```
区域: en_AU.utf-8  货币符号: $  国际货币符号: AUD
区域: en_CA.utf-8  货币符号: $  国际货币符号: CAD
区域: en_GB.utf-8  货币符号: £  国际货币符号: GBP
区域: en_US.utf-8  货币符号: $  国际货币符号: USD
区域: en_NZ.utf-8 货币符号: $ 国际货币符号: NZD
区域: en_ZM.utf-8 货币符号: K 国际货币符号: ZMK
```
清单 8-8
`locMonetary`程序的输出

`locMonetary`程序的输出（见清单 8-8）显示了这六个区域的区域名称、货币符号以及国际货币缩写。

## 8.5 C 与 WebAssembly

WebAssembly是一种非常适合在浏览器上执行计算密集型任务（例如，数字运算）的语言。与所有传言相反，WebAssembly语言并非旨在取代JavaScript，而是通过为JavaScript可能执行的CPU密集型任务提供更好的性能来补充JavaScript。JavaScript仍然是连接HTML页面和WebAssembly模块的粘合剂：

```
HTML 页面 <--> JavaScript <--> WebAssembly 模块
```

在下载方面，WebAssembly比其他Web工件具有优势。例如，浏览器以文本形式获取HTML页面、CSS样式表和JavaScript代码，这是一种低效的方式，而WebAssembly解决了这个问题：WebAssembly模块具有紧凑的二进制格式，从而加快了下载速度。

WebAssembly程序下载到浏览器后，浏览器虚拟机中的即时（JIT）编译器会将二进制`wasm`代码转换为快速的、特定于平台的机器码。以下是简要描述：

```
下载       +-------+ 翻译
wasm 模块 ------>|浏览器|----------> 快速的机器码
+-------+
```

嵌入在HTML页面中的JavaScript代码可以调用在WebAssembly模块中交付的函数。

WebAssembly有一种称为*文本格式*语言的开发语言，它具有类似Lisp的语法，用于在基于虚拟栈的机器上编写程序。然而，来自更高级编程语言（包括C）的代码可以翻译成WebAssembly。尽管可以翻译成WebAssembly的语言列表正在增长，但最初的语言是C、C++和Rust——这三种语言适合系统编程和高性能应用程序编程。这三种语言共享两个促进快速执行的特点：显式数据类型和没有垃圾回收器。

# WebAssembly 与 asm.js

当涉及到高性能 Web 代码时，WebAssembly 并非唯一的选择。例如，`asm.js` 是一种 JavaScript 方言，与 WebAssembly 一样，旨在接近原生速度。`asm.js` 方言有利于优化，因为其代码模仿了上述三种语言中的显式数据类型。以下是一个 C 语言和 `asm.js` 的示例。C 语言中的示例函数是：

```c
int f(int n) {  /** C **/
return n + 1;
}
```

参数 `n` 和返回值都被显式声明为 `int` 类型。在 `asm.js` 中，等效的函数是：

```javascript
function f(n) { /** asm.js **/
n = n | 0;
return (n + 1) | 0;
}
```

一般来说，JavaScript 没有显式数据类型，但 JavaScript 中的按位或运算会产生一个整数值。这解释了原本无意义的按位或运算：

```javascript
n = n | 0; /* n 与零的按位或 */
```

`n` 与零的按位或结果等于 `n`，但此处的目的是表明 `n` 保存的是一个整数值。`return` 语句重复了这个优化技巧。在 JavaScript 方言中，TypeScript 因采用显式数据类型而脱颖而出，这使得该语言对于编译成 WebAssembly 具有吸引力。

几乎所有关于 WebAssembly 语言的讨论都会将接近原生速度作为该语言的主要设计目标之一。原生速度是指编译型系统语言 C、C++ 和 Rust 的速度；因此，这三种语言最初也被指定为编译成 WebAssembly 的候选语言。

## 8.5.1 一个 C 语言转 WebAssembly 的示例

一个生产级的示例会让 WebAssembly 代码执行计算密集型任务，例如生成大型加密密钥对，或使用此类密钥对进行加密和解密。一个更简单的示例则适合作为易于理解的替代品。虽然涉及数字运算，但都是常规类型。

考虑函数 `hstone`（源自 `hailstone`，冰雹），它接受一个正整数作为参数。该函数的定义如下：

```
如果 N 是奇数，则 hstone(N) = 3N + 1
如果 N 是偶数，则 hstone(N) = N/2
```

例如，`hstone(12)` 返回 6，而 `hstone(11)` 返回 34。如果 N 是奇数，那么 `3N+1` 是偶数；但如果 N 是偶数，那么 `N/2` 可能是偶数（例如 `4/2 = 2`），也可能是奇数（例如 `6/2 = 3`）。

`hstone` 函数可以通过将返回值作为下一个参数来迭代使用。结果会形成一个冰雹序列，如下所示，它以 24 作为初始参数开始，返回值 12 作为下一个参数，依此类推：

```
24,12,6,3,10,5,16,8,4,2,1,4,2,1,...
```

该序列需要十次调用才能收敛到 1，此时序列 `4,2,1` 会无限重复：`(3x1)+1` 等于 4，4 减半得到 2，2 减半得到 1，以此类推。维基百科页面（[`https://en.wikipedia.org/wiki/Collatz_conjecture`](https://en.wikipedia.org/wiki/Collatz_conjecture)）详细介绍了冰雹函数的技术细节，包括对 `hailstone` 名称的澄清。

请注意，2 的幂（`2^N`）会快速收敛到 1，只需除以 2 共 N 次即可达到 1。例如，32 (`2⁵`) 的收敛长度为 5，64 (`2⁶`) 的收敛长度为 6。一个冰雹序列收敛到 1 当且仅当该序列生成了一个 2 的幂。因此，问题在于冰雹序列是否必然生成一个 2 的幂。

考拉兹猜想认为，无论初始参数 `N > 0` 是什么，冰雹序列都会收敛到 1。目前尚未有人找到考拉兹猜想的反例，也没有人提出证明将其提升为定理。尽管用程序测试起来很简单，但这个猜想仍然是数学中一个极具挑战性的问题。我的 `hstone` 示例会生成冰雹序列，并计算序列首次达到 1 所需的步数。

### 8.5.2 Emscripten 工具链

包括 C 语言在内的系统语言需要专门的工具链才能将源代码翻译成 WebAssembly。Emscripten 是一个开创性的优秀选择，它建立在著名的 LLVM（低级虚拟机）编译器基础设施之上。可以按照 [`https://emscripten.org/docs/getting_started/downloads.html`](https://emscripten.org/docs/getting_started/downloads.html) 上的说明安装 Emscripten。

首先，考虑这个 C 语言 `hstone` 程序的版本（见清单 8-9），它包含两个函数：熟悉的入口点 `main` 和 `hstone`，`main` 会重复调用 `hstone`。

```c
#include <stdio.h>
#include <stdlib.h>
#include <time.h>
int hstone(int n) {
    int len = 0;
    while (1) {
        if (1 == n) break; /* 遇到 1 时停止 */
        if (0 == (n & 1)) n = n / 2; /* 如果 n 是偶数 */
        else n = (3 * n) + 1; /* 如果 n 是奇数 */
        len++; /* 计数器递增 */
    }
    return len;
}
#define HowMany 8
int main() {
    srand(time(NULL)); /* 为随机数生成器设置种子 */
    int i;
    puts(" Num Steps to 1");
    for (i = 0; i < HowMany; i++) {
        int num = rand() % 100 + 1; /* + 1 以避免零 */
        printf("%4i %7i\n", num, hstone(num));
    }
    return 0;
}
```

**清单 8-9**
包含 `main` 函数的 `hstoneCL` 程序

在一次示例运行中，`hstoneCL` 程序（`CL` 代表 `command line`，命令行）的输出如下：

```
Num   Steps to 1
64        6
40        8
86       30
16        4
30       18
47      104
12        9
60       19
```

`hstoneCL` 程序可以通过 Emscripten 工具链实现 Web 化——无需对源代码做任何修改——该工具链可以执行以下操作：

*   将 C 源代码编译成 WebAssembly 模块。

*   生成一个测试 HTML 页面，其中包含对 `ams.js` 代码的调用，而 `ams.js` 代码又会通过调用 `main` 来调用 `hstone` 函数。

然而，WebAssembly 模块并不需要 `main` 函数，因为 JavaScript 可以直接调用 `hstone` 函数。可以通过删除 `hstoneCL` 版本中的 `main` 函数来简化 `hstone` 程序。

修订后的 `hstoneWA` 版本（见清单 8-10）删除了 `main`，并为 `hstone` 函数添加了指令 `EMSCRIPTEN_KEEPALIVE`。该指令告知编译器，名为 `hstone` 的 C 函数应以相同的名称作为 WebAssembly 函数暴露出来。

```c
#include <emscripten.h>
#include <stdio.h>
#include <stdlib.h>
#include <time.h>
int EMSCRIPTEN_KEEPALIVE hstone(int n) {
    int len = 0;
    while (1) {
        if (1 == n) break; /* 遇到 1 时停止 */
        if (0 == (n & 1)) n = n / 2; /* 如果 n 是偶数 */
        else n = (3 * n) + 1; /* 如果 n 是奇数 */
        len++; /* 计数器递增 */
    }
    return len;
}
```

**清单 8-10**
修订后的 `hstone` 代码

如前所述，Emscripten 工具链不仅可用于将 C 代码编译成 WebAssembly，还可用于生成适当的 HTML 页面以及将 WebAssembly 模块与 HTML 页面链接起来的 JavaScript 胶水代码。然而，为了理解细节，仅生成 WebAssembly 模块并手动制作 HTML 页面和一些 JavaScript 测试调用是很有帮助的。

安装好 Emscripten 工具链后，可以通过以下命令行将文件 `hstoneWA.c` 中的 C 函数 `hstone` 编译成 WebAssembly：

```bash
% emcc hstoneWA.c --no-entry -o hstone.wasm
```

标志 `--no-entry` 表示文件 `hstoneWA.c` 不包含 `main` 函数，而 `-o` 标志代表 *output*（输出）：生成的 WebAssembly 文件名为 `hstone.wasm`。在我的台式机上，这个文件的大小仅为 662 字节。

# 8.6 信号

为了进行测试，下一步需要一个HTML页面，当浏览器下载该页面时，它会获取WebAssembly模块。生产级的HTML页面会包含对相应WebAssembly函数的内嵌JavaScript调用。手工制作的HTML页面会揭示原本隐藏的细节。以下是一个HTML页面，它下载并准备存储在`hstone.wasm`文件中的WebAssembly模块：

```javascript
fetch('hstone.wasm').then(response =>     
response.arrayBuffer()                    
).then(bytes =>                           
WebAssembly.instantiate(bytes, {imports: {}})    
).then(results => {                       
window.hstone = results.instance.exports.hstone; 
});
```

上述HTML页面中的`script`元素可以逐行解析。第1行的`fetch`调用使用Web Fetch模块从托管该HTML页面的Web服务器获取WebAssembly模块。当HTTP响应到达时，WebAssembly模块以字节序列的形式传入，这些字节存储在脚本第2行的`arrayBuffer`中。这些字节构成了WebAssembly模块，即文件`hstone.wasm`的内容。如第4行末尾所示，该模块没有从其他WebAssembly模块导入任何内容。

在第4行开头，WebAssembly模块被实例化。WebAssembly模块类似于面向对象语言（如Java）中具有非静态成员的非静态类。该模块包含变量、函数以及各种支持性构件；但必须实例化该模块，才能从JavaScript中调用。

脚本的第6行以同名导出了原始的C函数`hstone`。现在，任何JavaScript代码都可以使用这个WebAssembly函数，浏览器JavaScript控制台中的会话也证实了这一点。以下是我在Chrome的JavaScript控制台中的部分测试会话：

```javascript
> hstone(27)      // 按名称调用 hstone
 hstone(7)       // 再次调用
< 16              // 输出结果
```

输出结果是从输入值到达1所需的步骤数（例如，`hstone(27)`需要111步才能到达1）。

WebAssembly现在拥有更简洁的API用于获取和实例化模块；新的API将上述脚本简化为仅包含`fetch`和`instantiate`操作。前面展示的较长版本有助于展示细节，特别是WebAssembly模块作为字节数组的表示形式，该字节数组会被实例化为一个包含导出函数的对象。

Emscripten附带了一个测试服务器，可以按如下方式调用，以托管手工制作的HTML文件`hstone.html`和WebAssembly文件`hstone.wasm`：

```bash
emrun --no_browser --port 7777 .
```

标志`--no_browser`表示用户手动打开浏览器（如Firefox或Chrome）。浏览器发出的请求URL为`localhost:7777/hstone.html`。如果一切顺利，就可以像之前展示的那样，使用浏览器的JavaScript控制台确认WebAssembly模块可供使用。

## 8.5.3 WebAssembly与代码复用

`EMSCRIPTEN_KEEPALIVE`指令是一种直接的方式，可以让Emscripten编译器生成一个WebAssembly模块，该模块将任何感兴趣的C函数导出到嵌入在HTML页面中的JavaScript胶水代码中。一个自定义的HTML文档，配合任何合适的手工编写的JavaScript，可以调用从WebAssembly模块导出的函数。为Emscripten这种简洁的方法点赞。

Web程序员不太可能用WebAssembly自身的*文本格式*语言来编写代码，因为从某种高级语言（如C或Rust）进行编译是一个极具吸引力的选择。相比之下，编译器编写者可能会发现，在*文本格式*语言提供的细粒度层面上工作会更有效率。

关于WebAssembly实现接近原生速度的目标，人们已经谈论了很多。但随着JavaScript的JIT编译器不断改进，以及适合优化的方言（如TypeScript）的出现和演进，JavaScript也可能达到接近原生速度。这是否意味着WebAssembly是徒劳的努力？我认为并非如此。

WebAssembly解决了计算领域的另一个传统目标：代码复用。即使是简短的*hstone*示例也表明，用合适的语言（如C）编写的代码可以轻松转换为WebAssembly模块，并且能与JavaScript代码良好配合——JavaScript代码是连接Web上多种技术的胶水。因此，WebAssembly是一种吸引人的方式，可用于复用遗留代码并拓宽新代码的使用范围。例如，一个最初作为桌面应用编写的高性能图像处理程序，也可能在Web应用中发挥作用。此时，WebAssembly便成为一条有吸引力的复用路径。（对于计算密集型的新的Web模块，WebAssembly是一个可靠的选择。）我的直觉是，WebAssembly将因其在复用和性能两方面的优势而蓬勃发展。

*信号*会中断正在执行的程序（*进程*），以通知它某些异常事件：

```
中断 +---------+
来自程序外部的信号----------->| 进程 |
                              /        \
                             +---------+
例如，来自键盘的 Control-C
```

信号使用整数值作为标识符，并配有符号常量（如`SIGKILL`）以便于引用。当进程被信号中断时，它可以选择忽略该中断，或以某种适合程序的方式处理它。然而，有些信号是无法忽略的，特别是`SIGKILL`（终止）和`SIGSTOP`（暂停）。

操作系统例程经常使用信号来通知进程发生了异常情况。例如，如果某个进程内存耗尽，操作系统例程会通过信号进行通知。设计用于处理信号的程序通常采用以下两种方式之一：

* 程序请求忽略该信号。回想一下*basicFork*程序（参见清单7-1），其中包含对`signal`函数的调用：

```c
signal(SIGCHLD, SIG_IGN); /** 防止子进程变成永久僵尸 **/
```

该调用请求忽略`SIGCHLD`信号——当子进程终止时，系统会向父进程发送此信号。这样做的目的是防止父进程在子进程之前终止时，子进程变成永久的*僵尸*进程。

* 程序提供一个*信号处理函数*作为回调函数，当指定的信号发生时，该函数会被自动调用。例如，通过在启动程序的终端窗口中按下Control-C，可以向进程发送`SIGINT`（*中断*）信号。也许用户不小心按下了Control-C：程序可以通过询问用户是否确认应停止正在运行的程序来处理该信号。

信号库的核心是传统的`signal`函数，但现在的实践更倾向于使用较新的`sigaction`函数。`signal`函数在不同平台甚至不同操作系统版本上的行为可能有所不同。接下来的代码示例使用了行为更规范的`sigaction`函数，该函数作为POSIX标准中`signal`的替代品被引入。

### 8.7 软件库

软件库是一种历史悠久、简单且明智的代码复用方式，通过提供新功能来扩展 C 语言。本节将解释如何从头构建此类库，并使其易于被客户端使用。尽管两个示例库针对的是 Linux，但创建、发布和使用这些库的步骤在本质上同样适用于其他类 Unix 系统。

有两个示例客户端（一个用 C 语言编写，另一个用 Python 编写）用于访问这些库。C 语言客户端能够访问用 C 语言编写的库并不令人意外，但 Python 客户端则突显了用 C 语言编写的库可以为其他语言的客户端提供服务。

计算机系统（尤其是 Linux）通常有两种类型的库：

*   **静态库**（*库归档文件*）在编译过程的链接阶段被嵌入到静态编译的客户端（例如，用 C 或 Rust 编写的客户端）中。实际上，每个客户端都拥有该库的一份独立副本。如果库需要修订（例如修复一个 bug），静态库的一个显著缺点就会显现出来——每个库客户端现在都必须重新链接到修订后的静态库。接下来介绍的动态库则避免了这一缺点。

*   **动态库**（*共享库*）在静态编译的客户端程序的链接阶段被标记，但客户端程序和库代码在运行时之前保持不连接状态——库代码并未嵌入到客户端中。在运行时，系统的动态加载器会将共享库与正在执行的客户端连接起来，无论该客户端是来自 C 这样的静态编译语言，还是 Python 这样的动态编译语言。因此，动态库可以在不打扰客户端的情况下进行更新。最后，多个客户端可以共享同一份动态库副本。

通常，动态库比静态库更受青睐，尽管这会带来复杂性和性能上的代价。以下是创建和发布这两种类型库的初步概览：

1.  库的源代码被编译成一个或多个目标模块，这些模块可以打包成一个库，并链接到可执行的客户端。

2.  目标模块被打包成一个单一文件。对于静态库，标准扩展名是 `*.a`（代表“archive”，归档文件）。对于动态库，扩展名是 `*.so`（代表“shared object”，共享对象）。两个示例库具有相同的功能，分别以文件 `libprimes.a`（静态）和 `libshprimes.so`（动态）的形式发布。前缀 `lib` 是这两种库的标准命名方式。

3.  库文件被复制到一个标准目录中，以便客户端程序能够轻松地访问该库。无论是静态库还是动态库，一个典型的位置是 `/usr/lib` 或 `/usr/local/lib`；其他位置也是可能的。

构建和发布每种类型库的详细步骤即将介绍。不过，首先应该介绍一下这两个库中的 C 函数。

### 8.7.1 库函数

这两个示例库由相同的五个 C 函数构建而成，其中四个是 `extern` 函数，因此客户端程序可以访问它们。第五个函数是其他四个函数中的一个工具函数，它是 `static` 的，因此只能被同一文件中定义的四个 `extern` 函数访问。这些库函数是基础性的，以各种方式处理质数。所有函数都期望无符号（非负）整数值作为参数：

## 清单 8-11

一个信号处理程序

```c
#include 
#include 
#include 
#include 
#define MaxLoops 500
void cntrlC_handler(int signum) { /** 回调函数：int 参数，void 返回 **/
fprintf(stderr, "\n\t 正在处理信号 %i\n", signum);
int ans = 1;
printf("确定要退出吗 (1 = 是, 0 = 否)? ");
scanf("%i", &ans);
if (1 == ans) exit(EXIT_SUCCESS);
}
void main() {
/** 设置一个信号处理函数。 **/
struct sigaction current;
sigemptyset(&current.sa_mask);       /* 清空信号集 */
current.sa_flags = 0;                /* 启用设置 sa_handler，而非 sa_action */
current.sa_handler = cntrlC_handler; /* 指定一个处理函数 */
sigaction(SIGINT, &current, NULL);   /* Control-C 是一个 SIGINT 信号 */
int i;
for (i = 0; i < MaxLoops; i++) {
printf("数羊 %i...\n", i + 1);
sleep(1);
}
}
```

`signals` 程序（参见清单 8-11）介绍了基本的信号 API。以下是该程序如何处理 `SIGINT` 以及为何这样做的概述：

*   `main` 函数包含一个冗长的循环，打印从 1 到 `MaxLoops`（当前设置为 500）的整数值。每打印一个值后，程序会休眠一秒钟。用户很可能会通过 Control-C 从命令行终止此程序。

*   在 `main` 函数的开头，为 `SIGINT` 注册了一个*信号处理函数*，键盘上的 Control-C 可以生成该信号。程序对 `SIGINT` 的默认响应是终止。

*   信号处理函数 `cntrlC_handler` 可以有任何名称，但应返回 `void` 并接受一个 `int` 参数，即信号编号。（`SIGINT` 的整数值恰好是 2。）此信号处理函数会提示用户确认：如果用户确认，程序退出；否则，程序继续像之前一样运行。

要使用 `sigaction` 函数记录信号处理函数，程序首先使用 `struct sigaction` 类型的实例来设置相关信息。在此示例中，首先清空进程的*信号集*；相关字段是 `sa_mask`，其地址被传递给库函数 `sigemptyset`。通常，子进程可能从父进程继承信号行为，因此清空信号集可以清除这些继承。在此例中，调用 `sigemptyset` 只是为了说明 API 的细节。

可以向 `sigaction` 函数注册两种不同的回调类型：一种接受单个参数（信号编号），另一种接受三个参数（信号编号以及指向两个不同结构的指针，这些结构包含关于当前进程状态与信号相关的信息）。初始化

```c
current.sa_flags = 0; /* current 是一个 struct sigaction 实例 */
```

是为了使用两种回调中较简单的一种而进行的设置：

```c
current.sa_handler = cntrlC_handler; /* cntrlC_handler 是单参数回调 */
```

如果改用 `sa_action` 字段，那么 `sa_flags` 字段将指示哪些信号信息是感兴趣的。

用于设置所需信号处理动作的 `sigaction` 函数接受三个参数：

```c
sigaction(SIGINT, &current, NULL);
```

第一个参数是信号编号，此处为 `SIGINT`。第二个参数是指向*新*信号处理动作的指针，最后一个参数是指向*先前*动作的指针，可以通过非 `NULL` 指针保存该动作以便后续恢复。在此示例中，旧动作未被保存：第三个参数是 `NULL`。每个*动作*通过设置 `struct sigaction` 类型实例中的字段来指定。

## 清单 8-12

`signals` 程序的示例运行

```
% ./signals                              ## 在 Windows 上，去掉 ./
数羊 1...
数羊 2...
^C                                         ## 第一次 Control-C
正在处理信号 2
确定要退出吗 (1 = 是, 0 = 否)? 0 ## 恢复执行
数羊 3...
数羊 4...
^C                                         ## 第二次 Control-C
正在处理信号 2
确定要退出吗 (1 = 是, 0 = 否)? 1 ## 终止
%
```

`signals` 程序的示例运行（参见清单 8-12）证实了信号处理按预期工作。循环开始时，用户按下 Control-C，然后用户响应 0，这意味着*继续*。因此循环继续进行。在第二次按下 Control-C 并得到用户响应 1（意味着*终止*）后，程序结束。

信号是一种强大且广泛使用的机制，不仅用于用户/程序交互，也用于进程间通信。例如，`kill` 函数

```c
int kill(pid_t pid, int signum)
```

可以被一个进程用来终止另一个进程或进程组。如果 `kill` 函数的第一个参数大于零，则该参数被视为目标进程的 *pid*；如果参数为零，则该参数标识信号发送者所属的*进程组*。通过终止一组进程，可以实现多进程应用程序（如 Web 服务器）的优雅关闭。`kill` 的第二个参数可以是标准信号编号（例如，`SIGTERM` 可以终止进程但可以被阻塞，而 `SIGKILL` 终止进程且无法被阻塞），也可以是 0，这将使对 `signal` 的调用变为查询第一个参数中的 *pid* 是否确实有效。

较旧的 `signal` 函数仍被广泛使用，并在遗留代码中占主导地位。值得重申的是，`sigaction` 替代方案是更推荐的前进方向。

## 8.7.1 库函数

*   `is_prime` 函数测试其单个参数是否为质数。
*   `are_coprimes` 函数检查其两个参数的最大公约数（`gcd`）是否为 1，这定义了互质关系。
*   `prime_factors` 函数列出其参数的质因数。
*   `goldbach` 函数期望一个大于等于 4 的偶数值，并列出两个质数，它们的和等于该参数；可能存在多个求和数对。该函数以 18 世纪的数学家克里斯蒂安·哥德巴赫命名，他提出的“每个大于 2 的偶数都可以表示为两个质数之和”的猜想，至今仍是数论中未解决的最古老问题之一。

`are_coprimes` 函数调用的 `static` 工具函数 `gcd` 位于已部署的库文件中，但该函数在其所在文件之外不可访问；因此，库客户端无法直接调用 `gcd` 函数。

### 8.7.2 库源代码和头文件

头文件`primes.h`为每个库中的四个 `extern` 函数提供了声明。这样的头文件也可以作为工具（例如 Rust 的`bindgen`工具）的输入，使其他语言的客户端能够访问 C 库。以下是`primes.h`头文件的内容：

```
/** 头文件 primes.h：函数声明 **/
extern unsigned is_prime(unsigned);
extern void prime_factors(unsigned);
extern unsigned are_coprimes(unsigned, unsigned);
extern void goldbach(unsigned);
```

像往常一样，这些声明通过指定每个函数的调用语法来充当接口。为了方便客户端，文本文件`primes.h`可以存储在 C 编译器搜索路径中的某个目录下。典型的位置是`/usr/include`和`/usr/local/include`。

以下是`primes.c`的库源代码：

```
#include <stdio.h>
#include <limits.h>

extern unsigned is_prime(unsigned n) {
    if (n < 2) return 0;            /* 2 和 3 是质数 */
    if (0 == (n % 2) || 0 == (n % 3)) return 0; /* 2 或 3 的倍数不是质数 */
    /* 检查 n 是否不是其他值 (>2) 的倍数 */
    for (unsigned i = 5; (i * i) <= n; i += 6) {
        if (0 == (n % i) || 0 == (n % (i + 2))) return 0;
    }
    return 1;
}

extern void prime_factors(unsigned n) {
    if (n < 2) {
        printf("只有 >= 2 的数才有质因数：%i 没有。\n", n);
        return;
    }
    /* 打印 2 的因数个数 */
    while (0 == (n % 2)) {
        printf("%i ", 2);
        n /= 2;
    }
    /* 打印其他质因数 */
    for (unsigned i = 3; (i * i) <= n; i += 2) {
        while (0 == (n % i)) {
            printf("%i ", i);
            n /= i;
        }
    }
    /* 如果 n 本身是质数且大于 2 */
    if (n > 2) printf("%i", n);
}

/* 工具函数：最大公约数 */
static unsigned gcd(unsigned n1, unsigned n2) {
    while (n1 != 0) {
        unsigned n3 = n1;
        n1 = n2 % n1;
        n2 = n3;
    }
    return n2;
}

extern unsigned are_coprimes(unsigned n1, unsigned n2) {
    return 1 == gcd(n1, n2);
}

extern void goldbach(unsigned n) {
    /* 输入错误 */
    if ((n < 4) || (n % 2 != 0)) {
        printf("数字必须 > 2 且为偶数：%i 不符合条件。\n", n);
        return;
    }
    /* 两个简单情况：4 和 6 */
    if ((4 == n) || (6 == n)) {
        printf("%i = %i + %i\n", n, n / 2, n / 2);
        return;
    }
    /* 对于 n >= 8：许多数有多种可能性 */
    unsigned i;
    for (i = 3; i < (n / 2); i++) {
        if (is_prime(i) && is_prime(n - i)) {
            printf("%i = %i + %i\n", n, i, n - i);
            /* 如果只需要一对，将此处替换为 break */
        }
    }
}
```
代码清单 8-13 库函数

这五个函数（见代码清单 8-13）是构建库的素材。这两个库源自完全相同的源代码，而头文件`primes.h`是两个库的 C 语言接口。

### 8.7.3 构建库的步骤

构建并发布静态库与动态库的步骤在细节上略有不同。静态库仅需三步，而动态库只需多两步。构建动态库时增加的步骤，体现了动态方法所带来的额外灵活性。

库源文件`primes.c`被编译成一个目标模块。以下是命令，其中百分号仍为系统提示符，双井号用于引入我的注释：

```
% gcc -c primes.c ## 第一步 静态库
```

这将生成二进制文件`primes.o`，即目标模块。标志`-c`表示仅编译。下一步是使用 Linux 的`ar`工具将目标模块归档：

```
% ar -cvq libprimes.a primes.o ## 第二步 静态库
```

三个标志`-cvq`分别是“创建”、“详细”和“快速追加”的缩写，用于在需要向归档中添加新文件时使用。前缀`lib`是标准做法，但库名可以任意指定。当然，库的文件名必须唯一以避免冲突。

归档文件已准备好发布：

```
% sudo cp libprimes.a /usr/local/lib ## 第三步 静态库
```

现在，客户端可以访问该静态库了，后续将给出示例。（包含`sudo`是为了确保将文件复制到`/usr/local/lib`时具有正确的访问权限。）

动态库同样需要一个或多个目标模块进行打包：

```
% gcc primes.c -c -fpic ## 第一步 动态库
```

新增的标志`-fpic`指示编译器生成位置无关代码，这是一种无需加载到固定内存位置的二进制模块。这种灵活性在包含多个动态库的系统中至关重要。生成的目标模块比静态库生成的略大。

以下是从目标模块创建单个库文件的命令：

```
% gcc -shared -Wl,-soname,libshprimes.so -o libshprimes.so.1 primes.o ## 第二步 动态库
```

标志`-shared`表示该库是共享（动态）库，而非静态库。`-Wl`标志引入一系列编译器选项，其中第一个选项设置了动态库所需的`soname`。`soname`首先指定库的逻辑名称 (`libshprimes.so`)，然后在`-o`标志后指定库的物理文件名 (`libshprimes.so.1`)。其目标是保持逻辑名称不变，同时允许物理文件名随新版本变化。在此示例中，物理文件名`libshprimes.so.1`末尾的 1 代表该库的第一个版本。逻辑文件名和物理文件名可以相同，但最佳实践是使用不同的名称。客户端通过逻辑名称（本例中为`libshprimes.so`）访问库，稍后将对此进行说明。

下一步是通过将共享库复制到适当的目录（例如，再次使用`/usr/local/lib`）来使其易于被客户端访问：

```
% sudo cp libshprimes.so.1 /usr/local/lib ## 第三步 动态库
```

现在，在共享库的逻辑名称 (`libshprimes.so`) 与其完整的物理文件名 (`/usr/local/lib/libshprimes.so.1`) 之间建立一个符号链接。以下命令以`/usr/local/lib`为工作目录：

```
% sudo ln --symbolic libshprimes.so.1 libshprimes.so ## 第四步 动态库
```

逻辑名称`libshprimes.so`不应更改，但符号链接的目标 (`libshprimes.so.1`) 可以根据需要更新，以用于修复错误、提升性能等的新库实现。

最后一步（预防性措施）是调用`ldconfig`工具，该工具配置系统的动态加载器。此配置确保加载器能够找到新发布的库：

```
% sudo ldconfig ## 第五步 动态库
```

现在，动态库已准备好供客户端使用，包括接下来的两个示例客户端。

### 8.7.4 一个 C 语言客户端示例

这个 C 语言客户端示例是程序`tester`，其源代码以两个`#include`指令开头：

```
#include <stdio.h>    /* 标准输入/输出函数 */
#include <primes.h>   /* 我的库函数 */
```

两个头文件都位于编译器的搜索路径上（对于 `primes.h`，目录为 `/usr/local/include`）。如果没有这个 `#include`，编译器会像往常一样抱怨缺少诸如 `is_prime` 和 `prime_factors` 等函数的声明。顺便提一下，`tester` 程序的源代码在测试这两个库时完全不需要更改。

相比之下，库的源文件 (`primes.c`) 以这些 `#include` 指令开头：

```
#include 
#include 
```

需要头文件 `math.h`，因为库函数 `prime_factors` 调用了标准库 `libm.so` 中的数学函数 `sqrt`。

作为参考，清单 8-14 是 `tester` 程序的源代码。

```
#include 
#include 
int main() {
/* is_prime */
printf("\nis_prime\n");
unsigned i, count = 0, n = 1000;
for (i = 1; i <= n; i++) {
if (is_prime(i)) {
count++;
if (1 == (i % 100)) printf("以 1 结尾的素数示例: %i\n", i);
}
}
printf("从 1 到 1000 范围内有 %i 个素数。\n", count);
/* prime_factors */
printf("\nprime_factors\n");
printf("12 的质因数: ");
prime_factors(12);
printf("\n");
printf("13 的质因数: ");
prime_factors(13);
printf("\n");
printf("876,512,779 的质因数: ");
prime_factors(876512779);
printf("\n");
/* are_coprimes */
printf("\nare_coprime\n");
printf("%i 和 %i 互质吗？ %s\n",
21, 22, are_coprimes(21, 22) ? "是" : "否");
printf("%i 和 %i 互质吗？ %s\n",
21, 24, are_coprimes(21, 24) ? "是" : "否");
/* goldbach */
printf("\ngoldbach\n");
goldbach(11);  /* 错误 */
goldbach(4);   /* 小偶数 */
goldbach(6);   /* 另一个 */
for (i = 100; i <= 150; i += 2) goldbach(i);
return 0;
}
清单 8-14
一个 C 语言客户端示例
```

在将 `tester.c` 编译成可执行文件时，难点在于链接标志的顺序。回想一下，两个示例库都以前缀 `lib` 开头，并且各有其常用扩展名：静态库 `libprimes.a` 使用 `.a`，动态库 `libshprimes.so` 使用 `.so`。在链接规范中，前缀 `lib` 和扩展名会被省略。链接标志以 `-l`（小写 L）开头，编译命令可以包含任意数量的链接标志。以下是 `tester` 程序的完整编译命令，以使用动态库为例：

```
% gcc -o tester tester.c -lshprimes -lm
```

第一个链接标志标识库 `libshprimes.so`，第二个链接标志标识标准数学库 `libm.so`。

链接器是懒惰的，这意味着链接标志的顺序很重要。例如，颠倒链接规范的顺序会产生编译时错误：

```
% gcc -o tester tester.c -lm -lshprimes ## 危险！
```

链接到 `libm.so` 的标志在前，但 `tester` 程序中没有显式调用此库中的任何函数；因此，链接器不会链接到 `math.so` 库。对 `sqrt` 库函数的调用仅发生在 `libshprimes.so` 库的 `prime_factors` 函数中。编译 `tester` 程序时产生的错误是：

```
primes.c: 对 'sqrt' 的未定义引用
```

因此，链接标志的顺序应通知链接器需要 `sqrt` 函数：

```
% gcc -o tester tester.c -lshprimes -lm ## -lshprimes 在前
```

链接器在 `libshprimes.so` 库中发现了对库函数 `sqrt` 的调用，因此会执行到数学库 `libm.so` 的适当链接。还有一种更复杂的链接选项支持任意的链接标志顺序；不过，在这种情况下，合理安排链接标志的顺序也同样简单。

以下是运行 `tester` 客户端的一些输出：

```
is_prime
以 1 结尾的质数示例：101
以 1 结尾的质数示例：401
...
1 到 1000 范围内共有 168 个质数
prime_factors
12 的质因数：2 2 3
13 的质因数：13
876,512,779 的质因数：211 4154089
are_coprime
21 和 22 互质吗？是
21 和 24 互质吗？否
goldbach
数字必须大于 2 且为偶数：11 不符合条件。
4 = 2 + 2
6 = 3 + 3
...
32 = 3 + 29
32 = 13 + 19
...
100 = 3 + 97
100 = 11 + 89
```

对于 `goldbach` 函数，即使是一个相对较小的偶数值（例如 18），也可能有多对质数之和等于它（本例中为 5 + 13 和 7 + 11）。这些多对质数正是导致哥德巴赫猜想证明复杂化的因素之一。

### 8.7.5 一个 Python 客户端示例

与 C 语言不同，Python 不是一种静态编译语言，这意味着 Python 客户端示例必须访问 `primes` 库的动态版本而非静态版本。为此，Python 提供了多种模块（标准模块和第三方模块）来支持外部函数接口（FFI），该接口允许用一种语言编写的程序调用另一种语言编写的函数。Python 的 `ctypes` 是一个标准且相对简单的 FFI，它使 Python 代码能够调用 C 函数。

任何 FFI 都面临挑战，因为接口语言的数据类型不太可能完全相同。例如，primes 库使用了 C 语言的 `unsigned int` 类型，而 Python 没有这种类型；`ctypes` FFI 将 C 语言的 `unsigned int` 映射为 Python 的 `int`。在 primes 库发布的四个 `extern` C 函数中，有两个函数在 Python 中通过显式的 `ctypes` 配置表现更佳。

C 函数 `prime_factors` 和 `goldbach` 的返回类型为 `void`，但 `ctypes` 默认将 C 语言的 `void` 替换为 Python 的 `int`。当从 Python 代码调用时，这两个 C 函数会从栈中返回一个随机（因此是无意义的）整数值。不过，可以配置 `ctypes` 让这些函数返回 `None`（Python 的空类型）。以下是 `prime_factors` 函数的配置：

```
primes.prime_factors.restype = None
```

类似的语句用于处理 `goldbach` 函数。

以下交互式会话（在 Python3 中）展示了 Python 客户端与 `primes` 库之间的接口非常直接：

```
>>> from ctypes import cdll
>>> primes = cdll.LoadLibrary("libshprimes.so") ## 逻辑名称
>>> primes.is_prime(13)

>>> primes.is_prime(12)

>>> primes.are_coprimes(8, 24)

>>> primes.are_coprimes(8, 25)

>>> primes.prime_factors.restype = None
>>> primes.goldbach.restype = None
>>> primes.prime_factors(72)
2 2 2 3 3
>>> primes.goldbach(32)
32 = 3 + 29
32 = 13 + 19
```

primes 库中的函数仅使用了一种简单的数据类型 `unsigned int`。如果这个 C 库使用了诸如结构体之类的复杂类型，并且结构体指针被传递给库函数或从库函数返回，那么使用比 `ctypes` 更强大的 FFI 可能更有利于 Python 和 C 之间的平滑接口。尽管如此，`ctypes` 示例表明，Python 客户端可以使用 C 语言编写的库。事实上，用于科学计算的流行 NumPy 库就是用 C 语言编写的，然后通过高级 Python API 暴露出来。

## 8.8 下一步是什么？

这是一本关于一门大语言的小书——不是指体积大，而是指它在整个计算领域的影响力。C 语言是一门非常小巧的语言，可以轻松访问大量的标准库和第三方库。随着库的改进，C 语言也变得更好。

C 语言有其独特之处，也带来了挑战。也许最大的挑战是内存泄漏：程序显式分配或通过库函数间接获取的堆存储必须`显式`释放，而分配后忘记释放是很容易发生的。更好的 API 和诸如`valgrind`（`https://valgrind.org`）之类的工具可以应对这一挑战。OpenSSL API 展示了最佳实践：该 API 包含一系列`free`函数，这些函数会执行任何所需的嵌套释放操作。C 语言让程序员贴近机器，这种亲密性要求在使用动态存储的代码中具备特别的纪律性。

尽管年代久远，C 语言仍具有现代语言的外观和感觉，并强调关注点分离：接口描述，特别是函数的调用语法；实现则通过提供适当的操作细节来定义。一旦发布，接口应保持不变，因为它代表了与程序员之间的契约；相比之下，实现可以更改以修复错误、提升性能等。

标准 C 库函数在设计上极简，因此是程序员的指南。回想一下`write`函数，它需要三个参数：写入位置、写入内容以及写入的字节数。没有格式化标志或数据类型说明。如果需要这些功能，可以使用更高级的 I/O 函数。

C 语言几乎可以与任何其他编程语言交互。尽管如此，C 语言是否可能失去其作为编程领域`通用语言`的地位？什么会取代 C 语言？C 语言作为主导的系统语言，同时也适用于应用程序，这使其成为扮演这一角色的自然选择。难道标准系统库，更不用说操作系统内核，要用其他语言重写吗？C 语言结合了两个使其成为理想系统语言的特点：C 语言拥有高级语法，有助于编写清晰、模块化的代码；同时 C 语言贴近底层，这有助于提高效率。

那么，接下来呢？代码示例可从 GitHub（`https://github.com/mkalin/cbook.git`）获取。它们足够简短，便于探索、调整和改进。

索引

## A
访问权限，地址运算符，亚马逊公钥 API，应用程序，参数，`avg` 函数，格式化字符串 `printf` 函数，`syscall` 函数，`SYS_chmod` 函数，工具 `varArgs` 程序，算术运算符，数组，数组程序，`for` 循环，方括号，ASCII，字节，`asm.js`，汇编，可调用块，AT&T 版本，`char` 和 `msg`，代码段，`hi` 程序，整数值，标签，空终止符，优化，`printf` 函数，`puts` 参数，斜杠，翻译，汇编语言，断言，非对称方法，`Autoreg` 程序。

## B
`BasicFork` 程序，二进制信号量，BIO 库，位运算符，算术移位，位级表示，4 字节整数，编译器，补码运算符，字节序，`ByteSize` 程序，`B` 函数，整数地址，右移，移位运算符，块，布尔运算符。

## C
按值调用，被调用函数，调用帧，调用程序，调用与返回，控制流，`return` 语句，返回调用者，C 与 WebAssembly 优势，`asm.js`，C、C++ 代码复用，Collatz 猜想，计算密集型任务，Emscripten 工具链，`hstone` 函数，JavaScript，接近原生速度，生产级示例，`rust`——三种语言，文本格式语言，CA 的数字签名，强制类型转换操作，C 编译器，证书颁发机构 (CA)，担保，C 函数，子进程，Chrome 的 JavaScript 控制台，C 语言，清理函数，清理组，C 库，`Cline` 程序，命令行参数 `argc` `argv`，`main` 函数，程序，运行，用法部分，编译过程，并发，并发程序，连接组，消费者程序，控制结构，`break` 语句，`case` 语句，类别，条件表达式，`do while` 循环，控制流，`for` 循环，`if else` 结构，无限循环，`init` 部分，`puts` 语句，`scanf` 函数，直线执行，`switch` 结构，测试程序，`while` 循环，临界区，密码套件，`Curl` 命令行工具，`Curl` 工具，`C` *vs*. `C++`，`cwSSLutils.c`。

## D
数据类型，死锁，代码分析，并发程序，实验，`grab_locks` 函数，主线程，多线程，输出，线程，死锁检测模块，调试网络应用，解引用运算符，数字证书，数字签名，动态库。

## E
`empId` 程序，`empId2` 程序，Emscripten 工具链，加密/解密，枚举，`Environ` 程序，事件驱动型 Web 服务器，`fifoReader` 读取操作，`select` 函数，`selectStdin` 程序，`webserver` 程序，Exec 系列函数，参数格式，子进程，`cline` 程序，`execing` 程序，`execle`，`execv`，打印的 pid 值，返回值，`Execing` 程序，退出程序。

## F
`fcntl` 函数，`fifoReader` 程序，`fifoWriter` 程序，文件描述符，文件锁定 API，熟悉的文件描述符，消费者程序，Linux，生产者程序，竞态条件，共享文件，标准 I/O 库，浮点类型，基本挑战，近似相等性比较，`d2bconvert` 程序，`d2bconvert` 程序，十进制值，`FLT_EPSILON`，十六进制值，`printf` 语句，舍入程序，IEEE 754 类别，十进制值，非规格化值，指数，规格化值，示例值，特殊值，移位，浮点单元 (FPU)，Flynn 分类法，外部函数接口 (FFI)，分叉子进程，`Fork` 函数，基础，子进程，`echo` 进程，整数值，`pipe`，读取器，`pipeUN` 程序，读取器进程，返回值，`sleep` 进程，未命名管道，变量，写入器进程，`ftruncate` 函数，函数，函数体，声明，定义，头文件，`int`，库函数，`main` 函数，`add2` 程序，命令，`exec` 函数，可执行程序，`printf`，正统 C，重载，`void`。

## G
通用信号量，`getpid` 函数，GET 请求，Go 语言，`goldbach` 函数，Google 证书，`grab_locks` 函数，图形专用处理。

## H
堆碎片化，堆存储，`addl` 指令，分配方法，汇编代码，`calloc` 函数，编译器，C 语句，`free` 函数，`getname` 程序，`get_name2` 函数，`get_name3` 函数，`getname` 程序，库函数，`main` 函数，`malloc` 函数，`malloc` 程序，`movq`，括号，程序员，`realloc` 函数，栈管理，`sum_array` 函数，`sum_array` 例程，`sumArray` 程序，高级 I/O API，字节，代码段，`EOF`，`fdopen` 函数，`fopen` 函数，`fscanf`，整数值，`read` 函数，扫描函数，高级语言，`hstoneCL` 程序，HTTP 协议，HTTPS。

## I
`Init` 组，输入/输出 (I/O) 操作 API，缓冲区，字节，代码段，概念，设备，事件驱动，特性，文件，`fopen` 函数，`int` 值，`ioLL` 程序，`open` 和 `close` 函数，`open` 成功，`perror`，随机/非顺序文件，读取和写入，`read` 函数，重定向，系统级，`write` 函数，指令级并行，整数类型，汇编代码，基本，`bits`，`char` 类型，比较表达式，编译器，补码表示，相等运算符，浮点值，整数溢出，`print` 语句，简写，有符号，无符号，变量，国际化，进程间通信 (IPC)，文件锁定，消息队列，共享内存，中断服务例程 (ISR)，`ioRedirect` 程序。

## J, K
Java，JavaScript。

## L
库函数 `exit`，`getpid`，`lseek`，`mmap`，`pipe`，`sem_post`，`strcpy`，`wait`，Linux 系统，Linux 线程，`load_ssl` 函数，区域感知程序，区域设置与国际化，参数类别，`setlocale`，C 程序，日期，货币，`environ` 程序，`LC_MONETARY` 类别，`lconv` 结构体，带区域设置信息，库函数 `getenv`，`localeconv`，区域设置信息，`locMonetary` 程序，`setlocale` 函数，`strdup` 函数，系统管理员，系统函数，`locMonetary` 程序，`lseek` 函数。

## M
宏 `MaxTries`，内存地址空间，基于内存的竞态条件，内存泄漏，泄漏程序，`main` 函数，输出，`valgrind` 工具箱，`memreader` 程序，`memwriter` 程序，消息摘要，消息队列，FIFO 行为，整数类型，部分，`queue.h` 头文件，接收器，接收器程序，发送器，发送器程序，设置语句，符号常量，`miserSpend` 程序，命令行参数，主线程，多处理器机器，竞态条件，线程，`mkfifo` 函数，多维数组，地址，编译器，`for` 循环，索引语法，`int* nums`，`nums_table`，一维，传递副本，`print` 函数，`print_array`，子数组，`table` 数组，`table` 指针，`table` 程序，二维，多处理，缺点，早期 Web 服务器，分叉，竞态条件，标准库函数，`multiT` 程序，多线程程序，多线程，优势，死锁，缺点，可执行指令，`multiT` 程序，`pthread`，竞态条件，线程执行，互斥锁。

## N
嵌套堆存储分配，最佳实践，注意事项，`float` 元素，`free_all` 函数，`get_heap_struct` 函数，`heap_nums`，`heap_struct`，嵌套堆示例，`NULL` 参数，`sizeof(HeapStruct)` 函数，网络编程，协议栈，Nginx，非阻塞 I/O 特性，`mkfifo`，性能，`pipe`，`printf` 语句，`read` 操作，未完成进程，`NULL`，数据类型，比较，循环条件，`stdlib.h` 字符串，遍历，零，以 `NULL` 结尾的数组。

## O
面向对象语言，OpenSSL。

## P
并行，并行程序，父进程标识符 (ppid)，对等认证，`perror` 消息，`pipe` 函数，`pipeUN` 程序，指针，数组程序，`arrayPtr` 程序，`asm` 函数，解引用运算符，错误，堆存储，内联汇编代码，输出，指针参数，返回值，`safe_mult` 函数，排序结构体，技术，`while`，`POSIX`，后置递增运算符，前置递增运算符，进程级上下文切换，生产者程序，生产级多处理程序，程序堆区，`prog2files`，栈区，静态区，协议栈，`pthread_create` 函数，`pthread_join` 函数，`pthread_mutex`，`pthread_t`，公钥，Python，Python ctypes。

## Q
`qsort` 函数，澄清，`comp` 函数，比较语义，声明，函数名，`int`，Java，排序程序。

## R
竞态条件，接收器程序，`Reduce` 函数参数，条件，声明，调用，`main` 函数，指针函数，`reducer` 程序，`typedef` 函数，正则语言，正则表达式，检查员工 ID，C 库，`count`，`empId2` 程序，`empId` 程序，员工 ID，`grep`，`GroupCount` 值，`regcomp` 函数，`report_exit` 函数，请求/响应组。

## S
`saveSpend` 程序，账户，命令行参数，修复循环计数，部分，`pthread` API，`pthread_join`，`pthread_mutex`，单线程执行，启动函数，线程更新函数，`scanf` 函数，`scanPrint` 程序，安全哈希算法 1 (SHA-1)，安全套接字层 (SSL)，信号量，发送器程序，关注点分离模式，`setlocale` 函数，`setsockopt` 函数，共享内存，分配 API，`ByteSize`，字节，定义，库，基于内存的竞态条件，内存映射文件，`memreader`，`memwriter`，指针类型，程序通信，信号量，`shm_open` 和 `mmap`，大小参数，同步访问，`sigaction` 函数，`signal` 函数，信号处理程序，信号，SIMD 并行，架构与指令集，算术运算，C 语言中的属性说明符，并发程序，传统方法，`dataV1` 和 `dataV2`，向量，GPU，指令级并行，整数值，MMX 指令集，多处理/多线程程序，N 条指令，标准编译器，更简单的程序，汇编代码，单指令流多数据流 (SIMD)，套接字组，套接字 API，软件库，构建/发布 C 客户端，动态（共享）库，头文件，库函数，库源码，Linux 示例，C 客户端，示例 Python 客户端，静态库，源文件 `wcSSLutils.c`，静态库，存储类别，C 语言中的 `auto` 和 `register`，代码声明，`doubleup`，`doubleup` 作为 `extern`，`doubleup` 函数，`extern`，`extern` 和 `static`，`extern` 存储，`for` 循环，函数/变量，`int` 变量，ISR 生命周期，`main` 函数，`printf`，配置文件程序，`register` 说明符，作用域/可见性说明符，`extern`，`static` 说明符，静态变量，变量，`volatile` 限定符，`volatile` 限定符，字符串转换，`ato` 函数，编译器，`const` 限定符，`ctype.h`，非数字字符，`scanPrint` 程序，`stdlib.h` 文件，`str2num` 程序，`strto` 函数，结构体，添加标签，`BigNumsStruct`，`bigStruct` 程序，比较函数，数据类型，`Employee`，数组索引，数组顺序，括号，`printf`，`sortPtrs` 程序，存储，语法，`typedef`，符号链接，对称方法，`sysRead` 程序，`sysWrite` 程序。

## T
文本格式语言，基于线程的竞态条件，赋值运算符，临界区，不正确的交错，单线程/线程安全执行，静态变量，系统时钟，`typedef` 函数。

## U
无缓冲与缓冲 I/O，`fgetc`，`fgetc` 函数，`fread` 函数，`read` 和 `fgetc`，系统提供，联合体，Unix 类系统，`update` 函数。

## V
`verify_dc` 函数，`verifyEmp` 程序，`view_cert` 函数，`void` 数据类型，`main`，`some_function`，字符串，语法，`void*`，`void*` 数据类型。

## W, X, Y
`waitpid` 函数，`wcSSL.h` 文件，`wcSSL` 程序，WebAssembly，Web 客户端，基本 Web 客户端，文件 `get_connection.c`，文件 `web_client.c`，Google 主页，字符串，主机和端口，HTTP 起始行，`read` 操作，`socket` 和 `connect` 函数，源文件，工具函数，`while` 循环，`write` 函数，`Webserver` 程序，连接客户端，`curl` 工具，工具函数，核心工具，`get_response` 函数，`get_servsocket` 函数，`log_client` 函数，请求客户端，`select` 函数，`servutils2.c` 文件，Web 套接字协议，`withdraw` 函数，工作者进程，写入器进程。

## Z
僵尸进程，定义，`NULL` 参数，`pipeUN` 程序，保护方法，`wait` 函数。