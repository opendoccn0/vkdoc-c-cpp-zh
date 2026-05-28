# 18. 数值处理 – 第一部分

STL 包含了多种加速数值处理的类和算法。这些结构在数值计算较少的应用中也同样方便。本章是介绍 C++ 数值库中主流类和算法的两章中的第一章。涵盖的主题包括：

*   数学常量

*   复数

*   随机数生成器

*   随机数分布

本章中的一些讨论默认读者已具备某些数学学科的基础知识。如果您需要复习，附录 B 提供了一些可供参考的资料。

## 数学常量

C++ 编程语言直到 C++20 才将常用数学常量的库定义纳入标准。在此之前，大型程序中经常出现使用 `const` 或 `constexpr` 重复定义通用常量（如 `π` 和 `e`）的情况。在遗留的 C++ 代码中，数学常量通常通过预处理器指令 `#define` 来定义。

C++ 数值库包含多个预初始化的常量变量模板，如表 18-1 所示。这些模板位于命名空间 `std::numbers` (`<numbers>`) 中。例如，数学常量 `π` 可以在代码中通过 `std::numbers::pi_v<T>` 实现，其中 `T` 对应 `float`、`double` 或 `long double`。表 18-1 还展示了相应的 `inline constexpr double` 别名。

**表 18-1**

命名空间 `std::numbers` 的数学常量

| 模板形式 | 别名 (`inline constexpr double`) | 常量 |
| --- | --- | --- |
| `e_v<T>` | `e` | 数学常量 `e` (2.71828…) |
| `log2e_v<T>` | `log2e` | log[2]`e` |
| `log10e_v<T>` | `log10e` | log[10]`e` |
| `pi_v<T>` | `pi` | 数学常量 `π` (3.14159…) |
| `inv_pi_v<T>` | `inv_pi` | 1/`π` |
| `inv_sqrtpi_v<T>` | `inv_sqrtpi` | ![$$ 1/\sqrt{\pi } $$](img/620057_1_En_18_Chapter_TeX_IEq1.png) |
| `ln2_v<T>` | `ln2` | ln 2 |
| `ln10_v<T>` | `ln10` | ln 10 |
| `sqrt2_v<T>` | `sqrt2` | ![$$ \sqrt{2} $$](img/620057_1_En_18_Chapter_TeX_IEq2.png) |
| `sqrt3_v<T>` | `sqrt3` | ![$$ \sqrt{3} $$](img/620057_1_En_18_Chapter_TeX_IEq3.png) |
| `inv_sqrt3_v<T>` | `inv_sqrt3` | ![$$ \frac{1}{\sqrt{3}} $$](img/620057_1_En_18_Chapter_TeX_IEq4.png) |
| `egamma_v<T>` | `egamma` | 欧拉-马歇罗尼常数 `γ` (0.57721…) |
| `phi_v<T>` | `phi` | 黄金比例常数 ![$$ \varphi =\frac{\left(1+\sqrt{5}\right)}{2} $$](img/620057_1_En_18_Chapter_TeX_IEq5.png) (1.61803…) |

表 18-1 中展示的一些数学常量已在之前的章节中使用过。本节中的示例将重点介绍更多用法。

在代码清单 18-1-1 中，示例函数 `Ch18_01_ex1()` 使用黄金比例常量 `φ` 和以下公式计算斐波那契数：

![$$ {F}_n=\frac{\varphi^n-{\left(-\varphi \right)}^{-n}}{2\varphi -1} $$](img/620057_1_En_18_Chapter_TeX_Equa.png)

```cpp
//-------------------------------------------------------------------------
// Ch18_01_ex.cpp
//-------------------------------------------------------------------------
#include <numbers>
#include <vector>
#include <print>
#include <numeric>
#include <cmath>
#include "Ch18_01.h"
#include "MT.h"

void Ch18_01_ex1()
{
    // 使用黄金比例计算斐波那契数
    bool add_nl {false};
    std::println("\n 使用黄金比例计算斐波那契数");
    for (int n = 0; n < 20; ++n)
    {
        auto t1 = std::pow(std::numbers::phi, n);
        auto t2 = std::pow(-std::numbers::phi, -n);
        auto fib = (t1 - t2) / (2.0 * std::numbers::phi - 1.0);
        const char* s = (add_nl) ? "\n" : "    ";
        std::print("{:4d}  {:10.4f} {:s}", n, fib, s);
        add_nl = !add_nl;
    }
}
```
代码清单 18-1-1
示例 `Ch18_01` – `Ch18_01_ex1()`

在函数 `Ch18_01_ex1()` 中，`std::numbers::phi` 是 `std::numbers::phi_v<double>` 的别名。对于 `float` 或 `long double` 类型的数学常量，库中没有定义别名。要使用这些类型进行计算，必须使用常量的模板形式（例如，`std::numbers::phi_v<float>` 或 `std::numbers::phi_v<long double>`）。你也可以定义自己的别名（例如，`using phi_f32 = std::numbers::phi_v<float>`）。

示例函数 `Ch18_01_ex2()` 如代码清单 18-1-2 所示，演示了如何在 lambda 表达式中使用模板常量 `std::numbers::pi_v<>`。请注意，lambda 表达式 `calc_area()` 指定了一个显式的浮点模板参数，该参数用于通过 `std::numbers::pi_v<T>` 计算圆的面积。

```cpp
void Ch18_01_ex2()
{
    const char* fmt = "{:12.6f} ";
    constexpr size_t epl_max {5};
    constexpr size_t n {10};

    std::vector<float> radii_f(n);
    std::vector<double> radii_d(n);
    std::iota(radii_f.begin(), radii_f.end(), 1.0f);
    std::iota(radii_d.begin(), radii_d.end(), 1.0);

    // 使用 std::numbers::pi_v
    auto calc_area = [](T r) requires std::floating_point<T>
    { return r * r * std::numbers::pi_v<T>; };

    // 计算圆的面积 (float)
    std::vector<float> areas_f {};
    for (auto r : radii_f)
        areas_f.push_back(calc_area(static_cast<float>(r)));
    MT::print_ctr("\nareas_f:\n", areas_f, fmt, epl_max);

    // 计算圆的面积 (double)
    std::vector<double> areas_d {};
    for (auto r : radii_d)
        areas_d.push_back(calc_area(static_cast<double>(r)));
    MT::print_ctr("\nareas_d:\n", areas_d, fmt, epl_max);
}
```
代码清单 18-1-2
示例 `Ch18_01` – `Ch18_01_ex2()`

你可能已经注意到，表 18-1 中包含了一些“不常见”的数学常量。例如，为什么要定义 log[10]`e` (`std::numbers::log10e<T>`)？原因在于，这个值可以用来计算任意底数的对数^(⁴⁸)，公式如下：

![$$ {\log}_b\;x={\log}_e\;x\;\left({\log}_{10}\;e/{\log}_{10}\;b\right) $$](img/620057_1_En_18_Chapter_TeX_Equb.png)

## 示例代码：使用复数进行对数计算

示例函数 `Ch18_01_ex3()` 如代码清单 18-1-3 所示，利用此公式计算以 3 和 5 为底的对数。`Ch18_01_ex3()` 的开头语句 `using namespace std::numbers;` 将 `std::numbers` 的成员导入当前作用域。接下来是 lambda 表达式 `log_b_x` 的定义。请注意，这里直接使用了 `log10e_v<T>`，而没有使用命名空间前缀。

```cpp
void Ch18_01_ex3()
{
    using namespace std::numbers;
    const char* fmt = "{:8.4f}";
    constexpr size_t epl_max {10};
    constexpr size_t n_f {81};
    constexpr size_t n_d {125};
    std::vector<float> vec0_f(n_f);
    std::vector<double> vec0_d(n_d);
    std::iota(vec0_f.begin(), vec0_f.end(), 1.0f);
    std::iota(vec0_d.begin(), vec0_d.end(), 1.0);
    // 计算以 b 为底 x 的对数
    auto log_b_x = [](T b, T x) requires std::floating_point<T>
    { return std::log(x) * log10e_v<T> / std::log10(b); };
    // 计算 log3 值 (float)
    std::println("\nlog3 values of [{:d}, {:d}]: ", 1, n_f);
    std::vector<float> vec_f {};
    for (auto x : vec0_f)
        vec_f.push_back(log_b_x(3.0f, static_cast<float>(x)));
    MT::print_ctr("", vec_f, fmt, epl_max);
    // 计算 log5 值 (double)
    std::println("\nlog5 values of [{:d}, {:d}]: ", 1, n_d);
    std::vector<double> vec_d {};
    for (auto x : vec0_d)
        vec_d.push_back(log_b_x(5.0, static_cast<double>(x)));
    MT::print_ctr("", vec_d, fmt, epl_max);
}
```
代码清单 18-1-3
示例 Ch18_01 – `Ch18_01_ex3()`

在随后的代码块中，`Ch18_01_ex3()` 通过 `log_b_x(3.0f, static_cast<float>(x))` 计算 `vec0_f` 中每个值的 `log[3]*x*`。`Ch18_01_ex3()` 的最后一个代码块计算 `vec0_d` 中每个值的 `log[5]*x*`。以下是示例 Ch18_01 的结果：

```
----- 示例 Ch18_01 的结果 -----
----- Ch18_01_ex1() -----
使用黄金比例计算斐波那契数列
0      0.0000        1      1.0000
2      1.0000        3      2.0000
4      3.0000        5      5.0000
6      8.0000        7     13.0000
8     21.0000        9     34.0000
10     55.0000       11     89.0000
12    144.0000       13    233.0000
14    377.0000       15    610.0000
16    987.0000       17   1597.0000
18   2584.0000       19   4181.0000
----- Ch18_01_ex2() -----
areas_f:
3.141593    12.566371    28.274334    50.265484    78.539818
113.097336   153.938049   201.061935   254.469009   314.159271
areas_d:
3.141593    12.566371    28.274334    50.265482    78.539816
113.097336   153.938040   201.061930   254.469005   314.159265
----- Ch18_01_ex3() -----
[1, 81] 区间内以 3 为底的对数值：
0.0000  0.6309  1.0000  1.2619  1.4650  1.6309  1.7712  1.8928  2.0000  2.0959
2.1827  2.2619  2.3347  2.4022  2.4650  2.5237  2.5789  2.6309  2.6801  2.7268
2.7712  2.8136  2.8540  2.8928  2.9299  2.9656  3.0000  3.0331  3.0650  3.0959
3.1257  3.1546  3.1827  3.2098  3.2362  3.2619  3.2868  3.3111  3.3347  3.3578
3.3802  3.4022  3.4236  3.4445  3.4650  3.4850  3.5046  3.5237  3.5425  3.5609
3.5789  3.5966  3.6139  3.6309  3.6476  3.6640  3.6801  3.6960  3.7115  3.7268
3.7419  3.7567  3.7712  3.7856  3.7997  3.8136  3.8273  3.8408  3.8540  3.8671
3.8801  3.8928  3.9053  3.9177  3.9299  3.9420  3.9539  3.9656  3.9772  3.9887
4.0000
[1, 125] 区间内以 5 为底的对数值：
0.0000  0.4307  0.6826  0.8614  1.0000  1.1133  1.2091  1.2920  1.3652  1.4307
1.4899  1.5440  1.5937  1.6397  1.6826  1.7227  1.7604  1.7959  1.8295  1.8614
1.8917  1.9206  1.9482  1.9746  2.0000  2.0244  2.0478  2.0704  2.0922  2.1133
2.1337  2.1534  2.1725  2.1911  2.2091  2.2266  2.2436  2.2602  2.2763  2.2920
2.3074  2.3223  2.3370  2.3512  2.3652  2.3789  2.3922  2.4053  2.4181  2.4307
2.4430  2.4550  2.4669  2.4785  2.4899  2.5011  2.5121  2.5229  2.5335  2.5440
2.5542  2.5643  2.5743  2.5841  2.5937  2.6032  2.6125  2.6217  2.6308  2.6397
2.6486  2.6572  2.6658  2.6743  2.6826  2.6908  2.6990  2.7070  2.7149  2.7227
2.7304  2.7380  2.7456  2.7530  2.7604  2.7676  2.7748  2.7819  2.7889  2.7959
2.8028  2.8095  2.8163  2.8229  2.8295  2.8360  2.8424  2.8488  2.8551  2.8614
2.8675  2.8737  2.8797  2.8857  2.8917  2.8976  2.9034  2.9092  2.9149  2.9206
2.9262  2.9318  2.9373  2.9428  2.9482  2.9536  2.9589  2.9642  2.9694  2.9746
2.9798  2.9849  2.9900  2.9950  3.0000
```

## 复数

形如 `z` = `a` + `bi`（其中 `a` 和 `b` 均为实数）的数称为复数。注意，复数 `z` 包含两个部分：实部 `a` 和虚部 `b`。符号 `i` 表示 ![$$ \sqrt{-1} $$](img/620057_1_En_18_Chapter_TeX_IEq6.png)，且 `i`² = −1。复数常用于解决仅用实数无法解决的各类数学问题，在科学和工程应用中广泛使用。

本节中的源代码示例演示了如何使用复数以及 `std::complex` 类进行基本算术运算和其他操作。如果复数与您的编程工作无关，可以快速浏览或跳过本节。

清单 18-2-1 示例 Ch18_02 – Ch18_02_ex1()

清单 18-2-1 展示了示例 `Ch18_02_ex1()` 的源代码。该示例演示了如何定义 `std::complex` 类型的对象，并涵盖了使用 `std::complex` 值进行常见算术运算的方法。`Ch18_02_ex1()` 中的初始语句 `using namespace std::complex_literals` 启用了虚数的复数字面量后缀。稍后将详细介绍这一点。

```
//-------------------------------------------------------------------------
// Ch18_02_ex.cpp
//-------------------------------------------------------------------------
#include 
#include 
#include 
#include "Ch18_02.h"
#include "MTH.h"
void Ch18_02_ex1()
{
    using namespace std::complex_literals;
    // 复数变量
    std::complex z0 {};                 // 0 + 0i
    std::complex z1 {3.0, 4.0};
    std::complex z2 {7.0, -3.0};
    std::println("\nz0: ({:.3f}, {:.3f})", z0.real(), z0.imag());
    std::println("z1: ({:.3f}, {:.3f})", z1.real(), z1.imag());
    std::println("z2: ({:.3f}, {:.3f})", z2.real(), z2.imag());
    // 复数算术运算
    std::complex z3 = z1 + z2;
    std::complex z4 = z1 - z2;
    std::complex z5 = z1 * z2;
    std::complex z6 = z1 / z2;
    std::println("\nz3: ({:.3f}, {:.3f})", z3.real(), z3.imag());
    std::println("z4: ({:.3f}, {:.3f})", z4.real(), z4.imag());
    std::println("z5: ({:.3f}, {:.3f})", z5.real(), z5.imag());
    std::println("z6: ({:.3f}, {:.3f})", z6.real(), z6.imag());
    // 更多复数算术运算（使用复数字面量）
    z1 += 1.0 + 2.0i;
    z2 -= 2.0;
    z3 *= 4.0i;
    std::complex z7 = z1 + 1.5 + 3.0i;
    std::println("\nz1: ({:.3f}, {:.3f})", z1.real(), z1.imag());
    std::println("z2: ({:.3f}, {:.3f})", z2.real(), z2.imag());
    std::println("z3: ({:.3f}, {:.3f})", z3.real(), z3.imag());
    std::println("z7: ({:.3f}, {:.3f})", z7.real(), z7.imag());
    // 关系运算
    std::complex z8 {4.0, 6.0};
    std::complex z9 {5.0, 12.0};
    std::println("\nz8: ({:.3f}, {:.3f})", z8.real(), z8.imag());
    std::println("z9: ({:.3f}, {:.3f})", z9.real(), z9.imag());
    std::println("z8 == z9: {:s}", z8 == z9);
    std::println("z8 != z9: {:s}", z8 != z9);
    std::println("z9 == (4.0 + 6.0i): {:s}", z9 == 4.0 + 6.0i);
    std::println("z9 != (4.0 + 6.0i): {:s}", z9 != 4.0 + 6.0i);
}
```

## 代码解释

`Ch18_02_ex1()` 开头的代码块定义了三个 `std::complex<double>` 类型的值。第一个值 `std::complex<double> z0 {}` 对应一个复数变量，其实部和虚部均为 `double` 类型且等于 `0.0`（即 `z0 = 0.0 + 0.0i`）。模板类 `std::complex` 还支持 `float` 和 `long double` 值类型。接下来的两条语句 `std::complex<double> z1 {3.0, 4.0}` 和 `std::complex<double> z2 {7.0, -3.0}` 分别将 `z1` 设置为 `3.0 + 4.0i`，将 `z2` 设置为 `7.0 – 3.0i`。随后的一组 `std::println()` 语句打印了 `z0`、`z1` 和 `z2`。请注意，在这些语句中，`std::complex` 的成员函数 `real()` 和 `imag()` 用于获取 `std::complex` 值的实部和虚部。

下一个代码块演示了如何使用 `std::complex` 值执行基本算术运算。得益于运算符重载，使用 `std::complex` 值进行复数算术运算与使用基本类型进行普通算术运算非常相似。表 18-2 详细说明了四种基本算术运算背后的数学原理。

表 18-2 使用复数进行的基本算术运算

| 运算 | 计算 |
| --- | --- |
| 加法 | *z*[1] + *z*[2] = (*a*[1] + *a*[2]) + (*b*[1] + *b*[2])*i* |
| 减法 | *z*[1] − *z*[2] = (*a*[1] − *a*[2]) + (*b*[1] − *b*[2])*i* |
| 乘法 | *z*[1]*z*[2] = (*a*[1]*a*[2] − *b*[1]*b*[2]) + (*a*[1]*b*[2] + *b*[1]*a*[2])*i* |
| 除法 | ![$$ \frac{z_1}{z_2}=\frac{a_1{a}_2+{b}_1{b}_2}{a_2²+{b}_2²}+\frac{b_1{a}_2-{a}_1{b}_2}{a_2²+{b}_2²}i $$](img/620057_1_En_18_Chapter_TeX_IEq7.png) |

`Ch18_02_ex1()` 中的第三个代码块使用 `std::complex` 对象和复数字面量执行算术计算。该块的第一个语句 `z1 += 1.0 + 2.0i` 将复数字面量 `1.0 + 2.0i` 加到 `z1` 上。在执行此表达式期间，`1.0` 被加到 `z1.real()`，`2.0` 被加到 `z1.imag()`。请注意复数字面量后缀 `i` 的使用，它表示 `2.0` 是一个 `std::complex` 虚数值。如果没有此后缀，`3.0` 将被加到 `z1.real()`。下一个语句 `z2 -= 2.0` 从 `z2.real()` 中减去 `2.0`。执行 `z3 *= 4.0i` 计算 `z3 *= 0 + 4.0i`。最后，`std::complex<double> z7 = z1 + 1.5 + 3.0i` 将 `z1` 与 `1.5 + 2.0i` 相加，并将结果保存到 `z7`。再次强调，需要使用 `i` 后缀来表示虚部。

`Ch18_02_ex1()` 的最后一个代码块演示了如何使用 `operator==` 和 `operator!=` 比较两个 `std::complex` 值。与普通数字不同，不能使用 `operator<` 或 `operator>` 比较两个复数。然而，复数的模是可以比较的，您很快就会学习如何计算它。

## 示例 Ch18_02_ex2() 简介

示例 `Ch18_02_ex2()`，如清单 18-2-2 所示，演示了使用 `std::complex` 值的几个常见函数的用法。在此示例中，执行 `auto z1_abs = std::abs(z1)` 计算 `z1` 的模（`std::hypot(std::real(z1), std::imag(z1))`）。在此表达式中，`z1_abs` 的值类型与 `z1` 的值类型相对应（即，它是一个 `double`）。下一个语句 `auto z1_arg = std::arg(z1)` 计算 `z1` 的相位角（`std::atan2(std::imag(z1), std::real(z1))`）。与 `z1_abs` 一样，`z1_arg` 的值类型是 `double`。执行 `auto z1_conj = std::conj(z1)` 计算 `z1` 的共轭复数，这意味着它会翻转 `z1` 虚部的符号。

# 复数与离散傅里叶变换

## 复数函数示例

类 `std::complex` 支持多种常见的复数数学函数，包括三角函数（`std::cos()`、`std::sin()`、`std::tan()` 等）、对数函数（`std::exp()`、`std::log()`、`std::log10()`）和双曲函数（`std::cosh()`、`std::sinh()` 等）。这些函数执行的数学运算与其实数对应函数不同。一种基于复数算术和 `std::exp()` 的常用算法是离散傅里叶变换（DFT）。

### 代码清单 18-2-2

```
void Ch18_02_ex2()
{
// 使用常见的复数函数
std::complex z1 {3.0, 4.0};
auto z1_abs = std::abs(z1);
auto z1_arg = std::arg(z1);
auto z1_conj = std::conj(z1);
std::println("\nz1:      ({:.3f}, {:.3f})", z1.real(), z1.imag());
std::println("z1_abs:  {:.4f}", z1_abs);
std::println("z1_arg:  {:.4f} radians", z1_arg);
std::println("z1_arg:  {:.4f} degrees)", MTH::rad_to_deg(z1_arg));
std::println("z1_conj: ({:.4f}, {:.4f})", z1_conj.real(), z1_conj.imag());
}
```

**示例 Ch18_02 – `Ch18_02_ex2()`**

## DFT 定义与实现

标准 DFT 将采样的时域信号分解为其组成频率。在数学上，DFT 定义如下：

$$ {X}_k={\sum}_{n=0}^{N-1}{x}_n\bullet {e}^{-i\left(\frac{2\pi kn}{N}\right)}\kern1em k=0,1,\dots N-1 $$

在此方程中，*x* 是输入（实数或复数）时域信号，X 是输出（复数）频谱，*N* 表示 *x* 和 *X* 中的值的数量。要从其 DFT 频谱恢复时域信号，使用以下逆方程：

$$ {x}_n=\frac{1}{N}{\sum}_{k=0}^{N-1}{X}_k\bullet {e}^{i\left(\frac{2\pi kn}{N}\right)}\kern1em n=0,1,\dots N-1 $$

DFT 广泛应用于信号处理应用，并且已有大量著作论述其基础数学。附录 B 包含一个有价值的参考资料，您可以查阅以获取更多信息。对于下一个源代码示例，关于 DFT 方程需要认识到的最重要的性质是，它们对两个复数的乘积求和。另外，请注意 DFT 方程及其逆方程仅在指数项和前因子 $$ \frac{1}{N} $$ 的符号上有所不同。

### 代码清单 18-2-3-1：`MTH::dft()`

清单 18-2-3-1 显示了模板函数 `MTH::dft()` 的源代码，该函数使用先前定义的方程计算 DFT 或逆 DFT。`MTH::dft()` 的起始代码块实例化 `std::vector<std::complex<T>> result(N)` 以保存计算结果。下一个语句 `const T sign = (inv) ? 1 : -1` 设置 `sign` 以确保正确计算正常或逆 DFT。

```
template  requires std::floating_point
std::vector> dft(const std::vector>& x, bool inv)
{
// 创建结果向量
const size_t N = x.size();
std::vector> result(N);
// 为正常或逆变换设置符号
const T sign = (inv) ? 1 : -1;
for (size_t k = 0; k  sum {};
for (size_t n = 0; n  * n * static_cast(k) / N;
std::complex t2(0, sign * t1);
// 使用 std::exp(std::complex)
sum += x[n] * std::exp(t2);
}
// 应用前因子
if (inv)
sum /= static_cast(N);
result[k] = sum;
}
return result;
}
```

`MTH::dft()` 中的两个嵌套 `for` 循环执行实际的 DFT 计算。内部 `for` 循环中的前两个语句 `T t1 = 2 * std::numbers::pi_v<T> * n * static_cast<T>(k) / N` 和 `std::complex<T> t2(0, sign * t1)` 计算 `std::exp()` 的指数。请注意，`T t2` 的实部为零。下一个语句 `sum += x[n] * std::exp(t2)` 将复数值 `x[n]` 和 `std::exp(t2)` 的乘积加到 `sum`。执行内部 for 循环后，`MTH::dft()` 应用前因子（如果需要）并将 `sum` 保存到 `result[k]`。

### 代码清单 18-2-3-2：`Ch18_02_ex3()`

清单 18-2-3-2 显示了示例 `Ch18_02_ex3()` 的源代码。此清单以模板函数 `print_complex_vec()` 的定义开头，该函数打印参数 `std::vector<std::complex<T>>& x` 的元素。

```
template  requires std::floating_point
void print_complex_vec(const char* msg, const std::vector>& x,
T eps = 0)
{
std::print("{:s}", msg);
for (const std::complex& z : x)
{
T re = z.real();
T im = z.imag();
// 归零（仅用于显示目的）
if (eps > 0)
{
if (fabs(re) > x
{
{1.0}, {3.0 - 1.0i}, {5.0i}, {-1.0 + 2.0i},
{-8.0 - 3.0i}, {7.0 - 4.0i}, {5.0 + 11.0i}, {-6.0 - 2.0i}
};
print_complex_vec("\n 原始信号 x:\n", x);
// 计算离散傅里叶变换
std::vector> X = MTH::dft(x, false);
print_complex_vec("\nDFT 信号 X:\n", X);
// 计算逆离散傅里叶变换
std::vector> X_inv = MTH::dft(X, true);
print_complex_vec("\n 逆 DFT 信号 X_inv:\n", X_inv, eps);
}
```

`Ch18_02_ex3()` 的执行始于测试输入信号 `std::vector<std::complex<double>> x` 的初始化。用于初始化 `x` 的值是任意的。在下一个代码块中，`Ch18_02_ex3()` 通过 `std::vector<std::complex<double>> X = MTH::dft(x, false)` 来计算 `x` 的 DFT。`Ch18_02_ex3()` 中的最后一个代码块利用 `std::vector<std::complex<double>> X_inv = MTH::dft(X, true)` 来演示逆 DFT 的计算。请注意结果部分中，向量 `x` 和 `X_inv` 中的值是相等的。

**示例 Ch18_02 – `Ch18_02_ex3()`**

## 总结

示例 Ch18_02 的主要目的是演示 `std::complex` 值和 `std::complex` 数学函数的其他用法。大多数数学库和信号处理应用程序都使用快速傅里叶变换（FFT）来计算 DFT。该算法的优势在于其改进的时间复杂度，即 *O*(*n* log *n*)，而 DFT 的时间复杂度为 *O*(*n*²)。以下是示例 Ch18_02 的结果。

## 随机数生成

随机数生成是许多应用程序的一项必要任务。例如，游戏程序通常需要模拟掷骰子、发牌或自然现象中的不可预测性。计算机化生成用于软件测试和调试的合成数据集是随机数生成的另一个常见用途。为了满足这些及其他用例，`STL` 定义了多个类，这些类为各种普通和特殊用途的随机数生成提供了便利。以下是这些类的简要描述：

*   `均匀随机位生成器` – 针对函数对象的概念^(⁵⁰)，该函数对象从一个值范围内生成一个无符号整数值。理想情况下，该范围内的每个值被生成的概率相等。

*   `随机数引擎` – 一种特定类型的均匀随机位生成器，它包含一个熵源（即随机性程度）。

*   `随机数引擎适配器` – 调整底层随机数引擎的输出，以改变其生成特性。

*   `随机数生成器` – 结合了一个随机数引擎和一个可选的随机数引擎适配器。

*   `随机数分布` – 调整随机数生成器的输出，使其符合概率密度函数。

随着本章内容的深入，你将了解更多关于这些类类型的信息。

`STL` 的随机数引擎和引擎适配器为具备必要统计专业知识的人员提供了大量的算法灵活性。对于我们其他人来说，`STL` 使用实现既定算法的参数预定义了多个随机数生成器。这些生成器如表 `18-3` 所示，适用于许多用例，但密码学是一个明显的例外。

表 `18-3`

随机数生成器

| 生成器 | 引擎 | 适配器 |
| --- | --- | --- |
| `minstd_rand0` | `linear_congruential_engine` | |
| `minstd_rand` | `linear_congruential_engine` | |
| `mt19937` | `mersenne_twister_engine` | |
| `mt19937_64` | `mersenne_twister_engine` | |
| `ranlux24_base` | `subtract_with_carry_engine` | |
| `ranlux48_base` | `subtract_with_carry_engine` | |
| `ranlux24` | 同 `ranlux24_base` | `discard_block_engine` |
| `ranlux48` | 同 `ranlux48_base` | `discard_block_engine` |
| `knuth_b` | 同 `minstd_rand0` | `shuffle_order_engine` |
| `default_random_engine` | 由实现定义 | |

表 `18-3` 中显示的所有类都属于命名空间 `std`。关于各种随机数生成器之间算法差异的讨论超出了本书的范围和我的专业知识，但基本上涉及计算开销与改进的统计随机性之间的权衡。附录 `B` 包含一些参考资料，你可以查阅以获取更多信息。

每个 `STL` 随机数生成器类都设计为与随机数分布一起使用。随机数分布转换由随机数引擎生成的输出，以产生符合概率密度函数的随机值。表 `18-4` 列出了 `STL` 的随机数分布类。与引擎类一样，此表中显示的所有类都在命名空间 `std` 中定义。

表 `18-4`

随机数分布类

| 分布类别 | 类名 | 数据类型 |
| --- | --- | --- |
| 均匀分布 | `uniform_int_distribution` | 整数 |
| | `uniform_real_distribution` | 浮点数 |
| 伯努利分布 | `bernoulli_distribution` | `bool` |
| | `binomial_distribution` | 整数 |
| | `negative_binomial_distribution` | 整数 |
| | `geometric_distribution` | 整数 |
| 泊松分布 | `poisson_distribution` | 整数 |
| | `exponential_distribution` | 浮点数 |
| | `gamma_distribution` | 浮点数 |
| | `weibull_distribution` | 浮点数 |
| | `extreme_value_distribution` | 浮点数 |
| 正态分布 | `normal_distribution` | 浮点数 |
| | `lognormal_distribution` | 浮点数 |
| | `chi_squared_distribution` | 浮点数 |
| | `cauchy_distribution` | 浮点数 |
| | `fisher_f_distribution` | 浮点数 |
| | `student_t_distribution` | 浮点数 |
| 采样分布 | `discrete_distribution` | 整数 |
| | `piecewise_constant_distribution` | 浮点数 |
| | `piecewise_linear_distribution` | 浮点数 |

如前所述，表 `18-4` 中显示的类主要模拟不同的概率密度函数。如果你曾经学过概率与统计课程，其中一些分布名称可能很熟悉。`ISO C++` 规范文档定义了每个分布类实现的确切概率密度函数。然而，用于生成指定分布的算法是由实现定义的。

### 使用生成器与分布

清单 `18-3-1` 展示了示例 `Ch18_03_ex1()` 的源代码。该示例演示了随机数生成器和随机数分布类的基本用法。

```
----- Ch18_02_ex1() -----
`z0`: (0.000, 0.000)
`z1`: (3.000, 4.000)
`z2`: (7.000, -3.000)
`z3`: (10.000, 1.000)
`z4`: (-4.000, 7.000)
`z5`: (33.000, 19.000)
`z6`: (0.155, 0.638)
`z1`: (4.000, 6.000)
`z2`: (5.000, -3.000)
`z3`: (-4.000, 40.000)
`z7`: (5.500, 9.000)
`z8`: (4.000, 6.000)
`z9`: (5.000, 12.000)
`z8 == z9`: false
`z8 != z9`: true
`z9 == (4.0 + 6.0i)`: false
`z9 != (4.0 + 6.0i)`: true
----- Ch18_02_ex2() -----
`z1`:      (3.000, 4.000)
`z1_abs`:  5.0000
`z1_arg`:  0.9273 radians
`z1_arg`:  53.1301 degrees)
`z1_conj`: (3.0000, -4.0000)
----- Ch18_02_ex3() -----
original signal `x`:
(   1.000000,    0.000000)
(   3.000000,   -1.000000)
(   0.000000,    5.000000)
(  -1.000000,    2.000000)
(  -8.000000,   -3.000000)
(   7.000000,   -4.000000)
(   5.000000,   11.000000)
(  -6.000000,   -2.000000)
DFT signal `X`:
(   1.000000,    8.000000)
(   1.585786,    6.585786)
( -17.000000,  -36.000000)
(  26.313708,   -2.000000)
(  -5.000000,   18.000000)
(   4.414214,    9.414214)
(  -7.000000,   -2.000000)
(   3.686292,   -2.000000)
inverse DFT signal `X_inv`:
(   1.000000,    0.000000)
(   3.000000,   -1.000000)
(   0.000000,    5.000000)
(  -1.000000,    2.000000)
(  -8.000000,   -3.000000)
(   7.000000,   -4.000000)
(   5.000000,   11.000000)
(  -6.000000,   -2.000000)
```

# 示例 Ch18_03：随机数生成与分布

## 1. 代码清单 18-3-1：基础随机数生成

```cpp
//-------------------------------------------------------------------------
// Ch18_03_ex.cpp
//-------------------------------------------------------------------------
#include <random>
#include <print>
#include <vector>
#include <string>
#include <fstream>
#include <format>

#include "Ch18_03.h"

void Ch18_03_ex1()
{
constexpr size_t n {60};
constexpr int rng_min {1};
constexpr int rng_max {100};
constexpr unsigned int rng_seed {42};

// 创建随机数生成器 (std::minstd_rand) 与分布
std::minstd_rand rng1(rng_seed);
std::uniform_int_distribution<int> dist1(rng_min, rng_max);

// 生成随机数（整数）
std::println("\n 使用生成器 std::minstd_rand 的随机值");

size_t add_nl = 0;

for (size_t i = 0; i < n; ++i)
{
int rng_val = dist1(rng1);
std::print("{:4d} ", rng_val);
if (++add_nl % 10 == 0)
std::println("");
}

// 创建另一个随机数生成器 (std::mt19937) 与浮点分布
std::mt19937 rng2(rng_seed);
std::uniform_real_distribution<float> dist2(rng_min, rng_max);

// 生成随机数（整数）
add_nl = 0;

for (size_t i = 0; i < n; ++i)
{
float rng_val = dist2(rng2);
std::print("{:7.2f} ", rng_val);
if (++add_nl % 10 == 0)
std::println("");
}
}

清单 18-3-1
示例 Ch18_03 – Ch18_03_ex1()
```

## 2. `Ch18_03_ex1()` 函数解析

在 `Ch18_03_ex1()` 的开头代码块中，语句 `std::minstd_rand rng1(rng_seed)` 实例化了一个随机数生成器 `std::minstd_rand` 的实例。参数 `rng_seed` 是生成器的种子值。种子值用于设置随机数生成器的内部状态。该值的实际使用方式因生成器而异。需要理解的关键点是，特定的种子值总是产生相同的“随机”值序列。换句话说，它是确定性的。这也是 STL 的随机数生成器及其底层算法常被称为伪随机的原因之一。在本节后面，你将学习如何创建非确定性的随机数生成器。

`Ch18_03_ex1()` 中的下一行 `std::uniform_int_distribution<int> dist1(rng_min, rng_max)` 实例化了一个随机数分布。类 `std::uniform_int_distribution` 生成在 `[rng_min, rng_max]` 范围内均匀分布的随机整数。换句话说，`[rng_min, rng_max]` 中的每个整数值被生成的概率相等。`Ch18_03_ex1()` 中的后续代码块利用 `rng1` 和 `dist1` 生成随机整数。在第一个 `for` 循环内部，执行 `rng_val = dist1(rng1)` 会返回一个在 `[rng_min, rng_max]` 范围内均匀分布的随机整数。

函数 `Ch18_03_ex1()` 还演示了如何实例化 `std::mt19937` 和 `std::uniform_real_distribution<float>` 类型的对象。类 `std::uniform_real_distribution<float>` 与其整数版本的不同之处在于，随机值是在半开区间 `[rng_min, rng_max)` 内均匀生成的。当前示例还突出了梅森旋转算法生成器类 `std::mt19937` 的使用。第二个 `for` 循环利用 `float rng_val = dist2(rng2)` 生成一个在 `[rng_min, rng_max)` 范围内的浮点随机值。这里值得指出的是，表 18-3 中列出的随机数生成器可以与表 18-4 中所示的任何随机数分布一起使用，这提供了极大的算法灵活性，也简化了实验过程。

## 3. 代码清单 18-3-2：正态分布示例

源代码示例 `Ch18_03_ex2()` 如清单 18-3-2 所示，重点展示了分布类 `std::normal_distribution` 的使用。

```cpp
void Ch18_03_ex2()
{
constexpr size_t num_iter {2};

for (size_t iter = 0; iter < num_iter; ++iter)
{
constexpr size_t n {20};
constexpr double rng_mean {0.0};
constexpr double rng_sd {1.0};
constexpr unsigned int rng_seed {42};

// 创建随机数生成器与正态分布
std::mt19937 rng(rng_seed);
std::normal_distribution<double> dist(rng_mean, rng_sd);

size_t add_nl {0};
std::println("\n 迭代 #{:d}", iter);

for (size_t i = 0; i < n; ++i)
{
double rng_val = dist(rng);
std::print("{:8.4f} ", rng_val);
if (++add_nl % 8 == 0)
std::println("");
}
}
}

清单 18-3-2
示例 Ch18_03 – Ch18_03_ex2()
```

### 3.1 正态分布原理

类 `std::normal_distribution` 使用以下概率密度函数生成浮点随机数：

$$ p\left(\ \mu, \sigma \right)=\frac{1}{\sigma \sqrt{2\pi }}\bullet \mathit{\exp}\left(-\frac{{\left(x-\mu \right)}²}{2{\sigma}²}\right) $$

其中 `μ` 和 `σ` 分别对应分布的均值和标准差。图 18-1 使用 `μ` = 0.0 和不同的 `σ` 值描绘了几条典型的正态分布钟形曲线。

![正态分布示例](img/620057_1_En_18_Fig1_HTML.jpg)

图 18-1

### 3.2 代码解析

`Ch18_03_ex2()` 中的代码包含两个 `for` 循环。内层 `for` 循环使用 `std::mt19937 rng(rng_seed)` 和 `std::normal_distribution<double> dist(rng_mean, rng_sd)` 生成随机值。外层 `for` 循环用于演示使用相同的种子值会产生相同的随机数序列。

## 4. 后续示例预告

清单 18-3-3 展示了示例 `Ch18_03_ex3()` 的源代码。该清单以模板函数 `save_histogram()` 的定义开头。执行此函数会为 `std::vector<T>& vec1` 中的值创建一个大小为 `num_bucket` 的直方图。桶的计数结果会被写入由 `std::string& fn` 指定的文件中。

# 示例 Ch18_03

## `save_histogram` 函数实现

```cpp
template <typename T>
bool save_histogram(const std::string& fn,
                    const std::vector<T>& vec1, int num_buckets = 100)
{
    std::ofstream ofs(fn, std::ios::out | std::ios::trunc);
    if (!ofs.good())
        throw std::runtime_error("save_histogram - 文件打开错误");
    auto histo_min = std::ranges::min(vec1);
    auto histo_max = std::ranges::max(vec1);
    auto bucket_size = (histo_max - histo_min) / num_buckets;
    // 创建直方图向量（额外桶用于统计 histo_max 的计数）
    std::vector<int> histo(num_buckets + 1);
    // 构建并保存直方图
    for (auto v : vec1)
    {
        int bucket_index = static_cast<int>((v - histo_min) / bucket_size);
        ++histo.at(bucket_index);
    }
    for (auto bucket_count : histo)
        std::println(ofs, "{:d}", bucket_count);
    ofs.close();
    return ofs.good();
}
```

## `Ch18_03_ex3` 函数与非确定性随机数

```cpp
void Ch18_03_ex3()
{
    constexpr size_t num_iter {4};
    constexpr size_t num_vals {25'000};
    constexpr double rng_mean {10.0};
    constexpr double rng_sd {2.0};
    const std::string fn_base = "Ch18_03_ex3-histogram";
    // 实例化非确定性随机整数生成器
    std::random_device rng_dev {};
    for (size_t i = 0; i < num_iter; ++i)
    {
        std::vector<double> vec1(num_vals);
        // 创建非确定性随机数生成器、分布
        std::mt19937 rng(rng_dev());
        std::normal_distribution<double> dist(rng_mean, rng_sd);
        // 用随机值填充 vec1
        for (size_t j = 0; j < num_vals; ++j)
            vec1[j] = dist(rng);
        // 保存直方图
        std::string fn_histo = std::format("{:s}-{:02d}.csv", fn_base, i);
        save_histogram(fn_histo, vec1);
        std::println("已将直方图保存至文件 {:s}", fn_histo);
    }
}
```

在 `Ch18_03_ex3()` 的开头代码块中，执行 `std::random_device rng_dev {}` 会实例化一个随机数生成器，该生成器产生 `unsigned int` 类型的非确定性随机数。这种非确定性的熵源通常是硬件设备。如果非确定性硬件设备不可用，实现将使用实现定义的替代方案。在这种情况下，`std::random_device` 的多个实例可能会生成相同的值序列。

为了突出 `std::random_device` 的非确定性，函数 `Ch18_03_ex3()` 利用一个 `for` 循环，使用 `std::mt19937 rng(rng_dev())` 和 `std::normal_distribution<double> dist(rng_mean, rng_sd)` 生成了 `num_iter` 个随机数序列的直方图。执行 `rng_dev()` 会为随机数生成器 `rng` 生成一个非确定性的种子值。图 18-2 展示了由 `Ch18_03_ex3()` 生成的直方图。请注意，该图中的所有直方图都呈现钟形曲线的一般形态，但彼此明显不同。如果你将 `rng_dev()` 替换为一个常量值，那么所有四个直方图将会完全相同。

![img/620057_1_En_18_Fig2_HTML.jpg](img/620057_1_En_18_Fig2_HTML.jpg)

图 18-2 使用非确定性种子值的正态分布直方图

示例 Ch18_03 的结果如下所示。这些结果会因 C++ 实现的不同而有所差异。

```text
----- Results for example Ch18_03 -----
----- Ch18_03_ex1() -----
random values using generator std::minstd_rand
1   52   90    9   46   91    1   99   96   86   77    8   18   70   65
84   35   31   37   98   92    2   12   79   65   11   39   87   61   35
48   68   13   29   41   82   67   35   64   63   75    4   52   27   51
68   83   63   73    6   44   51   71   20   71   61   70    1   79   30
random values using generator std::mt19937
38.08   79.86   95.12   19.16   73.47   78.19   60.27   60.09   16.45   45.14
16.44   10.90    6.75   46.47   86.75   34.04   60.51   15.14   71.10   65.44
3.04    6.58   97.02   72.48   83.41   93.92   22.02    1.08   19.00   99.23
19.16   62.13   31.12   61.55   52.95    1.70   43.76    3.28   29.83   52.95
61.57   40.59   14.81    5.62   29.92   97.40   37.27   24.04   46.15    9.97
78.73   62.22   20.77   38.86   51.91   98.34   59.65   47.21    5.60   86.13
----- Ch18_03_ex2() -----
iteration #0
6.0309   3.8995   7.7369   5.9477   4.7517   3.1663   4.0144   0.9781
3.1416   5.7852   4.6810   5.1597   4.1444   5.0444   4.7650   3.9364
3.4640   5.4442   4.9307   5.2849   4.7905   7.2687   8.8255   3.9498
7.2388   0.9466   2.7978   6.5584   5.7462   7.2605   2.6825   4.2271
iteration #1
6.0309   3.8995   7.7369   5.9477   4.7517   3.1663   4.0144   0.9781
3.1416   5.7852   4.6810   5.1597   4.1444   5.0444   4.7650   3.9364
3.4640   5.4442   4.9307   5.2849   4.7905   7.2687   8.8255   3.9498
7.2388   0.9466   2.7978   6.5584   5.7462   7.2605   2.6825   4.2271
----- Ch18_03_ex3() -----
Saved histogram to file Ch18_03_ex3-histogram-00.csv
Saved histogram to file Ch18_03_ex3-histogram-01.csv
Saved histogram to file Ch18_03_ex3-histogram-02.csv
Saved histogram to file Ch18_03_ex3-histogram-03.csv
```

## 骰子游戏

骰子游戏是随机数的另一个常见用例。类 `DiceSet`（如清单 18-4-1-1 所示）是一个简单的类，用于模拟投掷 `num_dice` 个骰子，每个骰子有 `num_sides` 个面。清单 18-4-1-1 的开头部分包含了类 `DiceSet` 的定义。请注意，`DiceSet` 的 `private` 部分包含两部分。第一部分包含与模拟骰子相关的属性，而第二部分则定义了随机数生成所需的成员。

# DiceSet 代码实现

清单 18-4-1-1 中包含的代码定义了 `DiceSet` 类及其构造函数、成员函数和实现。该类模拟骰子投掷，并支持自定义骰子面名称。

```
//-------------------------------------------------------------------------
// DiceSet.h
//-------------------------------------------------------------------------
#ifndef DICE_SET_H_
#define DICE_SET_H_
#include 
#include 
#include 
class DiceSet
{
public:
DiceSet() = delete;
DiceSet(unsigned int num_dice, unsigned int num_sides, unsigned int rng_seed);
unsigned int NumDice() const { return m_NumDice; }
unsigned int NumSides() const { return m_NumSides; }
std::vector roll(unsigned int offset = 1);
std::vector roll_names();
void set_side_names(unsigned int die_num,
const std::vector& side_names);
private:
bool check_args(unsigned int num_dice, unsigned int num_sides);
// dice attributes
unsigned int m_NumDice {};
unsigned int m_NumSides {};
unsigned int m_RngSeed {};
std::vector m_SideNames {};
// random number generation attributes
std::random_device m_RngDevice {};
std::mt19937 m_RngEngine {};
std::uniform_int_distribution m_RngDist {};
};
#endif
//-------------------------------------------------------------------------
// DiceSet.cpp
//-------------------------------------------------------------------------
#include 
#include 
#include 
#include 
#include "DiceSet.h"
DiceSet::DiceSet(unsigned int num_dice, unsigned int num_sides,
unsigned int rng_seed)
{
// save DiceSet parameters
if (!check_args(num_dice, num_sides))
throw std::runtime_error("DiceSet ctor - invalid argument value");
m_NumDice = num_dice;
m_NumSides = num_sides;
m_RngSeed = rng_seed;
// initialize default side names (or face labels)
m_SideNames.resize(m_NumDice * m_NumSides);
for (size_t i = 0; i < m_NumDice * m_NumSides; i++)
m_SideNames[i] = std::to_string(i % m_NumSides + 1);
// initialize random number generation attributes
if (m_RngSeed == 0)
m_RngEngine.seed(m_RngDevice());
else
m_RngEngine.seed(m_RngSeed);
std::uniform_int_distribution<unsigned int> temp_dist(0, num_sides - 1);
m_RngDist.param(temp_dist.param());
}
void DiceSet::set_side_names(unsigned int dice_num,
const std::vector& side_names)
{
if ((dice_num >= m_NumDice || side_names.size() != m_NumSides))
{
const char* msg = "DiceSet::set_side_names - invalid argument";
throw std::runtime_error(msg);
}
for (unsigned int j = 0; j < m_NumSides; j++)
m_SideNames[dice_num * m_NumSides + j] = side_names[j];
}
std::vector<unsigned int> DiceSet::roll(unsigned int offset)
{
// perform simulated roll, return integer values
std::vector<unsigned int> roll_values(m_NumDice);
for (size_t i = 0; i < m_NumDice; i++)
roll_values[i] = m_RngDist(m_RngEngine) + offset;
return roll_values;
}
std::vector<std::string> DiceSet::roll_names()
{
// perform simulated roll, return side names
std::vector<unsigned int> roll_values {roll(0)};
std::vector<std::string> roll_names(roll_values.size());
for (size_t i = 0; i < roll_values.size(); i++)
roll_names[i] = m_SideNames[i * m_NumSides + roll_values[i]];
return roll_names;
}
bool DiceSet::check_args(unsigned int num_dice, unsigned int num_sides)
{
if (num_dice == 0 || num_dice > 20)
return false;
// validate num_sides (most common die sizes are valid, can change)
bool rc = (num_sides == 6  || num_sides == 4  || num_sides == 8 ||
num_sides == 10 || num_sides == 12 || num_sides == 20);
return rc;
}
```

### 示例 Ch18_04 – 类 DiceSet

清单 18-4-1-1 展示了类 `DiceSet` 的定义。`DiceSet` 构造函数的执行始于对参数 `num_dice` 和 `num_sides` 的验证。参数验证之后，每个骰子面会被分配一个默认名称。如果 `m_RngSeed == 0` 为 `true`，构造函数的倒数第二个代码块会使用 `m_RngDevice()` 返回的非确定性种子值来初始化 `m_RngEngine`。否则，将使用确定性种子 `m_RngSeed`，这有助于测试目的。在构造函数的最后一个代码块中，语句 `std::uniform_int_distribution<unsigned int> temp_dist(0, num_sides - 1)` 为 `DiceSet` 的投掷实例化了一个均匀整数分布。下一条语句 `m_RngDist.param(temp_dist.param())` 的执行会复制 `temp_dist` 的内部参数，并将其赋值给类属性 `m_RngDist`。所有 STL 随机数分布类都定义了一个名为 `param()` 的成员函数，可用于获取或设置分布对象的参数。`param()` 的获取变体返回的对象类型因分布类而异。

清单 18-4-1-1 中另外两个值得注意的成员函数是 `std::vector<unsigned int> DiceSet::roll(unsigned int offset)` 和 `std::vector<std::string> DiceSet::roll_names()`。前者返回一个 `std::vector<unsigned int>` 类型的值，这些值表示对 `m_NumDice` 个骰子的模拟投掷结果。返回向量中每个无符号整数元素的值范围是 [0 + offset, `m_NumSides` + offset)。`std::vector<std::string> DiceSet::roll_names()` 的执行类似，但返回的是一个面名称（或面标签）的向量。

### 示例 Ch18_04_ex1()

清单 18-4-1-2 展示了示例 `Ch18_04_ex1()` 的源代码。此示例演示了使用两个骰子的类 `DiceSet`。在外层 `for` 循环中，`roll_values = dice.roll()` 的执行模拟了对象 `dice` 中两个骰子的投掷。请注意，`dice` 的构造函数使用了种子值零，这意味着每次执行 `Ch18_04_ex1()` 都会得到不同的结果（回想一下，当指定的种子为零时，`DiceSet` 的构造函数会非确定性地初始化其随机数）。

# 示例 Ch18_04

清单 18-4-1-2 示例 `Ch18_04_ex1()`。

```cpp
//-------------------------------------------------------------------------
// Ch18_04_ex.cpp
//-------------------------------------------------------------------------
#include "Ch18_04.h"
#include "AminoAcid.h"
#include "DiceSet.h"

void Ch18_04_ex1()
{
    constexpr size_t num_rolls {30};
    constexpr unsigned int num_dice {2};
    constexpr unsigned int num_sides {6};
    constexpr unsigned int seed {0};

    // 分配骰子集（使用面名称的默认值）
    DiceSet dice(num_dice, num_sides, seed);

    // 执行模拟投掷
    std::println("\n 使用类 DiceSet ");
    std::println("(num_dice = {:d}, num_sides = {:d})\n", num_dice, num_sides);

    for (unsigned int i = 0; i < num_rolls; ++i)
    {
        std::vector<unsigned int> roll_values = dice.roll();

        // 对所有骰子的值求和
        unsigned int total {};

        for (unsigned int j = 0; j < num_dice; ++j)
        {
            total += roll_values[j];
            std::print("{:1d} ", roll_values[j]);
        }

        std::print(" ({:2d})", total);

        if ((i + 1) % 2 == 0)
            std::println("");
        else
            std::print("  |  ");
    }
}
```

清单 18-4-2 示例 `Ch18_04_ex2()`。

第二个 `DiceSet` 示例，如清单 18-4-2 所示，实例化了一个包含 15 个骰子的 `DiceSet`，每个骰子有 20 个面。您可能从之前的示例中记得，有 20 种标准氨基酸。考虑到这一点，以及二十面体有时被用作实体骰子的事实，很容易想象出数十种可以为 PC 和移动设备创建的激动人心的肽或蛋白质组装游戏。

```cpp
void Ch18_04_ex2()
{
    constexpr size_t num_rolls {20};
    constexpr unsigned int num_dice {15};
    constexpr unsigned int num_sides {20};
    constexpr unsigned int seed {0};

    // 分配骰子集并初始化面名称
    DiceSet dice_aa(num_dice, num_sides, seed);

    std::vector<std::string> aa_code3 = AminoAcid::get_vector_all_code3();
    for (unsigned int i = 0; i < num_sides; ++i)
        dice_aa.set_side_names(i, aa_code3[i]);

    // 执行模拟投掷
    std::println("\n 使用类 DiceSet ");
    std::println("(num_dice = {:d}, num_sides = {:d})\n", num_dice, num_sides);

    for (unsigned int i = 0; i < num_rolls; ++i)
    {
        std::vector<std::string> roll_values = dice_aa.roll_names();

        std::print("roll {:2d}:  ", i);
        for (unsigned int j = 0; j < num_dice; ++j)
            std::print("{:4s} ", roll_values[j]);
        std::println("");
    }
}
```

在实例化 `dice_aa` 之后，`Ch18_04_ex2()` 使用 `AminoAcid::get_vector_all_code3()` 来获取一个包含所有三字母代码氨基酸的 `std::vector<std::string>`。随后的 `for` 循环利用 `dice_aa.set_side_names(i, aa_code3)` 将三字母代码符号分配给 `dice_aa` 中每个骰子的面。外层 `for` 循环的每次迭代都会执行 `std::vector<std::string> roll_values = dice_aa.roll_names()`。然后内层 `for` 循环打印 `dice_aa` 中每个骰子的三字母代码结果。

扩展 `Ch18_04_ex2()` 中的代码以模拟真实肽或蛋白质的组装，留给读者作为练习。以下是示例 `Ch18_04` 的结果：

```
## 示例 Ch18_04 的结果

### Ch18_04_ex1()

使用类 `DiceSet`

```
(num_dice = 2, num_sides = 6)
roll  0: 5 1  ( 6)  |  roll  1: 3 5  ( 8)
roll  2: 3 5  ( 8)  |  roll  3: 3 1  ( 4)
roll  4: 2 1  ( 3)  |  roll  5: 6 5  (11)
roll  6: 1 2  ( 3)  |  roll  7: 1 1  ( 2)
roll  8: 5 1  ( 6)  |  roll  9: 4 3  ( 7)
roll 10: 2 2  ( 4)  |  roll 11: 3 5  ( 8)
roll 12: 2 5  ( 7)  |  roll 13: 2 6  ( 8)
roll 14: 6 3  ( 9)  |  roll 15: 5 6  (11)
roll 16: 5 2  ( 7)  |  roll 17: 6 2  ( 8)
roll 18: 6 3  ( 9)  |  roll 19: 2 1  ( 3)
roll 20: 1 5  ( 6)  |  roll 21: 4 4  ( 8)
roll 22: 4 3  ( 7)  |  roll 23: 5 4  ( 9)
roll 24: 3 1  ( 4)  |  roll 25: 5 1  ( 6)
roll 26: 6 4  (10)  |  roll 27: 3 4  ( 7)
roll 28: 1 2  ( 3)  |  roll 29: 5 1  ( 6)
```

### Ch18_04_ex2()

使用类 `DiceSet`

```
(num_dice = 15, num_sides = 20)
roll  0:  Met  Ala  Gln  Gln  Lys  Val  Gln  Tyr  Asp  Ile  Thr  Phe  Leu  Ser  Trp
roll  1:  Ala  Met  Ser  Asn  Cys  Met  Ala  Asp  Trp  His  Gln  Thr  Gly  Ile  Trp
roll  2:  His  Phe  Lys  Asp  His  Ser  Leu  Val  Leu  Tyr  Arg  Trp  Trp  Val  Gly
roll  3:  Gln  Lys  Lys  Tyr  Glu  Phe  Gly  Leu  Thr  Arg  Gly  Cys  Tyr  Gln  Ser
roll  4:  Cys  Ala  Thr  Leu  Trp  Asn  Val  Arg  Met  Ala  Pro  Gly  Pro  His  Pro
roll  5:  Ile  Glu  Phe  His  Leu  Tyr  Met  Glu  Glu  Val  Gln  Trp  Lys  Tyr  Pro
roll  6:  Cys  Phe  Ala  Ala  Ser  Lys  Trp  Glu  Ser  Val  Arg  Gln  Gly  Gly  Ser
roll  7:  Asn  Asn  Cys  Ala  His  His  Cys  Tyr  Phe  Trp  Pro  Met  Ile  Cys  Arg
roll  8:  Pro  Tyr  Tyr  Gln  Glu  Lys  Asp  Leu  Cys  Trp  Arg  His  Asp  Phe  Glu
roll  9:  Val  Asp  Leu  Trp  Arg  Gln  Gly  Gly  Cys  Phe  Arg  Cys  Arg  Ile  Asn
roll 10:  Trp  Gly  Gly  Asn  Phe  Tyr  Met  His  Ser  Arg  Glu  Tyr  Tyr  Phe  His
roll 11:  Phe  Glu  Lys  Lys  Gln  Asp  Asn  Ser  Val  His  Gly  Gln  Ala  Tyr  Ala
roll 12:  Val  Gln  Lys  Arg  Arg  Gln  Leu  Asp  Met  Val  Tyr  Glu  Trp  Tyr  Phe
roll 13:  Ala  Pro  Gly  Gln  Ile  Ser  Glu  His  Phe  Glu  Ile  Pro  Ala  Lys  Trp
roll 14:  Asn  Cys  Asp  Tyr  Trp  Met  Trp  Val  Val  Thr  Trp  Glu  Trp  Tyr  Met
roll 15:  Met  Arg  His  Arg  Asn  Gly  Gly  His  Gln  Leu  Gly  Leu  Leu  Lys  Ala
roll 16:  Arg  Trp  His  Trp  Ser  Ser  Asn  Asn  Gly  Asn  Leu  His  Glu  Glu  Asp
roll 17:  Arg  Cys  Tyr  Trp  His  Trp  Arg  Phe  Phe  Leu  Met  Ser  Phe  Gly  Val
roll 18:  Gln  Asn  His  His  Pro  Leu  Lys  Asn  Asn  Pro  Leu  Ile  Thr  Leu  Asn
roll 19:  His  Glu  Ser  Ile  Gln  Trp  Gln  Met  Cys  Gly  Ala  Met  Arg  Glu  Trp
```

### 随机数向量

在前面的章节中，一些源码示例使用了函数 `RN::get_vector()` (`Common/RN.h`) 来获取随机数向量（参见 `Ch10_02`、`Ch11_08`、`Ch12_01` 等）。清单 `18-5-1-1` 展示了该函数的源代码。

```
template <typename T>
std::vector<T> get_vector(size_t n,
    int rng_min = s_RngMinDef, int rng_max = s_RngMaxDef,
    unsigned int rng_seed = s_RngSeedDef)
{
    // 创建随机数生成器和分布
    std::mt19937 rng {};
    std::uniform_int_distribution<T> rng_dist(rng_min, rng_max);
    // 为生成器设置种子
    if (rng_seed == 0)
    {
        std::random_device rd {};
        rng.seed(rd());
    }
    else
        rng.seed(rng_seed);
    // 生成包含随机数的向量
    std::vector<T> vec(n);
    for (auto& x : vec)
        x = static_cast<T>(rng_dist(rng));
    return vec;
}
```

清单 `18-5-1-1`
示例 `Ch18_05` – `RN::get_vector()`

`RN::get_vector()` 的源代码直到现在才展示，是因为它使用了本章首次阐述的几个 STL 随机数生成类。`RN::get_vector()` 的执行始于实例化 `std::mt19937 rng_engine {}` 和 `std::uniform_int_distribution<int> rng_dist(rng_min, rng_max)`。如果参数 `seed` 等于零，`RN::get_vector()` 会利用 `std::random_device rd {}` 和 `rng_engine.seed(rd())` 以非确定性的方式为 `rng_engine` 设置种子；否则，将使用 `rng_engine.seed(rng_seed)`。

清单 `18-5-1-2` 展示了示例函数 `Ch18_05_ex1()` 的源代码，该函数演示了 `RN::get_vector()` 的用法。请注意，在此函数中，前两次调用 `RN::get_vector()` 使用了非零值，这意味着 `vec1` 和 `vec2` 是相等的。第二对 `RN::get_vector()` 调用使用了种子值零。这会指示 `RN::get_vector()` 如前所述，使用 `std::random_device()` 为其底层的随机数生成器设置种子。
```

# 示例 Ch18_05

```cpp
//-------------------------------------------------------------------------
// Ch18_05_ex.cpp
//-------------------------------------------------------------------------
#include 
#include "Ch18_05.h"
#include "MT.h"
#include "RN.h"
void Ch18_05_ex1()
{
const char* fmt1 = "{:7.1f}";
const char* fmt2 = "{:7d}";
constexpr size_t epl_max1 {10};
constexpr size_t epl_max2 {10};
constexpr size_t n {50};
constexpr int rng_min {1};
constexpr int rng_max {500};
constexpr unsigned int rng_seed {99};
// 使用 RN::get_vector (常量种子)
std::vector vec1 = RN::get_vector(n, rng_min, rng_max, rng_seed);
MT::print_ctr("\nvec1:\n", vec1, fmt1, epl_max1);
std::vector vec2 = RN::get_vector(n, rng_min, rng_max, rng_seed);
MT::print_ctr("\nvec2:\n", vec2, fmt1, epl_max1);
std::println("\nvec1 == vec2: {:s} (期望为 true)", vec1 == vec2);
// 使用 RN::get_vector (硬件种子)
std::vector vec3 = RN::get_vector(n, rng_min, rng_max, 0);
MT::print_ctr("\nvec3:\n", vec3, fmt2, epl_max2);
std::vector vec4 = RN::get_vector(n, rng_min, rng_max, 0);
MT::print_ctr("\nvec4:\n", vec4, fmt2, epl_max2);
std::println("\nvec3 == vec3: {:s} (期望为 false)", vec3 == vec4);
}
```

清单 18-5-1-2 示例 `Ch18_05` – `Ch18_05_ex1()`

示例 `Ch18_05` 的结果如下所示。每次执行的结果都会有所不同。

```
----- 示例 Ch18_05 的结果 -----
----- Ch18_05_ex1() -----
vec1:
337.0  362.0  245.0  416.0  413.0  368.0   16.0  351.0  405.0   97.0
283.0  489.0  149.0  289.0   24.0  257.0  496.0  426.0    4.0  191.0
385.0  137.0  374.0  321.0  189.0  247.0  248.0  169.0  465.0  309.0
198.0  181.0  487.0  166.0  263.0  314.0   47.0  347.0  407.0  164.0
106.0  205.0  278.0  368.0  147.0  355.0  409.0  142.0  415.0  462.0
vec2:
337.0  362.0  245.0  416.0  413.0  368.0   16.0  351.0  405.0   97.0
283.0  489.0  149.0  289.0   24.0  257.0  496.0  426.0    4.0  191.0
385.0  137.0  374.0  321.0  189.0  247.0  248.0  169.0  465.0  309.0
198.0  181.0  487.0  166.0  263.0  314.0   47.0  347.0  407.0  164.0
106.0  205.0  278.0  368.0  147.0  355.0  409.0  142.0  415.0  462.0
vec1 == vec2: true (期望为 true)
vec3:
164    102    440    360    455     20    308    389    186     89
360    332    293    362    188    371    221    137    500    467
304     37    139    183    128    101    489     26    397     81
249    372    218    340    161     37    145    273    454    132
328    164    120    307    242    289    213    304    420     95
vec4:
37    297    461    499    417    289     80    109    227    203
34    286    468    343    125    490    302    446    426    114
427    380    133    390     73    354     72    199    152    494
6     51    486    241    345    180    243    335    315    215
115    447    328     20      6    238    190    325     56    263
vec3 == vec3: false (期望为 false)
```

# 本章小结

以下是本章的关键学习要点：

*   C++ 数值库包含常用数学常量的常量变量模板，如表 18-1 所示。这些变量模板位于命名空间 `std::numbers` 中。

*   类 `std::complex` 支持使用复数进行算术运算。

*   随机数引擎是一个均匀随机位生成器，它包含一个熵源。

*   随机数引擎适配器调整底层随机数引擎的输出，以修改其生成特性。

*   随机数生成器包含一个随机数引擎和一个可选的随机数引擎适配器。STL 预定义了多个随机数生成器，如表 18-3 所示，它们实现了常用算法。

*   随机数分布调整随机数生成器的输出，使其符合概率密度函数。表 18-4 列出了 STL 的随机数分布类。

*   随机数生成器是确定性的，即给定的种子值总是生成相同的值序列。如果实现支持，类 `std::random_device` 可用于使用硬件熵源生成非确定性随机数。