# 9. 模板

标准模板库（STL）是使用 C++ 提供的一种称为*模板*的语言特性编写的。模板提供了一种方法，你可以用它来编写泛型代码，这些代码可以在编译时特化，以创建各种类型的具体函数和类。模板代码的唯一要求是，能够为程序中用于特化模板的所有类型生成输出。换句话说，你可能有一个模板，它可以比较三个 `int`、三个 `char` 或三个 `float`，但无论如何，它都接受三种要比较的项目类型。本章的其余部分将进一步解释这个有价值的主题。

## 方法 9-1：创建模板函数

### 问题

你想创建一个可以接受不同类型参数并返回不同类型值的函数。

### 解决方案

可以使用方法重载来为你希望支持的每种类型提供不同版本的函数，但这仍然将你限制在所提供的类型对应的函数上。更好的方法是创建一个模板函数，它可以被特化以适用于任何类型。

### 工作原理

C++ 包含一个模板编译器，可用于在编译时将泛型函数定义转换为具体函数。

#### 创建模板函数

模板允许你编写无需指定具体类型的代码。通常情况下，代码会包含你想要操作的类型；代码清单 9-1 展示了一个在常规情况下编写的函数。

```cpp
#include <iostream>
using namespace std;

int Add(int a, int b)
{
    return a + b;
}

int main(int argc, char* argv[])
{
    const int number1{ 1 };
    const int number2{ 2 };
    const int result{ Add(number1, number2) };

    cout << "The result of adding" << endl;
    cout << number1 << endl;
    cout << "to" << endl;
    cout << number2 << endl;
    cout << "is" << endl;
    cout << result;

    return 0;
}
```

代码清单 9-1 一个非模板函数

代码清单 9-1 中的 `Add` 函数是一个标准的 C++ 函数。它接受两个 `int` 参数并返回一个 `int` 值。你可以通过复制该函数并将所有 `int` 引用替换为 `float`，来提供一个该函数的 `float` 版本。然后，你可以对 `string` 以及任何你希望该函数支持的其他类型执行相同操作。这种方法的问题在于，你必须为每种类型重复编写函数，即使函数体保持不变。另一种解决方案是使用模板函数。你可以在代码清单 9-2 中看到 `Add` 的模板版本。

```cpp
template <typename T>
T Add(const T& a, const T& b)
{
    return a + b;
}
```

代码清单 9-2 `Add` 的模板版本

如你所见，`Add` 的模板版本不再使用具体类型 `int`。相反，该函数是在模板块内部定义的。`template` 关键字用于告诉编译器，接下来的代码块应被视为模板。其后是一个尖括号部分（`< >`），用于定义模板使用的任何类型。此示例定义了一个模板类型，由字符 `T` 表示。然后使用 `T` 来指定返回类型以及传递给函数的两个参数的类型。

注意：将参数作为 `const` 引用传递给模板函数是一个好主意。`Add` 的初始实现是按值传递 `int` 类型，但无法保证模板不会被某种类型使用，而这种类型在按值传递时会造成性能损失，例如复制对象。

现在你已经将 `Add` 函数模板化了，你可以在代码清单 9-3 中看到，`main` 函数中的调用代码与代码清单 9-1 中显示的代码并无不同。

```cpp
#include <iostream>
using namespace std;

template <typename T>
T Add(const T& a, const T& b)
{
    return a + b;
}

int main(int argc, char* argv[])
{
    const int number1{ 1 };
    const int number2{ 2 };
    const int result{ Add(number1, number2) };

    cout << "The result of adding" << endl;
    cout << number1 << endl;
    cout << "to" << endl;
    cout << number2 << endl;
    cout << "is" << endl;
    cout << result;

    return 0;
}
```

代码清单 9-3 调用模板 `Add` 函数

代码清单 9-3 在完全相同的位置包含了对 `Add` 函数的调用，与代码清单 9-1 中的代码一致。这是可行的，因为编译器可以隐式推断出模板应使用的正确类型。

#### 显式与隐式模板特化

有时你希望明确指定模板可以使用的类型。代码清单 9-4 展示了一个显式模板特化的示例。

```cpp
#include <iostream>
using namespace std;

template <typename T>
T Add(const T& a, const T& b)
{
    return a + b;
}

template <typename T>
void Print(const T& value1, const T& value2, const T& result)
{
    cout << "The result of adding" << endl;
    cout << value1 << endl;
    cout << "to" << endl;
    cout << value2 << endl;
    cout << "is" << endl;
    cout << result;
    cout << endl << endl;
}

int main(int argc, char* argv[])
{
    const int number1{ 1 };
    const int number2{ 2 };
    const int intResult{ Add(number1, number2) };
    Print(number1, number2, intResult);

    const float floatResult{ Add(static_cast<float>(number1), static_cast<float>(number2)) };
    Print<number1, number2, floatResult);

    return 0;
}
```

代码清单 9-4 显式与隐式模板特化

代码清单 9-4 添加了一个模板 `Print` 函数，该函数接受三个模板化参数。这个函数在 `main` 函数中被调用了两次。第一次调用时，模板类型是隐式推导的。这是可行的，因为传递给函数的所有三个参数都是 `int` 类型；因此，编译器推断出你打算调用模板的 `int` 版本。第二次对 `Print` 的调用是显式的。这是通过在函数名后立即添加包含要使用的类型（此处为 `float`）的尖括号来实现的。由于传递给函数的变量类型不同，这是必要的。这里 `number1` 和 `number2` 都是 `int` 类型，但 `floatResult` 是 `float` 类型；因此，编译器无法推断出模板应使用的正确类型。当我尝试使用隐式特化编译此代码时，Visual Studio 生成了以下错误：

```
error C2782: 'void Print(const T &,const T &,const T &)' : template parameter 'T' is ambiguous
```

## 方案 9-2. 部分特化模板

### 问题

你有一个模板函数，无法针对特定类型进行编译。

### 解决方案

你可以使用部分模板特化来创建模板重载。

### 工作原理

模板函数的主体包含的代码，会对你用于特化该模板的类型提出隐式要求。请考虑代码清单 9-5 中的代码。

```cpp
#include <iostream>
using namespace std;

template <typename T>
T Add(const T& a, const T& b)
{
    return a + b;
}

template <typename T>
void Print(const T& value1, const T& value2, const T& result)
{
    cout << "The result of adding" << endl;
    cout << value1 << endl;
    cout << "to" << endl;
    cout << value2 << endl;
    cout << "is" << endl;
    cout << result;
    cout << endl << endl;
}

int main(int argc, char* argv[])
{
    const int number1{ 1 };
    const int number2{ 2 };
    const int intResult{ Add(number1, number2) };

    Print(number1, number2, intResult);

    return 0;
}
```

代码清单 9-5 一个模板函数

这段代码对 `Add` 函数和 `Print` 函数所使用的类型提出了两个隐式要求。`Add` 函数要求所使用的类型也能与 `+` 运算符一起使用。`Print` 函数要求所使用的类型可以传递给 `<<` 运算符。`main` 函数使用 `int` 变量来调用这些函数，因此这两个条件都得到了满足。如果你尝试对你创建的某个类使用 `Add` 或 `Print`，那么编译器很可能无法将该类与 `+` 或 `<<` 运算符一起使用。

注意：在这种情况下，“恰当”的解决方案是添加重载的 `+` 和 `<<` 运算符，以使原始代码按预期工作。此示例展示了如何使用偏特化来实现相同的结果。

你可以轻松地将代码清单 9-5 更新为使用一个简单的类，如代码清单 9-6 所示。

```cpp
#include <iostream>
using namespace std;

class MyClass
{
private:
    int m_Value{ 0 };

public:
    MyClass() = default;
    MyClass(int value)
        : m_Value{ value }
    {
    }
    MyClass(int number1, int number2)
        : m_Value{ number1 + number2 }
    {
    }
    int GetValue() const
    {
        return m_Value;
    }
};

template <typename T>
T Add(const T& a, const T& b)
{
    return a + b;
}

template <typename T>
void Print(const T& value1, const T& value2, const T& result)
{
    cout << "The result of adding" << endl;
    cout << value1 << endl;
    cout << "to" << endl;
    cout << value2 << endl;
    cout << "is" << endl;
    cout << result;
    cout << endl << endl;
}

int main(int argc, char* argv[])
{
    const MyClass number1{ 1 };
    const MyClass number2{ 2 };
    const MyClass intResult{ Add(number1, number2) };

    Print(number1, number2, intResult);

    return 0;
}
```

代码清单 9-6 将模板与类一起使用

代码清单 9-6 中的代码无法编译。你的编译器将无法找到可与 `MyClass` 类型一起用于 `+` 和 `<<` 的合适运算符。你可以通过使用模板偏特化来解决此问题，如代码清单 9-7 所示。

```cpp
#include <iostream>
using namespace std;

class MyClass
{
private:
    int m_Value{ 0 };

public:
    MyClass() = default;
    MyClass(int value)
        : m_Value{ value }
    {
    }
    MyClass(int number1, int number2)
        : m_Value{ number1 + number2 }
    {
    }
    int GetValue() const
    {
        return m_Value;
    }
};

template <typename T>
T Add(const T& a, const T& b)
{
    return a + b;
}

template <>
MyClass Add(const MyClass& myClass1, const MyClass& myClass2)
{
    return MyClass(myClass1.GetValue(), myClass2.GetValue());
}

template <typename T>
void Print(const T& value1, const T& value2, const T& result)
{
    cout << "The result of adding" << endl;
    cout << value1 << endl;
    cout << "to" << endl;
    cout << value2 << endl;
    cout << "is" << endl;
    cout << result;
    cout << endl << endl;
}

template <>
void Print(const MyClass& value1, const MyClass& value2, const MyClass& result)
{
    cout << "The result of adding" << endl;
    cout << value1.GetValue() << endl;
    cout << "to" << endl;
    cout << value2.GetValue() << endl;
    cout << "is" << endl;
    cout << result.GetValue();
    cout << endl << endl;
}

int main(int argc, char* argv[])
{
    const MyClass number1{ 1 };
    const MyClass number2{ 2 };
    const MyClass intResult{ Add(number1, number2) };

    Print(number1, number2, intResult);

    return 0;
}
```

代码清单 9-7 使用模板偏特化

代码清单 9-7 中的代码添加了 `Add` 和 `Print` 的特化版本。它通过在函数签名中使用空的模板类型说明符和具体的 `MyClass` 类型来实现这一点。你可以在 `Add` 函数中看到这一点，其中传递的参数类型为 `MyClass`，返回值类型也为 `MyClass`。偏特化的 `Print` 函数也传递了对 `MyClass` 变量的 `const` 引用。这些模板函数仍然可以与 `int` 和 `float` 等变量一起使用，但现在也明确支持 `MyClass` 类型。

为完整起见，代码清单 9-8 展示了一种更优的实现，它为 `MyClass` 添加了 `+` 和 `<<` 运算符支持。

```cpp
#include <iostream>
using namespace std;

class MyClass
{
    friend ostream& operator<<(ostream& os, const MyClass& myClass);

private:
    int m_Value{ 0 };

public:
    MyClass() = default;
    MyClass(int value)
        : m_Value{ value }
    {
    }
    MyClass(int number1, int number2)
        : m_Value{ number1 + number2 }
    {
    }
    int GetValue() const
    {
        return m_Value;
    }
    MyClass operator+(const MyClass& myClass) const
    {
        return MyClass(m_Value + myClass.m_Value);
    }
};

ostream& operator<<(ostream& os, const MyClass& myClass)
{
    os << myClass.GetValue();
    return os;
}

template <typename T>
T Add(const T& a, const T& b)
{
    return a + b;
}

template <typename T>
void Print(const T& value1, const T& value2, const T& result)
{
    cout << "The result of adding" << endl;
    cout << value1 << endl;
    cout << "to" << endl;
    cout << value2 << endl;
    cout << "is" << endl;
    cout << result;
    cout << endl << endl;
}

int main(int argc, char* argv[])
{
    const MyClass number1{ 1 };
    const MyClass number2{ 2 };
    const MyClass intResult{ Add(number1, number2) };

    Print(number1, number2, intResult);

    return 0;
}
```

代码清单 9-8 为 `MyClass` 添加 `+` 和 `<<` 运算符支持

这段代码直接为 `MyClass` 添加了对 `+` 运算符的支持。同时还为 `<<` 运算符指定了一个函数，该函数与 `ostream` 类型协同工作。这是可行的，因为 `cout` 与 `ostream`（代表*输出流*）兼容。此函数签名被添加为 `MyClass` 的 `friend`（友元），以便该函数可以访问 `MyClass` 的内部数据。你也可以保留 `GetValue` 访问器，而不将运算符添加为友元函数。*友元*函数可以访问 *private*（私有）和 *protected*（受保护）成员，即使它处于作用域之外，因此它扩展了仅 *public*（公有）和 *private*（私有）访问说明符的功能。

## 方案 9-3：创建类模板

### 问题

你希望创建一个能够存储不同类型变量而无需重复所有代码的类。

### 解决方案

C++ 允许创建支持抽象类型的模板类。

### 工作原理

你可以使用 `template` 说明符将 `class` 定义为模板。`template` 说明符将类型和值作为参数，编译器利用这些参数构建模板代码的特化版本。清单 9-9 展示了一个使用抽象类型和值来构造模板类的示例。

```
#include <iostream>
using namespace std;

template <typename T, int numberOfElements>
class MyArray
{
private:
T m_Array[numberOfElements];
public:
MyArray()
: m_Array{}
{
}
T& operator[](const unsigned int index)
{
return m_Array[index];
}
};

int main(int argc, char* argv[])
{
const unsigned int ARRAY_SIZE{ 5 };
MyArray<int, ARRAY_SIZE> myIntArray;
for (unsigned int i{ 0 }; i < ARRAY_SIZE; ++i)
{
myIntArray[i] = static_cast<int>(i);
}

for (unsigned int i{ 0 }; i < ARRAY_SIZE; ++i)
{
cout << myIntArray[i] << endl;
}

MyArray<float, ARRAY_SIZE> myFloatArray;
for (unsigned int i{ 0 }; i < ARRAY_SIZE; ++i)
{
myFloatArray[i] = static_cast<float>(i)+0.5f;
}

for (unsigned int i{ 0 }; i < ARRAY_SIZE; ++i)
{
cout << myFloatArray[i] << endl;
}

return 0;
}
清单 9-9
创建模板类
```

`class MyArray` 创建了一个类型为 `T` 且包含指定数量元素的 C 风格数组。在编写类时，这两者都是抽象的，并在代码中使用它们时被具体指定。现在，你可以使用 `MyArray` 类来创建任意大小、包含任意数量（可用 `int` 表示）元素的数组。你可以在 `main` 函数中看到实际应用，其中 `MyArray` 类模板被特化，分别创建了一个 `int` 类型数组和一个 `float` 类型数组。图 9-1 展示了运行此代码时生成的输出：两个数组包含不同类型的变量。

![../images/326982_2_En_9_Chapter/326982_2_En_9_Fig1_HTML.jpg](img/326982_2_En_9_Fig1_HTML.jpg)

图 9-1

运行清单 9-9 中代码生成的输出

注意
创建数组模板包装器是一个简单的示例，展示了 STL 提供的 `std::array` 模板的基础。STL 版本支持 STL 迭代器和算法，是比自行编写实现更好的选择。

## 配方 9-4：创建单例

### 问题

你有一个系统，并且希望创建该系统的单个实例，以便从应用程序的多个位置访问它。

### 解决方案

你可以使用模板来创建一个 `Singleton` 基类。

### 工作原理

单例的基础是一个类模板。`Singleton` 类模板包含一个指向抽象类型的 `static` 指针，该指针可用于表示你想要的任何类型的类。使用 `static` 指针的一个副产品是，可以从程序的任何位置访问该类的实例。尽管这可能是一个有用的特性，但你应该小心不要滥用它。清单 9-10 展示了如何创建和使用 `Singleton` 模板。

```
#include <iostream>
#include <cassert>
using namespace std;

template <typename T>
class Singleton
{
private:
static T* m_Instance;
public:
Singleton()
{
assert(m_Instance == nullptr);
m_Instance = static_cast<T*>(this);
}
virtual ~Singleton()
{
m_Instance = nullptr;
}
static T& GetSingleton()
{
return *m_Instance;
}
static T* GetSingletonPtr()
{
return m_Instance;
}
};

template <typename T>
T* Singleton<T>::m_Instance = nullptr;

class Manager
: public Singleton<Manager>
{
public:
void Print() const
{
cout << "Singleton Manager Successfully Printing!";
}
};

int main(int argc, char* argv[])
{
new Manager();
Manager& manager{ Manager::GetSingleton() };
manager.Print();
delete Manager::GetSingletonPtr();
return 0;
}
清单 9-10
单例模板
```

清单 9-10 中的 `Singleton` 类是一个模板类，包含一个指向抽象类型 `T` 的私有静态指针。`Singleton` 构造函数将 `this` 的强制转换赋值给 `m_Instance` 变量。之所以能够以这种方式使用 `static_cast`，是因为你知道对象的类型将是提供给模板的类型。该类的虚析构函数负责将 `m_Instance` 重置为 `nullptr`；此外，还提供了对实例的引用和指针访问器。

然后，清单 9-10 使用此模板创建了一个具有 `Singleton` 能力的 `Manager` 类。它通过创建一个继承自 `Singleton` 的类，并将其自身类型传递给 `Singleton` 模板参数来实现这一点。

注意
将类的类型传递给该类派生自的模板，这被称为`奇异递归模板模式`。

`main` 函数使用 `new` 关键字创建了一个 `Manager`。`Manager` 并未存储为对类的引用或指针。尽管你可以这样做，但更好的做法是直接使用对 `Singleton` 的访问器。你可以通过使用派生类名称的静态函数语法来实现这一点。`main` 函数通过调用 `Manager::GetSingleton` 函数创建了对 `Manager` 实例的引用。

通过调用 `delete` 作用于 `Manager::GetSingletonPtr` 返回的值来删除单例实例。这会导致调用 `~Singleton`，从而清除存储在 `m_Instance` 中的地址，并释放用于存储实例的内存。

注意
此 `Singleton` 类基于 Scott Bilas 最初在《游戏编程精粹》（Charles River Media，2000）中编写的实现。

## 配方 9-5：在编译时计算值

### 问题

你需要计算复杂值，并且希望避免在运行时进行计算。

### 解决方案

模板`元编程`利用 C++ 模板编译器在编译时计算值，从而为用户节省运行时性能。

### 工作原理

模板`元编程`可能是一个难以理解的复杂主题。这种复杂性源于 C++ 模板编译器能力的广度。除了允许你通过从函数和类中抽象出类型来进行泛型编程之外，模板编译器还可以计算值。

对数据进行哈希处理是比较两组数据是否相等的常用方法。其工作原理是在创建数据时生成一个哈希值，然后将该哈希值与数据的运行时版本进行比较。当程序执行时，你可以使用此方法来检测数据文件可执行文件的变化。SDBM 哈希是一种易于实现的哈希函数；代码清单 9-11 展示了 SDBM 哈希算法的普通函数实现。

```
#include <iostream>
#include <string>
using namespace std;

unsigned int SDBMHash(const std::string& key)
{
unsigned int result{ 0 };
for (unsigned int character : key)
{
result = character + (result << 6) + (result << 16) - result;
}
return result;
}

int main(int argc, char* argv[])
{
std::string data{ "Bruce Sutherland" };
unsigned int sdbmHash{ SDBMHash(data) };
cout << "The hash of " << data << " is " << sdbmHash;
return 0;
}
代码清单 9-11
SDBM 哈希算法
```

代码清单 9-11 中的 `SDBMHash` 函数通过遍历提供的数据，并将数据集中的每个字节处理到 `result` 变量中来计算结果。这个函数版本的 `SDBMHash` 对于创建运行时加载的数据的哈希值很有用，但这里提供的数据在编译时就已经是已知的。你可以通过用模板元程序替换此函数来优化程序的执行速度。代码清单 9-12 正是这样做的。

```
#include <iostream>
using namespace std;

template <unsigned int length>
struct SDBMCalculator
{
constexpr static unsigned int Calculate(const char* const stringToHash, unsigned int& value)
{
unsigned int character{
SDBMCalculator<length - 1>::Calculate(stringToHash, value)
};
value = character + (value << 6) + (value << 16) - value;
return stringToHash[length - 1];
}
};

template <>
struct SDBMCalculator<1>
{
constexpr static unsigned int Calculate(const char* const stringToHash, unsigned int& value)
{
return stringToHash[0];
}
};

constexpr unsigned int CalculateValue(const char* const stringToHash)
{
unsigned int length{ 0 };
for (length = 0; stringToHash[length] != '\0'; ++length)
{
}
unsigned int value{ 0 };
SDBMCalculator<length>::Calculate(stringToHash, value);
return value;
}

constexpr unsigned int sdbmHash{ CalculateValue("Bruce Sutherland") };

int main(int argc, char* argv[])
{
cout << "The hash of Bruce Sutherland is " << sdbmHash << endl;
return 0;
}
代码清单 9-12
用模板元程序替换 SDBMHash
```

你可以立即发现，代码清单 9-12 中的代码看起来比代码清单 9-11 中的复杂得多。编写模板元程序所需的语法可读性并不好。`main` 函数现在只有一行代码。哈希值存储在一个常量中，并且没有对任何模板函数进行调用。你可以通过在模板函数中设置断点并运行程序的发布版本来测试这一点。

代码清单 9-12 中的模板元程序通过使用递归来工作。要哈希的数据长度被提供给模板参数，这在初始化 `sdbmHash` 变量时可以看到。这里，向模板传递了 `16`，即字符串 "Bruce Sutherland" 的长度。模板编译器识别到它被提供了可以在编译时求值的数据，因此它会自动在 `CalculateValue` 函数中调用 `Calculate` 元程序函数。这种递归会一直发生，直到遇到终止条件。终止条件是 `Calculate` 的部分特化版本，它被编写为在要哈希的数据长度为 1 时被调用。当达到终止条件时，递归调用开始展开，编译器最终将模板元程序的结果存储在 `sdbmHash` 变量中。你可以使用调试版本来观察模板元程序的运行。编译器不会在调试版本中优化掉模板元程序，这允许你测试代码并单步执行以查看结果。图 9-2 显示了运行代码清单 9-12 中代码的输出。

![../images/326982_2_En_9_Chapter/326982_2_En_9_Fig2_HTML.jpg](img/326982_2_En_9_Fig2_HTML.jpg)

图 9-2

代码清单 9-12 中代码生成的输出，显示了字符串 "Bruce Sutherland" 的 SDBM 哈希值

## 方案 9-6：在编译时计算值

### 问题

你希望扩展你的模板知识，以包含 C++20 的新特性——`概念`。

### 解决方案

MS Visual Studio 19.3 及以上版本支持 C++20 的新特性——`概念`。`概念`扩展了模板的能力。

### 工作原理

如你所见，模板强制执行约束，这些约束指定了模板所需的参数，作为模板设计用于选择重载函数等行为的一部分。因此，C++20 有一个新特性，即`概念`，它们是`命名的需求集合`。每个`概念`是一个谓词或断言，在编译时求值，并用作模板接口满足某个条件的约束。

使用 MS Visual Studio 16.3.4（至少此版本）尝试下一个示例，并确保已将语言标准更改为 C++20/预览工作标准。该程序检查某个东西是否“可哈希”，或者是否能够被分解并存储在数组中。如果不能，它会提供相应的消息。它是否可哈希就是约束。

`关于构建此应用程序的重要说明：`Visual Studio 16.3.4 会在你的 IDE 中给出 IntelliSense 语法错误。这是因为`概念`刚刚集成到 Visual Studio 中，性质非常新。因此，IntelliSense 不知道这个函数，但它确实能工作并且可以正常编译。构建并编译以生成可执行的 Windows 应用程序，并从命令提示符运行它。不要通过“调试：开始执行（不调试）”来构建应用程序。`使用“生成”和“编译”来生成可执行文件`。从命令提示符运行程序后，取消注释 `// foo(foobar{}); // not hashable` 并重新编译。你会注意到，错误提示你刚刚编写的概念的“关联约束未满足”！

```
//概念简单示例
#include <iostream>
#include <string>
#include <functional>
#include <concepts>
using namespace std;

template <typename T>
concept Hashable = requires(T a)
{
{ hash{}(a) } -> convertible_to<size_t>;
};

struct foobar {};/// 这个将不可哈希！

template <Hashable T>
void foo(T);

int main() {
foo("abc 123 this is easy!"s); // 这是可哈希的
// 取消注释下面这行将会报错，因为该
// 对象不像字符串那样是可哈希的。
// foo(foobar{}); // 不可哈希
return 0;
};
代码清单 9-13
C++20 特性概念示例
```