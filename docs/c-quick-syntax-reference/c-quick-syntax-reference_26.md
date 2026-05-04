# 27. 模板

摘要

模板提供了一种方法，使类或函数能够操作不同的数据类型，而无需为每种类型重写代码。

模板提供了一种方法，使类或函数能够操作不同的数据类型，而无需为每种类型重写代码。



## 函数模板

下面的示例展示了一个交换两个整数参数的函数。

`void swap(int& a, int& b)`

`{`

  `int tmp = a;`

  `a = b;`

  `b = tmp;`

`}`

要将此方法转换为可适用于任何类型的函数模板，第一步是在函数之前添加一个模板参数声明。该声明包含 `template` 关键字，后跟关键字 `class` 和模板参数的名称，两者都放在尖括号内。模板参数的名称可以是任何内容，但通常使用大写字母 T 来命名。

`template<class T>`

或者，可以使用关键字 `typename` 代替 `class`。在此上下文中，两者是等价的。

`template<typename T>`

创建函数模板的第二步是将要泛化的数据类型替换为模板参数。

`template<class T>`

`void swap(T& a, T& b)`

`{`

  `T tmp = a;`

  `a = b;`

  `b = tmp;`

`}`

## 调用函数模板

函数模板现已完成。要使用它，可以像调用普通函数一样调用 `swap`，但需要在函数参数之前的尖括号中指定所需的模板参数。在幕后，编译器将使用此模板参数实例化一个新函数，并且将从该行调用此生成的函数。

`int a = 1, b = 2;`

`swap<int>(a,b); // 调用 int 版本的 swap`

每次使用新类型调用函数模板时，编译器都会使用该模板实例化另一个函数。

`bool c = true, d = false;`

`swap<bool>(c,d); // 调用 bool 版本的 swap`

在此示例中，也可以在不指定模板参数的情况下调用 `swap` 函数模板。这是因为编译器可以自动确定类型，因为函数模板的参数使用了模板类型。但是，如果不是这种情况，或者需要强制编译器选择函数模板的特定实例化，则需要在尖括号内显式指定模板参数。

`int e = 1, f = 2;`

`swap(e,f); // 调用 int 版本的 swap`

## 多个模板参数

可以通过在尖括号之间添加多个模板参数来定义接受多个模板参数的模板。

`template<class T, class U>`

`void swap(T& a, U& b)`

`{`

  `T tmp = a;`

  `a = b;`

  `b = tmp;`

`}`

上面示例中的第二个模板参数允许使用两个不同类型的参数调用 `swap`。

`int main()`

`{`

  `int a = 1;`

  `long b = 2;`

  `swap<int, long>(a,b);`

`}`

## 类模板

类模板允许类成员将模板参数用作类型。它们的创建方式与函数模板相同。

`template<class T>`

`class myBox`

`{`

 `public:`

  `T a, b;`

`};`

与函数模板不同，类模板必须始终使用显式指定的模板参数进行实例化。

`myBox<int> box;`

使用类模板时需要注意的另一件事是，如果在类模板外部定义方法，则该定义也必须以模板声明开头。

`template<class T>`

`class myBox`

`{`

 `public:`

  `T a, b;`

  `void swap();`

`};`

`template<class T>`

`void myBox<T>::swap()`

`{`

  `T tmp = a;`

  `a = b;`

  `b = tmp;`

`}`

请注意，模板参数包含在类名限定符之后的 `swap` 模板函数定义中。这指定了函数的模板参数与类的模板参数相同。

## 非类型参数

除了类型参数之外，模板还可以具有常规的类似函数的参数。例如，下面的 `int` 模板参数用于指定数组的大小。

`template<class T, int N>`

`class myBox`

`{`

 `public:`

  `T store[N];`

`};`

当实例化此类模板时，必须同时包含一个类型和一个整数。

`myBox<int, 5> box;`

## 默认类型和值

类模板参数可以具有默认值和类型。

`template<class T = int, int N = 5>`

要使用这些默认值，在实例化类模板时只需将尖括号留空即可。

`myBox<> box;`

请注意，函数模板中不能使用默认模板参数。

## 类模板特化

如果需要在将特定类型作为模板参数传递时为模板定义不同的实现，则可以声明模板特化。例如，在下面的类模板中，有一个 `print` 方法，用于输出模板变量的值。

`#include <iostream>`

`template<class T>`

`class myBox`

`{`

 `public:`

  `T a;`

  `void print() { std::cout << a; }`

`};`

当模板参数是 `bool` 时，该方法应打印出 "true" 或 "false"，而不是 "1" 或 "0"。一种方法是创建类模板特化。然后创建一个类模板的重新实现，其中模板参数列表为空。相反，在类模板名称后面放置一个 `bool` 特化参数，并在整个实现中使用此数据类型代替模板参数。

`template<>`

`class myBox<bool>`

`{`

 `public:`

  `bool a;`

  `void print() { std::cout << (a ? "true" : "false"); }`

`};`

当使用 `bool` 模板类型实例化此类模板时，将使用此模板特化而不是标准模板。

`int main()`

`{`

  `myBox<bool> box = { true };`

  `box.print(); // true`

`}`

请注意，从标准模板到特化模板没有成员继承。整个类必须重新定义。

## 函数模板特化

由于在上面的示例中，模板之间只有一个函数不同，因此更好的替代方法是创建函数模板特化。这种特化看起来与类模板特化非常相似，但仅应用于单个函数而不是整个类。

`#include <iostream>`

`template<class T>`

`class myBox`

`{`

 `public:`

  `T a;`

  `template<class T> void print() {`

    `std::cout << a;`

  `}`

  `template<> void print<bool>() {`

    `std::cout << (a ? "true" : "false");`

  `}`

`};`

这样，只需重新定义 `print` 方法，而无需重新定义整个类。

`int main()`

`{`

  `myBox<bool> box = { true };`

  `box.print<bool>(); // true`

`}`

请注意，在调用特化函数时必须指定模板参数。类模板特化则不需要。

