# 23. 常量

常量是一个变量，一旦赋值，其值就不能更改。这允许编译器强制确保该变量的值不会在代码中的任何位置被意外更改。

## 常量变量

可以通过在数据类型之前或之后添加 `const` 关键字来将变量变为常量。此修饰符意味着该变量变为只读，因此必须在声明它的同时为其赋值。在任何其他地方尝试更改其值都会导致编译时错误。

```
const int var = 5;
int const var2 = 10; // 可选的顺序
```

## 常量指针

对于指针，`const` 有两种使用方式。首先，可以使指针本身成为常量，这意味着它不能更改为指向另一个位置。

```
int myPointee;
int* const p = &myPointee; // 指针常量
```

其次，可以将所指对象声明为常量。这意味着不能通过此指针修改所指向的变量。

```
const int* q = &myPointee; // 所指对象常量
```

可以将指针和所指对象都声明为常量，使它们都成为只读。从右向左阅读类型更容易理解，因此在这个例子中：`r` 是一个指向 `const int` 的 `const` 指针。

```
const int* const r = &myPointee; // 指针和所指对象常量
```

请注意，非常量指针不能指向常量变量。这可以防止程序员意外地使用指针重写常量变量。

```
const int myConst = 3;
int* s = &myConst; // 错误：const 到非 const 的赋值
```

## 常量对象

与变量、指针和引用一样，对象也可以声明为常量。以下面的类为例。

```
class MyClass
{
public:
int x;
void setX(int a) { x = a; }
};
```

该类的常量对象不能被重新赋值给另一个实例。对象的 `const` 属性也会影响其字段，并阻止它们被修改。

```
const MyClass a, b;
a = b;    // 错误：对象是常量
a.x = 10; // 错误：对象字段是常量
```

## 常量方法

由于上述限制，不能在常量对象上调用非常量方法，因为这类方法允许修改对象的字段。

```
a.setX(2); // 错误：无法调用非常量方法
```

它们只能调用常量方法，即在方法体前用 `const` 修饰符标记的方法。

```
int getX() const { return x; } // 常量方法
```

这个 `const` 修饰符意味着该方法不允许修改对象的状态，因此可以安全地从该类的常量对象上调用。更具体地说，`const` 修饰符作用于隐式传递给方法的 `this` 指针。这有效地限制了该方法修改对象字段或调用类中任何非常量方法的行为。

## 常量返回类型和参数

除了使方法成为常量外，返回类型和方法参数也可以设为只读。例如，如果从常量方法中通过引用而不是值返回一个字段，那么为了保持对象的 `const` 属性，必须以常量的形式返回它。并非所有 C++ 编译器都能捕捉到这个微妙的错误。

```
const int& getX() const { return x; }
```

对象应始终通过常量引用传递给函数和方法，并从它们那里返回。这能提高性能，因为它可以防止创建不必要的副本。

## 常量字段

类中的静态字段和实例字段都可以声明为常量。常量实例字段必须使用类内初始化器或构造函数初始化列表来赋值。

```
class MyClass
{
public:
int a;
const int b;
const int c = 3;
MyClass() : a(1), b(2) {}
};
```

常量静态字段必须在类声明之外定义，方式与非常量静态字段相同。例外情况是当常量静态字段是内联的或属于整数数据类型时。此类字段也可以在声明字段的同时在类内进行初始化。

```
class MyClass
{
public:
const static double c1;
const inline static double c2 = 1.23;
const static int c3 = 5;
};
const double MyClass::c1 = 1.23;
```

## 常量表达式

关键字 `constexpr` 是在 C++11 中引入的，用于表示常量表达式。与 `const` 一样，它可以应用于变量使其成为常量，如果任何代码试图修改该值，则会导致编译错误。

```
constexpr int myConst = 5;
myConst = 3; // 错误：变量是常量
```

与可能在运行时赋值的 `const` 变量不同，常量表达式变量总是在编译时计算。因此，只要需要编译时常量（例如在数组或枚举声明中），就可以使用此类变量。在 C++11 之前，这仅允许用于常量整数和枚举类型。

```
int myArray[myConst + 1]; // 允许
```

函数和类构造函数也可以定义为常量表达式，而 `const` 不允许这样做。在函数上使用 `constexpr` 会限制该函数允许执行的操作。简而言之，该函数只能引用其他 `constexpr` 函数和全局 `constexpr` 变量。

```
constexpr int getDefaultSize(int multiplier)
{
return 3 * multiplier;
}
```

`constexpr` 函数的返回值仅在参数是常量表达式，并且返回值用于需要编译时常量的地方时，才保证在编译时计算。

```
// 编译时求值
int myArray[getDefaultSize(10)];
```

如果使用非常量参数调用该函数，它会像普通函数一样在运行时返回值。

```
// 运行时求值
int mul = 10;
int size = getDefaultSize(mul);
```

从 C++17 开始，如果 lambda 表达式满足 `constexpr` 函数的条件，则它隐式为 `constexpr`。因此，此类 lambda 也可以在编译时上下文中使用。

```
auto answer = [](int i) { return 10+i; };
constexpr int reply = answer(32); // "42"
```

构造函数可以用 `constexpr` 声明，以构造一个常量表达式对象。此类构造函数必须是简单的。

```
class Circle
{
public:
int r;
constexpr Circle(int x) : r(x) {}
};
```

当使用常量表达式参数调用时，结果将是一个具有只读字段的编译时生成的对象。使用任何其他参数时，它将表现为一个普通构造函数。

```
// 编译时对象
constexpr Circle c1(5);
// 运行时对象
int x = 5;
Circle c2(x);
```

C++17 中增加了 `constexpr` 的另一个用途：在编译时评估条件语句的能力。此特性允许 `if` 语句的分支基于常量条件在编译时被丢弃，从而可能减少编译时间以及编译后文件的大小。

```
constexpr int debug = 0;
if constexpr(debug) {
// 如果条件为假，则丢弃
}
```

直到 C++17，虚函数都不能被定义为 `constexpr`。这一限制在 C++20 中被解除，允许此类虚函数在常量表达式中被调用。请注意，`constexpr` 虚函数可以覆盖非 `constexpr` 虚函数，如下例所示。

```
struct Parent {
virtual int num() const = 0;
};
struct Child: public Parent {
constexpr virtual int num() const { return 3; }
};
constexpr Child c;
static_assert( c.num() == 3, "num is not 3" );
```

这里看到的 `static_assert` 声明用于在编译时进行断言。如果断言失败（即条件评估为假时），编译器将停止编译并显示错误消息。

## 即时函数

如前所述，`constexpr` 函数的返回值并不总是需要在编译时求值。为此，C++20 引入了即时函数。即时函数使用 `consteval` 关键字定义，该关键字指定函数必须始终返回编译时常量。此类函数可以在需要常量表达式的上下文中使用，如下例所示。

```
consteval int doubleIt(int i) {
return 2*i;
}
constexpr int a = doubleIt(10);  // 正确
int x = 10;
int b = doubleIt(x);  // 错误：调用未产生常量
```

## 常量使用指南

通常，如果变量不需要被修改，最好始终将它们声明为常量。这可以确保变量不会在程序中的任何地方被意外更改，从而有助于防止错误。此外，通过允许编译器将常量表达式硬编码到编译后的程序中，还可以获得性能提升。这使得表达式只需评估一次（在编译期间），而不是每次程序运行时都进行评估。