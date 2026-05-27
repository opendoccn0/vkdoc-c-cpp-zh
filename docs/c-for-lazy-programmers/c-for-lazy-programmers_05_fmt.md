# 5. 循环、输入和 `char`

在本章中，我们将学习重复操作、输入以及与字符类型相关的内容。

## 键盘输入

考虑以下代码：

```
int ageInYears;
sout > ageInYears;
```

这段代码会打印关于年龄的询问，然后等待键盘输入。如果用户输入一个数字，该数字会被存储在`ageInYears`中。（其他任何输入都可能导致`ageInYears`的值为 0。）`ssin` ^(²⁵) 会等待你按下回车键后才处理输入，因此允许使用退格键。

`ssin`使用与`sout`相同的字体和光标；它们都是 SSDL 的一部分。

你可能已经注意到`<<`箭头的方向：使用`sout`时，箭头从值指向输出；使用`ssin`时，箭头从输入指向变量。

现在是介绍一种新的基本类型的好时机：`char`，即字符。字符的例子包括`'A'`和`'a'`（它们是不同的）、`'?'`、`'1'`、`' '`（空格字符）以及`'\n'`。下面是一些使用`char`变量的代码：

```
char answer;
sout > answer;
if (answer == 'y')
sout << "Are you *really* sure?\n";
```

你也可以使用`>>`来链式读取输入：

```
ssin >> firstThingReadIn
>> secondThingReadIn;
```

无论是读取`char`还是其他类型的数字，`ssin`都会跳过空白字符（空格、制表符和回车符）；因此你可以随意输入，用空格分隔，它都能处理。

示例 5-1 展示了一个示例程序，无论你如何回答，它都能找到侮辱你的方式。图 5-1 展示了一个示例会话。

![../images/477913_1_En_5_Chapter/477913_1_En_5_Fig1_HTML.jpg](img/477913_1_En_5_Fig1_HTML.jpg)

图 5-1：一次侮辱一个人，改变世界

```
//Program to insult the user based on input
//            -- from _C++ for Lazy Programmers_
#include "SSDL.h"
int main (int argc, char** argv)
{
int ageInYears = 0;
sout > ageInYears;
bool isOlder = (ageInYears >= 20);
//Seriously? Well, 20 *is* old if you're a computer program
if (isOlder) sout << "The truth is you are OLD.\n";
else         sout << "You're not old enough. Sorry, kid.\n";
sout << "Hit any key to end.\n";
SSDL_WaitKey ();
return 0;
}
示例 5-1：一个使用 ssin 的程序
```

### 防错指南

*   **你看到一串类似这样的错误信息** ^(²⁶)

    ```
    main.cpp: In function 'int main(int, char**)':
    main.cpp:11:39: error: no match for 'operator'} and 'int')
    sout 
    main.cpp:11:39: note:   no known conversion for argument 1 from 'std::istream' {aka 'std::basic_istream'} to 'int'
    In file included from /usr/include/c++/8/string:52,
    from /usr/include/c++/8/bits/locale_classes.h:40,
    from /usr/include/c++/8/bits/ios_base.h:41,
    from /usr/include/c++/8/ios:42,
    from /usr/include/c++/8/istream:38,
    from /usr/include/c++/8/sstream:38,
    from ../../external/SSDL/include/SSDL_display.h:26,
    from ../../external/SSDL/include/SSDL.h:27,
    from main.cpp:4:
    /usr/include/c++/8/bits/basic_string.h:6323:5: note: candidate: 'template std::basic_ostream& std::operator&, const std::__cxx11::basic_string&)'
    operator& __os,
    ^~~~~~~~
    ```

    然后还有整整几页的错误信息。祝你好运去解读它。

    这一切都源于一个错误：`ssin`语句中的`>>`方向搞反了。它本应是`ssin` **<<** `ageInYears`。编译器有时会感到困惑。

    如果你尝试`ssin >> "\n"`或其他不是变量的内容，也可能会收到一大波错误信息。

### 练习

1.  编写一个将华氏度转换为摄氏度的程序，使用公式 `C = (F-32)*(5/9)`。使其具有交互性，即询问用户要转换的温度。

2.  编写一个程序，根据用户输入的年龄或出生年份，判断你属于哪一代（`Z 世代`、`千禧一代`等）。你可以自行设定年龄范围。

3.  身体质量指数（BMI）可以告诉你是否偏重、偏瘦或处于正常范围。（它并不精确，但至少可以说服我奶奶，我不吃第二份也不会饿死。）

    官方范围如下：

    | 体重过轻 | 小于 18.5 |
    | --- | --- |
    | 正常体重 | 18.5–25 |
    | 超重 | 25–30 |
    | 肥胖 | 30+ |

    因此：编写一个程序来计算用户的 BMI。公式为

    *BMI = 体重（公斤）/ 身高（米）* ^(*2*)

    如果你所在的国家使用英制单位，你还需要以下信息：1 公斤 = 2.2 磅；1 米 = 39.37 英寸。

4.  让用户输入两个一位数，并返回它们的和。但这里有个变化：输入的数字是十六进制。在十六进制中，我们用`'A'`表示 10，`'B'`表示 11，`'C'`表示 12，以此类推，`'F'`表示 15。你可以以十进制形式给出结果。

5.  编写一个程序，询问用户两个时间（例如 1:06 或 12:19），并整齐地打印出时间差（例如 11:03 或 0:40，但不能是 13:0 或 -12:70）。

6.  在前一个例子中，不要询问用户两个时间，而是*测量*用户按下回车键的两个时间点，像这样获取当前系统时间：

    ```
    long long int myTime = time (nullptr);
    ```

    这会给你自 1970 年 1 月 1 日午夜以来的秒数（在我所知的系统上）。你需要`#include <ctime>`。

## `while` 和 `do-while`

程序可以在条件为真时*如果*执行某操作...或者可以在条件为真时*当*执行某操作。

下面是一个循环，用于确定一个数在被除以 10 之前可以除以多少次，直到得到 1。（如果你打印这个数，这等同于该数的位数。）

```
int digits = 0;
while (number > 1)    //当尚未达到 1 时
{
number /= 10;     //将其除以 10
digits += 1;      //位数加一！
}
```

用巴科斯-诺尔范式（BNF）表示，`while`语句是

> *while (* *<条件>* *)* *<操作>*

只要条件为真，`while`循环就会执行该操作。当条件不再为真时，循环结束，程序继续执行后续代码。

`while`有一个变体，除了它在*执行操作之后*才检查条件外，其他完全相同：`do-while`。它的 BNF 形式是

> *do* *<操作>* *while (* *<条件>* *)*

一个例子是

```
do
{
sout > answer;
}
while (answer != 'n' && answer != 'y');
// 当答案既不是 'n' 也不是 'y' 时，反复询问
if (answer == 'y')
...//开始行动！
```

这不能作为`while`语句工作

```
while (answer != 'n') ...
```

因为在你至少询问一次之前，你不知道`answer`是什么。

底线是，`do-while`至少执行一次操作（在测试条件之前），而`while`*可能*在采取任何操作之前就退出。我们通常使用`while`，但有时`do-while`正是我们需要的。因此，我们有了循环的黄金法则。

### 循环的黄金法则（版本 1）

如果你希望循环至少执行一次，请使用`do-while`。

如果循环执行零次是有意义的，请使用`while`。

### 使用 SSDL 的循环

关于 SSDL，有件事我之前没告诉你：它并不会在你每次绘制或输出文本时都更新屏幕。为了节省更新时间，它会将屏幕更新推迟到需要等待用户输入的时候，例如遇到`ssin`语句、`SSDL_WaitKey`或`SSDL_WaitMouse`时。下面这个循环本意是持续显示`"将鼠标移动到屏幕右半部分以结束程序。"`，直到你将鼠标移到右侧，但它实际上永远不会更新屏幕：

```
while (SSDL_GetMouseX() < WHERE_IT_IS)
{
SSDL_RenderClear ();
SSDL_SetCursor (0, 0);
sout << "将鼠标移动到屏幕右半部分以结束程序。";
}
```

SSDL 同样不会在等待用户输入之前检查那些会导致程序退出的操作——比如按下 Escape 键或点击窗口的关闭按钮。因此，上述代码也无法让你退出程序。

解决这两个问题的方法是一样的：调用`SSDL_IsQuitMessage`函数。它会更新屏幕，检查输入消息（鼠标点击、按键），并返回是否有退出命令。

```
while (! SSDL_IsQuitMessage () && SSDL_GetMouseX() < WHERE_IT_IS)
{
SSDL_RenderClear ();
SSDL_SetCursor (0, 0);
sout << "将鼠标移动到屏幕右半部分以结束程序。";
}
```

下面是一个经过调整、允许用户轻松退出的`do-while`循环，它源自之前的版本：

```
do
{
sout > answer;
}
while (!SSDL_IsQuitMessage () && answer != 'n' && answer != 'y');
```

### 额外内容

如果我们要求用户输入 1 表示“是”，输入 2 表示“否”，那无异于自曝其短，表明我们是与 1970 年代脱节的、对用户不友好的老古董，并且再也找不到工作了。（数字 2 和“否”有什么关系？）让用户记住 *“n”* 表示“否”要容易得多。

如果除了“是”和“否”之外还有更多选项——比如你的程序要操作文件，包括打开、保存和重命名——那么用字母（O、S 和 R）而不是数字来提供选项，仍然是**对用户友好**的做法。

如何让你的程序易于交互，是计算机科学的一个子领域——人机交互——的研究主题。

### `break` 和 `continue`

`break`意味着立即退出循环。下面是前面那个`while`循环的一个版本，这次使用了`break`。你来判断哪种方式更清晰。

```
while (SSDL_GetMouseX() < WHERE_IT_IS)
{
if (! isQuitMessage ()) break;
SSDL_RenderClear ();
SSDL_SetCursor (0, 0);
sout << "将鼠标移动到屏幕右半部分以结束程序。";
}
```

`continue`意味着跳过本次循环的剩余部分，直接回到循环顶部。我很少使用它。

一些编程风格专家对`break`和`continue`感到震惊。他们认为你应该能够通过查看循环的继续条件，立即明白循环在什么情况下可以结束——本质上，他们认为这些关键字降低了代码的清晰度。我认为他们关于清晰度至关重要的观点是正确的，但我不确定`break`是问题所在。当然，如果你的循环有 50 行那么长，在其中查找`break`会非常繁琐。但我认为解决方案不是编写 50 行长的循环。简单就是好。

### 防错指南

*   **程序无法结束，甚至无法强制终止程序**。你可能陷入了死循环，但如何重启呢？如果 Ctrl-C 不起作用，请尝试以下方法：
    *   Visual Studio：调试 ➤ 停止调试，或者点击窗口顶部附近的红色方形停止按钮。
    *   MinGW：使用任务管理器终止它。
    *   Unix：如果你连命令提示符都没有，请在命令窗口中按 Ctrl-Z 来获取它。

有两个命令可以帮助我们。`ps`列出活动进程：

```
        PID TTY          TIME CMD
        14972 pts/0    00:00:00 bash
        15046 pts/0    00:00:00 bash
        15047 pts/0    00:00:01 a.out
        15054 pts/0    00:00:00 ps
```

`kill -9` `<进程 ID>`的意思是“我试过了，但找不到优雅的方式来结束这个进程，所以直接杀掉它吧。”

`a.out`是我们想要杀死的进程，但如果我们通过像`runx`这样的脚本来运行它，我们也需要杀掉那个脚本。它很可能是最近的 shell 命令，某个名称中包含“sh”的命令。（杀错了可能会终止你的终端。哎呀。）这个命令会杀死它及其依赖进程`a.out`。

```
        kill -9 15046
```

*   **循环无限重复，且无法退出**。问题在于它没有检查退出消息。请将你的循环条件写成这样：

    ```
    while (! SSDL_IsQuitMessage () &&
        ...你想要检查的其他条件...  )
    ```

    或者，如果是`do-while`循环：

    ```
    do
    {
        ...
    }
    while (! isQuitMessage () && ...);
    ```

    思考一下你将在什么条件下退出循环。问题一定是这个条件从未被满足：

    ```
    int rectanglesDrawn = 0;
    while (!SSDL_IsQuitMessage () &&
           rectanglesDrawn < MAX_RECTANGLES)
    {
        SSDL_RenderDrawRect (...);
    }
    ```

    这个循环从未递增`rectanglesDrawn...`，所以无论你绘制了多少个矩形，循环都不会结束。应该加上这一行：

    ```
    ...
    rectanglesDrawn += 1;
    }
    ```

*   **循环无限重复，直到你退出**；或者它无限地执行你本希望只执行几次的操作。

*   **循环无限重复，或者该重复时却不重复**。当循环的条件组合比较复杂时，很容易搞混：

    ```
    do
    {
        if (isQuitMessage ()) break;
        sout > answer;
    }
    while (answer != 'n' || answer != 'y');
    ```

    这看起来可能没错，但实际上它说的是：当答案不是“是”*或者*不是“否”时，就继续循环。好吧，答案要么不是“是”，要么不是“否”！假设答案是“是”：那么“不是否”为真，所以循环继续。假设答案是“否”：那么“不是是”为真，所以循环继续。因此它会无限循环。

    解决方案是：当答案既不是“是”，*并且*也不是“否”时——即当答案是像`'7'`或`'X'`这样的无意义答案时——才继续循环。

    ```
    do
    {
        if (isQuitMessage ()) break;
        sout > answer;
    }
    while (answer != 'n' && answer != 'y');
    ```

### 练习

1.  制作你自己的音乐播放器：在屏幕底部附近放置标有“音乐开”和“音乐关”的按钮，当用户点击这些框时，相应地打开或关闭声音。

2.  编写一个程序，在你点击的任何位置绘制一个气泡。气泡的大小应取决于自上次鼠标点击以来经过的时间。请使用互联网查阅`SDL_GetTicks()`函数。

3.  更新上一章末尾的练习 1——隐藏物品游戏——以便用户可以按任意顺序点击隐藏物品。

4.  （较难；需要几何知识）考虑一个以某点为中心、端点距离该中心为“R”的三角形的周长。

    现在考虑如果它是一个正方形、五边形或具有 N 条边的图形（图 5-2）。当 N 很大时，周长会是什么样子？

    ![../images/477913_1_En_5_Chapter/477913_1_En_5_Fig2_HTML.png](img/477913_1_En_5_Fig2_HTML.png)

    图 5-2：练习 4 的多边形

    编写一个程序，给定某个 R，计算一个边数 N 很大的正 N 边形的周长。将该周长除以 2R。这个结果与你所知的 π 值有多接近？

## for循环

for循环是一种在某个范围内进行计数的循环。下面是一个简单的例子：

```cpp
for (int count=0; count < 10; count += 1)
    sout << ' ';         //打印这些数字，用空格分隔
```

其输出如下：

```
0 1 2 3 4 5 6 7 8 9
```

用巴科斯-诺尔范式表示，for循环的结构是：

> *for (* `<初始化>` *;* `<继续条件>` *;* `<增量>` *)*

> `<操作>`

让我们逐部分分析。

**初始化**部分——`int count=0`——在循环开始前执行。如你所见，你可以在其中声明变量。这些变量仅在循环内部可见。^(²⁷)

只要**继续条件**为真，循环就会继续执行。

每次循环结束时，即每次“迭代”后，C++ 会执行**增量**部分。这部分可以是任何操作，但通常用于递增索引变量（即我们用来计数的变量）。

计算机执行这些部分的顺序是：

1.  执行 `<初始化部分>`

2.  判断 `<继续条件>` 是否为真？若为假，则退出循环

3.  执行 `<操作>`

4.  执行 `<增量部分>`

5.  返回步骤 2

### 递增运算符

我们经常需要对变量加 1（或减 1）。C++ 为此提供了专门的运算符。以下是两个例子：

```cpp
++y; //将 y 加 1。这被称为“递增”。
--x; //将 x 减 1。这被称为“递减”。
```

大多数计算机都有内置的加 1 和减 1 指令——所以我们是在告诉编译器使用它们。这样做效率很高。

我们常在 for 循环中这样使用，例如：

```cpp
for (int count=0; count < 10; ++count)
    sout << count << '';
```

我们也可以使用递减运算符：

```cpp
for (int count=10; count > 0; --count) //倒计时，从 10 到 1...
    sout << count << '';
sout << "发射！\n";
```

你也可以按其他数值进行递增，尽管这不太常见：

```cpp
for (int count=2; count <= 8; count += 2) //2 4 6 8...
    sout << count << '';
sout << "我们该感谢谁呢？\n";
```

还有另一种类型的递增，称为“后置递增”，以及相应的后置递减。它看起来像这样：`count++`，而不是 `++count`。除非你将表达式放在等号右侧或作为函数参数，否则你不会注意到它们的区别。

前置递增：`Y = ++X` 意味着 `X = X+1; Y = X`。也就是说，先将 `X` 加 1，然后使用 `X` 的值（将其复制给 `Y`）。

后置递增：`Y = X++` 意味着 `Y = X; X = X+1`。也就是说，先使用 `X` 的值（将其复制给 `Y`），*然后*再将 `X` 加 1。

### 示例：计算平均数

假设你想计算用户输入的十个数字的平均数。我知道，这听起来很激动人心。但我们不能*一直*玩游戏；否则人们会认为编程太有趣了，从而付给我们更少的报酬。我的计划如下：

```
告诉用户我们要做什么
total = 0             //到目前为止，总数中还没有任何数字...
循环十次
    从用户那里获取一个数字
    将该数字加到 total 中
average = total/10.0  //使用浮点数除法，得到浮点数结果
                     //最好不要使用整数除法——还记得吗
                     //  在示例 3-3（绘制星形）中，我们的除法
                     //  结果一直显示为零...
打印 average
```

示例 5-2 将其转化为代码。

```cpp
//计算平均数的程序
//            -- 摘自《C++ 给懒惰的程序员》
#include "SSDL.h"

int main (int argc, char** argv)
{
    enum {MAX_NUMBERS = 10};
    // ... 省略部分代码 ...
    sout > number;
    total += number;
}

//打印平均数
double average = total / MAX_NUMBERS;
sout << "平均数是 " << average << "。\n";
sout << "按任意键结束。\n";
SSDL_WaitKey ();
return 0;
}
//示例 5-2
//一个使用 for 循环计算平均数的程序
```

关键字 `break` 和 `continue` 在 for 循环中的工作方式与在 while 和 do-while 循环中相同：

```cpp
int howMany = 0; //我们向 total 中添加了多少个数字？
for (int i = 0; i > number;
    if (number == NUMBER_THAT_SHOULD_BE_SKIPPED)
        continue;      //返回循环开始处
    if (number == NUMBER_THAT_MEANS_WE_SHOULD_END)
        break;          //立即退出循环
    total += number;
    ++howMany;
}
```

……出于清晰性的考虑，纯粹主义者同样不赞成使用它们。

至此，我们有了三种循环。你已经知道如何在 `while` 和 `do-while` 之间做出选择——即本章前面提到的“循环黄金法则”。那么 for 循环呢？

按照惯例和逻辑，当我们在某个范围内进行计数时——即我们知道计数的起点和终点时——我们使用 for 循环。因此，我们得到了最终的循环黄金法则。

### 循环黄金法则（最终版）

如果你事先知道要执行多少次，请使用 `for`。否则：

如果你希望循环至少执行一次，请使用 `do-while`。

如果循环执行零次也是合理的，请使用 `while`。

### 防错指南

*   **后续操作只执行一次，而非多次**。这是一个常见问题。例如：

    ```cpp
    //打印 2 的若干次幂的代码
    int product = 1;
    sout << "以下是 2 的若干次连续幂：";
    for (int i = 0; i <10; ++i)
        sout << product << '';
    product *= 2;
    ```

    我忘了加 {}。我原本以为代码会这样执行：

    ```
    for i 从 0 到 9
        打印 product
        将 product 乘以 2
    ```

    但实际上它执行的是：

    ```
    for i 从 0 到 9
        打印 product
        将 product 乘以 2
    ```

    解决方案：在编写代码时让编辑器自动缩进，从而发现此类错误。

*   ***没有*** **操作被重复执行。**

    ```cpp
    for (int i = 0; i < N; ++i);      //这个循环只打印了一个 *
        sout << '*';
    ```

    第一行末尾多了一个 `;`。

*   **你的循环多执行了一步。**

    ```cpp
    for (int i = 0; i <=4; ++i) ...
    ```

    最后一次循环时，`++i` 使得 `i` 等于 4。但如果你想要四个条目，你实际上得到了 5 个：0, 1, 2, 3, 4。解决方案：在条件中使用 `<`。为了确保范围正确，可以进行一次手动模拟。或者始终使用以下形式：

    ```cpp
    for (int i = 0; i < howManyTimes; ++i) ...
    ```

### 提示

for 循环几乎总是从 0 开始，并在继续条件中使用 `<` 而不是 `<=`：`i < howManyTimes`，而不是 `i <= howManyTimes`。

### 练习

1.  改编示例 3-3/示例 3-4（绘制星形），使其询问用户半径、中心点和顶点数——并使用循环而不是重复代码来绘制线条。

2.  编写一个程序，询问用户一个整数和要将其计算的幂次，并打印结果。

3.  编写一个类似示例 5-2 中求平均数程序的程序，但让它提供最大值而不是平均数。

4.  打印前 20 个平方整数：1, 4, 9, 16，依此类推。

5.  绘制某个函数（正弦函数是一个不错的选择）的图形。添加 X 轴和 Y 轴以及适当的标签。

6.  编写一个程序，询问用户 N 个时间（时间格式如 2:30），并求和得到总小时数和分钟数。

7.  编写一个程序，让用户猜一个数字（该数字可以是程序中的一个常量），并持续让用户猜测，直到用户用完机会（次数由你决定）或猜对为止。然后报告成功或失败。你需要一个布尔变量 `isSuccess`。

## `char` 与 `cctype`

示例 5-3 比较了两个输入字符。

```cpp
//Program to tell if two letters are in alphabetical order
//            -- from _C++ for Lazy Programmers_
#include "SSDL.h"

int main(int argc, char** argv)
{
    char char1, char2;
    sout > char1;
    sout > char2;
    if (char1  char2)
        sout << "They are in reverse order.\n";
    else
        sout << "They are identical.\n";

    SSDL_WaitKey();
    return 0;
}
//示例 5-3
//一个比较字符的程序
```

该程序大部分情况下能正常工作。但有一点奇怪的是，'a' 排在 'Z' 之后。不过，这正是计算机的思维方式：小写字母 a–z 排在大写字母范围之后。字符的精确排序规则于 1967 年确定，并由美国国家标准学会（ANSI）维护。完整的美国信息交换标准代码（ASCII）表见附录 C。

我更希望比较时忽略大小写。一种方法是：将其转换为大写。

```cpp
char myChar           = 'b';
char upperCaseVersion = myChar - 'a' + 'A';
```

这看起来有点奇怪，但……要得到 `'b'` 的大写版本，我们这样做：先减去 `'a'`。这自然得到差值 `1`。然后将这个 `1` 加到 `'A'` 上，就得到了 `'B'`。这种方法适用于任何小写字母。

如果我们不确定它是小写字母呢？我们可以用 `if` 语句来确保。

```cpp
if (myChar >= 'a' && myChar <= 'z') //它是小写——转换
    upperCaseVersion = myChar - 'a' + 'A';
else                                //它不是——保持不变
    upperCaseVersion = myChar;
```

这个功能非常有用，我们会反复用到。幸运的是，C 和 C++ 的设计者也这么认为。他们为我们提供了一套用于处理大小写及其他字符属性的函数；这些函数位于头文件 `<cctype>` 中。表 5-1 列出了其中几个；更多此类函数请参见附录 F。

表 5-1

一些关于大小写的有用函数

| 函数 | 说明 |
|---|---|
| `int islower(int ch);` | 返回 `ch` 是否为小写字母。（非字母字符不算小写） |
| `int isupper(int ch);` | 返回 `ch` 是否为大写字母。（非字母字符不算大写） |
| `int tolower(int ch);` | 返回 `ch` 的小写版本。如果 `ch` 不是字母，则返回 `ch` 本身 |
| `int toupper(int ch);` | 返回 `ch` 的大写版本。如果 `ch` 不是字母，则返回 `ch` 本身 |

这些函数在 C 语言（C++ 的前身）中就已存在。这解释了一个看起来奇怪的现象：我们处理的是字符，但类型却是 `int` 而非 `char`！嗯，从某种意义上说，字符就是整数，所以即使不是绝对清晰，这种做法也是可以接受的。

这些函数的另一个奇怪之处类似：`islower` 和 `isupper` 返回 `int`。它们不应该返回 `true` 或 `false` 吗？是的，但由于 C++ 将 `0` 解释为 `false`，其他整数都解释为 `true`，因此 `int` 也能胜任，如下代码片段所示：

```cpp
if (isupper (myChar))
    sout << "You have an upper-case letter.\n";
```

示例 5-4 使用 `toupper` 来比较字符，忽略大小写。

```cpp
//Program to tell if two letters are in alphabetical order,
// regardless of upper or lower case
//            -- from _C++ for Lazy Programmers_
#include <cctype>
#include "SSDL.h"

int main(int argc, char** argv)
{
    char char1, char2;
    sout > char1;
    sout > char2;
    if      (toupper(char1)  toupper(char2))
        sout << "They are in reverse order.\n";
    else
        sout << "They are identical.\n";

    SSDL_WaitKey();
    return 0;
}
//示例 5-4
//示例 5-3，使用真正的字母顺序而非简单的 ASCII 顺序
```

下面是一段不能完全正常工作的代码：

```cpp
sout  << "The upper-case version of '" << char1
      << "' is ' << toupper (char1) << ".'\n";
```

如果运行这段代码，输出结果会像这样：

```
The upper-case version of 'a' is '65.'
```

问题在于 `toupper` 返回的不是 `char` 而是 `int`——因此 `sout` 打印了那个 `int`。解决方法：强制类型转换。

```cpp
sout  << "The upper-case version of '" << char1
      << "' is '" << char (toupper (char1)) << ".'\n";
```

### 补充内容

到目前为止，我们已经见过这些类型：

`int` `double` `float` `bool` `char`

有些类型可以带有修饰符。例如，`long` `double` 比普通 `double` 拥有更多小数位；具体位数取决于编译器。`int` 前面可以加上关键字 `signed`、`unsigned`、`short`、`long` 或 `long long`（我猜“humongous”这个词已经被用了），例如 `unsigned long int`。可以想象，`short` 和 `long` 指的是数值能有多大。`int` 可以省略：`unsigned` `short` `x;` 或 `long` `y`。如果未指定，`int` 默认为 `signed`。

字面值上的后缀——例如“5.0`F`”或“42`U`”——用于告诉编译器“这是一个 `(f)loat`，不是 `double`”；“这是 `(u)nsigned`”；等等。后缀可以使用小写。

如果 `char` 未指定为 `signed` 或 `unsigned`，则由编译器自行决定。这通常无关紧要。`char` 的大小始终相同，允许有 2⁸ = 256 种可能性，这对于传统字符集来说绰绰有余。

`wchar_t`（“宽字符”）是一种更大的字符类型，用于 256 个字符不够用的情况，即用于国际字符。

如果你想知道 `int`、`long int` 等类型究竟能表示多大的数值，可以使用 `#include <climits>`，该头文件定义了各种类型的最大值和最小值常量。你可以使用 `sizeof` 获取其中一种类型的大小（以字节为单位）：`sizeof (int)` 或 `sizeof (myInt)`，其中 `myInt` 是一个 `int` 变量。

如果存储的值过大，它们会回绕：你不会得到一个过大的正数，而是得到一个负数。这几乎从来不是问题。如果是问题，请使用 `long int` 或 `long long int`。

有关基本类型的完整列表，请参见附录 D。

### 练习题

1.  编写一个程序，帮助你判断你刚刚看到的生物是仙女、巨魔、矮人、精灵还是其他魔法生物，假设你带着笔记本电脑进入了魔法森林。由你来选择每种生物的区别特征。一次会话可能像这样开始：

    ```
    Welcome to the Enchanted Forest.
    This creature you have seen:
    Does it have wings (Y/N)? Y
    ...
    ```

    用户应该能够输入 'y' 或 'Y' 以及 'n' 或 'N' 来回答。（如果用户输入了无意义的内容，你可以假定那表示“否”。）

## `switch`

考虑以下 `if` 语句，它用于打印一个字母是元音、半元音还是辅音。

```c
// 将字母分类打印为元音、半元音、辅音
if      (toupper (letter) == 'A') sout << "vowel";
else if (toupper (letter) == 'E') sout << "vowel";
else if (toupper (letter) == 'I') sout << "vowel";
else if (toupper (letter) == 'O') sout << "vowel";
else if (toupper (letter) == 'U') sout << "vowel";
else if (toupper (letter) == 'Y') sout << "semivowel";
else if (toupper (letter) == 'W') sout << "semivowel";
else                              sout << "consonant";
```

这段代码可以工作，但有一种更简洁的方式。

在 BNF 中，`switch` 语句的格式为：

> `switch` ( `<表达式>` )
>
> {
>
> `case` `<值>` : `<操作>`
>
> ...
>
> [`default` : `<操作>`]
>
> }

`*` 表示“任意多个副本，可能为零个”。

它的作用是：计算括号内的表达式（该表达式必须是可计数的类型，如整数或字符，不能是浮点数或双精度浮点数）。如果表达式的值与某个特定值匹配，计算机就会跳转到对应的 `case <值>` 处，并执行其后列出的所有操作。如果指定了 `default` 操作，那么当表达式不匹配任何值时，就会执行该操作。

以下是使用 `switch` 语句重写的相同代码：

```c
// 将字母分类打印为元音、半元音、辅音
switch (toupper (letter))
{
case 'A':
case 'E':
case 'I':
case 'O':
case 'U':   sout << "vowel";
            break;
case 'Y':
case 'W':   sout << "semivowel";
            break;
default:    sout << "consonant";
}
```

如果 `letter` 匹配到 'A'（例如），它会执行在 `case 'A'` 之后找到的操作。在这个例子中，它找到的下一个操作是 `sout << "vowel";`。它会一直执行，直到遇到 `break`，正如之前所述，`break` 意味着“离开这个结构”——因此此时它会退出 `switch` 语句。（没有人会因为你这样使用 `break` 而抱怨；`switch` 需要它。）

我通常会在 `switch` 语句中包含一个 `default` 分支，以处理可能由错误导致的意外值。

### 防错指南

*   `switch` **会执行你为该值设定的操作……然后还会继续执行后续的选项。** 这是使用 `switch` 时最常见的错误：忘记写 `break`。解决方法：返回代码，在你想要分隔的不同选项之间（在上述代码中，即元音、半元音和辅音之间）加上 `break`。
*   **编译器会抱怨关于 case 标签和变量的问题。** 以下代码存在此问题：
    ```c
    switch (myChar)
    {
    case 'P':
        int turns = MAXTURNS;
        playGame (turns);
        break;
        ...
    }
    ```
    它不允许在 `switch` 内部初始化变量。没问题：我们只需在需要该变量的区域加上 `{}` 即可：
    ```c
    switch (myChar)
    {
    case 'P':
    {
        int turns = MAXTURNS;
        playGame (turns);
        break;
    }
        ...
    }
    ```

### 练习

1.  编写并测试一个函数，该函数接收一个数字，并打印其对应的序数词：即，对于 1，打印 1st；对于 2，打印 2nd；对于 3，打印 3rd；对于其他所有数字，打印该数字后跟“th”。
2.  菜单是一种历史悠久的（老式）获取用户输入的方式。制作一个菜单，向用户提供绘制圆形、直线或其他形状的选项，然后绘制所选形状。

脚注 1   2   3