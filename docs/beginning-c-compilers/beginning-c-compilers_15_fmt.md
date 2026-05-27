# 15. 进程黑客

进程黑客（Process Hacker）是一款由爱好者开发的免费开源多功能实用工具。它对系统编程、计算机与网络安全领域的专家、调试软件直至驱动程序的开发者，乃至普通用户（甚至不一定是高级用户）都非常有用。

例如，有时你需要找出是哪个打开的文件或资源导致你无法删除文件夹或关闭窗口——进程黑客能帮你快速查明。

该工具设计用于 Windows 7 及以上版本；支持 32 位和 64 位版本。官方网站是 [`processhacker.sourceforge.io`](https://processhacker.sourceforge.io)。

以下是该工具的主要功能，摘自旧版官方网站：

*   带有高亮显示的系统活动详细概览。
*   图表和统计信息可让你快速追踪资源占用大户和失控进程。
*   无法编辑或删除文件？发现哪些进程正在使用该文件。
*   查看哪些程序拥有活跃的网络连接，并在必要时关闭它们。
*   获取磁盘访问的实时信息。
*   查看详细的堆栈跟踪，支持内核模式、WOW64 和 .NET。
*   超越 `services.msc`：创建、编辑和控制服务。
*   小巧、便携，无需安装。
*   100% 免费软件（GPL v3）。

当然，如此强大的功能离不开内核模式驱动程序的支持，进程黑客包含一个类似的驱动程序 `KProcessHacker`，其源代码也是免费提供的。作为该工具源代码的一部分，该驱动程序已附带证书构建完成，这是因为根据微软的要求，内核模式驱动程序必须拥有数字签名证书。^(²⁰)

根据文档，内核模式驱动程序提供了额外的功能，包括：

*   捕获内核模式堆栈跟踪
*   更高效地枚举进程句柄
*   检索文件句柄的名称
*   检索 `EtwRegistration` 对象的名称
*   设置句柄属性

自 2022 年 6 月起，进程黑客工具由 Winsiderss 开发并更名为 System Informer；该工具的开发者中出现了微软员工。进程黑客的一位开发者发布了以下帖子（[`github.com/winsiderss/systeminformer/issues/1286`](https://github.com/winsiderss/systeminformer/issues/1286)）：

> 在我们从 Process Hacker 迁移到 System Informer 期间，项目处于维护状态。
> 
> 我们请求社区在我们迁移期间保持耐心。
> 
> *   Process Hacker 正在更名为 System Informer。项目现在归 Winsiderss 所有。我们感谢 @ionescu007 和 @yardenshafir 的支持。
> *   在此期间，主分支将不稳定。请在开启新问题前仔细考虑。请尽量不要开启与迁移相关的问题。团队回复可能会很慢。我们并非忽视你们。
> *   在此期间，我们请求将所有功能请求、增强或拉取请求保留到迁移之后。如果你确实创建了功能请求，我们很可能会“按计划关闭”，并请你在迁移后重新开启。
> 
> 我们和你们一样期待官方 3.x 版本的发布。
> 
> 已经有一些关于功能请求和/或 bug 的问题被开启，这些问题直接与迁移工作导致的主分支不稳定有关，或者是一些询问“发生了什么？”的通用问题。我们希望在此保持讨论开放，但如果为了让我们能够集中精力，我们会在迁移期间锁定项目。
> 
> 我们正在尽最大努力在本月底前完成这项工作。
> 
> 再次感谢你们的耐心。我们会确保尽可能提供更新。

然而，进程黑客的源代码可在此处获取：[`sourceforge.net/projects/processhacker`](https://sourceforge.net/projects/processhacker)。包括最新版本在内的所有版本也可以从 [`sourceforge.net/projects/processhacker/files/processhacker2`](https://sourceforge.net/projects/processhacker/files/processhacker2) 下载。至于 System Informer，我们认为其功能将会大幅缩减，而进程黑客的功能非常丰富；此外，该工具还拥有丰富的插件集，这些插件也可以从源代码下载和构建。

## 15.1 使用微软 C/C++ 编译器构建

要构建进程黑客，你需要 Visual Studio 2019 或更高版本。为此，你需要从项目根目录的 `build` 文件夹中运行 `build_release.cmd` 批处理文件，或者在 Visual Studio 环境中打开工具本身的 `ProcessHacker.sln` 文件和插件的 `Plugins.sln` 文件。

### 15.1.1 构建驱动程序

正如我们之前提到的，这一步可以跳过。如有必要，驱动程序的构建过程与工具本身大致相同。

### 15.1.2 构建实用工具

我们将使用 `MSBuild` 和 `EWDK` 进行构建。首先，将源代码解压到一个文件夹中，例如 `J:\Users\processhacker-2.39-src`。在此文件夹的根目录下，有一个解决方案文件 `ProcessHacker.sln`，我们将使用 `MSBuild` 对其进行处理。将 `EWDK` 挂载到 `X:` 盘（参见第 96、99 和 101 页）并激活构建环境：

![](img/541640_1_En_15_Figaaa_HTML.png)

并将目录更改为

![](img/541640_1_En_15_Figaab_HTML.png)

如果我们立即以这种形式给出构建命令

![](img/541640_1_En_15_Figaac_HTML.png)

那么我们会得到一个错误，因为默认解决方案配置为使用 Visual Studio 2019（`Platform Toolset = v142`）进行构建，而在我们使用的 `EWDK` 中，此属性的值为 `143`（参见表 9-5）。我们不会修改解决方案文件，而是在命令行中设置属性值：

![](img/541640_1_En_15_Figaad_HTML.png)

接下来，编译器会报错，提示缺少文件 `windows.h`、`winapifamily.h` 和 `ctype.h`。这些文件位于以下目录中（可以使用 Far Manager 轻松找到，方法是转到 `X:` 盘，然后按下 ![](img/541640_1_En_15_Figa_HTML.gif)Alt 键图标 + ![](img/541640_1_En_15_Figb_HTML.gif)F7 键图标）：

![](img/541640_1_En_15_Figaae_HTML.png)

而 `ctype.h` 可以同时在两个位置找到：

![](img/541640_1_En_15_Figaaf_HTML.png)

这些路径同样可以通过命令行传递，通过设置属性

![](img/541640_1_En_15_Figaag_HTML.png)

然而，将长路径添加到命令行相当繁琐，而且每次构建时都必须这样做。这里，我们将使用*响应*文件（参见第 105 页），并创建名为 `ph.rsp` 的文件：

![](img/541640_1_En_15_Figaah_HTML.png)

此文件可以放在解决方案文件旁边的根文件夹中。

现在我们可以使用这个文件了：

![](img/541640_1_En_15_Figaai_HTML.png)

下一步，你会遇到类似这样的编译器错误

![](img/541640_1_En_15_Figaaj_HTML.png)

原因是 `FLS_MAXIMUM_AVAILABLE` 宏在 `winnt.h`（`EWDK`）和 `ntpsapi.h`（Process Hacker）中都有定义。通常，这不是错误，可以通过将编译器选项（参见第 186 页）`TreatWarningAsError` 设置为 `False` 来抑制。但是，`MSBuild` 不允许在命令行中使用此选项：`/p:TreatWarningAsError=False` 和 `/p:DisableSpecificWarnings=C4005` 属性都不起作用！

不过，这里有一个简单的解决方法——通过命令行设置 `CL` 环境变量可以解决这个问题（参见第 103 页）！只需运行命令

![](img/541640_1_En_15_Figaak_HTML.png)

注意
下次，请在执行 `LaunchBuildEnv.cmdamd64` 命令之前执行此操作。

重新运行构建解决方案的命令后，我们现在会因缺少对象库文件 `ntdll.lib`、`LIBCMT.lib` 和 `libucrt.lib` 而出现链接器错误。这些文件位于以下文件夹中：

![](img/541640_1_En_15_Figaal_HTML.png)

同样，这些路径可以通过定义属性

![](img/541640_1_En_15_Figaam_HTML.png)

来通过命令行传递，但我们将像处理 `IncludePath` 一样，直接将它们添加到 `ph.rsp` 响应文件中：

![](img/541640_1_En_15_Figaan_HTML.png)

此后，Process Hacker 的构建过程就不会再引起问题了。

注意
如果你的 `EWDK` 挂载在不同的驱动器上，请将 `ph.rsp` 响应文件中的驱动器号 `X:` 更改为你自己的驱动器号。

## 15.2 结论

在本章中，我们详细展示了如何使用 `EWDK` 构建著名的 Process Hacker 实用工具及其内核模式驱动程序。该实用工具的源代码是一组组合成解决方案的 Visual Studio 项目；我们使用了 `MSBuild` 构建系统进行构建。我们还展示了如何避免在使用默认 `EWDK` 环境设置时可能出现的错误。

# A

## AES 对称加密算法实现 153–155

## API 设置转发器 DLLs 129

## 归档

扩展名：`.gz`38 `.rar`38 `.tar`38 `.tar.gz`38 `.tar.xz`38 `.7z`38 `.zip`38
格式 88

## 支持的归档格式

- APFS 42
- AR 42
- ARJ 42
- BZIP2 42
- CAB 42
- CHM 42
- CPIO 42
- CramFS 42
- DMG 42
- EXT 42
- FAT 42
- GPT 42
- GZIP 42
- HFS 42
- IHEX 42
- ISO 42, 96
- LZH 42
- LZMA 42
- LZMA2 42
- MBR 42
- MSI 42
- NSIS 42
- NTFS 42, 99
- QCOW2 42
- RAR 42
- RPM 42
- 7z 42
- SquashFS 42
- TAR 42
- UDF 42
- UEFI 42
- VDI 42
- VHD 42
- VHDX 42
- VMDK 42
- WIM 42
- XAR 42
- XZ 42
- Z 42
- ZIP 42, 96

## 汇编语言 19, 123, 125

# B

## `bash` shell 155

## BCryptGenRandom 151

## Boost 库 146

## Borland C/C++ 编译器 86

## 构建软件

### 跨平台 32–33

- `Cygwin` 32
- 在 Unix 系统上的过程（*参见* Unix 系统）
- 在 Windows 系统上的过程（*参见* Windows 系统）

## C

## C/C++ 语言 17–18

- `c.cpp` 辅助程序 123

## 经典编译语言 85

## CL 任务参数

- `AdditionalIncludeDirectories` 171
- `AdditionalOptions` 176
- `AdditionalUsingDirectories` 176
- `AlwaysAppend` 177
- `AssemblerListingLocation` 177
- `AssemblerOutput` 177
- `BasicRuntimeChecks` 177
- `BrowseInformation` 177
- `BrowseInformationFile` 177
- `BufferSecurityCheck` 178
- `BuildingInIDE` 178
- `CallingConvention` 178
- `CompileAs` 178
- `CompileAsManaged` 178
- `CreateHotpatchableImage` 179
- `DebugInformationFormat` 179
- `DisableLanguageExtensions` 179
- `DisableSpecificWarnings` 179
- `EnableEnhancedInstructionSet` 179
- `EnableFiberSafeOptimizations` 180
- `EnablePREfast` 180
- `ErrorReporting` 180
- `ExceptionHandling` 180
- `ExpandAttributedSource` 180
- `FavorSizeOrSpeed` 180–181
- `FloatingPointExceptions` 181
- `FloatingPointModel` 181
- `ForceConformanceInForLoopScope` 181
- `ForcedIncludeFiles` 181
- `ForcedUsingFiles` 181
- `FunctionLevelLinking` 181
- `GenerateXMLDocumentationFiles` 182
- `IgnoreStandardIncludePath` 182
- `InlineFunctionExpansion` 182
- `IntrinsicFunctions` 182
- `MinimalRebuild` 182
- `MinimalRebuildFromTracking` 188
- `MultiProcessorCompilation` 182
- `ObjectFileName` 183
- `ObjectFiles` 183
- `OmitDefaultLibName` 183
- `OmitFramePointers` 183
- `OpenMPSupport` 183
- `Optimization` 183
- `PrecompiledHeader` 183–184
- `PrecompiledHeaderFile` 184
- `PrecompiledHeaderOutputFile` 184
- `PreprocessKeepComments` 184
- `PreprocessorDefinitions` 184
- `PreprocessOutput` 184
- `PreprocessOutputPath` 184
- `PreprocessSuppressLineNumbers` 184
- `PreprocessToFile` 185
- `ProcessorNumber` 185
- `ProgramDataBaseFileName` 185
- `RuntimeLibrary` 185
- `RuntimeTypeInfo` 185
- `ShowIncludes` 185
- `SmallerTypeCheck` 185
- `Sources` 186
- `StringPooling` 186
- `StructMemberAlignment` 186
- `SuppressStartupBanner` 186
- `TLogReadFiles` 188
- `TLogWriteFiles` 188
- `TrackerLogDirectory` 186
- `TrackFileAccess` 188
- `TreatSpecificWarningsAsErrors` 186
- `TreatWarningAsError` 186–187
- `TreatWChar_tAsBuiltInType` 187
- `UndefineAllPreprocessorDefinitions` 187
- `UndefinePreprocessorDefinitions` 187
- `UseFullPaths` 187
- `UseUnicodeForAssemblerListing` 187
- `WarningLevel` 187
- `WholeProgramOptimization` 188
- `XMLDocumentationFileName` 188

## Visual Studio 和 Microsoft C/C++ 编译器版本 171–176

## CMake

- `CMakeLists.txt` 和标准 `Makefiles` 81
- 默认安装 81
- 简易安装 82–83
- 函数 81
- GUI 界面 82

## C# 面向对象语言 20–22

## Code::Blocks

- 二进制文件 69
- 编译器列表 70, 72
- `Dev-C++` 项目 69
- 特性 68
- 首次启动 70, 71
- `Hello World` 70, 74
- IDE 68–69
- 来自 EWDK 的 `INCLUDE` 和 `LIB` 目录 70, 73
- Microsoft Visual C++ 项目 69
- 开源开发环境 68
- 使用来自 EWDK 的编译器 70, 73

## 命令行

- 命令行界面 (CLI) 访问管理 60–61
- 优点，shells 52
- 从资源管理器打开命令行 53
- `ConEmu` 61–62
- 缺点，shells 52
- 环境变量（*参见* 环境变量）
- 资源管理器 52
- 图形化 shell 52
- 启动和执行命令 53–55
- 嵌套目录 51
- 操作系统 51–52
- 路径分隔符 55
- 操作系统的 shell 52
- Unix 系统 52
- Windows GUI 52
- Windows 标准命令行 55–56

## 命令

### 获取帮助 5

### 系统命令

- `cd` 5
- `cls` 5
- `dir` 5
- `echo` 2, 5
- `external` 5
- `internal` 5
- `path` 5
- `set` 2, 5
- `xcopy` 3, 5

## 通用对象文件格式 (COFF) 92

## 编译器定义 85

- Fortran 85, 86, 106–108
- GNU C/C++ 85
- 输入/输出 85
- Intel C/C++ 106–108
- 解释器 85
- Microsoft C/C++ 128, 142

## Microsoft C/C++ 优化编译器

- 默认安装 93–94
- 使用 EWDK 简易安装 95
- 可执行文件 92, 93
- 选项 102
- 与 EWDK 一起使用 101
- *另请参阅* Microsoft C/C++ 优化编译器
- `MinGW`（*另请参阅* Minimalist GNU for Windows (`MinGW`)）86, 142, 147
- 误解 92
- 目标代码 85
- 目标文件 85
- 程序单元 85

## `ConEmu` 61–62

## `cryptlib.lib` 库 155

## Crypto++

- AES 实现 153–155
- 算法 150
- 定义 149
- 历史 149
- 信息压缩/解压缩 151
- Microsoft C/C++ 编译器 152–153
- `MinGW` 编译器命令 152
- 默认标志 151
- 文件夹创建 152
- 指令 151
- 基于密码的密钥派生函数 150
- PRNGs 150
- 支持的编译器和 IDE 149
- 包装类 151
- `Crypto++AES.cpp` 源代码文件 155

## C 标准库 122 123

# D

## `DAEMON Tools Lite` 6

## 设备

- 挂载 5–6
- 虚拟 6

## `dosmth` 内部命令 53, 54

## `dumpbin` 120

## 动态库 110, 120–122

- 使用 Microsoft C/C++ 创建 114–115
- 使用 `MinGW` 创建 112–113
- `.dll` 114
- `dumpbin` 工具/`/EXPORTS` 选项 117
- `/EHsc` 选项 115
- `-fpic` 选项 114
- `hello.h` 115, 116
- `link` 工具/`/DLL` 选项 116
- 修改后的文件 113
- `_MSC_VER` 常量 116
- 目标文件 115
- `-shared` 选项 114
- `shellofirst.cpp` 和 `shellosecond.cpp` 116–117
- `.so` 114
- `stwohellos.cpp` 113

## 动态链接库 (DLLs) 92, 93, 109, 110, 114–116, 128, 140, 143

- `dumpbin` 120
- `hello.dll` 120
- `libgmp-10.dll` 148
- `libgmpxx-4.dll` 148

# E

## 编辑器

- `Geany` 71–72
- 十六进制编辑器 68
- `Kate` 72–74

## 企业版 WDK (EWDK)

- 下载 96
- 第一版 95
- 安装 95
- Microsoft 宏汇编器 101–102
- `MSBuild` 104–106
- `Programs\bin` 目录 101
- 大小，缩减 95
- `atlmfc` 文件夹 97, 98
- 复制细节 99, 100
- 文件夹名称 99
- Intel 处理器 100
- 库 97
- 挂载，目录/文件夹 99, 101
- `ncdu` 工具 97
- `robocopy` 98
- `subst` 工具 99
- `vc.bat` 文件 101

## 环境变量

- `CL`, `_CL_` 102–104
- 设置 103
- `PATH` 54, 57, 58, 88
- 更改 58
- 灵活更改 60
- 搜索顺序 60
- `PATHEXT` 58, 192
- 用户自定义 60

## 异常处理模型

- `dwarf` 87, 88
- `SEH` 87, 88
- `sjlj` 87, 88

# F

## `Far Manager`

- 默认安装 37
- 简易安装 37–38
- “文件和归档,” 35
- 免费（共享软件）工具 35
- 面板 36
- 7z 上下文菜单 37
- 用法 36
- 命令行 38–40
- 快速查找文件 41
- 选择文件和目录 40, 41

## 快速数论库 (FLINT) 146

## 文件

### 归档 1, 88

### 批处理 2–4, 89–91, 101

### 二进制 1, 4, 85, 86

### C++ 123

- `cl.exe` 92, 93, 102
- `cmd.exe` 3
- `COMMAND.COM` 3

### 命令行 2–4

### 计算机 1

### 可执行文件 1–4, 85, 88, 90, 94, 109, 110, 116

### 扩展名

- `.a` 110
- `.asm` 19
- `.bat` 4, 39
- `.c` 18
- `.cmd` 4, 39
- `.com` 3, 39
- `.cpp` 18
- `.cs` 20
- `.cxx` 18
- `.dll` 3, 114
- `.docx` 1
- `.exe` 3, 39
- `.exp` 116
- `.h` 18
- `.hpp` 18
- `.hxx` 18
- `.js` 39
- `.jse` 39
- `.lib` 116
- `.msc` 39
- `.o` 112
- `.obj` 92
- `.ocx` 3
- `.pdf` 1
- `.rsp` 105
- `.so` 114
- `.sys` 3, 93
- `.vbe` 39
- `.vbs` 39
- `.wsf` 39
- `.wsh` 39
- `.xlsx` 1

### 格式 1–2

- Microsoft Word 1

### `ml64.exe` 调用 101

### 目标 1

### 响应 105

### 系统命令 5

### 文本 1

### 类型 1

### `vc.bat` 101

## Fortran 语言 18–19

# G

## `Geany` 71–72

## GNU 编译器套件 (GCC) 86, 87, 90, 110, 111, 146

*参见* Minimalist GNU for Windows (`MinGW`)

## GNU MPFR 库 (MPFR)

- 绑定 146
- C++ 接口 146
- 免费和商业软件 146

## GMP 库 145

## GNU 宽通用公共许可证 (LGPL) 146

## 目标 145

## GNU 多精度库 (GMP)

- 辅助函数 132
- 构建的 DLL 库，安装 140–142
- C++ 基于类的接口 132
- 计算 .10000000! 146–148
- 加密应用 131
- DLL 库 140
- 动态链接库 140, 143
- 快速低级函数，自然数 132
- `gmp-mparam.h` 132
- GNU 构建工具 133
- GNU GPL v2 131
- GNU LGPL v3 131
- 高级算术函数 131
- 高级浮点算术函数 132
- 高级有理算术函数 132
- 安装构建的库 138–139
- `lib` 工具 143
- “make check” 部分 134
- `MinGW` 148
- `mini-gmp` 145
- `MPFR` 145–146
- `MSYS` 148
- 限制 131
- 静态库 140
- `tuneup` 工具 132

## 类 Unix 系统 131

## GNU 操作系统 86

# H

## 硬件抽象层 (HAL) 19

## `hello.dll` 120

## 高级算术函数 131

## 高级浮点算术函数 132

## 高级有理算术函数 132

# I

## `INSTALL.md` 文件 161

## 集成开发环境 (IDE) 11, 26, 93, 102

- `Code::Blocks` 68–71
- `Geany` 71–72
- `Kate` 72–74
- `Microsoft Visual Studio` 63–66
- `Qt Creator` 66–68

## Intel 双端编译器 106

## Intel Fortran 编译器 16.0 107

## Intel Parallel Studio 106, 107

## Intel System Studio 106

## 解释器

### 命令 `cmd` 3

### `CMD.EXE` 3, 55

### `COMMAND.COM` 3

# K

## `Kate` 72, 74

## 内核模式驱动 165, 166

## `KProcessHacker` 165

# L

## 语言

- 汇编 19, 122, 123
- C# 20–22
- C/C++ 17–18, 85, 86, 104
- Fortran 18–19, 85, 86, 107, 108
- Microsoft 宏汇编器 101

## `lessmsi`

- 简易安装 47
- 开源工具 47
- 用法 47–48

## `libhello.a` 库 122

## 库 109

- 优点 109–110
- 汇编程序 122
- 64 位汇编程序，I/O 函数 123
- Boost 90, 146
- 创建 111–112
- Crypto++ 149
- C 标准 122, 123
- 缺点 109–110
- 发行版 110
- 动态（*另请参阅* 动态库）120–122
- 动态链接 110, 114–116
- 扩展名 `.a` 110
- `.dll` 114
- `.exp` 116
- `.lib` 116
- `.so` 114
- GCC 111
- GNU 多精度库, GMP 131
- `libhello.a` 122
- 链接器 87, 95, 103, 109, 110
- MathGL 110
- `MinGW` 111
- MPC 87
- `MyLibrary.cpp.` 123, 127
- `MyLibrary.lib` 127
- `/NODEFAULTLIB:libcmt.lib` 127
- OpenSSL 157
- 静态 109, 119
- 使用 Microsoft C/C++ 创建 113
- 使用 `MinGW` 创建 112–113
- 通用 CRT 部署 128–129

## Libtool 库工具 142

## 链接器 85

## 本地部署，通用 CRT DLLs 128

- 手动安装 128
- 通用 CRT 129
- Windows XP 129

# M

## `Makefile` 23, 24, 81, 83

## `make install` 命令 155

## 数学内核库 (MKL) 107

## Microsoft C/C++ 编译器，OpenSSL

- 构建库 162
- 配置文件 162
- 目录 161
- EWDK 环境 160
- 安装库 162
- `INSTALL.md` 文件 161
- `MSYS` 160
- `msys[.bat]` 命令 160
- `NASM` 159
- 非明显错误 163
- 资源编译器 `rc.exe` 161
- 运行命令 163
- `Strawberry Perl` 160
- 测试库 162
- Windows API 和 Windows Sockets 161

## Microsoft C/C++ 编译器选项

- 已弃用和已移除的编译器选项 199
- 诊断 198
- 实验性选项 198
- 头文件单元/模块 193
- 语言 194–196
- 链接 196
- 杂项 197
- 优化 189
- 输出文件 192
- 代码生成 189–192
- 预处理器 193

## Microsoft C/C++ 编译器，进程黑客

- `CL` 环境变量 168
- EWDK 167
- `Far Manager` 167
- `FLS_MAXIMUM_AVAILABLE` 宏 168
- `IncludePath` 169
- `MSBuild` 167
- 目标库文件 169
- 路径 168, 169
- 根文件夹 168

## Microsoft C/C++ 优化编译器 92

- `CL` 命令环境变量 103–104
- 选项 102–103
- 语法 102
- `cl.exe` 92, 93, 102
- 文档/说明 92
- 动态库 114–115
- EWDK（*参见* 企业版 WDK (`EWDK`)）
- `MSBuild`
    - `Directory.Build.rsp.` 文件 105
    - 磁盘 104
    - `LaunchBuildEnv.cmd` 105
    - `MSBuild.exe` 105
    - 参数集 105
    - `PlatformToolset` 属性 106
    - `.rsp` 文件 105
- Visual Studio 104
- 属性页对话框 102

## Microsoft 基础类库 (MFC) 97

## Microsoft 的 CryptGenRandom 151

## Microsoft 的 `lib` 工具 142

## Microsoft Visual C++ 构建工具 2015 94

## Microsoft Visual Studio

- 系统要求，Visual Studio 2019 63–66
- Visual C++ 10 63
- Visual Studio 63

## Microsoft Windows XP 129

## `MinGW`

- 安装管理器 77
- `mini-gmp` 145

## Minimalist GNU for Windows (MinGW) 11

- 可用性 86
- 构建源 87
- 默认安装 87
- 发行版 90
- 简易安装 87
- 编译器 88, 89
- `c++_startfile.txt` 文件 91
- `dwarf` 88
- `Far.bat` 文件 91
- 库 90
- `mingw_all.bat` 批处理文件 91
- 个人构建 87
- `SEH` 88
- 线程模型 88
- 和 Intel C/C++ 编译器 87
- 库 110
- `MinGW-W64` 88
- `MSYS` 86
- 流行度 86
- 源代码 87
- 技术文献 108
- 版本 90

## 最小系统 CMake

- `CMakeLists.txt` 和标准 `Makefiles` 81
- 默认安装 81
- 简易安装 82–83
- 函数 81
- GUI 界面 82

## `MSYS` 75–76

- `.bash_history` 79
- 默认安装 76–78
- 简易安装 78–79
- `export` 和 `set` 命令 79

## MSYS2 32 位和 64 位 Windows 79–80

- 默认安装 80
- 简易安装 80–81
- 标准安装 80

## 挂载设备 5–6

## `mpf_t` 132

## `mp_limb_t` 132

## `mpq_t` 132

## `MSVCP*.DLL` 128

## `msvcr110.dll` 128

## `msvcr120.dll` 128

## `MSVCRT.DLL` 128

## MSYS (最小系统)

- 优点和缺点 76
- Cygwin 项目 75
- 默认安装 76–78
- 简易安装 78–79
- GNU 工具 75
- Unix 应用程序 76
- 警告 75

## `MyLibrary.cpp` 127

## `MyLibrary.lib` 库 127

# N

## Netwide 汇编器 (NASM) 159, 160

## Notepad++

- ASCII 码插入面板 45, 46
- 编辑器特性 45
- 默认安装 46
- 简易安装 46
- 特性 44–45
- 界面 45
- 行操作 45
- 开源多用途编辑器 44

# O

## OpenSSL

- 定义 157
- Microsoft C/C++ 编译器（*参见* Microsoft C/C++ 编译器，OpenSSL）
- `MinGW` 编译器
    - `Configure` 脚本 158
- `MSYS` 157
- `MSYS2` 158
- Perl 解释器实现 157
- `Programs` 目录 158
- 顺序命令 159
- 官方网站 157
- `openssl-3.1.0.tar.gz` 库 158

# P

## `path`

- 绝对 55
- 相对 55

## `ph.rsp` 响应文件 168, 169

## 平台

- `Cygwin` 32, 61, 75, 133, 149
- 便携式安装 11

## Power8 151

## `printf` 123

## 进程黑客

- 定义 165
- 驱动 165
- 关键特性 165
- Microsoft C/C++ 编译器（*参见* Microsoft C/C++ 编译器，进程黑客）
- `System Informer` 166
- 工具 166
- `ProcessHacker.sln` 文件 167

## 编程语言，*参见* 语言

## `Programs\OpenSSL` 文件夹 161

## 伪随机数生成器 (PRNGs) 150

# Q

## `Qt Creator`

- C/C++ 编译器 67
- 界面 67
- 平台 67
- 设置 68

# R

## Rabin 信息分散算法 (IDA) 150

## `rc.exe` 命令 161

## 实数舍入误差 20

# S

## 顺序命令 159

## 7-Zip

- 默认安装 42
- 简易安装 43
- 特性 42
- 文件归档器 42
- 最新版本，7-Zip 22.01 42
- 用法 43–44

## Shamir 秘密信息共享方案 150

## 软件安装

- `bin` 9
- 更改 DVD 盘符 13
- 创建新分区 12
- ‘`C:\Program Files`’ 文件夹 9
- Disk D 目录树 14, 15
- `exe` 或 `bat` 类型 9
- `exe` 或 `msi` 类型 10
- 主文件夹 9
- 安装方法 11
- 理由 14, 16
- `MinGW` 11
- 便携式 11
- `Programs\SomeUtility-X.Y.Z` 目录 14
- 安装程序 9
- 从源代码 11
- `Visual Studio` 10
- 重新安装 Windows 11–13
- `zip/7z` 归档 10, 11

## 静态库 109, 110, 112–113, 119, 140

## `Strawberry Perl` 157, 160

## 结构化异常处理 (SEH) 87, 88

## 系统命令

- `cd` 5
- `cls` 5
- `dir` 5
- `echo` 2, 5
- `external` 5
- `internal` 5
- `path` 5
- `set` 2, 5

## `System Informer` 166

# T

## TCP/IP 协议 106

## 线程构建块 (TBB) 107

## `TMP` 环境变量 163

## `TreatWarningAsError` 文件 168

# U

## `ucrtbase.dll` 128, 129

## 通用 CRT (UCRT) 128–129

*参见* 本地部署，通用 CRT

## Unix 系统 131

- `Configure` 脚本 24
- GNU autotools 24–25
- `Makefile` 工具 23, 24
- `make` 工具 23, 24
- `Phony Targets` 24

## 工具

- `ar` 113
- `chcp.com` 4
- `diskcomp.com` 4
- `diskcopy.com` 4
- `dumpbin` 117
- `format.com` 4
- `lessmsi` 47
- `lib` 113, 116, 143
- `link` 116
- `make` 23, 94
- `mode.com` 4
- `more.com` 4
- `MSBuild` 与 EWDK 一起使用 104–106
- `nmake` 25, 94
- 进程黑客 165
- `robocopy` 98
- `7z` 42
- 命令行 43
- `tree.com` 4
- `tuneup` 132
- `WinCDEmu` 6, 49, 96
- `xcopy` 51
- `xcopy.exe` 5

# V

## `VCRuntime*.DLL (VCRUNTIME140.DLL)` 128

## 虚拟设备 6

## 虚拟机 85

## Visual C++

- C 运行时 (CRT) `通用 CRT. VCRuntime` 128
- `VCRuntime` 128
- Visual C++ 可再发行库 128, 129
- `Visual Studio` 90, 92–94, 97, 104, 106–108
- Visual Studio 命令提示符快捷方式 95

## Visual Studio 2019 系统要求

- 附加要求和指导 65–66
- 硬件 64
- 支持的语言 64
- 支持的操作系统 64

# W

## `Watcom` 86

## `WinCDEmu` 6

- 简易安装 49
- 开源 CD/DVD/BD 模拟器 6, 49, 96
- 便携版 49
- 用法 49

## Windows 驱动程序套件 (WDK) 93, 95

## Windows 系统

### `MSBuild` 构建系统

- 构建目标 30
- 子元素 27–29
- `MyProject.vcxproj` 27
- 属性 30–32
- `.vcxproj` 和 `.props` 文件 27

### `nmake` 工具 25–26

### 项目 26

- `.sln` 扩展名 26
- `.vcxproj` 扩展名 26