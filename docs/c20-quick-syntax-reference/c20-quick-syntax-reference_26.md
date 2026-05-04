# 27. 智能指针

C++11 中添加了几个智能指针类，用于管理动态分配的内存和资源。通过使用这些容器类（而不是原始指针），不再需要手动删除使用 `new` 关键字创建的对象。这有助于防止内存泄漏，从而简化编码。



## 独占指针

我们首先来看独占指针（`std::unique_ptr`），它本质上是一个原始指针的容器。它取代了另一个已被弃用的智能指针 `auto_ptr`（该指针已在 C++17 中被移除）。请参考以下关于如何使用独占指针的示例。

```
#include  // 包含智能指针头文件
#include 
using namespace std;
struct Foo
{
int val;
Foo() { cout  p(new Foo()); // "1"
p->val = 2;
cout val; // "2"
} // "3"
```

这段代码的输出是 `"123"`，因为指针被创建、使用，然后在离开作用域时自动销毁。请注意，智能指针并非通过赋值创建，而是通过将原始指针传递给其构造函数来创建。然而，一旦创建，智能指针的使用方式与常规指针无异，本例中通过箭头运算符（`->`）解引用指针并一次性访问对象的成员。

顾名思义，独占指针对其所指向的对象拥有独占所有权，因此不能被复制。但是，它可以使用 `std::move` 函数将所有权转移给另一个独占指针。完成此类转移后，原始指针将自动被设置为 `nullptr`。

```
unique_ptr u1(new Foo());
unique_ptr u2 = u1; // 编译时错误
unique_ptr u3 = move(u1); // 转移所有权
```

## 共享指针

当需要共享动态分配对象的所有权时，可以使用共享指针（`std::shared_ptr`）。与独占指针不同，共享指针可以被复制。对象的内存不会被释放，直到拥有该对象的最后一个共享指针被销毁（无论是通过离开作用域还是手动将指针重置为 `nullptr`）。

```
shared_ptr s1(new Foo());
shared_ptr s2 = s1; // 扩展所有权
s1 = nullptr; // 重置指针
s2 = nullptr; // 重置最后一个指针并删除内存
```

从 C++14 开始，在大多数情况下不鼓励使用 `new` 关键字。相反，在分配动态内存时，推荐使用 `std::make_unique` 和 `std::make_shared` 函数。

```
unique_ptr u = make_unique();
shared_ptr s = make_shared(10);
```

这两种辅助方法都执行值初始化。从 C++20 开始，也提供了用于执行默认初始化的方法。这在不需要初始值的情况下避免了不必要的初始化。这里使用了类型推导，以避免重复输入类型。

```
auto u2 = make_unique_for_overwrite();
auto s2 = make_shared_for_overwrite(10);
```

## 弱共享指针

弱共享指针（`std::weak_ptr`）可以从共享指针创建。与共享指针不同，弱共享指针是非拥有型的，这意味着当所有共享指针离开作用域时，对象将被清理，而不管是否存在任何弱共享指针。为了访问被引用的对象，必须首先使用 `lock` 方法将弱共享指针转换为共享指针。以下示例说明了这一点。

```
#include 
#include 
using namespace std;
void observe(weak_ptr weak)
{
shared_ptr s = weak.lock();
if (s != nullptr) {
cout  s = make_shared(5);
weak_ptr w = s; // 复制指针但不拥有所有权
observe(w); // "Pointer is 5"
s = nullptr; // 删除被管理的对象
observe(w); // "Pointer has expired"
}
```

