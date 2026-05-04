# 8. 最小系统

在本章中，我们将描述 MSYS 和 MSYS2 软件包，它们允许许多最初为类 Unix 系统开发的程序和库移植到 Windows。



## 8.1 MSYS

MSYS 是 Minimal SYStem（最小系统）的缩写，旨在为原本面向类 Unix 系统构建的 Windows 程序和库提供构建流程。

MSYS 包含许多 GNU 实用程序，例如 *make*、*grep*、*gawk*、*gzip*、*tar*、*wget* 以及 *bash* shell。

警告：当然，我们讨论的并非这些程序的完整移植，因为出于根本原因，这是不可能的。

MSYS 本身不包含任何编译器或 C/C++ 运行时库，它是 MinGW（Windows 版最小化 GNU）项目的一部分。

MinGW 为原生 Windows 应用程序和库的开发提供了免费工具（实用程序、WinAPI 头文件和对象库）和手段（编译器、链接器和库归档器）。

MinGW 基于 Red Hat 开发的著名 Cygwin 项目（[`​cygwin.​com`](https://cygwin.com)）。Cygwin 也旨在提供将程序和库从类 Unix 系统移植到 Windows 的方法，以及像 *bash* 这样的 shell；然而，与此同时，它力求使移植的软件更全面地符合 POSIX 标准。实现这一目标需要以共享库 *cygwin1.dll* 的形式增加一个额外的层；此外，Cygwin 只能用于在 GNU GPL 许可下分发的程序。同时，使用额外的 *dll* 层会使使用 Cygwin 创建的程序运行缓慢。

至于 MSYS，它没有额外的 *dll* 层，而是直接使用 WinAPI 调用。一些在 Cygwin 下编译的使用 POSIX API（例如 *fork*、*mmap* 或 *ioctl*）的 Unix 应用程序无法在 MSYS 下构建。

目前支持两个版本的 MSYS（通常称为 MSYS 1）和 MSYS2，各有优缺点。

MSYS2

1.  拥有包管理器。
2.  更方便的控制台。
3.  支持 Unicode。
4.  占用空间大。
5.  特殊的文件系统要求。
6.  不适用于旧版 Windows。

MSYS

1.  占用空间小。
2.  非常紧凑：可下载的存档文件仅 45 MB。
3.  自包含：*make* 实用程序和其他必要程序已包含在内；无需下载任何内容。
4.  支持旧版 Windows。
5.  易于移植。
6.  不支持 Unicode。
7.  不经常更新。
8.  仅 32 位。

MSYS2 说明

MSYS 可以单独使用。

MinGW 和 MSYS 提供了一个独立、高度可移植（可写入可移动介质）、紧凑且无需安装的开发环境。

## 8.2 默认安装

对于默认安装，用户应访问 MinGW 项目的官方网站。目前，MinGW 项目正在从旧官网 [www.​mingw.​org](http://www.mingw.org) 迁移到位于 [`​osdn.​net/​projects/​mingw`](https://osdn.net/projects/mingw) 的新网站。

![](img/541640_1_En_8_Fig1_HTML.png)

MinGW 安装管理器的截图。它列出了已安装的包及其类别和描述。其中 m s y s base 包被高亮显示。

图 8-1

MSYS 安装

在线安装程序 *mingw-get-setup.exe*（也可以从新网站获取）仍然可以在 [`​sourceforge.​net/​projects/​mingw`](https://sourceforge.net/projects/mingw) 的 files/Installer 文件夹中找到。安装过程相当直接：运行此文件时，会下载必要的组件，然后启动 MinGW 安装管理器（图 8-1），在其窗口中可以选择安装 MSYS。请注意，安装完成后，将安装主要实用程序，总共 152 个文件：

```
C:\MinGW\msys\1.0\bin>dir
 驱动器 C 中的卷没有标签。
 卷的序列号是 FAEC-928D
 C:\MinGW\msys\1.0\bin 的目录
2023/02/19  01:14 PM              .
2023/02/19  01:14 PM              ..
2010/04/17  06:53 AM           307,712 awk.exe
2010/04/28  09:14 AM            20,992 basename.exe
2014/10/19  11:27 PM           564,224 bash.exe
2023/02/19  01:14 PM             6,955 bashbug
. . .
2010/04/17  05:08 AM           109,568 grep.exe
2010/04/17  05:39 AM                65 gunzip
2010/04/17  05:39 AM             5,868 gzexe
2010/04/17  05:39 AM            64,512 gzip.exe
. . .
2010/04/29  09:18 PM           165,888 make.exe
2010/04/18  05:48 AM           245,760 makeinfo.exe
2010/04/28  09:14 AM            39,424 md5sum.exe
2010/04/28  09:13 AM            29,696 mkdir.exe
2010/05/13  04:13 AM             6,321 mount
2016/07/13  08:47 PM           821,248 msys-1.0.dll
. . .
2010/04/17  05:39 AM             2,418 zmore
2010/04/17  05:39 AM             4,954 znew
             152 个文件     16,337,692 字节
               2 个目录  812,740,608 可用字节
```

通过这种 MSYS 安装方式，您可以在同一过程中以相同方式安装 MinGW。同时，这些产品之间无需额外设置。但是，在这种情况下，使用其他版本的 MinGW 编译器会遇到困难。简而言之，这种安装方式不够灵活。

## 8.3 简易安装

正如我们在第 2 章中讨论的，简易安装意味着将整个包下载为单个存档文件，然后将其解压到 *Programs* 目录。对于 MSYS，这将是 *Programs\msys* 文件夹。

获取 MSYS 一体化包的一个地方是 MinGW-w64 下载页面（[`​sourceforge.​net/​projects/​mingw-w64/​files/​Externalbinary packages(Win64hosted)/​MSYS(32-bit)`](http://sourceforge.net/projects/mingw-w64/files/Externalbinarypackages%2528Win64hosted%2529/MSYS%252832-bit%2529)）。最新版本是 `MSYS-20111123.zip`，日期为 2011-11-23，大小为 51.0 MB。

一个更新的构建版本，补充了一些有用的实用程序，可以从 MinGW-builds 项目页面（[`​sourceforge.​net/​projects/​mingwbuilds/​files/​external-binary-packages`](http://sourceforge.net/projects/mingwbuilds/files/external-binary-packages)）下载。在这里，可以找到最新版本的文件 *msys+7za+wget+svn+git+mercurial+cvs-rev13.7z*，大小为 45.1 MB，日期为 2013-05-15。

第一个存档包含（在 bin 子目录中）398 个文件，而第二个包含 545 个。我们建议使用第二个存档，它也更新。

尽管 [`​sourceforge.​net/​p/​mingw-w64/​wiki2/​MSYS`](https://sourceforge.net/p/mingw-w64/wiki2/MSYS) 建议运行 *Programs\msys\msys.bat* 并执行命令

```
sh /postinstall/pi.sh
```

但并无此必要。只需创建一个名为 *msys1.bat* 的批处理文件，内容如下：

```
@echo off
call D:\Programs\msys\msys.bat
exit
```

并将其放入 *Programs\bin* 文件夹。懒惰的读者可以从作者的 GitHub 文件夹下载它。当然，可能需要更改盘符。

有一个技巧可以避免使用盘符。为此，需要将前面的批处理文件修改如下：

```
@echo off
set HOME=C:\User\C++
call %~d0\Programs\msys\msys.bat
exit
```

这里，*set HOME=C:\User\C++* 表示我们将 MSYS 的主目录设置为 *C:\User\C++*。主目录也可以按如下方式设置：

```
set HOME=/C/User/C++
```

我们只需用 MSYS 语法编写此路径，在 Windows 系统上使用斜杠路径分隔符 *'/'* 代替反斜杠 *'\'*。此外，*'%~d0'* 会扩展为此批处理文件所在的盘符，因此无需处理盘符。



## 8.4 一些小贴士

首次启动 MSYS bash 时，会在 MSYS 主目录中创建一个 *.bash_history* 文件。如前所述，该文件夹可以在 *msys.bat* 中设置。*.bash_history* 文件保存了每次 bash 会话中执行的所有命令的历史记录。你可以使用方向键列出这些命令，而无需像在 Windows 中那样重新输入（Windows 命令行不会记住之前会话中执行的命令）。

*export* 命令与 Windows 命令行中的 *set* 命令类似，非常有用。Windows 命令

```
set PATH=E:\Programs\mingw64-8.1.0\bin;%PATH%
```

在 MSYS 系统中的对应命令如下：

```
export PATH=/E/Programs/mingw64-8.1.0/bin:$PATH
```

Windows 驱动器 *C:*、*D* *:* 等在 MSYS 中分别有挂载点 */* *c*、*/* *d* 等。请注意路径分隔符以及驱动器号后没有冒号。

## 8.5 MSYS2

该项目的官方网站是 [www.​msys2.​org](http://www.msys2.org)。与 MSYS 不同，MSYS2 适用于 32 位和 64 位 Windows，并且更新相当频繁。还有一个方便的 pacman 包管理器，但我们不建议过度使用：如果用户不小心，软件包的总大小可能会迅速增长到 5 GB 或更多。正如官方网站所述，其软件包仓库包含近 3000 个预构建的软件包。

还应注意，与 MSYS 相比，MSYS2 拥有一个非常方便的终端。

## 8.6 默认安装

MSYS2 的标准安装使用一个大型的 *exe* 存档文件，该文件应从官方网站下载。安装程序需要 64 位 Windows 8.1 或更高版本（请注意，这并非唯一的人为限制；我们将在后面讨论它们）。例如，用户无法在 Windows 7 上安装 MSYS2（不过，在该系统上使用它是可能的；我们将在下一节中考虑这种情况）。

此外，还有另一个限制：安装目录不允许使用 FAT 卷，只允许使用 NTFS 卷。默认安装文件夹是 *C:\msys64*。当然，需要管理员权限。除此之外，安装过程是相当标准的。

## 8.7 简易安装

幸运的是，还有另一种安装 MSYS2 的方法。使用这种方法，用户可以

1.  在旧版本的 Windows 上工作，特别是在 Windows 7 下

2.  即使在 FAT 卷上也能选择安装文件夹

此外，完全不需要管理员权限。

对于这种情况，应下载存档包 `msys2-base-x86\_64-20230127.tar.xz`。可以从以下 URL 下载：[`​repo.​msys2.​org/​distrib/​x86_​64/​`](https://repo.msys2.org/distrib/x86_64/)。请注意，还有一个稍大的自解压包 *msys2-base-x86_64-20230127.sfx.exe*，但我们不建议使用它，因为它会拒绝在非 NTFS 分区上正确解压。

下一步，我们应该将存档内容解压到 `D:\Programs\msys64` 目录；借助 Far Manager 可以轻松完成。最后，我们在 *Programs\bin* 文件夹中创建一个名为 *msys2* *.* *bat* 的批处理文件，内容如下：

```
@echo off
set HOME=C:\User\C++
%~d0\Programs\msys64\msys2.exe
exit
```

请注意，*msys2.exe* 会自动启动 *bash* 解释器。

首次启动 MSYS2 时，安装文件夹中有：

```
文件夹:    1047
文件:      15759
文件大小: 279 MB
```

初始化后，会出现一条警告，建议重启 MSYS2 以应用必要的操作。

```
###################################################################
#                                                                 #
#                                                                 #
#                   注   意                                      #
#                                                                 #
#                  这是 MSYS2 的首次启动。                         #
#       您必须重启 shell 以应用必要的操作。                       #
#                                                                 #
#                                                                 #
###################################################################
```

结果，将创建几个配置文件：

```
文件夹:    1054
文件:      15780
文件大小: 279 MB
```

与 MSYS 不同，基础 MSYS2 包中没有 *make* 工具，因此我们必须安装它：

```
$ make
-bash: make: command not found
```

使用以下命令即可完成安装：

```
$ pacman -S make
```

至此，我们完成了 MSYS2 的安装过程，以满足我们的目的。

## 8.8 CMake

CMake 代表跨平台 make，旨在简化软件构建、测试和打包过程。它是开源的，实际上由一系列工具组成，如其官方网站所述：[`​cmake.​org`](https://cmake.org)。

CMake 的主要目的是基于名为 `CMakeLists.txt` 的文件，为 Unix 系统生成标准的 *Makefiles*，为 Windows 生成 Visual Studio 项目/工作区/解决方案文件。

此外，Qt Creator 和 Visual Studio 开发环境原生支持 CMake。

下载地址：[`​cmake.​org/​download/​`](https://cmake.org/download/)

Windows x64 安装程序：*cmake-3.25.2-windows-x86_64.msi*

Windows x64 ZIP：*cmake-3.25.2-windows-x86_64.zip* ![$$\sim $$](img/541640_1_En_8_Chapter_TeX_IEq1.png)约 40 MB，解压后为 98 MB

## 8.9 默认安装

默认安装完全标准且简单：只需以管理员身份运行 *msi* 文件并按照说明操作即可。一如既往，我们建议从存档文件安装，这通常非常简单，并且不需要管理员权限。

## 8.10 简易安装

只需将存档解压到 *D:\Programs\cmake-3.25.2-x86_64*。该工具同时提供了图形界面（*cmake-gui.exe*，图 8-2）和命令行（*cmake.exe*）的实现，因此很容易在批处理脚本中使用它来自动化日常任务。

```
文件夹:    125
文件:      7090
文件大小: 98.3 MB
```

```
D:\Programs\cmake-3.25.2-x86_64\bin 的目录
2023/01/19  21:26              .
2023/01/19  21:26              ..
2023/01/19  21:26        22,228,536 cmake-gui.exe
2023/01/19  21:26        10,627,640 cmake.exe
2023/01/19  21:26         1,911,352 cmcldeps.exe
2023/01/19  21:26        10,700,344 cpack.exe
2023/01/19  21:26        11,552,824 ctest.exe
5 个文件     57,020,696 字节
2 个目录  504,891,195,392 可用字节
```

![](img/541640_1_En_8_Fig2_HTML.jpg)

一个 C Make 3.25.2 窗口的截图。它有用于源代码和构建位置的两个字段。下面给出了名称和值字段，底部有配置和生成按钮。

图 8-2

CMake GUI 界面

```
D:\Programs\cmake-3.25.2-x86_64\bin>cmake
用法
cmake [选项] 
cmake [选项] 
cmake [选项] -S  -B 
指定一个源目录以（重新）在当前工作目录中为其生成构建系统。
指定一个现有的构建目录以重新生成其构建系统。
运行 ’cmake --help’ 获取更多信息。
```

更有趣且更有用的是 subst 命令，它不需要管理员权限，并允许你将文件夹挂载为磁盘分区，为该磁盘分配一个给定的字母。



## 8.11 结论

在本章中，我们讨论了 MSYS 和 MSYS2 软件包。换句话说，它们旨在目标机器上生成一个 *Makefile*，并使用 MSYS 中包含的 MinGW 编译器和工具（*make*、*ar* 等）来构建程序或库。在大多数情况下，第一个版本的 MSYS 就足够了（我们仅使用 MSYS2 来构建 OpenSSL）。

MSYS 的主要优势在于其紧凑性和自给自足性。MSYS2 虽然更现代，但资源消耗也大得多。这两个版本在便携模式下都表现出色。

需要注意的是——尽管这些软件包本身可以作为一组有用的工具来使用——但一旦程序或库构建完成，通常就不再需要它们了。它们在构建阶段是必需的；后续使用则是可选的。

