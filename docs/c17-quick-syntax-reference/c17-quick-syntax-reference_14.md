# 15. 覆盖

派生类中的新方法可以重新定义基类中的方法，以赋予其新的实现。

## 隐藏派生成员

在以下示例中，`Rectangle` 的 `getArea` 方法在 `Triangle` 中使用相同的签名重新声明。签名包括方法的名称、参数列表和返回类型。

```
class Rectangle
{
public:
int x, y;
int getArea() { return x * y; }
};
class Triangle : public Rectangle
{
public:
Triangle(int a, int b) { x = a; y = b; }
int getArea() { return x * y / 2; }
};
```

如果创建了一个 `Triangle` 对象并调用了 `getArea` 方法，那么将调用 `Triangle` 版本的方法。

```
Triangle t = Triangle(2,3);
t.getArea(); // 3 (2*3/2) 调用 Triangle 的版本
```

但是，如果将 `Triangle` 向上转型为 `Rectangle`，则将调用 `Rectangle` 的版本。

```
Rectangle& r = t; // 向上转型
r.getArea(); // 6 (2*3) 调用 Rectangle 的版本
```

这是因为重新定义的方法只是隐藏了继承的方法。这意味着 `Triangle` 的实现是在类层次结构中向下重新定义给 `Triangle` 的任何子类，而不是向上给基类。

## 覆盖派生成员

为了在类层次结构中向上重新定义一个方法（即所谓的覆盖），需要在基类中使用 `virtual` 修饰符声明该方法。此修饰符允许在派生类中覆盖该方法。

```
class Rectangle
{
public:
int x, y;
virtual int getArea() { return x * y; }
};
```

现在，从 `Rectangle` 的接口调用 `getArea` 方法将调用 `Triangle` 的实现。

```
Rectangle& r = t;
r.getArea(); // 3 (2*3/2) 调用 Triangle 的版本
```

C++11 添加了 `override` 说明符，它指示一个方法旨在替换继承的方法。使用此说明符允许编译器检查是否存在具有相同签名的虚方法。这防止了意外创建新虚方法的可能性。

```
// 错误：没有要覆盖的基类方法
virtual float getArea() override {}
```

C++11 引入的另一个说明符是 `final`。此说明符防止虚方法在派生类中被覆盖。它还防止派生类使用相同的方法签名。

```
class Base
{
virtual void foo() final {}
}
class Derived
{
void foo() {} // 错误：Base::foo 被标记为 final
}
```

`final` 说明符也可以应用于类，以防止任何类继承它。

```
class B final {}
class D : B {} // 错误：B 被标记为 final
```



## 基类作用域

在派生类中，仍然可以通过键入类名后跟作用域解析运算符来访问被重定义的方法。这被称为基类作用域，可用于访问类层次结构中任意深度的被重定义方法。

```
class Triangle : public Rectangle
{
public:
Triangle(int a, int b) { x = a; y = b; }
int getArea() { return Rectangle::getArea() / 2; }
};
```

