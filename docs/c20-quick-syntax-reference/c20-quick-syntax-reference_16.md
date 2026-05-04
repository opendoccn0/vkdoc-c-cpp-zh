# 17. 静态

`static` 关键字用于创建只存在一份副本的类成员，该副本属于类本身。这些成员在类的所有实例之间共享。这与实例（非静态）成员不同，实例成员会为每个新对象创建新的副本。

## 静态字段

静态字段（类字段）在类声明之外进行初始化。此初始化只会发生一次，然后静态字段将在应用程序的整个生命周期内保持初始化状态。

```
class MyCircle
{
public:
double r; // 实例字段（每个对象一份）
static double pi; // 静态字段（只有一份副本）
};
double MyCircle::pi = 3.14159;
```

要从类外部访问静态成员，需要使用类名，后跟作用域解析运算符和静态成员的名称。这意味着无需创建类的实例即可访问其静态成员。

```
int main()
{
double p = MyCircle::pi;
}
```

所有字段都必须在类外部初始化这一规则有两个例外。第一个例外是，如果静态字段是整型或枚举类型，并且使用 `const` 修饰符声明为常量。第二个例外是，如果字段使用了 `inline` 修饰符，这是 C++17 引入的特性。

```
class MyClass
{
static inline double myDouble = 1.23;
static const int myInt = 1;
};
```

## 静态方法

除了字段，方法也可以声明为 `static`，在这种情况下，它们也可以在不创建类实例的情况下被调用。但是，由于静态方法不属于任何实例，它不能使用实例成员，因为它没有隐式的 `this` 指针。因此，只有当方法执行独立于任何实例变量的通用功能时，才应将其声明为 `static`。与静态方法相比，实例方法可以同时使用静态成员和实例成员。

```
class MyCircle
{
public:
double r;
static inline double pi = 3.14159;
double getArea() { return pi * r * r; }
static double newArea(double a) { return pi * a * a; }
};
int main()
{
double a = MyCircle::newArea(1);
}
```

## 静态局部变量

函数内部的局部变量可以声明为 `static`，以使函数在应用程序的整个生命周期内记住该变量。静态局部变量仅在执行首次到达声明时初始化一次，之后每次执行经过该声明时，该声明都会被忽略。

```
void myFunc()
{
static int count = 0; // 保存对函数的调用次数
count++;
}
```

## 静态全局变量

`static` 关键字可以应用的最后一个地方是全局变量。这将把变量的可访问性限制在当前源文件中，因此可用于帮助避免命名冲突。

```
// 仅在此源文件内可见
static int myGlobal;
```

这种 `static` 的应用很少使用。将代码实体限制在单个源文件中的首选方法是将它们封装在未命名的命名空间中。

```
namespace
{
// 仅在此源文件内可见
int myGlobal;
}
```

