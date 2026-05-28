# 16. 时间库

本章解释了时间库中的主要类和算法。还涵盖了比率库中的补充类。讨论的主题包括：

*   使用 `std::ratio`
*   使用 `std::chrono::duration`
*   使用时钟类
*   使用 `std::chrono::time_point`
*   日期和时间格式化
*   软件基准测试

时间库实体属于命名空间 `std::chrono`。在本章中，对 `std::chrono` 的类和算法的文本引用大多使用 `chrono::` 作为前缀，以与源代码中使用的 `namespace chrono = std::chrono` 语句保持一致。

## 比率

比率库定义了一个名为 `std::ratio` 的模板类。该类使用整数（`std::intmax_t`）分子和分母表示一个有限有理数。比率库还定义了支持 `std::ratio` 算术和比较的模板类。时间库利用 `std::ratio` 来简化使用时间间隔（`chrono::duration`）和时间点（`chrono::time_point`）的计算。你将在本章后面详细了解这些类。

关于 `std::ratio`，需要记住的最重要的一点是，分子和分母是编译时常量。使用 `std::ratio` 进行的算术和比较也是编译时操作，其优势在于有助于在编译时检测某些错误，例如除零错误。它还显著降低了程序执行期间发生算术溢出错误的风险。

### 代码清单 16-1-1

示例 `Ch16_01_ex1()` 的源代码演示了 `std::ratio` 的基本用法。该函数的开头语句 `using ra = std::ratio<12, 20>` 定义了一个名为 `ra` 的别名^(⁴⁰)，表示比率 12/20。如当前示例所示，比率通常在不创建显式对象的情况下进行操作。类 `std::ratio` 包含两个名为 `num` 和 `den` 的成员，两者都是 `static constexpr intmax_t` 类型。这些成员在随后的打印语句中被引用。如果你提前查看结果部分，`ra` 的输出显示 `num` 和 `den` 分别为 3 和 5。这是因为编译器确保 `std::ratio` 始终被约简到最简形式。

```cpp
//-------------------------------------------------------------------------
// Ch16_01_ex.cpp
//-------------------------------------------------------------------------
#include <iostream>
#include "Ch16_01.h"
void Ch16_01_ex1()
{
    // 使用 std::ratio
    using ra = std::ratio<12, 20>;      // 约简为 3 / 5
    std::println("ra::num: {:3d} ra::den: {:3d}", ra::num, ra::den);

    using rb = std::ratio<1, 15>;
    std::println("rb::num: {:3d} rb::den: {:3d}", rb::num, rb::den);

    using rc = std::ratio<42>;          // 42 / 1
    std::println("rc::num: {:3d} rc::den: {:3d}", rc::num, rc::den);

    // std::ratio 算术运算
    using rd_add = std::ratio_add<ra, rb>;
    using rd_sub = std::ratio_subtract<ra, rb>;
    using rd_mul = std::ratio_multiply<ra, rb>;
    using rd_div = std::ratio_divide<ra, rb>;

    std::println("");
    std::println("rd_add::num: {:3d} rd_add::den: {:3d}", rd_add::num, rd_add::den);
    std::println("rd_sub::num: {:3d} rd_sub::den: {:3d}", rd_sub::num, rd_sub::den);
    std::println("rd_mul::num: {:3d} rd_mul::den: {:3d}", rd_mul::num, rd_mul::den);
    std::println("rd_div::num: {:3d} rd_div::den: {:3d}", rd_div::num, rd_div::den);

    // std::ratio 关系运算符
    std::println("\nra == rb: {:s}", std::ratio_equal<ra, rb>::value);
    std::println("ra != rb: {:s}", std::ratio_not_equal<ra, rb>::value);
    std::println("ra <  rb: {:s}", std::ratio_less<ra, rb>::value);
    std::println("ra <= rb: {:s}", std::ratio_less_equal<ra, rb>::value);
    std::println("ra >  rb: {:s}", std::ratio_greater<ra, rb>::value);
    std::println("ra >= rb: {:s}", std::ratio_greater_equal<ra, rb>::value);
}
```

`Ch16_01_ex1()` 中的下两条语句定义并打印了 `rb = std::ratio<1, 15>`。最后一个 `std::ratio` 示例 `using rc = std::ratio<42>` 创建了一个 `std::ratio<42, 1>`，因为 `den` 的默认值为 1。

随后的代码块演示了 `std::ratio` 算术运算的使用。每个编译时算术运算的结果总是被约简到最简形式。`Ch16_01_ex1()` 的最后一个代码块重点展示了 `std::ratio` 的比较操作。请注意，对于每种比较类型，成员 `value` 会得出 `true` 或 `false`。

### 代码清单 16-1-2

代码清单 16-1-2 展示了下一个 `std::ratio` 示例的源代码，该示例详细说明了如何使用一些预定义的 SI^(⁴¹) `std::ratio`。

```cpp
void Ch16_01_ex2()
{
    // 使用 SI 比率
    using ra = std::milli;
    using rb = std::nano;
    std::ratio_add<ra, rb> rc_add;
    std::ratio_subtract<ra, rb> rc_sub;
    std::ratio_multiply<ra, rb> rc_mul;
    std::ratio_divide<ra, rb> rc_div;
    std::println("ra::num:    {:<20d} ra::den:    {:<20d}", ra::num, ra::den);
    std::println("rb::num:    {:<20d} rb::den:    {:<20d}", rb::num, rb::den);
    std::println("");
    std::println("rc_add.num: {:<20d} rc_add.den: {:<20d}", rc_add.num, rc_add.den);
    std::println("rc_sub.num: {:<20d} rc_sub.den: {:<20d}", rc_sub.num, rc_sub.den);
    std::println("rc_mul.num: {:<20d} rc_mul.den: {:<20d}", rc_mul.num, rc_mul.den);
    std::println("rc_div.num: {:<20d} rc_div.den: {:<20d}", rc_div.num, rc_div.den);

    // 更多 SI 比率
    using rd = std::giga;
    using re = std::tera;
    std::ratio_add<rd, re> rf_add;
    std::ratio_subtract<rd, re> rf_sub;
    std::ratio_multiply<rd, re> rf_mul;
    std::ratio_divide<rd, re> rf_div;
    std::println("");
    std::println("rd::num:    {:<20d} rd::den:    {:<20d}", rd::num, rd::den);
    std::println("re::num:    {:<20d} re::den:    {:<20d}", re::num, re::den);
    std::println("");
    std::println("rf_add.num: {:<20d} rf_add.den: {:<20d}", rf_add.num, rf_add.den);
    std::println("rf_sub.num: {:<20d} rf_sub.den: {:<20d}", rf_sub.num, rf_sub.den);
    std::println("rf_mul.num: {:<20d} rf_mul.den: {:<20d}", rf_mul.num, rf_mul.den);
    std::println("rf_div.num: {:<20d} rf_div.den: {:<20d}", rf_div.num, rf_div.den);
}
```

## 表 16-1

标准库预定义的 SI `std::ratio`。

| 名称 (``std::``) | `std::ratio<num, den>` | 以 10 为底的比率 |
|---|---|---|
| `quecto` (C++26) | 1, 1,000,000,000,000,000,000,000,000,000,000 | `10^(-30)` |
| `ronto` (C++26) | 1, 1,000,000,000,000,000,000,000,000,000 | `10^(-27)` |
| `yocto` | 1, 1,000,000,000,000,000,000,000,000,000 | `10^(-24)` |
| `zepto` | 1, 1,000,000,000,000,000,000,000,000 | `10^(-21)` |
| `atto` | 1, 1,000,000,000,000,000,000 | `10^(-18)` |
| `femto` | 1, 1,000,000,000,000,000 | `10^(-15)` |
| `pico` | 1, 1,000,000,000,000 | `10^(-12)` |
| `nano` | 1, 1,000,000,000 | `10^(-9)` |
| `micro` | 1, 1,000,000 | `10^(-6)` |
| `milli` | 1, 1,000 | `10^(-3)` |
| `centi` | 1, 100 | `10^(-2)` |
| `deci` | 1, 10 | `10^(-1)` |
| `deca` | 10, 1 | `10^1` |
| `hecto` | 100, 1 | `10^2` |
| `kilo` | 1,000, 1 | `10^3` |
| `mega` | 1,000,000, 1 | `10^6` |
| `giga` | 1,000,000,000, 1 | `10^9` |
| `tera` | 1,000,000,000,000, 1 | `10^12` |
| `peta` | 1,000,000,000,000,000, 1 | `10^15` |
| `exa` | 1,000,000,000,000,000,000, 1 | `10^18` |
| `zetta` | 1,000,000,000,000,000,000,000, 1 | `10^21` |
| `yotta` | 1,000,000,000,000,000,000,000,000, 1 | `10^24` |
| `ronna` (C++26) | 1,000,000,000,000,000,000,000,000,000, 1 | `10^27` |
| `quetta` (C++26) | 1,000,000,000,000,000,000,000,000,000,000, 1 | `10^30` |

`Ch16_01_ex2()` 的起始语句 `using ra = std::milli` 创建了一个名为 `ra` 的别名，它对应于 `std::ratio<1, 1000>`（即 `10^(-3)`）。表 16-1 列出了预定义的 SI `std::ratio` 及其对应单位。如果表 16-1 中某个预定义 `std::ratio` 的分子或分母无法用 `std::intmax_t` 表示，则 C++ 实现无需支持该 `std::ratio`。对于定义了 64 位宽 `std::intmax_t` 的 C++ 实现，有效的 SI `std::ratio` 范围在 `std::atto` 和 `std::exa` 之间。

在定义了别名 `using rb = std::nano` 之后，`Ch16_01_ex2()` 执行了一些 `std::ratio` 算术运算。同样，务必牢记这些是编译期计算。如果编译器检测到算术溢出，将会报错。要观察这一行为，请取消 `using bad = std::ratio_multiply<rb, std::atto>` 语句的注释并编译代码。

`Ch16_01_ex2()` 第二部分的代码与第一部分类似，但使用了更大的预定义 `std::ratio`。值得一提的是，示例函数 `Ch16_01_ex2()` 使用了 `using` 语句来引用 SI `std::ratio`，以避免代码行换行。对于生产代码，通常更倾向于直接使用预定义的 SI `std::ratio`。以下是示例 `Ch16_01` 的结果：

```
----- 示例 Ch16_01 的结果 -----
----- Ch16_01_ex1() -----
ra::num:   3 ra::den:   5
rb::num:   1 rb::den:  15
rc::num:  42 rc::den:   1
rd_add::num:   2 rd_add::den:   3
rd_sub::num:   8 rd_sub::den:  15
rd_mul::num:   1 rd_mul::den:  25
rd_div::num:   9 rd_div::den:   1
ra == rb: false
ra == rb: true
ra   rb: true
ra >= rb: true
----- Ch16_01_ex2() -----
ra::num:    1                    ra::den:    1000
rb::num:    1                    rb::den:    1000000000
rc_add.num: 1000001              rc_add.den: 1000000000
rc_sub.num: 999999               rc_sub.den: 1000000000
rc_mul.num: 1                    rc_mul.den: 1000000000
rc_div.num: 1000000              rc_div.den: 1
rd::num:    1000000000           rd::den:    1
re::num:    1000000000000        re::den:    1
rf_add.num: 1001000000           rf_add.den: 1
rf_sub.num: 999999000000000      rf_sub.den: 1
rf_mul.num: 1000000000000        rf_mul.den: 1
rf_div.num: 1                    rf_div.den: 1000
```

## 清单 16-2-1

`chrono::duration` 用于测量两个时间点之间的时间量。每个 `chrono::duration` 都包含一个滴答计数和一个滴答周期。后者是两次滴答之间经过的秒数。`chrono::duration` 是一个有理常数，并通过模板 `std::ratio` 以编程方式表示。命名空间 `std::chrono` 还包含其他日期和时间类，随着本章内容的深入，你将了解更多相关信息。

清单 16-2-1 展示了示例 `Ch16_02_ex1()` 的源代码。此示例演示了 `chrono::duration` 的基本用法。在该清单的顶部附近，包含了语句 `namespace chrono = std::chrono`，以缩短代码行长度并提高可读性。第一个 `chrono::duration` 用法 `chrono::duration<int, std::ratio<3600 * 24>> day {1}`，定义了一个名为 `day` 的持续时间，其类型为 `std::ratio<3600 * 24>`（即 `86400 / 1`）秒。换句话说，`day` 的一个滴答对应于 86,400 秒的滴答周期。`day` 的滴答类型是 `int`。你很快会看到，也可以指定其他类型的滴答。


# 代码示例与解释

## 清单 16-2-1：示例 `Ch16_02` – `Ch16_02_ex1()`

```cpp
//-------------------------------------------------------------------------
// Ch16_02_ex.cpp
//-------------------------------------------------------------------------
#include <iostream>
#include <chrono>
#include <print>
#include "Ch16_02.h"
namespace chrono = std::chrono;
//#define PRINT_DURATION_TYPEID  // 取消注释以打印持续时间类型 ID
void Ch16_02_ex1()
{
    // 使用 chrono::duration
    chrono::duration<int, std::ratio<3600 * 24>> day {1};
    chrono::duration<int, std::ratio<3600 * 24 * 7>> week {1};
    chrono::duration<int, std::ratio<3600 * 24 * 14>> fortnight {1};
    // chrono::duration 算术运算 - 天数
    auto num_days = 2 * fortnight - 4 * day + 3 * week;
    std::println("num_days:    {}", num_days);
    // 使用 chrono::duration_cast
    auto num_hours = chrono::duration_cast<chrono::hours>(num_days);
    std::println("num_hours:   {}", num_hours);
    // 使用 chrono::duration (非整数滴答类型)
    chrono::duration<double, std::ratio<60>> minutes90 {1.5};
    // 更多 chrono::duration 算术运算
    auto num_hours_d = 20.0 * minutes90 + 0.5 * minutes90;
    auto num_minutes = chrono::duration_cast<chrono::minutes>(num_hours_d);
    std::println("\nnum_hours_d:   {}", num_hours_d);
    std::println("num_minutes:   {}", num_minutes);
#ifdef PRINT_DURATION_TYPEID
    std::println("\ntypeid(num_days):    {}", typeid(num_days).name());
    std::println("typeid(num_hours):   {}", typeid(num_hours).name());
    std::println("typeid(num_hours_d): {}", typeid(num_hours_d).name());
    std::println("typeid(num_minutes): {}", typeid(num_minutes).name());
#endif
}
```

清单 16-2-1 中使用的第二个 `chrono::duration`，`chrono::duration<int, std::ratio<3600 * 24 * 7>> week {1}`，定义了 `week`，其以秒为单位的滴答周期等于 `std::ratio<3600 * 24 * 7>`（或 `604800 / 1`）。第一个代码块中的最后一个 `chrono::duration` 示例，`chrono::duration<int, std::ratio<3600 * 24 * 14>> fortnight {1}`，定义了一个两周的持续时间。

`Ch16_02_ex1()` 中的下一个代码块演示了使用先前定义的 `chrono::duration` 进行简单算术运算。执行 `num_days = 2 * fortnight - 4 * day + 3 * week` 计算由该算术表达式指定的天数。为什么是天数？当使用 `chrono::duration` 执行算术运算时，编译时计算会使用表达式中所有操作数的最大公约数进行。因此，`num_days` 的结果类型是 `chrono::duration<int, std::ratio<86400, 1>>`，它表示一天中的秒数。要查看 `chrono::duration` 的 `typeid`，请启用预处理器符号 `PRINT_DURATION_TYPEID`，编译并执行代码。

随后语句 `num_hours = chrono::duration_cast<chrono::hours>(num_days)` 的执行，将 `num_days` 转换为类型为 `chrono::duration<int, std::ratio<3600, 1>>` 的持续时间，即小时。

## 表 16-2：标准时间持续时间别名

| 名称 (`std::chrono::`) | 持续时间 (`std::chrono::duration<rep, period>`) |
| --- | --- |
| `nanoseconds` | `<int64, nano>` |
| `microseconds` | `<int55, micro>` |
| `milliseconds` | `<int45, milli>` |
| `seconds` | `<int35>` |
| `minutes` | `<int29, ratio<60>>` |
| `hours` | `<int23 ratio<3600>>` |
| `days` | `<int25, ratio_multiply<ratio<24>, hours::period>>` |
| `weeks` | `<int22, ratio_multiply<ratio<7>, days::period>>` |
| `years` | `<int17, ratio_multiply<ratio<146097, 400>, days::period>>` |
| `months` | `<int20, ratio_divide<years::period, ratio<12>>>` |

在表 16-2 中，请注意 `chrono::years` 代表 365.2425 天。另外，请注意 `chrono::months` 对应大约 30.44 天。

`Ch16_02_ex1()` 中的下一个代码块定义了 `chrono::duration` 类型的 `minutes15` 和 `minutes90`。请注意，这两个 `chrono::duration` 都使用了滴答类型 `double`。在这些定义之后是另一个代码块，演示了使用 `chrono::duration_cast()` 进行 `chrono::duration` 算术运算和类型转换。与前面的示例一样，这些计算是使用最大公约数进行的。

请注意，在结果部分中，每个 `chrono::duration` 值的输出都包含一个附加的单位后缀。STL 定义了一个名为 `std::formatter<std::chrono::sys_time>` 的模板类，用于处理时间库对象的默认格式化。此格式化程序还支持大量用于日期和时间的显式格式说明符。本章稍后你将看到其中的一些示例。

示例 `Ch16_02_ex2()` 中的代码，如清单 16-2-2 所示，演示了如何使用命名空间 `chrono::duration` 中的一些标准时间持续时间类。它还举例说明了时间值的字面量后缀的使用。`Ch16_02_ex2()` 的第一行 `using namespace std::chrono_literals`，启用了 `chrono` 的字面量后缀。此命名空间包含日期和时间的后缀。


# 示例 Ch16_02 – Ch16_02_ex2()

清单 16-2-2

```
void Ch16_02_ex2()
{
    using namespace std::chrono_literals;
    // 使用标准时长
    chrono::days x_days {5};
    chrono::hours x_hours {18};
    chrono::minutes x_minutes {12};
    chrono::seconds x_seconds {7};
    auto a_seconds = x_days + x_hours - x_minutes + x_seconds;
    auto a_minutes = chrono::duration_cast(a_seconds);
    auto a_hours = chrono::duration_cast(a_seconds);
    auto a_days = chrono::duration_cast(a_seconds);
    auto a_err = a_seconds - a_days;
    std::println("\na_seconds:   {:8}  a_minutes: {:8}", a_seconds, a_minutes);
    std::println("a_hours:     {:8}  a_days:    {:8}", a_hours, a_days);
    std::println("a_err:       {:8}", a_err);

    // 使用时间后缀（小时、分钟、秒）
    auto b_seconds = 17h + 47min + 18s + a_seconds;
    auto b_minutes = chrono::duration_cast(b_seconds);
    auto b_hours = chrono::duration_cast(b_seconds);
    auto b_days = chrono::duration_cast(b_seconds);
    auto b_err = b_seconds - b_days;
    std::println("\nb_seconds:   {:8}  b_minutes: {:8}", b_seconds, b_minutes);
    std::println("b_hours:     {:8}  b_days:    {:8}", b_hours, b_days);
    std::println("b_err:       {:8}", b_err);

    // 使用时间后缀（毫秒、微秒、纳秒）
    // 时长 c 的周期为 std::ratio
    auto c = 12s + 340ms + 5600us + 78901ns;
    auto c_ns = chrono::duration_cast(c);
    auto c_us = chrono::duration_cast(c);
    auto c_ms = chrono::duration_cast(c);
    auto c_sec = chrono::duration_cast(c);
    std::println("\nc_ns: {:15} c_us:  {:15}", c_ns, c_us);
    std::println("c_ms: {:15} c_sec: {:15}", c_ms, c_sec);
    std::println("\nc_sec (decimal): {:%S}", c);    // %S 指定十进制秒数

#ifdef PRINT_DURATION_TYPEID
    std::println("\ntypeid(b_seconds): {}", typeid(b_seconds).name());
    std::println("typeid(b_minutes): {}", typeid(b_minutes).name());
    std::println("typeid(b_hours):   {}", typeid(b_hours).name());
    std::println("typeid(c):         {}", typeid(c).name());
#endif
}
```

`Ch16_02_ex2()` 开头的代码块使用表 16-2 中的别名初始化了四个时长变量：`chrono::days x_days`、`chrono::hours x_hours`、`chrono::minutes x_minutes` 和 `chrono::seconds x_seconds`。下一组语句以 `a_seconds = x_days + x_hours - x_minutes + x_seconds` 的任意计算开始。随后是三个 `chrono::duration_cast()` 的使用，分别计算 `a_minutes`、`a_hours` 和 `a_days`。这些转换的目的是演示，就像普通的基础类型转换（例如 `double` 到 `int`）一样，使用 `chrono::duration_cast` 通常会导致精度损失。要观察当前示例中的这一现象，请查看结果部分中 `a_err = a_seconds - a_days` 的值。

`Ch16_02_ex2()` 中的下一个代码块演示了如何使用时间值的几个字面量后缀。在语句 `b_seconds = 17h + 47min + 18s + a_seconds` 中，后缀 `h`、`min` 和 `s` 分别表示小时、分钟和秒。为了计算 `b_seconds`，带有后缀字面量的数字会被转换为适当的比率，这意味着处理器实际上计算的是 `17 * 3600 + 47 * 60 + 18 + a_seconds`。此代码块中的其余语句与上一个代码块一样，练习了 `chrono::duration_cast()`。

`Ch16_02_ex2()` 的最后一个代码块重点介绍了其他时间后缀的使用。在第一条语句中，字面量后缀 `ms`、`us` 和 `ns` 分别对应毫秒、微秒和纳秒。计算 `c = 12s + 340ms + 5600us + 78901ns` 得到 `chrono::duration c`，其周期为 `std::ratio<1, 1000000000>`。这里需要注意的另一项是用于打印 `c` 的格式说明符 `%S`。此说明符使用十进制秒数格式化时间时长。

本节最后的示例函数重点介绍了日期时长和日历类 `chrono::year_month_day`。清单 16-2-3 展示了 `Ch16_02_ex3()` 的源代码。在该函数的顶部附近，定义了一个名为 `print_rel_ops()` 的 lambda 表达式，它打印 `ymd1` 和 `ymd2` 的完整比较结果集。

```
void Ch16_02_ex3()
{
using namespace std::chrono_literals;
// 打印关系运算结果
auto print_rel_ops = [](const auto& ymd1, const auto& ymd2)
{
std::print("\nymd1 == ymd2: {:5s}    ", ymd1 == ymd2);
std::println("ymd1 != ymd2: {:5s}", ymd1 != ymd2);
std::print("ymd1   ymd2: {:5s}    ", ymd1 >  ymd2);
std::println("ymd1 >= ymd2: {:5s}", ymd1 >= ymd2);
};
// 使用 chrono 日期后缀
chrono::year_month_day ymd1 {2025y/6/21d};
chrono::year_month_day ymd2 {2027y/6/21d};
std::println("ymd1 | ymd2 (初始值):   {} | {}", ymd1, ymd2);
print_rel_ops(ymd1, ymd2);
// 使用 chrono 日期后缀 - 更多格式
auto ymd3 {9/20d/2026y};
auto ymd4 {19d/3/2028y};
std::println("\nymd3 | ymd4 (初始值):   {} | {}", ymd3, ymd4);
// ymd 日历运算 - 月和年
ymd1 += chrono::months(6);
ymd2 -= chrono::months(18);
std::println("\nymd1 | ymd2 (运算后): {} | {}", ymd1, ymd2);
print_rel_ops(ymd1, ymd2);
auto ymd5 = ymd3 + chrono::years(4);
auto ymd6 = ymd4 - chrono::years(1);
std::println("\nymd5 | ymd6 (初始值):   {} | {}", ymd5, ymd6);
// ymd 日历运算 - 天
auto ymd7 = chrono::sys_days(ymd5) + chrono::days(7);
auto ymd8 = chrono::sys_days(ymd6) - chrono::days(28);
std::println("\nymd7 | ymd8 (初始值):   {} | {}", ymd7, ymd8);
}
```

清单 16-2-3
示例 `Ch16_02` – `Ch16_02_ex3()`

接下来是 `chrono::year_month_day ymd1 {2025y/6/21d}` 的定义。在此表达式中，注意使用了字面量后缀 `y`（年）和 `d`（日）（没有月份字面量后缀）。随后是 `ymd2` 的定义。在初始化 `ymd1` 和 `ymd2` 之后，`Ch16_02_ex3()` 打印它们的值并调用 `print_rel_ops()` 来演示 `chrono::year_month_day` 的比较。您也可以使用关键字 `auto` 以及月-日-年或日-月-年的顺序^(⁴²)来实例化一个 `chrono::year_month_day` 对象，如下一个代码块中 `ymd3` 和 `ymd4` 所示。

`Ch16_02_ex3()` 中的后续代码块演示了如何使用 `chrono::year_month_day` 对象执行日历运算。例如，执行 `ymd1 += chrono::months(6)` 会给 `ymd1` 增加六个月，而 `ymd2 -= chrono::months(18)` 则从 `ymd2` 减去 18 个月。您也可以使用年进行日历运算，如语句 `ymd5 = ymd3 + chrono::years(4)` 和 `ymd6 = ymd4 - chrono::years(1)` 所示。

类 `chrono::year_month_day` 不支持使用天进行日历运算。要执行此类计算，必须使用运算符 `chrono::sys_days()` 将 `chrono::year_month_day` 对象转换为 `chrono::time_point` 对象，如 `Ch16_02_ex3()` 的最后一个代码块所示。下一节将更详细地讨论 `chrono::time_point`。

以下是示例 `Ch16_02` 的结果：

```
----- 示例 Ch16_02 的结果 -----
----- Ch16_02_ex1() -----
num_days:    45d
num_hours:   1080h
num_hours_d:   30.75h
num_minutes:   1845min
----- Ch16_02_ex2() -----
a_seconds:   496087s   a_minutes: 8268min
a_hours:     137h      a_days:    5d
a_err:       64087s
b_seconds:   560125s   b_minutes: 9335min
b_hours:     155h      b_days:    6d
b_err:       41725s
c_ns: 12345678901ns   c_us:  12345678us
c_ms: 12345ms         c_sec: 12s
c_sec (decimal): 12.345678901
----- Ch16_02_ex3() -----
ymd1 | ymd2 (初始值):   2025-06-21 | 2027-06-21
ymd1 == ymd2: false    ymd1 != ymd2: true
ymd1   ymd2: false    ymd1 >= ymd2: false
ymd3 | ymd4 (初始值):   2026-09-20 | 2028-03-19
ymd1 | ymd2 (运算后): 2025-12-21 | 2025-12-21
ymd1 == ymd2: true     ymd1 != ymd2: false
ymd1   ymd2: false    ymd1 >= ymd2: true
ymd5 | ymd6 (初始值):   2030-09-20 | 2027-03-19
ymd7 | ymd8 (初始值):   2030-09-27 | 2027-02-19
```

## 时钟与时间点

为了执行时间测量和面向时间的运算，时间库提供了两个相互依赖的类：时钟和 `chrono::time_point`。时钟将纪元（时间参考点）和滴答周期捆绑在一起。常用时钟（如 `chrono::system_clock` 和 `chrono::utc_clock`）的纪元是 1970-01-01 00:00:00 UTC（协调世界时）。时钟的滴答周期（以秒为单位）使用 `std::ratio` 表示。顾名思义，`chrono::time_point` 实例代表一个时间点。它被实现为从时钟纪元开始的正或负时间间隔（`std::duration`）。

时间库定义了多个不同的时钟类，针对特定的使用场景，如表 16-3 所述。在此表中，标有“单调”的列表示时钟的 `now()` 函数返回的 `chrono::time_point` 对象是否单调递增（即，`now()` 返回的值*始终*大于或等于任何更早调用返回的值）。

**表 16-3**

时间库时钟类

| 名称 (`std::chrono`) | 描述 | 纪元 | 闰秒/单调 |
| --- | --- | --- | --- |
| `system_clock` | 表示来自系统实时时钟的挂钟时间；可能因夏令时、网络时间协议同步、用户更改等而调整。 | 1970-01-01 00:00:00 UTC | 否/可选 |
| `utc_clock` | 除闰秒外，与系统时钟基本相似 | 1970-01-01 00:00:00 UTC | 是/可选 |
| `steady_clock` | 独立于挂钟时间的单调时钟；用于测量时间间隔 | 未指定 | 否/是 |
| `high_resolution_clock` | 滴答周期最短的时钟；可以是独立的时钟，也可以是 `system_clock` 或 `steady_clock` 的别名 | 未指定 | 否/可选 |
| `tai_clock` | 国际原子时 | 1958-01-01 00:00:00 (1957-12-31 23:59:50 UTC) | 否/可选 |
| `gps_clock` | 全球定位系统 | 1980-01-06 00:00:00 UTC | 否/可选 |
| `file_clock` | `std::filesystem::file_time_type` 的别名；用于文件时间 | 未指定 | 否/可选 |

本章的源代码示例考虑了时钟类`chrono::system_clock`、`chrono::utc_clock`和`std::steady_clock`。大部分解释也适用于专用时钟`chrono::tai_clock`和`chrono::gps_clock`。你将在第 17 章中了解更多关于时钟`chrono::file_clock`和文件系统时间的信息。

### 清单 16-3-1 示例 `Ch16_03_ex1()`

清单 16-3-1 展示了示例函数`Ch16_03_ex1()`的源代码。此示例打印常用时钟的属性信息。在清单 16-3-1 的顶部附近，定义了一个名为`print_clock_info()`的 lambda 表达式。在此 lambda 中，模板参数`CLK`代表一个`chrono`时钟类。所有时钟类都定义了一个名为`is_steady`的`static constexpr bool`值，如果对该时钟的`now()`函数的调用返回单调递增的值，则该值为`true`；否则，`is_steady`为`false`。时钟属性`CLK::period`是一个`std::ratio`，它定义了时钟的滴答周期（以秒为单位）。

```cpp
//-------------------------------------------------------------------------
// Ch16_03_ex.cpp
//-------------------------------------------------------------------------
#include <chrono>
#include <cstdio>
#include <iostream>
#include <thread>
#include "Ch16_03.h"

namespace chrono = std::chrono;
using namespace std::chrono_literals;

void Ch16_03_ex1()
{
    // 时钟信息 lambda
    auto print_clock_info = [](const char* msg, const CLK& clk)
    {
        std::println("\n{:s} ", msg);
        std::println("type name: {:s}", typeid(clk).name());
        std::println("is_steady: {:s}", clk.is_steady);
        std::println("period:    {:s}", typeid(typename CLK::period).name());
    };

    // 打印各种时钟的时钟信息
    chrono::system_clock clk1 {};
    print_clock_info("clk1 (chrono::system_clock)", clk1);

    chrono::utc_clock clk2 {};
    print_clock_info("clk2 (chrono::utc_clock)", clk2);

    chrono::steady_clock clk3 {};
    print_clock_info("clk3 (chrono::steady_clock)", clk3);

    chrono::high_resolution_clock clk4 {};
    print_clock_info("clk4 (chrono::high_resolution_clock)", clk4);
}
```

`Ch16_03_ex1()`中随后的代码块利用`print_clock_info()`来打印时钟`chrono::system_clock`、`chrono::utc_clock`、`chrono::steady_clock`和`chrono::high_resolution_clock`的信息。表 16-4 总结了`print_clock_info()`为两台不同的测试计算机显示的信息。

**表 16-4 时钟类属性信息**

| 时钟 (std::chrono::) | 属性 | Windows 11 (msvc) | Ubuntu 23.10 (GCC) |
| :--- | :--- | :--- | :--- |
| `system_clock` | `is_steady`<br>`period` | `false`<br>`std::ratio<1,10000000>` | `false`<br>`std::ratio<1,1000000000>` |
| `utc_clock` | `is_steady`<br>`period` | `false`<br>`std::ratio<1,10000000>` | `false`<br>`std::ratio<1,1000000000>` |
| `steady_clock` | `is_steady`<br>`period` | `true`<br>`std::ratio<1,1000000000>` | `true`<br>`std::ratio<1,1000000000>` |
| `high_resolution_clock` | `is_steady`<br>`period` | `true`<br>`std::ratio<1,1000000000>` | `false`<br>`std::ratio<1,1000000000>` |

### 清单 16-3-2 示例 `Ch16_03_ex2()`

示例`Ch16_03_ex2()`，如清单 16-3-2 所示，以`chrono::time_point<chrono::system_clock> tp1_sys {}`的定义开始。请注意，`chrono::time_point`对象需要一个时钟类作为模板参数。在执行某些`chrono::time_point`操作时，会使用指定时钟的纪元。下一条语句将`tp1_utc`实例化为`chrono::utc_clock`。

```cpp
void Ch16_03_ex2()
{
    // 使用 chrono::time_point
    chrono::time_point<chrono::system_clock> tp1_sys {};
    chrono::time_point<chrono::utc_clock> tp1_utc {};

    // 打印纪元
    // %F = yyyy-mm-dd, %X = 区域设置的时间格式, %Z = 时区
    std::println("\ntp1_sys epoch: {0:%F} {0:%X} {0:%Z}", tp1_sys);
    std::println("\ntp1_utc epoch: {0:%F} {0:%X} {0:%Z}", tp1_utc);

    // 使用 chrono::system_clock
    auto tp2_sys = chrono::system_clock::now();
    auto tp2_sys_tse = tp2_sys.time_since_epoch();
    std::println("\ntp2_sys: {0:%F} {0:%X} {0:%Z}", tp2_sys);
    std::println("tp2_sys.time_since_epoch(): {}", tp2_sys_tse);

    // 使用 chrono::utc_clock
    auto tp2_utc = chrono::utc_clock::now();
    auto tp2_utc_tse = tp2_utc.time_since_epoch();
    std::println("\ntp2_utc: {0:%F} {0:%X} {0:%Z}", tp2_utc);
    std::println("tp2_utc.time_since_epoch(): {}", tp2_utc_tse);

    // 计算 sys/utc 时间差（自纪元以来的闰秒数）
    auto tp2_delta = tp2_utc_tse - tp2_sys_tse;
    std::println("\ntp2_delta: {:%S}", tp2_delta);

    // 使用带时区的时间（当前时区）
    chrono::zoned_time tp2_sys_zt(chrono::current_zone(), tp2_sys);
    std::println("\ntp2_sys: {0:%F} {0:%X} {0:%Z}", tp2_sys_zt);

    // 使用 chrono::steady_clock
    auto tp3_start = chrono::steady_clock::now();
    std::this_thread::sleep_for(500ms);
    auto tp3_stop = chrono::steady_clock::now();
    auto tp3_diff = tp3_stop - tp3_start;
    auto tp3_diff_ms = chrono::duration_cast<chrono::milliseconds>(tp3_diff);
    std::println("\ntp3_diff:    {}", tp3_diff);
    std::println("tp3_diff_ms: {}", tp3_diff_ms);
}
```

`chrono::timepoint` 的时间默认值是其时钟的纪元（epoch）。接下来的两条 `std::println()` 语句打印了 `tp1_sys` 和 `tp1_utc` 的纪元值。这里需要注意的重点是用于打印每个纪元日期（`%F` 表示 yyyy-mm-dd）、时间（`%X` 表示本地化时间）和时区（`%Z`）的格式说明符。时间库为日期和时间定义了一套广泛且独特的格式说明符。稍后你将看到这些格式说明符的其他示例。

在随后的代码块中，`Ch16_03_ex2()` 利用 `tp2_sys = chrono::system_clock::now()` 获取当前的 UTC 系统时间。下一条语句 `tp2_sys_tse = tp2_sys.time_since_epoch()` 获取一个 `std::duration` 对象，该对象表示 `tp2_sys` 与其时钟纪元之间的时间量。随后的代码块使用 `chrono::utc_clock` 执行了相同的操作。计算 `tp2_delta = tp2_utc_tse - tp2_sys_tse` 有效地确定了 `chrono::system_clock` 和 `chrono::utc_clock` 类型时钟之间的时间差。请注意结果部分中 `tp2_delta` 的值略大于 27 秒。回想一下，`chrono::utc_clock` 包含闰秒，并且在我撰写本文时，自 1970-01-01 00:00:00 纪元以来已经增加了 27 个闰秒。

为了将使用 `chrono::system_clock::now()` 获取的时间从 UTC 转换为本地时间，`Ch16_03_ex2()` 利用了 `chrono::zoned_time` 类，如下一个代码块所示。

`Ch16_03_ex2()` 的最后一个代码块重点展示了 `chrono::steady_clock::now()` 的使用。回想一下，`chrono::steady_clock()` 的实例对于测量时间间隔非常有用。请注意，在两次调用 `chrono::steady_clock::now()` 之间，有一个对 `std::this_thread::sleep_for(500ms)` 的调用，该调用会阻塞当前线程的执行至少 500 毫秒。执行 `tp3_diff = tp3_stop - tp3_start` 计算实际延迟时间，而 `tp3_diff_ms = chrono::duration_cast<chrono::milliseconds>(tp3_diff)` 将此值转换为毫秒。

下一个 chrono 示例函数，如清单 16-3-3 所示，详细说明了如何执行 `chrono::time_point` 加法运算。

```cpp
void Ch16_03_ex3()
{
// %H = 小时, %M = 分钟, %S = 十进制秒
auto print_tp = [](const char* msg, const auto& tp)
{ std::println("{0: tp = chrono::sys_days {2026y/7/4d};
std::println("");
print_tp("tp (初始值):", tp);
// chrono::time_point 算术运算 (日期)
tp += chrono::years(4) + chrono::months(5) + chrono::days(7);
print_tp("tp (日期调整后):", tp);
// chrono::time_point 算术运算 (时间)
tp += 12h + 30min + 45s + 123ms + 456us;
print_tp("tp (时间调整后):", tp);
}
清单 16-3-3
示例 Ch16_03 – Ch16_03_ex3()
```

在清单 16-3-3 中，`Ch16_03_ex3()` 利用 `chrono::time_point<chrono::system_clock> tp = chrono::sys_days {2026y/7/4d}` 将 `tp` 初始化为一个特定日期。请注意，在此表达式中，年份和天数使用了 chrono 字面量后缀。初始化后，`tp` 等于 2026-07-04 00:00:00。

接下来的两个代码块演示了 `chrono::time_point` 加法运算。第一个加法表达式利用表 16-2 中用于日期的 `chrono::duration` 别名，而第二个则应用了用于时间量的字面量后缀。在使用 `chrono::timepoint` 执行算术运算时，请始终牢记，此运算是使用表 16-2 中的 `chrono::duration` 进行的。如果 `chrono::time_point` 的时钟是 `chrono::utc_clock`，则会考虑闰秒。`chrono::time_point` 类还支持使用 `operator-` 和 `operator-=` 进行减法运算。你也可以使用 `operator++` 和 `operator--` 来调整 `chrono::time_point` 的年份。

清单 16-3-4 显示了示例 `Ch16_03_ex4()` 的源代码。此函数说明了如何使用 `chrono::time_point` 关系运算符。

```cpp
void Ch16_03_ex4()
{
// 初始化 chrono::time_points (%T = %H:%M:%S)
auto tp1 = chrono::system_clock::now();
std::this_thread::sleep_for(300ms);
auto tp2 = chrono::system_clock::now();
std::this_thread::sleep_for(200ms);
auto tp3 = chrono::system_clock::now();
std::println("tp1: {0:%F} {0:%T}", tp1);
std::println("tp2: {0:%F} {0:%T}", tp2);
std::println("tp3: {0:%F} {0:%T}", tp3);
// 执行 chrono::time_point 比较
auto cmp_tp = [](const auto& tp1, const auto& tp2)
{
std::print("\ntp1 == tp2: {:5s}", tp1 == tp2);
std::println("  tp1 != tp2: {:5s}", tp1 != tp2);
std::print("tp1   tp2: {:5s}", tp1 >  tp2);
std::println("  tp1 >= tp2: {:5s}", tp1 >= tp2);
};
cmp_tp(tp1, tp2);
cmp_tp(tp3, tp1);
}
清单 16-3-4
示例 Ch16_03 – Ch16_03_ex4()
```

`Ch16_03_ex4()` 的开头代码块使用 `chrono::system_clock::now()` 初始化了 `chrono::time_point` 变量 `tp1`、`tp2` 和 `tp3`。包含两次对 `std::this_thread::sleep_for()` 的调用是为了确保 `tp1`、`tp2` 和 `tp3` 之间存在值差异，因为 `now()` 可能返回相同的值。lambda 表达式 `cmp_op()` 中的 `std::print()` 语句包含了所有六个标准关系运算符。如你所见，使用 `chrono::time_point` 进行比较与基本类型基本相同。

本节的最后一个示例函数 `Ch16_03_ex5()` 重点介绍了 `chrono::time_point` 数学运算的使用。清单 16-3-5 中的代码以初始化 `tp_now = chrono::system_clock::now()` 开始。执行下一条语句 `tp_cast = chrono::time_point_cast<chrono::milliseconds>(tp_now)`，将 `tp_now` 的值转换为毫秒（即一个新的 `std::duration`），并将结果保存到 `tp_cast`。

# 更多时钟与时间点

## 清单 16-3-5

```cpp
void Ch16_03_ex5()
{
auto tp_now = chrono::system_clock::now();
std::println("tp_now:   {0:%F} {0:%T}", tp_now);
// 使用 chrono::time_point_cast
auto tp_cast = chrono::time_point_cast(tp_now);
std::println("\ntp_cast:  {0:%F} {0:%T}", tp_cast);
// 使用 chrono::ceil, chrono::floor, chrono::round
auto tp_ceil = chrono::ceil(tp_now);
auto tp_floor = chrono::floor(tp_now);
auto tp_round = chrono::round(tp_now);
std::println("\ntp_ceil:  {0:%F} {0:%T}", tp_ceil);
std::println("tp_floor: {0:%F} {0:%T}", tp_floor);
std::println("tp_round: {0:%F} {0:%T}", tp_round);
}
```

示例 `Ch16_03 – Ch16_03_ex5()`

`Ch16_03_ex5()` 的最后一个代码块说明了 `chrono::ceil()`、`chrono::floor()` 和 `chrono::round()` 的使用。这三个函数使用 `chrono::time_point` 执行数学舍入运算（向上、向下和最近舍入）。示例 Ch16_03 的结果紧随本段之后。这些结果将根据编译器和目标系统而有所不同。

```
----- 示例 Ch16_03 的结果 -----
----- Ch16_03_ex1() -----
clk1 (chrono::system_clock)
类型名称: struct std::chrono::system_clock
是否稳定: false
周期:    struct std::ratio
clk2 (chrono::utc_clock)
类型名称: class std::chrono::utc_clock
是否稳定: false
周期:    struct std::ratio
clk3 (chrono::steady_clock)
类型名称: struct std::chrono::steady_clock
是否稳定: true
周期:    struct std::ratio
clk4 (chrono::high_resolution_clock)
类型名称: struct std::chrono::steady_clock
是否稳定: true
周期:    struct std::ratio
----- Ch16_03_ex2() -----
tp1_sys 纪元: 1970-01-01 00:00:00 UTC
tp1_utc 纪元: 1970-01-01 00:00:00 UTC
tp2_sys: 2024-06-01 20:28:47 UTC
tp2_sys.time_since_epoch(): 17172737276003474[1/10000000]s
tp2_utc: 2024-06-01 20:28:47 UTC
tp2_utc.time_since_epoch(): 17172737546003588[1/10000000]s
tp2_delta: 27.0000114
tp2_sys: 2024-06-01 15:28:47 CDT
tp3_diff:    511917400ns
tp3_diff_ms: 511ms
----- Ch16_03_ex3() -----
tp (初始值):            2026-07-04 00:00:00.0000000
tp (日期调整后):   2030-12-10 03:42:18.0000000
tp (时间调整后):   2030-12-10 16:13:03.1234560
----- Ch16_03_ex4() -----
tp1: 2024-06-01 20:28:48.1515212
tp2: 2024-06-01 20:28:48.4642883
tp3: 2024-06-01 20:28:48.6673747
tp1 == tp2: false  tp1 != tp2: true
tp1   tp2: false  tp1 >= tp2: false
tp1 == tp2: false  tp1 != tp2: true
tp1   tp2: true   tp1 >= tp2: true
----- Ch16_03_ex5() -----
tp_now:   2024-06-01 20:28:48.6675935
tp_cast:  2024-06-01 20:28:48.667
tp_ceil:  2024-06-01 20:28:48.667594
tp_floor: 2024-06-01 20:28:48.667593
tp_round: 2024-06-01 20:28:48.667594
```

## 代码清单 16-4-1

```cpp
//-------------------------------------------------------------------------
// Ch16_04_ex.cpp
//-------------------------------------------------------------------------
#include 
#include 
#include 
#include 
#include "Ch16_04.h"
namespace chrono = std::chrono;
using namespace std::chrono_literals;
void Ch16_04_ex1()
{
// 显示当前 UTC 时间
auto now_sys = chrono::system_clock::now();
std::println("now_sys:      {0:%F} {0:%X} {0:%Z}", now_sys);
// 使用时区时间（当前时区）
chrono::zoned_time now_sys_zt(chrono::current_zone(), now_sys);
// %r = %H:%M（区域设置的 12 小时制时间），%c = 区域设置的日期和时间
std::println("\n 使用 now_sys_zt 的其他格式化示例");
std::println("now_sys_zt:   {0:%F} {0:%X} {0:%Z}", now_sys_zt);
std::println("12 小时制时间: {0:%F} {0:%r}", now_sys_zt);
std::println("显式 YMD: {0:%Y}-{0:%m}-{0:%d}", now_sys_zt);
std::println("显式 MDY: {0:%m}/{0:%d}/{0:%y}", now_sys_zt);
std::println("区域设置:       {0:%c}", now_sys_zt);
// 使用显式时区的时间
std::vector zones
{ "America/New_York", "Europe/Berlin", "Asia/Kolkata",
"Asia/Shanghai","Asia/Tokyo", "America/Vancouver" };
std::println("\n 使用显式时区的日期和时间");
for (auto zone : zones)
{
chrono::zoned_time now_sys_zt {zone, now_sys};
std::println("{0:25s} {1:%F} {1:%X} {1:%Z}", zone, now_sys_zt);
}
}
```

示例 `Ch16_04 – Ch16_04_ex1()`

该函数的起始代码块使用 `now_sys = chrono::system_clock::now()` 和 `chrono::zoned_time now_sys_zt(chrono::current_zone(), now_sys)` 来获取当前系统时间和时区时间。随后的代码块使用多种 `chrono` 格式说明符打印 `now_sys_zt`。这里需要关注的新说明符是 `%r`（区域设置的 HH:MM 12 小时制时间）和 `%c`（区域设置的日期和时间）。附录 B 包含一份参考资料，您可以查阅以获取有关 `chrono` 格式说明符的更多信息，包括本书未涉及的大量说明符。

`Ch16_04_ex1()` 的最后一个代码块演示了如何为特定的全球时区格式化时间。在此代码块中，`std::vector<std::string>` `zones` 包含来自 IANA 时区数据库的多个全球时区的区域/位置字符串（参见附录 B 的参考资料）。在随后的范围 `for` 循环中，执行 `chrono::zoned_time now_sys_zt {zone, now_sys}` 将时间 `now_sys` 从 UTC 转换为 `zone` 的本地时间。紧随其后的 `std::println()` 语句打印此值。

代码清单 16-4-2 展示了示例 `Ch16_02_ex4()` 的源代码。该示例的起始代码块演示了如何计算在特定日期或之前插入的闰秒数。执行 `sys_days1 = chrono::sys_days(2000y/1/1d)` 为 2000-01-01 实例化一个 `chrono::time_point`。接下来的两条语句 `sys_seconds1 = chrono::sys_seconds(sys_days1)` 和 `sys_tse1 = sys_seconds1.time_since_epoch()` 计算自 `sys_day1` 纪元以来的秒数。

```
//#define PRINT_TYPE_INFO     // 移除注释以打印类型信息
void Ch16_04_ex2()
{
// 计算自 2000-01-01 以来的闰秒数
auto sys_days1 = chrono::sys_days(2000y/1/1d);
auto sys_seconds1 = chrono::sys_seconds(sys_days1);
auto sys_tse1 = sys_seconds1.time_since_epoch();
auto utc_seconds1 = chrono::clock_cast(sys_seconds1);
auto utc_tse1 = utc_seconds1.time_since_epoch();
auto num_leap_seconds1 = utc_tse1 - sys_tse1;
std::println("sys_days1:         {0:%F} {0:%X} {0:%Z}", sys_days1);
std::println("sys_tse1:          {}", sys_tse1);
std::println("utc_tse1:          {}", utc_tse1);
std::println("num_leap_seconds1: {}", num_leap_seconds1);
// 计算自当前时间以来的闰秒数
auto tp_now = chrono::system_clock::now();
auto tp_now_utc = chrono::clock_cast(tp_now);
auto tp_tse_delta = tp_now_utc.time_since_epoch() - tp_now.time_since_epoch();
auto num_leap_seconds2 = chrono::duration_cast(tp_tse_delta);
std::println("\ntp_now:            {0:%F} {0:%X} {0:%Z}", tp_now);
std::println("num_leap_seconds2: {}", num_leap_seconds2);
// 确认 chrono 类类型
#ifdef PRINT_TYPE_INFO
std::println("\nsys_day1:     {:s}", typeid(sys_days1).name());
std::println("sys_seconds1: {:s}", typeid(sys_seconds1).name());
std::println("sys_tse1:     {:s}", typeid(sys_tse1).name());
std::println("utc_seconds1: {:s}", typeid(utc_seconds1).name());
#endif
static_assert(typeid(sys_days1)
== typeid(chrono::time_point));
static_assert(typeid(sys_seconds1)
== typeid(chrono::time_point));
static_assert(typeid(sys_tse1) == typeid(chrono::seconds));
static_assert(typeid(utc_seconds1)
== typeid(chrono::time_point));
}
清单 16-4-2
示例 Ch16_04 – Ch16_04_ex2()
```

执行 `utc_seconds1 = chrono::clock_cast<chrono::utc_clock>(sys_seconds1)` 将 `sys_seconds1` 时间从 `chrono::system_clock` 转换为 `chrono::utc_clock`。随后的语句 `utc_tse1 = utc_seconds1.time_since_epoch()` 使用 `chrono::utc_clock` 获取自 `sys_day1` 纪元以来的秒数。计算 `num_leap_seconds1 = utc_tse1 - sys_tse1` 得出自 `sys_days1` 以来的闰秒数。

下一个代码块演示了如何确定自 `tp_now = chrono::system_clock::now()` 以来的闰秒数。为此，`Ch16_04_ex2()` 计算了 `tp_now_utc`，即基于 `chrono::utc_clock` 的 `tp_now` 时间。然后计算 `tp_tse_delta = tp_now_utc.time_since_epoch() - tp_now.time_since_epoch()`，并使用 `num_leap_seconds2 = chrono::duration_cast<chrono::seconds>(tp_tse_delta)` 将此值转换为秒。

时间库包含大量类，很容易混淆特定对象的确切类型。`Ch16_04_ex2()` 的最后一个代码块重点展示了如何使用 `typeid()` 和 `static_assert()` 来查看或确认类类型。在初始开发或追踪涉及 `chrono` 对象的隐蔽错误时，应用这些语言特性通常很有帮助。以下是示例 Ch16_04 的结果：

```
----- Results for example Ch16_04 -----
----- Ch16_04_ex1() -----
now_sys:      2024-06-01 20:28:48 UTC
other formatting examples using now_sys_zt
now_sys_zt:   2024-06-01 15:28:48 CDT
12 hour time: 2024-06-01 03:28:48 PM
explicit YMD: 2024-06-01
explicit MDY: 06/01/24
locale:       06/01/24 15:28:48
date and time using explicit zones
America/New_York          2024-06-01 16:28:48 EDT
Europe/Berlin             2024-06-01 22:28:48 GMT+2
Asia/Kolkata              2024-06-02 01:58:48 GMT+5:30
Asia/Shanghai             2024-06-02 04:28:48 GMT+8
Asia/Tokyo                2024-06-02 05:28:48 GMT+9
America/Vancouver         2024-06-01 13:28:48 PDT
----- Ch16_04_ex2() -----
sys_days1:         2000-01-01 00:00:00 UTC
sys_tse1:          946684800s
utc_tse1:          946684822s
num_leap_seconds1: 22s
tp_now:            2024-06-01 20:28:48 UTC
num_leap_seconds2: 27s
```

## 软件基准测试
本章的最后一个示例描述了如何使用 `chrono` 组件执行基本的软件基准测试。在开发大量使用浮点运算的算法时，一个关键决策涉及使用单精度值还是双精度值。传统观点认为，双精度浮点算法的执行时间大约是单精度变体的两倍。人们可以认为这一论断始终成立，但基于实际时间测量来做出重要的性能-精度权衡决策总是更为审慎。

## 清单 16-5-1-1 展示了示例 `Ch16_05_ex1()` 的源代码。

此示例包含演示代码，用于练习一个名为 `BmTimer` 的基准测试计时类。执行 `Ch16_05_ex1()` 首先初始化 `std::vector<float> vec0` 和 `std::vector<double> vec1`。这两个向量都包含随机值。随后的代码块定义了两个 lambda 表达式 `tr_f32()` 和 `tr_f64()`，它们分别使用单精度和双精度算术执行相同的计算。

```cpp
//-------------------------------------------------------------------------
// Ch16_05_ex.cpp
//-------------------------------------------------------------------------
#include 
#include 
#include 
#include 
#include "Ch16_05.h"
#include "BmTimer.h"
#include "RN.h"
void Ch16_05_ex1()
{
constexpr int rng_min {1};
constexpr int rng_max {2000};
constexpr size_t vec_size {10'000'000};
// 创建测试向量
auto vec0 = RN::get_vector(vec_size, rng_min, rng_max);
auto vec1 = RN::get_vector(vec_size, rng_min, rng_max);
// 创建测试转换 lambda（std::cbrt(x) 是 x 的立方根）
auto tr_f32 = [](float x) { return x + std::cbrt(x); };
auto tr_f64 = [](double x) { return x + std::cbrt(x); };
// 使用稳定时钟创建 BmTimer
constexpr size_t num_iter {40};
constexpr size_t num_alg {2};
BmTimerSteadyClk bm_timer(num_iter, num_alg);
std::print("示例 Ch16_05_ex1 正在运行，请稍候 ");
// 执行测试算法
for (size_t i {0}; i < num_iter; ++i)
{
bm_timer.start(i, 0);
std::ranges::transform(vec0, vec0.begin(), tr_f32);
bm_timer.stop(i, 0);
if (i % 4 == 0)
std::cout << '.' << std::flush;
}
for (size_t i {0}; i < num_iter; ++i)
{
bm_timer.start(i, 1);
std::ranges::transform(vec1, vec1.begin(), tr_f64);
bm_timer.stop(i, 1);
if (i % 4 == 0)
std::cout << '.' << std::flush;
}
// 将结果保存到 CSV 文件
std::println("");
std::string fn {"Ch16_05_ex1_results.csv"};
bm_timer.save_to_csv(fn, "{:.2f}", BmTimerSteadyClk::EtUnit::MilliSec);
std::println("基准测试时间已保存到文件 {:s}", fn);
}
```

清单 16-5-1-1
示例 Ch16_05 – `Ch16_05_ex1()`

`Ch16_05_ex1()` 中的下一个代码块实例化了 `BmTimerSteadyClk bm_timer(num_iter, num_alg)`。类 `BmTimerSteadyClock` 是 `BmTimer<std::chrono::steady_clock>` 的别名，它利用时间库的元素来执行基准测试时间测量。`bm_timer` 的两个构造函数参数 `num_iter` 和 `num_alg` 分别对应测试迭代次数和测试算法数量。

`Ch16_05_ex1()` 中的每个 `for` 循环都使用先前定义的向量和 lambda 对测试算法执行 `num_iter` 次。在第一个 `for` 循环中，执行 `bm_timer.start(i, 0)` 记录 `std::ranges::transform(vec0, vec0.begin(), tr_f32)` 第 *i* 次迭代的开始时间。类似地，执行 `bm_timer.stop(i, 0)` 记录结束时间。第二个 `for` 循环使用 `tr_f64()` 执行相同的操作。在两个 `for` 循环执行完毕后，`Ch16_05_ex1()` 使用 `bm_timer.save_to_csv(fn, "{:.2f}", BmTimerSteadyClk::EtUnit::MilliSec)` 将 `bm_timer` 的时间测量结果保存到 CSV 文件。

## 清单 16-5-1-2 展示了模板类 `BmTimer` 的源代码。

请注意，该类指定了一个名为 `CLK` 的模板参数。此参数代表 `BmTimer` 用于记录时间值的 `chrono` 时钟类。清单 16-5-1-2 接下来是 `chrono::time_point` 别名 `TP` 和一个名为 `EtUnit` 的 `enum class` 的定义。此 `enum` 为成员函数 `BmTimer::save_to_csv()` 定义了时间单位。

```cpp
//-------------------------------------------------------------------------
// BmTimer.h
//-------------------------------------------------------------------------
#ifndef BM_TIMER_H_
#define BM_TIMER_H_
#include 
#include 
#include 
#include 
#include 
#include 
#include "Common.h"
template 
class BmTimer
{
// 时间点别名
using TP = std::chrono::time_point;
public:
enum class EtUnit
{ NanoSec, MicroSec, MilliSec, Sec, Default = Sec };
BmTimer() = delete;
BmTimer(size_t num_iter, size_t num_alg) : m_NumIter {num_iter},
m_NumAlg {num_alg}
{
static_assert(CLK::is_steady);
m_StartTimes.resize(num_iter * num_alg);
m_StopTimes.resize(num_iter * num_alg);
}
void save_to_csv(const std::string& fn, const char* fmt,
EtUnit et_unit = EtUnit::Default)
{
namespace chrono = std::chrono;
std::ofstream ofs(fn);
if (!ofs.good())
throw std::runtime_error("BmTimer::save_to_csv - 文件打开错误");
for (size_t i = 0; i >(t_temp1);
double t_elapsed = static_cast(t_temp2.count()); // 秒
switch (et_unit)
{
case EtUnit::NanoSec:
t_elapsed *= 1.0e9;
break;
case EtUnit::MicroSec:
t_elapsed *= 1.0e6;
break;
case EtUnit::MilliSec:
t_elapsed *= 1.0e3;
break;
default:
break;
}
// 将格式化后的时间写入输出文件
const char* sep = (j + 1  m_StartTimes {};
std::vector m_StopTimes {};
};
// 便捷别名
using BmTimerSteadyClk = BmTimer;
using BmTimerHighResClk = BmTimer;
#endif
```

清单 16-5-1-2
示例 Ch16_05 – 类 `BmTimer`

类 `BmTimer` 构造函数的第一条语句 `static_assert(CLK::is_steady)` 确保 `BmTimer` 指定的时钟类是稳定时钟。^(⁴³) 随后的两条语句使用提供的参数调整向量 `m_StartTimes` 和 `m_StopTimes` 的大小。

清单 16-5-1-2 接下来是成员函数 `save_to_csv()` 的定义。执行此函数会使用 `m_StartTimes` 和 `m_StopTimes` 中的值进行经过时间计算。它还会使用参数 `et_unit` 指定的时间单位将这些值写入指定的 CSV 文件。

类 `BmTimer` 的成员函数 `start()` 和 `stop()` 使用 `CLK::now()` 将时间记录到 `m_StartTimes` 或 `m_StopTimes`。在这些函数中，向量 `m_StartTimes` 和 `m_StopTimes` 被解释为二维数组。计算 `iter_id * m_NumAlg + alg_id` 确保计时测量值存储在正确的“行”和“列”中。

清单 16-5-1-2 的最后两条语句定义了两个名为 `BmTimerSteadyClk` 和 `BmTimerHighResClk` 的 `BmTimer` 便捷别名。回想一下，`chrono::steady_clock` 始终是单调的，而 `chrono::high_resolution_clock` 的单调性则是可选的。

表 16-5 总结了在两台测试计算机上运行 `Ch16_05` 代码所获得的计时测量结果。^(⁴⁴) 请注意，单精度算法比其双精度对应算法更快，但比率比人们可能预期的要接近。

表 16-5

示例 Ch16_05 的基准性能结果 – 平均值（标准差），单位毫秒

| 平台 | 单精度 | 双精度 | 比率（双精度/单精度） |
| --- | --- | --- | --- |
| 测试计算机 #1 | 260.7 (3.4) | 359.7 (2.1) | 1.38 |
| 测试计算机 #2 | 91.6 (0.2) | 103.5 (0.4) | 1.13 |

`Ch16_05` 的主要目的是提供另一个关于时间库特性的有趣且实用的示例。其次要目的是提醒我们，基于推测或错误假设对算法的性能做出关键设计决策通常是不明智的。始终使用适合特定用例的技术进行测量。

## 总结

以下是本章的关键学习要点：

*   `std::ratio` 类的实例使用整数（`std::intmax_t`）分子和分母表示一个有限有理数，这些分子和分母是编译时常量。诸如 `chrono::duration` 和 `chrono::time_point` 之类的时间库类利用 `std::ratio` 来执行编译时错误检查并简化时间计算。
*   `chrono::duration` 的实例测量两个时间点之间的时间量。每个 `chrono::duration` 包含一个滴答计数和一个以秒为单位的滴答周期。`chrono::duration` 是一个有理常量，并使用 `std::ratio` 以编程方式表示。
*   时间库时钟将纪元与滴答周期捆绑在一起。时钟的滴答周期（以秒为单位）使用 `std::ratio` 表示。表 16-3 总结了每个时间库时钟的重要方面。
*   `chrono::time_point` 表示一个时间点。它被实现为从时钟纪元开始的正或负时间间隔（`std::duration`）。
*   STL 模板类 `std::formatter<std::chrono::sys_time>` 定义了时间库对象的默认格式化规则。使用 `std::println()` 或 `std::format()` 时，您还可以使用众多显式说明符之一来格式化日期或时间。

脚注 1   2   3   4   5