# 15. 重写

派生类中的新方法可以重新定义基类中的方法，以便为其提供新的实现。

## 隐藏派生成员

在以下示例中，`Triangle` 中重新声明了 `Rectangle` 的 `getArea` 方法，且签名相同。签名包括方法的名称、参数列表和返回类型。

```cpp
class Rectangle
{
public:
    int x, y;
    Rectangle(int x, int y) : x(x), y(y) {}
    double getArea() { return x * y; }
};
class Triangle : public Rectangle
{
public:
    Triangle(int a, int b) : Rectangle(a,b) {}
    double getArea() { return x * y / 2; }
};
```

如果创建了一个 `Triangle` 对象并调用了 `getArea` 方法，那么将调用 `Triangle` 版本的方法。

```cpp
Triangle t { 2,3 }; // 统一初始化
t.getArea(); // 3 (2*3/2) 调用 Triangle 的版本
```

然而，如果将 `Triangle` 向上转型为 `Rectangle`，则将调用 `Rectangle` 的版本。

```cpp
Rectangle& r = t; // 向上转型
r.getArea(); // 6 (2*3) 调用 Rectangle 的版本
```

这是因为重新定义的方法只是隐藏了继承的方法。这意味着 `Triangle` 的实现是在类层次结构中向下重新定义给 `Triangle` 的任何子类，而不是向上给基类。

## 重写派生成员

为了在类层次结构中向上重新定义一个方法——即所谓的*重写*——该方法需要在基类中使用 `virtual` 修饰符声明。此修饰符允许该方法在派生类中被重写。

```cpp
class Rectangle
{
public:
    int x, y;
    virtual int getArea() { return x * y; }
};
```

现在，从 `Rectangle` 的接口调用 `getArea` 方法将调用 `Triangle` 的实现。这被称为多态——即方法调用根据调用该方法的对象类型而执行不同的方法。请注意，多态需要使用引用或指针。

```cpp
Triangle t { 2,3 };
Rectangle& r = t;
r.getArea(); // 3 (2*3/2) 调用 Triangle 的版本
```

C++11 添加了 `override` 说明符，它指示一个方法旨在替换继承的方法。使用此说明符允许编译器检查是否存在具有相同签名的虚方法。这防止了在派生类中意外创建新虚方法的可能性。建议在重写方法时始终包含此说明符。

```cpp
class Triangle : public Rectangle
{
public:
    virtual double getArea() override { return x * y / 2; }
};
```

C++11 引入的另一个说明符是 `final`。此说明符阻止虚方法在派生类中被重写。它还阻止派生类使用相同的方法签名。

```cpp
class Base
{
    virtual void foo() final {}
};
class Derived : public Base
{
    void foo() {} // 错误：Base::foo 被标记为 final
};
```

`final` 说明符也可以应用于一个类，以阻止任何类继承它。

```cpp
class B final {};
class D : B {}; // 错误：B 被标记为 final
```

## 基类作用域

仍然可以通过输入类名后跟作用域解析运算符来从派生类访问重新定义的方法。这被称为*基类作用域*，可用于允许访问类层次结构中任意深度的重新定义的方法。

```cpp
class Triangle : public Rectangle
{
public:
    Triangle(int a, int b) { x = a; y = b; }
    int getArea() override { return Rectangle::getArea() / 2; }
};
```

## 纯虚函数

有时基类知道所有派生类都必须实现某个特定方法，但基类无法为该方法提供默认实现。此时，基类可以通过将方法赋值为零来将其声明为纯虚函数，以强制派生类实现此方法。

```cpp
class Shape
{
public:
    virtual double getArea() = 0; // 纯虚函数
};
```

具有一个或多个纯虚函数的类称为抽象类，因为它是不完整的，因此无法被实例化。抽象类主要用于向上转型，以便派生类可以通过指针或引用类型使用其接口。

```cpp
#include <iostream>
class Rectangle : public Shape
{
public:
    int x = 1, y = 2;
    virtual int getArea() override { return x * y; }
};
void printArea(Shape& s) {
    std::cout << s.getArea();
}
int main()
{
    Rectangle r;
    printArea(r); // "2"
}
```

一个仅由纯虚函数组成的类被称为接口。这样的类在功能上等同于其他语言（如 C# 或 Java）中的接口。