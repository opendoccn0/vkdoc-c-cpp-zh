# 14. 使用 C++ 库进行金融开发

编写优秀的金融代码是一项艰巨的任务，无法孤立完成。作为一名软件工程师，你经常需要与他人协作以实现开发目标。同时，你也需要使用其他团队编写的代码。特别是，开发者会不断使用其他公司或开源项目创建的库。将这些库集成到自己的工作中，是提高生产力的重要一步。

在量化金融领域，许多 C++ 库已被成功应用。本章将回顾其中一些库，并讨论如何将它们集成到你的应用程序中。本章涵盖的部分主题包括：

*   `Boost 简介：` Boost 仓库提供了许多基于模板的 C++ 库，以实现更高的效率。你将学习如何安装和使用 Boost，以及如何将仓库中的特定库集成到自己的应用程序中。
*   `Boost odeint：` odeint 库是一套经过充分测试且高效的算法集，用于求解常微分方程 (ODE)。你将了解 odeint 中包含的不同算法及其适用的不同场景。
*   `QuantLib：` QuantLib 库被设计为量化算法和金融应用相关实用工具的仓库。该代码的许多部分可用于简化期权和衍生品的分析过程。你将学习如何使用此库，并了解 QuantLib 仓库中一些最常用的类和算法。

## Boost 库

在过去几年中，Boost 项目以为 C++ 应用程序提供高质量库而闻名。因此，Boost 项目现在已成为 STL 扩展的事实标准仓库。事实上，许多最初作为 Boost 仓库一部分的库已被纳入 C++ 标准，例如 `std::shared_ptr` 和 `std::unique_ptr`。一些从事 Boost 库开发的开发者也已加入标准 C++ 委员会。

Boost 项目专注于使用 C++ 语言的现代特性，包括但不限于使用模板以实现高性能。Boost 中包含的许多库提供了基于模板的接口，使得最终系统更加灵活。例如，不同的算法可以在模板层面进行特化，这样在决定解决特定问题的最佳技术时，你可以通过使用模板来组合不同的算法。这是一种比依赖库设计者决策更具适应性的策略。

请注意，Boost 并非金融库。相反，它提供了大量功能，这些功能被打包在几个独立的库中。然而，许多组件可直接用于金融应用程序的实现。其组件可用于执行和简化多项任务，例如：

*   `求解 ODE：` 常微分方程在金融领域的数值问题求解中频繁出现。如你所见，要解决某些期权分析模型，需要高效计算 ODE 的值。正如你将在下一节中看到的，`odeint` 库为你提供了访问此类功能的途径。
*   `uBLAS：` 基本线性代数系统库为高级线性代数库提供了 C++ 接口。`uBLAS` 可用于支持更复杂的矩阵相关代码以及方程组的求解。
*   `多维数组：` 许多应用程序在处理 3D 动画、天气预报等领域时需要用到多维数组。多维数组库为创建和操作可使用多个索引进行索引的数组提供了简便的接口。
*   `管理文件和目录：` `<filesystem>` 头文件包含一组可用于管理文件和目录的模板。它支持不同的操作系统，因此你无需依赖特定于系统的库来处理常见的基于文件的操作。

> 注意：`filesystem` 库已在 C++17 版本中成为 C++ 标准库的一部分。在此之前，`filesystem` 是 Boost 库的一部分，需要借助它才能访问此功能。但是，你仍然可以使用 Boost 来访问此库，这使得它可以移植到更早的编译器上。

Boost 仓库包含大量用于 C++ 开发的有用库，包括前面列出的那些。在其当前版本中，有 136 个库涵盖了现代编程所需的所有类型的任务。表 14-1 列出了 Boost 项目仓库中包含的一些常用库，并简要说明了它们的用途。

表 14-1

常用 Boost 库列表

| 库 | 描述 |
| --- | --- |
| `Odeint` | 实现求解常微分方程 (ODE) 的算法。 |
| `filesystem` | 一组以独立于操作系统的方式操作文件和目录的类。 |
| `Multi-array` | 提供多维数组；适用于科学计算代码。 |
| `MPI` | 实现消息传递接口，一种并行处理的标准。 |
| `Math` | 一组标准库中未包含的数学函数。 |
| `Graph` | 一个扩展 STL 并提供处理图的容器和算法的库。 |
| `Functional` | 提供简化函数式编程技术的模板。 |
| `Algorithm` | 一组扩展 STL 中 `algorithm` 头文件的通用算法。 |
| `uBLAS` | BLAS（基本线性代数子程序）的现代 C++ 实现。 |
| `Variant` | 一个安全存储联合容器的容器，能够存储不同的数据类型。 |
| `Sort` | 使用模板实现多种排序策略以实现高性能。 |
| `Regex` | 为 C++ 提供正则表达式支持。 |
| `Python` | 一组允许 Python 和 C++ 代码交互的模板和类。 |

### 安装 Boost

使用 Boost 库的第一步是在你的机器上安装它。作为一个开源库，Boost 软件包通过网络提供，并在多个网站上有镜像。该库的官方网站在 [`www.boost.org`](http://www.boost.org)，你可以在那里找到在多种架构和操作系统上安装 Boost 的说明。

安装 Boost 最常见的方式是下载包含头文件和源文件的压缩包。解压文件后，你可以使用提供的主安装脚本 `bootstrap.sh`，在本地磁盘的指定路径上构建并安装该软件。

另一种安装 Boost 库的方法是使用第三方安装程序或包管理器。例如，如果你使用 Linux，可以通过本地包管理器（如 Debian 系统上的 `dpkg`）将 Boost 作为软件包安装。在 Windows 系统上，你也可以安装 cygwin，它包含一个包管理器，其中带有多个常见的 C++ 编程包，包括 Boost 库。

从源码安装也很简单。你只需将源文件解压到一个位置，然后将该目录用作编译过程的包含路径即可。Boost 的一个优点是，大多数库都是以头文件形式实现的（这对于大多数 STL 也是如此）。因此，无需任何编译。然而，少数库需要一个编译步骤，可以使用 `bootstrap` 脚本执行。如果你需要使用以下库之一，则需要执行构建步骤：

*   `Boost.Filesystem`
*   `Boost.IOStreams`
*   `Boost.ProgramOptions`
*   `Boost.Python`
*   `Boost.Regex`
*   `Boost.Serialization`
*   `Boost.Signals`
*   `Boost.Thread`
*   `Boost.Wave`

Boost 库是使用一个名为 `bjam` 的 C++ 构建系统构建的。构建脚本会尝试在你的机器上找到 `bjam` 或自行构建它。你也可以从 [`boost.org/build`](http://boost.org/build) 上的二进制发行版中下载 `bjam`。

在接下来的几节中，你将看到如何使用 Boost 提供的几个库。首先，你将看到如何使用 `odeint` 库求解常微分方程。

### 使用 Boost 求解 ODE

在上一章中，你看到了如何使用 C++ 代码直接实现常微分方程（ODE）。由于期权定义和表示的方式，ODE 模型在金融算法的设计中自然出现。因此，能够快速实现此类方法对于量化软件开发人员来说是一个巨大的优势。此外，重用已经过审查和彻底测试的 ODE 实现要容易得多，特别是考虑到在许多情况下数值误差难以捕捉。

Boost 库的组件之一，`odeint` 库，专门处理 ODE。使用 `odeint`，你可以更轻松地创建代码来积分 ODE，并从多种不同的算法策略中进行选择。图 14-1 显示了 `odeint` 网站当前页面的截图，其代码库就托管在那里。

![../images/371837_2_En_14_Chapter/371837_2_En_14_Fig1_HTML.jpg](img/371837_2_En_14_Fig1_HTML.jpg)

图 14-1

`odeint` 库的网站，你可以在此下载其最新版本

表 14-2 快速列出了使用 `odeint` 时可用的积分技术。其中一些技术已在上一章讨论过。其他技术则是最知名算法的变体，可以在特定应用中提供性能优势。

表 14-2

使用 `odeint` 时可用的积分技术列表

| 类名 | 描述 |
| --- | --- |
| `Euler` | 求解 ODE 的原始欧拉算法。 |
| `runge_kutta4` | 使用四阶近似的龙格-库塔方法。 |
| `runge_kutta_cash_karp54` | 龙格-库塔方法。 |
| `runge_kutta_fehlberg78` | 使用 Fehlberg 算法的龙格-库塔变体。 |
| `adams_moulton` | 一种用于求解 ODE 的多步算法。 |
| `dense_output_runge_kutta` | 使用密集输出的龙格-库塔实现。 |
| `bulirsch_stoer` | 基于 Bulirsch-Stoer 算法，在求解复杂 ODE 时提供更高精度。 |

`implicit_euler` | 欧拉算法的一种变体，其中方程以隐式形式给出，需要使用相关的雅可比矩阵。

odeint 库中提供的算法是作为独立的模板类实现的。每个类对应一个算法或算法概念。odeint 库包含一组积分方法，可以使用提供的模板进行参数化。这些模板使得通过组合给定的算法和概念来使用不同的策略成为可能。

odeint 中可用的基本策略类类型之一是步进器。步进器用于在给定 ODE 的解空间中导航。这是一个重要的概念，因为 ODE 是迭代求解的，步长和方向决定了特定求解策略的行为方式。根据所使用的步进策略类型，生成的算法可以执行更快或更精确的计算。以下是 odeint 提供的已知步进器类型：

*   `runge_kutta4`
*   `euler`
*   `runge_kutta_cash_karp54`
*   `runge_kutta_dopri5`
*   `runge_kutta_fehlberg78`
*   `modified_midpoint`
*   `rosenbrock4`

### 求解简单常微分方程

在本节中，你将看到如何利用前面介绍的概念，求解标准形式下的简单常微分方程，其标准形式如下：

![{y}^{\prime }=f\left(x,y\right)](img/371837_2_En_14_Chapter_TeX_Equa.png)

这里，`y` 是 `x` 的函数，`y'` 是 `y` 的一阶导数，而 `f(x, y)` 是一个通用方程，可能同时依赖于 `x` 和 `y`。

要使用 odeint，第一步是包含该库的主头文件，代码如下：

```cpp
#include
```

要求解任何常微分方程，首先需要确定系统的 `f(x, y)` 部分，即常微分方程等式的右侧。在本例中，你将求解如下简单方程：

![{y}^{\prime }=\frac{3}{2.5\ {x}²}+\frac{y}{3/2\kern0.5em x}](img/371837_2_En_14_Chapter_TeX_Equb.png)

这通过以下代码片段实现：

```cpp
#include "boosttest.hpp"
#include
#include
#include
//
// 这是常微分方程右侧的方程   y' = f(x,y)
// 它在算法的内部步骤中进行求值。
//
void right_side_equation(double y, double &dydx, double x)
{
dydx = 3.0/(2.5*x*x) + y/(1.5*x);
}
```

odeint 算法的一个可选特性是使用观察器。观察器是一个函数，可用于检查算法的每一步。利用这些信息，你可以记录解的演进过程，或者在必要时执行更复杂的分析。在本例中，观察器仅打印输出，这些输出稍后将用于绘制解的收敛情况。

```cpp
// 此函数仅打印交互式求解步骤的当前值。
void write_cout( const double &x , const double t )
{
cout << t << '\t' << x << endl;
}
```

接下来，你需要定义步进器算法。本例中选择了 `runge_kutta_dopri5`，这是一个基于龙格-库塔方法的基本步进器。这可以通过一个简单的 `typedef` 来定义 `stepper_type` 实现。

```cpp
// 基于龙格-库塔算法的步进器。
// 使用的 state_type 是 'double'
typedef runge_kutta_dopri5 stepper_type;
```

最后，主函数用于在给定的初始条件下对常微分方程进行积分。该任务由 `integrate_adaptive` 函数执行，该函数接受步进器、定义常微分方程的方程、状态和步长参数，以及一个打印中间结果的函数作为参数。

```cpp
// 此函数求解前面描述的常微分方程，初始条件为 x(1) = 0。
//
int main()
{
double x = 0.0;
auto n = integrate_adaptive(
make_controlled(1E-12, 1E-12, stepper_type()),  // 实例化步进器
right_side_equation,            // 方程
x,                              // 初始状态
1.0 , 10.0 , 0.1 ,              // 起始 x，结束 x，以及步长
write_cout );
cout << " 处理完成，共 "  << n << " 步 \n";
return 0;
}
```

我运行了这段代码，并使用观察器函数的输出来绘制常微分方程求解器所得结果的收敛情况。该图显示在图 14-2 中，展示了在解空间中从 `1.0` 移动到 `10.0` 时，解值的变化情况。

![../images/371837_2_En_14_Chapter/371837_2_En_14_Fig2_HTML.jpg](img/371837_2_En_14_Fig2_HTML.jpg)

**图 14-2**

来自 odeint 库的 `integrate_adaptive` 函数的结果

### 使用 Boost 创建直方图

Boost 的另一个有用应用是创建诸如直方图之类的辅助代码。直方图在金融应用中是一种有用的图表，它展示了时间序列中每个特定值的出现频率。例如，这可以应用于期权分析包中标的资产的价格。

Boost 库通过 `histogram.hpp` 模板头文件及其声明的类和函数来支持直方图的使用。`histogram` 类是 Boost 为此目的提供的主要数据类型。让我们考虑该类的一个示例应用：

```cpp
#include
#include
#include
#include
#include
#include
int main() {
using namespace boost::histogram;
std::ostringstream os;
auto h1 = make_histogram(axis::regular(5, -1.0, 1.0, "axis 1"));
h1.at(0) = 2;
h1.at(1) = 4;
h1.at(2) = 3;
h1.at(4) = 1;
// 一维直方图以 ASCII 绘图形式呈现
std::cout << h1;
return 0;
}
```

在这个示例应用中，导入了 `boost/histogram` 头文件，以提供所需的类和模板定义。该类在 `main` 函数中使用。`make_histogram` 函数用于使用默认值以及传入的参数来实例化一个直方图类。

示例中指定的参数决定了直方图的坐标轴是规则的，有五个分区（区间），从值 -1.0 开始，延伸到值 1.0。然后，向直方图类维护的某些区间中添加了一些值。

执行主函数时，可以看到此示例代码的输出，如图 14-3 所示。

![../images/371837_2_En_14_Chapter/371837_2_En_14_Fig3_HTML.jpg](img/371837_2_En_14_Fig3_HTML.jpg)

**图 14-3**

直方图示例的输出

## QuantLib 库

量化金融和期权分析中使用的第二个库示例是 QuantLib 库。QuantLib 是一个成熟的 C++ 量化代码库。该库已经过许多开发者的测试和使用，这意味着你可以直接利用创建和测试这些算法所付出的辛勤工作。

作为一个开源项目，QuantLib 是免费的，任何人都可以下载并构建源代码来使用。该项目也接受贡献的代码，这意味着许多人可以修复错误并参与库的改进。

QuantLib 包含各种各样的类，这些类简化了量化金融算法中某些必要的任务。QuantLib 涵盖的几个领域如下：

*   **日期处理：** 许多期权和衍生品分析的算法都基于日期。因此，关于交易日、节假日和其他特定日历事件的准确信息对于此类算法的正确结果至关重要。QuantLib 提供了许多类，这些类封装了金融应用中数据处理所需的概念。
*   **设计模式：** QuantLib 库在遵循成熟的设计模式方面投入了大量精力。大多数算法都使用设计模式，使其更易于理解和维护。因此，QuantLib 拥有常见设计模式的丰富实现，包括单例模式、观察者模式、组合模式等。
*   **蒙特卡洛方法：** QuantLib 提供的一些类用于简化蒙特卡洛方法的实现。这些类使得创建金融工具的随机路径以及基于布朗运动的类似模型变得更加容易。
*   **定价引擎：** QuantLib 涵盖的另一个领域是期权和衍生品的高效定价引擎的实现。该库提供了几种期权定价技术，这些技术被精心封装到 C++ 类中。这些定价引擎包括障碍期权引擎、亚式期权引擎、一篮子期权引擎和普通香草期权引擎。
*   **优化器：** 金融应用中经常使用的另一个工具是优化引擎。QuantLib 库包含一些专门用于常见优化策略的类。使用此类优化算法，可以快速解决那些目标是寻找给定函数最小值或最大值的复杂问题。

在本节的剩余部分，你将看到一些使用 QuantLib 中类的示例。你将学习如何使用该库中一些主要的类，并将它们集成到你的应用程序中。

注意，在 macOS 计算机上，你可以使用 `brew` 包管理器通过以下命令轻松安装 QuantLib：

```
brew install quantlib
```

### 处理日期

金融算法中最常见的任务之一是正确处理日期。你在第 3 章中看到，有几种存储和转换日期值的方法。QuantLib 库试图通过引入精心设计的日期和时间类来简化其中一些任务。

在金融应用中使用日期时，管理节假日是最困难的问题之一。由于交易日数量是计算的一部分，因此在计算期权价格时，精确表示日期区间（并考虑其中哪些是交易日）变得非常重要。

首先，让我们考虑如何使用 QuantLib 提供的 `Date` 类，以及该类上定义的一些基本操作。构造 `Date` 类型对象的基本方法是以“日-月-年”格式传递所需的日期。示例如下：

```
Date date1(10, Month::April, 2010);
```

这将创建一个表示 2010 年 4 月 10 日的日期。现在，使用以这种方式创建的日期，可以利用 QuantLib 重载的运算符执行加法或减法等操作。

```
void testDates()
{
Date date(10, Month::April, 2010);
cout << "原始日期: " << date << endl;
date += 2 * Days;
cout << "两天后: " << date << endl;
date += 3 * Months;
cout << "三个月后: " << date << endl;
}
```

在这段代码中，运算符分别用于向原始日期添加两天和三个月的时间段。`Days` 和 `Month` 标识符是简单的数据类型，它们简洁地表示一个时间段，可用于简化区间的处理。

日期的另一个简单操作是递增和递减。这允许你快速找到序列中的下一个或上一个日期，而无需检查这些日期是否发生在不同的月份或年份。以下代码展示了其工作原理：

```
void nextAndPreviousDay()
{
Date date(28, Month::February, 2010);
cout << "原始日期: " << date << endl;
date++;
cout << "下一天: " << date << endl;
date--;
cout << "上一天: " << date << endl;
}
```

还提供了其他工具来回答与日期相关的常见问题。例如，`Date` 类的成员函数用于确定特定日期是否在闰年、是否在月末，或者该日期是否为工作日。下一节的代码对这些进行了示例说明。

### 使用日历

日期处理中另一个容易引起混淆的方面是处理当地节假日。每个国家都有由节假日决定的非交易日，这些节假日也会根据其所在的年份而变化。为了解决这些问题，QuantLib 提供了一组 `Calendar` 对象。这些日历是本地化的，可用于判断特定日期是否为节假日。

以下示例展示了如何在典型的 C++ 应用程序中使用 `Calendar` 类：

```
void useCalendar()
{
Calendar cal = UnitedStates(UnitedStates::NYSE);
cout << " 节假日列表 " << endl;
for (auto date : Calendar::holidayList(cal, Date(1, Month::Jan, 2010),
Date(1, Month::Jan, 2012)))
{
cout << " " << date;
}
cout << " 2010 年 1 月 1 日是工作日吗？  "
<< cal.isBusinessDay(Date(1, Month::Jan, 2010)) << endl;
cout << " 2010 年 1 月 1 日是节假日吗？  "
<< cal.isHoliday(Date(1, Month::Jan, 2010))     << endl;
cout << " 2010 年 1 月 1 日是月末吗？  "
<< cal.isEndOfMonth(Date(1, Month::Jan, 2010))  << endl;
}
```

`useCalendar` 函数的第一行展示了如何为特定地区创建一个新的日历。在这个例子中，该日历对应美国，特别是纽约证券交易所。

加载此日历后，就可以回答关于美国日期的许多问题。例如，接下来的几行展示了如何使用 `holidayList` 函数列出所有节假日。该函数接收日历以及所需的开始和结束日期作为参数。结果是一个包含给定时间段内所有节假日的容器。

接下来的几行展示了如何使用 QuantLib 的 `Calendar` 对象来回答一些与星期和月份相关的常见问题。第一个调用是 `isBusinessDay`，如果给定日期是工作日（在大多数市场中通常是周一至周五），则返回 true。第二个成员函数是 `isHoliday`，仅当给定日期是节假日时才返回 true。

最后，你可以看到成员函数 `isEndOfMonth` 的示例。如果给定日期是月末，此函数返回 true，这在某些类型的金融合约中可能是一个重要日期。

`Calendar` 类的另一个有趣特性是你可以创建和管理自己的日历。当为库尚未覆盖的国家编写代码，或者你正在使用具有独特日历的特定机构或市场时，这非常必要。

管理日历节假日的主要函数是 `addHoliday` 和 `removeHoliday`。使用这些函数，你可以创建满足特定需求的日历。以下示例代码展示了如何使用它们：

```
Calendar createNewCalendar()
{
Calendar newCal = UnitedStates(UnitedStates::NYSE);
// 移除冬季假期
newCal.removeHoliday(Date(25, Month::December, 2016));
// 添加国际劳动节
newCal.addHoliday   (Date(1,  Month::May, 2016));
cout << " 节假日列表 " << endl;
for (auto date : Calendar::holidayList(newCal, Date(1,  Month::Jan, 2016),
Date(31, Month::Dec, 2016)))
{
cout << " " << date;
}
return newCal;
}
```

此函数首先基于美国日历创建一个新的日历对象，更具体地说是使用纽约证券交易所的节假日列表。然后，该函数继续修改原始日历，移除一个常见节假日并添加另一个，以使节假日总数保持不变。代码还将 2016 年的节假日列表打印到标准输出。最后，`createNewCalendar` 函数将新创建的日历作为结果返回。

QuantLib 提供的 `Calendar` 类的另一个重要功能是能够确定两个日期之间的交易日数。这是通过使用 `businessDaysBetween` 成员函数完成的，该函数返回给定给它的特定区间内的工作日数。一个简单的示例可以演示此函数的工作原理：

```
int getNumberOfDays(Date d1, Date d2)
{
Calendar usCal = UnitedStates(UnitedStates::NYSE);
int nDays = usCal.businessDaysBetween(d1, d2);
cout << " 区间大小为 "  << nDays << endl;
return nDays;
}
```

首先，`getNumberOfDays` 函数使用美国区域设置创建一个日历。下一步是确定两个给定日期之间的工作日数。然后，该函数打印此差值的数值，并将该值作为最终结果返回。

### 布莱克-舒尔斯方程的计算解决方案

QuantLib 的下一个示例直接与期权定价问题相关。期权定价的主要公式源自布莱克-舒尔斯微分方程。因此，拥有一个能够快速求解布莱克-舒尔斯模型的库至关重要，至少可作为进一步分析的初始步骤。

QuantLib 提供了专门设计用于求解布莱克-舒尔斯模型的类。与可用于求解一般微分方程的其他 ODE 和 PDE 包（如上一节关于 boost 的内容所示）不同，QuantLib 的类专注于高效求解特定单一模型的技术。这产生了一种高度专业化的算法，可以依赖它来高效求解布莱克-舒尔斯模型。

要利用 QuantLib 使用的期权模型，您需要实例化两个类：

*   **代表期权及相关收益的类**：QuantLib 为此提供了一组类。此类的一个示例是 `PlainVanillaPayoff`，它代表一个普通（香草）期权及其相关收益。

*   **代表定价方法的类**：此类封装了用于计算期权价格的算法。本示例关注代表布莱克-舒尔斯算法的类，名为 `BlackScholes` 计算器。

以下示例代码演示了这些类，其中包含一个执行计算的函数和一个相关的测试函数。

## Black-Scholes C++ 接口实现

首先，您需要创建一个简单的存储区域，用于存储算法所需的信息。`BlackScholesParameters` 结构体用于此目的。该结构体包含以下字段：

- 标的资产的现货价格
- 所需期权的执行价格
- 当前利率
- 远期利率
- 标的资产的波动率

该结构体在示例 C++ 代码中可以表示为：

```cpp
struct BlackScholesParameters {
    double S0;
    double K;
    double rd;
    double rf;
    double tau;
    double vol;
};
```

基于这些信息，可以使用 C++ 函数描述布莱克-舒尔斯定价方法的使用。该函数名为 `callBlackScholes`，接收一个对 `BlackScholesParameters` 类型结构体的单一引用作为参数。

```cpp
void callBlackScholes(BlackScholesParameters &bp)
{
    // 创建一个香草期权（标准期权类型）
    boost::shared_ptr<QuantLib::PlainVanillaPayoff> vanillaPut(new QuantLib::PlainVanillaPayoff(Option::Put, bp.K));

    // 计算贴现率
    double cur_disc = std::exp(-bp.rd * bp.tau);  // 当前贴现率
    double for_disc = std::exp(-bp.rf * bp.tau);  // 远期贴现率
    double stdev    = bp.vol * std::sqrt(bp.tau); // 标准差

    BlackScholesCalculator putPricer(vanillaPut, bp.S0, for_disc, stdev, cur_disc);

    // 打印期权希腊字母
    cout << "value:" << putPricer.value() << endl;
    cout << "delta:" << putPricer.delta() << endl;
    cout << "gamma:" << putPricer.gamma() << endl;
    cout << "vega:"  << putPricer.vega(bp.tau) << endl;
    cout << "theta:" << putPricer.theta(bp.tau) << endl;
    cout << "delta Fwd:" << putPricer.deltaForward() << endl;
    cout << "gamma Fwd:" << putPricer.gammaForward() << endl;
}
```

这段代码的工作方式如下。第一条指令是创建一个描述所需期权的新对象。这是通过实例化 `PlainVanillaPayoff` 类的对象来完成的，这表明新期权是普通香草类型（即标准期权）。传递的参数是期权类型（看涨或看跌）和执行价格。这两个参数决定了您正在处理的期权类型，与市场的当前特征无关。`PlainVanillaPayoff` 类型的对象存储在一个 `shared_ptr` 中，该指针自动管理对象的生命周期，在局部变量作用域结束时清理指针。

`callBlackScholes` 函数的下一部分初始化使用期权定价器所需的一些参数。这些参数包括当前和远期贴现率，它们是通过指数变换从给定的利率计算得出的。另一个重要参数是标准差，它衡量标的资产的波动率。

一旦期权定价模型的参数准备就绪，您就可以实例化 `BlackScholesCalculator` 类，将描述期权的对象、当前价格以及前面讨论的其他参数作为参数传递。

使用 `BlackScholesCalculator` 类型的对象，您可以检索有关期权价格的重要信息。最重要的信息显然是期权在特定日期的价值，由成员函数 `value` 返回。期权希腊字母也提供了可用于做出期权决策的关键信息。`BlackScholesCalculator` 计算的希腊字母包括以下内容：

- **Delta**：表示价值相对于标的资产价格的边际变化
- **Gamma**：表示 Delta 相对于标的资产价格的边际变化
- **Vega**：表示价值相对于波动率变化的边际变化
- **Theta**：表示价值相对于剩余时间变化的边际变化

您可以使用一个函数来测试这段代码，该函数为每个参数使用一些常见值，并调用 `callBlackScholes` 函数。以下是一个示例：

```cpp
void testBlackScholes()
{
    BlackScholesParameters bp;
    bp.S0  = 95.0;   // 当前价格
    bp.K   = 100.0;  // 执行价格
    bp.rd  = 0.026;  // 当前收益率
    bp.rf  = 0.017;  // 远期收益率
    bp.tau = 0.62;   // tau（时间参数）
    bp.vol = 0.193;  // 波动率

    callBlackScholes(bp);
}
```

## 创建 C++ 接口

基于之前的函数，可以轻松创建一个封装了经典 Black-Scholes 定价策略的通用类。我将这个类命名为 `BlackScholesPricer`，它提供了一个简单的接口，无需外部引用 QuantLib 即可调用。

该类声明包含一组将在构造函数中使用的参数，如下一个代码清单所示：

```cpp
class BlackScholesPricer {
public:
    BlackScholesPricer(bool call, double price, double strike, double tau, double r, double fr, double vol);
    BlackScholesPricer(const BlackScholesPricer &p);
    ~BlackScholesPricer();
    BlackScholesPricer &operator=(const BlackScholesPricer &p);

    double value();
    double delta();
    double gamma();
    double theta();
    double vega();

private:
    double m_price;
    double m_strike;
    double m_tau;
    double m_rate;
    double m_frate;
    double m_vol;
    double m_isCall;
    boost::shared_ptr<BlackScholesCalculator> m_calc;
};
```

`BlackScholesPricer` 的构造函数负责用传入的参数初始化所有成员变量。在构造函数内部，你可以看到初始化 payoff 类的代码。期权的 payoff 可以是看跌期权或看涨期权，具体取决于第一个参数的值。

稍后，你将看到这些参数被用于创建一个新的 `BlackScholesCalculator` 对象。该对象存储在一个共享指针中，以便用于回答关于模型的问题。

## BlackScholesPricer类

`BlackScholesPricer` 的实现文件提供了构造函数、析构函数、赋值运算符以及几个访问成员函数。

```
BlackScholesPricer::BlackScholesPricer(bool call, double price, double strike, double tau, double r, double fr, double vol)
:m_price(price),
m_strike(strike),
m_tau(tau),
m_rate(r),
m_frate(fr),
m_vol(vol),
m_isCall(call)
{
boost::shared_ptr
m_option (new QuantLib::PlainVanillaPayoff(
call ? QuantLib::Option::Call : QuantLib::Option::Put, strike));
// 计算贴现率
double cur_disc = std::exp(-m_rate  * m_tau);  // 当前贴现率
double for_disc = std::exp(-m_frate * m_tau);  // 远期贴现率
double stdev    = m_vol * std::sqrt(m_tau);    // 标准差
m_calc.reset(new QuantLib::BlackScholesCalculator(m_option, m_price, for_disc, stdev, cur_disc));
}

BlackScholesPricer::BlackScholesPricer(const BlackScholesPricer &p)
:m_price(p.m_price),
m_strike(p.m_strike),
m_tau(p.m_tau),
m_rate(p.m_rate),
m_frate(p.m_frate),
m_vol(p.m_vol),
m_isCall(p.m_isCall),
m_calc(p.m_calc)
{}

BlackScholesPricer::~BlackScholesPricer() {}

BlackScholesPricer &BlackScholesPricer::operator=(const BlackScholesPricer &p)
{
if (this != &p)
{
m_price = p.m_price;
m_strike = p.m_strike;
m_tau = p.m_tau;
m_rate = p.m_rate;
m_frate = p.m_frate;
m_vol = p.m_vol;
m_isCall = p.m_isCall;
m_calc = p.m_calc;
}
return *this;
}
```

使用这些定义，以下成员函数可用于提供对定价算法结果的访问。它们依赖于 `m_calc` 成员变量，该变量已包含这些存储的信息。

### 成员函数

```
double BlackScholesPricer::value() { return m_calc->value(); }
double BlackScholesPricer::delta() { return m_calc->delta(); }
double BlackScholesPricer::gamma() { return m_calc->gamma(); }
double BlackScholesPricer::theta() { return m_calc->theta(m_tau); }
double BlackScholesPricer::vega()  { return m_calc->vega(m_tau);  }
```

### 完整代码

清单 14-1 展示了 `BlackScholesPricer` 类。它演示了如何为 QuantLib 中的 Black-Scholes 组件创建接口。

```
#include 
#include 
//
// BlackScholesPricer 类为 QuantLib 定价器组件提供了接口
//
class BlackScholesPricer {
public:
BlackScholesPricer(bool call, double price, double strike, double tau, double r, double fr, double vol);
BlackScholesPricer(const BlackScholesPricer &p);
~BlackScholesPricer();
BlackScholesPricer &operator=(const BlackScholesPricer &p);
double value();
double delta();
double gamma();
double theta();
double vega();
private:
double m_price;
double m_strike;
double m_tau;
double m_rate;
double m_frate;
double m_vol;
double m_isCall;
boost::shared_ptr m_calc;
};

BlackScholesPricer::BlackScholesPricer(bool call, double price, double strike, double tau, double r, double fr, double vol)
:m_price(price),
m_strike(strike),
m_tau(tau),
m_rate(r),
m_frate(fr),
m_vol(vol),
m_isCall(call)
{
boost::shared_ptr
m_option (new QuantLib::PlainVanillaPayoff(call ? QuantLib::Option::Call : QuantLib::Option::Put, strike));
// 计算贴现率
double cur_disc = std::exp(-m_rate  * m_tau);  // 当前贴现率
double for_disc = std::exp(-m_frate * m_tau);  // 远期贴现率
double stdev    = m_vol * std::sqrt(m_tau);    // 标准差
m_calc.reset(new QuantLib::BlackScholesCalculator(m_option, m_price, for_disc, stdev, cur_disc));
}

BlackScholesPricer::BlackScholesPricer(const BlackScholesPricer &p)
:m_price(p.m_price),
m_strike(p.m_strike),
m_tau(p.m_tau),
m_rate(p.m_rate),
m_frate(p.m_frate),
m_vol(p.m_vol),
m_isCall(p.m_isCall),
m_calc(p.m_calc)
{}

BlackScholesPricer::~BlackScholesPricer() {}

BlackScholesPricer &BlackScholesPricer::operator=(const BlackScholesPricer &p)
{
if (this != &p)
{
m_price = p.m_price;
m_strike = p.m_strike;
m_tau = p.m_tau;
m_rate = p.m_rate;
m_frate = p.m_frate;
m_vol = p.m_vol;
m_isCall = p.m_isCall;
m_calc = p.m_calc;
}
return *this;
}

double BlackScholesPricer::value()
{
return m_calc->value();
}

double BlackScholesPricer::delta()
{
return m_calc->delta();
}

double BlackScholesPricer::gamma()
{
return m_calc->gamma();
}

double BlackScholesPricer::theta()
{
return m_calc->theta(m_tau);
}

double BlackScholesPricer::vega()
{
return m_calc->vega(m_tau);
}
```

清单 14-1 实现文件 `BlackScholesPricer.cpp`

要编译此代码，你需要为你的平台安装 QuantLib 库，并将该库添加到项目中。例如，使用 gcc 编译器时，你需要使用 `–lQuantLib` 选项。

## 结论

使用优秀的库是高效软件开发的一个重要方面。金融代码，尤其是涉及期权和衍生品的代码，需要使用高效且经过充分测试的算法。因此，开发者熟悉能够简化开发过程的高质量库至关重要。

在本章中，你了解了一些库，例如 `boost` 和 `QuantLib`，它们已被成功用于创建处理期权和其他衍生品的金融应用程序。第一个示例来自 `boost` 库，其中包含多个使用现代 C++ 特性的专用库。特别是包含在 `boost` 库中的 `odeint` 库，可用于简化常微分方程解的求解过程。

金融软件社区中使用的另一个重要库是 `QuantLib`。这个开源金融库提供了许多用现代、高效的 C++ 实现的有用算法。你看到了 `QuantLib` 提供的一些常用工具示例。最常见的类是用于日期处理的类。这些工具类可以处理业务日历、日期区间和序列，从而能够处理金融应用程序。

你还了解了如何使用 `QuantLib` 快速创建期权和衍生品模型。`BlackScholesCalculator` 类封装了 Black-Scholes 模型的求解过程。该模型是大多数可用于分析金融衍生品价格和价格变动技术的基础。

下一章将介绍可用于处理更复杂衍生品的其他算法，并特别关注信用衍生品。这些算法将进行比较，并用 C++ 实现。

## 索引

- **A** 抽象函数 `CDSContract::computeCurrentValue` 成员函数 `CDSContract` 类 `LoanOnlyCDSContract` 虚函数关键字 虚函数 `apply_add_operator` 函数 赋值运算符 平价期权 (ATM) 属性 自动类型推导 `lambda` 表达式 用户自定义字面量 声明语法 `decltype` 委托构造函数 基于范围的 右值引用
- **B** 基本线性代数子程序 (`BLAS`) `Bind` 函数 `BinomialModel` 二项式模型 通用算法 实现 定价 定价 美式期权 二叉树 布莱克-舒尔斯方程 布莱克-舒尔斯模型 代码 数值解 参数 偏微分方程 `Boost` 库 常用组件 创建直方图 安装 常微分方程 简单常微分方程
- **C** `C++20` 可用性 构建/测试 完整代码 设计类 表现力 期权价值 性能 标准化 `callBasePtr` 函数 `callBlackScholes` 函数 类层次结构 信用违约互换合约 信用违约互换合约 基类 代码重复 继承 `ClassName::functionName()` 清算所 实现 `coin_toss_experiment` 函数 债务抵押债券 (CDO) 紧凑日期表示 字符串 `DateCompact` 类 成员函数 数值参数 逆向过程 `strncmp` 函数 比较函数 编译时多态 完整代码 `compute_frequency` 函数 `computePriceStep` 成员函数 常量表达式 拷贝构造函数 `createInstance` 成员函数 `createNewCalendar` 函数 信用违约互换 (CDS)
- **D** 日期/时间处理 构造函数 星期几 声明 金融计算 实现 文件操作 默认构造函数 默认成员函数 委托构造函数 `DEMathFunction` 类 衍生品定价 二叉树 CDO CDS 方程 外汇 数值模型 仿真模型 设计模式 工厂方法 高层抽象 观察者 面向对象应用 单例 访问者 析构函数 `diffByOne` 算法 微分方程 `Dijkstra` 算法 `dvector`
- **E** 封装 抽象操作 `CDSContract` 类 `CDSUnderlying` 交易对手 信用违约互换 金融工具 收益 价值 利差 成本 `EulerMethodSampleFunction` 类 欧拉方法 类 实现 求解 交易所交易基金 (ETF) 交易所交易票据 (ETN)
- **F** 工厂设计模式 `DataSource` 类 所需类 `getInstance` 方法 多态对象创建 金融衍生品 `find_if` 函数 `find_value` 函数 浮点数 `frequency_test` 函数 函数对象 函数式编程 优势 概念 技术 函数模板
- **G** `generic_max` 函数 `getFunctionRoot` 函数 `getIntegral` 成员函数 `get_normal_observations` 函数 `getNumberOfDays` 函数 `get_uniform_int` 函数
- **H** `holidayList` 函数
- **I, J, K** 继承 基类/父类 `CDSContract` 类 `changeLoanSource` 成员函数 派生类 继承构造函数 初始化 `integrate_adaptive` 函数 积分算法 `inTheMoneyCalc` 函数 `intSum` 模板 `isTradingDay` 成员函数
- **L** `lambda` 函数 捕获 引用 语法 值 格点模型 定义 方法 线性代数 (LA) `BLAS` 矩阵 向量 运算 `linear_congruential_engine`
- **M** `MathFunction` `MathFunction` 类 `MathOperations` 类 矩阵 能力 加法 构造函数 声明 析构函数 乘法 `mersenne_twister_engine` 蒙特卡洛方法 优势 定义 示例 数学与计算问题 随机数生成
- **N** 网络 候选解 连接 字典类 实现 接口 `Dijkstra` 算法 实现 字典类 `StringProduction` 类 主函数 构建/测试 `StringProduction` 类 最短路径 字符串生成问题 单词生成 网络/图 非方阵 空指针 `num_customers_experiment` 函数 数值分析 代码 积分 数学函数 抽象类 霍纳方法 `PolynomialFunction` 量化金融编程 方程求根 牛顿法 问题 数值方法 `numRows` 成员函数
- **O** 面向对象 C++ 交互 概念 特性 `OptionContract` 面向对象 (OO) 编程 封装 金融应用 函数式/泛型/基于模板的 继承 对象组合 多态 结构化技术 基于模板的概念 观察者设计模式 抽象观察者接口 `addObserver` 函数 头文件 包含接口 实现 接口 `notify` `processNewTrade` 对象 简化方案 标准技术 `TradingLedger` 对象 `triggerNotification` 函数 观察者模式 `Odeint` 算法 `<` 运算符 自由函数 成员函数 `OptionComparison` 函数 期权 定义 希腊字母 交易 定价 常微分方程 (ODE) 虚值期权 (OTM)
- **P** 偏微分方程 (PDE) 偏特化 多态对象创建 多态性 `CDSContract` 类 `computeCurrentValue` `isLOContract` 标志 `isTradingDay` 成员函数 `useContract` 函数 虚函数关键字 虚函数表 `PolynomialFunction` `preMultiply` 函数 `print_prices` 函数 概率分布
- **Q** `QuantLib` 库 算法 布莱克-舒尔斯模型 计算解 C++ 接口 日历 代码 定义 处理日期
- **R** `random_integer` 成员函数 随机数生成 算法 常见概率分布 定义 生成器 实例化 概率分布 随机游走模型 `readData` 成员函数 递归函数 实现 整数 静态值 模板类 求根算法 龙格-库塔 (RK) 方法 完整代码 四阶 展开 实现 参数 关系 泰勒近似 测试代码
- **S** 标量运算 标量到向量函数 `sell()` 成员函数 最短路径 `Dijkstra` 算法 参数 路径 路径恢复步骤 松弛步骤 `StringProduction` 类 零 仿真模型 参见蒙特卡洛方法 单例模式 清算所对象 单一对象 静态成员函数 智能指针 `sort_dates` 函数 排序 `C++20` 标准 容器 查找元素 频率数据 期权数据 向量 计数 向量 `stable_sort` 模板函数 标准模板库 (STL) 算法 构建/测试 完整代码 容器 迭代器 列表 随机游走 技术 `std::bind` 模板 `std::function<>` `std::map<K, T, allocator>` `std::minmax_element` 函数 `std::ostream_iterator` 对象 `std::plus` 函数 `std::queue<T, Allocator>` `std::stack<T, Allocator>` `std::uniform_int_distribution` 模板 `std::vector<T, Allocator>`
- **T** 模板应用 `C++20` 编译 预实例化 模板函数 容器类 值类型 `testDataSize` 函数 三项式模型
- **U** `uBLAS` 库 `useCalendar` 函数
- **V, W, X, Y, Z** `vectorOfPairs` 变量 向量运算 完整代码 矩阵 性能 惩罚 标量 `uBLAS` 向量 向量到向量运算 虚函数关键字/析构函数 基类指针 `callBasePtr` 函数 `CDSContract` 关键字 `delete` `LoanOnlyCDSContract` 访问者模式 `charProfitLoss` `displayContracts` 动态分派 多态 (虚) 方法 `SimpleDerivativeContract` 类