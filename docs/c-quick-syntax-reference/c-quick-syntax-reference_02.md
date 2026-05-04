# 2. 编译与运行

摘要

接续上一章，Hello World 程序现已完成，可以编译和运行了。您可以通过转到“调试”菜单并单击“开始执行（不调试）”（Ctrl + F5）来完成此操作。然后 Visual Studio 会编译并运行应用程序，在控制台窗口中显示文本。

## Visual Studio 编译

接续上一章，Hello World 程序现已完成，可以编译和运行了。您可以通过转到“调试”菜单并单击“开始执行（不调试）”（Ctrl + F5）来完成此操作。然后 Visual Studio 会编译并运行应用程序，在控制台窗口中显示文本。

如果您改为从“调试”菜单中选择“开始调试”（F5），则显示 Hello World 的控制台窗口会在 main 函数执行完毕后立即关闭。为防止这种情况，您可以在 main 函数的末尾添加对 `cin.get()` 函数的调用。此函数属于控制台输入流，它将从键盘读取输入，直到按下回车键。

`#include <iostream>`

`using namespace std;`

`int main()`

`{`

  `cout << "Hello World";`

  `cin.get();`

`}`

## 控制台编译

作为使用 IDE 的替代方案，只要您有 C++ 编译器，也可以从命令行编译源文件。¹ 例如，在 Linux 机器上，您可以使用 GNU C++ 编译器，该编译器几乎适用于所有 Unix 系统。您键入编译器名称“g++”，并将输入和输出文件名作为参数提供。然后它会生成一个可执行文件，运行该文件会得到与在 Windows 下编译相同的结果。

`g++ MyApp.cpp -o MyApp.exe`

`./MyApp.exe`

`Hello World`

## 注释

C++ 有两种注释符号——单行注释和多行注释。它们用于在源代码中插入注释，对最终程序没有影响。

`// 单行注释`

`/* 多行`

   `注释 */`

脚注 1

[`http://www2.research.att.com/∼bs/compilers.html`](http://www2.research.att.com/)

