# 18. 枚举类型

枚举是一种用户定义的类型，由固定列表的命名常量组成。在以下示例中，枚举类型称为 `Color`，它包含三个常量：`red`、`green` 和 `blue`。

```cpp
enum class Color { red, green, blue };
```

`Color` 类型可用于创建可以保存这些常量值之一的变量。枚举类常量必须像这样以枚举名称作为前缀。

```cpp
int main()
{
Color c = Color::red;
}
```

## 枚举示例

`switch` 语句提供了一个很好的例子，说明枚举何时有用。与使用普通常量相比，枚举的优势在于它允许程序员明确指定变量应允许包含哪些值。

```cpp
switch(c)
{
case Color::red:   break;
case Color::green: break;
case Color::blue:  break;
}
```

## 枚举常量值

通常，无需知道常量所代表的底层值，但在某些情况下，这可能会很有用。默认情况下，枚举列表中的第一个常量的值为零，并且每个后续常量都比前一个常量高一。

```cpp
enum class Color
{
red,   // 0
green, // 1
blue   // 2
};
```

可以通过为常量赋值来覆盖这些默认值。这些值可以是计算出来的，并且不必是唯一的。未赋值的常量将比前一个已赋值的枚举值高一。

```cpp
enum class Color
{
red = 5, // 5
green = red, // 5
blue  = green + 2, // 7
yellow // 8
};
```

## 枚举作用域

枚举并非必须在全局范围内声明。它也可以作为类成员放置在类内部，或作为局部变量放置在函数内部。

```cpp
class MyClass
{
enum class Color { red, green, blue };
};
void myFunction()
{
enum class Color { red, green, blue };
}
```

## 弱类型枚举

前面描述的 `enum class` 类型是在 C++11 中引入的，旨在提供一种比从 C 继承的弱类型枚举更安全的替代方案。这种传统枚举的定义方式与 `enum class` 相同，但无需使用 `class` 关键字。

```cpp
// 弱类型枚举
enum Speed
{
fast,
normal,
slow
};
```

对于这种弱类型枚举，指定的常量不属于枚举名称的作用域。因此，即使不通过枚举名称限定，也可以引用此类枚举常量。

```cpp
Speed s1 = fast;
Speed s2 = Speed::normal;
```

建议优先使用枚举类而非弱类型枚举，因为枚举类具有类型安全性，并且其常量作用域限定在枚举名称内。由于枚举类是强类型的，它们不会隐式转换为整数类型。

```cpp
// 弱类型枚举
enum Speed { fast, normal, slow };
Speed s = fast;
if (s == fast) {} // 正确
if (s == 0) {} // 正确
// 强类型枚举
enum class Color { red, green, blue };
Color c = Color::red;
if (c == Color::red) {} // 正确
if (c == 0) {} // 错误
```

C++20 增加了通过 `using` 语句将枚举类导入局部作用域的能力。这通过在特定作用域内使枚举类成员像常规枚举成员一样可访问，避免了不必要的枚举类名称重复。注意不要将枚举导入到过大的作用域中，否则会失去使用强类型枚举的主要优势。

```cpp
#include <iostream>
using namespace std;
enum class Color { red, green, blue };
void colorPrint(Color c)
{
// 将枚举成员导入局部作用域
using enum Color;
switch (c)
{
case red: cout << "red";
case green: cout << "green";
case blue: cout << "blue";
}
}
```

## 枚举常量类型

常规枚举的底层整数类型并非由标准定义，可能因实现而异。相比之下，枚举类默认始终使用 `int` 类型。对于这两种枚举类型，都可以将类型覆盖为其他整数类型，如下例所示。

```cpp
// 常量类型设置为 unsigned short 的枚举
enum class MyEnum : unsigned short {};
```