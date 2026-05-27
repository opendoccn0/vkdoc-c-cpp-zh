# 11. 函数
函数是可重用的代码块，只有在被调用时才会执行。

## 定义函数
可以通过输入 `void` 后跟函数名、一对圆括号和一个代码块来创建函数。`void` 关键字意味着该函数不会返回值。函数的命名约定与变量相同——使用描述性名称，除第一个单词外，每个单词的首字母大写。

```
void myFunction()
{
cout << "Hello World";
}
```

## 调用函数
上述函数在被调用时，会简单地打印出一条文本消息。要从主函数中调用它，需要指定函数名后跟一对圆括号。

```
int main()
{
myFunction(); // "Hello World"
}
```

## 函数参数
函数名后面的圆括号用于向函数传递参数。为此，你首先必须以逗号分隔列表的形式，在函数声明中添加相应的参数。

```
void myFunction(string a, string b)
{
cout << a + " " + b;
}
```

一个函数可以定义为接受任意数量的参数，并且这些参数可以是任何数据类型。只需确保调用函数时使用相同类型和数量的参数即可。

```
myFunction("Hello", "World"); // "Hello World"
```

准确地说，参数出现在函数定义中，而实参出现在函数调用中。不过，这两个术语有时可以互换使用。

## 默认参数值
可以通过在参数列表中为参数赋值来指定其默认值。

```
void myFunction(string a, string b = "Earth")
{
cout << a + " " + b;
}
```

这样，如果在调用函数时未指定该参数，则会使用默认值。要使此功能生效，带有默认值的参数必须位于不带默认值的参数的右侧。

```
myFunction("Hello"); // "Hello Earth"
```

## 函数重载
C++ 中的函数可以使用不同的参数多次定义。这是一个称为函数重载的强大特性，它允许一个函数处理多种类型的参数，而无需程序员使用一个能感知这些类型的函数。

```
void myFunction(string a, string b) { cout << a+" "+b; }
void myFunction(string a) { cout << a; }
void myFunction(int a) { cout << a; }
```

## Return 语句
函数可以返回一个值。此时，`void` 关键字会被替换为函数将要返回的数据类型，并且在函数体中添加 `return` 关键字，后跟一个指定返回类型的参数。

```
int getSum(int a, int b)
{
return a + b;
}
```

`Return` 是一个跳转语句，它会导致函数退出，并将指定的值返回给调用函数的地方。例如，由于前面定义的函数求值结果为整数，因此可以将其作为参数传递给输出流。

```
cout << getSum(5, 10); // "15"
```

`return` 语句也可以在 `void` 函数中使用，以便在到达结束块之前退出。

```
void dummy() { return; }
```

请注意，虽然主函数被设置为返回整数类型，但它不必显式返回值。这是因为编译器会自动在主函数的末尾添加一条 `return 0` 语句。

```
int main() { return 0; }
```

## 前向声明
在 C++ 中需要记住的一个重要点是，函数必须先声明才能被调用。这并不意味着函数必须在调用之前实现。它只意味着需要在源文件的开头指定函数的头部，以便编译器知道该函数存在。这种前向声明被称为原型。

```
void myFunction(int a); // 原型
int main()
{
myFunction(0);
}
void myFunction(int a) {}
```

原型中的参数名称不必包含在内。只需指定数据类型即可。

```
void myFunction(int);
```

## 按值传递
在 C++ 中，基本数据类型和对象数据类型的变量默认都是按值传递的。这意味着只有值或对象的副本被传递给函数。因此，以任何方式修改参数都不会影响原始变量，并且传递大型对象会很慢。

```
#include 
#include 
using namespace std;
void change(int i) { i = 10; }
void change(string s) { s = "Hello World"; }
int main()
{
int x = 0; // 值类型
change(x); // 传递值
cout << x; // "0"
string y = ""; // 引用类型
change(y); // 传递对象副本
cout << y; // ""
}
```

## 按引用传递
或者，要按引用传递变量，只需在函数定义的参数名称前添加一个 `&` 符号。当参数按引用传递时，基本数据类型和对象数据类型都可以被修改或替换，并且这些更改会影响原始变量。

```
void change(int& i) { i = 10; }
int main()
{
int x = 0; // 值类型
change(x); // 传递引用
cout << x; // "10"
}
```

## 按地址传递
作为按引用传递的替代方案，参数也可以使用指针按地址传递。这种传递技术与按引用传递的目的相同，但使用的是指针语法。

```
void change(int* i) { *i = 10; }
int main()
{
int x = 0;  // 值类型
change(&x); // 传递地址
cout << x;  // 10
}
```

## 按值、引用或地址返回
除了按值、引用或地址传递变量外，变量也可以按这些方式之一返回。最常见的是，函数按值返回，在这种情况下，会将值的副本返回给调用者。

```
int byVal(int i) { return i + 1; }
int main()
{
int a = 10;
cout << byVal(a); // "11"
}
```

要改为按引用返回，需要在函数返回类型后放置一个 `&` 符号。然后，函数必须返回一个变量，并且不能返回表达式或字面量（按值返回时可以这样做）。返回的变量绝不能是局部变量，因为当函数结束时，这些变量的内存会被释放。相反，按引用返回通常用于返回一个也已通过引用传递给函数的参数。

```
int& byRef(int& i) { return i; }
int main()
{
int a = 10;
cout << byRef(a); // "10"
}
```

要按地址返回，需要在函数返回类型后附加解引用运算符。这种返回技术与按引用返回有相同的两个限制——必须返回变量的地址，并且返回的变量不能是函数的局部变量。

```
int* byAdr(int* i) { return i; }
int main()
{
int a = 10;
cout << *byAdr(&a); // "10"
}
```

## 内联函数
使用函数时需要注意的一点是，每次调用函数都会产生微小的性能开销。为了消除这种开销，你可以建议编译器使用 `inline` 函数修饰符，将对特定函数的调用进行内联展开。此关键字最适合用于在循环内部调用的小型函数。它不应被用于较大的函数，因为内联这些函数会严重增加代码体积，反而会降低性能。

```
inline int myInc(int i) { return i++; }
```

请注意，`inline` 关键字只是一个建议。编译器在尝试优化代码时，可能会选择忽略此建议，也可能会内联那些没有 `inline` 修饰符的函数。

## Auto 与 Decltype
C++11 引入了两个新关键字：`auto` 和 `decltype`。这两个关键字都用于在编译期间进行类型推导。`auto` 关键字充当类型的占位符，并指示编译器根据变量的初始化器自动推导其类型。

```
auto i = 5;     // int
auto d = 3.14;  // double
auto b = false; // bool
```

`auto` 会推导为初始化器的核心类型，这意味着任何引用和常量说明符都会被丢弃。

```
int& iRef = i;
auto myAuto = iRef; // int
```

被丢弃的说明符可以根据需要手动重新应用。这里的 `&` 符号创建了一个常规的（左值）引用。

```
auto& myRef = iRef; // int&
```

或者，也可以使用两个 `&` 符号。这通常表示一个右值引用，但在 `auto` 的情况下，它会使编译器根据给定的初始化器自动推导出右值引用或左值引用。

```
int i = 1;
auto&& a = i; // int& (左值引用)
auto&& b = 2; // int&& (右值引用)
```

`auto` 说明符可以用于任何声明并初始化变量的地方。例如，下面 `for` 循环迭代器的类型被设置为 `auto`，因为编译器可以轻松推导出该类型。

```
#include 
using namespace std;
// ...
vector myVector { 1, 2, 3 };
for (auto& x : myVector) { cout << x; } // "123"
```

在 C++11 之前，没有基于范围的 `for` 循环或 `auto` 说明符。遍历一个 `vector` 需要使用下面这种更冗长的语法。

```
for(vector::size_type i = 0; i != myVector.size(); i++) {
cout << myVector[i]; // "123"
}
```

`decltype` 说明符的工作方式类似于 `auto`，不同之处在于它会推导出给定表达式的确切声明类型，包括引用。该表达式在括号中指定。

```
decltype(3) b = 3; // int&&
```

在 C++14 中，`auto` 可以用作 `decltype` 的表达式。然后，关键字 `auto` 会被初始化表达式替换，从而允许推导出初始化器的确切类型。

```
decltype(auto) = 3; // int&&
```

当有初始化器可用时，使用 `auto` 通常是更简单的选择。`decltype` 主要用于转发函数返回类型，而无需考虑它是引用类型还是值类型。

```
decltype(5) getFive() { return 5; } // int
```

C++11 添加了尾随返回类型语法，允许在参数列表之后，箭头运算符（`->`）之后指定函数的返回值。这使得在使用 `decltype` 推导返回类型时可以使用参数。在 C++11 中，在此上下文中使用 `auto` 仅表示正在使用尾随返回类型语法。

```
auto getValue(int x) -> decltype(x) { return x; } // int
```

在 C++14 中增加了使用 `auto` 进行返回类型推导的能力。这使得可以直接从 `return` 语句推导出核心返回类型。

```
auto getValue(int x) { return x; } // int
```

此外，`auto` 可以与 `decltype` 结合使用，以遵循 `decltype` 的规则推导出确切类型。

```
decltype(auto) getRef(int& x) { return x; } // int&
```

类型推导的主要用途是减少代码的冗长性并提高可读性，特别是在声明复杂类型时，这些类型要么难以知晓，要么难以编写。请记住，在现代化的 IDE 中，你可以将鼠标悬停在变量上以检查其类型，即使该类型已被自动推导。

## 返回多个值
从函数返回多个值的一种便捷方式是使用元组（`tuple`）。元组是将不同类型的元素打包到单个对象中的对象。

```
#include 
#include 
using namespace std;
tuple getTuple()
{
return tuple(5, 1.2, 'b');
}
```

可以使用 `auto` 关键字和 `std::make_tuple` 函数来简化该函数。此函数会根据提供的参数自动推导类型并返回一个元组。

```
auto getTuple()
{
return make_tuple(5, 1.2, 'b');
}
```

可以使用 `std::get` 函数提取单个元组元素。尖括号 `(<>`) 用于指定要检索的元素的索引。这是有意为之的，因为通常与元素检索操作关联的方括号（`[]`）会让人感觉可以高效访问任意元素，而 `std::get` 并非如此。

```
int main()
{
auto mytuple = getTuple();
cout << get<0>(mytuple); // "5"
}
```

另一种解包元组的方法是使用 `std::tie` 函数，它会将一个或多个元组元素绑定到提供的参数。可以使用 `std::ignore` 占位符来跳过元组的某些元素。

```
int main()
{
int i;
double d;
// 将元组解包到变量中
tie(i, d, ignore) = getTuple();
cout << i << " " << d; // "5 1.2"
}
```

C++17 中添加了一个名为结构化绑定（structured bindings）的特性，为打包和解包类似元组的对象提供了特殊的语言支持。随着这一特性的引入，`std::make_tuple` 函数可以被花括号括起来的列表所替代。

```
tuple getTuple()
{
return { 5, 1.2, 'b' };
}
```

解包元素也同样得到了简化，不再需要 `std::tie` 函数。请注意，变量现在是自动声明的。

```
int main()
{
auto [i, d, c] = getTuple();
cout << i; // "5"
}
```

## Lambda 函数
C++11 增加了创建 `lambda` 函数的能力，这是一种未命名的函数对象。它提供了一种紧凑的方式，可以在使用点定义函数，而无需在别处创建命名函数。下面的示例创建了一个 `lambda`，它接受两个 `int` 参数并返回它们的和。

```
auto sum = [](int x, int y) -> int
{
return x + y;
};
cout << sum(2, 3); // "5"
```

如果编译器能从 `lambda` 中推导出返回值，则返回类型是可选的。在 C++11 中，这要求 `lambda` 只包含一个 `return` 语句，而 C++14 将返回类型推导扩展到了任何 `lambda` 函数。注意，当省略返回类型时，箭头运算符（`->`）也会被省略。

```
auto sum = [](int x, int y) { return x + y; };
```

C++11 要求 `lambda` 参数使用具体类型声明。这一要求在 C++14 中放宽了，允许 `lambda` 使用 `auto` 类型推导。

```
auto sum = [](auto x, auto y) { return x + y; };
```

`Lambda` 通常用于指定仅被引用一次的简单函数，通常是将函数对象作为参数传递给另一个函数。这可以通过使用具有匹配参数列表和返回类型的函数包装器来实现，如下例所示。

```
#include 
#include 
using namespace std;
void call(int arg, function func) {
func(arg);
}
int main() {
auto printSquare = [](int x) { cout << x*x; };
call(2, printSquare); // "4"
}
```

所有 `lambda` 都以一组方括号开始，称为捕获子句。该子句指定了可以在 `lambda` 主体内使用的来自周围作用域的变量。这有效地向 `lambda` 传递了额外的参数，而无需在函数包装器的参数列表中指定这些参数。因此，前面的示例可以重写为以下方式。

```
void call(function func) { func(); }
int main() {
int i = 2;
auto printSquare = [i]() { cout << i*i; };
call(printSquare); // "4"
}
```

这里的变量是按值捕获的，因此在 `lambda` 内部使用了一个副本。变量也可以通过熟悉的取地址符前缀按引用捕获。注意，这里的 `lambda` 是在同一个语句中定义和调用的。

```
int a = 1;
[&a](int x) { a += x; }(2);
cout << a; // "3"
```

可以指定默认捕获模式，以指示如何捕获 `lambda` 内部使用的任何未指定变量。`[=]` 表示此类变量按值捕获，`[&]` 表示按引用捕获。按值捕获的变量通常是常量，但可以使用 `mutable` 说明符来允许修改此类变量。

```
int a = 1, b = 1;
[&, b]() mutable { b++; a += b; }();
cout << a << b; // "31"
```

从 C++14 开始，变量也可以在捕获子句内部初始化。如果外部作用域中没有同名的变量，则会创建该变量，并且其类型会被推导，就像使用 `auto` 声明一样。

```
int a = 1;
[&, b = 2]() { a += b; }();
cout << a; // "3"
```