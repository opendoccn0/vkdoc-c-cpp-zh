# 第 7 章 .NET 类的特性

**你**在整本书中一直在使用属性，并且在第 2 章中看到了一个事件的示例。本章将更详细地介绍属性和事件，还将讨论 C++/CLI 中运算符的一些独特特性，包括静态运算符以及转换运算符在 C++/CLI 与经典 C++ 中的工作方式。你还将学习关于强制转换和类型转换的知识。

## 属性

正如你在第 2 章中看到的，在面向对象编程中，属性捕获了对象的“拥有”关系。对于类的使用者来说，属性看起来很像字段。它们表示可以被读取和/或写入的值。你可以在类内部以及类外部（如果它们是公有的）使用它们。使用它们有一种特殊的语法，使它们看起来像字段，但对这些“字段”的操作会调用你定义的访问器（`get` 和 `set`）方法。属性完全封装了底层数据，无论它是一个简单的字段还是更复杂的东西，这意味着你可以自由地更改底层字段的表示形式，而不会影响类的使用者。假设我们要声明一些在元素周期表中可能找到的典型属性。清单 7-1 展示了如何操作。

### 清单 7-1. 声明属性

```cpp
// declaring_properties.cpp

using namespace System;

value class ElementType

{

public:

property unsigned int AtomicNumber;

property double AtomicWeight;

property String^ Name;

property String^ Symbol;

};
```

```cpp
int main()

{

ElementType oxygen;

oxygen.AtomicNumber = 8;

oxygen.AtomicWeight = 15.9994;

oxygen.Name = "Oxygen";

oxygen.Symbol = "O";

Console::WriteLine("Element: {0} Symbol: {1}", oxygen.Name, oxygen.Symbol);

Console::WriteLine("Atomic Number: {0} Atomic Weight: {1}", oxygen.AtomicNumber, oxygen.AtomicWeight);

}
```

清单 7-1 的输出如下：

```
Element: Oxygen Symbol: O

Atomic Number: 8 Atomic Weight: 15.9994
```

如你所见，通过在成员访问表达式中使用其名称来调用属性。你不需要显式调用 `get` 和 `set`；每当代码指定一个要么检索值（例如，在表达式或函数参数中使用属性）要么设置值（当属性用作左值时）的构造时，它们会被自动调用。

涉及属性的表达式不能链式调用。也就是说，一个属性不能同时是左值和右值。因此，像这样的代码是行不通的：`a = oxygen.AtomicNumber = 8; // 错误`

在这个例子中，我们使用了声明属性的简写语法，该语法直接映射到一个字段，并具有简单的 `get` 和 `set` 方法。对于这样的属性，会自动创建一个字段以及默认的 `get` 和 `set` 方法。这样的字段不打算以任何方式访问，只能通过属性访问。如果你使用这种语法，以后可以将其更改为完整形式的语法（例如，为属性的底层数据提供替代实现，或者向 `get` 和 `set` 方法添加一些自定义代码），而无需更改该属性对类型外部使用者的接口。在清单 7-2 中，我们将 `AtomicWeight` 属性从一个简单的 `double` 值更改为一个基于同位素丰度和同位素数量的计算值。一旦计算出该值，就会使用存储的结果。`set` 方法只是像往常一样设置值，如果从元素周期表中查找信息，可能会用到它。

### 清单 7-2. 计算属性值

```cpp
// periodic_table.cpp

using namespace System;

using namespace System::Collections::Generic;
```

```cpp
value class Isotope

{

public:

property double Mass;

property unsigned int AtomicNumber;

};

value class ElementType

{

List<Isotope>^ isotopes;

List<double>^ isotope_abundance;

double atomicWeight;

public:

property unsigned int AtomicNumber;

property String^ Name;

property String^ Symbol;

property double AtomicWeight

{

double get()

{

// 检查原子量是否已经计算过。

if (atomicWeight == 0.0)

{

if (isotopes->Count == 0)

return 0.0;

for (int i = 0; i < isotopes->Count; i++)

{

atomicWeight += isotopes[i].Mass * isotope_abundance[i];

}

}

return atomicWeight;

}

void set(double value)

{

// 如果查找原子量而不是计算它时使用

atomicWeight = value;

}

}

// 其他属性与之前相同

};
```

你可以看到，创建一个简单属性并不像直接将字段暴露给类的使用者。如果你直接暴露一个字段，以后当字段的实现发生变化时，你会遇到问题。使用简单属性，你以后总是可以自己定义 `get` 和 `set` 方法，并根据需要更改属性的后备存储，同时保留属性向其他使用者呈现的接口。

在显式定义 `get` 和 `set` 时，`set` 方法必须返回 `void`，`get` 方法必须返回属性的类型。`get` 的参数列表必须为 `void`，`set` 的参数列表必须是属性的类型。

属性不必映射到字段的值。例如，你可以从类中删除 `atomicWeight` 字段，并在每次调用 `get` 时简单地计算该值。那么 `set` 方法就必须被删除。不过，这没问题，因为如果只定义了 `get` 方法，属性可以被检索但不能被设置。

随着这些方法变得更加复杂，你会希望将它们移出类声明。在类主体外部定义属性的 `get` 和 `set` 方法时，使用类名和属性名作为限定符，如清单 7-3 所示。

### 清单 7-3. 在类外部定义属性访问器

```cpp
value class ElementType

{

public:

property double AtomicWeight

{

double get();

}

};

double ElementType::AtomicWeight::get()

{

// 与之前相同的实现

}
```

实际上，当你需要引用方法名称时（例如，当你将委托分配给 `get` 或 `set` 方法时），就会使用这种表示法来引用属性访问器；你在限定名称中使用属性的名称，如清单 7-4 所示。

### 清单 7-4. 将委托与属性访问器一起使用

```cpp
// property_accessor_delegate.cpp

using namespace System;

delegate double ValueAccessor();

value class ElementType

{

public:

property double AtomicWeight;

};
```

```cpp
int main()

{

ElementType oxygen;

oxygen.AtomicWeight = 15.9994;

ValueAccessor^ get_method = gcnew ValueAccessor(oxygen, &ElementType::AtomicWeight::get);

Console::WriteLine("{0}", get_method->Invoke());

}
```

假设我们还想在 `Element` 类中添加一些静态属性。实际上，我们想创建一个具有静态数组属性的周期表类。静态属性并没有什么特别之处；所有适用于静态方法和字段的规则同样适用。静态属性旨在用于类型的属性，而非特定实例的属性。清单 7-5 是这方面的首次尝试。

### 清单 7-5. 尝试定义静态属性

```cpp
// property_static.cpp

value class ElementType

{

public:

// 元素周期表

static property array<ElementType>^ PeriodicTable; static ElementType()

{

PeriodicTable = gcnew array<ElementType>(120);

// 初始化每个元素及其属性。

}

};
```

这很好，但如果我们以后想将实现从数组更改为 `List` 或 `Hashtable`，可能需要重写使用该属性的代码。实现类似集合属性的更好方法是使用*向量属性*，也称为*索引属性*。

## 使用索引属性

C++/CLI 允许一种特殊类型的属性，使属性能够像数组一样工作。您还可以使用索引属性在对象上提供数组索引，这相当于为您的类型定义数组间接运算符（`operator[]`）。

要使属性支持索引语法，请在属性声明中使用方括号。在方括号内，放入您将用作索引的类型。您可以在任何类型上进行索引。清单 7-6 展示了一个名为`ordinal`的简单索引属性。请注意，索引的类型出现在方括号内，并且该索引用作`get`和`set`方法的第一个参数。

### 清单 7-6. `使用索引属性`

```cpp
// properties_indexed1.cpp

using namespace System;

ref class Numbers
{
    array<String^>^ ordinals;

public:
    Numbers()
    {
        ordinals = gcnew array<String^> { "zero", "one", "two", "three" };
    }

    property String^ ordinal[unsigned int]
    {
        String^ get(unsigned int index)
        {
            return ordinals[index];
        }

        void set(unsigned int index, String^ value)
        {
            ordinals[index] = value;
        }
    }
};

int main()
{
    Numbers^ nums = gcnew Numbers();

    // 使用索引器访问属性值
    // 以 unsigned int 作为索引。
    Console::WriteLine( nums->ordinal[0] );
}
```

以下是清单 7-6 的输出：

```
zero
```

您还可以通过将属性命名为`default`来定义默认索引属性，这使得索引可以直接用于对象实例（参见清单 7-7）。无论您是使用句柄还是使用栈语义声明的变量访问默认索引属性，都可以直接使用数组间接运算符。

### 清单 7-7. `使用默认属性`

```cpp
// properties_indexed2.cpp

using namespace System;

ref class Numbers
{
    array<String^>^ ordinals;

public:
    Numbers()
    {
        ordinals = gcnew array<String^> { "zero", "one", "two", "three" };
    }

    property String^ default[unsigned int]
    {
        String^ get(unsigned int index)
        {
            return ordinals[index];
        }

        void set(unsigned int index, String^ value)
        {
            ordinals[index] = value;
        }
    }
};

int main()
{
    Numbers nums;

    // 直接在实例上使用数组索引运算符访问属性。
    Console::WriteLine( nums[0] );

    // 如果使用句柄，仍然可以使用数组语法。
    Numbers^ nums2 = gcnew Numbers();
    Console::WriteLine( nums2[1] );

    // 您也可以使用名称 "default" 并像命名属性一样访问。
    Console::WriteLine( nums.default[2] );
    Console::WriteLine( nums2->default[3] );
}
```

清单 7-7 的输出如下：

```
zero
one
two
three
```

清单 7-8 展示了一个类，该类具有一个索引属性，其后备存储是一个集合类。`PeriodicTable`类上的索引属性调用了.NET上的默认索引属性框架集合类，`Hashtable`（此处通过接口`IDictionary`访问）。`ElementType`类现在重写了`Object`上的`ToString`方法，以允许自定义输出。

第 8 章将讨论`override`关键字。

### 清单 7-8. `使用集合作为属性的后备存储`

```cpp
// periodic_table.cpp

using namespace System;
using namespace System::Collections;

value class ElementType
{
public:
    property unsigned int AtomicNumber;
    property double AtomicWeight;
    property String^ Name;
    property String^ Symbol;

    // 不能使用初始化列表语法来初始化属性。
    ElementType(String^ name, String^ symbol,
                double a, double n)
    {
        AtomicNumber = n;
        AtomicWeight = a;
        Name = name;
        Symbol = symbol;
    }

    // 重写 ToString 方法（你将在下一章了解更多关于 override
    // 关键字的内容）。
    virtual String^ ToString() override
    {
        return String::Format(
            "Element {0} Symbol {1} Atomic Number {2} Atomic Weight {3}",
            Name, Symbol, AtomicNumber, AtomicWeight);
    }
};

ref class PeriodicTable
{
private:
    Hashtable^ table;

public:
    PeriodicTable()
    {
        table = gcnew Hashtable();
        ElementType element("Hydrogen", "H", 1.0079, 1);

        // 使用键和值添加到 Hashtable。
        table->Add(element.Name, element);
        // 添加其他元素...
    }

    property ElementType default[String^]
    {
        ElementType get(String^ key)
        {
            return safe_cast<ElementType>( table[key] );
        }
    }
};

int main()
{
    PeriodicTable^ table = gcnew PeriodicTable();

    // 使用索引属性获取元素并打印它。
    Console::WriteLine( table["Hydrogen"] );
}
```

清单 7-8 的输出如下所示：

```
Element Hydrogen Symbol H Atomic Number 1 Atomic Weight 1.0079
```

现在假设我们要实现一个同位素表，正如第 2 章中所设想的那样。同位素是同一元素的不同版本，因此同位素和元素之间存在多对一的关系。同位素通过一个数字（即同位素编号）来区分，该数字等于质子数加上中子数。质子数决定了元素的类型，而同一元素的不同同位素仅在中子数上有所不同。

在清单 7-9 中，使用了一个哈希表来存储各种同位素。键基于元素类型和同位素编号，这唯一地标识了同位素。例如，对于碳-14，键是“C14”。由于在索引属性中可以有多个由逗号分隔的索引变量，我们可以通过元素名称和同位素编号来查找同位素，如清单 7-9 中的`ElementIsotope`属性所示。该键是通过附加元素符号和同位素编号（即索引属性的参数）计算得出的。

### 清单 7-9. `使用多个索引`

```cpp
// isotope_table.cpp

using namespace System;
using namespace System::Collections::Generic;

value class Isotope
{
public:
    property unsigned int IsotopeNumber;
    property unsigned int AtomicNumber;
};

ref class IsotopeTable
{
private:
    Dictionary<String^, Isotope>^ isotopeTable;

public:
    IsotopeTable()
    {
        isotopeTable = gcnew Dictionary<String^, Isotope>();

        // 添加元素及其同位素...
        // 假设已包含元素的附加代码。
        for each (ElementType element in PeriodicTable::Elements)
        {
            // 将每个同位素添加到同位素表中。
            for each (Isotope isotope in element.Isotopes)
            {
                isotopeTable->Add(element.Name + isotope.IsotopeNumber, isotope);
            }
        }
    }

    // 传入元素符号和同位素编号，例如，对于碳-14，传入 "C" 和 14。
    property Isotope ElementIsotope[String^, int ]
    {
        Isotope get(String^ key, int isotopeNumber)
        {
            key = key + isotopeNumber.ToString();
            return isotopeTable[key];
        }
    }
};
```

## 在许多这些示例中，我们省略了 `set` 访问器以使属性成为只读属性。对于只写属性，你可以做相反的操作（参见清单 7-10）。你还可以使用访问控制来单独设置 `set` 和 `get` 方法的访问权限。回顾第 2 章中的 `Atom` 类以及派生类 `RadioactiveAtom`，使用访问控制说明符 `protected` 来限制对 `AtomicNumber` 属性的设置仅限于该类及其派生类是有意义的。这样，放射性原子可以更改原子序数以处理衰变事件，但 `Atom` 类的使用者不能以其他方式更改原子序数。

### 清单 7-10. 定义只写属性

```
ref class Atom
{
    unsigned int atomic_number;

public:
    property unsigned int IsotopeNumber;

    property unsigned int AtomicNumber
    {
        // 任何人都可以获取原子序数。
        public: unsigned int get()
        {
            return atomic_number;
        }

        // 只有派生类（例如 RadioactiveAtom）
        // 才能更改原子序数。
        protected: void set(unsigned int n)
        {
            atomic_number = n;
        }
    }
};

ref class RadioactiveAtom : Atom
{
    // 其他内容

184

public:
    void AlphaDecay()
    {
        AtomicNumber -= 2;
        IsotopeNumber -= 4;
    }
};
```

`AlphaDecay` 是一个表示原子衰变的函数，以 α 粒子的形式释放两个质子和两个中子。这会改变原子序数和同位素编号，这些值会被更新。正如你所记得的，放射性原子中的衰变事件是使用委托和事件来建模的。委托或事件用于调用指定的衰变方法。下一节将更详细地介绍委托和事件。

## 委托和事件

委托可以被视为托管世界中的函数指针。作为一名 C++ 程序员，你可能经常使用 `typedef` 来隐藏声明和使用函数指针时语法的一些复杂性。委托是一个对象，它指定要在特定对象（如果函数是实例方法）或类（如果函数是静态方法）上调用的函数，或者是一个全局函数。委托本身不是函数；它仅仅表示要调用的函数的地址，以及（如果适用）要调用其方法的特定对象。

委托是强类型的，因为参数类型和返回类型是委托类型的一部分。一个委托变量只能被赋值给一个与委托签名匹配的函数。委托不能用于指定一组重载函数。它们只能用于指定具有特定参数的特定函数原型。

你在第 2 章中看到了如何声明和使用一个简单的委托。委托实际上是 .NET Framework 类 `System::MulticastDelegate` 的实例。“multicast”这个名称暗示当调用一个委托时，可能会调用多个函数。事实确实如此。委托在其调用列表中维护一个内部函数列表，并且每次调用 `Invoke` 方法时，该列表上的所有函数都会被调用。你使用 `+=` 运算符向调用列表添加函数，使用 `-=` 运算符从中移除函数。你也可以使用 `()` 运算符隐式调用 `Invoke` 方法，如清单 7-11 所示。

### 清单 7-11. 使用委托

```
// delegate_operators.cpp

using namespace System;

delegate void MyDelegate();

ref class R
{
public:

185

    void f() { Console::WriteLine("R::f"); }
    void g() { Console::WriteLine("R::g"); }
};

int main()
{
    MyDelegate^ d;
    R^ r = gcnew R();
    d += gcnew MyDelegate(r, &R::f);
    d += gcnew MyDelegate(r, &R::g);
    d->Invoke();
    d -= gcnew MyDelegate(r, &R::g);

    // 使用 operator() 代替调用 Invoke。
    d();
}
```

清单 7-11 的输出如下所示：

```
R::f
R::g
R::f
```

当你使用 `-=` 运算符时，不必担心你传递的是一个新创建的委托给 `-=` 运算符。这看起来似乎有悖常理，因为你实际上是在删除某些东西，而不是创建新的东西。`-=` 运算符会将右侧委托的调用列表与你要从中移除委托的调用列表进行比较，并从列表中移除匹配的函数（或多个函数）。

假设我们调用的函数有返回值。

```
delegate String^ MyDelegate();
```

你会发现下面这行代码

```
d += gcnew MyDelegate(r, &R::f);
```

会触发一个编译器警告：

```
warning C4358: '+=': return type of combined delegates is not 'void'; returned value is undefined
```

问题在于，如果调用了多个函数，每个函数都返回不同的值，我们如何知道哪个函数的返回值会从委托中返回？其他函数的返回值又会怎样？在 CLR 中，实际的返回值是

186

最后一个被调用的委托的返回值。然而，依赖哪个函数是最后一个被调用的并不明智，因为这取决于具体实现。`Invoke` 函数过于简单，无法处理这种情况。我们需要做的是获取调用列表并遍历它，调用每个目标函数并分别检查其返回值，如清单 7-12 所示。为了避免该警告，我们可以使用 `Combine` 和 `Remove` 方法，而不是运算符。

### 清单 7-12. 遍历调用列表

```
// delegate_invocation_list.cpp

using namespace System;

delegate String^ MyDelegate();

ref class R
{
public:
    String^ f() { return "R::f"; }
    String^ g() { return "R::g"; }
    String^ h() { return "R::h"; }
};

int main()
{
    MyDelegate^ d;
    R^ r = gcnew R();
    d = gcnew MyDelegate(r, &R::f);

    // 将返回值强制转换为这个特定的委托类型。
    // 注意：C 风格的强制转换会求值为 safe_cast。
    d = (MyDelegate^) d->Combine(d, gcnew MyDelegate(r, &R::g));
    d = (MyDelegate^) d->Combine(d, gcnew MyDelegate(r, &R::h));
    String^ s = d->Invoke();
    Console::WriteLine("Return value was {0}", s);
    d = (MyDelegate^) d->Remove(d, gcnew MyDelegate(r, &R::g));
    s = d->Invoke();
    Console::WriteLine("Return value was {0}", s);
    for each (MyDelegate^ del in d->GetInvocationList())
    {
        s = del->Invoke();
        Console::WriteLine("Return value was {0}", s);
    }
}
```

187

以下是清单 7-12 的输出：

```
Return value was R::h
Return value was R::h
Return value was R::f
Return value was R::h
```

输出向我们展示了，实际上，最后添加的函数的值会被返回。但由于这是由实现定义的，我们应该注意警告，并始终对这些委托手动遍历调用列表。

如果通过委托调用的函数可能抛出异常，使用 `GetInvocationList` 也很有用。如果一个委托函数抛出异常，其他目标函数可能永远不会执行。手动遍历调用列表使您能够将每次调用包装在 `try/catch` 块中，从而让您对调用的函数有更多的控制。

清单 7-13 演示了这种技术。

### 清单 7-13. 手动遍历调用列表

```
// delegate_with_exceptions.cpp

using namespace System;

delegate String^ MyDelegate();

ref class R
{
public:
    String^ f() { throw gcnew Exception(); return "R::f"; }
    String^ g() { return "R::g"; }
    String^ h() { return "R::h"; }
};

int main()
{
    MyDelegate^ d;
    R^ r = gcnew R();
    d = gcnew MyDelegate(r, &R::f);
    d = safe_cast<MyDelegate^>(d->Combine(d, gcnew MyDelegate(r, &R::g)));
    d = safe_cast<MyDelegate^>(d->Combine(d, gcnew MyDelegate(r, &R::h)));
    for each (MyDelegate^ del in d->GetInvocationList())
    {

188

        try
        {
```

String^ s = del->Invoke();

Console::WriteLine("Return value was {0}", s);

}

catch(Exception^)

{

// 处理异常。

}

}

}

```

清单 7-13 的输出如下所示：

```
Return value was R::g

Return value was R::h
```

如果没有 `try/catch`，`g` 和 `h` 将永远不会被调用。

## 异步委托

如果您通过委托调用的函数需要很长时间才能执行完毕，您可能希望您的代码在调用函数于另一个线程上异步执行的同时执行其他工作。.NET Framework 支持异步调用委托，它使用一个工作线程来调用委托指示的函数，并允许发起线程继续执行其他工作。不要使用 `Invoke` 方法，而是使用 `BeginInvoke` 方法来发起函数调用，然后在代码稍后的位置调用 `EndInvoke` 来检索结果。可以使用多种设计模式。如果您只是有少量其他任务要完成，您可以执行这些任务，然后直接调用 `EndInvoke` 等待结果。当在工作线程完成其工作之前调用 `EndInvoke` 时，主线程上的执行将会阻塞，等待函数完成。您也可以轮询辅助线程，使您能够继续工作并持续检查辅助线程，直到它完成。另一种设计模式允许您设置一个回调函数，该函数在委托调用的函数完成时被调用。

`BeginInvoke` 具有由委托声明决定的签名。`BeginInvoke` 具有与通常的 `Invoke` 函数相同的参数，外加两个额外的参数：第一个是 `AsyncCallback` 类，第二个是委托。`EndInvoke` 只有一个类型为 `IAsyncResult` 的参数。因此，例如，如果您有一个像这样的委托：`delegate void MyDelegate(R^ r);`

那么调用方法具有以下签名：

```cpp
AsyncResult^ BeginInvoke(R^, AsyncCallback^, MyDelegate^ ); void EndInvoke(IAsyncResult^);
```

**189**

`AsyncCallback` 和 `AsyncResult` 类以及相关的接口 `IAsyncResult` 提供了实现这些设计所需的方法，例如提供一种检查函数是否已完成的方法。`BeginInvoke` 函数返回一个类型为 `AsyncResult` 的对象。清单 7-14 展示了一个示例。

**清单 7-14.** *检查函数完成情况*

```cpp
// async_delegates.cpp

using namespace System;

using namespace System::Threading;

ref class R

{

public:

property String^ Value;

R(String^ s) { Value = s; }

};

delegate void QueryFunc(String^, R^);

ref class Document

{

IAsyncResult^ result;

R^ m_r;

public:

Document(String^ s) { m_r = gcnew R(s); }

// 查询数据库。

void Query(String^ queryString, R^ r)

{

// 执行一个长时间查询。

r->Value = "New Value";

}

void InitiateQuery(String^ queryString)

{

QueryFunc^ qf = gcnew QueryFunc(this, &Document::Query); Console::WriteLine(m_r->Value);

result = qf->BeginInvoke(queryString, m_r,

gcnew AsyncCallback(this, &Document::ProcessResult), qf);

}

**190**

bool IsQueryCompleted()

{

return result->IsCompleted;

}

// 当异步调用完成时，会调用此函数。

void ProcessResult(IAsyncResult^ result)

{

// 检索委托。

QueryFunc^ caller = (QueryFunc^) result->AsyncState;

// 取回数据（填充 DataSet 参数）。

caller->EndInvoke(result);

Console::WriteLine(m_r->Value);

}

void UseData()

{

// 执行某些操作...

}

};

int main()

{

Document doc("Old Value");

doc.InitiateQuery("SELECT * FROM Plants WHERE Plant.Genus = 'Lycopersicon'");

// 在查询执行期间执行其他工作。

// 轮询完成情况。

while (! doc.IsQueryCompleted() )

{

Thread::Sleep(100);

}

// 使用数据进行工作。

doc.UseData();

}
```

以下是清单 7-14 的输出：

```
Old Value

New Value
```

**191**

## 事件

事件驱动编程在包含图形用户界面的应用程序中很常见，包括 Windows 和 Web 应用程序。用户操作（例如点击按钮）会导致程序内引发事件，并且可以编写代码来响应这些事件。事件也可以由其他程序或操作系统引发。在 C++/CLI 中，有许多抽象机制有助于实现事件驱动编程。C++/CLI 事件被定义为托管类型的成员。C++/CLI 中的事件必须定义为托管类型的成员。在类中定义事件的想法是，当这些事件被引发时，关联一个（或多个）将被调用的方法。在实际层面上，事件是通过调用特定方法来触发的，尽管那些对处理事件感兴趣的人通常看不到引发事件的代码。此时，任何已附加到该事件的事件处理程序都会被调用来响应事件。

如果你要编写事件驱动的 GUI 应用程序，事件是主要支柱，因为每次鼠标移动或用户敲击键盘时，都会发生一个事件——即使你的应用程序不处理它。如果你使用 Microsoft 基础类库 (MFC)，你会了解消息映射。C++/CLI 中的事件是一种语言特性，它在语言中内置了事件与处理这些事件的函数之间的映射概念。上下文相关的关键字 `event` 用于在托管类型中声明事件。与属性类似，声明有简单形式和更复杂的形式。你在第 2 章中看到了简单形式。提醒一下，简单形式的声明如下所示：

`event EventHandler^ anEvent;`

与属性声明的更复杂形式类似，事件声明的更复杂形式允许你定义自己的方法来添加和移除事件处理程序，以及引发事件（参见清单 7-15）。`add` 和 `remove` 的参数必须与事件的声明类型匹配。

**清单 7-15.** *为事件处理程序自定义方法*
`event EventHandler^ Start`
{
    `void add(EventHandler^ handler)`
    `{ /* 将事件处理程序添加到调用列表的代码 */ }`
    `void remove(EventHandler^ handler)`
    `{ /* 从调用列表中移除事件处理程序的代码 */ }`
    `void raise(Object^ sender, EventArgs^ args)`
    `{ /* 触发事件的代码 */ }`
}

让我们看看清单 7-16。在这段代码中，我们创建了一个名为 `Events` 的托管类，它声明了两个事件：`Start` 和 `Exit`。使用了在 .NET Framework System 命名空间中定义的类型 `EventHandler`。还有许多派生自 `EventHandler` 的类型也可以使用。事实上，任何委托类型都可以使用。这两个事件都可以通过调用类上的方法 `RaiseStartEvent` 或 `RaiseExitEvent` 来触发，这些方法又通过简单地将事件名称用作带有适当参数的函数调用来调用事件。适当的参数由用作事件类型的委托类型决定，在本例中是 `System::EventHandler`，它接受一个 `Object` 和 `System::EventArgs` 参数。

**192**

**清单 7-16.** *声明事件和事件处理程序*

```cpp
// events.cpp

using namespace System;
using namespace System::Threading;

ref class Events
{
public:
    event EventHandler^ Start;
    event EventHandler^ Exit;

// 从类外部引发事件的函数调用。
    void RaiseStartEvent()
    {
        Start(this, gcnew EventArgs());
    }

void RaiseExitEvent()
    {
        Exit(this, gcnew EventArgs());
    }
```

## 基础事件处理示例

首先来看一个基础的C++/CLI事件处理示例。`Events`类定义了两个事件`Start`和`Exit`，以及对应的触发方法。

```cpp
// Start 事件的事件处理程序
    void OnStart(Object^ sender, EventArgs^ args)
    {
        Console::WriteLine("Starting");
    }

// Exit 事件的事件处理程序
    void OnExit(Object^ sender, EventArgs^ args)
    {
        Console::WriteLine("Exiting");
    }
};

void f(Events^ e)
{
    // 引发此函数启动的事件。
    e->RaiseStartEvent();
    Console::WriteLine("Doing something.");
    // 引发此函数退出的事件。
    e->RaiseExitEvent();
}

int main()
{
    Events^ events = gcnew Events();

    // 为 Start 和 Exit 添加事件处理程序。
    events->Start += gcnew EventHandler(events, &Events::OnStart);
    events->Exit += gcnew EventHandler(events, &Events::OnExit);
    f(events);

    // 移除事件处理程序。
    events->Start -= gcnew EventHandler(events, &Events::OnStart);
    events->Exit -= gcnew EventHandler(events, &Events::OnExit);
}
```

这段代码之所以能工作，是因为对于普通事件属性而言，编译器会自动生成用于添加、移除事件处理程序以及引发事件的方法。此外，还会创建一个基础委托。如果仅使用“普通”事件，你完全可以应对大多数情况，因为通常`add`、`remove`和`raise`方法正是你所需要的。然而，如果你的应用程序需要对添加或移除事件处理程序，或引发事件进行特殊处理，你可以超越这些默认方法，自行定义。清单7-17重写了这段代码，定义了自定义的`add`、`remove`和`raise`方法。在此例中，我们通过向控制台写入信息来跟踪操作过程。

如果你自行编写`add`和`remove`访问器，应注意确保线程安全。默认的`add`和`remove`访问器会锁定包含对象（即`this`指针），这意味着任何其他线程试图访问同一对象上的这些方法时都将被锁定。你可以使用`msclr`命名空间中提供的`lock`模板（包含`#include msclr\lock.h`即可使用）来实现这一点。锁定`add`和`remove`访问器可以防止用于跟踪事件触发时需调用函数的列表被破坏。锁定`raise`方法则不是一个好主意，因为从事件处理程序中调用的代码可能会导致事件再次被调用，从而引发死锁。

## 清单 7-17. 自定义 add、remove 和 raise

```cpp
// events_custom.cpp

#include <msclr\lock.h>

using namespace System;
using namespace msclr;

ref class Events
{
public:
    // 用于事件的基础委托
    EventHandler^ _start, ^ _exit;

    event EventHandler^ Start
    {
        // 使用 += 运算符将函数添加到（多播）委托中。
        void add(EventHandler^ handler)
        {
            lock lockEvent(this);
            Console::WriteLine(" 正在添加 Start 事件处理程序。 ");
            _start += handler;
        }

        void remove(EventHandler^ handler)
        {
            lock lockEvent(this);
            Console::WriteLine(" 正在移除 Start 事件处理程序。 ");
            _start -= handler;
        }

    protected:
        // 如果基础委托非空，则使用给定的事件参数引发事件。
        void raise(Object^ sender, EventArgs^ args)
        {
            Console::WriteLine(" 正在触发 Start 事件。 ");
            if (_start)
                _start->Invoke(sender, args);
        }
    }

    event EventHandler^ Exit
    {
        void add(EventHandler^ handler)
        {
            lock lockEvent(this);
            Console::WriteLine(" 正在添加 Exit 事件处理程序。 ");
            _exit += handler;
        }

        void remove(EventHandler^ handler)
        {
            lock lockEvent(this);
            Console::WriteLine(" 正在移除 Exit 事件处理程序。 ");
            _exit -= handler;
        }

        void raise(Object^ sender, EventArgs^ args)
        {
            Console::WriteLine(" 正在触发 Exit 事件。 ");
            if (_exit)
                _exit->Invoke(sender, args);
        }
    }

    // 从类外部调用以引发事件的函数。
    void RaiseStartEvent()
    {
        Start(this, gcnew EventArgs());
    }

    void RaiseExitEvent()
    {
        Exit(this, gcnew EventArgs());
    }

    // Start 事件的事件处理程序
    void OnStart(Object^ sender, EventArgs^ args)
    {
        Console::WriteLine("正在启动");
    }

    // Exit 事件的事件处理程序
    void OnExit(Object^ sender, EventArgs^ args)
    {
        Console::WriteLine("正在退出");
    }
};

void f(Events^ e)
{
    // 引发此函数启动的事件。
    e->RaiseStartEvent();
    Console::WriteLine("正在执行某些操作。");
    // 引发此函数退出的事件。
    e->RaiseExitEvent();
}

int main()
{
    Events^ events = gcnew Events();

    // 为 Start 和 Exit 添加事件处理程序。
    events->Start += gcnew EventHandler(events, &Events::OnStart);
    events->Exit += gcnew EventHandler(events, &Events::OnExit);
    f(events);

    // 移除事件处理程序。
    events->Start -= gcnew EventHandler(events, &Events::OnStart);
    events->Exit -= gcnew EventHandler(events, &Events::OnExit);
}
```

清单7-17的输出如下：
```
添加 Start 事件处理程序。
添加 Exit 事件处理程序。
触发 Start 事件。
启动中
正在执行操作。
触发 Exit 事件。
退出中
移除 Start 事件处理程序。
移除 Exit 事件处理程序。
```
锁对象在其使用的方法末尾超出作用域时，将释放其锁。

我们使用了框架提供的`EventHandler`和`EventArgs`类，尽管实际上任何委托都可以替代此模式中的事件类型。清单7-18是一个使用与`System::EventHandler`类无关的委托的示例。可以看到，前面的示例大部分仍然适用，但事件的参数由委托类型`EventProcessor`的参数决定。差异以粗体标出。

## 清单 7-18. 使用与 System::EventHandler 无关的委托

```cpp
// events_custom2.cpp

#include <msclr\lock.h>

using namespace System;
using namespace msclr;

delegate void EventProcessor(String^ eventString);

ref class Events
{
public:
    // 用于事件的基础委托
    EventProcessor^ _start, ^ _exit;

    event EventProcessor^ Start
    {
        void add(EventProcessor^ handler)
        {
            lock lockEvents(this);
            Console::WriteLine(" 添加 Start 事件处理程序。 ");
            _start += handler;
        }

        void remove(EventProcessor^ handler)
        {
            lock lockEvents(this);
            Console::WriteLine(" 移除 Start 事件处理程序。 ");
            _start -= handler;
        }

    protected:
        // ... (此处省略了原文未提供的部分代码)
    }
    // ... (其他代码未提供)
};
```

```markdown
## 事件处理示例

```cpp
void raise(String^ eventString)
{
    Console::WriteLine(" 触发 Start 事件。 ");
    if (_start)
        _start->Invoke(eventString);
}
```

事件 `EventProcessor^ Exit`
{
    void add(EventProcessor^ handler)
    {
        lock lockEvents(this);
        Console::WriteLine(" 添加 Exit 事件处理程序。 ");
        _exit += handler;
    }
    void remove(EventProcessor^ handler)
    {
        lock lockEvents(this);
        Console::WriteLine(" 移除 Exit 事件处理程序。 ");
        _exit -= handler;
    }
    void raise(String^ eventString)
    {
        Console::WriteLine(" 触发 Exit 事件。 ");
        if (_exit)
            _exit->Invoke(eventString);
    }
}

// 从类外部触发事件的函数调用
void RaiseStartEvent(String^ eventString)
{
    Start(eventString);
}

void RaiseExitEvent(String^ eventString)
{
    Exit(eventString);
}

// Start 事件的事件处理程序
void OnStart(String^ eventString)
{
    Console::WriteLine("启动中: " + eventString);
}

// Exit 事件的事件处理程序
void OnExit(String^ eventString)
{
    Console::WriteLine("退出中: " + eventString);
}

void f(Events^ e)
{
    // 触发此函数启动的事件。
    e->RaiseStartEvent("Start 事件已发生！");
    Console::WriteLine("正在执行操作。");
    // 触发此函数退出的事件。
    e->RaiseExitEvent("Exit 事件已发生。");
}

int main()
{
    Events^ events = gcnew Events();
    // 为 Start 和 Exit 添加事件处理程序。
    events->Start += gcnew EventProcessor(events, &Events::OnStart);
    events->Exit += gcnew EventProcessor(events, &Events::OnExit);
    f(events);
    // 移除事件处理程序。
    events->Start -= gcnew EventProcessor(events, &Events::OnStart);
    events->Exit -= gcnew EventProcessor(events, &Events::OnExit);
}
```

清单 7-18 的输出如下所示：

添加 Start 事件处理程序。
添加 Exit 事件处理程序。
触发 Start 事件。
启动中: Start 事件已发生！
正在执行操作。
触发 Exit 事件。
退出中: Exit 事件已发生。
移除 Start 事件处理程序。
移除 Exit 事件处理程序。

创建委托的表达式（`main` 方法中的 `gcnew` 表达式）保持不变，但整个过程中使用的是自定义委托的参数，而不是 `System::EventHandler` 的参数。然而，`EventHandler` 类非常通用，并且由于它包含一个足够灵活以满足大多数用途的 `EventArgs` 参数，因此通常使用框架提供的这些类。

## 事件接收器和发送器

事件通常由与接收或处理事件的对象不同的对象触发。

可以传入参与生成事件的对象的句柄。`EventHandler` 类的设计反映了这一点，包含了 `sender` 参数。

清单 7-19 是对前一个清单中代码的简化，但它说明了更常见的发送器和接收器类分离的情况。

**清单 7-19.** 使用分离的发送器和接收器类

```cpp
// sender_receiver.cpp
using namespace System;

// 此类生成事件。
ref class EventSender
{
public:
    event EventHandler^ MyEvent;
    void Fire(EventArgs^ args)
    {
        // 触发此函数启动的事件。
        MyEvent(this, args);
    }
};

// 此类将处理事件。
ref class EventReceiver
{
public:
    // Start 事件的事件处理程序
    void OnMyEvent(Object^ sender, EventArgs^ args)
    {
        Console::WriteLine("我的事件");
    }
    void SetUpToReceive(EventSender^ sender)
    {
        // 添加事件处理程序。
        sender->MyEvent += gcnew EventHandler(this, &EventReceiver::OnMyEvent);
    }
};

int main()
{
    EventReceiver^ receiver = gcnew EventReceiver();
    EventSender^ sender = gcnew EventSender();
    // 配置接收器以监听来自指定发送器的事件。
    receiver->SetUpToReceive(sender);
    EventArgs^ args = gcnew EventArgs();
    sender->Fire(args);
}
```

以下是清单 7-19 的输出：
我的事件

## 使用 EventArgs 类

`System::EventArgs` 类本身无法传递自定义事件参数。要定义包含额外数据的事件，您需要定义一个从 `EventArgs` 派生的类，其中包含所需的数据。清单 7-20 演示了如何使用从 `EventArgs` 派生的类来发送关于事件的数据，这些数据可在事件处理程序中用于自定义响应。

您需要创建一个新的事件处理程序委托类型来匹配自定义的 `EventArgs` 类型。

**清单 7-20.** 提供自定义事件数据

```cpp
// eventargs.cpp
using namespace System;

ref class MyEventArgs : EventArgs
{
public:
    property String^ Info;
    MyEventArgs(String^ info)
    {
        Info = info;
    }
};

delegate void MyEventHandler(Object^ sender, MyEventArgs^ args);

// 此类生成事件。
ref class EventSender
{
public:
    event MyEventHandler^ MyEvent;
    void Fire(MyEventArgs^ args)
    {
        // 触发此函数启动的事件。
        MyEvent(this, args);
    }
};

// 此类将处理事件。
ref class EventReceiver
{
public:
    // Start 事件的事件处理程序
    void OnMyEvent(Object^ sender, MyEventArgs^ args)
    {
        Console::WriteLine("我的事件，信息: " + args->Info );
    }
    void SetUpToReceive(EventSender^ sender)
    {
        // 添加事件处理程序。
        sender->MyEvent += gcnew MyEventHandler(this, &EventReceiver::OnMyEvent);
    }
};

int main()
{
    EventReceiver^ receiver = gcnew EventReceiver();
    EventSender^ sender = gcnew EventSender();
    // 配置接收器以监听来自指定发送器的事件。
    receiver->SetUpToReceive(sender);
    MyEventArgs^ myargs = gcnew MyEventArgs("abc");
    sender->Fire(myargs);
}
```

清单 7-20 的输出如下：
我的事件，信息: abc

## 保留名称

每当在类中声明属性或事件时，就会创建实现这些属性和事件的特定方法。因此，在包含这些属性或事件的类中，某些名称会被保留。在包含名为 `P` 的属性的类中，名称 `get_P` 和 `set_P` 被保留；在包含名为 `E` 的事件的类中，`add_E`、`remove_E` 和 `raise_E` 被保留。此外，`get_Item` 和 `set_Item` 也被保留，因为它们是为了支持默认索引属性而生成的。

## 运算符重载

运算符重载的目的是实现行为类似于内置类型的类型。无论运算符是用于原始类型（`int`、`double` 等）还是用户定义类型，运算符优先级和求值的基本规则都保持不变。因此，如果你想定义一个具有自己优先级规则的新运算符（例如幂运算符），
```

你是做不到的。不幸的是，C++/CLI 加入了众多因缺少幂运算符而备受困扰的高度复杂语言的行列。因此，除非某位开明的语言设计者选择改变这一现状，否则我们只能向 FORTRAN 的粉丝们承认，他们的语言毕竟更适合表达数学公式。很抱歉，`pow` 函数作为替代方案，其糟糕程度就如同用 `add` 函数替代 `+` 运算符一样。我只能得出结论，计算机语言设计者与计算科学家之间显然存在文化鸿沟。好了，我不再发牢骚了。然而，尽管存在这些限制，运算符重载在许多情况下仍然非常有用。

## `静态运算符`

C++/CLI 允许你在类上定义静态运算符。这避免了某些运算符（例如类类型与原始类型之间的加法）需要定义为全局函数的情况。通常，这些函数需要访问类的内部成员，因此在 C++ 中经常使用友元函数和友元类的概念，以允许外部运算符函数访问类型的内部成员。为了说明这个问题，在 C++ 中实现一个允许与整数进行加法的类。假设这是一个名为 `Complex` 的类（参见清单 7-21）。为了支持复数与普通 `double` 之间的 `+` 运算符，你必须实现几个全局函数。

### `清单 7-21.` 定义一个表示复数的类

```cpp
// complex.h

using namespace System;

class Complex
{
    double re;
    double im;

public:
    Complex() : re(0.0), im(0.0) { }
    Complex(double real, double imag) : re(real), im(imag) { }
    // 允许从 double 创建复数。
    Complex(double real) : re(real), im(0.0) { }
    Complex(const Complex& c)
    {
        this->re = c.re; this->im = c.im;
    }

    // 赋值运算符
    Complex& operator=(const Complex& c)
    {
        this->re = c.re; this->im = c.im;
        return *this;
    }

    // 比较两个复数是否相等的运算符
    bool operator==(const Complex& c)
    {
        return (this->re == c.re && this->im == c.im);
    }

    // 一元负号
    Complex operator-()
    {
        return Complex(-re, im);
    }

    // 复数加复数。
    Complex operator+(const Complex& rhs)
    {
        return Complex(this->re + rhs.re, this->im + rhs.im);
    }

    // 复数加 double。
    Complex operator+(double d)
    {
        return Complex(this->re + d, this->im);
    }

    // double 加复数。
    // 这必须是一个全局友元运算符。
    friend Complex operator+(double d, Complex c)
    {
        return Complex(c.re + d, c.im);
    }

    // 对于加法、减法、乘法、除法等操作同理...
};
```

注意声明为 `friend` 的 `operator +`，它是一个全局函数，实际上并不是类的成员。如果你希望加法满足交换律（这对于任何合理的运算符系统都是必要的），那么友元运算符是必需的。考虑以下表达式：

```cpp
double d;
Complex c1, c2;
```

`c2 = c1 + d;` // 调用成员函数 `Complex::operator+(double d)`
`c2 = d + c1;` // 调用全局友元函数 `operator+(double d, const Complex& c)`
当类位于表达式右侧时，无法对该类调用实例方法。

在 C++/CLI 中，经典 C++ 中定义为全局友元函数的运算符，在类中定义为静态运算符。这被认为是一种更优的设计，因为无需为了支持与基本类型配合使用的可交换运算符而对类的私有数据封装做出任何特殊例外。

在清单 7-22 中，`Complex` 与 `double` 之间的加法运算符被声明为类中的静态运算符。这些运算符在原生 C++ 类中本应是全局友元函数。

此外，两个复数相加的运算符也可以定义为静态的，如清单 7-22 所示，而不是像经典 C++ 中那样定义为成员运算符。

### `清单 7-22.` 定义静态运算符

```cpp
// complex.h

using namespace System;

value class Complex
{
    double re;
    double im;

public:
    Complex(double real, double imag) : re(real), im(imag)
    { }

    // 一元负号
    Complex operator-()
    {
        return Complex(-re, im);
    }

    // 两个复数相加。
    // 也可以定义为成员运算符。
    static Complex operator+(Complex c1, Complex c2)
    {
        return Complex(c1.re + c2.re, c1.im + c2.im);
    }

    // 这不能是成员运算符，因为 double 在左侧。
    static Complex operator+(double d, Complex c)
    {
        return Complex(c.re + d, c.im);
    }

    // 如果 Complex 是第一个参数，这也可以
    // 是成员运算符。
    static Complex operator+(Complex c, double d)
    {
        return Complex(c.re + d, c.im);
    }

    // 等等。
};
```

## `转换运算符与强制转换`

如你所知，在经典 C++ 中，你可以定义类型转换运算符，以便在你的类型与另一种类型之间实现自动转换。在托管类型以及 C++/CLI 中都可以这样做。在 C++/CLI 中，你还可以选择是否要求显式强制转换。这通过 `explicit` 关键字实现。虽然 `explicit` 关键字在经典 C++ 中也有使用，但在经典 C++ 中它仅用于构造函数，以防止构造函数被用于定义隐式转换。在 C++/CLI 中，情况有所不同。托管类型的构造函数永远不会用于隐式转换，无论是否对其使用 `explicit` 关键字，因此使用该关键字将是多余的。然而，该关键字用于转换运算符。如果没有该关键字，转换运算符被认为是隐式的，就像在经典 C++ 中一样。使用该关键字时，转换运算符仅在显式强制转换时被调用（参见清单 7-23）。

### `清单 7-23.` 在转换运算符中使用 `explicit`

```cpp
// explicit_conversion.cpp

using namespace System;

value class BigIntExplicit
{
    __int64 m_i;

public:
    explicit BigIntExplicit(int i) : m_i(i)
    { }

    explicit operator int()
    { return m_i; }

    explicit static operator BigIntExplicit(int i)
    { return BigIntExplicit(i); }

    void takeBigIntExplicit(BigIntExplicit b) {}
};

value class BigIntImplicit
{
    __int64 m_i;

public:
    BigIntImplicit(int i) : m_i(i)
    { }

    operator int()
    { return m_i; }

    static operator BigIntImplicit(int i)
    { return BigIntImplicit(i); }

    void takeBigIntImplicit(BigIntImplicit b) {}
};

int main()
{
    BigIntExplicit b_exp(400);
    BigIntImplicit b_imp(500);

    int i = safe_cast<int>( b_exp ); // 正确：需要显式强制转换
    int j = b_imp;                   // 正确：隐式

    // int 不能通过构造函数隐式转换为 BigInt1 和 BigInt2；
    // 而是定义静态转换运算符。
    // 这与标准 C++ 不同，标准 C++ 使用构造函数进行此类隐式转换。

    b_exp.takeBigIntExplicit(safe_cast<BigIntExplicit>(i));
    b_imp.takeBigIntImplicit(j);
}
```

在清单 7-23 中，请注意以下几点：

- `BigIntExplicit` 中 `operator int` 上的 `explicit` 关键字禁止了从 `BigIntExplicit` 到 `int` 的隐式转换。如果你想防止在没有显式强制转换的情况下发生意外转换，这很有用。
- `BigIntExplicit` 构造函数上的 `explicit` 关键字没有效果。我们需要接受 `int` 的静态运算符 `BigInt` 来进行转换。同样，我们可以选择将运算符设为显式或隐式。
- 我们使用首选的 `safe_cast` 强制转换机制。C 风格的强制转换（即使用括号括起目标类型名）在 C++/CLI 中受支持，如果使用，会求值为另一种类型的强制转换。上述所有转换函数也适用于 C 风格强制转换和 `static_cast`。在接下来的章节中，我将解释 C++/CLI 中的强制转换，并回顾经典 C++ 中的各种强制转换机制，这些机制在 C++/CLI 中也可用。下一章将在继承的上下文中重新讨论 `dynamic_cast`。

### `C 风格强制转换`

C 风格强制转换是使用 C 语言中括号语法的强制转换。不建议使用 C 风格强制转换，因为很难判断实际执行的是哪种类型的强制转换。

然而，有明确的规则决定实际执行的强制转换类型。基本上，编译器会尝试从最安全到最不安全的多种强制转换类型。如果可能，强制转换的有效性将在编译时确定。如果转换中涉及的类型仅因是否为常量而不同，则强制转换被解释为 `const_cast`。如果两个类型在同一个继承链中，或者都是接口句柄，则使用 `safe_cast`。接下来，编译器将尝试将强制转换解释为 `static_cast`。如果类型具有定义的转换（例如，转换运算符），这将成功。此外，如果 `safe_cast` 或 `static_cast` 与 `const_cast` 结合使用有效，编译器也会这样做。最后，如果编译器无法确定 `static_cast` 是否有效，将执行运行时检查。

如果运行时检查失败，将生成 `InvalidCastException`。

### `static_cast`

`static_cast` 以通常的方式使用。它通常用于将指向基类的指针转换为指向派生类的指针。在这种上下文中使用时，没有运行时检查来验证对象是否确实是派生类的对象。这意味着它可能不安全，但通常更快。如果对象不是派生类的对象，你的代码将存在一个潜在严重错误，且不会在运行时被检查。

`static_cast` 的一个潜在问题是生成的代码并不总是能被验证为安全。可以通过使用特定的编译器选项（`/clr:safe`）启用对不安全代码的编译器检查，因此根据具体的强制转换，在使用 `/clr:safe` 编译器选项时，`static_cast` 可能允许也可能不允许。可验证安全代码有许多用途，例如在受限环境（如 Web 浏览器）中运行。第 12 章将讨论如何编写可验证安全代码。即使你不打算专门使用 `/clr:safe`，也可能希望尽可能使用像 `safe_cast` 这样可被验证为安全的构造。

### `dynamic_cast`

动态强制转换用于将类型从基类指针转换为派生类指针。在转换时会执行运行时检查。如果转换失败，返回的值为 `nullptr`，但不会抛出异常。失败时的行为基本上是 `dynamic_cast` 和 `safe_cast` 之间的唯一区别。这种区别意味着 `dynamic_cast` 不像 `safe_cast` 那样慢，因为抛出异常是一项特别昂贵且耗时的操作。

### `const_cast`

此构造用于需要将常量指针、句柄或引用转换为非常量指针、句柄或引用的情况。其使用被认为比 `static_cast` 更危险，因为它引入了写入只读内存的可能性。

### `reinterpret_cast`

此构造破坏了类型安全性，因为它是一种未经检查的转换。它不能用于可验证代码（安全代码），即使使用也应谨慎。使用 `reinterpret_cast` 相当于断言你确信该对象可以转换为给定类型，即使从所涉及的类型来看这一点并不明显。

### `safe_cast`

此构造是 C++/CLI 新增的，用于对托管类型或接口执行可验证的安全转换。该转换在运行时进行检查。`safe_cast` 可用于任何使用 `static_cast` 的地方，并且是推荐使用的。`safe_cast` 还可用于将接口指针转换为不相关的接口（这是 `static_cast` 无法执行的转换）。编译器会检测转换是否安全，而无需运行时类型检查，并且仅在必要时才插入类型安全检查，因此除非需要运行时检查，否则不会造成性能损失。

有关 C++/CLI 程序中可用转换类型的总结，请参见表 7-1。

### `表 7-1.` C++/CLI 程序中可用的转换类型

| 转换类型 | 示例 | 使用时机 | 备注 |
| :--- | :--- | :--- | :--- |
| C 风格转换 | `(Object^) r;` | 任意位置 | 计算结果为另一种转换类型。 |
| `const_cast` | `const_cast<int>(i);` | 当转换掉 const 或转换为常量时 | 只能移除或添加 const（或 volatile）。 |
| `static_cast` | `static_cast<double>(i)` | 编译时兼容类型之间的转换 | 无运行时检查；用于可在编译时检查转换有效性的类型。 |
| `dynamic_cast` | `dynamic_cast<Derived^>(b)` | 在继承层次结构中带运行时检查的转换 | 转换失败时计算结果为 `nullptr`。 |
| `reinterpret_cast` | `reinterpret_cast<void*>(address)` | 强制不兼容类型之间的转换 | 被认为有危险。 |
| `safe_cast` | `safe_cast<Derived^>(b)` | 必要时带运行时检查的转换 | 转换失败时抛出 `InvalidCastException` 异常。 |

### `总结`

在本章中，你学习了可以在类中声明的几个特殊元素，以对常用概念进行建模：属性，用于建模“拥有”关系；委托和事件，用于建模操作和响应；以及运算符，用于建模数学和其他功能。文本特别关注了转换运算符和 `explicit` 关键字的扩展用法。你还了解了各种类型的转换和强制转换。

接下来，你将学习关于继承的所有内容。