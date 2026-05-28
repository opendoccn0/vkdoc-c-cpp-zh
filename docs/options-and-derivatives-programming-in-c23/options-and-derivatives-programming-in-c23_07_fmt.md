# 7. 用于衍生品编程的 STL

现代 C++ 金融编程大量使用基于模板的算法。许多与期权及其衍生品交易相关的基本算法都是通过函数和类模板实现的。这样做是因为模板在性能方面具有显著优势，并且能够提高代码复用性。

几种基于模板的算法直接内置于标准模板库（STL）中，STL 是 C++ 标准库的主要组成部分之一。因此，熟悉 STL 中算法的概念，并理解如何将它们用于和扩展到更复杂的应用，这一点非常重要。

在本章中，我将讨论 STL 算法以及它们如何在量化金融和其他编程项目中使用。特别是，我将尝试介绍这些基于模板的算法在实践中如何用于解决期权和其他金融衍生品的常见问题。阅读本章后，你将更好地理解 STL 如何与 C++ 库的其他部分交互，以及它如何为用该语言开发的类施加特定的结构。

以下是本章讨论的一些概念：

*   基于 STL 的算法：在此，我将介绍 STL 中算法的基本概念、它们如何与容器交互，以及它们的基本性能特征。
*   STL 上的函数式技术：STL 算法可以通过使用函数式编程风格来简化代码，在这种风格中，你可以将函数作为一等抽象对象使用。
*   在 STL 容器上工作：STL 算法的设计使其能与容器协同工作。你需要理解 STL 算法的使用模式，以及它们如何高效地使用标准 C++ 库提供的最常见容器。
*   高效的迭代器：算法与容器交互的另一种方式是通过使用迭代器。得益于 STL 算法提供的支持，开发者可以灵活地使用迭代器。
*   C++23 的改进：你还将了解最新的 C++ 标准如何使 STL 成为一个更高效、更易用的库。

## STL 算法简介

STL 提供了一组模板，可用于解决 C++ 编程中一些最常见的问题。在这些模板中，你会找到一系列算法，用于实现诸如复制、排序、选择、迭代以及向通用集合（如向量、集合、映射及其变体）添加元素等任务。

借助 STL 算法，C++ 设计者创建了一组操作通用集合的模板函数。一旦这些算法被实现为模板，开发者就可以自由地将它们用于任何满足其容器功能需求的类。例如，基于 STL，你可以创建任何自定义类的向量，并应用诸如 `sort` 和 `reverse` 之类的模板算法来操作这些对象，而无需编写任何额外的代码。表 7-1 列出了 STL 中可用的算法类型。

**表 7-1 STL 中可用的算法类型列表**

| 算法类型 | 描述 |
| --- | --- |
| 条件测试 | 对容器中的元素执行给定条件的测试。算法包括诸如 `all_of`（测试是否所有元素都为真）、`any_of`（测试给定元素中是否有任何一个为真）和 `none_of`（测试是否没有元素为真）等操作。 |
| 迭代 | 对容器中的每个元素执行操作，例如 `for_each` 算法。 |
| 搜索 | 在容器中查找元素：`find`、`find_if`、`find_if_not`、`find_first_of` 和 `search`。 |
| 计数 | 返回容器中的元素数量：`count` 和 `count_if`。 |
| 排序 | 将容器中的元素按定义的排序顺序排列：`sort`、`stable_sort` 和 `partial_sort`。 |
| 分区 | 根据给定的属性将容器分成两个范围：`partition`、`partition_copy` 和 `partition_stable`。 |
| 合并 | 执行两个已排序容器的合并：`merge`、`set_union`、`set_intersection` 和 `set_difference`。 |
| 二分查找 | 为每个 STL 容器实现二分查找。例如 `lower_bound`、`upper_bound` 和 `binary_search`。 |

STL 中的通用算法可以通过 `<algorithm>` 头文件导入到 C++ 应用程序中。这些算法中的大多数都直接作为模板在头文件中实现，因此它们可以供任何客户端代码使用，而无需外部二进制组件。

接下来的几节将描述一些作为 STL 算法实现的常见任务，并解释如何从客户端代码（包括金融应用程序）中使用它们。

## 排序

排序是许多算法共有的基本活动。因此，创建了排序模板，以便无需太多努力就能部署高性能的排序算法。重用排序算法还允许程序员避免重新创建众所周知的算法，以及避免在实现中引入错误的可能性。STL 算法正好提供了将排序策略应用于容器和其他数据结构所需的一切。

STL 有一组模板算法，可以对许多不同类型的容器执行排序。应根据容器的期望属性和其中存储的数据来选择正确的算法。为此，该库为你提供了多个选项，对应于不同的期望任务及其属性。作为开发者，你应该熟悉这些类型的排序算法。表 7-2 列出了 STL 中常用的一组算法（具体实现可能会添加自己的变体）。

**表 7-2 STL 中可用的排序算法列表**

| 排序算法 | 描述 |
| --- | --- |
| `sort` | 可用于大多数容器的通用排序算法。在大多数情况下应使用此算法。 |
| `stable_sort` | 一种稳定的排序过程，可保持容器中元素的相对位置。 |
| `partial_sort` | 仅对给定容器的一部分进行排序的算法。 |
| `partial_sort_copy` | 对原始容器的副本执行部分排序的算法。 |
| `is_sorted` | 如果给定容器已排序，则返回 true。这在处理未知容器时很有用。 |
| `nth_element` | 仅对容器中最大的元素之一进行排序的算法。 |

第一种排序模板是通用的 `sort` 函数。此函数可以应用于存储在容器中的一系列值，该范围由两个迭代器给出：一个用于范围的开始，另一个用于范围的结束。正如 STL 中通常发生的那样，容器可以是任何可以迭代的对象，包括数组、向量、映射、集合和其他容器模板。这种排序函数还可以将比较函数作为参数，该函数用于确定集合中对象的正确顺序。

例如，考虑一个日期类型。目标是能够对存储在标准 STL 容器中的日期类型对象进行排序。然而，为了能够基于日期进行排序，你需要为底层日期类提供一个比较函数。在 C++ 中，这是通过使用一个重载标准比较运算符的 C++ 类运算符来完成的。以下是一个简单的示例：

```
class Date {
public:
// 其他公有方法在此...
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

请注意，`<` 运算符有两个版本。第一个版本是作为成员函数编写的。这是必要的，以便该运算符可以访问 `Date` 类的私有成员数据。`<` 运算符的第二个版本是一个自由函数，当第一个参数是常量对象时，它是必需的。自由函数的实现直接基于成员函数。

```
void sort_dates()
{
vector dates;
// ....  在此处初始化日期
std::sort(dates.begin(), dates.end()); //  执行比较
}
```

`sort_dates` 函数提供了一个使用标准排序模板的示例。在此版本中，使用了默认的比较方式，本例中通过 `<` 运算符实现。不过，你也可以使用不同的比较函数，如下例所示：

```
bool year_comparison(const Date &a, const Date &b)
{
return a.year() < b.year();
}
```

此处，专门化的比较仅使用你存储在每一个 `Date` 对象中的日期年份字段进行。该比较函数可以通过以下方式调用：

```
void sort_dates()
{
vector dates;
// ....
// 仅按年份进行比较
std::sort(dates.begin(), dates.end(), year_comparison);
}
```

在这个实例中，由于你使用了专门的比较方法，因此需要显式提供一个比较函数。此排序过程的结果是一个日期序列，其中元素按年份递增顺序排列。

# C++ STL 排序与算法应用

上述案例可用于说明稳定排序的用法。在稳定排序中，相对于排序策略而言相等的元素，其出现顺序与输入时相同。这在某些排序应用中是一个重要特性。因此，如果你希望保持同一年份内日期的相对排序位置，则应改用 `stable_sort` 模板函数。修改后的代码示例如下：

```cpp
void stable_sort_dates()
{
    vector dates;
    // .... 在此处进行初始化
    // 仅按年份进行比较，
    // 但保持相对顺序
    std::stable_sort(dates.begin(), dates.end(), year_comparison);
}
```

### 呈现频率数据

排序的一个简单应用体现在频率数据的呈现中。假设你有一个价格观测值的向量，目标是按照这些价格出现的频率来呈现数据。这种应用通常被称为数据直方图；也就是说，数据按照频率递增的顺序呈现。

为了解决这个问题，你可以使用 STL 容器和排序模板算法来重新组织结果。最终的函数名为 `compute_frequency`。算法的第一步是计算由数据区间定义的组数（bins）。为此，你将使用变量 `start`、`end` 和 `step size`。以下是实现代码：

```cpp
//
//  stl_alg.cpp
//  价格数据的排序算法
#include <vector>
#include <iostream>
#include <algorithm>
#include <cmath>
using std::vector;
using std::cout;
using std::endl;
using std::pair;

void compute_frequency(vector<double> &prices, double start,
                       double end, double step)
{
    int nbins = int(std::abs(end-start)/step);
    vector<pair<int, int>> count(nbins, std::make_pair(0,0));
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

向量 `count` 存储了每个数据区间的频率。`count` 向量的每个元素有两个成员：第一个成员是频率，第二个成员是该区间的相对位置。这两个值以 STL `pair` 的形式存储，并且数字序列在一个 `for` 循环中完成初始化。

下一步是存储频率计数。这在一个遍历给定范围的循环中完成，对每个数据点的频率进行累加。最后，在收集完频率之后，你可以使用 STL 排序算法对它们进行排序，本例中使用了 `begin` 和 `end` 函数来定义排序范围。随后，频率连同各自的范围（已保存在索引变量中）一起输出到标准输出。

```cpp
// 直方图算法的示例测试
int frequency_test()
{
    vector<double> prices = {32.3, 34, 35.6, 39.2,
                             38.7, 31.17, 33.14 };
    compute_frequency(prices, 31.0, 39.0, 0.1);
    return 0;
}
```

为了测试这段代码，我创建了一个示例函数 `frequency_test`，它使用少量数据点调用了 `compute_frequency` 函数。代码执行的输出应如下所示：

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

图 7-1 展示了一个直方图，它是根据由 `frequency_test` 函数处理的样本数据计算得出的。在处理金融数据（如价格波动性）时，这种排序函数非常有用。

![](img/371837_3_En_7_Fig1_HTML.png)

一张散点图描绘了 y 与 x 之间的关系。数据点散布在图表中。部分图在 x 值为 7 到 15 之间达到峰值。

图 7-1

直方图，显示由 `frequency_test` 函数处理的样本数据中计算出的数值数量

## 复制容器数据

模板算法的另一个常见应用是将元素从一个容器复制到另一个容器。使用 `copy` 模板算法可以轻松完成此操作。该算法能够利用 C++ 语言已提供的通用转换技术，在不同类型的容器之间执行复制。

例如，可以将一个整数（`int`）容器复制到另一个仅保存 `double` 类型数字的容器中。请参考以下代码：

```cpp
void copy_int_to_double()
{
    vector<int> ivector(100, 1);
    vector<double> dvector(100);
    std::copy(ivector.begin(), ivector.end(), dvector.begin());
}
```

这里，向量 `ivector` 和 `dvector` 的类型不同。由于使用了模板算法，你无需为可能作为 `copy` 函数参数的每一种类型组合编写单独的函数。

该模板提供的另一个有用功能是将现有容器中的元素复制到标准输出。为此，你需要用一个 `std::ostream_iterator` 对象包装标准输出（或其他任何流），该对象允许你遍历输出流。以下是一个简单展示 STL 容器内容的示例：

```cpp
void print_prices()
{
    vector<double> prices(100);
    // 在此处初始化 prices
    std::copy(prices.begin(), prices.end(),
              std::ostream_iterator<double>(cout));
}
```

`print_prices` 函数创建并初始化了一个 `double` 类型的向量。然后，它将此向量的 `begin` 和 `end` 迭代器作为 `find` 的前两个参数传递。最后，第三个参数将标准输出流包装成一个用于 `double` 类型数据的迭代器。

如果需要简化 `find`（以及许多其他类似算法）的使用，你可以实现自己的模板算法来提取正确的 `begin` 和 `end` 迭代器。关于如何实现，请参考以下模板函数示例：

```cpp
template <typename T, typename S>
typename T::const_iterator find(const T &a, S val) {
    return std::find (a.begin(), a.end(), val);
}
```

此模板函数接收两个模板参数：第一个是容器类，第二个是值类型。这里展示的 `find` 模板将调用 `std::find`，并确保前两个参数是传入容器的 `begin` 和 `end`。此代码的调用方式与之前的示例类似：

```cpp
void find_value()
{
    vector<int> values;
    // ... 初始化向量
    // 调用我们的模板
    vector<int>::const_iterator result = find (values, 42);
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

最后，使用 `std::copy`，还可以将诸如 `list` 之类的容器模板转换为不同的容器类型，例如 `vector`。这种转换允许程序员轻松地将一种类型的容器转换为另一种类型，而无需为每种情况编写自定义代码。示例如下：

```cpp
void from_list_to_vector(const list<int> &l)
{
    vector<int> values;
    // 将内容复制到目标数组 values
    std::copy(l.begin(), l.end(), values.begin());
    // 在此处对向量进行操作
}
```

在此示例中，函数接收一个整数类型的 `std::list`，并将列表中存储的内容复制到一个 `std::vector<int>` 中。由于 `std::copy` 是一个适用于不同容器类型的模板，你可以直接依赖标准库来执行所需的转换。

## 查找元素

在容器中查找元素是另一种常见操作，可以借助 STL 算法完成。`find` 模板系列允许程序员使用不同的选项进行搜索。与往常一样，`find` 模板会根据其应用的具体容器进行优化，但这是由 STL 自动完成的。

首先，有简单的`find`算法。该算法将两个迭代器作为参数，指定目标数据的起始和结束位置。下一个参数是你希望在给定容器中查找的值。如果找到该值，算法将返回一个指向目标位置的迭代器。如果未找到该值，算法将返回第二个迭代器，名为`last`。以下是一个示例，说明其工作原理：

```
void find_value()
{
vector values;
// ... 初始化向量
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

`find_value`函数负责在整数向量中查找特定数字。`values`变量被声明为一个向量容器，并应根据需要进行初始化。接下来，你需要使用`values`返回的起始和结束迭代器来应用`find`函数。因此，前面的示例展示了如何查找一个常量数字。该函数的返回值随后存储在一个向量迭代器中。如果此变量对应于结束迭代器，则表明未找到该值。否则，将使用返回迭代器所指向的内容打印该值。

## 如果需要使用条件查找

如果需要使用条件查找，则需要进行另一种类型的搜索。在这种情况下，你应该使用`find_if`模板函数。此函数允许你使用一个*谓词*，换句话说，一个条件选择语句（也称为过滤器），该语句仅对所需值为真。

例如，假设我尝试在容器中查找一个特定值，要求该值大于100。这可以通过定义一个特定的谓词并将其作为最后一个参数传递给`find_if`函数模板来实现。可以按如下方式操作：

```
bool greater_than_100(int num)
{
return num > 100;
}
void conditional_find()
{
vector values;
// ... 初始化向量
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

首先，我引入了一个名为`greater_than_100`的新谓词函数。当作为参数传入的数字大于100时，此函数返回true。接下来，你可以看到`conditional_find`函数。此函数与前面的示例类似，但它使用了`find_if`模板函数。`find_if`函数的第一个和第二个参数也决定了测试值的范围。最后一个参数只是一个指向之前介绍的谓词函数的指针。

### 使用 lambda 函数

另一种实现相同功能的方法是使用lambda函数，而不是普通函数。*lambda函数*是一种C++函数式元素，可以内联构建，并作为参数传递给其他函数。例如，无需创建像`greater_than_100`这样的单独函数，你可以将相同的比较作为lambda函数传递。其语法是在函数开头放置方括号，而不是函数名：

```
[](int num){return num > 100;}
```

空括号的语法便于记住不需要函数名。使用lambda表达式的上一个函数的完整版本可以编写如下：

```cpp
void conditional_find2()
{
std::vector<int> values;
// ... 初始化向量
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

`find_if`的最后一个参数可以是一个函数或一个函数对象。*函数对象*实现了函数调用运算符，因此可以使用类似于调用普通函数的语法来调用它。这类函数对象将在下一章中解释。对于`find_if`而言，最后一个参数也可以是一个lambda表达式。

## 选择期权数据

本节展示了一个额外的示例，说明如何使用STL函数来加速期权数据处理。该示例展示了一个简单的期权实现，其中数据成员之一是到期天数。

假设期权类的定义如下：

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

该类呈现了标准期权的简化版本。到期天数存储在成员变量`m_daysToExpiration`中，并通过`daysToExpiration`成员函数返回。您还可以看到该类提供的几个标准成员函数。

本示例的目标是——给定一个包含`StandardOptions`对象的容器——找到一组临近到期的期权（在此例中，*临近*定义为到期前十天）。此过程的第一步是定义一个谓词函数（返回布尔值的函数），该函数将被命名为`is_expiring`。

```cpp
bool is_expiring(const StandardOption &opt)
{
return opt.daysToExpiration() < 10;
}
```

该函数简单地确定到期天数，如果满足给定条件，则谓词返回true。

此谓词可用于查找所有满足临近到期属性的`StandardOption`类型对象。以下是借助STL算法实现此目的的方法：

```cpp
vector<StandardOption>
find_expiring_options(vector<StandardOption> &options)
{
vector<StandardOption> result(options.size());
std::copy_if(options.begin(), options.end(),
result.begin(), is_expiring);
if (result.size())
{
cout << " 未找到临近到期的期权 " << endl;
}
return result;
}
```

首先，声明一个新的向量来保存结果。该向量的最终大小最多为`options`向量的大小。为了执行搜索，您可以使用`std::copy_if`算法。此模板算法将给定范围内的值复制到目标（result）中，前提是元素满足给定的谓词函数。由于您传递的函数仅对临近到期的期权返回true，因此结果向量将仅包含临近到期的期权，这些期权在函数末尾作为结果返回。

## C++23 中的 STL 改进

C++23标准（以及C++11和C++14）引入的C++语言变化使得STL模板的使用更加直接。第一个特性是在C++11中引入但在最新标准中得到强化的，即`auto`关键字的使用。只要编译器能够推导出真实类型，`auto`关键字就可以用来替代复杂类型。例如，像这样的代码

```cpp
std::vector<int>::iterator it = std::find_if (myvector.begin(), myvector.end(), IsUpperCase);
```

现在可以替换为更简单的版本：

```cpp
auto it = std::find_if (myvector.begin(),
myvector.end(), IsUpperCase);
```

但从 `C++23` 开始，您也可以对函数的返回类型执行相同操作：

```cpp
auto find_my_value(auto myvector) -> auto {
return std::find_if (myvector.begin(),
myvector.end(), IsUpperCase);
}
```

此特性使得处理 `STL` 头文件中声明的复杂数据类型变得更加容易。`C++17` 中引入的另一个简化是能够为模板类推导类型。例如，无需编写

```cpp
std::vector<int> int_vector = {1, 2, 3, 4};
```

现在可以简单地移除模板参数的类型说明：

```cpp
std::vector int_vector = {1, 2, 3, 4};
```

这是可行的，因为编译器现在可以轻松地从初始化表达式的类型中确定 `vector` 容器的类型。

### C++23 中的数组切片

数组切片指的是一种编程技术，允许您从数组或容器中提取元素的一部分或子范围。这是 `C++` 中的一个新特性，允许访问数组中的数据而无需进行复制。

其思想是创建一个序列元素子集的视图或引用，从而避免复制的开销。当您想要处理数组的一部分而不修改原始数据时，这非常有用。

值得注意的是，一些库和框架，例如 `GSL`（由微软设计的指南支持库）和提议的 `Ranges` 库，提供了在 `C++` 中处理数组切片的工具。这些库提供了函数和类型来操作和处理集合（包括数组和向量）中的范围或视图。

以下是在 `C++` 中使用切片功能的示例。

```cpp
#include <iostream>
#include <valarray>
int main() {
int arr[] = {1, 2, 3, 4, 5};
std::valarray<int> my_slice(5);
for (int i=0; i<5; ++i) {
my_slice[i] = arr[i];
}
// 访问切片中的元素
for (auto element : my_slice) {
std::cout << element << " ";
}
std::cout << std::endl;
// 修改切片中的元素
my_slice[1] = 10;
// 访问原始数组以验证修改
for (int element : arr) {
std::cout << element << " ";
}
std::cout << std::endl;
return 0;
}
```

这段代码展示了如何在同一个函数中混合使用数组和切片。原始数据存储在 `arr` 数组中。接下来，将这些值复制到 `my_slice` `valarray` 中。

`my_slice` 的类型被确定为整数类型的 `valarray`。`valarray` 类型是为了简化数字的存储以及与之相关的常见数学运算符而创建的。

接下来，代码使用 `std::slice` 函数生成一个切片（不执行任何元素复制）。

## 结论

模板允许程序员创建适用于不同数据类型的简洁代码。凭借模板的优势，可以创建通用算法，这些算法也在核心 `STL` 库中实现。在本章中，你学习了 `C++` 标准库中提供的几种模板算法。你还学习了如何组合这些算法，为金融问题创建高效的代码。

首先，你了解了如何使用 `STL` 中最基本的函数模板。这些模板包括用于排序、复制、迭代和累加 `STL` 容器中存储的值等任务的模板。

随后，你看到了如何将这些函数模板组合成可运行算法的示例。模板算法使程序员能够充分利用 `C++` 模板库实现者所编码的现有高性能编程技术。

模板算法的使用带来了一种不同的编程风格，这种风格并非完全依赖面向对象的特性。较新版本的 `C++` 也支持函数式编程。在函数式编程风格中，通过组合函数和函数对象来解决问题。在这类程序中，函数也被视为一等对象。以这种方式处理函数，可以为你提供更灵活的方法来组织代码和解决问题。在下一章中，我将探讨函数式风格，并展示如何使用它来解决期权和衍生品中出现的金融问题。