# 2. 现代 C++

C++ 编程语言的开发始于 1979 年，当时被称为“带类的 C”。C++ 这个名称于 1983 年正式采用，并且在 20 世纪 80 年代和 90 年代，该语言一直在发展，但并未采用正式的语言标准。这一切在 1998 年发生了变化，当时通过了第一个 C++ 编程语言的 ISO 标准。自那时起，该标准已经发布了多次更新，一次在 2003 年，一次在 2011 年，一次在 2014 年；再到最近的版本，截至 2019 年，C++20 正在快速走向最终定稿和采纳。

**注意**

2003 年发布的标准是对 1998 年标准的一次小更新，并没有引入太多新特性。不过，将会提到 C++17 的特性以及 C++20 的部分特性。

本书主要关注最新的 C++ 编程标准，即 C++20。每当提到 C++ 编程语言时，你可以确信我们谈论的是当前 ISO 标准所描述的语言。如果讨论的是 2011 年引入的特性，则会明确提及版本 C++11；对于 2011 年之前引入的任何特性，我将使用名称 C++98；以此类推。

本章将介绍在最新标准以及 C++20 中添加到该语言的编程特性。C++ 的许多现代特性都是在 C++11 和 C++17 标准中添加的，并通过 C++20 提议的补充进行了扩展。考虑到这一点，在使用支持尚未 `100%` 认可的标准的编译器时，能够识别这些差异非常重要。事实上，这就是为什么 `VS 2019` 及后续版本被指出截至 2019 年底并未 `100%` 支持所有 C++20 提议的更新。

## 方案 2-1：初始化变量

### 问题

你希望能够以标准方式初始化所有变量。

### 解决方案

统一初始化是在 C++11 中引入的，可用于初始化任何类型的变量。

### 工作原理

要理解为什么统一初始化是 C++11 中的一个重要语言特性，有必要先了解 C++98 中变量初始化的缺陷。清单 2-1 展示了一个包含单个类 `MyClass` 的程序。

```cpp
class MyClass
{
private:
int m_Member;
public:
MyClass() = default;
MyClass(const MyClass& rhs) = default;
};
int main()
{
MyClass objectA;
MyClass objectB(MyClass());
return 0;
}
// 清单 2-1 C++ 最令人苦恼的解析问题
```

清单 2-1 中的代码在 C++ 程序中会产生编译错误。问题出在 `objectB` 的定义上。C++ 编译器不会将这行代码视为定义一个名为 `objectB` 的 `MyClass` 类型变量，并调用一个以调用 `MyClass` 构造函数所构造的对象为参数的构造函数。这可能是你期望编译器看到的结果；然而，编译器实际看到的是一个函数声明。编译器认为这行代码是在声明一个名为 `objectB` 的函数，该函数返回一个 `MyClass` 对象，并且有一个未命名的函数指针参数，该指针指向一个返回 `MyClass` 对象且不接受任何参数的函数。

编译清单 2-1 中的程序会导致 `Clang` 和 Visual Studio 生成警告。`Clang` 的警告如下，VS 类似：

```
main.cpp:14:20: warning: parentheses were disambiguated as a function
declaration [-Wvexing-parse]
MyClass objectB(MyClass());
^~~~~~~~~~~
main.cpp:14:21: note: add a pair of parentheses to declare a variable
MyClass objectB(MyClass());
^
(        )
```

`Clang` 编译器已经正确识别出清单 2-1 中的代码包含一个令人苦恼的解析问题，并且甚至友好地建议将作为参数传递的 `MyClass` 构造函数用另一对括号括起来以解决该问题。C++11 在统一初始化中提供了一种替代方案。你可以在清单 2-2 中看到这一点。

```cpp
class MyClass
{
private:
int m_Member;
public:
MyClass() = default;
MyClass(const MyClass& rhs) = default;
};
int main()
{
MyClass objectA;
MyClass objectB{MyClass{}};
return 0;
}
// 清单 2-2 使用统一初始化解决令人苦恼的解析问题
```

你可以在清单 2-2 中看到，统一初始化用花括号替换了圆括号。这种语法变化告知编译器你希望使用统一初始化来初始化变量。统一初始化可用于初始化几乎所有类型的变量。

**注意**

前文提到统一初始化可用于初始化`几乎`所有变量。它在初始化聚合类型或普通旧数据类型时可能会遇到问题；不过，目前你无需担心这些。

防止窄化转换是使用统一初始化的另一个好处。清单 2-3 中的代码在使用统一初始化时将无法编译。

```cpp
int main()
{
int number{ 0 };
char another{ 512 };
double bigNumber{ 1.0 };
float littleNumber{ bigNumber };
return 0;
}
// 清单 2-3 使用统一初始化防止窄化转换
```

编译清单 2-3 中的代码时，`Clang` 编译器和 VS 编译器都会抛出错误，因为源代码中存在两次窄化转换。第一次发生在尝试用字面值 `512` 定义一个 `char` 变量时。`char` 类型能存储的最大值为 `255`；因此，值 `512` 会被窄化到该数据类型中。由于此错误，C++11 或更高版本的编译器将不会编译此代码。从 `double` 类型初始化 `float` 也是一种窄化转换。当数据从一种类型转换到另一种类型，且目标类型无法存储源类型所表示的所有值时，就会发生窄化转换。在 `double` 转换为 `float` 的情况下，精度会丢失；因此，编译器正确地拒绝编译此代码。清单 2-4 中的代码使用 `static_cast` 告知编译器窄化转换是有意为之，并编译该代码。

```cpp
int main()
{
int number{ 0 };
char another{ static_cast(512) };
double bigNumber{ 1.0 };
float littleNumber{ static_cast(bigNumber) };
return 0;
}
// 清单 2-4 使用 static_cast 编译窄化转换
```

## 方案 2-2. 使用初始化列表初始化对象

### 问题

你希望从多个给定类型的对象构造对象。

### 解决方案

现代 C++ 提供了初始化列表，可用于向构造函数提供多个相同类型的对象。

### 工作原理

C++11 中的初始化列表建立在统一初始化的基础上，让你能够轻松初始化复杂类型。一个常见的、难以用数据初始化的复杂类型示例是向量。清单 2-5 展示了对标准向量构造函数的两次不同调用。

```cpp
#include <iostream>
#include <vector>
using namespace std;
int main()
{
using MyVector = vector<int>;
MyVector vectorA( 1 );
cout << vectorA.size() << " " << vectorA[0] << endl;
MyVector vectorB( 1, 10 );
cout << vectorB.size() << " " << vectorB[0] << endl;
return 0;
}
// 清单 2-5 构造向量对象
```

清单 2-5 中的代码可能乍一看并不会执行你所期望的操作。`vectorA` 变量将被初始化为一个包含 `0` 的单个 `int`。你可能期望它包含一个值为 `1` 的整数，但这是不正确的。`vector` 构造函数的第一个参数决定了初始 `vector` 将设置存储多少个值，在这个例子中，我们要求它存储一个变量。类似地，你可能期望 `vectorB` 包含两个值，`1` 和 `10`；然而，这里我们得到的是一个包含一个值的 `vector`，并且这个值是 `10`。`vectorB` 变量使用与 `vectorA` 相同的构造函数构造；但它指定了一个用于实例化 `vector` 成员的值，而不是使用默认值。

清单 2-6 中的代码使用初始化列表结合统一初始化来构造一个包含两个具有指定值的元素的向量。

```cpp
#include <iostream>
#include <vector>
using namespace std;
int main()
{
using MyVector = vector<int>;
MyVector vectorA( 1 );
cout << vectorA.size() << " " << vectorA[0] << endl;
MyVector vectorB( 1, 10 );
cout << vectorB.size() << " " << vectorB[0] << endl;
MyVector vectorC{ 1, 10 };
cout << vectorC.size() << " " << vectorC[0] << endl;
return 0;
}
// 清单 2-6 使用统一初始化构造一个向量
```

清单 2-6 中的代码创建了三个不同的 `vector` 对象。你可以在图 2-1 中看到此程序生成的输出。

![../images/326982_2_En_2_Chapter/326982_2_En_2_Fig1_HTML.jpg](img/326982_2_En_2_Fig1_HTML.jpg)

图 2-1

清单 2-6 生成的输出

图 2-1 中显示的控制台输出展示了每个 `vector` 的大小以及每个 `vector` 第一个元素中存储的值。你可以看到第一个 `vector` 包含一个元素，其值为 `0`。第二个 `vector` 也包含一个元素；但其值为 `10`。第三个 `vector` 是使用统一初始化构造的，它包含两个值，其第一个元素的值为 `1`。第二个元素的值将是 `10`。如果你没有特别注意确保对你的类型使用了正确的初始化类型，这可能会导致程序行为出现显著差异。清单 2-7 中的代码展示了更明确地使用 `initializer_list` 来构造一个 `vector`。

```cpp
#include <iostream>
#include <vector>
#include <initializer_list>
using namespace std;
int main()
{
using MyVector = vector<int>;
MyVector vectorA( 1 );
cout << vectorA.size() << " " << vectorA[0] << endl;
MyVector vectorB( 1, 10 );
cout << vectorB.size() << " " << vectorB[0] << endl;
std::initializer_list<int> initList{ 1, 10 };
MyVector vectorC(initList);
cout << vectorC.size() << " " << vectorC[0] << endl;
return 0;
}
// 清单 2-7 显式使用 initializer_list
```

清单 2-7 中的代码包含一个显式的 `initializer_list`，用于构造一个 `vector`。清单 2-6 中的代码在使用统一初始化构造 `vector` 时隐式创建了这个对象。通常很少需要像这样显式创建初始化列表；然而，理解当你使用统一初始化编写代码时编译器在做什么是很重要的。

## 方案 2-3：使用类型推导

### 问题

你希望编写可移植的代码，并且在更改类型时维护成本不高。

### 解决方案

C++ 提供了 `auto` 关键字，可以用来让编译器自动推导变量的类型。

### 工作原理

C++98 编译器已经具备自动推断变量类型的能力；然而，这一功能仅在编写使用模板的代码且省略类型特化时才可用。现代 C++ 已将这种类型推断支持扩展到更多场景。清单 2-8 中的代码展示了 `auto` 关键字以及 `typeid` 方法在确定变量类型时的用法。

```cpp
#include <iostream>
#include <typeinfo>
using namespace std;
int main()
{
auto variable = 1;
cout << "Type of variable: " << typeid(variable).name() << endl;
return 0;
}
// 清单 2-8 使用 auto 关键字
```

清单 2-8 中的代码展示了如何在 C++ 中创建一个类型自动推断的变量。编译器会自动识别出你希望用这段代码创建一个 `int` 类型的变量，并且程序输出的类型大致也是如此。`Clang` 编译器会输出其内部对整数类型的表示，实际上就是 `i`。你可以将此输出传递给名为 `c++filt` 的程序，将其转换为正常的类型名称。图 2-2 展示了如何实现这一点。

![../images/326982_2_En_2_Chapter/326982_2_En_2_Fig2_HTML.jpg](img/326982_2_En_2_Fig2_HTML.jpg)

图 2-2

使用 `c++filt` 从 `Clang` 生成正确的类型输出

`c++filt` 程序已成功将 `Clang` 的类型 `i` 转换为人类可读的 C++ 类型格式。`auto` 关键字同样适用于类。清单 2-9 展示了这一点。

```cpp
#include <iostream>
#include <typeinfo>
using namespace std;
class MyClass
{
};
int main()
{
auto variable = MyClass();
cout << "Type of variable: " << typeid(variable).name() << endl;
return 0;
}
// 清单 2-9 将 auto 与类一起使用
```

该程序将输出名称 `MyClass`，如图 2-3 所示。

![../images/326982_2_En_2_Chapter/326982_2_En_2_Fig3_HTML.jpg](img/326982_2_En_2_Fig3_HTML.jpg)

图 2-3

将 `auto` 与 `MyClass` 一起使用

不幸的是，有时 `auto` 关键字可能会产生不尽如人意的结果。如果你尝试将 `auto` 关键字与统一初始化结合使用，肯定会遇到麻烦。清单 2-10 展示了 `auto` 关键字与统一初始化一起使用的情况。

```cpp
#include <iostream>
#include <typeinfo>
using namespace std;
class MyClass
{
};
int main()
{
auto variable{ 1 };
cout << "Type of variable: " << typeid(variable).name() << endl;
auto variable2{ MyClass{} };
cout << "Type of variable: " << typeid(variable2).name() << endl;
return 0;
}
// 清单 2-10 将 auto 与统一初始化一起使用
```

你可能会认为清单 2-10 中的代码会生成一个 `int` 类型的变量和一个 `MyClass` 类型的变量；然而，事实并非如此。图 2-4 显示了程序生成的输出。

![../images/326982_2_En_2_Chapter/326982_2_En_2_Fig4_HTML.jpg](img/326982_2_En_2_Fig4_HTML.jpg)

图 2-4

将 `auto` 与统一初始化一起使用时生成的输出

快速查看图 2-4 即可发现，将 `auto` 关键字与统一初始化一起使用时遇到的直接问题。C++ 的统一初始化特性会自动创建一个 `initializer_list` 变量，其中包含我们想要的类型的值，而不是类型和值本身。这引出了一个相对简单的建议：在使用 `auto` 定义变量时，不要使用统一初始化。即使你想要的类型实际上就是 `initializer_list`，我也建议不要使用 `auto`，因为如果不混合使用变量初始化风格，代码会更容易理解，也更不容易出错。最后还有一点建议需要牢记：尽可能对局部变量使用 `auto`。声明一个 `auto` 变量而不定义它是不可能的；因此，也就不可能存在未定义的局部 `auto` 变量。你可以利用这一点来减少程序中一个潜在的 bug 来源。

## 配方 2-4. 在函数中使用 auto

### 问题

你希望利用类型推断创建更通用的函数，以提高代码的可维护性。

### 解决方案

现代 C++ 允许你对函数参数和返回类型使用类型推断。

### 工作原理

C++ 允许你在使用函数时通过两种方法进行类型推导。通过创建模板函数并在不指定显式特化器的情况下调用该函数，可以推导函数参数的类型。使用 `auto` 关键字代替函数返回类型，可以推导函数的返回类型。代码清单 2-11 展示了使用 `auto` 推导函数返回类型的用法。

```cpp
#include 
using namespace std;
auto AutoFunctionFromReturn(int parameter)
{
return parameter;
}
int main()
{
auto value = AutoFunctionFromReturn(1);
cout << value << endl;
return 0;
}
```

代码清单 2-11 使用 `auto` 推导函数的返回类型

代码清单 2-11 中 `AutoFunctionFromReturn` 函数的返回类型是自动推导的。编译器会检查函数返回的变量类型，并据此推导出要返回的类型。这一切之所以能正常工作，是因为编译器在函数内部拥有推导类型所需的所有信息。`parameter` 变量被返回；因此，编译器可以使用其类型作为函数的返回类型。

当你需要使用 C++11 编译器进行构建时，情况会变得稍微复杂一些。使用 C++11 构建代码清单 2-11 会导致以下错误：

```
main.cpp:5:1: error: 'auto' return without trailing return type
auto AutoFunctionFromReturn(int parameter)
```

代码清单 2-12 包含一个在 C++11 中可用的、具有自动返回类型推导功能的函数。

```cpp
#include 
using namespace std;
auto AutoFunctionFromReturn(int parameter) -> int
{
return parameter;
}
int main()
{
auto value = AutoFunctionFromReturn(1);
cout << value << endl;
return 0;
}
```

代码清单 2-12 C++11 中的返回类型推导

看到代码清单 2-12 中的代码时，你可能会疑惑为什么要费心这样做。当你总是指定返回类型为 `int` 时，推导函数的返回类型几乎没什么用，你说得对。返回类型推导对于那些参数类型未在签名中声明的函数来说要有用得多。代码清单 2-13 展示了模板函数中类型推导的实际应用。

```cpp
#include 
using namespace std;
template 
auto AutoFunctionFromParameter(T parameter) -> decltype(parameter)
{
return parameter;
}
int main()
{
auto value = AutoFunctionFromParameter(2);
cout << value << endl;
return 0;
}
```

代码清单 2-13 为 C++11 模板函数推导返回类型

代码清单 2-13 展示了返回类型推导的一个有用应用。这次，函数被指定为模板；因此，编译器无法通过参数类型推导出返回类型。C++11 引入了 `decltype` 关键字来补充 `auto` 关键字。`decltype` 用于告诉编译器使用给定表达式的类型。该表达式可以是一个变量名；不过，你也可以在这里给出一个函数，`decltype` 会推导出该函数返回的类型。

至此，代码又回到了原点。C++11 标准允许在函数上使用 `auto` 来推导返回类型，但要求仍然将类型指定为尾置返回类型。尾置返回类型可以使用 `decltype` 推导；然而，这会导致代码过于冗长。C++14 纠正了这种情况，允许在函数上使用 `auto` 而无需尾置返回类型，即使与模板一起使用也是如此，如代码清单 2-14 所示。

```cpp
#include 
using namespace std;
template 
auto AutoFunctionFromParameter(T parameter)
{
return parameter;
}
int main()
{
auto value = AutoFunctionFromParameter(2);
cout << value << endl;
return 0;
}
```

代码清单 2-14 使用 `auto` 推导模板函数的返回类型

## 技巧 2-5：使用编译时常量

### 问题

你希望使用编译时常量来优化程序的运行时性能。

### 解决方案

C++ 提供了 `constexpr` 关键字，可用于保证表达式能在编译时求值。

### 工作原理

`constexpr` 关键字可用于创建保证能在编译时求值的变量和函数。如果你在其中添加任何阻止编译时求值的代码，编译器就会报错。实际上，C++20 正在扩展 `constexpr` 的功能，允许在 `is_constant_evaluated` 内部使用 try/catch 块；然而，在标准被完全认可之前，不同编译器的支持情况并不一致。清单 2-15 展示了一个使用 `constexpr` 变量定义 `array` 大小的程序。

```cpp
#include 
#include 
#include 
int main()
{
constexpr uint32_t ARRAY_SIZE{ 5 };
std::array myArray{ 1, 2, 3, 4, 5 };
for (auto&& number : myArray)
{
std::cout << number << std::endl;
}
return 0;
}
```

清单 2-15 使用 `constexpr` 定义 `array` 的大小

清单 2-15 中的 `constexpr` 变量保证了该值可以在编译时求值。这里之所以必要，是因为 `array` 的大小必须在程序编译时确定。清单 2-16 展示了如何扩展此示例以包含一个 `constexpr` 函数。

```cpp
#include 
#include 
#include 
constexpr uint32_t ArraySizeFunction(int parameter)
{
return parameter;
}
int main()
{
constexpr uint32_t ARRAY_SIZE{ ArraySizeFunction(5) };
std::array myArray{ 1, 2, 3, 4, 5 };
for (auto&& number : myArray)
{
std::cout << number << std::endl;
}
return 0;
}
```

清单 2-16 一个 `constexpr` 函数

你可以比清单 2-16 中的代码更进一步，创建一个带有 `constexpr` 构造函数的类。如清单 2-17 所示。

```cpp
#include 
#include 
#include 
class MyClass
{
private:
uint32_t m_Member;
public:
constexpr MyClass(uint32_t parameter)
: m_Member{parameter}
{
}
constexpr uint32_t GetValue() const
{
return m_Member;
}
};
int main()
{
constexpr uint32_t ARRAY_SIZE{ MyClass{ 5 }.GetValue() };
std::array myArray{ 1, 2, 3, 4, 5 };
for (auto&& number : myArray)
{
std::cout << number << std::endl;
}
return 0;
}
```

清单 2-17 创建 `constexpr` 类构造函数

清单 2-17 中的代码能够在 `constexpr` 语句中创建对象并调用方法。这是可行的，因为 `MyClass` 的构造函数被声明为 `constexpr` 构造函数。到目前为止展示的 `constexpr` 代码都与 C++11 编译器兼容。C++17 标准放宽了 C++11 中存在的许多限制，而 C++20 将增加更多功能。C++11 的 `constexpr` 语句不允许执行许多普通 C++ 代码可以做的事情。例如，创建变量和使用 `if` 语句。清单 2-18 中的代码展示了一个 C++14 的 `constexpr` 函数，可用于限制 `array` 的最大大小。

```cpp
#include 
#include 
#include 
constexpr uint32_t ArraySizeFunction(uint32_t parameter)
{
uint32_t value{ parameter };
if (value > 10 )
{
value = 10;
}
return value;
}
int main()
{
constexpr uint32_t ARRAY_SIZE{ ArraySizeFunction(15) };
std::array myArray{ 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 };
for (auto&& number : myArray)
{
std::cout << number << std::endl;
}
return 0;
}
```

清单 2-18 使用 C++14 `constexpr` 函数

作为最后一个非常简单的例子，使用此特性实际上并不会返回一个常量，但它能使代码的可读性和未来的兼容性（以及其他方面）更加清晰。下面的示例将展示这个常量实际上并非看上去那样。

```cpp
#include 
using namespace std;
int reg_const()
{     return 999; }
constexpr int new_const()
{     return 999; }
int main() {
const int first = reg_const();
int second = new_const();
second = 1;  // 从技术上讲，常量不应被修改
cout << first << " != to " << second << endl;
return 0; }
```

清单 2-19 常量并非如其所是的示例

## 配方 2-6：使用 Lambda 表达式

### 问题

你希望编写使用未命名函数对象的程序。

### 解决方案

C++ 提供了 lambda 表达式，可用于创建闭包，并能在代码中传递。

## 工作原理

C++11 引入的 lambda 语法起初可能会让人有些困惑。清单 2-20 展示了一个简单示例程序，它使用 lambda 来打印数组中的所有值。

```
#include 
#include 
#include 
#include 
int main()
{
using MyArray = std::array;
MyArray myArray{ 1, 2, 3, 4, 5 };
std::for_each(myArray.cbegin(),
myArray.cend(),
[](auto&& number) {
std::cout << number << std::endl;
});
return 0;
}
清单 2-20
使用 Lambda 打印数组值
```

这段代码展示了如何在 C++ 源代码中定义 lambda。lambda 的语法如下：

```
[] () {};
```

花括号代表捕获块。lambda 使用捕获块来捕获现有变量，以便在 lambda 内部使用。清单 2-20 中的代码不需要捕获任何变量，因此它是空的。圆括号代表参数块，与普通函数中的用法相同。清单 2-20 中的 lambda 有一个类型为 `auto&&` 的参数。`std::for_each` 算法会将给定的函数应用于序列中的每个元素。这里的函数实际上是一个闭包，它是由编译器在遇到 lambda 语法时创建，并传递给 `for_each` 函数的。这里有一个微妙的术语差异，你应该熟悉一下。lambda 是定义匿名或未命名函数的源代码结构。编译器使用这种语法从 lambda 创建一个闭包对象。

闭包可以通过变量来引用，如清单 2-21 所示。

```
#include 
#include 
#include 
#include 
#include 
int main()
{
using MyArray = std::array;
MyArray myArray{ 1, 2, 3, 4, 5 };
auto myClosure = [](auto&& number) {
std::cout << number << std::endl;
};
std::cout << typeid(myClosure).name() << std::endl;
std::for_each(myArray.begin(),
myArray.end(),
myClosure);
return 0;
}
清单 2-21
在变量中引用闭包
```

清单 2-21 中的示例将 lambda 捕获到一个 `auto` 类型的变量中。图 2-5 显示了这段代码生成的输出。

![../images/326982_2_En_2_Chapter/326982_2_En_2_Fig5_HTML.jpg](img/326982_2_En_2_Fig5_HTML.jpg)

图 2-5

将闭包传递给 `typeid` 时输出的类型

图 2-5 显示了清单 2-21 中 `myClosure` 变量存储的闭包类型。这里自动生成的类型并不是特别有用；不过，C++ 确实提供了一种传递任何可像函数一样调用的对象类型的方法。`function` 模板定义在 `functional` 头文件中，是 STL 的一部分。该模板接受对象所代表的函数的签名。你可以在清单 2-22 中看到这段代码的样子。

```
#include 
#include 
#include 
#include 
#include 
#include 
using MyArray = std::array;
void PrintArray(const std::function& myFunction)
{
MyArray myArray{ 1, 2, 3, 4, 5 };
std::for_each(myArray.begin(),
myArray.end(),
myFunction);
}
int main()
{
auto myClosure = [](auto&& number) {
std::cout << number << std::endl;
};
std::cout << typeid(myClosure).name() << std::endl;
PrintArray(myClosure);
return 0;
}
清单 2-22
将闭包传递给函数
```

现在，你可以创建闭包，并使用如清单 2-22 所示的 `function` 模板在程序中传递它们。这让你可以为程序添加一些在 C++98 中难以实现的功能。清单 2-23 展示了一种通过 lambda 使用捕获块将数组复制到 `vector` 中的方法。

```
#include 
#include 
#include 
#include 
#include 
#include 
#include 
using MyArray = std::array;
using MyVector = std::vector;
void PrintArray(const std::function& myFunction)
{
MyArray myArray{ 1, 2, 3, 4, 5 };
std::for_each(myArray.begin(),
myArray.end(),
myFunction);
}
int main()
{
MyVector myCopy;
auto myClosure = &myCopy {
std::cout << number << std::endl;
myCopy.push_back(number);
};
std::cout << typeid(myClosure).name() << std::endl;
PrintArray(myClosure);
std::cout << std::endl << "我的副本: " << std::endl;
std::for_each(myCopy.cbegin(),
myCopy.cend(),
[](auto&& number){
std::cout << number << std::endl;
});
return 0;
}
清单 2-23
使用 Lambda 捕获功能
```

清单 2-23 中的代码使用了 lambda 捕获，在闭包中存储了对对象 `myCopy` 的引用。然后可以在 lambda 内部使用这个对象，并将数组的每个成员推入其中。`main` 函数最后打印 `myCopy` 存储的所有值，以证明闭包与 main 共享了同一个 `vector`，这得益于引用捕获。捕获通过 `&` 运算符指定为引用捕获。如果省略了 `&`，`vector` 将被复制到闭包中，而 `main` 中的 `myCopy vector` 将保持为空。

按值捕获 `myCopy` 而不是按引用捕获会导致另一个问题。编译器为 lambda 创建的类型将不再与用于声明函数签名的参数兼容。清单 2-24 展示了使用按值捕获来复制 `myCopy` 的 lambda。

```
#include 
#include 
#include 
#include 
#include 
#include 
#include 
using MyArray = std::array;
using MyVector = std::vector;
void PrintArray(const std::function& myFunction)
{
MyArray myArray{ 1, 2, 3, 4, 5 };
std::for_each(myArray.begin(),
myArray.end(),
myFunction);
}
int main()
{
MyVector myCopy;
auto myClosure = myCopy {
std::cout << number << std::endl;
myCopy.push_back(number);
};
std::cout << typeid(myClosure).name() << std::endl;
PrintArray(myClosure);
std::cout << std::endl << "我的副本: " << std::endl;
std::for_each(myCopy.cbegin(),
myCopy.cend(),
[](auto&& number){
std::cout << number << std::endl;
});
return 0;
}
清单 2-24
按值捕获 myCopy
```

清单 2-24 中的代码无法编译，Clang 和 VS 编译器不太可能给出有意义或有帮助的错误信息。在 Windows 上使用 Cygwin 尝试编译这段代码时，Clang 提供了以下错误输出。

```
$ make
clang++ -g -std=c++1y main.cpp -o main
main.cpp:26:13: error: no matching member function for call to 'push_back'
myCopy.push_back(number);
~~~~~~~^~~~~~~~~
/usr/lib/gcc/i686-pc-cygwin/4.9.2/include/c++/functional:2149:27: note: in instantiation of function template
specialization 'main()::::operator()' requested here
using _Invoke = decltype(__callable_functor(std::declval())
^
/usr/lib/gcc/i686-pc-cygwin/4.9.2/include/c++/functional:2158:2: note: in instantiation of template type alias
'_Invoke' requested here
using _Callable
^
/usr/lib/gcc/i686-pc-cygwin/4.9.2/include/c++/functional:2225:30: note: in instantiation of template type alias
'_Callable' requested here
typename = _Requires, void>>
^
/usr/lib/gcc/i686-pc-cygwin/4.9.2/include/c++/functional:2226:2: note: in instantiation of default argument for
'function >' required here
function(_Functor);
^~~~~~~~
/usr/lib/gcc/i686-pc-cygwin/4.9.2/include/c++/functional:2226:2: note: while substituting deduced template arguments
into function template 'function' [with _Functor = , $1 = ]
function(_Functor);
^
/usr/lib/gcc/i686-pc-cygwin/4.9.2/include/c++/bits/stl_vector.h:913:7: note: candidate function not viable: 'this'
argument has type 'const MyVector' (aka 'const vector'), but method is not marked const
push_back(const value_type& __x)
^
/usr/lib/gcc/i686-pc-cygwin/4.9.2/include/c++/bits/stl_vector.h:931:7: note: candidate function not viable: 'this'
argument has type 'const MyVector' (aka 'const vector'), but method is not marked const
push_back(value_type&& __x)
^
main.cpp:30:5: error: no matching function for call to 'PrintArray'
PrintArray(myClosure);
^~~~~~~~~~
main.cpp:12:6: note: candidate function not viable: no known conversion from '' to 'const
std::function' for 1st argument
void PrintArray(const std::function& myFunction)
^
2 errors generated.
makefile:2: recipe for target 'main' failed
make: *** [main] Error 1
```

鉴于 Clang 输出的冗长且令人困惑的错误信息，你可能会认为这段代码离可工作状态还很远；然而，你可能会惊讶地发现，这可以用一个关键字 `mutable` 来解决。清单 2-25 展示了处于正确编译状态的代码。

```
#include 
#include 
#include 
#include 
#include 
#include 
#include 
using MyArray = std::array;
using MyVector = std::vector;
void PrintArray(const std::function& myFunction)
{
MyArray myArray{ 1, 2, 3, 4, 5 };
std::for_each(myArray.begin(),
myArray.end(),
myFunction);
}
int main()
{
MyVector myCopy;
auto myClosure = myCopy mutable {
std::cout << number << std::endl;
myCopy.push_back(number);
};
std::cout << typeid(myClosure).name() << std::endl;
PrintArray(myClosure);
std::cout << std::endl << "我的副本: " << std::endl;
std::for_each(myCopy.cbegin(),
myCopy.cend(),
[](auto&& number){
std::cout << number << std::endl;
});
return 0;
}
清单 2-25
创建一个可变的闭包
```

清单 2-25 包含了前面代码中所有错误输出的解决方案。`mutable` 关键字用于告诉编译器，lambda 函数应生成一个包含按值复制的非 `const` 成员的闭包。

编译器在遇到 lambda 函数时创建的闭包默认是 `const` 的。这导致编译器为闭包创建的类型无法再隐式转换为标准函数指针。当你尝试使用 lambda 函数生成一个不适合代码类型的闭包时，编译器生成的错误信息可能会异常令人困惑，因此除了正确学习如何使用 lambda 函数并在工作时频繁编译以发现编译器无法处理的更改之外，没有真正的解决方案。

清单 2-26 展示了构建一个使用 lambda 函数将 `array` 复制到 `vector` 中的可工作程序所需的代码。它向后兼容到 C++11。

```
#include 
#include 
#include 
#include 
#include 
#include 
#include 
using MyArray = std::array;
using MyVector = std::vector;
void PrintArray(const std::function& myFunction)
{
MyArray myArray{ 1, 2, 3, 4, 5 };
std::for_each(myArray.begin(),
myArray.end(),
myFunction);
}
int main()
{
MyVector myCopy;
auto myClosure = &myCopy {
std::cout << number << std::endl;
myCopy.push_back(number);
};
std::cout << typeid(myClosure).name() << std::endl;
PrintArray(myClosure);
std::cout << std::endl << "我的副本: " << std::endl;
std::for_each(myCopy.cbegin(),
myCopy.cend(),
[](const MyVector::value_type& number){
std::cout << number << std::endl;
});
return 0;
}
清单 2-26
一个兼容 C++11 的 Lambda 函数
```

清单 2-26 中的代码可以在 C++11 编译器上正常工作，但它确实导致 lambda 函数在不同类型之间的可移植性稍差。用于打印 `myCopy` 中值的 lambda 函数现在只能与 `MyVector::value_type` 定义的类型一起使用，而 C++14 版本可以重用于任何可以作为输入传递给 `cout` 的类型。当然，不要尝试用 C++98 编译这段代码。至少使用 C++20 或 C++17，在 2020 年可用的编译器方面会好得多。

## 配方 2-7：处理时间

### 问题

您希望编写可移植的程序，使其能够感知当前时间或执行时间。

### 解决方案

现代 C++ 提供了 STL 模板和类，可实现可移植的时间处理能力。

### 工作原理

#### 获取当前日期和时间

C++ 可以轻松访问给定计算机系统中的不同实时时钟。每个时钟的实现可能因您所运行的计算机系统而异；然而，每个时钟的通用用途保持不变。您可以使用 `system_clock` 从系统范围的实时时钟查询当前时间。这意味着您可以在程序运行时使用此类时钟获取计算机的当前日期和时间。清单 2-27 展示了如何实现这一点。

```cpp
#include <iostream>
#include <chrono>
#include <ctime>
using namespace std;
using namespace chrono;
int main()
{
    auto currentTimePoint = system_clock::now();
    auto currentTime = system_clock::to_time_t( currentTimePoint );
    auto timeText = ctime( &currentTime );
    cout << timeText << endl;
    return 0;
}
```

清单 2-27
获取当前日期和时间（注意：如果使用 MS Visual Studio，您将收到一条警告）

清单 2-27 中的程序展示了如何从 `system_clock` 检索当前时间。您可以通过 `system_clock::now` 方法实现这一点。`now` 返回的对象是一个 `time_point`，其中包含从某个纪元开始的时间偏移表示。纪元是系统用来偏移所有其他时间的参考时间。通过在时间处理中始终使用同一个时钟，您无需担心纪元问题。但是，如果不同系统使用不同的纪元，则一个计算机上的时间可能无法直接转移到另一台计算机。

`time_point` 结构无法直接打印，也没有方法将其转换为字符串；不过，该类确实提供了一个将 `time_point` 对象转换为 `time_t` 对象的方法。`time_t` 类型是一种旧的 C 类型，可以使用 `ctime` 函数将其转换为字符串表示形式。运行此程序的结果如图 2-6 所示。

![../images/326982_2_En_2_Chapter/326982_2_En_2_Fig6_HTML.jpg](img/326982_2_En_2_Fig6_HTML.jpg)

图 2-6

打印到终端的当前时间

#### 比较时间

您还可以使用 STL 时间功能来比较两个时间。清单 2-28 展示了如何将一个时间与另一个时间进行比较。

```cpp
#include <iostream>
#include <chrono>
#include <thread>
#include <chrono>
using namespace std;
using namespace chrono;
using namespace literals;
int main()
{
    auto startTimePoint = system_clock::now();
    this_thread::sleep_for(5s);
    auto endTimePoint = system_clock::now();
    auto timeTaken = duration_cast<seconds>(endTimePoint - startTimePoint);
    cout << "Time Taken: " << timeTaken.count() << endl;
    return 0;
}
```

清单 2-28
比较时间

清单 2-28 展示了您可以多次调用时钟的 `now` 方法并获取不同的值。程序将时间存入 `startTimePoint` 变量，然后调用当前执行线程的 `sleep_for` 方法。此调用使程序休眠 5 秒，并在恢复后再次调用 `system_clock::now` 方法。此时，您有两个 `time_point` 对象，可以相互相减。然后可以使用 `duration_cast` 将相减的结果转换为具有给定持续时间类型的具体时间。有效的持续时间类型包括 `hours`、`minutes`、`seconds`、`milliseconds`、`microseconds` 和 `nanoseconds`。然后对持续时间对象使用 `count` 方法，以获取两次调用 `now` 之间经过的实际毫秒数。

注意

清单 2-28 中的代码使用了 C++14 标准的用户自定义字面量。传递给 `sleep_for` 的 `5s` 定义了一个 5 秒的字面量。此外，还定义了 `h`（小时）、`min`（分钟）、`s`（秒）、`ms`（毫秒）、`us`（微秒）和 `ns`（纳秒）的字面量。这些字面量都可以应用于整数字面量，以告知编译器您希望创建一个具有给定时间类型的 `duration` 对象的字面量。将 `s` 应用于字符字面量（例如 `"A String"s`）会告知编译器创建一个 `std::string` 类型的字面量。这些字面量定义在 `std::literals` 命名空间中，是 C++14 独有的特性，这意味着它们不能在 C++11 或 C++98 代码中使用。

图 2-7 显示了运行此程序时生成的输出。

![../images/326982_2_En_2_Chapter/326982_2_En_2_Fig7_HTML.jpg](img/326982_2_En_2_Fig7_HTML.jpg)

图 2-7

多次运行清单 2-28 的输出

图 2-7 显示 `sleep_for` 方法并非 100% 精确；但每次运行都相当接近 5000 毫秒。现在您可以看到如何使用 `now` 方法来比较两个 `time_point`，并且不难想象您可以创建一个 `if` 语句，使其仅在经过一定时间后才执行。

清单 2-29 是使用三种不同时钟（系统时钟、稳定时钟和高分辨率时钟）的最终起点。第一种基于当前计算机时钟，第二种也基于当前计算机时钟但不可更改，第三种提供更高分辨率，但 CPU 利用率更高。使用 MS Visual Studio 查看它们的实际效果。

```cpp
#define _CRT_SECURE_NO_WARNINGS //抑制关于 localtime 的警告
#include <chrono>//需要时间特性
#include <iostream>
#include <ctime>//需要 local_time
#include <iomanip>//需要 put_time
using namespace std;
int main()
{     //系统时钟可更改，稳定时钟不可更改，高分辨率时钟提供更高精度
    chrono::system_clock::time_point pc_clock = chrono::system_clock::now(); // 计算机时钟时间
    time_t pc_clock_time = chrono::system_clock::to_time_t(pc_clock);
    cout << "当前时间（系统时钟）：" << ctime(&pc_clock_time);
    
    chrono::steady_clock::time_point steady_clock = chrono::steady_clock::now();
    time_t steady_clock_time = chrono::system_clock::to_time_t(steady_clock);
    cout << "当前时间（稳定时钟）：" << ctime(&steady_clock_time);
    
    chrono::high_resolution_clock::time_point start = chrono::high_resolution_clock::now();
    //做一些计算
    for(int i = 0; i < 1000000; i++);
    chrono::high_resolution_clock::time_point end = chrono::high_resolution_clock::now();
    auto duration = chrono::duration_cast<chrono::nanoseconds>(end - start);
    cout << "高分辨率时钟经过时间：" << duration.count() << " 纳秒!" << endl;

    auto start2 = chrono::high_resolution_clock::now();
    this_thread::sleep_for(chrono::seconds(1));
    auto end2 = chrono::high_resolution_clock::now();
    cout << "sleep_for(1s) 实际耗时：" << chrono::duration_cast<chrono::nanoseconds>(end2 - start2).count() << " 纳秒!" << endl;
    return 0;
}
```

清单 2-29
使用三种时钟类型

### 问题

C++ 区分了 `左值` 引用和 `右值` 引用。您需要理解这些概念才能编写最优的 C++ 程序。

### 解决方案

现代 C++ 包含两种不同的引用运算符：`&`（左值）和 `&&`（右值）。它们与 `移动` 语义协同工作，以减少程序中复制对象所花费的时间。

### 工作原理

*移动*语义是现代 C++ 编程语言的标志性特性之一。其作用被过度夸大了，刚接触现代 C++ 编程的程序员可能会急于一头扎进这个闪亮的新特性，但由于缺乏对何时以及为何使用*右值*引用而非*左值*引用的理解，反而可能使程序变得更糟。

简而言之，*右值*引用应用于在适当的地方替代复制操作，来移动构造或移动赋值对象。*移动*语义不应被用来替代通过常量引用传递参数给方法。*移动*操作可能比复制更快；在最坏的情况下，它可能比复制更慢，并且它总是比通过常量引用传递更慢。本指南将向你展示*左值*引用、*右值*引用、复制和*移动*类构造函数与运算符之间的区别，并展示与每种方式相关的一些性能问题。

清单 2-30 中的代码展示了一个简单类的实现，该类使用一个静态计数器来跟踪任意时刻内存中的对象数量。

```cpp
#include 
using namespace std;
class MyClass
{
private:
static int s_Counter;
int* m_Member{ &s_Counter };
public:
MyClass()
{
++(*m_Member);
}
~MyClass()
{
--(*m_Member);
m_Member = nullptr;
}
int GetValue() const
{
return *m_Member;
}
};
int MyClass::s_Counter{ 0 };
int main()
{
auto object1 = MyClass();
cout << object1.GetValue() << endl;
{
auto object2 = MyClass();
cout << object2.GetValue() << endl;
}
auto object3 = MyClass();
cout << object3.GetValue() << endl;
return 0;
}
清单 2-30
一个统计实例数量的类
```

清单 2-30 中的`s_Counter` `static`成员统计任意时刻内存中存在的该类的活动实例数量。这是通过将`s_Counter`初始化为0，并在`MyClass`构造函数中通过成员整型指针预先递增该值来实现的。`s_Counter`的值也会在`~MyClass`中递减，以确保该数字不会失控增长。当你看到*移动*构造函数实际运行时，这种非常规设置的必要性就会变得清晰。该程序生成的输出如图2-8所示。

![../images/326982_2_En_2_Chapter/326982_2_En_2_Fig8_HTML.jpg](img/326982_2_En_2_Fig8_HTML.jpg)
图 2-8 `s_Counter`变量在运行中

现在你可以扩展`MyClass`以包含一个复制构造函数，并确定这对任意时刻内存中对象数量的影响。清单2-31展示了一个包含`MyClass`复制构造函数的程序。

```cpp
#include 
using namespace std;
class MyClass
{
private:
static int s_Counter;
int* m_Member{ &s_Counter };
public:
MyClass()
{
++(*m_Member);
cout << "Constructing: " << GetValue() << endl;
}
~MyClass()
{
--(*m_Member);
m_Member = nullptr;
cout << "Destructing: " << s_Counter << endl;
}
MyClass(const MyClass& rhs)
: m_Member{ rhs.m_Member }
{
++(*m_Member);
cout << "Copying: " << GetValue() << endl;
}
int GetValue() const
{
return *m_Member;
}
};
int MyClass::s_Counter{ 0 };
MyClass CopyMyClass(MyClass parameter)
{
return parameter;
}
int main()
{
auto object1 = MyClass();
{
auto object2 = MyClass();
}
auto object3 = MyClass();
auto object4 = CopyMyClass(object3);
return 0;
}
清单 2-31 复制 MyClass
```

清单2-31中的代码添加了一个复制构造函数和一个将`object3`复制到`object4`的函数。这导致需要进行两次复制，一次是将`object3`复制到参数，另一次是将参数复制到`object4`。图2-9显示发生了两次复制操作，并且随后也调用了两次析构函数来销毁这些对象。

![../images/326982_2_En_2_Chapter/326982_2_En_2_Fig9_HTML.jpg](img/326982_2_En_2_Fig9_HTML.jpg)
图 2-9 复制构造函数在运行中

*移动*构造函数可用于降低复制构造函数的复杂性。在运行中的对象数量将一样多；然而，由于移动构造函数接收的是*右值*引用类型，你可以安全地对对象进行浅拷贝。*右值*引用是编译器提供的一种保证，即该变量引用的对象是一个临时对象。这意味着你可以自由地“蚕食”该对象，从而比需要保留原有状态时更快地实现复制操作。清单2-32展示了如何向`MyClass`添加一个移动构造函数。

```cpp
#include 
using namespace std;
class MyClass
{
private:
static int s_Counter;
int* m_Member{ &s_Counter };
public:
MyClass()
{
++(*m_Member);
cout << "Constructing: " << GetValue() << endl;
}
~MyClass()
{
if (m_Member)
{
--(*m_Member);
m_Member = nullptr;
cout << "Destructing: " << s_Counter << endl;
}
else
{
cout << "Destroying a moved-from instance" << endl;
}
}
MyClass(const MyClass& rhs)
: m_Member{ rhs.m_Member }
{
++(*m_Member);
cout << "Copying: " << GetValue() << endl;
}
MyClass(MyClass&& rhs)
: m_Member{ rhs.m_Member }
{
cout << hex << showbase;
cout << "Moving: " << &rhs << " to " << this << endl;
cout << noshowbase << dec;
rhs.m_Member = nullptr;
}
int GetValue() const
{
return *m_Member;
}
};
int MyClass::s_Counter{ 0 };
MyClass CopyMyClass(MyClass parameter)
{
return parameter;
}
int main()
{
auto object1 = MyClass();
{
auto object2 = MyClass();
}
auto object3 = MyClass();
auto object4 = CopyMyClass(object3);
return 0;
}
清单 2-32 向 MyClass 添加移动构造函数
```

清单2-32中的代码向`MyClass`添加了一个移动构造函数。这对正在运行的代码产生了直接影响。你可以看到移动构造函数在图2-10中被调用。

![../images/326982_2_En_2_Chapter/326982_2_En_2_Fig10_HTML.jpg](img/326982_2_En_2_Fig10_HTML.jpg)
图 2-10 使用移动构造函数

编译器已经意识到，在`return`语句结束后，清单2-32中参数的状态无需保留。这意味着代码可以调用*移动*构造函数来创建`object4`。这为代码优化创造了可能。这个例子很简单，因此性能提升和内存节省可能微乎其微。如果类更复杂，那么你将节省同时将两个对象保留在内存中所需的内存，以及从一个对象复制到另一个对象所需的时间。这种性能优势可以在清单2-33中看到。请注意，本章前面提到的`high_resolution_clock`和`chrono`特性再次被使用。

```cpp
#include 
#include 
#include 
#include 
using namespace std;
using namespace chrono;
using namespace literals;
class MyClass
{
private:
vector m_String{
"This is a pretty long string that"
" must be copy constructed into"
" copyConstructed!"s
};
int m_Value{ 1 };
public:
MyClass() = default;
MyClass(const MyClass& rhs) = default;
MyClass(MyClass&& rhs) = default;
int GetValue() const
{
return m_Value;
}
};
int main()
{
using MyVector = vector;
constexpr unsigned int ITERATIONS{ 1000000U };
MyVector copyConstructed(ITERATIONS);
int value{ 0 };
auto copyStartTime = high_resolution_clock::now();
for (unsigned int i=0; i<ITERATIONS; ++i)
{
auto obj = MyClass();
copyConstructed[i] = obj;
}
auto copyEndTime = high_resolution_clock::now();
auto copyDuration = duration_cast< milliseconds>(copyEndTime - copyStartTime);
cout << "Copy lasted: " << copyDuration.count() << "ms" << endl;
MyVector moveConstructed(ITERATIONS);
auto moveStartTime = high_resolution_clock::now();
for (unsigned int i=0; i<ITERATIONS; ++i)
{
auto obj = MyClass();
moveConstructed[i] = move(obj);
}
auto moveEndTime = high_resolution_clock::now();
auto moveDuration = duration_cast< milliseconds>(moveEndTime - moveStartTime);
cout << "Move lasted: " << moveDuration.count() << "ms" << endl;
return 0;
}
清单 2-33 比较复制构造函数与移动构造函数
```

清单2-33中的代码使用了`default`关键字来告知编译器，我们希望对该类使用默认构造函数、复制构造函数和*移动*构造函数。这里这样做是有效的，因为`MyClass`不需要手动内存管理或特殊行为。我们只想构造、复制或移动成员`m_String`和`m_Value`。使用`m_Value`变量是为了尝试防止编译器过度优化我们的示例并产生意外结果。你可以从图2-11中看到，在此实例中，*移动*构造函数比复制构造函数更快。

![../images/326982_2_En_2_Chapter/326982_2_En_2_Fig11_HTML.jpg](img/326982_2_En_2_Fig11_HTML.jpg)
图 2-11 展示移动构造函数可以比复制构造函数更快

## 配方 2-9：使用托管指针

### 问题

你希望在 C++ 程序中自动化管理内存的任务。

### 解决方案

现代 C++ 提供了自动管理动态分配内存的能力。

## 工作原理

### 使用 `unique_ptr`

C++ 提供了三种智能指针类型，可用于自动管理动态分配对象的生命周期。清单 2-34 展示了 `unique_ptr` 的使用方法。

```cpp
#include <iostream>
#include <memory>
using namespace std;
class MyClass
{
private:
    int m_Value{ 10 };
public:
    MyClass()
    {
        cout << "MyClass()" << endl;
    }
    int GetValue() const { return m_Value; }
};

int main()
{
    unique_ptr<MyClass> uniquePointer{ make_unique<MyClass>() };
    cout << uniquePointer->GetValue() << endl;
    return 0;
}
```

清单 2-34
使用 `unique_ptr`

清单 2-34 中的代码在不使用 `new` 或 `delete` 的情况下，成功创建并销毁了一个动态分配的对象。`make_unique` 模板负责调用 `new`，而 `unique_ptr` 对象则在 `unique_ptr` 实例超出作用域时负责调用 `delete`。`make_unique` 模板是 C++14 及更高版本的功能。在 C++20 中，部分内存库功能已被弃用，并新增了一些功能。

独占指针正如其名：它们是独占的，因此你的代码中不能有多个 `unique_ptr` 实例同时指向同一个对象。它通过禁止对 `unique_ptr` 实例进行复制操作来实现这一点。不过，`unique_ptr` 可以被移动，这允许你在程序中传递 `unique_ptr`。清单 2-35 展示了如何使用移动语义在程序中传递 `unique_ptr`。

```cpp
#include <iostream>
#include <memory>
#include <string>
using namespace std;
class MyClass
{
private:
    string m_Name;
    int m_Value;
public:
    MyClass(const string& name, int value)
        : m_Name{ name }
        , m_Value{ value }
    {
        cout << "MyClass(" << m_Name << ", " << m_Value << ")" << endl;
    }
    string GetName() const { return m_Name; }
};

using MyUniquePtr = unique_ptr<MyClass>;

auto PassUniquePtr(MyUniquePtr ptr)
{
    cout << "PassUniquePtr: " << ptr->GetName() << endl;
    return ptr;
}

int main()
{
    MyUniquePtr uniquePointer{ make_unique<MyClass>("MyClass", 10) };
    auto newUniquePointer = PassUniquePtr(move(uniquePointer));
    if (uniquePointer)
    {
        cout << "Original pointer is still valid." << endl;
    }
    else
    {
        cout << "Original pointer is invalid." << endl;
    }
    cout << newUniquePointer->GetName() << endl;
    return 0;
}
```

清单 2-35
移动 `unique_ptr`

清单 2-35 中的代码将一个 `unique_ptr` 实例移入一个函数。然后该实例又被移出函数，进入第二个 `unique_ptr` 对象。在 `main` 函数中不继续使用同一个 `unique_ptr` 的唯一原因，是为了展示原始实例在被移动后已失效。这一点在检查指针是否有效的 `if` 调用中显而易见——当代码执行时，该检查会失败。`unique_ptr` 可以以这种方式使用，并且实例所指向的对象将在其未被移动而超出作用域时被删除。该程序的输出如图 2-12 所示。

![../images/326982_2_En_2_Chapter/326982_2_En_2_Fig12_HTML.jpg](img/326982_2_En_2_Fig12_HTML.jpg)

图 2-12

有效的 `unique_ptr` 实例在函数间移动

### 使用 `shared_ptr` 实例

`unique_ptr` 赋予你对单个对象的独占所有权，并可在单个指针实例中移动；而 `shared_ptr` 则赋予你对单个对象的共享所有权。其工作原理是：`shared_ptr` 在存储指向对象的指针的同时，还存储一个内部引用计数，并且仅当所有 `shared_ptr` 实例都超出作用域时，才会删除该对象。清单 2-36 展示了 `shared_ptr` 的使用方法。

```cpp
#include <iostream>
#include <memory>
#include <string>
using namespace std;
class MyClass
{
private:
    string m_Name;
    int m_Value;
public:
    MyClass(const string& name, int value)
        : m_Name{ name }
        , m_Value{ value }
    {
        cout << "MyClass(" << m_Name << ", " << m_Value << ")" << endl;
    }
    string GetName() const { return m_Name; }
};

using MySharedPtr = shared_ptr<MyClass>;

auto PassSharedPtr(MySharedPtr ptr)
{
    cout << "PassSharedPtr: " << ptr->GetName() << endl;
    return ptr;
}

int main()
{
    MySharedPtr sharedPointer{ make_shared<MyClass>("MyClass", 10) };
    {
        auto newSharedPointer = PassSharedPtr(sharedPointer);
        if (sharedPointer)
        {
            cout << "Original pointer is still valid. " << sharedPointer->GetName() << endl;
        }
    }
    return 0;
}
```

清单 2-36
使用 `shared_ptr`

清单 2-36 中的 `shared_ptr` 与你之前看到的 `unique_ptr` 不同。`shared_ptr` 可以在程序中复制，并且你可以有多个指针指向同一个对象。这一点如图 2-13 所示，其中可以看到“第一个对象名称”语句的输出。

![../images/326982_2_En_2_Chapter/326982_2_En_2_Fig13_HTML.jpg](img/326982_2_En_2_Fig13_HTML.jpg)

图 2-13

使用 `shared_ptr`

### 使用 `weak_ptr`

现代 C++ 还允许你持有智能指针的弱引用。这使你能够在需要时，只要共享对象存在，就能临时获取指向该共享对象的指针引用。这种跟踪机制有助于实现更好的内存管理。清单 2-37 展示了如何使用 `weak_ptr` 实现这一点。

```cpp
#include <iostream>
#include <memory>
#include <string>
using namespace std;
class MyClass
{
private:
    string m_Name;
    int m_Value;
public:
    MyClass(const string& name, int value)
        : m_Name{ name }
        , m_Value{ value }
    {
        cout << "MyClass(" << m_Name << ", " << m_Value << ")" << endl;
    }
    string GetName() const { return m_Name; }
};

using MySharedPtr = shared_ptr<MyClass>;
using MyWeakPtr = weak_ptr<MyClass>;

auto PassSharedPtr(MySharedPtr ptr)
{
    cout << "PassSharedPtr: " << ptr->GetName() << endl;
    return ptr;
}

int main()
{
    MyWeakPtr weakPtr;
    {
        MySharedPtr sharedPointer{ make_shared<MyClass>("MyClass", 10) };
        weakPtr = sharedPointer;
        {
            auto newSharedPointer = PassSharedPtr(sharedPointer);
            if (sharedPointer)
            {
                cout << "Original pointer is still valid. " << sharedPointer->GetName() << endl;
            }
        }
    }
    auto sharedFromWeak2 = weakPtr.lock();
    if (!sharedFromWeak2)
    {
        cout << "共享指针已超出作用域！" << endl;
    }
    return 0;
}
```

清单 2-37
使用 `weak_ptr`

在清单 2-37 中可以看到，可以将一个 `shared_ptr` 赋值给 `weak_ptr`；但是，你不能通过弱指针直接访问共享对象。相反，弱指针提供了一个 `lock` 方法。`lock` 方法返回一个指向你所引用对象的 `shared_ptr` 实例。如果这个 `shared_ptr` 最终成为指向该对象的最后一个指针，它将在其整个作用域内保持该对象存活。`lock` 方法总是返回一个 `shared_ptr`；然而，如果对象已不存在，`lock` 返回的 `shared_ptr` 在 `if` 测试中会失败。你可以在 `main` 函数的末尾看到这一点——在对象被删除后调用了 `lock`。图 2-14 显示了在此之后，`weak_ptr` 无法获取有效的 `shared_ptr`。

![../images/326982_2_En_2_Chapter/326982_2_En_2_Fig14_HTML.jpg](img/326982_2_En_2_Fig14_HTML.jpg)

图 2-14

`weak_ptr` 无法 `lock` 一个已被删除的对象