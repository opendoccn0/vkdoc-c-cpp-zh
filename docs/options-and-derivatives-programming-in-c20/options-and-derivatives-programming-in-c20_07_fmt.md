# 7. 衍生品编程中的 STL

现代 C++ 金融编程大量使用基于模板的算法。许多与期权及其衍生品交易相关的基本算法都是通过函数模板和类模板实现的。这样做是因为模板在性能上具有显著优势，并且能够提高代码复用性。

标准模板库（STL）中直接实现了多种基于模板的算法，它是 C++ 标准库的主要组成部分之一。因此，熟悉 STL 中算法的概念，并理解如何将它们用于更复杂的应用并进行扩展，这一点非常重要。

在本章中，我将讨论 STL 算法以及它们如何在量化金融和其他编程项目中使用。具体来说，我将尝试介绍这些基于模板的算法如何在实际中用于解决期权和其他金融衍生品的常见问题。阅读本章后，你将更好地理解 STL 如何与 C++ 库的其他部分交互，以及它如何为用该语言开发的类施加特定的结构。

以下是本章讨论的一些概念：

*   `基于STL的算法`：这里，我将介绍 STL 中算法的基本概念、它们如何与容器交互，以及它们的基本性能特征。

*   `STL的函数式技术`：STL 算法可以通过使用函数式编程风格来简化你的代码，在这种风格中，你可以将函数作为一等抽象对象使用。

*   `操作STL容器`：STL 算法的设计使其能与容器协同工作。你需要理解 STL 算法的使用模式，以及它们如何高效地利用标准 C++ 库提供的最常见容器。

*   `高效的迭代器`：算法与容器交互的另一种方式是通过使用迭代器。得益于 STL 算法提供的支持，开发者可以灵活地使用迭代器。

*   `C++20的改进`：你还将了解到最新的 C++ 标准如何使 STL 成为一个更高效、更易用的库。

## STL 算法简介

STL 提供了一组模板，可用于解决 C++ 编程中遇到的一些最常见问题。在这些模板中，你会找到一系列算法，它们实现了诸如复制、排序、选择、迭代以及向泛型集合（如向量、集合、映射及其变体）添加元素等任务。

通过 STL 算法，C++ 设计者创建了一组操作泛型集合的模板函数。一旦这些算法被实现为模板，开发者就可以自由地将它们用于任何满足其容器功能要求的类。例如，基于 STL，你可以创建任何自定义类的向量，并应用诸如 `sort` 和 `reverse` 这样的模板算法来操作这些对象，而无需编写任何额外的代码。表 7-1 列出了 STL 中可用的算法类型。

表 7-1 STL 中可用的算法类型列表

| 算法类型 | 描述 |
| --- | --- |
| 条件测试 | 对容器中的元素执行给定条件的测试。算法包括 `all_of`、`any_of` 和 `none_of` 等操作。 |
| 迭代 | 对容器中的每个元素执行操作，例如 `for_each` 算法。 |
| 搜索 | 在容器中查找元素：`find`、`find_if`、`find_if_not`、`find_first_of` 和 `search`。 |
| 计数 | 返回容器中的元素数量：`count` 和 `count_if`。 |
| 排序 | 将容器中的元素按定义的排序顺序排列：`sort`、`stable_sort` 和 `partial_sort`。 |
| 分区 | 根据给定的属性将容器分成两个范围：`partition`、`partition_copy` 和 `partition_stable`。 |
| 合并 | 执行两个已排序容器的合并：`merge`、`set_union`、`set_intersection` 和 `set_difference`。 |
| 二分查找 | 为每个 STL 容器实现二分查找。例如 `lower_bound`、`upper_bound` 和 `binary_search`。 |

STL 中的泛型算法可以通过包含 `<algorithm>` 头文件导入到 C++ 应用程序中。这些算法中的大多数是直接在头文件中作为模板实现的，因此它们可以供任何客户端代码使用，而无需外部二进制组件。

接下来的几节将描述一些作为 STL 算法实现的常见任务，并解释如何从客户端代码（包括金融应用）中使用它们。

## 排序

排序是许多算法中常见的基础操作。因此，人们创建了排序模板，以便无需过多努力即可部署高性能的排序算法。复用排序算法还能让程序员避免重新创建众所周知的算法，并降低在实现中引入错误的可能性。STL 算法恰好提供了将排序策略应用于容器及其他数据结构所需的功能。

STL 拥有一组模板算法，可以对多种不同类型的容器执行排序。应根据容器的期望属性及其存储的数据来选择合适的算法。为此，该库提供了多种选项，以对应不同的任务需求及其特性。作为开发者，你应该熟悉这些类型的排序算法。表 7-2 列出了 STL 中常用的一组算法（具体实现可能会添加自己的变体）。

表 7-2 STL 中可用的排序算法列表

| 排序算法 | 描述 |
| --- | --- |
| `sort` | 通用排序算法，可用于大多数容器。在大多数情况下应使用此算法。 |
| `stable_sort` | 一种稳定的排序过程，能保持容器中元素的相对位置。 |
| `partial_sort` | 仅对给定容器的一部分进行排序的算法。 |
| `partial_sort_copy` | 对原始容器的副本执行部分排序的算法。 |
| `is_sorted` | 如果给定容器已排序，则返回 true。在处理未知容器时非常有用。 |
| `nth_element` | 仅对容器中最大的元素之一进行排序的算法。 |

第一种排序模板是通用的 `sort` 函数。此函数可应用于存储在容器中的某个值范围，该范围由两个迭代器指定——一个指向范围的起始，另一个指向范围的结束。正如 STL 中常见的情况，容器可以是任何可迭代的对象，包括数组、向量、映射、集合以及其他容器模板。这类函数还可以接受一个比较函数作为参数，用于确定集合中对象的正确顺序。

例如，考虑一个日期类型。目标是能够对存储在标准 STL 容器中的日期类型对象进行排序。然而，要能够基于日期进行排序，你需要为底层的日期类提供一个比较函数。在 C++ 中，这是通过使用重载标准比较运算符的函数运算符来实现的。以下是一个简单的示例：
```
class Date {
public:
// 此处为其他公有方法...
bool operator<(const Date &d);
int year()  const { return m_year;  }
int month() const { return m_month; }
int day()   const { return m_day;   }
private:
int m_day;
int m_month;
int m_year;
};
bool Date::operator<(const Date &d)
{
if (m_year < d.m_year)
{
return true;
}
if (m_year == d.m_year and m_month < d.m_month)
{
return true;
}
if (m_year == d.m_year and m_month == d.m_month and
m_day < d.m_day)
{
return true;
}
return false;
}
bool operator<(const Date &a, const Date &b)
{
return a < b;
}
```
注意，这里有两个版本的 `<` 运算符。第一个版本是作为成员函数编写的。这是必要的，以便该运算符能够访问 `date` 类的私有成员数据。第二个版本的 `<` 运算符是一个自由函数，当第一个参数是常量对象时，它是必需的。自由函数的实现直接基于成员函数。
```
void sort_dates()
{
vector dates;
// ....  在此处初始化日期
std::sort(dates.begin(), dates.end()); //  执行比较
}
```
`sort_dates` 函数提供了一个使用标准排序模板的示例。在此版本中，使用了默认比较，在本例中由 `<` 运算符实现。但是，你也可以使用不同的比较函数，如下例所示：
```
bool year_comparison(const Date &a, const Date &b)
{
return a.year() < b.year();
}
```
这里，专门的比较仅使用你存储在每个 `date` 对象中的日期年份字段进行。该比较函数可以通过以下方式调用：
```
void sort_dates()
{
vector dates;
// ....
// 仅按年份进行比较
std::sort(dates.begin(), dates.end(), year_comparison);
}
```
在此实例中，由于你使用了专门的比较方法，因此需要显式提供一个比较函数。此排序过程的结果是一个日期序列，其中元素按年份递增顺序排列。

上述案例可用于说明稳定排序的用法。在稳定排序中，根据排序策略被视为相等的元素会保持与输入时相同的顺序。这在某些排序应用中是一个重要特性。因此，如果你想保持日期在一年内的相对排序位置，则应改用 `stable_sort` 模板函数。修改后的代码示例如下：

### 稳定排序日期

```cpp
void stable_sort_dates()
{
    vector dates;
    // .... 在此处初始化
    // 仅按年份进行比较，
    // 但保持相对顺序
    std::stable_sort(dates.begin(), dates.end(), year_comparison);
}
```

### 呈现频率数据

排序的一个简单应用体现在频率数据的呈现中。假设你有一个价格观测值的向量，目标是按照数据出现的频率来呈现这些价格数据。这种应用通常被称为数据直方图，即数据按频率递增的顺序呈现。

要解决这个问题，你可以使用 STL 容器和排序模板算法来重新组织结果。最终函数命名为 `compute_frequency`。算法的第一步是计算由数据区间定义的组数（bins）。为此，你将使用变量 `start`、`end` 和 `step size`。以下是实现代码：

```cpp
//
//  stl_alg.cpp
//  价格数据的排序算法
#include 
#include 
#include 
#include 
using std::vector;
using std::cout;
using std::endl;
using std::pair;
void compute_frequency(vector &prices, double start,
                       double end, double step)
{
    int nbins = int(std::abs(end-start)/step);
    vector> count(nbins, std::make_pair(0,0));
    for (int i=0; i<nbins; ++i)
    {
        count[i].second = i;
    }
    for (int i=0; i<prices.size(); ++i)
    {
        if (start <= prices[i]  && prices[i] <= end)
        {
            int pos = int((prices[i] - start)/step);
            count[pos].first++;
        }
    }
    std::sort(count.begin(), count.end());
    for (int i=0; i<nbins; ++i)
    {
        int k = count[i].second;
        cout << start + k * step << "-" << start + (k+1) * step
             << ": "  << count[i].first;
    }
}
```

向量 `count` 存储每个数据区间的频率。`count` 向量的每个元素有两个成员——第一个成员是频率，第二个成员是该区间的相对位置。这两个值以 `std::pair` 的形式存储，并且数字序列在一个 `for` 循环中被初始化。

下一步是存储频率计数。这在一个遍历给定范围的循环中完成，为每个数据点增加频率。最后，在收集完频率后，你可以使用 STL 的 `sort` 算法对它们进行排序，这里使用 `begin` 和 `end` 函数来定义排序范围。随后，频率连同各自的范围（已保存在索引变量中）一起输出到标准输出。

```cpp
// 直方图算法的示例测试
int frequency_test()
{
    vector prices = {32.3, 34, 35.6, 39.2,
                     38.7, 31.17, 33.14 };
    compute_frequency(prices, 31.0, 39.0, 0.1);
    return 0;
}
```

为了测试这段代码，我创建了一个示例函数 `frequency_test`，它使用一些数据点调用 `compute_frequency` 函数。代码执行的输出应如下所示：

```
31-31.1: 0
31.2-31.3: 0
31.3-31.4: 0
31.4-31.5: 0
33.3-33.4: 0
// ... 此处有更多数据 ...
38.9-39: 0
31.1-31.2: 1
32.2-32.3: 1
33.1-33.2: 1
34-34.1: 1
35.6-35.7: 1
38.7-38.8: 1
```

图 7-1 展示了一个直方图，它是根据函数 `frequency_test` 处理的样本数据计算得出的。在处理金融数据（如价格波动性）时，这种排序函数非常有用。

![../images/371837_2_En_7_Chapter/371837_2_En_7_Fig1_HTML.jpg](img/371837_2_En_7_Fig1_HTML.jpg)

**图 7-1** 显示给定函数 `frequency_test` 的样本数据中计算出的数值数量的直方图

### 复制容器数据

模板算法的另一个常见应用是将元素从一个容器复制到另一个容器。这可以通过使用 `copy` 模板算法轻松完成。该算法可以利用 C++ 语言已提供的通用转换技术，在不同类型的容器之间执行复制。

例如，可以将一个整数（`int`）容器复制到另一个仅保存 `double` 类型数字的容器中。考虑以下代码：

```cpp
void copy_int_to_double()
{
    vector ivector(100, 1);
    vector dvector(100);
    std::copy(ivector.begin(), ivector.end(), dvector.begin());
}
```

这里，两个向量 `ivector` 和 `dvector` 具有不同的类型。使用模板算法意味着你无需为可能作为 `copy` 函数参数的每种类型组合编写单独的函数。

该模板提供的另一个有用功能是将元素从现有容器复制到标准输出。为此，你需要用 `std::ostream_iterator` 对象包装标准输出（或任何其他流），该对象允许你遍历输出流。以下是一个简单显示 STL 容器内容的示例：

```cpp
void print_prices()
{
    vector prices(100);
    // 在此处初始化 prices
    std::copy(prices.begin(), prices.end(),
              std::ostream_iterator(cout));
}
```

`print_prices` 函数创建并初始化一个 `double` 类型的向量。然后，它将此向量的 `begin` 和 `end` 迭代器作为 `find` 的前两个参数传递。最后，第三个参数将标准输出流包装成 `double` 类型数据的迭代器。

如果你需要简化 `find`（以及许多其他类似算法）的使用，可以实现自己的模板算法来提取正确的 `begin` 和 `end` 迭代器。关于如何做到这一点，请参考以下模板函数示例：

```cpp
template
typename T::const_iterator find(const T &a, S val) {
    return std::find (a.begin(), a.end(), val);
}
```

此模板函数接收两个模板参数——第一个是容器类，第二个是值类型。这里展示的 `find` 模板将调用 `std::find`，并确保前两个参数是传入容器的 `begin` 和 `end`。此代码的调用方式与前面的示例类似：

```cpp
void find_value()
{
    vector values;
    // ... 初始化向量
    // 调用我们的模板
    vector::const_iterator result = find (values, 42);
    if (result == values.end())
    {
        cout << " 未找到该值 " << endl;
    }
    else
    {
        cout << " 找到的值为 " << *result << endl;
    }
}
```

最后，使用 `std::copy`，还可以将诸如 `list` 之类的容器模板转换为不同的容器类型，例如 `vector`。这种转换允许程序员轻松地将一种类型的容器转换为另一种类型，而无需为每种情况编写自定义代码。以下是一个示例：

```cpp
void from_list_to_vector(const list &l)
{
    vector values;
    // 将内容复制到目标数组 values
    std::copy(l.begin(), l.end(), values.begin());
    // 在此处对向量进行操作
}
```

在此示例中，函数接收一个整数类型的 `std::list`，并将列表中存储的内容复制到 `std::vector<int>` 中。由于 `std::copy` 是一个适用于不同容器类型的模板，你可以直接依赖标准库来执行所需的转换。

### 查找元素

在容器中查找元素是另一种常见操作，可借助 STL 算法完成。`find` 模板系列允许程序员使用不同的选项进行搜索。与往常一样，`find` 模板会根据其应用的具体容器进行优化，但这是由 STL 自动完成的。

首先，你有简单的 `find` 算法。该算法将两个迭代器作为参数，这两个迭代器指定了目标数据的起始和结束位置。下一个参数是你希望在给定容器中查找的常量值。如果找到该值，算法会返回一个指向所需位置的迭代器。如果未找到该值，算法会返回第二个迭代器，名为 `last`。以下是一个示例，展示了其工作原理：

# C++ STL 算法使用示例

## `std::find` 函数

```cpp
void find_value()
{
vector values;
// ...  初始化 vector
auto result = std::find(values.begin(),
values.end(), 42);
if (result == values.end())
{
cout << " 未找到该值 " << endl;
}
else
{
cout << " 找到的值为 " << *result << endl;
}
}
```

`find_value` 函数负责在整数 `vector` 中搜索特定数字。`values` 变量被声明为一个 `vector` 容器，并应根据需要进行初始化。接下来，你需要使用 `values` 返回的开始和结束迭代器来应用 `find` 函数。因此，前面的示例展示了如何搜索一个常量。该函数的返回值随后存储在一个 `vector` 迭代器中。如果此变量等于结束迭代器，则表明未找到该值。否则，将使用返回迭代器所指向的内容打印该值。

## `std::find_if` 函数与谓词

如果你使用条件查找，则需要另一种类型的搜索。在这种情况下，你应该使用 `find_if` 模板函数。此函数允许你使用“谓词”，换句话说，就是一个仅对所需值为真的条件选择语句。

例如，假设我尝试在容器中查找一个特定值，要求该值大于 100。这可以通过定义一个特定的谓词并将其作为最后一个参数传递给 `find_if` 函数模板来实现。可以按如下方式完成：

```cpp
bool greater_than_100(int num)
{
return num > 100;
}
void conditional_find()
{
vector values;
// ...  初始化 vector
auto result = std::find_if(values.begin(),
values.end(), greater_than_100);
if (result == values.end())
{
cout << " 未找到该值 " << endl;
}
else
{
cout << " 找到的值为 " << *result << endl;
}
}
```

首先，我引入了一个名为 `call_greater_than_100` 的新谓词函数。当作为参数传入的数字大于 100 时，此函数简单地返回 `true`。接下来，你可以看到 `conditional_find` 函数。此函数与前面的示例类似，但它使用了 `find_if` 模板函数。`find_if` 函数的第一个和第二个参数也决定了测试值的范围。最后一个参数只是一个指向之前介绍的谓词函数的指针。

另一种实现相同功能的方法是使用 `lambda` 函数，而不是普通函数。`lambda` 函数是一种 C++ 函数式元素，可以内联构建，并可以作为参数传递给其他函数本身。例如，无需创建像 `greater_than_100` 这样的单独函数，可以将相同的比较作为 `lambda` 函数传递。其语法是在函数开头放置方括号，而不是函数名：

```cpp
[](int num){return num > 100;}
```

空括号的语法便于记住不需要函数名。使用 `lambda` 表达式的上一个函数的完整版本可以编写如下：

```cpp
void conditional_find2()
{
std::vector values;
// ...  初始化 vector
auto result =  std::find_if(values.begin(), values.end(),
[](int num){return num > 100;});
if (result == values.end())
{
std::cout << " 未找到该值 " << std::endl;
}
else
{
std::cout << " 找到的值为 " << *result << std::endl;
}
}
```

**注意**

`find_if` 的最后一个参数可以是一个函数或一个函数对象。“函数对象”实现了函数调用运算符，因此可以使用类似于调用普通函数的语法来调用它。这类函数对象将在下一章中解释。对于 `find_if`，最后一个参数也可以是一个 `lambda` 表达式。

## 选择期权数据

本节展示了一个额外的示例，说明如何使用 STL 函数来加速期权数据处理。此示例展示了一个简单的期权实现，其中一个数据成员是到期天数。

让期权类定义如下：

```cpp
class StandardOption {
public:
StandardOption() : m_daysToExpiration() {}
StandardOption(int days);
StandardOption(const StandardOption &p);
~StandardOption();
StandardOption &operator=(const StandardOption &p);
int daysToExpiration() const { return m_daysToExpiration; }
// 其他函数成员在此...
private:
int m_daysToExpiration;
// 其他数据成员在此...
};
StandardOption::StandardOption(int days)
: m_daysToExpiration(days)
{
}
StandardOption::StandardOption(const StandardOption &p)
: m_daysToExpiration(p.m_daysToExpiration)
{
}
StandardOption::~StandardOption()
{
}
StandardOption &StandardOption::operator=(const StandardOption &p)
{
if (this != &p)
{
m_daysToExpiration = p.m_daysToExpiration;
}
return *this;
}
```

此类展示了一个标准期权的简化版本。到期天数存储在成员变量 `m_daysToExpiration` 中，并由 `daysToExpiration` 成员函数返回。你还可以看到该类提供的几个标准成员函数。

此示例的目标是——给定一个包含 `StandardOptions` 对象的容器——找到一组临近到期的期权（在此例中，“临近”定义为到期前十天）。此过程的第一步是定义一个谓词函数（返回布尔值的函数），该函数将被命名为 `is_expiring`。

```cpp
bool is_expiring(const StandardOption &opt)
{
return opt.daysToExpiration() < 10;
}
```

此函数简单地确定到期天数，如果满足给定条件，则谓词返回 `true`。

此谓词可用于查找所有满足临近到期属性的 `StandardOption` 类型对象。以下是借助 STL 算法实现此目的的方法：

```cpp
vector
find_expiring_options(vector &options)
{
vector result(options.size());
std::copy_if(options.begin(), options.end(),
result.begin(), is_expiring);
if (result.size())
{
cout << " 未找到临近到期的期权 " << endl;
}
return result;
}
```

首先，声明一个新的 `vector` 来保存结果。此 `vector` 的最终大小最多为 `options` `vector` 的大小。为了执行搜索，你可以使用 `std::copy_if` 算法。此模板算法将给定范围内的值复制到目标（`result`）中，只要该元素满足给定的谓词函数。由于你传递的函数仅对临近到期的期权返回 `true`，因此生成的 `vector` 将仅包含临近到期的期权，这些期权在函数末尾作为结果返回。

## C++20 中 STL 的改进

C++20 标准（以及 C++11 和 C++14）引入的 C++ 语言变化，使得 STL 模板的使用变得更加直接。第一个特性是 `auto` 关键字的使用，它在 C++11 中引入，但在最新标准中得到了强化。只要编译器能够推导出真实类型，`auto` 关键字就可以用来替代复杂类型。例如，像这样的代码

```cpp
std::vector::iterator it = std::find_if (myvector.begin(), myvector.end(), IsUpperCase);
```

现在可以被更简洁的版本替代：

```cpp
auto it = std::find_if (myvector.begin(),
myvector.end(), IsUpperCase);
```

但在 C++20 中，你也可以对函数的返回类型做同样的事情：

```cpp
auto find_my_value(auto myvector) -> auto {
return std::find_if (myvector.begin(),
myvector.end(), IsUpperCase);
}
```

这个特性使得处理 `STL` 头文件中声明的复杂数据类型变得更加容易。`C++17` 引入的另一个简化是能够为模板类推导类型。例如，与其写成

```cpp
std::vector<int> int_vector = {1, 2, 3, 4};
```

现在可以简单地移除模板参数的类型说明：

```cpp
std::vector int_vector = {1, 2, 3, 4};
```

这是可行的，因为编译器现在可以轻松地从初始化表达式的类型中确定 `vector` 容器的类型。

## 结论

模板允许程序员创建适用于不同数据类型的简洁代码。鉴于模板的优势，可以创建通用算法，这些算法也在核心 `STL` 库中实现。在本章中，你学习了 `C++` 标准库中提供的几种模板算法。你还学习了如何组合这些算法来为金融问题创建高效的代码。

首先，你看到了如何使用 `STL` 中最基本的函数模板。这些模板包括用于排序、复制、迭代和累加存储在 `STL` 容器中的值等任务的模板。

随后，你看到了如何将这些函数模板组合成可工作算法的示例。模板算法允许程序员充分利用 `C++` 模板库实现者所编码的现有高性能编程技术。

模板算法的使用导致了一种不同的编程风格，这种风格不仅仅依赖于面向对象的特性。较新版本的 `C++` 也支持函数式编程。在函数式编程风格中，问题是通过函数和函数对象的组合来解决的。在这类程序中，函数也被视为一等对象。以这种方式处理函数可以为你提供更灵活的方法来组织代码和解决问题。在下一章中，我将探讨函数式风格，并展示如何使用它来解决期权和衍生品中出现的金融问题。