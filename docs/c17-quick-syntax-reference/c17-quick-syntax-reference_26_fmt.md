# 27. 智能指针

C++11 中新增了几个用于管理动态分配内存的智能指针类。通过使用这些容器类，而不是原始指针，就不再需要手动删除使用 `new` 关键字创建的对象。这有助于防止内存泄漏，从而简化编码。

## 独占指针

我们来看的第一个智能指针是独占指针（`std::unique_ptr`），它简单地充当原始指针的容器。它取代了另一个已弃用的名为 `auto_ptr` 的智能指针，后者已在 C++17 中被移除。考虑以下关于如何使用独占指针的示例。

```cpp
#include <memory> // 包含智能指针
#include <iostream>
using namespace std;
struct Foo
{
int val;
Foo() { cout << "1"; }
~Foo() { cout << "3"; }
};
int main()
{
unique_ptr<Foo> p(new Foo()); // "1"
p->val = 2;
cout << p->val; // "2"
} // "3"
```

这段代码的输出是 `"123"`，因为指针被创建、使用，然后在超出作用域时自动销毁。请注意，智能指针不是通过赋值创建的，而是通过将原始指针传递给其构造函数来创建的。然而，一旦创建，智能指针的使用方式与常规指针相同，在此例中，使用箭头运算符（`->`）在一次操作中解引用指针并访问对象的成员。

顾名思义，独占指针对其指向的对象拥有独占所有权，因此不能被复制。但是，它可以使用 `std::move` 函数将所有权转移到另一个独占指针。完成此类转移后，原始指针将被设置为 `nullptr`。

```cpp
unique_ptr<Foo> u1(new Foo());
unique_ptr<Foo> u2 = u1; // 编译时错误
unique_ptr<Foo> u3 = move(u1); // 转移所有权
```

## 共享指针

在需要对动态分配的对象进行共享所有权的情况下，可以使用共享指针（`std::shared_ptr`）。与独占指针不同，共享指针可以被复制。指向对象的内存不会被释放，直到拥有该对象的最后一个共享指针被销毁，无论是通过超出作用域还是手动将指针重置为 `nullptr`。

```cpp
shared_ptr<Foo> s1(new Foo());
shared_ptr<Foo> s2 = s1; // 扩展所有权
s1 = nullptr; // 重置指针
s2 = nullptr; // 重置最后一个指针并删除内存
```

从 C++14 开始，在大多数情况下不鼓励使用 `new` 关键字。相反，在分配动态内存时，推荐使用 `std::make_unique` 和 `std::make_shared` 函数。

```cpp
unique_ptr<Foo> u = make_unique<Foo>();
shared_ptr<Foo> s = make_shared<Foo>();
```

## 弱共享指针

弱共享指针（`std::weak_ptr`）可以从共享指针创建。与共享指针不同，弱共享指针是非拥有型的，这意味着当所有共享指针超出作用域时，对象将被清理，而不管是否存在任何弱共享指针。为了访问被引用的对象，必须首先使用 `lock` 方法将弱共享指针转换为共享指针。以下是一个示例来说明。

```cpp
#include <iostream>
#include <memory>
using namespace std;
void observe(weak_ptr<int> weak)
{
shared_ptr<int> s = weak.lock();
if (s != nullptr) {
cout << "指针值为 " << *s << endl;
} else {
cout << "指针已失效" << endl;
}
}
int main()
{
shared_ptr<int> s = make_shared<int>(5);
weak_ptr<int> w = s; // 复制指针但不拥有所有权
observe(w); // "指针值为 5"
s = nullptr; // 删除管理的对象
observe(w); // "指针已失效"
}
```