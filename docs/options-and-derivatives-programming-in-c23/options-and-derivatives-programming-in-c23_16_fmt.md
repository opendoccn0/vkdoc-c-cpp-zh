# 16. 信用衍生品

信用衍生品是一种旨在降低信用风险的金融合约——即与商业对手方签订合约所带来的违约风险。这类衍生品在过去十年中变得越来越流行，因为它们允许对复杂的金融头寸进行对冲，即使是在主流市场未覆盖的行业也是如此。

作为一名金融软件工程师，你感兴趣的是使用编程代码来建模和分析此类信用衍生品合约。运用前几章中开发的一些方法，就可以编写出简化此类衍生工具定价和评估的应用程序。特别是，信用衍生品可以使用一些已经讨论过的用于期权分析的相同工具来建模。

在本章中，你将学习如何创建可用于信用衍生品合约量化分析的 C++ 代码。以下是讨论的一些主题：

*   **信用衍生品的一般概念：** 对什么是信用衍生品以及市场上常用的主要衍生品类型进行一般性阐述。

*   **问题建模：** 如何对信用衍生品领域出现的问题进行建模。我将举例说明如何使用之前用于标准期权的工具来对此类衍生品进行建模。

*   **障碍期权：** 你将了解障碍期权以及如何使用它们来计算大类信用衍生品的价格。你还将看到如何在 C++ 中处理障碍期权的编码示例。

*   **使用 QuantLib 处理信用衍生品：** 你将找到一个完整的示例，说明如何使用 QuantLib 中包含的金融类来实现与衍生品相关的 C++ 代码。我将介绍 `CDSSolver` 类，它实现了一种基于障碍期权的衍生品定价策略。

## 信用衍生品简介

信用衍生品是一种保护参与者免受信用风险的金融合约。在绝大多数情况下，信用风险指的是交易对手的违约风险（或无法通过其他方式付款的风险）。例如，考虑一家公司创建了一项由保险合同支持的金融业务。如果该保险合同由第三方提供，则存在破产风险。该合约的参与者希望防范违约的可能性，因此公司可以创建一种信用衍生品，如果交易对手破产，该衍生品将支付一笔可观的金额。此类合约与另一个第三方签订，如果发生破产，该第三方将进行支付。

信用衍生品可以根据几个类别进行分类，这些类别考虑了合约的结构以及合约的参与者。以下是市场上交易的一些最常见的信用衍生品类型：

*   **CDO（债务抵押债券）：** `CDO` 是一种信用衍生品，其支付的债务基于某些基础资产进行抵押。这种抵押过程创建了一个分级系统，其中多个付款人根据其信用风险被汇集和评级。因此，金融公司可以出售不同等级的产品，从最高信用等级（AAA）到代表更高违约风险的较低等级（例如，B+）。

*   **CDS（信用违约互换）：** `CDS` 允许公司保护自己免受主要市场参与者的违约风险。`CDS` 的买方在一个预定义的时间段内进行一次或多次付款。如果所覆盖的资产发生违约，`CDS` 买方有权因该信用事件获得补偿。

*   **信用违约期权：** 信用违约期权类似于期权合约，但其标的物对应于你寻求保护的信用违约风险。

*   **CDN（信用联结票据）：** `CDN` 是一种金融工具，允许将特定类型的信用风险转移给其他投资者。通常，这些票据被构建为低风险资产的债券，如果目标机构违约，则用于支付债权人。

*   **CMCDS（恒定期限 CDS）：** `CMCDS` 的工作原理与 `CDS` 类似，但在发生违约时收到的赔付金额方面有不同的规则。对于 `CMCDS`，赔付金额根据合约参与者之间确定的考量因素而变化。例如，赔付金额可能根据特定的利率指数来确定。

*   **总收益互换：** 此类衍生品用于根据预定义的合约在两个机构之间转移财务结果。买方进行一次或多次付款，同时期望收到特定投资的总收益作为回报。这使得一些机构，如对冲基金，能够在第二个实体的帮助下获得复杂金融投资的回报，该实体在覆盖期结束时转移财务收益。

## 建模信用衍生品

正如你在上一节中所看到的，信用衍生品涵盖了大量的金融产品，它们的共同点是将信用风险从一个实体转移到另一个实体。这使得为如此广泛的金融工具类别提出通用模型变得困难。在本节中，你将看到一些应用于几种常见信用衍生品类别的 C++ 模型示例。

为信用衍生品创建有效代码的第一步是为这类证券建立一个计算机模型。鉴于信用衍生品合约的多样性，拥有一个合适的模型变得更加重要，这样其他算法就可以应用于这类证券，而无需理解每种信用衍生品的内部复杂性。

作为第一步，你可以定义一个简单的类，用于存储和操作对应于信用违约互换的数据。该类中的字段代表了定义 `CDS` 合约的特征值。这些值如下：

*   **名义本金：** 代表合约所涵盖头寸的总价值。由于衍生品合约允许杠杆，名义本金通常大于应付款项。

*   **利差：** `CDS` 买方支付的价值。它可以按特定时间表支付，也可以一次性支付。

*   **时间段：** 定义 `CDS` 有效的时间段。

*   **违约时支付：** 一个布尔值，决定是否应在信用违约时进行赔付。

*   **是否多头：** 一个布尔值，如果合约正在被买入则为真，如果合约正在被卖出则为假。

在接下来的几节中，你将看到如何使用量化金融中采用的标准技术，利用这些信息来建模 `CDS` 合约。特别是，我将讨论如何使用障碍期权的概念来分析此类衍生品。你还将看到如何计算此类障碍期权的价格。

## 使用障碍期权

在本节中，我将讨论如何运用一种常用于衍生品（包括信用衍生品）定价的技术。为简化讨论，我采用金融衍生品最基本的结构，这样你就不必担心复杂的合约问题。不过，本节描述的障碍技术可以扩展应用于解决一大类常见的交易衍生品。

理解求解方法的第一步是定义障碍期权。*障碍期权*是一种特殊类型的衍生品，其支付发生在特定价格水平（即*障碍*）被触及之时。这使其与普通期权不同，因为普通期权的支付取决于标的资产高于或低于某个阈值的程度。而对于障碍期权，支付仅在障碍被触及时才发生。

障碍期权作为信用衍生品的简单模型效果很好，因为信用事件通常被定义为特定的障碍。例如，如果信用事件是公司破产，那么需要被触及的障碍就是公司资产与负债之间的差额。当该障碍被突破时，公司资不抵债，就需要进行支付。

根据障碍在合约中的考量方式，障碍期权主要有两种类型：

*   **敲入期权：** 这是一种障碍期权，其支付仅在到期前触及障碍时才发生。

*   **敲出期权：** 这是一种障碍期权，其支付仅在到期前*未*触及障碍时才发生。

因此，举例来说，当公司宣告破产时进行支付的障碍期权就是一种敲入期权，因为支付发生在违约障碍被触及之时。你也可以根据当前价值与障碍的关系对障碍期权进行分类：

*   **下行期权：** 这是一种障碍低于标的资产当前价值的障碍期权。

*   **上行期权：** 这是一种障碍高于标的资产当前价值的障碍期权。

这两种分类也可以组合，因此你可以有下行敲入期权或上行敲出期权。最后，这些期权可以是看涨期权或看跌期权，取决于你是购买卖出（看跌）还是买入（看涨）标的工具的权利。

### 用于障碍期权的求解器类

为解决该问题，本节定义了一个名为 `CDSSolver` 的新类。该类包含了定义障碍期权所需的所有元素，以及使用 QuantLib 库中的函数和类来解决定价问题的代码。该类的定义包含了定价算法所需的成员变量：

```
class CDSSolver : boost::noncopyable {
public:
// 构造函数
CDSSolver(double val, double sigma, double divYield,
          double forwardIR, double strike, double barrier, double rebate);
// 求解模型
std::pair
    solve(QuantLib::Date maturity_date);
// 生成网格
void generateGrid(QuantLib::BarrierOption &option,
                  QuantLib::BlackScholesMertonProcess &process,
                  const std::vector &grid);
private:
double currentValue;
double sigma;
double divYield;
double forwardInterestRate;
double strike;
double barrier;
double rebate;
};
```

在审视这个类时，首先要考虑的是 QuantLib 代码也使用了 `boost` 库来实现基本功能，例如智能指针。在这种情况下，`CDSSolver` 使用 `boost::noncopyable` 作为基类，这表明该类不可被复制。因此，`CDSSolver` 中没有声明复制构造函数或赋值运算符。

> **注意**
>
> 请注意，`CDSSolver` 类使用了 `boost` 中声明的共享指针。这是必要的，因为 QuantLib 直接依赖于 `boost`，并且许多内部智能指针都是以这种方式声明的。但请记住，C++11 也有自己的 `shared_ptr` 版本，它属于标准命名空间。务必避免混淆 `boost` 和标准库中声明的 `shared_ptr`。

`CDSSolver` 类有两个主要的成员函数。`solve` 函数负责执行与障碍期权定价相关的主要任务。`generateGrid` 函数评估障碍期权在特定时间点的价值，这些时间点由作为参数传递的时间点向量定义。

`CDSSolver` 类使用的成员变量如下：

*   **`currentValue`：** 代表标的工具的当前价值

*   **`sigma`：** 代表金融工具的波动率

*   **`divYield`：** 标的资产每年支付的红利率

*   `forwardInterestRate`：远期利率，用于确定未投资于障碍期权的现金回报

*   `strike`：障碍期权的行权价，即决定支付价值的价格

*   `barrier`：需要被触及以触发期权合约支付的价格障碍

*   `rebate`：创建障碍期权时定义的合约回扣

这些变量随后用于求解定价问题，正如你在以下相关代码的描述中所见。但首先，我将简要介绍 QuantLib 中包含的用于解决此类定价问题的类。

### QuantLib 中的障碍期权类

QuantLib 提供对信用衍生品及相关工具定价的支持。具体来说，该库包含一组类，可用于对上一节中定义的障碍期权进行定价。首先，我将回顾其中一些类，这些类稍后将在计算障碍期权价格的完整示例中使用。

第一个重要的类是 `Quote` 类。报价被定义为一个或多个决定工具当前价格的值。`Quote` 类只是几个代表不同金融工具报价的类的基类。在本例中，我将使用 `SimpleQuote` 来初始化障碍期权的报价。以下代码展示了如何实现：

```cpp
Handle<Quote> quote(boost::shared_ptr<SimpleQuote>(new SimpleQuote(currentValue)));
```

这行代码使用了 QuantLib 中另一个常用的类：`Handle` 类。句柄是一个简单的容器，允许在需要时引用和更改对象。

障碍期权实现中使用的下一个类是 `YieldTermStructure`。该类允许您指定市场当前使用的收益率曲线。收益率曲线是特定市场（例如美国国债）有效利率的表示。当您考虑每个期限（通常以年为单位）的不同利率时，就形成了这条曲线。图 16-1 展示了国债收益率期限结构的示例。

![](img/371837_3_En_16_Fig1_HTML.png)

折线图表示收益率百分比与借贷期限（年）的关系。该线从 (0, 2.5) 到 (30, 4.6) 呈上升趋势。数据为估计值。

**图 16-1**

美国国债收益率结构示例

使用 QuantLib 中的 `YieldTermStructure` 类，可以存储并使用这些信息来计算障碍期权。根据金融工具的定义方式，这种收益率期限结构可能由多个利率表示，每个期望的时间范围对应一个利率。`YieldTermStructure` 类是抽象类，应使用其子类之一进行实例化，这些子类包括：

*   `FlatForward`：最简单的场景，曲线是平坦的，且预测利率没有变化。

*   `ForwardCurve`：一种收益率曲线，可以为每个时间段使用不同的利率。此类可用于最常见的情况，即已知不同时间段的利率。

*   `PiecewiseYieldCurve`：一种收益率曲线，其中曲线的不同段被线性化。

*   `FittedBondDiscountCurve`：一种收益率曲线，其中利率是间接给出的，收益率可以拟合以代表一组债券。

在下一节的示例代码中，我使用 `FlatForward` 类来表示一个简单的短期收益率结构，利率没有变化。通过使用上述类之一，可以轻松处理更复杂的收益率期限结构。

QuantLib 提供的另一个类似类是 `BlackVolTermStructure`。该类代表波动率期限结构，允许您确定一条特定曲线，该曲线代表标的工具的隐含波动率（也称为 Black 波动率，用于 Black-Scholes 方程）。与收益率期限结构类似，波动率期限结构的类型也有多种选择。它们在曲线形状以及可用于表示曲线各部分的函数上有所不同。QuantLib 还提供了许多可用于表示不同类型波动率期限结构的类。以下是一些示例：

*   `BlackConstantVol`：用于表示在整个期间内保持不变的波动率类型。

*   `BlackVarianceCurve`：一种波动率曲线，其中使用不同的方差值来确定波动率。

*   `ImpliedVolTermStructure`：一种由特定工具相关的隐含波动率定义的波动率期限结构。

*   `BlackVarianceSurface`：基于一组定义方差曲面的数据点来定义波动率曲线。这些值通过插值生成所需的方差曲面。

利用存储在这些类中的信息，可以使用 `BlackScholesMertonProcess` 类来描述 Black-Scholes 模型，该类也是 QuantLib 的一部分。此类接收报价、无风险收益率期限结构和代表资产股息的收益率期限作为参数。类构造函数还接收一个描述该过程的波动率期限结构作为参数。

`StrikedTypePayoff` 类用于构建复杂的收益结构。它也有一些有用的派生类，包括：

*   `PlainVanillaPayoff`：代表最常见的收益结构类型，由单个值和行权价描述。

*   `PercentageStrikePayoff`：一种收益结构类型，其中行权价以标的资产价格的百分比形式给出，而不是固定值。

*   `AssetOrNothingPayoff`：一种结构化为二元决策的收益结构。结果要么是资产，要么是零。

*   `CashOrNothingPayoff`：一种结构化为二元决策的收益结构。结果要么是现金，要么是零。

下一节的示例代码使用了 `PlainVanillaPayoff` 类。该类的构造函数使用期权类型（看跌或看涨）和行权价作为参数。

`BarrierOption` 是 QuantLib 用于建模障碍期权的核心类。给定代表该期权的一组参数，此类可用于计算特定障碍期权的价值。

`BarrierOption` 构造函数的第一个参数是障碍期权的类型。如前所述，障碍期权可以有四种类型——`UpIn`、`UpOut`、`DownIn` 和 `DownOut`——具体取决于标的资产价格和所使用的障碍类型。接下来的参数是对应于障碍、回扣、收益结构和行权方式的值。

最后，本示例还使用了一个名为 `FdBlackScholesBarrierEngine` 的障碍期权引擎。该类用作定价策略的实现。

### 使用 QuantLib 的示例

利用上一节介绍的类，可以解释 `CDSSolver` 类的实现。首先，考虑第一个成员函数 `CDSSolver::solve`。该函数接收一个 `Date` 对象作为参数，该对象代表所需障碍期权的到期日。

第一步是为期权创建一个报价，实例化 `SimpleQuote` 类，并将标的资产的当前值作为其唯一参数。同时，借助 `Date::todaysDate` 成员函数计算当前日期。

接下来，代码尝试实例化两个期限结构对象：一个用于股息收益率，另一个用于无风险利率。此外，还使用给定的波动率（通过参数 `sigma` 估算）实例化一个波动率期限结构对象。

```cpp
// 使用障碍技术求解估值问题，从今天到到期日
pair
CDSSolver::solve(Date maturity_date)
{
Handle quote(boost::shared_ptr(new SimpleQuote(currentValue)));
Date today = Date::todaysDate();
auto thirty_360 = Thirty360();
shared_ptr   ts1(new FlatForward(today, divYield,  thirty_360));
shared_ptr   ts2(new FlatForward(today, forwardInterestRate, thirty_360));
shared_ptr vs(new BlackConstantVol(today, NullCalendar(),sigma, thirty_360));
```

`solve` 函数的下一部分负责实例化一个过程对象，该对象使用 `QuantLib::BlackScholesMertonProcess`。这样的过程需要一个报价对象、利率和现金的收益率期限结构，以及之前创建的波动率期限结构。

该函数还创建了两个新对象：一个 `PlainVanillaPayoff` 类型的支付对象，代表所需的看涨期权和给定的行权价；以及一个 `EuropeanExercise` 类型的行权对象，在给定的到期日执行。

```cpp
auto process = BlackScholesMertonProcess(quote,
Handle(ts1),
Handle(ts2),
Handle(vs));
shared_ptr payoff(new PlainVanillaPayoff(Option::Type::Call, strike));
shared_ptr exercise(new EuropeanExercise(maturity_date));
```

最后，准备创建一个障碍期权对象，它是 `QuantLib::BarrierOption` 的一个实例。它接受障碍类型、障碍值、回扣（如果有的话）以及之前创建的两个对象：`payoff` 和 `exercise` 作为参数。

接下来的两个步骤是使用现有过程创建一个广义的 Black-Scholes 对象，并为障碍期权设置定价引擎。定价引擎算法负责价格计算，本例使用 `AnalyticBarrierEngine`，这是 `QuantLib` 提供的一种常用算法。成员函数 `CDSSolver::solve` 最终将返回一个包含 `option` 和 `process` 对象的 pair。

```
auto option = BarrierOption(Barrier::Type::UpIn,
                            barrier, rebate,
                            payoff,
                            exercise);
auto proc = shared_ptr(&process);
option.setPricingEngine(shared_ptr(new AnalyticBarrierEngine(proc)));
return std::make_pair(option, process);
}
```

在 `CDSSolver` 类中实现的下一个成员函数是 `generateGrid`。该函数概念上很简单，它只是打印一个由给定障碍期权计算出的价格网格，使用给定的 `BlackScholesMertonProcess` 和一组确定特定日期期权价格的点。

本质上，该函数假设网格点已排序，并选择最大值。然后，对于网格中的每个元素，实例化一个新的障碍引擎，并与现有的障碍期权一起使用。价格通过期权和定价引擎的组合结果计算得出。代码随后打印该特定点的增长比率。为了比较，还执行了反向计算。

```
void CDSSolver::generateGrid(BarrierOption &option, BlackScholesMertonProcess &process, const vector &grid)
{
    double value = option.NPV();
    Size maxG = grid[grid.size()-1];   // 查找最大网格值
    for (auto g : grid)
    {
        FdBlackScholesBarrierEngine be(shared_ptr(&process), maxG, g);
        option.setPricingEngine(shared_ptr(&be));
        cout (&process), g, maxG);
        option.setPricingEngine(shared_ptr(&be1));
        cout << std::abs(option.NPV()/value -1);
    }
}
```

## 完整代码

本节包含 `CDSSolver` 类的完整清单。它包含一个头文件（清单 16-1），定义了类的接口，以及一个实现文件（清单 16-2），其中实现了 `solve` 和 `generateGrid` 方法。

```
//
//  CDS.hpp
//  CppOptions
#ifndef CDS_hpp
#define CDS_hpp
#include 
#include 
#include 
#include 
//
// CDSSolver 类，包含信用违约互换的求解方案
class CDSSolver : boost::noncopyable {
public:
    // 构造函数
    CDSSolver(double val, double sigma, double divYield,
              double forwardIR, double strike, double barrier, double rebate);
    // 求解模型
    std::pair
    solve(QuantLib::Date maturity_date);
    // 生成网格
    void generateGrid(QuantLib::BarrierOption &option,
                      QuantLib::BlackScholesMertonProcess &process,
                      const std::vector &grid);
private:
    double currentValue;
    double sigma;
    double divYield;
    double forwardInterestRate;
    double strike;
    double barrier;
    double rebate;
};
#endif /* CDS_hpp */
清单 16-1
CDSSolver 类的头文件
```

清单 16-2 展示了 `CDSSolver` 类的实现文件。它还包含一个名为 `test_CDSSolver` 的简单测试桩，该测试桩使用一些测试参数创建了一个 `CDSSolver` 的新实例。

```
//
//  CDS.cpp
#include "CDS.h"
#include 
// 包含 QuantLib 中的类
#include 
#include 
#include 
#include 
#include 
#include 
#include 
#include 
#include 
#include 
using namespace QuantLib;
using std::cout;
using std::vector;
using std::pair;
using boost::shared_ptr;
CDSSolver::CDSSolver(double val, double sigma, double divYield, double forwardIR,
                     double strike, double barrier, double rebate)
:
    currentValue(val),
    sigma(sigma),
    divYield(divYield),
    forwardInterestRate(forwardIR),
    strike(strike),
    barrier(barrier),
    rebate(rebate)
{
}
// 使用障碍技术求解估值问题，从今天到到期日
pair
CDSSolver::solve(Date maturity_date)
{
    Handle quote(boost::shared_ptr(new SimpleQuote(currentValue)));
    Date today = Date::todaysDate();
    shared_ptr   ts1(new FlatForward(today, divYield, Thirty360()));
    shared_ptr   ts2(new FlatForward(today, forwardInterestRate, Thirty360()));
    shared_ptr vs(new BlackConstantVol(today, NullCalendar(),sigma, Thirty360()));
    auto process = BlackScholesMertonProcess(quote,
                                             Handle(ts1),
                                             Handle(ts2),
                                             Handle(vs));
    shared_ptr payoff(new PlainVanillaPayoff(Option::Type::Call, strike));
    shared_ptr exercise(new EuropeanExercise(maturity_date));
    auto option = BarrierOption(Barrier::Type::UpIn,
                                barrier, rebate,
                                payoff,
                                exercise);
    auto pproc = shared_ptr(&process);
    option.setPricingEngine(shared_ptr(new AnalyticBarrierEngine(pproc)));
    return std::make_pair(option, process);
}
void CDSSolver::generateGrid(BarrierOption &option, BlackScholesMertonProcess &process, const vector &grid)
{
    double value = option.NPV();
    Size maxG = grid[grid.size()-1];   // 查找最大网格值
    for (auto g : grid)
    {
        FdBlackScholesBarrierEngine be(shared_ptr(&process), maxG, g);
        option.setPricingEngine(shared_ptr(&be));
        cout (&process), g, maxG);
        option.setPricingEngine(shared_ptr(&be1));
        cout << std::abs(option.NPV()/value -1);
    }
}
void test_CDSSolver()
{
    double currentValue = 0.02;
    double sigma = 0.4;
    double divYield = 0.02;
    double forwardInterestRate = 0.05;
    double strike = 0.03;
    double barrier = 0.05;
    double rebate = 0.01;
    QuantLib::Date maturity_date = Date::todaysDate() + 365;
    CDSSolver solver(currentValue, sigma, divYield,
                     forwardInterestRate, strike, barrier, rebate);
    auto result = solver.solve(maturity_date);
    std::vector grid = { 5, 10, 25, 50, 100, 1000, 2000 };
    solver.generateGrid(result.first, result.second, grid);
}
int main()
{
    test_CDSSolver();
    return 0;
}
清单 16-2
CDSSolver 类的实现文件
```

## 结论

信用衍生品是全球市场上交易的最常见衍生品类型之一。在本章中，你进一步了解了这类衍生品，以及如何使用`C++`对其进行建模。

我首先讨论了信用衍生品的概念，以及属于这类衍生品的不同类型的金融工具。你了解到，此类衍生品可用于降低信用风险，例如交易对手破产或贷款违约等。

你还学习了对此类衍生品进行建模的技术。特别是，你将障碍期权视为一种简化模型，可用于分析此类金融工具的行为。

本章通过使用`QuantLib`类中的障碍期权，提供了一个完整的信用衍生品示例。`QuantLib`库包含许多可直接用于分析信用衍生品的算法。特别是，这些类可用于确定某些类型衍生品的公允价值。

在处理期权和衍生品时，另一项常见任务是以通用格式处理输入和输出数据。此类应用中最流行的格式基于XML。然而，其他一些格式也具备优势。在下一章中，你将学习处理金融数据的不同策略，以及用于在应用程序间传输此类信息的通用格式。