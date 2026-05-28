# 10. 数值分析算法

方程求解是用于期权和金融衍生品分析的金融算法的主要构建块之一。这是因为期权定价的性质基于布莱克-舒尔斯定价模型。许多涉及期权定价的技术都需要高效求解微分方程和其他数学公式。

鉴于数学技术在衍生品定价中的重要性，能够计算特定数学模型的解至关重要。尽管这是数值编程的一个广阔领域，但我将介绍一些数值算法的示例，这些示例可以作为开发你自己 C++ 代码的起点。

在本章中，你将看到数值编程中几个基本算法的编程示例。具体来说，你将学习在 C++ 中计算方程根和积分函数的技术，并讨论它们的工作原理及应用方式。本章还讨论了数值误差和稳定性问题，这些问题对量化金融编程领域的开发者构成了挑战。

*   **数学函数表示：** 我首先讨论一种数学函数的表示方法，它可以作为操作这些数学抽象算法的起点。
*   **求根算法：** 作为最常见的数值算法类型之一，求根技术用于寻找方程的一个或多个*根*，即方程值为零的点。
*   **积分算法：** 另一种常见的数值算法类型，积分技术用于计算积分的数值（对于单维方程，也可以描述为函数曲线下的面积）。
*   **C++ 数值示例：** 本章还包含实现这些概念的 C++ 代码，并提供了如何编写这些算法的具体示例。

## 表示数学函数

在本数值算法简短概述的第一步中，我们需要找到一种合理的方式在 C++ 中表示数学函数。正如你在前一章所见，函数可以轻松地通过函数对象在 C++ 中表示，这些函数对象将函数调用运算符声明为其成员函数之一。使用这种策略，可以将类实例转换为可调用对象，其语义与原生函数类似。

类似的策略可用于表示数学函数。通用 C++ 函数与数学函数的主要区别在于，后者仅作用于数值域，更常见的是使用 `float` 或 `double` 值。

在下面的示例中，使用这种策略声明了一个新的 `MathFunction` 类。将 `MathFunction` 声明为抽象接口，允许程序员根据需要扩展此定义以表示具体函数，你将在后续内容中看到这一点。

该抽象类可以按清单 10-1 所示进行定义。

```cpp
#include
#include
using std::cout;
using std::endl;
class MathFunction {
public:
virtual ~MathFunction() {}
virtual double operator()(double x) = 0;
private:
// 这只是一个接口
};
清单 10-1
抽象类 MathFunction 的定义
```

**注意**

由于 `MathFunction` 是一个多态基类，它需要定义自己的虚析构函数。这是必要的，因为客户端将接收指向基类的指针或引用。如果没有虚析构函数，编译器无法确定要调用的正确析构函数，从而导致此类对象无法被正确清理。

使用这种接口类的一大优点是，一旦你拥有了像 `MathFunction` 这样的类，就可以开始编写直接使用它的代码。你的代码无需担心对象的具体表示形式。例如，考虑一个名为 `PolynomialFunction` 的有用类，它实现了 `MathFunction` 所描述的接口：

```cpp
//
//  多项式形式为
//    c_1 x^n + c_2 x^n-1 + ....  + c_n-1 x¹ + c_n
//
class PolynomialFunction : public MathFunction {
public:
PolynomialFunction(const std::vector &coef);
PolynomialFunction(const PolynomialFunction &p);
virtual ~PolynomialFunction();
virtual PolynomialFunction &operator=(const PolynomialFunction &p);
virtual double operator()(double x) override;
private:
std::vector m_coefficients;
};
```

`PolynomialFunction` 类派生自 `MathFunction`，以便实现相同的接口。然而，它仅用于表示多项式函数，即由以下形式的多项式确定的函数：

![$$ f(x)={c}_1{x}^n+{c}_2{x}^{n-1}+\cdots +{c}_{n-1}{x}¹+{c}_n $$](img/371837_2_En_10_Chapter_TeX_Equa.png)

该多项式由作为向量传递给 `PolynomialFunction` 构造函数的系数确定。构造函数负责使用这些信息更新 `m_coefficients` 数据成员。

```cpp
PolynomialFunction::PolynomialFunction(const std::vector &coef)
: m_coefficients(coef)
{
}
PolynomialFunction::PolynomialFunction(const PolynomialFunction &p)
: m_coefficients(p.m_coefficients)
{
}
PolynomialFunction::~PolynomialFunction()
{
}
PolynomialFunction &PolynomialFunction::operator=(const PolynomialFunction &p)
{
if (this != &p)
{
m_coefficients = p.m_coefficients;
}
return *this;
}
```

### 使用霍纳方法

`PolynomialFunction` 类的主要部分是方法调用运算符的实现。由于该类表示一个多项式，该运算符需要接收一个实数 `x`，并计算该函数在该特定点的值。这是通过所谓的霍纳方法完成的。

霍纳方法只是一种快速计算多项式的方法，这样你就不需要显式计算 `x`^(*i*) 项（其中 `i` 从 `1` 到 `n`）。这可以通过一个循环来实现，在每一步中，你添加一个系数并将结果乘以 `x`。该思想的一个简单实现如下：

```cpp
double PolynomialFunction::operator()(double x)
{
int n = (int)m_coefficients.size();
double y = 0;
int i;
for (i=0; i<n-1; ++i)
{
y += m_coefficients[i];
y *= x;
}
if (i < n) {
y += m_coefficients[i];
}
return y;
}
```

为了测试这些类，你创建了一个示例函数，用于计算特定范围内的多项式函数。这里测试的函数很简单，就是在实数范围 –2 到 2 内的 `x`²。该函数还会打印结果，以便你可以可视化数据。

```cpp
int test_poly_function()
{
PolynomialFunction f( { 1, 0, 0 } );
double begin = -2, end = 2;
double step = (end - begin) / 100.0;
for (int i=0; i<100; ++i)
{
cout << begin + step * i << ", ";
}
cout << endl;
for (int i=0; i<100; ++i)
{
cout << f( begin + step * i) << ", ";
}
return 0;
}
```

我运行了这个函数，并将结果绘制成函数图形。图 10-1 显示了该图形的输出。

![../images/371837_2_En_10_Chapter/371837_2_En_10_Fig1_HTML.jpg](img/371837_2_En_10_Fig1_HTML.jpg)

图 10-1

由 `test_poly_function` 函数打印的结果图形

## 求方程的根

一旦你有了数学函数的良好表示，就可以解决一些数值问题了。我在本节中讨论的第一个问题是求方程的根，这是一个常见问题，出现在多个数值算法中。求方程的根包括确定数值域（通常是实数）中的一个或多个点，使得方程在这些点上的值为零。

这个问题在数学史上由来已久，对于某些类型的方程，可以精确计算其根。例如，通常可以找到多项式的根。然而，对于其他方程，这个问题可能过于复杂，难以用解析方法求解，这就需要有能够生成此类方程近似解的算法。

数学文献中提出了许多数值算法来求方程的根。在本节中，你将看到如何使用牛顿法（这是解决此问题最常用的算法之一）来实现，并学习如何在 C++ 中实现它。

### 牛顿法

牛顿法基于利用导数在特定邻域内对函数进行近似。要理解该方法的工作原理，需注意函数在某一点的导数即为该点处函数切线的斜率。

利用这一性质，可以很容易地通过切线确定的新点来改进对方程根的近似。牛顿法本质上会迭代这一过程，直到连续两次近似值之间的差值非常小。图 10-2 展示了使用牛顿法求函数 5*x* + cos(9*x*) − 2 的根的示例。该方法从给定点开始，每一步都计算出更优的近似值，直到找到方程的根（用大圆点表示）。

![../images/371837_2_En_10_Chapter/371837_2_En_10_Fig2_HTML.jpg](img/371837_2_En_10_Fig2_HTML.jpg)

## 图 10-2

使用牛顿法求函数的根（使用 Wolfram Mathematica 生成的图像）

### 该方法可以很容易地使用你已有的工具在 C++ 中实现。第一部分是创建一个类，封装近似过程所需的数据。以下是 `NewtonMethod` 类的定义：

```cpp
#include "MathFunction.hpp"
//
// 牛顿法实现
//
class NewtonMethod {
public:
// 以函数及其导数为参数
//
NewtonMethod(MathFunction &f, MathFunction &derivative);
NewtonMethod(MathFunction &f,
MathFunction &derivative, double error);
NewtonMethod(const NewtonMethod &p);
virtual ~NewtonMethod();
NewtonMethod &operator=(const NewtonMethod &p);
double getFunctionRoot(double initialValue);
private:
MathFunction &m_f;
MathFunction &m_derivative;
double m_error;
};
```

### `NewtonMethod` 类包含常用的成员函数，此外还提供了一个名为 `getFunctionRoot` 的函数，该函数接收一个初始值（作为起点的首次猜测）作为参数。

该类存储的数据包括：一个指向待求根函数的引用，以及另一个指向其导数的引用。虽然从技术上讲，可以求出大多数函数的导数，但以通用方式实现这一点的技术超出了本类的能力范围，因此你需要将导数作为构造函数参数接收并存储。

```cpp
#include 
#include 
using std::endl;
using std::cout;
namespace {
const double DEFAULT_ERROR = 0.0001;
}
NewtonMethod::NewtonMethod(MathFunction &f, MathFunction &derivative)
: m_f(f),
m_derivative(derivative),
m_error(DEFAULT_ERROR)
{
}
NewtonMethod::NewtonMethod(MathFunction &f, MathFunction &derivative, double error)
: m_f(f),
m_derivative(derivative),
m_error(error)
{
}
NewtonMethod::NewtonMethod(const NewtonMethod &p)
: m_f(p.m_f),
m_derivative(p.m_derivative),
m_error(p.m_error)
{
}
NewtonMethod::~NewtonMethod()
{
}
NewtonMethod &NewtonMethod::operator=(const NewtonMethod &p)
{
if (this != &p)
{
m_f = p.m_f;
m_derivative = p.m_derivative;
m_error = p.m_error;
}
return *this;
}
```

这些成员函数仅用于维护 `NewtonMethod` 对象的状态。`m_f` 成员存储需要求解的函数。`m_derivative` 成员存储主函数导数的引用。你还可以通过 `m_error` 成员函数调整此类所求解的预期误差。如果未提供误差值，此类将使用 `DEFAULT_ERROR` 常量中存储的值。

接下来，你可以利用给定的基础设施实现牛顿法。`getFunctionRoot` 函数提供了求方程根所需的代码。该成员函数本质上是一个循环，在每一步中都会提供一个新的函数根近似值。当最后两次近似值之间的绝对差值小于或等于可接受误差时，循环结束：

```cpp
double NewtonMethod::getFunctionRoot(double x0)
{
double x1 = x0;
do
{
x0 = x1;
cout  m_error);
return x1;
}
```

在主循环内部，步骤如下：

1.  使用 `m_derivative` 成员计算当前估计点处的导数值。

2.  使用 `m_f` 成员计算当前估计点处函数本身的值。

3.  导数给出了切线的斜率 `d`，现在可以用它从前一个估计点出发计算出另一个估计点。这个新估计点的方程由下式给出：

![$$ {x}_1={x}_0-\frac{f\left({x}_0\right)}{f^{\prime}\left({x}_o\right)} $$](img/371837_2_En_10_Chapter_TeX_Equb.png)

其中 `x`[0] 是前一个估计点，`x`[1] 是新估计点。

你可以使用几个示例函数来测试该方法的准确性。为此，我创建了一个 `SampleFunction` 类。该类公开继承自 `MathFunction` 接口，可用于计算函数 *f*(*x*) = (*x*–1)³，该函数的根解为 `1`。

```cpp
class SampleFunction : public MathFunction {
public:
virtual ~SampleFunction();
virtual double operator()(double value);
}.
SampleFunction::~SampleFunction()
{
}
double SampleFunction::operator ()(double x)
{
return (x-1)*(x-1)*(x-1);
}
```

要将此类与 `NewtonMethod` 一起使用，你还需要提供其导数。我实现了 `Derivative` 类，它同样派生自 `MathFunction`。简单的数学计算表明，其导数为 *f'*(*x*) = 3(*x*–1)²。

```cpp
class Derivative : public MathFunction {
public:
virtual ~Derivative();
virtual double operator()(double value);
};
// 表示示例函数的导数
Derivative::~Derivative()
{
}
double Derivative::operator ()(double x)
{
return 3*(x-1)*(x-1);
}
```

### 有了这两个类，你可以创建一个简单的 main 函数，将它们组合起来，并求出所需函数的根。以下代码实例化了 `SampleFunction` 和 `Derivative` 对象，并创建了一个 `NewtonMethod` 类的对象。最后，代码打印出给定初始估计值 `100` 对应的根。

```cpp
int main()
{
SampleFunction f;
Derivative df;
NewtonMethod nm(f, df);
cout << " the root of the function is "
<< nm.getFunctionRoot(100) << endl;
return 0;
}
```

### 运行此函数会得到一系列点，每个点都更接近所求方程的根。你可以在表 10-1 中查看结果序列。

表 10-1

牛顿法应用于函数 (x–1)³ 且初始猜测值为 100 时找到的值序列

| 迭代次数 | 估计值 | 差值 |

| --- | --- | --- |

| 1 | 100 |   |

| 2 | 67 | 33.00000 |

| 3 | 45 | 22.00000 |

| 4 | 30.3333 | 14.66670 |

| 5 | 20.5556 | 9.77770 |

| 6 | 14.037 | 6.51860 |

| 7 | 9.69136 | 4.34564 |

| 8 | 6.79424 | 2.89712 |

| 9 | 4.86283 | 1.93141 |

| 10 | 3.57522 | 1.28761 |

| 11 | 2.71681 | 0.85841 |

| 12 | 2.14454 | 0.57227 |

| 13 | 1.76303 | 0.38151 |

| 14 | 1.50868 | 0.25435 |

| 15 | 1.33912 | 0.16956 |

| 16 | 1.22608 | 0.11304 |

| 17 | 1.15072 | 0.07536 |

| 18 | 1.10048 | 0.05024 |

| 19 | 1.06699 | 0.03349 |

| 20 | 1.04466 | 0.02233 |

| 21 | 1.02977 | 0.01489 |

| 22 | 1.01985 | 0.00992 |
| 23 | 1.01323 | 0.00662 |
| 24 | 1.00882 | 0.00441 |
| 25 | 1.00588 | 0.00294 |
| 26 | 1.00392 | 0.00196 |
| 27 | 1.00261 | 0.00131 |
| 28 | 1.00174 | 0.00087 |
| 29 | 1.00116 | 0.00058 |
| 30 | 1.00077 | 0.00039 |
| 31 | 1.00052 | 0.00025 |
| 32 | 1.00034 | 0.00018 |
| 33 | 1.00023 | 0.00011 |
| 34 | 1.00015 | 0.00008 |

## 积分

另一个经常需要借助数学算法解决的问题是函数的积分。函数的积分可以直观地理解为函数图像下的面积，它在金融、工程和物理学中有着广泛的应用。期权分析中使用的几种算法需要利用数值方法计算积分，其技术与本节所介绍的方法类似。

函数可以通过解析法或数值法进行积分。对于某些函数，可以找到解析解，即一个可以直接计算以求得函数在两点之间积分的封闭公式。例如，多项式函数可以利用反导数轻松地进行解析积分。例如，如果函数是 `f(x) = x^2`，其反导数

![$$ F(x)=\frac{x³}{3}+C $$](img/371837_2_En_10_Chapter_TeX_Equc.png)

可用于计算两点 `a` 和 `b` 之间的积分值，结果为 `F(b) – F(a)`。

然而，许多函数过于复杂，无法进行解析积分。在这些情况下，需要使用数值算法，将函数分割成小部分，并在计算积分的过程中尽量减少误差。

在本节中，我将介绍一种最简单的积分技术——辛普森方法的实现。辛普森方法基于将需要积分的区域分解成大量非常小的片段。

首先，你需要定义一个类来呈现此求解方法的接口。`SimpsonsIntegration` 类包含数据成员，例如 `m_f`（一个指向待积分函数的引用）和 `m_numIntervals`（用于近似积分的区间数量）。

```
#include "MathFunction.hpp"
class SimpsonsIntegration {
public:
SimpsonsIntegration(MathFunction &f);
SimpsonsIntegration(const SimpsonsIntegration &p);
~SimpsonsIntegration();
SimpsonsIntegration &operator=(const SimpsonsIntegration &p);
double getIntegral(double a, double b);
void setNumIntervals(int n);
private:
MathFunction &m_f;
int m_numIntervals;
};
```

该类的实现在下一个代码片段中。该类使用一个默认的区间数量，以防你不想设置这个值。`DEFAULT_NUM_INTERVALS` 常量就是为此目的而设。

```
#include "Integration.hpp"
#include "MathFunction.hpp"
#include 
#include 
using std::cout;
using std::endl;
namespace  {
const int DEFAULT_NUM_INTERVALS = 100;
}
SimpsonsIntegration::SimpsonsIntegration(MathFunction &f)
: m_f(f),
m_numIntervals(DEFAULT_NUM_INTERVALS)
{
}
SimpsonsIntegration::SimpsonsIntegration(const SimpsonsIntegration &p)
: m_f(p.m_f),
m_numIntervals(p.m_numIntervals)
{
}
SimpsonsIntegration::~SimpsonsIntegration()
{
}
SimpsonsIntegration &SimpsonsIntegration::operator=(const SimpsonsIntegration &p)
{
if (this != &p)
{
m_f = p.m_f;
m_numIntervals = p.m_numIntervals;
}
return *this;
}
```

此实现的主要部分是 `getIntegral` 成员函数。该函数的两个参数定义了执行积分的区间。`intSize` 变量用于定义辛普森方法中每个区间的大小。

该算法的操作如下。对于所需区间的每个切片，你需要计算函数下的近似面积。辛普森方法使用的公式是

![$$ \frac{b-a}{6}\left\{f(a)+4f\left(\frac{a+b}{2}\right)+f(b)\right\} $$](img/371837_2_En_10_Chapter_TeX_Equd.png)

其中 `a` 和 `b` 是当前区间的起点和终点。该规则被认为是评估短区间内积分最有效的方法之一。

```
double SimpsonsIntegration::getIntegral(double a, double b)
{
double S = 0;
double intSize = (b - a)/m_numIntervals;
double x = a;
for (int i=0; i<m_numIntervals; ++i)
{
S += (intSize / 6) * ( m_f(x) + m_f(x+intSize) + 4* m_f ((x + x+intSize)/2) );
x += intSize;
}
return S;
}
```

该类还提供了一个更改区间数量的方法，从而可以提高方法的精度（但会增加运行时间）。

```
void SimpsonsIntegration::setNumIntervals(int n)
{
m_numIntervals = n;
}
```

为了测试此积分方法的结果，我提供了一个简单的数学函数作为示例。这里要积分的函数是 `sin(x)`。

```
// Example function
namespace  {
class SampleFunc : public MathFunction
{
public:
~SampleFunc();
double operator()(double x);
};
SampleFunc::~SampleFunc()
{
}
double SampleFunc::operator()(double x)
{
return sin(x);
}
}
```

主函数可以用作驱动程序来测试 `SimpsonsIntegration` 类。它创建了一个 `SimpleFunc` 实例，并用它来初始化一个 `SimpsonsIntegration` 对象。然后，这段代码将在区间 0.5 到 2.5 上调用 `getIntegral` 函数。接着，区间数量更改为 200，并再次执行相同的计算。

```
int main()
{
SampleFunc f;
SimpsonsIntegration si(f);
si.setNumIntervals(200);
double integral = si.getIntegral(0.5, 2.5);
cout << " the integral of the function is " << integral << endl;
si.setNumIntervals(200);
integral = si.getIntegral(0.5, 2.5);
cout << " the integral of the function with 200 intervals is "
<< integral << endl;
return 0;
}
```

该函数的结果如下：

```
the integral of the function is 1.67876
the integral of the function with 200 intervals is 1.67873
```

这是一种非常有效的方法，即使只使用四个区间，在这种情况下也能获得合理的近似值。

## 完整代码

以下是本章中使用的代码：

# 数学函数与数值方法示例

## `MathFunction.hpp`

```cpp
//
//  MathFunction.hpp
#ifndef MathFunction_hpp
#define MathFunction_hpp
#include 
#include 
class MathFunction {
public:
virtual ~MathFunction() {}
virtual double operator()(double x) = 0;
private:
// 这只是一个接口
};
//
//  Polynomial 的形式为 c_1 x^n + c_2 x^n-1 + ....  + c_n-1 x¹ + c_n
class PolynomialFunction : public MathFunction {
public:
PolynomialFunction(const std::vector &coef);
PolynomialFunction(const PolynomialFunction &p);
virtual ~PolynomialFunction();
PolynomialFunction &operator=(const PolynomialFunction &p);
virtual double operator()(double x) override;
private:
std::vector m_coeficients;
};
#endif /* MathFunction_hpp */
```

## `MathFunction.cpp`

```cpp
//
//  MathFunction.cpp
#include "MathFunction.hpp"
#include 
using std::cout;
using std::endl;
PolynomialFunction::PolynomialFunction(const std::vector &coef)
: m_coeficients(coef)
{
}
PolynomialFunction::PolynomialFunction(const PolynomialFunction &p)
: m_coeficients(p.m_coeficients)
{
}
PolynomialFunction::~PolynomialFunction()
{
}
PolynomialFunction &PolynomialFunction::operator=(const PolynomialFunction &p)
{
if (this != &p)
{
m_coeficients = p.m_coeficients;
}
return *this;
}
double PolynomialFunction::operator()(double x)
{
int n = (int)m_coeficients.size();
double y = 0;
int i;
for (i=0; i
#include 
using std::endl;
using std::cout;
namespace {
const double DEFAULT_ERROR = 0.0001;
}
NewtonMethod::NewtonMethod(MathFunction &f, MathFunction &derivative)
: m_f(f),
m_derivative(derivative),
m_error(DEFAULT_ERROR)
{
}
NewtonMethod::NewtonMethod(MathFunction &f, MathFunction &derivative, double error)
: m_f(f),
m_derivative(derivative),
m_error(error)
{
}
NewtonMethod::NewtonMethod(const NewtonMethod &p)
: m_f(p.m_f),
m_derivative(p.m_derivative),
m_error(p.m_error)
{
}
NewtonMethod::~NewtonMethod()
{
}
NewtonMethod &NewtonMethod::operator=(const NewtonMethod &p)
{
if (this != &p)
{
m_f = p.m_f;
m_derivative = p.m_derivative;
m_error = p.m_error;
}
return *this;
}
double NewtonMethod::getFunctionRoot(double x0)
{
double x1 = x0;
do
{
x0 = x1;
cout  m_error);
return x1;
}
// ---- 用作示例的函数
namespace {
class SampleFunction : public MathFunction {
public:
virtual ~SampleFunction();
virtual double operator()(double value);
};
SampleFunction::~SampleFunction()
{
}
double SampleFunction::operator ()(double x)
{
return (x-1)*(x-1)*(x-1);
}
class Derivative : public MathFunction {
public:
virtual ~Derivative();
virtual double operator()(double value);
};
// 表示示例函数的导数
Derivative::~Derivative()
{
}
double Derivative::operator ()(double x)
{
return 3*(x-1)*(x-1);
}
}
int main()
{
SampleFunction f;
Derivative df;
NewtonMethod nm(f, df);
cout 
#include 
using std::cout;
using std::endl;
namespace  {
const int DEFAULT_NUM_INTERVALS = 100;
}
SimpsonsIntegration::SimpsonsIntegration(MathFunction &f)
: m_f(f),
m_numIntervals(DEFAULT_NUM_INTERVALS)
{
}
SimpsonsIntegration::SimpsonsIntegration(const SimpsonsIntegration &p)
: m_f(p.m_f),
m_numIntervals(p.m_numIntervals)
{
}
SimpsonsIntegration::~SimpsonsIntegration()
{
}
SimpsonsIntegration &SimpsonsIntegration::operator=(const SimpsonsIntegration &p)
{
if (this != &p)
{
m_f = p.m_f;
m_numIntervals = p.m_numIntervals;
}
return *this;
}
double SimpsonsIntegration::getIntegral(double a, double b)
{
double S = 0;
double intSize = (b - a)/m_numIntervals;
double x = a;
for (int i=0; i<m_numIntervals; ++i)
{
S += (intSize / 6)
* ( m_f(x) + m_f(x+intSize) + 4* m_f ((x + x+intSize)/2) );
x += intSize;
}
return S;
}
void SimpsonsIntegration::setNumIntervals(int n)
{
m_numIntervals = n;
}
// 示例函数
namespace  {
class SampleFunc : public MathFunction
{
public:
~SampleFunc();
double operator()(double x);
};
SampleFunc::~SampleFunc()
{
}
double SampleFunc::operator()(double x)
{
return sin(x);
}
}
int main()
{
SampleFunc f;
SimpsonsIntegration si(f);
si.setNumIntervals(4);
double integral = si.getIntegral(0.5, 2.5);
cout << " the integral of the function is " << integral << endl;
si.setNumIntervals(100);
integral = si.getIntegral(0.5, 2.5);
cout << " the integral of the function with 200 intervals is " << integral << endl;
return 0;
}
```

## 结论

数值算法是期权与衍生品分析系统的主要组成部分之一。这些算法经过数十年的精炼，其中许多已用 C++ 实现，用于期权定价及相关任务。

在本章中，你看到了几个数值算法的示例，并了解了如何高效地实现它们。我首先解释了如何将数学函数建模为独立于底层算法的类。你还学习了如何创建一个通用的多项式函数类，该类使用霍纳方法高效地计算函数在每个点的值。

接下来，你学习了如何使用牛顿法求解方程的根。这种传统方法利用函数的导数来估算其根的值，并不断改进这一估算，直到找到解。你了解了如何利用前面章节开发的工具相对容易地实现这一方法。

最后，本章还涵盖了函数积分这一重要问题。要计算函数的积分，你需要在给定范围内对函数求值，并利用这些值来估算函数图形所覆盖的面积。通过这里介绍的算法方法，你学习了如何实现最常用的函数积分技术之一，即辛普森法。

虽然本章介绍了简单的数值技术，但在下一章中，你将学习如何将这些技术结合起来，以解决分析期权及类似衍生品时出现的一些复杂微分方程。