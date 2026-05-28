# 13. 蒙特卡洛方法

在用于股票市场交易的程序设计技术中，蒙特卡洛模拟因其广泛的适用性和易于实现等特点而占有特殊地位。这些方法可用于实施市场分析策略，例如价格预测，或验证期权交易策略等。

蒙特卡洛方法的一大优势在于，它们无需解决复杂的数学模型和方程，就能用于研究复杂事件。通过利用随机数进行模拟的思想，蒙特卡洛方法提供了研究一大类事件的能力，而使用精确技术来分析这些事件原本会非常困难。

本章将介绍随机方法，以及如何将它们用作基于模拟的算法的一部分，应用于期权定价。以下是本章将涵盖的一些主题：

*   `随机数生成：` 生成随机数是创建利用随机行为的算法的基本步骤。蒙特卡洛方法需要使用有效的随机数生成程序，本章将对此进行讨论。
*   `概率分布：` 蒙特卡洛算法基于随机事件的属性。其中许多事件根据众所周知的概率分布发生。在 C++ 中，你可以根据许多流行的概率分布生成数字，你将学习到这一点。
*   `随机游走：` 随机游走是一种随机过程，其中某个量可以随机变化，向正方向或负方向变化的概率相等。这使得随机游走对于模拟金融市场中的价格以及模拟交易策略非常有用。
*   `用于期权定价的随机模型：` 随机游走的另一个应用是确定期权价格。如果你想避免使用更复杂的精确或近似模型（例如前一章描述的算法），那么为此目的使用随机方法会很有用。

## 蒙特卡洛方法简介

蒙特卡洛算法是一种使用随机数来模拟和研究复杂事件的计算程序。它基于这样一种思想：你可以借助计算机或其他生成随机数的技术，通过以不同方式多次重复某个事件来分析其结果。

蒙特卡洛方法背后的这种思想并不新鲜，自概率方法被研究以来就一直被使用。例如，一个众所周知的用于确定几何图形面积的随机化程序是向该图形投掷飞镖。过一段时间后，你可以统计落在图形内的飞镖百分比，并用该百分比来确定面积。

尽管蒙特卡洛方法很简单，但它们可能很耗时，并且需要大量的重复才能达到目标。然而，近年来快速计算机的发展使得在越来越多的情况下使用这些方法成为可能，使它们变得实用，并能够为那些难以进行显式数学分析的问题找到解决方案。

总的来说，蒙特卡洛方法已被用于解决难以进行直接观测的数学和计算问题。基于蒙特卡洛方法的算法使用模拟策略来确定通常作为多个领域（包括金融市场）中随机事件结果而出现的值。事实上，蒙特卡洛方法在金融领域的应用非常广泛。你会发现许多用于分析期权和衍生品的算法都利用了蒙特卡洛技术，例如：

*   `期权定价：` 可以使用随机化算法来确定期权和其他衍生品的价格。
*   `交易策略分析：` 蒙特卡洛方法可用于使用模拟价格测试不同的交易策略。这种分析非常宝贵，因为它允许你在大量独立于现有市场观测数据的数据上测试交易技术。
*   `债券及其他固定收益投资分析：` 债券及其衍生品与不同时间范围内的利率波动息息相关。研究债券行为的有效方法是构建随机模型并使用它们进行分析。
*   `投资组合分析：` 蒙特卡洛方法有用的另一个领域是研究投资组合。随机算法允许分析师改变对不同经济情景的风险敞口率，并尝试确定投资组合的最佳配置。

在接下来的几节中，你将首先学习使用 C++ 语言设计和实现蒙特卡洛算法所需的工具。你还将看到如何使用这些工具来分析期权及相关工具的示例。

## 随机数生成

首先讨论的主题是随机数生成。在数字计算机中无法实现真正的随机数，但有几种技术可以创建伪随机数序列。这些方法已通过标准 C++ 库提供，本节将对此进行介绍。

对于 C++ 程序员而言，随机数生成例程的主要来源是标准库提供的 `<random>` 头文件。利用这些函数，你可以生成经过充分测试且可通过简单接口访问的伪随机数。

学习标准库中随机数生成时，首先要了解生成器（generator）的概念。`生成器`可视为伪随机比特的来源，即一种能够返回均匀随机数的算法。C++ 库提供了少量可供程序员使用的生成器。以下是其中一些可用的生成器：

*   `梅森旋转算法：` 这是最流行的生成器之一。它基于一种算法，该算法使用梅森素数作为伪随机数序列的周期长度。梅森旋转算法被认为是通用随机数生成器中的佼佼者，并经常用于各类应用程序。
*   `线性同余引擎：` 该引擎基于一种传统算法，通过简单的加法、乘法和模运算来生成具有伪随机特性的数字。由于其高效性，当你需要快速生成随机数序列时，推荐使用此生成器。然而，已知线性同余算法生成的数字存在一定相关性。
*   `借位减法：` 这是标准库中用于生成随机数的另一种算法。该算法被称为滞后斐波那契法，它使用一个与著名斐波那契数列性质相似的数值序列。

这些生成器代表了生成随机数的三种最常见方式。科学文献中还提出了其他随机数生成技术。表 13-1 展示了一些最常用的随机数生成算法。

表 13-1 伪随机数生成算法

| 算法 | 描述 |
| --- | --- |
| 线性同余 | 使用模运算的传统方法。 |
| 逆同余 | 使用模乘法逆元来生成序列中的新元素。 |
| 梅森旋转算法 | 1997 年开发的方法；使用梅森素数生成随机数。 |
| WELL 生成器 | 全等分布长周期线性算法，基于二进制域上的运算应用。 |
| XorShift 生成器 | 使用异或运算生成新随机数的快速方法。 |
| 线性反馈移位 | 使用现有值序列上的线性函数来生成下一个随机数的方法。 |
| Park-Miller 生成器 | 一种线性同余生成器，在模运算下使用整数的乘法群。 |

C++ 随机数生成库的第二部分是引擎实例化（engine instantiations）的使用。这些实例化可视为通用算法的具体实现。例如，考虑梅森旋转算法引擎，它被实现为一个名为 `mersenne_twister_engine` 的模板。使用该引擎最简单的方法是应用一个实例化，例如 `minstd_rand`（最小标准伪随机数）生成器。这个特定的实例化由 C++ 标准定义为：

```
typedef linear_congruential_engine minstd_rand;
```

`linear_congruential_engine` 是标准库实现的常见随机生成器引擎。C++ 标准库中已知的引擎实例化列表见表 13-2。你可以选择其中一个实例化作为自己算法的生成器，也可以创建新的实例化。

表 13-2 标准库中可用的生成器实例化列表

| 生成器实例化 | 参数 |
| --- | --- |
| `default_random_engine` | 由库实现作为默认选项提供的随机引擎。 |
| `knuth_b` | 定义为 `typedef shuffle_order_engine <minstd_rand0,256> knuth_b;`。 |
| `minstd_rand` | 最小标准生成器；是 `linear_congruential_engine` 的一个实例化。 |
| `minstd_rand0` | 类似于前面描述的引擎，但具有特定参数。 |
| `mt19937` | 梅森旋转算法生成器。 |
| `mt19937_64` | 用于 64 位类型的梅森旋转算法生成器。 |
| `ranlux24` | 使用借位减法生成器，并返回使用 24 位表示的值。 |

**注意**

随机数生成器可以在标准库中自由实例化。然而，除非你非常了解每个生成器参数如何协同工作，否则通常不需要定义新的实例化。创建新的生成器通常需要仔细研究参数，因为它们基于该领域研究人员经过仔细分析后确定的统计特性。

生成器及其实例化可被视为伪随机比特的原始来源。一旦定义了来源，就可以根据给定的概率分布生成随机数，你将在下一节中看到这一点。

### 概率分布

概率分布是一族函数，用于定义随机过程的参数。例如，最简单的随机数分布是均匀分布，其中每个值在给定范围内以相等概率生成。均匀分布的一个特例是 `Uniform[0,1]`，其中每个数字在 0 到 1 的范围内以相等概率随机生成。

在自然事件的分析中，有少数几种概率分布出现得非常频繁。这些常见分布在随机分析的多个分支中已被研究，现在作为 C++ 标准库中 `<random>` 头文件的一部分提供。关于两种常见概率分布的示例，请参见图 13-1（展示了均值为 0、标准差为 1 的正态分布）、图 13-2（展示了均值为 1 的指数分布）以及图 13-3（展示了卡方分布）。

![../images/371837_2_En_13_Chapter/371837_2_En_13_Fig2_HTML.jpg](img/371837_2_En_13_Fig2_HTML.jpg)
图 13-2 由指数分布定义的概率，均值为 1

![../images/371837_2_En_13_Chapter/371837_2_En_13_Fig1_HTML.jpg](img/371837_2_En_13_Fig1_HTML.jpg)
图 13-1 由正态分布定义的概率，均值为 0，标准差为 1

考虑在特定范围内生成均匀随机整数的最常见情况。这可以通过使用 `std::uniform_int_distribution` 模板在标准库中轻松处理。该模板能够创建具有均匀分布的整数，由两个参数给出：初始值和最大值。以下是一个如何编写返回此类随机整数的函数的示例：

![../images/371837_2_En_13_Chapter/371837_2_En_13_Fig3_HTML.jpg](img/371837_2_En_13_Fig3_HTML.jpg)

图 13-3
由卡方分布定义的概率

```
#include 
#include 
using std::cout;
using std::endl;
std::default_random_engine generator;
int get_uniform_int(int max)
{
if (max  uint(0,max);
return uint(generator);
}
```

第一步是定义一个生成器，用作随机比特的来源。这是通过实例化一个引擎（在文件作用域内完成）来实现的。`std::default_random_engine` 是由编译器实现选择的默认生成器。除非你想为代码指定非常具体的生成器，否则它应该是一个合理的选择。

`get_uniform_int` 函数生成一个介于 0 和 `max` 之间的随机整数，其中 `max` 是传递给函数的参数。该函数首先检查参数是否有效，如果无效则抛出异常。然后，函数使用该参数创建一个 `uniform_int_distribution` 类型的对象。该对象接收两个定义分布的参数：最小值和最大值。然后使用生成的对象来生成随机数本身。

注意
传统的 C 和 C++ 代码曾依赖 `rand` 函数来生成随机整数。这种用法现已弃用，因为已知 `rand()` 中使用的算法存在弱点。特别是，使用表达式 (`rand() % N`) 在 0 到 N-1 范围内生成随机整数的想法已被证明是不可靠的。尽管这些数字对于大多数应用来说看起来足够随机，但当你尝试进行更复杂的统计分析时，它就会失效。

因此，使用随机数生成器和分布的步骤序列总结如下：

*   根据应用程序的需求，找到合适的随机引擎和相应的生成器。

*   根据你之前选择的随机引擎，选择一个生成器实例。如果你没有任何特定要求，可以使用 `default_random_engine`。

*   根据应用程序的需求，选择一个随机分布。一种常见的分布是均匀分布，它在给定范围内以相同概率生成数字。

*   创建一个由概率分布确定的类型的对象。在前面的示例中，你使用了 `uniform_int_distribution` 作为对象类型。

*   现在可以调用生成的对象来生成伪随机数，只需将生成器对象作为调用的唯一参数传递即可。这使得可以使用不同类型的生成器，或者更常见的是，使用为特定线程函数而使用的生成器。

### 使用常见概率分布

本节将展示几个常见概率分布的示例，以及如何在 C++ 中使用它们。如前所述，随机数可以根据不同的概率函数生成。这些函数族根据分布的参数和形状进行分组。

最简单的概率分布之一是伯努利分布。这是一类用于建模“是/否”场景的概率分布，即一个只有两种结果的事件。该分布的唯一参数是“是”结果的概率。这类模型最简单的例子是抛硬币，参数为 0.5，表示正面或反面的概率相等。

在接下来的代码示例中，函数 `coin_toss_experiment` 返回一个布尔值向量，表示一组公平抛硬币的结果。

```
#include 
#include 
#include 
using std::cout;
using std::endl;
using std::vector;
std::default_random_engine generator;
vector coin_toss_experiment(int num_experiments)
{
if (num_experiments  results;
for (int i=0; i<num_experiments; ++i)
{
results.push_back(bernoulli(generator));
}
return results;
}
```

在这段代码中，第一步是使用一个生成器，在本例中是在文件作用域内分配的 `std::default_random_engine`，因此它在应用程序的整个生命周期内都可用。`coin_toss_experiment` 函数首先检查参数 `num_experiments` 的有效性，该参数给出了此次随机实验的尝试次数。

然后，该函数从伯努利分布中分配一个新对象，参数为 0.5，表示“是/否”事件每一面发生的概率相等。接着在循环中生成随机值，其中 `bernoulli` 根据所需的分布行为返回布尔值。这些值存储在一个 `vector<bool>` 容器中。

另一种常用于建模自然事件的分布是*泊松分布*。这种分布通常出现在观察一段时间内发生的事件数量时，前提是这些事件相互独立。例如，在给定时间段内到达咖啡店的顾客数量可以建模为泊松分布。用于建模此类事件概率分布的数学表达式如下：

![$$ p(k)=\frac{\lambda^k{e}^{-k}}{k!} $$](img/371837_2_En_13_Chapter_TeX_Equa.png)

这里，*k* 是观察到的事件数量，λ 是决定实验结果的参数，可以解释为在给定时间段内发生事件的平均数量。

在 C++ 标准库中，泊松分布通过 `std::poisson_distribution` 模板提供。该分布的参数是均值，通常用数学变量 λ 表示，如上式所示。

以下是一个可用于分析特定商店在某个时间段内顾客购买数量的示例。例如，金融分析师在研究特定企业的购买模式时会进行此类研究。代码定义了一个名为 `num_customers_experiment` 的函数：

```
#include 
#include 
#include 
using std::cout;
using std::endl;
using std::vector;
vector num_customers_experiment(double mean, int max, int ntries)
{
std::default_random_engine generator;
vector occurrences(max, 0);
std::poisson_distribution poisson(mean);
for (int i=0; i<ntries; ++i)
{
int result = poisson(generator);
if (result < max) {
occurrences[result] ++;
}
}
return occurrences;
}
```

`num_customers_experiment` 函数可以基于泊松分布生成一系列随机值，并返回这些值的直方图，即对于每个值，返回该值被观察到的次数。

该算法与之前看到的伯努利分布类似。第一部分用于定义随机生成器，并创建一个 `std::poisson_distribution` 类型的对象。传递的参数代表分布的均值。

算法中的 `for` 循环用于构建直方图。每一步都会根据泊松分布生成一个数字。然后，如果生成的数字小于参数 `max`，则 `occurrences` 列表中该值对应的计数增加。

`num_customers_experiment` 函数在接下来的代码片段中被用于打印计算结果。这些数字已被保存并用于创建图 13-4 中显示的图表，该图展示了 0 到 20 之间的观测值以及 200 次试验中对应的观测次数。

![../images/371837_2_En_13_Chapter/371837_2_En_13_Fig4_HTML.jpg](img/371837_2_En_13_Fig4_HTML.jpg)

图 13-4
函数 `num_customers_experiment` 返回数据的直方图

```
int test_experiment()
{
auto data = num_customers_experiment(10.5, 20, 200);
for (int i=0; i<int(data.size()); ++i)
{
cout << " event " << i << " occurred "  << data[i] << " times" << endl;
}
}
```

下一个示例展示了如何生成和使用来自正态分布的随机值。正态分布，也称为高斯分布，是用于建模现实世界数据的最常见概率分布之一。它被用于数据分析领域，范围从药物设计到社会学。正态分布表示在群体中自然测量的值的分布。例如，生活在特定地理区域的人的身高遵循正态分布。

正态分布的钟形概率图由高斯方程确定，该方程以随机变量的均值和标准差作为参数。方程如下：

![$$ p(x)=\frac{1}{\sigma \sqrt{2\pi }}\exp \left(-\frac{{\left(x-\mu \right)}²}{2{\sigma}²}\right) $$](img/371837_2_En_13_Chapter_TeX_Equb.png)

在这个方程中，*μ* 是这些数字的均值，*σ* 是标准差，它是这些随机值变异性的度量。

在下面的代码示例中，您将看到如何生成遵循正态分布的数字。`get_normal_observations` 函数根据参数 `mean` 和 `stdev` 返回一个按照正态分布生成的数字列表。

```
#include
#include
#include
#include
using std::cout;
using std::endl;
using std::vector;
vector get_normal_observations(int n, double mean, double stdev)
{
std::default_random_engine generator;
vector values;
std::normal_distribution normaldist(mean, stdev);
for (int i=0; i<n; ++i)
{
values.push_back(normaldist(generator));
}
return values;
}
```

下一个函数 `test_normal` 可用于验证此代码的正确性。该函数的思路是使用生成的值，以便创建正态分布数据的直方图。算法的第一步是调用 `get_normal_observations` 函数并保存返回的数据。下一步是获取关于接收数据的一些信息，例如最小值和最大值。这是通过 `std::minmax_element` 函数完成的，该函数返回一对迭代器，指向给定范围内的最小值和最大值。

该算法创建一个向量，其元素对应于“区间”，即记录每个观测值的较小范围。每个此类区间的大小存储为变量 `h`。然后，第一个循环确定每个此类范围内的元素数量，以便计算直方图。

第二个循环负责打印直方图的结果。每个值都与其对应范围的起始点一起打印。

```
void test_normal()
{
vector nv = get_normal_observations(1000, 8, 2);
auto res = std::minmax_element(nv.begin(), nv.end());
double min = *(res.first);
double max = *(res.second);
int N = 100;
double h = (max - min)/double(N);
vector values(N, 0);
for (int i=0; i<int(nv.size()); ++i)
{
double v = nv[i];
int pos = int((v - min) / h);
if (pos == N) pos--; // 避免最高元素
values[pos]++;
}
for (int i=0; i<N; ++i)
{
cout << min + (i*h) << " " << values[i] << endl;
}
}
```

通过这种方式生成的值已绘制成图，并显示在图 13-5 中。横轴代表每次观测的值，纵轴代表每个观测值出现的次数。

![../images/371837_2_En_13_Chapter/371837_2_En_13_Fig5_HTML.jpg](img/371837_2_En_13_Fig5_HTML.jpg)

图 13-5

使用均值为 8 的正态分布观测到的值直方图

## 创建随机游走

随机过程在金融领域的主要应用之一是研究价格在随机变化下的波动。这种随机过程被称为随机游走，因为它意味着随着时间的推移，变化是随机发生的。随机游走模型可用于模拟市场条件，并研究交易策略、投资组合以及市场参与者的行为。在本节中，你将了解如何使用 C++ 提供的一些功能来创建一个简单的随机游走。

随机游走可以通过一些简单的规则来设计，这些规则决定了价格的波动。请注意，具体使用的规则取决于你需要模拟的市场类型以及需要复制的具体条件。在本例中，我将使用一些计算命令来简化任务；该框架可以轻松扩展以实现更复杂的场景。

随机游走从一个作为算法参数给出的初始价格开始。在每一步中，随机游走有三种可能性：

*   价格下跌，概率为 1/3。
*   价格上涨，概率也为 1/3。
*   价格保持不变。

涨跌幅度由一个名为 `stepSize` 的参数给出。

这些规则在 `RandomWalkModel` 类中实现。该类有一个接口，暴露了两个成员函数。`getWalk` 返回一个包含随机游走中一系列步骤的向量。

```
//
//  RandomWalk.hpp
#ifndef RandomWalk_hpp
#define RandomWalk_hpp
#include
// 用于价格模拟的简单随机游走
class RandomWalkModel {
public:
RandomWalkModel(int size, double start, double step);
RandomWalkModel(const RandomWalkModel &p);
~RandomWalkModel();
RandomWalkModel &operator=(const RandomWalkModel &p);
std::vector getWalk();
private:
int random_integer(int max);
int m_numSteps;      // 步数
double m_stepSize;   // 每一步的大小（百分比）
double m_startPrice; // 起始价格
} ;
#endif /* defined(__FinancialSamples__RandomWalk__) */
```

类接口还包含以下成员变量：

*   步数 `m_numSteps`，决定了随机游走的步数（时间）。
*   初始价格由成员变量 `m_stepSize` 定义。
*   起始价格由成员变量 `m_startPrice` 定义。

这些成员变量在 `RandomWalkModel` 的构造函数中初始化，如下代码清单所示：

```
//
//  RandomWalk.cpp
#include "RandomWalk.hpp"
#include
#include
#include
using std::vector;
using std::cout;
using std::endl;
std::default_random_engine engine;
RandomWalkModel::RandomWalkModel(int size, double start, double step)
: m_numSteps(size),
m_stepSize(step),
m_startPrice(start)
{
}
RandomWalkModel::RandomWalkModel(const RandomWalkModel &p)
: m_numSteps(p.m_numSteps),
m_stepSize(p.m_stepSize),
m_startPrice(p.m_startPrice)
{
}
RandomWalkModel::~RandomWalkModel()
{
}
RandomWalkModel &RandomWalkModel::operator=(const RandomWalkModel &p)
{
if (this != &p)
{
m_numSteps = p.m_numSteps;
m_stepSize = p.m_stepSize;
m_startPrice = p.m_startPrice;
}
return *this;
}
```

此代码所需的随机数通过 `random_integer` 成员函数生成。该函数仅使用标准库随机数生成器 `std::default_random_engine`。它还使用 `std::uniform_distribution` 模板类提供的返回整数值的均匀分布。

```
int RandomWalkModel::random_integer(int max)
{
std::uniform_int_distribution unif(0, max);
return unif(engine);
}
```

随机游走序列由成员函数 `getWalk` 生成。该算法有一个单循环，根据 `m_numSteps` 变量重复生成价格。在循环内部，代码选择一个介于 0 和 2 之间的随机整数。根据结果，代码决定增加、减少或保持价格不变。然后将每个价格添加到一个向量中，并在函数末尾返回该向量。

```
std::vector RandomWalkModel::getWalk()
{
vector walk;
double prev = m_startPrice;
for (int i=0; i<m_numSteps; ++i)
{
int r = random_integer(3);
cout << r << endl;
double val = prev;
if (r == 0) val += (m_stepSize * val);
else if (r == 1) val -= (m_stepSize * val);
walk.push_back(val);
prev = val;
}
return walk;
}
```

此代码可以使用 `test_random_walk` 函数进行测试。该函数简单地创建一个 `RandomWalkModel` 对象，包含 200 步，起始价格为 30 美元，步长为 0.01 美元。

```
int test_random_walk()
{
    RandomWalkModel rw(200, 30, 0.01);
    vector walk = rw.getWalk();
    for (int i=0; i<walk.size(); ++i)
    {
        cout << ", " << walk[i];
    }
    cout << endl;
    return 0;
}
```

由 `test_random_walk` 函数生成的随机游走数据已被保存，我利用这些数据绘制了结果图，如图 13-6 所示。请注意，尽管这个模型非常简单，但结果与市场中观察到的现象并无太大差异。利用这种合成数据，你可以测试交易策略，并确定它们在此类随机场景中是否有利可图。

![../images/371837_2_En_13_Chapter/371837_2_En_13_Fig6_HTML.jpg](img/371837_2_En_13_Fig6_HTML.jpg)

图 13-6

由 `RandomWalkModel` 类生成的随机游走，起始价格为 30 美元

## 结论

在本章中，我介绍了一些蒙特卡洛技术的示例，这些技术可以通过模拟随机事件来解决复杂问题。这些方法基于使用伪随机值作为事件概率分析的工具。此类模型还支持复杂数学模型的模拟，包括股票价格的演变，以及其期权和相关衍生工具。

在前面的章节中，你了解了蒙特卡洛方法的基本构建块。首先，你学习了如何使用 C++ 标准库生成伪随机数。随机数也可以根据预定义的概率分布生成。C++ 标准库包含一些最著名的概率分布，这使得将这些功能集成到用户应用程序中变得容易。

你还看到了如何实现一个简单的随机游走模型。在随机游走中，值会以小幅增量向负方向或正方向变化。随机游走模型可用于分析多种金融工具，从固定收益工具到股票和衍生品。

下一章将介绍其他常用的库函数和类，这些函数和类通常用于分析和开发期权及衍生品的解决方案。