# 13. 标准输入/输出与文件操作

我们之前玩得太开心了。现在该认真起来了。

或者，也许是时候学习如何在你*没有*使用图形和游戏库的情况下进行编程了。原因之一是，你通常并不会用到它们。另一个原因是，即使你用了，你可能也需要访问文件（例如，加载游戏关卡），而在 C++ 中，我们处理文件的方式与处理常规用户交互非常相似。

## 标准 I/O 程序

示例 13-1 是一个使用标准 I/O 的程序。它看起来可能很眼熟。

```
//Hello, world! 程序，来自《C++ for Lazy Programmers》
//      -- 摘自《C++ for Lazy Programmers》
//它在屏幕上打印 "Hello, world!"。
//  真是了不起的成就，对吧？
#include <iostream>
using namespace std;
int main ( )
{
cout << "Hello, world!" << endl;
return 0;
}
示例 13-1
使用 C++ 标准 I/O 的 “Hello, world!”
```

以下是它与 SSDL 版 Hello, World! 的不同之处，我们从底部开始，逆向说明：

*   是时候坦白了：`ssin` 和 `sout` 是编译器内置的 `cin`（读作“C-in”）和 `cout`（读作“C-out”）的廉价仿制品。`cin` 和 `cout` 无法在 SDL 窗口中使用，所以我们需要一个替代品。`cin` 和 `cout` 与 `ssin` 和 `sout` 类似，但 (a) 你不能设置光标位置——你只能向下滚动屏幕，并且 (b) 你不能设置字体。

*   为了与 SDL 兼容，我们之前需要 `main` 函数带有参数（`int argc, char** argv`）；现在这些参数可以省略了。

*   `using namespace std;`：`cout` 属于“标准”命名空间，你必须告诉编译器使用它，否则编译器会抱怨它不知道 `cout` 是什么。

*   我们不再包含 `"SSDL.h"`，而是加载 `<iostream>`，它和 `<cmath>`、`<cstdlib>` 一样，是编译器自带的。它定义了 `cin`、`cout`、`endl`（作用类似于 `'\n'`）以及其他内容。

### 在 Microsoft Visual Studio 中编译

最简单的方法是复制仓库 `newWork` 文件夹中的 `basicStandardProject` 并使用它。但我还是会描述如何自己创建一个标准项目。

在 Visual Studio 2017 及更早版本中，选择 文件 ➤ 新建 ➤ 项目。你应该会看到类似图 13-1 的内容。在左侧，转到 Visual C++ 或 Visual C++ ➤ 其他，然后选择“空项目”。

![../images/477913_1_En_13_Chapter/477913_1_En_13_Fig1_HTML.jpg](img/477913_1_En_13_Fig1_HTML.jpg)

图 13-1 在 Microsoft Visual Studio 2017 中创建空项目

在 2019 版本中，选择“创建新项目”，然后从显示的列表中选择“空项目”。

按你的喜好命名和定位项目；点击“确定”或“创建”。

这个项目确实*是*空的（图 13-2），我们需要 `main` 函数。右键单击“源文件”并“添加新项”。将其创建为一个适当名称的 C++ 文件（`.cpp`）（图 13-3）；我喜欢用 `main.cpp`。

![../images/477913_1_En_13_Chapter/477913_1_En_13_Fig3_HTML.jpg](img/477913_1_En_13_Fig3_HTML.jpg)

图 13-3 添加新项（续）

![../images/477913_1_En_13_Chapter/477913_1_En_13_Fig2_HTML.jpg](img/477913_1_En_13_Fig2_HTML.jpg)

图 13-2 添加新项

在 2017 及更早版本中，确保在项目属性中将“子系统”设置为“控制台”（图 13-4）。我们稍后会解释原因。

![../images/477913_1_En_13_Chapter/477913_1_En_13_Fig4_HTML.jpg](img/477913_1_En_13_Fig4_HTML.jpg)

图 13-4 将子系统设置为控制台

现在你已经准备好输入程序了——但还不能马上运行。请继续阅读。

#### 防错指南

以下是你在使用 Microsoft Visual Studio 转向标准 I/O 时可能遇到的一些新问题。**程序在你看到任何输出之前就关闭了。** 解决方案：

*   在 工具 ➤ 选项 ➤ 调试 下，取消选中 **调试停止时自动关闭控制台**。此设置将应用于此编译器中的所有控制台项目，直到你更改它。

    使用我的 `basicStandardProject` 创建的程序都是控制台程序。如果你自己创建了空项目，可以通过以下方式将其设为控制台项目：项目 ➤ 属性；将 配置属性 ➤ 链接器 ➤ 系统 ➤ 子系统 设置为“控制台”（图 13-4）。如果此方法失效，可能是 Visual Studio 仍在运行该程序或其他程序的先前副本。它似乎会自动关闭除第一个之外的所有控制台窗口。关闭所有其他控制台窗口并启动一个新窗口；或者尝试重启 Visual Studio。

*   或者，在 `return` 语句之前添加以下行：

    ```
    system ("pause"); //让程序等待用户操作
    ```

*   **你发现项目中存在 `pch.h` 和 `pch.cpp`。怎么回事？** 你一定是创建了一个“Windows 控制台应用程序”。你可以忽略这些文件。

*   **编译器找不到预编译头。** 预编译头是一种在头文件非常长时减少编译时间的方法。我认为目前我们不需要它们。要禁用它，请转到 项目 ➤ 属性，然后将 C/C++ ➤ 预编译头 ➤ 预编译头 设置为——请稍等——不使用预编译头。或者创建一个新的空项目。

*   **找不到 `_WinMain@16`。** 我认为你创建了一个“Windows 桌面应用程序”项目，而不是空项目，因为你在图 13-1 所示的对话框中点错了。重新创建项目，确保它是一个空项目。

### 使用 g++ 编译

```
g++ -g main.cpp -o myProgram
```

就是这样。`-g` 表示“支持使用 `gdb` 或 `ddd` 进行调试”；`-o` 表示“将可执行文件命名为 `myProgram`”。你可以省略 `-o` 选项，可执行文件将被命名为 `a.out` 或 `a.exe`。

或者，如果你愿意，可以复制仓库 `newWork` 文件夹中的 `basicStandardProject`，然后输入 `make`；我们反正会在第 16 章这样做。它会把可执行文件命名为 `a.out`。

要运行程序，请输入 `./myProgram`（Unix）或 `myProgram`（MinGW）。

要进行调试，请使用 `ddd myProgram &`（Unix）或 `gdb myProgram`（Unix 和 MinGW）。在 MinGW 中，我们之前使用 `break SDL_main`；由于现在没有 `SDL_main`，请改用 `break main`。

### 额外说明

为什么在 Unix 中要在程序名前加上 `./`？

当你输入一个命令时，Unix 会搜索其目录列表（称为 `PATH`），以查找你输入的命令。如果你的当前目录（在 Unix 中表示为 `.`，即一个点）不在 `PATH` 中，它就找不到它。因此，如果你输入 `a.out` 来运行程序，它将无法找到。

我不喜欢这样，所以让我们把 `.`（“点”）添加到 `PATH` 中。

假设它是第一个被检查的目录。那么，如果坏人能够将一个恶意程序放入你的目录，并将其命名为一个常见命令，比如 `ls`，他就能诱使你做出可怕的事情：你输入 `ls`，它却删除了操作系统或其他东西：

```
cp myEvilProgram innocentUsersFolder
mv innocentUsersFolder/myEvilProgram innocentUsersFolder/ls
#现在等待无辜用户输入 ls
```

好吧，那我们把它设为*最后一个*被检查的目录。现在，如果你输入 `ls`，Unix 会在 `/bin`（或其他地方）查找，找到正确的 `ls` 并运行它。

但是，如果坏人猜到了人们会犯的拼写错误，并将他的恶意程序命名为 `sl`，而你的手指恰好打错了……那你就中招了。

我不知道最后一种情况的可能性有多大，但如果你担心的话，这是一个将 `.` 从路径中移除的理由。

#### 防错指南

*   **调试器提示未找到调试符号。** 在 `ddd` 中，它还会显示一个空白窗口。请使用 `-g` 选项重新编译，或使用我的 `Makefile`。

### 练习题

1.  编写一个程序，打印“99 瓶啤酒在墙上”的全部 99 段歌词。如果你错过了这个文化瑰宝，它的歌词是这样的：

    ```
    99 瓶啤酒在墙上
    99 瓶啤酒；
    拿下一瓶，传一圈，
    98 瓶啤酒在墙上！
    ```

    最后一段歌词是最后一瓶被拿下的那一句。

    确保你的程序打印整洁，并处理只有 1 瓶啤酒的特殊情况（不是“1 瓶啤酒们”）。

## 文件 I/O（可选）

### 将 `cin` 和 `cout` 视为文件

从某种意义上说，我们已经在使用文件了——至少，C++ 认为有两样东西是文件：`cin` 和 `cout`。

`cin` 是一个输入文件。它恰好是一个从键盘获取信息的输入文件。`cout` 是一个输出文件：也就是你的电脑屏幕。这是对定义的一种延伸吗？也许吧——但本节中，我将把 `cin` 和 `cout` 当作*实际*文件来使用。

#### 在 Windows 中获取命令提示符

为此，我们需要一个命令提示符。在 Windows 中有很多方法可以打开它，具体取决于版本。有些方法是：按 [Windows 键]-R，输入 `cmd`；在开始菜单中，输入 `cmd`；或者在任务管理器中，选择“文件 ➤ 运行新任务”，输入 `cmd`。

现在你需要将其切换到正确的文件夹。

偷懒的方法：在 Windows 中进入你的程序文件夹，点击标题栏中的文件夹图标，然后复制它显示的路径（图 13-5）。

![../images/477913_1_En_13_Chapter/477913_1_En_13_Fig5_HTML.jpg](img/477913_1_En_13_Fig5_HTML.jpg)

图 13-5 获取文件夹路径

你在 `cmd` 窗口提示符中看到的驱动器与你刚刚复制的地址中的驱动器相同吗？如果不同，请输入新的驱动器，通常是 `C:`。无论哪种情况，输入 `cd`，一个空格，然后粘贴（Ctrl-V）地址。按回车键。图 13-6 显示了这些命令。

![../images/477913_1_En_13_Chapter/477913_1_En_13_Fig6_HTML.jpg](img/477913_1_En_13_Fig6_HTML.jpg)

图 13-6 在 `cmd` 中切换到项目目录

Visual Studio 会将你的可执行文件 `<你的项目>.exe` 放在一个文件夹中，通常是 `Debug`。将其复制到与 `.vcxproj` 相同的文件夹中，这样它就能找到你放在那里的任何文件。

#### 在命令提示符下重定向 I/O

要让你的程序从 `in.txt` 获取输入，而不是键盘，请输入：

```
myProgram < in.txt // < 表示从文件到程序；这样理解没问题
```

要让它也将输出发送到 `out.txt`，而不是屏幕，请输入：

```
myProgram > out.txt
```

尝试将 Hello 程序的输出发送到一个文件，看看你会得到什么。

#### `while (cin)`

我听说英文字母中出现频率最高的字母是，从超级频繁的 E 开始，依次是 ETAOINSHRDLU。让我们通过给程序提供一些大型文本（也许来自 gutenberg.org）并统计频率来验证一下。

```
为字母创建一个频率数组，所有初始值为 0
当还有字符时
    读取一个字符 // 我们不会提示用户；所有输入都来自文件
    如果是 'A' 或 'a'，则 'A' 的频率加 1
    否则如果是 'B' 或 'b'，则 'B' 的频率加 1
    否则 ...
打印所有频率
```

我知道如何创建数组、给 `int` 加 1 以及读取字符。但我怎么知道还有字符呢？

`while (cin) ...` 可以做到。如果你把 `cin` 放在一个期望 `bool` 值的地方，它会被评估为类似“如果 `cin` 没有出现任何问题”的意思。`cin` 通常出现的问题是到达输入文件的末尾。示例 13-2 展示了完整的程序。

```
// 获取字母频率的程序
//      -- 来自《C++ for Lazy Programmers》
#include <iostream>
using namespace std;
int main ()
{
    // 为字母创建一个频率数组，所有初始值为 0
    enum { LETTERS_IN_ALPHABET = 26 };
    int frequenciesOfLetters[LETTERS_IN_ALPHABET] = {}; // 全部为 0

    // 读取字母
    while (cin)              // 当还有字母时
    {
        char ch; cin >> ch;  // 读取一个
        ch = toupper(ch);    // 将其大写
        if (cin)             // cin 仍然没有问题，对吧？
            if (isalpha(ch)) //  并且这是一个字母字符？
                ++frequenciesOfLetters[ch - 'A'];
                // A 放入槽 0，B 放入槽 1...
    }

    // 打印所有频率
    cout << "频率如下：\n";
    cout << "字母\t 频率\n";
    for (char ch = 'A'; ch <= 'Z'; ++ch) // 对于每个字母 A 到 Z...
        cout << ch << '\t' << frequenciesOfLetters[ch - 'A'] << '\n';
    return 0;
}
示例 13-2 统计文本文件中字母的频率
```

尝试使用 `etaoinShrdlu < in.txt > out.txt` 运行，你会得到一个类似下面的 `out.txt` 文件：

```
频率如下：
字母    频率
A      11
B      3
C      3
D      6
E      20
...
```

如果字母来自文件，`while (cin)` 会在到达文件末尾时失败。但实际的键盘输入没有文件末尾。你可以通过按 Ctrl-Z 然后回车（Windows）或 Ctrl-D（Unix）来模拟。*它必须是该行的第一个字符，否则可能不起作用。*

#### 读取字符，包括空白字符

新任务：读取一个文件，每个字符，并将所有内容大写。

这段代码看起来应该可以工作，但实际上不行：

```
while (cin)               // 对于文件中的每个字符
{
    char ch;  cin >> ch;  // 读取字符
    ch = toupper (ch);    // 大写
    if (cin) cout << ch;  // cin 仍然正常？那就打印
}
```

对于这个输入：

```
Twinkle, twinkle, little bat!
How I wonder what you're at!
```

我们得到这个输出：

```
TWINKLE,TWINKLE,LITTLEBAT!HOWIWONDERWHATYOU'REAT!
```

`cin >>` 会跳过空白字符。这对于用户交互和 ETAOIN SHRDLU 程序来说没问题，但这里我们需要空白字符。

解决方案：`ch = cin.get();`。`cin.get()` 返回下一个字符，即使它是空格、制表符 `(\t)` 或换行符 `(\n)`。

示例 13-3 读取一个文件并生成一个全大写的版本。

```
// 生成文件全大写版本的程序
//      -- 来自《C++ for Lazy Programmers》
#include <iostream>
#include <cctype>          // 用于 toupper
using namespace std;
int main ()
{
    while (cin)               // 对于文件中的每个字符
    {
        char ch = cin.get();    // 读取字符
        ch = toupper (ch);    // 大写
        if (cin) cout << ch;  // cin 仍然正常？那就打印
    }
    return 0;
}
示例 13-3 逐字符大写文件。
```

## 防错指南

*   你告诉它在文件末尾停止，但它却继续运行。

    ```
    /////////// 计算平均值 -- 有 bug 的版本 //////////////
    double total = 0.0;     // 初始化 total 和 howMany
    int  howMany = 0;
    while (cin)              // 当文件中还有数字时
    {
        int num; cin >> num; // 读取一个
        total += num;        // 保持累计总和
        ++howMany;
    }
    ```

    你的输入文件是：

    ```
    1 2
    ```

    而你的平均值是……1.6667。嗯？

    用调试器跟踪它。它读取 1，累加，增加 `howMany`。读取 2，累加，再次增加 `howMany`。用 `while (cin)` 测试文件末尾；它继续运行。

    但我们不是已经到文件末尾了吗？也许没有：可能还有另一个 `\n` 或空格之类的东西。

    所以程序继续运行。它读取下一个数字，但没有数字，所以它保持 `num` 为 2，再次累加（！），再次增加。错误就这样产生了。

    在尝试读取之前，它无法知道是否还会有下一个数字。所以解决方案是**在每次读取尝试后测试输入文件，以确保在读取过程中没有耗尽输入**：

    ```
    int num; cin >> num; // 读取一个
    if (cin)             // cin 仍然没有问题，对吧？
    {
        total += num;    // 保持累计总和
        ++howMany;
    }
    ```

请参阅此程序的完整（且正确）版本的源代码。

### 练习

在以下所有练习中，请使用标准 I/O：

1.  读取一个数字序列，并将其逆序打印。你事先不知道有多少个数字，但你知道不会超过，比如说，100 个。（这样你就可以声明一个足够大的数组。）

2.  统计一个文件中的字符数。

3.  ……不包括空白字符或标点符号。

### 使用文件名

一直重定向 I/O 太麻烦了。也许我有多个输入文件——它们不可能都是 `cin`。或者我只是想让程序记住文件名，而不需要我在命令提示符下输入。

假设我有一个游戏，里面有愤怒的机器人四处游荡，试图与我的玩家角色相撞。玩家从屏幕左侧开始，我的任务就是让它毫发无损地到达右侧。

如果我把机器人放在特定的位置，设计每个关卡都比上一个更难，游戏可能会更有趣。我们从第 1 关开始，放置三个机器人，也就是三个位置。

如果我是从 `cin` 获取这些信息（这太烦人了，但我们马上就会改变这一点），那么部分代码可能看起来像示例 13-4。

```
//一个（部分）关于杀人机器人的游戏
//  旨在演示文件 I/O 的使用
//加载 3 个点并打印报告
//      -- 摘自《C++ 懒人编程法》
#include 
using namespace std;
struct Point2D { int x_=0, y_=0; };
int main ()
{
//机器人位置数组
enum { MAX_ROBOTS = 3 };
Point2D robots[MAX_ROBOTS];
int whichRobot = 0;
//当有输入且数组未满时...
while (cin && whichRobot < MAX_ROBOTS)
{
int x, y;
cin >> x >> y;           //读取一对 x, y
if (cin)                 //如果获得了有效输入（未到文件尾）
{                        //存储读取的内容
robots[whichRobot] = {x, y};
++whichRobot;        //并记住又多了一个机器人
}
}
for (int i = 0; i < MAX_ROBOTS; ++i)
cout        << robots[i].x_ << ' '
<< robots[i].y_ << endl;
return 0;
}
示例 13-4
从 cin 读取多个点的代码
```

现在，让我们让程序自己去获取文件，而无需我使用 `>`。以下是使用命名输入文件必须执行的操作：

1.  `#include <fstream>`，其中包含我需要的定义。

2.  `ifstream inFile;`。这声明了我的输入文件。`ofstream` 用于输出文件。

3.  `inFile.open("level1.txt");`。打开文件会将其与文件名关联起来，并确保文件存在。

4.  验证文件是否成功打开且无错误。如果是输入文件，错误可能是文件不存在，或者不在你预期的文件夹中。如果是输出文件，可能是磁盘问题或文件为只读。验证方法如下：

    ```
    if (! inFile) // 处理错误
    ```

5.  在你想使用新文件的地方，将 `cin` 改为 `inFile`。如果是输出文件，则将 `cout` 改为 `outFile`。

6.  完成后，关闭文件：`inFile.close();`。这会告诉操作系统忘记 `inFile` 和 `“input.txt”` 之间的关联，从而让其他可能需要它的程序可以再次使用它。当然，当你的程序结束时，它引用的所有文件都会被关闭——但养成用完就收拾好你的玩具（我是说文件）的习惯是明智的。你妈妈会为你感到骄傲的。

示例 13-5 是该程序的更新版本。

```
//一个（部分）关于杀人机器人的游戏
//  旨在演示文件 I/O 的使用
//加载 3 个点并打印报告
//      -- 摘自《C++ 懒人编程法》
#include 
#include   //1. 包含 
using namespace std;
struct Point2D { int x_=0, y_=0; };
int main ()
{
//机器人位置数组
enum { MAX_ROBOTS = 3 };
Point2D robots[MAX_ROBOTS];
//2. 声明文件变量。
//3. 打开文件。
//这里有两种方法可以同时完成这两步；任选其一均可
ifstream inFile; inFile.open("level1.txt");
ofstream outFile ("saveGame1.txt");
//4. 验证文件是否成功打开且无错误
if (!inFile)
{
cout << "无法打开 level1.txt 进行读取。\n";
return 1; //退出程序
}
if (!outFile)
{
cout << "无法打开 saveGame1.txt 进行写入。\n";
return 1;
}
//5. 将 cin 改为 inFile，将 cout 改为 outFile
int whichRobot = 0;
while (inFile && whichRobot < MAX_ROBOTS)
{
int x, y;
inFile >> x >> y;       //读取一对 x, y
if (inFile)             //如果获得了有效输入（未到文件尾）
{                       //存储读取的内容
robots[whichRobot] = {x, y};
++whichRobot;       //并记住又多了一个机器人
}
}
for (int i = 0; i < MAX_ROBOTS; ++i)
outFile     << robots[i].x_ << ' '
<< robots[i].y_ << endl;
//6. 完成后，关闭文件
inFile.close(); outFile.close();
//仍然可以使用 cout 做其他事情
cout << "刚刚保存了 saveGame1.txt。\n";
return 0;
}
示例 13-5
读取输入文件并打印到输出文件的程序。
```

成功了：它将 `saveGame1.txt` 保存在与 `.vcxproj` 文件（Visual Studio）或可执行文件（其他情况）相同的文件夹中。

程序在启动时会擦除 `saveGame1.txt` 中的所有内容，并用新内容替换。

你可以在程序中拥有多个输入和输出文件。你也可以将文件传递给函数：

```
void readFile (ifstream& in,  double numbers[], int& howManyWeGot);
void writeFile(ofstream& out, double numbers[], int  howMany);
```

### 练习

1.  ……然后加载该文件并打印一个直方图：一个条形显示你得到 2 的次数，另一个显示得到 3 的次数，以此类推。在 SSDL 中执行此操作（使用 `basicSSDLProject`；可以继续使用文件变量；只是不要指望 `cin` 和 `cout` 能工作）；或者在屏幕上打印 X 来显示每个值出现的次数（图 13-7）。

    ![../images/477913_1_En_13_Chapter/477913_1_En_13_Fig7_HTML.png](img/477913_1_En_13_Fig7_HTML.png)

    图 13-7

    用 X 打印的直方图

2.  地球在变暖吗？

    本章示例代码中有一个 `temperature.txt`^(⁴³) 文件，其中包含给定年份的年份和估计的全球平均温度。（给出的温度是相对于 1910-2000 年估计平均温度的摄氏度）。

    那么我们能从中了解到什么呢？

    **每年的温度增加量**，即

    ![$$ \mathrm{m}=\frac{\mathrm{N}\sum xy-\sum \mathrm{x}\sum \mathrm{y}}{\mathrm{N}\sum {\mathrm{x}}²-{\left(\sum \mathrm{x}\right)}²} $$](img/477913_1_En_13_Chapter_TeX_Equa.png)

    x 是年份，y 是温度。Σ x，读作“x 的总和”，意思是“所有 x 的总和”。m 是最符合数据的直线 y = mx+b 的斜率。

    **年度温度与该直线的吻合程度。** 即

    ![$$ \mathrm{R}=\frac{\mathrm{N}\sum xy-\sum \mathrm{x}\sum \mathrm{y}}{\sqrt{\left[\mathrm{N}\sum {\mathrm{x}}²-{\left(\sum \mathrm{x}\right)}²\right]\left[\mathrm{N}\sum {\mathrm{y}}²-{\left(\sum \mathrm{y}\right)}²\right]}} $$](images/477913_1_En_13_Chapter/477913_1_En_13_Chapter_TeX_Equb.png)

    如果 R 为 –1 或 1，则相关性很强。如果 R 接近 0，则相关性非常弱。R 为负值表示温度随时间降低（但我们从 m 已经可以知道这一点）。

    编写一个程序，读取该文件并向用户提供每年的温度增加量和 R。你需要哪些函数？在给出答案之前，请充分测试它们以确保你信任它们。

    当然，相关性并不能证明因果关系。例如，喝咖啡的人滑雪更多（假设如此）。这是否意味着咖啡导致滑雪？也许是因为滑雪场提供免费咖啡。或者，喜欢玩乐的人更有可能既滑雪又喝咖啡。对于因果关系，我们需要更多（人类的）思考。

3.  制作你自己的密码图：一个字母方案，例如，A 代表 R，B 代表 D，依此类推。然后使用你的加密方案对一条消息进行编码。同时编写一个解密程序，并验证一切正常。

4.  编写一个程序来确定两个文件是否相同。

5.  编写并测试用于从 `Point2D` 文件读取和打印的函数。

6.  掷两个骰子 100 次，并将得到的和存储在一个文件中……

脚注 1   2