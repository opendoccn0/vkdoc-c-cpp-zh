# 19. 一等函数

在 C++ 中，你有经济舱函数、商务舱函数和头等舱函数，它们都提供不同程度的舒适度、空间、隐私和机上服务……不，当然，*一等*这个词的意思并非如此。^(⁵⁶) 让我们重新开始：

在计算机科学中，如果一种编程语言允许你将函数像任何其他变量一样对待，那么它就被称为提供*一等函数*。例如，在这种语言中，你可以像将整数或字符串赋值给变量一样，将函数作为值赋给变量。你可以将函数作为参数传递给其他函数，或者将其作为另一个函数的结果返回。乍一看，你可能觉得很难想象这种语言结构的适用性，但它们非常有用且强大。

本章将介绍 C++ 在这方面提供的内容，从函数指针和函数对象到通过 lambda 表达式定义的匿名函数和闭包（别担心，在本章结束之前，所有这些花哨的术语都会变得清晰明了）。特别是 C++11 中引入的 lambda 表达式，彻底重塑了 C++。它将语言的表现力提升到了一个全新的水平。这在很大程度上归功于标准库中大量使用一等函数参数。其泛型算法库（这是下一章的主题）的函数模板，尤其是 lambda 表达式的主要用例。

在本章中，你将学习

*   什么是函数指针以及它的用途
*   函数指针的局限性以及如何使用标准的面向对象技术和运算符重载来克服这些局限性
*   什么是 lambda 表达式
*   如何定义 lambda 表达式
*   什么是 lambda 闭包，以及为什么它比匿名函数更强大
*   什么是捕获子句以及如何使用它
*   如何将任何一等函数作为参数传递给另一个函数
*   `std::function<>` 如何让你将任何一等函数表示为变量

## 指向函数的指针

你已经熟悉了指向数据的指针，即存储内存中那些包含其他变量、数组或动态分配内存值的区域地址的变量。然而，计算机程序不仅仅是数据。分配给计算机程序的内存中另一个基本部分保存着其可执行代码，由编译后的 C++ 语句块组成。自然，属于给定函数的所有编译代码通常会组合在一起。

*指向函数的指针*或*函数指针*是一个变量，它可以存储函数的地址，因此在执行期间的不同时间点可以指向不同的函数。你使用指向函数的指针来调用其地址处的函数。不过，仅凭地址不足以调用函数。为了正常工作，指向函数的指针还必须存储每个参数的类型以及返回类型。显然，定义指向函数的指针所需的信息将限制该指针可以指向的函数范围。它只能存储具有特定类型和数量的参数以及特定返回类型的函数的地址。这类似于存储数据项地址的指针。指向 `int` 类型的指针只能指向包含 `int` 类型值的位置。

### 定义指向函数的指针

以下是一个指针的定义，它可以存储参数类型为 `long*` 和 `int` 并返回 `long` 类型值的函数的地址：

```cpp
long (*fun_ptr)(long*, int); // 变量 fun_ptr（指向返回 long 的函数的指针）
```

由于所有括号的存在，这乍看起来可能有点奇怪。指针变量的名称是 `fun_ptr`。它没有指向任何东西，因为它没有被初始化。理想情况下，它应该被初始化为 `nullptr` 或某个特定函数的地址。指针名称和星号周围的括号是必不可少的。没有它们，这条语句将声明一个函数而不是定义一个指针变量，因为 `*` 会绑定到类型 `long`：

```cpp
long *fun_ptr(long*, int);   // 函数 fun_ptr() 的原型，返回 long*
```

指向函数的指针定义的一般形式如下：

```cpp
return_type (*pointer_name)(parameter_types);
```

该指针只能指向与其定义中指定的 `return_type` 和 `parameter_types` 完全相同的函数。

当然，你应该总是在声明指针时对其进行初始化。你可以将指向函数的指针初始化为 `nullptr` 或函数名。假设你有一个具有以下原型的函数：

```cpp
long findMaximum(const long* array, size_t size);  // 返回最大元素
```

那么你可以使用以下语句定义并初始化一个指向该函数的指针：

```cpp
long (*fun_ptr)(const long*, size_t) { findMaximum };
```

使用 `auto` 将使定义指向此函数的指针变得简单得多：

```cpp
auto fun_ptr = findMaximum;
```

你也可以使用 `auto*` 来强调 `fun_ptr` 是一个指针：

```cpp
auto* fun_ptr = findMaximum;
```

这将 `fun_ptr` 定义为指向任何与 `findMaximum()` 具有相同参数列表和返回类型的函数的指针，并用 `findMaximum()` 的地址初始化它。你可以通过赋值来存储任何具有相同参数列表和返回类型的函数的地址。如果 `findMinimum()` 与 `findMaximum()` 具有相同的参数列表和返回类型，你可以像这样让 `fun_ptr` 指向它：

```cpp
fun_ptr = findMinimum;
```

注意

尽管函数名本身已经计算为函数指针类型的值，但你也可以使用取地址运算符 `&` 显式地获取其地址。换句话说，以下语句与前面的语句具有相同的效果：

```cpp
auto* fun_ptr = &findMaximum;
fun_ptr = &findMinimum;
```

有些人建议始终添加取地址运算符，因为这样做可以更明显地表明你正在创建一个指向函数的指针。

要使用 `fun_ptr` 调用 `findMinimum()`，只需像使用函数名一样使用指针名。以下是一个示例：

```cpp
long data[] {23, 34, 22, 56, 87, 12, 57, 76};
std::cout << "最小值是 " << fun_ptr(data, std::size(data));
```

这将输出 `data` 数组中的最小值。与指向变量的指针一样，在用它调用函数之前，你应该确保指向函数的指针确实包含一个函数的地址。如果没有初始化，几乎可以保证程序会灾难性地崩溃。

为了感受这些新奇的指向函数的指针以及它们在实际中的表现，让我们在一个可运行的程序中尝试一下：

```cpp
// Ex19_01.cpp
// 练习函数指针
import ;
long sum(long a, long b);           // 函数原型
long product(long a, long b);       // 函数原型
int main()
{
long(*fun_ptr)(long, long) {};    // 函数指针
fun_ptr = product;
std::cout << "3 * 5 = " << fun_ptr(3, 5) << std::endl; // 通过 fun_ptr 调用 product()
fun_ptr = sum;                    // 将指针重新指向 sum()
std::cout << "3 * (4+5) + 6 = "   // 通过 fun_ptr 两次调用 sum()
<< fun_ptr(product(3, fun_ptr(4, 5)), 6) << std::endl;
}
// 将两个值相乘的函数
long product(long a, long b) { return a * b; }
// 将两个值相加的函数
long sum(long a, long b) { return a + b; }
```

此示例产生以下输出：

```
3 * 5 = 15
3 * (4+5) + 6 = 33
```

这算不上一个实用的程序，但它确实展示了如何定义函数指针、为其赋值以及使用它来调用函数。在常规的前置声明之后，你将 `fun_ptr` 定义并初始化为一个函数指针，它可以指向 `sum()` 或 `product()` 这两个函数中的任意一个。

`fun_ptr` 被初始化为 `nullptr`，因此在使用它之前，需要将函数 `product()` 的地址存入 `fun_ptr`。随后，在输出语句中通过指针 `fun_ptr` 间接调用了 `product()` 函数。指针名称的使用方式与函数名完全相同，其后紧跟括号内的函数参数，就像使用原始函数名一样。如果指针像这样定义和初始化，可以省去很多麻烦：

```cpp
auto* fun_ptr = product;
```

为了展示其灵活性，指针被改为指向 `sum()`。然后，它在一个极其复杂的表达式中再次被用于执行一些简单的算术运算。这表明，你可以像使用它所指向的函数一样使用函数指针。图 19-1 说明了这一过程。

![../images/326945_6_En_19_Chapter/326945_6_En_19_Fig1_HTML.png](img/326945_6_En_19_Fig1_HTML.png)

图 19-1. 使用函数指针执行表达式

### 高阶函数的回调函数

*函数指针*是一种完全合理的类型，这意味着函数也可以拥有这种类型的参数。该函数随后可以通过其函数指针参数，在调用时调用参数所指向的函数。你可以仅将函数名作为参数传递给“函数指针”类型的参数。作为参数传递给另一个函数的函数被称为*回调函数*；接受另一个函数作为参数的函数被称为*高阶函数*。考虑以下示例：

```cpp
// Optimum.cppm - 一个用于确定给定向量中最优元素的函数模板
export module optimum;
import ;
export template 
const T* findOptimum(const std::vector& values, bool (*compare)(const T&, const T&))
{
if (values.empty()) return nullptr;
const T* optimum = &values[0];
for (size_t i {1}; i < values.size(); ++i)
{
if (compare(values[i], *optimum))
optimum = &values[i];
}
return optimum;
}
```

这个高阶函数模板泛化了我们之前提到的 `findMaximum()` 和 `findMinimum()` 函数。你传递给 `compare` 参数的函数指针决定了计算哪种“最优值”。参数的类型强制你传递一个指向函数的指针，该函数接受两个 `T` 类型的值作为输入并返回一个布尔值。这个被指向的函数预期会比较两个 `T` 值，并评估第一个值是否在某种程度上“优于”第二个值。高阶函数 `findOptimum()` 随后通过其 `compare` 参数重复调用给定的比较函数，并根据结果确定其向量参数中所有 `T` 值中哪个是最佳或最优的。

关键在于，作为 `findOptimum()` 的调用者，你决定了对于一个 `T` 值来说，优于或更优于另一个值意味着什么。如果你想要最小元素，就传递一个等价于小于运算符的比较函数；如果你想要最大元素，就让 `compare` 回调的行为类似于大于运算符；以此类推。让我们看看实际效果：

```cpp
// Ex19_02.cpp
// 练习使用函数指针作为回调函数
import ;
import ;
import optimum;
// 比较函数原型：
bool less(const int&, const int&);
template  bool greater(const T&, const T&);
bool longer(const std::string&, const std::string&);
int main()
{
std::vector numbers{ 91, 18, 92, 22, 13, 43 };
std::cout )  names{ "Moe", "Larry", "Shemp", "Curly", "Joe", "Curly Joe" };
std::cout ) 
bool greater(const T& one, const T& other) { return one > other; }
bool longer(const std::string& one, const std::string& other)
{
return one.length() > other.length();
}
```

该程序输出以下结果：

```
Minimum element: 13
Maximum element: 92
Alphabetically last name: Shemp
Longest name: Curly Joe
```

前两次对 `findOptimum()` 的调用表明，该函数确实可用于查找给定向量中的最小值和最大值。顺便提一下，我们展示了函数指针也可以指向函数模板的实例化，例如 `greater<>()`。你只需在 `<` 和 `>` 之间指定其所有模板参数来显式实例化该模板即可。

示例的后半部分可能更有趣。如你所知，`std::string` 的默认比较运算符是按字母顺序比较字符串的。就像在电话簿中一样，Shemp 因此总是排在最后。但有时你更倾向于以不同的方式比较字符串。向 `findOptimum()` 等函数添加回调参数便实现了这一点。我们在 `Ex19_02` 中通过向 `findOptimum()` 传递指向 `longer()` 的指针来查找最长的字符串，从而展示了这种能力。

这个示例展示了高阶函数和回调在你与代码重复的无尽斗争中的巨大价值。如果没有一等函数，你为了运行 `Ex19_02` 可能已经需要编写至少三个不同的 `findOptimum()` 函数：`findMinimum()`、`findMaximum()` 和 `findLongest()`。这三个函数都将包含相同的循环，以从给定向量中提取相应的最优值。虽然对于初学者来说，多次编写这样的循环可能是一个很好的练习，但这很快就会变得乏味，并且在专业软件开发中肯定没有立足之地。幸运的是，标准库提供了大量类似于 `findOptimum()` 的通用算法供你复用，所有这些算法都接受类似的回调函数，使你能够根据需求进行调整。我们将在下一章更详细地讨论这一点。

注意

一等回调函数的用途远不止作为高阶函数的参数。回调在日常面向对象编程的其他方面也被积极使用。对象通常将回调函数存储在其成员变量中。回调函数可以服务于多种目的。回调可以构成逻辑中用户可配置的步骤，或者向其他对象发出某个事件已发生的信号。各种形式的回调促进了多种标准的面向对象惯用法，最显著的是经典观察者模式的变体。不过，讨论面向对象设计超出了本书的范围；有其他优秀的书籍专门研究这一主题。你可以在本章末尾的练习中找到回调成员变量的基本示例。

### 函数指针的类型别名

我们相信你一定会同意，定义函数指针变量的语法相当繁琐。这种语法用得越少越好。`auto` 关键字可以提供帮助，但有时你确实需要显式指定函数指针的类型。例如，当函数指针用作函数参数或对象的成员变量时。然而，由于“指向函数的指针”只是和其他类型一样的一种类型，你可以使用 `using` 关键字为此类类型定义别名（参见第 3 章）。

举个例子，我们不妨考虑 `Ex19_02` 中 `findOptimum()` 函数模板里回调参数的定义：

```cpp
bool (*compare)(const T&, const T&)
```

不幸的是，这个类型包含一个模板类型参数 `T`，这使事情变得稍微复杂了一些。我们先简化一下，从一个具体的类型模板实例化开始：

```cpp
bool (*string_compare)(const std::string&, const std::string&)
```

要获得这个变量的类型，只需复制整个变量定义并去掉变量名 `string_compare`：

```cpp
bool (*)(const std::string&, const std::string&)
```

这个类型相当冗长，因此非常值得为其创建一个别名。使用基于 `using` 关键字的现代语法，为此类型定义别名非常简单直接：

```cpp
using StringComparison = bool (*)(const std::string&, const std::string&);
```

这个类似赋值的声明的右侧只是匹配了类型名称；左侧当然是你选择的名称。有了这个类型别名，声明像 `string_compare` 这样的参数立刻变得不那么繁琐，可读性也大大增强：

```cpp
StringComparison string_compare
```

`using` 语法用于类型别名的一个好处是，它可以优雅地扩展到模板化类型。要为 `Ex19_02` 中 `compare` 回调参数的类型定义别名，你只需以最自然的方式泛化 `StringComparison` 的定义；像往常一样，只需在其前面加上 `template` 关键字，后跟尖括号内的模板参数列表：

```cpp
template <typename T>
using Comparison = bool (*)(const T&, const T&);
```

这定义了一个*别名模板*，它是一个生成类型别名的模板。在 `optimum` 模块中，你可以使用这个模板来简化 `findOptimum()` 的签名：

```cpp
export template <typename T>
using Comparison = bool (*)(const T&, const T&);
export template <typename T>
const T* findOptimum(const std::vector<T>& values, Comparison<T> compare);
```

当然，你也不能忘记从模块中 `export` 这个别名模板。

一旦导入，你也可以使用别名模板来定义一个具有具体类型的变量：

```cpp
Comparison<std::string> string_compare{ longer };
```

> **注意**
>
> 作为历史参考，以下是使用旧的 `typedef` 语法定义 `StringComparison` 的方式（另请参见第 3 章）：
>
> ```cpp
> typedef bool (*StringComparison)(const std::string&, const std::string&);
> ```
>
> 由于别名名称不必要地出现在中间，这种语法再次比使用 `using` 关键字的语法复杂得多。此外，使用 `typedef` 甚至无法定义别名模板。因此，我们在第 3 章得出的结论依然成立，并且比以往任何时候都更坚定：要定义类型别名，你应该始终使用 `using`；在现代 C++ 中，`typedef` 没有立足之地。

## 函数对象

就像指向数据值的指针一样，指向函数的指针是 C++ 从 C 语言继承而来的底层语言结构。并且和原始指针一样，函数指针也有其局限性，这些局限性可以通过面向对象的方法来克服。在第 6 章中，你了解到智能指针是针对本质上不安全的原始指针的面向对象解决方案。在本节中，我们将介绍一种类似的技术，其中使用对象作为普通 C 风格函数指针的更强大替代方案。这些对象被称为*函数对象*或*仿函数*（这两个术语同义）。与函数指针一样，函数对象的行为完全像一个函数；但与原始函数指针不同，它是一个完整的类类型对象——拥有自己的成员变量，甚至可能还有其他各种成员函数。我们将向你展示，因此函数对象比普通的 C 风格函数指针更强大、更具表现力。

### 基本函数对象

*函数对象*（function object）或*仿函数*（functor）是一种可以像函数一样被调用的对象。构造函数对象的关键在于重载函数调用运算符，正如第 13 章中简要介绍的那样。为了说明如何实现，我们将定义一个封装了以下简单函数的函数对象类：

```cpp
bool less(int one, int other) { return one < other; }
```

快速回顾一下你在第 13 章中学到的内容，下面展示了如何定义一个带有重载函数调用运算符的类：

```cpp
// Less.cppm - 一个基本的仿函数对象类
export module less;
export class Less
{
public:
    bool operator()(int a, int b) const { return a < b; }
};
```

这个基本的仿函数类只有一个成员：一个函数调用运算符。这里需要记住的主要一点是，函数调用运算符用 `operator()` 表示，其实际参数列表仅在初始的一对空括号*之后*指定。除此之外，它与其他运算符函数并无二致。

有了这个类定义，你就可以创建第一个函数对象，然后像调用实际函数一样调用它：

```cpp
Less less;                           // 创建一个'小于'仿函数...
const bool is_less = less(5, 6);     // ...并'调用'它
std::cout << (is_less? "5 is less than 6" : "Huh?") << std::endl;
```

当然，这里被“调用”的并非对象本身，而是它的函数调用运算符函数。如果你喜欢自虐和代码混淆，也可以将 `less(5,6)` 写成 `less.operator()(5,6)`。

诚然，创建一个仿函数仅仅为了立即调用它，这并没有什么实际用处。但如果你将仿函数用作回调函数，情况就会变得有趣一些。为了演示这一点，你首先需要泛化 `Ex19_02` 中的 `findOptimum()` 模板，因为它目前只接受函数指针作为其回调参数。当然，专门为 `Less` 类型创建一个额外的重载，会违背最初设计带有回调的高阶函数的初衷。而且，也不存在一个单一类型能够涵盖所有函数对象类类型。因此，泛化像 `findOptimum()` 这样的函数最常用的方法是声明第二个模板类型参数，并将其用作 `compare` 参数的类型：

```cpp
// Optimum.cppm - 一个用于确定给定向量中最优元素的函数模板
export module optimum;
import <vector>;
export template <typename T, typename Comparison>
const T* findOptimum(const std::vector<T>& values, Comparison compare)
{
    if (values.empty()) return nullptr;
    const T* optimum = &values[0];
    for (size_t i {1}; i < values.size(); ++i)
    {
        if (compare(values[i], *optimum))
            optimum = &values[i];
    }
    return optimum;
}
```

因为 `Comparison` 是一个模板类型参数，你现在可以使用任意类型的 `compare` 参数来调用 `findOptimum()`。当然，只有当 `compare` 参数是一个可以用两个 `T&` 参数调用的类函数值时，模板的实例化才能编译通过。目前你已经知道有两类参数可能符合要求：

*   类型为 `bool (*)(const T&, const T&)`（或类似类型，例如 `bool (*)(T, T)`）的函数指针。因此，如果你将这个新的 `findOptimum<>()` 定义插入到 `Ex19_02` 中，该示例仍然可以像之前一样正常工作。

*   像 `Less` 这样具有相应函数调用运算符的函数对象。

我们的下一个示例演示了这两种选项：

```cpp
// Ex19_03.cpp
// 练习使用仿函数作为回调函数
import <iostream>;
import <vector>;
import optimum;
import less;
template <typename T>
bool greater(const T& one, const T& other) { return one > other; }
int main()
{
    Less less;     // 创建一个'小于'仿函数
    std::vector<int> numbers{ 91, 18, 92, 22, 13, 43 };
    std::cout << "最小的数字是 " << *findOptimum(numbers, less) << std::endl;
    std::cout << "最大的数字是 " << *findOptimum(numbers, greater<int>) << std::endl;
}
```

### 标准函数对象

你可以通过向标准库的许多模板提供一等函数来自定义它们，就像你在示例 `Ex19_02` 和 `Ex19_03` 中对 `findOptimum<>()` 所做的那样。对于常规函数，你大多可以使用普通的函数指针，但对于内置运算符，这却行不通。你无法创建指向内置运算符的指针。当然，快速定义一个函数（如 `Ex19_02` 中）或一个仿函数类（`Ex19_03` 中的 `Less`）来模拟运算符的行为很容易，但每次都针对每个运算符这样做很快就会变得繁琐。

当然，标准库的设计者也考虑到了这一点。因此，标准库的 `<functional>` 模块定义了一系列函数对象类模板，每个模板对应一个你可能想传递给其他模板的内置运算符。例如，类模板 `std::less<>` 本质上与 `Ex19_03` 中的 `Less` 模板类似。在导入 `<functional>` 模块后，你可以将 `Ex19_03` 中 `less` 变量的定义替换为以下内容：

```cpp
std::less<int> less;   // 创建一个'小于'仿函数
```

> **提示**
>
> 从 C++14 开始，推荐使用 `<functional>` 模块中函数对象类型的方式实际上是省略类型参数，例如：
>
> ```cpp
> std::less less;      // 创建一个'小于'仿函数
> ```
>
> `<functional>` 定义的模板采用了更高级的模板编程技术，以确保在没有显式类型参数的情况下定义的仿函数，其行为通常与以传统方式定义的仿函数完全相同，但在涉及隐式转换的特定情况下，`std::less<>` 类型的函数对象可能比 `std::less<int>` 类型的函数对象生成更高效的代码（或者，用一个更常见的例子来说，比 `std::less<std::string>` 类型更高效）。不过，更详细地解释这一点会让我们偏离主题。请相信我们：如果你总是简单地省略类型参数，就能保证编译器在所有情况下都能生成最优代码。此外，这还能省去一些输入，所以这显然是双赢的！

表 19-1 列出了完整的模板集合。与往常一样，所有这些类型都定义在 `std` 命名空间中。

**表 19-1. `<functional>` 模块提供的函数对象类模板**

| 比较运算   | `less<>`, `greater<>`, `less_equal<>`, `greater_equal<>`, `equal_to<>`, `not_equal_to<>` |
|------------|-----------------------------------------------------------------------------------------|
| 算术运算   | `plus<>`, `minus<>`, `multiplies<>`, `divides<>`, `modulus<>`, `negate<>`               |
| 逻辑运算   | `logical_and<>`, `logical_or<>`, `logical_not<>`                                        |
| 位运算     | `bit_and<>`, `bit_or<>`, `bit_xor<>`, `bit_not<>`                                       |

我们可以使用 `std::greater<>` 来替换 `Ex19_03` 中的 `greater<>` 函数模板。这难道不很棒吗？

```cpp
std::vector<int> numbers{ 91, 18, 92, 22, 13, 43 };
std::cout << "最小的数字是 " << *findOptimum(numbers, std::less{}) << std::endl;
std::cout << "最大的数字是 " << *findOptimum(numbers, std::greater{}) << std::endl;
```

这次，我们直接在函数调用表达式内部将 `std::less<>` 和 `greater<>` 函数对象创建为临时对象，而不是先将它们存储到命名变量中。你可以在 `Ex19_03A` 中找到该程序的这个变体。

### 参数化函数对象

或许你已经注意到，到目前为止，你见过的所有函数对象实际上都没有比普通函数指针更强大。既然定义普通函数要简单得多，为什么还要费尽心思去定义一个带有函数调用运算符的类呢？显然，函数对象肯定不止于此吧？

确实不止于此。一旦你开始添加更多成员——无论是变量还是函数——函数对象才真正变得有趣起来。沿用同样的 `findOptimum()` 示例，假设你想要搜索的不是最小或最大的数字，而是最接近某个用户提供值的数字。使用函数和函数指针，你无法干净利落地实现这一点。想想看，回调函数体如何才能访问用户输入的值？如果你只有一个指针，就没有干净的方法将这个值传递给函数。然而，如果你使用一个类似函数的对象，你可以通过将其存储在对象的成员变量中，来传递任何你想要的信息。最简单的方式是直接向你展示如何实现：

```cpp
// Nearer.cppm
// 一个函数对象类，用于根据两个值与构造时提供的第三个值的接近程度进行比较。
module;          // 全局模块片段，用于包含遗留/C 头文件（参见第 11 章）
#include <cmath> // 用于 std::abs()
export module nearer;
export class Nearer
{
public:
    Nearer(int value) : m_value(value) {}
    bool operator()(int x, int y) const
    {
        return std::abs(x - m_value) < std::abs(y - m_value);
    }
private:
    int m_value;
};
```

每个 `Nearer` 类型的函数对象都有一个成员变量 `m_value`，用于存储要比较的值。这个值通过其构造函数传入，因此它可以很容易地是用户之前输入的一个数字。当然，对象的函数调用运算符也能访问这个数字，而这正是使用函数指针作为回调时无法实现的部分。以下程序演示了如何使用这个仿函数类：

```cpp
// Ex19_04.cpp
// 使用带有成员变量的函数对象
import <iostream>;
import <vector>;
import <format>;
import optimum;
import nearer;
int main()
{
    std::vector<int> numbers{ 91, 18, 92, 22, 13, 43 };
    int number_to_search_for {};
    std::cout << "请输入一个数字：";
    std::cin >> number_to_search_for;
    std::cout << std::format("最接近 {} 的数字是 {}",
        number_to_search_for,
        *findOptimum(numbers, Nearer{ number_to_search_for })) << std::endl;
}
```

一次可能的会话可能如下所示：

```
请输入一个数字：50
最接近 50 的数字是 43
```

> **注意**
>
> 在第 13 章中，我们解释了一个真实世界函数对象的例子，它甚至比 `Ex19_04` 中的 `Nearer` 类更进一步：`<random>` 模块中的伪随机数生成器。这些对象不仅仅存储一些（不可变的）成员变量，它们甚至在每次调用其函数调用运算符时改变这些变量，以便每次都能返回一个不同的（看似随机的）数字。这正好展示了函数对象可以比函数指针强大多少。

## Lambda 表达式

`Ex19_04` 清晰地展示了几个要点。首先，它展示了将函数对象作为回调传递的潜力。鉴于它可以拥有任意数量的成员，函数对象无疑比普通函数指针强大得多。但这并不是我们能从 `Ex19_04` 中学到的全部。事实上，如果 `Ex19_04` 还明确揭示了什么，那就是为函数对象定义一个类需要编写相当多的代码。即使是一个像 `Nearer` 这样简单的回调类——它只有一个成员变量——也很快需要大约十行代码。

这就是 *lambda 表达式* 的用武之地。它们提供了一种便捷、紧凑的语法，可以快速定义回调函数或仿函数。而且，语法不仅紧凑，lambda 表达式还允许你在想要使用回调的地方直接定义其逻辑。这通常比必须将逻辑定义在某个类定义的函数调用运算符中要好得多。因此，lambda 表达式通常能产生特别富有表现力且仍然非常易读的代码。

*lambda 表达式* 与函数定义有很多共同之处。在其最基本的形式中，lambda 表达式基本上提供了一种定义无名函数（即 *匿名函数*）的方式。但 lambda 表达式的功能远不止于此。通常，lambda 表达式实际上定义了一个完整的函数对象，它可以携带任意数量的成员变量。其美妙之处在于，不再需要显式定义这个对象的类型；编译器会自动为你生成这个类型。

实际上，你会发现 lambda 表达式与常规函数的不同之处在于，它可以访问定义它的封闭作用域中存在的变量。回想一下 `Ex19_04`，例如，那里的 lambda 表达式将能够访问 `number_to_search_for`，即用户输入的数字。不过，在我们详细研究 lambda 表达式如何访问局部变量之前，让我们先退一步，开始解释如何使用 lambda 表达式定义一个基本的 *未命名* 或 *匿名函数*。

### 定义 Lambda 表达式

考虑以下基本的 lambda 表达式：

```
[] (int x, int y) { return x < y; }
```

如你所见，lambda 表达式的定义看起来确实与函数的定义非常相似。主要区别在于，lambda 表达式以方括号开头，而不是返回类型和函数名。开头的方括号被称为 *lambda 引入符*。它们标志着 lambda 表达式的开始。lambda 引入符的含义远不止于此——方括号并不总是空的——但我们稍后会更深入地解释这一点。lambda 引入符后面跟着圆括号括起来的 *lambda 参数列表*。这个列表与常规函数参数列表完全相同（自 C++14 起，甚至允许使用默认参数值）。在这个例子中，有两个 `int` 类型的参数 `x` 和 `y`。

**提示**

对于没有参数的 lambda 函数，你可以省略空的参数列表 `()`。也就是说，形式为 `[]() {...}` 的 lambda 表达式可以进一步简写为 `[] {...}`。但是，空的 lambda 初始化符 `[]` 绝不能省略。lambda 初始化符始终是必需的，用于标识 lambda 表达式的开始。

lambda 表达式的主体（花括号内的部分）跟在参数列表之后，这同样与普通函数类似。这个 lambda 的主体只包含一条语句，即一条 `return` 语句，该语句也计算要返回的值。通常，lambda 的主体可以包含任意数量的语句。返回类型默认为所返回值的类型。如果没有返回任何内容，则返回类型为 `void`。

至少对 lambda 表达式如何被编译有一个基本概念是很有教育意义的。这将有助于你稍后理解更高级的 lambda 表达式的行为。每当编译器遇到一个 lambda 表达式时，它会在内部生成一个新的类类型。在我们的示例中，生成的类将类似于你在 `Ex19_03` 中定义的 `LessThan` 类。稍微简化一下，这样的类可能看起来像这样：

```
class __Lambda8C1
{
public:
auto operator()(int x, int y) const { return x < y; }
};
```

第一个显著的区别是，隐式类定义将具有一个唯一的、由编译器生成的名称。我们在这里选择了 `__Lambda8C1`，但你的编译器可以使用它想要的任何名称。无法预知这个名称会是什么（至少在编译时不行），也无法保证下次编译同一个程序时它仍然相同。这在一定程度上限制了这些函数对象的使用方式，但限制不大——正如我们将在接下来的一个小节中向你展示的那样。

另一个值得注意的要点是，至少默认情况下，lambda 表达式会生成一个返回类型等于 `auto` 的函数调用 `operator()`。你第一次遇到使用 `auto` 作为返回类型是在第 8 章。当时，我们向你解释过，编译器会尝试根据函数体中的 `return` 语句来推断实际的返回类型。但存在一些限制：`auto` 返回类型推导要求函数的所有 `return` 语句都返回相同类型的值。编译器永远不会应用任何隐式转换——任何转换都需要你显式添加。因此，同样的限制也适用于 lambda 表达式的主体。

你也可以选择显式指定 lambda 函数的返回类型。这样做可以让编译器为 `return` 语句生成隐式转换，或者仅仅是为了让代码更具自文档性。虽然在这里显然没有必要，但你可以像这样为之前的 lambda 提供返回类型：

```
[] (int x, int y) -> bool { return x < y; }
```

返回类型在参数列表之后的 `->` 运算符之后指定，这里类型是 `bool`。

### 命名 Lambda 闭包

如你所知，lambda 表达式会求值得到一个函数对象。这个函数对象正式名称为 *lambda 闭包*，尽管许多人非正式地称其为 *lambda 函数* 或 *lambda*。你无法预先知道 lambda 闭包的类型是什么；只有编译器知道。因此，将 lambda 对象存储在变量中的唯一方法是让编译器为你推导类型：

```
auto less{ [] (int x, int y) { return x < y; } };
```

`auto` 关键字告诉编译器根据赋值右侧的内容（本例中是一个 lambda 表达式）来确定变量 `less` 应该具有的类型。假设编译器为此 lambda 表达式生成了一个名为 `__Lambda8C1` 的类型（如前所示），那么这条语句实际上会被编译为如下形式：

```
__Lambda8C1 less;
```

### 将 Lambda 表达式传递给函数模板

你可以像使用 `Ex19_03` 中等价的函数对象一样使用 `less`：

```
auto less{ [] (int x, int y) { return x < y; } };
std::cout << "最小元素: " << *findOptimum(numbers, less) << std::endl;
```

这是可行的，因为 `Ex19_03` 中 `findOptimum()` 模板的回调参数是用模板类型参数声明的，编译器可以用它为 lambda 闭包的生成类型选择的任何名称来替换该参数：

```
template 
const T* findOptimum(const std::vector& values, Comparison compare);
```

除了先将 lambda 闭包存储在命名变量中，至少同样常见的是直接使用 lambda 表达式作为回调参数，如下所示：

```
std::cout << "最小元素: "
<< *findOptimum(numbers, [] (int x, int y) { return x < y; }) << std::endl;
```

**提示**

前面的语句也可以使用 `Ex19_02` 的 `findOptimum()` 函数模板进行编译，该模板的回调参数仍然必须是一个函数指针（该版本 `findOptimum()` 中相应参数的类型仍然是 `bool (*)(int,int)`）。原因是编译器确保不捕获任何变量的 lambda 闭包始终具有一个（非显式）类型转换运算符，可以转换为等效的函数指针类型。一旦 lambda 闭包需要成员变量，它就不能再被转换为函数指针。我们将在本章后面解释 lambda 闭包如何以及何时将变量捕获到成员变量中。

`Ex19_05` 是 `Ex19_02` 和 `Ex19_03` 的另一个变体，只是这次它使用 lambda 表达式来定义其所有回调函数：

```
// Ex19_05.cpp
// 练习使用 lambda 表达式作为回调函数
import ;
import ;
import ;
import optimum;
int main()
{
std::vector numbers{ 91, 18, 92, 22, 13, 43 };
std::cout  y; })  y; };
auto longer = [](std::string_view x, std::string_view y) { return x.size() > y.size(); };
std::vector names{ "Moe", "Larry", "Shemp", "Curly", "Joe", "Curly Joe" };
std::cout << "按字母顺序排在最后的名称: " << *findOptimum(names, alpha) << std::endl;
std::cout << "最长的名称: " << *findOptimum(names, longer) << std::endl;
}
```

结果将与之前相同。显然，如果你只需要按长度对字符串进行一次排序，那么使用 lambda 表达式比定义一个单独的 `longer()` 函数更方便，并且绝对比定义一个 `Longer` 函数对象类有趣得多。

**提示**

如果 `<functional>` 定义了合适的函数对象类型，那么使用该类型通常比 lambda 表达式更简洁、更易读。例如，`std::less<>` 和 `std::greater<>` 可以轻松替换 `Ex19_05.cpp` 中的前三个 lambda 表达式（另请参见 `Ex19_05A`）。

### 泛型 Lambda

*泛型 Lambda* 是指至少使用一个占位符类型（如 `auto`、`auto&` 或 `const auto&`）作为参数类型的 Lambda 表达式。这样做实际上会将生成的类的函数调用运算符转化为一个*模板*，就像你为该成员函数使用了简写函数模板语法（参见第 10 章）一样。例如，在 `Ex19_05` 中，你可以将 `alpha` 和 `longer` 变量的定义替换为以下内容（这里最好不要使用纯 `auto` 作为占位符，因为这样在排序过程中字符串会被不必要地复制）：

```
auto alpha = [](const auto& x, const auto& y) { return x > y; };
auto longer = [](const auto& x, const auto& y) { return x.length() > y.length(); };
```

这会生成两个未命名的仿函数类，每个类都包含一个成员函数模板，用于实例化函数调用运算符。在 `findOptimum()` 内部，这些运算符模板会以 `const string&` 类型实例化两个参数。你还可以通过向 `Ex19_05` 添加以下代码来进一步强调这些 Lambda 实际上是泛型的：

```
std::cout << alpha(1, 2) << ' ' << alpha(3.0, 4.0) << ' ' << alpha(5, 6.0);
```

这会将泛型 `alpha` 闭包的函数调用运算符模板再实例化三次：一次用于比较两个 `int`，一次用于比较两个 `double`，一次用于比较一个 `int` 和一个 `double`。

从 C++20 开始，你甚至可以使用非简写语法来定义泛型 Lambda。也就是说，你可以在函数参数列表之前显式列出并命名模板参数。示例如下：

```
auto alpha = [](const T& x, const T& y) { return x > y; };
```

使用这个新定义，表达式 `alpha(5, 6.0)` 的编译将会失败，因为编译器无法明确推导出模板类型参数 `T` 的正确类型。

### 捕获子句

正如我们之前所说，Lambda 引入符 `[]` 不一定为空。它可以包含一个*捕获子句*，用于指定如何从 Lambda 体内访问封闭作用域中的变量。方括号之间没有任何内容的 Lambda 表达式体只能使用参数和 Lambda 内部定义的局部变量。没有捕获子句的 Lambda 被称为*无状态 Lambda 表达式*，因为它无法访问其封闭作用域中的任何内容。

如果单独使用，*捕获默认值*子句适用于 Lambda 定义所在封闭作用域中的所有变量。有两种捕获默认值：`=` 和 `&`。接下来我们将依次讨论它们。捕获子句只能包含其中一个捕获默认值，绝不能同时包含两者。

#### 按值捕获

如果在方括号之间放入 `=`，Lambda 体可以按值访问封闭作用域中的所有自动变量。也就是说，虽然所有变量的值在 Lambda 表达式内部都是可用的，但原始变量中存储的值无法被修改。以下是一个基于 `Ex19_04` 的示例：

```
// Ex19_06.cpp
// 使用默认按值捕获子句从 Lambda 表达式体内访问局部变量。
import ;
import optimum;
int main()
{
std::vector numbers{ 91, 18, 92, 22, 13, 43 };
int number_to_search_for {};
std::cout > number_to_search_for;
auto nearer { = {
return std::abs(x - number_to_search_for) < std::abs(y - number_to_search_for);
}};
std::cout << "最接近 " << number_to_search_for << " 的数字是 "
<< *findOptimum(numbers, nearer) << std::endl;
}
```

`=` 捕获子句允许 Lambda 表达式体内按值访问 Lambda 定义所在作用域中的所有变量。在 `Ex19_06` 中，这意味着 Lambda 体至少原则上可以访问 `main()` 的两个局部变量——`numbers` 和 `number_to_search_for`。不过，按值捕获局部变量的效果与按值传递参数有很大不同。为了正确理解捕获的工作原理，再次研究编译器可能为 `Ex19_06` 的 Lambda 表达式生成的类会很有帮助：

```
class __Lambda9d5
{
public:
__Lambda9d5(const int& arg1) : number_to_search_for(arg1) {}
auto operator()(int x, int y) const
{
return std::abs(x - number_to_search_for) < std::abs(y - number_to_search_for);
}
private:
int number_to_search_for;
};
```

Lambda 表达式本身随后会被编译为：

```
__Lambda9d5 nearer{ number_to_search_for };
```

这个类与我们之前在 `Ex19_04` 中定义的 `Nearer` 类完全等价，这并不令人意外。具体来说，闭包对象为 Lambda 函数体内使用的每个周围作用域的局部变量都包含一个成员。我们说这些变量被 Lambda *捕获*了。至少在概念上，生成的类的成员变量与捕获的变量同名。这样，Lambda 表达式体看起来可以访问周围作用域的变量，而实际上它访问的是存储在 Lambda 闭包内部的相应成员变量。

**注意**

Lambda 表达式体未使用的变量（例如 `Ex19_06` 中的 `numbers` 向量）永远不会被默认捕获子句（如 `=`）捕获。

`=` 子句表示所有变量都将按值捕获，这就是为什么 `number_to_search_for` 成员变量具有值类型（在本例中为 `int` 类型）。换句话说，这个 `number_to_search_for` 成员包含原始局部变量的一个*副本*。虽然这意味着原始 `number_to_search_for` 变量的值在函数执行期间在某种意义上可用，但你无法更新它的值。即使允许更新此成员，你也只能更新一个副本。为了避免任何混淆，编译器甚至默认安排你无法从 Lambda 体内更新 `number_to_search_for`——即使是存储在闭包成员变量中的副本也不行。它通过将函数调用运算符 `operator()` 声明为 `const` 来实现这一点。你从第 12 章会记得，你不能从对象的 `const` 成员函数中修改该对象的任何成员变量。

**提示**

在极少数情况下，如果你确实想要修改按值捕获的变量，可以在 Lambda 表达式定义中的参数列表之后添加关键字 `mutable`。这样做会使编译器在生成的类的函数调用运算符中省略 `const` 关键字。请记住，你仍然只是在更新原始变量的一个*副本*。如果你想更新局部变量本身，应该按引用捕获它。接下来将解释按引用捕获变量。

#### 按引用捕获

如果在方括号中放置 `&`，则外围作用域中的所有变量都可通过引用访问，因此 lambda 主体中的代码可以修改它们的值。例如，要统计 `findOptimum()` 执行的比较次数，可以使用以下 lambda 表达式：

```
unsigned count {};
auto counter{ & { ++count; return x < y; } };
findOptimum(numbers, counter);
```

外围作用域中的所有变量都可通过引用访问，因此 lambda 既可以读取也可以修改它们的值。例如，如果将这段代码片段插入 `Ex19_06`，调用 `findOptimum<>()` 后 `count` 的值将为 `5`。

为完整起见，以下是编译器为此 lambda 表达式生成的类似类：

```
class __Lambda6c5
{
public:
__Lambda6c5(unsigned& arg1) : count(arg1) {}
auto operator()(int x, int y) const { ++count; return x < y; }
private:
unsigned& count;
};
```

请注意，这次捕获的变量 `count` 以引用的方式存储在闭包的成员变量中。因此，即使该成员函数被声明为 `const`，`operator()` 中的 `++count` 增量操作也能编译通过。对引用的任何修改都不会改变函数对象本身，而是修改了 `count` 引用所指向的变量。因此，在这种情况下不需要 `mutable` 关键字。

**提示**

虽然 `&` 捕获子句是合法的，但按引用捕获外围作用域中的所有变量并非良好实践，因为存在意外修改其中某个变量的风险。同样，使用 `=` 捕获默认值也可能导致引入代价高昂的副本。因此，更安全的做法是明确指定每个所需变量的捕获方式。我们将在下一节解释如何操作。

#### 捕获特定变量

你可以通过在捕获子句中列出变量名来指定要访问的外围作用域中的特定变量。对于每个变量，你可以选择按值捕获或按引用捕获。通过在变量名前加上 `&` 可以按引用捕获特定变量。你可以将前面的语句重写如下：

```
auto counter{ &count { ++count; return x < y; } };
```

这里，`count` 是外围作用域中唯一可以从 lambda 主体内部访问的变量。`&count` 指定使其可通过引用访问。如果没有 `&`，外围作用域中的 `count` 变量将按值捕获且不可更新。换句话说，`Ex19_06` 中的 lambda 表达式也可以写成如下形式：

```
auto nearer { number_to_search_for {
return std::abs(x - number_to_search_for) < std::abs(y - number_to_search_for);
}};
```

**警告**：不要为想要按值捕获的变量名加上 `=` 前缀。例如，捕获子句 `[=number_to_search_for]` 是无效的；唯一正确的语法是 `[number_to_search_for]`。

当你在捕获子句中放置多个变量时，需要用逗号分隔它们。你可以自由混合按值捕获和按引用捕获的变量。你也可以在捕获子句中包含捕获默认值以及要捕获的特定变量名。例如，捕获子句 `[=, &counter]` 将允许通过引用访问 `counter`，并通过值访问外围作用域中的其他任何变量。类似地，你可以编写诸如 `[&, number_to_search_for]` 的捕获子句，它将按值捕获 `number_to_search_for`，并按引用捕获所有其他变量。如果存在捕获默认值（`=` 或 `&`），它必须始终是捕获列表中的第一项。

**警告**：如果使用捕获默认值，它必须始终放在第一位。因此，像 `[&counter, =]` 或 `[number_to_search_for, &]` 这样的捕获子句是不允许的。

如果你使用 `=` 捕获默认值，则不能再按值捕获任何特定变量；同样，如果使用 `&`，则不能再按引用捕获特定变量。因此，像 `[&, &counter]` 或 `[=, &counter, number_to_search_for]` 这样的捕获子句是不允许的。

#### 捕获 this 指针

在关于变量捕获的最后一小节中，我们将讨论如何在类的成员函数内部使用 lambda 表达式。为了最后一次彻底讲透 `findOptimum<>()` 这个例子，假设你定义了这样一个类：

```cpp
// Finder.cppm - 在成员函数中使用 lambda 表达式的小型类
module;          // 全局模块片段，用于包含传统/C 头文件（见第 11 章）
#include <cmath>  // 用于 std::abs()
export module finder;
import <vector>;
import <optional>;
export class Finder
{
public:
double getNumberToSearchFor() const;
void setNumberToSearchFor(double n);
std::optional<double> findNearest(const std::vector<double>& values) const;
private:
double m_number_to_search_for {};
};
```

`Finder` 示例的完整功能实现位于 `Ex19_07` 目录下。getter 和 setter 成员的定义本身没什么特别之处，但要定义 `findNearest()`，你自然希望重用之前定义的 `findOptimum<>()` 模板。因此，定义该函数的第一个合理尝试可能如下所示：

```cpp
std::optional<double> Finder::findNearest(const std::vector<double>& values) const
{
if (values.empty())
return std::nullopt;
else
return *findOptimum(values, m_number_to_search_for {
return std::abs(x - m_number_to_search_for) < std::abs(y - m_number_to_search_for);
});
}
```

但不幸的是，你的编译器对此不会太满意。问题在于，这里的 `m_number_to_search_for` 是成员变量的名称，而非局部变量的名称。成员变量不能被捕获，无论是按值还是按引用都不行；只有局部变量和函数参数才能被捕获。为了让 lambda 表达式能够访问当前对象的成员，你应该在捕获子句中添加关键字 `this`，如下所示：

```cpp
return *findOptimum(values, this {
return std::abs(x - m_number_to_search_for) < std::abs(y - m_number_to_search_for);
});
```

通过捕获 `this` 指针，你实际上赋予了 lambda 表达式访问外围成员函数所能访问的所有成员的权限。也就是说，即使 lambda 闭包将是 `Finder` 之外某个类的对象，其函数调用运算符仍然可以访问 `Finder` 的所有 `protected` 和 `private` 成员，包括通常对 `Finder` 来说是 `private` 的成员变量 `m_number_to_search_for`。当我们说*所有*成员时，我们确实是指所有成员。除了成员变量，lambda 表达式因此也可以访问所有成员函数——无论是 `public`、`protected` 还是 `private` 的。因此，编写示例 lambda 的另一种方式如下：

```cpp
return *findOptimum(values, this {
return std::abs(x - getNumberToSearchFor()) < std::abs(y - getNumberToSearchFor());
});
```

**注意**：与成员函数本身完全一样，访问成员时无需添加 `this->`。编译器会为你处理。

除了 `this` 指针，你仍然可以捕获其他变量。你可以将 `this` 与 `&` 或 `=` 捕获默认值以及/或者任意命名变量的捕获序列组合使用。此类捕获子句的示例包括 `[=, this]`、`[this, &counter]` 和 `[x, this, &counter]`。

**警告**：从技术上讲，`=` 捕获默认值仍然意味着捕获 `this` 指针，但此行为在 C++20 中已被弃用，不应再依赖。也就是说，在旧代码中，你可能仍然会遇到这样的表达式：

```cpp
return *findOptimum(values, = { // 同时也捕获了 this（已弃用）
return std::abs(x - m_number_to_search_for) < std::abs(y - m_number_to_search_for);
});
```

在 C++20 代码中，你应该始终显式捕获 `this` 指针，绝不要通过 `=` 隐式捕获（如果你不这样做，编译器很可能会发出警告）。

## `std::function<>` 模板

函数指针的类型与函数对象或 lambda 闭包的类型截然不同。前者是指针，后者是类。乍一看，编写适用于任何可想象的回调（即函数指针、函数对象或 lambda 闭包）的代码的唯一方法似乎是使用 `auto` 或模板类型参数。这正是我们在前面示例中为 `findOptimum<>()` 模板所做的。正如你将在下一章中看到的，标准库中大量使用了相同的技术。

使用模板确实有其代价。你面临模板代码膨胀的风险，即编译器必须为所有不同类型的回调生成特化代码，即使出于性能原因并不需要这样做。它也有其局限性：如果你需要一个回调函数的 `vector<>`——一个可能混合填充了函数指针、函数对象和 lambda 闭包的 `vector<>`，该怎么办？

为了应对这类场景，`<functional>` 模块定义了 `std::function<>` 模板。使用 `std::function<>` 类型的对象，你可以存储、复制、移动和调用任何类型的类函数实体——无论是函数指针、函数对象还是 lambda 闭包。以下示例正好演示了这一点：

```cpp
// Ex19_08.cpp
// 使用 std::function 模板
import <iostream>;
import <functional>;
#include <cmath>        // 用于 std::abs()
// 一个全局的 less() 函数
bool less(int x, int y) { return x < y; }

int main()
{
std::function<bool(int, int)> compare;
compare = less;              // 将函数指针存储到 compare 中
std::cout << "18  8: " << std::boolalpha << compare(18, 8) << std::endl;

auto less_fobj = [](int x, int y) { return x < y; };  // 函数对象
compare = less_fobj;           // 将函数对象存储到 compare 中
std::cout << "18 nearer to 10 than 8: " << compare(18, 8) << std::endl;

compare = [](int x, int y) { return std::abs(x - 10) < std::abs(y - 10); };
// 将 lambda 存储到 compare 中
std::cout << "18 nearer to 10 than 8: " << compare(18, 8) << std::endl;

std::function<void()> empty;
if (empty)             // 或者等价地：'if (empty != nullptr)'
{
std::cout << "empty is not empty?!" << std::endl;
empty(a);
}
}
```

输出如下所示：

```
18  8: true
18 nearer to 10 than 8: false
```

在程序的第一部分，我们定义了一个 `std::function<>` 变量 `compare`，并依次向其分配了三种不同类型的一级函数：首先是函数指针，然后是函数对象，最后是 lambda 闭包。在每次分配之间，都会调用所有三个一级函数。更准确地说，它们是通过 `compare` 变量的函数调用运算符间接调用的。换句话说，`std::function<>` 本身就是一个函数对象——一个可以封装任何其他类型一级函数的函数对象。

对于可以分配给给定 `std::function<>` 的类函数实体，只有一个限制。它们必须都具有匹配的返回类型和参数类型。这些类型要求是在 `std::function<>` 类型模板的尖括号之间指定的。例如，在 `Ex19_08` 中，`compare` 的类型是 `std::function<bool(int,int)>`。这表明 `compare` 只接受可以用两个 `int` 参数调用并且返回值可转换为 `bool` 的一级函数。

**提示**：类型为 `std::function<bool(int,int)>` 的变量不仅可以存储签名恰好为 `(int, int)` 的一级函数，还可以存储任何可以用两个 `int` 参数*调用*的函数。这之间存在细微差别。后者意味着签名如 `(const int&, const int&)`、`(long, long)` 甚至 `(double, double)` 的函数也是可以接受的。类似地，返回类型不必完全*等于* `bool`。只要其值可以*转换*为布尔值即可。因此，返回 `int` 甚至 `double*` 或 `std::unique_ptr<std::string>` 的函数也可以工作。你可以通过修改 `Ex19_08.cpp` 中 `less()` 函数的签名和返回类型来尝试这一点。

`std::function<>` 类型模板实例化的一般形式如下：

```
std::function<ReturnType(ParamType1, ParamType2, ...)>
```

`ReturnType` 并非可选，因此要表示不返回值的函数，你应为 `ReturnType` 指定 `void`。类似地，对于没有参数的函数，你仍然必须包含一个空的参数类型列表 `()`。任何 `ParamType` 以及 `ReturnType` 都允许使用引用类型和 `const` 限定符。总而言之，这是指定函数类型要求最自然的方式。

一个默认构造的 `std::function<>` 对象尚不包含任何可调用的第一类函数。调用其函数调用运算符将导致抛出 `std::bad_function_call` 异常。在程序的最后五行中，我们向你展示了如何验证一个 `function<>` 是否可调用。如示例所示，有两种方式：`function<>` 可以隐式转换为布尔值（通过一个非显式的转换运算符），或者它可以与 `nullptr` 进行比较（尽管通常 `function<>` 不需要包含指针）。

`std::function<>` 模板构成了使用 `auto` 或模板类型参数的一种强大替代方案。与其他方法相比，其主要优势在于 `std::function<>` 允许你为第一类函数变量命名类型。能够命名此类型有助于在比高阶函数模板更广泛的使用场景中利用支持 lambda 的回调函数：例如，`std::function<>` 可用于函数参数和成员变量（无需借助模板），或将第一类函数存储到容器中。可能性是无限的。你将在后面的练习中找到一个此类使用的基本示例。

## 总结

本章介绍了各种形式和风格的第一类函数——从普通的 C 风格函数指针，到面向对象的函数对象，再到完整的闭包。我们展示了 lambda 表达式提供了一种特别通用且富有表现力的语法，不仅用于定义匿名函数，还用于创建能够从其周围环境捕获任意数量变量的 lambda 闭包。与函数对象一样，lambda 表达式比函数指针强大得多；但与函数对象不同的是，它们不需要你指定一个完整的类——编译器会为你处理这项繁琐的任务。当 lambda 表达式与 C++ 标准库的算法库等结合使用时，它们才能真正发挥其优势，其中许多高阶模板函数都有一个参数，你可以为其提供 lambda 表达式作为实参。我们将在下一章中再次讨论这一点。

本章涵盖的最重要要点如下：

* 函数指针存储函数的地址。函数指针可以存储任何具有指定返回类型、参数数量和参数类型的函数的地址。
* 你可以使用函数指针来调用其包含地址处的函数。你也可以将函数指针作为函数参数传递。
* 函数对象或仿函数是通过重载函数调用运算符而行为完全类似于函数的对象。
* 可以向函数对象添加任意数量的成员变量或函数，使其比普通函数指针通用得多。
* 函数对象功能强大，但确实需要相当多的编码来设置。这就是 lambda 表达式的用武之地；它们减轻了为你需要的每个函数对象定义类的负担。
* lambda 表达式定义了一个匿名函数或一个函数对象。lambda 表达式通常用于将函数作为参数传递给另一个函数。
* lambda 表达式总是以一个 lambda 引入符开始，该引入符由一对可以为空的方括号组成。
* lambda 引入符可以包含一个捕获子句，该子句指定可以从 lambda 表达式主体中访问封闭作用域中的哪些变量。变量可以按值捕获或按引用捕获。
* 有两种默认捕获子句：`=` 指定封闭作用域中的所有变量都按值捕获，`&` 指定封闭作用域中的所有变量都按引用捕获。
* 捕获子句可以指定要按值或按引用捕获的特定变量。
* 按值捕获的变量将创建一个本地副本。默认情况下，该副本不可修改。在参数列表后添加 `mutable` 关键字允许修改按值捕获的变量的本地副本。
* 你可以使用尾置返回类型语法为 lambda 表达式指定返回类型。如果你不指定返回类型，编译器将从 lambda 主体中的第一个 `return` 语句推导出返回类型。
* 你可以使用定义在 `<functional>` 模块中的 `std::function<>` 模板类型来指定函数参数的类型，该参数将接受任何第一类函数作为实参，包括 lambda 表达式。实际上，它允许你为变量（无论是函数参数、成员变量还是自动变量）指定一个命名类型，该变量可以保存一个 lambda 闭包。这是一项否则很难实现的功能，因为只有编译器才知道此类型的名称。

## 练习

以下练习让你能够尝试本章所学的内容。如果遇到困难，请回顾本章寻求帮助。如果之后仍然卡住，你可以从 Apress 网站 ([`www.apress.com/book/download.html`](http://www.apress.com/book/download.html)) 下载解决方案，但这确实应该是最后的手段。

* 练习 19-1. 定义并测试一个 lambda 表达式，该表达式返回一个 `vector<string>` 容器中以给定字母开头的元素数量。
* 练习 19-2. 在本书中，你已经定义了各种排序函数，但它们总是按升序排序，并且总是根据 `<` 运算符的求值结果进行排序。显然，一个真正通用的排序函数会受益于一个比较回调函数，这与你在本章中一直使用的 `findOptimum<>()` 模板完全类似。获取练习 10-6 的解决方案，并相应地泛化其 `sort<>()` 模板。使用它来按降序（即从大到小）排序一个整数序列；按字母顺序排序一个字符序列，忽略大小写（`'a'` 必须排在 `'B'` 之前，即使 `'B' < 'a'`）；以及按升序排序一个浮点值序列，但忽略符号（因此 `5.5` 应排在 `-55.2` 之前，但不应排在 `-3.14` 之前）。
* 练习 19-3. 在本练习中，你将比较两种排序算法的性能。给定一个包含 *n* 个元素的序列，理论上快速排序平均应使用大约 *n* log[2] *n* 次比较，而冒泡排序则使用 *n*² 次。让我们看看你是否能在实践中复现这些理论结果！首先，重用上一个练习中的快速排序模板（或许将其重命名为 `quicksort()`？）。然后，你应该从 `Ex5_09` 中提取冒泡排序算法，并将其泛化以适用于任何元素类型和比较回调函数。接下来，定义一个整数比较函数对象，该对象会统计其被调用的次数（它可以按你喜欢的任何顺序进行排序）。使用它来统计两种算法排序例如 500、1000、2000 和 4000 个介于 1 到 100 之间的随机整数值序列所需的比较次数。这些数字是否至少大致符合理论预期？
* 练习 19-4. 创建一个泛型函数，用于收集一个 `vector<T>` 中所有满足给定一元回调函数的元素。该回调函数接受一个 `T` 值，并返回一个布尔值，指示该元素是否应成为函数输出的一部分。结果元素将被收集并返回到另一个 vector 中。使用这个高阶函数从一个整数序列中收集所有大于用户提供值的数字，从一个字符序列中收集所有大写字母，以及从一个字符串序列中收集所有回文。回文是指正向和反向读起来都一样的字符串（例如，`"racecar"`、`"noon"` 或 `"kayak"`）。
* 练习 19-5. 如前所述，回调函数除了作为高阶函数的参数外，还有许多更有趣的用途。它们在更高级的面向对象设计中也经常被使用。虽然创建一个完整的、复杂的相互通信对象系统会让我们偏离主题太远，但一个关于其工作原理的基本示例应该能帮助你入门。首先，恢复练习 18-1 中的 `Truckload` 类。创建一个封装了单个 `Truckload` 对象的 `DeliveryTruck` 类。添加 `DeliveryTruck::deliverBox()` 方法，该方法不仅对其 `Truckload` 应用 `removeBox()`，还会通知任何感兴趣的方，指定的 `Box` 已被递送。当然，它是通过调用一个回调函数来实现的。实际上，要让一个 `DeliveryTruck` 可以拥有任意数量的回调函数，每当一个 `Box` 被递送时，所有这些回调函数都会被调用（新递送的 `Box` 随后将作为参数传递给这些回调函数）。例如，你可以将这些回调函数存储在一个 `std::vector<>` 成员中。新的回调函数通过 `DeliveryTruck::registerOnDelivered()` 成员添加。我们将选择适当的类型留给你，但我们确实期望支持所有已知的一级函数风格（即函数指针、函数对象和 lambda 闭包）。在现实生活中，货运公司可以使用此类回调函数来累积递送时间的统计数据、向客户发送其 `Box` 已到达的电子邮件等。在你的情况下，一个较小的测试程序就足够了。它至少应注册以下回调函数：一个全局的 `logDelivery()` 函数，该函数将递送的 `Box` 流式输出到 `std::cout`；以及一个 lambda 表达式，用于统计任何 `Box` 被递送的次数。
* 注：你在本练习中要实现的内容是经常使用的观察者模式的一种变体。在这种经典面向对象设计模式的术语中，`DeliveryTruck` 被称为*可观察对象*，而通过回调函数被通知的实体被称为*观察者*。这种模式的优点在于，可观察对象不需要知道其观察者的具体类型，这意味着两者可以完全独立地开发和编译。

脚注 1