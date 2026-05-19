# 第 10 章 封装本机库



**最后两章**涵盖了关于 C++/CLI 互操作的细节。这些特性不仅有助于用托管库中的功能扩展现有项目（如第 7 章所述），而且在你希望为原生库提供一个托管接口，以便其他 .NET 语言使用时也很有用。

封装原生库有多种不同的场景。你可以封装一个源代码可控的库，可以封装 FCL 尚未覆盖的部分 Win32 API，甚至可以封装一个第三方库。你封装的库可以实现为静态库或 DLL。此外，被封装的库可以是 C 库或 C++ 库。本章将为你提供实用建议、针对所有提及场景的通用推荐，以及一些具体问题的指导。

**前期考虑**

在开始编写代码之前，你应该考虑封装原生库的不同方案，以及每种方案对你和库的使用者所带来的影响。

**应该将封装类型实现在单独的 DLL 中，还是将它们集成到原生库项目中？**

如第 7 章所述，你可以通过编译为托管代码的文件来扩展 Visual C++ 项目。起初，将托管封装类型集成到被封装的库中似乎是一个有趣的选择，因为这意味着你需要管理的 DLL 或静态库会少一个。如果将托管封装集成到 DLL 中，这也意味着客户端需要加载的 DLL 会少一个。加载更少的 DLL 可以减少加载时间、所需虚拟内存，以及依赖 DLL 因无法在其自然基址加载而需要重定基址的可能性。

然而，将封装类型集成到被封装的库中通常并不实用。要理解其原因，有必要分别审视静态库项目和 DLL 项目。

尽管听起来很奇怪，但用托管类型扩展静态库项目是可行的。然而，从静态库中使用托管类型很容易导致类型标识问题。在第 4 章中，我讨论过托管类型的标识范围限定在其定义的程序集内。CLR 能够区分两个不同程序集中的两种类型，即使它们名称相同。如果两个不同的项目使用了来自同一个静态库的同一托管类型，该类型将被链接到两个程序集中。由于托管类型的标识基于程序集标识，即使这两个类型源自同一个静态库，它们也会具有不同的标识。

对于原生 DLL 项目，不建议将托管封装类型集成到 DLL 中，因为这会隐式地产生对 CLR 2.0 的加载时依赖。其后果是，你的库的使用者将需要确保目标机器上安装了 CLR 2.0 版本，并且目标应用程序不会加载更早的 CLR 版本，即使只执行库的原生代码。

**应该暴露原生库的哪些功能？**

与软件开发中的惯例一样，在开始编写代码之前，精确定义开发者的任务是有益的。我知道你刚刚读到的这句话听起来可能像是从一本 90 年代初关于软件设计的二流书籍中抄来的，但对于封装原生库来说，仔细定义任务尤为重要。

如果你需要封装一个原生库，任务似乎很明确——存在一个已有的原生库，需要实现一个托管 API 来将原生库的功能引入托管世界。

对于大多数封装项目来说，这种通用的任务描述远远不够。如果没有更精确的任务视图，你很可能会为 C++ 库的每个原生类型编写一个托管封装类。如果原生库包含不止一个核心抽象，一对一封装通常是个坏主意，因为这往往会导致复杂性增加，既无益于解决你的具体问题，还会产生大量未使用的代码。

为了找到更好的任务描述，你应该退后一步，进行一些思考以理解具体问题。为了找到比上述描述更具体的描述，你尤其应该问自己两个问题：

*   托管代码真正需要原生 API 的哪个子集？
*   托管客户端需要原生 API 的用例是什么？

一旦你知道了这些问题的答案，你通常就能通过裁剪任何不需要的功能，并基于用例定义新的抽象来简化你的任务。例如，假设有以下原生 API：

```cpp
namespace NativeLib
{
    class CryptoAlgorithm
    {
    public:
        virtual void Encrypt(/* ... 参数暂时可以忽略 ... */) = 0;
        virtual void Decrypt(/* ... 参数暂时可以忽略 ... */) = 0;
    };

    class SampleCipher : public CryptoAlgorithm
    {
        /* ... 实现暂时可以忽略 ... */
    };

    class AnotherCipherAlgorithm : public CryptoAlgorithm
    {
        /* ... 实现暂时可以忽略 ... */
    };
}
```

这个 API 允许程序员执行以下操作：

*   实例化并使用 `SampleCipher`
*   实例化并使用 `AnotherCipherAlgorithm`
*   从 `CryptoAlgorithm`、`SampleCipher` 或 `AnotherCipherAlgorithm` 派生一个类，并重写 `Encrypt` 或 `Decrypt`

在托管封装中支持这三个特性比乍看起来要复杂得多。特别是对封装类继承的支持增加了大量复杂性。正如我将在本章后面讨论的，支持虚函数需要额外的代理类，这既带来了运行时开销，也带来了实现开销。

然而，很可能只需要一个封装库来使用其中一个或两个算法。在不支持继承的情况下封装这个 API 可以简化任务。通过这种简化，就不需要为抽象类 `CryptoAlgorithm` 创建封装类型了。同时，也无需特殊处理虚函数 `Encrypt` 和 `Decrypt`。为了明确表示你不希望支持继承，只需将 `SampleCipher` 和 `AnotherCipherAlgorithm` 的封装类声明为密封类即可。

**语言互操作性**

.NET 的主要目标之一是语言互操作性。如果你封装一个原生库，语言互操作性尤为重要，因为封装库的客户端很可能是使用 C# 或其他 .NET 语言的开发者。如第 1 章所定义，公共语言基础结构 (CLI) 是 .NET 的基础规范。该规范的一个重要方面是公共类型系统 (CTS)。尽管所有 .NET 语言共享相同的类型系统，但并非所有 .NET 语言都支持该类型系统的所有特性。

为了提供语言互操作性的清晰定义，CLI 包含了公共语言规范 (CLS)。CLS 是编写 .NET 语言的开发者与编写语言互操作类库的开发者之间的一个契约。CLS 规定了 .NET 语言至少应支持哪些 CTS 特性。为了确保库能被所有符合 CLS 的 .NET 语言使用，CLS 特性集是类库中所有在程序集外部可见部分的最高上限。这些部分包括所有公共类型，以及具有 public、public protected 或 protected 可见性的公共类型的所有成员。



CLSCompliantAttribute 可用于表示某个类型或类型成员符合 CLS 规范。默认情况下，未使用此特性标记的类型被视为不符合 CLS 规范。通过在程序集级别应用此特性，你可以指定该程序集中的所有类型默认都应被视为符合 CLS 规范。以下代码展示了如何将此特性应用于程序集和类型：

```cpp
using namespace System;

[assembly: CLSCompliant(true)];

// 除非另有说明，否则公共类型均符合 CLS 规范
namespace ManagedWrapper
{
    public ref class SampleCipher sealed
    {
        // ...
    };

    [CLSCompliant(false)]
    // 此类被显式标记为不符合 CLS 规范
    public ref class AnotherCipherAlgorithm sealed
    {
        // ...
    };
}
```

根据 CLS 规则 11，外部可见成员（方法、属性、字段或事件）签名中使用的所有类型都应符合 CLS 规范。要正确应用 `[CLSCompliant]` 特性，你必须了解用作方法参数等的类型是否符合 CLS 规范。要确定某个类型是否符合 CLS 规范，你必须检查包含该类型定义的程序集的特性，以及应用于该类型本身的特性。

FCL 也使用了 CLSCompliant 特性。如代码示例所示，mscorlib 和 FCL 中的大多数其他程序集都在程序集级别应用了 `[CLSCompliant(true)]` 特性，并将不符合 CLS 规范的类型标记为 `[CLSCompliant(false)]`。

你应该注意，mscorlib 将以下常用的基元类型标记为*不*符合 CLS 规范：`System::SByte`、`System::UInt16`、`System::UInt32` 和 `System::UInt64`。你不得在被视为符合 CLS 规范的类型成员的签名中使用这些类型（或等效的 C++ 类型名称 `char`、`unsigned short`、`unsigned int`、`unsigned long` 和 `unsigned long long`）。

当一个类型被视为符合 CLS 规范时，其成员也被视为符合 CLS 规范，除非它们被显式标记为不符合 CLS 规范，如下例所示：

```cpp
using namespace System;

[assembly: CLSCompliant(true)];

// 除非另有说明，否则公共类型均符合 CLS 规范
namespace ManagedWrapper
{
    public ref class SampleCipher sealed
    // SampleCipher 因程序集级别特性而符合 CLS 规范
    {
    public:
        void M1(int);
        // M2 被标记为不符合 CLS 规范，因为它有一个参数类型不符合 CLS 规范
        [CLSCompliant(false)]
        void M2(unsigned int);
    };
}
```

遗憾的是，即使某个类型或函数不符合一条或多条 CLS 规则，C++/CLI 编译器在将其标记为符合 CLS 规范时也不会发出警告。要决定是否应将某个类型或类型成员标记为符合 CLS 规范，你应该了解以下重要的 CLS 规则：

*   类型和类型成员的名称必须能被不区分大小写的语言区分（CLS 规则 4）。
*   全局静态字段和方法不符合 CLS 规范（CLS 规则 36）。
*   自定义特性应仅包含类型为 `System::Type`、`System::String`、`System::Char`、`System::Boolean`、`System::Int[16|32|64]`、`System::Single` 和 `System::Double` 的字段（CLS 规则 34）。
*   托管异常应为 `System::Exception` 类型或从 `System::Exception` 派生的类型（CLS 规则 40）。
*   属性访问器必须全部为虚方法或全部为非虚方法（CLS 规则 26）。
*   装箱值类型不符合 CLS 规范（CLS 规则 3）。例如，以下方法不符合 CLS 规范：`void f(int^ boxedInt);`。
*   非托管指针类型不符合 CLS 规范（CLS 规则 17）。此规则也隐含了 C++ 引用。如第 8 章所述，本机类、结构和联合也是通过本机指针访问的。这意味着这些本机类型也不符合 CLS 规范。

**包装 C++ 类**

尽管 C++ 类型系统和 .NET 的 CTS 有某些相似之处，但将 C++ 类包装为托管类常常会导致意想不到的麻烦。显然，如果使用了没有等效托管功能的 C++ 功能，包装可能会很困难。例如，考虑一个大量使用多重继承的类库。即使该类库仅使用在本机世界中有类似对应项的 C++ 构造，映射也并非总是显而易见的。让我们依次看看一些不同的问题。

如第 8 章所述，无法定义一个包含类型为 `NativeLib::SampleCipher` 的字段的托管包装类。由于只允许使用指向本机类的指针作为字段类型，因此必须改用 `NativeLib::SampleCipher*`。在包装类的构造函数中，必须创建实例，并且需要析构函数来删除被包装的对象。

```cpp
namespace ManagedWrapper
{
    public ref class SampleCipher sealed
    {
        NativeLib::SampleCipher* pWrappedObject;
    public:
        SampleCipher(/* 参数暂时忽略 */)
        {
            pWrappedObject = new NativeLib::SampleCipher(/* 参数暂时忽略 */);
        }

        ~SampleCipher()
        {
            delete pWrappedObject;
        }

        /* ... */
    };
}
```

除了析构函数之外，实现一个终结器（finalizer）也很有用，这将在第 11 章中解释。

**将本机类型映射到符合 CLS 规范的类型**

创建包装类后，你必须添加成员，以便 .NET 客户端能够调用被包装对象上的成员函数。为确保语言互操作性，包装类成员的签名中只能包含符合 CLS 规范的类型。

如果本机 API 中的某个函数具有无符号整数类型，通常使用相同大小的有符号类型就足够了。为本机指针和本机引用查找等效类型并不总是那么容易。在少数情况下，你可以使用 `System::IntPtr` 代替本机指针。这允许托管代码接收本机指针，并将其视为一个句柄，该句柄可以作为参数传递给后续的函数调用。这种情况很简单，因为 `System::IntPtr` 与本机指针具有相同的二进制布局。在所有其他情况下，都需要手动转换一个或多个参数。尽管这可能很耗时，但无法避免这种额外开销。让我们看看你可能面临的不同包装情况。

对于 C++ 引用类型的参数和具有按引用传递语义的指针参数，建议在托管包装函数中定义跟踪引用参数。例如，考虑以下本机函数：`void f(int& i);`

对于此函数，一个合理的包装器可能是：

```cpp
void fWrapper(int% i)
{
    int j = i;
    f(j);
    i = j;
}
```

必须传递一个本机 int 引用来调用本机函数。由于不存在从跟踪引用到本机引用的转换，因此必须手动封送参数。由于存在从 `int` 到 `int&` 的标准转换，因此使用类型为 `int` 的局部变量作为按引用参数的缓冲区。在调用本机函数之前，此缓冲区使用作为参数 `i` 传递的值进行初始化。当本机函数返回到包装器时，参数 `i` 引用的值将根据对缓冲区 `j` 所做的更改进行更新。

如本示例所示，除了托管-非托管转换的开销之外，包装库通常还需要额外的处理器周期来进行类型封送处理。对于更复杂的类型（稍后讨论），此开销可能会显著增加。



你还应该注意，其他一些 .NET 语言（包括 C#）会区分按引用参数和仅输出参数。对于按引用参数，必须传入一个已初始化的变量，被调用的函数可以修改该值，也可以保持其不变。对于仅输出参数，可以传入一个未初始化的变量，被调用的函数必须修改或初始化该值。

默认情况下，跟踪引用被视为具有按引用语义。如果你想定义一个具有仅输出语义的参数，则必须使用命名空间 `System::Runtime::InteropServices` 中的 `OutAttribute`，如下所示：`void fWrapper([Out] int% i);`

原生函数的参数类型通常带有 `const` 修饰符，如下例所示：

`void f(int& i1, const int& i2);`

如第 8 章所述，`const` 修饰符会被转换为一个可选的签名修饰符。不理解 `const` 签名修饰符的托管调用方仍然可以调用 `fWrapper` 函数，其定义如下：

`void fWrapper(int% i1, const int% i2);`

当原生参数是指向数组的指针时，仅使用跟踪引用参数是不够的。为了讨论这种情况，我们假设原生 `SampleCipher` 类有一个构造函数，它期望传入加密密钥的参数：

`namespace NativeLib`

`{`

`class SampleCipher : public CryptoAlgorithm`

`{`

`public:`

`**SampleCipher(const unsigned char* pKey, int nKeySizeInBytes);**`

`/* ... 到目前为止，实现可以忽略 ... */`

`};`

`}`

[www.it-ebooks.info](http://www.it-ebooks.info/)

**240**



在这里，将 `const unsigned char*` 映射为 `const unsigned char%` 是不够的，因为传递给原生类型构造函数的加密密钥包含多个字节。以下代码展示了一种更好的方法：

`namespace ManagedWrapper`

`{`

`public ref class SampleCipher`

`{`

`NativeLib::SampleCipher* pWrappedObject;`

`public:`

`SampleCipher(array<Byte>^ key);`

`/* ... */`

`};`

`}`

在这个构造函数中，两个原生参数（`pKey` 和 `nKeySizeInBytes`）被映射为托管数组类型的单个参数。这是可行的，因为托管数组的大小可以在运行时确定。

此构造函数的实现取决于原生 `SampleCipher` 类的实现。如果原生类的构造函数内部复制了通过参数 `pKey` 传入的密钥，你可以使用固定指针来传递密钥：

`SampleCipher::SampleCipher(array<Byte>^ key)`

`{`

`if (!key)`

`throw gcnew ArgumentNullException("key");`

`pin_ptr<unsigned char> pp = &key[0];`

`pWrappedObject = new NativeLib::SampleCipher(pp, key->Length);`

`}`

然而，如果原生 `SampleCipher` 类的实现如下所示，则不能使用固定指针：

`namespace NativeLib`

`{`

`class SampleCipher : public CryptoAlgorithm`

`{`

`const unsigned char* pKey;`

`const int nKeySizeInBytes;`

`public:`

`SampleCipher(const unsigned char* pKey, int nKeySizeInBytes)`

`: pKey(pKey), nKeySizeInBytes(nKeySizeInBytes)`

`{}`

`/* ... 类的其余部分可以在此忽略 ... */`

`};`

`}`

[www.it-ebooks.info](http://www.it-ebooks.info/)



**241**

这个构造函数期望客户端确保密钥的内存不会被释放，并且指向密钥的指针在 `SampleCipher` 实例被销毁之前保持有效。

包装类的构造函数无法满足这两个要求。由于托管包装类中没有存储指向托管数组的跟踪句柄，垃圾回收器（GC）可能会在原生类被销毁之前清理掉托管数组。即使指向托管数组的跟踪句柄确保了内存不会被回收，数组也可能在垃圾回收期间被重新定位。在这种情况下，原生指针将不再指向该托管数组。为了确保密钥的内存不会被回收，并且密钥数据在垃圾回收期间不会被重新定位，应该将其复制到原生堆上。这需要对托管包装类的构造函数和析构函数都进行修改。以下代码展示了如何实现构造函数和析构函数：

`public ref class SampleCipher`

`{`

`unsigned char* pKey;`

`NativeLib::SampleCipher* pWrappedObject;`

`public:`

`SampleCipher(array<Byte>^ key)`

`: pKey(0),`

`pWrappedObject(0)`

`{`

`if (!key)`

`throw gcnew ArgumentNullException("key");`

`pKey = new unsigned char[key->Length];`

`if (!pKey)`

`throw gcnew OutOfMemoryException("Allocation on C++ free store failed");`

`try`

`{`

`Marshal::Copy(key, 0, IntPtr(pKey), key->Length);`

`pWrappedObject = new NativeLib::SampleCipher(pKey, key->Length);`

`if (!pWrappedObject)`

`throw gcnew OutOfMemoryException("Allocation on C++ free store failed");`

`}`

`catch (Object^)`

`{`

`delete[] pKey;`

`throw;`

`}`

`}`

`~SampleCipher()`

`{`

`try`

`{`

`delete pWrappedObject;`

[www.it-ebooks.info](http://www.it-ebooks.info/)

**242**



`}`

`finally`

`{`

`// 即使 pWrappedObject 的析构函数抛出异常，也要删除 pKey`

`delete[] pKey;`

`}`

`}`

`/* 类的其余部分将在后面讨论 */`

`};`

除了第 11 章讨论的一些深奥问题外，这里展示的代码提供了异常安全的资源分配和释放。如果在构造 `ManagedWrapper::SampleCipher` 实例期间发生失败，所有中间分配的资源都会被释放。析构函数的实现确保了即使被包装对象的析构函数抛出异常，用于存储密钥的原生数组也会被删除。

这段代码也展示了许多托管包装器的一个典型开销。除了从原生代码调用被包装的托管函数的开销之外，通常还存在由原生类型和托管类型之间的映射引起的额外开销。

**将 C++ 异常映射为托管异常**

除了异常安全的资源管理之外，托管包装库还必须关注将原生库抛出的 C++ 异常映射为托管异常。例如，假设 `SampleCipher` 算法仅支持 128 位和 256 位的密钥长度。当传入错误大小的密钥时，`NativeLib::SampleCipher` 的构造函数可能会抛出 `NativeLib::CipherException`。如第 9 章所述，C++ 异常会被映射为 `System::Runtime::InteropServices::SEHException`，这对包装库的用户来说没有用处。因此，有必要捕获原生异常并重新抛出包含等效信息的托管异常。

为了在构造函数中映射异常，可以使用函数 try 块，如下列代码所示。如第 6 章所述，这允许你捕获成员初始化期间抛出的异常以及构造函数主体中抛出的异常。

`SampleCipher::SampleCipher(array<Byte>^ key)`

`try`

`: pKey(0),`

`pWrappedObject(0)`

`{`

`..// 与之前相同的实现`

`}`

`catch(NativeLib::CipherException& ex)`

`{`

`throw gcnew CipherException(gcnew String(ex.what()));`

`}`

[www.it-ebooks.info](http://www.it-ebooks.info/)



**243**

尽管在上述代码的成员初始化列表中预计不会抛出异常，但它仍然使用了函数 try 块。这确保了当你通过向类添加成员变量或从另一个类派生 `SampleCipher` 来扩展成员初始化时，异常能够被捕获。


  
**将托管数组类型的参数映射到本机类型**  
现在构造函数已经实现，让我们继续处理 Encrypt 和 Decrypt 函数。到目前为止，我一直推迟描述这些函数的签名——但这里就是它们的定义：  

class CryptoAlgorithm  
{  
public:  
    virtual void Encrypt( const unsigned char* pData, int nDataLength, unsigned char* pBuffer, int nBufferLength,  
                         int& nNumEncryptedBytes) = 0;  
    virtual void Decrypt( const unsigned char* pData, int nDataLength, unsigned char* pBuffer, int nBufferLength,  
                         int& nNumEncryptedBytes) = 0;  
};  

需要加密或解密的数据通过 `pData` 和 `nDataLength` 参数传递。在调用 Encrypt 或 Decrypt 之前，你必须分配一个缓冲区。`pBuffer` 参数必须是指向该缓冲区的指针，缓冲区的长度必须通过 `nBufferLength` 参数传递。输出数据的长度通过 `nNumEncryptedBytes` 参数返回。  

为了映射 Encrypt 和 Decrypt，你可以在 `ManagedWrapper::SampleCipher` 中定义以下方法：  

namespace ManagedWrapper  
{  
    public ref class SampleCipher sealed  
    {  
        // ...  
        void Encrypt( array<Byte>^ data, array<Byte>^ buffer, int% nNumOutBytes)  
        {  
            if (!data)  
                throw gcnew ArgumentException("data");  
            if (!buffer)  
                throw gcnew ArgumentException("buffer");  

            pin_ptr<unsigned char> ppData = &data[0];  
            pin_ptr<unsigned char> ppBuffer = &buffer[0];  
            int temp = nNumOutBytes;  
            pWrappedObject->Encrypt(ppData, data->Length, ppBuffer, buffer->Length, temp);  
            nNumOutBytes = temp;  
        }  
    }  
}  

[www.it-ebooks.info](http://www.it-ebooks.info/)  

**244**  



在这个实现中，我假设 `NativeLib::SampleCipher::Encrypt` 是一个非阻塞操作，并且会在合理的时间内返回。如果你不能做出这个假设，那么在调用本机 Encrypt 函数时，应避免固定托管对象。你可以通过将托管数组复制到本机数据，然后再将数组传递给 Encrypt，并将本机加密数据复制回缓冲区托管数组来实现这一点。一方面，这会增加类型封送处理的额外开销，但另一方面，它可以防止长时间的固定操作。  

**映射其他非基本类型参数**  

到目前为止，我映射的所有参数类型要么是基本类型，要么是指向基本类型的指针或引用。如果你必须映射参数类型为 C++ 类、或指向 C++ 类的指针或引用的函数，通常需要额外的工作。  

根据具体情况，有不同的选择。为了在具体上下文中讨论这些选项，让我们看看另一个需要包装的本机类：  

class EncryptingSender  
{  
    CryptoAlgorithm& cryptoAlg;  
public:  
    EncryptingSender(CryptoAlgorithm& cryptoAlg)  
        : cryptoAlg(cryptoAlg)  
    {}  

    void SendData(const unsigned char* pData, int nDataLength)  
    {  
        unsigned char* pEncryptedData = new unsigned char[nDataLength];  
        int nEncryptedDataLength = 0;  

        // 虚函数调用  
        cryptoAlg.Encrypt(pData, nDataLength,  
                          pEncryptedData, nDataLength, nEncryptedDataLength);  

        SendEncryptedData(pEncryptedData, nEncryptedDataLength);  
    }  

private:  
    void SendEncryptedData(const unsigned char* pEncryptedData, int nDataLength)  
    { /* 发送实际数据与此处的讨论无关 */ }  
};  

正如你从这个类的名称可能猜到的，它的目的是发送加密数据。实际的目标地址以及用于发送数据的协议在此可以忽略。  

为了执行加密，可以使用从 `CryptoAlgorithm` 派生的类（如 `SampleCipher`）。你可以通过类型为 `CryptoAlgorithm&` 的构造函数参数指定加密算法。作为构造函数参数传递的 `CryptoAlgorithm` 实例在 `SendData` 函数中用于调用虚函数 `Encrypt`。以下本机代码展示了如何使用 `EncryptingSender`：  

using namespace NativeLib;  



unsigned char key[] = {0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15}; SampleCipher sc(key, 16);

EncryptingSender sender(sc);

unsigned char pData[] = { '1', '2', '3' };

sender.SendData(pData, 3);

要包装 `NativeLib::EncryptingSender`，你可以定义一个 `ManagedWrapper::EncryptingSender` 引用类。与 `SampleCipher` 的包装类类似，这个包装类需要一个指向被包装对象的指针字段。实例化被包装的 `EncryptingSender` 对象需要一个 `NativeLib::CryptoAlgorithm` 对象。如果你只想支持 `SampleCipher` 这一种加密算法，你可以定义一个构造函数，该函数接受一个 `array<unsigned char>^` 类型的参数作为加密密钥。与 `ManagedWrapper::SampleCipher` 的构造函数类似，`EncryptingSender` 包装类的构造函数可以使用这个数组来实例化一个原生的 `NativeLib::SampleCipher`。然后，可以将对该对象的引用传递给 `NativeLib::EncryptingSender` 的构造函数：

public ref class EncryptingSender

{

NativeLib::SampleCipher* pSampleCipher;

NativeLib::EncryptingSender* pEncryptingSender;

public:

EncryptingSender(array<Byte>^ key)

try

: pSampleCipher(0),

pEncryptingSender(0)

{

if (!key)

throw gcnew ArgumentNullException("key");

pin_ptr<unsigned char> ppKey = &key[0];

pSampleCipher = new NativeLib::SampleCipher(ppKey, key->Length); if (!pSampleCipher)

throw gcnew OutOfMemoryException("Allocation on C++ free store failed"); try

{

pEncryptingSender = new NativeLib::EncryptingSender(*pSampleCipher); if (!pEncryptingSender)

throw gcnew OutOfMemoryException("Allocation on C++ free store failed");

}

catch (Object^)

{

delete pSampleCipher;

throw;

[www.it-ebooks.info](http://www.it-ebooks.info/)

**246**



}

}

catch(NativeLib::CipherException& ex)

{

throw gcnew CipherException(gcnew String(ex.what()));

}

// .. 为清晰起见，省略了异常安全的清理和其他函数

};

使用这种方法，你不必将 `CryptoAlgorithm&` 类型的参数映射到托管类型。然而，这种方法有时是不够的。例如，你可能希望允许程序员传递一个现有的 `SampleCipher` 对象，而不是创建一个新的。

为了实现这一点，`ManagedWrapper::EncryptingSender` 的构造函数将有一个 `SampleCipher^` 类型的参数。为了在构造函数内部实例化 `NativeLib::EncryptingSender`，有必要确定由 `ManagedWrapper::SampleCipher` 包装的 `NativeLib::SampleCipher` 对象。从 `ManagedWrapper::SampleCipher` 实例中确定被包装的对象需要一个新方法：

public ref class SampleCipher sealed

{

unsigned char* pKey;

NativeLib::SampleCipher* pWrappedObject;

internal:

[CLSCompliant(false)]

NativeLib::SampleCipher& GetWrappedObject()

{

return *pWrappedObject;

}

... SampleCipher 的其余部分与之前相同 ...

};

以下代码展示了如何实现这个构造函数：

public ref class EncryptingSender

{

NativeLib::EncryptingSender* pEncryptingSender;

public:

EncryptingSender(SampleCipher^ cipher)

{

if (!cipher)

throw gcnew ArgumentException("cipher");

pEncryptingSender =

new NativeLib::EncryptingSender(cipher->GetWrappedObject()); if (!pEncryptingSender)

[www.it-ebooks.info](http://www.it-ebooks.info/)



**247**

throw gcnew OutOfMemoryException("Allocation on C++ free store failed");

}

// ... EncryptingSender 的其余部分与之前相同 ...

};

到目前为止的实现只允许传递 `ManagedWrapper::SampleCipher`。如果你想将 `EncryptingSender` 与任何 `CryptoAlgorithm` 包装器一起使用，你必须更改你的设计，以便不同的包装类能够以多态方式实现 `GetWrappedObject`。这可以通过一个托管接口来实现：

public interface class INativeCryptoAlgorithm

{

[CLSCompliant(false)]

NativeLib::CryptoAlgorithm& GetWrappedObject();

};

为了实现这个接口，必须按如下方式更改 `SampleCipher` 的包装器：

public ref class SampleCipher sealed : INativeCryptoAlgorithm

{

// ...

internal:

[CLSCompliant(false)]



virtual NativeLib::CryptoAlgorithm& GetWrappedObject()

= INativeCryptoAlgorithm::GetWrappedObject

{

return *pWrappedObject;

}

};

我将此方法实现为内部方法，因为包装库的客户端不应能够直接对包装对象调用方法。如果你明确希望允许客户端访问包装对象，则应使用 `System::IntPtr` 传递指向它的指针，因为 `System::IntPtr` 是符合 CLS 的类型。

`ManagedWrapper::EncryptingSender` 的构造函数现在有一个类型为 `INativeCryptoAlgorithm^` 的参数。使用此参数，可以调用 `GetWrappedObject` 来确定创建包装的 `EncryptingSender` 实例所需的 `NativeLib::CryptoAlgorithm` 对象：

EncryptingSender::EncryptingSender(INativeCryptoAlgorithm^ cipher)

{

if (!cipher)

throw gcnew ArgumentException("cipher");

pEncryptingSender =

new NativeLib::EncryptingSender(cipher->GetWrappedObject()); if (!pEncryptingSender)

throw gcnew OutOfMemoryException("Allocation on C++ free store failed");

}

[www.it-ebooks.info](http://www.it-ebooks.info/)

**248**



**支持继承和虚函数**

如果你包装其他密码算法，使其支持 `INativeCryptoAlgorithm`，则可以将它们传递给 `ManagedWrapper::EncryptingSender` 的构造函数。然而，到目前为止，托管客户端还无法实现一个自定义密码算法并将其传递给 `EncryptingSender`。

这需要更多工作，因为托管类不能简单地覆盖原生类的虚函数。为了实现这一点，必须再次修改托管包装类的实现。

这次，你需要一个抽象托管类来包装 `NativeLib::CryptoAlgorithm`。

除了 `GetWrappedObject` 方法之外，此包装类还必须提供抽象函数：

public ref class CryptoAlgorithm abstract

{

public protected:

virtual void Encrypt( array<Byte>^ data,

array<Byte>^ buffer, int% nNumOutBytes) abstract; virtual void Decrypt( array<Byte>^ data,

array<Byte>^ buffer, int% nNumOutBytes) abstract;

// 此类的其余部分将在后面讨论

};

要实现自定义密码算法，你必须从 `ManagedWrapper::CryptoAlgorithm` 派生一个托管类，并覆盖虚方法 `Encrypt` 和 `Decrypt`。

然而，仅凭这两个抽象方法不足以让客户端覆盖 `NativeLib::CryptoAlgorithm` 的虚函数 `Encrypt` 和 `Decrypt`。像 `NativeLib::CryptoAlgorithm` 这样的原生类的虚方法只能由派生原生类覆盖。

因此，你必须创建一个从 `NativeLib::CryptoAlgorithm` 派生并覆盖虚函数的原生类：

class CryptoAlgorithmProxy : public NativeLib::CryptoAlgorithm

{

public:

virtual void Encrypt( const unsigned char* pData, int nNumInBytes, unsigned char* pBuffer, int nBufferLen,

int& nNumOutBytes);

virtual void Decrypt( const unsigned char* pData, int nNumInBytes, unsigned char* pBuffer, int nBufferLen,

int& nNumOutBytes);

// 此类的其余部分将在后面讨论。

};

我将此类称为 `CryptoAlgorithmProxy`，因为它充当托管包装类的代理，该包装类提供了 `Encrypt` 和 `Decrypt` 的实际实现。必须实现其虚函数，以便调用 `ManagedWrapper::CryptoAlgorithm` 的等效虚函数。为了能够调用这些函数，`CryptoAlgorithmProxy` 需要一个指向

[www.it-ebooks.info](http://www.it-ebooks.info/)



**249**

目标 `ManagedWrapper::CryptoAlgorithm` 类的跟踪句柄。这样的跟踪句柄可以作为构造函数参数传递。为了存储跟踪句柄，需要使用 `gcroot` 模板。（由于 `CryptoAlgorithmProxy` 是一个原生类，它不能包含跟踪句柄类型的成员变量。）

class CryptoAlgorithmProxy : public NativeLib::CryptoAlgorithm

{

gcroot<CryptoAlgorithm^> target;

public:

CryptoAlgorithmProxy(CryptoAlgorithm^ target)

: target(target)

{}

// Encrypt 和 Decrypt 将在后面讨论

};

托管包装类不再包装抽象原生类 `CryptoAlgorithm`，而是充当具体派生类 `CryptoAlgorithmProxy` 的包装器。以下代码展示了如何实现：

public ref class CryptoAlgorithm abstract

: INativeCryptoAlgorithm

{

CryptoAlgorithmProxy* pWrappedObject;

public:

CryptoAlgorithm()

{

pWrappedObject = new CryptoAlgorithmProxy(this);

if (!pWrappedObject)

throw gcnew OutOfMemoryException("Allocation on C++ free store failed");

}

~CryptoAlgorithm()

{

delete pWrappedObject;

}

internal:

[CLSCompliant(false)]

virtual NativeLib::CryptoAlgorithm& GetWrappedObject()

= INativeCryptoAlgorithm::GetWrappedObject

{

return *pWrappedObject;

}

public protected:

virtual void Encrypt( array<Byte>^ data,

array<Byte>^ buffer, int% nNumEncryptedBytes) abstract; virtual void Decrypt( array<Byte>^ data,

array<Byte>^ buffer, int% nNumEncryptedBytes) abstract;

};

[www.it-ebooks.info](http://www.it-ebooks.info/)

**250**



如前所述，`CryptoAlgorithmProxy` 类必须实现虚函数，以便将虚函数调用转发给 `ManagedWrapper::CryptoAlgorithm` 的等效函数。以下代码展示了 `CryptoAlgorithmProxy::Encrypt` 如何将方法调用转发给 `ManagedWrapper::CryptoAlgorithm::Encrypt`：

void CryptoAlgorithmProxy::Encrypt( const unsigned char* pData, int nDataLength, unsigned char* pBuffer, int nBufferLength,

int& nNumOutBytes)

{

array<unsigned char>^ data = gcnew array<unsigned char>(nDataLength); Marshal::Copy(IntPtr(const_cast<unsigned char*>(pData)), data, 0, nDataLength); array<unsigned char>^ buffer = gcnew array<unsigned char>(nBufferLength); target->Encrypt(data, buffer, nNumOutBytes);

Marshal::Copy(buffer, 0, IntPtr(pBuffer), nBufferLength);

}

**一般性建议**

除了我讨论的具体步骤之外，你还应牢记以下关于实现托管包装器的一般性建议。

**从一开始就简化包装器**

如前几节所示，包装类层次结构可能是一项工作量很大的任务。虽然有时需要包装 C++ 类以便在托管类中覆盖其虚函数，但很少需要以这种方式包装所有类。确定何时真正需要某个功能是简化任务的关键。

你还应避免重新发明轮子。在包装库之前，请确保 FCL 尚未提供具有所需功能的类。FCL 的功能通常比看起来要多。例如，基类库已经包含了一堆加密算法。你可以在 `System::Security::Cryptography` 命名空间中找到它们。如果你需要的加密算法已由 FCL 实现，则无需再次包装。如果 FCL 中没有你想要包装的算法的实现，但应用程序并非严格绑定到原生 API 提供的算法，那么通常更可取的做法是使用 FCL 提供的标准算法之一。

**注意 .NET 思维模式**

除了关注 CLS 规则之外，你还应尝试定义类型，使其符合 .NET 理念。尤其应使用第 5 章讨论的定义类型和类型成员的各种选项。以下是一些示例：

• 在适当的情况下，将 C++ 类和虚函数映射到 .NET 组件和事件。

• 使用属性而不是显式的 Get 和 Set 函数。

[www.it-ebooks.info](http://www.it-ebooks.info/)



**251**

• 使用集合类来处理一对 *n* 关系。

• 使用托管枚举类型来映射相关的 `#define`。



除了类型系统的特性外，你还应考虑 FCL 的特性。鉴于 FCL 实现了安全算法，你应考虑让自己的算法能够被 FCL 中的算法替换。在这种情况下，你将接受 FCL 提供的设计，并继承命名空间 `System::Security::Cryptography` 中的抽象基类 `SymmetricAlgorithm` 和接口 `ICryptoTransform`。

从用户的角度来看，适配 FCL 的设计通常能简化包装库。这种方法所需的工作量取决于原生 API 的设计以及你想要支持的 FCL 类型的设计。这种额外的工作量是否可接受，需要针对每种情况单独判断。对于此场景，假设安全算法仅用于一种特殊情况，因此不值得集成到 FCL 中。

如果你映射的库管理表格数据，还应查看 FCL 中 ADO.NET 部分的 `System::Data::DataTable` 和 `System::Data::DataSet` 类型。

尽管这些类型不在本书的讨论范围内，但我在此提及它们，是因为它们在包装场景中也能提供帮助。

将表格数据包装在 `DataTable` 或 `DataSet` 中可以简化库用户的工作，因为这些数据容器在 .NET 编程中用途广泛。

这两种类型的实例都可以序列化为 XML 或二进制格式，可以跨 .NET Remoting 甚至 Web 服务边界传递，并且经常用作 Windows Forms、Windows Presentation Foundation (WPF) 和 ADO.NET 应用程序中的数据源。这两种类型还通过所谓的差异图（diffgrams）支持变更跟踪，以及类似数据库的视图和筛选器。

**总结**

为原生库开发良好的包装器需要结合多种素质和能力。首先，它需要良好的设计能力。一对一地包装库很少是好的方法。过滤掉对包装器用户不相关的特性可以极大地简化任务。为剩余的特性赋予托管外观，需要了解 CLS，以及 FCL 的现有特性和 .NET 中常用的模式。

如本章所示，有多种包装 C++ 类的选项。根据包装类需要向托管客户端提供的特性，这种实现可能更复杂或更简单。如果你只需要从 .NET 实例化并调用原生类，那么你的主要任务是将原生类的成员函数映射到托管类的符合 CLS 的成员函数。如果你还必须考虑原生类型的继承层次结构，包装器可能会复杂得多。

包装原生库意味着包装原生资源（例如，创建包装对象所需的原生内存）。在第 11 章中，我将讨论如何实现包装库，以便以可靠的方式清理原生资源。

[www.it-ebooks.info](http://www.it-ebooks.info/)

**此页故意留空**

[www.it-ebooks.info](http://www.it-ebooks.info/)

