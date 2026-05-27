# 10. 内存

内存是现代计算机中一项至关重要的基本资源。你的程序操作的所有数据，都会在某个时刻被存储到 RAM 中，以便处理器在稍后需要完成算法的一部分时进行检索。

因此，对于 C++ 程序员来说，理解你的程序如何以及何时使用不同类型的内存至关重要。本章将介绍三种不同的内存空间，它们的使用方式，以及每种内存空间可能对你的程序产生的潜在性能影响。

## 方案 10-1. 使用静态内存

### 问题

你有一个对象，希望能够在代码中的任何位置访问它。

### 解决方案

静态内存可以被视为全局变量。这些变量及其值可以在任何时间被程序的任何部分访问，换句话说，它们在程序的整个生命周期内都不会超出作用域。

### 工作原理

你使用的编译器会自动在静态内存空间中为你创建的任何全局变量分配内存。静态变量的地址通常可以在可执行文件的地址空间中找到，因此程序的任何部分都可以随时访问它。清单 10-1 展示了一个无符号整数全局变量的示例。

```
#include <iostream>
using namespace std;

unsigned int counter = 0;

void IncreaseCounter()
{
    counter += 10;
    cout << "counter is " << counter << endl;
}

int main()
{
    counter += 5;
    cout << "counter is " << counter << endl;
    IncreaseCounter();
    return 0;
}
```

清单 10-1 一个无符号整数全局变量

清单 10-1 中的变量 `counter` 被声明为全局作用域。其结果是该变量可以在程序的全局范围内被访问。你可以在 `main` 函数和 `IncreaseCounter` 函数中看到这一点。这两个函数都增加了同一个全局变量 `counter` 的值。图 10-1 所示的结果证实了这一点。

![显示修改全局变量结果的输出](img/326982_2_En_10_Fig1_HTML.jpg)

图 10-1 显示修改全局变量结果的输出

全局变量在某些情况下可能很有用，但在其他情况下可能会引发许多问题。技巧 9-4 展示了如何使用静态类成员变量来创建 `Singleton` 对象。静态成员也是一种全局变量，因此可以从程序的任何位置访问。静态变量一个普遍的问题是它们的创建顺序。C++ 标准不保证静态变量会按特定顺序初始化。这可能导致使用多个相互依赖的全局变量的程序因意外的初始化顺序而出现问题甚至崩溃。全局变量在多线程编程中也会引发许多问题，因为多个线程可以同时访问静态地址空间，导致不可预期的结果。通常建议将全局变量的使用降到最低。同样重要的是，同名的局部变量会优先于全局变量，并屏蔽同名的全局变量，如清单 10-1B 所示。

```
#include <iostream>
using namespace std;

unsigned int counter = 0;

void IncreaseCounter()
{
    counter += 10;
    cout << "Global counter is " << counter << endl;
}

int main()
{
    counter += 5;
    cout << "counter is " << counter << endl;
    IncreaseCounter();
    int counter = 999;
    cout << "Local counter is " << counter << endl;
    IncreaseCounter();
    cout << "Local counter is " << counter << endl;
    return 0;
}
```

清单 10-1B 屏蔽全局变量

## 技巧 10-2\. 使用栈内存

### 问题

你需要在函数内部使用临时变量来执行工作所需的内存。

### 解决方案

C++ 程序可以使用一个动态增长和收缩的栈来为局部变量提供临时空间。

### 工作原理

由于 C++ 程序中的所有变量都需要有内存支持，因此函数内部定义的变量会动态创建临时空间。这是通过栈来实现的。当函数被调用时，编译器会添加机器码，分配足够的栈空间来存储该函数所需的所有变量。

栈通过两个寄存器（在基于 x86 的 CPU 上）进行操作，这两个寄存器分别称为 `esp` 和 `ebp`。`esp` 是栈指针，`ebp` 是基址指针。基址指针用于存储上一个栈帧的地址。这使得当前函数在执行完毕后能够返回到正确的栈。`esp` 寄存器用于存储当前栈顶的位置；如果当前函数调用了另一个函数，这允许更新 `ebp`。

在程序栈上为局部变量创建足够空间的过程如代码清单 10-2 所示。

```
push ebp
mov ebp, esp
sub esp 20
```

代码清单 10-2 展示创建 20 字节栈帧的 x86 汇编代码

代码清单 10-2 中的三行 x86 汇编语言展示了 x86 中栈帧创建的基础知识。首先，`push` 指令用于将当前基址指针压入栈中。`push` 指令将 `esp` 向下移动足够远以存储 `ebp` 的值，然后将该值压入栈中。接着，`esp` 的当前值被移入 `ebp`，将基址指针上移到当前栈帧的起始位置。最后一条指令从 `esp` 中减去栈帧的大小。由此可以清楚地看出，在基于 x86 的计算机中，栈是向下增长到 0 的。

然后，程序使用相对于基址指针的偏移量来访问栈中的每个变量。你可以在图 10-2 所示的 Visual Studio 反汇编中看到这三行代码。

![来自 x86 程序的反汇编，展示了栈帧的创建](img/326982_2_En_10_Fig2_HTML.jpg)

图 10-2 来自 x86 程序的反汇编，展示了栈帧的创建

代码清单 10-3 展示了图 10-2 中反汇编所对应的源代码。

```
#include <iostream>
using namespace std;

void Function()
{
    int a = 0;
    cout << a;
}

int main()
{
    Function();
    return 0;
}
```

代码清单 10-3 用于查看反汇编的简单程序

你创建的所有局部变量都分配在栈上。类变量的构造函数在它们被创建时调用，而析构函数则在栈被销毁时调用。代码清单 10-4 展示了一个简单的程序，其中包含一个带有构造函数和析构函数的类。

```
#include <iostream>
using namespace std;

class MyClass
{
public:
    MyClass()
    {
        cout << "Constructor called!" << endl;
    }
    ~MyClass()
    {
        cout << "Destructor called!" << endl;
    }
};

int main()
{
    MyClass myClass;
    cout << "Function body!" << endl;
    return 0;
}
```

代码清单 10-4 栈上的类变量

代码清单 10-4 中变量 `myClass` 的构造函数在初始化时被调用。函数体的其余部分被执行，当变量超出作用域时，类的析构函数被调用。`myClass` 变量在 `return` 语句之后超出作用域。这是因为函数中的局部变量可能用于计算函数的返回值。你可以在图 10-3 中看到代码清单 10-4 的输出。

![运行代码清单 10-4 中代码的输出](img/326982_2_En_10_Fig3_HTML.jpg)

图 10-3 运行代码清单 10-4 中代码的输出

代码清单 10-4 中的代码展示了函数中类变量的创建和销毁。在 C++ 中，也可以控制栈帧的创建。这是通过使用花括号在现有作用域内创建新作用域来实现的。代码清单 10-5 创建了几个不同的作用域，每个作用域都有自己的局部变量。

```
#include <iostream>
using namespace std;

class MyClass
{
private:
    static int m_Count;
    int m_Instance{ -1 };

public:
    MyClass()
    : m_Instance{m_Count++}
    {
        cout << "Constructor called on " << m_Instance << endl;
    }

    ~MyClass()
    {
        cout << "Destructor called on " << m_Instance << endl;
    }
};

int MyClass::m_Count{ 0 };

int main(int argc, char* argv[])
{
    MyClass myClass1;
    {
        MyClass myClass2;
        {
            MyClass myClass3;
        }
    }
    return 0;
}
```

代码清单 10-5 创建多个作用域

代码清单 10-5 中的代码展示了使用花括号在单个函数内创建多个栈帧。类 `MyClass` 包含一个 `static` 变量 `m_Count`，用于跟踪不同的实例。每次创建新实例时，该变量都会进行后置递增，而前置递增后的值则存储在 `m_Instance` 中。每当一个作用域关闭时，就会调用局部变量的析构函数。结果如图 10-4 所示。

![显示具有多个作用域的对象销毁顺序的输出](img/326982_2_En_10_Fig4_HTML.jpg)

图 10-4 显示具有多个作用域的对象销毁顺序的输出

## 方法 10-3：使用堆内存

### 问题

你需要创建一个超出单个局部作用域生命周期的大型内存池。

### 解决方案

C++ 提供了 `new` 和 `delete` 运算符，允许你管理大型的动态分配内存池。

### 工作原理

动态分配内存对许多长期运行的程序至关重要。对于允许用户生成内容或从文件加载资源的程序来说，它是必不可少的。如果没有动态分配内存，要为诸如用于流媒体视频或社交媒体内容的网络浏览器等程序提供足够的内存通常非常困难，甚至是不可能的，因为在创建程序时你无法确定内存需求。

你可以使用 C++ 的 `new` 和 `delete` 运算符在通常称为*堆*的地址空间中分配动态内存。`new` 运算符返回一个指向动态分配内存的指针，该内存的大小足以存储正在创建的变量类型。清单 10-6 展示了 `new` 和 `delete` 运算符的使用方法。

```
#include <iostream>
using namespace std;

int main(int argc, char* argv[])
{
    int* pInt{ new int };
    *pInt = 100;
    cout << hex << "The address at pInt is " << pInt << endl;
    cout << dec << "The value at pInt is " << *pInt << endl;
    delete pInt;
    pInt = nullptr;
    return 0;
}
```

清单 10-6 使用 `new` 和 `delete`

这段代码使用 `new` 运算符分配了足够的内存来存储一个 `int` 变量。`new` 返回一个指针，并存储在变量 `pInt` 中。返回的内存是未初始化的，通常最好在创建时初始化这块内存。你可以在 `main` 中看到这一点，其中使用指针解引用运算符将 `pInt` 指向的内存初始化为 100。

一旦你从堆中分配了内存，就有责任确保它被正确地归还给操作系统。未能做到这一点会导致内存泄漏。内存泄漏会给用户带来问题，通常会导致计算机性能下降、内存碎片化，严重时还会因内存不足而导致计算机崩溃。

你可以使用 `delete` 运算符将堆内存归还给操作系统。该运算符告诉系统，你不再需要最初调用 `new` 时返回的所有内存。在调用 `delete` 之后，程序不应再尝试使用 `new` 返回的内存。这样做会导致未定义行为，通常会导致程序崩溃。由访问已释放内存引起的崩溃通常很难发现，因为它们会出现在你无法以任何方式关联到问题代码的地方。你可以通过将所有指向该内存的指针设置为 `nullptr` 来确保程序不会访问已删除的内存。

清单 10-6 的输出如图 10-5 所示。

![该输出显示了清单 10-6 中动态分配内存的地址和存储的值](img/326982_2_En_10_Fig5_HTML.jpg)

图 10-5 该输出显示了清单 10-6 中动态分配内存的地址和存储的值

清单 10-6 中的 `new` 和 `delete` 运算符用于分配单个对象。还有用于分配多个相同对象的 `new[]` 和 `delete[]` 数组运算符。清单 10-7 展示了数组 `new[]` 和 `delete[]` 运算符的实际应用。

```
#include <iostream>
using namespace std;

class MyClass
{
private:
    int m_Number{ 0 };

public:
    MyClass() = default;
    ~MyClass()
    {
        cout << "Destroying " << m_Number << endl;
    }

    void operator=(const int value)
    {
        m_Number = value;
    }
};

int main(int argc, char* argv[])
{
    const unsigned int NUM_ELEMENTS{ 5 };
    MyClass* pObjects{ new MyClass[NUM_ELEMENTS] };
    pObjects[0] = 100;
    pObjects[1] = 45;
    pObjects[2] = 31;
    pObjects[3] = 90;
    pObjects[4] = 58;

    delete[] pObjects;
    pObjects = nullptr;
    return 0;
}
```

清单 10-7 数组 `new[]` 和 `delete[]` 运算符

清单 10-7 中的代码创建了一个对象数组。`MyClass` 类包含一个重载的赋值运算符来初始化创建的对象，以及一个析构函数来显示数组中元素的销毁顺序。在对象数组上使用标准的 `delete` 运算符可能会给程序带来各种问题，因为标准的 `delete` 运算符只会调用数组中第一个元素的类析构函数。如果你的类分配了自己的内存，那么数组中后续的每个对象都会泄漏其内存。使用 `delete[]` 数组运算符可以确保数组中的每个析构函数都被调用。你可以在图 10-6 中看到数组中每个元素的析构函数都被调用了。

![该输出显示，在使用 delete[] 数组运算符时，每个析构函数都被调用了](img/326982_2_En_10_Fig6_HTML.jpg)

图 10-6 该输出显示，在使用 `delete[]` 数组运算符时，每个析构函数都被调用了

## 方案 10-4：使用自动共享内存

### 问题

你有一个可以被多个具有不同生命周期的系统共享的对象。

### 解决方案

C++ 提供了 `shared_ptr` 模板，它可以在内存不再需要时自动删除它。

### 工作原理

C++ 中动态分配的内存必须由程序员手动删除。这意味着你需要负责确保程序始终按用户期望的方式运行。C++ 提供了 `shared_ptr` 模板，它可以追踪程序中共享同一内存的引用数量，并在不再需要时自动删除该内存。清单 10-8 展示了如何创建共享指针。

```
#include 
#include 
using namespace std;
class MyClass
{
private:
int m_Number{ 0 };
public:
MyClass(int value)
: m_Number{ value }
{
}
~MyClass()
{
cout ;
int main(int argc, char* argv[])
{
SharedMyClass sharedMyClass{ new MyClass(10) };
return 0;
}
清单 10-8
创建共享指针
```

这段代码包含一个类 `MyClass`，它有一个私有整型成员变量。此外，还使用了一个类型别名来表示指向 `MyClass` 对象的 `shared_ptr`。使用类型别名可以使代码编写更简单，并且从长远来看更易于维护。`shared_ptr` 模板本身接受一个参数，用于指定你希望在程序中共享的对象类型。在本例中，你希望共享类型为 `MyClass` 的动态对象。

在 `main` 函数的第一行创建了一个 `SharedMyClass` 实例。该实例通过一个动态分配的 `MyClass` 对象进行初始化。`MyClass` 对象本身被初始化为值 10。`main` 函数体中唯一的其他代码是 `return` 语句。尽管如此，图 10-7 显示，存储在 `sharedMyClass` 中的 `MyClass` 对象的析构函数已被调用。

![../images/326982_2_En_10_Chapter/326982_2_En_10_Fig7_HTML.jpg](img/326982_2_En_10_Fig7_HTML.jpg)

图 10-7

输出显示清单 10-8 中 `MyClass` 的析构函数已被调用

一旦 `shared_ptr` 的最后一个实例超出作用域，`shared_ptr` 模板会自动对其包装的内存调用 `delete`。在本例中，`main` 函数中只有一个 `shared_ptr`；因此，`MyClass` 对象被删除，其析构函数在函数 return 语句执行后被调用。

清单 10-9 展示了如何使用 `shared_ptr` 将共享内存的所有权从一个函数转移到另一个函数，同时仍然保持这种自动清理代码。

```
#include 
#include 
using namespace std;
class MyClass
{
private:
int m_Number{ 0 };
public:
MyClass(int value)
: m_Number{ value }
{
}
~MyClass()
{
cout ;
void ChangeSharedValue(SharedMyClass sharedMyClass)
{
if (sharedMyClass != nullptr)
{
*sharedMyClass = 100;
}
}
int main(int argc, char* argv[])
{
SharedMyClass sharedMyClass{ new MyClass(10) };
ChangeSharedValue(sharedMyClass);
return 0;
}
清单 10-9
在函数间转移动态内存
```

清单 10-9 创建了一个指向 `MyClass` 对象的 `SharedMyClass` 实例，该对象初始化为值 10。然后，`sharedMyClass` 实例通过值传递给 `ChangeSharedValue` 函数。通过值传递 `shared_ptr` 会复制该指针。现在你有两个 `SharedMyClass` 模板的实例，它们都指向同一个 `MyClass` 实例。直到两个 `shared_ptr` 实例都超出作用域后，`MyClass` 的析构函数才会被调用。图 10-8 显示 `MyClass` 实例的初始值已被更改，并且析构函数只被调用了一次。

![../images/326982_2_En_10_Chapter/326982_2_En_10_Fig8_HTML.jpg](img/326982_2_En_10_Fig8_HTML.jpg)

图 10-8

输出显示共享对象存储的值被更改并只被销毁一次

## 方案 10-5：创建单实例动态对象

### 问题

你有一个想要传递的对象，但只希望该对象存在单个实例。

### 解决方案

C++ 提供了 `unique_ptr` 模板，它允许指针实例被转移，但不能被共享。

### 工作原理

`unique_ptr` 是一个模板，可用于存储指向动态分配内存的指针。它与 `shared_ptr` 的不同之处在于，同一时间只能有一个对动态内存的引用。清单 10-10 展示了如何创建 `unique_ptr`。

```
#include 
#include 
using namespace std;
class MyClass
{
private:
int m_Number{ 0 };
public:
MyClass(int value)
: m_Number{ value }
{
}
~MyClass()
{
cout ;
void CreateUniqueObject()
{
UniqueMyClass uniqueMyClass{ make_unique(10) };
}
int main(int argc, char* argv[])
{
cout << "Begin Main!" << endl;
CreateUniqueObject();
cout << "Back in Main!" << endl;
return 0;
}
清单 10-10
创建 unique_ptr
```

清单 10-10 中的 `unique_ptr` 是在一个函数内部创建的，以演示当 `unique_ptr` 超出作用域时，动态创建的对象的实例会被销毁。你可以在图 10-9 的输出中看到这一点。

![../images/326982_2_En_10_Chapter/326982_2_En_10_Fig9_HTML.jpg](img/326982_2_En_10_Fig9_HTML.jpg)

图 10-9

输出显示存储在 `unique_ptr` 中的动态分配对象被销毁

清单 10-10 展示了 `unique_ptr` 可用于在不再需要时自动删除动态分配的内存。但它没有展示 `unique_ptr` 可用于在不同作用域之间转移单个对象的所有权。这一点在清单 10-11 中有所展示。

```
#include 
#include 
using namespace std;
class MyClass
{
private:
int m_Number{ 0 };
public:
MyClass(int value)
: m_Number{ value }
{
}
~MyClass()
{
cout ;
void CreateUniqueObject(UniqueMyClass& referenceToUniquePtr)
{
UniqueMyClass uniqueMyClass{ make_unique(10) };
cout << hex << showbase;
cout << "Address in uniqueMyClass " << uniqueMyClass.get() << endl;
referenceToUniquePtr.swap(uniqueMyClass);
cout << "Address in uniqueMyClass " << uniqueMyClass.get() << endl;
}
int main(int argc, char* argv[])
{
cout << "Begin Main!" << endl;
UniqueMyClass uniqueMyClass;
CreateUniqueObject(uniqueMyClass);
cout << "Address in main's uniqueMyClass " << uniqueMyClass.get() << endl;
cout << dec << noshowbase << "Back in Main!" << endl;
return 0;
}
清单 10-11
在 unique_ptr 实例间转移动态分配的内存
```

清单 10-11 中的代码在 `CreateUniqueObject` 函数中创建了一个 `MyClass` 实例。该函数还接受另一个 `unique_ptr<MyClass>` 的引用，用于将动态分配的对象转移出函数。这种转移是通过 `unique_ptr` 模板提供的 `swap` 函数实现的。当 `main` 函数结束时，所有 `UniqueMyClass` 实例都超出作用域，此时 `MyClass` 的析构函数被调用。你可以在图 10-10 中看到内存的转移和 `MyClass` 实例的销毁顺序。

![../images/326982_2_En_10_Chapter/326982_2_En_10_Fig10_HTML.jpg](img/326982_2_En_10_Fig10_HTML.jpg)

图 10-10

输出显示 `unique_ptr` 的转移及其动态分配内存的销毁

## 方案 10-6：创建智能指针

### 问题

你希望在不支持 `shared_ptr` 和 `unique_ptr` 的系统上使用自动指针管理。

### 解决方案

你可以在`类`中使用成员变量来追踪当前正在使用的数据引用数量。

### 工作原理

`unique_ptr` 和 `shared_ptr` 模板是在 C++11 中被添加到 STL 中的。有些程序在编写时无法使用 C++11 或 STL。在这种情况下，你可以自己编写智能指针的实现。首先，你需要创建一个可用于引用计数的对象。引用计数的工作原理是，每次复制你想要计数的对象时，就将一个整数递增。代码清单 10-12 展示了一个引用计数类的代码。

**代码清单 10-12 引用计数类的代码**

```cpp
class ReferenceCount
{
private:
int m_Count{ 0 };
public:
void Increment()
{
++m_Count;
}
int Decrement()
{
return --m_Count;
}
int GetCount() const
{
return m_Count;
}
};
```

`ReferenceCount` 类非常基础。它仅包含一个用于跟踪计数的成员变量，以及用于增加和减少该计数的方法。`GetCount()` 方法用于提供对计数的访问，以便在调试期间进行打印。

然后，`ReferenceCount` 类被用于一个名为 `SmartPointer` 的模板类中。该类提供了一个模板参数，你可以用它来将模板特化为你想要自动跟踪的对象类型。该类有一个成员变量，是指向被跟踪对象的指针，以及另一个指向 `ReferenceCount` 对象的指针。`ReferenceCount` 对象通过指针访问，以便它可以在多个访问同一动态分配对象的 `SmartPointer` 对象之间共享。你可以在代码清单 10-13 中看到 `SmartPointer` 的代码。

**代码清单 10-13 `SmartPointer` 类**

```cpp
template 
class SmartPointer
{
private:
T* m_Object{ nullptr };
ReferenceCount* m_ReferenceCount{ nullptr };
public:
SmartPointer()
{
}
SmartPointer(T* object)
: m_Object{ object }
, m_ReferenceCount{ new ReferenceCount }
{
m_ReferenceCount->Increment();
cout GetCount() Decrement();
cout & other)
: m_Object{ other.m_Object }
, m_ReferenceCount{ other.m_ReferenceCount }
{
m_ReferenceCount->Increment();
cout GetCount() & operator=(const SmartPointer& other)
{
if (this != &other)
{
if (m_ReferenceCount && m_ReferenceCount->Decrement() == 0)
{
delete m_ReferenceCount;
delete m_Object;
}
m_Object = other.m_Object;
m_ReferenceCount = other.m_ReferenceCount;
m_ReferenceCount->Increment();
}
cout GetCount() && other)
: m_Object{ other.m_Object }
, m_ReferenceCount{ other.m_ReferenceCount }
{
other.m_Object = nullptr;
other.m_ReferenceCount = nullptr;
}
SmartPointer& operator=(SmartPointer&& other)
{
if (this != &other)
{
m_Object = other.m_Object;
m_ReferenceCount = other.m_ReferenceCount;
other.m_Object = nullptr;
other.m_ReferenceCount = nullptr;
}
}
T& operator*()
{
return *m_Object;
}
};
```

你可以在代码清单 10-13 的 `SmartPointer` 类中看到用于存储动态分配对象和 `ReferenceCount` 对象的成员变量。`m_Object` 指针是一个指向抽象模板化类型的指针；这允许 `SmartPointer` 模板跟踪任何类型。

#### 构造函数
`SmartPointer` 中的第一个公有方法是构造函数。一个新的 `SmartPointer` 可以创建为空指针，也可以指向一个已存在的对象。一个空的 `SmartPointer` 将其 `m_Object` 和 `m_ReferenceCount` 都设置为 `nullptr`。另一个构造函数接受一个指向 `T` 的指针，这会初始化一个 `SmartPointer`。在这种情况下，会创建一个新的 `ReferenceCount` 对象来跟踪传递给构造函数的对象的使用情况。这样做的副作用是，一个新的 `SmartPointer` 只能在用对象指针初始化时创建；一个空的 `SmartPointer` 只能从另一个 `SmartPointer` 对象赋值得到。

#### 析构函数
`SmartPointer` 的析构函数会检查该类是否持有一个 `ReferenceCount` 对象（记住，在空的 `SmartPointer` 中它可能是 `nullptr`）。如果持有一个指向 `ReferenceCount` 对象的指针，则其计数会递减。如果计数达到 0，那么你就知道这个 `SmartPointer` 是最后一个引用此动态分配对象的。在这种情况下，你可以自由地删除 `ReferenceCount` 对象和 `SmartPointer` 所持有的对象。

#### 拷贝构造函数
`SmartPointer` 中的下一个方法是`拷贝`构造函数。该方法简单地将传入的 `m_Object` 和 `m_ReferenceCount` 指针从参数复制到正在被拷贝构造的对象中。然后它确保引用计数递增。调用 `Increment()` 是至关重要的，因为现在有两个 `SmartPointer` 对象引用同一个动态分配的对象。如果这里漏掉了对 `Increment()` 的调用，将导致在第一个超出作用域的 `SmartPointer` 的析构函数中调用 `delete`。

#### 赋值运算符
赋值运算符的工作与拷贝构造函数略有不同。在拷贝构造函数中，你可以自由地假设现有对象是新的，因此尚未指向一个现有的对象或 `ReferenceCount` 实例。但在赋值运算符中情况并非如此；因此，有必要考虑这种情况。你可以看到赋值运算符首先检查以确保运算符不是在将对象赋值给自身；在这种情况下，无需执行任何操作。如果正在赋值一个新对象，则会检查 `ReferenceCount` 指针是否有效。如果有效，则调用 `Decrement()`；并且如果返回 0，则删除现有的 `m_ReferenceCount` 和 `m_Object` 指针。`m_Object` 和 `m_ReferenceCount` 指针总是从参数复制到赋值运算符方法中的 `this` 变量中，并在新的 `ReferenceCount` 对象上调用 `Increment()`。

#### 移动构造函数和移动赋值运算符
类中的接下来是`移动`构造函数和`移动`赋值运算符。这些是为了符合 C++ 的五法则而存在的。这是一个编程指南，建议在任何重载了拷贝构造函数或赋值运算符的情况下，你应该重载所有五个：析构函数、拷贝构造函数、赋值运算符、移动构造函数和移动赋值运算符。移动操作本质上是破坏性的，因此不会调用 `Increment()` 或 `Decrement()`。这些是不必要的，因为在两种情况下，参数中的 `m_Object` 和 `m_ReferenceCount` 指针都被设置为 `nullptr`，这意味着它们的析构函数中永远不会调用 `delete`。支持移动构造函数和移动赋值运算符提供了一种更高效的方法来将 `SmartPointer` 对象传入和传出函数。

#### 解引用运算符
最后一个方法提供了对 `SmartPointer` 对象所存储数据的访问。如果在空的 `SmartPointer` 对象上调用此方法，可能会导致崩溃。你应该注意只尝试解引用有效的 `SmartPointer` 实例。

> **注意**
>
> 代码清单 10-14 包含用于演示目的而打印对象状态的调试代码。这些代码可以从工作解决方案中移除。

代码清单 10-14 展示了一个使用 `SmartPointer` 类的完整工作示例。

**代码清单 10-14 使用 `SmartPointer`**

```cpp
#include 
using namespace std;
class ReferenceCount
{
private:
int m_Count{ 0 };
public:
void Increment()
{
++m_Count;
}
int Decrement()
{
return --m_Count;
}
int GetCount() const
{
return m_Count;
}
};
template 
class SmartPointer
{
private:
T* m_Object{ nullptr };
ReferenceCount* m_ReferenceCount{ nullptr };
public:
SmartPointer()
{
}
SmartPointer(T* object)
: m_Object{ object }
, m_ReferenceCount{ new ReferenceCount }
{
m_ReferenceCount->Increment();
cout GetCount() Decrement();
cout & other)
: m_Object{ other.m_Object }
, m_ReferenceCount{ other.m_ReferenceCount }
{
m_ReferenceCount->Increment();
cout GetCount() & operator=(const SmartPointer& other)
{
if (this != &other)
{
if (m_ReferenceCount && m_ReferenceCount->Decrement() == 0)
{
delete m_ReferenceCount;
delete m_Object;
}
m_Object = other.m_Object;
m_ReferenceCount = other.m_ReferenceCount;
m_ReferenceCount->Increment();
}
cout GetCount() && other)
: m_Object{ other.m_Object }
, m_ReferenceCount{ other.m_ReferenceCount }
{
other.m_Object = nullptr;
other.m_ReferenceCount = nullptr;
}
SmartPointer& operator=(SmartPointer&& other)
{
if (this != &other)
{
m_Object = other.m_Object;
m_ReferenceCount = other.m_ReferenceCount;
other.m_Object = nullptr;
other.m_ReferenceCount = nullptr;
}
}
T& operator*()
{
return *m_Object;
}
};
struct MyStruct
{
public:
int m_Value{ 0 };
~MyStruct()
{
cout ;
SmartMyStructPointer PassValue(SmartMyStructPointer smartPointer)
{
SmartMyStructPointer returnValue;
returnValue = smartPointer;
return returnValue;
}
int main(int argc, char* argv[])
{
SmartMyStructPointer smartPointer{ new MyStruct };
(*smartPointer).m_Value = 10;
SmartMyStructPointer secondSmartPointer = PassValue(smartPointer);
return 0;
}
```

代码清单 10-14 展示了一个 `MyStruct` 实例使用 `SmartPointer` 模板在 `main` 和 `PassValue` 函数之间传递的过程。创建了一个类型别名，以确保 `MyStruct` 的 `SmartPointer` 类型有效且在整个过程中易于维护。代码使用了 `SmartPointer` 模板中的构造函数、拷贝构造函数和赋值运算符。只有当最后一个 `SmartPointer` 实例在 `main` 函数末尾超出作用域时，`MyStruct` 对象才会被自动删除。

图 10-11 展示了运行代码清单 10-14 中代码时生成的输出。

![../images/326982_2_En_10_Chapter/326982_2_En_10_Fig11_HTML.jpg](img/326982_2_En_10_Fig11_HTML.jpg)

图 10-11 `SmartPointer` 运行中的工作示例

## 方案 10-7：通过重载 new 和 delete 调试内存问题

### 问题

你的程序中存在一些内存问题，希望为程序中的内存分配与释放操作添加诊断代码。

### 解决方案

C++ 允许使用自定义编写的版本替换 `new` 和 `delete` 运算符。

## 工作原理

C++ 的 `new` 和 `delete` 运算符本质上就是函数调用。全局 `new` 函数的签名如下：

```
void* operator new(size_t size);
```

全局 `delete` 函数的签名如下：

```
void delete(void* ptr);
```

`new` 函数将需要分配的字节数作为参数，而 `delete` 函数则接收一个指向由 `new` 返回的内存地址的指针。这些函数可以被替换，以便为你的程序添加额外的调试信息。清单 10-15 展示了一个在内存分配中添加头部以辅助程序调试的示例。

```
#include 
#include 
using namespace std;
struct MemoryHeader
{
    const char* m_Filename{ nullptr };
    int m_Line{ -1 };
};
void* operator new(size_t size, const char* filename, int line) noexcept
{
    void* pMemory{ malloc(size + sizeof(MemoryHeader)) };
    MemoryHeader* pMemoryHeader{ reinterpret_cast(pMemory) };
    pMemoryHeader->m_Filename = filename;
    pMemoryHeader->m_Line = line;
    return static_cast(static_cast(pMemory)+sizeof(MemoryHeader));
}
void operator delete(void* pMemory) noexcept
{
    char* pMemoryHeaderStart{ reinterpret_cast(pMemory)-sizeof(MemoryHeader) };
    MemoryHeader* pMemoryHeader{ reinterpret_cast(pMemoryHeaderStart) };
    cout m_Filename m_Line << endl;
    free(pMemoryHeader);
}
#define new new(__FILE__, __LINE__)
class MyClass
{
private:
    int m_Value{ 1 };
};
int main(int argc, char* argv[])
{
    int* pInt{ new int };
    *pInt = 1;
    delete pInt;
    MyClass* pClass{ new MyClass };
    delete pClass;
    return 0;
}
// 清单 10-15
// 在内存分配中添加头部
```

这段代码用自定义版本替换了 `new` 和 `delete` 函数。自定义版本的 `new` 不符合标准签名，因此使用宏来替换标准版本。这样做是为了让编译器能够告知自定义的 `new` 函数调用 `new` 时的文件名和行号。这使你能够将每次单独的内存分配追踪到程序源代码中的确切位置。在处理内存问题时，这可能是一个非常实用的调试工具。

自定义的 `new` 函数将 `MemoryHeader` 结构体的大小添加到程序请求的字节数中。然后，它将 `MemoryHeader` 结构体中的 `m_Filename` 指针设置为传递给 `new` 的 `filename` 参数。`m_Line` 成员也类似地设置为传入的 `line` 参数。`new` 返回的地址是用户内存区域的起始地址，不包含 `MemoryHeader` 结构体；这使得你的调试信息可以在内存子系统层面被添加和寻址，并且对程序的其余部分完全透明。

`delete` 函数展示了此调试信息的一个基本用途。它简单地打印出被释放的内存块当初被分配时的行号。它通过从函数接收到的地址中减去头部的大小来获取内存头部的地址。

`new` 宏用于提供一种简单的方法，将 `__FILE__` 和 `__LINE__` 宏传递给重载的 `new` 函数。这些宏被称为 `内置宏`，由大多数现代 C++ 编译器提供。这些宏会被替换为指向使用它们时的文件名和行号的指针。将它们添加到 `new` 宏中，会导致程序中每次调用 `new` 时的文件名和行号都被传递给自定义的 `new` 分配器。

在 `new` 和 `delete` 函数中使用的 `malloc` 和 `free` 函数是 C 风格的内存分配函数。使用它们是为了避免与多种不同类型的 C++ 分配函数发生冲突。清单 10-15 中展示的函数适用于分配单个对象。也可以替换 C++ 的数组 `new` 和 `delete` 函数。当你试图追踪诸如内存泄漏等问题时，替换这些函数至关重要。清单 10-16 展示了这些函数的实际应用。

```
#include 
#include 
using namespace std;
struct MemoryHeader
{
    const char* m_Filename{ nullptr };
    int m_Line{ -1 };
};
void* operator new(size_t size, const char* filename, int line) noexcept
{
    void* pMemory{ malloc(size + sizeof(MemoryHeader)) };
    MemoryHeader* pMemoryHeader{ reinterpret_cast(pMemory) };
    pMemoryHeader->m_Filename = filename;
    pMemoryHeader->m_Line = line;
    return static_cast(static_cast(pMemory)+sizeof(MemoryHeader));
}
void* operator new[](size_t size, const char* filename, int line) noexcept
{
    void* pMemory{ malloc(size + sizeof(MemoryHeader)) };
    MemoryHeader* pMemoryHeader{ reinterpret_cast(pMemory) };
    pMemoryHeader->m_Filename = filename;
    pMemoryHeader->m_Line = line;
    return static_cast(static_cast(pMemory)+sizeof(MemoryHeader));
}
void operator delete(void* pMemory) noexcept
{
    char* pMemoryHeaderStart{ reinterpret_cast(pMemory)-sizeof(MemoryHeader) };
    MemoryHeader* pMemoryHeader{ reinterpret_cast(pMemoryHeaderStart) };
    cout m_Filename m_Line (pMemory)-sizeof(MemoryHeader) };
    MemoryHeader* pMemoryHeader{ reinterpret_cast(pMemoryHeaderStart) };
    cout m_Filename m_Line << endl;
    free(pMemoryHeader);
}
#define new new(__FILE__, __LINE__)
class MyClass
{
private:
    int m_Value{ 1 };
};
int main(int argc, char* argv[])
{
    int* pInt{ new int };
    *pInt = 1;
    delete pInt;
    MyClass* pClass{ new MyClass };
    delete pClass;
    const unsigned int NUM_ELEMENTS{ 5 };
    int* pArray{ new int[NUM_ELEMENTS] };
    delete[] pArray;
    return 0;
}
// 清单 10-16
// 替换数组 new 和 delete 运算符
```

数组 `new` 和 `delete` 运算符的签名与标准 `new` 和 `delete` 运算符的区别仅在于其签名中出现了 `[]` 运算符，如清单 10-16 所示。图 10-12 展示了这段代码生成的输出。

![../images/326982_2_En_10_Chapter/326982_2_En_10_Fig12_HTML.jpg](img/326982_2_En_10_Fig12_HTML.jpg)

图 10-12 展示替换后的 `new` 和 `delete` 运算符使用情况的输出

到目前为止，你在本食谱中看到的 `new` 和 `delete` 函数都是对 `new` 和 `delete` 运算符的全局替换。也可以为特定的类替换 `new` 和 `delete`。你可以将这些函数直接添加到类定义中，当创建和销毁该类型对象的动态实例时，就会使用这些函数。清单 10-17 展示了替换全局 `new`、`new[]`、`delete` 和 `delete[]` 运算符，同时也在 `MyClass` 类定义中添加了 `new` 和 `delete` 运算符的代码。

```
#include 
#include 
using namespace std;
struct MemoryHeader
{
    const char* m_Filename{ nullptr };
    int m_Line{ -1 };
};
void* operator new(size_t size, const char* filename, int line) noexcept
{
    void* pMemory{ malloc(size + sizeof(MemoryHeader)) };
    MemoryHeader* pMemoryHeader{ reinterpret_cast(pMemory) };
    pMemoryHeader->m_Filename = filename;
    pMemoryHeader->m_Line = line;
    return static_cast(static_cast(pMemory)+sizeof(MemoryHeader));
}
void* operator new[](size_t size, const char* filename, int line) noexcept
{
    void* pMemory{ malloc(size + sizeof(MemoryHeader)) };
    MemoryHeader* pMemoryHeader{ reinterpret_cast(pMemory) };
    pMemoryHeader->m_Filename = filename;
    pMemoryHeader->m_Line = line;
    return static_cast(static_cast(pMemory)+sizeof(MemoryHeader));
}
void operator delete(void* pMemory) noexcept
{
    char* pMemoryHeaderStart{ reinterpret_cast(pMemory)-sizeof(MemoryHeader) };
    MemoryHeader* pMemoryHeader{ reinterpret_cast(pMemoryHeaderStart) };
    cout m_Filename m_Line (pMemory)-sizeof(MemoryHeader) };
    MemoryHeader* pMemoryHeader{ reinterpret_cast(pMemoryHeaderStart) };
    cout m_Filename m_Line << endl;
    free(pMemoryHeader);
}
class MyClass
{
private:
    int m_Value{ 1 };
public:
    void* operator new(size_t size, const char* filename, int line) noexcept
    {
        cout << "Allocating memory for MyClass!" << endl;
        return malloc(size);
    }
    void operator delete(void* pMemory) noexcept
    {
        cout << "Freeing memory for MyClass!" << endl;
        free(pMemory);
    }
};
#define new new(__FILE__, __LINE__)
int main(int argc, char* argv[])
{
    int* pInt{ new int };
    *pInt = 1;
    delete pInt;
    MyClass* pClass{ new MyClass };
    delete pClass;
    const unsigned int NUM_ELEMENTS{ 5 };
    MyClass* pArray{ new MyClass[NUM_ELEMENTS] };
    delete[] pArray;
    return 0;
}
// 清单 10-17
// 向 MyClass 添加 new 和 delete 运算符
```

在 `main` 函数中创建 `MyClass` 的单个实例时，会调用 `MyClass` 定义中的 `new` 和 `delete` 运算符。从图 10-13 所示的输出中可以看出这一点。

![../images/326982_2_En_10_Chapter/326982_2_En_10_Fig13_HTML.jpg](img/326982_2_En_10_Fig13_HTML.jpg)

图 10-13 展示在 `MyClass` 中使用成员 `new` 和 `delete` 运算符的输出

## 方案 10-8：计算代码变更对性能的影响

### 问题

您希望确定对代码所做的修改是比现有代码更快还是更慢。当您的代码即将准备进行初始 Alpha 测试时，这可能是确保最终优化的好方法。

### 解决方案

C++ 提供了对计算机系统高性能计时器的访问，以执行高精度计时。

### 工作原理

C++ 编程语言提供了对高分辨率计时器的访问，允许您围绕代码的不同部分进行计时测量。这使您可以记录函数或算法所花费的时间，并在不同版本之间进行比较，以找出最高效、性能最佳的版本。

清单 10-18 展示了用于对循环中三种不同迭代次数进行计时的代码。

```
#include 
#include 
using namespace std;
void RunTest(unsigned int numberIterations)
{
    auto start = chrono::high_resolution_clock::now();
    for (unsigned int i{ 0 }; i (difference).count()
        << " microseconds!" << endl;
}
int main(int argc, char* argv[])
{
    RunTest(10000000);
    RunTest(100000000);
    RunTest(1000000000);
    return 0;
}
// 清单 10-18
// 使用 chrono::high_resolution_timer
```

该清单显示，STL 中的 `chrono` 命名空间提供了一个名为 `high_resolution_clock` 的结构体，其中包含一个名为 `now` 的静态函数。此函数返回一个类型为 `time_point` 的对象，该对象来自 `chrono::system_clock` 结构体。清单 10-18 使用 `auto` 关键字来推导 `RunTest` 函数中 `start` 和 `end` 变量的类型。`start` 和 `end` 都使用 `high_resolution_timer::now` 函数进行初始化，`start` 在 `for` 循环之前，`end` 在 `for` 循环之后。从 `end` 的值中减去 `start` 的值，即可得出函数执行循环所经过的时间。然后使用 `chrono::duration_cast` 模板将 `time_point` 差值变量转换为可读的表示形式，此处为微秒。

`RunTest` 函数从 `main` 函数中被调用了三次。每次调用都有不同数量的循环迭代次数，以表明计时代码可用于判断哪次运行的时间效率最低。图 10-14 显示了在 Intel Core i7-3770 上运行该程序时生成的输出。

![../images/326982_2_En_10_Chapter/326982_2_En_10_Fig14_HTML.jpg](img/326982_2_En_10_Fig14_HTML.jpg)

图 10-14 输出显示，清单 10-18 中对 `RunTest` 的每次后续调用都需要更长的执行时间

`duration_cast` 可用于将系统时间转换为纳秒、毫秒、秒、分钟和小时，以及微秒。在优化许多计算机编程算法时，微秒精度正是您所需要的。在比较内存存储类型对程序效率的影响时，本方案中使用的计时技术将证明非常有用。

## 方案 10-9：理解内存选择对性能的影响

### 问题

您有一个性能不佳的程序，但不确定原因。

### 解决方案

解决现代计算机程序中的性能问题没有银弹。然而，对现代计算机中内存工作原理缺乏理解可能导致程序性能不佳。理解缓存未命中对程序性能的影响将帮助您编写性能更佳的程序。

### 工作原理

现代处理器的速度提升速度远快于内存访问延迟。这导致了一个问题：程序中不良的内存访问模式会严重拖累处理性能。理解如何构建C++程序以有效利用处理器缓存内存，对于编写最高性能的程序至关重要。

在现代计算机系统中，从主内存读写数据可能需要数百个时钟周期。处理器通过实现缓存来缓解这一问题。现代CPU缓存的工作原理是：一次性从主内存将大块数据读取到速度更快的缓存内存中。这些数据块被称为*缓存行*。Intel Core i7-3770处理器的L1缓存行大小为32 KB。处理器会一次性将整个32 KB的数据块读入L1缓存。如果你正在读取或写入的数据不在缓存中，就会发生缓存未命中，处理器必须从L2缓存、L3缓存或系统RAM中检索数据。缓存未命中的代价可能非常高昂，代码中看似无害的错误或选择都可能对性能产生巨大影响。清单10-19包含一个用于初始化数组的循环，以及三个具有不同内存访问模式的循环。

```cpp
#include 
#include 
using namespace std;
const int NUM_ROWS{ 10000 };
const int NUM_COLUMNS{ 1000 };
int elements[NUM_ROWS][NUM_COLUMNS];
int* pElements[NUM_ROWS][NUM_COLUMNS];
int main(int argc, char* argv[])
{
for (int i{ 0 }; i < NUM_ROWS; ++i)
{
for (int j{ 0 }; j < NUM_COLUMNS; ++j)
{
elements[i][j] = 0;
pElements[i][j] = &elements[i][j];
}
}
auto difference = chrono::high_resolution_clock::now() - start;
cout << chrono::duration_cast<chrono::microseconds>(difference).count() << " microseconds!" << endl;
start = chrono::high_resolution_clock::now();
for (int i{ 0 }; i < NUM_ROWS; ++i)
{
for (int j{ 0 }; j < NUM_COLUMNS; ++j)
{
elements[i][j] = 0;
}
}
difference = chrono::high_resolution_clock::now() - start;
cout << chrono::duration_cast<chrono::microseconds>(difference).count() << " microseconds!" << endl;
start = chrono::high_resolution_clock::now();
for (int j{ 0 }; j < NUM_COLUMNS; ++j)
{
for (int i{ 0 }; i < NUM_ROWS; ++i)
{
elements[i][j] = 0;
}
}
difference = chrono::high_resolution_clock::now() - start;
cout << chrono::duration_cast<chrono::microseconds>(difference).count() << " microseconds!" << endl;
start = chrono::high_resolution_clock::now();
for (int j{ 0 }; j < NUM_COLUMNS; ++j)
{
for (int i{ 0 }; i < NUM_ROWS; ++i)
{
*pElements[i][j] = 0;
}
}
difference = chrono::high_resolution_clock::now() - start;
cout << chrono::duration_cast<chrono::microseconds>(difference).count()
<< " microseconds!" << endl;
return 0;
}
// 清单 10-19
// 探索内存访问模式对性能的影响
```

清单10-19中的第一个循环用于设置两个数组。第一个数组直接存储整数值，第二个数组存储指向整数的指针。每个数组都包含10,000 × 1,000个独立元素。

理解多维数组在内存中的布局方式至关重要，这样才能理解为什么这个测试会产生与缓存未命中性能问题相关的结果。一个3 × 2的数组可以想象成如表10-1所示的布局。

**表10-1：一个3 × 2数组的布局**

|     | 列 1 | 列 2 | 列 3 |
| --- | --- | --- | --- |
| **行 1** | 1 | 2 | 3 |
| **行 2** | 4 | 5 | 6 |

但计算机内存并非如此二维。数组的元素在内存中是按表10-1中数字的顺序线性排列的。假设整数大小为4字节，这意味着行2列1的值位于行1列1的值之后12字节处。将行大小扩展到10,000，你就会发现，下一行开头的元素不可能与上一行位于同一个缓存行中。

这一事实使得通过一个简单的循环来测试缓存未命中对性能的影响成为可能。你可以在清单10-18的第二个循环中看到这一点，其中递增的`j`值用于沿着列而不是行进行遍历。第三个循环按正确顺序遍历数组。也就是说，它按内存中的线性顺序遍历行。第四个循环按线性顺序遍历`pElement`数组，但必须解引用指针才能访问数组中存储的值。结果向你展示了第一个循环中未考虑缓存优化的编程的影响，第二个循环中的理想情况，以及第三个循环中不必要的内存间接访问的结果。图10-15展示了这些结果。

![图 10-15](img/326982_2_En_10_Fig15_HTML.jpg)

**图10-15：清单10-19中循环的运行结果**

你可以看到，当我计算机中的处理器以乱序方式遍历数组时，完成一个简单循环所需的时间增加了十倍。此类问题可能导致程序出现卡顿和延迟，让用户和客户对你的软件感到沮丧。涉及指针解引用的情况，其速度也比直接访问整数的情况慢大约两倍。在随意使用动态内存之前，你应该考虑这些影响。

### 方案 10-10：减少内存碎片

#### 问题

你有一个程序需要在长时间内创建大量的小内存分配，这引入了内存碎片问题。

#### 解决方案

你可以创建一个小型块分配器，用于将小分配打包到更大的页面中。

#### 工作原理

将小内存分配捆绑在一起的第一步是创建一个包含更大内存页面的类。本示例向你展示了一种直接的方法，将一个32 KB的内存页面封装到一个类中，并管理来自该内存池的分配。内存的跟踪通过一个布尔值数组实现，该数组知道给定的内存块是空闲的还是正在使用中。当所有当前页面都已满时，会添加新的内存页面。

这种方法的缺点是所有分配的最小大小都是32字节。任何小于32字节的内存请求都会从当前活动的内存页面中分配一个完整的块。当页面完全为空时，它们也会被释放，以确保程序不会增长到高水位线并且从不释放不需要的内存。代码清单10-20展示了`Page`的类定义。在本章后面，你将找到一个完整的工作模型，但现在让我们先看看各个部分。

```cpp
class Page
{
private:
    char m_Memory[1024 * 32];
    bool m_Free[1024];
    Page* m_pNextPage;
public:
    Page();
    ~Page();
    void* Alloc();
    bool Free(void* pMem);
    bool IsEmpty() const;
};
// 代码清单 10-20
// Page 类定义
```

`Page`类定义包含两个数组。有一个`char`数组用于服务内存分配请求。这个内存池是一个字节数组，在本例中大小为32 KB。该内存池中有1,024个独立的块，每个块的大小为32字节。这1,024个块在布尔数组`m_Free`中镜像。该数组用于跟踪给定的块是已分配还是可供分配。`m_pNextPage`指针存储下一个页面的地址。如果当前页面完全被占用，则使用下一个页面来分配块。

该类由五个方法组成：构造函数、析构函数、`Alloc`方法、`Free`方法和`IsEmpty`方法，用于确定页面是否不再使用。代码清单10-21展示了`Page`类的构造函数和析构函数的函数体。

```cpp
Page()
: m_pNextPage{ nullptr }
{
    memset(m_Free, 1, 1024);
}
~Page()
{
    if (m_pNextPage)
    {
        delete m_pNextPage;
        m_pNextPage = nullptr;
    }
}
// 代码清单 10-21
// Page 构造函数和析构函数
```

`Page`构造函数负责将`m_pNextPage`指针初始化为`nullptr`，并将`m_Free`数组中的所有元素设置为`true`。`Page`的析构函数负责在`m_pNextPage`已被分配时删除它所指向的对象。

代码清单10-22展示了`Page::Alloc`方法的代码。

```cpp
void* Alloc()
{
    void* pMem{ nullptr };
    for (unsigned int i = 0; i < 1024; ++i)
    {
        if (m_Free[i])
        {
            pMem = &m_Memory[i * 32];
            m_Free[i] = false;
            break;
        }
    }
    if (pMem == nullptr)
    {
        if (m_pNextPage == nullptr)
        {
            m_pNextPage = new Page();
        }
        pMem = m_pNextPage->Alloc();
    }
    return pMem;
}
// 代码清单 10-22
// Page::Alloc 方法
```

`Alloc`方法负责在页面链表中找到第一个未使用的内存块。第一步是遍历`m_Free`数组并检查每个块，看它当前是否正在使用。如果找到一个空闲块，则将`pMem`返回值设置为该空闲块的地址。该块的布尔值被设置为`false`，以指示该块现在正在使用中。如果找到了空闲块，则跳出循环。

如果未找到空闲块，则必须从另一个内存页面分配内存。如果另一个页面已经创建，则指针`m_pNextPage`已经保存了它的地址。如果没有，则创建一个新页面。然后在`m_pNextPage`上调用`Alloc`方法。此时，`Alloc`方法是递归的。它被重复调用，直到找到一个包含空闲内存块的页面，以便将结果返回给调用代码。从页面返回的内存在不再需要时也必须归还给该页面。代码清单10-23中的`Free`方法负责执行此任务。

```cpp
bool Free(void* pMem)
{
    bool freed{ false };
    bool inPage{ pMem >= m_Memory && pMem < &m_Memory[1024 * 32] };
    if (inPage)
    {
        unsigned int index{ static_cast<unsigned int>(
            reinterpret_cast<char*>(pMem)-reinterpret_cast<char*>(m_Memory))
            / 32 };
        m_Free[index] = true;
        freed = true;
    }
    else if (m_pNextPage)
    {
        freed = m_pNextPage->Free(pMem);
        if (freed && m_pNextPage->IsEmpty())
        {
            Page* old = m_pNextPage;
            m_pNextPage = old->m_pNextPage;
            old->m_pNextPage = nullptr;
            delete m_pNextPage;
        }
    }
    return freed;
}
// 代码清单 10-23
// Page::Free 方法
```

`Page::Free`方法首先检查被释放的内存地址是否包含在当前页面内。它通过将该地址与内存页面的起始地址以及页面中最后一个块的地址进行比较来实现。如果被释放的内存大于或等于页面地址且小于或等于页面中的最后一个块，则该内存是从此页面分配的。在这种情况下，该块的`m_Free`布尔值可以设置回`true`。内存本身不需要被清除，因为`new`不保证其返回的内存中包含的值——这是调用者的责任。

如果在当前`Page`中未找到该内存，则`Free`方法检查该`Page`是否有指向另一个`Page`对象的指针。如果有，则在该`Page`上调用`Free`方法。`Free`方法在本质上与`Alloc`方法一样是递归的。如果对`m_pNextPage`的`Free`调用返回了`true`值，则检查该`Page`现在是否为空。如果是，则可以释放该`Page`。由于`Page`使用简单的链表来跟踪页面，你必须确保不会使链表的尾部成为孤儿。你需要确保当前页面的`m_pNextPage`指针被设置为指向被释放的`Page`的`m_pNextPage`指针。在`Free`方法中调用了`IsEmpty`方法；该方法的函数体如代码清单10-24所示。

```cpp
bool IsEmpty() const
{
    bool isEmpty{ true };
    for (unsigned int i = 0; i < 1024; ++i)
    {
        if (m_Free[i] == false)
        {
            isEmpty = false;
            break;
        }
    }
    return isEmpty;
}
// 代码清单 10-24
// Page::IsEmpty 方法
```

`IsEmpty`方法检查空闲列表以确定页面当前是否正在使用。如果`Page`中的任何块不是空闲的，那么该`Page`就不是空的。页面链表通过另一个名为`SmallBlockAllocator`的类进行访问。这简化了调用代码对页面的管理。代码清单10-25展示了`SmallBlockAllocator`类。

```markdown
# SmallBlockAllocator 实现

以下代码清单 10-25 展示了 `SmallBlockAllocator` 类的完整定义：

```cpp
class SmallBlockAllocator
{
public:
    static const unsigned int BLOCK_SIZE{ 32 };
private:
    static const unsigned int NUM_BLOCKS { 1024 };
    static const unsigned int PAGE_SIZE{ NUM_BLOCKS * BLOCK_SIZE };
    class Page
    {
    private:
        char m_Memory[PAGE_SIZE];
        bool m_Free[NUM_BLOCKS];
        Page* m_pNextPage;
    public:
        Page()
            : m_pNextPage{ nullptr }
        {
            memset(m_Free, 1, NUM_BLOCKS);
        }
        ~Page()
        {
            if (m_pNextPage)
            {
                delete m_pNextPage;
                m_pNextPage = nullptr;
            }
        }
        void* Alloc()
        {
            void* pMem{ nullptr };
            for (unsigned int i = 0; i < NUM_BLOCKS; ++i)
            {
                if (m_Free[i])
                {
                    pMem = &m_Memory[i * BLOCK_SIZE];
                    m_Free[i] = false;
                    break;
                }
            }
            if (pMem == nullptr)
            {
                if (m_pNextPage == nullptr)
                {
                    m_pNextPage = new Page();
                }
                pMem = m_pNextPage->Alloc();
            }
            return pMem;
        }
        bool Free(void* pMem)
        {
            bool freed{ false };
            bool inPage{ pMem >= m_Memory &&
                pMem < &m_Memory[PAGE_SIZE] };
            if (inPage)
            {
                unsigned int index{ static_cast<unsigned int>(
                    reinterpret_cast<char*>(pMem)-
                    reinterpret_cast<char*>(m_Memory)) / BLOCK_SIZE };
                m_Free[index] = true;
                freed = true;
            }
            else if (m_pNextPage)
            {
                freed = m_pNextPage->Free(pMem);
                if (freed && m_pNextPage->IsEmpty())
                {
                    Page* old = m_pNextPage;
                    m_pNextPage = old->m_pNextPage;
                    old->m_pNextPage = nullptr;
                    delete m_pNextPage;
                }
            }
            return freed;
        }
        bool IsEmpty() const
        {
            bool isEmpty{ true };
            for (unsigned int i = 0; i < NUM_BLOCKS; ++i)
            {
                if (m_Free[i] == false)
                {
                    isEmpty = false;
                    break;
                }
            }
            return isEmpty;
        }
    };
    Page m_FirstPage;
public:
    SmallBlockAllocator() = default;
    void* Alloc()
    {
        return m_FirstPage.Alloc();
    }
    bool Free(void* pMem)
    {
        return m_FirstPage.Free(pMem);
    }
};
```

`Page` 类可视为 `SmallBlockAllocator` 的内部类。这有助于确保只有 `SmallBlockAllocator` 本身能作为 `Page` 对象的接口。`SmallBlockAllocator` 首先创建静态常量来控制块的大小以及每个 `Page` 包含的块数量。`SmallBlockAllocator` 对外暴露的唯一公有方法是 `Alloc` 和 `Free`。这两个方法只是对 `Page::Alloc` 和 `Page::Free` 的调用进行封装，并在成员 `m_FirstPage` 上调用。这意味着 `SmallBlockAllocator` 类始终至少分配一页内存用于小对象分配，只要 `SmallBlockAllocator` 处于活动状态，该页面就会常驻在程序中。

# 重载运算符与内存路由

代码清单 10-26 展示了重载的 `new` 和 `delete` 运算符，这些运算符用于将小对象分配路由到 `SmallBlockAllocator`。

```cpp
static SmallBlockAllocator sba;
void* operator new(unsigned int numBytes)
{
    void* pMem{ nullptr };
    if (numBytes <= SmallBlockAllocator::BLOCK_SIZE)
    {
        pMem = sba.Alloc();
    }
    else
    {
        pMem = malloc(numBytes);
    }
    return pMem;
}
void* operator new[](unsigned int numBytes)
{
    void* pMem{ nullptr };
    if (numBytes <= SmallBlockAllocator::BLOCK_SIZE)
    {
        pMem = sba.Alloc();
    }
    else
    {
        pMem = malloc(numBytes);
    }
    return pMem;
}
void operator delete(void* pMemory)
{
    if (!sba.Free(pMemory))
    {
        free(pMemory);
    }
}
void operator delete[](void* pMemory)
{
    if (!sba.Free(pMemory))
    {
        free(pMemory);
    }
}
```

清单 10-26 中的 `new` 和 `new[]` 运算符会检查所分配的字节数是否在 `SmallBlockAllocator` 类支持的块大小范围内。如果请求的内存大小小于或等于 SBA 的块大小，则会在 `static sba` 对象上调用 `Alloc` 方法。如果更大，则使用 `malloc`。两个 `delete` 函数都在 `sba` 上调用 `Free`。如果 `Free` 返回 `false`，则表示要释放的内存不在任何小对象块页面中，此时会使用 `free` 函数释放。

以上涵盖了实现一个简单小对象块分配器所需的全部代码。清单 10-27 展示了一个使用该类的完整可运行示例程序。

# 完整示例程序

```cpp
#include <iostream>
#include <cstring>
using namespace std;

class SmallBlockAllocator
{
public:
    static const unsigned int BLOCK_SIZE{ 32 };
private:
    static const unsigned int NUM_BLOCKS{ 1024 };
    static const unsigned int PAGE_SIZE{ NUM_BLOCKS * BLOCK_SIZE };
    class Page
    {
    private:
        char m_Memory[PAGE_SIZE];
        bool m_Free[NUM_BLOCKS];
        Page* m_pNextPage;
    public:
        Page()
            : m_pNextPage{ nullptr }
        {
            memset(m_Free, 1, NUM_BLOCKS);
        }
        ~Page()
        {
            if (m_pNextPage)
            {
                delete m_pNextPage;
                m_pNextPage = nullptr;
            }
        }
        void* Alloc()
        {
            void* pMem{ nullptr };
            for (unsigned int i{ 0 }; i < NUM_BLOCKS; ++i)
            {
                if (m_Free[i])
                {
                    pMem = &m_Memory[i * BLOCK_SIZE];
                    m_Free[i] = false;
                    break;
                }
            }
            if (pMem == nullptr)
            {
                if (m_pNextPage == nullptr)
                {
                    m_pNextPage = new Page();
                }
                pMem = m_pNextPage->Alloc();
            }
            return pMem;
        }
        bool Free(void* pMem)
        {
            bool freed{ false };
            bool inPage{ pMem >= m_Memory &&
                pMem < &m_Memory[PAGE_SIZE] };
            if (inPage)
            {
                unsigned int index{ static_cast<unsigned int>(
                    reinterpret_cast<char*>(pMem) -
                    reinterpret_cast<char*>(m_Memory)) / BLOCK_SIZE };
                m_Free[index] = true;
                freed = true;
            }
            else if (m_pNextPage)
            {
                freed = m_pNextPage->Free(pMem);
                if (freed && m_pNextPage->IsEmpty())
                {
                    Page* old = m_pNextPage;
                    m_pNextPage = old->m_pNextPage;
                    old->m_pNextPage = nullptr;
                    delete m_pNextPage;
                }
            }
            return freed;
        }
        bool IsEmpty() const
        {
            bool isEmpty{ true };
            for (unsigned int i{ 0 }; i < NUM_BLOCKS; ++i)
            {
                if (m_Free[i] == false)
                {
                    isEmpty = false;
                    break;
                }
            }
            return isEmpty;
        }
    };
    Page m_FirstPage;
public:
    SmallBlockAllocator() = default;
    void* Alloc()
    {
        return m_FirstPage.Alloc();
    }
    bool Free(void* pMem)
    {
        return m_FirstPage.Free(pMem);
    }
};

static SmallBlockAllocator sba;

void* operator new(size_t numBytes, const std::nothrow_t& tag) noexcept
{
    void* pMem{ nullptr };
    if (numBytes <= SmallBlockAllocator::BLOCK_SIZE)
    {
        pMem = sba.Alloc();
    }
    else
    {
        pMem = malloc(numBytes);
    }
    return pMem;
}
void* operator new[](size_t numBytes, const std::nothrow_t& tag) noexcept
{
    void* pMem{ nullptr };
    if (numBytes <= SmallBlockAllocator::BLOCK_SIZE)
    {
        pMem = sba.Alloc();
    }
    else
    {
        pMem = malloc(numBytes);
    }
    return pMem;
}
void operator delete(void* pMemory)
{
    if (!sba.Free(pMemory))
    {
        free(pMemory);
    }
}
void operator delete[](void* pMemory)
{
    if (!sba.Free(pMemory))
    {
        free(pMemory);
    }
}

int main(int argc, char* argv[])
{
    const unsigned int NUM_ALLOCS{ 2148 };
    int* pInts[NUM_ALLOCS];
    for (unsigned int i{ 0 }; i < NUM_ALLOCS; ++i)
    {
        pInts[i] = new int;
        *pInts[i] = i;
    }
    for (unsigned int i{ 0 }; i < NUM_ALLOCS; ++i)
    {
        delete pInts[i];
        pInts[i] = nullptr;
    }
    return 0;
}
```