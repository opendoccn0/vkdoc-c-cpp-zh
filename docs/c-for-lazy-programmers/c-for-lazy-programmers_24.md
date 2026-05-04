# 24. 构建更大的项目

总有一天，你可能会想要构建一个更大的项目。本章介绍一些有用的工具：命名空间、条件编译和库的构建。

## 命名空间

假设我编写了一个地理信息库，用于地图、选区划分等。我创建了一些类：`map`、`vector`（用于图形的 XY 坐标对）、`region`等等。

然后我发现无法编译，因为`map`和`vector`在 C++中已有定义。好吧。那就把它们叫做`GeoLib_map`、`GeoLib_vector`等等，就像 SDL 和 SSDL 函数那样。

而且我正使用一个第三方库，它碰巧也将`region`定义为其他东西……这变得很繁琐。有没有捷径？

当然有。创建一个**命名空间**`GeoLib`，并将所有你想让外界看到的内容放入其中，如图 24-1 所示。

![../images/477913_1_En_24_Chapter/477913_1_En_24_Fig1_HTML.png](img/477913_1_En_24_Fig1_HTML.png)

图 24-1

一个命名空间可以包含来自不同文件的代码

现在程序员可以输入`GeoLib::map`或`std::map`，编译器就能知道他们指的是哪一个。

如果他们厌倦了反复输入`GeoLib::`，可以使用`using`：

```
using GeoLib::region;
//你可以省略 GeoLib::region 中的 GeoLib::
using namespace GeoLib;
//现在所有 GeoLib 成员都可以省略 GeoLib::
using namespace std;
//现在所有 std:: 成员都可以省略 std::
//如果编译器报错，你仍然可以使用 GeoLib::
// 或 std:: 来明确你想要哪一个
```

为了说明命名空间的构建，示例 24-2 和 24-3 展示了命名空间`Cards`的创建；示例 24-5 使用了它。

关于`using namespace <whatever>;`是否邪恶，存在争议。虽然需要多打些字，但你可以通过添加`<whatever>::`轻松解决名称冲突。我的建议是，在你自己的`.cpp`文件中随意使用，但不要把它放在别人可能包含的`.h`文件中，以免给他人造成困扰。

## 条件编译

现在我在使用我的`GeoLib`代码，发现我的计算全错了。很难判断是哪个函数出了问题。我想生成一份这些计算的报告，以便检查：

```
map::area(region) thinks area of block group 6709 is 672.4
dist to center is 356.2
map::area(region) thinks area of block group 6904 is 312.5
dist to center is 379.7
...
```

我不想*一直*打印这些信息——只在调试时打印。

所以我在一个所有其他文件都包含的`.h`文件中创建了一个`#define`（示例 24-1）。

```
//debugSetup.h
#ifndef DEBUGSETUP_H
#define DEBUGSETUP_H
#define DEBUG             //是的，就这些
#endif //DEBUGSETUP_H
示例 24-1
一个包含 #define DEBUG 的 .h 文件，用于条件编译
```

我在任何需要打印调试信息的地方使用它：

```
#ifdef DEBUG
cout id() area() loc()) << endl;
#endif
```

并根据我是否想看到这些信息，注释或取消注释`#define DEBUG`。

## 库

库有两种类型：**静态库**和**共享库**。静态库的代码在链接时直接嵌入到可执行文件中；共享库则位于另一个文件中，在运行时加载。因此，静态库运行速度更快（我从未注意到差异），而且你无需担心共享库被移动到哪里，因为它始终在可执行文件中。但共享库节省空间，因为多个程序可以使用相同的代码，并且更容易更新。

我倾向于使用共享库。这在 Unix 系统中很常见，并且似乎有助于在不同编译器版本之间保持可移植性。但两者都很好。

这里我将为两个编译器分别尝试这两种方式。我的示例将使用第 19 章的纸牌游戏代码，将通用类（`Card`、`Deck`等）放入库中。Montana 游戏将使用该库。

你也可以在过程中创建其他库。请参阅本章末尾的练习题，或自行选择。

### g++

#### 静态库

要创建静态库，照常编译目标文件：

```
g++ -g -c deck.cpp
...
```

然后使用以下命令链接：

```
ar rcs libcards.a deck.o card.o cardgroup.o
#ar 代表 "archive"；rcs 是必需的标志
```

#### 共享库

共享库需要目标文件在内存中“可重定位”，因此像这样编译它们：

```
g++ -g -fPIC -c deck.cpp #PIC: "位置无关代码"。好的，就这样
```

在 Unix 中，共享库以`.so`结尾，因此像这样链接：

```
g++ -shared -o libcards.so  deck.o card.o cardgroup.o
```

Windows 使用扩展名`.dll`，因此对于 MinGW，输入：

```
g++ -shared -o libcards.dll deck.o card.o cardgroup.o
```

#### 链接

g++需要知道在哪里找到包含文件、库文件以及要使用哪些库。

我们通过标志来告知：

*   `-I` `<目录名>` 用于查找包含文件；

*   `-L` `<目录名>` 用于查找库文件；

*   `-l` `<库名>` 用于指定我们要链接的库。库名称会去掉开头的`lib`以及扩展名`.a`、`.so`或`.dll`，如下所示：

```
g++ -o a.out -g montana.o io.o montana_main.o \64
-I../cardLibg++ -L../cardLibg++ -lcards
#使用 libcards。
```

每个标志可以有任意多个副本。

#### 运行

如果你使用了静态库，现在可以直接运行程序（`./a.out`）。

如果是动态库，系统需要知道在哪里找到它。解决方案：

*   贿赂系统管理员，将`.dll`或`.so`文件放入系统路径。如果多个程序使用它并且你的程序足够重要，这样做是合理的。

*   将`.dll`或`.so`复制到可执行文件所在的文件夹。这对于单个项目很好；但如果有很多文件夹，就会有很多副本，效果不佳。

*   设置环境变量，以便系统能够找到它。这就是我对 SSDL 所做的，你可以在文件夹中的脚本（`runx`、`runw`、`gdbx`等）中看到。命令如下：

```
export LD_LIBRARY_PATH=../cardLibg++ #Unix
PATH="../cardLibg++:$PATH"           #Windows
```

#### Makefile

这些长命令重复输入很繁琐，因此它们被捆绑到本章源代码的 Makefile 中：一种用于构建库，一种用于构建使用该库的程序，并且在后者的文件夹中，有指向库路径的脚本。

编辑第一个 Makefile 以选择要创建的库类型，然后编辑所有 Makefile 以设置路径、可执行文件名等。

### Microsoft Visual Studio



#### 静态库 – 最简单的选择

要在 Visual Studio 2017 中构建静态库，请选择“文件”➤“新建”➤“项目”，然后选择“Visual C++”➤“Windows 桌面”➤“静态库”。在 2019 版本中，点击“创建新项目”并在列表中滚动查找。

创建项目后，它会要求你使用“预编译头”。^(⁶⁵) 你可以：

*   **通过在每个源文件开头添加一行来支持此功能**：根据新项目提供的内容，添加以下之一：

    ```
    #include 
    ```

    或

    ```
    #include "pch.h"
    ```

    该行必须位于任何其他 `#include` 之前，否则代码将无法编译。

如果你不想执行所有这些操作，可以通过一步解决：

*   **消除预编译头**，方法如下：在“项目”➤“属性”中，针对“所有配置/所有平台”（顶行），设置“配置属性”➤“C/C++”➤“预编译头”➤“预编译头”为“不使用预编译头”。你可以忽略编译器随项目提供的文件。

使用你库的项目需要知道在哪里找到其包含文件。在“所有配置/所有平台”的项目属性下，适当设置“配置属性”➤“C/C++”➤“常规”➤“附加包含目录”（参见图 24-2）。

![../images/477913_1_En_24_Chapter/477913_1_En_24_Fig3_HTML.jpg](img/477913_1_En_24_Fig3_HTML.jpg)

图 24-3

在 Visual Studio 中告知项目库的位置

![../images/477913_1_En_24_Chapter/477913_1_En_24_Fig2_HTML.jpg](img/477913_1_En_24_Fig2_HTML.jpg)

图 24-2

在 Visual Studio 中告知项目库包含文件的位置

将库的路径添加到“配置属性”➤“链接器”➤“常规”➤“附加库目录”（图 24-3）。其位置会因配置和平台而异；如果你使用 x86/Win32，路径中可能包含 `Debug` 或 `Release`；否则可能包含 `x64/Debug` 或 `x64/Release`。建议从 Debug 和 x86 开始。

现在，你必须告知它库的*名称*。在“项目属性”的“所有配置/所有平台”下，将库的名称添加到“配置属性”➤“链接器”➤“输入”➤“附加依赖项”（图 24-4）。它将是 `<你的库项目名称>.lib`。

![../images/477913_1_En_24_Chapter/477913_1_En_24_Fig4_HTML.jpg](img/477913_1_En_24_Fig4_HTML.jpg)

图 24-4

在 Visual Studio 中添加库依赖项



#### 动态链接库（DLL）——不那么简单的方法

要制作你自己的 DLL，请回顾上一节的内容，但在项目类型中选择“动态链接库”而非“静态库”。

现在假设它已经构建好了……

当指导新程序使用你的库时，在项目属性中指定库文件（图 24-4）时，它仍然是 `<你的项目>.lib`。我以为我们创建的是 DLL？是的，但我们实际上创建了两个东西：`.dll` 文件（包含运行时代码）和一个 `.lib` 文件，后者在编译时告诉程序：“你稍后将从 DLL 中导入这些内容。”

这就是事情变得奇怪的地方。当编译器看到函数原型时，它需要知道是要编译并导出它（因为正在编译库本身），还是从 DLL 中导入它（因为正在编译使用该库的程序）。表示方法是在函数原型前加上 `__declspec` `(` `dllexport` `)` 或 `__declspec(` `dllimport` `)`。`__declspec` 的意思是“我要告诉你关于这个函数的一些信息”，而 `dllexport`/`dllimport` 的含义则不言自明。

那么，我们是否要为每个原型编写两个版本，一个用于导入，一个用于导出？

下面这个常见的技巧意味着我们不必这样做：

1.  编写一个如示例 24-2 所示的 `.h` 文件。

```
//用于使 DLL 函数导入或导出的头文件
//  -- 摘自《C++ for Lazy Programmers》
#ifndef CARDSSETUP_H
#define CARDSSETUP_H
# ifdef IM_COMPILING_MY_CARD_LIBRARY_RIGHT_NOW
#  define DECLSPEC __declspec(dllexport)
# else
#  define DECLSPEC __declspec(dllimport)
# endif //IM_COMPILING_MY_CARD_LIBRARY_RIGHT_NOW
#endif //CARDSSETUP_H
示例 24-2
一个用于辅助 DLL 项目的 .h 文件
```

现在，`DECLSPEC` 表示“此内容将被导出”*或*“此内容将被导入”……这取决于我们是在编译库本身还是在使用它。恰到好处。

1.  在库的每个 `.cpp` 文件中，写入以下 `#define`：

    ```
    #define IM_COMPILING_MY_CARD_LIBRARY_RIGHT_NOW
    ```

    这样它就能知道 `DECLSPEC` 应该是什么。

    这必须在任何与你的项目相关的 `.h` 文件之前完成（以便它们能使用它），并且如果使用了预编译头，则必须在 `#include <stdafx` `.h>/#include "` `pch.h` `"` 之后完成（因为它总是放在最前面）。

2.  将 `DECLSPEC` 放在从 `.cpp` 文件中导出的所有内容之前。

3.  ……同样放在 `.h` 文件中相应原型的前面。它们必须匹配。

文件看起来会像示例 24-3 和 24-4 那样。示例 24-5 展示了如何在 `montana.h` 中使用 `Cards` 成员；在 `montana.cpp` 中，我只写了 `using namespace Cards;`，没有做其他更改。

```
//Montana 类，用于 Montana 纸牌游戏
//  -- 摘自《C++ for Lazy Programmers》
#include "gridLoc.h"
#include "cell.h"
#include "deck.h"
#ifndef MONTANA_H
#define MONTANA_H
class Montana
{
public:
enum { ROWS = 4, CLMS  = 13};
Montana   () {};
void play ();
private:
//发牌和重新发牌
void deal               (Cards::Deck& deck, Cards::Waste& waste);
void cleanup            (Cards::Deck& deck, Cards::Waste& waste);
...
//数据成员
Cards::Cell grid_       [ROWS][CLMS];     //牌所在位置
GridLoc     emptyCells_ [NUM_EMPTY_CELLS];//空单元格所在位置
};
#endif //MONTANA_H
示例 24-5
montana.h 的一部分，展示了命名空间 Cards 的使用
```

```
//Card 类
//  -- 摘自《C++ for Lazy Programmers》
#include "stdafx.h" //或者可能是 #include "pch.h"
#include 
#define IM_COMPILING_MY_LIBRARY_RIGHT_NOW
//参见 setup.h。必须放在与 card 相关的包含之前，
//如果有 stdafx/pch.h，则放在其后
#include "card.h"
using namespace std;
namespace Cards
{
DECLSPEC void Card::read(std::istream &in)
{
try { in >> rank_ >> suit_; }
catch (BadRankException&)
//如果读取 rank_ 抛出了异常
{
in >> suit_;    // 同时消耗掉 suit
throw;          // 并继续抛出异常
}
}
DECLSPEC istream& operator>> (istream& in, Suit& s)
{
...
}
...
}
示例 24-4
card.cpp 的一部分，设置为生成 DLL，并形成一个命名空间
```

```
//Card 类
//  -- 摘自《C++ for Lazy Programmers》
#ifndef CARD_H
#define CARD_H
#include 
#include "cardsSetup.h"
namespace Cards
{
enum Rank { ACE = 1, JACK = 11, QUEEN, KING };
enum Suit { HEARTS, DIAMONDS, CLUBS, SPADES };
DECLSPEC std::ostream& operator> (std::istream& in,  Rank& r);
DECLSPEC std::istream& operator>> (std::istream& in,  Suit& s);
class Card
{
public:
Card(Rank r = Rank(0), Suit s = Suit(0)) :
rank_(r), suit_(s)
{
}
Card(const Card& other) { *this = other; }
DECLSPEC void read(std::istream &in);
private:
Suit suit_;
Rank rank_;
};
inline
std::ostream& operator> (std::istream& in, Card& foo)
{
foo.read(in);  return in;
}
}
#endif //CARD_H
示例 24-3
card.h 的部分内容，设置为生成 DLL，并形成一个命名空间
```

如果一切顺利，在使用你库的程序中还需要设置一件事：它需要在运行时找到 DLL。

最简单的方法是将 DLL 复制到项目文件夹中。或者将其放入系统 PATH 中（这可能需要管理员权限）。

如果这不是你想要的，请转到项目属性（图 24-5），并设置“配置属性” ➤ “调试” ➤ “环境”。需要更新 PATH 变量，同时不要忘记旧的 PATH……如果 DLL 的位置是 `..\cardLibDLL\Debug`，你可以设置 `PATH=..\cardLibDLL\Debug\;%PATH%`。

![../images/477913_1_En_24_Chapter/477913_1_En_24_Fig5_HTML.jpg](img/477913_1_En_24_Fig5_HTML.jpg)

示例 24-5

在 Visual Studio 中设置 PATH

#### 防错指南

*   **你对项目属性做了更改，但没有生效。** 很容易忽略项目属性窗口的顶行（图 24-5）。有时你修改了一个配置，但实际使用的是另一个配置。我倾向于尽可能编辑“所有配置”、“所有平台”。

*   **编译器抱怨像** `cout` **这样的常见内容不存在。** 将 `#include <` `stdafx.h` `>` 或 `#include "` `pch.h` `"` 放在其他包含之前，或者停止使用预编译头；请参阅本节开头部分。

*   **运行时，程序找不到 DLL。** 但你之前已经设置了 PATH 变量。

    如果 PATH 中没有拼写错误，可能是你删除了 `.user` 文件。该文件包含了环境信息。重新创建它应该能解决问题。

*   **运行时，程序无法启动；错误信息不明确。** 可能是你的程序平台（Win32 或 x86 与 x64）与 DLL 不匹配。

### 练习

1.  将 `PriorityQueue`、`List`、`Time`、`Fraction` 或你在之前练习中编写的其他类，放入它自己的库中，并将其链接到一个使用它的程序。

2.  创建一个名为 `shapes` 的库（位于命名空间 `shapes` 中），使用第 21 章的 `Shape` 层次结构，并根据你的喜好进行扩展；然后将其链接到一个使用这些 `Shape` 的程序。你需要调整 `basicSSDLProject` 中的 Makefile 或 .vcxproj 文件，以处理 SDL/SSDL 包含文件和库文件。

脚注 1   2

