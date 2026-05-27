# 10. 库

在本章中，我们将讨论静态库和动态链接库以及如何创建它们。我们还将说明，与普遍看法相反，使用 Microsoft C/C++ 编译器创建此类库并不需要 Visual Studio 编译器。

## 10.1 动态库与静态库

在本小节中，我们将介绍如何为不同的系统和平台构建库。

**使用库的通用方式**：我们讨论的大多数库都是自由软件（开源），通常以源代码形式提供。要在应用程序中使用这些库，必须以某种方式将这些库的源代码整合到你的项目中。^(¹⁵) 具体有三种方式，请注意它们的优缺点：

1.  将库的源代码编译为静态链接库：在这种情况下，库的源代码被编译成目标文件，然后通过一个特殊工具将这些目标文件归档，形成所谓的静态库。使用时，链接器会将这个静态库与使用该库的应用程序的源代码链接，生成最终的可执行文件。同时，初始的库代码只被编译（使用）一次；在构建并安装静态库之后，库的源代码可以完全移除。在构建使用该库的应用程序的过程中，库中以二进制形式被使用的所有代码都会被包含在生成的可执行文件中，因此应用程序构建完成后，就不再需要该静态库了（对于已构建的应用程序而言！）。你只需要分发一个可执行文件。然而，如果库的源代码发生变更，用户想要使用新版本时，可能需要^(¹⁶)同时重新构建静态库和应用程序。当然，静态库一旦构建完成，之后就可以用于构建其他应用程序。

对于 GCC/MinGW 编译器，这些库的扩展名为 `.a`，而对于 Microsoft C/C++ 编译器，扩展名为 `.lib`。

2.  将库的源代码编译为动态链接库：在这种情况下，库的源代码被编译成目标文件，然后链接器从中创建所谓的动态库。当你构建一个使用库的应用程序时，库的代码不会被包含在应用程序中；应用程序只“知道”所需库代码的位置——就在动态链接库中。这个库仅在运行时，即应用程序启动时被使用。此时，可执行文件的加载器会在进行必要的设置后，自动将动态链接库文件加载到正在启动的应用程序的地址空间中。由此可知，除了应用程序本身，你还应该分发动态库文件。^(¹⁷) 然而，与上一种情况不同，当库的源代码发生变更时，通常不需要重新构建应用程序本身——只需重新构建库的源代码即可。请注意，许多商业库不提供源代码，而是以构建好的、可直接使用的动态链接库形式提供。这类库在 Linux 上的扩展名为 `.so`，在 Windows 上为 `.dll`。

3.  将库的源代码包含在待构建应用程序的源代码中：这种方法可能是最困难、最复杂的，但依我们看，也是最灵活的。在这种情况下，无需单独构建库的源代码——整个应用程序一次性构建完成；此外，代码的可移植性（跨平台性）也得到了提升，因为源代码本身具有高度的可移植性。这种方法的缺点是没有通用的、规范化的实现方式；每种库的实现方式都不同。有些库很容易实现这一点：例如，通过将常量 `MGL_SRC` 定义为编译标志（参数），就可以用这种方式使用 MathGL。Boost 库可以直接以源代码形式使用：Boost 有一个特殊工具，可以从众多具有复杂依赖关系的文件中，挑选出使用某个 Boost 库所必需的文件。

不同编译器编译出的库和目标文件不应混合使用。理想情况是库和使用它们的应用程序由同一个编译器构建（版本差异可以存在）。

某些发行版，如 TDM-GCC 和 MinGW 构建版，允许你选择如何实现异常处理机制。需要记住的是，应用程序本身以及链接的（静态和动态）库必须由同一个编译器构建，以避免链接错误。如果你更改了异常处理机制（即，如果你选择了具有不同异常处理机制的不同编译器发行版），则必须重新编译所有库，这主要是因为 `libgcc` 共享库对于不同的异常机制有不同的命名。

**使用 GCC/MinGW 编译器构建**：也许最简单、最省事的是类 Unix 操作系统的情况——通常，整个构建过程几乎可以简化为三行命令：

```
$ ./configure
$ make
# make install
```

第一个命令在构建待构建的应用程序/库之前执行预配置。如果成功完成，就可以运行第二个命令进行实际构建。构建阶段成功完成后，必须运行第三个命令——将构建好的应用程序/库安装到安装目录。通常，此步骤需要超级用户权限（注意提示符中的 `#` 符号）。

某些应用程序/库需要在构建步骤之后运行另一个命令：

```
$ make check
```

或

```
$ make test
```

负责检查或测试编译后的应用程序/库。

由于 GCC 在 Unix 系统上通常在作为 shell 的 `bash` 控制台中运行，MinGW 也需要 `bash` 来构建许多使用 GNU 工具的库。正如我们已经描述的，这些工具，包括 `bash`，都包含在 MSYS 包中。因此，在启动 Windows 命令行后，必须依次执行命令

```
> mingw.bat
> bash
```

然后执行标准的、前面已经提到的构建命令。

需要注意的是，当使用 MSYS 在 `bash` 环境下通过 `make install` 命令进行构建时，头文件和构建好的库文件会被复制（安装）到 MSYS 目录树的 `local/include` 和 `local/lib` 子目录中（MSYS 初始时没有 `local` 目录；它会在第一次执行 `make install` 命令后创建）。

## 10.2 构建库

一本优秀的著作 [24, 第 72 页] 提供了一个使用 GCC 在 C 语言中创建静态库和动态库的示例，但该示例仅适用于类 Unix 系统。我们将以此示例为基础，在 Windows 上使用 MinGW 和 Microsoft C/C++ 编译器，用 C++ 语言创建此类库。使用所创建库的示例将在下一章中说明。

注意

对于以下示例，编译、构建和归档目标文件时，MSYS 和 MSYS2 是可选的。

假设有两个文件，`hellofirst.cpp` 和 `hellosecond.cpp`：

![](img/541640_1_En_10_Figa_HTML.png)

一个文本框，显示 `hellofirst` 和 `hellosecond` 点 `cpp` 之间的相似性。两者都使用了命名空间 `std`。

这两个文件只包含可以从另一个程序 `twohellos.cpp` 调用的函数：

![](img/541640_1_En_10_Figaaa_HTML.png)

`twohellos` 点 `cpp` 的算法。第一行和第二行被初始化为 `void`。

## 10.3 创建用户库

### 10.3.1 静态库

首先，我们来看看如何使用 MinGW 创建静态库。使用命令^(¹⁸)

```
g++ -c hellofirst.cpp hellosecond.cpp
```

编译文件 `hellofirst.cpp` 和 `hellosecond.cpp`，以创建目标文件 `hellofirst.o` 和 `hellosecond.o`。之后，使用 `ar` 归档工具，创建 `libhello.a` 对象库：

```
ar -r libhello.a hellofirst.o hellosecond.o
```

对于 Microsoft C/C++ 编译器，创建静态库的方式大致相同；只是编译器和链接器的调用格式有所不同。

编译文件 `hellofirst.cpp` 和 `hellosecond.cpp`，以创建目标文件 `hellofirst.obj` 和 `hellosecond.obj`：

```
cl /c hellofirst.cpp hellosecond.cpp
```

现在，我们使用 `lib` 工具将创建的目标文件组合成一个库 `libhello.lib`：

```
lib /out:libhello.lib hellofirst.obj hellosecond.obj
```

### 10.3.2 动态库

**动态库**：要创建动态库，我们需稍微修改文件 `hellofirst.cpp` 和 `hellosecond.cpp`，并将修改后的文件分别命名为 `shellofirst.cpp` 和 `shellosecond.cpp`：

![](img/541640_1_En_10_Figb_HTML.png)

一个文本框，显示 `hellofirst` 和 `hellosecond` 点 `cpp` 之间的相似之处。两者都使用了命名空间 `std`。

我们还将类似地创建一个从这些文件中调用函数的程序，并将其命名为 `stwohellos.cpp`：

![](img/541640_1_En_10_Figaab_HTML.png)

一个 `stwohellos` 点 `cpp` 的算法。第一行和第二行被初始化为 `void`。

要编译动态链接库，必须给编译器一个额外的指令来生成可重定位的目标代码，因为此类库可以被加载到使用该库的进程地址空间中的不同地址。为此，需要使用 `-fpic` 选项；缩写 `'pic'` 表示位置无关代码：

![](img/541640_1_En_10_Figaac_HTML.png)

一行用于创建静态库的命令。

最后，要将创建的目标文件组合成一个扩展名为 `.dll`（在 Linux 下是 `.so`）的动态链接库，必须使用 `-shared` 选项，该选项指示链接器相应地创建库文件：

![](img/541640_1_En_10_Figaad_HTML.png)

一行用于创建用户库的命令。

使用 Microsoft C/C++ 编译器创建动态链接库要复杂得多。我们必须修改三个 `*.cpp` 文件，以便使用 Microsoft 编译器创建此类库，并引入一个新的辅助文件 `hello.h`：

![](img/541640_1_En_10_Figc_HTML.png)

一个文本框，显示 `hellofirst` 和 `hellosecond` 点 `cpp` 之间的相似之处。两者都包含了 `iostream` 和 `hello.h`。

![](img/541640_1_En_10_Figd_HTML.png)

一个 `stwohellos` 点 `cpp` 的文本框。它运行了 `hellofirst` 和 `hellosecond` 函数。最后运行导出函数。

`hello.h` 包含了根据 Microsoft C/C++ 编译器规则用于导出和导入的动态链接库函数声明。

你也可以像这样声明函数：

![](img/541640_1_En_10_Figaae_HTML.png)

两行 `HELLO_API` 的命令行，类型为 `void`。

注意

这些文件可以被 MinGW 和 Microsoft C/C++ 编译器处理。为此，我们包含了条件编译指令，允许我们在编译时自动确定使用的是哪个编译器：例如，为 Microsoft C/C++ 编译器定义了 `_MSC_VER` 常量。

使用 Microsoft C/C++ 编译器编译时，我们使用 `/EHsc` 选项来避免

![](img/541640_1_En_10_Figaaf_HTML.png)

一行警告 C4530 的文本。它描述了一条命令，内容为“展开语义不可用”。

首先，运行命令

![](img/541640_1_En_10_Figaag_HTML.png)

一行 `shellofirst` 点 `cpp` 的文本。给出了编译器版本。

来编译 `shellofirst.cpp` 和 `shellosecond.cpp`，以分别获取目标文件 `shellofirst.obj` 和 `shellosecond.obj`。

现在，借助带有 `/DEF` 选项的 `lib` 工具，我们将得到 `hello.lib` 和目标文件 `hello.exp`：

![](img/541640_1_En_10_Figaah_HTML.png)

一行 `shellofirst.obj` 的文本。给出了 Microsoft 库管理器版本。

带有 `/DEF` 选项的 `lib` 工具会创建一个扩展名为 `.lib` 的导入库和一个扩展名为 `.exp` 的导出文件。随后，`link` 工具使用导出文件来创建可执行文件（通常是一个动态链接库，dll），而导入库则用于在创建使用所创建 dll 的程序时解析引用。

最后，带有 `/DLL` 开关的 `link` 工具从我们的目标文件 `shellofirst.obj` 和 `shellosecond.obj` 创建所需的 `hello.dll` 库：

![](img/541640_1_En_10_Figaai_HTML.png)

一行 `shellofirst.obj` 和 `shellosecond.obj` 的文本。给出了 Microsoft 增量链接器版本。

请注意，包含文件 `hello.h` 间接参与了编译和构建过程：在文件 `shellofirst.cpp` 和 `shellosecond.cpp` 中，`hello.h` 是通过条件编译指令包含的：

![](img/541640_1_En_10_Figaaj_HTML.png)

一行定义 `HELLO_EXPORTS` 并包含 `hello.h` 的命令行。

由于 `_MSC_VER` 常量在使用 Microsoft C/C++ 编译器编译时被定义，因此通过指令

![](img/541640_1_En_10_Figaak_HTML.png)

一行文本，内容为 `define HELLO_EXPORTS`。

`HELLO_EXPORTS` 常量也将被定义，这反过来会激活 `hello.h` 文件内容中的指令

![](img/541640_1_En_10_Figaal_HTML.png)

一行 `HELLO_API` `__declspec(dll export)` 的文本。

该文件现在被包含在 `shellofirst.cpp` 和 `shellosecond.cpp` 文件中。因此，所有这些将导致在编译 `shellofirst.cpp` 和 `shellosecond.cpp` 文件时，函数描述

![](img/541640_1_En_10_Figaam_HTML.png)

一个 `HELLO_API` 的算法。它将 `first` 和 `second` `hello` 转换为 `void` 文件。

这意味着这些函数将从对象库中导出。Microsoft C/C++ 编译器指令 `__declspec(dllexport)` 正是用于指定导出的对象。

使用带有 `/EXPORTS` 开关的 `dumpbin` ^(¹⁹) 工具，我们可以检查 `hello.dll` 库是否确实导出了我们的函数：

![](img/541640_1_En_10_Figaan_HTML.png)

一个文本框，显示 `hello.dll` 文件及其组件，如导出和摘要。

## 10.4 结论

在本章中，我们通过一个简单的示例，演示了如何使用 MinGW 和 Microsoft C/C++ 编译器创建静态库和动态库。对于 Microsoft C/C++ 编译器，技术文献主要描述了使用 WinAPI 接口创建库的方法。我们遵循了一种不同的、较少使用的方法，该方法在 Microsoft 文档中有描述。

脚注 1   2   3   4   5