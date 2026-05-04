# 7. 集成开发环境与编辑器

在本章中，我们将介绍一些流行的集成开发环境（IDE）以及提供部分 IDE 功能的轻量级高级编辑器。

## 7.1 Microsoft Visual Studio

目前，Microsoft Visual Studio 是最流行的应用程序开发环境之一。该产品的早期版本，当时被称为 Visual C++ 和后来的 Visual Studio，非常紧凑——Visual C++ 5.0 可以直接从光盘运行；Visual C++ 6.0 也仅占用一张光盘的容量。

尽管该产品拥有诸多优点，但其体积过度膨胀是其主要的缺点。其缺点还包括对计算机资源的高要求。

如果用户的计算机性能不够强大，则无法安装 Visual Studio，因为它需要大量的磁盘空间；此外，用户也无法管理磁盘空间的分配（Visual Studio 总是需要在 C: 盘以及其他任何磁盘上占用大量空间）。

除了磁盘空间，Visual Studio 还需要大量的内存和良好的显卡支持。来自微软网站 [14] 的表 7-1 显示了 Visual Studio 2019 的硬件要求。Visual Studio 2022 产品系列 [2] 对显卡支持的要求稍高一些。

对于 Visual Studio 2022，要求大致相同。在此，我们仅列出硬件要求。

Visual Studio 2022 产品系列系统要求

**硬件**

*   1.8 GHz 或更快的 64 位处理器；建议使用四核或更高配置。不支持 ARM 处理器。

*   最低 4 GB 内存。影响资源使用的因素很多；对于典型的专业解决方案，我们建议使用 16 GB 内存。

*   Windows 365：最低 2 个 vCPU 和 8 GB 内存。建议使用 4 个 vCPU 和 16 GB 内存。

*   硬盘空间：根据安装的功能不同，需要 850 MB 到 210 GB 的可用空间；典型安装需要 20–50 GB 的可用空间。我们建议将 Windows 和 Visual Studio 安装在固态硬盘（SSD）上以提高性能。

*   支持最低 WXGA（1366 x 768）显示分辨率的显卡；Visual Studio 在 1920 x 1080 或更高分辨率下运行效果最佳。
    *   最低分辨率假设缩放、DPI 设置和文本缩放比例设置为 100%。如果未设置为 100%，则最低分辨率应相应缩放。例如，如果你在物理分辨率为 3000![$$\times $$](img/541640_1_En_7_Chapter_TeX_IEq1.png)2000 的 Surface Book 上将 Windows 显示“缩放与布局”设置设为 200%，那么 Visual Studio 将看到逻辑屏幕分辨率为 1500![$$\times $$](img/541640_1_En_7_Chapter_TeX_IEq2.png)1000，满足最低 1366![$$\times $$](img/541640_1_En_7_Chapter_TeX_IEq3.png)768 的要求。

![](img/541640_1_En_7_Figaab_HTML.png)

表 7-1

Visual Studio 2019 系统要求

![](img/541640_1_En_7_Figaaa_HTML.png)

Visual Studio 是一款商业产品。免费使用的版本是 Visual Studio Community Edition，可从微软官方网站下载。

当然，该产品功能丰富，尤其是在处理大型项目时。然而，对于小型项目以及构建库来说，完全可以不使用它；我们将在编译器章节中讨论这一点。



## 7.2 Qt Creator

官方构建版本：[`​download.​qt.​io/​official_​releases/​qtcreator`](https://download.qt.io/official_releases/qtcreator)

qt-project.org 的 qt-creator/git 仓库官方镜像：[`​github.​com/​qt-creator`](https://github.com/qt-creator)

Qt Creator 是一款跨平台 IDE，主要面向 C/C++ 语言，但也支持 Python、JavaScript、QML 等多种语言。Qt Creator 与跨平台 C++ 库 Qt 紧密相关。

关于 Qt Creator 的重要信息，包括如何从源代码为不同平台编译 Qt Creator，请访问 [`​github.​com/​qt-creator/​qt-creator`](https://github.com/qt-creator/qt-creator)。

最新版本可从以下页面下载：[`​github.​com/​qt-creator/​qt-creator/​releases`](https://github.com/qt-creator/qt-creator/releases)。

提供了使用 MinGW 和 Microsoft C/C++ 编译器构建的软件包：

[`​github.​com/​qt-creator/​qt-creator/​releases/​download/​v10.​0.​0/​qtcreator-windows-x64-mingw-10.​0.​0.​7z`](https://github.com/qt-creator/qt-creator/releases/download/v10.0.0/qtcreator-windows-x64-mingw-10.0.0.7z)，

[`​github.​com/​qt-creator/​qt-creator/​releases/​download/​v10.​0.​0/​qtcreator-windows-x64-msvc-10.​0.​0.​7z`](https://github.com/qt-creator/qt-creator/releases/download/v10.0.0/qtcreator-windows-x64-msvc-10.0.0.7z)

```
qtcreator-windows-x64-mingw-10.0.0.7z  95.3 MB 2023-03-29
qtcreator-windows-x64-msvc-10.0.0.7z   90.6 MB 2023-03-29
```

我们建议下载使用 MinGW 构建的软件包（图 7-1）。

Qt Creator 可以自动识别系统中安装的 C/C++ 编译器和 Qt 库的版本。不过，你也可以轻松连接任何其他编译器，当然也包括 Microsoft C/C++ 编译器（图中缩写 *MSVC* 即对应此编译器；对于图 7-2 中未列出的编译器，请选择“自定义”菜单项）。对于每个编译器，你必须指定该编译器可执行文件的目录，以及一些相关选项。

![](img/541640_1_En_7_Fig2_HTML.png)

一张 Qt Creator 选项窗口的截图，显示了在“自动检测”下 C 和 C++ 的工具包名称，其类型为 MSVC 和 Clang。一个“添加”按钮显示了一个菜单，其中选择了 MSVC。底部有“确定”、“取消”和“应用”按钮。

图 7-2

Qt Creator 设置

![](img/541640_1_En_7_Fig1_HTML.png)

一张 functor.cpp Qt Creator 窗口的截图，侧面板上选择了“编辑”菜单。两个相邻的代码编辑器窗口已打开，文件名分别为 hello.cpp 和 functor.cpp。

图 7-1

Qt Creator 界面

## 7.3 Code::Blocks

官方网站：[www.​codeblocks.​org](http://www.codeblocks.org)

Code::Blocks 是一个跨平台、轻量级、免费且开源、专注于 C/C++ 和 Fortran 编程语言的开发环境（IDE）。它非常灵活且易于配置。借助插件，Code::Blocks 的功能可以得到显著扩展。其支持的编译器列表非常广泛，你甚至可以连接列表中未包含的编译器。

以下是来自官方网站的引用：

> Code::Blocks 构建于插件框架之上，可以通过插件进行扩展。任何类型的功能都可以通过安装/编写插件来添加。例如，事件编译和调试功能就是由插件提供的！

其他编程语言也可以通过插件系统获得支持。

诸如语法高亮和代码折叠、C++ 代码补全、类浏览器以及十六进制编辑器等功能都得到了原生支持。需要注意的是，尽管该环境面向 C++ 项目，但编译和构建单文件程序非常容易，无需任何配置。

该 IDE 包含一个功能丰富的完整调试器。它特别包括：

*   完整的断点支持
*   访问局部函数符号和参数显示
*   用户定义的监视点
*   调用堆栈
*   反汇编
*   自定义内存转储
*   线程切换
*   CPU 寄存器
*   GNU 调试器接口

自 13.12 版本起，Code::Blocks 包含一个名为 wxSmith 的 GUI 设计器。当然，要基于 wxWidgets 框架进行完整的应用程序开发，你需要安装 wxWidgets SDK。

有趣的是，Code::Blocks 可以导入 Dev-C++ 和 Microsoft Visual C++（MSVC 7 和 10）项目。与 Qt 库的 GNU *make* 和 *qmake* 项目的交互也通过外部 *Makefiles* 提供。与其他 IDE 项目一样，Code::Blocks 项目本身使用 XML 格式。

二进制文件可从 [www.​codeblocks.​org/​downloads/​binaries](http://www.codeblocks.org/downloads/binaries) 下载。

有趣的是，直到最近，Code::Blocks 还仅以可安装的 msi 包形式分发，因此安装需要管理员权限。然而，20.03 版本已经提供了不同的安装选项，再次引用官方网站的说法：

> *codeblocks-20.03-setup.exe* 文件包含带有所有插件的 Code::Blocks。*codeblocks-20.03-setup-nonadmin.exe* 文件是为方便在其机器上没有管理员权限的用户而提供的。
> 
> *codeblocks-20.03mingw-setup.exe* 文件额外包含了来自 MinGW-W64 项目（版本 8.1.0，32/64 位，SEH）的 GCC/G++/GFortran 编译器和 GDB 调试器。
> 
> *codeblocks-20.03(mingw)-nosetup.zip* 文件是为方便那些对安装程序过敏的用户而提供的。但是，它不允许选择要安装的插件/功能（它包含所有内容），也不会创建任何菜单快捷方式。对于“安装”，您需要自行处理。

关于二进制文件的更详细信息，请直接在其存储位置查看：[`​sourceforge.​net/​projects/​codeblocks/​files/​Binaries/​20.​03/​Windows`](https://sourceforge.net/projects/codeblocks/files/Binaries/20.03/Windows)。

```
codeblocks-20.03mingw-nosetup.zip      2020-04-03   172.9 MB
codeblocks-20.03mingw-setup.exe        2020-04-03   152.4 MB
codeblocks-20.03-nosetup.zip           2020-04-03   37.2 MB
codeblocks-20.03-setup-nonadmin.exe    2020-04-03   37.5 MB
codeblocks-20.03-setup.exe             2020-04-03   37.5 MB
```



我们提供不同版本的 Windows 安装程序，说明如下：
安装程序：
- `codeblocks-20.03-setup.exe`
-> 默认安装程序，**不含**编译器。
- `codeblocks-20.03-setup-nonadmin.exe`
-> 默认安装程序，**不含**编译器，但可以非管理员身份运行。
（但将缺少例如为所有用户创建快捷方式等功能...）
- `codeblocks-20.03mingw-setup.exe`
-> 默认安装程序，**包含** G++/GCC 和 GFortran 编译器
软件包
- `codeblocks-20.03-nosetup.zip`
-> 默认软件包，**不含**安装程序
-> 内容与安装后的 `codeblocks-20.03-setup.exe` 相同。
（不允许自定义，如果对安装程序过敏，可直接使用...）
- `codeblocks-20.03mingw-nosetup.zip`
-> 默认软件包，**包含** G++/GCC 和 GFortran 编译器，但**不含**安装程序
-> 内容与安装后的 `codeblocks-20.03mingw-setup.exe` 相同。
（不允许自定义，如果对安装程序过敏，可直接使用...）
32 位 Windows
- 虽然我们强烈建议安装 64 位版本，但我们也提供 32 位版本，特别是针对较旧的 Windows 版本。
- 如有需要，请查看子文件夹 "32bit" 中的安装程序/存档。
- 如果包含编译器，我们建议也使用 32 位编译器。
- 请注意，我们对此类版本仅提供非常有限的支持。
包含编译器的安装程序/软件包包含来自 MinGW-W64 项目（x86_64-posix-seh-rev0，版本 8.1.0）的 GNU 编译器套件和 GNU 调试器（GDB）。
所有安装的说明：
-> 要使 Code::Blocks 可移植，请在安装目录中创建一个空的 `default.conf` 文件！
如果不确定，请使用 `codeblocks-20.03mingw-setup.exe`！
来源：readme，更新于 2020-12-29

当然，我们建议获取 `codeblocks-20.03(mingw)-nosetup.zip`。只需将其解压到 *Programs\CodeBlocks-20.03* 目录中。

当 Code::Blocks 首次启动时，它会尝试自动检测系统上可用的编译器（图 7-3）。如图 7-4 所示，Code::Blocks 支持的编译器列表相当庞大。

该列表包括包含 Microsoft C/C++ 编译器的 Microsoft 产品，但其中最新的是 Microsoft Visual C++ 2010，它早已过时且不再受支持。然而，这并不意味着不能使用最新的 Microsoft 编译器。在接下来的系列图示中，我们将展示一个绑定来自 EWDK 包的 Microsoft C/C++ 编译器的示例，该包包含来自 Visual Studio 2019 的编译器（图 7-6）。

首先，您需要指定编译器可执行文件 `cl.exe` 的路径。

接下来，您需要在 EWDK 目录树中指定 *INCLUDE* 和 *LIB* 目录。

最后，让我们演示一个 *Hello* *World* 构建和运行的示例（图 7-7）。

![](img/541640_1_En_7_Fig3_HTML.jpg)

一个编译器自动检测窗口的截图，列出了编译器及其状态（已禁用）。底部文字显示：当前默认编译器，G N U，G C C 编译器。底部有一个确定按钮。

图 7-3
CodeBlocks 首次启动

对于最新的 EWDK 包（包含来自 Visual Studio 2022 的编译器），您应将上述文件夹替换为以下文件夹：

```
Program Files\Microsoft Visual
Studio\2022\BuildTools\VC\Tools\MSVC\14.31.31103\include
Program Files\Windows Kits\10\Include\10.0.22621.0\ucrt
Program Files\Microsoft Visual
Studio\2022\BuildTools\VC\Tools\MSVC\14.31.31103\lib\x64
Program Files\Windows Kits\10\Lib\10.0.22621.0\um\x64
Program Files\Windows Kits\10\Lib\10.0.22621.0\ucrt\x64
```

## 7.4 Geany

Geany 官方网站：[www.​geany.​org](http://www.geany.org)

如其官方网站所述，Geany 是一个强大、稳定且轻量级的程序员文本编辑器，提供了大量有用的功能，而不会拖慢您的工作流程。它运行在 Linux、Windows 和 MacOS 上，即跨平台。

可以从 [`​download.​geany.​org/​geany-1.​38_​setup.​exe`](https://download.geany.org/geany-1.38_setup.exe) 下载。遗憾的是，Geany 目前还没有便携版。但是，安装文件 `geany-1.38_setup.exe` 可以使用 7z 解压：为此，在资源管理器窗口中调用上下文菜单，并选择菜单项 *7z* -> 提取文件...。之后，将解压后的 `geany-1.38_setup` 目录重命名为 *Geany* *-1.38*，并将其移动到 *Programs* 目录。

![](img/541640_1_En_7_Fig4_HTML.png)

一个全局编译器设置窗口的截图，其中选择了 Microsoft Visual C plus plus 2010 编译器。底部的“添加”按钮处于活动状态。

图 7-4
CodeBlocks 编译器列表

```
cmd.exe /Q /C %c
```

## 7.5 Kate

Kate 是一个非常方便的多标签高级文本编辑器。Unix 版本内置了终端；遗憾的是，Windows 版本未实现此功能，这在一定程度上降低了其吸引力。它支持垂直和水平分屏。它还实现了多种语言的语法高亮和代码折叠（图 7-8）。

![](img/541640_1_En_7_Fig8_HTML.png)

一个图像预览窗口的截图，左侧面板的 C++ 目录中选中了 hello dot c p p 文件，其代码显示在右侧，旁边还有一个来自 functor dot c p p 文件的代码窗口。

图 7-8
适用于 Windows 的 Kate

![](img/541640_1_En_7_Fig7_HTML.png)

一个图像预览窗口的截图，显示了来自 hello dot c p p 文件的代码，其中包含一个覆盖的 c m l 窗口，文本为：Hello comma world exclamation mark，执行时间为 0.010 秒。

图 7-7
使用 CodeBlocks 和 EWDK 的 Hello World

![](img/541640_1_En_7_Fig6_HTML.png)

两个全局编译器设置窗口的截图，带有图像预览。Microsoft Visual C + + 2010 编译器，自动检测到各种目录路径。在“添加目录”弹出窗口中，相应的目录字段包含 include 和 lib 的目录名称。底部的“添加”和“清除”按钮已启用。

图 7-6
来自 EWDK 的 CodeBlocks Include 和 Lib 目录

![](img/541640_1_En_7_Fig5_HTML.png)

一个全局编译器设置窗口的截图，选择了 Microsoft Visual C + + 2010 编译器，并且编译器的安装目录路径被高亮显示（自动检测）。其他字段用于 C、C++ 和资源编译器、动态和静态库的链接器、调试器和 make 程序。

图 7-5
CodeBlocks：使用来自 EWDK 的编译器

## 7.6 结论

在本章中，我们试图概述一些 IDE，以及一些具有 IDE 部分功能的高级文本编辑器。只要可能，我们选择了免费、跨平台且资源占用不高的应用程序。这一选择是合理的，因为我们主要关注那些处理小型项目或由少量文件组成且大多不使用 GUI 的应用程序的用户。

