# 9. 设计模式与惯用法

优秀的工匠能够借鉴丰富的经验和知识。一旦他们为某个问题找到了一个好的解决方案，就会将这个方案纳入自己的知识库，以便将来应用于类似的问题。理想情况下，他们会将自己的解决方案转化为一种被称为`规范形式`的东西，并将其记录下来，既为自己，也为他人。

## 规范形式

在此上下文中，术语`规范形式`描述了一种事物的表示形式，它被简化为最简单、最重要的形式，同时不丧失通用性。对于设计模式而言，模式的规范形式描述了其最基本的元素：名称、上下文、问题、影响因素、解决方案、示例、缺点等。

这对于软件开发人员来说也是如此。经验丰富的开发者可以借鉴大量针对软件中反复出现的设计问题的示例解决方案。他们与他人分享自己的知识，并使其可复用于类似问题。其背后的原则是**不要重新发明轮子！**

1995 年，一本备受关注且著名的书籍出版了。有些人甚至说它是软件史上最重要的书籍之一。这本书的书名是 `Design Patterns: Elements of Reusable Object-Oriented Software` [Gamma95]。其四位作者，Erich Gamma、Richard Helm、Ralph Johnson 和 John Vlissides，也被称为`四人组`（GoF），将设计模式的概念引入软件开发，并呈现了一个包含 23 种面向对象设计模式的目录。

有些人认为 Gamma 等人发明了他们书中描述的所有设计模式。但事实并非如此。设计模式不是由某人发明的，它们通常是被发现的。作者们研究了在某些质量特性（尤其是灵活性、可维护性和可扩展性）方面做得好的软件系统。他们在代码库中找到了这些积极特性的原因，并以规范形式进行了描述。

在`四人组`的书出版后，人们认为许多其他作者会加入这股潮流，并在随后的几年里涌现出大量关于模式的书。但这并没有发生。事实上，在接下来的几年里，确实有几本关于模式主题的其他重要书籍，例如 `Pattern-Oriented Software Architecture`（也以其缩写“POSA” [Busch96] 闻名）或 `Patterns of Enterprise Application Architecture` [Fowler02]，两者都是关于架构模式的，但预期的大量书籍并未出现。不过，时不时地会出现一些新模式，尤其是在软件开发新趋势的背景下。例如，近年来，针对高度分布式、高可用性和超大规模软件系统（通常基于所谓的`微服务架构`）的环境，一些特殊模式已经为人所知。其中一个例子是断路器 [Nygard18]，这是一种容错模式，可以处理对其它系统或进程的远程请求可能失败或耗时过长的问题。

## 设计原则 vs 设计模式

在前面的章节中，我们讨论了很多设计原则。但是这些原则与设计模式有什么关系呢？哪个更重要？

好吧，让我们假设一下，也许有一天面向对象会变得完全不受欢迎，而函数式编程（参见第 7 章）将成为主导的编程范式。像 KISS、DRY、YAGNI、单一职责原则、开闭原则、信息隐藏等原则会因此失效并变得毫无价值吗？明确的答案是**不会！**

原则是作为决策基础的“真理”或“法则”。因此，原则在大多数情况下独立于特定的编程范式或技术。例如，KISS 原则（参见第 3 章）是一个非常通用的原则。无论你是用面向对象风格还是函数式风格编程，或者使用不同的语言如 C++、C#、Java 或 Erlang：努力把事情做得尽可能简单总是一种值得拥有的态度！

相比之下，设计模式是针对特定上下文中具体设计问题的解决方案。尤其是`四人组`那本著名的 `Design Pattern` 书中描述的那些模式，与面向对象密切相关。因此，原则更持久、更重要。如果你已经内化了所有有价值的原则，你可以自己为某个编程问题找到设计模式。

> *“决策和模式给人们提供解决方案；原则帮助他们设计自己的方案。”*
> 
> ——Eoin Woods 在 2009 年 IEEE/IFIP 软件架构联合工作会议（WICSA2009）的主题演讲

## 一些模式及其使用时机

如前所述，除了`四人组`书中描述的 23 种设计模式之外，当然还有更多的模式。即使在今天，新模式也会不时出现。特别是在高度分布式和并发系统的背景下，近年来出现了关于弹性、一致性保证和容错的特定模式。一些模式在许多代码库中很常见，而另一些则或多或少比较罕见或特殊。

以下部分讨论了一些我认为最重要的设计模式。

顺便提一下，我们在前面的章节中使用了一些设计模式，有些甚至使用得相当频繁，但我没有提及。稍微提示一下：在`四人组`的书 [Gamma95] 中，你可以找到一个叫做……`迭代器`的设计模式！

在我们继续讨论各个设计模式之前，这里必须提出一个警告。

**警告**

不要过度使用设计模式！毫无疑问，设计模式很酷，有时甚至令人着迷。但过度使用它们，尤其是在没有充分理由的情况下，可能会带来灾难性的后果。你的软件设计将遭受无用的过度工程之苦。永远记住 KISS 和 YAGNI（参见第 3 章）。

让我们来看几个模式。

### 依赖注入（DI）

> *“依赖注入是敏捷架构的关键要素。”*
> 
> ——沃德·坎宁安，引自 2004 年太平洋西北软件质量大会（PNSQC）“敏捷与传统开发”专题讨论

我以一本著名书籍中未提及的设计模式作为具体设计模式章节的开篇，这当然有其重要原因。我坚信`依赖注入`是迄今为止最能帮助软件开发者显著改善软件设计的模式。完全有理由认为这一模式具有颠覆性意义。

在深入探讨依赖注入之前，我想先批判另一种对良好软件设计有害的模式：单例模式！

#### 单例反模式

我确信你已经了解名为`单例`的设计模式。乍看之下，这是一种简单且广泛使用的模式，不仅在 C++领域如此（我们很快会发现其所谓的简单性可能具有欺骗性）。有些代码库甚至充斥着单例。例如，该模式常被用于所谓的`日志记录器`（用于日志记录的对象）、数据库连接、集中式用户管理，或表示物理世界中的事物（如 USB 或打印机接口等硬件）。此外，工厂类和所谓的工具类（即各种辅助函数的大杂烩）也常被实现为单例。后者是一种代码坏味道，因为它们表明内聚性较弱（参见第 3 章）。

`设计模式`的作者们经常被记者问及何时修订并出版新版本。他们通常的回答是认为没有必要，因为书中的内容在很大程度上仍然有效。然而，在接受在线期刊`InformIT`采访时，他们给出了更详细的回答。以下是整个采访中的一小段摘录，揭示了 Gamma 对单例的有趣看法（Larry O'Brien 是采访者，Erich Gamma 作答）：

> *[...]*

> ***Larry：*** *你会如何重构《设计模式》？*

> ***Erich：*** *我们在 2005 年做过这个练习。以下是当时的一些笔记。我们发现面向对象设计原则和大多数模式自那时起并未改变。（……）*

> *在讨论哪些模式应该被剔除时，我们发现仍然喜爱所有模式。（其实不然——我赞成剔除单例模式。它的使用几乎总是一种设计坏味道。）*
> 
> ——《设计模式 15 年后：与 Erich Gamma、Richard Helm 和 Ralph Johnson 的访谈》，2009 年 [InformIT09]

那么，为什么 Erich Gamma 说单例模式几乎总是一种设计坏味道？它有什么问题？

要回答这个问题，我们先来看看通过单例模式实现了哪些目标。该模式能满足哪些需求？以下是 GoF 书中对单例模式的使命陈述：

> *“确保一个类只有一个实例，并提供一个全局访问点。”*
> 
> ——Erich Gamma 等人，《设计模式》[Gamma95]

这句话包含两个引人注目的方面。一方面，该模式的使命是控制和管理其唯一实例的整个生命周期。根据*关注点分离*原则，对象生命周期的管理应独立于其应用或领域特定业务逻辑。而在单例中，这两个关注点被混杂在一起。

另一方面，它提供了对其唯一实例的全局访问，使得应用程序中的其他所有对象都能使用它。在面向对象语境中谈论“全局访问点”显得可疑，应当引起警惕。

我们先来看 C++中单例的一种通用实现方式，即所谓的`Meyers 单例`，以《Effective C++》[Meyers05]的作者 Scott Meyers 命名。参见清单 9-1。

```
#pragma once
class Singleton final {
public:
static Singleton& getInstance() {
static Singleton theInstance { };
return theInstance;
}
int doSomething() {
return 42;
}
// ...更多成员函数在此执行或多或少有用的操作...
private:
Singleton() = default;
Singleton(const Singleton&) = delete;
Singleton(Singleton&&) noexcept = delete;
Singleton& operator=(const Singleton&) = delete;
Singleton& operator=(Singleton&&) noexcept = delete;
// ...
};
清单 9-1
现代 C++中 Meyers 单例的实现
```

这种单例实现方式的主要优势之一是，自 C++11 起，在 `getInstance()` 内部使用静态变量构造唯一实例的过程默认是线程安全的。但请注意，这并不意味着单例的所有其他成员函数也自动是线程安全的！后者必须由开发者来确保。

在源代码中，使用这种全局单例实例的典型方式如代码清单 9-2 所示。

```
001  #include "AnySingletonUser.h"
002  #include "Singleton.h"
003  #include

...  // ...

025  void AnySingletonUser::aMemberFunction() {
...    // ...
040    std::string result = Singleton::getInstance().doThis();
...    // ...
050  }

...  // ...

090  void AnySingletonUser::anotherMemberFunction() {
...    //...
098    int result = Singleton::getInstance().doThat();
...    //...
104    double value = Singleton::getInstance().doSomethingMore();
...    //...
110  }
111  // ...
代码清单 9-2
使用单例的任意类实现片段
```

我认为现在应该清楚单例的主要问题之一是什么了。由于其全局可见性和可访问性，它们被随意地用在其他类的实现中。这意味着在软件设计中，所有对单例的依赖都隐藏在代码内部。你无法通过检查类的接口（即其属性和方法）来看到这些依赖。

而代码清单 9-2 中示例的 `AnySingletonUser` 类，只是大型代码库中可能存在的数百个类中的一个代表，其中许多类也在不同位置使用了 `Singleton`。换句话说，**面向对象中的单例就像过程式编程中的全局变量。** 你可以在任何地方使用这个全局对象，但无法在使用它的类的接口中看到这种使用，只能在其实现中看到。

这对项目中的依赖关系状况产生了显著的负面影响，如图 9-1 所示。

![../images/429836_2_En_9_Chapter/429836_2_En_9_Fig1_HTML.jpg](img/429836_2_En_9_Fig1_HTML.jpg)

图 9-1

人见人爱：单例！

**注意**

也许你会好奇，为什么在图 9-1 中，`EverybodysDarling` 这个 `Singleton` 类内部有一个私有成员变量 `instance`，而在 Meyers 推荐的实现中却找不到这种形式。嗯，UML 是与编程语言无关的，也就是说，作为一种多用途建模语言，它并不了解 C++、Java 或其他面向对象语言。实际上，在 Meyers 的单例中，确实有一个变量持有唯一的实例，但在 UML 中没有针对静态存储期变量的图形表示法，因为这是 C++ 特有的特性。因此，我选择将这个变量表示为一个私有静态成员。这使得该表示法与 GoF 书中描述的（现已不推荐的）单例实现兼容 [Gamma95]。

我认为很容易想象，所有这些依赖关系在可重用性、可维护性和可测试性方面都会带来重大缺陷。单例的所有客户端类都与它紧密耦合（还记得第 3 章讨论的松耦合这一良好特性吧）。

结果就是，我们完全丧失了利用多态性来提供替代实现的可能性。想想单元测试吧。如果被测类实现内部使用了某个东西，而它又无法轻易被测试替身替换，那么真正的单元测试又怎么可能成功实现呢？请参见第 2 章关于测试替身的章节。

并且请记住第 2 章讨论的良好单元测试的所有规则，尤其是单元测试的独立性。像单例这样的全局对象有时会持有可变状态。如果代码库中许多或几乎所有类都依赖于一个生命周期随程序终止而结束、并且可能持有它们之间共享状态的单一对象，那么如何保证测试的独立性呢？

单例的另一个缺点是，如果由于新的或变化的需求而必须修改它，这种修改可能会在所有依赖类中引发一连串的修改。图 9-1 中所有指向单例的依赖关系都是潜在的变更传播路径。

最后，在分布式系统中（顺便说一句，这在当今的软件架构中是常态），要确保一个类只存在一个实例也非常困难。想象一下微服务模式，一个复杂的软件系统由许多小型、独立且分布式的进程组成。在这样的环境中，单例不仅难以防止多次实例化，而且由于它们助长的紧密耦合，也会带来问题。

那么，也许你现在会问：“好吧，我明白了，单例基本上是不好的，但有什么替代方案呢？” 答案可能出奇地简单（当然需要进一步解释）：**只需创建一个实例，然后将其注入到所有需要它的地方！**

# 依赖注入：救星登场

在上述对 Erich Gamma 等人的采访中，作者们还就那些设计模式发表了一番声明，表示希望将其纳入他们著作的新修订版中。他们仅提名了少数几个可能入选其传奇之作的模式，而依赖注入便是其中之一。

基本上，依赖注入（DI）是一种技术，其中依赖客户端对象所需的独立服务对象由外部提供。客户端对象无需自行管理其所需的服务对象，也无需主动请求这些服务对象，例如从工厂（参见本章后面的工厂模式）或服务定位器中获取。

DI 背后的意图可以表述如下：

> “将组件与其所需的服务解耦，使得组件无需知道这些服务的名称，也无需知道如何获取它们。”

让我们看一个具体的例子，即前面提到的日志记录器（Logger），例如一个服务类，它提供了写入日志条目的功能。这类日志记录器通常被实现为单例。因此，日志记录器的每个客户端都依赖于这个全局单例对象，如图 9-2 所示。

![../images/429836_2_En_9_Chapter/429836_2_En_9_Fig2_HTML.jpg](img/429836_2_En_9_Fig2_HTML.jpg)
图 9-2：网上商城的三个领域特定类依赖于日志记录器单例

清单 9-3 展示了日志记录器单例类在源代码中可能的样子（仅显示相关部分）。

```
#include <iostream>
class Logger final {
public:
    static Logger& getInstance() {
        static Logger theLogger { };
        return theLogger;
    }
    void writeInfoEntry(std::string_view entry) {
        // ...
    }
    void writeWarnEntry(std::string_view entry) {
        // ...
    }
    void writeErrorEntry(std::string_view entry) {
        // ...
    }
};
```
清单 9-3：实现为单例的日志记录器

`std::string_view` [自 C++17 起]

自 C++17 起，C++语言标准中新增了一个类：`std::string_view`（定义在`<string_view>`头文件中）。该类的对象是字符串的高性能代理（顺便提一下，代理也是一种设计模式），构造代价低廉（不会为原始字符串数据分配内存），因此复制成本也很低。

另一个不错的特性是，`std::string_view`还可以作为 C 风格字符串（`char*`）、字符数组，甚至不同框架（如`CString`（MFC）或`QString`（Qt））专有字符串实现的适配器：

```
CString aString("I'm a string object of the MFC type CString");
std::string_view viewOnCString { (LPCTSTR)aString };
```

因此，它是表示字符串的理想类，这些字符串的数据已由其他对象拥有，并且只需要只读访问，例如在函数执行期间。例如，在现代 C++程序中，应使用`std::string_view`替代广泛使用的对`std::string`的常量引用，作为只读字符串函数参数。

现在，我们仅出于演示目的，从众多在其实现中使用日志记录器单例来写入日志条目的类中挑选一个，即`CustomerRepository`类，如清单 9-4 所示。

```
#include "Customer.h"
#include "Identifier.h"
#include "Logger.h"
class CustomerRepository {
public:
    //...
    Customer findCustomerById(const Identifier& customerId) {
        Logger::getInstance().writeInfoEntry("Starting to search for a customer specified by a given unique identifier...");
        // ...
    }
    // ...
};
```
清单 9-4：`CustomerRepository`类摘录

为了摆脱单例，并在单元测试期间用测试替身替换`Logger`对象，我们必须首先应用*依赖倒置原则*（DIP；参见第 6 章）。这意味着我们需要引入一个抽象（接口），并使`CustomerRepository`和具体的`Logger`都依赖于该接口，如图 9-3 所示。

![../images/429836_2_En_9_Chapter/429836_2_En_9_Fig3_HTML.jpg](img/429836_2_En_9_Fig3_HTML.jpg)
图 9-3：通过应用依赖倒置原则进行解耦

清单 9-5 展示了新引入的`LoggingFacility`接口在源代码中的样子。

```
#include <memory>
#include <string_view>
class LoggingFacility {
public:
    virtual ~LoggingFacility() = default;
    virtual void writeInfoEntry(std::string_view entry) = 0;
    virtual void writeWarnEntry(std::string_view entry) = 0;
    virtual void writeErrorEntry(std::string_view entry) = 0;
};
using Logger = std::shared_ptr<LoggingFacility>;
```
清单 9-5：`LoggingFacility`接口

`StandardOutputLogger`是实现了`LoggingFacility`接口的特定`Logger`类的一个示例，顾名思义，它将日志写入标准输出。参见清单 9-6。

```
#include "LoggingFacility.h"
#include <iostream>
class StandardOutputLogger : public LoggingFacility {
public:
    void writeInfoEntry(std::string_view entry) override {
        std::cout << "[INFO] " << entry << std::endl;
    }
    void writeWarnEntry(std::string_view entry) override {
        std::cout << "[WARNING] " << entry << std::endl;
    }
    void writeErrorEntry(std::string_view entry) override {
        std::cout << "[ERROR] " << entry << std::endl;
    }
};
```
清单 9-6：`LoggingFacility`的一种可能实现：`StandardOutputLogger`

接下来，我们需要修改`CustomerRepository`类。首先，我们创建一个智能指针类型别名`Logger`的新成员变量。该指针实例通过初始化构造函数传入类中。换句话说，我们允许在构造期间将实现了`LoggingFacility`接口的类的实例注入到`CustomerRepository`对象中。我们还删除了默认构造函数，因为我们不希望允许在没有日志记录器的情况下创建`CustomerRepository`。此外，我们在实现中移除了对单例的直接依赖，转而使用智能指针`Logger`来写入日志条目。参见清单 9-7。

```
#include "Customer.h"
#include "Identifier.h"
#include "LoggingFacility.h"
class CustomerRepository {
public:
    CustomerRepository() = delete;
    explicit CustomerRepository(const Logger& loggingService) : logger { loggingService } { }
    //...
    Customer findCustomerById(const Identifier& customerId) {
        logger->writeInfoEntry("Starting to search for a customer specified by a given unique identifier...");
        // ...
    }
    // ...
private:
    // ...
    Logger logger;
};
```
清单 9-7：修改后的 `CustomerRepository` 类

作为这次重构的结果，`CustomerRepository`类不再依赖于特定的日志记录器。相反，`CustomerRepository`仅仅依赖于一个抽象（接口），该抽象现在在类及其接口中是显式可见的，因为它由一个成员变量和一个构造函数参数表示。这意味着`CustomerRepository`类现在接受从外部传入的用于日志记录目的的服务对象，如清单 9-8 所示。

```
Logger logger = std::make_shared<StandardOutputLogger>();
CustomerRepository customerRepository { logger };
```
清单 9-8：日志记录器对象被注入到 `CustomerRepository` 实例中

这一设计变更带来了显著的积极影响。它促进了松散耦合，客户端对象 `CustomerRepository` 现在可以配置各种提供日志功能的服务对象，如图 9-4 中的 UML 类图所示。

![../images/429836_2_En_9_Chapter/429836_2_En_9_Fig4_HTML.jpg](img/429836_2_En_9_Fig4_HTML.jpg)
图 9-4：`CustomerRepository` 类可以通过其构造函数被注入特定的日志实现

此外，`CustomerRepository` 类的可测试性也得到了显著提升。不再存在对单例的隐藏依赖。现在，我们可以轻松地用模拟对象替换真实的日志服务（参见关于单元测试和测试替身的第 2 章）。我们可以为模拟对象配备间谍方法，例如，在单元测试内部进行检查，以确定哪些数据会通过 `LoggingFacility` 接口离开 `CustomerRepository` 对象。参见清单 9-9。

```
namespace test {
#include "../src/LoggingFacility.h"
#include <string>
#include <string_view>
class LoggingFacilityMock : public LoggingFacility {
public:
    void writeInfoEntry(std::string_view entry) override {
        recentlyWrittenLogEntry = entry;
    }
    void writeWarnEntry(std::string_view entry) override {
        recentlyWrittenLogEntry = entry;
    }
    void writeErrorEntry(std::string_view entry) override {
        recentlyWrittenLogEntry = entry;
    }
    std::string_view getRecentlyWrittenLogEntry() const {
        return recentlyWrittenLogEntry;
    }
private:
    std::string recentlyWrittenLogEntry;
};
using MockLogger = std::shared_ptr<LoggingFacilityMock>;
}
```
清单 9-9：一个用于对依赖 `LoggingFacility` 的类进行单元测试的测试替身（模拟对象）

在清单 9-10 的单元测试中，你可以看到模拟对象的实际应用。

```
#include "../src/CustomerRepository.h"
#include "LoggingFacilityMock.h"
#include <gtest/gtest.h>
namespace test {
TEST(CustomerTestCase, WrittenLogEntryIsAsExpected) {
    MockLogger logger = std::make_shared<LoggingFacilityMock>();
    CustomerRepository customerRepositoryToTest { logger };
    Identifier customerId { 1234 };
    customerRepositoryToTest.findCustomerById(customerId);
    ASSERT_EQ("Starting to search for a customer specified by a given unique identifier...",
              logger->getRecentlyWrittenLogEntry());
}
}
```
清单 9-10：一个使用模拟对象的单元测试示例

在前面的示例中，我将依赖注入作为一种消除恼人单例的模式进行了介绍，但这当然只是其众多应用之一。基本上，一个好的面向对象软件设计应确保所涉及的模块或组件尽可能松散耦合，而依赖注入正是实现这一目标的关键。通过持续应用这种模式，软件设计将呈现出一种非常灵活的插件式架构。作为一种积极的附带效应，这种技术也能产生高度可测试的对象。

对象创建和链接的责任从对象自身中剥离，并集中到一个基础设施组件中，即所谓的*装配器*或*注入器*。该组件（见图 9-5）通常在程序启动时运行，并处理类似整个软件系统的“构建计划”（例如，一个配置文件）之类的内容；也就是说，它按正确顺序实例化对象和服务，并将服务注入到需要它们的对象中。

![../images/429836_2_En_9_Chapter/429836_2_En_9_Fig5_HTML.jpg](img/429836_2_En_9_Fig5_HTML.jpg)
图 9-5：装配器负责对象的创建和注入

请注意这种令人愉悦的依赖关系状况。创建依赖的方向（带有 `«Create»` 构造型的虚线箭头）是从 `Assembler` 指向其他模块（类）。换句话说，该设计中没有类“知道”存在像 `Assembler` 这样的基础设施元素。（这并不完全正确，因为软件系统中至少还有一个其他元素知道该组件的存在，因为装配过程必须由某人触发，通常是在程序启动时。）

在 `Assembler` 组件内部的某处，可能会找到类似清单 9-11 中的代码。

```
// ...
Logger loggingServiceToInject = std::make_shared<StandardOutputLogger>();
auto customerRepository = std::make_shared<CustomerRepository>(loggingServiceToInject);
// ...
```
清单 9-11：装配器的部分实现可能如下所示

这种 DI 技术被称为*构造器注入*，因为要注入的服务对象作为参数传递给客户端对象的初始化构造函数。构造器注入的优点是客户端对象在其构造过程中被完全初始化，然后立即可用。

但是，如果服务对象需要在程序运行时注入到客户端对象中，例如，客户端对象仅在程序执行期间偶尔创建，或者需要在运行时更换特定的日志记录器，我们该怎么办？那么客户端对象必须为服务对象提供一个设置器，如清单 9-12 中的示例所示。

```
#include "Address.h"
#include "LoggingFacility.h"
class Customer {
public:
    Customer() = default;
    void setLoggingService(const Logger& loggingService) {
        logger = loggingService;
    }
    //...
private:
    Address address;
    Logger logger;
};
```
清单 9-12：`Customer` 类提供了一个设置器来注入日志记录器

这种 DI 技术被称为*设置器注入*。当然，也可以将构造器注入和设置器注入结合起来使用。

依赖注入是一种使软件设计松散耦合且高度可配置的设计模式。它允许为不同客户或软件产品的不同预期用途创建不同的产品配置。它极大地提高了软件系统的可测试性，因为它使开发者能够非常容易地注入模拟对象。因此，在设计任何严肃的软件系统时，都不应忽视这种模式。如果你想更深入地了解这种模式，我推荐你阅读 Martin Fowler 撰写的具有开创性的博客文章《控制反转容器与依赖注入模式》[Fowler04]。

在实践中，依赖注入框架有商业和开源两种解决方案可供选择。

### 适配器

我相信适配器（包装器）是最常用的设计模式之一。原因在于，对不兼容接口进行适配是软件开发中经常需要处理的情况，例如需要集成其他团队开发的模块，或使用第三方库时。

以下是适配器模式的核心定义：

> *“将一个类的接口转换成客户期望的另一个接口。适配器让那些因接口不兼容而无法协同工作的类能够一起工作。”*
>
> ——埃里希·伽玛等人，《设计模式》[Gamma95]

让我们进一步扩展上一节关于依赖注入的示例。假设我们想使用 `BoostLog v2`（参见 [www.boost.org](http://www.boost.org)）进行日志记录，但同时希望保持对该第三方库的使用可与其他日志记录方法和技术互换。

解决方案很简单：我们只需提供 `LoggingFacility` 接口的另一个实现，该实现将 `BoostLog` 的接口适配为我们所需的接口，如图 9-6 所示。

![../images/429836_2_En_9_Chapter/429836_2_En_9_Fig6_HTML.jpg](img/429836_2_En_9_Fig6_HTML.jpg)

图 9-6 针对 `Boost` 日志解决方案的适配器

在源代码中，`LoggingFacility` 接口的额外实现 `BoostTrivialLogAdapter` 如代码清单 9-13 所示。

```cpp
#include "LoggingFacility.h"
#include <boost/log/trivial.hpp>

class BoostTrivialLogAdapter : public LoggingFacility {
public:
    void writeInfoEntry(std::string_view entry) override {
        BOOST_LOG_TRIVIAL(info) << entry;
    }
    void writeWarnEntry(std::string_view entry) override {
        BOOST_LOG_TRIVIAL(warn) << entry;
    }
    void writeErrorEntry(std::string_view entry) override {
        BOOST_LOG_TRIVIAL(error) << entry;
    }
};
```
代码清单 9-13 `BoostLog` 的适配器只是 `LoggingFacility` 的另一个实现

其优势显而易见：通过适配器模式，整个软件系统中现在只有一个类依赖于第三方日志解决方案。这也意味着代码不会被专有的日志语句（如 `BOOST_LOG_TRIVIAL()`）污染。并且，由于这个 `Adapter` 类只是 `LoggingFacility` 接口的另一个实现，我们还可以使用依赖注入（参见上一节）将该类的实例（或完全相同的实例）注入到所有想要使用它的客户端对象中。

适配器可以为不兼容的接口提供广泛的适配和转换可能性。这包括从简单的适配（如操作名称和数据类型转换）到支持完全不同的操作集。在我们的案例中，一个带有字符串参数的成员函数调用被转换为对流插入运算符的调用。

当然，如果待适配的接口相似，接口适配会更容易。如果接口差异很大，适配器也可能变成非常复杂的代码。

### 策略

如果你还记得第 6 章中描述的开闭原则（OCP）作为可扩展面向对象设计的指导原则，那么策略设计模式可以被视为这一重要原则的“明星应用”。以下是该模式的核心定义：

> *“定义一系列算法，将每个算法封装起来，并使它们可以互换。策略模式让算法独立于使用它的客户端而变化。”*
>
> ——埃里希·伽玛等人，《设计模式》[Gamma95]

以不同方式处理事务是软件设计中的常见需求。想想列表的排序算法。有各种排序算法，它们在时间复杂度（所需操作次数）和空间复杂度（除输入列表外所需的额外存储空间）方面具有不同的特性。例如冒泡排序、快速排序、归并排序、插入排序和堆排序。

例如，冒泡排序是最简单的算法之一，在内存消耗方面非常高效，但也是最慢的排序算法之一。相比之下，快速排序是一种快速高效的排序算法，通过其递归结构易于实现，且不需要额外内存，但对于已排序和逆序的列表效率非常低。借助策略模式，可以实现排序算法的简单切换，例如，根据待排序列表的属性进行切换。

让我们考虑另一个示例。假设我们希望在任意业务 IT 系统中获得 `Customer` 类实例的文本表示。利益相关者要求该文本表示应以多种输出格式进行格式化：纯文本、XML（可扩展标记语言）和 JSON（JavaScript 对象表示法）。

首先，让我们为各种格式化策略引入一个抽象，即抽象类 `Formatter`。参见代码清单 9-14。

```cpp
#include <string>
#include <string_view>
#include <memory>

class Formatter {
public:
    virtual ~Formatter() = default;

    Formatter& withCustomerId(std::string_view customerId) {
        this->customerId = customerId;
        return *this;
    }
    Formatter& withForename(std::string_view forename) {
        this->forename = forename;
        return *this;
    }
    Formatter& withSurname(std::string_view surname) {
        this->surname = surname;
        return *this;
    }
    Formatter& withStreet(std::string_view street) {
        this->street = street;
        return *this;
    }
    Formatter& withZipCode(std::string_view zipCode) {
        this->zipCode = zipCode;
        return *this;
    }
    Formatter& withCity(std::string_view city) {
        this->city = city;
        return *this;
    }

    virtual std::string format() const = 0;

protected:
    std::string customerId { "000000" };
    std::string forename { "n/a" };
    std::string surname { "n/a" };
    std::string street { "n/a" };
    std::string zipCode { "n/a" };
    std::string city { "n/a" };
};

using FormatterPtr = std::unique_ptr<Formatter>;
```
代码清单 9-14 抽象 `Formatter` 类包含所有具体 `Formatter` 类的共同内容

三个具体的格式化程序提供了利益相关者所要求的格式化样式，如代码清单 9-15 所示。

```cpp
#include "Formatter.h"
#include <sstream>

class PlainTextFormatter : public Formatter {
public:
    std::string format() const override {
        std::stringstream formattedString { };
        formattedString
            << customerId << "\n"
            << forename << " " << surname << "\n"
            << street << "\n"
            << zipCode << " " << city << "\n";
        return formattedString.str();
    }
};

class JsonFormatter : public Formatter {
public:
    std::string format() const override {
        std::stringstream formattedString { };
        formattedString
            << "{\n"
            << "  \"CustomerId\": \"" << customerId << END_OF_PROPERTY
            << "  \"Forename\": \"" << forename << END_OF_PROPERTY
            << "  \"Surname\": \"" << surname << END_OF_PROPERTY
            << "  \"Street\": \"" << street << END_OF_PROPERTY
            << "  \"ZIP code\": \"" << zipCode << END_OF_PROPERTY
            << "  \"City\": \"" << city << "\"\n"
            << "}\n";
        return formattedString.str();
    }
private:
    static constexpr const char* const END_OF_PROPERTY { "\",\n" };
};
```
代码清单 9-15 三个具体格式化器重写了 `Formatter` 的纯虚成员函数 `format()`

此处可以清晰看出，开闭原则得到了特别良好的支持。一旦需要新的输出格式，只需实现抽象类 `Formatter` 的另一个特化版本即可，无需修改已有的格式化器。参见清单 9-16。

```cpp
#include "Address.h"
#include "CustomerId.h"
#include "Formatter.h"

class Customer {
public:
    // ...
    std::string getAsFormattedString(Formatter& formatter) const {
        return formatter
            .withCustomerId(customerId.toString())
            .withForename(forename)
            .withSurname(surname)
            .withStreet(address.getStreet())
            .withZipCode(address.getZipCodeAsString())
            .withCity(address.getCity())
            .format();
    }
    // ...
private:
    CustomerId customerId;
    std::string forename;
    std::string surname;
    Address address;
};
```
代码清单 9-16 如何在成员函数 `getAsFormattedString()` 内部使用传入的格式化器对象

`Customer::getAsFormattedString()` 成员函数有一个参数，该参数期望接收一个格式化器对象的非 `const` 引用。此参数可用于控制通过该成员函数获取的字符串格式，换句话说，可以为成员函数 `Customer::getAsFormattedString()` 提供一种格式化策略。

或许你已经注意到 `Formatter` 公共接口的特殊设计——它包含大量链式调用的 `with...()` 成员函数。这里同样运用了另一种设计模式，称为*流畅接口*。在面向对象编程中，流畅接口是一种 API 设计风格，旨在使代码的可读性接近普通书面散文。在第 8 章中，我们见过此类接口。那一章介绍了自定义断言（参见“使用自定义断言进行更复杂的测试”一节），用于编写更优雅、可读性更强的测试。在此例中，其巧妙之处在于每个 `with...()` 成员函数都是自引用的，也就是说，在格式化器上调用成员函数的新上下文与前一个上下文等效，直到最终调用 `format()` 函数为止。

我们代码示例的类结构图形化表示（UML 类图）如图 9-7 所示。

![../images/429836_2_En_9_Chapter/429836_2_En_9_Fig7_HTML.jpg](img/429836_2_En_9_Fig7_HTML.jpg)

图 9-7 抽象格式化策略及其三个具体格式化策略

如你所见，本例中的策略模式确保 `Customer::getAsFormattedString()` 成员函数的调用者可以按需配置输出格式。想要支持另一种输出格式？没问题：得益于开闭原则的出色支持，可以轻松添加另一个具体格式化策略。其他格式化策略以及 `Customer` 类在此扩展中完全不受影响。

### 类层次结构 vs 类型擦除惯用法

从第 6 章关于面向对象的部分可知，多态通常意味着为不同类型的实体提供单一接口。许多面向对象设计模式（包括《设计模式》一书中的大部分模式）都依赖于通过虚成员函数重写实现动态（运行时）多态的类层次结构。

你可能还记得第 6 章中关于类型擦除技术的部分。在那里，我介绍了一种不依赖类层次结构来实现动态多态的替代方法：类型擦除惯用法。在此我只想提醒你，策略模式以及其他设计模式也可以借助该惯用法来实现。

### 命令

软件系统通常需要根据接收到的指令执行各种操作。例如，文字处理软件的用户通过与其用户界面交互来发出各种命令。他们想要打开文档、保存文档、打印文档、复制一段文本、粘贴已复制的文本等。这种通用模式在其他领域也同样可见。例如，在金融领域，客户可能会向其证券经纪人发出买入股票、卖出股票等指令。而在制造业等更技术性的领域，命令则用于控制工业设施和机器。

在实现由命令控制的软件系统时，确保动作请求与实际执行该动作的对象相分离至关重要。其背后的指导原则是`松耦合`（参见第 3 章）和`关注点分离`。

餐厅是一个很好的类比。在餐厅里，服务员接受顾客的点单，但她并不负责烹饪食物。那是厨房的任务。实际上，顾客甚至无需了解食物是如何准备的。可能是餐厅的某个人准备了食物，但也可能是从别处送来的。

在面向对象的软件开发中，有一种名为`命令`（`动作`）的行为模式，它促进了这种解耦。其使命陈述如下：

> *“将请求封装为一个对象，从而让你能够用不同的请求对客户端进行参数化、对请求进行排队或记录日志，并支持可撤销的操作。”*
> 
> ——埃里希·伽玛等人，《设计模式》[Gamma95]

命令模式的一个典型例子是客户端/服务器架构，其中客户端（即所谓的`调用者`）发送应在服务器（被称为`接收者`）上执行的命令。

让我们从抽象的 `Command` 开始，它是一个简单的小型接口，如代码清单 9-17 所示。

```
#include 
class Command {
public:
virtual ~Command() = default;
virtual void execute() = 0;
};
using CommandPtr = std::shared_ptr;
代码清单 9-17
Command 接口
```

我们还为指向命令的智能指针引入了一个类型别名（`CommandPtr`）。

现在，这个抽象的 `Command` 接口可以由各种具体的命令来实现。让我们先看一个非常简单的命令：输出字符串 `"Hello World!"`。参见代码清单 9-18。

```
#include 
class HelloWorldOutputCommand : public Command {
public:
void execute() override {
std::cout << "Hello World!" << "\n";
}
};
代码清单 9-18
一个具体命令的首次且非常简单的实现
```

接下来，我们需要一个接收并执行命令的元素。在这个设计模式的通用描述中，这个元素被称为 `Receiver`。在我们的例子中，扮演这个角色的是一个名为 `Server` 的类。参见代码清单 9-19。

```
#include "Command.h"
class Server {
public:
void acceptCommand(const CommandPtr& command) {
command->execute();
}
};
代码清单 9-19
接收者命令
```

目前，这个类只包含一个简单的公有成员函数，它可以接收并执行命令。

最后，我们需要所谓的调用者，即我们客户端/服务器架构中的 `Client` 类。参见代码清单 9-20。

```
class Client {
public:
void run() {
Server theServer { };
CommandPtr helloWorldOutputCommand = std::make_shared<HelloWorldOutputCommand>();
theServer.acceptCommand(helloWorldOutputCommand);
}
};
代码清单 9-20
客户端向服务器发送命令
```

在 `main()` 函数内部，我们找到了如代码清单 9-21 所示的简单代码。

```
#include "Client.h"
int main() {
Client client { };
client.run();
return 0;
}
代码清单 9-21
main() 函数
```

如果现在编译并执行这个程序，`"Hello World!"` 输出将出现在 `stdout` 上。嗯，乍一看，这似乎并不令人兴奋，但通过命令模式，我们实现的是命令的发起和发送与其执行相解耦。我们现在可以像处理其他对象一样处理命令对象。

由于这种设计模式很好地支持了开闭原则（OCP；参见第 6 章），因此添加新命令也非常容易，只需对现有代码进行微小的修改。例如，如果我们想让 `Server` 等待一段时间，我们只需添加代码清单 9-22 中所示的新命令。

```
#include "Command.h"
#include <chrono>
#include <thread>
class WaitCommand : public Command {
public:
explicit WaitCommand(const unsigned int durationInMilliseconds) noexcept :
durationInMilliseconds{durationInMilliseconds} { };
void execute() override {
std::chrono::milliseconds timespan(durationInMilliseconds);
std::this_thread::sleep_for(timespan);
}
private:
unsigned int durationInMilliseconds { 1000 };
};
代码清单 9-22
另一个指示服务器等待的具体命令
```

现在我们可以使用新的 `WaitCommand`，如代码清单 9-23 所示。

```
class Client {
public:
void run() {
Server theServer { };
const unsigned int SERVER_DELAY_TIMESPAN { 3000 };
CommandPtr waitCommand = std::make_shared<WaitCommand>(SERVER_DELAY_TIMESPAN);
theServer.acceptCommand(waitCommand);
CommandPtr helloWorldOutputCommand = std::make_shared<HelloWorldOutputCommand>();
theServer.acceptCommand(helloWorldOutputCommand);
}
};
代码清单 9-23
使用中的新 WaitCommand
```

图 9-8 以 UML 类图的形式展示了到目前为止所构建结构的概览。

![图 9-8](img/429836_2_En_9_Fig8_HTML.jpg)

图 9-8

服务器知道 `Command` 接口，但不知道任何具体命令

从这个例子可以看出，我们可以用值来参数化命令。由于纯虚成员函数 `execute()` 的签名被 `Command` 接口指定为无参数，因此参数化是通过初始化构造函数完成的。此外，我们无需对 `Server` 类做任何更改，因为它能够立即处理并执行新命令。

命令模式提供了多种多样的应用可能性。例如，命令可以被排队。这也支持命令的异步执行：调用者发送命令后可以立即去做其他事情，而命令则由接收者在稍后时间执行。

然而，还缺少一些东西！在引用的命令模式使命陈述中，你可以读到关于“……支持可撤销的操作”的内容。那么，下一节将专门讨论这个主题。

### 命令处理器

在上一节关于客户端/服务器架构的小例子中，我稍微耍了个花招。实际上，服务器并不会按照我演示的方式执行命令。到达服务器的命令对象会被分发给服务器内部负责执行命令的各个部分。例如，这可以借助另一种称为*职责链*的模式来实现（本书不描述此模式）。

让我们考虑另一个更复杂的例子。假设我们有一个绘图程序。该程序的用户可以绘制许多不同的形状，例如圆形和矩形。为此，程序的用户界面中提供了相应的菜单，通过这些菜单可以调用这些绘图操作。我很确定你已经猜到了：该程序经验丰富的软件开发人员实现了命令模式来执行这些绘图操作。然而，一个利益相关者的需求指出，程序用户还可以撤销绘图操作。

为了满足这个需求，我们首先需要可撤销的命令。参见清单 9-24。

```
#include 
class Command {
public:
virtual ~Command() = default;
virtual void execute() = 0;
};
class Revertable {
public:
virtual ~Revertable() = default;
virtual void undo() = 0;
};
class UndoableCommand : public Command, public Revertable { };
using CommandPtr = std::shared_ptr;
清单 9-24
通过组合 Command 和 Revertable 创建 UndoableCommand 接口
```

根据接口隔离原则（ISP；参见第 6 章），我们添加了另一个名为 `Revertable` 的接口，它支持撤销功能。这个新接口可以通过继承与现有的 `Command` 接口组合成 `UndoableCommand`。

作为众多不同的可撤销绘图命令的一个示例，我在清单 9-25 中仅展示了用于圆形的具体命令。

```
#include "Command.h"
#include "DrawingProcessor.h"
#include "Point.h"
class DrawCircleCommand : public UndoableCommand {
public:
DrawCircleCommand() = delete;
DrawCircleCommand(DrawingProcessor& receiver, const Point& centerPoint,
const double radius) noexcept :
receiver { receiver }, centerPoint { centerPoint }, radius { radius } { }
void execute() override {
receiver.drawCircle(centerPoint, radius);
}
void undo() override {
receiver.eraseCircle(centerPoint, radius);
}
private:
DrawingProcessor& receiver;
const Point centerPoint;
const double radius;
};
清单 9-25
用于绘制圆形的可撤销命令
```

不难想象，用于绘制矩形和其他形状的命令看起来非常相似。命令的执行接收者是一个名为 `DrawingProcessor` 的类，它是执行绘图操作的元素。在构造命令期间，会将该对象的引用连同其他参数一起传递（参见初始化构造函数）。在此处，我只展示可能很复杂的 `DrawingProcessor` 类的一小部分，因为它对于理解该模式并不重要。参见清单 9-26。

```
class DrawingProcessor {
public:
void drawCircle(const Point& centerPoint, const double radius) {
// 在屏幕上绘制圆形的指令...
};
void eraseCircle(const Point& centerPoint, const double radius) {
// 从屏幕上擦除圆形的指令...
};
// ...
};
清单 9-26
DrawingProcessor 是执行绘图操作的元素
```

现在我们来到这个模式的核心部分，即 `CommandProcessor`；参见清单 9-27。

```
#include <stack>
class CommandProcessor {
public:
void execute(const CommandPtr& command) {
command->execute();
commandHistory.push(command);
}
void undoLastCommand() {
if (commandHistory.empty()) {
return;
}
commandHistory.top()->undo();
commandHistory.pop();
}
private:
std::stack<CommandPtr> commandHistory;
};
清单 9-27
CommandProcessor 类管理一个可撤销命令对象的栈
```

`CommandProcessor` 类（顺便提一下，使用上述实现时并非线程安全）包含一个 `std::stack<T>`（定义在 `<stack>` 头文件中），这是一种作为 LIFO（后进先出）操作的抽象数据类型。当通过 `CommandProcessor::execute()` 成员函数触发命令执行后，该命令对象会被存储在 `commandHistory` 栈上。当调用 `CommandProcessor::undoLastCommand()` 成员函数时，栈上存储的最后一条命令会被撤销，然后从栈顶移除。

现在，撤销操作可以被建模为一个命令对象。在这种情况下，命令接收者当然就是 `CommandProcessor` 本身。参见清单 9-28。

```
#include "Command.h"
#include "CommandProcessor.h"
class UndoCommand : public UndoableCommand {
public:
explicit UndoCommand(CommandProcessor& receiver) noexcept :
receiver { receiver } { }
void execute() override {
receiver.undoLastCommand();
}
void undo() override {
// 故意留空，因为撤销操作不应被撤销。
}
private:
CommandProcessor& receiver;
};
清单 9-28
UndoCommand 提示 CommandProcessor 执行撤销操作
```

看晕了吗？是时候再次以 UML 类图的形式呈现“全景图”了，如图 9-9 所示。

![图 9-9](img/429836_2_En_9_Fig9_HTML.jpg)

图 9-9

`CommandProcessor`（右侧）执行其接收到的命令并管理命令历史

在实践中使用命令模式时，你经常会遇到需要将多个简单命令组合成一个更复杂的命令，或者需要记录和重放命令（脚本化）。为了能够以优雅的方式实现此类需求，以下设计模式是合适的。

## 组合模式

计算机科学中广泛使用的一种数据结构是树。树结构随处可见。例如，数据介质（如硬盘）上文件系统的层级组织就符合树结构。集成开发环境（IDE）的项目浏览器通常也采用树结构。在编译器设计中，抽象语法树（AST）顾名思义，是源代码抽象语法结构的树形表示，通常是编译器语法分析阶段的结果。

面向对象设计中用于树形数据结构的蓝图被称为组合模式。该模式的设计意图如下：

> *“将对象组合成树形结构以表示‘部分-整体’的层次结构。组合模式使得客户端能够统一地处理单个对象和对象组合。”*
> 
> ——Erich Gamma 等人，《设计模式》[Gamma95]

我们之前在“命令”和“命令处理器”章节中的示例需要扩展，以支持构建组合命令，并且命令可以被录制和回放。因此，我们在之前的设计中添加一个新类：`CompositeCommand`。参见代码清单 9-29。

```
#include "Command.h"
#include 
#include 
class CompositeCommand : public UndoableCommand {
public:
void addCommand(CommandPtr& command) {
commands.push_back(command);
}
void execute() override {
for (const auto& command : commands) {
command->execute();
}
}
void undo() override {
const auto& commandsInReverseOrder = std::ranges::reverse_view(commands);
for (const auto& command : commandsInReverseOrder) {
command->undo();
}
}
private:
std::vector commands;
};
```

代码清单 9-29
一个管理命令列表的新具体 `UndoableCommand` 类

组合命令有一个名为 `addCommand()` 的成员函数，允许你向 `CompositeCommand` 的实例添加命令。由于 `CompositeCommand` 类也实现了 `UndoableCommand` 接口，它的实例可以像普通命令一样被处理。换句话说，还可以将组合命令与其他组合命令层级地组装在一起。通过组合模式的递归结构，你可以生成命令树。

图 9-10 中的 UML 类图展示了扩展后的设计。

![../images/429836_2_En_9_Chapter/429836_2_En_9_Fig10_HTML.jpg](img/429836_2_En_9_Fig10_HTML.jpg)

图 9-10

添加了 `CompositeCommand`（左侧）后，命令现在可以被脚本化

新添加的 `CompositeCommand` 类现在可以用于，例如，作为宏录制器来录制和回放命令序列。参见代码清单 9-30。

```
int main() {
CommandProcessor commandProcessor { };
DrawingProcessor drawingProcessor { };
auto macroRecorder = std::make_shared();
Point circleCenterPoint { 20, 20 };
CommandPtr drawCircleCommand = std::make_shared(drawingProcessor, circleCenterPoint, 10);
commandProcessor.execute(drawCircleCommand);
macroRecorder->addCommand(drawCircleCommand);
Point rectangleCenterPoint { 30, 10 };
CommandPtr drawRectangleCommand = std::make_shared(drawingProcessor, rectangleCenterPoint, 5, 8);
commandProcessor.execute(drawRectangleCommand);
macroRecorder->addCommand(drawRectangleCommand);
commandProcessor.execute(macroRecorder);
commandProcessor. undoLastCommand();
return 0;
}
```

代码清单 9-30
新的 `CompositeCommand` 作为宏录制器的实际应用

借助组合模式，现在可以非常容易地从简单命令（在标准形式中称为“叶子”）组装出复杂的命令序列。由于 `CompositeCommand` 也实现了 `UndoableCommand` 接口，它们可以像简单命令一样被使用。这极大地简化了客户端代码的使用。

仔细审视，有一个小缺点。你可能已经注意到，只有当你使用具体类型 `CompositeCommand` 的实例（`macroRecorder`）时，才能访问成员函数 `CompositeCommand::addCommand()`（参见源代码）。这个成员函数无法通过 `UndoableCommand` 接口获得。换句话说，这里并没有实现组合与叶子节点所承诺的平等对待（还记得模式的设计意图吗）！

如果你查阅 [Gamma95] 中通用的组合模式，你会发现管理子元素的行政函数是在抽象层声明的。然而，在我们的案例中，这意味着我们必须在 `UndoableCommand` 接口中声明一个 `addCommand()`（顺便说一句，这将违反 ISP 原则）。致命的后果是，叶子元素必须重写 `addCommand()`，并且必须为该成员函数提供一个有意义的实现。这是不可能的！如果我们向 `DrawCircleCommand` 的实例添加一个命令，会发生什么？什么行为才不会违反最小惊讶原则（参见第 3 章）？

如果我们那样做，将违反里氏替换原则（LSP；参见第 6 章）。因此，在这种情况下，更好的做法是做出权衡，放弃对组合与叶子节点的平等对待。

## 观察者

一种用于构建软件系统的著名架构模式是模型-视图-控制器（MVC）。借助这种在《面向模式的软件架构》[Busch96]一书中有详细描述的架构模式，应用程序的表示部分（用户界面）通常得以构建。其背后的原则是关注点分离（SoC）。其中，待显示的数据（保存在模型中）与这些数据的多种可视化表示（即所谓的视图）是分离的。

在 MVC 中，视图与模型之间的耦合应尽可能松散。这种松散耦合通常通过观察者模式来实现。观察者是一种行为模式，在[Gamma95]中有描述，其意图如下：

> *“定义对象间的一种一对多依赖关系，以便当一个对象的状态发生改变时，所有依赖于它的对象都得到通知并被自动更新。”*
> 
> ——Erich Gamma 等人，《设计模式》[Gamma95]

像往常一样，通过一个例子最能解释清楚这种模式。让我们考虑一个电子表格应用程序，它是许多办公软件套件的自然组成部分。在这样的应用程序中，数据可以显示在工作表、饼图图形以及许多其他表示形式中；这些表示形式就是所谓的视图。可以创建和关闭数据的不同视图。

首先，我们需要一个名为 `Observer` 的视图抽象元素。参见清单 9-31。

```
#include 
class Observer {
public:
virtual ~Observer() = default;
virtual int getId() const noexcept = 0;
virtual void update() = 0;
};
bool operator==(const Observer& lhs, const Observer& rhs) {
return lhs.getId() == rhs.getId();
}
using ObserverPtr = std::shared_ptr;
```

清单 9-31
观察者抽象类

`Observers`观察一个所谓的`Subject`。为此，它们可以在`Subject`上注册，也可以注销。参见清单 9-32。

```
#include "Observer.h"
#include 
#include 
;
class Subject {
public:
void addObserver(const ObserverPtr& observerToAdd) {
if (isNotYetObservingThisSubject(observerToAdd)) {
observers.push_back(observerToAdd);
}
}
void removeObserver(ObserverPtr& observerToRemove) {
std::erase(observers, observerToRemove);
}
protected:
void notifyAllObservers() const {
for (const auto& observer : observers) {
observer->update();
}
}
private:
std::vector observers;
};
```

清单 9-32
观察者可以被添加到主题或从主题中移除

除了`Subject`类之外，还定义了一个名为`IsEqualTo`的函数对象（参见关于函数对象的第 7 章），它用于在添加和移除观察者时进行比较。该函数对象比较`Observer`的 ID。也可以设想它比较`Observer`实例的内存地址。这样，即使是同一类型的多个观察者也可以注册到`Subject`上。

核心是`notifyAllObservers()`成员函数。它是`protected`的，因为它旨在由继承自该类的具体主题调用。此函数遍历所有已注册的观察者并调用它们的`update()`成员函数。

让我们看一个具体的主题，`SpreadsheetModel`。参见清单 9-33。

```
#include "Subject.h"
#include 
#include 
class SpreadsheetModel : public Subject {
public:
void changeCellValue(std::string_view column, const int row, const double value) {
std::cout << "Cell [" << column << ", " << row << "] = " << value << std::endl;
// 更改电子表格单元格的值，然后...
notifyAllObservers();
}
};
```

清单 9-33
`SpreadsheetModel` 是一个具体主题

当然，这仅仅是`SpreadsheetModel`的一个绝对最小实现。它仅用于解释该模式的工作原理。这里唯一能做的就是调用一个成员函数，该函数会调用继承来的`notifyAllObservers()`函数。

在我们的例子中，实现`Observer`接口的`update()`成员函数的三个具体观察者是三个视图：`TableView`、`BarChartView`和`PieChartView`。参见清单 9-34。

```
#include "Observer.h"
#include "SpreadsheetModel.h"
class TableView : public Observer {
public:
explicit TableView(SpreadsheetModel& theModel) :
model { theModel } { }
int getId() const noexcept override {
return 1;
}
void update() override {
std::cout << "Update of TableView." << std::endl;
}
private:
SpreadsheetModel& model;
};
class BarChartView : public Observer {
public:
explicit BarChartView(SpreadsheetModel& theModel) :
model { theModel } { }
int getId() const noexcept override {
return 2;
}
void update() override {
std::cout << "Update of BarChartView." << std::endl;
}
private:
SpreadsheetModel& model;
};
class PieChartView : public Observer {
public:
explicit PieChartView(SpreadsheetModel& theModel) :
model { theModel } { }
int getId() const noexcept override {
return 3;
}
void update() override {
std::cout << "Update of PieChartView." << std::endl;
}
private:
SpreadsheetModel& model;
};
```

清单 9-34
三个具体视图实现了抽象观察者接口

我认为是时候再次以类图的形式展示一个概览了。图 9-11 描绘了已产生的结构（类和依赖关系）。

![../images/429836_2_En_9_Chapter/429836_2_En_9_Fig11_HTML.jpg](img/429836_2_En_9_Fig11_HTML.jpg)

图 9-11

当 `SpreadsheetModel` 发生变化时，它会通知其所有观察者

在`main()`函数中，我们现在使用`SpreadsheetModel`和三个视图，如清单 9-35 所示。

```
#include "SpreadsheetModel.h"
#include "Views.h"
int main() {
SpreadsheetModel spreadsheetModel { };
ObserverPtr observer1 = std::make_shared(spreadsheetModel);
spreadsheetModel.addObserver(observer1);
ObserverPtr observer2 = std::make_shared(spreadsheetModel);
spreadsheetModel.addObserver(observer2);
spreadsheetModel.changeCellValue("A", 1, 42);
spreadsheetModel.removeObserver(observer1);
spreadsheetModel.changeCellValue("B", 2, 23.1);
ObserverPtr observer3 = std::make_shared(spreadsheetModel);
spreadsheetModel.addObserver(observer3);
spreadsheetModel.changeCellValue("C", 3, 3.1415926);
return 0;
}
```

清单 9-35
我们的 `SpreadsheetModel` 和三个视图组合在一起并运行

编译并运行程序后，我们在标准输出上看到以下内容：

```
Cell [A, 1] = 42
Update of TableView.
Update of BarChartView.
Cell [B, 2] = 23.1
Update of BarChartView.
Cell [C, 3] = 3.14153
Update of BarChartView.
Update of PieChartView.
```

除了松散耦合（具体主题对观察者一无所知）这一积极特性外，该模式还很好地支持了开闭原则。可以非常容易地添加新的具体观察者（在我们的例子中，是新的视图），因为无需在现有类中进行任何调整或更改。

## 工厂模式

根据**关注点分离**原则，对象的创建或获取应与对象所执行的领域特定任务相分离。依赖注入模式以直接的方式遵循了这一原则，因为整个对象创建和依赖解析过程都集中在一个基础设施元素中，而对象本身无需为此操心。

但如果某个对象必须在运行时动态创建，我们该怎么办？这时，对象工厂就可以接手这项任务。

工厂设计模式本质上相对简单，并以多种不同形式和变体出现在代码库中。除了关注点分离原则，它还极大地支持了信息隐藏（参见第 3 章），因为实例的创建过程应对其使用者隐藏。

如前所述，工厂模式有无数种形式和变体。我们只讨论一种简单的变体。

## 简单工厂

工厂模式最简单的实现可能如代码清单 9-36 所示（我们沿用依赖注入章节中的日志记录示例）。

代码清单 9-36

可能是最简单的对象工厂

```cpp
#include "LoggingFacility.h"
#include "StandardOutputLogger.h"
class LoggerFactory {
public:
    static Logger create() {
        return std::make_shared<StandardOutputLogger>();
    }
};
```

这个非常简单的工厂的使用方式如代码清单 9-37 所示。

代码清单 9-37

使用`LoggerFactory`创建`Logger`实例

```cpp
#include "LoggerFactory.h"
int main() {
    Logger logger = LoggerFactory::create();
    // ...记录一些日志...
    return 0;
}
```

也许你现在会问，为这么一个小任务专门写一个类是否值得。嗯，也许不值得。如果工厂能够创建多种日志记录器，并决定具体创建哪种类型，那才更有意义。这可以通过读取和解析配置文件，或者从 Windows 注册表数据库中读取某个键值来实现。也可以想象，生成对象的类型取决于一天中的时间。可能性是无限的。重要的是，这对客户端类来说应该是完全透明的。代码清单 9-38 展示了一个稍微复杂一点的`LoggerFactory`，它读取配置文件（例如，从硬盘），并根据当前配置决定创建哪个具体的日志记录器。

代码清单 9-38

一个更复杂的工厂，用于读取和评估配置文件

```cpp
#include "LoggingFacility.h"
#include "StandardOutputLogger.h"
#include "FilesystemLogger.h"
#include <fstream>
#include <string>
#include <string_view>

class LoggerFactory {
private:
    enum class OutputTarget : int {
        STDOUT,
        FILE
    };

public:
    explicit LoggerFactory(std::string_view configurationFileName) :
        configurationFileName { configurationFileName } { }

    Logger create() const {
        const std::string configurationFileContent = readConfigurationFile();
        OutputTarget outputTarget = evaluateConfiguration(configurationFileContent);
        return createLogger(outputTarget);
    }

private:
    std::string readConfigurationFile() const {
        std::ifstream filestream(configurationFileName);
        return std::string(std::istreambuf_iterator<char>(filestream),
                          std::istreambuf_iterator<char>());
    }

    OutputTarget evaluateConfiguration(std::string_view configurationFileContent) const {
        // 评估配置文件的内容...
        return OutputTarget::STDOUT;
    }

    Logger createLogger(OutputTarget outputTarget) const {
        switch (outputTarget) {
            case OutputTarget::FILE:
                return std::make_shared<FilesystemLogger>();
            case OutputTarget::STDOUT:
            default:
                return std::make_shared<StandardOutputLogger>();
        }
    }

    const std::string configurationFileName;
};
```

图 9-12 中的 UML 类图描绘了我们从依赖注入章节（图 9-5）中基本了解的结构，但现在用我们简单的`LoggerFactory`代替了装配器。

![../images/429836_2_En_9_Chapter/429836_2_En_9_Fig12_HTML.jpg](img/429836_2_En_9_Fig12_HTML.jpg)

图 9-12

客户使用`LoggerFactory`获取具体的日志记录器

将此图与图 9-5 进行比较，可以发现一个显著差异：虽然`CustomerRepository`类不依赖于装配器，但在使用工厂模式时，客户“知道”工厂类。这种依赖可能不是一个严重的问题，但它再次清楚地表明，依赖注入实现了最大程度的松散耦合。

## 外观模式

*外观*模式是一种结构型模式，常用于架构层面，其意图如下：

> *“为子系统中的一组接口提供一个统一的接口。外观定义了一个高层接口，使得子系统更容易使用。”*
> 
> ——埃里希·伽玛等人，《设计模式》[Gamma95]

根据关注点分离和单一职责原则（参见第 6 章）以及信息隐藏（参见第 3 章）来构建大型软件系统，通常会导致产生某种更大的组件或模块。通常，这些组件或模块有时可以被称为“子系统”。即使在分层架构中，各个层也可以被视为子系统。

为了促进封装，组件或子系统的内部结构应对其客户端隐藏（参见第 3 章的信息隐藏）。子系统之间的通信，以及它们之间的依赖数量，应被最小化。如果子系统的客户端必须了解其内部结构及其各部分交互的细节，那将是致命的。

外观模式通过为客户端提供一个定义良好且简单的接口来管理对复杂子系统的访问。对子系统的任何访问都必须完全通过外观进行。

图 9-13 中的 UML 图展示了一个名为`Billing`的子系统，用于准备发票。其内部结构由几个相互连接的部分组成。子系统的客户端不能直接访问这些部分。他们必须使用外观`BillingService`，该外观由子系统边界上的一个 UML 端口（原型`«facade»`）表示。

![../images/429836_2_En_9_Chapter/429836_2_En_9_Fig13_HTML.jpg](img/429836_2_En_9_Fig13_HTML.jpg)

图 9-13

`Billing`子系统提供了一个名为`BillingService`的外观，作为客户端的访问点

在 C++ 以及其他语言中，外观并没有什么特别之处。它通常只是一个简单的类，在其公共接口接收调用，并将这些调用转发给子系统的内部结构。有时它只是简单地将调用转发给子系统的某个内部结构元素，但偶尔外观也会执行数据转换，在这种情况下，它也是一个适配器（参见适配器章节）。

在我们的示例中，外观类`BillingService`实现了两个接口，由 UML 的球-槽表示法表示。根据接口隔离原则（ISP；参见第 6 章），`Billing`子系统的配置（`Configuration`接口）与账单生成（`InvoiceCreation`接口）是分离的。因此，外观必须重写这两个接口中声明的操作。

## 货币类

如果对精度有任何要求，应避免使用浮点值。`float`、`double` 或 `long double` 类型的浮点变量在简单的加法运算中也会出错，如下例所示。请参见清单 9-39。

清单 9-39

以这种方式相加十个浮点数时，结果可能不够精确

```cpp
#include <cassert>
#include <iostream>

int main() {
    double sum = 0.0;
    double addend = 0.3;

    for (int i = 0; i < 10; i++) {
        sum = sum + addend;
    };

    assert(sum == 3.0);
    return 0;
}
```

如果你编译并运行这个小程序，控制台输出如下：

```
Assertion failed: sum == 3.0, file ..\main.cpp, line 13
```

我认为这种偏差的原因众所周知。浮点数在内部以二进制格式存储。因此，无法将 0.3（以及其他值）精确地存储在 `float`、`double` 或 `long double` 类型的变量中，因为它在二进制中没有有限长度的精确表示。在十进制中，我们也有类似的问题。我们无法仅用十进制表示法来表示 1/3（三分之一）。0.33333333 并不完全精确。

针对这个问题有几种解决方案。对于货币，一种合适的方法是将货币值以所需精度存储为整数，例如，12.45 美元将存储为 1245。如果要求不高，整数是一种可行的解决方案。请注意，C++ 标准并未规定整型的大小（以字节为单位）；因此，对于非常大的金额必须小心，因为可能发生整数溢出。如有疑问，应使用 64 位整数，因为它可以容纳非常大的货币金额。

### 确定算术类型的范围

算术类型（整型或浮点型）的实际实现特定范围可以在 `<limits>` 头文件中以类模板的形式找到。例如，以下是查找 `int` 的最大范围的方法：

```cpp
#include <limits>

constexpr auto INT_LOWER_BOUND = std::numeric_limits<int>::min();
constexpr auto INT_UPPER_BOUND = std::numeric_limits<int>::max();
```

另一种流行的方法是为这个目的提供一个专门的类，即所谓的*货币类*：

> *“提供一个类来表示精确的货币金额。一个货币类处理不同的货币及其之间的兑换。”*
> 
> —Martin Fowler，《企业应用架构模式》[Fowler02]

货币类模式本质上是一个封装了金融金额及其货币的类，但处理货币只是这类类的一个例子。还有许多其他属性或维度必须精确表示，例如物理学中的精确测量（时间、电压、电流、距离、质量、频率、物质的量等）。

### 1991 年：爱国者导弹计时失误

MIM-104 爱国者是一种地对空导弹系统，由美国*雷神公司*设计和制造。其典型应用是拦截高空战术弹道导弹、巡航导弹和先进飞机。在第一次波斯湾战争（1990-1991 年），也称为“沙漠风暴”行动期间，爱国者导弹被用于击落来袭的伊拉克飞毛腿或侯赛因短程弹道导弹。

1991 年 2 月 25 日，位于沙特阿拉伯东部省城市达兰的一个爱国者导弹连未能拦截一枚飞毛腿导弹。导弹击中了一个陆军兵营，造成 28 人死亡，98 人受伤。

一份调查报告 [GAOIMTEC92] 揭示，这次失败的原因是计算机算术错误导致系统自通电以来的时间计算不准确。爱国者导弹发射后要能够探测并击中目标，必须在空间上接近目标，即“距离门”。为了预测目标下一次出现的位置（偏转角），需要使用系统的时间和目标的飞行速度进行一些计算。自系统启动以来经过的时间以十分之一秒为单位测量，并表示为整数。目标的速度以英里每秒为单位测量，并表示为十进制值。为了计算“距离门”，系统计时器的值必须乘以 1/10 才能得到以秒为单位的时间。这个计算使用的是只有 24 位长的寄存器。

问题在于，十进制中的 1/10 无法在 24 位寄存器中精确表示。该值在小数点后被截断为 24 位。其后果是，将时间从整数转换为实数会导致微小的精度损失，从而导致时间计算不够精确。如果系统只运行几个小时，根据其作为移动系统的运行概念，这种精度误差可能不会成为问题。但在这种情况下，系统已经运行了超过 100 小时。表示系统运行时间的数字相当大。这意味着将 1/10 转换为其 24 位十进制表示时的小转换误差导致了近半秒的巨大偏差误差！一枚伊拉克飞毛腿导弹在这段时间内大约飞行 800 米——足以超出接近的爱国者导弹的“距离门”。

尽管精确处理货币金额在许多商业 IT 系统中是非常常见的情况，但在大多数主流 C++ 基础类库中，你很难找到一个货币类。但不要重新发明轮子！市面上有大量不同的 C++ 货币类实现，只需搜索一下，你就会得到成千上万的结果。通常情况下，一种实现并不能满足所有需求。关键在于理解你的问题领域。在选择（或设计）货币类时，你可能需要考虑几个约束和需求。以下是你可能需要首先澄清的几个问题：

*   需要处理的值的完整范围是多少（最小值、最大值）？
*   适用哪些舍入规则？一些国家有关于舍入的国家法律或惯例。
*   是否有关于精度的法律要求？
*   必须考虑哪些标准（例如，ISO 4217 *国际货币代码标准*）？
*   值将如何向用户显示？
*   转换将多久发生一次？

在我看来，对于货币类来说，拥有 100% 的单元测试覆盖率（参见关于单元测试的第 2 章）是绝对必要的，以检查该类是否在所有情况下都能按预期工作。当然，与使用整数的纯数字表示相比，货币类有一个小缺点：你会损失一点性能。这在某些系统中可能是个问题。但我相信在大多数情况下，优势会占主导地位（始终记住，过早优化是不好的）。

### 特例对象（空对象）

在第 4 章的“不要传递或返回 0（NULL, nullptr）”一节中，你了解到从函数或方法中返回 `nullptr` 是不好的做法，应当避免。我们还讨论了在现代 C++ 程序中避免使用常规（原始）指针的各种策略。在第 5 章的“异常就是异常，字面意思！”一节中，你了解到异常应仅用于真正的异常情况，而不应用于控制正常的程序流程。

现在一个开放且有趣的问题是：我们如何处理那些并非真正异常的特殊情况（例如，内存分配失败），而不使用无语义的 `nullptr` 或其他怪异的值？

让我们再次拾起之前多次见过的代码示例：按名称查询 `Customer`。参见 9-40。

```cpp
Customer CustomerService::findCustomerByName(const std::string& name) {
// 按名称搜索客户的代码...
// ...但如果给定名称的客户不存在，我们该怎么办？！
}
// Listing 9-40
// 按名称查找客户的方法
```

嗯，一种可能性是返回列表而不是单个实例。如果返回的列表为空，则表明查询的业务对象不存在。参见 9-41。

```cpp
#include "Customer.h"
#include <vector>
using CustomerList = std::vector<Customer>;
CustomerList CustomerService::findCustomerByName(const std::string& name) {
// 按名称搜索客户的代码...
// ...如果给定名称的客户不存在：
return CustomerList();
}
// Listing 9-41
// 替代 nullptr 的方案：如果客户查找失败，则返回空列表
```

现在可以在程序流程中查询返回的列表是否为空。但空列表有什么语义呢？是错误导致了列表为空吗？嗯，成员函数 `std::vector<T>::empty()` 无法回答这个问题。为空是列表的一种状态，但这种状态没有领域特定的语义。

各位，毫无疑问，这个解决方案比返回 `nullptr` 好得多，但在某些情况下可能还不够好。更理想的做法是返回一个可以查询其产生原因以及后续处理方式的值。答案就是*特例*模式！

> *“为特定情况提供特殊行为的子类。”*
>
> ——马丁·福勒，《企业应用架构模式》[Fowler02]

特例模式背后的思想是，我们利用多态性，提供代表特殊情况的类，而不是返回 `nullptr` 或其他奇怪的值。这些特例类与调用者期望的“正常”类具有相同的接口。图 9-14 中的类图描绘了这种特化。

![../images/429836_2_En_9_Chapter/429836_2_En_9_Fig14_HTML.jpg](img/429836_2_En_9_Fig14_HTML.jpg)

**图 9-14**
代表特例的类派生自 `Customer` 类

在 C++ 源代码中，`Customer` 类和代表特例的 `NotFoundCustomer` 类的实现类似于 9-42（仅显示相关部分）。

```cpp
#ifndef CUSTOMER_H_
#define CUSTOMER_H_
#include "Address.h"
#include "CustomerId.h"
#include <memory>
#include <string>

class Customer {
public:
    // ...更多成员函数在此...
    virtual ~Customer() = default;

    virtual bool isPersistable() const noexcept {
        return (customerId.isValid() && ! forename.empty() && ! surname.empty() &&
                billingAddress->isValid() && shippingAddress->isValid());
    }

private:
    CustomerId customerId;
    std::string forename;
    std::string surname;
    std::shared_ptr<Address> billingAddress;
    std::shared_ptr<Address> shippingAddress;
};

class NotFoundCustomer final : public Customer {
public:
    bool isPersistable() const noexcept override {
        return false;
    }
};

using CustomerPtr = std::unique_ptr<Customer>;

#endif /* CUSTOMER_H_ */
// Listing 9-42
// Customer.h 文件摘录，包含 Customer 和 NotFoundCustomer 类
```

现在，代表特例的对象可以在很大程度上像有效的（正常）`Customer` 类实例一样使用。即使在程序的不同部分之间传递对象，也无需进行永久的空值检查，因为始终存在一个有效对象。使用 `NotFoundCustomer` 对象可以完成许多事情，就像它是 `Customer` 的实例一样，例如，在用户界面中展示它。该对象甚至可以揭示它是否可持久化。对于“真正的”`Customer`，这是通过分析其数据字段来完成的。然而，对于 `NotFoundCustomer`，此检查始终返回否定结果。

与无意义的空值检查相比，像下面这样的语句更有意义：

```cpp
if (customer.isPersistable()) {
    // ...在此处将客户写入数据库...
}
```

#### `std::optional<T>` [C++17]

自 C++17 起，出现了另一种有趣的替代方案，可用于处理可能缺失的结果或值：`std::optional<T>`（定义在 `<optional>` 头文件中）。此类模板的实例表示一个“可选包含的值”，即可能存在也可能不存在的值。

通过引入如下类型别名，可以使用 `std::optional<T>` 将 `Customer` 类用作可选值：

```cpp
#include "Customer.h"
#include <optional>
using OptionalCustomer = std::optional<Customer>;
```

我们的搜索函数 `CustomerService::findCustomerByName()` 现在可以实现如下：

```cpp
class CustomerRepository {
public:
    OptionalCustomer findCustomerByName(const std::string& name) {
        if ( /* 搜索成功 */ ) {
            return Customer();
        } else {
            return {};
        }
    }
};
```

在函数的调用点，你现在有两种方式处理返回值，如下例所示：

```cpp
int main() {
    CustomerRepository repository { };
    auto optionalCustomer = repository.findCustomerByName("John Doe");

    // 选项 1：如果 'optionalCustomer' 为空，则捕获异常
    try {
        auto customer = optionalCustomer.value();
    } catch (std::bad_optional_access& ex) {
        std::cerr << ex.what() << std::endl;
    }

    // 选项 2：为可能缺失的对象提供替代品
    auto customer = optionalCustomer.value_or(NotFoundCustomer());

    return 0;
}
```

在第二个选项中，例如，如果 `optionalCustomer` 为空，可以提供标准（默认）客户，或者——如本例所示——提供一个特例对象的实例。我建议在对象缺失是意料之外且表明可能发生了严重错误时选择第一个选项。对于其他情况，即对象缺失并不罕见时，我推荐选项 2。

### 什么是惯用法？

编程惯用法是一种特殊类型的模式，用于在特定编程语言或技术中解决问题。也就是说，与更通用的设计模式不同，惯用法的适用范围有限。通常，它们的适用范围仅限于某一种特定的编程语言或某种技术，例如某个框架。

惯用法通常在详细设计和实现阶段使用，此时需要在较低的抽象层次上解决编程问题。在 C 和 C++ 领域，一个著名的惯用法是所谓的*包含守卫*，有时也称为*宏守卫*或*头文件守卫*，用于避免同一头文件被重复包含：

```cpp
#ifndef FILENAME_H_
#define FILENAME_H_
// ...头文件内容...
#endif
```

这种惯用法的一个缺点是，必须确保文件名（以及包含守卫宏名称）的命名方案保持一致。因此，大多数现代 C 和 C++ 编译器都支持非标准的 `#pragma once` 指令。将该指令插入到头文件顶部，可以确保该头文件只被包含一次。

顺便提一下，我们已经了解了一些惯用法。在第 4 章中，我们讨论了资源获取即初始化（RAII）惯用法；在第 6 章中，我介绍了类型擦除惯用法，本章前面我也用它来实现状态模式。

### 一些有用的 C++ 惯用法

这并非玩笑，你实际上可以在互联网上找到一份收录了近 100 个 C++ 惯用法的详尽合集（WikiBooks：*More C++ Idioms*；网址：[`https://en.wikibooks.org/wiki/More_C++_Idioms`](https://en.wikibooks.org/wiki/More_C%252B%252B_Idioms)）。问题在于，并非所有这些惯用法都有助于编写现代且整洁的 C++ 程序。它们有时非常复杂且难以理解（例如*代数层次结构*），即使对于相当熟练的 C++ 开发者来说也是如此。此外，随着 C++11 及后续标准的发布，一些惯用法已基本过时。因此，我在此精选了一小部分我认为有趣且仍然有用的惯用法。

#### 不可变性的力量

有时，拥有一些一旦创建其状态便无法更改的对象类（即不可变类，这里实际指的是不可变对象，因为严格来说，类只能由开发者修改）会非常有用。例如，不可变对象可以用作哈希数据结构中的键值，因为键值在创建后不应改变。另一个众所周知的不可变对象示例是 C# 或 Java 等语言中的 `String` 类。

不可变类和对象具有以下优点：

*   不可变对象默认是线程安全的，因此如果多个线程或进程以非确定性的方式访问这些对象，你不会遇到任何同步问题。因此，不可变性使得创建可并行化的软件设计更加容易，因为对象之间不存在冲突。
*   不可变性使得编写、使用和推理代码更加容易，因为类的不变量（即一组必须始终为真的约束）在对象创建时建立一次，并确保在对象的整个生命周期内保持不变。

要在 C++ 中创建不可变类，必须采取以下措施：

*   类的所有成员变量都必须是不可变的，即它们都必须声明为 `const`（参见第 4 章关于 `const` 正确性的部分）。这意味着它们只能在构造函数中，通过构造函数的成员初始化列表进行初始化。
*   操作方法不会改变调用它们的对象，而是返回一个状态已更改的类的新实例。原始对象不会被改变。为强调这一点，不应存在 setter，因为名称以 `set...()` 开头的成员函数具有误导性。不可变对象上没有任何东西需要设置。
*   该类应标记为 `final`。这不是硬性规定，但如果一个新类可以从一个声称是不可变的类继承而来，那么就有可能绕过其不可变性（请记住第 4 章中描述的历史约束）。

代码清单 9-43 展示了 C++ 中不可变类的一个示例。

```cpp
#include "Identifier.h"
#include "Money.h"
#include <string>
#include <string_view>

class Employee final {
public:
    Employee(std::string_view forename,
             std::string_view surname,
             const Identifier& staffNumber,
             const Money& salary) noexcept :
        forename { forename },
        surname { surname },
        staffNumber { staffNumber },
        salary { salary } { }

    Identifier getStaffNumber() const noexcept {
        return staffNumber;
    }

    Money getSalary() const noexcept {
        return salary;
    }

    Employee changeSalary(const Money& newSalary) const noexcept {
        return Employee(forename, surname, staffNumber, newSalary);
    }

private:
    const std::string forename;
    const std::string surname;
    const Identifier  staffNumber;
    const Money       salary;
};
// 代码清单 9-43
// Employee 被设计为不可变类
```

### 替换失败并非错误 (SFINAE)

实际上，*替换失败并非错误*（SFINAE）并非真正的惯用法，而是 C++ 编译器的一项特性。它早已是 C++98 标准的一部分，但 C++11 为其新增了一些特性。然而，它仍被称为惯用法，也是因为其使用方式极具惯用风格，尤其是在模板库中，例如 C++ 标准库或 Boost。

标准中定义该特性的文本位于关于模板实参推导的第 14.8.2 节。我们在第 8 条中可以看到如下陈述：

> “如果替换导致无效的类型或表达式，则类型推导失败。无效的类型或表达式是指，若使用替换后的实参编写，则会导致格式错误。只有函数类型及其模板参数类型的直接上下文中的无效类型和表达式才能导致推导失败。”
>
> ——《C++ 编程语言标准》[ISO11]

当 C++ 模板实例化出错时（例如使用了错误的模板实参），错误信息可能非常冗长且晦涩难懂。SFINAE 是一种编程技术，用于确保模板实参替换失败时不会产生恼人的编译错误。简而言之，这意味着如果模板实参的替换失败，编译器会继续寻找合适的模板，而不是因错误而中止。

清单 9-44 展示了一个非常简单的示例，其中包含两个重载的函数模板。

```
#include 
template 
void print(typename T::type) {
std::cout 
void print(T) {
std::cout (42);
print(42);
print(42);
return 0;
}
清单 9-44
通过两个重载函数模板示例说明 SFINAE
```

这个小型示例在 `stdout` 上的输出将是：

```
Calling print(typename T::type)
Calling print(T)
Calling print(T)
```

可以看到，编译器对第一个函数调用使用了 `print()` 的第一个版本，对后续两个调用使用了第二个版本。这段代码在 C++98 中也能工作。

不过，C++11 之前的 SFINAE 有几个缺点。前面那个非常简单的示例，在真实项目中使用该技术的实际工作量方面，多少有些误导性。在模板库中以这种方式应用 SFINAE 导致了非常冗长且难以理解的棘手代码。此外，它的标准化程度很差，有时还依赖于特定编译器。

随着 C++11 的到来，我们引入了所谓的类型萃取库，我们在第 7 章中已经了解过它。自 C++11 起可用的元函数 `std::enable_if()`（定义在 `<type_traits>` 头文件中）在 SFINAE 中发挥了核心作用。借助这个函数，我们能够基于类型特征，有条件地从重载决议中“移除函数能力”。C++14 为 `std::enable_if` 添加了一个语法更简洁的辅助模板：`std::enable_if_t`。借助这个模板以及 `<type_traits>` 头文件中各种基于模板的类型检查，我们可以在编译时根据参数类型选择函数的重载版本。参见清单 9-45。

```
#include 
#include 
template 
void print(T var, std::enable_if_t, T>* = nullptr) {
std::cout 
void print(T var, std::enable_if_t, T> = 0) {
std::cout 
void print(T var, std::enable_if_t, T> = 0.0) {
std::cout 
void print(const T& var, std::enable_if_t, T>* = nullptr) {
std::cout 
```

只需使用不同类型的参数调用这些重载的函数模板即可，如清单 9-46 所示。

```
enum Enumeration1 {
Literal1,
Literal2
};
enum class Enumeration2 : int {
Literal1,
Literal2
};
class Clazz { };
int main() {
Enumeration1 enumVar1 { };
print(enumVar1);
Enumeration2 enumVar2 { };
print(enumVar2);
print(42);
Clazz instance { };
print(instance);
print(42.0f);
print(42.0);
return 0;
}
清单 9-46
得益于 SFINAE，存在匹配不同参数类型的 print() 函数
```

编译并执行后，我们在标准输出上看到以下结果：

```
Calling overloaded print() for enumerations.
Calling overloaded print() for enumerations.
Calling overloaded print() for integral types.
Calling overloaded print() for classes.
Calling overloaded print() for floating point types.
Calling overloaded print() for floating point types.
```

### 拷贝并交换惯用法

在第 5 章的“预防胜于补救”一节中，我们学习了异常安全保证的四个级别：无异常安全、基本异常安全、强异常安全以及无抛出保证。类成员函数应始终保证的是基本异常安全，因为这个级别的异常安全通常易于实现。

在第 5 章的“零规则”一节中，我们了解到，设计类时应让编译器生成的特殊成员函数（拷贝构造函数、拷贝赋值运算符等）自动完成正确操作。换句话说，当我们被迫提供非平凡的析构函数时，说明我们正在处理一个需要在对象销毁时进行特殊处理的特殊情况。因此，编译器生成的特殊成员函数不足以应对这种情况，我们必须自己实现它们。

然而，零规则偶尔无法满足的情况是不可避免的，也就是说，开发者必须自己实现特殊成员函数。在这种情况下，创建重载赋值运算符的异常安全实现可能是一项具有挑战性的任务。此时，`拷贝并交换`惯用法是解决此问题的优雅方式。

因此，该惯用法的意图如下：

> “以强异常安全实现拷贝赋值运算符。”

用一个简单的例子来解释问题及其解决方案是最直接的方式。考虑清单 9-47 中所示的类。

```
#include 
class Clazz final {
public:
explicit Clazz(const std::size_t size) : resourceToManage { new char[size] }, size { size } { }
~Clazz() {
delete [] resourceToManage;
}
private:
char* resourceToManage;
std::size_t size;
};
清单 9-47
一个管理堆上分配资源的类
```

当然，这个类仅用于演示目的，不应出现在实际程序中。

假设我们想对类 `Clazz` 执行以下操作：

```
int main() {
Clazz instance1 { 1000 };
Clazz instance2 { instance1 };
return 0;
}
```

从第 5 章我们知道，编译器生成的拷贝构造函数版本在这里做了错误的事情：它只创建了字符指针 `resourceToManage` 的浅拷贝！

因此，我们必须提供自己的拷贝构造函数，如下所示：

```
#include 
class Clazz final {
public:
// ...
Clazz(const Clazz& other) : Clazz { other.size } {
std::copy(other.resourceToManage, other.resourceToManage + other.size, resourceToManage);
}
// ...
};
```

到目前为止，一切顺利。现在拷贝构造可以正常工作了。但我们现在还需要一个拷贝赋值运算符。如果你不熟悉拷贝并交换惯用法，赋值运算符的实现可能如下所示：

```
#include 
class Clazz final {
public:
// ...
Clazz& operator=(const Clazz& other) {
if (&other == this) {
return *this;
}
delete [] resourceToManage;
resourceToManage = new char[other.size];
std::copy(other.resourceToManage, other.resourceToManage + other.size,
resourceToManage);
size = other.size;
return *this;
}
// ...
};
```

基本上，这个赋值运算符可以工作，但它有几个缺点。例如，其中重复了构造函数和析构函数的代码，这违反了 DRY 原则（参见第 3 章）。此外，开头还有一个自赋值检查。但最大的缺点是我们无法保证异常安全。例如，如果 `new` 语句引发异常，对象可能会处于违反基本类不变量的奇怪状态。

现在轮到拷贝并交换惯用法登场了，它也被称为“创建临时对象并交换”！

为了更好地理解，我在清单 9-48 中展示了完整的类 `Clazz`。

```
#include 
#include 
class Clazz final {
public:
explicit Clazz(const std::size_t size) : resourceToManage { new char[size] },
size { size } { }
~Clazz() {
delete [] resourceToManage;
}
Clazz(const Clazz& other) : Clazz { other.size } {
std::copy(other.resourceToManage, other.resourceToManage + other.size,
resourceToManage);
}
Clazz& operator=(Clazz other) {
swap(other);
return *this;
}
private:
void swap(Clazz& other) noexcept {
using std::swap;
swap(resourceToManage, other.resourceToManage);
swap(size, other.size);
}
char* resourceToManage{ nullptr };
std::size_t size{ 0 };
};
清单 9-48
使用拷贝并交换惯用法实现赋值运算符的更好方式
```

这里的技巧是什么？让我们看看这个完全不同的赋值运算符。它不再将 `const` 引用（`const Clazz& other`）作为参数，而是使用普通的传值参数（`Clazz other`）。这意味着当调用此赋值运算符时，会调用 `Clazz` 的拷贝构造函数。而拷贝构造函数又会调用为资源分配内存的默认构造函数。这正是我们想要的：我们需要一个 `other` 的临时拷贝！

现在我们来到这个惯用法的核心：私有成员函数 `Clazz::swap()` 的调用。在这个函数内部，临时实例 `other` 的内容（即其成员变量）与我们自己类上下文（`this`）的相同成员变量的内容进行交换。这是通过使用不抛出的 `std::swap()` 函数（定义在 `<utility>` 头文件中）完成的。交换操作之后，名为 `other` 的临时对象现在拥有之前由 `this` 对象拥有的资源，反之亦然。

此外，`Clazz::swap()` 成员函数现在使得实现移动构造函数变得非常容易：

```
class Clazz {
public:
// ...
Clazz(Clazz&& other) noexcept {
swap(other);
}
// ...
};
```

当然，良好类设计的主要目标应该是无需实现显式的拷贝构造函数和赋值运算符（回想一下零规则）。但当你被迫这样做时，你应该记住拷贝并交换惯用法。

### 指向实现的指针（PIMPL）

本章的最后一部分将介绍一个带有有趣缩写名称的惯用法——PIMPL。PIMPL 代表 `Pointer to Implementation`（指向实现的指针）；该惯用法也被称为 `Handle Body`（句柄体）、`Compilation Firewall`（编译防火墙）或 `Cheshire Cat technique`（柴郡猫技术，柴郡猫是刘易斯·卡罗尔小说《爱丽丝梦游仙境》中的一个虚构角色，一只咧嘴笑的猫）。顺便提一下，它与 [Gamma95] 中描述的 `Bridge`（桥接）模式有一些相似之处。

PIMPL 的意图可以表述如下：

> “通过将内部类实现细节移入一个隐藏的实现类中，消除对内部类实现细节的编译依赖，从而缩短编译时间。”

让我们来看一下 `Customer` 类的一个片段，这个类我们在之前的许多示例中都见过。请参见代码清单 9-49。

```
#ifndef CUSTOMER_H_
#define CUSTOMER_H_
#include "Address.h"
#include "Identifier.h"
#include 
class Customer {
public:
Customer();
virtual ~Customer() = default;
std::string getFullName() const;
void setShippingAddress(const Address& address);
// ...
private:
Identifier customerId;
std::string forename;
std::string surname;
Address shippingAddress;
};
#endif /* CUSTOMER_H_ */
代码清单 9-49
Customer.h 头文件内容片段
```

假设这是我们商业软件系统中的核心业务实体，并且被许多其他类使用（通过 `#include "Customer.h"`）。当这个头文件发生变化时，任何使用该文件的文件都需要重新编译，即使只是添加、重命名了一个私有成员变量等。

为了将这些重新编译的次数减少到最低限度，PIMPL 惯用法便派上了用场。

首先，我们重新构建 `Customer` 类的类接口，如代码清单 9-50 所示。

```
#ifndef CUSTOMER_H_
#define CUSTOMER_H_
#include 
#include 
class Address;
class Customer {
public:
Customer();
virtual ~Customer();
std::string getFullName() const;
void setShippingAddress(const Address& address);
// ...
private:
class Impl;
std::unique_ptr impl;
};
#endif /* CUSTOMER_H_ */
代码清单 9-50
修改后的 Customer.h 头文件
```

显而易见，之前所有的私有成员变量以及它们相关的 include 指令现在都消失了。取而代之的是，出现了一个名为 `Impl` 的类的前向声明，以及一个指向这个前向声明类的 `std::unique_ptr<T>`。

让我们来看一下相应的实现文件，如代码清单 9-51 所示。

```
#include "Customer.h"
#include "Address.h"
#include "Identifier.h"
class Customer::Impl final {
public:
std::string getFullName() const;
void setShippingAddress(const Address& address);
private:
Identifier customerId;
std::string forename;
std::string surname;
Address shippingAddress;
};
std::string Customer::Impl::getFullName() const {
return forename + " " + surname;
}
void Customer::Impl::setShippingAddress(const Address& address) {
shippingAddress = address;
}
// Customer 类的实现从这里开始...
Customer::Customer() : impl { std::make_unique() } { }
Customer::~Customer() = default;
std::string Customer::getFullName() const {
return impl->getFullName();
}
void Customer::setShippingAddress(const Address& address) {
impl->setShippingAddress(address);
}
代码清单 9-51
Customer.cpp 文件内容
```

在实现文件的上半部分（直到源代码注释处），我们可以看到 `Customer::Impl` 类。之前由 `Customer` 类直接完成的所有内容都已移入此类。这里也包含了所有的成员变量。

在下半部分（从注释开始），我们现在找到了 `Customer` 类的实现。构造函数创建了一个 `Customer::Impl` 的实例，并将其保存在智能指针 `impl` 中。至于其余部分，对 `Customer` 类 API 的任何调用都被委托给了内部的实现对象。

如果 `Customer::Impl` 中的内部实现需要更改，编译器只需编译 `Customer.h/Customer.cpp`，然后链接器就可以立即开始工作。这种更改不会对外部产生影响，从而避免了耗时地编译几乎整个项目。

# 索引

## A

抽象语法树（`AST`） 活动图 动作 活动最终节点 控制流边 决策节点 分支节点 守卫 初始节点 合并节点 节点/边 贫血领域模型 反模式 另请参阅代码异味 异常滥用 贫血类 循环依赖 上帝类 非我发明症 重新发明轮子 单例缺点 全局变量 隐藏依赖 `Meyers` 单例 工具类 `Apache OpenOffice`

## B

行为驱动开发（`BDD`） 大泥球 边界值分析，极值 内置模块接口（`BMI`） 破窗理论

## C

`C++` 编程语言 `Apache OpenOffice` 适当层级 `ADL` 算术类型 数组 默认删除 `auto` 关键字 自动类型推导 棕地/绿地项目 `C++11` `C++14` `C++17` `C++20` 注释 块注释 定义 禁用代码 文档生成器 `Doxygen` 风格注解 `#pragma` 指令 故事化 概念 替代 版本控制 编译期计算，`constexpr` 拷贝构造函数/拷贝赋值运算符 `C` 风格数组 `begin()/end()` 类型转换 插入运算符 宏 `printf()/sprintf()/gets()` 字符串/流 文本格式化库 类型转换 反汇编目标代码 枚举类 函数 调用函数 函数 意图揭示性命名 源代码 `ISO/IEC 14882:2011` 移动语义 参数和返回值 另请参阅参数和返回值 `RVO` 五法则 三法则 零法则 右值引用 `std::initializer_list` `std::move` `std::optional` `std::string_view` 模板 类型萃取 标签分发 用户自定义字面量 字面量运算符 变量模板 整洁代码，函数式编程 代码道场 代码异味 配套网站 编译器工具 自动类型推导 `auto` 代码 花括号初始化列表 `constexpr`（常量表达式） `factorial()` 函数 概念，`requires` 子句 拷贝省略技术 横切关注点 异常和错误处理 日志记录 事务处理

## D

弃置函数 依赖注入（`DI`） 适配器（包装器） `LoggingFacility` 接口 命令 具体 `main()` 函数 任务声明 组合模式 `addCommand()` 函数 `CompositeCommand` 类 工厂设计模式 处理器 命令 救援 汇编器 组件 汇编器/注入器 客户类 独立服务对象 策略 `format()` 函数 格式化策略 依赖反转原则（`DIP`） 架构层级 循环依赖 依赖反转 高层模块/低层模块 接口 面向对象设计 设计模式 适配器 优势 架构模式 微服务 `MVC` 桥接 规范形式 命令 可撤销 `UndoableCommand` 类 `WaitCommand` 命令处理器 `DrawingProcessor` 类 组合 `CompositeCommand` 类 装饰器 依赖注入 构造函数注入 `setter` 注入 外观 工厂 流畅接口 `GoF`，`Erich Gamma` 任务声明 `Money` 类 观察者 主体 服务定位器 特例对象（空对象） 策略 策略 格式化策略 包装器 设计模式 *vs*. 原则 定义 `DI` 另请参阅依赖注入（`DI`） 领域驱动设计（`DDD`） 不要重复自己（`DRY`）

## E

熵/无序 破窗理论 `C++` 项目 等价类 另请参阅等价类划分（`ECP`） 等价类划分（`ECP`） 输入参数 上/下限 等价划分 另请参阅等价类划分（`ECP`） 欧几里得算法 极限编程（`XP`）

## F

假对象 另请参阅测试替身 函数式编程语言 优势 绑定器/包装器 适配技术 开发步骤 库 `multiply()` 二元函数 `multiply()` 函数 部分应用 `std::bind` `std::function` 对象 整洁代码 定义 特性 函数对象（仿函数） 二元仿函数 生成器 谓词 一元函数 高阶函数 另请参阅高阶函数 不可变数据 不纯函数 Lambda 表达式 另请参阅 Lambda 表达式 `LISP` 处理 数学函数 流水线（范围适配器） 纯函数 *vs*. 不纯函数 引用透明性 模板元编程（`TMP`） 模板 缺点 欧几里得算法 最大公约数（`GCD`） 可变变量 递归 `std::gcd` 函数 图灵完备 函数 圈复杂度 函数对象 仿函数 命名规则

## G

生成器 仿函数 仿函数类模板 `RandomNumberGenerator` 仿函数 `std::iota()`

## H

高阶函数 过滤 折叠表达式 映射 `operator()` 函数 归约（折叠） 模板 高性能计算（`HPC`）

## I, J

惯用法 拷贝并交换 拷贝赋值运算符 `Clazz::swap()` 函数 定义 定义 擦除-移除惯用法 擦除惯用法（鸭子类型） 不可变类 优势 `Include` 守卫 缺点 `RAII` `SFINAE` 语句 不纯函数 集成开发环境（`IDE`） 接口设计 属性 注解 `deprecated` `maybe_unused` `nodiscard` `noreturn`（自 `C++11` 起） 原则 模板参数 接口隔离原则（`ISP`）

## K

保持简单和愚蠢（`KISS`）

## L

Lambda 表达式 匿名函数 捕获列表 闭包 泛型表达式，318 括号运算符 `std::transform` 结构 模板 迪米特法则（`LoD`） 委托 迪米特项目 更少依赖 层次分解 成员函数 重构后的类 驱动 规则 库 优势 `for` 循环/`while` 循环 非拥有范围 并行化 算法 执行策略 `std::equal` `std::erase_if` `std::for_each` `std::generate` `std::ranges::generate` `std::remove_if` `std::reverse` `std::sort` `std::transform` 原子类型（`<atomic>`） `Boost` 库 并发数据结构 容器/序列 日期和时间工具（`<chrono>`） 文件系统库 随机/伪随机数 范围库 视图 正则表达式库 线程支持库 类库 里氏替换原则（`LSP`） 继承/组合 继承 内部实现 `moveTo()` 方法 源代码 正方形-矩形困境 类层次结构 类库 客户端代码 定义 显式类 `final` 说明符 解释 点和形状类 参数 矩形类 运行时类型信息 `setEdge()` 形状 运行时 `try-catch` 构造 松散耦合

## M

敏捷软件开发宣言 方法 另请参阅函数 模块化 组件 定义 层次分解 抽象层级 识别/查找模块 抽象标准 领域中心/领域驱动方法 层次分解 `OO` 另请参阅面向对象（`OO`） 全栈 模块 抽象语法树 `BMI` 文件扩展名 声明 定义 封装 导出函数 `financialmath` 模块 全局模块片段 头文件 头文件导入 导入的影响 `import` 可导入头文件 缺点（`#include` 系统） `include` 翻译 接口单元 模块导入 `ODR` 违规 并行化 救援 分离接口/实现 顺序处理 底层机制

## N

命名返回值优化（`NRVO`） 命名 晦涩缩写 匈牙利命名法 抽象层级 目的 冗余 自解释代码 挪威计算中心（`NCC`） 非我发明（`NIH`）综合征

## O

面向对象（`OO`） `Alan Kay` 类设计 类 代码行数（`LOC`） 开闭原则 原则 职责 类型擦除技术 概念 数据抽象 定义 `DIP` `Engine::start()` 成员函数 `FuelPump` 类 历史根源 接口隔离原则 迪米特法则 `LSP` 另请参阅里氏替换原则（`LSP`） 研究活动 `Simula-67` `Smalltalk` 静态类成员 面向对象分析与设计（`OOAD`） 另请参阅领域驱动设计（`DDD`） 单一定义规则（`ODR`） 开闭原则（`OCP`）

## P, Q

参数和返回值 `API` 返回 参数列表 属性 `const` 正确性 拷贝省略技术 `CreateWindowEx` 函数 标志参数 数学常量 `NULL`（`nullptr`） 对象构造 输出参数 `override` 标识符 指针 `ScriptInterpreter` 类 语义 爱国者导弹计时错误 指向实现的指针（`PIMPL`） 简单旧式单元测试（`POUT`） 缺点 典型流程 原则 无环依赖原则 谨慎优化 童子军规则 集体代码所有权 `DIP` 不要重复自己 `DRY` 信息隐藏 封装 `ISP` `KISS` 松散耦合 `OCP` 最小惊讶原则 `SoC` `SLA` `SRP` 强内聚 告诉，不要问 `YAGNI` 适当的异常和错误处理 `Abrahams` 保证 基本异常安全 无异常安全 不抛出保证 强异常安全 `catch` 子句 `const` 引用 动态异常规范 错误和异常 失败透明性 不变量 后置条件 前置条件 快速终止 用户自定义异常类型 纯函数 *vs*. 不纯函数

## R

放射学/磁共振成像（`MRI`） 资源获取即初始化（`RAII`） 资源管理 面包和黄油 业务 `CloseHandle()` 函数 `new` 和 `delete` 显式 `OpenProcess()` 函数 专有资源 资源获取即初始化 智能指针 另请参阅智能指针 `std::shared_ptr` `std::unique_ptr` `std::weak_ptr` 栈 解决方案 返回值优化（`RVO`） 罗马数字 代码道场 阿拉伯数字 `ArabicToRomanNumeralsConverterTestCase.cpp` `checkIf()` 函数 代码重复 转换函数 `convertArabicNumberToRomanNumeral()` 函数 自定义断言 `GTEST_FAIL()/GTEST_SUCCEED()` 重构 需求 标准输出（`stdout`） 第三个测试 运行时类型信息（`RTTI`）

## S

语义 定位器 值 左值和右值 关注点分离（`SoC`） 单一抽象层级（`SLA`） 单一职责原则（`SRP`） 智能指针（`std::weak_ptr<T>`） 原子操作 共享（`std::shared_ptr<T>`） 唯一所有权（`std::unique_ptr<T>`） 软件开发项目 架构 编码风格 外部/内部利益相关者 集成/验收测试 内部质量 带行号的代码 需求 侧边栏 源代码 软件熵，影响因素 刻板印象 强内聚 替换失败不是错误（`SFINAE`） 地对空导弹（`SAM`）系统 被测系统（`SUT`）

## T

模板元编程（`TMP`） 测试替身 测试驱动开发（`TDD`） 优势，快速反馈循环 方法 `BDD` 粗粒度结构 代码审查 依赖 极限编程（`XP`） 准备 原型 需求 规格 测试优先方法 版本控制 工作流 `RED-GREEN-REFACTOR` 编写生产代码 `UML` 活动图 测试 益处 故障/失灵 大型系统测试 `NASA` 报告 简单旧式单元测试 金字塔 `QA` 部门 软件缺陷 `Therac-25` 单元测试 另请参阅单元测试 类型擦除技术 抽象基类 类模板 鸭子测试 动态多态 `getTypeOfInstanceAsString()` 方法 `PolymorphicObjectWrapper` 类 `qsort()` 函数 质量需求 模板 类型擦除 类型丰富编程 英制测量系统 接口设计 国际单位制 字面量运算符 火星气候轨道器 `I MksUnit` 类 `MksUnit` 模板 物理量 `std::true_type` 和 `std::false_type`

## U, V

未定义行为 规范 统一建模语言（`UML`） 活动图 另请参阅活动图 行为建模 类 抽象 属性 基类 操作 核心指南 图 类型 图形化语言 对象 序列图 异步消息 交互 交互 生命线 消息 回复消息 序列图 状态转换 状态图 完成事件 `do` 事件 进入事件 退出事件 事件驱动行为 外部转换 内部转换 状态转换 触发器 刻板印象 结构建模 聚合 关联 属性和操作 类图 组件 组合聚合 创建 依赖 依赖 可显示接口 泛化 实例 规范 接口 多重性 实现 关系 形状 模板/模板绑定 使用依赖 `VisibilityKind` 单元测试 抽象接口 断言 代码质量 `CurrencyConverter` 对象 数据库 调试会话 环境 表达性和描述性命名 表达性代码 外部系统 假对象*/模拟 框架 `getter` 和 `setter` 独立性 输入数据 遗留系统 维护阶段 众多优势 需求 测试工具*/测试夹具 第三方代码

## W, X, Y, Z

弱内聚 散弹式修改 反模式

## 脚注

1
2
3