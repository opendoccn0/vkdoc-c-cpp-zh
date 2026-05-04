# 10. 数组与 `enum`

本章将讨论值的序列（数组）、枚举类型、天气数据和棋盘游戏。

## 数组

“如果你不喜欢这里的天气，”那位老手眨着眼睛说，“那就等几分钟。”

让我们看看他说的对不对：我们将以 1 分钟为间隔测量 10 个温度值，看看变化情况。我会这样开始：

```
double temp1; sout > temp1;
double temp2; sout > temp2;
double temp3; sout > temp3;
```

这样很快就变得繁琐了。也许有更好的方法来存储 10 个数字。方法如下：

```
enum {MAX_NUMBERS = 10};
double temperatures[MAX_NUMBERS]; //一个包含 10 个 double 的数组
```

数组的 BNF 语法是 *<基类型> <数组名>* `[`*<数组大小>*`];` 其中 *<基类型>* 是你想要存储的数组元素类型，*<数组大小>* 是你想要的数量。数组大小应为 `const int` 或 `enum`。

现在我们有了一个 `temperatures` 数组，从第 0 个元素开始，到第 9 个元素结束。如果我们从 1 开始，就会到 10……但 C++ 是从 0 开始计数的。

要使用数组的某个元素，只需指定是哪一个：

```
temperatures[3] = 33.6;
sout << temperatures[3];
```

由于 `temperatures` 是一个 `double` 类型的数组，你可以在任何可以使用 `double` 的地方使用 `temperatures[3]`——因为它本质上就是一个 `double`。

注意，这里的 `[]` 中的数字不是数组大小——那只在声明中才有！——而是你想要的元素。这个“索引”应该是像 `int` 或 `enum` 这样的可计数类型。我们通常使用 `int` 类型的变量：

```
//获取数字
for (int i = 0; i > temperatures[i];
}
```

`for` 循环是处理数组的自然方式，因为它们可以轻松地遍历每个元素。这个循环从 0 开始，只要 `i` 小于 10 (`MAX_NUMBERS`) 就继续，所以我们会依次访问 `temperatures[0]`、`temperatures[1]`，一直到 `temperatures[9]`——总共 10 个。

这不是我们习惯的计数方式，但你会习惯的：一个包含 N 个元素的数组从第 0 个开始，到第 N-1 个结束。也许你很快就会从 0 开始列你的待办事项清单了。

示例 10-1 是一个完整的程序，用于读取并回显温度值。

```
//读取并打印数字的程序
//              -- 摘自《C++ for Lazy Programmers》
#include "SSDL.h"
int main (int argc, char** argv)
{
enum {MAX_NUMBERS = 10};
sout > temperatures[i];
}
//打印数字
sout << "You entered ";
for (int i = 0; i < MAX_NUMBERS; ++i)
sout << temperatures[i] << ' ';
sout << "\nHit any key to end.\n";
SSDL_WaitKey ();
return 0;
}
示例 10-1
使用数组读/写数字列表
```

我们通常会初始化变量。以下是初始化数组的方法：

```
//假设 MAX_NUMS = 4...
double Numbers[MAX_NUMS] = {0.1, 2.2, 0.5, 0.75};37
//使用“初始化列表”
```

不幸的是，带括号的列表只在初始化时有效：我们之后不能将 `Numbers` 设置为一个带括号的值集合。我们必须逐个元素地进行设置，可能要用到 `for` 循环。

我不需要在 `[]` 中写上 `MAX_NUMS`，因为 C++ 可以统计初始化列表中的元素数量并推断出大小：

```
double temperatures[] = {32.6, 32.6, 32.7, 32.7, 32.7,
32.7, 32.7, 32.7, 32.7, 32.7};
//我觉得那老家伙在耍我们
```

如果你提供的值太少，它会用 0 填充剩余的部分^(³⁸)：

```
double temperatures[MAX_NUMS] = {};//如果真的是 0，
//  我希望我们用的是华氏度
```



### 数组的肮脏小秘密：使用内存地址

数组在内存中的存储方式与其他变量不同。

数组变量实际上是一个地址：指向一块包含元素的内存区域的地址。当你声明一个数组时，计算机会执行以下操作：分配数组变量（如图 10-1 左侧所示）；分配一块内存来存储元素（如图 10-1 右侧所示）；并将第 0 个元素的地址（即该内存块的起始地址）存入你的新数组变量中^(³⁹)。

![../images/477913_1_En_10_Chapter/477913_1_En_10_Fig1_HTML.png](img/477913_1_En_10_Fig1_HTML.png)

图 10-1

数组在内存中的存储方式

这种方案正是 C++ 从数组索引 0 开始的原因。要计算第 `i` 个元素的地址，它会将 `i*` `sizeof` `(int)`（即 `i` 乘以 `int` 类型的大小）加到地址位置上。如果从 1 开始，则必须加上 `(i-1)*sizeof(int)`。C++，以及其前身 C 语言，更倾向于尽可能高效地做事，即使在此过程中牺牲一点清晰度。

那么，在图 10-1 中，数组大小存储在哪里？如果以后需要，我该如何检查？

我无法检查。C++ 在分配内存时会使用数组大小，但之后，如果你需要这个数字——例如，为了确保你不会超出数组范围——你必须自己跟踪它。如果你声明了一个包含五个元素的数组，并试图访问第 5 个元素（由于 C++ 使用从 0 开始的计数，该元素不存在），*它也会允许你这样做*。这意味着你正在读取一块被用于其他用途的内存。

如果你向该内存块写入数据，情况会更糟，例如 `A[5] = 0`。如果这样做，你可能会覆盖构成其他变量的数据。

### 防错指南

*   **你的循环在数组中多访问了一个元素。** 我敢打赌是小于运算符的问题。将

    ```
    for (int i = 0; i <= N; ++i)
    ```

    改为

    `for (int i = 0; i` **<** `N; ++i)`

*   **某个变量的值改变了，但你并没有让它改变。** 你可能对数组使用了过大的索引，从而覆盖了*另一个*变量。

*   **你的程序崩溃了（停止运行）。** 在 Unix 系统中，你会看到 `Segmentation fault: core dumped`。在其他环境中，你可能会看到一个窗口显示“<你的程序> 已停止工作”，或者（在 Visual Studio 中）“Exception thrown”。

    此时一个可能的原因是……对数组使用了过大的索引。

### 练习

在以下练习中，如果出现问题，请务必使用调试器：

1.  编写一个程序，从用户那里获取一周七天的每日最高温和每日最低温，并告诉用户哪一天的最低温最低，哪一天的最高温最高。

2.  编写相同的程序，但不要询问用户：使用 `{}` 初始化数组。

3.  给定一个 `char` 数组（使用 `{}` 初始化），报告这些字符是否按字母顺序排列。

4.  读入一个整数列表，并按逆序打印出来。

## 数组作为函数参数

当我们想向函数传递一个变量时，我们基本上是提取声明（不带分号）并用它来定义参数：也就是说，我们用 `int x;` 声明 `x`，所以如果我们想将 `x` 传入函数 `f`，我们写成 `void f(int x);`。

我们对数组也采用同样的做法。

```
void f (int myArray[ARRAY_SIZE]);
```

示例 10-2 展示了一个用于查找数组中最低温度的函数。

```
double lowestTemp(double temperatures[MAX_NUMBERS])
//返回 temperatures 中的最低条目
{
double result = temperatures[0];
for (int i = 0; i < MAX_NUMBERS; ++i)
if (temperatures[i] < result)
result = temperatures[i];
return result;
}
示例 10-2
lowestTemp，接收一个数组并返回其最小元素
```

它的调用方式如下：

```
sout << "最低温度是 " << lowestTemp (temperatures);
```

根据我们目前所学的知识，不可能让一个函数返回一个数组。目前我们只将它们作为参数传入。

### 可更改或不可更改的数组参数

即使我想更改数组的内容，我也不必对数组使用 `&`。原因如下。

请记住，数组变量实际上并不是所有不同的元素；它是第 0 个元素的地址。如果你不使用 `&`，你就无法改变它——这没问题：我们不想改变*地址*，我们只想改变*内容*——而内容并不是传入的东西！随心所欲地修改它们吧——当函数返回时，你的修改会保留在那里。

你可能会说：“这难道不违反安全性吗？如果被调用的函数修改了它们，而它们本不该被修改，怎么办？”问得好。以下是解决方法：

```
double lowestTemp (const double temperatures[ARRAY_SIZE])
//返回 temperatures 中的最低条目
{
...
```

将参数声明为 `const` 可以确保 `lowestTemp` 无法更改它。这是一个值得养成的好习惯。

### 数组参数与可重用性

数组存储方式的另一个重要含义是，由于 C++ 不关心你的数组有多大，当你将它传递给函数时，它会完全忽略 `[]` 之间指定的大小。写上它或省略它；C++ 都不在乎。*这意味着同一个函数可以用于任何相同基类型的数组，无论其大小如何。*

这是一个不限制特定大小的 `lowestTemp` 版本。

```
double lowestTemp (const double temperatures[], int arraySize)
//返回 temperatures 中的最低条目
{
bool result = temperatures[0];
for (int i = 0; i < arraySize; ++i)
...
}
```

现在让我们变得更加灵活。正如第 7 章所建议的，让你的函数通用、多功能，从而可重用是很好的。我们刚刚称为 `lowestTemp` 的函数没有理由只能用于温度。更通用地思考它，你就可以在另一个程序中再次使用它。代码重用，耶。

```
double minimum(const double elements[], int arraySize)
//返回 elements 中的最低条目
{
double result = elements[0];
for (int i = 0; i < arraySize; ++i)
if (elements[i] < result)
result = elements[i];
return result;
}
示例 10-3
minimum，一个可用于任何大小、任何 double 数组的函数
```

### 防错指南

*   **编译器在函数调用时抱怨“从 int 到 int*”或“int 到 int[]”的无效转换。** 它表示期望一个数组，但得到了一个单一值。但我们不是给了它一个数组吗？在这个例子中

    ```
    minimum (temperatures[NUMTEMPS], NUMTEMPS);
    ```

    ……我没有。我给了它第 `NUMTEMPS` 个温度，无论那是什么。

    这个问题是对 `[]` 两种用法的混淆：在声明时，`[]` 之间的是数组大小。在所有其他时候，它表示我们要访问哪个元素。

    由于数组的名称是 `temperatures`，而不是 `temperatures[NUMTEMPS]`，我应该这样传入：`minimum (temperatures, NUMTEMPS);`。

### [ ] 的黄金法则

在数组引用中，`[]` 之间的是你想要访问的元素。（声明时除外。那时它是数组大小。）



### 练习

在这些练习中，如果出现问题，请记得使用你最喜欢的调试器：

1.  编写一个 `maximum` 函数，使其与示例 10-3 中的 `minimum` 函数对应，并用它来找出给定温度数组中的温差范围——从而回答本章开头提出的问题：天气变化有多快。如果温差超过半度，则打印“你说得对；这里的天气确实变化很快！”

2.  针对一个月的温度数据，报告最高温、最低温以及温差最大的那一天。

3.  编写一个程序，绘制给定月份的最高温和最低温图表（你需要使用 `{}` 初始化数组；每次手动输入会太麻烦），显示表示日期和温度的 X 轴和 Y 轴，并用点标记数据点。对于这个练习，你绝对应该先编写算法。

## 枚举类型

为了准备使用扑克牌、棋盘游戏中的彩色棋子或一年中的月份……让我们再次审视 `enum`。关于它们，我们还有两个尚未使用的特性：

1.  它们可以创建新的类型。

2.  放在 `{}` 之间的符号默认是有序的。

在 BNF 中，`enum` 声明的形式是 `enum` *[<类型名>]* `{`*<值列表>*`};`。只是到目前为止，我们一直省略了类型名。

如果你不指定，值从 0 开始，每次递增 1：例如，

```
enum Suit {CLUBS, DIAMONDS, HEARTS, SPADES}; //扑克牌花色
```

等价于

```
const int CLUBS    = 0;
const int DIAMONDS = 1;
const int HEARTS   = 2;
const int SPADES   = 3;
```

但写起来要容易得多，并且还创建了一个新类型 `Suit`，这样你就可以声明该类型的变量：

```
Suit firstCardSuit = HEARTS, secondCardSuit = SPADES;
```

`firstCardSuit` 到底是什么？它实际上是一个 `Suit`！但是，是的，它非常类似于 `int`。为什么不直接把它做成 `int` 呢？为了清晰：当你声明一个 `int` 时，不清楚你是否真的打算用它来表示扑克牌的花色。如果你将其声明为 `Suit`，那就一目了然了。

按照本书使用的命名约定，我们创建的新类型首字母大写（例如 `Suit`，但不同于 `int`：标准库内置的类型是小写的）。

我们也可以声明

```
enum Rank {ACE=1, JACK=11, QUEEN, KING}; //扑克牌点数
```

我们没有为 `QUEEN` 指定值，所以它会从 `JACK` 开始继续计数：`QUEEN` 是 12，`KING` 是 13。

`enum` 值更多地被视为标签而非数字，因此虽然你可以对 `enum` 变量进行赋值（`=`）和比较（`==`、`<`、`<=` 等），但你不能轻易地对它们进行数学运算：你不能使用 `++`、`--`、`+=`、`-=`、`*=`、`/=` 或 `%=`。你不能用 `sout` 打印它们，也不能用 `ssin` 读取它们。你不能将 `int` 赋值给它们（`myRank = 8` 无法编译）。那么它们有什么用呢？

有时你并不需要做这些事情。

如果你必须进行数学运算，有一种变通方法。需要给 `myRank` 赋值为 8？使用强制类型转换：

```
myRank = Rank (8);
```

需要继续下一个？再次强制类型转换：

```
myRank = Rank (myRank+1);
```

如果你想打印它呢？编译器无法知道我们想要如何打印一个 `Suit`，所以我们需要告诉它（示例 10-4）。

```
void print(Suit suit) //打印一个 Suit
{
switch (suit)
{
case CLUBS   : sout << 'C';      break;
case DIAMONDS: sout << 'D';      break;
case HEARTS  : sout << 'H';      break;
case SPADES  : sout << 'S';      break;
default      : sout << '?';      break;
}
}
示例 10-4
一个用于打印扑克牌花色的函数
```

我发现不必声明一长串 `const` 是一个巨大的优点，因此我对使用 `enum` 毫无保留。尽管我确实希望可以对它们使用 `++`。

### enum class

有一种更现代的方式（C++11 及更高版本）来使用 `enum`。使用 `enum class Suit` 代替 `enum Suit`，出于安全考虑，编译器不允许你在没有 `Suit::` 前缀的情况下引用这些值；也不允许在没有强制类型转换的情况下从 `Suit` 转换为 `int`。所以

```
for (int s = CLUBS; s <= SPADES; ++s) //对所有可能的牌，执行...
for (int r = ACE; r <= KING; ++r) ...
```

必须写成

```
for (int s = int (Suit::HEARTS); s <= int (Suit::SPADES); ++s)
for (int r = int (Rank::ACE); r <= int (Rank::KING); ++r)...
```

这需要更多的输入，但可以防止意外地、奇怪地使用这些值（例如 `int daysLeftTillVacation=QUEEN` —— 嗯？）以及名称冲突（例如，如果你有两个 `enum` 类型，每个都有一个名为 `RED` 的成员）。你来决定这是否值得。

### 防错指南

C++ 完全不在乎你的某个 `enum` 类型的变量是否超出了你列出的值范围：

```
r = Rank (-5000);
```

解决方案是，嗯，不要这样做。

### 练习

1.  为国际象棋棋子声明一个枚举类型：王、后、象、马、车、兵。

2.  为太阳系中的行星声明一个枚举类型。地球是第三颗行星，因此调整你的编号，使得 `EARTH` 为 3，并且所有其他行星也正确编号。

3.  编写一个函数 `printRank`，给定一个 `Rank`，它能恰当地打印它——例如 `A, 2, 3, 4, 5, 6, 7, 8, 9, 10, J, Q, 或 K`。这个练习和下一个练习将在第 19 章的纸牌游戏示例中用到。

4.  编写一个函数 `readRank`，它使用与练习 3 相同的格式读取并返回一个 `Rank`。是的，问题在于输入有些是数字，有些是字母——那么你需要什么类型的变量来处理这两种情况？

5.  编写一个函数来播放这些风格的音乐：SPOOKY、CARNIVAL 和 ALIEN（或者任何你喜欢的风格）。传入一个 `enum` 参数来告诉它使用哪种风格。

    再编写另一个函数，根据用户点击的框来选择使用哪种风格。

    ……再编写一个函数，绘制供用户点击的框。

    将它们组合起来，制作一个音乐播放器。

## 多维数组

并非所有数组都是简单的列表。你可以拥有二维或更多维度的数组。

这是一个井字棋（三连棋）棋盘的数组：一个 3x3 的网格。每个格子可以包含 X、O 或空。

```
enum {MAX_CLMS = 3, MAX_ROWS = 3};
enum class Square { EMPTY, X, O };
Square board[MAX_ROWS][MAX_CLMS];
```

要将第 1 行、第 2 列的格子设置为 `X`，我们这样写

```
board[1][2] = Square::X;
```

要检查第 `row` 行、第 `clm` 列的格子，我们这样写

```
if (board[row][clm] == Square::X) ...
```

图 10-2 展示了 C++ 如何在内存中排列数组。首先，我们有第 0 行，包含其所有列，从 0 到最后一列；然后是第 1 行；然后是第 2 行。

![../images/477913_1_En_10_Chapter/477913_1_En_10_Fig2_HTML.png](img/477913_1_En_10_Fig2_HTML.png)

图 10-2

二维数组在内存中的排列方式。（这次我省略了实际地址，以强调我们不必知道它们。）

每一行有 `MAX_CLMS` 个格子，因此要访问 `board[1][2]`，C++ 计算得出它位于起始元素下方 1*`MAX_CLMS`+2 = 5 个格子的位置。从图 10-2 中的初始元素向下数 5 个，我们就到达了 `board[1][2]`，这正是我们想要的。



### 显示棋盘

绘制棋盘的两个基本步骤是什么？

```
绘制棋盘本身（网格）
在棋盘上绘制 X 和 O
```

绘制网格只是画几条线，非常简单，这里我就不花时间赘述了。我们可以像往常一样，逐步分解绘制 X 和 O 的过程。

```
对于每一行
绘制该行
```

如何绘制一行？让我们进一步细化。

```
对于每一行
对于每一列
绘制该方格
```

如何绘制方格？最后一次细化：

```
对于每一行
对于每一列
如果 board[行][列] 包含 X，则绘制一个 X
否则如果包含 O，则绘制一个 O
```

示例 10-5 是最终的程序。输出结果如图 10-3 所示。

```
//Program to do a few things with a Tic-Tac-Toe board
//              -- from _C++ for Lazy Programmers_
#include "SSDL.h"
//Dimensions of board and text notes
enum { MAX_ROWS     =   3, MAX_CLMS    =   3 };
enum { ROW_WIDTH    = 100, CLM_WIDTH   = 100 };
enum { BOARD_HEIGHT = 300, BOARD_WIDTH = 300 };
//enough room for 3x3 grid, given these widths
enum { TEXT_LINE_HEIGHT = 20 };
//A Square is a place in the TicTacToe board
//No enum class: I got tired of typing "Square::"
enum Square { EMPTY, X, O };
//Displaying the board
void display(const Square board[MAX_ROWS][MAX_CLMS]);
int main(int argc, char** argv)
{
//Shrink the display to fit our board
// allowing room for 2 lines of text at the bottom;
// set title
SSDL_SetWindowSize     (BOARD_WIDTH,
BOARD_HEIGHT + TEXT_LINE_HEIGHT * 2);
SSDL_SetWindowTitle("Hit any key to end.");
//Colors
SSDL_RenderClear       (SSDL_CreateColor(30, 30, 30)); //charcoal
SSDL_SetRenderDrawColor(SSDL_CreateColor(245, 245, 220)); //beige
//The board, initialized to give X 3 in a row
Square board[MAX_ROWS][MAX_CLMS] =
{ {EMPTY, EMPTY,     X},
{EMPTY,     X, EMPTY},
{    X,     O,     O} };
display (board);           //display it
//Be sure the user knows what he's seeing is the right result
SSDL_RenderText("You should see 3 X's diagonally, ",
0, MAX_ROWS * ROW_WIDTH);
SSDL_RenderText("and two O's in the bottom row.",
0, MAX_ROWS * ROW_WIDTH + TEXT_LINE_HEIGHT);
SSDL_WaitKey();
return 0;
}
void display(const Square board[MAX_ROWS][MAX_CLMS])
{
//Make 'em static: loaded once, and local to the only function
// that needs 'em. What's not to like?
static const SSDL_Image X_IMAGE = SSDL_LoadImage("media/X.png");
static const SSDL_Image O_IMAGE = SSDL_LoadImage("media/O.png");
//draw the X's and O's
for (int row = 0; row < MAX_ROWS; ++row)
for (int clm = 0; clm < MAX_CLMS; ++clm)
switch (board[row][clm])
{
case Square::X: SSDL_RenderImage(X_IMAGE, clm*CLM_WIDTH, row*ROW_WIDTH);
break;
case Square::O: SSDL_RenderImage(O_IMAGE,clm*CLM_WIDTH, row*ROW_WIDTH);
}
//draw the lines for the board:  first vertical, then horizontal
//doing this last stops X and O bitmaps from covering the lines
enum { LINE_THICKNESS = 5 };
SSDL_RenderFillRect(CLM_WIDTH     - LINE_THICKNESS / 2, 0,
LINE_THICKNESS, BOARD_HEIGHT);
SSDL_RenderFillRect(CLM_WIDTH * 2 - LINE_THICKNESS / 2, 0,
LINE_THICKNESS, BOARD_HEIGHT);
SSDL_RenderFillRect(0, ROW_WIDTH  - LINE_THICKNESS / 2,
BOARD_WIDTH, LINE_THICKNESS);
SSDL_RenderFillRect(0, ROW_WIDTH*2- LINE_THICKNESS / 2,
BOARD_WIDTH, LINE_THICKNESS);
}
示例 10-5
初始化并显示一个井字棋棋盘
```

要编写 `display` 的参数列表，我们将 `ticTacToeBoard` 的定义复制到 `()` 之间。

但与一维数组不同，你不能随意省略 `[]` 之间的数字。正如我们在图 10-2 中看到的，C++ 使用 `MAX_CLMS` 来确定元素的内存位置。你可以省略*第一个*维度，但这并不会让代码更清晰，所以我不会这么做。

![../images/477913_1_En_10_Chapter/477913_1_En_10_Fig3_HTML.jpg](img/477913_1_En_10_Fig3_HTML.jpg)

图 10-3

一个井字棋棋盘

### 注意

示例 10-5 不仅显示了正确的输出；它还打印了输出应该是什么样子。这是否有点多余？

我不这么认为。在屏幕上看到预期的结果比在代码中搜索要容易得多。在第 18 章中，我们将看到更懒的测试方法。

### 超过二维的数组

在前面的例子中，我们的数组是二维的。我们可以有三维数组吗？四维？你可以拥有你想要的任意多个维度。

要使用初始化列表初始化一个三维数组，请使用另一组嵌套的 `{}`。

但我发现三维数组的唯一用途是 1971 年基于文本的“星际迷航”游戏（在不同“象限”之间移动，与克林贡飞船作战）和三维井字棋。我从未发现四维数组的用途。如果你找到了，别告诉我。有些事情我不想了解。

### 防错指南

*   **二维数组中的元素放错了位置。** 这可能是由于在应该使用 `clm` 时使用了 `row`，或者在应该使用 `row` 时使用了 `clm` 造成的。

    最好的预防措施是在命名行和列时保持一致：不要有时用 `row`、`clm`，有时用 `x`、`y`，有时又用 `i`、`j`。始终使用 `row`、`clm`。你也可以使用 `row1`、`clm1`，或者 `rowStart`、`clmStart`，但名称中一定要包含 `row` 或 `clm`。



### 练习

在以下及后续练习中，如果出现问题，请记得使用调试器：

![../images/477913_1_En_10_Chapter/477913_1_En_10_Figa_HTML.jpg](img/477913_1_En_10_Figa_HTML.jpg)

1.  制作一个棋盘：八行八列，浅色和深色方格交替排列。

2.  按照初始游戏配置将棋子摆放在棋盘上：如图所示，交替排列。

3.  为棋盘编写一个函数，用于统计指定颜色的棋子数量并返回该数量。

4.  ……现在编写一个函数，用于判断哪一方棋子更多。如果双方数量相等，则返回 `EMPTY`。

5.  编写一个函数，该函数接收一个棋盘、一个棋子的位置以及一个方向 `LEFT` 或 `RIGHT`（使用 `enum`），并返回该棋子是否可以向该方向移动。棋子可以沿对角线向前移动一格到空位，或者沿对角线向前跳跃两格（跳过对方棋子）到空位。

6.  （较难）在记忆游戏中，你有（比方说）八对卡片，每对卡片显示相同的图案。它们面朝下排列在 4x4 的网格中；玩家选择两张并将其翻面，如果它们相同，则这两张卡片被移除。在相对较少的回合内找到所有匹配的对即可获胜。

    编写一个程序来玩这个游戏。（务必先编写算法。）让用户点击一对卡片；通过将“牌背”图像替换为“牌面”图像来显示卡片；等待用户查看牌面（使用 `SSDL_Delay`）；然后，如果匹配，则将图像替换为空白并增加玩家得分；否则，再次将它们替换为“牌背”图像。根据是否匹配播放不同的音效。重复此过程，直到所有卡片匹配完毕或玩家超过最大回合数。

    你需要编写用于识别矩形区域内鼠标点击的代码。

7.  （较难）编写一个完整的井字棋游戏。对于电脑的移动，你可以简单地随机选择一个位置进行下一步。或者，你也可以尝试更复杂的方案，让电脑计算出最佳走法。![../images/477913_1_En_10_Chapter/477913_1_En_10_Figb_HTML.jpg](img/477913_1_En_10_Figb_HTML.jpg)

8.  （困难）玩四子棋。在这个游戏中，你有一个初始为空的网格，玩家轮流将棋子放入顶行。棋子会自动尽可能远地落下：它不能越过底行，也不能落入已被占据的方格。在任意方向上率先连成四子的一方获胜。

脚注 1   2   3

