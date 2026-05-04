# 16. 类（续）

更多让你的类工作良好、运行顺畅的技巧。



## 用于提升效率的 `inline` 函数

回顾第 8 章和第 15 章中关于函数调用过程的示意图。它们展示了计算机的实际操作：创建一个新的函数副本，即“活动记录”，其中包含函数实例所需的一切，尤其是局部变量；将参数复制到函数可访问的内存区域；存储关于调用函数所需的信息（CPU 寄存器的状态——如果你不了解这是什么，不必担心）；最后，将控制权转移给新函数。

函数执行完毕后，会逆向执行上述过程：销毁包含变量的函数副本，并恢复原函数的状态。

如果频繁调用函数，这对编译器来说是一项繁重的工作。那么我们该怎么办？停止使用函数吗？

解决方案是使用 **inline** 函数。内联函数在*编写*时与普通函数无异，对程序员而言其行为也如同函数，编译时看似也以函数形式编译，但编译器会暗中执行一项操作：它用一段执行相同功能的代码替换函数调用。以下是使函数内联的一种方法：只需在其前面加上 `inline`。

```
inline
void Date::print (std::ostream& out) const
{
out << days_ << '-' << months_ << '-' << years_;
}
```

当你编写以下代码时：

```
d.print (cout);
```

编译器会将其视为你写了：

```
cout << d.days_ << '-' << d.months_ << '-' << d.years_;
//但这些私有成员被访问并无问题
```

从而节省了函数调用的开销。

如果函数足够大，与函数本身执行所花费的时间相比，调用开销并不显著。但 `inline` 会引入新的开销：将一个大函数内联展开多次会占用大量内存。以下是如何判断是否应将函数设为内联的方法。

### `inline` 的黄金法则

一个函数应设为内联，如果它：

*   适合写在一行内
*   不包含循环（for、while 或 do-while）

`inline` 实际上是对编译器的*建议*，而非命令。如果编译器认为函数不应内联，它会否决你的决定。对此我毫无异议：在这种情况下，编译器最清楚。

以下是快速简便地将*成员*函数设为内联的方法：将整个函数定义放在类定义内部。

```
class Date
{
...
void print (ostream& out) const
//内联，因为它位于类定义内部
{
out << days_ << '-' << months_ << '-' << years_;
}
...
};
```

## 访问函数

有时我们希望外部代码能够*查看*我们的数据成员，但不能修改它们。这就像时钟一样：你必须通过适当的控件（成员函数）来设置时间，但可以随时*查看*时间。

实现方式如下：

```
class Date
{
public:
...
//访问函数
int days      () const { return days_;   }
int months    () const { return months_; }
int years     () const { return years_;  }
};
```

调用它们的方式与 `print` 相同：使用 `.`：

```
cout << "距离我上次吃油炸面包已经过去 " << myDate.days ()
<< " 天了！\n";
```

在不修改数据成员时，*即使在成员函数内部*，使用访问函数也是一个好习惯。假设我决定弃用 `days_`、`months_` 和 `years_`，只保留一个数据成员 `totalDays_`，成员函数可以根据需要从中计算出天数、月数和年数。那么，引用 `days_` 的函数将需要重写！但如果它引用的是 `days()`，则无需重写，因为该函数仍然存在。

这就是为什么我们在数据成员名称后使用下划线：`days_` 等。这也是为什么我在编写第一个构造函数时，使用 `theDays`、`theMonths` 等奇怪的名称作为参数。如果我这样做：

```
class Date
{
public:
Date(int days, int months, int years) :
days(days),months(months),years(years)
{
}
int days() const { return days; }
....
private:
int days, months, years;
};
```

那么会有太多名为 `days` 的东西，我永远无法理清！^(⁵⁰) 编译器也无法做到。这些名称必须有所区分。

## 分离编译与包含文件

现在我们的程序已经足够长，应该将它们拆分成多个文件。以下是一些良好的通用规则：

*   每个类应有自己的文件。
*   每组功能明确相关的函数应共享一个文件。例如，如果你编写正弦、余弦、正切等三角函数，可以将它们放在一起。
*   `main` 函数应有自己的文件，可能与其调用的、对其他程序无用的函数共享。例如，如果你在编写一个扑克程序，与叫牌相关的函数可能放在 `main` 所在的文件中（因为只有扑克程序会进行扑克风格的叫牌），但与洗牌和发牌相关的函数则应放在其他地方（因为许多游戏都涉及牌组）。

然而，要让这一切正常工作，存在一个问题。这个新文件需要知道某些信息（例如类定义！）——`main` 函数也需要。这些信息需要共享。

幸运的是，我们已经知道如何实现：使用包含文件。

### 分离编译的过程

假设你创建了以下文件：`myclass.h`（“h”代表“头文件”），包含类定义；`myclass.cpp`，包含成员函数；以及 `main.cpp`，包含主程序。（我将 `.h` 和 `.cpp` 文件命名为与类名相同的小写形式。命名约定各不相同；请保持一致性。）你通过以下方式包含它：

```
#include "myclass.h" //；并让文件以 .h 结尾
```

以下是编译器构建程序所经历的阶段。

首先，它**编译**你创建的 C++ 源文件（图 16-1）。当遇到 `#include` 指令时，它会停止读取源文件，读取你包含的 `.h` 文件，然后返回源文件继续读取。

编译器为每个源文件生成一个机器语言的“目标”文件。

![../images/477913_1_En_16_Chapter/477913_1_En_16_Fig1_HTML.png](img/477913_1_En_16_Fig1_HTML.png)

图 16-1

构建程序的编译阶段

如果没有错误，编译器准备进行**链接**（图 16-2）。目标文件知道如何执行各自的功能，但它们不知道如何找到函数引用——无论是来自其他目标文件还是系统库。链接阶段通过解析这些引用将文件“链接”在一起，并生成一个可执行文件。如果你使用 Visual Studio，可执行文件将以 `.exe` 结尾；Unix 和 MinGW 则较为灵活。

![../images/477913_1_En_16_Chapter/477913_1_En_16_Fig2_HTML.png](img/477913_1_En_16_Fig2_HTML.png)

图 16-2

构建程序的链接阶段

了解这一过程，我们就能精确理解哪些内容应该或不应该放入包含文件中。



### 编写你的 .h 文件

以下是头文件（目前）应包含的内容：

*   类型，包括类定义和枚举类型
*   函数原型和内联函数

以下是头文件不应包含的内容：

*   函数
*   `const` 或变量声明

原因如下：如果你在头文件中放置了一个函数（或声明），它会被包含到不同的 `.cpp` 文件中。当你编译这些文件时，就会得到同一函数的多个副本。如果发生这种情况，当你调用该函数时，编译器将不知道使用哪个副本，而且它不够智能，无法识别它们是相同的。你会收到一个错误，提示存在重复定义。

#### 确保 .h 文件只被包含一次

假设 `time.h`（来自之前的练习；它定义了类 `Time`）被一个新的类 `Stopwatch`（示例 16-1）所需要。

```
//stopwatch.h: 定义类 Stopwatch
//  -- 摘自《C++ 懒人编程法》
#include "time.h"
class Stopwatch
{
private:
Time start_, stop_;
};
示例 16-1
stopwatch.h
```

我们需要 `#include "time.h"`，以便编译器能够声明 `start_` 和 `stop_`。

然后我们来到 `main.cpp`：

```
//使用 Stopwatch 和 Time 的程序
//            -- 摘自《C++ 懒人编程法》
#include "time.h"
#include "stopwatch.h"
int main (int argc, char** argv)
{
Time duration;
Stopwatch myStopwatch;
...
}
```

当编译 `main.cpp` 时：

首先，编译器包含 `time.h`，它定义了类 `Time`。

然后它包含 `stopwatch.h`。`stopwatch.h` 做的第一件事就是 `#include "time.h"`，这*再次*定义了类 `Time`。编译器会报错：类 `Time` 重复定义！

解决方案是告诉编译器，如果某个 `.h` 文件尚未被读取，才去读取它。有一个常用的技巧：我们在 `.h` 文件中定义某个东西；然后在整个文件周围加上一些代码，表示仅当从未听说过这个定义时才读取该文件（示例 16-2）。

```
//Time.h: 定义类 Time
//  -- 摘自《C++ 懒人编程法》
#ifndef TIME_H //"如果未定义 TIME_H..."
#define TIME_H
class Time
{
...
};
#endif //TIME_H
示例 16-2
time.h
```

第一次处理时，编译器从未听说过 `TIME_H`，因此它会读取该 `.h` 文件。这定义了类 `Time`，同时也定义了 `TIME_H`。

下次处理时，编译器已经听说过 `TIME_H`，因此它会跳转到 `#endif`。类 `Time` 不会被重新定义。任务完成。

#### 避免在头文件中使用 **using namespace std;**

`using namespace std;` 不应出现在你的头文件中。如果有人包含了你的文件，但又不想要 `std` 命名空间呢？或者想定义自己版本的某个 `std` 函数呢？因此，为了避免使用 `using` 声明，请对 C++ 标准库中的内容（特别是 `cin` 和 `cout`）加上 `std::` 前缀，例如 `std::cin >> x;`。

#### 头文件中的常量

那么常量声明呢？它们是声明，因此不能放在 `.h` 文件中。

如果常量是整数或字符，则没有问题：使用 `enum`。

```
enum { DAYS_PER_WEEK = 7};
```

如果不是，你可以在 `.h` 文件中放置对该常量的引用，但将常量本身放在 `.cpp` 文件中。我们可以在 `.h` 文件中这样引用：

```
extern const char GREETING [];
```

并在相应的源文件中声明常量本身：

```
const char GREETING[] = "欢迎来到 NerdFest 1.0！\n";
```

声明前的 **extern** 关键字告诉编译器：“此变量将在别处声明——你会在链接时找到它的位置。”

### 备份多文件项目

在 Unix 中，要备份目录 `myproject`，请输入以下命令：

```
cp -R myproject myprojectBackup1
```

在 Windows 中，复制并粘贴整个文件夹，忽略任何无法复制的内容。

### 防错指南

**循环包含**会导致奇怪的错误。让我们修改 `time.h`，使其需要 `Stopwatch`。

```
#include "stopwatch.h"
class Time
{
void doSomethingWithStopwatch (const Stopwatch&);
};
```

假设 `main.cpp` 包含了 `stopwatch.h`。这应该会定义 `STOPWATCH_H`，然后包含 `time.h`。`time.h` 做的第一件事就是再次包含 `stopwatch.h`。

由于你已经定义了 `STOPWATCH_H`，它不会再次进入该文件。它返回到 `time.h`，发现了对 `Stopwatch` 的引用，并产生了一个错误，因为我们从未到达 `Stopwatch` 的定义！

一个头文件可以包含另一个头文件——但它们不能*互相包含*。

一些修复方法：

你可以重新考虑该函数是否应该属于 `Time`。`Time` 真的应该依赖于 `Stopwatch` 吗？不应该是反过来吗？（对于这段代码来说，这是最佳答案。）

如果这不起作用……你可以在 `Time` 中引用 `Stopwatch`，而无需知道它是什么，只要代码不需要细节即可。告诉 `time.h` 仅 `Stopwatch` 是一个类：

```
class Stopwatch;
class Time
{
void doSomethingWithStopwatch (const Stopwatch&);
};
```

问题解决了。

下一个问题：如果你有很多文件，并且不记得把某个函数放在哪里了怎么办？

*   **Visual Studio。** 右键单击函数名。“转到声明”将带你到原型；“转到定义”将带你到函数本身（如果可用）。

*   **Unix。** 虽然有软件包可以帮助解决这个问题（例如 emacs 的 ggtags），但不能保证你的系统上有它们。以下命令是一种快速但粗糙^(⁵¹)的方法来查找函数及其所有引用：`grep` `functionIWant ∗`。

*   **MinGW。** 我使用 Windows Grep（在网上搜索）来搜索函数名。

## Microsoft Visual Studio 中的多文件项目

**添加新文件。** 转到“项目”菜单并选择“添加新项”。

**生成项目。** “生成” ➤ “生成”会重新编译自上次生成以来发生更改的任何文件并链接项目。“重新生成”会重新编译所有文件。

或者直接运行它；它会先“生成”，然后像以前一样运行。

### 额外内容

既然你有了多个源文件，你可能想要一种更简单的方法来清理 Visual Studio 创建的额外文件。

在你的项目文件夹中，使用记事本或其他编辑器创建一个文件 `clean.txt`。以下是其内容：

`REM 删除你不想要的文件夹——以下是我选择的`

`for /r . %%d in (Debug,.vs) do @if exist "%%d" rd /s/q "%%d"`

`REM 删除其他文件——以下是我选择的。`

`REM /s 表示“也包含子文件夹”`

`del /s *.ncb      REM 早期版本（2010 年之前）使用`

`del /s *.sdf      REM 早期版本（2010-2015）使用`

保存你的文本文件，并将其名称从 `clean.txt` 更改为 `clean.bat`。（看不到 `.txt`？取消选中“隐藏已知文件类型的扩展名”——参见第 1 章的相关内容。）在图 16-3 所示的警告对话框上单击“是”。

![../images/477913_1_En_16_Chapter/477913_1_En_16_Fig3_HTML.jpg](img/477913_1_En_16_Fig3_HTML.jpg)

图 16-3

Microsoft Windows 关于更改文件扩展名的警告

……然后得到你的新 `clean.bat` 文件。

每当你想要删除这些额外文件时，可以双击这个“批处理”文件（即命令文件）。请注意：`del` 会永久删除文件。

## g++ 中的多文件项目

### 命令行：更多输入，更少思考

你可以使用以下命令构建程序：

```
g++ -g -o myprogram myprogram.cpp myclass.cpp
```

你可以将编译和链接阶段分开：

```
g++ -g -c myprogram.cpp            //-c 表示“仅编译——不链接”
g++ -g -c myclass.cpp
g++ -g -o myprogram myprogram.o myclass.o        //现在链接
```

### Makefile：更多思考，更少输入

Makefile 会跟踪项目中哪些文件发生了更改。当你执行 `make` 时，它只会重新构建需要重新构建的部分。这可以缩短编译时间。输入 `make` 也比输入 `g++ -g -o myprogram file1.cpp file2.cpp...` 更友好。

Makefile 远非易事，但对于大型项目或使用大量库的项目（正如我们之前所做的那样）来说，它们是必不可少的。



#### 简易版本

```
#这是一个基础的 Makefile，通过两个源文件生成一个程序
myprogram:  myclass.o main.o
g++ -g -o myprogram myclass.o main.o
main.o:     main.cpp myclass.h
g++ -g -c main.cpp
myclass.o:  myclass.cpp myclass.h
g++ -g -c myclass.cpp
clean:
rm -f myprogram
rm -f ∗.o
示例 16-3
一个简易的 Makefile
```

示例 16-3 中的第一行是注释，因为它以 `#` 开头。

为了简化，我将打乱顺序进行说明。这一行

```
main.o:            main.cpp myclass.h
```

表示要编译 main 的 `.o`（目标）文件，你需要 `main.cpp` 和 `myclass.h`。如果其中任何一个文件发生变化，`make` 将重新构建 `main.o`。（`make` 根据文件的修改时间来检测变化。）

下一行 `g++ -g -c main.cpp` 是编译它的命令。如果编译失败，`make` 会停止，以便你修正错误。

`myclass.o` 的几行代码同理。

回到顶部：

```
myprogram:  myclass.o main.o myclass.h
g++ -g -o myprogram myclass.o main.o
```

这行代码表明 `myprogram` 依赖于 `myclass.o`、`main.o` 和 `myclass.h`，并说明了如何创建它。由于这是 Makefile 中的第一个目标，当你输入 `make` 时，计算机会尝试构建它。

`clean` 是一个便捷功能：如果你执行 `make clean`，它将删除 `myprogram` 和所有 `.o` 文件。`-f` 选项的作用是，即使没有这些文件也不会报错，因为那并不是问题。

#### 改进版本

前面的 Makefile 工作量太大：我们必须指定每个 `.cpp` 文件以及它依赖的 `.h` 文件。现在我们将创建一个 Makefile（示例 16-4），它应该适用于你在本书后续内容及其他地方遇到的大多数项目。

```
# 用于包含多个 .cpp 文件的程序的 Makefile
PROG        = myprogram              #我正在构建什么程序？
SRCS        = $(wildcard *.cpp)      #我有哪些 .cpp 文件？
OBJS        = ${SRCS:.cpp=.o}        #我要构建哪些 .o 文件？
$(PROG):      $(OBJS)                # 构建程序
g++ -o $@ -g $^
%.o:          %.cpp                  # 生成 .o 文件
g++ -g -o $@ -c $<
clean:                               # 清理文件
rm -f $(PROG)
rm -f ∗.o
示例 16-4
适用于任何包含 .cpp 源文件项目的 Makefile——首次尝试
```

首先我们定义一些变量。之后，我们看到我们的程序依赖于目标文件（和之前一样）。注意，变量需要用 `$()` 括起来。

`$@` 表示“`:` 左边的内容是什么？”，而 `$^` 表示“`:` 右边所有内容是什么？”

生成 `.o` 文件的部分会为每个 `.cpp` 文件生成一个对应的 `.o` 文件。`$<` 表示“`:` 右边的*第一个*内容是什么？”

（如果你想全面了解如何使用这些看起来奇怪的构造，那么，互联网是你的好帮手。如果你只是想找到能用的方法……互联网依然是你的好帮手。我就是这么做的：查阅教程，看看什么能解决我的问题。）

要查看这些变量如何转换为实际命令，可以输入 `make`——它会在执行命令时打印出这些命令。

这个 Makefile 仍然有一个大问题（除了看起来像是用埃及象形文字写的之外）。它没有引用任何 `.h` 文件。如果你修改了一个 `.h` 文件，`make` 不会知道需要基于此重新编译——但它本应该这样做。

因此，我们在 Makefile 的末尾添加一条神奇的咒语：

```
%.dep:       %.cpp                   # 生成 .dep 文件
g++ -MM -MT "$∗.o $@" $ $@
ifneq ($(MAKECMDGOALS),clean)         # 如果不是在清理...
-include $(DEPS)                      #  引入 .dep 文件
endif
```

第一部分说明：对于我们拥有的每个 `.cpp` 文件，我们需要一个 `.dep` 文件，其中包含依赖关系信息。`g++ -MM` 这一行用于生成它。`main.dep` 文件可能看起来像 `main.o main.dep: main.cpp myclass.h`，意思是“每当 `main.cpp` 或 `myclass.h` 发生变化时，重新生成 `main.o` 和 `main.dep`。”`-MT "$∗.o $@"` 选项指定了 `:` 左边的内容。

我们把 `main.dep` 放在那里的原因是，如果 `main.cpp` 或 `myclass.h` 中的任何内容发生变化（例如，我们添加了另一个 `#include`），`main.dep` 也会随之更新。

`include $(DEPS)` 表示将这些规则包含到 Makefile 中。开头的 `-` 表示如果出现错误（比如文件不存在，就像你在 `clean` 之后第一次运行 `make` 时会发生的情况）不要报错。而 `ifneq...` 部分表示，如果你正要 `clean` 掉 `.dep` 文件，那就不要费心去处理它们了。

是的，这很复杂，但这就是规则。

示例 16-5 是我们的最终结果。除非你更改可执行文件的名称，否则它应该可以直接用于新项目而无需修改。

```
# 用于包含多个 .cpp 文件的程序的 Makefile
PROG         = myprogram              #我正在构建什么程序？
SRCS         = $(wildcard *.cpp)      #我有哪些 .cpp 文件？
OBJS         = ${SRCS:.cpp=.o}        #我要构建哪些 .o 文件？
DEPS         = $(OBJS:.o=.dep)        #我要生成哪些 .dep 文件？
##########################################################
all: $(PROG)
$(PROG):    $(OBJS)                  # 构建程序
g++ -o $@ -g $^
clean:                               # 清理文件
rm -f $(PROG)
rm -f *.o
rm -f *.dep
%.o:        %.cpp                    # 生成 .o 文件
g++ -g -o $@ -c $ $@
ifneq ($(MAKECMDGOALS),clean)         # 如果不是在清理...
-include $(DEPS)                      #  引入 .dep 文件
endif
示例 16-5
一个完整的 Makefile。复制到你拥有项目的任何文件夹中，然后输入 make 运行
```

### 防错指南

*   **Makefile:16: ** 缺少分隔符。停止。**

    这不是玩笑：原因是在指定的行上，你使用了空格而不是制表符进行缩进。解决方案：哼一声，翻个白眼，随便怎样，然后使用制表符。



## 最终版 **Date** 程序

示例 16-6 至 16-8 展示了 `Date` 的完整程序。`main` 是一个用于测试该类的驱动程序。

```
//一个用于测试 Date 类的“驱动”程序
//  -- 摘自《C++ for Lazy Programmers》
#include 
#include "date.h"
using namespace std;
int main ()
{
Date t (5,11,1955); //测试三参数构造函数
//...并打印
cout << "此处应打印 5-11-1995:\t";
t.print (cout);
cout << endl;
//测试访问函数
if (t.days () != 5 || t.months () != 11 || t.years () != 1955)
{
cout << "Date t 应为 5-11-1955，但实际为 ";
t.print ();
cout << endl;
}
Date u = t;         //...测试拷贝构造函数
if (u.days () != 5 || u.months () != 11 || u.years () != 1955)
{
cout << "Date u 应为 5-11-1955，但实际为 ";
u.print ();
cout << endl;
}
const Date DEFAULT; //...测试默认构造函数
//使用 const 对象来测试 const 函数
if (DEFAULT.days () != 1 || DEFAULT.months () != 1 ||
DEFAULT.years () != 1)
{
cout << "Date v 应为 1-1-1，但实际为 ";
DEFAULT.print ();
cout << endl;
}
//...测试总天数
enum {DAYS_FOR_JAN1_5AD = 1462}; //此数值由我自行计算得出
//  使用计算器
Date Jan1_5AD(1, 1, 5);
if (Jan1_5AD.totalDays() != DAYS_FOR_JAN1_5AD)
cout << "Date Jan1_5AD 应有 1462 天，但实际为 "
<< DAYS_FOR_JAN1_5AD << endl;
//测试规范化
const Date JAN1_2000 (32, 12, 1999);
if (JAN1_2000.days () != 1 || JAN1_2000.months() != 1 ||
JAN1_2000.years() != 2000)
{
cout << "Date JAN1_2000 应为 1-1-2000，但实际为 ";
JAN1_2000.print ();
cout << endl;
}
cout << "如果未报告任何错误，"
<< " 则表明 Date 类工作正常！\n";
return 0;
}
示例 16-8
Date 类的驱动程序
```

```
//class Date -- 函数实现
//  -- 摘自《C++ for Lazy Programmers》
#include "date.h"
bool isLeapYear (int year)
{
...
}
int daysPerYear (int year)
{
...
}
int daysPerMonth (int month, int year)
{
...
}
void Date::normalize ()
{
...
}
int Date::totalDays () const
{
...
}
示例 16-7
date.cpp，为简洁起见已做删减。函数体位于本书的源代码中
```

```
//class Date
//       -- 摘自《C++ for Lazy Programmers》
#ifndef DATE_H
#define DATE_H
#include 
enum Month { JANUARY=1, FEBRUARY, MARCH, APRIL, MAY, JUNE,
JULY, AUGUST, SEPTEMBER, OCTOBER, DECEMBER};
bool isLeapYear   (int year);
int  daysPerYear  (int year);
int  daysPerMonth (int month, int year);//必须指定年份，
//以防月份是 FEBRUARY 且处于闰年
class Date
{
public:
Date(int theDays=1, int theMonths=1, int theYears=1) :
days_(theDays), months_(theMonths), years_(theYears)
{
normalize();
}
//由于其默认参数，此三参数构造函数
//也充当转换构造函数
//（当您为其提供一个长整型时）
//以及默认构造函数（当您不提供任何参数时）
//选择默认值使得默认日期为公元 1 年 1 月 1 日
Date(const Date& otherDate) : //拷贝构造函数
days_(otherDate.days_),
months_(otherDate.months_),
years_(otherDate.years_)
{
}
//访问函数
int days        () const { return days_;   }
int months      () const { return months_; }
int years       () const { return years_;  }
int totalDays() const; //转换为自公元前 1 年 12 月 31 日以来的总天数
void print (std::ostream& out = std::cout) const
{
out << days_ << '-' << months_ << '-' << years_;
}
private:
int days_;
int months_;
int years_;
void normalize  ();
};
#endif //DATE_H
示例 16-6
date.h
```

输出结果为：

```
This should print 5-11-1995:      5-11-1955
If no errors were reported, looks like class Date works!
```

请注意我如何尝试使驱动程序对用户友好：如果一切正常，它只输出尽可能少的信息。这样在测试时，需要浏览的输出内容就更少。

### 练习

在这些练习中，请使用分离编译；为你的类提供合适的构造函数，在有用的情况下使用默认参数，并提供访问函数；尽可能使用内联函数。

如果发现 `.cpp` 文件中最终没有任何内容（这种情况可能发生），则无需编写该文件。

1.  更新 `Time` 类，以使用本章涵盖的内容。

    添加一个常量 `Time MIDNIGHT`，并使用 `extern` 使其在 `main.cpp` 中可用。

2.  为 `Time` 添加 `sum` 和 `difference` 函数，这两个函数返回当前 `Time` 对象与另一个 `Time` 对象的和/差。其返回值也是一个 `Time` 对象。

3.  你希望墓碑上刻什么？创建一个 `Tombstone` 类，其中包含出生日期、死亡日期、姓名和墓志铭。除了成员函数 `print` 之外，再给它一个 `lifespan` 函数，该函数以 `Date` 类型返回此人的寿命时长。

4.  创建一个 `Track` 类，其中包含音乐作品的标题、艺术家和时长（一个 `Time` 对象）。

    现在创建一个 `Album` 类，其中包含一个标题和一个 `Track` 数组。除了你知道需要的其他函数外，还要包含一个 `duration()` 函数，该函数是所有 `Track` 时长的总和。

## `static` 成员（可选）

示例 16-9 实现了一个用于二手车场的 `Car` 类。

```
//Class Car，以及一个使用它的程序
//  -- 摘自《C++ for Lazy Programmers》
#ifndef CAR_H
#define CAR_H
#include 
class Car
{
public:
enum { MAX_NAME_SIZE = 50 };
Car();
Car(const Car &);
Car(int theYear, const char* theMake, const char∗ theModel);
void print(std::ostream&) const;
const char* make () const { return make_;   }
const char* model() const { return model_;  }
int         year () const { return year_;   }
static int  numCars()     { return numCars_;}
void        buy    ()     { ++numCars_;     }
void        sell   ()     { --numCars_;     }
private:
char make_[MAX_NAME_SIZE], model_[MAX_NAME_SIZE];
int  year_;
static int numCars_;
};
#endif //CAR_H
示例 16-9
一个 Car 类，展示了静态成员和一个类型成员
```

我想跟踪我的车场里有多少辆车，所以我使用了数据成员 `numCars_`。这里的 `static` 关键字意味着“属于整个类”。之前它意味着“即使离开声明它的 `{}` 作用域，也仍然存在的局部变量”。C++ 喜欢重复使用关键字。

我还希望外部世界能看到有多少辆 `Car`，所以我有一个成员函数 `numCars()`。将 `numCars()` 设为 `static` 是合理的，因为它适用于整个类。`buy` 和 `sell` 也可以设为 `static`，但在买卖特定 `Car` 时，我们可能还有其他事情要做，因此将它们保留为普通成员函数似乎更清晰。

`static` 函数不能是 `const` 的。编译器会提醒你。

如果能在类定义中直接初始化 `numCars` 就好了……但这是不行的。我们需要在类外部进行初始化。它不能放在 `.h` 文件中，因为它是变量初始化，属于代码。我把它放在 `car.cpp` 中（示例 16-10）。

`main` 展示了如何调用 `static` 成员函数（示例 16-11）。

```
//一个使用 Car 类的程序
//  -- 摘自《C++ for Lazy Programmers》
#include "car.h"
using namespace std;
int main ()
{
Car banzai (2020, "Ford",   "GT40");
Car mudbug (1987, "Jeep",   "Wrangler");
Car sport  (2000, "Toyota", "Corolla");
cout << "看来我们有 "
<< Car::numCars () << " 辆车库存！" << endl;
return 0;
}
示例 16-11
一个使用 Car 类的程序
```

```
//Class Car
//  -- 摘自《C++ for Lazy Programmers》
#include 
#include "car.h"
int Car::numCars_ = 0;              //将 Car 的数量初始化为 0
示例 16-10
一个 Car 类 – .cpp 文件
```

### 练习

1.  为 `Tombstone`（来自上一组练习）添加一个静态数据成员和一个访问函数，用于统计已创建的 `Tombstone` 数量。

2.  为 `Date` 添加一个静态数据成员和一个访问函数，用于跟踪程序迄今为止所见到的最近 `Date`。

脚注 1   2



