# 7. 关联容器

本章讨论关联容器，包括：

*   如何使用`std::set`

*   如何使用`std::multiset`

*   如何使用`std::map`

*   如何使用`std::multimap`

关联容器维护一个对象（或元素）的集合。与`std::vector`或`std::deque`等序列容器不同，关联容器使用比较函数来排列其元素。这种内部排列与元素的插入顺序无关。关联容器的主要优点是元素的插入、搜索和移除具有对数复杂度而非线性复杂度。

## 使用 std::set

`std::set`是一个关联容器，用于保存一组经过排序的唯一元素（或键）。从这个意义上说，`std::set`模拟了一个数学集合。`std::set`通常（但不一定）使用红黑树实现。红黑树类似于二叉树，主要区别在于它包含了额外的控制数据，以确保树保持（近似）平衡。与`std::vector`和`std::deque`等序列容器不同，你不能使用`operator[]`或`at()`直接访问`std::set`的元素，也不能通过迭代器更改`std::set`中元素的值。更改`std::set`中元素的值需要移除旧对象并插入一个新对象。

清单 7-1-1 展示了示例`Ch07_01_ex1()`的源代码。此函数演示了`std::set`的使用。在`Ch07_01_ex1()`的顶部附近，定义了`std::set<int> set1`，其对应的初始化列表提供了初始值。紧随其后的`MT::print_ctr()`语句打印了`set1`的元素。请注意结果部分中`set1`的元素是按升序打印的。`std::set`类默认的排序比较函数是`std::less<>`（即`operator<`）。你将在本章后面学习如何指定不同的比较函数。接下来的`std::println()`语句使用了`set1.size()`，它打印了`set1`中的元素数量。

```
//-------------------------------------------------------------------------
// Ch07_01_ex.cpp
//-------------------------------------------------------------------------
#include 
#include 
#include 
#include 
#include 
#include "Ch07_01.h"
#include "MT.h"
void Ch07_01_ex1()
{
const char* fmt1 = "{:d}  ";
constexpr size_t epl_max {5};
// 创建 set1 - 整数
std::set set1 {20, 40, 100, 50, 90, 70, 10, 30};
MT::print_ctr("\nset1 (初始值):\n", set1, fmt1, epl_max);
std::println("set1.size(): {:d}", set1.size());
// 使用 insert() 向 set1 添加更多元素
std::array vals1 {80, 50, 60};
for (auto val1 : vals1)
{
auto p = set1.insert(val1);
std::println("set1.insert({:d}) - 状态: {:s}", *p.first, p.second);
}
MT::print_ctr("\nset1 (插入后):\n", set1, fmt1, epl_max);
std::println("set1.size(): {:d}", set1.size());
// 创建 set2 - 字符串
const char* fmt2 = "{:s}  ";
std::set set2 {"New York", "Los Angeles", "Chicago",
"Houston", "Phoenix", "Philadelphia", "San Antonio", "San Diego"};
MT::print_ctr("\nset2 (初始值):\n", set2, fmt2, epl_max);
std::println("set2.size(): {:d}\n", set2.size());
// 使用 emplace() 向 set2 添加更多元素
std::array vals2 {"Dallas", "Phoenix", "Austin"};
for (const auto& val2 : vals2)
{
auto p = set2.emplace(val2);
std::println("set2.emplace(\"{:s}\") - 状态: {:s}", *p.first, p.second);
}
MT::print_ctr("\nset2 (放置后):\n", set2, fmt2, epl_max);
std::println("set2.size(): {:d}", set2.size());
}
```
清单 7-1-1 示例 `Ch07_01` – `Ch07_01_ex1()`

`Ch07_01_ex1()`中的下一个代码块使用`set1.insert()`将`vals1`的元素添加到`set1`。成员函数`std::set::insert()`返回一个`std::pair`。此`std::pair`的`first`元素包含一个指向已插入元素的常量迭代器，或一个指向`set`中现有元素的常量迭代器。`second`元素是一个`bool`值，表示新元素是否被插入（`true`）或是否已存在（`false`）。在这些插入操作之后，`MT::print_ctr()`按升序打印`set1`的元素。

与其他容器对象一样，可以使用放置操作将元素插入到`std::set`中，如后续代码块中`std::set<std::string> set2`所示。回想一下，`emplace()`插入通常比`insert()`更快，因为元素是使用容器提供的内存构造的。这样做通常可以避免额外的复制或移动操作。请注意，在范围`for`循环中，`set2.emplace()`也返回一个包含迭代器和`bool`值的`std::pair`。

在清单 7-1-2 中，函数`Ch07_01_ex2()`演示了更多的`std::set`插入操作。语句`std::set<std::string, std::greater<std::string>> set1`定义了一个保存`std::string`元素的`std::set`，但使用函数对象`std::greater<std::string>`进行比较。使用`std::greater<>`的效果是`set2`中的元素按降序而非升序排序。

```markdown
`void Ch07_01_ex2()`
{
`const char* fmt = "{:s}  ";`
`constexpr size_t epl_max {5};`
// 创建 `set1` - 使用 `std::greater` 进行排序
`std::set> set1 { "California",`
"Texas", "Florida", "New York", "Pennsylvania", "Illinois", "Ohio"};
`MT::print_ctr("\nset1 (初始值):\n", set1, fmt, epl_max);`
// 使用 `insert` 向 `set1` 添加更多元素
`std::array vals1`
{"Georgia", "Florida", "North Carolina", "Michigan"};
`set1.insert(vals1.begin(), vals1.end());`
`MT::print_ctr("\nset1 (insert 后):\n", set1, fmt, epl_max);`
// 使用 `insert_range` 向 `set1` 添加更多元素 (C++23)
`#ifdef __cpp_lib_containers_ranges`
`std::array vals2`
{"South Carolina", "Vermont", "Indiana"};
`set1.insert_range(vals2);`
`MT::print_ctr("\nset1 (insert_range 后):\n", set1, fmt, epl_max);`
`#else`
`std::println("\nstd::set::insert_range() 需要 C++23");`
`#endif`
// 使用迭代器访问 `set1` 的元素
`std::println("\nset1 (使用迭代器)");`
`for (auto iter = set1.begin(); iter != set1.end(); ++iter)`
{
//      `*iter += " test";`             // 错误 - 不允许修改
`std::println("{:s}", *iter);`
}
}
清单 7-1-2
示例 `Ch07_01` – `Ch07_01_ex2()`

在 `Ch07_01_ex2()` 的下一个代码块中，表达式 `set1.insert(vals1.begin(), vals1.end())` 将 `vals1` 中所有元素的副本插入到 `set1` 中。`Ch07_01_ex2()` 的最后一个代码块利用 `set1.insert_range(vals2)`^(²²) (C++23) 将 `vals2` 中元素的副本插入到 `set1` 中。在需要将整个范围的元素插入到 `std::set` 时，后一种插入方法显然更方便，前提是编译器支持它。

`Ch07_01_ex2()` 中的最后一个代码块展示了如何使用 `for` 循环和迭代器访问 `set1` 的元素。回顾之前的讨论，你不能通过迭代器更改 `std::set` 中元素的值。这就是表达式 `*iter += " test"` 被注释掉的原因。对于 `std::set`，由 `begin()` 和 `end()` 返回的迭代器是常量迭代器。`std::set` 类也使用双向迭代器（参见第 4 章），这意味着 `std::set` 不能与需要随机访问迭代器的 STL 算法一起使用，例如 `std::sort()` 或 `std::ranges::sort()`。

清单 7-1-3 展示了示例 `Ch07_01_ex3()` 的源代码。此示例重点介绍了 `std::set` 的关系运算符的使用。要使两个 `std::set<T>` 类型的对象相等，它们必须包含相同数量的元素，并且对应元素位置的值也必须相等。如果两个 `std::set<T>` 对象的大小不同，则会执行逐元素的字典序比较。此字典序比较使用为 `T` 定义的关系运算符执行，这可能与用于对 `std::set<T>` 元素进行排序的比较函数不同。

```cpp
void Ch07_01_ex3()
{
const char* fmt = "{:5d}";
constexpr size_t epl_max {10};
// 使用关系运算符
std::set set1 {100, 200, 300, 400, 500, 600};
std::set set2 {100, 200, 150, 400, 500, 600};
std::set set3 {100, 200, 300, 400, 500, 600};
std::set set4 {100, 200, 300, 450, 500, 600};
MT::print_ctr("\nset1 (初始值):\n", set1, fmt, epl_max);
MT::print_ctr("\nset2 (初始值):\n", set2, fmt, epl_max);
MT::print_ctr("\nset3 (初始值):\n", set3, fmt, epl_max);
MT::print_ctr("\nset4 (初始值):\n", set4, fmt, epl_max);
std::println("\nset1 == set2: {:s}", set1 == set2);
std::println("set1 != set2: {:s}", set1 != set2);
std::println("set1   set2: {:s}", set1 >  set2);
std::println("set1 >= set2: {:s}", set1 >= set2);
std::println("\nset1 == set3: {:s}", set1 == set3);
std::println("set1   set3: {:s}", set1 >  set3);
std::println("\nset1 == set4: {:s}", set1 == set4);
std::println("set1   set4: {:s}", set1 >  set4);
// 使用关系运算符（容器元素按 `operator>` 排序）
using set_t = std::set>;
set_t set5 {100, 300, 400, 200, 500};
set_t set6 {100, 300, 400, 200, 600};
set_t set7 {100, 300, 400, 200, 500};
MT::print_ctr("\nset5 (初始值):\n", set5, fmt, epl_max);
MT::print_ctr("\nset6 (初始值):\n", set6, fmt, epl_max);
MT::print_ctr("\nset7 (初始值):\n", set7, fmt, epl_max);
std::println("\nset5 == set6: {:s}", set5 == set6);
std::println("set5   set6: {:s}", set5 >  set6);
std::println("\nset5 == set7: {:s}", set5 == set7);
std::println("set5   set7: {:s}", set5 >  set7);
}
```
清单 7-1-3
示例 `Ch07_01` – `Ch07_01_ex3()`

示例 `Ch07_01_ex4()`，如清单 7-1-4 所示，演示了 `std::set::find()` 和 `std::set::erase()` 的用法。这些成员函数分别执行元素查找和移除操作。示例函数 `Ch07_01_ex4()` 还重点展示了 `std::set::contains()`（C++20）的用法。稍后将详细介绍此函数。
```


函数 `Ch07_01_ex4()` 的关键代码块是其两个 `for` 循环。在第一个 `for` 循环中，`set1.find(find_val)` 在 `set1` 中搜索元素 `find_val`。如果找到，`find()` 返回指向 `set1` 中 `find_val` 的常量迭代器；否则，`find()` 返回 `set1.end()`。要从 `set1` 中移除一个值，`Ch07_01_ex4()` 首先验证 `iter != set1.end()` 为 `true`。然后它使用 `set1.erase(iter)` 从 `set1` 中移除 `find_val`。`Ch07_04_ex1()` 中的第二个 `for` 循环执行 `set1.contains(contain_val)` 以判断 `set1` 是否包含元素 `contain_val`。如果 `contain_vals` 存在，成员函数 `contains()` 返回 `true`；否则返回 `false`。

```cpp
void Ch07_01_ex4()
{
    const char* fmt = "{}  ";
    constexpr size_t epl_max {5};
    // 创建字符串集合
    std::set set1 {"Wyoming", "Vermont", "Alaska", "North Dakota",
                   "South Dakota", "Delaware", "Rhode Island", "Montana", "Maine"};
    MT::print_ctr("\nset1 (初始值):\n", set1, fmt, epl_max);
    std::println("");
    // 使用 find 搜索 set1，若找到则移除
    std::array find_vals
    {"New Hampshire", "Alaska", "Hawaii", "Maine"};
    for (const std::string& find_val : find_vals)
    {
        std::print("set1.find(\"{:s}\") - ", find_val);
        if (auto iter = set1.find(find_val); iter != set1.end())
        {
            set1.erase(iter);
            std::println("已移除");
        }
        else
            std::println("未找到");
    }
    MT::print_ctr("\nset1 (执行移除操作后):\n", set1, fmt, epl_max);
    std::println("");
    // 使用 contains 搜索 set1 中的值 (C++20)
    std::array contains_vals
    {"Kansas", "South Dakota", "Nebraska"};
    for (const std::string& contain_val : contains_vals)
    {
        bool b = set1.contains(contain_val);
        std::println("set1.contains(\"{:s}\") - {:s}", contain_val, b);
    }
}
// 清单 7-1-4 示例 Ch07_01 – Ch07_01_ex4()
```

最后一个 `std::set` 示例函数 `Ch07_01_ex5()` 使用 `set::merge()` 来合并两个集合。在此示例中，如清单 7-1-5 所示，`std::set<double> set2` 中的值被合并到 `set1` 中。在执行 `set1.merge(set2)` 期间，`set2` 中的元素仅当它们尚未存在于 `set1` 中时才会被*移动*到 `set1`。如果你提前查看结果部分，请注意 `set2` 仍然包含 `std::numbers::sqrt2` 和 `std::numbers::pi`，因为这些值在合并之前已存在于 `set1` 中。

```cpp
void Ch07_01_ex5()
{
    using namespace std::numbers;
    const char* fmt = "{:8.4f}";
    // 创建测试集合
    std::set set1 {pi, e, inv_pi, sqrt2};
    std::set set2 {sqrt2, phi, pi, sqrt3, log2e};
    MT::print_ctr("\nset1 (初始值): ", set1, fmt);
    MT::print_ctr("set2 (初始值): ", set2, fmt);
    // 合并集合
    set1.merge(set2);
    MT::print_ctr("\nset1 (合并后): ", set1, fmt);
    MT::print_ctr("set2 (合并后): ", set2, fmt);
    // 清空 set1
    set1.clear();
    MT::print_ctr("\nset1 (清空后): ", set1, fmt);
}
// 清单 7-1-5 示例 Ch07_01 – Ch07_01_ex5()
```

`Ch07_01_ex5()` 中的最后一个代码块重点展示了 `std::set::clear()` 的用法。此成员函数从指定集合中移除所有元素。以下是源代码示例 Ch07_01 的结果^(²³)：


# 示例 Ch07_01 的结果

## 示例输出

```
----- 示例 Ch07_01 的结果 -----
----- Ch07_01_ex1() -----
set1 (初始值):
10  20  30  40  50
70  90  100
set1.size(): 8
set1.insert(80) - 状态: true
set1.insert(50) - 状态: false
set1.insert(60) - 状态: true
set1 (插入后):
10  20  30  40  50
60  70  80  90  100
set1.size(): 10
set2 (初始值):
Chicago  Houston  Los Angeles  New York  Philadelphia
Phoenix  San Antonio  San Diego
set2.size(): 8
set2.emplace("Dallas") - 状态: true
set2.emplace("Phoenix") - 状态: false
set2.emplace("Austin") - 状态: true
set2 (放置后):
Austin  Chicago  Dallas  Houston  Los Angeles
New York  Philadelphia  Phoenix  San Antonio  San Diego
set2.size(): 10
----- Ch07_01_ex2() -----
set1 (初始值):
Texas  Pennsylvania  Ohio  New York  Illinois
Florida  California
set1 (插入后):
Texas  Pennsylvania  Ohio  North Carolina  New York
Michigan  Illinois  Georgia  Florida  California
set1 (insert_range 后):
Vermont  Texas  South Carolina  Pennsylvania  Ohio
North Carolina  New York  Michigan  Indiana  Illinois
Georgia  Florida  California
set1 (使用迭代器)
Vermont
Texas
South Carolina
Pennsylvania
Ohio
North Carolina
New York
Michigan
Indiana
Illinois
Georgia
Florida
California
----- Ch07_01_ex3() -----
set1 (初始值):
100  200  300  400  500  600
set2 (初始值):
100  150  200  400  500  600
set3 (初始值):
100  200  300  400  500  600
set4 (初始值):
100  200  300  450  500  600
set1 == set2: false
set1 != set2: true
set1   set2: true
set1 >= set2: true
set1 == set3: true
set1   set3: false
set1 == set4: false
set1   set4: false
set5 (初始值):
500  400  300  200  100
set6 (初始值):
600  400  300  200  100
set7 (初始值):
500  400  300  200  100
set5 == set6: false
set5   set6: false
set5 == set7: true
set5   set7: false
----- Ch07_01_ex4() -----
set1 (初始值):
Alaska  Delaware  Maine  Montana  North Dakota
Rhode Island  South Dakota  Vermont  Wyoming
set1.find("New Hampshire") - 未找到
set1.find("Alaska") - 已移除
set1.find("Hawaii") - 未找到
set1.find("Maine") - 已移除
set1 (执行移除操作后):
Delaware  Montana  North Dakota  Rhode Island  South Dakota
Vermont  Wyoming
set1.contains("Kansas") - false
set1.contains("South Dakota") - true
set1.contains("Nebraska") - false
----- Ch07_01_ex5() -----
set1 (初始值):   0.3183  1.4142  2.7183  3.1416
set2 (初始值):   1.4142  1.4427  1.6180  1.7321  3.1416
set1 (合并后):   0.3183  1.4142  1.4427  1.6180  1.7321  2.7183  3.1416
set2 (合并后):   1.4142  3.1416
set1 (清空后):
```

# 使用 `std::multiset`

`std::multiset` 是一种关联容器，与 `std::set` 非常相似。与 `std::set` 一样，`std::multiset` 的插入、搜索和删除操作均在对数时间内完成。`std::multiset` 类也支持 `std::set` 的大部分相同成员函数。`std::multiset` 与 `std::set` 的主要区别在于，前者允许插入多个具有相同值的元素（或键）。

示例 `Ch07_02` 展示了使用 `std::multiset` 的一些操作。在代码清单 `7-2-1` 中，函数 `Ch07_02_ex1()` 首先创建了 `std::multiset<int> mset1`，其初始值由随附的初始化列表提供。创建 `mset1` 后，`Ch07_02_ex()` 使用 `mset1.insert()` 向 `mset1` 添加更多元素——包括已存在的元素。

### 代码清单 7-2-1

示例 `Ch07_02` – `Ch07_02_ex1()`

```
//-------------------------------------------------------------------------
// Ch07_02_ex.cpp
//-------------------------------------------------------------------------
#include 
#include 
#include 
#include 
#include "Ch07_02.h"
#include "MT.h"
void Ch07_02_ex1()
{
const char* fmt = "{:6d}";
constexpr size_t epl_max {10};
// 创建整数多重集合
std::multiset mset1 {20, 40, 100, 50, 90, 70, 10, 80, 30};
MT::print_ctr("\nmset1 (初始值):\n", mset1, fmt, epl_max);
std::println("mset1.size(): {:d}", mset1.size());
// 使用 insert 向 mset1 添加更多元素
mset1.insert(110);
mset1.insert(90);
mset1.insert(80);
mset1.insert(60);
MT::print_ctr("\nmset1 (插入后):\n", mset1, fmt, epl_max);
std::println("mset1.size(): {:d}", mset1.size());
// 使用 insert_range 向 mset1 添加更多元素 (C++23)
#ifdef __cpp_lib_containers_ranges
std::array vals1 {70, 80, 40, 80, 30};
mset1.insert_range(vals1);
MT::print_ctr("\nmset1 (insert_range 后):\n", mset1, fmt, epl_max);
std::println("mset1.size(): {:d}", mset1.size());
#else
std::println("\nstd::multiset::insert_range() 需要 C++23");
#endif
// 统计 mset1 中 count_val 的出现次数
int count_val {80};
auto n = mset1.count(count_val);
std::println("\nmset1.count({:d}) = {:d}", count_val, n);
}
```

`Ch07_02_ex1()` 中的下一个代码块使用 `mset1.insert_range(vals1)` (C++23) 将 `vals1` 中的值插入到 `mset1` 中。最后一个代码块演示了 `mset1.count(count_val)` 的用法，该函数返回 `mset1` 中等于 `count_val` 的元素数量。这里需要指出，`std::set` 类也包含一个 `count()` 成员函数，但该函数始终返回值为一。

代码清单 7-2-2 展示了示例 `Ch07_02_ex2()` 的源代码。该函数首先创建了一个名为 `mset1` 的 `std::multiset<std::string, std::greater<std::string>>`。与 `std::set` 类似，你可以更改 `std::multiset` 的比较函数；默认是 `std::less<T>()`。

```cpp
void Ch07_02_ex2()
{
const char* fmt = "{:12s}";
constexpr size_t epl_max {5};
// 字符串集合（使用 operator> 排序）
std::multiset<std::string, std::greater<std::string>> mset1
{"Pittsburg", "Atlanta", "Charlotte", "Denver", "Seattle", "Miami",
"Atlanta", "Dallas", "Denver", "Boise"};
MT::print_ctr("\nmset1 (初始值):\n", mset1, fmt, epl_max);
std::println("mset1.size(): {:d}", mset1.size());
// 使用 emplace 添加新元素
mset1.emplace("Portland");
mset1.emplace("Atlanta");
mset1.emplace("Cleveland");
mset1.emplace("Detroit");
MT::print_ctr("\nmset1 (emplace 后):\n", mset1, fmt, epl_max);
std::println("mset1.size(): {:d}", mset1.size());
// 使用值删除元素
mset1.erase("Atlanta");
MT::print_ctr("\nmset1 (第一次删除后):\n", mset1, fmt, epl_max);
std::println("mset1.size(): {:d}", mset1.size());
// 删除所有以 'D' 开头的城市
auto iter = mset1.begin();
while (iter != mset1.end())
{
// *iter 的类型是 std::string
if ((*iter)[0] == 'D')
iter = mset1.erase(iter);
else
++iter;
}
MT::print_ctr("\nmset1 (删除循环后):\n", mset1, fmt, epl_max);
std::println("mset1.size(): {:d}", mset1.size());
}
```

代码清单 7-2-2
示例 Ch07_02 – `Ch07_02_ex2()`

`Ch07_02_ex2()` 中的下一个代码块使用 `std::multiset::emplace()` 向 `mset1` 添加更多元素。要从 `std::multiset` 中删除元素，可以使用 `std::multiset::erase()`。请注意，执行 `mset1.erase("Atlanta")` 会从 `mset1` 中删除*所有* `std::string("Atlanta")` 的出现。

`Ch07_02_ex2()` 中的最后一个代码块包含一个 `while` 循环，该循环从 `mset1` 中删除所有以 `'D'` 开头的城市名称。请注意，`iter` 的使用方式与任何其他迭代器相同；它使用 `mset1.begin()` 初始化，当 `iter != mset1.end()` 为 `false` 时循环终止。在 `while` 循环内，将 `iter` 指向的 `std::string` 的第一个字母与 `'D'` 进行比较；如果相等，则执行 `iter = mset1.erase(iter)` 从 `mset1` 中删除 `iter` 指向的元素。这里需要认识到的重要一点是，`mset1.erase(iter)` 返回一个指向 `mset1` 中下一个元素的迭代器值。这就是为什么仅当 `(*iter)[0] == 'D'` 为 `false` 时才执行 `++iter`。以下是源代码示例 Ch07_02 的结果：

```
----- 示例 Ch07_02 的结果 -----
----- Ch07_02_ex1() -----
mset1 (初始值):
10    20    30    40    50    70    80    90   100
mset1.size(): 9
mset1 (插入后):
10    20    30    40    50    60    70    80    80    90
90   100   110
mset1.size(): 13
mset1 (insert_range 后):
10    20    30    30    40    40    50    60    70    70
80    80    80    80    90    90   100   110
mset1.size(): 18
mset1.count(80) = 4
----- Ch07_02_ex2() -----
mset1 (初始值):
Seattle     Pittsburg   Miami      Denver      Denver
Dallas      Charlotte   Boise       Atlanta    Atlanta
mset1.size(): 10
mset1 (emplace 后):
Seattle     Portland    Pittsburg   Miami      Detroit
Denver      Denver      Dallas      Cleveland   Charlotte
Boise       Atlanta     Atlanta     Atlanta
mset1.size(): 14
mset1 (第一次删除后):
Seattle     Portland    Pittsburg   Miami      Detroit
Denver      Denver      Dallas      Cleveland   Charlotte
Boise
mset1.size(): 11
mset1 (删除循环后):
Seattle     Portland    Pittsburg   Miami      Cleveland
Charlotte   Boise
mset1.size(): 7
```

## 使用 `std::map`

`std::map<Key, T>` 是一个管理键值对的关联容器。`std::map<Key, T>` 与 `std::set<T>` 的主要区别在于，前者管理的元素*同时*包含一个唯一的 `Key` 和一个类型为 `T` 的数据值。`std::map` 与 `std::set` 的相似之处包括以下几点：

*   `std::map` 通常使用红黑树实现。

*   `std::map<Key, T>` 的元素使用唯一键和 `std::less<Key>` 进行排序。函数对象可以被重写。

*   常见的操作，如插入、搜索和删除，具有对数性能而非线性性能。

*   `std::map<Key, T>` 类支持双向迭代器。

*   `std::map<Key, T>` 元素的键不能被更改。要修改元素的键，必须移除旧的键值元素并插入一个新的。`std::map<Key, T>` 元素的值部分可以在原地修改。

清单 7-3-1 展示了第一个 `std::map` 示例的源代码。该示例以声明 `std::map<int, std::string> map1` 开始。请注意，`map1` 的键是 `int` 类型，而值是 `std::string` 类型。同时，`map1` 的初始化列表包含整数和文本字符串对。在声明 `map1` 之后，调用了 `MT::print_map()`（参见 `Common/MT.h`），该函数用于打印 `std::map` 的元素。紧随其后的 `std::println()` 语句使用了 `map1.size()`。这个成员函数返回 `map1` 中的元素数量。


```
//-------------------------------------------------------------------------
// Ch07_03_ex.cpp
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
#include "Ch07_03.h"
#include "MT.h"
#include "RGB.h"
void Ch07_03_ex1()
{
constexpr size_t epl_max {5};
const char* fmt1 = "[{:3d}, ";
const char* fmt2 = "{: map1
{{0, "zero"}, {1, "one"}, {2, "two"}, {3, "three"}, {4, "four"},
{5, "five"}, {6, "six"}, {7, "seven"}, {8, "eight"}, {9, "nine"}};
MT::print_map("\nmap1 (初始值):\n", map1, fmt1, fmt2, epl_max);
std::println("map1.size(): {:d}", map1.size());
// 使用 operator[] 修改值（键是 const 的）
map1[0] = "null";
map1[1] = "eins";
map1[2] = "zwei";
map1[3] = "drei";
MT::print_map("\nmap1 (修改后):\n", map1, fmt1, fmt2, epl_max);
std::println("map1.size(): {:d}", map1.size());
// 使用 operator[] 添加新元素
map1[10] = "zehn";
map1[11] = "elf";
MT::print_map("\nmap1 (插入后):\n", map1, fmt1, fmt2, epl_max);
std::println("map1.size(): {:d}", map1.size());
// 使用 at() - 如果键无效则抛出 std::out_of_range 异常
std::println("\nmap1.at(2):  {}", map1.at(2));
std::println("map1.at(11): {}", map1.at(11));
//  std::println("map1.at(47): {}", map1.at(47));       // 抛出异常
// 删除元素
map1.erase(5);
map1.erase(6);
MT::print_map("\nmap1 (删除操作后):\n", map1, fmt1, fmt2, epl_max);
std::println("map1.size(): {:d}", map1.size());
// 清空 map
map1.clear();
MT::print_map("\nmap1 (清空后):\n", map1, fmt1, fmt2, epl_max);
std::println("map1.size(): {:d}", map1.size());
}
清单 7-3-1
示例 Ch07_03 – Ch07_03_ex1()
```

下一个代码块使用 `operator[]` 来修改 `map1` 中元素的值。例如，表达式 `map1[0] = "null"` 将键 `0` 的值从 `"zero"` 改为 `"null"`。你也可以利用 `operator[]` 向 `std::map` 添加新的键值对。表达式 `map1[10] = "zehn"` 向 `map1` 添加了一个新元素，其键值为 `10`，值为 `"zehn"`。随后的 `std::println()` 语句使用 `map1.at(2)` 和 `map1.at(11)` 分别打印与键 `2` 和 `11` 关联的值。与其他容器一样，如果提供的键无效，`std::map::at()` 会抛出异常。要观察这一点，请取消包含 `map1.at(47)` 的行的注释并运行代码。

`Ch07_03_ex1()` 应用 `map1.erase(5)` 和 `map1.erase(6)` 从 `map1` 中移除键为 `5` 和 `6` 的元素。`Ch07_03_ex1()` 中的最后一个代码块演示了 `map1.clear()` 的使用，它会移除 `map1` 中的所有元素。

下一个 `std::map` 示例，如清单 7-3-2 所示，以实例化 `std::map<std::string_view, std::string> map1` 开始执行。`map1` 中的每个键值对将一个唯一的三个字符的机场代码与机场名称分组。在初始化 `map1` 之后，`Ch07_03_ex2()` 使用表达式 `map1["SYD"] = "Sydney Airport (Sydney, Australia)"`，向 `map1` 添加了一个新的键值对。请注意，对于 `std::map`，提供给 `operator[]` 的键类型必须与 `std::map` 的键类型匹配，或者必须存在合适的转换。对于当前示例，类 `std::string_view` 定义了一个接受 `const char*` 类型参数的构造函数。


# 清单 7-3-2

## 示例 Ch07_03 – `Ch07_03_ex2()`

```cpp
void Ch07_03_ex2()
{
constexpr size_t epl_max {1};
const char* fmt1 = "[{:3s}, ";
const char* fmt2 = "{:³⁵s}] ";
// 初始化 map
std::map map1
{{"ORD", "O'Hare International (Chicago, IL USA)"},
{"LHR", "Heathrow Airport (London, England UK)"},
{"ZRH", "Flughafen Zurich (Zurich, Switzerland)"},
{"AKL", "Auckland Airport (Auckland, New Zealand)"}};
MT::print_map("\nmap1 (初始值):\n", map1, fmt1, fmt2, epl_max);
std::println("map1.size(): {:d}", map1.size());
// 使用新键插入元素
map1["SYD"] = "Sydney Airport (Sydney, Australia)";
MT::print_map("\nmap1 (插入 SYD 后):\n", map1, fmt1, fmt2, epl_max);
std::println("map1.size(): {:d}", map1.size());
// 使用 emplace 插入新元素
//
// 注意：emplace 返回 std::pair
//       返回的迭代器指向 std::pair
auto [iter1, status1] = map1.emplace
( std::make_pair("NRT", "Narita International (Tokyo, Japan)") );
if (status1)
{
std::println("\nmap1.emplace - 新元素已添加到 map1");
std::println("key = '{}' value: '{}'", iter1->first, iter1->second);
}
else
{
std::println("\nmap1.emplace - 元素键已存在于 map1 中");
std::println("key = '{}' value: '{}'", iter1->first, iter1->second);
}
// 使用 try_emplace 插入新元素
auto [iter2, status2] = map1.try_emplace
("DXB", "Dubai International Airport (Dubai, UAE)");
if (status2)
{
std::println("\nmap1.try_emplace - 新元素已添加到 map1");
std::println("key = '{}' value: '{}'", iter2->first, iter2->second);
}
else
std::println("\nmap1.try_emplace - 元素键已存在于 map1 中");
MT::print_map("\nmap1 (emplace 操作后):\n", map1, fmt1, fmt2, epl_max);
std::println("map1.size(): {:d}", map1.size());
std::println("");
// 使用键值和 find() 搜索 map
std::array keys {"ZRH", "LAX", "MCO", "AKL"};
for (const std::string_view& key : keys)
{
std::print("key: '{:3s}' - ", key);
if (auto iter = map1.find(key); iter != map1.end())
std::println("found [{:3s}, {:35s}]", iter->first, iter->second);
else
std::println("not found");
}
}
```

`Ch07_03_ex2()` 中的后续代码块使用 `std::map::emplace()` 向 `map1` 添加了另一个元素。表达式

```cpp
auto [iter1, status1] = map1.emplace
( std::make_pair("NRT", "Narita International (Tokyo, Japan)") );
```

将一个新元素插入到 `map1` 中，键为 `"NRT"`。成员函数 `emplace()` 返回一个类型为 `std::pair<iterator, bool>` 的值。请注意，这里利用了结构化绑定来解包 `std::pair` 的元素。对于当前示例，结构化绑定^(²⁴) 结构会执行 `iter1 = get<0>(pair_emp)` 和 `status1 = get<1>(pair_emp)`，其中 `pair_emp` 是由 `emplace()` 返回的 `std::pair<iterator, bool>`。如果 `status1` 为 `true`，则 `emplace()` 操作成功地将新元素插入到 `map1` 中，并且 `iter1` 指向 `map1` 中的一个 `std::pair<std::string_view, std::string>` 节点（即被插入的元素）。请注意，随后的 `std::println()` 语句使用 `iter1->first` 和 `iter1->second` 来打印新插入元素的键和值。如果 `status1` 为 `false`，则该键已存在于 `map1` 中，并且 `iter1` 指向该元素。

`Ch07_03_ex2()` 中的下一个代码块演示了 `try_emplace()` 的用法。请注意，`try_emplace()` 需要分开的键和值参数；没有接受 `std::pair<Key, T>` 对象的重载。在执行层面，`emplace()` 和 `try_emplace()` 的主要区别在于，后者会首先检查指定的键是否已存在于映射中。如果存在，`try_emplace()` 不执行任何操作。否则，它会构造值对象并将键值对插入到映射中。成员函数 `emplace()` 在检查 `std::map` 中是否存在键*之前*就构造值对象。在需要频繁插入已存在键的使用场景中，这种执行顺序可能不是最优的。

`Ch07_03_ex2()` 中的最后一个代码块演示了 `std::map::find()` 的用法。该成员函数在 `std::map` 中搜索指定的键，如果找到该键，则返回指向该键值对的迭代器；否则，`find()` 返回 `end()`。

## 清单 7-3-3-1

### 类 `RGB` 的源代码

清单 7-3-3-1 展示了类 `RGB` 的源代码，该类稍后将在示例 `Ch07_03_ex3()` 中使用。类 `RGB` 是一个简单的类，它包含颜色的红、绿、蓝分量。请注意，该类定义了两个参数化构造函数；第一个构造函数需要为颜色分量 `r`、`g` 和 `b` 提供不同的 `uint8_t` 值，而第二个构造函数接受一个单一的 `uint32_t`^(²⁵) 值。另外，请注意，对于类 `RGB`，`operator<=>` 和 `operator==`（任意地）比较颜色的 `uint32_t` 值。

# 示例 Ch07_03

## 代码清单

```
//-------------------------------------------------------------------------
// RGB.h
//-------------------------------------------------------------------------
#ifndef RGB_H_
#define RGB_H_
#include 
#include 
#include 
#include 
#include 
class RGB
{
friend struct std::formatter;
public:
RGB() = default;
RGB(uint8_t r, uint8_t g, uint8_t b) : m_R{r}, m_G{g}, m_B{b} {};
RGB(uint32_t color)
{
m_B = color & 0xFF;
m_G = (color >> 8) & 0xFF;
m_R = (color >> 16) & 0xFF;
}
// 访问器
uint8_t R() const { return m_R; }
uint8_t B() const { return m_B; }
uint8_t G() const { return m_G; }
uint8_t& R() { return m_R; };
uint8_t& G() { return m_G; };
uint8_t& B() { return m_B; };
uint32_t ValUint() const { return (m_R (const RGB& rgb1, const RGB& rgb2)
{ return rgb1.ValUint()  rgb2.ValUint(); }
friend bool operator==(const RGB& rgb1, const RGB& rgb2)
{ return rgb1.ValUint() == rgb2.ValUint(); }
friend std::ostream& operator struct std::formatter : std::formatter
{
constexpr auto parse(std::format_parse_context& pc)
{ return pc.begin(); }
auto format(const RGB& rgb, std::format_context& fc) const
{ return std::format_to(fc.out(), "{}", rgb.to_str()); }
};
#endif
//-------------------------------------------------------------------------
// RGB.cpp
//-------------------------------------------------------------------------
#include 
#include 
#include "RGB.h"
std::string RGB::to_str(bool use_hex) const
{
std::string s {};
if (use_hex)
{
uint32_t c = ValUint();
std::format_to(std::back_inserter(s), "0x{:06X}", c);
}
else
{
std::format_to(std::back_inserter(s), "({:3d},{:3d},{:3d})",
m_R, m_G, m_B);
}
return s;
}
```

清单 7-3-3-1

## 说明

示例 `Ch07_03_ex3()` 的源代码，如清单 7-3-3-2 所示，以 `std::map` 别名 `cmap_lt_t` 和 `cmap_gt_t` 的定义开头。这两种类型的区别在于，前者使用 `std::less<std::string_view>` 作为其比较函数，而后者使用 `std::greater<std::string_view>`。`cmap_lt_t` 和 `cmap_gt_t` 都使用类型为 `std::string_view` 的键和类型为 `RGB` 的值。接下来在清单 7-3-3-2 中是模板函数 `print_colors()` 的定义，该函数用于打印 `cmap_lt_t` 或 `cmap_gt_t` 映射的颜色。

```
using cmap_lt_t = std::map>;
using cmap_gt_t = std::map>;
template 
void print_colors(const char* msg, const T& colors)
{
std::print("{:s}", msg);
for (const auto& color : colors)
std::println("{:  colors1: {:s}", colors2 >  colors1);
colors2.emplace("Lime", 0x00FF00);
print_colors("\nmap colors2 (emplace 之后):\n", colors2);
std::println("\ncolors2 == colors1: {:s}", colors2 == colors1);
std::println("colors2   colors1: {:s}", colors2 >  colors1);
// 使用 insert_range 添加更多颜色 (C++23)
#ifdef __cpp_lib_containers_ranges
auto more_colors = { std::pair
{"Black", RGB {0x00000}}, {"Gray", RGB {0x808080}},
{"LightGray", RGB {0xD3D3D3}}, {"White", RGB {0xFFFFFF}} };
colors2.insert_range(more_colors);
print_colors("\nmap colors2 (初始 insert_range):\n", colors2);
#else
std::println("\nstd::map::insert_range() 需要 C++23");
#endif
// 使用 std::greater 创建新映射以进行键排序
cmap_gt_t colors3(colors2.begin(), colors2.end());
print_colors("\nmap colors3 (初始值):\n", colors3);
// 无效表达式 - 不同的模板类型
//  cmap_gt_t colors3(colors2);     // 编译器错误
//  bool colors3 < colors1;         // 编译器错误
}
```

清单 7-3-3-2

函数 `Ch07_03_ex3()` 首先创建了 `cmap_lt_t` 类型的映射 `colors1` 和 `colors2`。接下来的语句演示了如何使用各种关系运算符对 `colors1` 和 `colors2` 进行操作。关系运算符之后的代码块执行了 `colors2.insert_range(more_colors)`（C++23）。该表达式将 `more_colors` 中的 `std::pair<std::string_view, RGB>` 对象插入到 `colors2` 中。`Ch07_03_ex3()` 中最后一个可执行代码块利用 `cmap_gt_t colors3(colors2.begin(), colors2.end())` 来实例化 `colors3`。请注意结果部分，`colors2` 包含与 `colors1` 相同的元素，但这些元素按降序排列。这里需要指出的是，`cmap_lt_t` 和 `cmap_gt_t` 是不同的 C++ 类型。这意味着某些操作（例如 `Ch07_03_ex3()` 末尾被注释掉的语句所示）会产生编译器错误。`colors3` 的构造函数是有效的，因为映射 `cmap_lt_t colors2` 和 `cmap_gt_t colors3` 都使用了相同的键值类型。

Ch07_03 的最后一个示例函数，如清单 7-3-4 所示，首先创建了 `cmap_lt_t colors1` 和 `cmap_gt_t colors2`。在调用 `print_colors()` 之后，`Ch07_03_ex4()` 使用表达式 `colors1.merge(colors2)` 将 `colors2` 中的元素合并到 `colors1` 中。尽管 `colors1` 和 `colors2` 的类型不同，但该表达式是有效的，因为 `cmap_lt_t` 和 `cmap_gt_t` 都使用 `std::string_view` 和 `RGB` 作为映射的键值对。请注意结果部分，在映射合并之后，`colors2` 包含的是合并操作之前存在于 `colors1` 中的元素。

```cpp
void Ch07_03_ex4()
{
// 创建并打印映射
cmap_lt_t colors1
{{"Red", 0xFF0000}, {"Maroon", 0x800000}, {"Green", 0x008000},
{"Yellow", 0xFFFF00}};
cmap_gt_t colors2
{{"Aqua", 0x00FFFF}, {"Teal", 0x008080}, {"Yellow", 0xFFFF00},
{"Red", 0xFF0000}, {"White", 0xFFFFFF}};
print_colors("\n 映射 colors1 (初始值):\n", colors1);
print_colors("\n 映射 colors2 (初始值):\n", colors2);
// 合并映射 - 可行，因为 colors1 和 colors2 使用相同的键值类型
colors1.merge(colors2);
print_colors("\n 映射 colors1 (合并后):\n", colors1);
print_colors("\n 映射 colors2 (合并后):\n", colors2);
}
// 清单 7-3-4
// 示例 Ch07_03 – Ch07_03_ex4()
```

以下是源代码示例 Ch07_03 的结果：

```
----- 示例 Ch07_03 的结果 -----
----- Ch07_03_ex1() -----
map1 (初始值):
[  0, zero  ] [  1, one   ] [  2, two   ] [  3, three ] [  4, four  ]
[  5, five  ] [  6, six   ] [  7, seven ] [  8, eight ] [  9, nine  ]
map1.size(): 10
map1 (修改后):
[  0, null  ] [  1, eins  ] [  2, zwei  ] [  3, drei  ] [  4, four  ]
[  5, five  ] [  6, six   ] [  7, seven ] [  8, eight ] [  9, nine  ]
map1.size(): 10
map1 (插入后):
[  0, null  ] [  1, eins  ] [  2, zwei  ] [  3, drei  ] [  4, four  ]
[  5, five  ] [  6, six   ] [  7, seven ] [  8, eight ] [  9, nine  ]
[ 10, zehn  ] [ 11, elf   ]
map1.size(): 12
map1.at(2):  zwei
map1.at(11): elf
map1 (擦除操作后):
[  0, null  ] [  1, eins  ] [  2, zwei  ] [  3, drei  ] [  4, four  ]
[  7, seven ] [  8, eight ] [  9, nine  ] [ 10, zehn  ] [ 11, elf   ]
map1.size(): 10
map1 (清空后):

map1.size(): 0
----- Ch07_03_ex2() -----
map1 (初始值):
[AKL, 奥克兰机场 (奥克兰, 新西兰)]
[LHR, 希思罗机场 (伦敦, 英格兰, 英国)]
[ORD, 奥黑尔国际机场 (芝加哥, 伊利诺伊州, 美国)]
[ZRH, 苏黎世机场 (苏黎世, 瑞士)]
map1.size(): 4
map1 (插入 SYD 后):
[AKL, 奥克兰机场 (奥克兰, 新西兰)]
[LHR, 希思罗机场 (伦敦, 英格兰, 英国)]
[ORD, 奥黑尔国际机场 (芝加哥, 伊利诺伊州, 美国)]
[SYD, 悉尼机场 (悉尼, 澳大利亚) ]
[ZRH, 苏黎世机场 (苏黎世, 瑞士)]
map1.size(): 5
map1.emplace - 新元素已添加到 map1
键 = 'NRT' 值: '成田国际机场 (东京, 日本)'
map1.try_emplace - 新元素已添加到 map1
键 = 'DXB' 值: '迪拜国际机场 (迪拜, 阿联酋)'
map1 (放置后):
[AKL, 奥克兰机场 (奥克兰, 新西兰)]
[DXB, 迪拜国际机场 (迪拜, 阿联酋)]
[LHR, 希思罗机场 (伦敦, 英格兰, 英国)]
[NRT, 成田国际机场 (东京, 日本)]
[ORD, 奥黑尔国际机场 (芝加哥, 伊利诺伊州, 美国)]
[SYD, 悉尼机场 (悉尼, 澳大利亚) ]
[ZRH, 苏黎世机场 (苏黎世, 瑞士)]
map1.size(): 7
键: 'ZRH' - 已找到 [ZRH, 苏黎世机场 (苏黎世, 瑞士)]
键: 'LAX' - 未找到
键: 'MCO' - 未找到
键: 'AKL' - 已找到 [AKL, 奥克兰机场 (奥克兰, 新西兰)]
----- Ch07_03_ex3() -----
映射 colors1 (初始值):
Blue       0x0000FF
Cyan       0x00FFFF
Green      0x008000
Magenta    0xFF00FF
Red        0xFF0000
Yellow     0xFFFF00
映射 colors2 (初始值):
Blue       0x0000FF
Cyan       0x00FFFF
Green      0x008000
Magenta    0xFF00FF
Red        0xFF0000
Yellow     0xFFFF00
colors2 == colors1: true
colors2   colors1: false
映射 colors2 (放置后):
Blue       0x0000FF
Cyan       0x00FFFF
Green      0x008000
Lime       0x00FF00
Magenta    0xFF00FF
Red        0xFF0000
Yellow     0xFFFF00
colors2 == colors1: false
colors2   colors1: false
映射 colors2 (初始 insert_range):
Black      0x000000
Blue       0x0000FF
Cyan       0x00FFFF
Gray       0x808080
Green      0x008000
LightGray  0xD3D3D3
Lime       0x00FF00
Magenta    0xFF00FF
Red        0xFF0000
White      0xFFFFFF
Yellow     0xFFFF00
映射 colors3 (初始值):
Yellow     0xFFFF00
White      0xFFFFFF
Red        0xFF0000
Magenta    0xFF00FF
Lime       0x00FF00
LightGray  0xD3D3D3
Green      0x008000
Gray       0x808080
Cyan       0x00FFFF
Blue       0x0000FF
Black      0x000000
----- Ch07_03_ex4() -----
映射 colors1 (初始值):
Green      0x008000
Maroon     0x800000
Red        0xFF0000
Yellow     0xFFFF00
映射 colors2 (初始值):
Yellow     0xFFFF00
White      0xFFFFFF
Teal       0x008080
Red        0xFF0000
Aqua       0x00FFFF
映射 colors1 (合并后):
Aqua       0x00FFFF
Green      0x008000
Maroon     0x800000
Red        0xFF0000
Teal       0x008080
White      0xFFFFFF
Yellow     0xFFFF00
映射 colors2 (合并后):
Yellow     0xFFFF00
Red        0xFF0000
```

## 使用 std::multimap

如果你猜测容器类 `std::multimap` 是一个像 `std::map` 一样、但支持同一键对应多个元素的容器，那么你猜对了。你在上一节学到的关于 `std::map` 的大部分内容同样适用于 `std::multimap`。`std::multimap` 类包含一些 `std::map` 类未定义的额外成员函数，你将在本节学习如何正确使用它们。

清单 7-4-1 展示了第一个 `std::multimap` 示例的源代码。在 `Ch07_04_ex1()` 函数开头附近，定义了一系列由两个字母组成的 `std::string_view` 对象，它们代表美国各州的名称。使用这些变量是为了避免重复并提高可读性。接下来是 `mulmap_t mmap1` 的声明，它包含美国州与城市之间的键值对。类型名称 `mulmap_t` 是 `std::multimap<std::string_view, std::string>` 的别名。请注意，`mmap1` 包含了每个州的多个城市。在调用 `MT::print_multimap()` 之后的 `std::println()` 语句使用了 `mmap1.size()`，该函数返回 `mmap1` 中的元素数量。

# 清单 7-4-1 示例 Ch07_04 – `Ch07_04_ex1()`

```cpp
//-------------------------------------------------------------------------
// Ch07_04_ex.cpp
//-------------------------------------------------------------------------
#include 
#include 
#include 
#include 
#include 
#include 
#include "Ch07_04.h"
#include "MT.h"
using mulmap_t = std::multimap;
void Ch07_04_ex1()
{
constexpr size_t epl_max {2};
const char* fmt1 = "[{:14s}] ";
// 州名缩写
std::string_view ca {"California"};
std::string_view fl {"Florida"};
std::string_view il {"Illinois"};
std::string_view ny {"New York"};
std::string_view oh {"Ohio"};
std::string_view tx {"Texas"};
std::string_view wi {"Wisconsin"};
mulmap_t mmap1
{{ca, "Los Angeles"}, {ca, "San Francisco"}, {ca, "Fresno"},
{il, "Chicago"}, {il, "Peoria"}, {il, "Rockford"},
{oh, "Cleveland"}, {oh, "Columbus"}, {oh, "Cincinnati"},
{tx, "Houston"}, {tx, "Dallas"}, {tx, "Austin"}, {tx, "El Paso"}};
MT::print_multimap("\nmmap1 (初始值):\n", mmap1, fmt1, fmt2, epl_max);
std::println("mmap1.size(): {:d}", mmap1.size());
// 使用 insert 向 mmap1 添加新的键值对
mmap1.insert(std::pair {fl, "Orlando"});
mmap1.insert(std::pair {fl, "Miami"});
mmap1.insert(std::pair {fl, "Jacksonville"});
mmap1.insert(std::pair {fl, "Orlando"});
MT::print_multimap("\nmmap1 (插入后):\n", mmap1, fmt1, fmt2, epl_max);
std::println("mmap1.size(): {:d}", mmap1.size());
// 使用 emplace 向 mmap1 添加新的键值对
mmap1.emplace(ny, "New York City");
mmap1.emplace(ny, "Buffalo");
mmap1.emplace(ny, "Albany");
mmap1.emplace(ny, "Yonkers");
mmap1.emplace(ny, "Syracuse");
MT::print_multimap("\nmmap1 (emplace 后):\n", mmap1, fmt1, fmt2, epl_max);
std::println("mmap1.size(): {:d}", mmap1.size());
// 使用 count
auto count_il = mmap1.count(il);
auto count_tx = mmap1.count(tx);
std::println("\nmmap1 中 {:s} 州的城市数量: {:d}", il, count_il);
std::println("mmap1 中 {:s} 州的城市数量: {:d}", tx, count_tx);
// 使用 contains (C++20)
std::println("\nmmap1 包含键 {:s}: {:s}", oh, mmap1.contains(oh));
std::println("mmap1 包含键 {:s}: {:s}", wi, mmap1.contains(wi));
}
```

`Ch07_04_ex1()` 中的接下来两个代码块使用 `std::multimap::insert()` 和 `std::multimap::emplace()` 向 `mmap1` 添加更多元素。这里值得指出的是，`std::multimap::try_emplace()` 并未定义，因为 `std::multimap` 可以容纳多个具有相同键的对象。插入操作之后，`Ch07_04_ex1()` 使用 `count_il = mmap1.count(il)` 来统计 `mmap1` 中来自伊利诺伊州的城市数量。下一条语句 `count_tx = mmap1.count(tx)` 对德克萨斯州的城市执行相同操作。`Ch07_04_ex1()` 中的最后一个代码块演示了 `mmap1.contains()`（C++20）的用法，如果 `mmap1` 中存在指定的键，该函数返回 `true`。

## 清单 7-4-2 `Ch07_04_ex2()` 函数

与 `std::map` 类似，容器类 `std::multimap` 定义了一个名为 `find()` 的成员函数，用于搜索特定的键值。然而，后者的 `find()` 用法略有不同，因为 `std::multimap` 可能包含多个具有相同键的元素。示例函数 `Ch07_04_ex2()` 如清单 7-4-2 所示，演示了 `std::multimap::find()` 以及另一个名为 `std::multimap::equal_range()` 的搜索函数的用法。

## 清单 7-4-2 示例 `Ch07_04_ex2()`

```cpp
void Ch07_04_ex2()
{
constexpr size_t epl_max {3};
const char* fmt1 = "[{:3s}, ";
const char* fmt2 = "{:s}] ";
// 国家缩写
std::string_view ar {"Argentina"};
std::string_view br {"Brazil"};
std::string_view ca {"Canada"};
std::string_view in {"India"};
std::string_view mx {"Mexico"};
// 创建并初始化 multimap
mulmap_t mmap1
{{br, "Sao Paulo"}, {br, "Rio de Janeiro"}, {br, "Brasilia"},
{ca, "Montreal"}, {ca, "Toronto"}, {ca, "Edmonton"},
{ca, "Calgary"}, {ca, "Vancouver"},
{in, "New Delhi"}, {in, "Chennai"},
{mx, "Mexico City"}, {mx, "Tijuana"}, {mx, "Ecatepec"}};
MT::print_multimap("\nmmap1 (初始值):\n", mmap1, fmt1, fmt2, epl_max);
std::println("mmap1.size(): {:d}", mmap1.size());
// 使用 multimap::find
std::println("\n 使用 find() 搜索 mmap1");
std::array find_keys {ar, ca, in};
for (const auto& find_key : find_keys)
{
std::print("\nfind_key: {:s}\n", find_key);
auto iter = mmap1.find(find_key);
if (iter == mmap1.end())
std::println("未找到");
else
{
while (iter->first == find_key)
{
std::println("找到: {:s}, {:s}", iter->first, iter->second);
if (++iter == mmap1.end())
break;
}
}
}
// 使用 multimap::equal_range
std::println("\n 使用 equal_range() 搜索 mmap1");
for (const auto& find_key : find_keys)
{
std::println("\nfind_key: {:s}", find_key);
auto iter_er = mmap1.equal_range(find_key);
if (iter_er.first->first != find_key)
std::println("未找到");
else
{
for (auto iter = iter_er.first; iter != iter_er.second; ++iter)
std::println("找到: {:s}, {:s}", iter->first, iter->second);
}
}
}
```

与上一个示例类似，`Ch07_04_ex2()` 定义了几个包含国家名称的 `std::string_view` 对象。接下来是 `mulmap_t mmap1` 的定义，它维护着国家-城市的键值对。在 `mmap1` 定义之后，函数 `MT::print_multimap()` 打印出 `mmap1` 的元素。

`Ch07_04_ex2()` 中的下一个代码块使用 `mmap1.find(find_key)` 在 `mmap1` 中搜索与 `find_key` 匹配的元素。如果未找到匹配的键，`find()` 返回 `mmap1.end()`。否则，它返回一个指向 `mmap1` 中第一个匹配 `find_key` 的元素的迭代器。随后的 `while` 循环使用 `iter` 打印 `mmap1` 中所有匹配 `find_key` 的元素的键和值。这里有两个重要的细节需要注意。首先，迭代器 `iter` 指向一个类型为 `std::pair<std::string_view, std::string>` 的对象，这与 `mulmap_t` 的元素类型匹配。其次，请注意 `while` 循环中有两个终止检查：`iter->first == find_key`（如果为 `false` 则终止）和 `++iter == mmap1.end()`（如果为 `true` 则终止）。

`Ch07_04_ex2()` 的最后一个代码块使用 `mmap1.equal_range(find_key)` 在 `mmap1` 中搜索 `find_key`。在当前示例中，`equal_range()` 返回一个 `std::pair` 迭代器，保存在 `iter_er` 中。迭代器 `iter_er.first` 指向 `mmap1` 中第一个不小于 `find_key` 的元素，而 `iter_er.second` 指向 `mmap1` 中第一个大于 `find_key` 的元素。如果 `iter_er.first->first != find_key` 为 `true`，则未找到匹配的键。否则，随后的 `for` 循环打印所有键为 `find_key` 的元素；这些元素存在于范围 [`iter_er.first`, `iter_er.second`) 内。以下是源代码示例 `Ch07_04` 的结果：

```
----- 示例 Ch07_04 的结果 -----
----- Ch07_04_ex1() -----
mmap1（初始值）：
[California     |    Los Angeles] [California     |  San Francisco]
[California     |      Fresno] [Illinois      |      Chicago]
[Illinois       |        Peoria] [Illinois       |       Rockford]
[Ohio           |      Cleveland] [Ohio           |       Columbus]
[Ohio           |     Cincinnati] [Texas          |      Houston]
[Texas          |         Dallas] [Texas          |         Austin]
[Texas          |        El Paso]
mmap1.size(): 13
mmap1（插入后）：
[California     |    Los Angeles] [California     |  San Francisco]
[California     |      Fresno] [Florida      |      Orlando]
[Florida        |         Miami] [Florida        |   Jacksonville]
[Florida        |        Orlando] [Illinois       |        Chicago]
[Illinois       |        Peoria] [Illinois       |       Rockford]
[Ohio           |      Cleveland] [Ohio           |       Columbus]
[Ohio           |     Cincinnati] [Texas          |      Houston]
[Texas          |         Dallas] [Texas          |         Austin]
[Texas          |        El Paso]
mmap1.size(): 17
mmap1（原位构造后）：
[California     |    Los Angeles] [California     |  San Francisco]
[California     |      Fresno] [Florida      |      Orlando]
[Florida        |         Miami] [Florida        |   Jacksonville]
[Florida        |        Orlando] [Illinois       |        Chicago]
[Illinois       |        Peoria] [Illinois       |       Rockford]
[New York       |  New York City] [New York       |        Buffalo]
[New York       |        Albany] [New York       |        Yonkers]
[New York       |       Syracuse] [Ohio        |      Cleveland]
[Ohio           |       Columbus] [Ohio           |     Cincinnati]
[Texas          |        Houston] [Texas          |         Dallas]
[Texas          |         Austin] [Texas          |        El Paso]
mmap1.size(): 22
mmap1 中伊利诺伊州的城市数量：3
mmap1 中德克萨斯州的城市数量：4
mmap1 包含键 Ohio：true
mmap1 包含键 Wisconsin：false
----- Ch07_04_ex2() -----
mmap1（初始值）：
[Brazil, Sao Paulo] [Brazil, Rio de Janeiro] [Brazil, Brasilia]
[Canada, Montreal] [Canada, Toronto] [Canada, Edmonton]
[Canada, Calgary] [Canada, Vancouver] [India, New Delhi]
[India, Chennai] [Mexico, Mexico City] [Mexico, Tijuana]
[Mexico, Ecatepec]
mmap1.size(): 13
使用 find() 搜索 mmap1
find_key: Argentina
未找到
find_key: Canada
找到：Canada, Montreal
找到：Canada, Toronto
找到：Canada, Edmonton
找到：Canada, Calgary
找到：Canada, Vancouver
find_key: India
找到：India, New Delhi
找到：India, Chennai
使用 equal_range() 搜索 mmap1
find_key: Argentina
未找到
find_key: Canada
找到：Canada, Montreal
找到：Canada, Toronto
找到：Canada, Edmonton
找到：Canada, Calgary
找到：Canada, Vancouver
find_key: India
找到：India, New Delhi
找到：India, Chennai
```

在搜索 `std::multimap` 时，具有相同键的元素的顺序是不确定的。对于这些情况，唯一能保证的是 `std::multimap::find()` 和 `std::multimap::equal_range()` 会返回必要的迭代器信息，以便访问所有键匹配的元素。这种元素顺序的不确定性同样适用于 `std::multiset::find()`。

## 本章关键学习要点

*   `std::set<T>` 是一个关联容器，它保存一组唯一的元素。`std::set<T>` 的元素通常存储在红黑树中；树中元素的顺序由比较函数决定，该函数默认为 `std::less<T>`。元素的插入、搜索和删除具有对数复杂度，而非线性复杂度。
*   `std::multiset<T>` 类似于 `std::set<T>`，但允许存在多个相同值的元素。
*   `std::map<Key, T>` 是一个关联容器，它保存键值对元素。`std::map<Key, T>` 中每个元素的键必须是唯一的。与 `std::set<T>` 类似，`std::map<Key, T>` 中元素的顺序由比较函数决定，该函数默认为 `std::less<Key>`。元素的插入、搜索和删除也具有对数复杂度，而非线性复杂度。
*   `std::multimap<Key, T>` 类似于 `std::map<Key, T>`，但允许存在多个具有相同键值的元素。