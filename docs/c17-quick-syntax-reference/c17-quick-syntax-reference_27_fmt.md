# 28. 模板

模板提供了一种方法，使类、函数或变量能够操作不同的数据类型，而无需为每种类型重写代码。

## 函数模板

以下示例展示了一个交换两个整数参数的函数。

```
void swap(int& a, int& b)
{
    int tmp = a;
    a = b;
    b = tmp;
}
```

要将此方法转换为可适用于任意类型的函数模板，第一步是在函数之前添加模板参数声明。该声明包含 `template` 关键字，后跟关键字 `class` 和模板参数名称，两者均置于尖括号内。模板参数名称可以是任意内容，但通常使用大写字母 `T` 命名。

```
template <class T>
```

或者，可以使用关键字 `typename` 代替 `class`。在此上下文中，两者是等价的。

```
template <typename T>
```

创建函数模板的第二步是将要泛化的数据类型替换为模板参数。

```
template <typename T>
void swap(T& a, T& b)
{
    T tmp = a;
    a = b;
    b = tmp;
}
```

## 调用函数模板

函数模板现已完成。要使用它，可以像调用普通函数一样调用 `swap`，但需要在函数参数之前的尖括号中指定所需的模板实参。在幕后，编译器将实例化一个填充了此模板参数的新函数，并且将从该行代码调用这个生成的函数。

```
int a = 1, b = 2;
swap(a,b); // 调用 int 版本的 swap
```

每次使用新类型调用函数模板时，编译器都会使用该模板实例化另一个函数。

```
bool c = true, d = false;
swap(c,d); // 调用 bool 版本的 swap
```

在此示例中，`swap` 函数模板也可以在不指定模板参数的情况下调用。这是因为编译器可以自动确定类型，因为函数模板的参数使用了模板类型。但是，如果不是这种情况，或者需要强制编译器选择函数模板的特定实例化，则需要在尖括号内显式指定模板参数。

```
int e = 1, f = 2;
swap<int>(e,f); // 调用 int 版本的 swap
```

## 多个模板参数

可以通过在尖括号内添加多个模板参数来定义接受多个模板参数的模板。

```
template <typename T, typename U>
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
}
```

## 类模板

类模板允许类成员将模板参数用作类型。它们的创建方式与函数模板相同。

```
template <typename T>
class MyBox
{
public:
    T a, b;
};
```

与函数模板不同，类模板必须始终使用显式指定的模板参数进行实例化。

```
MyBox<int> box;
```

使用类模板时需要注意的另一点是，如果在类模板外部定义方法，则该定义前面也必须加上模板声明。

```
template <typename T>
class MyBox
{
public:
    T a, b;
    void swap();
};

template <typename T>
void MyBox<T>::swap()
{
    T tmp = a;
    a = b;
    b = tmp;
}
```

请注意，在 `swap` 模板函数定义中，模板参数包含在类名限定符之后。这指定了该函数的模板参数与类的模板参数相同。

## 非类型参数

除了类型参数之外，模板还可以具有常规的类似函数的参数。例如，`int` 模板参数用于指定数组的大小。

```
template <typename T, int N>
class MyBox
{
public:
    T store[N];
};
```

当实例化此类模板时，必须同时包含一个类型和一个整数。

```
MyBox<int, 10> box;
```

## 默认类型和值

类模板参数可以具有默认值和默认类型。

```
template <typename T = int, int N = 10>
class MyBox
{
public:
    T store[N];
};
```

要使用这些默认值，在实例化类模板时只需将尖括号留空即可。

```
MyBox<> box; // 等同于 MyBox<int, 10>
```

请注意，函数模板中不能使用默认模板参数。

## 类模板特化

如果需要在将特定类型作为模板参数传递时为模板定义不同的实现，则可以声明模板特化。例如，在以下类模板中，有一个 `print` 方法，用于输出模板变量的值。

```
#include <iostream>
template <typename T>
class MyBox
{
public:
    T a;
    void print() { std::cout << a; }
};
```

当模板参数是 `bool` 时，该方法应打印出 "true" 或 "false"，而不是 "1" 或 "0"。实现此目的的一种方法是创建类模板特化。然后重新实现类模板，其中模板参数列表为空。相反，在类模板名称后面放置一个 `bool` 特化参数，并在整个实现中使用此数据类型代替模板参数。

```
template <>
class MyBox<bool>
{
public:
    bool a;
    void print() { std::cout << (a ? "true" : "false"); }
};
```

当使用 `bool` 模板类型实例化此类模板时，将使用此模板特化而不是标准模板。

```
int main()
{
    MyBox<bool> box { true };
    box.print(); // "true"
}
```

请注意，从标准模板到特化模板没有成员继承。整个类必须重新定义。

## 函数模板特化

由于在前一个示例中，模板之间只有一个函数不同，因此更好的替代方案是创建函数模板特化。这种特化看起来与类模板特化非常相似，但仅应用于单个函数而不是整个类。

```
#include <iostream>
template <typename T>
class MyBox
{
public:
    T a;
    template <typename U> void print() {
        std::cout << a;
    }
};

// 函数模板特化
template <>
template <>
void MyBox<bool>::print<bool>() {
    std::cout << (a ? "true" : "false");
}
```

这样，只需重新定义 `print` 方法，而无需重新定义整个类。

```
int main()
{
    MyBox<bool> box = { true };
    box.print(); // "true"
}
```

请注意，在调用特化函数时必须指定模板参数。而类模板特化则不需要。

## 变量模板

除了函数和类模板之外，C++14 还允许对变量进行模板化。这是使用常规模板语法实现的。

```
template <typename T>
constexpr T pi = T(3.1415926535897932384626433L);
```

结合 `constexpr` 说明符，此模板允许在编译时为给定类型计算变量的值，而无需对值进行类型转换。

```
int i = pi<int>; // 3
float f = pi<float>; // 3.14...
```

## 可变参数模板

C++11 允许模板定义接受可变数量的类型参数。此特性可作为可变参数函数的替代方案。举例说明，考虑以下可变参数函数，它返回传入任意数量整数的总和。

```
#include <iostream>
#include <initializer_list>
using namespace std;
int sum(initializer_list<int> numbers)
{
    int total = 0;
    for(auto& i : numbers) { total += i; }
    return total;
}
```

`initializer_list` 类型表明该函数接受一个花括号括起的列表作为参数，因此必须以这种方式调用该函数。

```
int main()
{
    cout << sum( { 1, 2, 3 } ); // "6"
}
```

下一个示例将此函数改为可变参数模板函数。此类函数通过递归而非迭代进行遍历，因此处理完第一个参数后，函数会使用剩余参数调用自身。

可变参数模板参数使用省略号（`...`）运算符指定，后跟一个名称。这定义了一个所谓的参数包。该参数包绑定到函数中的一个参数（`... rest`），然后在函数递归调用自身时解包为独立的参数（`rest ...`）。

```
int sum() { return 0; } // 结束条件
template <typename T0, typename... Ts>
decltype(auto) sum(T0 first, Ts ... rest)
{
    return first + sum(rest ...);
}
```

此可变参数模板函数可以像普通函数一样调用，并接受任意数量的参数。与之前定义的可变参数函数相比，此模板函数接受任意类型的参数。

```
int main()
{
    cout << sum(1, 1.5, true); // "3.5"
}
```

## 折叠表达式

C++17 引入了折叠表达式，使得可以在一条语句中将二元运算符应用于参数包的所有元素。这使得之前的可变参数模板函数可以更简洁地编写，且无需使用递归。

```
template <typename... Ts>
decltype(auto) sum(Ts... args)
{
    // 展开为：a1 + (a2 + (a3 + a4))...
    return (args + ...);
}
```

这里在返回语句中执行了**一元右折叠**，从左开始展开参数包，在返回结果前将二元运算符应用于所有参数。参数包也可以从右向左解包，方法是将省略号放在参数包的左侧，如下面使用减法运算符的示例所示。

```
#include <iostream>
using namespace std;
template <typename... Ts>
decltype(auto) difference(Ts... args)
{
    // 展开为：... (a1 - a2) - a3
    return (... - args);
}

int main()
{
    cout << difference(5, 2, 1); // "2" (5-2-1)
}
```