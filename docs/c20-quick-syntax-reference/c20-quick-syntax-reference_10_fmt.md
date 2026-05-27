# 11. 函数

函数是可重用的代码块，只有在被调用时才会执行。

## 定义函数

可以通过输入 `void` 后跟函数名、一对圆括号和一个代码块来创建函数。`void` 关键字意味着该函数不会返回值。函数的一个常见命名约定是与变量命名方式相同——一个描述性的名称，除了第一个单词外，每个单词的首字母大写。

```cpp
#include <iostream>
using namespace std;
void myFunction()
{
    cout << "Hello World";
}
```

## 调用函数

前面的函数在被调用时，只会打印出一条文本消息。要从 main 函数中调用它，需要指定函数名后跟一对圆括号。

```cpp
int main()
{
    myFunction(); // "Hello World"
}
```

## 函数参数

函数名后面的圆括号用于向函数传递参数。要做到这一点，你必须首先以逗号分隔列表的形式，将相应的参数添加到函数声明中。

```cpp
void myFunction(string a, string b)
{
    cout << a << " " << b;
}
```

一个函数可以定义为接受任意数量的参数，并且这些参数可以具有任何数据类型。只需确保调用函数时使用相同类型和数量的参数即可。

```cpp
myFunction("Hello", "World"); // "Hello World"
```

准确地说，`形参`出现在函数定义中，而`实参`出现在函数调用中。然而，这两个术语有时会被错误地使用。

## 默认参数值

可以通过在参数列表中为参数赋值来指定默认值。

```cpp
void myFunction(string a, string b = "Earth")
{
    cout << a << " " << b;
}
```

然后，如果在调用函数时未指定该参数，则将使用默认值。为了使这正常工作，重要的是带有默认值的参数必须位于没有默认值的参数的右侧。

```cpp
myFunction("Hello"); // "Hello Earth"
```

## 函数重载

C++ 中的函数可以使用不同的参数多次定义。这是一个称为`函数重载`的强大特性，它允许一个函数处理各种参数，而程序员无需意识到使用了不同的函数。

```cpp
void myFunction(string a, string b) { cout << a << " " << b; }
void myFunction(string a) { cout << a; }
void myFunction(int a) { cout << a; }
```

## Return 语句

函数可以返回一个值。此时，`void` 关键字被替换为函数将要返回的数据类型，并且必须在函数体中添加 `return` 关键字，后跟一个指定返回类型的参数。请记住，函数中的所有分支都必须返回一个值。

```cpp
int getSum(int a, int b)
{
    return a + b;
}
```

`Return` 是一个跳转语句，它会导致函数退出并将指定的值返回到调用函数的地方。例如，先前定义的函数可以与输出流一起使用，因为该函数求值结果为整数。

```cpp
cout << getSum(5, 10); // "15"
```

`return` 语句也可以在 `void` 函数中使用，以便在到达函数块末尾之前退出。

```cpp
void dummy() { return; }
```

请注意，尽管 `main` 函数被设置为返回整数类型，但它不必显式返回值。这是因为编译器会自动在 `main` 函数的末尾添加一个 `return 0` 语句。

```cpp
int main() { return 0; }
```

## 前向声明

在 C++ 中需要记住的一个重要点是，函数必须先声明才能被调用。这并不意味着函数必须在被调用之前实现。它只意味着需要在源文件的开头指定函数的头部，以便编译器知道该函数存在。这种前向声明被称为`原型`。

```cpp
void myFunction(int a); // 原型
int main()
{
    myFunction(0);
}
void myFunction(int a) {} // 定义
```

原型中的参数名称不必包含在内。只需指定数据类型即可。然而，包含名称可以作为一种文档，并且它们也会显示在 IntelliSense 中，因此包含它们是一个好习惯。

```cpp
void myFunction(int);
```

## 按值传递

在 C++ 中，原始数据类型和对象数据类型的变量默认都是按值传递的。这意味着只有值或对象的副本被传递给函数。因此，以任何方式修改参数都不会影响原始变量，并且传递大型对象会很慢。

```cpp
#include <iostream>
#include <vector>
using namespace std;
void change(int i) { i = 10; }
void change(vector<int> a) { a.at(0) = 5; }
int main()
{
    int x = 0; // 值类型
    change(x); // 传递 x 的副本
    cout << x; // "0"
    vector<int> v { 3 }; // 引用类型
    change(v); // 传递对象副本
    cout << v.at(0); // "3"
}
```

## 按引用传递

或者，要按引用传递变量，你只需在函数定义的参数名称前添加一个 `&` 符号。当参数按引用传递时，原始数据类型和对象数据类型都可以被修改，并且这些修改会影响原始变量。

```cpp
void change(int& i) { i = 10; }
int main()
{
    int x = 0; // 值类型
    change(x); // 传递引用
    cout << x; // "10"
}
```

## 按地址传递

作为按引用传递的替代方案，参数也可以通过指针按地址传递。这种传递技术与按引用传递的目的相同，但使用的是指针语法。

```cpp
void change(int* i) { *i = 10; }
int main()
{
    int x = 0;  // 值类型
    change(&x); // 传递地址
    cout << x;  // 10
}
```

一个区别在于，指针可以为空，而引用则不能。因此，如果函数不应允许空参数，则最好使用按引用传递。

## 按值、引用或地址返回

除了按值、引用或地址传递变量外，变量也可以按这些方式之一返回。通常，函数按值返回，此时会将值的副本返回给调用者。

```cpp
int byVal(int i) { return i + 1; }
int main()
{
    int a = 10;
    cout << byVal(a); // "11"
}
```

若要改为按引用返回，则在函数返回类型后放置一个与号。该函数随后必须返回一个变量，并且不能返回表达式或字面量（按值返回时可以这样做）。返回的变量绝不能是局部变量，因为这些变量的内存在函数结束时会被释放。相反，按引用返回通常用于返回一个也已通过引用传递给函数的参数。

```cpp
int& byRef(int& i) { return i; }
int main()
{
    int a = 10;
    cout << byRef(a); // "10"
}
```

若要按地址返回，则在函数返回类型后附加解引用运算符（`*`）。这种返回技术与按引用返回具有相同的两个限制——必须返回变量的地址，并且返回的变量不能是函数的局部变量。

```cpp
int* byAdr(int* i) { return i; }
int main()
{
    int a = 10;
    cout << *byAdr(&a); // "10"
}
```

如果函数返回一个指针，可能不清楚该函数是否动态分配了某些内存，以及应在何处释放这些内存。因此，最好改为按引用返回，或使用智能指针（将在后续章节中介绍）。

## 内联函数

使用函数时需要记住的一点是，每次调用函数时都会产生微小的性能开销。为了可能消除这种开销，你可以通过使用 `inline` 函数修饰符，建议编译器内联对特定函数的调用。此关键字最适合在循环内部调用的小型函数。它不应在较大的函数上使用，因为内联这些函数可能会严重增加代码体积，反而会降低性能。

```cpp
inline int myInc(int i) { return ++i; }
```

请注意，`inline` 关键字只是一个建议。编译器在尝试优化代码时，可能会选择忽略此建议，并且也可能内联那些没有 `inline` 修饰符的函数。现代编译器非常擅长自动确定哪些函数应该内联。

## Auto 和 Decltype

C++11 引入了两个关键字：`auto` 和 `decltype`。这两个关键字都用于编译期间的类型推导。`auto` 关键字充当类型的占位符，并指示编译器根据变量的初始化器自动推导其类型。

```cpp
auto i = 5;     // int
auto d = 3.14;  // double
auto b = false; // bool
```

`auto` 关键字会转换为初始化器的核心类型，这意味着任何引用和常量说明符都会被丢弃。

```cpp
const int& iRef = i;
auto myAuto = iRef; // int
```

可以根据需要手动重新应用被丢弃的说明符。此处的与号创建了一个常规（`左值`）引用。

```cpp
const auto& myRef = iRef; // const int&
```

或者，可以使用两个与号。这通常表示一个`右值`引用，但在 `auto` 的情况下，它使编译器根据给定的初始化器自动推导出是`右值`引用还是`左值`引用。

```cpp
int i = 1;
auto&& a = i; // int& (左值引用)
auto&& b = 2; // int&& (右值引用)
```

`auto` 说明符可用于任何声明并初始化变量的地方。例如，以下 `for` 循环迭代器的类型被设置为 `auto`，因为编译器可以轻松推导出类型。请注意，迭代器被指定为引用。这提供了更好的性能，因为它可以防止在遍历可能很大的对象的元素时进行复制。

```cpp
#include <vector>
#include <iostream>
using namespace std;
// ...
vector<int> myVector { 1, 2, 3 };
for (auto& x : myVector) { cout << x; } // "123"
```

在 C++11 之前，没有基于范围的 `for` 循环或 `auto` 说明符。遍历 vector 需要更冗长的语法，例如这里所示的语法。

```cpp
for(vector<int>::size_type i = 0; i != myVector.size(); i++) {
    cout << myVector[i]; // "123"
}
```

`decltype` 说明符的工作方式类似于 `auto`，不同之处在于它推导出给定表达式的确切声明类型，包括引用。此表达式在括号中指定。

```cpp
int i = 1;
int& myRef = i;
auto a = myRef; // int
decltype(myRef) b = myRef; // int&
```

在 C++14 中，`auto` 可以用作 `decltype` 的表达式。然后，关键字 `auto` 被初始化表达式替换，从而允许推导出初始化器的确切类型。

```cpp
decltype(auto) c = myRef; // int&
```

当有初始化器可用时，使用 `auto` 通常是更简单的选择。`decltype` 主要用于转发函数返回类型，而无需考虑它是引用类型还是值类型。

```cpp
decltype(5) getFive() { return 5; } // int
```

C++11 添加了尾随返回类型语法，允许在参数列表之后、箭头（`->`）之后指定函数的返回值。这使得在推导返回类型时可以使用 `decltype` 和参数。在此上下文中使用 `auto` 仅表示正在使用尾随返回类型语法。

```cpp
auto getValue(int x) -> decltype(x) { return x; } // int
```

在 C++14 中添加了使用 `auto` 进行返回类型推导的能力。这使得核心返回类型可以直接从 `return` 语句中推导出来。

```cpp
auto getValue(int x) { return x; } // int
```

此外，`auto` 可以与 `decltype` 一起使用，以遵循 `decltype` 的规则推导确切类型。这在模板的泛型编程上下文中特别有用，因为存在直到运行时才知道的类型。

```cpp
decltype(auto) getRef(int& x) { return x; } // int&
```

类型推导的主要用途是减少代码的冗长性并提高可读性，特别是在声明复杂类型时，这些类型要么难以知晓，要么难以书写。请记住，在现代 IDE 中，你可以将鼠标悬停在变量上以检查其类型，即使该类型已自动推导出来。

## 返回多个值

从函数返回多个值的一种便捷方式是使用元组（`tuple`）。元组是一种将不同类型元素打包到单个对象中的对象。

```cpp
#include <tuple>
#include <iostream>
using namespace std;
tuple<int, double, char> getTuple()
{
    return tuple<int, double, char>(5, 1.2, 'b');
}
```

可以使用 `auto` 关键字和 `std::make_tuple` 函数来简化该函数。此函数会根据提供的参数自动推导类型并返回一个元组。

```cpp
auto getTuple()
{
    return make_tuple(5, 1.2, 'b');
}
```

可以使用 `std::get` 函数提取单个元组元素。尖括号 `(<>`) 用于指定要检索元素的索引。或者，如果某个类型在元组中只出现一次，也可以使用该类型名称来检索元素。

```cpp
int main()
{
    auto mytuple = getTuple();
    cout << get<0>(mytuple); // "5"
    get<2>(mytuple); // "b"
}
```

另一种解包元组的方法是使用 `std::tie` 函数，它会将一个或多个元组元素绑定到提供的参数。可以使用 `std::ignore` 占位符来跳过元组中的某些元素。

```cpp
int main()
{
    int i;
    double d;
    // 将元组解包到变量中
    tie(i, d, ignore) = getTuple();
    cout << i << " " << d; // "5 1.2"
}
```

C++17 中增加了一项名为`结构化绑定`的特性，为打包和解包类元组对象提供了特殊的语言支持。引入此特性后，`std::make_tuple` 函数可以被替换为以下更简洁的代码。

```cpp
auto getTuple()
{
    return tuple(5, 1.2, 'b');
}
```

解包元素也同样简化了，不再需要 `std::tie` 函数。请注意，变量是自动声明的。

```cpp
int main()
{
    auto [i, d, c] = getTuple();
    cout << i; // "5"
}
```

## Lambda 函数

C++11 增加了创建 lambda 函数的能力，这是一种未命名的函数对象。这提供了一种紧凑的方式，可以在使用点定义函数，而无需在其他地方创建命名函数或函数对象。以下示例创建了一个 lambda，它接受两个 `int` 参数并返回它们的和。

```cpp
auto sum = [](int x, int y) -> int
{
    return x + y;
};
cout << sum(2, 3); // "5"
```

如果编译器能从 lambda 推导出返回值，则返回类型是可选的。在 C++11 中，这要求 lambda 只包含一个返回语句，而 C++14 则将返回类型推导扩展到了任何 lambda 函数。请注意，省略返回类型时，箭头（`->`）也要一并省略。

```cpp
auto sum = [](int x, int y) { return x + y; };
```

C++11 要求 lambda 参数使用具体类型声明。这一要求在 C++14 中放宽了，允许 lambda 使用 `auto` 类型推导。这些被称为泛型 lambda 表达式。

```cpp
auto sum = [](auto x, auto y) { return x + y; };
```

Lambda 通常用于指定仅被引用一次的简单函数，通常是将函数对象作为参数传递给另一个函数。这可以通过使用具有匹配参数列表和返回类型的函数包装器来实现，如下例所示。

```cpp
#include <iostream>
#include <functional>
using namespace std;
void call(int arg, function<void(int)> func) {
    func(arg);
}
int main() {
    auto printSquare = [](int x) { cout << x*x; };
    call(2, printSquare); // "4"
}
```

所有 lambda 都以一组方括号开始，称为*捕获子句*。此子句指定可以在 lambda 体内使用的来自周围作用域的变量。这有效地向 lambda 传递了额外的参数，而无需在函数包装器的参数列表中指定这些参数。因此，前面的例子可以重写为以下方式。

```cpp
void call(function<void()> func) { func(); }
int main() {
    int i = 2;
    auto printSquare = [i]() { cout << i*i; };
    call(printSquare); // "4"
}
```

这里的变量是按值捕获的，因此在 lambda 内部使用的是其副本。变量也可以通过熟悉的取地址符前缀按引用捕获。请注意，这里的 lambda 是在同一个语句中定义和调用的。

```cpp
int a = 1;
&a { a += x; }(2);
cout << a; // "3"
```

可以在捕获子句的开头指定默认捕获模式，以指示如何捕获 lambda 内部使用的任何未指定变量。`[=]` 表示此类变量按值捕获，`[&]` 表示按引用捕获。按值捕获的变量通常是常量，但可以使用 `mutable` 说明符来允许修改此类变量。

```cpp
int a = 1, b = 1;
[&, b]() mutable { b++; a += b; }();
cout << a << b; // "31"
```

从 C++14 开始，变量也可以在 lambda 捕获子句内初始化。此类变量的类型将被推导，就像使用 `auto` 声明一样。请注意，如果捕获子句后的参数列表为空且未使用 `mutable` 说明符，则可以省略该参数列表，如此处所示。

```cpp
int a = 1;
[&, b = 2] { a += b; }();
cout << a; // "3"
```

不捕获任何变量的 lambda 称为无状态 lambda。C++20 增加了使无状态 lambda 可默认构造和可赋值的能力，使得以下示例有效。

```cpp
auto x = [] { return 3; };
// 默认构造相同类型的新 lambda
decltype(x) y;  // 在 C++20 中有效
// 复制 lambda
auto copy = x;
// 将副本赋值给 x，因为它们类型相同
x = copy; // 在 C++20 中有效
```

C++20 引入的另一个特性是能够在未求值上下文中使用 lambda，最值得注意的是作为 `decltype` 说明符的表达式。

```cpp
// 默认构造内联 lambda
decltype([]{ return 3; }) a; // 在 C++20 中有效
```