# 19. 一等函数

C++有经济舱函数、商务舱函数和头等舱函数，它们都提供不同程度的舒适度、空间、隐私和机上服务……不，当然这不是术语*一等*的含义。^(⁷⁴) 让我们重新开始。

在计算机科学中，如果一种编程语言允许你将函数像任何其他变量一样对待，那么它就被称为提供*一等函数*。例如，在这种语言中，你可以将函数作为值赋给变量，就像处理整数或字符串一样。你可以将函数作为参数传递给其他函数，或者将函数作为另一个函数的结果返回。乍一看，你可能觉得很难想象这种语言结构的适用性，但它们非常有用且强大。

本章介绍 C++在这方面提供的内容，范围从函数指针和函数对象到通过 lambda 表达式定义的匿名函数和闭包（别担心，所有这些花哨的术语在本章结束前你都会明白）。特别是 C++11 中 lambda 表达式的引入，彻底重塑了 C++。它将语言的表现力提升到了一个全新的水平。这在很大程度上归功于标准库中大量使用一等函数参数。其通用算法库（这是下一章的主题）的函数模板是 lambda 表达式的主要用例。

在本章中，你将学习

*   什么是函数指针以及它的用途

*   函数指针的局限性以及如何使用标准的面向对象技术和运算符重载来克服这些局限性

*   什么是 lambda 表达式

*   如何定义 lambda 表达式

*   什么是 lambda 闭包，以及为什么它比匿名函数更强大

*   什么是捕获子句以及如何使用它

*   如何将任何一等函数作为参数传递给另一个函数

*   `std::function<>`如何让你将任何一等函数表示为变量

## 指向函数的指针

你已经熟悉指向数据的指针，即存储内存中那些包含其他变量、数组或动态分配内存值的区域地址的变量。然而，计算机程序不仅仅是数据。分配给计算机程序的内存中另一个重要部分保存着其可执行代码，由编译后的 C++语句块组成。自然，属于给定函数的所有编译代码通常会组合在一起。

*指向函数的指针*或*函数指针*是一个变量，它可以存储函数的地址，因此在执行期间的不同时间点可以指向不同的函数。你使用指向函数的指针来调用其地址处的函数。然而，仅凭地址不足以调用函数。为了正常工作，指向函数的指针还必须存储每个参数的类型以及返回类型。显然，定义指向函数的指针所需的信息将限制该指针可以指向的函数范围。它只能存储具有特定类型和数量的参数以及特定返回类型的函数的地址。这类似于存储数据项地址的指针。指向`int`类型的指针只能指向包含`int`类型值的位置。



### 定义函数指针

以下是一个指针的定义，该指针可以存储参数类型为 `long*` 和 `int`、返回类型为 `long` 的函数的地址：

```
long (*fun_ptr)(long*, int); // 变量 fun_ptr（指向返回 long 类型的函数的指针）
```

由于括号众多，初看可能有些奇怪。指针变量名为 `fun_ptr`。由于未初始化，它不指向任何内容。理想情况下，应将其初始化为 `nullptr` 或某个特定函数的地址。指针名和星号周围的括号至关重要。没有它们，这条语句将声明一个函数而非定义指针变量，因为 `*` 会绑定到类型 `long`：

```
long *fun_ptr(long*, int);   // 函数 fun_ptr() 的原型，该函数返回 long*
```

指向函数的指针定义的一般形式如下：

```
return_type (*pointer_name)(parameter_types);
```

该指针只能指向与其定义中指定的 `return_type` 和 `parameter_types` 完全相同的函数。

当然，你应该始终在声明指针时对其进行初始化。你可以将函数指针初始化为 `nullptr` 或某个函数名。假设你有一个具有以下原型的函数：

```
long findMaximum(const long* array, std::size_t size);  // 返回最大元素
```

那么你可以使用以下语句定义并初始化一个指向该函数的指针：

```
long (*fun_ptr)(const long*, std::size_t) { findMaximum };
```

使用 `auto` 将使定义指向该函数的指针变得简单得多：

```
auto fun_ptr{ findMaximum };
```

你也可以使用 `auto*` 来强调 `fun_ptr` 是一个指针：

```
auto* fun_ptr{ findMaximum };
```

这将 `fun_ptr` 定义为指向任何与 `findMaximum()` 具有相同参数列表和返回类型的函数的指针，并将其初始化为 `findMaximum()` 的地址。你可以通过赋值操作存储任何具有相同参数列表和返回类型的函数的地址。如果 `findMinimum()` 与 `findMaximum()` 具有相同的参数列表和返回类型，你可以像这样让 `fun_ptr` 指向它：

```
fun_ptr = findMinimum;
```

注意

尽管函数名本身已经求值为函数指针类型的值，但你也可以使用取地址运算符 `&` 显式地获取其地址。换句话说，以下语句与之前的语句效果相同：

```
auto* fun_ptr = &findMaximum;
fun_ptr = &findMinimum;
```

有些人建议始终添加取地址运算符，因为这样做可以更明确地表明你正在创建一个指向函数的指针。

要使用 `fun_ptr` 调用 `findMinimum()`，你只需像使用函数名一样使用指针名。示例如下：

```
long data[] {23, 34, 22, 56, 87, 12, 57, 76};
std::println("Value of minimum is {}", fun_ptr(data, std::size(data)));
```

这将输出 `data` 数组中的最小值。与指向变量的指针一样，在使用函数指针调用函数之前，应确保它确实包含了某个函数的地址。如果没有初始化，几乎可以保证程序会灾难性地崩溃。

为了让你对这些新奇的函数指针及其实际表现有所了解，让我们在一个可运行的程序中尝试一下：

```
// Ex19_01.cpp - 练习指向函数的指针
import std;
long sum(long a, long b);           // 函数原型
long product(long a, long b);       // 函数原型
int main()
{
long(*fun_ptr)(long, long) {};    // 指向函数的指针
fun_ptr = product;
std::println("3 * 5 = {}", fun_ptr(3, 5));  // 通过 fun_ptr 调用 product()
fun_ptr = sum;       // 重新赋值指针，并通过 fun_ptr 两次调用 sum()
std::println("3 * (4+5) + 6 = {}", fun_ptr(product(3, fun_ptr(4, 5)), 6));
}
// 将两个值相乘的函数
long product(long a, long b) { return a * b; }
// 将两个值相加的函数
long sum(long a, long b) { return a + b; }
```

该示例产生以下输出：

```
3 * 5 = 15
3 * (4+5) + 6 = 33
```

这算不上一个有用的程序，但它确实展示了如何定义函数指针、为其赋值以及使用它来调用函数。在通常的前置声明之后，你定义并初始化了 `fun_ptr` 作为一个函数指针，它可以指向 `sum()` 或 `product()` 这两个函数中的任意一个。

`fun_ptr` 被初始化为 `nullptr`，因此在使用它之前，函数 `product()` 的地址被存储在 `fun_ptr` 中。然后，在输出语句中通过指针 `fun_ptr` 间接调用了 `product()` 函数。指针名的使用方式与函数名完全相同，后面跟着括号内的函数参数，就像使用原始函数名时一样。如果像这样定义和初始化指针，将会省去很多麻烦：

```
auto* fun_ptr{ product };
```

为了展示其灵活性，指针被改为指向 `sum()`。然后，它在一个极其复杂的表达式中再次被用于执行一些简单的算术运算。这表明你可以像使用指针所指向的函数一样使用该函数指针。图 19-1 说明了这一过程。

![](img/326945_7_En_19_Fig1_HTML.png)

一个伪代码展示了该指针被用作指向求和函数的指针来执行简单算术运算。函数 fun underscore p t r 作为一个指针，可以指向 product 函数或 sum 函数。使用该函数，它返回 33，即 3 乘以 4 和 5 的和，再加上 6 的结果。

图 19-1

使用函数指针执行表达式



### 高阶函数的回调函数

*函数指针*是一种完全合理的类型，这意味着函数也可以拥有这种类型的参数。当函数被调用时，它可以通过函数指针参数来调用实参所指向的函数。对于“指向函数的指针”类型的参数，你可以直接指定一个函数名作为实参。作为参数传递给另一个函数的函数被称为*回调函数*；而接受另一个函数作为参数的函数则被称为*高阶函数*。请看以下示例：

```
// Optimum.cppm - 用于确定给定向量中最优元素的函数模板
export module optimum;
import std;
export template 
const T* findOptimum(const std::vector& values, bool (*compare)(const T&, const T&))
{
if (values.empty()) return nullptr;
const T* optimum{ &values[0] };
for (std::size_t i {1}; i < values.size(); ++i)
{
if (compare(values[i], *optimum))
optimum = &values[i];
}
return optimum;
}
```

这个高阶函数模板泛化了我们之前提到的 `findMaximum()` 和 `findMinimum()` 函数。你传递给 `compare` 参数的函数指针决定了计算的是哪种“最优”。参数的类型强制要求你传递一个指向函数的指针，该函数接受两个 `T` 值作为输入并返回一个布尔值。这个被指向的函数预期会比较两个 `T` 值，并判断第一个值是否在某种程度上“优于”第二个值。高阶函数 `findOptimum()` 随后通过其 `compare` 参数反复调用给定的比较函数，并利用结果来确定其向量参数中所有 `T` 值中哪个是最佳或最优的。

关键在于，作为 `findOptimum()` 的调用者，你决定了某个 `T` 值比另一个更好或更优的含义。如果你想要最小元素，就传递一个等价于小于运算符的比较函数；如果你想要最大元素，就传递一个等价于大于运算符的比较函数；以此类推。让我们看看实际效果：

```
// Ex19_02.cpp - 使用函数指针作为回调函数
import std;
import optimum;
// 比较函数原型：
bool less(const int&, const int&);
template  bool greater(const T&, const T&);
bool longer(const std::string&, const std::string&);
int main()
{
std::vector numbers{ 91, 18, 92, 22, 13, 43 };
std::println("最小元素: {}", *findOptimum(numbers, less));
std::println("最大元素: {}", *findOptimum(numbers, greater));
std::vector names{ "Moe", "Larry", "Shemp", "Curly", "Joe", "Curly Joe" };
std::println("按字母顺序最后的姓名: {}", *findOptimum(names, greater));
std::println("最长的姓名: {}",        *findOptimum(names, longer));
}
bool less(const int& one, const int& other) { return one 
bool greater(const T& one, const T& other) { return one > other; }
bool longer(const std::string& one, const std::string& other)
{
return one.length() > other.length();
}
```

该程序输出以下结果：

```
最小元素: 13
最大元素: 92
按字母顺序最后的姓名: Shemp
最长的姓名: Curly Joe
```

前两次对 `findOptimum()` 的调用表明，该函数确实可以用于查找给定向量中的最小值和最大值。顺便提一下，我们展示了函数指针也可以指向函数模板的实例化，例如 `greater<>()`。你只需在 `<` 和 `>` 之间指定所有模板参数来显式实例化该模板即可。

示例的后半部分可能更有趣。如你所知，`std::string` 的默认比较运算符是按字母顺序比较字符串的。就像在电话簿中一样，Shemp 因此总是排在最后。但有时你希望以不同的方式比较字符串。向 `findOptimum()` 这样的函数添加回调参数便实现了这一点。我们在 `Ex19_02` 中通过向 `findOptimum()` 传递指向 `longer()` 的指针来查找最长的字符串，从而展示了这一能力。

这个示例展示了高阶函数和回调函数在你与代码重复的无尽斗争中的巨大价值。如果没有一等函数，你为了运行 `Ex19_02` 就必须编写至少三个不同的 `findOptimum()` 函数：`findMinimum()`、`findMaximum()` 和 `findLongest()`。这三个函数都会包含相同的循环，用于从给定向量中提取相应的最优值。虽然对于初学者来说，至少编写几次这样的循环可能是不错的练习，但这很快就会变得乏味，并且在专业软件开发中肯定没有立足之地。幸运的是，标准库提供了大量类似于 `findOptimum()` 的通用算法供你复用，所有这些算法都接受类似的回调函数，使你能够根据需求进行调整。我们将在下一章更详细地讨论这一点。

注意

一等回调函数的用途远不止作为高阶函数的参数。在日常的面向对象编程中，回调函数也被积极用于其他方面。对象经常将回调函数存储在其成员变量中。回调函数可以服务于多种目的。回调可以构成逻辑中用户可配置的步骤，或者向其他对象发出某个事件已发生的信号。各种形式的回调函数促进了多种标准面向对象惯用法的实现，其中最著名的是经典观察者模式的变体。不过，讨论面向对象设计超出了本书的范围；有其他专门介绍这一主题的优秀书籍。你可以在本章末尾的练习中找到关于回调成员变量的基本示例。



### 函数指针的类型别名

我们相信你一定会同意，定义函数指针变量的语法相当繁琐。这种语法用得越少越好。`auto` 关键字可以提供帮助，但有时你确实需要显式指定函数指针的类型；例如，当函数指针用作函数参数或对象的成员变量时。然而，由于“指向函数的指针”与其他类型一样，都是一种类型，因此你可以使用 `using` 关键字为这类类型定义别名（参见第 3 章）。

举个例子，我们不妨考虑 `Ex19_02` 中 `findOptimum()` 函数模板里回调参数的定义：

```
bool (*compare)(const T&, const T&)
```

不幸的是，这个类型包含一个模板类型参数 `T`，这使事情变得稍微复杂了一些。我们先简化一下，从这个类型模板的一个具体实例开始：

```
bool (*string_compare)(const std::string&, const std::string&)
```

要获得这个变量的类型，只需复制整个变量定义并去掉变量名 `string_compare`：

```
bool (*)(const std::string&, const std::string&)
```

这个类型相当冗长，因此非常值得为其创建一个别名。使用基于 `using` 关键字的现代语法，为这个类型定义别名非常简单直接：

```
using StringComparison = bool (*)(const std::string&, const std::string&);
```

这个类似赋值的声明中，右侧直接匹配类型名称；左侧则是你选择的名称。有了这个类型别名，声明像 `string_compare` 这样的参数立刻变得不那么繁琐，可读性也大大提高：

```
StringComparison string_compare
```

`using` 语法用于类型别名的一个好处是，它可以优雅地扩展到模板化类型。要为 `Ex19_02` 中 `compare` 回调参数的类型定义别名，你只需以最自然的方式泛化 `StringComparison` 的定义；像往常一样，只需在其前面加上 `template` 关键字，后跟尖括号内的模板参数列表：

```
template 
using Comparison = bool (*)(const T&, const T&);
```

这定义了一个*别名模板*，它是一个生成类型别名的模板。在 `optimum` 模块中，你可以使用这个模板来简化 `findOptimum()` 的签名：

```
export template 
using Comparison = bool (*)(const T&, const T&);
export template 
const T* findOptimum(const std::vector& values, Comparison compare);
```

当然，你也不能忘记从模块中 `export` 这个别名模板。

一旦导入，你还可以使用这个别名模板来定义一个具有具体类型的变量：

```
Comparison string_compare{ longer };
```

注意

作为历史参考，以下是使用旧的 `typedef` 语法定义 `StringComparison` 的方式（另请参见第 3 章）：

```
typedef bool (*StringComparison)(const std::string&, const std::string&);
```

由于别名名称不必要地出现在中间，这种语法再次比使用 `using` 关键字的语法复杂得多。此外，使用 `typedef` 甚至无法定义别名模板。因此，我们在第 3 章得出的结论依然成立，并且比以往任何时候都更加强烈：要定义类型别名，你应该始终使用 `using`；在现代 C++ 中，`typedef` 没有立足之地。

## 函数对象

就像指向数据值的指针一样，指向函数的指针是 C++ 从 C 语言继承而来的低级语言构造。同样，函数指针也有其局限性，而面向对象的方法可以克服这些局限性。在第 6 章中，你了解到智能指针是面向对象对本质上不安全的原始指针的回应。在本节中，我们将介绍一种类似的技术，其中使用对象作为普通 C 风格函数指针的更强大替代方案。这些对象被称为*函数对象*或*仿函数*（这两个术语同义）。与函数指针一样，函数对象的行为完全像一个函数；但与原始函数指针不同，它是一个完整的类类型对象——拥有自己的成员变量，甚至可能还有各种其他成员函数。我们将向你展示，函数对象因此比普通的 C 风格函数指针更强大、更具表现力。



### 基本函数对象

*函数对象*（*function object*）或*仿函数*（*functor*）是一种可以像函数一样被调用的对象。构造函数对象的关键在于重载函数调用运算符，这一点在第 13 章中已简要介绍过。为了说明如何实现，我们将定义一个封装了以下简单函数的函数对象类：

```
bool less(int one, int other) { return one < other; }
```

快速回顾一下你在第 13 章中学到的内容，下面展示了如何定义一个带有重载函数调用运算符的类：

```
// Less.cppm - 一个基本的仿函数对象类
export module less;
export class Less
{
public:
bool operator()(int a, int b) const { return a < b; }
};
```

这个基本的仿函数类只有一个成员：函数调用运算符。这里需要记住的主要一点是，函数调用运算符用 `operator()` 表示，其实际参数列表仅在初始的一对空括号*之后*指定。除此之外，它与其他运算符函数并无区别。

有了这个类定义，你就可以创建第一个函数对象，并像调用实际函数一样调用它：

```
Less less;                  // 创建一个"小于"仿函数...
bool is_less{ less(5, 6) }; // ...并"调用"它
std::println(is_less ? "5 is less than 6" : "Huh?");
```

当然，被“调用”的并非对象本身，而是它的函数调用运算符函数。如果你喜欢自虐和代码混淆，也可以写成 `less.operator()(5,6)`。

提示

由于 `Less` 的函数调用运算符显然不需要 `this` 指针，C++23 允许将其定义为 `static` 成员函数（如第 13 章所述）。此时 `less.operator()(5,6)` 等价于 `Less::operator()(5,6)`。因此，`static` 运算符有助于优化，消除仿函数的 `this` 指针，尤其是在仿函数体无法内联的情况下（例如，因为它未从模块接口导出）。它们还支持诸如 `&Less::operator()` 这样的表达式，使你能够轻松地在需要函数指针的上下文中使用该运算符。我们建议将所有不使用 `this` 指针的函数调用运算符定义为 `static` 成员。

诚然，创建一个仿函数仅仅为了立即调用它，这并没有什么实际用处。但当你将仿函数用作回调函数时，情况就变得有趣多了。为了演示这一点，你首先需要泛化 `Ex19_02` 中的 `findOptimum()` 模板，因为目前它只接受函数指针作为其回调参数。当然，专门为 `Less` 类型创建一个额外的重载，首先就违背了拥有带回调的高阶函数的初衷。而且，也不存在一个能涵盖所有函数对象类类型的单一类型。因此，泛化像 `findOptimum()` 这样的函数最常用的方法是声明第二个模板类型参数，并将其用作 `compare` 参数的类型：

```
// Optimum.cppm - 用于在给定向量中确定最优元素的函数模板
export module optimum;
import std;
export template 
const T* findOptimum(const std::vector& values, Comparison compare)
{
if (values.empty()) return nullptr;
const T* optimum{ &values[0] };
for (std::size_t i {1}; i < values.size(); ++i)
{
if (compare(values[i], *optimum))
optimum = &values[i];
}
return optimum;
}
```

由于 `Comparison` 是一个模板类型参数，现在你可以使用任意类型的 `compare` 参数来调用 `findOptimum()`。当然，只有当 `compare` 参数是一个可接受两个 `T&` 参数进行调用的类函数值时，模板的实例化才能编译通过。目前你已经知道有两类参数可能符合要求：

*   类型为 `bool (*)(const T&, const T&)`（或类似类型，例如 `bool (*)(T, T)`）的函数指针。因此，如果你将这个新的 `findOptimum<>()` 定义插入到 `Ex19_02` 中，该示例仍会像之前一样正常工作。

*   像 `Less` 这样具有相应函数调用运算符类型的函数对象。

以下示例演示了这两种选项：

```
// Ex19_03.cpp - 练习使用仿函数作为回调函数
import std;
import optimum;
import less;
template 
bool greater(const T& one, const T& other) { return one > other; }
int main()
{
Less less;     // 创建一个"小于"仿函数
std::vector numbers{ 91, 18, 92, 22, 13, 43 };
std::println("最小元素: {}", *findOptimum(numbers, less));
std::println("最大元素: {}", *findOptimum(numbers, greater));
}
```



### 标准函数对象

你可以通过向标准库的许多模板提供一等函数来自定义它们，就像你在示例 `Ex19_02` 和 `Ex19_03` 中对 `findOptimum<>()` 所做的那样。对于常规函数，你大多可以使用普通的函数指针，但对于内置运算符，这并不可行。你无法创建指向内置运算符的指针。当然，快速定义一个模拟运算符行为的函数（如 `Ex19_02` 中）或仿函数类（`Ex19_03` 中的 `Less`）很容易，但每次都针对每个运算符这样做很快就会变得繁琐。

当然，标准库的设计者们也注意到了这一点。因此，标准库的 `<functional>` 模块定义了一系列函数对象类模板，每个模板对应一个你可能想传递给其他模板的内置运算符。例如，类模板 `std::``less<>` 本质上与 `Ex19_03` 中的 `Less` 模板类似。因此，你可以将 `Ex19_03` 中 `less` 变量的定义替换为：

```
std::less less;   // 创建一个“小于”仿函数
```

提示

从 C++14 开始，使用 `<functional>` 模块的函数对象类型的推荐方式是省略类型参数，如下所示：

```
std::less less;      // 创建一个“小于”仿函数
```

类型为 `std::less<>`（或等价的 `std::less<void>`）的仿函数通常比类型为 `std::less<T>`（其中 `T` 不为 `void`）的仿函数生成更高效的代码。原因在于，与 `std::less<T>` 不同，`std::less<>` 定义了一个函数调用运算符*成员函数模板*，能够为任意一对参数类型实例化专门的运算符。这在参数类型不同的*异质*比较中尤为重要。`std::less<>` 的运算符模板的专门实例化可以避免对其输入参数进行潜在的高成本隐式转换（例如，在使用 `std::less<std::string>` 仿函数进行比较时，将字符串字面量转换为 `std::string`）。简而言之，如果你总是简单地省略类型参数，就能保证编译器在所有情况下都能生成最优代码。此外，这还能节省你的输入量，所以这显然是一个双赢的选择！

表 19-1 列出了完整的模板集合。一如既往，所有这些类型都定义在 `std` 命名空间中。

表 19-1

`<functional>` 模块提供的函数对象类模板

| 比较操作 | `less<>`, `greater<>`, `less_equal<>`, `greater_equal<>`, `equal_to<>`, `not_equal_to<>`, `compare_three_way<>` |
| 算术运算 | `plus<>`, `minus``<>`, `multiplies<>`, `divides<>`, `modulus``<>`, `negate<>` |
| 逻辑运算 | `logical_and<>`, `logical_or<>`, `logical_not<>` |
| 位运算 | `bit_and<>`, `bit_or<>`, `bit_xor<>`, `bit_not<>` |

我们可以使用 `std::greater<>` 来替换 `Ex19_03` 中的 `greater<>` 函数模板。这难道不很棒吗？

```
std::vector numbers{ 91, 18, 92, 22, 13, 43 };
std::println("Minimum element: {}", *findOptimum(numbers, std::less{}));
std::println("Maximum element: {}", *findOptimum(numbers, std::greater{}));
```

这次，我们直接在函数调用表达式内部将 `std::less<>` 和 `greater<>` 函数对象创建为临时对象，而不是先将它们存储在一个命名变量中。你可以在 `Ex19_03A` 中找到该程序的这个变体。

### 参数化函数对象

也许你已经注意到，实际上，到目前为止你看到的所有函数对象都没有比普通函数指针更强大。如果定义一个普通函数要简单得多，为什么还要费尽周折去定义一个带有函数调用运算符的类呢？当然，函数对象肯定不止于此吧？

确实不止于此。一旦你开始添加更多成员——无论是变量还是函数——函数对象才真正变得有趣。继续以同样的 `findOptimum()` 示例为基础，假设你想要搜索的不是最小或最大的数字，而是最接近某个用户提供值的数字。使用函数和函数指针，你无法干净利落地实现这一点。想想看，回调的函数体如何才能访问用户输入的值？如果你只有一个指针，就没有干净的方法将这个值传递给函数。然而，如果你使用一个类似函数的对象，你可以通过将任何你想要的信息存储在对象的成员变量中来传递它。最简单的方法是我们直接向你展示如何做到这一点：

```
// Nearer.cppm
// 一个函数对象类，根据两个值与构造时提供给仿函数的第三个值的接近程度进行比较。
export module nearer;
import std;   // 用于 std::abs()
export class Nearer
{
public:
explicit Nearer(int value) : m_value(value) {}
bool operator()(int x, int y) const
{
return std::abs(x - m_value) < std::abs(y - m_value);
}
private:
int m_value;
};
```

每个 `Nearer` 类型的函数对象都有一个成员变量 `m_value`，用于存储要比较的值。这个值通过其构造函数传入，因此它可以很容易地是用户之前输入的数字。当然，对象的函数调用运算符也可以访问这个数字，而这正是使用函数指针作为回调时无法实现的部分。请注意，这也是你遇到的第一个不能是 `static` 的函数调用运算符。

以下程序演示了如何使用 `Nearer` 仿函数类：

```
// Ex19_04.cpp - 使用带有成员变量的函数对象
import std;
import optimum;
import nearer;
int main()
{
std::vector numbers{ 91, 18, 92, 22, 13, 43 };
int number_to_search_for {};
std::print("Please enter a number: ");
std::cin >> number_to_search_for;
std::println("The number nearest to {} is {}",
number_to_search_for, *findOptimum(numbers, Nearer{ number_to_search_for }));
}
```

一次可能的会话可能如下所示：

```
Please enter a number: 50
The number nearest to 50 is 43
```

注意

在第 13 章中，我们解释了一个比 `Ex19_04` 的 `Nearer` 类更进一步的实际函数对象示例：`<random>` 模块的伪随机数生成器。这些对象不仅仅存储一些（不可变的）成员变量，它们甚至在每次调用其函数调用运算符时改变这些变量，以便每次都能返回一个不同的（看似随机的）数字。这正好说明了函数对象可以比函数指针强大得多。



## Lambda 表达式

`Ex19_04` 清晰地展示了几个要点。首先，它展示了将函数对象作为回调传递的潜力。鉴于函数对象可以拥有任意数量的成员，它们显然比普通的函数指针强大得多。但这并不是我们能从 `Ex19_04` 中学到的全部。实际上，如果 `Ex19_04` 还明确揭示了什么，那就是为函数对象定义一个类需要编写相当多的代码。即使是一个像 `Nearer` 这样只有一个成员变量的简单回调类，也很快需要大约十行代码。

这就是 *lambda 表达式* 的用武之地。它们提供了一种便捷、紧凑的语法，可以快速定义回调函数或仿函数。不仅语法紧凑，lambda 表达式还允许你在想要使用回调的地方直接定义其逻辑。这通常比必须在某个类定义的函数调用运算符中定义此逻辑要好得多。因此，lambda 表达式通常能产生特别富有表现力且依然非常易读的代码。

*lambda 表达式* 与函数定义有很多共同之处。在其最基本的形式中，lambda 表达式提供了一种定义无名函数（即 *匿名函数*）的方式。但 lambda 表达式的功能远不止于此。通常，lambda 表达式实际上定义了一个完整的函数对象，它可以携带任意数量的成员变量。其美妙之处在于，不再需要显式定义此对象的类型；编译器会自动为你生成此类型。

实际上，你会发现 lambda 表达式与常规函数的不同之处在于，它可以访问定义它的封闭作用域中存在的变量。例如，回想一下 `Ex19_04`，那里的 lambda 表达式将能够访问 `number_to_search_for`，即用户输入的数字。不过，在我们研究 lambda 表达式如何访问局部变量之前，让我们先退一步，开始解释如何使用 lambda 表达式定义一个基本的 *未命名* 或 *匿名函数*。

### 定义 Lambda 表达式

考虑以下基本的 lambda 表达式：

```
[] (int x, int y) { return x < y; }
```

如你所见，lambda 表达式的定义看起来确实非常像函数的定义。主要区别在于 lambda 表达式以方括号开头，而不是返回类型和函数名。开头的方括号被称为 *lambda 引入器*。它们标志着 lambda 表达式的开始。lambda 引入器的作用不止于此——括号并不总是空的——但我们稍后会更深入地解释这一点。lambda 引入器后面跟着圆括号括起来的 *lambda 参数列表*。这个列表与常规函数参数列表完全相同（自 C++14 起，甚至允许使用默认参数值）。在这个例子中，有两个 `int` 参数：`x` 和 `y`。

提示

对于没有参数的 lambda 函数，你可以省略空的参数列表 `()`。也就是说，形式为 `[]() {...}` 的 lambda 表达式可以进一步简写为 `[] {...}`。但是，空的 lambda 初始化器 `[]` 不能省略。lambda 初始化器始终是必需的，用于标识 lambda 表达式的开始。

lambda 表达式的大括号内的主体跟在参数列表之后，再次与普通函数一样。这个 lambda 的主体只包含一条语句，一个 `return` 语句，它也计算返回的值。通常，lambda 的主体可以包含任意数量的语句。返回类型默认为返回值的类型。如果没有返回任何内容，则返回类型为 `void`。

至少对 lambda 表达式如何被编译有一个基本概念是很有教育意义的。这将有助于你以后理解更高级的 lambda 表达式行为。每当编译器遇到一个 lambda 表达式时，它会在内部生成一个新的类类型。在我们的例子中，生成的类将类似于你在 `Ex19_03` 中定义的 `Less` 类。稍微简化一下，这样的类可能看起来像这样：

```
class __Lambda8C1
{
public:
auto operator()(int x, int y) const { return x < y; }
};
```

第一个值得注意的区别是，隐式类定义将有一个唯一的、编译器生成的名称。我们在这里选择了 `__Lambda8C1`，但你的编译器可以使用它想要的任何名称。无法预知这个名称会是什么（至少在编译时不能），也无法保证下次编译同一个程序时它还会是同一个名称。这在一定程度上限制了这些函数对象的使用方式，但影响不大——正如我们将在接下来的一个小节中向你展示的那样。

另一个首先值得注意的点是，至少默认情况下，lambda 表达式会产生一个返回类型等于 `auto` 的函数调用 `operator()`。你第一次遇到使用 `auto` 作为返回类型是在第 8 章。当时，我们向你解释过，编译器会尝试从函数体中的 `return` 语句推断出实际的返回类型。但存在一些限制：`auto` 返回类型推导要求函数的所有 `return` 语句都返回相同类型的值。编译器永远不会应用任何隐式转换——任何转换都需要你显式添加。因此，同样的限制也适用于 lambda 表达式的主体。

你可以选择显式指定 lambda 函数的返回类型。你可以这样做，以便让编译器为 `return` 语句生成隐式转换，或者仅仅是为了让代码更具自文档性。虽然在这里显然不是必需的，但你可以像这样为之前的 lambda 提供返回类型：

```
[] (int x, int y) -> bool { return x < y; }
```

返回类型在参数列表之后的 `->` 运算符之后指定，这里类型是 `bool`。

注意

如果 lambda 表达式有一个空的 lambda 初始化器 `[]`，你可以通过在函数参数列表后添加 `static` 关键字来使隐含的函数调用运算符成为静态的，如下所示（如果存在尾随返回类型，`static` 说明符位于其之前）：

```
[] (int x, int y) static { return x < y; }
```

与往常一样，这样做原则上可能会带来更优的性能。但由于 lambda 表达式通常是内联的（此时任何有自尊的编译器都会意识到 `this` 指针是多余的），因此为 lambda 表达式添加 `static` 可能不太会产生显著差异。

### 命名 Lambda 闭包

如你所知，lambda 表达式求值后得到一个函数对象。这个函数对象正式名称为 *lambda 闭包*，尽管许多人非正式地称其为 *lambda 函数* 或 *lambda*。你无法预先知道 lambda 闭包的类型是什么；只有编译器知道。因此，将 lambda 对象存储在变量中的唯一方法是让编译器为你推导出类型：

```
auto less{ [] (int x, int y) { return x < y; } };
```

`auto` 关键字告诉编译器根据赋值右侧的内容（本例中是一个 lambda 表达式）来确定变量 `less` 应该具有的类型。假设编译器为此 lambda 表达式生成了一个名为 `__Lambda8C1` 的类型（如前所示），那么这个语句实际上会被编译为如下形式：

```
__Lambda8C1 less;
```



### 将 Lambda 表达式传递给函数模板

你可以像使用 `Ex19_03` 中对应的函数对象一样使用 `less`：

```
auto less{ [] (int x, int y) { return x < y; } };
std::println("最小元素: {}", *findOptimum(numbers, less));
```

之所以能这样，是因为 `Ex19_03` 中 `findOptimum()` 模板的回调参数是用模板类型参数声明的，编译器可以用它为 lambda 闭包生成的类型选择任意名称进行替换：

```
template 
const T* findOptimum(const std::vector& values, Comparison compare);
```

不过，比起先将 lambda 闭包存储到命名变量中，更常见的做法是直接将 lambda 表达式作为回调参数使用，如下所示：

```
std::println("最小元素: {}",
*findOptimum(numbers, [] (int x, int y) { return x < y; })
);
```

`Ex19_05` 是 `Ex19_02` 和 `Ex19_03` 的另一个变体，只是这次它使用 lambda 表达式来定义所有回调函数：

```
// Ex19_05.cpp – 使用 lambda 表达式作为回调函数
import std;
import optimum;
int main()
{
std::vector numbers{ 91, 18, 92, 22, 13, 43 };
std::println("最小元素: {}",
*findOptimum(numbers, [](int x, int y) { return x  y; }));
// 为字符串定义两个匿名比较函数：
auto alpha{ [](std::string_view x, std::string_view y) { return x > y; } };
auto longer{
[](std::string_view x, std::string_view y) { return x.length() > y.length(); } };
std::vector names{ "Moe", "Larry", "Shemp", "Curly", "Joe", "Curly Joe" };
std::println("按字母顺序排在最后的姓名: {}", *findOptimum(names, alpha));
std::println("最长的姓名: {}", *findOptimum(names, longer));
}
```

结果将与之前相同。显然，如果你只需要按字符串长度排序一次，使用 lambda 表达式比定义单独的 `longer()` 函数更方便，也比定义 `Longer` 函数对象类有趣得多。

提示

使用标准函数对象类型通常比 lambda 表达式更简洁、可读性更强。例如，你可以轻松地将 `Ex19_05.cpp` 中的第一个 lambda 表达式替换为 `std::less<>` 和 `std::greater<>`，如下所示（另请参阅 `Ex19_05A`）：

```
std::println("最小元素: {}", *findOptimum(numbers, std::less{}));
std::println("最大元素: {}", *findOptimum(numbers, std::greater{}));
```

### 泛型 Lambda

*泛型 lambda* 是指至少使用一个占位符类型（例如 `auto`、`auto&` 或 `const auto&`）作为参数类型的 lambda 表达式。这样做实际上是将生成的类中的函数调用运算符变成了一个*模板*。就像你为此成员函数使用了简写函数模板语法（参见第 10 章）一样。例如，在 `Ex19_05` 中，你可以将 `alpha` 和 `longer` 变量的定义替换为以下内容（这里最好不要使用普通的 `auto` 作为占位符，因为在排序过程中字符串会被不必要地复制）：

```
auto alpha{ [](const auto& x, const auto& y) { return x > y; } };
auto longer{ [](const auto& x, const auto& y) { return x.length() > y.length(); } };
```

这会生成两个未命名的函数对象类，每个类都有一个成员函数模板，用于实例化函数调用运算符。在 `findOptimum()` 内部，这些运算符模板会以 `const string&` 作为两个参数类型进行实例化。你可以通过向 `Ex19_05` 添加以下行来进一步强调这些 lambda 实际上是泛型的（参见 `Ex19_05B`）：

```
// 泛型 alpha 函数对象适用于任何支持 > 比较的类型：
std::println("{} {} {}", alpha(1, 2), alpha(3.0, 4.0), alpha(5, 6.0));
```

这将再次实例化泛型 `alpha` 闭包的函数调用运算符模板三次：一次比较两个 `int`，一次比较两个 `double`，一次比较一个 `int` 和一个 `double`。

注意

因此，我们的泛型 lambda 函数对象 `alpha` 与类型为 `std::greater<>`（使用空模板参数列表实例化）的函数对象非常相似，尽管后者在某些边缘情况下仍然稍微更有效。

从 C++20 开始，你也可以使用非简写语法来定义泛型 lambda。也就是说，你可以在函数参数列表之前显式列出并命名模板参数。示例如下：

```
auto alpha = [](const T& x, const T& y) { return x > y; };
```

使用这个新定义，表达式 `alpha(5, 6.0)` 的编译将会失败，因为编译器无法明确推导出模板类型参数 `T` 的正确类型。

### 捕获子句

正如我们之前所说，lambda 引入符 `[]` 不一定是空的。它可以包含一个*捕获子句*，该子句指定如何从 lambda 体内访问封闭作用域中的变量。方括号之间没有任何内容的 lambda 表达式的主体只能使用参数和 lambda 内部局部定义的变量。没有捕获子句的 lambda 被称为*无状态 lambda 表达式*，因为它无法访问其封闭作用域中的任何内容。

如果单独使用，*捕获默认值*子句适用于定义 lambda 的封闭作用域中的所有变量。有两种捕获默认值：`=` 和 `&`。我们接下来将依次讨论它们。捕获子句只能包含一个捕获默认值，绝不能同时包含两个。



#### 按值捕获

如果在方括号之间放置 `=`，lambda 表达式体就可以按值访问封闭作用域中的所有自动变量。也就是说，虽然所有变量的值在 lambda 表达式内部都是可用的，但原始变量中存储的值不能被修改。以下是一个基于 `Ex19_04` 的示例：

```
// Ex19_06.cpp
// 使用默认的按值捕获子句从 lambda 表达式体内访问局部变量
import std;
import optimum;
int main()
{
std::vector numbers{ 91, 18, 92, 22, 13, 43 };
int number_to_search_for {};
std::print("Please enter a number: ");
std::cin >> number_to_search_for;
auto nearer { = {
return std::abs(x - number_to_search_for) < std::abs(y - number_to_search_for);
}};
std::println("The number nearest to {} is {}",
number_to_search_for, *findOptimum(numbers, nearer));
}
```

`=` 捕获子句允许 lambda 定义处作用域内的所有变量从 lambda 表达式体内按值访问。在 `Ex19_06` 中，这意味着 lambda 体至少原则上可以访问 `main()` 的两个局部变量——`numbers` 和 `number_to_search_for`。不过，按值捕获局部变量的效果与按值传递参数有很大不同。为了正确理解捕获的工作原理，研究编译器可能为 `Ex19_06` 的 lambda 表达式生成的类会很有启发：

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

lambda 表达式本身随后被编译为：

```
__Lambda9d5 nearer{ number_to_search_for };
```

这个类与我们在 `Ex19_04` 中定义的 `Nearer` 类完全等价，这并不令人意外。具体来说，闭包对象为 lambda 函数体内使用的每个周围作用域的局部变量都有一个对应的成员。我们说这些变量被 lambda *捕获*了。至少在概念上，生成的类的成员变量与捕获的变量同名。这样，lambda 表达式体看起来可以访问周围作用域的变量，而实际上它访问的是存储在 lambda 闭包内部的相应成员变量。

注意

lambda 表达式体未使用的变量（例如 `Ex19_06` 中的 `numbers` 向量）永远不会被默认捕获子句（如 `=`）捕获。

`=` 子句导致所有变量按值捕获，这就是为什么 `number_to_search_for` 成员变量具有值类型（在本例中为 `int` 类型）。换句话说，这个 `number_to_search_for` 成员包含原始同名局部变量的一个*副本*。虽然这意味着原始 `number_to_search_for` 变量的值在函数执行期间在某种意义上可用，但你无法更新它的值。即使允许更新此成员，你也只能更新一个副本。为了避免任何混淆，编译器甚至默认安排你无法从 lambda 体内更新 `number_to_search_for`——甚至无法更新存储在闭包成员变量中的副本。它通过将函数调用运算符 `operator()` 声明为 `const` 来实现这一点。你从第 12 章会记得，不能从对象的 `const` 成员函数中修改该对象的任何成员变量。

提示

在极少数情况下，如果你确实想要修改按值捕获的变量，可以在 lambda 表达式定义的参数列表后立即添加关键字 `mutable`。这样做会使编译器在生成的类的函数调用运算符中省略 `const` 关键字。请记住，你仍然只能更新原始变量的*副本*。如果你想更新局部变量本身，应该按引用捕获它。接下来将解释按引用捕获变量。

#### 按引用捕获

如果在方括号之间放置 `&`，则封闭作用域中的所有变量都可以按引用访问，因此它们的值可以被 lambda 体中的代码更改。例如，要统计 `findOptimum()` 执行的比较次数，你可以使用以下 lambda 表达式：

```
unsigned count {};
auto counter{ & { ++count; return x < y; } };
findOptimum(numbers, counter);
```

外部作用域中的所有变量都按引用可用，因此 lambda 既可以访问也可以更改它们的值。例如，如果你将此代码片段插入 `Ex19_06`，则在调用 `findOptimum<>()` 后 `count` 的值将为 `5`。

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

请注意，这次捕获的变量 `count` 通过引用存储在闭包的成员变量中。此 `operator()` 中的 `++count` 增量可以编译，即使该成员函数是用 `const` 声明的。对引用的任何修改都不会改变函数对象本身。被修改的是 `count` 引用所引用的变量。因此，在这种情况下不需要 `mutable` 关键字。



#### 捕获特定变量

你可以在捕获子句中列出要访问的封闭作用域中的特定变量。对于每个变量，你可以选择是按值捕获还是按引用捕获。通过在变量名前加上 `&` 前缀，可以按引用捕获特定变量。你可以将之前的语句重写如下：

```
auto counter{ &count { ++count; return x < y; } };
```

这里，`count` 是封闭作用域中唯一可以从 lambda 表达式体内访问的变量。`&count` 规范使其可通过引用访问。如果没有 `&`，外部作用域中的 `count` 变量将按值访问且不可更新。换句话说，`Ex19_06` 中的 lambda 表达式也可以写成如下形式：

```
auto nearer { number_to_search_for {
return std::abs(x - number_to_search_for) < std::abs(y - number_to_search_for);
}};
```

注意

你不得在要按值捕获的变量名前加上 `=` 前缀。例如，捕获子句 `[=number_to_search_for]` 是无效的；唯一正确的语法是 `[number_to_search_for]`。

当你在捕获子句中放入多个变量时，需要用逗号分隔它们。你可以自由混合按值捕获的变量和按引用捕获的变量。你还可以在捕获子句中包含捕获默认值以及要捕获的特定变量名。例如，捕获子句 `[=, &counter]` 将允许通过引用访问 `counter`，并通过值访问封闭作用域中的任何其他变量。类似地，你可以编写一个像 `[&, number_to_search_for]` 这样的子句，它将按值捕获 `number_to_search_for`，并按引用捕获所有其他变量。如果存在，捕获默认值（`=` 或 `&`）必须是捕获列表中的第一项。

注意

如果使用捕获默认值，它应始终放在第一位。像 `[&counter, =]` 或 `[number_to_search_for, &]` 这样的捕获子句是不允许的。

注意

如果你使用 `=` 捕获默认值，则不再允许按值捕获任何特定变量；类似地，如果你使用 `&`，则不能再按引用捕获特定变量。因此，像 `[&, &counter]` 或 `[=, &counter, number_to_search_for]` 这样的捕获子句是不允许的。

#### 捕获 this 指针

在这个关于变量捕获的倒数第二个小节中，我们将讨论如何从类的成员函数内部使用 lambda 表达式。最后一次“残忍地”反复使用 `findOptimum<>()` 示例，假设你定义了这样一个类：

```
// Finder.cppm - 在成员函数中使用 lambda 表达式的小类
export module finder;
import std;
export class Finder
{
public:
double getNumberToSearchFor() const;
void setNumberToSearchFor(double n);
std::optional findNearest(const std::vector& values) const;
private:
double m_number_to_search_for {};
};
```

`Finder` 示例的完整功能实现可在 `Ex19_07` 中找到。getter 和 setter 没什么特别之处，但要定义 `findNearest()`，你当然希望重用之前的 `findOptimum<>()` 模板。一个合理的初步尝试可能如下所示：

```
std::optional Finder::findNearest(const std::vector& values) const
{
if (values.empty())
return std::nullopt;
else
return *findOptimum(values, m_number_to_search_for {
return std::abs(x - m_number_to_search_for) < std::abs(y - m_number_to_search_for);
});
}
```

但不幸的是，你的编译器对此不会太满意。问题在于，这次 `m_number_to_search_for` 是成员变量的名称，而不是局部变量的名称。成员变量不能被捕获，无论是按值还是按引用；只有局部变量和函数参数可以被捕获。为了让 lambda 表达式能够访问当前对象的成员，你应该在捕获子句中添加关键字 `this`，如下所示：

```
return *findOptimum(values, this {
return std::abs(x - m_number_to_search_for) < std::abs(y - m_number_to_search_for);
});
```

通过捕获 `this` 指针，你实际上赋予了 lambda 表达式访问外围成员函数所能访问的所有成员的权限。也就是说，即使 lambda 闭包将是 `Finder` 之外某个类的对象，其函数调用运算符仍然可以访问 `Finder` 的所有 `protected` 和 `private` 成员，包括通常对 `Finder` 来说是 `private` 的成员变量 `m_number_to_search_for`。当我们说*所有*成员时，我们确实是指所有成员。除了成员变量，lambda 表达式因此也可以访问所有成员函数——无论是 `public`、`protected` 还是 `private`。因此，编写示例 lambda 的另一种方式如下：

```
return *findOptimum(values, this {
return std::abs(x - getNumberToSearchFor()) < std::abs(y - getNumberToSearchFor());
});
```

注意

与在成员函数本身中完全一样，访问成员时无需添加 `this->`。编译器会为你处理。

与 `this` 指针一起，你仍然可以捕获其他变量。你可以将 `this` 与 `&` 或 `=` 捕获默认值和/或任何命名变量的捕获序列结合使用。此类捕获子句的示例包括 `[=, this]`、`[this, &counter]` 和 `[x, this, &counter]`。

注意

从技术上讲，`=` 捕获默认值仍然意味着捕获了 `this` 指针，但此行为在 C++20 中已被弃用，不应再依赖。也就是说，在旧代码中，你可能仍然会遇到这样的表达式：

```
return *findOptimum(values, = {  // 捕获 this（已弃用）
const double n = m_number_to_search_for;
return std::abs(x - n) < std::abs(y - n);
});
```

在 C++20 代码中，你应该始终显式捕获 `this` 指针，永远不要通过 `=` 隐式捕获（如果你不这样做，编译器很可能会发出警告）。



#### 捕获额外变量

到目前为止，我们捕获到 lambda 闭包中的所有变量，在 lambda 表达式周围的作用域中都以相同的名称存在。但你也可以在捕获子句中引入新变量，即周围作用域中不存在的变量。通常，其语法如下所示：

```
..., name = initializer, ... { ... };
```

这实际上会在隐式生成的闭包类中引入一个名为 `name` 的 `auto` 类型成员变量。`name` 的类型由求值 *initializer* 所得结果的类型推导而来，*initializer* 可以是任何表达式，并且可以引用周围作用域中可用的任何变量。

举个例子，在 `Ex19_07` 中，除了捕获 `this` 指针来访问 `m_number_to_search_for`，你还可以使用以下捕获子句：

```
return *findOptimum(values, n = m_number_to_search_for {
return std::abs(x - n) < std::abs(y - n);
});
```

这将 `m_number_to_search_for` 的值捕获到一个名为 `n` 的变量中，使得后者在 lambda 表达式的函数体内可用。

提示

若要将 *initializer* 的结果捕获到 `auto&` 类型的引用变量中，只需在其名称前添加 `&`。沿用同一个例子，如果 `m_number_to_search_for` 是一个较大的对象，你不想复制它，可以像这样捕获它的引用：`[&n = m_number_to_search_for]`。

提示

初始化 lambda 捕获的一个常见用途是在 lambda 闭包中捕获仅可移动的变量。假设 `uncopiable` 是一个 `std::unique_ptr<MyClass>` 类型的变量。那么你可以像下面这样将 `uncopiable` 移入 lambda 闭包：

`auto lambda = [moved = std::move(uncopiable)] { /* 可以使用 moved */ };`

实际上，你经常会看到如下用法：

`auto lambda = [uncopiable = std::move(uncopiable)] { /* 可以使用 uncopiable */ };`

也就是说，初始化捕获变量可以与周围作用域中的变量同名。

## std::function<> 模板

函数指针的类型与函数对象或 lambda 闭包的类型截然不同。前者是指针，后者是类。因此，乍一看，要编写能适用于任何可想象的回调（即函数指针、函数对象或 lambda 闭包）的代码，唯一的方法似乎是使用 `auto` 或模板类型参数。这正是我们在之前示例中为 `findOptimum<>()` 模板所做的。正如你将在下一章中看到的，标准库中也大量使用了相同的技术。

使用模板确实有其代价。你面临模板代码膨胀的风险，即编译器必须为所有不同类型的回调生成特化代码，即使出于性能原因并不需要这样做。它也有其局限性。如果你需要一个回调函数的 `vector<>`——一个可能混合填充了函数指针、函数对象和 lambda 闭包的 `vector<>`，该怎么办？

为了应对这类场景，`<functional>` 模块定义了 `std::function<>` 模板。使用 `std::function<>` 类型的对象，你可以存储、复制、移动和调用任何类函数实体——无论是函数指针、函数对象还是 lambda 闭包。以下示例精确地演示了这一点：

```
// Ex19_08.cpp
// 使用 std::function 模板
import std;
// 一个全局的 less() 函数
bool less(int x, int y) { return x < y; }

struct Greater {           // 一个函数对象
  bool operator()(int x, int y) { return x > y; }
};

int main()
{
  int a{ 18 };
  int b{ 8 };

  std::function<bool(int,int)> compare;
  compare = less;              // 将函数指针存储到 compare 中
  std::println("{} < {}: {}", a, b, compare(a, b));
  compare = Greater();         // 将函数对象存储到 compare 中
  std::println("{} > {}: {}", a, b, compare(a, b));
  int n{ 10 };                 // 将 lambda 闭包存储到 compare 中
  compare = n { return std::abs(x - n) < std::abs(y - n); };
  std::println("{} nearer to {} than {}: {}", a, n, b, compare(a, b));

  // 默认构造的 std::function<> 对象未绑定到任何实际函数
  std::function<void(int)> empty;
  if (empty)             // 或者等价地：'if (empty != nullptr)'
  {
    std::println("调用一个默认构造的 std::function？");
    empty(a);
  }
}
```

输出如下所示：

```
18 < 8: false
18 > 8: true
18 nearer to 10 than 8: false
```

在程序的第一部分，我们定义了一个 `std::function<>` 变量 `compare`，并依次为其赋值三种不同类型的一级函数：首先是一个函数指针；然后是一个函数对象；最后是一个 lambda 闭包。在每次赋值之间，这三个一级函数都会被调用。更准确地说，它们是通过 `compare` 变量的函数调用运算符间接调用的。换句话说，`std::function<>` 本身就是一个函数对象——一个可以封装任何其他类型一级函数的函数对象。

对于可以赋值给给定 `std::function<>` 的类函数实体，只有一个限制。它们必须具有匹配的返回类型和参数类型。这些类型要求是在 `std::function<>` 类型模板的尖括号之间指定的。例如，在 `Ex19_08` 中，`compare` 的类型是 `std::function<bool(int,int)>`。这表明 `compare` 只接受那些可以用两个 `int` 参数调用并且返回值可以转换为 `bool` 的一级函数。

提示

类型为 `std::function<bool(int,int)>` 的变量可以存储任何可以用两个 `int` 参数*调用*的一级函数。这意味着签名如 `(long, long)`、`(const int&, const int&)` 甚至 `(double, double)` 的函数也是可以接受的。类似地，返回类型不必完全*等于* `bool`。只要其值可以*转换*为布尔值即可。因此，返回 `int` 甚至 `double*` 或 `std::unique_ptr<std::string>` 的函数也同样适用。你可以通过修改 `Ex19_08.cpp` 中 `less()` 函数的签名和返回类型来尝试这一点。

`std::function<>` 类型模板实例化的一般形式如下：

```
std::function<返回类型(参数类型列表)>
```



`ReturnType` 并非可选，因此要表示不返回值的函数，应为 `ReturnType` 指定 `void`。类似地，对于无参数的函数，你仍需包含一个空的参数类型列表 `()`。任何 `ParamType` 以及 `ReturnType` 都允许使用引用类型和 `const` 限定符。总而言之，这是一种指定函数类型需求的自然方式。

默认构造的 `std::function<>` 对象尚不包含任何可调用的第一类函数。调用其函数调用运算符将导致抛出 `std::bad_function_call` 异常。在程序的最后五行中，我们向你展示了如何验证 `function<>` 是否可调用。如示例所示，有两种方式：`function<>` 可以隐式转换为布尔值（通过非显式转换运算符），或者可以与 `nullptr` 进行比较（尽管通常 `function<>` 不需要包含指针）。

`std::function<>` 模板构成了使用 `auto` 或模板类型参数的一种强大替代方案。这些其他方法的主要优势在于，`std::function<>` 允许你命名第一类函数变量的类型。能够命名此类型有助于在比高阶函数模板更广泛的使用场景中利用支持 lambda 的回调函数：例如，`std::function<>` 可用于函数参数和成员变量（无需借助模板），或将第一类函数存储到容器中。可能性是无限的。你将在后面的练习中找到此类用途的基本示例。

提示

存储在 `std::function<>` 内部的仿函数必须是可复制的，即使你从未复制过 `std::function<>` 对象。因此，C++23 引入了 `std::move_only_function<>`，这是一个不可复制、仅可移动的通用函数容器，类似于 `std::function<>`，可以持有仅可移动的仿函数。额外的好处是，你还可以通过向函数签名规范添加例如 `const` 或 `noexcept` 说明符来调整 `std::move_only_function<>` 的函数调用运算符签名。（`std::function<>` 的函数调用运算符始终是 `const`，尽管它会愉快地调用底层仿函数上的非 `const` 成员。）

提示

当要将无状态 lambda 闭包存储在 `std::function<>` 或 `std::move_only_function<>` 中时，你可能希望将其指定为 `static`（参见前文）。这为函数容器提供了更好的机会来优化存储和后续调用隐式函数调用运算符。

## 总结

本章介绍了各种形式和风格的第一类函数——从普通的 C 风格函数指针，到面向对象的仿函数，再到完整的闭包。我们展示了 lambda 表达式提供了一种特别通用且富有表现力的语法，不仅用于定义匿名函数，还用于创建能够从其周围环境捕获任意数量变量的 lambda 闭包。与函数对象一样，lambda 表达式比函数指针强大得多；但与函数对象不同的是，它们不需要你指定一个完整的类——编译器会为你处理这项繁琐的任务。当 lambda 表达式与例如 C++ 标准库的算法库结合使用时，它们才真正发挥出优势，因为许多高阶模板函数都有一个参数，你可以为其提供 lambda 表达式作为参数。我们将在下一章中再次讨论这一点。

本章涵盖的最重要要点如下：

*   函数指针存储函数的地址。函数指针可以存储任何具有指定返回类型、参数数量和参数类型的函数的地址。
*   你可以使用函数指针来调用其包含地址处的函数。你也可以将函数指针作为函数参数传递。
*   函数对象或仿函数是通过重载函数调用运算符而行为完全类似于函数的对象。
*   可以向函数对象添加任意数量的成员变量或函数，使其比普通函数指针通用得多。
*   函数对象功能强大，但确实需要相当多的编码来设置。这就是 lambda 表达式发挥作用的地方；它们减轻了为每个需要的函数对象定义类的需求。
*   lambda 表达式定义了一个匿名函数或一个函数对象。Lambda 表达式通常用于将函数作为参数传递给另一个函数。
*   lambda 表达式总是以一个 lambda 引入符开始，该引入符由一对可以为空的方括号组成。
*   lambda 引入符可以包含一个捕获子句，该子句指定可以从 lambda 表达式主体访问封闭作用域中的哪些变量。变量可以按值捕获或按引用捕获。
*   有两种默认捕获子句：`=` 指定封闭作用域中的所有变量都按值捕获，`&` 指定封闭作用域中的所有变量都按引用捕获。
*   捕获子句可以指定要按值或按引用捕获的特定变量。
*   按值捕获的变量将创建一个局部副本。默认情况下，该副本不可修改。在参数列表后添加 `mutable` 关键字允许修改按值捕获的变量的局部副本。
*   你可以使用尾置返回类型语法为 lambda 表达式指定返回类型。如果你不指定返回类型，编译器将从 lambda 主体中的第一个 `return` 语句推导出返回类型。
*   你可以使用在 `<functional>` 模块中定义的 `std::function<>` 模板类型来指定函数参数的类型，该参数将接受任何第一类函数作为参数，包括 lambda 表达式。实际上，它允许你为变量（无论是函数参数、成员变量还是自动变量）指定一个命名类型，该变量可以持有 lambda 闭包。这是一项否则很难实现的功能，因为只有编译器知道此类型的名称。

练习

以下练习让你能够尝试本章所学内容。如果遇到困难，请回顾本章寻求帮助。如果之后仍然卡住，你可以从 Apress 网站 ([`www.apress.com/book/download.html`](http://www.apress.com/book/download.html)) 下载解决方案，但这应该是最后的手段。



练习 19-1\. 定义并测试一个 lambda 表达式，该表达式返回 `vector<string>` 容器中以给定字母开头的元素数量。该 vector 始终相同，因此不应作为函数参数传递。对几个不同的字母调用该 lambda 函数。

练习 19-2\. 在本书中，你已经定义了多种排序函数，但它们总是按升序排序，并且总是根据 `<` 运算符的求值结果进行排序。显然，一个真正通用的排序函数将从比较回调中受益，这与你在本章中一直使用的 `findOptimum<>()` 模板完全类似。采用练习 10-6 的解决方案，并相应地泛化其 `sort<>()` 模板。使用它来对整数序列进行降序排序（即从大到小）；对字符序列按字母顺序排序，忽略大小写（即使 `'B' < 'a'`，`'a'` 也必须排在 `'B'` 之前）；以及对浮点值序列按升序排序，但忽略符号（因此 `5.5` 应排在 `-55.2` 之前，但不排在 `-3.14` 之前）。

练习 19-3\. 在本练习中，你将比较两种排序算法的性能。给定一个包含 *n* 个元素的序列，理论上快速排序平均应使用约 *n* log[2] *n* 次比较，而冒泡排序则使用 *n*² 次。让我们看看你是否能在实践中复现这些理论结果！首先重用上一个练习中的快速排序模板（或许将其重命名为 `quicksort()`？）。然后，你应该从 `Ex5_09` 中提取冒泡排序算法，并将其泛化以适用于任何元素类型和比较回调。接下来，定义一个整数比较函数对象，用于统计其被调用的次数（它可以按你喜欢的任何顺序排序）。使用它来统计两种算法对例如 500、1,000、2,000 和 4,000 个介于 1 到 100 之间的随机整数值序列进行排序所需的比较次数。这些数字是否至少大致符合理论预期？

练习 19-4\. 创建一个泛型函数，用于收集 `vector<T>` 中所有满足给定一元回调函数的元素。该回调函数接受一个 `T` 值，并返回一个布尔值，指示该元素是否应包含在函数的输出中。收集到的结果元素应放入另一个 vector 中并返回。使用这个高阶函数从一个整数序列中收集所有大于用户提供值的数字，从一个字符序列中收集所有大写字母，以及从一个字符串序列中收集所有回文。回文是指正读反读都一样的字符串（例如 `"racecar"`、`"noon"` 或 `"kayak"`）。

练习 19-5\. 如前所述，回调函数除了作为高阶函数的参数外，还有许多更有趣的用途。它们在更高级的面向对象设计中也经常被使用。虽然创建一个完整的、复杂的相互通信对象系统会让我们偏离主题太远，但一个关于其工作原理的基本示例应该能让你入门。首先从练习 18-1 中恢复 `Truckload` 类。创建一个封装单个 `Truckload` 对象的 `DeliveryTruck` 类。添加 `DeliveryTruck::deliverBox()` 方法，该方法不仅对其 `Truckload` 应用 `removeBox()`，还会通知任何感兴趣的方，指定的 `Box` 已被递送。当然，这是通过调用回调函数来实现的。实际上，要让一个 `DeliveryTruck` 可以拥有任意数量的回调函数，每当一个 `Box` 被递送时，所有这些回调函数都会被调用（新递送的 `Box` 随后将作为参数传递给这些回调）。例如，你可以将这些回调存储在一个 `std::vector<>` 成员中。新的回调通过 `DeliveryTruck::registerOnDelivered()` 成员添加。我们将选择适当的类型留给你，但我们确实期望所有已知的一级函数形式（即函数指针、函数对象和 lambda 闭包）都得到支持。在现实生活中，这样的回调可以被货运公司用来累积递送时间的统计数据、向客户发送电子邮件通知其 `Box` 已到达等。在你的案例中，一个较小的测试程序就足够了。它至少应注册以下回调函数：一个全局的 `logDelivery()` 函数，用于将已递送 `Box` 的信息打印到标准输出；以及一个 lambda 表达式，用于统计任何 `Box` 被递送的次数。

注意：你在本练习中要实现的是经常使用的观察者模式的一种变体。在这种经典面向对象设计模式的术语中，`DeliveryTruck` 被称为*可观察对象*，而通过回调被通知的实体被称为*观察者*。这种模式的优点在于，可观察对象不需要知道其观察者的具体类型，这意味着两者可以完全独立地开发和编译。

脚注 1

