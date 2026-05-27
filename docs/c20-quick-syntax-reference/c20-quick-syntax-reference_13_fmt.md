# 14. 继承

继承允许一个类获取另一个类的成员。在以下示例中，`Square` 继承自 `Rectangle`。这是在类名之后通过使用冒号后跟 `public` 关键字和要继承的类的名称来指定的。

```cpp
class Rectangle
{
public:
int x, y;
int getArea() { return x * y; }
};
class Square : public Rectangle {};
```

这里 `Rectangle` 成为 `Square` 的基类，而 `Square` 则成为 `Rectangle` 的派生类。除了自己的成员之外，`Square` 还获得了 `Rectangle` 中所有可访问的成员，但它的构造函数和析构函数除外。

## 向上转型

对象可以向上转型为其基类，因为它包含基类所包含的一切。向上转型是通过将对象分配给其基类类型的引用或指针来执行的。在以下示例中，`Square` 对象被向上转型为 `Rectangle`。当使用 `Rectangle` 的接口时，`Square` 对象将被视为 `Rectangle`，因此只能访问 `Rectangle` 的成员。

```cpp
Square s;
Rectangle& r = s;  // 引用向上转型
Rectangle* p = &s; // 指针向上转型
```

派生类可以在任何期望基类的地方使用。例如，`Square` 对象可以作为参数传递给期望 `Rectangle` 对象的函数。派生对象随后将隐式向上转型为其基类型。

```cpp
void setXY(Rectangle& r)
{
r.x = 2;
r.y = 3;
}
int main()
{
Square s;
setXY(s);
}
```

## 向下转型

指向 `Square` 对象的 `Rectangle` 引用或指针可以向下转型回 `Square` 对象。此向下转型必须显式进行，因为将实际的 `Rectangle` 向下转型为 `Square` 是不允许的，并且可能在运行时导致程序崩溃。

```cpp
Square& a = static_cast(r); // 引用向下转型
Square* b = static_cast(p); // 指针向下转型
```

## 构造函数继承

为了确保基类中的字段被正确初始化，在创建派生类对象时，会自动调用基类的无参构造函数。

```cpp
#include <iostream>
using namespace std;
class B1
{
public:
int x;
B1() : x(5) {}
};
class D1 : public B1 {};
int main()
{
D1 d; // 调用 D1 和 B1 的无参构造函数
cout << d.x; // "5"
}
```

如果基类中没有默认构造函数，则派生类必须调用一个合适的基类构造函数。对基类构造函数的调用可以通过将其放置在派生类构造函数的初始化列表中，从派生类构造函数中显式进行。这允许将参数传递给基类构造函数。

```cpp
class B2
{
public:
int x;
B2(int a) : x(a) {}
};
class D2 : public B2
{
public:
D2(int i) : B2(i) {} // 调用基类构造函数
};
```

此处的另一种解决方案是继承构造函数。从 C++11 开始，可以通过 `using` 语句来实现。

```cpp
class D2 : public B2
{
public:
using B2::B2; // 继承 B2 的所有构造函数
int y { 0 };
};
int main()
{
D2 d(3); // 调用继承的 B2 构造函数
cout << d.x; // "3"
}
```

请注意，基类构造函数无法初始化派生类中定义的字段。因此，派生类中声明的任何字段都应自行初始化。此处使用统一初始化语法来完成此操作。

## 多重继承

C++ 允许一个派生类从多个基类继承。这被称为多重继承。基类在逗号分隔的列表中指定。

```cpp
class Person {};
class Employee {};
class Teacher: public Person, public Employee {};
```

多重继承并不常用，因为大多数现实世界的关系可以通过单继承更好地描述。它也往往会显著增加代码的复杂性。