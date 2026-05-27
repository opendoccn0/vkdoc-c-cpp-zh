# 52. 名称与命名空间

**摘要**

标准库中几乎每个名称都以 `std::` 开头，并且只允许标准库中的名称以 `std::` 开头。对于你自己的名称，你可以定义其他前缀，这是一个好主意，也是避免名称冲突的绝佳方式。库和大型程序尤其受益于恰当的分区和命名。然而，模板和名称之间存在一些复杂性，本次探索将有助于澄清这些问题。

标准库中几乎每个名称都以 `std::` 开头，并且只允许标准库中的名称以 `std::` 开头。对于你自己的名称，你可以定义其他前缀，这是一个好主意，也是避免名称冲突的绝佳方式。库和大型程序尤其受益于恰当的分区和命名。然而，模板和名称之间存在一些复杂性，本次探索将有助于澄清这些问题。

## 命名空间

名称 `std` 是命名空间的一个例子，命名空间是 C++ 中用于表示命名作用域的术语。命名空间是一种保持名称组织有序的方式。当你看到一个以 `std::` 开头的名称时，你就知道它属于标准库。优秀的第三方库也会使用命名空间。例如，开源 Boost 项目（`www.​boost.​org`）使用 `boost` 命名空间来确保诸如 `boost::container::vector` 这样的名称不会与标准库中类似的名称（如 `std::vector`）发生冲突。应用程序也可以利用命名空间。例如，不同的项目团队可以将各自的名称放置在不同的命名空间中，这样某个团队的成员就可以自由地命名函数和类，而无需与其他团队协调。例如，GUI 团队可能会使用 `gui` 命名空间，并定义一个 `gui::tree` 类，该类管理用户界面中的树形控件。数据库团队可能会使用 `db` 命名空间。因此，`db::tree` 可能代表一种用于在磁盘上存储数据库索引的树形数据结构。一个数据库调试工具可以同时使用这两个 tree 类，因为 `db::tree` 和 `gui::tree` 之间没有冲突。命名空间将名称分隔开来。

要创建一个命名空间并在其中声明名称，你必须定义该命名空间。命名空间定义以 `namespace` 关键字开头，后跟一个可选的标识符来命名该命名空间。接着，在花括号内放置声明。与类定义不同，命名空间定义在右花括号后不以分号结束。花括号内的所有声明都位于该命名空间的作用域内。你必须在任何函数之外定义命名空间。清单 52-1 定义了 `numeric` 命名空间，并在其中定义了 `rational` 类模板。

**清单 52-1. 在 `numeric` 命名空间中定义 `rational` 类模板**

```cpp
#ifndef RATIONAL_HPP_
#define RATIONAL_HPP_
namespace numeric
{
template<class T>
class rational
{
... 你知道这里该放什么...
};
template<class T>
bool operator==(rational<T> const& a, rational<T> const& b);
template<class T>
rational<T> operator+(rational<T> const& a, rational<T> const& b);
... 等等...
} // namespace numeric
#endif
```

命名空间定义可以是不连续的。这意味着你可以有多个独立的命名空间块，它们都贡献给同一个命名空间。因此，多个头文件可以各自定义同一个命名空间，并且每个定义都会向同一个公共命名空间添加名称。清单 52-2 展示了如何在同一个 `numeric` 命名空间中定义 `fixed` 类模板，即使是在不同的头文件（例如 `fixed.hpp`）中。

**清单 52-2. 在 `numeric` 命名空间中定义 `fixed` 类模板**

```cpp
#ifndef FIXED_HPP_
#define FIXED_HPP_
namespace numeric
{
template<class T, int N>
class fixed
{
... 从探索 51 复制而来...
};
template<class T, int N>
bool operator==(fixed<T,N> const& a, fixed<T,N> const& b);
template<class T, int N>
fixed<T,N> operator+(fixed<T,N> const& a, fixed<T,N> const& b);
// 等等...
} // namespace numeric
#endif
```

请注意，与类模板关联的自由函数和运算符是如何在同一个命名空间中定义的。我将在本探索的后面部分详细解释原因，但现在我想指出来，因为这非常重要。

当你在命名空间中声明但不定义某个实体（例如函数）时，你可以选择如何定义该实体，如下所述：

*   使用相同或另一个命名空间定义，并在该命名空间定义内定义该实体。
*   在命名空间外部定义该实体，并在实体名称前加上命名空间名称和作用域运算符（`::`）。

清单 52-3 展示了这两种定义风格。（声明在清单 52-1 和 52-2 中。）

**清单 52-3. 在命名空间中定义实体**

```cpp
namespace numeric
{
template<class T>
rational<T> operator+(rational<T> const& a, rational<T> const& b)
{
rational<T> result{a};
result += b;
return result;
}
}

template<class T, int N>
numeric::fixed<T, N> numeric::operator+(fixed<T, N> const& a, fixed<T, N> const& b)
{
fixed<T, N> result{a};
result += b;
return result;
}
```

第一种形式很直接。和往常一样，定义必须跟在声明之后。在头文件中，你可以使用这种语法定义内联函数或函数模板。

在第二种形式中，编译器看到命名空间名称（`numeric`），后跟作用域运算符，就知道要在该命名空间中查找后续的名称（`operator*`）。编译器会将函数的其余部分视为位于命名空间作用域内，因此你无需在声明的其余部分（即函数参数和函数体）中指定命名空间名称。函数的返回类型位于函数名称之前，这使其位于命名空间作用域之外，因此你仍然需要使用命名空间名称。为了避免歧义，不允许在单个命名空间中同时存在同名的命名空间和类。

我在探索 23 中提到的另一种编写函数返回类型的风格，允许你在不重复命名空间作用域的情况下编写返回类型，因为函数名称为你建立了作用域，如清单 52-4 所示。

**清单 52-4. 命名空间中函数声明的另一种风格**

```cpp
template<class T, int N>
auto numeric::operator+(fixed<T, N> const& a, fixed<T, N> const& b) -> fixed<T, N>
{
fixed<T, N> result{a};
result += b;
return result;
}
```

传统上，当你在头文件中定义命名空间时，头文件包含一个单一的命名空间定义，其中包含所有必要的声明和定义。当你在单独的源文件中实现函数和其他实体时，我发现最方便的方法是编写一个显式的命名空间并在其中定义函数，但有些程序员更喜欢省略命名空间定义。相反，他们在定义实体时使用命名空间名称和作用域运算符。以命名空间名称和作用域运算符开头的实体名称是限定名称的一个例子——即明确告诉编译器在哪里查找该名称声明的名称。

名称 `rational<int>::value_type` 是限定的，因为编译器知道要在针对 `int` 特化的类模板 `rational` 中查找 `value_type`。名称 `std::vector` 是一个限定名称，因为编译器会在命名空间 `std` 中查找 `vector`。另一方面，编译器在哪里查找名称 `std` 呢？在我回答这个问题之前，我必须深入探讨嵌套命名空间这个一般性主题。

## 嵌套命名空间

命名空间可以嵌套，也就是说，你可以在一个命名空间内部定义另一个命名空间，如下所示：

```cpp
namespace exploring_cpp
{
namespace numeric {
template<class T> class rational
{
// 等等……
};
}
}
```

要使用嵌套命名空间，限定符需要按顺序列出所有命名空间，从最外层的命名空间开始。每个命名空间之间用作用域运算符（`::`）分隔。

```cpp
exploring_cpp::numeric::rational<int> half{1, 2};
```

# 命名空间和作用域

一个顶层命名空间，例如 `std` 或 `exploring_cpp`，实际上是一个嵌套命名空间。它的外层命名空间被称为全局命名空间。你在任何函数之外声明的所有实体都位于某个命名空间中——要么在显式命名空间中，要么在全局命名空间中。因此，函数外部的名称被称为处于命名空间作用域。短语“全局作用域”指的是在隐式全局命名空间中声明的名称，也就是在任何显式命名空间之外。通过在全局名称前加上作用域运算符来限定它。

`::exploring_cpp::numeric::rational<int> half{1, 2};`

你读到的大多数程序都不会使用显式的全局作用域运算符。相反，程序员倾向于依赖 C++ 常规的名称查找规则，让编译器自行查找全局名称。到目前为止，你编写的每个函数都是全局的；对这些函数的每次调用都是未限定的。编译器从未对未限定的名称产生过问题。如果遇到局部名称隐藏了全局名称的情况，你可以显式地引用全局名称。清单 52-5 演示了因命名不当可能引发的麻烦，以及如何使用限定名称来摆脱困境。

**清单 52-5. 处理名称冲突**

```cpp
1 #include <cmath>
2 #include <numeric>
3 #include <vector>
4
5 namespace stats {
6    // 用于计算平方和的函数对象，名称非常糟糕，
7    // 用于计算标准差。
8    class std
9    {
10    public:
11      std(double mean) : mean_{mean} {}
12      double operator()(double acc, double x)
13      const
14      {
15        return acc + square(x - mean_);
16      }
17      double square(double x) const { return x * x; }
18    private:
19      double mean_;
20    };
21
22    // stats 命名空间中的一个函数，名称非常糟糕。
23    // 它计算标准差。
24    double stats(::std::vector<double> const& data)
25    {
26      double std{0.0}; // 局部变量的名称非常非常糟糕
27      if (not data.empty())
28      {
29        double sum{::std::accumulate(data.begin(), data.end(), 0.0)};
30        double mean{sum / data.size()};
31        double sumsq{::std::accumulate(data.begin(), data.end(), 0.0,
32                     stats::std(mean))};
33        double variance{sumsq / data.size() - mean * mean};
34        std = ::std::sqrt(variance);
35      }
36      return std;
37    }
38 }
```

局部变量 `std` 与同名的命名空间并不冲突，因为编译器知道只有类名和命名空间名才能出现在作用域运算符的左侧。另一方面，类 `std` 确实存在冲突，因此使用裸的 `std::` 限定符会产生歧义。你必须使用 `::std`（用于标准库命名空间）或 `stats::std`（用于该类）。对局部变量的引用必须使用裸的 `std`。

第 24 行的名称 `stats` 是一个函数名，因此它与命名空间 `stats` 不冲突。因此，第 32 行使用 `stats::std` 不会产生歧义。

在第 29 行和第 31 行调用的 `accumulate` 算法，其功能正如其名。它将一个范围内的所有元素累加到一个起始值上，要么通过调用 `+` 运算符，要么通过调用一个二元函数对象，该函数对象将累加和与范围内的一个值作为参数。

从 `::std::accumulate`（第 29 行和第 31 行）中移除全局作用域运算符，改为 `std::accumulate`。重新编译程序。你的编译器给出了什么信息？

*   _____________________________________________________________

*   _____________________________________________________________

*   _____________________________________________________________

将文件恢复为原始形式。从 `::std::vector`（第 24 行）中移除第一个 `::` 限定符。编译器给出了什么信息？

*   _____________________________________________________________

*   _____________________________________________________________

*   _____________________________________________________________

将文件恢复为原始形式。从 `stats::std`（第 32 行）中移除 `stats::` 限定符。编译器给出了什么信息？

*   _____________________________________________________________

*   _____________________________________________________________

*   _____________________________________________________________

理智且正常的人不会故意在 C++ 程序中将一个类命名为 `std`，但我们都会犯错。（也许你有一个类代表建筑 CAD 系统中的建筑构件，并且你不小心漏掉了 `stud` 中的字母 `u`。）通过观察编译器在遇到名称冲突时发出的信息，当你意外创建了一个与第三方库或项目中其他团队所创建的名称冲突的名称时，你就能更好地识别这些错误。

大多数应用程序员不必使用全局作用域前缀，因为你可以小心地选择不冲突的名称。另一方面，库作者永远不知道他们的代码将在何处被使用，或者该代码将使用哪些名称。因此，谨慎的库作者经常使用全局作用域前缀。

## 全局命名空间

你在所有命名空间之外声明的名称是全局的。在过去，我用“全局”来表示“在任何函数之外”，但那是在你了解命名空间之前。C++ 程序员指的是在命名空间作用域声明的名称，这是我们表达“在任何函数之外”的方式。这样的名称可以在命名空间中声明，也可以在任何显式命名空间之外声明。

程序的 `main` 函数必须是全局的，也就是说，位于命名空间作用域，但不能在任何命名空间内。如果你在某个命名空间中定义了另一个名为 `main` 的函数，它不会干扰全局的 `main`，但会混淆任何阅读你程序的人。

## std 命名空间

如你所知，标准库使用了 `std` 命名空间。你不允许在 `std` 命名空间中定义任何名称，但可以对 `std` 中定义的模板进行特化，前提是至少有一个模板参数是用户定义类型。

C++ 标准库从 C 标准库继承了一些函数、类型和对象。你可以识别出源自 C 的头文件，因为它们的名称以额外的字母 c 开头；例如，`<cmath>` 是 C 头文件 `<math.h>` 在 C++ 中的对应版本。某些 C 名称，如 `EOF`，不遵循命名空间规则。这些名称通常全部大写，以提醒你它们是特殊的。你不必关心细节；只需知道你不能对这些名称使用作用域运算符，并且这些名称始终是全局的。当你在语言参考中查找某个名称时，这些特殊名称被称为宏。（你已经见过一个例子：`assert`，它在 `<cassert>` 头文件中声明，尽管它并非全部大写。）

C++ 标准在库实现如何继承 C 标准库方面给予了一定的灵活性。具体规则是：形式为 `<header.h>` 的 C 头文件（针对某些 C 头文件，如 math）将其名称声明在全局命名空间中，而实现决定这些名称是否也位于 `std` 命名空间中。形式为 `<cheader>` 的 C 头文件将其名称声明在 `std` 命名空间中，并且实现也可能将它们声明在全局命名空间中。无论你选择哪种风格，所有 C 标准函数都保留给实现使用，这意味着你不能在全局命名空间中自由使用任何 C 标准函数名。如果你想使用相同的名称，则必须在不同的命名空间中声明它。有些人喜欢 `<cstddef>` 和 `std::size_t`，而另一些人则偏爱 `<stddef.h>` 和 `size_t`。选择一种风格并坚持下去。

我的建议是，不要纠结于哪些名称源自 C 标准库，哪些是 C++ 独有的。相反，应将标准库中的任何名称视为禁区。唯一的例外是，当你出于相同目的但在自己的命名空间中使用相同名称时。例如，你可能想重载`abs`函数以使其适用于有理数或定点对象。请在它们各自的命名空间中执行此操作，与所有重载运算符和其他自由函数放在一起。

**注意**

许多 C++ 参考文档省略了标准库中的 C 部分。然而，正如你所见，C 部分在名称冲突方面问题最大。因此，请确保你的 C++11 参考文档是完整的，或者用一份完整的 C99 库参考文档来补充你不完整的 C++ 参考文档。

## 使用命名空间

为了使用任何名称，C++ 编译器必须能够找到它，这意味着要识别出声明该名称的作用域。从命名空间（例如`rational`或`fixed`）中使用名称最直接的方法是使用限定名称——即命名空间名称作为前缀，例如`numeric`，后跟作用域运算符（`::`）。

```
numeric::rational<long> pi_r{80143857L, 25510582L};
numeric::fixed<long, 6> pi_f{3, 141593};
```

当编译器看到命名空间名称和双冒号（`::`）时，它知道要在该命名空间中查找后续名称。这样就不会与不同命名空间中的同名实体发生冲突。

然而，有时你会大量使用某个命名空间，简洁性就变得很重要了。接下来的两节将介绍几种选择。

### using 指令

你之前已经见过 using 指令，但如果你需要复习一下，请看下面的内容：

`using namespace std;`

语法如下：`using`关键字、`namespace`关键字和一个命名空间名称。using 指令指示编译器将该命名空间中的所有名称视为全局名称。（精确规则稍微复杂一些。但是，除非你有嵌套的命名空间层次结构，否则这种简化是准确的。）你可以列出多个 using 指令，但这样会面临在命名空间之间引入名称冲突的风险。using 指令仅影响你放置它的作用域。由于它可能对名称查找产生重大影响，请将 using 指令限制在你能控制的最窄作用域内；通常这应该是一个内部块。

尽管 using 指令有其优点——我在本书中也使用了它们——但你必须小心。它们削弱了命名空间的关键优势：避免名称冲突。不同命名空间中的名称通常不会冲突，但如果你试图混合声明了公共名称的命名空间，编译器会报错。

如果你对 using 指令使用不当，可能会意外地从错误的命名空间中使用名称。幸运的话，编译器会告诉你错误，因为你的代码以违反语言规则的方式使用了错误的名称。如果不走运，错误的名称恰好具有相同的语法，你可能要到很久以后才会注意到错误。

**切勿在头文件中放置 using 指令。** 这会破坏所有包含你头文件的人的命名空间。尽可能将 using 指令局部化，放在尽可能小的作用域内。

总的来说，我尽量避免使用 using 指令。你应该习惯阅读完全限定的名称。另一方面，有时过长的名称会妨碍对复杂代码的轻松理解。我很少在同一个作用域中使用多个 using 指令。到目前为止，我唯一这样做的时候是当所有命名空间都由同一个库定义时，这样我知道它们能协同工作，不会遇到命名问题。清单 52-6 说明了 using 指令的工作原理。

**清单 52-6. `using` 指令示例**

```
1 #include <iostream>
2
3 void print(int i)
4 {
5   std::cout << "int: " << i << '\n';
6 }
7
8 namespace labeled
9 {
10   void print(double d)
11   {
12     std::cout << "double: " << d << '\n';
13   }
14 }
15
16 namespace simple
17 {
18   void print(int i)
19   {
20     std::cout << i << '\n';
21   }
22   void print(double d)
23   {
24     std::cout << d << '\n';
25   }
26 }
27
28 void test_simple()
29 {
30   using namespace simple;
31   print(42);                // ???
32   print(3.14159);           // 找到 simple::print(double)
33 }
34
35 void test_labeled()
36 {
37   using namespace labeled;
38   print(42);                // 找到 ::print(int)
39   print(3.14159);           // 找到 labeled::print(double)
40 }
41
42 int main()
43 {
44   test_simple();
45   test_labeled();
46 }
```

如果你尝试编译清单 52-5，会发生什么？

*   _____________________________________________________________

*   _____________________________________________________________

*   _____________________________________________________________

错误出现在第 31 行。using 指令有效地将`simple`命名空间与全局命名空间合并了。因此，你现在有两个名为`print`且接受单个`int`参数的函数，编译器不知道你想要哪一个。通过限定对`print(42)`的调用（在第 32 行）来修复问题，使其调用`simple`命名空间中的函数。你期望程序输出是什么？

*   _____________________________________________________________

*   _____________________________________________________________

*   _____________________________________________________________

*   _____________________________________________________________

试试看。确保你得到了预期的结果。第 31 行现在应该如下所示：

`simple::print(42);`

好的，作为一名高级文档工程师和翻译员，我将严格遵循您提供的注意事项和示例，将给定的英文文本翻译成中文。

### using 声明

与 using 指令相比，using 声明更具体，因此危险性也更小。using 声明将另一个命名空间中的单个名称导入到局部作用域中，如下所示：

`using numeric::rational;`

using 声明会将该名称添加到局部作用域中，就好像你显式声明了它一样。因此，在你放置 using 声明的那个作用域内，你可以直接使用该声明过的名称而无需限定（例如，`rational`）。清单 52-7 展示了 using 声明如何帮助你避免在清单 52-6 中使用 using 指令时遇到的问题。

**清单 52-7. 命名空间中使用 `using` 声明的示例**

```
1 #include <iostream>
2
3 void print(int i)
4 {
5   std::cout << "int: " << i << '\n';
6 }
7
8 namespace labeled
9 {
10   void print(double d)
11   {
12     std::cout << "double: " << d << '\n';
13   }
14 }
15
16 namespace simple
17 {
18   void print(int i)
19   {
20     std::cout << i << '\n';
21   }
22   void print(double d)
23   {
24     std::cout << d << '\n';
25   }
26 }
27
28 void test_simple()
29 {
30   using simple::print;
31   print(42);
```

预测程序的输出。

*   _____________________________________________________________

*   _____________________________________________________________

*   _____________________________________________________________

*   _____________________________________________________________

这次，编译器可以找到 `simple::print(int)`，因为 `using` 声明将名称注入到了局部作用域中。因此，局部名称不会与全局的 `print(int)` 函数冲突。另一方面，编译器不会为第 38 行调用 `::print(int)`。相反，它会调用 `labeled::print(double)`，并将 42 转换为 42.0。

你是否对编译器的行为感到困惑？让我解释一下。当编译器尝试解析一个重载函数或运算符名称时，它会查找第一个声明了匹配名称的作用域。然后，它从该作用域（并且仅从该作用域）收集所有重载的名称。最后，它通过选择最佳匹配来解析该名称（如果找不到恰好一个最佳匹配，则报告错误）。一旦编译器找到匹配项，它就会停止在其他作用域或外部命名空间中查找。

在这种情况下，编译器看到对 `print(42)` 的调用，首先在局部作用域中查找名称 `print`，并找到了一个从 `labeled` 命名空间导入的名为 `print` 的函数。因此，它停止查找命名空间，并尝试解析名称 `print`。它找到了一个函数，该函数接受一个 `double` 参数。编译器知道如何将 `int` 转换为 `double`，因此它认为此函数是匹配项并调用它。编译器甚至从未查看全局命名空间。

你将如何指示编译器也考虑全局的 `print` 函数？

*   _____________________________________________________________

为全局的 `print` 函数添加一个 `using` 声明。在第 37 行和第 38 行之间，插入以下内容：

`using ::print;`

当编译器尝试解析 `print(int)` 时，它会找到 `labeled::print(double)` 和 `::print(int)`，两者都被导入到了局部作用域中。然后，它通过考虑这两个函数来解析重载。对于 `int` 参数，`print(int)` 函数是最佳匹配。

现在，在同一位置添加 `using simple::print;`。当你现在编译此示例时，你期望会发生什么？

*   _____________________________________________________________

现在编译器有了太多选择——并且它们相互冲突。`using` 指令不会引起这种冲突，因为它只是改变了编译器查找名称的命名空间。然而，`using` 声明会向局部作用域添加一个声明。如果你添加了太多声明，这些声明可能会冲突，编译器会报错。

当 `using` 声明命名一个模板时，该模板名称会被引入到局部作用域中。编译器会跟踪模板的完全特化和部分特化。`using` 声明仅影响编译器是否能够找到该模板。一旦它找到模板并决定实例化它，编译器就会找到正确的特化。这就是为什么你可以特化标准库（即 `std` 命名空间）中定义的模板。

`using` 指令和 `using` 声明之间的一个关键区别在于，`using` 指令不影响局部作用域。然而，`using` 声明会将非限定名称引入到局部作用域中。这意味着你不能在同一作用域中声明你自己的同名名称。清单 52-8 说明了这种区别。

**清单 52-8. 比较 `using` 指令与 `using` 声明**

```cpp
#include <iostream>

void demonstrate_using_directive()
{
  using namespace std;
  typedef int ostream;
  ostream x{0};
  std::cout << x << '\n';
}

void demonstrate_using_declaration()
{
  using std::ostream;
  typedef int ostream;
  ostream x{0};
  std::cout << x << '\n';
}
```

`ostream` 的局部声明会干扰 `using` 声明，但不会干扰 `using` 指令。一个局部作用域只能有一个具有特定名称的对象或类型，而 `using` 声明会将该名称添加到局部作用域中，而 `using` 指令则不会。

### 类中的 using 声明

`using` 声明也可以导入一个类的成员。这与命名空间的 `using` 声明不同，因为你不能随意将任何旧成员导入到任何旧类中，但你可以将名称从基类导入到派生类中。你可能想要这样做的原因有几个。两个直接的原因是：

*   基类声明了一个函数，而派生类声明了一个同名函数，并且你希望重载能够找到这两个函数。编译器只在单个类作用域中查找重载。通过使用 `using` 声明将基类函数导入到派生类作用域中，重载可以在派生类作用域中找到这两个函数，从而选择最佳匹配。

*   当私有继承时，你可以通过在派生类的公有部分放置 `using` 声明来选择性地暴露成员。

清单 52-9 展示了 `using` 声明。随着你学习更高级的 C++ 技术，你将了解到 `using` 声明的更多优势。

**清单 52-9. 类中使用 `using` 声明的示例**

```cpp
#include <iostream>

class base
{
public:
  void print(int i) { std::cout << "base: " << i << '\n'; }
};

class derived1 : public base
{
public:
  void print(double d) { std::cout << "derived: " << d << '\n'; }
};

class derived2 : public base
{
public:
  using base::print;
  void print(double d) { std::cout << "derived: " << d << '\n'; }
};

int main()
{
  derived1 d1{};
  derived2 d2{};
  d1.print(42);
  d2.print(42);
}
```

预测程序的输出。

*   _____________________________________________________________

*   _____________________________________________________________

类 `derived1` 只有一个名为 `print` 的成员函数。调用 `d1.print(42)` 会将 42 转换为 42.0 并调用该函数。类 `derived2` 从基类导入了 `print`。因此，重载决定了 `d2.print(42)` 的最佳匹配，并调用了基类中的 `print`。输出如下所示：

`derived: 42`

`base: 42`

## 未命名命名空间

在命名空间定义中，名称是可选的。普通命名空间中的名称在构成程序的所有文件间共享，但未命名命名空间中的名称则对包含该命名空间定义的源文件私有。

```cpp
namespace {
  // 版本控制 ID 字符串在每个文件中都不同。
  const std::string id("$Id$");
}
```

当你希望将各种辅助函数和其他实现细节保持私有时，请将它们定义在未命名命名空间（有时也称为匿名命名空间）中。这能确保它们的名称不会与任何其他源文件中的同名名称冲突。（提示 C 程序员：请使用匿名命名空间，而非全局静态函数和对象。）请将匿名命名空间的使用限制在源文件中，不要用于头文件。如果头文件包含未命名命名空间，那么每个包含该头文件的源文件都会获得该命名空间中定义的所有内容的私有副本。有时你可能希望每个人都拥有一个独立的匿名副本，但通常并非如此。

未命名命名空间的唯一棘手之处在于，你无法使用限定名称来引用在匿名命名空间中定义的名称。你必须依赖普通的名称查找规则来处理非限定名称。下一节将更深入地讨论名称查找问题。

## 名称查找

### 普通查找规则

在没有命名空间的情况下，查找函数或运算符名称很简单。编译器首先在局部块中查找，然后在外层块和内层命名空间中查找，再到外层命名空间，最后搜索全局声明。它在找到第一个包含匹配声明的块时停止搜索。如果编译器正在查找函数或运算符，该名称可能被重载，因此编译器会考虑在同一作用域中声明的所有匹配名称，无论参数如何。

### 成员函数的查找

查找成员函数略有不同。当编译器在类上下文中查找非限定名称时，它首先从局部块和封闭块开始搜索，如前所述。然后继续考虑类的成员，接着是其基类，以此类推，直到所有祖先类。同样，在查找重载名称时，编译器会考虑在同一作用域（即同一类或块）中找到的所有匹配名称。

### 命名空间的影响

命名空间使名称查找规则变得复杂。假设你想使用定义在`exploring_cpp::numeric`命名空间中的`rational`类型。你知道如何为该类型使用限定名称，但例如加法或I/O运算符（如下所示）该如何处理呢？

```cpp
exploring_cpp::numeric::rational<int> r;
std::cout << r + 1 << '\n';
```

加法运算符的全名是`exploring_cpp::numeric::operator+`。但通常，你使用加法运算符时无需指定命名空间。因此，编译器需要一些帮助来确定哪个命名空间包含该运算符的声明。诀窍在于，编译器会检查操作数的类型，并在包含这些类型的命名空间中查找重载的运算符。这被称为参数依赖查找（ADL）。它也被称为Koenig查找，以首次描述ADL的Andrew Koenig命名。

### 参数依赖查找（ADL）

编译器会收集几组作用域进行搜索。它首先使用本节开头描述的普通查找规则确定要搜索的作用域。对于每个函数参数或运算符操作数，编译器还会根据参数类型收集一组命名空间。如果类型是类类型，编译器会选择包含该类声明的命名空间以及包含其所有祖先类的命名空间。如果类型是类模板的特化，编译器会选择包含主模板的命名空间以及所有模板参数的命名空间。编译器会合并所有这些作用域，然后在这些作用域中搜索函数或运算符。如你所见，ADL的目标是包容性的。编译器会尽力发现哪个作用域声明了运算符或函数名称。

为了更好地理解ADL的重要性，请看清单52-10。

### 清单 52-10. 读取和写入 Token

```cpp
#include <algorithm>
#include <iostream>
#include <iterator>
#include <string>
#include <vector>

namespace parser
{
  class token
  {
  public:
    token() : text_{} {}
    token(std::string& s) : text_{s} {}
    token& operator=(std::string const& s) { text_ = s; return *this; }
    std::string text() const { return text_; }
  private:
    std::string text_;
  };
}

std::istream& operator>>(std::istream& in, parser::token& tok)
{
  std::string str{};
  if (in >> str)
    tok = str;
  return in;
}

std::ostream& operator<<(std::ostream& out, parser::token const& tok)
{
  out << tok.text();
  return out;
}

int main()
{
  using namespace parser;
  using namespace std;
  vector<token> tokens{};
  copy(istream_iterator<token>(std::cin), istream_iterator<token>(),
       back_inserter(tokens));
  copy(tokens.begin(), tokens.end(), ostream_iterator<token>(cout, "\n"));
}
```

编译该程序时会发生什么？

有些编译器出于好意，会用大量信息填满你的控制台。问题的核心在于`istream_iterator`和`ostream_iterator`会调用标准输入（`>>`）和输出（`<<`）运算符。在清单52-10的情况下，编译器通过普通查找将运算符定位为`istream`和`ostream`类的成员函数。标准库为内置类型声明了这些成员函数运算符，因此编译器无法为`parser::token`类型的参数找到匹配项。由于编译器在类作用域中找到了匹配项，它就不会再去搜索全局作用域，因此永远找不到自定义的I/O运算符。

编译器会应用ADL（参数依赖查找）并搜索`parser`命名空间，因为`<<`和`>>`的第二个操作数类型是`parser::token`。同时，它也会搜索`std`命名空间，因为第一个操作数类型是`std::istream`或`std::ostream`。它无法在这些命名空间中找到I/O运算符的匹配项，因为这些运算符位于全局作用域中。

现在你明白了为什么必须将所有相关运算符声明在主类型所在的同一命名空间中。如果不这样做，编译器就无法找到它们。将I/O运算符移到`parser`命名空间中，然后看看程序现在是否能正常工作。将你的程序与清单52-11进行对比。

### 清单 52-11. 将 I/O 运算符移入 `parser` 命名空间

```cpp
#include <algorithm>
#include <iostream>
#include <iterator>
#include <string>
#include <vector>

namespace parser
{
  class token
  {
  public:
    token() : text_{} {}
    token(std::string& s) : text_{s} {}
    token& operator=(std::string const& s) { text_ = s; return *this; }
    std::string text() const { return text_; }
  private:
    std::string text_;
  };

  std::istream& operator>>(std::istream& in, parser::token& tok)
  {
    std::string str{};
    if (in >> str)
      tok = str;
    return in;
  }

  std::ostream& operator<<(std::ostream& out, parser::token const& tok)
  {
    out << tok.text();
    return out;
  }
}

int main()
{
  using namespace parser;
  using namespace std;
  vector<token> tokens{};
  copy(istream_iterator<token>(std::cin), istream_iterator<token>(),
       back_inserter(tokens));
  copy(tokens.begin(), tokens.end(), ostream_iterator<token>(cout, "\n"));
}
```

为了了解编译器如何扩展其ADL搜索，修改程序，将容器从`vector`改为`map`，并统计每个token出现的次数。由于`map`存储的是`pair`对象，因此需要编写一个输出运算符来打印token和计数的配对。这意味着`ostream_iterator`会使用来自`std`命名空间的两个参数调用`<<`运算符。尽管如此，编译器仍然能找到你的运算符（位于`parser`命名空间中），因为`std::pair`的模板参数位于`parser`命名空间中。你的程序最终可能类似于清单52-12。

## 清单 52-12. 统计 Token 出现次数

```cpp
#include <algorithm>
#include <iostream>
#include <iterator>
#include <map>
#include <string>

namespace parser {
class token {
public:
    token() : text_{} {}
    token(std::string& s) : text_{s} {}
    token& operator=(std::string const& s) { text_ = s; return *this; }
    std::string text() const { return text_; }
private:
    std::string text_;
};

// 为了将 token 存储在 map 中。
bool operator<(token const& a, token const& b) {
    return a.text() < b.text();
}

std::istream& operator>>(std::istream& in, parser::token& tok) {
    std::string str{};
    if (in >> str) tok = str;
    return in;
}

std::ostream& operator<<(std::ostream& out, parser::token const& tok) {
    out << tok.text();
    return out;
}

std::ostream& operator<<(std::ostream& out,
                         std::pair<const token, long> const& count) {
    out << count.first.text() << '\t' << count.second << '\n';
    return out;
}
}

int main() {
    using namespace parser;
    using namespace std;
    map<token, long> tokens{};
    token tok{};
    while (std::cin >> tok) ++tokens[tok];
    copy(tokens.begin(), tokens.end(),
         ostream_iterator<pair<const token, long>>(cout));
}
```

既然你已经了解了模板和命名空间，是时候看看它们的一些实际应用了。接下来的几个探索将更深入地研究标准库的各个部分，从标准容器开始。