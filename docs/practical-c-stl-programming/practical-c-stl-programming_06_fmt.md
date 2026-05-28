# 6. 智能指针

本章解释智能指针及其使用方法。讨论的主题包括：

*   智能指针入门
*   如何使用`std::unique_ptr`
*   如何使用`std::shared_ptr`
*   如何使用`std::weak_ptr`

## 智能指针入门

原始 C++ 指针（或称原生指针）仅仅是内存中某个对象的地址。请看下面这个简单的例子：

```
void test_ptr1()
{
// 指向基本类型的指针
int i {10};
int* ip = &i;
*ip += 20;
i -= 5;
std::println("i: {:d}", i);
}
```

`test_ptr1()`中的代码使用取地址运算符`&`来初始化指针`int* ip`。接下来的两个表达式`*ip += 20`和`i -= 5`对内存中的同一个值执行操作。下面是另一个更有趣的例子：

```
struct X
{
int ValA {20};
double ValB {30.0};
};
void test_ptr2()
{
// 指向结构体的指针
X* xp = new X {};
xp->ValA *= 10;
xp->ValB /= 5.0;
std::println("xp->ValA: {:d}  xp->ValB: {:f}", xp->ValA, xp->ValB);
delete xp;
}
```

函数`test_ptr2()`利用运算符`new`在自由存储区上动态分配一个`X`实例^(¹⁹)。然后，它利用`new`返回的指针对结构体成员`ValA`和`ValB`进行计算。计算完成后，`test_ptr2()`使用`delete xp`释放之前分配的存储空间。

最后一个原始指针示例`test_ptr3()`分配了一个C风格数组，并将指向该数组的指针以及元素数量传递给一个执行计算的函数对象：

```
void test_ptr3()
{
// 指向 C 风格数组的指针
constexpr int n {5};
int* p = new int[n];
auto f = [](int* p, int n)
{
for (int i = 0; i < n; ++i)
{
p[i] = 3 * i * i + 2 * i + 4;
std::println("p[{:d}]: {:d}", i, p[i]);
}
};
f(p, n);
delete[] p;
}
```

`test_ptr3()`中`for`循环的代码模式在旧版C++代码（尤其是C++11之前的代码）中极为常见。如`test_ptr2()`和`test_ptr3()`所示，使用指针的“问题”在于，你必须记得使用`delete`或`delete[]`来释放由`new`分配的存储空间。更重要的是，这些函数中的代码没有考虑到`std::println()`可能会抛出异常。为了解决这种情况，你可以添加`try-catch`块，但这往往会引入不受欢迎的代码混淆，尤其是在涉及多层`if-else`或函数调用时。

为了解决此类情况，现代C++强烈不鼓励使用原始指针。相反，程序应鼓励使用智能指针。智能指针是原始指针的一种抽象，其使用方式与原始指针相同。智能指针相对于原始指针的主要优势在于，如果抛出异常，智能指针能保证执行所有适用的析构函数。本章的其余部分将详细解释C++智能指针`std::unique_ptr`、`std::shared_ptr`和`std::weak_ptr`的使用。

## 使用`std::unique_ptr`

`std::unique_ptr`是一种智能指针，它维护着对某个对象的独占所有权。与原始指针相比，`std::unique_ptr`的便利之处在于，它在执行自身析构函数期间会自动调用所维护对象的析构函数。这降低了内存或其他资源泄漏的风险。

清单`6-1-1-1`显示了类`Book`的源代码，该类将在本节后面使用。类`Book`是一个简单的类，它保存与书籍相关的信息，包括作者、书名、出版年份和副本数量。该类本身定义了用于检索这些属性的访问器函数、两个调整副本数量的成员函数`buy()`和`sell()`，以及格式化函数。它还定义了合适的构造函数和一个析构函数。源代码示例`Ch06_01`和`Ch06_02`使用类`Book`来演示`std::unique_ptr`的用法。

## 清单 6-1-1-1

示例 Ch06_01 – 类 `Book`

```cpp
//-------------------------------------------------------------------------
// Book.h
//-------------------------------------------------------------------------
#include 
#include 
#include 
class Book
{
friend struct std::formatter;
public:
Book();
Book(const char* author, const char* title, int year_pub, int num_copies);
~Book();
std::string Author() const { return m_Author; };
std::string Title() const { return m_Title; };
int YearPub() const { return m_YearPub; };
int NumCopies() const { return m_NumCopies; };
void set(const char* author, const char* title, int year_pub, int num_copies)
{
m_Author = author;
m_Title = title;
m_YearPub = year_pub;
m_NumCopies = num_copies;
}
int sell(int num_copies);
void buy(int num_copies);
private:
std::string to_str() const;
std::string m_Author {};
std::string m_Title {};
int m_YearPub {};
int m_NumCopies {};
};
// class Book formatter
template  struct std::formatter : std::formatter
{
constexpr auto parse(std::format_parse_context& fpc)
{ return fpc.begin(); }
auto format(const Book& book, std::format_context& fc) const
{  return std::format_to(fc.out(), "{}", book.to_str()); }
};
//-------------------------------------------------------------------------
// Book.cpp
//-------------------------------------------------------------------------
#include 
#include 
#include 
#include "Book.h"
#include "Common.h"
// note: std::println() calls in ctors and dtor are for demo purposes only
Book::Book()
{
//  std::println("class Book - default ctor");
}
Book::Book(const char* author, const char* title, int year_pub, int num_copies) :
m_Author {author}, m_Title {title},
m_YearPub {year_pub}, m_NumCopies {num_copies}
{
//  std::println("class Book - ctor for '{:s}'", m_Title);
}
Book::~Book()
{
//  std::println("class Book - dtor for '{:s}'", m_Title);
}
int Book::sell(int num_copies)
{
if (num_copies = num_copies)
{
m_NumCopies -= num_copies;
return num_copies;
}
else
{
int nc_ret = m_NumCopies;
m_NumCopies = 0;
return nc_ret;
}
}
void Book::buy(int num_copies)
{
if (num_copies < 0)
throw std::runtime_error("Book::buy() - invalid value: 'num_copies'");
m_NumCopies += num_copies;
}
std::string Book::to_str() const
{
std::string s {};
std::format_to(std::back_inserter(s), {"[{:s}, '{:s}', {:d}, {:d}]"},
m_Author, m_Title, m_YearPub, m_NumCopies);
return s;
}
```

## 清单 6-1-1-2

示例 Ch06_01 – `Ch06_01_ex1()`

清单 6-1-1-2 显示了测试函数 `Ch06_01_ex1()` 的源代码。在该函数的开头代码块中，使用运算符 `new` 动态分配了类 `Book` 的两个实例。执行这些语句会调用为类 `Book` 定义的参数化构造函数。接下来的几个代码块使用分配的 `Book` 对象执行 `std::println()` 和 `sell()` 操作。最后一个代码块使用运算符 `delete` 释放 `book1` 和 `book2`。此操作还会执行两个 `Book` 对象的析构函数。

```cpp
//-------------------------------------------------------------------------
// Ch06_01_ex.cpp
//-------------------------------------------------------------------------
#include 
#include 
#include 
#include "Ch06_01.h"
#include "Book.h"
#include "RN.h"
void Ch06_01_ex1()
{
Book* book1 = new Book("艾萨克·牛顿", "《自然哲学的数学原理》", 1687, 5);
Book* book2 = new Book("查尔斯·达尔文", "《物种起源》", 1859, 4);
// 执行操作 - 非异常安全
std::println("\n 初始值：");
std::println("book1: {}", *book1);
std::println("book2: {}", *book2);
book1->sell(2);
book2->sell(3);
std::println("\n 执行 sell 操作后：");
std::println("book1: {}", *book1);
std::println("book2: {}", *book2);
delete book1;
delete book2;
}
```

函数 `Ch06_01_ex1()` 是正确的，因为它正确地使用了 `new` 和 `delete` 来为对象 `book1` 和 `book2` 分配和释放存储空间。然而，如果 `sell()` 或 `std::println()` 抛出异常，则会发生内存泄漏。为了解决这个缺陷，`Ch06_01_ex2()` 添加了一个 `try`-`catch` 结构来捕获 `sell()` 或 `std::println()` 抛出的任何异常。清单 6-1-2 显示了这个示例的源代码。

## Ch06_01 – 智能指针与资源管理

### 示例 1：`Ch06_01_ex2()` - 手动内存管理

```
void Ch06_01_ex2()
{
    Book* book1 = new Book("玛丽·居里", "《镭的发现》", 1921, 2);
    Book* book2 = new Book("阿尔伯特·爱因斯坦", "《相对论的意义》", 1923, 3);

    std::println("\n 初始值：");
    std::println("book1: {}", *book1);
    std::println("book2: {}", *book2);

    try
    {
        book1->sell(1);
        book2->sell(5);

        std::println("\n 执行 sell 操作后：");
        std::println("book1: {}", *book1);
        std::println("book2: {}", *book2);
    }
    catch (const std::exception& ex)
    {
        std::println("捕获到异常 Ch06_01_ex2(): {:s}", ex.what());
    }

    delete book1;
    delete book2;
}
```

`Ch06_01_ex2()` 中的 `catch` 块仅包含对 `std::println()` 的调用。在生产环境中，此块中的代码可能会更复杂。这里需要认识到的最重要的细节是，在 `catch` 块之后有两个 `delete` 的使用，它们在正常处理过程中或发生异常时删除 `book1` 和 `book2`。

### 示例 2：`Ch06_01_ex3()` - 使用 `std::unique_ptr`

在大多数 C++ 程序中，添加代码来处理潜在的异常是必需的。然而，仅仅为了防止内存或其他资源泄漏而插入额外的 `try`-`catch` 块通常会导致代码膨胀和不必要的复杂性。源代码示例 `Ch06_01_ex3()`（如清单 6-1-3 所示）演示了如何使用 `std::unique_ptr`，这是一种更简单的替代方案。

```
void Ch06_01_ex3()
{
    std::unique_ptr<Book> book1 = std::make_unique<Book>("理查德·费曼",
        "《量子电动力学》", 1962, 12);
    std::unique_ptr<Book> book2 = std::make_unique<Book>("斯蒂芬·霍金",
        "《时间简史》", 1988, 19);

    std::println("\n 初始值：");
    std::println("book1: {}", *book1);
    std::println("book2: {}", *book2);

    book1->sell(9);
    book2->sell(4);

    std::println("\n 执行 sell 操作后：");
    std::println("book1: {}", *book1);
    std::println("book2: {}", *book2);
}
```

`Ch06_01_ex3()` 的第一条语句利用 `std::make_unique<Book>()` 创建了一个智能指针，该指针包含一个 `Book` 类型的对象。更具体地说，函数 `std::make_unique<Book>()` 调用运算符 `new` 来分配和构造一个 `Book` 类型的对象；然后它将一个指向新分配的 `Book` 对象的指针插入到名为 `book1` 的 `std::unique_ptr<Book>` 实例中。`Ch06_01_ex3()` 中的下一条语句创建了另一个名为 `book2` 的 `std::unique_ptr<Book>` 实例。

`Ch06_01_ex3()` 中的其余代码像前两个函数一样使用了 `std::println()` 和 `sell()`。请注意，`std::unique_ptr<Book>` 对象 `book1` 和 `book2` 像原始指针一样使用 `operator->` 和 `operator*()`。另外，请注意，没有额外的样板代码来确保删除由 `book1` 和 `book2` 维护的 `Book` 对象。这些对象在执行相应的 `std::unique_ptr<Book>` 析构函数期间会自动删除，即使抛出异常也是如此。如果特定用例需要，你可以向 `Ch06_01_ex3()` 添加一个 `try`-`catch` 块来处理 `std::println()` 或 `sell()` 抛出的任何异常。从这个示例中得出的关键要点是，不需要额外的样板代码来防止因未能删除一个或两个已分配的 `Book` 对象而导致的内存泄漏。

### 示例 3：`Ch06_01_ex4()` - 传递 `std::unique_ptr` 的引用

在示例 `Ch06_01_ex4()` 的顶部附近（如清单 6-1-4 所示），定义了一个名为 `buy_copies()` 的 lambda 表达式。请注意，此函数对象需要一个类型为 `std::unique_ptr<Book>&` 的参数。这里使用引用是因为按值传递 `std::unique_ptr` 对象需要创建智能指针的新副本，这是被禁止的。回想一下，`std::unique_ptr` 对象对其包含的对象保持独占所有权；允许复制操作将违反此要求。如果你不确定在此处使用引用，请将 `buy_copies()` 的参数从引用更改为值并重新编译代码。`Ch06_01_ex4()` 中的其余代码说明了 `buy_copies()` 的使用。请注意，虽然 `Ch06_01_ex4()` 使用了 lambda 表达式，但你也可以定义一个接受类型为 `std::unique_ptr&` 参数的常规函数。

```
void Ch06_01_ex4()
{
    // std::unique_ptr 通过引用传递
    auto buy_copies = [](const std::unique_ptr<Book>& book)
    {
        // RN::get_value 返回一个随机整数值（参见 RN.h）
        int num_copies = RN::get_value() % 20 + 1;
        book->buy(num_copies);
        return num_copies;
    };

    // 将 std::unique_ptr& 传递给另一个函数
    std::unique_ptr<Book> book = std::make_unique<Book>("艾萨克·牛顿",
        "《自然哲学的数学原理》", 1687, 5);

    std::println("\nbook: {}", *book);
    int num_copies = buy_copies(book);
    std::println("num_copies: {:d}", num_copies);
    std::println("book: {}", *book);
}
```

### 示例 4：`Ch06_01_ex5()` - 管理对象数组

函数 `Ch06_01_ex5()`（如清单 6-1-5 所示）重点介绍了使用包含 `Book` 对象 C 风格数组的 `std::unique_ptr`。与前一个示例类似，函数 `Ch06_01_ex5()` 以定义名为 `buy_copies()` 的 lambda 表达式开始。请注意，对于此示例，`buy_copies()` 需要一个类型为 `Book&` 的参数。

```
void Ch06_01_ex5()
{
    auto buy_copies = [](Book& book)
    {
        int num_copies = RN::get_value() % 20 + 1;
        book.buy(num_copies);
        return num_copies;
    };

    constexpr size_t num_books {2};
    std::unique_ptr<Book[]> books = std::make_unique<Book[]>(num_books);

    // 操作元素 book[0]
    books[0].set("艾萨克·牛顿", "《自然哲学的数学原理》", 1687, 5);
    std::println("\nbooks[0]: {}", books[0]);
    int num_copies0 = buy_copies(books[0]);
    std::println("num_copies0: {:d}", num_copies0);
    std::println("books[0]: {}", books[0]);

    // 操作元素 book[1]
    books[1].set("查尔斯·达尔文", "《物种起源》", 1859, 4);
    std::println("\nbooks[1]: {}", books[1]);
    int num_copies1 = buy_copies(books[1]);
    std::println("num_copies1: {:d}", num_copies1);
    std::println("books[1]: {}", books[1]);
}
```

在 lambda 表达式定义之后，是以下语句：

```
std::unique_ptr<Book[]> books = std::make_unique<Book[]>(num_books);
```

# 智能指针的使用

类 `std::unique_ptr` 为 C 风格数组定义了一个偏特化版本。请注意，`books` 的对象类型是 `Book[]`。在执行 `std::make_unique()` 之后，对象 `books` 独占了一个 C 风格 `Book[2]` 数组的所有权。下一个代码块的第一条语句 `books[0].set("Isaac Newton", "Principia", 1687, 5)` 初始化了 `books[0]`。在这个表达式中，`std::unique_ptr<>::operator[]`^(²⁰) 返回对 `books` 中第一个 `Book` 对象的引用。初始化之后是对 `buy_copies(books[0])` 的调用。`Ch06_01_ex5()` 中的最后一个代码块使用 `books[2]` 执行了相同的操作。

清单 6-1-6 展示了演示函数 `Ch06_01_ex6()` 的源代码。该函数演示了如何使用 `std::move()` 将 `Book` 对象的所有权从一个 `std::unique<Book>` 转移到另一个。执行 `std::move()` 操作后，`book1` 的状态是未定义的。这里需要指出，由于 `std::unique_ptr` 的独占所有权要求，`operator=` 和拷贝构造函数被显式定义为 `delete`。

```
void Ch06_01_ex6()
{
    std::unique_ptr book1 = std::make_unique("Isaac Newton",
        "Principia", 1687, 5);
    std::println("book1: {}", *book1);
    // 使用 std::move 转移所有权
    std::unique_ptr book2 = std::move(book1);
    std::println("book2: {}", *book2);
//  std::unique_ptr book3 = book2;    // 错误 - 使用了已删除的拷贝构造函数
//  book3 = book2;                    // 错误 - 使用了已删除的 operator=
}
清单 6-1-6
示例 Ch06_01 – Ch06_01_ex6()
```

`std::unique_ptr` 对象的一个常见用途是分配大型临时缓冲区。例如，将整个文件加载到内存缓冲区并处理其中的数据，通常比使用多次读取来处理较小的数据块更快。本节最后一个示例函数演示了 `std::make_unique_for_overwrite()` 的用法。清单 6-1-7 展示了该示例的源代码。

```
void Ch06_01_ex7()
{
    constexpr size_t n {10'000'000};
    // buff1 是值初始化的 - 所有元素都设置为零
    auto buff1 = std::make_unique(n);
    // buff2 是未初始化的
    auto buff2 = std::make_unique_for_overwrite(n);
    // 用随机值填充缓冲区
    RN::fill_buffer(buff1.get(), n);
    RN::fill_buffer(buff2.get(), n);
    // 执行模拟计算
    int sum1 {}, sum2 {};
    for (size_t i = 0; i < n; ++i)
    {
        sum1 += buff1[i];
        sum2 += buff2[i];
    }
    std::println("sum1: {:d}  sum2: {:d}", sum1, sum2);
}
清单 6-1-7
示例 Ch06_01 – Ch06_01_ex7()
```

函数 `Ch06_01_ex7()` 中的代码展示了分配临时缓冲区的两种方法。第一种方法使用 `std::make_unique()`；第二种方法使用 `std::make_unique_for_overwrite()`。这两种技术的主要区别在于，前者将 `buff1` 中的每个 `int` 元素初始化为零，而后者则不会。使用未初始化的缓冲区速度更快，尤其是在缓冲区很大，并且在实例化后很快就会被覆盖的情况下，正如随后对 `RN::fill_buffer()` 的调用所演示的那样。请注意，`buff1.get()` 和 `buff2.get()` 分别获取由 `buff1` 和 `buff2` 管理的 `int*` 指针。以下是示例 `Ch06_01` 的结果：

```
----- Results for example Ch06_01 -----
----- Ch06_01_ex1() -----
Initial values:
book1: [Isaac Newton, 'Principia', 1687, 5]
book2: [Charles Darwin, 'On the Origin of Species', 1859, 4]
After sell operations:
book1: [Isaac Newton, 'Principia', 1687, 3]
book2: [Charles Darwin, 'On the Origin of Species', 1859, 1]
----- Ch06_01_ex2() -----
Initial values:
book1: [Marie Curie, 'The Discovery of Radium', 1921, 2]
book2: [Albert Einstein, 'The Meaning of Relativity', 1923, 3]
After sell operations:
book1: [Marie Curie, 'The Discovery of Radium', 1921, 1]
book2: [Albert Einstein, 'The Meaning of Relativity', 1923, 0]
----- Ch06_01_ex3() -----
Initial values:
book1: [Richard Feynman, 'Quantum Electrodynamics', 1962, 12]
book2: [Stephen Hawking, 'A Brief History of Time', 1988, 19]
After sell operations:
book1: [Richard Feynman, 'Quantum Electrodynamics', 1962, 3]
book2: [Stephen Hawking, 'A Brief History of Time', 1988, 15]
----- Ch06_01_ex4() -----
book: [Isaac Newton, 'Principia', 1687, 5]
num_copies: 18
book: [Isaac Newton, 'Principia', 1687, 23]
----- Ch06_01_ex5() -----
books[0]: [Isaac Newton, 'Principia', 1687, 5]
num_copies0: 5
books[0]: [Isaac Newton, 'Principia', 1687, 10]
books[1]: [Charles Darwin, 'On the Origin of Species', 1859, 4]
num_copies1: 13
books[1]: [Charles Darwin, 'On the Origin of Species', 1859, 17]
----- Ch06_01_ex6() -----
book1: [Isaac Newton, 'Principia', 1687, 5]
book2: [Isaac Newton, 'Principia', 1687, 5]
----- Ch06_01_ex7() -----
sum1: 709820587  sum2: 709820587
```

回顾第 1 章的讨论，类 `Image` 和 `ImageT`（参见清单 1-4-1 和 1-5-1）为像素缓冲区使用了容器类 `std::vector`。对于这些类，使用 `std::make_unique_for_overwrite()` 会是更好的选择，因为调用 `std::vector::resize()` 来调整缓冲区大小可能会触发缓冲区归零操作，从而对性能产生不利影响。

## 使用 std::shared_ptr

`std::shared_ptr` 是另一种智能指针类。与 `std::unique_ptr` 不同，`std::shared_ptr` 共享对象的所有权。被一个或多个 `std::shared_ptr` 共享的对象，会在最后一个拥有所有权的 `std::shared_ptr` 销毁时自动销毁。这降低了内存或其他资源泄漏的风险。共享指针还可用于简化对多线程中使用的共享对象的访问。

图 6-1 展示了多个正在使用的 `std::shared_ptr<T>` 对象的逻辑关系。在此图中，请注意 `std::shared_ptr` 对象 `sp1`、`sp2` 和 `sp3` 包含一个类型为 `T` 的指针，并且每个类型 `T` 的指针都指向同一个对象 `T` 的实例。此外，请注意每个 `std::shared_ptr` 对象都包含一个指向公共 `ControlBlock`^(²¹) 对象的指针。该对象包含一些计数器，用于跟踪共享对象 `T` 所有权的 `std::shared_ptr` 和 `std::weak_ptr` 实例的数量。`std::weak_ptr<T>` 类将在本章后面讨论。

![](img/620057_1_En_6_Fig1_HTML.jpg)

**图 6-1**
多个 `std::shared_ptr<T>` 对象的逻辑关系

使用 `std::shared_ptr` 类似于使用 `std::unique_ptr`。清单 6-2-1 展示了示例 `Ch06_02_ex1()` 的源代码。此示例重点介绍了 `std::shared_ptr` 的基本用法。

```cpp
//-------------------------------------------------------------------------
// Ch06_02_ex.cpp
//-------------------------------------------------------------------------
#include 
#include "Ch06_02.h"
#include "Book.h"
#include "RN.h"
void Ch06_02_ex1()
{
std::shared_ptr book1 = std::make_shared("Richard Feynman",
"Quantum Electrodynamics", 1962, 12);
std::shared_ptr book2 = std::make_shared("Stephen Hawking",
"A Brief History of Time", 1988, 19);
std::println("\nInitial values:");
std::println("book1: {}", *book1);
std::println("book2: {}", *book2);
book1->sell(9);
book2->sell(4);
std::println("\nAfter sell operations:");
std::println("book1: {}", *book1);
std::println("book2: {}", *book2);
}
```

#### 清单 6-2-1
示例 `Ch06_02` – `Ch06_02_ex1()`

`Ch06_02_ex1()` 中的起始代码块使用 `std::make_shared()` 创建了两个名为 `book1` 和 `book2` 的 `std::shared_ptr<Book>` 对象。随后的 `std::println()` 语句像使用原始指针一样使用 `book1` 和 `book2` 来打印 `Book` 对象。类似地，还使用了 `operator->` 来调用成员函数 `sell()`。

下一个 `std::shared_ptr` 示例，如清单 6-2-2 所示，首先定义了一个名为 `buy_copies()` 的 lambda 表达式。请注意，参数 `std::shared_ptr<Book> book` 是按值传递而非按引用传递。与 `std::unique_ptr` 不同，按值传递 `std::shared_ptr` 是允许的，因为 `operator=` 已被定义。

```cpp
void Ch06_02_ex2()
{
// shared_ptr passed by value
auto buy_copies = [](std::shared_ptr book)
{
// RN::get_value returns a random integer value (see RN.h)
int num_copies = RN::get_value() % 40 + 1;
book->buy(num_copies);
return num_copies;
};
auto book1 = std::make_shared("Marie Curie",
"The Discovery of Radium", 1921, 5);
std::println("\nInitial value:");
std::println("book1 (use_count: {}): {}", book1.use_count(), *book1);
// using copy constructor
auto book2 = book1;
std::println("\nAfter book2 assignment:");
std::println("book1 (use_count: {}): {}", book1.use_count(), *book1);
std::println("book2 (use_count: {}): {}", book2.use_count(), *book2);
// using buy_copies()
int num_copies = buy_copies(book1);
std::println("\nafter buy_copies() (num_copies = {:d})", num_copies);
std::println("book1 (use_count: {}): {}", book1.use_count(), *book1);
std::println("book2 (use_count: {}): {}", book2.use_count(), *book2);
// using assignment operator
std::shared_ptr book3 {};
book3 = book2;
num_copies = buy_copies(book3);
std::println("\nafter buy_copies() (num_copies = {:d})", num_copies);
std::println("book1 (use_count: {}): {}", book1.use_count(), *book1);
std::println("book2 (use_count: {}): {}", book2.use_count(), *book2);
std::println("book3 (use_count: {}): {}", book3.use_count(), *book3);
}
```

#### 清单 6-2-2
示例 `Ch06_02` – `Ch06_02_ex2()`

在 `buy_copies()` 的定义之后，是一个创建 `std::shared_ptr<Book> book1` 的代码块。同一代码块中的 `std::println()` 语句调用了 `book1.use_count()`，该函数返回当前共享所管理 `Book` 对象所有权的 `std::shared_ptr` 实例数量。当使用 `use_count()` 来跟踪 `std::shared_ptr` 的使用情况时，请记住它可能返回零（例如，在调用 `std::shared_ptr::reset()` 之后）。

在接下来的代码块中，语句 `auto book2 = book1` 创建了第二个 `std::shared_ptr<Book>` 对象。执行此语句后，`book1` 和 `book2` 共享同一个 `Book` 对象的所有权。如果你提前查看 `Ch06_02_ex2()` 的结果部分，你会注意到 `use_count()` 返回的值是 2 而不是 1，并且 `book1` 和 `book2` 打印出了相同的数据。

下一个代码块使用 `num_copies = buy_copies(book1)` 执行一个模拟交易，该交易更新了由 `book1` 维护的 `Book` 对象的 `m_NumCopies`。在结果部分，请注意在执行 `buy_copies()` 之后，`book1` 和 `book2` 的 `m_NumCopies` 是相同的。最后一个代码块演示了如何使用 `std::shared_ptr::operator=` 来初始化 `book3`。赋值之后，`use_count()` 返回值 3，如结果部分所示。

清单 6-2-3 展示了示例 `Ch06_02_ex3()` 的源代码。此示例演示了在新作用域中创建额外的 `std::shared_ptr<Book>` 对象。在 `if` 代码块内，`book1.use_count()` 返回的值是 4。在 `if` 代码块之后，`book1.use_count()` 返回值 1，因为 `std::shared_ptr<Book>` 对象 `book2`、`book3` 和 `book4` 已不复存在。这里值得指出的是，在 `if` 块内创建和删除额外的 `std::shared_ptr<Book>` 对象不会导致任何额外的 `Book` 类构造函数或析构函数调用。要观察这一点，请移除 `Book` 构造函数和析构函数中 `std::println()` 语句的注释，然后编译并运行代码。

```cpp
void Ch06_02_ex3()
{
auto book1 = std::make_shared("Marie Curie",
"The Discovery of Radium", 1921, 5);
std::println("\nOuter scope");
std::println("book1 (use_count: {}): {}", book1.use_count(), *book1);
if (book1->YearPub() == 1921)
{
// make copies in new scope
auto book2 = book1;
auto book3 = book1;
auto book4 = book1;
std::println("\nInner scope");
std::println("book1 (use_count: {}): {}", book1.use_count(), *book1);
}
std::println("\nOuter scope");
std::println("book1 (use_count: {}): {}", book1.use_count(), *book1);
}
```

### 清单 6-2-3
示例 `Ch06_02` – `Ch06_02_ex3()`

以下是示例 `Ch06_02` 的结果：

```
----- Results for example Ch06_02 -----
---- Ch06_02_ex1() ----
Initial values:
book1: [Richard Feynman, 'Quantum Electrodynamics', 1962, 12]
book2: [Stephen Hawking, 'A Brief History of Time', 1988, 19]
After sell operations:
book1: [Richard Feynman, 'Quantum Electrodynamics', 1962, 3]
book2: [Stephen Hawking, 'A Brief History of Time', 1988, 15]
---- Ch06_02_ex2() ----
Initial value:
book1 (use_count: 1): [Marie Curie, 'The Discovery of Radium', 1921, 5]
After book2 asignment:
book1 (use_count: 2): [Marie Curie, 'The Discovery of Radium', 1921, 5]
book2 (use_count: 2): [Marie Curie, 'The Discovery of Radium', 1921, 5]
after buy_copies() (num_copies = 23)
book1 (use_count: 2): [Marie Curie, 'The Discovery of Radium', 1921, 28]
book2 (use_count: 2): [Marie Curie, 'The Discovery of Radium', 1921, 28]
after buy_copies() (num_copies = 33)
book1 (use_count: 3): [Marie Curie, 'The Discovery of Radium', 1921, 61]
book2 (use_count: 3): [Marie Curie, 'The Discovery of Radium', 1921, 61]
book3 (use_count: 3): [Marie Curie, 'The Discovery of Radium', 1921, 61]
---- Ch06_02_ex3() ----
Outer scope
book1 (use_count: 1): [Marie Curie, 'The Discovery of Radium', 1921, 5]
Inner scope
book1 (use_count: 4): [Marie Curie, 'The Discovery of Radium', 1921, 5]
Outer scope
book1 (use_count: 1): [Marie Curie, 'The Discovery of Radium', 1921, 5]
```

## 使用 `std::weak_ptr`

智能指针类 `std::weak_ptr` 有助于在不拥有对象所有权的情况下共享对象。`std::weak_ptr` 的实例通常用于处理涉及持有 `std::shared_ptr` 对象的循环引用。

清单 6-3-1 展示了示例 `Ch06_03_ex1()` 的源代码。此示例演示了 `std::weak_ptr` 的使用。函数 `Ch06_03_ex1()` 首先创建了一个名为 `book1` 的 `std::shared_ptr<Book>` 实例。紧接着两次 `std::println()` 调用之后，是语句 `std::weak_ptr book1_wp(book1)`。执行此表达式后，`book1_wp` 引用了与 `book1` 相同的 `Book` 对象，但它*并不*拥有底层对象的所有权；该对象仍由 `book1` 拥有。

```cpp
//-------------------------------------------------------------------------
// Ch06_03_ex.cpp
//-------------------------------------------------------------------------
#include 
#include "Ch06_03.h"
#include "Book.h"
void Ch06_03_ex1()
{
// create std::shared_ptr
std::shared_ptr book1 = std::make_shared("Albert Einstein",
"The Meaning of Relativity", 1923, 3);
std::println("\nInitial values:");
std::println("book1 (use_count: {}): {}", book1.use_count(), *book1);
// create std::weak_ptr
std::weak_ptr book1_wp(book1);
// using lock() - converts std::weak_ptr to std::shared_ptr
std::shared_ptr book1_wp_locked = book1_wp.lock();
if (!book1_wp_locked)
{
// lock() fails if std::weak_ptr object is empty
std::println("lock failed!");
return;
}
std::println("\nAfter lock()");
std::println("book1_wp_locked (use_count: {}):\n  {}",
book1_wp_locked.use_count(), *book1_wp_locked);
std::println("book1 (use_count: {}): {}", book1.use_count(), *book1);
// using reset()
std::println("\nAfter reset()");
std::println("book1 (use_count: {}): {}", book1.use_count(), *book1);
}
```

### 清单 6-3-1
示例 `Ch06_03` – `Ch06_03_ex1()`

与`std::share_ptr`不同，函数不能使用`operator->`或`operator*()`来解引用`std::weak_ptr`的底层对象。为此，必须使用成员函数`lock()`将`std::weak_ptr`转换为`std::shared_ptr`。在函数`Ch06_03_ex1()`中，语句`std::shared_ptr<Book> book1_wp_locked = book1_wp.lock()`执行此操作。请注意，如果`std::weak_ptr`对象为空，则`std::weak_ptr::lock()`会返回一个空的`std::shared_ptr`对象。转换之后，`book1_wp_locked`可以像常规的`std::shared_ptr`一样使用。在`Ch06_03_ex1()`的末尾附近是语句`book1_wp_locked.reset()`。执行此语句会移除`book1_wp_locked`对`book1`所维护的`Book`对象的访问。请注意，在结果部分中，执行`reset()`后，`book1.use_count()`等于1，而不是`book1_wp_locked`活跃时的2。

`Ch06_03_ex1()`的目的是说明基本的`std::weak_ptr`对象用法。正如在此函数中所使用的，类`std::weak_ptr`与`std::shared_ptr`相比并没有提供任何实际优势。然而，`std::weak_ptr`的一个典型用例是避免维护`std::shared_ptr`的对象之间的循环引用。清单6-3-2展示了一个演示此功能的源代码示例。该清单首先定义了两个名为`S1`和`S2`的简单结构体。请注意，结构体`S1`定义了属性`std::shared_ptr<S2> S2_sp`，而结构体`S2`定义了属性`std::shared_ptr<S1> S1_sp`和`std::weak_ptr<S1> S1_wp`。

```cpp
struct S2;
struct S1
{
S1()  {std::println("S1 ctor");}
~S1() {std::println("S1 dtor");}
std::shared_ptr S2_sp {};
};
struct S2
{
S2()  {std::println("S2 ctor");}
~S2() {std::println("S2 dtor");}
std::shared_ptr S1_sp {};
std::weak_ptr S1_wp {};
};
void Ch06_03_ex2()
{
// 循环 shared_ptrs - 析构函数未执行
std::shared_ptr s1_sp {std::make_shared()};
std::shared_ptr s2_sp {std::make_shared()};
s1_sp->S2_sp = s2_sp;
s2_sp->S1_sp = s1_sp;
}
清单 6-3-2
示例 Ch06_03 – Ch06_03_ex2()
```

函数`Ch06_03_ex2()`（同样展示在清单6-3-2中）首先创建了一个名为`s1_sp`的`std::shared_ptr<S1>`对象，该对象拥有一个`S1`类型的对象。下一条语句`std::shared_ptr<S2> s2_sp {std::make_shared<S2>()}`实例化了`s2_sp`，它拥有一个`S2`类型的对象。在创建了这些`std::shared_ptr`之后，`Ch06_03_ex2()`使用`s1_sp->S2_sp = s2_sp`将`s2_sp`的一个副本保存到`s1_sp`所拥有的`S1`对象中。下一条语句`s2_sp->S1_sp = s1_sp`将`s1_sp`的一个副本保存到`s2_sp`所拥有的`S2`对象中。如果你提前查看结果部分，会注意到`S1`和`S2`的构造函数被执行了，但相应的析构函数却没有。原因是`S1::S2_sp`和`S2::S1_sp`的`use_count()`都等于1；只有当`use_count()`等于0时，`std::shared_ptr`才会删除其维护的对象。

清单6-3-3展示了示例`Ch06_03_ex3()`的源代码。该示例与前一个示例完全相同，只是最后一条语句变成了`s2_sp->S1_wp = s1_sp`。执行此表达式会将`s1_sp`的一个副本保存到类型为`std::weak_ptr<S1>`的`s2_sp->S1_wp`中。请注意结果部分，共享对象`S1`和`S2`的析构函数现在被正确执行了。

```cpp
void Ch06_03_ex3()
{
// 循环 shared_ptr/weak_ptr - 析构函数已执行
std::shared_ptr s1_sp {std::make_shared()};
std::shared_ptr s2_sp {std::make_shared()};
s1_sp->S2_sp = s2_sp;
s2_sp->S1_wp = s1_sp;
}
清单 6-3-3
示例 Ch06_03 – Ch06_03_ex3()
```

在示例`Ch06_03`中，结构体`S2`的定义包含了一个`std::shared_ptr`和一个`std::weak_ptr`，以便在`Ch06_03_ex2()`和`Ch06_03_ex3()`中都能使用`struct S2`。在生产代码中，只需要`std::weak_ptr`即可。以下是示例`Ch06_03`的结果：

```
----- 示例 Ch06_03 的结果 -----
----- Ch06_03_ex1() -----
初始值：
book1 (use_count: 1): [Albert Einstein, 'The Meaning of Relativity', 1923, 3]
调用 lock() 后
book1_wp_locked (use_count: 2):
[Albert Einstein, 'The Meaning of Relativity', 1923, 3]
book1 (use_count: 2): [Albert Einstein, 'The Meaning of Relativity', 1923, 3]
调用 reset() 后
book1 (use_count: 1): [Albert Einstein, 'The Meaning of Relativity', 1923, 3]
----- Ch06_03_ex2() -----
S1 ctor
S2 ctor
----- Ch06_03_ex2() -----
S1 ctor
S2 ctor
S1 dtor
S2 dtor
```

### 总结

以下是本章的关键学习要点：

*   现代C++强烈不鼓励使用原始指针。对于大多数用例，使用智能指针通常是更优的选择，因为它能确保所有适用的析构函数都被执行。

*   `std::unique_ptr`智能指针维护对象的独占所有权。`std::unique_ptr`的实例不能被复制；但其管理的对象可以被移动到另一个`std::unique_ptr`。

*   `std::shared_ptr`与其他`std::shared_ptr`共享对象所有权。由一个或多个`std::shared_ptr`维护的对象会在最后一个拥有所有权的`std::shared_ptr`被销毁时自动删除。

*   `std::weak_ptr`是一种智能指针，用于促进对非拥有对象的共享。它们主要用于确保当持有`std::shared_ptr`对象的对象之间存在循环引用时，相应的析构函数能够被执行。

脚注 1   2   3