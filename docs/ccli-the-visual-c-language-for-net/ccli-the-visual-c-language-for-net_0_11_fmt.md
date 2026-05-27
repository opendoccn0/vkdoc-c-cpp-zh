# 第 11 章 参数化函数和类型

当声明和定义中使用的一个或多个类型未被指定，以便类型的用户可以用他们选择的类型进行替换时，该函数或类型被称为`参数化`的。参数化函数是指在其参数列表（或至少是返回类型）中具有类型参数的函数。C++/CLI 中有两种参数化类型：模板（继承自 C++）和泛型（CLI 的参数化类型）。本章将详细探讨泛型，介绍一些有用的集合类和容器类型，然后研究托管模板并将其与泛型进行比较。本章还将讨论何时使用泛型以及何时使用托管模板。

泛型的语法与模板非常相似。如果你熟悉模板语法，本章前几节对泛型语法的部分描述可能已是老生常谈。

## 泛型

你可能会问的主要问题是：既然 C++ 中已经存在模板，为什么还要将泛型引入 C++/CLI 语言？首先，CLI 已经支持泛型，因此有必要能够在 C++/CLI 中访问这些泛型。其次，泛型在根本上与模板确实不同，因此具有不同的用途。一旦编译完成，模板就不再是参数化类型。从运行时的角度来看，由模板创建的类型只是另一种类型。你不能在编译时替换一个尚未用作该模板参数的新类型参数。泛型则根本不同，因为它们在运行时仍然保持泛型特性，因此你可以将编译时未知的类型用作类型参数。然而，泛型与模板一样，也存在局限性，使其不适合某些用途，你将在本章后面看到这一点。让我们来看看如何使用泛型。

## 类型参数

泛型函数和类型使用上下文关键字 `generic` 声明，后跟尖括号和类型参数列表，其中使用关键字 `typename` 或 `class`。与模板声明一样，`typename` 和 `class` 是等价的，即使使用的类型参数不是类也是如此。类型参数是标识符，因此遵循与其他标识符（如变量名）相同的规则。类型参数标识符在函数或类型定义中用作类型的占位符。清单 11-1 展示了一个泛型函数声明。

**清单 11-1.** 声明一个泛型函数

```cpp
generic <typename T>
void F(T t, int i, String^ s)
{
    // ...
}
```

此声明创建了一个泛型函数 `F`，它接受三个参数，其中第一个参数是未指定的类型。如果要使用多个类型参数，它们将以逗号分隔的列表形式出现，如清单 11-2 所示。

**清单 11-2.** 声明多个泛型参数

```cpp
generic <typename T, typename U>
void F(T t, array<U>^ a, int i, String^ s)
{
    // ...
}
```

泛型类或函数中的类型参数可以在任何使用类型的地方使用，例如，直接作为参数，或用于聚合类型（如数组）。类型参数既可以代表值类型，也可以代表引用类型。

## 泛型函数

泛型函数的声明、定义和使用方式如清单 11-3 所示。

**清单 11-3.** 声明、定义和使用泛型函数

```cpp
// generic_functions1.cpp
using namespace System;

generic < typename T>
void GenericFunction(T t)
{
    Console::WriteLine(t);
}

int main()
{
    int i;
    // 指定类型参数。
    GenericFunction<int>( 200 );
    // 允许类型参数被推导。
    GenericFunction( 400 );
}
```

如本例所示，调用泛型函数时使用函数名，后面可能跟有尖括号和要替换类型参数的类型实参。我说“可能”是因为如果省略了类型实参，编译器会尝试从提供给函数的实参类型中推导出它们。例如，如果一个泛型函数接受一个参数，且该参数的类型是一个类型参数，并且提供的对象的类型是（比如说）`String`，那么类型实参就被假定为 `String`，并且可以省略。

类型参数不必是实际的实参类型；但是，它必须出现在实参列表或返回值中。它可以出现在复合类型中，例如数组，如清单 11-4 所示。

**清单 11-4.** 使用泛型数组作为参数

```cpp
// generic_functions2.cpp
using namespace System;

generic < typename T>
void GenericFunction(array<T>^ array_of_t)
{
    for each (T t in array_of_t)
    {
        Console::WriteLine(t);
    }
}

int main()
{
    array<String^>^ array_of_string;
    array_of_string = gcnew array<String^>
    { "abc", "def", "ghi" };
    // 允许类型参数被推导。
    GenericFunction( array_of_string );
}
```

虽然推导适用于复合类型，但当类型用作返回值时，推导并不生效。编译器不会尝试从赋值语句的左侧或返回值的任何其他用途来推导泛型类型参数。当泛型函数的唯一泛型元素是返回值，或者泛型类型参数甚至没有出现在函数签名中时，必须显式指定类型参数，如清单 11-5 所示。

**清单 11-5.** 显式指定类型参数

```cpp
// generic_return_value.cpp
using namespace System;

generic <typename T>
T f()
{
    return T();
}

int main()
{
    int i = f<int>(); // 正确
    String^ s = f<String^>(); // 正确
    double d = f(); // 错误！无法推导类型。
}
```

## 泛型类型

与泛型函数类似，泛型类型的声明与非泛型声明的区别在于，它使用了上下文关键字 `generic` 后跟类型参数列表。随后，在泛型定义中任何使用类型的地方都可以使用该类型参数，例如，作为字段、方法签名中的参数类型或返回值，或者作为属性的类型，如清单 11-6 所示。

**清单 11-6.** 使用泛型类型

```cpp
// generic_class1.cpp
using namespace System;

generic <typename T>
ref class R
{
    T t;
public:
    R() {}
    property T InnerValue
    {
        T get() { return t; }
        void set(T value) { t = value; }
    }
};

int main()
{
    double d = 0.01;
    int n = 12;
    // 创建一个 T 为 double 的对象。
    R<double>^ r_double = gcnew R<double>();
    // 创建一个 T 为 int 的对象。
    R<int>^ r_int = gcnew R<int>();
    r_double->InnerValue = d;
    r_int->InnerValue = n;
    Console::WriteLine( r_double->InnerValue );
    Console::WriteLine( r_int->InnerValue );
}
```

从泛型类型创建的类型，例如清单 11-6 中的 `R<double>` 和 `R<int>`，被称为`构造类型`。从同一个泛型类型构造的两个或多个类型被视为唯一的、不相关的类型。因此，你不能将 `R<double>` 转换为 `R<int>`。

当编译泛型类或函数时，该函数或类的泛型版本会被插入到为该源代码创建的程序集或模块中。在运行时，构造类型是按需创建的。因此，不必在编译时知道所有可能用作类型参数的类型。然而，这种自由也意味着编译时的限制必须更严格；否则，你可能会在运行时添加一个不兼容的类型，该类型可能不具备所有必需的特性。当编译器解释泛型类的代码时，它只允许在未知类型上调用那些确定可用的方法、属性和其他构造。这确保了泛型类型的类型安全，因为否则就有可能创建一个编译通过但在运行时因调用的方法不可用而失败的泛型类型。这个限制对你的泛型函数和类型中可使用的代码施加了约束。

例如，清单 11-7 中的代码将无法编译。

**清单 11-7.** 编译器对泛型类型的限制

```cpp
// invalid_use_of_type_param.cpp
generic <typename T>
ref class G
{
    T t;
public:
    G()
    {
        t = gcnew T("abc", 100); // 错误：T 可能没有
        // 兼容的构造函数。
        t->F(); // 错误：T 可能没有 F。
    }
};
```

清单 11-7 将产生编译器错误：

```
invalid_use_of_type_param.cpp(12) : error C3227: 'T' : 无法使用 'gcnew' 分配泛型类型
invalid_use_of_type_param.cpp(14) : error C2039: 'F' : 不是 'System::Object' 的成员
        c:\windows\microsoft.net\framework\v2.0.50727\mscorlib.dll : 查看 'System::Object' 的声明
```

如你所见，第一个报错是 `gcnew` 不能用于泛型类型参数；第二个错误则是因为编译器只允许调用 `System::Object` 上可用的方法。

有一种方法可以绕过这些限制。如果你需要使用某个类型的特定功能，就必须对泛型进行约束，使得只有具备这些功能的类型才能被用作类型参数。你将在“使用约束”一节中了解具体做法。不过，我们先来看一个实现简单集合的典型泛型类。

## 泛型集合

泛型最常用于实现集合类。与依赖`Object`句柄来表示集合中元素的非泛型集合类相比，泛型集合类类型安全性更高，速度也可能更快。主要的效率提升在于，从集合中检索元素时无需使用强制转换，而强制转换通常需要在从集合中检索类型时（甚至可能在向集合添加元素时）进行动态类型检查。此外，如果你使用值类型，通过泛型集合类通常可以完全避免装箱和拆箱操作。除了效率提升，使用泛型类型还能自动强制集合中的对象为合适的类型。由于大多数集合都保存相同类型（或具有公共基类型的类型）的对象，这有助于避免将错误类型的对象添加到集合中的编程错误。此外，强类型集合明确指出了所需的类型，这对于那些不得不费力去理解文档不全、弱类型集合所接受类型的人来说，无疑是一种解脱。

要在泛型集合上使用`for each`语句，该集合必须实现`IEnumerable`接口，并且你必须实现一个枚举器类来遍历集合中的每个元素。清单 11-8 展示了如何使用泛型创建一个链表类，该类支持`for each`语句来遍历泛型集合。该泛型集合实现了`IEnumerable`接口，并创建了一个实现`IEnumerator`接口的枚举器类，以使`for each`语句能够正常工作。

### 清单 11-8. 创建可用 for each 遍历的链表

```cpp
// generic_list.cpp

using namespace System;

using namespace System::Collections::Generic;

// ListNode 表示链表中的一个元素。

generic <typename T> ref struct ListNode
{
    ListNode<T>(T t) : item(t) { }

    // item 字段表示列表中的数据。
    T item;

    // 列表中的下一个节点；
    ListNode<T>^ next;
};

// List 表示一个链表。

generic <typename T> ref class MyList : IEnumerable<ListNode<T>^>
{
    ListNode<T>^ first;

public:

    property bool changed;

    // 向列表末尾添加一个元素。
    void Add(T t)
    {
        changed = true;

        if (first == nullptr)
        {
            first = gcnew ListNode<T>(t);
        }
        else
        {
            // 找到末尾。
            ListNode<T>^ node = first;
            while (node->next != nullptr)
            {
                node = node->next;
            }
            node->next = gcnew ListNode<T>(t);
        }
    }

    // 如果对象被移除则返回 true，
    // 如果未找到则返回 false。
    bool Remove(T t)
    {
        changed = true;

        if (first == nullptr)
            return false;

        if (first->item->Equals(t))
        {
            // 通过重置 first 来移除列表中的第一个元素。
            first = first->next;
            return true;
        }

        ListNode<T>^ node = first;
        while(node->next != nullptr)
        {
            if (node->next->item->Equals(t))
            {
                // 通过跳过下一个节点来将其从列表中移除。
                node->next = node->next->next;
                return true;
            }
            node = node->next;
        }

        return false;
    }

    property ListNode<T>^ First
    {
        ListNode<T>^ get()
        {
            return first;
        }
    }

private:

    virtual System::Collections::IEnumerator^ GetEnumerator_NG() sealed
        = System::Collections::IEnumerable::GetEnumerator
    {
        return GetEnumerator();
    }

    virtual IEnumerator<ListNode<T>^>^ GetEnumerator_G() sealed
        = IEnumerable<ListNode<T>^>::GetEnumerator
    {
        return GetEnumerator();
    }

public:

    IEnumerator<ListNode<T>^>^ GetEnumerator()
    {
        ListEnumerator<T>^ enumerator = gcnew ListEnumerator<T>(this);
        return (IEnumerator<ListNode<T>^>^) enumerator;
    }

    // ListEnumerator 是一个遍历列表的结构体，依次指向每个元素。
    generic <typename T> ref struct ListEnumerator : IEnumerator<ListNode<T>^>
    {
        ListNode<T>^ current;
        MyList<T>^ theList;
        bool beginning;

        ListEnumerator<T>(MyList<T>^ list) : theList(list), beginning(true)
        {
            theList->changed = false;
        }

    private:

        virtual property Object^ Current_NG
        {
            Object^ get() sealed =
                System::Collections::IEnumerator::Current::get
            {
                return (Object^) Current;
            }
        }

        virtual property ListNode<T>^ Current_G
        {
            ListNode<T>^ get() sealed =
                IEnumerator<ListNode<T>^>::Current::get
            {
                return Current;
            }
        }

    public:

        property ListNode<T>^ Current
        {
            ListNode<T>^ get()
            {
                if (theList->changed)
                    throw gcnew InvalidOperationException();

                return current;
            }
        }

        virtual bool MoveNext()
        {
            if (theList->changed)
                throw gcnew InvalidOperationException();

            beginning = false;

            if (current != nullptr)
            {
                current = current->next;
            }
            else
                current = theList->First;

            if (current != nullptr)
                return true;
            else
                return false;
        }

        virtual void Reset()
        {
            theList->changed = false;
            current = theList->First;
        }

        ~ListEnumerator() {}
    }; // ListEnumerator 结束
}; // MyList 结束

int main()
{
    MyList<int>^ int_list = gcnew MyList<int>();
    int_list->Add(10);
    int_list->Add(100);
    int_list->Add(1000);
    int_list->Add(100000);
    int_list->Add(500);

    int_list->Remove(10);
    int_list->Remove(1000);
    int_list->Remove(500);

    int_list->Add(50);

    // 使用 for each 语句遍历列表，
    // 在控制台显示列表的每个成员。
    for each (ListNode<int>^ node in int_list)
    {
        Console::WriteLine(node->item);
        // int_list->Remove(50); // 危险：正在修改集合
    }
}
```

清单 11-8 的输出如下：

关于清单 11-8，有几点需要注意。回想一下第 9 章（清单 9-15）中关于一副牌的`IEnumerable`实现。在那个例子中，我们选择实现非泛型的`IEnumerable`。实现泛型的`IEnumerable<T>`会增加一层额外的复杂性，因为`IEnumerable<T>`也继承自`IEnumerable`。这意味着`MyList`必须实现两个不同版本的`GetEnumerator`：一个用于泛型`IEnumerable`，另一个用于非泛型接口。这是通过显式接口实现来完成的。实际上，就像在清单 9-15 中一样，我们将接口实现方法设为私有，并定义一个公共方法供`for each`实际使用，而私有接口实现函数则调用该公共方法。这有助于提高性能，因为枚举不需要进行虚函数调用。

# 使用约束

前面提到的对类型参数使用方法、属性和其他构造的限制会严重限制泛型类型的实用性，除非能够通过使用约束来绕过该限制。约束是对类型参数施加的特定要求，用于限制或约束可用作类型实参的类型。本质上，约束将可能的类型实参限制为所有可能类型的一个子集。通过施加约束，你可以编写使用受约束类型子集所支持的方法、属性和其他构造的泛型代码。约束有几种类型：接口约束、类约束、`gcnew` 约束，以及将类型实参限制为引用类型或值类型的约束。

## 接口约束

接口约束表明类型参数必须实现指定的一个或多个接口。当对类型参数应用接口约束时，你可以在泛型类型定义中使用该接口的方法（参见清单 11-9）。

**清单 11-9.** *指定接口约束*

```cpp
// interface_constraint.cpp

interface class I
{
    void f();
};

// 使用 where 关键字引入约束
// 并要求 T 继承自 I。
generic <typename T> where T : I
ref class R
{
    T t;
public:
    R(T t_in) : t(t_in)
    {
        // 调用 I 上的方法。
        // 如果没有约束，此代码将无法编译。
        t->f();
    }
};

ref class C : I
{
public:
    virtual void f()
    {
        // ...
    }
};

int main()
{
    R<C^>^ r = gcnew R<C^>(gcnew C());
}
```

## 类约束

对类型参数的类约束表明所使用的类型必须派生自指定的类型。当你指定类约束时，可以确保该类型上的成员可用，并且可以在泛型类型的定义中使用这些成员（参见清单 11-10）。

**清单 11-10.** *指定类约束*

```cpp
// class_constraint.cpp
using namespace System;

ref class B
{
public:
    virtual void f() {}
};

generic <typename T> where T : B
ref class G
{
    T t;
public:
    G(T t_in) : t(t_in)
    {
        // 在此示例中，调用了 C::f。
        t->f();
    }
};

ref class C : B
{
public:
    virtual void f() override
    {
        Console::WriteLine("C::f");
    }
};

int main()
{
    G<C^>^ r = gcnew G<C^>(gcnew C());
}
```

以下是清单 11-10 的输出：
```
C::f
```

在清单 11-10 中，`C` 层次结构下的任何类都可以用作泛型类型 `G` 的类型实参。

还有其他类型的约束，但在继续介绍它们之前，让我们先看看泛型类型和函数中的引用类型和值类型，这将有助于更好地理解为什么需要其他约束类型。

## 引用类型和值类型作为类型参数

尽管类型参数在编写时没有使用句柄或任何其他修饰，但当提供类型实参时，它要么是引用类型的句柄，要么是值类型。相同的泛型集合将以相同的语法与两者一起工作。相同的构造会根据类型参数是值类型还是引用类型而进行不同的解释。

因此，清单 11-8 中所示的 `MyList` 类既可以像清单 11-8 中使用的值类型 `int` 一样工作，也可以像清单 11-11 中演示的那样与 ref 类的句柄一起工作。

**清单 11-11.** *对字符串使用泛型列表*

```cpp
ref class R
{
    String^ name;
public:
    R(String^ n) : name(n) {}
    virtual String^ ToString() override
    {
        return name;
    }
};

int main()
{
    MyList<R^>^ R_list = gcnew MyList<R^>();
    R_list->Add(gcnew R("test1"));
    R_list->Add(gcnew R("test2"));
    R_list->Add(gcnew R("test3"));
    for each (ListNode<R^>^ node in R_list)
    {
        Console::WriteLine(node->item);
    }
}
```

你不能将裸引用类型（与句柄类型相对）用作类型参数：`List<R>^ R_list = gcnew List<R>();` // 非法。你可以通过将 `R` 设为值类型，或使用指向 `R` 的句柄作为泛型类型实参来使其生效。

在编写一个可接受值类型或句柄的泛型类时，你需要理解一些可能令人惊讶的内容，尤其是当你熟悉模板时。那就是：无论类型实参是什么，你编写泛型类时都应假设未知类型是一个句柄。例如，在成员访问时，你使用 `->` 运算符而非 `.` 运算符，如清单 11-12 所示。对于同一个模板类，你无法对指针或非指针类型这样做，因为每种情况需要不同的语法；但对于泛型，未知类型会被当作句柄处理，即使替换的类型是非句柄类型。如果类型实参是值类型，你可以将代码理解为类型参数是已装箱的值类型。泛型的实际实现不会产生装箱值类型的开销，除非确实需要装箱操作，例如，当类型参数被转换为 `Object^` 或访问 `Object` 上的方法时。

**清单 11-12.** *假设未知类型为句柄*

```cpp
// generic_reference_syntax.cpp

interface class I { void F(); };
value struct V : I { virtual void F() {} };
ref struct R : I { virtual void F() {} };

generic <typename T> where T : I
ref class G
{
    T t;
public:
    G(T t)
    {
        // 使用句柄语法 ->
        // 即使 T 可能是值类型。
        t->F();
    }
};

int main()
{
    V v;
    R^ r = gcnew R();
    G<V>^ gv = gcnew G<V>(v);
    G<R^>^ gr = gcnew G<R^>(r);
}
```

你可能会好奇，在泛型函数或类型内部创建类型参数类型的对象时，该如何编码。如果要将未知类型视为句柄，能否使用 `gcnew` 创建对象？如果可以，又该如何使用？实际上，在泛型类型中，如果不指定类型参数仅支持具有默认构造函数的类型的约束，则不允许使用 `gcnew`。这些类型可以是引用类型或值类型，尽管通常你不会使用 `gcnew` 来创建值类型的对象。

## gcnew 约束

`gcnew` 约束指示类型参数必须具有一个不带参数的默认构造函数。如果在泛型类型的定义中需要对类型参数使用 `gcnew`，则使用此约束。对未知类型使用 `gcnew` 仅限于不带参数的默认构造函数。`gcnew` 约束与一对空括号一起使用，以提醒只允许默认构造函数（见清单 11-13）。使用的类型必须具有公共默认构造函数，可以是隐式构造函数（如所有值类型），也可以是显式声明且具有公共可访问性的默认构造函数。

**清单 11-13.** *使用 `gcnew` 约束*

```cpp
// generic_gcnew.cpp
using namespace System;

generic <typename T> where T: gcnew()
T CreateInstance()
{
    return gcnew T();
}

ref class R
{
public:
    R() { }
};

int main()
{
    int i = CreateInstance<int>();
    R^ r = CreateInstance<R^>();
}
```

`gcnew` 约束很有用，但你不能指定除默认构造函数之外的特定构造函数。

## 值类型约束

另请注意，我们必须为 `ListEnumerator` 类添加一个析构函数。如果没有析构函数，编译器会报错，提示我们没有实现 `IDisposable::Dispose`。这是因为 `IEnumerator<T>` 也继承自 `IDisposable`（非泛型的 `IEnumerator` 则不会）。如第 6 章所述，托管类型上的 C++/CLI 析构函数会被作为 `Dispose` 方法发出。

最后，我们在 `MyList` 中添加了一个布尔字段，用于检测枚举期间 `MyList` 是否被修改。你可能还记得，在清单 9-15 中，我们复制了牌组并在枚举器类中使用该副本。在这个版本中，你避免了复制（对于大型列表来说，复制可能代价高昂），而是在列表被修改时生成一个异常。为了演示这个异常，请尝试取消注释迭代期间调用 `Remove` 方法的代码行。

如果在迭代过程中允许成功移除项，则集合将被视为已损坏，枚举将产生未定义的结果。`for each` 的行为将不符合预期，并且会让该类型的使用者感到非常困惑。

除非你创建了集合的工作副本，否则应始终实现一些代码来检查该类型是否未被修改。

# 无约束的类型参数与类型约束

## 无约束的类型参数
无约束的类型参数可以是引用类型或值类型，相同的构造对于两者都能正常工作。当泛型类型中发生赋值时，如果是值类型，则复制值；但如果是引用类型，则复制的是引用，而非值。然而，在某些情况下，你可能需要编写一个假设采用其中一种语义的算法。也许你的算法会复制对象，然后销毁或破坏性地修改对象，因此它要么无法工作，要么会破坏所使用的任何引用类型。

如果需要，可以将类型参数约束为只能是值类型或只能是引用类型。

### 值类型约束
语法如清单 11-14 所示。

**清单 11-14.** *使用值类型约束*

```cpp
// valuetype_constraint.cpp

generic <typename T>

where T : value class

ref class G

{ /* ... */ };
```

例如，假设`List`泛型类会移除节点。在创建删除节点的集合类时，你面临的问题是：当节点被删除时，该如何处理其中的对象。如果集合使用引用类型作为参数，并且它仅引用对象但不拥有它们，那么移除节点中的引用是没问题的。如果集合被认为拥有该对象，则可能需要删除该对象以确保调用析构函数，从而释放某些稀缺资源（例如数据库连接）。但如果你这样做，就必须担心是否有其他对该对象的引用存在，以免销毁一个正在被使用的对象。如果节点中的对象是值类型，它们会自动被集合拥有，并且当包含它们的节点被销毁时（作为值类型自然语义的一部分），它们也会被销毁。

由于它们是值类型，你永远不必担心其他对象持有现已无效的引用。关键在于，当你声明值类型约束时，可以编写类来依赖值类型的自然语义。如果不这样做，你就必须编写类来处理引用类型和值类型，并且必须处理对象所有权的问题。

例如，以之前使用的`MyList`泛型类为例，修改`Remove`方法，使其在移除时删除对象，如清单 11-15 所示。

**清单 11-15.** *一个拥有对象并在移除时删除它们的集合*

```cpp
bool Remove(T t)

{

changed = true;

if (first == nullptr)

return false;

if (first->item->Equals(t))

{

// 通过重置 first 从列表中移除第一个元素

first = first->next;

return true;

}

ListNode<T>^ node = first;

while(node->next != nullptr)

{

if (node->next->item->Equals(t))

{

delete node->next->item;

// 通过跳过下一个节点将其从列表中移除

node->next = node->next->next;

return true;

}

node = node->next;

}

return false;

}
```

你需要防止清单 11-15 中的代码与引用类型一起使用，以免删除程序中其他部分可能持有引用的对象。你需要向`MyList`类和`ListNode`类添加约束，如清单 11-16 所示。请注意，如前所述，即使你将类型参数约束为值类型，你仍然保留句柄语法。（对值类型使用`delete`没有问题。从泛型类的角度来看，值类型会被装箱为对象，并且可以像任何对象一样被删除。）

**清单 11-16.** *向 MyList 和 ListNode 添加约束*

```cpp
// ListNode 表示链表中的一个元素

generic <typename T>

where T : value class

ref struct ListNode

{

// 与之前相同

};

generic <typename T>

where T : value class

ref class MyList : IEnumerable<ListNode<T>^>

{

// 与之前相同

};
```

## 引用类型约束
类似地，引用类型约束在约束子句中使用`ref class`指定，如清单 11-17 所示。

**清单 11-17.** *使用 ref class*

```cpp
// refclass_constraint.cpp

generic <typename Z>

where Z : ref class

ref class G

{ /* ... */ }
```

作为此用法可能适用的一个示例，考虑一个大量使用赋值表达式的类。你可能希望创建一个针对引用语义优化的版本，以及一个针对值语义优化的版本。这两个版本将是具有唯一名称的不同类型，例如`Gref`和`Gvalue`。

## 多重约束
你可以对单个类型参数或不同的类型参数使用多个约束。清单 11-18 展示了一些语法示例。

**清单 11-18.** *使用多重约束*

```cpp
// generic_multiple_constraints.cpp

using namespace System;

interface class I;

ref class C;

// T 必须具有公共默认构造函数，并且

// T 必须继承自 C，并且

// T 必须实现 I。

generic <class T>

where T : gcnew(), C, I

void F(T t)

{

// ...

}

interface class IKey;

// 使用多个 where 子句来指定

// 多个类型参数的约束。

generic <typename Key, typename Value>

where Key : IKey

where Value : value class

ref class Dictionary

{

// ...

};
```

`Dictionary`类要求键实现`IKey`，并且值必须是值类型。.NET Framework BCL 中的`Dictionary`类没有这些限制。你将在下一节中了解更多关于`ArrayList`和`Dictionary`集合类的信息。

## .NET Framework 容器类型
容器，或集合类，是用于保存对象、提供访问对象的方式，并可能用于各种算法的类型。列表、队列、栈、树等都是容器类的例子。.NET Framework 容器类位于命名空间`System::Collections`和`System::Collections::Generic`中。

### 泛型与非泛型容器类
.NET Framework 提供了两种类型的容器类：保存对`Object`引用的非泛型容器类和泛型集合类。所谓的弱类型集合在 .NET Framework 1.0 版本中就已提供，并在后续版本中仍然可用。泛型集合随 Visual Studio 2005 在 .NET Framework 2.0 中引入。泛型集合是强类型的，这意味着集合中的对象被限制为特定类型，编译器将检测任何尝试将错误类型插入容器的行为。

在弱类型集合类中，确保插入集合的对象是适当类型的责任在于用户。通常，当从集合中检索对象时，会动态地将对象强制转换回适当的类型。如果插入了错误类型的对象，则在检索时会引发运行时`InvalidCastException`。

### 使用集合类接口
.NET Framework 集合类具有关联的接口。最好直接使用接口而不是类型。这样，为一种集合类型编写的代码将适用于实现相同接口的其他相关集合类型。集合类型使用不同的数据结构和算法，但通常共享基本接口。例如，一个类似数组的类可以实现为数组或链表。哪种实现更高效取决于其使用方式。如果你使用接口而不是特定的集合类型，那么你的算法和接受接口的函数将独立于实现，因此如果你发现另一种实现更高效，可以轻松切换，并且可以在更广泛的集合类型上重用代码。

### ArrayList
如你在第 5 章所见，`ArrayList`是一个集合类，它结合了类似数组的对象访问方式与列表功能（如添加、删除和插入元素）。数组列表的实现方式与数组类似，因此访问列表元素是一个 O(1) 的过程，就像数组查找一样。

`ArrayList`类有两个版本。一个是弱类型集合（使用指向`Object`的句柄作为数组元素类型），另一个是泛型强类型集合。如果所有元素都属于同一类型，则应使用泛型集合，因为如前所述，你将享受编译时类型检查以及更高的性能。如果对象类型不同，你可以创建一个泛型集合类，将其类型参数约束为你想要存储的类型的公共接口或公共基类型。如果没有公共接口或基类型，则可以使用弱类型的非泛型`ArrayList`，如清单 11-19 所示。请注意`for each`语句中对象句柄的使用。

**清单 11-19.** *使用弱类型的非泛型 ArrayList*

```cpp
// arraylist.cpp

using namespace System;

using namespace System::Collections;

int main()

{

ArrayList^ array_list = gcnew ArrayList();

array_list->Add(1);

array_list->Add("test");

// 使用 for each 运算符进行迭代。

for each (Object^ o in array_list)

{

Console::WriteLine( o->ToString() );

}

// 使用索引进行迭代。

for (int i = 0; i < array_list->Count; i++)

{

Console::WriteLine("{0} {1}", i, array_list[i]);

}

}
```

通常，使用泛型集合（如 `ArrayList`）的代码在从集合中检索对象时会使用强制转换。如果强制转换失败，则会抛出 `InvalidCastException`，清单 11-20 捕获了此异常。

### 清单 11-20. 捕获无效的强制转换异常

```cpp
// casting_from_object.cpp

using namespace System;

using namespace System::Collections;

ref class Book
{
public:
    Book() { }
    Book(String^ _title) { Title = _title; }
    property String^ Title;
};

int main()
{
    ArrayList^ theList = gcnew ArrayList();
    theList->Add( gcnew Book("Of Mice and Men") );

    // 使用强制转换从列表中检索对象
    // 并将其转换为适当的类型。
    Book^ book = safe_cast<Book^>( theList[0] );
    Console::WriteLine("OK. The object was retrieved and the title is "
        + book->Title );

    // 现在尝试将一个错误类型的对象
    // 放入列表，并使用相同的方法检索它。
    theList->Add( gcnew String("bad data"));
    try
    {
        book = safe_cast<Book^>( theList[1] );
    }
    catch(InvalidCastException^ e)
    {
        Console::WriteLine("An object of the wrong type was put on the list.");
    }
}
```

强制转换不仅会影响性能，而且如第 10 章所述，依赖运行时异常来检测集合的错误使用是低效的。为了将此错误推至编译时，请使用 `ArrayList` 的泛型类型 `List<T>`，或者更好的泛型接口 `IList<T>`。

泛型 `List<T>` 在与引用类型一起使用时，要求类型参数为句柄类型。在 `for each` 语句中，直接使用类型参数，而不是像迭代弱类型集合时那样使用指向 `Object` 的句柄（参见清单 11-21）。

### 清单 11-21. 使用 for each 和索引进行迭代

```cpp
// list_generic.cpp

using namespace System;

using namespace System::Collections::Generic;

int main()
{
    List<String^>^ list = gcnew List<String^>();
    // 或者 IList<String^>^ list = gcnew List<String^>();
    list->Add("apple");
    list->Add("banana");

    // 使用 for each 运算符进行迭代。
    for each (String^ s in list)
    {
        Console::WriteLine( s );
    }

    // 使用索引进行迭代。
    for (int i = 0; i < list->Count; i++)
    {
        Console::WriteLine("{0} {1}", i, list[i]);
    }
}
```

清单 11-21 的输出如下：

```
apple
banana
0 apple
1 banana
```

除了泛型 `List` 之外，还可以使用泛型 `IList` 接口，如注释中所述。

在继续讨论托管模板之前，让我们再看一个集合类。

## 字典

字典基于键值对提供关联数组功能。*关联数组*是一种数组，其中一种类型（键）用于访问特定的存储值，该值通常属于另一种类型。所有键通常属于同一类型，所有值通常也属于同一类型。“字典”这个名称暗示了一种类比。使用真实的字典，你可以通过单词（键）来查找定义（值）。可以直接使用泛型 `Dictionary<TKey,TValue>` 类，它很可能是实现类似关联数组功能的最佳选择。我们还会在清单 11-22 中使用 `IDictionary` 接口。

### 清单 11-22. 使用字典

```cpp
// dictionary.cpp

using namespace System;

using namespace System::Collections::Generic;

int main()
{
    IDictionary<String^, String^>^ dict;
    dict = gcnew Dictionary<String^, String^>();

    // Add 方法接受键和值。
    dict->Add("hat", "head adornment");
    dict->Add("hot", "at a high temperature");
    dict->Add("hit", "to strike");

    // 在 for each 语句中使用 KeyValuePair 泛型类。
    for each (KeyValuePair<String^, String^>^ pair in dict)
    {
        Console::WriteLine(" {0}: {1}", pair->Key, pair->Value);
    }

    // Remove 方法接受键作为参数。
    dict->Remove("hat");

    // 在 for each 语句中使用 KeyValuePair 泛型类。
    for each (KeyValuePair<String^, String^>^ pair in dict)
    {
        Console::WriteLine(" {0}: {1}", pair->Key, pair->Value);
    }
}
```

清单 11-22 的输出如下：

```
hat: head adornment
hot: at a high temperature
hit: to strike
hot: at a high temperature
hit: to strike
```

当使用 `for each` 语句遍历字典集合时，请使用 `KeyValuePair` 泛型类，如前面的示例所示。

如果未找到键，则会抛出 `KeyNotFoundException`。如果尝试添加重复的键，`Add` 方法会抛出 `ArgumentException`。

## 托管模板

C++/CLI 支持对托管类型使用模板，通常称为*托管模板*。尽管语法非常相似且两者都是参数化类型，但托管模板与泛型在几个方面有所不同。主要区别在于模板在编译时解析，因此运行时将其视为完全指定的类型，而泛型在运行时也保持“泛型”。另一种说法是，对于模板，参数化由编译器处理；而对于泛型，参数化由运行时处理。在本节中，你将详细了解这种差异的影响，但在深入比较托管模板和泛型之前，让我们先看看在托管类型上使用模板的基础知识。

第一个示例，清单 11-23，展示了一个简单的模板类，它是一个 `ref class`。注意语法：先写 `template` 关键字，然后是模板参数列表，接着是任何属性（如果有），最后是 `ref class` 关键字。让我们将托管模板声明放在一个头文件中。该类模板声明了一个成员对象，并通过属性 `InnerObject` 将其公开。在这个简单示例中，该属性行为类似于一个普通属性，但可以让你了解如何在托管类型声明中使用类型参数。

### 清单 11-23. 一个简单的 ref 类模板

```cpp
// managed_template.h

template <typename T>
public ref class CTemplate
{
    T m_obj;
public:
    CTemplate(T obj) { m_obj = obj; }
    property T InnerObject
    {
        T get() { return m_obj; }
        void set(T obj) { m_obj = obj; }
    }
};
```

该模板的实例化方式与我们通常实例化原生模板类的方式相同。

在清单 11-24 中，我们分别使用 `int` 和 `String` 句柄实例化了该类型。

### 清单 11-24. 使用不同类型的模板

```cpp
// managed_templates.cpp

#include "managed_template.h"

using namespace System;

int main()
{
    CTemplate<int>^ ct_int;
    CTemplate<String^>^ ct_string;

    ct_int = gcnew CTemplate<int>(55);
    ct_string = gcnew CTemplate<String^>("test");
    Console::WriteLine("{0} ", ct_int->InnerObject );
    Console::WriteLine("{0} ", ct_string->InnerObject );
}
```

类似地，你可以在托管引用类型、接口和值类型上使用模板的所有其他功能。某些托管类型不能作为模板：你不能声明模板枚举类或委托类型。除此之外，你可以使用非类型模板参数、模板函数、模板实参、偏特化等特性。

# 托管模板的限制与泛型

然而，让我们对清单 11-24 中的模板类进行一个小实验，以说明托管模板的一个重要限制：让我们在两个不同的程序集中编译该模板。我们还将创建一些函数，这些函数接受特化模板类型的参数，这样你就能看到当我们尝试将这些模板类类型传递到程序集边界时会发生什么。我们将创建两个包含托管模板头文件的程序集。其中一个由 `assembly1.cpp`（见清单 11-25）编译而成，它将公开一个类 `CBridge`，其中包含一个以模板为参数的公共静态函数。首先，将 `assembly1.cpp` 编译为可执行文件，然后将其编译为库；再编译 `assembly2.cpp`，它引用了 `assembly1.dll`，并尝试调用公共静态方法 `CBridge::F`，同时传入 `assembly2.cpp` 对托管模板的实例化。

## 清单 11-25：在其公共接口中使用模板类型的程序集

```cpp
// assembly1.cpp

#include "managed_template.h"

using namespace System;

public ref class CBridge

{

public:

static void F(CTemplate<int>^ ct_int)

{

Console::WriteLine("{0} ", ct_int->InnerObject );

}

};

int main()

{

CTemplate<int>^ ct_int;

ct_int = gcnew CTemplate<int>(55);

CBridge::F(ct_int);

}
```

将清单 11-25 中的代码编译为 DLL：

```
cl /clr /LD assembly2.cpp
```

清单 11-26 是 `assembly2.cpp` 的内容。

## 清单 11-26：尝试在另一个程序集中使用模板

```cpp
// assembly2.cpp

#include "managed_template.h"

#using "assembly1.dll"

int main()

{

CTemplate<int>^ ctemplate_int = gcnew CTemplate<int>(67); CBridge^ bridge = gcnew CBridge();

bridge->F(ctemplate_int);

}
```

如果我们尝试按如下方式编译清单 11-26 中的 `assembly2.cpp`：`cl /clr assembly2.cpp`

将会得到类似如下的错误：

```
assembly2.cpp
assembly2.cpp(12) : error C2664: 'CBridge::F' : 无法将参数 1 从
'CTemplate<T> ^' 转换为 'CTemplate<int> ^'

        with
        [
            T=int
        ]

没有可用的用户定义转换运算符，或者
指向的类型不相关；转换需要 reinterpret_cast、C 风格转换或函数风格转换
```

问题出在哪里？你显然可以看到 `CTemplate<T>`（其中 `T = int`）与 `CTemplate<int>` 是相同的，对吧？嗯，并非如此。事实是，编译到第一个程序集中的 `CTemplate<int>` 不被视为与编译到第二个程序集中的 `CTemplate<int>` 是同一类型，因为运行时将它们视为两种不同的类型。编译器不会允许你编译试图这样做的代码。

**底线是，你应该将模板代码限制在 *程序集内部*。**

不要将你的模板类公开为公共类。如果你希望在程序集的公共类和方法中使用参数化类型，请使用泛型类型。你可能会经常发现自己需要为模板类定义一个泛型接口。然后，你可以在程序集边界上使用该泛型接口，并在每个程序集内部自由使用模板类。清单 11-27 展示了如何声明这样的结构。

## 清单 11-27：声明泛型接口

```cpp
// generic_interface.cpp

// 声明泛型接口并编译为 DLL。

// 使用#using 引用编译后的程序集。

// 不要将源文件作为包含文件引用。

generic <typename T>

public interface class IGInterface

{

property T InnerObject;

};
```

与泛型接口不同，模板是在头文件中声明和定义的，如清单 11-28 所示。

## 清单 11-28：为模板声明泛型接口

```cpp
// template_with_generic_interface.h

#using "generic_interface.dll"

template <typename T>

ref class CTemplate : IGInterface<T>

{

T m_obj;

public:

CTemplate(T obj) { m_obj = obj; }

virtual property T InnerObject

{

T get() { return m_obj; }

void set(T obj) { m_obj = obj; }

}

};
```

现在可以重写 `CBridge::F` 函数，使其直接使用泛型接口句柄而非模板类（见清单 11-29）。

## 清单 11-29：使用泛型接口替代模板

```cpp
// template_with_generic_interface.cpp

#include "template_with_generic_interface.h"

using namespace System;

public ref class CBridge

{

public:

static void F(IGInterface<int>^ ct_int)

{

Console::WriteLine("{0} ", ct_int->InnerObject );

}

};
```

现在第二个程序集可以调用 `CBridge::F` 函数。它将通过 `#include` 包含模板，并通过 `#using` 引用泛型接口（以及包含 `CBridge::F` 的其他程序集），如清单 11-30 所示。

## 清单 11-30：成功从其他程序集使用模板

```cpp
// assembly2_with_generic.cpp

#using "generic_interface.dll"

#using "template_with_generic_interface.dll"

#include "template_with_generic_interface.h"

int main()

{

CTemplate<int>^ ctemplate_int = gcnew CTemplate<int>(67); CBridge^ bridge = gcnew CBridge();

bridge->F(ctemplate_int);

}
```

从 `CTemplate` 到 `IGInterface` 的泛型参数的转换是隐式的，因为这相当于从派生类到基接口的简单转换。

语言中同时存在泛型和模板可能会令人困惑。如果只记住一点，那就是：模板适用于程序集内部使用，而泛型应被用于任何跨程序集功能，以及任何跨语言功能。与之互操作的语言也必须支持消费泛型，VB、C# 和 J# 都支持这一点。

你可能还会想，为什么还要使用托管模板呢？泛型在实用性上存在一些限制，尤其是对于那些习惯了 C++ 模板完整表达能力的人来说。泛型不具备模板的许多特性，具体如下：

*   模板支持非类型模板参数；泛型不支持。
*   模板支持特化和偏特化；泛型不支持。
*   模板在数学运算中表现更好；无约束的泛型不允许对未知类型参数使用数学运算符，并且对于原始类型族（如 `int`、`double` 等）没有可行的约束。
*   泛型类型不能像模板那样从类型参数继承。
*   泛型没有与模板元编程等价的功能，即通过编译器进行模板展开来执行操作。
*   模板在实例化时编译；泛型在定义点编译。

最后一点需要进一步解释，因为它对泛型类中允许的代码有深远影响。基本规则是：泛型类不得包含任何无法确保对所有类型参数都能编译通过的代码。请记住，编译器甚至不知道最终可能使用哪些类型作为类型参数。

你可以在今天编译 `G<T>` 并将其部署到某个地方，多年后，有人可以用一个在 `G<T>` 编译时根本不存在的类型来实例化它。如果允许任何代码都能编译，这是不可能实现的。这就是约束在泛型类中如此重要的原因。为了在类型参数上调用方法，编译器必须确保该方法对于可能使用的每个允许的类型参数都是可用的。运行时也必须同样严格地坚持只允许满足约束的类型作为类型参数使用。这与模板形成对比，在模板中，你可以对可能用作类型参数的类型做出各种未声明的假设（例如假设该类型具有某些方法、运算符等），而无需担心，因为你知道当有人试图实例化你的模板时，编译器会用实际使用的类型来检查模板。你不必约束模板类型参数，因为该类型在运行时永远不会保持未知。

为了强调这一点，考虑一个处理数学实体的模板类，它假设类型上存在 `+` 运算符，如清单 11-31 所示。

## 清单 11-31：假设存在运算符的模板

```cpp
template <class T>
ref class A
{
    // 假设 T 支持 + 运算符
    T add(T t1, T t2) { return t1 + t2; }
};
```

如果你想要一个实现此功能的泛型类，你可能需要定义一个接口约束，并将该接口添加到任何要用作类型参数的类型上，如清单 11-32 所示。

## 清单 11-32：使用约束来保证运算符的存在

```cpp
interface class IAddition
{
    static IAddition^ operator+(IAddition^, IAddition^);
};

generic <typename T> where T : IAddition
ref class G
{
    T add(T t1, T t2) { return t1 + t2; }
};
```

当你尝试使用原始类型时，问题就出现了，因为尽管它们可能有 `+` 运算符，但它们并没有实现 `IAddition`。使用模板，你可以直接使用 `+` 运算符而无需约束，如果有人试图用不兼容的类型实例化模板，它根本不会编译，但该模板既可以与 `int` 一起工作，也可以与你定义了 `+` 运算符的类型一起工作。当然还有其他例子说明你何时想使用模板而不是泛型。这是一种权衡，因为模板额外的表达能力确实是以只能通过单个程序集访问模板为代价的，除非你为跨程序集通信设置了泛型接口。

另一方面，在 CLI 环境中编程时，泛型有许多优点。泛型的优势在于显著提高了运行时灵活性，因为你可以使用编译时未曾设想的类型；能够跨程序集边界使用泛型；以及能够与其他 CLI 语言进行互操作。

## 总结

在本章中，你了解了支持参数化类型的两个主要语言特性：泛型和模板。你看到了如何声明、定义和使用泛型函数和类型，以及如何使用约束来允许泛型代码使用指定类型子集的特定功能。你还了解了一系列 .NET Framework 集合类，包括 `ArrayList` 和 `Dictionary`，以及它们相关的辅助类。你学习了泛型和非泛型集合类之间的区别以及何时使用它们，并且你还学习了另一种使用枚举器和 `for each` 语句遍历集合的方法。最后，你了解了托管模板以及它们与泛型之间的区别，并了解了何时使用其中一种。

在下一章也是最后一章中，我将介绍如何使用 C++/CLI 与其他技术进行互操作，包括其他 .NET 语言和本机 C++ 代码。