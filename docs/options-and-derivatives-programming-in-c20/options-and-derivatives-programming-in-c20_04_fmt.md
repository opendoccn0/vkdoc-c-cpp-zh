# 4. 面向对象技术

在过去 30 年里，面向对象技术已成为软件设计和开发的标准。由于 C++ 完全支持面向对象编程，因此，为了应对期权和衍生品编程带来的诸多挑战，深入理解面向对象技术至关重要。

本章对你需要掌握的编程主题进行了实用总结，以帮助你精通期权和衍生品分析领域中相关的面向对象概念和技术。本章涵盖的部分主题包括：

*   **C++ 中的基本面向对象概念：** 快速回顾 C++ 中实现的面向对象概念，并辅以基于衍生品和期权的示例。
*   **问题划分：** 如何使用特定的 C++ 技术将问题划分为类及相关的面向对象概念。
*   **设计解决方案：** 如何使用类和对象解决金融工程中的问题。
*   **复用面向对象组件：** 如何创建可复用的 C++ 组件，这些组件可以集成到你自己的完整应用程序中，甚至可以作为外部库分发。

## 面向对象编程概念

面向对象编程提供了一套有助于计算机软件开发的原则。使用面向对象编程技术，你可以轻松地组织代码，并为应用程序逻辑和常用组件库创建高级抽象。通过这种方式，面向对象技术可用于改进和复用现有组件，并简化整体开发过程。面向对象编程提倡一种使用在更高抽象层级上运行的逻辑元素来创建软件的方式。

在考虑不同的软件编程风格时，使用能够为所需编程风格提供充分支持的工具和语言非常重要。C++ 被设计为一种多范式编程语言（见图 4-1）；因此，它可以很好地支持多种编程风格，包括：

![../images/371837_2_En_4_Chapter/371837_2_En_4_Fig1_HTML.jpg](img/371837_2_En_4_Fig1_HTML.jpg)

图 4-1：C++ 支持的四种编程范式所用概念的对比

*   **结构化编程：** 在结构化编程中，代码按函数和数据结构进行组织。每个函数使用标准的控制流结构，例如 `for`、`while`、`do` 和 `if/then/else` 来组织代码。虽然这种编程风格以前是独立使用的，但现在它更常作为面向对象或函数式方法的一部分来使用。
*   **函数式编程：** 在这种编程风格中，函数是最重要的组合元素。函数也被视为一等公民：在此编程范式中，它们可以被存储并作为参数传递给其他函数。C++11 标准增强了对函数式编程的支持，详见第 8 章。
*   **泛型编程（或基于模板的编程）：** 模板允许程序员创建参数化类型。此类类型可用于实现与所采用的具体类型无关的概念。一个常见的例子是容器类，例如 `std::vector`，它可用于将任何类型的值以元素序列的形式存储在连续内存中。
*   **面向对象编程：** 一种将代码组织成类并以对象形式共享的编程风格。在面向对象范式中，对象可以响应那些在 C++ 中作为成员函数实现的操作。封装和继承是支持面向对象系统实现的常用机制。

C++ 为面向对象概念提供了全面支持。其中一些支持元素已在本书前面的章节中使用过，包括类、可从这些类实例化的对象，以及它们的成员（如构造函数和析构函数）等。在本章中，你将学习更多关于在实际应用程序中常用的面向对象概念，并辅以直接在 C++ 中实现期权和衍生品的示例。

请记住，面向对象编程的主要元素可以总结如下：

*   **封装：** 此概念指的是将程序职责划分到不同的语言元素中。C++ 提供了可用于以清晰方式封装所需功能的类。在规划应用程序并使用 C++ 进行编码时，确定需要表示为类的主要概念，并将相关的过程代码封装到该类的成员函数中，始终是一个好主意。
*   **继承：** C++ 允许程序员通过新操作来扩展一个类。这可以通过继承的概念实现，即一个新类继承现有类（称为其父类）中所有可用的操作。继承还允许程序员通过添加提供所需功能的新成员函数，为现有类增加新功能。
*   **多态性：** C++ 中的继承类通过添加新的成员函数来扩展已有的类。继承类还可以修改那些已标记为 `virtual` 关键字的现有成员函数的行为。C++ 中的多态性是通过使用虚函数来定义的，这些虚函数随后通过虚函数表进行调度，大多数编译器都是这样实现的。

尽管 C++ 提供的功能远不止纯粹的面向对象编程，但仅凭这些元素，就可以在各种领域（例如金融应用）中创建非常复杂且高效的应用程序。在本章的剩余部分，你将看到如何利用这些面向对象的概念来解决金融衍生品中出现的问题。

注意：使用面向对象技术进行软件开发，不仅允许将实现与接口分离，还要求对这些概念进行清晰的定义。一个优秀的 C++ 程序员擅长将问题分解为更小的组件，然后这些组件可以被编码成独立的类。虽然我在这本书中只能给出这个过程的例子，但面向对象软件的设计和分析是一个复杂且重要的阶段，它应该成为你每个软件项目工作的一部分。

### 封装

封装的概念是定义可以由单个类实现的抽象操作。一旦这些操作可用，类的客户端就可以使用它们，而无需了解实现的内部细节，例如变量、常量以及其他仅在本地用于实现所需功能的内部代码。

封装的一个重要方面是隐藏数据的能力，这些数据随后会成为目标类的成员变量。例如，考虑一个代表*信用违约互换*的类。该类应包含足够的信息，以确定如何存储和交易此类金融工具。对于必须封装到此类中的数据示例，你可能需要考虑以下几点：

*   **标的工具：** 作为合同基础的金融工具。例如，它可以是针对特定公司的一组债券、现金或其他一些预先确定的金融工具。
*   **交易对手：** 违约互换支付的目标机构。支付通常在目标机构违约时进行。
*   **偿付价值：** 违约互换合同的货币价值。如果合同支付条件被触发，此偿付将在机构之间转移。
*   **期限：** 合同的期限，到期后合同终止。
*   **利差成本：** 买方为维持合同而支付的经常性款项。许多合同要求在定期（例如每月或每年）支付相等的利差。

通过使用封装来表示 CDS 合同，C++ 开发人员可以简单地创建一个包含所有这些数据元素的类。例如，下面是一个简单的 CDS 类，它代表了前面描述的概念。我们首先给出一个可能的标的工具值的枚举。

注意：`enum`（例如 `CDSUnderlying`）是 C 和 C++ 中使用的一种技术，用于定义具有不同整数值的相关常量，这些常量可以在代码中重复使用。

```cpp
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

通过这个定义，你将对应于 CDS 合同的所有信息封装到一个单一的类中。因为数据成员是私有的，这意味着只有该类可以直接访问它们的状态。这种安排的主要优点是，不允许 `CDSContract` 类之外的任何代码访问私有数据，从而实现了真正的封装。

如果需要提供对一个或多个类数据成员的访问，有两种选择。可以将数据成员移到类的公有部分，但这会使数据成员有可能在 `CDSContract` 类不知情的情况下被更改。

更好的方法是逐个提供访问成员函数。例如，你可以允许其他对象通过成员函数访问交易对手和偿付成员变量，如下所示：

```cpp
class CDSContract {
public:
    CDSContract();
    CDSContract(const CDSContract &p);
    ~CDSContract();
    CDSContract &operator=(const CDSContract &p);

    std::string counterpart() { return m_counterpart; }
    void setCounterpart(const std::string &s) { m_counterpart = s; }
    double payoff() { return m_payoff; }
    void setPayoff(double payoff) { m_payoff = payoff; }

private:
    std::string m_counterpart;
    CDSUnderlying m_underlying;
    double m_payoff;
    int m_term;
    double m_spreadCost;
};
```

使用这种策略，对 `m_counterpart` 和 `m_payoff` 的任何更改都只会通过 `CDSContract` 类的操作发生。这意味着该类可以对这些值的任何变化做出反应，从而提供对这些数据的适当封装。例如，假设每当 CDS 合同的交易对手发生变化时，你都希望重置偿付价值。可以通过以下方式实现：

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

void CDSContract::setCounterpart(const std::string &s)
{
m_counterpart = s;
setPayoff(kStandardPayoff);
}
```

每当合同的交易对手发生变化时，该类会通过将偿付重置为标准值（由常量`kStandardPayoff`定义）来做出反应。如果`m_counterpart`数据成员没有被正确地封装到`CDSContract`类中，这是不可能实现的。

## 继承

封装带来的好处使得用C++编写的代码易于实现和维护。然而，通常需要扩展这些代码，以处理原始类设计者无法预料的情况。在这种情况下，你可以将继承作为一种强大的方式，使你的类适应新的需求。

通过使用继承，可以创建一个包含与现有类相同数据和行为的新类。这个新类被称为派生类，而原始类被称为基类或父类。例如，仅贷款信用违约互换是一种信用违约互换，其保护基于针对目标实体发放的有担保贷款。

这种有用的信用违约互换类型可以被建模为一个新类，它继承自原始的`CDSContract`类。如果你需要从基类`CDSContract`创建一个派生类`LoanOnlyCDSContract`，C++语法如下：

```cpp
class LoanOnlyCDSContract : public CDSContract {
public:
// 构造函数写在这里
void changeLoanSource(const std::string &source);
private:
std::string m_loanSource;
};
```

`public`关键字用于表示基类`CDSContract`的公有接口对新类仍然可用。`changeLoanSource`成员函数用于确定信用违约互换合约所使用的贷款来源。然后，贷款来源被存储在`m_loanSource`成员变量中。

请注意，继承创建了一个新类，它可以访问基类的所有公有和受保护接口。因此，在处理`LoanOnlyCDSContract`时，你仍然可以调用原始`CDSContract`类中的任何方法。另一方面，私有函数和数据成员对派生类是不可用的。如果你预见到某个类可能被用作层次结构的基类，它应该通过使用受保护的变量和函数来提供对某些非公有接口的访问。因此，继承也需要基类和派生类之间一定程度的协作。

注意：继承要求新类在与原始类相似的上下文中使用。因此，不应使用继承来创建与原始类仅有表面相似性的类。特别是，继承自基类的类可以在与原始类相同的代码中使用。如果你需要的新类不符合这一点，最好创建一个具有专门接口的独立类。

继承是实现面向对象编程中许多其他技术的基础技术。因此，多态和抽象函数等概念之所以成为可能，正是由于使用了继承。

## 多态

虽然继承本身提供了一种有用的扩展机制，但其最大的优势在于能够在特定情况下改变基类的原始行为。在C++中，这是通过使用`virtual`关键字来标记具有多态行为的成员函数实现的。

例如，假设`CDSContract`类需要计算某个特定日期的合约价值。这个操作可以在类级别执行，但对于每个具体的实现会略有不同。类的具体实现可能希望考虑基类级别无法获得的特定因素，例如标的资产、合约结构和计算模型的差异。

由于这些及其他原因，在基类中可能无法确定计算合约价值的最佳方式，必须将其委托给派生类。这样的派生类将拥有额外的数据，可以用来比基类更精确地计算合约价格。

如果你使用C++的虚机制，这种行为改变可以在派生类中执行。从语法上讲，只要在原始类中使用`virtual`关键字修饰成员函数，就可以实现这种多态行为。`virtual`关键字是一种C++工具，它允许函数根据执行函数调用的具体实例而表现出不同的行为。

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

`virtual double computeCurrentValue(const Date &d);`这一行声明了一个新的成员函数，它可以被派生类重写。

注意：虚方法需要被编译器识别。因此，`virtual`关键字必须直接出现在基类中，而不仅仅是在派生类中。如果一个成员函数应该具有多态行为，你必须使用`virtual`向编译器传达此信息。重写一个非`virtual`的成员函数不会创建多态对象，并且在大多数编译器中会导致警告。

从`CDSContract`派生的类可以实现之前声明的`virtual`成员函数，以便在创建该派生类的实例时可以调用它。以下是针对`LoanOnlyCDSContract`子类如何实现这一点。`isTradingDay`成员函数如果当前日期不是节假日或周末，则返回`true`：

```cpp
class LoanOnlyCDSContract : public CDSContract {
public:
// 构造函数写在这里
void changeLoanSource(const std::string &s);
virtual double computeCurrentValue(const Date &d);
private:
std::string m_loanSource;
};
```

无论是在基类还是派生类中，`virtual`函数的实现语法与其他成员函数并无不同。编译器使用它来确定处理被调用的虚函数的正确方式。

虚函数的使用是通过指针和引用的多态调用来确定的。例如，考虑以下使用`CDSContract`和`LoanOnlyCDSContract`的代码：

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

`useContract`函数接收两个参数：布尔值`isLOContract`，用于指示所使用的合约是否为仅贷款型CDS；第二个参数是使用合约的当前日期。函数中的第一行

```cpp
CDSContract *contract = nullptr;
```

确定了将要创建的对象的基类。与C++中的任何面向对象对象一样，指向基类的指针（或引用）可用于指向任何派生类的对象。在此例中，指向`CDSContract`类（作为基类）的指针也可用于指向`LoanOnlyCDSContract`类型的对象。该指针被初始化为`nullptr`。

注意：关键字`nullptr`是在C++11标准中引入的。它提供了一种无需使用宏`NULL`（在C语言中使用，但C++中通常避免使用）或数值`0`（容易与数值表达式混淆）即可将指针初始化为空值的方法。

接下来的几行确定了将要实例化的具体类型。如果 `isLOContract` 标志设置为 true，则使用 `new` 关键字创建一个 `LoanOnlyCDSContract` 类型的新对象。否则，函数默认创建一个 `CDSContract` 类型的对象。在更复杂的应用程序中，类型不应通过标志进行编码，而应作为参数传递，或由应用程序的某些部分提供。

下一行代码

```
contract->computeCurrentValue(currentDate);
```

使用指针 `contract` 对 `computeCurrentValue` 进行多态调用。多态调用机制将根据 `contract` 指针所指向实例的具体类，确定成员函数的正确实现。下一节将解释该机制在实际中如何工作，以及它如何影响 C++中对象的创建和使用。

### 多态性与虚函数表

通过虚函数使用多态性的第一步是理解它们与普通成员函数的区别。当调用虚函数时，编译器必须确定调用的类型，并将其转换为能够调用正确实现的二进制代码。在 C++中，这是通过所谓的`虚函数表机制`完成的。

虚函数表是一个函数向量，为每个至少使用一个虚函数的类创建。虚函数表存储了为该特定类型声明的虚函数的地址，如图 4-2 所示。

![../images/371837_2_En_4_Chapter/371837_2_En_4_Fig2_HTML.jpg](img/371837_2_En_4_Fig2_HTML.jpg)

图 4-2

类 A、B 和 C 共享的虚函数，存储在其各自的虚函数表中

如图 4-2 所示，类 A 是基类，包含多个虚函数，此处用名称 `f1` 到 `f5` 表示。这些表中的槽位存储了指向该类所用实现的指针。另外两个类——B 和 C——通过公共接口声明为派生类。这使得类 B 和 C 各自继承一个虚函数表，该表至少包含相同的函数指针（派生类如果需要，可以添加更多虚函数）。

每个类可以定义自己的虚函数版本，因此指向该函数的指针会存储在虚函数表的相应位置。编译器在创建每个类所需的数据结构时，会填充虚函数表。在运行时，虚函数表可供此示例中定义的每个类所执行的代码使用。

在运行时，C++编译器生成的代码可以检索函数指针在表中存储的位置。然后，使用给定的参数调用该函数。首先，编译器检索与该类关联的虚函数表的位置。然后，编译器在距离表起始位置预定义的偏移量处找到函数指针。最后，程序使用存储在该位置的函数指针进行间接调用。

如果你利用这些信息来理解 C++代码的工作原理，就能看到 `CDSContract` 及其派生类如何执行对 `computeCurrentValue` 成员函数的调用，如下代码行所示：

```
contract->computeCurrentValue(currentDate);
```

实现执行的第一步是找到存储在 `contract` 指针中的特定对象的虚函数表。然后，搜索与虚函数 `computeCurrentValue` 对应的槽位，该槽位通常位于编译器确定的、距离向量起始位置固定偏移处。最后，以这种方式检索到的函数指针被间接调用，从而实现对正确实现的函数调用。

尽管调用虚函数所需的步骤序列看似复杂，但现代编译器可以使用虚函数表技术生成非常高效的代码。通过代码优化，虚函数调用最终往往仅相当于一次对函数指针的调用。

### 虚函数与虚析构函数

另一个可以用 `virtual` 关键字标注的成员函数是析构函数。你可能还记得，当对象离开作用域时，析构函数会被自动调用（在编译器生成的代码中），其目的是回收对象所使用的资源。

析构函数也可以通过关键字 `delete` 来使用。当使用 `delete` 时，代码会调用析构函数并释放该对象在此之前所占用的内存。因此，在调用 `delete` 之后，该指针将不再有效。

当虚函数是类的一部分时，考虑析构函数的作用非常重要。原因是对象清理是一项特定于类的活动，对于每个包含额外资源（如内存、网络连接或图形上下文）的派生类，都需要重写该清理活动。因此，析构函数通常有不同的实现，这些实现对于执行正确的清理和释放操作是必要的。

基于这些原因，在多态类中处理析构函数的正确方法是在其定义中使用虚机制。这为每个子类提供了一种方式，即使通过基类指针调用，也能调用特定的析构函数。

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

派生类 `LoanOnlyCDSContract` 将具有以下简单定义，它仅打印一条信息性消息：

```
class LoanOnlyCDSContract : public CDSContract {
public:
LoanOnlyCDSContract() { std::cout << " 派生类删除 " << std::endl; }
// 构造函数在此处
void changeLoanSource(const std::string &s);
virtual double computeCurrentValue(const Date &d);
private:
std::string m_loanSource;
};
```

如果在客户端代码中调用，这些定义可能会导致未定义的行为。例如，考虑以下代码片段：

```
void useBasePtr(CDSContract *contract, Date &currentDate)
{
contract->computeCurrentValue(currentDate);
delete contract;
}
```

这段代码接收一个类型为 `CDSContract` 的指针，用它来调用一个虚函数，然后对其使用 `delete` 运算符。当以下列方式调用时

```
void callBasePtr()
{
Date date(1,1,2010);
useBasePtr(new LoanOnlyCDSContract(), date);
}
```

该代码具有未定义的行为，因为编译器无法保证派生类的析构函数会被找到并执行。从编译器的角度来看，当对象被销毁时，非虚析构函数不需要被调用。

要解决这个问题，正确的做法是在基类中将析构函数声明为虚函数。对此定义的一个简单更改即可实现：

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

一旦在基类中声明了虚析构函数，所有派生类也将包含一个虚析构函数，无论是否使用 `virtual` 关键字。这是由包含析构函数地址的虚函数表保证的，如前一节所述。此更改后，`callBasePtr` 函数的结果保证如下：

```
$ ./CDSApp
派生类删除
基类删除
```

### 抽象函数

C++ 中用于实现多态的另一种机制是抽象函数。这种抽象函数与虚函数密切相关，但它们的出现会将包含它们的类标记为抽象类，而抽象类不能直接实例化。

当一个函数应该在派生类中提供，但基类无法提供明确的默认行为时，通常会使用抽象类。这是一种常见情况，即基类仅提供算法的框架，而细节则有意留待指定。其思想是派生类必须提供缺失的功能，从而使派生类对特定应用有用。

抽象函数的语法与虚函数的语法类似。成员函数前面加上之前见过的 `virtual` 关键字。此外，使用语法 `= 0;` 来结束抽象函数的声明。请注意，只需要声明，因为抽象函数不需要实现（尽管如果有的话也可以提供）。

举个例子，考虑 `CDSContract` 类有一个处理信用事件的成员函数。在信用违约互换的世界里，信用事件是指公司宣布破产时发生的事情。处理此事件对于每个实体和 CDS 类型都是不同的；因此，我希望将此成员函数设为抽象虚函数：

# 抽象类与对象组合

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

如果一个基类包含至少一个抽象虚函数，它就变成了一个抽象类，其本身不能被实例化。原因在于该类可以被认为是“不完整的”，因为它的至少一个虚函数没有实现。根据这些定义，以下代码将变得无效：

```cpp
CDSContract *createSimpleContract()
{
    CDSContract *contract = new CDSContract();   /// 错误：CDSContract 现在是抽象类
    contract->setCounterpart("IBM");
    return contract;
}
```

一旦定义了抽象成员函数，直接派生类必须实现该函数，否则它们也会变成抽象类。例如，派生类`LoanOnlyCDSContract`现在必须实现`processCreditEvent`才能被客户端代码使用。即使是一个简单的实现也允许实例化`LoanOnlyCDSContract`。

```cpp
class LoanOnlyCDSContract : public CDSContract {
public:
    LoanOnlyCDSContract() { std::cout << " 派生类删除 " << std::endl; }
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
    return calculateInternalValue();  // 使用内部计算函数
}
```

### 构建类层次结构

面向对象代码的优势之一在于能够围绕类定义的概念框架来组织应用程序。类层次结构允许共享通用逻辑，这些逻辑可以轻松地在其他上下文中复用。合理使用类层次结构可以减少代码重复量，并使应用程序更易于理解和维护。

可以围绕应用程序使用的重要概念来构建类层次结构。例如，在基于衍生品的应用程序中，`CDSContract`类将成为类层次结构的根节点候选。图 4-3 展示了 CDS 合约的一个可能的类层次结构，其中包含以下合约类型的派生类：

![../images/371837_2_En_4_Chapter/371837_2_En_4_Fig3_HTML.jpg](img/371837_2_En_4_Fig3_HTML.jpg)

图 4-3 以基类`CDSContract`为根节点的类层次结构

*   `LoanOnlyCDSContract`：基于对其他机构贷款的 CDS 合约，具有处理这些贷款的特殊逻辑
*   `HedgedCDSContract`：一种 CDS 合约类型，通过使用其他资产类别进行对冲，以降低合约风险
*   `NakedCDSContract`：一种特殊的 CDS 合约，其中合约卖方不拥有合约中约定的标的资产
*   `FixedInterestCDSContract`：一种 CDS 类型，要求合约在指定协议期间内采用固定利率
*   `VariableInterestCDSContract`：一种 CDS 类型，其合约使用可变利率定义，并采用公认的利率基准
*   `TaxAdvantagedCDSContract`：一种特殊的 CDS 合约类型，利用特殊的税收结构

所有这些 CDS 合约衍生品都将受益于基类`CDSContract`的代码共享。因此，诸如 CDS 定价、合约创建和合约维护等通用功能可以集中存储，并尽可能多地供不同类型的 CDS 合约使用。

尽管创建类层次结构是代码维护和共享的有效技术，但在某些情况下，继承可能并非代码组织的最佳策略。能够识别出其他方法更适用的场景至关重要。以下是使用继承的一些潜在缺点：

*   类之间耦合度增加：一旦决定使用继承，类之间就会产生很大的相互依赖性。基类的一个微小改动可能会影响所有派生类。如果基类的功能和职责频繁变化，那么继承可能不是最佳解决方案。
*   编译时的物理依赖：在 C++ 中，继承还会在类之间创建编译时依赖关系。为了生成正确的代码，C++ 编译器需要访问每个基类的定义。这可能会导致编译时间增加，这在大型软件项目中有时是不可取的。
*   信息耦合增加：类层次结构可能还要求开发者学习不同层级上多个类的不同实现。当类设计不佳且其操作信息不明确时，这一点尤其必要。

### 对象组合

使用面向对象技术进行组织和编码的另一种策略是对象组合。组合是继承的一种替代方案，通过它你可以使用对象的行为，而无需直接类/子类关系所带来的依赖。

要使用对象组合，你需要将具有所需行为的对象作为成员变量存储在包含对象中。这是基本策略，在 C++ 中至少可以通过三种方式实现：

*   存储指向对象的指针：在这种情况下，仅将指向对象的指针作为类的一部分存储。此选项允许在类内部创建对象，或从类的使用者处作为参数传入，然后存储在成员变量中。
*   存储对象的引用：此选项允许类接收对现有对象的引用，但不允许在构造函数执行后创建对象。C++ 中的引用不能被重新赋值，这就要求存储的对象在容器对象存在的整个期间内必须有效。
*   将对象直接存储为成员变量：在这种情况下，包含类承担存储所需对象的全部责任。这里，编译器还需要知道作为成员变量存储的对象的精确大小和类型，这降低了此方法的灵活性。

通过对象组合，一个类可以使用另一个类提供的功能，而无需使用继承。

例如，假设`CDSContract`类需要一个快速计算积分的方法。在这种情况下，一个好的方法是使用对象组合策略来访问积分功能，而不是将此功能添加到基类中。例如，你可以通过向`CDSContract`构造函数传递一个指向`MathIntegration`对象的指针，并将该指针存储为成员变量来实现。代码看起来像这样：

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

必要时，可以使用该指针访问存储在`MathIntegration`类中的功能。这种设计的最佳之处在于`CDSContract`和`MathIntegration`类之间的耦合度很低。每个类都可以独立演进，根据需要添加新功能，而无需相互依赖。

## 对象与 C++20

C++ 中的面向对象能力通过标准最新版本（尤其是 C++20）引入的新特性得到了增强。该语言的发展趋势是为编译时接口提供强大支持。这一重点使得编写与对象交互的软件更加安全，同时减少了运行时所需的检查量，从而提升了性能。

其中一个例子是概念的引入。概念特性在完整实现中较为复杂，将在后续解释，但简而言之，它意味着程序员现在可以在编译时向对象请求特性。例如，如果一个函数处理包含日期的对象，我们可以编写要求：传递给某个函数的任何对象都必须包含一个 `is_date` 成员函数。

C++20 的概念特性通过在编译时表达此类要求，避免了部分对象类型的运行时检查。概念还有助于生成清晰的要求，并让编译器产生更好的错误信息。

以下是一个简单示例，展示 C++ 中的对象如何与概念交互：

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

在这段代码中，概念头文件 `<concepts>` 用于为概念提供库支持。然后，我们创建了一个名为 `OptionContract` 的简单类。该类负责持有特定类型的期权合约，并知道如何通过 `sell()` 成员函数卖出合约。随后，引入了一个名为 `sellAllContracts` 的模板函数。该函数的特殊之处在于它包含一个 `requires` 语句，可用于对其操作的类型指定明确要求。在此例中，代码仅要求参数是一个容器，其 `value_type` 与 `OptionContract *` 相同。换句话说，参数必须是 `OptionContract` 对象指针的容器。

有了这个要求，函数代码现在可以安全地调用 `OptionContract` 类的 `sell()` 方法，因为编译器已经知道 `oc` 容器的元素必须是 `OptionContract` 类型。

## 结论

在本章中，我概述了 C++ 中提供的面向对象概念，以及如何在金融开发社区中使用它们来解决期权和衍生品中出现的问题。

本章第一部分总结了 C++ 中实现的面向对象的基本特性，包括封装、继承和多态的主要概念。你了解了 C++ 中通过虚函数实现多态行为所使用的技术。你还看到了虚函数如何存储在虚表中，这些虚表是为每个包含虚函数的类创建的。

本章还提供了一些使用面向对象高效解决金融编程中常见问题的示例，这些示例应用于期权和衍生品。下一章将介绍基于模板的概念，并解释如何使用它们为金融衍生品处理领域的问题创建高性能解决方案。