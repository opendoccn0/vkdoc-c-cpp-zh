# 3. 基本 C++算法

要成为一名熟练的软件开发人员，理解你应用领域中使用的基本算法至关重要。这对于金融衍生品尤其适用，因为其中一些基本问题和算法会反复出现。在本章中，我将探讨在用于分析和处理期权及衍生品的 C++应用程序中遇到的一些常见算法。

该领域的一些基本算法涉及常见任务，例如时间序列处理、日期和时间处理以及数据访问和存储。虽然这些算法在大多数应用中都有用，但在处理金融数据（如期权和其他金融衍生品）的代码中尤其重要。本章还将为你掌握后续章节中更高级主题所需的 C++编码技能做好准备。

本章的组织方式将使你了解一些基本算法及其在 C++中的实现，包括以下主题：

*   **日期和时间处理：** 日期表示对于金融工程中使用的许多底层算法都很重要。你将了解对日期执行的主要操作，以及如何在 C++20 中实现它们。

*   **紧凑型日期实现：** 日期处理的另一个方面是长序列数据的高效内存使用。我将讨论日期对象的一些替代表示形式，并解释如何在 C++20 中实现它们。

*   **网络与图：** 数据元素及其关系通常被描述为连接网络。这对于金融分析中使用的许多数据实体都是如此。你将快速了解网络及其使用 C++和 STL 的表示形式，并附带一个使用示例。

## 日期和时间处理

在金融应用中使用的基本算法中，日期和时间处理是最常用的之一。处理时间序列需要日期，这些时间序列的时间跨度可能从几分钟到几年不等。因此，使用高效且准确的日期处理数据结构非常重要，这样你就不必担心依赖于日期的金融计算的正确性。

在本节中，你将了解在 C++应用程序中表示日期的最常见方法。这还将帮助你选择符合特定应用要求的日期表示形式。

首先要意识到的是，在计算机程序中有多种表示日期的方法。最简单的技术是使用一个直接存储日、月、年值的类。这是本节介绍的`Date`类所使用的表示形式。下一节将介绍一种更紧凑的日期表示形式。

### 日期操作

处理日期通常需要执行许多操作。表 3-1 列出了本章将讨论的一些最常见的日期操作。

**表 3-1**

对日期对象执行的常见操作列表

| 操作 | 描述 |
| --- | --- |
| `add` | 在当前日期上增加一定天数。 |
| `subtract` | 从当前日期减去一定天数。 |
| `addTradingDays` | 在当前日期上增加一定数量的交易日。 |
| `subtractTradingDays` | 从当前日期减去一定数量的交易日。 |
| `dateDifference` | 返回与当前日期的天数差。 |
| `tradingDaysDifference` | 返回两个日期之间的交易日天数差。 |
| `dayOfTheWeek` | 返回给定日期对应的星期几。 |
| `isWeekDay` | 如果该日期是工作日，则为真。 |
| `isHoliday` | 如果该日期是节假日，则为真。 |
| `isTradingDay` | 如果该日期是交易日，则为真。 |
| `isLeapYear` | 如果该年份是闰年（即有 366 天），则为真。 |
| `nextDay` | 将当前日期递增到下一个有效日。 |
| `nextTradingDay` | 将当前日期递增到下一个有效交易日。 |

让我们介绍一个实现表 3-1 中所述操作的`Date`类。`Date`类的声明如下：

```
class Date {
public:
    Date(int year, int month, int day);
    Date(const Date &p);
    ~Date();
    Date &operator=(const Date &p);
    void setHolidays(const std::vector &days);
    std::string month();
    std::string dayOfWeek();
    void add(int numDays);
    void addTradingDays(int numDays);
    void subtract(int numDays);
    void subtractTradingDays(int numDays);
    int dateDifference(const Date &date);
    int tradingDateDifference(const Date &date);
    DayOfTheWeek dayOfTheWeek();
    bool isHoliday();
    bool isWeekDay();
    Date nextTradingDay();
    bool isLeapYear();
    bool isTradingDay();
    void print();
    Date &operator ++();
    Date &operator --();
    bool operator m_holidays;
};
```

请注意，此类的数据成员存储了传递给构造函数的年、月、日。还有另外两个数据成员：

*   `m_weekDay`，存储当前是星期几（如果已知）

*   `m_holidays`，存储给定的节假日列表

### 计算星期几

星期几的计算方式是从 1900 年 1 月 1 日（星期一）开始累加天数。该过程通过将结果存储在 `m_weekDay` 中进行了优化，从而避免重复计算。名为 `dayOfTheWeek()` 的成员函数实现如下：

```
DayOfTheWeek Date::dayOfTheWeek()
{
    if (m_weekDay != DayOfTheWeek_UNKNOWN)
        return m_weekDay;
    int day = 1;
    Date d(1900, 1, 1);
    for (;d (day);
    return m_weekDay;
}
```

另一个在整个类中广泛使用的重要成员函数是 `operator++`。该成员函数实际上是一个运算符的实现，它重写了默认的自增运算符 `++`。它会更新对象，使其代表下一个有效日期。在大多数情况下，只需要递增 `m_day` 字段。然而，当日期为 28、29、30 或 31 时，月份和日期都需要更新。此时，正确的操作取决于月份，如下列代码片段所示：

```
if (m_day == 31)
{
    m_day = 1;
    m_month++;
}
else if (m_day == 30 &&
    std::find(monthsWithThirtyOneDays.begin(),
    monthsWithThirtyOneDays.end(), m_month)
    == monthsWithThirtyOneDays.end())
{
    m_day = 1;
    m_month++;
}
else if (m_day == 29 && m_month == 2)
{
    m_day = 1;
    m_month++;
}
// ...
```

这里，`monthsWithThirtyOneDays` 是一个 `std::vector`，包含一组有 31 天的月份。其他测试与此示例类似。类似地，`operator--` 将当前日期调整为前一个有效日期。如果当前日期是 1 号，它会根据前一个月的天数找到正确的日期。

`isTradingDay` 成员函数在当前日期不是节假日或周末时返回 true：

```
// 如果不是节假日或周末，则返回 true。
//
bool Date::isTradingDay()
{
    if (!isWeekDay()) return false;
    if (m_holidays.size() == 0) return true;
    if (isHoliday()) return false;
    return true;
}
```

> **注意**
> 请注意，不同国家的节假日不同，当用于实际应用程序时，应更新此代码以考虑国际节假日日期。

大多数其他函数都是基于这些基本函数实现的。例如，以下是如何向当前日期添加天数：

```
void Date::add(int numDays)
{
    for (int i=0; i<numDays; ++i)
    {
        ++*this;
    }
}
```

以下是如何向当前日期添加*交易日*。首先，从给定日期开始找到第一个交易日。然后，对于每个交易日，将当前日期加一，并跳过所有后续的非交易日。实现如下：

```
void Date::addTradingDays(int numDays)
{
    while (!isTradingDay())
    {
        ++*this;
    }
    for (int i=0; i<numDays; ++i)
    {
        ++*this;
        while (!isTradingDay())
        {
            ++*this;
        }
    }
}
```

### 完整代码清单

此处可以找到 `Date` 类的完整代码。清单 3-1 包含头文件，清单 3-2 展示了 `Date` 的实现文件。

# 清单 3-2 Date 类的实现文件

```cpp
//
//  Date.cpp
//  CppOptions
#include "Date.h"
#include 
#include 
#include 
using std::cout;
using std::endl;
using std::string;
Date::Date(int year, int month, int day)
: m_year(year),
m_month(month),
m_day(day),
m_weekDay(DayOfTheWeek_UNKNOWN)
{
}
Date::~Date()
{
}
Date::Date(const Date &p)
: m_year(p.m_year),
m_month(p.m_month),
m_day(p.m_day),
m_weekDay(p.m_weekDay),
m_holidays(p.m_holidays)
{
}
Date &Date::operator=(const Date &p)
{
if (&p != this)
{
m_day = p.m_day;
m_month = p.m_month;
m_year = p.m_year;
m_weekDay = p.m_weekDay;
m_holidays = p.m_holidays;
}
return *this ;
}
bool Date::operator &days)
{
m_holidays = days;
}
bool Date::isHoliday()
{
return std::find(m_holidays.begin(), m_holidays.end(), *this)
!= m_holidays.end();
}
// 将枚举值转换为月份字符串。
//
std::string Date::month()
{
switch (m_month) {
case Month_January:  return "January";
case Month_February: return "February";
case Month_March:  return "March";
case Month_April:  return "April";
case Month_May:    return "May";
case Month_June:   return "June";
case Month_July:   return "July";
case Month_August: return "August";
case Month_September: return "September";
case Month_October:   return "October";
case Month_November:  return "November";
case Month_December:  return "December";
default: throw std::runtime_error("unknown month");
}
return "";
}
std::string Date::dayOfWeek()
{
switch (this->dayOfTheWeek()) {
case DayOfTheWeek_Sunday: return "Sunday";
case DayOfTheWeek_Monday: return "Monday";
case DayOfTheWeek_Tuesday: return "Tuesday";
case DayOfTheWeek_Wednesday: return "Wednesday";
case DayOfTheWeek_Thursday: return "Thursday";
case DayOfTheWeek_Friday: return "Friday";
case DayOfTheWeek_Saturday: return "Saturday";
default: throw std::runtime_error("unknown day of week");
}
}
void Date::add(int numDays)
{
for (int i=0; i day);
return m_weekDay;
}
bool Date::isWeekDay()
{
DayOfTheWeek dayOfWeek = dayOfTheWeek();
if (dayOfWeek == DayOfTheWeek_Sunday || dayOfWeek == DayOfTheWeek_Saturday)
{
return false ;
}
return true;
}
bool Date::isTradingDay()
{
if (!isWeekDay()) return false;
if (m_holidays.size() == 0) return true;
if (isHoliday()) return false;
return true;
}
Date Date::nextTradingDay()
{
Date d = *this;
if (d.isTradingDay())
{
return ++d;
}
while (!d.isTradingDay())
{
++d;
}
return d;
}
bool Date::isLeapYear()
{
if (m_year % 4 != 0) return false;
if (m_year % 100 != 0) return true;
if (m_year % 400 != 0) return false;
return true;
}
Date &Date::operator--()
{
if (m_weekDay != DayOfTheWeek_UNKNOWN) // 更新星期几
{
if (m_weekDay == DayOfTheWeek_Sunday)
m_weekDay = DayOfTheWeek_Saturday;
else
m_weekDay = static_cast(m_weekDay - 1);
}
if (m_day > 1)
{
m_day--;
return *this ;
}
if (m_month == Month_January)
{
m_month = Month_December;
m_day = 31;
m_year--;
return *this;
}
m_month--;
if (m_month == Month_February)
{
m_day = isLeapYear() ? 29 : 28;
return *this;
}
// 有 31 天的月份列表
std::vector monthsWithThirtyOneDays = {
1, 3, 5, 7, 8, 10, 12
};
if (std::find(monthsWithThirtyOneDays.begin(),
monthsWithThirtyOneDays.end(), m_month)
!= monthsWithThirtyOneDays.end())
{
m_day = 31;
}
else
{
m_day = 30;
}
return *this ;
}
Date &Date::operator++()
{
// 有 31 天的月份列表
std::vector monthsWithThirtyOneDays = {
1, 3, 5, 7, 8, 10, 12
};
if (m_day == 31)
{
m_day = 1;
m_month++;
}
else if (m_day == 30 &&
std::find(monthsWithThirtyOneDays.begin(),
monthsWithThirtyOneDays.end(), m_month)
== monthsWithThirtyOneDays.end())
{
m_day = 1;
m_month++;
}
else if (m_day == 29 && m_month == 2)
{
m_day = 1;
m_month++;
}
else if (m_day == 28 && m_month == 2  && !isLeapYear())
{
m_day = 1;
m_month++;
}
else
{
m_day++ ;
}
if (m_month > 12)
{
m_month = 1;
m_year++;
}
if (m_weekDay != DayOfTheWeek_UNKNOWN) // 更新星期几
{
if (m_weekDay == DayOfTheWeek_Saturday)
m_weekDay = DayOfTheWeek_Sunday;
else
m_weekDay = static_cast(m_weekDay + 1);
}
return *this;
}
void Date::print()
{
cout << m_year << "/" << m_month << "/" << m_day << endl;
}
int main()
{
Date d(2015, 9, 12);
DayOfTheWeek wd = d.dayOfTheWeek();
cout << " day of the week: " << wd <<  " "
<< d.dayOfWeek() <<   endl;
d.print();
d.add(25);
d.print();
d.addTradingDays(120);
d.print();
cout << " day of the week: " << d.dayOfTheWeek()
<<  " " << d.dayOfWeek() <<   endl;
return 0 ;
}
```

# 紧凑的日期表示

虽然上一节介绍的`Date`类在C++中是对日期概念的充分实现，但它可能仍不适用于所有应用。其问题之一在于，你需要使用整数来存储日期的各个不同部分，包括年、月和日。在当今常见的64位CPU中，这需要占用24字节，对于如此小的信息量来说，空间开销很大。

有几种方法可以改进`Date`对象的内存使用。在本节中，我将解释如何使用一种简单的日期存储格式来实现这一点，该格式使用字符串。如果使用四个字节存储年份，两个字节存储月份，两个字节存储日，所需内存将减少到仅8字节。这种格式也常被用作多种应用中的日期戳，因此很容易验证特定日期的正确性。

为了展示这种实现方式的工作原理，我创建了一个名为`DateCompact`的新类，它是`Date`对象的紧凑表示。为了避免重复之前的代码，我只介绍该数据类型所需的部分操作，但你可以使用`DateCompact`提供的底层表示来实现`Date`类中提供的所有其他方法。

`DateCompact`类唯一的日期成员是一个字符串，为了紧凑性，使用C语言旧式数组类型声明：

```
char m_date[8];
```

日期通过以下成员函数进行存储：

```
void setYear(int y);
void setMonth(int m);
void setDay(int d);
```

这些日期可以通过三个相应的方法进行检索：

```
int year();
int month();
int day();
```

例如，要存储年份，你只需将给定的数字转换为一个四字符的字符串：

```
void DateCompact::setYear(int year)
{
m_date[3] = '0' + (year % 10);  year /= 10;
m_date[2] = '0' + (year % 10);  year /= 10;
m_date[1] = '0' + (year % 10);  year /= 10;
m_date[0] = '0' + (year % 10);
}
```

你需要将每个数字与字符`'0'`相加，以便生成的字符串是可打印的。反向过程很简单；你只需以正确的方式组合这些字符：

```
int DateCompact::year()
{
// (x - '0') 计算每个字符对应的数值
return  1000 * (m_date[0] - '0') + 100 * (m_date[1] - '0')
+ 10 * (m_date[2] - '0') +       (m_date[3] - '0');
}
```

比较运算符可以借助C字符串库中的`strncmp`函数轻松实现。如果第一个参数在字典序上小于第二个参数，`strncmp`函数返回负数；如果第一个参数大于第二个参数，返回正数；如果两个字符串相等，则返回0。例如，相等运算符可以如下实现：

```
bool DateCompact::operator==(const DateCompact &d) const
{
return strncmp(m_date, d.m_date, 8) == 0;
}
```

类似地，小于运算符的实现如下：

```
bool DateCompact::operator<(const DateCompact &d) const
{
// 如果第一个参数小于第二个参数，strcmp 返回负值
return strncmp(m_date, d.m_date, 8) < 0;
}
```

## 完整代码清单

上一节描述的`DateCompact`类的完整代码在清单3-3和3-4中给出。

---

## 附录：`Date`类接口（清单3-1）

```cpp
//
//  Date.h
#ifndef __CppOptions__Date__
#define __CppOptions__Date__
#include <string>
#include <vector>
enum DayOfTheWeek {
DayOfTheWeek_Sunday,
DayOfTheWeek_Monday,
DayOfTheWeek_Tuesday,
DayOfTheWeek_Wednesday,
DayOfTheWeek_Thursday,
DayOfTheWeek_Friday,
DayOfTheWeek_Saturday,
DayOfTheWeek_UNKNOWN
};
enum Month {
Month_January = 1,
Month_February,
Month_March,
Month_April,
Month_May,
Month_June,
Month_July,
Month_August,
Month_September,
Month_October,
Month_November,
Month_December ,
};
class Date {
public:
Date(int year, int month, int day);
Date(const Date &p);
~Date();
Date &operator=(const Date &p);
void setHolidays(const std::vector<int> &days);
std::string month();
std::string dayOfWeek();
void add(int numDays);
void addTradingDays(int numDays);
void subtract(int numDays);
void subtractTradingDays(int numDays);
int dateDifference(const Date &date);
int tradingDateDifference(const Date &date);
DayOfTheWeek dayOfTheWeek();
bool isHoliday();
bool isWeekDay();
Date nextTradingDay();
bool isLeapYear();
bool isTradingDay();
void print();
Date &operator ++();
Date &operator --();
bool operator <(const Date &p);
bool operator >(const Date &p);
private:
int m_year;
int m_month;
int m_day;
std::vector<int> m_holidays;
};
#endif /* defined(__CppOptions__Date__) */
```

# DateCompact 类的实现

## DateCompact.cpp
```cpp
//
//  DateCompact.cpp
//
//  DateCompact 类的实现
#include "DateCompact.h"
#include 
#include 
using std::cout;
using std::endl;
DateCompact::DateCompact(int year, int month, int day)
{
setYear(year);
setMonth(month);
setDay(day);
}
DateCompact::DateCompact(const DateCompact &p)
{
strcpy(m_date, p.m_date);
}
DateCompact::~DateCompact()
{
}
DateCompact &DateCompact::operator=(const DateCompact &p)
{
if (&p != this)
{
strcpy(m_date, p.m_date);
}
return *this ;
}
//
// 使用字符串比较来确定日期是否相等
//
bool DateCompact::operator==(const DateCompact &d) const
{
return strncmp(m_date, d.m_date, 8) == 0;
}
// 使用 `strncmp` 函数来确定一个日期是否小于另一个日期
bool DateCompact::operator<(const DateCompact &d) const
{
// 如果第一个参数小于第二个参数，`strcmp` 返回负值
return strncmp(m_date, d.m_date, 8) < 0;
}
//
// 根据字符串 `m_date` 中包含的字符，将年、月、日计算为整数的函数
//
int DateCompact::year()
{
// `(x - '0')` 计算每个字符对应的数值
return  1000 * (m_date[0] - '0') + 100 * (m_date[1] - '0')
+ 10 * (m_date[2] - '0') +       (m_date[3] - '0');
}
int DateCompact::month()
{
return  10 * (m_date[4] - '0') +  (m_date[5] - '0');
}
int DateCompact::day()
{
return  10 * (m_date[6] - '0') +  (m_date[7] - '0');
}
void DateCompact::print()
{
// 将 `m_date` 字符串复制到一个以 `NULL` 结尾的字符串中（共 9 个字符）
char s[9];
strncpy(s, m_date, 8);
s[8] = '\0';             // 正确终止字符串
cout << s << endl;
}
//
// 计算与给定数值参数对应的字符串
//
void DateCompact::setYear(int year)
{
m_date[3] = '0' + (year % 10);
year /= 10;
m_date[2] = '0' + (year % 10);
year /= 10;
m_date[1] = '0' + (year % 10);
year /= 10;
m_date[0] = '0' + (year % 10);
}
void DateCompact::setMonth(int month)
{
m_date[5] = '0' + (month % 10);  month /= 10;
m_date[4] = '0' + (month % 10);  month /= 10;
}
void DateCompact::setDay(int day)
{
m_date[7] = '0' + (day % 10);  day /= 10;
m_date[6] = '0' + (day % 10);  day /= 10;
}
#include "Date.h"
int main()
{
DateCompact d(2008, 3, 17);
DateCompact e(2008, 5, 11);
cout << " DateCompact 的大小: " << sizeof(DateCompact) << endl;
d.print();
e.print();
if (d < e)
{
cout << " d 小于 e " << endl;
}
else
{
cout << " d 不小于 e " << endl;
}
Date date(2008, 3, 17);
cout << " Date 的大小: " << sizeof(Date) << endl;
return 0 ;
}
```
清单 3-4
`DateCompact` 类的实现

## DateCompact.h
```cpp
//
//  DateCompact.h
#ifndef __CppOptions__DateCompact__
#define __CppOptions__DateCompact__
//
// 日期的紧凑表示，使用字符串
//
class DateCompact {
public:
DateCompact(int year, int month, int day);
DateCompact(const DateCompact &p);
~DateCompact();
DateCompact &operator=(const DateCompact &p);
void setYear(int y);
void setMonth(int m);
void setDay(int d);
int year();
int month();
int day();
void print();
bool operator==(const DateCompact &d) const;
bool operator<(const DateCompact &d) const;
private:
char m_date[8];
};
#endif /* defined(__CppOptions__DateCompact__) */
```
清单 3-3
`DateCompact` 类的接口

## 构建与测试

上述代码可使用任何符合标准的 C++ 编译器进行构建。以下是在 MacOS X 上使用 `gcc` 构建应用程序的命令：

```bash
cc++ -std=c++2a  –o DateCompact.o –c DateCompact.cpp
cc++ -std=c++2a  –o Date.o –c Date.cpp
cc++ –o main  DateCompact.o Date.o
```

`main` 函数提供了对 `DateCompact` 类的快速测试，同时比较了使用 `DateCompact` 和 `Date` 创建的对象的大小。请注意 `Date` 占用的内存远多于 `DateCompact`。

```
./DateCompact
size of DateCompact: 8

d is less than e
size of Date: 48
```

# 处理网络结构

网络结构普遍出现在软件开发的众多领域中。这类网络非常适合表示人与人、投资、国家或销售合同等不同实体之间的连接关系。例如，在金融应用中，网络中的元素可以代表股票或其他资产类别。网络元素之间的连接可以表示资产间的相关性等用途。这类算法常用于投资组合分析等领域。

在本节中，我将概述网络结构，并解释如何在 C++ 应用程序中呈现它们。所使用的具体示例展示了此类算法的设计与实现方式。

这里提出的问题称为单词生成。单词是一个字符序列，它可以代表金融应用中的股票代码等。因此，`IBM` 和 `CAT`（IBM 公司和卡特彼勒公司的股票代码）可被视为特定于应用的单词。这些元素随后被存储在一个有用单词的字典中。单词生成问题决定了如何利用字典从一个单词派生出另一个单词。例如，单词 `CAT` 可以通过仅更改一个字符从单词 `CAR` 派生出来。复杂的字符串生成可以通过多次生成操作来完成。因此，利用这一规则，可以通过一组链接来连接字典中的元素，其中每个链接代表一次单词生成。

在字符串生成问题中，你会得到一个起始单词和一个目标单词。你还有一个单词字典（例如，你可能感兴趣交易的一组股票代码）。然后，目标是找到能够连接起始单词与目标单词的最短生成序列。举一个具体例子，考虑包含单词 `LOB`、`DAG`、`LOG`、`CAR`、`DOG`、`CAT`、`COB`、`CAB` 和 `CAG` 的字典。如果你从单词 `CAT` 开始，以单词 `DOG` 结束，该问题的一个可能解是以下序列：

```
CAT, CAG, DAG, and DOG
```

这不是唯一解，但它具有最小规模（三次生成）。另一个候选解是：

```
CAT, CAB, COB, LOB, LOG, DOG
```

这也是有效的，但显然不是最短解，因为它需要的生成次数比前一个例子更多。为简单起见，假设字典中的所有单词长度相同。

### 创建字典类

解决这个问题的第一步是为 `Dictionary` 对象找到一种高效的表示方式。为此，我创建了一个类，它使用名为 `m_values` 的向量来存储单词集合。以下是类定义：

```cpp
class Dictionary {
public:
    Dictionary(int wordSize);
    ~Dictionary() {}
    Dictionary &operator=(const Dictionary &p); // 未实现
    //   ...
    void addElement(const std::string &s);
    void buildAdjancencyMatrix();
    bool contains(const std::string &s);
    const std::vector<std::string> &adjList();
    int elemPosition(const std::string &s);
    int size() { return (int)m_values.size(); }
    std::string elemAtPos(int i);
private:
    std::vector<std::string> m_values;
    std::map<std::string, int> m_valuePositions;
    std::vector<std::vector<bool>> m_adjacencyList;
    int m_wordSize;
};
```

该类还使用了另外三个成员变量：
*   `m_wordSize` 用于存储字典中单词的长度。
*   `m_valuePositions` 是一个变量，用于存储单词与数字位置之间的映射。
*   `m_adjacencyList`，一个邻接列表。

实现的第一步是定义向字典添加元素的成员函数。例如，以下是向字典添加新单词的方法：

```cpp
void  Dictionary::addElement(const string &s)
{
    if (s.size() != m_wordSize)
    {
        throw std::runtime_error("invalid string size");
    }
    m_values.push_back(s);
    m_valuePositions[s] = (int)m_values.size() - 1;
    cout << " added " << s << endl;
}
```

你可以使用 `std::vector` 中的成员函数与底层的 `m_values` 集合进行交互。在此例中，该函数使用 `push_back` 添加正确长度的新单词。请注意，当存储一个单词时，该单词的位置也会被存储在一个名为 `m_valuePositions` 的 `std::map` 中。

成员函数 `elementAtPos` 返回存储在 `m_values` 向量中某个位置的单词：

```cpp
string Dictionary::elemAtPos(int i)
{
    return m_values[i];
}
```

成员函数 `contains` 如果单词已存储在字典中则返回 true。它使用 `std::map` 的 `find` 成员函数，当给定一个映射 `m` 时，如果找到元素则返回与给定键关联的值，如果元素不在映射中则返回 `m.end()`。

```cpp
bool Dictionary::contains(const string &s)
{
    return m_valuePositions.find(s) != m_valuePositions.end();
}
```

`Dictionary` 类的另一个特性是，它能返回已存储在向量 `m_values` 中元素的位置。为了加速这一过程，`Dictionary` 使用了 `std::map m_valuePositions`，它在字符串及其各自位置之间建立映射。利用这个映射，可以定义成员函数 `elemPosition`。其实现非常直接：

```cpp
int Dictionary::elemPosition(const string &s)
{
    return m_valuePositions[s];
}
```

最后，`Dictionary` 类负责构建一个邻接矩阵，即一个存储该字典中单词网络连接信息的矩阵。其工作原理是，矩阵大小为 `n` 乘以 `n`，其中 `n` 是存储的单词数量。矩阵中的条目 `A[ij]` 为真或假，真表示存储在位置 `i` 和 `j` 的单词仅相差一个字符。

你需要做的第一件事是为字典中存储的给定单词集创建邻接矩阵。这通过 `buildAdjacencyMatrix` 成员函数完成：

```cpp
void Dictionary::buildAdjancencyMatrix()
{
    m_adjacencyList.clear();
    int n = (int)m_values.size();
    for (int i=0; i<n; ++i) {
        m_adjacencyList[i].resize(n);
        for (int j=0; j<n; ++j) {
            if (diffByOne(m_values[i], m_values[j])) {
                m_adjacencyList[i][j] = true;
            }
        }
    }
}
```

原始的邻接数据被清除，然后对存储在 `m_values` 中的每一对单词运行一个循环。接着，算法使用 `diffByOne` 成员函数检查单词是否仅相差一个字符。如果为真，则算法将邻接值设为真。`diffByOne` 算法同样直接：

```cpp
bool diffByOne(const string &a, const string &b)
{
    if (a.size() != b.size()) return false;
    int ndiff = 0;
    for (unsigned i=0; i<a.length(); ++i) {
        if (a[i] != b[i]) ndiff++;
    }
    return ndiff == 1;
}
```

你只需统计两个字符串中不同字符的数量。只有当差异数量等于 1 时，该函数才返回 true。

### 计算最短路径

该算法的难点在于找到网络中两个给定节点（由起始词和目标词表示）之间的最短路径。存在几种可选的算法来寻找最短路径，但本实现采用了著名的**迪杰斯特拉算法**。

该算法的核心思想是维护从起始节点开始的已知距离。然后，在每次迭代中，你可以查找某个节点的邻居，并判断是否至少有一个邻居可以通过经过该节点来缩短已知的最短路径。如果可能，则更新经过该节点的最短路径。此过程持续进行，直到网络中的所有节点都被考虑过。

我在 `StringProduction` 类中给出了该算法的一个简单实现。该类的定义如下：

```cpp
class StringProduction {
public:
    StringProduction(Dictionary &d);
    StringProduction(const StringProduction &p);
    ~StringProduction();
    StringProduction &operator=(const StringProduction &p);
    bool produces(const std::string &src,const std::string &dest,
                  std::vector<int> &path);
    void shortest_path(int v, int dest, int n,
                       std::vector<int> &path);
    std::vector<int> recoverPath(int src, int dest,
                                 const std::vector<int> &P, std::vector<int> &path);
private:
    Dictionary &m_dic;
};
```

`StringProduction` 类持有一个字典的引用，该字典包含网络中的所有节点，供最短路径算法使用。该类的主要成员函数是 `shortest_path`，它返回两个给定单词（应为底层字典的一部分）之间的最短路径。函数的第一部分初始化算法所使用的数据结构：

```cpp
// 初始化距离集合和节点集合
for (int i = 0; i <n; i++) {
    Q.insert(i);
    if (i != v) {
        dist[i] = INF;
    }
}
```

名为 `Q` 的对象类型为 `std::set`，它可以快速添加和移除稍后将被算法检查的元素。循环的作用是将所有节点添加到 `Q` 中，并将向量 `dist` 中的初始距离设置为一个很大的数（`INF`）。唯一的例外是起始节点 `v` 到自身的距离，已知为零。

算法的另一个重要部分是所谓的松弛步骤，在此步骤中，距离被更新为最新的已知最短路径值：

```cpp
for (int i=0; i<n; ++i){
    if (A[u][i]) {           // 节点 u 和 i 是邻居
        int d = dist [u] + 1;
        if (d < dist[i]) {
            dist[i] = d;
            prev[i] = u;
        }
    }
}
}
```

向量 `prev` 存储了已知的最短路径序列中当前节点的前一个节点。算法的最后一部分是路径恢复步骤，利用存储在 `prev` 中的信息检索出完整路径：

## 算法实现

该算法使用名为 `recoverPath` 的成员函数来查找最短路径中使用的节点数字序列。然后，`for` 循环利用该数字序列从字典中恢复出对应的单词。`recoverPath` 方法的实现通过遍历前驱节点来构建一个序列：

```
vector StringProduction::recoverPath(
int src, int dest, const vector &P,
vector &path){
int v = dest;
while (v != src) {
path.push_back(v);
v = P[v];
}
path.push_back(src);
std::reverse(path.begin(),path.end());
return path;
}
```

## 生成判断

最后，`produces` 成员函数使用前面解释的算法来查找并返回最短的生成序列。首先，它检查起始词和目标词是否存储在字典中。然后，使用正确的参数调用 `shortest_path` 函数。单词序列通过参数 `path` 返回。如果存在一个长度大于零的有效序列，则返回值为真。

```
bool StringProduction::produces(const string &src,
const string &dest, vector &path) {
if (!m_dic.contains(src) || !m_dic.contains(dest))
return false;
shortest_path(m_dic.elemPosition(src),
m_dic.elemPosition(dest), m_dic.size(), path);
return path.size() > 0;
}
```

### 完整代码清单

以下是上一节所述的基于网络的算法的完整代码清单。共有五个文件包含完整的解决方案。其中两个文件用于 `Dictionary` 类，另外两个文件用于 `StringProduction` 类，最后还提供了一个主文件，以便您对这两个类进行测试。这些文件分别显示在代码清单 3-5 至 3-9 中。

```
//
//  main.cpp
//  StringProduction
//
#include "StringProduction.h"
#include "Dictionary.h"
#include 
using std::vector;
using std::string;
using std::cout;
using std::endl;
//
// main function is a test case for the algorithm.
//
int main(int argc, const char * argv[]) {
if (argc != 3) {
cout  path;
StringProduction sp(dic);
if (sp.produces(argv[1], argv[2], path)) {
cout << " -- the first string produces the second" << endl;
cout << " -- that path has size " << path.size()   << ":\n";
for (unsigned i=0; i<path.size(); ++i) {
cout << path[i] << "; ";
}
} else {
cout << " the second string does not produce the second"
<< endl ;
}
return 0;
}
代码清单 3-9
主函数：对 StringProduction 类的简单测试
```

```
//
//  StringProduction.cpp
#include "StringProduction.h"
#include "Dictionary.h"
#include 
#include 
#include 
#include 
using std::vector;
using std::string;
using std::map;
using std::set;
StringProduction::StringProduction(Dictionary &d)
: m_dic(d)
{
}
StringProduction::StringProduction(const StringProduction &p)
: m_dic(p.m_dic)
{
}
StringProduction::~StringProduction()
{
}
StringProduction &StringProduction::operator=(const StringProduction &p)
{
if (&p != this) {
m_dic = p.m_dic;
}
return *this;
}
//
// Recovers the path from a list of previous nodes (P)
vector StringProduction::recoverPath(int src, int dest, const vector &P, vector &path){
int v = dest;
while (v != src) {
path.push_back(v);
v = P[v];
}
path.push_back(src);
std::reverse(path.begin(),path.end());
return path;
}
//
// Computes the shortest path.
// Node v is the source, dest is destination. If the path can be found, it is stored on parameter path
void StringProduction::shortest_path(int v, int dest, int n, vector &path)
{
const std::vector > &A = m_dic.adjList(); // get the adjacency matrix
path.clear();
vector dist(n, 0);
vector prev(n, 0);
set Q;              // set of nodes
const int INF = INT_MAX; // a large number
// Initialize the set of distances and the set of nodes
for (int i = 0; i ::iterator it = Q.begin(); it != Q.end(); ++it) {
// Find the minimum value in queue
if (dist[*it]  npath;
recoverPath(v, dest, prev, npath);
for (auto elem : npath) {
path.push_back(m_dic.elemAtPos(elem));
}
}
//
// Returns true if the word src produces dest using the
// dictionary dic. If true, then path will contain the path
// between src and dest.
//
bool StringProduction::produces(const string &src,
const string &dest, vector &path) {
if (!m_dic.contains(src) || !m_dic.contains(dest)) return false;
shortest_path(m_dic.elemPosition(src),
m_dic.elemPosition(dest), m_dic.size(), path);
return path.size() > 0;
}
代码清单 3-8
StringProduction 类的实现
```

### 构建与测试

您可以使用任何符合标准的 C++ 编译器来构建上一节中给出的代码。我在 Linux 和 MacOS X 上测试了该代码。使用 `gcc` 构建项目的命令如下：

```
gcc -o StringProduction.o -c StringProduction.cpp
gcc -o Dictionary.o –c Dictionary.cpp
gcc -o main.o –c main.cpp
gcc -o StringProduction Dictionary.o StringProduction.o main.o
```

主函数包含测试代码，该代码创建一个新的`Dictionary`对象，插入一小部分单词，并使用`StringProduction`类来计算最短路径。以下是在我的系统上生成的输出示例：

```
./StringProduction cat dog
added lob
added dag
added log
added car
added dog
added cat
added cob
added cab
added cag
-- the first string produces the second
-- that path has size 4:
cat; cag; dag; dog;
```

关于该算法的复杂度，需要简要说明一下。如前所述，这里使用了 `Dijkstra` 算法来计算最短路径。当前的实现使用邻接矩阵，其复杂度为 `O(n²)`，其中 `n` 是字典中的单词数量。通过使用更复杂的实现方案（例如邻接表和优先队列），可以改进这一复杂度；然而，为了专注于算法本身，我决定使用最简单的数据结构。

## 结论

本章介绍了几种用 C++20 实现的基础算法。这些算法展示了如何使用 C++ 和 STL 中的容器来解决计算问题。你了解了两个与金融应用相关的有趣问题：日期计算和数据网络中的最短路径。

前两节讨论了日期的表示形式及其相关操作。几乎所有金融及衍生品相关应用都需要处理日期。它们是用于衍生品分析的价格、波动率及其他金融信息的时间序列中不可或缺的一部分。你了解了如何实现常用的日期操作函数，例如日期加减、查找交易日以及计算日期间隔。你还学习了如何设计一种紧凑的日期表示形式，从而只需少量内存即可存储大量日期对象。

最后，我讨论了实现网络时常见的问题，其中节点代表单个数据元素，节点之间通过连接相连。我讨论了一个基于字符串字典的简单问题，例如，该字典可以表示某个感兴趣领域中的股票。然后，你学习了如何创建一种算法，用于计算这个基础数据集中各元素之间的最短路径。

在下一章中，你将看到更多使用 C++ 进行金融编程的示例。这次，你将进一步了解面向对象技术，包括如何利用它们创建处理期权和衍生品合约的高性能应用程序。

---
**代码清单 3-7 `StringProduction` 类的接口**
```cpp
//
//  StringProduction.h
#ifndef __StringProduction__StringProduction__
#define __StringProduction__StringProduction__
#include 
#include 
class Dictionary;
class StringProduction {
public:
StringProduction(Dictionary &d);
StringProduction(const StringProduction &p);
~StringProduction();
StringProduction &operator=(const StringProduction &p);
bool produces(const std::string &src, const std::string &dest, std::vector &path);
void shortest_path(int v, int dest, int n, std::vector &path);
std::vector recoverPath(int src, int dest, const std::vector &P, std::vector &path);
private:
Dictionary &m_dic;
};
#endif /* defined(__StringProduction__StringProduction__) */
```

**代码清单 3-6 `Dictionary` 类的实现**
```cpp
//
//  Dictionary.cpp
#include "Dictionary.h"
#include 
#include 
#include 
#include 
#include 
using std::string;
using std::vector;
using std::set;
using std::map;
using std::cout;
using std::endl;
using std::cerr;
Dictionary::Dictionary(int wordSize)
: m_values(),
m_valuePositions(),
m_adjacencyList(),
m_wordSize(wordSize)
{
}
const std::vector > &Dictionary::adjList()
{
return m_adjacencyList;
}
Dictionary &Dictionary::operator=(const Dictionary &p)
{
if (&p != this)
{
m_adjacencyList = p.m_adjacencyList;
m_valuePositions = p.m_valuePositions;
m_values = p.m_values;
m_wordSize = p.m_wordSize;
}
return *this;
}
//
// True if the words a and b differ by just one character
//
bool diffByOne(const string &a, const string &b)
{
if (a.size() != b.size()) return false;
int ndiff = 0;
for (unsigned i=0; i(n));
for (int j=0; j<n; ++j)
{
if (diffByOne(m_values[i], m_values[j]))
{
m_adjacencyList[i][j] = 1;
}
}
}
}
```

**代码清单 3-5 `Dictionary` 类的接口**
```cpp
//
//  Dictionary.h
#ifndef __StringProduction__Dictionary__
#define __StringProduction__Dictionary__
#include 
#include 
#include 
//
// Stores the words in the dictionary and provides an adjacency matrix for the words
class Dictionary {
public:
Dictionary(int wordSize);
~Dictionary() {}
Dictionary &operator=(const Dictionary &p); // not implemented
private:
Dictionary(const Dictionary &p);            // not implemented
public:
void addElement(const std::string &s);
void buildAdjancencyMatrix();
bool contains(const std::string &s);
const std::vector > &adjList();
int elemPosition(const std::string &s);
int size() { return (int)m_values.size(); }
std::string elemAtPos(int i);
private:
std::vector m_values;
std::map m_valuePositions;
std::vector > m_adjacencyList;
int m_wordSize;
};
#endif /* defined(__StringProduction__Dictionary__) */
```