# 11. 算法 – 第二部分

本章是前一章的延续。它涵盖了额外的 STL 算法，包括：

*   `For_Each` 算法
*   变换算法
*   生成算法
*   查找算法
*   包含算法
*   搜索算法
*   累加与折叠算法

本章中的某些部分仅涵盖命名空间 `std::ranges` 中的 C++20/23 算法。但是，你应该记住，这些算法中的许多在命名空间 `std` 中也有对应的 C++20 之前的版本。你还应该记住，大多数 STL 算法都定义了多个重载。始终审查所有可能的选项，并为每个用例选择最合适的重载。

## For_Each 算法

`for_each` 算法将一个函数对象应用于范围内每个解引用的迭代器。这些算法有时被用作显式编码的范围 `for` 循环的替代方案。代码清单 11-1-1 展示了示例 `Ch11_01_ex1()` 的源代码。此示例说明了 `std::for_each()` 和 `std::ranges::for_each()` 的用法。

```cpp
//-------------------------------------------------------------------------
// Ch11_01_ex.cpp
//-------------------------------------------------------------------------
#include 
#include 
#include 
#include 
#include 
#include "Ch11_01.h"
#include "MT.h"
void Ch11_01_ex1()
{
    using namespace std::numbers;
    const char* fmt = "{:9.2f} ";
    size_t epl_max {8};
    // 初始化半径测试数组
    std::array radii {};
    std::iota(radii.begin(), radii.end(), 1);
    MT::print_ctr("球体半径:\n", radii, fmt, epl_max);
    // 使用 std::for_each 打印球体表面积
    auto sphere_area = [](double r)
        { std::print("{:9.2f} ", 4.0 * pi * r * r); };
    std::println("\n 球体表面积:");
    std::for_each(radii.begin(), radii.end(), sphere_area);
    std::println("");
    // 使用 std::ranges::for_each 打印球体体积
    auto sphere_vol = [](double r)
        { std::print("{:9.2f} ", 4.0 * pi * r * r * r / 3.0); };
    std::println("\n 球体体积:");
    std::ranges::for_each(radii, sphere_vol);
    std::println("");
}
代码清单 11-1-1
示例 Ch11_01 – Ch11_01_ex1()
```

`Ch11_01_ex1()` 中的第一个代码块使用 `std::iota()` 初始化 `std::array<double, 8> radii`。在随后的代码块中，`Ch11_01_ex1()` 定义了 `sphere_area()`，该函数使用提供的半径参数计算并打印球体的表面积。在同一代码块中，语句 `std::for_each(radii.begin(), radii.end(), sphere_area)` 将 `sphere_area()` 应用于范围 `[radii.begin(), radii.end())` 内每个解引用的迭代器。在当前示例中，执行 `std::for_each()` 不会修改数组 `radii` 中的值，因为半径 `r` 是通过值传递给 `sphere_area()` 的。`Ch11_01_ex1()` 的最后一个代码块利用 `std::ranges::for_each()` 和函数对象 `sphere_vol()` 来计算球体体积。请注意，此处 `std::ranges::for_each()` 使用容器名称 `radii` 作为范围参数。

如代码清单 11-1-2 所示的示例 `Ch11_01_ex2()`，重点展示了 `std::for_each_n()` 和 `std::ranges::for_each_n()` 的用法。这些 STL 算法用于使用不同的边长计算并打印八面体的表面积和体积。请注意，`std::for_each_n()` 和 `std::ranges_for_each_n()` 都使用起始迭代器和元素计数来指定目标范围。

```cpp
void Ch11_01_ex2()
{
    using namespace std::numbers;
    const char* fmt = "{:9.2f} ";
    size_t epl_max {8};
    // 初始化边长测试数组
    std::array edge_lengths {};
    std::iota(edge_lengths.begin(), edge_lengths.end(), 1);
    MT::print_ctr("八面体边长:\n", edge_lengths, fmt, epl_max);
    // 使用 std::for_each_n 打印八面体表面积
    auto octahedron_area = [](double el)
        { std::print("{:9.2f} ", 2.0 * sqrt3 * el * el); };
    std::println("\n 八面体表面积:");
    std::for_each_n(edge_lengths.begin(), edge_lengths.size(), octahedron_area);
    std::println("");
    // 使用 std::ranges::for_each_n 打印八面体体积
    auto octahedron_vol = [](double el)
        { std::print("{:9.2f} ", sqrt2 * el * el * el / 3.0); };
    std::println("\n 八面体体积:");
    std::ranges::for_each_n(edge_lengths.begin(), edge_lengths.size(),
        octahedron_vol);
    std::println("");
}
代码清单 11-1-2
示例 Ch11_01 – Ch11_01_ex2()
```

清单 11-1-3 展示了函数 `Ch11_01_ex3()` 的源代码。请注意，lambda 表达式 `dodecahedron_area()` 指定了一个 `double&` 类型的参数，而非 `double`。此外，请注意 `dodecahedron_area()` 计算了 `x *= 15.0 * phi / std::sqrt(3.0 - phi)`。此处使用引用意味着在执行 `std::ranges::for_each(areas, dodecahedron_area)` 之后，`std::array<double, 8> areas` 包含的是计算出的十二面体面积，而非边长。

# Ch11_01_ex3() 函数

```
void Ch11_01_ex3()
{
using namespace std::numbers;
const char* fmt = "{:9.2f} ";
size_t epl_max {8};
// using std::ranges::for_each to calculate dodecahedron areas
std::array areas {};
std::iota(areas.begin(), areas.end(), 1);
MT::print_ctr("dodecahedron edge lengths:\n", areas, fmt, epl_max);
auto dodecahedron_area = [](double& x)
{ x *= 15.0 * phi / std::sqrt(3.0 - phi); };
std::ranges::for_each(areas, dodecahedron_area);
MT::print_ctr("\ndodecahedron surface areas:\n", areas, fmt, epl_max);
// using std::ranges::for_each to calculate dodecahedron volumes
std::array volumes {};
std::iota(volumes.begin(), volumes.end(), 1);
auto dodecahedron_vol = [](double& x)
{ x *= 5.0 * phi * phi * phi / (6.0 - 2.0 * phi); };
std::ranges::for_each(volumes, dodecahedron_vol);
MT::print_ctr("\ndodecahedron volumes:\n", volumes, fmt, epl_max);
}
```

清单 11-1-3 示例 `Ch11_01` – `Ch11_01_ex3()`

`Ch11_01_ex3()` 中的第二个代码块利用 `dodecahedron_vol()` 和 `std::ranges::for_each()` 来计算十二面体的体积。与面积计算类似，在执行 `std::ranges::for_each()` 之后，`std::array<double, 8> volumes` 包含的是十二面体的体积，而非边长。以下是示例 `Ch11_01` 的结果：

```
----- Results for example Ch11_01 -----
----- Ch11_01_ex1() -----
sphere radii:
1.00     2.00     3.00     4.00     5.00     6.00      7.00      8.00
sphere surface areas:
12.57    50.27   113.10   201.06   314.16   452.39    615.75    804.25
sphere volumes:
4.19    33.51   113.10   268.08   523.60   904.78   1436.76   2144.66
----- Ch11_01_ex2() -----
octahedron edge lengths:
1.00     2.00     3.00     4.00     5.00      6.00     7.00      8.00
octahedron surface areas:
3.46     13.86    31.18    55.43    86.60    124.71   169.74    221.70
octahedron volumes:
0.47      3.77    12.73    30.17    58.93    101.82   161.69    241.36
----- Ch11_01_ex3() -----
dodecahedron edge lengths:
1.00     2.00     3.00     4.00     5.00     6.00      7.00      8.00
dodecahedron surface areas:
20.65    41.29    61.94    82.58   103.23   123.87    144.52    165.17
dodecahedron volumes:
7.66    15.33    22.99    30.65    38.32    45.98     53.64     61.30
```

值得一提的是，示例 `Ch11_01` 中展示的所有 `std::for_each()` 算法都忽略了所提供的 lambda 表达式返回的任何值。对于需要利用返回值的用例，可以应用转换算法，下一节将对此进行讨论。

## 转换算法

转换算法将一个一元或二元函数对象应用于一个或两个输入范围。每个函数对象计算的结果随后被保存到一个输出范围。清单 11-2-1 展示了示例函数 `Ch11_02_ex1()` 的源代码。该函数演示了 `std::transform()` 和 `std::ranges::transform()` 的用法。

```
//-------------------------------------------------------------------------
// Ch11_02_ex.cpp
//-------------------------------------------------------------------------
#include 
#include 
#include 
#include 
#include 
#include 
#include "Ch11_02.h"
#include "AminoAcid.h"
#include "MF.h"
#include "MT.h"
void Ch11_02_ex1()
{
using namespace std::numbers;
const char* fmt {"{:9.2f} "};
constexpr size_t epl_max {8};
// create test vector of radii
std::vector radii(8);
std::iota(radii.begin(), radii.end(), 1);
MT::print_ctr("sphere radii:\n", radii, fmt, epl_max);
// using std::transform
std::vector areas(radii.size());
auto sphere_area = [](double r) { return 4.0 * pi * r * r; };
std::transform(radii.begin(), radii.end(), areas.begin(), sphere_area);
MT::print_ctr("\nsphere surface areas:\n", areas, fmt, epl_max);
// using std::ranges::transform
std::vector volumes(radii.size());
auto sphere_vol = [](double r) { return 4.0 * pi * r * r * r / 3.0; };
std::ranges::transform(radii, volumes.begin(), sphere_vol);
MT::print_ctr("\nsphere volumes:\n", volumes, fmt, epl_max);
}
```

清单 11-2-1 示例 `Ch11_02` – `Ch11_02_ex1()`

示例函数 `Ch11_02_ex1()` 以定义 `std::vector<double> radii(8)` 开始。随后的语句利用 `std::iota()` 来初始化 `radii` 的元素。接着是 lambda 表达式 `sphere_area()` 的定义。请注意，这个函数对象计算并返回半径为 `r` 的球体的表面积。在表达式 `std::transform(radii.begin(), radii.end(), areas.begin(), sphere_area)` 中，前两个参数 `radii.begin()` 和 `radii.end()` 指定了一个输入范围。参数 `areas.begin()` 指定了输出范围的第一个位置。请注意，`areas` 的大小必须等于或大于 `radii` 的大小。此处 `std::transform()` 的用法是将 `sphere_area()` 应用于 `[radii.begin(), radii.end())` 中的每个半径元素，并将每个计算出的面积保存到 `[areas.begin(), areas.end())` 中的相应位置。

在接下来的代码块中，表达式 `std::ranges::transform(radii, volumes.begin(), sphere_vol)` 计算球体的体积并将这些值保存到 `std::vector<double> volumes` 中。与你已经见过的其他 `std::ranges` 示例一样，容器名称 `radii` 为 `std::ranges::transform()` 指定了输入范围。

清单 `11-2-2` 中所示的示例函数 `Ch11_02_ex2()` 以定义 `std::vector<char> aa1` 开始，该向量包含几种氨基酸的单字母小写代码。在随后的代码块中，执行 `std::ranges::transform(aa1, aa1.begin(), tr_op1)` 将 `tr_op1()` 应用于 `aa1` 中的每个元素。请注意，此表达式中的输出迭代器是 `aa1.begin()`，这意味着此处 `std::ranges::transform()` 的用法是对 `aa1` 中的单字母代码执行原地从小写到大的转换。

```
void Ch11_02_ex2()
{
    const char* fmt1 {"'{:c}'   "};
    const char* fmt3 {"'{:3s}' "};
    constexpr size_t epl_max {12};
    // 测试氨基酸编码序列（非标准小写）
    // （编码 'x' 故意设为无效）
    std::vector aa1 {'a', 'g', 'l', 't', 'v', 'p', 'f', 'n', 'x', 'c', 'd'};
    MT::print_ctr("aa1 (初始值)\n", aa1, fmt1, epl_max);
    // 使用 std::ranges::transform（原地变换）
    auto tr_op1 = [](char aa) { return MF::to_upper(aa); };
    std::ranges::transform(aa1, aa1.begin(), tr_op1);
    MT::print_ctr("\naa1 (变换后):\n", aa1, fmt1, epl_max);
    // 使用 std::ranges::transform（非原地变换）
    auto tr_op2 = [](char aa) { return AminoAcid::to_code3(aa); };
    std::deque aa3 {};
    std::ranges::transform(aa1, std::back_inserter(aa3), tr_op2);
    MT::print_ctr("\naa3:\n", aa3, fmt3, epl_max);
}
```
清单 `11-2-2`
`示例 Ch11_02 – Ch11_02_ex2()`

`Ch11_02_ex2()` 中的后续代码块以 lambda 表达式 `tr_op2()` 的定义开始。该函数对象利用 `AminoAcid::to_code3(aa)` 将单字母氨基酸编码转换为三字母 `std::string`。接下来是 `std::deque<std::string> aa3 {}` 的定义。随后调用 `std::ranges::transform(aa1, std::back_inserter(aa3), tr_op2)`。执行该语句会将 `[aa1.begin(), aa1.end())` 中的每个单字母编码转换为对应的三字母编码，并将结果保存到 `aa3` 中。这里需要重点认识到，输入和输出范围使用了不同的容器类型。

清单 `11-2-3` 展示了最后一个变换示例的代码，该示例使用两个输入范围执行变换操作。函数 `Ch11_02_ex3()` 的执行以初始化两个名为 `vec1` 和 `vec2` 的 `std::vector<std::string>` 容器开始。接下来是二元运算符 `tr_op()` 的定义。该运算符使用参数 `s1` 和 `s2` 返回普通 `std::string` 拼接的结果。

```
void Ch11_02_ex3()
{
    const char* fmt {"{:12s}  "};
    constexpr size_t epl_max {5};
    // 初始化测试向量
    std::vector vec1 {"one", "two",  "three", "four",   "five"};
    std::vector vec2 {"un",  "deux", "trois", "quatre", "cinq"};
    MT::print_ctr("vec1:  ", vec1, fmt, epl_max);
    MT::print_ctr("\nvec2:  ", vec2, fmt, epl_max);
    // 使用 std::ranges::transform（二元运算符）
    auto tr_op = [](const std::string& s1, const std::string& s2)
    { return s1 + '-' + s2; };
    std::list list1 {};
    std::ranges::transform(vec1, vec2, std::back_inserter(list1), tr_op);
    MT::print_ctr("\nlist1: ", list1, fmt, epl_max);
}
```
清单 `11-2-3`
`示例 Ch11_02 – Ch11_02_ex3()`

在清单 `11-2-3` 中，接下来是 `std::list<std::string> list1 {}` 的定义。随后的语句 `std::ranges::transform(vec1, vec2, std::back_inserter(list1), tr_op)` 使用来自 `[vec1.begin(), vec1.end())` 和 `[vec2.begin(), vec2.end())` 的对应元素应用 `tr_op()`。每个 `tr_op()` 的结果都保存到 `list1` 中。STL 算法 `std::transform()` 和 `std::ranges::transform()` 在各种使用场景中都非常便捷。你将在后续章节中看到这些函数的更多示例。以下是源代码示例 `Ch11_02` 的结果：

```
----- 示例 Ch11_02 的结果 -----
----- Ch11_02_ex1() -----
球体半径：
1.00     2.00     3.00     4.00     5.00      6.00      7.00      8.00
球体表面积：
12.57    50.27   113.10   201.06   314.16    452.39    615.75    804.25
球体体积：
4.19    33.51   113.10   268.08   523.60    904.78   1436.76   2144.66
----- Ch11_02_ex2() -----
aa1 (初始值)
'a'   'g'   'l'   't'   'v'   'p'   'f'   'n'   'x'   'c'   'd'
aa1 (变换后)：
'A'   'G'   'L'   'T'   'V'   'P'   'F'   'N'   'X'   'C'   'D'
aa3：
'Ala' 'Gly' 'Leu' 'Thr' 'Val' 'Pro' 'Phe' 'Asn' '???' 'Cys' 'Asp'
----- Ch11_02_ex3() -----
vec1:  one           two           three         four          five
vec2:  un            deux          trois         quatre        cinq
list1: one-un        two-deux      three-trois   four-quatre   five-cinq
```

## 生成算法

生成算法会将用户指定的函数连续调用的返回值分配给范围中的每个元素。这些函数与 `std::iota()` 有些相似，但提供了更大的算法灵活性，你很快就会看到。

清单 `11-3-1` 展示了 `std::generate()` 的一个简单示例。在该清单中，`Ch11_03_ex1()` 以声明 `std::vector<double> vec1(20)` 开始。接下来是 lambda 表达式 `gen_op = [next_val = 0.0]() mutable { double x = next_val; next_val += 0.25; return x; }` 的定义。连续执行 `gen_op()` 会返回 `0.00`、`0.25`、`0.50` 等值。

```
```cpp
//-------------------------------------------------------------------------
// Ch11_03_ex.cpp
//-------------------------------------------------------------------------
#include <vector>
#include <algorithm>
#include <print>
#include "Ch11_03.h"
#include "MF.h"
#include "MT.h"
#include "MTH.h"

void Ch11_03_ex1()
{
    const char* fmt = "{:8.2f}";
    constexpr size_t epl_max {10};

    // 使用 std::generate
    // 注意：gen_op() 不允许有参数
    std::vector<double> vec1(20);
    auto gen_op = [next_val = 0.0]() mutable
    { double x = next_val; next_val += 0.25; return x; };
    std::generate(vec1.begin(), vec1.end(), gen_op);
    MT::print_ctr("vec1:\n", vec1, fmt, epl_max);
}
```
清单 11-3-1
示例 Ch11_03 – `Ch11_03_ex1()`

在 `gen_op()` 定义之后是语句 `std::generate(vec1.begin(), vec1.end(), gen_op)`。执行该语句会为 `vec1.begin()` 到 `vec1.end()` 范围中的每个元素调用 `gen_op()`。提供给 `std::generate()` 的生成函数不能有任何参数，这就是为什么 `next_val` 被定义为 `gen_op()` 中的局部变量。

在清单 11-3-2 所示的示例 `Ch11_03_ex2()` 中，lambda 表达式 `gen_op()` 包含一些任意逻辑来模拟更复杂的生成函数。再次注意，lambda 表达式 `gen_op()` 利用局部变量来维护连续调用之间的数据。

```cpp
void Ch11_03_ex2()
{
    const char* fmt = "{:2c}";
    constexpr size_t epl_max {30};

    // 使用 std::ranges::generate
    std::vector<char> vec1(26);
    auto gen_op = [next_char = 'A']() mutable
    { char c = next_char++; return (c & 0x01) ? c : MF::to_lower(c); };
    std::ranges::generate(vec1, gen_op);
    MT::print_ctr("vec1: ", vec1, fmt, epl_max);
}
```
清单 11-3-2
示例 Ch11_03 – `Ch11_03_ex2()`

清单 11-3-3-1 展示了示例 `Ch11_03_ex3()` 的源代码。该函数以一系列参数开始，`MTH::generate_sine_wave()` 使用这些参数为离散正弦波生成数据点。稍后将详细介绍。由 `MTH::generate_sine_wave()`（它利用了 `std::ranges::generate_n()`）生成的最终数据点保存到 `std::vector<double> vec1` 中。`Ch11_03_ex3()` 中的其余代码将 `vec1` 中的数据点保存到 CSV 文件中。

```cpp
void Ch11_03_ex3()
{
    constexpr double amplitude {1.0};
    constexpr double frequency {5.0};
    constexpr double phase {0.0};
    constexpr double t_start {0.0};
    constexpr double t_end {1.0};
    constexpr double t_step {0.001};

    // 创建正弦波向量（使用 std::generate_n）
    std::vector<double> vec1 = MTH::generate_sine_wave(amplitude, frequency,
            phase, t_start, t_end, t_step);
    std::println("vec.size(): {:d}", vec1.size());

    // 将正弦波向量写入 CSV 文件
    std::string fn = MF::mk_test_filename("ch11_03_ex2.csv");
    std::ofstream ofs {fn, std::ios_base::out | std::ios_base::trunc};
    if (!ofs.good())
    {
        std::println("文件打开失败: {:s}", fn);
        return;
    }

    double t {t_start};
    for (auto v : vec1)
    {
        std::println(ofs, "{:.6f}, {:.6f}", t, v);
        t += t_step;
    }
    ofs.close();
    std::println("结果已保存到文件 {:s}", fn);
}
```
清单 11-3-3-1
示例 Ch11_03 – `Ch11_03_ex3()`

代码清单 11-3-3-2 展示了 `MTH::generate_sine_wave()` 的源代码（参见 `Common/MTH.h`）。请注意，此模板函数指定了两个模板参数。参数 `typename T` 是浮点数据类型，`class C` 是返回容器类型，默认为 `std::vector<T>`。

```cpp
template <typename T, class C = std::vector<T>> requires std::floating_point<T>
auto generate_sine_wave(T amplitude, T frequency, T phase_deg,
                        T t_start, T t_end, T t_step)
{
    // 创建目标容器
    auto num_points = static_cast<std::size_t>((t_end - t_start) / t_step) + 1;
    C sine_wave(num_points);

    // 为 std::ranges::generate_n 定义 lambda 表达式
    T omega = 2 * std::numbers::pi_v<T> * frequency;
    T phase_rad = MTH::deg_to_rad(phase_deg);
    auto sw_op = [t = t_start, t_step, omega, amplitude, phase_rad]() mutable
    {
        auto x = amplitude * std::sin(omega * t + phase_rad);
        t += t_step;
        return x;
    };

    // 使用 std::ranges::generate_n
    std::ranges::generate_n(std::begin(sine_wave), sine_wave.size(), sw_op);
    return sine_wave;
}
```
代码清单 11-3-3-2
示例 Ch11_03 – `MTH::generate_sine_wave()`

函数 `MTH::generate_sine_wave()` 计算 *x*[*i*] = *A*sin(2*πft* + *ϕ*)，其中 *A* 是振幅，*f* 是频率，*t* 是时间，*ϕ* 是相位角。为正弦波生成的总点数等于 `static_cast<std::size_t>((t_end - t_start) / t_step) + 1`。请注意，这对应于在 `[t_start, t_end]` 之间每隔 `t_step` 秒生成一个数据点。

在 `MTH::generate_sine_wave()` 中，STL 算法函数 `std::ranges::generate_n()` 利用函数对象 `sw_op()` 用离散的正弦波数据点填充范围 `[sine_wave.begin(), sine_wave.begin() + num_points)`。请注意，lambda 表达式 `sw_op()` 捕获了前面描述的大部分正弦波参数，而局部变量 `t` 是时间值。图 11-1 展示了使用 `Ch11_03_ex3()` 顶部附近定义的正弦波参数生成的图表。

![](img/620057_1_En_11_Fig1_HTML.jpg)

图 11-1

`Ch11_03_ex3()` 使用 `MTH::generate_sine_wave()` 和 `std::ranges::generate_n()` 生成的正弦波图

以下是示例 Ch11_03 的结果：
```

# 查找算法

确定容器中是否存在某个元素是一项常见的编程任务。为简化此任务，C++ STL 包含了多个可用的查找算法函数。代码清单 11-4-1-1 展示了类 `Airport` 的头文件。该类将在本节及后续章节中使用。

```cpp
//-------------------------------------------------------------------------
// Airport.h
//-------------------------------------------------------------------------
#ifndef AIRPORT_H_
#define AIRPORT_H_
#include 
#include 
#include 
#include 
#include 

class Airport
{
    friend struct std::formatter;
public:
    class GeoCoord
    {
    public:
        enum class Units {Ignore, mi, km};
        GeoCoord() = default;
        GeoCoord(int lat_deg, int lat_min, int lat_sec, char lat_quad,
                 int lon_deg, int lon_min, int lon_sec, char lon_quad) :
            LatDeg {lat_deg}, LatMin {lat_min}, LatSec {lat_sec}, LatQuad {lat_quad},
            LonDeg {lon_deg}, LonMin {lon_min}, LonSec {lon_sec}, LonQuad {lon_quad} {}

        // 纬度和经度的验证函数
        static bool is_valid_lat(char quad) {return quad == 'N' || quad == 'S';}
        static bool is_valid_lon(char quad) {return quad == 'E' || quad == 'W';}
        static bool is_valid_lat(double lat) {return lat >= -90.0 && lat = -180.0 && lon  to_decimal() const;

        // 纬度和经度属性
        int LatDeg {}, LatMin {}, LatSec {};
        char LatQuad {};
        int LonDeg {}, LonMin {}, LonSec {};
        char LonQuad {};
    };

    Airport() = default;
    Airport(const std::string& country_code, const std::string& iata_code,
            const std::string& name, const GeoCoord& location) :
        m_CountryCode {country_code}, m_IataCode {iata_code}, m_Name {name},
        m_Location {location} {};

    // 访问器
    std::string CountryCode() const { return m_CountryCode; }
    void CountryCode(const std::string& country_code)
    { m_CountryCode = country_code; }
    std::string IataCode() const { return m_IataCode; }
    void IataCode(const std::string& iata_code)
    { m_IataCode = iata_code; }
    std::string Name() const { return m_Name; }
    void Name(const std::string& name) { m_Name = name; }
    GeoCoord Location() const { return m_Location; }
    void Location(const GeoCoord& location) { m_Location = location; }

    // 运算符
    friend auto operator(const Airport& ap1, const Airport& ap2)
    { return ap1.m_IataCode  ap2.m_IataCode; }
    friend bool operator==(const Airport& ap1, const Airport& ap2)
    { return ap1.m_IataCode == ap2.m_IataCode; }

    // 杂项函数
    static double calc_distance(const Airport& ap1, const Airport& ap2,
                                GeoCoord::Units units)
    { return GeoCoord::calc_distance(ap1.m_Location, ap2.m_Location, units); }

    // 静态数据生成函数
    static std::optional get(const std::string& iata_code);
    static std::string get_iata_codes_string();
    static std::vector get_vector_airports();
    static std::vector get_vector_airports_shuffle
        (unsigned int rng_seed = 42);
    static std::vector get_vector_iata_codes();
    static std::vector get_vector_iata_codes_shuffle
        (unsigned int rng_seed = 57);
    static std::vector get_vector_random_iata_codes(size_t num_codes,
                                                    unsigned int rng_seed = 73);

private:
    std::string to_str() const;
    std::string m_CountryCode {};       // 国家代码 (ISO 3166-1 alpha-2)
    std::string m_IataCode {};          // 机场代码 (IATA, 3 个字母)
    std::string m_Name {};              // 机场名称
    GeoCoord m_Location {};             // 机场位置 (纬度和经度)
};

// 类 Airport 格式化器
template  struct std::formatter : std::formatter
{
    constexpr auto parse(std::format_parse_context& pc)
    { return pc.begin(); }
    auto format(const Airport& ap, std::format_context& fc) const
    { return std::format_to(fc.out(), "{}", ap.to_str()); }
};
#endif
```
代码清单 11-4-1-1
示例 Ch11_04 – `Airport.h`

在代码清单 11-4-1-1 中，类 `Airport` 的声明以子类 `GeoCoord` 的声明开始。该类保存机场的纬度和经度数据。在 `GeoCoord` 的构造函数声明之后，是一系列用于验证纬度或经度值的 `is_valid_()` 函数。函数 `calc_distance()` 计算两个 `GeoCoord` 对象之间的大圆距离。稍后将详细介绍此函数。属性部分包含纬度和经度的整数度、分、秒（DMS）。每个纬度和经度值还包含一个单字母的象限属性。

---
```
----- Results for example Ch11_03 -----
----- Ch11_03_ex1() -----
vec1:
0.00   0.25   0.50   0.75   1.00   1.25    1.50    1.75    2.00    2.25
2.50   2.75   3.00   3.25   3.50   3.75    4.00    4.25    4.50    4.75
----- Ch11_03_ex2() -----
vec1: A b C d E f G h I j K l M n O p Q r S t U v W x Y z
----- Ch11_03_ex3() -----
vec.size(): 1001
results saved to file ./~~ch11_03_ex2.csv
```

如果你检查类`Airport`的声明，你会注意到每个实例都包含一个两位字母的国家代码、一个唯一标识机场的三位字母 IATA^(³⁴) 代码、一个名称字符串以及一个指定机场位置的`GeoCoord`。比较函数`operator<=>`和`operator==`使用机场 IATA 代码执行其操作。

代码清单 11-4-1-2 展示了类`Airport`的其余源代码。在此清单中，文件`Airport.cpp`以一个匿名命名空间开始，该命名空间初始化了`std::vector<Airport> c_Airports`。此向量包含 30 个国际机场的值，但为了节省空间，清单中仅显示了其中几个。请注意，每个`Airport`对象都包含所有前述属性。

```cpp
//-------------------------------------------------------------------------
// Airport.cpp
//-------------------------------------------------------------------------
#include
#include
#include
#include
#include
#include
#include
#include
#include
#include "Airport.h"
#include "MTH.h"

namespace
{
const std::vector c_Airports
{
// 以下数据不适用于导航目的
`Airport` {"AU", "SYD", "悉尼金斯福德·史密斯机场",
`Airport::GeoCoord`{33, 56, 46, 'S',  151, 10, 38, 'E'}},
`Airport` {"AU", "MEL", "墨尔本机场",
`Airport::GeoCoord`{37, 40, 24, 'S',  144, 50, 36, 'E'}},
`Airport` {"BR", "BSB", "巴西利亚国际机场",
`Airport::GeoCoord`{15, 52, 16, 'S',   47, 55, 7, 'W'}},
// 机场 YYC - JFK 未列入清单
`Airport` {"US", "LAX", "洛杉矶国际机场",
`Airport::GeoCoord`{33, 56, 33, 'N', 118, 24, 29, 'W'}},
`Airport` {"US", "MCO", "奥兰多国际机场",
`Airport::GeoCoord`{28, 25, 46, 'N', 81, 18, 32, 'W'}},
`Airport` {"US", "ORD", "奥黑尔国际机场",
`Airport::GeoCoord`{41, 58, 43, 'N',  87, 54, 17, 'W'}},
};
};

double `Airport::GeoCoord::calc_distance`(const `Airport::GeoCoord`& gc1,
const `Airport::GeoCoord`& gc2, `Airport::GeoCoord::Units` units)
{
constexpr double earth_radius_mi = 3959.0;
constexpr double earth_radius_km = 6371.0;
// 将度分秒转换为十进制
auto [lat1, lon1] = gc1.`to_decimal`();
auto [lat2, lon2] = gc2.`to_decimal`();
lat1 = `MTH::deg_to_rad`(lat1);
lon1 = `MTH::deg_to_rad`(lon1);
lat2 = `MTH::deg_to_rad`(lat2);
lon2 = `MTH::deg_to_rad`(lon2);
// 计算中心角
double t1 = std::sin(lat1) * std::sin(lat2);
double t2 = std::cos(lat1) * std::cos(lat2);
double t3 = std::cos(lon1 - lon2);
double angle = std::acos(t1 + t2 * t3);
// 计算最终距离
if (units == `Airport::GeoCoord::Units::mi`)
return angle * earth_radius_mi;
else if (units == `Airport::GeoCoord::Units::km`)
return angle * earth_radius_km;
else
return angle;
}

std::pair `Airport::GeoCoord::to_decimal`() const
{
// 确保纬度/经度象限有效
if (!`Airport::GeoCoord::is_valid_lat`(`LatQuad`))
throw std::runtime_error("`Airport::GeoCoord::to_dec()` - 纬度象限错误");
if (!`Airport::GeoCoord::is_valid_lon`(`LonQuad`))
throw std::runtime_error("`Airport::GeoCoord::to_dec()` - 经度象限错误");
// 将度分秒转换为十进制，包括纬度和经度
auto `dms_to_dec` = [](int deg, int min, int sec)
{ return deg + (min * 60.0 + sec) / 3600.0; };
double lat_dec = `dms_to_dec`(`LatDeg`, `LatMin`, `LatSec`);
double lon_dec = `dms_to_dec`(`LonDeg`, `LonMin`, `LonSec`);
if (`LatQuad` == 'S')
lat_dec = -lat_dec;
if (`LonQuad` == 'W')
lon_dec = -lon_dec;
return std::make_pair(lat_dec, lon_dec);
}

std::optional `Airport::get`(const std::string& iata_code)
{
// 返回与 iata_code 匹配的机场
auto pred = iata_code { return a.`IataCode`() == iata_code; };
auto iter = std::ranges::find_if(`c_Airports`, pred);
return (iter != `c_Airports`.end()) ? std::optional(*iter) : std::nullopt;
}

std::string `Airport::get_iata_codes_string`()
{
// 构建所有 IATA 代码的字符串
std::string iata_codes {};
for (const `Airport`& airport : `c_Airports`)
{
iata_codes += airport.`IataCode`();
iata_codes += ' ';
}
return iata_codes;
}

std::vector `Airport::get_vector_airports`()
{
return `c_Airports`;
}

std::vector `Airport::get_vector_airports_shuffle`(unsigned int rng_seed)
{
// 获取打乱顺序的机场向量
std::vector airports {`c_Airports`};
std::mt19937 rng {rng_seed};
std::shuffle(airports.begin(), airports.end(), rng);
std::shuffle(airports.begin(), airports.end(), rng);
return airports;
}

std::vector `Airport::get_vector_iata_codes`()
{
// 获取所有 IATA 代码的向量
std::vector iata_codes {};
for (const `Airport`& airport : `c_Airports`)
iata_codes.`emplace_back`(airport.`IataCode`());
return iata_codes;
}

std::vector `Airport::get_vector_iata_codes_shuffle`
(unsigned int rng_seed)
{
// 获取打乱顺序的 IATA 代码向量
std::vector iata_codes {`get_vector_iata_codes`()};
std::mt19937 rng {rng_seed};
std::shuffle(iata_codes.begin(), iata_codes.end(), rng);
std::shuffle(iata_codes.begin(), iata_codes.end(), rng);
return iata_codes;
}

std::vector `Airport::get_vector_random_iata_codes`(size_t num_codes,
unsigned int rng_seed)
{
// 生成随机 IATA 代码向量
const int dist_max = `static_cast<int>`(`c_Airports`.size() - 1);
std::mt19937 rng {rng_seed};
std::uniform_int_distribution dist {0, dist_max};
std::vector iata_codes(num_codes);
for (size_t i = 0; i < iata_codes.size(); ++i)
iata_codes[i] = `c_Airports`[dist(rng)].`IataCode`();
return iata_codes;
}

std::string `Airport::to_str`() const
{
std::string s {};
auto [lat, lon] = m_Location.`to_decimal`();
std::format_to(std::back_inserter(s),
"[{:2s}, {:3s}, {:s} ({:.4f}, {:.4f})]",
m_CountryCode, m_IataCode, m_Name, lat, lon);
return s;
}
```

清单 11-4-1-2 示例 Ch11_04 – Airport.cpp

`Airport.cpp` 中剩余的大部分代码都很直观，但有几个函数值得稍作说明。

### 计算两点间距离的函数

函数 `Airport::GeoCoord::calc_distance()` 用于计算两个 `GeoCoord` 位置之间的近似距离。该函数首先使用以下大圆公式计算两个位置之间的中心角：^(³⁵)

![$$ \Delta \sigma =\mathit{\operatorname{arccos}}\left(\mathit{\sin}{\phi}_1\mathit{\sin}{\phi}_2+\mathit{\cos}{\phi}_1\mathit{\cos}{\phi}_2\mathit{\cos}\Delta \lambda \right) $$](img/620057_1_En_11_Chapter_TeX_Equa.png)

在此公式中，*ϕ*[1] 和 *ϕ*[2] 是纬度，*λ*[1] 和 *λ*[2] 是经度，而 ∆*λ* = *λ*[1] − *λ*[2]。为了计算实际距离，将 ∆*σ* 乘以地球半径。在继续之前，请注意，`c_Airports` 中使用的数据以及 `Airport::GeoCoord::calc_distance()` 中执行的距离计算均不适用于实际导航目的。

### 格式转换与数据获取函数

函数 `Airport::GeoCoord::to_decimal()` 将 `GeoCoord` 的纬度和经度从 DMS（度分秒）格式转换为十进制格式。请注意，此函数返回一个 `std::pair<double, double>`。各种 `Airport::get_()` 函数用于格式化并返回从 `c_Airports` 派生的数据容器。在您学习使用 `Airport` 类的示例时，将进一步了解这些函数。

### 示例 1: 使用 `std::ranges::find()`

清单 11-4-1-3 展示了示例函数 `Ch11_04_ex1()` 的源代码。此函数使用 `std::ranges::find()` 来查找机场的 IATA 代码。在 `Ch11_04_ex1()` 的开头附近，使用 `Airport::get_vector_iata_codes()` 初始化了 `std::vector<std::string> iata_codes`。清单 11-4-1-2 展示了此函数的代码，它使用 `c_Airports` 的数据构建了一个包含 IATA 代码的 `std::vector<std::string>`。

```
//-------------------------------------------------------------------------
// Ch11_04_ex.cpp
//-------------------------------------------------------------------------
#include 
#include 
#include "Ch11_04.h"
#include "Airport.h"
#include "MT.h"
void Ch11_04_ex1()
{
const char* fmt = "{:3s} ";
constexpr size_t epl_max {10};
std::vector iata_codes {Airport::get_vector_iata_codes()};
MT::print_ctr("\niata_codes\n", iata_codes, fmt, epl_max);
std::println("");
std::vector find_codes {"AKL", "DFW", "FRA", "ORD"};
for (const std::string& find_code : find_codes)
{
// using std::ranges::find (uses operator==)
std::print("IATA code: {:s} - ", find_code);
auto iter = std::ranges::find(iata_codes, find_code);
if (iter != iata_codes.end())
std::println("found");
else
std::println("not found");
}
}
清单 11-4-1-3
示例 Ch11_04 – Ch11_04_ex1()
```

`Ch11_04_ex1()` 中的下一个内容是 `std::vector<std::string> find_codes` 的定义。这个向量包含几个 IATA 代码。随后的 `for` 循环使用 `iter = std::ranges::find(iata_codes, find_code)` 在 `iata_codes` 中搜索 `find_code`。在搜索匹配项时，`std::ranges::find()` 对指定的数据类型使用 `operator==`。如果找到匹配项，`iter` 将指向 `iata_codes` 中的第一个元素；否则，`iter` 等于 `iata_codes.end()`。

### 示例 2: 使用 `std::ranges::find_if()`

清单 11-4-2 中所示的示例 `Ch11_04_ex2()`，重点展示了 `std::ranges::find_if()` 的使用。此函数使用一元谓词在范围内查找元素。`Ch11_04_ex2()` 的开头代码块使用 `std::vector<Airport> airports = Airport::get_vector_airports()` 来初始化一个包含所有 `Airport` 对象的向量。接下来是 lambda 表达式 `find_op()` 的定义：

```
auto find_op = [](const Airport& airport)
{ auto [lat, lon] = airport.Location().to_decimal(); return lat < 0; };
```

如果机场的纬度（十进制）小于零（即机场位于地球南半球），则谓词 `find_op()` 返回 `true`。请注意，`find_op()` 使用了结构化绑定来解析 `to_decimal()` 返回的 `std::pair<double, double>` 中的纬度和经度。

```
void Ch11_04_ex2()
{
const char* fmt = "{} ";
constexpr size_t epl_max {1};
// vector of airports
std::vector airports = Airport::get_vector_airports();
MT::print_ctr("\nairports\n", airports, fmt, epl_max);
// using std::find_if (uses specfied find predicate)
auto find_op = [](const Airport& airport)
{ auto [lat, lon] = airport.Location().to_decimal(); return lat < 0; };
std::println("\nairports found:");
auto iter = airports.begin();
while (1)
{
iter = std::ranges::find_if(iter, airports.end(), find_op);
if (iter == airports.end())
break;
std::println("{}", *iter);
iter++;
}
}
清单 11-4-2
示例 Ch11_04 – Ch11_04_ex2()
```

在 `find_op()` 定义之后，是语句 `iter = airports.begin()`，它将 `iter` 初始化为 `airports` 中的第一个元素。在 `Ch11_04_ex2()` 的 `while` 循环中，执行 `iter = std::ranges::find_if(iter, airports.end(), find_op)` 会返回一个迭代器，指向 `airports` 中下一个使 `find_op()` 返回 `true` 的 `Airport` 对象。然后，它解引用此迭代器以打印机场的数据。如果 `std::ranges::find_if()` 返回 `airports.end()`，则表示在指定范围内所有元素上 `find_op()` 都返回了 `false`。

# 清单 11-4-3

展示了下一个查找示例的源代码。在函数 `Ch11_04_ex3()` 中，`std::vector<Airport>` `find_airports` 包含三个 `Airport` 对象。对于当前示例，只需要 IATA 代码。在 `Ch11_04_ex3()` 的 `while` 循环中，语句 `iter = std::ranges::find_first_of(iter, airports.end(), find_airports.begin(), find_airports.end())` 返回一个迭代器，指向范围 `[iter, airports.end())` 中第一个与 `find_airports` 中任何元素匹配的元素。对于当前示例，函数 `std::ranges::find_first_of()` 使用了 `Airport::operator==`，该运算符通过 IATA 代码进行比较。

```cpp
void Ch11_04_ex3()
{
    std::vector<Airport> airports = Airport::get_vector_airports();
    // list of airports to find (Airport::operator== compares IATA codes)
    std::vector<Airport> find_airports
    {
        Airport {"", "CDG", "", Airport::GeoCoord {}},
        Airport {"", "ZRH", "", Airport::GeoCoord {}},
        Airport {"", "FRA", "", Airport::GeoCoord {}},
    };

    // using std::ranges::find_first_of
    std::println("\nairports found using find_first_of:");
    auto iter = airports.begin();
    while (1)
    {
        iter = std::ranges::find_first_of(iter, airports.end(),
                                          find_airports.begin(), find_airports.end());
        if (iter == airports.end())
            break;

        std::println("{}", *iter);
        iter++;
    }
}
```

## 清单 11-4-3

示例 Ch11_04 – `Ch11_04_ex3()`

最后一个 `std::find_` 示例，如清单 11-4-4 所示，演示了 `std::ranges::find_last()` (C++23) 的使用。在清单 11-4-4 中，函数 `Ch11_04_ex4()` 使用 `Airport::get_vector_random_iata_codes(60)` 将 `std::vector<std::string>` `iata_codes` 初始化为包含 60 个随机 IATA 代码。下一个值得注意的内容是 `std::vector<std::string>` `find_vals` 的声明。这个向量包含几个 `std::ranges::find_last()` 将要搜索的 IATA 代码。

```cpp
//#define PRINT_SUBRANGE   // 移除注释以启用
void Ch11_04_ex4()
{
#ifdef __cpp_lib_ranges_find_last
    const char* fmt = "{:3s} ";
    constexpr size_t epl_max {15};
    std::vector<std::string> iata_codes { Airport::get_vector_random_iata_codes(60) };
    MT::print_ctr("\niata_codes:\n", iata_codes, fmt, epl_max);

    // 要查找的 IATA 代码
    std::vector<std::string> find_vals
    {"ARN", "IAH", "MXX", "PVG", "WLG"};

    // 使用 std::ranges::find_last
    for (const auto& find_val : find_vals)
    {
        std::print("\nfind_val: {:3s} | airport ", find_val);

        // std::ranges::find_last 返回迭代器子范围
        // 找到对象         iter_sr = [找到对象的迭代器, iata_codes.end())
        // 未找到对象       iter_sr = [iata_codes.end(), iata_codes.end())
        auto iter_sr = std::ranges::find_last(iata_codes, find_val);
        if (iter_sr.begin() != iata_codes.end())
        {
#ifdef PRINT_SUBRANGE
            std::println("subrange iter_sr");
            for (auto iter = iter_sr.begin(); iter != iter_sr.end(); ++iter)
                std::print ("{:3s} ", *iter);
            std::println("");
#endif
            // 计算位置
            auto find_pos = std::distance(iata_codes.begin(), iter_sr.begin());
            std::println("found (position = {:d})", find_pos);

            // 打印找到的机场
            std::optional<Airport> airport { Airport::get(find_val) };
            if (airport)
                std::println("{}", airport.value());
        }
        else
            std::println("not found");
    }
#else
    std::println("Ch11_04_ex4() requires __cpp_lib_ranges_find_last (C++23)");
#endif
}
```

## 清单 11-4-4

示例 Ch11_04 – `Ch11_04_ex4()`

在 `Ch11_04_ex4()` 的 `for` 循环中，执行语句 `iter_sr = std::ranges::find_last(iata_codes, find_val)` 会返回一个迭代器子范围。迭代器子范围简单来说就是存在于另一个范围内的一个范围。如果 `iter_sr.begin() != iata_codes.end()` 为 `true`，则 `find_last()` 找到了一个匹配的 IATA 代码，并且 `iter_sr.begin()` 指向 `iata_codes` 中的该代码。`if` 块内的代码利用 `find_pos = std::distance(iata_codes.begin(), iter_sr.begin())` 来计算刚找到的 IATA 代码在 `iata_codes` 中的位置。执行 `std::optional<Airport> airport { Airport::get(find_val) }` 会返回一个 `std::optional<Airport>` 对象，用于打印机场数据。对于当前示例，请注意 `Airport::get(find_val)` 将始终返回一个值。图 11-2 更详细地说明了 `std::ranges::find_last()` 的执行过程。

![图 11-2](img/620057_1_En_11_Fig2_HTML.jpg)

图 11-2

`iter_sr = std::ranges::find_last(iata_codes, find_val)` 的执行示例

STL 还包含其他 `std::ranges::find_if_` 算法函数，包括 `std::ranges::find_if_not()`、`std::ranges::find_last_if()`、`std::ranges::find_last_if_not()`、`std::ranges::find_end()` 和 `std::ranges::adjacent_find()`。以下是示例 Ch11_04 的结果：

----- Results for example `Ch11_04` -----
### `Ch11_04_ex1()` -----
`iata_codes`
SYD MEL BSB YYC YEG YVR YYZ ZRH SCL PEK
PVG BER FRA MUN CDG TLS GLA LHR DEL KIX
NRT OSL AKL WLG ARN IAH JFK LAX MCO ORD
IATA code: AKL - found
IATA code: DFW - not found
IATA code: FRA - found
IATA code: ORD - found
### `Ch11_04_ex2()` -----
`airports`
[AU, SYD, Sydney Kingsford Smith (-33.9461, 151.1772)]
[AU, MEL, Melbourne (-37.6733, 144.8433)]
[BR, BSB, Brasilia International (-15.8711, -47.9186)]
[CA, YYC, Calgary International (51.1225, -114.0133)]
[CA, YEG, Edmonton International (43.6767, -79.6306)]
[CA, YVR, Vancouver International (49.1947, -123.1839)]
[CA, YYZ, Toronto Pearson International (53.3100, -113.5794)]
[CH, ZRH, Zurich (47.4314, 8.5492)]
[CL, SCL, Santiago International (-33.3928, -70.7911)]
[CN, PEK, Beijing Capital International (40.0725, 116.5975)]
[CN, PVG, Shanghai Pudong International (31.1433, 121.8053)]
[DE, BER, Berlin Brandenburg (52.3667, 13.5033)]
[DE, FRA, Frankfurt (50.0333, 8.5706)]
[DE, MUN, Munich Franz Josef Stauss (48.3539, 11.7861)]
[FR, CDG, Paris Charles de Gaulle (49.0097, 2.5478)]
[FR, TLS, Toulouse-Blagnac (43.6350, 1.3678)]
[GB, GLA, Glasgow (55.8719, -4.4331)]
[GB, LHR, Heathrow International (51.4775, -0.4614)]
[IN, DEL, Indira Gandhi International (28.5686, 77.1122)]
[JP, KIX, Kansai International (34.4306, 135.2303)]
[JP, NRT, Narita International (35.7653, 140.3856)]
[NO, OSL, Oslo Gardermoen (60.2028, 11.0839)]
[NZ, AKL, Auckland (-37.0081, 174.7917)]
[NZ, WLG, Wellington International (-41.3272, 174.8053)]
[SE, ARN, Stockholm Arlanda (59.5019, 17.9186)]
[US, IAH, George Bush International (29.9844, -95.3414)]
[US, JFK, John F Kennedy International (40.6397, -74.0789)]
[US, LAX, Los Angeles International (33.9425, -118.4081)]
[US, MCO, Orlando International (28.4294, -81.3089)]
[US, ORD, O'Hare International (41.9786, -87.9047)]
`airports` found:
[AU, SYD, Sydney Kingsford Smith (-33.9461, 151.1772)]
[AU, MEL, Melbourne (-37.6733, 144.8433)]
[BR, BSB, Brasilia International (-15.8711, -47.9186)]
[CL, SCL, Santiago International (-33.3928, -70.7911)]
[NZ, AKL, Auckland (-37.0081, 174.7917)]
[NZ, WLG, Wellington International (-41.3272, 174.8053)]
### `Ch11_04_ex3()` -----
`airports` found using `find_first_of`:
[CH, ZRH, Zurich (47.4314, 8.5492)]
[DE, FRA, Frankfurt (50.0333, 8.5706)]
[FR, CDG, Paris Charles de Gaulle (49.0097, 2.5478)]
### `Ch11_04_ex4()` -----
`iata_codes`:
KIX PEK GLA DEL TLS YVR DEL TLS CDG PEK YYZ BSB ZRH IAH LHR
CDG WLG ARN PEK MCO FRA LHR LHR CDG ZRH JFK LAX PEK YEG AKL
LHR YYC ZRH MUN JFK YYZ LAX YVR YYC WLG ORD YYC MEL ZRH MEL
BER TLS GLA SYD NRT PVG KIX YVR MCO SCL PVG ORD BSB MCO TLS
`find_val`: ARN | `airport` found (position = 17)
[SE, ARN, Stockholm Arlanda (59.5019, 17.9186)]
`find_val`: IAH | `airport` found (position = 13)
[US, IAH, George Bush International (29.9844, -95.3414)]
`find_val`: MXX | `airport` not found
`find_val`: PVG | `airport` found (position = 55)
[CN, PVG, Shanghai Pudong International (31.1433, 121.8053)]
`find_val`: WLG | `airport` found (position = 39)
[NZ, WLG, Wellington International (-41.3272, 174.8053)]

## 包含算法
包含算法返回一个 `bool` 值，表示容器或范围中是否存在某个元素。清单 11-5-1-1 展示了类 `Mineral` 的源代码。该类在示例函数 `Ch11_05_ex1()` 中使用，也将在后续章节中使用。

```cpp
//-------------------------------------------------------------------------
// Mineral.h
//-------------------------------------------------------------------------
#ifndef MINERAL_H_
#define MINERAL_H_
#include 
#include 
#include 
#include 
class Mineral
{
friend struct std::formatter;
static constexpr unsigned int c_RngSeedDef {119};
public:
Mineral() = default;
Mineral(const char* name, double hardness) : m_Name {name},
m_Hardness {hardness} {};
Mineral(const std::string& name, double hardness) : m_Name {name},
m_Hardness {hardness} {};
// 访问器
std::string Name() const { return m_Name; }
double Hardness() const { return m_Hardness; }
// 运算符
friend auto operator(const Mineral& mineral1, const Mineral& mineral2)
{
auto cmp = mineral1.m_Hardness  mineral2.m_Hardness;
return (cmp == 0) ? mineral1.m_Name  mineral2.m_Name : cmp;
}
friend bool operator==(const Mineral& mineral1, const Mineral& mineral2)
{
return mineral1.m_Hardness == mineral2.m_Hardness &&
mineral1.m_Name == mineral2.m_Name;
}
// 杂项数据生成函数
static std::vector get_vector_all();
static std::vector get_vector_all_shuffle(
unsigned int rng_seed = c_RngSeedDef, unsigned int num_shuffles = 4);
static std::vector get_vector_random(std::size_t vec_size,
unsigned int rng_seed = c_RngSeedDef);
static std::vector get_vector_sample(std::size_t vec_size,
unsigned int rng_seed = c_RngSeedDef + 7);
private:
std::string to_str() const;
std::string m_Name {};      // 矿物名称
double m_Hardness {};       // 近似硬度（莫氏硬度）
};
// 类 Mineral 的格式化器
template  struct std::formatter : std::formatter
{
constexpr auto parse(std::format_parse_context& pc)
{ return pc.begin(); }
auto format(const Mineral& mineral, std::format_context& fc) const
{ return std::format_to(fc.out(), "{}", mineral.to_str()); }
};
#endif
//-------------------------------------------------------------------------
// Mineral.cpp
//-------------------------------------------------------------------------
#include 
#include 
#include 
#include 
#include 
#include 
#include "Mineral.h"
namespace
{
const std::vector c_Minerals
{
Mineral {"滑石", 1.0},                  Mineral {"双晶石", 1.5},
Mineral {"水钠锰矿", 1.5},              Mineral {"石膏", 2.0},
Mineral {"蓝铜矿", 2.5},                Mineral {"方铅矿", 2.625},
Mineral {"辉铜矿", 2.75},               Mineral {"方解石", 3.0},
Mineral {"碳酸钠矾", 3.25},             Mineral {"玫瑰砷酸钙石", 3.5},
Mineral {"文石", 3.75},                 Mineral {"萤石", 4.0},
Mineral {"红锌矿", 4.25},               Mineral {"砷钙铜矿", 4.5},
Mineral {"林德格伦矿", 4.5},            Mineral {"磷灰石", 5.0},
Mineral {"钙钛矿", 5.25},               Mineral {"硅钠钙石", 5.5},
Mineral {"锐钛矿", 5.75},               Mineral {"正长石", 6.0},
Mineral {"硬绿泥石", 6.5},              Mineral {"石英", 7.0},
Mineral {"鲍文矿", 7.0},                Mineral {"锆石", 7.5},
Mineral {"黄玉", 8.0},                  Mineral {"金绿宝石", 8.5},
Mineral {"桐柏矿", 8.5},                Mineral {"刚玉", 9.0},
Mineral {"碳化硅", 9.25},               Mineral {"金刚石", 10.0},
};
};
std::vector Mineral::get_vector_all()
{
return c_Minerals;
}
std::vector Mineral::get_vector_all_shuffle(unsigned int rng_seed,
unsigned int num_shuffles)
{
std::mt19937_64 rng {rng_seed};
std::vector minerals {c_Minerals};
for (unsigned int i {0}; i  Mineral::get_vector_random(std::size_t vec_size,
unsigned int rng_seed)
{
const int dist_max = static_cast(c_Minerals.size() - 1);
std::mt19937 rng {rng_seed};
std::uniform_int_distribution dist {0, dist_max};
std::vector minerals(vec_size);
for (size_t i {}; i  Mineral::get_vector_sample(size_t vec_size,
unsigned int rng_seed)
{
std::vector minerals {};
std::mt19937_64 rng {rng_seed};
size_t n = std::min(c_Minerals.size(), vec_size);
std::sample(c_Minerals.cbegin(), c_Minerals.cend(),
std::back_inserter(minerals), n, rng);
std::shuffle(minerals.begin(), minerals.end(), rng);
return minerals;
}
std::string Mineral::to_str() const
{
std::string s{};
std::format_to(std::back_inserter(s), "[{:<13s} ", m_Name);
std::format_to(std::back_inserter(s), "{:7.3f}]", m_Hardness);
return s;
}
清单 11-5-1-1 示例 `Ch11_05` – 矿物类
```

### 清单 11-5-1-1

在清单 11-5-5-1 中，请注意每个 `Mineral` 对象都包含一个名称属性（`m_Name`）和一个硬度属性（`m_Hardness`）。类 `Mineral` 的关系运算符 `operator<=>` 和 `operator==` 在与 `m_Hardness` 进行比较时（主观上具有更高优先级）会同时使用这两个属性。^(³⁶) 在 `Mineral.cpp` 的顶部附近，有一个名为 `c_Minerals` 的 `std::vector<Mineral>`。与你已经见过的其他用户定义类类似，类 `Mineral` 定义了一系列 `get_vector_()` 函数，这些函数返回已初始化的 `std::vector< Mineral>` 对象，用于测试目的。

### 清单 11-5-1-2

清单 11-5-1-2 展示了示例 `Ch11_05_ex1()` 的源代码。该函数的起始代码块使用 `Mineral::get_vector_all()` 来初始化 `std::vector<Mineral> minerals`。在打印语句之后，是 `std::vector<Mineral> find_vals` 的定义，其中包含几个 `Mineral` 实例。请注意，`find_vals` 中的每个 `Mineral` 实例都包含一个名称和一个硬度值。

```cpp
//-------------------------------------------------------------------------
// Ch11_05_ex.cpp
//-------------------------------------------------------------------------
#include 
#include 
#include "Ch11_05.h"
#include "MT.h"
#include "Mineral.h"
void Ch11_05_ex1()
{
#ifdef __cpp_lib_ranges_contains
const char* fmt = "{} ";
constexpr size_t epl_max {3};
// 创建测试向量
std::vector minerals { Mineral::get_vector_all() };
MT::print_ctr("\nminerals:\n", minerals, fmt, epl_max);
std::println("");
// 使用 std::ranges::contains
std::vector find_vals
{{"Agrellite", 5.5}, {"Kaolinite", 2.5}, {"Zircon", 7.5}};
for (const auto& find_val : find_vals)
{
std::print("find_val: {:12s} | ", find_val.Name());
if (std::ranges::contains(minerals, find_val))
std::println("found, hardness = {:.2f}", find_val.Hardness());
else
std::println("not found!");
}
#else
std::println("Ch11_05_ex1() requires __cpp_lib_ranges_contains (C++23)");
#endif
}
```

### 示例 Ch11_05 – `Ch11_05_ex1()`

`Ch11_05_ex1()` 中的范围 `for` 循环演示了 `std::ranges::contains()`（C++23）的使用。如果 `find_val` 存在于 `minerals` 中，则执行 `std::ranges::contains(minerals, find_val)` 返回 `true`；否则返回 `false`。在当前示例中，STL 算法 `std::ranges::contains()` 应用 `Mineral::operator==` 来执行其比较。回想一下，该运算符使用了 `Mineral` 的属性 `m_Hardness` 和 `m_Name`。由于某些矿物具有相同的硬度值，因此必须对这两个属性进行测试。

### 清单 11-5-2

示例函数 `Ch11_05_ex2()` 如清单 11-5-2 所示，重点展示了 `std::ranges::contains_subrange()`（C++23）的使用。此 STL 算法在一个范围中搜索匹配的子范围，如果该子范围存在，则返回 `true`。

```cpp
void Ch11_05_ex2()
{
#ifdef __cpp_lib_ranges_contains
const char* fmt = "{} ";
constexpr size_t epl_max {3};
// 创建测试向量
std::vector minerals { Mineral::get_vector_all() };
MT::print_ctr("\nminerals:\n", minerals, fmt, epl_max);
// 使用 std::ranges::contains_subrange - 示例 #1
std::vector subrange1
{{"Conichalcite", 4.5}, {"Lindgrenite", 4.5}, Mineral {"Apatite", 5.0}};
MT::print_ctr("\nsubrange1:\n", subrange1, fmt, epl_max);
bool bsr1 = std::ranges::contains_subrange(minerals, subrange1);
std::println("\nsubrange1 {:s} in vector minerals",
bsr1 ? "found" : "not found");
// 使用 std::ranges::contains_subrange - 示例 #2
std::vector subrange2
{{"Kaolinite", 2.5}, {"Lindgrenite", 4.5}, Mineral {"Apatite", 5.0}};
MT::print_ctr("\nsubrange2:\n", subrange2, fmt, epl_max);
bool bsr2 = std::ranges::contains_subrange(minerals, subrange2);
std::println("\nsubrange2 {:s} in vector minerals",
bsr2 ? "found" : "not found");
#else
std::println("Ch11_05_ex2() requires __cpp_lib_ranges_contains (C++23)");
#endif
}
```

### 示例 Ch11_05 – `Ch11_05_ex2()`

`std::ranges::contains_subrange()` 的使用非常明确。在清单 11-5-2 中，执行 `std::ranges::contains_subrange(minerals, subrange1)` 返回 `true`，因为 `subrange1` 存在于 `std::vector<Mineral> minerals` 中。然而，执行 `std::ranges::contains_subrange(minerals, subrange2)` 返回 `false`，因为指定的子范围在 `minerals` 中不存在。以下是示例 Ch11_05 的结果：

## 示例运行结果

```
----- Results for example Ch11_05 -----
----- Ch11_05_ex1() -----
minerals:
[Talc            1.000] [Dimorphite      1.500] [Todorokite      1.500]
[Gypsum          2.000] [Kinoite         2.500] [Galena          2.625]
[Chalcocite      2.750] [Calcite         3.000] [Hanksite        3.250]
[Roselite        3.500] [Aragonite       3.750] [Fluorite        4.000]
[Zincite         4.250] [Conichalcite    4.500] [Lindgrenite     4.500]
[Apatite         5.000] [Perovskite      5.250] [Agrellite       5.500]
[Anatase         5.750] [Orthoclase      6.000] [Chloritoid      6.500]
[Quartz          7.000] [Bowieite        7.000] [Zircon          7.500]
[Topaz           8.000] [Chrysoberyl     8.500] [Tongbaite       8.500]
[Corundum        9.000] [Moissanite      9.250] [Diamond        10.000]
find_val: Agrellite    | found, hardness = 5.50
find_val: Kaolinite    | not found!
find_val: Zircon       | found, hardness = 7.50
----- Ch11_05_ex2() -----
minerals:
[Talc            1.000] [Dimorphite      1.500] [Todorokite      1.500]
[Gypsum          2.000] [Kinoite         2.500] [Galena          2.625]
[Chalcocite      2.750] [Calcite         3.000] [Hanksite        3.250]
[Roselite        3.500] [Aragonite       3.750] [Fluorite        4.000]
[Zincite         4.250] [Conichalcite    4.500] [Lindgrenite     4.500]
[Apatite         5.000] [Perovskite      5.250] [Agrellite       5.500]
[Anatase         5.750] [Orthoclase      6.000] [Chloritoid      6.500]
[Quartz          7.000] [Bowieite        7.000] [Zircon          7.500]
[Topaz           8.000] [Chrysoberyl     8.500] [Tongbaite       8.500]
[Corundum        9.000] [Moissanite      9.250] [Diamond        10.000]
subrange1:
[Conichalcite    4.500] [Lindgrenite     4.500] [Apatite         5.000]
subrange1 found in vector minerals
subrange2:
[Kaolinite       2.500] [Lindgrenite     4.500] [Apatite         5.000]
subrange2 not found in vector minerals
```

### 更多查找算法

要判断一个容器或范围是否以特定元素序列开头或结尾，可以使用 `std::ranges::starts_with()` 或 `std::ranges::ends_with()`（均为 C++23 特性）。清单 11-6-1 展示了示例函数 `Ch11_06_ex1()` 的源代码，该函数重点演示了这些函数的用法。

```cpp
//-------------------------------------------------------------------------
// Ch11_06_ex.cpp
//-------------------------------------------------------------------------
#include <vector>
#include <string>
#include "Ch11_06.h"
#include "AminoAcid.h"
#include "MT.h"

void Ch11_06_ex1()
{
#ifdef __cpp_lib_ranges_starts_ends_with
    const char* fmt = "{:3s} ";
    std::size_t epl_max {20};
    constexpr std::size_t num_aa {80};
    // generate vector of random amino acids (code3)
    std::vector<std::string> vec1 {AminoAcid::get_vector_random_code3(num_aa, 100)};
    MT::print_ctr("\nvec1:\n", vec1, fmt, epl_max);
    // create test sequences of amino acids
    std::vector<std::string> seq1(vec1.begin(), vec1.begin() + 4);
    MT::print_ctr("\nseq1: ", seq1, fmt, epl_max);
    std::vector<std::string> seq2(vec1.end() - 4, vec1.end());
    MT::print_ctr("seq2: ", seq2, fmt, epl_max);
    // using std::ranges::starts_with
    bool bsw1 = std::ranges::starts_with(vec1, seq1);
    bool bsw2 = std::ranges::starts_with(vec1, seq2);
    std::println("\nvec1 starts with aminio acid sequence seq1: {:s}", bsw1);
    std::println("vec1 starts with aminio acid sequence seq2: {:s}", bsw2);
    // using std::ranges::ends_with
    bool bew1 = std::ranges::ends_with(vec1, seq1);
    bool bew2 = std::ranges::ends_with(vec1, seq2);
    std::println("\nvec1 ends with aminio acid sequence seq1: {:s}", bew1);
    std::println("vec1 ends with aminio acid sequence seq2: {:s}", bew2);
#else
    std::println("Ch11_06_ex1() requires __cpp_lib_ranges_starts_ends_with (C++23)");
#endif
}
```
清单 11-6-1  
示例 `Ch11_06` – `Ch11_06_ex1()`

在清单 11-6-1 的开头附近，`Ch11_06_ex1()` 利用 `AminoAcid::get_vector_random_code3()` 来初始化 `std::vector<string> vec1`。该向量包含 100 个以 code3 格式表示的随机氨基酸（关于 `AminoAcid` 类，请参见清单 10-1-3-1 和 10-1-3-2）。接下来是测试序列 `seq1` 和 `seq2` 的实例化。请注意，这两个序列都包含四个 code3 格式的氨基酸。

在随后的代码块中，如果 `vec1` 以 `seq1` 开头（即 `vec1` 的前四个元素与 `seq1` 的四个元素匹配），则执行 `std::ranges::starts_with(vec1, seq1)` 会返回 `true`；否则返回 `false`。类似地，如果 `vec1` 以 `seq2` 开头，则执行 `std::ranges::starts_with(vec1, seq2)` 会返回 `true`。

接下来是一个演示 `std::ranges::ends_with()` 用法的示例代码块。此函数检查范围的末尾是否存在匹配的子范围。以下是示例 `Ch11_06` 的结果：

```
----- Results for example Ch11_06 -----
----- Ch11_06_ex1() -----
vec1:
Leu Phe Gln His His Leu Thr Asn Ala Asp Asn Asp Phe Cys Thr Ile Asn Trp Lys Arg
Trp Met Cys Leu Asp Lys Asn Ala Cys Glu Val Val Thr Asn Asp Arg Thr Glu Gln Met
His Phe Tyr Met Thr Tyr Glu Gln Asp Lys Gly Asp Ala Leu Gln Met Ser Asn Ala Lys
Lys Ile Met Gly Asn His Gly His Ala His Trp Ala Val Ser Arg Lys Trp Gly Lys Leu
seq1: Leu Phe Gln His
seq2: Trp Gly Lys Leu
vec1 starts with aminio acid sequence seq1: true
vec1 starts with aminio acid sequence seq2: false
vec1 ends with aminio acid sequence seq1: false
vec1 ends with aminio acid sequence seq2: true
```

## 搜索算法

C++ STL 还包含在范围内搜索元素序列的算法。清单 11-7-1 展示了示例 `Ch11_07_ex1()` 的源代码。此函数演示了 `std::ranges::search()` 的用法，该函数在一个范围内搜索由第二个范围指定的序列首次出现的位置。

```
//-------------------------------------------------------------------------
// Ch11_07_ex.cpp
//-------------------------------------------------------------------------
#include 
#include 
#include 
#include "Ch11_07.h"
#include "HtmlColor.h"
#include "MT.h"
std::vector> get_sequences(size_t offset)
{
std::vector> sequences {};
for (size_t i = 0; ; ++i)
{
// create test sequence of three HtmlColor colors
size_t indx0 = i * offset;
size_t indx1 = i * offset + 1;
size_t indx2 = i * offset + 2;
if (i == 2)
++indx2;    // index for non-matching sequence
if (indx2 >= HtmlColor::num_colors())
break;
std::vector sequence {};
sequence.push_back(HtmlColor::get(indx0));
sequence.push_back(HtmlColor::get(indx1));
sequence.push_back(HtmlColor::get(indx2));
sequences.push_back(sequence);
}
return sequences;
}
void Ch11_07_ex1()
{
const char* fmt = "{} ";
constexpr size_t epl_max {2};
// initialize vector of HtmColors
std::vector colors = HtmlColor::get_vector();
MT::print_ctr("\ncolors:\n", colors, fmt, epl_max);
// generate HtmlColor color sequences
std::vector> sequences = get_sequences(30);
for (const auto& sequence : sequences)
{
MT::print_ctr("\ntest sequence:\n", sequence, fmt, epl_max);
// using std::ranges::search to find 'sequence' in 'colors'
// std::ranges::search() returns iterator subrange [iter_b, iter_e)
auto [iter_b, iter_e] = std::ranges::search(colors, sequence);
if (iter_b != iter_e)
{
// sequence found, calculate position
auto pos = std::distance(colors.begin(), iter_b);
std::println("found sequence at position {:d}", pos);
}
else
std::println("sequence not found");
}
}
清单 11-7-1
示例 Ch11_07 – Ch11_07_ex1()
```

清单 11-7-1 以名为 `get_sequences()` 的函数定义开始。此函数生成用于测试目的的 `HtmlColor`（参见清单 8-1-4-1）对象序列。请注意，`get_sequences()` 返回一个类型为 `std::vector<std::vector<HtmlColor>>` 的容器。

清单 11-7-1 中还展示了示例 `Ch11_07_ex1()`。在此函数的开头附近，执行语句 `std::vector<HtmlColor> colors = HtmlColor::get_vector()` 会创建一个名为 `colors` 的向量，其中包含所有 `HtmlColor` 的实例。随后的语句利用前面描述的 `get_sequences()` 生成一系列 `std::vector<HtmlColor>` 测试序列。

在 `Ch11_07_ex1()` 的基于范围的 `for` 循环的每次迭代中，执行语句 `[iter_b, iter_e] = std::ranges::search(colors, sequence)` 会在容器 `colors` 中搜索 `HtmlColor` 序列 `sequence`。函数 `std::ranges::search()` 返回一个迭代器子范围，该子范围指向 `sequence` 在 `colors` 中首次出现的位置（如果存在）。如果 `iter_b != iter_e` 为 `true`，则 `sequence` 存在于 `colors` 中，然后计算并打印该序列在 `colors` 中的位置。如果你觉得这里子范围的用法似曾相识，那是因为你在本章前面已经见过相同的基本技术（参见清单 11-4-4 以及关于 `std::ranges::find_last()` 的附带说明）。

源代码示例 `Ch11_07_ex2()` 如清单 11-7-2 所示，它演示了 `std::search()` 的用法。

void Ch11_07_ex2()
{
const char* fmt = "{} ";
constexpr size_t epl_max {2};
// 初始化 HtmlColor 向量
std::vector colors = HtmlColor::get_vector();
MT::print_ctr("\ncolors:\n", colors, fmt, epl_max);
// 生成 HtmlColor 序列
std::vector> sequences = get_sequences(31);
for (const auto& sequence : sequences)
{
MT::print_ctr("\ntest sequence:\n", sequence, fmt, epl_max);
// 创建序列搜索器
std::boyer_moore_searcher searcher(sequence.begin(), sequence.end(),
HtmlColor::hash_func_searcher);
// 使用 std::search 在向量 'colors' 中查找 'sequence'
auto iter = std::search(colors.begin(), colors.end(), searcher);
if (iter != colors.end())
{
auto pos = std::distance(colors.begin(), iter);
std::println("found sequence at position {:d}", pos);
}
else
std::println("sequence not found");
}
}
清单 11-7-2
示例 `Ch11_07` – `Ch11_07_ex2()`

`Ch11_07_ex2()` 的代码布局与 `Ch11_07_ex1()` 非常相似，但有几个显著差异。首先，注意 `Ch11_07_ex2()` 的 `for` 循环中 `std::boyer_moore_searcher searcher` 的声明。该语句指定了后续调用 `std::search()` 将在 `std::vector<HtmlColor> colors` 中查找的 `sequence`。它还指定了搜索算法的自定义哈希函数。对于类 `HtmlColor`，自定义哈希函数使用了 `HtmlColor` 的名称和 STL 对 `std::string` 的默认哈希函数：

```
static size_t hash_func_searcher(const HtmlColor& html_color)
{ return std::hash{} (html_color.m_Name); }
```

如第 8 章所述，定义一个既算法高效又统计稳健的自定义哈希函数并非易事。当前示例应用自定义哈希函数仅仅是为了演示 `std::boyer_moore_searcher` 的正确用法。稍后将对此进行更多说明。

`Ch11_07_ex2()` 的 `for` 循环中第二个值得注意的点是，执行 `iter = std::search(colors.begin(), colors.end(), searcher)` 返回的是单个迭代器，而不是一个子范围。如果 `iter != colors.end()` 为 `true`，则向量 `sequence` 存在于 `colors` 中。随后利用 STL 辅助函数 `std::distance()` 计算并打印向量 `sequence` 在 `colors` 中的位置。

除了 `Ch11_07_ex2()` 中使用的 `std::boyer_moore_searcher` 之外，STL 还定义了 `std::default_searcher` 和 `std::boyer_moore_horspool_searcher`。`std::default_searcher` 提供的功能对应于 STL 在 C++17 之前对 `std::search()` 的实现。`std::boyer_moore_searcher` 和 `std::boyer_moore_horspool_searcher` 搜索器实现了针对文本字符串优化的搜索算法。这就是 `HtmlColor::hash_function_searcher()` 使用 `std::hash<std::string>` 的原因。附录 B 包含一个参考文献列表，您可以查阅以获取有关这些算法的更多信息。

本节的最后一个示例 `Ch11_07_ex3()` 重点展示了 `std::ranges::mismatch()` 的用法。该 STL 算法比较两个范围，并返回标识两个范围内任何不匹配位置的迭代器。清单 11-7-3 显示了此示例的源代码。

```
void Ch11_07_ex3()
{
const char* fmt = "{:s} ";
constexpr size_t epl_max {8};
// 初始化 HtmlColor 名称向量
std::vector colors {};
size_t num_colors {HtmlColor::num_colors()};
for (size_t i = 0; i < num_colors; ++i)
colors.push_back(HtmlColor::get(i).Name());
for (size_t i = 0; i < num_colors; ++i)
{
size_t mmi {i};
std::vector colors1 {colors};
std::vector colors2 {colors};
if (i == 1)
colors1.insert(colors1.begin() + 2, HtmlColor::get(mmi).Name());
else if (i == 2)
colors2.insert(colors2.end() - 2, HtmlColor::get(mmi).Name());
else if (i == 3)
colors1.erase(colors1.begin() + 3);
else if (i == 4)
colors1.push_back(HtmlColor::get(mmi).Name());
else if (i == 5)
colors2.push_back(HtmlColor::get(mmi).Name());
// 显示测试向量
std::println("\nTest #{:d}", i);
MT::print_ctr("colors1a: ", colors1, fmt, epl_max);
MT::print_ctr("colors2a: ", colors2, fmt, epl_max);
// 使用 std::ranges::mismatch
auto [iter1, iter2] = std::ranges::mismatch(colors1, colors2);
if (iter1 == colors1.end() && iter2 == colors2.end())
std::println("no mistmatch found");
else
{
std::println("mismatch found");
if (iter1 != colors1.end())
std::println("*iter1 (colors1): {}", *iter1);
if (iter2  != colors2.end())
std::println("*iter2 (colors2): {}", *iter2);
}
}
}
清单 11-7-3
示例 `Ch11_07` – `Ch11_07_ex3()`
```

`Ch11_07_ex3()` 中的开头代码块初始化了 `std::vector<std::string> colors`，其中包含 `HtmlColor` 的名称。`Ch11_07_ex3()` 的 `for` 循环中的第一个代码块包含初始化两个名为 `colors1` 和 `colors2` 的 `HtmlColor` 测试向量的代码。各种 `if` 表达式确保 `colors1` 和 `colors2` 在稍后与 `std::ranges::mismatch()` 一起使用时，包含混合的测试用例。

在调用 `MT::print_ctr()` 之后，是表达式 `[iter1, iter2] = std::ranges::mismatch(colors1, colors2)`。执行此语句会比较 `colors1` 和 `colors2` 指定范围内的元素。如果 `(iter1 == colors1.end() && iter2 == colors2.end())` 为 `true`，则序列 `colors1` 和 `colors2` 相同；否则，序列不同。如果序列不同，`std::ranges::mismatch()` 返回的迭代器指向序列中不一致的元素。需要注意的是，提供给 `std::ranges::mismatch()` 的范围不必大小相同。另外，请注意，当发现不匹配时，返回的迭代器之一可能指向 `end()` 元素。这就是 `else` 表达式在后续调用 `std::println()` 解引用 `iter1` 和 `iter2` 之前对两者进行检查的原因。

# 示例 Ch11_07

示例`Ch11_07`的结果紧随本段之后。此输出已编辑以缩短其长度（`HtmlColor`名称的向量已被缩短）。要查看完整输出，只需编译并运行代码即可。

```
----- 示例 Ch11_07 的结果 -----
----- Ch11_07_ex1() -----
colors:
[AliceBlue            0xF0F8FF] [AntiqueWhite         0xFAEBD7]
[Aqua                 0x00FFFF] [AquaMarine           0x7FFFD4]
[Azure                0xF0FFFF] [Beige                0xF5F5DC]
...
test sequence:
[AliceBlue            0xF0F8FF] [AntiqueWhite         0xFAEBD7]
[Aqua                 0x00FFFF]
found sequence at position 0
test sequence:
[DarkOrchid           0x9932CC] [DarkRed              0x8B0000]
[DarkSalmon           0xE9967A]
found sequence at position 30
test sequence:
[LavenderBlush        0xFFF0F5] [LawnGreen            0x7CFC00]
[LightBlue            0xADD8E6]
sequence not found
test sequence:
[MidnightBlue         0x191970] [MintCream            0xF5FFFA]
[MistyRose            0xFFE4E1]
found sequence at position 90
test sequence:
[SeaGreen             0x2E8B57] [Seashell             0xFFF5EE]
[Sienna               0xA0522D]
found sequence at position 120
----- Ch11_07_ex2() -----
colors:
[AliceBlue            0xF0F8FF] [AntiqueWhite         0xFAEBD7]
[Aqua                 0x00FFFF] [AquaMarine           0x7FFFD4]
[Azure                0xF0FFFF] [Beige                0xF5F5DC]
...
test sequence:
[AliceBlue            0xF0F8FF] [AntiqueWhite         0xFAEBD7]
[Aqua                 0x00FFFF]
found sequence at position 0
test sequence:
[DarkRed              0x8B0000] [DarkSalmon           0xE9967A]
[DarkSeaGreen         0x8FBC8F]
found sequence at position 31
test sequence:
[LemonChiffon         0xFFFACD] [LightBlue            0xADD8E6]
[LightCyan            0xE0FFFF]
sequence not found
test sequence:
[Moccasin             0xFFE4B5] [NavajoWhite          0xFFDEAD]
[Navy                 0x000080]
found sequence at position 93
test sequence:
[SkyBlue              0x87CEEB] [SlateBlue            0x6A5ACD]
[SlateGray            0x708090]
found sequence at position 124
----- Ch11_07_ex3() -----
Test #0
colors1a: AliceBlue DarkGreen Gray LightYellow OrangeRed SlateBlue
colors2a: AliceBlue DarkGreen Gray LightYellow OrangeRed SlateBlue
no mistmatch found
Test #1
colors1a: AliceBlue DarkGreen Firebrick Gray LightYellow OrangeRed SlateBlue
colors2a: AliceBlue DarkGreen Gray LightYellow OrangeRed SlateBlue
mismatch found
*iter1 (colors1): Firebrick
*iter2 (colors2): Gray
Test #2
colors1a: AliceBlue DarkGreen Gray LightYellow OrangeRed SlateBlue
colors2a: AliceBlue DarkGreen Gray LightYellow Firebrick OrangeRed SlateBlue
mismatch found
*iter1 (colors1): OrangeRed
*iter2 (colors2): Firebrick
Test #3
colors1a: AliceBlue DarkGreen Gray OrangeRed SlateBlue
colors2a: AliceBlue DarkGreen Gray LightYellow OrangeRed SlateBlue
mismatch found
*iter1 (colors1): OrangeRed
*iter2 (colors2): LightYellow
Test #4
colors1a: AliceBlue DarkGreen Gray LightYellow OrangeRed SlateBlue Firebrick
colors2a: AliceBlue DarkGreen Gray LightYellow OrangeRed SlateBlue
mismatch found
*iter1 (colors1): Firebrick
Test #5
colors1a: AliceBlue DarkGreen Gray LightYellow OrangeRed SlateBlue
colors2a: AliceBlue DarkGreen Gray LightYellow OrangeRed SlateBlue Firebrick
mismatch found
*iter2 (colors2): Firebrick
```

## 累加与折叠算法

本章涉及的最后一类算法包括累加和折叠。清单 11-8-1 展示了`Ch11_08_ex1()`的源代码。这个示例函数演示了`std::accumulate()`的用法。

# C++ 折叠算法与 `std::accumulate` 详解

## 代码示例 1：`Ch11_08_ex1()`

```cpp
//-------------------------------------------------------------------------
// Ch11_08_ex.cpp
//-------------------------------------------------------------------------
#include 
#include 
#include 
#include 
#include 
#include "Ch11_08.h"
#include "MF.h"
#include "MT.h"
#include "RN.h"
void Ch11_08_ex1()
{
const char* fmt = "{:7.1f} ";
constexpr size_t epl_max {10};
// 创建随机值向量
constexpr size_t n {20};
constexpr int rng_min {1};
constexpr int rng_max {1000};
constexpr unsigned int rng_seed {5};
std::vector vec1 {RN::get_vector(n, rng_min, rng_max, rng_seed)};
MT::print_ctr("\nvec1:\n", vec1, fmt, epl_max);
// 使用 std::accumulate
double sum1 = std::accumulate(vec1.begin(), vec1.end(), 0.0);
double sum2 = std::accumulate(vec1.begin(), vec1.end(), 1'000'000'000.0);
std::println("\nsum1: {:7.1f}  sum2: {:7.1f}", sum1, sum2);
// 使用带二元运算符的 std::accumulate
auto acc_op = [](double x, double y) { return x - y; };
double acc1 = std::accumulate(vec1.begin(), vec1.end(), 0.0, acc_op);
std::println("\nacc1: {:7.1f}", acc1);
}
```
（清单 11-8-1）

`Ch11_08_ex1()` 的开头代码块利用 `RN::get_vector()` 将 `vec1` 初始化为包含 20 个 `double` 类型的随机值。在随后的代码块中，表达式 `sum1 = std::accumulate(vec1.begin(), vec1.end(), 0.0)` 对 `vec1.begin()`, `vec1.end()`) 范围内的元素进行求和。在执行此表达式期间，`std::accumulate()` 反复计算 `sum1 += *iter++`，其中 `iter` 表示指向 [`vec1.begin()`, `vec1.end()`) 范围内某个元素的迭代器。参数 `0.0` 是赋给 `sum1` 的初始值。下一条语句 `sum2 = std::accumulate(vec1.begin(), vec1.end(), 1'000'000'000.0)` 演示了使用不同初始值的 `std::accumulate()`。

`std::accumulate()` 的默认求和行为可以通过使用二元运算符进行修改，如下一个代码块所示。语句 `acc1 = std::accumulate(vec1.begin(), vec1.end(), 0.0, acc_op)` 本质上使用指定范围内的所有元素计算 `acc1 = acc_op(acc1, *iter++)`。与不带二元运算符的变体类似，`acc1` 在计算开始前被初始化为 `0.0`。

与大多数 C++20 之前的算法不同，STL 并未定义 `std::ranges::accumulate()`。相反，C++23 标准规定了一类新的折叠算法。这些算法比 `std::accumulate()` 更灵活，您很快就会看到。

## 代码示例 2：折叠算法演示

折叠算法将二元运算符应用于范围内的元素，其操作最好通过一段简短的 C++ 代码来解释：

```cpp
std::array x {1.0, 2.0, 3.0, 4.0, 5.0};
auto op = [ { return a + b; };
double l_init {0.0};
double l_fold = op(op(op(op(op(l_init, x[0]), x[1]), x[2]), x[3]), x[4]);
double r_init {1000.0};
double r_fold = op(x[0], op(x[1], op(x[2], op(x[3], op(x[4], r_init)))));
std::println("l_fold: {:.1f}  r_fold: {:.1f}", l_fold, r_fold);
```

在此代码片段中，`op()` 是一个对两个 `double` 进行运算的二元运算符。语句 `l_fold = op(op(op(op(op(l_init, x[0]), x[1]), x[2]), x[3]), x[4])` 是左折叠的一个示例。请注意，运算符 `op()` 从左到右依次应用于数组 `x` 的连续元素，从 `x[0]` 开始。同时，每次 `op()` 计算都会利用前一次 `op()` 的结果和数组 `x` 中的下一个元素。值 `l_init` 为左折叠操作提供了初始值。你之前看到的 `std::accumulate()` 算法执行的就是左折叠。

回到代码片段，语句 `r_fold = op(x[0], op(x[1], op(x[2], op(x[3], op(x[4], r_init)))))` 是右折叠的一个示例。请注意，右折叠以相反的顺序将 `op()` 应用于数组 `x` 的连续元素，从最后一个元素 `x[4]` 开始。只要定义了合适的二元运算符，折叠操作就可以应用于任何数据类型的范围。

（清单 11-8-2 展示了示例 `Ch11_08_ex2()` 的代码。此示例重点演示了几个 `std::ranges::fold_` 算法的使用。）

```
void Ch11_08_ex2()
{
#ifdef __cpp_lib_ranges_fold
const char* fmt = "{:7.1f} ";
constexpr size_t epl_max {10};
// 创建随机值向量
std::vector vec1 {10.0, 20.0, 30.0, 40.0, 50.0};
MT::print_ctr("\nvec1:\n", vec1, fmt, epl_max);
// 使用 std::ranges::fold_left, std::ranges::fold_right (结合性操作)
auto left1 = std::ranges::fold_left(vec1, 0.0, std::plus());
auto right1 = std::ranges::fold_right(vec1, 0.0, std::plus());
std::println("\nleft1: {:7.1f}  right1: {:7.1f}", left1, right1);
// 使用 std::ranges::fold_left, std::ranges::fold_right (非结合性操作)
auto left2 = std::ranges::fold_left(vec1, 0.0, std::minus());
auto right2 = std::ranges::fold_right(vec1, 0.0, std::minus());
std::println("\nleft2: {:7.1f}  right2: {:7.1f}", left2, right2);
// 使用 std::ranges::fold_left_first, std::ranges::fold_right_last (结合性)
// left3, right3 是 std::optional 类型
auto left3 = std::ranges::fold_left_first(vec1, std::plus());
auto right3 = std::ranges::fold_right_last(vec1, std::plus());
std::println("\nleft3: {:7.1f}  right3: {:7.1f}", left3.value(), right3.value());
// 使用 std::ranges::fold_left_first, std::ranges::fold_right_last (非结合性)
// left4, right4 是 std::optional 类型
auto left4 = std::ranges::fold_left_first(vec1, std::minus());
auto right4 = std::ranges::fold_right_last(vec1, std::minus());
std::println("\nleft4: {:7.1f}  right4: {:7.1f}", left4.value(), right4.value());
// 使用 std::ranges::fold_left_first, 空容器
std::vector vec2 {};
auto left5 = std::ranges::fold_left_first(vec2, std::plus());
if (left5)
std::println("\nleft5: {:7.1f}", left5.value());
else
std::println("\nleft5: 空容器");
#else
std::println("Ch11_08_ex2() 需要 __cpp_lib_ranges_fold (C++23)");
#endif
}
清单 11-8-2
示例 Ch11_08 – `Ch11_08_ex2()`
```

在初始化 `std::vector<double> vec1` 之后，执行语句 `left1 = std::ranges::fold_left(vec1, 0.0, std::plus<double>())` 会对 `vec1` 的元素求和。在此表达式中，函数对象 `std::plus<double>()` 使用两个 `double` 调用 `operator+`。正如在当前代码块中所使用的，`std::ranges::fold_left()` 执行的计算与 `std::accumulate(vec1.begin(), vec1.end(), 0.0)` 相同。下一条语句 `right1 = std::ranges::fold_right(vec1, 0.0, std::plus<double>())` 使用 `vec1` 的元素执行右折叠。如果你提前查看结果部分，会注意到 `left1` 和 `right1` 是相同的。这是因为 `std::plus<double>` 是一个结合性运算符。`Ch11_08_ex2()` 中的下一个代码块使用 `vec1` 和函数对象 `std::minus<double>()` 执行左折叠和右折叠操作。执行这些折叠操作会为 `left2` 和 `right2` 产生不同的值，因为 `std::minus<double>()` 执行的操作是非结合性的。

`Ch11_08_ex2()` 中的接下来两个代码块演示了 `std::ranges::fold_left_first()` 和 `std::ranges::fold_right_last()` 的使用。这些折叠函数的执行略有不同。首先，这两个函数都返回一个 `std::optional<T>` 类型的值。回想一下，`std::optional<T>` 是一个可能包含值的对象。稍后会详细介绍。另一个区别是 `std::ranges::fold_left_first()` 和 `std::ranges::fold_right_last()` 不需要初始值；它们直接使用指定范围内的第一个或最后一个元素。

`Ch11_08_ex2()` 中的最后一个代码块演示了在空容器上使用 `std::ranges::fold_left_first()`。这正是 `std::optional<T>` 返回值变得有用的地方。请注意，在使用 `left5.value()` 的 `std::println()` 语句之前，对 `left5` 进行了检查。这是因为如果 `std::optional<double> left5` 不包含值，执行 `left5.value()` 将会抛出 `std::bad_optional_access` 异常。

示例函数 `Ch11_08_ex3()` 如清单 11-8-3 所示，重点演示了使用 `std::string` 类型元素的左折叠和右折叠。在初始化 `std::vector<std::string> vec1` 之后，定义了一个名为 `fold_op_left()` 的二元运算符。该运算符使用 `std::string` 参数 `s1` 和 `s2` 执行连接操作。请注意，`MF::to_upper()` 应用于 `s2_temp`，它是参数 `s2` 的一个副本。之所以创建 `s2` 的副本，是因为 `MF::to_upper()` 执行原地大写转换，而 `s2` 是使用 `const` 限定符声明的。`Ch11_08_ex3()` 中的后续代码块定义了 `fold_op_right()`。这个二元运算符与 `fold_op_left()` 非常相似，不同之处在于它将 `MF::to_upper()` 应用于 `s1_temp` 而不是 `s2_temp`。两个二元运算符都包含一个 `std::println()` 语句，以便你可以在结果部分看到每个折叠连接步骤的输出。

清单 11-8-3
```cpp
void Ch11_08_ex3()
{
#ifdef __cpp_lib_ranges_fold
const char* fmt = "{:8s} ";
constexpr size_t epl_max {10};
// 创建测试向量
std::vector vec1
{"zero", "one", "two", "three", "four", "five", "six", "seven"};
MT::print_ctr("\nvec1: ", vec1, fmt, epl_max);
// 为左折叠和右折叠定义二元运算符
auto fold_op_left = [](const std::string& s1, const std::string& s2)
{
std::println("s1: {:35s} s2: {:35s}", s1, s2);
auto s2_temp {s2};
return s1 + " " + MF::to_upper(s2_temp);
};
auto fold_op_right = [](const std::string& s1, const std::string& s2)
{
std::println("s1: {:35s} s2: {:35s}", s1, s2);
auto s1_temp {s1};
return MF::to_upper(s1_temp) + " " + s2;
};
// 使用 std::ranges::fold_left_first
std::println("\n 执行 std::ranges::fold_left_first()");
auto left1 = std::ranges::fold_left_first(vec1, fold_op_left);
std::println("\nleft1:  {:s}", left1.value());
// 使用 std::ranges::fold_right_last
std::println("\n 执行 std::ranges::fold_right_last()");
auto right1 = std::ranges::fold_right_last(vec1, fold_op_right);
std::println("\nright1: {:s}", right1.value());
#else
std::println("Ch11_08_ex3() 需要 __cpp_lib_ranges_fold (C++23)");
#endif
}
```

## 示例 Ch11_08 – `Ch11_08_ex3()`

`Ch11_08_ex3()` 中的下一个代码块使用 `left1 = std::ranges::fold_left_first(vec1, fold_op_left)` 对 `vec1` 执行左折叠。如果你提前查看结果部分，请注意 `std::string s1` 包含之前折叠操作的累积结果，而 `s2` 包含下一个要拼接的字符串。在当前示例中，执行 `std::ranges::fold_left_first(vec1, fold_op_left)` 基本上是将 `vec1` 中的字符串追加到单个字符串中，并对除 `vec[0]` 之外的所有字符串应用 `MF::to_upper()`。`Ch11_08_ex3()` 的最后一个代码块使用 `right1 = std::ranges::fold_right_last(vec1, fold_op_right)` 执行右折叠。执行此表达式会将 `vec1` 中的字符串前置到单个字符串中，并对除 `vec[7]` 之外的所有字符串应用 `MF::to_upper()`。以下是示例 Ch11_08 的结果：

```
----- Results for example Ch11_08 -----
----- Ch11_08_ex1() -----
vec1:
222.0   56.0  871.0  832.0  207.0  364.0   919.0   980.0   489.0    90.0
612.0  397.0  766.0  355.0  519.0  487.0   297.0   991.0   188.0   809.0
sum1: 10451.0  sum2: 1000010451.0
acc1: -10451.0
----- Ch11_08_ex2() -----
vec1:
10.0    20.0    30.0    40.0    50.0
left1:   150.0  right1:   150.0
left2:  -150.0  right2:    30.0
left3:   150.0  right3:   150.0
left4:  -130.0  right4:    30.0
left5: empty container
----- Ch11_08_ex3() -----
vec1: zero     one      two      three    four     five     six      seven
executing std::ranges::fold_left_first()
s1: zero                                s2: one
s1: zero ONE                            s2: two
s1: zero ONE TWO                        s2: three
s1: zero ONE TWO THREE                  s2: four
s1: zero ONE TWO THREE FOUR             s2: five
s1: zero ONE TWO THREE FOUR FIVE        s2: six
s1: zero ONE TWO THREE FOUR FIVE SIX    s2: seven
left1:  zero ONE TWO THREE FOUR FIVE SIX SEVEN
executing std::ranges::fold_right_last()
s1: six                                 s2: seven
s1: five                                s2: SIX seven
s1: four                                s2: FIVE SIX seven
s1: three                               s2: FOUR FIVE SIX seven
s1: two                                 s2: THREE FOUR FIVE SIX seven
s1: one                                 s2: TWO THREE FOUR FIVE SIX seven
s1: zero                                s2: ONE TWO THREE FOUR FIVE SIX seven
right1: ZERO ONE TWO THREE FOUR FIVE SIX seven
```

## 总结

以下是本章的关键学习要点：

*   `for_each` 算法将一个函数对象应用于范围内每个解引用的迭代器。这些算法有时用作显式编码的范围 `for` 循环的替代方案。

*   变换算法将一个一元或二元函数对象应用于一个或两个输入范围。每个变换的结果随后保存到输出范围。

*   生成算法将连续用户指定函数调用的返回值分配给范围内的每个元素。

*   查找算法在范围内搜索与特定值匹配或满足谓词函数决策逻辑的元素。STL 还定义了查找算法，用于确定范围是否以另一个范围指定的序列开头或结尾。

*   `contains` 算法返回一个 `bool` 结果，表示范围内是否存在某个值。

*   搜索算法在范围内搜索由另一个范围指定的元素序列。STL 还预定义了多个搜索器，可用于加速使用容器或文本字符串范围的搜索性能。

*   折叠算法将二元运算符应用于范围内的连续元素。这些算法通常用于对范围执行“求和”操作。

脚注 1   2   3   4