# 12. 期权定价的基本模型

期权定价是在给定一组精确确定期权合约特征（如到期日、当前波动率和现行利率）的参数后，确定特定期权公允价值的过程。由于价格和市场波动频繁变化，定价期权需要使用高效的算法。因此，在量化金融领域，已有多种模型被用于此任务。

本章讨论一些最流行的期权定价模型。首先，有使用树状方法的模型，例如二叉树和三叉树。其次，最重要的数学模型是布莱克-舒尔斯模型，它为大多数期权和衍生品合约的分析提供了理论基础。

以下是本章讨论主题的摘要：

*   二叉树： 二叉树是一种通过从当前股票价格开始模拟多个概率价格变化来计算期权价格的技术。这些价格以树状结构组织，并用于计算期权的相应价格。你将看到使用这些基于树的算法进行期权定价所需的计算。
*   计算美式期权： 美式期权赋予其买方在到期前任何时间行权的权利。这种行权方式需要反映在期权的价格中。
*   布莱克-舒尔斯方法： 最著名的期权价格计算方法基于布莱克和舒尔斯开发的方程。这些微分方程可以使用偏微分方程技术求解，本章后面将探讨这些技术。
*   实现策略： 你将看到针对前述定价方法的实现技术示例。

## 格点模型

期权定价的目标是在特定时间计算期权的公允价值。这个问题已由布莱克和舒尔斯从理论上解决，他们是定义了期权价格的著名偏微分方程模型的创立者。然而，求解复杂的偏微分方程并非易事，因此，人们开发了多种方法以在更短时间内完成此计算任务。

布莱克-舒尔斯模型，也称为布莱克-舒尔斯-默顿模型，是一种广泛用于定价欧式期权的数学公式。它由经济学家费希尔·布莱克和迈伦·舒尔斯与数学家罗伯特·默顿于 20 世纪 70 年代初合作开发。因其对该模型的贡献，布莱克、舒尔斯和默顿于 1997 年获得了诺贝尔经济学奖。

该模型提供了一种基于各种因素（如标的资产价格、期权行权价、到期时间、无风险利率和市场波动率）计算期权公平市场价值的方法。它假设金融市场是有效的，并且不存在套利机会。

一类常见的计算期权价格的算法是格点模型。格点模型是一种计算衍生品价格的技术，它将解空间划分为离散的步骤。每一步对应一个微小的时间增量以及相应的价格变化。从给定的起点开始，这种技术会生成一个由节点组成的树，这些节点对应可能的价格变化。

基于格点模型提出的通用策略，已经设计出几种特定的方法。其中最著名的方法如下：

*   二叉树模型： 在二叉树模型中，可能的价格变化被组织成一棵树，其根节点为给定的起点（当前价格）。树的每个节点都会添加两个子节点，代表两种可能的运动方向：上涨（价格上涨）或下跌（价格下跌）。出于性能考虑，二叉树也可以隐式创建，即仅在评估下一时间段需要时才计算节点。
*   三叉树模型： 三叉树模型是二叉树模型的扩展，它通过考虑价格不变的节点来提高精度。根据标的资产的波动性，此类模型可以达到比二叉树模型更高的精度，但代价是计算时间略有增加。

还使用了结合二叉树和三叉树模型特征的混合模型，为特定用途生成更复杂的格点模型。在本章中，你将学习如何实现用于期权定价的二叉树模型。完整的模型将连同常用于评估此类模型的方程一起进行解释。

后来，这个通用模型被扩展以处理美式期权，即期权持有人可以在到期前任何时间行权的期权。这些模型还展示了如何使用面向对象概念在 C++ 中高效地编码此类算法。在这个特定案例中，你将看到如何使用继承根据所需的定价策略覆盖类的部分内容。

## 二项式模型

首先讨论的模型被称为期权定价的二项式模型。在该模型中，期权价格通过迭代方式进行评估。可能的价格值被组织成一种树状结构，其中根节点是原始（未知）价格，叶节点是特定目标时间点的可能价格。

二项式期权定价模型是一种用于评估期权价格的流行数学方法。它由考克斯、罗斯和鲁宾斯坦于 1979 年首次提出，与布莱克-舒尔斯模型中使用的复杂数学方程相比，它提供了一种更直观的期权估值方法。二项式模型基于离散时间框架，可用于欧式期权和美式期权。

二项式模型背后的基本思想是，将标的资产在一系列离散时间步长内的价格变动进行建模。该模型假设在每个时间步长内，标的资产的价格可以按某个特定因子上涨或下跌。通过构建一个可能价格变动的二项式树，可以计算出树中每个节点处的期权价值。然后，该模型沿着树反向推导，以确定初始节点（当前时间）处的期权价值。

利用这种结构，二项式模型遍历整棵树，目标是基于一些已知价格计算出所需价格（根节点值）。实现这一目标的自然方法是，查看期权在到期日的价值，并利用这些价格来计算其他时间点的价值。请记住，在到期价格时，期权的价值由合约定义。例如，如果给定当前股票价格（记为`S`）和行权价格（记为`K`），那么看涨期权在到期日的价格由下式给出：

![$$ {p}_c(S)=\max \left(0,S-K\right) $$](img/371837_3_En_12_Chapter_TeX_Equa.png)

对于看跌期权，其价格同样直接由合约确定：

![$$ {p}_p(S)=\max \left(0,K-S\right) $$](img/371837_3_En_12_Chapter_TeX_Equb.png)

然而，问题在于，在基于树的模型中，应该使用哪些股票价格值才能使其符合现实？这个问题的一个可能答案是，在每个时间步长，股票价格要么上涨，要么下跌。这种跳动的确切概率可以通过一些数学假设推导出来，但最常用的表达式如下：

*   上涨时的价值变化：

![$$ \exp \left(\sigma \sqrt{t}\right) $$](img/371837_3_En_12_Chapter_TeX_Equc.png)

*   下跌时的价值变化：

![$$ \exp \left(-\sigma \sqrt{t}\right) $$](img/371837_3_En_12_Chapter_TeX_Equd.png)

在这两个表达式中，`σ` 是衡量股票波动性的指标（即典型的变动幅度），而 `t` 是时间。这些表达式允许你构建一棵树，其中每个节点都包含该时刻的时间和股票价值信息。该树可以如图 12-1 所示进行可视化。

![](img/371837_3_En_12_Fig1_HTML.jpg)

图 12-1 二项式树示意图。`S_0` 映射到 `S(1, 1)` 和 `S(1, 2)`。`S(1, 1)` 映射到 `S(2, 1)` 和 `S(2, 2)`。`S(1, 2)` 映射到 `S(2, 2)` 和 `S(2, 3)`。`S(2, 1)` 映射到 `S(3, 1)` 和 `S(3, 2)`。`S(2, 2)` 映射到 `S(3, 2)` 和 `S(3, 3)`。`S(2, 3)` 映射到 `S(3, 3)` 和 `S(3, 4)`。

由可能股票价格确定的二项式树的可视化

现在考虑在到期日前一天对看涨期权进行定价的任务。虽然价格最初是未知的，但它不可能与到期日的价格相差太远，因为此时的时间溢价非常小。计算这个值的一种方法是假设两个事件的概率：要么小幅上涨，要么小幅下跌。有了这个概率，你可以根据这两种可能性，将期权的价值估计为期望值（均值）。

利用这些观察结果，你可以设计出一种计算期权价格的方法。通用算法可以描述如下：

*   计算树中各节点的股票价格，从时间零点的根节点开始，股票价格由当前已知价格给出。
*   应用价格波动方程，从根节点开始创建上涨和下跌节点。此阶段的目标是计算到期时间各节点的股票价格。
*   从树的叶节点开始计算期权价格。根据期权合约的定义，这些叶节点具有已知价格。期权的价值取决于三个特征：
    *   行权价格
    *   股票价格
    *   该期权是看跌期权还是看涨期权
*   然后，从到期日的节点向更早的日期推进，始终使用基于已知概率的期望值。重复此过程，直到到达根节点。

### 二项式模型实现

为了实现前述的二项式模型算法，我引入了一个名为 `BinomialModel` 的类。该类提供了计算期权价格所需的所有必要步骤，并且具备扩展至其他开放类型的能力，稍后您将看到这一点。

第一步是为 C++ 类提供一个接口，如下一个代码片段所示。该类包含许多使用二项式模型方法计算期权价格所必需的数据成员。以下是这些数据成员：

*   到期日，记为 `m_T`。
*   初始股票价格，即二项式树根节点的股票价格，记为 `m_S`。
*   利率，作为计算未来价格所需的关键因素之一，记为 `m_r`。
*   波动率，即标的股票的波动率，根据最近几天的股票价格衡量得出，记为 `m_sigma`。
*   股息收益率，即标的股票在指定期间内支付的股息金额，记为 `m_q`。
*   步数，二项式方法用于确定树的深度，记为 `m_n`。
*   期权类型。该类记录期权类型是看涨还是看跌。此信息存储在成员变量 `m_call` 中，它是一个布尔值。

`BinomialModel` 类还提供了一个可用于计算期权价格的成员函数，名为 `optionPriceForStrike`。该函数接收一个行权价作为参数，并返回与该行权价对应的期权价格。

第二个函数 `computePriceStep` 用于计算单步的期权价格。您稍后将看到如何实现此函数，并将其扩展用于更复杂的期权类型。

```
#include 
#include 
using vec = std::vector;
class BinomialModel {
public:
BinomialModel(const BinomialModel &p);
virtual ~BinomialModel();
BinomialModel &operator=(const BinomialModel &p);
BinomialModel(double T, // 到期时间
double S,   // 股票价格
double r,   // 利率
double sigma,
double q,   // 股息收益率
int n,      // 步数
bool call
);
double optionPriceForStrike(double K);
virtual void computePriceStep(int i, int j, double K, vec &prices,
double p_u, double p_d, double u);
protected:
double getStockPrice() { return m_S; }
private:
double m_T;     // 到期时间
double m_S;     // 股票价格
double m_r;     // 利率
double m_sigma; // 波动率
double m_q;     // 股息收益率
int m_n;        // 步数
bool m_call;    // true = 看涨, false = 看跌
};
```

接下来的几个成员函数是构造函数和析构函数代码的一部分。它们用于正确初始化 `BinomialModel` 类中的每个数据成员。

```
BinomialModel::BinomialModel(double T, double S, double r,
double sigma,
double q,
int n, bool call)
: m_T(T),
m_S(S),
m_r(r),
m_sigma(sigma),
m_n(n),
m_q(q),
m_call(call)
{
}
BinomialModel::BinomialModel(const BinomialModel &p)
: m_T(p.m_T),
m_S(p.m_S),
m_r(p.m_r),
m_sigma(p.m_sigma),
m_n(p.m_n),
m_q(p.m_q),
m_call(p.m_call)
{
}
BinomialModel::~BinomialModel()
{
}
BinomialModel &BinomialModel::operator=(const BinomialModel &p)
{
if (this != &p)
{
m_T = p.m_T;
m_S = p.m_S;
m_r = p.m_r;
m_sigma = p.m_sigma;
m_n = p.m_n;
m_q = p.m_q;
m_call = p.m_call;
}
return *this;
}
```

`computePriceStep` 成员函数用于计算算法单步的即时价格。索引 `i` 和 `j` 表示二项式树中的位置。其他参数是计算该步价格所需的必要参数。请注意，此成员函数被声明为虚函数，之后可以被重写以用于美式期权。

```
void BinomialModel::computePriceStep(int i, int j, double K,
vec &prices, double p_u,
double p_d, double u)
{
prices[i] = p_u * prices[i] + p_d * prices[i+1];
}
```

`BinomialModel` 类中的主要成员函数是计算给定行权价（由参数 `K` 确定）的期权价格的函数。该算法本质上是上一节所述思想的 C++ 实现。第一步是使用期限和步数计算价格增量。接下来，使用 `exp(m_sigma * sqrt(delta))` 表达式计算价格上涨的幅度。

然后，该函数使用前面描述的公式计算二项式树中向上或向下移动的概率。这些概率分别记为 `p_u` 和 `p_d`。

```
double BinomialModel::optionPriceForStrike(double K)
{
double delta = m_T / m_n;   // 每一步的大小
double u = exp(m_sigma * sqrt(delta));
double p_u = (u * exp(-m_r * delta) - exp(-m_q * delta)) * u / (u*u - 1);
double p_d = exp(-m_r * delta) - p_u;
vec prices(m_n);
//  计算最后一天的值（树的叶子节点）
for (int i= 0; i=0; --j)
{
for (int i = 0; i<j; ++i)
{
computePriceStep(i, j, K, prices, p_u, p_d, u);
}
}
return prices[0];
}
```

此成员函数中的第一个 `for` 循环负责计算二项式树最后一层的股票价格。这是利用定义期权到期时价格的属性来完成的。因此，需要根据期权是看涨还是看跌来处理两种情况。

最后一个 `for` 循环是主要计算过程，它从最后一层遍历二项式树到根节点。步长计算由 `computePriceStep` 成员函数执行。通过查看该成员函数，您可以看到其主要思想是首先计算节点的平均（预期）价格。这是通过取先前根据概率 `p_u` 和 `p_d` 计算出的已知价格的期望值来完成的。

以这种方式计算出期权价格后，算法将确定根节点的价格。因此，所需的价格存储在 `prices` 向量的第零个位置。此成员函数的最后一行返回 `prices[0]` 作为所需的解。

注意

本节介绍的定价策略适用于在到期日之前不能行权的期权。这种类型的期权通常被称为欧式期权。对于通常可以在任何时间行权的美式期权，需要使用略有不同的定价方法，如下一节所示。

### 美式期权定价

本节介绍二项式方法的一个微小改动，可用于对美式期权合约进行定价。美式期权的定义方式是，此类期权的买方可以在到期前的任何时间行使其权利（即买入或卖出标的资产）。这与所谓的欧式期权形成对比，欧式期权的权利只能在到期时行使。

你可以使用 `AmericanBinomialModel` 类来对美式期权进行定价。查看代码，你可以清晰地看到美式期权与欧式期权在期权价格上的差异。二项式模型通过检查期权的可能行权价格，并在该价格高于预期价格时将其纳入考虑，从而确定这一点。

该类的接口定义如下。从 `BinomialModel` 的公有继承允许你共享该类中定义的方法。由此产生的接口非常简单，因为不需要额外的成员变量。它包含标准的拷贝构造函数、一个将接收到的参数转发给基类的构造函数，以及一个析构函数。

```
#include 
#include 
using vec = std::vector;
class AmericanBinomialModel : public BinomialModel {
AmericanBinomialModel(const BinomialModel &p);
~AmericanBinomialModel();
AmericanBinomialModel &operator=(const BinomialModel &p);
AmericanBinomialModel(double T, // 到期时间
double S,   // 股票价格
double r,   // 利率
double sigma,
double q,   // 股息率
int n,      // 步数
bool call
);
virtual void computePriceStep(int i, int j, double K, vec &prices,
double p_u, double p_d, double u);
};
```

构造函数只需将接收到的参数转发给基类 `BinomialModel`。

```
AmericanBinomialModel::AmericanBinomialModel(const BinomialModel &p)
: BinomialModel(p)
{
}
AmericanBinomialModel::~AmericanBinomialModel()
{
}
```

由于没有额外的成员变量，赋值运算符可以使用一个巧妙的技巧，即调用超类上的运算符来完成赋值工作，如下所示：

# 美式期权模型与布莱克-斯科尔斯模型

```
AmericanBinomialModel &AmericanBinomialModel::operator=(
const BinomialModel &p)
{
BinomialModel::operator=(p);  // 此类中没有新的数据成员
return *this;
}
AmericanBinomialModel::AmericanBinomialModel(double T, // 到期时间
double S,   // 股票价格
double r,   // 利率
double sigma,
double q,   // 股息率
int n,      // 步数
bool call)
: BinomialModel(T, S, r, sigma, q, n, call)
{
}
```

接下来，你可以看到美式期权的真正变化所在。`computePriceStep`成员函数重写了基类中的成员函数，并允许计算美式期权的价格。

这里首先要做的是调用超类中的成员函数，这样你就不需要重复相同的代码，从而避免潜在的重复错误。然后，该函数继续计算行权价值。这是通过获取调整后的股票价格并从行权价中减去它来实现的。如果计算出的行权价格高于计算出的价格，则用此行权价格更新价格。换句话说，在每个时刻，期权的价格必须是潜在价值和行权价值中的最高者。

```
void AmericanBinomialModel::computePriceStep(int i, int j, double K, vec &prices, double p_u, double p_d, double u)
{
BinomialModel::computePriceStep(i, j, K, prices, p_u, p_d, u);
// 计算美式期权的行权价格
//
double exercise = K - getStockPrice() * pow(u, 2*i - j);
if (prices[i] < exercise)
{
prices[i] = exercise;
}
}
```

## 求解布莱克-斯科尔斯模型

前面的章节探讨了用于计算期权价格的离散方法。这些方法通过使用价格树来逼近解，其中每个节点代表问题求解过程中的一个离散步骤。

虽然二项式树方法在许多情况下是合适的，但有时需要使用基于布莱克-斯科尔斯偏微分方程的更严谨的方法。该模型由经济学家F. 布莱克和M. 斯科尔斯在20世纪70年代提出，提供了关于期权价格如何随时间以及标的资产价格变化而演变的完整数学描述。

布莱克-斯科尔斯模型使用几个输入参数来描述期权以及价格演变的条件。这些参数是：

*   到期日
*   股票价格
*   股票波动率
*   利率（短期现金支付的利息）
*   标的股票支付的股息

利用这些参数，该模型提供了一个偏微分方程，其中包含确定期权价格所需的信息。该模型的结果可以总结为以下偏微分方程：

![$$ \frac{\partial V}{\partial t}+\frac{1}{2}{\sigma}²{S}²\frac{\partial²V}{\partial {S}²}+ rS\frac{\partial V}{\partial S}= rV $$](img/371837_3_En_12_Chapter_TeX_Eque.png)

在这个微分方程中，所表示的变量如下：

*   `V`：所需衍生品的价格
*   `t`：时间
*   `σ`：标的股票的波动率
*   `S`：股票价格
*   `r`：利率

如果你了解标的证券的先前信息，例如价格、利率和先前的波动率，布莱克-斯科尔斯方程允许你基于这些假设计算看涨或看跌期权的价值。该方程的解可以通过多种方法获得，例如模拟技术和使用数值近似的分段积分。下一节将介绍一种可以应用于求解布莱克-斯科尔斯模型的简单数值技术。

### 模型的数值求解

为了通过计算求解布莱克-舒尔斯模型，有必要应用数值技术来求解相关的偏微分方程。需要注意的是，有多种方法可用于计算这类方程，其结果取决于所需的精度、计算量以及实现难度。

本节探讨一种求解布莱克-舒尔斯模型的简单策略。该策略基于所谓的求解偏微分方程的`前向`方法。`前向`方法是前一章所述的用于求解常微分方程的欧拉法的扩展。与欧拉法不同，`前向`方法需要求解一个包含多个变量的微分方程。

`前向`方法（也称为显式方法或前向欧拉法）是一种用于求解偏微分方程的数值技术。它特别适用于求解抛物型偏微分方程，这类方程涉及随时间变化的问题，例如热传导方程或扩散方程。

在偏微分方程问题中，目标是找到一个满足给定初始条件和边界条件的函数`g(x,t)`。`前向`方法在空间和时间上的离散点处逼近解。

`前向`方法通过将所需方程的定义域划分为更小的、易于计算的矩形块来求解该问题。一旦完成划分，算法便将这些值向前传播，并在每一步中考虑一个微小的面积`dS`。

要使此方法有效，需要为偏微分方程提供一组初始条件。在期权定价的情况下，自然的初始条件集是到期日的价格，对于股票的每个可能值，这个价格都是已知的。因此，`前向`方法的实现实际上是从到期日开始，然后随时间向后推进到所需的日期。

C++解决方案在`BlackScholesMethod`类中实现。该类提供了一个简单的接口，其中主要的成员函数名为`solve`，它返回在所需日期以及给定参数所定义条件下的价格。

```
class BlackScholesMethod {
public:
BlackScholesMethod(double expiration, double maxPrice, double strike, double intRate);
BlackScholesMethod(const BlackScholesMethod &p);
~BlackScholesMethod();
BlackScholesMethod &operator=(const BlackScholesMethod &p);
std::vector solve(double volatility, int nx, int timeSteps);
private:
double m_expiration;
double m_maxPrice;
double m_strike;
double m_intRate;
};
```

在接下来列出的实现文件中，你首先会看到构造函数和赋值运算符。这些成员函数仅用于初始化私有变量，这些变量包括：

*   到期日，由`m_expiration`表示
*   算法将考虑的最大价格，由`m_maxPrice`表示
*   执行价格，由`m_strike`表示
*   当前利率，由`m_intRate`表示

```
#include "BlackScholes.hpp"
#include 
#include 
#include 
#include 
#include 
using std::vector;
using std::cout;
using std::endl;
using std::setw;
BlackScholesMethod::BlackScholesMethod(double expiration, double maxPrice,
double strike, double intRate)
: m_expiration(expiration),
m_maxPrice(maxPrice),
m_strike(strike),
m_intRate(intRate)
{
}
BlackScholesMethod::BlackScholesMethod(const BlackScholesMethod &p)
: m_expiration(p.m_expiration),
m_maxPrice(p.m_maxPrice),
m_strike(p.m_strike),
m_intRate(p.m_intRate)
{
}
BlackScholesMethod::~BlackScholesMethod()
{
}
BlackScholesMethod &BlackScholesMethod::operator=(const BlackScholesMethod &p)
{
if (this != &p)
{
m_expiration = p.m_expiration;
m_maxPrice = p.m_maxPrice;
m_strike = p.m_strike;
m_intRate = p.m_intRate;
}
return *this;
}
```

`solve`方法是该算法的核心。该成员函数的第一部分负责初始化整个算法中都会用到的通用表达式。这些表达式存储在向量`a`、`b`和`c`中。用数学符号表示，这些因子可以表示为：

![$$ {a}_n=\frac{1}{2}\left( nrdt-{(nV)}² dt\right) $$](img/371837_3_En_12_Chapter_TeX_Equf.png)

![$$ {b}_n=1- rdt+{(nV)}² dt $$](img/371837_3_En_12_Chapter_TeX_Equg.png)

# Black-Scholes 有限差分法

![$$ {c}_n=\frac{1}{2}\left( nrdt+{(nV)}² dt\right) $$](img/371837_3_En_12_Chapter_TeX_Equh.png)

第三个 `for` 循环是准备初始条件的地方，通过直接计算到期日的价格来实现。最后一个循环是使用前向算法的地方。循环的每一步都会计算该特定时间段的贡献，假设时间段 `j-1` 是已知的。最后，存储了期权价格的 `u` 向量被返回给调用者。

```cpp
vector BlackScholesMethod::solve(double volatility, int nx, int timeSteps)
{
    double dt = m_expiration /(double)timeSteps;
    double dx = m_maxPrice /(double)nx;
    vector a(nx-1);
    vector b(nx-1);
    vector c(nx-1);
    int i;
    for (i = 0; i < nx - 2; i++)
    {
        a[i] = 0.5 * dt * (volatility*volatility * i*i - m_intRate * i);
        b[i] = 1.0 - dt * (volatility*volatility * i*i + m_intRate);
        c[i] = 0.5 * dt * (volatility*volatility * i*i + m_intRate * i);
    }
    vector u((nx-1)*(timeSteps+1));
    double u0 = 0.0;
    for (i = 0; i < nx - 1; i++)
    {
        u0 += dx;
        u[i+0*(nx-1)] = std::max(u0 - m_strike, 0.0);
    }
    for (int j = 0; j < timeSteps; j++)
    {
        double t = (double)(j) * m_expiration /(double)timeSteps;
        double p = 0.5 * dt * (nx - 1)
            * (volatility*volatility * (nx-1) + m_intRate)
            * (m_maxPrice-m_strike * exp(-m_intRate*t ) );
        for (i = 0; i < nx - 1; i++)
        {
            u[i+(j+1)*(nx-1)] = b[i] * u[i+j*(nx-1)];
        }
        for (i = 0; i < nx - 2; i++)
        {
            u[i+(j+1)*(nx-1)] += c[i] * u[i+1+j*(nx-1)];
        }
        for (i = 1; i < nx - 1; i++)
        {
            u[i+(j+1)*(nx-1)] += a[i] * u[i-1+j*(nx-1)];
        }
        u[nx-2+(j+1)*(nx-1)] += p;
    }
    return u;
}
```

最后，我提供一个简单的测试函数，用于演示 `BlackScholesMethod` 类的使用。该函数首先用合理的值初始化一些参数。然后，它创建一个 `BlackScholesMethod` 类型的新对象，并将之前定义的一些参数传递给构造函数。

接着，使用 `blackScholes` 对象来求解定价问题。结果是一个价格向量，对应算法使用的每一步（实际上，只会使用最后一个值）。最后，该函数打印结果，以便你可以检查算法的收敛性。

```cpp
void test_bsmethod()
{
    auto strike = 5.0;
    auto intRate = 0.03;
    auto sigma = 0.50;
    auto t1 = 1.0;
    auto numSteps = 11;
    auto numDays = 29;
    auto maxPrice = 10.0;
    BlackScholesMethod blackScholes(t1, maxPrice, strike, intRate);
    vector u = blackScholes.solve(sigma, numSteps, numDays);
    double minPrice = .0;
    for (int  i=0; i < numSteps-1; i++)
    {
        double s = ((numSteps-i-2) * minPrice+(i+1)*maxPrice)
                   / (double)(numSteps-1);
        cout << "  " << s << "  "
             << u[i+numDays*(numSteps-1)] << endl;
    }
}
```

## 完整代码

本节展示了 `BlackScholesMethod` 类的完整代码。该代码仅依赖于 STL 和标准 C++ 库中的函数。因此，它可以作为期权估值过程完整解决方案的第一步。

代码分为一个名为 `BlackScholes.hpp` 的头文件和一个相关的实现文件。这些文件分别见代码清单 12-1 和 12-2。

```cpp
//
//  BlackScholes.cpp
#include "BlackScholes.hpp"
#include <vector>
#include <iostream>
#include <cmath>
#include <iomanip>
#include <algorithm>
using std::vector;
using std::cout;
using std::endl;
using std::setw;

BlackScholesMethod::BlackScholesMethod(double expiration, double maxPrice,
                                       double strike, double intRate)
    : m_expiration(expiration),
      m_maxPrice(maxPrice),
      m_strike(strike),
      m_intRate(intRate)
{
}

BlackScholesMethod::BlackScholesMethod(const BlackScholesMethod &p)
    : m_expiration(p.m_expiration),
      m_maxPrice(p.m_maxPrice),
      m_strike(p.m_strike),
      m_intRate(p.m_intRate)
{
}

BlackScholesMethod::~BlackScholesMethod()
{
}

BlackScholesMethod &BlackScholesMethod::operator=(const BlackScholesMethod &p)
{
    if (this != &p)
    {
        m_expiration = p.m_expiration;
        m_maxPrice = p.m_maxPrice;
        m_strike = p.m_strike;
        m_intRate = p.m_intRate;
    }
    return *this;
}

vector BlackScholesMethod::solve(double volatility, int nx, int timeSteps)
{
    double dt = m_expiration /(double)timeSteps;
    double dx = m_maxPrice /(double)nx;
    vector a(nx-1);
    vector b(nx-1);
    vector c(nx-1);
    int i;
    for (i = 0; i < nx - 2; i++)
    {
        a[i] = 0.5 * dt * (volatility*volatility * i*i - m_intRate * i);
        b[i] = 1.0 - dt * (volatility*volatility * i*i + m_intRate);
        c[i] = 0.5 * dt * (volatility*volatility * i*i + m_intRate * i);
    }
    vector u((nx-1)*(timeSteps+1));
    auto u0 = 0.0;
    for (i = 0; i < nx - 1; i++)
    {
        u0 += dx;
        u[i+0*(nx-1)] = std::max(u0 - m_strike, 0.0);
    }
    for (int j = 0; j < timeSteps; j++)
    {
        double t = (double)(j) * m_expiration /(double)timeSteps;
        double p = 0.5 * dt * (nx - 1)
            * (volatility*volatility * (nx-1) + m_intRate)
            * (m_maxPrice-m_strike * exp(-m_intRate*t ) );
        for (i = 0; i < nx - 1; i++)
        {
            u[i+(j+1)*(nx-1)] = b[i] * u[i+j*(nx-1)];
        }
        for (i = 0; i < nx - 2; i++)
        {
            u[i+(j+1)*(nx-1)] += c[i] * u[i+1+j*(nx-1)];
        }
        for (i = 1; i < nx - 1; i++)
        {
            u[i+(j+1)*(nx-1)] += a[i] * u[i-1+j*(nx-1)];
        }
        u[nx-2+(j+1)*(nx-1)] += p;
    }
    return u;
}

void test_bsmethod()
{
    auto strike = 5.0;
    auto intRate = 0.03;
    auto sigma = 0.50;
    auto t1 = 1.0;
    auto numSteps = 11;
    auto numDays = 29;
    auto maxPrice = 10.0;
    BlackScholesMethod blackScholes(t1, maxPrice, strike, intRate);
    vector u = blackScholes.solve(sigma, numSteps, numDays);
    double minPrice = .0;
    for (int  i=0; i < numSteps-1; i++)
    {
        double s = ((numSteps-i-2) * minPrice+(i+1)*maxPrice)
                   / (double)(numSteps-1);
        cout << "  " << s << "  "
             << u[i+numDays*(numSteps-1)] << endl;
    }
}

int main()
{
    test_bsmethod();
    return 0;
}
代码清单 12-2
BlackScholesMethod 类的实现文件
```

```cpp
//
//  BlackScholes.hpp
#ifndef BlackScholes_hpp
#define BlackScholes_hpp
#include <vector>

class BlackScholesMethod {
public:
    BlackScholesMethod(double expiration, double maxPrice, double strike, double intRate);
    BlackScholesMethod(const BlackScholesMethod &p);
    ~BlackScholesMethod();
    BlackScholesMethod &operator=(const BlackScholesMethod &p);
    std::vector<double> solve(double volatility, int nx, int timeSteps);
private:
    double m_expiration;
    double m_maxPrice;
    double m_strike;
    double m_intRate;
};
#endif /* BlackScholes_hpp */
代码清单 12-1
BlackScholesMethod 类的头文件
```

## 结论

期权定价是一个常见问题，如果你需要交易这类金融衍生品，就必须解决它。由于标的资产价格变化频繁，高效计算期权价格至关重要。`C++`是编写这些定价问题解决方案的理想语言。

在本章中，我介绍了最常见的期权定价策略。最流行的技术可分为格点模型（如二叉树模型）和基于偏微分方程的算法，其中通过使用偏微分方程的数值方法求解布莱克-舒尔斯模型或其近似变体。

本章的前几节演示了二叉树方法及其假设和数学思想。你学习了如何将这些思想用`C++`实现并封装到一个类中。该模型被扩展以处理美式期权，其中期权买方可以在到期日之前（或当日）的任何时间行使期权。

你还了解了如何用布莱克-舒尔斯模型来表示期权定价问题，该模型使用一个描述期权价格变化的偏微分方程。该模型通过一种方法求解，该方法对函数的定义域进行离散化，并通过大量小步长计算得到结果。

在下一章中，你将学习蒙特卡洛方法，这是数学金融领域常用的另一种策略。特别是，蒙特卡洛方法可以在无需直接计算概率的情况下，高效地解决一些复杂的衍生品定价问题，而本章讨论的方法则需要计算概率。