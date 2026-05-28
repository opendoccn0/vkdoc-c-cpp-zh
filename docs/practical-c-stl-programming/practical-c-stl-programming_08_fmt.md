# 8. 无序关联容器

本章涵盖无序关联容器，包括：

*   无序关联容器入门

*   如何使用 `std::unordered_set`

*   如何使用 `std::unordered_multiset`

*   如何使用 `std::unordered_map`

*   如何使用 `std::unordered_multimap`

无序关联容器保存一组对象或元素。与你上一章学习的（有序）关联容器不同，无序关联容器不使用树状结构和比较函数来对元素进行排序。相反，无序关联容器使用哈希函数对元素进行排序。在许多用例中，使用哈希函数而非比较函数可以带来性能提升。

## 无序关联容器入门

在第 7 章中，你了解到与序列容器相比，关联容器在执行常见操作（如元素插入、搜索和删除）时具有对数复杂度，而非线性复杂度。你还了解到关联容器通常利用红黑树来组织其元素，这是其对数性能特性的主要原因。然而，对于许多应用来说，这种算法性能的提升仍然不够，尤其是在处理包含大量元素的容器时。

为了解决这个问题，一些应用采用了无序关联容器。与关联容器不同，无序关联容器不使用内部树结构；它也不使用键比较函数来对元素进行排序。相反，无序关联容器利用哈希函数和哈希表来排列其元素。在探讨无序关联容器的编程方面之前，有必要先简要概述哈希函数及其他哈希相关概念。

### 哈希函数与概念

哈希函数是一种将键值映射为固定大小值的函数。这个固定大小的值（通常为整数）被称为哈希值。计算出的哈希值被用作哈希表中的索引，哈希表包含（或指向）键对应的数据。对于某些容器，键和数据是同一个对象。图 8-1 展示了键、哈希函数、哈希表和数据之间的逻辑关系。

![](img/620057_1_En_8_Fig1_HTML.jpg)

图 8-1

键、哈希函数、哈希表和数据之间的逻辑关系

在图 8-1 中，请注意哈希表包含 *N* 个桶。每个哈希表桶通常是一个键-数据对（或仅键）的列表。此外，请注意图中许多（但并非全部）键都映射到唯一的桶。当两个或多个键映射到同一个桶时，就会发生冲突。在这种情况下，桶列表会被扩展以容纳新元素。

对于任何 STL 无序关联容器 `ctr`，`ctr.bucket_count()` 返回哈希表的桶数。哈希表负载因子是每个桶的平均元素数，可按如下方式计算：`ctr.load_factor() = ctr.size() / ctr.bucket_count()`，其中 `ctr.size()` 是容器元素的数量。最大负载因子是允许的最大负载因子。如果由于插入元素而超过此值，容器会自动增加桶的数量；然后它会执行重新哈希操作。重新哈希使用新的桶计数重建整个哈希表。这会减少每个桶中维护的元素数量，从而提高搜索性能。重新哈希的缺点是，根据容器中元素的数量，它可能是一个耗时的操作。

可以使用 `ctr.max_load_factor(float mlf)` 手动指定无序关联容器的最大负载因子。也可以使用 `ctr.rehash(std::size_t bucket_count_min)` 手动更改哈希表的桶数。在执行 `ctr.rehash()` 期间，哈希表的桶数会被调整为至少 `bucket_count_min`。重要的是要记住，哈希表的实际桶数始终由容器决定。你将在本章后面看到这些哈希策略函数的用法示例。

哈希算法的一个显著优点是，它不需要执行键比较函数或树节点遍历来确定键在哈希表中的桶。使用简单的索引即可快速访问键的哈希表桶，这使得它适用于需要频繁搜索的场景。关于哈希函数和算法的著作浩如烟海。附录 B 包含一些参考资料，你可以查阅以获取有关这些主题的更多信息。

## 使用 std::unordered_set

`std::unordered_set` 是一种无序关联容器，它包含一组唯一的键。与其有序对应物 `std::set` 一样，类 `std::unordered_set` 模拟了一个数学集合。其用于插入、搜索和删除的公共接口与 `std::set` 类似。所有 STL 无序关联容器类（包括 `std::unordered_set`）都定义了额外的公共成员函数，以便于自定义容器的内部哈希表和哈希策略。

源代码示例 `Ch08_01` 展示了类 `std::unordered_set` 的几种典型用法。在清单 8-1-1-1 中，请注意头文件 `Ch08_01.h` 定义了别名 `uno_set_str_t = std::unordered_set<std::string>` 和 `uno_set_hc_t = std::unordered_set<HtmlColor, size_t(*)(const HtmlColor&)>`。前者是一个包含 `std::string` 类型键的 `std::unordered_set`，而后者包含 `HtmlColor` 类型的键。别名 `uno_set_hc_t` 还指定了一个自定义哈希函数。关于类 `HtmlColor`（如清单 8-1-4-1 所示）以及 `uno_set_hc_t` 的自定义哈希函数的细节将在本节后面解释。清单 8-1-1-1 还展示了 `Ch08_01_misc.cpp` 的源代码。该文件定义了 `print_buckets()` 的两个重载。这些函数打印 `uno_set_str_t` 或 `uno_set_hc_t` 容器的桶，具体将在本节后面阐述。

### 代码清单 8-1-1-1

`Ch08_01.h` 和 `Ch08_01_misc.cpp`

```cpp
//-------------------------------------------------------------------------
// Ch08_01.h
//-------------------------------------------------------------------------
#ifndef CH08_01_H_
#define CH08_01_H_
#include <string>
#include <unordered_set>
#include "Common.h"
#include "HtmlColor.h"
// type aliases for unordered_set of HtmlColor values
using uno_set_str_t = std::unordered_set<std::string>;
using uno_set_hc_t = std::unordered_set<HtmlColor>;
// Ch08_01_misc.cpp
void print_buckets(const char* msg, const uno_set_str_t& strings);
void print_buckets(const char* msg, const uno_set_hc_t& colors);
// Ch08_01_ex.cpp
extern void Ch08_01_ex();
#endif
```

```cpp
//-------------------------------------------------------------------------
// Ch08_01_misc.cpp
//-------------------------------------------------------------------------
#include "Ch08_01.h"
#include "HtmlColor.h"
template <typename T>
void print_stats(const char* msg, const T& uno_set)
{
// print stats
std::println("{:s}  ", msg);
std::print("size: {:d}  ", uno_set.size());
std::print("bucket_count: {:d}  ", uno_set.bucket_count());
std::println("load_factor: {:.4f}\n", uno_set.load_factor());
}
void print_buckets(const char* msg, const uno_set_str_t& strings)
{
print_stats(msg, strings);
// print buckets of strings
for (size_t i = 0; i < strings.bucket_count(); ++i)
{
if (strings.bucket_size(i) > 0)
{
std::print("bucket {:2d}: ", i);
for (auto iter = strings.begin(i); iter != strings.end(i); ++iter)
std::print("'{}' ", *iter);
std::println("");
}
}
}
void print_buckets(const char* msg, const uno_set_hc_t& colors)
{
print_stats(msg, colors);
// print buckets of colors
for (size_t i = 0; i < HtmlColor::hash_func_bucket_count; ++i)
{
if (colors.bucket_size(i) > 0)
{
std::print("bucket {:2d}: ", i);
for (auto iter = colors.begin(i); iter != colors.end(i); ++iter)
std::print(" {}", iter->Name());
std::println("");
}
}
}
```

### 代码清单 8-1-1-2

示例函数 `Ch08_01_ex1()` 的源代码。该函数的初始化列表实例化了 `uno_set_str_t set1`，并提供了容器的初始值。下一条语句调用 `print_buckets()` 来打印 `set1` 的桶内容。如果你提前浏览示例 Ch08_01 的结果部分，请注意 `set1` 包含六个元素和八个桶。^(²⁶) 只有三个桶（编号为三、五和七）包含元素；其余桶为空。同时还显示了 `set1` 当前的负载因子，鉴于 `set1` 中元素数量较少，该值目前意义不大。

```cpp
//-------------------------------------------------------------------------
// Ch08_01_ex.cpp
//-------------------------------------------------------------------------
#include <array>
#include <iostream>
#include <print>
#include <ranges>
#include <vector>
#include "Ch08_01.h"
#include "MF.h"
#include "MT.h"
#include "HtmlColor.h"
uno_set_str_t Ch08_01_ex1()
{
// 创建一个无序字符串集合
uno_set_str_t set1 { "阿拉斯加湾", "加勒比海", "黑海",
"红海", "泰国湾", "白令海" };
print_buckets("\nset1 (初始值): ", set1);
// 使用 insert 和 emplace 添加更多元素
set1.insert("波罗的海");
set1.insert("地中海");
set1.insert("墨西哥湾");
set1.emplace("罗斯海");
set1.emplace("黄海");
set1.emplace("格陵兰海");
// 使用 insert_range (C++23) 或 ranges::copy (C++20) 添加更多元素
std::array<std::string, 6> arr1
{"拉布拉多海", "阿蒙森湾", "北海",
"亚得里亚海", "斯科舍海", "比斯开湾"};
#if __cpp_lib_containers_ranges >= 202202L
set1.insert_range(arr1);
#else
std::ranges::copy(arr1, std::inserter(set1, set1.begin()));
#endif
print_buckets("\nset1 (insert_range 之后): ", set1);
return set1;
}
```

在继续讲解 `Ch08_01_ex1()` 之前，让我们快速回顾一下清单 8-1-1-1 中 `print_buckets()` 第一个重载的代码。该函数的执行始于对模板函数 `print_stats()` 的调用。函数 `print_stats()` 打印 `std::unordered_set` `uno_set` 的基本统计信息，包括 `uno_set.size()`（元素数量）、`uno_set.bucket_count()`（哈希表桶数量）和 `uno_set.load_factor()`（每个桶的平均元素数）。调用 `print_stats()` 之后是一个 `for` 循环，用于打印每个桶的元素。函数 `strings.bucket_size(i)` 获取桶 `i` 中的元素数量。如果 `strings.bucket_size(i) > 0` 为真，则第二个 `for` 循环打印桶 `i` 的元素。请注意，此 `for` 循环使用迭代器引用桶 `i` 的元素；函数 `strings.begin(i)` 和 `strings.end(i)` 返回桶 `i` 所需的起始和结束迭代器。值得在此指出，所有无序关联容器（包括 `std::unordered_set`）都定义了通用的迭代器成员函数 `begin()`、`cbegin()`、`end()` 和 `cend()`。

回到清单 8-1-1-2 中的代码，第一次调用 `print_stats()` 之后的代码块演示了 `std::unordered_set` 成员函数 `insert()` 和 `emplace()` 的用法。与其他容器一样，这些函数将新元素插入到 `std::unordered_set` 中。随后的代码块使用 `set1.insert_range(arr1)` (C++23) 或 `std::ranges::copy(arr1, std::inserter(set1, set1.begin()))` 将 `arr1` 中的 `std::string` 元素的副本插入到 `set1` 中。STL 辅助函数 `std::inserter(set1, set1.begin())` 构造了一个插入迭代器，`std::ranges::copy()` 利用该迭代器将元素插入到 `set1` 中。

元素插入之后是另一次对 `print_buckets()` 的调用。请注意结果部分，`set1` 中的元素数量现在为 18。更重要的是，请注意桶数量现在为 64，负载因子为 0.2812，并且任何桶中的最大元素数量为 2。正如本节前面所讨论的，当负载因子超过 `std::unordered_set::max_load_factor()` 时，无序关联容器会自动增加桶数量并执行重新哈希操作。`Ch08_01_ex1()` 的最后一条语句返回 `set1`，以便它可以在示例函数 `Ch08_01_ex2()` 中使用，该函数如清单 8-1-2 所示。

```cpp
void Ch08_01_ex2(uno_set_str_t set1)
{
// 创建新集合
uno_set_str_t set2 {"黄海", "红海", "阿拉伯海", "巴芬湾",
"北海", "波弗特海", "里海", "比斯开湾"};
// set1 与 Ch08_01_ex1() 的最终输出相同
// print_buckets("\nset1 (初始值): ", set1);
print_buckets("\nset2 (初始值): ", set2);
// 合并集合
set2.merge(set1);
print_buckets("\nset1 (合并后): ", set1);
print_buckets("\nset2 (合并后): ", set2);
// 使用 contains
std::println("\nset2.contains(\"北海\"): {:s}", set2.contains("北海"));
std::println("set2.contains(\"爪哇海\"): {:s}", set2.contains("爪哇海"));
std::println("");
// 使用 extract ("绿海" 不是 set2 的成员)
std::array extract_seas
{"黑海", "绿海", "红海"};
for (const std::string& extract_sea : extract_seas)
{
std::print("extract_sea: {:s} - ", extract_sea);
auto node_handle = set2.extract(extract_sea);
if (!node_handle.empty())
{
std::println("已找到");
node_handle.value() = MF::to_upper(node_handle.value());
set2.insert(std::move(node_handle));
}
else
std::println("未找到");
}
print_buckets("\nset2 (extract 之后): ", set2);
}
清单 8-1-2
示例 Ch08_01 – Ch08_01_ex2()
```

函数 `Ch08_01_ex2()` 以创建名为 `set2` 的无序集合开始。在调用 `print_buckets()` 之后，`Ch08_01_ex2()` 使用 `set2.merge(set1)` 将元素从 `set1` 合并到 `set2`。回想一下，`std::unordered_set` 不允许重复键。任何同时存在于 `set2` 和 `set1` 中的键将保留在 `set1` 中，如结果部分所示。合并之后，随后的 `std::println()` 调用演示了 `contains()` 的用法。如果指定的 `std::string` 键存在于 `set2` 中，此成员函数返回 `true`。

`Ch08_01_ex2()` 中的最后一个代码块说明了 `std::unordered_set::extract()` 的用法。此成员函数将指定的键（如果存在）从 `std::unordered_set` 移动到 `std::unordered_set::node_type` 的对象中。成员函数 `extract()` 通常与 `insert()` 结合使用来修改键值，如下面的 `for` 循环所示。表达式 `node_handle = set2.extract(extract_sea)` 在 `set2` 中搜索键 `extract_sea`。如果 `!node_handle.empty()` 为 `true`，则找到了 `extract_key` 并且该键已从 `set2` 移动到 `node_handle`。在随后的 `if` 块内部，表达式

```cpp
node_handle.value() = MF::to_upper(node_handle.value());
```

将 `node_handle` 拥有的 `std::string` 键值转换为大写，并将此值重新保存回 `node_handle`。随后的 `set2.insert(std::move(node_handle))` 将修改后的键移回 `set2`。值得在此指出，函数也可以使用 `erase()`/`insert()` 来修改 `std::unordered_set` 中的现有键；但是，如果目标容器持有仅可移动对象，则必须使用 `extract()`/`insert()`。

函数 `Ch08_01_ex3()` (如代码清单 8-1-3 所示) 演示了如何使用迭代器从类型为 `uno_set_str_t` 的容器中移除以 `'S'` 开头的键。在该函数的 `for` 循环中，表达式 `(*iter)[0] == 'S'` 检查 `iter` 所指向的 `std::string` 的第一个字符是否等于 `'S'`。若结果为 `true`，则后续表达式 `iter = set1.erase(iter)` 会从 `set1` 中移除 `iter` 所指向的键。执行 `set1.erase(iter)` 还会返回一个指向 `set1` 中下一个键的迭代器。若 `(*iter)[0] == 'S'` 为 `false`，则 `++iter` 语句会调整 `iter`，使其指向 `set1` 中的下一个键。

```cpp
void Ch08_01_ex3()
{
uno_set_str_t set1 {"Superior", "Michigan", "Huron", "Ontario", "Erie",
"Tahoe", "Iliamna", "Crater", "Becharof", "Clark", "Sakakawea",
"Pyramid", "Pontchartrain", "Champlain", "Mead", "Flathead",
"Seneca", "Yellowstone", "Cayuga", "Bear"};
print_buckets("\nset1 (initial values): ", set1);
// 移除以 'S' 开头的字符串
for (auto iter = set1.begin(); iter != set1.end(); )
{
if ((*iter)[0] == 'S')
iter = set1.erase(iter);
else
++iter;
}
print_buckets("\nset1 (after removals): ", set1);
}
代码清单 8-1-3
示例 Ch08_01 – Ch08_01_ex3()
```

本节的最后一个源代码示例演示了如何为 `std::unordered_set` 指定自定义哈希函数。在继续之前，有必要指出：设计一个既在算法上高效、又在统计上针对特定键类型最优的自定义哈希函数，是一项颇具挑战的任务。STL 为所有基本类型定义了哈希函数，除非有非常充分的理由，否则你应该优先使用这些现成的函数。对于用户自定义的类，可以考虑使用 STL 预定义的哈希函数，并结合合适的类属性。第 11 章包含了一个使用预定义哈希函数的示例。

代码清单 8-1-4-1 展示了类 `HtmlColor` 的源代码。函数 `Ch08_01_ex4()` 使用该类来详细说明自定义哈希函数的创建与使用。类 `HtmlColor` 也将在后续示例中用到。

# HtmlColor 类文档

## HtmlColor.h

```cpp
//-------------------------------------------------------------------------
// HtmlColor.h
//-------------------------------------------------------------------------
#ifndef HTML_COLOR_H_
#define HTML_COLOR_H_
#include 
#include 
#include 
#include 
#include 
#include 

class HtmlColor
{
friend struct std::formatter;

static const std::vector<HtmlColor> s_HtmlColors;   // 所有 HTML 颜色

public:
// 用于 RGB 和 HSI 值的简单结构体
struct RGB
{
    RGB() = default;
    RGB(uint8_t r, uint8_t g, uint8_t b) :
        R {r}, G {g}, B {b} {};
    RGB(uint32_t c)
    { B = c & 0xFF; G = (c >> 8) & 0xFF; R = (c >> 16) & 0xFF; }
    uint32_t get_uint() const
    { return static_cast<uint32_t>(B) | (static_cast<uint32_t>(G) << 8) | (static_cast<uint32_t>(R) << 16); }

    uint8_t R;
    uint8_t G;
    uint8_t B;
};

// ...
```

## HtmlColor.cpp

```cpp
//-------------------------------------------------------------------------
// HtmlColor.cpp
//-------------------------------------------------------------------------
#include 
#include 
#include 
#include 
#include 
#include 
#include 
#include "HtmlColor.h"
#include "MTH.h"

// 向量 s_HtmlColors 包含 141 种 HtmlColor
const std::vector<HtmlColor> HtmlColor::s_HtmlColors
{
    HtmlColor{"AliceBlue",              0xf0f8ff},
    HtmlColor{"AntiqueWhite",           0xfaebd7},
    HtmlColor{"Aqua",                   0x00ffff},
    // 颜色 AquaMarine - White 已从列表中省略
    HtmlColor{"WhiteSmoke",             0xf5f5f5},
    HtmlColor{"Yellow",                 0xffff00},
    HtmlColor{"YellowGreen",            0x9acd32},
};

// LUT 函数
HtmlColor HtmlColor::get(size_t index)
{
    if (index >= s_HtmlColors.size())
        throw std::runtime_error("HtmlColor::get() - 无效索引");
    return s_HtmlColors[index];
}

std::string HtmlColor::get_name(size_t index)
{
    if (index >= s_HtmlColors.size())
        throw std::runtime_error("HtmlColor::get_name() - 无效索引");
    return s_HtmlColors[index].m_Name;
}

std::vector<HtmlColor> HtmlColor::get_vector()
{
    std::vector<HtmlColor> colors {};
    std::copy(s_HtmlColors.begin(), s_HtmlColors.end(), std::back_inserter(colors));
    return colors;
}

std::vector<HtmlColor> HtmlColor::get_vector(const std::vector<size_t>& indices)
{
    std::vector<HtmlColor> colors {};
    for (auto index : indices)
        colors.push_back(get(index));
    return colors;
}

std::vector<HtmlColor> HtmlColor::get_vector(size_t vec_size,
    bool unique_vals, unsigned int rng_seed)
{
    if (unique_vals && vec_size > s_HtmlColors.size())
        throw std::runtime_error("HtmlColor::get_vector_random() - 参数错误");
    std::mt19937 rng {rng_seed};
    std::uniform_int_distribution<size_t> dist {0, s_HtmlColors.size() - 1};
    std::vector<HtmlColor> colors {};
    while (colors.size() < vec_size)
    {
        HtmlColor c = get(dist(rng));
        if (unique_vals)
        {
            auto it = std::find_if(colors.begin(), colors.end(),
                [&c](const HtmlColor& hc) { return hc.Name() == c.Name(); });
            if (it == colors.end())
                colors.push_back(c);
        }
        else
        {
            colors.push_back(c);
        }
    }
    return colors;
}

std::vector<std::string> HtmlColor::
get_vector_names_only(const std::vector<size_t>& indices)
{
    std::vector<std::string> color_names {};
    for (auto index : indices)
        color_names.push_back(get(index).Name());
    return color_names;
}

// 私有成员函数
HtmlColor::HSI HtmlColor::get_hsi() const
{
    // 关于 RGB 到 HSI 转换算法的更多信息，请参阅
    // Gonzalez 和 Woods 所著的《数字图像处理（第 4 版）》
    // 第 541-546 页。
    HSI hsi;
    constexpr float eps {0.00001f};         // 防止除零
    float r = m_ValRgb.R / 255.0f;
    float g = m_ValRgb.G / 255.0f;
    float b = m_ValRgb.B / 255.0f;
    // 注意：当 r, g, b 相等时，theta_deg = 90.0
    float theta_num = 0.5f * ((r - g) + (r - b));
    float theta_den = std::sqrt((r - g) * (r - g) + (r - b) * (g - b));
    float theta_rad = std::acos(theta_num / (theta_den + eps));
    float theta_deg = MTH::rad_to_deg(theta_rad);
    hsi.H = (b > g) ? 360.0f - theta_deg : theta_deg;
    // 注意：当 r, g, b 相等时，饱和度为 0
    float min_rgb = std::min(r, std::min(g, b));
    hsi.S = 1.0f - (3.0f / (r + g + b + eps)) * min_rgb;
    hsi.I = (r + g + b) / 3.0f;
    return hsi;
}

std::string HtmlColor::to_str(bool use_hex) const
{
    std::string s {};
    std::format_to(std::back_inserter(s), "[{:20s} ", m_Name);
    if (use_hex)
    {
        uint32_t c = m_ValRgb.get_uint();
        std::format_to(std::back_inserter(s), "0x{:06X}]", c);
    }
    else
    {
        unsigned int r = m_ValRgb.R;
        unsigned int g = m_ValRgb.G;
        unsigned int b = m_ValRgb.B;
        std::format_to(std::back_inserter(s), "({:3d},{:3d},{:3d})", r, g, b);
    }
    return s;
}
```

清单 8-1-4-1
示例 Ch08_01 – 类 `HtmlColor`

# HtmlColor 类及其哈希函数

类 `HtmlColor` 的源代码虽然篇幅较长，但逻辑相当直接。对于函数 `Ch08_01_ex4()`，你只需理解 `HtmlColor` 的几个特性。

## 成员结构体与属性

首先，注意 `HtmlColor` 定义了两个成员结构体，分别名为 `RGB` 和 `HSI`。提供这些结构体是为了简化使用不同色彩空间（`HSI` 将在后续章节中使用）的颜色值表示。

类 `HtmlColor` 还定义了两个属性：`std::string m_Name` 和 `RGB m_ValRgb`。这些属性在文件 `HtmlColor.h` 的末尾附近声明，如清单 8-1-4-1 所示。

## 自定义哈希函数

在结构体声明之后，是 `HtmlColor` 的自定义哈希函数语句。这些语句以粗体文本显示。值 `size_t hash_func_bucket_count` 指定了由哈希函数 `HtmlColor::hash_func()` 生成的桶^(²⁷)（即哈希表索引）数量。函数 `HtmlColor::hash_func()` 计算 `color.m_ValRgb.get_uint() % hash_func_bucket_count`。`HtmlColor::RGB::get_uint()` 将 `RGB` 值中不同的 `R`、`G` 和 `B` 颜色分量转换为 `uint32_t` 类型的值。

总而言之，`HtmlColor::hash_func()` 返回一个介于 `[0, hash_func_bucket_count)` 之间的值，该值指定了无序关联容器将用于存储 `HtmlColor` 对象的哈希表桶，该对象的哈希值等于 `HtmlColor::hash_func()`，你很快就会看到这一点。哈希函数 `Html::Color::hash_func_searcher()` 将在第 11 章中使用。

## 颜色定义容器

清单 8-1-4-1 中另一个需要注意的项是 `std::vector<HtmlColor> HtmlColor::s_HtmlColors` 的定义，它包含了所有 141 个可能的 `HtmlColor` 值的 `HtmlColor` 对象。请注意，该清单仅显示了前三个和后三个颜色以节省空间。

## Ch08_01_ex4() 函数示例

清单 8-1-4-2 展示了函数 `Ch08_01_ex4()` 的源代码。该函数以定义名为 `colors` 的 `uno_set_hc_t` 容器开始。别名 `uno_set_hc_t` 是 `HtmlColors` 的 `std::unordered_set`，其完整定义见清单 8-1-1-1。

```cpp
void Ch08_01_ex4()
{
// 实例化 uno_set_hc_t 对象 - 自定义哈希函数
uno_set_hc_t colors(HtmlColor::hash_func_bucket_count, HtmlColor::hash_func);
// 更改最大负载因子以防止重新哈希
colors.max_load_factor(100.0f);
// 添加 HTML 颜色
size_t num_colors = HtmlColor::num_colors();
for (size_t i = 0; i < num_colors; ++i)
colors.emplace(HtmlColor::get(i));
print_buckets("--- 'colors' 的桶值 ---", colors);
}
```

清单 8-1-4-2
示例 Ch08_01 – Ch08_01_ex4()

注意，`colors` 的构造函数指定了两个参数。第一个参数 `HtmlColor::hash_func_bucket_count` 表示哈希表桶的最小数量。第二个参数指定了容器 `colors` 在向哈希表添加键（即 `HtmlColor` 类型的对象）时使用的自定义哈希函数。

## 代码解释与结果

在 `colors` 的定义之后，是语句 `colors.max_load_factor(100.0f)`，它设置了 `colors` 的最大负载因子。这里特意使用了一个很高的值，以防止容器 `colors` 发生重新哈希。接下来是一个简单的 `for` 循环，将 `HtmlColor` 对象插入到 `colors` 中。函数 `HtmlColor::get(i)` 从向量 `HtmlColor::s_HtmlColors` 中返回第 `i` 个 `HtmlColor` 对象。

`Ch08_01_ex4()` 的最后一条语句打印了 `colors` 的桶。请注意，在结果部分中，只有桶 `[0, hash_func_bucket_count)` 包含元素。同时，注意相对较高的负载因子，这是调用 `max_load_factor()` 的结果。为了便于说明，`colors` 中的桶数量被有意限制。

如果要将示例 `Ch08_01_ex4()` 的类和算法应用于生产环境，那么之前关于使用预定义哈希函数以及合适类属性的建议肯定适用。

以下是示例 Ch08_01 的完整结果：

```
----- 示例 Ch08_01 的结果 -----
## `Ch08_01_ex1()`
`set1` (初始值):
- `size`: 6, `bucket_count`: 8, `load_factor`: 0.7500
- `bucket 3`: '红海' '黑海'
- `bucket 5`: '白令海' '阿拉斯加湾'
- `bucket 7`: '泰国湾' '加勒比海'

`set1` (`insert_range` 之后):
- `size`: 18, `bucket_count`: 64, `load_factor`: 0.2812
- `bucket 2`: '格陵兰海' '黄海'
- `bucket 3`: '地中海'
- `bucket 8`: '阿蒙森湾'
- `bucket 15`: '泰国湾'
- `bucket 17`: '斯科舍海'
- `bucket 19`: '红海'
- `bucket 27`: '北海'
- `bucket 31`: '亚得里亚海'
- `bucket 33`: '拉布拉多海'
- `bucket 37`: '阿拉斯加湾' '白令海'
- `bucket 39`: '墨西哥湾' '加勒比海'
- `bucket 49`: '比斯开湾'
- `bucket 51`: '罗斯海'
- `bucket 59`: '黑海' '波罗的海'

## `Ch08_01_ex2()`
`set2` (初始值):
- `size`: 8, `bucket_count`: 8, `load_factor`: 1.0000
- `bucket 1`: '比斯开湾'
- `bucket 2`: '黄海'
- `bucket 3`: '北海' '红海'
- `bucket 4`: '波弗特海' '阿拉伯海'
- `bucket 5`: '里海'
- `bucket 7`: '巴芬湾'

`set1` (`merge` 之后):
- `size`: 4, `bucket_count`: 64, `load_factor`: 0.0625
- `bucket 2`: '黄海'
- `bucket 19`: '红海'
- `bucket 27`: '北海'
- `bucket 49`: '比斯开湾'

`set2` (`merge` 之后):
- `size`: 22, `bucket_count`: 64, `load_factor`: 0.3438
- `bucket 2`: '格陵兰海' '黄海'
- `bucket 3`: '地中海'
- `bucket 8`: '阿蒙森湾'
- `bucket 13`: '里海'
- `bucket 15`: '泰国湾'
- `bucket 17`: '斯科舍海'
- `bucket 19`: '红海'
- `bucket 27`: '北海'
- `bucket 28`: '阿拉伯海'
- `bucket 31`: '亚得里亚海'
- `bucket 33`: '拉布拉多海'
- `bucket 37`: '阿拉斯加湾' '白令海'
- `bucket 39`: '墨西哥湾' '加勒比海'
- `bucket 47`: '巴芬湾'
- `bucket 49`: '比斯开湾'
- `bucket 51`: '罗斯海'
- `bucket 52`: '波弗特海'
- `bucket 59`: '黑海' '波罗的海'

`set2.contains("北海")`: true
`set2.contains("爪哇海")`: false
`extract_sea`: 黑海 - 已找到
`extract_sea`: 绿海 - 未找到
`extract_sea`: 红海 - 已找到

`set2` (`extracts` 之后):
- `size`: 22, `bucket_count`: 64, `load_factor`: 0.3438
- `bucket 2`: '格陵兰海' '黄海'
- `bucket 3`: '地中海'
- `bucket 8`: '阿蒙森湾'
- `bucket 13`: '里海'
- `bucket 15`: '泰国湾'
- `bucket 17`: '斯科舍海'
- `bucket 19`: '红海'
- `bucket 27`: '北海'
- `bucket 28`: '阿拉伯海'
- `bucket 31`: '亚得里亚海'
- `bucket 33`: '拉布拉多海'
- `bucket 37`: '阿拉斯加湾' '白令海'
- `bucket 39`: '墨西哥湾' '加勒比海'
- `bucket 47`: '巴芬湾'
- `bucket 49`: '比斯开湾'
- `bucket 51`: '罗斯海'
- `bucket 52`: '波弗特海'
- `bucket 59`: '黑海' '波罗的海'

## `Ch08_01_ex3()`
`set1` (初始值):
- `size`: 20, `bucket_count`: 64, `load_factor`: 0.3125
- `bucket 2`: '米德湖'
- `bucket 4`: '塞内卡湖' '庞恰特雷恩湖'
- `bucket 5`: '休伦湖'
- `bucket 12`: '萨卡卡维亚湖'
- `bucket 20`: '弗拉特黑德湖'
- `bucket 30`: '苏必利尔湖'
- `bucket 36`: '尚普兰湖' '伊利亚姆纳湖'
- `bucket 38`: '黄石湖' '克拉克湖'
- `bucket 39`: '金字塔湖'
- `bucket 43`: '卡尤加湖'
- `bucket 46`: '太浩湖'
- `bucket 51`: '熊湖'
- `bucket 54`: '火山口湖'
- `bucket 55`: '安大略湖'
- `bucket 56`: '伊利湖'
- `bucket 59`: '密歇根湖'
- `bucket 61`: '贝查罗夫湖'

`set1` (`removals` 之后):
- `size`: 17, `bucket_count`: 64, `load_factor`: 0.2656
- `bucket 2`: '米德湖'
- `bucket 4`: '庞恰特雷恩湖'
- `bucket 5`: '休伦湖'
- `bucket 20`: '弗拉特黑德湖'
- `bucket 36`: '尚普兰湖' '伊利亚姆纳湖'
- `bucket 38`: '黄石湖' '克拉克湖'
- `bucket 39`: '金字塔湖'
- `bucket 43`: '卡尤加湖'
- `bucket 46`: '太浩湖'
- `bucket 51`: '熊湖'
- `bucket 54`: '火山口湖'
- `bucket 55`: '安大略湖'
- `bucket 56`: '伊利湖'
- `bucket 59`: '密歇根湖'
- `bucket 61`: '贝查罗夫湖'

## `Ch08_01_ex4()`
--- 'colors' 的桶值 ---
- `size`: 141, `bucket_count`: 64, `load_factor`: 2.2031
- `bucket 0`: MintCream MediumTurquoise Ivory DarkGreen Crimson Black
- `bucket 1`: DeepSkyBlue
- `bucket 2`: Chartreuse BlueViolet
- `bucket 3`: PaleVioletRed LightSlateGray
- `bucket 4`: MediumSpringGreen LightBlue Gray DarkRed
- `bucket 5`: MediumBlue GreenYellow Blue
- `bucket 6`: Turquoise Silver LightGreen
- `bucket 7`: SpringGreen
- `bucket 8`: OldLace Maroon
- `bucket 9`: DarkKhaki
- `bucket 10`: Yellow PowderBlue LightGoldenrodYellow Lavender Khaki Honeydew Gainsboro DarkSalmon Beige
- `bucket 11`: SlateBlue
- `bucket 12`: MidnightBlue LightSalmon DarkOrchid
- `bucket 14`: SandyBrown AquaMarine
- `bucket 15`: White LightPink LavenderBlush DimGray
- `bucket 16`: PaleTurquoise
- `bucket 17`: MediumOrchid DarkGray
- `bucket 18`: Green
- `bucket 19`: RosyBrown DarkSeaGreen
- `bucket 20`: Orange Linen Goldenrod Gold FloralWhite DarkOrange Chocolate
- `bucket 21`: GhostWhite
- `bucket 22`: MediumAquamarine Coral
- `bucket 23`: PeachPuff MistyRose MediumVioletRed LightGray DarkCyan
- `bucket 24`: YellowGreen IndianRed
- `bucket 25`: Azure AntiqueWhite
- `bucket 26`: Olive LawnGreen
- `bucket 27`: SeaGreen PapayaWhip
- `bucket 28`: Navy CadetBlue
- `bucket 29`: Moccasin
- `bucket 30`: Tan SteelBlue Snow Red PaleGreen PaleGoldenrod LimeGreen Lime Indigo
- `bucket 31`: Wheat SkyBlue RebeccaPurple CornFlowerBlue Burlywood
- `bucket 32`: Salmon
- `bucket 33`: MediumPurple AliceBlue
- `bucket 34`: Orchid LightYellow LightSteelBlue Brown
- `bucket 35`: WhiteSmoke Pink NavajoWhite Magenta LemonChiffon Fuchsia Cyan Aqua
- `bucket 36`: Violet Purple LightCoral
- `bucket 37`: SaddleBrown Plum
- `bucket 38`: Thistle Seashell Cornsilk
- `bucket 39`: OliveDrab DarkViolet DarkGoldenrod DarkBlue
- `bucket 40`: MediumSlateBlue LightSeaGreen HotPink
- `bucket 41`: Peru
- `bucket 42`: ForestGreen
- `bucket 43`: DarkMagenta
- `bucket 44`: SlateGray OrangeRed Bisque
- `bucket 45`: Tomato RoyalBlue DarkTurquoise DarkSlateGray BlanchedAlmond
- `bucket 46`: Teal LightSkyBlue Firebrick
- `bucket 47`: Sienna MediumSeaGreen DeepPink DarkSlateBlue
- `bucket 49`: LightCyan DodgerBlue DarkOliveGreen
```

## 使用 `std::unordered_multiset`

`std::unordered_multiset` 与 `std::unordered_set` 非常相似。主要区别在于，`std::unordered_multiset` 可以容纳同一个键的多个实例。`std::unordered_multiset` 支持你在上一节中为 `std::unordered_set` 学到的所有公有成员函数。它还增加了一些额外的函数，用于加速处理非唯一键的操作。

源代码示例 `Ch08_02` 重点展示了 `std::unordered_multiset` 类的一些基本用法。清单 8-2-1-1 以头文件 `Ch08_02.h` 开头。在此文件中，请注意别名 `uno_mset_t = std::unordered_multiset<HtmlColor, size_t(*)(const HtmlColor&)>` 的定义。这个别名代表一个 `std::unordered_multiset` 容器，它持有 `HtmlColor` 类型的对象（参见清单 8-1-4-1）。它还指定了自定义哈希函数，就像你在示例 `Ch08_01_ex4()` 中看到的那样（参见清单 8-1-4-2）。清单 8-2-1-1 中的下一个文件 `Ch08_02_misc.cpp` 包含了函数 `print_buckets()` 的定义。此函数打印 `uno_mset_t` 容器的桶，并且与你上一节中学习的 `print_buckets()` 函数非常相似（参见清单 8-1-1-1）。

```
//-------------------------------------------------------------------------
// Ch08_02.h
//-------------------------------------------------------------------------
#ifndef CH08_02_H_
#define CH08_02_H_
#include 
#include "Common.h"
#include "HtmlColor.h"
// type alias for example Ch08_02
using uno_mset_t = std::unordered_multiset;
// Ch08_02_ex.cpp
extern void Ch08_02_ex();
// Ch08_02_misc.cpp
extern void print_buckets(const char* msg, const uno_mset_t& colors);
#endif
//-------------------------------------------------------------------------
// Ch08_02_misc.cpp
//-------------------------------------------------------------------------
#include "Ch08_02.h"
#include "HtmlColor.h"
void print_buckets(const char* msg, const uno_mset_t& colors)
{
// print stats
std::println("{:s}", msg);
std::print("size: {}  ", colors.size());
std::print("bucket_count: {}  ", colors.bucket_count());
std::println("load_factor:  {}", colors.load_factor());
// print buckets
std::string sep = '\n' + std::string(11, ' ');
for (size_t i = 0; i = HtmlColor::hash_func_bucket_count)
break;
if (colors.bucket_size(i) != 0)
{
unsigned int add_nl {};
std::print("\nbucket {:2d}: ", i);
// print elements in current bucket
for (auto iter = colors.begin(i); iter != colors.end(i); ++iter)
{
std::print("{}  ", *iter);
if ((++add_nl % 2) == 0 && std::next(iter) != colors.end(i))
std::print("{:s}", sep);
}
}
}
std::println("");
}
清单 8-2-1-1
示例 Ch08_02 – Ch08_02.h 和 Ch08_02_misc.cpp
```

清单 8-2-1-2 包含了函数 `Ch08_02_ex1()` 的定义。此函数的执行始于实例化一个名为 `colors` 的 `uno_mset_t`。请注意，`colors` 的定义包含了构造函数参数 `HtmlColor::hash_func_bucket_count` 和 `HtmlColor::hash_func`。这些参数为 `uno_mset_t` 容器 `colors` 提供了初始桶计数和一个自定义哈希函数。

```
//-------------------------------------------------------------------------
// Ch08_02_ex.cpp
//-------------------------------------------------------------------------
#include 
#include 
#include "Ch08_02.h"
#include "HtmlColor.h"
#include "MF.h"
void Ch08_02_ex1()
{
uno_mset_t colors(HtmlColor::hash_func_bucket_count, HtmlColor::hash_func);
// add elements to colors using emplace
for (size_t i = 0; i  test_colors {test_color1, test_color2, test_color3};
for (auto test_color : test_colors)
{
auto iter = colors.find(test_color);
for (; iter != colors.end(); iter = colors.find(test_color))
{
// extract node
auto node_handle = colors.extract(test_color);
// convert name to upper case
HtmlColor html_color_ex = node_handle.value();
std::string name {html_color_ex.Name()};
MF::to_upper(name);
// reinsert updated color
node_handle.value() = HtmlColor {name, html_color_ex.ValRgb()};
colors.insert(std::move(node_handle));
}
}
print_buckets("\ncolors (after extract/insert operations):", colors);
}
清单 8-2-1-2
示例 Ch08_02 – Ch08_02_ex1()
```

`Ch08_02_ex1()` 中的接下来三个代码块重点展示了向 `colors` 添加新键的各种方法。第一个代码块使用了 `colors.emplace(HtmlColor::get(i))`。回想一下，函数 `HtmlColor::get(i)` 从向量 `HtmlColor::s_HtmlColors` 返回第 *i* 个颜色值（参见清单 8-1-4-1）。下一个代码块利用 `colors.insert(HtmlColor::get(i))` 来添加更多颜色。第二个 `for` 循环使用的 `i += 20` 确保了多个键被插入到 `colors` 中。第三个代码块利用 `colors.merge(more_colors)` 来显式地将重复的 `keys` 插入到 `colors` 中。执行 `merge()` 会将所有键从 `more_colors` 移动到 `colors`。执行 `merge()` 后，容器 `more_colors` 包含零个键。

与 `std::unordered_set` 类似，函数不能直接修改 `std::unordered_multiset` 中维护的键。要更改一个键，你必须先移除它，更改其值，然后将其重新插入到容器中。`Ch08_02_ex1()` 中的最后一个代码块演示了这种技术。在 `for` 循环内部，利用 `colors.find(test_color)` 来判断 `colors` 中是否存在至少一个 `test_color` 的实例。如果 `test_color` 不存在，`find()` 返回 `colors.end()`；否则，`find()` 返回一个指向 `colors` 中第一个 `test_color` 的迭代器。在下一个代码块中，`node_handle = colors.extract(test_color)` 从 `colors` 中提取 `test_color`。随后是一个代码块，它将 `html_color_ex`（即被提取的 `HtmlColor`）的名称转换为大写。转换之后，语句 `node_handle.value() = HtmlColor {name, html_color_ex.ValRgb()}` 和 `colors.insert(std::move(node_handle))` 将更新后的 `HtmlColor` 重新插入到容器 `colors` 中。对于当前示例，更新后的 `HtmlColor` 将被重新插入到同一个桶中，因为计算出的哈希函数值不依赖于颜色的名称。然而，此桶中的键顺序可能与执行 `extract()`/`insert()` 操作之前存在的顺序不同。要观察这一点，请查看 `Ch08_02_ex1()` 的结果部分，并比较在 `extract()`/`insert()` 操作前后，编号为 12 的桶的内容。以下是示例 Ch08_02 的结果：

```
----- 示例 Ch08_02 的结果 -----
----- Ch08_02_ex1() -----
test_color1: [LightSalmon          0xFFA07A]
test_color2: [DarkOliveGreen       0x556B2F]
colors (初始值):
size: 28  bucket_count: 64  load_factor:  0.4375
bucket  2: [BlueViolet           0x8A2BE2]
bucket  4: [Gray                 0x808080]
bucket  8: [Maroon               0x800000]  [Maroon               0x800000]
bucket 12: [MidnightBlue         0x191970]  [LightSalmon          0xFFA07A]
[LightSalmon          0xFFA07A]  [LightSalmon          0xFFA07A]
[LightSalmon          0xFFA07A]  [DarkOrchid           0x9932CC]
bucket 15: [LavenderBlush        0xFFF0F5]  [LavenderBlush        0xFFF0F5]
[DimGray              0x696969]  [DimGray              0x696969]
bucket 24: [YellowGreen          0x9ACD32]  [YellowGreen          0x9ACD32]
bucket 27: [SeaGreen             0x2E8B57]  [SeaGreen             0x2E8B57]
bucket 30: [Tan                  0xD2B48C]
bucket 33: [AliceBlue            0xF0F8FF]  [AliceBlue            0xF0F8FF]
bucket 35: [Cyan                 0x00FFFF]  [Cyan                 0x00FFFF]
bucket 37: [Plum                 0xDDA0DD]
bucket 44: [OrangeRed            0xFF4500]  [OrangeRed            0xFF4500]
bucket 49: [DarkOliveGreen       0x556B2F]  [DarkOliveGreen       0x556B2F]
colors (提取/插入操作后):
size: 28  bucket_count: 64  load_factor:  0.4375
bucket  2: [BlueViolet           0x8A2BE2]
bucket  4: [Gray                 0x808080]
bucket  8: [Maroon               0x800000]  [Maroon               0x800000]
bucket 12: [LIGHTSALMON          0xFFA07A]  [LIGHTSALMON          0xFFA07A]
[LIGHTSALMON          0xFFA07A]  [LIGHTSALMON          0xFFA07A]
[MidnightBlue         0x191970]  [DarkOrchid           0x9932CC]
bucket 15: [LavenderBlush        0xFFF0F5]  [LavenderBlush        0xFFF0F5]
[DimGray              0x696969]  [DimGray              0x696969]
bucket 24: [YellowGreen          0x9ACD32]  [YellowGreen          0x9ACD32]
bucket 27: [SeaGreen             0x2E8B57]  [SeaGreen             0x2E8B57]
bucket 30: [Tan                  0xD2B48C]
bucket 33: [AliceBlue            0xF0F8FF]  [AliceBlue            0xF0F8FF]
bucket 35: [Cyan                 0x00FFFF]  [Cyan                 0x00FFFF]
bucket 37: [Plum                 0xDDA0DD]
bucket 44: [OrangeRed            0xFF4500]  [OrangeRed            0xFF4500]
bucket 49: [DARKOLIVEGREEN       0x556B2F]  [DARKOLIVEGREEN       0x556B2F]
```

## 使用 std::unordered_map

接下来要深入研究的无序关联容器是 `std::unordered_map`。与你在第 7 章学过的（有序）关联容器 `std::map` 类似，`std::unordered_map` 也存储键值对（或键-数据对）。`std::unordered_map` 和 `std::unordered_set` 之间的相似点包括：

*   `std::unordered_map<Key, T>` 的元素通过哈希函数和哈希表来维护，其概念模型与图 8-1 所示类似。

*   哈希函数应用于 `Key`；值组件 `T` 不影响元素在哈希表中的位置。

*   `std::unordered_map` 类支持前向迭代器。

*   `std::unordered_map<Key, T>` 元素的键不可更改。若要修改元素的键，必须提取旧的键值对并插入新的键值对。`std::unordered_map<Key, T>` 元素的值组件可以在原地修改。

`std::unordered_map` 的公共接口与你学过的 `std::map` 非常相似。

清单 8-3-1-1 展示了文件 `Ch08_03.h` 的源代码。该文件中值得关注的两个项目是 `uno_map_t` 和 `uno_map_hf_t` 的别名定义。请注意，这两个别名都定义了使用 `std::strings` 作为键和值的 `std::unordered_map` 容器。后一个别名还指定了一个自定义哈希函数，该函数需要一个 `std::string` 类型的参数。

## 清单 8-3-1-1
### 示例 Ch08_03 – Ch08_03.h
```cpp
//-------------------------------------------------------------------------
// Ch08_03.h
//-------------------------------------------------------------------------
#ifndef CH08_03_H_
#define CH08_03_H_
#include 
#include 
#include "Common.h"
// 示例 Ch08_03 的类型别名
using uno_map_t = std::unordered_map;
using uno_map_hf_t = std::unordered_map;
// Ch08_03_ex.cpp
extern void Ch08_03_ex();
// Ch08_03_misc.cpp
uno_map_t get_airports(int id);
void get_airports(uno_map_hf_t& map, int id);
void print_buckets(const char* msg, const uno_map_hf_t& map);
#endif
```

清单 8-3-1-2 展示了 `Ch08_03_misc.cpp` 的源代码。该文件包含两个重载的 `get_airports()` 函数，用于执行 `std::unordered_map` 的初始化。请注意，每个键值对都由一个机场代码和机场名称组成。此外，`get_airports()` 的整数参数用于选择一组机场。函数 `print_buckets()` 用于打印 `uno_map_hf_t` 映射中的机场代码。

## 清单 8-3-1-2
### 示例 Ch08_03 – Ch08_03_misc.cpp
```cpp
//-------------------------------------------------------------------------
// Ch08_03_misc.cpp
//-------------------------------------------------------------------------
#include 
#include 
#include 
#include 
#include 
#include "Ch08_03.h"
uno_map_t get_airports(int id)
{
uno_map_t map;
if (id == 1)
{
map.emplace("ABQ", "Albuquerque International");
map.emplace("BWI", "Baltimore/Washington International");
map.emplace("BOS", "Logan International");
map.emplace("CLT", "Charlotte Douglas International");
map.emplace("DEN", "Denver International");
map.emplace("DFW", "Dallas Fort Worth International");
map.emplace("DSM", "Des Moines International");
map.emplace("DTS", "Detroit Metro Wayne County");
}
else
{
map.emplace("FAI", "Fairbanks International");
map.emplace("ITO", "Hilo International");
map.emplace("LAX", "Los Angeles International");
map.emplace("LGA", "LaGuardia");
map.emplace("MCO", "Orlando International");
map.emplace("ORD", "O'Hare International");
map.emplace("PHX", "Phoenix Sky Harbor International");
map.emplace("SEA", "Seattle-Tacoma International");
}
return map;
}
void get_airports(uno_map_hf_t& map, int id)
{
std::ranges::copy(get_airports(id), std::inserter(map, map.begin()));
}
void print_buckets(const char* msg, const uno_map_hf_t& map)
{
// 打印统计信息
std::println("{:s}", msg);
std::print("size: {} ", map.size());
std::print("bucket_count: {}  ", map.bucket_count());
std::println("load_factor:  {}\n", map.load_factor());
// 打印桶（仅机场代码）
unsigned int add_nl {};
size_t bc = map.bucket_count();
for (size_t i = 0; i < bc; ++i)
{
for (const auto& [key, val] : map.bucket(i))
{
std::string_view s = key.first();
if  ((++add_nl % 2) == 0)
std::println("{:40s}", s);
else
std::print("{:40s}", s);
}
}
if (add_nl % 2 != 0)
std::println("");
}
```

示例函数 `Ch08_03_ex1()` 显示在清单 8-3-1-3 的顶部附近，它使用 `get_airports()` 初始化两个名为 `map1` 和 `map2` 的 `uno_map_t` 容器。初始化之后，表达式 `map2.merge(map1)` 将 `map1` 中的所有元素移动到 `map2`，前提是该元素在 `map2` 中尚不存在。对于当前示例，所有 `map1` 元素都被移动到 `map2`。

# Ch08_03 示例说明

## 示例代码：Ch08_03_ex1()

```cpp
//-------------------------------------------------------------------------
// Ch08_03_ex.cpp
//-------------------------------------------------------------------------
#include 
#include 
#include 
#include 
#include 
#include 
#include 
#include 
#include "Ch08_03.h"
#include "MT.h"
void Ch08_03_ex1()
{
constexpr size_t epl_max {2};
const char* fmt1 = "[{:3s}, ";
const char* fmt2 = "{:³⁵s}] ";
// 初始化无序映射
uno_map_t map1 = get_airports(1);
MT::print_unordered_map("\nmap1 (初始值):\n",
map1, fmt1, fmt2, epl_max);
uno_map_t map2 = get_airports(2);
MT::print_unordered_map("\nmap2 (初始值):\n",
map2, fmt1, fmt2, epl_max);
// 合并映射
map2.merge(map1);
MT::print_unordered_map("\nmap1 (合并后):\n",
map1, fmt1, fmt2, epl_max);
MT::print_unordered_map("\nmap2 (合并后):\n",
map2, fmt1, fmt2, epl_max);
// 插入新元素
map2.insert(std::make_pair("COD", "Yellowstone Regional"));
map2["MHT"] = "Manchester-Boston Regional";
MT::print_unordered_map("\nmap2 (插入后):\n",
map2, fmt1, fmt2, epl_max);
// 在映射中查找键
std::array keys {"LAX", "PIT", "COD", "CHS"};
std::println("\n 在 map2 中查找键");
for (auto key : keys)
{
std::print("key: {:s} - ", key);
if (auto iter = map2.find(key); iter != map2.end())
std::println("{:s}", iter->second);
else
std::println("not found");
}
// 从映射中删除元素
auto pred = [](const auto& elem)
{ auto const& [key, value] = elem; return key[0] == 'D'; };
auto num_erasures = std::erase_if(map2, pred);
std::println("\nnum_erasures = {:d}", num_erasures);
MT::print_unordered_map("\nmap2 (删除后):\n",
map2, fmt1, fmt2, epl_max);
}
清单 8-3-1-3
示例 Ch08_03 – Ch08_03_ex1()
```

### 代码解释

`merge()` 之后的代码块演示了向 `std::unordered_map()` 添加新元素的两种方法。语句 `map2.insert(std::make_pair("COD", "Yellowstone Regional"))` 向 `map2` 中插入一个新的机场键值对。表达式 `map2["MHT"] = "Manchester-Boston Regional"` 也向 `map2` 中插入一个新元素。与 `std::map` 类似，`std::unordered_map` 类重载了 `operator[]`，这便于将其用于新元素插入或访问现有元素，如本例所示。

`Ch08_03_ex1()` 中的下一个代码块包含一个范围 `for` 循环，用于在 `map2` 中搜索机场代码。注意表达式 `iter = map2.find(key)` 的使用；如果 `iter != map2.end()` 为 `true`，则 `key` 存在于 `map2` 中，随后的 `std::println()` 语句利用 `iter->second` 打印机场名称。

`Ch08_03_ex1()` 的最后一个代码块以定义名为 `pred` 的 lambda 表达式开始，如果机场代码的第一个字母等于 `'D'`，则该表达式返回 `true`。下一条语句 `num_erasures = std::erase_if(map2, pred)` 利用全局算法 `std::erase_if()` 从 `map2` 中删除所有机场代码以字母 `'D'` 开头的键值对。请注意，`erase_if()` 返回它从 `map2` 中删除的元素数量。

## 示例代码：Ch08_03_ex2()

```cpp
清单 8-3-2
示例 Ch08_03 – Ch08_03_ex2()
```

```cpp
void Ch08_03_ex2()
{
// 简单的哈希函数
auto hash_func = [](const std::string& s) -> size_t
{
auto c = static_cast(s[0]);
return std::isalpha(c) ? std::toupper(c) - 'A' + 1 : c % 32;
};
// 初始化 map1
constexpr size_t num_buckets {32};
uno_map_hf_t map1(num_buckets, hash_func);
get_airports(map1, 1);
print_buckets("\nmap1 (初始值)", map1);
// 初始化 map2
uno_map_hf_t map2(num_buckets, hash_func);
get_airports(map2, 2);
print_buckets("\nmap2 (初始值)", map2);
// 合并映射
map2.merge(map1);
print_buckets("\nmap2 (合并后)", map2);
// 使用关系运算符（仅定义了 operator==）
auto map3 {map2};
std::println("\nmap2 == map3: {:s}", map2 == map3);
std::println("map2 != map3: {:s}", map2 != map3);
}
```

### 代码解释

下一个代码块 `Ch08_03_ex2()` 实例化了一个名为 `map1` 的 `uno_map_hf_t` 容器。在语句 `uno_map_hf_t map1(num_buckets, hash_func)` 中，构造函数参数 `num_buckets` 指定了哈希表的最小桶数，而 `hash_func` 则取代了容器的默认哈希函数。`map2` 的实例化紧随 `map1` 之后，并使用了相同的编程结构。如果提前查看结果部分，请注意每个元素的桶编号都如预期地对应于其机场代码的第一个字母。在执行 `map2.merge(map1)` 之后也是如此。`Ch08_03_ex2()` 中的最后一个代码块演示了 `operator==` 的使用。这是为 `std::unordered_map` 和所有其他无序关联容器定义的唯一关系运算符（从 C++20 开始，`operator!=` 由 `operator==` 合成）。

## 示例函数：Ch08_03_ex3()

示例函数 `Ch08_03_ex3()` 显示在清单 8-3-3 中，它重点介绍了成员函数 `std::unordered_map::insert_range()` (C++23) 的使用。表达式 `map1.insert_range(map2)` 将 `map2` 中的元素副本插入到 `map1` 中。在使用 `insert_range()` 或任何其他插入函数时，务必记住元素插入可能会触发重新哈希操作，这将使所有现有的迭代器失效。

### 清单 8-3-3
示例 Ch08_03 – `Ch08_03_ex3()`

```cpp
void Ch08_03_ex3()
{
constexpr size_t epl_max {2};
const char* fmt1 = "[{:3s}, ";
const char* fmt2 = "{:³⁵s}] ";
// 初始化无序映射
uno_map_t map1 = get_airports(1);
uno_map_t map2 = get_airports(2);
// 使用 insert_range，将 map2 中的元素复制到 map1
#ifdef __cpp_lib_containers_ranges
map1.insert_range(map2);
#else
map1.insert(map2.begin(), map2.end());
#endif
MT::print_unordered_map("\nmap1 (insert_range 之后):\n",
map1, fmt1, fmt2, epl_max);
// 修改 map1 每个键值对的值部分
const std::string str1 = "International";
const std::string str2 = "Intl.";
for (auto iter = map1.begin(); iter != map1.end(); ++iter)
{
// iter->first 指向键（机场代码）
// iter->second 指向值（机场名称）
auto pos = iter->second.find(str1);
if (pos != std::string::npos)
{
// 使用 replace_with_ranges (C++23) 将 str1 替换为 str2
auto iter_b = iter->second.begin() + pos;
auto iter_e = iter_b + str1.size();
#ifdef __cpp_lib_containers_ranges
iter->second.replace_with_range(iter_b, iter_e, str2);
#else
iter->second.replace(iter_b, iter_e, str2.begin(), str2.end());
#endif
}
}
MT::print_unordered_map("\nmap1 (replace_with_ranges 之后):\n",
map1, fmt1, fmt2, epl_max);
}
```

`Ch08_03_ex3()` 中的最后一个代码块演示了使用迭代器遍历 `uno_map_t` 类型的容器。`uno_map_t` 迭代器本质上指向一个 `std::pair<std::string, std::string>` 类型的对象。`for` 循环中的代码将机场名称（`iter->second`）中出现的每个子字符串 `str1` 替换为 `str2`。回想一下，`std::unordered_map` 的数据值可以就地修改。另外，请注意使用了 `std::string::replace_with_range()` (C++23)。在当前示例中，执行此函数会将 [`iter_b`, `iter_e`) 之间的字符替换为 [`str2.begin()`, `str2.end()`) 中的字符。以下是示例 Ch08_03 的结果：

# 示例 Ch08_03 的结果

## Ch08_03_ex1()

**map1 (初始值):**
[ABQ,      Albuquerque International     ] [BOS,         Logan International        ]
[BWI, Baltimore/Washington International ] [CLT,   Charlotte Douglas International  ]
[DEN,        Denver International        ] [DFW,   Dallas Fort Worth International  ]
[DSM,      Des Moines International      ] [DTS,     Detroit Metro Wayne County     ]

**map2 (初始值):**
[FAI,       Fairbanks International      ] [ITO,         Hilo International         ]
[LAX,      Los Angeles International     ] [LGA,              LaGuardia             ]
[MCO,        Orlando International       ] [ORD,        O'Hare International        ]
[PHX,  Phoenix Sky Harbor International  ] [SEA,    Seattle-Tacoma International    ]

**map1 (合并之后):**
*(空)*

**map2 (合并之后):**
[ABQ,      Albuquerque International     ] [BOS,         Logan International        ]
[BWI, Baltimore/Washington International ] [CLT,   Charlotte Douglas International  ]
[DEN,        Denver International        ] [DFW,   Dallas Fort Worth International  ]
[DSM,      Des Moines International      ] [DTS,     Detroit Metro Wayne County     ]
[FAI,       Fairbanks International      ] [ITO,         Hilo International         ]
[LAX,      Los Angeles International     ] [LGA,              LaGuardia             ]
[MCO,        Orlando International       ] [ORD,        O'Hare International        ]
[PHX,  Phoenix Sky Harbor International  ] [SEA,    Seattle-Tacoma International    ]

**map2 (插入之后):**
[ABQ,      Albuquerque International     ] [BOS,         Logan International        ]
[BWI, Baltimore/Washington International ] [CLT,   Charlotte Douglas International  ]
[COD,        Yellowstone Regional        ] [DEN,        Denver International        ]
[DFW,   Dallas Fort Worth International  ] [DSM,      Des Moines International      ]
[DTS,     Detroit Metro Wayne County     ] [FAI,       Fairbanks International      ]
[ITO,         Hilo International         ] [LAX,      Los Angeles International     ]
[LGA,              LaGuardia             ] [MCO,        Orlando International       ]
[MHT,     Manchester-Boston Regional     ] [ORD,        O'Hare International        ]
[PHX,  Phoenix Sky Harbor International  ] [SEA,    Seattle-Tacoma International    ]

在 `map2` 中查找键
键: `LAX` - Los Angeles International
键: `PIT` - 未找到
键: `COD` - Yellowstone Regional
键: `CHS` - 未找到
`num_erasures` = 4

**map2 (删除之后):**
[ABQ,      Albuquerque International     ] [BOS,         Logan International        ]
[BWI, Baltimore/Washington International ] [CLT,   Charlotte Douglas International  ]
[COD,        Yellowstone Regional        ] [FAI,       Fairbanks International      ]
[ITO,         Hilo International         ] [LAX,      Los Angeles International     ]
[LGA,              LaGuardia             ] [MCO,        Orlando International       ]
[MHT,     Manchester-Boston Regional     ] [ORD,        O'Hare International        ]
[PHX,  Phoenix Sky Harbor International  ] [SEA,    Seattle-Tacoma International    ]

## Ch08_03_ex2()

**map1 (初始值)**
大小: 8 桶数: 32  负载因子:  0.25
桶  1: ABQ                          桶  2: BOS BWI
桶  3: CLT                          桶  4: DFW DEN DTS DSM

**map2 (初始值)**
大小: 8 桶数: 32  负载因子:  0.25
桶  6: FAI                          桶  9: ITO
桶 12: LGA LAX                      桶 13: MCO
桶 15: ORD                          桶 16: PHX
桶 19: SEA

**map2 (合并之后)**
大小: 16 桶数: 32  负载因子:  0.5
桶  1: ABQ                          桶  2: BWI BOS
桶  3: CLT                          桶  4: DSM DTS DEN DFW
桶  6: FAI                          桶  9: ITO
桶 12: LGA LAX                      桶 13: MCO
桶 15: ORD                          桶 16: PHX
桶 19: SEA
`map2 == map3`: true
`map2 != map3`: false

## Ch08_03_ex3()

**map1 (insert_range 之后):**
[ABQ,      Albuquerque International     ] [BOS,         Logan International        ]
[BWI, Baltimore/Washington International ] [CLT,   Charlotte Douglas International  ]
[DEN,        Denver International        ] [DFW,   Dallas Fort Worth International  ]
[DSM,      Des Moines International      ] [DTS,     Detroit Metro Wayne County     ]
[FAI,       Fairbanks International      ] [ITO,         Hilo International         ]
[LAX,      Los Angeles International     ] [LGA,              LaGuardia             ]
[MCO,        Orlando International       ] [ORD,        O'Hare International        ]
[PHX,  Phoenix Sky Harbor International  ] [SEA,    Seattle-Tacoma International    ]

**map1 (replace_with_ranges 之后):**
[ABQ,          Albuquerque Intl.         ] [BOS,             Logan Intl.            ]
[BWI,     Baltimore/Washington Intl.     ] [CLT,       Charlotte Douglas Intl.      ]
[DEN,            Denver Intl.            ] [DFW,       Dallas Fort Worth Intl.      ]
[DSM,          Des Moines Intl.          ] [DTS,     Detroit Metro Wayne County     ]
[FAI,           Fairbanks Intl.          ] [ITO,             Hilo Intl.             ]
[LAX,          Los Angeles Intl.         ] [LGA,              LaGuardia             ]
[MCO,            Orlando Intl.           ] [ORD,            O'Hare Intl.            ]
[PHX,      Phoenix Sky Harbor Intl.      ] [SEA,        Seattle-Tacoma Intl.        ]

## 使用 `std::unordered_multimap`

`std::unordered_multimap` 容器复制了 `std::unordered_map` 的功能，但支持多个元素拥有相同的键。下一个示例名为 `Ch08_04`，演示了 `std::unordered_multimap` 的基础知识。清单 8-4-1-1 展示了头文件 `Ch08_04.h` 的源代码。该文件首先定义了一个名为 `Airport` 的简单结构体，其中包含一些与机场相关的数据成员。接下来是别名 `uno_mmap_t = std::unordered_multimap` 的定义。请注意，此容器类类型使用的键类型为 `std::string_view`。实际的键值将是两个字母的国家代码。

```
//-------------------------------------------------------------------------
// Ch08_04.h
//-------------------------------------------------------------------------
#ifndef CH08_04_H_
#define CH08_04_H_
#include 
#include 
#include 
#include "Common.h"
struct Airport
{
std::string_view IataCode {};
double Latitude {};
double Longitude {};
std::string City {};
};
// unordered_multimap
using uno_mmap_t = std::unordered_multimap;
// Ch08_04_ex.cpp
extern void Ch08_04_ex();
// Ch08_04_misc.cpp
extern uno_mmap_t get_airports();
extern void print_buckets(const char* msg, const uno_mmap_t& airports);
#endif
```

清单 8-4-1-1
示例 Ch08_04 – `Ch08_04.h`

清单 8-4-1-2 展示了函数 `get_airport()` 和 `print_buckets()` 的源代码。前者使用一系列 `emplace()` 调用来构建一个机场的 `uno_mmap_t`，而后者则打印其桶（bucket）。请注意，`get_airports()` 中使用的地理坐标仅用于说明目的，不适用于实际导航。

```
//-------------------------------------------------------------------------
// Ch08_04_misc.cpp
//-------------------------------------------------------------------------
#include "Ch08_04.h"
uno_mmap_t get_airports()
{
// 使用国家代码作为键创建无序多重映射
uno_mmap_t airports {};
airports.emplace("AU", Airport {"MEL", -37.6733, 144.8433, "Melbourne"});
airports.emplace("AU", Airport {"SYD", -33.9461, 151.1772, "Sydney"});
airports.emplace("CA", Airport {"YYC", 51.1225, -114.0133, "Calgary"});
airports.emplace("CA", Airport {"YVR", 49.1947, -123.1839, "Vancouver"});
airports.emplace("CA", Airport {"YYZ", 53.3100, -113.5794, "Toronto"});
airports.emplace("CN", Airport {"PEK", 40.0725, 116.5975, "Beijing"});
airports.emplace("CN", Airport {"PVG", 31.1433, 121.8053, "Shanghai"});
airports.emplace("CH", Airport {"ZRH", 47.4314, 8.5492, "Zurich"});
airports.emplace("CL", Airport {"SCL", -33.3928, -70.7911, "Santiago"});
airports.emplace("DE", Airport {"BER", 52.3667, 13.5033, "Berlin"});
airports.emplace("DE", Airport {"FRA", 50.0333, 8.5706, "Frankfurt"});
airports.emplace("DE", Airport {"MUN", 48.3539, 11.7861, "Munich"});
airports.emplace("FR", Airport {"CDG", 49.0097, 2.5478, "Paris"});
airports.emplace("FR", Airport {"TLS", 43.6350, 1.3678, "Toulouse"});
airports.emplace("GB", Airport {"GLA", 55.8719, -4.4331, "Glasgow"});
airports.emplace("GB", Airport {"LHR", 51.4775, -0.4614, "London"});
airports.emplace("JP", Airport {"KIX", 34.4306, 135.2303, "Osaka"});
airports.emplace("JP", Airport {"NRT", 35.7653, 140.3856, "Tokyo"});
airports.emplace("NO", Airport {"BGO", 60.2936, 5.2181, "Bergen"});
airports.emplace("NO", Airport {"OSL", 60.2028, 11.0839, "Oslo"});
airports.emplace("SE", Airport {"ARN", 59.5019, 17.9186, "Stockholm"});
airports.emplace("US", Airport {"JFK", 40.6397, -74.0789, "New York"});
airports.emplace("US", Airport {"LAX", 33.9425, -118.4081, "Los Angeles"});
airports.emplace("US", Airport {"ORD", 41.9786, -87.9047, "Chicago"});
return airports;
}
void print_buckets(const char* msg, const uno_mmap_t& airports)
{
// 打印统计信息
std::println("{:s}", msg);
std::print("size: {}  ", airports.size());
std::print("bucket_count: {}  ", airports.bucket_count());
std::println("load_factor: {}\n", airports.load_factor());
// 打印桶
for (size_t i {0}; i second;
std::println("  {:2s} | {:3s} [{:9.4f}, {:9.4f}] {:40s}",
iter->first, ap.IataCode, ap.Latitude, ap.Longitude, ap.City);
}
}
}
std::println("");
}
```

清单 8-4-1-2
示例 Ch08_04 – `Ch08_04_misc.cpp`

## 示例Ch08_04 – `Ch08_04_ex1()`

示例函数 `Ch08_04_ex1()` 如清单 8-4-1-3 所示，其执行首先调用前面描述的 `get_airports()` 和 `print_buckets()`。接下来是数组 `keys_codes` 的声明。该数组包含一系列两个字母的国家代码。在 `for` 循环中，执行 `range = airports.equal_range(key_code)` 返回一对迭代器。如果 `range.first == range.second` 为 `true`，则表示未找到匹配的国家代码。否则，迭代器 [`range.first`, `range.second`) 之间的 `Airport` 对象与当前的 `key_code` 匹配。然后，函数 `Ch08_04_ex1()` 执行第二个 `for` 循环，将城市名称转换为大写。与 `std::unordered_set` 类似，`std::unordered_map` 元素的值组件可以在原地修改。

```
//-------------------------------------------------------------------------
// Ch08_04_ex.cpp
//-------------------------------------------------------------------------
#include <iostream>
#include <string>
#include <format>
#include "Ch08_04.h"
#include "MF.h"
void Ch08_04_ex1()
{
// 创建无序多重映射
uno_mmap_t airports = get_airports();
print_buckets("\nairports (initial values):", airports);
// 搜索机场以匹配国家代码
std::array<std::string, 5> key_codes {"CH", "FR", "NL", "NO", "US"};
for (const auto& key_code : key_codes)
{
auto range = airports.equal_range(key_code);
std::print("\nkey_code: {:s} - match ", key_code);
if (range.first == range.second)
std::println("not found");
else
{
std::println("found");
// 将城市名称改为大写
for (auto iter = range.first; iter != range.second; ++iter)
{
Airport& airport = iter->second;
airport.City = MF::to_upper(airport.City);
std::println("  updating city name: {:s}", airport.City);
}
}
}
print_buckets("\nairports (after city name updates):", airports);
}
清单 8-4-1-3
示例 Ch08_04 – Ch08_04_ex1()
```

### 结果分析

示例 Ch08_04 的结果如下所示。请注意输出中，桶编号 58 包含两个不同国家的机场，并且 `equal_range()` 返回的迭代器对仅跨越与 `key_code "NO"` 匹配的元素。与 `std::unordered_set` 类似，向无序关联容器插入元素时，具有相同键值的元素总是会被放置在同一个桶中，但该桶内的顺序是不保证的。要观察此效果，请在 `get_airports()` 中调换机场 `"BGO"` 和 `"OSL"` 的 `emplace()` 调用顺序，然后执行代码。

```
----- 示例 Ch08_04 的结果 -----
----- Ch08_04_ex1() -----
机场（初始值）：
大小：24  桶数：64  负载因子：0.375
桶 9：
CA | YYC [  51.1225, -114.0133] 卡尔加里
CA | YVR [  49.1947, -123.1839] 温哥华
CA | YYZ [  53.3100, -113.5794] 多伦多
桶 12：
GB | GLA [  55.8719,   -4.4331] 格拉斯哥
GB | LHR [  51.4775,   -0.4614] 伦敦
桶 17：
FR | CDG [  49.0097,    2.5478] 巴黎
FR | TLS [  43.6350,    1.3678] 图卢兹
桶 20：
CN | PEK [  40.0725,  116.5975] 北京
CN | PVG [  31.1433,  121.8053] 上海
桶 23：
JP | KIX [  34.4306,  135.2303] 大阪
JP | NRT [  35.7653,  140.3856] 东京
桶 25：
US | JFK [  40.6397,  -74.0789] 纽约
US | LAX [  33.9425, -118.4081] 洛杉矶
US | ORD [  41.9786,  -87.9047] 芝加哥
桶 27：
AU | MEL [ -37.6733,  144.8433] 墨尔本
AU | SYD [ -33.9461,  151.1772] 悉尼
桶 34：
DE | BER [  52.3667,   13.5033] 柏林
DE | FRA [  50.0333,    8.5706] 法兰克福
DE | MUN [  48.3539,   11.7861] 慕尼黑
桶 37：
SE | ARN [  59.5019,   17.9186] 斯德哥尔摩
桶 46：
CH | ZRH [  47.4314,    8.5492] 苏黎世
桶 58：
NO | BGO [  60.2936,    5.2181] 卑尔根
NO | OSL [  60.2028,   11.0839] 奥斯陆
CL | SCL [ -33.3928,  -70.7911] 圣地亚哥
key_code: CH - 找到匹配
正在更新城市名称：ZURICH
key_code: FR - 找到匹配
正在更新城市名称：PARIS
正在更新城市名称：TOULOUSE
key_code: NL - 未找到匹配
key_code: NO - 找到匹配
正在更新城市名称：BERGEN
正在更新城市名称：OSLO
key_code: US - 找到匹配
正在更新城市名称：NEW YORK
正在更新城市名称：LOS ANGELES
正在更新城市名称：CHICAGO
机场（城市名称更新后）：
大小：24  桶数：64  负载因子：0.375
桶 9：
CA | YYC [  51.1225, -114.0133] 卡尔加里
CA | YVR [  49.1947, -123.1839] 温哥华
CA | YYZ [  53.3100, -113.5794] 多伦多
桶 12：
GB | GLA [  55.8719,   -4.4331] 格拉斯哥
GB | LHR [  51.4775,   -0.4614] 伦敦
桶 17：
FR | CDG [  49.0097,    2.5478] PARIS
FR | TLS [  43.6350,    1.3678] TOULOUSE
桶 20：
CN | PEK [  40.0725,  116.5975] 北京
CN | PVG [  31.1433,  121.8053] 上海
桶 23：
JP | KIX [  34.4306,  135.2303] 大阪
JP | NRT [  35.7653,  140.3856] 东京
桶 25：
US | JFK [  40.6397,  -74.0789] NEW YORK
US | LAX [  33.9425, -118.4081] LOS ANGELES
US | ORD [  41.9786,  -87.9047] CHICAGO
桶 27：
AU | MEL [ -37.6733,  144.8433] 墨尔本
AU | SYD [ -33.9461,  151.1772] 悉尼
桶 34：
DE | BER [  52.3667,   13.5033] 柏林
DE | FRA [  50.0333,    8.5706] 法兰克福
DE | MUN [  48.3539,   11.7861] 慕尼黑
桶 37：
SE | ARN [  59.5019,   17.9186] 斯德哥尔摩
桶 46：
CH | ZRH [  47.4314,    8.5492] ZURICH
桶 58：
NO | BGO [  60.2936,    5.2181] BERGEN
NO | OSL [  60.2028,   11.0839] OSLO
CL | SCL [ -33.3928,  -70.7911] 圣地亚哥
```

## 本章小结

以下是本章的关键学习要点：

*   无序关联容器的元素通过哈希函数和哈希表进行组织。

*   哈希函数将键值映射为固定大小的索引。该索引随后用于选择维护该元素的哈希表桶。
*   哈希函数始终将相同的键值映射到同一个桶。特定桶内元素的顺序是不确定的。
*   负载因子是每个哈希表桶的平均元素数量。最大负载因子是允许的最大负载因子。如果超过最大负载因子，则会触发重哈希操作，该操作会向哈希表添加更多桶并重新排列元素。
*   无序关联容器类 `std::unordered_set` 和 `std::unordered_multiset` 使用哈希函数和哈希表维护键的集合。前者支持唯一键，而后者维护多个具有相同值的键。
*   无序关联容器类 `std::unordered_map` 和 `std::unordered_multimap` 维护键值对的集合。哈希函数应用于键。键值对中的值部分可以就地修改。
*   STL 为基础类型定义了哈希函数。当有合理理由时，无序关联容器也可以配置为使用自定义哈希函数。

脚注 1   2