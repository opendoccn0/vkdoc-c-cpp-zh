# 13. 脚本编程

C++ 是一种功能强大的编程语言，可通过多种方式使用，并支持多种不同的编程范式。它允许高级的面向对象抽象和泛型编程，同时也允许你进行非常底层的编码，从而考虑 CPU 特性，例如缓存行的长度。这种强大功能的代价是需要将语言编译成机器码。编译、构建和链接 C++ 是程序员需要承担的任务，对于非程序员来说并不容易理解。

脚本语言有助于降低对程序进行代码相关修改的门槛，并使美术和设计团队能够控制高级任务。诸如屏幕布局和 UI 流程之类的内容用脚本语言编写是很常见的，这样团队中的非编程成员就可以轻松更改它们。有几种流行的脚本语言可用，例如 Python、Ruby、R 和 Lua。本章将探讨 Lua 编程语言与 C++ 的不同之处，以及如何将 Lua 解释器和引擎集成到你的 C++ 程序中。

## 配方 13-1. 在 Visual Studio C++ 中运行 Lua 命令

### 问题

你希望使用 Visual Studio 创建一个集成了 Lua 脚本语言的程序。

### 解决方案

Lua 编程语言可以轻松集成到你的 Visual Studio 项目中。

### 工作原理

Visual Studio 程序可以由多个组成部分构建而成。Visual Studio 通过为你的应用程序创建一个包含一个或多个*项目*的*解决方案*文件来支持这一点。Visual Studio 中的项目可以配置为创建 EXE、静态库、动态库等。

对于本配方，你将创建一个包含一个项目的解决方案，该项目通过 NuGet 安装了 Lua 库。请按照以下步骤创建一个项目，该项目构建一个链接到 Lua C 库的应用程序（你的图形界面可能略有不同，因为 Visual Studio 是一个动态变化的应用程序）。在此示例中，我们将获取三个包以允许在 Visual Studio 2019 中使用 Lua：Sol3、Lua 和 lua.redist（由 R. Ierusalimschy、L. H. de Figueiredo 和 W. Cele 提供）。我们将首先从我们的 C++ 应用程序中运行 Lua 代码：

![../images/326982_2_En_13_Chapter/326982_2_En_13_Figa_HTML.jpg](img/326982_2_En_13_Figa_HTML.jpg)

1.  `Sol` 是一个用于 C++ 和 Lua 绑定的框架。从 [`https://github.com/ThePhD/sol2/releases`](https://github.com/ThePhD/sol2/releases) 下载你需要的 `sol.hpp` 文件。通过网络在 [`https://sol2.readthedocs.io/en/latest/`](https://sol2.readthedocs.io/en/latest/) 查找 `Sol` 以获取更多信息。

2.  启动一个空的 C++ 项目；添加一个源文件。确保将项目、属性、配置属性、常规和 C++ 语言标准设置为预览最新 C++20。

    ![../images/326982_2_En_13_Chapter/326982_2_En_13_Fig1_HTML.jpg](img/326982_2_En_13_Fig1_HTML.jpg)

    图 13-1

    启动新的 Visual Studio 项目

3.  将 `sol.hpp` 文件复制到你的 Visual Studio 项目目录中，并将其添加为头文件。

4.  将以下代码复制到源文件中。

5.  在引用下，使用*管理 NuGet 包*来安装 `Lua` 和 `lua.redist`。`NuGet` 是 .NET 的包管理器，允许你生成和使用包（在我们的案例中，安装 Lua 和相关的运行时可再发行组件）。

6.  构建项目，然后选择调试，并开始执行（不调试）。

    你所做的是安装了 Lua 库，以便 Visual Studio 能够看到它们，然后在加载了两个 Lua 库（一个作为命令，另一个作为脚本，稍后我们将看到它可以用于更多用途）后执行了一个 Lua 打印命令。最后，我们在结束时从内存中卸载了内容。

```cpp
#include "sol.hpp"
int main()
{
sol::state state;
state.open_libraries(sol::lib::base, sol::lib::package); // 打开库
state.do_string("print(\'Hello World!\')");
state.script("print('printing from a script now!')");
state.~state(); // 关闭
return 0;
}
```

清单 13-1

C++ 中的一个简单 Lua 程序

### 在 C++ 中创建并打开一个 Lua 脚本文件

下一个示例将使用与前一个示例相同的设置，但允许程序创建一个 Lua 脚本，在其中放入一个命令（print），然后读取并执行该脚本。

```cpp
#define SOL_ALL_SAFETIES_ON 1
#include "sol.hpp"
#include 
#include 
using namespace std;
int main()
{
ofstream out("first_lua_script.lua"); // 从 C++ 创建一个 lua 脚本
out << "print('Hello World from a lua script file')" << endl; // 在其中放入一个命令
out.close(); // 关闭 fstream
sol::state lua;
lua.open_libraries(sol::lib::base, sol::lib::package);
lua.do_string("print('Write and read a Lua script')");
try  // 确保我们可以打开文件
{    // 从文件加载并执行，两个命令作用相同
lua.script_file("first_lua_script.lua");
lua.do_file("first_lua_script.lua");
}
catch (...) // 如果无法打开文件则给出友好错误提示
{
cerr << "哎呀，我打不开这个文件！";
}
lua.~state(); // 优雅地关闭
remove("a_lua_script.lua"); // 删除我们创建的文件
cout << "\n 全部完成！\n";
return 0;
}
```

清单 13-1B

一个创建并读取 Lua 脚本的 C++ 程序

## 配方 13-2. 在 Eclipse 中创建 Lua 库项目

### 问题

你希望使用 Lua 作为脚本语言创建一个 C++ 程序，并且你正在安装了 Eclipse 的 Linux 计算机上进行开发。你也不想使用预编译的库，而是希望从源代码构建自己的库。

### 解决方案

Lua 也以源代码形式提供，你可以创建一个 Eclipse 项目，将其构建为静态库，以便包含在其他程序中。你可以从 LuaBinaries ([`http://luabinaries.sourceforge.net/download.html`](http://luabinaries.sourceforge.net/download.html)) 下载 Linux 和 Mac OS X 的源代码和预构建二进制文件，但如下所示，自己构建可以完全控制构建过程。

### 工作原理

Eclipse IDE 允许您创建新的静态库项目，这些项目可以链接到应用程序项目中。请从 [`www.eclipse.org/downloads/`](http://www.eclipse.org/downloads/) 下载并安装适合您操作系统的版本。按照以下步骤创建一个 Eclipse 项目，为您的 Lua 项目构建一个兼容 Linux 的静态库：

1.  打开 Eclipse IDE，并切换到 C/C++ 透视图。

2.  右键单击项目资源管理器窗口，选择 新建 ➤ C++ 项目。

3.  展开静态库类别，然后选择空项目。

4.  为项目命名，并选择一个文件夹来存储项目。

5.  点击完成。

6.  在项目资源管理器窗口中右键单击您的新项目，选择 新建 ➤ 源文件夹。为其命名。

7.  从 [`www.lua.org`](http://www.lua.org) 下载 Lua 源代码。

8.  解压您获得的 `tar.gz` 文件，并将 `src` 文件夹中的 `.c` 和 `.h` 文件复制到您新创建的项目源文件夹中。

9.  在项目资源管理器窗口中右键单击您的项目，选择刷新。

10. 观察到 Lua 源文件和头文件出现在项目资源管理器窗口中。

11. 右键单击项目，选择构建以确保源代码正确编译。

12. 在项目资源管理器窗口中右键单击空白区域，选择 新建 ➤ C++ 项目。

13. 选择可执行文件 ➤ Hello World C++ 项目。

14. 设置项目名称字段。

15. 选择一个位置。

16. 点击完成。

17. 在项目资源管理器窗口中右键单击您新的可执行项目，选择属性。

18. 点击 C/C++ 构建类别，确保配置设置为调试。

19. 展开 C/C++ 构建类别，点击设置。

20. 在 GCC C++ 链接器类别下选择库选项。

21. 在库部分点击添加选项，然后输入 `Lua`（您无需输入 `libLua.a`——lib 和 .a 部分会自动添加）。

22. 在库搜索路径选项上点击添加选项。

23. 点击工作区。

24. 选择 Lua 项目中的调试文件夹。

25. 对发布配置重复步骤 18–24（您需要在发布文件夹和库生成之前，以发布配置构建 Lua 项目）。

26. 在 C/C++ 构建 ➤ 设置对话框中，选择 GCC C++ 编译器 ➤ 包含部分。

27. 将配置设置为所有配置。

28. 在包含路径部分点击添加选项。

29. 点击工作区按钮。

30. 选择您在步骤 6 中添加到 Lua 项目的源文件夹。

31. 在 C/C++ 构建 ➤ 设置部分的 GCC C++ 编译器设置下，选择杂项部分。

32. 在其它标志字段中添加 `–std=c++11`。

33. 用清单 13-2 中的源代码替换您的 `main` 函数。

34. 调试您的应用程序，并单步执行以确保清单 13-2 中的 `pLuaState` 变量有效，并且一切按预期完成。

```c++
#include "lua.hpp"
int main()
{
lua_State* pLuaState{ luaL_newstate() };
if (pLuaState)
{
luaL_openlibs(pLuaState);
lua_close(pLuaState);
}
return 0;
}
```

清单 13-2

一个简单的 Lua 程序

本方法中的步骤允许您在 Eclipse 中创建一个 Lua 静态库项目，您可以在本章的其余部分中使用它。

## 方法 13-3. 在 Xcode 中创建 Lua 项目

### 问题

您希望在 Xcode 中创建一个使用 Lua 编程语言进行脚本编写的 C++ 程序。

### 解决方案

您可以在 Xcode 中创建项目，这些项目允许您生成静态库以链接到 C++ 应用程序中。

### 工作原理

Xcode IDE 允许您创建可以构建可执行文件或库的项目。本方法向您展示如何配置项目，将 Lua 源代码构建为静态库，并将其链接到另一个生成可执行文件的项目中。从 App Store 下载适合您 Apple 操作系统的 Xcode 版本，然后按照以下步骤设置您的项目：

1.  打开 Xcode。

2.  选择创建一个新的 Xcode 项目。

3.  在 OS X 框架与库部分中选择库选项。

4.  点击下一步。

5.  将产品名称设置为 Lua。

6.  将框架更改为无。

7.  将类型更改为静态。

8.  选择一个文件夹来存储 Xcode 库项目。

9.  从 [`www.lua.org`](http://www.lua.org) 下载 Lua 源代码。

10. 解压从网页获得的 `tar,gz` 文件。

11. 将 `src` 文件夹中的源文件复制到步骤 8 中创建的 Lua 项目文件夹中。

12. 在 Xcode 中右键单击项目，选择将文件添加到 Lua。

13. 关闭 Xcode。

14. 打开 Xcode。

15. 选择创建一个新的 Xcode 项目。

16. 从 OS X 应用程序部分选择命令行工具选项。

17. 设置产品名称字段。

18. 取消选中使用故事板选项。

19. 点击下一步。

20. 选择一个文件夹来存储项目。

21. 打开 Finder，浏览到包含您的 Lua 项目的文件夹。

22. 将 `xcodeproj` 文件拖入 Xcode 窗口中的 `app` 项目。现在您应该在 `app` 项目下看到 Lua 项目。

23. 点击 `app` 项目，然后点击构建阶段选项。

24. 展开与库链接二进制文件选项。

25. 点击加号。

26. 从工作区部分选择 `libLua.a`。

27. 点击构建设置。

28. 双击头文件搜索路径选项。

29. 点击加号，并输入您的 Lua 项目中 Lua 源代码的路径。

30. 用清单 13-3 中的代码替换 `AppDelegate.m` 中的代码。

31. 构建并调试您的程序，使用断点确保 Lua 状态被正确初始化。

```c++
#import "AppDelegate.h"
#include "lua.hpp"
@property (weak) IBOutlet NSWindow *window;
@end
@implementation AppDelegate
- (void)applicationDidFinishLaunching:(NSNotofication *)aNotification {
lua_State* pLuaState{ luaL_newstate() };
if (pLuaState)
{
luaL_openlibs(pLuaState);
lua_close(pLuaState);
}
}
- (void)applicationWillTerminate:(NSNotification *)aNotification {
}
@end
```

清单 13-3

一个用于 Xcode 的简单 Lua 程序

本章提供的步骤和代码是使用 Xcode 6.1.1 生成的。您可能需要修改本章中的其余示例，将 `main` 函数替换为 `applicationDidFinishLaunching` Objective-C 方法。如果您的程序无法编译，请尝试在标识和类型设置中将源文件类型从 Objective-C 更改为 Objective-C++。

## 方法 13-4. 使用 Lua 编程语言

### 问题

您是一名 C++ 程序员，希望在将 Lua 添加到自己的应用程序之前学习它。

### 解决方案

Lua 编程语言文档可在 [`www.lua.org`](http://www.lua.org) 获取，用于测试代码的在线演示可在 [`www.lua.org/demo.html`](http://www.lua.org/demo.html) 获取。Windows 版下载地址为 [`https://github.com/rjpcomputing/luaforwindows/releases/tag/v5.1.5-52`](https://github.com/rjpcomputing/luaforwindows/releases/tag/v5.1.5-52)。对于 Linux 和 Mac，有几种方法，例如通过 apt-get 等。但您也可以轻松地从 [`http://luadist.org/`](http://luadist.org/) 下载安装二进制文件。根据您的平台，选择一个并安装它。然后使用 Lua 脚本编辑器来练习这种非常有用的语言。

### 工作原理

Lua 编程语言与 C++ 几乎完全不同。C++ 是一种编译型语言，直接在 CPU 上执行。而 Lua 则是一种解释型语言，由运行在 CPU 上的虚拟机执行。Lua 语言自带一个用 C 语言编写的虚拟机，并提供了源代码。这意味着你可以将虚拟机嵌入到你编写的任何 C 或 C++ 程序中，并使用脚本语言来编写和控制应用程序的高级功能。

在开始此类任务之前，最好先了解 Lua 编程语言的一些特性。

## Lua 编程语言详解

### 使用变量

C++ 变量是静态类型的。这意味着变量的类型在声明时指定，并且在未来任何时候都不能更改。一个 `int` 在其整个生命周期内始终是 `int`。这有助于使 C++ 程序在 CPU 上运行时具有可预测性和高性能，因为可以对正确的变量类型使用正确的指令。另一方面，Lua 代码在虚拟机中运行；因此，变量可以表示的类型限制较少。这使得 Lua 被称为*动态类型语言*。清单 13-4 展示了动态类型对正在执行的程序的影响。

```lua
variable = 1
print(variable)
print(type(variable))
variable = "1"
print(variable)
print(type(variable))
-- Listing 13-4: Working with Lua Variables
```

你可以复制清单 13-4 中的代码，直接粘贴到 [`www.lua.org/demo.html`](http://www.lua.org/demo.html) 提供的 Lua 在线演示中。该演示有运行、清除、恢复和重启 Lua 虚拟机的控件。粘贴或输入清单 13-4 中的代码后，点击“运行”，网页将生成以下输出：

```
1
number
1
string
```

这个输出让你看到动态类型在起作用。清单 13-4 首先将一个整数值赋给 `variable`。`print` 函数将其输出为日志中的数字 1。`type` 函数返回一个字符串，表示调用时变量的类型。第一次调用 `type` 返回 `number` 作为变量的类型。然后将值“1”的字符串表示赋给 `variable`。`print` 函数表示字符串值 1 的方式与整数值相同。无法从输出中判断变量当前存储的是哪种类型。第二次调用 `type` 函数则清楚地表明该值实际上是一个字符串，不再是数字。

如果你不小心，动态类型语言可能会让你的程序发生一些有趣的事情。在 C++ 中，除非你重载赋值运算符来处理这种特殊情况，否则无法将数字添加到字符串中。Lua 可以轻松处理此类操作。清单 13-5 展示了这一点。

```lua
variable = 1
print(variable)
print(type(variable))
variable = "1"
print(variable)
print(type(variable))
variable = variable + 1
print(variable)
print(type(variable))
-- Listing 13-5: Adding a Number to a String
```

清单 13-5 在最初清单 13-4 所示的代码中添加了一个额外操作。此操作将值 1 加到 `variable` 上。回想一下之前的输出，`variable` 中的值最后是由一个字符串表示的。以下输出显示了执行清单 13-5 后发生的情况：

```
1
number
1
string
2.0
number
```

该变量现在持有一个由浮点值 2.0 表示的数字。然而，并非所有字符串都是平等的。如果你尝试将一个数字添加到一个无法转换为数字的字符串上，那么你将收到一个错误。清单 13-6 展示了尝试此操作的代码。

```lua
variable = "name"
variable = variable + 1
-- Listing 13-6: Adding a Number to a Non-numeric String
```

这段代码会导致 Lua 虚拟机产生以下错误：

```
input:2: attempt to perform arithmetic on a string value (global 'variable')
```

所有 Lua 算术运算符都可以转换类型。如果两个变量都是整数，那么结果值也是整数。如果其中一个或两个值是浮点数，那么结果是浮点数。最后，如果其中一个或两个值是可以转换为数字的字符串，那么结果值是浮点数。你在清单 13-4 的输出中看到了这一点，其中 `print` 显示的值是 2.0，`.0` 代表一个浮点数。某些运算符，例如除法运算符和指数运算符，总是返回由浮点数表示的值。

这些示例展示了 Lua 编程语言的一个特性，使得非程序员更容易使用它。你不需要像使用 C++ 时那样对变量的底层类型有如此牢固的掌握。无需担心是否有足够的字节来表示值 512，以及是否需要在 `char`、`short` 和 `int` 之间进行选择。你也不需要担心处理 C 风格字符串或 C++ STL 字符串。任何变量都可以存储 Lua 支持的任何类型，只需在代码中的任何时候将一个值赋给一个变量即可。

### 使用函数

上一节展示了 Lua 有一些可以调用的内置函数。你也可以使用 `function` 关键字创建自己的函数。清单 13-7 创建了一个 Lua 函数。

```lua
variable = "name"
function ChangeName()
variable = "age"
end
print(variable)
ChangeName()
print(variable)
-- Listing 13-7: 创建并调用函数
```

清单 13-7 首先定义了一个存储值 "name" 的变量。接着是一个函数定义，它将 `variable` 的值改为 "age"。函数中的代码在函数定义时并不会被调用。这一点可以从 `print` 调用生成的输出中看出。第一次调用 `print` 输出 `name`，第二次调用则输出 `age`。

这是一个很有用的例子，因为它展示了 Lua 变量默认是全局的。`variable` 存储的值被打印了两次：一次在调用 `ChangeName` 之前，一次在之后。如果 `variable` 不是全局的，那么两次打印的值应该相同。Lua 确实支持创建局部变量，但使用时必须小心。清单 13-8 展示了将 `variable` 设为局部变量时会发生什么。

```lua
local variable = "name"
function ChangeName()
variable = "age"
end
print(variable)
ChangeName()
print(variable)
-- Listing 13-8: 将变量设为局部变量
```

在清单 13-8 中，为 `variable` 添加 `local` 限定符对所示代码没有任何作用。将其设为局部变量，本质上只是告诉 Lua 虚拟机该变量可以在当前作用域内的任何地方访问——这意味着在当前文件内的任何地方。如果你在使用 Lua 演示程序，可以想象输入代码的文本框就是一个单独的 Lua 文件。为了防止 `ChangeName` 函数访问同一个 `variable` 实例，你还需要在这个变量上也使用 `local` 关键字，如清单 13-9 所示。

```lua
local variable = "name"
function ChangeName()
local variable = "age"
end
print(variable)
ChangeName()
print(variable)
-- Listing 13-9: 将 ChangeName 中的变量设为局部变量
```

清单 13-9 中对 `print` 的两次调用都会导致值 "name" 被输出到输出窗口。我建议将所有变量都设为局部变量，以确保你的代码不太可能引入难以追踪的错误，这些错误通常是由于无意中在多个地方同时使用了相同的变量名而导致的。

Lua 中的函数总是会返回值。清单 13-9 中的 `ChangeName` 函数没有指定返回值，因此它会隐式地返回 `nil`。这一点可以在清单 13-10 中看到。

```lua
function GetValue()
local variable = "age"
end
local value = GetValue()
print(value)
-- Listing 13-10: 返回 nil 的函数
```

这段代码向变量 `value` 返回了 `nil`，并由 `print` 函数打印出来。`nil` 值相当于 C++ 中的 `nullptr`。它表示没有值，而不是代表 0。尝试操作 `nil` 值会导致 Lua 错误，例如：

```
input:8: attempt to perform arithmetic on a nil value (local 'value')
```

这个错误是在尝试给存储了 `nil` 的 `value` 加 1 时产生的。你可以通过从 `GetValue` 函数中正确返回值来避免这个错误，如清单 13-11 所示。

```lua
function GetValue()
return "age"
end
local value = GetValue()
print(value)
-- Listing 13-11: 从函数中正确返回值
```

这个清单展示了 `return` 函数的使用方式与 C++ 中相同。不过，Lua 的 `return` 语句与 C++ 中的 `return` 并不完全相同。你可以使用逗号运算符（`,`）从一个函数中返回多个值。清单 13-12 展示了这一用法。

```lua
function GetValues()
return "name", "age"
end
local name, age = GetValues()
print(name)
print(age)
-- Listing 13-12: 多个返回值
```

清单 13-12 展示了要从一个函数返回并存储多个值，你必须在定义函数和调用函数时，在 `return` 语句和赋值语句中使用逗号运算符。

### 使用表

Lua 提供表（table）作为存储信息集合的一种方式。表既可以用作基于整数索引的标准数组，也可以用作包含键值对的关联数组。使用花括号即可创建表，如代码清单 13-13 所示。

```lua
newTable = {}
-- 代码清单 13-13: 创建一个表
```

这段代码简单地创建了一个表，现在它可以用来存储值。关联表可以使用任何类型的变量作为键，包括字符串、浮点数、整数，甚至其他表。代码清单 13-14 展示了如何将 Lua 表用作关联数组。

```lua
newTable = {}
newTable["value"] = 3.14
newTable[3.14] = "value"
keyTable = {}
newTable[keyTable] = "VALID"
print(newTable["value"])
print(newTable[3.14])
print(newTable[keyTable])
-- 代码清单 13-14: 向关联数组添加值
```

代码清单 13-14 使用键向 Lua 表添加值。该清单中包含了使用字符串、浮点数和其他表作为键的示例，你可以看到如何使用数组运算符为表中的键赋值，以及如何从表中读取值。在向 `newTable[3.14]` 这个键赋值之前，尝试读取该键的值会返回 `nil`。这也是从表中移除值的方法：将你想要移除的键赋值为 `nil`。代码清单 13-15 展示了从表中移除对象的过程。

```lua
newTable = {}
newTable["nilValue1"] = 1
newTable["nilValue2"] = 2
print(newTable["nilValue1"])
print(newTable["nilValue2"])
newTable["nilValue1"] = nil
print(newTable["nilValue1"])
print(newTable["nilValue2"])
-- 代码清单 13-15: 从表中移除对象
```

Lua 表也可以用作 C 风格的数组，并且 Lua 语言提供了辅助函数来帮助管理这类数组。代码清单 13-16 展示了数组表的创建及其元素的修改。

```lua
newTable = {}
table.insert(newTable, "first")
table.insert(newTable, "second")
table.insert(newTable, "third")
print(newTable[2])
print(newTable[2])
table.insert(newTable, 2, "fourth")
print(newTable[2])
table.remove(newTable, 1)
print(newTable[1])
print(newTable[2])
print(newTable[3])
print(newTable[4])
-- 代码清单 13-16: 创建一个 Lua 数组
```

代码清单 13-16 使用了 Lua 的 `table.insert` 和 `table.remove` 函数。`insert` 函数有两种使用方式：不带索引时，将元素添加到数组末尾；或者将索引作为第二个参数，将元素插入到数组中，并将该位置之后的所有元素依次后移。这表明 Lua 数组的行为更像 C++ 的 `vector`。`remove` 函数接受你想要从数组中移除的索引。

Lua 还提供了一个 `#` 运算符，可用于数组样式的表。代码清单 13-17 展示了它的用法。

```lua
newTable = {}
table.insert(newTable, "first")
table.insert(newTable, "second")
table.insert(newTable, "third")
print(#newTable)
newTable[9] = "fourth"
print(newTable[9])
print(#newTable)
-- 代码清单 13-17: 使用 # 运算符
```

代码清单 13-17 中的 `#` 运算符返回它能找到的最后一个连续索引。前三个元素使用 `insert` 方法添加，没有问题，因此它们具有连续的索引。然而，手动添加到索引 9 的元素则没有。这导致你无法使用 `#` 运算符来统计数组中的元素数量，除非你能确保数组中的所有索引都是连续的。

## 使用流程控制

Lua 提供了 `if` 语句、`for` 循环和 `while` 循环来帮助你组织程序结构。这些语句可用于做出决策以及遍历表中的所有元素。清单 13-18 展示了 Lua 的 `if` 语句。

```
value1 = 1
value2 = 2
if value1 == value2 then
print("Are equal")
elseif value1 ~= value2 then
print("Not equal")
else
print("Shouldn't be here!")
end
清单 13-18
使用 Lua if 语句
```

Lua 的 `if` 语句通过创建一个求值结果不为 `nil` 且不为 `false` 的表达式，并将其包裹在 `if...then` 语句中构成。`if` 块中的代码会创建自己的作用域，并且可以包含自己的 `local` 变量。`elseif` 语句用于按顺序对多个表达式进行求值，而 `else` 语句则可以在需要时提供默认行为。`elseif` 和 `else` 语句都是可选的，并非必需。整个 `if` 语句块使用 `end` 关键字结束。

从 C++ 转向 Lua 并使用诸如 `if` 之类的流程控制语句时，有几点需要注意。当使用 `if` 语句时，将变量赋值为 0 会导致测试结果为真。`if` 语句判断的是“不为 `nil`”且“不为 `false`”，因此 0 被视为真值。清单 13-18 还展示了不等运算符，在 Lua 中它使用 `~` 字符代替 C++ 语言中的 `!`。

这些情况同样适用于 `while` 语句，如清单 13-19 所示。

```
value1 = 2
while value1 do
print("We got here! " .. value1)
value1 = value1 - 1
if value1 == -1 then
value1 = nil
end
end
清单 13-19
使用 Lua while 循环
```

这段代码使用 `while` 循环来展示在 Lua 控制语句中，值为 0 会被求值为真。输出结果如下：

```
We got here! 2
We got here! 1
We got here! 0
```

在 `if` 语句触发并将 `value1` 的值设置为 `nil` 后，循环最终终止。清单 13-20 展示了一种更好的控制 `while` 循环终止的方法。

```
value1 = 2
while value1 do
print("We got here! " .. value1)
value1 = value1 - 1
if value1 == -1 then
break
end
end
清单 13-20
更好的 while 循环终止方式
```

清单 13-20 使用 `break` 语句来退出 `while` 循环的执行。`break` 语句的工作方式与你从 C++ 中了解到的完全一致。清单 13-21 展示了另一种退出循环的方式。

```
value1 = 2
while value1 >= 0 do
print("We got here! " .. value1)
value1 = value1 - 1
end
清单 13-21
使用比较运算符退出循环
```

尽管在 `while` 循环测试中，值 0 会产生真值结果，但在正常操作情况下，与 0 进行比较或任何其他有效的比较最终都会返回 false。这里将 `value1` 的值与 0 进行比较，一旦该值低于 0，循环就会停止执行。

你可以使用 Lua 的 `for` 循环来迭代执行算法。清单 13-22 展示了一个简单的 `for` 循环。

```
for i=0, 10, 2 do
print(i)
end
清单 13-22
一个 Lua for 循环
```

这个 `for` 循环会打印数字 0、2、4、6、8 和 10。生成 `for` 循环的语句需要一个起始位置（本例中是一个变量及其值）、一个限制值，最后是一个步长。这个示例创建了一个变量并赋值为 0，循环直到该变量大于限制值，并在每次迭代中将步长加到该变量上。循环从 0 开始，每次迭代加 2，当变量值大于 10 时结束。如果步长是负数，它会一直循环直到变量值小于限制值。

你还可以使用 `for` 循环配合 `pairs` 或 `ipairs` 函数来遍历表。清单 13-23 展示了它们的实际应用。

```
newTable = {}
newTable["first"] = 1
newTable["second"] = 2
newTable["third"] = 3
for key, value in pairs(newTable) do
print(key .. ": " .. value)
end
newTable = {}
table.insert(newTable, "first")
table.insert(newTable, "second")
table.insert(newTable, "third")
for index, value in ipairs(newTable) do
print(index .. ": " .. value)
end
清单 13-23
使用 pairs 和 ipairs
```

`pairs` 函数返回关联数组表中每个元素的键和值，而 `ipairs` 函数则返回数组样式表的数字索引。这段代码展示了 Lua 能够从函数返回多个值的优势。

## 食谱 13-5：从 C++ 调用 Lua 函数

### 问题

你的程序中有一个任务，如果能利用 Lua 脚本提供的快速迭代能力，将会受益匪浅。

### 解决方案

Lua 编程语言附带了源代码，允许你在程序运行时编译和执行脚本。

### 工作原理

Lua C++ API 为 Lua 状态的栈提供了一个编程接口。C++ API 可以操作这个栈，向 Lua 代码传递参数，并从 Lua 接收返回值。这种能力让你能够创建 Lua 源文件，这些文件随后可以充当 Lua 函数。这些 Lua 函数可以在程序运行时进行更新，从而让你能够比仅使用 C++ 时更快地迭代程序逻辑。

Lua API 是使用 C 编程语言提供的。这意味着，如果你想采用更符合 C++ 风格的方式来使用 Lua，就必须创建代理对象。清单 13-24 展示了如何创建一个程序，该程序从 C++ 加载并执行一个 Lua 脚本作为函数。

```cpp
#include <iostream>
#include "lua.hpp"

using namespace std;

class Lua
{
private:
    lua_State* m_pLuaState{ nullptr };

public:
    Lua()
    : m_pLuaState{ luaL_newstate() }
    {
        if (m_pLuaState)
        {
            luaL_openlibs(m_pLuaState);
        }
    }

    ~Lua()
    {
        lua_close(m_pLuaState);
    }

    Lua(const Lua& other) = delete;
    Lua& operator=(const Lua& other) = delete;
    Lua(Lua&& rvalue) = delete;
    Lua& operator=(Lua&& rvalue) = delete;

    bool IsValid() const
    {
        return m_pLuaState != nullptr;
    }

    int LoadFile(const string& filename)
    {
        int status{ luaL_loadfile(m_pLuaState, filename.c_str()) };
        if (status == 0)
        {
            lua_setglobal(m_pLuaState, filename.c_str());
        }
        return status;
    }

    int PCall()
    {
        return lua_pcall(m_pLuaState, 0, LUA_MULTRET, 0);
    }
};

class LuaFunction
{
private:
    Lua& m_Lua;
    string m_Filename;

    int PCall()
    {
        return m_Lua.PCall();
    }

public:
    LuaFunction(Lua& lua, const string& filename)
    : m_Lua{ lua }
    , m_Filename(filename)
    {
        m_Lua.LoadFile(m_Filename);
    }

    ~LuaFunction() = default;

    LuaFunction(const LuaFunction& other) = delete;
    LuaFunction& operator=(const LuaFunction& other) = delete;
    LuaFunction(LuaFunction&& rvalue) = delete;
    LuaFunction& operator=(LuaFunction&& rvalue) = delete;

    int Call()
    {
        m_Lua.GetGlobal(m_Filename);
        return m_Lua.PCall();
    }
};

int main(int argc, char* argv[])
{
    Lua lua;
    if (lua.IsValid())
    {
        const string filename{ "LuaCode1.lua" };
        LuaFunction function(lua, filename);
        function.Call();
    }
    return 0;
}
```

清单 13-24
将简单的 Lua 脚本作为函数调用

清单 13-24 展示了一种将所有 Lua C 函数封装在单个类实现中的方法。这让你可以将所有这些方法的定义放在一个 C++ 文件中，并限制整个程序中对 Lua 的依赖。因此，`Lua` 类负责维护管理程序 Lua 上下文的 `lua_State` 指针。这个示例创建了一个限制复制或移动 `Lua` 对象能力的类；你可能需要允许这种操作，但对于这些示例来说并非必要。

`Lua` 类的构造函数调用了 `luaL_newstate` 函数。这个函数会调用 `lua_newstate` 并传递默认参数。如果你想为 Lua 状态机提供自己的内存分配器，可以直接调用 `lua_newstate`。成功调用 `luaL_newstate` 后，`m_pLuaState` 字段会存储该状态的有效地址。如果成功，则会调用 `luaL_openlibs` 函数。这个函数会自动将 Lua 提供的库加载到你创建的状态中。如果你不需要 Lua 内置库的功能，可以避免调用此函数。

`Lua` 类的析构函数负责调用 `lua_close` 来销毁构造函数中由 `luaL_newstate` 创建的 Lua 上下文。`IsValid` 函数为调用代码提供了一种简单的方法，用于判断 Lua 上下文是否在构造函数中正确初始化。

`LuaFunction` 类存储了一个对 `Lua` 类的引用，该类为其提供上下文。这个类同样禁止了复制和移动。构造函数接受一个提供功能的 `Lua` 对象的引用，以及一个包含要加载的 Lua 源文件名的字符串。构造函数使用 `m_Lua` 对象调用 `LoadFile` 方法，并传递 `m_Filename` 字段。`LoadFile` 方法调用 `luaL_loadfile`，该函数读取文件、编译 Lua 源代码，并使用编译后的代码将一个 Lua 函数对象推送到 Lua 栈的顶部。如果 `luaL_loadfile` 调用成功，则会调用 `lua_setglobal` 函数。这个函数从栈中获取顶部对象，并将其分配给一个具有指定名称的全局对象。在这种情况下，由 `luaL_loadfile` 创建的函数对象被分配给一个以源文件名命名的全局变量。

`main` 函数创建了一个 `LuaFunction` 对象，使用的文件名为 `LuaCode1.lua`。该文件的源代码如清单 13-25 所示。

```lua
print("Printing From Lua!")
```

清单 13-25
`LuaCode1.lua` 的代码

这段 Lua 代码会在控制台打印一条简单的消息。当 `main` 函数调用 `LuaFunction::Call` 方法时，就会发生这种情况。该方法使用 `Lua::GetGlobal` 函数将指定名称的全局对象移动到栈顶。在这种情况下，`m_Filename` 变量将 `LoadFile` 方法中创建的函数对象移动到栈上。然后，`Lua::PCall` 方法调用最靠近栈顶的函数。该程序生成的输出如图 13-2 所示。

![运行清单 13-24 和清单 13-25 中的代码生成的输出](img/326982_2_En_13_Fig2_HTML.jpg)

图 13-2

运行清单 13-24 和清单 13-25 中的代码生成的输出

清单 13-24 没有初始化任何供 Lua 脚本使用的数据。你可以通过创建表示 Lua 类型的类来处理这个问题。清单 13-26 创建了一个 `LuaTable` 类，用于在 C++ 中创建 Lua 表，然后 Lua 可以访问这些表。

```cpp
#include <iostream>
#include "lua.hpp"
#include <vector>

using namespace std;

class Lua
{
private:
    lua_State* m_pLuaState{ nullptr };

public:
    Lua()
    : m_pLuaState{ luaL_newstate() }
    {
        if (m_pLuaState)
        {
            luaL_openlibs(m_pLuaState);
        }
    }

    ~Lua()
    {
        lua_close(m_pLuaState);
    }

    Lua(const Lua& other) = delete;
    Lua& operator=(const Lua& other) = delete;
    Lua(Lua&& rvalue) = delete;
    Lua& operator=(Lua&& rvalue) = delete;

    bool IsValid() const
    {
        return m_pLuaState != nullptr;
    }

    int LoadFile(const string& filename)
    {
        int status{ luaL_loadfile(m_pLuaState, filename.c_str()) };
        if (status == 0)
        {
            lua_setglobal(m_pLuaState, filename.c_str());
            Pop(1);
        }
        return status;
    }

    int PCall()
    {
        return lua_pcall(m_pLuaState, 0, LUA_MULTRET, 0);
    }

    void NewTable(const string& name)
    {
        lua_newtable(m_pLuaState);
        lua_setglobal(m_pLuaState, name.c_str());
    }

    void GetGlobal(const string& name)
    {
        lua_getglobal(m_pLuaState, name.c_str());
    }

    void PushNumber(double number)
    {
        lua_pushnumber(m_pLuaState, number);
    }

    void SetTableValue(double index, double value)
    {
        PushNumber(index);
        PushNumber(value);
        lua_rawset(m_pLuaState, -3);
    }

    double GetNumber()
    {
        return lua_tonumber(m_pLuaState, -1);
    }

    void Pop(int number)
    {
        lua_pop(m_pLuaState, number);
    }
};

class LuaTable
{
private:
    Lua& m_Lua;
    string m_Name;

public:
    LuaTable(Lua& lua, const string& name)
    : m_Lua{ lua }
    , m_Name(name)
    {
        m_Lua.NewTable(m_Name);
    }

    void Set(const vector<double>& values)
    {
        Push();
        for (unsigned int i = 0; i < values.size(); ++i)
        {
            m_Lua.SetTableValue(i + 1, values[i]);
        }
        Pop();
    }

    void Push()
    {
        m_Lua.GetGlobal(m_Name);
    }

    void Pop()
    {
        m_Lua.Pop(1);
    }
};

class PrintTable : public LuaFunction
{
public:
    PrintTable(Lua& lua, const string& filename)
    : LuaFunction(lua, filename) {}

    double Call(LuaTable& table)
    {
        table.Push();
        LuaFunction::Call();
        double result{ m_Lua.GetNumber() };
        m_Lua.Pop(1);
        return result;
    }
};

int main(int argc, char* argv[])
{
    Lua lua;
    if (lua.IsValid())
    {
        bool loop = true;
        while (loop)
        {
            const string tableName("cTable");
            LuaTable table(lua, tableName);
            vector<double> values{ 1, 2, 3, 4, 5 };
            table.Set(values);

            const string filename{ "LuaCode.lua" };
            PrintTable printTableFunction(lua, filename);
            try
            {
                double result{ printTableFunction.Call(table) };
                cout << "Result from Lua: " << result << endl;
            }
            catch (...)
            {
                cout << "Error in Lua execution!" << endl;
            }

            cout << "Press Enter to reload script, type 'q' to quit: ";
            string input;
            getline(cin, input);
            if (input == "q" || input == "Q")
            {
                loop = false;
            }
        }
    }
    return 0;
}
```

清单 13-26
在 C++ 中创建 Lua 表

清单 13-26 添加了一个 `LuaTable` 类，以及 `Lua` 类中用于管理该表的相关方法。`lua_newtable` 函数创建一个新表并将其推送到栈上。然后，在 `LuaTable` 构造函数中，该元素被分配给一个具有指定名称的全局变量。使用 `Lua::SetTableValue` 方法将值添加到表中。该方法仅支持表的数字索引，其工作原理是将两个数字推送到栈上：要在表中分配的索引以及要分配给该索引的值。

`lua_rawset` 函数将一个值分配给表上的一个索引，该表存在于指定的索引处。栈上的第一个元素由 -1 引用，这将是值；此时栈上的第二个元素是索引；第三个元素是表，因此将值 -3 传递给 `lua_rawset` 函数。此调用会将索引和值都从栈中弹出，因此表再次位于位置 -1。

`LuaFunction` 类被继承到一个名为 `PrintTable` 的新类中。这个类提供了一个新的 `call` 方法，该方法知道如何检索从提供的 Lua 脚本返回的值。清单 13-27 中的 Lua 代码说明了为什么这是必要的。

```lua
local x = 0
for i = 1, #cTable do
    print(i, cTable[i])
    x = x + cTable[i]
end
return x
```

清单 13-27
`LuaCode2.lua` 源代码

这段代码循环遍历在 C++ 中设置的 `cTable` 表，并打印出这些值。它还计算表中所有值的总和，并使用栈将它们返回给调用代码。

C++ 的 `main` 函数创建了一个表，并使用 `vector` 为其分配了五个整数。`PrintTable` 类使用 `LuaCode2.lua` 文件创建了一个 C++ Lua 函数。调用此函数，并使用 `Lua::GetReturnValue` 函数从栈中检索返回的值。

在 `main` 中需要注意的重点是，能够重新加载 Lua 脚本并在运行时更新执行的代码。`main` 函数使用 `cin` 暂停。在等待期间，你可以修改 Lua 脚本，并在解除执行阻塞后看到更改的反映。图 13-3 显示了证明这种情况可以发生的输出。

![显示脚本可以在运行时更改的输出](img/326982_2_En_13_Fig3_HTML.jpg)

图 13-3

显示脚本可以在运行时更改的输出

此输出显示，更改 Lua 代码并重新加载函数会替换给定全局变量处的代码。我向脚本中添加了一行输出：你可以在图中看到打印出的“I changed this!”这一行。

## 配方 13-6：从 Lua 调用 C 函数

### 问题

你有一些高度复杂的代码，这些代码若能利用 C/C++ 代码的高性能将大有裨益，但你希望能够从 Lua 中调用这些函数。

### 解决方案

Lua 提供了 `lua_CFunction` 类型，让你可以创建能被 Lua 代码引用的 C 函数。

### 工作原理

Lua API 提供了一种 `lua_CFunction` 类型，它本质上定义了 C 函数可使用的签名，从而允许该函数被 Lua 调用。清单 13-28 展示了一个示例，该示例创建了一个函数，可以对 Lua 提供给它的所有参数进行求和。

```cpp
#include <iostream>
#include "lua.hpp"
#include <vector>

using namespace std;

namespace
{
    int Sum(lua_State *L)
    {
        unsigned int numArguments{ static_cast<unsigned int>(lua_gettop(L)) };
        lua_Number sum{ 0 };
        for (unsigned int i = 1; i <= numArguments; ++i)
        {
            sum += lua_tonumber(L, i);
        }
        lua_Number average{ sum / numArguments };
        lua_pushnumber(L, average);
        lua_pushnumber(L, sum);
        return 2;
    }
}

class Lua
{
private:
    lua_State* m_pLuaState{ nullptr };

public:
    Lua()
    : m_pLuaState{ luaL_newstate() }
    {
        if (m_pLuaState)
        {
            luaL_openlibs(m_pLuaState);
        }
    }

    ~Lua()
    {
        lua_close(m_pLuaState);
    }

    Lua(const Lua& other) = delete;
    Lua& operator=(const Lua& other) = delete;
    Lua(Lua&& rvalue) = delete;
    Lua& operator=(Lua&& rvalue) = delete;

    bool IsValid() const
    {
        return m_pLuaState != nullptr;
    }

    int LoadFile(const string& filename)
    {
        int status{ luaL_loadfile(m_pLuaState, filename.c_str()) };
        if (status == 0)
        {
            lua_setglobal(m_pLuaState, filename.c_str());
            Pop(1);
        }
        return status;
    }

    int PCall()
    {
        return lua_pcall(m_pLuaState, 0, LUA_MULTRET, 0);
    }

    void NewTable(const string& name)
    {
        lua_newtable(m_pLuaState);
        lua_setglobal(m_pLuaState, name.c_str());
    }

    void GetGlobal(const string& name)
    {
        lua_getglobal(m_pLuaState, name.c_str());
    }

    void PushNumber(double number)
    {
        lua_pushnumber(m_pLuaState, number);
    }

    void SetTableValue(double index, double value)
    {
        PushNumber(index);
        PushNumber(value);
        lua_rawset(m_pLuaState, -3);
    }

    void CreateCFunction(const string& name, lua_CFunction func)
    {
        lua_pushcfunction(m_pLuaState, func);
        lua_setglobal(m_pLuaState, name.c_str());
    }

    void Pop(int number)
    {
        lua_pop(m_pLuaState, number);
    }

    double GetReturnValue()
    {
        double result{ lua_tonumber(m_pLuaState, -1) };
        Pop(1);
        return result;
    }
};

class LuaTable
{
private:
    Lua& m_Lua;
    string m_Name;

public:
    LuaTable(Lua& lua, const string& name)
    : m_Lua{ lua }
    , m_Name(name)
    {
        m_Lua.NewTable(m_Name);
    }

    void Set(const vector<double>& values)
    {
        Push();
        for (unsigned int i = 0; i < values.size(); ++i)
        {
            m_Lua.SetTableValue(i + 1, values[i]);
        }
        Pop();
    }

    void Push()
    {
        m_Lua.GetGlobal(m_Name);
    }

    void Pop()
    {
        m_Lua.Pop(1);
    }
};

class PrintTable : public LuaFunction
{
public:
    PrintTable(Lua& lua, const string& filename)
    : LuaFunction(lua, filename) {}

    double Call(LuaTable& table)
    {
        table.Push();
        LuaFunction::Call();
        double result{ m_Lua.GetNumber() };
        m_Lua.Pop(1);
        return result;
    }
};

int main(int argc, char* argv[])
{
    Lua lua;
    if (lua.IsValid())
    {
        lua.CreateCFunction("Sum", Sum);

        const string tableName("cTable");
        LuaTable table(lua, tableName);
        vector<double> values{ 1, 2, 3, 4, 5 };
        table.Set(values);

        const string filename{ "LuaCode3.lua" };
        PrintTable printTableFunction(lua, filename);
        try
        {
            double result{ printTableFunction.Call(table) };
            cout << "Result from Lua: " << result << endl;
        }
        catch (...)
        {
            cout << "Error in Lua execution!" << endl;
        }

        cout << "Press Enter to continue: ";
        string input;
        getline(cin, input);
    }
    return 0;
}
```

清单 13-28
从 Lua 调用 C 函数

清单 13-28 中的 `Sum` 函数展示了 C 函数如何与 Lua 进行交互。其签名很简单：一个可从 Lua 调用的 C 函数返回一个整数，并接收一个指向 `lua_State` 对象的指针作为参数。当 Lua 调用一个 C 函数时，它会将传入的参数数量压入 Lua 栈的顶部。被调用的函数读取这个值，然后可以循环并从栈中取出相应数量的元素。接着，C 函数将适当数量的结果压入栈中，并返回调用代码需要从栈中弹出的元素数量。

`Lua::CreateCFunction` 方法使用 `lua_pushcfunction` 方法将一个 `lua_CFunction` 对象压入栈中，然后使用 `lua_setglobal` 将其分配给全局上下文中的一个命名对象。`main` 函数简单地调用 `CreateCFunction`，并提供要在 Lua 中使用的名称以及要使用的函数指针。调用此函数的 Lua 代码如清单 13-29 所示。

```lua
local x = 0
for i = 1, #cTable do
    print(i, cTable[i])
    x = x + cTable[i]
end
local average, sum = Sum(cTable[1], cTable[2], cTable[3])
print("Average: " .. average)
print("Sum: " .. sum)
return sum
```

清单 13-29
调用 C 函数的 Lua 代码

这段 Lua 代码展示了对 `Sum` 的调用，并获取了 `average` 和 `sum` 值。

## 配方 13-7：创建异步 Lua 函数

### 问题

你有一个长时间运行的 Lua 操作，希望防止它阻塞程序的执行。

### 解决方案

Lua 允许你创建*协程*。这些协程可以被挂起，以便让程序继续执行，并允许创建行为良好、长时间运行的 Lua 任务。每个协程都拥有自己独特的 Lua 上下文。

# 工作原理

Lua 编程语言允许创建协程。协程与普通函数的不同之处在于，它们可以从 Lua 中调用 `coroutine.yield` 函数来通知状态机其执行已被挂起。C API 提供了一个 `resume` 函数，你可以在一段时间后调用它来唤醒协程，以便让线程检查它等待的情况是否已经发生。这可能是因为你想等待动画完成，或者 Lua 脚本正在等待从 I/O 进程（例如从文件读取或访问服务器上的数据）获取信息。

你可以使用 `lua_newthread` 函数创建一个 Lua 协程。尽管名称如此，Lua 协程是在调用 `lua_resume` 的线程中执行的。`lua_resume` 调用接收一个指向 `lua_State` 对象的指针，该对象包含协程的栈。在栈上执行的代码是在调用 `lua_resume` 时最接近栈顶的 Lua 函数对象。清单 13-30 展示了设置 Lua 线程并执行其代码所需的 C++ 代码。

```cpp
#include 
#include 
using namespace std;
class Lua
{
private:
lua_State* m_pLuaState{ nullptr };
bool m_IsThread{ false };
public:
Lua()
: m_pLuaState{ luaL_newstate() }
{
if (m_pLuaState)
{
luaL_openlibs(m_pLuaState);
}
}
Lua(lua_State* pLuaState)
: m_pLuaState{ pLuaState }
{
if (m_pLuaState)
{
luaL_openlibs(m_pLuaState);
}
}
~Lua()
{
if (!m_IsThread && m_pLuaState)
{
lua_close(m_pLuaState);
}
}
Lua(const Lua& other) = delete;
Lua& operator=(const Lua& other) = delete;
Lua(Lua&& rvalue)
: m_pLuaState( rvalue.m_pLuaState )
, m_IsThread( rvalue.m_IsThread )
{
rvalue.m_pLuaState = nullptr;
}
Lua& operator=(Lua&& rvalue)
{
if (this != &rvalue)
{
m_pLuaState = rvalue.m_pLuaState;
m_IsThread = rvalue.m_IsThread;
rvalue.m_pLuaState = nullptr;
}
}
bool IsValid() const
{
return m_pLuaState != nullptr;
}
int LoadFile(const string& filename)
{
int status{ luaL_loadfile(m_pLuaState, filename.c_str()) };
if (status == 0)
{
lua_setglobal(m_pLuaState, filename.c_str());
}
return status;
}
void GetGlobal(const string& name)
{
lua_getglobal(m_pLuaState, name.c_str());
}
Lua CreateThread()
{
Lua threadContext(lua_newthread(m_pLuaState));
threadContext.m_IsThread = true;
return move(threadContext);
}
int ResumeThread()
{
return lua_resume(m_pLuaState, m_pLuaState, 0);
}
};
class LuaFunction
{
private:
Lua& m_Lua;
string m_Filename;
public:
LuaFunction(Lua& lua, const string& filename)
: m_Lua{ lua }
, m_Filename(filename)
{
int status{ m_Lua.LoadFile(m_Filename) };
}
void Push()
{
m_Lua.GetGlobal(m_Filename);
}
};
class LuaThread
{
private:
Lua m_Lua;
LuaFunction m_LuaFunction;
int m_Status{ -1 };
public:
LuaThread(Lua&& lua, const string& functionFilename)
: m_Lua(move(lua))
, m_LuaFunction(m_Lua, functionFilename)
{
}
~LuaThread() = default;
LuaThread(const LuaThread& other) = delete;
LuaThread& operator=(const LuaThread& other) = delete;
LuaThread(LuaThread&& rvalue) = delete;
LuaThread& operator=(LuaThread&& rvalue) = delete;
void Resume()
{
if (!IsFinished())
{
if (m_Status == -1)
{
m_LuaFunction.Push();
}
m_Status = m_Lua.ResumeThread();
}
}
bool IsFinished() const
{
return m_Status == LUA_OK;
}
};
int main(int argc, char* argv[])
{
Lua lua;
if (lua.IsValid())
{
const string functionName("LuaCode4.lua");
LuaThread myThread(lua.CreateThread(), functionName);
while (!myThread.IsFinished())
{
myThread.Resume();
cout << "myThread yielded or finished!" << endl;
}
cout << "myThread finished!" << endl;
}
return 0;
}
清单 13-30
创建 Lua 协程
```

## 清单 13-30 创建 Lua 协程

清单 13-30 中的 `Lua` 类包含一个指向 `lua_State` 对象的指针，以及一个用于指示是否已创建特定对象来处理 Lua 线程的 `bool` 变量。这是必要的，以确保只有一个 `Lua` 对象负责在其析构函数中调用 `lua_close`。你可以看到，在 `~Lua` 方法中会检查这个 `bool` 值。

`m_IsThread` 变量在 `Lua::CreateThread` 方法中被设置为 `true`。该方法调用 `lua_newthread` 函数，并将新的 `lua_State` 指针传递给一个新构造的 `Lua` 对象。随后，该对象的 `m_IsThread` 变量被设置为 `true`，并从函数返回。`Lua` 对象通过移动语义返回。这确保了在任何时候都不会存在单个 `Lua` 对象的副本，并且这一点通过拷贝构造函数和拷贝赋值运算符中指定的 `delete` 关键字来强制执行。只有移动构造函数和移动赋值运算符被定义。

`Lua::Resume` 方法也在清单 13-30 中展示。该方法负责启动或恢复 Lua 协程的执行。

`LuaThread` 类负责管理 Lua 协程。构造函数接受一个 `Lua` 对象的 `rvalue` 引用和一个包含要加载文件名称的 `string`。该类包含用于存储 `Lua` 对象和 `LuaFunction` 对象的字段，后者将用于将函数 `Push` 到协程的栈上。

`m_Status` 字段用于确定协程何时完成执行。它被初始化为-1，因为 Lua 不使用该值来表示状态。当协程执行完成时，`lua_resume` 返回 `LUA_OK` 值；当协程挂起时，返回 `LUA_YIELD` 值。`LuaThread::Resume` 函数首先检查状态是否已设置为 `LUA_OK`；如果是，则不执行任何操作。如果 `m_Status` 变量包含-1，则将 `m_LuaFunction` 对象压入栈中。`m_Status` 变量会更新为 `Lua::ResumeThread` 返回的值。

`main` 函数通过创建一个 `LuaThread` 对象，并在一个 `while` 循环中调用 `LuaThread::Resume` 来使用所有这些功能，该循环一直执行，直到 `myThread` 对象上的 `IsFinished` 返回 `true`。`LuaCode4.lua` 文件包含清单 13-31 中的 Lua 代码，该代码在一个循环中包含多个挂起点。

```lua
for i=1, 10, 1 do
print("Going for yield " .. i .. "!")
coroutine.yield()
end
清单 13-31
LuaCode4.lua 源码
```

## 清单 13-31 LuaCode4.lua 源码

这是一个如何在 Lua 代码中使用 `coroutine.yield` 函数的简单示例。当这个 Lua 函数在运行的 Lua 脚本中执行时，C 函数 `lua_resume` 会返回 `LUA_YIELD`。图 13-4 展示了运行包含清单 13-30 中 C++ 代码和清单 13-31 中 Lua 代码的组合程序的结果。

![../images/326982_2_En_13_Chapter/326982_2_En_13_Fig4_HTML.jpg](img/326982_2_En_13_Fig4_HTML.jpg)

图 13-4
执行清单 13-30 与清单 13-31 组合程序所生成的输出