# 1. 开始入门

本书前半部分的大多数程序都使用 SDL 和 SSDL 库，^(⁴) 其理论依据是，观看彩色形状在屏幕上移动并互相射击比打印文本更有趣。别担心；当你完成学习后，你将能够编写使用和不使用这个库的程序——而且如果我能做主的话，你会在学习过程中享受到乐趣。让我们看看效果如何。

## 一个简单的程序

从小处着手是明智之举。出错的几率会更小。

因此，我们将从一个简单的程序开始，这个程序会在屏幕上输出“Hello, world!”。我们将逐行分析，看看里面有什么。（在下一节中，我们将编译并运行它。）

```
//Hello, world! 程序，用于《C++ 懒人编程》
//  在此处写上你的名字
//  然后写上日期
//该程序在屏幕上打印 "Hello, world!"。
//    真是了不起的成就，对吧？
#include "SSDL.h"
int main (int argc, char** argv)
{
sout << "Hello, world!  (Press any key to quit.)\n";
SSDL_WaitKey ();      //等待用户按下任意键
return 0;
}
示例 1-1
“Hello, world!” 是一个经典的入门程序，用于开启一门新语言的学习。（我想这大概是某种约定俗成的规矩。）
```

第一组行是注释。**注释**看起来像这样 – `//两个斜杠后面某行上的内容` – 它们的存在只是为了你，或者将来某个试图理解你程序的人。最好善待自己和你的维护者——帮助他们轻松了解程序的功能，而无需费力搜索和琢磨。

接下来是一个 `include` 文件。某些语言特性是内置于 C++ 编译器本身的，比如注释标记 `//` 和 `#include`。其他内容则位于库中；只有在需要时才会被加载。在这个例子中，我们需要知道如何使用 SSDL 库在屏幕上打印内容，因此我们加载了包含文件 `SSDL.h`。

接下来是主程序。`main ()` 很特殊：它告诉编译器，“这就是我们在程序中要做的事情；从这里开始。” 开头的 `int` 以及那个奇怪的序列 `int argc, char** argv` 我们将在第 26 章的“命令行参数”部分讲解。结尾的 `return 0;` 也是如此。目前，我们总是把这些东西放进去。如果不这样做，C++ 之神会用难以理解的错误信息来惩罚我们。

在这个例子中，`main ()` 只做了两件事。

首先，它使用 `sout` 对象（读作“S-out”）打印 `"Hello, world"`。

其次，它调用了 `SSDL_WaitKey ()`，该函数会等待你按下任意键后再结束程序。否则，程序会在你看到它的消息之前就关闭了。

我们返回 `0`，因为 `main ()` 必须返回一些东西，这主要是历史原因。实际上，我们几乎从不关心 `main` 返回了什么。

花括号 `{}` 告诉 `main ()` 从哪里开始执行操作，到哪里结束：你希望计算机在运行程序时执行的任何操作都放在花括号之间。

编译器对你输入的内容非常挑剔。漏掉一个 `;`，程序就无法编译。改变某个单词的大小写，C++ 就无法识别它。

如果你好奇这个程序在没有 SSDL 的情况下会是什么样子，请参阅第 29 章。对于胆小的初学者来说可能不太友好，但以后你会完全理解的。

### 额外内容

“Hello, world!” 通常是初学者用一门新语言编写的第一个程序。尽管它最初只是 C 语言（C++ 的母语言；更多内容见第 25 章）中的一个简单示例，但将其作为第一个程序来编写的做法已经传播开来。这是 BASIC 语言中的“Hello, world!”：

`10 PRINT "Hello, world!"`

不错吧？

这是它在 APL 语言中的样子。APL（一种编程语言）被描述为一种“只写”语言，因为据说你无法阅读自己编写的程序。APL 需要使用诸如 □、∇ 和 ρ 之类的符号。

□←`'Hello, world!'`

尽管这些看起来比 C++ 的版本更简单，但 C++ 的版本既不是最长的，也不是最难的。为了节省篇幅，我就不展示那些冗长的例子了（例如，Redcode 语言的一个例子用了 158 行，这也许就是你从未听说过 Redcode 的原因），但这里有一个比较难的例子，来自一种故意设计得很困难的语言，有时被称为 BF。

`++++++++++++++++[>++++>++++++>+++++++>+++>++<<<<<-]>++++++++.>+++++.+++++++..+++.>>----.>.<<+++++++.<.>-----.<---.--------.>>>+.`

在撰写本文时，更多的“Hello, world!”示例可以在 [`http://helloworldcollection.de/`](http://helloworldcollection.de/) 找到。

### 间距

编译器*不*关心的一件事就是间距。只要你不把空格放在单词内部，你可以随意放置空格。你可以随意换行或不换行；只要你不打断 `//注释` 或 `"引号"`，它都不会在意。

```
//Hello, world! 程序，用于《C++ 懒人编程》
//该程序在屏幕上打印 "Hello, world!"。
//真是了不起的成就，对吧？
//            -- 摘自《C++ 懒人编程》
#include "SSDL.h"
int main (int argc, char** argv) {
sout <<
"Hello, world!  (Press any key to quit.)\n";
SSDL_WaitKey ();      //等待用户按下任意键
return 0;
}
示例 1-2
编程中公然体现邪恶与粗鲁的实例
```

编译器不关心间距——但是那个需要理解你 500 页程序的可怜人会在意！示例 1-2 的间距对于后来维护你代码的人来说，是一种残忍的行为。

可读性是一件好事。^(⁷) 那个努力理解你意图的程序员，很可能就是几天后写完代码的你自己。软件开发的大部分成本是程序员的时间；你不会想把时间浪费在试图解读自己的代码上。*让代码清晰易懂。*

### 提示

*在编写代码时*就让代码清晰，而不是之后。可读的代码有助于开发，而不仅仅是未来的维护。

为了清晰起见，我在示例 1-1 中，用**空行**分隔了诸如初始注释、`#include` 和 `main ()` 等内容。这有点像在英文论文中写段落：每个部分都是自己的“段落”。空行提高了可读性。

我还在合理的位置换行，并以一种使程序易于阅读的方式进行缩进。默认的**缩进**是左边界。但如果某个内容包含在另一个内容中——就像 `sout` 语句包含在主程序中一样——它就会缩进一个制表符，或几个空格。

这类似于论文的大纲格式，或者目录的布局（图 1-1）。包含在其他内容中的内容会稍微缩进。示例 1-2 中的内容违反了规则，因为 `#include "SSDL.h"` 不是上面注释的一部分，所以它不应该相对于注释缩进。`int main (int argc, char** argv)` 也不是 `#include "SSDL.h"` 的一部分，所以它也不应该缩进。

![../images/477913_1_En_1_Chapter/477913_1_En_1_Fig1_HTML.png](img/477913_1_En_1_Fig1_HTML.png)

图 1-1

就像英文论文大纲一样，C++ 程序会进行缩进，子部分相对于它们所属的部分进行缩进

相比之下，示例 1-1 中的 `sout` 语句*确实*包含在 `main` 中，所以它被缩进了一点。

随着你继续阅读，你会看到很多清晰缩进的例子。

### 间距的黄金法则

当某物是前面内容的一部分时，

             它应该被缩进（像这样）。

当它是独立的时候，它保持相同的缩进级别。

## 创建一个 SSDL 项目

### …在 Visual Studio 中

最简单的开始方式是

1.  复制一个可用的项目文件夹。源代码中有一个名为 `basicSSDLProject` 的文件夹。它知道在源代码中哪里可以找到 SDL 和 SSDL，所以请将你的副本保存在相同的位置。

2.  适当地重命名它（也许是 `hello`？）。

3.  打开它的解决方案 (`.sln`) 文件。^(⁸)

如果你想从头开始创建，请参阅源代码中的说明。

### 额外说明

首次启动 Visual Studio 时，它可能会询问你希望使用哪种默认环境。请选择 C++。

接下来可能需要花费一些时间来配置你的配置文件。别担心，这只是初次设置：之后你无需再次等待。

如果操作有误，进入后仍可修正：选择“工具” ➤ “导入和导出设置” ➤ “重置所有设置”。

![../images/477913_1_En_1_Chapter/477913_1_En_1_Fig2_HTML.jpg](img/477913_1_En_1_Fig2_HTML.jpg)

图 1-2

一个 SSDL 项目。点击右侧“SSDL 项目”旁的三角箭头，然后依次点击“源文件”和“main.cpp”，即可查看主程序（不完整）的内容

#### 编译你的程序

你的程序目前还没有任何功能，因此你需要为其添加一些内容。现在，你可以输入示例 1-1 中的 Hello, world! 程序。

你可能会输入一些拼写错误。

如果出现错误，编辑器可能会在你输入有问题的内容下方画上红色波浪线作为警告。将鼠标指针悬停在出错部分，它会给出错误原因的提示（尽管提示有时可能不够清晰）。

![../images/477913_1_En_1_Chapter/477913_1_En_1_Fig3_HTML.jpg](img/477913_1_En_1_Fig3_HTML.jpg)

图 1-3

Visual Studio 高亮显示并正确识别了一个错误

尽管这很有帮助，但你无法完全确定编辑器的判断是否正确。只有尝试编译和运行后，你才能确切知道是否存在错误。

要编译程序，请转到“生成” ➤ “生成解决方案”。要运行程序，请转到“调试” ➤ “开始执行（不调试）”。

或者，点击窗口顶部附近的绿色箭头或三角形（再次参见图 1-2 或图 1-3）。

如果程序编译失败，它会列出错误信息。有时错误信息含义明确，有时则不然。以下是一组典型的错误信息，为了简洁，使用了“...”省略部分内容。在这个例子中，我忘记了一个`;`并且拼写错了`SSDL_WaitKey`：

```
c:\...\main.cpp(13): error C2146: syntax error: missing ';' before identifier 'SDL_WaitKey'
c:\...\main.cpp(13): error C3861: 'SDL_WaitKey': identifier not found
```

随着时间的推移，你会逐渐理解那些晦涩错误信息的含义。现在，请将你输入的程序与示例 1-1 进行对比，修正所有差异，直到获得成功的结果。（该程序实际上是在黑色背景上显示白色文字，与图 1-4 及后续一些示例中显示的不同。书籍中大面积使用黑色油墨效果不佳。）

![../images/477913_1_En_1_Chapter/477913_1_En_1_Fig4_HTML.jpg](img/477913_1_En_1_Fig4_HTML.jpg)

图 1-4

正在运行的 Hello, world! 程序

程序运行时，按任意键即可结束。（我们通常使用 Escape 键，因为 SSDL 默认将 Escape 识别为退出信号，但对于`SSDL_WaitKey`来说，任何键都可以。）

### 额外说明

在 Visual Studio 中，如果你尝试运行一个尚未编译的程序，可能会看到以下对话框：![../images/477913_1_En_1_Chapter/477913_1_En_1_Figb_HTML.jpg](img/477913_1_En_1_Figb_HTML.jpg)

如果出现此对话框，请按图示勾选“不再显示此对话框”，然后点击“是”。这意味着在需要时，它总会先尝试重新编译再运行。

如果存在错误，你可能会看到这个对话框：![../images/477913_1_En_1_Chapter/477913_1_En_1_Figa_HTML.jpg](img/477913_1_En_1_Figa_HTML.jpg)

请勾选“不再显示此对话框”，然后点击“否”。（否则，当你做出更改后，它会回退到之前的版本以寻找一个能正常运行的版本，而不是使用你最新的副本。这会造成混淆！）

如果你确实想再次看到这些对话框——例如，当你本意想点击“否”却误点了“是”时——可以通过菜单进行修正：工具 ➤ 选项 ➤ 项目和解决方案 ➤ 生成并运行，然后重置“运行时…”下拉框为你想要的选项。

![../images/477913_1_En_1_Chapter/477913_1_En_1_Figc_HTML.jpg](img/477913_1_En_1_Figc_HTML.jpg)

#### 你创建的文件

现在查看你的文件夹。（可以通过 Windows 资源管理器或在 Windows 中打开其文件夹来访问，按你喜欢的方式操作。）你应该会看到类似图 1-5 的内容。（布局可能有所不同。）

![../images/477913_1_En_1_Chapter/477913_1_En_1_Fig5_HTML.jpg](img/477913_1_En_1_Fig5_HTML.jpg)

图 1-5

项目文件夹中的文件

### 额外说明

如果你看到的文件名为 SSDL_Project 而不是 SSDL_Project-dot-某后缀，我***强烈建议***你进行更改，以便能够看到点号后面的“文件扩展名”。这不是必须的，但通常有助于了解你正在处理的文件类型！

为此，在文件夹的“查看”选项卡中，选择“选项” ➤ “更改文件夹和搜索选项”（Windows 8 或更早版本：组织菜单 ➤ 文件夹和搜索选项）。![../images/477913_1_En_1_Chapter/477913_1_En_1_Figd_HTML.jpg](img/477913_1_En_1_Figd_HTML.jpg)

你应该会看到一个名为“文件夹选项”的对话框。![../images/477913_1_En_1_Chapter/477913_1_En_1_Fige_HTML.jpg](img/477913_1_En_1_Fige_HTML.jpg)

选择“文件夹选项”对话框中的“查看”选项卡。进入后，取消勾选“隐藏已知文件类型的扩展名”；并选择“显示隐藏的文件、文件夹和驱动器”。（后者使你能在之后删除一些体积庞大、无需存储且默认不可见的文件。）

文件夹中的重要文件包括：

*   `hello.sln`，“解决方案”文件：知道其他文件位置的主文件。

*   `hello.vcxproj`，“项目”文件：它知道程序存储在`main.cpp`中以及其他一些信息。没有它就无法编译。

*   `main.cpp`，你的程序文件。

*   `Debug`（有时是`x64`）文件夹，其中包含你的可执行文件。

### 提示

你可以删除`Debug`、`.vs`和`x64`文件夹，以及任何`.sdf`或`.ncb`文件。Visual Studio 会在需要时重新创建它们。这在空间至关重要时非常重要，例如，当你计划通过电子邮件发送文件夹时。

如果你看不到`.vs`文件夹，请按照上图所示，启用“显示隐藏的文件”等选项。

#### 重新打开你的项目

如果你的计算机设置正确，你可以双击`hello.sln`来启动 Visual Studio 并重新打开你正在处理的项目。（双击其他文件可能无法打开你需要的所有文件。）你也可以打开编译器，将`hello.sln`拖入主窗口，忽略其中已有的文本。或者通过菜单操作：文件 ➤ 打开 ➤ 项目/解决方案。

### 提示
请重新打开 `.sln` 文件，而不是 `.vcxproj` 或 `.cpp` 文件。

#### 防错指南
在“防错指南”部分，我们将探讨可能出现的问题以及如何修复或预防它们。
以下是使用 Microsoft Visual Studio（或其他编译器）时可能遇到的一些常见或棘手问题：

*   ![../images/477913_1_En_1_Chapter/477913_1_En_1_Figf_HTML.jpg](img/477913_1_En_1_Figf_HTML.jpg) **Visual Studio 要求你用 Microsoft 账户登录，而你正赶时间。** 请注意“现在不，稍后再说。”这一行。

*   **无法打开包含文件或** `.lib` **文件。** 错误消息中可能会显示类似以下内容：

    ```
    fatal error C1083: Cannot open include file: 'SSDL.h': No such file or directory
    ```
    或
    ```
    1>LINK : fatal error LNK1104: cannot open file 'sdl2_ttf.lib'
    ```
    此时最可能的原因是你的项目文件夹在源代码仓库中的位置不正确。请确保它与 `basicSSDLProject` 文件夹位于同一位置。如果你清楚自己在做什么并选择了不同的设置，请确保“附加包含目录”和“附加库目录”中包含指向 SDL 和 SSDL 的 include 及 library 文件夹的有效路径。

*   **它愉快地接受了你的编辑，但没有提供编译选项；或者即使提供了，编辑似乎也没有生效。** 问题很可能在于你没有打开 `.sln` 文件，而是打开了 `main.cpp`（或其他某个文件）。Visual Studio 需要它的 `.sln` 文件。关闭你正在处理的文件（将其保存到某个位置，以便稍后使用这些编辑内容！），然后双击 `.sln` 文件重新打开。

*   **你输入了它应该能识别的内容，但编辑器没有按预期为其着色，或者在其下方画了红色波浪线。** 通常它能识别 `return` 和 `void`，并为其着色以表明它知道这些是关键字。你可能打错了字。或者编辑器可能出现了混乱。重新编译以确认。

*   **它提示无法打开** `.exe` **文件进行写入。** 你可能仍在运行该程序；由于程序正在使用中，它无法覆盖该程序。终止该程序，然后重试。

*   **它给出了其他一些错误消息，并且无法完成构建。** 通常，再试一次就足以解决问题。

*   **程序运行了很长时间仍未结束。** 你可以耐心等待，或者通过 Windows 任务管理器终止它。如果这种情况反复发生，很可能是你的程序存在问题。（或者它正在等待你给出响应？）

*   **你看到一条关于 Windows SDK 的报错：**

    ```
    C:\...\Microsoft.Cpp.WindowsSDK.targets(46,5): error MSB8036: The Windows SDK version <某个数字或其他> was not found. <更多详细信息。>
    ```
    **或者它在尝试编译之前就直接失败了。**

    解决方案：右键单击项目（而不是解决方案或 `main.cpp`），选择“重定项目目标”，然后同意其提示。

### 额外 压缩文件
你可能想通过电子邮件将项目发送给某人；或者你可能想将其紧凑地存储。
通常的方法是右键单击文件夹，选择“添加到压缩文件”（或“添加到 `<文件夹名>.zip`”）；或者右键单击文件夹，选择“发送到…” ➤ “压缩(zipped)文件夹”。然后，如果你有此打算，就可以将其作为附件添加到电子邮件中。
无论你采用何种方式，请务必先删除（如果存在）`Debug`、`.vs`、任何 `.ncb` 或 `.sdf` 文件，以节省空间。特别是 `Debug`：如果不删除，某些邮件程序可能无法发送附件。

### …使用 g++
g++^(⁹) 有很多值得推荐的地方：免费、开源，并且当有人说“*真正的*程序员使用 Unix”时，你无需低头。但它没有自己的环境或编辑器。在 Unix 上，你可能会使用 **vi/vim**（我没那么“真”，但也许你是）、**emacs**^(¹⁰) 或其他编辑器。如果你通过窗口环境进行操作，你可能会发现入门相对轻松。如果不是，你可以在网上找到相关说明。祝你好运！

### 提示
Unix 和 Windows 在如何结束一行的问题上存在分歧。如果你将一个在一种系统上设计的文件移动到另一种系统并读取它，你可能会看到所有内容似乎都挤在一行上，或者每行末尾都有一个 `^M` 符号。
如果是在 Unix 中显示的 Windows 文件，你可以忽略这些奇怪的符号。如果是在 Windows 中显示的 Unix 文件，请尝试使用 Notepad++ 或 Microsoft 的 WordPad。如需一个转换到你首选格式的程序，请参阅下面的“酷炫命令行技巧”。
我将把编辑器的细节以及如何操作系统的内容留给其他资料^(¹¹)，直接进入编译环节。最简单的方法是复制本书源代码仓库中的 `basicSSDLProject` 文件夹，用作你的新项目（尝试 `cp -R`），然后按照 `README.txt` 中的说明进行操作。

#### 你创建的文件
在你的新文件夹中，在提示符下输入 `ls` 或 `dir`。你会看到一些文件，可能是 `a.out main.cpp main.cpp~ main.o #以及一堆其他东西`
`a.out` 是可执行程序。`main.cpp` 是你编写代码以生成它的文件。`main.cpp` `~` 是你的编辑器可能为你的 `.cpp` 文件创建的备份文件。`main` `.o` 是 g++ 在创建程序过程中可能生成的“目标”文件。如果你看到它（你可能看不到），删除它是完全安全的：`rm` `main.o`
要删除此处列出的所有不需要的内容，请键入 `make clean`。

#### 酷炫命令行技巧
*   **重复命令。** 通常在命令提示符下，你可以按向上箭头重复上一条命令，或按多次以重复更早的命令。如果这不起作用，`!` 后跟命令的前几个字母可能会重复该命令的最后一次实例。
*   **将代码从 Windows 世界转换为 Unix 格式，反之亦然。** 如果你愿意，可以找一个在线转换器，或者（如果已安装）使用以下命令：
    `dos2unix < windowsfile.txt > unixfile`
    要反向转换，请使用 `unix2dos`。

### 额外
`tar` **文件**
想把那个目录塞进一个文件里以便邮寄或存储？在删除任何你不需要的大文件（`make clean`）后，进入上一级目录（`cd ..`）并执行 `tar` 命令：
`tar -czvf project1.tar.gz project1 # 针对名为 project1 的目录`
你现在应该有一个 `project1.tar.gz` 文件，适合通过你喜欢的邮件客户端作为附件发送。
要解压它，将其放在你想要放置的任何位置（确保那里还没有 `project1` 目录，以防止覆盖），然后执行：
`tar -xzvf project1.tar.gz`
Unix 安装环境各不相同；你可能需要稍微修改命令——但上述命令在许多机器上可以直接使用。

#### 防错指南
*   **你运行程序，但它永远不会停止。** 它可能正在等待某些输入（比如按一个键继续），或者可能已经永远进入了“梦幻岛”。你可以用 `Ctrl-C`（按住 `Ctrl` 键并按下 `C`）来终止它。
*   **它停止运行并显示消息** `Segmentation fault: core dumped`。这大致意味着“发生了不好的事情”。目前，只需删除核心文件（`rm core`），然后在程序中查找问题。

### 如何避免痛苦
无论你使用什么编译器，都可能会遇到以下问题：
*   **你收到了海量的错误信息。** 这并不意味着你做错了一百万件事。有时一个错误会让编译器极度困惑，以至于它认为之后的所有内容都是错误的。因此，明智的做法是**先修正第一个错误**。这可能会消除后续成百上千条错误信息。
*   **报错的那一行看起来没问题。** 也许问题出在前一行。编译器直到下一行才能判断出哪里出错了，所以它报告错误的位置比你预期的要晚。这种情况经常发生在缺少 `;` 的时候。
*   **你收到了警告，但程序仍然可以运行。你应该运行吗？** 有错误，也有警告。如果编译器只给出警告，它仍然可以生成程序，但错误会阻止编译。你可以忽略警告，但它们通常是关于某些确实需要修复的问题的良好提示。
*   **你写的每个程序！似乎一开始都充满了错误。你怀疑自己是不是很笨。** 如果是这样，那么，我们其他人也一样。我或许能一次就让一个 `Hello, world!` 程序运行起来。再长一点的程序，就别想了。
还有最重要的一点：
*   **你犯了一个错误，原本运行良好的程序现在完全无法工作了。** 每当你做出重大更改（“重大”意味着“足以让你担心可能无法撤销”）时……
    *   Windows：转到包含你项目的文件夹（`.sln`文件、`.vcxproj`、`.cpp`，所有文件）；复制它；粘贴它（跳过任何不允许你复制的文件——反正那些文件你也不关心），从而创建一个备份。
    *   Unix：通过输入类似 `cp main.cpp main.cpp.copy1` 的命令来复制你的 `.cpp` 文件。你也可以使用 `cp -R` 复制整个目录。
    *对于大型项目来说，保留一系列备份副本是绝对必要的*。我强烈建议你现在就开始并养成这个习惯。如果不这样做……你已经在项目上工作了 6 个月。你做了某些事情导致它崩溃、拒绝编译或输出错误结果；更糟的是，你是在昨天做的，而之后你又做了几次更新。如果能回到昨天的代码，拿到那个几乎能工作的版本，而不是重做 6 个月的工作，那该多好？备份副本是每个程序员，无论懒惰与否，都需要的。

#### 避免抓狂的黄金法则
在编辑程序时制作备份副本。*大量*的备份副本。

### 练习
1.  使用你的编译器，输入 `Hello, world!` 程序，并让它运行起来。
2.  编写另一个程序，在屏幕上打印一首歌的歌词。
3.  拿 `Hello, world!` 程序，故意引入错误：去掉分号或花括号；在引号中间断开；尝试几种不同的操作。你会得到什么样的错误信息？有些可能是有意义的（例如，“`在'}'之前缺少';'`”）；其他的可能没有意义。错误的数量并不能真正告诉你存在多少个错误。
4.  清理你的文件夹（即，移除那些多余的、庞大的文件），并压缩它。

## 形状及其绘制函数

让我们再看一下你第一次运行 SSDL 程序时创建的那个空白窗口。

![../images/477913_1_En_1_Chapter/477913_1_En_1_Fig6_HTML.jpg](img/477913_1_En_1_Fig6_HTML.jpg)
图 1-6 基本 SSDL 窗口的尺寸

我们放入这个窗口的形状的位置由 (X, Y) 坐标表示（见图 1-6）。左上角是 (0, 0)；右下角是 (639, 479)——因此 Y 坐标是沿着页面向下增加的，而不是向上。横向有 640 个位置（0 到 639，包含两端），纵向有 480 个位置。每个 (X, Y) 位置被称为一个“像素”（图像元素）。

本节展示了一些你可以做的事情。

```
// 在屏幕中心画一个点
//            -- 摘自《C++ 懒人编程法》
#include "SSDL.h"
int main (int argc, char** argv)
{
//在中心位置 (320, 240) 画一个点
SSDL_RenderDrawPoint (320, 240);
SSDL_WaitKey ();
return 0;
}
```
示例 1-3 在屏幕中心画一个点的程序

示例 1-3 在位置 (320, 240) 画了一个点。（它实际上不会像图 1-7 中那么大，但为了让它显示出来，我把它放大了。）

![../images/477913_1_En_1_Chapter/477913_1_En_1_Fig7_HTML.jpg](img/477913_1_En_1_Fig7_HTML.jpg)
图 1-7 在屏幕中心画一个点

其他基本形状的函数列在表 1-1 中。`int` 表示整数，即整型数字。形式为 `void` <函数名> (<一堆参数>); 的函数描述被称为“原型”：对如何调用函数的精确描述——包括函数名以及它在 `()` 之间期望接收的值的类型。

表 1-1 常用的 SSDL 绘图函数

| 函数原型 | 说明 |
| --- | --- |
| `void SSDL_RenderDrawPoint (int x, int y);` | 在 (x, y) 处画一个点 |
| `void SSDL_RenderDrawLine (int x1, int y1, int x2, int y2);` | 从 (x1, y1) 到 (x2, y2) 画一条线 |
| `void SSDL_RenderDrawCircle (int x, int y, int radius);` | 画一个以 (x, y) 为圆心、给定半径的圆 |
| `void SSDL_RenderFillCircle (int x, int y, int radius);` | 画一个以 (x, y) 为圆心、给定半径的实心圆 |
| `void SSDL_RenderDrawRect (int x1, int y1, int w, int h);` | 画一个以 (x1, y1) 为左上角、宽度为 `w`、高度为 `h` 的矩形框 |
| `void SSDL_RenderFillRect (int x1, int y1, int w, int h);` | 画一个以 (x1, y1) 为左上角、宽度为 `w`、高度为 `h` 的实心矩形 |

这种表示法值得注意。`SSDL_RenderDrawPoint` 为其两个参数 `x` 和 `y` 接收两个整数。`SSDL_RenderDrawLine` 接收四个：`x1`, `y1`, `x2`, `y2`，以此类推。

![../images/477913_1_En_1_Chapter/477913_1_En_1_Fig8_HTML.jpg](img/477913_1_En_1_Fig8_HTML.jpg)
图 1-8 左侧是包含 `SSDL_RenderDrawCircle (100, 100, 100);` 的程序；右侧是包含 `SSDL_RenderDrawCircle (0, 0, 100);` 的程序。右侧的程序展示了“裁剪”：SDL 简单地不显示位于可视区域之外的内容

例如，下面这行代码会在靠近左上角的位置画一个圆（见图 1-8，左图）：`SSDL_RenderDrawCircle (100, 100, 100);`

而下面这行代码会给你一个中心位于左上角的圆（图 1-8，右图），所以你只能看到它的四分之一：`SSDL_RenderDrawCircle (0, 0, 100);`。不显示可视区域之外的内容被称为“裁剪”。

要制作一个有趣的设计，你需要提前规划。我们很快会有一个关于更通用的提前规划的章节，但现在，你可以像电影制片人或漫画创作者那样，为你想要制作的任何设计制作一个故事板。

你可能需要方格纸，如图 1-9 所示。（另请参阅源代码。）

![../images/477913_1_En_1_Chapter/477913_1_En_1_Fig9_HTML.jpg](img/477913_1_En_1_Fig9_HTML.jpg)
图 1-9 用于设计显示内容的视区图表

我决定画一张虫脸：大眼睛、大脑袋、触角。于是我画出了想要的效果（图 1-10）。

![../images/477913_1_En_1_Chapter/477913_1_En_1_Fig10_HTML.jpg](img/477913_1_En_1_Fig10_HTML.jpg)
图 1-10 虫头程序的草图

现在我可以目测各个位置了。左眼中心大约在 (320, 250)，半径约为 45；大圆的中心大约在 (430, 250)，半径约为 150；以此类推。

我的程序如示例 1-4 所示。编写时我最初犯了好几个错误——混淆了直径和半径；读错了图表上的线条。你也会犯错的。如果你没犯错，嗯，那倒真值得写进简历里。

```
//Bug's head example
//      -- from _C++ for Lazy Programmers_
//Program to draw a cartoonish bug's head on the screen
#include "SSDL.h"
int main (int argc, char** argv)
{
SSDL_RenderDrawCircle (430, 250, 200);  //draw the bug's head
SSDL_RenderDrawCircle (320, 250,  45);  //the left eye
SSDL_RenderDrawCircle (470, 270,  45);  //the right eye
SSDL_RenderDrawLine (360, 140, 280, 40);//left antenna
SSDL_RenderDrawLine (280,  40, 210, 90);
SSDL_RenderDrawLine (520, 140, 560, 40);//right antenna
SSDL_RenderDrawLine (560,  40, 620, 80);
SSDL_RenderDrawLine (290, 350, 372, 410);//the smile
SSDL_RenderDrawLine (372, 410, 490, 400);
SSDL_WaitKey ();                        //Wait for user to hit a key
return 0;
}
```
示例 1-4 一个虫头

最终输出结果如下所示。

![../images/477913_1_En_1_Chapter/477913_1_En_1_Figg_HTML.jpg](img/477913_1_En_1_Figg_HTML.jpg)

请注意，我通过注释严格记录了每一步操作的目的。假设我没有添加这些注释：

```
//Program to draw a cartoonish bug's
//  head on the screen
//  -- from _C++ for Lazy Programmers_
#include "SSDL.h"
int main (int argc, char** argv)
{
SSDL_RenderDrawCircle (430, 250, 200);
SSDL_RenderDrawCircle (320, 250,  45);
SSDL_RenderDrawCircle (470, 270,  45);
SSDL_RenderDrawLine (360, 140, 280, 40);
SSDL_RenderDrawLine (280,  40, 210, 90);
SSDL_RenderDrawLine (520, 140, 560, 40);
SSDL_RenderDrawLine (560,  40, 620, 80);
SSDL_RenderDrawLine (290, 350, 372, 410);
SSDL_RenderDrawLine (372, 410, 490, 400);
SSDL_WaitKey ();
return 0;
}
```

这简直是噩梦！几个月后你回来重用或升级这个程序，看到这些代码，心想：我到底在干什么？哪一行代码对应什么功能？

然后你尝试运行它，结果……你的系统管理员升级了编译器或库，程序无法再运行。（众所周知，软件会腐烂；至少，*某些东西*会让你的程序随着时间的推移停止工作。）你有一个无法运行的程序，而且需要像侦探一样去查明各个部分的功能。

![../images/477913_1_En_1_Chapter/477913_1_En_1_Figh_HTML.jpg](img/477913_1_En_1_Figh_HTML.jpg)

最好还是添加注释，这样你就能根据需要理解、维护和更新程序。在示例 1-5 中，我决定给眼睛添加瞳孔。有了注释，很容易就能确定它们的位置。

```
//Bug's head example
//      -- from _C++ for Lazy Programmers_
//Program to draw a cartoonish bug's head on the screen
//Uncomment the "pupil" lines to see the pupils too
#include "SSDL.h"
int main (int argc, char** argv)
{
SSDL_RenderDrawCircle (430, 250, 200);      //draw the bug's head
SSDL_RenderDrawCircle (320, 250,  45);      //the left eye
SSDL_RenderFillCircle (300, 250,    5);     // ... and its pupil
SSDL_RenderDrawCircle (470, 270,  45);      //the right eye
SSDL_RenderFillCircle (450, 270,    5);     // ... and its pupil
...
}
```
示例 1-5 带瞳孔的虫头

### 防错指南

*   **你调用了 SSDL 函数，但没有效果。** 此时最可能的猜测是它在视区外绘制内容，因此你看不到它们。确定问题的最佳方法是检查你提供的参数，确保它们合理。
*   **（针对 Visual Studio）你记不清如何调用某个函数，又不想去查。** 这不算 bug，但却是现实情况，而且这体现了令人钦佩的懒惰精神，所以我们就顺其自然吧。有时你在输入时能得到提示
    ![../images/477913_1_En_1_Chapter/477913_1_En_1_Figi_HTML.jpg](img/477913_1_En_1_Figi_HTML.jpg)
    或者，当你打开括号时，它可能会给出函数描述或期望的参数类型 ![../images/477913_1_En_1_Chapter/477913_1_En_1_Figj_HTML.jpg](img/477913_1_En_1_Figj_HTML.jpg)
    ……但有时提示不会出现。或者它会在完全正确的代码上标出红色波浪线。你可以尝试重新输入该行或编译代码——通常其中一种方法就能解决问题。

### 练习

1.  自行设计一些内容，并编写程序将其显示在屏幕上。![../images/477913_1_En_1_Chapter/477913_1_En_1_Figk_HTML.gif](img/477913_1_En_1_Figk_HTML.gif)
2.  绘制一个非完全正面的立方体，如下所示。

## `consts` 与颜色

我们自然也会想为图形上色。

计算机中的颜色由三部分组成：红色、绿色和蓝色。在我们的库中，它们的取值范围是 0（最低）到 255（最高）。因此，黑色是 `0, 0, 0`；白色是 `255, 255, 255`；红色是 `255, 0, 0`（红色取最大值，其他颜色取零）。其他组合可以形成其他颜色。你可以使用像 [`www.colorpicker.com`](http://www.colorpicker.com) 这样的网站来查找你想要颜色的红、绿、蓝分量。

你可以使用 SSDL 内置的一些颜色（`BLACK`, `WHITE`, `RED`, `GREEN`, 或 `BLUE`），也可以像这样创建自己的颜色：

```cpp
const SSDL_Color MAHOGANY = SSDL_CreateColor  (192,  64,   0);
```

这里，`SSDL_Color MAHOGANY` 表示我们正在创建一个颜色并将其命名为 `MAHOGANY`。`SSDL_CreateColor (192, 64, 0)` 为其赋予我们想要的数值。

颜色不会改变，因此我们将使用 C++ 的 `const` 关键字来强调这一点，并防止它们被意外修改。常量用 `全大写` 书写，以便程序阅读者能一目了然地知道它们不会改变。（你会习惯的，而且这绝不会弄错。）

要在接下来绘制或打印的内容中使用该颜色，请执行以下操作：

```cpp
SSDL_SetRenderDrawColor (RED);   //从现在开始，用红色绘制图形
// 直到下一次调用此函数
```

要清屏，可以这样做：

```cpp
SSDL_RenderClear (BLACK);        //擦除屏幕并将其设为黑色
```

或者这样：

```cpp
SSDL_SetRenderEraseColor (DARK_GREY);
SSDL_RenderClear ();
```

示例 1-6 使用内置颜色和新颜色在屏幕上绘制方框。

```cpp
//显示彩色方框
//    -- 摘自《C++ for Lazy Programmers》
#include "SSDL.h"
int main (int argc, char** argv)
{
    SSDL_SetWindowTitle ("四种不同颜色的正方形");
    //我们将使用 3 种内置颜色和 3 种新颜色
    const SSDL_Color PUCE       = SSDL_CreateColor (127,  90,  88);
    const SSDL_Color MAHOGANY   = SSDL_CreateColor (192,  64,   0);
    const SSDL_Color DARK_GREY  = SSDL_CreateColor (100, 100, 100);
    //设置深灰色背景
    SSDL_SetRenderEraseColor (DARK_GREY);
    SSDL_RenderClear ();
    //我们将横向放置两个方框，纵向放置两个方框
    //第一行。这些颜色已在 SSDL.h 中定义。
    SSDL_SetRenderDrawColor   (RED);
    SSDL_RenderFillRect       (   0,    0, 100, 100);
    SSDL_SetRenderDrawColor   (GREEN);
    SSDL_RenderFillRect       (100,   0, 100, 100);
    //下一行，使用新颜色
    SSDL_SetRenderDrawColor    (PUCE);
    SSDL_RenderFillRect        (    0, 100, 100, 100);
    SSDL_SetRenderDrawColor    (MAHOGANY);
    SSDL_RenderFillRect        (100, 100, 100, 100);
    //程序结束。
    //这里必须将颜色设置回白色，
    //否则文本会变成红褐色！
    SSDL_SetRenderDrawColor (WHITE);
    sout << "按任意键结束。\n";
    SSDL_WaitKey();
    return 0;
}
//示例 1-6 使用颜色绘制一些矩形
```

以下是与颜色和清屏相关的函数。其中一些函数原型与附录中的描述并非完全一致：这些描述是简化版，但已足够接近。

| 函数原型 | 说明 |
| --- | --- |
| `SSDL_Color SSDL_CreateColor(int r, int g, int b);`^(¹²) | 创建并返回一个颜色。红色 (`r`)、绿色 (`g`) 和蓝色 (`b`) 的最大值为 255 |
| `void SSDL_SetRenderDrawColor(SSDL_Color c);`^(¹³) | 设置后续的绘制（包括文本）使用颜色 `c` |
| `void SSDL_SetRenderEraseColor(SSDL_Color c);` | 设置擦除（包括清屏）使用颜色 `c` |
| `SSDL_Color SSDL_GetRenderDrawColor();` | 返回当前绘制颜色。例如：`const SSDL_Color FOREGROUND = SSDL_GetRenderDrawColor();` |
| `SSDL_Color SSDL_GetRenderEraseColor();` | 返回当前擦除颜色 |
| `void SSDL_RenderClear();` | 使用当前擦除颜色清屏 |
| `void SSDL_RenderClear(SSDL_Color c);` | 使用颜色 `c` 清屏 |

有些函数（返回类型为 `void` 的）不会为你计算值；它们只是执行某些操作（例如绘制形状、清屏或设置颜色）。其他函数，如 `SSDL_CreateColor()`，其任务是计算出一个结果。这个函数会找出一种颜色，因此它的“返回类型”不是 `void`，而是 `SSDL_Color`。

我们将在第 7 章进一步讨论函数和返回类型。

### 练习

1. 为你编写的用于在屏幕上绘制图形的程序，或本书中的其他程序，添加颜色。

2. 为你最喜欢的节日制作一个场景：万圣节的橙色恐怖面孔，绿色的圣诞树，或者用色彩节（Holi）尽情狂欢。

3. 通过交替调用 `SSDL_RenderClear` 和 `SSDL_WaitKey`，让屏幕闪烁各种颜色。

4. 写出几种颜色的名称，每种名称都用其对应的颜色书写（例如，“红色”用红色书写，等等）。

### `sout`、转义序列与字体

你可以使用 SSDL 库的 `sout` 打印多种内容——不仅是文本，还有数字。

```cpp
sout << "圆周率 pi 是 " << 3.14159 << "。\n";
sout << "...而自然常数 e 是 "
     << 2.71828
     << "。\n";
```

代码中如何换行不会影响打印结果；只有当遇到 `\n` 字符（即“换行符”）时，一行才会结束。代码行采用某种换行方式的唯一目的是为了清晰易读。（在我看来，上面的版本就很好。）

但引号内的空格*确实*会影响输出。请注意我在单词“is”后面加的空格：如果不加，输出的第一行会变成这样：

`The number pi is3.14159.`

还有其他**转义序列**（也称“转义码”）：这些特殊字符以 `\` 开头：

*   `\t`，制表符，会将光标移动到下一个制表位。制表位按 0、8 个空格、16 个空格……的间隔排列。（由于大多数字体是变宽的，8 个字母 `I` 或 8 个字母 `M` 的宽度不一定等于 8 个空格；这只是一个近似值。）

*   `\"`，双引号字符。如果我们在文本中直接放入 `"`，比如 `"乌鸦说，“永不”"`——C++ 会被多余的 `"` 搞糊涂。所以我们应该这样写：

`"乌鸦说，\"永不。\""`

*   `\\`，反斜杠字符。（因为单独一个 `\` 会让 C++ 试图判断你开始的是哪个转义序列。）

所有可用的转义序列，请参见附录 E。

你还可以决定文本在屏幕上的显示位置。以下是如何将**光标**设置在 X 坐标 100、Y 坐标 50 的位置：

```cpp
SSDL_SetCursor (100, 50);
```

你还可以更改**字体和字号**。字体文件必须是 TTF（TrueType 字体）格式；C++ 期望它们与你的项目位于同一文件夹中。

```cpp
const SSDL_Font FONT = SSDL_OpenFont ("myFont.ttf", 18);  //我的字体；18 磅
SSDL_SetFont (FONT);
```

如果你想使用系统自带的字体（位于标准字体文件夹中），可以改用以下调用：

```cpp
const SSDL_Font FONT = SSDL_OpenSystemFont ("verdana.ttf", 18); //Verdana 字体；18 磅
SSDL_SetFont (FONT);
```

你可以通过查看 Microsoft Word 或（在撰写本文时）访问 [`https://en.wikipedia.org/wiki/Core_fonts_for_the_Web`](https://en.wikipedia.org/wiki/Core_fonts_for_the_Web) 来了解 Microsoft Windows/Microsoft Core Fonts for the Web 提供的可用字体。文件名并不总是显而易见的，例如，在 Microsoft Word 中显示为“Bookman Old Style”的字体实际上对应四个文件：`bookos.ttf`、`bookosb.ttf`、`bookosbi.ttf` 和 `bookosi.ttf`——分别对应常规、粗体、粗斜体和斜体。

在 Unix 系统中，你可以使用以下命令获取已安装字体的列表：`fc-list`。它们通常位于 `/usr/share/fonts` 或其子文件夹中。

SDL2_ttf 库可以轻松地将你提供的字体设置为斜体、粗体等，但它无法与人类设计师相媲美。在可能的情况下，请使用字体自带的增强版本，例如使用 `Timer_New_Roman_Bold.ttf` 或 `timesbd.ttf` 来表示 Times New Roman 粗体。^((14))

示例 1-7 演示了这些特性的用法。

![../images/477913_1_En_1_Chapter/477913_1_En_1_Figl_HTML.jpg](img/477913_1_En_1_Figl_HTML.jpg)

```cpp
//打印沃尔特·司各特爵士《湖上夫人》的节选
//      -- 摘自《C++ 给懒惰的程序员》
#include "SSDL.h"
int main (int argc, char** argv)
{
    //窗口设置
    SSDL_SetWindowTitle ("按任意键结束");
    //始终告知用户预期操作...
    //我们将使用经典的 Times New Roman 字体...
    //  加载它，并告诉 SSDL 使用它
    const SSDL_Font FONT = SSDL_OpenSystemFont ("times", 18);
    SSDL_SetFont (FONT);
    SSDL_SetCursor (0, 50);                  //向下跳 50 像素开始
    //现在，开始诗歌（或其中一部分）
    sout << "选自《湖上夫人》\n";
    sout << "\t 作者：沃尔特·司各特爵士\n\n";
    //这里，用制表符对齐作者姓名，然后在行尾双倍空格
    sout << "\"在仙境中，在仙境中，多么欢乐，\n";
    sout << "\t 当仙鸟歌唱时，\n";
    sout << "当宫廷队伍骑马经过君主身旁，\n";
    sout << "\t 马嚼子和缰绳叮当作响...\"\n";
    //等待用户按键结束
    SSDL_WaitKey ();
    return 0;
}
//示例 1-7 使用转义序列、光标和字体打印诗歌
```

| 函数原型 | 说明 |
| --- | --- |
| `void SSDL_SetCursor(int x, int y);` | 将光标定位到 `(x, y)`，用于后续的 `sout` 或 `ssin` 操作 |
| `SSDL_Font SSDL_OpenFont(const char* filename, int point);` | 从文件名创建 TrueType 字体，并指定字号 |
| `SSDL_Font SSDL_OpenSystemFont(const char* filename, int point);` | 功能同上，但从系统字体文件夹加载 |
| `void SSDL_SetFont(const SSDL_Font& f);` | 使用 `f` 作为文本的字体 |

### `SSDL_RenderText`、`SSDL_RenderTextCentered`

我们可以通过以下两个函数调用，将光标和字体的设置以及打印操作合并为一条语句（同时还能实现文本居中）。当目标不仅仅是输出一堆文本，而是要精确控制其外观和位置时，这非常方便。如果你没有指定字体，它将使用你之前正在使用的字体。

```cpp
const SSDL_Font fontForYear = SSDL_OpenSystemFont ("verdana.ttf", 14);
SSDL_RenderText ("世宗大王是在哪一年颁布韩文字母的？", 0, 0);
//未指定字体；此处使用旧字体
SSDL_RenderText (1446, 500, 0, fontForYear); //...此处使用新字体
//年份是 1446。在位置 (500, 0) 处打印。
```

如果你使用 `SSDL_RenderTextCentered`，你给出的位置将是文本的中心，而不是其左侧。

| 函数原型 | 说明 |
| --- | --- |
| `void SSDL_RenderText(T thing, int x, int y, SSDL_Font font = currentFont);` | 在位置 `(x, y)` 处打印 `thing`（可以是任何可打印类型），如果指定了字体则使用该字体，否则使用当前字体 |
| `void SSDL_RenderTextCentered(T thing, int x, int y, SSDL_Font font = currentFont);` | 打印 `thing`，如上所述，但以 `(x, y)` 为中心居中显示 |

如果你打印的文本中包含换行符，它会将你带到下一行——如果使用的是 `SSDL_RenderTextCentered`，则仍保持居中；如果不是，则仍在你指定的位置缩进——但不支持制表符。

示例 1-8 展示了这些功能的使用（请参见粗体行）。

![../images/477913_1_En_1_Chapter/477913_1_En_1_Figm_HTML.jpg](img/477913_1_En_1_Figm_HTML.jpg)

```cpp
//显示带有标签的彩色方块
//      -- 摘自《C++ for Lazy Programmers》
#include "SSDL.h"
int main (int argc, char** argv)
{
    SSDL_SetWindowTitle ("两个带标签的彩色方块");
    //我们将使用 3 种内置颜色和 3 种新颜色，计数
    const SSDL_Color PUCE      = SSDL_CreateColor(127,  90,  88);
    const SSDL_Color MAHOGANY  = SSDL_CreateColor(192,  64,   0);
    const SSDL_Color DARK_GREY = SSDL_CreateColor(100, 100, 100);
    //制作深灰色背景——另一种实现方式
    SSDL_RenderClear (DARK_GREY);
    //我们将有两个并排的方块
    //第一个方块：
    SSDL_SetRenderDrawColor     (RED);
    SSDL_RenderFillRect       (  0,   0, 100, 100);
    SSDL_SetRenderDrawColor (WHITE);
    SSDL_RenderTextCentered ("红色", 50, 50);      //红色方块的正中心
    //第二个方块：
    SSDL_SetRenderDrawColor (GREEN);
    SSDL_RenderFillRect (100,   0, 100, 100);
    SSDL_SetRenderDrawColor (WHITE);
    SSDL_RenderTextCentered ("绿色", 150, 50); //绿色方块的正中心
    //报告颜色数量，以此演示非居中文本
    SSDL_RenderText            ("颜色数量：", 0, 100);
    SSDL_RenderText            (2, 150, 100);    //我们展示了 2 种颜色，
    //  所以打印 "2"
    //注意 sout 的光标仍然在顶部：
    //  SSDL_RenderText* 不会使用或改变光标
    //因此 "按任意键结束" 仍然显示在屏幕顶部
    sout << "按任意键结束。\n";
    SSDL_WaitKey();
    return 0;
}
//示例 1-8 示例 1-6 的改编版，增加了标签
```

这里的图片显示了输出结果。需要注意两点：

*   `sout` 不会注意到使用 `SSDL_RenderText` 和 `SSDL_RenderTextCentered` 打印的位置；它们不会影响光标。因此 `sout` 仍然从页面顶部开始。

*   `SSDL_RenderTextCentered` 仅实现左右居中；它不处理 Y 方向的值。要使标签真正在方块中居中，我们需要计算 Y 位置或直接猜测。默认字体是 14 磅；14 的一半是 7，因此我们可以从方块在 Y 方向上的真正中心（50）减去 7，然后将 `50-7` 作为 `y` 参数传递给 `SSDL_RenderTextCentered`。如果我们在意的话。

### 练习

1. 将一些合适的文本放入你在上一节（或之前的某个示例）编写的程序中。例如，你可以让虫子的头说点什么。

2. 使用`SSDL_WaitKey`逐页打印一首长诗或长文本。使用合适的字体和字号。

3. 编造一些统计数据——通常不都是这样做的吗？——并使用`\t`字符对齐一个表格，如下所示：

    ```
    角色                    酷炫指数
    =========       ===============
    葛丽泰·嘉宝                 83%
    亨弗莱·鲍嘉                 87%
    玛丽莲·梦露                 98%
    我，如果我在                 99%
    电影里的话
    ```

4. 画一个停车标志：一个八边形，中间写上 STOP。

5. 画一个让行标志：一个倒三角形，中间写上 YIELD。

脚注 1   2   3   4   5   6   7   8   9   10   11