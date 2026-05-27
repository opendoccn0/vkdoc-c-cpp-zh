# 5. 一些有用的开源工具

## 摘要

本章讨论各种能提高高级用户效率的免费程序，包括一个文件管理器、一个高级文本编辑器、一个通用归档器、一个用于处理 `msi` 包的工具，以及一个用于挂载 `ISO` 镜像的工具。

## 5.1 Far Manager

`Far Manager` 是一个免费（共享软件）工具。可以从网站 [`farmanager.com`](https://farmanager.com) 下载。

该程序是彼得·诺顿和约翰·索查曾一度著名的程序 `Norton Commander` 的一个克隆。它使用文本模式工作，因此速度非常快。

“Far”代表“File and ARchive”（文件和归档），因此处理文件和归档非常方便。该程序高度可定制，并允许使用插件。用户可以查看和编辑各种编码的文本文件，包括 `Unicode UTF-8`；此外，还可以在这些编码之间进行转换。

可以以十六进制格式查看任意文件。搜索包含给定单词的文件的功能非常有用。

几乎所有类型的归档都可以借助此程序轻松解包。为此，使用箭头键或鼠标选择归档文件，然后按 ![](img/541640_1_En_5_Figa_HTML.gif) `回车` 键。它显示一个带有文本“Enter.”的矩形块。，然后选择要提取的文件，再按 ![](img/541640_1_En_5_Figb_HTML.gif) `F5` 键。它显示一个带有文本“F5.”的方形块。所选内容将被提取到第二个面板中打开的目录。

当需要在包含许多文件的目录中选择具有特定扩展名的文件时，该程序特别有用：

*   方便地显示磁盘上目录的内容。
*   显示磁盘上的目录树，并能够通过此树直接导航到所需目录，并且您可以在此处创建、重命名和删除目录。
*   轻松创建、编辑、复制、重命名、移动和删除文件。
*   轻松创建、重命名和删除目录。您可以立即创建一个具有多个嵌套级别的目录，就像 `mkdir/md *Folder\Subfolder1\Subfolder2\Subfolder3*` 命令一样。
*   查看各种格式的文件：文本、`Word` 文档、图形文件、数据库文件和归档文件。文本文档可以以十六进制格式查看。
*   通过内置控制台运行命令，并且命令历史记录会被保留。
*   操作文件和目录的属性。
*   按掩码和时间戳在子目录中搜索文件和目录，区分大小写。
*   在嵌套目录中按包含的子字符串搜索文件。

界面由两个面板组成。每个面板显示一个目录的内容，而这些面板是独立的，因为用户自己可以选择在其中显示什么。特别是，可以在两个面板中显示同一目录的内容。文件和归档操作可以从一个目录执行到另一个目录。

每个面板都是一个表格，其顶部标题包含该面板当前目录的信息。表格的底部行包含有关所选对象（文件或目录）的信息：如果是文件，则显示大小、修改时间，以及当前分区大小和可用空间的信息。面板的其余空间用于列出当前目录中的目录和文件名称。每个目录或文件在列表中占据单独一行；默认情况下，每个面板中的列表以两列格式显示（当然，此格式可以更改）。

列表开头的 `*..*` 字符表示上级目录，即当前目录的父目录。在此行上按 ![](img/541640_1_En_5_Figc_HTML.gif) `回车` 键。它显示一个带有文本“Enter.”的矩形块。键，可以向上移动一级。

始终有一个面板是活动的。在活动面板中，有一行会以颜色高亮显示，除非活动面板中的当前目录是不包含任何文件的磁盘根目录。我们将这种选中的行称为活动行，并且不应将此行与使用 ![](img/541640_1_En_5_Figd_HTML.gif) `插入` 键。它显示一个带有文本“insert.”的矩形块。键选择的文件混淆。

此外，活动面板当前目录的信息会显示在 `Far` 窗口的标题中，而 `Far` 窗口底部的命令行会切换到活动面板的当前目录。

### 5.1.1 默认安装

该程序可以从官方网站（[`farmanager.com/download.php?l=en`](https://farmanager.com/download.php%253Fl%253Den)）下载，位于“稳定版本”标签下。提供三种类型的构建版本：用于便携式安装的归档文件、用于标准安装的 `msi` 包，以及面向开发者的构建版本。这些构建版本涵盖三个 `Windows` 平台——`x86`、`x64` 和 `ARM64`——分别对应 32 位和 64 位 `Windows` 以及基于 `ARM` 设备的 `Windows`。对于标准安装，您需要通过 [`farmanager.com/files/Far30b6116.x64.20230311.msi`](https://farmanager.com/files/Far30b6116.x64.20230311.msi) 下载 `msi` 包，并以管理员权限运行它。

### 5.1.2 简易安装

为方便安装，请从官方网站（[`farmanager.com/download.php?l=en`](https://farmanager.com/download.php%253Fl%253Den)）下载存档文件，选择“稳定版本”标签下的存档按钮。使用 `7z` 解压工具将下载的存档文件解压到 `*Programs\Far*` 目录。

解压过程的顺序如图（图 5-1、5-2 和 5-3）所示。

![](img/541640_1_En_5_Fig2_HTML.png)

此电脑的屏幕截图。标题栏显示“soft”。地址栏显示如下内容：计算机、数据 E、test 和 soft。窗口内容列出了多个文件名、修改日期、类型和大小。一个对话框包含解压地址、路径模式、密码和覆盖模式，以及确定、取消和帮助三个按钮。

图 5-2

点击 `*..*` 按钮选择要解压到的文件夹

![](img/541640_1_En_5_Fig1_HTML.png)

此电脑的屏幕截图。标题栏显示“soft”。地址栏显示如下内容：计算机、数据 E、test 和 soft。窗口内容列出了多个文件名、修改日期、类型和大小。一个弹出菜单高亮显示了 `7-zip` 选项，该选项列出了 12 个子选项。其中“提取文件”选项已被选中。

图 5-1

`7z` 右键菜单

在命令行中，您可以使用以下命令解压存档文件：

```
7zr x -oD:\Programs\Far C:\Soft\Far30b6116.x64.20230311.7z
```

请注意，`*Programs\Far*` 路径不必事先存在；如有需要，系统会自动创建。

### 5.1.3 使用方法

当您在 `Far` 窗口中按下 ![](img/541640_1_En_5_Fige_HTML.gif)一个回车键。它显示一个带有“Enter”文本的矩形块。键时，如果命令行不为空，则其中的内容将作为命令执行。

如果命令行是空的，则后续操作取决于活动行中选中的内容：

*   如果选中了一个目录名，则会进入该目录。如果该目录名为 `*'..'*`，则会退出当前目录，返回上一级父目录。
*   如果选中了一个存档文件名（文件扩展名为 `*'.zip'*`、`*'.7z'*`、`*'.rar'*`、`*'.tar'*`、`*'.gz'*`、`*'.tar.gz'*`、`*'.tar.xz'*` 等），则会显示该存档文件的目录结构。对于像 `*'.tar.gz'*` 和 `*'.tar.xz'*` 这样的双扩展名文件，会显示内部存档文件；您可以选中它，然后在其名称上再次按下 ![](img/541640_1_En_5_Figg_HTML.gif)一个回车键。它显示一个带有“Enter”文本的矩形块。键以查看嵌套存档的内容。使用快捷键 ![](img/541640_1_En_5_Figh_HTML.gif)一个控制键。它显示一个带有“ctrl”文本的矩形块。+ ![](img/541640_1_En_5_Figi_HTML.gif)一个星号键。它显示一个带有星号符号的方形块。选中存档的全部内容后，您可以按下 ![](img/541640_1_En_5_Figj_HTML.gif)一个 F5 键。它显示一个带有“F5”文本的方形块。键将存档解压到非活动面板中显示的目录。
*   如果选中了一个文件名，其扩展名列在 `*PATHEXT*` 环境变量中（这些扩展名包括 `*'.com'*`、`*'.exe'*`、`*'.bat'*`、`*'.cmd'*`、`*'.vbs'*`、`*'.vbe'*`、`*'.js'*`、`*'.jse'*`、`*'.wsf'*`、`*'.wsh'*` 和 `*'.msc'*`），则操作系统将执行此文件。对于其他文件扩展名，操作系统将尝试使用与该扩展名关联的应用程序打开高亮显示的文件：对于 `*'.txt'*`，会使用记事本；对于 `*'.doc'*` 和 `*'.docx'*`，会使用 `Microsoft Word`；对于 `*'.xls'*` 和 `*'.xlsx'*`，会使用 `Microsoft Excel`；对于 `*'.jpg'*`、`*'.jpeg'*` 和 `*'.png'*` 等扩展名，则会调用图形文件查看器或图形编辑器；等等。

![](img/541640_1_En_5_Fig3_HTML.jpg)

浏览文件夹的屏幕截图。它显示了提取文件的具体位置。列出了多个文件夹。其中“programs”文件夹被高亮显示。底部有“新建文件夹”、“确定”和“取消”按钮。

图 5-3

浏览文件夹

```
C:\Users\User>echo %PATHEXT%
.COM;.EXE;.BAT;.CMD;.VBS;.VBE;.JS;.JSE;.WSF;.WSH;.MSC
C:\Users\User>
```

**选择文件和目录**

使用 `Far`，您可以选择一组目录和文件，并对这组对象执行某些操作：复制、移动、删除和存档。默认情况下，选中的文件会以黄色标记。

![](img/541640_1_En_5_Figk_HTML.gif)一个插入键。它显示一个带有“Insert”文本的矩形块。键用于选择文件或目录。再次按下此键将取消选择。如果目录中包含成百上千个文件，则逐个选择它们没有意义。在这种情况下，按掩码选择文件和目录的功能就派上了用场。

在数字键盘上按下 ![](img/541640_1_En_5_Figl_HTML.gif)星号键（显示为带有星号符号的方形块），可以选择活动面板中的所有文件，但不会选中目录。要同时选中所有目录和文件，请在数字键盘上按下 ![](img/541640_1_En_5_Figm_HTML.gif)`Ctrl` 键（显示为带有文本“ctrl”的矩形块）+ ![](img/541640_1_En_5_Fign_HTML.gif)星号键（显示为带有星号符号的方形块）。如果在已有选中内容的情况下按下数字键盘上的 ![](img/541640_1_En_5_Figo_HTML.gif)`Ctrl` 键（显示为带有文本“ctrl”的矩形块）+ ![](img/541640_1_En_5_Figp_HTML.gif)星号键（显示为带有星号符号的方形块），则选择状态会反转：已选中的文件变为未选中，未选中的文件变为选中。

如果需要按掩码选择，则必须按下数字键盘上的 ![](img/541640_1_En_5_Figq_HTML.gif)加号键（显示为带有加号符号的方形块），并设置选择掩码。如果需要在已选中的文件中取消选择某些文件，则需要在数字键盘上按下 ![](img/541640_1_En_5_Figr_HTML.gif)减号键（显示为带有减号符号的方形块），并设置相应的掩码。例如，要选择所有 `Microsoft Word` 文件，请按下数字键盘上的 ![](img/541640_1_En_5_Figs_HTML.gif)加号键（显示为带有加号符号的方形块），并将掩码设置为 `*'*.doc*'`，这将选中所有扩展名为 `*'.doc'*` 和 `*'.docx'*` 的文件，然后按下 ![](img/541640_1_En_5_Figt_HTML.gif)回车键（显示为带有文本“enter”的矩形块）。如果现在想从已选中的文件列表中排除所有文件名由五个字符组成的文件，则需要在数字键盘上按下 ![](img/541640_1_En_5_Figu_HTML.gif)减号键（显示为带有减号符号的方形块），并将掩码设置为 `*'?????.*'*`，因为此模板将选中所有文件名长度为五个字符的文件（图 5-4）。

**注意**

我们提醒您，在文件名和扩展名中，符号 `*''*` 表示任意数量的任意（允许的）字符，而 `*'?'*` 表示任意单个（允许的）字符或无字符。

选中的文件可以复制（ ![](img/541640_1_En_5_Figv_HTML.gif)`F5` 键（显示为带有文本“F5”的矩形块））、移动到其他位置或重命名（ ![](img/541640_1_En_5_Figw_HTML.gif)`F6` 键（显示为带有文本“F6”的矩形块））、删除（ ![](img/541640_1_En_5_Figx_HTML.gif)`F8` 键（显示为带有文本“F8”的矩形块））以及归档（ ![](img/541640_1_En_5_Figy_HTML.gif)`Shift` 键（显示为带有文本“shift”的矩形块）+ ![](img/541640_1_En_5_Figz_HTML.gif)`F1` 键（显示为带有文本“F1”的矩形块））。

![](img/541640_1_En_5_Fig5_HTML.png)

截图标题为 `c:\windows\system32\far 3.0.5665.0 by 64`。菜单栏有 5 个选项，并列出 4 列名称。第 1 列中的名称 `Kernel32.dll` 被高亮显示。

图 5-5

在 `Far` 中快速查找文件

![](img/541640_1_En_5_Fig4_HTML.png)

截图标题为 `select far 3.0.5665.0 by 64`。菜单栏有 5 个选项，并列出 4 列名称。中央有一个标题为“select”的对话框。中央文本显示为 `*.dll`。它有 3 个选项：确定、筛选和取消。

图 5-4

在 `Far` 中按掩码选择

**快速查找文件**

为此，请按下 ![](img/541640_1_En_5_Figaa_HTML.gif)`Alt` 键（显示为带有文本“Alt”的矩形块）+ 文件名的首字母。搜索输入框将出现在面板底部。当您输入足够的字母以唯一标识您要查找的文件或目录时，所需文件或目录将被高亮显示（图 5-5）。

## 5.2 7z

7-Zip 是一款具有高压缩率的文件归档器。最新版本是适用于 Windows 的 7-Zip 22.01（2022-07-15）。

7-Zip 是开源免费软件。大部分代码遵循 GNU LGPL 许可证。部分代码遵循 BSD 3-clause 许可证。此外，部分代码还受 unRAR 许可证限制。请阅读 7-Zip 许可证信息。

您可以在任何计算机上使用 7-Zip，包括商业组织中的计算机。您无需注册或为 7-Zip 付费。

根据官方网站（[www.​7-zip.​org](http://www.7-zip.org)）的信息，7-Zip 的主要特性包括：
*   使用 LZMA 和 LZMA2 压缩的 7z 格式具有高压缩率。
*   支持的格式：
    *   打包/解包：7z、XZ、BZIP2、GZIP、TAR、ZIP 和 WIM
    *   仅解包：APFS、AR、ARJ、CAB、CHM、CPIO、CramFS、DMG、EXT、FAT、GPT、HFS、IHEX、ISO、LZH、LZMA、MBR、MSI、NSIS、NTFS、QCOW2、RAR、RPM、SquashFS、UDF、UEFI、VDI、VHD、VHDX、VMDK、XAR 和 Z
*   对于 ZIP 和 GZIP 格式，7-Zip 提供的压缩率比 PKZip 和 WinZip 提供的压缩率高 2–10%。
*   7z 和 ZIP 格式支持强大的 AES-256 加密。
*   7z 格式支持自解压功能。
*   与 Windows Shell 集成。
*   强大的文件管理器。
*   强大的命令行版本。
*   Far Manager 的插件。
*   支持 87 种语言的本地化。
*   适用于 Windows 10/8/7/Vista/XP/2019/2016/2012/2008/2003/2000。

`p7zip` 是 7-Zip 命令行版本到 Linux/Posix 的移植版本。

在 7-Zip 的 SourceForge 页面上，您可以找到论坛、错误报告和功能请求系统。

### 5.2.1 默认安装

对于 64 位 Windows，可以从官方网站（[www.​7-zip.​org/​download.​html](http://www.7-zip.org/download.html)）下载该程序；有 `.exe`、`.msi` 和 `.7z` 格式可供选择。

### 5.2.2 简易安装

`7zr.exe`，一个 32 位的 7-Zip 控制台可执行文件，可以从官方网站下载：[www.​7-zip.​org/​a/​7zr.​exe](http://www.7-zip.org/a/7zr.exe)。正如我们之前建议的，最好将此文件放入 `Programs\bin` 文件夹中，以便在命令行中随时访问。

### 5.2.3 用法

```
C:\Users\User>7zr
7-Zip (r) 22.01 (x86) : Igor Pavlov : Public domain : 2022-07-15
用法: 7zr  [...]  [...] [@listfile]

a : 添加文件到压缩包
b : 基准测试
d : 从压缩包中删除文件
e : 从压缩包中提取文件（不使用目录名）
h : 计算文件的哈希值
i : 显示关于支持格式的信息
l : 列出压缩包内容
rn : 重命名压缩包中的文件
t : 测试压缩包完整性
u : 更新压缩包中的文件
x : 提取文件（包含完整路径）

-- : 停止解析开关和 @listfile
-ai[r[-|0]]{@listfile|!wildcard} : 包含压缩包
-ax[r[-|0]]{@listfile|!wildcard} : 排除压缩包
-ao{a|s|t|u} : 设置覆盖模式
-an : 禁用 archive_name 字段
-bb[0-3] : 设置输出日志级别
-bd : 禁用进度指示器
-bs{o|e|p}{0|1|2} : 设置输出/错误/进度行的输出流
-bt : 显示执行时间统计
-i[r[-|0]]{@listfile|!wildcard} : 包含文件名
-m{Parameters} : 设置压缩方法
-mmt[N] : 设置 CPU 线程数
-mx[N] : 设置压缩级别：-mx1（最快）... -mx9（极限）
-o{Directory} : 设置输出目录
-p{Password} : 设置密码
-r[-|0] : 递归搜索子目录
-sa{a|e|s} : 设置压缩包名称模式
-scc{UTF-8|WIN|DOS} : 设置控制台输入/输出的字符集
-scs{UTF-8|UTF-16LE|UTF-16BE|WIN|DOS|{id}} : 设置列表文件的字符集
-scrc[CRC32|CRC64|SHA1|SHA256|*] : 为 x, e, h 命令设置哈希函数
-sdel : 压缩后删除文件
-seml[.] : 通过电子邮件发送压缩包
-sfx[{name}] : 创建自解压压缩包
-si[{name}] : 从标准输入读取数据
-slp : 设置大页面模式
-slt : 显示 l（列表）命令的技术信息
-snh : 将硬链接存储为链接
-snl : 将符号链接存储为链接
-sni : 存储 NT 安全信息
-sns[-] : 存储 NTFS 备用数据流
-so : 将数据写入标准输出
-spd : 禁用文件名的通配符匹配
-spe : 消除提取命令中根文件夹的重复
-spf : 使用完全限定的文件路径
-ssc[-] : 设置大小写敏感模式
-sse : 如果无法打开某些输入文件，则停止创建压缩包
-ssp : 归档时不更改源文件的最后访问时间
-ssw : 压缩共享文件
-stl : 从最近修改的文件设置压缩包时间戳
-stm{HexMask} : 设置 CPU 线程亲和性掩码（十六进制数）
-stx{Type} : 排除压缩包类型
-t{Type} : 设置压缩包类型
-u[-][p#][q#][r#][x#][y#][z#][!newArchiveName] : 更新选项
-v{Size}[b|k|m|g] : 创建分卷
-w[{path}] : 指定工作目录。空路径表示临时目录
-x[r[-|0]]{@listfile|!wildcard} : 排除文件名
-y : 对所有询问假设为“是”
C:\Users\User>
```

## 5.3 Notepad++

Notepad++ 是一款适用于 Windows 操作系统的免费、开源多功能编辑器，因此它不是跨平台的。其官方网站是 [`​notepad-plus-plus.​org`](https://notepad-plus-plus.org)。

其主要功能包括：
*   多标签页
*   语法高亮
*   列模式编辑：能够处理垂直文本块（“ ![](img/541640_1_En_5_Figab_HTML.gif)一个 Alt 键。它显示一个带有文本 A L T 的矩形块。 + 鼠标选择”或“ ![](img/541640_1_En_5_Figac_HTML.gif)一个 Alt 键。它显示一个带有文本 A l t 的矩形块。 + ![](img/541640_1_En_5_Figad_HTML.gif)一个 Shift 键。它显示一个带有文本 Shift 的矩形块。 + ![](img/541640_1_En_5_Figae_HTML.gif)一个方向键。它显示一个带有文本 Arrow key 的矩形块。”以切换到列模式）
*   代码折叠
*   自动补全（文本、圆括号、花括号和方括号）
*   支持多种文本编码及其相互转换
*   内置 MD5 和 SHA256 哈希计算工具
*   书签

![](img/541640_1_En_5_Fig6_HTML.png)

Notepad++ 的截图。菜单栏包含 12 个选项。已选中“插件”选项，并列出 5 个子选项。已选中“MIME 工具”选项，并列出 14 个子选项。“Base64 解码”选项被高亮显示。一个转换对话框包含 5 个文本栏，分别用于 ASCII、十进制、十六进制、二进制和八进制，并带有“复制”和“插入”两个按钮。

图 5-6

Notepad++ 界面

Notepad++ 支持几乎所有常见的编程语言，并且编辑器的功能可以通过插件进行扩展（图 5-6）。

该编辑器的一个特点是，每组操作都以各种方式进行了扩展。我们来详细讨论一下。在文档中，您可以插入，例如，不同格式的当前日期。ASCII 码插入面板如图所示（图 5-7）。

您可以复制当前完整文件路径、当前文件名、当前目录路径、所有文件名和所有文件路径到剪贴板。

提供了八种大小写转换选项，特别是大小写反转和随机化。特别值得注意的是行操作：可以克隆行、删除重复行、排序、拆分、合并、上下移动、插入/删除空行、反转行顺序、随机重排行，以及根据不同规则排序。

支持 Windows、Linux 和 Mac OS 的行尾格式。

用户可以修剪前导和尾随空格（可同时或分别进行），将行尾转换为空格，并在 ![](img/541640_1_En_5_Figaf_HTML.gif)一个 Tab 键。它显示一个带有文本 TAB 的矩形块。 和 ![](img/541640_1_En_5_Figag_HTML.gif)一个空格键。它显示一个带有文本 Space 的矩形块。 之间进行各种组合的转换。这些操作可以在 *编辑* -> *空白* 菜单项中选择。打开的文件可以设置为只读。

![](img/541640_1_En_5_Fig7_HTML.png)

Notepad++ 的截图。菜单栏包含 12 个选项。已选中“插件”选项，并列出 5 个子选项。已选中“MIME 工具”选项，并列出 14 个子选项。“Base64 解码”选项被高亮显示。一个列和多选区编辑器对话框包含用于插入选项的文本和数字。右侧是 ASCII 码插入面板的表格。

图 5-7

Notepad++ ASCII 码插入面板

### 5.3.1 默认安装

您应通过 [`​github.​com/​notepad-plus-plus/​notepad-plus-plus/​releases/​download/​v8.​4.​9/​npp.​8.​4.​9.​Installer.​x64.​exe`](https://github.com/notepad-plus-plus/notepad-plus-plus/releases/download/v8.4.9/npp.8.4.9.Installer.x64.exe) 下载以进行标准安装。

### 5.3.2 简易安装

Notepad++ 提供了几种简易安装选项；请访问以下链接：下载您选择的压缩包并将其解压到 `Programs` 目录。如有必要，您可以在桌面上创建一个快捷方式以便快速启动。
1.  [`​github.​com/​notepad-plus-plus/​notepad-plus-plus/​releases/​download/​v8.​4.​9/​npp.​8.​4.​9.​portable.​x64.​zip`](https://github.com/notepad-plus-plus/notepad-plus-plus/releases/download/v8.4.9/npp.8.4.9.portable.x64.zip)
2.  [`​github.​com/​notepad-plus-plus/​notepad-plus-plus/​releases/​download/​v8.​4.​9/​npp.​8.​4.​9.​portable.​x64.​7z`](https://github.com/notepad-plus-plus/notepad-plus-plus/releases/download/v8.4.9/npp.8.4.9.portable.x64.7z)
3.  [`​github.​com/​notepad-plus-plus/​notepad-plus-plus/​releases/​download/​v8.​4.​9/​npp.​8.​4.​9.​portable.​minimalist.​x64.​7z`](https://github.com/notepad-plus-plus/notepad-plus-plus/releases/download/v8.4.9/npp.8.4.9.portable.minimalist.x64.7z)
下载您选择的压缩包并将其解压到 `Programs` 目录。如有必要，您可以在桌面上创建一个快捷方式以便快速启动。

## 5.4 lessmsi

其官方网站为 [`​lessmsi.​activescott.​com`](https://lessmsi.activescott.com)。

这是一款小巧而优秀的开源工具，用于查看和提取 Windows Installer（`.msi`）文件的内容。它也被称为 Less Msiérables 或 `lessmsi`。当用户因缺少管理员权限而无法安装某个程序时，这款工具会非常有用。

通常，在这种情况下，用户会发现其实可以从 msi 安装包中提取出该程序，而这款工具正好能帮上忙。

这是一款兼具图形用户界面和命令行界面的实用工具，可用于查看和提取 MSI 文件的内容。

### 5.4.1 简易安装

通过 [`​github.​com/​activescott/​lessmsi/​releases/​download/​v1.​10.​0/​lessmsi-v1.​10.​0.​zip`](https://github.com/activescott/lessmsi/releases/download/v1.10.0/lessmsi-v1.10.0.zip) 下载。此外，也可以通过 Chocolatey 包管理器进行安装。

只需将压缩包解压到 `Programs\lessmsi-1.10.0` 目录即可：

```
D:\Programs\lessmsi-1.10.0>dir
Volume in drive D is DATA
Volume Serial Number is 0ACA-8C17
Directory of D:\Programs\lessmsi-1.10.0
03/14/2023  11:29 AM              .
03/14/2023  11:29 AM              ..
11/04/2021  03:24 AM             8,704 AddWindowsExplorerShortcut.exe
10/10/2020  09:56 AM            19,968 LessIO.dll
11/04/2021  03:24 AM           105,984 lessmsi-gui.exe
11/04/2021  03:23 AM               172 lessmsi-gui.exe.config
11/04/2021  03:24 AM            25,600 lessmsi.core.dll
11/04/2021  03:24 AM            28,672 lessmsi.exe
11/04/2021  03:23 AM               176 lessmsi.exe.config
11/25/2018  02:07 PM            13,312 libmspackn.dll
11/25/2018  02:07 PM           167,936 mspack.dll
11/04/2021  03:23 AM         1,015,808 wix.dll
11/04/2021  03:23 AM           188,416 wixcab.dll
11 File(s)      1,574,748 bytes
2 Dir(s)  503,857,192,960 bytes free
```

### 5.4.2 使用方法

下载 zip 文件后，双击 `lessmsi.exe` 即可运行该应用程序。

你也可以通过命令行提取文件。这在自动化脚本中常被用于从 MSI 中提取文件或信息。命令行提取方式如下：

```
lessmsi x  []
```

以下是一个解包 msi 包 `VCForPython27.msi` 的示例；这是来自微软官方网站的 Visual C++ 2009 for Python 2.7，是 Python 2.7 所需的组件。如果以标准方式安装此包，它会被安装到系统用户目录的深处，并且如果用户账户名包含 Unicode 字符或空格，则无法正常工作。使用 `lessmsi`，可以轻松地将此产品解包并复制到 `Programs\VCForPython27` 目录，且包能无错误运行（图 5-8）。

`lessmsi` 还可以集成到 Windows 资源管理器中，这样用户就可以右键单击 Windows Installer 文件（`.msi` 文件），并选择“提取文件”将其直接提取到当前文件夹。可以通过菜单项“编辑 -> 首选项”动态启用/禁用 Shell 集成。

MSI 表查看器 Windows Installer 文件（`.msi` 文件）基于内部数据库表。`lessmsi` 提供了这些表的查看器。这对于经常处理安装程序的人来说非常有用。

![](img/541640_1_En_5_Fig8_HTML.png)

less MSIerables 的截图。它包含一个菜单栏、文件地址栏以及四个选项卡：提取文件、表视图、摘要和流。一个表格列出了名称、目录、组件、大小和版本。底部有全选、取消全选和提取按钮。

图 5-8

lessmsi

## 5.5 WinCDEmu

挂载 ISO 镜像的最佳程序之一是 WinCDEmu，这是一款开源的 CD/DVD/BD 模拟器（[`​wincdemu.​sysprogs.​org`](https://wincdemu.sysprogs.org)）；该程序有一个便携版（[`​wincdemu.​sysprogs.​org/​portable`](https://wincdemu.sysprogs.org/portable)）。一个便携式的单一可执行文件可在所有版本的 Microsoft Windows（10/8.1/8/7/2008/Vista/2003/XP）上运行，支持 x86 和 x64 平台。无需重启系统。WinCDEmu 具有以下特点：
*   免费用于任何用途
*   轻量，仅约 670 KB
*   易于使用，只需运行下载的便携版 exe 文件

### 5.5.1 简易安装

便携版的下载链接为 [`​github.​com/​sysprogs/​WinCDEmu/​releases/​download/​v4.​1/​PortableWinCDEmu​-4.​0.​exe`](https://github.com/sysprogs/WinCDEmu/releases/download/v4.1/PortableWinCDEmu-4.0.exe)。只需将此单一可执行文件放入`Programs\bin`文件夹即可。

### 5.5.2 使用方法

当然，WinCDEmu 需要管理员权限才能创建虚拟设备并挂载 ISO 镜像。在 Windows 10 及更高版本上，完全不需要此类额外软件。只需在资源管理器窗口中右键单击 ISO 镜像，然后选择“挂载”菜单项即可。系统会自动创建设备、分配盘符并挂载镜像，无论用户是否拥有管理员权限。

然而，某些程序（如 UltraISO 或 WinRar）可能会拦截 ISO 文件的上下文菜单项，并将其替换为自己的操作（如“提取”）。这正是 WinCDEmu 大显身手的时候！在这种情况下，只需启动 WinCDEmu 并选择要挂载的 ISO 镜像即可。

## 5.6 总结

在本章中，我们讨论了几款非常实用的免费软件。

其中包括一款文件与归档管理器、一款多功能（支持多种格式）的归档实用工具、一款用于解包标准 Windows 安装包（msi）的实用工具，以及一款用于挂载 ISO 镜像的小程序。

此外，所有这些程序都不需要传统安装——它们可以以压缩包形式下载，解压后即可开始使用。而且，它们体积都非常小巧。