# 3. 数字

数字是驱动计算机世界运转的核心，所以让我们来探讨如何让计算机为我们处理这些数字。

## 变量

变量可能看起来像我们在代数中使用的字母——比如 `y=mx+b` 之类的东西——但在 C++ 中，它们只是用来存储数字（以及其他内容）的地方。示例 3-1 展示了创建变量时的样子。

表 3-1

算术运算符

| 运算符 | 含义 |
| --- | --- |
| `+` | 加法 |
| `-` | 减法、取负 |
| `*` | 乘法 |
| `/` | 除法 |
| `%` | 取模 |

```
int main (int argc, char** argv)
{
int    seasonsOfAmericanIdol             = 17;
//过一段时间你就记不清了
float  hoursIveWatchedAmericanIdol        = 424.5F;
//错过了一集的一半，真可惜
double howMuchIShdCareAboutAmericanIdol   = 1.0E-21;
//1x10 的 -21 次方
double howMuchIDoCareAboutAmericanIdol    = 0.000000000000001;18
//既然我不在乎，为什么还要看呢？
...
}
```

示例 3-1
关于我对《美国偶像》痴迷的变量声明

这定义了一个整型变量；一个 `float` 变量，可以包含小数位；以及两个 `double` 变量，可以包含两倍的小数位。（具体位数取决于你使用的机器。）

`324.5F` 末尾的 `F` 表示它是一个 `float` 类型的值，而不是 `double` 类型。（如果你不指定，默认为 `double` 类型。）如果你混淆了它们，编译器可能会发出警告。为了避免这种警告，我通常使用 `double` 并忽略 `F`。

`1.0E-21` 是 C++ 中表示 `1.0x10²¹` 的方式。

你可以将 `main` 函数视为包含一些具有这些名称的位置，每个位置都可以存储相应类型的值（参见图 3-1）。

![../images/477913_1_En_3_Chapter/477913_1_En_3_Fig1_HTML.png](img/477913_1_En_3_Fig1_HTML.png)

图 3-1

`main` 中存储值的变量

我们在创建这些变量时，就在同一行给它们赋了值。我们并非必须这样做，但这是一个好习惯。当你发现银行账户里的钱数大约是 -6800 万时，会很失望，因为你没有告诉计算机用什么值来初始化它，而那个内存空间恰好以一个非常不合适的数字开始。

### 变量的黄金法则

初始化它们。

使用描述性的名称也很有好处，就像图3-1中那样。在代码中搜索试图找出 `"z"` 或 `"x"` 的含义是很令人沮丧的。但你很清楚 `seasonsOfAmericanIdol` 是什么意思。

变量名以字母开头（可能前面有 `_`），之后可以包含数字。大小写很重要：`temp` 和 `Temp` 是不同的变量。

### 补充说明

变量和常量名应该具有描述性，并且不应该与 C++ 中的任何内置关键字（如 `const`、`int`、`enum` 等）相同。

按惯例，C++ 常量用全大写字母书写，以向程序员“呐喊”这是一个常量，而不是变量。为了分隔连在一起的单词，请使用 `_`：例如 `MAX_LENGTH`。

![../images/477913_1_En_3_Chapter/477913_1_En_3_Figa_HTML.png](img/477913_1_En_3_Figa_HTML.png)

你觉得它是怎么得名的？

变量名的命名约定很灵活。我倾向于使用“驼峰式”变量：当你将单词连在一起组成变量名时，除了第一个单词外，其他单词首字母大写：例如 `firstEntry`、`minXValue`。我将首字母大写保留给自定义类型，如 `SSDL_Image`。开头的 `_` 保留给编译器自己的标识符。还有其他约定；无论你使用哪种约定，最好尽可能清晰。

## 常量

我们已经使用 SSDL 类型创建过常量：

```
const SSDL_Color MAHOGANY   = SSDL_CreateColor    (192,  64,   0);
const SSDL_Font  FONT       = SSDL_OpenSystemFont ("times", 18);
```

正如你所料，你也可以对内置类型这样做：

```
const double PI = 3.14159265359;
```

对于任何不允许改变的值，使用常量都是一个好主意。（`PI` 确实是一个典型的例子。）

对于整数类型，还有一种更省事的选项：

```
// 我们可能绘制的方框的位置和尺寸
enum {BOX_LEFT=100, BOX_TOP=50, BOX_WIDTH=200, BOX_HEIGHT=100};
```

这为我们提供了四个常量值，并且比编写以下代码更简单：

```
const int BOX_LEFT  =100;
const int BOX_TOP   = 50;
const int BOX_WIDTH =200;
const int BOX_HEIGHT=100;
```

关于 `enum` 的更多用法，请参见第 10 章。^(¹⁹)

### 提示

`enum` 是一种快速、简单的声明常量值的方法（只要它们是整数）。

### 何时使用常量，而非字面值

什么时候应该使用像 `BOX_LEFT` 这样的常量符号，什么时候应该使用像 `100` 这样的字面值？答案几乎总是：使用常量，而不是裸字面值。有两个原因。

一个是清晰性，如前所示。当你回顾你的程序时，你看到（比方说）一个对 `7` 的引用。七什么？一周的天数？七宗罪的数量？你编写第一个程序时的年龄？你必须像侦探一样去弄清楚它，特别是如果你的程序中有不止一个 `7`。侦探工作可不是懒人干的。最好用一个清晰的名字来记录它。

另一个原因是，你可能会发现你使用的数字是错误的。例如，按照惯例有七宗罪，但在程序员术语中，使用像 `7` 这样的裸数字字面量本身就是一桩相当致命的罪过。所以，也许那个 `enum {NUMBER_OF_DEADLY_SINS = 7};` 需要更新为 `8`。如果你使用了这个 `enum`，你只需要修改一行代码。如果你在整个程序中到处使用 `7`，你就得逐一判断哪些 `7` 需要修改，哪些可以保留。工作量太大了。

归根结底是清晰性。我们不会回到第 1 章的“虫子脸”程序，并用 `const` 替换其中的数字，因为那会使程序更难理解：每个值都是唯一的，给它们命名并不会让代码更清晰。（反正我们有注释来说明其含义。）但“虫子脸”程序是个例外。通常，值都应该被命名。

### 常量的黄金法则

任何时候，只要一个数字字面量的用途不是一目了然，就应将其定义为一个常量符号，使用全大写字母，并在每次引用它时使用该名称。

## 数学运算符

无论你使用的是 `float` 和 `double` 类型还是 `int` 类型，以下都是你可以在 C++ 中使用的算术运算符（表 3-1）。

它们的使用方式如你所料：`2.6+0.4` 或 `alpha/beta` 或 `-2*(5+3)`。

### 整数除法

早在你学习分数之前，当你只使用整数时，结果总是整数：5 除以 2 等于 2，余数为 1。C++ 的整数除法也是如此：`5/2` 得到的不是 `2.5`（那是浮点值），而是另一个整数 `2`。

这可能会令人困惑。`1/2` 看起来确实应该是 `0.5`，但由于 `1` 和 `2` 是整数，`1/2` 也必须是整数：`0`。

与整数除法的方式保持一致，C++ 还提供了 `%`，即取模运算符，意思是“相除并取余数”。`5%2` 得到 `1`，即 5 除以 2 后的余数。`%` 只适用于 `int` 类型。我们将在第 8 章关于随机数的部分中看到更多关于 `%` 的内容。

### 赋值（=）运算符

我们已经在使用 `=` 了：

```
const SSDL_Color MAHOGANY    = SSDL_CreateColor  (192,  64,   0);
int    seasonsOfAmericanIdol = 13;
```

常量在初始化之后就不能再改变，否则它们就不叫常量了，但变量可以随时变化：

```
x = 5; y = 10;
x = 10;            // 我改变主意了：将 10 放入 X，替换掉 5
seasonsOfAmericanIdol = seasonsOfAmericanIdol + 1; // 又过了一年！耶！
```

后者的意思是：取出 `seasonsOfAmericanIdol` 内存位置中的数字；将其加 1；将结果值放回同一个位置。

它也可以这样写：

```
seasonsOfAmericanIdol += 1;
```

它们的意思相同：给 `seasonsOfAmericanIdol` 加 1。^(²⁰)

这同样适用于其他算术运算符：`-=`、`*=`、`/=` 和 `%=` 都以相同的方式定义。

### 一个跳板示例

现在，让我们通过一个使用数学进行运动模拟的程序来实践一下（示例 3-2）。有人正要从跳板上跳下。我们将逐秒绘制角色坠入水中的图像。

```
// 绘制跳水者路径的程序
//            -- 来自《懒人学 C++》
#include "SSDL.h"
int main(int argc, char** argv)
{
SSDL_SetWindowTitle("扑通！按任意键结束");
// 关于跳板的信息
enum {BOARD_WIDTH = 60, BOARD_THICKNESS = 8, BOARD_INIT_Y =20};
SSDL_RenderDrawRect(0, BOARD_INIT_Y,
BOARD_WIDTH, BOARD_THICKNESS);
//...水面
enum { SKY_HEIGHT = 440 };
SSDL_SetRenderDrawColor(BLUE);
SSDL_RenderFillRect(0, SKY_HEIGHT,
SSDL_GetWindowWidth(),
SSDL_GetWindowHeight() - SKY_HEIGHT);
//高度 =
//  窗口高度 - 天空高度
//...跳水者
enum {WIDTH = 10, HEIGHT = 10};//“跳水者”的尺寸
enum {DISTANCE_TO_TRAVEL = 20};//每次向右移动的距离
enum {FACTOR_TO_INCREASE =  2};//每次 Y 坐标增加的倍数
enum { INIT_X = 50, INIT_Y = 10 };
int x = INIT_X;              //将跳水者移动到跳板末端
int y = INIT_Y;              //并正好位于跳板之上
const SSDL_Color DIVER_COLOR = SSDL_CreateColor(200, 150, 90);
SSDL_SetRenderDrawColor(DIVER_COLOR);
//现在绘制多个图像，向下移动（如同下落），并向右移动
//记住 x+=DISTANCE_TO_TRAVEL 意味着 x=x+DISTANCE_TO_TRAVEL
//      ...以此类推
SSDL_RenderFillRect(x, y, WIDTH, HEIGHT);
x += DISTANCE_TO_TRAVEL;  //每次向右移动相同的距离，
y *= FACTOR_TO_INCREASE;  //向下移动的量则不断增加
//重复多次相同的操作
SSDL_RenderFillRect(x, y, WIDTH, HEIGHT);
x += DISTANCE_TO_TRAVEL; y *= FACTOR_TO_INCREASE;
SSDL_RenderFillRect(x, y, WIDTH, HEIGHT);
x += DISTANCE_TO_TRAVEL; y *= FACTOR_TO_INCREASE;
SSDL_RenderFillRect(x, y, WIDTH, HEIGHT);
x += DISTANCE_TO_TRAVEL; y *= FACTOR_TO_INCREASE;
SSDL_RenderFillRect(x, y, WIDTH, HEIGHT);
x += DISTANCE_TO_TRAVEL; y *= FACTOR_TO_INCREASE;
SSDL_RenderFillRect(x, y, WIDTH, HEIGHT);
x += DISTANCE_TO_TRAVEL; y *= FACTOR_TO_INCREASE;
//结束程序
SSDL_WaitKey();
return 0;
}
```

示例 3-2
一个使用枚举和数学运算符展示跳水者路径的程序

需要注意的事项：

*   像往常一样，我初始化了所有变量。

*   在任何计算或变量初始化中都没有裸数字字面量：全程使用常量。

*   我重复了相同的两行代码六次——真的吗？这算懒吗？我们将在第 5 章中找到更好的方法。

图 3-2 是运行结果。

![../images/477913_1_En_3_Chapter/477913_1_En_3_Fig2_HTML.jpg](img/477913_1_En_3_Fig2_HTML.jpg)

图 3-2

一个展示跳水者入水路径的程序

这个程序运行成功了，并且在某种程度上唤起了我跳下高台跳水板时的那种恐惧感。

### 数学运算符无忧清单

现在让我给你一份“无忧清单”：C++ 会自动处理这些内容，你无需特意记忆。

*   **优先级。** 考虑一个数学表达式 `2*5+3`。在 C++ 中，和代数课上学的一样，我们会先做乘法再做加法：这意味着结果是 `(2*5)+3` = `13`，而不是 `2*(5+3)` = `16`。类似地，在 `8/2-1` 中，我们先做除法再做减法。一般来说，按照你觉得合理的方式去做，结果就会是正确的。如果不对，就用括号强制改变运算顺序：`8/(2-1)`。

*   **结合性。** 在 `27/3/3` 中，哪个除法先执行？是像 `27/(3/3)` 这样，还是像 `(27/3)/3` 这样？算术运算是从左到右执行的。赋值运算则是从右到左：`x=5+2` 要求你先计算 `5+2`，然后再对 `x` 进行赋值。

优先级和结合性的详细说明见附录 B。

*   **类型强制转换。** 如果你想将一个类型的变量塞进另一个类型，C++ 会帮你做：

```
double Nothing = 0;    //Nothing 变成 0.0，而不是 0
int  Something = 2.7;   //int 类型不能有小数部分，所以
// C++ 会丢弃 .7；
// Something 变成 2。可惜不会四舍五入
```

另外，如果你在计算中混合使用整数和浮点数，结果将采用信息量最多的版本，也就是浮点数。例如，`10/2.0` 会得到 `5.0`。

### 练习

1.  用 `+=` 运算符，尽可能多地累加这个数列：1/2 + 1/4 + 1/8 + 1/16 + …。你认为如果一直加下去，它会达到一个特定的数值吗？还是会一直变大？古希腊哲学家埃利亚的芝诺对此会有自己的看法（[`https://en.wikipedia.org/wiki/Zeno%27s_paradoxes`](https://en.wikipedia.org/wiki/Zeno%2527s_paradoxes) ，在撰写本文时）。但他会是错的。

    ![../images/477913_1_En_3_Chapter/477913_1_En_3_Figb_HTML.jpg](img/477913_1_En_3_Figb_HTML.jpg)

    “你无法从这里到达那里。”——芝诺。大概如此。

2.  编写一个程序，让一个方块以 0.1 秒的间隔在屏幕上移动——就像潜水员移动那样，但每隔 0.1 秒显示一次后续位置（使用 `SSDL_Delay`），每次移动时清除屏幕，使其看起来像是在真正移动。或者，为了获得更好的运动错觉，可以缩短延迟时间。

# 内置函数与类型转换

现在我想制作一个几何图形——一个五角星——但不同于第 1 章，我不想在方格纸上画它；我想让计算机自己计算出来。

![../images/477913_1_En_3_Chapter/477913_1_En_3_Figc_HTML.gif](img/477913_1_En_3_Figc_HTML.gif)

如果我把它想象成内接于一个圆……我大概知道圆心，所以我需要计算的是边缘上的点。每个点比前一个点绕圆多走 1/5 的距离，所以如果一个圆是 360 度，那么它们之间的角度就是 360/5 度。如果你使用弧度而不是角度——就像 C++ 那样——那么点之间的角度就是 `2π/5` 或 `2/5 π` 弧度。

SDL 使用 x, y 坐标，所以我们需要一种从角度获取坐标的方法。我们可以使用图 3-3 中的图示来实现。由于角 θ 的正弦值等于 y 距离除以半径（如果你不擅长数学，请相信我），所以 y 距离 = 半径 * `sin` (θ)。类似地，x 距离 = 半径 * `cos` (θ)。

![../images/477913_1_En_3_Chapter/477913_1_En_3_Fig3_HTML.jpg](img/477913_1_En_3_Fig3_HTML.jpg)
图 3-3 正弦和余弦与 x 和 y 的关系

`sin` 和 `cos` 函数，和大多数 C++ 数学函数一样，它们的原型位于一个名为 `cmath` (²¹) 的头文件中，通过以下方式添加到我们的程序中：

```cpp
#include <cmath>
#include "SSDL.h"
```

系统头文件（随编译器提供的那些）使用 `<>` 而不是 `""`，并且要放在*库头文件之前*。

这个程序旨在从圆心到边缘画一条线，然后绕圆转 1/5 圈再画一条，总共画五条线。

```cpp
//程序：在屏幕中心绘制一个五角星
//            -- 摘自《C++ for Lazy Programmers》
#include <cmath>
#include "SSDL.h"
int main(int argc, char** argv)
{
    const double PI = 3.14159;
    //从一些通常有用的数字开始...
    //不能使用函数或计算结果来初始化枚举
    // -- 所以这里必须使用 const
    const int CENTER_X=SSDL_GetWindowWidth() /2; //屏幕中心 x 坐标
    const int CENTER_Y=SSDL_GetWindowHeight()/2; //屏幕中心 y 坐标
    enum { RADIUS = 200 };
    enum { NUMBER_OF_POINTS = 5 };
    //角度信息...
    double angle = 0;          //角度从 0 开始
    const double ANGLE_INCREMENT = (2 / NUMBER_OF_POINTS) * PI;
    //每次增加整个圆/5
    //...现在我们绘制连续的线条
    int x, y;                  //线条的端点（另一个端点是圆心）
    x = CENTER_X + int(RADIUS * cos(angle));            //计算端点
    y = CENTER_Y + int(RADIUS * sin(angle));
    SSDL_RenderDrawLine(CENTER_X, CENTER_Y, x, y);      //绘制线条
    angle += ANGLE_INCREMENT;                           //继续下一个
    x = CENTER_X + int(RADIUS * cos(angle));            //计算端点
    y = CENTER_Y + int(RADIUS * sin(angle));
    SSDL_RenderDrawLine(CENTER_X, CENTER_Y, x, y);      //绘制线条
    angle += ANGLE_INCREMENT;                           //继续下一个
    x = CENTER_X + int(RADIUS * cos(angle));            //计算端点
    y = CENTER_Y + int(RADIUS * sin(angle));
    SSDL_RenderDrawLine(CENTER_X, CENTER_Y, x, y);      //绘制线条
    angle += ANGLE_INCREMENT;                           //继续下一个
    x = CENTER_X + int(RADIUS * cos(angle));            //计算端点
    y = CENTER_Y + int(RADIUS * sin(angle));
    SSDL_RenderDrawLine(CENTER_X, CENTER_Y, x, y);      //绘制线条
    angle += ANGLE_INCREMENT;                           //继续下一个
    x = CENTER_X + int(RADIUS * cos(angle));            //计算端点
    y = CENTER_Y + int(RADIUS * sin(angle));
    SSDL_RenderDrawLine(CENTER_X, CENTER_Y, x, y);      //绘制线条
    angle += ANGLE_INCREMENT;                           //继续下一个
    //结束程序
    SSDL_WaitKey();
    return 0;
}
```

示例 3-3 使用 `sin` 和 `cos` 函数绘制五角星

图 3-4 显示了结果。这是怎么回事？

![../images/477913_1_En_3_Chapter/477913_1_En_3_Fig4_HTML.jpg](img/477913_1_En_3_Fig4_HTML.jpg)
图 3-4 一个五角星——至少，它本该是五角星

一旦我们在第 9 章中介绍了调试器，调试这个问题将变得轻而易举，但现在，我们只能像福尔摩斯一样推理。那一行从未改变，这意味着 `angle` 从未改变，这必然意味着 `ANGLE_INCREMENT` 是 0。为什么它会变成 0？

因为运算符处理的是我们赋予它们的类型，看看这个计算：`(2/NUMBER_OF_POINTS)*PI`。首先要做的是将 2 除以 `NUMBER_OF_POINTS`，也就是 5。由于两者都是整数，我们进行整数除法：5 除以 2 得 0（余数为 2，虽然这没什么用），所以 `2/5` 的结果是 0。0 乘以 `PI` 还是 0。因此 `ANGLE_INCREMENT` 是 0。

我们需要的是浮点数除法。

一种方法是强制将 2 和 5 转换为 `float` 或 `double` 类型。你可以这样写：

```cpp
double (whatEverYouWantToBeDouble)
```

这被称为**强制类型转换**。

下面这样写是行不通的：

```cpp
double (2/NUMBER_OF_POINTS)
```

因为这会先计算 2 除以 5，得到 0，然后再将 0 转换为 0.0。它仍然执行的是整数除法。

以下任何一种写法都可以。只要其中一个参数是 `double` 或 `float` 类型，你就能得到带有小数位的结果。

```cpp
double (2)/NUMBER_OF_POINTS
2/double (NUMBER_OF_POINTS)
2.0 / NUMBER_OF_POINTS
```

因此，将 main 函数的开头修改为例 3-4 所示，就能修复这个问题。

```cpp
int main(int argc, char** argv)
{
...
    //角度信息...
    double angle = 0;            //角度从 0 开始
    const double ANGLE_INCREMENT=(2/double(NUMBER_OF_POINTS))*PI;
    //每次增加整个圆/5
...
```

示例 3-4 修改 `main` 函数开头以使示例 3-3 正常工作

图 3-5 显示了结果。

![../images/477913_1_En_3_Chapter/477913_1_En_3_Fig5_HTML.jpg](img/477913_1_En_3_Fig5_HTML.jpg)
图 3-5 一个五角星

它似乎不是垂直的。练习 1 就是关于如何把它转正。

其他常用的数学函数包括 `asin` 和 `acos`（反正弦和反余弦）、`pow`（求幂）、`abs`（绝对值）和 `sqrt`（平方根）。更多信息请参见附录 F。

## 防错指南

*   **你调用了一个有返回值的函数，但它没有产生任何效果。** 下面是一个使用我们之前见过的函数的例子：

```cpp
SSDL_GetScreenWidth();
SSDL_RenderTextCentered (320, 240, "Blastoff!");
```

没错，你调用了 `SSDL_GetWindowWidth()`……但你从未对结果做任何处理！C++ 很乐意让你通过调用函数却不使用其返回值来浪费时间。（这有点像一种“让程序员搬起石头砸自己的脚，然后在一旁偷笑”的语言。）如果你想使用这个值，就在需要该值的地方引用它：

```cpp
SSDL_RenderTextCentered(SSDL_GetScreenWidth ()/2,
                        SSDL_GetScreenHeight()/2,
                        "Blastoff!");
```

或者将其存入一个变量或常量中供以后使用。

*   **你相除两个整数以得到一个介于 0 和 1 之间的浮点数，但结果却是 0。** 请参见本节中的示例 3-3。`/` 符号的其中一个操作数应被强制转换为 `float` 或 `double` 类型。

*   **你收到关于类型转换的警告。** 你可以忽略它，但为了消除警告，请将有问题的项强制转换为你想要的类型。这样编译器就会知道这是有意为之。

```cpp
const int SCREEN_WIDTH  = SSDL_GetScreenWidth ();
const int SCREEN_HEIGHT = SSDL_GetScreenHeight();
SSDL_RenderTextCentered (SCREEN_WIDTH/2, SCREEN_HEIGHT/2,
                         "Blastoff!");
```

## 练习

1.  调整示例 3-4 中的星星，使其顶部尖端正对上方。

2.  以下是如何以秒为单位获取系统时间：

    ```cpp
    #include <ctime>
    ...
    int timeInSeconds = int(time (nullptr));
    ```

    使用 `%` 和 `/` 运算符找出当前时间的小时、分钟和秒。由于时区不同，小时数可能不准；你可以适当调整。

3.  （较难）制作一个钟面：一个圆，在适当位置标有数字 1 到 12。

4.  ……完成第 2 和第 3 题后，制作一个显示当前时间的钟面。

脚注 1   2   3   4   5