# 15. 使用 C++ 金融库

编写优秀的金融代码是一项艰巨的任务，无法孤立完成。作为一名软件工程师，你经常需要与他人协作以实现开发目标。你还需要使用其他团队编写的代码。特别是，开发人员经常使用其他公司或开源项目创建的库。将这些库集成到自己的工作中是提高生产力的重要一步。

在量化金融领域，许多 C++ 库已被成功使用。本章将回顾其中一些库，并讨论如何将它们集成到你自己的应用程序中。本章涵盖的部分主题包括：

*   **Boost 简介：** Boost 仓库提供了许多基于模板的 C++ 库，以实现更高效率。你将学习如何安装和使用 Boost，以及如何将仓库中的特定库集成到自己的应用程序中。

*   **Boost odeint：** odeint 库是一套经过充分测试且高效的算法集，用于求解常微分方程（ODE）。你将了解 odeint 中包含的不同算法以及它们适用的不同场景。

*   **QuantLib：** QuantLib 库被设计为量化算法和金融应用相关实用工具的仓库。该代码的许多部分可用于简化期权和衍生品的分析过程。你将学习如何使用该库，并了解 QuantLib 仓库中一些最常用的类和算法。

## Boost 库

在过去几年中，Boost 项目因提供高质量的 C++ 应用库而闻名。因此，Boost 项目现在已成为 STL 扩展的事实标准库。事实上，许多最初作为 Boost 库一部分的库已被纳入 C++ 标准，例如 `std::shared_ptr` 和 `std::unique_ptr`。一些从事 Boost 库开发的开发者也已成为 C++ 标准委员会的成员。

Boost 项目专注于使用 C++ 语言的现代特性，包括但不限于使用模板来实现高性能算法。Boost 中包含的许多库都提供了基于模板的接口，这使得最终系统更加灵活。例如，不同的算法可以在模板层面进行特化，这样在决定解决特定问题的最佳技术时，你可以通过使用模板来组合不同的算法。这是一种适应性更强的策略，而不是依赖库设计者做出的决策。

请注意，Boost 并非金融库。相反，它提供了大量功能，这些功能被封装在几个独立的库中。然而，许多组件可直接用于金融应用的实现。其组件可用于执行和简化多项任务，例如：

*   **求解常微分方程：** 常微分方程在金融领域的数值问题求解中经常出现。如你所见，要解决某些期权分析模型，必须高效地计算常微分方程的值。正如你在下一节中看到的，`odeint` 库为你提供了访问此类功能的途径。

*   **uBLAS：** 基本线性代数子程序库为高级线性代数库提供了 C++ 接口。uBLAS 可用于支持更复杂的矩阵相关代码以及方程组的求解。

*   **多维数组：** 许多应用在 3D 动画、天气预报等领域工作时需要使用多维数组。多维数组库为创建和操作可使用多个索引进行索引的数组提供了简便的接口。

*   **管理文件和目录：** `<filesystem>` 头文件包含一组可用于管理文件和目录的模板。它处理不同的操作系统，因此你无需依赖特定于系统的库来执行常见的基于文件的操作。

> **注意**
>
> `filesystem` 库在 C++17 版本中已成为 C++ 标准库的一部分。以前，filesystem 是 Boost 库的一部分，需要它才能访问此功能。但是，你仍然可以使用 Boost 来访问此库，这使得它可移植到为早期编译器编写的代码。

Boost 库包含大量用于 C++ 开发的有用库，包括前面列出的那些。在其当前版本中，有 136 个库涵盖了现代编程所需的所有类型的任务。表 15-1 列出了 Boost 项目库中包含的一些常用库，并对其用法进行了简要说明。

表 15-1 常用 Boost 库列表

| 库 | 描述 |
| --- | --- |
| `odeint` | 实现求解常微分方程的算法。 |
| `filesystem` | 一组以独立于操作系统的方式操作文件和目录的类。 |
| `Multi-array` | 提供多维数组；对科学计算代码很有用。 |
| `MPI` | 实现消息传递接口，这是一种并行处理的标准。 |
| `Math` | 一组标准库中未包含的数学函数。 |
| `Graph` | 一个扩展 STL 并提供处理图的容器和算法的库。 |
| `Functional` | 提供简化函数式编程技术的模板。 |
| `Algorithm` | 一组扩展 STL 中 algorithm 头文件的通用算法。 |
| `uBLAS` | BLAS 的现代 C++ 实现。 |
| `Variant` | 一个安全存储联合容器的容器，能够存储不同的数据类型。 |
| `Sort` | 使用模板实现多种高性能排序策略。 |
| `Regex` | 为 C++ 提供正则表达式支持。 |
| `Python` | 一组允许 Python 和 C++ 代码交互的模板和类。 |

### 安装 Boost

使用 Boost 库的第一步是在你的机器上安装它们。作为一个开源库，Boost 包可通过网络获取，并在多个网站上设有镜像。该库的官方网站在 `www.boost.org`，你可以在那里找到在多种架构和操作系统上安装 Boost 的说明。

安装 Boost 最常见的方法是下载包含头文件和源文件的压缩文件。解压文件后，你可以使用提供的主安装脚本 `bootstrap.sh` 来构建软件并将其安装到本地磁盘上的所需路径。

另一种安装 Boost 库的方法是使用第三方安装程序或包管理器。例如，如果你使用 Linux，可以使用本地包管理器（如 Debian 系统上的 `dpkg`）将 Boost 作为包安装。在 Windows 系统上，你也可以安装 Cygwin，它包含一个包管理器，其中包含几个常见的 C++ 编程包，包括 Boost 库。

从源代码安装也很容易。你只需将源文件解压到一个位置，然后将该目录用作编译过程的包含路径即可。Boost 的一个优点是大多数库都是作为头文件实现的（这对于大多数 STL 也是如此）。因此，无需任何编译。然而，少数库需要一个编译步骤，可以使用 `bootstrap` 脚本执行。如果你需要使用以下库之一，则需要构建步骤：

*   `Boost.Filesystem`

*   `Boost.IOStreams`

*   `Boost.ProgramOptions`

*   `Boost.Python`

*   `Boost.Regex`

*   `Boost.Serialization`

*   `Boost.Signals`

*   `Boost.Thread`

*   `Boost.Wave`

Boost 库是使用名为 `bjam` 的 C++ 构建系统构建的。构建脚本会尝试在你的机器上找到 `bjam` 或构建它。你也可以从位于 `boost.org/build` 的二进制发行版中下载 `bjam`。

在接下来的几节中，你将看到如何使用 Boost 提供的几个库。首先，你将看到如何使用 `odeint` 库求解常微分方程。

### 使用 Boost 求解常微分方程

在上一章中，你了解了如何使用 C++ 代码直接实现常微分方程。由于期权定义和表示的方式，常微分方程模型在金融算法设计中自然出现。因此，能够快速实现此类方法对于量化软件开发人员来说是一个巨大的优势。此外，重用已经过审查和彻底测试的常微分方程实现要容易得多，特别是考虑到在许多情况下数值误差难以捕捉。

Boost 库的组件之一，即 `odeint` 库，专门处理常微分方程。使用 `odeint`，你可以更轻松地创建代码来积分常微分方程，并从多种不同的算法策略中进行选择。图 15-1 显示了 `odeint` 网站当前页面的截图，其代码仓库就托管在此。

![Odeint 网站主页的截图。它包含描述性段落。左侧列出了诸如主页、性能、示例、亮点、下载、资源、文档和反馈等选项列表。](img/371837_3_En_15_Fig1_HTML.jpg)

图 15-1 odeint 库的网站，你可以在此下载其最新版本

表 15-2 快速列出了使用 `odeint` 时可用的积分技术。其中一些技术已在上一章讨论过。其他则是知名算法的变体，可以在特定应用中提供性能优势。

表 15-2 使用 odeint 时可用的积分技术列表

| 类名 | 描述 |
| --- | --- |
| `Euler` | 用于求解常微分方程的原始欧拉算法。 |
| `runge_kutta4` | 使用四阶近似的龙格-库塔方法。 |
| `runge_kutta_cash_karp54` | 龙格-库塔方法。 |
| `runge_kutta_fehlberg78` | 使用费尔伯格算法的龙格-库塔变体。 |
| `adams_moulton` | 一种用于求解常微分方程的多步算法。 |
| `dense_output_runge_kutta` | 使用密集输出的龙格-库塔实现。 |
| `bulirsch_stoer` | 基于 Bulirsch-Stoer 算法，在求解复杂常微分方程时提供更高精度。 |
| `implicit_euler` | 欧拉算法的一种变体，其中方程以隐式形式给出，需要使用相关的雅可比矩阵。 |

# odeint 库与 QuantLib 库的使用示例

odeint 库中提供的算法被实现为独立的模板类。每个类对应一个算法或算法概念。odeint 库包含一组积分方法，可以使用提供的模板进行参数化。这些模板使得通过组合给定的算法和概念来使用不同的策略成为可能。

odeint 中可用的基本策略类类型之一是步进器。步进器用于在给定常微分方程的解空间中导航。这是一个重要的概念，因为常微分方程是交互式求解的，步长和方向决定了特定求解策略的行为方式。根据所使用的步进策略类型，生成的算法可以执行更快或更精确的计算。以下是 odeint 提供的已知步进器类型：

*   `runge_kutta4`

*   `euler`

*   `runge_kutta_cash_karp54`

*   `runge_kutta_dopri5`

*   `runge_kutta_fehlberg78`

*   `modified_midpoint`

*   `rosenbrock4`

### 求解一个简单的常微分方程

在本节中，你将看到如何使用前面描述的概念来求解一个标准形式的简单常微分方程，其形式如下：

![$$ {y}^{\prime }=f\left(x,y\right) $$](img/371837_3_En_15_Chapter_TeX_Equa.png)

这里，`y` 是 `x` 的函数，`y'` 是 `y` 的一阶导数，而 `f(x, y)` 是一个可能同时依赖于 `x` 和 `y` 的通用方程。

要使用 odeint，第一步是包含包含此库的主头文件，使用：

```
#include 
```

要求解任何常微分方程，首先需要确定系统的 `f(x, y)` 部分，即常微分方程方程的右侧。在此示例中，你将求解简单方程：

![$$ {y}^{\prime }=\frac{3}{2.5\kern0.5em {x}²}+\frac{y}{3/2\;x} $$](img/371837_3_En_15_Chapter_TeX_Equb.png)

这通过以下代码片段完成：

```
#include "boosttest.hpp"
#include 
#include 
#include 
//
// 这是常微分方程右侧的方程   y' = f(x,y)
// 它在算法的内部步骤中进行评估。
//
auto right_side_equation(double y, double &dydx, double x) -> void
{
dydx = 3.0/(2.5*x*x) + y/(1.5*x);
}
```

odeint 算法的一个可选特性是使用观察器。观察器是一个函数，可用于检查算法的每一步。利用这些信息，你可以记录解的进展，或者在必要时执行更复杂的分析。在此示例中，观察器仅打印输出，稍后将用于绘制解的收敛情况。

```
// 此函数仅打印交互式求解步骤的当前值。
void write_cout( const double &x , const double t )
{
cout << t << '\t' << x << endl;
}
```

接下来，你需要定义步进器算法。在这种情况下，选择了 `runge_kutta_dopri5`，这是一种基于龙格-库塔方法的基本步进器。这可以通过一个简单的 `typedef` 来定义 `stepper_type` 来完成。

```
// 基于龙格-库塔算法的步进器。
// 使用的 state_type 是 'double'
typedef runge_kutta_dopri5 stepper_type;
```

最后，主函数用于在给定的初始条件下积分常微分方程。该任务由 `integrate_adaptive` 函数执行，该函数将步进器、常微分方程定义方程、状态和步长参数以及一个打印中间结果的函数作为参数。

```
// 这用于求解前面描述的常微分方程，初始条件为 x(1) = 0。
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
cout << " 过程在 "  << n << " 步后完成 \n";
return 0;
}
```

我运行了这段代码，并使用观察器函数的输出来绘制常微分方程求解器找到的结果的收敛情况。图 15-2 中显示的图表展示了当你在解空间中从 `1.0` 移动到 `10.0` 时，解值如何变化。

![](img/371837_3_En_15_Fig2_HTML.png)

常微分方程值相对于步进值的折线图。线条从 (1, 0) 到 (10, 3.25) 呈上升趋势。数据为估计值。

图 15-2

来自 odeint 库的 `integrate_adaptive` 函数的结果

### 使用 Boost 创建直方图

Boost 的另一个有用应用是创建支持代码，例如直方图。直方图在金融应用中是一种有用的图表，用于显示时间序列中每个特定值的出现频率。例如，这可以应用于期权分析包中的标的资产价格。

Boost 库通过 `histogram.hpp` 模板头文件及其声明的类和函数来支持直方图的使用。`histogram` 类是 Boost 为此目的提供的主要数据类型。让我们考虑这个类的一个示例应用：

```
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
// 1D histograms are rendered as an ASCII drawing
std::cout << h1;
return 0;
}
```

在这个示例应用中，导入了 `boost/histogram` 头文件以提供所需的类和模板定义。该类在 `main` 函数中使用。`make_histogram` 函数用于使用默认值以及传入的参数实例化一个直方图类。

示例中指定的参数确定直方图的轴是规则的，有五个分区（区间），从值 -1.0 开始，延伸到值 1.0。然后，向直方图类维护的一些区间中添加了几个值。

执行 main 函数时，可以看到此示例代码的输出，如图 15-3 所示。

![](img/371837_3_En_15_Fig3_HTML.jpg)

一张 C++ 程序输出的截图显示了一个直方图。水平图表由左侧的一系列坐标轴组成。水平的双虚线代表趋势。

图 15-3

直方图示例的输出

## QuantLib 库

用于量化金融和期权分析的第二个库示例是 QuantLib 库。QuantLib 是一个成熟的 C++ 量化代码库。该库已经过许多开发者的测试和使用，这意味着你可以利用创建和测试算法所付出的辛勤工作。

作为一个开源项目，QuantLib 是免费的，任何人都可以通过下载和构建源代码来使用它。该项目也接受贡献的代码，这意味着许多人可以修复错误并参与库的改进。

QuantLib 包含各种各样的类，这些类简化了金融量化算法中某些必要的任务。QuantLib 涵盖的几个领域如下：

*   **日期处理：** 许多期权和衍生品分析算法都基于日期。因此，关于交易日、节假日和其他特定日历事件的准确信息对于此类算法的正确结果非常重要。QuantLib 提供了许多类，这些类封装了金融应用中数据处理所需的概念。

*   **设计模式：** QuantLib 库在遵循成熟的设计模式方面投入了大量精力。大多数算法都使用设计模式，使其更易于理解和维护。因此，QuantLib 拥有常见设计模式的丰富实现，包括单例模式、观察者模式、组合模式等。

*   **蒙特卡洛方法：** QuantLib 提供的几个类用于简化蒙特卡洛方法的实现。例如，这些类使得更容易创建金融工具的随机路径，以及基于布朗运动的类似模型。

*   **定价引擎：** QuantLib 涵盖的另一个领域是期权和衍生品的高效定价引擎的实现。该库提供了几种期权定价技术，这些技术被精心封装到 C++ 类中。这些定价引擎包括障碍期权引擎、亚式期权引擎、篮子期权引擎和普通期权引擎。

*   **优化器：** 金融应用中经常使用的另一个工具是优化引擎。QuantLib 库包含一些专门用于常见优化策略的类。使用此类优化算法，可以快速解决复杂问题，其目标是找到给定函数的最小值或最大值。

在本节的剩余部分，你将看到一些使用 QuantLib 类的示例。你将学习如何使用该库中一些主要的类，并将它们集成到你的应用程序中。

# 安装QuantLib

在 macOS 计算机上，你可以使用 brew 包管理器通过以下命令轻松安装 QuantLib：
`brew install quantlib`

## 处理日期

金融算法中最常见的任务之一是正确处理日期。你在第 3 章中看到，有几种方法可以存储和转换以日期形式存储的值。QuantLib 库试图通过引入精心设计的日期和时间类来简化其中一些任务。

在金融应用中使用日期时，管理节假日是最困难的问题之一。由于交易日数量构成计算的一部分，因此在计算期权价格时，精确表示日期区间，并考虑其中哪些天是交易日，变得非常重要。

首先，让我们考虑如何使用 QuantLib 提供的 `Date` 类，以及在该类上定义的一些基本操作。构造 `Date` 类型对象的基本方法是以“日-月-年”格式传递所需的日期。示例如下：
```
Date date1(10, Month::April, 2010);
```
这将创建一个表示 2010 年 4 月 10 日的日期。现在，使用以这种方式创建的日期，可以使用 QuantLib 重载的运算符执行加法或减法等操作。
```
void testDates()
{
Date date(10, Month::April, 2010);
cout << "原始日期: " << date << endl;
date += 2 * Days;
cout << "2 天后: " << date << endl;
date += 3 * Months;
cout << "3 个月后: " << date << endl;
}
```
在这段代码中，运算符分别用于向原始日期添加两天和三个月的时间段。`Days` 和 `Months` 标识符是简单的数据类型，它们简洁地表示一个时间段，可用于简化区间的处理。

日期的另一个简单操作是递增和递减。这允许你快速找到序列中的下一天或前一天，而无需检查这些日期是否发生在不同的月份或年份。以下代码展示了其工作原理的示例：
```
void nextAndPreviousDay()
{
Date date(28, Month::February, 2010);
cout << "原始日期: " << date << endl;
date++;
cout << "下一天: " << date << endl;
date--;
cout << "前一天: " << date << endl;
}
```
还提供了其他工具来回答与日期相关的常见问题。例如，`Date` 类的成员函数用于确定特定日期是否在闰年、是否在月末，或者该日期是否是工作日。下一节的代码对这些进行了举例说明。

## 使用日历

日期处理中另一个容易引起混淆的方面是处理当地节假日。每个国家都有由节假日决定的非交易日，这些节假日也会根据其所在的年份而变化。为了解决这些问题，QuantLib 提供了一组 `Calendar` 对象。这些日历是本地化的，可用于判断特定日期是否为节假日。

以下示例展示了如何在典型的 C++ 应用程序中使用 `Calendar` 类：
```
auto useCalendar() -> void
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
`useCalendar` 函数的第一行展示了如何为特定区域创建一个新的日历。在这个例子中，该日历对应美国，特别是纽约证券交易所。

加载此日历后，就可以回答关于美国日期的许多问题。例如，接下来的几行展示了如何使用 `holidayList` 函数列出所有节假日。该函数接收日历以及所需的开始和结束日期作为参数。结果是一个包含给定时间段内所有节假日的容器。

接下来的几行展示了如何使用 QuantLib 的 `Calendar` 对象来回答一些与星期和月份相关的常见问题。第一个调用是 `isBusinessDay`，如果给定日期是工作日（在大多数市场中通常是周一至周五），则返回 true。第二个成员函数是 `isHoliday`，仅当给定日期是节假日时才返回 true。

最后，你可以看到成员函数 `isEndOfMonth` 的示例。如果给定日期是月末，此函数返回 true，这在某些类型的金融合约中可能是一个重要日期。

`Calendar` 类的另一个有趣特性是你可以创建和管理自己的日历。当为库尚未覆盖的国家编写代码，或者你在使用不同日历的特定机构或市场工作时，这非常必要。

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
此函数首先基于美国日历创建一个新的日历对象，更具体地说是使用纽约证券交易所的节假日列表。然后，该函数继续修改原始日历，移除一个常见节假日并添加另一个，以使节假日数量保持不变。代码还会将 2016 年的节假日列表打印到标准输出。最后，`createNewCalendar` 函数将新创建的日历作为结果返回。

QuantLib 提供的 `Calendar` 类的另一个重要功能是能够确定两个日期之间的交易日数量。这是通过 `businessDaysBetween` 成员函数完成的，该函数返回给定特定时间间隔内的工作日数量。一个简单的例子可以演示此函数的工作原理：
```
int getNumberOfDays(Date d1, Date d2)
{
Calendar usCal = UnitedStates(UnitedStates::NYSE);
int nDays = usCal.businessDaysBetween(d1, d2);
cout << " 时间间隔大小为 "  << nDays << endl;
return nDays;
}
```
一开始，`getNumberOfDays` 函数使用美国区域设置创建一个日历。下一步是确定两个给定日期之间的工作日数量。然后，该函数打印此差值的数值，并将其作为最终结果返回。

## 布莱克-舒尔斯方程的计算解决方案

QuantLib 的下一个示例直接与期权定价问题相关。期权定价的主要公式源自布莱克-舒尔斯微分方程。因此，拥有一个能够快速求解布莱克-舒尔斯模型的库至关重要，至少可以将其作为进一步分析的初始步骤。

QuantLib 提供了专门用于求解布莱克-舒尔斯模型的类。与可用于求解一般微分方程的其他 ODE 和 PDE 包（如上一节关于 boost 的内容所示）不同，QuantLib 的类专注于高效求解特定单一模型的技术。这产生了一个高度专业化的算法，可以依赖它来高效求解布莱克-舒尔斯模型。

要使用 QuantLib 提供的期权模型，你需要实例化两个类：
*   代表期权及其相关收益的类：QuantLib 为此提供了一组类。此类的一个示例是 `PlainVanillaPayoff`，它代表一个普通（香草）期权及其相关收益。
*   代表定价方法的类：此类封装了用于计算期权价格的算法。本示例关注代表布莱克-舒尔斯算法的类，名为 `BlackScholes` 计算器。

以下示例代码演示了这些类，其中包含一个执行计算的函数和一个相关的测试函数。

首先，你需要创建一个简单的存储区域，用于存储算法所需的信息。`BlackScholesParameters` 结构体用于此目的。该结构体包含以下字段：
*   标的资产的现货价格
*   所需期权的执行价格
*   当前利率

# Black-Scholes 模型的 C++ 实现

*   远期利率

*   标的资产的波动率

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

基于这些信息，可以使用 C++ 函数描述布莱克-舒尔斯定价方法的使用。该函数名为 `callBlackScholes`，它接收一个对 `BlackScholesParameters` 类型结构体的单一引用作为参数。

```cpp
void callBlackScholes(BlackScholesParameters  &bp)
{
    // 创建一个香草期权（标准期权类型）
    boost::shared_ptr<QuantLib::PlainVanillaPayoff>
        vanillaPut(new QuantLib::PlainVanillaPayoff(Option::Put,bp.K));
    // 计算贴现率
    double cur_disc = std::exp(-bp.rd  * bp.tau);  // 当前贴现率
    double for_disc = std::exp(-bp.rf  * bp.tau);  // 远期贴现率
    double stdev    = bp.vol * std::sqrt(bp.tau);  // 标准差
    BlackScholesCalculator putPricer(vanillaPut, bp.S0, for_disc, stdev, cur_disc);
    // 打印期权希腊字母
    cout << "value:" << putPricer.value() << endl;
    cout << "delta:" << putPricer.delta() << endl;
    cout << "gamma:" << putPricer.gamma() << endl;
    cout << "vega:"  << putPricer.vega(bp.tau)  << endl;
    cout << "theta:" << putPricer.theta(bp.tau) << endl;
    cout << "delta Fwd:" << putPricer.deltaForward() << endl;
    cout << "gamma Fwd:" << putPricer.gammaForward() << endl;
}
```

这段代码的工作方式如下。第一条指令是创建一个描述所需期权的新对象。这是通过实例化 `PlainVanillaPayoff` 类的对象来完成的，这表明新期权是普通香草类型（即标准期权）。传递的参数是期权类型（看涨或看跌）和执行价格。这两个参数决定了你所处理的期权类型，与当前市场特征无关。`PlainVanillaPayoff` 类型的对象存储在一个 `shared_ptr` 中，该指针自动管理对象的生命周期，在局部变量作用域结束时清理指针。

`callBlackScholes` 函数的下一部分初始化了使用期权定价器所需的一些参数。这些参数包括当前贴现率和远期贴现率，它们是通过指数变换从给定的利率计算得出的。另一个重要参数是标准差，它衡量标的资产的波动率。

一旦期权定价模型的参数准备就绪，你就可以实例化 `BlackScholesCalculator` 类，将描述期权的对象、当前价格以及前面讨论的其他参数作为参数传递进去。

使用 `BlackScholesCalculator` 类型的对象，你可以检索有关期权价格的重要信息。最重要的信息显然是期权在特定日期的价值，由成员函数 `value` 返回。期权希腊字母也提供了可用于做出期权决策的关键信息。`BlackScholesCalculator` 计算的希腊字母包括以下内容：

*   **Delta：** 表示价值相对于标的资产价格的边际变化

*   **Gamma：** 表示 Delta 相对于标的资产价格的边际变化

*   **Vega：** 表示价值相对于波动率变化的边际变化

*   **Theta：** 表示价值相对于剩余时间变化的边际变化

你可以使用一个函数来测试这段代码，该函数为每个参数使用一些常见值，并调用 `callBlackScholes` 函数。以下是一个示例：

```cpp
void testBlackScholes()
{
    BlackScholesParameters bp;
    bp.S0 = 95.0;     // 当前价格
    bp.K  = 100.0;    // 执行价格
    bp.rd = 0.026;    // 当前收益率
    bp.rf = 0.017;    // 远期收益率
    bp.tau= 0.62;     // tau（时间希腊字母）
    bp.vol= 0.193;    // 波动率
    callBlackScholes(bp);
}
```

### 创建 C++ 接口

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

```
double BlackScholesPricer::value() { return m_calc->value(); }
double BlackScholesPricer::delta() { return m_calc->delta(); }
double BlackScholesPricer::gamma() { return m_calc->gamma(); }
double BlackScholesPricer::theta() { return m_calc->theta(m_tau); }
double BlackScholesPricer::vega()  { return m_calc->vega(m_tau);  }
```

### 完整代码

清单 15-1 展示了 `BlackScholesPricer` 类。它演示了如何为 `QuantLib` 中的 Black-Scholes 组件创建接口。

```
#include 
#include 
//
// BlackScholesPricer 类为 QuantLib 定价器组件提供接口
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
清单 15-1
BlackScholesPricer.cpp 的实现文件
```

要编译此代码，你需要为你的平台安装 `QuantLib` 库，并将该库添加到项目中。例如，使用 `gcc` 编译器时，你需要使用 `–lQuantLib` 选项。

## 结论

使用优秀的库是高效软件开发的重要方面。金融代码，尤其是涉及期权和衍生品的代码，需要使用高效且经过充分测试的算法。因此，开发者熟悉能够简化开发过程的高质量库至关重要。

# 使用 boost 和 QuantLib 进行金融计算

## boost 库及其应用

在本章中，你了解了一些库，例如`boost`和`QuantLib`，它们已成功用于创建处理期权和其他衍生品的金融应用程序。第一个示例来自`boost`库，它包含几个使用现代C++特性的专用库。特别是`boost`库中包含的`odeint`库，可用于简化常微分方程（ODE）解的计算。

## QuantLib 库概述

金融软件社区中使用的另一个重要库是`QuantLib`。这个开源金融库提供了许多用现代高效C++实现的有用算法。你看到了`QuantLib`提供的一些常见实用程序的示例。最常见的类是用于日期处理的类。这些实用程序类可以处理业务日历、日期区间和序列，从而能够处理金融应用程序。

## 使用 QuantLib 进行建模

你还了解了如何使用`QuantLib`快速创建期权和衍生品模型。`BlackScholesCalculator`类封装了Black-Scholes模型的解。该模型是大多数可用于分析金融衍生品价格和价值变化的技术的基础。