# 第 4 章 C++/CLI 中的对象语义

**本**章将回到语言本身，介绍对象在 C++/CLI 中的行为方式。

你将进一步了解值类型和引用类型，包括拥有统一类型系统的一些含义。你还将看到如何在托管堆上操作对象，就像它们是自动变量一样，并且确保它们在超出作用域时会被清理。你将研究跟踪引用、对象解引用和复制。你还将探索 C++/CLI 中传递参数的各种方法，并了解如何将 C++/CLI 类型用作返回值。

**引用类型的对象语义**

引用类型的变量，无论是否声明为句柄，其本身都不是对象；它们只是可能指向实际对象或可能未赋值的引用。当首次声明句柄时，不必立即为其赋值。如果未赋值，它将被赋值为“值” `nullptr`，这本质上是经典 C++ 中表示 NULL 或 0 的等效方式。由于句柄可能为空，因此将引用类型作为参数接受的函数在使用对象之前必须始终检查句柄是否为空。任何访问不存在对象的尝试都将导致抛出 `NullReferenceException`。



可以使用赋值运算符（=）来分配引用，因此可以创建多个指向同一对象的句柄。与值类型不同，赋值运算符不会复制对象本身，而只会复制句柄（内部是一个堆地址）。在对象的生命周期内，指向它的句柄数量可能会变得相当大。每当发生赋值操作时，句柄数量就会增加；而当引用变量超出作用域或被重定向到其他对象时，句柄数量就会减少。创建对象的原始句柄并没有什么特殊之处——它可能会超出作用域，但只要对象至少还有一个句柄存在，它就被视为一个存活的对象。最终，可能会出现对象不再拥有任何句柄的时刻。此时，它便成为一个孤立对象。它仍然存在，但在程序中已无法再被访问。垃圾回收器被设计为最终释放该对象所占用的内存。

垃圾回收器在独立的后台线程上运行，并有自己的算法来决定何时清理对象。无法确定对象相对于程序执行何时会被清理。如果需要显式控制对象的清理，有一种方法可以实现，第 6 章将对此进行说明。

**43**

**44**



值类型在许多方面都类似于原始类型。当赋值给另一个变量时，整个对象会逐字节复制。因此，对于大型对象或资源，不建议使用值类型。值类型通常表示一个小的数据聚合，代表一个数量或少量信息。它们通常不用于抽象，并且通常只提供少量成员函数。它们也不参与继承层次结构。我使用“通常”这个词，因为对于何时使用值类型、何时使用引用类型，并没有硬性规定；确实存在一个灰色地带，其中值类型或引用类型都能很好地工作。

值类型总是可以被“装箱”，并像引用类型一样使用，例如，当传递给一个接受对象句柄（Object^）作为参数的函数时，如下一节所述。术语*装箱*指的是在堆上创建一个对象来包含值类型实例。

**统一类型系统的含义**

如第 1 章所述，托管类型系统是统一的。每个托管类型都直接或间接地显式或隐式地继承自一个名为 Object 的类型。这包括所有引用类型、所有值类型的装箱形式，甚至包括内置的原始类型（考虑到这些类型的别名，如 Int32、Char、Double 等）。在第 2 章中，你看到了数组类型如何作为一种对象类型，拥有诸如 Length 之类的属性和方法。

这些方法是 System::Array 类的一部分。事实上，Object 类上也定义了一些方法，每个托管类型都拥有这些方法。清单 4-1 展示了 Object 类型的声明形式，其中列出了可用的公共方法（还有一些受保护的方法，此处未显示）。

**清单 4-1.** *Object 类型*

ref class Object

{

public:

virtual Type^ GetType();

virtual String^ ToString();

virtual bool Equals(Object^);

static bool Equals(Object^, Object^);

static bool ReferenceEquals(Object^);

virtual int GetHashCode();

};

统一类型系统使我们能够创建可操作任何类型对象的函数，只需将 Object 句柄作为参数即可。然后，该函数可以确定对象的类型，并针对该对象执行适当的操作。或者，对于集合类而言，一个以对象句柄作为其元素的单一集合类型可以用于任何类型的对象，尽管你将在第 11 章中看到，泛型集合会更好。一个可能很有用的函数示例是，显示对象的类型以及对象的字符串表示形式。类似于清单 4-2 中的函数，它可以作为一个有用的调试工具。

**清单 4-2.** *将对象显示为字符串*

// debug_print.cpp

using namespace System;

void DebugPrint(Object^ obj)

{

// 出于调试目的，显示对象的类型及其字符串转换结果。

System::Type^ type = obj->GetType();

Console::WriteLine("类型: {0} 值: {1}", type->ToString(), obj->ToString() );

}

这个函数可以用任何托管类型调用，也可以用任何原始类型调用。你可能会觉得在原始类型（如 int）上调用这些方法很奇怪，因此有必要深入探讨一下这是如何实现的。

**隐式装箱和拆箱**

在经典 C++ 中，原始类型不继承自任何东西。它们不是类，只是类型。它们不是对象，也不能被当作对象处理——例如，你不能在它们上面调用方法。而且它们当然也不拥有基类 Object 的所有成员。在托管世界中，当需要将原始类型表示为对象时，它们可以被包装在一个对象中。这种包装被称为*装箱*。每当值类型（可以是原始类型）被转换为对象类型时，无论是通过强制转换为对象句柄，还是通过传递给一个接受 Object 句柄作为参数类型的函数，或者通过赋值给类型为“Object 句柄”的变量，都会发生装箱。当某个不显式继承自 Object 的类型（例如整数）的变量，在上述任何一种情况下被隐式转换为 Object 时，系统会为该变量即时创建一个对象。该操作比涉及裸值类型的操作要慢，因此了解它何时发生是很有益的。

由于装箱是隐式发生的，因此可以在需要时将所有原始类型（实际上是所有托管类型）都视为继承自 Object。考虑清单 4-3 中对 DebugPrint 的调用。

**清单 4-3.** *装箱一个整数类型*

int i = 56;

DebugPrint(i);

String^ s = "光阴似箭，水果爱香蕉。"; DebugPrint(s);

**46**



**清单 4-4.** *将对象拆箱为整数*

// unboxing.cpp

using namespace System;

Object^ f(Object^ obj)

{

Console::WriteLine("在 f 中，参数为 " + obj->ToString() + "。"); return obj;

}

int main()

{

int i = 1;

int j = safe_cast<int>( f(i) ); // 强制转换回 int 以拆箱该对象。

}

清单 4-4 的输出如下：

在 f 中，参数为 1。

在清单 4-4 中，从对象中提取出整数后，返回的对象就不再需要了。该对象随后可能会被垃圾回收，因为指向它的所有句柄都已消失。我认为装箱是一种受欢迎的便利，它允许所有类型以相同的方式被处理；然而，这是有性能代价的。对于像 DebugPrint 这样需要处理各种类型的函数，依赖装箱是很有意义的，因为它很可能不是一个性能关键型函数。对于性能关键的代码，你应该避免不必要的装箱和拆箱，因为创建对象是不必要的开销。



装箱操作发生在值类型转换为对象时，而不仅仅是在函数调用的上下文中。例如，强制转换为 Object 就会导致装箱转换。

int i = 5;

Object^ o = (Object^) i; // 装箱转换

除了转换之外，即使是字面值也可以被视为对象并调用其方法。以下代码会导致从 int 到 Object 的装箱转换：Console::WriteLine( (100).ToString() );

总而言之，值类型的隐式装箱和拆箱使得值类型可以像引用类型一样被处理。你可能会想，是否有一种方法可以将引用类型视为值类型，至少在某些方面如此。引用类型可以模拟的值类型的一个方面是其确定性的作用域。如果它们是类的成员，则会在函数作用域结束时被清理和销毁。出于我将描述的各种原因，你可能希望你的引用类型表现出这种行为。在下一节中，你将看到如何实现这一点。

**栈语义与堆语义**

如你所知，在 C++ 程序中，变量可以在*栈上*或*堆上*声明。它们所在的位置与这些对象的生命周期密不可分。你刚刚看到了值类型如何被视为堆对象，实际上它们被包装在位于堆上的对象中。这引出了一个问题：反过来是否可能成立？引用类型能否存在于栈上？

在我们深入探讨之前，先来看一个例子，这将帮助你理解为什么需要这种行为。

在下面的例子中，我们有一个植物学数据库。这是一个关于植物信息的大型数据库。对于像我这样的植物爱好者来说，这个数据库是一个关于数千种树木、灌木、藤本植物、水果、蔬菜和花卉的植物学知识和栽培要求的宝库。它同时也是一个被数千人频繁访问的数据库，并且对该数据库的并发连接数有硬性限制。访问该数据库的关键代码之一位于一个名为 CPlantData 的类中，该类提供植物信息。我们的任务是使用 C++/CLI 重写这个类，作为对该数据库进行新的托管访问代码的一部分（参见清单 4-5）。有一个名为 PlantQuery 的静态函数负责处理数据请求。作为一个原生类，它在栈上创建一个 DBConnection 对象，使用该连接查询数据库，然后在函数退出时允许析构函数关闭连接。

**清单 4-5.** *访问植物学数据库*

// PlantQuery.cpp

class Recordset;

class DBConnection

{

public:

DBConnection()

{

// 打开连接。

// ...

}

void Query(char* search, Recordset** records)

{

// 查询数据库，生成记录集。

// ...

}

~DBConnection()

{

// 关闭连接。

// ...

}

};

**48**



{

public:

static void PlantQuery(char* search, Recordset** records)

{

DBConnection connection;

connection.Query( search, records);

} // 在此调用 connection 的析构函数

};

这里有必要从哲学角度稍作探讨。栈和堆在编程语言和内存模型的实现与演变方式上有着历史渊源。栈对象和堆对象在生命周期上存在显著差异。栈对象生命周期短，在声明它们的块结束时被释放。它们本质上是局部变量。堆对象可以存活更长时间，并且不与任何特定的函数作用域绑定。C++/CLI 的设计理念是，栈变量或堆变量的语义概念可以与给定变量在栈或堆上的实际内存实现相分离。另一种看待方式是，由于我们拥有不能存在于栈上的引用类型，我们希望鱼与熊掌兼得。我们希望引用类型具有栈变量的语义。考虑到这一点，让我们看看前面例子的托管版本。

如果你直接按字面翻译代码，将原生类 DBConnection 和 PlantData 实现为托管类型，你的代码将类似于清单 4-6。

**清单 4-6.** *使用托管类访问植物学数据库*

// ManagedPlantQuery.cpp

using namespace System;

ref class Recordset;

ref class DBConnection

{

public:

DBConnection()

{

// 打开连接。

// ...

}

Recordset^ Query(String^ search)

{

// 查询数据库，生成记录集，

// 并返回记录集的句柄。

// ...

}



~DBConnection()

{

// 关闭连接。

// ...

}

};

ref class PlantData

{

public:

static Recordset^ PlantQuery(String^ search)

{

DBConnection^ connection = gcnew DBConnection();

return connection->Query( search );

}

};

如果你在生产环境中使用这段代码，你会遇到一个问题：那个连接数有限的大型植物学数据库经常耗尽可用连接，导致人们难以访问数据库。根据数据库和数据访问实现的不同，这可能意味着连接被拒绝，或者由于数据访问代码被阻塞等待连接而导致系统出现显著延迟。而这一切都是因为托管对象的销毁并非发生在函数退出时，而是仅在垃圾回收器觉得需要清理它们的时候。事实上，你会发现即使对象最终被清理，上述代码中的析构函数也根本不会被调用。相反，如果存在一个所谓的*终结器*，垃圾回收器会调用它来负责清理工作。

你将在第 6 章中了解更多相关信息。

显然，控制变量何时离开作用域并被销毁的能力是必要的。

打开数据库连接或阻塞通信通道（如套接字）的对象应在不再需要时立即释放这些资源。对于原生 C++ 程序员来说，解决这个问题的方法可能是在栈上创建变量，并确保其释放资源的析构函数在函数结束时被调用。

在托管环境中，当引用类型根本无法在栈上创建时，我们能做些什么呢？

有几种方法可以解决这个问题。例如，在清单 4-6 的代码中，我们可以插入一个显式的 delete，如清单 4-7 所示。

**清单 4-7.** *使用显式 Delete*

static Recordset^ PlantQuery(String^ search)

{

DBConnection^ connection = gcnew DBConnection();

Recordset^ records = connection->Query( search );

delete connection;

return records;

}

**50**




这样做是可行的，但我们现在发现自己必须记得调用 delete。另一种可能性是将 DBConnection 设为值类型。值类型在特定作用域内创建，而非堆上，因此这是一种可能的解决方案，意味着当封闭作用域（可能是栈帧或封闭对象）终止时，对象会被自动清理。

然而，值类型无法定义自己的构造函数和析构函数，因此在这种情况下行不通，而且实际上过于局限，无法作为通用解决方案。我们真正想要的是拥有确定性生存期的引用类型。

如果你是 C# 程序员，你会知道在该语言中为引用类型提供确定性生存期的方法是 using 语句。C# 中的 using 语句涉及创建一个块，并将对象的作用域定义为该块的局部范围。当块退出时，会调用对象上的清理方法，该方法类似于析构函数，用于释放任何资源。这很好用，但为了能在 using 语句中使用，对象必须实现一个接口 `IDisposable` 和一个方法 `Dispose`，该方法执行清理工作。

`Dispose` 方法在块退出时被调用。C# 方法的主要缺点是程序员会忘记实现 `IDisposable`，或者实现不正确。

C++ 程序员已经熟悉创建在函数结束时被销毁的对象。因此，C++/CLI 语言没有要求你为实现销毁的所有内容实现接口并定义块，而是允许你使用具有栈语义的引用类型。像使用栈上变量一样使用变量是 C++ 编程方法论中不可或缺的一部分，因此 C++/CLI 被设计为能够创建托管对象实例（在堆上），但将其视为栈上对象，并在块结束时调用析构函数。

在清单 4-8 中，我们正在打开一个到植物信息数据库的连接，并使用栈语义创建 `DBConnection` 类，尽管它是堆上的引用类型。

**清单 4-8.** *将堆上的对象视为栈上的对象*

```cpp
// ManagedPlantQuery2.cpp

using namespace System;

ref class Recordset;

ref class DBConnection

{

public:

DBConnection()

{

// 打开连接。

// ...

}

Recordset^ Query(String^ search)

{

// 查询数据库，生成记录集，

// 并返回指向记录集的指针。

// ...

}



~DBConnection()

{

// 关闭连接。

// ...

}

};

ref class PlantData

{

public:

static Recordset^ PlantQuery(String^ search)

{

DBConnection connection;

return connection.Query( search);

}

};
```

如果你使用栈语义，你操作的对象实际上在堆上，但变量不作为句柄类型使用。编译器在这里所做的可以称为句柄戏法，如果你能原谅这个表达的话。从运行时的角度来看，使用栈语义和堆语义发出的实际 IL 代码差别不大——在这两种情况下，你都在操作对堆对象的引用。不同的是你使用的语法，以及关键的是，在函数结束时析构函数的执行。总结来说，堆分配的对象在块结束时立即被删除，而不是惰性地进行垃圾回收，因此，析构函数在删除时立即被调用。

**Delete 和栈语义的陷阱**

栈语义适用于引用类型，但不适用于 `String` 或数组类型。这两种都是内置的特殊类型，并非设计为以这种方式使用。请考虑清单 4-9。

**清单 4-9.** *误解栈语义*

```cpp
// string_array_stack_semantics.cpp

using namespace System;

int main()

{

String s = "test"; // 错误

array<int> a; // 错误

}
```

清单 4-9 的输出如下所示：

**52**




Microsoft (R) C/C++ 优化编译器 版本 14.00.50727.42  
用于 Microsoft (R) .NET Framework 版本 2.00.50727.42  
版权所有 (C) Microsoft Corporation。保留所有权利。  

string_array_stack_semantics.cpp  
string_array_stack_semantics.cpp(7) : 错误 C3149: “System::String”：在此处使用此类型时，必须带有顶级“^”  
string_array_stack_semantics.cpp(8) : 错误 C3149: “cli::array<Type>”：在此处使用此类型时，必须带有顶级“^”  
with  
[  
Type=int  
]  

误用这些语义存在风险，尤其是当你使用 `%` 运算符获取堆栈语义变量的基础句柄时。你必须小心，确保在函数终止后，没有指向该堆栈对象的句柄被保留。如果你确实保留了一个指向该对象的句柄，然后尝试访问该对象，你可能会在无提示的情况下访问一个已被销毁的对象。  

在托管对象上调用 `delete` 也存在同样的危险。你应该尽量仅在能够确保没有其他对象持有指向你正在删除的对象的句柄时，才使用 `delete`。  

**一元 % 运算符和跟踪引用**  

假设你希望使用堆栈语义，但你仍然有一个接受句柄类型的函数。  

假设我们必须在 `PlantQuery` 函数中调用一个名为 `Report` 的方法，而该方法接受一个指向 `DBConnection` 对象的句柄。既然我们正在使用堆栈语义，我们就没有句柄类型，只有一个裸对象。清单 4-10 是我们想要调用的函数。  

**清单 4-10.** *一个需要句柄的方法*  

void Report(DBConnection^ connection)  
{  
    // 记录与此连接相关的信息。  
    // ...  
}  

为了调用此方法，你需要传递一个句柄，而不是实例变量，作为 `connection` 参数。你必须使用一元 `%` 运算符将实例变量转换为句柄，例如，将变量传递给一个接受句柄的函数（参见清单 4-11）。  

`%` 运算符类似于托管类型的取地址运算符，它返回一个指向该对象的句柄，就像经典 C++ 中的取地址运算符 (`&`) 返回一个指向该对象的指针一样。取地址运算符 (`&`) 用于基本类型（如 `int`），尽管你仍然可以将其赋值给跟踪引用。对于引用类型和值类型的实例，使用 `%` 运算符代替取地址运算符。  



**清单 4-11.** *使用 % 运算符*  

public ref class PlantData  
{  
public:  
    static Recordset^ PlantQuery(String^ search)  
    {  
        DBConnection connection;  
        Report(%connection);  
        return connection.Query( search);  
    }  
};  

你当然可以看出，`%` 运算符是原生类型中 `&` 运算符的托管对应物。这种类比也扩展到了 `&` 符号的另一种用法，即表示引用。与跟踪句柄类似，你可以使用 `%` 来声明一个跟踪引用。与句柄一样，当垃圾回收器移动它所引用的对象时，跟踪引用也会随之更新。跟踪引用在用途上比原生引用更受限制。它们可以在函数参数中使用，也可以在堆栈上声明，但不能声明为类的成员。它们可用于引用句柄、值类型或值类型成员，但不能直接用于引用引用类型的对象（与通过句柄引用相对）。声明并赋值给一个变量可能如下所示：  

int i = 110;  
int% iref = i;  
R r;  
R% r_ref = r;  

就像经典的 C++ 引用一样，跟踪引用是对现有对象的另一个引用，因此如果你通过该引用更改对象的值，并通过其他方式（例如上述示例中的变量 `i` 本身）访问该对象，该值也会被更改。仍然只有一个值。图 4-1 展示了内存中发生的情况。  

**图 4-1.** *指向托管堆上同一对象的句柄和跟踪引用*  

**54**



借助跟踪引用，我们可以将句柄作为参数返回，而非使用返回值。由于函数只能有一个返回值，这种做法非常实用。在经典 C++中，你可能需要使用双重间接引用来实现相同功能。代码清单 4-12 展示了句柄的跟踪引用用法，它允许在函数内部设置句柄，并在函数外部保留其新值。

**代码清单 4-12.** *使用跟踪引用*

void Query(String^ search, Recordset^% records)

{

// 查询数据库，生成记录集，

// 并将 records 句柄指向该记录集。

records = gcnew Recordset();

}

该函数的调用方式如代码清单 4-13 所示。

**代码清单 4-13.** *调用包含跟踪引用的函数*  
static Recordset^ PlantQuery(String^ search)

{

DBConnection connection;

Recordset^ records;

connection.Query( search, records );

return records;

}

此示例是跟踪引用的典型应用。如果没有跟踪引用，你可以在函数内修改对象并保留这些修改，但无法让句柄引用一个完全不同的对象，也无法将其赋值为新创建的对象。

**解引用句柄**

在经典 C++中，使用 * 运算符解引用指针。C++/CLI 中的句柄也是如此。随后对非句柄变量的赋值将导致副本的创建。

解引用后的句柄可以赋值给跟踪引用，而不会创建副本。如果创建副本，则必须定义复制构造函数。请记住，引用类型不会像本机类型那样自动定义复制构造函数。代码清单 4-14 展示了基本语法。

**代码清单 4-14.** *解引用句柄*

R^ r_handle = gcnew R();

R r_auto = *r_handle; // 使用复制构造函数

R% r_ref = *r_handle; // 不复制



**复制构造函数**

复制构造函数将跟踪引用（%）作为参数，如代码清单 4-15 所示。

**代码清单 4-15.** *在复制构造函数中使用跟踪引用*

// passing_with_copy_ctor.cpp

using namespace System;

ref class R

{

int val;

String^ str;

public:

property int Value

{

int get() { return val; }

void set(int i) { val = i; }

}

property String^ Label

{

String^ get() { return str; }

void set(String^ s) { str = s; }

}

R(int val_in, String^ label) : val(val), str(label)

{ }

R(const R% r)

{

// 复制 R 的元素。

// Value 是值类型，因此会被复制。

val = r.val;

// 字符串是不可变的，因此

// 即使在复制构造函数中，

// 引用复制也能正常工作。

str = r.str;

}

};

与经典 C++不同，托管类不会自动生成默认复制构造函数，因此你需要显式定义一个复制构造函数才能使用这种参数传递方式。复制构造函数的参数通常声明为 const，尽管语言本身并不强制要求。如果确实使用 const 引用作为参数，则不能在复制构造函数中使用属性，因为属性接受非常量参数。解决方案是在复制构造函数体中直接使用字段，如代码清单 4-15 所示。

**56**



在处理跟踪引用、句柄解引用等操作时，如果你了解编译器如何判断给定表达式可以出现在赋值语句的左侧还是右侧，就能更轻松地理解其工作原理。在经典 C++中，可寻址的表达式可以出现在赋值语句的左侧。可寻址实体是指具有关联内存地址、可以存入值的实体。这种实体称为*左值*（见代码清单 4-16）。其他不能赋值的表达式则称为*右值*。它们可以出现在赋值语句的右侧，但不能出现在左侧。

**代码清单 4-16.** *使用左值*



// lvalues.cpp

int main()

{

int i;

int j = 10; // "int j" 是一个左值。

i = 15; // "i" 是一个左值。

15 = 10; // 错误：15 不是一个左值！

}

C++/CLI 引入了 *gc-左值* 的概念，这是一种具有托管堆地址的左值。

所有 gc-左值都是左值，但并非所有左值都是 gc-左值。实际上，这意味着你始终可以使用 gc-左值来表示托管数据或本机数据，但不能使用普通左值来表示托管数据。gc-左值与一般的左值不同，因为值的地址可能会改变，它可能被垃圾回收过程移动；普通左值无法跟踪这一点。因此，为了确保类型安全，编译器不允许左值表示托管堆上的地址。*gc-右值* 是一个可以作为托管堆地址目标的实体——它们可以出现在赋值表达式的右侧，而左侧是一个 gc-左值。

不能使用本机引用或本机指针来引用 gc-左值；相反，必须使用句柄或跟踪引用来表示 gc-左值。由于值类型可能存在于栈上，也可能存在于托管堆对象内部，因此它们是否被视为 gc-右值取决于它们的存储位置。

清单 4-17 展示了各种情况。

**清单 4-17.** *GC-左值和 GC-右值*

// gc_lvalues.cpp

value struct V

{

int i;

};

C H A P T E R 4 ■ O B J E C T S E M A N T I C S I N C + + / C L I **57**

ref class R

{

public:

V m_v;

};

R^ GetRHandle() { return gcnew R(); }

int main()

{

// i 是一个左值，12 是一个右值。

int i = 12;

// 左值 i2；此处 i 被用作右值。

// 左值始终可以用作右值。

int i2 = i;

V v; // 栈上的值类型

R r; // 引用类型（位于托管堆上，但具有栈语义） int& i3 = i; // 本机引用：一个左值

int% i4 = i; // 跟踪引用：左值可以被赋值为 gc-右值。

int& i5 = v.i; // 正确：v.i 是一个基于栈的对象。

int& i6 = r.m_v.i; // 非法：r 是一个基于托管堆的对象。

i4 = v.i; // 正确：i4 是一个 gc-左值。

R^ r1, ^r2; // r1 和 r2 是 gc-左值。

// gcnew R() 是一个 gc-右值。

r1 = gcnew R();

// GetRHandle() 也是一个 gc-右值。

r2 = GetRHandle();

R% r3 = *r1; // 一个 gc-左值 r3 被赋值为 gc-右值 *r1。

}

编译清单 4-17 会产生以下错误：

Microsoft (R) C/C++ Optimizing Compiler Version 14.00.50727.42

for Microsoft (R) .NET Framework version 2.00.50727.42

Copyright (C) Microsoft Corporation. All rights reserved.

gc_lvalues.cpp

gc_lvalues.cpp(32) : error C2440: 'initializing' : cannot convert from 'int' to

'int &'

An object from the gc heap (member of a managed class) cannot be converted to a native reference

**58**

C H A P T E R 4 ■ O B J E C T S E M A N T I C S I N C + + / C L I 关于如何持有对象的引用，有一个有趣且有用的变体值得了解：`auto_handle`，它用于那些你希望像自动变量一样处理，但并非在函数中创建，而是来自函数调用结果的托管类型。

**auto_handle**

假设你想使用栈语义，但又需要从函数调用中获取实例，而不是自己创建。一个典型的例子是，使用函数调用（有时称为*对象工厂*）来创建实例并返回它们的句柄。

你可以通过 `auto_handle` 来实现这一点，它是一个行为类似于自动变量的句柄。

`auto_handle` 是一个“托管模板”——应用于引用类型的模板。你将在第 11 章中了解更多关于托管模板的内容。`auto_handle` 模板接受一个参数：句柄的类型。清单 4-18 展示了一个示例。

**清单 4-18.** *使用 auto_handle*

// auto_handle.cpp

#include <msclr\auto_handle.h>

using namespace System;

using namespace msclr;

ref class DBConnection

{

public:

bool Open()

{

// 打开数据库连接（实际代码已省略）。

// ...

return true;

}

void Close()

{

// 关闭数据库连接。

// ...

}

};



ref class PlantData

{

DBConnection^ connection;

int id;



PlantData(int i) : id(i)

{

if (connection->Open() == true)

{

Console::WriteLine("已为 id {0} 打开连接。", id);

}

}

public:

static PlantData^ GetPlantData(int id)

{

return gcnew PlantData(id);

}

void Use()

{

Console::WriteLine("正在使用 id {0}。", id);

// 查询数据库。

// 更新记录等。

}

~PlantData()

{

connection->Close();

Console::WriteLine("正在关闭 id {0} 的连接。", id);

}

};

// 使用栈语义：析构函数被调用。

void f_stack(int i)

{

auto_handle<PlantData> data = PlantData::GetPlantData(i); data->Use();

}

int main()

{

f_stack(1);

}

输出结果验证了当 auto_handle 超出作用域时，析构函数被调用：已为 id 1 打开连接。

正在使用 id 1。

正在关闭 id 1 的连接。

**60**



**参数传递**

与经典 C++ 一样，C++/CLI 支持按值和按引用传递参数。让我们回顾一下经典 C++ 中这是如何工作的，如清单 4-19 所示。按值传递参数意味着函数获得该值的一个副本，因此任何操作都不会影响原始对象。

按引用传递参数意味着对象不会被复制；相反，函数获得原始对象，因此该对象可能会被修改。在 C++ 中，通过引用（&）传递的参数是按引用传递的。也就是说，对象不会被复制，并且在函数中对对象所做的任何更改都会在函数返回后反映到该对象中。

**清单 4-19.** *经典 C++ 中的按值和按引用传递*

// parameter_passing.cpp

void byvalue(int i)

{

i += 1;

}

void byref(int& i)

{

i += 1;

}

int main()

{

int j = 10;

System::Console::WriteLine("原始值: " + j); byvalue(j);

System::Console::WriteLine("按值传递后: " + j); byref(j);

System::Console::WriteLine("按引用传递后: " + j);

}

清单 4-19 的输出结果为



原始值: 10

按值传递后: 10

按引用传递后: 11

因为只有按引用传递参数的版本才会影响外部作用域中 j 的值。

图 4-2 展示了按值和按引用传递的基本特征。

**图 4-2.** *左侧显示了 main 方法中的对象；右侧显示了函数 byvalue 中这些值的副本，以及函数 byref 中对原始值的本机引用。*

当涉及指针时，规则是相同的，但思考起来可能稍微复杂一些。让我们回到 C 编程语言占据主导地位的时代。

考虑一个有点危险的 C 函数，如清单 4-20 所示，它接受一个指针作为参数。

**清单 4-20.** *一个危险的 C 函数*

void stringcopy(char* dest, char* src)

{

while (*dest++ = *src++);

}

指针 src 在函数内部被修改，但这不会影响函数外部的值，因为指针是按值传递的。在那些需要修改指针的情况下，在 C 中，你会使用双重指针（参见清单 4-21）。

**62**



// double_pointer.cpp

#include <malloc.h>

int newstring(void** new_buffer)

{

*new_buffer = malloc( 1024 );

if (! *new_buffer) return -1;

return 1;

}



这仍然是按值传递，因为指针的地址被复制了。当 C++引入引用后，按引用传递参数成为可能。例如，清单 4-22 中的代码递增了一个传入的整数。

**清单 4-22.** *按引用传递*

// passing_reference.cpp

void increment(int& i)

{

i++;

}

如果你想在经典 C++中按引用传递指针，你会使用 *&，即对指针的引用。

void modify_pointer(CClass*& ptr);

这些结构在 C++/CLI 托管世界中也有对应物。参数列表中的句柄符号用于按引用传递的对象。

void g(R^ r);

这是传递引用类型的常规方式。这种默认方式有多个合理原因。首先，对于较大的对象，按值传递开销很大。原始类型和值类型通常很小，按值传递的开销不大，因此值类型通常按值传递，如下所示：

void f(V v);

图 4-3 展示了值类型和引用类型被传递给函数的典型情况。由于函数退出时局部数据会被释放，对局部数据（无论是局部值类型还是局部句柄）的任何更改都不会反映到函数外部。传递给函数的值类型会创建一个副本，在此例中声明为 f(V v_local)，并通过表达式 f(v) 传入一个值。图 4-3 还展示了一个引用类型被传递给声明为 g(R^ r_local) 的函数，并通过表达式 g(r) 传入一个句柄。g 中的局部句柄指向托管堆上的同一个对象。



**图 4-3.** *传递给函数的值类型和引用类型* **按值传递引用类型**

要按值传递引用类型对象，请省略句柄符号，如清单 4-23 中函数 h 的声明所示。虽然这对值类型来说是正常的，但只要引用类型具有复制构造函数，它也可以用于引用类型。

**清单 4-23.** *按值传递引用类型*

// pass_by_value.cpp

using namespace System;

ref struct R

{

R()

{

val = 1;

}

// 复制构造函数

R( R% r)

{

val = r.val;

}

property int val;

};

**64**



// R 按值传递（无 ^）

void f(R r_local)

{

// 修改 r 但不影响外部作用域。

r_local.val = 2;

Console::WriteLine("在 f 内部: " + r_local.val);

}

int main()

{

R r;

f(r);

Console::WriteLine("在 f 外部: " + r.val);

// 相同的代码，使用堆语义

R^ rhat = gcnew R();

f(*rhat); // 解引用句柄。

Console::WriteLine("在 f 外部: " + rhat->val);

}

清单 4-23 的输出如下：

在 f 内部: 2

在 f 外部: 1

在 f 内部: 2

在 f 外部: 1

图 4-4 展示了这种参数传递方式在内存中的情况。

**图 4-4.** *main 方法声明了 R r 并按值传递给 f(R r_local)。复制构造函数被调用，在托管堆上创建了另一个引用类型对象的副本。*



**按引用传递值类型**

通常按值传递的参数（如原始类型和值类型）可以通过在参数声明中使用 % 符号来按引用传递。如果你想编写一个更改值类型的函数，这很有用，如清单 4-24 所示。

**清单 4-24.** *在函数中更改值类型*

// pass_by_ref.cpp

using namespace System;

value class Pair

{

public:

int x;

int y;

};

void swap_values(Pair% pair)

{

int temp = pair.x;

pair.x = pair.y;

pair.y = temp;

}

int main()

{

Pair p;

p.x = 5;

p.y = 3;

Console::WriteLine("{0} {1}", p.x, p.y);

swap_values(p);

Console::WriteLine("{0} {1}", p.x, p.y);

}

清单 4-24 的输出如下所示：

5 3

3 5

图 4-5 展示了前面示例的内存布局。

**66**





**临时句柄**

在清单 4-12 中，你看到了如何使用 `^%` 间接寻址通过引用传递句柄。在清单 4-25 中，你会看到，如果你使用跟踪引用运算符 (`%`) 为对象创建一个句柄，那么一个具有堆栈语义的引用类型对象不会受到一个接受句柄引用的函数的影响。这是因为通过 `%` 运算符获得的句柄是一个不同的临时句柄。因此，具有堆栈语义的对象始终代表原始对象，所以你可以确信在代码块结束时正确的对象会被清理。

**清单 4-25.** *C++/CLI 堆栈语义*

```cpp
// pass_by_ref2.cpp

// 此示例说明具有堆栈语义的
// 引用类型不能被一个操作句柄引用的函数重定向。

using namespace System;

ref struct R
{
    property int A;
    R(int a) { this->A = a; }
};

// 接受一个句柄的引用
void reset_handle(R^% r)
{
    r = gcnew R(5);
}

int main()
{
    R r(2); // 堆栈语义
    reset_handle(%r); // 使用 % 创建一个句柄。
    // 输出为 2，因为传递给 f 的句柄
    // 是一个临时句柄，所以它没有被函数 f 改变。
    Console::WriteLine("Value: {0}", r.A);
}
```

深入理解参数传递的语义是值得的。运用你目前所学的知识，看看你是否能预测出清单 4-26 的输出。

**清单 4-26.** *这段代码输出什么？*

```cpp
// pass_by_ref3.cpp

// 此示例需要仔细思考。
// 你能弄清楚最终的输出
// 是什么吗？

using namespace System;

ref struct R
{
    property int A;
    R(int a) { this->A = a; }
};

// 接受一个句柄的引用。此函数
// 在对象上设置属性值，然后
// 覆盖该对象！
// 调用作用域中的对象
// 的值会是 3，还是 5，或者会保留其
// 原始值？

void reset_handle(R^% r)
{
    r->A = 3;
    r = gcnew R(5);
}

int main()
{
    R r_stack(1); // 堆栈语义
    R^ r_heap = gcnew R(2); // 堆语义
    reset_handle(%r_stack); // 使用 % 创建一个句柄。
    reset_handle(r_heap);
    Console::WriteLine("Final value, stack semantics: {0}", r_stack.A);
    Console::WriteLine("Final value, heap semantics: {0}", r_heap->A);
}
```



堆栈语义变量在传入函数之前，使用一元 `%` 运算符被转换为一个句柄。该函数操作的是该句柄的引用。通过这个句柄改变对象确实会影响该对象，因为对象本身从未被复制。随后重置对象句柄的操作会影响堆句柄（因为它是直接传入的），但不会影响使用一元 `%` 运算符创建的、指向堆栈对象的临时句柄。因此，堆栈变量仍然指向原始对象，其属性值被设置为 3，而堆变量则指向一个属性值为 5 的新对象。所以清单 4-26 的输出如下：

```
Final value, stack semantics: 3
Final value, heap semantics: 5
```

**将值类型作为句柄传递**

值类也可以在参数列表中作为句柄使用。如果你使用指向值类的句柄作为参数，你也需要使用一元 `%` 运算符来传递该值。这会创建一个函数使用的临时副本。如果你在函数中修改该对象，这些更改在函数外部不会持久存在（参见清单 4-27）。

**清单 4-27.** *使用指向值类型的句柄*

```cpp
// handle_to_valuetype.cpp

using namespace System;

value struct V
{
    int a;
    int b;
};

// 接受一个指向值类型的句柄的函数
void f(V^ v)
{
    v->a = 10;
    v->b = 20;
}

int main()
{
    V v;
    v.a = 1;
    v.b = 2;
    f(%v); // 创建 v 的一个副本
    Console::WriteLine("{0} {1}", v.a, v.b);
}
```





清单 4-27 的输出结果为

1 2

这表明原始值类型并未因函数调用而改变。

理解这一点的关键在于：引用类型和值类型都支持通过句柄或对象进行参数传递。对于引用类型而言，这两种方式存在实质性差异。

当以句柄形式传递时，它们按引用传递。当以对象形式传递时，它们按值传递。另一方面，值类型无论语法中是否涉及句柄、对象（甚至句柄的引用），始终按值传递。不过，可以通过跟踪引用参数类型实现按引用传递，如清单 4-28 所示。

**清单 4-28.** *按引用传递值类型*

// valuetype_trackingref.cpp

using namespace System;

value struct V

{

int a;

int b;

};

void f(V% v)

{

v.a = 10;

v.b = 20;

}

int main()

{

V v;

v.a = 1;

v.b = 2;

f(v);

Console::WriteLine("{0} {1}", v.a, v.b);

}

清单 4-28 的输出结果如下：

10 20

**70**



**参数传递语义总结**

表 4-1 总结了参数传递的语义。

**表 4-1.** *参数传递语义*

**函数签名**

**参数类型**

**使用此语法**

**语义**

**在调用代码中**

f(R r)

引用类型的句柄

f(*handle)

复制对象（需要

(R^ handle)

复制构造函数）。

f(R r)

具有堆栈语义的引用类型

f(obj)

复制对象（需要

(R obj)

复制构造函数）。

f(R^ r)

引用类型的句柄

f(handle)

不复制对象；复制句柄。

(R^ handle)

f(R^ r)

具有堆栈语义的引用类型

f(obj)

不复制对象。

(R obj)

f(R^% r)

引用类型的句柄

f(handle)

不复制句柄。

(R^ handle)

f(R^% r)

具有堆栈语义的引用类型

f(%obj) 复制句柄。

(R obj)

f(V v)

值类型

f(obj)

复制对象。

f(V^ v)

值类型

f(%obj)

复制对象。

f(V^% v)

值类型

f(%obj)

复制对象。

f(V% v)

值类型

f(obj)

不复制对象。

**返回值的注意事项**

句柄可用作返回值，就像指针一样。只要注意不返回临时变量的引用，跟踪引用也可用作返回值。

在函数调用结束时将被销毁的对象（例如使用堆栈语义声明的引用类型）不应作为跟踪引用返回，因为当函数作用域结束时它们会被销毁。如果返回类型是对象类型（而非句柄），则必须具有复制构造函数。清单 4-29 展示了多种返回值场景。



**清单 4-29.** *返回值*

// return_values.cpp

using namespace System;

ref class R

{

bool destroyed;

public:

R() { }

R(const R% r) { } // 复制构造函数

R% GetTrackingRefMF();

void PrintR()

{

if (destroyed)

Console::WriteLine("使用已销毁的对象！"); else

Console::WriteLine("R");

}

~R() { destroyed = true; }

};

value struct V

{

int a;

int b;

};

// 句柄返回值：正确

R^ GetHandle()

{

// 创建一个新的 R。

R^ r = gcnew R();

// 返回它。

return r;

}

// 返回局部变量的引用。

// -- 应避免

R% GetTrackingRef()

{

// 创建一个新的 R。

R^ r = gcnew R();

return *r; // 编译器警告

}

**72**



// 返回局部变量的引用。

// -- 应避免

R% GetTrackingRef_Bad()

{

R r;

return r; // 编译器警告

}

// 正确：返回非临时引用。

R% R::GetTrackingRefMF()

{

return *this;

}

// 值类型返回值：正确

V GetValue()

{

V v;

v.a = 100;

v.b = 54;

// 值被复制。

return v;

}

// 具有堆栈语义的返回值。

// 需要复制构造函数

R GetR()

{

R r;

return r; // 需要复制构造函数

}

int main()

{

// 有效用法：

R^ r1 = GetHandle(); // 正确

R% r2 = r1->GetTrackingRefMF(); // 正确

V v1 = GetValue(); // 正确

Console::WriteLine("{0} {1}", v1.a, v1.b);

R r3 = GetR(); // 仅当 R 有复制构造函数时正确



// 在 GetTrackingRef 函数中使用跟踪引用可行，

// 但使用句柄同样可行，并且可以消除函数声明中的编译器警告。

R% r4 = GetTrackingRef();

r4.PrintR();

// 在此处使用跟踪引用不正确

// 因为析构函数已被调用。

R% r5 = GetTrackingRef_Bad();

r5.PrintR();

}

清单 4-29 的输出如下所示：

100 54

R

使用已销毁的对象！

这段代码展示了使用句柄、引用和值类型的几种返回值可能性。正如在经典 C++中返回局部变量的引用并非好习惯一样，在 C++/CLI 中返回局部变量的跟踪引用也不是好主意，因为局部变量的析构函数会被调用，导致调用者获得一个指向已销毁对象的引用。相反，应创建一个永久对象（使用 gcnew）并返回句柄。这对 C#程序员尤其重要，因为 C#允许从函数返回引用。这在 C#中可行，因为 C#没有引用类型的堆栈语义概念。

**总结**

在本章中，你学习了引用类型和值类型，以及代码中引用对象的多种不同方式。你看到了这些方法之间的语义差异，包括具有堆和栈语义的对象、跟踪引用、解引用句柄、复制对象、gc 左值和 auto_handle 模板。你还学习了以各种方式传递参数、C++/CLI 句柄和跟踪引用作为函数参数的行为，以及使用句柄和引用作为返回值。

接下来，你将学习一些基础但特殊的类型：字符串、数组和枚举。

