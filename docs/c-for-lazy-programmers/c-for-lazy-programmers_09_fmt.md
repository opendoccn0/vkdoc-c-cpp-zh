# 使用调试器

调试器允许你逐行或逐函数地逐步执行程序，查看变量的值，从而判断哪里出了问题。这是个好主意，对吧？

我也这么认为。

## 一个有缺陷的程序

![一个有缺陷的程序](img/477913_1_En_9_Figa_HTML.gif)

为了介绍有用的调试器命令，让我们使用调试器来修复示例 9-1 中有缺陷的程序。该程序旨在绘制一面美国国旗：一种很酷的、手工制作的版本，带有空心星星，如图所示。（要做得更好，我们会使用文件中的图像——但现在我想使用并调试一个绘制星星的函数。）设计如图 9-1 所示。

![图 9-1：设计美国国旗](img/477913_1_En_9_Fig1_HTML.jpg)

图 9-1

设计美国国旗

```cpp
//Program to draw Old Glory on the screen
//      -- from _C++ for Lazy Programmers_
#include <cmath>    //for sin, cos
#include "SSDL.h"

const double PI = 3.14159;

//Dimensions35
const int HOIST                     = 400; //My pick for flag width
                                            //Called "A" in Figure 9-1
const int FLY                       = int (HOIST * 1.9);    //B
const int UNION_HOIST               = int (HOIST * 0.5385); //C
const int UNION_FLY                 = int (HOIST * 0.76);   //D
const int UNION_VERTICAL_MARGIN     = int (HOIST * 0.054);  //E and F
const int UNION_HORIZONTAL_MARGIN   = int (HOIST * 0.063);  //G and H
const int STAR_DIAMETER             = int (HOIST * 0.0616); //K
const int STRIPE_WIDTH              = HOIST/13;             //L

//示例 9-1
//一个绘制美国国旗的有缺陷程序。输出如图 9-2 所示
```

```cpp
//Colors36
const SSDL_Color RED_FOR_US_FLAG    = SSDL_CreateColor (179, 25, 66);
const SSDL_Color BLUE_FOR_US_FLAG   = SSDL_CreateColor ( 10, 49, 97);

void drawStripes    ();             //白色和红色条纹
void drawUnion      ();             //蓝色方块
void drawStar       (int x, int y); //绘制一个以 (x, y) 为中心的五角星
//绘制一行共 howMany 颗星，从 (x, y) 位置开始，
// 使用 UNION_HORIZONTAL_MARGIN 向右移动进行绘制
void drawRowOfStars (int howMany, int x, int y);

int main (int argc, char** argv)
{
    SSDL_SetWindowTitle ("Old Glory");
    SSDL_SetWindowSize  (FLY, HOIST);

    drawStripes ();
    drawUnion   (); //绘制蓝色方块

    SSDL_WaitKey();
    return 0;
}

void drawStripes ()
{
    SSDL_SetRenderDrawColor (RED_FOR_US_FLAG);
    SSDL_RenderFillRect (0, 0, FLY, HOIST); //首先，绘制一个大的红色方块
    //从第 1 条条纹开始，每隔一条绘制为白色
    SSDL_SetRenderDrawColor (WHITE);
    for (int stripe = 1; stripe < 13; stripe += 2)
        SSDL_RenderFillRect (0, stripe*STRIPE_WIDTH,
                            FLY, STRIPE_WIDTH);
}

//绘制一行共 howMany 颗星，从 (x, y) 位置开始，
// 使用 UNION_HORIZONTAL_MARGIN 向右移动进行绘制
void drawRowOfStars (int howMany, int x, int y)
{
    for (int i = 0; i < howMany; ++i)
    {
        drawStar (x, y); x += 2*UNION_HORIZONTAL_MARGIN;
    }
}

void drawUnion ()
{
    SSDL_SetRenderDrawColor (BLUE_FOR_US_FLAG);
    SSDL_RenderFillRect (0, 0, UNION_FLY, UNION_HOIST);
    //绘制蓝色方框
    SSDL_SetRenderDrawColor (WHITE);
    int y = 1;  //当前行星星的 y 坐标是多少？
    for (int i = 0; i < 4; ++i) //需要 4 对 6 星行和 7 星行
    {
        drawRowOfStars (6, UNION_HORIZONTAL_MARGIN, y*UNION_VERTICAL_MARGIN);
        ++y;
        //第二行向右稍微错开
        drawRowOfStars (5,
                        2*UNION_HORIZONTAL_MARGIN,
                        y*UNION_VERTICAL_MARGIN);
        ++y;
    }
    //...最后一行 6 颗星
    drawRowOfStars (6, UNION_HORIZONTAL_MARGIN,
                   y*UNION_VERTICAL_MARGIN);
}

void drawStar (int centerX, int centerY)
{
    const int RADIUS = STAR_DIAMETER/2;
    enum { POINTS_ON_STAR = 5 };
    int x1, y1, x2, y2;
    double angle = PI/2;    //90 度：垂直向上
                             //90 度等于 PI/2 弧度
    x1 = int (RADIUS * cos (angle));  //计算该角度下的 (x, y) 点
    y1 = int (RADIUS * sin (angle));  // 相对于中心点

    for (int i = 0; i < POINTS_ON_STAR; ++i)
    {
        angle += (2 * PI / 360) / POINTS_ON_STAR;
        //移动到星星的下一个顶点
        x2 = int (RADIUS * cos (angle));//计算其 (x, y) 点
        y2 = int (RADIUS * sin (angle));// 相对于中心点
        SSDL_RenderDrawLine (centerX+x1, centerY+y1,
                             centerX+x2, centerY+y2);
        x1 = x2;                        //记住新点
        y1 = y2;                        // 用于绘制下一条线
    }
}
```

![图 9-2：一个有缺陷的美国国旗](img/477913_1_En_9_Fig2_HTML.jpg)

图 9-2

一个有缺陷的美国国旗

情况本可以更好。星星几乎成了看不见的点。就连条纹也不对劲：注意蓝色方块与中间那条红色条纹没有对齐；底部的红色条纹也太大了。

你会使用哪个调试器？如果你用的是 Microsoft Visual Studio，它已经内置了。对于 Unix，我推荐 `ddd`，它是 `gdb` 调试器的一个友好的图形界面。MinGW 目前不支持 `ddd`，所以我推荐直接使用 `gdb`：基于文本，但它是标准且易于获取的。

在阅读接下来的章节时……自己动手操作是最容易记住的，所以我强烈建议你从本书的示例代码中加载这个程序，并跟着操作，做与书中相同的事情。

## 断点和监视变量

我们先检查一下尺寸，看看为什么条纹没有对齐。哪些尺寸？`STRIPE_WIDTH` 似乎相关！`UNION_HOIST`（蓝色方块的高度）和 `HOIST`（整个图形的高度）也相关。

由于它们是全局定义的，在程序启动时就已经设置好了。我们可以在第一行停下来检查它们。

### Visual Studio

请确保你是在调试模式下编译的，而不是发布模式。你应该在菜单栏下方的符号和下拉框行中看到 `Debug`，而不是 `Release`（见图 9-3）。如果不是，当调试器命令不起作用时你就会知道了。

点击 `main` 左侧的米白色条；会出现一个红色的停止标志，如图 9-3 所示。（好吧，它是一个红点。但“停止标志”更容易记住。）

![图 9-3：在 Microsoft Visual Studio 中设置断点](img/477913_1_En_9_Fig3_HTML.jpg)

图 9-3

在 Microsoft Visual Studio 中设置断点

启动程序。

Visual Studio 不喜欢我设置的断点位置，所以它把它向下移动了一行。没问题。黄色箭头表示“下一行是这一行。”它即将开始执行 `main`。所以它已经完成了初始常量声明。让我们看看它生成了什么。

在 Visual Studio 窗口的左下角，你可能会看到类似图 9-4 的内容：一个带有 `Autos`、`Locals` 等选项卡的窗口。（如果没有，请尝试菜单栏上的 `Window` ➤ `Reset Window Layout`。）

![图 9-4：在 Microsoft Visual Studio 中启动调试会话](img/477913_1_En_9_Fig4_HTML.jpg)

图 9-4

在 Microsoft Visual Studio 中启动调试会话

`Autos` 是 Visual Studio 认为你可能想查看的内容。这次它猜错了：我并不关心 `argv` 和 `argc`。

`Locals` 是局部变量；我们没有任何局部变量。

`Watch 1` 是一个我们可以监视变量值的地方。点击该选项卡。现在你可以点击“名称”下方，输入你想查看的内容的名称。尝试输入 `STRIPE_WIDTH`，然后输入 `UNION_HOIST` 和 `HOIST`。

这些就是我们需要的数字（相信我）。点击断点将其删除，然后继续到“修复条纹”部分。

### `ddd`

要在 Unix 下使用 `ddd` 调试程序 `a.out`，请进入其文件夹并输入 `./dddx`。如果没有 `dddx`，请从你一直在使用的 `basicSSDLProject` 文件夹中复制它。

高亮 `main`。（如果你看不到任何代码，请检查“防错”部分。）在顶行的控件中，找到标有“Break”的停止标志图标；点击它。该行会出现一个停止标志，表示程序运行时将在此处停止。你应该会看到类似图 9-5 的内容。

在带有 `(gdb)` 提示符的底部窗口中，应该会出现命令 `break main`。`ddd` 是一个带辅助轮的界面，它总是告诉你刚刚选择了哪个 `gdb` 命令。这样你就可以边用边学 `gdb`。

![图 9-5：`gdb` 调试器的 `ddd` 界面](img/477913_1_En_9_Fig5_HTML.jpg)

图 9-5

`gdb` 调试器的 `ddd` 界面

要运行，请点击右侧菜单上的 `Run`，或在 `(gdb)` 提示符下输入 `run`。在提示符下输入 `print STRIPE_WIDTH` 等命令，以获取 `STRIPE_WIDTH`、`HOIST` 和 `UNION_HOIST` 的值。

点击断点可能会将其删除。如果没有，则输入 `delete <断点编号>`。查看 `gdb` 窗口中的断点编号。要退出，请输入 `quit`。

### `gdb`

进入程序文件夹并输入 `./gdbx`（Unix）或 `bash gdbw`（MinGW）。如果没有这样的文件，请从你一直在使用的 `basicSSDLProject` 文件夹中复制它。

为了让程序在第一行停止，我输入 `break main`（Unix）或 `break SDL_main`（MinGW）。当我运行程序时，它会在那里中断，我就可以检查这些值了。

要启动程序，请输入 `run`。要查看值，请输入 `print`：`print STRIPE_WIDTH`；`print HOIST`；`print UNION_HOIST`。

要结束 `gdb`，请输入 `quit`。

## 修复条纹问题

现在我们有了数字，让我们来理解它们的含义。

一条条纹应该是 `FLY`（旗宽）的 1/13。用我的计算器算，400/13 大约是 30.76；而 `STRIPE_WIDTH` 是 `int` 类型，所以只有 30。这没问题。`UNION_HOIST`（蓝色 union 的高度）覆盖了 7 条条纹：这些条纹覆盖了 7∗30 = 210 像素，但 `UNION_HOIST` 是 `HOIST`∗7/13 = 215。

问题在于我们使用了整数除法，丢失了小数部分。

我将修复这个问题，让 `FLY` 不再是 400，而是一个能被 13 整除的数。这里的 `STRIPE_WIDTH` 是 30；13∗30 = 390。让我们看看修改这个会带来什么效果。修改 `HOIST` 的初始化：

```cpp
const int HOIST                     = 390;  //我选择的旗宽
```

然后重新运行。条纹问题解决了！

## 进入函数

星星问题需要进一步深究。所以，在 `main` 处恢复你的断点，然后重新启动调试器。

### Visual Studio

查看“调试”菜单：你可以“逐过程”（Step Over）执行一行（选择“逐过程”，或按 `F10`；某些键盘上是 `Function-F10`）。当你这样做时，黄色箭头会向下移动一行，并执行该行。

当你执行到 `drawUnion` 时，你需要“逐语句”（Step Into）（`F11`/`Function F-11`）进入该函数。

使用 `F10` 和 `F11`，进入 `drawRowOfStars`，然后进入 `drawStar`，直到你到达 `for` 循环，如图 9-6 所示。右下角的“调用堆栈”窗口显示了你当前所在的函数（其顶部行）以及你是如何到达那里的（下面的行）。

![图 9-6：Microsoft Visual Studio 中的“局部变量”窗口](img/477913_1_En_9_Fig6_HTML.jpg)

图 9-6

Microsoft Visual Studio 中的“局部变量”窗口

如果你没有看到“局部变量”窗口，请单击“局部变量”选项卡。

看起来没有明显错误。让我们继续到 `SSDL_RenderDrawLine`。`angle` 的变化不应该更大吗？在“监视 1”窗口中，键入或粘贴 `(2 * PI/360)/POINTS_ON_STAR`：调试器会为你计算它。

### `ddd`

在右侧的“DDD”菜单中，“Next”将你带到下一行，“Step”则进入一个函数。左侧的箭头显示了你即将执行的行。使用“Next”转到 `drawUnion`。在那里，使用“Step”进入该函数。

使用“Next”和“Step”，进入 `drawRowOfStars`，然后进入 `drawStar`，直到你到达 `for` 循环。

此时，找出变量是什么是有意义的。在“Data”菜单下，选择“Display Local Variables”。你可能需要使“Data”区域可见：`View` ➤ `View Data Window`。图 9-7 显示了结果。

![图 9-7：在 `ddd` 中显示局部变量](img/477913_1_En_9_Fig7_HTML.jpg)

图 9-7

在 `ddd` 中显示局部变量

看起来没有明显错误。让我们继续到 `SSDL_RenderDrawLine`。`angle` 的变化不应该更大吗？在 `gdb` 提示符下输入 `print (2 * PI/360)/POINTS_ON_STAR`，看看你得到什么。

### `gdb`

要进一步执行程序，你可以输入 `next`（或 `n`）转到下一行，输入 `step`（或 `s`）进入一个函数。（按 `Enter` 键重复上一个命令。）当你逐步执行时，它会打印当前行，以便你知道自己在哪里。使用这些命令进入 `drawUnion`，然后通过 `drawStar`，直到你到达 `for` 循环。

你可能想设置一个断点，以防需要回到这一行。`break` 会在当前行设置一个断点。`break drawStar` 会在函数的开头设置断点。只是为了好玩，现在试试这个，然后输入 `run`。接着输入 `continue`、`cont` 或 `c`，以回到断点。

`delete <断点编号>` 删除该断点；`delete` 删除所有断点。

要打印局部变量，请输入 `info locals`。

看起来没有明显错误。让我们继续到 `SSDL_RenderDrawLine`。`angle` 的变化不应该更大吗？输入 `print (2 * PI/360)/POINTS_ON_STAR`，看看你得到什么。

## 修复星星问题

`(2 * PI/360)/POINTS_ON_STAR` 本应带我们到星星上的下一个点。圆的五分之一难道不比 `0.00349` 大吗？它应该是一个圆除以 `5`。也就是 `360°/5`，或者用弧度表示是 `2π/5`，但公式给出的结果并非如此。看起来我把角度和弧度搞混了。这就是我们的问题，所以这是我们的修复方案。

```cpp
angle += (2 * PI)/POINTS_ON_STAR;      //转到星星上的下一个点
```

当我们重新编译并运行时，我们得到了一面旗帜，上面的星星被画成了五边形。至少它们有五条边！

这个程序告诉计算机绕圆走五步，每一步画一条覆盖该距离 `1/5` 的线。这不正是五边形（而不是星星）的做法吗？

要画一颗星星，不要绕圆走 `1/5` 的距离。要走 `2/5` 的距离。让我们试试这个：

```cpp
angle += 2*(2 * PI)/POINTS_ON_STAR; //转到星星上的下一个点，
//   绕圆走 2/5 的距离
```

现在星星出现了，但是上下颠倒的。我认为 `90` 度是正上方，但使用 `SDL` 时，`Y` 值增加是朝着屏幕*向下*的。是这个问题吗？我尝试从 `-90` 度开始，看看会发生什么。

```cpp
float angle = -PI/2;            //-90 度 -- 垂直向上
```

结果如图 9-8 所示。好多了。

![../images/477913_1_En_9_Chapter/477913_1_En_9_Fig8_HTML.jpg](img/477913_1_En_9_Fig8_HTML.jpg)

图 9-8

带有实际星星的旗帜

## 总结

关于常用调试器命令的总结，请参见附录 `G`。

### 防错指南

*   **（`ddd`/`gdb`）找不到文件。** 也许你忘了 `make` 它！或者你为 `Unix` 编译了它，但用 `MinGW` 调试它，或者反过来。

*   **程序就停在那里，没有给出提示。** 它可能正在等待输入。点击程序窗口，给它提供所需的内容。

*   **你正在查看一些不是你编写的文件。** 那是编译器的代码，或者库的代码。

    `Visual Studio`：跳出（`Shift-F11`）你所在的函数，以回到你自己的代码。或者在你的代码中设置一个断点，然后继续（`F5`）。

    `ddd`/`gdb`：`up` 会将你带到调用函数；重复此操作足够多次，你就会看到你当时在代码的哪个部分。然后在你喜欢的地方设置一个断点，并 `continue`。

### 额外内容

`GNU`（“guh-NOO”）自由软件基金会（[`www.gnu.org`](http://www.gnu.org)）成立于 `1984` 年，旨在为 `Unix` 操作系统提供自由软件。此后，其使命不断扩大，当人们希望自由分享他们的作品时，可能会使用 `GNU` 通用公共许可证作为许可协议。

这就是我们不仅得到 `ddd` 和 `gdb`，还得到 `g++`、`GIMP` 以及其他酷东西的原因。

`GNU` 经常给事物起有趣的名字，而 `GNU` 本身也不例外。`GNU` 是一个递归缩写：它代表“`GNU's Not Unix`”（`GNU` 不是 Unix）。

## 自底向上测试

我们在第 `7` 章中讨论了自顶向下设计：从 `main` 开始，然后编写它调用的函数，接着编写*它们*调用的函数，直到完成。

自底向上测试是一个自然的推论。有时一次性测试整个程序太难了。假设你正在用一个包含许多函数的程序进行经济预测：相关性、复利、预测 `GDP`，以及大量的“拍脑袋”（图 9-9）。

![../images/477913_1_En_9_Chapter/477913_1_En_9_Fig9_HTML.png](img/477913_1_En_9_Fig9_HTML.png)

图 9-9

一个需要调试的复杂混乱局面。`main` 调用了三个函数，`getRevenues`、`getBorrowing` 和 `getSpending`，而它们又调用了许多其他函数

你运行程序，它告诉你：

```
The nation will be bankrupt in -2 years.
```

这肯定不对。但是哪个函数有问题呢？`main`？`consumerPriceIndex`？`wildGuess`？你无法从一个赤裸裸的“-2”中得到这些信息！

你需要知道你可以信任每一个函数。所以，你从最底层的函数（`wildGuess` 和 `crossFingers`）开始，也就是那些不调用其他函数但被调用的函数，测试它们直到你确信它们没问题。

然后你测试调用它们的函数。

接着测试调用*它们*的函数……一直向上测试到 `main`。

## 更多关于防错编程

以下是编写有效程序的更多提示：

*   **多做备份。** 如果是大型或困难的项目，请保留一系列备份，这样在出现问题时可以回溯。

*   **保持函数模块化（不使用全局变量）。**

*   **显示你需要的信息。** 在前面的例子中，某个事件距今还有多少年的答案是“-2”，这显然是错误的，但除此之外没有提供任何有用信息。

    测试中最大的问题通常是你根本不知道变量里存了什么值。这里有两个常见的解决方法：
    *   **使用调试器。**

    *   **使用大量的打印语句。** 如果某个变量有值，那么在调试时，就把它打印出来。要清晰地标注：不要这样写

        ```cpp
        sout << growthRate;
        //所以打印出了 0.9。这代表什么意思？
        ```

        而要这样写

        ```cpp
        sout << "growthRate is " << growthRate << ".\n";
        ```

        这样虽然更长，但总比费力去回忆你看到的数字是什么意思要好。盲目地修复一个你无法识别的错误，工作量太大了。最好能*看到*问题所在，这样你才能修复它。

    *   **别让它消磨你的“干劲”。** 在《禅与摩托车维修艺术》一书中，作者罗伯特·波西格警告了那些会吸走你“干劲”的东西，也就是你解决甚至专注于摩托车问题的能力。或者你的英语论文。或者其他任何事情。

        在编程中，你同样会失去干劲。你刚刚发现了一个你以为已经解决了的 bug，在修复它之前程序毫无用处，所以你沮丧得除了闷闷不乐什么都做不了。我最近就经历过。

        我曾经花了两个工作日去追踪一个错误，结果发现只是括号放错了位置。就*这*？小小的括号？它们*确实*很小，但它们是个大问题，因为不修复它们我就无法继续。

        我只是说了句“呼！”，然后继续处理下一个问题。

        如果你能在出现错误时暂停自我评价，并重新回到问题本身，你就上路了。

*   **如果你犯了愚蠢的错误……** 参见“干劲”。愚蠢的错误是*最好*的那种，因为它们容易修复。难的是那些微妙的错误。每个人都会犯愚蠢的错误。

*   **如果你就是做不好这个……** 每个人刚开始时都这么觉得。我也是。你不会期望学习几周就能流利地说一门新语言，而 `C++` 比任何单纯的口头语言都要酷得多。

*   **快速行动。** 如果你想做对一件事，你可能必须先把它做错。所以，放手去做，做错也没关系。修复一个坏掉的程序比盯着屏幕直到灵光乍现要快得多。

### 练习

暂无练习——只需确保在后续章节中使用你选择的调试器即可！

脚注 `1`   `2`