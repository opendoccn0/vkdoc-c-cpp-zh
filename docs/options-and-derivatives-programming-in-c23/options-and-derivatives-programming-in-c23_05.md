# 5. 期权处理的设计模式

设计模式是一组通用的编程设计元素，可用于简化重复出现问题的解决方案。通过使用面向对象技术，设计模式可以清晰地实现为一组协同解决共同目标的类。这些设计随后可在不同应用程序中重复使用和共享。

在过去几年中，针对编程多个领域中出现的常见问题，已经发展出了相应的设计模式。在设计期权及其他衍生品的算法时，设计模式能够提供优雅且可复用的解决方案（当使用支持库时）。得益于 C++语言天生具备生成高效代码的能力，这些解决方案同样具有高性能。

在本章中，你将学习处理金融期权和衍生品时最常用的设计模式，并附有具体的使用示例。本章涵盖以下主题：

*   **设计模式概述：** 你将了解设计模式如何通过复用常见的编程行为模式，帮助开发复杂应用程序。使用设计模式还能使解决方案更健壮、更易于理解，因为模式提供了一种通用语言，让开发者能够讨论复杂问题。这些设计技术也已通过实现一些最知名设计模式的库得以应用。

*   **工厂方法模式：** 工厂方法是一种设计模式，允许以多态方式创建对象，因此客户端无需知道返回对象的确切类型，只需知道提供所需接口的基类即可。它还有助于隐藏实例化特定类时所需的一系列复杂创建步骤。

*   **单例模式：** 单例模式用于模拟这样一种情况：你知道某个特定类只能合法存在一个实例。这种情况在多个应用中都会出现，在金融领域，我以期权交易的清算所为例进行说明。

*   **观察者模式：** 设计模式的另一个常见应用是处理金融事件，例如交易。观察者设计模式允许你将接收交易事务的类与处理结果的类（即观察者）解耦。通过观察者设计模式，可以简化支持这些常见操作（例如开发交易分类账）所需的逻辑和代码量。

*   **访问者模式：** 我们还将研究访问者模式，该模式允许两个或多个类层次结构协作执行动态方法分派。

## 设计模式简介

设计模式被引入作为一套编程实践，用于简化常见编码问题的实现。当你研究面向对象应用的行为时，会发现一些任务和解决策略频繁出现，并且可以将其捕获为一组可复用的类。

面向对象编程提供了一套有助于计算机软件开发的原则。使用面向对象编程技术，你可以轻松组织代码，并为应用逻辑和常用组件库创建高级抽象。通过这种方式，面向对象技术可用于改进和复用现有组件，同时简化整体开发过程。面向对象编程提倡一种使用在更高抽象层级上运行的逻辑元素来创建软件的方式。

以下是一些在软件开发中通用、尤其适用于处理期权和衍生品算法的最常见设计模式，如图 5-1 所示：

![](img/371837_3_En_5_Fig1_HTML.jpg)

一个框图展示了 8 种设计模式。它们分别是：单例、访问者、适配器、策略、工厂方法、抽象工厂、装饰器和观察者。

图 5-1

面向对象编程中常用的几种设计模式

*   **工厂方法：** 在工厂方法设计模式中，目标是隐藏复杂性并在创建特定类的实例时引入间接性。工厂方法不要求客户端执行初始化步骤，而是提供一个简单的接口，调用该接口即可创建对象并返回引用。

*   **单例：** 单例是一个最多只能有一个活动实例的类。单例设计模式用于控制对这个单一对象的访问，并避免创建该唯一实例的副本。

*   **观察者：** 观察者模式允许对象接收系统中发生的重要事件的通知。该模式还降低了系统中对象之间的耦合度，因为通知事件的生成者无需了解观察者的细节。

*   **访问者：** 访问者模式允许在响应另一个类中的动态调用时调用虚函数。访问者模式提供了一种基于两个对象的组合来分发消息的方式，而不是像 C++虚成员函数那样基于单个对象进行分派。

在接下来的几节中，你将看到这些设计模式如何在 C++中实现，并附有它们在期权和衍生品应用中出现的示例。



## 工厂方法设计模式

工厂设计模式是一种用于间接创建特定类对象的技术。这种模式之所以重要，是因为我们经常需要访问新分配的对象，而无需直接执行创建它们所需的工作。例如，使用工厂方法设计模式，可以避免使用 `new` 关键字来创建对象，也无需提供构造函数所需的参数。你还可以将工厂方法定义为创建属于同一类层次结构的一组对象。

工厂设计模式允许通过目标类的成员函数来创建对象，这样客户端就无需直接创建对象。这出于以下几个原因非常有用：

*   大多数情况下，客户端无需为对象的构造提供参数（不过，可能会使用参数来确定要创建的对象类型）。例如，如果对象需要分配额外的资源，如文件或网络连接，客户端就无需负责获取这些资源。

*   有时，对象依赖于客户端无法访问的内部实现细节，例如私有类。在这种情况下，提供工厂方法是创建新对象实例的唯一途径。

*   创建对象所需的确切事件序列可能会发生变化。在这种情况下，最好提供一个隐藏了这种复杂性的工厂方法。类的使用者无需担心对象创建方式是否更新。

*   更重要的是，工厂方法可用于简化*多态对象的创建*。例如，当使用 `new` 运算符创建对象时，客户端必须知道返回对象的具体类型。在某些应用中，这可能是不希望的，因为所需对象的真实类型可能是派生类集合中的任何一个。使用工厂方法，可以将对象的创建委托出去，这样客户端代码就无需了解具体类型，客户端只需知道基类即可。因此，返回的对象可以是原始类型的任何一个子类型。

静态成员方法可用于实现工厂模式。这种成员函数不依赖于类的实例即可执行。成员函数的语法很简单，即 `ClassName::functionName()`，并根据需要添加参数。

注意

工厂方法设计模式也用作更复杂设计模式的基础。例如，你会注意到单例等其他模式也使用工厂方法来控制特定类的新实例的创建。

在期权和衍生品应用中，工厂方法被广泛使用。当需要加载数据对象时，使用工厂方法是一个理想的选择。所使用的数据源可以从本地文件到 URL 不等，而解析这些数据并非整个算法的重要部分。在这种情况下，抽象化数据源的创建是工厂方法的一个重要应用。

在接下来的示例中，你将看到如何实现一个 `DataSource` 类。这个类的目标是隐藏创建新数据源的过程，因此客户端无法访问该类的真实构造函数。相反，客户端需要使用一个工厂方法，该方法被实现为 `DataSource` 类的静态成员函数。

使用工厂方法时，隐藏构造函数的实际实现通常很有用。这可以通过谨慎使用 `private` 修饰符来实现。目标是仅允许类本身（以及其声明的友元）访问构造函数。这同样适用于标准构造函数和拷贝构造函数。

`DataSource` 类的接口如清单 5-1 所示。构造函数和赋值运算符都被声明为私有。然而，析构函数必须是可访问的，以便可以对分配的对象调用 `delete` 关键字。`readData` 成员函数是该类主要职责的接口，其实现将根据所使用的读取数据源而变化。`createInstance` 成员函数是一个静态函数，用于创建并返回数据类型的新实例，充当工厂方法。

```
//
//  DataSource.hpp
#ifndef DataSource_hpp
#define DataSource_hpp
#include 
class DataSource {
private:
DataSource(const std::string &name);
DataSource(const DataSource &p);
DataSource &operator=(const DataSource &p);
public:
~DataSource();  // 必须为公有，以便客户端可以使用 delete
static DataSource *createInstance();
void readData();
private:
std::string m_dataName;
};
#endif
清单 5-1
DataSource 类的声明
```

`DataSource` 类的实现如清单 5-2 所示。考虑到构造函数是私有的，构造函数和析构函数都是标准的。`DataSource` 实现中值得关注的部分是 `getInstance` 方法，它返回一个新的数据源。此实现只接收一个由该方法创建的参数，但请考虑一般情况：可能需要获取一个复杂或依赖于实现的对象列表，才能为 `DataSource` 类调用 `new` 运算符。

注意

在 `getInstance` 的末尾，成员函数返回一个指向新创建对象的指针。另一种选择是返回一个智能指针，例如 `std::shared_ptr`，这将更容易管理所分配对象的生命周期。

```
//
//  DataSource.cpp
#include "DataSource.hpp"
DataSource::DataSource(const std::string &name)
: m_dataName(name)
{
}
DataSource::DataSource(const DataSource &p)
: m_dataName(p.m_dataName)
{
}
DataSource &DataSource::operator=(const DataSource &p)
{
if (this != &p)
{
m_dataName = p.m_dataName;
}
return *this;
}
DataSource::~DataSource()
{
}
// 创建对象实例。
// 注意：这不是线程安全的。
DataSource *DataSource::createInstance()
{
std::string sourceName;
// 此处使用复杂方法来查找 sourceName 和其他构造参数...
DataSource *ds = new DataSource(sourceName);
return ds;
}
void DataSource::readData()
{
// 在此处读取数据...
}
void useDataSource()
{
// DataSource *source = new DataSource(""); // 这将无法工作！
DataSource *source = DataSource::createInstance();
source->readData();
// 对数据执行其他操作
delete source;
}
清单 5-2
DataSource 类的实现
```



## 单例模式

单例模式是最简单且最常用的设计模式之一。通过这种设计模式，每个类只使用一个单一对象，从而形成一个中心位置，用于管理该类所负责的服务。

与标准类不同，单例是一种只会创建一个实例的类，因此它代表了一个不可复制的单一资源。正因如此，单例模式通过一些将在本节后面讨论的技术，限制了创建特定类新对象的能力。C++ 提供了实现高性能单例模式所需的所有特性。

在编程中，经常遇到应用程序中唯一实体的概念。在期权编程中，一个例子是称为*清算所*的实体。清算所是一种为期权和衍生品交易提供清算服务的机构。清算所确保每笔交易都有抵押品，从而降低交易对手风险，并履行其他职责。例如，如果交易员卖出某种特定工具的期权，清算所将确保该交易员拥有足够的保证金来满足该笔交易的要求。

虽然清算所在交易行业中提供重要服务，但大多数应用程序只需要连接到一个清算所。因此，创建一个单一对象来表示清算所，是这种情况下的一个明显实现技术。表 5-1 展示了一些可以使用单例建模的对象示例。

表 5-1

可作为单例设计模式实现的对象示例

| 对象 | 说明 |
| --- | --- |
| 清算所（金融） | 所有交易使用同一个清算所。 |
| 根窗口（GUI） | 每个 GUI 应用程序只与一个根窗口通信。 |
| 操作系统 | 表示操作系统服务的对象在应用程序中是唯一的。 |
| 公司 CEO | 表示 CEO 的对象只有一个实例。 |
| 内存分配器（系统服务） | 每个应用程序使用一个内存分配器，该分配器可由单例表示。 |

要在 C++ 中实现单例，第一步是确保应用程序中该类的对象只有一个。为此，必须禁止创建该特定类的新对象。你可以利用 C++ 提供的功能，通过 `private` 关键字使类的成员对用户不可访问。这样，用户就无法使用 `new` 关键字生成该特定类的新对象。

另一方面，有必要创建某种机制，让客户端能够访问单例类的实例。这通常通过一个静态成员函数来实现，该函数返回现有的唯一对象，或者在必要时创建一个新对象后再返回。通过使用这样的访问成员函数，客户端可以访问单例对象的公共接口。同时，它们不被允许创建或管理该对象的生命周期。

### 使用单例设计模式

当你希望确保一个类只创建一个实例，并且该实例是全局可访问时，可以使用单例设计模式。在某些情况下，使用单例模式可能是合适的。

如果你有一个有限的资源需要在应用程序的不同部分之间共享，例如数据库连接、线程池或配置设置，可以使用单例模式来管理访问，并确保所有组件使用同一个实例。

另一种情况是，当你需要一个单一的控制点来协调系统中的操作时，单例模式会很有帮助。例如，一个日志服务需要从应用程序的不同部分访问，以便以集中方式记录事件。

在需要缓存对象以提高性能的场景中，可以使用单例来提供全局缓存管理器。单例可以控制缓存对象的创建、存储和检索。

此外，如果你想确保在应用程序的整个生命周期中只创建一个类的实例，单例模式可以强制执行此限制。这在多个实例可能导致问题或冲突的情况下非常有用。

然而，同样重要的是要考虑单例模式的缺点和局限性。它可能会引入全局状态，使代码更难测试和维护。它还可能导致紧密耦合，并阻碍未来的灵活性。因此，在实现单例模式之前，务必仔细评估它是否是你特定用例的最合适解决方案。


### C++ 中的清算所实现

清算所，也称为清算公司或清算机构，是一种在金融市场中充当买卖双方中介的金融机构或实体。其主要作用是促进交易的结算，并确保市场的平稳运行。

当买卖双方之间执行一笔交易时，清算所会从各方接收交易数据。它会核实交易的细节，例如数量、价格和条款，以确保准确性并消除差异。

清算所成为所有交易的中央对手方，对每个卖方充当买方，对每个买方充当卖方。这一过程有助于降低交易对手风险，因为清算所负责确保每笔交易的完成。

清算所会为市场参与者制定并强制执行保证金要求。保证金是交易者必须维持的存款或抵押品，用以弥补潜在损失。通过设定保证金要求，清算所有助于管理风险，并确保市场参与者拥有足够的资金或抵押品来履行其义务。

清算所在管理与交易相关的风险方面发挥着关键作用。它们采用风险管理系统和机制来监控和控制潜在的违约、市场波动以及其他可能扰乱结算过程的风险。

清算所通过确保证券和资金在买卖双方之间及时、准确地转移来促进交易的结算。它为市场参与者维护账户，并促进证券从卖方交付给买方以及相应的资金转移。

最后，清算所采用风险控制措施，例如抵押品要求、违约基金和损失分摊安排，以防止潜在损失。这些措施旨在确保清算所及整个金融体系的财务完整性和稳定性。

清单 5-1 和 5-2 展示了一个使用单例模式在 C++ 中实现清算所类的可能方案。该类包含两部分：第一部分处理单例对象的管理。这是通过定义私有构造函数和析构函数，以及提供一个返回单例实例引用的静态成员函数 `getClearingHouse` 来实现的。

实现的第二部分处理清算所的职责，这里由成员函数 `clearTrade` 表示。该函数接收一个 `Trade` 对象作为参数，该对象在此处未定义，但包含与交易相关的所有数据。

清单 5-3 展示了遵循单例设计模式的接口。清单 5-4 包含了在类接口中声明的成员函数的实现，以及静态成员变量 `s_clearingHouse`。

```
//
//  DesignPatterns.hpp
//  CppOptions
#ifndef DesignPatterns_hpp
#define DesignPatterns_hpp
class Trade {
//  ....
};
class ClearingHouse {
private:                   //
这些都是私有的，因为这是一个单例
ClearingHouse();
// 拷贝构造函数未实现
ClearingHouse(const ClearingHouse &p);
~ClearingHouse();
// 赋值运算符未实现
ClearingHouse &operator=(const ClearingHouse &p);
public:
static ClearingHouse &getClearingHouse();
void clearTrade(const Trade &);
private:
static ClearingHouse *s_clearingHouse;
};
#endif /* DesignPatterns_hpp */
清单 5-3
ClearingHouse 类的头文件，实现了单例设计模式
```

实现文件包含成员函数 `ClearingHouse::getClearingHouse`。该函数首先检查静态变量 `s_clearingHouse`，以确定它是否已被分配。如果对象不存在，则静态函数可以创建一个新对象，将其存储以供后续使用，并返回一个引用。在实际场景中，需要确保此操作在单线程中完成，以避免竞态条件。例如，可以使用互斥锁来实现这一点。

函数 `useClearingHouse` 是一个示例，展示了如何使用 `ClearingHouse` 类。第一步是让一个变量持有对单例对象的引用。然后，通过调用静态函数 `getClearingHouse`，您可以访问该单例。在此示例中，单例用于通过成员函数 `clearTrade` 处理另一笔交易。

```
//
//  DesignPatterns.cpp
#include "DesignPatterns.hpp"
ClearingHouse *ClearingHouse::s_clearingHouse = nullptr;
ClearingHouse::ClearingHouse()   //
私有构造函数，客户端无法使用
{
}
ClearingHouse::~ClearingHouse()  //
这是私有的，客户端无法使用
{
}
ClearingHouse &ClearingHouse::getClearingHouse()
{
if (!s_clearingHouse)
{
s_clearingHouse = new ClearingHouse();
}
return *s_clearingHouse;
}
void ClearingHouse::clearTrade(const Trade &t)
{
// 在此处处理交易
}
void useClearingHouse()
{
Trade trade;
ClearingHouse &ch = ClearingHouse::getClearingHouse();
ch.clearTrade(trade);
}
清单 5-4
ClearingHouse 类的实现文件，使用了单例设计模式
```



## 观察者设计模式

在复杂系统中，一种常见的情况是触发后续动作的事件发生。例如，金融系统中发生的一个事件是期权交易的完成。当一笔新交易完成时，需要执行多个操作来更新系统状态，并在账本中反映新的持仓情况。

观察者设计模式是一种管理事件更新的非常强大的策略。它基于一种技术，使客户端能够监听事件、对特定对象执行更新并做出相应反应。

观察者设计模式包含两个部分（见图 5-2）。首先，有一个**观察者**，它实现了一个能够接收通知的抽象接口。该抽象接口由一个名为 `notify` 的成员函数组成。当新事件发生时，设计模式的第二部分——**主题**（`Subject`）会调用这个成员函数（两者之间的箭头表示观察者持有对 `Subject` 的引用）。

![](img/371837_3_En_5_Fig2_HTML.jpg)

一个块流程图展示了观察者设计模式，该模式调用 notify 函数，并映射到主题和具体观察者。主题包含添加观察者、移除观察者和触发通知函数。具体观察者包含一个 notify 函数。

图 5-2

观察者设计模式的简化方案

`Subject` 类至少有三个成员函数来实现观察者设计模式的功能。第一个函数是 `addObserver`，它接受一个观察者对象的引用作为参数。`addObserver` 函数将该引用维护在一个内部列表中，该列表包含所有对接收通知感兴趣的对象。

`Subject` 接口中的第二个成员函数是 `removeObserver`，它简单地从通知列表中移除给定的观察者。最后，还有一个名为 `triggerNotifications` 的成员函数，用于向所有在 `Subject` 类中注册的对象发送通知。

观察者设计模式可以很容易地使用抽象类在 C++ 中实现。你可以在清单 5-5 和 5-6 中看到一个示例实现。首先考虑的是 `Observer` 类。该类旨在为观察者提供一个简单的接口。其唯一重要的成员函数是 `notify`，这是一个抽象函数，当新事件发生时由主题调用。因此，任何从观察者派生的类都需要以用户定义的方式处理通知。

接口如下：

```
class Observer {
public:
// 构造函数和析构函数定义
virtual void notify() = 0;
};
```

注意

考虑一下 `Observer` 类是如何独立于交易账本系统的任何实现细节的。这个定义可以作为设计模式库的一部分被重用。类似的技术也可以用来简化其他设计模式的创建。

接下来，需要定义一个实现抽象观察者接口的类。在本例中，目标是实现一个交易观察者，可以按如下方式指定：

```
class TradeObserver : public Observer {
public:
TradeObserver(TradingLedger *t);
TradeObserver(const TradeObserver &p);
~TradeObserver();
TradeObserver &operator=(const TradeObserver &p);
void notify();
void processNewTrade();
private:
Trade m_trade;
TradingLedger *m_ledger;
};
```

该类的构造函数接收一个指向 `TradingLedger` 对象的指针作为参数，该对象将在后面定义。该类提供了通知的实现以及一个处理新交易的成员函数。这两个成员函数的实现如下：

```
void TradeObserver::notify()
{
this->processNewTrade();
}
void TradeObserver::processNewTrade()
{
m_trade = m_ledger->getLastTrade();
// 在此处进行交易处理
}
```

这里，通知的实现只是调用了 `processNewTrade` 函数，该函数存储了由账本对象返回的交易。

最后，你还可以看到 `TradingLedger` 类的定义。该类包含三个符合主题接口的成员函数（`addObserver`、`removeObserver` 和 `triggerNotifications`）。该类还包含两个简单的成员函数用于添加和返回交易，如下面的定义所示：

```
class TradingLedger {
public:
TradingLedger();
TradingLedger(const TradingLedger &p);
~TradingLedger();
TradingLedger &operator=(const TradingLedger &p);
void addObserver(std::shared_ptr observer);
void removeObserver(std::shared_ptr observer);
void triggerNotifications();
void addTrade(const Trade &t);
const Trade &getLastTrade();
private:
std::set> m_observers;
Trade m_trade;
};
```

`addObserver` 和 `removeObserver` 函数对观察者对象使用 `std::shared_ptr` 模板。其目标是通过将内存`释放`委托给标准库中的共享指针来避免不必要的内存问题。这两个函数作为内部 `m_observers` 容器的接口。

`triggerNotifications` 函数可以按如下方式实现：

```
void TradingLedger::triggerNotifications()
{
for (auto i : m_observers)
{
i->notify();
}
}
```

它简单地遍历存储在 `m_observers` 集合中的所有元素，并向这些已注册的对象发送通知。每个实现了观察者接口的对象现在都可以根据需要对该事件做出响应。



### 完整代码

前面描述的完整示例可见于代码清单 5-5 和 5-6。第一个文件仅包含系统中使用的主要类的接口。代码清单 5-6 展示了这些类的实现，以及一个创建分类账和两个观察者对象的示例 `main` 函数。

```
//
//  Observer.cpp
#include "Observer.hpp"
using std::shared_ptr;
typedef shared_ptr PObserver;
typedef shared_ptr PTradeObserver;
Observer::Observer()
{
}
Observer::Observer(const Observer &p)
{
}
Observer::~Observer()
{
}
void Observer::notify()
{
}
TradeObserver::TradeObserver(TradingLedger *t)
: m_ledger(t)
{
}
TradeObserver::TradeObserver(const TradeObserver &p)
: m_trade(p.m_trade),
m_ledger(p.m_ledger)
{
}
TradeObserver::~TradeObserver()
{
}
TradeObserver &TradeObserver::operator=(const TradeObserver &p)
{
if (this != &p)
{
m_trade = p.m_trade;
m_ledger = p.m_ledger;
}
return *this;
}
void TradeObserver::notify()
{
this->processNewTrade();
}
void TradeObserver::processNewTrade()
{
m_trade = m_ledger->getLastTrade();
// 在此处进行交易处理
}
// -- TradingLedger 实现
TradingLedger::TradingLedger()
{
}
TradingLedger::TradingLedger(const TradingLedger &p)
: m_observers(p.m_observers),
m_trade(p.m_trade)
{
}
TradingLedger::~TradingLedger()
{
}
TradingLedger &TradingLedger::operator=(const TradingLedger &p)
{
if (this != &p)
{
m_observers = p.m_observers;
m_trade = p.m_trade;
}
return *this;
}
void TradingLedger::addObserver(PObserver observer)
{
m_observers.insert(observer);
}
void TradingLedger::removeObserver(PObserver observer)
{
if (m_observers.find(observer) != m_observers.end())
{
m_observers.erase(observer);
}
}
void TradingLedger::triggerNotifications()
{
for (auto i : m_observers)
{
i->notify();
}
}
void TradingLedger::addTrade(const Trade &t)
{
m_trade = t;
this->triggerNotifications();
}
const Trade &TradingLedger::getLastTrade()
{
return m_trade;
}
//
//  TradingLedger 和 TradeObserver 类的简单测试桩
int main()
{
TradingLedger tl;
PTradeObserver observer1 = PTradeObserver(new TradeObserver(&tl));
PTradeObserver observer2 = PTradeObserver(new TradeObserver(&tl));
tl.addObserver(observer1);
tl.addObserver(observer2);
// 在此处执行交易系统
Trade aTrade;
tl.addTrade(aTrade);
// 此时观察者应收到通知
return 0;
}
代码清单 5-6
包含观察者设计模式 C++ 定义的实现文件
```

```
//
//  Observer.hpp
#ifndef Observer_hpp
#define Observer_hpp
#include 
#include 
class Observer {
public:
Observer();
Observer(const Observer &p);
~Observer();
Observer &operator=(const Observer &p); // 未实现
virtual void notify() = 0;
};
class Trade {
//
// .... 此处未展示实现
};
class TradingLedger;
class TradeObserver : public Observer {
public:
TradeObserver(TradingLedger *t);
TradeObserver(const TradeObserver &p);
~TradeObserver();
TradeObserver &operator=(const TradeObserver &p);
void notify();
void processNewTrade();
private:
Trade m_trade;
TradingLedger *m_ledger;
};
class TradingLedger {
public:
TradingLedger();
TradingLedger(const TradingLedger &p);
~TradingLedger();
TradingLedger &operator=(const TradingLedger &p);
void addObserver(std::shared_ptr observer);
void removeObserver(std::shared_ptr observer);
void triggerNotifications();
void addTrade(const Trade &t);
const Trade &getLastTrade();
private:
std::set> m_observers;
Trade m_trade;
};
#endif /* Observer_hpp */
代码清单 5-5
包含观察者设计模式接口的头文件
```

## 访问者模式

另一个在多个实际应用中被证明有用的模式是访问者模式。该模式的目标是允许在两个独立的类型层级结构中实现对象的动态分派。这种设计模式在金融领域常见的许多问题中都有应用。

访问者模式解决的问题是同时对两个或多个多态对象应用动态规则。之所以需要这样做，是因为 C++ 与其他一些面向对象语言一样，使用单分派来处理多态调用。

当你有一个由多种类型对象组成的复杂对象结构，并且希望对这些对象执行操作而不修改它们各自的类时，通常会使用访问者设计模式。在某些情况下，使用访问者模式可能是最合适的选择。

如果你有一组表示结构或层级的类，并且希望在不修改其代码的情况下向这些类添加新的操作或行为，那么访问者模式会很有用。无需逐个修改每个类，你可以创建一个定义新操作的访问者类，每个类都可以接受该访问者来执行这些操作。

此外，当你有一个包含许多不同类型对象的复杂对象结构，并且希望定义对这些对象进行操作的算法时，访问者模式有助于将算法实现与对象结构分离。你可以为每个算法定义一个访问者类，对象接受该访问者来执行特定于算法的操作。

当你需要根据被访问对象的类型和访问者的类型来执行操作时，访问者模式尤其有用。这使你能够实现双重分派或多重分派，其中操作的具体实现会在运行时根据对象和访问者的类型来确定。

最后，访问者模式支持开闭原则，该原则指出类应对扩展开放，对修改关闭。通过访问者模式，你可以向对象结构添加新的访问者和操作，而无需修改现有类，从而提高了可扩展性并降低了引入错误的风险。

例如，考虑一个表示衍生品合约的类。该类可以有多个多态（虚）方法，包括一个用于显示盈亏图表的方法。

```
#include 
class ChartDisplay;
class SimpleDerivativeContract {
public:
virtual void chartProfitLoss(ChartDisplay *c);
};
class ChartDisplay {
public:
virtual void displayContracts(
std::list &contracts);
virtual void addToChart(SimpleDerivativeContract *c);
};
```

`SimpleDerivativeContract` 类有一个虚方法，能够显示头寸的盈亏图表。但要做到这一点，衍生品对象需要与另一个名为 `ChartDisplay` 的类进行协调。`ChartDisplay` 和 `SimpleDerivativeContract` 都有相互交互的多态方法，但在 C++ 中，虚分派仅在单个方法中完成。例如，`ChartDisplay` 可能有专门的子类，如 `PDFChart` 和 `HTMLChart`。

为了实现这一点，访问者设计模式通过使用相互调用的虚方法，实现了两个类的动态交互。简而言之，其中一个对象负责实现访问策略，通过该策略调用第二个对象上的虚方法。以下是我们示例类的实现：

```
void ChartDisplay::displayContracts(
std::list &contracts) {
for (auto c : contracts) {
c->chartProfitLoss(this);
}
}
void SimpleDerivativeContract::chartProfitLoss(ChartDisplay *disp) {
// ...
// 使用 ChartDisplay 的虚方法：
disp->addToChart(this);
}
```



第一种方法 `displayContracts` 负责显示存储在作为参数传入的容器中的每个合约对象。为此，它会调用虚方法 `chartProfitLoss`，并将 `ChartDisplay` 作为参数传入。另一方面，`chartProfitLoss` 方法也会调用 `ChartDisplay` 中的一个虚方法：`addToChart`。这两个方法之间的这种关系使得双重虚分派得以工作，从而允许两个独立的层次结构以动态方式协同工作：

```
class PDFDisplay : public ChartDisplay {
public:
virtual void addToChart(SimpleDerivativeContract *c) {
// 在此处将合约添加到 PDF 图表中
}
};
class HTMLDisplay : public ChartDisplay {
public:
virtual void addToChart(SimpleDerivativeContract *c) {
// 在此处将合约添加到 HTML 图表中
}
};
```

## 结论

设计模式通常用于开发可重用的代码，尤其是在采用面向对象技术时。C++ 为创建遵循设计模式的类提供了强大的支持，例如前面章节中讨论的那些模式。

在本章中，你看到了三种常见设计模式在 C++ 中的示例和实现。首先，我概述了设计模式，列举了一些在期权和衍生品算法实现中最常用的模式。然后，你学习了工厂方法设计模式，这是面向对象编程中最简单且最广泛使用的模式之一。

当需要强制某个特定类只存在一个实例时，会使用单例模式。你看到了一个清算所实现的示例，其中该单一实例必须可供应用程序中的所有客户端访问。

观察者模式是第三个如何在 C++ 中实现此类设计的示例。你看到了如何使用这种模式来解决交易处理问题。使用这种设计模式，可以将接收事件的类与监听事件并执行进一步处理的特定类解耦。

虽然面向对象设计模式为金融编程中常见的问题提供了几种优雅的解决方案，但在某些情况下，非面向对象的策略可能是更好的解决方案。在这些情况下，C++ 提倡使用*模板*，这是一种实现技术，允许编译器基于参数化类型生成代码。在下一章中，你将看到几个示例，说明如何使用基于模板的算法来提高期权和衍生品交易算法的性能和灵活性。

