# 28. 模板

模板提供了一种方法，使类、函数或变量能够操作不同的数据类型，而无需为每种类型重写代码。

## 函数模板

此示例展示了一个交换两个整数参数的函数。

```
void swap(int& a, int& b)
{
int tmp = a;
a = b;
b = tmp;
}
```

要将此方法转换为可以处理任何类型的函数模板，第一步是在函数之前添加一个*模板参数声明*。该声明包含 `template` 关键字，后跟 `typename` 关键字和*模板类型参数*的名称，所有这些都包含在尖括号内。模板参数的名称可以是任何内容，但通常使用大写字母 `T` 命名。

```
template
```

或者，可以使用 `class` 关键字代替 `typename`。在此上下文中它们是等价的。

```
template
```

创建函数模板的第二步是将要泛化的数据类型替换为模板类型参数。

```
template
void swap(T& a, T& b)
{
T tmp = a;
a = b;
b = tmp;
}
```

## 调用函数模板

函数模板现已完成。要使用它，你可以像调用常规函数一样调用 `swap`，但在函数参数之前的尖括号中指定所需的模板参数。在幕后，编译器将实例化一个填充了此模板参数的新函数，并且将从这一行调用这个生成的函数。

```
int a = 1, b = 2;
swap(a,b); // 调用 swap 的 int 版本
```

每次使用新类型调用函数模板时，编译器都会使用该模板实例化另一个函数。

```
bool c = true, d = false;
swap(c,d); // 调用 swap 的 bool 版本
```

在此示例中，也可以在不指定模板参数的情况下调用 `swap` 函数模板。这是因为编译器可以自动确定类型，因为函数模板的参数使用了模板类型。但是，如果不是这种情况，或者需要强制编译器选择函数模板的特定实例化，则需要在尖括号内显式指定模板参数。

```
int e = 1, f = 2;
swap(e,f); // 调用 swap 的 int 版本
```

## 多个模板参数

模板可以定义为接受多个模板参数，只需将它们用逗号分隔添加到尖括号之间即可。

```
template
void swap(T& a, U& b)
{
T tmp = a;
a = b;
b = tmp;
}
```

此示例中的第二个模板参数允许使用两个不同类型的参数调用 `swap`。

```
int main()
{
int a = 1;
long b = 2;
swap(a,b);
swap(a,b); // 替代写法
}
```

## 类模板

类模板允许类成员将模板参数用作类型。它们的创建方式与函数模板相同。

```
template
class MyBox
{
public:
T a, b;
MyBox(const T& x, const T& y) : a(x), b(y) {}
};
```

如果模板类型参数基于传递给类构造函数的参数，则编译器可以推导出它们。

```
int main()
{
// 无类型推导
MyBox box(1, 2); // MyBox
// 有类型推导
MyBox box(2.1, 3.2); // MyBox
}
```

使用类模板时需要注意的另一点是，如果方法是在类模板外部定义的，则该定义也必须以模板声明开头。

```
template
class MyBox
{
public:
T a, b;
void swap();
};
template
void MyBox::swap()
{
T tmp = a;
a = b;
b = tmp;
}
```

请注意，在 `swap` 模板函数定义中，模板参数包含在类名限定符之后。这指定了函数的模板参数与类的模板参数相同。

## 非类型参数

除了类型参数之外，类模板和函数模板也可以有常规的类似函数的参数。例如，无符号 `int` 模板参数用于指定数组的大小。

```
template
class MyBox
{
public:
T store[N];
};
```

当实例化此类模板时，必须同时包含一个类型和一个整数。

```
MyBox box;
```

## 默认类型和值

类模板和函数模板的参数可以具有默认值和默认类型。

```
template
```

要使用这些默认值，在实例化类模板时只需将尖括号留空即可。

`MyBox<> box;`



## 类模板特化

当需要为模板定义一种不同的实现，以处理特定类型作为模板参数传入的情况时，可以声明一个*模板特化*。例如，在下面的类模板中，有一个 `print` 方法，用于输出类模板字段的值。

```
#include 
template
class MyBox
{
public:
T a;
void print() { std::cout << a; }
};
```

当模板参数为 `bool` 类型时，该方法应输出“true”或“false”，而不是“1”或“0”。实现此目的的一种方法是创建一个*类模板特化*。然后，重新实现该类模板，此时模板参数列表为空。取而代之的是，在类模板名称后面放置一个 `bool` 特化参数，并在整个实现中使用此数据类型代替模板参数。

```
template
class MyBox
{
public:
bool a;
void print() { std::cout << (a ? "true" : "false"); }
};
```

当使用 `bool` 模板类型实例化此类模板时，将使用此模板特化，而非标准模板。

```
int main()
{
MyBox box { true };
box.print(); // "true"
}
```

请注意，特化模板不会从标准模板继承任何成员。整个类都需要重新定义。

## 函数模板特化

由于在前一个示例中，模板之间只有一个函数不同，因此更好的替代方案是创建一个*函数模板特化*。这种特化看起来与类模板特化非常相似，但仅应用于单个函数，而非整个类。

```
#include 
template
class MyBox
{
public:
T a;
template void print() {
std::cout  void print() {
std::cout << (a ? "true" : "false");
}
};
```

这样，只需重新定义 `print` 方法，而无需重新定义整个类。

```
int main()
{
MyBox box = { true };
box.print(); // "true"
}
```

请注意，在调用特化函数时必须指定模板参数。而对于类模板特化，则无需如此。

## 变量模板

除了函数和类模板之外，C++14 还允许对变量进行模板化。这可以通过常规的模板语法来实现。

```
template
constexpr T pi = T(3.1415926535897932384626433L);
```

结合 `constexpr` 说明符，此模板允许在编译时为给定类型计算变量的值，而无需对值进行类型转换。

```
int i = pi; // 3
float f = pi; // 3.14...
```

## 可变参数模板

C++11 允许模板定义接受可变数量的类型参数。为了说明这一点，请考虑以下函数，该函数返回传递给它的任意数量 int 值的总和。

```
#include 
#include 
using namespace std;
int sum(initializer_list numbers)
{
int total = 0;
for(auto& i : numbers) { total += i; }
return total;
}
```

`initializer_list` 类型表明该函数接受一个花括号括起来的列表作为其参数，因此必须以这种方式调用该函数。

```
int main()
{
cout << sum( { 1, 2, 3 } ); // "6"
}
```

下一个示例将此函数更改为可变参数模板函数。此类函数通过递归而非迭代进行遍历，因此，在处理完第一个参数后，该函数会使用剩余参数调用自身。

可变参数模板参数使用省略号（`...`）运算符指定，后跟一个名称。这定义了一个所谓的参数包。该参数包绑定到函数中的一个参数（`... rest`），然后在函数递归调用自身时解包为单独的参数（`rest ...`）。

```
int sum() { return 0; } // 结束条件
template
decltype(auto) sum(T0 first, Ts ... rest)
{
return first + sum(rest ...);
}
```

此可变参数模板函数可以像普通函数一样调用，并接受任意数量的参数。与之前定义的可变参数函数相比，此模板函数接受任何类型的参数。

```
int main()
{
cout << sum(1, 1.5, true); // "3.5"
}
```

## 折叠表达式

C++17 引入了折叠表达式，这使得可以在一条语句中将二元运算符应用于参数包的所有元素。这使得之前的可变参数模板函数可以更简洁地编写，而无需使用递归。

```
template
decltype(auto) sum(T... args)
{
// 展开为：a1 + (a2 + (a3 + a4))...
return (args + ...);
}
```

这里在返回语句中执行了一元右折叠，从左侧开始展开参数包，将二元运算符应用于所有参数，然后返回结果。参数包也可以从右向左解包，方法是将省略号放在参数包的左侧，如下面使用减法运算符的示例所示。

```
#include 
using namespace std;
template
decltype(auto) difference(T... args)
{
// 展开为：...(a1 - a2) - a3
return (... - args);
}
int main()
{
cout << difference(5, 2, 1); // "2" (5-2-1)
}
```

## 概念

概念是一组命名的约束，用于限制哪些模板参数可以与模板一起使用。它们是在 C++20 中引入的，允许在编译时对模板参数进行类型检查。以下示例定义了一个名为 MyIntegral 的概念，它要求类型可转换为整数类型。这里使用的 `is_integral_v` 类模板是标准库的一部分，如果 T 是整数类型，则其计算结果为 true。

```
#include 
#include 
// 概念声明
template 
concept MyIntegral = std::is_integral_v;
```

此概念可用于约束模板参数，例如用于以下函数模板。任何用于初始化此函数模板的模板参数都必须满足该概念的要求，否则编译将失败。

```
template
bool is_positive(T a)
{
return a > 0;
}
int main()
{
is_positive(5); // 正确，int 满足 MyIntegral
is_positive("Hi"); // 错误，string 不满足 MyIntegral
}
```

标准库包含许多预定义的概念，应尽可能优先使用它们，而不是用户自定义的概念。在此示例中，标准概念 `std::integral` 执行与“MyIntegral”相同的功能，因此前面的函数模板可以重新定义如下。

```
#include 
template
bool is_positive(T a)
{
return a > 0;
}
```

有两种方式来表达一个概念。第一种方式是条件表达式的形式，这是前面为整数概念定义时使用的形式。以下示例使用了整数概念，并添加了第二个约束，以确保类型是有符号的而非无符号的。请注意，此约束利用了以下事实：使用负值构造无符号类型会返回一个正值，因为无符号类型无法表示负值。

```
template 
concept Signed_Integral = std::integral && T{-1} < T{0};
```

定义概念的第二种方式是使用 requires 子句。该子句定义待测试类型的对象，然后列出一个或多个约束。每个约束由花括号内的表达式后跟预期的返回类型组成。如果所有约束都为真，编译器将允许该类型。例如，以下概念声明该类型必须同时实现等于和不等于运算符，并且这些操作的结果必须可转换为 bool 类型。

```
template
concept Equal = requires(T a, T b)
{
{ a == b } -> bool;
{ a != b } -> bool;
};
template
bool areEqual(T x, T y)
{
return x == y;
}
int main()
{
areEqual(1, 1); // true
}
```



## 缩写函数模板

从 C++20 开始，可以使用 `auto` 占位符类型来缩写函数模板。当 `auto` 出现在参数列表中时，该函数会自动成为一个函数模板，并且 `auto` 参数会成为其模板参数。对此类函数应用概念的方法是在参数列表中的类型前添加概念名称。请注意，Visual Studio 2019 版本 16.3 不支持缩写函数模板。

```
#include 
bool is_positive(std::integral auto a)
{
return a > 0;
}
int main()
{
is_positive(2); // 调用 int 版本
is_positive(3L); // 调用 long 版本
}
```

## 模板 Lambda 表达式

C++14 引入了泛型 lambda 表达式，这意味着声明为 `auto` 的参数会成为模板参数。以下示例定义了一个泛型 lambda，它返回一个 vector 的大小。

```
#include 
#include 
using namespace std;
int main()
{
vector v { 1, 2, 3 };
auto get_size = [](const auto& v) { return size(v); };
cout << get_size(v); // 3
}
```

最好能将此 lambda 限制为仅适用于 vector 类型。C++20 通过允许在 lambda 中完全使用模板参数来添加此功能。

```
auto get_size = [](vector const& v) { return size(v); };
```

