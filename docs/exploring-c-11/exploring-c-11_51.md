# 51. 模板部分特化

摘要

显式特化要求你为每个模板参数指定一个模板实参，使得模板头中不保留任何模板参数。然而，有时你只想指定部分模板实参，而在头中保留一个或多个模板参数。C++ 允许你做到这一点，甚至更多，但仅限于类模板，正如本章所述。

显式特化要求你为每个模板参数指定一个模板实参，使得模板头中不保留任何模板参数。然而，有时你只想指定部分模板实参，而在头中保留一个或多个模板参数。C++ 允许你做到这一点，甚至更多，但仅限于类模板，正如本章所述。



## 退化对（Degenerate Pairs）

标准库在 `<utility>` 头文件中定义了 `std::pair<T, U>` 类模板。该类模板是一个简单的对象对持有者。模板参数指定了这两个对象的类型。清单 51-1 展示了这个简单模板的常见定义。（为了保持本探索的可管理性，我省略了一些涉及更高级编程技术的成员。）

**清单 51-1.** `std::pair` 类模板

`template<class T, class U>`

`struct pair`

`{`

   `typedef T first_type;`

   `typedef U second_type;`

   `T first;`

   `U second;`

   `pair();`

   `pair(T const& first, U const& second);`

   `template<class T2, class U2>`

   `pair(pair<T2, U2> const& other);`

`};`

如你所见，pair 类模板功能不多。`std::map` 类模板可以使用 `std::pair` 来存储键和值。一些函数，例如 `std::equal_range`，会返回一个 pair 以便返回两条信息。换句话说，pair 是标准库中一个有用但略显乏味的部分。

如果 T 或 U 是 `void` 会发生什么？

*   _____________________________________________________________

尽管 `void` 偶尔会出现，通常作为函数的返回类型，但我并未过多讨论它。`void` 类型意味着“无类型”。这对于从函数返回很有用，但你无法声明一个 `void` 类型的对象，编译器也不允许你将 `void` 用于数据成员。因此，`pair<int, void>` 会导致错误。

随着你越来越多地使用模板，你会发现自己处于各种不可预测的情况中。一个模板包含另一个模板，而后者又包含另一个模板，突然你会发现像 `pair` 这样的模板被用你从未想象过的模板参数（例如 `void`）实例化了。因此，为了完整性，让我们为 `pair` 添加允许一个或两个 `void` 模板参数的特化。（标准仅允许在模板参数是用户定义类型时对库模板进行特化。因此，为 `void` 类型特化 `pair` 会导致未定义行为。如果你的编译器很严格，你可以将 `pair` 的定义从 `<utility>` 头文件中复制到你自己的文件中，并使用不同的命名空间。然后继续实验。大多数读者可以在 `std` 命名空间中工作而不会招致编译器的愤怒，至少完成这个练习是没问题的。）

为 `pair<void, void>` 编写一个显式特化。它不能存储任何东西，但你可以声明 `pair<void, void>` 类型的对象。将你的解决方案与清单 51-2 进行比较。

**清单 51-2.** 为两个 `void` 参数特化 `pair<>`

`template<>`

`struct pair<void, void>`

`{`

   `typedef void first_type;`

   `typedef void second_type;`

   `pair(pair const&) = default;`

   `pair() = default;`

   `pair& operator=(pair const&) = default;`

`};`

更困难的情况是只有一个 `void` 参数。你仍然需要为 pair 的另一部分保留一个模板参数。这就需要用到偏特化。

## 偏特化（Partial Specialization）

当你编写的模板特化涉及部分（而非全部）模板参数时，称为**偏特化**。有些程序员将显式特化称为**全特化**，以帮助与偏特化区分。偏特化是显式的，因此“全特化”这个说法更具描述性，我将在本书的其余部分使用它。

偏特化以一个模板头开始，该头列出你未特化的模板参数。然后定义特化。与全特化一样，通过列出所有模板参数来命名你要特化的类。某些模板参数依赖于特化的参数，而某些则固定为特定值。这就是使此特化成为“偏”特化的原因。

与全特化一样，特化的定义完全取代了针对特定模板参数集合的主模板。按照惯例，你保持相同的接口，但实际实现由你决定。

清单 51-3 展示了当第一个模板参数为 `void` 时 `pair` 的偏特化。

**清单 51-3.** 为一个 `void` 参数特化 `pair`

`template<class U>`

`struct pair<void, U>`

`{`

   `typedef void first_type;`

   `typedef U second_type;`

   `U second;`

   `pair() = default;`

   `pair(pair const&) = default;`

   `pair(U const& second);`

   `template<class U2>`

   `pair(pair<void, U2> const& other);`

`};`

基于清单 51-3，编写一个 `pair` 的偏特化，其中第二个参数为 `void`。将你的解决方案与清单 51-4 进行比较。

**清单 51-4.** 为另一个 `void` 参数特化 `pair`

`template<class T>`

`struct pair<T, void>`

`{`

   `typedef T first_type;`

   `typedef void second_type;`

   `T first;`

   `pair() = default;`

   `pair(pair const&) = default;`

   `pair(T const& first);`

   `template<class T2>`

   `pair(pair<T2, void> const& other);`

`};`

无论是否存在任何偏特化或全特化，你仍然以相同的方式使用 `pair` 模板：始终使用两个类型参数。编译器会检查这些模板参数并确定使用哪个特化。

## 对函数模板进行偏特化

你不能对函数模板进行偏特化。如上一个探索所述，允许全特化，但不允许偏特化。抱歉。请改用重载，这通常比模板特化更好。



## 值模板参数

在介绍下一个偏特化示例之前，我想先引入一个新的模板特性。模板通常使用类型作为参数，但它们也可以使用值。声明一个值模板参数时，需要指定类型和可选名称，这与声明函数参数的方式非常相似。值模板参数仅限于那些可以指定编译时常量的类型：`bool`、`char`、`int` 等，但不允许使用浮点类型、字符串字面量和类。

例如，假设你想修改在探索 47 中编写的 `fixed` 类，以便开发者可以指定小数点后的位数。同时，你还可以使用模板参数来指定底层类型，如清单 51-5 所示。

**清单 51-5. 将 `fixed` 从类改为类模板**

```cpp
template<class T, int N>
class fixed
{
public:
  typedef T value_type;
  static constexpr int places{N};
  static constexpr int places10{power10(N)};
  fixed();
  fixed(T const& integer, T const& fraction);
  fixed& operator=(fixed const& rhs);
  fixed& operator+=(fixed const& rhs);
  fixed& operator*=(fixed const& rhs);
  // 等等...
private:
  T value_; // 缩放至 N 位小数
};

template<class T, int N>
bool operator==(fixed<T,N> const& a, fixed<T,N> const& b);

template<class T, int N>
fixed<T,N> operator+(fixed<T,N> const& a, fixed<T,N> const& b);

template<class T, int N>
fixed<T,N> operator*(fixed<T,N> const& a, fixed<T,N> const& b);

// ... 等等...
```

将 `fixed` 类转换为类模板的关键挑战在于如何根据 `places` 定义 `places10`。C++ 没有指数运算符，但你可以编写一个 `constexpr` 函数来计算简单的 10 的幂。（另一种可能的解决方案是使用模板技巧，但如此高级的话题要等到探索 70 再讨论。）回顾上一个探索，`constexpr` 函数只能有一条语句：一条 `return` 语句。另一个限制是你不能声明任何局部变量。一种在函数式编程圈中广为人知的常用技术是使用一个辅助函数，该函数接受一个额外参数来存储正在进行的计算结果。然后递归调用这个辅助函数。在这种情况下，需要使用条件运算符来终止递归。请参见清单 51-6 中的 `power10` 函数及其辅助函数。

**清单 51-6. 在编译时计算 10 的幂**

```cpp
/// 从 power10 调用，计算 10<sup>@p n</sup>，并将当前结果存储在 @p result 中。
int constexpr power10_helper(int n, int result)
{
  return n == 0 ? result : power10_helper(n - 1, 10 * result);
}

/// 在编译时计算 10 的幂。类型 T 必须支持减法和乘法。
int constexpr power10(int n)
{
  return power10_helper(n, 1);
}
```

假设你有一个应用程序，它实例化了 `fixed<long, 0>`。这种退化情况与普通的 `long` 没有区别，但却增加了管理隐式小数点的开销和复杂性。进一步假设，应用程序的性能测量表明，这种开销对应用程序的整体性能产生了可测量的影响。因此，你决定针对 `fixed<T, 0>` 的情况使用偏特化。使用偏特化，这样模板仍然为底层类型接受一个模板参数。

你可能会想，为什么应用程序员不直接将 `fixed<long, 0>` 替换为普通的 `long` 呢？在某些情况下，这确实是正确的解决方案。但在其他情况下，`fixed<long, 0>` 的使用可能深埋在另一个模板内部。因此，问题就变成了应该特化哪个模板。为了本次探索的目的，我们特化 `fixed`。

请记住，任何特化都必须提供完整的实现。你不需要同时特化自由函数。通过特化 `fixed` 类模板，我们获得了所需的性能提升。清单 51-7 展示了 `fixed` 的偏特化。

**清单 51-7. 针对 `N == 0` 特化 `fixed`**

```cpp
template<class T>
class fixed<T, 0>
{
public:
  typedef T value_type;
  static constexpr T places{0};
  static constexpr T places10{1};
  fixed() : value_{} {}
  fixed(T const& integer, T const&) : value_{integer} {}
  fixed& operator=(fixed const& rhs) { value_ = rhs; }
  fixed& operator+=(fixed const& rhs) { value_ += rhs; }
  fixed& operator*=(fixed const& rhs) { value_ *= rhs; }
  ... 等等...
private:
  T value_; // 无需缩放
};
```

下一个探索将介绍一种语言特性，它可以帮助你管理自定义类型：命名空间。

