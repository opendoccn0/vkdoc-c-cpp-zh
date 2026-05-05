# 12. 算法 – 第 3 部分

本章将进一步阐述 STL 算法，包括：

*   排序算法

*   二分查找算法

*   分区算法

*   堆算法

与前一章类似，本章内容主要针对 `std::ranges` 命名空间中的算法。你也可以使用 `std` 命名空间中 C++20 之前的对应版本。在维护旧代码库时，使用这些算法可能是更好的选择，尤其是在切换到 C++20 或更高版本编译器不可行的情况下。



## 排序算法

对容器元素进行排序是大多数 C++ 应用程序的关键任务。在第 3 章和第 4 章中，你学习了一些示例，这些示例演示了 STL 算法 `std::sort()` 和 `std::ranges::sort()` 的基本用法。本节将简要回顾这些算法，并介绍其他执行排序操作的算法。

清单 12-1-1 展示了示例 `Ch12_01_ex1()` 的源代码，该示例演示了 `std::sort()` 和 `std::ranges::sort()` 的用法。在 `Ch12_01_ex1()` 的开头附近，使用 `Airport::get_vector_airports_shuffle()` 初始化了 `std::vector<Airport> airports`（参见清单 11-4-1-2）。执行此函数后，`airports` 包含一组 `Airport` 对象。在下一个代码块中，`Ch12_01_ex1()` 使用 `std::sort(airports.begin(), airports.end())` 对 `airports` 的元素进行排序。`std::sort()` 的默认比较函数对象是 `std::less()`（或 `operator<`），而类 `Airport` 的关系运算符使用每个机场的 IATA 代码^(³⁷)。执行 `std::sort()` 后，`airports` 的元素按 IATA 代码升序排列。

```
//-------------------------------------------------------------------------
// Ch12_01_ex.cpp
//-------------------------------------------------------------------------
#include 
#include 
#include "Ch12_01.h"
#include "Airport.h"
#include "MT.h"
#include "RN.h"
void Ch12_01_ex1()
{
const char* fmt = "{} ";
constexpr size_t epl_max {1};
// 初始化机场向量
std::vector airports = Airport::get_vector_airports_shuffle();
MT::print_ctr("\nairports (排序前):\n", airports, fmt, epl_max);
// 使用 std::sort（使用 Airport::operator<）
std::sort(airports.begin(), airports.end());
MT::print_ctr("\nairports (排序后):\n", airports, fmt, epl_max);
// 使用 std::ranges::sort（使用 lambda 表达式）
auto cmp_op = [](const Airport& ap1, const Airport& ap2)
{
return ap1.Latitude() > ap2.Latitude();
};
std::ranges::sort(airports, cmp_op);
MT::print_ctr("\nairports (按纬度降序):\n", airports, fmt, epl_max);
}
清单 12-1-1
示例 Ch12_01 – Ch12_01_ex1()
```

接下来的代码块以定义名为 `cmp_op()` 的 lambda 表达式开始。请注意，此表达式返回 `lat1 > lat2`，其中 `lat1` 和 `lat2` 分别是 `Airport` 对象 `ap1` 和 `ap2` 的纬度。随后执行 `std::ranges::sort(airports, cmp_op)` 会根据纬度对 `airports` 的元素进行降序排序。与命名空间 `std` 中的传统算法不同，`std::ranges` 命名空间中的大多数算法都支持投影。投影是算法在检查元素值之前应用的一种转换。使用投影通常可以为 `std::ranges::sort()` 等算法生成更简洁的表达式。你将在第 14 章中了解更多关于投影的信息。

示例函数 `Ch12_01_ex2()` 如清单 12-1-2 所示，重点演示了 `std::ranges::stable_sort()` 的用法。稳定排序会保留范围内等效元素的原始顺序。

```
void Ch12_01_ex2()
{
auto print_airports = [](const char* msg, const std::vector& airports)
{
size_t nl {};
std::println("{:s}", msg);
for (const auto& ap : airports)
{
std::print("[{:2s} {:3s} {:32s}] ",
ap.CountryCode(), ap.IataCode(), ap.Name());
if (++nl % 2 == 0)
std::println("");
}
std::println("");
};
// 初始化机场向量
std::vector airports = Airport::get_vector_airports_shuffle();
print_airports("airports (stable_sort 前):", airports);
// 用于排序的比较操作
auto cmp_op = [](const Airport& ap1, const Airport& ap2)
{ return ap1.CountryCode() < ap2.CountryCode(); };
// 使用 std::ranges::stable_sort - 保留等效顺序
std::ranges::stable_sort(airports, cmp_op);
print_airports("airports (stable_sort 后):", airports);
}
清单 12-1-2
示例 Ch12_01 – Ch12_01_ex2()
```

在清单 12-1-2 中，请注意 lambda 表达式 `cmp_op()` 使用 `operator<` 比较 `Airport` 对象 `ap1` 和 `ap2` 的国家代码。执行 `std::ranges::stable_sort(airports, cmp_op)` 会使用 `airports` 的元素执行稳定排序。执行此算法后，容器 `airports` 按国家代码升序排列。请注意，在结果部分，具有相同国家代码的 `airports` 的顺序在调用 `std::ranges::stable_sort()` 前后保持一致。与 `std::ranges::sort()` 不同，`std::ranges::stable_sort()` 的执行保证了等效元素的这种排列。

在某些用例中，只需要对范围内的元素进行部分排序。计算数据集的中位数是一个常见的例子。在清单 12-1-3 中，`Ch12_01_ex3()` 使用 `std::ranges::nth_element(vec1, iter_nth)` 来确定 `std::vector<int> vec1` 的中位数，该向量包含 60 个随机值。请注意，`iter_nth` 是一个迭代器，指向 `vec1` 的中位数元素位置，即 `vec1.begin() + vec1.size() / 2`。

```
void Ch12_01_ex3()
{
const char* fmt = "{:5d} ";
constexpr size_t epl_max {12};
// 初始化随机整数向量
auto vec1 = RN::get_vector(60);
MT::print_ctr("\nvec1 (初始值):\n", vec1, fmt, epl_max);
// 使用 std::ranges::nth_element 查找中位数
auto iter_nth = vec1.begin() + vec1.size() / 2;
std::ranges::nth_element(vec1, iter_nth);
MT::print_ctr("\nvec1 (nth_element 后):\n", vec1, fmt, epl_max);
std::println("\nvec1 的中位数: {:d}", *iter_nth);
}
清单 12-1-3
示例 Ch12_01 – Ch12_01_ex3()
```

执行 `std::ranges::nth_element()` 后，`iter_nth` 指向 `vec1` 中的第 *n* 个元素（即中位数元素）。`vec1` 中所有位于 `iter_nth` 之前的元素都保证小于或等于 `iter_nth` 元素。但是，执行 `std::ranges::nth_element()` 并不保证 `iter_nth` 之前或之后的元素有任何特定的顺序。它只计算出如果对整个范围进行排序时会出现相同的第 *n* 个元素。

当只需要确定完全排序范围的前几个元素时，部分排序非常有用。本节的最后一个示例如清单 12-1-4 所示，演示了 `std::ranges::partial_sort()` 的用法。函数 `Ch12_01_ex4()` 以定义名为 `print_vec()` 的 lambda 表达式开始。此函数对象打印 `std::vector<int> v` 的元素。它还重点演示了 `std::ranges::is_sorted()` 和 `std::ranges::is_sorted_until()` 的用法。如果指定范围已排序，前者返回 `true`；否则返回 `false`。执行 `iter_until = std::ranges::is_sorted_until(v)` 会返回一个迭代器，范围 [`v.begin()`, `iter_until`) 表示 `vec1` 中已排序的元素。


```cpp
void Ch12_01_ex4()
{
const char* fmt = "{:5d}";
constexpr size_t epl_max {16};
auto print_vec = [](const std::vector& v)
{
// using std::ranges::is_sorted
std::println("is_sorted:       {:s}", std::ranges::is_sorted(v));
// using std::ranges::is_sorted_until
auto iter_until = std::ranges::is_sorted_until(v);
std::print("is_sorted_until: ");
if (iter_until != v.end())
std::println("{:d}", *iter_until);
else
std::println("sorted");
};
// 初始化随机整数向量
auto vec1 = RN::get_vector(16);
MT::print_ctr("\nvec1 (初始顺序):\n", vec1, fmt, epl_max);
print_vec(vec1);
// 使用 std::ranges::partial_sort - 范围，中间位置
auto iter_ps = vec1.begin() + vec1.size() / 3;
std::ranges::partial_sort(vec1, iter_ps);
MT::print_ctr("\nvec1 (第一次 partial_sort 后):\n", vec1, fmt, epl_max);
print_vec(vec1);
// 使用 std::ranges::partial_sort - 起始，中间，结束
std::ranges::partial_sort(iter_ps, vec1.end(), vec1.end());
MT::print_ctr("\nvec1 (第二次 partial_sort 后):\n", vec1, fmt, epl_max);
print_vec(vec1);
}
清单 12-1-4
示例 Ch12_01 – Ch12_01_ex4()
```

在 `print_vec()` 定义之后，`Ch12_01_ex4()` 利用 `RN::get_vector<int>(16)`（参见 `Common/RN.h`）来初始化 `vec1`。在随后的代码块中，表达式 `iter_ps = vec1.begin() + vec1.size() / 3` 为 `std::ranges::partial_sort()` 计算了一个“中间”范围位置。执行 `std::ranges::partial_sort(vec1, iter_ps)` 会对 `vec1` 的前 `vec1.size() / 3` 个元素进行部分排序。如果提前查看结果部分，请注意 [`vec1.begin()`, `iter_ps`) 中的所有元素都小于或等于 `iter_ps` 所指向的元素。同时，注意 `print_vec()` 使用 `std::ranges::is_sorted()` 和 `std::ranges::is_sorted_until()` 生成的输出。

`Ch12_01_ex4()` 中的最后一个代码块利用 `std::ranges::partial_sort(iter_ps, vec1.end(), vec1.end())` 来完成对 `vec1` 的排序。在这个表达式中，`iter_ps` 指定了范围的第一个元素，而 `vec1.end()` 则指定了范围的“中间”和最后一个元素。换句话说，当前对 `std::ranges::partial_sort()` 的使用对 [`iter_ps`, `vec1.end()`) 之间的所有元素进行了排序。以下是示例 Ch12_01 的结果：

```
----- 示例 Ch12_01 的结果 -----
----- Ch12_01_ex1() -----
airports (排序前):
[US, JFK, 约翰·F·肯尼迪国际机场 (40.6397, -74.0789)]
[NZ, AKL, 奥克兰机场 (-37.0081, 174.7917)]
[IN, DEL, 英迪拉·甘地国际机场 (28.5686, 77.1122)]
[DE, FRA, 法兰克福机场 (50.0333, 8.5706)]
...
[BR, BSB, 巴西利亚国际机场 (-15.8711, -47.9186)]
[NZ, WLG, 惠灵顿国际机场 (-41.3272, 174.8053)]
[CA, YYC, 卡尔加里国际机场 (51.1225, -114.0133)]
[FR, TLS, 图卢兹-布拉尼亚克机场 (43.6350, 1.3678)]
airports (按 IATA 升序):
[NZ, AKL, 奥克兰机场 (-37.0081, 174.7917)]
[SE, ARN, 斯德哥尔摩阿兰达机场 (59.5019, 17.9186)]
[DE, BER, 柏林勃兰登堡机场 (52.3667, 13.5033)]
[BR, BSB, 巴西利亚国际机场 (-15.8711, -47.9186)]
...
[CA, YVR, 温哥华国际机场 (49.1947, -123.1839)]
[CA, YYC, 卡尔加里国际机场 (51.1225, -114.0133)]
[CA, YYZ, 多伦多皮尔逊国际机场 (53.3100, -113.5794)]
[CH, ZRH, 苏黎世机场 (47.4314, 8.5492)]
airports (按纬度降序):
[NO, OSL, 奥斯陆加勒穆恩机场 (60.2028, 11.0839)]
[SE, ARN, 斯德哥尔摩阿兰达机场 (59.5019, 17.9186)]
[GB, GLA, 格拉斯哥机场 (55.8719, -4.4331)]
[CA, YYZ, 多伦多皮尔逊国际机场 (53.3100, -113.5794)]
...
[AU, SYD, 悉尼金斯福德·史密斯机场 (-33.9461, 151.1772)]
[NZ, AKL, 奥克兰机场 (-37.0081, 174.7917)]
[AU, MEL, 墨尔本机场 (-37.6733, 144.8433)]
[NZ, WLG, 惠灵顿国际机场 (-41.3272, 174.8053)]
----- Ch12_01_ex2() -----
airports (stable_sort 前):
[US JFK 约翰·F·肯尼迪国际机场    ] [NZ AKL 奥克兰机场                        ]
[IN DEL 英迪拉·甘地国际机场     ] [DE FRA 法兰克福机场                       ]
[US ORD 奥黑尔国际机场            ] [DE MUN 慕尼黑弗朗茨·约瑟夫·施特劳斯机场       ]
[SE ARN 斯德哥尔摩阿兰达机场               ] [CA YVR 温哥华国际机场         ]
[AU MEL 墨尔本机场                       ] [US LAX 洛杉矶国际机场       ]
[GB GLA 格拉斯哥机场                         ] [US IAH 乔治·布什国际机场       ]
[DE BER 柏林勃兰登堡机场              ] [CN PVG 上海浦东国际机场   ]
[JP KIX 关西国际机场            ] [CA YEG 埃德蒙顿国际机场          ]
[CA YYZ 多伦多皮尔逊国际机场   ] [US MCO 奥兰多国际机场           ]
[FR CDG 巴黎夏尔·戴高乐机场         ] [JP NRT 成田国际机场            ]
[GB LHR 希思罗国际机场          ] [AU SYD 悉尼金斯福德·史密斯机场          ]
[NO OSL 奥斯陆加勒穆恩机场                 ] [CN PEK 北京首都国际机场   ]
[CL SCL 圣地亚哥国际机场          ] [CH ZRH 苏黎世机场                          ]
[BR BSB 巴西利亚国际机场          ] [NZ WLG 惠灵顿国际机场        ]
[CA YYC 卡尔加里国际机场           ] [FR TLS 图卢兹-布拉尼亚克机场                ]
airports (stable_sort 后):
[AU MEL 墨尔本机场                       ] [AU SYD 悉尼金斯福德·史密斯机场          ]
[BR BSB 巴西利亚国际机场          ] [CA YVR 温哥华国际机场         ]
[CA YEG 埃德蒙顿国际机场          ] [CA YYZ 多伦多皮尔逊国际机场   ]
[CA YYC 卡尔加里国际机场           ] [CH ZRH 苏黎世机场                          ]
[CL SCL 圣地亚哥国际机场          ] [CN PVG 上海浦东国际机场   ]
[CN PEK 北京首都国际机场   ] [DE FRA 法兰克福机场                       ]
[DE MUN 慕尼黑弗朗茨·约瑟夫·施特劳斯机场       ] [DE BER 柏林勃兰登堡机场              ]
[FR CDG 巴黎夏尔·戴高乐机场         ] [FR TLS 图卢兹-布拉尼亚克机场                ]
[GB GLA 格拉斯哥机场                         ] [GB LHR 希思罗国际机场          ]
[IN DEL 英迪拉·甘地国际机场     ] [JP KIX 关西国际机场            ]
[JP NRT 成田国际机场            ] [NO OSL 奥斯陆加勒穆恩机场                 ]
[NZ AKL 奥克兰机场                        ] [NZ WLG 惠灵顿国际机场        ]
[SE ARN 斯德哥尔摩阿兰达机场               ] [US JFK 约翰·F·肯尼迪国际机场    ]
[US ORD 奥黑尔国际机场            ] [US LAX 洛杉矶国际机场       ]
[US IAH 乔治·布什国际机场       ] [US MCO 奥兰多国际机场           ]
----- Ch12_01_ex3() -----
vec1 (初始值):
375   797   951   184   732   780   599   597   157   446   156   100
59   460   867   334   602   143   709   651    21    57   970   722
833   939   213     1   182   993   184   618   305   612   525     8
432    24   292   525   612   400   140    47   293   974   367   233
457    91   786   619   200   383   515   984   593   467    47   860
vec1 (nth_element 后):
47   233   367   184   200   293    47   184   157    57   156   100
59    21   140   334   292   143    24     8   213     1   182   305
91   375   383   400   432   446   457   460   467   515   525   525
593   597   651   709   612   602   867   599   780   732   951   797
618   993   786   619   860   612   939   984   833   970   722   974
vec1 的中位数: 457
----- Ch12_01_ex4() -----
vec1 (初始顺序):
375  797  951  184  732  780  599  597  157  446  156  100   59  460  867  334
is_sorted:       false
is_sorted_until: 184
vec1 (第一次 partial_sort 后):
59 100 156 157 184 951  797  780  732  599  597  446  375  460  867  334
is_sorted:       false
is_sorted_until: 797
vec1 (第二次 partial_sort 后):
59 100 156 157 184 334 375 446  460 597  599  732  780  797  867  951
is_sorted:       true
is_sorted_until: sorted
```


## 二分查找算法

STL 包含多个二分查找算法函数。这些算法使用前向迭代器在*已排序*的范围上执行查找操作。清单 12-2-1 展示了示例 `Ch12_02_ex2()` 的源代码，该示例演示了 `std::ranges::binary_search()` 和 `std::ranges::upper_bound()` 的用法。

```
//-------------------------------------------------------------------------
// Ch12_02_ex.cpp
//-------------------------------------------------------------------------
#include 
#include 
#include "Ch12_02.h"
#include "Airport.h"
#include "MT.h"
void print_airports(const char* msg, const std::vector& airports)
{
size_t nl {};
std::println("{:s}", msg);
for (const auto& ap : airports)
{
std::print("[{:2s} {:3s} {:32s}] ", ap.CountryCode(), ap.IataCode(),
ap.Name());
if (++nl % 2 == 0)
std::println("");
}
}
std::vector Ch12_02_ex1()
{
// 使用 std::ranges::sort（使用 Airport::operator<）
std::vector airports = Airport::get_vector_airports_shuffle(8191);
std::ranges::sort(airports);
print_airports("\nairports (ascending sort by IATA code):", airports);
// 要搜索的机场列表（Airport::operator== 比较 IATA 代码）
std::vector more_airports
{
Airport {"US", "LAX", "Los Angeles International",
Airport::GeoCoord{33, 56, 33, 'N', 118, 24, 29, 'W'}},
Airport {"US", "BOS", "Logan International",                    // 新增
Airport::GeoCoord{42, 21, 47, 'N',  71, 0, 23, 'W'}},
Airport {"US", "ORD", "O'Hare International",
Airport::GeoCoord{41, 58, 43, 'N',  87, 54, 17, 'W'}},
Airport {"US", "ANC", "Ted Stevens Anchorage Intl.",            // 新增
Airport::GeoCoord{61, 10, 27, 'N', 149, 59, 54, 'W'}},
// 重复机场以确认成功插入
Airport {"US", "BOS", "Logan Internatioal",
Airport::GeoCoord{42, 21, 47, 'N',  71, 0, 23, 'W'}},
Airport {"US", "ANC", "Ted Stevens Anchorage Intl.",
Airport::GeoCoord{61, 10, 27, 'N', 149, 59, 54, 'W'}},
};
for (auto const& new_airport : more_airports)
{
// 使用 std::ranges::binary_search
std::println("\nsearching for airport: {:s}", new_airport.IataCode());
bool sea_result = std::ranges::binary_search(airports, new_airport);
if (sea_result)
std::println("airport found: {}", new_airport);
else
{
// 使用 std::ranges::upper_bound
auto iter_insert = std::ranges::upper_bound(airports, new_airport);
airports.insert(iter_insert, new_airport);
std::println("airport not found - added to container");
}
}
print_airports("\nairports (after new airport insertions):", airports);
return airports;
}
清单 12-2-1
示例 Ch12_02 – Ch12_02_ex1()
```

在清单 12-2-1 的顶部定义了一个名为 `print_airports()` 的辅助函数，用于打印 `std::vector<Airport>` 的元素。函数 `Ch12_02_ex1()` 利用 `Airport::get_vector_airports_shuffle()` 来初始化 `std::vector<Airport> airports`。下一条语句 `std::ranges::sort(airports)` 使用默认比较函数对象 `std::ranges::less()` 对 `vec1` 的元素进行排序。回想一下，类 `Airport` 的关系运算符比较的是 IATA 代码，这意味着 `vec1` 的元素将根据这些代码按升序排序。向量 `std::vector<Airports> more_airports` 包含一个额外的 `Airport` 列表，用于示例搜索。

在 `Ch12_02_ex1()` 的 `for` 循环范围内，执行 `std::ranges::binary_search(airports, new_airport)` 如果 `new_airport` 存在于 `airports` 中则返回 `true`；否则返回 `false`。在后一种情况下，`Ch12_02_ex1()` 的执行会继续调用 `iter_insert = std::ranges::upper_bound(airports, new_airport)`。执行此函数会返回一个迭代器，指向 `airports` 中第一个使得 `Airport::operator<(const Airport& ap1, const Airport& ap2)` 为 `false` 的元素。换句话说，`iter_insert` 指向 `airports` 中 `new_airport` 的正确插入点。下一条语句 `airports.insert(iter_insert, new_airport)` 将 `new_airport` 插入到 `airports` 中。这里值得指出的是，STL 还包含 `std::ranges::lower_bound()`，当源范围按降序排序时，可以使用该函数。

清单 12-2-2 展示了示例 `Ch12_02_ex2()` 的源代码。此函数演示了 `std::ranges::equal_range()` 的用法。在其 `for` 循环范围之前，`Ch12_02_ex2()` 重新对 `airports` 的元素进行排序。请注意，`cmp_op` 利用每个 `Airport` 的国家代码和 `operator>`，这导致 `airports` 根据国家代码按降序排序。接下来是 `std::vector<std::string> country_codes` 的定义，其中包含有效和无效的代码。

```
void Ch12_02_ex2(std::vector& airports)
{
// 按国家代码降序排序机场
auto cmp_op = [](const Airport& ap1, const Airport& ap2)
{ return ap1.CountryCode() > ap2.CountryCode(); };
std::ranges::sort(airports, cmp_op);
print_airports("\nairports (descending sort by country code):", airports);
// 下面的向量包含用于测试目的的无效国家代码
std::vector country_codes {"AA", "AU", "DE", "NN", "US", "ZZ"};
for (auto country_code : country_codes)
{
Airport ap_temp { country_code, "", "", Airport::GeoCoord{} };
// 使用 std::ranges::equal_range（必须使用相同的 sort_op）
auto iter_sr = std::ranges::equal_range(airports, ap_temp, cmp_op);
std::println("\nresults for country code '{:s}' ",
country_code);
if (iter_sr.begin() == iter_sr.end())
std::println("no airports found");
else
{
auto f = [](const auto& ap) { std::println("{}", ap); };
std::ranges::for_each(iter_sr, f);
}
}
}
清单 12-2-2
示例 Ch12_02 – Ch12_02_ex2()
```

在 `for` 循环范围内，执行 `iter_sr = std::ranges::equal_range(airports, ap_temp, cmp_op)` 会扫描 `airports`，查找与 `ap_temp` 的国家代码匹配的元素。请注意，与之前调用 `std::ranges::sort()` 类似，`std::ranges::equal_range()` 也使用了 `cmp_op()`。为了获得有意义的结果，这些函数必须应用相同的二元比较函数。如果 `iter_sr.begin() == iter_sr.end()` 为 `true`，则 `airports` 中没有元素与 `ap_temp` 的国家代码匹配。否则，`iter_sr` 定义了 `airports` 中匹配国家代码的子范围。在这种情况下，函数 `Ch12_02_ex2()` 利用 `std::ranges::for_each()` 来打印子范围内的 `Airports`。以下是示例 Ch12_02 的结果：



```
----- 示例 Ch12_02 的结果 -----
----- Ch12_02_ex1() -----
机场（按 IATA 代码升序排序）：
[NZ AKL 奥克兰                        ] [SE ARN 斯德哥尔摩阿兰达               ]
[DE BER 柏林勃兰登堡              ] [BR BSB 巴西利亚国际          ]
[FR CDG 巴黎戴高乐         ] [IN DEL 英迪拉·甘地国际     ]
[DE FRA 法兰克福                       ] [GB GLA 格拉斯哥                         ]
[US IAH 乔治·布什国际       ] [US JFK 约翰·F·肯尼迪国际    ]
[JP KIX 关西国际            ] [US LAX 洛杉矶国际       ]
[GB LHR 希思罗国际          ] [US MCO 奥兰多国际           ]
[AU MEL 墨尔本                       ] [DE MUN 慕尼黑弗朗茨·约瑟夫·施特劳斯       ]
[JP NRT 成田国际            ] [US ORD 奥黑尔国际            ]
[NO OSL 奥斯陆加勒穆恩                 ] [CN PEK 北京首都国际   ]
[CN PVG 上海浦东国际   ] [CL SCL 圣地亚哥国际          ]
[AU SYD 悉尼金斯福德·史密斯          ] [FR TLS 图卢兹-布拉尼亚克                ]
[NZ WLG 惠灵顿国际        ] [CA YEG 埃德蒙顿国际          ]
[CA YVR 温哥华国际         ] [CA YYC 卡尔加里国际           ]
[CA YYZ 多伦多皮尔逊国际   ] [CH ZRH 苏黎世                          ]
正在搜索机场：LAX
找到机场：[US, LAX, 洛杉矶国际 (33.9425, -118.4081)]
正在搜索机场：BOS
未找到机场 - 已添加到容器
正在搜索机场：ORD
找到机场：[US, ORD, 奥黑尔国际 (41.9786, -87.9047)]
正在搜索机场：ANC
未找到机场 - 已添加到容器
正在搜索机场：BOS
找到机场：[US, BOS, 洛根国际 (42.3631, -71.0064)]
正在搜索机场：ANC
找到机场：[US, ANC, 泰德·史蒂文斯安克雷奇国际 (61.1742, -149.9983)]
机场（新增机场后）：
[NZ AKL 奥克兰                        ] [US ANC 泰德·史蒂文斯安克雷奇国际     ]
[SE ARN 斯德哥尔摩阿兰达               ] [DE BER 柏林勃兰登堡              ]
[US BOS 洛根国际             ] [BR BSB 巴西利亚国际          ]
[FR CDG 巴黎戴高乐         ] [IN DEL 英迪拉·甘地国际     ]
[DE FRA 法兰克福                       ] [GB GLA 格拉斯哥                         ]
[US IAH 乔治·布什国际       ] [US JFK 约翰·F·肯尼迪国际    ]
[JP KIX 关西国际            ] [US LAX 洛杉矶国际       ]
[GB LHR 希思罗国际          ] [US MCO 奥兰多国际           ]
[AU MEL 墨尔本                       ] [DE MUN 慕尼黑弗朗茨·约瑟夫·施特劳斯       ]
[JP NRT 成田国际            ] [US ORD 奥黑尔国际            ]
[NO OSL 奥斯陆加勒穆恩                 ] [CN PEK 北京首都国际   ]
[CN PVG 上海浦东国际   ] [CL SCL 圣地亚哥国际          ]
[AU SYD 悉尼金斯福德·史密斯          ] [FR TLS 图卢兹-布拉尼亚克                ]
[NZ WLG 惠灵顿国际        ] [CA YEG 埃德蒙顿国际          ]
[CA YVR 温哥华国际         ] [CA YYC 卡尔加里国际           ]
[CA YYZ 多伦多皮尔逊国际   ] [CH ZRH 苏黎世                          ]
----- Ch12_02_ex2() -----
机场（按国家代码降序排序）：
[US ANC 泰德·史蒂文斯安克雷奇国际     ] [US BOS 洛根国际             ]
[US IAH 乔治·布什国际       ] [US JFK 约翰·F·肯尼迪国际    ]
[US LAX 洛杉矶国际       ] [US MCO 奥兰多国际           ]
[US ORD 奥黑尔国际            ] [SE ARN 斯德哥尔摩阿兰达               ]
[NZ AKL 奥克兰                        ] [NZ WLG 惠灵顿国际        ]
[NO OSL 奥斯陆加勒穆恩                 ] [JP KIX 关西国际            ]
[JP NRT 成田国际            ] [IN DEL 英迪拉·甘地国际     ]
[GB GLA 格拉斯哥                         ] [GB LHR 希思罗国际          ]
[FR CDG 巴黎戴高乐         ] [FR TLS 图卢兹-布拉尼亚克                ]
[DE BER 柏林勃兰登堡              ] [DE FRA 法兰克福                       ]
[DE MUN 慕尼黑弗朗茨·约瑟夫·施特劳斯       ] [CN PEK 北京首都国际   ]
[CN PVG 上海浦东国际   ] [CL SCL 圣地亚哥国际          ]
[CH ZRH 苏黎世                          ] [CA YEG 埃德蒙顿国际          ]
[CA YVR 温哥华国际         ] [CA YYC 卡尔加里国际           ]
[CA YYZ 多伦多皮尔逊国际   ] [BR BSB 巴西利亚国际          ]
[AU MEL 墨尔本                       ] [AU SYD 悉尼金斯福德·史密斯          ]
国家代码 'AA' 的结果
未找到机场
国家代码 'AU' 的结果
[AU, MEL, 墨尔本 (-37.6733, 144.8433)]
[AU, SYD, 悉尼金斯福德·史密斯 (-33.9461, 151.1772)]
国家代码 'DE' 的结果
[DE, BER, 柏林勃兰登堡 (52.3667, 13.5033)]
[DE, FRA, 法兰克福 (50.0333, 8.5706)]
[DE, MUN, 慕尼黑弗朗茨·约瑟夫·施特劳斯 (48.3539, 11.7861)]
国家代码 'NN' 的结果
未找到机场
国家代码 'US' 的结果
[US, ANC, 泰德·史蒂文斯安克雷奇国际 (61.1742, -149.9983)]
[US, BOS, 洛根国际 (42.3631, -71.0064)]
[US, IAH, 乔治·布什国际 (29.9844, -95.3414)]
[US, JFK, 约翰·F·肯尼迪国际 (40.6397, -74.0789)]
[US, LAX, 洛杉矶国际 (33.9425, -118.4081)]
[US, MCO, 奥兰多国际 (28.4294, -81.3089)]
[US, ORD, 奥黑尔国际 (41.9786, -87.9047)]
国家代码 'ZZ' 的结果
未找到机场
```



## 分区算法

分区算法将范围内的元素重新排列为两组：对于指定的一元谓词，返回 `true` 的一组和返回 `false` 的一组。分区算法对于需要在更高级处理之前丢弃大量元素的用例非常有用。代码清单 12-3-1 展示了示例 `Ch12_03_ex1()` 的源代码。该函数演示了 `std::ranges::partition()` 以及其他几个分区状态函数的用法。

```
//-------------------------------------------------------------------------
// Ch12_03_ex.cpp
//-------------------------------------------------------------------------
#include 
#include 
#include 
#include 
#include "Ch12_03.h"
#include "MT.h"
#include "MTH.h"
void Ch12_03_ex1()
{
const char* fmt = "{:3d} ";
constexpr size_t epl_max {20};
constexpr size_t n {100};
// 初始化整数测试向量
std::vector vec1(n);
std::iota(vec1.begin(), vec1.end(), 1);
MT::print_ctr("\nvec1 (分区前):\n", vec1, fmt, epl_max);
// 使用 std::ranges::is_partitioned
bool is_par = std::ranges::is_partitioned(vec1, MTH::is_prime);
std::println("is_partitioned (分区前): {:s}", is_par);
// 使用 std::ranges::partition (返回指向 false 组的迭代器子范围)
std::ranges::partition(vec1, MTH::is_prime);
MT::print_ctr("\nvec1 (分区后):\n", vec1, fmt, epl_max);
is_par = std::ranges::is_partitioned(vec1, MTH::is_prime);
std::println("is_partitioned (分区后): {:s}", is_par);
// 使用 std::ranges::partition_point
auto iter_pp = std::ranges::partition_point(vec1, MTH::is_prime);
std::println("\n*iter_pp: {:d}", *iter_pp);
}
代码清单 12-3-1
示例 Ch12_03 – Ch12_03_ex1()
```

代码清单 12-3-1 中的代码很直接。在初始化 `std::vector<int> vec1` 之后，是语句 `is_par = std::ranges::is_partitioned(vec1, MTH::is_prime<int>)`。执行此表达式返回 `false`，因为 `vec1` 当前并未被划分为质数和非质数两组（关于 `MTH::is_prime()` 请参见代码清单 10-6-2-2）。为了对 `vec1` 进行分区，`Ch12_03_ex1()` 使用了 `std::ranges::partition(vec1, MTH::is_prime<int>)`。执行此语句会对 `vec1` 进行分区并返回一个迭代器子范围。稍后会详细介绍。如果提前查看结果部分，请注意 `vec1` 的元素被组织成了两组。`vec1` 的前部包含质数，而后部包含非质数。质数组位于 `vec1.begin()`, `iter_pp`) 中，其中 `iter_pp = std::ranges::partition_point(vec1, MTH::is_prime<int>)`。请注意，`Ch12_03_ex1()` 中的所有 STL 分区函数都应用了谓词 `MTH::is_prime<int>`。更重要的是，请注意每组中的元素*并未*排序。

在代码清单 [12-3-2 中，示例函数 `Ch12_03_ex2()` 以 lambda 表达式 `print_sr()` 的定义开始，该表达式打印 `iter_b`, `iter_e`) 中的元素。与前面的示例类似，`Ch12_03_ex2()` 利用 `std::ranges::partition(vec1, MTH::is_prime<int>)` 将 `vec1` 的元素划分为质数和非质数。

```
void Ch12_03_ex2()
{
// print_sr 打印 [iter_b, iter_e) 中的元素
auto print_sr = [
{
int add_nl {};
std::println("\n{:s}", msg);
for (auto iter = iter_b; iter != iter_e; ++iter)
{
std::print("{:3d} ", *iter);
if (++add_nl % 20 == 0)
std::println("");
}
std::println("");
};
// 创建测试向量
std::vector vec1(100);
std::iota(vec1.begin(), vec1.end(), 101);
// 使用 std::ranges::partition
auto iter_sr = std::ranges::partition(vec1, MTH::is_prime);
print_sr("质数", vec1.begin(), iter_sr.begin());
print_sr("非质数", iter_sr.begin(), iter_sr.end());
}
代码清单 12-3-2
示例 Ch12_03 – Ch12_03_ex2()
```

由 `std::ranges::partition()` 返回的 `iter_sr` 对象指定了 `vec1` 中 `MTH::is_prime()` 为 `false` 的元素子范围。随后对 `print_sr()` 的两次调用利用这些迭代器来打印 `vec1` 两个组中的元素。请注意，这里 [`vec1.begin()`, `iter_sr.begin()`) 标识了质数组，而 [`iter_sr.begin()`, `iter_sr.end()`) 指定了非质数组。另外，再次注意在结果部分中，两个组内的元素并未排序。以下是示例 Ch12_03 的结果。

```
----- 示例 Ch12_03 的结果 -----
----- Ch12_03_ex1() -----
vec1 (分区前):
1   2   3   4   5   6   7   8   9  10  11  12  13  14  15  16  17  18  19  20
21  22  23  24  25  26  27  28  29  30  31  32  33  34  35  36  37  38  39  40
41  42  43  44  45  46  47  48  49  50  51  52  53  54  55  56  57  58  59  60
61  62  63  64  65  66  67  68  69  70  71  72  73  74  75  76  77  78  79  80
81  82  83  84  85  86  87  88  89  90  91  92  93  94  95  96  97  98  99 100
is_partitioned (分区前): false
vec1 (分区后):
97   2   3  89   5  83   7  79  73  71  11  67  13  61  59  53  17  47  19  43
41  37  23  31  29  26  27  28  25  30  24  32  33  34  35  36  22  38  39  40
21  42  20  44  45  46  18  48  49  50  51  52  16  54  55  56  57  58  15  60
14  62  63  64  65  66  12  68  69  70  10  72   9  74  75  76  77  78   8  80
81  82   6  84  85  86  87  88   4  90  91  92  93  94  95  96   1  98  99 100
is_partitioned (分区后): true
*iter_pp: 26
----- Ch12_03_ex2() -----
质数
101 199 103 197 193 191 107 181 109 179 173 167 113 163 157 151 149 139 137 131

非质数
122 123 124 125 126 121 128 129 130 120 132 133 134 135 136 119 138 118 140 141
142 143 144 145 146 147 148 117 150 116 152 153 154 155 156 115 158 159 160 161
162 114 164 165 166 112 168 169 170 171 172 111 174 175 176 177 178 110 180 108
182 183 184 185 186 187 188 189 190 106 192 105 194 195 196 104 198 102 200
```



## 堆算法

二叉堆是一种基于树的数据结构，其中每个父节点的值都大于或等于其两个子节点。堆的优势在于，它能够以对数复杂度执行常见操作，例如插入新元素和检索最大元素。此外，堆的内存效率也很高，因为节点通常存储在数组中，从而无需额外的节点指针或其他控制数据。

堆在实际应用中的典型例子是优先队列。你在第 9 章中学习的`std::priority_queue`容器适配器，使用的正是本节将要介绍的相同 STL 堆算法。图 12-1 展示了一个树形二叉堆的示例。该图还描绘了相同节点在数组中的排列顺序。

![](img/620057_1_En_12_Fig1_HTML.jpg)

图 12-1

堆示例

在图 12-1 中，请注意最顶层的节点在字典序上是树中最大的节点。同时，每个堆节点在字典序上都大于或等于其子节点。符合这种父子节点排序规则的堆称为最大堆。堆不强制要求兄弟节点之间存在任何排序关系。使用简单的算术运算即可轻松确定二叉堆节点在数组中的位置。对于节点 *i*，其左子节点和右子节点分别位于位置 2*i* + 1 和 2*i* + 2。除根节点外，节点 *i* 的父节点位于位置 ⌊(*i* − 1)/2⌋。

在继续阅读本节剩余内容时，务必牢记堆*不是*STL 容器。它是一种满足上述最大堆性质的数据逻辑组织形式。堆的元素可以存储在任何支持随机访问迭代器的 STL 容器中。

清单 12-4-1 展示了示例`Ch12_04_ex1()`的源代码。此示例演示了`std::ranges::make_heap()`的用法。在清单 12-4-1 的开头部分，定义了一个名为`print_heap()`的简单函数，该函数用于打印`std::vector<std::string> heap`的元素。目前只需注意，`print_heap()`通过`std::vector`的成员函数`front()`、`empty()`和`pop_back()`来访问`heap2`（`heap`的一个副本）的节点。

```
//-------------------------------------------------------------------------
// Ch12_04_ex.cpp
//-------------------------------------------------------------------------
#include 
#include 
#include 
#include 
#include "Ch12_04.h"
#include "MT.h"
template 
void print_heap(const std::string& msg, const std::vector& heap,
CMP cmp = {})
{
auto heap2 {heap};
std::print("{:s}", msg);
while (!heap2.empty())
{
std::print("{:3s} ", heap2.front());
// 使用 std::ranges::pop_heap
std::ranges::pop_heap(heap2, cmp);
heap2.pop_back();
}
std::println("");
}
void Ch12_04_ex1()
{
const char* fmt = "{:3s} ";
constexpr size_t epl_max {20};
// 使用 std::ranges::make_heap 配合 std::less（默认）
// （根节点 = 最大元素）
std::vector vec1 { "ink", "elf", "leg", "fan", "cat",
"bag", "key", "dog", "gum", "ant", "net", "jam", "mat", "hat", "owl" };
std::ranges::make_heap(vec1);
MT::print_ctr("\nvec1 using MT::print_ctr():\n", vec1, fmt, epl_max);
print_heap("\nvec1 using print_heap():\n", vec1);
// 使用 std::ranges::make_heap 配合 std::greater
// （根节点 = 最小元素）
std::vector vec2 { "bag", "hat", "owl", "fan", "dog",
"ink", "key", "cat", "gum", "ant", "net", "jam", "mat", "elf", "leg" };
std::ranges::make_heap(vec2, std::greater {});
MT::print_ctr("\nvec2 using MT::print_ctr():\n", vec2, fmt, epl_max);
print_heap("\nvec2 using print_heap():\n", vec2, std::greater {});
}
清单 12-4-1
示例 Ch12_04 – Ch12_04_ex1()
```

清单 12-4-1 中的下一个内容是示例`Ch12_04_ex1()`。执行此函数时，首先初始化`std::vector<std::string> vec1`。`vec1`初始化列表中的元素是任意排序的。下一条语句`std::ranges::make_heap(vec1)`将`vec1`的元素排列成一个最大堆。与`std::ranges`命名空间中的大多数其他算法一样，`std::ranges::make_heap()`默认使用`std::ranges::less()`作为其比较函数对象。然而，它利用此函数对象生成一个最大堆，其中*最大*元素位于二叉树的根节点，如图 12-1 所示。随后对`print_heap()`的调用按最大堆顺序打印`vec1`的元素。以下是输出的一部分：

```
vec1 using MT::print_ctr():
owl net mat gum elf jam leg dog fan ant cat ink bag hat key
vec1 using print_heap():
owl net mat leg key jam ink hat gum fan elf dog cat bag ant
```

请注意，调用`MT::print_ctr()`和`print_heap()`生成的`vec1`元素顺序不同。前者通过范围`for`循环按元素在容器中的连续位置打印`vec1`的元素，而后者则按最大堆顺序打印`vec1`的元素。

`Ch12_04_ex1()`的后半部分使用`std::ranges::make_heap()`，利用`std::vector<std::string> vec2`的元素构建一个堆。请注意，这里`std::ranges::make_heap()`使用了函数对象`std::ranges::greater()`。这将`vec2`的元素组织成一个最小堆，其中每个父节点都小于或等于其两个子节点。

清单 12-4-2 中所示的函数`Ch12_04_ex2()`演示了如何执行堆元素的插入和移除。与前面的示例类似，`Ch12_04_ex2()`利用`std::ranges::make_heap(vec1)`，使用`std::vector<std::string>> vec1`的元素创建一个最大堆。在随后的范围`for`循环中，通过执行`vec1.push_back(val)`和`std::ranges::push_heap(vec1)`，将一个新元素添加到`vec1`中的最大堆里。更具体地说，`vec1.push_back(val)`将一个新元素追加到`vec1`，而随后对`std::ranges::push_heap(vec1)`的调用则重新调整`vec1`的元素，以恢复最大堆性质。

```
void Ch12_04_ex2()
{
const char* fmt = "{:3s} ";
constexpr size_t epl_max {20};
// 使用 std::ranges::make_heap
std::vector vec1 { "ink", "elf", "leg", "fan", "cat",
"bag", "key", "dog", "gum", "ant", "net", "jam", "mat", "hat", "owl" };
std::ranges::make_heap(vec1);
print_heap("\nvec1 after make_heap():\n", vec1);
// 插入更多元素
std::vector more_vals { "cap", "pot", "bog", "lip" };
for (const auto& val : more_vals)
{
// 使用 std::ranges::push_heap
vec1.push_back(val);
std::ranges::push_heap(vec1);
std::string msg = std::format(
"\nvec1 after push_back() using '{:3s}':\n", val);
print_heap(msg, vec1);
}
// 移除四个最大元素
std::print("\nremoving elements: ");
for (auto i = 0; i < 5; ++i)
{
auto pop_val = vec1.front();
// 使用 std::ranges::pop_heap
std::ranges::pop_heap(vec1);
vec1.pop_back();
std::print("{:3s} ", pop_val);
}
print_heap("\n\nvec1 after pop_heap() operations:\n", vec1);
// 使用 std::ranges::is_heap
std::println("is_heap(vec1): {:s}", std::ranges::is_heap(vec1));
// 使用 std::ranges::sort_heap（vec1 不再是堆）
std::ranges::sort_heap(vec1);
MT::print_ctr("\nvec1 after std::ranges::sort_heap:\n", vec1, fmt, epl_max);
std::println("is_heap(vec1): {:s}", std::ranges::is_heap(vec1));
}
清单 12-4-2
示例 Ch12_04 – Ch12_04_ex2()
```



下一个代码块中的范围 `for` 循环应用了 `std::ranges::pop_heap(vec1)` 和 `vec1.pop_back()` 来从 `vec1` 中移除最大的堆元素。在这一对表达式中，函数 `std::ranges::pop_heap(vec1)` 将 `vec1` 中最大的（最前面的）元素移动到其末尾。它还会调整 `vec1` 中的元素以重新获得最大堆属性。执行 `vec1.pop_back()` 会从 `vec1` 中移除最后一个元素。回想一下，`std::vector` 针对末尾元素的插入和移除进行了优化。当执行堆元素的插入或移除时，你必须记得同时使用容器的 `push_back()`/`pop_back()` 函数和堆的 `push()`/`pop()` 函数，如示例 `Ch12_04_ex2()` 所示。所有 `std::ranges` 堆调用也必须应用相同的比较函数对象。这就是 `print_heap()` 中的代码同时包含了 `std::ranges::pop_heap(heap2, cmp)` 和 `heap2.pop_back()` 调用的原因。

`Ch12_04_ex2()` 的最后一个代码块演示了另外两个 STL 堆函数的用法。第一个函数 `std::ranges::is_heap(vec1)` 在 `vec1` 是一个堆时返回 `true`。执行 `std::ranges::sort_heap(vec1)` 会对 `vec1` 的元素进行排序。与 `std::ranges::sort()` 类似，`std::ranges::sort_heap()` 的默认比较函数是 `std::ranges::less()`。在执行 `std::ranges::sort_heap(vec1)` 之后，`vec1` 不再是一个堆，因为它的元素现在按升序排列。`std::ranges::is_heap()` 和 `std::ranges::sort_heap()` 都定义了接受比较函数对象的重载，以覆盖默认使用的 `std::ranges::less()`。以下是示例 Ch12_04 的结果：

```
----- Results for example Ch12_04 -----
----- Ch12_04_ex1() -----
vec1 using MT::print_ctr():
owl net mat gum elf jam leg dog fan ant cat ink bag hat key
vec1 using print_heap():
owl net mat leg key jam ink hat gum fan elf dog cat bag ant
vec2 using MT::print_ctr():
ant bag elf cat dog ink key fan gum hat net jam mat owl leg
vec2 using print_heap():
ant bag cat dog elf fan gum hat ink jam key leg mat net owl
----- Ch12_04_ex2() -----
vec1 after make_heap():
owl net mat leg key jam ink hat gum fan elf dog cat bag ant
vec1 after push_back() using 'cap':
owl net mat leg key jam ink hat gum fan elf dog cat cap bag ant
vec1 after push_back() using 'pot':
pot owl net mat leg key jam ink hat gum fan elf dog cat cap bag ant
vec1 after push_back() using 'bog':
pot owl net mat leg key jam ink hat gum fan elf dog cat cap bog bag ant
vec1 after push_back() using 'lip':
pot owl net mat lip leg key jam ink hat gum fan elf dog cat cap bog bag ant
removing elements: pot owl net mat lip
vec1 after pop_heap() operations:
leg key jam ink hat gum fan elf dog cat cap bog bag ant
is_heap(vec1): true
vec1 after std::ranges::sort_heap:
ant bag bog cap cat dog elf fan gum hat ink jam key leg
is_heap(vec1): false
```

`std::priority_queue` 和 STL 堆之间的主要区别在于，后者提供了对底层容器的访问。对于许多用例，访问容器的元素是执行额外处理所必需的。对于数据是动态而非静态的类（例如，处理实时测量或事件的类），访问容器的元素也是有利的。

## 总结

以下是本章的关键学习要点：

*   C++20 及更高版本的主要排序算法是 `std::ranges::sort()`。你也可以使用 `std::ranges::stable_sort()`，它会保留等效元素的现有顺序。其他专门的排序算法包括 `std::ranges::nth_element()` 和 `std::ranges::partial_sort()`。

*   算法 `std::ranges::binary_search()` 在已排序的容器或范围中搜索匹配的元素。其他搜索算法包括 `std::ranges_lower_bound()` 和 `std::ranges_upper_bound()`。这些函数返回指向已排序范围中第一个不小于或不大于指定值的元素的迭代器。函数 `std::ranges::equal_range()` 返回一个与指定值相等的元素的子范围。

*   算法 `std::ranges::partition()` 根据一元谓词的结果将容器或范围中的元素分成两组。

*   算法 `std::ranges::make_heap()` 根据最大堆（或最小堆）属性排列容器或范围中的元素。要向堆中插入一个新元素，请调用容器的 `push_back()` 函数，然后调用 `std::ranges::push_heap()`。要移除一个堆元素，请调用 `std::ranges::pop_heap()`，然后调用容器的 `pop_back()` 函数。

*   本章涵盖的所有 STL 算法都使用 `std::ranges::less()` 作为默认的比较函数对象，但这可以被覆盖以使用 `std::ranges::greater()` 或用户定义的比较函数。

脚注 1

