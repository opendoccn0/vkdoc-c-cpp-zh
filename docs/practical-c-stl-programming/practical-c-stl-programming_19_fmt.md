# 19. 数值处理 – 第二部分

本章涵盖额外的数值处理类和算法。涵盖的主题包括

*   使用 `std::valarray`

*   使用 `std::slice`

*   内积

*   归约操作

与上一章类似，本章的部分讨论假定读者先前接触过某些数学学科。你可以略读或跳过任何与你的编程兴趣无关的章节。

## 类 `std::valarray`

模板类 `std::valarray` 是一种专门为数值运算设计的一维数组式结构。与 `std::array` 和 `std::vector` 等类似容器不同，类 `std::valarray` 排除了某些形式的别名问题，这有助于编译器进行更积极的优化。可以使用类 `std::valarray` 和 `std::slice` 来建模更高维度的数组。稍后你将了解更多相关内容。

### 算术函数

清单 19-1-1 展示了示例 `Ch19_01_ex1()` 的源代码。该示例演示了使用 `std::valarray` 类实例进行的一些基本运算。

```
//-------------------------------------------------------------------------
// Ch19_01_ex.cpp
//-------------------------------------------------------------------------
#include 
#include 
#include 
#include "Ch19_01.h"
#include "MT.h"
#include "RN.h"
void Ch19_01_ex1()
{
const char* fmt1 = "{:7d}";
const char* fmt2 = "{:7.1f}";
constexpr size_t epl_max {10};
constexpr size_t n {25};
constexpr int rng_min {1};
constexpr int rng_max {500};
constexpr unsigned int rng_seed {19011};
// 使用 std::valarray
std::valarray va1 = RN::get_valarray(n, rng_min, rng_max, rng_seed);
MT::print_ctr("\nva1:\n", va1, fmt1, epl_max);
std::println("\nva1 - sum: {:d}, min: {:d}, max: {:d}",
va1.sum(), va1.min(), va1.max());
// 使用 std::valarray 的 operator+=
va1 += 5;
MT::print_ctr("\nva1 (after operator+=):\n", va1, fmt1, epl_max);
// 使用 std::valarray
std::valarray va2 = RN::get_valarray(n, rng_min, rng_max, rng_seed + 1);
MT::print_ctr("\nva2:\n", va2, fmt2, epl_max);
std::println("\nva2 - sum: {:.1f}, min: {:.1f}, max: {:.1f}",
va2.sum(), va2.min(), va2.max());
// 使用 std::valarray 的 operator-=
va2 -= 0.5;
MT::print_ctr("\nva2 (after operator-=):\n", va2, fmt2, epl_max);
// 使用 operator[]
for (size_t i = 0; i (va1[i] % 3);
MT::print_ctr("\nva2 (after operator[] calculations):\n",
va2, fmt2, epl_max);
}
```

清单 19-1-1
示例 `Ch19_01` – `Ch19_01_ex1()`

在 `Ch19_01_ex1()` 的开头代码块中，执行 `std::valarray va1 = RN::get_valarray<int>(n, rng_min, rng_max, rng_seed)` 会用 `n` 个位于 [`rng_min`, `rng_max`] 区间内的随机整数初始化 `va1`。函数 `RN::get_valarray()` 是 `RN::get_vector()` 对应于 `std::valarray` 的版本（参见清单 18-5-1-1 和 `Common/RN.h`）。执行 `va1.sum()` 计算 `va1` 中所有元素的总和，而 `va1.min()` 和 `va1.max()` 则计算最小值和最大值。在下一个代码块中，执行 `va1 += 5` 会将 `va1` 中的每个元素都加上五。

清单 19-1-1 中的下一个 `std::valarray` 示例使用 `std::valarray va2 = RN::get_valarray<double>(n, rng_min, rng_max, rng_seed)` 用随机值初始化 `va2`。与上一个示例类似，执行 `va2.sum()` 对 `va2` 的元素求和，而 `va2.min()` 和 `va2.max()` 则确定 `va2` 的最小值和最大值。语句 `va2 -= 0.5` 从 `va2` 的每个元素中减去 `0.5`。其他常见的算术运算符也可用于调整 `std::valarray` 中的元素。

`Ch19_01_ex1()` 中的最后一个代码块演示了如何使用 `operator[]` 访问 `std::valarray` 中的单个元素。与 `std::array` 和 `std::vector` 类似，`std::valarray` 的 `operator[]` 不检查无效索引；如果使用了无效索引，则执行行为是未定义的。类 `std::valarray` 也没有定义边界检查成员函数 `at()`。

示例函数 `Ch19_01_ex2()` 如清单 19-1-2 所示，重点介绍了使用 `std::valarray` 类实例进行的更多操作。执行 `Ch19_01_ex2()` 首先初始化测试用的 `std::valarray` 对象 `va1`、`va2` 和 `va3`。请注意，前两个包含 `int` 类型的元素，而后者包含 `long long` 类型的元素。

```
void Ch19_01_ex2()
{
const char* fmt = "{:7d}";
constexpr size_t epl_max {10};
// 创建测试 valarray 对象
std::valarray va1 {10, 20, 30, 40, 50};
std::valarray va2 {100, 200, 300, 400, 500, 600, 700, 800};
std::valarray va3 {1000, 2000, 3000, 4000, 5000, 6000, 7000, 8000};
MT::print_ctr("\nva1:\n", va1, fmt, epl_max);
MT::print_ctr("\nva2:\n", va2, fmt, epl_max);
MT::print_ctr("\nva3:\n", va3, fmt, epl_max);
// 使用 valarray::operator=
va2 = va1;
MT::print_ctr("\nva2 (after operator=):\n", va1, fmt, epl_max);
//  va3 = va1;    // 非法 - 元素类型不同
// 使用 valarray::apply
auto apply_op = [](int x) { return x * x - 1; };
std::valarray va4 = va1.apply(apply_op);
MT::print_ctr("\nva4:\n", va4, fmt, epl_max);
}
```

清单 19-1-2
示例 `Ch19_01` – `Ch19_01_ex2()`

在调用 `print_ctr()` 之后，执行 `va2 = va1` 将 `va1` 赋值给 `va2`。类 `std::valarray` 的赋值运算符仅支持使用持有相同元素类型的对象进行赋值。语句 `va3 = va1` 被注释掉了，因为它是无效的；对象 `va3` 持有 `long long` 类型，而 `va1` 包含 `int` 类型。`Ch19_01_ex2()` 的最后一个代码块演示了 `std::valarray::apply()` 的使用。执行 `std::valarray<int> va4 = va1.apply(apply_op)` 会返回一个新的 `std::valarray`，其值对应于 `va4[i] = apply_op(va1[i])`。

在清单 19-1-3 中，示例函数 `Ch19_01_ex3()` 使用 `std::iota(std::begin(va1)``, std::end(va1), fp_t {1})` 来初始化 `std::valarray<double> va1(n)`。与大多数其他 STL 容器不同，类 `std::valarray` 没有定义迭代器成员函数 `begin()` 和 `end()`。必须使用全局函数 `std::begin()` 和 `std::end()` 来获取 `std::valarray` 实例的迭代器。

```
void Ch19_01_ex3()
{
const char* fmt = "{:12.4f}";
constexpr size_t epl_max {5};
// 创建测试 valarray
// 必须使用 std::begin() 和 std::end() 来获取 std::valarray 的迭代器
constexpr size_t n {20};
std::valarray va1(n);
std::iota(std::begin(va1), std::end(va1), 1.0);
MT::print_ctr("\nva1:\n", va1, fmt, epl_max);
// 使用 std::valarray 数学重载函数
std::valarray va2 = std::sqrt(va1);
MT::print_ctr("\nva2 (after sqrt):\n", va2, fmt, epl_max);
va2 = std::pow(va2, 3.0);
MT::print_ctr("\nva2 (after pow):\n", va2, fmt, epl_max);
va2 = std::log10(va1);
MT::print_ctr("\nva2 (after log10):\n", va2, fmt, epl_max);
}
清单 19-1-3
示例 Ch19_01 – Ch19_01_ex3()
```

`Ch19_01_ex3()` 中的其余代码演示了 `std::valarray` 非成员函数 `std::sqrt()`、`std::pow()` 和 `std::log10()` 的使用。这些函数中的每一个都会对指定 `std::valarray` 中的每个元素应用数学运算。STL 还为常见的三角函数和双曲函数定义了 `std::valarray` 重载。

在清单 19-1-4 中，示例函数 `Ch19_01_ex4()` 演示了 `operator<`、`operator==` 和 `operator>` 的使用。这些运算符返回 `std::valarray<bool>` 类型的对象。例如，执行 `std::valarray<bool> va_lt = va1 < va2` 会返回一个 `std::valarray<bool>`，其第 `i` 个元素等于 `va1[i] < va2[i]`。当使用 `std::valarray` 进行比较时，两个数组必须包含相同数量的元素。

```
void Ch19_01_ex4()
{
const char* fmt = "{:7.1f}";
constexpr size_t epl_max {11};
constexpr size_t n {10};
// 创建测试用的 valarray 对象
std::valarray va1(n);
std::iota(std::begin(va1), std::end(va1), 1.0f);
std::valarray va2(va1);
va2[0] += 1.0f;
va2[n / 4] -= 2.0f;
va2[n / 2] *= 3.0f;
va2[n - 1] /= 4.0f;
MT::print_ctr("\nva1:\n", va1, fmt, epl_max);
MT::print_ctr("\nva2:\n", va2, fmt, epl_max);
// 使用 operator)
std::valarray va_lt = va1 7s}", epl_max);
// 使用 operator==（返回 std::valarray）
std::valarray va_eq = va1 == va2;
MT::print_ctr("\nva_cmp:\n", va_eq, "{:>7s}", epl_max);
// 使用 operator>（返回 std::valarray）
std::valarray va_gt = va1 > va2;
MT::print_ctr("\nva_gt:\n", va_gt, "{:>7s}", epl_max);
}
清单 19-1-4
示例 Ch19_01 – Ch19_01_ex4()
```

以下是示例 `Ch19_01` 的结果：

# 示例Ch19_01与Ch19_02输出结果及说明

```
----- Results for example Ch19_01 -----
----- Ch19_01_ex1() -----
va1:
16    454    341    466    394    276    327    115    203    373
450    260    219    491     18    487    187     84    166     64
22    131    222    210    129
va1 - sum: 6105, min: 16, max: 491
va1 (after operator+=):
21    459    346    471    399    281    332    120    208    378
455    265    224    496     23    492    192     89    171     69
27    136    227    215    134
va2:
70.0  238.0  206.0   77.0  330.0  210.0  473.0  453.0  210.0  135.0
82.0  222.0  211.0  217.0   86.0   72.0  330.0  425.0  241.0  408.0
124.0   60.0  461.0  335.0  259.0
va2 - sum: 5935.0, min: 60.0, max: 473.0
va2 (after operator-=):
69.5  237.5  205.5   76.5  329.5  209.5  472.5  452.5  209.5  134.5
81.5  221.5  210.5  216.5   85.5   71.5  329.5  424.5  240.5  407.5
123.5   59.5  460.5  334.5  258.5
va2 (after operator[] calculations):
0.0    0.0    1.0    0.0    0.0    2.0    2.0    0.0    1.0    0.0
2.0    1.0    2.0    1.0    2.0    0.0    0.0    2.0    0.0    0.0
0.0    1.0    2.0    2.0    2.0
----- Ch19_01_ex2() -----
va1:
10     20     30     40     50
va2:
100    200    300    400    500    600    700    800
va3:
1000   2000   3000   4000   5000   6000   7000   8000
va2 (after operator=):
10     20     30     40     50
va4:
99    399    899   1599   2499
----- Ch19_01_ex3() -----
va1:
1.0000      2.0000      3.0000      4.0000      5.0000
6.0000      7.0000      8.0000      9.0000     10.0000
11.0000     12.0000     13.0000     14.0000     15.0000
16.0000     17.0000     18.0000     19.0000     20.0000
va2 (after sqrt):
1.0000      1.4142      1.7321      2.0000      2.2361
2.4495      2.6458      2.8284      3.0000      3.1623
3.3166      3.4641      3.6056      3.7417      3.8730
4.0000      4.1231      4.2426      4.3589      4.4721
va2 (after pow):
1.0000      2.8284      5.1962      8.0000     11.1803
14.6969     18.5203     22.6274     27.0000     31.6228
36.4829     41.5692     46.8722     52.3832     58.0948
64.0000     70.0928     76.3675     82.8191     89.4427
va2 (after log10):
0.0000      0.3010      0.4771      0.6021      0.6990
0.7782      0.8451      0.9031      0.9542      1.0000
1.0414      1.0792      1.1139      1.1461      1.1761
1.2041      1.2304      1.2553      1.2788      1.3010
----- Ch19_01_ex4() -----
va1:
1.0    2.0    3.0    4.0    5.0    6.0    7.0    8.0    9.0   10.0
va2:
2.0    2.0    1.0    4.0    5.0   18.0    7.0    8.0    9.0    2.5
va_lt:
true  false  false  false  false   true  false  false  false  false
va_cmp:
false   true  false   true   true  false   true   true   true  false
va_gt:
false  false   true  false  false  false  false  false  false   true
```

### 统计计算

许多应用程序需要利用数组中的元素来计算常见的统计属性。本节第一个源示例演示了如何使用 `std::valarray` 中的元素计算均值和标准差。第二个示例则解释了一种更为复杂的*最小二乘法*计算。以下是示例 `Ch19_02` 用于计算 `std::valarray` 的样本均值和标准差的公式：

![$$ \overline{x}=\frac{1}{n}\sum \limits_i{x}_i $$](img/620057_1_En_19_Chapter_TeX_Equa.png)

![$$ s=\sqrt{\frac{1}{n-1}\;\sum \limits_i{\left({x}_i-\overline{x}\right)}²} $$](img/620057_1_En_19_Chapter_TeX_Equb.png)

清单 19-2-1 展示了示例 `Ch19_02_ex1()` 的源代码。与之前的示例类似，`Ch19_02_ex1()` 中的起始代码块利用 `std::valarray va = RN::get_valarray<double>(n, rng_min, rng_max, rng_seed)` 实例化了一个包含随机值的 `std::valarray`。执行表达式 `double va_mean = va.sum() / va.size()` 即可计算均值。

# C++统计计算示例：标准差与线性回归

## 代码清单

```cpp
//-------------------------------------------------------------------------
// Ch19_02_ex.cpp
//-------------------------------------------------------------------------
#include 
#include 
#include 
#include 
#include 
#include 
#include "Ch19_02.h"
#include "MT.h"
#include "RN.h"
void Ch19_02_ex1()
{
const char* fmt = "{:7.1f}";
constexpr size_t epl_max {10};
constexpr size_t n {50};
constexpr int rng_min {1};
constexpr int rng_max {50};
constexpr unsigned int rng_seed {19014};
// 创建测试用的 valarray
std::valarray va = RN::get_valarray(n, rng_min, rng_max, rng_seed);
MT::print_ctr("\nva:\n", va, fmt, epl_max);
// 计算均值
double va_mean = va.sum() / va.size();
// 使用 std::ranges::fold_left 计算标准差
auto sd_fold_op = &va_mean -> double
{ return sum + (x - va_mean) * (x - va_mean); };
double va_sd_sum = std::ranges::fold_left(va, 0.0, sd_fold_op);
double va_sd = std::sqrt(va_sd_sum / (va.size() - 1));
std::println("\nva_mean: {:.4f}", va_mean);
std::println("va_sd    {:.4f}", va_sd);
}
```
清单 19-2-1
示例 `Ch19_02` – `Ch19_02_ex1()`

## 使用`fold_left`计算标准差

在第 11 章中，你学习了如何使用算法 `std::ranges::fold_left()` 对容器中的元素求和（参见示例 `Ch11_08`）。在当前示例中，可以利用相同的算法来计算标准差的平方和部分。在清单 19-2-1 中，lambda 表达式
```cpp
auto sd_fold_op = &va_mean -> double
{ return sum + (x - va_mean) * (x - va_mean); };
```
在执行 `va_sd_sum = std::ranges::fold_left(va, 0.0, sd_fold_op)` 时被调用，用于计算平方和。更具体地说，`std::ranges::fold_left()` 将 `sd_fold_op()` 应用于 `va` 中的每个元素，并对计算出的平方值进行求和。随后的语句 `va_sd = std::sqrt(va_sd_sum / (va.size() - 1))` 则计算出最终的标准差。

## 线性回归与最小二乘法

另一种广泛使用的统计技术是线性回归，它用于建模两组数据之间的线性关系。线性回归的最小二乘法会找到一条最佳拟合直线 *y* = *mx* + *b*。在这个方程中，*x* 是自变量，*y* 是因变量（或测量变量），*b* 是直线在 y 轴上的截距。回归直线的斜率和截距可以通过一系列计算得出，这些计算旨在最小化直线与样本数据点之间偏差的平方和。最小二乘直线通常用于利用已知的 *x* 值来预测未知的 *y* 值。以下公式用于计算最小二乘直线的斜率和截距：

![$$ m=\frac{n\;{\sum}_i{x}_i{y}_i-{\sum}_i{x}_i{\sum}_i{y}_i}{n\;{\sum}_i{x}_i²-{\left({\sum}_i{x}_i\right)}²} $$](img/620057_1_En_19_Chapter_TeX_Equc.png)

![$$ b=\frac{\;{\sum}_i{x}_i²\;{\sum}_i{y}_i-{\sum}_i{x}_i{\sum}_i{x}_i{y}_i}{n\;{\sum}_i{x}_i²-{\left({\sum}_i{x}_i\right)}²} $$](img/620057_1_En_19_Chapter_TeX_Equd.png)

乍看之下，这些公式似乎有些复杂。但请注意，两个公式的分母是相同的。此外，最小二乘方程仅包含四个不同的求和变量：

![$$ {sum}_x=\sum \limits_i{x}_i $$](img/620057_1_En_19_Chapter_TeX_Eque.png)

![$$ {sum}_y=\sum \limits_i{y}_i $$](img/620057_1_En_19_Chapter_TeX_Equf.png)

![$$ {sum}_{xy}=\sum \limits_i{x}_i{y}_i $$](img/620057_1_En_19_Chapter_TeX_Equg.png)

![$$ {sum}_{xx}=\sum \limits_i{x}_i² $$](img/620057_1_En_19_Chapter_TeX_Equh.png)

计算出这些求和变量后，就可以通过简单的算术运算轻松推导出最小二乘直线的斜率和截距。

清单 19-2-2 展示了示例 `Ch19_02_ex2()` 的源代码。该示例重点演示了如何使用两个 `std::valarray` 的元素进行最小二乘计算。

清单 19-2-2 首先定义了一个名为 `least_squares()` 的模板函数。请注意，该函数需要三个参数：`const std::valarray& va_x`、`const std::valarray& va_y` 和 `epsilon`。最后一个参数用于防止潜在的算术下溢。同时，注意 `least_squares()` 返回一个 `std::expected<std::pair<T, T>, bool>` 类型。回顾一下，`std::expected` 值将预期对象和意外（或错误）对象组合成一个实体（参见示例 `Ch05_06`）。

在对 `va_x` 和 `va_y` 进行大小验证之后，`least_squares()` 使用 `sum_x = va_x.sum()` 和 `sum_y = va_y.sum()` 来对 `va_x` 和 `va_y` 的元素求和。接下来的代码块使用 `auto sum_xx_op = [](T sum, T x) -> T { return sum + x * x; }` 和 `T sum_xx = std::ranges::fold_left(va_x, T {1}, sum_xx_op)` 来计算 `va_x` 的平方和。

为了计算 `sum_xy`，`Ch19_02_ex2()` 使用了以下代码：

```cpp
auto iter_y = std::begin(va_y);
auto sum_xy_op = &iter_y -> T
{ return sum + x * *iter_y++; };
T sum_xy = std::ranges::fold_left(va_x, T {1}, sum_xy_op);
```

算法 `std::ranges::fold_left()` 通常将指定的函数对象应用于单个范围内的元素。然而，`sum_xy` 的计算涉及 `va_x` 和 `va_y` 两者的元素。为了处理这种情况，lambda 表达式 `sum_xy_op` 捕获了一个指向 `va_y` 的迭代器，并在每次调用时更新该迭代器。

计算 `sum_xy` 之后，使用 `auto n = va_x.size()` 和 `T den = n * sum_xx - sum_x * sum_x` 来计算共同的斜率和截距分母。如果 `(std::fabs(den) < epsilon)` 为 `true`，则分母过于接近零，导致结果无效。在这种情况下，`Ch19_02_ex2()` 返回 `std::unexpected(false)`。否则，计算最终的斜率和截距，然后 `Ch19_02_ex2()` 返回 `std::make_pair(slope, intercept)`。

清单 19-2-2 中还展示了示例函数 `Ch19_02_ex2()`。该函数的执行始于实例化两个测试用的 `std::valarray`：`va_x` 和 `va_y`。请注意，算法 `std::ranges::transform()` 被用来根据 `va_x` 的值和一个线性变换算子生成 `va_y` 的值。这样做是为了便于快速检查 `least_squares()` 结果的准确性（斜率应接近 1.0）。生成测试数组后，`Ch19_02_ex2()` 执行 `result = least_squares(va_x, va_y, fp_t {1.0e-9})` 来进行最小二乘计算。如果 `result.has_value()` 为 `true`，则使用结构化绑定从 `result.value()` 中获取斜率和截距值。否则，打印一条错误消息。

示例 Ch19_02 的结果如下所示。由于 `RN::get_value()` 使用 `std::random_device rd {}` 生成非确定性随机数，因此每次执行的结果都会有所不同。

```cpp
#if __cpp_lib_expected >= 202211L
template <typename T> requires std::floating_point<T>
std::expected<std::pair<T, T>, bool> least_squares(const std::valarray<T>& va_x,
                                                   const std::valarray<T>& va_y, T epsilon)
{
    if (va_x.size() != va_y.size())
        return std::unexpected(false);

    // 计算 sum_x 和 sum_y
    T sum_x = va_x.sum();
    T sum_y = va_y.sum();

    // 计算 sum_xx
    auto sum_xx_op = [](T sum, T x) -> T { return sum + x * x; };
    T sum_xx = std::ranges::fold_left(va_x, T {0}, sum_xx_op);

    // 计算 sum_xy
    auto iter_y = std::begin(va_y);
    auto sum_xy_op = [&iter_y](T sum, T x) -> T
    { return sum + x * *iter_y++; };
    T sum_xy = std::ranges::fold_left(va_x, T {0}, sum_xy_op);

    // 计算斜率和截距
    auto n = va_x.size();
    T den = n * sum_xx - sum_x * sum_x;

    if (std::fabs(den) < epsilon)
        return std::unexpected(false);

    T slope = (n * sum_xy - sum_x * sum_y) / den;
    T intercept = (sum_y - slope * sum_x) / n;

    return std::make_pair(slope, intercept);
}

#include <cmath>
#include <iostream>
#include <print>
#include <random>
#include <ranges>
#include <string>
#include <valarray>

#include "print_container.h"
#include "random_numbers.h"

void Ch19_02_ex2()
{
#if __cpp_lib_expected >= 202211L
    using fp_t = float;
    const char* fmt = "{:7.1f}";
    constexpr size_t epl_max {10};
    constexpr size_t n {50};
    constexpr int rng_min {1};
    constexpr int rng_max {1000};
    constexpr unsigned int rng_seed {19014};

    // 创建测试用的 valarray va_x
    std::valarray<fp_t> va_x =
        RN::get_valarray(n, rng_min, rng_max, rng_seed);
    MT::print_ctr("\nva_x:\n", va_x, fmt, epl_max);

    // 创建测试用的 valarray va_y
    std::valarray<fp_t> va_y(va_x.size());
    std::ranges::transform(va_x, std::begin(va_y), [](fp_t x)
    {
        fp_t adjust = static_cast<fp_t>(RN::get_value() % 25) / fp_t {100};
        return x + x * adjust;
    });
    MT::print_ctr("\nva_y:\n", va_y, fmt, epl_max);

    // 使用 least_squares
    auto result = least_squares(va_x, va_y, fp_t {1.0e-9});

    if (result.has_value())
    {
        auto [slope, intercept] = result.value();
        std::println("\nslope: {:.4f}, intercept: {:.4f}", slope, intercept);
    }
    else
        std::println("\nleast_squares() failed");
#else
    std::println("Example Ch19_02_ex2() requires std::expected (C++23)");
#endif
}
```
Listing 19-2-2
Example Ch19_02 – Ch19_02_ex2()

# 类 `std::slice`

`std::slice` 的实例类似于 `BLAS`⁵¹ 切片。`std::slice` 不持有或拥有任何元素。它只是将三个 `std::size_t` 值——起始索引、大小（长度）和步长——组合在一起，共同指定 `std::valarray` 中的元素。图 19-1 展示了一些 `std::slice` 的示例。切片常用于简化矩阵-向量运算和线性代数函数的编码。

![](img/620057_1_En_19_Fig1_HTML.jpg)

图 19-1 `std::slice` 对象示例

## 基本操作

清单 19-3-1 展示了示例 `Ch19_03_ex1()` 的源代码。该示例演示了 `std::slice` 类的基本用法，并说明了如何使用 `std::valarray::operator[]` 从 `std::valarray` 中检索元素。`Ch19_03_ex1()` 的开头代码块定义了一个名为 `print_va()` 的 lambda 表达式，用于打印 `std::valarray<int>& va` 的元素。请注意，`print_va()` 利用范围 `for` 循环来打印 `va` 的元素，就像普通容器一样。

```cpp
//-------------------------------------------------------------------------
// Ch19_03_ex.cpp
//-------------------------------------------------------------------------
#include <algorithm>
#include <numeric>
#include <print>
#include <ranges>
#include <valarray>
#include "Ch19_03.h"
#include "Matrix.h"

void Ch19_03_ex1()
{
    auto print_va = [](const char* msg, const std::valarray<int>& va)
    {
        std::print("{:s}", msg);
        for (int x : va)
            std::print("{:3d}", x);
        std::println("");
    };

    // 创建测试 valarray
    std::valarray<int> va1(20);
    std::iota(std::begin(va1), std::end(va1), 0);
    print_va("va1: ", va1);

    // 使用 std::slice - va1 的前四个元素
    size_t size = 4;
    std::slice sl1(0, size, 1);
    std::slice_array<int> sa1 = va1[sl1];
    std::valarray<int> va2 = sa1;
    print_va("va2: ", va2);

    // 使用 std::slice - va1 的最后 n 个元素
    size = 7;
    std::valarray<int> va3 = va1[std::slice(va1.size() - size, size, 1)];
    print_va("va3: ", va3);

    // 使用 std::slice - va1 的偶数索引元素
    size = va1.size() / 2 + va1.size() % 2;
    std::valarray<int> va4 = va1[std::slice(0, size, 2)];
    print_va("va4: ", va4);

    // 使用 std::slice - va1 的奇数索引元素
    size = va1.size() / 2;
    std::valarray<int> va5 = va1[std::slice(1, size, 2)];
    print_va("va5: ", va5);

    // 使用 std::slice - va1 的每第五个元素
    size = va1.size() / 5;
    std::valarray<int> va6 = va1[std::slice(0, size, 5)];
    print_va("va6: ", va6);
}
```

清单 19-3-1 示例 `Ch19_03` – `Ch19_03_ex1()`

在接下来的代码块中，`Ch19_03_ex1()` 使用 `std::iota(std::begin(va1), std::end(va1), 0)` 初始化 `std::valarray<int> va1(20)` 的元素。后续代码块的第二行实例化了 `std::slice sl1(0, size, 1)`。这个 `std::slice` 可用于从 `std::valarray` 中检索前 `size`（四个）元素。执行 `std::slice_array<int> sa1 = va1[sl1]` 会拷贝构造 `sa1`。类 `std::slice_array<>` 是一个辅助类，`operator[]` 使用它来维护对 `std::valarray va1` 中由 `std::slice sl1` 指定的元素子集的引用语义。然后，函数 `Ch19_03_ex1()` 使用 `std::valarray<int> va2 = sa1` 将 `va1` 的前 `size` 个元素复制到 `va2` 中。

对于大多数 `std::valarray::operator[]` 的用法，如后续代码块所示，无需显式使用 `std::slice_array<>`。在这里，函数 `Ch19_03_ex1()` 使用 `size = 7` 和 `std::valarray<int> va3 = va1[std::slice(va1.size() - size, size, 1)]`，利用 `va1` 的最后七个元素来初始化 `va3`。`Ch19_03_ex1()` 的最后三个代码块突出了 `std::slice` 的其他用法。请注意，对于每个示例，都会重新计算 `size`，以确保指定 `std::slice` 内的元素位置不会等于或超过 `va1.size()`。


示例函数 `Ch19_03_ex2()` 如清单 19-3-2 所示，详细说明了如何使用 `std::valarray` 和 `std::slice` 执行常见的矩阵运算。此示例使用了一个名为 `Matrix` 的模板类，其源代码位于 `Common/Matrix.h` 中。类 `Matrix` 的 C++ 代码很长。为了节省篇幅，我将展示 `Matrix.h` 中的相关片段，而不是完整的清单。

```
void Ch19_03_ex2()
{
    // 创建测试矩阵
    Matrix m1(4, 4);
    m1.iota(1);
    std::println("\nm1:\n{:9.1f}", m1);
    // 打印矩阵 m1 的行和列
    for (size_t i = 0; i < m1.NumRows(); ++i) {
        auto m1_row = m1.row_slice(i, m1.NumCols(), m1.row(i));
        std::println("\nm1 row {:d}:\n{:9.1f}", i, m1_row);
    }
    for (size_t i = 0; i < m1.NumCols(); ++i) {
        auto m1_col = m1.col_slice(m1.NumRows(), 1, m1.col(i));
        std::println("\nm1 col {:d}:\n{:9.1f}", i, m1_col);
    }
    // 创建测试矩阵
    Matrix m2(4, 7);
    m2.iota(10);
    std::println("\nm2:\n{:9.1f}", m2);
    Matrix m3(7, 4);
    m3.iota(20);
    std::println("\nm3:\n{:9.1f}", m3);
    // 矩阵乘法
    Matrix m4 = m2 * m3;
    std::println("\nm4:\n{:9.1f}", m4);
    // 矩阵乘法（::mul 使用 for 循环和索引）
    Matrix m5 = Matrix::mul(m2, m3);
    std::println("\nm4 == m5: {:s} (expect true)", m4 == m5);
    // 矩阵加法
    Matrix m6 = m4 + m1;
    std::println("\nm6:\n{:9.1f}", m6);
    // 矩阵的迹
    std::println("\nm1.trace(): {:.1f}", m1.trace());
}
```
清单 19-3-2
示例 Ch19_03 – Ch19_03_ex2()

`Ch19_03_ex2()` 的执行从定义测试矩阵 `Matrix<double> m1(4, 4)` 开始。两个构造函数参数指定了 `m1` 的行数和列数。在内部，类 `Matrix` 维护以下私有属性：

```
size_t m_NumRows {};
size_t m_NumCols {};
std::valarray m_Data {};
```

清单 19-3-2 中的下一条语句 `m1.iota(1)` 初始化了 `m1` 的元素。成员函数 `Matrix::iota()` 执行 `std::iota(std::begin(m_Data), std::end(m_Data), val)`。类 `Matrix` 定义了自己的 `std::formatter`（参见第 2 章），这使得可以使用 `std::println("\nm1:\n{:9.1f}", m1)` 来打印 `m1` 的元素。

接下来的 `for` 循环打印了 `m1` 中每一行的元素。执行 `m1.row(i)` 会得到一个 `std::valarray`，其元素对应于矩阵 `m1` 的第 `i` 行。以下是类 `Matrix` 中执行此操作的代码：

```
std::valarray row(size_t row) const { return m_Data[row_slice(row)]; }
std::slice row_slice(size_t row) const
{
    if (row >= m_NumRows)
        throw std::runtime_error("Matrix::row_slice - invalid row index");
    return std::slice(row * m_NumCols, m_NumCols, 1);
}
```

请注意，成员函数 `Matrix::row_slice()` 返回一个 `std::slice` 类型的对象，该对象表示指定的矩阵行。语句 `Matrix<double> m1_row(1, m1.NumCols(), m1.row(i))` 使用 `m1.row()` 的元素构造一个 `1` × `m1.NumCols()` 的 `Matrix`。随后的 `std::println("\nm1 row {:d}:\n{:9.1f}", i, m1_row)` 语句打印了 `m1_row` 的元素。

`Ch19_03_ex2()` 中的下一个代码块使用类似的 `for` 循环和成员函数 `m1.col(i)` 打印了 `m1` 的列：

```
std::valarray col(size_t col) const { return m_Data[col_slice(col)]; }
std::slice col_slice(size_t col) const
{
    if (col >= m_NumCols)
        throw std::runtime_error("Matrix::col_slice - invalid col index");
    return std::slice(col, m_NumRows, m_NumCols);
}
```

简短地岔开一下话题。两个矩阵的乘积 `C = AB`，其中 `A` 是一个 `m × p`（行 `×` 列）矩阵，`B` 是一个 `p × n` 矩阵，`C` 是一个 `m × n` 矩阵，可以使用以下公式计算：

![$$ {c}_{ij}={\sum}_{k=0}^{p-1}{a}_{ik}{b}_{kj}\kern1em i=0,\dots, m-1;\kern1em j=0,\dots, n-1 $$](img/620057_1_En_19_Chapter_TeX_Equi.png)

请注意，此公式使用从零开始的下标，因为这简化了将公式转换为 C++ 源代码的过程；大多数数学文献使用从一开始的下标。

回到清单 19-3-2 中的源代码，在初始化 `Matrix<double> m2(4, 7)` 和 `Matrix<double> m3(7, 4)` 之后，`Ch19_03_ex2()` 使用 `Matrix<double> m4 = m2 * m3` 来计算矩阵乘积。类 `Matrix` 中的以下代码执行此计算：

```
friend Matrix operator*(const Matrix& m1, const Matrix& m2)
{
    if (m1.m_NumCols != m2.m_NumRows)
        throw std::runtime_error("Matrix::operator* - invalid size");
    Matrix m3(m1.m_NumRows, m2.m_NumCols);
    for (size_t i = 0; i < m1.m_NumRows; ++i) {
        auto m1_row = m1.m_Data[m1.row_slice(i)];
        for (size_t j = 0; j < m2.m_NumCols; ++j) {
            auto m2_col = m2.m_Data[m2.col_slice(j)];
            // m3(i, j) = inner product of m1 row i, and m2 col j
            T dp = (m1_row * m2_col).sum();
            m3.m_Data[i * m3.m_NumCols + j] = dp;
        }
    }
    return m3;
}
```

要计算两个矩阵的乘积，必须使用被乘数 `m1` 的行和乘数 `m2` 的列计算一系列点积（内积）。为此，`operator*` 利用 `m1.row_slice(i)` 和 `m2.col_slice(j)` 从 `m1` 中提取第 `i` 行，从 `m2` 中提取第 `j` 列。执行 `T dp = (m1_row * m2.m_Data[col_sl]).sum()` 即可计算出所需的点积。

`Ch19_03_ex2()` 中的下一个代码块使用 `Matrix<double> m5 = Matrix<double>::mul(m2, m3)` 来计算 `m5 = m2 * m3`。函数 `mul()`（源代码未显示）使用经典的 `for` 循环和显式索引执行矩阵乘法。包含此变体是为了进行比较。

类 `Matrix` 还定义了 `operator+`，如下所示：

```
friend Matrix operator+(const Matrix& m1, const Matrix& m2)
{
    if (!same_size(m1, m2))
        throw std::runtime_error("Matrix::operator+ - size error");
    Matrix m3 = m1;
    m3.m_Data += m2.m_Data;
    return m3;
}
```


# 矩阵运算与协方差分析

为了执行矩阵加法，`operator+` 只是将两个 `std::valarray` 相加。矩阵的迹（其对角线元素之和）的计算也很直接：

```cpp
T trace() const
{
if (m_NumRows != m_NumCols)
throw std::runtime_error("Matrix::trace - non-square matrix");
auto tr_slice = std::slice(0, m_NumRows, m_NumRows + 1);
return m_Data[tr_slice].sum();
}
```

语句 `std::slice(0, m_NumRows, m_NumRows + 1)` 定义了一个表示矩阵对角线元素的切片。执行 `m_Data[tr_slice].sum()` 即可计算迹。

示例 `Ch19_03` 的结果如下。这些结果经过了一些细微的编辑以提高可读性。

```
----- Results for example Ch19_03 -----
----- Ch19_03_ex1() -----
va1:   0  1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19
va2:   0  1  2  3
va3:  13 14 15 16 17 18 19
va4:   0  2  4  6  8 10 12 14 16 18
va5:   1  3  5  7  9 11 13 15 17 19
va6:   0  5 10 15
----- Ch19_03_ex2() -----
m1:
1.0       2.0       3.0       4.0
5.0       6.0       7.0       8.0
9.0      10.0      11.0      12.0
13.0      14.0      15.0      16.0
m1 row 0:
1.0       2.0       3.0       4.0
m1 row 1:
5.0       6.0       7.0       8.0
m1 row 2:
9.0      10.0      11.0      12.0
m1 row 3:
13.0      14.0      15.0      16.0
m1 col 0:     m1 col 1:     m1 col 2:     m1 col 3:
1.0           2.0           3.0           4.0
5.0           6.0           7.0           8.0
9.0          10.0          11.0          12.0
13.0          14.0          15.0          16.0
m2:
10.0      11.0      12.0      13.0      14.0      15.0      16.0
17.0      18.0      19.0      20.0      21.0      22.0      23.0
24.0      25.0      26.0      27.0      28.0      29.0      30.0
31.0      32.0      33.0      34.0      35.0      36.0      37.0
m3:
20.0      21.0      22.0      23.0
24.0      25.0      26.0      27.0
28.0      29.0      30.0      31.0
32.0      33.0      34.0      35.0
36.0      37.0      38.0      39.0
40.0      41.0      42.0      43.0
44.0      45.0      46.0      47.0
m4:
3024.0    3115.0    3206.0    3297.0
4592.0    4732.0    4872.0    5012.0
6160.0    6349.0    6538.0    6727.0
7728.0    7966.0    8204.0    8442.0
m4 == m5: true (expect true)
m6:
3025.0    3117.0    3209.0    3301.0
4597.0    4738.0    4879.0    5020.0
6169.0    6359.0    6549.0    6739.0
7741.0    7980.0    8219.0    8458.0
m1.trace(): 34.0
```

### 协方差矩阵

协方差是一种统计度量，用于量化两个随机变量共同变化的程度。当分析多个随机变量时，通常需要计算所有可能协方差的矩阵。一旦计算出协方差矩阵，就可以用它来执行各种高级统计分析（例如，主成分分析）。

协方差矩阵的计算始于一个样本数据矩阵，如图 19-2 所示。在该图中，矩阵 `X` 的每一行代表一个随机变量（或特征），而每一列代表一个多变量观测值。

![](img/620057_1_En_19_Fig2_HTML.jpg)

图 19-2 协方差矩阵

协方差矩阵 `C` 的元素 `c[ij]` 使用以下公式计算：

![$$ {c}_{ij}=\frac{\sum_{k=0}^{n_{obv}-1}\left({x}_{ik}-{\overline{x}}_i\right)\left({x}_{jk}-{\overline{x}}_j\right)}{n_{obv}-1} $$](img/620057_1_En_19_Chapter_TeX_Equj.png)

其中 `i` = 0, 1, ⋯, `n[var]` − 1 且 `j` = 0, 1, ⋯, `n[var]` − 1。在此公式中，符号 `n[obv]` 和 `n[var]` 分别表示观测值和变量的数量。协方差矩阵始终是一个方阵（`n[var]` × `n[var]`）且对称（`c[ij]` = `c[ji]`），如图 19-2 所示。每个 `c[ij]` 元素表示随机变量 `x[i]` 和 `x[j]` 之间的协方差，而每个主对角线元素 `c[ii]` 是变量 `x[i]` 的方差。

清单 19-4-1-1 展示了源代码示例函数 `Ch19_04_ex1()`。此示例的目的是演示如何使用类 `std::valarray` 和 `std::slice` 计算协方差矩阵。

```cpp
//-------------------------------------------------------------------------
// Ch19_04_ex.cpp
//-------------------------------------------------------------------------
#include 
#include 
#include "Ch19_04.h"
#include "BmTimer.h"
#include "CovData.h"
void Ch19_04_ex1()
{
using fp_t = double;
constexpr size_t num_vars {8};
constexpr size_t num_obvs {100};
constexpr fp_t rng_min {0.0};
constexpr fp_t rng_max {25.0};
constexpr unsigned int rng_seed {1111};
// create CovData object
CovData cov_data(num_vars, num_obvs);
cov_data.generate_data(rng_min, rng_max, rng_seed);
// calculate covariance matrix
cov_data.covariance();
cov_data.save_results("Ch19_04_ex1-results.txt", "{:9.4f}");
}
```

清单 19-4-1-1 示例 `Ch19_04` – `Ch19_04_ex1()`

在清单 19-4-1-1 的顶部附近，语句 `CovData<fp_t> cov_data(num_vars, num_obvs)` 创建了一个 `CovData` 实例。模板类 `CovData`（参见 `Common/CovData.h`）是一个辅助类，它捆绑了与协方差矩阵计算相关的几个数据结构。它还包含将结果写入文本文件的代码。每个 `CovData` 对象包含以下私有属性：

```
Matrix `m_Data` {};                // 数据矩阵 (num_vars x num_obvs)
Matrix `m_CovMat` {};              // 协方差矩阵 (num_vars x num_vars)
std::valarray `m_VarMeans` {};     // 变量均值 (num_vars)
std::valarray `m_VarStdDevs`{};    // 变量标准差 (num_vars)
```

清单 19-4-1-1 中的下一条语句 `cov_data.generate_data(rng_min, rng_max, rng_seed)` 使用 `std::uniform_real_distribution` 类型的分布，用随机值填充 `CovData::m_Data`。执行 `cov_data.covariance()` 会为 `CovData::m_Data` 计算一个协方差矩阵，并将结果保存到 `CovData::m_CovMat`。以下是成员函数 `CovData::covariance()` 的代码：

```
void covariance()
{
m_VarMeans = m_Data.row_means();
m_CovMat = m_Data.covariance(m_VarMeans);
// 协方差矩阵的主对角线包含变量方差
auto variances = m_CovMat.main_diag();
m_VarStdDevs = std::sqrt(variances);
}
```

成员函数 `CovData::covariance()` 利用 `Matrix<T>::row_means()`（参见 `Common/Matrix.h`）来计算所需的变量均值。实际协方差矩阵的计算在 `Matrix<T>::covariance()` 中执行，其代码如代码清单 19-4-1-2 所示。稍后将详细介绍此函数。在计算协方差矩阵之后，`CovData::covariance()` 使用 `m_VarStdDevs = std::sqrt(variances)` 计算相应的变量标准差。

```
Matrix covariance(const std::valarray& var_means) const
{
const size_t num_vars = m_NumRows;
const size_t num_obvs = m_NumCols;
if (var_means.size() != num_vars)
throw std::runtime_error("Matrix::covariance - invalid size");
Matrix cvm(num_vars, num_vars);      // 协方差矩阵
for (size_t i = 0; i  t1 = m_Data[row_i] - var_means[i];
for (size_t j = 0; j  t2 = m_Data[row_j] - var_means[j];
T t3 = (t1 * t2).sum();
cvm.m_Data[i * num_vars + j] = t3 / (num_obvs - 1);
}
else
cvm.m_Data[i * num_vars + j] = cvm.m_Data[j * num_vars + i];
}
}
return cvm;
}
```

代码清单 19-4-1-2
示例 `Ch19_04` – `Matrix::covariance()`

如果你仔细审视前面定义的协方差矩阵公式，请注意分子本质上计算的是 ![$$ \left({x}_{i\ast }-{\overline{x}}_i\right)\;\left({x}_{j\ast }-{\overline{x}}_j\right) $$](img/620057_1_En_19_Chapter_TeX_IEq1.png)，其中 `x[i*]` 和 `x[j*]` 分别表示矩阵 `X` 的第 `i` 行和第 `j` 行。正如你已经看到的（参见示例 `Ch19_03_ex2()`），使用 `std::slice` 可以轻松地从矩阵中提取行。在代码清单 19-4-1-2 中，`Matrix<T>::covariance()` 外层 `for` 循环的前两条语句 `std::slice row_i = std::slice(i * num_obvs, num_obvs, 1)` 和 `std::valarray<T> t1 = m_Data[row_i] - var_means[i]`，从 `m_Data` 中提取第 `i` 行，并从该行的每个元素中减去 ![$$ {\overline{x}}_i $$](img/620057_1_En_19_Chapter_TeX_IEq2.png)。内层 `for` 循环首先检查 `i <= j`。如果为 `true`，则执行一组类似的语句，从 `m_Data` 中提取第 `j` 行并减去 ![$$ {\overline{x}}_j $$](img/620057_1_En_19_Chapter_TeX_IEq3.png)。执行语句 `T t3 = (t1 * t2).sum()` 完成分子表达式的计算，而 `cvm.m_Data[i * num_vars + j] = t3 / (num_obvs - 1)` 则计算并保存 `c[ij]`。如果 `i <= j` 为假，则执行 `c[ij] = c[ji]`（回想一下，协方差矩阵总是对称的）。

值得一提的是，对于大型矩阵，将一行提取并保存到 `std::valarray` 中可能比使用显式整数索引访问该行的元素要慢。类 `Matrix` 还包含一个名为 `covariance_indx(const std::valarray<T>& var_means)` 的成员函数，它使用整数索引计算协方差矩阵。你可以方便地研究此示例并将其与 `covariance()` 进行比较。示例函数 `Ch19_04_ex2()`（源代码未显示）包含对两个协方差计算函数进行性能基准测试的代码。建议你在自己的计算机上执行此代码。以下是示例 `Ch19_04_ex1()` 的结果，这些结果是从输出结果文件中复制并经过编辑以节省空间：
```

```
----- 数据矩阵（转置）-----
0:   10.7505  16.2671  12.3094  15.1944   2.5068  19.8886   5.0283  23.7072
1:    6.3864   7.9719  14.9163   2.2310  19.7471  14.0313  18.9222  10.3168
2:    6.6014   1.1641  18.9931   3.9612  20.9191   5.0176  19.6103  19.1253
...
97:   15.0232  15.6809   1.5589  10.5805   3.6461   3.6828  17.0885  11.6744
98:   16.0958  13.7763   9.5595  10.3423   4.3967   4.3943  22.4331  23.6863
99:   12.1817   8.3819  12.5211  21.3646   9.0977  14.0633   1.2102   1.7706
----- 变量均值 -----
13.4349  11.8191  13.8101  12.2710  12.3101  12.0714  11.7752  11.9075
----- 协方差矩阵 -----
0:   51.1491   9.0192  -8.0377  -2.7088  -4.7136   3.3254  -2.3661  -2.9640
1:    9.0192  46.8772   5.6651  -4.7371  -1.1666   5.7336   0.7252   4.6614
2:   -8.0377   5.6651  45.9784   0.2774  -0.5157  13.9864   5.7252   2.6287
3:   -2.7088  -4.7371   0.2774  50.7602   9.7805  -1.8174  -5.5411  -4.8787
4:   -4.7136  -1.1666  -0.5157   9.7805  55.8655  -8.2996  -3.0797   7.6506
5:    3.3254   5.7336  13.9864  -1.8174  -8.2996  55.5117   0.8668  -4.4321
6:   -2.3661   0.7252   5.7252  -5.5411  -3.0797   0.8668  53.7989   7.0524
7:   -2.9640   4.6614   2.6287  -4.8787   7.6506  -4.4321   7.0524  57.6110
----- 变量标准差 -----
7.1519   6.8467   6.7807   7.1246   7.4743   7.4506   7.3348   7.5902
```

## 内积与归约

STL 定义了几个执行实用数值操作的有用函数。您已经见过其中一些，包括 `std::iota`（示例 Ch10_06、Ch10_07 等）和 `std::accumulate`（示例 Ch03_01 和 Ch11_08）。本节中的源代码示例涵盖了更多数值操作，包括 `std::inner_product()`、`std::reduce()` 和 `std::transform_reduce()`。

清单 19-5-1 展示了示例函数 `Ch19_05_ex1()` 的源代码，该函数说明了 `std::inner_product()` 的基本用法。`Ch19_05_ex1()` 的执行从创建两个名为 `va1` 和 `va2` 的 `std::valarray<double>` 对象开始。下一条语句 `double ip_va1_va2 = std::inner_product(std::begin(va1), std::end(va1), std::begin(va2), 0.0)` 计算 `sum += (*iter1++) * (*iter2++)`，其中 `iter1` 和 `iter2` 是分别引用 `va1` 和 `va2` 中元素的迭代器。`sum` 的初始值为 `0.0`。

```cpp
//-------------------------------------------------------------------------
// Ch19_05_ex.cpp
//-------------------------------------------------------------------------
#include 
#include 
#include 
#include 
#include 
#include 
#include "Ch19_05.h"
#include "MT.h"
#include "RN.h"
void Ch19_05_ex1()
{
const char* fmt = "{:7.1f}";
constexpr size_t epl_max {10};
constexpr size_t n {10};
constexpr int rng_min {1};
constexpr int rng_max {50};
constexpr unsigned int rng_seed {3400};
// 创建测试 valarrays
auto va1 = RN::get_valarray(n, rng_min, rng_max, rng_seed);
MT::print_ctr("\nva1:\n", va1, fmt, epl_max);
auto va2 = RN::get_valarray(n, rng_min, rng_max, rng_seed + 1);
MT::print_ctr("\nva2:\n", va2, fmt, epl_max);
// 使用 std::inner_product
double ip_va1_va2 = std::inner_product(std::begin(va1), std::end(va1),
std::begin(va2), 0.0);
std::println("\nip_va1_va2: {:7.1f}", ip_va1_va2);
}
```

清单 19-5-1
示例 Ch19_05 – `Ch19_05_ex1()`

只要其他容器支持输入迭代器或前向迭代器，`std::inner_product()` 函数就可以与它们一起使用。也可以提供自定义二元函数对象来替换默认的加法和乘法，如示例函数 `Ch19_05_ex2()` 所示，该函数在清单 19-5-2 中展示。

```cpp
void Ch19_05_ex2()
{
// 创建测试向量
std::vector vec1 {"A", "B", "C", "D", "E"};
std::vector vec2 {"a", "b", "c", "d", "e"};
// 用于 std::inner_product 的二元运算符
auto ip_op1 = [](const std::string& s1, const std::string& s2)
{ return s1 + " + " + s2; };
auto ip_op2 = [](const std::string& s1, const std::string& s2)
{ return s1 + " * " + s2; };
// 下面由 std::inner_product 执行的操作：
//
//  acc = "#"; iter1 = vec1.begin(); iter2 = vec2.begin()
//  while (iter1 != vec1.end())
//  {
//      acc = ip_op1(acc, ip_op2(*iter1, *iter2))
//      ++iter1; ++iter2
//  {
std::string ip_vec1_vec2 = std::inner_product(vec1.begin(), vec1.end(),
vec2.begin(), std::string("#"), ip_op1, ip_op2);
std::println("\nip_vec1_vec2: {:s}", ip_vec1_vec2);
}
```

清单 19-5-2
示例 Ch19_05 – `Ch19_05_ex2()`

函数 `Ch19_05_ex2()` 从定义两个名为 `vec1` 和 `vec2` 的 `std::vector<std::string>` 对象开始。接下来是两个 lambda 表达式的定义：

```cpp
auto ip_op1 = [](const std::string& s1, const std::string& s2)
{ return s1 + " + " + s2; };
auto ip_op2 = [](const std::string& s1, const std::string& s2)
{ return s1 + " * " + s2; };
```

# C++ STL算法`std::reduce`与`std::transform_reduce`

## `std::inner_product` 与自定义操作

请注意，`ip_op1` 和 `ip_op2` 都执行简单的字符串拼接。执行

```cpp
std::string ip_vec1_vec2 = std::inner_product(vec1.begin(), vec1.end(),
    vec2.begin(), std::string("#"), ip_op1, ip_op2);
```

计算 `acc = ip_op1(acc, ip_op2(*iter1, *iter2))`，其中 `iter1` 的范围是 [`vec1.begin()`, `vec1.end()` )，`iter2` 的范围是 [`vec2.begin()`, `vec2.end()` )。在当前示例中，`std::inner_product()` 使用 `ip_op1()` 和 `ip_op2()` 代替加法和乘法。`acc` 的初始值为 `std::string("#")`。

## `std::reduce` 的使用与示例

示例函数 `Ch19_05_ex3()` 如清单 [19-5-3] 所示，它典型地展示了 `std::reduce()` 的用法。该函数的第一次使用 `double reduce1 = std::reduce(vec1.begin(), vec1.end())` 对 [`vec1.begin()`, `vec1.end()` ) 范围内的元素求和。`std::reduce()` 和 `std::accumulate()` 之间的区别在于前者不保证特定的执行顺序。这意味着对于非结合性和非交换性操作（例如浮点数加法），可能会产生非确定性的结果。

```cpp
void Ch19_05_ex3()
{
    const char* fmt = "{:7.1f}";
    constexpr size_t epl_max {10};
    constexpr size_t n {20};
    constexpr int rng_min {1};
    constexpr int rng_max {50};
    constexpr unsigned int rng_seed {3400};
    auto vec1 = RN::get_vector(n, rng_min, rng_max, rng_seed);
    MT::print_ctr("\nvec1:\n", vec1, fmt, epl_max);
    // 使用 std::reduce（初始值 = 0）
    double reduce1 = std::reduce(vec1.begin(), vec1.end());
    std::println("\nreduce1: {:7.1f}", reduce1);
    // 使用 std::reduce（初始值 = 1000.0）
    double reduce2 = std::reduce(vec1.begin(), vec1.end(), 1000.0);
    std::println("\nreduce2: {:7.1f}", reduce2);
    // 使用 std::reduce（初始值 = 1000.0，自定义 binary_op）
    std::println("");
    auto reduce_op =
        [](double sum, double x)
        {
            std::println("{:8.4f} {:8.4f} {:8.4f}", sum, x, sqrt(x));
            return sum + std::sqrt(x);
        };
    double reduce3 = std::reduce(vec1.begin(), vec1.end(), 0.0, reduce_op);
    std::println("\nreduce3: {:8.4f}", reduce3);
}
// 清单 19-5-3
// 示例 Ch19_05 – Ch19_05_ex3()
```

`Ch19_05_ex3()` 中的下一个代码块使用了 `double reduce2 = std::reduce(vec1.begin(), vec1.end(), 1000.0)`。请注意，这里提供了一个初始值（默认值为 `T{}`）。`Ch19_05_ex3()` 中的最后一个代码块从定义自定义二元归约运算符开始：

```cpp
auto reduce_op = [](double sum, double x)
{
    std::println("{:8.4f} {:8.4f} {:8.4f}", sum, x, sqrt(x));
    return sum + std::sqrt(x);
};
```

执行 `reduce3 = std::reduce(vec1.begin(), vec1.end(), 0.0, reduce_op)` 会将 `reduce_op()` 应用于 [`vec1.begin()`, `vec1.end()` ) 范围内的元素。

## `std::transform_reduce` 的使用与示例

本节的最后一个示例函数 `Ch19_05_ex4()` 说明了 `std::transform_reduce()` 的用法。此 STL 函数执行的操作类似于 `std::reduce()`，但同时还会执行一个变换操作。在清单 [19-5-4] 中，`Ch19_05_ex4()` 的执行从初始化两个名为 `vec1` 和 `vec2` 的 `std::vector<int>` 容器开始。在随后的代码块中，语句 `int tr1 = std::transform_reduce(vec1.begin(), vec1.end(), vec2.begin(), 0)` 对 `vec1` 和 `vec2` 中对应元素的乘积求和（即 `sum = vec1[0] * vec2[0] + vec1[1] * vec2[1] +` …）。在此使用示例中，`std::transform_reduce()` 使用 `std::plus()` 和 `std::multiplies()` 作为默认的归约和变换运算符。

```cpp
#define ENABLE_PRINT
void Ch19_05_ex4()
{
    const char* fmt = "{:5d}";
    constexpr size_t epl_max {10};
    constexpr size_t n {8};
    // 创建测试向量
    std::vector<int> vec1(n);
    std::ranges::iota(vec1, 1);
    MT::print_ctr("\nvec1:\n", vec1, fmt, epl_max);
    std::vector<int> vec2(n);
    std::ranges::iota(vec2, 10);
    MT::print_ctr("\nvec2:\n", vec2, fmt, epl_max);
    // 使用 std::transform_reduce
    // 使用默认的 std::plus (reduce_op) 和 std::multiplies (transform_op)
    int tr1 = std::transform_reduce(vec1.begin(), vec1.end(), vec2.begin(), 0);
    std::println("\ntr1: {:d}\n", tr1);
    // 使用 std::transform_reduce
    // 对所有 i 计算 reduce_op2(transform_op2(vec1[i]))
    auto reduce_op2 = [](int sum, int x)
    {
        #ifdef ENABLE_PRINT
        std::println("reduce_op2: [sum: {:5d}, x: {:5d}]", sum, x);
        #endif
        return sum + x;
    };
    auto transform_op2 = [](int x)
    { return x * x; };
    int tr2 = std::transform_reduce(vec1.begin(), vec1.end(), 0,
        reduce_op2, transform_op2);
    std::println("\ntr2: {:d}\n", tr2);
    // 使用 std::transform_reduce
    // 对所有 i 计算 reduce_op3(transform_op3(vec1[i], vec2[i]))
    auto reduce_op3 = [](int sum, int z)
    {
        #ifdef ENABLE_PRINT
        std::println("reduce_op3:    [sum: {:5d}, z: {:5d}]", sum, z);
        #endif
        return sum + z;
    };
    auto transform_op3 = [](int x, int y)
    {
        #ifdef ENABLE_PRINT
        std::println("transform_op3: [x:   {:5d}, y: {:5d}]", x, y);
        #endif
        return 2 * x + 2 * y;
    };
    int tr3 = std::transform_reduce(vec1.begin(), vec1.end(), vec2.begin(), 0,
        reduce_op3, transform_op3);
    std::println("\ntr3: {:d}\n", tr3);
}
// Listing 19-5-4
// 示例 Ch19_05 – Ch19_05_ex4()
```

`Ch19_05_ex4()` 中的后续代码块使用单个容器演示了 `std::transform_reduce()`。在此使用示例中，执行 `tr2 = std::transform_reduce(vec1.begin(), vec1.end(), 0, reduce_op2, transform_op2)` 会为 `vec1` 中的所有元素计算 `reduce_op2(transform_op2(vec1[i]))`。

第三个也是最后一个 `std::transform_reduce()` 示例从自定义运算符 `reduce_op3()` 和 `transform_op3()` 的定义开始。执行 `tr3 = std::transform_reduce(vec1.begin(), vec1.end(), vec2.begin(), 0, reduce_op3, transform_op3)` 会为 `vec1` 和 `vec2` 中的所有元素计算 `reduce_op3(transform_op3(vec1[i], vec2[i]))`。以下是示例 `Ch19_05` 的结果：

```
----- Results for example Ch19_05 -----
----- Ch19_05_ex1() -----
va1:
24.0   31.0   36.0   18.0   11.0   21.0   36.0   22.0   40.0    9.0
va2:
7.0   47.0    2.0   39.0    7.0   44.0   29.0   47.0   17.0    8.0
ip_va1_va2:  6230.0
----- Ch19_05_ex2() -----
ip_vec1_vec2: # + A * a + B * b + C * c + D * d + E * e
----- Ch19_05_ex3() -----
vec1:
24.0   31.0   36.0   18.0   11.0   21.0   36.0   22.0   40.0    9.0
35.0   13.0   15.0    8.0   39.0   13.0   48.0   50.0    2.0   26.0
reduce1:   497.0
reduce2:  1497.0
0.0000  24.0000   4.8990
4.8990  31.0000   5.5678
10.4667  36.0000   6.0000
16.4667  18.0000   4.2426
20.7094  11.0000   3.3166
24.0260  21.0000   4.5826
28.6086  36.0000   6.0000
34.6086  22.0000   4.6904
39.2990  40.0000   6.3246
45.6236   9.0000   3.0000
48.6236  35.0000   5.9161
54.5396  13.0000   3.6056
58.1452  15.0000   3.8730
62.0182   8.0000   2.8284
64.8466  39.0000   6.2450
71.0916  13.0000   3.6056
74.6971  48.0000   6.9282
81.6254  50.0000   7.0711
88.6964   2.0000   1.4142
90.1106  26.0000   5.0990
reduce3:  95.2097
----- Ch19_05_ex4() -----
vec1:
1    2    3    4    5    6    7    8
vec2:
10   11   12   13   14   15   16   17
tr1: 528
reduce_op2: [sum:     0, x:     1]
reduce_op2: [sum:     1, x:     4]
reduce_op2: [sum:     5, x:     9]
reduce_op2: [sum:    14, x:    16]
reduce_op2: [sum:    30, x:    25]
reduce_op2: [sum:    55, x:    36]
reduce_op2: [sum:    91, x:    49]
reduce_op2: [sum:   140, x:    64]
tr2: 204
transform_op3: [x:       1, y:    10]
reduce_op3:    [sum:     0, z:    22]
transform_op3: [x:       2, y:    11]
reduce_op3:    [sum:    22, z:    26]
transform_op3: [x:       3, y:    12]
reduce_op3:    [sum:    48, z:    30]
transform_op3: [x:       4, y:    13]
reduce_op3:    [sum:    78, z:    34]
transform_op3: [x:       5, y:    14]
reduce_op3:    [sum:   112, z:    38]
transform_op3: [x:       6, y:    15]
reduce_op3:    [sum:   150, z:    42]
transform_op3: [x:       7, y:    16]
reduce_op3:    [sum:   192, z:    46]
transform_op3: [x:       8, y:    17]
reduce_op3:    [sum:   238, z:    50]
tr3: 288
```

## 本章小结

以下是本章的关键学习要点：

*   `std::valarray` 类是一种一维数组结构，专为数值运算而设计。该类的实现避免了某些形式的别名问题，从而有助于编译器进行更积极的优化。

*   `std::valarray` 类支持常见的二元算术运算，例如加法、减法、乘法和除法。这些运算应用于两个 `std::valarray` 操作数中对应的元素。

*   STL 为常见的算术函数定义了 `std::valarray` 重载，包括指数、对数、三角函数和双曲函数。

*   `std::valarrary` 类没有定义迭代器成员函数 `begin()` 和 `end()`。但是，可以使用全局迭代器函数 `std::begin()` 和 `std::end()`。

*   `std::slice` 类类似于 BLAS 切片。`std::slice` 不持有或拥有任何元素。它只是将起始索引、大小（长度）和步长捆绑在一起，共同指定 `std::valarray` 中的元素，如图 19-1 所示。

*   `std::slice` 的实例可以与 `operator[]` 一起使用，以从 `std::valarray` 中提取元素组。此功能还有助于使用 `std::valarray` 对高维数组进行建模。

*   使用 `std::slices` 将大量元素从一个 `std::valarray` 复制到另一个的计算，其效率可能低于使用显式整数索引执行相同计算。

*   `std::inner_product()` 函数使用两个范围的元素计算内积。此函数支持替换内积常规加法与乘法运算的参数。

*   `std::reduce()` 函数使用 `std::plus` 或其他提供的函数对象，将某个范围的元素归约为单个值。`std::reduce()` 函数不保证特定的执行顺序，这意味着对于非结合性和非交换性运算（例如浮点数加法），可能会产生非确定性的结果。

*   `std::transform_reduce()` 函数与 `std::reduce()` 非常相似，但额外执行了一个变换操作。

脚注 1