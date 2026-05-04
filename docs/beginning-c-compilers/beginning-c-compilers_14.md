# 14. OpenSSL

OpenSSL 是一个流行的开源跨平台密码学库。除了众所周知的密码算法和哈希函数外，该库还实现了 SSL 和 TLS 协议；互联网上许多使用 HTTPS 协议的网站都使用了这个库。

该库的源代码可以从官方网站（[www.​openssl.​org](http://www.openssl.org)）下载。版本 3.1.0 可以通过 [www.​openssl.​org/​source/​openssl-3.​1.​0.​tar.​gz](http://www.openssl.org/source/openssl-3.1.0.tar.gz) 下载。

OpenSSL 可以在 Windows 下使用 Microsoft C/C++ 和 MinGW 编译器构建，并且与普遍看法相反，其构建过程并不十分耗时。



## 14.1 使用 MinGW 构建

使用 MinGW 编译器构建库自然需要 MSYS。遗憾的是，第一个版本的 MSYS 并不适用，因为它附带的 Perl 解释器版本存在问题：

![](img/541640_1_En_14_Figaaa_HTML.png)

一张命令行界面的截图显示了四行内容。第 1 到 4 行包括：`bash-3.1$ ./Configure mingw64`，以及 `BEGIN failed--compilation aborted at ./Configure line 12`。

另一个免费的 Perl 解释器实现——Strawberry Perl——也无法解决这个问题：

![](img/541640_1_En_14_Figaab_HTML.png)

一张命令行界面的文本截图显示了 4 行内容，内容为：`This perl implementation doesn't produce Unix like paths. This Perl version, 5.32.1 for MSWin32 by 64 multi-thread`。

这时，MSYS2 就派上了用场。我们提醒您，该环境拥有自己的包管理器，允许您即时安装缺失的包（程序）。在 MSYS2 环境中，构建该库极其简单；我们将逐步描述此过程。将下载的 *openssl-3.1.0.tar.gz* 库存档复制到，例如，*E:\Users* 目录，然后使用我们的 *msys2[.bat]* 命令启动 MSYS2 环境，并在 MSYS2 环境中进入此目录（注意路径输入格式）：

![](img/541640_1_En_14_Figaac_HTML.png)

命令行界面中的一条命令。第 1 行：`Berik@Berik-Mobile MSYS~`。第 2 行：`$ cd /e/Users`。第 3 行：`Berik@Berik-Mobile MSYS /e/Users`。第 4 行：`$ ls`。第 5 行：`openssl-3.1.0.tar.gz`。

现在解压存档并进入库的源代码目录：

![](img/541640_1_En_14_Figaad_HTML.png)

命令行界面中的一条命令。第 1 行：`Berik@Berik-Mobile MSYS /e/Users`。第 2 行：`$ tar zxf openssl-3.1.0.tar.gz && cd openssl-3.1.0`。

让我们选择 MinGW 编译器的版本。注意：*'f'* 代表我们 *Programs* 目录所在的驱动器盘符；您必须将其替换为您自己的 *Programs* 目录的驱动器盘符！

![](img/541640_1_En_14_Figaae_HTML.png)

命令行界面中的一条命令。第 1 行：`Berik@Berik-Mobile MSYS /e/Users/openssl-3.1.0`。第 2 行：`$ export PATH=/f/Programs/mingw64-8.1.0/bin:$PATH`。

在文件 *INSTALL.md*、*NOTES-UNIX.md*、*NOTES-WINDOWS.md* 和 *README.md* 中，您可以找到关于构建和使用该库的信息；为了后续工作，我们将运行 *Configure* 脚本：

![](img/541640_1_En_14_Figaaf_HTML.png)

命令行界面中 configure 脚本的截图。输出包括：`OpenSSL has been successfully configured. If you are new to OpenSSL, you might want to consult the Troubleshooting section in the INSTALL.md file first.`

后续命令则完全直接明了，即通过顺序命令执行库的构建、测试和安装：

![](img/541640_1_En_14_Figaag_HTML.png)

命令行界面中的一条命令。第 1 行：`Berik@Berik-Mobile MSYS /e/Users/openssl-3.1.0`。第 2 行：`$ make`。

![](img/541640_1_En_14_Figaah_HTML.png)

命令行界面中的一条命令。第 1 行：`Berik@Berik-Mobile MSYS /e/Users/openssl-3.1.0`。第 2 行：`$ make test`。

![](img/541640_1_En_14_Figaai_HTML.png)

命令行界面中的一条命令。第 1 行：`Berik@Berik-Mobile MSYS /e/Users/openssl-3.1.0`。第 2 行：`$ make install`。

该库可以由不同版本的 MinGW 编译器构建：例如，我们也使用了 MinGW 4.8.1 版本。每当使用不同版本的编译器构建库时，请记住新版本会覆盖旧版本。



## 14.2 使用 Microsoft C/C++ 编译器构建

要构建该库，我们需要 Netwide Assembler 和一些 Perl 解释器的实现，最好是免费的，我们推荐使用 Strawberry Perl。请注意，这两个软件包也适用于较旧版本的 Windows（我们在 Windows 7 SP1 上进行了测试）。

根据该产品的官方网站（[www.​nasm.​us](http://www.nasm.us)）的介绍：

> Netwide Assembler (NASM)，一款适用于 x86 CPU 架构的汇编器，可移植到几乎所有现代平台，并为许多新旧平台生成代码

我们可以选择从 [www.​nasm.​us/​pub/​nasm/​releasebuilds/​2.​16.​01/​win64](http://www.nasm.us/pub/nasm/releasebuilds/2.16.01/win64) 下载：

![](img/541640_1_En_14_Figaaj_HTML.png)

一个命令行界面中的命令。包含 nasm-2.16.01-installer-x64.exe，2022-12-21，1.0 M 可安装。输入符号，包。nasm-2.16.01-win64.zip，2022-12-21，494 K 仅可执行文件。

根据我们的设置，我们将选择便携版本：[www.​nasm.​us/​pub/​nasm/​releasebuilds/​2.​16.​01/​win64/​nasm-2.​16.​01-win64.​zip](http://www.nasm.us/pub/nasm/releasebuilds/2.16.01/win64/nasm-2.16.01-win64.zip)。

将此压缩包解压到 *Programs\nasm-2.16.01* 目录，并创建一个批处理文件 *nasm.bat* 以快速启动 NASM 环境，然后像往常一样，将此文件放置在 *Programs\bin* 目录中：

![](img/541640_1_En_14_Figaak_HTML.png)

一段代码。第 1 行：@echo off。第 2 行：set PATH=%~d0\Programs\nasm-2.16.01;%PATH%。

Strawberry Perl，一个免费的 Perl 解释器实现，其创建者在该产品的官方网站（[`​strawberryperl.​com`](https://strawberryperl.com)）上宣传为：

> Strawberry Perl 是一个适用于 MS Windows 的 Perl 环境，包含运行和开发 Perl 应用程序所需的一切。它被设计为尽可能接近 UNIX 系统上的 Perl 环境

Strawberry Perl 有不同的版本，可以在 [`​strawberryperl.​com/​releases.​html`](https://strawberryperl.com/releases.html) 找到。同样，我们提供一个便携版本：[`​strawberryperl.​com/​download/​5.​32.​1.​1/​strawberry-perl-5.​32.​1.​1-64bit-portable.​zip`](https://strawberryperl.com/download/5.32.1.1/strawberry-perl-5.32.1.1-64bit-portable.zip)。

将此压缩包解压到 `Programs\Strawberry-Perl-5.32.1.1` 目录，并在 `Programs\bin` 目录中创建一个批处理文件 *sperl.bat* 以快速启动 Perl 环境：

我们将下载的 *openssl-3.1.0.tar.gz* 库压缩包放置在，例如，*E:\Users* 目录中，然后运行 *msys* *[.* *bat* *]* 命令并进入此目录：

![](img/541640_1_En_14_Figaal_HTML.png)

一个 4 行代码。第 1 行：@echo off。最后一行：set PATH=%~d0\%Perl Dir%\perl\site\bin;%PATH%。

我们将下载的

![](img/541640_1_En_14_Figaam_HTML.png)

一个命令。第 1 行：C:\Users>msys。第 2 行：C:\Users>cd /d E:\Users。

现在解压压缩包并进入包含库源代码的目录：

![](img/541640_1_En_14_Figaan_HTML.png)

一个命令包含两个指向文件夹 E 的路径。

注意

我们只需要 MSYS 来解压 *.tar.gz* 压缩包。你也可以使用 Far 来完成此操作。

现在我们依次运行批处理文件 *nasm[.bat]* 和 *sperl* *[.* *bat* *]* 以激活 Netwide Assembler 环境和 Strawberry Perl：

![](img/541640_1_En_14_Figaao_HTML.png)

一个命令行界面，包含两个指向文件夹 E 的路径，带有 nasm 和 sper1。



最后，我们使用以下命令激活 EWDK 环境：

![](img/541640_1_En_14_Figaap_HTML.png)

一条包含 E 盘文件夹路径的命令。

在此，我们做一个重要说明。我们的批处理文件 *vc.bat* 用于初始化编译和构建标准 C/C++ 程序的命令行。OpenSSL 库在 Windows 下构建时，会使用 Windows API 和 Windows Sockets 函数，因此我们需要运行以下命令：

以避免出现找不到 *winsock2.h* 和 *winapifamily.h* 的错误信息。你还需要运行以下命令：

![](img/541640_1_En_14_Figaaq_HTML.png)

一条命令。第 1 行：`set INCLUDE=X:\Program Files\Windows`。第 3 行：`Kits\10\Include\10.0.22621.0\shared;%INCLUDE%`。

以避免出现关于

以避免出现找不到资源编译器 *rc.exe* 的错误信息。请注意，盘符 *'X:'* 指的是挂载 ISO 文件或 EWDK 文件夹的驱动器盘符。

![](img/541640_1_En_14_Figaar_HTML.png)

一条命令。第 1 行：`set PATH=X:\Program Files\Windows`。第 2 行：`Kits\10\bin\10.0.22621.0\x64;%PATH%`。

以避免出现资源编译器

完成以上步骤后，你可以运行配置脚本：

这将生成一个 makefile 来构建库并将其安装到默认目录。这些目录在文档中有描述；以下是 *INSTALL.md* 文件的一个片段：

![](img/541640_1_En_14_Figaas_HTML.png)

一条命令：`E:\Users\openssl-3.1.0>perl Configure VC-WIN64A`。

这将生成一个 makefile 来构建库并将其安装到默认目录。这些目录在文档中有描述；以下是

![](img/541640_1_En_14_Figaat_HTML.png)

来自 INSTALL.md 文件的截图。第 1 行：`### openssldir`。最后三行：`The top of the installation directory tree. Defaults are, Unix: /usr/local. Windows: C:\Program Files\OpenSSL`。

默认情况下，这些目录嵌套在 *C:\Program Files* 目录下，该目录受写入保护，需要你以管理员权限运行命令提示符。因此，我们将为安装库选择一个不同的目录：库本身安装在 *Programs\OpenSSL* 文件夹，配置文件安装在 *Programs\OpenSSL\SSL* 文件夹。因此，我们将使用以下参数调用 Configure 脚本：

![](img/541640_1_En_14_Figaau_HTML.png)

配置脚本的截图，输出内容为：`OpenSSL has been successfully configured`。如果你是 OpenSSL 新手，建议先查阅 INSTALL.md 文件中的“故障排除”部分。

现在开始构建库：

![](img/541640_1_En_14_Figaav_HTML.png)

一条命令：`E:\Users\openssl-3.1.0>nmake`。

构建完成后，我们开始测试库：

![](img/541640_1_En_14_Figaaw_HTML.png)

一条命令：`E:\Users\openssl-3.1.0>nmake test`。输出内容的最后一行：`Result: PASS`。

最后，使用以下命令安装库：

该库现已成功构建，可以投入使用。

![](img/541640_1_En_14_Figaax_HTML.png)

一条命令：`E:\Users\openssl-3.1.0>nmake install`。

该库现已成功构建，可以投入使用。

## 可能遇到的问题

这里我们指出几个与 Microsoft C/C++ 编译器相关的、不太明显的错误。

*   如果系统中未设置 *TMP* 环境变量，则可能出现以下错误：

![](img/541640_1_En_14_Figaay_HTML.png)

CLI 截图，包含 `cl : Command line error D8050 : Cannot execute 'X:\Program` 第 1 行，最后一行是 `Stop`。

*   在运行

![](img/541640_1_En_14_Figaaz_HTML.png)

一条命令：`E:\Users\openssl-3.1.0>vc64`。

命令之前，先运行以下命令；否则，例如在 Windows 7 SP1 下，可能会收到以下错误信息：

> 程序无法启动，因为计算机中丢失 *mspdb100.dll*。请尝试重新安装程序以解决此问题。

![](img/541640_1_En_14_Figaaaa_HTML.png)

一条命令：`E:\Users\openssl-3.1.0>perl Configure ...`。

命令；否则，例如在 Windows 7 SP1 下，可能会收到以下错误信息：

## 14.3 结论

本章介绍了如何使用 MinGW 和 Microsoft C/C++ 编译器构建另一个流行的 OpenSSL 加密库。使用 Microsoft C/C++ 编译器构建存在一些陷阱；而使用 MinGW 构建则极其简单；不过，这是唯一一次我们使用 MSYS2 而非 MSYS 的情况。



