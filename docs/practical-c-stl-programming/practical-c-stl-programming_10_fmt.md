# 10. 算法 – 第 1 部分

到目前为止，本书中你已经学习了如何使用各种 STL 容器类，包括序列容器、关联容器和无序关联容器。现代 C++ 编程还要求全面理解 STL 算法。本章将开始你对 STL 算法库的学习。在本章中，你将学习如何利用多种基础且实用的 STL 算法，包括：
*   计数算法
*   最小值和最大值算法
*   复制算法
*   移动算法
*   反转算法
*   替换算法
*   移除算法
*   填充算法

本章选用的算法也将为你后续章节学习更高级的算法做好准备。

## 算法入门

STL 算法库是一个庞大的模板函数集合，用于对容器或范围执行操作。STL 算法可分为两个不同的类别。第一类包括由 C++11 标准正式定义的算法。这些算法通常通过一对迭代器指定的元素范围来执行操作。例如，执行 `std::sort(ctr.begin(), ctr.end())` 会对容器 `ctr` 中位于 `ctr.begin()`, `ctr.end()`) 范围内的元素（即 `ctr` 中的所有元素）进行排序。使用迭代器参数的优点在于，可以轻松指定算法应在容器内操作的子范围。缺点是，程序通常希望算法对容器中的全部元素执行操作。为每个算法反复指定 `ctr.begin()` 和 `ctr.end()` 不仅需要大量额外输入，而且容易出错。

第二类 STL 算法包括 C++20 及更高版本的范围（或约束）变体，这些算法定义在命名空间 `std::ranges` 中。这些算法支持将容器名称作为参数使用。例如，`std::ranges::sort(ctr)` 会对容器 `ctr` 中的元素进行排序。在此示例中，参数 `ctr` 是 C++ 中表示 [`ctr.begin()`, `ctr.end()`) 的简写形式。`std::ranges` 中定义的大多数算法还支持包括投影在内的附加功能。这些主题将在第 14 章中介绍。

在阅读本书解释 STL 算法的章节时，请牢记以下几点：
*   某些容器定义了与全局算法执行相同操作的成员函数。例如，要反转 `std::list` 中的元素，可以使用成员函数 `std::list::reverse()` 或全局算法 `std::reverse()`。如果可能，应优先使用容器特定的算法，因为这些函数很可能针对容器的内部数据结构进行了优化。
*   大多数 C++ STL 算法都有多个重载版本。这些重载通常定义了用于修改算法默认行为的参数。本书的源代码示例涵盖了多种 STL 算法用法，但您应始终查阅可靠的 C++ 参考资料（参见附录 B），以了解每个 STL 算法的其他重载选项。
*   STL 算法可能不适用于所有容器类。决定因素通常是算法所需的迭代器类型。例如，`std::sort()` 需要随机访问迭代器，这意味着该算法不能与 `std::list` 或 `std::forward_list` 一起使用。修改容器元素的 STL 算法通常不能用于关联容器或无序关联容器，因为这些容器使用元素的值将其定位在树或哈希表中。
*   定义在命名空间 `std` 和 `std::ranges` 中的全局算法不能用于向容器添加或移除元素。必须使用容器成员函数来执行这些操作。
*   切勿对 STL 算法与自定义编码算法的性能做出任何假设。务必进行基准测试以确认任何声称的性能提升。您将在第 16 章中了解更多相关信息。

## 计数算法

源代码示例 `Ch10_01` 重点展示了几个计数及类计数算法的使用。第一组包括算法 `std::count()`、`std::ranges::count()`、`std::count_if()` 和 `std::ranges::count_if()`。前两个用于计算容器中元素出现的次数，后两个用于计算对用户定义的谓词函数返回 `true` 的元素数量。第二组包括算法 `std::any_of()`、`std::all_of()` 和 `std::none_of()`，以及命名空间 `std::ranges` 中的对应算法。这些算法对容器中的每个元素应用一元谓词，如果谓词对容器中的部分、全部或没有元素返回 `true`，则返回 `true`。

清单 10-1-1 展示了示例函数 `Ch10_01_ex1()` 的源代码，该函数演示了 `std::count()` 的使用。此函数的开头代码块实例化并初始化了 `std::vector<int> vec1`。在下一个代码块中，表达式 `count10 = std::count(vec1.begin(), vec1.end(), 10)` 计算 `vec1` 中等于 `10` 的元素数量。更具体地说，`std::count()` 计算位于 [`vec1.begin()`, `vec1.end()`) 之间等于 `10` 的元素数量。算法 `std::count()` 支持使用容器迭代器子范围。例如，执行 `std::count(vec1.begin() + 2, vec1.end(), 10)` 将跳过 `vec1` 的前两个元素。毫不意外，`std::count()` 使用为元素类型定义的 `operator==` 进行比较。

```cpp
//-------------------------------------------------------------------------
// Ch10_01_ex.cpp
//-------------------------------------------------------------------------
#include 
#include 
#include 
#include 
#include 
#include "Ch10_01.h"
#include "AminoAcid.h"
#include "MT.h"
namespace
{
const std::initializer_list c_Numbers { 10, 20, 30, -10, 40, 50, 80, 10,
50, -60, 10, 80, -90, 10, 80, 90, 60, 120, 90, 80, 60, 10, -20, -70 };
};
void Ch10_01_ex1()
{
const char* fmt = "{:5d}";
constexpr size_t epl_max {12};
// using std::count with std::vector
std::vector vec1 {c_Numbers};
MT::print_ctr("\nvec1:\n", vec1, fmt, epl_max);
auto count10 = std::count(vec1.begin(), vec1.end(), 10);
auto count75 = std::ranges::count(vec1, 75);
std::println("\ncount10: {:d}", count10);
std::println("count70: {:d}", count75);
// using std::count with std::multiset
// (elements ordered in ascending order)
std::multiset mset1 {c_Numbers};
MT::print_ctr("\nmset1:\n", mset1, fmt, epl_max);
auto count40 = std::count(mset1.begin(), mset1.end(), 40);
auto count50 = std::ranges::count(mset1, 50);
std::println("\ncount40: {:d}", count40);
std::println("count80: {:d}", count50);
}
清单 10-1-1
示例 Ch10_01 – Ch10_01_ex1()
```

使用迭代器为 `std::count()` 指定范围的灵活性对于不常用的场景很方便。然而，在绝大多数使用场景中，您希望像 `std::count()` 这样的算法使用所有容器元素来执行操作。`Ch10_01_ex1()` 中的下一条语句 `count75 = std::ranges::count(vec1, 75)` 计算 `vec1` 中等于 `75` 的元素数量。在此表达式中，使用变量名 `vec1` 基本上是范围 [`vec1.begin()`, `vec1.end()`) 的缩写。更重要的是，请注意使用了命名空间 `std::ranges`。如前所述，此命名空间定义了大多数 C++20 之前算法的约束版本。

清单 10-1-1 中的下一个代码块使用了`std::count()`和`std::ranges::count()`来统计`std::multiset<int> mset1`中的匹配元素。这里极其重要的是要认识到，`Ch10_01_ex1()`使用算法`std::count()`和`std::ranges::count()`来统计`std::multiset`中的匹配元素，就像前一个代码块中统计`std::vector`中的匹配元素一样。这是 STL 带来的一个根本性优势，即其算法可以应用于多种容器类型。

如果你提前浏览示例 Ch10_01 的结果部分，你会注意到`MT::print_ctr()`为`vec1`和`mset1`打印了不同的元素顺序。回顾一下，与`std::vector`不同，`std::multiset`会对其元素进行排序，正如第 7 章所解释的那样，当`MT::print_ctr()`使用范围`for`循环（参见`Common/MT.h`）打印指定容器的元素时，这种排序会得到体现。

源代码示例`Ch10_01_ex2()`，如清单 10-1-2 所示，演示了`std::count_if()`和`std::ranges::count_if()`的使用。该函数的开放代码块定义了两个一元谓词，名为`neg_pred()`和`div30_pred()`。如果`x`为负数，前者返回`true`；如果`x`能被 30 整除，后者返回`true`。接下来是`std::deque<int> deq1`的实例化和初始化。

```
void Ch10_01_ex2()
{
const char* fmt = "{:5d}";
constexpr size_t epl_max {12};
// 用于 std::count_if 的谓词
auto neg_pred = [](int x) { return x < 0; };
auto div30_pred = [](int x) { return (x % 30) == 0; };
// 创建并初始化 deq1
std::deque<int> deq1 {c_Numbers};
MT::print_ctr("\ndeq1:\n", deq1, fmt, epl_max);
auto num_neg = std::count_if(deq1.begin(), deq1.end(), neg_pred);
std::println("\nnum_neg: {:d}", num_neg);
// 使用 std::ranges::count_if
auto num_div30 = std::ranges::count_if(deq1, div30_pred);
std::println("num_div30: {:d}", num_div30);
}
```

清单 10-1-2
示例 Ch10_01 – Ch10_01_ex2()

在定义了谓词`neg_pred()`和`div30_pred()`之后，`Ch10_01_ex2()`使用`std::count_if(deq1.begin(), deq1.end(), neg_pred)`来统计`deq1`中负值的数量。与`std::count()`类似，算法`std::count_if()`可以使用迭代器子范围来执行其操作（例如，`std::count_if(deq1.begin() + 2, deq1.end() - 1, neg_pred)`）。下一个代码块利用`std::ranges::count_if(deq1, div30_pred)`来统计`deq1`中能被 30 整除的元素数量。

到目前为止展示的 STL 算法示例已应用于各种包含`int`类型元素的容器。实际应用通常包含许多用户定义的类。下一个示例函数`Ch10_01_ex3()`使用了一个名为`AminoAcid`的用户定义类。

氨基酸是蛋白质的构建模块。从化学角度讲，一个氨基酸包含一个氨基（氮和氢）、一个中心α-碳原子和一个羧基（碳、氧和氢）。连接到中心α-碳原子上的是一条由其他元素（氢、碳、氮、氧和硫）组成的侧链，这些元素将不同的氨基酸区分开来。图 10-1 描绘了氨基酸的一般形式。人类基因组直接编码了 20 种标准氨基酸。每种标准氨基酸由一个官方名称、一个单字母代码和一个三字母代码标识。例如，氨基酸甘氨酸在科学文献中可通过其名称以及单字母和三字母代码（分别为 G 和 Gly）来识别。

![](img/620057_1_En_10_Fig1_HTML.jpg)

图 10-1

氨基酸的一般形式

清单 10-1-3-1 展示了类`AminoAcid`定义的源代码。该类在`Ch10_01_ex3()`中使用，也将在后续章节中使用。在文件`AminoAcid.h`的底部是类的属性。请注意，每个`AminoAcid`实例都包含属性`m_Name`、`m_Code1`和`m_Code3`，它们分别对应氨基酸的名称及其两个代码。其他`AminoAcid`属性包括分子质量`m_MolMass`和侧链（极性）类型`m_SideChain`。注意，`enum AminoAcid::SC`定义了有效的侧链类型。类`AminoAcid`包含`m_MolarMass`和`m_SideChain`，是作为表征氨基酸的众多化学性质（包括定性和定量）的代表性示例而选择的。

```
//-------------------------------------------------------------------------
// AminoAcid.h
//-------------------------------------------------------------------------
#ifndef AMINIO_ACID_H_
#define AMINIO_ACID_H_
#include <algorithm>
#include <format>
#include <optional>
#include <string>
#include <tuple>
#include <vector>
// AA 元组
using AaTuple = std::tuple<char, std::string>;
class AminoAcid
{
friend struct std::formatter<AminoAcid>;
static constexpr unsigned int s_RngSeedDefault {1001};
public:
// 氨基酸侧链类型
enum class SC : unsigned int
{ Unknown, Acidic, Basic, NonPolar, UnchargedPolar };
static constexpr char BadCode1 {'?'};
static constexpr const char* BadCode3 = "???";
// 构造函数
AminoAcid() = default;
explicit AminoAcid(const char* name, char code1, const char* code3,
double mol_mass, SC side_chain) : m_Name {name}, m_Code1 {code1}, m_Code3 {code3},
m_MolMass {mol_mass}, m_SideChain {side_chain} {};
// 访问器
const std::string& Name() const { return m_Name; }
char Code1() const { return m_Code1; }
std::string Code3() const { return m_Code3; }
double MolMass() const { return m_MolMass; }
SC SideChain() const { return m_SideChain; }
// 运算符
friend auto operator<=>(const AminoAcid& aa1, const AminoAcid& aa2)
{ return aa1.m_Name <=> aa2.m_Name; }
friend bool operator==(const AminoAcid& aa1, const AminoAcid& aa2)
{ return aa1.m_Name == aa2.m_Name; }
// 辅助函数（参见 AminoAcid.cpp）
static std::optional<AminoAcid> find(char code1);
static std::optional<AminoAcid> find(const std::string& code3);
static bool is_valid(char code1);
static bool is_valid(const std::string& code3);
static char to_code1(const std::string& code3);
static std::string to_code3(char code1);
static std::string to_string(SC side_chain, bool short_text = true);
// 向量生成器（参见 AminoAcid.cpp）
static std::vector<AminoAcid> get_vector_all();
static std::vector<char> get_vector_all_code1();
static std::vector<std::string> get_vector_all_code3();
static std::vector<double> get_vector_all_mol_mass();
static std::vector<std::string> get_vector_all_name();
static std::vector<char> get_vector_random_code1(size_t num_aa,
unsigned int rng_seed = s_RngSeedDefault);
static std::vector<std::string> get_vector_random_code3(size_t num_aa,
unsigned int rng_seed = s_RngSeedDefault);
static std::vector<AaTuple> get_vector_tuple();
private:
std::string to_str() const;
std::string m_Name {};              // 全名
char m_Code1 {};                    // 单字母代码
std::string m_Code3 {};             // 三字母代码
double m_MolMass {};                // 分子质量 (g/mol)
SC m_SideChain {SC::Unknown};       // 侧链类型
};
// 类 AminoAcid 格式化器
template <> struct std::formatter<AminoAcid> : std::formatter<std::string>
{
constexpr auto parse(std::format_parse_context& fpc)
{ return fpc.begin(); }
auto format(const AminoAcid& aa, std::format_context& fc) const
{ return std::format_to(fc.out(), "{:s}", aa.to_str()); }
};
#endif
```

清单 10-1-3-1
示例 Ch10_01 – AminoAcid.h

请注意，在清单 10-1-3-1 中，类`AminoAcid`在执行`operator<=>`和`operator==`时会比较属性`m_Name`。运算符之后是一系列辅助函数和向量生成器函数的声明。稍后将对此进行详细介绍。

清单 10-1-3-2 展示了类 `AminoAcid` 的定义。目前，请留意以下内容。在文件 `AminoAcid.cpp` 顶部附近，有一个匿名命名空间，其中定义了一个包含 20 种标准氨基酸的 `std::vector<AminoAcid>`。在清单大约中间位置，定义了一系列以 `get_vector_` 为前缀的函数。这些函数中的每一个都构建了一个包含氨基酸属性的 `std::vector`。清单 10-1-3-2 中的最后一个函数 `AminoAcid::to_str()`，由类 `AminoAcid` 的格式化器调用，用于创建一个包含 `AminoAcid` 属性的 `std::string`。

# AminoAcid.cpp

## 清单 10-1-3-2 示例 Ch10_01 – AminoAcid.cpp

```cpp
//-------------------------------------------------------------------------
// AminoAcid.cpp
//-------------------------------------------------------------------------
#include 
#include 
#include 
#include 
#include "AminoAcid.h"
using SC = AminoAcid::SC;
namespace
{
// 标准氨基酸
const std::vector c_AminoAcids
{
AminoAcid {"Alanine",       'A', "Ala",  89.094, SC::NonPolar},
AminoAcid {"Arginine",      'R', "Arg", 174.203, SC::Basic},
AminoAcid {"Asparagine",    'N', "Asn", 132.119, SC::UnchargedPolar},
AminoAcid {"AsparticAcid",  'D', "Asp", 133.104, SC::Acidic},
AminoAcid {"Cysteine",      'C', "Cys", 121.154, SC::NonPolar},
AminoAcid {"Glutamine",     'Q', "Gln", 146.146, SC::UnchargedPolar},
AminoAcid {"GlutamicAcid",  'E', "Glu", 147.131, SC::Acidic},
AminoAcid {"Glycine",       'G', "Gly",  75.067, SC::NonPolar},
AminoAcid {"Histidine",     'H', "His", 155.156, SC::Basic},
AminoAcid {"IsoLeucine",    'I', "Ile", 131.175, SC::NonPolar},
AminoAcid {"Leucine",       'L', "Leu", 131.175, SC::NonPolar},
AminoAcid {"Lysine",        'K', "Lys", 146.189, SC::Basic},
AminoAcid {"Methionine",    'M', "Met", 149.208, SC::NonPolar},
AminoAcid {"Phenylalanine", 'F', "Phe", 165.192, SC::NonPolar},
AminoAcid {"Proline",       'P', "Pro", 115.132, SC::NonPolar},
AminoAcid {"Serine",        'S', "Ser", 105.093, SC::UnchargedPolar},
AminoAcid {"Threonine",     'T', "Thr", 119.119, SC::UnchargedPolar},
AminoAcid {"Tryptophan",    'W', "Trp", 204.228, SC::NonPolar},
AminoAcid {"Tyrosine",      'Y', "Tyr", 181.191, SC::UnchargedPolar},
AminoAcid {"Valine",        'V', "Val", 117.148, SC::NonPolar},
};
};
// 辅助函数
std::optional AminoAcid::find(char code1)
{
auto pred = code1 { return aa.Code1() == code1; };
auto iter = std::ranges::find_if(c_AminoAcids, pred);
return (iter != c_AminoAcids.end()) ? std::optional(*iter) : std::nullopt;
}
std::optional AminoAcid::find(const std::string& code3)
{
auto pred = code3 { return aa.Code3() == code3; };
auto iter = std::ranges::find_if(c_AminoAcids, pred);
return (iter != c_AminoAcids.end()) ? std::optional(*iter) : std::nullopt;
}
bool AminoAcid::is_valid(char code1)
{
std::optional aa = AminoAcid::find(code1);
return aa.has_value();
}
bool AminoAcid::is_valid(const std::string& code3)
{
std::optional aa = AminoAcid::find(code3);
return aa.has_value();
}
char AminoAcid::to_code1(const std::string& code3)
{
std::optional aa = AminoAcid::find(code3);
return aa.has_value() ? aa.value().Code1() : AminoAcid::BadCode1;
}
std::string AminoAcid::to_code3(char code1)
{
std::optional aa = AminoAcid::find(code1);
return aa.has_value() ? aa.value().Code3() : AminoAcid::BadCode3;
}
std::string AminoAcid::to_string(SC side_chain, bool short_text)
{
switch (side_chain)
{
case SC::Acidic:
return (short_text) ? "A " : "Acidic";
case SC::Basic:
return (short_text) ? "B " : "Basic";
case SC::NonPolar:
return (short_text) ? "NP" : "NonPolar";
case SC::UnchargedPolar:
return (short_text) ? "UP" : "UnchargedPolar";
default:
return (short_text) ? "??" : "?????";
}
}
// 向量生成器
std::vector AminoAcid::get_vector_all()
{
return c_AminoAcids;
}
std::vector AminoAcid::get_vector_all_code1()
{
std::vector amino_acids {};
for (const AminoAcid& aa : c_AminoAcids)
amino_acids.push_back(aa.Code1());
return amino_acids;
}
std::vector AminoAcid::get_vector_all_code3()
{
std::vector amino_acids {};
for (const AminoAcid& aa : c_AminoAcids)
amino_acids.push_back(aa.Code3());
return amino_acids;
}
std::vector AminoAcid::get_vector_all_mol_mass()
{
std::vector amino_acids {};
for (const AminoAcid& aa : c_AminoAcids)
amino_acids.push_back(aa.MolMass());
return amino_acids;
}
std::vector AminoAcid::get_vector_all_name()
{
std::vector amino_acids {};
for (const AminoAcid& aa : c_AminoAcids)
amino_acids.push_back(aa.Name());
return amino_acids;
}
std::vector AminoAcid::get_vector_random_code1(size_t num_aa,
unsigned int rng_seed)
{
const int dist_max = static_cast(c_AminoAcids.size() - 1);
std::mt19937 rng {rng_seed};
std::uniform_int_distribution dist {0, dist_max};
std::vector amino_acids(num_aa);
for (size_t i = 0; i < num_aa; ++i)
{
int idx = dist(rng);
amino_acids[i] = c_AminoAcids[idx].Code1();
}
return amino_acids;
}
std::vector AminoAcid::get_vector_random_code3(size_t num_aa,
unsigned int rng_seed)
{
std::vector amino_acids1 = get_vector_random_code1(num_aa, rng_seed);
std::vector amino_acids3{};
for (auto aa_code1 : amino_acids1)
amino_acids3.push_back(to_code3(aa_code1));
return amino_acids3;
}
std::vector AminoAcid::get_vector_tuple()
{
std::vector aa_vec {};
for (const AminoAcid& aa : c_AminoAcids)
{
aa_vec.emplace_back(std::make_tuple(aa.m_Code3, aa.m_Name, aa.m_Code1,
aa.m_MolMass));
}
return aa_vec;
}
// 私有成员函数
std::string AminoAcid::to_str() const
{
std::string s {};
std::format_to(std::back_inserter(s), "[{:<16s}", m_Name);
std::format_to(std::back_inserter(s), "{:c}|", m_Code1);
std::format_to(std::back_inserter(s), "{:3s}|", m_Code3);
std::format_to(std::back_inserter(s), "{:7.3f}|", m_MolMass);
std::format_to(std::back_inserter(s), "{:2s}]", to_string(m_SideChain));
return s;
}
```

源代码示例 `Ch10_01_ex3()`（如清单 10-1-3-3 所示）演示了 `std::ranges::any_of()`、`std::ranges::all_of()` 和 `std::ranges::none_of()` 的用法。`Ch10_01_ex3()` 中的第一条语句调用了 `AminoAcid::get_vector_all()`。^(³¹) 该函数的返回值是一个包含全部 20 种标准氨基酸的 `std::vector<AminoAcid>`。此结果用于初始化 `vec1`。接下来是一个名为 `mm_vals` 的 C 风格数组，其中包含三个分子质量值。

```
void Ch10_01_ex3()
{
// 初始化完整氨基酸的向量
std::vector vec1 {AminoAcid::get_vector_all()};
MT::print_ctr("\nvec1:\n", vec1, "{}  ", 2);
// 使用 std::any_of, std::all_of, std::none_of
const double mol_mass_vals[] {75.0, 150.0, 250.0};
for (auto mol_mass : mol_mass_vals)
{
auto pred_mm = mol_mass
{ return aa.MolMass() >= mol_mass; };
// 使用 std::any_of, std::all_of, std::none_of
bool b_any_of = std::ranges::any_of(vec1, pred_mm);
bool b_all_of = std::ranges::all_of(vec1, pred_mm);
bool b_none_of = std::ranges::none_of(vec1, pred_mm);
std::println("\nMolMass >= {:.2f})", mol_mass);
std::println("b_any_of:  {:s}", b_any_of);
std::println("b_all_of:  {:s}", b_all_of);
std::println("b_none_of: {:s}", b_none_of);
}
}
```

清单 10-1-3-3 示例 `Ch10_01` – `Ch10_01_ex3()`

在 `Ch10_01_ex3()` 的 `for` 循环内部，定义了一个名为 `pred_mm()` 的一元 lambda 表达式。如果 `aa.MolMass()` 大于捕获的值 `mol_mass`，则该表达式返回 `true`。`for` 循环中的后续三条语句使用了 lambda `pred_mm`。执行 `std::ranges::any_of(vec1, pred_mm)` 时，如果 `vec1` 中至少有一个 `AminoAcid` 对象使谓词 `pred_mm()` 为 `true`，则返回 `true`。下一条语句 `std::ranges::all_of(vec1, pred_mm)` 在 `vec1` 中所有元素都使 `pred_mm()` 为 `true` 时返回 `true`。最后，语句 `std::ranges::none_of(vec1, pred_mm)` 在 `vec1` 中没有元素使 `pred_mm()` 为 `true` 时返回 `true`。

`Ch10_01_ex3()` 中演示的这些函数在 C++20 之前的对应函数名为 `std::any_of()`、`std::all_of()` 和 `std::none_of()`。这些函数使用提供的迭代器参数（例如 `vec1.begin()` 和 `vec1.end()`）执行各自的操作。以下是示例 `Ch10_01` 的结果：

```
----- Results for example Ch10_01 -----
----- Ch10_01_ex1() -----
vec1:
10   20   30  -10   40   50   80   10   50  -60   10   80
-90   10   80   90   60  120   90   80   60   10  -20  -70
count10: 5
count70: 0
mset1:
-90  -70  -60  -20  -10   10   10   10   10   10   20   30
40   50   50   60   60   80   80   80   80   90   90  120
count40: 1
count80: 2
----- Ch10_01_ex2() -----
deq1:
10   20   30  -10   40   50   80   10   50  -60   10   80
-90   10   80   90   60  120   90   80   60   10  -20  -70
num_neg: 5
num_div30: 8
----- Ch10_01_ex3() -----
vec1:
[Alanine         A|Ala| 89.094|NP]  [Arginine        R|Arg|174.203|B ]
[Asparagine      N|Asn|132.119|UP]  [AsparticAcid    D|Asp|133.104|A ]
[Cysteine        C|Cys|121.154|NP]  [Glutamine       Q|Gln|146.146|UP]
[GlutamicAcid    E|Glu|147.131|A ]  [Glycine         G|Gly| 75.067|NP]
[Histidine       H|His|155.156|B ]  [IsoLeucine      I|Ile|131.175|NP]
[Leucine         L|Leu|131.175|NP]  [Lysine          K|Lys|146.189|B ]
[Methionine      M|Met|149.208|NP]  [Phenylalanine   F|Phe|165.192|NP]
[Proline         P|Pro|115.132|NP]  [Serine          S|Ser|105.093|UP]
[Threonine       T|Thr|119.119|UP]  [Tryptophan      W|Trp|204.228|NP]
[Tyrosine        Y|Tyr|181.191|UP]  [Valine          V|Val|117.148|NP]
MolMass >= 75.00)
b_any_of:  true
b_all_of:  true
b_none_of: false
MolMass >= 150.00)
b_any_of:  true
b_all_of:  false
b_none_of: false
MolMass >= 250.00)
b_any_of:  false
b_all_of:  false
b_none_of: true
```

## 最小值和最大值算法

在容器中搜索其最小值和/或最大值元素是一项常见的编程任务。STL 提供了几个简洁的算法，可以加速查找最小值和/或最大值元素。清单 10-2-1 展示了示例 `Ch10_02_ex1()` 的源代码。该函数中的第一个代码块使用 `RN::get_vector<double>(20)` 用 20 个随机值初始化 `std::vector<double> vec1`（源代码见 `Common/RN.cpp`）。在下一个代码块中，执行语句 `iter_min1 = std::min_element(vec1.begin(), vec1.end())` 获取指向 `vec1` 中最小元素的迭代器。类似地，执行 `iter_max1 = std::max_element(vec1.begin(), vec1.end())` 返回指向 `vec1` 中最大元素的迭代器。随后的 `std::println()` 调用使用迭代器 `iter_min1` 和 `iter_max1` 打印实际值。

# 示例 Ch10_02 – Ch10_02_ex1()

```cpp
//-------------------------------------------------------------------------
// Ch10_02_ex.cpp
//-------------------------------------------------------------------------
#include 
#include 
#include "Ch10_02.h"
#include "MT.h"
#include "Nut.h"
#include "RN.h"
void Ch10_02_ex1()
{
const char* fmt = "{:7.1f} ";
constexpr size_t epl_max {10};
// 初始化双精度浮点数向量
std::vector vec1 = RN::get_vector(20);
MT::print_ctr("\nvec1:\n", vec1, fmt, epl_max);
// 使用 std::min_element 和 std::max_element
auto iter_min1 = std::min_element(vec1.begin(), vec1.end());
auto iter_max1 = std::max_element(vec1.begin(), vec1.end());
std::println("\n*iter_min1: {:.1f}", *iter_min1);
std::println("*iter_max1: {:.1f}", *iter_max1);
// 使用 std::ranges::min_element 和 std::ranges::max_element
auto iter_min2 = std::ranges::min_element(vec1);
auto iter_max2 = std::ranges::max_element(vec1);
std::println("\n*iter_min2: {:.1f}", *iter_min2);
std::println("*iter_max2: {:.1f}", *iter_max2);
// 使用 std::minmax_element，返回 std::pair
auto [iter_min3, iter_max3] = std::minmax_element(vec1.begin(), vec1.end());
std::println("\n*iter_min3: {:.1f}", *iter_min3);
std::println("*iter_max3: {:.1f}", *iter_max3);
// 使用 std::ranges::minmax_element
// std::ranges::minmax_element 返回 std::ranges::min_max_result
auto [iter_min4, iter_max4] = std::ranges::minmax_element(vec1);
std::println("\n*iter_min4: {:.1f}", *iter_min4);
std::println("*iter_max4: {:.1f}", *iter_max4);
}
```

下一个代码块演示了 `std::ranges::min_element(vec1)` 和 `std::ranges::max_element(vec1)` 的用法。这些函数同样返回指向 `vec1` 中最小和最大元素的迭代器。对于需要同时确定容器中最小和最大元素的场景，可以使用 `std::minmax_element(vec1.begin(), vec1.end())`，如 `Ch10_02_ex1()` 所示。该函数返回一个 `std::pair` 迭代器对。请注意，`Ch10_02_ex1()` 中的代码使用了结构化绑定来从返回的 `std::pair` 中提取两个迭代器。

在 `Ch10_02_ex1()` 的最后一个代码块中，执行语句 `[iter_min4, iter_max4] = std::ranges::minmax_element(vec1)` 返回一个类型为 `std::ranges::min_max_result` 的结构体。这里再次使用了结构化绑定来提取指向最小和最大元素的迭代器。值得在此指出的是，结构体 `std::ranges::min_max_result` 包含两个名为 `min` 和 `max` 的成员。稍后将详细介绍这一点。

# 示例 Ch10_02 – Ch10_02_ex2()

示例函数 `Ch10_02_ex2()`（如清单 10-2-2 所示）展示了使用 `std::vector<Nut>` 类型容器时 `std::ranges::minmax_element()` 的更多用法（类 `Nut` 见清单 5-4-1-1）。`std::ranges::minmax_element()` 以及本节中其他查找最小值/最大值函数所使用的默认比较函数是 `std::less`。对于类 `Nut`，关系运算符比较的是属性 `Nut::m_Name`。

```cpp
void Ch10_02_ex2()
{
const char* fmt = "{}";
constexpr size_t epl_max {1};
// 创建坚果向量
std::vector nuts = Nut::get_vector();
MT::print_ctr(Nut::title_str().c_str(), nuts, fmt, epl_max);
// 使用 std::ranges::minmax_element (operatorName())
std::println("result1.max: {:s}", result1.max->Name());
// 使用 std::ranges::minmax_element (脂肪比较)
auto cmp_fat = [](const Nut& nut1, const Nut& nut2)
{ return nut1.Fat() < nut2.Fat(); };
auto [result2_min, result2_max] = std::ranges::minmax_element(nuts, cmp_fat);
std::println("result2_min: {:s} = {:.4f}",
result2_min->Name(), result2_min->Fat());
std::println("result2_max: {:s} = {:.4f}",
result2_max->Name(), result2_max->Fat());
// 使用 std::ranges::minmax_element (蛋白质比较)
auto cmp_protein = [](const Nut& nut1, const Nut& nut2)
{ return nut1.Protein() < nut2.Protein(); };
auto [result3_min, result3_max] = std::ranges::minmax_element(nuts, cmp_protein);
std::println("result3_min: {:s} = {:.4f}",
result3_min->Name(), result3_min->Protein());
std::println("result3_max: {:s} = {:.4f}",
result3_max->Name(), result3_max->Protein());
}
```

在函数 `Ch10_02_ex2()` 中，执行语句 `result1 = std::ranges::minmax_element(nuts)` 会返回一个 `std::ranges::minmax_element` 结构。如前所述，该结构包含两个名为 `min` 和 `max` 的成员。`min` 和 `max` 元素可以是引用、副本或指向目标容器中元素的迭代器。对于当前示例，`result1.min` 和 `result1.max` 是指向容器 `nuts` 中最小和最大元素的迭代器。

像 `std::ranges::minmax_element()` 这样的最小值和最大值函数定义了接受用户自定义二元比较函数的重载。请注意示例函数 `Ch10_02_ex2()` 中 lambda 表达式 `cmp_fat()` 的定义。该表达式返回 `nut1.Fat() < nut2.Fat()`。执行语句 `[result2_min, result2_max] = std::ranges::minmax_element(nuts, cmp_fat)` 会获得两个迭代器，它们分别指向 `nuts` 中基于脂肪含量的最小和最大元素。^(³²) 在随后的代码块中，lambda 表达式 `cmp_protein()` 被用于查找 `nuts` 中基于蛋白质含量的最小和最大元素。

## C++ STL 数值算法与迭代器

C++ STL 还包含返回数值而非迭代器的最小值和最大值函数。清单 10-2-3 展示了示例 `Ch10_02_ex3()` 的源代码。该函数重点演示了 `std::ranges::min()` 和 `std::ranges::max()` 的使用。在当前示例中，这些函数返回 `double` 类型的数值而非迭代器。函数 `Ch10_02_ex3()` 还演示了 `std::ranges::minmax()` 的使用。执行 `result2 = std::ranges::minmax(vec1)` 后，`result2.min` 和 `result2.max` 包含了 `vec1` 的最小值和最大值。

### 源代码与结果

```cpp
void Ch10_02_ex3()
{
    const char* fmt = "{:7.1f} ";
    constexpr size_t epl_max {10};
    // 初始化双精度浮点数向量
    std::vector vec1 = RN::get_vector(20);
    MT::print_ctr("\nvec1:\n", vec1, fmt, epl_max);
    // 使用 std::ranges::min 和 std::ranges::max
    auto min1 = std::ranges::min(vec1);
    auto max1 = std::ranges::max(vec1);
    std::println("\nmin1: {:.1f}", min1);
    std::println("max1: {:.1f}", max1);
    // 使用 std::ranges::minmax
    auto result2 = std::ranges::minmax(vec1);
    std::println("\nresult.min: {:.1f}", result2.min);
    std::println("result.max: {:.1f}", result2.max);
}
```

清单 10-2-3 示例 `Ch10_02` – `Ch10_02_ex3()`

当容器包含多个相同元素实例时，算法函数 `std::min_element()`、`std::max_element()`、`std::ranges::min_element()` 和 `std::ranges::max_element()` 会返回指向目标容器中该元素首次出现位置的迭代器。如果目标容器或范围为空，这些函数还会返回与 `end()` 匹配的迭代器。以下是 `Ch10_02` 的结果：

```
----- 示例 Ch10_02 的结果 -----
----- Ch10_02_ex1() -----
vec1:
375.0   797.0  951.0  184.0   732.0   780.0  599.0  597.0  157.0  446.0
156.0   100.0   59.0  460.0   867.0   334.0  602.0  143.0  709.0  651.0
*iter_min1: 59.0
*iter_max1: 951.0
*iter_min2: 59.0
*iter_max2: 951.0
*iter_min3: 59.0
*iter_max3: 951.0
*iter_min4: 59.0
*iter_max4: 951.0
----- Ch10_02_ex2() -----
名称                能量(KJ)   能量(Kcal)   碳水化合物     脂肪       蛋白质
========================================================================
[杏仁              2423        579      21.60      49.90      21.20]
[腰果               553        132      30.19      43.85      18.22]
[栗子              820        196      28.00       1.30       1.60]
[榛子            2629        628      16.70      60.75      15.95]
[山核桃               2889        690      13.86      71.97       9.17]
[开心果           2351        562      27.51      45.39      20.27]
[核桃              2738        654      13.71      65.21      15.23]
使用 operator< 的 minmax_element
result1.min: 杏仁
result1.max: 核桃
使用 cmp_fat 的 minmax_element
result2_min: 栗子 = 1.3000
result2_max: 山核桃 = 71.9700
使用 cmp_protein 的 minmax_element
result3_min: 栗子 = 1.6000
result3_max: 杏仁 = 21.2000
----- Ch10_02_ex3() -----
vec1:
375.0   797.0  951.0  184.0   732.0  780.0  599.0  597.0   157.0   446.0
156.0   100.0   59.0  460.0   867.0  334.0  602.0  143.0   709.0   651.0
min1: 59.0
max1: 951.0
result.min: 59.0
result.max: 951.0
```

## 复制算法

大多数应用程序需要将元素从一个容器复制到另一个容器。STL 包含多个简化此任务的算法。清单 10-3-1 展示了示例函数 `Ch10_03_ex1()` 的源代码。该函数的起始代码块初始化了 `std::array<int, 10> arr1`。在下一个代码块中，首先构造了 `std::vector<int> vec1(arr1.size())`。随后的语句 `std::copy(arr1.begin(), arr1.end(), vec1.begin())` 将 `arr1.begin()` 和 `arr1.end()` 之间的所有元素复制到 `vec1.begin()`。使用这种形式的 `std::copy()` 或 `std::ranges::copy()` 时需要格外小心。你*必须*确保目标容器足够大，能够容纳源迭代器指定的所有元素。

```
//-------------------------------------------------------------------------
// Ch10_03_ex.cpp
//-------------------------------------------------------------------------
#include 
#include 
#include 
#include 
#include 
#include 
#include "Ch10_03.h"
#include "MT.h"
#include "Rect.h"
void Ch10_03_ex1()
{
const char* fmt {"{:d} "};
constexpr size_t epl_max {15};
// 创建整数数组
std::array arr1 {10, 20, 30, 40, 50, 60, 70, 80, 90, 100};
MT::print_ctr("\narr1: ", arr1, fmt, epl_max);
// 使用 std::copy - 目标迭代器
std::vector vec1(arr1.size());
std::copy(arr1.begin(), arr1.end(), vec1.begin());
MT::print_ctr("\nvec1: ", vec1, fmt, epl_max);
// 使用 std::copy - std::back_inserter
std::vector vec2 {-10, 0};
std::copy(vec1.begin(), vec1.end(), std::back_inserter(vec2));
MT::print_ctr("\nvec2: ", vec2, fmt, epl_max);
// 使用 std::ranges::copy - 不同数据类型
std::vector vec3 {};
std::ranges::copy(vec2, std::back_inserter(vec3));
MT::print_ctr("\nvec3: ", vec3, "{:.1f} ", epl_max);
// 使用 std::ranges::copy
std::vector vec4(vec3.size());
std::ranges::copy(vec3, vec4.begin());
MT::print_ctr("\nvec4: ", vec4, "{:.1f} ", epl_max);
}
清单 10-3-1
示例 `Ch10_03` – `Ch10_03_ex1()`
```

随后的代码块使用 `std::copy(vec1.begin(), vec1.end(), std::back_inserter(vec2))` 将 `[vec1.begin(), vec1.end())` 中的所有元素复制到 `vec2`。这种形式的 `std::copy()` 相对更安全，因为 `std::back_inserter()` 利用 `std::vector::push_back()` 向 `vec2` 添加新元素。`Ch10_03_ex1()` 中的第三个代码块使用 `std::ranges::copy(vec2, std::back_inserter(vec3))` 将 `vec2` 中的所有元素复制到 `vec3`。请注意，这里的 `std::vector<int> vec2` 和 `std::vector<double> vec3` 是不同类型。复制操作之所以可行，是因为 `int` 类型的值可以安全地转换为 `double`。

下一个示例函数名为 `Ch10_03_ex2()`，重点展示了 `std::copy_if()` 的用法。该示例的代码如清单 10-3-2 所示，以一个匿名命名空间开头，其中包含一个 `Rect` 对象的初始化列表（`Rect` 类参见清单 5-3-2-1）。`Ch10_03_ex2()` 的起始代码块使用此初始化列表实例化了 `std::vector<Rect1> vec1`。接下来是 lambda 表达式 `copy_pred` 的定义，如果 `rect.area()` 在 `[500,000, 4,000,000]` 之间，则返回 `true`。

```
namespace
{
std::initializer_list s_Rects
{
{0, 0, 640, 480},   {0, 0, 800, 600},
{0, 0, 1024, 768}, {0, 0, 1280, 1024},
{0, 0, 1600, 1200}, {0, 0, 1920, 1080},
{0, 0, 3840, 2160}, {0, 0, 7680, 4320},
};
}
void Ch10_03_ex2()
{
const char* fmt {"{} "};
constexpr size_t epl_max {2};
// 初始化 Rect 向量
std::vector vec1 {s_Rects};
MT::print_ctr("\nvec1 (原始值):\n", vec1, fmt, epl_max);
// copy_if 谓词
auto copy_pred = [](const Rect& rect)
{ return rect.area() >= 500'000 && rect.area()  vec2 {};
std::copy_if(vec1.begin(), vec1.end(), std::back_inserter(vec2), copy_pred);
MT::print_ctr("\nvec2 (copy_if 之后):\n", vec2, fmt, epl_max);
// 使用 std::ranges::copy_if
std::vector vec3 {};
std::ranges::copy_if(vec1, std::back_inserter(vec3), copy_pred);
MT::print_ctr("\nvec3 (ranges::copy_if 之后):\n", vec3, fmt, epl_max);
}
清单 10-3-2
示例 `Ch10_03` – `Ch10_03_ex2()`
```

在 `copy_pred()` 定义之后，是语句 `std::copy_if(vec1.begin(), vec1.end(), std::back_inserter(vec2), copy_pred)`。执行此语句时，`copy_pred()` 会应用于 `vec1` 中的每个 `Rect` 元素。如果某个元素的 `copy_pred()` 返回 `true`，则该 `Rect` 元素会被复制到 `vec2`。下一个代码块执行相同的操作，但使用的是 `std::ranges::copy_if()` 而不是 `std::copy_if()`。

清单 10-3-3 中所示的函数 `Ch10_03_ex3()` 演示了 `std::copy_n()` 和 `std::ranges::copy_n()` 的用法。与你之前看到的复制函数不同，`copy_n()` 的变体从指定的源中精确复制 `n` 个元素到目标。请注意，`Ch10_03_ex3()` 使用 `num_elem = std::distance(iter_beg, vec1.end() – 1)` 来计算要复制的任意元素数量。

```
void Ch10_03_ex3()
{
const char* fmt {"{} "};
constexpr size_t epl_max {2};
std::vector vec1 {s_Rects};
MT::print_ctr("\nvec1 (原始值):\n", vec1, fmt, epl_max);
// 计算 iter_beg 和 num_elem 会跳过 vec1 的第一个和最后一个元素
auto iter_beg = vec1.begin() + 1;
auto num_elem = std::distance(iter_beg, vec1.end() - 1);
std::println("\nnum_elem = {}", num_elem);
// 使用 std::copy_n (从指定迭代器开始复制 n 个元素)
std::vector vec2 {};
std::copy_n(iter_beg, num_elem, std::back_inserter(vec2));
MT::print_ctr("\nvec2 (copy_n 之后):\n", vec2, fmt, epl_max);
// 使用 std::ranges::copy_n (从指定迭代器开始复制 n 个元素)
std::vector vec3 {};
std::ranges::copy_n(iter_beg, num_elem, std::back_inserter(vec3));
MT::print_ctr("\nvec3 (ranges::copy_n 之后):\n", vec3, fmt, epl_max);
}
清单 10-3-3
示例 `Ch10_03` – `Ch10_03_ex3()`
```

STL 还包含算法 `std::copy_backward()` 和 `std::ranges::copy_backward()`。这些函数按逆序将元素从源复制到目标。以下是示例 `Ch10_03` 的结果：

```
----- 示例 Ch10_03 的结果 -----
----- Ch10_03_ex1() -----
arr1: 10 20 30 40 50 60 70 80 90 100
vec1: 10 20 30 40 50 60 70 80 90 100
vec2: -10 0 10 20 30 40 50 60 70 80 90 100
vec3: -10.0 0.0 10.0 20.0 30.0 40.0 50.0 60.0 70.0 80.0 90.0 100.0
vec4: -10.0 0.0 10.0 20.0 30.0 40.0 50.0 60.0 70.0 80.0 90.0 100.0
----- Ch10_03_ex2() -----
vec1 (原始值):
[(0, 0, 640, 480) 307200] [(0, 0, 800, 600) 480000]
[(0, 0, 1024, 768) 786432] [(0, 0, 1280, 1024) 1310720]
[(0, 0, 1600, 1200) 1920000] [(0, 0, 1920, 1080) 2073600]
[(0, 0, 3840, 2160) 8294400] [(0, 0, 7680, 4320) 33177600]
vec2 (copy_if 之后):
[(0, 0, 1024, 768) 786432] [(0, 0, 1280, 1024) 1310720]
[(0, 0, 1600, 1200) 1920000] [(0, 0, 1920, 1080) 2073600]
vec3 (ranges::copy_if 之后):
[(0, 0, 1024, 768) 786432] [(0, 0, 1280, 1024) 1310720]
[(0, 0, 1600, 1200) 1920000] [(0, 0, 1920, 1080) 2073600]
----- Ch10_03_ex3() -----
vec1 (原始值):
[(0, 0, 640, 480) 307200] [(0, 0, 800, 600) 480000]
[(0, 0, 1024, 768) 786432] [(0, 0, 1280, 1024) 1310720]
[(0, 0, 1600, 1200) 1920000] [(0, 0, 1920, 1080) 2073600]
[(0, 0, 3840, 2160) 8294400] [(0, 0, 7680, 4320) 33177600]
num_elem = 6
vec2 (copy_n 之后):
[(0, 0, 800, 600) 480000] [(0, 0, 1024, 768) 786432]
[(0, 0, 1280, 1024) 1310720] [(0, 0, 1600, 1200) 1920000]
[(0, 0, 1920, 1080) 2073600] [(0, 0, 3840, 2160) 8294400]
vec3 (ranges::copy_n 之后):
[(0, 0, 800, 600) 480000] [(0, 0, 1024, 768) 786432]
[(0, 0, 1280, 1024) 1310720] [(0, 0, 1600, 1200) 1920000]
[(0, 0, 1920, 1080) 2073600] [(0, 0, 3840, 2160) 8294400]
```

## 移动算法

在 C++ 中，`std::move()` 是一个辅助函数，它有助于将对象的资源转移到另一个对象，而无需执行复制操作。在第 1 章中，你看到了一个利用 `std::move()` 移动 `Image` 类型对象的示例（参见示例 `Ch01_04`）。代码清单 10-4-1 展示了示例 `Ch10_04_ex1()` 的源代码。该函数利用 `std::move()` 来移动整个容器中的对象。它还展示了如何移动容器内的单个对象。

```cpp
//-------------------------------------------------------------------------
// Ch10_04_ex.cpp
//-------------------------------------------------------------------------
#include <iostream>
#include <vector>
#include "Ch10_04.h"
#include "MT.h"
#include "Image.h"
void Ch10_04_ex1()
{
    const char* fmt {"{} "};
    constexpr size_t epl_max {1};
    std::vector<Image> vec1
    {
        {640, 480}, {800, 600}, {1024, 768}, {1280, 1024},
        {1600, 1200}, {1920, 1080}, {3840, 2160}, {7680, 4320},
    };
    MT::print_ctr("\nvec1 (初始值):\n", vec1, fmt, epl_max);
    // 使用 std::move - 移动整个容器
    std::vector<Image> vec2 {std::move(vec1)};
    MT::print_ctr("\nvec2 (初始值):\n", vec2, fmt, epl_max);
    // 使用 std::move - 移动容器的元素
    std::vector<Image> vec3 {};
    for (auto& im : vec2)
        vec3.push_back(std::move(im));
    MT::print_ctr("\nvec2 (std::move 之后):\n", vec2, fmt, epl_max);
    MT::print_ctr("\nvec3 (std::move 之后):\n", vec3, fmt, epl_max);
}
// 代码清单 10-4-1
// 示例 Ch10_04 – Ch10_04_ex1()
```

函数 `Ch10_04_ex1()` 从定义并初始化 `std::vector<Image> vec1` 开始执行。在调用 `MT::print_ctr()` 之后，是语句 `std::vector<Image> vec2 {std::move(vec1)}`，其执行将容器 `vec1`（包括其所有 `Image` 元素）移动到 `vec2`。执行此语句后，`vec2` 包含八个 `Image` 类型的对象。`vec1` 的状态未定义，但已准备好由其析构函数进行任何必要的处理。

在随后的代码块中，`Ch10_04_ex1()` 使用范围 `for` 循环将 `vec2` 中的每个 `Image` 元素显式移动到 `vec3`。如果你提前查看结果部分，请注意在执行范围 `for` 循环后，`vec1` 包含八个默认初始化的 `Image` 对象。这是因为移动赋值运算符 `Image::operator==(Image&& im)`（参见代码清单 1-4-2）在移动后重置了源 `Image`，以便在执行 `Image::~Image()` 时能正确销毁它。另外，请注意在结果部分，`vec2` 现在包含从 `vec1` 移动过来的八个 `Image` 对象。

代码清单 10-4-2 展示了示例 `Ch10_04_ex2()` 的源代码。该函数说明了 `std::swap_ranges()` 和 `std::ranges::swap_ranges()` 的用法。在 `Ch10_04_ex2()` 中，执行 `std::swap_ranges(vec1.begin(), vec1.end(), vec2.begin())` 会交换 `vec1` 和 `vec2` 的 `Image` 元素。需要指出的是，如果由于迭代器参数无效而无法交换元素，则 `std::swap_ranges()` 的行为是未定义的。`Ch10_04_ex2()` 的最后一个代码块利用 `std::ranges::swap_ranges(vec1, vec3)` 来交换 `vec1` 和 `vec3` 的元素。

# 代码清单 10-4-2

## 示例 Ch10_04 – Ch10_04_ex2()

```cpp
void Ch10_04_ex2()
{
const char* fmt {"{} "};
constexpr size_t epl_max {1};
std::vector vec1 {{10, 20}, {30, 40}, {50, 60}, {70, 80}};
std::vector vec2 {{100, 200}, {300, 400}, {500, 600}, {700, 800}};
std::vector vec3 {{1000, 2000}, {3000, 4000},
{5000, 6000}, {7000, 8000}};
// 使用 std::swap_ranges
std::println("\n 在 std::swap_ranges 之前");
MT::print_ctr("\nvec1:\n", vec1, fmt, epl_max);
MT::print_ctr("\nvec2:\n", vec2, fmt, epl_max);
MT::print_ctr("\nvec3:\n", vec3, fmt, epl_max);
std::swap_ranges(vec1.begin(), vec1.end(), vec2.begin());
std::println("\n 在 std::swap_ranges 之后");
MT::print_ctr("\nvec1:\n", vec1, fmt, epl_max);
MT::print_ctr("\nvec2:\n", vec2, fmt, epl_max);
MT::print_ctr("\nvec3:\n", vec3, fmt, epl_max);
// 使用 std::ranges::swap_ranges
std::ranges::swap_ranges(vec1, vec3);
std::println("\n 在 std::ranges::swap_ranges 之后");
MT::print_ctr("\nvec1:\n", vec1, fmt, epl_max);
MT::print_ctr("\nvec2:\n", vec2, fmt, epl_max);
MT::print_ctr("\nvec3:\n", vec3, fmt, epl_max);
}
```

示例 Ch10_04 的结果如下。此输出包含少量编辑（移除了 `Image::~Image()` 中 `std::println()` 语句生成的输出）以提高可读性。

## 反转算法

反转容器中元素的顺序是许多应用程序中的常规编程任务。STL 提供了几种可用于执行此操作的算法。清单 10-5-1 展示了 `Ch10_05_ex1()` 的源代码。该函数演示了算法 `std::reverse()` 和 `std::ranges::reverse()` 的用法。

这些算法执行就地反转。请注意，在代码中，`std::reverse()` 需要两个指定范围的迭代器参数。`std::ranges::reverse()` 的范围可以使用容器名称来指定。提供给 `std::reverse()` 的迭代器参数必须是双向的，这意味着元素是可交换的。对于 `std::ranges::reverse()`，指定容器的元素也必须是可交换的。

```
----- 示例 Ch10_04 的结果 -----
----- Ch10_04_ex1() -----
vec1 (初始值):
[  640   480   307200 0x0000020DB28C00A0]
[  800   600   480000 0x0000020DB290B0C0]
[ 1024   768   786432 0x0000020DB2980400]
[ 1280  1024  1310720 0x0000020DB2AC2060]
[ 1600  1200  1920000 0x0000020DB2C17060]
[ 1920  1080  2073600 0x0000020DB2DF9060]
[ 3840  2160  8294400 0x0000020DB3001060]
[ 7680  4320 33177600 0x0000020DB37FC060]
vec2 (初始值):
[  640   480   307200 0x0000020DB28C00A0]
[  800   600   480000 0x0000020DB290B0C0]
[ 1024   768   786432 0x0000020DB2980400]
[ 1280  1024  1310720 0x0000020DB2AC2060]
[ 1600  1200  1920000 0x0000020DB2C17060]
[ 1920  1080  2073600 0x0000020DB2DF9060]
[ 3840  2160  8294400 0x0000020DB3001060]
[ 7680  4320 33177600 0x0000020DB37FC060]
vec2 (std::move 之后):
[    0     0        0 0x0000000000000000]
[    0     0        0 0x0000000000000000]
[    0     0        0 0x0000000000000000]
[    0     0        0 0x0000000000000000]
[    0     0        0 0x0000000000000000]
[    0     0        0 0x0000000000000000]
[    0     0        0 0x0000000000000000]
[    0     0        0 0x0000000000000000]
vec3 (std::move 之后):
[  640   480   307200 0x0000020DB28C00A0]
[  800   600   480000 0x0000020DB290B0C0]
[ 1024   768   786432 0x0000020DB2980400]
[ 1280  1024  1310720 0x0000020DB2AC2060]
[ 1600  1200  1920000 0x0000020DB2C17060]
[ 1920  1080  2073600 0x0000020DB2DF9060]
[ 3840  2160  8294400 0x0000020DB3001060]
[ 7680  4320 33177600 0x0000020DB37FC060]
----- Ch10_04_ex2() -----
在 std::swap_ranges 之前
vec1:
[   10    20      200 0x0000020DAF9F5D70]
[   30    40     1200 0x0000020DAFAE1690]
[   50    60     3000 0x0000020DAFAE1B50]
[   70    80     5600 0x0000020DAFAE2720]
vec2:
[  100   200    20000 0x0000020DAFA83BA0]
[  300   400   120000 0x0000020DAFA889E0]
[  500   600   300000 0x0000020DAFB4F480]
[  700   800   560000 0x0000020DB28C00A0]
vec3:
[ 1000  2000  2000000 0x0000020DB260E060]
[ 3000  4000 12000000 0x0000020DB6045060]
[ 5000  6000 30000000 0x0000020DB6BCE060]
[ 7000  8000 56000000 0x0000020DB8872060]
在 std::swap_ranges 之后
vec1:
[  100   200    20000 0x0000020DAFA83BA0]
[  300   400   120000 0x0000020DAFA889E0]
[  500   600   300000 0x0000020DAFB4F480]
[  700   800   560000 0x0000020DB28C00A0]
vec2:
[   10    20      200 0x0000020DAF9F5D70]
[   30    40     1200 0x0000020DAFAE1690]
[   50    60     3000 0x0000020DAFAE1B50]
[   70    80     5600 0x0000020DAFAE2720]
vec3:
[ 1000  2000  2000000 0x0000020DB260E060]
[ 3000  4000 12000000 0x0000020DB6045060]
[ 5000  6000 30000000 0x0000020DB6BCE060]
[ 7000  8000 56000000 0x0000020DB8872060]
在 std::ranges::swap_ranges 之后
vec1:
[ 1000  2000  2000000 0x0000020DB260E060]
[ 3000  4000 12000000 0x0000020DB6045060]
[ 5000  6000 30000000 0x0000020DB6BCE060]
[ 7000  8000 56000000 0x0000020DB8872060]
vec2:
[   10    20      200 0x0000020DAF9F5D70]
[   30    40     1200 0x0000020DAFAE1690]
[   50    60     3000 0x0000020DAFAE1B50]
[   70    80     5600 0x0000020DAFAE2720]
vec3:
[  100   200    20000 0x0000020DAFA83BA0]
[  300   400   120000 0x0000020DAFA889E0]
[  500   600   300000 0x0000020DAFB4F480]
[  700   800   560000 0x0000020DB28C00A0]
```

```
//-------------------------------------------------------------------------
// Ch10_05_ex.cpp
//-------------------------------------------------------------------------
#include 
#include 
#include 
#include "Ch10_05.h"
#include "MT.h"
namespace
{
const std::initializer_list s_Strings {"one", "two", "three",
"four", "five", "six", "seven", "eight", "nine", "ten", "eleven", "twelve"};
}
void Ch10_05_ex1()
{
const char* fmt {"{:s} "};
constexpr size_t epl_max {15};
// using std::reverse
std::deque deq1 {s_Strings};
MT::print_ctr("\ndeq1 (initial values):\n", deq1, fmt, epl_max);
std::reverse(deq1.begin(), deq1.end());
MT::print_ctr("\ndeq1 (after std::reverse):\n", deq1, fmt, epl_max);
// using std::ranges::reverse
std::deque deq2 {s_Strings};
MT::print_ctr("\ndeq2 (initial values):\n", deq2, fmt, epl_max);
std::ranges::reverse(deq2);
MT::print_ctr("\ndeq2 (after std::ranges::reverse):\n", deq2, fmt, epl_max);
}
```

清单 10-5-1
示例 Ch10_05 – `Ch10_05_ex1()`

STL 还包含名为 `std::reverse_copy()` 和 `std::ranges::reverse_copy()` 的反转复制算法。这些函数的用法在 `Ch10_05_ex2()` 中进行了演示，其代码如清单 10-5-2 所示。执行 `std::reverse_copy(deq1.begin(), deq1.end(), std::back_inserter(deq2))` 会按相反顺序复制 `deq1.begin(), deq1.end()`) 之间的元素，并将它们存储在 `deq2` 中。执行语句 `std::ranges::reverse_copy(deq1, std::back_inserter(deq3))` 执行相同的操作。

```
void Ch10_05_ex2()
{
const char* fmt {"{:s} "};
constexpr size_t epl_max {15};
std::deque deq1 {s_Strings};
MT::print_ctr("\ndeq1 (initial values):\n", deq1, fmt, epl_max);
// using std::reverse_copy
std::deque deq2 {};
std::reverse_copy(deq1.begin(), deq1.end(), std::back_inserter(deq2));
MT::print_ctr("\ndeq2 (after std::reverse_copy):\n", deq2, fmt, epl_max);
// using std::ranges::reverse_copy
std::deque deq3 {};
std::ranges::reverse_copy(deq1, std::back_inserter(deq3));
MT::print_ctr("\ndeq3 (after std::ranges::reverse_copy):\n", deq3, fmt,epl_max);
}
```

清单 10-5-2
示例 Ch10_05 – `Ch10_05_ex2()`

与其非复制版本类似，算法 `std::reverse_copy()` 和 `std::ranges::reverse_copy()` 需要支持双向迭代器的范围。此外，源范围和目标范围不得重叠。STL 定义了其他改变顺序的算法，包括旋转和移位。您将在第 [13 章中了解这些算法。以下是示例 Ch10_05 的结果：

```
----- Results for example Ch10_05 -----
----- Ch10_05_ex1() -----
deq1 (initial values):
one two three four five six seven eight nine ten eleven twelve
deq1 (after std::reverse):
twelve eleven ten nine eight seven six five four three two one
deq2 (initial values):
one two three four five six seven eight nine ten eleven twelve
deq2 (after std::ranges::reverse):
twelve eleven ten nine eight seven six five four three two one
----- Ch10_05_ex2() -----
deq1 (initial values):
one two three four five six seven eight nine ten eleven twelve
deq2 (after std::reverse_copy):
twelve eleven ten nine eight seven six five four three two one
deq3 (after std::ranges::reverse_copy):
twelve eleven ten nine eight seven six five four three two one
```

## 替换算法

对于许多应用程序来说，容器的元素不是静态的。为了满足功能需求，经常需要进行替换。下一个源代码示例名为 Ch10_05，重点介绍了几个 STL 算法函数的用法，这些函数用于替换容器中一个或多个出现的元素。

清单 10-6-1 展示了 `Ch10_06_01()` 的源代码。此示例函数演示了 `std::replace()` 和 `std::ranges::replace()` 的用法。在定义和初始化 `std::deque<std::string> deq1` 之后，语句 `std::replace(deq1.begin(), deq1.end(), "five"s, "5"s)` 将 `deq1` 中所有 `std::string("five")` 的实例替换为 `std::string("5")`。请注意在调用 `std::replace()` 时使用了字面量后缀。这是必需的，因为旧值和新值类型必须与容器 `deq1` 的对象类型匹配。

```
清单 10-6-1
示例 `Ch10_06` – `Ch10_06_ex1()`

```cpp
//-------------------------------------------------------------------------
// Ch10_06_ex.cpp
//-------------------------------------------------------------------------
#include <algorithm>
#include <deque>
#include <format>
#include <initializer_list>
#include <iostream>
#include <string>
#include <vector>
#include "Ch10_06.h"
#include "MT.h"
#include "MTH.h"
using namespace std::string_literals;
namespace
{
const std::initializer_list<std::string> s_Strings {"one", "two", "three", "four", "five", "six", "seven", "eight", "nine", "ten", "eleven", "twelve"};
}
void Ch10_06_ex1()
{
const char* fmt {"{:8s} "};
constexpr size_t epl_max {6};
// initialize deque of strings
std::deque<std::string> deq1 {s_Strings};
MT::print_ctr("deq1 (initial values):\n", deq1, fmt, epl_max);
// using std::replace
std::replace(deq1.begin(), deq1.end(), "five"s, "5"s);
MT::print_ctr("\ndeq1 (after std::replace):\n", deq1, fmt, epl_max);
// using std::ranges::replace
std::deque<std::string> deq2 {deq1};
deq2.emplace_back("ten");
deq2.emplace_front("ten");
MT::print_ctr("\ndeq2 (initial values):\n", deq2, fmt, epl_max);
std::ranges::replace(deq2, "ten"s, "10"s);
MT::print_ctr("\ndeq2 (after std::ranges::replace):\n", deq2, fmt, epl_max);
}
```

在 `Ch10_06_ex1()` 的第二个代码块中，执行 `std::ranges::replace(deq2, "ten"s, "10"s)` 会将 `deq2` 中所有 `std::string("ten")` 的实例替换为 `std::string("10")`。

示例函数 `Ch10_06_ex2()` 如清单 10-6-2-1 所示，以定义 `std::vector<ll_t> vec1(n)` 开头。在此表达式中，`ll_t` 是 `long long` 的别名。另外，请注意此处 `vec1` 的大小为 `n`。

```cpp
void Ch10_06_ex2()
{
using ll_t = long long;
constexpr size_t n {40};
const char* fmt {"{:5d} "};
constexpr size_t epl_max {10};
// using std::iota
std::vector<ll_t> vec1(n);
std::iota(vec1.begin(), vec1.end(), 0);
MT::print_ctr("vec1 (initial values):\n", vec1, fmt, epl_max);
// using std::replace_if
std::replace_if(vec1.begin(), vec1.end(), MTH::is_prime, -999);
MT::print_ctr("\nvec1 (after std::replace_if):\n", vec1, fmt, epl_max);
// using std::ranges::iota (C++23)
std::vector<ll_t> vec2(n);
#ifdef __cpp_lib_ranges_iota
std::ranges::iota(vec2, 0);
#else
std::iota(vec2.begin(), vec2.end(), 0);
#endif
MT::print_ctr("\nvec2 (initial values):\n", vec2, fmt, epl_max);
// using std::ranges::replace_if
std::ranges::replace_if(vec2, MTH::is_prime, -999);
MT::print_ctr("\nvec2 (after std::ranges::replace_if):\n", vec2, fmt, epl_max);
std::println("\nstd::ranges::iota() requires C++23");
}
```

执行下一条语句 `std::iota(vec1.begin(), vec1.end(), 0)` 会用从零开始的连续值填充元素 [`vec1.begin()`, `vec1.end()`)。在当前示例中，`std::iota()` 执行以下操作：

```cpp
ll_t value = 0;
for (auto iter = vec1.begin(); iter != vec1.end(); ++iter, ++value)
*iter = value;
```

`Ch10_06_ex2()` 的下一个代码块利用 `std::replace_if(vec1.begin(), vec1.end(), MTH::is_prime<ll_t>, -999)` 将 `vec1` 中的每个质数替换为 –999。模板函数 `MTH::is_prime()`（如列表 10-6-2-2 所示）在参数 `x` 为质数时返回 `true`，否则返回 `false`。

```cpp
template <typename T> requires std::integral<T>
bool is_prime(T x)
{
static_assert(std::is_same_v<T, bool> == false,
"invalid use of type bool");
if (x == 2 || x == 3)
return true;
if ((x % 2 == 0) || (x % 3 == 0) || (x <= 1))
return false;
for (T i = 5; i * i <= x; i += 6)
{
if ((x % i == 0) || (x % (i + 2) == 0))
return false;
}
return true;
}
```

`MTH::is_prime()` 的定义使用了 C++ 模板约束 `requires std::integral<T>` 来阻止该模板函数与非整数类型一起使用。由于 `bool` 类型是一种整数类型，因此包含了 `static_assert` 语句。

`Ch10_06_ex2()` 中的接下来两个代码块演示了 `std::ranges::iota()`（C++23）和 `std::ranges::replace_if()` 的用法。执行这些函数得到的结果与其非 `std::ranges` 版本相同。

在列表 10-6-3 中，`Ch10_06_ex3()` 使用 `std::replace_copy(deq1.begin(), deq1.end(), std::back_inserter(deq2), "five"s, "5"s)` 将元素 [`deq1.begin()`, `deq1.end()`) 从 `deq1` 复制到 `deq2`；同时将每个出现的 `std::string("five")` 替换为 `std::string("5")`。`Ch10_06_ex3()` 中的后续代码块利用 `std::ranges::replace_copy(deq1, std::back_inserter(deq3), "five"s, "5"s")` 执行相同的操作。
```

## 列表 10-6-3 示例 `Ch10_06` – `Ch10_06_ex3()`

```
void Ch10_06_ex3()
{
const char* fmt {"{:8s} "};
constexpr size_t epl_max {6};
// 初始化字符串双端队列
std::deque deq1 {s_Strings};
MT::print_ctr("deq1 (初始值):\n", deq1, fmt, epl_max);
// 使用 std::replace_copy
std::deque deq2 {};
std::replace_copy(deq1.begin(), deq1.end(), std::back_inserter(deq2),
"five"s, "5"s);
MT::print_ctr("\ndeq2 (std::replace_copy 之后):\n", deq2, fmt, epl_max);
// 使用 std::ranges::replace_copy
std::deque deq3 {};
std::ranges::replace_copy(deq1, std::back_inserter(deq3), "five"s, "5"s);
MT::print_ctr("\ndeq3 (std::ranges::replace_copy 之后):\n", deq3, fmt,epl_max);
}
```

列表 10-6-4 展示了 `Ch10_06` 的最后一个示例函数，名为 `Ch10_06_ex4()`。在此函数中，执行语句 `std::ranges::replace_copy_if(vec1, std::back_inserter(vec2), MTH::is_prime<ll_t>, -999)` 将元素 [`vec1.begin()`, `vec1.end()`) 从 `vec1` 复制到 `vec2`，并将 `vec2` 中的每个质数替换为 –999；`vec1` 不会被修改。

## 列表 10-6-4 示例 `Ch10_06` – `Ch10_06_ex4()`

```
void Ch10_06_ex4()
{
using ll_t = long long;
constexpr size_t n {40};
const char* fmt {"{:5d} "};
constexpr size_t epl_max {10};
// 初始化整数向量
std::vector vec1(n);
#ifdef __cpp_lib_ranges_iota
std::ranges::iota(vec1, 0);
#else
std::iota(vec1.begin(), vec1.end(), 0);
#endif
MT::print_ctr("vec1 (初始值):\n", vec1, fmt, epl_max);
// 使用 std::ranges::replace_copy_if
std::vector vec2 {};
std::ranges::replace_copy_if(vec1, std::back_inserter(vec2),
MTH::is_prime, -999);
MT::print_ctr("\nvec2 (std::ranges::replace_copy_if 之后):\n",
vec2, fmt, epl_max);
}
```

以下是示例 `Ch10_06` 的结果：

# 示例 Ch10_06 的结果

## Ch10_06_ex1()

```
deq1 (初始值):
one      two      three    four     five     six
seven    eight    nine     ten      eleven   twelve
deq1 (std::replace 之后):
one      two      three    four     5        six
seven    eight    nine     ten      eleven   twelve
deq2 (初始值):
ten      one      two      three    four     5
six      seven    eight    nine     ten      eleven
twelve   ten
deq2 (std::ranges::replace 之后):
10       one      two      three    four     5
six      seven    eight    nine     10       eleven
twelve   10
```

## Ch10_06_ex2()

```
vec1 (初始值):
0     1     2     3     4     5     6     7     8     9
10    11    12    13    14    15    16    17    18    19
20    21    22    23    24    25    26    27    28    29
30    31    32    33    34    35    36    37    38    39
vec1 (std::replace_if 之后):
0     1  -999  -999     4  -999     6  -999     8     9
10  -999    12  -999    14    15    16  -999    18  -999
20    21    22  -999    24    25    26    27    28  -999
30  -999    32    33    34    35    36  -999    38    39
vec2 (初始值):
0     1     2     3     4     5     6     7     8     9
10    11    12    13    14    15    16    17    18    19
20    21    22    23    24    25    26    27    28    29
30    31    32    33    34    35    36    37    38    39
vec2 (std::ranges::replace_if 之后):
0     1  -999  -999     4  -999     6  -999     8     9
10  -999    12  -999    14    15    16  -999    18  -999
20    21    22  -999    24    25    26    27    28  -999
30  -999    32    33    34    35    36  -999    38    39
```

`std::ranges::iota()` 需要 C++23

## Ch10_06_ex3()

```
deq1 (初始值):
one      two      three    four     five     six
seven    eight    nine     ten      eleven   twelve
deq2 (std::replace_copy 之后):
one      two      three    four     5        six
seven    eight    nine     ten      eleven   twelve
deq3 (std::ranges::replace_copy 之后):
one      two      three    four     5        six
seven    eight    nine     ten      eleven   twelve
```

## Ch10_06_ex4()

```
vec1 (初始值):
0     1     2     3     4     5     6     7     8     9
10    11    12    13    14    15    16    17    18    19
20    21    22    23    24    25    26    27    28    29
30    31    32    33    34    35    36    37    38    39
vec2 (std::ranges::replace_copy_if 之后):
0     1  -999  -999     4  -999     6  -999     8     9
10  -999    12  -999    14    15    16  -999    18  -999
20    21    22  -999    24    25    26    27    28  -999
30  -999    32    33    34    35    36  -999    38    39
```

## 移除算法

在许多应用中，经常需要从容器中移除（或擦除）元素。在第 3 章和第 4 章中，你看到了所谓的“擦除-移除”惯用法的示例，该惯用法用于从 `std::vector` 和 `std::deque` 中移除元素（参见示例 `Ch03_03` 和 `Ch04_01`）。本节中的示例演示了额外的擦除-移除技术，包括使用不同模板类型执行元素移除的模板用法。

代码清单 `10-7-1` 展示了示例 `Ch10_07_ex1()` 的源代码。该示例演示了如何使用 `std::remove_if()` 正确运用擦除-移除惯用法。在代码清单 `10-7-1` 的顶部附近，定义了一个名为 `ch10_remove_if_and_erase()` 的模板函数。该模板函数要求参数 `T& ctr` 是一个定义了 `ctr.erase()` 的序列容器。

```
## 代码清单 10-7-1
示例 Ch10_07 – `Ch10_07_ex1()`

```cpp
//-------------------------------------------------------------------------
// Ch10_07_ex.cpp
//-------------------------------------------------------------------------
#include <iostream>
#include <vector>
#include <deque>
#include <list>
#include <numeric>
#include <ranges>
#include <print>
#include <iterator>
#include "Ch10_07.h"
#include "MT.h"
#include "MTH.h"

template <typename T>
void ch10_remove_if_and_erase(const char* msg, T& ctr)
{
    const char* fmt {"{:4d} "};
    constexpr size_t epl_max {15};

    // 使用 std::remove_if 和 ctr.erase（擦除-移除惯用法）
    std::print("{:s} - before std::remove_if", msg);
    MT::print_ctr("\n", ctr, fmt, epl_max);

    auto iter = std::remove_if(ctr.begin(), ctr.end(),
        MTH::is_prime);
    auto num_erased = std::distance(iter, ctr.end());
    ctr.erase(iter, ctr.end());

    std::print("{:s} - after ctr.erase", msg);
    MT::print_ctr("\n", ctr, fmt, epl_max);
    std::println("num_erased: {:d}", num_erased);
}

void Ch10_07_ex1()
{
    using ll_t = long long;
    constexpr size_t n {30};

    // 使用 `ch10_remove_if_and_erase` 处理不同的序列容器
    std::vector<int> vec1(n);
    std::iota(vec1.begin(), vec1.end(), 0);
    ch10_remove_if_and_erase("\nvec1", vec1);

    std::deque<int> deq1(n);
    std::iota(deq1.begin(), deq1.end(), n);
    ch10_remove_if_and_erase("\ndeq1", deq1);

    std::list<int> list1(n);
    std::iota(list1.begin(), list1.end(), n * 2);
    ch10_remove_if_and_erase("\nlist1", list1);
}
```

在模板函数 `ch10_remove_if_and_erase()` 中，执行语句 `iter = std::remove_if(ctr.begin(), ctr.end(), MTH::is_prime<typename T::value_type>)` 会从容器 `ctr` 中“移除”所有质数（`MTH::is_prime()` 的源代码见代码清单 10-6-2-2）。回顾第 3 章和第 4 章的讨论，`std::remove()` 实际上并不会从指定容器中移除任何元素；它只是将保留的元素向容器前端移动。`std::remove_if()` 的执行过程几乎相同，区别在于谓词函数 `MTH::is_prime()` 决定了哪些元素需要移除（`true`）或保留（`false`）。请注意，`std::remove_if()` 会返回一个“结束”迭代器。该迭代器可用于计算被移除元素的数量，如语句 `num_erased = std::distance(iter, ctr.end())` 所示。

`remove_if()` 返回的迭代器也是实际从 `ctr` 中删除被移除元素所必需的。执行语句 `ctr.erase(iter, ctr.end())` 即可完成此操作。图 10-2 更详细地说明了模板函数 `ch10_remove_if_erase()` 的擦除-移除惯用法操作。该图中显示的元素移动与你在第 3 章中看到的（见图 3-5）基本相同。充分理解擦除-移除惯用法非常重要，因为它在 C++20 之前的代码中无处不在。同样在代码清单 10-7-1 中展示的示例函数 `Ch10_07_ex1()`，使用不同的容器类型来实践 `ch10_remove_if_and_erase()`。

![img](img/620057_1_En_10_Fig2_HTML.jpg)

图 10-2
擦除-移除惯用法的执行过程

## 代码清单 10-7-2
示例 Ch10_07 – `Ch10_07_ex2()`

代码清单 10-7-2 中展示的示例函数 `Ch10_07_ex2()`，利用模板函数 `ch10_erase_if()` 从各种容器类型中移除元素。在 `ch10_erase_if()` 中，执行语句 `num_erased = std::erase_if(ctr, MTH::is_prime<typename T::value_type>)` 会从容器 `ctr` 中擦除所有质数。无需额外调用 STL 算法。STL 为所有序列容器、关联容器和无序关联容器定义了 `std::erase_if()`（以及 `std::erase()`）的非成员重载。对于新代码，你应该优先使用 `std::erase()` 或 `std::erase_if()`，而不是需要显式编码不同移除和擦除函数的 C++20 之前的擦除-移除惯用法。

```cpp
template <typename T> requires std::forward_iterator<typename T::iterator>
void ch10_erase_if(const char* msg, T& ctr)
{
    const char* fmt {"{:4d} "};
    constexpr size_t epl_max {15};

    // 使用 std::erase_if (C++20)
    std::print("{:s} - before std::erase_if", msg);
    MT::print_ctr("\n", ctr, fmt, epl_max);

    auto num_erased = std::erase_if(ctr, MTH::is_prime);

    std::print("{:s} - after std::erase_if", msg);
    MT::print_ctr("\n", ctr, fmt, epl_max);
    std::println("num_erased: {:d}", num_erased);
}

void Ch10_07_ex2()
{
#ifdef __cpp_lib_ranges_iota
    using ll_t = long long;
    constexpr size_t n {30};

    // 使用 `ch10_erase_if` 处理不同的序列容器
    std::vector<int> vec1(n);
    std::ranges::iota(vec1, 0);
    ch10_erase_if("\nvec1", vec1);

    std::deque<int> deq1(n);
    std::ranges::iota(deq1, n);
    ch10_erase_if("\ndeq1", deq1);

    std::list<int> list1(n);
    std::ranges::iota(list1, n * 2);
    ch10_erase_if("\nlist1", list1);

    std::forward_list<int> fw_list1(n);
    std::ranges::iota(fw_list1, n * 3);
    ch10_erase_if("\nfw_list1", fw_list1);
#else
    std::println("Ch10_07_ex2() requires __cpp_lib_ranges_iota (C++23)");
#endif
}
```

以下是示例 Ch10_07 的结果：
```

# 示例 Ch10_07 的结果

## `Ch10_07_ex1()`

```
vec1 - 在 std::remove_if 之前
0    1    2    3    4    5    6    7    8    9   10   11   12   13   14
15   16   17   18   19   20   21   22   23   24   25   26   27   28   29
vec1 - 在 ctr.erase 之后
0    1    4    6    8    9   10   12   14   15   16   18   20   21   22
24   25   26   27   28
已删除数量: 10
deq1 - 在 std::remove_if 之前
30   31   32   33   34   35   36   37   38   39   40   41   42   43   44
45   46   47   48   49   50   51   52   53   54   55   56   57   58   59
deq1 - 在 ctr.erase 之后
30   32   33   34   35   36   38   39   40   42   44   45   46   48   49
50   51   52   54   55   56   57   58
已删除数量: 7
list1 - 在 std::remove_if 之前
60   61   62   63   64   65   66   67   68   69   70   71   72   73   74
75   76   77   78   79   80   81   82   83   84   85   86   87   88   89
list1 - 在 ctr.erase 之后
60   62   63   64   65   66   68   69   70   72   74   75   76   77   78
80   81   82   84   85   86   87   88
已删除数量: 7
```

## `Ch10_07_ex2()`

```
vec1 - 在 std::erase_if 之前
0    1    2    3    4    5    6    7    8    9   10   11   12   13   14
15   16   17   18   19   20   21   22   23   24   25   26   27   28   29
vec1 - 在 std::erase_if 之后
0    1    4    6    8    9   10   12   14   15   16   18   20   21   22
24   25   26   27   28
已删除数量: 10
deq1 - 在 std::erase_if 之前
30   31   32   33   34   35   36   37   38   39   40   41   42   43   44
45   46   47   48   49   50   51   52   53   54   55   56   57   58   59
deq1 - 在 std::erase_if 之后
30   32   33   34   35   36   38   39   40   42   44   45   46   48   49
50   51   52   54   55   56   57   58
已删除数量: 7
list1 - 在 std::erase_if 之前
60   61   62   63   64   65   66   67   68   69   70   71   72   73   74
75   76   77   78   79   80   81   82   83   84   85   86   87   88   89
list1 - 在 std::erase_if 之后
60   62   63   64   65   66   68   69   70   72   74   75   76   77   78
80   81   82   84   85   86   87   88
已删除数量: 7
fw_list1 - 在 std::erase_if 之前
90   91   92   93   94   95   96   97   98   99  100  101  102  103  104
105  106  107  108  109  110  111  112  113  114  115  116  117  118  119
fw_list1 - 在 std::erase_if 之后
90   91   92   93   94   95   96   98   99  100  102  104  105  106  108
110  111  112  114  115  116  117  118  119
已删除数量: 6
```

## 填充算法

在许多应用程序中，另一种通用的编程操作是将容器中的所有元素设置为相同的值。对于这些用例，你可以使用 `std::fill()`、`std::ranges::fill()`、`std::fill_n()` 或 `std::ranges::fill_n()`。清单 10-8-1 展示了示例 `Ch10_08_ex1()` 的源代码。该示例重点演示了 `std::fill()` 和 `std::ranges::fill()` 的使用。

```
//-------------------------------------------------------------------------
// Ch10_08_ex.cpp
//-------------------------------------------------------------------------
#include 
#include 
#include 
#include "Ch10_08.h"
#include "MT.h"
#include "Rect.h"
namespace
{
const std::vector s_Rectangles
{
{0, 0, 640, 480}, {0, 0, 800, 600}, {0, 0, 1024, 768},
{0, 0, 1280, 1024}, {0, 0, 1600, 1200}, {0, 0, 1920, 1080},
{0, 0, 3840, 2160}, {0, 0, 7680, 4320}
};
}
void Ch10_08_ex1()
{
const char* fmt {"{:4d} "};
constexpr size_t epl_max {10};
// 使用 std::fill
std::vector vec1(10);
MT::print_ctr("vec1 (初始值):\n", vec1, fmt, epl_max);
std::fill(vec1.begin(), vec1.end(), -1);
MT::print_ctr("\nvec1 (在 std::fill 之后):\n", vec1, fmt, epl_max);
// 使用 std::ranges::fill
std::vector vec2(10);
MT::print_ctr("\nvec2 (初始值):\n", vec2, fmt, epl_max);
std::ranges::fill(vec2, -2);
MT::print_ctr("\nvec1 (在 std::ranges::fill 之后):\n", vec2, fmt, epl_max);
}
清单 10-8-1
示例 Ch10_08 – Ch10_08_ex1()
```

在清单 10-8-1 中，执行 `std::fill(vec1.begin(), vec1.end(), -1)` 会将 `[vec1.begin(), vec1.end())` 中的每个元素设置为 –1。随后的代码块使用 `std::ranges::fill(vec2, -2)` 将 `[vec2.begin(), vec2.end())` 中的每个元素设置为 –2。

清单 10-8-2 中展示的函数 `Ch10_08_ex2()` 演示了 `std::fill()` 和 `std::ranges::fill()` 与用户自定义类 `Rect`（参见清单 5-3-2-1）一起使用的情况。

## 清单 10-8-2

示例 `Ch10_08` – `Ch10_08_ex2()`

```cpp
void Ch10_08_ex2()
{
const char* fmt {"{} "};
constexpr size_t epl_max {2};
const Rect fill_val {0, 0, 96, 72};
// 使用 std::fill
std::vector vec1 {s_Rectangles};
MT::print_ctr("vec1 (初始值):\n", vec1, fmt, epl_max);
std::fill(vec1.begin(), vec1.end(), fill_val);
MT::print_ctr("\nvec1 (在 std::fill 之后):\n", vec1, fmt, epl_max);
// 使用 std::ranges::fill
std::vector vec2 {s_Rectangles};
MT::print_ctr("\nvec2 (初始值):\n", vec2, fmt, epl_max);
std::ranges::fill(vec2, fill_val);
MT::print_ctr("\nvec2 (在 std::fill 之后):\n", vec2, fmt, epl_max);
}
```

## 清单 10-8-3

示例 `Ch10_08` – `Ch10_08_ex3()`

清单 10-8-3 展示了最后一个填充示例。在函数 `Ch10_08_ex3()` 中，执行语句 `std::ranges::fill_n(iter_beg, num_elem, Rect{10, 20, 30, 40})` 会将 `Rect{10, 20, 30, 40}` 复制赋值给每个 `[iter, iter + num_elem)` 元素。你也可以使用 `std::fill_n()` 来执行相同的操作。

```cpp
void Ch10_08_ex3()
{
const char* fmt {"{} "};
constexpr size_t epl_max {2};
std::vector vec1 {s_Rectangles};
MT::print_ctr("vec1 (初始值):\n", vec1, fmt, epl_max);
// 使用 std::ranges::fill_n
auto iter_beg = vec1.begin() + 1;
auto num_elem = std::distance(vec1.begin() + 1, vec1.end() - 1);
std::println("\nnum_elem = {:d}", num_elem);
std::ranges::fill_n(iter_beg, num_elem, Rect{10, 20, 30, 40});
MT::print_ctr("\nvec1 (在 std::fill_n 之后):\n", vec1, fmt, epl_max);
}
```

以下是源代码示例 `Ch10_08` 的结果：

```
----- 示例 Ch10_08 的结果 -----
----- Ch10_08_ex1() -----
vec1 (初始值):
0    0    0    0    0    0    0    0    0    0
vec1 (在 std::fill 之后):
-1   -1   -1   -1   -1   -1   -1   -1   -1   -1
vec2 (初始值):
0    0    0    0    0    0    0    0    0    0
vec1 (在 std::ranges::fill 之后):
-2   -2   -2   -2   -2   -2   -2   -2   -2   -2
----- Ch10_08_ex2() -----
vec1 (初始值):
[(0, 0, 640, 480) 307200] [(0, 0, 800, 600) 480000]
[(0, 0, 1024, 768) 786432] [(0, 0, 1280, 1024) 1310720]
[(0, 0, 1600, 1200) 1920000] [(0, 0, 1920, 1080) 2073600]
[(0, 0, 3840, 2160) 8294400] [(0, 0, 7680, 4320) 33177600]
vec1 (在 std::fill 之后):
[(0, 0, 96, 72) 6912] [(0, 0, 96, 72) 6912]
[(0, 0, 96, 72) 6912] [(0, 0, 96, 72) 6912]
[(0, 0, 96, 72) 6912] [(0, 0, 96, 72) 6912]
[(0, 0, 96, 72) 6912] [(0, 0, 96, 72) 6912]
vec2 (初始值):
[(0, 0, 640, 480) 307200] [(0, 0, 800, 600) 480000]
[(0, 0, 1024, 768) 786432] [(0, 0, 1280, 1024) 1310720]
[(0, 0, 1600, 1200) 1920000] [(0, 0, 1920, 1080) 2073600]
[(0, 0, 3840, 2160) 8294400] [(0, 0, 7680, 4320) 33177600]
vec2 (在 std::fill 之后):
[(0, 0, 96, 72) 6912] [(0, 0, 96, 72) 6912]
[(0, 0, 96, 72) 6912] [(0, 0, 96, 72) 6912]
[(0, 0, 96, 72) 6912] [(0, 0, 96, 72) 6912]
[(0, 0, 96, 72) 6912] [(0, 0, 96, 72) 6912]
----- Ch10_08_ex3() -----
vec1 (初始值):
[(0, 0, 640, 480) 307200] [(0, 0, 800, 600) 480000]
[(0, 0, 1024, 768) 786432] [(0, 0, 1280, 1024) 1310720]
[(0, 0, 1600, 1200) 1920000] [(0, 0, 1920, 1080) 2073600]
[(0, 0, 3840, 2160) 8294400] [(0, 0, 7680, 4320) 33177600]
num_elem = 6
vec1 (在 std::fill_n 之后):
[(0, 0, 640, 480) 307200] [(10, 20, 30, 40) 1200]
[(10, 20, 30, 40) 1200] [(10, 20, 30, 40) 1200]
[(10, 20, 30, 40) 1200] [(10, 20, 30, 40) 1200]
[(10, 20, 30, 40) 1200] [(0, 0, 7680, 4320) 33177600]
```

## 本章小结

以下是本章的关键学习要点：

*   C++ STL 包含大量算法，这些算法可对容器或元素范围执行操作。
*   算法 `std::count()` 和 `std::ranges::count()` 用于统计容器/范围中与指定值匹配的元素数量。算法 `std::count_if()` 和 `std::ranges::count_if()` 用于统计对指定谓词返回 `true` 的元素数量。
*   算法 `std::min_element()`、`std::ranges::min_element()`、`std::max_element()` 和 `std::ranges::max_element()` 返回指向范围内最小或最大元素的迭代器。算法 `std::minmax_element()` 和 `std::ranges::minmax_element()` 返回同时指向最小和最大元素的迭代器。算法 `std::ranges::min()` 和 `std::ranges::max()` 返回的是值而非迭代器。
*   复制操作可通过算法 `std::copy()`、`std::ranges::copy()`、`std::copy_if()` 和 `std::ranges::copy_if()` 执行。
*   辅助函数 `std::move()` 用于准备一个对象，以促进将其资源转移到另一个对象。
*   算法 `std::reverse()` 和 `std::ranges::reverse()` 用于反转容器中元素的顺序。算法 `std::reverse_copy()` 和 `std::ranges::reverse_copy()` 用于生成一个范围的逆序副本。
*   元素替换可使用 `std::replace()` 和 `std::ranges::replace()` 执行。基于谓词控制的元素替换可通过 `std::replace_if()` 或 `std::ranges::replace_if()` 实现。

## 标准算法与范围操作

*   算法 `std::remove()` 和 `std::ranges::remove()` 用于从容器中移除某个元素的所有实例。你也可以使用 `std::remove_if()` 和 `std::ranges::remove_if()` 执行基于谓词控制的元素移除。必要时，请使用容器的 `erase()` 函数来完成“擦除-移除”惯用法。对于使用 C++20 或更高版本开发的应用程序，可以使用 `std::erase()` 或 `std::erase_if()` 替代移除函数。

*   算法 `std::fill()` 和 `std::ranges::fill()` 将容器或范围中的每个元素设置为相同的值。你也可以使用 `std::fill_n()` 和 `std::ranges::fill_n()` 来填充一个包含 `n` 个元素的序列。

脚注 1   2