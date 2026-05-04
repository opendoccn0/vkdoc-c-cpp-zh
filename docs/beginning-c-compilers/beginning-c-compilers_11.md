# 11. 使用库

在本章中，我们将继续上一章的示例程序，并演示静态库和动态链接库的使用，同样使用 MinGW 和 Microsoft C/C++ 编译器。

## 11.1 与静态库链接

在第 10 章中创建的库现在可以以不同的方式使用，例如：

在这种情况下，链接库的名称会完整写出，并包含路径（在我们的例子中，库位于当前目录，因此无需提供路径）。然而，通常使用以下绑定格式：

```
g++ twohellos.cpp libhello.a -o twohellos
```

在这种情况下，链接库的名称会完整写出，并包含路径（在我们的例子中，库位于当前目录，因此无需提供路径）。然而，通常使用以下绑定格式：

在这种情况下，*'-lhello'* 会扩展为 *'libhello.a'*，并且会在由 *'-L'* 键指定的目录中搜索该库，即当前目录 *'./'*。如果省略此开关，将找不到 *libhello.a* 库文件！但斜杠可以省略：

```
g++ twohellos.cpp -lhello -o twohellos -L./
```

在这种情况下，

```
g++ twohellos.cpp -lhello -o twohellos -L.
```

```
cl twohellos.cpp libhello.lib /link /out:twohellos.exe
```

```
cl twohellos.cpp /link libhello.lib /out:twohellos.exe
```

## 11.2 与动态库链接

```
D:\Users\C++\MinGW>g++ stwohellos.cpp hello.dll -o stwohellos.exe
```

```
D:\Users\C++\MinGW>stwohellos.exe
The first hello from a shared library
The second hello from a shared library
D:\Users\C++\MinGW>
```

```
D:\Users\C++\MSVC>cl stwohellos.cpp hello.lib
Microsoft (R) C/C++ Optimizing Compiler Version 19.31.31107 for x64
Copyright (C) Microsoft Corporation.  All rights reserved.
stwohellos.cpp
Microsoft (R) Incremental Linker Version 14.31.31107.0
Copyright (C) Microsoft Corporation.  All rights reserved.
/out:stwohellos.exe
stwohellos.obj
hello.lib
```

现在再次使用 *dumpbin*，但使用不同的 */* *IMPORTS* 开关，让我们看看我们的程序 *stwohellos.exe* 是否导入了我们在上一章构建的动态链接库 *hello.dll* 中导出的函数：

```
C:\User\C++\MSVC>dumpbin /IMPORTS stwohellos.exe
Microsoft (R) COFF/PE Dumper Version 14.31.31107.0
Copyright (C) Microsoft Corporation.  All rights reserved.
Dump of file stwohellos.exe
File Type: EXECUTABLE IMAGE
Section contains the following imports:
hello.dll
140010250 Import Address Table
140019170 Import Name Table
0 time date stamp
0 Index of first forwarder reference
1 shellosecond
0 shellofirst
KERNEL32.dll
140010000 Import Address Table
140018F20 Import Name Table
0 time date stamp
0 Index of first forwarder reference
64A WriteConsoleW
94 CloseHandle
470 QueryPerformanceCounter
233 GetCurrentProcessId
237 GetCurrentThreadId
30A GetSystemTimeAsFileTime
38A InitializeSListHead
4F5 RtlCaptureContext
4FD RtlLookupFunctionEntry
504 RtlVirtualUnwind
3A0 IsDebuggerPresent
5E6 UnhandledExceptionFilter
5A4 SetUnhandledExceptionFilter
2F1 GetStartupInfoW
3A8 IsProcessorFeaturePresent
295 GetModuleHandleW
DA CreateFileW
503 RtlUnwindEx
27D GetLastError
564 SetLastError
149 EnterCriticalSection
3E0 LeaveCriticalSection
123 DeleteCriticalSection
386 InitializeCriticalSectionAndSpinCount
5D6 TlsAlloc
5D8 TlsGetValue
5D9 TlsSetValue
5D7 TlsFree
1C5 FreeLibrary
2CD GetProcAddress
3E6 LoadLibraryExW
145 EncodePointer
487 RaiseException
4FF RtlPcToFileHeader
2F3 GetStdHandle
64B WriteFile
291 GetModuleFileNameW
232 GetCurrentProcess
178 ExitProcess
5C4 TerminateProcess
294 GetModuleHandleExW
1F0 GetCommandLineA
1F1 GetCommandLineW
36C HeapAlloc
370 HeapFree
18F FindClose
195 FindFirstFileExW
1A6 FindNextFileW
3AE IsValidCodePage
1CC GetACP
2B6 GetOEMCP
1DB GetCPInfo
412 MultiByteToWideChar
637 WideCharToMultiByte
253 GetEnvironmentStringsW
1C4 FreeEnvironmentStringsW
546 SetEnvironmentVariableW
57F SetStdHandle
26A GetFileType
2F8 GetStringTypeW
1B4 FlsAlloc
1B6 FlsGetValue
1B7 FlsSetValue
1B5 FlsFree
AA CompareStringW
3D4 LCMapStringW
2D4 GetProcessHeap
375 HeapSize
373 HeapReAlloc
1B9 FlushFileBuffers
21A GetConsoleOutputCP
216 GetConsoleMode
555 SetFilePointerEx
Summary
2000 .data
2000 .pdata
A000 .rdata
1000 .reloc
F000 .text
1000 _RDATA
```

```
D:\Users\C++\MSVC>stwohellos.exe
The first hello from a shared library
The second hello from a shared library
C:\User\C++\MSVC>
```

## 11.3 从源代码使用库

当然，可以直接构建程序，而无需创建 *libhello.a* 库：

但一般来说，每次编译主文件 *twohellos.cpp* 时都编译辅助文件 *hellofirst.cpp* 和 *hellosecond.cpp* 是没有意义的：

```
g++ twohellos.cpp hellofirst.cpp hellosecond.cpp -o twohellos
```

但一般来说，编译

```
cl twohellos.cpp hellofirst.cpp hellosecond.cpp /link /out:twohellos.exe
```

```
C:\User\C++>twohellos.exe
The first hello
The second hello
C:\User\C++>
```

作为一个说明性的例子，这里是一个使用用 C++ 编写的 I/O 库的汇编程序示例。回想一下，汇编语言没有标准库，但在 Windows 下，在这种语言中，你可以使用 C 标准库或调用 WinAPI 函数。后者在 Windows 上提供了更多选项；然而，这种情况下的代码量会显著增加。在简单情况下以及科学计算中，这是正确的；标准 C 库函数（例如 *printf*）就足够了，并且代码大小保持相当适中。关于 64 位汇编编程的书籍 [30] 提供了许多使用 C 标准库中 I/O 函数的程序示例，这些函数通过 C++ 辅助程序调用。程序的构建分两个阶段进行：每个程序分别编译，然后链接目标模块以创建可执行文件。我们将这样做：从辅助 C++ 文件中删除所有不必要的数据，并从中构建一个静态库，然后将其与汇编语言程序编译得到的目标模块链接。

让我们将清单 2–3 [30, 第 64 页] 中的代码作为汇编语言程序。在 *listing2-3.asm* 程序中，我们做最小的修改：在行

之前插入以下三行：

```
option casemap:none
```

插入以下三行：

并且所有出现的函数名 *'asmMain'* 都应替换为 *'main'*（只有三处这样的出现）。

```
includelib msvcrt.lib
includelib legacy_stdio_definitions.lib
includelibMyLibrary.lib
```

并且所有出现的函数名

在 *c.cpp* 辅助程序（清单 1–7 [30, 第 28 页]）中，删除行

并完全删除 *int main(void)* 函数，因为库不需要它。将修改后的文件保存为 *MyLibrary.cpp*。修改后的程序文本如下：

```
void asmMain(void);
```

并完全删除



```
//
// MyLibrary.cpp
// 编译命令：cl /c /EHsc MyLibrary.cpp
// 生成后命令：lib MyLibrary.obj
//
//
// 通用 C++ 驱动程序，用于演示如何从汇编语言向 C++ 返回函数
// 结果。同时包含一个 "readLine" 函数，用于从用户处读取字符串
// 并将其传递给汇编语言代码。
//
// 需要包含 stdio.h 以便此程序可以调用 "printf"
// 并包含 stdio.h 以便此程序可以调用 strlen。
#include 
#include 
#include 
#include 
// extern "C" 命名空间可防止 C++ 编译器进行 "名称修饰"。
extern "C" {
// getTitle 返回一个指向字符串的指针，该字符串来自
// 汇编代码，用于指定该程序的标题（这使得该程序具有通用性，
// 可与《64 位汇编语言艺术》中的大量示例程序配合使用）。
char *getTitle(void);
// C++ 函数，汇编语言程序可以调用：
int readLine(char *dest, int maxLen);
};
// readLine 从用户处（从控制台设备）读取一行文本，
// 并将该字符串存储到第一个参数指定的目标缓冲区中。
// 字符串的长度受第二个参数（减 1）指定的值限制。
//
// 此函数返回实际读取的字符数，如果出现错误则返回 -1。
//
// 请注意，如果用户输入的字符过多（达到 maxlen 或更多），
// 则此函数仅返回前 maxlen-1 个字符。这不被视为错误。
int readLine(char *dest, int maxLen){
// 注意：如果出现错误，fgets 返回 NULL，否则
// 返回指向所读取字符串数据的指针（该指针
// 将是 dest 指针的值）。
char *result = fgets(dest, maxLen, stdin);
if (result != NULL){
// 删除字符串末尾的换行符：
int len = strlen(result);
if (len > 0){
dest[len - 1] = 0;
}
return len;
}
return -1; // 如果出现错误。
}
```

以下是程序 *listing2-3.asm* 的略微修改版本：

```
; Listing 2-3
;
; 演示二进制补码运算和数值输入。
; msvcrt.lib(initializers.obj) : warning LNK4098: defaultlib ’libcmt.lib’ conflicts with use of other libs; use /NODEFAULTLIB:library
; ml64 listing2-3.asm /link /NODEFAULTLIB:libcmt.lib
includelib msvcrt.lib
includelib legacy_stdio_definitions.lib
includelib MyLibrary.lib
option  casemap:none
nl       =      10  ;换行符的 ASCII 码
maxLen   =      256
.data
titleStr byte   ’Listing 2-3’, 0
prompt1  byte   "Enter an integer between 0 and 127: ", 0
fmtStr1  byte   "Value in hexadecimal: %x", nl, 0
fmtStr2  byte   "Invert all the bits (hexadecimal): %x", nl, 0
fmtStr3  byte   "Add 1 (hexadecimal): %x", nl, 0
fmtStr4  byte   "Output as signed integer: %d", nl, 0
fmtStr5  byte   "Using neg instruction: %d", nl, 0
intValue sqword ?
input    byte   maxLen dup (?)
.code
externdef printf:proc
externdef atoi:proc
externdef readLine:proc
; 向 C++ 程序返回程序标题：
public getTitle
getTitle    proc
lea rax, titleStr
ret
getTitle    endp
; 这里是 "main" 函数。
public  main
main     proc
; 此处提供的 "魔法" 指令暂不解释：
sub     rsp, 56
; 从用户处读取一个无符号整数：此代码将盲目
; 假设用户的输入是正确的。如果用户输入出现某种错误，
; atoi 函数将返回零。Ao64A 的后续章节将描述如何检查用户输入的错误。
lea     rcx, prompt1
call    printf
lea     rcx, input
mov     rdx, maxLen
call    readLine
; 调用 C 标准库的 atoi 函数。
;
; i = atoi( str )
lea     rcx, input
call    atoi
;            and     rax, 0ffh ; 仅保留低八位
mov     intValue, rax
; 将输入值（十进制）打印为十六进制数：
lea     rcx, fmtStr1
mov     rdx, rax
call    printf
; 对输入数执行二进制补码运算。
; 首先反转所有位（此处仅处理一个字节）。
mov     rdx, intValue
not     dl      ;仅处理 8 位值！
lea     rcx, fmtStr2
call    printf
; 反转所有位并加 1（仍仅处理一个字节）
mov     rdx, intValue
not     rdx
add     rdx, 1
and     rdx, 0ffh ; 仅保留低八位
lea     rcx, fmtStr3
call    printf
; 对值取负并打印为有符号整数（此处处理完整的
; 整数，因为 C++ 的 %d 格式说明符期望一个 32 位
; 整数。RDX 的高 32 位将被 C++ 忽略。
mov     rdx, intValue
not     rdx
add     rdx, 1
lea     rcx, fmtStr4
call    printf
; 使用 neg 指令对值取负。
mov     rdx, intValue
neg     rdx
lea     rcx, fmtStr5
call    printf
; 另一条 "魔法" 指令，用于撤销前一条指令的效果，
; 然后此过程返回其调用者。
add     rsp, 56
ret     ;返回调用者
main     endp
end
```

编译 *MyLibrary.cpp* 并构建 *MyLibrary*.*lib* 库

编译汇编程序并将目标文件与静态库 *MyLibrary.lib* 链接

```
>cl /c /EHsc MyLibrary.cpp
>lib MyLibrary.obj
```

编译汇编程序并将目标文件与静态库链接

```
>ml64 listing2-3.asm /link /NODEFAULTLIB:libcmt.lib
```

需要链接器参数 */NODEFAULTLIB:libcmt.lib* 来修复以下警告：

```
msvcrt.lib(initializers.obj) : warning LNK4098: defaultlib ’libcmt.lib’ conflicts with use of other libs; use /NODEFAULTLIB:library
```

程序调用的结果如下：

```
C:\User\C++\Book>listing2-3.exe
Enter an integer between 0 and 127: 117
Value in hexadecimal: 75
Invert all the bits (hexadecimal): 8a
Add 1 (hexadecimal): 8b
Output as signed integer: -117
Using neg instruction: -117
C:\User\C++\Book>
```



## 11.4 通用 CRT 部署

如前所述，C/C++ 运行时库是这些语言的一部分，并且这些语言的每种实现也倾向于创建自己的这些库的实现。对于较旧版本（从 Visual Studio 98 的 4.2 到 6.0）的 Microsoft C/C++ 编译器，*C* 语言的标准实现被称为 *MSVCRT.DLL*。尽管这个库很旧，但它仍然被包含在内以使旧程序能够运行。相应的 C++ 库被命名为 *MSVCP*.DLL*（星号表示库的版本号）。

4.0 之前以及 7.0 到 13.0 版本的库已被标记为 `MSVCR*.DLL`，同样使用库版本号代替星号。

未来，随着每个新版本的编译器，运行时库也会更新，并由相应的数字指示。与 Visual Studio 一起，微软还以 Visual C++ Redistributable Libraries 的名义单独分发这些库。这些库位于 *C:\Windows\System32* 文件夹中。

到目前为止，这些库的版本已经非常多，这已经造成了一定的问题。如果用户在机器上安装了许多应用程序，那么可能会有很多这样的库。从编译器版本 12.0（Visual Studio 2013）开始，每个主要版本的编译器都包含了自己的运行时库，例如，对于版本 11（Visual Studio 2012）是 *msvcr110.dll*，对于版本 12（Visual Studio 2013）是 *msvcr120.dll*。到编译器版本 14.0 发布时，大多数 C/C++ 库已经合并到一个名为 *UCRTBASE.DLL* 的新 DLL 中。实际上，当从这个 DLL 链接时，调用会被重定向到另一个名为 *VCRuntime*.DLL*（*VCRUNTIME140.DLL*）的新 DLL。

因此，从编译器版本 14（Visual Studio 2015）开始，情况发生了变化。这个版本及后续版本的编译器已经使用前面提到的那个库，即所谓的通用库，它现在是操作系统的一部分：这个库现在包含在 Windows 10 及更高版本以及 Windows Server 2016 及更高版本中。通用 CRT (UCRT) 是 Microsoft Windows 操作系统组件。

因此，Visual C++ C 运行时 (CRT) 现在由两部分组成：*VCRuntime* 和 *Universal* *CRT*。*VCRuntime* 包含负责启动进程和处理异常的组件，而 *UCRT* 则类似于 Windows 上的 *GNU* *glibc*（来自 Linux）；库的这一部分包含了包含 POSIX 功能的 C 运行时库的标准部分。

这个 UCRT 库也可以安装在仍通过 Windows Update 获得扩展支持的旧版 Windows 上。

也支持手动安装此库（即所谓的本地部署），但有一些限制；然而，出于安全和性能原因，微软不建议这样做。

用于本地部署的 DLL 也包含在 Windows SDK 中；它们位于以下目录：

```
C:\Program Files (x86)\Windows Kits\10\Redist\%Version%\ucrt\DLLs\%ARCH%
```

其中 *%ARCH%* 表示计算机架构。部署所需的一组 DLL，除了 *ucrtbase.dll* 之外，还包括名为 *api-ms-win-*.dll* 的所谓 APISet 转发器 DLL。对于本地部署，强烈建议包含所有这些 DLL，尽管 APISet 转发器 DLL 可能因每个操作系统而异。

关于本地部署的两个重要说明：由于通用 CRT 是从 Windows 10 及更高版本开始的核心操作系统组件，因此即使本地应用程序目录中存在更新版本的通用 CRT 库，也将使用系统目录中的通用 CRT。

在 Windows 8 之前的 Windows 版本（Windows 8 之前的 Windows）上，除非通用 CRT 与使用它们的应用程序位于同一目录中，否则无法使用它们，因为在这种情况下，APISet 转发器 DLL 无法成功解析 *ucrtbase.dll*。

当然，通过静态链接到通用 CRT，就不会有这个问题。您还可以通过 Windows Update 集中部署此库，最后将库文件放置在应用程序文件夹中。

在 Microsoft Windows XP 上部署：

如您所知，Visual Studio 2015 和 Visual Studio 2017 支持针对 Microsoft Windows XP 操作系统的开发。通用 CRT 也可以部署在 Microsoft Windows XP 上。由于 Microsoft Windows XP 不再受官方支持，因此在 Microsoft Windows XP 上部署通用 CRT 的过程与标准过程不同。在 Windows XP 上安装相应的 Visual C++ Redistributable 时，安装程序会直接将通用 CRT 和相关文件安装到系统目录中，而无需使用 Windows Update。这同样适用于 *Microsoft_VC<version>_CRT_<target>.msm* 文件和 Redistributable 合并模块。

在 Windows XP 上的通用 CRT 本地部署按照前面描述的方式进行。

以下是来自微软网站 [27] 的引用：

注意

最新的 Visual Studio 2015、2017、2019 和 2022 的 Visual C++ Redistributable 不再提供对 Windows XP 的运行时库支持。最后一个支持 Windows XP 的可再发行组件是版本 16.7（文件版本 14.27.29114.0）。如果您的 Windows XP 应用程序使用或更新到更高版本的可再发行组件进行部署，则应用程序将无法运行。有关更多信息以及如何获取支持 Windows XP 的可再发行组件版本，请参阅为 Windows XP 配置程序 [28]。

## 11.5 结论

本章与上一章直接相关，因为在这里我们展示了如何使用上一章中创建的库。我们还演示了通过将库的源代码直接包含在应用程序中来使用库。

我们还涉及了相对较新的运行时库 Windows 通用 CRT (UCRT) 的使用。



