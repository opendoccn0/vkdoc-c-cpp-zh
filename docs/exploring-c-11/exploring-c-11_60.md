# 61. 异常安全

摘要

第 45 节探索介绍了异常，此后你已在多个程序中使用过它们。动态内存在异常方面带来了新的挑战，为了在动态内存管理下安全且正确地处理异常，你必须更加小心谨慎。特别是，你需要留意内存泄漏及类似问题。

第 45 节探索介绍了异常，此后你已在多个程序中使用过它们。动态内存在异常方面带来了新的挑战，为了在动态内存管理下安全且正确地处理异常，你必须更加小心谨慎。特别是，你需要留意内存泄漏及类似问题。

## 内存泄漏

粗心地使用动态内存和异常可能导致内存泄漏——即程序分配了内存但未能释放。在现代桌面操作系统中，当应用程序终止时，操作系统会回收该应用程序使用的所有内存，因此人们很容易对内存泄漏掉以轻心。毕竟，没有泄漏能比程序调用活得更久。但随后，你那些烦人的用户会给你一个“惊喜”：他们让文字处理器（或其他程序）连续运行数天。他们不会注意到内存泄漏，直到突然无法编辑文档，而自动备份工具在程序突然终止前也无法分配足够的内存来保存用户的工作。

也许这是一个极端的例子，但内存泄漏是内存管理不善的症状。如果你在程序的一个部分内存管理不善，很可能在其他部分也存在内存管理问题。那些部分可能比单纯的内存泄漏更严重。

请考虑清单 61-1 中的愚蠢程序。

**清单 61-1. 用于演示内存泄漏的愚蠢程序**

`#include <iostream>`

`#include <sstream>`

`#include <string>`

`int* read(std::istream& in)`

`{`

  `int value{};`

  `if (in >> value)`

    `return new int{value};`

  `else`

    `return nullptr;`

`}`

`int divide(int x, int y)`

`{`

  `return x / y;`

`}`

`int main()`

`{`

  `std::cout << "Enter pairs of numbers, and I will divide them.\n";`

  `std::string line{};`

  `while(std::getline(std::cin, line))`

  `{`

    `std::istringstream input{line};`

    `if (int* x{read(input)})`

      `if (int* y{read(input)})`

        `std::cout << divide(*x, *y) << '\n';`

  `}`

`}`

这个程序引入了一个新的 C++ 特性。`main()` 中的 `if` 语句在其条件内部定义了变量。这个特性的规则限制较多，因此不常用。你只能定义一个声明符，并且必须对其进行初始化。然后该值会被转换为 `bool`，在这里意味着与空指针进行比较。换句话说，如果指针非空，则此条件为真。该变量的作用域仅限于条件语句的主体（包括 `if` 语句的 `else` 部分）。

既然你能理解它了，那么这个程序有什么问题呢？

*   _____________________________________________________________
*   _____________________________________________________________
*   _____________________________________________________________

该程序存在内存泄漏。如果一行文本只包含一个数字，它会泄漏内存。如果一行文本包含两个数字，它也会泄漏内存。简而言之，这个程序就像白蚁的划艇一样四处漏水。添加 `delete` 表达式应该能解决问题，对吧？动手试试。你的程序现在可能看起来像清单 61-2。

**清单 61-2. 在愚蠢程序中添加 `delete` 表达式**

`#include <iostream>`

`#include <sstream>`

`#include <string>`

`int* read(std::istream& in)`

`{`

  `int value{};`

  `if (in >> value)`

    `return new int{value};`

  `else`

    `return nullptr;`

`}`

`int divide(int x, int y)`

`{`

  `return x / y;`

`}`

`int main()`

`{`

  `std::cout << "Enter pairs of numbers, and I will divide them.\n";`

  `std::string line{};`

  `while(std::getline(std::cin, line))`

  `{`

    `std::istringstream input{line};`

    `if (int* x{read(input)})`

    `{`

      `if (int* y{read(input)})`

      `{`

        `std::cout << divide(*x, *y) << '\n';`

        `delete y;`

      `}`

      `delete x;`

    `}`

  `}`

`}`

嗯，情况好了一点，但也只是一点点。让我们通过添加一些异常来让问题变得更有趣。

## 异常与动态内存

异常可能是导致内存错误的一个重要因素。你可能会编写一个函数，小心翼翼地让每个 `new` 都对应一个 `delete`，但函数中间抛出的异常会导致这个精心编写的函数失效，程序也会完全忘记那些动态分配的内存。

每当你使用 `new` 表达式时，都必须意识到程序中可能抛出异常的地方。你必须有一个管理异常的计划，以确保不会丢失动态分配的内存，并且指针始终持有有效地址。许多地方都可能抛出异常，包括 `new` 表达式、任何 I/O 语句（如果设置了相应的异常掩码位，如第 45 节探索所述），以及许多其他库调用。

要了解异常如何导致问题的示例，请阅读清单 61-3 中的程序。

**清单 61-3. 演示异常与动态内存的问题**

`#include <iostream>`

`#include <sstream>`

`#include <stdexcept>`

`#include <string>`

`int* read(std::istream& in)`

`{`

  `int value{};`

  `if (in >> value)`

    `return new int{value};`

  `else`

    `return nullptr;`

`}`

`int divide(int x, int y)`

`{`

  `if (y == 0)`

    `throw std::runtime_error{"integer divide by zero"};`

  `else if (x < y)`

    `throw std::underflow_error{"result is less than 1"};`

  `else`

    `return x / y;`

`}`

`int main()`

`{`

  `std::cout << "Enter pairs of numbers, and I will divide them.\n";`

  `std::string line{};`

  `while(std::getline(std::cin, line))`

    `try`

    `{`

      `std::istringstream input{line};`

      `if (int* x{read(input)})`

      `{`

        `if (int* y{read(input)})`

        `{`

          `std::cout << divide(*x, *y) << '\n';`

          `delete y;`

        `}`

        `delete x;`

      `}`

    `} catch (std::exception const& ex) {`

      `std::cout << ex.what() << '\n';`

    `}`

`}`

现在这个程序有什么问题？

*   _____________________________________________________________
*   _____________________________________________________________
*   _____________________________________________________________

当 `divide` 函数抛出异常时，该程序会泄漏内存。在这个例子中，问题很容易发现，但在更复杂的程序中，可能更难识别。查看输入循环，似乎每个分配都正确地与一个 `delete` 表达式配对。但在更复杂的程序中，异常的来源和 `try-catch` 语句可能相距甚远，并且与输入循环无关。

理想情况下，你应该能够在不需要了解异常的情况下管理内存。幸运的是，你确实可以——至少在某种程度上可以。



## 自动删除指针

跟踪已分配的内存可能很棘手，因此你应该接受 C++ 能提供的任何帮助。一个非常有用的类模板是 `std::unique_ptr<>`（定义在 `<memory>` 头文件中）。这个模板包装了一个指针，这样当 `unique_ptr` 对象离开作用域时，它会自动删除它所包装的指针。该模板还保证恰好只有一个 `unique_ptr` 对象拥有某个特定的指针。因此，当你将一个 `unique_ptr` 赋值给另一个时，你确切地知道哪个 `unique_ptr`（赋值的目标）拥有该指针并负责释放它。你可以赋值 `unique_ptr` 对象，将它们传递给函数，并从函数中返回它们。在所有情况下，所有权都会从一个 `unique_ptr` 对象转移到另一个。就像孩子们玩“烫手山芋”游戏一样，最后拿着指针或山芋的人就是输家，必须删除该指针。

当程序抛出异常时，`unique_ptr` 模板尤其有用。当 C++ 处理异常时，它会展开栈并沿途销毁局部变量。这意味着它会销毁那些被展开的栈帧中的局部 `unique_ptr` 对象，这些对象会删除它们所拥有的指针。如果没有 `unique_ptr`，你可能会遇到内存泄漏。

因此，一种常见的惯用法是将 `unique_ptr<>` 用于指针类型的局部变量和指针类型的数据成员。同样可行但不太常见的是，将 `unique_ptr` 用于函数参数和返回类型。通常返回一个 `unique_ptr`，但函数参数必须声明为右值引用，并且调用者必须将指针移动给函数，如清单 61-4 所示。

**清单 61-4. 使用 `unique_ptr` 类模板**

`#include <iostream>`

`#include <memory>`

`class see_me`

`{`

`public:`

`see_me(int x) : x_{x} { std::cout <<  "see_me(" << x_ << ")\n"; }`

`∼see_me()             { std::cout << "∼see_me(" << x_ << ")\n"; }`

`int value() const     { return x_; }`

`private:`

`int x_;`

`};`

`std::unique_ptr<see_me> nothing(std::unique_ptr<see_me>&& arg)`

`{`

`return std::move(arg);`

`}`

`template<class T>`

`std::unique_ptr<T> make(int x)`

`{`

`return std::unique_ptr<T>{new T{x}};`

`}`

`int main()`

`{`

`std::cout << "program begin . . . \n";`

`std::unique_ptr<see_me> sm{make<see_me>(42)};`

`std::unique_ptr<see_me> other;`

`other = nothing(std::move(sm));`

`if (sm.get() == nullptr)`

`std::cout << "sm is null, having lost ownership of its pointer\n";`

`if (other.get() != nullptr)`

`std::cout << "other now has ownership of the int, " <<`

`other->value() << '\n';`

`std::cout << "program ends . . . \n";`

`}`

如你所见，`get()` 成员函数返回原始的指针值，你可以用它来测试指针，或者将其传递给那些不期望获得指针所有权的函数。你可以赋值一个新的 `unique_ptr` 值，这会导致赋值的目标删除其旧值并接管新指针的所有权。使用 `*` 解引用 `unique_ptr` 指针，或者使用 `->` 访问成员，就像使用普通指针一样。

使用 `std::unique_ptr` 修复清单 61-3 中的程序。将你的修复与我的修复进行比较，我的修复在清单 61-5 中给出。

**清单 61-5. 修复内存泄漏**

`#include <iostream>`

`#include <memory>`

`#include <sstream>`

`#include <stdexcept>`

`#include <string>`

`std::unique_ptr<int> read(std::istream` `&` `in)`

`{`

`int value;`

`if (in >> value)`

`return std::unique_ptr<int>{new int{value}};`

`else`

`return std::unique_ptr<int>{};`

`}`

`int divide(int x, int y)`

`{`

`if (y == 0)`

`throw std::runtime_error("integer divide by zero");`

`else if (x < y)`

`throw std::underflow_error("result is less than 1");`

`else`

`return x / y;`

`}`

`int main()`

`{`

`std::cout << "Enter pairs of numbers, and I will divide them.\n";`

`std::string line{};`

`while(std::getline(std::cin, line))`

`try`

`{`

`std::istringstream input{line};`

`if (std::unique_ptr<int> x{read(input)})`

`{`

`if (std::unique_ptr<int> y{read(input)})`

`std::cout << divide(*x, *y) << '\n';`

`}`

`} catch (std::exception const& ex) {`

`std::cout << ex.what() << '\n';`

`}`

`}`

改动很小，但它们极大地提高了此程序的安全性。无论 `divide` 函数或其他地方发生什么，此程序都不会泄漏任何内存。你将在探索 63 中了解更多关于 `unique_ptr` 的内容。



## 异常与构造函数

即使不使用 `unique_ptr`，C++ 在构造对象时也能保证一级异常安全性：如果构造函数抛出异常，编译器会自动清理未完全构造对象的基类部分。如果某些数据成员已成功初始化，它们会按创建的逆序被销毁，而未初始化的数据成员则保持不变。`new` 表达式永远不会完成，因此它永远不会返回指向不完整对象的指针。但原始指针数据成员没有析构函数。编译器不会自动释放内存，因此为指针类型数据成员分配的任何内存都将被遗留。清单 61-6 演示了构造函数与异常如何交互。

**清单 61-6. 演示抛出异常的构造函数**

`#include <iostream>`

`class see_me`

`{`

`public:`

`see_me(int x) : x_{x} { std::cout <<  "see_me(" << x_ << ")\n"; }`

`∼see_me()             { std::cout << "∼see_me(" << x_ << ")\n"; }`

`private:`

`int x_;`

`};`

`class bomb : public see_me`

`{`

`public:`

`bomb() : see_me{1}, a_{new see_me{2}} { throw 0; }`

`∼bomb() {`

`delete a_;`

`}`

`private:`

`see_me *a_;`

`};`

`int main()`

`{`

`bomb *b{nullptr};`

`try {`

`b = new bomb;`

`} catch(int) {`

`if (b == nullptr)`

`std::cout << "b is null\n";`

`}`

`}`

预测该程序的输出：

*   _____________________________________________________________
*   _____________________________________________________________
*   _____________________________________________________________
*   _____________________________________________________________
*   _____________________________________________________________

运行该程序。实际输出是什么？

*   _____________________________________________________________
*   _____________________________________________________________
*   _____________________________________________________________
*   _____________________________________________________________
*   _____________________________________________________________

解释你的观察结果。

*   _____________________________________________________________
*   _____________________________________________________________
*   _____________________________________________________________
*   _____________________________________________________________
*   _____________________________________________________________

`bomb` 类在其构造函数中抛出了一个异常。它继承自 `see_me`，并有一个额外的成员，类型为指向 `see_me` 的指针。`see_me` 类让你能够看到构造函数和析构函数，因此你可以看到数据成员 `see_me(2)` 被构造了，但从未被销毁，这表明存在内存泄漏。`bomb` 析构函数从未运行，因为 `bomb` 构造函数从未完成。因此，`a_` 从未被清理。另一方面，`see_me(1)` 被清理了，因为如果派生类构造函数抛出异常，基类会被自动清理。

`main()` 函数捕获了异常，并识别出变量 `b` 从未被赋值。因此，`main()` 函数无需清理任何东西。

如果在 `bomb` 类中使用 `unique_ptr` 会发生什么？尝试一下，看看结果。会发生什么？

*   _____________________________________________________________
*   _____________________________________________________________
*   _____________________________________________________________

清单 61-7 展示了新的程序。

**清单 61-7. 在 `bomb` 中使用 `unique_ptr`**

`#include <iostream>`

`#include <memory>`

`class see_me`

`{`

`public:`

`see_me(int x) : x_{x} { std::cout <<  "see_me(" << x_ << ")\n"; }`

`∼see_me()             { std::cout << "∼see_me(" << x_ << ")\n"; }`

`private:`

`int x_;`

`};`

`class bomb : public see_me`

`{`

`public:`

`bomb() : see_me{1}, a_{new see_me{2}} { throw 0; }`

`∼bomb() {}`

`private:`

`std::unique_ptr<see_me> a_;`

`};`

`int main()`

`{`

`bomb *b{nullptr};`

`try {`

`b = new bomb;`

`} catch(int) {`

`if (b == nullptr)`

`std::cout << "b is null\n";`

`}`

`}`

注意，现在所有 `see_me` 对象都被正确销毁了。即使构造函数在抛出异常前未能完成，任何已构造的数据成员都会被销毁。因此，`unique_ptr` 对象被清理了。瞧！任务完成！

或者，真的完成了吗？即使使用 `unique_ptr`，你仍然必须谨慎。考虑清单 61-8 中的程序。

**清单 61-8. 使用 `unique_ptr` 的神秘程序**

`#include <iostream>`

`#include <memory>`

`class mystery`

`{`

`public:`

`mystery() {}`

`mystery(mystery const&) { throw "oops"; }`

`};`

`class demo`

`{`

`public:`

`demo(int* x, mystery m, int* y) : x_{x}, m_{m}, y_{y} {}`

`demo(demo const&) = delete;`

`demo& operator=(demo const&) = delete;`

`int x() const { return *x_; }`

`int y() const { return *y_; }`

`private:`

`std::unique_ptr<int> x_;`

`mystery            m_;`

`std::unique_ptr<int> y_;`

`};`

`int main()`

`{`

`demo d{new int{42}, mystery{}, new int{24}};`

`std::cout << d.x() << d.y() << '\n';`

`}`

这个程序有什么问题？

*   _____________________________________________________________
*   _____________________________________________________________
*   _____________________________________________________________

为了帮助你理解该程序的功能，使用 `see_me` 对象代替 `int`。这能帮助你理解吗？

`demo` 类使用 `unique_ptr` 来确保其指针的适当生命周期管理。它删除了拷贝构造函数和拷贝赋值运算符，以避免它们可能引起的任何问题。

问题在于 `demo` 构造函数的基本设计。通过接受两个指针参数，它开启了在安全地将这些指针放入其 `unique_ptr` 包装器之前丢失这些指针的可能性。`mystery` 类强制抛出一个异常，但在实际程序中，意外的异常可能来自各种不太明确的来源。

最简单的解决方案是通过修改 `demo` 构造函数来强制调用者使用 `unique_ptr`，如下所示：

`demo(std::unique_ptr<int>&& x, mystery m, std::unique_ptr<int>&& y)`

`: x_{std::move(x)}, m_{m}, y_{std::move(y)}`

`{}`

`unique_ptr` 类本可以简化探索 59 中处理指针的许多混乱之处，但如果你先学习了 `unique_ptr`，你就无法充分体会它为你所做的一切。它还有更多神奇之处可以帮助你，探索 63 将更深入地研究 `unique_ptr` 及其一些伙伴。但首先，让我们绕个道，发现老式 C 风格数组与指针之间的紧密联系。

