# 9. 编译器

本章简要介绍广泛使用的 C/C++ 和 Fortran 编译器，并提供使用它们的实用建议。

编译器是一种特殊程序，旨在将用高级语言（Fortran、C/C++ 等）编写的代码翻译成由机器指令组成的处理器“语言”。编译器的输入（在最简单的情况下）是一个包含程序文本的文件，例如 C/C++ 语言编写的文件，而编译器的输出则生成一个包含程序目标代码的二进制文件。这种形式的目标代码不适合在机器上运行，因为它还没有可执行文件格式，而且可能包含对其他程序单元（库）的非法引用。通常，一个应用程序由多个程序单元（高级语言的源代码文件）组成，并且可能使用外部目标代码库。编译器会根据源代码文件创建目标文件。链接器将创建的目标文件和外部库代码链接并组合成一个单一的应用程序可执行文件。

大多数经典的编译型语言正是按照这种方案实现的（语言实现主要意味着创建该语言的编译器）。当然，这不适用于 Java 和 .NET Framework 技术，因为它们使用虚拟机来解释它们创建的代码，也就是说，它们编译的不是可以由处理器直接执行的代码，而是将由一个称为解释器的中间程序在处理器上执行的代码。^(⁸)

现在，我们简要概述一下现代 C/C++ 编译器，仅限于考虑那些首先或多或少完全覆盖了现有 C/C++ 语言标准，其次广受好评且流行的编译器。正是由于这些原因，我们不考虑曾经非常流行的 Watcom^(⁹) 编译器和同样来自著名公司 Borland^(¹⁰) 的流行编译器。

## 9.1 GCC/MinGW

GNU C/C++ 编译器是 GNU 编译器套件（GCC）的一部分，GCC 是一组用于 C、C++、Objective-C、Fortran、Ada、Java 和 Go 的编译器，以及这些语言的库（libstdc++、![$$\ldots $$](img/541640_1_En_9_Chapter_TeX_IEq1.png)）。GCC 最初是作为 GNU 操作系统（即 Unix 系统）的编译器编写的，并且只支持 C 语言；对其他语言的支持是后来添加的。众所周知，GNU 项目由自由软件基金会（FSF）支持，该基金会根据 GNU GPL 许可证分发 GCC。

作为 GNU 项目的官方编译器，GCC 是许多 Unix 系统的默认编译器。在撰写本文时，最新版本是 2018 年 1 月 25 日发布的 GCC 7.3。

GCC 最初主要用 C 语言编写；然而，自 2012 年 8 月起，开发已转向 C++，并且 4.8 以上的编译器版本需要支持 ISO/IEC C++03 标准的 C++ 编译器才能进行汇编。

GCC 或许保持着支持的处理器架构（超过 75 种）和操作系统数量的记录。在 Windows 下，GCC 以 MinGW（Minimalist GNU for Windows）的名称被移植，我们现在就来讨论它。

GCC 的接口遵循 Unix 惯例。要编译，用户调用特定于语言的控制程序（驱动程序，C 语言用 gcc，C++ 用 g++ 等），这些程序解析命令行参数，调用相应的编译器，运行汇编器以输出文件，并在需要时调用链接器，生成最终的可执行二进制文件。每个编译器都是一个独立的程序，它读取所编译程序的源代码，并生成包含机器代码的目标文件。

MinGW 是 GCC（GNU 编译器套件）到 Windows 平台的移植。根据一些报告，目前 MinGW 的流行度（34%）几乎与 Microsoft C/C++ 编译器（36%）持平。我们认为，其原因不仅在于编译器的高质量和免费使用（Microsoft C/C++ 编译器包含在一些免费提供的产品中），还在于其易用性：MinGW 可能是唯一一个可以在短短五分钟内部署完毕，然后就可以开始编写代码的编译器——你只需要下载一个大约 45 MB（兆字节！）的存档，解压，并进行最少的设置。

还应注意，过去有一种观点认为 GCC 不会生成最快的代码；然而，最新的性能测试表明，在编译器生成的代码执行速度方面，MinGW 仅略逊于 Intel C/C++ 编译器，这是可以理解的（有趣的是，同时这些编译器本身的速度是最低的，而 Intel C/C++ 编译器是最慢的，这也是可以理解的）。作者惊喜地发现，MinGW 处理生成组合的组合任务比 Microsoft C/C++ 快约 10%。

### 9.1.1 默认安装

要进行 MinGW 编译器的传统安装，请下载一个小型 Web 安装程序，运行它，然后按照说明操作。

### 9.1.2 从源代码构建

由于其源代码是自由分发的，因此可以自行编译 MinGW。务必记住以下情况：GCC（因此也包括 MinGW）依赖于 GMP、MPFR 和 MPC 库，如果动态链接到它们，那么无论是在构建 MinGW 时，还是在使用已构建好的 MinGW 时，相应的动态库都必须位于链接器库搜索目录中。

然而，我们的任务不是教用户如何构建 MinGW——经验丰富的程序员制作的优秀构建版本可以从我们稍后将提供的许多链接中获得。感兴趣的人可以访问以下链接：[`​gcc.​gnu.​org/​wiki/​InstallingGCC`](https://gcc.gnu.org/wiki/InstallingGCC)。



### 9.1.3 简易安装

如前所述，安装 MinGW 极其简单。但选择并不容易——众多 MinGW 构建版本中该选哪个安装？官方版本和非官方版本^(¹¹)（即所谓的个人构建），林林总总不下十几种；对于经验不足的用户来说，要理解它们极其困难。

同样令人困惑的是，用户需要选择平台（Windows 32 位或 64 位）、线程模型（posix 或 win32）以及 C++ 异常处理模型（dwarf、sjlj 或 SEH）。我们不会深入细节，仅在此简要介绍这些技术在 Windows 操作系统环境下的应用。

dwarf（DW2, dwarf-2）仅适用于 32 位模式，但它在某种程度上比 sjlj（setjmp/longjmp）稍快，因为 sjlj 技术会略微拖慢程序速度，它会在每个用户函数中添加一些额外的异常处理代码，并且这些代码总是会被执行。然而，dwarf 会向可执行文件中注入额外的异常处理信息，因此与使用 sjlj 技术相比，可执行文件的体积会增大。为 sjlj 辩护一下，应该说该技术能在一定程度上与 Windows 系统库以及 Microsoft C/C++ 编译器创建的库进行交互。sjlj 无法捕获由 Microsoft C/C++ 编译器生成的代码所抛出的异常，但允许用户通过其他库抛出自己的异常，例如在 Windows API 回调中抛出异常并在 WinMain 函数中捕获（处理）的情况。另外补充一点，sjlj 同时适用于 32 位和 64 位模式。

SEH（结构化异常处理）是 Windows 的原生技术，但由于专利限制，仅适用于 64 位模式。

综上所述，我们得出结论：如果可能，请使用 SEH；否则，选择 sjlj 并尽量避免使用 dwarf。

至于线程模型，我们建议您选择 posix，因为在这种情况下生成的代码将更符合标准（win32 实现的是 Windows 线程模型）。

MinGW 项目在 2013 年后合并到了 MinGW-W64；新的构建版本可在 [`​sourceforge.​net/​projects/​mingw-w64/​files/​`](https://sourceforge.net/projects/mingw-w64/files/) 获取。打开此页面并向下滚动，您可以看到指向不同编译器版本的直接链接。根据表 9-1 的建议，您可以选择用户所需的编译器构建版本。我们只建议您不要使用 MinGW-W64 在线安装程序，因为以解压后的归档文件形式提供的编译器在安装和使用上都方便得多。旧的构建版本可以从 [`​sourceforge.​net/​projects/​mingwbuilds/​files/​`](https://sourceforge.net/projects/mingwbuilds/files/) 下载，其目录结构如图 9-1 所示。

我们再次提醒您，可以通过提供的链接下载编译器，它是一个独立的 7z 归档文件，文件名中可能包含表示构建编号的 *'rev'* 后缀。构建编号越高，编译器版本越新。

设置编译器极其简单（对于 32 位版本的编译器，将 64 改为 32）：将归档文件解压到目录 *D:\Programs\mingw64*。包含编译器可执行文件的目录路径 *D:\Programs\mingw64\bin* 需要添加到 *PATH* 系统变量中（最好在控制台中操作）。

![](img/541640_1_En_9_Fig1_HTML.png)

一个图像预览窗口的截图，显示了外部二进制包和主机 Windows 文件夹的路径。其下方列出了从 min g w dash sources 到 host dash o s x 的文件夹。

图 9-1

MinGW 和 MSYS 目录树

表 9-1

MinGW 编译器选项

|   | 线程模型 | 异常处理模型 |
| --- | --- | --- |
| 操作系统位数 | posix | win32 | dwarf | sjlj | seh |
| **32**： x32, i686 | 是 | 是 | 是 | 是 | **否** |
| **64**： x64, x86_64 | 是 | 是 | **否** | 是 | 是 |

接下来，与 MSYS 的情况类似，您需要创建一个批处理文件 *mingw481.bat* 来启动 MinGW：

```
@echo off
set PATH=%~d0\Programs\mingw64-4.8.1\bin;%PATH%
```

并将此文件放置在 *Programs\bin* 目录中。

注意

由于通常需要手头有不同版本的编译器，我们建议您将不同版本的 MinGW 编译器归档文件解压到类似 *mingw64-x.x.x* 的文件夹中，其中 *x* *.* *x* *.* *x* 代表编译器版本。

例如，对于 *mingw64-8.1.0* 版本，我们在 *Programs* *\* *bin* 文件夹中创建一个批处理文件 *mingw81.bat*：

```
@echo off
set PATH=%~d0\Programs\mingw64-8.1.0\bin;%PATH%
```

注意

如果您尝试通过 Windows 资源管理器运行由 MinGW 编译器创建的可执行文件，可能会收到关于缺少某些 dll 的错误消息。如果省略了步骤 2，就会发生这种情况。错误的原因在于这些 dll 正好位于 *D:\Programs\mingw64\bin* 目录中。

然而，即使这些库可用，从资源管理器下运行控制台（无图形界面）程序也没有意义——会打开一个命令行窗口来执行程序，程序执行完毕后窗口会立即关闭，因此几乎无法查看和阅读任何内容。这算是 Windows 开发者一种独特的幽默感。

还有一些由爱好者维护的更新版本 MinGW 的优秀构建版本。它们都以归档文件形式分发，无需安装。

可以从 [`​winlibs.​com`](https://winlibs.com) 下载各种组合的新版本 MinGW 构建版本。

```
UCRT 运行时
GCC 12.2.0 + LLVM/Clang/LLD/LLDB 15.0.7 + MinGW-w64 10.0.0 (UCRT)
- 发布版 4   (最新)
Win32: 7-Zip 归档文件* | Zip 归档文件   -   不含
LLVM/Clang/LLD/LLDB: 7-Zip 归档文件* | Zip 归档文件
Win64: 7-Zip 归档文件* | Zip 归档文件   -   不含
LLVM/Clang/LLD/LLDB: 7-Zip 归档文件* | Zip 归档文件
MSVCRT 运行时
GCC 12.2.0 + LLVM/Clang/LLD/LLDB 15.0.7 + MinGW-w64 10.0.0 (MSVCRT)
- 发布版 4   (最新)
Win32: 7-Zip 归档文件* | Zip 归档文件   -   不含
LLVM/Clang/LLD/LLDB: 7-Zip 归档文件* | Zip 归档文件
Win64: 7-Zip 归档文件* | Zip 归档文件   -   不含
LLVM/Clang/LLD/LLDB: 7-Zip 归档文件* | Zip 归档文件
```

您也可以从 [`​github.​com/​niXman/​mingw-builds-binaries/​releases`](https://github.com/niXman/mingw-builds-binaries/releases) 下载新的 MinGW 构建版本。

```
x86_64-12.2.0-release-posix-seh-msvcrt-rt_v10-rev2.7z 68.1 MB
x86_64-12.2.0-release-posix-seh-ucrt-rt_v10-rev2.7z   68 MB
```

Stephan T. Lavavej，微软首席软件开发工程师，负责维护 Visual Studio 的 C++ 标准库实现，他在其个人网站 [`​nuwen.​net/​mingw.​html`](https://nuwen.net/mingw.html) 上维护着自己的 MinGW 构建版本，他将其发音为“noo-when”：

> 我的 MinGW 发行版（“distro”）是 x64 原生版本，目前包含 GCC 11.2.0 和 Boost 1.77.0。*mingw-18.0.exe* (96.9 MB)：这是一个自解压归档文件。安装极其简单；请参阅下面的如何安装部分。*mingw-18.0-without-git.exe* (49.3 MB)：如果您已经安装了 git，这个文件更小。我的构建脚本可在 GitHub 上获取，并且也存储在发行版本身中。

安装他的构建版本很容易——只需将其解压到 *Programs\bin* 目录即可。

最后，这里有一个 *mingw_all.bat* 批处理文件，它可以在 ConEmu 命令行模拟器的多个标签页中同时运行不同版本的 MinGW 编译器，并在其中一个标签页中运行 Far 文件管理器（图 6-4）：



```
@echo off
set "C++FILES=C:\User\C++"
start %~d0\Programs\ConEmu-221218\ConEmu64.exe /cmd
@%~dp0\c++_startfile.txt
REM 调试时请关闭下一行
REM 发布时请开启下一行
REM exit
```

*c++_startfile.txt* 文件与 *mingw_all* *.* *bat* 一样，位于 *Programs\bin* 目录中，内容如下：

```
>cmd /k "color 70 && RenameTab 11.2.0/nuwen.net && mingw-nw.bat &&
PROMPT=$E32mgcc 11.2.0/nuwen.net@$E\$E[92m$P$E[90m
$_$E[90m$$$E[m && chcp 65001 > nul && cd /d ++FILES%"
cmd /k "color 02 && RenameTab 12.2.0/niXman && mingw12.bat &&
PROMPT=$E[32mgcc 12.2.0/niXman@$E\$E[92m$P$E[90m$_$E[90m$ $$E[m
&& chcp 65001 > nul && cd /d %C++FILES%"
cmd /k "color 0A && RenameTab 12.2.0/winlibs.com &&
mingw12-winlibs.bat && PROMPT=$E[32mgcc
12.2.0/winlibs.com@$E\$E[92m$P$E[90m$ _$E[90m$$$E[m && chcp 65001
> nul && cd /d %C++FILES%"
cmd /k "color 09 && RenameTab 8.1.0/niXman && mingw81.bat &&
PROMPT=$E[32mgcc 8.1.0/niXman@$E\$E[92m$P$E[90m$_$E[90m$ $$E[m &&
chcp 65001 > nul && cd /d %C++FILES%"
cmd /k "color 00 && RenameTab Far Manager && Far.bat &&
PROMPT=$E[32mFar Manager@$E\$E[92m$P$E[90m$_$E[90m$$$E[m && chcp
65001 > nul && cd /d %C++FILES%"
```

*Far.bat* 文件（当然位于 *Programs* *\* *bin* 文件夹中）内容如下：

```
@echo off
call %~d0\Programs\Far30b5577_x64\Far.exe
exit
```

## 9.2 Microsoft C/C++ 优化编译器

Microsoft C/C++ 优化编译器是 Windows 操作系统上最流行的编译器之一，考虑到微软本身就是 Windows 的开发者，这并不令人意外。它是一款商业软件，不过也可以作为某些功能受限产品的一部分免费使用（据我们所知，在这些产品中，编译器本身的功能与商业版本相同）。

注意

关于编译器的一个常见误解是，用户会将编译器与开发环境混为一谈。例如，当被问及“你使用什么编译器？”时，答案往往是“Visual Studio”、“Visual C++”或“Code::Blocks”，具体取决于个人偏好。我们再次提醒您，编译器是一个命令行工具，根本没有可视化界面。

大多数用户主要接触的是 Microsoft C/C++ 优化编译器。该编译器的原型基于 Lattice C，早在 1983 年就以 Microsoft C 1.0 的名称发布，并且当然是 16 位的。从迄今为止流行的 32 位版本开始，其后续演进过程可参见表 A-1（在某个阶段，微软发布了一系列 Quick 产品，似乎是为了与 Borland 的 Turbo 产品竞争，其中包括集成了相同 Microsoft C 编译器的 QuickC 集成环境；它们都是 16 位的）。

注意

需要指出的是，存在一些术语上的随意性：人们常常在提及 Microsoft C/C++ 编译器时说成或写成“Visual C++ 编译器”，这并不准确。当涉及到版本时，情况就更加混乱了。微软自身也因其不一致性而加剧了这种混乱（例如，有经验的开发者会记得 WinAPI 函数命名的情况）。为避免混淆，请参考编译器版本，而非产品版本。

Microsoft C/C++ 编译器的可执行文件是 *cl.exe* 。更准确地说，这并非编译器本身，而是一个控制编译器和链接器的驱动程序工具。我们引用官方文档并做一些说明 [[12]：

> 你只能从 Visual Studio 开发者命令提示符启动此工具。你不能从系统命令提示符或文件资源管理器启动它。有关更多信息，请参阅从命令行使用 MSVC 工具集。
> 
> 编译器生成通用对象文件格式 (COFF) 的目标 (*.obj* ) 文件。链接器生成可执行 (*.exe* ) 文件或动态链接库 (DLL)。
> 
> 所有编译器选项都区分大小写。你可以使用正斜杠 (*/* ) 或短横线 (*-* ) 来指定编译器选项。
> 
> 要仅编译而不链接，请使用 */c* 选项。

注意

*   你不仅可以从 Visual Studio 开发者命令提示符启动 *cl.exe* 。你还可以使用 EWDK 从系统命令提示符启动它。完全不需要 Visual Studio，因为 MSVC 工具集包含在 EWDK 中。

*   链接器不仅生成可执行 (*.exe* ) 文件或动态链接库 (DLL)，还会生成驱动程序 (*.sys* ) 文件。



### 9.2.1 默认安装

尽管看似简单（下载并安装），但安装 Microsoft C/C++ 编译器的过程并不容易，因为你必须做出选择。

长期以来，可以通过安装以下三种产品之一来使用 Microsoft 编译器：Windows SDK、Windows DDK 和 Microsoft Visual Studio。由于大多数情况下，用户面对的是 Microsoft Visual Studio 集成开发环境（**IDE**）的各种版本，该环境包含编译器、高级代码编辑器、调试器，以及![$$\ldots $$](img/541640_1_En_9_Chapter_TeX_IEq2.png)大量普通用户不需要的垃圾（我们对 Visual Studio 支持的其他语言以及数据库支持或 .NET Framework 等技术不感兴趣）^(¹²)，因此我们先讨论前两个包。

从版本 8 开始，Windows SDK 不再附带完整的命令行构建环境。编译器和构建环境必须单独安装。

最新版本的 Windows DDK（现在称为 Windows 驱动程序工具包，WDK）需要 Visual Studio 和 Windows SDK。

Visual Studio 是一款商业产品，有多个版本，例如 Standard、Professional 和 Team System，但 Visual Studio Express 是免费的（功能有所减少，但 C/C++ 编译器不受限制）。从 Visual Studio 2015 版本开始，情况发生了变化；现在该产品有三个版本：免费的 Community 版（包含所有 Express 版本）、适用于小型项目的付费 Professional 版以及适用于大型项目的 Enterprise 版。

请注意，Visual Studio 2015 发行版“重达”3.8 GB，其安装过程并非总是一帆风顺（例如，即使你将 Visual Studio 安装到某个驱动器（如 *D:\*），安装程序也一定会在 *C:\* 驱动器上要求几 GB 的可用空间）。如果你的网络速度较慢，那么在线安装选项可能更适合你。

2017 年发布的 Visual Studio 2017 安装时已需要约 7.5 GB 空间，并且不断有错误修复发布（最新版本是 2018 年 3 月 5 日发布的 15.6.0）。

无论如何，你都必须下载数 GB 的数据。一个自然的问题出现了：为什么为了安装一个 C++ 编译器，实际上需要做出如此大的牺牲？有没有更简单的安装方法？

事实上，近年来情况开始好转——微软终于意识到了这种局面的不足。2015 年，一款名为 Microsoft Visual C++ Build Tools 2015 的新产品发布，它是一套用于构建 Windows 桌面版 C++ 应用程序和库的工具（包括 C++ 编译器、链接器和其他辅助工具、库和头文件、构建脚本以及各种版本的 Windows SDK，尽管后者也可以不安装），而无需安装 Visual Studio。该产品已可以从公司网站以 3 MB 的 Web 安装程序形式下载。当然，在线安装选项不适合在多台计算机上安装。对于离线安装，下载的 Web 安装程序必须使用 */layout* 参数运行——在这种情况下，安装程序会将所有必要组件下载到指定目录，以便后续使用 */NoWeb* 参数在离线模式下安装。下载文件的总大小约为 1.7 GB。请注意，该产品具有命令行界面——它不包含任何可视化开发环境，甚至没有简单的代码编辑器。

注意

我们提请读者注意，微软网站积极推广免费的 Visual Studio Code，它是跨平台的——可以在 Linux、Mac OS X 或 Windows 上使用，但该产品只是一个高级源代码编辑器，根本不包含 C/C++ 编译器！同样值得注意的是，该编辑器基于著名的 Atom 编辑器，并且并不轻量：其可执行文件大小约为 100 MB。

随着 Visual Studio 2017 的发布，安装 C/C++ 编译器又多了一个选项——现在 Visual Studio Web 安装程序允许你选择以最低配置（可以这么说）安装 C/C++ 编译器；下载文件的大小约为 300–400 MB。

安装 Microsoft Visual Studio 时，还会安装一组用于从命令行编译和构建 C/C++ 项目的命令提示符快捷方式。表 9-2 针对 Visual Studio 2010 和 Visual Studio 2015 版本给出了它们的简要说明（标有星号的项目仅执行编译）。

需要注意的是，微软最近一直在积极推广新的 *MSBuild* 构建系统，试图取代传统的 *nmake* 构建工具。^(¹³)

表 9-2 Visual Studio 命令提示符快捷方式

| 产品 | 命令行快捷方式名称 |
| --- | --- |
| Visual Studio 2015 | VS2015 开发人员命令提示符![$${ }^{*}$$](img/541640_1_En_9_Chapter_TeX_IEq3.png) |
|   | VS2015 MSBuild 命令提示符 |
|   | VS2015 x86 本机工具命令提示符 |
|   | VS2015 x64 本机工具命令提示符 |
|   | VS2015 x86 x64 交叉工具命令提示符 |
|   | VS2015 x64 x86 交叉工具命令提示符 |
| VS 2010 | Visual Studio 命令提示符 (2010) |
|   | Visual Studio x64 Win64 命令提示符 (2010) |



### 9.2.2 使用 EWDK 轻松安装（无需 Visual Studio）

根据微软网站的说法，考虑到为拥有大量开发人员的组织单独安装 Visual Studio 2015 和 WDK 的成本（人力成本）很高，他们发布了一个特殊版本的 Windows 驱动程序套件 (WDK)，称为企业版 Windows 驱动程序套件 (Enterprise WDK)，^((14))，它基于 Visual Studio 2015 企业版、WDK 和 Windows SDK。企业版 WDK 也不包含可视化开发环境——仅提供命令行界面。企业版 WDK 的第一个版本包括：

*   Visual Studio 构建工具，来自 Visual Studio 构建版本 14.00.24720.0 (VS 2015 Update 1) 的 C/C++ 编译器、链接器和对象库 (lib)
*   Windows SDK 构建版本 10586.13
*   .NET Framework 4.6 SDK 构建版本 10586.13
*   Windows 驱动程序开发套件构建版本 10586.0

因此，企业版 WDK 包含了构建驱动程序和基本测试 Win32 应用程序所需的一切。该产品的安装非常简单——与既定目标一致，它以单个 *zip* 文件的形式提供，您只需解压缩并以管理员身份运行安装脚本即可。

后来，企业版 WDK 也进行了重大更新——从版本 1709 开始，该软件包现在以巨大的 ISO 文件形式提供，大小约为 5.4 GB，并且无需安装；只需进行简单的配置即可。在该产品发布时（2018 年），尽管需要下载 5.4 GB 的数据，但这个软件包提供了安装所述编译器的最简单方法；不幸的是，到目前为止，文件大小已经增长了三倍左右；我们将如下所述介绍这种方法。

表 9-3

企业版 Windows 驱动程序套件 (EWDK) 下载

|   |   |   | Visual Studio |   |   |   |
| --- | --- | --- | --- | --- | --- | --- |
|   |   |   | 构建工具 |   |   |   |
| --- | --- | --- | --- | --- | --- | --- |
| # | 操作系统版本 | EWDK 版本 | 版本 | 大小 (GB) | 格式 | 链接 |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Windows 10 | 1607 | VS 2015, 2015 | 1.8 | zip | [17] |
| 2 | Windows 10 | 1703 | VS 2015, 2015 | 1.9 | zip | [17] |
| 3 | Windows 10 | 1709 | VS 2017, 15.2 | 7.3 | ISO | [18] |
| 4 | Windows 10 | 1709 | VS 2017, 15.4 | 5.3 | ISO | [18] |
| 5 | Windows 10 | 1709 | VS 2017, 15.6 | 5.5 | ISO | [18] |
| 6 | Windows 10 | 1803 | VS 2017, 15.6 | 5.6 | ISO | [18] |
| 7 | Windows 10 | 1803 | VS 2017, 15.7 | 8.4 | ISO | [18] |
| 8 | Windows 10 | 1809 | VS 2017, 15.8 | 12.7 | ISO | [18] |
| 9 | Windows 10 | 1809 | VS 2017, 15.8.9 | 12.7 | ISO | [18] |
| 10 | Windows 10 | 1903 | VS 2019, 16.0 | 12.4 | ISO | [19] |
| 11 | Windows 10 | 2004 | VS 2019, 16.7 | 12.3 | ISO | [19] |
| 12 | Windows Server 2022 |   | VS 2019, 16.9.2 | 15.7 | ISO | [19] |
| 13 | Windows 11 | 21H2 | VS 2019, 16.9.2 | 16.0 | ISO | [20] |
|   |   |   | VS 2019, 16.11.10 |   |   |   |
| 14 | Windows 11 | 22H2 | VS 2022, 17.1.5 | 15.8 | ISO | [21] |

**企业版 Windows 驱动程序套件 (EWDK) 下载**：当前版本的 EWDK 可以从微软官方网站 [16] 下载。先前版本的链接见表 9-3。

我们建议将 *zip* 版本的 EWDK 解压到一个文件夹中，例如 `Programs\EWDK-vxxx`。ISO 版本的工具包处理方式略有不同：必须将此 ISO 文件挂载为虚拟 DVD 磁盘。Windows 10 的资源管理器可以自行挂载此类文件，但 Windows 7 的资源管理器不能。有时，资源管理器用于挂载 ISO 文件的上下文菜单项会被其他软件（例如，解压软件或 UltraISO）拦截，这时使用第三方挂载工具会很有用。这类软件中最好的是 WinCDEmu ([`​wincdemu.​sysprogs.​org`](https://wincdemu.sysprogs.org))，它是一个开源 CD/DVD/BD 模拟器，可在从 XP 到 Windows 10 的 32 位和 64 位 Windows 版本上运行。

在 Windows 7 下使用 WinCDEmu 或此类软件挂载 ISO 文件需要管理员权限。但是，这里有一种不需要此限制的变通方法。为此，应将 ISO 文件的内容提取到某个目录中，例如 `Programs\EWDK-vxxx`。然后，应使用 *subst* 命令将此文件夹挂载为磁盘：

```
subst X: D:\Programs\EWDK-vxxx
```

注意

请注意，在这种情况下，提取的内容可以被编辑，这提供了一些额外的灵活性。

**减小 EWDK 大小**：不幸的是，EWDK 过于庞大。此外，如果您只需要与 C/C++ 编译器相关的内容，那么 EWDK 可以大大简化。如果您打算编写仅针对一个处理器平台（例如 Intel）的代码，则 EWDK 的大小可以减小到 5.5 GB；我们现在将更详细地讨论这一点。

在以下示例中，EWDK 挂载在驱动器 *F:* 上。使用 *ncdu* 实用程序，让我们从占用磁盘空间的角度检查 EWDK 的目录结构。

```
--- /f -------------------------------------------------------------
15.7 GiB [#########################] /Program Files
228.0 KiB [                         ]  LICENSE.rtf
12.0 KiB [                         ] /Utilities
10.0 KiB [                         ] /BuildEnv
2.0 KiB [                         ]  LaunchBuildEnv.cmd
2.0 KiB [                         ]  Version.txt
```

```
--- /f/Program Files -----------------------------------------------
12.6 GiB [#########################] /Microsoft Visual Studio
3.0 GiB [######                   ] /Windows Kits
45.3 MiB [                         ] /Reference Assemblies
28.2 MiB [                         ] /Microsoft SDKs
2.1 MiB [                         ]  ucrtbased.dll
24.0 KiB [                         ] /Microsoft
```

```
--- /f/Program Files/Microsoft Visual Studio/2022/BuildTools/VC/Tools
10.8 GiB [#########################] /MSVC
104.9 MiB [                         ] /Llvm
```

```
--- /f/Program Files/Microsoft
Visual Studio/2022/BuildTools/VC/Tools/MSVC/14.31.31103 ---------------
6.2 GiB [#########################] /lib
4.1 GiB [################         ] /atlmfc
388.0 MiB [#                        ] /bin
18.3 MiB [                         ] /include
5.5 MiB [                         ] /crt
90.0 KiB [                         ] /Auxiliary
```

缩写 *atlmfc* 指的是微软开发的 Active Template Library (ATL) 和 Microsoft Foundation Classes (MFC) 软件包。例如，ATL 是一组 C++ 模板类，用于简化 COM 组件（COM 对象、OLE 自动化服务器和 ActiveX 控件）的编写。MFC 旨在创建 Windows GUI 应用程序，由许多 C++ 类组成。这些软件包传统上包含在 Visual Studio 中。

当然，这两个库都与 C++ 标准无关，并且专门用于 Windows。此外，这些库并不十分流行——例如，微软自己的产品 Microsoft Word 以及 Microsoft Office 套件的其他组件，完全没有使用 MFC 库！



通过排除*atlmfc*文件夹的复制，我们可以将复制文件的大小减少 4.1 GB。幸运的是，*robocopy*工具可以指定不应复制的文件夹：

```
robocopy SOURCE DEST /mir /xd path_or_folder_to_exclude
```

如果你想排除复制文件夹`"F:\Program Files\Microsoft Visual Studio\2022\BuildTools\VC\Tools\MSVC\14.31 .31103\atlmfc\"`，那么你可能会输入

![](img/541640_1_En_9_Figaaa_HTML.png)

一张图像预览窗口的截图显示了 robocopy F 路径，包含总计、已复制、已跳过、不匹配、失败和额外等列。这些值对应目录、文件、字节、时间、速度以及结束日期和时间。

如你所见，尽管指定了不复制该文件夹的选项，该工具还是复制了整个目录树。*robocopy*速度极快，但不幸的是，使用此工具时需要极高的精确度。请注意排除路径中的尾部反斜杠；一旦我们将其移除，工具就能按预期工作：

![](img/541640_1_En_9_Figaab_HTML.png)

一张图像预览窗口的截图显示了 robocopy F 路径，包含总计、已复制、已跳过、不匹配、失败和额外等列。这些值对应目录、文件、字节、时间、速度以及结束日期和时间。

要排除一个文件夹不被复制，你可以只指定其名称，而不是该文件夹的完整路径：无需指定`F:\Program Files\Microsoft Visual Studio\2022\BuildTools\VC\Tools\MSVC\14.31.31103\atlmfc`，你可以指定*atlmfc*，在这种情况下结果是一样的：

![](img/541640_1_En_9_Figaac_HTML.png)

一张图像预览窗口的截图显示了 robocopy F 路径反斜杠 J 冒号反斜杠 Programs 反斜杠 E W D K 反斜杠斜杠 m i r 斜杠 x d a t l m f c，包含总计、已复制、已跳过、不匹配、失败和额外等列。

注意

需要记住的是，如果在复制时仅指定文件夹名称进行排除，那么被复制文件夹目录树中所有同名的文件夹都将从复制列表中排除。

以下是复制到格式化为 NTFS 文件系统的 U 盘时的详细信息：请注意复制时间。

![](img/541640_1_En_9_Figaad_HTML.png)

一张表格的截图，包含总计、已复制、已跳过、不匹配、失败和额外等列。这些值对应目录、文件、字节、时间、速度以及结束日期和时间。

现在，我们可以使用*subst*工具将包含 EWDK 文件的目录挂载为虚拟驱动器。请注意，这完全不需要管理员权限！

```
subst X: J:\Programs\EWDK
```

```
D:\Users\John>X:
X:\>dir
Volume in drive X is DATA
Volume Serial Number is 5E81-8465
Directory of X:\
04/05/2023  12:36 PM              .
04/05/2023  12:36 PM              ..
08/06/2022  04:57 AM              BuildEnv
08/06/2022  04:52 AM                52 LaunchBuildEnv.cmd
08/06/2022  04:52 AM           231,551 LICENSE.rtf
08/06/2022  04:57 AM              Program Files
08/06/2022  04:57 AM              Utilities
08/06/2022  04:52 AM                38 Version.txt
3 File(s)        231,641 bytes
5 Dir(s)  66,801,131,520 bytes free
X:\>
```

最后，请注意，如果你仅为（例如）Intel 处理器开发程序，那么你也可以移除对其他架构处理器的支持：*Arm*、*Arm64*、*Arm64ec*和*CHPE*。结果，包的大小将减少到 5.484 GB，也就是说可以节省 10 GB。相应的命令如下所示。我们将优化后的目录树复制到*Programs\EWDK_COMPACT*目录：

![](img/541640_1_En_9_Figaae_HTML.png)

一张表格，包含总计、已复制、已跳过、不匹配、失败和额外等列。这些值对应目录、文件、字节、时间、速度以及结束日期和时间。

现在再次给出复制到 U 盘时的详细信息，这次 U 盘格式化为 exFAT 文件系统：复制时间增加了，而只复制了大约 5.5 GB 的数据。

![](img/541640_1_En_9_Figaaf_HTML.png)

一张来自 C 和 E 文件夹路径的表格，包含总计、已复制、已跳过、不匹配、失败和额外等列。这些值对应目录、文件、字节和时间。

再次挂载包含优化后 EWDK 的文件夹，将其挂载为磁盘，然后开始工作：

```
C:\Users\John>subst X: E:\Programs\EWDK_COMPACT
```

### 9.2.3 将 Microsoft C/C++编译器与 EWDK 结合使用

将 Microsoft C/C++编译器与 EWDK 结合使用相当简单；只需创建包含以下内容的批处理文件*vc.bat*：

![](img/541640_1_En_9_Figaag_HTML.png)

一张图像预览窗口的截图，第 1 行包含 echo off，第 12 行包含 set open quotes L I B = % W D K L I B % back slash u c r t back slash x % VER % semicolon % W D K L I B % back slash u m back slash x % VER % semicolon % L I B % close quotes。

并将其放入*Programs\bin*目录。要使用，请在命令行上执行以下命令：

```
E:\User\C++>Programs\bin\vc[.bat] 32 | 64
```

接下来，你可以使用 C/C++编译器：

```
E:\User\C++>vc 64
**********************************************************************
** Visual Studio 2022 Developer Command Prompt v17.1.5
** Copyright (c) 2022 Microsoft Corporation
**********************************************************************
[vcvarsall.bat] Environment initialized for: ’x64’
E:\User\C++>cl
Microsoft (R) C/C++ Optimizing Compiler Version 19.31.31107 for x64
Copyright (C) Microsoft Corporation.  All rights reserved.
usage: cl [ option... ] filename... [ /link linkoption... ]
```

或 Microsoft 宏汇编器：

```
E:\User\Asm>ml | ml64
```

```
E:\User\Asm>ml64
Microsoft (R) Macro Assembler (x64) Version 14.31.31107.0
Copyright (C) Microsoft Corporation.  All rights reserved.
usage: ML64 [ options ] filelist [ /link linkoptions]
Run "ML64 /help" or "ML64 /?" for more info
```



### 9.2.4 Microsoft C/C++ 编译器选项

C/C++ 编译器选项既可以通过开发环境（IDE）设置，也可以在命令行上设置。在第一种情况下，编译器选项是针对每个项目，通过“属性页”对话框进行设置的。在左窗格中，选择“配置属性”、“C/C++”，然后选择“编译器选项”。每个编译器选项都有详细的使用说明（提示）。对于命令行，*cl.exe* 编译器选项可以通过三种方式设置：

*   直接在命令行上
*   通过辅助命令文件
*   通过环境变量 *CL*

每次调用 *CL* 命令时，都会使用在 *CL* 环境变量中定义的选项。如果在 *CL* 环境变量中或直接在命令行上使用了命令文件，则会使用该命令文件中定义的选项。与命令行或 *CL* 环境变量不同，命令文件可以包含多行选项和文件名。

编译器选项按“从左到右”的顺序处理，如果发生冲突，则最近（最靠右）的选项优先。*CL* 环境变量在命令行选项之前解析，如果发生冲突，则命令行选项优先。

调用 *CL* 命令的语法为：

```
CL [option...] file... [option | file ]... [lib...]
[@command-file] [/link link-opt...]
```

表 9-4 描述了 *CL* 命令选项。

您可以指定任意数量的选项、文件名和库，但命令行上的字符数不应超过 1024——此限制由操作系统施加。

***C****L*** `命令文件`：命令文件是一个文本文件，包含许多可以直接在命令行上或通过 *CL* 环境变量设置的选项和文件名。在 *CL* 环境变量或命令行中指定的命令文件被视为一个参数。如前所述，命令文件可以包含多行选项和文件名，这在命令行或 *CL* 环境变量中是不可能的。

命令文件中的选项和文件名根据命令文件名在 *CL* 环境变量或命令行中的位置进行解析。但是，如果在命令文件中遇到 */link* 选项，则该行上所有剩余的选项都会传递给链接器。命令文件中后续行上的选项以及命令文件之后的命令行选项都被视为编译器选项。

表 9-4

*CL* 命令行选项

| **字段** | **含义** |
| --- | --- |
| `option` | 一个或多个 *CL* 选项。所有选项都适用于所有指定的源代码文件。选项使用正斜杠 *’/’* 或连字符 *’-’* 指定。如果某个选项带有参数，则应在文档中说明选项和参数之间是否要留空格。除 */HELP* 外，选项名称区分大小写。您还可以从文档中了解 *CL* 选项的顺序。 |
| `file` | 一个或多个源代码文件、对象（*.obj*）文件或库的名称。*CL* 编译源代码文件，并将对象文件和库的名称传递给链接器。 |
| `lib` | 一个或多个库文件的名称。*CL* 将这些名称传递给链接器。 |
| `command-file` | 包含许多选项和文件名的文件。详细信息将在后面描述。 |
| `link-opt` | 一个或多个链接器选项。*CL* 将这些选项传递给链接器。 |

命令文件不得包含 *CL* 命令本身。每个选项必须位于一行内——您不能使用反斜杠字符 *’\’* 将一个选项分成两行。

命令文件通过其名称前的 *’@’* 来识别。您可以使用绝对路径和相对路径。

例如，如果文件 *COMFILE* 中包含以下选项集：

```
/Og /link LIBC.LIB
```

并发出以下命令：

```
CL /Ob2 @COMFILE MYAPP.C
```

那么 *CL* 命令的最终形式将如下所示：

```
CL /Ob2 /Og MYAPP.C /link LIBC.LIB
```

需要注意的是，命令行选项和命令文件可以有效地结合使用。

***C****L*** `命令的环境变量`：除了众所周知的 *INCLUDE*、*LIB* 和 *LIBPATH* 之外，*CL* 命令还会使用环境变量 *CL* 和 *_CL_*（如果它们已定义）。在这种情况下，处理过程中，在 *CL* 环境变量中定义的选项和参数会放在前面，而在 *_CL_* 环境变量中定义的选项和参数会放在命令行上指定的参数之后。

环境变量 *CL* 或 *_CL_* 的设置方式如下：

```
SET CL=[[option] ... [file] ...] [/link link-opt ...]
SET _CL_=[[option] ... [file] ...] [/link link-opt ...]
```

*CL* 和 *_CL_* 变量的选项和参数与编译器的选项相同。

这些环境变量可用于设置最常用的文件和选项。*CL* 和 *_CL_* 变量也限制为 1024 个字符（命令行输入限制）。

您不能使用 */D* 选项通过等号 *’=’* 来定义字符。可以使用井号 *’#’* 代替等号。因此，您可以使用 *CL* 或 *_CL_* 环境变量来定义具有显式值的预处理器常量，例如，要定义 *DEBUG=1*，请使用 */* *DDEBUG* *#1*。

以下是使用 *CL* 环境变量的示例：

```
SET CL=/Zp2 /Ox /I\INCLUDE\MYINCLS \LIB\BINMODE.OBJ
```

如果现在我们输入命令

```
CL INPUT.C
```

在命令行上，生成的命令将是

```
CL /Zp2 /Ox /I\INCLUDE\MYINCLS \LIB\BINMODE.OBJ INPUT.C
```

在以下示例中，一个简单的命令 *CL* 将编译源文件 *FILE1.c* 和 *FILE2* *.* *c*，然后链接对象文件 *FILE1* *.* *obj*、*FILE2* *.* *obj* 和 *FILE3.obj*：

```
SET CL=FILE1.C FILE2.C
SET_CL_=FILE3.OBJ
CL
```

通过在命令行上运行以下命令也可以达到同样的效果：

```
CL FILE1.C FILE2.C FILE3.OBJ
```

注意

在某些情况下，无法直接在命令行上设置编译器选项（例如，在使用新的 *MSBuild* 构建实用程序构建驱动程序或其他 Visual Studio 项目时）。在这种情况下，唯一（几乎）的出路是使用命令 *CL* [11 ] 的环境变量。



### 9.2.5 在 EWDK 中使用 MSBuild

在第 4.2.3 节（第 27 页）中，我们已描述了 MSBuild 的使用方法，该方法与安装方式无关。现在我们将详细说明使用此实用程序的细节。已安装 Visual Studio 的用户可以直接从 Visual Studio 开始菜单启动相应的命令行，但此处由于我们描述的是不使用 Visual Studio 的工作方式，因此将解释如何使用 EWDK 来使用 MSBuild 实用程序。

将 EWDK ISO 磁盘或文件夹 *Programs\EWDK_COMPACT*（*Programs\EWDK*）挂载到虚拟磁盘（例如 X:）后，我们有两种选择：

1.  如果要编译标准 C/C++ 语言编写的程序，则运行我们编写的 *vc.bat* 文件并进行工作。

2.  如果需要使用 MSBuild 实用程序，则执行以下指令。

根据微软的说法，我们应该在挂载了 EWDK 磁盘或文件夹的磁盘根目录下运行 *LaunchBuildEnv.cmd* 来启动构建环境（命令行）[22]。在内部，*LaunchBuildEnv.cmd* 会根据其命令行参数调用另一个批处理脚本 *BuildEnv\SetupBuildEnv.cmd*。需要注意的是，微软对 LaunchBuildEnv.cmd 命令的参数只字未提：实际上它根本没有参数。默认情况下（不带任何参数），会启动一个 32 位构建环境；要运行 64 位环境，应执行：

```
LaunchBuildEnv.cmd amd64
```

参数集包括值 *'x86'*、*'x86_amd64'*、*'amd64'*、*'x86_arm'*、*'x86_arm64'* 以及一个空字符串（此为默认值，等同于 *'x86'*，即 32 位环境）。

现在可以从这个构建环境中运行 MSBuild；让我们更详细地考虑如何使用这个实用程序。正如我们所说，构建过程由以下命令启动：

```
Msbuild Project.vcxproj /p:Configuration=[Release | Debug]
/p:Platform=[arm | Win32 | x64]
```

有时会缺少一些参数来成功构建项目。对于这种情况，微软建议使用所谓的 *.rsp*（响应）文件 [23]：

> 响应（*.rsp*）文件是包含 MSBuild.exe 命令行开关的文本文件。每个开关可以单独一行，也可以所有开关放在一行。注释行以 *#* 符号开头。*@* 开关用于将另一个响应文件传递给 MSBuild.exe。

还有一个所谓的*自动响应*文件 *MSBuild.rsp*，位于 MSBuild.exe 所在的同一目录中。可以编辑此文件以包含 MSBuild.exe 的通用（默认）命令行参数。这些参数将应用于所有正在构建的解决方案和项目。

从版本 15.6 及更高版本开始，MSBuild 会在项目的父目录中搜索 `Directory.Build.rsp` 文件。此文件中的设置将应用于父目录中的所有项目。

注意

如果在某些 MSBuild 调用情况下，由于某些原因不希望使用这些文件（*MSBuild.rsp* 和 `Directory.Build.rsp`），则应使用 *noAutoResponse* 命令行开关。其他通过命令行上的 *@* 符号显式包含的响应文件将按常规方式处理。

```
Msbuild Solution.sln /p:Configuration=Release /p:Platform=x64
@File.rsp
```

表 9-5

平台工具集值

| **Visual Studio 版本** | **平台工具集值** |
| --- | --- |
| Visual Studio .NET 2002 | Platform Toolset = *'v70'* |
| Visual Studio .NET 2003 | Platform Toolset = *'v71'* |
| Visual Studio 2005 | Platform Toolset = *'v80'* |
| Visual Studio 2008 | Platform Toolset = *'v90'* |
| Visual Studio 2010 | Platform Toolset = *'v100'* |
| Visual Studio 2012 | Platform Toolset = *'v110'* |
| Visual Studio 2013 | Platform Toolset = *'v120'* |
| Visual Studio 2015 | Platform Toolset = *'v140'* |
| Visual Studio 2017 | Platform Toolset = *'v141'* |
| Visual Studio 2019 | Platform Toolset = *'v142'* |
| Visual Studio 2022 | Platform Toolset = *'v143'* |

有时，MSBuild 实用程序的 *PlatformToolset* 属性用于设置特定的库和工具，尤其是针对驱动程序。用户可以在不更改 *.vcxproj* 文件的情况下设置 *PlatformToolset*。用户应使用 `/p:PlatformToolset=v143` 覆盖 *PlatformToolset* 属性以更改工具集，例如：

```
Msbuild MyProject.vcxproj /p:PlatformToolset=v143
```

不同 Visual Studio 版本的平台工具集值见表 9-5。



## 9.3 Intel C/C++ 优化编译器

Intel C/C++ 编译器与 Intel Fortran 编译器一同包含在 Intel Parallel Studio XE 的多个版本（集群版、专业版和作曲版）中，以及 Intel System Studio 和 Intel Bi-Endian 编译器（[`http://software.intel.com/en-us/c-compilers`](http://software.intel.com/en-us/c-compilers)`,` [`http://software.intel.com/en-us/fortran-compilers`](http://software.intel.com/en-us/fortran-compilers)）等产品中。

Intel Parallel Studio XE 包含多种适用于 Windows、Linux 和 Mac OS X 平台的 C++/Fortran HPC 工具及工具集。

Intel System Studio 专为在 Windows、Android 和 Linux 平台上进行移动和嵌入式 C++ 开发而设计。

这两个软件包还额外包含各种构建工具，例如库、用于创建和调试多线程代码的工具以及性能分析工具。

Intel Bi-Endian 编译器是一款 C++ 编译器，它使用单一代码库，同时支持大端序（这是 TCP/IP 协议的标准，因此常被称为网络字节序）和小端序（Intel 处理器通常使用此字节顺序）架构。

除 Intel Bi-Endian C++ 编译器外，Intel C/C++ 编译器不单独提供。

该编译器的主要特点是支持多种高级优化方法：Intel 是处理器市场的领导者之一，大多数 IBM PC 兼容计算机都使用 Intel 处理器。在 Intel 提供的配套工具中，我们注意到线程构建模块（TBB）库，它专为多核处理器上的并行编程而设计；以及 Intel 数学核心函数库（MKL），它是针对 Intel 处理器优化的数学函数实现，适用于科学、工程和金融计算。

我们还提及 Rogue Wave 的 IMSL Fortran 数值库——这个商业库的第七版已有超过 40 年的历史，随 Windows 版 Intel Parallel Studio XE Composer Edition 的 Fortran 版本一起提供，或作为 Rogue Wave IMSL Fortran 库的独立附加产品提供。请检查“Rogue Wave 的附加产品”这一表述是否合适。

作为领先的供应商之一，Intel 确保其产品满足计算机行业日益增长的需求，因此 Intel 编译器完全支持 MPI 和 OpenMP 等并行编程技术。

Intel C/C++ 编译器可以通过 *icc* 或 *icl* 命令在控制台中调用；更详细的信息可以从产品附带的非常丰富的文档中获得。再次说明，Intel 编译器适用于 Windows、Mac OS X、Linux 以及基于 Intel 的 Android 设备。

Intel C/C++ 编译器可以轻松集成到 Visual Studio、Eclipse、Xcode 和 Android Studio 等流行的开发环境中；它与 Microsoft C/C++（Windows）和 GCC（Linux、Mac OS X 和 Android）等流行编译器兼容。

Intel Fortran 编译器 16.0 完全支持 Fortran ISO/IEC 1539-1:2004（Fortran 2003）语言标准，并且为了向后兼容根据这些标准版本编写的程序，它还完全支持之前的 Fortran 95、Fortran 90、Fortran 77 和 Fortran IV（Fortran 66）标准。在某些情况下，可能需要特殊的编译器选项来确保与旧版 Fortran 语言标准的兼容性。

Intel Fortran 编译器 16.0 还支持当前 Fortran 语言标准 Fortran 2008（ISO/IEC 1539-1:2010）的许多创新。此外，作为未来 Fortran 2015 标准一部分的 ISO/IEC TS 29113:2012（与 C 语言的进一步互操作性）已得到完全支持，并且计划在编译器的未来版本中实现 Fortran 2008 标准的其他创新。

在 Windows 下，Intel Fortran 16.0 无缝集成到 Microsoft Visual Studio 中，并且可以在控制台中通过 *ifort* 命令调用。Intel Fortran 编译器 16.0 也适用于 Windows、Linux 和 Mac OS X 平台。

该编译器的主要缺点是不是免费的。但是，为学生、学术研究人员、教师和开源程序开发者提供了特殊许可证：[`​software.​intel.​com/​en-us/​articles/​non-commercial-software-development`](http://software.intel.com/en-us/articles/non-commercial-software-development)。在这些许可证下，包括编译器在内的某些 Intel 产品可用于非商业目的。

我们还注意到，Linux 版的 Intel C/C++ 和 Intel Fortran 编译器经常安装在集群和超级计算机上（通常是 Red Hat Enterprise Linux 和 SUSE Linux Enterprise Server 或其克隆版等领先的企业发行版）。

## 9.4 结论

在本章中，我们详细描述了如何快速安装 MinGW 和 Microsoft C/C++ 编译器。同时，我们强调，所提出的使用 Microsoft C/C++ 编译器的方法在技术文献中尚属首次描述（Microsoft 自身仅记录了使用 MSBuild 工具处理标准 Visual Studio 项目和解决方案时使用 EWDK 的方法），因此我们提供的信息是独一无二的。

技术文献描述了 MinGW 编译器的标准安装方法，这通常会导致版本冲突（使用标准方法，普通用户很难安装多个版本的 MinGW 并使用它）。我们采用的方法允许我们毫无问题地使用多个版本的 MinGW 和 Microsoft C/C++ 编译器。

有趣的是，Visual Studio 2022 无法安装在 Windows 7 SP1 上，但使用我们的方法，其附带的 Microsoft C/C++ 编译器却可以在 Windows 7 SP1 上使用。

脚注 1   2   3   4   5   6   7

