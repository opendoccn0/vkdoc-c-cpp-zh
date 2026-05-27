# 17. 静态

摘要

`static` 关键字用于创建仅存在一份副本的类成员，该副本属于类本身。这些成员在类的所有实例之间共享。这与实例（非静态）成员不同，后者为每个新对象创建新的副本。

## 静态字段

静态字段（类字段）不能在类内部像实例字段一样进行初始化。相反，它必须在类声明之外定义。此初始化只会发生一次，并且静态字段将在应用程序的整个生命周期内保持初始化状态。

```cpp
class MyCircle
{
public:
    double r;          // 实例字段（每个对象一个）
    static double pi;  // 静态字段（仅一份拷贝）
};

double MyCircle::pi = 3.14;
```

要从类外部访问静态成员，需要使用类名，后跟作用域解析运算符和静态成员。这意味着无需创建类的实例即可访问其静态成员。

```cpp
int main()
{
    double p = MyCircle::pi;
}
```

## 静态方法

除了字段之外，方法也可以声明为 `static`，在这种情况下，它们也可以在不定义类实例的情况下被调用。然而，由于静态方法不属于任何实例，因此它不能使用实例成员。因此，只有当方法执行独立于任何实例变量的通用功能时，才应将其声明为 `static`。另一方面，实例方法与静态方法不同，它可以同时使用静态成员和实例成员。

```cpp
class MyCircle
{
public:
    double r;          // 实例变量（每个对象一个）
    static double pi;  // 静态变量（仅一份拷贝）
    double getArea() { return pi * r * r; }
    static double newArea(double a) { return pi * a * a; }
};

int main()
{
    double a = MyCircle::newArea(1);
}
```

## 静态局部变量

函数内部的局部变量可以声明为 `static`，以使函数记住该变量。静态局部变量仅在执行首次到达声明时初始化一次，此后每次执行经过该声明时都会忽略它。

```cpp
int myFunc()
{
    static int count = 0; // 保存函数被调用的次数
    count++;
}
```

## 静态全局变量

`static` 关键字可以应用的最后一个地方是全局变量。这将把变量的可访问性限制为仅限当前源文件，因此可用于帮助避免命名冲突。

```cpp
// 仅在此源文件内可见
static int myGlobal;
```