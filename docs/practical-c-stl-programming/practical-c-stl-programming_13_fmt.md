# 13. 算法 – 第 4 部分

本章是主要关注 STL 算法的最后一章。本章涵盖的主题包括：

*   合并算法
*   洗牌和采样算法
*   旋转和移位算法
*   集合算法
*   排列算法

前面列表中提到的算法通常比你在本书中学到的大多数其他算法使用频率更低。尽管如此，当需要时，这些算法特别方便。

## 合并算法

合并算法用于合并两个已排序范围内的元素。某些容器类定义了合并同类容器类型元素的成员函数。例如，在第 4 章中，你学习了如何使用`std::list::merge()`（示例 Ch04_02）。在第 7 章中，你还学习了如何合并关联容器`std::set`（示例 Ch07_01）和`std::map`（示例 Ch07_02）。本节内容将讨论命名空间`std::ranges`中的合并算法。

清单 13-1-1 展示了`Ch13_01_ex1()`的源代码。该函数阐释了`std::ranges::merge()`的用法。`Ch13_01_ex2()`的开头代码块利用`RegPolygon::get_random_polygons()`（见清单 9-3-1-1）用随机`RegPolygon`对象初始化`std::vector<RegPolygon> polygons1`和`std::deque<RegPolygon> polygons2`。在下一个代码块中，`Ch13_01_ex1()`两次调用`std::ranges::sort()`来对`polygons1`和`polygons2`的元素进行排序。回顾一下，`std::ranges::sort()`的默认比较函数对象是`std::ranges::less()`。在调用`std::ranges::sort()`之后，`polygons1`和`polygons2`的元素按多边形面积升序排列。

```
//-------------------------------------------------------------------------
// Ch13_01_ex.cpp
//-------------------------------------------------------------------------
#include 
#include 
#include 
#include "Ch13_01.h"
#include "MT.h"
#include "RegPolygon.h"
namespace
{
// 随机生成 RegPolygon 的参数
constexpr unsigned int c_Seed1a {17};
constexpr unsigned int c_Seed2a {13};
constexpr unsigned int c_Seed1b {19};
constexpr unsigned int c_Seed2b {23};
constexpr size_t c_NumPolygons1 {10};
constexpr size_t c_NumPolygons2 {6};
}
void Ch13_01_ex1()
{
const char* fmt = "{} ";
constexpr size_t epl_max {1};
// 创建两个随机 RegPolygon 容器
std::vector polygons1 = RegPolygon::get_random_polygons(
c_NumPolygons1, c_Seed1a, c_Seed2a);
std::vector polygons_temp = RegPolygon::get_random_polygons(
c_NumPolygons2, c_Seed1b, c_Seed2b);
std::deque polygons2 {};
std::ranges::copy(polygons_temp, std::back_inserter(polygons2));
// 对多边形容器进行排序（使用 RegPolygon::operator polygons3 {};
std::ranges::merge(polygons1, polygons2, std::back_inserter(polygons3));
std::println("\npolygons3 (合并后)");
std::println("{:s}", RegPolygon::title_str());
MT::print_ctr("", polygons3, fmt, epl_max);
}
```

清单 13-1-1 示例 Ch13_01 – `Ch13_01_ex1()`

在其最后一个代码块中，`Ch13_01_ex1()`应用`std::ranges::merge(polygons1, polygons2, std::back_inserter(polygons3))`将`polygons1`和`polygons2`中的元素合并到`polygons3`中。这里需要注意几点。首先，`polygons1`和`polygons2`是不同的容器类型。STL 算法的兼容性通常由迭代器类型决定，而非特定的容器类。其次，执行`std::ranges::merge()`后，`polygons3`的元素按面积排序，而`polygons1`和`polygons2`保持不变。最后，`std::ranges::merge()`执行的是稳定合并。稳定合并会保留输出中等价元素的顺序，其中第一个范围内的等价元素排在第二个范围内的等价元素之前。

下一个源代码示例，如清单 13-1-2 所示，利用`std::ranges::inplace_merge()`执行原地合并操作。与上一个示例类似，`Ch13_01_ex2()`使用`RegPolygon::get_random_polygons()`初始化`polygons1`和`polygons2`。接下来是 lambda 表达式`cmp_op()`的定义，对于`RegPolygon`对象`rp1`和`rp2`，它返回`rp1.NumSides() > rp2.NumSides()`。函数`Ch13_01_ex2()`在随后的两次`std::ranges::sort()`调用中使用了 lambda 表达式`cmp_op()`。执行这些排序后，`polygons1`和`polygons2`中的元素都根据多边形边数按降序排列。

# 示例 Ch13_01 - 原地合并

```cpp
void Ch13_01_ex2()
{
const char* fmt = "{} ";
constexpr size_t epl_max {1};
// 创建两个随机 RegPolygon 向量
std::vector polygons1 = RegPolygon::get_random_polygons(
c_NumPolygons1, c_Seed1a * 2, c_Seed2a * 2);
std::vector polygons2 =  RegPolygon::get_random_polygons(
c_NumPolygons2, c_Seed2a * 2 , c_Seed2b * 2 );
// 比较运算符
auto cmp_op = [](const RegPolygon& rp1, const RegPolygon& rp2)
{ return rp1.NumSides() > rp2.NumSides(); };
// 使用 cmp_op 对多边形向量进行排序
std::ranges::sort(polygons1, cmp_op);
std::println("\npolygons1 (排序后)");
std::println("{:s}", RegPolygon::title_str());
MT::print_ctr("", polygons1, fmt, epl_max);
std::ranges::sort(polygons2, cmp_op);
std::println("\npolygons2 (排序后)");
std::println("{:s}", RegPolygon::title_str());
MT::print_ctr("", polygons2, fmt, epl_max);
// 将 polygons2 中的元素移动到 polygons1 的末尾
std::ranges::move(polygons2, std::back_inserter(polygons1));
std::println("\npolygons1 (移动后)");
std::println("{:s}", RegPolygon::title_str());
MT::print_ctr("", polygons1, fmt, epl_max);
// 使用 std::ranges::inplace_merge（使用 cmp_op）
auto iter_mid = std::ranges::next(polygons1.begin(), c_NumPolygons1);
std::ranges::inplace_merge(polygons1, iter_mid, cmp_op);
std::println("\npolygons1 (原地合并后)");
std::println("{:s}", RegPolygon::title_str());
MT::print_ctr("", polygons1, fmt, epl_max);
}
```

**清单 13-1-2**：示例 `Ch13_01` – `Ch13_01_ex2()`

要使用`std::ranges::inplace_merge()`执行原地合并，两个已排序范围内的元素必须位于同一个容器或范围内。为此，`Ch13_01_ex2()`采用`std::ranges::move(polygons2, std::back_inserter(polygons1))`将所有`RegPolygon`对象从`polygons2`移动到`polygons1`中。图 13-1 更详细地说明了这一操作。执行`std::ranges::move()`后，`polygons2`包含有效的`RegPolygon`对象，但根据 ISO C++ 标准，实际值未指定。

![img/620057_1_En_13_Fig1_HTML.jpg](img/620057_1_En_13_Fig1_HTML.jpg)

**图 13-1**：`std::ranges::move()` 和 `std::ranges::inplace_merge()` 的执行过程

`Ch13_01_ex2()`的最后一个代码块以`iter_mid = std::ranges::next(polygons1.begin(), c_NumPolygons1)`开头。该语句计算`iter_mid`，它指向`polygons1`中两个已排序范围之间的“中间”元素，如图 13-1 所示。执行`std::ranges::inplace_merge(polygons1, iter_mid, cmp_op)`会对`polygons1`的两个已排序范围进行原地合并。请注意，`std::ranges::inplace_merge()`应用了之前用于排序`polygons1`和`polygons2`的同一个`cmp_op()`。以下是示例 `Ch13_01` 的结果：

# 示例 Ch13_01 结果

## Ch13_01_ex1()
### polygons1 (排序后)
`边数     半径 1      边长      半径 2      周长      顶角        面积`
```
==========================================================================
[  26,     4.889 |     1.187,     4.925,    30.871,   166.154,    75.467]
[  14,     8.839 |     4.035,     9.066,    56.485,   154.286,   249.623]
[  25,    10.007 |     2.528,    10.087,    63.209,   165.600,   316.269]
[  11,    15.380 |     9.032,    16.029,    99.351,   147.273,   763.999]
[   4,    15.380 |    30.760,    21.750,   123.039,    90.000,   946.167]
[  27,    18.916 |     4.422,    19.044,   119.390,   166.667,  1129.175]
[   8,    19.085 |    15.811,    20.658,   126.486,   135.000,  1207.015]
[  25,    19.954 |     5.041,    20.112,   126.036,   165.600,  1257.429]
[   8,    21.556 |    17.858,    23.332,   142.861,   135.000,  1539.771]
[  17,    22.378 |     8.366,    22.766,   142.228,   158.824,  1591.399]
```

### polygons2 (排序后)
`边数     半径 1      边长      半径 2      周长      顶角        面积`
```
==========================================================================
[  23,     5.008 |     1.377,     5.055,    31.663,   164.348,    79.281]
[  15,     5.032 |     2.139,     5.145,    32.089,   156.000,    80.739]
[   9,    11.327 |     8.245,    12.054,    74.208,   140.000,   420.271]
[  14,    14.561 |     6.647,    14.935,    93.055,   154.286,   677.476]
[   5,    16.893 |    24.547,    20.881,   122.734,   108.000,  1036.665]
[  24,    19.651 |     5.174,    19.821,   124.182,   165.000,  1220.158]
```

### polygons3 (合并后)
`边数     半径 1      边长      半径 2      周长      顶角        面积`
```
==========================================================================
[  26,     4.889 |     1.187,     4.925,    30.871,   166.154,    75.467]
[  23,     5.008 |     1.377,     5.055,    31.663,   164.348,    79.281]
[  15,     5.032 |     2.139,     5.145,    32.089,   156.000,    80.739]
[  14,     8.839 |     4.035,     9.066,    56.485,   154.286,   249.623]
[  25,    10.007 |     2.528,    10.087,    63.209,   165.600,   316.269]
[   9,    11.327 |     8.245,    12.054,    74.208,   140.000,   420.271]
[  14,    14.561 |     6.647,    14.935,    93.055,   154.286,   677.476]
[  11,    15.380 |     9.032,    16.029,    99.351,   147.273,   763.999]
[   4,    15.380 |    30.760,    21.750,   123.039,    90.000,   946.167]
[   5,    16.893 |    24.547,    20.881,   122.734,   108.000,  1036.665]
[  27,    18.916 |     4.422,    19.044,   119.390,   166.667,  1129.175]
[   8,    19.085 |    15.811,    20.658,   126.486,   135.000,  1207.015]
[  24,    19.651 |     5.174,    19.821,   124.182,   165.000,  1220.158]
[  25,    19.954 |     5.041,    20.112,   126.036,   165.600,  1257.429]
[   8,    21.556 |    17.858,    23.332,   142.861,   135.000,  1539.771]
[  17,    22.378 |     8.366,    22.766,   142.228,   158.824,  1591.399]
```

## Ch13_01_ex2()
### polygons1 (排序后)
`边数     半径 1      边长      半径 2      周长      顶角        面积`
```
==========================================================================
[  24,    14.204 |     3.740,    14.326,    89.759,   165.000,   637.457]
[  20,    18.894 |     5.985,    19.130,   119.702,   162.000,  1130.839]
[  15,    20.464 |     8.699,    20.921,   130.491,   156.000,  1335.167]
[  14,     2.934 |     1.339,     3.009,    18.750,   154.286,    27.504]
[  14,     6.040 |     2.757,     6.195,    38.599,   154.286,   116.564]
[   8,     7.725 |     6.400,     8.362,    51.200,   135.000,   197.771]
[   5,     3.158 |     4.589,     3.904,    22.946,   108.000,    36.234]
[   5,     9.987 |    14.512,    12.344,    72.558,   108.000,   362.312]
[   4,    17.971 |    35.942,    25.415,   143.770,    90.000,  1291.860]
[   3,    15.518 |    53.757,    31.037,   161.271,    60.000,  1251.329]
```

### polygons2 (排序后)
`边数     半径 1      边长      半径 2      周长      顶角        面积`
```
==========================================================================
[  24,    24.747 |     6.516,    24.961,   156.386,   165.000,  1935.069]
[  22,    17.263 |     4.964,    17.441,   109.212,   163.636,   942.681]
[  18,    18.111 |     6.387,    18.390,   114.965,   160.000,  1041.061]
[  17,    22.975 |     8.589,    23.373,   146.021,   158.824,  1677.405]
[  11,     6.822 |     4.006,     7.110,    44.070,   147.273,   150.325]
[  11,     5.521 |     3.242,     5.754,    35.664,   147.273,    98.448]
```

### polygons1 (移动后)
`边数     半径 1      边长      半径 2      周长      顶角        面积`
```
==========================================================================
[  24,    14.204 |     3.740,    14.326,    89.759,   165.000,   637.457]
[  20,    18.894 |     5.985,    19.130,   119.702,   162.000,  1130.839]
[  15,    20.464 |     8.699,    20.921,   130.491,   156.000,  1335.167]
[  14,     2.934 |     1.339,     3.009,    18.750,   154.286,    27.504]
[  14,     6.040 |     2.757,     6.195,    38.599,   154.286,   116.564]
[   8,     7.725 |     6.400,     8.362,    51.200,   135.000,   197.771]
[   5,     3.158 |     4.589,     3.904,    22.946,   108.000,    36.234]
[   5,     9.987 |    14.512,    12.344,    72.558,   108.000,   362.312]
[   4,    17.971 |    35.942,    25.415,   143.770,    90.000,  1291.860]
[   3,    15.518 |    53.757,    31.037,   161.271,    60.000,  1251.329]
[  24,    24.747 |     6.516,    24.961,   156.386,   165.000,  1935.069]
[  22,    17.263 |     4.964,    17.441,   109.212,   163.636,   942.681]
[  18,    18.111 |     6.387,    18.390,   114.965,   160.000,  1041.061]
[  17,    22.975 |     8.589,    23.373,   146.021,   158.824,  1677.405]
[  11,     6.822 |     4.006,     7.110,    44.070,   147.273,   150.325]
[  11,     5.521 |     3.242,     5.754,    35.664,   147.273,    98.448]
```

### polygons1 (原地合并后)
`边数     半径 1      边长      半径 2      周长      顶角        面积`
```
==========================================================================
[  24,    14.204 |     3.740,    14.326,    89.759,   165.000,   637.457]
[  24,    24.747 |     6.516,    24.961,   156.386,   165.000,  1935.069]
[  22,    17.263 |     4.964,    17.441,   109.212,   163.636,   942.681]
[  20,    18.894 |     5.985,    19.130,   119.702,   162.000,  1130.839]
[  18,    18.111 |     6.387,    18.390,   114.965,   160.000,  1041.061]
[  17,    22.975 |     8.589,    23.373,   146.021,   158.824,  1677.405]
[  15,    20.464 |     8.699,    20.921,   130.491,   156.000,  1335.167]
[  14,     2.934 |     1.339,     3.009,    18.750,   154.286,    27.504]
[  14,     6.040 |     2.757,     6.195,    38.599,   154.286,   116.564]
[  11,     6.822 |     4.006,     7.110,    44.070,   147.273,   150.325]
[  11,     5.521 |     3.242,     5.754,    35.664,   147.273,    98.448]
[   8,     7.725 |     6.400,     8.362,    51.200,   135.000,   197.771]
[   5,     3.158 |     4.589,     3.904,    22.946,   108.000,    36.234]
[   5,     9.987 |    14.512,    12.344,    72.558,   108.000,   362.312]
[   4,    17.971 |    35.942,    25.415,   143.770,    90.000,  1291.860]
[   3,    15.518 |    53.757,    31.037,   161.271,    60.000,  1251.329]
```

## 洗牌与采样算法

洗牌算法会随机重新排列范围内的元素，使得每种可能的排列具有相同的出现概率。采样算法则从范围内无放回地选取*N*个元素。这两种算法对于纸牌游戏应用或数据集生成器都非常实用。

清单 13-2-1 展示了示例`Ch13_02_ex1()`的源代码。该示例重点演示了`std::ranges::shuffle()`的使用。在`Ch13_02_ex1()`的开头附近，执行语句`std::vector<std::string> vec1 = AminoAcid::get_vector_all_code3()`创建了一个包含所有20种标准氨基酸三字母代码的向量（`AminoAcid`类参见清单10-1-3-1和10-1-3-2）。在随后的代码块中，语句`std::mt19937 rng {rng_seed}`准备了一个随机数生成器，供`std::ranges::shuffle()`使用。第18章将更详细地讨论STL随机数生成器的细节。

```
//-------------------------------------------------------------------------
// Ch13_02_ex.cpp
//-------------------------------------------------------------------------
#include 
#include 
#include 
#include 
#include 
#include "Ch13_02.h"
#include "AminoAcid.h"
#include "MT.h"
void Ch13_02_ex1()
{
    const char* fmt = "{:3s} ";
    constexpr size_t epl_max {20};
    // 创建随机氨基酸代码向量
    std::vector<std::string> vec1 = AminoAcid::get_vector_all_code3();
    MT::print_ctr("\nvec1 (初始值):\n", vec1, fmt, epl_max);
    // 为 std::ranges::shuffle 准备的随机数生成器
    unsigned int rng_seed {42};
    std::mt19937 rng {rng_seed};
    // 使用 std::ranges::shuffle
    std::ranges::shuffle(vec1, rng);
    MT::print_ctr("\nvec1 (第一次洗牌后):\n", vec1, fmt, epl_max);
    std::ranges::shuffle(vec1, rng);
    MT::print_ctr("\nvec1 (第二次洗牌后):\n", vec1, fmt, epl_max);
}
```

清单 13-2-1 示例`Ch13_02` – `Ch13_02_ex1()`

在创建随机数生成器`rng`之后的代码块中，`Ch13_02_ex2()`对`std::ranges::shuffle(vec1, rng)`进行了两次调用。每次调用都会随机重新排列`vec1`中的元素。如果提前查看结果部分，你会注意到每次调用`std::ranges::shuffle()`后，`vec1`的元素都会被重新排列。

清单13-2-2中所示的示例函数`Ch13_02_ex2()`演示了`std::ranges::sample()`的用法。该算法的执行会从范围内无放回地随机选取*N*个元素。与上一个示例类似，`Ch13_02_ex2()`初始化了一个包含氨基酸三字母代码的`std::vector<std::string>`，并实例化了随机数生成器`std::mt19937 rng {rng_seed}`。

```
void Ch13_02_ex2()
{
    const char* fmt = "{:3s} ";
    constexpr size_t epl_max {20};
    // 创建随机氨基酸代码向量
    std::vector<std::string> vec1 = AminoAcid::get_vector_all_code3();
    MT::print_ctr("\nvec1 (初始值):\n", vec1, fmt, epl_max);
    // 为 std::ranges::sample 准备的随机数生成器
    unsigned int rng_seed {111};
    std::mt19937 rng {rng_seed};
    // 使用 std::ranges::sample (无放回采样)
    std::array<size_t, 3> sample_sizes {5, 10, 15};
    for (size_t i = 0; i < sample_sizes.size(); ++i)
    {
        std::vector<std::string> sample(sample_sizes[i]);
        std::ranges::sample(vec1, sample.begin(), sample_sizes[i], rng);
        std::string s = std::format("\nsample #{:d}:\n", i);
        MT::print_ctr(s.c_str(), sample, fmt, epl_max);
    }
}
```

清单 13-2-2 示例`Ch13_02` – `Ch13_02_ex2()`

清单13-2-2中的下一个代码块展示了`std::ranges::sample()`的用法。`for`循环中的第一条语句`std::vector<std::string> sample(sample_sizes[i])`为当前迭代实例化了一个输出向量。随后调用`std::ranges::sample(vec1, sample.begin(), sample_sizes[i], rng)`，从`vec1`中随机选取`sample_sizes[i]`个元素，并将这些值保存到`sample`中。在执行`std::ranges::sample()`期间，[`vec1.begin()`, `vec1.end()`)范围内的每个元素被选中的概率均等。如前所述，`std::ranges::sample()`进行无放回选择，这意味着输出向量`sample`中不会有重复元素。

`Ch13_02_ex2()`中的`for`循环也可以使用`std::ranges::sample()`的双迭代器重载（例如`std::ranges::sample(vec1.begin(), vec1.end(), sample.begin(), sample_sizes[i], rng)`）。如果输入范围支持前向迭代器，执行此重载可保证稳定的采样（即输出范围内元素的相对顺序与输入范围一致）。还需要指出的是，如果输出迭代器与输入范围重叠，`std::ranges::sample()`的行为是未定义的。以下是示例`Ch13_02`的结果：

```
----- 示例 Ch13_02 的结果 -----
----- Ch13_02_ex1() -----
vec1 (初始值):
Ala Arg Asn Asp Cys Gln Glu Gly His Ile Leu Lys Met Phe Pro Ser Thr Trp Tyr Val
vec1 (第一次洗牌后):
Ile Ala Met Thr Gly His Phe Val Tyr Pro Lys Trp Leu Arg Gln Cys Glu Asn Asp Ser
vec1 (第二次洗牌后):
Thr Leu Tyr Lys Asp Val Gly Trp Ile Cys Gln His Arg Glu Phe Pro Ser Met Ala Asn
----- Ch13_02_ex2() -----
vec1 (初始值):
Ala Arg Asn Asp Cys Gln Glu Gly His Ile Leu Lys Met Phe Pro Ser Thr Trp Tyr Val
样本 #0:
Ala Glu Met Thr Trp
样本 #1:
Asp Cys Gln Glu Gly Ile Leu Phe Pro Thr
样本 #2:
Ala Arg Asn Asp Cys Gln Glu Gly Ile Leu Lys Met Phe Ser Val
```

## 旋转与移位算法

旋转算法会将范围内的元素向左旋转。旋转算法常被用来实现其他算法，例如排序。移位算法会将范围内的元素向开头或末尾方向移动。前者是左移，后者是右移。图13-2更详细地说明了这些操作。

![旋转与移位操作示例](img/620057_1_En_13_Fig2_HTML.jpg)

图 13-2 旋转与移位操作示例

代码清单13-3-1展示了示例`Ch13_03_ex1()`的源代码。该示例演示了`std::ranges::rotate()`的用法。

## 示例 Ch13_03 – `Ch13_03_ex1()`

```
//-------------------------------------------------------------------------
// Ch13_03_ex.cpp
//-------------------------------------------------------------------------
#include 
#include 
#include 
#include 
#include 
#include 
#include "Ch13_03.h"
#include "MT.h"
static std::initializer_list s_StringVals {"zero", "one", "two",
"three", "four", "five", "six", "seven", "eight", "nine", "ten"};
void Ch13_03_ex1()
{
const char* fmt = "{:6s} ";
constexpr size_t epl_max {12};
// 创建字符串测试向量
std::vector vec1 {s_StringVals};
MT::print_ctr("vec1 (初始值)\n", vec1, fmt, epl_max);
// 使用 std::ranges::rotate (向左旋转)
std::ranges::rotate(vec1, vec1.begin() + 2);
MT::print_ctr("\nvec1 (std::ranges::rotate 之后)\n", vec1, fmt, epl_max);
// 使用 std::ranges::rotate_copy (制作副本)
std::vector vec2 {};
std::ranges::rotate_copy(vec1, vec1.begin() + 3, std::back_inserter(vec2));
MT::print_ctr("\nvec1 (std::ranges::rotate_copy 之后)\n", vec1, fmt, epl_max);
MT::print_ctr("\nvec2 (std::ranges::rotate_copy 之后)\n", vec2, fmt, epl_max);
}
代码清单 13-3-1
示例 Ch13_03 – Ch13_03_ex1()
```

在初始化 `std::vector<std::string> vec1` 之后，是语句 `std::ranges::rotate(vec1, vec1.begin() + 2)`。执行此算法会将 `vec1` 的元素向左（或向开头）旋转两个元素位置。换句话说，`vec1.begin() + 2` 成为 `vec1` 新的首元素。以下是输出的一部分，展示了 `vec1` 旋转前后的元素：

```
vec1 (初始值)
zero   one    two    three  four   five   six    seven  eight  nine   ten
vec1 (std::ranges::rotate 之后)
two    three  four   five   six    seven  eight  nine   ten    zero   one
```

在下一个代码块中，执行 `std::ranges::rotate_copy(vec1, vec1.begin() + 3, std::back_inserter(vec2))` 会将 `vec1` 向左旋转三个元素后的副本存储到 `vec2` 中。在此次 `std::ranges::rotate_copy()` 执行期间，范围 `vec1` 不会被修改。

## 模板函数 `rotate_left()` 和 `rotate_right()`

代码清单 13-3-2 展示了示例 `Ch13_03_ex2()` 的源代码。该清单以名为 `rotate_left()` 的模板函数定义开始，该函数将 `ctr` 向左旋转 `n` 个元素位置。这里使用了旋转元素计数，因为它通常比迭代器位置更容易表达。请注意，`rotate_left()` 利用 `middle = std::ranges::next(ctr.begin(), n)` 来计算 `std::ranges::rotate()` 所需的正确“中间”迭代器。执行 `std::ranges::rotate()` 会返回一对迭代器。第一个迭代器指向 `ctr()` 中原来的首元素在其新位置（前面以粗体显示）*在*旋转之后；第二个迭代器与 `ctr.end()` 匹配。

```
auto rotate_left(auto& ctr, size_t n)
{
// 将 ctr 向左旋转 n 个元素
if (n > ctr.size())
throw std::runtime_error("rotate_left - 无效的 'n'");
// std::ranges::rotate() 返回迭代器
// { ctr.begin() + (ctr.end() - middle), ctr.end() }
auto middle = std::ranges::next(ctr.begin(), n);
return std::ranges::rotate(ctr, middle);
}
auto rotate_right(auto& ctr, size_t n)
{
// 将 ctr 向右旋转 n 个元素
if (n > ctr.size())
throw std::runtime_error("rotate_right - 无效的 'n'");
auto middle = std::ranges::next(ctr.begin(), ctr.size() - n);
return std::ranges::rotate(ctr, middle);
}
void Ch13_03_ex2()
{
const char* fmt = "{:6s} ";
constexpr size_t epl_max {12};
// 打印 rotate_left() 和 rotate_right() 返回的范围内的元素
auto print_rotate_result = [](const char* msg, auto rng)
{
std::print("{}", msg);
for (auto iter = rng.begin(); iter != rng.end(); ++iter)
std::print("{:6s} ", *iter);
std::println("");
};
// 使用 rotate_left (list)
std::list list1 {s_StringVals};
MT::print_ctr("list1 (初始值):\n", list1, fmt, epl_max);
auto result_l = rotate_left(list1, 4);
MT::print_ctr("\nlist1 (rotate_left, n = 4 之后):\n", list1, fmt, epl_max);
print_rotate_result("\nresult_l:\n", result_l);
// 使用 rotate_right (deque)
std::deque deq1 {s_StringVals};
MT::print_ctr("\ndeq1 (初始值):\n", deq1, fmt, epl_max);
auto result_r = rotate_right(deq1, 4);
MT::print_ctr("\ndeq1 (rotate_right, n = 4 之后):\n", deq1, fmt, epl_max);
print_rotate_result("\nresult_r:\n", result_r);
}
代码清单 13-3-2
示例 Ch13_03 – Ch13_03_ex2()
```

代码清单 13-3-2 中的下一项是模板函数 `rotate_right()`，它将 `ctr` 的元素向右（或向末尾）旋转 `n` 个元素位置。为了计算 `std::ranges::rotate()` 的正确迭代器位置，`rotate_right()` 计算 `middle = std::ranges::next(ctr.begin(), ctr.size() - n)`。如果源范围无效，或者指定的中间迭代器不在源范围内，则 `std::ranges::rotate()` 的行为是未定义的。这就是为什么如果参数 `n` 大于容器元素数量，`rotate_left()` 和 `rotate_right()` 都会抛出异常的原因。

代码清单 13-3-2 还展示了示例函数 `Ch13_03_ex2()` 的源代码。该函数使用类型为 `std::list<std::string>` 和 `std::deque<std::string>` 的容器来练习 `rotate_left()` 和 `rotate_right()`。在 `Ch13_03_ex2()` 中，lambda 表达式 `print_rotate_result()` 打印从 `rotate_left()` 和 `rotate_right()` 返回的范围内的元素，该范围是 `std::ranges::rotate()` 返回的结果。

示例函数 `Ch13_03_ex3()` 如代码清单 13-3-3 所示，演示了 `std::ranges::shift_left()` 和 `std::ranges::shift_right()`（均为 C++23）的用法。

```
void Ch13_03_ex3()
{
#if __cpp_lib_shift >= 202202L
const char* fmt = "{:6s} ";
constexpr size_t epl_max {12};
// 空字符串的转换操作
auto tr_op = [](std::string& s) { return (s == "") ? "-----" : s; };
// 使用 std::ranges::shift_left (移动字符串)
std::vector vec1 {s_StringVals};
MT::print_ctr("vec1 (初始值):\n", vec1, fmt, epl_max);
std::ranges::shift_left(vec1, 3);
std::ranges::transform(vec1, vec1.begin(), tr_op);
MT::print_ctr("\nvec1 (shift_left, 3 之后):\n", vec1, fmt, epl_max);
// 使用 std::ranges::shift_right (移动字符串)
std::vector vec2 {s_StringVals};
MT::print_ctr("\nvec2 (初始值):\n", vec2, fmt, epl_max);
std::ranges::shift_right(vec2, 3);
std::ranges::transform(vec2, vec2.begin(), tr_op);
MT::print_ctr("\nvec2 (shift_right, 3 之后):\n", vec2, fmt, epl_max);
#else
std::println("Ch13_03_ex3() 需要 __cpp_lib_shift >= 202202L (C++23)");
#endif
}
代码清单 13-3-3
示例 Ch13_03 – Ch13_03_ex3()
```

旋转操作与移位操作的一个显著区别在于，前者执行后会保留范围内所有原始元素，而后者则不会。在函数 `Ch13_03_ex3()` 中，执行 `std::ranges::shift_left(vec1, 3)` 会将 `vec1` 的元素向左（前端）移动三个位置。在其执行过程中，`std::ranges_shift_left()` 会执行移动操作来实现实际的元素移位。回顾一下，对象的移动会使原始源对象处于有效但未指定的状态。示例函数 `Ch13_03_ex3()` 还演示了 `std::ranges::shift_right(vec2, 3)` 的用法。该算法的执行与其左移版本类似，区别在于 `vec2` 的元素会向右（后端）移动三个位置。

请注意，在清单 13-3-1 中，每次移位操作之后，`Ch13_03_ex3()` 都会利用 `std::ranges::transform()` 将 `vec1` 和 `vec2` 中的空字符串转换为 `"-----"` 以便显示。这些空字符串出现在容器中那些字符串被向左或向右移走的位置。再次强调，务必牢记，虽然将移走的字符串设置为空是一种合理的操作，但这种副作用并非 ISO C++ 标准所保证的。以下是示例 Ch13_03 的结果：

```
----- Results for example Ch13_03 -----
----- Ch13_03_ex1() -----
vec1 (initial values)
zero   one    two    three  four   five   six    seven  eight  nine   ten
vec1 (after std::ranges::rotate)
two    three  four   five   six    seven  eight  nine   ten    zero   one
vec1 (after std::ranges::rotate_copy)
two    three  four   five   six    seven  eight  nine   ten    zero   one
vec2 (after std::ranges::rotate_copy)
five   six    seven  eight  nine   ten    zero   one    two    three  four
----- Ch13_03_ex2() -----
list1 (initial values):
zero   one    two    three  four   five   six    seven  eight  nine   ten
list1 (after rotate_left, n = 4):
four   five   six    seven  eight  nine   ten    zero   one    two    three
result_l:
zero   one    two    three
deq1 (initial values):
zero   one    two    three  four   five   six    seven  eight  nine   ten
deq1 (after rotate_right, n = 4):
seven  eight  nine   ten    zero   one    two    three  four   five   six
result_r:
zero   one    two    three  four   five   six
```

## 集合算法

STL 包含若干执行常见集合操作的算法，包括交集、并集、差集和对称差集。这些算法作用于已排序的范围。与数学集合不同，如果容器支持重复元素，STL 集合算法也支持重复元素。清单 13-4-1 展示了示例函数 `Ch13_04_ex1()` 的源代码，该函数演示了 `std::ranges::intersection()`、`std::ranges::union()`、`std::ranges::difference()` 和 `std::ranges::symmetric_difference()` 的用法。

```
清单 13-4-1 示例 Ch13_04 – `Ch13_04_ex1()`

```cpp
//-------------------------------------------------------------------------
// Ch13_04_ex.cpp
//-------------------------------------------------------------------------
#include <iostream>
#include <ranges>
#include <vector>
#include "Ch13_04.h"
#include "HtmlColor.h"
#include "MT.h"

void Ch13_04_ex1()
{
    const char* fmt = "{} ";
    constexpr size_t epl_max {2};

    // create test vectors of HtmlColors
    std::vector<int> indices1
        {0, 1, 1, 3, 4, 7, 7, 7, 8, 8, 9, 10, 11, 12, 12, 13, 14 };
    std::vector<HtmlColor> colors1 = HtmlColor::get_vector(indices1);
    std::ranges::sort(colors1);
    MT::print_ctr("\ncolors1:\n", colors1, fmt, epl_max);

    std::vector<int> indices2
        {1, 1, 1, 4, 5, 6, 8, 9, 10, 10, 11, 12, 13, 16, 16} ;
    std::vector<HtmlColor> colors2 = HtmlColor::get_vector(indices2);
    std::ranges::sort(colors2);
    MT::print_ctr("\ncolors2:\n", colors2, fmt, epl_max);

    // using std::ranges::set_intersection
    std::vector<HtmlColor> colors3 {};
    std::ranges::set_intersection(colors1, colors2, std::back_inserter(colors3));
    MT::print_ctr("\ncolors3 (intersection):\n", colors3, fmt, epl_max);

    // using std::ranges::set_union
    std::vector<HtmlColor> colors4 {};
    std::ranges::set_union(colors1, colors2, std::back_inserter(colors4));
    MT::print_ctr("\ncolors4 (union):\n", colors4, fmt, epl_max);

    // using std::ranges::set_difference
    std::vector<HtmlColor> colors5 {};
    std::ranges::set_difference(colors1, colors2, std::back_inserter(colors5));
    MT::print_ctr("\ncolors5 (difference):\n", colors5, fmt, epl_max);

    // using std::ranges::symmetric_difference
    std::vector<HtmlColor> colors6 {};
    std::ranges::set_symmetric_difference(colors1, colors2,
        std::back_inserter(colors6));
    MT::print_ctr("\ncolors6 (symmetric_difference):\n", colors6, fmt, epl_max);
}
```

在清单 13-4-1 中，`Ch13_04_ex1()` 的开头代码块初始化了两个名为 `colors1` 和 `colors2` 的 `std::vector<HtmlColor>` 容器（关于 `HtmlColor` 类，请参见清单 8-1-4-1）。请注意，这里使用了 `std::ranges::sort()` 对两个容器进行排序。接下来的代码块使用 `std::ranges::set_intersection(colors1, colors2, std::back_inserter(colors3))` 来计算 `colors1` 和 `colors2` 的交集。交集的结果是一个已排序的范围，其中包含同时存在于 `colors1` 和 `colors2` 中的元素；这些元素被保存在 `colors3` 中。请注意，如果 `colors1` 和 `colors2` 中分别存在 `m` 个和 `n` 个等价元素，则按顺序将 `colors1` 中的前 `min(m, n)` 个元素复制到 `colors3`。

在随后的代码块中，`Ch13_04_ex1()` 利用 `std::ranges::set_union(colors1, colors2, std::back_inserter(colors4))` 来计算 `colors1` 和 `colors2` 的并集。执行此函数会将一个已排序的范围（包含存在于 `colors1` 或 `colors2` 中的元素）保存到 `colors4`。如果 `colors1` 和 `colors2` 中分别存在 `m` 个和 `n` 个等价元素，则按顺序将 `colors1` 中的所有元素复制到 `colors4`，然后按顺序将 `colors2` 中的最后 `max(n - m, 0)` 个元素复制到 `colors4`。

执行算法 `std::ranges::set_difference(colors1, colors2, std::back_inserter(colors5))` 会将 `colors1` 中不存在于 `colors2` 中的元素复制到 `colors5`。`colors5` 中的元素是已排序的。如果 `colors1` 和 `colors2` 中分别存在 `m` 个和 `n` 个等价元素，则按顺序将 `colors1` 中的最后 `max(m - n, 0)` 个元素复制到 `colors5`。

最后一个集合操作 `std::ranges::set_symmetric_difference(colors1, colors2, std::back_inserter(colors6))` 将 `colors1` 中不存在于 `colors2` 的元素复制到 `colors6`；同时，它也将 `colors2` 中不存在于 `colors1` 的元素复制到 `colors6`。`colors6` 中的元素是已排序的。如果 `colors1` 和 `colors2` 中存在 `m` 和 `n` 个等价元素，则按如下方式将 `abs(m - n)` 个元素复制到 `colors6`：如果 `m > n` 为 `true`，则按顺序从 `colors1` 复制最后的 `m - n` 个元素；如果 `m < n` 为 `true`，则从 `colors2` 复制最后的 `n - m` 个元素。以下是示例 Ch13_04 的结果：
```

# Ch13_04 示例输出

## colors1
```
[AliceBlue            0xF0F8FF] [AntiqueWhite         0xFAEBD7]
[AntiqueWhite         0xFAEBD7] [AquaMarine           0x7FFFD4]
[Azure                0xF0FFFF] [Black                0x000000]
[Black                0x000000] [Black                0x000000]
[BlanchedAlmond       0xFFEBCD] [BlanchedAlmond       0xFFEBCD]
[Blue                 0x0000FF] [BlueViolet           0x8A2BE2]
[Brown                0xA52A2A] [Burlywood            0xDEB887]
[Burlywood            0xDEB887] [CadetBlue            0x5F9EA0]
[Chartreuse           0x7FFF00]
```

## colors2
```
[AntiqueWhite         0xFAEBD7] [AntiqueWhite         0xFAEBD7]
[AntiqueWhite         0xFAEBD7] [Azure                0xF0FFFF]
[Beige                0xF5F5DC] [Bisque               0xFFE4C4]
[BlanchedAlmond       0xFFEBCD] [Blue                 0x0000FF]
[BlueViolet           0x8A2BE2] [BlueViolet           0x8A2BE2]
[Brown                0xA52A2A] [Burlywood            0xDEB887]
[CadetBlue            0x5F9EA0] [Coral                0xFF7F50]
[Coral                0xFF7F50]
```

## colors3 (交集)
```
[AntiqueWhite         0xFAEBD7] [AntiqueWhite         0xFAEBD7]
[Azure                0xF0FFFF] [BlanchedAlmond       0xFFEBCD]
[Blue                 0x0000FF] [BlueViolet           0x8A2BE2]
[Brown                0xA52A2A] [Burlywood            0xDEB887]
[CadetBlue            0x5F9EA0]
```

## colors4 (并集)
```
[AliceBlue            0xF0F8FF] [AntiqueWhite         0xFAEBD7]
[AntiqueWhite         0xFAEBD7] [AntiqueWhite         0xFAEBD7]
[AquaMarine           0x7FFFD4] [Azure                0xF0FFFF]
[Beige                0xF5F5DC] [Bisque               0xFFE4C4]
[Black                0x000000] [Black                0x000000]
[Black                0x000000] [BlanchedAlmond       0xFFEBCD]
[BlanchedAlmond       0xFFEBCD] [Blue                 0x0000FF]
[BlueViolet           0x8A2BE2] [BlueViolet           0x8A2BE2]
[Brown                0xA52A2A] [Burlywood            0xDEB887]
[Burlywood            0xDEB887] [CadetBlue            0x5F9EA0]
[Chartreuse           0x7FFF00] [Coral                0xFF7F50]
[Coral                0xFF7F50]
```

## colors5 (差集)
```
[AliceBlue            0xF0F8FF] [AquaMarine           0x7FFFD4]
[Black                0x000000] [Black                0x000000]
[Black                0x000000] [BlanchedAlmond       0xFFEBCD]
[Burlywood            0xDEB887] [Chartreuse           0x7FFF00]
```

## colors6 (对称差集)
```
[AliceBlue            0xF0F8FF] [AntiqueWhite         0xFAEBD7]
[AquaMarine           0x7FFFD4] [Beige                0xF5F5DC]
[Bisque               0xFFE4C4] [Black                0x000000]
[Black                0x000000] [Black                0x000000]
[BlanchedAlmond       0xFFEBCD] [BlueViolet           0x8A2BE2]
[Burlywood            0xDEB887] [Chartreuse           0x7FFF00]
[Coral                0xFF7F50] [Coral                0xFF7F50]
```

## 排列算法

排列是有限元素集合的一种特定顺序。STL 定义了几个算法，可用于使用某个范围内的元素生成所有可能的排列。清单 13-5-1 展示了示例函数 `Ch13_05_ex1()` 的源代码，该函数重点演示了 `std::ranges::next_permutation()` 的用法。此算法假设所有可能排列的集合是按字典序排序的，从而将元素序列转换为其下一个排列。用于 `std::ranges::next_permutation()` 的初始序列必须按升序排序。

```
//-------------------------------------------------------------------------
// Ch13_05_ex.cpp
//-------------------------------------------------------------------------
#include 
#include 
#include 
#include "Ch13_05.h"
#include "HtmlColor.h"
#include "MT.h"
void Ch13_05_ex1()
{
    const char* fmt = "{} ";
    constexpr size_t epl_max {2};

    // 创建 HtmlColor 的测试向量
    std::vector indices1 {20, 40, 60, 80, 100};
    std::vector colors1 = HtmlColor::get_vector(indices1);

    int i {};
    while (1)
    {
        std::string s = "\niteration " + std::to_string(++i) + ":\n";
        MT::print_ctr(s.c_str(), colors1, fmt, epl_max);

        // 使用 std::ranges::next_permutation
        // 返回模板
        // struct next_permutation_result { I in; bool found; };
        // in = colors1.end()
        auto np_result = std::ranges::next_permutation(colors1);
        if (!np_result.found)
            break;
    }
}
```

清单 13-5-1
示例 `Ch13_05` – `Ch13_05_ex1()`

# 排列算法

`Ch13_05_ex1()` 的开头代码块利用 `HtmlColor::get_vector(indices1)` 来初始化 `std::vector<HtmlColor> colors1`。向量 `colors1` 包含四个按名称升序排序的 `HtmlColor` 对象。在 `while` 循环中，示例函数 `Ch13_05_ex1()` 调用 `np_result = std::ranges::next_permutation(colors1)`，使用 `colors1` 的元素生成下一个排列。此函数的执行返回一个类型为 `std::ranges::next_permutation_result` 的结构体，其中包含一个名为 `found` 的 `bool` 成员。如果 `np_result.found` 为 `true`，则 `colors1` 包含下一个排列；否则，已生成所有可能的排列。

## Ch13_05_ex2() 详解

在清单 13-5-2 中，示例函数 `Ch13_05_ex2()` 演示了 `std::ranges::is_permutation()` 的用法。如果第一个范围的元素可以通过排列创建一个与第二个范围元素顺序匹配的序列，则此函数的执行返回 `true`。

```
void Ch13_05_ex2()
{
    const char* fmt = "{} ";
    constexpr size_t epl_max {2};
    // 创建 HtmlColor 的测试向量
    std::vector indices1 {100, 101, 102, 103, 104, 105, 106, 107};
    std::vector colors1 = HtmlColor::get_vector(indices1);
    MT::print_ctr("\ncolors1:\n", colors1, fmt, epl_max);

    std::vector indices2 {101, 107, 103, 104, 102, 106, 100, 105};
    std::vector colors2 = HtmlColor::get_vector(indices2);
    MT::print_ctr("\ncolors2:\n", colors2, fmt, epl_max);

    std::vector indices3 {101, 107, 103, 104, 102, 106, 108, 105};
    std::vector colors3 = HtmlColor::get_vector(indices3);
    MT::print_ctr("\ncolors3:\n", colors3, fmt, epl_max);

    // 使用 std::ranges::is_permutation
    bool b12 = std::ranges::is_permutation(colors1, colors2);
    bool b13 = std::ranges::is_permutation(colors1, colors3);

    std::println("\nis_permutation (colors1, colors2): {:s}", b12);
    std::println("is_permutation (colors1, colors3): {:s}", b13);
}
```
`清单 13-5-2`
`示例 Ch13_05 – Ch13_05_ex2()`

与 `std::ranges` 命名空间中的大多数其他算法一样，你可以覆盖 `std::ranges::next_permutation()` 的默认比较函数。STL 还包含一个名为 `std::ranges::prev_permutation()` 的算法函数，可用于按降序生成排列。示例 Ch13_05 的结果如下所示。请注意，为节省篇幅，示例函数 `Ch13_05_ex1()` 的输出已被截断。

```
----- 示例 Ch13_05 的结果 -----
----- Ch13_05_ex1() -----
迭代 1:
[Cyan                 0x00FFFF] [DimGray              0x696969]
[LavenderBlush        0xFFF0F5] [Maroon               0x800000]
[OrangeRed            0xFF4500]
迭代 2:
[Cyan                 0x00FFFF] [DimGray              0x696969]
[LavenderBlush        0xFFF0F5] [OrangeRed            0xFF4500]
[Maroon               0x800000]
迭代 3:
[Cyan                 0x00FFFF] [DimGray              0x696969]
[Maroon               0x800000] [LavenderBlush        0xFFF0F5]
[OrangeRed            0xFF4500]
...
迭代 118:
[OrangeRed            0xFF4500] [Maroon               0x800000]
[DimGray              0x696969] [LavenderBlush        0xFFF0F5]
[Cyan                 0x00FFFF]
迭代 119:
[OrangeRed            0xFF4500] [Maroon               0x800000]
[LavenderBlush        0xFFF0F5] [Cyan                 0x00FFFF]
[DimGray              0x696969]
迭代 120:
[OrangeRed            0xFF4500] [Maroon               0x800000]
[LavenderBlush        0xFFF0F5] [DimGray              0x696969]
[Cyan                 0x00FFFF]
----- Ch13_05_ex2() -----
colors1:
[OrangeRed            0xFF4500] [Orchid               0xDA70D6]
[PaleGoldenrod        0xEEE8AA] [PaleGreen            0x98FB98]
[PaleTurquoise        0xAFEEEE] [PaleVioletRed        0xDB7093]
[PapayaWhip           0xFFEFD5] [PeachPuff            0xFFDAB9]
colors2:
[Orchid               0xDA70D6] [PeachPuff            0xFFDAB9]
[PaleGreen            0x98FB98] [PaleTurquoise        0xAFEEEE]
[PaleGoldenrod        0xEEE8AA] [PapayaWhip           0xFFEFD5]
[OrangeRed            0xFF4500] [PaleVioletRed        0xDB7093]
colors3:
[Orchid               0xDA70D6] [PeachPuff            0xFFDAB9]
[PaleGreen            0x98FB98] [PaleTurquoise        0xAFEEEE]
[PaleGoldenrod        0xEEE8AA] [PapayaWhip           0xFFEFD5]
[Peru                 0xCD853F] [PaleVioletRed        0xDB7093]
is_permutation (colors1, colors2): true
is_permutation (colors1, colors3): false
```

## 本章小结

以下是本章的关键学习要点：

*   算法 `std::ranges::merge()` 将两个已排序的范围合并为一个已排序的范围。你也可以使用 `std::ranges::inplace_merge()` 来合并同一范围内存在的两个已排序子范围。
*   算法 `std::ranges::shuffle()` 随机重新排列范围内的元素，每种排列的概率相同。算法 `std::ranges::sample()` 从范围中无放回地选择 *N* 个元素。

*   算法 `std::ranges::rotate()` 将范围内的元素左旋。算法 `std::ranges::rotate_copy()` 同样左旋一个范围，但将结果保存到输出范围。对于这两个算法，要旋转的元素位置数量由一个“中间”迭代器指定。要执行右旋，请使用 `size - n` 作为中间迭代器，其中 `size` 是范围内的元素数量，`n` 是要旋转的元素位置数量。

*   算法 `std::ranges::shift_left()` 和 `std::ranges::shift_right()` 执行范围的左移和右移。与旋转操作不同，执行移位操作会产生状态未指定的有效范围元素。

*   算法 `std::ranges::set_intersection()`、`std::ranges::union()`、`std::ranges::set_difference()` 和 `std::ranges::symmetric_difference()` 在范围上执行常见的集合操作。与数学上的对应操作不同，这些算法支持重复元素。

*   算法 `std::ranges::next_permutation()` 和 `std::ranges::prev_permutation()` 是排列生成函数，其初始排列是一个有序（升序或降序）的元素范围。