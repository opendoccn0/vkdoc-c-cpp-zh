# 5. 现代 C++ 的高级概念

在第 3 章和第 4 章中，我们讨论了为编写简洁、现代的 C++ 代码奠定坚实基础的基本原则和实践。开发者遵循这些原则和规则，可以显著提高软件项目内部 C++ 代码的质量，并因此常常提升其外部质量。代码变得更易理解、更易维护、更易扩展，并且更不容易出现错误。这为任何软件工匠带来了更好的工作体验，因为在健全的代码库上工作会更有乐趣。在第 2 章中，我们了解到，首先，一套维护良好、精心编写的单元测试可以进一步提高软件质量和开发效率。

但我们还能做得更好吗？当然可以。

正如我在本书引言中所解释的，古老而经典的 C++ 在过去十年中经历了一些显著的改进。C++11 语言标准（ISO/IEC 14882:2011 的简称）从根本上革新了开发者对 C++ 编程的思考方式。在经历了较为渐进式发展的 C++14 和 C++17 之后，现在的 C++20 标准包含了许多创新和变化。

在前面的章节中，我已经使用了一些 C++ 标准和特性，并在侧边栏中进行了说明。现在是时候深入探讨其中一些特性，并探索它们如何帮助你编写异常健全和现代的 C++ 代码了。当然，不可能完整地讨论所有较新 C++ 标准的语言特性。那将远远超出本书的范围，更不用说这些内容已有众多其他书籍涵盖。此外，目标也不应是在每个程序中都使用新 C++ 标准的每一个花哨特性。始终要牢记第 3 章中描述的 KISS 原则。因此，我选择了一些我认为非常有助于实现编写简洁 C++ 代码这一目标的主题。

## 管理资源

管理资源是软件开发者的日常工作。大量各类资源需要定期分配、使用并在使用后归还。这些资源包括：
*   内存（栈上或堆上）
*   访问硬盘或其他介质上文件（读/写）所需的文件句柄
*   网络连接（例如连接到服务器、数据库等）
*   线程、锁、定时器和事务
*   其他操作系统资源，例如 Windows 操作系统上的 GDI 句柄^(²)

正确处理资源可能是一项棘手的任务。请考虑代码清单 5-1 中的示例。

```
void doSomething() {
    ResourceType* resource = new ResourceType();
    try {
        // ...对 resource 执行某些操作...
        resource->foo();
    } catch (...) {
        delete resource;
        throw;
    }
    delete resource;
}
```
代码清单 5-1 处理在堆上分配的资源

这里的问题是什么？也许你已经注意到了两个相同的 `delete` 语句。捕获所有异常的机制在我们的程序中引入了至少两条可能的执行路径。这也意味着我们必须确保在两个地方释放资源。在正常情况下，这种捕获所有异常的处理器是不被提倡的。但在这个例子中，我们别无选择，只能捕获所有可能发生的异常，因为我们必须先释放资源，然后再将异常对象进一步抛出以便在其他地方处理（例如，在函数的调用点）。

在这个简化的例子中，我们只有两条路径。在实际程序中，可能存在更多的执行路径。忘记某个 `delete` 的概率要高得多。任何被遗忘的 `delete` 都会导致危险的资源泄漏。

警告：不要低估资源泄漏！资源泄漏是一个 `严重的问题`，特别是对于长时间运行的进程，以及那些快速分配大量资源但在使用后未释放的进程。如果操作系统资源不足，可能导致关键的系统状态。此外，资源泄漏可能成为安全问题，因为攻击者可以在拒绝服务攻击中利用它们。

对于我们这个小例子，最简单的解决方案可能是在栈上分配资源，而不是在堆上分配，如代码清单 5-2 所示。

```
void doSomething() {
    ResourceType resource;
    // ...对 resource 执行某些操作...
    resource.foo();
}
```
代码清单 5-2 更简单的方法：在栈上处理资源

通过这种更改，资源在任何情况下都能被安全地移除。但有时不可能将所有内容都分配在栈上，正如我们在第 4 章的“不要传递或返回 0 (`nullptr`)”一节中所讨论的那样。那么文件句柄、操作系统资源等又该如何处理呢？

核心问题是：**我们如何保证分配的资源总是被释放？**

### 资源获取即初始化 (RAII)

*资源获取即初始化* (RAII) 是一种惯用法（参见第 9 章关于惯用法的内容），可以帮助安全地处理资源。这种惯用法也被称为*构造函数获取，析构函数释放* (CADRe) 和*基于作用域的资源管理* (SBRM)。

RAII 利用了类的构造函数和相应析构函数之间的对称性。我们可以在类的构造函数中分配资源，并在析构函数中释放它。如果我们将这样的类创建为模板，它可以用于不同类型的资源。请参见代码清单 5-3。

```
template <typename RESTYPE>
class ScopedResource final {
public:
    ScopedResource() { managedResource = new RESTYPE(); }
    ~ScopedResource() { delete managedResource; }
    RESTYPE* operator->() const { return managedResource; }
    RESTYPE& operator*() const { return *managedResource; }
private:
    RESTYPE* managedResource;
};
```
代码清单 5-3 一个非常简单的类模板，可以管理多种类型的资源

现在我们可以使用名为 `ScopedResource` 的类模板，如代码清单 5-4 所示。

```
#include "ScopedResource.h"
#include "ResourceType.h"

void doSomething() {
    ScopedResource<ResourceType> resource;
    try {
        // ...对 resource 执行某些操作...
        resource->foo();
    } catch (...) {
        // 在此处执行错误处理...
    }
}
```
代码清单 5-4 使用 `ScopedResource` 管理 `ResourceType` 的实例

可以很容易地看到，不需要使用 `new` 或 `delete`。如果 `resource` 超出作用域（这可能在方法的多个点发生），则包装的 `ResourceType` 类型实例会通过 `ScopedResource` 的析构函数自动删除。

但通常没有必要重新发明轮子并实现这样一个包装器，这种包装器也被称为智能指针。

### 智能指针

自 C++11 起，标准库提供了不同且高效的智能指针实现，便于使用。这些指针在被引入 C++ 标准之前，已经在著名的 Boost 库项目中经过了长期开发，可以认为它们尽可能做到了万无一失。智能指针降低了内存泄漏的可能性。此外，它们的引用计数器机制被设计为线程安全的。

本节提供一个简要概述。

#### 使用 `std::unique_ptr<T>` 的独占所有权

类模板 `std::unique_ptr<T>`（定义在 `<memory>` 头文件中）管理一个指向类型 `T` 对象的指针。顾名思义，这个智能指针提供独占所有权，即一个对象在同一时间只能被一个 `std::unique_ptr<T>` 实例拥有，这是它与接下来要解释的 `std::shared_ptr<T>` 的主要区别。这也意味着不允许进行拷贝构造和拷贝赋值。

它的使用非常简单：

```
#include <memory>

class ResourceType {
    //...
};

//...

std::unique_ptr<ResourceType> resource1 { std::make_unique<ResourceType>() };
// ... 或者使用类型推导更简洁 ...
auto resource2 { std::make_unique<ResourceType>() };
```

构造完成后，`resource` 的使用方式非常类似于指向 `ResourceType` 实例的常规指针。（`std::make_unique<T>` 在“避免使用 new 和 delete”一节中解释）。例如，你可以使用 `*` 和 `->` 运算符进行解引用：

```
resource->foo();
```

当然，如果 `resource` 超出作用域，它所包含的 `ResourceType` 类型实例会被安全释放。但最棒的是，`resource` 可以轻松放入容器中，例如放入 `std::vector`：

```
#include "ResourceType.h"
#include <memory>
#include <vector>

using ResourceTypePtr = std::unique_ptr<ResourceType>;
using ResourceVector = std::vector<ResourceTypePtr>;

//...
ResourceTypePtr resource { std::make_unique<ResourceType>() };
ResourceVector aCollectionOfResources;
aCollectionOfResources.push_back(std::move(resource));
// 重要提示：此时，'resource' 的实例为空！
```

请注意，我们确保 `std::vector::push_back()` 调用 `std::unique_ptr<T>` 的移动构造函数和移动赋值运算符（参见下一章关于移动语义的部分）。因此，`resource` 不再管理任何对象，并被视为空。

如前所述，`std::unique_ptr<T>` 不允许拷贝构造。然而，可以使用移动语义（我们将在后面的章节详细讨论移动语义）将托管资源的独占所有权转移到另一个 `std::unique_ptr<T>` 实例，方式如下：

```
std::unique_ptr<ResourceType> pointer1 { std::make_unique<ResourceType>() };
std::unique_ptr<ResourceType> pointer2; // pointer2 尚未拥有任何资源
pointer2 = std::move(pointer1);         // 现在 pointer1 为空，pointer2 是新的所有者
```

#### 使用 `std::shared_ptr<T>` 实现共享所有权

类模板 `std::shared_ptr<T>`（定义在 `<memory>` 头文件中）的实例可以接管类型为 `T` 的资源的所有权，并与其他 `std::shared_ptr<T>` 实例共享此所有权。换句话说，对于类型 `T` 的**单个**实例的所有权，以及随之而来的删除责任，可以由**多个**共享所有者共同接管。

`std::shared_ptr<T>` 提供了类似简单有限垃圾回收器的功能。该智能指针的实现包含一个引用计数器，用于监控还有多少个拥有共享对象的指针实例存在。当最后一个指针实例被销毁时，它会释放所管理的资源。

图 5-1 展示了一个类图以及一个对象图。图中下方区域（即对象图部分）描绘了运行系统中的一个快照：三个 `Client` 类的匿名实例通过三个 `std::shared_ptr` 实例共享同一个资源（`:Resource`）。`_M_use_count` 属性代表 `std::shared_ptr` 的引用计数器。

![../images/429836_2_En_5_Chapter/429836_2_En_5_Fig1_HTML.jpg](img/429836_2_En_5_Fig1_HTML.jpg)
图 5-1 三个客户端通过智能指针共享一个资源

与之前讨论的 `std::unique_ptr<T>` 不同，`std::shared_ptr<T>` 自然是可拷贝构造的。但你可以通过使用 `std::move<T>` 来确保被管理的资源被移动：

```
std::shared_ptr<ResourceType> pointer1 { std::make_shared<ResourceType>() };
std::shared_ptr<ResourceType> pointer2;
pointer2 = std::move(pointer1); // 引用计数不会被修改，pointer1 变为空
```

在这种情况下，引用计数器不会被修改，但在移动操作后使用变量 `pointer1` 时必须小心，因为它已为空，即持有 `nullptr`。移动语义和工具函数 `std::move<T>` 将在后续章节中讨论。

# 无所有权，但通过 `std::weak_ptr<T>` 实现安全访问

有时，我们需要一个非拥有型指针来指向由一个或多个共享指针拥有的资源。起初你可能会说，好吧，但这有什么问题呢？我随时可以通过调用 `std::shared_ptr<T>` 实例的 `get()` 成员函数来获取其原始指针。参见代码清单 5-5。

```
std::shared_ptr resource {std::make_shared() };
// ...
ResourceType* rawPointerToResource { resource.get() };
代码清单 5-5
从 std::shared_ptr 实例获取常规指针
```

**小心脚下！** 这可能会很危险。如果程序中某处最后一个 `std::shared_ptr<ResourceType>` 实例被销毁，而此原始指针仍在某处使用，会发生什么？原始指针将指向无人区，使用它可能导致严重问题（还记得上一章关于未定义行为的警告吗？）。你完全无法判断该原始指针是指向资源的有效地址，还是内存中的任意位置。

如果你需要一个指向资源但不拥有所有权的指针，应该使用 `std::weak_ptr<T>`（定义在 `<memory>` 头文件中），它对资源的生命周期没有影响。`std::weak_ptr<T>` 仅仅“观察”被管理的资源，并且可以被询问其是否有效。参见代码清单 5-6。

```
01  #include

03  void doSomething(const std::weak_ptr& weakResource) {
04    if (! weakResource.expired()) {
05      // 现在我们知道 weakResource 包含一个指向有效对象的指针
06      std::shared_ptr sharedResource = weakResource.lock();
07      // 使用 sharedResource...
08    }
09  }

11  int main() {
12    auto sharedResource{ std::make_shared() };
13    std::weak_ptr weakResource{ sharedResource };

15    doSomething(weakResource);
16    sharedResource.reset(); // 删除被管理的 ResourceType 实例
17    doSomething(weakResource);

19    return 0;
20  }
代码清单 5-6
使用 std::weak_ptr 处理非拥有的资源
```

如代码清单 5-6 的第 4 行所示，我们可以询问弱指针对象是否管理着一个有效的资源。这是通过调用其 `expired()` 成员函数完成的。`std::weak_ptr<T>` 不提供解引用运算符，如 `*` 或 `->`。如果我们想使用该资源，必须首先调用 `lock()` 函数（见第 6 行）从中获取一个共享指针对象。

你现在可能会问，这种智能指针类型的用例是什么？为什么它是必要的，因为你在任何需要资源的地方都可以直接使用 `std::shared_ptr<T>`？

首先，通过 `std::shared_ptr<T>` 和 `std::weak_ptr<T>`，你可以在软件设计中区分资源的所有者和资源的使用者。并非每个仅为了某个限时任务而需要资源的软件单元都想成为其所有者。正如我们在上一个示例的 `doSomething()` 函数中所见，有时只需在有限时间内将弱指针“提升”为强指针就足够了。

一个很好的例子是对象缓存：为了性能效率，缓存会将最近访问的对象在内存中保留一段时间。缓存中的对象通过 `std::shared_ptr<T>` 实例持有，并附带一个最后使用的时间戳。定期会运行一种垃圾回收器进程，扫描缓存并决定销毁那些在定义的时间跨度内未被使用的对象。

在缓存对象被使用的地方，会使用 `std::weak_ptr<T>` 的实例来持有指向这些对象的非拥有指针。如果这些 `std::weak_ptr<T>` 实例的 `expired()` 成员函数返回 true，则说明垃圾回收器进程已将这些对象从缓存中清除。反之，可以使用 `std::weak_ptr<T>::lock()` 函数从中获取一个 `std::shared_ptr<T>`。现在，即使垃圾回收器进程被激活，该对象也可以安全使用。该进程可以评估 `std::shared_ptr<T>` 的使用计数，并确认该对象当前在缓存外至少有一个用户。因此，对象的生命周期将被延长。或者，该进程可以从缓存中删除该对象，这不会影响其使用者。

另一个例子是处理循环依赖。例如，如果你有一个类 `A` 需要一个指向另一个类 `B` 的指针，反之亦然，那么最终会形成循环依赖。如果你使用 `std::shared_ptr<T>` 来指向各自的类，如清单 5-7 所示，最终可能导致内存泄漏。其原因在于，相应共享指针实例中的使用计数永远不会递减到 0。因此，这些对象永远不会被删除。

```
#include 
class B; // 前向声明
class A {
public:
void setB(std::shared_ptr& pointerToB) {
myPointerToB = pointerToB;
}
private:
std::shared_ptr myPointerToB;
};
class B {
public:
void setA(std::shared_ptr& pointerToA) {
myPointerToA = pointerToA;
}
private:
std::shared_ptr myPointerToA;
};
int main() {
{ // 花括号构建一个作用域
auto pointerToA = std::make_shared();
auto pointerToB = std::make_shared();
pointerToA->setB(pointerToB);
pointerToB->setA(pointerToA);
}
// 此时，A 和 B 的实例各有一个“迷失在空间中”（内存泄漏！）
return 0;
}
清单 5-7
因粗心使用 std::shared_ptr 导致的循环依赖问题
```

如果将类中的 `std::shared_ptr<T>` 成员变量替换为指向另一个类的非拥有弱指针（`std::weak_ptr<T>`），内存泄漏问题就解决了。参见清单 5-8。

```
class B; // 前向声明
class A {
public:
void setB(std::shared_ptr& pointerToB) {
myPointerToB = pointerToB;
}
private:
std::weak_ptr myPointerToB;
};
class B {
public:
void setA(std::shared_ptr& pointerToA) {
myPointerToA = pointerToA;
}
private:
std::weak_ptr myPointerToA;
};
// ...
清单 5-8
使用 std::weak_ptr 正确实现循环依赖
```

基本上，循环依赖在应用程序代码中是一种糟糕的设计，应尽可能避免。在底层库中可能存在少数例外情况，循环依赖不会引起严重问题。但除此之外，你应该遵循*无环依赖原则*，该原则在第 6 章的专门章节中讨论。

## 原子智能指针

正如我简要提到的，`std::shared_ptr<T>` 和 `std::weak_ptr<T>` 的实现天生是线程安全的。但这仅适用于指针的引用计数块，而不适用于它们所管理和共享的资源！`std::shared_ptr<T>` 保证引用计数的递增和递减，以及在必要时删除所管理的资源，这些操作都是原子的。

> 原子操作
>
> 在计算机科学和软件开发中，*原子操作*是由多个单一操作组成的复合体，可被视为一个不可分割的逻辑单元。这意味着它们要么整体成功，要么整体失败。原子操作在数据库变更（所谓的事务安全性）以及实现锁定机制以避免并行编程中的数据竞争中扮演着重要角色。

相比之下，这些指针无法保证它们所管理的资源的使用是原子的，也无法保证对它们调用的非 `const` 方法（例如，分配新资源）是原子的（因此是线程安全的）。第二个问题现在通过 C++20 引入的两个 `std::atomic<T>` 的新部分特化来解决：`std::atomic<std::shared_ptr<T>>` 和 `std::atomic<std::weak_ptr<U>>`（两者都在 `<memory>` 头文件中定义）。为了防止在并发环境中使用标准智能指针时出现数据竞争和未定义行为，应改用原子智能指针类型。**但是，请小心：** 你应始终牢记，即使使用这些原子指针，所管理的资源仍然不受数据竞争的保护！

## 避免显式使用 New 和 Delete

在现代 C++ 程序中，编写应用程序代码时应避免显式调用 `new` 和 `delete`。为什么？嗯，简单而简短的解释是：`new` 和 `delete` 增加了复杂性。

更详细的答案是：每当不可避免地要调用 `new` 和 `delete` 时，就必须处理一种特殊的、非默认的情况，一种需要特殊处理的情况。为了理解这些特殊情况，让我们先看看默认情况——任何 C++ 开发者都应努力追求的情况。

可以通过以下措施避免显式调用 `new` 和/或 `delete`：

*   **尽可能使用栈上的分配。** 栈上的分配简单（记住第 3 章讨论的 KISS 原则）且安全。不可能泄漏任何在栈上分配的内存。一旦资源超出作用域，它就会被销毁。你甚至可以通过值从函数返回对象，从而将其内容传递给调用函数。

*   **要在堆上分配资源，请使用“make 函数”。** 使用 `std::make_unique<T>` 或 `std::make_shared<T>` 来实例化资源，并立即将其包装到一个负责管理该资源的管理器对象（即智能指针）中。

*   **在适当的地方使用容器（标准库、Boost 或其他）。** 这些精心设计的容器是防弹的，并能以正确的方式管理其元素的存储空间。相反，在自行开发的数据结构和序列的情况下，你被迫自己实现整个存储管理，这可能是一项复杂且容易出错的任务。

*   **为需要特定内存管理的专有第三方库的资源提供包装器**（参见下一节）。

### 管理专有资源

正如本节关于资源管理的引言所述，有时需要管理那些并非通过默认的 `new` 或 `delete` 运算符在堆上分配或释放的资源。这类资源的例子包括：文件系统中已打开的文件、数据库连接、动态加载的模块（例如，Windows 操作系统上的动态链接库 [DLL]），或图形用户界面中特定于平台的对象（例如，窗口、按钮、文本输入字段等）。

通常，这类资源是通过一种称为*句柄*的东西来管理的。句柄是对操作系统资源的抽象且唯一的引用。在 Windows 上，使用数据类型 `HANDLE` 来定义此类句柄。实际上，该数据类型在 `WinNT.h` 头文件（一个定义各种 Win32 API 宏和类型的 C 风格头文件）中定义如下：

```
typedef void *HANDLE;
```

例如，如果你想访问一个具有特定进程 ID 的正在运行的 Windows 进程，你可以使用名为 `OpenProcess()` 的 Win32 API 函数来获取该进程的句柄。

```
#include 
// ...
const DWORD processId = 4711;
HANDLE processHandle = OpenProcess(PROCESS_ALL_ACCESS, FALSE, processId);
```

当你使用完句柄后，必须使用 `CloseHandle()` 函数将其关闭：

```
BOOL success = CloseHandle(processHandle);
```

因此，我们拥有类似于 `new` 运算符及其对应的 `delete` 运算符的对称性。因此，也应该可以利用 RAII 惯用法，为此类资源使用智能指针。首先，我们只需将默认的删除器（它调用 `delete`）替换为一个调用 `CloseHandle()` 的自定义删除器：

```
#include  // Windows API 声明
class Win32HandleCloser {
public:
void operator()(HANDLE handle) const {
if (handle != INVALID_HANDLE_VALUE) {
CloseHandle(handle);
}
}
};
```

**小心！** 如果你通过编写类似下面的代码来定义类型别名，那么 `std::shared_ptr<T>` 将管理一个类型为 `void**` 的东西，因为 `HANDLE` 被定义为 `void` 指针：

```
using Win32SharedHandle = std::shared_ptr; // 注意！
```

因此，针对 Win32 `HANDLE` 的智能指针必须定义如下：

```
using Win32SharedHandle = std::shared_ptr;
using Win32WeakHandle = std::weak_ptr;
```

> 注意
>
> 你不能在 C++ 中定义 `std::unique_ptr<void>`！这是因为 `std::shared_ptr<T>` 实现了类型擦除，而 `std::unique_ptr<T>` 没有。如果一个类支持类型擦除，意味着它可以存储任意类型的对象并正确地销毁它们。

如果你想使用共享句柄，必须注意在构造期间将自定义删除器 `Win32HandleCloser` 的实例作为参数传递：

```
const DWORD processId = 4711;
Win32SharedHandle processHandle { OpenProcess(PROCESS_ALL_ACCESS, FALSE, processId),
Win32HandleCloser() };
```

## 我们喜欢移动它

如果有人问我，哪个 C++11 特性对现代 C++ 程序现在和未来的编写方式影响最为深远，我会明确提名*移动语义*。我在第 4 章关于避免常规指针策略的部分简要讨论过 C++ 移动语义。但我认为它们非常重要，以至于我想在此深入探讨这个语言特性。

### 什么是移动语义？

在许多情况下，旧的 C++ 语言迫使我们使用拷贝构造函数，但实际上我们并不真正想要创建对象的深拷贝。相反，我们只是想“移动对象的有效载荷”。对象的有效载荷无非就是对象携带的嵌入式数据，也就是其他对象或像 `int` 这样的基本类型的成员变量。

这些我们不得不拷贝对象而不是移动对象的情况，例如：

*   从函数或方法中返回一个局部对象实例。在 C++11 之前，为了防止这些情况下的拷贝构造，经常使用指针。
*   将一个对象插入到 `std::vector` 或其他容器中。
*   `std::swap<T>` 模板函数的实现。

在许多前述情况下，没有必要保持源对象完好无损，即创建一个深度的、并且在运行时效率上通常代价高昂的拷贝，以便源对象保持可用。

C++11 引入了一个语言特性，使得移动对象的嵌入式数据成为了一等操作。除了拷贝构造函数和拷贝赋值运算符之外，类的开发者现在可以实现*移动构造函数*和*移动赋值运算符*（我们稍后会看到为什么实际上我们**不应该**这样做！）。移动操作通常非常高效。与真正的拷贝操作相反，源对象的数据只是被移交给目标对象，而操作的参数（源对象）被置于一种“空”或初始状态。

清单 5-9 中的示例展示了一个任意类，它显式实现了两种语义：拷贝构造函数（第 6 行）和赋值运算符（第 8 行），以及移动构造函数（第 7 行）和赋值运算符（第 9 行）。

```
01  #include 

03  class Clazz {
04  public:
05    Clazz() noexcept;                         // 默认构造函数
06    Clazz(const Clazz& other);                // 拷贝构造函数
07    Clazz(Clazz&& other) noexcept;            // 移动构造函数
08    Clazz& operator=(const Clazz& other);     // 拷贝赋值运算符
09    Clazz& operator=(Clazz&& other) noexcept; // 移动赋值运算符
10    virtual ~Clazz() noexcept;                // 析构函数

12  private:
13    // ...
14  };
清单 5-9
一个显式声明拷贝和移动特殊成员函数的示例类
```

> 注意
>
> `noexcept` 说明符指定一个函数是否可以抛出异常，将在本章后面“无抛出保证”一节中更详细地解释。

正如你稍后在“零规则”一节中会看到的，任何 C++ 开发者的主要目标应该是**不**显式声明和定义此类构造函数和赋值运算符。

移动语义与所谓的*右值引用*（见下一节）密切相关。当一个类的构造函数或赋值运算符将*右值引用*作为参数时，它分别被称为“移动构造函数”或“移动赋值运算符”。右值引用通过双与号运算符（`&&`）标记。为了更好地区分，带有单与号（`&`）的普通引用现在也被称为*左值引用*。

### 左值与右值的问题

`左值`和`右值`是历史术语（继承自 C 语言），因为左值通常可以出现在赋值表达式的左侧，而右值通常可以出现在赋值表达式的右侧。在我看来，对左值更好的解释是`定位值`。这清楚地表明，左值代表一个在内存中占据位置的对象（即，它拥有一个可访问且可识别的内存地址）。

相比之下，右值是表达式中所有不属于左值的对象。它们是临时对象或其子对象。因此，无法对右值进行任何赋值。

尽管这些定义源自古老的 C 语言世界，并且 C++11 还引入了更多类别（`xvalue`、`glvalue`和`prvalue`）以支持移动语义，但它们对于日常使用来说已经足够好了。

左值表达式最简单的形式是变量声明：

```
Type var1;
```

表达式`var1`是一个类型为`Type`的左值。以下声明也代表左值：

```
Type* pointer;
Type& reference;
Type& function();
```

左值可以作为赋值操作的左操作数，例如本例中的整型变量`theAnswerToAllQuestions`：

```
int theAnswerToAllQuestions = 42;
```

将内存地址赋值给指针也清楚地表明指针是一个左值：

```
Type* pointerToVar1 = &var1;
```

而字面量“42”则是一个右值。它不表示内存中可识别的位置，因此无法对其赋值（当然，右值也会在栈的数据段中占用内存，但这种内存是临时分配的，并在赋值操作完成后立即释放）：

```
int number = 23; // 可行，因为 'number' 是左值
42 = number; // 编译器错误：赋值左操作数需要左值
```

你不相信上面通用示例中第三行的`function()`是左值吗？它确实是！你可以编写以下（毫无疑问有些古怪的）代码，编译器会毫无怨言地编译通过：

```
int theAnswerToAllQuestions = 42;
int& function() {
return theAnswerToAllQuestions;
}
int main() {
function() = 23; // 可行！
return 0;
}
```

### 不要到处强制使用移动语义

也许你已经注意到，在代码示例中使用了辅助函数`std::move<T>()`（定义在`<utility>`头文件中）来强制编译器使用移动语义。

首先，这个小型辅助函数的名称具有误导性。`std::move<T>()`并不会移动任何东西。它或多或少是一种强制类型转换，用于生成指向类型`T`对象的右值引用。

在大多数情况下，没有必要这样做。在正常情况下，构造函数或赋值运算符的拷贝版本与移动版本之间的选择，是在编译时通过重载解析自动完成的。编译器会判断它面对的是左值还是右值，然后相应地选择最合适的构造函数或赋值运算符。C++标准库的容器类也会考虑移动操作所保证的异常安全级别（我们将在后面“预防胜于补救”一节中更详细地讨论这个主题）。

请特别注意这一点——不要编写像代码清单 5-11 中那样的代码。

```
#include <vector>
#include <string>
#include <utility>
using StringVector = std::vector<std::string>;
StringVector createVectorOfStrings() {
StringVector result;
// ...执行某些操作，使向量填充了许多字符串...
return std::move(result); // 糟糕且不必要，只需写"return result;"即可！
}
```

代码清单 5-11
`std::move()` 的不当使用

在`return`语句中使用`std::move<T>()`是完全不必要的，因为编译器知道该变量是一个候选对象，可以被移出函数（自 C++11 起，所有标准库容器以及标准库的许多其他类，如`std::string`，都支持移动语义）。更糟糕的影响可能是，它会干扰 RVO（`返回值优化`），这是当今几乎所有编译器都执行的一种特殊形式的`拷贝省略`。RVO 允许编译器在从函数或方法返回值时优化代价高昂的拷贝构造（请记住第 4 章关于拷贝省略的边栏）。

始终牢记第 3 章的重要原则：**谨慎对待优化！** 不要仅仅因为你认为自己比编译器更懂代码优化，就在代码中到处塞满`std::move<T>()`语句。你并不比编译器聪明！到处使用`std::move<T>()`会损害代码的可读性，并且你的编译器可能无法正确执行其优化策略。

### 零规则

作为一名经验丰富的 C++ 开发者，你可能了解`三规则`和`五规则`。三规则 [Koenig01] 最初由 Marshall Cline 于 1991 年提出，其核心内容是：如果一个类显式定义了析构函数，那么它几乎总应该同时定义拷贝构造函数和拷贝赋值运算符。随着 C++11 的到来，这一规则被扩展为五规则，因为语言中新增了移动构造函数和移动赋值运算符，如果一个类定义了析构函数，那么这两个特殊的成员函数也必须被定义。

三规则和五规则之所以在很长一段时间内都是 C++ 类设计中的良好建议，是因为如果开发者不考虑它们，就可能出现微妙的错误，如清单 5-12 中故意编写的糟糕代码示例所示。

```
#include <cstring>
class MyString {
public:
explicit MyString(const std::size_t sizeOfString) : data { new char[sizeOfString] } { }
MyString(const char* const charArray ) {
data = new char[strlen(charArray) + 1];
strcpy(data, charArray);
}
virtual ~MyString() { delete[] data; };
char& operator[](const std::size_t index) {
return data[index];
}
const char& operator[](const std::size_t index) const {
return data[index];
}
// ...
private:
char* data;
};
```

清单 5-12
一个不恰当的字符串类实现

这确实是一个非常业余的字符串类实现，存在一些缺陷，例如，缺少对传入初始化构造函数的参数是否为 `nullptr` 的检查，并且完全忽略了字符串可以增长和缩短的事实。当然，如今没有人需要自己实现一个字符串类，从而重复造轮子。C++ 标准库中提供了 `std::string`，这是一个经过充分验证的字符串类。然而，基于这个例子，很容易说明为什么遵守五规则很重要。

为了确保初始化构造函数为内部字符串表示分配的内存能够被安全释放，必须显式定义并实现一个析构函数来完成这项工作。然而，在前面的类中，违反了五规则，缺少显式的拷贝/移动构造函数以及拷贝/移动赋值运算符。

现在，假设我们以下列方式使用 `MyString` 类：

```
int main() {
MyString aString("Test", 4);
MyString anotherString { aString }; // 哎呀！:-(
return 0;
}
```

由于 `MyString` 类没有显式定义拷贝或移动构造函数，编译器会合成这些特殊的成员函数；也就是说，编译器会生成一个默认的拷贝构造函数和一个默认的移动构造函数。这些默认实现仅创建源对象成员变量的浅拷贝。在我们的例子中，字符指针 `data` 中存储的地址值被复制了，但该指针所指向的内存区域并未被复制。

这意味着：在调用自动生成的默认拷贝构造函数创建 `anotherString` 之后，`MyString` 的两个实例共享相同的数据，如图 5-2 所示的调试器变量视图中可以清楚地看到。

![../images/429836_2_En_5_Chapter/429836_2_En_5_Fig2_HTML.jpg](img/429836_2_En_5_Fig2_HTML.jpg)

图 5-2

两个字符指针指向同一个内存地址

如果字符串对象被销毁，这将导致内部数据被双重释放，从而可能引发严重问题，例如段错误或未定义行为。

在正常情况下，没有理由为一个类显式定义析构函数。每当你被迫定义析构函数时，这都是一种明显的例外情况，因为它表明你需要在对象生命周期结束时对资源进行一些需要相当大努力的特殊处理。通常需要非平凡的析构函数来释放资源，例如堆上的内存。因此，你还需要显式定义拷贝/移动构造函数和拷贝/移动赋值运算符，以便在拷贝或移动时正确处理这些资源。这就是五规则的含义。

处理这个问题有不同的方法。例如，我们可以提供显式的拷贝/移动构造函数和拷贝/移动赋值运算符来正确处理已分配的内存，例如，通过创建指针所指向内存区域的深拷贝，或者将内存的所有权从源对象转移到目标对象。

另一种方法是禁止拷贝和移动，并阻止编译器生成这些函数的默认版本。从 C++11 开始，可以通过删除这些特殊的成员函数来实现这一点，这样任何使用已删除函数的行为都是非法的，也就是说，程序将无法编译。参见清单 5-13。

```
class MyString {
public:
explicit MyString(const std::size_t sizeOfString) : data { new char[sizeOfString] } { }
MyString(const char* const charArray ) {
data = new char[strlen(charArray) + 1];
strcpy(data, charArray);
}
virtual ~MyString() { delete[] data; };
MyString(const MyString&) = delete;
MyString(MyString&&) = delete;
MyString& operator=(const MyString&) = delete;
MyString& operator=(MyString&&) = delete;
// ...
};
```

清单 5-13
一个修改后的 `MyString` 类，显式删除了拷贝构造函数和拷贝赋值运算符

问题在于，通过删除这些特殊的成员函数，该类的使用范围变得非常有限。例如，`MyString` 现在不能用于 `std::vector`，因为 `std::vector` 要求其元素类型 `T` 实现移动语义，并且 vector 的某些操作还要求它是可拷贝赋值和可拷贝构造的。

好吧，现在是时候选择另一种方法并换个思路了。我们要做的是摆脱那个释放已分配资源的析构函数。如果这成功了，那么根据五规则，也就没有必要显式提供其他特殊的成员函数了。参见清单 5-14。

```
#include <vector>
#include <cstring>
class MyString {
public:
explicit MyString(const std::size_t sizeOfString) {
data.resize(sizeOfString, ' ');
}
MyString(const char* const charArray, const size_t sizeOfArray) : MyString(sizeOfArray) {
if (charArray != nullptr) {
for (size_t index = 0; index < sizeOfArray && charArray[index] != '\0'; ++index) {
data[index] = charArray[index];
}
}
}
char& operator[](const std::size_t index) {
return data[index];
}
const char& operator[](const std::size_t index) const {
return data[index];
}
// ...
private:
std::vector<char> data;
};
```

清单 5-14
用字符向量替换字符指针使得显式析构函数变得多余

再次声明：我知道这是一个不切实际且业余的自制字符串实现，但这仅用于演示目的。

现在发生了什么变化？嗯，我们将私有成员的类型从 `char*` 替换为元素类型为 `char` 的 `std::vector`。因此，我们不再需要显式析构函数，因为当我们的 `MyString` 类型的对象被销毁时，我们无事可做。无需释放任何资源。结果，编译器生成的特殊成员函数，如拷贝/移动构造函数或拷贝/移动赋值运算符，在使用时会自动执行正确的操作，我们无需显式定义它们。这是个好消息，因为我们遵循了 KISS 原则（参见第 3 章）。

**这就引出了零规则！** 零规则由 R. Martinho Fernandes 在 2012 年的一篇博客文章中提出 [Fernandes12]。该规则也得到了 ISO 标准委员会成员 Peter Sommerlad 教授在 *Meeting C++ 2013* 会议演讲中的推广 [Sommerlad13]。

注意

零规则指出：编写类的方式应使得你无需声明/定义非虚析构函数（例外：继承层次结构中的基类应定义公有虚析构函数或受保护的非虚析构函数；参见 *C++ Core Guidelines* [Cppcore21] 中的规则 C.35！），也无需声明/定义拷贝/移动构造函数或拷贝/移动赋值运算符。应使用 C++ 智能指针和标准库类及容器来管理资源。

换句话说，零规则指出，你的类应设计成让编译器生成的用于拷贝、移动和析构的成员函数自动执行正确的操作。这使你的类更易于理解（始终牢记第 3 章的 KISS 原则），更不容易出错，也更易于维护。其背后的原则是通过编写更少的代码来做更多的事。

### 编译器是你的同事

正如我在其他地方所写，C++11 语言标准的出现从根本上改变了现代、整洁 C++ 程序的设计方式。程序员在编写现代 C++ 代码时使用的风格、模式和惯用法与以前完全不同。除了较新的 C++ 标准提供了许多有用的新特性来编写易于维护、易于理解、高效且可测试的 C++ 代码之外，还有一点也发生了变化：**编译器的角色！**

在过去，编译器仅仅是将源代码转换为计算机可执行的机器指令（目标代码）的工具；但现在，它正日益成为在不同层面上支持开发者的工具。与 C++ 编译器合作的三个指导原则如下：

*   所有能在编译时完成的事情都应在编译时完成。
*   所有能在编译时检查的事情都应在编译时检查。
*   所有编译器能知道的关于程序的信息都应由编译器决定。

在前面的章节中，你已经在一些地方体验到了编译器如何为你提供支持。例如，在关于移动语义的章节中，我们看到现代 C++ 编译器能够执行多种复杂的优化（例如，拷贝省略），我们无需再关心这些。在接下来的章节中，我将向你展示编译器如何支持开发者，并使许多事情变得简单得多。

# 自动类型推导

你还记得 C++11 之前 C++ 关键字 `auto` 的含义吗？我很确定它可能是该语言中最不为人知且最少使用的关键字。也许你记得在 C++98 或 C++03 中，`auto` 是一个所谓的存储类说明符，用于定义局部变量具有“自动存储期”，即变量在定义点创建，在退出其所属的代码块时销毁。自 C++11 起，除非另有指定，所有变量默认都具有自动存储期。因此，`auto` 之前的语义变得无用，该关键字获得了全新的含义。

如今，`auto` 用于`自动类型推导`，有时也称为`类型推断`。如果它被用作变量的类型说明符，则指定正在声明的变量的类型将由其初始化器自动推导（或推断），如下例所示：

```
auto theAnswerToAllQuestions = 42;
auto iter = begin(myMap);
const auto gravitationalAccelerationOnEarth = 9.80665;
constexpr auto sum = 10 + 20 + 12;
auto strings = { "The", "big", "brown", "fox", "jumps", "over", "the", "lazy", "dog" };
auto numberOfStrings = strings.size();
```

## 参数依赖名称查找 (ADL)

`参数依赖（名称）查找` (ADL)，也称为 `Koenig 查找`（以美国计算机科学家 Andrew Koenig 命名），是一种编译器技术，用于根据函数调用点传递给函数的参数类型来查找未限定的函数名（即没有命名空间前缀限定的函数名）。

假设你有一个像下面这样的 `std::map<K, T>`（定义在 `<map>` 头文件中）：

```
#include 
#include 
std::map words;
```

由于 ADL，如果你使用 `begin()` 或 `end()` 函数从容器获取迭代器，则无需指定命名空间 `std`。你可以简单地写成：

```
auto wordIterator = begin(words);
```

编译器不仅会查看局部作用域，还会查看包含参数类型的命名空间（在这种情况下，是 `map<K, T>` 的命名空间，即 `std`）。因此，在前面的例子中，编译器会在 `std` 命名空间中找到适用于 map 的 `begin()` 函数。

在某些情况下，你需要显式指定命名空间，例如，如果你想对简单的 C 风格数组使用 `std::begin()` 和 `std::end()`。

乍一看，使用 `auto` 而不是具体类型似乎是一个便利特性。开发者不再需要记住类型的名称。他们只需编写 `auto`、`const auto`、`auto&`（用于引用）或 `const auto&`（用于常量引用），剩下的工作由编译器完成，因为它知道所赋值变量的类型。自动类型推导当然也可以与 `constexpr` 结合使用（参见关于编译时计算的章节）。

不要害怕尽可能多地使用 `auto`（或 `auto&` 和 `const auto&`）。代码仍然是静态类型的，变量的类型是明确定义的。例如，前面例子中变量 `strings` 的类型是 `std::initializer_list<const char*>`，`numberOfStrings` 的类型是 `std::initializer_list<const char*>::size_type`。

开发者唯一需要注意的是，`auto` 会剥离 `const` 和引用限定符，因此粗心使用可能会导致产生不必要的拷贝。特别是在基于范围的 `for` 循环中，这很容易被忽视：

```
#include 
#include 
// 在代码的某处...
std::vector aLotOfStrings { .......... };
for (auto str : aLotOfStrings) {
// 注意：每个字符串都会被拷贝一份！
}
for (const auto& str : aLotOfStrings) {
// 避免了拷贝。
}
```

## Std::Initializer_List<T> [C++11]

在过去（C++11 之前），如果我们想使用字面量初始化标准库容器，我们必须这样做：

```
std::vector integerSequence;
integerSequence.push_back(14);
integerSequence.push_back(33);
integerSequence.push_back(69);
// ...以此类推...
```

自 C++11 起，我们可以简单地这样做：

```
std::vector integerSequence { 14, 33, 69, 104, 222, 534 };
```

其原因在于 `std::vector<T>` 有一个重载的构造函数，它接受一个所谓的初始化列表作为参数。初始化列表是一个类型为 `std::initializer_list<T>` 的对象（定义在 `<initializer_list>` 头文件中）。

当你使用一组用逗号分隔的字面量，并用一对花括号括起来时（即所谓的`花括号初始化列表`），会自动构造一个 `std::initializer_list<T>` 类型的实例。你可以为自己的类配备能够接受初始化列表的构造函数，如下例所示：

```
#include 
#include 
using WordList = std::vector;
class LexicalRepository {
public:
explicit LexicalRepository(const std::initializer_list& words) {
wordList.insert(begin(wordList), begin(words), end(words));
}
// ...
private:
WordList wordList;
};
int main() {
LexicalRepository repo { "The", "big", "brown", "fox", "jumps", "over",
"the", "lazy", "dog" };
// ...
return 0;
}
```

**注意**：不要将此初始化列表与类的构造函数成员初始化列表混淆！

自 C++14 起，还支持函数的自动返回类型推导。当返回类型具有难以记忆或难以命名的名称时（这在处理复杂的非标准数据类型作为返回类型时经常出现），这一点尤其有用。

```
auto function() {
std::vector, int>> returnValue;
// ...用数据填充 'returnValue'...
return returnValue;
}
```

我们之前还没有讨论过 lambda 表达式（将在第 7 章详细讨论），但 C++11 及更高版本允许你将 lambda 表达式存储在命名变量中：

```
auto square = [](const int x) { return x * x; };
```

也许你会疑惑，为什么在第 4 章中，我告诉你一个富有表现力且良好的名称对于代码的可读性很重要，并且应该是每个专业程序员的主要目标。而现在我却提倡使用关键字 `auto`，这会使仅通过阅读代码来快速识别变量类型变得更加困难。这难道不是矛盾的吗？

我的明确回答是：不，恰恰相反！除少数例外情况外，`auto` 可以提高代码的可读性。请看清单 5-15 中变量赋值的两种替代方案。

```
// 第 1 版：不使用 auto
std::shared_ptr createMonthlyInvoicesController =
std::make_shared();
// 第 2 版：使用 auto：
auto createMonthlyInvoicesController =
std::make_shared();
```

在我看来，使用 `auto` 的版本更易于阅读。没有必要显式重复类型，因为从其初始化器可以很清楚地看出 `createMonthlyInvoicesController` 的类型。顺便说一句，重复显式类型也违反了 DRY 原则（参见第 3 章）。而且，如果你考虑名为 `square` 的 lambda 表达式，其类型是一个唯一的、未命名的非联合类类型，这种类型如何显式定义呢？

### 提示

如果不会掩盖代码的意图，请尽可能使用 `auto`！

# 编译时计算

高性能计算（HPC）的爱好者、嵌入式软件开发人员以及倾向于使用静态常量表来分离数据和代码的程序员，都希望在编译时尽可能多地完成计算。其原因非常容易理解：所有可以在编译时计算或评估的内容，都不必在运行时计算或评估。换句话说，在编译时尽可能多地计算是提高程序运行时效率的捷径。这种优势有时会伴随着一个缺点，即编译代码所需的时间或多或少会增加。

自 C++11 起，`constexpr`（常量表达式）说明符使得在编译时评估函数或变量的值成为可能。随着后续的 C++14 标准，`constexpr` 的一些严格限制被解除。例如，`constexpr` 指定的函数之前只允许恰好有一个 `return` 语句。自 C++14 起，这一限制已被废除。

一个最简单的例子是，变量的值在编译时通过算术运算从字面量计算得出，如下所示：

```
constexpr int theAnswerToAllQuestions = 10 + 20 + 12;
```

如果变量 `theAnswerToAllQuestions` 是用 `const` 声明的，它也是一个常量；因此，你不能在运行时对其进行操作：

```
int main() {
// ...
theAnswerToAllQuestions = 23;  // 编译器错误：对只读变量赋值！
return 0;
}
```

还有 `constexpr` 函数：

```
constexpr int multiply(const int multiplier, const int multiplicand) {
return multiplier * multiplicand;
}
```

此类函数可以在编译时调用，但也可以像普通函数一样在运行时使用非 `const` 参数。这对于借助单元测试（参见第 2 章）来测试这些函数是必要的。

```
constexpr int theAnswerToAllQuestions = multiply(7, 6);
```

毫不意外，`constexpr` 指定的函数也可以递归调用，如清单 5-16 中的示例所示，该示例展示了一个计算阶乘的函数。

```
01  #include
02 
03  constexpr unsigned long long factorial(const unsigned short n) {
04    return n > 1 ? n * factorial(n - 1) : 1;
05  }
06 
07  int main() {
08    unsigned short number = 6;
09    auto result1 = factorial(number);
10    constexpr auto result2 = factorial(10);
11 
12    std::cout << "result1: " << result1 << ", result2: " << result2 << std::endl;
13    return 0;
14  }
```

前面的示例在 C++11 下可以工作。`factorial()` 函数只包含一条语句，并且从 `constexpr` 函数开始就允许递归。`main()` 函数包含两次对 `factorial()` 函数的调用。值得仔细看看这两个函数调用。

第 9 行的第一次调用使用变量 `number` 作为函数参数 `n` 的实参，其结果被赋值给一个非 `const` 变量 `result1`。第 10 行的第二次函数调用使用数字字面量作为实参，其结果被赋值给一个带有 `constexpr` 说明符的变量。这两个函数调用在运行时的差异，最好在反汇编的目标代码中观察。图 5-3 显示了 Eclipse CDT 的反汇编窗口中关键位置的目标代码。

![../images/429836_2_En_5_Chapter/429836_2_En_5_Fig3_HTML.jpg](img/429836_2_En_5_Fig3_HTML.jpg)

图 5-3

反汇编的目标代码

第 9 行的第一个函数调用产生了五条机器指令。其中第四条指令（`callq`）是跳转到内存地址`0x5555555549bd`处的`factorial()`函数。换句话说，很明显该函数是在运行时被调用的。相比之下，我们看到第 10 行对`factorial()`的第二次调用仅产生了一条简单的机器指令。`movq`指令将一个四字从源操作数复制到目标操作数。运行时没有昂贵的函数调用。`factorial(10)`的结果（十六进制为`0x375f00`，十进制为 3,628,800）已在编译时计算完成，并像常量一样存在于目标代码中。

正如我之前提到的，自 C++14 以来，C++11 中针对`constexpr`指定函数的一些限制已被取消。例如，一个`constexpr`指定的函数现在可以有多个`return`语句；它可以包含条件语句（如`if`-`else`分支）、"字面量"类型的局部变量或循环。基本上，只要不预设或要求仅在运行时环境中可用的内容（例如在堆上分配内存或抛出异常），几乎所有 C++语句都是允许的。

### 变量模板

我认为`constexpr`也可以用于模板这一点并不令人惊讶，如清单 5-17 中的示例所示。

```
#include 
template
concept FloatingPoint = std::floating_point;
template  requires FloatingPoint
constexpr T pi = T(3.1415926535897932384626433L);
清单 5-17
数学常量 pi 的变量模板
```

目前，我们先忽略清单 5-17 中的前几行代码，只关注最后两行。我们在那里看到的内容被称为`变量模板`。它是使用`#define`宏进行常量定义的陈旧风格（参见第 4 章中“避免宏”一节）的一个良好且灵活的替代方案。根据模板实例化时的使用上下文，数学常量 pi 的类型可以是`float`、`double`或`long double`。参见清单 5-18。

```
template 
constexpr T computeCircumference(const T radius) requires FloatingPoint {
return 2 * radius * pi;
}
int main() {
constexpr long double radius { 10.0L };
constexpr long double circumference = computeCircumference(radius);
std::cout << circumference << std::endl;
return 0;
}
清单 5-18
使用变量模板 pi 在编译时计算圆的周长
```

好的，那么清单 5-17 中变量模板`pi`之前的其他代码行是什么意思呢？嗯，我使用了 C++20 语言标准中一个期待已久的新特性，称为`概念`。概念是 C++模板机制的扩展，用于定义模板参数的约束或要求。在这个例子中，我定义了一个概念，强制变量模板`pi`和函数模板`computeCircumference`的使用者只能用浮点数据类型实例化它们，否则编译器会报错。我将在本章后面更详细地介绍 C++20 的概念。

最后但同样重要的是，值得注意的是，你也可以在编译时计算中使用类。你可以为类定义`constexpr`构造函数和成员函数。参见清单 5-19。

```
#include 
#include 
class Rectangle {
public:
constexpr Rectangle() = delete;
constexpr Rectangle(const double width, const double height) :
width { width }, height { height } { }
constexpr double getWidth() const { return width; }
constexpr double getHeight() const { return height; }
constexpr double getArea() const { return width * height; }
constexpr double getLengthOfDiagonal() const {
return std::sqrt(std::pow(width, 2.0) + std::pow(height, 2.0));
}
private:
double width;
double height;
};
int main() {
constexpr Rectangle americanFootballPlayingField { 48.76, 110.0 };
constexpr double area = americanFootballPlayingField.getArea();
constexpr double diagonal = americanFootballPlayingField.getLengthOfDiagonal();
std::cout << "美式足球场的面积是 " <<
area << " 平方米，其对角线的长度是 " << diagonal <<
" 米。" << std::endl;
return 0;
}
清单 5-19
Rectangle 是一个 constexpr 类
```

`constexpr`类可以在编译时和运行时使用。然而，与普通类相比，你不能定义虚成员函数（编译时没有多态性），并且`constexpr`类不能有显式定义的析构函数。

注意

清单 5-19 中的代码示例在某些 C++编译器上可能编译失败。按照目前的标准，C++标准并未将数值库（`<cmath>`头文件）中的常见数学函数（如`std::sqrt()`和`std::pow()`）指定为`constexpr`。编译器实现可以自行决定支持，但这并非强制要求。

然而，从整洁代码的角度来看，这些编译时计算应该如何评判呢？基本上，将`constexpr`添加到任何可能的地方是个好主意吗？

嗯，我的观点是`constexpr`不会降低代码的可读性。该说明符总是位于变量和常量定义之前，或函数或方法声明之前。因此，它不会造成太多干扰。另一方面，如果我明确知道某些内容永远不会在编译时求值，那么我也应该放弃使用该说明符。

## 禁止未定义行为

在 C++（以及其他一些编程语言）中，语言规范并未定义所有可能情况下的行为。在某些地方，规范明确指出特定操作在特定条件下是未定义的。在这种情况下，你无法预测会发生什么，因为程序的行为取决于编译器实现、底层操作系统或特殊的优化开关。这非常糟糕！程序可能会崩溃，或者悄无声息地生成错误结果。

以下是一个未定义行为的例子，即智能指针的错误使用：

```
const std::size_t NUMBER_OF_STRINGS { 100 };
std::shared_ptr arrayOfStrings(new std::string[NUMBER_OF_STRINGS]);
```

假设这个`std::shared_ptr<T>`对象是最后一个指向该字符串数组资源的对象，并且它在某处离开了作用域。会发生什么？

`std::shared_ptr<T>`的析构函数会减少共享所有者的计数，当计数器达到 0 时，智能指针所管理的资源（`std::string`数组）会通过调用其析构函数被销毁。但这样做是错误的，因为当你使用`new[]`分配托管资源时，你需要调用数组形式的`delete[]`而不是`delete`来释放资源，而`std::shared_ptr<T>`的默认删除器使用的是`delete`。

使用`delete`而非`delete[]`来删除数组会导致未定义行为。具体会发生什么并未明确说明。也许会导致内存泄漏，但这只是猜测。

注意

避免未定义行为！这是一个严重的错误，会导致程序悄无声息地行为异常。

有几种解决方案可以让智能指针正确地删除字符串数组。例如，你可以提供一个自定义删除器，它作为一个类似函数的对象（也称为仿函数；参见第 7 章）：

```
template 
struct CustomArrayDeleter {
void operator() (T const* pointer) {
delete [] pointer;
}
};
```

现在你可以像这样使用你自己的删除器：

```
const std::size_t NUMBER_OF_STRINGS { 100 };
std::shared_ptr arrayOfStrings(new std::string[NUMBER_OF_STRINGS], CustomArrayDeleter());
```

在 C++11 中，`<memory>`头文件中为数组类型定义了一个默认删除器：

```
const std::size_t NUMBER_OF_STRINGS { 100 };
std::shared_ptr arrayOfStrings(new std::string[NUMBER_OF_STRINGS], std::default_delete());
```

根据要满足的需求，你应该考虑使用`std::vector`或`std::array`来实现“事物数组”是否不是最佳解决方案。而从 C++20 开始，你可以避免在堆分配时显式使用`new`，并像这样简洁明了地完成操作：

```
auto arrayOfStrings{ std::make_shared(NUMBER_OF_STRINGS) };
```

## 类型丰富的编程

> *“不要相信名称。*

> *要相信类型。*

> *类型不会说谎。*

> *类型是你的朋友！”*
> 
> —Mario Fusco (@mariofusco)，2016 年 4 月 13 日，Twitter

1999 年 9 月 23 日，美国国家航空航天局（NASA）在经历了 10 个月的旅程后，失去了其前往太阳系第四颗行星的*火星气候轨道探测器 I*（一个机器人太空探测器）（图 5-4）。当航天器进入轨道插入阶段时，位于科罗拉多州的洛克希德·马丁航天公司推进团队与位于加利福尼亚州帕萨迪纳的 NASA 任务导航团队之间的重要数据传输失败。这个错误导致航天器过于接近火星大气层，并在那里立即烧毁。

![../images/429836_2_En_5_Chapter/429836_2_En_5_Fig4_HTML.jpg](img/429836_2_En_5_Fig4_HTML.jpg)

图 5-4

火星气候轨道探测器的艺术渲染图（作者：NASA/JPL/Corby Waste^(³)）

数据传输失败的原因是 NASA 任务导航团队使用了国际单位制（SI），而洛克希德·马丁的导航软件使用了英制单位（帝国测量系统）。任务导航团队使用的软件发送的值以磅力-秒（lbf·s）为单位，但轨道探测器的导航软件期望的值是以牛顿-秒（N·s）为单位的。NASA 的总经济损失为 3.28 亿美元。大约 200 名优秀航天工程师毕生的工作在几秒钟内化为乌有。

这个失败并非一个简单的软件错误的典型例子。两个系统本身可能都运行正确。但它揭示了软件开发中一个有趣的方面。工程团队之间的沟通和协调问题似乎是导致这次失败的根本原因。很明显：两个子系统之间没有进行过联合系统测试，并且两个子系统之间的接口也没有被恰当地设计。

> *“人们有时会犯错误。这里的问题不是错误本身，而是 NASA 系统工程、以及我们流程中用于检测错误的制衡机制的失败。这就是我们失去航天器的原因。”*
> 
> —Edward Weiler 博士，NASA 空间科学副主管 [JPL99]

事实上，我对火星气候轨道探测器的系统软件一无所知。但根据失败调查报告，我了解到一个软件产生的结果是“英制系统”单位，而另一个使用这些结果的软件期望它们是公制单位。

我想每个人都见过类似下面类中的 C++ 成员函数声明：

```
class SpacecraftTrajectoryControl {
public:
void applyMomentumToSpacecraftBody(const double impulseValue);
};
```

这个`double`代表什么？名为`applyMomentumToSpacecraftBody`的成员函数期望的值是什么单位？是以牛顿（N）、牛顿-秒（N·s）、磅力-秒（lbf·s）还是其他任何单位测量的值？事实上，我们不知道。`double`可以是任何东西。它当然是一种类型，但它不是一种语义类型。也许它已经在某处被文档化了，或者我们可以给参数起一个更有意义、更冗长的名称，比如`impulseValueInNewtonSeconds`，这总比没有好。但即使是最好的文档或参数名称也无法保证这个类的客户端不会向这个成员函数传递错误单位的值。

我们能做得更好吗？当然可以。

我们真正想要的是用丰富的语义来恰当地定义一个接口，就像这样：

```
class SpacecraftTrajectoryControl {
public:
void applyMomentumToSpacecraftBody(const Momentum& impulseValue);
};
```

在力学中，动量以牛顿-秒（Ns）为单位。一牛顿-秒（1 Ns）是一牛顿的力（在 SI 基本单位中为 1 kg m/s²）作用在一个物体（一个物理对象）上一秒钟所产生的冲量。

为了使用像`Momentum`这样的类型，而非不具体的浮点类型`double`，我们首先需要引入该类型。第一步，我们定义一个模板，用于在 MKS 单位制基础上表示物理量。MKS 是米（长度）、千克（质量）和秒（时间）的缩写。这三个基本单位可用于表示许多物理测量值。参见清单 5-20。

```
#include 
template 
struct MksUnit {
enum { metre = M, kilogram = K, second = S};
};
清单 5-20
用于表示 MKS 单位的类模板
```

你可能会好奇为什么第一行包含了类型特征库（`<type_traits>`头文件）？实际上，类型特征可用于检查类型的属性。

类型特征 [C++11]

`类型特征`可被视为 C++ 模板元编程的支柱之一。当开发者定义 C++ 模板时，用于实例化该模板的具体类型理论上可以是几乎任何东西。例如，当他们像这样定义一个类模板时：

```
template 
class MyClassTemplate {
// ...
};
```

模板参数`T`在实例化时可以被替换为`int`、`double`、`std::string`或任何其他自定义的任意数据类型。

利用类型特征，开发者可以让编译器在实例化时检查通用类型`T`具体对应哪种数据类型，并利用检查结果进行条件编译。从技术角度看，类型特征是一个简单的模板`struct`，如下所示：

```
template 
struct is_integral : bool_constant {
// ...
};
```

该类型特征检查`T`是否为整型（`bool`、`char`、`int`、`unsigned int`等）。当用具体数据类型实例化模板参数`T`后，类型特征会持有一个布尔成员常量（通常命名为`value`），其中包含检查结果。该值可以直接访问（`std::is_integral<T>::value`），但更简洁的写法`std::is_integral_v<T>`更为常见：

```
#include 
template 
class MyClassTemplate {
static_assert(std::is_integral_v , "T 必须是整型类型！");
};
int main() {
MyClassTemplate foo; // 正确！
MyClassTemplate bar;   // 错误：静态断言失败：T 必须是整型类型！
return 0;
}
```

另一类类型特征用于修改传递给模板参数`T`的具体类型。例如，类型特征`std::remove_reference<T>`将引用类型`T&`转换为`T`。转换结果可通过通常命名为`type`的成员类型别名访问。

在我们的场景中，需要借助 C++ 概念（concepts）来定义约束，因此要用到类型特征库。参见清单 5-21。

```
template 
struct IsMksUnitType : std::false_type { };
template 
struct IsMksUnitType> : std::true_type { };
template 
concept MksUnitType = IsMksUnitType::value;
清单 5-21
用于检查类型是否为 MksUnit 模板实例化的 C++ 概念
```

Std::True_Type 和 Std::False_Type（自 C++11 起）

自 C++11 起，标准库提供了类模板`std::integral_constant`（定义在`<type_traits>`头文件中），它接受一个整型类型和一个整型值作为模板参数。在`<type_traits>`头文件中还定义了两个类型别名`std::true_type`和`std::false_type`，用于处理`std::integral_constant`的模板参数`T`为`bool`类型的常见情况。简化定义如下：

```
using true_type  = integral_constant;
using false_type = integral_constant ;
```

这两个别名用于将布尔值`true`和`false`表示为类型，并作为许多类型特征的基类。它们可用于所谓的`标签分派`（tag dispatching），这是一种从一组重载函数中为给定类型选择合适的函数实现的技术。以下是一个小示例：

```
#include 
template 
auto calculateImpl(T value, std::true_type) {
// 算术类型的实现
}
template 
auto calculateImpl(T value, std::false_type) {
// 非算术类型的实现
}
template 
auto calculate(T value) {
return calculateImpl(value, std::is_arithmetic{});
}
```

根据用于调用`calculate()`函数的数据类型是否为算术类型（即整型或浮点型），编译器会在编译时选择相应的`calculateImpl()`函数模板。

借助这一概念（我将在后文更详细地讨论 C++20 的概念），我们希望确保在任何情况下，清单 5-22 中展示的模板类`Value`始终使用正确的实例化模板类`MksUnit`进行实例化。

# 物理量类型与算法

## 类型定义与类型安全

`template <typename U> requires MksUnitType <U>`
`class Value {`
`public:`
`explicit Value(const long double magnitude) noexcept : magnitude(magnitude) {}`
`long double getMagnitude() const noexcept {`
`return magnitude;`
`}`
`private:`
`long double magnitude{ 0.0 };`
`};`

*清单 5-22 用于表示 MKS 单位值的类模板*

接下来，我们可以使用这两个类模板为具体的物理量定义类型别名。以下是一些示例：

```
using DimensionlessQuantity = Value<MksUnit<0,0,0>>;
using Length = Value<MksUnit<1,0,0>>;
using Area = Value<MksUnit<2,0,0>>;
using Volume = Value<MksUnit<3,0,0>>;
using Mass = Value<MksUnit<0,1,0>>;
using Time = Value<MksUnit<0,0,1>>;
using Speed = Value<MksUnit<1,0,-1>>;
using Acceleration = Value<MksUnit<1,0,-2>>;
using Frequency = Value<MksUnit<0,0,-1>>;
using Force = Value<MksUnit<1,1,-2>>;
using Pressure = Value<MksUnit<1,1,-2>>; // Note: Pressure has the same dimensions as Force/Area
// ... 等等 ...
```

还可以定义 `Momentum`，它作为 `applyMomentumToSpacecraftBody` 成员函数的参数类型：

```
using Momentum = Value<MksUnit<1,1,-1>>;
```

在引入类型别名 `Momentum` 之后，以下代码将无法编译，因为没有合适的构造函数可以将 `double` 转换为 `Value<MksUnit<1,1,-1>>`：

```
SpacecraftTrajectoryControl control;
const double someValue = 13.75;
control.applyMomentumToSpacecraftBody(someValue); // 编译时错误！
```

下一个示例同样会导致编译时错误，因为 `Force` 类型的变量不能像 `Momentum` 那样使用，并且必须防止这些不同维度之间的隐式转换：

```
SpacecraftTrajectoryControl control;
Force force { 13.75 };
control.applyMomentumToSpacecraftBody(force); // 编译时错误！
```

但以下代码可以正常工作：

```
SpacecraftTrajectoryControl control;
Momentum momentum { 13.75 };
control.applyMomentumToSpacecraftBody(momentum);
```

这些单位也可以用于定义常量。为此，我们需要稍微修改类模板 `Value`。我们在初始化构造函数和 `getMagnitude()` 成员函数中添加关键字 `constexpr`（参见本章前面的“编译时计算”一节）。这使我们能够创建 `Value` 的编译时常量，这些常量无需在运行时初始化。稍后您将看到，我们现在还可以在编译时对物理值进行计算。

```
template <typename U> requires MksUnitType <U>
class Value {
public:
constexpr explicit Value(const long double magnitude) noexcept : magnitude { magnitude } {}
constexpr long double getMagnitude() const noexcept {
return magnitude;
}
private:
long double magnitude { 0.0 };
};
```

此后，可以像以下示例一样定义不同物理单位的常量：

```
constexpr Acceleration gravitationalAccelerationOnEarth { 9.80665 };
constexpr Pressure standardPressureOnSeaLevel { 1013.25 };
constexpr Speed speedOfLight { 299792458.0 };
constexpr Frequency concertPitchA { 440.0 };
constexpr Mass neutronMass { 1.6749286e-27 };
```

此外，如果实现了必要的运算符，还可以在不同单位之间进行计算。例如，以下是加法、减法、乘法和除法运算符模板，它们对两个不同 MKS 单位的值执行不同的计算：

```
template <typename U1, typename U2>
constexpr Value<MksUnit<U1::length + U2::length, U1::mass + U2::mass, U1::time + U2::time>>
operator+(const Value<U1>& lhs, const Value<U2>& rhs) noexcept {
return Value<...>(lhs.getMagnitude() + rhs.getMagnitude());
}
template <typename U1, typename U2>
constexpr Value<MksUnit<U1::length - U2::length, U1::mass - U2::mass, U1::time - U2::time>>
operator-(const Value<U1>& lhs, const Value<U2>& rhs) noexcept {
return Value<...>(lhs.getMagnitude() - rhs.getMagnitude());
}
template <typename U1, typename U2>
constexpr Value<MksUnit<U1::length + U2::length, U1::mass + U2::mass, U1::time + U2::time>>
operator*(const Value<U1>& lhs, const Value<U2>& rhs) noexcept {
return Value<...>(lhs.getMagnitude() * rhs.getMagnitude());
}
template <typename U1, typename U2>
constexpr Value<MksUnit<U1::length - U2::length, U1::mass - U2::mass, U1::time - U2::time>>
operator/(const Value<U1>& lhs, const Value<U2>& rhs) noexcept {
return Value<...>(lhs.getMagnitude() / rhs.getMagnitude());
}
```

现在你可以这样写：

```
constexpr Momentum impulseValueForCourseCorrection = Force { 30.0 } * Time { 3.0 };
SpacecraftTrajectoryControl control;
control.applyMomentumToSpacecraftBody(impulseValueForCourseCorrection);
```

这显然比将两个无意义的 `double` 相乘并将结果赋给另一个无意义的 `double` 有了显著改进。它非常具有表现力，而且更安全，因为你不能将乘法结果赋给 `Momentum` 类型变量以外的任何东西。

最棒的是：**类型安全在编译时得到保证！** 运行时没有开销，因为符合 C++11（及更高版本）的编译器可以执行所有必要的类型兼容性检查。

让我们更进一步。如果我们能写出类似下面的代码，岂不是非常方便和直观？

```
constexpr Acceleration gravitationalAccelerationOnEarth { 9.80665_ms2 };
```

即使这样，现代 C++ 也能实现。自 C++11 以来，我们可以通过定义特殊的函数——所谓的*字面量运算符*——为字面量提供自定义后缀：

```
constexpr Force operator"" _N(long double magnitude) {
return Force(magnitude);
}
constexpr Acceleration operator"" _ms2(long double magnitude) {
return Acceleration(magnitude);
}
constexpr Time operator"" _s(long double magnitude) {
return Time(magnitude);
}
constexpr Momentum operator"" _Ns(long double magnitude) {
return Momentum(magnitude);
}
// ...更多字面量运算符...
```

### 用户自定义字面量 [C++11]

基本上，字面量是一个编译时常量，其值在源文件中指定。自 C++11 以来，开发人员可以通过为字面量定义用户自定义后缀来生成用户定义类型的对象。例如，如果一个常量应该用美元 `$145.67` 的字面量初始化，可以通过编写以下表达式来实现：

```
constexpr Money amount = 145.67_USD;
```

在这种情况下，`_USD` 是表示货币金额的浮点字面量的用户自定义后缀（**重要提示：** 它们必须始终以下划线开头！）。为了能够使用用户自定义字面量，必须定义一个称为*字面量运算符*的函数：

```
constexpr Money operator"" _USD (const long double amount) {
return Money(amount);
}
```

一旦我们为物理单位定义了用户自定义字面量，就可以按以下方式使用它们：

```
Force force = 30.0_N;
Time time = 3.0_s;
Momentum momentum = force * time;
```

这种表示法对物理学家和其他科学家来说很熟悉，而且更加安全。通过类型丰富的编程和用户自定义字面量，你可以防止将表示秒值的字面量赋给 `Force` 类型的变量。

```
Force force1 = 3.0;     // 编译时错误！
Force force2 = 3.0_s;   // 编译时错误！
Force force3 = 3.0_N;   // 正常工作！
```

当然，也可以将用户自定义字面量与自动类型推导和/或常量表达式一起使用：

```
auto force = 3.0_N;
constexpr auto acceleration = 100.0_ms2;
```

这非常方便且相当优雅，不是吗？因此，以下是我对公共接口设计的建议。

**提示：创建强类型的接口（API）。**
换句话说，在公共接口和 API 中，你应尽量避免使用通用、低层级的内置类型，例如 `int`、`double`，或者最糟糕的 `void*`。这类非语义类型在某些情况下很危险，因为它们几乎可以代表任何东西。

**提示：** 有一些基于模板的库提供了物理量类型，包括所有 SI 单位。一个著名的例子是 `Boost.Units`（自 1.36.0 版本起成为 Boost 的一部分；参见 [`http://www.boost.org`](http://www.boost.org)）。此外，还有由 Nic Holthaus 开发的仅头文件库 UNITS 项目，可在 GitHub 上获取（[`https://github.com/nholthaus/units`](https://github.com/nholthaus/units)），它为物理量提供了一组数据类型、容器和特性。

## 了解你的库

你听说过“非我发明”（NIH）综合症吗？这是一种组织反模式。NIH 综合症是一个贬义词，用于描述许多开发组织中的一种立场，即忽视现有知识或经过验证的解决方案，仅仅因为它们并非源自本组织。这是一种“重新发明轮子”的形式，即重新实现其他地方已有的东西（库或框架）。这种态度背后的理由通常是认为内部开发必须在多个方面更胜一筹。人们常常错误地认为，与现有的成熟解决方案相比，内部开发的方案更便宜、更安全、更灵活、更可控。

事实上，只有少数公司能够成功开发出与市场上现有解决方案真正等价甚至更优的替代品。通常，这类开发的巨大投入与其微薄的收益并不相称。而且，自研的库或框架在质量上往往明显逊色于那些存在多年、已经成熟的现有解决方案。

在过去的几十年里，C++ 环境中涌现了许多优秀的库和框架。这些解决方案有足够的时间成熟，并已在成千上万的项目中成功使用。没有必要重新发明轮子。优秀的软件工匠应该了解这些库。并不需要了解这些库及其 API 的每一个微小细节。然而，知道在某些应用领域存在经过验证的解决方案，并且值得关注以纳入你的软件开发项目的候选范围，这是件好事。

### 善用 `<algorithm>`

> *“如果你想提高你所在组织的代码质量，请用一条目标替换你所有的编码规范：不要使用原始循环！”*
>
> ——Sean Parent，Adobe 首席软件架构师，在 CppCon 2013 上的发言

处理元素集合是编程中的日常事务。无论我们处理的是测量数据集合、电子邮件、字符串、数据库记录还是其他元素，软件都必须对它们进行过滤、排序、删除、操作等。

在许多程序中，我们可以找到“原始循环”（例如，手工编写的 `for` 循环或 `while` 循环），用于访问容器或序列中的部分或全部元素，以便对它们执行某些操作。一个简单的例子是以这种方式反转存储在 `std::vector` 中的整数顺序：

```
#include <vector>
std::vector<int> integers { 2, 5, 8, 22, 45, 67, 99 };
// ...程序中的某处：
std::size_t leftIndex = 0;
std::size_t rightIndex = integers.size() - 1;
while (leftIndex < rightIndex) {
int buffer = integers[rightIndex];
integers[rightIndex] = integers[leftIndex];
integers[leftIndex] = buffer;
++leftIndex;
--rightIndex;
}
```

这段代码基本上可以工作。但它有几个缺点。很难立即看出这段代码在做什么（实际上，`while` 循环内的前三行可以用 `<utility>` 头文件中的 `std::swap` 替代）。此外，以这种方式编写代码非常繁琐且容易出错。想象一下，如果由于某种原因，我们越过了 vector 的边界，试图访问一个超出范围的元素。与成员函数 `std::vector::at()` 不同，`std::vector::operator[]` 此时不会抛出 `std::out_of_range` 异常。这将导致未定义行为。

C++ 标准库提供了超过 100 个有用的算法，可以应用于容器或序列，用于搜索、计数和操作元素。它们都收集在 `<algorithm>` 头文件中。

例如，要反转任何标准库容器（例如 `std::vector`）中元素的顺序，我们可以简单地使用 `std::reverse`：

```
#include <vector>
#include <algorithm>
std::vector<int> integers = { 2, 5, 8, 22, 45, 67, 99 };
// ...程序中的某处：
std::reverse(begin(integers), end(integers));
// 'integers' 的内容现在为：99, 67, 45, 22, 8, 5, 2
```

与我们之前自己编写的解决方案不同，这段代码更加紧凑，不易出错，并且更易于阅读。由于 `std::reverse` 是一个函数模板（就像所有其他算法一样），它普遍适用于所有标准库序列容器、关联容器、无序关联容器、`std::string` 和原始数组（顺便说一句，在现代 C++ 程序中不应再使用原始数组；请参见第 4 章中的“优先使用标准库容器而非简单的 C 风格数组”一节）。参见清单 5-23。

```
#include <algorithm>
#include <string>
// 可以工作，但现代 C++ 程序不应使用原始数组
int integers[] = { 2, 5, 8, 22, 45, 67, 99 };
std::reverse(begin(integers), end(integers));
std::string text { "The big brown fox jumps over the lazy dog!" };
std::reverse(begin(text), end(text));
// 'text' 的内容现在为："!god yzal eht revo spmuj xof nworb gib ehT"
```

*清单 5-23 将 `std::reverse` 应用于 C 风格数组和字符串*

当然，反转算法也可以应用于容器或序列的子范围，如清单 5-24 所示。

```
std::string text { "The big brown fox jumps over the lazy dog!" };
std::reverse(begin(text) + 13, end(text) - 9);
// 'text' 的内容现在为："The big brown eht revo spmuj xof lazy dog!"
```

*清单 5-24 仅反转字符串的子区域*

### 自 C++17 起算法的并行化更简单

> *“你的免费午餐即将结束。”*
> ——赫布·萨特 [Sutter04]

上述引文出自 ISO C++ 标准化委员会成员赫布·萨特于 2004 年发表的一篇文章，其对象是全球软件开发人员。当时，处理器的时钟频率已停止逐年提升。换言之，串行处理速度已达到物理极限。取而代之的是，处理器越来越多地配备更多核心。这种处理器架构的发展带来了一个重大后果：开发者再也无法通过时钟频率来享受处理器性能的持续提升——也就是赫布所说的“免费午餐”——而是被迫开发大规模多线程程序，以更好地利用现代多核处理器。因此，开发者和软件架构师现在需要在软件架构和设计中考虑并行化。

在 C++11 问世之前，C++ 标准仅支持单线程编程，你必须使用第三方库（例如 Boost.Thread）或编译器扩展（例如 Open Multi-Processing——OpenMP）来实现程序的并行化。自 C++11 起，*线程支持库*可用于支持多线程和并行编程。标准库的这一扩展引入了线程、互斥锁、条件变量和期值（future）。

并行化一段代码需要良好的问题理解能力，并且必须在软件设计中相应考虑。否则，可能会因竞态条件导致细微错误，而这些错误极难调试。尤其是标准库中的算法，它们通常需要操作包含大量对象的容器，为了充分利用当今现代多核处理器，应简化开发者的并行化操作。

从 C++17 开始，标准库的部分内容已根据 *C++ 并行扩展技术规范*（ISO/IEC TS 19570:2015），也称为 *并行性 TS*（TS 代表技术规范）进行了重新设计。换句话说，随着 C++17 的发布，这些扩展成为了主线 ISO C++ 标准的一部分。其主要目标是减轻开发者在处理线程支持库中那些底层语言特性（如 `std::thread`、`std::mutex` 等）时的复杂任务负担。

实际上，这意味着大约 70 个广为人知的算法被重载，现在也提供一种或多种接受额外模板参数（称为 `ExecutionPolicy`）以实现并行化的版本。其中一些算法包括 `std::for_each`、`std::transform`、`std::copy_if` 或 `std::sort`。此外，还新增了七个同样可以并行化的算法，例如 `std::reduce`、`std::exclusive_scan` 或 `std::transform_reduce`。这些新算法在函数式编程中特别有用，这也是我在第 7 章讨论它们的原因。

#### 执行策略 [C++17/C++20]

随着标准 C++17 的出现，`<algorithm>` 头文件中的大部分算法模板已被重载，并且也提供了可并行化的版本。例如，除了 `std::find` 函数的现有模板外，还定义了另一个版本，它接受一个额外的模板参数来指定执行策略：

```cpp
// 标准（单线程）版本：
template<typename InputIt, typename T>
constexpr InputIt find(InputIt first, InputIt last, const T& value);

// 带有用户可定义执行策略的附加版本（自 C++17 起）：
template<typename ExecutionPolicy, typename ForwardIt, typename T>
ForwardIt find(ExecutionPolicy&& policy, ForwardIt first, ForwardIt last, const T& value);
```

C++20 中可用于模板参数 `ExecutionPolicy` 的四个标准策略标签是：

*   `std::execution::seq`（自 C++17 起）。一种执行策略类型，定义并行算法的执行可以是顺序的。因此，它与你使用不带执行策略的单线程标准版本算法模板函数几乎相同。

*   `std::execution::par`（自 C++17 起）。一种执行策略类型，定义并行算法的执行可以并行化。它允许实现在多个线程上执行该算法。**重要提示：** 并行算法不会自动防止关键数据竞争或死锁！你有责任确保在执行函数时不会发生数据竞态条件。

*   `std::execution::par_unseq`（自 C++17 起）。一种执行策略类型，定义并行算法的执行可以向量化、并行化或在线程间迁移。向量化利用了现代 CPU 的 SIMD（*单指令多数据*）指令集。SIMD 意味着处理器可以同时对多个数据点执行相同的操作。

*   `std::execution::unseq`（自 C++20 起）。一种执行策略类型，定义并行算法的执行可以向量化，即该算法利用 SIMD 并可以同时对多个数据元素执行相同的操作。

当然，并行排序一个只有少量元素的小向量是完全没有意义的。线程管理的开销将远高于性能提升。因此，执行策略也应该能够在运行时动态选择，例如，通过考虑向量的大小。不幸的是，就像 C++17 标准被采纳时的情况一样，所谓的*动态执行策略*也并未包含在 C++20 中。

对所有可用算法的完整讨论远远超出了本书的范围。但在对 `<algorithm>` 头文件以及 C++20 中并行化的高级可能性进行简短介绍之后，让我们看几个可以用算法实现的例子。

#### 容器的排序与输出

以下示例使用了 `<algorithm>` 头文件中的两个模板：`std::sort` 和 `std::for_each`。在内部，`std::sort` 使用快速排序算法。默认情况下，`std::sort` 内部的比较是使用元素的 `operator<` 函数执行的。这意味着，如果你想对你自己某个类的实例序列进行排序，必须确保该类型上正确实现了 `operator<`。参见代码清单 5-25。

```cpp
#include <iostream>
#include <vector>
#include <algorithm>
#include <iterator>
#include <string_view>

void printCommaSeparated(std::string_view text) {
    std::cout << text << ", ";
}

int main() {
    std::vector<std::string> names = { "Peter", "Harry", "Julia", "Marc", "Antonio", "Glenn" };
    std::sort(begin(names), end(names));
    std::for_each(begin(names), end(names), printCommaSeparated);
    return 0;
}
// 代码清单 5-25
// 对字符串向量进行排序并输出到标准输出
```

但这能不能更简单呢？当然可以！

#### 使用范围（Ranges）带来更多便利

也许你有时也问过自己，为什么算法没有更便捷的 API，而总是要用容器的两个迭代器（通常是起始迭代器和结束迭代器）来调用它们。毕竟，将算法应用于容器或序列中的所有元素，可能是最常见的用例。

你可能听说过所谓的 *C++14/17/20 范围库（Range Library）*，它由 ISO C++ 标准化委员会成员 Eric Niebler 编写。Eric 的库代码成为了一项正式提案的基础，旨在为 C++ 标准库添加范围支持。该提案于 2018 年 11 月被合并到 C++20 工作草案中，并最终成为 C++20 标准的一部分。

C++20 Ranges 是一个仅包含头文件的库，它简化了对 C++ 标准库容器或其他库（例如 Boost）容器的处理。借助这个库，你可以在各种情况下摆脱有时棘手的迭代器操作。例如，与其这样写：

```cpp
std::sort(std::begin(container), std::end(container));
```

你可以简单地写成：

```cpp
std::ranges::sort(container);
```

借助范围，清单 5-25 中的示例可以更简单地实现，并且可读性大大提高，如清单 5-26 所示。

```cpp
#include <iostream>
#include <vector>
#include <algorithm>
#include <string_view>

void printCommaSeparated(std::string_view text) {
    std::cout << text << ", ";
}

int main() {
    std::vector<std::string> names = { "Peter", "Harry", "Julia", "Marc", "Antonio", "Glenn" };
    std::ranges::sort(names);
    std::ranges::for_each(names, printCommaSeparated);
    return 0;
}
// 清单 5-26
// 借助范围对字符串向量进行排序和打印
```

对于 `<algorithm>` 头文件中许多需要迭代器作为参数的算法，在 `std::ranges` 命名空间中都有一个具有这种简化接口的对应替代方案。但 C++20 Ranges 提供的远不止这些：还有视图（Views）！

#### 使用视图实现非拥有范围

C++ 标准库中的容器是其元素的所有者。例如，如果你删除一个 `std::vector`，其中存储的所有元素也会被删除。

相比之下，视图是一类不拥有任何元素的范围。视图可以应用于其他范围，或这些范围的子区域，并为底层范围中的元素提供一种“转换后的视图”。这些“转换后的视图”由算法或操作生成。

重要的是要知道视图是惰性求值的，即无论它们对底层范围应用何种转换，都是在用户请求元素的那一刻执行的，*而不是*在创建视图时！换句话说，对容器应用 `std::reverse` 算法会立即改变其元素的顺序，而对同一容器应用 `std::views::reverse` 则不会在此时改变它：

```cpp
#include <vector>
#include <ranges>

std::vector<int> integers = { 2, 5, 8, 22, 45, 67, 99 };
auto view = std::views::reverse(integers); // 不会改变 'integers'
```

可以通过将视图和向量的第一个元素输出到 `stdout` 来证明视图不会操作底层范围：

```cpp
std::cout << *view.begin() << ", " << *integers.begin() << '\n';
```

输出如下：

```
99, 2
```

必须再次强调，视图 `view` 的第一个元素对应于名为 `integers` 的向量的最后一个元素这一计算是按需完成的。这也揭示了一个使用视图时需要考虑的问题：如果再次请求同一个元素，则必须再次执行相同的转换！这可能会导致性能损失，尤其是在进行复杂转换时。

目前就介绍到这里；你将在关于函数式编程的第 7 章中了解范围的更多特性。

#### 比较两个序列

清单 5-27 中的示例使用 `std::equal` 比较两个字符串序列。

```cpp
#include <iostream>
#include <vector>
#include <algorithm>
#include <iterator>

int main() {
    const std::vector<std::string> names1 { "Peter", "Harry", "Julia", "Marc", "Antonio", "Glenn" };
    const std::vector<std::string> names2 { "Peter", "Harry", "Julia", "John", "Antonio", "Glenn" };
    const bool isEqual = std::equal(begin(names1), end(names1), begin(names2), end(names2));

    if (isEqual) {
        std::cout << "两个序列的内容相等。\n";
    } else {
        std::cout << "两个序列的内容不同。\n";
    }
    return 0;
}
// 清单 5-27
// 比较两个字符串序列
```

默认情况下，`std::equal` 使用 `operator==` 比较元素。但你可以根据需要定义“相等性”。标准比较可以被自定义的比较操作替换，如清单 5-28 所示。

```cpp
#include <iostream>
#include <vector>
#include <algorithm>
#include <iterator>

bool compareFirstThreeCharactersOnly(const std::string& string1,
                                    const std::string& string2) {
    return (string1.compare(0, 3, string2, 0, 3) == 0);
}

int main() {
    const std::vector<std::string> names1 { "Peter", "Harry", "Julia", "Marc", "Antonio", "Glenn" };
    const std::vector<std::string> names2 { "Peter", "Harold", "Julia", "Maria", "Antonio","Glenn" };
    const bool isEqual = std::equal(begin(names1), end(names1), begin(names2),
                                    end(names2), compareFirstThreeCharactersOnly);

    if (isEqual) {
        std::cout << "两个序列中所有字符串的前三个字符相等。\n";
    } else {
        std::cout << "两个序列中所有字符串的前三个字符不同。\n";
    }
    return 0;
}
// 清单 5-28
// 使用自定义谓词函数比较两个字符串序列
```

如果比较函数 `compareFirstThreeCharactersOnly()` 不需要可重用性，那么进行比较的那一行也可以使用 lambda 表达式来实现，如下所示：

```cpp
// 仅比较每个字符串的前三个字符以确定相等性：
const bool isEqual =
    std::equal(begin(names1), end(names1), begin(names2), end(names2),
               [](const auto& string1, const auto& string2) {
                   return (string1.compare(0, 3, string2, 0, 3) == 0);
               });
```

我们将在第 7 章更详细地讨论 lambda 表达式。这种替代方案可能看起来更紧凑，但它不一定有助于代码的可读性。显式函数 `compareFirstThreeCharactersOnly()` 有一个语义化的名称，非常清楚地表达了比较的内容（而不是*如何*比较；请参阅第 4 章中的“使用意图揭示性名称”一节）。从使用 lambda 表达式的版本中，不一定能一眼看出究竟比较了什么。请始终牢记，代码的可读性应该是我们的首要目标之一。同时也要记住，源代码注释基本上是一种代码坏味，不适合用来解释难以阅读的代码（请回忆第 4 章中关于注释的章节）。

#### 善用 Boost 库

我无法在此对著名的 Boost 库（[`www.boost.org`](http://www.boost.org)，遵循 *Boost 软件许可证* 1.0 版发布）进行广泛介绍。该库（实际上是一个库的集合）过于庞大且功能强大，详细讨论已超出本书范围。此外，关于 Boost 的优秀书籍和教程也数不胜数。

但我认为，了解这个库及其内容至关重要。C++ 开发者在日常工作中遇到的许多问题和挑战，都可以通过 Boost 库中的组件得到很好的解决。

除此之外，Boost 还是多个库的“孵化器”，当这些库达到一定的成熟度后，有时会被接纳成为 C++ 语言标准的一部分。请注意，这并不一定意味着它们完全兼容！例如，`std::thread`（自 C++11 起成为标准的一部分）与 Boost.Thread 部分等价，但存在一些差异。例如，Boost 实现支持线程取消，而标准库直到 C++20（`std::jthread`）才提供此功能。另一方面，C++11 支持 `std::async`，但 Boost 不支持。

在我看来，了解 Boost 库，并在遇到合适的问题时想起它们能提供恰当的解决方案，是非常值得的。

### 更多你应该了解的库

除了标准库容器、`<algorithm>`、Ranges 和 Boost 之外，在编写代码时，还有一些其他库值得你考虑。以下是一个不完整的列表，当你遇到特定问题时，这些库值得一看：

*   **原子类型** `(<atomic>)`：自 C++11 起可用的一组模板和类型，不同线程可以同时对其进行操作而不会引发未定义行为（数据竞争；请参阅关于智能指针章节中“原子操作”的边栏）。核心元素是类模板 `std::atomic<T>`，可用于定义原子类型。对于所有整型数据类型，都预定义了相应的别名，例如 `atomic_int32_t` 对应 `std::atomic<int32_t>`。
*   **日期和时间工具** `(<chrono>)`：自 C++11 起，该语言提供了一组用于表示时钟、时间点和时间间隔的类型。在最新的 C++20 标准中，还增加了日期和时区支持。例如，你可以借助 `std::chrono::duration` 来表示时间间隔。通过 `std::chrono::system_clock`，可以使用系统范围的实时时钟。自 C++11 起，只需包含 `<chrono>` 头文件即可使用该库。
*   **伪随机数生成器库** (`<random>`)：自 C++11 起可用的一个库，提供了用于生成随机数和伪随机数的类。该库是旧的 C 库函数组合 `srand()` 和 `rand()` 的一个更好、更现代、更强大的替代方案。通过 `<random>` 头文件，开发者可以获得一系列随机数生成器（RNG），它们具有不同的引擎（最小标准、32 位和 64 位梅森旋转算法等）和分布（正态分布、均匀分布、伯努利分布等）。
*   **正则表达式库** `(<regex>)`：自 C++11 起，一个可用于在字符串内执行模式匹配的正则表达式库已可用。它还支持基于正则表达式的字符串内文本替换。自 C++11 起，只需包含 `<regex>` 头文件即可使用该库。
*   **文件系统库** `(<filesystem>)`：自 C++17 起，文件系统库已成为标准的一部分。在成为 C++ 主线标准之前，它是一项技术规范（ISO/IEC TS 18822:2015）。这个与操作系统无关的库提供了多种工具，用于对文件系统及其组件执行操作。借助 `<filesystem>`，你可以创建目录、复制文件、遍历目录条目、获取文件大小等。自 C++17 起，只需包含 `<filesystem>` 头文件即可使用该库。
    **提示** 如果你当前未使用 C++17 或更高标准，*Boost.Filesystem* 可能是一个替代方案。
*   **并发数据结构** (libcds)：一个主要由头文件组成的 C++ 模板库，由 Max Khizhinsky 编写，为并行高性能计算提供了无锁算法和并发数据结构实现。该库使用现代 C++（C++11 及更高版本）编写，并在 BSD 许可证下发布。`libcds` 及其文档可以在 SourceForge 上找到，网址为 [`http://libcds.sourceforge.net`](http://libcds.sourceforge.net)。

### 恰当的异常与错误处理

也许你听说过术语*横切关注点*？这个表述包含了所有那些难以通过模块化概念处理，因此需要软件架构和设计进行特殊处理的事情。其中一个典型的横切关注点是*安全性*。如果你的软件系统因某些质量要求而需要关注数据安全和访问限制，那么这是一个贯穿整个系统的敏感话题。你几乎需要在所有地方，实际上是在每个组件中处理它。

另一个横切关注点是*事务处理*。特别是在使用数据库的软件应用中，你必须确保所谓的*事务*（一系列连贯的单个操作）作为一个完整的逻辑单元要么全部成功，要么全部失败；它绝不能只部分完成。

再举一个例子，*日志记录*也是一个横切关注点。日志记录通常在整个软件系统中无处不在。有时，领域特定代码和生产代码中充斥着日志语句，这不利于代码的可读性和可理解性。

如果软件架构没有处理好这些横切关注点，可能会导致不一致的解决方案。例如，同一个项目中可能使用两种不同的日志框架，因为处理同一系统的两个开发团队决定选择不同的框架。

异常和错误处理是另一个横切关注点。处理需要特殊响应和处理的错误和不可预测的异常，在每个软件系统中都是强制性的。而且，系统级的错误处理策略当然应该是统一且一致的。因此，负责软件架构的人员必须在项目早期就设计并制定错误处理策略，这一点非常重要。

那么，指导我们制定良好错误处理策略的原则是什么？何时抛出异常是合理的？如何处理抛出的异常？异常绝对不应该用于什么目的？有哪些替代方案？

以下部分将介绍一些规则、指南和原则，帮助 C++ 程序员设计和实现良好的错误处理策略。

#### 预防胜于补救

处理错误和异常的一个基本且良好的策略是尽可能避免它们。原因显而易见：所有不可能发生的事情都无需处理。

也许你现在会说，这不过是老生常谈。当然，避免错误或异常要好得多，但有时它们是无法预防的。你说得对，这乍听起来确实很浅显。而且，是的，尤其是在使用第三方库、访问数据库或接入外部系统时，可能会发生无法预见的情况。但对于你自己的代码，即系统中你可以自由设计的部分，你可以采取适当措施来尽可能避免异常。

美国程序员、前 ISO C++ 标准化委员会成员、Boost C++ 库的创始成员之一大卫·亚伯拉罕斯，提出了关于所谓*异常安全*的理解，并在 1998 年的一篇论文 [Abrahams98] 中进行了阐述。这篇论文中制定的一套契约性指导方针，也被称为“亚伯拉罕保证”，对 C++ 标准库的设计以及该库处理异常的方式产生了重大影响。但这些指导方针不仅与底层库实现者相关，编写更高抽象层应用代码的软件开发人员也可以参考。

异常安全是接口设计的一部分。一个接口（API）不仅由函数签名（即函数的参数和返回类型）构成。调用函数时可能抛出的异常也是其接口的一部分。此外，还有三个方面必须考虑：

*   **前置条件：** 在调用函数或类的方法之前必须始终为真的条件。如果违反了前置条件，则无法保证函数调用能产生预期结果。函数调用可能成功，也可能失败，可能引起不希望的副作用，或表现出未定义行为。
*   **不变量：** 在函数或方法执行期间必须始终为真的条件。换句话说，它是一个在函数执行开始和结束时都为真的条件。在面向对象编程中，不变量的一种特殊形式是*类不变量*。如果此类不变量被违反，那么在方法调用后，该类的对象（实例）将处于不正确且不一致的状态。
*   **后置条件：** 在函数或方法执行完成后必须立即为真的条件。如果违反了后置条件，则说明函数或方法在执行过程中必定发生了错误。

异常安全背后的理念是，函数，或一个类及其方法，向它们的调用者提供某种关于不变量、后置条件以及可能抛出或不抛出的异常的承诺或保证。异常安全分为四个级别。在接下来的小节中，我将按安全性递增的顺序简要讨论它们。

##### 无异常安全

在这个最低级别的异常安全（字面意思就是无异常安全）下，绝对没有任何保证。任何发生的异常都可能带来灾难性后果。例如，被调用函数或方法的不变量和后置条件被违反，你的部分代码（例如一个对象）可能处于损坏状态。

我认为毫无疑问，你编写的代码**绝不应该提供这种不合格的异常安全级别！** 就当“无异常安全”这种东西不存在吧。仅此而已，无需多言。

##### 基本异常安全

*基本异常安全*保证是任何代码片段至少应提供的保证。它也是通过相对较少的实现工作就能达到的异常安全级别。此级别保证以下内容：

*   如果在函数或方法调用期间抛出异常，则确保不会发生资源泄漏！此保证包括内存资源和其他资源。这可以通过应用 RAII 模式（参见关于 RAII 和智能指针的章节）来实现。
*   如果在函数或方法调用期间抛出异常，则所有不变量都得以保持。
*   如果在函数或方法调用期间抛出异常，则之后不会发生数据或内存损坏，所有对象都处于健康且一致的状态。但是，**不**保证数据内容与调用函数或方法之前相同。

**提示**
严格规则是：设计你的代码，特别是你的类，使其至少保证基本异常安全。这应该始终是默认的异常安全级别！

重要的是要知道，C++ 标准库期望所有用户类型至少提供基本异常保证。

##### 强异常安全

*强异常安全*保证了基本异常安全级别所保证的一切，同时还确保在发生异常时，数据能完全恢复到调用函数或方法之前的状态。换句话说，使用此异常安全级别，我们获得了类似于数据库事务处理中的提交或回滚语义。

很容易理解，这个异常安全级别会导致更高的实现成本，并且在运行时可能代价高昂。这种额外工作的一个例子是所谓的*拷贝并交换*惯用法，必须使用它来确保拷贝赋值操作的强异常安全。

在没有充分理由的情况下，为你的整个代码配备强异常安全会违反 KISS 和 YAGNI 原则（参见第 3 章）。因此，关于此点的指导方针如下提示所示。

**提示**
只有在绝对必要，或者实现成本相对于你获得的收益来说很小的情况下（参见第 9 章讨论的拷贝并交换惯用法），才为你的代码提供强异常安全保证。

当然，如果对数据完整性和数据正确性有必须满足的特定质量要求，那么你必须提供通过强异常安全所保证的回滚机制。

##### 无抛出保证

这是最高级别的异常安全性，也称为*故障透明性*。简单来说，这一级别意味着作为函数或方法的调用者，你无需担心异常问题。函数或方法调用将成功执行。**永远如此！** 它绝不会抛出异常，因为所有内容都在内部得到了妥善处理。绝不会违反不变量和后置条件。

这是异常安全性中全方位无忧的保障，但有时极难甚至不可能实现，尤其是在 C++ 中。例如，如果你在函数内部使用了任何形式的动态内存分配，比如 `new` 运算符，无论是直接使用还是间接使用（例如通过 `std::make_shared<T>`），那么在遇到异常后，你绝对无法确保函数能成功处理完毕。

以下是绝对必须或至少明确建议提供无抛出保证的情况：

*   **类的析构函数必须保证在任何情况下都不抛出异常！** 原因在于，除其他情况外，当遇到异常后进行栈展开时，析构函数也会被调用。如果在栈展开期间又发生另一个异常，那将是致命的，因为程序会立即终止。
    因此，析构函数中任何涉及已分配资源并试图关闭它们的操作（例如打开的文件或堆上分配的内存）都不得抛出异常。
*   **移动操作**（移动构造函数和移动赋值运算符；参见前面关于移动语义的章节）**应保证不抛出异常。** 如果移动操作抛出异常，那么移动极有可能并未发生。因此，应不惜一切代价避免移动操作的实现通过可能抛出异常的资源分配技术来分配资源。此外，对于打算与 C++ 标准库容器一起使用的类型，提供无抛出保证非常重要。如果容器中元素类型的移动构造函数未提供无抛出保证（即移动构造函数未使用 `noexcept` 说明符声明），那么容器将优先使用复制操作而非移动操作。
*   **默认构造函数最好是不抛出异常的。** 基本上，在构造函数中抛出异常并不可取，但这是处理构造函数失败的最佳方式。“半构造对象”极有可能违反不变量。而处于损坏状态并违反其类不变量的对象既无用又危险。因此，当不可避免时，在默认构造函数中抛出异常也无可厚非。然而，尽量规避它是一种良好的设计策略。默认构造函数应该简单。如果默认构造函数可能抛出异常，那它可能做了太多复杂的事情。因此，在设计类时，应尽量避免在默认构造函数中出现异常。
*   **交换函数必须保证在任何情况下都不抛出异常！** 一个专业实现的 `swap()` 函数不应使用可能抛出异常的内存分配技术来分配任何资源（例如内存）。如果 `swap()` 可能抛出异常，那将是致命的，因为它可能导致不一致的状态。编写异常安全的 `operator=()` 的最佳方式是使用一个不抛出的 `swap()` 函数来实现（参见第 9 章中的“复制并交换”惯用法）。

##### `noexcept` 说明符和运算符 `[C++11]`

在 C++11 之前，`throw` 关键字可以出现在函数声明中。它用于以逗号分隔的列表形式列出函数可能直接或间接抛出的所有异常类型，这被称为*动态异常规范*。**自 C++11 起，`throw(exceptionType, exceptionType, ...)` 的用法已被弃用，并最终在 C++17 中从标准中移除！** 而 `throw()` 说明符（不带异常类型列表）虽然仍然可用，但自 C++11 起也被标记为弃用。**现在，它也已随 C++20 从标准中移除。** 其语义现在与 `noexcept(true)` 说明符相同。

函数签名中的 `noexcept` 说明符声明该函数不得抛出任何异常。`noexcept(true)` 同样有效，它只是 `noexcept` 的同义词。相反，声明为 `noexcept(false)` 的函数是可能抛出的，即它可能抛出异常。以下是一些示例：
```cpp
void nonThrowingFunction() noexcept;
void anotherNonThrowingFunction() noexcept(true);
void aPotentiallyThrowingFunction() noexcept(false); // 如果未指定任何内容，则为默认值。
```
使用 `noexcept` 有两个充分的理由：首先，函数或方法可能抛出（或不抛出）的异常是函数接口的一部分。这关乎语义，有助于阅读代码的开发者了解可能发生什么以及不会发生什么。`noexcept` 告诉开发者，他们可以在自己的非抛出函数中安全地使用此函数。因此，`noexcept` 的存在在某种程度上类似于 `const`。

其次，编译器可以利用它进行优化。`noexcept` 可能允许编译器在编译函数时，无需添加之前已移除的 `throw(...)` 所需的运行时开销；也就是说，无需生成当抛出未列出的异常时调用 `std::unexpected()` 所必需的目标代码。

对于模板实现者来说，还有一个 `noexcept` 运算符，它执行编译时检查，如果表达式被声明为不抛出任何异常，则返回 `true`：
```cpp
constexpr auto isNotThrowing = noexcept(nonThrowingFunction());
```

**注意**
`constexpr` 函数（参见“编译时计算”一节）在运行时求值时也可能抛出异常，因此你可能也需要为其中一些函数使用 `noexcept`。

#### 异常就是异常，字面意思！

在第 4 章的“不要传递或返回 0（NULL, nullptr）”一节中，我们讨论了不应从函数返回 `nullptr` 作为返回值。作为代码示例，我们有一个小型函数，它应该按名称查找客户，当然，如果找不到该客户，则不会返回任何结果。现在，有人可能会想到，我们可以为未找到的客户抛出一个异常，如下面的代码示例所示。
```cpp
#include "Customer.h"
#include <iostream>
#include <string>

class CustomerNotFoundException : public std::exception {
private:
    const char* what() const noexcept override {
        return "Customer not found!";
    }
};

// ...
Customer CustomerService::findCustomerByName(const std::string& name) const {
    // 按名称搜索客户的代码...
    // ...如果找不到客户：
    throw CustomerNotFoundException();
}
```
现在，让我们看看这个函数的调用点：
```cpp
Customer customer;
try {
    customer = findCustomerByName("不存在的名称");
} catch (const CustomerNotFoundException& ex) {
    // ...
}
// ...
```
乍一看，这似乎是一个可行的解决方案。如果必须避免从函数返回 `nullptr`，我们可以改为抛出一个 `CustomerNotFoundException`。在调用点，我们现在可以借助 `try-catch` 结构来区分正常情况和异常情况。

**实际上，这是一个非常糟糕的解决方案！** 仅仅因为客户名称不存在而找不到客户，这绝对不是异常情况。这些事情是正常会发生的。试想一下，一个处理客户业务并允许自由文本搜索的软件应用程序的用户搜索功能。

前面的例子是对异常的滥用。异常不是用来控制正常程序流程的。**异常应该只保留给真正异常的情况！**

“真正异常”是什么意思？嗯，这意味着你对此无能为力，并且你实际上无法处理该异常。例如，假设你遇到了一个 `std::bad_alloc` 异常，这意味着内存分配失败。程序现在应该如何继续？这个问题的根本原因是什么？底层硬件系统是否内存不足？嗯，那我们就有真正严重的问题了！有没有什么有意义的方法可以从这个严重异常中恢复并继续程序的执行？如果程序简单地继续运行，好像什么都没发生一样，我们还能承担责任吗？

这些问题不容易回答。也许这个问题的真正触发因素是一个悬空指针，在我们遇到 `std::bad_alloc` 异常之前的数百万条指令中，它被不专业地使用了。所有这些在异常发生时都很难重现。

**提示**
仅在非常特殊的情况下抛出异常。不要滥用异常来控制正常的程序流程。

你现在可能会想，使用 `nullptr` 和 `NULL` 作为返回值不好，异常也不可取，那我应该怎么做呢？在第 9 章关于设计模式的“特殊案例对象（空对象）”一节中，我介绍了一个可行的解决方案，以正确的方式处理这些情况。

#### 如果无法恢复，请迅速退出

如果你遇到了无法恢复的异常，通常最好的做法是记录异常（如果可能），或者生成一个崩溃转储文件以供后续分析，然后立即终止程序。快速终止可能是最佳反应的一个很好的例子是内存分配失败。如果系统内存不足，嗯，在你的程序上下文中，你应该怎么做？

这种针对某些关键异常和错误的严格处理策略背后的原则被称为“死程序不说谎”，并在《程序员修炼之道》[Hunt99] 一书中有所描述。

没有什么比在发生严重错误后继续运行，好像什么都没发生一样更糟糕的了，例如，产生数万条错误的预订记录，或者让电梯第一百次从地下室到顶层再返回。相反，在造成太多后续损害之前，赶紧退出。

### 定义用户特定的异常类型

尽管你可以在 C++ 中抛出任何你想要的东西，比如一个 `int` 或一个 `const char*`，但我不推荐这样做。异常是按类型捕获的；因此，为某些（通常是领域特定的）异常创建自定义异常类是一个非常好的主意。正如我在第 4 章中解释的那样，良好的命名对于代码的可读性和可维护性至关重要，异常类型也应该有好的名称。此外，适用于设计“正常”程序代码的原则，自然也适用于异常类型（我们将在第 6 章关于面向对象的内容中详细讨论这些原则）。

要提供你自己的异常类型，你可以简单地创建自己的类，并从 `std::exception`（在 `<stdexcept>` 头文件中定义）派生它：

```cpp
#include <stdexcept>
class MyCustomException : public std::exception {
public:
    const char* what() const noexcept override {
        return "在此提供关于哪里出错的详细信息！";
    }
};
```

通过重写从 `std::exception` 继承的虚成员函数 `what()`，我们可以向调用者提供一些关于哪里出错的信息。此外，从 `std::exception` 派生我们自己的异常类将使其能够被通用的 `catch` 子句捕获（顺便说一句，这应该只被视为捕获异常的最后手段），就像这样：

```cpp
#include <stdexcept>
// ...
try {
    doSomethingThatThrows();
} catch (const std::exception& ex) {
    std::cerr << ex.what() << std::endl;
}
```

基本上，异常类应该设计得简单，但如果你想提供更多关于异常原因的详细信息，你也可以编写更复杂的类，比如清单 5-29 中的那个。

```cpp
class DivisionByZeroException : public std::exception {
public:
    DivisionByZeroException() = delete;
    explicit DivisionByZeroException(const int dividend) {
        buildErrorMessage(dividend);
    }
    const char* what() const noexcept override {
        return errorMessage.c_str();
    }
private:
    void buildErrorMessage(const int dividend) {
        errorMessage = "一个被除数为 ";
        errorMessage += std::to_string(dividend);
        errorMessage += "，除数为 0 的除法是不允许的（除零错误）！";
    }
    std::string errorMessage;
};
```
清单 5-29
用于除零错误的自定义异常类

请注意，由于其实现，私有成员函数 `buildErrorMessage()` 只能保证强异常安全性，也就是说，由于使用了 `std::string::operator+=()`，它可能会抛出异常！因此，初始化构造函数无法提供不抛异常的保证。这就是为什么异常类通常应该设计得非常简单。

以下是 `DivisionByZeroException` 类的一个小例子：

```cpp
int divide(const int dividend, const int divisor) {
    if (divisor == 0) {
        throw DivisionByZeroException(dividend);
    }
    return dividend / divisor;
}

int main() {
    try {
        divide(10, 0);
    } catch (const DivisionByZeroException& ex) {
        std::cerr << ex.what() << std::endl;
        return 1;
    }
    return 0;
}
```

### 按值抛出，按常量引用捕获

有时我会看到异常对象借助 `new` 在堆上分配，并以指针形式抛出，如下例所示：

```cpp
try
{
    CFile f(_T("M_Cause_File.dat"), CFile::modeWrite);
    // 如果 "M_Cause_File.dat" 不存在，CFile 的构造函数会以这种方式抛出异常：
    // throw new CFileException()
}
catch(CFileException* e)
{
    if( e->m_cause == CFileException::fileNotFound)
        TRACE(_T("ERROR: File not found\n"));
    e->Delete();
}
```

也许你已经认出了这种 C++ 编码风格：以这种方式抛出和捕获异常在古老的 MFC（微软基础类库）中比比皆是。重要的是，别忘了在 `catch` 子句末尾调用 `Delete()` 成员函数；否则，你就得和内存泄漏“打招呼”了。

在 C++ 中，用 `new` 抛出异常并以指针形式捕获是可行的，但这是一种糟糕的设计。**不要这样做！** 如果你忘记删除异常对象，就会导致内存泄漏。应该按值抛出异常对象，并按常量引用捕获，正如前面所有示例所示。

### 注意 Catch 子句的正确顺序

如果你在 `try` 块之后提供了多个 `catch` 子句（例如，为了区分不同类型的异常），那么按正确顺序排列它们非常重要。`Catch` 子句会按照它们出现的顺序进行评估。这意味着，针对更具体异常类型的 `catch` 子句必须放在前面。在清单 5-30 的示例中，异常类 `DivisionByZeroException` 和 `CommunicationInterruptedException` 都派生自 `std::exception`。

```cpp
try {
    doSomethingThatCanThrowSeveralExceptions();
} catch (const DivisionByZeroException& ex) {
    // ...
} catch (const CommunicationInterruptedException& ex) {
    // ...
} catch (const std::exception& ex) {
    // 在此处理所有其他派生自 std::exception 的异常
} catch (...) {
    // 其余异常...
}
```
清单 5-30
必须优先处理更具体的异常

原因显而易见，我认为：假设针对通用 `std::exception` 的 `catch` 子句是第一个，会发生什么？下面更具体的子句将永远没有机会，因为它们被更通用的子句“隐藏”了。因此，开发人员必须确保将它们按正确顺序排列。

## 接口设计

> “由于修改接口会破坏客户端，一旦发布接口，就应将其视为不可变的。”
> —Erich Gamma，《设计模式中的设计原则》，2005 年

作为软件工匠，我们在日常工作中不断面对接口，要么是因为我们必须使用它们（例如，来自某个库），要么是因为我们必须设计它们（例如，在创建类或模块时）。软件设计中最具挑战性的任务之一可能就是设计 `好的` 接口和 API。但什么才是“好的接口”呢？

在之前的章节中，你已经学到了一些有助于设计良好接口的原则和实践：

*   `易于使用，即使没有文档。` 想想第 3 章的 KISS 原则。接口不应过于复杂。此外，良好且富有表现力的命名也很重要；如果接口难以命名，这通常是一个不好的迹象。好的名称也使接口更容易学习。经常使用该 API 的开发人员可以快速记住它。
*   `接口/API 的用户不应因意外行为而感到惊讶。` 避免意外的副作用！想想第 3 章讨论的最小惊奇原则。
*   `接口应尽可能小。` 不要提供超出必要的服务。无论如何，你都无法取悦所有人。你总是可以添加一些东西，但永远不能移除它！如果需要添加某些内容，应以不改变接口现有部分的方式进行。
*   `设计良好的接口/API 隐藏了实现。` 软件模块实现的更改不应通过其接口传播到外部。想想第 3 章的信息隐藏原则。尽可能将类及其成员设为私有，因为这有助于松散耦合。
*   `难以误用。` 使用适当的参数和返回类型，并避免过长的参数列表（参见第 4 章“参数和返回值”一节）。如果值具有语义，则应为其使用强类型参数，而不是原始数据类型（`int`、`double`……），如本章“类型丰富编程”一节所述。如果有更好的类型，不要使用字符串。
*   `别忘了异常也是接口的一部分。` 仅在表示真正的异常情况时才抛出异常，即不要强迫接口的用户将异常用于正常控制流。这方面已在上一节“正确的异常和错误处理”中详细讨论过。
*   `为你的 API 提供一套精心设计的单元测试。` 如第 2 章所述，一套好的测试不仅是开发人员质量意识的体现，也是向用户展示如何使用 API 的良好示例。

除了这些接口设计的通用良好实践之外，现代 C++ 还提供了更多指定接口的可能性，我将在本章的以下部分（也是最后部分）简要讨论：

*   属性（自 C++11 起）
*   概念（自 C++20 起新增）

### 属性

C++ 属性是在 C++11 中引入的，并在后续的语言标准中定期扩展。也许你了解 Java 编程语言中一个非常相似的概念，称为 `注解`。有些属性是 C++ 语言标准的一部分，其他的则是编译器特定的。

简单来说，属性是用双方括号括起来的表达式，用于向编译器提供指令，如下所示：

```cpp
[[attr]]
```

多个属性可以指定为逗号分隔的列表：

```cpp
[[attr1, attr2, attr3]]
```

特定类型的属性也可以带有参数：

```cpp
[[attr(argument)]]
```

通过属性，软件开发人员可以为编译器指定附加信息或指令，例如，强制执行约束（条件）、优化某些代码段或进行特定的代码生成。基本上，属性可以应用于几乎所有的 C++ 编程语言结构，例如类型、变量、函数/方法、名称、代码块等。然而，某些属性仅对非常特定的代码部分有意义。它们在设计接口时也非常有用。

在以下部分中，我将介绍一些 C++ 标准中定义的、可用于接口设计的属性。

#### noreturn（自 C++11 起）

属性 `[[noreturn]]` 可用于标记程序流程不会返回的函数。

```cpp
[[noreturn]] void function() {
    while (true) {
        // ... 执行某些操作 ...
    }
}
```

也许你会好奇这有什么用？如果你实现了一个本意不返回的函数（例如，用于处理事件的无尽循环），但由于编程错误它却返回了，你会收到一个编译器警告：

```
warning: 'noreturn' function does return
```

#### 弃用（自 C++14 起）

有时需要收回已发布接口的某些部分。如前所述，理想情况下不应发生这种情况，因为接口的用户已经依赖于此。但同时，现实中有时又不可避免。

一个好的做法不是立即删除已发布的接口部分，而是让用户为未来可能发生的情况做好准备。换句话说，建议给 API 用户一个宽限期。因此，你可以将此类实体标记为 `弃用`，这意味着允许使用它们，但出于某种原因不鼓励使用。

```cpp
class SomeType {
public:
    [[deprecated]] void doSomething() {
        // ...
    }
};
```

还可以通过字符串字面量指定弃用理由，以解释为何不鼓励使用：

```cpp
class SomeType {
public:
    [[deprecated("此函数将在未来版本中移除，"
                 "请改用 SomeType::doSomethingNew()！")]]
    void doSomething() {
        // ...
    }
    void doSomethingNew() {
        // ...
    }
};
```

#### nodiscard（自 C++17 起）

借助 `[[nodiscard]]` 属性接口，设计者可以指示函数的返回值不应被忽略。如果在调用处忽略了返回值，编译器会生成一条警告。自 C++20 起，你还可以通过字符串字面量指定理由，向用户解释为何不鼓励忽略返回值。参见清单 5-31。

```cpp
#include <memory>

class SomeType { };

using SomeTypePtr = std::shared_ptr<SomeType>;

class ObjectFactory {
public:
    [[nodiscard]] SomeTypePtr createInstance() const {
        return std::make_shared<SomeType>();
    }
};

int main() {
    ObjectFactory factory;
    auto instance = factory.createInstance(); // 正确！
    factory.createInstance(); // 编译器警告！
    return 0;
}
```
清单 5-31
`[[nodiscard]]` 属性提醒用户接受返回值

#### maybe_unused（自 C++17 起）

此属性可用于标记可能不会被使用的实体。因此，可以抑制当变量、函数或方法的参数、数据类型以及其他实体被声明但未使用时生成的编译器警告。

例如，根据编译器配置的警告级别，以下代码将产生类似 `"'param2': 未引用的形参"` 的警告：

```cpp
int function(const int param1, const int param2) {
    return param1 + param1;
}

int main() {
    function(10, 20);
    return 0;
}
```

使用 `[[maybe_unused]]` 属性，可以标记此参数，从而抑制编译器警告。

```cpp
int function(const int param1, [[maybe_unused]] const int param2) {
    return param1 + param1;
}
```

你可能会好奇如何使用此属性。你可能会问自己，谁会故意引入一个在函数内部未使用的函数参数？

考虑一下 C++ 模板的条件编译。清单 5-32 展示了一个简单的例子。

```cpp
#include <type_traits>

template <typename T, typename U>
void function(T param1, [[maybe_unused]] U param2) {
    if constexpr (std::is_floating_point_v<U>) {
        // ...使用 'param1' 和 'param2' 的代码...
    } else {
        // ...仅使用 'param1' 的代码...
    }
}

int main() {
    function(10, 20.0);
    function(10, 20);
    return 0;
}
```
清单 5-32
如果只需要 Param1，则不会产生警告

在 `main()` 函数中，我们看到了模板 `function()` 的两次实例化：第一次使用一个 `int` 和一个 `double`，第二次使用两个 `int`。在 `function()` 的实现中，我们可以看到 `constexpr if`，换句话说，即 `编译时 if`，这是 C++17 引入的新语言特性。此特性允许模板设计者根据常量表达式条件在编译时丢弃 `if` 语句的分支。在我们的例子中，它是一个类型特征（定义在 `<type_traits>` 头文件中），用于检查 `param2` 的类型 `U`，如果它是浮点类型则返回 `true`。因此，使用两个 `int` 实例化模板将导致 `param2` 未被使用。

### 概念：模板参数的要求

C++ 模板机制是一种用于泛型编程的图灵完备元语言，它在编译时计算类型和值。其他编程语言中没有可与之相比的东西，它们只能接近 C++ 模板的能力。

另一方面，使用模板进行数据类型无关（泛型）编程本身就复杂且要求很高。只需看看一个突出的例子——C++ 标准库的模板代码，你就会明白我的意思。你会遇到许多不符合本书中介绍的整洁代码准则的代码。相反，它看起来复杂而繁琐。

许多编写特定领域应用程序代码的开发人员通常是模板库的密集用户，但他们很少遇到需要编写模板类或模板函数的情况。但即使作为模板的用户，你也经常会遇到这样的情况：你用一个或多个具体数据类型实例化了模板的模板参数，然后面对一长串冗长且难以理解的错误消息。

仅举一个例子：在本章前面关于 `<algorithm>` 头文件的部分，我展示了一个小的代码示例（参见清单 5-25），其中填充了字符串的 `std::vector<T>` 被排序，然后打印到 `stdout`。在清单 5-33 中，我稍微修改了这个示例，使用 `std::list<T>` 代替 `std::vector<T>`。

```cpp
#include <iostream>
#include <algorithm>
#include <list>
#include <string>
#include <vector>  // 以前是：#include <vector>

void printCommaSeparated(std::string_view text) {
    std::cout << text << ", ";
}

int main() {
    std::list<std::string> names = { "Peter", "Harry", "Julia", "Marc", "Antonio", "Glenn" };
    std::sort(begin(names), end(names));
    std::for_each(begin(names), end(names), printCommaSeparated);
    return 0;
}
```

*清单 5-33* *对 `names` 使用 `std::list` 代替 `std::vector`*

如果你现在编译这个示例，编译器会向你展示一长串有时难以理解的错误消息。然后你会面临一个问题：到底哪里出错了？我只是交换了容器类型；难道 `std::list<T>` 不能被排序吗？

产生这一堆错误的原因是 `std::list<T>` 只提供双向迭代器；也就是说，一个可以用于双向访问元素序列的迭代器。然而，算法 `std::sort` 需要随机访问迭代器，即一个可以用于访问相对于其指向元素任意偏移位置元素的迭代器。

基本问题是，模板实例化首先只是将模板参数用具体类型进行一种生硬的文本替换。编译器只有在编译实例化后的模板时，才能确定该模板是否完全适合与此类型正确工作。此外，几乎不可能实现一个函数或类模板，使其适用于每一种可想象的具体数据类型。

随着新的 C++20 标准发布，模板设计者获得了一个期待已久的功能：概念！*概念*是应用于模板参数并在编译时评估的命名语义要求或约束集合。因此，它们成为模板接口的一部分。我们还得到了改进的错误消息，因为编译器可以检查具体模板参数是否满足概念中指定的要求。

C++ 概念可以完全由你自己指定（我在本章前面的一些代码示例中已经这样做过），但在 `<concepts>` 头文件中也有一个预定义的核心概念集合。这些概念可以组合起来构建更高级别的概念。此外，标准库的其他头文件（如 `<iterator>` 和 `<ranges>`）中也定义了一些概念。

#### 指定概念

假设我们要开发一个名为 `function()` 的函数模板，其唯一模板参数必须是可复制的。对应的 C++ 概念如下：

```cpp
#include <concepts>

template<typename T>
concept Copyable =
    std::copy_constructible<T> &&
    std::movable<T>  &&
    std::is_copy_assignable_v<T> &&
    std::is_move_assignable_v<T> &&
    std::is_trivially_destructible_v<T>;
```

**注意**

上述代码片段仅供演示。你无需自行定义像 `Copyable` 这样的概念，因为它已包含在 `<concepts>` 头文件中：`std::copyable<T>`。

模板参数 `T` 应可复制这一指定要求，对应 `<concepts>` 头文件中五个核心概念的逻辑“与”。我们的新概念也获得了一个语义良好的名称：`Copyable`。

另一种指定概念的方式是使用 `requires` 表达式：

```cpp
template<typename T>
concept Addable = requires (T x) { x + x; };
```

在此例中，我们指定了模板参数 `T` 的具体类型必须支持加法运算。

#### 应用概念

现在我们通过为函数的模板参数 `T` 指定要求来应用 `Copyable<T>` 概念，如清单 5-34 所示。

```cpp
class CopyableType { };

class NonCopyableType {
public:
    NonCopyableType() = default;
    NonCopyableType(const NonCopyableType&) = delete;
    NonCopyableType& operator=(const NonCopyableType&) = delete;
};

template<typename T>
void function(T& t) requires Copyable<T> {
    // ...
};

int main() {
    CopyableType a;
    function(a); // 正确！

    NonCopyableType b;
    function(b); // 编译器错误！

    return 0;
}
```

*清单 5-34* *使用 C++20 概念指定 `T` 必须满足的要求*

由于我删除了 `NonCopyableType` 类的复制构造函数和复制赋值运算符，我们得到了如下表达清晰的错误信息（节选；编译器：Clang 13.0.0）：

```
prog.cc:28:3: error: no matching function for call to 'function'
function(b); // 编译器错误！
^~~~~~~~
prog.cc:20:6: note: candidate template ignored: constraints not satisfied [with T = NonCopyableType]
void function(T& t) requires Copyable {
^
prog.cc:20:30: note: because 'NonCopyableType' does not satisfy 'Copyable'
void function(T& t) requires Copyable {
^
[...]
```

我用粗体标出了相关行：数据类型 `NonCopyableType` 不满足我们名为 `Copyable<T>` 的概念要求。在该错误输出的后续行中（此处有意省略，用省略号 [...] 代替），编译器会告诉我们概念中哪个部分要求未被满足。与以往那些晦涩难懂的错误信息相比，这无疑是一个重大改进。

顺便提一下，清单 5-34 中的函数可以写得更简洁优雅，无需使用 `requires` 子句：

```cpp
template<typename T> requires Copyable<T>
void function(T& t) {
    // ...
};
```

或者更佳，使用 C++20 的缩写函数模板语法：

```cpp
void function(Copyable auto& t) {
    // ...
};
```

模板、概念以及编译期元编程是现代 C++ 极其强大的特性，其主要目标群体显然是库开发者。它们值得更详细的介绍。遗憾的是，对这些语言构造的深入探讨已远远超出本书的范围。

脚注 1   2