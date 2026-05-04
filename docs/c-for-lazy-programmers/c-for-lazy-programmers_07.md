# 7.  函数

在本章中，我们将介绍避免在成页的代码中迷失到眼花缭乱的首要方法：函数。



## 返回值的函数

想象一下糖果工厂是如何运作的。工厂里有各种机器来制造我们想要的东西。每台机器都有需要输入的原料，以及生产出的成品。想要一块糖果棒？启动机器，给它输入，它就会提供结果（见图 7-1）。

![../images/477913_1_En_7_Chapter/477913_1_En_7_Fig1_HTML.png](img/477913_1_En_7_Fig1_HTML.png)

图 7-1

“`makeCandyBar`”机器的结构

我们也有“机器”（称为“函数”）：`SSDL_CreateColor`；`SSDL_WaitKey`；`sin` 和 `cos`。例如，`SSDL_CreateColor`（图 7-2）接收三个 `int` 并返回一个 `SSDL_Color`。

![../images/477913_1_En_7_Chapter/477913_1_En_7_Fig2_HTML.png](img/477913_1_En_7_Fig2_HTML.png)

图 7-2

`SSDL_CreateColor` 函数的结构

函数的 BNF 表示如下：

> *<返回类型> <名称>* *(* *<参数，用逗号分隔>* *)* *//“函数头”*

> *{*

> *<要执行的操作 -- 变量声明、动作等>*

> *}*

其中 *<参数>* 是 *<类型>* 加上 *<名称>*：例如 `int red`。

第一行是**函数头**；其余部分是**函数体**。我们经常复制第一行并在末尾加上一个 `;`，以精确描述我们如何与函数交互（其输入和输出）：

```
SSDL_Color SSDL_CreateColor (int red, int green, int blue);
```

这是一个**函数原型**，在前面的章节中描述库函数时已经见过。它不仅对程序员学习有用，对编译器也有用（请继续阅读）。

现在我们来创建自己的函数。下面是对三个 `int` 求平均值的函数的原型（第一行）。（在这个参数列表中，我省略了参数的名称；只要不影响清晰度，你可以在原型中这样做。）函数体见图 7-3。

![../images/477913_1_En_7_Chapter/477913_1_En_7_Fig3_HTML.png](img/477913_1_En_7_Fig3_HTML.png)

图 7-3

`int average (int, int, int)` 函数

```
int average (int, int, int);     //函数原型
```

我们创建了函数，现在来使用它。使用它意味着将它的值存储到变量中、打印它、将它传递给另一个函数（参见即将出现的示例）……对结果执行*某些*操作；否则调用它就没有意义了。

```
int myAverage = average (1, 2, 12); //一个“函数调用”
```

好的，这样可行。我们可以不用 `int` 字面量，而是给它变量：

```
int i = 1, j = 2, k = 12;
int myAverage = average (i, j, k);
```

……或者常量、表达式——任何具有适当值的东西：

```
int otherAverage = average (DAYS_PER_WEEK, 14/2, sqrt(144));
```

我们不能做的是在括号内声明变量，像这样：

```
int i = 1, j = 2, k = 12;
int myAverage = average (int a, int b, int c); //不行——无法编译！
```

C++ 读到形式为 *<函数名> (<参数列表，用逗号分隔>);* 的内容时会想：我知道这是什么——这是一个函数原型！然后它可能会困惑（就像这里），为什么你要将一个 `int` 设置为一个函数原型。它可能只是说，好的，我看到了原型，然后继续。但有一件事是肯定的：它*不会*调用该函数。

### 提示

调用函数时，不要在 `()` 中包含类型信息。类型信息是用于函数原型的。

### 补充

一些纯粹主义者更喜欢每个函数只有一个返回语句——不是

`if (condition)    return this;else    return that;`

而是

`if (condition)    result = this;else        result = that;return result;`

这与轻松追踪函数并验证其正确性有关。在接下来的章节中，随着我们学习示例，你可以思考自己的看法。

下面是一个函数，用于生成给定颜色的灰度等效色，该颜色由红、绿、蓝分量描述。它将通过对红、绿、蓝分量求平均值，并将该平均值应用于每个分量来创建并返回一个 `SSDL_Color`。首先是原型：

```
SSDL_Color greyscale (int r, int g, int b);
//获取给定 r, g, b 的灰度颜色
```

然后是函数体：

```
SSDL_Color greyscale (int r, int g, int b)
//获取给定 r, g, b 的灰度颜色
{
int rgbAverage = average (r, g, b);
SSDL_Color result
= SSDL_CreateColor (rgbAverage, rgbAverage, rgbAverage);
return result;
}
```

我使用了之前的 `average` 函数。*这是一件好事。* 代码复用可以避免重复做同样的工作，并且每次犯新的错误。

### 代码复用的黄金法则

如果你已经编写了完成某项任务的代码，就不要再次编写。将其放入一个函数中并调用该函数。

示例 7-1 展示了一个使用我们已完成内容的程序（输出见图 7-4）。请注意，程序的结构变得稍微复杂了一些。之前是：

```
//初始注释
#include "SSDL.h"
常量（如果有）
main
```

但现在变成了：

```
//初始注释
#include "SSDL.h"
常量（如果有）
函数原型
main
函数体
```

编译器在遇到任何可能包含函数调用的代码之前会读取函数原型，从而确保调用是正确的（拼写正确、参数正确、返回值使用正确）。

```
//将某些颜色转换为灰度的程序
//            -- 来自《C++ for Lazy Programmers》
#include "SSDL.h"
//函数原型放在这里
int average(int, int, int);
//对三个 int 求平均值
SSDL_Color greyscale(int r, int g, int b);
//获取给定 r, g, b 的灰度颜色
int main (int argc, char** argv)
{
sout    << "你熟悉的一些颜色已转换为黑白。"
<< "按任意键结束。\n";
//此时编译器知道 greyscale
// 接受三个 int 并返回一个 SSDL_Color，但不知道
//如何执行灰度转换...
SSDL_SetRenderDrawColor (greyscale (255, 255, 255));
sout << "白色\n";
SSDL_SetRenderDrawColor (greyscale (255,   0,   0));
sout << "红色\n";
SSDL_SetRenderDrawColor (greyscale (  0, 255,   0));
sout << "绿色\n";
SSDL_SetRenderDrawColor (greyscale (  0,   0, 255));
sout << "蓝色\n";
SSDL_SetRenderDrawColor (greyscale (181, 125,  41));
sout << "金盏花色\n";
SSDL_SetRenderDrawColor (greyscale ( 50, 205,  50));
sout << "酸橙色\n";
SSDL_WaitKey ();
return 0;
}
//按照惯例，函数体放在 main 之后
int average(int a, int b, int c)
//对三个 int 求平均值
{
return (a + b + c) / 3;
}
SSDL_Color greyscale(int r, int g, int b)
//获取给定 r, g, b 的灰度颜色
{
int rgbAverage = average(r, g, b);
SSDL_Color result
= SSDL_CreateColor(rgbAverage, rgbAverage, rgbAverage);
return result;
}
//...现在编译器拥有了关于 greyscale（以及任何其他函数）的所有信息
示例 7-1
一个生成和使用灰度颜色的程序
```

![../images/477913_1_En_7_Chapter/477913_1_En_7_Fig4_HTML.jpg](img/477913_1_En_7_Fig4_HTML.jpg)

图 7-4

几种亮色，通过 `SSDL_Color greyscale (int r, int g, int b);` 转换为单色

### 练习

1.  编写并测试一个函数，用于获取屏幕的宽高比，即宽度除以高度。

2.  为距离公式编写算法，然后编写并测试该公式：![$$ \sqrt{{\left(\mathrm{x}2-\mathrm{x}1\right)}²+{\left(\mathrm{y}2-\mathrm{y}1\right)}²} $$](img/477913_1_En_7_Chapter_TeX_IEq1.png)



## 不返回值的函数

有些函数不返回值，而是执行其他操作——比如绘制图形，或者打印文本。

假设我们要绘制一个十字形，而不是像之前那样绘制矩形或圆形。为了不落俗套，我们将其命名为 `drawCross`。

它需要哪些输入才能开始工作？它需要知道*在何处*绘制十字形，因此需要 x 和 y 坐标。它还需要知道尺寸，即从中心到端点的距离。原型如下所示：

```
void drawCross (int x, int y, int distanceToEnds);
```

返回类型是 `void`，意思是“我不返回任何值”。参数名称的含义一目了然，这是一件好事。

示例 7-2 展示了一个使用 `drawCross` 函数的示例程序。输出结果如图 7-5 所示。

![../images/477913_1_En_7_Chapter/477913_1_En_7_Fig5_HTML.jpg](img/477913_1_En_7_Fig5_HTML.jpg)

图 7-5

示例 7-2 的输出结果

```
//Program to draw a cross on the screen
//            -- from _C++ for Lazy Programmers_
#include "SSDL.h"
void drawCross  (int x, int y, int distToEnds);
int main(int argc, char** argv)
{
int crossX = 40, crossY = 25, size = 20;
drawCross (crossX, crossY, size); //draw a cross
SSDL_WaitKey();
return 0;
}
void drawCross (int x, int y, int distToEnds)
//draw a cross centered at x, y, with a distance to ends as given
{
SSDL_RenderDrawLine (x-distToEnds, y, x+distToEnds, y);//draw horizontal
SSDL_RenderDrawLine (x, y-distToEnds, x, y+distToEnds);//draw vertical
}
示例 7-2
一个使用函数绘制十字形的程序。传入参数的顺序决定了接收顺序：crossX 传递给 x，crossY 传递给 y，size 传递给 distToEnds
```

在使用函数时，我发现绘制图表来展示哪些函数处于活动状态以及它们拥有哪些参数和变量会很有帮助。

首先，C++ 会创建 `main` 函数的一个实例（图 7-6）。

![../images/477913_1_En_7_Chapter/477913_1_En_7_Fig6_HTML.png](img/477913_1_En_7_Fig6_HTML.png)

图 7-6

示例 7-2 中的 `main` 函数

当 `main` 执行到这一行时

```
drawCross (crossX, crossY, size);
```

C++ 会创建 `drawCross` 的一个副本，包含其参数（以及它拥有的任何其他变量），并将值复制进去（图 7-7）。这就是为什么 `main` 传入的参数和 `drawCross` 的参数名称是否相同并不重要。每个函数都使用自己的一套名称。

![../images/477913_1_En_7_Chapter/477913_1_En_7_Fig7_HTML.png](img/477913_1_En_7_Fig7_HTML.png)

图 7-7

`main` 调用 `drawCross` 并复制值

当对 `drawCross` 的调用完成后，它会被擦除，我们返回到 `main` 中（图 7-8）。

![../images/477913_1_En_7_Chapter/477913_1_En_7_Fig8_HTML.png](img/477913_1_En_7_Fig8_HTML.png)

图 7-8

离开 `drawCross` 并返回 `main`

我们可以根据需要多次重用 `drawCross`，就像使用 `SSDL_RenderDrawPoint`、`SSDL_RenderDrawCircle` 等函数一样。

```
int main(int argc, char** argv)
{
drawCross( 40, 40, 20); //draw three crosses
drawCross( 80, 30, 15);
drawCross(110, 50, 40);
SSDL_WaitKey();
return 0;
}
示例 7-3
多次调用函数 drawCross。输出结果如图 7-9 所示。
图 7-9
示例 7-3 的输出结果
```

## 全局变量

有些人找到了这样的变通方法：不通过参数传递，而是将变量设为*全局*（意思是“不在任何人的 `{}` 内部”），而不是*局部*（在 `main` 的 `{}` 内部，或 `drawCross` 的 `{}` 内部，或其他人的 `{}` 内部）。

```
//Program to draw a cross on the screen
//            -- from _C++ for Lazy Programmers_
#include "SSDL.h"
//GLOBAL VARIABLES: THE EIGHTH DEADLY SIN
int       x = 40, y = 40;
int       distanceToEnds = 20;
//Prototypes
void drawCross  ();
int main (int argc, char** argv)
{
//draw three crosses
drawCross();
x =  80; y = 30; distanceToEnds = 15; drawCross();
x = 110; y = 50; distanceToEnds = 40; drawCross();
SSDL_WaitKey();
return 0;
}
void drawCross ()
//draw a cross centered at x, y, with distance to ends, all global
{
SSDL_RenderDrawLine (x-distanceToEnds, y, x+distanceToEnds, y);
SSDL_RenderDrawLine (x, y-distanceToEnds, x, y+distanceToEnds);
}
```

很简单，对吧？

其实不然。有三个缺点。

1.  **难以阅读和编写。** `drawCross` 会绘制一个十字形，但画在哪里？你必须查看函数体才能知道：它在 (x, y) 处绘制。`x` 和 `y` 是什么？查看顶部；它们是 (40, 40)。然后回到 `main` 中查看它们是如何变化的。并且希望没有其他函数也使用 `x` 和 `y` 做其他事情并改变了它们的值。为了确定，你必须查看*所有*代码。试着在 500 页的程序中这样做。啊呀！

2.  **调试起来极其困难。** 在整个程序中查找是什么搞乱了一个变量是一项艰巨的工作。我们试图将程序分解为相对独立的部分（函数），并通过参数列表清晰地说明这些部分如何交互。这缩小了查找错误的范围。它还有助于团队项目：不同的程序员可以处理不同的函数，彼此之间的工作干扰最小。这被称为**模块化**。

3.  **需要维护你代码的程序员会恨你。** 不是像你冷落他们那样，而是像你往他们车上扔鸡蛋并侮辱他们母亲那样。他们不想继承这个调试灾难。

4.  对于某些过错，我听说，**圣诞老人不会给你带任何礼物。** 对于更严重的过错，他实际上会*拿走*你的礼物。这属于后一种情况。

### 全局变量的黄金法则

直接说不。


### 防错指南

*   **函数未被调用。** 你可能在函数中加入了类型信息，导致编译器将其视为函数原型。请移除类型信息。

*   **你调用了一个有返回值的函数，但没有任何效果。** 请参阅第 3 章“内置函数”的防错指南部分——问题相同，解决方案也相同。

*   **你收到类似“不允许局部函数定义”的错误。** 如果某个地方缺少了闭合的`}`，编译器可能会认为你在开始另一个函数时仍处于前一个函数中。请确保花括号`{}`是成对匹配的。这也是避免使用埃及括号（参见第 4 章）的一个好理由。

    要防止此问题，在开始编写函数体时，应同时将两个花括号`{}`都放好。如果这样做，即使函数尚未执行任何操作，它也很可能能够编译通过。这种空函数被称为“桩函数”。在未完成的程序中，使用桩函数是很常见的。

*   **函数跳过了后半部分**，如下所示：

    ```
    int value (char letter) // 在文字游戏中为字母评分。
    // Q, K 得分最高
    {
    return 1;            // 默认得分为 1
    if (toupper (letter) == 'Q' || toupper (letter) == 'K')
    return 5;
    }
    ```

    这个函数总是返回 1。原因是第一个`return`不仅设置了返回值，还终止了函数：它不会继续执行后面的`if`语句。

    解决方案：认识到`return`是函数执行的最后一步。

*   **无论你提供什么参数，函数总是执行相同的操作。** 请确保参数没有在函数内部被重新赋值（参见下一节“如何用四个简单步骤编写函数”）。

*   **你通过让函数调用自身来实现重复执行。** 这并非错误，但并非最佳实践。假设你想多次运行一个游戏：

    ```
    void playGame ()
    {
    ...
    // 现在再来一次：
    playGame ();
    }
    ```

    从上一节图示的角度思考……当你调用一个函数时，C++ 会创建一个副本，并保留该副本直到函数执行完毕。当你玩到第无数次游戏时会发生什么？你会得到无数个该函数的副本（见图 7-10），每个副本都需要占用内存。如果“无数次”变得*非常*大，程序就会崩溃。

    ![../images/477913_1_En_7_Chapter/477913_1_En_7_Fig10_HTML.png](img/477913_1_En_7_Fig10_HTML.png)

    图 7-10

    多个“递归”（自调用）的函数副本

    更好的解决方案：使用循环。

### 练习

1.  为绘制一个由参数指定位置的三角形的函数编写算法，然后编写并测试该函数。

2.  为显示希腊国旗的程序编写算法，然后编写该程序。你至少需要这两个函数：`drawCanton`（左上角）和 `drawStripes`。

3.  为绘制澳大利亚国旗的函数编写算法（如第 6 章最后一个练习所示）。然后，恰当地使用函数，编写该程序。你需要一个 `drawStar` 函数来绘制国旗上的任何星星，这意味着它应该能够处理五角星或七角星。除非你能想到什么技巧，否则不需要填充星星内部，只需绘制出大致轮廓即可（见图 7-11）。

    维基百科是获取国旗规格的可靠来源。

    ![../images/477913_1_En_7_Chapter/477913_1_En_7_Fig11_HTML.jpg](img/477913_1_En_7_Fig11_HTML.jpg)

    图 7-11

    为练习 3 简化的澳大利亚国旗

## 如何用四个简单步骤编写函数（并一步调用它）

我建议在你*编写的每个函数*中都遵循这些步骤，直到你确信自己完全掌握了函数：

1.  将以下代码放在 `main` 之后，使用你自己的函数名和注释。

    ```
     greaterNumber ()//返回两个数中较大的那个
    {
     result;
    return result;
    }
    ```

2.  它返回什么类型的值？无论是什么，都用它作为返回类型。

    ```
    double greaterNumber ()      //返回两个数中较大的那个
    {
    double result;
    return result;
    }
    ```

    如果函数不返回任何值，则跳过所有与 `return` 相关的内容，并将其类型设为 `void`：

    ```
    void drawCross ()
    {
    }
    ```

3.  函数启动时需要哪些信息？

    假设你是 `greaterNumber` 函数，我是 `main`。我对你说：给我更大的那个数！你说：我做不到——我需要更多信息！那么，你需要什么信息？

    你需要这两个数。它们放在 `()` 中。你需要指定它们的类型（`int`、`double`、`char` 等）。

    ```
    double greaterNumber (double num1, double num2)
    //返回两个数中较大的那个
    {
    double result;
    return result;
    }
    ```

4.  函数如何完成其工作？
    1.  将算法以注释形式放入函数内部。除非你非常清楚自己在做什么，否则跳过此步骤是个坏主意。

        ```
        double greaterNumber (double number1, double number2)
        //返回两个数中较大的那个
        {
        double result;
        //让 result 成为 number1, number2 中较大的那个
        return result;
        }
        ```

    2.  编写有效的 C++ 代码来执行任务。

        ```
        double greaterNumber (double number1, double number2)
        //返回两个数中较大的那个
        {
        double result;
        //让 result 成为 number1, number2 中较大的那个
        if (number1 > number2)
        result = number1;
        else
        result = number2;
        return result;
        }
        ```

5.  如何使用该函数？
    1.  复制第一行，将其放在 `main` 之上，并以分号结尾（见下文）。

    2.  调用该函数，如果它不是 `void` 类型，则存储其结果或使用它。

        ```
        double greaterNumber (double number1, double number2);
        //返回两个数中较大的那个
        int main (int argc, char** argv)
        {
        ...
        bigNum = greaterNumber (20, 30);
        ```

现在，让我就可能出现的问题给出一些说明。

在第 3 步中，参数的值从何而来？它们由 `main` 在我们调用函数时提供，如示例 7-1、7-2 和 7-3 所示。由于它们是从 `main` 传入的，我们*不应该*这样做：

```
double greaterNumber (double number1, double number2)
//返回两个数中较大的那个
{
double result;
sout > number1;  //错误。这会覆盖 main 给我们的数值！
ssin >> number2;
...
return result;
}
```

或者这样：

```
double greaterNumber (double number1, double number2)
//返回两个数中较大的那个
{
double result;
number1 = 12;      //错误。这会覆盖 main 给我们的数值！
number2 = 25;
...
return result;
}
```

另一件我们不需要做的事情是：打印。我们几乎从不编写一个函数来打印某些内容（除非它被命名为“print”）。我们返回该值，让 `main` 来决定如何处理它。（试想一下，在示例 3-3 中绘制星星的程序里，如果每次调用 `sin` 和 `cos` 时，它们都打印出“此函数的结果是...”，那么你的星星就会被文字覆盖。）

```
double greaterNumber (double number1, double number2)
//返回两个数中较大的那个
{
double result;
...
sout << "较大的数是 " << result;
//错误。我们应该 *返回*，而不是 *打印*
return result;
}
```



### 练习

1.  为 `pow` 函数编写算法，然后编写并测试该函数。（`pow (a, b)` 返回 a^b。）为简化起见，假设指数仅为整数值：你可以计算 `pow (3, 2)`，但不能计算 `pow (3, 2.1)`。

2.  编写一个函数的算法，然后编写并测试该函数：给定一个正整数，返回从 1 到该整数所有数字的总和。例如，给定 5，应返回 1+2+3+4+5 = 15。

3.  编写一个函数 `log` 的算法，然后编写并测试该函数：给定一个正整数和一个整数底数，返回 log[底数] (数字)。log[底数] (数字) 的定义是：在得到 1 之前，你能用底数去除该数字多少次。例如，8/2 得 4，4/2 得 2，2/2 得 1；共 3 次除法；所以 log[2] 8 等于 3。我们不考虑小数部分：log[2] 15 也等于 3，因为（使用整数除法）15/2 是 7，7/2 是 3，3/2 是 1。

## 为什么要有函数？

到目前为止，我们都是先有函数，然后再使用它。现在，我们来看看如何编写一个更大的程序，并推导出我们需要哪些函数——这才是更常见的做法。

考虑一下，我们如何编写一个程序来逐帧显示漫画。为了简化绘图，我们将使用会说话但不移动的简笔画人物。我们将有四帧画面，一次显示一帧。

我们从算法开始：

```
编写左侧角色的对话
从左侧角色的头部画一条线到对话框
绘制左侧角色的头部
绘制左侧角色的身体
绘制左侧角色的左臂
绘制左侧角色的右臂
绘制左侧角色的左腿
绘制左侧角色的右腿
编写右侧角色的对话
从右侧角色的头部画一条线到对话框
...
```

啊！这要写好多东西。这可不是《写给想得腕管综合征的程序员的 C++》！而且当我们开始编码时，我们会发现额外的输入只是我们最不担心的问题。两倍的代码意味着五倍的出错机会。（这在数学上可能不成立，但根据经验，这还算保守的。）

正如前一章所述，你编写算法，进行走查，编写程序，然后运行它。接着你发现一个错误——比如，对话框放错了位置——然后修复它。在*其中一*帧里修复了。其他帧，你忘了修复。更多的错误。

最好遵循前面提到的代码复用黄金法则：将绘制对话框的代码放入一个函数中，并在需要时调用。

因此，我们将把算法（以及后续的代码）打包成函数，以实现代码复用。^(²⁹) 下面是 `main` 可能的样子：

```
主程序：
为窗口设置标题
绘制第 1 帧；等待用户按键
绘制第 2 帧；等待用户按键
绘制第 3 帧；等待用户按键
绘制第 4 帧；等待用户按键
```

我作弊了吗？我实际上并没有说如何*做*任何事情。嗯，这也不完全正确：我说了如何做*所有事情*！只是没有详细说明。只要我在另一个函数中给出这些细节——比如一个名为 `draw frame` 的函数——这就不是问题：

```
绘制帧：
清屏
绘制左侧角色及其对话框
绘制右侧角色及其对话框
```

我又一次把大部分工作推后了！（对于一个懒惰的程序员，你还能指望什么呢？）但这没问题：`draw frame` 是一个连贯的任务。只要 `draw character` 和 `draw dialog` 能正常工作，我们就没问题。

```
绘制角色：
将头部绘制为圆形
绘制身体，一条线
绘制手臂，两条线
绘制腿部，两条线
绘制对话框
绘制线条
绘制文本
```

我们经历的过程——从主程序开始，编写它的子任务，然后编写子任务的子任务，依此类推，直到我们深入到知道如何用 C++ 编写的具体内容（绘制线条、圆形和文本）——被称为*自顶向下设计*，这就是我们编写程序的方式。（那些想在这里指出其他软件工程技术的人是对的，但你总得从某个地方开始。）

我们仍然需要细节，但我暂时先不展开，因为我想谈谈如何决定哪些代码片段应该被做成函数。

首先，如果代码是**可重复的**，我应该将其做成函数。`draw character` 很可能会被重复使用。将其做成函数意味着它*可以*被重复使用（正如我们在 `主程序` 中看到的那样）。

前面的例子（`draw character` 等）也是**连贯的**任务——就像我们已经见过的函数，如 `sqrt`、`sin`、`SSDL_RenderText` 等。为什么不做一个函数 `SSDL_RenderPrintSin` 来“计算一个角度的正弦值并将其打印在屏幕上”呢？描述它需要更长时间，这暗示了它的通用性会较差。（你多久需要打印一次正弦值？）最好将其分解为每个只做*一件事*的函数。

另一个标准是，一个函数应该**足够短以便理解**。如果它大到无法在屏幕上完整显示，那么在你编写和调试时，就很难理解它在做什么。一旦它超过一屏的长度，就应将其分解为子任务。

### 函数黄金法则

如果代码是可重复的、构成一个连贯的任务，或者是另一个即将超过一屏长度的函数的一部分，就应将其做成函数。

### 额外内容

心理学家^(³⁰)测量了大脑同时感知多件事物的能力，并确定一个人一次大约可以思考七件事。例如，阅读这些数字，然后将视线从页面上移开，看看你是否能重复它们。

5 7 16 19 28 29 32

现在尝试用这组数字序列来做。有点困难吗？

5 7 16 19 28 29 32 3 8 12 26 32 14 19 7 50 2 19 18 33 25 11 36 41 1

关键在于，你无法一次性在脑海中记住任意长的数据集。一个长达数百页——甚至一页——的主程序版本都太长而难以理解。

我们有了算法。既然它包含了函数，让我们借助“如何编写函数”中的第三个问题来确定每个新函数的参数：每个函数需要什么来开始？`draw Frame` 绘制一帧；它需要对话框。这包含两部分：左侧角色的对话框和右侧角色的对话框。由于简笔画人物不移动，这些应该就够了。

```
主程序：
为窗口设置标题
绘制第 1 帧（左侧角色的对话框，右侧角色的对话框）；
等待用户按键
绘制第 2 帧（左侧角色的对话框，右侧角色的对话框）；
等待用户按键
绘制第 3 帧（左侧角色的对话框，右侧角色的对话框）；
等待用户按键
绘制第 4 帧（左侧角色的对话框，右侧角色的对话框）；
等待用户按键
```

`draw dialog` 需要对话框（显而易见），所以我们将它传入。它还需要知道将其放在哪里（左侧角色的区域，还是右侧角色的区域）。

`draw character` 除了位置不同外始终相同，所以它只需要位置信息。

因此，以下是最终的算法。代码复用很多；很好。我用来帮助绘图的方格纸表示见图 7-12。

```
绘制帧（左侧角色的对话框，右侧角色的对话框）：
绘制角色（左侧 x 坐标，左侧 y 坐标）；
绘制对话框（左侧 x 坐标，左侧 y 坐标，左侧角色的对话框）
绘制角色（右侧 x 坐标，右侧 y 坐标）；
绘制对话框（右侧 x 坐标，右侧 y 坐标，右侧角色的对话框）
绘制角色（x 坐标，y 坐标）
将头部绘制为圆形
绘制身体，一条线
绘制手臂，两条线
绘制腿部，两条线
绘制对话框（x 坐标，y 坐标，对话框）
绘制线条
绘制文本
```

![../images/477913_1_En_7_Chapter/477913_1_En_7_Fig12_HTML.jpg](img/477913_1_En_7_Fig12_HTML.jpg)

图 7-12

用于绘制卡通帧的方格纸

程序见示例 7-4。结果发现，`等待用户按键` 不仅仅是简单地调用 `SSDL_WaitKey()`：为了用户友好，我想要一个提示，并且希望它位置合适。这个任务重复且编写繁琐，因此遵循代码复用黄金法则，它有了自己的函数。输出见图 7-13。



```
//Program to display a 4-panel comic strip with stick figures.
//            -- from _C++ for Lazy Programmers_
#include "SSDL.h"
//function prototypes
void drawFrame    (const char* leftDialog, const char* rightDialog);31
void drawCharacter(int x, int y);
void drawDialog   (int x, int y, const char* dialog);
void hitEnterToContinue (); //wait for user to hit Enter
int main (int argc, char** argv)
{
//Set up:  window title and font
SSDL_SetWindowTitle ("My own 4-panel comic");
const SSDL_Font COMIC_FONT = SSDL_OpenSystemFont("comic.ttf",18);
SSDL_SetFont (COMIC_FONT);
//Now the four frames
drawFrame  ("Somebody said something really nasty\nto me "
"on Internet.\nSo I put him in his place.",32
"Maybe it's not a him.\nMaybe it's a her.  "
"You never know.");
hitEnterToContinue();
drawFrame  ("OK, her.  Whatever.  She kept saying\nall this "
"stuff about how superior\nshe was.  I found "
"a spelling error and\ntold her she can't even "
"spell so she\nshould just shut up.",
"If it's a her.  It *might* be a him.\nThe point "
"is we just don't know.");
hitEnterToContinue();
drawFrame  ("The *point* is, he went on a rant about\nhow you "
"can spell things like \"b4\"\nand so on in l33t, "
"and I told him l33t\nis for lusers -- with a u, "
"you know.\nThen he told me I misspelled \"loser.\"",
"If it's a him.  It could be both.\nSometimes "
"married people\nshare accounts.");
hitEnterToContinue();
drawFrame  ("You're making me crazy!",
"Can I have the URL for that forum?\nI'm not "
"done yet.");
hitEnterToContinue ();
return 0;
}
void drawFrame (const char* leftDialog, const char* rightDialog)
//draw a cartoon's frame, given dialog for each of two characters
{
const int LEFT_X  =   0, LEFT_Y  = 20;
const int RIGHT_X = 320, RIGHT_Y = 40;
//right character is drawn a little lower
//it doesn't look so much like a mirror image
SSDL_RenderClear ();      //clear background to black
drawCharacter    (LEFT_X,  LEFT_Y);
drawDialog       (LEFT_X,  LEFT_Y,  leftDialog);
drawCharacter    (RIGHT_X, RIGHT_Y);
drawDialog       (RIGHT_X, RIGHT_Y, rightDialog);
}
void drawCharacter (int x, int y)
//draw a stick-figure character, with its dialog at the top.
// The upper-left corner of it all is x, y.
{
enum {HEAD_RADIUS = 45};
SSDL_RenderDrawCircle (x+140, y+195, HEAD_RADIUS);  //draw head
SSDL_RenderDrawLine   (x+142, y+240, x+140, y+340); //draw body,
//slightly angled
SSDL_RenderDrawLine   (x+142, y+260, x+115, y+340); //draw arms
SSDL_RenderDrawLine   (x+142, y+260, x+165, y+342);
SSDL_RenderDrawLine   (x+140, y+340, x+100, y+420); //draw legs
SSDL_RenderDrawLine   (x+140, y+340, x+157, y+420);
}
void drawDialog (int x, int y, const char* dialog)
//Draw the dialog for a character, with a line connecting
// it to the character.  x, y is the upper-left corner of
// the whole set (dialog plus character)
{
//line linking character to dialog
SSDL_RenderDrawLine (x+90, y+100, x+112, y+130);
//dialog itself
SSDL_RenderText (dialog, x+20, y);
}
void hitEnterToContinue()
{
//How far up to put the "Hit a key" message
const int BOTTOM_LINE_HEIGHT = 25;
//More succinct than "Hit any key to continue but not
// Escape because that ends the program"
SSDL_RenderTextCentered("Hit Enter to continue",
SSDL_GetWindowWidth() / 2,
SSDL_GetWindowHeight() - BOTTOM_LINE_HEIGHT);
SSDL_WaitKey();
}
Example 7-4
A program to do a 4-panel cartoon
```

![../images/477913_1_En_7_Chapter/477913_1_En_7_Fig13_HTML.jpg](img/477913_1_En_7_Fig13_HTML.jpg)

图 7-13

四格漫画程序的第 1 帧。其他帧类似，但有趣得多。

### 练习

1.  编写你自己的多格漫画：首先是算法（你肯定需要它！），然后是函数。

2.  在日本七夕节，人们通过在垂直纸条（*短册*）上写下愿望并将其系在竹子上来庆祝。编写一个程序，在屏幕上生成多个*短册*，并像图 7-14 那样垂直书写文字。

    ![../images/477913_1_En_7_Chapter/477913_1_En_7_Fig14_HTML.jpg](img/477913_1_En_7_Fig14_HTML.jpg)

    图 7-14

    练习 2 的短册

脚注 1   2   3   4   5

