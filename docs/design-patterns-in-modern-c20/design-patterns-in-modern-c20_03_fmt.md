# 2. 生成器模式

生成器模式关注的是`复杂`对象的创建，即那些无法通过单行构造函数调用构建的对象。这类对象本身可能由其他对象组成，并且可能涉及不那么明显的逻辑，因此需要一个专门用于对象构造的独立组件。

我想事先说明一下，虽然我说生成器模式关注的是`复杂`对象，但我们将看一个相当简单的例子。这样做纯粹是为了节省篇幅，以便领域逻辑的复杂性不会干扰读者理解该模式的实际实现。

## 场景

假设我们正在构建一个渲染网页的组件。首先，我们将输出一个简单的无序列表，其中包含两个项目，分别是`hello`和`world`。一个非常简单的实现可能如下所示：

```cpp
string words[] = { "hello", "world" };
ostringstream oss;
oss << "<ul>";
for (auto w : words)
    oss << "<li>" << w << "</li>";
oss << "</ul>";
printf(oss.str().c_str());
```

这确实给了我们想要的结果，但这种方法不够灵活。我们如何将其从项目符号列表更改为编号列表？如何在列表创建*之后*再添加另一个项目？显然，在我们这种僵化的方案中，这是不可能的。

因此，我们可能会走面向对象编程的路线，定义一个 `HtmlElement` 类来存储每个标签的信息：

```cpp
struct HtmlElement
{
    string name, text;
    vector<HtmlElement> elements;
    HtmlElement() {}
    HtmlElement(const string& name, const string& text)
        : name(name), text(text) { }
    string str(int indent = 0) const
    {
        // 美观地打印内容
        // （实现已省略）
    }
};
```

有了这种方法，我们现在可以以更合理的方式创建我们的列表：

```cpp
string words[] = { "hello", "world" };
HtmlElement list{"ul", ""};
for (auto w : words)
    list.elements.emplace_back("li", w);
printf(list.str().c_str());
```

这工作得很好，并为我们提供了一个更可控的、面向对象驱动的项目列表表示。但是，构建每个 `HtmlElement` 的过程并不十分方便，我们可以通过实现生成器模式来改进它。

## 简单生成器

生成器模式的核心思想是将对象的逐步构建过程外包给一个独立的类。我们的初次尝试可能如下所示：

```cpp
struct HtmlBuilder
{
    HtmlElement root;
    HtmlBuilder(string root_name) { root.name = root_name; }
    void add_child(string child_name, string child_text)
    {
        root.elements.emplace_back(child_name, child_text);
    }
    string str() { return root.str(); }
};
```

这是一个专门用于构建 HTML 元素的组件。`add_child()` 方法用于向当前元素添加子元素，每个子元素由名称-文本对构成。其使用方式如下：

```cpp
HtmlBuilder builder{ "ul" };
builder.add_child("li", "hello");
builder.add_child("li", "world");
cout << builder.str() << endl;
```

你会注意到，目前 `add_child()` 函数的返回类型是 `void`。虽然返回值有多种用途，但最常见的用途之一是帮助我们构建流畅接口。

## 流畅生成器

让我们将 `add_child()` 的定义修改如下：

```cpp
HtmlBuilder& add_child(string child_name, string child_text)
{
    root.elements.emplace_back(child_name, child_text);
    return *this;
}
```

通过返回生成器自身的引用，现在可以链式调用生成器方法。这就是所谓的*流畅接口*：

```cpp
HtmlBuilder builder{ "ul" };
builder.add_child("li", "hello")
      .add_child("li", "world");
cout << builder.str() << endl;
```

选择使用引用还是指针完全取决于你。如果你想通过 `->` 运算符进行链式调用，可以这样定义 `add_child()`：

```cpp
HtmlBuilder* add_child(string child_name, string child_text)
{
    root.elements.emplace_back(child_name, child_text);
    return this;
}
```

然后这样使用：

```cpp
HtmlBuilder builder{"ul"};
builder->add_child("li", "hello")
      ->add_child("li", "world");
cout << builder << endl;
```

## 传达意图

我们已经为 HTML 元素实现了一个专用的生成器，但类的用户如何知道如何使用它呢？一个思路是*强制*他们在构建对象时使用生成器。具体做法如下：

```cpp
struct HtmlElement
{
    string name;
    string text;
    vector<HtmlElement> elements;
    const size_t indent_size = 2;
    static unique_ptr<HtmlBuilder> create(const string& root_name)
    {
        return make_unique<HtmlBuilder>(root_name);
    }
    protected: // 隐藏所有构造函数
    HtmlElement() {}
    HtmlElement(const string& name, const string& text)
        : name{name}, text{text}
    {
    }
};
```

我们的策略是双管齐下的。首先，我们隐藏了所有构造函数，使其不再可用。然后，我们创建了一个工厂方法（参见第 3 章“工厂”），用于直接从 `HtmlElement` 生成一个生成器。而且这是一个静态方法。使用方法如下：

```cpp
auto builder = HtmlElement::create("ul");
builder->add_child("li", "hello").add_child("li", "world");
cout << builder->str() << endl;
```

但别忘了，我们的最终目标是构建一个 `HtmlElement`，而不仅仅是它的生成器！因此，锦上添花的是实现一个隐式转换运算符，用于生成最终值：

```cpp
struct HtmlBuilder
{
    operator HtmlElement() const { return root; }
    HtmlElement root;
    // 其他操作已省略
};
```

无论如何，添加这个运算符后，我们可以编写如下代码：

```cpp
HtmlElement e = HtmlElement::create("ul")
    .add_child("li", "hello")
    .add_child("li", "world");
cout << e.str() << endl;
```

遗憾的是，我们无法明确告知其他用户以这种方式使用 API。希望构造函数限制加上静态 `create()` 函数的存在，能引导用户使用生成器。但除了运算符之外，在 `HtmlBuilder` 自身中添加一个对应的 `build()` 函数可能也是合理的：

```cpp
HtmlElement HtmlBuilder::build() const
{
    return root;
}
```

## Groovy 风格生成器

这个示例与专用生成器略有不同，因为这里实际上看不到生成器。它只是对象构建的另一种方式。

Groovy、Kotlin 等编程语言都试图通过支持语法结构来展示它们在构建 DSL 方面的卓越能力。但 C++ 为何不能如此呢？得益于初始化列表，我们可以使用普通类有效地构建一个兼容 HTML 的 DSL。

首先，我们定义一个 HTML 标签：

```cpp
struct Tag
{
    string name;
    string text;
    vector<Tag> children;
    vector<pair<string, string>> attributes;
    friend ostream& operator<<(ostream& os, const Tag& tag)
    {
        // 实现已省略
    }
};
```

到目前为止，我们有一个 `Tag`，它可以存储名称、文本、子标签（内部标签）甚至 HTML 属性。我们还有一些漂亮的打印代码，这里就不展示了。

现在，我们可以给它添加几个 `protected` 构造函数（因为我们不希望任何人直接实例化它）。之前的经验告诉我们，至少有两种情况：

*   通过名称和文本初始化的标签（例如，列表项）
*   通过名称和子元素集合初始化的标签

第二种情况更有趣；我们将使用 `vector<Tag>` 类型的参数：

```cpp
struct Tag
{
    ...
protected:
    Tag(const string& name, const string& text)
        : name{name}, text{text} {}
    Tag(const string& name, const vector<Tag>& children)
        : name{name}, children{children} {}
};
```

现在，我们可以从这个 `Tag` 类继承，但仅限于有效的 HTML 标签（从而约束我们的 DSL）。让我们定义两个标签：一个用于段落，另一个用于图像：

```cpp
struct P : Tag
{
    explicit P(const string& text)
        : Tag{"p", text} {}
    P(initializer_list<Tag> children)
        : Tag("p", children) {}
};
struct IMG : Tag
{
    explicit IMG(const string& url)
        : Tag{"img", ""}
    {
        attributes.emplace_back("src", url);
    }
};
```

这些构造函数进一步约束了我们的 API。根据这些构造函数，一个段落只能包含文本或一组子元素。而一个图像不能包含其他标签，但*必须*有一个名为 `src` 的属性，其值为提供的地址。

现在，这个魔法技巧的*精髓*来了……得益于统一初始化和我们创建的所有构造函数，我们可以编写如下代码：

```cpp
cout <<
    P {
        IMG { "http://pokemon.com/pikachu.png" }
    }
<< endl;
```

这难道不棒吗？我们为段落和图像构建了一个迷你 DSL，并且这个模型可以轻松扩展以支持其他标签。而且，这里完全看不到 `add_child()` 的调用！

## 组合构建器

我们将通过一个使用多个构建器来构建单个对象的示例来结束对构建器模式的讨论。假设我们决定记录一个人的一些信息：

```cpp
class Person
{
    // 地址
    string street_address, post_code, city;
    // 职业
    string company_name, position;
    int annual_income = 0;
    Person() {}
};
```

`Person` 包含两个方面：地址信息和职业信息。如果我们想为每个方面都配备独立的构建器，该如何提供最便捷的 API 呢？为此，我们将构建一个组合构建器。这个构建过程并不简单，所以请注意——尽管我们想要为职业和地址信息分别设置构建器，但我们最终会衍生出不少于*四个*不同的类。图 2-1 直观地展示了我们打算构建的内容。

![图 2-1](img/465539_2_En_2_Fig1_HTML.jpg)

图 2-1 组合构建器类图

我们将第一个类命名为 `PersonBuilderBase`：

```cpp
class PersonBuilderBase
{
protected:
    Person& person;
    explicit PersonBuilderBase(Person& person)
        : person{person} {}
public:
    operator Person()
    {
        return move(person);
    }
    // 构建器方面
    PersonAddressBuilder lives() const;
    PersonJobBuilder works() const;
};
```

这比我们之前简单的构建器要*复杂得多*，所以让我们逐一讨论每个成员：

*   `person` 是对正在构建的对象的引用。这看起来可能相当奇怪，但这是特意为子构建器设计的。请注意，`Person` 的实际存储并不在这个类中。这一点至关重要！根类只持有一个引用，而不是被构建的对象。
*   这个引用赋值的构造函数是 `protected` 的，以便只有继承者（`PersonAddressBuilder` 和 `PersonJobBuilder`）可以使用它。
*   `operator Person` 是我们之前用过的一个技巧。我假设 `Person` 有一个正确定义的移动构造函数——在 IDE 中很容易生成一个。
*   `lives()` 和 `works()` 是返回构建器方面的函数：这些子构建器分别初始化地址和职业信息。

现在，这个基类唯一缺少的就是正在构建的实际对象。它在哪里呢？嗯，它实际上存储在一个继承者中，我们称之为，嗯，`PersonBuilder`。这是我们期望人们实际使用的类：

```cpp
class PersonBuilder : public PersonBuilderBase
{
    Person p; // 正在构建的对象
public:
    PersonBuilder() : PersonBuilderBase{p} {}
};
```

所以，这就是被构建的对象实际构建的地方。这个类不打算被继承：它仅仅作为一个工具，让我们能够启动设置构建器的过程。

为了弄清楚为什么我们最终会有不同的公有和受保护构造函数，让我们看看其中一个子构建器的实现：

```cpp
class PersonAddressBuilder : public PersonBuilderBase
{
    typedef PersonAddressBuilder self;
public:
    explicit PersonAddressBuilder(Person& person)
        : PersonBuilderBase{ person } {}
    self& at(string street_address)
    {
        person.street_address = street_address;
        return *this;
    }
    self& with_postcode(string post_code) { ... }
    self& in(string city) { ... }
};
```

如你所见，`PersonAddressBuilder` 提供了一个流畅的接口来构建一个人的地址。请注意，它实际上*继承*自 `PersonBuilderBase`（这意味着它获得了 `lives()` 和 `works()` 成员函数），并调用基类构造函数，传递一个引用。不过，它并没有继承自 `PersonBuilder`——如果继承了，我们会创建太多 `Person` 实例，而说实话，我们实际上只需要一个。

你可以猜到，`PersonJobBuilder` 以相同的方式实现。这两个类以及 `PersonBuilder` 都在 `Person` 内部被声明为 `friend` 类，以便能够访问其私有成员。

现在，你期待已久的时刻到了：这些构建器实际使用的示例：

```cpp
Person p = Person::create()
    .lives().at("123 London Road")
            .with_postcode("SW1 1GB")
            .in("London")
    .works().at("PragmaSoft")
            .as_a("Consultant")
            .earning(10e6);
```

你能看出这里发生了什么吗？我们使用 `create()` 函数获取一个构建器，并使用 `lives()` 函数获取一个 `PersonAddressBuilder`，但一旦我们完成了地址信息的初始化，我们只需调用 `works()` 并切换到使用 `PersonJobBuilder`。

当我们完成构建过程后，我们使用与之前相同的技巧来获取正在构建的对象作为 `Person`。请注意，一旦完成，构建器就不可用了，因为我们使用 `move()` 移动了 `Person`。

## 构建器参数

正如我所展示的，强制客户端使用构建器而不是直接构造对象的唯一方法是使对象的构造函数不可访问。然而，在某些情况下，你可能希望从一开始就明确强制用户与构建器交互，甚至可能隐藏他们实际构建的对象。

例如，假设你有一个用于发送电子邮件的API，其中每封电子邮件在内部描述如下：

```cpp
class Email {
public:
    string from, to, subject, body;
    // 可能还有其他成员
};
```

请注意，我在这里说的是`内部`——你不想让用户直接与此类交互，也许是因为其中存储了一些额外的服务信息。电子邮件的某些部分（例如 `subject`）是可选的，因此对象不必完全指定。

你决定实现一个流畅的构建器，人们将使用它在幕后构建一个 `Email`。它可能如下所示：

```cpp
class EmailBuilder{
    Email& email;
public:
    explicit EmailBuilder(Email &email) : email(email) {}
    EmailBuilder& from(string from)
    {
        email.from = from;
        return *this;
    }
    // 其他流畅成员在此
};
```

现在，为了强制客户端仅使用构建器来发送电子邮件，你可以按如下方式实现一个 `MailService`：

```cpp
class MailService
{
    class Email { ... }; // 保持私有
public:
    class EmailBuilder { ... };
    void send_email(function<void(EmailBuilder&)> builder)
    {
        Email email;
        EmailBuilder b{email};
        builder(b);
        send_email_impl(email);
    }
private:
    void send_email_impl(const Email& email)
    {
        // 实际发送电子邮件
    }
};
```

如你所见，客户端应该使用的 `send_email()` 方法接受一个函数，而不仅仅是一组参数或一个预先打包好的对象。这个函数接受一个 `EmailBuilder` 引用，然后期望使用这个构建器来构造消息体。完成后，我们使用 `MailService` 的内部机制来处理一个完全初始化的 `Email`。

你会注意到这里有一个巧妙的障眼法：构建器不是在内部存储对电子邮件的引用，而是在构造函数参数中获取该引用。我们这样实现的原因是，这样 `EmailBuilder` 就不必在其 API 中的任何地方公开暴露 `Email`。

从客户端的角度来看，这个 API 的使用方式如下：

```cpp
MailService ms;
ms.send_email([](auto& eb) {
    eb.from("foo@bar.com")
      .to("bar@baz.com")
      .subject("hello")
      .body("Hello, how are you?");
});
```

长话短说，构建器参数方法强制你的 API 的使用者使用构建器，无论他们是否愿意。我们采用的这种基于 `function` 的技巧确保了客户端有一种方式可以接收一个已经初始化好的构建器对象。

## 构建器继承

一个不仅影响流畅构建器，也影响任何具有流畅接口的类的有趣问题是继承问题。一个流畅构建器能否（且现实地）继承自另一个流畅构建器？可以，但这并不容易。

问题如下。假设你从以下（非常简单的）对象开始，你想要构建它：

```cpp
class Person
{
public:
    string name, position, date_of_birth;
    friend ostream& operator<<(ostream& os, const Person& obj)
    {
        return os
            << "name: " << obj.name
            << " position: " << obj.position
            << " date_of_birth: " << obj.date_of_birth;
    }
};
```

你创建了一个基类 `Builder`，用于辅助构建 `Person` 对象：

```cpp
class PersonBuilder
{
protected:
    Person person;
public:
    [[nodiscard]] Person build() const {
        return person;
    }
};
```

接着是一个专门用于指定 `Person` 名称的类：

```cpp
class PersonInfoBuilder : public PersonBuilder
{
public:
    PersonInfoBuilder& called(const string& name)
    {
        person.name = name;
        return *this;
    }
};
```

这可以工作，并且完全没有问题。但现在，假设我们决定对 `PersonInfoBuilder` 进行子类化，以便同时指定就业信息。你可能会编写如下代码：

```cpp
class PersonJobBuilder : public PersonInfoBuilder
{
public:
    PersonJobBuilder& works_as(const string& position)
    {
        person.position = position;
        return *this;
    }
};
```

遗憾的是，我们现在破坏了流畅接口，导致整个设置无法使用：

```cpp
PersonJobBuilder pb;
auto person =
    pb.called("Dmitri")
       .works_as("Programmer") // 无法编译
       .build();
```

为什么上述代码无法编译？原因很简单：`called()` 返回 `*this`，其类型为 `PersonInfoBuilder&`；而该类型根本没有 `works_as()` 方法！

你可能会认为这种情况无解，但并非如此：你可以在设计流畅 API 时考虑继承，但这会有点棘手。让我们通过重新设计 `PersonInfoBuilder` 类来看看涉及的内容。以下是它的新形态：

```cpp
template <typename TDerived>
class PersonInfoBuilder : public PersonBuilder
{
public:
    TDerived& called(const string& name)
    {
        person.name = name;
        return static_cast<TDerived&>(*this);
        // 或者，*static_cast<TDerived*>(this)
    }
};
```

嗯，这是经典的CRTP。我们引入了一个新的模板参数 `TSelf`。我们期望这个参数继承自 `PersonInfoBuilder<TSelf>`。这看起来可能有些奇怪，特别是因为这里没有任何 `concept` 或 `static_assert` 检查——遗憾的是，在 C++ 中，这种自引用检查是不可能的，因为在你需要执行这些检查时，类型还不完整。

流畅接口继承中最大的问题是能够返回一个类型为当前所在类的 `*this` 引用，即使你正在调用基类的流畅接口成员。有效传播这一点的唯一方法是让一个模板参数（`TSelf`）贯穿整个继承层次结构。

为了理解这一点，我们还需要看看 `PersonJobBuilder`：

```cpp
template <typename TDerived>
class PersonJobBuilder :
    public PersonInfoBuilder<PersonJobBuilder<TDerived>>
{
public:
    TDerived& works_as(const string& position)
    {
        this->person.position = position;
        return static_cast<TDerived&>(*this);
    }
};
```

看看基类！它不再是像之前那样的普通 `PersonInfoBuilder`；相反，它是一个 `PersonInfoBuilder<PersonJobBuilder<TSelf>>`！因此，当我们继承自 `PersonInfoBuilder` 时，我们将其 `TSelf` 设置为 `PersonJobBuilder`，以便其所有流畅接口返回正确的类型，而不仅仅是所属类的类型。

这说得通吗？如果说不通，请花点时间再次查看源代码。现在，让我们测试一下你的理解：假设我引入了另一个名为 `date_of_birth` 的成员以及一个对应的 `PersonDateOfBirthBuilder`，它会继承自哪个类？

如果你回答

```
PersonInfoBuilder<PersonJobBuilder<PersonDateOfBirthBuilder>>
```

那么你错了，但我不能责怪你的尝试。想想看：`PersonJobBuilder` 已经是一个 `PersonInfoBuilder`，因此该信息不需要作为继承类型列表的一部分显式重申。相反，你应该按如下方式定义构建器：

```cpp
template <typename TDerived>
class PersonBirthDateBuilder
: public PersonJobBuilder<PersonBirthDateBuilder<TDerived>>
{
public:
    TDerived& born_on(const string& date_of_birth)
    {
        this->person.date_of_birth = date_of_birth;
        return static_cast<TDerived&>(*this);
    }
};
```

最后一个问题是：考虑到它*总是*需要一个模板参数，我们实际上如何构造这样一个构建器？嗯，恐怕你现在需要一个新类型，而不仅仅是一个变量。因此，你需要在某处构造类似以下内容：

```cpp
class MyBuilder : public PersonBirthDateBuilder<MyBuilder> {};
```

这可能是最烦人的实现细节：你需要有一个递归模板类型的非模板继承者才能使用它。

话虽如此，将所有内容整合在一起，你现在可以使用该构建器，利用继承链中的所有方法：

```cpp
MyBuilder mb;
auto me =
    mb.called("Dmitri")
      .works_as("Programmer")
      .born_on("01/01/1980")
      .build();
cout << me;
// name: Dmitri position: Programmer date_of_birth: 01/01/1980
```

## 总结

构建器模式的目标是定义一个专门用于逐步构建复杂对象或对象集合的组件。我们观察到构建器的以下关键特征：

*   构建器可以拥有流畅接口，该接口可用于通过单个调用链进行复杂构建。为了支持这一点，构建器函数应返回 `this` 或 `*this`。
*   为了强制 API 用户使用构建器，我们可以使目标对象的构造函数不可访问，然后定义一个返回构建器的静态 `create()` 函数。
*   通过定义适当的运算符，可以将构建器强制转换为对象本身。
*   由于统一初始化语法，Groovy 风格的构建器在 C++ 中是可能的。这种方法非常通用，允许创建各种 DSL。
*   单个构建器接口可以公开多个子构建器。通过巧妙使用继承和流畅接口，可以轻松地从一种构建器切换到另一种构建器。

只是为了重申我已经提到过的一点，当对象的构建是一个*非平凡*过程时，使用构建器模式才有意义。那些可以通过有限数量且命名合理的构造函数参数明确构建的简单对象，可能应该使用构造函数（或依赖注入），而不需要构建器。

脚注 1