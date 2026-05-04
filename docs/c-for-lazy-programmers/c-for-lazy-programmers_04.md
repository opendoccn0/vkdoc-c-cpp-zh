# 4. 鼠标与 `if`

在本章中，我们将学习如何获取鼠标输入，以及如何以计算机的方式进行决策。

## 鼠标函数

示例 4-1 展示了一个程序，用于检测你点击鼠标的位置并报告结果。很神奇，对吧？由此，我们引入了三个鼠标函数：`SSDL_GetMouseX`、`SSDL_GetMouseY` 和 `SSDL_WaitMouse`。

```
//程序：获取鼠标点击位置并报告其坐标
//            -- 摘自《C++ for Lazy Programmers》
#include "SSDL.h"
int main(int argc, char** argv)
{
sout << "点击鼠标，我们将看到你点击的位置。\n";
//获取鼠标点击
SSDL_WaitMouse();                   //等待点击...
int xLocation = SSDL_GetMouseX(),
yLocation = SSDL_GetMouseY();   //获取其 X, Y 坐标
//打印鼠标点击位置
sout << "你点击的 X 位置是 " << xLocation << "\n";
sout << "你点击的 Y 位置是 " << yLocation << "\n";
//结束程序
sout << "\n\n 按任意键结束程序。\n";
SSDL_WaitKey();
return 0;
}
示例 4-1
一个捕获并显示鼠标点击的程序。激动人心！
```

此时

```
int xLocation = SSDL_GetMouseX(),
yLocation = SSDL_GetMouseY();   //获取其 X, Y 坐标
```

你的程序分配了空间来存储两个整数 `xLocation` 和 `yLocation`，并为每个变量赋了值。

然后程序将它们打印出来（图 4-1）。

![../images/477913_1_En_4_Chapter/477913_1_En_4_Fig2_HTML.jpg](img/477913_1_En_4_Fig2_HTML.jpg)

图 4-2

“埃及括号”名称的由来

![../images/477913_1_En_4_Chapter/477913_1_En_4_Fig1_HTML.jpg](img/477913_1_En_4_Fig1_HTML.jpg)

图 4-1

报告鼠标点击位置

```
//打印鼠标点击位置
sout << "你点击的 X 位置是 " << xLocation << "\n";
sout << "你点击的 Y 位置是 " << yLocation << "\n";
```

表 4-1 列出了新鼠标函数的原型。

表 4-1

SSDL 中的基本鼠标函数

| `int` `SSDL_GetMouseX` `();` | 返回鼠标指针的 X 位置 |
| `int` `SSDL_GetMouseY` `();` | 返回鼠标指针的 Y 位置 |
| `void` `SSDL_WaitMouse` `();` | 等待任意鼠标按钮被点击 |

### 额外内容 变量应该声明在哪里？

将变量放在这里

```
int main (int argc, char** argv)
{
int xLocation;                        //  鼠标的 X 和 Y 位置
int yLocation;                        //  
sout << "点击鼠标，我们将看到你点击的位置。\n";
//获取鼠标点击
SSDL_WaitMouse ();                  //等待点击...
xLocation = SSDL_GetMouseX ();     //  获取其 X 和 Y
yLocation = SSDL_GetMouseY ();     //  位置
...
```

而不是放在这里

```
int main (int argc, char** argv)
{
sout << "点击鼠标，我们将看到你点击的位置。\n";
//获取鼠标点击
SSDL_WaitMouse ();                      //等待点击...
int xLocation = SSDL_GetMouseX ();      //  获取其 X 和 Y
int yLocation = SSDL_GetMouseY ();      //  位置
...
```

是一种过时的做法，源自 C++ 还只是纯 C 语言的时期。有些人更喜欢这样，因为变量总是很容易找到：它们都在顶部！我不喜欢这样，因为：

*   我倾向于在变量被赋值或使用的地方寻找它们，而不是在顶部。

*   我更喜欢在可能的情况下将它们初始化为有用的值（在这种情况下，在调用 `SSDL_WaitMouse` 之前无法做到这一点）。

*   正如这个例子所示，这种做法会导致需要更多的注释。

旧的做法并没有错，但“尽可能晚地声明”似乎更符合懒人编程的理念。



### 防错指南

*   **鼠标点击报告的数字与你实际点击的位置毫无关系。** 而你的代码看起来是这样的：

```
int  xLocation = SSDL_GetMouseX (),
yLocation = SSDL_GetMouseY ();  //获取 X, Y 坐标
SSDL_WaitMouse ();                   //等待点击...
```

问题在于，`SSDL_GetMouseX/SSDL_GetMouseY` 获取的并不是鼠标*点击*的位置；它们只是获取一个位置。所以实际发生的情况是：

```
1. 程序获取鼠标的 X, Y 坐标
2. 在程序等待期间，你将鼠标移动到想要的位置
3. 你点击鼠标
```

因此，它获取的是你*在*将鼠标移动到目标位置*之前*的坐标。难怪会出错！应该这样重新排列顺序：

```
1. 在程序等待期间，你将鼠标移动到想要的位置
2. 你点击鼠标
3. 程序获取鼠标的 X, Y 坐标
```

在代码中体现如下：

```
SSDL_WaitMouse ();                  //等待点击...
int  xLocation = SSDL_GetMouseX (),
yLocation = SSDL_GetMouseY (); //获取 X, Y 坐标
```

### 练习

1.  编写一个程序，让你点击两次，在两次鼠标点击之间绘制一条线。

2.  编写一个程序，让你点击一次设置圆的圆心，再点击一次设置圆上的一点；然后绘制该圆。

## **if**

那么，如何判断鼠标是否在屏幕的特定区域内呢？

```
enum {HALF_SCREEN_WIDTH = 320};
if (xLocation < HALF_SCREEN_WIDTH)
sout << "它在屏幕的左侧。\n";
else
sout << "它在屏幕的右侧。\n";
```

如果 `xLocation` 小于 `HALF_SCREEN_WIDTH`，程序会告诉我们它在左侧，否则就在右侧。

`else` 部分是可选的。你可以让程序只在 `xLocation` 位于左侧时报告，而在右侧时则什么都不说：

```
if (xLocation < HALF_SCREEN_WIDTH)
sout << "它在屏幕的左侧。\n";
```

### 注意

`if` 语句的一般形式是

*if (* *<条件>* *)* *<动作 1> [* *else* *<动作 2>]*

其中，*<尖括号>* 内的内容是你需要用其他内容填充的空白，而 *[方括号]* 内的内容可以省略。这被称为“巴科斯-诺尔范式”，是描述编程语言结构的传统方式。

`if` 语句的作用正如其名：如果*条件*为真，则执行*动作 1*，否则执行*动作 2*。

当然，`if` 语句的条件必须是能够判断真或假的内容。它通常是表 4-2 中的真或假表达式之一。

表 4-2

在 C++ 中使用比较运算符

| 条件 | 含义 |
| --- | --- |
| `X<Y` | X 小于 Y |
| `X<=Y` | X 小于或等于 Y |
| `X>Y` | X 大于 Y |
| `X>=Y` | X 大于或等于 Y |
| `X==Y` | X 等于 Y。（`X=Y`，使用单个 `=`，表示“将 Y 的值存储到 X 中”。） |
| `X!=Y` | X 不等于 Y |

你也可以让 `if` 部分或 `else` 部分包含多个动作：

```
if (xLocation < HALF_SCREEN_WIDTH)
{
int howFarLeft = HALF_SCREEN_WIDTH - xLocation;
sout << "它距屏幕中央左侧的距离为："
<< howFarLeft << "\n。";
}
else
{
int howFarRight = xLocation - HALF_SCREEN_WIDTH;
sout << "它距屏幕中央右侧的距离为："
<< howFarRight << "\n。";
}
```

花括号（`{}`）使编译器将内部的多个动作捆绑在一起，并将它们视为一个整体（即 `if` 动作或 `else` 动作）。如果你在 `{}` 内部声明一个变量——为什么不呢？——该变量仅在这些 `{}` 内部有定义；在它们外部，如果你引用该变量，编译器会告诉你它从未听说过：“`howFarLeft` 未在此作用域中声明”，或类似的信息。

注意缩进。`if` 中包含的内容，无论是否在 `{}` 中，都是 `if` 语句的一部分，因此相对于它进行缩进——就像 `main` 的 `{}` 中包含的内容相对于它进行缩进一样。不这样做会让其他程序员抓狂：

```
if (xLocation < HALF_SCREEN_WIDTH)
{
int howFarLeft = HALF_SCREEN_WIDTH - xLocation;
sout << "它距屏幕中央左侧的距离为：";
sout << howFarLeft << "。\n";
}
```

幸运的是，你的程序员友好型编辑器会自动缩进代码：在一行末尾按回车键，它会将你带到下一行应该开始的位置。除非（比如说）你忘记了一个分号，导致它混乱了。

### 补充

`if` 有不同的布局风格。以下是一种将 `if` 语句串联起来处理互斥选项的好方法：

```
if      (x < 0)          sign = -1; // 它是负数
else if (x > 0)          sign = +1; // 它是正数
else                     sign = 0;  // 它是零
```

以下是使用 `{}` 的 `if` 语句的一种常见变体：

```
if (xLocation < HALF_SCREEN_WIDTH) {
//“埃及”括号，之所以这么称呼
// 是因为它们看起来像
// 图 4-2 中埃及人的手的位置
// 我猜是手镯乐队的歌曲
// “像埃及人一样行走”给了
// 我们这种有点傻气的说法，
// 但谁知道呢
int howFarLeft = HALF_SCREEN_WIDTH - xLocation;
sout << "它距屏幕中央左侧的距离为：";
sout << howFarLeft << "。\n";
}
```

作者通过将第一个 `{` 放在条件所在的行上来节省了一行。但现在更难扫描左边界并确保所有 `{}` 都匹配了。我不会说这是错的，但我认为如果你将每个 `{` 和 `}` 单独放在一行，你会犯更少的错误。

### 强制类型转换与 `if` 条件（`int` 的小秘密）

你可能不会故意在 `if` 语句的 `()` 中使用非真即假的条件……但如果你用了呢？

```
int x;
...
if (x) ...;
```

实际上，C++ 将 0 视为假，将所有其他整数视为真。因此，如果 `x` 是 0，则 `if` 语句失败；否则，它会执行。

如果你是有意为之并且意图清晰，那没问题。但有时它会悄悄发生，正如我们在下面的“防错指南”部分中看到的那样。

### 使用 &&、|| 和 ! 组合条件

我们还可以对条件做另一件事：组合它们。考虑以下表达式：

*   `X>0 && X<10`。`"&&"` 读作“与”。这意味着 `X` 大于 `0` *并且*小于 `10`。

*   `X<=0 || X>=10`。“`||`” 读作“或”。这意味着 `X` 要么小于等于 `0`，要么大于等于 `10`。

*   `! (X<0)`。“`!`” 读作“非”。这意味着 `X` 小于 `0` 不成立。（你需要 `()`。如果你输入 `! X < 0`，C++ 的优先级规则会将其解释为 `(! X) < 0`。自己去琢磨吧。）

这些运算符奇怪的外观（为什么是“`&&`”而不是“`&`”或“and”？）是历史遗留问题。你会习惯的。^(²³)

因此，为了改编前面的例子，以下是一种判断存储在 `xLocation` 和 `yLocation` 中的鼠标点击是否在屏幕左上角的方法：

```
if (xLocation < HALF_SCREEN_WIDTH && yLocation < HALF_SCREEN_HEIGHT)
sout << "那是在左上象限。";
```



### 防错指南

*   **条件判断总是失败或总是成功，尽管你确信它不该如此。** 就像这样：

```
//灰姑娘必须在午夜离开舞会。                                      //她还有时间吗？
int minutesLeftTillMidnight = 32400; //下午 3 点——//时间充裕！
if (minutesLeftTillMidnight = 0)     //如果时间到了就警告她
sout << "午夜了！灰姑娘，快回家！\n";
//打印剩余时间
sout << "你还有 " << minutesLeftTillMidnight
<< " 分钟。\n";
```

这段代码报告她还有 0 分钟——这是错误的！——而且如果她真的没时间了，难道不应该警告她回家吗？

问题出在条件判断上。`minutesLeftTillMidnight = 0`，我们知道，这意味着将 0 存入`minutesLeftTillMidnight`。于是我们在不该修改的时候修改了变量。

但这还没完！现在`if`语句必须判断条件是否为真。没问题：`0`代表假，而我们刚刚在括号里得到了一个零值，所以`if`不会触发，灰姑娘尽管失去了所有时间，却没有收到警告。

我们本意是`minutesLeftTillMidnight == 0`。这就是**双等号错误**。它之所以有专属名称，是因为每个人都会犯。

解决方法：尽量避免，犯了也别自责。编译器可能会给出警告。留意编译器警告是件好事。

*   **即使条件为假，`if`中的动作仍然执行了。** 问题可能在于你在条件后面加了一个`;`。

```
if (2+2==5);
sout << "奥威尔说得对：党甚至控制了数学！\n";
```

`;`表示当前语句结束。C++将上述代码解释为：如果`2+2==5`，则什么都不做（因为`;`之前没有其他内容）。之后，打印“奥威尔说得对”。

解决方法：删除第一个`;`。

*   **即使条件为假，`if`中的后续动作仍然执行了。**

```
if (2+2==5)
sout << "奥威尔说得对：党甚至控制了数学！\n";
sout << "2+2==5 只要我说是就是！\n";
```

这段代码会输出：

```
2+2==5 只要我说是就是！
```

由于没有使用`{}`，C++不会将这两条`sout`语句捆绑为条件成立时要执行的操作；它解释为：如果条件成立，则打印“奥威尔说得对”。然后，无论条件如何，都打印“2+2==5”。解决方法：

```
if (2+2==5)
{
sout << "奥威尔说得对：党甚至控制了数学！\n";
sout << "2+2==5 只要我说是就是！\n";
}
```

最后两个问题因*正确的*缩进而加剧，这让人误以为一切正常。编辑器可以帮助防止这种情况：

### 提示

使用程序员友好的编辑器时，如果你发现自己正在纠正编辑器的缩进，它可能已经发现了标点错误。你可以顺着异常的缩进回溯到问题所在。

*   **你搞不清某个`else`对应的是哪个`if`。**

```
if (TodayIsSaturday)
if (IAmAtWork)
sout << "我需要生活。\n";
else
sout << "生活很美好。\n";
```

如果今天不是周六，我们该做什么？打印“生活很美好。”？`else`对应的是哪个`if`？缩进对编译器来说无关紧要。编译器需要一个明确的规则，规则如下：*`else`总是与最近的`if`配对。* 在这个例子中，如果`TodayIsSaturday`为`true`但`IAmAtWork`为`false`，则会打印“生活很美好。”。如果今天不是周六，代码什么也不打印。

这种歧义被称为**悬空 else 问题**，大多数语言都像 C++一样解决了它。

*   **代码仍然给出错误结果，而且看起来像这样：**

```
if (x > y && z)      //如果 x 大于 y 和 z...
```

这种推理在人类语言中成立，但 C++要求`&&`两侧必须是需要求值的真或假条件。该语句可以编译，但 C++会将其理解为“如果`x > y`为真，并且`z`也为真，即`z`非零”，这并非我的本意。

这样修改可以解决问题：

```
if (x > y && x > z) //如果 x 大于 y 并且 x 大于 z
```

### 练习

1.  编写代码，报告某个 X 的平方根是否大于 1。

2.  给定两个整数，报告它们的顺序（正确顺序、逆序或相等）。

3.  给定一个 0–100 的数字成绩，打印它是 A、B、C、D 还是 F。

4.  编写一个`if`语句，打印鼠标点击位于屏幕的左上角、右上角、左下角还是右下角。

5.  编写代码，如果 X 小于 0 或大于 8，则打印“超出范围！”——并强制将其调整到范围内（如果太小则将 X 改为 0，如果太大则改为 8）。

## 布尔值与变量

如果可以在`if`语句中使用真或假值，我们能否将它们存储起来以便后续重用？当然可以。下面是一个例子：

```
bool isRaining = true;  //bool 表示“它必须是真或假；
//不允许其他值”
```

下面是你可能使用它的方式：

```
if (isRaining) sout << "我需要一把伞。\n";
```

### 提示

我通常以`is`开头命名`bool`变量，这样很明显该值应为真或假。

布尔变量可能的取值是——准备好了——`true`和`false`。

你也可以在表达式中计算这些值，就像处理`int`、`double`或`float`变量一样：

```
bool isTooHotForGolf = (temperature > 85);
```

但如果你更喜欢使用`if`，那也是可行的：

```
bool isTooHotForGolf;
if (temperature > 85) isTooHotForGolf = true; else isTooHotForGolf = false;
```

为什么要使用布尔值？为了便利和清晰。假设你想知道今天是否适合打高尔夫，但你非常挑剔。你可以这样写：

```
if (windSpeed  50 && (temperature > 75 && temperature  60 && temperature < 75)))
//啊！这到底是什么意思？
```

或者你可以初始化一些`bool`变量，然后这样写：

```
if (isCalm && ((isCloudy && isWarm) || (isSunny && isCool)))
//多云且温暖，或晴朗且凉爽——只要风平浪静
```

我想我已经证明了这一点。

### 扩展阅读

乔治·布尔（1815–1864）是现代符号逻辑的奠基人，即使用符号作为可以取真或假值的变量。![../images/477913_1_En_4_Chapter/477913_1_En_4_Figa_HTML.jpg](img/477913_1_En_4_Figa_HTML.jpg)

在布尔之前，人们对逻辑当然有所理解，但人们不确定能否在不涉及含义的情况下表达逻辑表达式而不冒出错的风险。（许多人可能很难相信，比如“p 且 q 蕴含 p”，但他们对“如果下雨且寒冷，那么就在下雨”这样的说法不会有任何问题。）就连布尔也很谨慎：在他《逻辑的数学分析》一书的引言中，他预见到了人们会认为他所做的事情是个非常糟糕的主意，但他暗示这可能并非完全无用。他是对的：这取得了巨大的成功，你编程时面前的电脑就是明证。

### 练习

1.  等待一次鼠标点击，如果 X 大于 Y，则将布尔变量设为真。通过在屏幕上打印消息来报告结果。

2.  获取两次鼠标点击，设置布尔变量，分别表示第二次点击是否在第一次点击的右侧，以及是否在第一次点击的下方。然后报告第二次点击相对于第一次点击的方向，如北、东北、东、东南等，以正确为准。



## 隐藏物品游戏

![../images/477913_1_En_4_Chapter/477913_1_En_4_Figb_HTML.jpg](img/477913_1_En_4_Figb_HTML.jpg)在一片岩石场地的某处，藏着一块菊石化石（图 4-3）。我们将制作一个游戏来训练初出茅庐的古生物学家：点击屏幕，如果点中化石，你就赢了。

![../images/477913_1_En_4_Chapter/477913_1_En_4_Fig3_HTML.jpg](img/477913_1_En_4_Fig3_HTML.jpg)

图 4-3

一张需要搜索的图片。化石就在其中某处……

我们需要的是围绕化石的一个假想的“边界”框：如果我点击在框内，就赢；点击在框外，就输。要猜出这个框的坐标太难了。也许我可以在图片上画一个框（示例 4-2），如果看起来不对，就调整一下。我猜错的情况如图 4-4 所示。

![../images/477913_1_En_4_Chapter/477913_1_En_4_Fig4_HTML.jpg](img/477913_1_En_4_Fig4_HTML.jpg)

图 4-4

看起来菊石的边界框需要调整一下。（我调整了线条的粗细，以便看得更清楚）

```
//Program to draw a box around a fossil, to find its coordinates
//            -- from _C++ for Lazy Programmers_
#include "SSDL.h"
int main (int argc, char** argv)
{
//Resize window to fit the background image.
SSDL_SetWindowSize (500, 375);              //image is 500x375
SSDL_SetWindowTitle("A box to enclose the fossil -- hit a key to end");
//Load up the world to find fossil in
const SSDL_Image BACKGROUND = SSDL_LoadImage("media/ammonitePuzzle.jpg");
SSDL_RenderImage (BACKGROUND, 0, 0);
//Draw a box where we think he is. Is it right?
SSDL_SetRenderDrawColor (WHITE);          //a *white* box, for visibility
//arguments below mean: left x, top y, width, height
SSDL_RenderDrawRect (375, 175, 80, 50);   //my guess
//End program
SSDL_WaitKey ();
return 0;
}
示例 4-2
在屏幕上绘制一个框，以找到我们想要的图像部分的边界框
```

经过一番尝试，我得到了一个新的边界框，最终结果如图 4-5 所示：

![../images/477913_1_En_4_Chapter/477913_1_En_4_Fig5_HTML.jpg](img/477913_1_En_4_Fig5_HTML.jpg)

图 4-5

边界框正确

`SSDL_RenderDrawRect (335, 180, 45, 35); //corrected numbers`

现在我们将编写一个程序（示例 4-3），用于检测鼠标点击是否位于该框内。该程序使用了几个布尔变量；如果点击失败，它会以红色和白色闪烁显示边界框。

![../images/477913_1_En_4_Chapter/477913_1_En_4_Fig6_HTML.jpg](img/477913_1_En_4_Fig6_HTML.jpg)

图 4-6

完成的化石搜寻游戏

```
//Program to find a fossil in a field of stones
//            -- from _C++ for Lazy Programmers_
#include "SSDL.h"
int main (int argc, char** argv)
{
//Set up window
enum {PICTURE_WIDTH=500, PICTURE_HEIGHT=375}; //size of the picture
enum {WINDOW_WIDTH =500, WINDOW_HEIGHT =430}; //size of program window
//(has extra room
//  for messages)
SSDL_SetWindowTitle ("My fossil hunt: a hidden-object game");
SSDL_SetWindowSize (WINDOW_WIDTH, WINDOW_HEIGHT);
//Load up the world to find the fossil in
const SSDL_Image BACKGROUND=SSDL_LoadImage("media/ammonitePuzzle.jpg");
SSDL_RenderImage (BACKGROUND, 0, 0);
//Print instructions to the user.
SSDL_SetCursor (0, PICTURE_HEIGHT);
sout << "Where's the ammonite?  Click it to win.\n";
//Get that mouse click.
SSDL_WaitMouse ();
//Redraw what's on screen
SSDL_RenderClear ();
SSDL_RenderImage (BACKGROUND, 0, 0);
//See where we clicked, and report if the fossil was found
//I got these numbers by running the searchBox program
enum {BOX_LEFT = 335, BOX_TOP = 180, BOX_WIDTH=45, BOX_HEIGHT=35 };
int x= SSDL_GetMouseX(), y = SSDL_GetMouseY();
//Is X between left side of box and right? Is Y also within bounds?
bool isXInRange = (BOX_LEFT < x && x < BOX_LEFT+BOX_WIDTH );
bool isYInRange = (BOX_TOP  < y && y < BOX_TOP +BOX_HEIGHT);
if (isXInRange && isYInRange)
sout << "You found the ammonite! Here's your Ph.D.\n";
else
{
sout << "You lose.\n";
//Now we'll flash where the fossil was
SSDL_RenderImage (BACKGROUND, 0, 0);24
SSDL_SetRenderDrawColor (RED);
SSDL_RenderDrawRect (BOX_LEFT, BOX_TOP, BOX_WIDTH, BOX_HEIGHT);
SSDL_Delay (250); //250 msec, or 1/4 sec
SSDL_RenderImage (BACKGROUND, 0, 0);
SSDL_SetRenderDrawColor (WHITE);
SSDL_RenderDrawRect (BOX_LEFT, BOX_TOP, BOX_WIDTH, BOX_HEIGHT);
SSDL_Delay (250); //250 msec, or 1/4 sec
SSDL_RenderImage (BACKGROUND, 0, 0);
SSDL_SetRenderDrawColor (RED);
SSDL_RenderDrawRect (BOX_LEFT, BOX_TOP, BOX_WIDTH, BOX_HEIGHT);
SSDL_Delay (250); //250 msec, or 1/4 sec
SSDL_RenderImage (BACKGROUND, 0, 0);
SSDL_SetRenderDrawColor (WHITE);
SSDL_RenderDrawRect (BOX_LEFT, BOX_TOP, BOX_WIDTH, BOX_HEIGHT);
SSDL_Delay (250); //250 msec, or 1/4 sec
}
//End program
sout << "Hit a key to end.";
SSDL_WaitKey ();
return 0;
}
示例 4-3
我的化石搜寻游戏：尝试用鼠标找到一个物体。图 4-6 显示了可能的输出
```

### 练习

1.  编写一个程序，显示一个框，等待鼠标点击，并告知你是否点击在框内。

    为了更有趣，可以放置一张大致为方形的有趣图片。我喜欢 Spam。特别感谢那些富有创意的人，他们制作了“寻找 Spam”（[`www.smalltime.com/findthespam/`](http://www.smalltime.com/findthespam/)）这个超现实游戏。

2.  制作一个隐藏物品游戏：用户必须点击你提供的物品（两个或更多）才能获胜。你可以要求用户按顺序点击。如果点击了*不是*这些物品之一，或者不是按顺序点击正确的物品，则游戏失败。

    你可以将每个物品视为屏幕上的一个方形区域。

3.  编写一个程序，在你点击的位置绘制一个气泡。气泡大小始终相同……但它不允许你将气泡*部分*绘制在屏幕外。如果你点击的位置太靠近边缘，它会将气泡向远离边缘的方向移动，使其不超出边缘。你还可以在创建气泡时添加音效。

脚注 1   2

