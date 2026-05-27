# 2. 编译与运行

## Visual Studio 编译

接续上一章，Hello World 程序现已完成，可以编译和运行了。你可以通过转到“调试”菜单并单击“开始执行（不调试）”（Ctrl+F5）来完成此操作。然后 Visual Studio 会编译并运行该应用程序，并在控制台窗口中显示文本。

如果你改为从“调试”菜单中选择“开始调试”（F5），则显示 Hello World 的控制台窗口会在 `main` 函数执行完毕后立即关闭。为防止这种情况，你可以在 `main` 函数的末尾添加对 `cin.get` 函数的调用。此函数属于控制台输入流，将读取键盘输入，直到按下回车键。

```
#include <iostream>
using namespace std;
int main()
{
    cout << "Hello World";
    cin.get();
}
```

## 控制台编译

作为使用 IDE 的替代方案，只要你拥有 C++ 编译器，也可以从终端窗口编译源文件。¹ 例如，在 Linux 机器上，你可以使用 GNU C++ 编译器，它作为 GNU 编译器套件（GCC）的一部分，几乎存在于所有 UNIX 系统上，包括 Linux 和 BSD 系列。该编译器也可以通过下载 MinGW 安装在 Windows 上，或者作为 Xcode 开发环境的一部分安装在 Mac 上。

要使用 GNU 编译器，你可以在终端窗口中输入其名称 `g++`，并将输入和输出文件名作为参数提供。然后它会生成一个可执行文件，运行时与在 Windows 下的 Visual Studio 中编译的结果相同。

```
g++ MyApp.cpp -o MyApp.exe
./MyApp.exe
Hello World
```

## 注释

注释用于在源代码中插入说明。它们对最终程序没有影响，仅用于增强代码的可读性，无论对你还是对其他开发者都是如此。C++ 有两种注释符号：单行注释和多行注释。单行注释以 `//` 开头，延伸到行尾。

```
// 单行注释
```

多行注释可以跨越多行，由 `/*` 和 `*/` 分隔。

```
/* 多行
注释 */
```

请记住，空白字符——例如注释、空格和制表符——通常会被编译器忽略。这让你在格式化代码方面拥有很大的自由度。

脚注 1

[`http://www.stroustrup.com/compilers.html`](http://www.stroustrup.com/compilers.html)