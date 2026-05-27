# 11. 并发

时钟频率指的是微处理器时钟发生器产生脉冲的频率。截至 2020 年，提高时钟频率的主要障碍是芯片散热问题，因为更高的速度会产生更多热量。缩小芯片尺寸可以提高速度并减少热量，但在实现速度的显著提升之前，纳米技术必须取得更大进步。

回到我们对频率的定义，这些“脉冲”或“每秒时钟周期数”用于同步其组件的操作，这是衡量处理器速度的一个指标。随着时间的推移，CPU 性能的提升得益于创新的 CPU 设计以及单芯片上集成多个处理器。对于能够利用并发编程或多线程编程的程序员来说，高级编程能力是可用的。

多线程编程需要注重细节，但此时你已经准备好了。并发程序面临许多陷阱，包括数据不同步导致错误，以及一旦任务需要使用锁来管理访问时可能出现的死锁。本章中的技巧将向你介绍 C++ 提供的 STL 功能的一些实际应用，帮助你编写多线程程序。

## 技巧 11-1. 使用线程执行并发任务

### 问题

你正在编写一个性能不佳的程序，并且希望通过使用系统中的多个处理器来加快执行速度。

### 解决方案

C++ 提供了 `thread` 类型，可用于创建原生操作系统线程。程序线程可以在多个处理器上运行，因此允许你编写能够使用多个 CPU 和 CPU 核心的程序。

### 工作原理

**检测逻辑 CPU 核心数**

C++ 线程库提供了一组功能，让程序能够利用给定计算机系统中的所有核心和 CPU。你应该了解的第一个重要的 C++ 线程能力函数，允许你查询计算机包含的执行单元数量。清单 11-1 展示了 C++ 的 `thread::hardware_concurrency` 方法。

```cpp
#include <iostream>
#include <thread>
using namespace std;

int main()
{
    const unsigned int numberOfProcessors{ thread::hardware_concurrency() };
    cout << "This system can run " << numberOfProcessors << " concurrent tasks" << endl;
    return 0;
}
// 清单 11-1
// thread::hardware_concurrency 方法
```

这段代码使用 `thread::hardware_concurrency` 方法来查询执行该程序的计算机上可以同时运行的线程数量。图 11-1 展示了该程序在我的台式电脑上生成的输出。

![../images/326982_2_En_11_Chapter/326982_2_En_11_Fig1_HTML.jpg](img/326982_2_En_11_Fig1_HTML.jpg)

图 11-1

在 Intel Core i7-3770 上调用 `thread::hardware_concurrency` 的结果

在配备 Intel Core i5-4200U 处理器的 Surface Pro 2 上运行相同的代码，返回值为 4，而 Core i7-3770 返回的是 8。你可以在图 11-2 中看到 Surface Pro 2 给出的结果。

![../images/326982_2_En_11_Chapter/326982_2_En_11_Fig2_HTML.jpg](img/326982_2_En_11_Fig2_HTML.jpg)

图 11-2

在 Surface Pro 2 上运行清单 11-1 的结果

在逻辑核心过少的计算机上运行过多线程，可能会导致计算机无响应，因此在创建程序时务必牢记这一点。这或许可以解释为什么应用程序的最低规格中会列出某个最低处理器要求。

**创建线程**

一旦你确定正在运行的系统可能受益于并发执行，就可以使用 C++ 的 `thread` 类来创建要在多个处理器核心上运行的任务。`thread` 类是一个可移植的内置类型，允许你为任何操作系统编写多线程代码。

> **注意**
>
> `thread` 类是 C++ 编程语言近期新增的特性。它是在 C++11 语言规范中添加的，因此你可能需要检查你所使用的 STL 库的文档，以确保它支持此功能。

`thread` 构造函数使用简单，它接受一个要在另一个 CPU 核心上执行的函数。清单 11-2 展示了一个向控制台输出内容的简单 `thread`。

```cpp
#include <iostream>
#include <thread>
using namespace std;

void ThreadTask()
{
    for (unsigned int i{ 0 }; i < 10; ++i)
    {
        cout << "Output from thread" << endl;
    }
}

int main()
{
    if (thread::hardware_concurrency() > 1)
    {
        thread myThread{ ThreadTask };
        cout << "Output from main" << endl;
        myThread.join();
    }
    else
    {
        cout << "CPU does not have multiple cores." << endl;
    }
    return 0;
}
// 清单 11-2
// 创建一个线程
```

清单 11-2 根据执行该程序的计算机上的逻辑核心数来决定是否创建一个 `thread`。

> **注意**
>
> 大多数操作系统允许你运行的线程数超过处理器数量，但你可能会发现，由于管理多个线程的开销，这样做会降低程序速度。

如果 CPU 有多个逻辑核心，程序就会创建一个名为 `myThread` 的 `thread` 对象。`myThread` 变量用一个指向函数的指针进行初始化。这个函数将在 `thread` 上下文中执行，并且很可能在与 `main` 函数不同的 CPU 线程上执行。

`ThreadTask` 函数包含一个 `for` 循环，该循环多次向控制台输出内容。`main` 函数也向控制台输出内容。其目的是展示这两个函数是并发运行的。你可以在图 11-3 中看到这一点，其中 `main` 的输出出现在 `ThreadTask` 输出的中间。

![../images/326982_2_En_11_Chapter/326982_2_En_11_Fig3_HTML.jpg](img/326982_2_En_11_Fig3_HTML.jpg)

图 11-3

输出显示清单 11-2 中的 `main` 和 `ThreadTask` 正在并发运行

**清理线程**

清单 11-2 中的 `main` 函数立即调用了 `thread` 的 `join` 方法。`join` 方法用于通知当前 `thread` 等待附加线程结束执行后再继续。这一点很重要，因为 C++ 程序需要销毁自己的线程以防止发生泄漏。在 `thread` 对象上调用析构函数并不会销毁当前正在执行的 `thread` 上下文。清单 11-3 展示了修改后的代码，其中没有对 `myThread` 调用 `join`。

```cpp
#include <iostream>
#include <thread>
using namespace std;

void ThreadTask()
{
    for (unsigned int i{ 0 }; i < 10; ++i)
    {
        cout << "Output from thread" << endl;
    }
}

int main()
{
    if (thread::hardware_concurrency() > 1)
    {
        thread myThread{ ThreadTask };
        cout << "Output from main" << endl;
    }
    else
    {
        cout << "CPU does not have multiple cores." << endl;
    }
    return 0;
}
// 清单 11-3
// 忘记在线程上调用 join
```

这段代码导致 `myThread` 对象在 `ThreadTask` 函数完成执行之前就离开了作用域。这可能会导致程序中发生 `thread` *泄漏*，最终可能导致程序或操作系统变得不稳定。在 Linux 命令行上运行的程序将失败，并显示图 11-4 中所示的错误。

![../images/326982_2_En_11_Chapter/326982_2_En_11_Fig4_HTML.jpg](img/326982_2_En_11_Fig4_HTML.jpg)

图 11-4

当 `thread` 析构函数在完成前被调用时，Linux 显示的错误

如你所见，这个警告描述性不强，而且在使用其他操作系统和库时，也无法保证你会收到任何警告。因此，了解你的 `thread` 的生命周期并确保妥善处理它们非常重要。

一种方法是使用 `join` 方法让程序等待 `thread` 完成后再关闭它们。C++ 还提供了第二种选择：`detach` 方法。清单 11-4 展示了 `detach` 方法的使用。

```cpp
#include <iostream>
#include <thread>
using namespace std;

void ThreadTask()
{
    for (unsigned int i = 0; i < 10; ++i)
    {
        cout << "Output from thread" << endl;
    }
}

int main()
{
    if (thread::hardware_concurrency() > 1)
    {
        thread myThread{ ThreadTask };
        cout << "Output from main" << endl;
        myThread.detach();
    }
    else
    {
        cout << "CPU does not have multiple cores." << endl;
    }
    return 0;
}
// 清单 11-4
// 使用 detach 方法
```

清单 11-4 展示了 `detach` 方法可以替代 `join` 使用。`join` 方法会使程序等待正在运行的 `thread` 完成后再继续，但 `detach` 方法不会。`detach` 方法允许你创建生命周期超过程序执行的 `thread`。这对于需要长时间跟踪时间的系统任务可能很有用；然而，我怀疑日常程序是否会用上这个方法。此外，还存在程序泄漏已分离且无法回收这些任务的 `thread` 的风险。一旦 `thread` 中的执行上下文被分离，你就再也无法重新附加它。

## 配方 11-2. 创建线程作用域变量

### 问题

你的对象类在其实现中使用了静态数据，并且你希望将它们与 `thread` 一起使用。

### 解决方案

C++ 提供了 `thread_local` 说明符，允许计算机在每个线程的基础上创建静态数据的实例。

## 工作原理

在介绍如何使用 `thread_local` 之前，我们先逐步分析一个可能出现此问题的场景，以便你清晰地看到问题所在，以及解决方案本身可能引发的麻烦。清单 11-5 包含一个类，它使用静态对象向量来避免频繁调用 `new` 和 `delete`。

```cpp
#include <iostream>
#include <vector>
#include <stack>
#include <cstdint>
#include <cstdlib>
using namespace std;

class MyManagedObject
{
private:
    static const unsigned int MAX_OBJECTS{ 4 };
    using MyManagedObjectCollection = vector<MyManagedObject>;
    static MyManagedObjectCollection s_ManagedObjects;
    static stack<size_t> s_FreeList;
    unsigned int m_Value{ 0xFFFFFFFF };

public:
    MyManagedObject() = default;
    MyManagedObject(unsigned int value)
        : m_Value{ value }
    {
    }
    void* operator new(size_t numBytes)
    {
        void* objectMemory{};
        if (s_ManagedObjects.capacity() > s_ManagedObjects.size())
        {
            size_t index{ 0xFFFFFFFF };
            if (s_FreeList.size() > 0)
            {
                index = s_FreeList.top();
                s_FreeList.pop();
            }
            if (index == 0xFFFFFFFF)
            {
                s_ManagedObjects.push_back({});
                index = s_ManagedObjects.size() - 1;
            }
            objectMemory = s_ManagedObjects.data() + index;
        }
        else
        {
            objectMemory = malloc(numBytes);
        }
        return objectMemory;
    }
    void operator delete(void* pMem)
    {
        const intptr_t index{
            (static_cast<char*>(pMem) - reinterpret_cast<char*>(s_ManagedObjects.data())) /
            static_cast<intptr_t>(sizeof(MyManagedObject)) };
        if (0 <= index && index < s_ManagedObjects.size())
        {
            s_FreeList.emplace(static_cast<size_t>(index));
        }
        else
        {
            free(pMem);
        }
    }
};

MyManagedObject::MyManagedObjectCollection MyManagedObject::s_ManagedObjects{};
stack<size_t> MyManagedObject::s_FreeList{};

int main(int argc, char* argv[])
{
    cout << hex << showbase;
    MyManagedObject* pObject1{ new MyManagedObject(1) };
    cout << "pObject1: " << pObject1 << endl;
    MyManagedObject* pObject2{ new MyManagedObject(2) };
    cout << "pObject2: " << pObject2 << endl;
    delete pObject1;
    pObject1 = nullptr;
    MyManagedObject* pObject3{ new MyManagedObject(3) };
    cout << "pObject3: " << pObject3 << endl;
    pObject1 = new MyManagedObject(4);
    cout << "pObject1: " << pObject1 << endl;
    delete pObject2;
    pObject2 = nullptr;
    delete pObject3;
    pObject3 = nullptr;
    delete pObject1;
    pObject1 = nullptr;
    return 0;
}

// 清单 11-5.
// 创建一个使用静态数据跟踪状态的类
```

清单 11-5 中的代码重载了 `MyManagedObject` 类的 `new` 和 `delete` 方法。这些重载用于从预先分配的内存池中返回新创建的对象。这样做可以让你将特定类型对象的数量限制在预先设定的范围内，同时仍然可以使用熟悉的 `new` 和 `delete` 语法。

> **注意**：清单 11-5 中的代码实际上并未强制执行该限制；当达到限制时，它只是回退到动态分配。

这个托管类的工作原理是使用一个常量来确定应预分配的对象数量。该数量用于在首次分配时初始化一个向量。后续每次分配都从这个向量中获取，直到其耗尽。同时维护一个空闲索引列表。如果池中的某个对象被释放，其索引会被添加到空闲栈的顶部。然后，空闲列表中的对象会按照它们被添加到栈中的顺序重新分配。图 11-5 显示 `pObject3` 最终获得了与之前 `pObject1` 被删除时相同的地址。

![显示 `MyManagedObject` 池正确运行的输出](../images/326982_2_En_11_Chapter/326982_2_En_11_Fig5_HTML.jpg)
**图 11-5** 显示 `MyManagedObject` 池正确运行的输出

这个托管池的操作使用了 `static vector` 和 `static stack` 来在所有 `MyManagedObject` 实例之间维护池。当与线程结合使用时，这会导致问题，因为你无法确保不同的线程不会同时尝试访问这些对象。

清单 11-6 更新了清单 11-5 中的代码，使用 `thread` 来创建 `MyManagedObject` 实例。

```cpp
#include <iostream>
#include <vector>
#include <stack>
#include <thread>
#include <cstdint>
#include <cstdlib>
using namespace std;

class MyManagedObject
{
private:
    static const unsigned int MAX_OBJECTS{ 8 };
    using MyManagedObjectCollection = vector<MyManagedObject>;
    static MyManagedObjectCollection s_ManagedObjects;
    static stack<size_t> s_FreeList;
    unsigned int m_Value{ 0xFFFFFFFF };

public:
    MyManagedObject() = default;
    MyManagedObject(unsigned int value)
        : m_Value{ value }
    {
    }
    void* operator new(size_t numBytes)
    {
        void* objectMemory{};
        if (s_ManagedObjects.capacity() > s_ManagedObjects.size())
        {
            size_t index{ 0xFFFFFFFF };
            if (s_FreeList.size() > 0)
            {
                index = s_FreeList.top();
                s_FreeList.pop();
            }
            if (index == 0xFFFFFFFF)
            {
                s_ManagedObjects.push_back({});
                index = s_ManagedObjects.size() - 1;
            }
            objectMemory = s_ManagedObjects.data() + index;
        }
        else
        {
            objectMemory = malloc(numBytes);
        }
        return objectMemory;
    }
    void operator delete(void* pMem)
    {
        const intptr_t index{
            (static_cast<char*>(pMem)-reinterpret_cast<char*>(s_ManagedObjects.data())) /
            static_cast<intptr_t>(sizeof(MyManagedObject)) };
        if (0 <= index && index < s_ManagedObjects.size())
        {
            s_FreeList.emplace(static_cast<size_t>(index));
        }
        else
        {
            free(pMem);
        }
    }
};

MyManagedObject::MyManagedObjectCollection MyManagedObject::s_ManagedObjects{};
stack<size_t> MyManagedObject::s_FreeList{};

void ThreadTask()
{
    MyManagedObject* pObject4{ new MyManagedObject(5) };
    cout << "pObject4: " << pObject4 << endl;
    MyManagedObject* pObject5{ new MyManagedObject(6) };
    cout << "pObject5: " << pObject5 << endl;
    delete pObject4;
    pObject4 = nullptr;
    MyManagedObject* pObject6{ new MyManagedObject(7) };
    cout << "pObject6: " << pObject6 << endl;
    pObject4 = new MyManagedObject(8);
    cout << "pObject4: " << pObject4 << endl;
    delete pObject5;
    pObject5 = nullptr;
    delete pObject6;
    pObject6 = nullptr;
    delete pObject4;
    pObject4 = nullptr;
}

int main(int argc, char* argv[])
{
    cout << hex << showbase;
    thread myThread{ ThreadTask };
    MyManagedObject* pObject1{ new MyManagedObject(1) };
    cout << "pObject1: " << pObject1 << endl;
    MyManagedObject* pObject2{ new MyManagedObject(2) };
    cout << "pObject2: " << pObject2 << endl;
    delete pObject1;
    pObject1 = nullptr;
    MyManagedObject* pObject3{ new MyManagedObject(3) };
    cout << "pObject3: " << pObject3 << endl;
    pObject1 = new MyManagedObject(4);
    cout << "pObject1: " << pObject1 << endl;
    delete pObject2;
    pObject2 = nullptr;
    delete pObject3;
    pObject3 = nullptr;
    delete pObject1;
    pObject1 = nullptr;
    myThread.join();
    return 0;
}

// 清单 11-6.
// 使用线程创建 MyManagedObject 实例
```

清单 11-6 中的代码使用一个 `thread` 与 `main` 函数并发地从池中分配对象。这意味着静态池可能同时被两个位置访问，你的程序可能会遇到问题。两个常见的问题是程序意外崩溃和数据竞争。

数据竞争是一个更微妙的问题，会导致意外的内存损坏。图 11-6 说明了这个问题。

![线程间发生数据竞争导致的问题](../images/326982_2_En_11_Chapter/326982_2_En_11_Fig6_HTML.jpg)
**图 11-6** 线程间发生数据竞争导致的问题

从同一个池中分配对象所带来的问题可能很微妙，一开始很难发现。如果仔细观察，你会发现 `pObject6` 和 `pObject3` 指向了相同的内存地址。这些指针是在不同的线程上创建和初始化的，即使池中复用了对象，你也绝不会期望它们指向同一个内存地址。这再次说明了使用线程的困难之处。相关的问题对时间非常敏感，其表现形式可能会因执行时计算机的状况而改变。其他程序可能会创建线程，导致你的线程被轻微延迟，因此，即使根本原因相同，线程逻辑中的问题也可能以多种不同方式表现出来。

C++ 为这个问题提供了一个解决方案：`thread_local` 关键字。`thread_local` 关键字的工作原理是告诉编译器，你创建的 `static` 对象对于使用这些对象的每个 `thread` 都应该是唯一的。其副作用是，你不再拥有一个跨所有类共享的静态对象实例。这与 `static` 的正常用法（即类型的所有实例共享一个对象）有显著不同。清单 11-7 展示了更新为使用 `thread_local` 的内存池函数和相关的 `static` 变量。

```cpp
#include <iostream>
#include <vector>
#include <stack>
#include <thread>
#include <cstdint>
#include <cstdlib>
using namespace std;

class MyManagedObject
{
private:
    static thread_local const unsigned int MAX_OBJECTS;
    using MyManagedObjectCollection = vector<MyManagedObject>;
    static thread_local MyManagedObjectCollection s_ManagedObjects;
    static thread_local stack<size_t> s_FreeList;
    unsigned int m_Value{ 0xFFFFFFFF };

public:
    MyManagedObject() = default;
    MyManagedObject(unsigned int value)
        : m_Value{ value }
    {
    }
    void* operator new(size_t numBytes)
    {
        void* objectMemory{};
        if (s_ManagedObjects.capacity() > s_ManagedObjects.size())
        {
            size_t index{ 0xFFFFFFFF };
            if (s_FreeList.size() > 0)
            {
                index = s_FreeList.top();
                s_FreeList.pop();
            }
            if (index == 0xFFFFFFFF)
            {
                s_ManagedObjects.push_back({});
                index = s_ManagedObjects.size() - 1;
            }
            objectMemory = s_ManagedObjects.data() + index;
        }
        else
        {
            objectMemory = malloc(numBytes);
        }
        return objectMemory;
    }
    void operator delete(void* pMem)
    {
        const intptr_t index{
            (static_cast<char*>(pMem)-reinterpret_cast<char*>(s_ManagedObjects.data())) /
            static_cast<intptr_t>(sizeof(MyManagedObject)) };
        if (0 <= index && index < s_ManagedObjects.size())
        {
            s_FreeList.emplace(static_cast<size_t>(index));
        }
        else
        {
            free(pMem);
        }
    }
};

thread_local const unsigned int MyManagedObject::MAX_OBJECTS{ 8 };
thread_local MyManagedObject::MyManagedObjectCollection MyManagedObject::s_ManagedObjects{};
thread_local stack<size_t> MyManagedObject::s_FreeList{};

void ThreadTask()
{
    MyManagedObject* pObject4{ new MyManagedObject(5) };
    cout << "pObject4: " << pObject4 << endl;
    MyManagedObject* pObject5{ new MyManagedObject(6) };
    cout << "pObject5: " << pObject5 << endl;
    delete pObject4;
    pObject4 = nullptr;
    MyManagedObject* pObject6{ new MyManagedObject(7) };
    cout << "pObject6: " << pObject6 << endl;
    pObject4 = new MyManagedObject(8);
    cout << "pObject4: " << pObject4 << endl;
    delete pObject5;
    pObject5 = nullptr;
    delete pObject6;
    pObject6 = nullptr;
    delete pObject4;
    pObject4 = nullptr;
}

int main(int argc, char* argv[])
{
    cout << hex << showbase;
    thread myThread{ ThreadTask };
    MyManagedObject* pObject1{ new MyManagedObject(1) };
    cout << "pObject1: " << pObject1 << endl;
    MyManagedObject* pObject2{ new MyManagedObject(2) };
    cout << "pObject2: " << pObject2 << endl;
    delete pObject1;
    pObject1 = nullptr;
    MyManagedObject* pObject3{ new MyManagedObject(3) };
    cout << "pObject3: " << pObject3 << endl;
    pObject1 = new MyManagedObject(4);
    cout << "pObject1: " << pObject1 << endl;
    delete pObject2;
    pObject2 = nullptr;
    delete pObject3;
    pObject3 = nullptr;
    delete pObject1;
    pObject1 = nullptr;
    myThread.join();
    return 0;
}

// 清单 11-7
// 使用 thread_local
```

清单 11-7 展示了如何通过将 `thread_local` 标识符添加到 `static` 变量的声明和定义中，来指定它们具有 `thread_local` 存储期。此更改的影响是，`main` 函数和 `ThreadTask` 函数在各自的执行上下文中拥有独立的 `s_ManagedObjects`、`s_FreeList` 和 `MAX_OBJECT` 变量。现在每个变量都有两份副本，因此潜在对象的数量翻倍了，因为池被复制了。这对你的程序来说可能是问题，也可能不是，但在使用 `thread_local` 时应小心谨慎，并考虑任何意想不到的后果。图 11-7 显示了运行清单 11-7 中代码的结果。

![使用 `thread_local` 时的输出](../images/326982_2_En_11_Chapter/326982_2_En_11_Fig7_HTML.jpg)
**图 11-7** 使用 `thread_local` 时的输出

你可以看到使用线程时出现的问题。输出的第一行被两个线程分割，但很明显，这两个线程被分配了来自内存中完全独立位置的值。这证明了编译器已确保程序中的每个 `thread` 的 `static` 变量都是唯一的。你可以更进一步，向程序添加更多线程，观察它们从内存中不同位置分配对象，并且不同线程上的两个指针永远不会指向同一个内存地址。

## 配方 11-3：使用互斥锁访问共享对象

### 问题

你有一个希望能够在多个**线程**上同时访问的对象。

### 解决方案

C++ 提供了 `mutex` 对象，允许你对代码段提供互斥访问。

### 工作原理

互斥锁可用于同步**线程**。这是通过 `mutex` 类及其提供的获取和释放**互斥锁**的方法来实现的。一个**线程**可以通过等待直到能够获取**互斥锁**再继续执行，来确保当前没有其他**线程**正在访问共享资源。清单 11-8 中的程序包含一个**数据竞争**：即两个**线程**可能同时访问共享资源，从而导致程序行为不稳定且不可预测。

```
#include 
#include 
#include 
#include 
#include 
using namespace std;
class MyManagedObject
{
private:
static const unsigned int MAX_OBJECTS{ 8 };
using MyManagedObjectCollection = vector ;
static MyManagedObjectCollection s_ManagedObjects;
static stack s_FreeList;
unsigned int m_Value{ 0xFFFFFFFF };
public:
MyManagedObject() = default;
MyManagedObject(unsigned int value)
: m_Value{ value }
{
}
void* operator new(size_t numBytes)
{
void* objectMemory{};
if (s_ManagedObjects.capacity()  0)
{
index = s_FreeList.top();
s_FreeList.pop();
}
if (index == 0xFFFFFFFF)
{
s_ManagedObjects.push_back({});
index = s_ManagedObjects.size() - 1;
}
objectMemory = s_ManagedObjects.data() + index;
}
else
{
objectMemory = malloc(numBytes);
}
return objectMemory;
}
void operator delete(void* pMem)
{
const intptr_t index{
(static_cast(pMem)-s_ManagedObjects.data()) /
static_cast(sizeof(MyManagedObject)) };
if (0 (s_ManagedObjects.size()))
{
s_FreeList.emplace(static_cast(index));
}
else
{
free(pMem);
}
}
};
MyManagedObject::MyManagedObjectCollection MyManagedObject::s_ManagedObjects{};
stack MyManagedObject::s_FreeList{};
void ThreadTask()
{
MyManagedObject* pObject4{ new MyManagedObject(5) };
cout << "pObject4: " << pObject4 << endl;
MyManagedObject* pObject5{ new MyManagedObject(6) };
cout << "pObject5: " << pObject5 << endl;
delete pObject4;
pObject4 = nullptr;
MyManagedObject* pObject6{ new MyManagedObject(7) };
cout << "pObject6: " << pObject6 << endl;
pObject4 = new MyManagedObject(8);
cout << "pObject4: " << pObject4 << endl;
delete pObject5;
pObject5 = nullptr;
delete pObject6;
pObject6 = nullptr;
delete pObject4;
pObject4 = nullptr;
}
int main(int argc, char* argv[])
{
cout << hex << showbase;
thread myThread{ ThreadTask };
MyManagedObject* pObject1{ new MyManagedObject(1) };
cout << "pObject1: " << pObject1 << endl;
MyManagedObject* pObject2{ new MyManagedObject(2) };
cout << "pObject2: " << pObject2 << endl;
delete pObject1;
pObject1 = nullptr;
MyManagedObject* pObject3{ new MyManagedObject(3) };
cout << "pObject3: " << pObject3 << endl;
pObject1 = new MyManagedObject(4);
cout << "pObject1: " << pObject1 << endl;
delete pObject2;
pObject2 = nullptr;
delete pObject3;
pObject3 = nullptr;
delete pObject1;
pObject1 = nullptr;
myThread.join();
return 0;
}
```

清单 11-8 包含数据竞争的程序。

该程序无法阻止 `ThreadTask` 和 `main` 函数中的代码访问 `MyManagedObject` 类中的 `s_ManagedObjects` 和 `s_FreeList` 池。对这些对象的访问可以通过**互斥锁**来保护，如清单 11-9 所示。

```
#include 
#include 
#include 
#include 
#include 
#include 
using namespace std;
class MyManagedObject
{
private:
static const unsigned int MAX_OBJECTS{ 8 };
using MyManagedObjectCollection = vector ;
static MyManagedObjectCollection s_ManagedObjects;
static stack s_FreeList;
static mutex s_Mutex;
unsigned int m_Value{ 0xFFFFFFFF };
public:
MyManagedObject() = default;
MyManagedObject(unsigned int value)
: m_Value{ value }
{
}
void* operator new(size_t numBytes)
{
void* objectMemory{};
s_Mutex.lock();
if (s_ManagedObjects.capacity()  0)
{
index = s_FreeList.top();
s_FreeList.pop();
}
if (index == 0xFFFFFFFF)
{
s_ManagedObjects.push_back({});
index = s_ManagedObjects.size() - 1;
}
objectMemory = s_ManagedObjects.data() + index;
}
else
{
objectMemory = malloc(numBytes);
}
s_Mutex.unlock();
return objectMemory;
}
void operator delete(void* pMem)
{
s_Mutex.lock();
const intptr_t index{
(static_cast(pMem)-s_ManagedObjects.data()) /
static_cast(sizeof(MyManagedObject)) };
if (0 (s_ManagedObjects.size()))
{
s_FreeList.emplace(static_cast(index));
}
else
{
free(pMem) ;
}
s_Mutex.unlock();
}
};
MyManagedObject::MyManagedObjectCollection MyManagedObject::s_ManagedObjects{};
stack MyManagedObject::s_FreeList{};
mutex MyManagedObject::s_Mutex;
void ThreadTask()
{
MyManagedObject* pObject4{ new MyManagedObject(5) };
cout << "pObject4: " << pObject4 << endl;
MyManagedObject* pObject5{ new MyManagedObject(6) };
cout << "pObject5: " << pObject5 << endl;
delete pObject4;
pObject4 = nullptr;
MyManagedObject* pObject6{ new MyManagedObject(7) };
cout << "pObject6: " << pObject6 << endl;
pObject4 = new MyManagedObject(8);
cout << "pObject4: " << pObject4 << endl;
delete pObject5;
pObject5 = nullptr;
delete pObject6;
pObject6 = nullptr;
delete pObject4;
pObject4 = nullptr;
}
int main(int argc, char* argv[])
{
cout << hex << showbase;
thread myThread{ ThreadTask };
MyManagedObject* pObject1{ new MyManagedObject(1) };
cout << "pObject1: " << pObject1 << endl;
MyManagedObject* pObject2{ new MyManagedObject(2) };
cout << "pObject2: " << pObject2 << endl;
delete pObject1;
pObject1 = nullptr;
MyManagedObject* pObject3{ new MyManagedObject(3) };
cout << "pObject3: " << pObject3 << endl;
pObject1 = new MyManagedObject(4);
cout << "pObject1: " << pObject1 << endl;
delete pObject2;
pObject2 = nullptr;
delete pObject3;
pObject3 = nullptr;
delete pObject1;
pObject1 = nullptr;
myThread.join();
return 0;
}
```

清单 11-9 添加互斥锁以保护对共享对象的访问。

这段代码使用**互斥锁**来确保 `MyManagedObject` 类中的 `new` 和 `delete` 函数在任意时刻仅在一个**线程**上执行。这保证了为该**类**维护的对象池始终处于有效状态，并且不会将相同的地址分配给不同的**线程**。该代码要求在受保护函数的整个执行期间持有锁。C++ 提供了一个名为 `lock_guard` 的辅助类，它会在构造时自动锁定**互斥锁**，并在析构时释放**互斥锁**。清单 11-10 展示了 `lock_guard` 的使用。

```
#include 
#include 
#include 
#include 
#include 
#include 
using namespace std;
class MyManagedObject
{
private:
static const unsigned int MAX_OBJECTS{ 8 };
using MyManagedObjectCollection = vector ;
static MyManagedObjectCollection s_ManagedObjects;
static stack s_FreeList;
static mutex s_Mutex;
unsigned int m_Value{ 0xFFFFFFFF };
public:
MyManagedObject() = default;
MyManagedObject(unsigned int value)
: m_Value{ value }
{
}
void* operator new(size_t numBytes)
{
lock_guard lock{ s_Mutex };
void* objectMemory{};
if (s_ManagedObjects.capacity()  0)
{
index = s_FreeList.top();
s_FreeList.pop();
}
if (index == 0xFFFFFFFF)
{
s_ManagedObjects.push_back({});
index = s_ManagedObjects.size() - 1;
}
objectMemory = s_ManagedObjects.data() + index;
}
else
{
objectMemory = malloc(numBytes);
}
return objectMemory;
}
void operator delete(void* pMem)
{
lock_guard lock{ s_Mutex };
const intptr_t index{
(static_cast(pMem)-s_ManagedObjects.data()) /
static_cast(sizeof(MyManagedObject)) };
if (0 (s_ManagedObjects.size()))
{
s_FreeList.emplace(static_cast(index));
}
else
{
free(pMem) ;
}
}
};
MyManagedObject::MyManagedObjectCollection MyManagedObject::s_ManagedObjects{};
stack MyManagedObject::s_FreeList{};
mutex MyManagedObject::s_Mutex;
void ThreadTask()
{
MyManagedObject* pObject4{ new MyManagedObject(5) };
cout << "pObject4: " << pObject4 << endl;
MyManagedObject* pObject5{ new MyManagedObject(6) };
cout << "pObject5: " << pObject5 << endl;
delete pObject4;
pObject4 = nullptr;
MyManagedObject* pObject6{ new MyManagedObject(7) };
cout << "pObject6: " << pObject6 << endl;
pObject4 = new MyManagedObject(8);
cout << "pObject4: " << pObject4 << endl;
delete pObject5;
pObject5 = nullptr;
delete pObject6;
pObject6 = nullptr;
delete pObject4;
pObject4 = nullptr;
}
int main(int argc, char* argv[])
{
cout << hex << showbase;
thread myThread{ ThreadTask };
MyManagedObject* pObject1{ new MyManagedObject(1) };
cout << "pObject1: " << pObject1 << endl;
MyManagedObject* pObject2{ new MyManagedObject(2) };
cout << "pObject2: " << pObject2 << endl;
delete pObject1;
pObject1 = nullptr;
MyManagedObject* pObject3{ new MyManagedObject(3) };
cout << "pObject3: " << pObject3 << endl;
pObject1 = new MyManagedObject(4);
cout << "pObject1: " << pObject1 << endl;
delete pObject2;
pObject2 = nullptr;
delete pObject3;
pObject3 = nullptr;
delete pObject1;
pObject1 = nullptr;
myThread.join();
return 0;
}
```

清单 11-10 使用 `lock_guard`。

使用 `lock_guard` 意味着你无需担心自己调用**互斥锁**的 `unlock`。它也符合许多 C++ 开发者遵循的资源获取即初始化（RAII）模式。

## 方案 11-4：创建等待事件的线程

### 问题

你希望创建一个**线程**，使其等待程序中的另一个事件。

### 解决方案

C++ 提供了 `condition_variable` class，可用于向等待中的**线程**发出事件已发生的信号。

### 工作原理

`condition_variable` 是 C++ 中的另一种构造，它将复杂的行为封装到一个简单的对象接口中。在多线程编程中，经常需要创建**线程**，让它们等待另一个**线程**中某个事件的发生。这在生产者/消费者场景中很常见，其中一个**线程**可能正在创建任务，而另一个**线程**正在执行或处理这些任务。条件变量在这些场景中非常适用。

`condition_variable` 需要一个**互斥量**才能生效。它的工作方式是等待某个条件变为**真**，然后尝试获取保护共享资源的互斥量上的锁。清单 11-11 使用了一个**互斥量**、一个 `unique_lock` 和一个 `condition_variable`，在生产者的**线程**为两个消费者**线程**排入工作队列时，在**线程**之间进行通信。

```cpp
#include <iostream>
#include <vector>
#include <stack>
#include <thread>
#include <mutex>
#include <condition_variable>
#include <functional>
#include <cstdlib>

using namespace std;

class MyManagedObject
{
private:
    static const unsigned int MAX_OBJECTS{ 8 };
    using MyManagedObjectCollection = vector<MyManagedObject>;
    static MyManagedObjectCollection s_ManagedObjects;
    static stack<unsigned int> s_FreeList;
    static mutex s_Mutex;
    unsigned int m_Value{ 0xFFFFFFFF };

public:
    MyManagedObject() = default;
    MyManagedObject(unsigned int value)
        : m_Value{ value }
    {
    }
    unsigned int GetValue() const { return m_Value; }
    void* operator new(size_t numBytes)
    {
        lock_guard lock{ s_Mutex };
        void* objectMemory{};
        if (s_ManagedObjects.capacity() < s_ManagedObjects.size() + 1)
        {
            s_ManagedObjects.reserve(s_ManagedObjects.capacity() + MAX_OBJECTS);
        }
        unsigned int index{ 0xFFFFFFFF };
        if (s_FreeList.size() > 0)
        {
            index = s_FreeList.top();
            s_FreeList.pop();
        }
        if (index == 0xFFFFFFFF)
        {
            s_ManagedObjects.push_back({});
            index = s_ManagedObjects.size() - 1;
        }
        objectMemory = s_ManagedObjects.data() + index;
        return objectMemory;
    }
    void operator delete(void* pMem)
    {
        lock_guard lock{ s_Mutex };
        const intptr_t index{
            (static_cast<intptr_t>(pMem) - s_ManagedObjects.data()) /
            static_cast<intptr_t>(sizeof(MyManagedObject)) };
        if (0 <= index && (s_ManagedObjects.size()))
        {
            s_FreeList.emplace(static_cast<unsigned int>(index));
        }
        else
        {
            free(pMem);
        }
    }
};

MyManagedObject::MyManagedObjectCollection MyManagedObject::s_ManagedObjects{};
stack<unsigned int> MyManagedObject::s_FreeList{};
mutex MyManagedObject::s_Mutex{};

using ProducerQueue = vector<unsigned int>;
void ThreadTask(
    reference_wrapper<condition_variable> condition,
    reference_wrapper<mutex> queueMutex,
    reference_wrapper<ProducerQueue> queueRef,
    reference_wrapper<bool> die)
{
    ProducerQueue& queue{ queueRef.get() };
    while (!die.get() || queue.size())
    {
        unique_lock lock{ queueMutex.get() };
        function<bool()> predicate{
            [&queue]()
            {
                return !queue.empty() ;
            }
        };
        condition.get().wait(lock, predicate);
        unsigned int numberToCreate{ queue.back() };
        queue.pop_back();
        cout << "Creating " <<
            numberToCreate <<
            " objects on thread " <<
            this_thread::get_id() << endl;
        for (unsigned int i = 0; i < numberToCreate; ++i)
        {
            MyManagedObject* pObject{ new MyManagedObject(i) };
        }
    }
}

int main(int argc, char* argv[])
{
    condition_variable condition;
    mutex queueMutex;
    ProducerQueue queue;
    bool die{ false };
    thread myThread1{ ThreadTask, ref(condition), ref(queueMutex), ref(queue), ref(die) };
    thread myThread2{ ThreadTask, ref(condition), ref(queueMutex), ref(queue), ref(die) };
    queueMutex.lock();
    queue.emplace_back(300000);
    queue.emplace_back(400000);
    queueMutex.unlock();
    condition.notify_all();
    this_thread::sleep_for( 10ms );
    while (!queueMutex.try_lock())
    {
        cout << "Main waiting for queue access!" << endl;
        this_thread::sleep_for( 100ms );
    }
    queue.emplace_back(100000);
    queue.emplace_back(200000);
    this_thread::sleep_for( 1000ms );
    condition.notify_one();
    this_thread::sleep_for( 1000ms );
    condition.notify_one();
    this_thread::sleep_for( 1000ms );
    queueMutex.unlock();
    die = true;
    cout << "main waiting for join!" << endl;
    myThread1.join();
    myThread2.join();
    return 0;
}
```
清单 11-11
使用 `condition_variable` 唤醒线程

这段代码包含一个使用 C++ 语言多线程功能的复杂场景。你需要理解的第一个方面是，将变量从 `main` 传递到**线程**的方法。当创建**线程**对象时，可以认为你传递给它的值是按值传递到函数中的。实际上，这会导致你的**线程**接收到变量的副本，而不是变量本身。当你试图在**线程**之间共享对象时，这会造成困难，因为一个**线程**中的更改不会反映在另一个**线程**中。

你可以通过使用 `reference_wrapper` 模板来克服这个限制。`reference_wrapper` 本质上存储了一个指向你试图在**线程**之间共享的对象的指针，但它通过确保值不能为空，帮助你克服了通常需要处理空指针的问题。当你将变量传递给线程构造函数时，你实际上是将变量传递给 `ref` 函数，而 `ref` 函数又将一个包含你对象的 `reference_wrapper` 传递给 `thread`。当**线程**构造函数复制你传递给它的值时，你收到的是 `reference_wrapper` 的副本，而不是对象本身的副本。你也可以通过使用指向对象的指针来实现相同的结果，但这种内置的 C++ 方法更简单，并且提供了更高的安全性。`ThreadTask` 函数使用 `reference_wrapper` 模板提供的 `get` 方法，从其 `reference_wrapper` 实例中检索共享对象。

`ThreadTask` 函数被程序中的两个不同**线程**使用，因此使用 `reference_wrapper` 对于确保这两个实例与 `main` 共享相同的**互斥量**和 `condition_variable` 至关重要。每个实例都使用一个 `unique_lock` 来封装**互斥量**的行为。奇怪的是，`unique_lock` 在构造时会自动锁定一个**互斥量**，但清单 11-11 中的代码从未在**互斥量**上调用 `unlock`。`unlock` 调用是由第一个实例中的 `wait` 方法执行的。`condition_variable::wait` 方法会解锁**互斥量**，并等待另一个线程发出它应该继续的信号。不幸的是，这种等待并不完全可靠，因为某些操作系统可能会在没有发送适当信号的情况下决定解除**线程**的阻塞。因此，有一个备用计划是个好主意——而 `wait` 方法通过接受一个谓词参数来提供这一点。该谓词接受一个可以像函数一样调用的变量。清单 11-11 中的代码提供了一个闭包，用于判断队列是否为空。当**线程**被唤醒时（无论是被程序还是被操作系统信号唤醒），在尝试重新获取提供的**互斥量**上的锁之前，它首先检查谓词是否为**真**。如果谓词为**真**，`wait` 函数会调用 `lock` 并返回；这样做允许**线程**的函数继续执行。`ThreadTask` 函数会创建适当数量的对象，然后由于 `while` 循环而重新开始。在 `while` 循环的每次迭代结束时，**互斥量**的 `unique_lock` 包装器超出作用域；其析构函数会在**互斥量**上调用 `unlock`，从而允许其他**线程**解除阻塞。

> **注意**
>
> 在清单 11-11 中使用 `unique_lock` 在技术上是低效的。持有锁的时间超过了从**队列**中检索要创建的对象数量所需的时间，这实际上会导致所有**线程**在一个**线程**创建对象时同步，从而使对象的创建串行化。这个示例是故意设计得不好，以展示这些对象在实践中如何使用。

`ThreadTask` 函数在两个**线程**中用于消费 `queue` 中的任务，而 `main` 函数是一个生产者**线程**，负责向 `queue` 添加任务。它首先创建两个将执行其任务的消费者**线程**。一旦**线程**创建完毕，`main` 函数继续执行向 `queue` 添加任务的任务。它锁定**互斥量**，添加两个任务——一个创建 300,000 个对象，另一个创建 400,000 个对象——然后解锁**互斥量**。接着，它在 `condition_variable` 上调用 `notify_all`。`condition_variable` 对象存储了一个等待信号以继续执行的**线程**列表；`notify_all` 方法会唤醒所有这些**线程**，以便它们可以执行工作。

然后，`main` 函数使用 `try_lock` 来展示当**线程**忙碌时，它无法添加任务。在正常代码中，你可以调用 `lock`；但这是一个示例，展示了如何让一个**线程**等待一定时间，以及如果**互斥量**无法锁定，如何使用 `try_lock` 方法有条件地执行代码。一旦 `try_lock` 返回**真**，并且在**互斥量**再次解锁之前，更多的任务被添加到 `queue` 中。然后使用 `notify_one` 函数一次唤醒一个**线程**，以展示可以编写对**线程**进行更精细控制的代码。第二个**线程**也必须被唤醒，否则程序将在 `join` 调用上无限期停滞。

图 11-8 显示了运行此代码生成的输出。你可以看到，`main` 在等待访问**互斥量**时可能被阻塞，并且两个**线程**都被用于消费 `queue` 中的任务。

![图 11-8：显示多个线程被条件变量唤醒的输出](img/326982_2_En_11_Fig8_HTML.jpg)

### 技巧 11-5：从线程中获取结果

#### 问题

你希望创建一个能够返回结果的**线程**。

#### 解决方案

C++ 提供了 `promise` 和 `future` 对象，可用于在**线程**之间传输数据。

#### 工作原理

# C++多线程编程：promise、future与消息队列

## 使用 promise 和 future 类

将数据从工作线程传回启动任务的线程可能是一个复杂的过程。你必须确保对用于存储结果的内存进行互斥访问，并处理线程之间的所有信号。这些信号包括让工作线程指定线程操作的结果何时可用，以及让调度线程等待该结果可用。现代 C++ 使用 `promise` 模板解决了这个问题。

`promise` 模板可以使用 `thread` 任务返回类型进行特化。这在线程之间创建了一个契约，允许将这种类型的对象从一个线程传输到另一个线程。一个 `promise` 包含一个 `future`。这意味着 `promise` 可以名副其实：它本质上承诺在未来的某个时间点，将其特化类型的值提供给其 `future` 的持有者。`promise` 并不要求必须在多个线程上使用，但 `promise` 是线程安全的，非常适合这项工作。`promise`/`future` 对的另一种用途是从异步操作（如 HTTP 请求）中检索结果。

### 代码示例

清单 11-12 展示了在单个线程上使用 `promise` 的方法。

```cpp
#include <future>
#include <iostream>
using namespace std;
using FactorialPromise = promise<long long>;
long long Factorial(unsigned int value)
{
    return value == 1
           ? 1
           : value * Factorial(value - 1);
}
int main(int argc, char* argv[])
{
    using namespace chrono;
    FactorialPromise promise;
    future<long long> taskFuture{ promise.get_future() };
    promise.set_value(Factorial(3));
    cout << "阶乘结果是 " << taskFuture.get() << endl;
    return 0;
}
```

清单 11-12 在单个线程上使用 `promise`

清单 11-12 展示了如何使用 `promise` 为稍后计算并在将来检索的值提供存储。你可以将其用于长时间运行的任务，例如从文件加载数据或从服务器检索信息。在 `promise` 尚未兑现时，程序可以继续渲染 UI 或进度条。

`promise` 使用默认构造函数初始化，你可以使用 `get_future` 方法获取 `future`，`promise` 会将值放入其中。`promise` 上的 `set_value` 方法在 `future` 上设置值，而 `future` 上的 `get` 方法提供对该值的访问。

C++ 提供了 `packaged_task` 模板，它消除了你创建自己的 `thread` 函数的需要。`packaged_task` 构造函数将要调用的函数作为参数，相应的 `thread` 构造函数可以接受一个 `packaged_task`。以这种方式构造的线程可以自动调用所提供的 `packaged_task` 中的方法，并在其内部的 `promise` 上调用 `set_value`。

清单 11-13 展示了 `packaged_task` 的使用。

```cpp
#include <future>
#include <iostream>
using namespace std;
long long Factorial(unsigned int value)
{
    this_thread::sleep_for(chrono::seconds(2));
    return value == 1
           ? 1
           : value * Factorial(value - 1);
}
int main(int argc, char* argv[])
{
    using namespace chrono;
    packaged_task<long long(unsigned int)> task{ Factorial };
    future<long long> taskFuture{ task.get_future() };
    thread taskThread{ std::move(task), 3 };
    while (taskFuture.wait_until(system_clock::now() + seconds(1)) != future_status::ready)
    {
        cout << "仍在等待！" << endl;
    }
    cout << "阶乘结果是 " << taskFuture.get() << endl;
    taskThread.join();
    return 0;
}
```

清单 11-13 使用 `packaged_task`

清单 11-13 显示，使用 `packaged_task` 时不再需要 `ThreadTask` 函数。`packaged_task` 构造函数将函数指针作为参数。`packaged_task` 模板还提供了一个 `get_future` 方法，并使用移动语义将其传递给 `thread`。

尽管打包任务消除了对 `thread` 函数的需求，但你仍然必须手动创建自己的线程。C++ 提供了第四层抽象，使你无需担心线程问题。

清单 11-14 使用 `async` 函数异步调用函数。

```cpp
#include <future>
#include <iostream>
using namespace std;
long long Factorial(unsigned int value)
{
    cout << "ThreadTask 线程: " << this_thread::get_id() << endl;
    return value == 1
           ? 1
           : value * Factorial(value - 1);
}
int main(int argc, char* argv[])
{
    using namespace chrono;
    cout << "主线程: " << this_thread::get_id() << endl;
    auto taskFuture1 = async(Factorial, 3);
    cout << "阶乘结果是 " << taskFuture1.get() << endl;
    auto taskFuture2 = async(launch::async, Factorial, 3);
    cout << "阶乘结果是 " << taskFuture2.get() << endl;
    auto taskFuture3 = async(launch::deferred, Factorial, 3);
    cout << "阶乘结果是 " << taskFuture3.get() << endl;
    auto taskFuture4 = async(launch::async | launch::deferred, Factorial, 3);
    cout << "阶乘结果是 " << taskFuture4.get() << endl;
    return 0;
}
```

清单 11-14 使用 `async` 调用函数

清单 11-14 展示了 `async` 函数及其重载版本的不同可能组合，重载版本将 `launch` 枚举作为参数。第一次调用 `async` 是最简单的：你调用 `async` 并向其传递一个函数和该函数的参数。`async` 函数返回一个 `future`，可用于获取提供给 `async` 的函数返回的值。但是，不能保证该函数会在另一个线程上被调用。`async` 保证的是，该函数将在你创建对象和调用 `future` 上的 `get` 之间的某个时间点被调用。

`async` 的重载版本让你有更多控制权。传递 `launch::async` 保证该函数会尽快在另一个线程上被调用。这不一定是一个全新的线程。`async` 的实现者可以自由选择任何他们想要的线程。这可能意味着有一个线程池，如果可用的话可以重用。另一方面，`launch::deferred` 选项告诉返回的 `future` 在调用 `get` 时评估提供的函数。这不是一个并发过程，会导致调用 `get` 的线程阻塞，但同样，这是实现特定的，并非在所有 C++ 库中都相同。你必须查看库的文档，或者通过运行并检查执行时间和线程 ID 来测试代码。

最后一次调用 `async` 使用 `|` 同时传递了 `launch::async` 和 `launch::deferred`。这等同于在不指定执行策略的情况下调用 `async`，让实现决定是使用 `async` 还是 `deferred`。

![图 11-9 调用 async 时使用的线程 ID](img/326982_2_En_11_Fig9_HTML.jpg)

如你所见，除了明确标记为 `async` 的调用外，库对所有调用都使用了 `main` 线程。请务必在所有使用的平台和库上测试你的程序，以确保你看到的行为符合预期。

## 技巧 11-6：在线程之间同步队列消息

### 问题

你有一个线程，希望它在程序的整个生命周期内都存在，并响应发送给它的消息。

### 解决方案

你可以结合使用 `function`、`bind`、`condition_variable`、`mutex` 和 `unique_lock` 来创建一个双缓冲消息队列，以将工作从一个线程传输到另一个线程。

### 工作原理

许多程序受益于将显示逻辑与业务逻辑分离（在视频游戏中，则是将模拟与渲染分离），并在不同的 CPU 核心上运行它们。最终，只要你能在系统之间定义清晰的边界，并开发出一种将数据从一个线程传输到另一个线程的方法，这些任务通常可以彼此独立地执行。

一种实现方法是创建消息或命令的双缓冲区。业务逻辑线程可以向队列添加命令，而显示逻辑线程则从队列中读取命令。对队列进行双缓冲可以减少线程之间的同步点数量，从而提高两者的吞吐量。生产者线程执行工作并将大量任务排入缓冲区的一端，而消费者线程则忙于处理上一批排队的任务。两个线程上唯一可能发生的延迟，是当其中一个线程完成工作并等待另一个线程时。

清单 11-15 展示了双缓冲消息队列的类定义。

```cpp
#include <vector>
#include <mutex>
#include <condition_variable>
using namespace std;
template <typename T>
class MessageQueue
{
private:
    using Queue = vector<T>;
    using QueueIterator = typename Queue::iterator;
    Queue m_A;
    Queue m_B;
    Queue* m_Producer{ &m_A };
    Queue* m_Consumer{ &m_B };
    QueueIterator m_ConsumerIterator{ m_B.end() };
    condition_variable& m_MessageCondition;
    condition_variable m_ConsumptionFinished;
    mutex m_MutexProducer;
    mutex m_MutexConsumer;
    unsigned int m_SwapCount{ 0 };
public:
    MessageQueue(condition_variable& messageCondition)
        : m_MessageCondition{ messageCondition }
    {
    }
    unsigned int GetCount() const
    {
        return m_SwapCount;
    }
    void Add(T&& operation)
    {
        unique_lock lock{ m_MutexProducer };
        m_Producer->insert(m_Producer->end(), std::move(operation));
    }
    void BeginConsumption()
    {
        m_MutexConsumer.lock();
    }
    T Consume()
    {
        T operation;
        if (m_Consumer->size() > 0)
        {
            operation = *m_ConsumerIterator;
            m_ConsumerIterator = m_Consumer->erase(m_ConsumerIterator);
            assert(m_ConsumerIterator == m_Consumer->begin());
        }
        return operation;
    }
    void EndConsumption()
    {
        assert(m_Consumer->size() == 0);
        m_MutexConsumer.unlock();
        m_ConsumptionFinished.notify_all();
    }
    unsigned int Swap()
    {
        unique_lock lockB{ m_MutexConsumer };
        m_ConsumptionFinished.wait(
            lockB,
            [this]()
            {
                return m_Consumer->size() == 0;
            }
        );
        unique_lock lockA{ m_MutexProducer };
        Queue* temp{ m_Producer };
        m_Producer = m_Consumer;
        m_Consumer = temp;
        m_ConsumerIterator = m_Consumer->begin();
        m_MessageCondition.notify_all();
        return m_SwapCount++;
    }
};
```

清单 11-15 创建双缓冲消息队列

清单 11-15 中展示的类模板是一个功能性的消息队列，它包含一个双缓冲区，用于将对象从一个线程传递到另一个线程。它由两个向量 `m_A` 和 `m_B` 组成，通过指针 `m_Producer` 和 `m_Consumer` 进行访问。如果使用得当，该 `class` 允许在 `Add` 和 `Consume` 方法上进行非阻塞访问。如果你只是从一个线程添加数据，从另一个线程消费数据，那么你可以缓冲大量工作，而无需同步这些线程。

两个线程唯一需要同步的时刻，是当生产者线程希望将工作同步到消费者线程时。这通过 `Swap` 方法处理。`Swap` 方法使用 `m_ConsumptionFinished condition_variable` 来等待 `m_Consumer` 队列变空。这里的 `condition_variable` 由 `EndConsumption` 方法通知。此实现依赖于消费者线程在通知队列已完成之前，先耗尽队列中的对象。如果不这样做，会导致死锁。

`Add` 方法通过接受一个要移动到另一个线程的对象的 `rvalue` 引用来工作。使用 `rvalue` 引用是为了确保在将对象移动到队列后，当前线程中发送到另一个线程的对象失效。这有助于防止数据竞争，避免生产者线程可能保留对发送到另一个线程的数据的有效引用。每个添加的对象都放在队列的末尾，以便消费者可以按顺序消费对象。`Consume` 方法使用 `copy` 操作从队列头部取出对象，然后从队列中删除原始对象。`Swap` 方法简单地交换 `m_Producer` 和 `m_Consumer` 指针；它在两个互斥锁的保护下执行此操作，因此可以确信，当所有生产者和消费者线程都应该能够处理切换时，切换才会发生。`Swap` 还会将 `m_ConsumerIterator` 设置为正确的队列，并向所有等待交换操作完成的线程发出 `notify`。

为了展示此队列的实际运行，清单 11-16 中的示例使用一个对象来维护某些算术运算的累计总数。`main` 函数充当生产者，将待完成的操作添加到队列中，并创建一个线程来接收这些操作并执行它们。

# C++ 消息队列示例

本示例展示了现代 C++ 语言特性的复杂运用，涉及多线程编程、模板、运算符重载和函数对象。

## 完整示例

以下代码清单 11-16 展示了一个可运行的 `MessageQueue` 示例。

```cpp
#include <iostream>
#include <thread>
#include <vector>
#include <functional>
using namespace std;
class RunningTotal
{
private:
    int m_Value{ 0 };
    bool m_Finished{ false };
public:
    RunningTotal& operator+=(int value)
    {
        m_Value += value;
        return *this;
    }
    RunningTotal& operator-=(int value)
    {
        m_Value -= value;
        return *this;
    }
    RunningTotal& Finish()
    {
        m_Finished = true;
        return *this;
    }
    int operator *() const throw(int)
    {
        if (!m_Finished)
        {
            throw m_Value;
        }
        return m_Value;
    }
};
template <typename T>
class MessageQueue
{
private:
    using Queue = std::vector<T>;
    using QueueIterator = typename Queue::iterator;
    Queue m_A;
    Queue m_B;
    Queue* m_Producer{ &m_A };
    Queue* m_Consumer{ &m_B };
    QueueIterator m_ConsumerIterator{ m_B.end() };
    condition_variable& m_MessageCondition;
    condition_variable m_ConsumptionFinished;
    mutex m_MutexProducer;
    mutex m_MutexConsumer;
    unsigned int m_SwapCount{ 0 };
public:
    MessageQueue(condition_variable& messageCondition)
        : m_MessageCondition{ messageCondition }
    {
    }
    unsigned int GetCount() const
    {
        return m_SwapCount;
    }
    void Add(T&& operation)
    {
        unique_lock<mutex> lock{ m_MutexProducer };
        m_Producer->insert(m_Producer->end(), std::move(operation));
    }
    void BeginConsumption()
    {
        m_MutexConsumer.lock();
    }
    T Consume()
    {
        T operation;
        if (m_Consumer->size() > 0)
        {
            operation = *m_ConsumerIterator;
            m_ConsumerIterator = m_Consumer->erase(m_ConsumerIterator);
            assert(m_ConsumerIterator == m_Consumer->begin());
        }
        return operation;
    }
    void EndConsumption()
    {
        assert(m_Consumer->size() == 0);
        m_MutexConsumer.unlock();
        m_ConsumptionFinished.notify_all();
    }
    unsigned int Swap()
    {
        unique_lock<mutex> lockB{ m_MutexConsumer };
        m_ConsumptionFinished.wait(
            lockB,
            [this]()
            {
                return m_Consumer->size() == 0;
            }
        );
        unique_lock<mutex> lockA{ m_MutexProducer };
        Queue* temp{ m_Producer };
        m_Producer = m_Consumer;
        m_Consumer = temp;
        m_ConsumerIterator = m_Consumer->begin();
        m_MessageCondition.notify_all();
        return m_SwapCount++;
    }
};
using RunningTotalOperation = std::function<void()>;
using RunningTotalMessageQueue = MessageQueue<RunningTotalOperation>;
int Task(std::reference_wrapper<std::mutex> messageQueueMutex,
         std::reference_wrapper<std::condition_variable> messageCondition,
         std::reference_wrapper<RunningTotalMessageQueue> messageQueueRef)
{
    int result{ 0 };
    RunningTotalMessageQueue& messageQueue = messageQueueRef.get();
    unsigned int currentSwapCount{ 0 };
    bool finished{ false };
    while (!finished)
    {
        unique_lock<std::mutex> lock{ messageQueueMutex.get() };
        messageCondition.get().wait(
            lock,
            [&messageQueue, &currentSwapCount]()
            {
                return currentSwapCount != messageQueue.GetCount();
            }
        );
        messageQueue.BeginConsumption();
        currentSwapCount = messageQueue.GetCount();
        while (RunningTotalOperation operation{ messageQueue.Consume() })
        {
            RunningTotal& runningTotal = operation();
            try
            {
                result = *runningTotal;
                finished = true;
                break;
            }
            catch (int param)
            {
                // nothing to do, not finished yet!
                cout << "Total not yet finished, current is: " << param << endl;
            }
        }
        messageQueue.EndConsumption();
    }
    return result;
}
int main(int argc, char* argv[])
{
    RunningTotal runningTotal;
    std::mutex messageQueueMutex;
    std::condition_variable messageQueueCondition;
    RunningTotalMessageQueue messageQueue(messageQueueCondition);
    auto myFuture = async(launch::async,
                          Task,
                          ref(messageQueueMutex),
                          ref(messageQueueCondition),
                          ref(messageQueue));
    messageQueue.Add(bind(&RunningTotal::operator+=, &runningTotal, 3));
    messageQueue.Swap();
    messageQueue.Add(bind(&RunningTotal::operator-=, &runningTotal, 100));
    messageQueue.Add(bind(&RunningTotal::operator+=, &runningTotal, 100000));
    messageQueue.Add(bind(&RunningTotal::operator-=, &runningTotal, 256));
    messageQueue.Swap();
    messageQueue.Add(bind(&RunningTotal::operator-=, &runningTotal, 100));
    messageQueue.Add(bind(&RunningTotal::operator+=, &runningTotal, 100000));
    messageQueue.Add(bind(&RunningTotal::operator-=, &runningTotal, 256));
    messageQueue.Swap();
    messageQueue.Add(bind(&RunningTotal::Finish, &runningTotal));
    messageQueue.Swap();
    cout << "The final total is: " << myFuture.get() << endl;
    return 0;
}
```

## 代码分解与解释

让我们将源代码分解为更小的示例，以展示各个任务是如何在长期运行的辅助线程上执行的。

### RunningTotal 类

清单 11-17 涵盖了 `RunningTotal` 类。

```cpp
class RunningTotal
{
private:
    int m_Value{ 0 };
    bool m_Finished{ false };
public:
    RunningTotal& operator+=(int value)
    {
        m_Value += value;
        return *this;
    }
    RunningTotal& operator-=(int value)
    {
        m_Value -= value;
        return *this;
    }
    RunningTotal& Finish()
    {
        m_Finished = true;
        return *this;
    }
    int operator *() const throw(int)
    {
        if (!m_Finished)
        {
            throw m_Value;
        }
        return m_Value;
    }
};
```

清单 11-17 中的 `RunningTotal` 类是一个简单的对象，代表一个长期运行的数据存储。在实际程序中，该类可以是 Web 服务器、数据库或渲染引擎的接口，这些接口会公开用于更新其状态的方法。就本示例而言，该类只是封装了一个用于跟踪操作结果的 `int` 和一个用于确定计算何时完成的 `bool`。这些值通过重载的 `+=` 运算符、`-=` 运算符和 `*` 运算符进行操作。此外，还有一个 `Finish` 方法，用于将 `m_Finished` 布尔值设置为 `true`。

### main 函数

`main` 函数负责实例化 `RunningTotal` 对象以及消息队列和消费者**线程**。具体代码见清单 11-18。

```cpp
#include <iostream>
#include <thread>
using namespace std;
using RunningTotalOperation = std::function<void()>;
using RunningTotalMessageQueue = MessageQueue<RunningTotalOperation>;
int main(int argc, char* argv[])
{
    RunningTotal runningTotal;
    mutex messageQueueMutex;
    condition_variable messageQueueCondition;
    RunningTotalMessageQueue messageQueue(messageQueueCondition);
    auto myFuture = async(launch::async,
                          Task,
                          ref(messageQueueMutex),
                          ref(messageQueueCondition),
                          ref(messageQueue));
    messageQueue.Add(bind(&RunningTotal::operator+=, &runningTotal, 3));
    messageQueue.Swap();
    messageQueue.Add(bind(&RunningTotal::operator-=, &runningTotal, 100));
    messageQueue.Add(bind(&RunningTotal::operator+=, &runningTotal, 100000));
    messageQueue.Add(bind(&RunningTotal::operator-=, &runningTotal, 256));
    messageQueue.Swap();
    messageQueue.Add(bind(&RunningTotal::operator-=, &runningTotal, 100));
    messageQueue.Add(bind(&RunningTotal::operator+=, &runningTotal, 100000));
    messageQueue.Add(bind(&RunningTotal::operator-=, &runningTotal, 256));
    messageQueue.Swap();
    messageQueue.Add(bind(&RunningTotal::Finish, &runningTotal));
    messageQueue.Swap();
    cout << "The final total is: " << myFuture.get() << endl;
    return 0;
}
```

清单 11-18 中第一段重要的代码是 `main` 函数之前的类型别名。这些别名用于创建表示将要使用的消息队列的类型，以及消息队列所包含的对象类型。在本例中，我创建了一个可用于对 `RunningTotal` 类执行操作的类型。这个类型别名是使用 C++ 的 `function` 对象创建的，它允许你创建一个稍后调用的函数表示形式。该类型要求你在模板中指定函数的签名类型——你可能会惊讶地发现，签名描述中不包含参数。这意味着存储在队列中的函数对象不会直接接收参数。对于 `+=` 和 `-=` 这类需要参数的操作，这通常会导致问题；但 `bind` 函数解决了这个问题。你可以在 `main` 函数中看到 `bind` 的几种用法。所有这些 `bind` 示例都用于将方法指针绑定到该类型的方法实例。当使用方法指针时，传递给 `bind` 的第二个参数应始终是调用该方法的对象实例。当函数对象被执行时，任何后续参数都会自动传递给函数。这种绑定参数的自动传递机制，正是你无需在类型别名中指定任何参数类型的原因，也是你可以使用单个队列来表示具有不同签名的函数的原因。

`main` 函数使用 `async` 函数创建了一个 `thread`，并将多个操作以及多次交换操作排入队列，以便在**线程**上执行。

### Task 函数

示例的最后一部分是 `Task` 函数，它在第二个**线程**上执行；请参见清单 11-19。

```cpp
#include <iostream>
#include <thread>
using namespace std;
int Task(std::reference_wrapper<std::mutex> messageQueueMutex,
         std::reference_wrapper<std::condition_variable> messageCondition,
         std::reference_wrapper<RunningTotalMessageQueue> messageQueueRef)
{
    int result{ 0 };
    RunningTotalMessageQueue& messageQueue = messageQueueRef.get();
    unsigned int currentSwapCount{ 0 };
    bool finished{ false };
    while (!finished)
    {
        unique_lock<std::mutex> lock{ messageQueueMutex.get() };
        messageCondition.get().wait(
            lock,
            [&messageQueue, &currentSwapCount]()
            {
                return currentSwapCount != messageQueue.GetCount();
            }
        );
        messageQueue.BeginConsumption();
        currentSwapCount = messageQueue.GetCount();
        while (RunningTotalOperation operation{ messageQueue.Consume() })
        {
            RunningTotal& runningTotal = operation();
            try
            {
                result = *runningTotal;
                finished = true;
                break;
            }
            catch (int param)
            {
                // 无需操作，尚未完成！
                cout << "总计尚未完成，当前值为：" << param << endl;
            }
        }
        messageQueue.EndConsumption();
    }
    return result;
}
```

`Task` 函数会循环执行，直到 `finished` 布尔值被设置为 `true`。它等待 `messageCondition` 条件变量发出信号后再继续工作，并使用 lambda 表达式确保确实发生了交换操作，以防**线程**是被操作系统而非 `notify` 调用唤醒的。

一旦**线程**被激活并且有工作要执行，它就会调用队列上的 `BeginConsumption` 方法。这会产生锁定队列的 `Swap` 方法的效果，直到**线程**中所有当前任务都完成。`currentSwapCount` 变量会被更新，以确保 `condition_variable` 在下一次进入循环时能够保证安全性。第二个 `while` 循环负责从队列中取出每个函数对象，直到队列为空。正是在这里，`main` 函数创建的绑定函数对象得以执行。**线程**本身并不知道它正在执行的工作的具体内容；它只是响应 `main` 函数中已排队的请求。

每次操作后都会使用`*运算符`来测试是否已发送`Finished`命令。如果尚未调用`Finished`方法，`RunningTotal::operator*`方法将抛出一个包含当前存储值的`int`异常。你可以看到在`Task`函数中如何使用`try…catch`块来处理这种情况。只有当`operator*`返回值而不是抛出值时，才会执行`result`变量、`finished bool`和`break`语句。每次完成一个未标记为操作结束的操作时，当前总计值都会打印到控制台。你可以在图 11-10 中看到此代码的结果。

![../images/326982_2_En_11_Chapter/326982_2_En_11_Fig10_HTML.jpg](img/326982_2_En_11_Fig10_HTML.jpg)

## 图 11-10

显示消息队列正常工作的输出