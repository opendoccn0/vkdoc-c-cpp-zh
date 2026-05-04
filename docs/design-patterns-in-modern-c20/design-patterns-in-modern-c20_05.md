# 4. 原型

想想你每天使用的东西，比如汽车或手机。它们很可能不是从头设计的；相反，制造商选择了一个*现有*的设计，进行了一些改进，使其在外观上与旧设计有所区别（这样人们就可以炫耀），然后开始销售，并淘汰了旧产品。这是很自然的事情，在软件世界中，我们也会遇到类似的情况：有时，你不想从头创建一个完整的对象（工厂和生成器模式可以在这方面提供帮助），而是想获取一个预先构造好的对象，要么使用它的副本（这很容易），要么对其进行一些定制。

这就引出了原型的概念：一个我们可以复制、定制副本然后使用的模型对象。原型模式的挑战实际上在于复制部分；其他一切都很容易。

## 对象构造

大多数对象构造都是通过，嗯，构造函数完成的。但是，如果你已经配置好了一个对象，为什么不直接*复制*那个对象，而不是创建一个相同的对象呢？当你不得不应用生成器模式来简化逐步对象构造时，这一点尤其相关。

让我们考虑一个简单的例子，但这个例子清楚地展示了重复：

```
Contact john{ "John Doe", Address{"123 East Dr", "London", 10 } };
Contact jane{ "Jane Doe", Address{"123 East Dr", "London", 11 } };
```

`john` 和 `jane` 都在同一栋楼里工作，但在不同的办公室。可能还有许多其他人在 `London` 的 `123 East Dr` 工作，所以我们想要避免的是重复初始化地址。我们该怎么做呢？

事实上，原型模式完全是关于复制对象的。当然，我们并*没有*一种通用的方法来实际复制对象，但有一些选项，我们将选择其中一些。

## 普通复制

如果你要复制的是一个值，并且你复制的对象通过值存储所有内容，那就没有问题。例如，如果你将前面例子中的 `Contact` 和 `Address` 定义为：

```
class Address
{
public:
string street, city;
int suite;
}
class Contact
{
public:
string name;
Address address;
}
```

那么使用赋值运算符 = 进行复制绝对没有问题：

```
// 这里是原型：
Contact worker{"", Address{"123 East Dr", "London", 0}};
// 复制原型并定制它
Contact john = worker;
john.name = "John Doe";
john.address.suite = 10;
```

在实践中，这种“按值”的方法相当少见。在许多情况下，内部的 `Address` 对象会是一个指针或引用，例如：

```
class Contact
{
public:
string name;
Address *address; // 指针（引用、shared_ptr 等）
~Contact() { delete address; }
}
```

这带来了麻烦，因为现在 `Contact jane = john` 这行代码复制了地址*指针*，所以 `john`、`jane` 以及原型的每一个其他副本都共享同一个地址，这绝对是我们不想要的。



## 通过拷贝构造函数进行复制

避免重复的最简单方法是确保构成对象的所有组成部分（本例中为 `Contact` 和 `Address`）都定义了拷贝构造函数。例如，如果我们采用通过拥有型指针存储地址的想法，即：

```
class Contact
{
public:
string name;
Address* address;
}
```

那么你就需要创建一个拷贝构造函数。在我们的例子中，实际上有两种方法可以做到这一点。直接的方法看起来像这样：

```
Contact(const Contact& other)
: name{other.name}
//, address{ new Address{*other.address} }
{
address = new Address(
other.address->street,
other.address->city,
other.address->suite
);
}
```

不幸的是，这种方法不够通用。它在这个例子中当然可以工作（前提是 `Address` 有一个能初始化其所有成员的构造函数），但如果 `Address` 决定将其 `street` 部分拆分为一个由街道名称、门牌号和附加信息组成的对象呢？那么你就会再次遇到同样的复制问题。

这里一个明智的做法是也在 `Address` 上定义一个拷贝构造函数。在我们的例子中，这相当简单：

```
Address(const string& street, const string& city,
const int suite)
: street{street}, city{city}, suite{suite} {}
```

现在我们可以重写 `Contact` 的构造函数来重用这个拷贝构造函数，即：

```
Contact(const Contact& other)
: name{other.name}
, address{ new Address{*other.address} } {}
```

请注意，如果你使用 ReSharper 的**复制和移动操作**生成器，它也会为你生成 `operator=`，在我们的例子中，它会被定义为：

```
Contact& operator=(const Contact& other)
{
if (this == &other)
return *this;
name = other.name;
address = other.address;
return *this;
}
```

这样就好多了。现在，我们可以像之前一样构建一个原型，然后重用它：

```
Contact worker{"", new Address{"123 East Dr", "London", 0}};
Contact john{worker}; // 或者：Contact john = worker;
john.name = "John";
john.suite = 10;
```

这种方法有效，而且效果很好。这里唯一真正的问题，也是一个不容易解决的问题，是实现所有这些拷贝构造函数所需的额外工作量。诚然，像 ReSharper 这样的工具可以快速处理大多数场景，但也有很多注意事项。例如，如果我写了：

```
Contact john = worker;
```

并且忘记为 `Address`（但不是为 `Contact`）实现拷贝赋值，你认为会发生什么？没错，程序仍然会编译。对于拷贝构造函数来说情况稍好一些，因为如果你尝试调用一个不存在的拷贝构造函数，你会得到一个错误，而 `operator =` 即使你没有自定义其特殊行为，它也是普遍存在的。

这是另一个问题：假设你开始使用像双重指针（例如 `void**`）或 `unique_ptr` 这样的东西？即使拥有所有魔法，像 ReSharper 和 CLion 这样的工具此时也不太可能生成正确的代码，因此在这些类型上快速生成代码可能不是最好的主意。

## 虚构造函数

使用拷贝构造函数相当有限。一个问题是，为了对变量进行深拷贝，你需要*确切地*知道该变量的类型。考虑一个 `ExtendedAddress` 继承自 `Address` 的情况：

```
class ExtendedAddress : public Address
{
public:
string country, postcode;
ExtendedAddress(const string &street, const string &city,
const int suite, const string &country,
const string &postcode)
: Address(street, city, suite)
, country{country}, postcode{postcode} {}
};
```

假设你想复制一个多态变量：

```
ExtendedAddress ea = ...;
Address& a = ea;
// 如何对 `a` 进行深拷贝？
```

这将是一个问题，因为你实际上不知道变量 `a` 的最派生类型是什么。再加上拷贝构造函数不能是虚函数这一事实，促使我们寻找其他创建对象副本的方法。

首先，让我们以 `Address` 对象为例，引入一个虚的 `clone()` 方法。我们的第一次尝试可能看起来像这样：

```
virtual Address clone()
{
return Address{street, city, suite};
}
```

遗憾的是，这对于继承来说行不通。请记住，在派生对象中，我们想要返回一个 `ExtendedAddress`，但我们的接口将返回类型指定为 `Address`。我们需要多态性，这意味着要使用指针。让我们再试一次：

```
virtual Address* clone()
{
return new Address{street, city, suite};
}
```

我们现在可以在继承者中做同样的事情，但提供协变返回类型：

```
ExtendedAddress* clone() override {
return new ExtendedAddress(street, city, suite,
country, postcode);
}
```

现在我们可以安全地在多态对象上调用 `clone()`，而无需担心对象的某些部分会丢失：

```
ExtendedAddress ea{"123 West Dr", "London", 123, "UK", "SW101EG"};
Address& a = ea; // 向上转型
auto cloned = a.clone();
```

这有效！`cloned` 变量现在是一个指向深拷贝的 `ExtendedAddress` 的指针。当然，它的类型是 `Address*`，所以如果你需要那些额外的成员，你要么需要使用 `dynamic_cast`，要么调用一些虚方法。例如，使用 `cout << cloned` 打印将不幸地只输出基类的数据，因为流输出运算符不是虚函数。

如果出于某种原因，你无论如何都想要拷贝构造函数，`clone()` 可以简化为：

```
ExtendedAddress* clone() override {
return new ExtendedAddress(*this);
}
```

所有的工作都将在拷贝构造函数中完成。

这种 `clone()` 方法的一个缺点是编译器不会检查你是否在层次结构中的每个类中都实现了 `clone()`（并且没有办法强制执行这些检查）。例如，如果你忘记在 `ExtendedAddress` 内部实现 `clone()`，这个演示仍然可以正常编译和运行，但在幕后，对 `clone()` 的调用将构造一个 `Address` 而不是 `ExtendedAddress`。



## 序列化

其他编程语言的设计者也曾遇到同样的问题：必须显式定义对整个对象图的复制操作。他们很快意识到，一个类需要具备“平凡可序列化”的能力——也就是说，默认情况下，你应该能够获取一个类并将其写入字符串或流中，而无需给该类或其成员添加任何额外的注解（好吧，最多可能有一两个特性）。

这与手头的问题有何关联？因为如果你能将某些内容序列化到文件或内存中，那么你就可以反序列化它，并保留所有信息，包括所有依赖的对象。这难道不方便吗？嗯……

遗憾的是，与其他编程语言不同，C++ 在序列化方面并没有为我们提供任何“免费午餐”。例如，我们无法获取一个复杂的对象图并将整个图序列化到文件中。为什么不行？在其他编程语言中，编译后的二进制文件不仅包含可执行代码，还包含大量元数据，而序列化是通过一种称为*反射*的特性实现的——这在 C++ 中目前还不可用。

因此，如果我们想要序列化，就像显式复制操作一样，我们需要自己实现它。幸运的是，我们不必摆弄位并思考如何序列化一个 `std::string`，而是可以使用一个现成的库，名为 Boost.Serialization，来帮我们处理部分工作。以下是一个如何向 `Address` 类型添加序列化支持的示例：

```
class Address
{
public:
string street;
string city;
int suite;
private:
friend class boost::serialization::access;
template void serialize(
Ar& ar,
const unsigned int version)
{
ar & street;
ar & city;
ar & suite;
}
}
```

这看起来可能有点别扭，但最终结果是，我们使用 `&` 运算符指定了 `Address` 中所有需要写入（无论我们将对象保存到哪里）的部分。请注意，这是一个用于保存和加载数据的成员函数。*确实*可以告诉 Boost 在保存和加载时执行不同的操作，但这与我们的原型设计需求关系不大。

现在，我们还需要对 `Contact` 类型执行相同的操作。开始吧：

```
class Contact
{
public:
string name;
Address* address = nullptr;
private:
friend class boost::serialization::access;
template void serialize(Ar& ar,
const unsigned int version)
{
ar & name;
ar & address; // 注意，这里没有 *
}
};
```

这个 `serialize()` 函数的结构大致相同，但请注意一个有趣的细节：我们没有将地址作为 `ar & *address` 来访问，而是仍然将其序列化为 `ar & address`，没有解引用指针。Boost 足够智能，能够理解发生了什么，即使 `address` 被设置为 `nullptr`，也能正确地序列化/反序列化。

因此，如果你想以这种方式实现原型模式，你需要在对象图中可能出现的每一种类型上都实现 `serialize()`。但一旦你做到了，你就可以定义一种通过序列化/反序列化来克隆对象的方法：

```
template  T clone(T obj)
{
// 1. 序列化对象
ostringstream oss;
boost::archive::text_oarchive oa(oss);
oa > result;
return result;
}
```

现在，有了一个名为 `john` 的联系人，你可以简单地编写：

```
Contact jane = clone(john);
jane.name = "Jane"; // 等等
```

然后随心所欲地定制 `jane`。如果你愿意，还可以将这个 `clone()` 函数放入一个 `Serializable<T>` 混入类中，然后让所有需要克隆的对象继承它。不过，如果你有一个庞大的类型层次结构，这可能会很繁琐。

## 原型工厂

如果你有预定义的对象想要复制，那么你实际上应该将它们存储在哪里？全局变量？也许吧。事实上，假设我们公司既有主办公室也有辅助办公室。我们可以像这样声明全局变量：

```
Contact main{ "", new Address{ "123 East Dr", "London", 0 } };
Contact aux{ "", new Address{ "123B East Dr", "London", 0 } };
```

例如，我们可以将这些定义放入 `Contact.h` 中，这样任何使用 `Contact` 类的人都可以获取这些全局变量之一并复制它们。但更明智的方法是使用某种专用类来存储原型，并根据需要提供这些原型的定制副本。这将为我们提供额外的灵活性。例如，我们可以创建实用函数并提供正确初始化的 `unique_ptr`：

```
class EmployeeFactory
{
static Contact main;
static Contact aux;
static unique_ptr NewEmployee(
string name, int suite, Contact& proto)
{
auto result = make_unique(proto);
result->name = name;
result->address->suite = suite;
return result;
}
public:
static unique_ptr NewMainOfficeEmployee(
string name, int suite)
{
return NewEmployee(name, suite, main);
}
static unique_ptr NewAuxOfficeEmployee(
string name, int suite)
{
return NewEmployee(name, suite, aux);
}
};
```

现在可以这样使用：

```
auto john = EmployeeFactory::NewAuxOfficeEmployee("John Doe", 123);
auto jane = EmployeeFactory::NewMainOfficeEmployee("Jane Doe", 125);
```

为什么要使用工厂？嗯，考虑一下这种情况：我们复制了一个 `prototype`，然后*忘记*定制它。它会在本应有实际数据的地方包含一些空字符串和零。使用我们在讨论工厂时提到的方法，例如，我们可以将所有非完全初始化的构造函数设为私有，并将 `EmployeeFactory` 声明为 `friend class`，然后就可以了——现在客户端无法获得部分构造的 `Contact`。

## 总结

原型设计模式体现了对象*深*复制的概念，这样，你就不必每次都进行完整的初始化，而是可以获取一个预先制作好的对象，复制它，稍作修改，然后独立于原始对象使用它。

在 C++ 中实现原型模式实际上有两种方法，并且这两种方法都需要手动操作。它们是：

*   编写正确复制对象的代码，即执行深复制。这可以在复制构造函数/复制赋值运算符中完成，也可以在单独的成员函数中完成。
*   编写支持序列化/反序列化的代码，然后使用这种机制将克隆实现为立即序列化后跟反序列化。这会产生额外的计算成本；其重要性取决于你需要进行复制的频率。与使用复制构造函数等方法相比，这种方法的*唯一*优势是你可以免费获得序列化功能。

无论你选择哪种方法，都需要做一些工作。如果你决定选择这两种方法中的任何一种，支持代码生成的工具（例如，ReSharper 和 CLion 等 IDE）可以提供帮助。

最后，不要忘记，如果你按值存储所有数据，那么你实际上没有问题；你只需要 `operator =`。

