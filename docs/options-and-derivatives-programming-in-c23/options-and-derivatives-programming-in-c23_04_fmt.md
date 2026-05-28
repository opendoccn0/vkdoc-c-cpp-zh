# 4. 面向对象技术

在过去 30 年里，面向对象技术已成为软件设计和开发的标准。由于 C++ 完全支持面向对象编程，因此，要解决期权和衍生品编程带来的诸多挑战，深入理解面向对象技术至关重要。

本章为你提供了需要掌握的编程主题的实用总结，以帮助你精通期权和衍生品分析领域相关的面向对象概念和技术。本章涵盖的部分主题包括：

*   **C++ 中的基本面向对象概念：** 快速回顾 C++ 中实现的面向对象概念，并辅以基于衍生品和期权的示例。
*   **问题划分：** 如何使用特定的 C++ 技术将问题划分为类及相关的面向对象概念。
*   **设计方案：** 如何使用类和对象解决金融工程中的问题。
*   **复用面向对象组件：** 如何创建可复用的 C++ 组件，这些组件可以集成到你自己的完整应用程序中，甚至可以作为外部库分发。

## 面向对象编程概念

面向对象编程提供了一套有助于计算机软件开发的原则。使用面向对象编程技术，你可以轻松地组织代码，并为应用程序逻辑和常用组件库创建高级抽象。通过这种方式，面向对象技术可用于改进和复用现有组件，并简化整体开发过程。面向对象编程提倡一种使用在更高抽象层级上运行的逻辑元素来创建软件的方式。

在考虑不同的软件编程风格时，使用能为所需编程风格提供充分支持的工具和语言非常重要。C++ 被设计为一种多范式编程语言（见图 4-1）；因此，它能够很好地支持多种编程风格，包括：

![](img/371837_3_En_4_Fig1_HTML.jpg)
四种编程范式中的概念列表。A. 结构化编程包括数据结构、函数和控制流。B. 面向对象编程包括类、多态和封装。C. 函数式编程包括闭包、柯里化和递归。D. 模板编程包括模板、容器和泛型算法。
**图 4-1** C++ 支持的四种编程范式所用概念的对比

*   **结构化编程：** 在结构化编程中，代码按照函数和数据结构来组织。每个函数使用标准的控制流结构，例如 `for`、`while`、`do` 和 `if/then/else` 来组织代码。虽然这种编程风格以前被单独使用，但现在它更常作为面向对象或函数式方法的一部分来使用。
*   **函数式编程：** 在这种编程风格中，函数是最重要的组成元素。函数也被视为一等公民：在此编程范式中，它们可以被存储并作为参数传递给其他函数。C++11 标准增强了对函数式编程的支持，详见第 8 章。
*   **泛型编程（或基于模板的编程）：** 模板允许程序员创建参数化类型。这些类型可用于实现与特定类型无关的概念。一个常见的例子是容器类，如 `std::vector`，它可以用于在连续内存中存储任意类型的元素序列。
*   **面向对象编程：** 一种将代码组织成类并以对象形式共享的编程风格。在面向对象范式中，对象可以响应那些在 C++ 中作为成员函数实现的操作。封装和继承是支持面向对象系统实现的常用机制。

C++ 为面向对象概念提供了全面的支持。本书前面的章节已经使用了其中一些支持元素，包括类、可以从这些类实例化的对象，以及它们的成员（如构造函数和析构函数）等。在本章中，你将学习更多在实际应用程序中常用的面向对象概念，并辅以直接在 C++ 中实现期权和衍生品的示例。

请记住，面向对象编程的主要元素可以总结如下：

*   **封装：** 此概念指的是将程序职责划分到不同的语言元素中。C++ 提供了类，可用于以清晰的方式封装所需的功能。在规划应用程序并使用 C++ 编写代码时，最好先确定需要表示为类的主要概念，并将相关的过程代码封装到该类的成员函数中。
*   **继承：** C++ 允许程序员通过新操作来扩展一个类。这通过继承的概念得以实现，即一个新类继承现有类（称为其父类）中所有可用的操作。继承还允许程序员通过添加提供所需功能的新成员函数，为现有类增加新功能。
*   **多态：** C++ 中的派生类通过添加新成员函数来扩展可用类。派生类还可以修改那些已标记为 `virtual` 关键字的现有成员函数的行为。C++ 中的多态是通过使用虚函数来定义的，这些虚函数随后通过虚函数表进行分派，大多数编译器都采用这种实现方式。

尽管 C++ 提供的功能远不止纯面向对象编程，但仅凭这些元素，就可以在各种领域（例如金融应用）中创建非常复杂且高效的应用程序。在本章的剩余部分，你将看到如何利用这些面向对象概念来解决金融衍生品中出现的问题。

注意：使用面向对象技术进行软件开发，不仅允许将实现与接口分离，还要求明确定义这些概念。一位优秀的 C++ 程序员擅长将问题分解为更小的组件，然后这些组件可以被编码成独立的类。虽然我在这本书中只能给出这个过程的一些例子，但面向对象软件的设计与分析是一个复杂且重要的阶段，它应该成为你在每个软件项目中付出努力的一部分。

### 封装

封装的思想是定义可由单个类实现的抽象操作。一旦这些操作通过类接口变得可用，类的使用者就可以使用它们，而无需了解实现的内部细节，例如变量、常量以及其他仅在本地用于实现所需功能的内部代码。

封装最重要的方面是隐藏数据的能力，这些数据随后成为目标类的成员变量。例如，考虑一个代表*信用违约互换*的类。该类应包含足够的信息，以确定如何存储和交易此类金融工具。关于必须封装到此类中的数据示例，你可能需要考虑以下几点：

*   **标的工具**：作为合同基础的金融工具。例如，它可以是特定公司的一组债券、现金或其他一些预先确定的金融工具。
*   **交易对手**：违约互换支付的接收机构。通常，当目标机构违约时进行支付。
*   **偿付价值**：违约互换合同的货币价值。如果合同支付条件被触发，此偿付将在机构之间转移。
*   **期限**：合同的期限，到期后合同终止。
*   **利差成本**：买方为维持合同而进行的定期支付。许多合同要求在固定周期（例如每月或每年）支付等额的利差。

通过使用封装来表示 CDS 合同，C++ 开发者可以简单地创建一个包含所有这些数据元素的类。例如，下面是一个简单的 CDS 类，它代表了前面描述的概念。我们首先列举可能的标的工具值。

注意：`enum`（例如 `CDSUnderlying`）是 C 和 C++ 中使用的一种技术，用于定义具有不同整数值的相关常量，这些常量稍后可以在代码中重用。

```
enum CDSUnderlying {
    CDSUnderlying_Bond,
    CDSUnderlying_Cash,
    // 其他值在此处...
};

class CDSContract {
public:
    CDSContract();
    CDSContract(const CDSContract &p);
    ~CDSContract();
    CDSContract &operator=(const CDSContract &p);
    // 其他成员函数在此处...

private:
    std::string m_counterpart;
    CDSUnderlying m_underlying;
    double m_payoff;
    int m_term;
    double m_spreadCost;
};
```

通过这个定义，你将对应于一个 CDS 合同的所有信息封装到一个单一的类中。因为数据成员是私有的，这意味着只有类内部的变量和方法才能访问定义为私有的元素。这种安排的主要优点是，不允许 `CDSContract` 类外部的任何代码访问私有数据，从而实现了真正的封装。

如果需要提供对一个或多个类数据成员的访问，有两种选择。可以将数据成员移到类的公有部分，但这会使数据成员可能在 `CDSContract` 类不知情的情况下被更改。

更好的方法是按具体情况提供访问成员函数。例如，你可以允许其他对象通过成员函数访问交易对手和偿付成员变量，如下所示：

```
class CDSContract {
public:
    CDSContract();
    CDSContract(const CDSContract &p);
    ~CDSContract();
    CDSContract &operator=(const CDSContract &p);
    std::string counterpart() { return m_counterpart; }
    void setCounterpart(const std::string &s) { m_counterpart = s;    }
    double payoff() { return m_payoff;   }
    void setPayoff(double payoff) { m_payoff = payoff; }

private:
    std::string m_counterpart;
    CDSUnderlying m_underlying;
    double m_payoff;
    int m_term;
    double m_spreadCost;
};
```

使用这种策略，对 `m_counterpart` 和 `m_payoff` 的任何更改都只会通过对 `CDSContract` 类的操作发生。这意味着该类可以对这些值的任何变化做出反应，从而提供对这些数据的适当封装。例如，假设每当 CDS 合同的交易对手发生变化时，你想要重置偿付价值。可以通过以下方式实现：

# 封装、继承与多态

```cpp
class CDSContract {
public:
    // ...
    std::string counterpart() { return m_counterpart; }
    void setCounterpart(const std::string &s);
    double payoff() { return m_payoff;   }
    void setPayoff(double payoff) { m_payoff = payoff; }
private:
    std::string m_counterpart;
    CDSUnderlying m_underlying;
    double m_payoff;
    int m_term;
    double m_spreadCost;
    static double kStandardPayoff;
};
```

```cpp
void CDSContract::setCounterpart(const std::string &s)
{
    m_counterpart = s;
    setPayoff(kStandardPayoff);
}
```

每当合同的交易对手发生变化时，该类会通过将偿付重置为标准值（由常量`kStandardPayoff`定义）来做出反应。如果`m_counterpart`数据成员没有被正确地封装到`CDSContract`类中，这是不可能实现的。

### 继承

封装带来的好处使得用 C++ 编写的代码易于实现和维护。然而，通常需要扩展这些代码，以处理原始类设计者无法预料的情况。在这种情况下，你可以使用继承作为一种强大的方式，使你的类适应新的需求。

注意，尽管继承是一个强大的工具，但过度使用可能会导致实现难以维护和扩展。主要问题在于，很容易创建出在不同层级具有不同行为的深层类层次结构。这使得难以孤立地分析各个类的行为。

通过使用继承，可以创建一个包含与现有类相同数据和行为的新类。这个新类被称为*派生类*，而原始类被称为*基类*或*父类*。例如，一个*仅贷款信用违约互换*是一种信用违约互换，其保护基于对目标实体发放的有担保贷款。

这种有用的信用违约互换类型可以被建模为一个新类，它继承自原始的`CDSContract`类。如果你需要从基类`CDSContract`创建一个派生类`LoanOnlyCDSContract`，C++ 语法如下：

```cpp
class LoanOnlyCDSContract : public CDSContract {
public:
    // 构造函数在此处
    void changeLoanSource(const std::string &source);
private:
    std::string m_loanSource;
};
```

`public`关键字用于表示基类`CDSContract`的公有接口对新类仍然可用。`changeLoanSource`成员函数用于确定信用违约互换合约所使用的贷款来源。然后，贷款来源被存储在`m_loanSource`成员变量中。

请注意，继承创建的新类可以访问基类的所有公有和受保护接口。因此，在处理`LoanOnlyCDSContract`时，你仍然可以调用原始`CDSContract`类中的任何方法。另一方面，私有函数和数据成员对派生类是不可用的。如果你预见到某个类可能被用作层次结构的基类，它应该通过使用受保护的变量和函数来提供对某些非公有接口的访问。因此，继承也需要基类和派生类之间一定程度的协作。

注意，继承要求新类在与原始类相似的上下文中使用。因此，不应使用继承来创建那些与原始类仅有表面相似性的类。特别是，从基类继承的类可以在与原始类相同的代码中使用。如果你需要的新类不符合此条件，那么最好创建一个具有专门接口的独立类。

继承是实现面向对象编程中许多其他可用技术的基础技术。因此，诸如多态和抽象函数等概念之所以成为可能，正是由于使用了继承。

### 多态

虽然继承本身提供了一种有用的扩展机制，但其最大的优势在于能够在特定情况下改变基类的原始行为。在 C++ 中，这是通过使用`virtual`关键字来标记具有多态行为的成员函数来实现的。

例如，假设`CDSContract`类需要计算某个特定日期的合约价值。此操作可以在类级别执行，但对于每个具体的实现会略有不同。类的具体实现可能希望考虑基类级别不可用的特定因素，例如标的资产、合约结构和计算模型的差异。

基于这些及其他原因，在基类中可能无法确定计算合约价值的最佳方式，而必须将其委托给派生类。这样的派生类将拥有额外的数据，可以用来比基类更精确地计算合约价格。

如果你使用 C++ 的虚机制，这种行为改变可以在派生类中实现。从语法上讲，只要在原始类中使用`virtual`关键字修饰成员函数，就可以实现这种多态行为。`virtual`关键字是一种 C++ 工具，它允许函数根据执行函数调用的具体实例而表现出不同的行为。

例如，为了支持计算合约价值所需的多态行为，`CDSContract`基类应编码如下：

```cpp
class CDSContract {
public:
    CDSContract();
    CDSContract(const CDSContract &p);
    ~CDSContract();
    CDSContract &operator=(const CDSContract &p);
    std::string counterpart() { return m_counterpart; }
    void setCounterpart(const std::string &s);
    double payoff() { return m_payoff;   }
    void setPayoff(double payoff) { m_payoff = payoff; }
    virtual double computeCurrentValue(const Date &d);
private:
    std::string m_counterpart;
    CDSUnderlying m_underlying;
    double m_payoff;
    int m_term;
    double m_spreadCost;
    static double kStandardPayoff;
};
```

`virtual double computeCurrentValue(const Date &d);`这一行声明了一个新的成员函数，该函数可以被派生类重写。

注意，虚方法需要被编译器识别。因此，`virtual`关键字必须直接出现在基类中，而不仅仅是在派生类中。如果一个成员函数应该具有多态行为，你必须使用`virtual`向编译器传达此信息。重写一个非`virtual`的成员函数不会创建多态对象，并且在大多数编译器中会导致警告。

从`CDSContract`派生的类可以实现之前声明的`virtual`成员函数，以便在创建该派生类的实例时可以调用它。以下展示了如何为`LoanOnlyCDSContract`子类实现这一点。

`isTradingDay`成员函数在当前日期不是节假日或周末时返回 true：

```cpp
class LoanOnlyCDSContract : public CDSContract {
public:
    // 构造函数在此处
    void changeLoanSource(const std::string &s);
    virtual double computeCurrentValue(const Date &d);
private:
    std::string m_loanSource;
};
```

无论是在基类还是派生类中，`virtual`函数的实现语法与其他成员函数并无不同。编译器使用它来确定处理被调用的虚函数的正确方式。

`virtual`函数的使用是通过指针和引用进行多态调用来确定的。例如，考虑以下使用`CDSContract`和`LoanOnlyCDSContract`的代码：

```cpp
void useContract(bool isLOContract, Date &currentDate)
{
    CDSContract *contract = nullptr;
    if (isLOContract)
    {
        contract = new LoanOnlyCDSContract();
    }
    else
    {
        contract = new CDSContract(); // 普通 CDS 合约
    }
    contract->computeCurrentValue(currentDate);
    delete contract;
}
```

`useContract`函数接收两个参数：布尔值`isLOContract`，用于指示所使用的合约为纯贷款 CDS；第二个参数是使用合约的当前日期。函数中的第一行

```cpp
CDSContract *contract = nullptr;
```

确定了将要创建的对象的基类。与 C++ 中的任何面向对象对象一样，指向基类的指针（或引用）可用于指向任何派生类的对象。在本例中，指向`CDSContract`类（作为基类）的指针也可用于指向`LoanOnlyCDSContract`类型的对象。该指针被初始化为`nullptr`。

关键字`nullptr`是在 C++11 标准中引入的。它提供了一种将指针初始化为空值的方法，而无需使用诸如 NULL（在 C 语言中使用，但在 C++中通常避免使用）之类的宏，或使用值 0（该值容易与数值表达式混淆）。`nullptr`关键字可用于初始化指针，使其包含一个已知值。在 C++中，当无法检索或计算出特定结果时，也可以使用 `nullptr`。

接下来的几行确定了将要实例化的具体类型。如果`isLOContract`标志设置为 true，则使用`new`关键字创建一个`LoanOnlyCDSContract`类型的新对象。否则，该函数会创建一个`CDSContract`类型的对象作为默认值。在更复杂的应用程序中，不应使用标志来编码类型，而应将其作为参数传递，或由应用程序的某些部分提供。

下一行

```
contract->computeCurrentValue(currentDate);
```

使用指针`contract`对`computeCurrentValue`进行多态调用。多态调用机制将根据`contract`指针所指向实例的具体类，确定成员函数的正确实现。下一节将解释该机制在实际中如何工作，以及它如何影响 C++中对象的创建和使用。

### 多态性与虚函数表

通过虚函数使用多态性的第一步，是理解它们与普通成员函数的区别。当调用虚函数时，编译器必须确定调用的类型，并将其转换为二进制代码，以执行对正确实现的调用。在 C++中，这是通过所谓的`虚函数表机制`完成的。

虚函数表是一个函数向量，为每个至少使用一个虚函数的类创建。虚函数表存储了为该特定类型声明的虚函数的地址，如图 4-2 所示。

![](img/371837_3_En_4_Fig2_HTML.jpg)

图示展示了三个方块，分别代表类 A、类 B : public A 和类 C : public A。每个方块列出了从`f1`到`f5`的一组函数。

图 4-2

类 A、B 和 C 共享的虚函数，并存储在其各自的虚函数表中

如图 4-2 所示，类 A 是基类，它包含多个虚函数，此处用名称`f1`到`f5`表示。这些表中的槽位存储了指向该类所用实现的指针。另外两个类——B 和 C——通过公有接口声明为派生类。这使得类 B 和 C 各自继承一个虚函数表，该表至少包含相同的函数指针（派生类可以根据需要添加更多虚函数）。

每个类都可以定义自己的虚函数版本，因此，指向该函数的指针会存储在虚函数表的相应位置。编译器在创建每个类所需的数据结构时，会填充虚函数表。在执行时，虚函数表可供此示例中定义的每个类所执行的代码使用。

在运行时，C++编译器生成的代码可以检索函数指针在表中的存储位置。然后，使用给定的参数调用该函数。首先，编译器检索与该类关联的虚函数表的位置。然后，编译器在距离表起始位置一个预定义偏移量处找到函数指针。最后，程序使用存储在该位置的函数指针进行间接调用。

如果你利用这些信息来理解 C++代码的工作方式，就能看到`CDSContract`及其派生类如何执行对`computeCurrentValue`成员函数的调用，如下代码行所示：

```
contract->computeCurrentValue(currentDate);
```

实现执行的第一步是找到存储在`contract`指针中的特定对象的虚函数表。然后，搜索与虚函数`computeCurrentValue`对应的槽位，该槽位通常位于编译器确定的、距离向量起始位置固定偏移量处。最后，以这种方式检索到的函数指针被间接调用，从而实现对正确实现的函数调用。

尽管调用虚函数所需的步骤序列看似复杂，但现代编译器可以使用虚函数表技术生成非常高效的代码。通过代码优化，虚函数调用最终往往仅相当于一次对函数指针的调用。

### 虚函数与虚析构函数

另一个可以用 `virtual` 关键字标注的成员函数是析构函数。你可能还记得，当对象离开作用域时，析构函数会被自动调用（在编译器生成的代码中），其目的是回收对象所使用的资源。

析构函数也可以通过关键字 `delete` 来调用。当使用 `delete` 时，代码会调用析构函数并释放该对象在此之前所占用的内存。因此，在调用 `delete` 之后，该指针将不再有效。

当虚函数是类的一部分时，考虑析构函数的作用非常重要。原因在于，对象的清理是特定于类的活动，对于每个包含额外资源（如内存、网络连接或图形上下文）的派生类，都需要重写该活动。因此，析构函数通常需要不同的实现来执行正确的清理和释放操作。

基于这些原因，在多态类中处理析构函数的正确方法是在其定义中使用虚机制。这为每个子类提供了调用特定析构函数的手段，即使是通过基类指针调用也是如此。

例如，考虑当基类中的析构函数不是虚函数时会发生什么。

```
class CDSContract {
public:
CDSContract();
CDSContract(const CDSContract &p);
~CDSContract() { std::cout << " 基类删除 " << std::endl; }
CDSContract &operator=(const CDSContract &p);
std::string counterpart() { return m_counterpart; }
void setCounterpart(const std::string &s);
double payoff() { return m_payoff;   }
void setPayoff(double payoff) { m_payoff = payoff; }
virtual double computeCurrentValue(const Date &d);
// ...
};
```

派生类 `LoanOnlyCDSContract` 将具有以下简单的定义，它仅打印一条信息性消息：

```
class LoanOnlyCDSContract : public CDSContract {
public:
LoanOnlyCDSContract() { std::cout << " 派生类删除 "
<< std::endl; }
// 构造函数在此处
void changeLoanSource(const std::string &s);
virtual double computeCurrentValue(const Date &d);
private:
std::string m_loanSource;
};
```

如果从客户端代码调用，这些定义可能会导致未定义的行为。例如，考虑以下代码片段：

```
void useBasePtr(CDSContract *contract, Date &currentDate)
{
contract->computeCurrentValue(currentDate);
delete contract;
}
```

这段代码接收一个 `CDSContract` 类型的指针，用它调用一个虚函数，然后对其使用 `delete` 运算符。当以下列方式调用时：

```
void callBasePtr()
{
Date date(1,1,2010);
useBasePtr(new LoanOnlyCDSContract(), date);
}
```

该代码具有未定义的行为，因为编译器无法保证派生类的析构函数会被找到并执行。从编译器的角度来看，当对象被销毁时，非虚析构函数不需要被调用。

要解决这个问题，正确的做法是在基类中将析构函数声明为虚函数。只需对该定义进行简单修改即可实现：

```
class CDSContract {
public:
CDSContract() {}
CDSContract(const CDSContract &p);
virtual ~CDSContract() { std::cout << " 基类删除 " << std::endl; }
CDSContract &operator=(const CDSContract &p);
// ... 其他成员在此处
};
```

一旦在基类中声明了虚析构函数，所有派生类也将包含一个虚析构函数，无论是否使用 `virtual` 关键字。这是由包含析构函数地址的虚函数表的存在所保证的，如上一节所述。此更改后，`callBasePtr` 函数的结果保证如下：

```
$ ./CDSApp
派生类删除
基类删除
```

### 抽象函数

C++ 中实现多态的另一种机制是抽象函数。这种抽象函数与虚函数密切相关，但它们的出现会将包含它们的类标记为抽象类，而抽象类不能直接实例化。

当一个函数应该在派生类中提供，但基类无法提供明确的默认行为时，通常会使用抽象类。当基类仅提供算法的框架，而细节有意未指定时，这是一种常见情况。其思想是，派生类必须提供缺失的功能，从而使派生类对特定应用有用。

抽象函数的语法与虚函数的语法类似。成员函数前面加上之前见过的 `virtual` 关键字。此外，使用语法 `= 0;` 来终止抽象函数的声明。请注意，只需要声明，因为抽象函数不需要实现（尽管如果有的话也可以提供）。

例如，考虑`CDSContract`类有一个处理信用事件的成员函数。在信用违约互换的世界里，信用事件是指公司宣布破产时发生的事情。处理此事件对于每个实体和CDS类型都不同；因此，我希望将此成员函数设为抽象虚函数：

```cpp
class CDSContract {
public:
    CDSContract() {}
    CDSContract(const CDSContract &p);
    virtual ~CDSContract() { std::cout << " 基类删除 " << std::endl; }
    CDSContract &operator=(const CDSContract &p);
    std::string counterpart() { return m_counterpart; }
    void setCounterpart(const std::string &s);
    double payoff() { return m_payoff;   }
    void setPayoff(double payoff) { m_payoff = payoff; }
    virtual double computeCurrentValue(const Date &d);
    virtual void processCreditEvent() = 0;
    // ...
};
```

如果一个基类包含至少一个抽象虚函数，它就变成了一个抽象类，并且自身不能被实例化。原因在于，可以认为该类是“不完整的”，因为它的至少一个虚函数没有实现。根据这些定义，以下代码将变得无效：

```cpp
CDSContract *createSimpleContract()
{
    CDSContract *contract = new CDSContract();   ///
    错误：CDSContract 现在是抽象类
    contract->setCounterpart("IBM");
    return contract;
}
```

一旦定义了抽象成员函数，直接派生类必须实现该函数，否则它们也会变成抽象类。例如，派生类`LoanOnlyCDSContract`现在必须实现`processCreditEvent`才能被客户端代码使用。即使是一个简单的实现也允许实例化`LoanOnlyCDSContract`。

```cpp
class LoanOnlyCDSContract : public CDSContract {
public:
    LoanOnlyCDSContract() { std::cout << " 派生类删除 "
                                     << std::endl; }
    // 构造函数在此处
    void changeLoanSource(const std::string &s);
    virtual double computeCurrentValue(const Date &d);
    virtual void processCreditEvent();
private:
    std::string m_loanSource;
};

void LoanOnlyCDSContract::processCreditEvent()
{
}
```

抽象成员函数甚至可以在抽象类内部自由使用，即使该成员函数的主体未定义。例如，这是`CDSContract::computeCurrentValue`成员函数的一个有效定义：

```cpp
double CDSContract::computeCurrentValue(const Date &d)
{
    if (!counterpart().empty())
    {
        processCreditEvent(); // 确保没有信用事件；
    }
    return calculateInternalValue();  //
    使用内部计算函数
}
```

### 构建类层次结构

面向对象代码的优势之一在于能够围绕类定义的概念框架来组织应用程序。类层次结构允许共享通用逻辑，这些逻辑可以轻松地在其他上下文中复用。合理使用类层次结构可以减少代码重复量，并使应用程序更易于理解和维护。

可以围绕应用程序使用的重要概念来构建类层次结构。例如，在基于衍生品的应用程序中，`CDSContract`类将成为类层次结构的根节点候选。图4-3展示了CDS合约可能的类层次结构，其中包含以下合约类型的派生类：

![](img/371837_3_En_4_Fig3_HTML.jpg)
图4-3 以基类`CDSContract`为根节点的类层次结构

流程图展示了CDS合约的类层次结构。它们分别是：仅贷款型、对冲型、裸型、固定利率型、浮动利率型以及税收优惠型CDS合约。

- `LoanOnlyCDSContract`：基于对其他机构贷款的CDS合约，具有处理这些贷款的特殊逻辑。
- `HedgedCDSContract`：一种CDS合约类型，通过使用其他资产类别进行对冲，旨在降低合约风险。
- `NakedCDSContract`：一种特殊的CDS合约，合约卖方并不拥有合约中约定的标的资产。
- `FixedInterestCDSContract`：一种CDS类型，合约要求在指定协议期间内采用固定利率。
- `VariableInterestCDSContract`：一种CDS类型，合约使用浮动利率定义，并采用公认的利率基准。
- `TaxAdvantagedCDSContract`：一种特殊的CDS合约类型，利用特殊的税收结构。

所有这些CDS合约衍生品都将受益于基类`CDSContract`的代码共享。因此，诸如CDS定价、合约创建和合约维护等通用功能可以集中存储，并尽可能多地供不同类型的CDS合约使用。

尽管创建类层次结构是代码维护和共享的有效技术，但在某些情况下，继承可能并非组织代码的最佳策略。能够识别出其他方法更适用的场景至关重要。以下是使用继承的一些潜在缺点：

- **类之间耦合度增加**：一旦决定使用继承，类之间就会产生很大的相互依赖性。基类的一个微小改动可能会影响所有派生类。如果基类的功能和职责频繁变化，那么继承可能不是最佳解决方案。
- **编译时的物理依赖**：在C++中，继承还会在类之间产生编译时依赖。为了生成正确的代码，C++编译器需要访问每个基类的定义。这可能导致编译时间增加，有时这是不可取的，尤其是在大型软件项目中。
- **信息耦合度增加**：类层次结构可能还要求开发者学习不同层级中多个类的实现。当类设计不佳且其操作信息不明确时，这一点尤为必要。

### 对象组合

使用面向对象技术组织和编码的另一种策略是对象组合。组合是继承的一种替代方案，通过它你可以使用对象的行为，而无需依赖直接的类/子类关系。

要使用对象组合，你需要将具有所需行为的对象作为成员变量存储在包含对象中。这是基本策略，在C++中至少可以通过三种方式实现：

- **存储指向对象的指针**：在这种情况下，仅将指向对象的指针作为类的一部分存储。此选项允许在类内部创建对象，或从类的使用者处作为参数传入，然后存储在成员变量中。
- **存储对象的引用**：此选项允许类接收对现有对象的引用，但不允许在构造函数执行后创建对象。C++中的引用不能被重新赋值，这就要求存储的对象在容器对象存在的整个期间内必须有效。
- **将对象直接存储为成员变量**：在这种情况下，包含类承担存储所需对象的全部责任。同时，编译器需要知道作为成员变量存储的对象的精确大小和类型，这降低了此方法的灵活性。

通过对象组合，一个类可以使用另一个类提供的功能，而无需使用继承。

例如，假设`CDSContract`类需要一个快速计算积分的方法。在这种情况下，一个好的方法是使用对象组合策略来访问积分功能，而不是将此功能添加到基类中。例如，你可以通过向`CDSContract`构造函数传递一个指向`MathIntegration`对象的指针，并将该指针存储为成员函数来实现。代码如下所示：

```cpp
class MathIntegration;
class CDSContract {
public:
    CDSContract() {}
    CDSContract(MathIntegration *mipt);
    CDSContract(const CDSContract &p);
    virtual ~CDSContract() { std::cout << " base delete " << std::endl; }
    CDSContract &operator=(const CDSContract &p);
    // 其他成员函数在此处
private:
    std::string m_counterpart;
    CDSUnderlying m_underlying;
    double m_payoff;
    int m_term;
    double m_spreadCost;
    MathIntegration *m_mipt;
    static double kStandardPayoff;
};
```

# C++面向对象特性在金融开发中的应用

必要时，可以使用该指针访问存储在 `MathIntegration` 类中的功能。这种设计的最佳之处在于 `CDSContract` 和 `MathIntegration` 类之间的耦合度很低。每个类都可以独立演进，根据需要添加新功能，而无需相互依赖。

## 何时使用面向对象特性？

由于 C++ 是一种支持多种编码风格的语言，因此自然会提出一个问题：何时应使用面向对象特性，而非函数式、基于模板或其他编程技术。当你希望围绕对象组织代码、封装数据与行为，并提升模块化与可复用性时，就应该使用 C++ 的面向对象特性。

以下是一些特别适合使用面向对象特性的场景：

*   **代码组织：** 面向对象编程通过将相关数据和行为分组到对象中，提供了一种自然的代码组织方式。这提高了代码的可读性和可维护性，并有助于更好地组织复杂系统。
*   **封装：** 面向对象编程允许你将数据和行为封装在对象内部，从而实现数据隐藏和抽象。封装有助于实施访问控制，并通过允许对象通过定义良好的接口进行通信，促进模块化设计。
*   **代码复用：** 继承和多态是面向对象编程的关键特性，它们促进了代码复用。继承允许创建派生类，这些类继承并扩展基类的功能，从而促进代码复用并减少重复。多态允许不同类型的对象互换使用，从而实现灵活且可复用的代码。
*   **模块化与可扩展性：** 面向对象编程促进了模块化，使你能够将复杂系统分解为更小、更易于管理的组件（对象）。这种模块化便于维护、测试和扩展，因为一个对象中的更改对系统其他部分的影响有限。
*   **设计模式：** 面向对象特性与常见的软件设计模式高度契合。许多设计模式，如工厂模式、观察者模式和策略模式，都依赖多态和封装来解决反复出现的设计问题。面向对象编程使这些模式的实现和理解更加容易。
*   **团队协作：** 面向对象编程为开发者提供了一种通用的范式和词汇表，使团队成员更容易协作并理解彼此的代码。类、对象和继承等面向对象概念在业界被广泛理解和使用。
*   **对现实世界实体建模：** 面向对象编程允许你更自然地模拟现实世界的实体及其交互。通过将对象表示为类，将其关系表示为继承或组合，你可以创建反映现实问题领域的软件。

## 对象与 C++23

C++ 的面向对象能力通过标准最新版本（尤其是 C++23）中引入的新特性得到了增强。该语言的发展趋势是为编译时接口提供强大支持。这种强调使得编写与对象交互更安全的软件成为可能，同时减少了运行时所需的检查量，从而提高了性能。

其中一个例子是概念的引入。概念特性很复杂，无法在本章中完整解释，但简而言之，它意味着程序员现在可以在编译时向对象请求特性。例如，如果一个函数处理包含日期的对象，我们可以编写一个要求：传递给某个函数的任何对象都必须包含一个 `is_date` 成员函数。

C++23 的概念特性通过在编译时表达此类要求，可以避免对对象类型进行一些运行时检查。概念还有助于生成清晰的要求，并让编译器产生更好的错误消息。

以下是一个简单的示例，展示了 C++ 中的对象如何与概念交互：

```cpp
#include <concepts>
#include <vector>
#include <algorithm>

// 简单的期权合约类
class OptionContract {
public:
    virtual void sell() {
        // 卖出实现...
    }
};

template <typename OptionContainer>
void sellAllContracts(OptionContainer &oc)
requires std::same_as<typename OptionContainer::value_type, OptionContract*>
{
    std::for_each(oc.begin(), oc.end(),
        [](OptionContract* aContract) { aContract->sell(); } );
}

void useContracts() {
    std::vector<OptionContract*> contracts;
    // ...
    sellAllContracts(contracts);
}
```

在这段代码片段中，使用了 `concepts` 头文件来为概念提供库支持。然后，我们创建了一个名为 `OptionContract` 的简单类。这个类负责持有特定类型的期权合约，并且它知道如何使用 `sell()` 成员函数来卖出合约。随后，引入了一个名为 `sellAllContracts` 的模板函数。这个函数的特殊之处在于它包含一个 `requires` 语句，该语句可用于指定其操作类型的明确要求。在这个例子中，代码只要求参数是一个容器，且其 `value_type` 与 `OptionContract *` 相同。换句话说，参数必须是 `OptionContract` 对象指针的容器。

有了这个要求，函数的代码现在可以安全地调用 `OptionContract` 类的 `sell()` 方法，因为编译器已经知道 `oc` 容器的元素必须是 `OptionContract` 类型。

总的来说，概念特性允许你定义对模板参数的要求，从而提高泛型和面向对象代码的可读性和表现力。以下是另一个如何使用概念来检查代码的示例：

```cpp
#include <concepts>
#include <iostream>

// 概念：ArithmeticType
template <typename T>
concept ArithmeticType = std::is_arithmetic_v<T>;

// 函数模板
template <ArithmeticType T>
T add(T a, T b) {
    return a + b;
}

int main() {
    int result = add(5, 10);
    std::cout << "结果: " << result << std::endl;
    // 错误：'const char*' 不满足 'ArithmeticType' 概念
    // int invalidResult = add("Hello", "World");
    return 0;
}
```

上述代码使用 gcc 编译，并启用了 `-std=cxx2a` 编译器选项来激活 concepts 关键字。在这个例子中，我们定义了一个名为 `ArithmeticType` 的概念，它使用 `std::is_arithmetic_v` 特性来检查一个类型是否为算术类型。然后，我们定义了一个函数模板 `add`，它接受两个满足 `ArithmeticType` 概念的相同类型的参数。该函数将两个参数相加并返回结果。

在 `main` 函数中，我们通过使用两个整数调用 `add` 函数来演示其用法。由于 `int` 满足 `ArithmeticType` 概念，代码成功编译并执行，打印出结果。

如果我们尝试使用不满足 `ArithmeticType` 概念的参数（例如两个字符串字面量）来调用 `add`，代码将编译失败并产生错误。

## 结论

在本章中，我概述了 C++ 提供的面向对象概念，以及如何在金融开发社区中使用它们来解决期权和衍生品中出现的问题。

本章的第一部分总结了 C++ 中实现的面向对象的基本特性，包括封装、继承和多态的主要概念。你了解了 C++ 中通过虚函数实现多态行为所使用的技术。你还看到了虚函数是如何存储在虚函数表中的，这些虚函数表是为每个包含虚函数的类创建的。

本章还提供了一些使用面向对象方法高效解决金融编程中常见问题的示例，这些示例应用于期权和衍生品。下一章将介绍基于模板的概念，并解释如何使用它们为金融衍生品处理领域的问题创建高性能解决方案。