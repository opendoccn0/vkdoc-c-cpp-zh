# 2. 通用工具

## 移动、转发、交换 **<utility>**

本节将解释 `move()`、`move_if_noexcept()`、`forward()`、`swap()` 和 `exchange()`。在此过程中，我们还将介绍*移动语义*和*完美转发*的概念。

### 移动

如果一个对象的前一个使用者之后不再需要它，则该对象可以被*移动*到别处（而不是复制）。将一个对象的资源移动到另一个对象，通常比（深度）复制它们实现起来高效得多。例如，对于一个 `string` 对象，移动通常简单到只需复制一个 `char*` 指针和一个长度（常数时间）；无需复制整个 `char` 数组（线性时间）。

除非另有说明，被移动的源对象将处于未定义但有效的状态，除非重新初始化，否则不应再使用。例如，移动 `std::string`（参见第 6 章）的一个有效实现，可以将源的 `char*` 指针设置为 `nullptr`，以防止数组被删除两次，但标准并未要求这样做。同样，移动后 `length()` 将返回什么也是未指定的。不过，某些操作（如赋值）仍然是允许的，如下例所示：

![../images/417649_2_En_2_Chapter/417649_2_En_2_Figa_HTML.png](img/417649_2_En_2_Figa_HTML.png)

### 提示

用标准库的话说，除非另有说明，只有*没有前提条件*的操作才能保证在移动其内容后对对象有效。原因是*其类的不变量*可能不再成立。如果你确实想重用这样的对象，请查找名为 `clear()` 或 `reset()` 的成员：这些成员通常没有前提条件，可用于将对象恢复到定义良好的初始状态，在该状态下所有类不变量都保证成立。这些考虑适用于几乎所有标准库类型。最显著的例外是我们将在本章后面介绍的智能指针：智能指针在移动后总是重置为 `nullptr` 状态。

尽管名为 `std::move()`，但该函数实际上并不移动任何东西：相反，它只是通过静态转换为*右值引用* `T&&`，来标记给定的 `T`、`T&` 或 `T&&` 值*可能*被移动。由于类型转换，其他函数可能会通过重载解析被选中，并且/或者值参数对象可能会使用其*移动构造函数*（形式为 `T(T&& t)`）（如果可用）而不是拷贝构造函数进行初始化。这种初始化发生在被调用方，而不是调用方。*右值参数* `T&&` 强制调用方始终进行移动。

类似地，一个对象也可以使用*移动赋值运算符*（形式为 `operator=(T&&)`）移动到另一个对象：

![../images/417649_2_En_2_Chapter/417649_2_En_2_Figb_HTML.png](img/417649_2_En_2_Figb_HTML.png)

如果没有显式或隐式定义移动成员，则 `T&&` 的重载解析将回退到 `T&` 或 `T`，在后一种情况下仍会创建副本。生成隐式移动成员的条件包括：不能有任何用户定义的拷贝、移动或析构函数成员，也不能有任何无法移动的非静态成员变量或基类。

`move_if_noexcept()` 函数与 `move()` 类似，不同之处在于它仅在 `T` 的移动构造函数已知不会从其异常规范（`noexcept` 或已弃用的 `throw()`）中抛出异常时才转换为 `T&&`；否则，它转换为 `const  T&`。

标准定义的所有类在适当时都包含移动成员。例如，第 3 章的许多容器可以在常数时间内移动（`std::array` 除外，尽管它会在可能的情况下移动单个元素以避免深度复制）。

### 提示

如果你定义了移动构造函数或移动赋值运算符，请始终*使用* `noexcept` *说明符*。第 3 章的容器类广泛使用移动来加速操作，例如添加新元素或重新定位元素数组时（例如，对于顺序容器）。类似地，如果存在高效的移动成员（和/或非成员 `swap()` 操作：参见后文），第 4 章的许多算法也将受益。然而，特别是在移动元素数组时，这些优化通常仅在值的移动成员已知不会抛出异常时才生效。



### 转发

`std::forward()` 辅助函数旨在用于模板函数中，以便在保留移动语义的同时，高效地将参数传递给其他函数。如果传递给 `forward<T>()` 的参数是左值引用 `T&`，则此引用原样返回。否则，参数会被转换为右值引用 `T&&`。以下示例将阐明其预期用途：

![../images/417649_2_En_2_Chapter/417649_2_En_2_Figc_HTML.png](img/417649_2_En_2_Figc_HTML.png)

`good_fwd()` 所使用的惯用法被称为*完美转发*。它能最优地保留右值引用（例如来自 `std::move()` 的对象或临时对象的引用）。该惯用法的第一个要素是所谓的*转发引用*或*通用引用*：一个 `T&&` 类型的参数，其中 `T` 是模板类型参数。没有它，模板实参推导会移除所有引用：对于 `ugly_fwd()`，`A&` 和 `A&&` 都会变成 `A`。使用转发引用时，`A&` 和 `A&&` 会被分别推导出来：也就是说，尽管转发引用看起来像 `T&&`，但如果传入 `A&`，推导出的类型是 `A&` 而非 `A&&`。然而，仅使用转发引用是不够的，如 `bad_fwd()` 所示。当直接使用*具名*变量 `t` 时，它会绑定到一个左值函数参数（所有具名变量都会如此），即使其类型被推导为 `A&&`。这时就需要 `std::forward<T>()` 出场了。与 `std::move()` 类似，它会转换为 `T&&`，但仅当给定一个具有右值类型的值（包括类型为 `A&&` 的具名变量）时才会进行转换。

所有这些都非常微妙，并且更多地涉及 C++ 语言本身（特别是类型推导），而非标准库。这里的主要结论是，要正确地将函数模板的参数转发给另一个函数，你应该考虑使用完美转发——即结合使用转发引用和 `std::forward()`。

### 交换与替换

`std::swap()` 模板函数交换两个对象，其实现类似于：

```
template void swap(T& one, T& other)
{ T temp(std::move(one)); one = std::move(other); other = std::move(temp); }
```

此外，还定义了一个类似的 `swap()` 函数模板，用于逐段交换等长 `T[N]` 数组的所有元素。

虽然如果存在合适的移动成员，这已经相当高效，但为了获得真正最优的性能，应该考虑特化这些模板函数，例如，消除移动到临时变量的需要。例如，第 4 章的许多算法都会调用这个非成员 `swap()` 函数。对于标准类型，已在适当位置定义了 `swap()` 的特化版本。

一个与 `swap()` 类似的函数是 `std::exchange()`，它为某个对象赋予新值，同时返回其旧值。一个有效的实现如下：

```
template T exchange(T& x, U&& new_val)
{ T old_val(std::move(x)); x = std::forward(new_val); return old_val; }
```

### 提示

尽管 `swap()` 和 `exchange()` 可以在 `std` 命名空间中进行特化，但大多数人建议在与模板参数类型相同的命名空间中对它们进行特化。这样做的好处是，所谓的*实参依赖查找（ADL）* 可以生效。换句话说，`swap(x,y)` 无需 `using` 指令或声明，也无需指定 `swap()` 的命名空间即可工作。ADL 规则基本上规定，非成员函数应首先在其参数的命名空间中查找。通用代码随后应使用以下惯用法，以便在需要时回退到 `std::swap()`：`using std::swap; swap(x,y);`。简单地写 `std::swap(x,y)` 不会使用 `std` 命名空间之外的用户自定义 `swap()` 函数，而单独写 `swap(x,y)` 则无法工作，*除非*存在这样一个用户自定义函数。

### 提示

`std::exchange()` 经常派上用场的一个用例是实现移动成员时。例如：

![../images/417649_2_En_2_Chapter/417649_2_En_2_Figd_HTML.png](img/417649_2_En_2_Figd_HTML.png)

## 配对与元组

### 配对 **<utility>**

`std::pair<T1,T2>` 模板 `struct` 是一个可复制、可移动、可交换、（按字典序）可比较的 `struct`，它将一对 `T1` 和 `T2` 值存储在其公有的 `first` 和 `second` 成员变量中。默认构造的配对会将其值零初始化，但也可以提供初始值：

```
std::pair p(42u, Person("Douglas", "Adams"));
```

使用 C++17 的类模板实参推导，模板类型参数可以自动推导。上述 `p` 的定义可以简化为：

```
std::pair p(42u, Person("Douglas", "Adams"));
```

如果你的编译器尚不支持类模板实参推导，那么你可以使用标准库提供的辅助函数来推导类型，如下所示：

```
auto p = std::make_pair(42u, Person("Douglas", "Adams"));
```

相反，将 `pair` 分解回其元素可以使用 C++17 的结构化绑定来完成。例如：

```
auto [number, person] = p;
```

如果你的编译器尚不支持结构化绑定，你可以使用 `std::tie()` 替代，如元组部分所述。

### 提示

并非所有类型都能高效移动，在构造配对时可能不得不进行复制。对于较大的对象（例如，包含固定大小数组的对象），这可能会成为性能问题。其他类型甚至可能根本不可复制。对于这种情况，`std::pair` 有一个特殊的“分段”构造函数，用于对其两个成员进行就地构造。调用时需要传入一个特殊常量，后跟两个元组（见下一节），这两个元组包含要转发给两个成员构造函数的参数。

例如（使用 `forward_as_tuple()` 是为了避免将字符串复制到临时元组）：

`std::pair<unsigned, Person> p(std::piecewise_construct,`

`std::make_tuple(42u), std::forward_as_tuple("Douglas", "Adams"));`

分段构造也可以与第 3 章中容器的 `emplace()` 函数一起使用（这些函数以类似方式定义以避免不必要的复制），特别是与 `std::map` 和 `std::unordered_map` 的 `emplace()` 函数一起使用。请注意，使用分段构造时，你必须提供模板类型参数；在这种情况下，C++17 的类模板实参推导不起作用。

### 元组 **<tuple>**

`std::tuple` 是 `pair` 的泛化，允许存储任意数量的值（即零个或多个，而不仅仅是两个）：`std::tuple<Type...>`。它与 `pair` 基本类似。主要区别在于各个值不存储在公有成员变量中。相反，你可以使用其中一个 `get()` 模板函数来访问它们：

![../images/417649_2_En_2_Chapter/417649_2_En_2_Fige_HTML.png](img/417649_2_En_2_Fige_HTML.png)

如前面的代码片段所示，再次支持 C++17 的类模板实参推导。与 `std::pair` 类似，如果需要，有一个辅助方法 `std::make_tuple()`。例如：

```
auto t = std::make_tuple(1, 2, 0.3, std::string("4"));
```

可以使用 C++17 的结构化绑定来获取存储在 `tuple` 中的元素。例如：

![../images/417649_2_En_2_Chapter/417649_2_En_2_Figf_HTML.png](img/417649_2_En_2_Figf_HTML.png)

或者，你可以使用 `tie()` 函数解包 `tuple`。特殊的 `std::ignore` 常量可用于排除任何值：

![../images/417649_2_En_2_Chapter/417649_2_En_2_Figg_HTML.png](img/417649_2_En_2_Figg_HTML.png)



### 提示

`std::tie()` 函数可用于简洁地实现基于多个值的字典序比较。例如，引言中 `Person` 类的 `operator<` 函数体可以写成：

`return std::tie(lhs.m_isVIP, lhs.m_lastName, lhs.m_firstName)     < std::tie(rhs.m_isVIP, rhs.m_lastName, rhs.m_firstName);`

此外，还有两个辅助 `struct` 可用于获取给定元组的大小和元素类型，这在编写泛型代码时尤其有用：

![../images/417649_2_En_2_Chapter/417649_2_En_2_Figh_HTML.png](img/417649_2_En_2_Figh_HTML.png)

请注意，`get()`、`tuple_size` 和 `tuple_element` 也在各自头文件中为 `pair` 和 `std::array`（参见第 3 章）定义了，但 `tie()` 没有。不过，`std::tie()` 确实可以用于 `pair`，因为 `std::tuple` 有一个转换赋值运算符，允许将 `pair` 赋值给 `tuple`（类型需匹配）。

另一个用于 `tuple` 的辅助函数是 `std::forward_as_tuple()`，它创建一个包含其参数引用的元组。这些引用通常是左值引用，但右值引用也会被保留，正如之前解释的 `std::forward()` 那样。

`std::apply()` 通过将给定 `tuple` 的各个元素作为参数传递，来调用一个给定的函数或函数对象。例如，函数 `f(const std::string&, int)` 可以如下调用 ![../images/417649_2_En_2_Chapter/417649_2_En_2_Figi_HTML.gif](img/417649_2_En_2_Figi_HTML.gif)：

```
std::tuple tuple("test", 123);
std::apply(f, tuple);
```

类似地，`std::make_from_tuple<T>(t)` 通过将给定 `tuple t` 的元素作为参数传递给其构造函数，来构造一个类型为 `T` 的对象 ![../images/417649_2_En_2_Chapter/417649_2_En_2_Figj_HTML.gif](img/417649_2_En_2_Figj_HTML.gif)。

`apply()` 和 `make_from_tuple()` 不仅适用于 `tuple`，也适用于 `pair` 和 `array`。基本上，它们适用于任何支持 `std::get<>()` 和 `std::tuple_size()` 的类型。

最后，元组也提供了自定义分配器的功能，但这属于高级主题，超出了本书的范围。

## std::byte ![../images/417649_2_En_2_Chapter/417649_2_En_2_Figk_HTML.gif](img/417649_2_En_2_Figk_HTML.gif) **<cstddef>**

`std::byte` 是一种用于表示单个内存字节的类型。它可以用来访问原始内存。在 C++17 之前，用于此目的的首选类型是 `char` 和 `unsigned char`。与 `byte` 的区别在于，`byte` 实际上是一个作用域枚举类型：

```
enum class byte : unsigned char {};
```

因此，`byte` 不能隐式转换为 `int` 等数值类型，也不支持算术运算。只允许显式转换为数值类型。还提供了一个 `std::to_integer<>()` 函数来执行此类转换。

`byte` 只允许进行少数操作。支持 `<<`、`>>`、`<<=` 和 `>>=` 运算符来执行位移操作，并且可以使用 `|`、`&`、`^`、`~`、`|=`、`&=` 和 `^=` 运算符对 `byte` 执行逻辑运算。

以下是使用 `std::byte` 的示例：

![../images/417649_2_En_2_Chapter/417649_2_En_2_Figl_HTML.png](img/417649_2_En_2_Figl_HTML.png)

## 关系运算符 **<utility>**

`std::rel_ops` 命名空间提供了一组实用的关系运算符：`!=`、`<=`、`>` 和 `>=`。第一个运算符基于 `operator==` 实现，其余运算符则转发给 `operator<`。当添加 '`using namespace std::rel_ops`' 后，你的类只需实现 `operator==` 和 `<`。其他运算符将自动生成：

![../images/417649_2_En_2_Chapter/417649_2_En_2_Figm_HTML.png](img/417649_2_En_2_Figm_HTML.png)

## 智能指针 **<memory>**

*智能指针*是一种 RAII 风格的对象，它（通常）装饰并模拟指向堆分配内存的指针，同时保证在适当的时候始终释放此内存。作为规则，现代 C++ 程序绝不应使用原始指针来管理（共同）拥有的动态内存：所有动态内存都应通过智能指针或容器（如 `vector`，参见第 3 章）来管理。因此，C++ 程序应很少再直接调用 `delete` 或 `delete[]`。这样做将大大有助于防止内存泄漏。

### 独占所有权指针

#### std::unique_ptr

`unique_ptr` 独占指向堆内存的指针的所有权，因此不能被复制，只能被移动或交换。除此之外，它的行为大多类似于常规指针。以下说明了其在栈上的基本用法：

![../images/417649_2_En_2_Chapter/417649_2_En_2_Fign_HTML.png](img/417649_2_En_2_Fign_HTML.png)

`->` 和 `*` 运算符确保 `unique_ptr` 可以像原始指针一样使用。提供了比较运算符 `==`、`!=`、`<`、`>`、`<=` 和 `>=` 来比较两个 `unique_ptr`，或将 `unique_ptr` 与 `nullptr` 比较（顺序不限），但不能用于比较 `unique_ptr<T>` 与 `T` 值。要执行后者，必须调用 `get()` 来访问原始指针。`unique_ptr` 还可以方便地转换为布尔值以检查是否为 `nullptr`。

使用辅助函数 `make_unique()` 可以方便地进行构造，例如：

```
{ auto jeff = std::make_unique("Jeffrey");
...
```

使 `unique_ptr` 成为真正必不可少的实用工具的典型用途包括：

*   它们可以安全地存储在第 3 章的容器中。

*   当用作另一个类的成员变量时，它们消除了在其析构函数中显式使用 `delete` 的需要。此外，它们阻止编译器为那些应该独占动态内存的对象生成容易出错的拷贝成员。

*   它们是转移独占所有权最安全且推荐的方式，无论是通过从创建堆对象的函数返回 `unique_ptr`，还是将其作为参数传递给接受进一步所有权的函数。这有三个主要优点：
    1.  在这两种情况下，通常都必须使用 `std::move()`，使所有权转移显式化。
    2.  预期的所有权转移也从函数的签名中变得明显。
    3.  它防止了内存泄漏。

`unique_ptr` 也可以管理使用 `new[]` 分配的内存：

![../images/417649_2_En_2_Chapter/417649_2_En_2_Figo_HTML.png](img/417649_2_En_2_Figo_HTML.png)

对于此模板特化，解引用运算符 `*` 和 `->` 被替换为索引数组访问运算符 `[]`。一个更强大、更方便的管理动态数组的类 `std::vector` 将在第 3 章后面解释。

### 提示

通常我们建议你始终使用 `std::make_unique()` 来创建 `unique_ptr`。它通常更简短，避免了使用 `new` 关键字（在代码审查期间，这应触发对 `delete` 的扫描），并且在 C++17 之前，它也更安全。不过，在极少数情况下，你仍然可以考虑使用 `new []`，因为它是分配未初始化值动态数组的少数方法之一。`make_unique<T[]>()` 和 `vector<T>` 都会将基本数据类型或指针零初始化：

![../images/417649_2_En_2_Chapter/417649_2_En_2_Figp_HTML.png](img/417649_2_En_2_Figp_HTML.png)

请记住，这实际上只在对性能至关重要的代码中才有意义，而这种情况很少见。在所有其他情况下，你应该坚持使用 `vector` 来管理数组（参见第 3 章）。



### 注意

C++17 的类模板参数推导特意不适用于智能指针。原因是编译器无法始终正确推导所需的类型。具体来说，如果你向构造函数传递一个类型为 `T*` 的指针，编译器无法知道该指针指向的是单个 `T` 对象还是 `T` 类型的数组。

`unique_ptr<T>` 有两个容易混淆的相似成员：`release()` 和 `reset(T*=nullptr)`。前者将旧的存储指针（如果有）替换为 `nullptr`，而后者则将其替换为给定的 `T*`。不过，关键区别在于 `release()` *不会删除旧指针*。相反，`release()` 旨在释放存储指针的所有权：它只是将存储指针设置为 `nullptr` 并返回其旧值。这对于将所有权传递给（例如）旧版 API 非常有用。另一方面，`reset()` 旨在用新值（不一定是 `nullptr`）替换存储指针。在覆盖旧指针之前，会将其删除。因此，`reset()` 也不会返回任何值：

![../images/417649_2_En_2_Chapter/417649_2_En_2_Figq_HTML.png](img/417649_2_En_2_Figq_HTML.png)

### 提示

使用 `release()` 转移所有权时，请注意内存泄漏。假设前面的示例以 `TakeOwnership(niles.release(),  f())` 结尾。如果在 `unique_ptr` 释放所有权后调用 `f()` 抛出异常，则 Niles 会泄漏。因此，请始终确保包含 `release()` 子表达式的表达式不包含任何可能抛出异常的子表达式。在我们的示例中，解决方案是在前面一行计算 `f()`，并将其结果存储在一个命名变量中。顺便提一下，使用推荐的 `std::move(niles)` 进行转移也永远不会泄漏。但对于旧版 API，这并不总是可行的。

### 警告

一个相当常见的错误是在本应使用 `reset()` 的地方使用了 `release()`，后者使用了默认的 `nullptr` 参数，而忽略了 `release()` 返回的值。这样，原先由 `unique_ptr` 拥有的对象就会泄漏，而且常常被忽视。

`unique_ptr` 的一个高级特性是它们可以使用自定义的*删除器*。删除器是在销毁拥有的指针时执行的可调用对象。这对于非默认的内存分配、执行额外的清理工作，或者例如管理 C 函数 `fopen()`（定义在 `<cstdio>` 中）返回的文件指针非常有用：

![../images/417649_2_En_2_Chapter/417649_2_En_2_Figr_HTML.png](img/417649_2_En_2_Figr_HTML.png)

此示例使用了一个类型为 `std::function`（定义在 `<functional>` 头文件中，本章稍后会讨论）的删除器，并用一个函数指针初始化，但也可以使用任何函数指针或可调用对象类型。

### 提示

你也可以使用 `decltype()` 来指定自定义删除函数的类型，例如，`std::unique_ptr<FILE,  decltype(&fclose)>`。

#### std::auto_ptr

在 C++17 之前，`<memory>` 头文件定义了第二种用于独占所有权的智能指针类型，即 `std::auto_ptr`。在 C++17 中，它已被移除，取而代之的是 `unique_ptr`。本质上，`auto_ptr` 是一个有缺陷的 `unique_ptr`，它在复制时会隐式移动：这不仅使其容易出错，而且与第 3 章和第 4 章的标准容器和算法一起使用时也很危险（实际上是非法的）。

### 共享所有权指针

#### std::shared_ptr

当多个实体共享同一个堆分配的对象时，为其分配一个单一所有者并不总是显而易见或可行的。对于这种情况，存在定义在 `<memory>` 中的 `shared_ptr`。这些智能指针为共享的内存资源维护一个线程安全的引用计数，一旦其引用计数达到零（即，最后一个共同拥有它的 `shared_ptr` 被销毁），该资源就会被删除。`use_count()` 成员返回引用计数，而 `unique()`^(²) 检查计数是否等于一。

与 `unique_ptr` 类似，它拥有 `->`、`*`、到布尔值的转换以及比较运算符，以模拟原始指针。同样提供了等效的 `get()` 和 `reset()` 成员，但没有 `release()`。与 `unique_ptr` 类似，`shared_ptr` 也可以管理动态数组，但仅从 C++17 开始。然而，真正将 `shared_ptr` 与 `unique_ptr` 区分开来的是，它们可以并且旨在被复制：

![../images/417649_2_En_2_Chapter/417649_2_En_2_Figs_HTML.png](img/417649_2_En_2_Figs_HTML.png)

可以通过将 `unique_ptr` 移动进 `shared_ptr` 来构造一个 `shared_ptr`，但反之则不行：

![../images/417649_2_En_2_Chapter/417649_2_En_2_Figt_HTML.png](img/417649_2_En_2_Figt_HTML.png)

要构造一个新的 `shared_ptr`，同样建议使用 `make_shared()`：原因与使用 `make_unique()` 相同（代码更短），但在这种情况下还因为它更高效。

同样支持自定义删除器。不过，与 `unique_ptr` 不同，删除器的类型不是 `shared_ptr` 模板的类型参数。因此，与我们之前示例中类似的声明变为：

```
std::shared_ptr smartFilePtr(fopen("test.txt", "r"), fclose);
```

要获取指向相关类型的 `shared_ptr`，请使用 `std::static_pointer_cast()`、`dynamic_pointer_cast()`、`const_pointer_cast()` 或 `reinterpret_pointer_cast()`（`reinterpret_pointer_cast()` 仅从 C++17 开始）。如果结果非 `null`，引用计数将安全地增加一。一个例子可以说明这一点：

![../images/417649_2_En_2_Chapter/417649_2_En_2_Figu_HTML.png](img/417649_2_En_2_Figu_HTML.png)

`shared_ptr` 一个鲜为人知的特性称为*别名*，用于共享已共享对象的某些部分。最好通过一个例子来介绍：

![../images/417649_2_En_2_Chapter/417649_2_En_2_Figv_HTML.png](img/417649_2_En_2_Figv_HTML.png)

一个 `shared_ptr` 同时拥有一个*拥有的*指针和一个*存储的*指针。前者决定引用计数，后者由 `get()`、`*` 和 `->` 返回。通常两者是相同的，但如果使用别名构造函数构造，则不相同。几乎所有操作都使用存储的指针，包括比较运算符 `<`、`>=` 等。要基于拥有的指针而不是存储的指针进行比较，请使用 `owner_before()` 成员或 `std::owner_less<T=void>` 可调用对象类（可调用对象稍后解释）。例如，在 `std::set` 中存储 `shared_ptr` 时（参见第 3 章），这很有用。

#### std::weak_ptr

有时，特别是在构建共享对象的缓存时，你可能希望保留对共享对象的引用以备不时之需，但又不希望你的引用必然阻止该对象的删除。这个概念通常称为*弱引用*，由 `<memory>` 以 `std::weak_ptr` 的形式提供。

一个非空的 `weak_ptr` 通过一个 `shared_ptr` 构造，或者之后通过将一个 `shared_ptr` 赋值给它得到。这些指针可以再次自由地复制、移动或交换。虽然 `weak_ptr` 不共同拥有资源，但它可以访问其 `use_count()`。要检查共享资源是否仍然存在，也可以使用 `expired()`（它等价于 `use_count()==0`）。然而，`weak_ptr` 不能直接访问共享的原始指针，因为那样无法阻止最后一个共同所有者同时删除它。要访问资源，`weak_ptr` 首先必须使用其 `lock()` 成员提升为一个共同拥有的 `shared_ptr`：

![../images/417649_2_En_2_Chapter/417649_2_En_2_Figw_HTML.png](img/417649_2_En_2_Figw_HTML.png)



#### std::enable_shared_from_this

标准库提供了 `std::enable_shared_from_this<T>`，这是一个混入（mixin）类模板，允许对象安全地返回一个指向自身的 `shared_ptr<T>`。当一个类继承自 `enable_shared_from_this<T>` 时，它会获得以下额外方法：

*   **shared_from_this()** 返回一个指向 `this` 的 `shared_ptr<T>`。

*   **weak_from_this()** 返回一个指向 `this` 的 `weak_ptr<T>`。

不过，使用此模板时有一个重要的注意事项。

### 注意事项

`shared_from_this()` 只能在指向 `this` 的指针**之前**已经被存储在一个 `shared_ptr` 中时才能使用；否则，`shared_from_this()` 会抛出一个 `std::bad_weak_ptr` 异常。如果指向该对象的指针尚未被放入 `shared_ptr` 中，`weak_from_this()` 只会返回一个空的 `weak_ptr`。

在下面的示例中，指针 `p1`、`p2` 和 `p3` 指向同一个 `MyObject` 实例：

![../images/417649_2_En_2_Chapter/417649_2_En_2_Figx_HTML.png](img/417649_2_En_2_Figx_HTML.png)

## 函数对象 **<functional>**

*函数对象*（function object）或*仿函数*（functor）是一个带有 `operator()(T1,...,Tn)`（`n` 可能为零）的对象，使其可以像函数或运算符一样被调用。示例如下：

![../images/417649_2_En_2_Chapter/417649_2_En_2_Figy_HTML.png](img/417649_2_En_2_Figy_HTML.png)

仿函数不仅可以传递给许多标准算法（第 4 章）和并发结构（第 7 章），而且在创建自己的泛型算法，或者例如存储或提供回调函数时也非常有用。

本节概述了 `<functional>` 中定义的仿函数，以及用于创建和使用仿函数的工具。^(³)

不过，在深入探讨仿函数之前，先简单介绍一下 `<functional>` 头文件中定义的引用包装器工具。

### 注意

在接下来的文本中，会使用术语*可调用对象*（callable）。可调用对象是可以被调用的东西——例如函数、函数指针、函数对象、lambda 表达式产生的闭包等等。

### 引用包装器

函数 `std::ref()` 和 `cref()` 返回 `std::reference_wrapper<T>` 实例，这些实例简单地包装了一个对其输入参数的（`const`）`T&` 引用。然后可以通过 `get()` 显式提取此引用，或者通过隐式转换为 `T&` 来提取。

由于这些包装器可以安全地复制，因此它们可以用于，例如，将引用传递给那些按值接受参数、错误地转发其参数（转发在本章前面讨论过），或者仅仅因为其他原因复制其参数的模板函数。不接受引用作为参数，但能与 `ref()`/`cref()` 配合使用的标准模板函数包括 `std::thread()` 和 `async()`（见第 7 章）以及稍后讨论的 `std::bind()` 函数。

这些包装器也可以被赋值，从而可以将引用存储到第 3 章的容器中。例如，在下面的示例中，不能声明一个 `vector<int&>`，因为 `int&` 值不能被赋值：

![../images/417649_2_En_2_Chapter/417649_2_En_2_Figz_HTML.png](img/417649_2_En_2_Figz_HTML.png)

### 预定义的仿函数

`<functional>` 头文件提供了一系列仿函数 `struct`，类似于本节引言中使用的 `my_plus` 示例：

*   `plus`、`minus`、`multiplies`、`divides`、`modulus` 和 `negate`

*   `equal_to`、`not_equal_to`、`greater`、`less`、`greater_equal` 和 `less_equal`

*   `logical_and`、`logical_or` 和 `logical_not`

*   `bit_and`、`bit_or`、`bit_xor` 和 `bit_not`

这些仿函数通常能产生简短、可读性强的代码，甚至比 lambda 表达式更胜一筹。下面的示例使用第 4 章中解释的 `sort()` 算法，以降序（默认是升序）对一个数组进行排序：

```
int array[] = { 7, 9, 7, 2, 0, 4 };
std::sort(std::begin(array), std::end(array), std::greater());
```

从 C++14 开始，所有前述仿函数类都有一个针对 `T` 等于 `void` 的特化版本，并且 `void` 也已成为默认的模板类型参数。这些被称为*透明运算符仿函数*（transparent operator functors），因为它们的函数调用运算符可以方便地推导出参数类型。在前面的 `sort()` 示例中，可以简单地使用 `std::greater<>`。同一个仿函数甚至可以用于不同的类型：

![../images/417649_2_En_2_Chapter/417649_2_En_2_Figaa_HTML.png](img/417649_2_En_2_Figaa_HTML.png)

正如第 3 章所解释的，透明的 `std::less<>` 和 `greater<>` 仿函数也是有序关联容器的首选比较仿函数。

### 绑定函数参数

`std::bind()` 函数可用于包装任何可调用对象的副本，同时改变其签名：参数可以重新排序、赋予固定值等等。为了指定哪些参数要转发给被包装的可调用对象，需要向 `bind()` 传递一个由值或所谓的占位符（`_1`、`_2` 等）组成的序列。传递给绑定仿函数的第一个参数会被转发给所有出现占位符 `_1` 的地方，第二个参数转发给 `_2`，依此类推。可用占位符的最大数量由具体实现决定。一些示例有助于阐明：

![../images/417649_2_En_2_Chapter/417649_2_En_2_Figbr_HTML.png](img/417649_2_En_2_Figbr_HTML.png)

![../images/417649_2_En_2_Chapter/417649_2_En_2_Figab_HTML.png](img/417649_2_En_2_Figab_HTML.png)

由 `std::bind()` 返回的仿函数类型是未指定的，这与 lambda 表达式（也是一个仿函数）的类型类似。

### 提示

从 C++14 开始，`std::bind()` 能做的任何事情，lambda 表达式也都能做到。由于 lambda 表达式通常比 `bind()` 表达式更容易编写和阅读，因此我们不建议频繁使用 `std::bind()`。

### 否定可调用对象 ![../images/417649_2_En_2_Chapter/417649_2_En_2_Figac_HTML.gif](img/417649_2_En_2_Figac_HTML.gif)

将一个可调用对象 `predicate` 传递给 `std::not_fn()` 会创建并返回一个新的仿函数（类型未指定），该仿函数否定 `predicate` 的结果（即计算结果为 `!predicate()`）。这个新仿函数具有与原始可调用对象相同的参数类型。

在 C++17 之前，必须求助于 `std::not1() / not2()`，它们仅适用于满足特定要求的一元/二元仿函数。`not1()` 和 `not2()` 自 C++17 起已被弃用，此处不再进一步讨论。

### 通用函数包装器

`std::function` 类模板旨在包装任何*可调用对象*的副本。这包括未定义类型的仿函数，例如 `std::bind()`、`not_fn()` 和 lambda 表达式的结果：

![../images/417649_2_En_2_Chapter/417649_2_En_2_Figad_HTML.png](img/417649_2_En_2_Figad_HTML.png)

如果调用了一个默认构造的 `function` 对象，则会抛出 `std::bad_function_call` 异常。为了验证一个 `function` 是否可以被调用，它可以方便地转换为布尔值。或者，你可以使用 `==` 或 `!=` 将 `function` 与 `nullptr` 进行比较，就像对函数指针所做的那样。

其他成员包括 `target<Type>()`，用于获取指向被包装实体的指针（必须指定正确的 `Type`，否则该成员返回 `nullptr`）；以及 `target_type()`，它返回被包装实体的 `type_info`（`type_info` 将在本章后面的“类型工具”部分解释）。



### 提示

`std::ref()`、`cref()` 及其返回类型 `reference_wrapper`（前面已介绍）有一个鲜为人知的特性：它们也可以用来包装可调用对象。不过，与存储可调用对象*副本*的 `std::function` 不同，`reference_wrapper` 存储的是对它的*引用*。当你将一个不希望被复制的函数对象（例如，因为它太大（性能原因）、有状态或根本无法复制）传递给一个按值接受或传递它的算法时，这个特性就非常有用。例如：

`function_that_copies_its_callable_argument(std::ref(my_functor));`

请注意，对于第 4 章中的标准算法，通常未指定它们复制参数的频率。因此，要保证不进行任何复制，必须使用 `(c)ref()`。

### 类成员的函数对象

`std::function` 和 `bind()` 都可以用来创建函数对象，这些函数对象可以求值给定对象的成员变量，或者调用给定对象上的成员函数。第三种选择是使用 `std::mem_fn()`，它专门为此目的而设计：

```
struct my_struct { int val; bool fun(int i) { return val == i; } };
int main() {
my_struct s{234};
std::function f_get_val = &my_struct::val;
std::function f_call_fun = &my_struct::fun;
std::cout << f_get_val(s) << ' ' << f_call_fun(s, 123) << std::endl;
using std::placeholders::_1;
auto b_get_val = std::bind(&my_struct::val, _1);
auto b_call_fun_on_s = std::bind(&my_struct::fun, std::ref(s), _1);
std::cout << b_get_val(s) << ' ' << b_call_fun_on_s(234) << std::endl;
auto m_get_val = std::mem_fn(&my_struct::val);
auto m_call_fun = std::mem_fn(&my_struct::fun);
std::cout << m_get_val(s) << ' ' << m_call_fun(s, 456) << std::endl;
}
```

由 `bind()` 或 `mem_fn()`（而非 `std::function`）创建的成员函数对象，也可以使用指针或标准智能指针（参见上一节）作为第一个参数（即无需解引用）来调用。关于 `bind()` 选项，另一个有趣之处在于它可以绑定目标对象本身（参见 `b_call_fun_on_s`）。如果不需要这样做，`std::mem_fn()` 通常会产生最简洁的代码，因为它能推导出整个类型。一个更实际的例子如下（`vector`、`count_if()` 和 `string` 分别在第 3、4 和 6 章中解释）：

![../images/417649_2_En_2_Chapter/417649_2_En_2_Figae_HTML.png](img/417649_2_En_2_Figae_HTML.png)

## 初始化列表 **<initializer_list>**

C++ 编译器使用 `initializer_list<T>` 类型来表示初始化列表声明的结果：

![../images/417649_2_En_2_Chapter/417649_2_En_2_Figaf_HTML.png](img/417649_2_En_2_Figaf_HTML.png)

这种花括号语法是创建非空初始化列表的唯一方法。一旦创建，`initializer_list` 就是不可变的。它为数不多的操作 `size()`、`begin()` 和 `end()` 与容器的操作类似（第 3 章）。当从一组初始化值构造 `initializer_list` 时，该列表会存储这些值的副本。但是，复制一个 `initializer_list` 并不会复制其元素：新的副本只是引用了相同的值数组。

`initializer_list` 最常见的用例可能是*初始化列表构造函数*，它们的特殊之处在于，当使用花括号时，它们优先于任何其他构造函数：

![../images/417649_2_En_2_Chapter/417649_2_En_2_Figag_HTML.png](img/417649_2_En_2_Figag_HTML.png)

例如，第 3 章中的所有容器类都有初始化列表构造函数，以便用一组值来初始化它们。

## 词汇类型 ![../images/417649_2_En_2_Chapter/417649_2_En_2_Figah_HTML.gif](img/417649_2_En_2_Figah_HTML.gif)

### std::optional **<optional>**

一个 `std::optional<T>` 可以持有类型 `T` 的值，也可以不持有。其用例包括函数的可选返回值、可选函数参数以及可选的类数据成员。使用 `std::optional` 无需再借助哨兵值（例如 `-1`、`EOF`、`nullptr`、`NaN` 等）来表示错误条件或尚未设置的值。它也清晰地表达了预期：一个可能并不总是存在的值。以下代码片段展示了如何将 `optional` 用作函数的返回类型：![../images/417649_2_En_2_Chapter/417649_2_En_2_Figbt_HTML.gif](img/417649_2_En_2_Figbt_HTML.gif)

在前面的例子中，`result.value()` 和 `*result` 的区别在于，对于空的 `optional`，前者会抛出 `bad_optional_access` 异常，而后者会导致未定义行为。

标准要求 `optional` 将其值存储在内部，因此在创建 `optional<T>` 的实例时，它的大小足以容纳这样一个 `T`。

#### std::nullopt_t

标准库提供了类型 `std::nullopt_t` 以及该类型的一个全局实例 `std::nullopt`。可以将 `nullopt_t` 传递给 `optional` 的构造函数，以创建一个没有值的 `optional`。它也可以用于赋值语句，以移除 `optional` 中当前持有的任何值，并用于比较，以检查 `optional` 是否有值。

之前的 `divide()` 示例可以写成如下形式：

```
std::optional divide(double n, double d) {
if (d != 0.0) return n / d;
else return std::nullopt;
}
int main() {
auto result = divide(12, 3);
if (result != std::nullopt)
std::cout << "result is: " << result.value();
}
```

#### 构造函数

`optional` 可以从给定的 `T` 值构造，也可以从 `U` 或 `optional<U>` 构造（如果 `U` 可转换为 `T`）。默认构造的 `optional` 以及从 `nullopt_t` 构造的 `optional` 没有值。如果 `T` 是可复制和/或可移动的，那么 `std::optional<T>` 也是可复制和/或可移动的。

最后，`optional` 还支持以下就地构造函数：

```
optional(in_place_t, [initializer_list,] Args&&... args)
```

这会创建一个 `optional`，其中持有一个通过将可选的初始化列表和参数转发给类型 `T` 的适当构造函数而就地构造的 `T` 值。标准提供了 `std::in_place`，其类型为 `std::in_place_t`，你可以将其传递给此构造函数。这种就地构造的工作方式与 `pair` 的就地构造类似。以下是一个简单示例：

```
auto opt = std::optional(std::in_place, "Hello");
```

还提供了一个辅助函数 `std::make_optional()` 来创建 `optional`。它有以下几种形式：

*   `make_optional(T&& value)`：从给定值创建一个 `optional`
*   `make_optional([initializer_list,] Args&&... args)`：创建一个 `optional`，其值通过调用 `T` 的构造函数并传递可选的初始化列表和 `forward<Args>(args)...` 来就地构造



### 注意

引用不能直接存储在`optional`中。不过，你可以创建`optional<reference_wrapper<T>>`或`optional<reference_wrapper<const T>>`。引用包装器在本章前面关于函数对象的部分已经讨论过。

#### 方法与非成员函数

提供了以下方法：

| 方法 | 描述 |
| --- | --- |
| `operator bool()``bool has_value()` | 如果`optional`包含值，则返回`true`，否则返回`false`。 |
| `T* operator->()``T& operator*()` | 返回指向包装值的指针或引用。如果`optional`没有值，则行为未定义。 |
| `T& value()` | 返回包装值的*引用*。如果 optional 没有值，则抛出`bad_optional_access`异常。 |
| `T value_or(U&& default_value)` | 如果有包装值，则返回其*副本*；否则返回给定的默认值。 |
| `operator=()` | 为`optional`赋值或赋`nullopt_t`。 |
| `T& emplace(Args&&... args)``T& emplace(initializer_list,``Args&&... args)` | 通过将给定的初始化列表（如果有）和参数转发给`T`的构造函数，在原地为`optional`构造一个值。 |
| `reset()` | 通过销毁包装值来清空`optional`。不能向`reset()`传递新值（这与前面智能指针的`reset()`不同）。 |
| `swap(optional&)` | 与另一个`optional`交换内容。 |

提供了三组比较运算符（`==`、`!=`、`<`、`>`、`<=`和`>=`）作为非成员函数：比较两个`optional`实例、比较`optional`与`std::nullopt`、以及比较`optional`与一个值。此外，还提供了一个非成员函数`std::swap(optional&)`。

### std::variant **<variant>**

`std::variant`的实例持有一组预定义类型（称为*备选类型*）中的某一个值。你可以将其视为一种类型安全的联合体。例如，`variant<int, long, string>`是一个`variant`，它在任何给定时刻都持有三个指定备选类型之一的实例：要么是`int`，要么是`long`，要么是`string`。

与`optional`类似，`variant`需要将其值存储在原地，因此它的大小被设计为足以容纳最大的指定备选类型的实例。同样与`optional`类似，`variant`不能直接存储引用。如果需要存储引用，请使用引用包装器（在函数对象部分讨论）。然而，与`optional`不同的是，`variant`通常总是持有一个值。

#### 构造

##### 默认构造

`variant`永远不会为空，除非在构造要存储在`variant`中的值实例时抛出了异常。`variant`的默认构造函数不会创建一个“空”的`variant`，而是创建一个持有第一个支持的备选类型的默认构造值的`variant`。如果你尝试默认构造一个第一个备选类型不可默认构造的`variant`，编译器将报错。例如，以下代码无法编译：

```
class NoDefaultCtor {
public:
NoDefaultCtor() = delete;
NoDefaultCtor(int) {}
};
std::variant v;
```

为了能够将不可默认构造的类型作为第一个备选类型与`variant`一起使用，`<variant>`头文件提供了`std::monostate`，这是一个简单的可默认构造的类型。使用方法如下：

```
std::variant v;
```

##### 构造函数

提供了以下构造函数：

*   `variant()`：构造一个`variant`，其中包含`variant`的第一个备选类型的值初始化实例。

*   拷贝和移动构造函数。

*   `variant(T&& t)`：构造一个`variant`，其中包含`variant`的某个备选类型的值，该值可以通过将给定的值`t`转发给该类型的构造函数来构造。

*   `variant(in_place_type_t<T>, [initializer_list,] Args&&... args)`：构造一个`variant`，其中包含类型`T`的值，该值通过调用`T`的构造函数并传递可选的初始化列表和`forward<Args>(args)...`来构造。

*   `variant(in_place_index_t<I>, [initializer_list,] Args&&... args)`：构造一个`variant`，其中包含第`I`个备选类型的值，该值通过调用该类型的构造函数并传递可选的初始化列表和`forward<Args>(args)...`来构造。

`std::in_place_type_t<T>`和`in_place_index_t<I>`是用于区分重载构造函数的标签。标准还提供了`std::in_place_type<T>`和`in_place_index<I>`，它们是相应`_t`类型的预定义实例，可以作为参数传递给构造函数。以下是使用就地构造函数之一的示例：

```
std::variant v(std::in_place_type, "Hello");
```

#### 方法与非成员函数

`std::variant`支持以下方法：

| 方法 | 描述 |
| --- | --- |
| `valueless_by_exception()` | 如果`variant`为空，则返回`true`。只有在构造要存储在`variant`中的值实例时抛出异常，才能达到此状态。 |
| `index()` | 返回当前存储在`variant`中的值的类型（备选类型）的索引，如果 variant 无值，则返回`std::variant_npos`。 |
| `operator=()` | 为`variant`赋值。 |
| `emplace<T>()``emplace<I>()` | 在原地构造一个新值。它具有与构造函数类似的一组重载，即可以根据给定的类型`T`或备选类型的索引`I`来构造值，并且它接受一组参数或一个初始化列表和一组参数。返回值是对所创建值的引用。 |
| `swap(variant&)` | 与另一个`variant`交换内容。 |

此外，标准库提供了一组比较运算符（`==`、`!=`、`<`、`>`、`<=`和`>=`）作为非成员函数，并包含以下用于处理`variant`的非成员辅助函数：

| 非成员函数 | 描述 |
| --- | --- |
| `holds_alternative<T>  (``const variant&)` | 如果给定的`variant`持有指定类型`T`的值，则返回`true`。 |
| `get<T>(variant&)``get<I>(variant&)get<T>(const variant&)get<I>(const variant&)get<T>(variant&&)get<I>(variant&&)` | 根据所需备选类型的类型或索引，检索`variant`当前持有的值。返回对所请求值的引用，如果当前`variant`不持有所请求类型或索引的备选值，则抛出`std::bad_variant_access`异常。如果所请求的类型在备选类型中不唯一，或者给定的索引不是`variant`的有效索引，则行为未指定。 |
| `get_if<T>(variant*)``get_if<I>(variant*)get_if<T>(const variant*)``get_if<I>(const variant*)` | `get<>()`函数的非抛出版本，接受并返回指针而不是引用。这些函数不会抛出异常，而是在出错时返回`nullptr`。 |
| `swap(variant&)` | 与另一个`variant`交换内容。 |

#### 使用示例

以下是使用`variant`类型的快速示例：

![../images/417649_2_En_2_Chapter/417649_2_En_2_Figai_HTML.png](img/417649_2_En_2_Figai_HTML.png)



#### 访问

提供的最后一个辅助函数是 `std::visit()`：

```
template
constexpr auto visit(Visitor&& visitor, Variants&&... v);
```

该函数接受一个访问器（visitor）以及一个或多个待访问的 `variant`。其返回类型是被调用的访问器的返回类型。如果调用 `visit()` 时只传入一个 `variant`，那么给定的访问器将接收一个参数：该 `variant` 的值。如果给定的 `variant` 为空，则会抛出 `std::bad_variant_access` 异常。

以下是一个使用 `visit()` 访问单个 `variant` 的示例：

![../images/417649_2_En_2_Chapter/417649_2_En_2_Figbs_HTML.png](img/417649_2_En_2_Figbs_HTML.png)

![../images/417649_2_En_2_Chapter/417649_2_En_2_Figaj_HTML.png](img/417649_2_En_2_Figaj_HTML.png)

`visit()` 也可以同时访问多个 `variant`。使用多个 `variant` 调用 `visit()` 的结果是，给定的访问器会被调用一次，并传入与 `variant` 参数数量相同的参数。例如，如果调用 `visit()` 时传入了两个 `variant`，那么给定的访问器将接收两个参数：第一个 `variant` 的值，然后是第二个 `variant` 的值。如果任何一个 `variant` 为空，则会抛出 `std::bad_variant_access` 异常。一个类型匹配的访问器应该为 `variant` 中所有可选类型的组合提供一个处理函数。以下是一个类型匹配的访问器访问两个 `variant` 的示例：

![../images/417649_2_En_2_Chapter/417649_2_En_2_Figak_HTML.png](img/417649_2_En_2_Figak_HTML.png)

#### 辅助类

标准库提供了一个 `std::variant_size<T>` 类模板，用于在编译时查询给定 `variant<Ts...>` 类型的可选类型数量——即查询其参数包 `Ts` 的长度。可以通过 `std::variant_size<T>::value` 或更方便的变量模板 `std::variant_size_v<T>`（其定义与 `std::variant_size<T>::value` 完全相同）来获取这个数量。

最后，使用 `std::variant_alternative<I, T>` 可以查询给定 `variant` 类型的第 `I` 个可选类型的类型。可以通过 `std::variant_alternative<I, T>::type` 或更方便的模板别名 `std::variant_alternative_t<I, T>` 来获取此类型。

### std::any **<any>**

`std::any` 的实例可以持有任意类型的值，也可以不持有任何值。由于它能够持有任意类型，因此无法知道 `any` 实例的大小，所以值通常不会就地存储（除非启用了小对象优化）。可以将 `any` 视为类型安全的 `void*`。

#### 构造函数

提供了以下构造函数：

*   `any()`：构造一个不含值的实例。

*   拷贝和移动构造函数。

*   `any(T&& value)`：构造一个包含类型 `T` 值的 `any`，该值通过将给定的 `value` 转发给 `T` 的构造函数来构造。

*   `any(in_place_type_t<T>, [initializer_list,] Args&&...)`：构造一个包含类型 `T` 值的 `any` 实例，该值通过将可选的初始化列表和参数转发给 `T` 的构造函数来就地构造。标准库提供了 `std::in_place_type<T>`，其类型为 `in_place_type_t<T>`，可用于传递给此构造函数。

最后，提供了 `std::make_any<T>([initializer_list,] Args&&...)` 辅助函数来创建 `any` 实例，其行为与就地构造函数相同。

#### 方法和非成员函数

提供了以下方法：

| 方法 | 描述 |
| --- | --- |
| `bool has_value()` | 如果 `any` 包含值则返回 `true`，否则返回 `false`。 |
| `type_info& type()` | 返回 `any` 实例中包含值的类型的 `type_info`^(⁴)。如果 `any` 为空，则返回 `void` 的 `type_info`。 |
| `operator=()` | 为 `any` 赋值。 |
| `V& emplace(Args&&... args)``V& emplace(initializer_list,`   `Args&&... args)` | 通过将给定的初始化列表（如果有）和参数转发给 `V` 的构造函数，为 `any` 就地构造一个值。 |
| `reset()` | 通过销毁包含的值来清空 `any`。不能将新值作为参数传递（这与智能指针的 `reset()` 方法不同）。 |
| `swap(any&)` | 与另一个 `any` 交换内容。 |

要获得对 `any` 实例中包含值的类型安全访问，请使用 `std::any_cast<T>()`。该函数有以下五个重载。最后一列描述了如果 `any` 实例的值的类型与给定的类型 `T` 不匹配时会发生什么。

| 重载 | 返回类型 | 出错时 |
| --- | --- | --- |
| `any_cast<T>(const any&)` | `T` | 抛出 `bad_any_cast` |
| `any_cast<T>(any&)` | `T` | 抛出 `bad_any_cast` |
| `any_cast<T>(any&&)` | `T` | 抛出 `bad_any_cast` |
| `any_cast<T>(const any*)` | `const T*` | 返回 `nullptr` |
| `any_cast<T>(any*)` | `T*` | 返回 `nullptr` |

#### 使用示例

以下是一个关于如何使用 `any` 实例的简短示例^(⁵)：

![../images/417649_2_En_2_Chapter/417649_2_En_2_Figal_HTML.png](img/417649_2_En_2_Figal_HTML.png)

## 日期和时间工具 **<chrono>**

`<chrono>` 库引入了主要用于以不同精度跟踪时间和持续时间的工具，其精度由所使用的*时钟*类型决定。要处理日期，必须使用 `<ctime>` 中定义的 C 风格日期和时间类型及函数。`<chrono>` 中的 `system_clock` 允许与 `<ctime>` 进行互操作。



### 时长

`std::chrono::duration<Rep,  Period=std::ratio<1>>` 将时间跨度表示为一个*滴答计数*，该计数由可通过 `count()` 获取的 `Rep` 值表示（`Rep` 是或模拟算术类型）。两个连续滴答之间的时间，即*周期*，由 `Period` 静态确定，`Period` 是一个 `std::ratio` 类型，表示秒数（或秒的分数）（`std::ratio` 将在第 1 章中解释）。默认的 `Period` 是 1 秒：

![../images/417649_2_En_2_Chapter/417649_2_En_2_Figam_HTML.png](img/417649_2_En_2_Figam_HTML.png)

`duration` 构造函数可以在不同 `Period` 和/或计数 `Rep` 表示形式的 `duration` 之间进行转换，只要不需要截断。`duration_cast()` 函数也可用于截断转换：

![../images/417649_2_En_2_Chapter/417649_2_En_2_Figan_HTML.png](img/417649_2_En_2_Figan_HTML.png)

为方便起见，`std::chrono` 命名空间中预定义了与上例类似的几个类型别名：`hours`、`minutes`、`seconds`、`milliseconds`、`microseconds` 和 `nanoseconds`。每个都使用未指定的有符号整数 `Rep` 类型，至少足够大以表示大约 1000 年的时长（`Rep` 分别至少有 23、29、35、45、55 和 64 位）。

为进一步方便，命名空间 `std::literals::chrono_literals` 包含字面量运算符，以便轻松创建此类 `duration` 类型的实例：分别为 `h`、`min`、`s`、`ms`、`us` 和 `ns`。它们也可以通过 `'using namespace std::chrono'` 声明来使用。当应用于浮点字面量时，结果应具有未指定的浮点类型作为 `Rep`：

![../images/417649_2_En_2_Chapter/417649_2_En_2_Figao_HTML.png](img/417649_2_En_2_Figao_HTML.png)

所有直观上期望用于处理 `duration` 的算术和比较运算符都得到支持：`+`、`-`、`*`、`/`、`%`、`+=`、`-=`、`*=`、`/=`、`%=`、`++`、`--`、`==`、`!=`、`<`、`>`、`<=` 和 `>=`。例如，以下表达式求值为一个 `count() == 22` 的 `duration`：

```
duration_cast((12min + .5h) / 2 + (100ns >= 1ms? -3h : ++59s))
```

C++17 提供了 `std::chrono::floor()`、`ceil()`、`round()` 和 `abs()`，它们可以作用于 `duration`。除了 `abs()` 之外，这些函数要求你指定一个模板类型参数，该参数代表结果的期望 `duration`。以下是如何使用 `floor()` 和 `abs()` 的示例 ![../images/417649_2_En_2_Chapter/417649_2_En_2_Figap_HTML.gif](img/417649_2_En_2_Figap_HTML.gif)：

![../images/417649_2_En_2_Chapter/417649_2_En_2_Figaq_HTML.png](img/417649_2_En_2_Figaq_HTML.png)

### 时间点

`std::chrono::time_point<Clock,  Duration=Clock::duration>` 表示一个时间点，表示为自某个 `Clock` 的*纪元*以来的 `Duration`。此 `Duration` 可通过其 `time_since_epoch()` 成员获取。纪元被定义为特定时钟选作原点的时刻，即测量时间的参考点。可用的标准 `Clock` 将在下一节介绍。

`time_point` 通常最初是从其 `Clock` 类的成员获取的。不过，它也可以从给定的 `Duration` 构造。如果默认构造，它表示 `Clock` 的纪元。同样可以使用几种算术（`+`、`-`、`+=`、`-=`）和比较（`==`、`!=`、`<`、`>`、`<=`、`>=`）运算符。两个 `time_point` 相减得到一个 `Duration`，并且 `Duration` 可以加到 `time_point` 上或从中减去。但是，不允许将 `time_point` 相加，也不允许从 `Duration` 中减去一个 `time_point`：

![../images/417649_2_En_2_Chapter/417649_2_En_2_Figar_HTML.png](img/417649_2_En_2_Figar_HTML.png)

具有不同 `Duration` 类型的 `time_point` 之间的转换与 `duration` 的转换类似：只要不需要截断，就允许隐式转换；否则，可以使用 `time_point_cast()`：

```
auto one_hour = time_point_cast(sixty_minutes);
```

C++17 提供了 `std::chrono::floor()`、`ceil()` 和 `round()`，它们可以作用于 `timepoint`。这些函数要求你指定一个模板类型参数，该参数代表结果的期望 `duration`。这是一个快速示例 ![../images/417649_2_En_2_Chapter/417649_2_En_2_Figas_HTML.gif](img/417649_2_En_2_Figas_HTML.gif)：

![../images/417649_2_En_2_Chapter/417649_2_En_2_Figat_HTML.png](img/417649_2_En_2_Figat_HTML.png)

### 时钟

`std::chrono` 命名空间提供了三种时钟类型：`steady_clock`、`system_clock` 和 `high_resolution_clock`。所有时钟都定义了以下静态成员：

*   `now()`：返回当前时间点的函数。

*   `rep`、`period`、`duration`、`time_point`：实现特定的类型。`time_point` 是 `now()` 返回的类型：它是 `std::chrono::time_point` 的一个实例化，其 `Duration` 类型参数等于 `duration`，而 `duration` 又等于 `std::chrono::duration<rep, period>`。

*   `is_steady`：一个布尔常量，如果时钟滴答之间的时间是恒定的，并且连续两次调用 `now()` 总是返回满足 `t1 <= t2` 的 `time_point` `t1` 和 `t2`，则该常量为 `true`。

唯一保证是稳定的时钟是 `steady_clock`。也就是说，此时钟不可调整。另一方面，`system_clock` 对应于系统范围的实时时钟，通常可以由用户随意设置。最后，`high_resolution_clock` 是库实现支持的最短周期的时钟（它可能是 `steady_clock` 或 `system_clock` 的别名）。

因此，要测量某个操作所花费的时间，应使用 `steady_clock`，除非你实现的 `high_resolution_clock` 是稳定的：

![../images/417649_2_En_2_Chapter/417649_2_En_2_Figau_HTML.png](img/417649_2_En_2_Figau_HTML.png)

`system_clock` 应保留用于处理日历时间。由于 `<chrono>` 在这方面功能有限，此时钟提供了静态函数，用于将其 `time_point` 转换为 `time_t` 对象，反之亦然（分别为 `to_time_t()` 和 `from_time_t()`），然后可以与下一小节讨论的 C 风格日期和时间工具一起使用：

![../images/417649_2_En_2_Chapter/417649_2_En_2_Figav_HTML.png](img/417649_2_En_2_Figav_HTML.png)



### C 风格日期与时间工具 **<ctime>**

`<ctime>` 头文件定义了两种可互换的类型来表示日期和时间：

*   **time_t**：算术类型的别名（通常是 64 位有符号整数），以平台相关的方式表示时间。

*   **tm**：一个可移植的 `struct`，包含以下字段：`tm_sec`（范围 [`0`,`60`]，其中 `60` 用于闰秒）、`tm_min`、`tm_hour`、`tm_mday`（月份中的日期，范围 [`1`,`31`]）、`tm_mon`（范围 [`0`,`11`]）、`tm_year`（自 1900 年以来的年数）、`tm_wday`（范围 [`0`,`6`]，`0` 代表星期日）、`tm_yday`（范围 [`0`,`365`]）和 `tm_isdst`（如果夏令时生效则为正数，否则为 0，未知则为负数）。

`<ctime>` 提供了以下函数。'本地时区'由当前活动的 C 语言环境决定（语言环境将在第 6 章中解释）：

| 函数 | 返回值 |
| --- | --- |
| `clock()` | 返回一个 `clock_t`（算术类型），表示进程消耗的近似处理器时间（以时钟滴答为单位），失败时返回 `-1`。时钟周期存储在 `CLOCKS_PER_SEC` 常量中。虽然此时钟是稳定的，但其运行速度可能与挂钟时间不同（由于上下文切换而变慢，由于多线程而变快等）。 |
| `time()` | 返回当前时间点（`time_t` 类型），失败时返回 `-1`。必须传递一个 `time_t*` 参数：如果不是 `nullptr`，返回值也会写入该地址。 |
| `difftime()` | 返回两个 `time_t` 之间的差值（`double` 类型，表示秒数），结果可能为负数。 |
| `mktime()` | 从本地时区的 `tm*` 转换得到 `time_t`，失败时返回 `-1`。 |
| `localtime()gmtime()` | 返回指向静态分配的 `tm` 的指针，其中已写入从给定 `time_t*` 转换得到的本地/GMT 时区时间，失败时返回 `nullptr`。这些函数**不是线程安全的**：这个全局的 `tm` 可能在 `localtime()`、`gmtime()` 和 `ctime()` 之间共享。 |
| `asctime()ctime()` | 返回指向全局缓冲区的 `char*` 指针，其中使用**固定的**、**与语言环境无关的**格式写入了给定 `tm*` 或 `time_t*` 的（以 `null` 结尾的）文本表示。由于它们既有限制又**不是线程安全的**，因此已被**弃用**，推荐使用例如 `strftime()` 等函数。 |
| `strftime()` | 接下来解释。 |

请查阅您实现的文档，以获取 `localtime()` 和 `gmtime()` 的更安全替代方案（例如，Windows 上的 `localtime_s()` 或 Linux 上的 `localtime_r()`）。对于将日期和时间转换为字符串，首选的 C 风格函数是 `strftime()`（在本节末尾，我们将指出 C++ 风格的替代方案）：

```
size_t strftime(char* result, size_t n, const char* format, const tm*);
```

用于转换为宽字符串（`wchar_t` 序列）的等效函数 `wcsftime()` 定义在 `<cwchar>` 中。这些函数将一个以 `null` 结尾的字符序列写入 `result`，`result` 必须指向一个预分配的大小为 `n` 的缓冲区。如果此缓冲区太小，则返回零。否则，返回值应等于写入的字符数，**不**包括终止的 `null` 字符。

指定所需文本表示的语法定义如下：`format` 字符串中的任何字符都会被复制到 `result` 中，但某些特殊说明符除外，它们会被替换为下表中所示的内容：

| 说明符 | 输出 | 范围或示例 |
| --- | --- | --- |
| `%M` / `%S` | 分钟 / 秒 | `[00,59]` / `[00,60]` |
| `%H` / `%I` | 使用 24 小时制 / 12 小时制的小时 | `[00,23]` / `[01,12]` |
| `%R` / `%T` | 等同于 `"%H:%M"` / `"%H:%M:%S"` | `04:29` / `04:29:00` |
| `%p` / `%r` | `上午` 或 `下午` / 完整的 12 小时制时间 | `下午` / `04:29:00 下午` |
| `%A` / `%a` | 完整的 / 缩写的星期几名称 | `星期三` / `周三` |
| `%u` / `%w` | 星期几的数字，范围中的第一个数字代表星期一 / 星期日 | `[1-7]` / `[0-6]` |
| `%d` / `%e` | 月份中的日期 | `[01-31]` / `[1-31]` |
| `%j` | 年份中的日期 | `[001-366]` |
| `%U` / `%V` / `%W` | 年份中的周数，周从星期日（`%U`）或星期一（`%V`、`%W`）开始；`%V` 根据 ISO 8601 确定一年的第一周 | `[00,53] (%U,%W)` / `[01,53] (%V)` |
| `%B` / `%b`、`%h` | 完整的 / 缩写的月份名称（`%h` 是 `%b` 的别名） | `十月` / `十月` |
| `%m` | 月份数字 | `[01-12]` |
| `%Y` / `%G` | 年份 / 根据 ISO 8601 当前周所属的年份 | `2019` |
| `%C` / `%y` / `%g` | 年份的前两位（`%C`）/ 后两位（`%y`、`%g`）。`%g` 使用根据 ISO 8601 当前周所属的年份 | `20` / `19` / `19` |
| `%D / %F` | 等同于 `"%m/%d/%y"` / `"%Y-%m-%d"` | `10/21/19` / `2019-10-21` |
| `%c` / `%x` / `%X` | 首选的日期+时间 / 日期 / 时间表示 | *(见下文)* |
| `%Z` / `%z` | 如果可用（不可用则为空）：时区名称或缩写 / 与 UTC 的偏移量，格式为 `"±hhmm"` | `PDT` / `-0700` |
| `%%` / `%t` / `%n` | 转义 / 特殊字符 | `%` / `\t` / `\n` |

![../images/417649_2_En_2_Chapter/417649_2_En_2_Figaw_HTML.png](img/417649_2_En_2_Figaw_HTML.png)

许多说明符的结果，包括那些扩展为名称或'首选'格式的说明符，都取决于活动的语言环境（参见第 6 章）。例如，在使用法语语言环境执行时，前面示例的输出可能是 `"Today  is  mer.  21/11"` 和 `"10/21/15  16:29:00--10/21/15  16:29:00"`。要使用依赖于语言环境的替代表示（如果当前语言环境定义了的话），可以在 `C`、`c`、`X`、`x`、`Y` 和 `y` 前面加上 `E`（即 `%EC`、`%Ec` 等）；要使用替代数字符号，可以用字母 `O` 修饰 `d`、`e`、`H`、`I`、`M`、`m`、`S`、`u`、`U`、`V`、`W`、`w` 和 `y`。

如第 5 章所述，C++ 库也提供了从流中读取/向流中写入 `tm` 的工具，即 `get_time()` 和 `put_time()`。因此，在 C++ 风格中，您通常需要从 `<ctime>` 中使用的唯一 C 风格函数是 `localtime()`（用于将 `system_clock` 的 `time_t` 转换为 `tm`）。

## 类型工具

### 运行时类型识别 **<typeinfo>**、**<typeindex>**

C++ 的 `typeid()` 运算符用于获取值的运行时类型信息。它返回对定义在 `<typeinfo>` 中的 `std::type_info` 类的一个全局实例的引用。这些实例不能被复制，但使用它们的引用或指针是安全的。可以使用它们的 `==`、`!=` 和 `before()` 成员进行比较，并且可以为它们计算 `hash_code()`。特别值得注意的是 `name()`，它返回值的类型的实现特定的文本表示：

![../images/417649_2_En_2_Chapter/417649_2_En_2_Figax_HTML.png](img/417649_2_En_2_Figax_HTML.png)

打印出的 `name()` 可能类似于 `"std::basic_string<char,  std::char_traits<char>,  std::allocator<char>>"`（参见第 6 章），但对于其他实现，它可能只是简单的 `"Ss"`。后者是所谓的*修饰类型名称*，由编译器内部使用。通常可以使用某些编译器特定的函数将这些名称转换为人类可读的形式。

当用于指向派生类 `D` 实例的 `B*` 指针时，只有当 `B` 是多态的（即至少有一个 `virtual` 成员）时，`typeid()` 才会给出动态类型 `D*`，而不是静态类型 `B*`。

由于 `type_info` 不能被复制，因此它们不能直接用作第 3 章中关联数组的键。正是为了这个目的，`<typeindex>` 头文件定义了 `std::type_index` 装饰器类：它模拟了包装的 `type_info&` 的接口，但它是可复制的；具有 `<`、`<=`、`>` 和 `>=` 运算符；并且为其定义了 `std::hash` 的特化。



### 类型特征 **<type_traits>**

*类型特征类*（简称*类型特征*）是一种用于在编译时获取给定类型信息或在相关类型之间进行转换的构造。在编写泛型代码时，类型特征用于检查或操作模板类型参数，因此是*模板元编程*中的关键组件。

`<type_traits>` 头文件定义了大量的特征类。由于篇幅限制，且模板元编程属于高级主题，本书无法详细讨论所有内容。不过，我们将提供不同类型特征的简要参考，这应足以满足基本使用需求。

#### 辅助类

`<type_traits>` 头文件提供了一个 `std::integral_constant<T,  T  value>` 模板，用于表示给定类型的常量。它作为大多数类型特征的基类。可以通过静态数据成员 `value`、强制转换为 `T` 或通过其函数调用运算符来获取该常量。示例如下：

![../images/417649_2_En_2_Chapter/417649_2_En_2_Figay_HTML.png](img/417649_2_En_2_Figay_HTML.png)

此外，标准库还提供了以下预定义常量：

*   **std::true_type**，定义为 `integral_constant<bool,  true>`
*   **std::false_type**，定义为 `integral_constant<bool,  false>`

C++17 新增了一个 `std::bool_constant<B>` 别名模板，定义为 `integral_constant<bool,  B>` ![../images/417649_2_En_2_Chapter/417649_2_En_2_Figaz_HTML.gif](img/417649_2_En_2_Figaz_HTML.gif)。

#### 类型分类

![../images/417649_2_En_2_Chapter/417649_2_En_2_Fig1_HTML.png](img/417649_2_En_2_Fig1_HTML.png)

图 2-1.

类型分类特征概览。第二列列出了 14 个主要类别；其他名称属于复合类别。

C++ 中的每个类型都恰好属于 *14 个主要类型类别*之一。除此之外，标准还定义了几个*复合类型类别*，以便轻松引用属于两个或多个相关主要类别的所有类型。对于每个类别，都存在一个类型特征 `struct`，用于检查给定类型是否属于该类别。它们的名称形式为 `is_`*类别*，其中*类别*与图 2-1 中显示的名称之一相同。特征的静态布尔值 `value` 表示其类型参数是否属于相应类别。特征既是返回此 `value` 的函数对象，也可强制转换为此 `value`。

自 C++17 起，所有具有 `value` 成员的类型特征都定义了相应的辅助变量模板，以便于使用。这些模板称为 `std::`*特征*`_v<...>`，定义为 `std::`*特征*`<...>::value`。例如，无需编写 `is_integral<int>::value`，只需编写 `is_integral_v<int>` 即可 ![../images/417649_2_En_2_Chapter/417649_2_En_2_Figba_HTML.gif](img/417649_2_En_2_Figba_HTML.gif)。

一些示例（代码引用的是 '`int main()`'）：

![../images/417649_2_En_2_Chapter/417649_2_En_2_Figbb_HTML.png](img/417649_2_En_2_Figbb_HTML.png)



#### 类型属性

第二类类型特征用于静态查询类型的属性。它们的使用方式与上一小节中的特征几乎完全相同，除了 `has_virtual_destructor` 和 `has_unique_object_representations` 这两个之外，其余的名称形式均为 `is_`*属性*。

以下列出的*属性*值用于检查指定的类型属性：

*   类型限定符的存在：`const` 和 `volatile`
*   类的多态性属性：`polymorphic`（拥有虚成员）、`abstract`（拥有纯虚成员）和 `final`
*   算术类型的符号性：`signed`（包含浮点数）和 `unsigned`（包含布尔值）

此外，还有一大类特征，其属性是带有指定参数类型的构造或赋值语句的有效性，或是析构语句的有效性（一如既往地省略了 `'is_'`）：

*   基本的有 `constructible<T,Args...>`、`assignable<T, Arg>` 和 `destructible<T>`。所有标量类型都是可析构的，前两个属性也可能适用于非类类型（例如，像 `int i(0);` 这样的构造是有效的）。
*   存在辅助特征用于检查默认构造（`default_constructible`）以及拷贝/移动构造和赋值（`copy_constructible<T> == constructible<T, const T&>` 等）的有效性。
*   使用 `swappable` 和 `swappable_with` 特征，你可以查询某个类型的对象是否可以交换，或者是否可以与不同类型的对象交换 ![../images/417649_2_En_2_Chapter/417649_2_En_2_Figbc_HTML.gif](img/417649_2_En_2_Figbc_HTML.gif)。
*   上述所有*属性*名称大多可以加上 `trivially` 或 `nothrow` 前缀，例如 `trivially_destructible`、`nothrow_constructible` 或 `nothrow_swappable_with`。只有 `swappable`（`_with`）特征不能加上 `trivially` 前缀。

如果相应操作在静态上已知永远不会抛出异常，则 `nothrow` 属性成立。如果类型是 `scalar` 或一个非多态类，且该操作是其默认操作（即非用户指定），并且其所有基类和非静态成员变量也都满足 `trivial` 属性，则 `trivial` 属性成立。对于可平凡构造的属性，该类也不允许有任何带有类内初始化器的非静态数据成员。

最后，`is_`*属性*特征存在的*属性*值列表，在以下条件下基本成立。满足这些条件的类型数组也具有相同的属性：

*   **trivially_copyable**，如果 `trivially_destructible` 和 `trivially_(copy|move)_(constructible|assignable)` 全部成立。诸如 `std::memcpy()` 之类的按位拷贝函数被定义为对 `trivially_copyable` 类型是安全的。
*   **trivial**，如果 `trivially_default_constructible` 和 `trivially_copyable` 成立，并且不存在非默认构造函数。
*   **standard_layout**，如果类型是 `scalar` 或一个类，且指向该类的指针可以安全地转换为指向其第一个非静态成员类型的指针（即无多态性、有限的多重继承等）。这是为了与 C 兼容，因为此类转换（在 C 中对应 `struct`）在 C 代码中是常见做法。
*   **pod**（普通旧数据），如果 `trivial` 和 `standard_layout` 都成立。
*   **aggregate**，如果 `T` 是一个聚合类型，即数组类型或类类型，该类没有私有或受保护的数据成员，没有用户提供和继承的构造函数，没有虚方法，也没有虚、私有或受保护的基类。对于此类类类型（通常是 `struct` 或 `union`），你可以执行*聚合初始化*；也就是说，你可以在不编写显式构造函数的情况下初始化其成员 ![../images/417649_2_En_2_Chapter/417649_2_En_2_Figbd_HTML.gif](img/417649_2_En_2_Figbd_HTML.gif)。
*   **literal_type**，如果值可以在 `constexpr` 表达式中使用（即可以在没有副作用的情况下静态求值）。此类型属性在 C++17 中已被弃用，并将从 C++20 中移除。
*   **empty**，适用于没有非静态成员变量的非多态类。

最后，`std::has_unique_object_representations` 特征确定 `T` 是否是一个可平凡拷贝的类型，并且该类型的两个具有相同值的对象总是具有完全相同的二进制表示。你可以利用这一点来判断是否可以根据对象的字节序列表示来计算其哈希值。此特征通常为 `false` 的一个例子是 `float`，因为 IEEE-754 浮点标准规定二进制相等并不总是等同于浮点相等（例如，`+0.f` == `-0.f`，但这两个值使用不同的字节序列表示）。只要添加了填充字节，此特征也将为 `false` ![../images/417649_2_En_2_Chapter/417649_2_En_2_Figbe_HTML.gif](img/417649_2_En_2_Figbe_HTML.gif)。

#### 类型关系

以下三个类型特征用于比较类型：`is_same<T1, T2>`、`is_base_of<Base, Derived>` 和 `is_convertible<From, To>`（使用隐式转换）。

#### 类型属性查询

类型特征的 `value` 常量并不总是布尔值。对于以下特征，它将包含指定的 `size_t` 类型属性：

*   **std::alignment_of<T>**：`alignof(T)` 运算符的值
*   **std::rank<T>**：数组维度，例如，`rank<int>() == 0`，`rank<int[]>() == 1`，`rank<int[][5][6]>() == 3`，等等
*   **std::extent<T,N=0>**：第 `N` 个数组维度的元素数量，如果未知或无效则为 0；例如，`extent<int[]>() == 0` 和 `extent<int[][5][6], 1>() == 5`

#### 类型变换

大多数类型变换特征同样非常相似，区别在于它们不继承自 `std::integral_constant<>`。它们不是定义一个静态的 `value` 成员，而是定义一个名为 `type` 的嵌套类型别名。对于所有这些特征，都存在一个名为 `std::`*特征*`_t<T>` 的便捷别名模板，其定义为 `std::`*特征*`<T>::type`：

*   **std::add_x**，其中 **x** 为 `const`、`volatile`、`cv`（`const` 和 `volatile`）、`pointer`、`lvalue_reference`、`rvalue_reference` 之一。
*   **std::remove_x**，其中 **x** 为 `const`、`volatile`、`cv`、`pointer`、`reference`（左值或右值）、`extent`、`all_extents` 之一。除最后一种情况外，仅移除顶层/第一个类型修饰符。例如：`remove_extent<int[][5]>::type == int[5]`。
*   **std::decay<T>** 将 `T` 转换为一个可以按值存储的相关 `type`，模拟按值参数传递。例如，数组类型 `int[5]` 变为指针类型 `int*`，函数变为函数指针，`const` 和 `volatile` 被剥离，等等。稍后将展示一个可能的实现作为示例。
*   **std::make_signed** 和 **make_unsigned**。如果应用于整数类型 `T`，则 `type` 应分别为有符号或无符号整数类型，且满足 `sizeof(type) == sizeof(T)`。
*   **std::underlying_type**，仅针对 `enum` 类型定义，给出该 `enum` 的底层（整数）`type`。
*   **std::common_type<T...>** 具有一个所有类型 `T` 都可以隐式转换到的 `type`。
*   **std::conditional<B,T1,T2>** 如果 `constexpr B` 求值为 `true`，则 `type` 为 `T1`，否则 `type` 为 `T2`。

以下示例展示了如何使用 `std::conditional` 元函数实现 `std::decay` 变换特征。后者用于在类型层面形成 `if`-`else if`-`else` 结构：

```
using namespace std;
template struct my_decay {
private:
using U = remove_reference_t;
public:
using type = conditional_t, remove_extent_t*,
conditional_t, add_pointer_t,
remove_cv_t>>;
};
```



#### SFINAE 模板

SFINAE 是 *Substitution Failure Is Not An Error*（替换失败并非错误）的缩写，是 C++ 语言中的一条规则，规定模板特化失败不构成编译错误。以下两个模板是专门为利用这一原则的特定模板元编程模式而定义的：

*   **std::enable_if<B,T=void>** 具有 `type`（即 `T`），但仅当 `constexpr B` 求值为 `true` 时。否则，`type` 未定义。

*   **std::void_t<...>** 将任意类型序列映射到 `void` ![../images/417649_2_En_2_Chapter/417649_2_En_2_Figbf_HTML.gif](img/417649_2_En_2_Figbf_HTML.gif)。

接下来的小节中的示例将阐明这一点。

##### std::enable_if

我们的第一个示例展示了如何利用 *SFINAE*，使用 `enable_if` 有条件地从重载决议中添加或移除函数。在这种情况下，正是类型别名 `type` 的缺失导致了替换失败。对于第一个重载，我们显式引用了这个别名（因此必须添加 `typename`）；在第二个重载中，我们使用了更方便的模板别名 `enable_if_t`：

![../images/417649_2_En_2_Chapter/417649_2_En_2_Figbg_HTML.png](img/417649_2_En_2_Figbg_HTML.png)

随着自 C++17 起 `constexpr if` 语句被引入 C++ 语言，大多数 `std::enable_if` 结构都可以大大简化。例如，不必为之前的 `copy()` 函数提供两个重载，下面的实现使用单个函数，该函数在编译时使用 `constexpr if` 语句来选择高效的或基于元素的复制算法 ![../images/417649_2_En_2_Chapter/417649_2_En_2_Figbh_HTML.gif](img/417649_2_En_2_Figbh_HTML.gif)：

```
template
void copy(T(&from)[N], T(&to)[N])
{
if constexpr (std::is_trivially_copyable_v) {
std::memcpy(to, from, N * sizeof(T));
} else {
for (size_t i = 0; i < N; ++i) to[i] = from[i];
}
}
```

##### std::void_t ![../images/417649_2_En_2_Chapter/417649_2_En_2_Figbi_HTML.gif](img/417649_2_En_2_Figbi_HTML.gif)

看似微不足道的实用特性 `std::void_t` 将任意类型序列映射到 `void`。你可以将其与 SFINAE 原则一起使用，以验证表达式的有效性。例如，以下代码定义了一个 `has_value_type` 结构体，用于表示给定类型 `T` 是否具有名为 `value_type` 的成员：

![../images/417649_2_En_2_Chapter/417649_2_En_2_Figbj_HTML.png](img/417649_2_En_2_Figbj_HTML.png)

#### 函数调用特性 ![../images/417649_2_En_2_Chapter/417649_2_En_2_Figbk_HTML.gif](img/417649_2_En_2_Figbk_HTML.gif)

C++17 添加了一些与函数调用属性相关的特性：

*   **is_invocable<F,Args...>** / **is_nothrow_invocable<F,Args...>** 确定可调用对象 `F` 是否可以使用给定的参数类型进行调用（对于后者：不抛出异常）。

*   **is_invocable_r<R,F,A...>** / **is_nothrow_invocable_r<R,F,A...>** 类似于 `is_invocable` 特性，但额外检查此调用是否产生可转换为 `R` 的类型。

*   **invoke_result<F,Args...>** 有一个 `type` 成员，包含给定可调用对象在使用给定参数类型调用时的返回类型。

最后一个特性取代了 `std::result_of<F(Args...)>`，后者已在 C++17 中弃用，并将从 C++20 中移除。

#### 特性操作 ![../images/417649_2_En_2_Chapter/417649_2_En_2_Figbl_HTML.gif](img/417649_2_En_2_Figbl_HTML.gif)

零个或多个具有可转换为布尔值的 `value` 成员的类型特性（例如 `<type_traits>` 头文件中所有类型为 '`is_`' 和 '`has_`' 的特性）可以使用以下逻辑操作进行组合：

*   **std::conjunction** 对特性执行逻辑与操作。

*   **std::disjunction** 对特性执行逻辑或操作。

*   **std::negation** 对特性执行逻辑非操作。

`conjunction` 和 `disjunction` 都支持布尔表达式相对于 SFINAE 的短路求值等效行为。也就是说，合取项和析取项从左到右实例化，一旦确定了正确的 `value`，实例化就会停止，即使任何剩余的合取项或析取项本会导致替换失败。

### 类型操作 **<utility>**

#### std::declval

`std::declval<T>()` 的返回类型是 `T&&`；只有当 `T` 是 `void` 时，返回类型才是 `T`。此函数没有实现，因此对其求值是一个错误。它只能用于所谓的*非求值表达式*，即传递给 `decltype()`、`noexcept()`、`typeid()` 或 `sizeof()` 的表达式。此类表达式在编译时解释，从不求值。

你通常使用 `declval<T>()` 在非求值表达式中调用类型 `T` 对象的成员函数，而无需知道 `T` 存在哪些构造函数，通常与类型特性结合使用。如下例所示，即使 `T` 没有默认构造函数（这与 `T{}` 不同），`declval<T>()` 也能工作：

![../images/417649_2_En_2_Chapter/417649_2_En_2_Figbm_HTML.png](img/417649_2_En_2_Figbm_HTML.png)

#### std::as_const ![../images/417649_2_En_2_Chapter/417649_2_En_2_Figbn_HTML.gif](img/417649_2_En_2_Figbn_HTML.gif)

给定一个引用，`std::as_const()` 返回一个 `const` 引用。接受右值引用的重载已被删除，以防止使用右值引用调用 `as_const()`。

例如，在应用 Scott Meyer 的指南以避免在根据 `const` 性重载的类方法中出现代码重复时，此函数非常有用。它鼓励你像平常一样实现类方法的 `const` 版本，并通过转发到 `const` 版本来实现非 `const` 版本。我们也称此模式为 *to-const-and-back-again* 模式。以下是一个简单示例：

![../images/417649_2_En_2_Chapter/417649_2_En_2_Figbo_HTML.png](img/417649_2_En_2_Figbo_HTML.png)

## 通用工具

本节中的函数泛化了一个常见操作（分别是函数调用和获取对象地址），使得即使在应用于否则需要特殊语法（分别是成员函数指针和具有重载 `operator&()` 的类型）的边缘情况时，这些操作也能正确工作。因此，在编写函数模板时，这些函数也特别有用。

### std::invoke ![../images/417649_2_En_2_Chapter/417649_2_En_2_Figbp_HTML.gif](img/417649_2_En_2_Figbp_HTML.gif) **<functional>**

`std::invoke()` 使用给定的一组参数调用给定的可调用对象。可调用对象可以是自由函数、lambda 闭包、函数对象、对象上的方法等。与简单地调用 `f(args...)` 相比，`std::invoke(f, args...)` 的优势在于，即使 `f` 是成员函数指针（通常需要特殊语法），它也能工作。如下例所示：

![../images/417649_2_En_2_Chapter/417649_2_En_2_Figbq_HTML.png](img/417649_2_En_2_Figbq_HTML.png)



### std::addressof **<memory>**

通常，可以使用 `operator&` 获取对象的地址。然而，允许对象重载此运算符以赋予其不同的行为。虽然这种情况很少见，但如果某个对象确实重载了 `operator&`，则无法再（直接）使用该运算符来获取对象的真实地址。在这种情况下，你可以使用 `std::addressof()` 来获取内存中的真实地址。在泛型代码中，你也应该使用 `addressof()` 来获取未知类型对象的地址。

脚注 1   2   3   4

