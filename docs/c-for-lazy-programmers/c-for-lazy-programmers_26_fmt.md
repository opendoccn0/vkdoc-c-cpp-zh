# 26. 冷门知识（推荐）

这些都是额外内容，但既有趣又有用。为了提供一些练习和熟悉度，有些内容建立在其他内容之上，所以我建议按顺序阅读。

## `sstream`：像使用 `cin`/`cout` 一样使用 `string`

在我看来，这是最有用的新特性之一：可用于文件 I/O、将打印输出发送到图形显示，以及处理复杂的用户输入。

假设你想在平视显示器顶部居中显示游戏详情。

```
Points: 32000  /  Time left: 30.2  /  Mood: Annoyed
```

你可以计算每个标签和每个值的宽度（用可变宽度字体做到这点可不容易），然后根据这些计算每个项目的打印位置……如果你真这么做了，现在就交出你的“懒惰程序员”徽章吧。

或者，你也可以进行大量转换和字符串拼接，然后将其发送给 `SSDL_RenderTextCentered`，如下所示。再次提醒，交出徽章。

```
string finalString = string ("Points: ")
+ int2String (points) //你到底怎么把 int 转成 string？
+ "/ Time left: "     //直觉告诉我这并不简单
+ double2String(time) //而 double 会更麻烦。
+ " / Mood: " + mood;
SSDL_RenderTextCentered(finalString, SSDL_GetWindowWidth()/2, 10);
//向下 10 像素
```

如果我们发送其他类型的变量，比如 `Point2D`，我们还需要更多的转字符串函数。这工作量太大了。

这时 `stringstream` 就登场了。它集 `cin`、`cout` 和 `string` 于一身。你可以向它写入内容，然后提取生成的字符串；或者放入一个字符串，然后从中读取。

要使用 `<<` 构造字符串，请执行以下操作：

1.  `#include <sstream>`。
2.  声明一个 `stringstream`。
3.  使用 `<<` 向 `stringstream` 打印内容。
4.  使用 `str()` 成员函数访问你构造好的字符串。

如果你想再次使用它，可以将其内容重置为 `""`，例如 `myStringStream.str("")`。^(⁷⁰)

示例 26-1 使用 `stringstream` 将文本发送给 `SSDL_RenderTextCentered`。输出结果见图 26-1。

![../images/477913_1_En_26_Chapter/477913_1_En_26_Fig1_HTML.jpg](img/477913_1_En_26_Fig1_HTML.jpg)

图 26-1 `stringstream` 程序的输出

```
//Program that uses stringstream to center
//   multiple things on one line
//      -- from _C++ for Lazy Programmers_
#include                         //Step #1: #include 
#include "SSDL.h"
using namespace std;
int main(int argc, char** argv)
{
    int points = 3200;                  //Some arbitrary data to test
    double time = 30.2;                 // printing to HUD
    char mood[] = "Annoyed";
    stringstream out;                     //#2: Declare a stringstream
    out << "Points: " << points << "   /   Time left: "
        //#3: Print to stringstream
        << time << "   /   Mood: " << mood;
    string result = out.str();            //#4: Access with str()
    SSDL_RenderTextCentered(result.c_str(),
        SSDL_GetWindowWidth()/2, 10);
    SSDL_WaitKey();         //Wait for user to hit a key
    return 0;
}
```
示例 26-1 一个使用 `stringstream` 的简易平视显示器 (HUD)

你也可以将 `stringstream` 用作输入源：使用 `str` 设置字符串，然后使用 `>>` 从中提取内容：

```
dataLine.str ("Flourine  0.52 0.63");
dataLine >> elementName >> firstReading >> secondReading;
```

使用 `stringstream` 进行输入涉及以下步骤：

1.  `#include <sstream>`。
2.  声明一个 `stringstream`。
3.  使用 `str()` 成员函数初始化 `stringstream`。
4.  使用 `>>` 从 `stringstream` 读取内容。

如果可能遇到输入耗尽的情况，你可以在重用前调用 `clear()`，例如 `dataLine.clear()`，以清除错误标志。表 26-1 总结了你最可能用到的 `stringstream` 函数。

表 26-1 常用的 `stringstream` 函数（简化版）

| `stringstream& operator<< (stringstream&, const SomeType& thingToPrint);` | 打印到 stringstream 的内容中 |
| `stringstream& operator>> (stringstream&, SomeType& thingToRead);` | 从 stringstream 的内容中读取 |
| `string stringstream::str() const;` | 返回 stringstream 的内容 |
| `void stringstream::str(const string&);` | 设置 stringstream 的内容 |
| `void stringstream::clear();` | 清除在读取或写入 stringstream 时可能设置的任何错误标志 |

### 练习

1.  假设我们有一组文件：`file1.txt, file2.txt`……`file100.txt`。使用 `stringstream` 构造第 x 个文件的文件名。
2.  编写并测试一个函数模板，该模板接收一个变量，将其打印到字符串中，并返回该字符串。
3.  用一个包含单词和数字的文本初始化一个字符数组，然后使用 `stringstream` 将其各部分适当地读取到变量中。
4.  （使用文件 I/O）读取一个包含数字的文件，忽略注释标记 `#` 之后的所有内容。方法如下：读取一行；丢弃你在该行中找到的任何 `#` 之后的内容；然后从剩余部分中读取所有数字，并将它们推入一个向量。

## `iomanip`：格式化输出

假设你想按列打印表格。`'\t'` 很笨拙——你最好的选择是使用**操纵器** `setw`，它位于 `iomanip` 头文件中。

```
cout << setw(10) << Thing1 << Thing2 << "\n";
```

这会将 `Thing1` 在 10 个空格内右对齐打印。（`Thing2` 不受影响。）如果 `Thing1` 太大，嗯，它会超出。如果你想让它左对齐，可以这样做：

```
cout << left;
cout << setw(10) << Thing1 << Thing2 << "\n";
```

`left` 是我们发送给 `cout` 的一条消息，表示现在开启左对齐。使用 `cout << right;` 可将其恢复为默认值。

这有助于整齐地打印浮点数：

```
cout << setprecision (2);
```

与 `left` 一样，`setprecision` 会持续生效，直到你将其更改为其他值。默认值为 6。

示例 26-2 使用这些操纵器整齐地打印了两个熟悉行星的统计数据。

```
//Program to print temp, pressure for Venus and Earth
//      -- from _C++ for Lazy Programmers_
#include <iostream>
#include <iomanip>   //for setw and setprecision
using namespace std;
int main ()
{
    //constants related to spacing on the page
    const int      PLANET_SPACE =    10;
    const int        TEMP_SPACE =    15;
    const int    PRESSURE_SPACE =    15;
    //planetary temperature and pressure
    const double     VENUS_TEMP =   464;
    const double VENUS_PRESSURE = 92000;
    const double     EARTH_TEMP =    15;
    const double EARTH_PRESSURE =  1000;
    //Right-justify, and use 1 (fixed) decimal point precision
    cout << right << fixed << setprecision (1);
    //Print the headers
    cout    << setw (PLANET_SPACE)  << " "
            << setw (TEMP_SPACE  )  << "Average"
            << setw (PRESSURE_SPACE)<< "Surface"    << endl;
    cout    << setw (PLANET_SPACE)  << " "
            << setw (TEMP_SPACE  )  << "temperature"
            << setw (PRESSURE_SPACE)<< "pressure"   << endl;
    cout    << setw (PLANET_SPACE)  << "Planet"
            << setw (TEMP_SPACE  )  << "(degrees C)"
            << setw (PRESSURE_SPACE)<< "millibars" << endl;
    cout    << endl;
    //Print the data
    cout    << setw (PLANET_SPACE)  << "Venus"
            << setw (TEMP_SPACE  )  << VENUS_TEMP
            << setw (PRESSURE_SPACE)<< VENUS_PRESSURE << endl;
    cout    << setw (PLANET_SPACE)  << "Earth"
            << setw (TEMP_SPACE  )  << EARTH_TEMP
            << setw (PRESSURE_SPACE)<< EARTH_PRESSURE << endl;
    cout    << "\n...I think I'll just stay home.\n\n";
    return 0;
}
```
示例 26-2 使用 `iomanip` 整齐打印天文数据表格的程序

输出如下：

```
Average        Surface
temperature       pressure
Planet    (degrees C)      millibars
Venus          464.0        92000.0
Earth           15.0         1000.0
...I think I'll just stay home.
```

其他 `iostream` 操纵器见表 26-2。要使用那些带参数的操纵器，如 `setw` 和 `setprecision`，你需要 `#include <iomanip>`。关于如何使用这些操纵器的更多细节在表后，但你很少会用到它们；`setw` 和 `setprecision` 通常就能满足我的所有需求。

表 26-2 `iostream` 操纵器部分列表。默认值以**粗体**显示

| 操纵器 | 含义 | 持久性 |
| --- | --- | --- |
| **列对齐与填充** |
| `left/right/internal` | 在 `setw` 之后使用填充字符时，将填充添加到值的左侧/**右侧**/内部（参见本节说明） | 直到被更改 |
| `setfill (char fillchar)` | 在 `setw` 之后填充时，使用字符 `fillchar`。默认值为 **‘ ‘** | 直到被更改 |
| `setw (int width)` | 使用 `width` 个字符打印下一个内容，并用填充字符填充。如果下一个内容需要更多空间，则按需提供。默认宽度为 **0** | 仅影响下一个打印内容 |
| **刷新输出** |
| `flush` | 立即打印输出缓冲区中的所有内容（参见本节说明） | 立即生效 |
| `unitbuf/nounitbuf` | 在每次 `<<` 操作后立即/**不立即**将输出缓冲区发送到输出（参见本节说明） | 直到被更改 |
| **数值表示** |
| `defaultfloat` | 对浮点数使用默认格式（参见本节说明） | 直到被更改 |
| `fixed` | 对浮点数使用定点格式：小数点右侧的位数与 `setprecision` 指定的完全一致，且无指数部分 | 直到被更改 |
| `hex/oct/dec` | 以十六进制/八进制/**十进制**读取和打印整数值 | 直到被更改 |
| `scientific` | 对浮点数使用科学计数法格式：小数点左侧恰好一位；小数点右侧的位数与 `setprecision` 指定的完全一致；以及一个指数部分，例如 `e+003` | 直到被更改 |
| `setbase (int base)` | 将基数设置为 8、**10** 或 16 | 直到被更改 |
| `setprecision (int p)` | 将浮点数打印精度设置为 `p`。默认值为 **6** | 直到被更改 |
| `showbase/noshowbase` | 以十六进制格式打印整数值时，显示/**不显示**前导的 `h` | 直到被更改 |
| `showpoint/noshowpoint` | 打印浮点数时，显示/**不显示**小数点 | 直到被更改 |
| `showpos/noshowpos` | 打印正数时，显示/**不显示**前导的“+” | 直到被更改 |
| `uppercase/nouppercase` | 在科学计数法中打印 `e`，在十六进制基数中打印 `x` 时，使用大写/**小写** | 直到被更改 |
| **设置/重置标志** |
| `setiosflags (int flags)` | 设置格式化标志。此函数通过设置这些标志来复制本表中其他操纵器的效果^(⁷¹) | 直到被更改 |
| `resetiosflags (int flags)` | 取消设置（清除）格式化标志 | 直到被更改 |
| **输入中的空白字符** |
| `skipws/noskipws` | **始终跳过**/不跳过后续输入中的空白字符，停在第一个非空白字符处 | 直到被更改 |
| `ws` | 跳过后续输入中的空白字符，停在第一个非空白字符处。如果 `skipws` 已开启，则无需使用 | 立即生效 |
| **其他** |
| `boolalpha/noboolalpha` | 将布尔值打印/读取为“true”或“false”/**作为 1 或 0** | 直到被更改 |
| `endl` | 打印换行符（`'\n'`）并执行 `flush` | 立即生效 |
| `ends` | 打印空字符（`'\0'`） | 立即生效 |

### 排版

`left, right, internal`。 `left`和`right`表示放置填充字符，以使打印的值左对齐或右对齐。使用`internal`时，如果打印的值是带有前导+或-符号的数字，则符号打印在左侧，数字打印在右侧，并在两者之间添加填充字符。如果打印的值是其他任何内容，则内部对齐的工作方式与右对齐相同。

`showpoint`。如果你对浮点数使用定点格式（或默认格式），并且小数点右侧没有显示任何内容，那么它也不会显示小数点，除非你使用`cout << showpoint`。例如，默认情况下，350.0 显示为`350`，但如果你使用`cout << showpoint`，它末尾会有一个`.`，如`350.`。

`scientific`格式在小数点左侧有一位数字，小数点右侧的位数与`setprecision`指定的完全一致，并带有一个指数：例如`6.023e+023`，表示 6.023×10²³，或`3.14159e+000`，表示 3.14159×10⁰，即 3.14159，也就是π。

`fixed`格式没有指数，并且与科学计数法一样，小数点右侧的位数与`setprecision`指定的完全一致。

`defaultfloat`将精度视为数字中小数点右侧或左侧的最大位数——对于大数字，这个最大值可能会被覆盖。（如果精度为 4，数字 12345.2 将打印为 12345——覆盖了最大值 4，以便你能读取该数字。）它可能会省略末尾的 0；即使精度大于 3，6.1500 也可能打印为 6.15。

（最好不要过多思考`defaultfloat`；它适用于你确实不在乎格式的情况。）

`flush, unitbuf`。当你打印某些内容时，它可能不会立即显示在屏幕上。`cout << flush`会使所有等待打印的内容立即显示出来。`cout << unitbuf`表示每次打印内容时都执行此操作。

当你打印一个`endl`时，该行无论如何都会被刷新，所以通常不必为此费心。

### 练习

1. 使用`setw`以及你可能需要的任何其他内容，打印一份可供他人填写的表格——可以是申请表（包含姓名、地址等），也可以是更有趣的内容。由你决定。
2. 打印一个 8x8 的网格，类似于棋盘。
3. 打印一张表格，显示从 2 岁到你当前年龄，每年摔倒的次数。希望这个数字有所下降。让表格看起来整洁。
4. 打印一张表格，列出你冲浪店里各种物品的价格：冲浪板、冲浪板包、凉鞋等等。金额中的小数点应对齐。
5. 打印一张表格，列出上述物品的重量。
6. 使用科学计数法，打印以下事件在任何一年中发生的概率：发生重大政治丑闻；火星上自发形成生命；彗星撞击尤卡坦半岛，使我们走上恐龙灭绝的道路；发生比用 C++编程更有趣的事情（当然，概率最低）。使用科学计数法。数字可以自己编——其他人也都是这么做的。

## 命令行参数

本节中的示例和练习，与大多数使用命令行参数的程序一样，都需要文件 I/O（参见第 13 章）。

尤其是在 Unix 世界中，有时需要向程序传递参数。Unix 和 MinGW 用户对此非常熟悉：你们曾输入过类似 `cd myFolder`、`g++ -o a.out myprogram.cpp` 和 `gdb a.out` 这样的命令。

假设你想编写一个程序来检查文本文件的差异。命令可能如下所示：`./mydiff file1.txt file2.txt`

你需要修改 `main` 函数的第一行：`int main (int argc, char* argv[])`

`argc`（“参数计数”）是参数的数量，而 `argv`（“参数向量”，但它是一个数组，而不是 `vector`）是一个字符数组的数组，每个元素包含一个参数，从程序名开始。

因此，如果你的命令是 `./mydiff file1.txt file2.txt`，那么 `argc` 将为 3，而 `argv` 将包含图 26-2 中所示的值。

![../images/477913_1_En_26_Chapter/477913_1_En_26_Fig2_HTML.png](img/477913_1_En_26_Fig2_HTML.png)

图 26-2

可能的命令行参数

示例 26-3 展示了该程序的代码。

首先，它确保我们拥有合理数量的参数。如果出现问题，通常的做法是告知用户预期的输入。`argv[0]` 始终是程序名。（我们没有将其硬编码为“`./mydiff`”，以防以后更改程序名。）

`cerr` 类似于 `cout`，但它不能通过 `>` 重定向，因此对于错误消息非常有用。不过，使用 `cout` 也可以。

```
//Program to find the difference between two files
//  -- from _C++ for Lazy Programmers_
#include <iostream>
#include <fstream>
#include <cstdlib>  //for EXIT_FAILURE, EXIT_SUCCESS
#include <string>
using namespace std;

int main (int argc, char** argv)
{
    //Did we get right # of arguments? If not, complain and quit
    if (argc != 3) //3 args: 1 program name, plus 2 files
    {              //On failure, tell user what user should've entered:
        cerr << "Usage: " << argv[0] << " file1 file2\n";
        return EXIT_FAILURE ;
    }

    //Load in the 2 files
    ifstream file1(argv[1]), file2(argv[2]); //open files

    if (! file1) //On failure, say which file wouldn't load
    {
        cerr << "Can't open " << argv[1] << '\n';
        return EXIT_FAILURE;
    }
    if (! file2)
    {
        cerr << "Can't open " << argv[2] << " (called \"second file\"\n";
        //this is conventional
    }

    string line1, line2;
    int lineNum = 1;

    while (file1 || file2) //While either is still going
    {
        if (file1) getline(file1, line1);
        if (file2) getline(file2, line2);

        if (line1 != line2) //If they differ, print both
        {
            cout << "Line #" << lineNum << ":\n";
            cout << '\t' << argv[1] << ": " << line1 << endl;
            cout << '\t' << argv[2] << ": " << line2 << endl;
        }

        ++lineNum;
    }

    //If either file has more lines than the other, print remainder
    while (file1)
    {
        getline(file1, line1);
        if (file1) cout << argv[1] << ": " << line1 << endl;
    }

    while (file2)
    {
        getline(file2, line2);
        if (file2) cout << argv[2] << ": " << line2 << endl;
    }

    return EXIT_SUCCESS;
}
示例 26-3
diff.cpp：一个使用命令行参数的程序
```

要运行此程序，请键入 `./mydiff file1 file2`。Visual Studio 用户通常可以在 `Debug/` 或 `Release/` 目录中找到可执行文件。

### 在 Visual Studio 中使用命令行参数进行调试

如果你在 Visual Studio 环境中直接点击“调试”，程序会像没有参数一样运行，因为它确实没有参数。要解决此问题，请进入“项目”菜单 ➤ “属性” ➤ “配置属性” ➤ “调试”，然后在“命令参数”中添加你的参数（图 26-3）。

命令行参数存储在 `.user` 文件中。如果你删除了该文件，则必须重新添加这些参数。

![../images/477913_1_En_26_Chapter/477913_1_En_26_Fig3_HTML.jpg](img/477913_1_En_26_Fig3_HTML.jpg)

图 26-3

在 Microsoft Visual Studio 中设置命令参数

### 在 Unix 中使用命令行参数进行调试

无论是在 `ddd` 还是 `gdb` 中，在提示符下键入

```
set args file1.txt file2.txt
```

即可完成设置。

### 练习

1. 编写一个程序 `grep`，它是 Unix 实用程序的简化版本。该程序应输出标准输入中包含给定单词的所有行。因此，如果你有一个文件 `input.txt`，内容如下：

```
alpha
beta
alphabet
```

那么命令 `grep alpha < input.txt` 应在屏幕上打印：

```
alpha
alphabet
```

2. 在上一个练习的基础上，添加一个选项 `-n`，如果存在该选项，则指示 `grep` 打印输出每一行的行号。（以 `-` 开头的标志在 Unix 命令中很常见。）给定上述输入，命令 `grep -n alpha < input.txt` 应在屏幕上打印：

```
1:alpha
3:alphabet
```

3. 编写一个程序 `getcolumns`，对于包含数字列形式的输入，该程序仅输出指定列到标准输出。例如，如果你调用 `getcolumns 0 3` 并得到如下输入：

```
1900    -0.06    -0.05    -0.05    -0.08    -0.07    -0.07
1901    -0.07    -0.21    -0.14    -0.06    -0.2     -0.13
...
```

输出应仅显示第 0 列和第 3 列：

```
1900    -0.05
1901    -0.14
...
```

我建议使用 `stringstream`。使用 `iomanip` 也无妨。

## `static_cast` 等

简而言之：无论你之前在哪里写了 `newtype (value)`，现在都写成 `static_cast<newtype> (value)`：

```
double dbl = double (intVal);
```

变成

```
double dbl = static_cast<double> (intVal);
```

并且

```
((ChildClass*) (parentClassPtr))->childClassFunction ();
```

变成

```
(static_cast<ChildClass*> (parentClassPtr))->childClassFunction ();
```

为什么？这样当你尝试写

```
int* intArray = static_cast<int*> (myFloatArray); //huh?!
```

时，编译器就不会允许。这是为了指针安全。

我不推荐 C++ 提供的其他`强制类型转换运算符`，如果你直接跳到下一节，我也不会责怪你。

还在这里？好吧。以下是其他类型：

* `const_cast<type>`。这允许你添加或移除 `const` 属性：

```
((const_cast<NonConstType*>(someVar))->print (cout);
//添加 const 属性
((const_cast<NonConstType*>(someConst))->alterMeInSomeWay();
//移除 const 属性
```

……但你不能安全地将其应用于最初声明为 `const` 的对象。*可以*将其应用于作为 `const` 参数传入的对象。

我避免使用它。如果它是非 `const` 的，那么使用 `const` 能做而使用非 `const` 不能做的事情并不多。如果它是 `const` 的，我真的不应该破坏这种安全性。

* `dynamic_cast<type>`。这允许你在涉及虚函数的继承层次结构中进行类型转换。我从未使用过它。

* `reinterpret_cast<type>`。这并非完全“无所不能”——它不影响 `const` 属性，并且不能转换它无法处理的内容——但它可以做一些奇怪的事情，比如将上面的 `myFloatArray` 转换为 `int*`。我也从未使用过它。

但也许我*确实*在不知情的情况下使用过最后一种，那是在我们只有更旧、更简单的强制类型转换 `<type>()` 的时候。当你这样做时，C++ 会按顺序尝试这些类型的转换：

* `const_cast`
* `static_cast`
* `static_cast` 后跟 `const_cast`
* `reinterpret_cast`
* `reinterpret_cast` 后跟 `const_cast`

寻找一个可行的转换。如果都失败，则无法进行转换。

在我看来，我们使用 `static_cast` 而不是旧式强制类型转换，主要是为了确保它不会在我们不知情的情况下演变成 `reinterpret_cast`。

## 默认构造函数和 `=`

在本书的前面部分，我避免使用构造函数和 operator= 的默认行为，理由是 C++ 的猜测有时会严重错误：具体来说，它会复制数组地址而不是其内容。

但有时它又是完全正确的。我们可以通过第 19 章的 `Card` 类节省一点时间：

```
class Card
{
public:
    Card            ();
    Card            (const Card& other) = default;
    Card& operator= (const Card& other) = default;
    ...
private:
    Rank rank_; Suit suit_;
};
```

如果我们打算采用 C++ 的默认行为，最好知道它们做了什么！大致如下：

* 在默认（无参数）构造函数中，默认构造所有部分。`Card () {}` 也会这样做，所以我可以直接保留它。
* 在复制构造函数中，使用你已有的方式（对于类使用复制构造函数，对于基本类型使用 `=`）复制父类和成员。
* 在 `=` 中，对所有部分调用 `=`。

使用 `=` 解释了为什么它对数组不起作用——但对于许多其他情况来说，这没问题。

## `constexpr` 与 `static_assert`：将工作移至编译期

如果能把部分工作挪到编译期完成，运行时的速度就会更快。这可不是什么坏事。

`constexpr` 虽然名字里带“const”，但实际上意味着“在编译期执行”，尽管它通常会让事物变成常量。以下是它的一个用途：

```
constexpr int THE_WITCHING_HOUR=3; //用 enum 也能实现
constexpr double PI = 3.14159;     //但用 enum 就不行了
```

另一个用途是：`constexpr` 函数。示例 26-4 中就有几个。

```
//Card 类
//  -- 摘自《C++ for Lazy Programmers》
#ifndef CARD_H
#define CARD_H
#include <iostream>

//Rank 和 Suit：Card 的组成部分
//我将它们设为全局，这样在使用时就不必反复写
// "Card::" 了。
enum Rank {ACE=1, JACK=11, QUEEN, KING};
enum Suit {HEARTS, DIAMONDS, CLUBS, SPADES};
enum Color{BLACK, RED};

std::ostream& operator<< (std::ostream& out, Rank r);
std::istream& operator> (std::istream& in, Rank& r);
std::istream& operator>> (std::istream& in, Suit& s);

class BadRankException {};  //当 Rank 超出范围时使用
class BadSuitException {};  //当 Suit 超出范围时使用

inline
constexpr Color toColor(Suit s)
{
    if (s == HEARTS || s == DIAMONDS) return RED; else return BLACK;
}

//...以及 Card 类。
class Card
{
public:
    constexpr Card(Rank r=Rank(0), Suit s=Suit(0))
        : rank_(r), suit_(s)
    {
    }
    constexpr Card            (const Card& other) = default;
    constexpr Card& operator= (const Card& other) = default;
    constexpr bool operator== (const Card& other) const
    {
        return rank() == other.rank () && suit() == other.suit();
    }
    constexpr bool operator!= (const Card& other) const
    {
        return !(*this == other);
    }
    constexpr Suit  suit () const { return suit_; }
    constexpr Rank  rank () const { return rank_; }
    constexpr Color color() const
    {
        return toColor(suit());
    }
    void print (std::ostream &out) const { out << rank () << ' ' << suit (); }
    void read  (std::istream &in)       { in  >> rank_ >> suit_; }

private:
    Rank rank_; Suit suit_;
};

std::ostream& operator<< (std::ostream& out, const Card& foo)
{
    foo.print (out);  return out;
}
std::istream& operator>> (std::istream& in,        Card& foo)
{
    foo.read  (in);  return in;
}

inline
constexpr Card JOKER(Rank(-1), Suit(-1));

//适用于 C++17 的后续实现

#endif //CARD_H
示例 26-4
Card 类，使用了默认构造函数和 constexpr
```

我不会深入细节，但你可以将一个函数（成员函数或非成员函数）声明为 `constexpr`，只要它足够简单，并且依赖于其他同样可以是 `constexpr` 的部分。

这里我喜欢的一点是上面 `JOKER` 的声明。使用 `inline constexpr`，我可以在 `.h` 文件中放置常量，而无需在某个 `.cpp` 文件中初始化它们：一行代码就搞定了。

### 注意

在撰写本文时，编译器尚未完全准备好将`inline constexpr`作为其实现的一部分来调用，但你可以设置一个标志，它们就会接受。本章后面的一些部分也需要这个标志。

`g++`：在`g++`命令中添加`-std=c++17`标志。

Visual Studio：将项目属性 ➤ C/C++ ➤ 语言 ➤ C++语言标准设置为`/std:c++17`。

……或者使用本节源代码附带的`Makefile`或`.vcxproj`文件。

现在，让我们测试一下我们的`Card`函数——但我们要在编译期进行测试，使用以下代码：

```
//测试一些 Card 函数...
constexpr Card ACE_OF_SPADES        (ACE, SPADES  );
constexpr Card COPY_OF_ACE_OF_SPADES(ACE_OF_SPADES);
static_assert (ACE_OF_SPADES ==COPY_OF_ACE_OF_SPADES,
"拷贝构造函数或 == 失败");
static_assert (COPY_OF_ACE_OF_SPADES.rank() == ACE &&
COPY_OF_ACE_OF_SPADES.suit() == SPADES,
"拷贝构造函数或访问函数失败");
static_assert (toColor(SPADES) == BLACK,
"toColor 失败");
static_assert (COPY_OF_ACE_OF_SPADES.color() == BLACK,
"Card::color 失败");
static_assert (JOKER.rank() == Rank(-1) &&
JOKER.suit() == Suit(-1),
"JOKER 访问函数或初始化失败");
```

`static_assert(条件, 消息)`接受一个可以在编译期验证的条件，以及一条说明失败可能意味着什么的消息，并在编译期（而非运行时）告知你问题所在。在Visual Studio中，它会在你编辑时就直接告诉你，这更加方便。

## 用户自定义字面量：测量系统间的自动转换

1999年9月23日，美国太空探测器“火星气候轨道器”在火星附近失踪。显然，程序中处理进入轨道的部分，有些计算使用了公制单位，有些则使用了英制单位。程序崩溃了，NASA从那艘价值3.27亿美元的飞船上什么也没得到。哎呀。

我完全感同身受。每次我编写包含三角函数的程序时，我使用角度，而C++使用弧度。

NASA当时没有用C++17编写他们的软件，因为它还不存在。但如果他们用了，他们本可以让计算机在系统之间按需自动转换。方法如下：

1.  编写一个运算符，将你的单位转换为你想用来计算的单位——我将把英里转换为米：

    ```
    long double operator"" _mi  (long double mi)
    {
        return mi * 1609.344; //1 英里 = 1609.344 米
    }
    ```

    你*确实*需要前面的下划线`_`。

2.  像这样调用它：`10_mi`。C++将其视为将10传递给`"" _mi`运算符。

用巴科斯范式（BNF）表示，该运算符看起来像这样（不过你可以添加像`constexpr`这样的限定符）：

`<返回类型>` `operator "" _` `<运算符名称>` `(<参数列表>)`

```
{
```

`<函数体>`

```
}
```

使用方式如下：`<值>``_``<运算符名称>`，中间没有空格。

示例26-5将其与`constexpr`结合使用——何乐而不为呢？——进行了一些简单的计算。

```
//使用用户自定义字面量的程序
//      -- 摘自《C++ for Lazy Programmers》
#include <iostream>
#include <cmath>
using namespace std;

constexpr double PI = 3.14159;

//"字面量"运算符
constexpr
long double operator"" _deg (long double degrees)
{
    return degrees * PI/180;
}

constexpr
long double operator"" _deg (unsigned long long degrees)
{
    return degrees * PI/180;
}

constexpr
long double operator"" _m   (long double  m) { return m;            }
//1 米 = 1 米（废话）
constexpr
long double operator"" _mi  (long double mi) { return mi * 1609.344;}
//1 英里 = 1609.344 米

int main ()
{
    cout << "光速是每秒 186,000 英里。\n";
    cout << "换算成公制，即 ";
    cout <<     186'000.0_mi72   << " 米每秒 --\n"
          << "   应该大约是 " << 300'000'000.0_m  << "。\n";
    cout << "哦，sin(30 度) 大约是 0.5：" 
          << sin(30_deg) << endl;
    return 0;
}
```

输出：

```
光速是每秒 186,000 英里。
换算成公制，即 2.99338e+008 米每秒 --
   应该大约是 3e+008。
哦，sin(30 度) 大约是 0.5：0.5
```

关于参数的两个特殊之处：

**表 26-3 用户自定义字面量运算符可能的参数列表**

| `unsigned long long` | `long double` |
| `const char*` |   |
| `Char` | `const char*, std::size_t` |
| `wchar_t` | `const wchar_t*, std::size_t` |
| `char16_t` | `const char16_t*, std::size_t` |
| `char32_t` | `const char32_t*, std::size_t` |

*   参数列表必须是表26-3中的一组。我主要使用`long double`。

*   它不会在类型之间进行隐式转换（尽管对于像`unsigned`或`long`这样的修饰符比较灵活）。如果你给它`186000_mi`，它会失败，因为它期望的是`double`而不是`int`。要么添加`.0`，要么编写一个期望整数类型的运算符。

### 练习

使用用户自定义字面量，如果可能的话，将其设为`constexpr`：

1.  火星的气压大约是6.1毫巴，地球的气压大约是每平方英寸14.7磅。金星的气压大约是9.3兆帕。在线查找这些单位的换算关系，并计算金星的气压是地球的多少倍，地球的气压是火星的多少倍。

2.  使用用户提供的三个物体的重量（分别以磅、千克和英石为单位），判断哪个最重。

## 一次性使用的Lambda函数

STL的`sort`函数可以接受第三个参数，即一个比较函数，如果第一个参数小于第二个参数，则返回`true`。假设我们想按名称*和*人口对城市进行排序：

```
bool lessThanByName (const City& a, const City& b)
{
    return a.name()            < b.name();
}
bool lessThanByPop     (const City& a, const City& b)
{
    return a.population() < b.population();
}
...
sort (cities.begin(), cities.end(), lessThanByName);
sort (cities.begin(), cities.end(), lessThanByPop);
```

如果某个测试只使用一次，也许我懒得为它创建一个完整的函数。我可以这样做：

```
sort(cities.begin(), cities.end(),
     [](const City& a, const City& b)
     {
         return a.name() < b.name();
     });
```

这被称为“lambda”函数，这个术语借自数学，经由LISP编程语言而来。`[]`是一种表示“函数名放在这里，只是这次我不想费心取名”的方式。

### Lambda捕获

事情变得更奇怪了。假设我想根据城市与某个特定地点的距离来排序。我不能将该地点作为第三个参数传入——`sort`期望的是一个双参数比较函数！但我可以告诉lambda：“把这个变量从外部带进来”：

```
const City DELHI ("Delhi", 25'703'000, { 28_deg, 77_deg });
sort(cities.begin(), cities.end(),
     [&DELHI]
     (const City& foo, const City& bar)
     {
         return distance(DELHI, foo) < distance(DELHI, bar);
     });
```

我加了一个`&`来表示按引用传入——不要复制。此时不能使用`const &`，但由于`DELHI`是`const`的，它不会被修改。

如果lambda只需要查看但不修改某个值，并且复制成本不高，我可以省略`&`：

```
//找出我所在城市名称中是否包含某个坏字母
auto findBadLetter =
    find_if(name.begin(), name.end(),
            [badLetter] (char ch) { return ch == badLetter; });
```

表26-4展示了我们可以在`[]`之间放置哪些内容。通常我们不需要任何东西。但我们可以列出特定的变量，带或不带`&`。我们也可以使用`=`或`&`来表示“让所有内容都进入”。“所有内容”指的是非全局（啊！）且非静态的变量。<sup>(73)</sup> 全局变量和静态局部变量无论如何都可以被引用，无需在`[]`中列出。

**表 26-4 Lambda 捕获**
这些内容放在 lambda 函数的 `[]` 之间，以允许访问非静态局部变量（这些变量不是 lambda 函数的参数）。它们可以组合使用：`arg1, &arg2, this`

| `arg1 [, arg2...]` | 在 lambda 函数中按值使用 arg |
| `&arg [, arg2...]` | 按引用使用 arg（在 lambda 函数中修改它也会在外部修改它） |
| `=` | 按值使用所有可用的变量 |
| `&` | 按引用使用所有可用的变量 |
| `this` | 使用当前对象的成员。如果在非 const 函数中，它们可以被修改 |

（我认为最好明确指定哪些内容可以进入函数——避免使用裸的`&`和`=`。）

示例26-6是城市排序程序。

````markdown
# Lambda 函数城市排序程序

## 示例代码

```cpp
//Program that uses lambda functions to order cities
//  by different criteria
//      -- from _C++ for Lazy Programmers_
#include <iostream>
#include <cmath>    //for sin, cos, asin, sqrt
#include <vector>
#include <string>
#include <algorithm>
#include <cassert>
using namespace std;
//constexprs
constexpr double PI = 3.14159;
//...including user-defined literal operators
constexpr
long double operator"" _deg(unsigned long long deg)
{
    return deg * PI / 180;
}
constexpr
long double operator"" _mi(long double  mi)
{
    return mi * 1609.344;    //1 mi = 1609.344 m
}
//types
struct PointLatLong
{
    long double latitude_, longitude_;
};
class City
{
public:
    City(const std::string& n, int pop, const PointLatLong& l) :
        name_ (n), population_ (pop), location_(l)
    {
    }
    City            (const City&) = default;
    City& operator= (const City&) = default;
    const std::string& name     () const { return name_;       }
    int population              () const { return population_; }
    const PointLatLong& location() const { return location_;   }
private:
    std::string  name_;
    int          population_;
    PointLatLong location_;
};
//function prototypes
double distance(const PointLatLong&, const PointLatLong&);
inline
double distance(const City& xCity, const City& yCity)
{
    return distance(xCity.location(), yCity.location());
}
////Functions for use without lambdas:
//bool lessThanByName(const City& a, const City& b)
//{
//  return a.name() < b.name();
//}
//bool lessThanByPop (const City& a, const City& b)
//{
//  return a.population() < b.population();
//}
int main()
{
    std::vector<City> cities =
    {
        {"London",         10'313'000, { 51_deg,  -5_deg}},
        {"Hamburg",         1'739'000, { 53_deg,  10_deg}},
        {"Paris",          10'843'000, { 49_deg,   2_deg}},
        {"Rome",            3'718'000, { 42_deg,  12_deg}},
        {"Rio de Janiero", 12'902'000, {-22_deg, -43_deg}},
        {"Hong Kong",       7'314'000, { 20_deg, 114_deg}},
        {"Tokyo",          38'001'000, { 36_deg, 140_deg}}
    };
    //Without lambdas:
    //sort(cities.begin(), cities.end(), lessThanByName);
    //sort(cities.begin(), cities.end(), lessThanByPop);
    //Print those cities in different orderings:
    cout << "Some major cities, in alpha order :      ";
    sort(cities.begin(), cities.end(),
         [](const City& a, const City& b)
         {
             return a.name() < b.name();
         });
    for (const auto& i : cities) cout << i.name() << " / ";
    cout << endl;
    cout << "Ordered by population:                   ";
    sort(cities.begin(), cities.end(),
         [](const City& a, const City& b)
         {
             return a.population() < b.population();
         });
    for (const auto& i : cities) cout << i.name() << " / ";
    cout << endl;
    cout << "Ordered by how far they are from Delhi:  ";
    const City DELHI("Delhi", 25'703'000, { 28_deg, 77_deg });
    sort(cities.begin(), cities.end(),
         &DELHI
         {
             return distance(DELHI, a) < distance(DELHI, b);
         });
    for (const auto& i : cities) cout << i.name() << " / ";
    cout << endl;
    cout << "Ordered by how far they are from LA:     ";
    const City LA ( "Los Angeles", 3'900'000, {34_deg, -118_deg} );
    //& will work here -- but &LA would be a little more secure
    sort(cities.begin(), cities.end(),
         &
         {
             return distance(LA, a) < distance(LA, b);
         });
    for (const auto& i : cities) cout << i.name() << " / ";
    cout << endl;
    //And something to illustrate the use of lambda capture by value:
    //Does Los Angeles have an 'x' in it?
    char badLetter = 'x';
    assert(find_if(LA.name().begin(), LA.name().end(),
                   badLetter { return ch == badLetter; })
                   == LA.name().end());
    return 0;
}
```

**示例 26-6**
一个使用 `lambda` 对城市进行排序的程序。为简洁起见，部分内容已省略，但可在源代码中找到。

## 练习

在所有这些练习中——当然——请使用 `lambda` 函数。我引用了未在文本中给出的函数；如有需要，请上网查找：

1. 使用 `for_each` 函数将字符串容器中的每个元素转换为大写。

2. 使用 `count_if` 函数统计容器中有多少个整数是整数的平方。

3. 使用 `all_of` 验证容器中的每个字符串是否都包含用户给定的某个子字符串。

4. 按纬度对前面的 `City` 进行排序。

# 结构化绑定与 `tuple`：一次性返回多个值

在第 7 章中，我可能给你留下了函数只能返回一个值的印象。如果是这样……那我撒谎了。

我们本来就可以返回 `pair`、`vector` 或 `list`……但这里有一种更简单的方法，无需那么多开销就能返回多个值。示例 26-7 展示了具体做法。

1. `#include <tuple>`。`tuple` 是一个值的序列，这些值可能属于不同类型；这就是我们将要返回的内容。

2. **让函数返回** `auto`。它实际上返回的是 `std::tuple <firstType, secondType, ...>`，但何不让编译器自己推断呢？

3. **用** `return std::make_tuple(value1, value2, ...);` **返回你的值**。

4. **将返回值存储在一个“结构化绑定”中：**

    `auto [variable1, variable2, ...] = functionCall (...);`

    这会声明 `variable1` 等变量，并用函数返回的值对它们进行初始化。

5. 在撰写本文时，在未来的某个升级之前，**告诉编译器你确实想使用 C++17 标准**。请参阅 `constexpr` 部分中的注释。

```cpp
//计算二次方程求根公式的程序
// (使用结构化绑定和元组)
//      -- 摘自《C++ for Lazy Programmers》
#include <iostream>
#include <cmath>    //用于 sqrt
#include <tuple>    //步骤 #1: #include <tuple>
#include <cassert>
using namespace std;
//如果 auto 要在 main 中生效，我们需要
// 函数体 *在此处*。否则 main 无法
// 知道要返回的类型是什么
//#2: 返回 auto
auto quadraticFormula(double a, double b, double c)
{
    int numroots = 0;
    double root1 = 0.0;
    double root2 = 0.0;
    double underTheRadical = b * b - 4 * a*c;
    if (underTheRadical >= 0) //如果需要对负数开平方，
    // 则无解。否则...
    {
        root1 = (-b + sqrt(underTheRadical)) / (2 * a);
        root2 = (-b - sqrt(underTheRadical)) / (2 * a);
        if (root1 == root2) numroots = 1; else numroots = 2;
    }
    //#3: 返回一个元组
    return std::make_tuple(numroots, root1, root2);
}
int main ()
{
    //获取用户输入
    cout >> a >> b >> c;
    //获取结果
    //#4: 将结果存储在 auto[...] 中
    auto[howMany, r1, r2] = quadraticFormula(a, b, c);
    //打印结果
    switch (howMany)
    {
    case 0: cout << "无解。\n";                     break;
    case 1: cout << "解为 "   <<r1<<endl;          break;
    case 2: cout << "解为 " <<r1<<' '<<r2<<endl; break;
    default:cout << "不可能有 "    <<howMany<<" 个解！\n";
    }
    return 0;
}
```

**示例 26-7**
使用结构化绑定通过返回语句获取多个值。

这项新能力，加上我们之前学到的知识，引出了第 8 章中关于此主题的黄金法则的更新版本。

## 函数参数与 `return` 的黄金法则（版本 2）

* 如果函数提供一个值
    * 如果值很小，直接返回。对于多个值，返回一个元组。
    * 否则，通过 `&` 传递。

* 如果函数接收一个变量并修改它，通过 `&` 传递。

* 如果函数接收它但不修改它，
    * 如果它是一个对象，作为 `const TheClass&` 对象传递。
    * 否则按值传递（不带 `&`）。

* 如果是移动构造函数或移动 `=`，通过 `&&` 传递。

    ……数组作为参数传递时，根据内容是否会被修改来决定是否带 `const`。

你也可以在其他地方使用元组，有点像 `pair`，只是元素数量可以不同。要访问其中的部分，无论是修改还是使用它们，请使用 `std::get<>()`：将你想要访问的元素索引放在 `<>` 中，将元组放在 `()` 中：`std::tuple<int, double, double> myTuple`
`= std::make_tuple(0, 2.0, 3.0);` `assert(`**`std::get<0>(myTuple)`**`== 0); //检查第 0 个值` **`std::get<0>(myTuple)`** `= 1; //设置第 0 个值`

如果它能节省你的时间，那也不错。但它远不及 `auto [...] =` 这种用法酷。

## 练习

1. 编写一个函数 `sortedTriple`，它接收一个包含三个元素的元组，将它们排序，并返回新的版本。让 `main` 使用 `auto [...]` 来存储这些值。

2. 编写一个函数，给定一个 `vector`，返回其最大值、最小值、平均值和标准差，全部放在一个元组中。标准差有时定义为 ![$$ \sqrt{\varSigma {\left(x- average\ x\right)}²/N} $$](img/477913_1_En_26_Chapter_TeX_IEq1.png)。

    现在编写一个对 `list` 执行相同操作的函数。泛型编程，没错。让 `main` 在每种情况下都使用 `auto [...]` 来存储这些值。

# 智能指针

C++ 近期更新的一个动机是阻止指针错误破坏我们的代码。祝你好运！但确实有所改进。
````

### `unique_ptr`

核心工具是 `std::unique_ptr`。它维护一个指针，允许你使用它，并在其离开作用域时自动删除它。没错，你确实可以破坏它，但你必须刻意为之。它通常通过 `make_unique` 初始化，该函数接受一个参数来初始化你想要指针指向的基础类型变量，或者接受你想要创建的对象的构造函数参数：

```cpp
#include
...
std::unique_ptr    p1 = std::make_unique(27);
// 新建 int 指针，值为 27
std::unique_ptr pDate = std::make_unique(1, 1, 2000);
// 将 Date 构造函数的参数传入
//   make_unique 会处理后续事宜
```

或者，它接受你想要创建的数组大小：

```cpp
std::unique_ptr myChars = std::make_unique(100);
```

之后，像平常使用指针一样使用它：

```cpp
*p1 = 2; cout print(cout);
```

你可以通过 `get()` 获取内部的指针：

```cpp
strcpy (myChars.get(), "totally unique");
```

无需记住清理工作；它会自行删除。而且不会混淆由谁执行删除，因为 `unique_ptr` 不共享内存（因此得名“unique”）。

你*可以*让它立即删除：

```cpp
p1.reset(); // 内存被删除，p1 现在认为自己是 nullptr
```

并且可能将其重置为你想要的其它内容：

```cpp
p1.reset (new int); // 接管新的 int 的所有权 --
//  负责稍后删除它
```

为什么要这么做？

*   **防止错误**：这样你就不会忘记初始化或删除，也不会忘记并使用了已被删除的指针——它会自动设置为 `nullptr`，所以你无法使用。

*   **异常安全**：当你离开一个函数时，它会调用所有局部变量的析构函数。原始指针——我们一直在用的那种——没有析构函数，因此它们的内存不会被回收，但 `unique_ptr` 会在其析构函数中回收它们的内存。所以，如果你抛出异常，使用 `unique_ptr` 可以防止内存泄漏。

我代码中的大多数指针都在类的私有部分，因此，虽然我可能无法做到异常安全，但我认为除此之外它们相当安全。但让我们看看 `unique_ptr` 是否能为我们省去一些麻烦。

我将从示例 21-7 中的奥运标志程序开始。它包含一个 `vector`，里面装的不是 `Shape` 对象，而是指向 `Shape` 的指针，并且必须如此，因为它们实际上是指向 `Shape` 子类的指针。示例 26-8 展示了 `main` 的新版本。

```cpp
// 显示并移动奥运标志的程序
// 它使用了 Circle 和 Shape 的子类 Text
//      -- 摘自《C++ for Lazy Programmers》
#include
#include  //用于 unique_ptr
#include "circle.h"
#include "text.h"
int main (int argc, char** argv)
{
    SSDL_SetWindowSize (500, 300); // 缩小窗口
    // 创建奥运标志
    std::vector> olympicSymbol;
    enum {RADIUS = 50};
    olympicSymbol.push_back
        (std::make_unique( 50,  50, RADIUS));
    olympicSymbol.push_back
        (std::make_unique(150,  50, RADIUS));
    olympicSymbol.push_back
        (std::make_unique(250,  50, RADIUS));
    olympicSymbol.push_back
        (std::make_unique(100, 100, RADIUS));
    olympicSymbol.push_back
        (std::make_unique(200, 100, RADIUS));
    // 加上一个标签
    olympicSymbol.push_back
        (std::make_unique(150,150,"Games of the Olympiad"));
    // 给这些圆形（以及标签）上色
    SSDL_Color olympicColors[] = { BLUE,
        SSDL_CreateColor (0, 255, 255) /*黄色*/,
        BLACK, GREEN, RED, BLACK };
    for (unsigned int i = 0; i < olympicSymbol.size(); ++i)
        olympicSymbol[i]->setColor (olympicColors [i]);
    // 执行游戏循环
    while (SSDL_IsNextFrame ())
    {
        SSDL_DefaultEventHandler ();
        SSDL_RenderClear (WHITE);   // 清屏
        // 绘制所有形状
        for (const auto& i : olympicSymbol) i->draw ();
        // 基于范围的 for 循环万岁！
        // 移动所有形状
        for (const auto& i : olympicSymbol) i->moveBy (1, 1);
    }
    // 不再需要：
    //for (auto i : olympicSymbol) delete i;
    return 0;
}
// 示例 26-8
// 来自示例 21-7 的奥运标志程序，现在使用了 unique_ptr
```

对于节省的工作量，我并没有感到特别兴奋，但我猜这总比犯下前面提到的各种错误要好。

让我们看看它在类内部的表现。`Shape` 有一个 `char` 指针 `description_`。在实际开发中，我会直接使用 `string`，但这应该有助于我们理解，当一个类必须拥有指针时（实际上，`string` 类也必须如此），`unique_ptr` 能为我们做什么。示例 26-9 和 26-10 展示了 `Shape` 的新版本。

```cpp
// Shape 类，用于 SSDL 库
//  -- 摘自《C++ for Lazy Programmers》
#include "shape.h"
// 构造函数
Shape::Shape(int x, int y, const char* text)
    : description_(copy(text))
{
    location_.x_ = x; location_.y_ = y;
}
Shape::Shape (const Shape& s) :
    location_ (s.location()),
    color_    (s.color   ()),
    description_(copy(s.description_.get()))
{
}
// 我不再需要编写移动构造函数
// ...或移动赋值运算符
// operator=
const Shape& Shape::operator= (const Shape& s)
{
    location_ = s.location();
    color_    = s.color   ();
    description_.reset (copy (s.description_.get()));
    return *this;
}
// copy，由 = 和拷贝构造函数使用
char* Shape::copy (const char* text)
{
    char* result = new char [strlen (text) + 1];
    strcpy (result, text);
    return result;
}
// 示例 26-10
// 来自示例 21-1 的 Shape 类，现在使用了 unique_ptr（.cpp 文件）
```

```cpp
// Shape 类，用于 SSDL 库
//      -- 摘自《C++ for Lazy Programmers》
#ifndef SHAPE_H
#define SHAPE_H
#include  //用于 unique_ptr
#include "SSDL.h"
struct Point2D  //如果这是一个功能完整的类，生活会更容易
{               //  包含运算符 +、= 等……但这
    int x_, y_; //  留作练习。
};
class Shape
{
public:
    Shape(int x = 0, int y = 0, const char* text = "");
    Shape(const Shape& other);
    Shape(Shape&&) = default;
    virtual ~Shape() {} // 无需删除 contents_ —— 已处理！
    const Shape& operator= (const Shape& s);
    Shape& operator= (Shape&&) = default;
    ...
    const char*     description() const { return description_.get(); }
    ...
private:
    Point2D    location_;
    SSDL_Color color_;
    std::unique_ptr<char[]> description_;
    char* copy(const char*); // 用于复制描述
                             // 为了更清晰地使用新的 description_ 而对原始代码进行了修改，
                             // 但这并非真正的新内容
};
#endif
// 示例 26-9
// 来自示例 21-1 的 Shape 类，现在使用了 unique_ptr（.h 文件）
```

我发现的主要优点是：

*   无需在析构函数中编写任何代码——`description_` 知道如何删除自身。我也不需要在 `operator=` 或拷贝构造函数中处理内存删除。

*   我现在可以对移动函数使用默认实现。`location_` 和 `color_` 使用它们的拷贝构造函数（`location_` 的拷贝构造函数是默认的，但如果成员只是 `int`，这没问题）；`description_` 知道如何通过移动来复制自身。不编写移动构造函数和移动 `=` 为我节省了大约八行代码。

### `shared_ptr`

`unique_ptr` 独占其内存所有权，其他任何对象都不应修改或释放它。

`shared_ptr` 允许其他 `shared_ptr` 共享同一块内存。它会记录有多少个 `shared_ptr` 正在使用该内存（即“引用计数”），只有当计数归零时，该内存才会被释放。

一个可能的使用场景：我有一个从文件加载的 3D 模型。这类数据通常很大。如果我有 20 个同类型的怪物，我可不想复制 20 份所有的图形数据！

因此，我将图形数据放在一个 `GraphicsData` 类型的对象中，并为每个怪物实例创建一个 `Instance3D` 对象。让它们共享同一个 `GraphicsData`。

```cpp
class GraphicsData
{
...
private:
... 大量图形信息...
};
class Instance3D
{
...
Point3D location_;
shared_ptr _modelInfo;
};
```

我可不想所有怪物被消灭后，模型图形数据也随之删除，然后进入下一关时又得重新加载。我可能会在 `main ()` 中保留一份副本以持久化数据。

`shared_ptr` 的引用计数有时会遇到一个问题：A 引用 B，B 又引用 A（或更长的循环链），导致引用计数永远不会归零，内存也永远不会被释放。`weak_ptr` 是解决该问题的一种方式，此处不再深入讨论。

### 防错指南

我发现智能指针的主要问题是忘记使用 `get()`：`strcpy(myChars, "totally unique"); // 应该是 myChars.get()`

### 练习题

1.  重写 `String` 类（使用第 18 章的版本，使其具备移动拷贝和移动赋值 `=`），改用 `unique_ptr`。

## 位操作：`&`、`|`、`~`、`<<`、`>>`

许多库（例如 SDL 及其辅助库）要求你通过独立的位来设置某些功能，并以同样的方式报告功能状态。下面我们来看看如何操作。

要启动 SDL_Image 库，你需要调用 `IMG_Init`，它接受一个 `int` 类型的参数，用于告知库需要支持哪些图像格式。具体如何实现？`SDL_Image.h` 提供了**标志位**（具有特定含义的位）：`IMG_INIT_JPG` 是 1，`IMG_INIT_PNG` 是 2，`IMG_INIT_TIF` 是 4，以此类推。我们需要将它们逐位组合到那个 `int` 中（此处无双关之意）。

![../images/477913_1_En_26_Chapter/477913_1_En_26_Fig4_HTML.png](img/477913_1_En_26_Fig4_HTML.png)

图 26-4

传递给 `IMG_Init` 的 `int` 的布局方式：从右向左读取，分别是位 1、位 2、位 4 等。此示例设置为支持 jpg 和 tiff 格式（位 1 和位 4）

一串位（图 26-4）可以被视为一个数字（以二进制存储，通常以十进制打印）、一个字符、图像数据……或者，像本例这样，仅仅是一串位。

我们有一些运算符——**位运算符**——可以帮助我们操作这些位：

![../images/477913_1_En_26_Chapter/477913_1_En_26_Fig5_HTML.png](img/477913_1_En_26_Fig5_HTML.png)

图 26-5

位运算

*   **按位或**，如 `x | y`。`x | y` 中的每一位，如果在 x *或* y 中为 1，则结果为 1（图 26-5 (a)）。
*   **按位与**，如 `x & y`。`x & y` 中的每一位，只有在 x *且* y 中均为 1 时，结果才为 1（图 26-5 (b)）。
*   **按位取反**，如 `~x`。所有位被翻转或取反（图 26-5 (c)）。
*   我们还可以使用移位运算符 `<<` 和 `>>` 将位向左或向右移动（它们现在身兼二职：既用于流 I/O，也用于位操作）。`x << 2` 表示将 `x` 中的所有位向左移动两位（图 26-5 (d)）。

现在我们可以了解如何构造传递给 `IMG_Init` 的 `int` 了。`flags = IMG_INIT_JPG | IMG_INIT_TIF` 会得到：
```
IMG_INIT_JPG: 000000001
IMG_INIT_TIF: 000000100
flags: 000000101
```
然后我们像这样传递它：`IMG_Init (flags);`。

为了进一步演示，我准备了一个超简化烤箱的例子（示例 26-11 和 26-12）。你可以设置它进行烘烤和/或炙烤（各占 1 位）。我想更精细地控制顶部的两个炉头，因此让最右边的 2 位控制右炉头；其左侧的 2 位控制左炉头。它们可以取的值是：00 表示关闭，01 表示低火，10 表示中火，11 表示高火。

我还设置了一个“火灾”条件：如果两个炉头都处于高火，并且烤箱同时设置为烘烤*和*炙烤。

```
// 使用标志位控制超简化演示烤箱 (SSDO) 的程序
//      -- 摘自《C++ for Lazy Programmers》
#include 
#include 

class SSDO  // 超简化演示烤箱
{
public:
    enum FLAGS
    {
        RIGHT = 0b00000011,  // 这是在 C++ 中编写二进制数的方法：
        LEFT  = 0b00001100,  //   以 0b 或 0B 开头
        BAKE  = 0b00010000,
        BROIL = 0b00100000
        // 最高两位未使用
    };
    enum Condition
    {
        OFF = 0b00,
        LO  = 0b01,
        MD  = 0b10,
        HI  = 0b11,
    };
    enum
    {
        RIGHT_BURNER_OFFSET= 0, // 从标志位的最右端开始
        LEFT_BURNER_OFFSET = 2, // 从左边 2 位开始
        FIRE = 0b00111111
    };
```

要开启烘烤或炙烤功能，我对成员变量 `flags_` 使用按位或运算符 `|`（见图 26-6 (a)）：`flags_ = flags_ | BAKE;`。

![../images/477913_1_En_26_Chapter/477913_1_En_26_Fig6_HTML.png](img/477913_1_En_26_Fig6_HTML.png)

图 26-6

在超简化烤箱中开启和关闭 `BAKE` 位

要关闭它，我需要保持所有其他位不变，只将该位设为 0。可以这样做：获取一个除了 `BAKE` 位之外全为 1 的数字，然后与 `flags_` 进行“与”操作（图 26-6 (b)）：`flags_ = flags_ & ~BAKE;`。

设置炉头则更棘手，因为它不止 1 个位。我仍然需要 `&` 和 `~`，但需要将那个 `Condition`（`OFF`、`LO`、`MD` 或 `HI`）移位到指定炉头的正确位置。

例如，要将左炉头设为 `HI`，我像处理 `BAKE` 那样，先用 `~` 和 `&` 清除左炉头的位（图 26-7 (a)）。然后取 `HI`（即 `0b11`），用 `<<` 将其左移 2 位得到 `0b1100`。最后用按位或将它们组合起来。

![../images/477913_1_En_26_Chapter/477913_1_En_26_Fig7_HTML.png](img/477913_1_En_26_Fig7_HTML.png)

图 26-7

(a) 打开 `LEFT` 炉头；(b) 检查 `FIRE` 状态

我通过判断 `(flags() & FIRE) == FIRE` 来确定烤箱是否着火——即所有功能都开启且炉头处于高档。如果我只写 `flags()==FIRE` 可能不奏效，因为我不知道那两个未使用的最高位是什么（图 26-7 (b)）。这就是防御性编程。

```
// 我们仍在类 SSDO 的 public 部分...
// 构造函数和赋值运算符
SSDO()            { flags_ = '\0';    }
SSDO(const SSDO&)                   = delete;
const SSDO& operator= (const SSDO&) = delete;

// 控制函数
void    setBake() { flags_ |= BAKE;   }
void  clearBake() { flags_ &= ~BAKE;  }
void   setBroil() { flags_ |= BROIL;  }
void clearBroil() { flags_ &= ~BROIL; }
void    setRightBurner(Condition c)
{
    flags_ &= ~RIGHT;
    flags_ |=
        static_cast(c  (c<< LEFT_BURNER_OFFSET);
}
void clearRightBurner()            { setRightBurner(OFF); }
void clearLeftBurner ()            { setLeftBurner (OFF); }

// 访问函数
unsigned char flags  () const      { return flags_;       }
bool isSelfCleaning  () const
{
    return (flags() & BAKE) && (flags() & BROIL);
}
bool isFireHazard    () const  // 全部开启且处于高档！
{
    return  (flags() & FIRE) == FIRE;
}

private:
    unsigned char flags_; // 我只有几个位；
                          // 不需要整个 int
};

using namespace std;

int main ()
{
    SSDO myOven;

    // 完全打开烤箱；现在处于自清洁模式
    myOven.setBake();
    myOven.setBroil();
    assert(myOven.isSelfCleaning());
    assert(myOven.flags() == 0b00110000);

    // 操作右炉头，检查结果...
    myOven.setRightBurner   (SSDO::LO);
    myOven.clearRightBurner ();
    assert ((myOven.flags() & SSDO::RIGHT) == 0); // 需要括号！

    // 我可能不应该这样做...
    myOven.setRightBurner   (SSDO::HI);
    myOven.setLeftBurner    (SSDO::HI);

    if (myOven.isFireHazard())
        cout << "切断电源，呼叫消防队！\n";

    return 0;
}
```

在最后一个 `assert` 中，我需要在 `==` 之前加上括号。如果不加，表达式会被解析为 `myOven.flags() & (SSDO::RIGHT == 0)`，这就会变得很奇怪。

现在，我们应该能够设置标志，向使用它们的库发送信息，并从中获取信息；或者在我们自己的库中使用它们。

### 防错指南

*   **位运算表达式结果错误，但看不出原因。** 也许你把 `&` 误用为 `&&`，或者把 `|` 误用为 `||`。我确实犯过这种错误。或者（如前所述）你可能需要添加一些括号。

### 练习题

1.  编写一个函数，通过检查数字的某一位来判断它是奇数还是偶数。
2.  编写一个函数，通过检查数字的各位来以二进制形式打印该数字。你可能需要用到 `sizeof`。
3.  编写一个函数，使用 `>>`（而非 `/`）来计算 `int` 的以 2 为底的对数。
4.  编写一个函数，判断数字中的一段位序列是否对称（例如 11000011 是对称的，但 11010011 不是）。

脚注 1   2   3   4   5