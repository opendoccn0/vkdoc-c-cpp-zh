# 15. 范围 – 第二部分

本章将介绍 C++20/23 提供的其他范围适配器。正如你在上一章所见，范围适配器将范围的功能能力扩展得远超命名空间 `std::ranges` 中预定义的算法。本章探讨的主题包括：
*   元组视图
*   连接、分割和笛卡尔积视图
*   滑动、步进和分块视图
*   范围工厂

## 元组视图

STL 命名空间 `std::ranges` 定义了多个构建类元组视图的范围适配器。该命名空间还包含一些范围适配器，用于创建存储在多个 `std::tuple` 中的元素的视图（有关此类的描述，请参见第 5 章）。

源代码示例 Ch15_01 详细说明了如何使用范围适配器 `std::views::keys()`、`std::views::values()` 和 `std::views::elements()`。这三个范围适配器都用于创建容器或范围内所包含元组元素的视图。

清单 15-1-1 展示了示例函数 `Ch15_01_ex1()` 的源代码。此示例演示了 `std::views::keys()` 的用法。该函数的起始代码块使用 `AminoAcid::get_vector_tuple()` 来初始化 `std::vector<AaTuple> aa_vec`。类型 `AaTuple` 是 `std::tuple<std::string, std::string, char, double>` 的别名，它包含以下 `AminoAcid` 属性：`Code3`、`Name`、`Code1` 和 `MolMass`（有关 `AminoAcid` 类，请参见清单 10-1-3-1 和 10-1-3-2）。

### 清单 15-1-1
示例 Ch15_01 – `Ch15_01_ex1()`

```cpp
//-------------------------------------------------------------------------
// Ch15_01_ex.cpp
//-------------------------------------------------------------------------
#include <iostream>
#include <print>
#include <string>
#include <vector>
#include "Ch15_01.h"
#include "AminoAcid.h"
void Ch15_01_ex1()
{
size_t add_nl {};
constexpr size_t add_nl_max {5};
// 创建氨基酸元组向量
// AaTuple = using std::tuple;
//                            Code3,       Name         Code1 MolMass
std::vector<AaTuple> aa_vec = AminoAcid::get_vector_tuple();
// 使用 std::views::keys (第一个元组元素)
auto view_keys = std::views::keys(aa_vec);
for (const std::string& aa_code3 : view_keys)
{
char c = (++add_nl % add_nl_max == 0) ? '\n' : ' ';
std::print("{:3s}{:c}", aa_code3, c);
}
std::println("");
// 使用 std::views::values (第二个元组元素)
add_nl = 0;
auto view_values = std::views::values(aa_vec);
for (const std::string& aa_name : view_values)
{
char c = (++add_nl % add_nl_max == 0) ? '\n' : ' ';
std::print("{:15s}{:c}", aa_name, c);
}
std::println("");
}
```

在初始化 `aa_vec` 之后的第一条语句 `view_keys = std::views::keys(aa_vec)`，使用 `aa_vec` 的元素创建了一个“键”视图。更具体地说，执行范围适配器 `std::views::keys()` 会构建一个视图，该视图包含 `aa_vec` 中每个 `AaTuple` 的第一个元素（`Code3`）。后续代码块中的范围 `for` 循环会打印 `view_keys` 的 `Code3` 元素。你也可以使用范围适配器 `std::views::keys()` 来创建 `std::map` 或 `std::multimap` 中所有键的视图。

在 `Ch15_01_ex1()` 的下一个代码块中，执行 `view_values = std::views::values(aa_vec)` 会构建一个视图，该视图包含 `aa_vec` 中每个 `AaTuple` 的第二个元素（`Name`）。随后的范围 `for` 循环会打印由 `view_values` 指定的氨基酸名称。范围适配器 `std::views::values()` 也常用于创建 `std::map` 或 `std::multimap` 中所有值的视图。

清单 15-1-2 展示了示例 `Ch15_01_ex2()` 的源代码。此示例重点介绍了 `std::views::elements()` 的用法。

### 清单 15-1-2
示例 Ch15_01 – `Ch15_01_ex2()`

```cpp
template<typename T, size_t I>
void print_elements(const char* msg, std::vector<AaTuple>& aa_vec, const char* fmt)
{
size_t add_nl {};
constexpr size_t add_nl_max {5};
std::println("{:s}", msg);
for (const T& elem : std::views::elements<I>(aa_vec))
{
// 格式化 elem 的元组元素 I
std::string s {};
std::vformat_to(std::back_inserter(s), fmt, std::make_format_args(elem));
// 如果需要则添加换行符，然后打印
char c = (++add_nl % add_nl_max == 0) ? '\n' : ' ';
s.push_back(c);
std::print("{}", s);
}
std::println("");
}
void Ch15_01_ex2()
{
// 创建氨基酸元组向量
std::vector<AaTuple> aa_vec = AminoAcid::get_vector_tuple();
// 打印 aa_vec 中的元组元素
print_elements("元素 0 (氨基酸三字母代码)", aa_vec, "{:3s}");
print_elements("元素 1 (氨基酸名称)", aa_vec, "{:15s}");
print_elements("元素 2 (氨基酸单字母代码)", aa_vec, "{:3c}");
print_elements("元素 3 (氨基酸摩尔质量)", aa_vec, "{:8.3f}");
}
```

清单 15-1-2 以 `print_elements()` 的定义开始。请注意，此模板函数指定了两个模板参数。参数 `T` 是数据类型，而参数 `I` 是元组元素索引。回顾第 5 章的讨论，`std::tuple` 的元素必须使用编译时常量索引来访问。

`print_elements()` 中的范围 `for` 循环利用范围适配器 `std::views::elements<I>(aa_vec)` 来创建一个视图，该视图包含 `aa_vec` 中每个 `AaTuple` 的第 *i* 个元素。`for` 循环中的其余代码使用 `std::vformat_to()` 格式化提取出的元素。更具体地说，这里使用函数 `std::vformat_to()` 而不是 `std::format_to()`，因为作为参数传递给 `print_elements()` 的 `fmt` 不是编译时常量。执行 `std::make_format_args(elem)` 会返回一个包含 `std::vformat_to()` 要格式化的参数（即 `elem`）的对象。调用 `std::back_inserter(s)` 会将格式化结果保存到 `std::string s` 中。

与之前的示例函数类似，`Ch15_01_ex2()` 使用 `std::vector<AaTuple> aa_vec = AminoAcid::get_vector_tuple()` 来初始化一个 `AaTuple` 向量。接下来是一系列对 `print_elements()` 的调用。请注意，每次调用都明确指定了 `AaTuple` 数据类型和索引。以下是示例 Ch15_01 的结果：


```
----- 示例 Ch15_01 的结果 -----
----- Ch15_01_ex1() -----
Ala Arg Asn Asp Cys
Gln Glu Gly His Ile
Leu Lys Met Phe Pro
Ser Thr Trp Tyr Val
Alanine         Arginine        Asparagine      AsparticAcid    Cysteine
Glutamine       GlutamicAcid    Glycine         Histidine       IsoLeucine
Leucine         Lysine          Methionine      Phenylalanine   Proline
Serine          Threonine       Tryptophan      Tyrosine        Valine
----- Ch15_01_ex2() -----
元素 0 (氨基酸三字母代码)
Ala Arg Asn Asp Cys
Gln Glu Gly His Ile
Leu Lys Met Phe Pro
Ser Thr Trp Tyr Val
元素 1 (氨基酸名称)
Alanine         Arginine        Asparagine      AsparticAcid    Cysteine
Glutamine       GlutamicAcid    Glycine         Histidine       IsoLeucine
Leucine         Lysine          Methionine      Phenylalanine   Proline
Serine          Threonine       Tryptophan      Tyrosine        Valine
元素 2 (氨基酸单字母代码)
A   R   N   D   C
Q   E   G   H   I
L   K   M   F   P
S   T   W   Y   V
元素 3 (氨基酸摩尔质量)
89.094  174.203  132.119  133.104  121.154
146.146  147.131   75.067  155.156  131.175
131.175  146.189  149.208  165.192  115.132
105.093  119.119  204.228  181.191  117.148
```

## 更多元组视图

下一个源码示例涵盖了更多创建或操作类元组视图的范围适配器。这些适配器大多在 C++23 中首次引入。清单 15-2-1 展示了示例 `Ch15_02_ex1()` 的源代码。该示例详细说明了如何使用范围适配器 `std::views::enumerate()`。

```cpp
//-------------------------------------------------------------------------
// Ch15_02_ex.cpp
//-------------------------------------------------------------------------
#include 
#include 
#include 
#include 
#include 
#include "Ch15_02.h"
#include "AminoAcid.h"
#include "MT.h"
#include "MF.h"
#include "RN.h"
void Ch15_02_ex1()
{
#if defined(__cpp_lib_ranges_enumerate) && defined(__cpp_lib_ranges_to_container)
const char* fmt = "{}";
constexpr size_t epl_max {2};
// 初始化氨基酸向量
std::vector aa_vec = AminoAcid::get_vector_all();
MT::print_ctr("\naa_vec:\n", aa_vec, fmt, epl_max);
// 使用 std::views::enumerate
auto aa_enum = aa_vec | std::views::enumerate;
std::println("\naa_enum (size = {:d}):", aa_enum.size());
if (!aa_enum.empty())
{
for (const auto& [key, value] : aa_enum)
std::println("key: {:2d}: value: {}", key, value);
}
// 使用 std::ranges::to
auto aa_map = aa_enum | std::ranges::to();
std::println("\naa_map (size = {:d}):", aa_map.size());
if (!aa_map.empty())
{
for (const auto& [key, value] : aa_map)
std::println("key: {:2d}: value: {}", key, value);
}
#else
std::println("Ch15_02_ex1() requires C++23");
#endif
}
清单 15-2-1
示例 Ch15_02 – Ch15_02_ex1()
```

示例函数 `Ch15_02_ex1()` 中的 C++ 代码以初始化 `std::vector<AminoAcid> aa_vec = AminoAcid::get_vector_all()` 开始。在随后的代码块中，执行 `aa_enum = aa_vec | std::views::enumerate()` 会为 `aa_vec` 中的元素创建一个类似映射的视图。`aa_enum` 中每个元素的键是一个整数，对应于该元素在 `aa_vec` 中的位置，而值部分则是对实际数据的引用。例如，视图 `aa_enum` 中对应元素 `aa_vec[3]` 的键是 3，值是对 `aa_vec[3]` 的引用。

在 `Ch15_02_ex1()` 的最后一个代码块中，执行 `aa_map = aa_enum | std::ranges::to<std::map>()` 会将 `aa_enum` 定义的视图转换为 `std::map`。请注意，`Ch15_02_ex1()` 中的两个范围 `for` 循环都使用了结构化绑定来提取键和值部分，以便与 `std::println()` 一起使用。

示例函数 `Ch15_02_ex2()` 如清单 15-2-2 所示，重点展示了 `std::views::adjacent()` 和 `std::views::adjacent_transform()` 的用法。这两个范围适配器都会为基础范围中的相邻元素创建视图；后者还会应用一个转换函数。


# 示例 Ch15_02 – 范围适配器

本章的示例函数演示了多个范围适配器，例如 `std::views::adjacent`、`std::views::adjacent_transform` 和 `std::views::zip`。

## `Ch15_02_ex2()` 函数

该函数演示了 `std::views::adjacent` 与 `std::views::adjacent_transform`。

```cpp
void Ch15_02_ex2()
{
#ifdef __cpp_lib_ranges_zip
const char* fmt = "{:3s} ";
constexpr size_t epl_max {10};
// 初始化氨基酸向量
std::vector aa_vec = AminoAcid::get_vector_all_code3();
MT::print_ctr("\naa_vec:\n", aa_vec, fmt, epl_max);
// 使用 std::views::adjacent
auto adj_view1 = aa_vec | std::views::adjacent;
std::println("\nadj_view1 (size = {:d}):", adj_view1.size());
if (adj_view1)
{
for (const auto [aa0, aa1, aa2] : adj_view1)
std::println("[{:3s} {:3s} {:3s}]", aa0, aa1, aa2);
}
// 使用 std::views::adjacent_transform
auto adj_xform = [](const std::string& s1, const std::string& s2,
const std::string& s3, const std::string& s4)
{ return s1 + "|" + s2 + "|" + s3 + "|" + s4; };
auto adj_view2 = aa_vec | std::views::adjacent_transform(adj_xform);
std::println("\nadj_view2 (size = {:d}):", adj_view2.size());
if (adj_view2)
{
for (auto a : adj_view2)
std::println("[{:s}]", a);
}
#else
std::println("Ch15_02_ex2() - std::views::adjacent_transform() requires C++23");
#endif
}
```
**清单 15-2-2**
**示例 Ch15_02 – `Ch15_02_ex2()`**

在实例化 `aa_vec` 之后，`Ch15_02_ex2()` 使用了 `adj_view1 = aa_vec | std::views::adjacent<3>`。执行此语句会创建一个名为 `aa_vec` 的视图，该视图的每个元素都包含了来自 `aa_vec` 的三个相邻元素。如果提前查看结果部分，请注意 `adj_view1` 的第一个元素引用了 `aa_vec[0]`、`aa_vec[1]` 和 `aa_vec[2]`；`adj_view1` 的第二个元素引用了 `aa_vec[1]`、`aa_vec[2]` 和 `aa_vec[3]`；以此类推。

`Ch15_02_ex2()` 中接下来的代码块以定义 lambda 表达式 `adj_xform()` 开始，该表达式将其四个 `std::string` 参数连接成一个单独的 `std::string`。执行 `adj_view2 = aa_vec | std::views::adjacent_transform<4>(adj_xform)` 会创建一个视图，该视图将 `adj_xform()` 应用于来自 `aa_vec` 的一组四个相邻元素。

## `Ch15_02_ex3()` 函数

清单 15-2-3 展示了示例函数 `Ch15_02_ex3()` 的源代码。此函数演示了范围适配器 `std::views::zip()` 的用法，该适配器使用多个范围构建类元组的视图。执行 `Ch15_02_ex3()` 从初始化三个向量开始：`std::vector<char> aa_vec_code1`、`std::vector<std::string> aa_vec_code3` 和 `std::vector<double> aa_vec_mm`。这些向量包含每个标准氨基酸的单字母代码、三字母代码和分子量属性。

```cpp
void Ch15_02_ex3()
{
#ifdef __cpp_lib_ranges_zip
const char* fmt_code1 = "{:5c}";
const char* fmt_code3 = "{:5s}";
const char* fmt_mm = "{:9.3f}";
constexpr size_t epl_max {7};
// 创建氨基酸属性的文本向量
std::vector aa_vec_code1 {AminoAcid::get_vector_all_code1()};
MT::print_ctr("\naa_vec_code1:\n", aa_vec_code1, fmt_code1, epl_max);
std::vector aa_vec_code3 {AminoAcid::get_vector_all_code3()};
MT::print_ctr("\naa_vec_code3:\n", aa_vec_code3, fmt_code3, epl_max);
std::vector aa_vec_mm {AminoAcid::get_vector_all_mol_mass()};
MT::print_ctr("\naa_vec_mm:\n", aa_vec_mm, fmt_mm, epl_max);
// 创建氨基酸属性的 zip 视图
auto aa_zip_view = std::views::zip(aa_vec_code1, aa_vec_code3, aa_vec_mm);
std::println("\naa_zip_view:");
// 打印 aa_zip_view 的元组
for (auto aa : aa_zip_view)
{
std::string s {};
static const char* sep = "  ";
std::vformat_to(std::back_inserter(s), fmt_code1,
std::make_format_args(std::get(aa)));
s += sep;
std::vformat_to(std::back_inserter(s), fmt_code3,
std::make_format_args(std::get(aa)));
s += sep;
std::vformat_to(std::back_inserter(s), fmt_mm,
std::make_format_args(std::get(aa)));
std::println("{:s}", s);
}
#else
std::println("Ch15_02_ex3() - std::views::zip() requires C++23");
#endif
}
```
**清单 15-2-3**
**示例 Ch15_02 – `Ch15_02_ex3()`**

执行 `aa_zip_view = std::views::zip(aa_vec_code1, aa_vec_code3, aa_vec_mm)` 会创建一个由三个元素组成的元组视图。视图 `aa_zip_view` 的第 `i` 个元组分别包含对 `aa_vec_code1[i]`、`aa_vec_code3[i]` 和 `aa_vec_mm[i]` 的引用。`Ch15_02_ex3()` 中随后的范围 `for` 循环利用 `std::vformat_to()` 来格式化并打印视图 `aa_zip_view` 的每个元组。

## `std::zip_transform()` 的使用

Ch15_03 的最后一个示例函数说明了如何使用 `std::zip_transform()`。执行此范围适配器会像 `std::views::zip()` 一样创建类元组视图；它还会应用一个转换函数。

```markdown
## 清单 15-2-4 示例 Ch15_02 – `Ch15_02_ex4()`

```cpp
void Ch15_02_ex4()
{
#ifdef __cpp_lib_ranges_zip
const char* fmt = "{:10.2f} ";
constexpr size_t epl_max {6};
constexpr size_t n {12};
constexpr int rng_min {1};
constexpr int rng_max {20};
constexpr unsigned int rng_seed {511};
// 创建圆柱体半径和高度的向量
std::vector radii = RN::get_vector(n, rng_min, rng_max, rng_seed);
MT::print_ctr("\nradii:\n", radii, fmt, epl_max);
std::vector heights = RN::get_vector(n, rng_min, rng_max, rng_seed / 3);
MT::print_ctr("\nheights:\n", heights, fmt, epl_max);
// 计算圆柱体体积的 lambda 表达式
auto cyl_vol = [](double r, double h) { return std::numbers::pi * r * r * h; };
// 计算体积 - 向量大小相等
auto volumes1 = std::views::zip_transform(cyl_vol, radii, heights);
MT::print_ctr("\nvolumes1:\n", volumes1, fmt, epl_max);
// 修改测试向量 heights
heights.pop_back();
MT::print_ctr("\nheights (after pop_back):\n", heights, fmt, epl_max);
// 计算体积 - 向量大小不相等
auto volumes2 = std::views::zip_transform(cyl_vol, radii, heights);
MT::print_ctr("\nvolumes2:\n", volumes2, fmt, epl_max);
#else
std::println("Ch15_02_ex4() - std::views::zip_transform() requires C++23");
#endif
}
```

在清单 15-2-4 中，`Ch15_02_ex4()`的执行始于实例化两个`std::vectors`：`radii`和`heights`。请注意，这两个向量均使用`RN::get_vector<double>()`进行初始化。接下来是 lambda 表达式`cyl_vol`的定义，它用于计算圆柱体的体积。在随后的代码块中，执行`volumes1 = std::views::zip_transform(cyl_vol, radii, heights)`会利用向量`radii`和`heights`中的对应元素创建一个圆柱体体积的视图。

提供给范围适配器`std::views::zip_transform()`的底层范围不必具有相同的大小。为了演示这一点，`Ch15_02_ex4()`中的下一个代码块使用了`heights.pop_back()`来修改`heights`中的元素数量。执行`volumes2 = std::views::zip_transform(cyl_vol, radii, heights)`会创建一个包含`std::min(radii.size(), heights.size())`个元组的视图。示例 Ch15_02 的结果如下所示。此输出已进行编辑以缩短其长度。
```

# Results for example Ch15_02

## Ch15_02_ex1()
```
aa_vec:
[Alanine         A|Ala| 89.094|NP][Arginine        R|Arg|174.203|B ]
[Asparagine      N|Asn|132.119|UP][AsparticAcid    D|Asp|133.104|A ]
[Cysteine        C|Cys|121.154|NP][Glutamine       Q|Gln|146.146|UP]
[GlutamicAcid    E|Glu|147.131|A ][Glycine         G|Gly| 75.067|NP]
[Histidine       H|His|155.156|B ][IsoLeucine      I|Ile|131.175|NP]
[Leucine         L|Leu|131.175|NP][Lysine          K|Lys|146.189|B ]
[Methionine      M|Met|149.208|NP][Phenylalanine   F|Phe|165.192|NP]
[Proline         P|Pro|115.132|NP][Serine          S|Ser|105.093|UP]
[Threonine       T|Thr|119.119|UP][Tryptophan      W|Trp|204.228|NP]
[Tyrosine        Y|Tyr|181.191|UP][Valine          V|Val|117.148|NP]
aa_enum (size = 20):
key:  0: value: [Alanine         A|Ala| 89.094|NP]
key:  1: value: [Arginine        R|Arg|174.203|B ]
key:  2: value: [Asparagine      N|Asn|132.119|UP]
...
key: 17: value: [Tryptophan      W|Trp|204.228|NP]
key: 18: value: [Tyrosine        Y|Tyr|181.191|UP]
key: 19: value: [Valine          V|Val|117.148|NP]
aa_map (size = 20):
key:  0: value: [Alanine         A|Ala| 89.094|NP]
key:  1: value: [Arginine        R|Arg|174.203|B ]
key:  2: value: [Asparagine      N|Asn|132.119|UP]
...
key: 17: value: [Tryptophan      W|Trp|204.228|NP]
key: 18: value: [Tyrosine        Y|Tyr|181.191|UP]
key: 19: value: [Valine          V|Val|117.148|NP]
```

## Ch15_02_ex2()
```
aa_vec:
Ala Arg Asn Asp Cys Gln Glu Gly His Ile
Leu Lys Met Phe Pro Ser Thr Trp Tyr Val
adj_view1 (size = 18):
[Ala Arg Asn]
[Arg Asn Asp]
[Asn Asp Cys]
[Asp Cys Gln]
[Cys Gln Glu]
[Gln Glu Gly]
[Glu Gly His]
[Gly His Ile]
[His Ile Leu]
[Ile Leu Lys]
[Leu Lys Met]
[Lys Met Phe]
[Met Phe Pro]
[Phe Pro Ser]
[Pro Ser Thr]
[Ser Thr Trp]
[Thr Trp Tyr]
[Trp Tyr Val]
adj_view2 (size = 17):
[Ala|Arg|Asn|Asp]
[Arg|Asn|Asp|Cys]
[Asn|Asp|Cys|Gln]
[Asp|Cys|Gln|Glu]
[Cys|Gln|Glu|Gly]
[Gln|Glu|Gly|His]
[Glu|Gly|His|Ile]
[Gly|His|Ile|Leu]
[His|Ile|Leu|Kys]
[Ile|Leu|Lys|Met]
[Leu|Lys|Met|Phe]
[Lys|Met|Phe|Pro]
[Met|Phe|Pro|Ser]
[Phe|Pro|Ser|Thr]
[Pro|Ser|Thr|Trp]
[Ser|Thr|Trp|Tyr]
[Thr|Trp|Tyr|Val]
```

## Ch15_02_ex3()
```
aa_vec_code1:
A    R    N    D    C    Q    E
G    H    I    L    K    M    F
P    S    T    W    Y    V
aa_vec_code3:
Ala  Arg  Asn  Asp  Cys  Gln  Glu
Gly  His  Ile  Leu  Lys  Met  Phe
Pro  Ser  Thr  Trp  Tyr  Val
aa_vec_mm:
89.094  174.203  132.119  133.104  121.154  146.146  147.131
75.067  155.156  131.175  131.175  146.189  149.208  165.192
115.132  105.093  119.119  204.228  181.191  117.148
aa_zip_view:
A      Ala       89.094
R      Arg      174.203
N      Asn      132.119
D      Asp      133.104
C      Cys      121.154
Q      Gln      146.146
E      Glu      147.131
G      Gly       75.067
H      His      155.156
I      Ile      131.175
L      Leu      131.175
K      Lys      146.189
M      Met      149.208
F      Phe      165.192
P      Pro      115.132
S      Ser      105.093
T      Thr      119.119
W      Trp      204.228
Y      Tyr      181.191
V      Val      117.148
```

## Ch15_02_ex4()
```
radii:
6.00      12.00      17.00      19.00       5.00      16.00
14.00       3.00      12.00       4.00      15.00       2.00
heights:
2.00       7.00       5.00       1.00       6.00      17.00
11.00       5.00      12.00       1.00      11.00       4.00
volumes1:
226.19    3166.73    4539.60    1134.11     471.24   13672.21
6773.27     141.37    5428.67      50.27    7775.44      50.27
heights (after pop_back):
2.00       7.00       5.00       1.00       6.00      17.00
11.00       5.00      12.00       1.00      11.00
volumes2:
226.19    3166.73    4539.60    1134.11     471.24   13672.21
6773.27     141.37    5428.67      50.27    7775.44
```

## 连接、分割与笛卡尔积视图
本节的源代码示例阐述了使用 `std::views::join()`、`std::views::join_with()`、`std::views::split()` 和 `std::cartesian_product()` 构建视图的范围适配器。

# 第15章 范围适配器示例

清单15-3-1包含了示例`Ch15_03_ex1()`的源代码。该示例函数的执行始于创建三个名为`vec1`、`vec2`和`vec3`的`std::vector<int>`容器。请注意，这里使用`RN::get_vector()`用随机值初始化这些向量。

```cpp
//-------------------------------------------------------------------------
// Ch15_03_ex.cpp
//-------------------------------------------------------------------------
#include <vector>
#include <ranges>
#include <print>
#include <random>
#include <string_view>
#include <format>
#include <iostream>
#include "Ch15_03.h"
#include "AminoAcid.h"
#include "MT.h"
#include "RN.h"
void Ch15_03_ex1()
{
const char* fmt = "{:4d} ";
constexpr size_t epl_max {15};
constexpr size_t n {12};
constexpr int rng_min {1};
constexpr int rng_max {1000};
constexpr unsigned int rng_seed {732};
// 创建测试向量
std::vector<int> vec1 = RN::get_vector(n, rng_min, rng_max, rng_seed);
MT::print_ctr("\nvec1:\n", vec1, fmt, epl_max);
std::vector<int> vec2 = RN::get_vector(n + 2, rng_min, rng_max, rng_seed / 3);
MT::print_ctr("\nvec2:\n", vec2, fmt, epl_max);
std::vector<int> vec3 = RN::get_vector(n - 1, rng_min, rng_max, rng_seed / 4);
MT::print_ctr("\nvec3:\n", vec3, fmt, epl_max);
std::vector<std::vector<int>> vec_of_vecs {vec1, vec2, vec3};
// 使用 std::views::join 创建扁平化视图
auto view_join = vec_of_vecs | std::views::join;
MT::print_ctr("\nview_join:\n", view_join, fmt, epl_max);
}
```
*清单 15-3-1 示例 Ch15_03 – `Ch15_03_ex1()`*

`Ch15_03_ex1()`中的下一条语句`std::vector<std::vector<int>> vec_of_vecs {vec1, vec2, vec3}`实例化了一个包含三个`std::vector<int>`容器的`std::vector`。随后的代码块利用`auto view_join = vec_of_vecs | std::views::join`创建了一个将`vec_of_vecs`扁平化的视图。更具体地说，`std::views::join`使得`vec1`、`vec2`和`vec3`看起来属于同一个范围。

## 示例函数 `Ch15_03_ex2()`

在清单15-3-2中，示例函数`Ch15_03_ex2()`首先使用`AminoAcid::get_vector_random_code3()`创建了`aa_vec1<std::string>`。执行`aa_vec1_jw = aa_vec1 | std::views::join_with("|"s)`会创建一个将`aa_vec1`的`std::string`元素扁平化的视图。提供给范围适配器`std::views::join_with`的参数`"|"s`是一个分隔符，用于分隔`aa_vec_jw`中的元素。`std::views::join_with`生成的视图是一个扁平化的`char`视图。这就是为什么后续范围`for`循环中的`std::print()`语句使用了`"{:c}"`格式说明符。您也可以像`Ch15_03_ex2()`的最后一个代码块所示，使用视图`aa_vec1_jw`的迭代器来构造一个`std::string`。

```cpp
void Ch15_03_ex2()
{
#ifdef __cpp_lib_ranges_join_with
using namespace std::string_literals;
const char* fmt = "{:3s} ";
constexpr size_t epl_max {20};
// 创建氨基酸 code3 字符串的测试向量
std::vector<std::string> aa_vec1 = AminoAcid::get_vector_random_code3(15, 732);
MT::print_ctr("\naa_vec1:\n", aa_vec1, fmt, epl_max);
// 使用 std::views::join_with
auto aa_vec1_jw = aa_vec1 | std::views::join_with("|"s);
// 使用 aa_vec1_jw 打印字符
std::print("\nresult #1: ");
for (auto c : aa_vec1_jw)
std::print("{:c}", c);
std::println("");
// 使用 aa_vec1_jw 创建字符串
std::string s(aa_vec1_jw.begin(), aa_vec1_jw.end());
std::print("result #2: {:s}", s);
#else
std::println("Ch15_03_ex2() std::views::join_with requires C++23");
#endif
}
```
*清单 15-3-2 示例 Ch15_03 – `Ch15_03_ex2()`*

## 示例函数 `Ch15_03_ex3()`

许多程序中的一个常见字符串处理任务是根据分隔符将字符串分割成更小的子字符串。如清单15-3-3所示的示例函数`Ch15_03_ex3()`演示了如何使用`std::views::split`执行此操作。

```cpp
void Ch15_03_ex3()
{
// 创建测试字符串向量和测试分隔符
std::vector<std::string> vec1
{ "one, two, three, four", "eins, zwei, drei, vier", "",
"un, deux, trois, quatre" };
std::string_view delim1 {", "};
// 使用 std::views::split
for (const auto& str1 : vec1)
{
size_t i {};
std::println("\ntest string:     \"{:s}\"", str1);
for (auto sr1 : str1 | std::views::split(delim1))
{
// 使用 sr1 (std::ranges::subrange) 创建字符串
std::string s1(sr1.begin(), sr1.end());
std::println("split string #{:d}: \"{:s}\"", i++, s1);
}
}
}
```
*清单 15-3-3 示例 Ch15_03 – `Ch15_03_ex3()`*

`Ch15_03_ex3()`的开头代码块使用测试字符串实例化了`std::vector<std::string> vec1`，并使用`std::string_view delim1`作为测试分隔符。请注意，`delim1`包含多个字符。执行`for (auto sr1 : str1 | std::views::split(delim1))`会在每次出现`delim1`时将`str1`分割成一系列子范围。随后的语句`std::string s1(sr1.begin(), sr1.end())`使用子范围`sr1`的迭代器构造了一个`std::string`，然后打印这个`std::string`。

这里值得指出的是，C++20最初的`std::views::split`范围适配器使用仅向前范围执行分割，这限制了它对`std::string`的实用性。C++20之后的P2210R2提案追溯性地更改了这一点，使`std::views::split`更适合其分割`std::string`的主要用例。范围适配器`std::views::lazy_split`现在包含了最初由`std::views::split`提供的功能。附录B包含一个参考资料，您可以查阅以获取有关此主题的更多信息。

### 示例函数 `Ch15_03_ex4()`

示例函数 `Ch15_03_ex4()` 演示了 `std::views::cartesian_product()` 的使用。此范围适配器的执行会使用提供的范围中的元素生成 *n* 元笛卡尔积元组（即 *n* 个元素的有序组）的视图。

```cpp
void Ch15_03_ex4()
{
#ifdef __cpp_lib_ranges_cartesian_product
using pizza_tup = std::tuple;
// 创建测试向量
std::vector sizes {9, 12, 15, 18};
std::vector crusts {"Thin", "Thick", "DeepDish"};
std::vector toppings {"GreenPepper", "Mushroom", "Onion",
"Pepperoni", "Sausage"};
std::vector salads {"Caesar", "Garden", "Spinach"};
// 打印 lambda 表达式
auto print_pizza = [](const pizza_tup& pizza, size_t& nl)
{
const auto& [size, crust, topping, salad] = pizza;
std::print("[{:2d} {:8s} {:11s} {:11s}] ", size, crust, topping,
salad);
if (++nl % 2 == 0)
std::println("");
};
// 使用 std::views::cartesian_product
auto pizza_cp = std::views::cartesian_product(sizes, crusts, toppings, salads);
size_t nl {0};
for (const auto& pizza : pizza_cp)
print_pizza(pizza, nl);
#else
std::println("Ch15_03_ex4() - std::views::cartesian_product requires C++23)");
#endif
}
清单 15-3-4
示例 Ch15_03 – Ch15_03_ex4()
```

在清单 15-3-4 中，`Ch15_03_ex4()` 的执行始于创建四个测试向量。向量 `sizes` 是 `std::vector<int>` 类型的容器，而 `crusts`、`toppings` 和 `salads` 是 `std::vector<std::string>` 类型的容器。接下来是名为 `print_pizza()` 的 lambda 表达式的定义，它打印 `pizza_tup& pizza` 的元素。请注意，`pizza_tup` 是 `std::tuple<int, const std::string&, const std::string&, const std::string&>` 的别名。

在随后的代码块中，执行 `pizza_cp = std::views::cartesian_product(sizes, crusts, toppings, salads)` 会使用提供的向量中的元素生成元组视图。接下来的范围 `for` 循环利用先前定义的 `print_pizza()` 来打印 `pizza_cp` 的每个 `pizza_tup` 元组。示例 Ch15_03 的结果紧随本段之后。示例 `Ch15_03_ex4()` 的输出已被截断，仅显示生成的 180 个披萨元组中的一部分。

```
----- 示例 Ch15_03 的结果 -----
----- Ch15_03_ex1() -----
vec1:
914  606  211  775  557  832  441  634  842  581  848  655
vec2:
291  645  100  224  250   77  397  971   73  668  218  161  991  744
vec3:
824  705  893  267  889  139  459  566  152  574  598
view_join:
914  606  211  775  557  832  441  634  842  581  848  655  291  645  100
224  250   77  397  971   73  668  218  161  991  744  824  705  893  267
889  139  459  566  152  574  598
----- Ch15_03_ex2() -----
aa_vec1:
Tyr Met Cys Ser Lys Thr His Met Thr Lys Thr Phe Asn Leu Lys
result #1: Tyr|Met|Cys|Ser|Lys|Thr|His|Met|Thr|Lys|Thr|Phe|Asn|Leu|Lys
result #2: Tyr|Met|Cys|Ser|Lys|Thr|His|Met|Thr|Lys|Thr|Phe|Asn|Leu|Lys
----- Ch15_03_ex3() -----
test string:     "one, two, three, four"
split string #0: "one"
split string #1: "two"
split string #2: "three"
split string #3: "four"
test string:     "eins, zwei, drei, vier"
split string #0: "eins"
split string #1: "zwei"
split string #2: "drei"
split string #3: "vier"
test string:     ""
test string:     "un, deux, trois, quatre"
split string #0: "un"
split string #1: "deux"
split string #2: "trois"
split string #3: "quatre"
----- Ch15_03_ex4() -----
[ 9 Thin     GreenPepper Caesar     ] [ 9 Thin     GreenPepper Garden     ]
[ 9 Thin     GreenPepper Spinach    ] [ 9 Thin     Mushroom    Caesar     ]
[ 9 Thin     Mushroom    Garden     ] [ 9 Thin     Mushroom    Spinach    ]
[ 9 Thin     Onion       Caesar     ] [ 9 Thin     Onion       Garden     ]
...
[18 DeepDish Onion       Garden     ] [18 DeepDish Onion       Spinach    ]
[18 DeepDish Pepperoni   Caesar     ] [18 DeepDish Pepperoni   Garden     ]
[18 DeepDish Pepperoni   Spinach    ] [18 DeepDish Sausage     Caesar     ]
[18 DeepDish Sausage     Garden     ] [18 DeepDish Sausage     Spinach    ]
```

## 滑动、步进和分块视图

STL 包含多个范围适配器，用于创建滑动窗口、步进或元素分块的视图。在本节中，你将学习如何使用 `std::views::slide()`、`std::views::stride()`、`std::views::chunk()` 和 `std::views::chunk_by()`。清单 15-4-1 展示了示例 `Ch15_04_ex1()` 的源代码，其中详细说明了 `std::views::slide()` 的用法。

# Ch15_04_ex.cpp

```cpp
//-------------------------------------------------------------------------
// Ch15_04_ex.cpp
//-------------------------------------------------------------------------
#include 
#include 
#include 
#include "Ch15_04.h"
#include "MT.h"
#include "RN.h"
void Ch15_04_ex1()
{
#ifdef __cpp_lib_ranges_slide
using ll_t = long long;
const char* fmt = "{:d} ";
constexpr size_t epl_max {10};
// 创建测试向量
std::vector vec1 = RN::get_vector(6, 1, 50, 327);
MT::print_ctr("\nvec1:\n", vec1, fmt, epl_max);
// 滑动窗口打印 lambda
auto print_window = [](auto& window)
{
std::print("[");
for (auto x : window)
std::print(" {:3d}", x);
std::print("] ");
};
// 滑动窗口计算 lambda
auto calc_window = [](auto& window)
{
auto sum = std::ranges::fold_left(window, 0, std::plus());
auto prod = std::ranges::fold_left(window, 1, std::multiplies());
std::println("sum: {:d} prod: {:d}", sum, prod);
};
for (size_t window_w = 1; window_w <= vec1.size(); ++window_w)
{
std::println("\nwindow width: {:d}", window_w);
// 使用 std::views::slide
auto slide1 = vec1 | std::views::slide(window_w);
for (const auto& window1 : slide1)
{
print_window(window1);
calc_window(window1);
}
}
#else
std::println("Ch15_01_ex1() - std::views::slide requires C++23)");
#endif
}
清单 15-4-1
示例 Ch15_04 – Ch15_04_ex1()
```

在清单 15-4-1 中，`Ch15_04_ex1()` 的执行始于使用 `RN::get_vector<ll_t>` 实例化 `std::vector<ll_t> vec1`（`ll_t` 是 `long long` 的别名）。接下来是 lambda 表达式 `print_window()` 和 `calc_window()` 的定义。前者打印范围内的元素，而后者使用 `std::ranges::fold_left()` 计算范围和与乘积（有关折叠算法的更多信息，请参见示例 Ch11_08）。

下一个代码块的最外层 `for` 循环在 [`1` , `vec1.size()`] 之间迭代 `window_w`（窗口宽度）。执行语句 `slide1 = vec1 |` `std::views::slide(window_w)` 会创建来自 `vec1` 的相邻元素的 `window_w` 宽度视图。随后的范围 `for` 循环为 `slide1` 中的每个视图调用 `print_window()` 和 `calculate_window()`。请注意，在结果部分，在最外层 `for` 循环的第一次迭代期间，`std::views::slide(window_w)` 生成了 `vec1.size()` 个单元素视图；在下一次迭代中，生成了 `vec1.size() – 1` 个双元素视图；依此类推。

清单 15-4-2 包含了示例函数 `Ch15_04_ex2()` 的源代码，该函数使用 `std::views::stride(stride_len)` 创建步进视图。步进视图是一种包含范围内每隔 `n` 个元素的视图（例如，元素 `ctr[stride_len * 0]`、`ctr[stride_len * 1]` 等）。

```cpp
void Ch15_04_ex2()
{
#ifdef __cpp_lib_ranges_stride
const char* fmt = "{:6d} ";
constexpr size_t epl_max {10};
// 创建测试向量
std::vector vec1 = RN::get_vector(50, 1, 50, 327);
MT::print_ctr("\nvec1:\n", vec1, fmt, epl_max);
// 使用 std::views::stride
constexpr size_t stride_len {5};
auto stride1 = vec1 | std::views::stride(stride_len);
MT::print_ctr("\nstride1:\n", stride1, fmt, epl_max);
// 使用 std::views::stride 和 std::views::transform
auto stride2 = vec1
| std::views::stride(stride_len)
| std::views::transform([](int x) { return x * x; });
MT::print_ctr("\nstride2:\n", stride2, fmt, epl_max);
#else
std::println("Ch15_01_ex2() - std::views::stride requires C++23)");
#endif
}
清单 15-4-2
示例 Ch15_04 – Ch15_04_ex2()
```

函数 `Ch15_04_ex2()` 首先实例化 `std::vector vec1 = RN::get_vector<int>(50, 1, 50, 327)`。执行表达式 `stride1 = vec1 | std::views::stride(stride_len)` 会创建从 `vec1` 的第一个元素开始的、宽度为 `stride_len` 的视图。`Ch15_04_ex2()` 中随后的代码块添加了 `std::views::transform([](int x) { return x * x; })`，以利用每个视图中的值执行转换操作。

下一个示例，如代码清单 15-4-3 所示，演示了如何使用 `std::views::chunk()`。这个范围适配器会从底层范围中生成相邻元素的 `n` 宽度视图。

```cpp
auto print_chunk(auto& chunk)
{
std::print("[");
for (auto x : chunk)
std::print("{:d} ", x);
std::print("] ");
}
void Ch15_04_ex3()
{
#ifdef __cpp_lib_ranges_chunk_by
const char* fmt = "{:4d} ";
constexpr size_t epl_max {12};
// 创建测试向量
std::vector vec1 = RN::get_vector(12, 1, 50, 327);
MT::print_ctr("\nvec1:\n", vec1, fmt, epl_max);
for (size_t chunk_w = 1; chunk_w <= vec1.size(); ++chunk_w)
{
std::println("\nchunk_w: {:d}", chunk_w);
// 使用 std::views::chunk
auto chunk1 = vec1 | std::views::chunk(chunk_w);
for (const auto& chunk : chunk1)
print_chunk(chunk);
std::println("");
}
#else
std::println("Ch15_01_ex3() - std::views::chunk requires C++23)");
#endif
}
代码清单 15-4-3
示例 Ch15_04 – Ch15_04_ex3()
```

代码清单 15-4-3 首先定义了一个名为 `print_chunk()` 的模板函数，该函数用于打印 `chunk` 的元素。同一清单中还展示了示例函数 `Ch15_04_ex3()`。在外层 `for` 循环中，有语句 `chunk1 = vec1 | std::views::chunk(chunk_w)`。执行此表达式会生成来自 `vec1` 的、宽度为 `chunk_w` 的元素视图。请注意，在结果部分，每个由 `std::views::chunk(chunk_w)` 生成的视图的最后一个块包含 `vec1 % chunk_w` 个元素。

代码清单 15-4-4 展示了本节的最后一个示例函数。与之前的示例类似，`Ch15_04_ex4()` 使用 `RN::get_vector()` 创建一个随机整数向量。在实例化 `vec1` 之后，`Ch15_04_ex4()` 利用 `std::ranges::sort()` 对 `vec1` 的元素进行排序。

```cpp
void Ch15_04_ex4()
{
#ifdef __cpp_lib_ranges_chunk_by
const char* fmt = "{:4d} ";
constexpr size_t epl_max {15};
// 创建已排序的测试向量
std::vector vec1 = RN::get_vector(40, 1, 20, 271);
std::ranges::sort(vec1);
MT::print_ctr("\nvec1:\n", vec1, fmt, epl_max);
// 使用 std::views::chunk_by
auto chunk_op = [](int x, int y) { return x == y; };
auto chunk_vw = vec1 | std::views::chunk_by(chunk_op);
size_t nl {};
std::println("\nchunk_vw:");
for (auto chunk : chunk_vw)
{
print_chunk(chunk);
if (++nl % 4 == 0)
std::println("");
}
#else
std::println("Ch15_01_ex4() - std::views::chunk_by requires C++23)");
#endif
}
```
代码清单 15-4-4 示例 `Ch15_04` – `Ch15_04_ex4()`

`Ch15_04_ex4()` 中随后的代码块以定义二元谓词 `chunk_op = [](int x, int y) { return x == y; }` 开始。执行下一条语句 `chunk_vw = vec1 | std::views::chunk_by(chunk_op)` 会生成 `vec1` 中相邻元素的视图。视图之间的分割点出现在 `chunk_op()` 返回 `false` 的元素对处。换句话说，由 `std::views::chunk_by(chunk_op)` 生成的每个视图元素包含一个或多个由 `chunk_op` 确定的等价元素实例。以下是示例 `Ch15_04` 的结果：

```
----- Results for example Ch15_04 -----
----- Ch15_04_ex1() -----
vec1:
23 12 37 21 15 20
window width: 1
[  23] sum: 23 prod: 23
[  12] sum: 12 prod: 12
[  37] sum: 37 prod: 37
[  21] sum: 21 prod: 21
[  15] sum: 15 prod: 15
[  20] sum: 20 prod: 20
window width: 2
[  23  12] sum: 35 prod: 276
[  12  37] sum: 49 prod: 444
[  37  21] sum: 58 prod: 777
[  21  15] sum: 36 prod: 315
[  15  20] sum: 35 prod: 300
window width: 3
[  23  12  37] sum: 72 prod: 10212
[  12  37  21] sum: 70 prod: 9324
[  37  21  15] sum: 73 prod: 11655
[  21  15  20] sum: 56 prod: 6300
window width: 4
[  23  12  37  21] sum: 93 prod: 214452
[  12  37  21  15] sum: 85 prod: 139860
[  37  21  15  20] sum: 93 prod: 233100
window width: 5
[  23  12  37  21  15] sum: 108 prod: 3216780
[  12  37  21  15  20] sum: 105 prod: 2797200
window width: 6
[  23  12  37  21  15  20] sum: 128 prod: 64335600
----- Ch15_04_ex2() -----
vec1:
23     12     37     21     15     20     24     17     36      7
34     17      2      2     19     28     32     32     24     46
26      7     37     24     14      3     18      3     42     32
13      6     35      2     16      9     11     34      9     45
12      6     16     25     49     37     23     23     21     44
stride1:
23     20     34     28     26      3     13      9     12     37
stride2:
529    400   1156    784    676      9    169     81    144   1369
----- Ch15_04_ex3() -----
vec1:
23   12   37   21   15   20   24   17   36    7   34   17
chunk_w: 1
[23 ] [12 ] [37 ] [21 ] [15 ] [20 ] [24 ] [17 ] [36 ] [7 ] [34 ] [17 ]
chunk_w: 2
[23 12 ] [37 21 ] [15 20 ] [24 17 ] [36 7 ] [34 17 ]
chunk_w: 3
[23 12 37 ] [21 15 20 ] [24 17 36 ] [7 34 17 ]
chunk_w: 4
[23 12 37 21 ] [15 20 24 17 ] [36 7 34 17 ]
chunk_w: 5
[23 12 37 21 15 ] [20 24 17 36 7 ] [34 17 ]
chunk_w: 6
[23 12 37 21 15 20 ] [24 17 36 7 34 17 ]
chunk_w: 7
[23 12 37 21 15 20 24 ] [17 36 7 34 17 ]
chunk_w: 8
[23 12 37 21 15 20 24 17 ] [36 7 34 17 ]
chunk_w: 9
[23 12 37 21 15 20 24 17 36 ] [7 34 17 ]
chunk_w: 10
[23 12 37 21 15 20 24 17 36 7 ] [34 17 ]
chunk_w: 11
[23 12 37 21 15 20 24 17 36 7 34 ] [17 ]
chunk_w: 12
[23 12 37 21 15 20 24 17 36 7 34 17 ]
----- Ch15_04_ex4() -----
vec1:
1    1    1    2    3    3    3    4    5    5    6    6    7    7    7
8    9   10   10   10   11   11   11   11   11   12   13   13   14   16
16   16   16   16   17   18   18   18   19   20   20
chunk_vw:
[1 1 1 ] [2 ] [3 3 3 ] [4 ]
[5 5 ] [6 6 ] [7 7 7 ] [8 ]
[9 ] [10 10 10 ] [11 11 11 11 11 ] [12 ]
[13 13 ] [14 ] [16 16 16 16 ] [17 ]
[18 18 18 ] [19 ] [20 20 ]
```

## 范围工厂

范围工厂是一种用于创建专用视图的工具。命名空间 `std::ranges` 包含多种范围工厂，它们可以生成递增的值序列、重复的值序列，以及通过多次调用 `operator>>` 生成的元素序列。在本节中，你将学习如何使用以下范围工厂：`std::views::iota()`、`std::views::repeat()` 和 `std::views::istream()`。

### 示例 Ch15_05_ex1()

清单 15-5-1 包含了示例 `Ch15_05_ex1()` 的源代码。该示例演示了如何使用 `std::views::iota()` 进行数值计算。在 `Ch15_05_ex1()` 的开头部分，定义了一个名为 `calc_pi()` 的 lambda 表达式。该 lambda 表达式的唯一参数是 `iota_vw`，其类型对应 `std::ranges::iota::view`。`calc_pi()` 中的范围 `for` 循环通过遍历视图 `iota_vw` 的连续整数值来计算

![$$ \pi =4{\sum}_{i=1}^n\frac{{\left(-1\right)}^{i+1}}{2i-1} $$](img/620057_1_En_15_Chapter_TeX_Equa.png)

在继续之前，有必要说明一下，本示例的主要目的是演示 `std::view_iota()` 的用法。对于当前这个示例，在 `calc_pi()` 中使用普通的 `for` 循环索引变量会更简单。此外，这里选择用于计算 π 的公式是因为它易于理解；然而，它的收敛速度很慢。附录 B 包含一份参考资料，你可以查阅以获取更多关于计算 π 的公式的信息。

```cpp
//-------------------------------------------------------------------------
// Ch15_05_ex.cpp
//-------------------------------------------------------------------------
#include 
#include 
#include 
#include 
#include 
#include 
#include 
#include "Ch15_05.h"
void Ch15_05_ex1()
{
// 创建测试边界值的向量
std::vector n_vals { 100, 1'000, 1'000'000, 1'000'000'000 };
// 使用 /O2 或 /O3 编译以获得最佳性能
// iota_vw 的类型是 std::ranges::iota_view
auto calc_pi = [](auto iota_vw)
{
double sum {};
for (auto i : iota_vw)
{
auto num = std::pow(-1, i + 1);
auto den = 2 * i - 1;
sum += num / den;
}
return 4.0 * sum;
};
std::println("\n 开始测试 std::views::iota，请稍候");
std::println("\npi (std::numbers::pi): {:.14f}", std::numbers::pi);
for (auto n : n_vals)
{
std::println("\n 计算 pi, n: {:d}", n);
// 使用 std::views::iota - 生成 [1, n + 1) 的视图
auto pi = calc_pi(std::views::iota(1, n + 1));
auto delta = fabs(pi - std::numbers::pi);
std::println("pi (计算值):       {:.14f}", pi);
std::println("delta:                 {:e}", delta);
}
}
```

清单 15-5-1 示例 Ch15_05 – `Ch15_05_ex1()`

在示例函数 `Ch15_05_ex1()` 的后面部分，有语句 `pi = calc_pi(std::views::iota(1, n + 1))`。执行此表达式时，首先会创建一个包含 [`1`, `n`] 之间连续整数值的视图。然后将此视图传递给 `calc_pi()`。在 `calc_pi()` 执行完毕后，`Ch15_05_ex1()` 使用 `delta = fabs(pi - std::numbers::pi)` 来评估 `calc_pi()` 的精度。

### 示例 Ch15_05_ex2()

在清单 15-5-2 中，示例函数 `Ch15_05_ex2()` 演示了 `std::views::repeat()` 的用法。执行此范围工厂会生成一个包含同一值重复实例的视图。

```cpp
void Ch15_05_ex2()
{
constexpr size_t n {10};
// 使用 std::views::repeat (有界视图)
for (auto v : std::views::repeat(42.0, n))
std::print("{:6.1f} ", v);
std::println("");
// 使用 std::views::repeat (无界视图)
std::string s {" hello"};
for (auto v : std::views::repeat(s) | std::views::take(n))
std::print("{:s} ", v);
std::println("");
}
```

清单 15-5-2 示例 Ch15_05 – `Ch15_05_ex2()`

### 示例 Ch15_05_ex3()

本节的最后一个示例演示了 `std::views::istream()` 的用法。此范围工厂通过重复调用 `operator>>` 来生成一个视图。在清单 15-5-3 的开头部分，是容器 `std::vector<pair_t> vec1`。请注意，每个 `pair_t` 元素都包含一个 `int` 和一个 `std::string`。前者是一个代码，后续的范围 `for` 循环会测试该代码，以选择 `std::views::istream()` 的正确模板参数。

```cpp
void Ch15_05_ex3()
{
using pair_t = std::pair;
// 创建测试向量
std::vector vec1
{
pair_t(0, "1 2 3 4 5 6 7 8"),
pair_t(1, "1.0 2.0 3.0 4.0 5.0 6.0 7.0 8.0"),
pair_t(2, "one two three four five six seven eight"),
pair_t(0, "1 2 3 4 a 5 6 7 8"),                     // 无效的 int 值
pair_t(1, "1.0 2.0 3.0 4.0 b 5.0 6.0 7.0 8.0"),     // 无效的浮点值
};
for (const auto& v : vec1)
{
auto iss = std::istringstream(v.second);
if (v.first == 0)
{
// 使用 std::views::istream
int result0 {};
auto iss_view = std::views::istream(iss);
for (auto val : iss_view)
result0 += val;
std::println("result0: {:d}", result0);
}
else if (v.first == 1)
{
// 使用 std::views::istream
double result1 {1.0};
auto iss_view = std::views::istream(iss);
for (auto val : iss_view)
result1 *= val;
std::println("result1: {:.1f}", result1);
}
else if (v.first == 2)
{
// 使用 std::views::istream
std::string result2 {"|"};
auto iss_view = std::views::istream(iss);
for (auto val : iss_view)
result2 += val + "|";
std::println("result2: {:s}", result2);
}
}
}
```

清单 15-5-3 示例 Ch15_05 – `Ch15_05_ex3()`

在 `Ch15_05_ex3()` 最外层的范围 `for` 循环中，前面提到的 `int` 代码（`v.first`）决定了如何处理 `std::string`（`v.second`）。例如，当 `v.first` 等于零时，`iss_view = std::views::istream<int>(iss)` 会创建一个视图，该视图重复应用 `operator>>` 从 `v.second` 中提取 `int` 值。随后内部的嵌套范围 `for` 循环使用所创建视图的值进行模拟计算。最外层范围 `for` 循环内的另外两个处理块使用 `double` 和 `std::string` 执行类似的操作。请注意，如果 `std::views::istream()` 遇到与指定数据类型不匹配的值，它将会终止。以下是示例 Ch15_05 的结果：

```
----- 示例 Ch15_05 的结果 -----
----- Ch15_05_ex1() -----
开始测试 std::views::iota，请稍候
pi (std::numbers::pi): 3.14159265358979
计算 pi, n: 100
pi (计算值):       3.13159290355855
delta:                 9.999750e-03
计算 pi, n: 1000
pi (计算值):       3.14059265383979
delta:                 9.999997e-04
计算 pi, n: 1000000
pi (计算值):       3.14159165358977
delta:                 1.000000e-06
计算 pi, n: 1000000000
pi (计算值):       3.14159265258805
delta:                 1.001743e-09
----- Ch15_05_ex2() -----
42.0   42.0   42.0   42.0   42.0   42.0   42.0   42.0   42.0   42.0
hello  hello  hello  hello  hello  hello  hello  hello  hello  hello
----- Ch15_05_ex3() -----
result0: 36
result1: 40320.0
result2: |one|two|three|four|five|six|seven|eight|
result0: 10
result1: 24.0
```

## 摘要

以下是本章的关键学习要点：

*   范围适配器 `std::views::keys()` 和 `std::views::values()` 用于创建底层范围的键视图和值视图。这些适配器可用于生成范围元组中元素的视图。

*   范围适配器 `std::views::elements()` 用于生成底层元组元素范围中第 *i* 个元素的视图。

*   范围适配器 `std::views::enumerate()` 用于生成范围的键值视图。键对应元素在底层范围中的位置，而值分量是对实际值的引用。

*   范围适配器 `std::views::adjacent()` 和 `std::views::adjacent_transform()` 用于生成底层范围中相邻元素的视图；后者还会应用一个转换函数。

*   范围适配器 `std::views::join()` 创建一个视图，将多个底层范围展平为单个视图。范围适配器 `std::views::join_with()` 执行类似操作，但在结果视图的元素之间添加分隔符。

*   范围适配器 `std::views::slide()` 创建底层范围中相邻元素的滑动视图。适配器 `std::views::stride()` 生成范围中每隔 *n* 个元素的视图，而适配器 `std::views::chunk()` 则生成相邻元素的 *n* 宽视图。

*   范围工厂 `std::views::iota()` 生成一个递增序列值的视图。工厂 `std::views::repeat()` 创建一个包含重复值序列的视图。工厂 `std::views::istream()` 通过多次应用 `operator>>` 生成一个视图。