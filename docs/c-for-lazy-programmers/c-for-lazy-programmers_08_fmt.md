# 8. 函数（续）

关于函数的更多内容：随机数函数、布尔函数、可变参数以及变量的作用域（可见性）。

## 随机数

> *任何认为可以通过算术方法产生随机数的人，当然都处于罪恶之中。*
>
> ——约翰·冯·诺依曼，FORTRAN 的发明者（Goldstine, 1972）

随机数不仅对游戏有用。它们对模拟（预测某些系统的平均行为）和科学计算也很有用。你可以告诉别人你学习它们的原因。不是为了游戏。真的。

但计算机是有序的机器。正如冯·诺依曼所知，它们无法真正生成随机数。我想你可以把计算机摔在地上，看看它如何落地，但那样你还怎么在上面玩纸牌游戏呢？

### 制作一个随机数生成器

我们要做的是生成一系列数字，这些数字在人类观察者看来是*随机*的——但实际上，如果你知道计算机是如何运作的，它们是完全可预测的。

在示例 8-1 中，`%` 运算符（称为“模运算”）的意思是“除以并取余数”。例如，`36%10` 的结果是 6，因为 36 除以 10 的余数是 6。

回忆一下第 3 章的内容，`A += B` 表示 `A = A+B`；`*=` 和 `%=` 的定义类似。

```
int rand () //返回一个伪随机整数
{
static unsigned int seed = 76;
static const unsigned int INCREMENT = 51138;
static const unsigned int MULTIPLIER= 21503;
static const unsigned int MODULUS   = 32767;
seed += INCREMENT;
seed *= MULTIPLIER;
seed %= MODULUS;
return seed;
}
示例 8-1
一个随机数生成器
```

这里的 `static` 关键字意味着这些变量只会在函数第一次被调用时创建一次，并且在程序运行期间一直存在。通常，函数内部的局部变量会在每次调用函数时重新创建。但我们希望 `seed` 能够被持续记住，这样每次调用时就能基于之前的状态得到不同的结果。我们还将 `const` 变量设为 `static`，这样每次调用函数时就不需要重新初始化它们了。

假设 `seed` 的初始值是 76。加上 `INCREMENT`；乘以 `MULTIPLIER`；然后除以 `MODULUS` 并取余数。新值是多少？你心算不出来吧？

其他人也算不出来。如果你反复调用这个函数，你会得到一系列很大的数字，如果不进行数学计算，你无法预测它们。它看起来是随机的，但实际上不是：21306 20152 10309 31100……

不过，我们通常不想要这么大的数字。没问题：我们可以轻松地将它们缩小到可管理的范围。下面是一些例子：

```
int numberLessThanTen = rand()% 10;
```

这会得到一个 0 到 9 之间的数字——因为除以 10 后，最大的余数是 9。

```
int oneThroughTen = rand()%10 + 1;
```

现在我们得到了 1 到 10 之间的数字：7 3 10 1 6……

就是这么做的。

还有一件事我们需要考虑。我们是否总是希望从同一个数字 76 开始？如果是这样，我们会得到一个看似随机的数字序列……但它将永远是*同一个*序列！比如说，如果我们正在制作一个纸牌游戏，我们抽到的牌将总是以相同的顺序出现。

你可能见过一个*要求*提供种子的游戏。如果其中一个选项是“选择游戏”，并且你可以输入一个数字，那么你实际上就是在初始化随机数生成器的种子。示例 8-2 修改了代码以支持这一点。

```
unsigned long int seed;          //当前随机数种子
void srand (unsigned int what)  //启动随机数生成器
{
seed = what;
}
int rand ()                 //返回一个伪随机整数
{
static const unsigned int INCREMENT = 51138;
static const unsigned int MULTIPLIER= 21503;
static const unsigned int MODULUS   = 32767;
seed += INCREMENT;
seed *= MULTIPLIER;
seed %= MODULUS;
return seed;
}
示例 8-2
一个完整的随机数生成器
```

你调用 `srand`（s 代表“seed（种子）”？还是“start（开始）”？对我来说都行）来启动你的序列。随后对 `rand` 的调用会依次获取序列中的下一个数字。

现在，这有一个严重的缺点：变量 `seed` 是在任何函数外部声明的。这意味着整个程序中的任何函数都可以修改它。我们尽可能避免使用全局变量——但在这种特殊情况下，没有其他更好的办法：`srand` 和 `rand` 都需要访问它。

我现在肯定上了“淘气鬼”名单了。抱歉，圣诞老人。

### 使用内置的随机数生成器

好消息：除了你之外，其他程序员也想要使用伪随机数！因此，示例 8-2 中展示的函数已经包含在你的编译器中。使用方法如下：

```
#include   //用于 srand, rand
int main (int argc, char** argv)
{
srand (someNumber); //启动随机数生成器
...
```

`cstdlib` 代表“C 标准库”。`cstdlib` 为我们提供了 `rand`、`srand` 以及其他函数。

当然，我对那个 `someNumber` 不太满意。它从哪里来？我们可以让用户通过输入一个种子来选择游戏。这可行，但会增加用户的工作量。

更好的方法是：从计算机获取这个数字。但我们如何确保每次得到的数字都不同呢？

查询时钟。

每次你重新启动程序，时间都不同。如果我们能基于时间给 `srand` 一个数字，那么每次都会得到不同的序列。

方法如下。

```
#include    //用于 srand, rand
#include      //用于 time
int main (int argc, char** argv)
{
srand ((unsigned int) time (nullptr));
...
```

`ctime` 包含一个 `time` 函数，它返回自格林威治标准时间 1970 年 1 月 1 日午夜以来的秒数。我们不在乎起始点，但我们在乎的是这个返回值每秒都会不同——这样我们就能得到不同的游戏。

它返回一个 `time_t` 类型的值，这是一种 `int` 类型。`srand` 需要 `unsigned int` 类型；我们进行类型转换，这样编译器就不会给出警告。

不要担心 `nullptr` 是什么意思；我们稍后会讲到。

**srand 的黄金法则**

只调用*一次*，像这样：`srand (time (nullptr));`

如果你多次调用它，你会多次重置“随机”数序列——并且你得到的前几个“随机”数（直到秒数改变）将是相同的。只调用一次；这就足够了。

现在，作为一个例子，让我们尝试一个程序，它模拟掷一对骰子（就像在双骰子游戏中一样），并告诉你结果如何。第一次掷骰，如果得到 2、3 或 12，你就输了。得到 7 或 11 则赢。其他任何数字就是你的“点数”，用于后续下注。

算法：

```
main:
用 srand 初始化
掷两个骰子
打印掷出的结果
打印你的赌注结果
等待用户按键
```

如何掷一个骰子？问得好。

```
roll die:
选取一个 1 到 6 的随机数。
```

我该怎么做？和之前一样：除以范围并取余数，然后加 1。

```
roll die:
return rand () % 6 + 1
```

程序在示例 8-3 中；输出结果在图 8-1 中。

```
//双骰子游戏中的一步
//          -- 摘自《C++ for Lazy Programmers》
#include           //用于 time 函数
#include         //用于 srand, rand
#include "SSDL.h"
enum { SIDES_PER_DIE = 6 };
int rollDie ();          //掷一个六面骰子
int main (int argc, char** argv)
{
srand ((unsigned int) (time (nullptr)));
//这启动了随机数生成器
//每个程序只调用一次
SSDL_SetWindowTitle ("Craps roll");
sout << "准备好掷骰了吗？按任意键继续。\n";
SSDL_WaitKey ();
int roll1 = rollDie (), roll2 = rollDie ();
sout << "你掷出了 " << roll1 << " 和 " << roll2;
switch (roll1 + roll2)
{
case  2:
case  3:
case 12: sout << " -- 双骰子。你输掉了过线注。\n";
break;
case  7:
case 11: sout << " -- 天生赢家。你赢得了过线注。\n";
break;
default: sout <<"，所以 " << roll1 + roll2 << " 是你的点数。\n";
}
sout << "按任意键结束。\n";
SSDL_WaitKey();
return 0;
}
int rollDie () { return rand() % SIDES_PER_DIE + 1; }
示例 8-3
一个执行双骰子掷骰的程序，演示 srand 和 rand 的用法
```

![../images/477913_1_En_8_Chapter/477913_1_En_8_Fig1_HTML.jpg](img/477913_1_En_8_Fig1_HTML.jpg)

图 8-1

双骰子程序（示例 8-3）的输出结果

### 反调试

在调试程序时，`你可能希望每次都能获得相同的伪随机数序列`：如果出现问题，你希望每次都以相同的方式出错，以便修复它。如果是这样，请将 `srand (time (nullptr))` 替换为 `srand (someInteger)`，直到调试完成。

现在，一些可能出错的情况：

*   **你反复得到相同的随机数。** 早期常见的原因之一是：你不断调用 `srand (time (nullptr))`。或者你可能根本没有调用它。解决方法：在程序开始时*只*调用一次 `srand`。

### 练习

1.  在纸上写下你认为 20 次抛硬币可能产生的序列。然后编写一个程序来抛硬币，并告诉用户结果。输出可能如下所示：

    ```
    你想抛多少枚硬币？ 20
    结果如下：HTTHTHHHTTHHTTTTTHHT
    共 9 次正面，11 次反面。
    ```

    这个序列符合你的预期吗？

2.  掷一个 6 面骰子，需要掷多少次才能掷出 6？先编写算法，然后编写并测试一个程序，持续掷骰直到掷出 6，并报告所需的次数。

    现在重复这个过程一千次，并报告平均值。

3.  与电脑对战，或与其他玩家对战，使用陀螺，直到有人输光所有筹码。你可以在维基百科或其他地方找到规则。

4.  欢迎来到《价格猜猜猜》，请上台！这次我们的任务是找出经典“蒙提霍尔问题”的正确答案。

    ![../images/477913_1_En_8_Chapter/477913_1_En_8_Figa_HTML.jpg](img/477913_1_En_8_Figa_HTML.jpg)

    你可以在 1、2 或 3 号门之间选择。其中一扇门后面是一辆保时捷和一座南太平洋岛屿的清晰产权；另外两扇门后面是放了快一周的披萨、一只山羊和一盒通心粉奶酪。尽管放弃通心粉奶酪很难，但你一心想要保时捷和岛屿。

    你选择了一扇门。然后主持人打开了另一扇门，一扇后面没有奖品的门。（如果你选错了，他会打开唯一另一扇没有奖品的门。如果你选对了，他会随机选择一扇没有奖品的门。）他给你一个换门的机会。

    你应该换吗？

    编写一个程序来模拟整个过程，并重复大量次数。（什么是合理的大量次数？你来决定。）确保完成每一步，一直到确定玩家换到的门，并将其与有奖品的门进行比较。（简化问题可能是有效的，但简化可能会让你出错。另外，找到一种方法来识别换到的门也很有趣。）

    如果你换门，获胜的百分比是多少？如果是 50% 或接近，那换不换应该无关紧要。

    那么，换门到底有没有影响？

### 额外内容

蒙提霍尔问题是一个经典的概率问题，曾由《Parade》杂志“Ask Marilyn”专栏的高智商作者玛丽莲·沃斯·莎凡特推广开来。她给出了正确答案……然后随着人们不断来信，她又写了几篇专栏。一个小学班级尝试多次运行这个场景（大概没有用电脑）来寻找答案。几位数学教授，附上他们的姓名和所属机构，写信要求她收回观点，评论诸如“你搞砸了！”和“你就是那只山羊！”之类的话。真是尴尬——对他们来说。

## 布尔函数

我们之前有过返回真或假值的函数：例如，第 5 章中的 `isupper`。下面是我会如何编写它（示例 8-4）。

```
bool isupper (char ch) // 返回 ch 是否为大写字母
{
bool result;
if (ch >= 'A' && ch <= 'Z')
result = true;
else
result = false;
return result;
}
示例 8-4
我自己的 isupper，一个布尔函数
```

所以如果 `ch` 在大写字母范围内，它返回 `true`，否则返回 `false`。另一方面，在示例 8-5 的版本中……如果 `ch` 在大写字母范围内，它返回 `true`，否则返回 `false`。它们做的事情完全相同。

```
bool isupper (char ch) // 返回 ch 是否为大写字母
{
return ch >= 'A' && ch <= 'Z';
}
示例 8-5
我自己的 isupper，一个更酷的版本（我认为）
```

你更喜欢哪一个？我喜欢简短的那个。选择你觉得最清晰的那个。萝卜青菜，各有所爱。

### 练习

1.  编写一个函数 `inRange`，给定一个数字以及上下界，判断该数字是否在边界之间。像通常情况一样，它不会打印任何内容，而是返回其答案。`main` 函数可以负责打印。

2.  先编写算法，然后编写代码，实现一个在屏幕上为“是”和“否”放置框的函数，以及另一个等待鼠标点击的函数，如果点击了“是”框则返回 `true`，如果点击了“否”框则返回 `false`，如果点击在两个框之外则继续等待。然后编写一个程序来演示这些函数的用法。

3.  利用上一个练习，设计并编写一个程序，用于判断你刚刚看到的生物是仙女、巨魔、矮人、精灵还是其他魔法生物，如同第 5 章“`char` 和 `cctype`”部分中的练习 1。由你来选择每种生物类型的区分特征。

## `&` 参数

如果你希望函数能提供多个值，或者修改已有的变量，该怎么办？函数只能返回一个值。^(³³)

用糖果机的类比来说，你一次只能产出一种产品。既然如此，我们需要一种不同的机器：它能接收一种甜点并对其进行改造（烘烤、加糖霜，等等）。

我想要的函数是能交换值的函数：`swap(x, y)` 应该让 `x` 变成 `y` 原来的值，`y` 变成 `x` 原来的值。这是我的第一次尝试：

```cpp
void swap (int arg1, int arg2)
{
    arg1 = arg2; arg2 = arg1;
}
```

我们来追踪一下这个过程。以下是这些变量在过程中的状态。假设初始值分别为 5 和 10（图 8-2）。

![../images/477913_1_En_8_Chapter/477913_1_En_8_Fig2_HTML.png](img/477913_1_En_8_Fig2_HTML.png)
图 8-2 `swap` 的执行过程：第一次尝试

变量就像一个盒子，里面只能装一个值。如果你想交换手里的东西，你会怎么做？你会找个地方先放一个物品——一个临时存放区。如果计算机要交换，它也需要第三个位置：一个临时变量。这样应该能行（见图 8-3）。

![../images/477913_1_En_8_Chapter/477913_1_En_8_Fig4_HTML.png](img/477913_1_En_8_Fig4_HTML.png)
图 8-4 调用 `swap` 之前的 `main`

![../images/477913_1_En_8_Chapter/477913_1_En_8_Fig3_HTML.png](img/477913_1_En_8_Fig3_HTML.png)
图 8-3 `swap`：第二次尝试

```cpp
void swap (int arg1, int arg2)
{
    int temp = arg1; arg1 = arg2; arg2 = temp;
}
```

现在我们来看看调用它时会发生什么。

```cpp
int main (int argc, char** argv)
{
    int x=5, y=10;
    swap (x, y);
    ...
}
```

我们从 `main` 开始（图 8-4）。

然后我们调用 `swap`。编译器会创建一个 `swap` 函数的实例——包含它所需的变量和其他信息，并将参数从 `main` 复制到形参中（图 8-5）。

![../images/477913_1_En_8_Chapter/477913_1_En_8_Fig5_HTML.png](img/477913_1_En_8_Fig5_HTML.png)
图 8-5 `swap` 开始执行

我们重复之前的过程，成功交换了 `arg1` 和 `arg2`（图 8-6）。

![../images/477913_1_En_8_Chapter/477913_1_En_8_Fig6_HTML.png](img/477913_1_En_8_Fig6_HTML.png)
图 8-6 `swap` 完成

现在 `swap` 执行完毕，所以它可以消失了（图 8-7）。

![../images/477913_1_En_8_Chapter/477913_1_En_8_Fig8_HTML.png](img/477913_1_En_8_Fig8_HTML.png)
图 8-8 使用 `&` 参数调用 `swap`

![../images/477913_1_En_8_Chapter/477913_1_En_8_Fig7_HTML.png](img/477913_1_En_8_Fig7_HTML.png)
图 8-7 `swap` 消失

我想这过程挺有趣，但……我们不是应该修改 `main` 中的 `x` 和 `y` 吗？

实际上，我们修改的是 `swap` 的局部变量 `arg1` 和 `arg2`。当 `swap` 消失时，它们也随之消失。

解决方案是在参数的类型后面加上 `&`。这样 `arg1` 和 `arg2` 就不再是传入值的副本，而是临时的别名：只要我们在 `swap` 调用中，`arg1` 就是 `x`。`&` 代表别名（A for ampersand, A for alias）。

```cpp
void swap (int& arg1, int& arg2)
{
    int temp = arg1; arg1 = arg2; arg2 = temp;
}
```

调用该函数（图 8-8）……

由于 `arg1` 就是 `x`，`arg2` 就是 `y`，我们对 `arg1` 和 `arg2` 所做的操作，实际上就是对 `x` 和 `y` 所做的操作。因此 `x` 和 `y` 确实被修改了（图 8-9）。

![../images/477913_1_En_8_Chapter/477913_1_En_8_Fig9_HTML.png](img/477913_1_En_8_Fig9_HTML.png)
图 8-9 `swap` 现在真的交换了！

函数执行完毕并消失（图 8-10），此时 `x` 和 `y` 已被交换。

![../images/477913_1_En_8_Chapter/477913_1_En_8_Fig10_HTML.png](img/477913_1_En_8_Fig10_HTML.png)
图 8-10 `swap` 完成（且正确）

那么，什么时候应该通过 `&` 从函数获取值，什么时候应该使用 `return` 语句呢？目前来说，如果你恰好只有一个值要返回，就用 `return`。如果你有多个值，就需要一个包含 `&` 的参数列表。

### 函数参数与 `return` 的黄金法则（版本 1）

如果函数不向调用函数提供任何信息，其返回类型为 `void`。

如果它提供一个信息，其返回类型就是该信息的类型。

如果它提供多个信息，其返回类型为 `void`，并且这些信息通过使用 `&` 的参数列表提供。

### 防错指南

**函数似乎修改了它的参数；但离开函数后，它们却保持不变。** 这是因为忘记了 `&`。这是一个常见且令人抓狂的错误。

### 练习

1.  编写一个算法，并实现一个函数，用于在屏幕上生成一个随机位置，并将其提供给调用它的函数。然后使用该函数在窗口的随机位置填充星星（点）。运行几次，确保不会每次都得到相同的图案。

2.  编写一个函数来使颜色变暗。方法如下：将红色、绿色和蓝色各减半。这意味着你需要对红、绿、蓝的 `int` 值进行操作，而不是对 `SSDL_CreateColor` 提供的 `SSDL_Color` 进行操作。然后使用这个函数生成一系列颜色逐渐变暗的点。询问用户初始值。

3.  编写一个函数来求解二次方程。解为 ![$$ \left(\mathrm{b}+\sqrt{{\mathrm{b}}²-4 ac}\right)/2\mathrm{a} $$](img/477913_1_En_8_Chapter_TeX_IEq1.png) 和 ![$$ \left(-\mathrm{b}+\sqrt{{\mathrm{b}}²-4 ac}\right)/2\mathrm{a} $$](img/477913_1_En_8_Chapter_TeX_IEq2.png)（区别在于 b 前面的负号）。这可能有 2 个解，或 1 个解（如果两个解相同），或 0 个解（如果被开方数 b² − 4ac 为负数）。因此，向主程序提供解以及一个表示解个数的参数。（如果解个数为 0，解的内容无关紧要。）

## 标识符作用域

标识符（即变量名、函数名或其他已定义的名称）的**作用域**是指其具有意义的区域。

以 `swap` 示例为例。在示意图中，我们看到 `x` 和 `y` 位于 `main` 内部（事实也确实如此）；`arg1`、`arg2` 和 `temp` 位于 `swap` 内部（事实也确实如此）。函数内部的变量不能被其他函数看到或干扰。这意味着外部代码*无法*破坏它们。这就是模块化：将不同的部分分开，主要是为了安全性。

为了进一步探讨作用域，请参考示例 8-6。

```cpp
//Program which takes you through successive angles
//            in 30-degree increments
//            -- from _C++ for Lazy Programmers_
#include  //for sin, cos
#include "SSDL.h"
enum { LINE_LENGTH = 200};
enum { CENTER_X = 320, CENTER_Y = 240 };
const float PI = 3.14159F;
double degrees2Radians (double angle); //conversion
void   drawAngle       (double angle); //draw 2 lines,
                                       //given angle between
int main (int argc, char** argv)
{
    SSDL_SetWindowTitle ("See some angles.  "
                         "Hit a key to go between frames.");
    double currentAngle = 0.0;
    while (! SSDL_IsQuitMessage () && currentAngle < 360.0)
    {
        static const double ANGLE_INCREMENT = 30.0;34
        SSDL_RenderClear();        //clear screen
        SSDL_SetCursor (0, 0);     //draw angle
        sout << "Angle:  " << currentAngle << "\n";
        drawAngle (currentAngle);
        SSDL_WaitKey ();           //wait for user
        currentAngle += ANGLE_INCREMENT;
                                   //go on to next angle
    }
    return 0;
}
//converts degrees to radians -- since 180 degrees = PI radians
double degrees2Radians (double angle) {      return angle * PI / 180; }
void drawAngle (double angle)
{
    //length of base of a right triangle is hypotenuse * cos(angle)
    //length of vertical is hypotenuse * sin (angle)
    //sin and cos expect radians, so we must convert
    int base     = int (LINE_LENGTH*cos(degrees2Radians (angle)));
    int vertical = int (LINE_LENGTH*sin(degrees2Radians (angle)));
    //draw horizontal line...
    SSDL_RenderDrawLine (CENTER_X, CENTER_Y,
                         CENTER_X+LINE_LENGTH, CENTER_Y);
    //then we'll add the base to the center X, to get the ending X
    //and  we'll add the vertical to center Y, to get the ending Y
    //draw line elevated by given angle
    SSDL_RenderDrawLine (CENTER_X, CENTER_Y,
                         CENTER_X+base, CENTER_Y-vertical);
    //Why -vertical, not +vertical?  Because positive y is down
}
```
示例 8-6 一个绘制角度的程序

如图 8-11 所示，定义可以进入花括号对 `{}` 内部，但不能出来。（有点像狩猎掩体：如果你在掩体里，可以看到外面的东西，但外面的人看不到你。）所有人都能看到 `LINE_LENGTH`、`CENTER_X`、`CENTER_Y` 和 `PI`，因为它们位于所有代码之外，并且定义总是可以进入；因此 `drawAngle` 可以使用 `CENTER_X` 等，`degrees2Radians` 可以使用 `PI`。除了其所属的 `drawAngle` 之外，没有人能看到 `base` 和 `vertical`，因为它们无法离开声明它们的 `{}`。类似地，除了 `main` 之外，没有人能看到 `currentAngle`，而 `ANGLE_INCREMENT` 只能在 `while` 的 `{}` 内部被看到。

![../images/477913_1_En_8_Chapter/477913_1_En_8_Fig11_HTML.png](img/477913_1_En_8_Fig11_HTML.png)
图 8-11 标识符作用域。`{}` 外部的定义可以在内部被看到；内部的定义不能在外部被看到。尝试引用它们会得到类似“标识符未找到”或“未声明”的错误。

那么函数之间如何共享信息呢？通过参数列表和 `return` 语句。

### 标识符作用域的黄金法则

标识符不能在声明它们的 `{}` 外部被看到。

## 关于算法的最后说明

通过我们的练习，我们一直在为所做的事情编写算法，正如第 6 章所建议的那样。我不会再反复提醒，但现在我要做一个概括性的陈述：最好养成这个习惯。跳过这一步似乎很偷懒，但总体而言工作量更大，所以偷懒的做法是：在编写算法的步骤中解决如何实现的问题。然后编码就会相对容易。

脚注 1   2