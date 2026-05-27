# 6. 模块化

> *“我对太空探索一无所知。我是个软件人。但正因为我是非专业人士，我才能将软件的模块化概念引入航天领域，这是前所未有的。”*
> 
> ——纳文·贾因，软件工程师、企业家兼创始人，2015 年 5 月 12 日

这段引文出自纳文·贾因的一篇博客文章 [Jain15]。他是佛罗里达州私营公司 `Moon Express Inc.` 的三位创始人之一，该公司成立于 2010 年。`Moon Express`（`MoonEx`）的业务目标是在月球上开采具有经济价值的自然资源，例如矿石。为此，`MoonEx` 的工程师基于模块化航天器架构，设计了一系列灵活且可扩展的机器人探测器。其模块化架构的基础是 NASA 的 `模块化通用航天器总线`（`MCSB`），这是一种通用航天器平台，可配置为着陆器或轨道器。`MCSB` 不仅降低了成本；NASA 表示，基于 `MCSB` 平台建造的无人太空任务，其价格约为传统任务的十分之一。此外，通过使用模块化平台，NASA 将不再“重新发明轮子”，能够重复使用许多组件。

自软件开发早期以来，开发者就致力于实现高度模块化的软件。原因显而易见：一旦软件达到一定规模，人类就越来越难以全面把握它。我们并非为计算机进行模块化。计算机不需要模块化版本的代码来运行。正是我们自身的认知局限，迫使我们把软件系统分解成更小的部分。

此外，人们还期望良好模块化的软件能带来更多积极效果：可复用的模块、更好的可维护性以及更易扩展。目标是像 `MoonEx` 对其机器人太空探测器所做的那样，创建一个可扩展、可配置且灵活的产品系列。此外，具有最小相互依赖性和精心设计接口的模块更易于测试。

本章将介绍为软件系统寻找合适模块化的基础知识及一些良好方法。此外，还将涉及面向对象的话题，并介绍一种名为 `模块` 的、随 `C++20` 引入的、前景广阔的打包机制。

## 模块化基础

通常，模块化是一种将软件系统划分为多个离散且理想情况下相互独立的构建块（模块）的方法。每个模块应独立执行软件的特定任务。

到目前为止，一切顺利，但当然，这个定义引出了更多问题。一个模块必须具备哪些属性才能被视为定义良好的模块？模块是否等同于组件（软件开发中常用的另一个术语）？那么类呢，它们是否与模块相同？我们使用什么标准来将整个软件系统分解成这些模块？如果这些模块理想情况下应相互独立，那么我们又如何将它们重新组合起来构建一个可运行的系统？

### 寻找模块的标准

识别或寻找模块通常是软件设计和架构过程的一部分，我们从第 3 章了解到模块化的一些重要指导原则：

*   信息隐藏

*   强内聚

*   松耦合

或许这三个基本原则很好，但不足以实现复杂软件系统的适当模块化。问题是，还应该使用哪些进一步的标准？

#### 聚焦软件领域

在我审查的一些项目中，开发团队过早地聚焦于技术问题，例如用户界面外观、数据库及其模式、框架、库、网络协议以及其他 IT 特定主题。其后果是模块化设计也反映了这一点。开发团队识别出的模块主要具有技术性质：中央控制单元、数据库接口、互联网通信模块、日志记录等类似内容。

这样做的问题在于，几乎世界上每一个软件系统，在最广义上，都有某种可以被称为“中央控制单元”的东西。这是一个非常不具体的术语。什么是中央控制单元？它的具体职责是什么？系统 A 的中央控制单元与系统 B 的中央控制单元有何不同？

另一方面，你如何与外部利益相关者讨论所有这些技术内容？通常，他们并非 IT 专家。如果开发团队使用技术行话，如何能与这些人有效沟通？如果他们对这个被称为“中央控制单元”的奇怪东西一无所知，又如何能与之进行需求的引出、讨论和澄清？你曾听过金融专家、销售人员、农民或医生在讨论他们日常工作中使用的软件时，谈论过“中央控制单元”吗？

一种更好的、能形成良好模块化设计的方法是`以领域为中心或领域驱动的方法`。你可能还记得，在第 4 章中，我建议你以反映应用程序领域元素和概念的方式来命名组件、类和函数。我还提到了两种著名的软件设计方法：`OOAD` 和 `DDD`，它们都聚焦于所开发系统的领域。

领域驱动方法的一大优势在于，它们能非常清晰且直接地导向有意义的模块化。在`领域模型`中（这通常是这些方法的关键成果之一），一切都被视为对象，因此将具有高度的模块化和封装性。这意味着，即使需要添加更多技术和架构驱动的对象来构建可执行的软件系统，也能非常容易地从中推导出模块化的软件设计。

此外，通过早期聚焦于系统领域，团队通常会发现在整个开发过程中的沟通，尤其是与`非技术利益相关者和领域专家`的重要沟通，会变得容易得多。使用系统领域的术语，可以在讨论需求及其他相关系统方面时，减少技术和 IT 特定的行话。这使得开发者能够与领域专家进行平等的对话。

#### 抽象

在执行上一节建议的领域分析时，我们当然要小心，不要建模出一个对整个现实世界的复制品。我们应该只局限于那些必须在软件系统中呈现，以满足利益相关者需求和要求的元素。我们只需要现实世界的一个片段，精简到与实现系统用例相关的细节。`这种精简到满足需求所必需的细节的过程，被称为抽象。`

例如，如果我们要在书店系统中表示一个客户，那么这个客户的血型是无关紧要的。另一方面，对于医疗领域的软件系统，例如患者管理系统，血型则可能是一个非常重要的细节。

#### 选择层次化分解

让我们考虑一个来自汽车领域的著名物理系统：汽车。汽车由多个部件组成，例如车身、发动机、变速箱、车轮、座椅等。这些部件中的每一个又由更小的部件组成。以汽车发动机为例（假设是内燃机，而非电动机）。发动机由气缸体、汽油点火泵、驱动轴、凸轮轴、活塞、发动机控制单元（`ECU`）、冷却子系统等组成。冷却子系统又由热交换器、冷却液泵、冷却液储液罐、风扇、恒温器和加热器芯组成。理论上，汽车的分解可以一直持续到最小的螺丝。并且，每个被识别出的子系统或部件都有明确定义的职责。只有当所有部件以正确的方式组装在一起时，你才拥有一辆能提供驾驶员所期望服务的汽车。

复杂的软件系统也可以以同样的方式来考虑。它们可以被层次化地分解为从粗粒度到细粒度的模块。这有助于开发者应对系统的复杂性，提供更大的灵活性，并促进可重用性、可维护性和可测试性。图 6-1 描绘了这样一个软件系统的通用分解。

![../images/429836_2_En_6_Chapter/429836_2_En_6_Fig1_HTML.jpg](img/429836_2_En_6_Fig1_HTML.jpg)

图 6-1

层次化分解系统的基本方案

你可能也注意到了图 6-1 中由水平灰色虚线分隔的区域。这些就是`抽象层次`。整个软件系统处于最高的抽象层次。这个系统是通过互连和编排下一个较低抽象层次的模块（在此示例中标记为“部件 1”、“部件 2”等）而形成的。这些部件又由下一个抽象层次的更小模块组装而成，就像我们汽车示例中的情况一样。

如果将这种跨越不同抽象层次的层次化分解应用于软件系统，会注意到较高层次上的元素代表领域概念，例如纯业务逻辑，而在较低层次上则变得越来越技术化。

至此，是时候介绍另外两个对于为软件系统找到合理模块化设计至关重要的原则了：`单一职责原则（SRP）` 和 `单一抽象层次原则（SLA）`。

#### 单一职责原则（SRP）

`单一职责原则`（`SRP`）指出，每个软件单元——包括模块、类和函数等——应该只有一个单一的、明确定义的职责。

`SRP` 基于第 3 章讨论的内聚性通用原则。如果一个软件模块具有明确定义的职责，那么它的内聚性通常也很强。

但究竟什么是职责？在文献中，我们经常可以找到这样的解释：一个软件单元应该只有一个需要被修改的理由。一个常被提及的例子是，当该单元因系统不同方面的新需求或需求变更而需要被修改时，就违反了这条规则。

这些方面可以是，例如，设备驱动程序和用户界面。如果同一个软件单元必须被修改，无论是由于设备驱动程序的接口发生了变化，还是需要实现关于图形用户界面的新需求，那么这个类显然承担了过多的职责。

另一种类型的方面与系统领域相关。如果同一个软件单元必须被修改，无论是由于客户管理方面有了新需求，还是发票管理方面有了新需求，那么这个软件单元就承担了过多的职责。

如果我们再次审视图 6-1 中描绘的系统通用层次化分解，我们可以看到，在每个层次级别上，每个描绘的部件和软件单元都应该有一个明确定义且清晰的职责。

#### 单一抽象层级 (SLA)

`单一抽象层级`（`SLA`）原则指出，每个软件单元——包括在 `SRP` 部分提到的所有单元——都应仅由处于其下一级抽象层级的部件组成。

软件单元通常具有不同的抽象层级。例如，以一个类的方法为例。该方法内部的指令应全部处于同一抽象层级。为类的某个属性赋值，其抽象层级低于在该方法内部调用另一个方法。原因在于，方法调用可能隐藏了大量复杂逻辑的执行过程。

查阅相关文献可以发现，`SLA` 原则通常仅基于函数或方法内部的代码行进行解释。然而，该原则也应应用于函数和方法之上的软件单元，例如更大的软件组件。构成软件组件的构建块（可能是一组协作的类）应全部处于相同的下一级抽象层级。

为什么这个原则很重要？

首先，`单一抽象层级`能显著提升代码的可读性。混合不同抽象层级对代码阅读者来说可能极具挑战性，因为我们的大脑必须持续在高层次概念与低层实现细节之间进行思维切换。

另一个巨大优势是，`SLA` 与前述的 `SRP` 原则、层级分解实践，尤其是领域驱动方法，能够极好地协同工作。

### 完整体系

现在，我们已经了解了所有有助于开发者为软件系统找到良好模块化方案的原则，我们将它们整合在一起，看看它们如何重叠、相互支持或相互作用。让我们再次回顾一下。

`单一职责原则`（`SRP`）是内聚性通用原则的延伸，我们在第 3 章中已经了解过。它指出，我们创建的每个模块都应具有明确定义的职责，并且只执行一项任务。为了发现这些职责，强烈建议使用以领域为中心的方法，进行领域分析，从利益相关者的角度来解决问题，并使模块及其交互成为现实世界某个片段的模型。在此过程中，我们会发现处于不同抽象层级的模块：从负责整个子领域的大型组件，到解决微小子任务的小型模块。这将引导我们得到一个如图 6-1 所示的模型；我们得到了软件系统的层级分解。处于同一层级上的模块也应具有相同的抽象层级；请记住 `SLA` 原则。

在对模块化主题进行了一般性介绍之后，现在让我们来看一种从 `C++` 诞生之初就包含在内，并且支持模块形成的编程范式：面向对象。

## 面向对象

面向对象（`OO`）的历史根源可以追溯到 20 世纪 50 年代末。挪威计算机科学家克里斯汀·尼加德和奥利-约翰·达尔在军事研究机构`挪威国防研究机构`（`NDRE`）为挪威第一座核反应堆的开发和建设进行模拟计算。在开发模拟程序的过程中，两位科学家注意到，用于该任务的过程式编程语言并不适合所要解决问题的复杂性。达尔和尼加德感到需要在这些语言中提供合适的可能性来抽象和再现现实世界的结构、概念和过程。

1960 年，尼加德搬到了两年前在奥斯陆成立的`挪威计算中心`（`NCC`）。三年后，奥利-约翰·达尔也加入了 `NCC`。在这个私立的、独立的、非营利的研究基金会中，两位科学家为一种——从今天的角度来看——面向对象的编程语言提出了初步的想法和概念。尼加德和达尔正在寻找一种适用于所有领域、而非特定应用领域的语言，例如用于数值计算和线性代数的 `Fortran`，或专门为商业用途设计的 `COBOL`。

他们研究活动的成果是编程语言 `Simula-67`，它是过程式编程语言 `ALGOL 60` 的扩展。这种新语言引入了类、子类、对象、实例变量、虚方法，甚至垃圾回收器。`Simula-67` 被认为是第一种面向对象的编程语言，并影响了许多其他编程语言，例如由艾伦·凯及其团队在 20 世纪 70 年代初设计的纯面向对象编程语言 `Smalltalk`。

20 世纪 70 年代末，丹麦计算机科学家比雅尼·斯特劳斯特鲁普在剑桥大学攻读其博士论文《分布式计算机系统中的通信与控制》时，使用了 `Simula-67`，发现它非常有用，但对于实际应用来说速度太慢。于是，他开始寻找将 `Simula-67` 的数据抽象面向对象概念与低级编程语言的高效率相结合的可能性。当时最高效的编程语言是 `C` 语言，它是由美国计算机科学家丹尼斯·里奇在 20 世纪 70 年代初于`贝尔电话实验室`开发的。1979 年加入`贝尔电话实验室计算机科学研究中心`的斯特劳斯特鲁普，开始向 `C` 语言添加面向对象的特性，如类、继承、强类型检查以及许多其他内容，并将其命名为“带类的 `C`”。1983 年，该语言的名称改为 `C++`，这是斯特劳斯特鲁普的同事里克·马西蒂创造的一个词，其中 `++` 的灵感来源于该语言的后置递增运算符。

在接下来的几十年里，面向对象成为主流的编程范式。

### 面向对象思维

有一个非常重要的观点需要我们牢记：即便市面上存在多种支持面向对象概念的编程语言，也绝不能保证使用这些语言的开发者能自动设计出面向对象的软件。尤其是长期使用过程式语言的开发者，往往难以顺利过渡到这种编程范式。面向对象并非一个容易掌握的概念，它要求开发者以全新的视角看待世界。

20 世纪 70 年代初，艾伦·柯蒂斯·凯博士与同事在`施乐帕克研究中心`共同开发了面向对象编程语言 `Smalltalk`，他被公认为“面向对象”术语的奠基人之一。在 2003 年与`柏林自由大学`德国大学讲师斯特凡·拉姆工程师通过电子邮件进行的讨论记录中，凯阐述了他对面向对象的理解：

> *“我将对象视为类似生物细胞或网络中的独立计算机，只能通过消息进行通信（因此消息传递从一开始就存在——我们花了很长时间才找到在编程语言中高效实现消息传递的方法）。(……) 对我而言，`OOP` 仅意味着消息传递、局部状态保持与保护、状态过程的隐藏，以及所有事物的极端迟绑定。”*
> 
> ——艾伦·柯蒂斯·凯博士，美国计算机科学家，2003 年 7 月 23 日 [Ram03]

生物细胞是所有生物体最小的结构和功能单位，常被称为“生命的基本构件”。艾伦·凯以生物学家看待复杂生命体的方式来看待软件。这种视角并不令人意外，因为他拥有数学和分子生物学双学士学位。

艾伦·凯所说的细胞，正是我们在面向对象中称之为“对象”的概念。对象可被视为具有结构和行为的“事物”。生物细胞有包裹自身的细胞膜，这一特性同样适用于面向对象中的对象：对象应当被良好封装，仅通过明确定义的接口提供服务。

此外，艾伦·凯强调“消息传递”在面向对象中对他而言具有核心地位。但他并未明确定义其具体含义：在对象上调用名为 `foo()` 的方法，是否等同于向该对象发送名为“foo”的消息？或者艾伦·凯心中设想的是类似 `CORBA`（通用对象请求代理架构）等技术的消息传递基础设施？凯博士同时也是数学家，因此他可能指的是名为 `Actor 模型` 的著名消息传递数学模型——该模型在并发计算中非常流行。

无论艾伦·凯在谈论消息传递时具体指什么，我认为这种观点都很有趣，并且大体上适用于在抽象层面解释面向对象程序的典型结构。但凯先生的阐述显然不足以回答以下重要问题：

*   如何发现并构建这些“细胞”（对象）？
*   如何设计这些细胞的公开接口？
*   如何控制谁可以与谁通信（依赖关系）？

面向对象（`OO`）首先是一种思维方式，而非所用语言的问题。它同样可能被滥用或误用。

我见过许多用 `C++` 或 `Java` 等纯面向对象语言编写的程序，虽然使用了类，但这些类仅仅构成了包裹过程式程序的大型命名空间。说得略带讽刺些：显然，几乎任何编程语言都能写出类似 `Fortran` 的程序。另一方面，每个内化了面向对象思维的开发者，即使使用 `ANSI-C`、汇编语言或 `Shell` 脚本，也能设计出具有面向对象架构的软件。

### 优秀类设计原则

在面向对象语言中，形成前述模块的广泛且著名的机制是类的概念。`类`被视为封装的软件模块，它将结构特征（属性、数据成员、字段）和行为特征（成员函数、方法、操作）结合成一个内聚单元。

在 `C++` 等具备面向对象特性的编程语言中，类是比函数更高一级的结构化概念。它们常被描述为对象（实例）的蓝图。这足以让我们进一步探究类的概念。在本节中，我将给出在 `C++` 中设计和编写优秀类的几个重要提示。

## 保持类的小型化

在我作为软件开发者的职业生涯中，我见过许多非常庞大的类。数千行代码的类并不罕见。仔细观察后，我发现这些庞大的类通常只是被用作某种过程式程序的命名空间，而它们的开发者通常并不理解面向对象思想。

我认为，这类庞大类的问题显而易见。如果一个类包含数千行代码，它们将难以理解，其可维护性和可测试性通常也很差，更不用说可复用性了。而且，根据多项研究，庞大的类通常包含更多的缺陷。当然，它们通常也总是违反单一职责原则（SRP）。

### 上帝类反模式

在许多系统中，存在一些异常庞大的类，它们拥有众多属性和数百个操作。这些类的名称通常以“…Controller”、“…Manager”或“…Helpers”结尾。开发者们常常辩称，系统中必须有一个中央实例来掌控全局并协调一切。这种思维方式的结果就是产生了这些内聚性极差的巨型类（参见第 3 章关于强内聚性的章节）。它们就像一家提供琳琅满目商品的便利店。

这样的类被称为`上帝类`、`上帝对象`，有时也被称为`大泥球`（`The Blob` 是 1958 年一部美国恐怖/科幻电影，讲述了一个吞噬村民的外星变形虫的故事）。这是一种所谓的`反模式`，是糟糕设计的代名词。上帝类是一头难以驯服的野兽，维护起来令人恐惧，难以理解，不可测试，容易出错，并且与其他类有大量的依赖关系。在系统的生命周期中，这类类会变得越来越大，从而使问题更加恶化。

一个已被证明对函数规模有效的良好准则（参见第 4 章“让它们保持短小”一节），似乎对于类的规模也是很好的建议：`类应该保持短小！`

如果短小是类设计的一个目标，那么紧接着的问题就是：多短才算合适？

对于函数，我在第 4 章给出了一个代码行数的参考值。那么，是否有可能为类定义一个被认为是良好或合适的代码行数呢？

在《ThoughtWorks 文集》[Thought08]中，Jeff Bay 贡献了一篇题为“对象健美操：迈向更好软件设计的 9 个步骤”的文章，其中建议单个类的代码行数不应超过 50 行。

对于许多开发者来说，大约 50 行的上限似乎是不可接受的。他们似乎对创建类有一种莫名的抵触情绪。他们常常这样争辩：“不超过 50 行？那会导致产生大量只有少数成员和函数的微小类。”然后，他们肯定会举出一个无法分解成如此小规模的类的例子。

我坚信这些开发者完全错了。我非常确信，每个软件系统都可以被分解成如此小的基本构建块。

是的，如果类要变得短小，类的数量就会增多。但这正是面向对象！在面向对象的软件开发中，类与函数或变量一样，是一种同样自然的语言元素。换句话说，不要害怕创建短小的类。短小的类更易于使用、理解和测试。

尽管如此，这引出了一个根本性问题：为代码行数设定一个上限，从根本上说是一种正确的方法吗？我认为代码行数（LOC）这个度量指标可以作为一个有用的指示器。过多的代码行数是一个坏味道。你可以仔细审视那些超过 50 行的类。但并非代码行数多就一定有问题。一个更好的标准是类的职责数量。遵循单一职责原则的类通常都很短小，依赖关系也少。它们清晰、易于理解，并且易于测试。

职责是比类的代码行数好得多的标准。可能存在一些类有 100 行、200 行甚至 500 行代码，但只要这些类没有违反单一职责原则，这完全是可以接受的。尽管如此，较高的代码行数可以作为一个指示器。它是一个线索，提示：“你应该看看这些类！也许一切正常，但它们之所以这么大，可能是因为承担了过多的职责。”

## 开闭原则（OCP）

> “所有系统在其生命周期中都会发生变化。在开发预期寿命超过第一版的系统时，必须牢记这一点。”
> ——伊瓦尔·雅各布森，瑞典计算机科学家，1992 年

另一个适用于任何类型软件单元（尤其是类设计）的重要指导原则是`开闭原则`（`OCP`）。它指出，软件实体（模块、类、函数等）应该对扩展开放，但对修改关闭。

一个简单的事实是，软件系统会随着时间推移而演变。必须不断满足新的需求，并且必须根据客户需求或技术进步来修改现有需求。这些扩展不仅应该以优雅的方式和尽可能少的努力来完成，尤其应该以不需要修改现有代码的方式来进行。如果任何新需求都导致软件中现有且经过良好测试的部分发生一连串的更改和调整，那将是灾难性的。

在面向对象中支持这一原则的一种方式是`继承`的概念（我们将在下一节讨论另一种方式）。通过继承，可以在不修改类的情况下向该类添加新功能。此外，还有许多支持开闭原则的面向对象设计模式，例如策略模式或装饰器模式（参见关于设计模式的第 9 章）。

在第 3 章关于松散耦合的章节中，我们讨论了一种很好地支持开闭原则的设计（参见图 3-6）。在那里，我们通过一个接口将开关和灯解耦。通过这一步，该设计对修改是封闭的，但对扩展却是令人愉快地开放的。我们可以轻松地添加更多可开关的设备，并且无需改动 `Switch` 和 `Lamp` 类或 `Switchable` 接口。而且，你可以很容易地想象到，这种设计的另一个优点是，它非常容易为测试目的提供测试替身（例如，模拟对象）（参见第 2 章关于测试替身的章节）。

但是，接口（在 C++ 中，接口不过是作为类型层次结构基类型的抽象类）是支持开闭原则的唯一方式吗？

## 类型擦除技术简要对比

> “继承是邪恶的基类。”
> ——肖恩·帕伦特，GoingNative 2013

2020 年 1 月，我参加了在慕尼黑举办的 OOP 大会，这是德语区乃至全球最著名的软件开发会议之一。一天晚上，我在酒店与 ISO C++ 标准化委员会成员、开创性著作《面向模式的软件架构》的合著者彼得·佐默拉德共进晚餐。当我们谈到《Clean C++》第一版时，他给了我一个有趣的反馈：“虚函数太多了。”

因此，我认为是时候讨论一下继承和动态多态了——它们的优点、缺点以及替代方案。

当开发者被问及面向对象的核心概念和杀手锏特性时，他们常常会提到动态多态。多态（Polymorphism）是一个复合词，由希腊语前缀“poly-”（意为“多”）和后缀“-morph”（意为“形式”或“形状”）组成，指的是为不同类型的实体提供单一接口。事实上，动态多态只是 C++ 中一个更通用概念——`类型擦除`——的特殊形式。

### 类型擦除

C++ 的`类型擦除`是一组技术，它为各种底层类型提供通用接口，同时向客户端代码隐藏底层类型信息。换句话说，客户端代码不知道具体类型，它只知道并使用某种抽象接口。因此，这也是第 3 章中信息隐藏原则的一种应用，同时也使代码更加符合开闭原则。

请注意，C++ 中的类型擦除与 Java 中同名概念不同。

换句话说，引入面向对象风格的类型层次结构，以抽象基类作为所有派生类的单一接口，只是实现类型擦除的一种方式。它并非在所有情况下都是最佳解决方案，因为它有一些缺点，例如，虽然大多数情况下对性能影响很小，但仍存在一些不利因素。软件必须满足的质量要求以及执行环境的限制，在这里起着非常重要的作用。在性能要求极高或内存有限的苛刻环境中（例如嵌入式软件开发中有时会遇到的情况），基于面向对象的方法可能会很快出现问题。另一个缺点是，我们被迫主要通过指针或引用来使用它们，并且必须自行管理资源（内存分配和释放）。

这正是彼得·佐默拉德在上述批评观点中所指的“虚函数太多了”。但 C++ 中还有哪些其他形式的类型擦除呢？

C 语言有一种原始的类型擦除形式，即使用 `void` 指针（`void*`）。一个例子是 C 标准库函数 `qsort`，它使用著名的快速排序算法对给定数组进行排序（尽管 C 标准并未要求其必须实现为快速排序）：

```
void qsort(void* base, size_t nitems, size_t size,
int(*comparator)(const void*, const void*));
```

`qsort()` 的最后一个参数是比较两个元素的函数。其思想是提供高度的灵活性，使得 `qsort()` 可用于任何给定类型，并支持用户自定义的排序标准。如你所见，这两个元素由两个不安全的 `void` 指针表示。

即使这是类型擦除的另一种形式，在现代 C++ 程序中当然也不应再使用 C 标准库的函数；请记住第 4 章中“关于 C++ 项目中的旧式 C 风格”一节。

实现类型擦除的一种更安全的方法是使用 C++ 模板。

- `std::function` 类模板（自 C++11 起；头文件 `<functional>`）是一个通用的多态函数包装器，它为具有指定调用签名的函数、函数对象或 lambda 表达式提供统一接口。我们将在第 7 章关于函数式编程的内容中更详细地讨论这个模板。

- `std::variant` 类模板（自 C++17 起；头文件 `<variant>`）表示一种类型安全的联合体。`std::variant` 的实例可以保存由其模板参数指定的类型之一的值。例如，`std::variant<int, double>` 可以保存一个整数值或一个双精度浮点数值（在极少数出错的情况下，它也可以不保存任何值）。

- 算法库（`<algorithm>` 头文件）为各种目的定义了众多灵活的函数模板（参见第 5 章中“善用 `<algorithm>`”一节）。例如，前面讨论的旧式 C 函数 `qsort()` 有一个类型安全的替代品：`std::sort()`。这个函数模板适用于所有数据类型和不同的数据容器，例如旧的 C 风格数组。此外，它比 C 的 `qsort()` 更快，因为 C++ 编译器可以优化模板化代码。

除了 C++ 标准库提供的这些可能性之外，开发者当然也可以使用模板来实现类型擦除。让我们考虑清单 6-1 和 6-2 中面向对象动态多态的示例。

```cpp
#include "Fruits.h"
#include <memory>
#include <vector>
using Fruits = std::vector<std::shared_ptr<Fruit>>;
int main() {
FruitPointer fruit1 = std::make_shared<Apple>();
FruitPointer fruit2 = std::make_shared<Peach>();
Fruits fruits{ fruit1, fruit2 };
for (const auto& fruit : fruits) {
std::cout << fruit->getTypeOfInstanceAsString() << ", ";
}
std::cout << std::endl;
return 0;
}
清单 6-2
通过抽象基类使用的具体实例
```

```cpp
#include <memory>
#include <string>
class Fruit {
public:
virtual ~Fruit() = default;
virtual std::string getTypeOfInstanceAsString() const = 0;
};
class Apple final : public Fruit {
std::string getTypeOfInstanceAsString() const override {
return "class Apple";
}
};
class Peach final : public Fruit {
std::string getTypeOfInstanceAsString() const override {
return "class Peach";
}
};
using FruitPointer = std::shared_ptr<Fruit>;
清单 6-1
一个简单的类层次结构
```

这种面向对象风格的类型擦除是类型安全、简单且直接的，但具有动态多态已知的小缺点：每次在虚函数表中查找都会消耗微小的运行时性能。我认为在大多数应用程序中，这个缺点无关紧要（记住第 3 章中的“谨慎优化”），但在某些时间关键的环境中，它可能是一个问题。此外，继承是最强的紧耦合形式之一；它是白盒复用，因为派生类知道它们的基类及其实现。

现在让我们讨论一种使用 C++ 模板的替代实现：`擦除惯用法`，也称为“鸭子类型”。

### 鸭子类型

美国作家兼诗人詹姆斯·惠特科姆·莱利（1849 – 1916）据称创造了这句话：“当我看到一只鸟走路像鸭子、游泳像鸭子、叫声像鸭子时，我就称那只鸟为鸭子。”

所谓的“鸭子测试”是一种溯因推理形式。该测试表明，人们可以通过研究未知主体的行为或习惯特征来识别它。在面向对象编程中，这一原则用于通过对象的行为特征（即对象所具有的功能）来指定事物或对象的类型。

让我们先看看两个简单的类 `Apple` 和 `Peach`，它们现在不再有共同的基类。参见清单 6-3。

```cpp
#include <string>
class Apple {
public:
std::string getTypeOfInstanceAsString() const {
return "class Apple";
}
};
class Peach {
public:
std::string getTypeOfInstanceAsString() const {
return "class Peach";
}
};
清单 6-3
没有公共基类（如 Fruit）的 Apple 和 Peach 类
```

为了让客户端能够调用 `getTypeOfInstanceAsString()` 方法，而无需知道它是 `Apple` 还是 `Peach` 的实例，我们需要清单 6-4 中的类模板。

```cpp
#include <memory>
#include <string>
#include <concepts>
template <typename T>
concept ClassWithConstCallableMethod = requires (const Class& c) {
{ c.getTypeOfInstanceAsString() } -> std::same_as<std::string>;
};
class PolymorphicObjectWrapper {
public:
template <ClassWithConstCallableMethod T>
PolymorphicObjectWrapper(const T& obj) :
wrappedObject_(std::make_shared<ObjectModel<T>>(obj)) {}
std::string getTypeOfInstanceAsString() const {
return wrappedObject_->getTypeOfInstanceAsString();
}
private:
struct ObjectConcept {
virtual ~ObjectConcept() = default;
virtual std::string getTypeOfInstanceAsString() const = 0;
};
template <typename T>
struct ObjectModel final : ObjectConcept {
ObjectModel(const T& obj) : object_(obj) {}
std::string getTypeOfInstanceAsString() const override {
return object_.getTypeOfInstanceAsString();
}
private:
T object_;
};
std::shared_ptr<ObjectConcept> wrappedObject_;
};
清单 6-4
用于实现类型擦除的 PolymorphicObjectWrapper 类
```

`PolymorphicObjectWrapper` 类有一个名为 `wrappedObject_` 的智能指针，其类型由内部接口或抽象类 `ObjectConcept` 定义。内部类模板 `ObjectModel<T>` 实现了该接口。`ObjectModel<T>` 的具体实现（例如 `ObjectModel<Apple>` 或 `ObjectModel<Peach>`）通过抽象类 `ObjectConcept` 进行访问。`PolymorphicObjectWrapper` 类将对 `getTypeOfInstanceAsString()` 方法的调用转发给其 `ObjectConcept` 接口，该接口由具体的 `ObjectModel<T>` 子类重写。该子类最终在底层类型上调用 `getTypeOfInstanceAsString()`。为此，模板参数 `T` 所使用的所有具体类型都必须满足接口约定，即它们必须具有与内部接口 `ObjectConcept` 声明的公共方法相匹配的公共方法。我们通过定义一个名为 `ClassWithConstCallableMethod` 的 C++ 概念来确保满足这一要求（参见第 5 章关于概念的章节）。请参见清单 6-5。

```cpp
#include "Fruits.h"
#include "PolymorphicObjectWrapper.h"
#include <iostream>
#include <vector>
using Fruits = std::vector<PolymorphicObjectWrapper>;
int main() {
Fruits fruits{ Apple(), Peach() };
for (const auto& fruit : fruits) {
std::cout << fruit.getTypeOfInstanceAsString() << ", ";
}
std::cout << std::endl;
return 0;
}
清单 6-5
PolymorphicObjectWrapper 的示例用法
```

`stdout` 的输出，无论是清单 6-2 中的面向对象变体，还是清单 6-5 中使用类型擦除惯用法的实现，都是相同的：

```
class Apple, class Peach,
```

基于模板的解决方案的优势在于，类型不需要公共基类，并且仍然是类型安全的。该模板适用于所有具有其期望的公共接口的数据类型。其缺点是，与使用动态多态的更简单实现相比，类型擦除惯用法的复杂度显著更高。另一个缺点是，在对象构造期间存在性能问题，因为创建的对象必须复制到 `ObjectModel` 中，从而导致额外的复制构造函数调用。

## 里氏替换原则（LSP）

> “基本上，里氏替换原则指出，你不能通过给狗添加四条假腿来创造一只章鱼。”
> ——马里奥·福斯科（@mariofusco），2013 年 9 月 15 日，Twitter

继承和多态这些面向对象的关键概念乍看之下似乎相对简单。继承是一种分类学概念，应用于构建类型的特化层次结构，即子类型派生自更通用的类型。多态通常意味着，提供一个单一接口作为对不同类型对象的访问途径，正如上一节关于类型擦除的讨论所述。

到目前为止，一切顺利。但有时你会遇到子类型不想融入类型层次结构的情况。让我们讨论一个非常流行的例子，它经常被用来说明这个问题。

# 正方形-矩形困境

假设我们正在开发一个类库，其中包含用于在画布上绘制的基本形状类型，例如`Circle`（圆形）、`Rectangle`（矩形）、`Triangle`（三角形）和`TextLabel`（文本标签）。用 UML 类图来可视化，这个类库可能如图 6-2 所示。

![../images/429836_2_En_6_Chapter/429836_2_En_6_Fig2_HTML.jpg](img/429836_2_En_6_Fig2_HTML.jpg)

图 6-2 不同形状的类库

抽象基类`Shape`拥有所有具体形状共有的属性和操作。例如，所有形状在画布上从一个位置移动到另一个位置的方式是相同的。然而，`Shape`无法知道具体形状如何显示（绘制）或隐藏（擦除）。因此，这些操作是抽象的，也就是说，它们无法在`Shape`中（完全）实现。

在 `C++` 中，抽象类`Shape`（以及`Shape`所需的`Point`类）的实现可能如代码清单 6-6 所示。

```cpp
class Point final {
public:
    Point() = default;
    Point(const unsigned int initialX, const unsigned int initialY) :
        x { initialX }, y { initialY } { }
    void setCoordinates(const unsigned int newX, const unsigned int newY) {
        x = newX;
        y = newY;
    }
    // ...此处更多成员函数...
private:
    unsigned int x { 0 };
    unsigned int y { 0 };
};

class Shape {
public:
    Shape() = default;
    virtual ~Shape() = default;
    void moveTo(const Point& newCenterPoint) {
        hide();
        centerPoint = newCenterPoint;
        show();
    }
    virtual void show() = 0;
    virtual void hide() = 0;
    // ...
private:
    Point centerPoint;
    bool isVisible{ true };
};

void Shape::show() {
    isVisible = true;
}
void Shape::hide() {
    isVisible = false;
}
```

代码清单 6-6 `Point` 和 `Shape` 类

### `final` 说明符 [`C++11`]

`final` 说明符自 `C++11` 起可用，有两种使用方式。

一方面，你可以使用此说明符来防止派生类重写特定的虚成员函数，如下例所示：

```cpp
class AbstractBaseClass {
public:
    virtual void doSomething() = 0;
};

class Derived1 : public AbstractBaseClass {
public:
    void doSomething() override final {
        //...
    }
};

class Derived2 : public Derived1 {
public:
    void doSomething() override { // 会导致编译器错误！
        //...
    }
};
```

此外，你还可以将整个类标记为`final`，就像我们形状库中的`Point`类一样。这确保了开发者不能将此类用作继承的基类。

```cpp
class NotDerivable final {
    // ...
};
```

在形状库的所有具体类中，我们以其中一个为例进行说明，即`Rectangle`（矩形）。参见代码清单 6-7。

```cpp
class Rectangle : public Shape {
public:
    Rectangle() = default;
    Rectangle(const unsigned int initialWidth, const unsigned int initialHeight) :
        width { initialWidth }, height { initialHeight } { }
    void show() override {
        Shape::show();
        // ...此处为显示矩形的代码...
    }
    void hide() override {
        Shape::hide();
        // ...此处为隐藏矩形的代码...
    }
    void setWidth(const unsigned int newWidth) {
        width = newWidth;
    }
    void setHeight(const unsigned int newHeight) {
        height = newHeight;
    }
    void setEdges(const unsigned int newWidth, const unsigned int newHeight) {
        width = newWidth;
        height = newHeight;
    }
    // ...
private:
    unsigned int width{ 2 };
    unsigned int height{ 1 };
};
```

代码清单 6-7 `Rectangle` 类的重要部分

客户端代码希望以类似的方式使用所有形状，无论它面对的是哪个特定实例（`Rectangle`、`Circle`等）。例如，所有形状应一次性显示在画布上，这可以通过以下代码实现：

```cpp
#include "Shapes.h" // Circle, Rectangle, 等
#include <memory>
#include <vector>

using ShapePtr = std::shared_ptr<Shape>;
using ShapeCollection = std::vector<ShapePtr>;

void showAllShapes(const ShapeCollection& shapes) {
    for (auto& shape : shapes) {
        shape->show();
    }
}

int main() {
    ShapeCollection shapes;
    shapes.push_back(std::make_shared<Circle>());
    shapes.push_back(std::make_shared<Rectangle>());
    shapes.push_back(std::make_shared<Triangle>());
    // ...等等...
    showAllShapes(shapes);
    return 0;
}
```

现在假设用户对我们的库提出了一个新需求：**他们想要一个正方形！**

可能每个人都会立刻想起学校里的几何课。那时你的老师可能说过，正方形是一种特殊的矩形，其四条边长度相等。因此，一个显而易见的初步解决方案似乎是，我们从`Rectangle`派生出一个名为`Square`的新类，如图 6-3 所示。

![../images/429836_2_En_6_Chapter/429836_2_En_6_Fig3_HTML.jpg](img/429836_2_En_6_Fig3_HTML.jpg)

图 6-3 从矩形类派生正方形是个好主意吗？

乍一看，这似乎是一个可行的解决方案。`Square`继承了`Rectangle`的接口和实现。这有利于避免代码重复（参见第 3 章讨论的 `DRY` 原则），因为`Square`可以轻松重用`Rectangle`中实现的行为。

正方形只需满足一个额外的简单要求，该要求在 `UML` 图中以`Square`类的约束形式表示：`{width = height}`。这个约束意味着`Square`类型的实例在任何情况下都确保其边长始终相等。

因此，我们首先通过从`Rectangle`派生来实现`Square`：

```cpp
class Square : public Rectangle {
public:
    //...
};
```

**但实际上，这并不是一个好的解决方案！**

请注意，`Square`继承了`Rectangle`的所有操作。这意味着我们可以对`Square`的实例执行以下操作：

```cpp
Square square;
square.setHeight(10);      // 呃...只改变正方形的高度？！
square.setEdges(10, 20);   // 哎呀！
```

首先，`Square`的用户看到它提供了一个带有两个参数的设置器会感到非常困惑（请记住第 3 章中的最小惊奇原则）。他们会想：为什么有两个参数？哪个参数用于设置所有边的长度？我必须将两个参数设为相同的值吗？如果我不这样做会发生什么？

当我们执行以下操作时，情况甚至更加严重：

```cpp
std::unique_ptr<Rectangle> rectangle = std::make_unique<Square>();
// ...在代码的其他地方...
rectangle->setEdges(10, 20);
```

在这种情况下，客户端代码使用了一个有意义的设置器。矩形的两条边可以独立操作。这并不令人惊讶；这完全符合预期。然而，结果可能很奇怪。`Square`类型的实例在这样的调用之后实际上将不再是正方形，因为它有两个不同的边长。因此，我们再次违反了最小惊奇原则，而且更糟糕的是：我们违反了`Square`的类不变量。

然而，有人可能会争辩说，我们可以在`Rectangle`类中将`setEdges()`、`setWidth()`和`setHeight()`声明为`virtual`，并在`Square`类中用另一种实现重写这些成员函数，该实现在未经授权使用时抛出异常。此外，我们在`Square`类中提供了一个名为`setEdge()`的新成员函数作为替代，如代码清单 6-8 所示。

```cpp
#include <stdexcept>

// ...
class IllegalOperationCall : public std::logic_error {
public:
    explicit IllegalOperationCall(std::string_view message) : logic_error(message) { }
};

class Square : public Rectangle {
public:
    Square() : Rectangle { 2, 2 } { }
    explicit Square(const unsigned int edgeLength) :
        Rectangle { edgeLength, edgeLength } { }

    void setEdges([[maybe_unused]] const unsigned int newWidth,
                  [[maybe_unused]] const unsigned int newHeight) override {
        throw IllegalOperationCall { ILLEGAL_OPERATION_MSG };
    }
    virtual void setWidth([[maybe_unused]] const unsigned int newWidth) override {
        throw IllegalOperationCall { ILLEGAL_OPERATION_MSG };
    }
    virtual void setHeight([[maybe_unused]] const unsigned int newHeight) override {
        throw IllegalOperationCall { ILLEGAL_OPERATION_MSG };
    }

    void setEdgeLength(const unsigned int length) {
        Rectangle::setEdges(length, length);
    }
private:
    static constexpr char* const ILLEGAL_OPERATION_MSG {
        "Unsolicited call of a prohibited operation on an instance of class Square!" };
};
```

清单 6-8 一个糟糕的 `Square` 实现，试图“抹除”不想要的继承特性

好吧，我认为很明显，这将是一个非常糟糕的设计。它违反了面向对象的一个基本原则：派生类不得删除基类的继承属性。这绝对不是我们问题的解决方案。首先，如果我们想将`Square`的实例用作`Rectangle`，新的 setter 方法`setEdge()`将不可见。此外，所有其他 setter 方法在被调用时都会抛出异常。这实在太糟糕了！它破坏了面向对象的设计。

那么，这里的根本问题是什么？为什么从`Rectangle`派生`Square`类这种看似合理的做法会引发如此多的困难？

解释如下：从`Rectangle`派生`Square`违反了面向对象软件设计中的一个重要原则——**里氏替换原则**（`LSP`）！

美国计算机科学家、*麻省理工学院*（`MIT`）教授芭芭拉·利斯科夫，与 2013 年前担任*卡内基梅隆大学*计算机科学教授的珍妮特·温，在 1994 年的一篇论文中阐述了该原则，内容如下：

> *“设 `q(x)` 是关于类型 `T` 的对象 `x` 可证明的一个性质。那么对于类型 `S` 的对象 `y`，`q(y)` 也应该是可证明的，其中 `S` 是 `T` 的一个子类型。”*
> ——芭芭拉·利斯科夫，珍妮特·温 [`Liskov94`]

嗯，这未必是一个适合日常使用的定义。一个适合日常使用的定义是：派生类必须完全满足其基类的契约，以便使用以该基类类型化的指针或引用的客户端，可以在不了解派生类的情况下使用其实例。

事实上，这意味着以下几点：派生类型必须能够完全替代其基类型。在我们的示例中，这是不可能的。`Square`类型的实例无法替代`Rectangle`。原因在于`Square`会强制执行的约束`{width = height}`（即所谓的类不变式），而`Rectangle`无法满足该约束。

里氏替换原则对类型和类层次结构规定了以下规则：

*   基类的前置条件（参见第 5 章关于前置条件的“预防胜于补救”一节）不能在派生子类中被加强。
*   基类的后置条件（参见第 5 章“预防胜于补救”一节）不能在派生子类中被削弱。
*   基类的所有不变式不得被派生子类更改或违反。
*   历史约束（也称为“历史规则”）：类实例的内部状态只能通过其公共接口（即通过公共方法调用，即封装）来更改。当然，由此类新派生的类原则上可以引入新的公共方法。然而，历史约束指出，派生类中这些新引入的方法不得以基类禁止的方式修改其实例的状态。换句话说，派生类绝不应忽略基类施加的约束，因为这会破坏任何依赖这些约束的客户端代码。例如，如果基类被设计为不可变对象的蓝图（参见第 9 章关于不可变类的内容），则派生类不应借助新引入的成员函数来破坏这种不可变性。顺便提一下，这也是不可变类应声明为 `final` 的原因！

在图 6-2 的类图中，泛化关系（`Square` 和 `Rectangle` 之间的箭头）通常被解释为“……是一种……”：`Square` 是一种 `Rectangle`。但这可能会产生误导。在数学中，可以说正方形是一种特殊的矩形，但在编程中并非如此！

为了解决这个问题，客户端必须知道它们正在处理的具体类型。一些开发者现在可能会说：“没问题，这可以通过使用*运行时类型信息*（`RTTI`）来实现。”参见清单 6-9。

### 运行时类型信息（`RTTI`）

术语*运行时类型信息*（有时也称为*运行时类型识别*）指的是一种 `C++` 机制，用于在运行时访问对象数据类型的信息。`RTTI` 背后的通用概念称为*类型内省*，在其他编程语言（如 `Java`）中也可用。

在 `C++` 中，`typeid` 运算符（定义在 `<typeinfo>` 头文件中）和 `dynamic_cast<T>`（参见第 4 章关于 `C++` 类型转换的部分）属于 `RTTI`。例如，要在运行时确定对象的类，可以编写：

```cpp
const std::type_info& typeInformationAboutObject = typeid(instance);
```

类型为 `std::type_info`（也定义在 `<typeinfo>` 头文件中）的 `const` 引用现在保存了对象类的信息，例如类的名称。自 `C++11` 起，还可以获取哈希码（`std::type_info::hash_code()`），该哈希码对于引用相同类型的 `std::type_info` 对象是相同的。

重要的是要知道，`RTTI` 仅对多态类可用，即那些直接或通过继承至少拥有一个虚函数的类。此外，在某些编译器上，`RTTI` 可以启用或禁用。例如，使用 `gcc`（`GNU` 编译器套件）时，可以通过 `-fno-rtti` 选项禁用 `RTTI`。

```cpp
using ShapePtr = std::shared_ptr<Shape>;
using ShapeCollection = std::vector<ShapePtr>;
//...
void resizeAllShapes(const ShapeCollection& shapes) {
    try {
        for (const auto& shape : shapes) {
            const auto rawPointerToShape = shape.get();
            if (typeid(*rawPointerToShape) == typeid(Rectangle)) {
                Rectangle* rectangle = dynamic_cast<Rectangle*>(rawPointerToShape);
                rectangle->setEdges(10, 20);
                // 在此处执行更多特定于 Rectangle 的操作...
            } else if (typeid(*rawPointerToShape) == typeid(Square)) {
                Square* square = dynamic_cast<Square*>(rawPointerToShape);
                square->setEdge(10);
            } else {
                // ...
            }
        }
    } catch (const std::bad_typeid& ex) {
        // 尝试对 NULL 指针进行 typeid 操作！
    }
}
```

清单 6-9 另一个“技巧”：在运行时使用 `RTTI` 区分不同类型的形状

不要这样做！这不能也不应该成为合适的解决方案，尤其是在一个干净、现代的 `C++` 程序中。面向对象的许多优点，例如动态多态性，都会被抵消。

### 警告

每当你在程序中被迫使用 `RTTI` 来区分不同类型时，这便是一个明显的“设计坏味道”，即面向对象软件设计不良的显著标志！

此外，我们的代码会被糟糕的 `if-else` 结构严重污染，可读性也会一落千丈。更糟糕的是，`try-catch` 结构也清楚地表明某些地方可能会出错。

但我们能做什么呢？

首先，我们应该重新仔细审视一下正方形究竟是什么。

从纯数学的角度来看，正方形可以被视为边长相等的矩形。到目前为止，一切顺利。但这个定义不能直接移植到面向对象的类型层次结构中。**正方形不是矩形的子类型！**

相反，正方形形状仅仅是矩形的一种特殊状态。如果矩形的边长相等（这仅仅是矩形的一种状态），我们在自然语言中通常会给这种特殊的矩形一个特殊的名称：我们称之为正方形！

这意味着我们只需要向`Rectangle`类添加一个检查方法（`inspector method`）来查询其状态，从而可以放弃显式的`Square`类。根据 `KISS` 原则（参见第 3 章），这个解决方案可能完全足以满足新需求。此外，我们可以为客户提供一个便捷的设置方法（`setter method`），以便同时设置两条边的长度。参见代码清单 6-10。

```cpp
class Rectangle : public Shape {
public:
    // ...
    void setEdgesToEqualLength(const unsigned int newLength) {
        setEdges(newLength, newLength);
    }
    bool isSquare() const {
        return width == height;
    }
    //...
};
```

代码清单 6-10 一个无需显式 `Square` 类的简单解决方案

## 优先使用组合而非继承

但如果有人坚持要求一个显式的 `Square` 类，我们该怎么办？好吧，如果是这种情况，我们绝不应该从 `Rectangle` 继承，而应该从 `Shape` 类继承，如图 6-4 所示。为了不违反 DRY 原则，我们在 `Square` 的内部实现中使用一个 `Rectangle` 类的实例。

![图 6-4: Square 使用并委托给一个内嵌的 Rectangle 实例](img/429836_2_En_6_Fig4_HTML.jpg)

用源代码表示，这个 `Square` 类的实现将如代码清单 6-11 所示。

```cpp
class Square : public Shape {
public:
    Square() {
        impl.setEdges(2, 2);
    }
    explicit Square(const unsigned int edgeLength) {
        impl.setEdges(edgeLength, edgeLength);
    }
    void setEdgeLength(const unsigned int length) {
        impl.setEdges(length, length);
    }
    virtual void moveTo(const Point& newCenterPoint) override {
        impl.moveTo(newCenterPoint);
    }
    virtual void show() override {
        impl.show();
    }
    virtual void hide() override {
        impl.hide();
    }
private:
    Rectangle impl;
};
```

代码清单 6-11 `Square` 将所有方法调用委托给一个内嵌的 `Rectangle` 实例

你可能已经注意到 `moveTo()` 方法也被重写了。为此，`moveTo()` 方法也必须在 `Shape` 类中声明为虚函数。我们必须重写它，因为从 `Shape` 继承的 `moveTo()` 操作的是基类 `Shape` 的 `centerPoint`，而不是所使用的内嵌 `Rectangle` 实例。这是此解决方案的一个小缺点：从基类 `Shape` 继承的某些部分处于闲置状态。

显然，使用此解决方案，我们将失去将 `Square` 实例赋值给 `Rectangle` 的可能性：

```cpp
std::unique_ptr<Rectangle> rectangle = std::make_unique<Square>(); // 编译器错误！
```

这种解决面向对象继承问题的原则被称为“优先使用组合而非继承”(`FCoI`)，有时也称为“优先使用委托而非继承”。为了实现功能复用，面向对象编程基本上有两种选择：继承（“白盒复用”）和组合或委托（“黑盒复用”）。有时，将另一种类型视为黑盒（即仅通过其定义良好的公共接口来使用它）比从该类型派生一个子类型更好。通过组合/委托进行复用，比通过继承进行复用更能促进类之间的松散耦合。

### 接口隔离原则（ISP）

我们知道接口是促进类之间松散耦合的一种方式。在前一节关于开闭原则的内容中，你了解到接口是在代码中提供扩展和变化点的一种方式。接口就像一个契约：类可以通过这个契约请求服务，而这些服务可以由其他履行该契约的类提供。

但是，当这些契约变得过于庞大（即接口变得过于宽泛或“臃肿”）时，会出现什么问题呢？最好通过一个例子来展示其后果。请查看代码清单 6-12 中的接口。

```cpp
class Bird {
public:
    virtual ~Bird() = default;
    virtual void fly() = 0;
    virtual void eat() = 0;
    virtual void run() = 0;
    virtual void tweet() = 0;
};
```

代码清单 6-12 一个用于鸟类的接口

这个接口由几种具体的鸟类实现，例如 `Sparrow`（麻雀）。参见代码清单 6-13。

```cpp
class Sparrow : public Bird {
public:
    void fly() override {
        //...
    }
    void eat() override {
        //...
    }
    void run() override {
        //...
    }
    void tweet() override {
        //...
    }
};
```

代码清单 6-13 `Sparrow` 类重写并实现了 `Bird` 的所有纯虚成员函数

到目前为止，一切顺利。现在假设我们有另一种具体的 `Bird`：`Penguin`（企鹅）。参见代码清单 6-14。

```cpp
class Penguin : public Bird {
public:
    void fly() override {
        // ???
    }
    //...
};
```

代码清单 6-14 `Penguin` 类

尽管企鹅无疑是鸟类，但它们不会飞。虽然我们的接口相对较小（只声明了四个简单的成员函数），但显然并非每种鸟类都能提供这些声明的服务。

接口隔离原则（`ISP`）指出，接口不应被实现类不需要的、或无法以有意义的方式实现的成员函数所膨胀。在我们的例子中，`Penguin` 类无法为 `Bird::fly()` 提供有意义的实现，但 `Penguin` 却被强制要求重写该成员函数。

接口隔离原则表明，我们应该将一个“臃肿的接口”分离成更小、高内聚的接口。由此产生的小接口也被称为**角色接口**。参见代码清单 6-15。

```cpp
class Lifeform {
public:
    virtual ~Lifeform() = default;
    virtual void eat() = 0;
    virtual void move() = 0;
};
class Flyable {
public:
    virtual ~Flyable() = default;
    virtual void fly() = 0;
};
class Audible {
public:
    virtual ~Audible() = default;
    virtual void makeSound() = 0;
};
```

代码清单 6-15 三个角色接口，作为宽泛的 `Bird` 接口的更好替代方案

这些小型的角色接口现在可以非常灵活地组合。这意味着实现类只需要为那些它们能够以合理方式实现的声明成员函数提供有意义的功能。参见代码清单 6-16。

```cpp
class Sparrow : public Lifeform, public Flyable, public Audible {
    //...
};
class Penguin : public Lifeform, public Audible {
    //...
};
```

代码清单 6-16 `Sparrow` 和 `Penguin` 类实现了相关的接口

### 无环依赖原则

有时两个类需要“知晓”对方。例如，假设我们正在开发一个网络商店。为了实现某些用例，代表该商店中客户的类必须知道其关联的账户。而对于其他用例，账户需要能够访问其所有者（即客户）则是必要的。

在 `UML` 中，这种相互关系的表示如图 6-5 所示。

![图 6-5: Customer 类与 Account 类之间的关联关系](img/429836_2_En_6_Fig5_HTML.jpg)

这被称为循环依赖。两个类直接或间接地相互依赖。在这个例子中，只涉及两个类。循环依赖也可能发生在多个软件单元之间。

让我们看看图 6-4 中所示的循环依赖如何在 C++ 中实现。

在 C++ 中，清单 6-17 和 6-18 的做法是绝对行不通的。

```cpp
// Account.h
#pragma once
#include "Customer.h"
class Account {
private:
    Customer owner_;
};
```

代码清单 6-18 `Account.h` 文件的内容

```cpp
// Customer.h
#pragma once
#include "Account.h"
class Customer {
    // ...
private:
    Account account_;
};
```

代码清单 6-17 `Customer.h` 文件的内容

我认为问题在这里显而易见。一旦有人使用了 `Account` 或 `Customer` 类，就会在编译时触发连锁反应。例如，`Account` 拥有一个 `Customer` 实例，而该 `Customer` 实例又拥有一个 `Account` 实例，如此循环往复……由于 C++ 编译器的严格处理顺序，这种实现会导致编译错误。

这些编译错误可以通过使用引用或指针结合前向声明来避免。前向声明是指声明一个标识符（例如，一个类型，如类），而不定义该标识符的完整结构。因此，这类类型有时也被称为**不完整类型**。因此，它们只能用于指针或引用，而不能用于实例成员变量，因为编译器对其大小一无所知。参见清单 6-19 和 6-20。

```cpp
// 修改后的 Account
#pragma once
class Customer;
class Account {
public:
    //...
    void setOwner(Customer* customer) {
        owner_ = customer;
    }
    //...
private:
    Customer* owner_;
};
```

代码清单 6-20 修改后的 `Account`，包含前向声明的 `Customer`

```cpp
// 修改后的 Customer
#pragma once
class Account;
class Customer {
public:
    // ...
    void setAccount(Account* account) {
        account_ = account;
    }
    // ...
private:
    Account* account_;
};
```

代码清单 6-19 修改后的 `Customer`，包含前向声明的 `Account`

扪心自问：你对这个解决方案是否感到有些不安？如果是，那是有充分理由的！编译错误消失了，但这种“修复”却带来了糟糕的直觉感受。清单 6-21 展示了这两个类是如何被使用的。

```cpp
#include "Account.h"
#include "Customer.h"
// ...
Account* account = new Account { };
Customer* customer = new Customer { };
account->setOwner(customer);
customer->setAccount(account);
// ...
```

代码清单 6-21 创建 `Customer` 和 `Account` 的实例并循环连接它们

我相信一个严重的问题显而易见：例如，如果 `Account` 的实例被删除，但 `Customer` 的实例仍然存在，会发生什么？那么，`Customer` 的实例将包含一个悬空指针，即指向无人区的指针！使用或解引用这样的指针可能会导致严重问题，例如未定义行为和应用程序崩溃。不要抱太大希望：使用 `std::shared_ptr<T>` 代替普通指针也不是解决方案。相反，这会导致内存泄漏。

前向声明对于某些事情非常有用，但用它来处理循环依赖是一种非常糟糕的做法。这是一种令人不安的变通方法，旨在掩盖根本的设计问题。

问题在于循环依赖本身。这是糟糕的设计。`Customer` 和 `Account` 类无法分离。因此，它们不能彼此独立使用，也无法彼此独立地进行测试。这使得单元测试变得相当困难。

如果我们遇到图 6-6 所示的情况，问题会变得更糟。

![图 6-6: 不同组件中类之间循环依赖的影响](img/429836_2_En_6_Fig6_HTML.jpg)

`Customer` 和 `Account` 类分别位于不同的组件中。也许每个组件中还有更多类，但这两个类存在循环依赖。其后果是，这种循环依赖会在架构层面产生影响。类级别的循环依赖导致了组件级别的循环依赖。`CustomerManagement` 和 `Accounting` 紧密耦合（请回忆第 3 章关于松散耦合的讨论），并且无法独立复用。当然，独立的组件测试也不再可能。架构层面的模块化实际上已被削弱到荒谬的地步。

无环依赖原则指出，组件或类的依赖图不应包含循环。循环依赖是紧密耦合的一种糟糕形式，应不惜一切代价避免。

别担心！**总是**有可能打破循环依赖，下一节将向你展示如何避免或打破它们。

## 依赖倒置原则（DIP）

在上一节中，我们了解到循环依赖是有害的，必须在任何情况下都避免。与许多其他与不必要依赖相关的问题一样，接口（在 C++ 中，接口通过抽象类模拟）的概念在处理此类麻烦时是我们的朋友。

因此，目标应该是打破循环依赖，同时不丢失 `Customer` 类能够访问 `Account` 类以及反之亦然的必要可能性。

第一步是我们不再允许两个类中的任何一个直接访问另一个类。相反，我们只允许通过接口进行访问。基本上，从哪个类（`Customer` 或 `Account`）提取接口并不重要。我决定从 `Customer` 中提取一个名为 `Owner` 的接口。作为示例，`Owner` 接口只声明了一个纯虚成员函数，实现该接口的类必须重写这个函数。参见代码清单 6-22 和 6-23。

```
#pragma once
#include "Owner.h"
#include "Account.h"
class Customer : public Owner {
public:
    void setAccount(AccountPtr account) {
        account_ = account;
    }
    std::string getName() const override {
        // 在此处返回 Customer 的名称...
    }
    // ...
private:
    AccountPtr account_;
    // ...
};
using CustomerPtr = std::shared_ptr;
```
代码清单 6-23
`Customer` 类实现 `Owner` 接口 (`Customer.h`)

```
#pragma once
#include <string>
#include <memory>
class Owner {
public:
    virtual ~Owner() = default;
    virtual std::string getName() const = 0;
};
using OwnerPtr = std::shared_ptr<Owner>;
```
代码清单 6-22
新接口 `Owner` 的示例实现 (`Owner.h`)

可以很容易地看到，`Customer` 类仍然知道它的 `Account`。但是当我们查看 `Account` 类更改后的实现时，它不再依赖于 `Customer`。参见代码清单 6-24。

```
#pragma once
#include "Owner.h"
class Account {
public:
    void setOwner(OwnerPtr owner) {
        owner_ = owner;
    }
    //...
private:
    OwnerPtr owner_;
};
using AccountPtr = std::shared_ptr<Account>;
```
代码清单 6-24
`Account` 类更改后的实现 (`Account.h`)

以 UML 类图的形式表示，更改后的类级别设计如图 6-7 所示。

![../images/429836_2_En_6_Chapter/429836_2_En_6_Fig7_HTML.jpg](img/429836_2_En_6_Fig7_HTML.jpg)

图 6-7
添加接口消除了类级别的循环依赖

太棒了！通过重新设计的第一步，类级别不再存在循环依赖。`Account` 类对 `Customer` 类一无所知。但是，从组件级别来看，情况如何呢？如图 6-8 所示。

![../images/429836_2_En_6_Chapter/429836_2_En_6_Fig8_HTML.jpg](img/429836_2_En_6_Fig8_HTML.jpg)

图 6-8
组件之间的循环依赖仍然存在

不幸的是，组件之间的循环依赖并未被打破。两个关联关系仍然从一个组件中的某个元素指向另一个组件中的某个元素。然而，实现这一目标的步骤非常简单：我们需要将 `Owner` 接口重新定位到另一个组件中，如图 6-9 所示。

![../images/429836_2_En_6_Chapter/429836_2_En_6_Fig9_HTML.jpg](img/429836_2_En_6_Fig9_HTML.jpg)

图 6-9
重新定位接口也解决了架构级别的循环依赖问题

太好了！组件之间的循环依赖已经消失。`Accounting` 组件不再依赖于 `CustomerManagement`，因此模块化的质量得到了显著提升。此外，`Accounting` 组件现在可以独立进行测试。

事实上，两个组件之间的不良依赖并没有被字面意义上地消除。相反，通过引入 `Owner` 接口，我们在类级别增加了一个额外的依赖。**我们真正做的是反转了依赖。**

*依赖倒置原则*（DIP）是一种面向对象的设计原则，用于解耦软件模块。该原则指出，面向对象设计的基础不是具体软件模块的特殊属性。相反，它们的共同特征应该整合到一个共享的抽象（例如，接口）中。罗伯特·C·马丁（Robert C. Martin），又名“鲍勃大叔”，将该原则表述如下：

> “A. 高层模块不应依赖低层模块。两者都应依赖抽象。
>
> B. 抽象不应依赖细节。细节应依赖抽象。”
> ——罗伯特·C·马丁 [Martin03]

**注意**

此引文中的术语“高层模块”和“低层模块”可能会引起误解。它们不一定指代在分层架构中的概念位置。在这种特定情况下，高层模块是需要从另一个模块（即所谓的低层模块）获取外部服务的软件模块。高层模块是调用动作的模块；低层模块是执行动作的模块。在某些情况下，这两类模块也可能位于软件架构的不同层级（例如，层），或者像我们的示例中那样位于不同的组件中。

依赖倒置原则对于被认为是良好面向对象设计的基础至关重要。它通过仅通过抽象（例如，接口）定义提供和所需的外部服务，促进了可重用软件模块的开发。将其一致地应用于我们讨论的案例，我们还需要相应地重新设计 `Customer` 和 `Account` 之间的直接依赖关系，如图 6-10 所示。

![../images/429836_2_En_6_Chapter/429836_2_En_6_Fig10_HTML.jpg](img/429836_2_En_6_Fig10_HTML.jpg)

图 6-10
应用依赖倒置原则

两个组件中的类都仅依赖于抽象。因此，对于 `Accounting` 组件的客户端来说，哪个类需要 `Owner` 接口或提供 `Account` 接口已经不再重要（请回忆第 3 章中关于信息隐藏的章节）。我通过引入一个名为 `AnyClass` 的类来暗示这种情况，该类实现了 `Account` 并使用了 `Owner`。

例如，如果现在需要更改或替换 `Customer` 类，比如因为我们想将 `Accounting` 挂接到测试夹具上进行组件测试，那么无需在 `AnyClass` 类中进行任何更改即可实现。这也适用于相反的情况。

依赖倒置原则允许软件开发人员有目的地设计模块之间的依赖关系，即定义依赖关系的指向方向。你想反转组件之间的依赖关系，即让 `Accounting` 依赖于 `CustomerManagement`？没问题：只需将两个接口从 `Accounting` 重新定位到 `CustomerManagement`，依赖关系就会反转。那些降低代码可维护性和可测试性的不良依赖，可以被优雅地重新设计和减少。

### 不要和陌生人说话（迪米特法则）

你还记得本章前面提到的那辆汽车吗？我将这辆车描述为多个部件的组合，例如车身、发动机、齿轮等等。并且我解释过，这些部件本身又可能由更小的部件组成，以此类推。这就形成了汽车自上而下的层次化分解。当然，一辆车可以有一个想要驾驶它的司机。

用 UML 类图来可视化，汽车分解的一个片段可能如图 6-11 所示。

![../images/429836_2_En_6_Chapter/429836_2_En_6_Fig11_HTML.jpg](img/429836_2_En_6_Fig11_HTML.jpg)

图 6-11
一辆简单汽车的层次化分解

根据第 5 章讨论的单一职责原则，一切看起来都很好，因为每个类都有明确定义的职责。

现在，假设司机想要驾驶这辆车。这可以在 `Driver` 类中实现，如代码清单 6-25 所示。

```
class Driver {
public:
    // ...
    void drive(Car& car) const {
        Engine& engine = car.getEngine();
        FuelPump& fuelPump = engine.getFuelPump();
        fuelPump.pump();
        Ignition& ignition = engine.getIgnition();
        ignition.powerUp();
        Starter& starter = engine.getStarter();
        starter.revolve();
    }
    // ...
};
```
代码清单 6-25
`Driver` 类实现的一个片段

这里的问题是什么？作为汽车的司机，你期望直接访问汽车的发动机、打开燃油泵、启动点火系统、让起动机旋转吗？更进一步说，如果你只是想开车，你甚至关心你的车由这些部件组成吗？！

我很确定你的明确答案是否定的！

现在让我们看看图 6-12，它描绘了 UML 类图中的相关部分，以了解这种实现方式对设计的影响。

![../images/429836_2_En_6_Chapter/429836_2_En_6_Fig12_HTML.jpg](img/429836_2_En_6_Fig12_HTML.jpg)

图 6-12
`Driver` 类的不良依赖关系

从图 6-12 中可以很容易地看出，`Driver` 类有许多尴尬的依赖关系。`Driver` 不仅依赖于 `Engine`，还与 `Engine` 的多个部件存在依赖关系。不难想象，这会导致一些不利的后果。

例如，如果内燃机被电动动力总成取代，会发生什么？电动驱动系统没有燃油泵、点火系统和起动机。因此，后果就是必须修改 `Driver` 类的实现。这违反了开闭原则（参见前文）。此外，所有将 `Car` 和 `Engine` 的内部细节暴露给外部的公共 getter 方法，都违反了信息隐藏原则（参见第 3 章）。

本质上，先前的软件设计违反了*迪米特法则*（LoD），也称为*最少知识原则*。迪米特法则可以被视为一条原则，其大意是“不要和陌生人说话”，或者“只和你的直接邻居交谈”。该原则指出，你应该进行“害羞”的编程，其目标是规范面向对象设计中的通信结构。

迪米特法则规定了以下规则：

*   成员函数允许直接调用其自身类作用域内的其他成员函数。
*   成员函数允许直接调用其类作用域内成员变量的成员函数。
*   如果成员函数有参数，则该成员函数允许直接调用这些参数的成员函数。
*   如果成员函数创建了局部对象，则该成员函数允许调用这些局部对象的成员函数。

如果上述四种成员函数调用中的任何一种返回了一个在结构上比类的直接邻居更远的对象，**则禁止在该对象上调用成员函数。**

#### 为何此规则被称为迪米特法则

该原则的名称源于*迪米特项目*，这是一个关于面向方面软件开发的项目，在这些规则被制定并严格应用。迪米特项目是 20 世纪 80 年代末的一个研究项目，主要关注通过自适应编程使软件更易于维护和扩展。迪米特法则由在该项目中工作的 Ian M. Holland 和 Karl Lieberherr 发现并提出。在希腊神话中，德墨忒尔是宙斯的妹妹，是农业女神。

那么，在我们的例子中，摆脱不良依赖关系的解决方案是什么？很简单，我们应该问问自己，司机真正想做什么？答案很容易：他想启动汽车！参见代码清单 6-26。

```
class Driver {
public:
    // ...
    void drive(Car& car) const {
        car.start();
    }
    // ...
};
```
代码清单 6-26
重构后的 `Driver` 类唯一需要做的就是启动汽车

那么，汽车收到这个启动命令后会做什么呢？也很简单：它将这个方法调用委托给它的发动机。参见代码清单 6-27。

```
class Car {
public:
    // ...
    void start() {
        engine.start();
    }
    // ...
private:
    Engine engine;
};
```
代码清单 6-27
汽车将启动命令委托给它的发动机

最后但同样重要的是，发动机知道如何通过按正确顺序调用其部件（即软件设计中它的直接邻居）上的适当成员函数来执行启动过程。参见代码清单 6-28。

```
class Engine {
public:
    // ...
    void start() {
        fuelPump.pump();
        ignition.powerUp();
        starter.revolve();
    }
    // ...
private:
    FuelPump fuelPump;
    Ignition ignition;
    Starter starter;
};
```
代码清单 6-28
发动机内部触发所有部件启动

这些更改对面向对象设计的积极影响可以在图 6-13 所示的类图中非常清晰地看到。

![../images/429836_2_En_6_Chapter/429836_2_En_6_Fig13_HTML.jpg](img/429836_2_En_6_Fig13_HTML.jpg)

图 6-13
应用迪米特法则后依赖关系减少

司机与汽车部件之间恼人的依赖关系消失了。取而代之的是，司机可以启动汽车，而无需关心汽车的内部结构。`Driver` 类不知道存在 `Engine`、`FuelPump` 等。所有那些向其他类暴露汽车或发动机内部细节的不良公共 getter 函数也都不见了。这也意味着对 `Engine` 及其部件的更改影响范围非常局部，不会导致整个设计产生级联更改。

在设计软件时遵循迪米特法则可以显著减少依赖关系的数量。这导致了松耦合，并促进了信息隐藏原则和开闭原则。与许多其他原则和规则一样，也可能存在一些合理的例外情况，开发者有充分理由可以偏离此原则。

### 避免贫血类

在多个项目中，我见过类似清单 6-29 所示的类。

```
class Customer {
public:
    void setId(const unsigned int id);
    unsigned int getId() const;
    void setForename(std::string_view forename);
    std::string getForename() const;
    void setSurname(std::string_view surname);
    std::string getSurname() const;
    //...此处省略更多 setter/getter...
private:
    unsigned int id;
    std::string forename;
    std::string surname;
    // ...此处省略更多属性...
};
```
清单 6-29
一个没有功能、仅作为数据容器的类

这个领域类代表任意软件系统中的客户，却不包含任何逻辑。逻辑被放在其他地方，即使是那些代表 `Customer` 专属功能（即仅操作 `Customer` 属性）的逻辑也是如此。

这样做的程序员将对象当作一堆数据的袋子。这仅仅是使用数据结构的面向过程编程，与面向对象毫无关系。此外，所有这些 setter/getter 都极其愚蠢，严重违反了信息隐藏原则——实际上，我们完全可以使用简单的 C 结构体（`struct`）来实现。

这类类被称为*贫血类*，应不惜一切代价避免。它们常见于一种被称为*贫血领域模型*的反模式软件设计中，该术语由 Martin Fowler 提出 [Fowler03]。这与面向对象设计的基本理念——将数据与操作这些数据的功能结合成内聚单元——完全背道而驰。

只要不违反迪米特法则，你就应该将逻辑插入（领域）类中，前提是该逻辑操作的是该类的属性，或者仅与该类的直接邻居协作。

## 告诉，不要询问！

*告诉，不要询问*原则与之前讨论的迪米特法则有相似之处。这一原则是对所有那些公开的 `get` 方法的“宣战”，因为这些方法暴露了对象的内部状态。告诉，不要询问也促进了封装并加强了信息隐藏（参见第 3 章）。但首先，这一原则关乎强内聚性。

让我们看一个小例子。假设来自迪米特法则章节的 `Car` 示例中的成员函数 `Engine::start()` 的实现如清单 6-30 所示。

```cpp
class Engine {
public:
// ...
void start() {
if (! fuelPump.isRunning()) {
fuelPump.powerUp();
if (fuelPump.getFuelPressure() < NORMAL_FUEL_PRESSURE) {
fuelPump.setFuelPressure(NORMAL_FUEL_PRESSURE);
}
}
if (! ignition.isPoweredUp()) {
ignition.powerUp();
}
if (! starter.isRotating()) {
starter.revolve();
}
if (engine.hasStarted()) {
starter.openClutchToEngine();
starter.stop();
}
}
// ...
private:
FuelPump fuelPump;
Ignition ignition;
Starter starter;
static const unsigned int NORMAL_FUEL_PRESSURE { 120 };
};
```

清单 6-30
一种可能但不推荐的 `Engine::start()` 成员函数实现

显而易见，`Engine` 类的 `start()` 方法查询了其部件的许多状态并据此做出响应。此外，`Engine` 还检查燃油泵的燃油压力，并在压力过低时进行调整。这也意味着 `Engine` 必须知道正常燃油压力的值。由于大量的 `if` 分支，圈复杂度（参见第 4 章）很高。

告诉，不要询问原则提醒我们：如果一个对象能够自行决定，我们就不应要求该对象暴露其内部状态信息，并在该对象外部决定如何处理。本质上，这一原则提醒我们，在面向对象中，数据与操作这些数据的操作应结合成内聚单元。

如果我们将这一原则应用于该示例，`Engine::start()` 方法只需告诉其部件该做什么，如清单 6-31 所示。

```cpp
class Engine {
public:
// ...
void start() {
fuelPump.pump();
ignition.powerUp();
starter.revolve();
}
// ...
private:
FuelPump fuelPump;
Ignition ignition;
Starter starter;
};
```

清单 6-31
将启动过程的各个阶段委托给引擎的负责部件

这些部件可以自行决定如何执行该命令，因为它们拥有相关的知识。例如，`FuelPump` 可以执行所有建立燃油压力所需的工作，如清单 6-32 所示。

```cpp
class FuelPump {
public:
// ...
void pump() {
if (! isRunning) {
powerUp();
setNormalFuelPressure();
}
}
// ...
private:
void powerUp() {
//...
}
void setNormalFuelPressure() {
if (pressure != NORMAL_FUEL_PRESSURE) {
pressure = NORMAL_FUEL_PRESSURE;
}
}
bool isRunning;
unsigned int pressure;
static const unsigned int NORMAL_FUEL_PRESSURE { 120 };
};
```

清单 6-32
`FuelPump` 类的摘录

当然，并非所有 getter 天生就是坏的。有时确实需要从对象中获取信息，例如，当这些信息需要在图形用户界面上显示时。

## 避免使用静态类成员

我能想象到，现在许多读者都在疑惑：静态成员变量和静态成员函数到底有什么问题？

嗯，或许你还记得前面关于小类章节中描述的反模式“上帝类”。我在那里提到，工具类通常倾向于变成这种庞大的“上帝类”。此外，这些工具类通常还包含许多静态成员函数，甚至往往无一例外。对此，一个看似合理的解释是：为什么要强制工具类的用户创建它的实例呢？因为这类类为不同目的提供了五花八门的函数集合——顺便说一句，这恰恰是弱内聚性的表现——我为这些杂乱的东西专门创造了一个模式名称：“旧货店”反模式。根据在线百科全书维基百科的解释，“旧货店”是一种类似于二手商店的零售店，以低廉的价格提供种类繁多的旧货。参见代码清单 6-33 和 6-34。

```cpp
class JunkShop {
public:
// ...许多公共工具函数...
static int oneOfManyUtilityFunctions(int param);
// ...更多公共工具函数...
};
```

代码清单 6-33
某个工具类的代码片段

```cpp
#include "JunkShop.h"
class Client {
// ...
void doSomething() {
// ...
y = JunkShop::oneOfManyUtilityFunctions(x);
// ...
}
};
```

代码清单 6-34
另一个使用该工具类的类

第一个问题是，你的代码会与这些“旧货店”中的所有静态辅助函数紧密耦合。从前面的例子可以轻易看出，工具类中的这类静态函数被用在另一个软件模块的实现中。因此，很难用其他方式替换这个函数调用。但在单元测试中（参见第 2 章），这正是你想要做的事情。

此外，静态成员函数助长了过程式编程风格。将它们与静态变量结合使用，会使面向对象变得荒谬可笑。借助静态成员变量在类的所有实例之间共享同一状态，本质上就不是面向对象编程，因为它破坏了封装性——对象不再能完全控制自己的状态。

当然，C++ 并不像 Java 或 C# 那样是一种纯粹的面向对象编程语言，在 C++ 中编写过程式代码也并非被禁止。但当你想要这样做时，应该对自己诚实，并相应地使用简单的独立过程、函数、全局变量和命名空间。

我的建议是，在很大程度上避免使用静态成员变量和成员函数。

这条规则的一个例外是类的私有常量，因为它们是只读的，并不代表对象的状态。另一个例外是工厂方法，即用于创建对象实例的静态成员函数，通常创建的是作为该静态成员函数命名空间的类类型的实例。

## 模块

编程语言 C++ 于 1985 年首次发布，至今已有约 35 年历史。C++ 的基础仍然是 1972 年发布的过程式语言 C。直到今天，C++ 仍然向后兼容 C。这也意味着 C++ 至今仍背负着 C 的遗产。尤其是在向现代 C++ 发展的最新趋势中——即 C++11、C++14、C++17 以及现在的 C++20 标准——C 的遗产显得越来越不合时宜，与现代编程风格越来越格格不入。如今，在 C++ 中用于实现模块化系统的陈旧且脆弱的 `#include` 机制，已经不再适用。

较新的编程语言，如 D 或 Rust，通常内置了模块系统。Java 在 2017 年发布版本 9 时，也通过模块系统 *Jigsaw* 进行了改造。因此，C++ 也到了拥有模块系统的时候了：模块。

### #include 的缺点

旧的 `#include` 系统配合头文件有哪些缺点呢？当我们思考 `#include` 到底是什么时，这些缺点就相对容易理解了。每个 `#include` 都会导致编译器预处理器进行简单的文本替换，即 `#include` 指令会导致被包含文件的内容被简单地复制粘贴，如图 6-14 所示。

![../images/429836_2_En_6_Chapter/429836_2_En_6_Fig14_HTML.jpg](img/429836_2_En_6_Fig14_HTML.jpg)

图 6-14
#include 导致文件内容被包含到包含文件中

首先，这种方法的一个主要缺点是编译时间会严重受损，尤其是在大型项目中。如果一个头文件被包含在许多翻译单元中，编译器必须一遍又一遍地执行这些复制粘贴操作。而耗时的部分不仅仅是文本替换本身，主要是后续编译器生成所谓的抽象语法树（AST）的过程。结果发现，被包含进来的成百上千行代码可能因为未被使用而被优化掉。

此外，为了维护同一个模块的接口和实现，总是需要两个物理文件：头文件和源文件。这基本上会导致一致性问题，并多次违反 DRY 原则。

但真正令人头疼的问题是由不同头文件中相同符号和类型的多重定义引起的，也称为 ODR 违规，以及意外的代码更改，例如通过宏重新定义符号。想象一下，两个不同的头文件都在全局命名空间中定义了一个名为 `PI` 的常量，并且它们被包含在同一个翻译单元中。这就需要通过某些措施来防止同一个头文件在同一个翻译单元中被多次包含，例如借助一种称为包含守卫宏的惯用法；否则，就会发生多重定义符号和类型的冲突。

ODR 违规
ODR 是 C++ 开发中一个重要规则的缩写：单一定义规则。ODR 在当前 ISO C++ 标准的第 6.3 节中定义。它规定，任何翻译单元都不应包含多于一个的变量、函数、类类型、枚举类型、模板、参数的默认实参（对于给定作用域内的函数）或默认模板实参的定义。

一个简单的 ODR 违规示例：一个翻译单元（`.cpp` 文件）包含了两个头文件，这两个头文件都定义了一个同名类。编译器随后会报错终止（例如，出现“类类型重定义”错误）。

某些 ODR 违规必须由编译器诊断出来。而对于其他违反此规则的情况，编译器可能保持沉默。这些可能未被检测到的 ODR 违规会导致正在运行的程序中出现非常微妙的副作用和错误。

### 模块：救星登场

模块是 C++20 标准的主要新特性之一，它的出现使得头文件与实现文件的分离，以及由此引发的诸多问题，连同 C 风格的宏和 C 预处理器，都应成为历史。最终，模块的目标是显著加快软件编译速度，并让软件设计者更轻松地构建可分发的组件。

关于文件扩展名的说明
在接下来的章节中，我将使用 `*.mpp` 作为模块文件的扩展名，使用 `*.bmi` 作为所谓的构建模块接口（BMI）文件的扩展名。实际上，这些文件扩展名并未标准化，可能因编译器而异。例如，如果你使用的是微软 Visual Studio C++编译器，模块接口文件以 `*.ixx` 结尾，而编译器生成的 BMI 文件扩展名为 `*.ifc`。对于 Clang/LLVM 编译器，模块文件的扩展名是 `*.cppm`，BMI 文件则以 `*pcm` 结尾。

有了模块，图 6-14 所示的情况将变为图 6-15 所描绘的样子。

![../images/429836_2_En_6_Chapter/429836_2_En_6_Fig15_HTML.jpg](img/429836_2_En_6_Fig15_HTML.jpg)

图 6-15
模块导入

因此，解决方案是摒弃头文件。取而代之的是，一个翻译单元直接访问它想要使用的其他翻译单元。当然，这并非简单地扔掉头文件，然后直接使用实现文件就能轻易实现。你可能已经注意到，在图 6-15 中，`client.cpp` 文件中要导入的两个工件的文件扩展名已从 `*.cpp` 变为 `*.mpp`。迁移到模块并非没有代价，有许多东西必须更改和考虑。有时，由于各种原因，你可能无法做到这一点，例如，当你面对一个无法修改的第三方库时。

### 底层原理

在我们深入细节之前，先来看看导入 C++模块时“底层”发生了什么，以及它与包含头文件的基本区别。

如图 6-16 所示，模块导入当然不是像处理头文件内容那样的复制粘贴操作。如果编译器遇到一个被翻译单元（`main.cpp`）导入的模块文件（本例中名为 `mathLibrary.mpp`），该模块文件首先会被翻译成一个构建模块接口（BMI）文件和一个目标文件。

![../images/429836_2_En_6_Chapter/429836_2_En_6_Fig16_HTML.jpg](img/429836_2_En_6_Fig16_HTML.jpg)

图 6-16
模块文件首先被翻译成二进制模块接口（BMI）文件和一个目标文件

BMI 是文件系统上的一个文件，包含模块的元数据，并描述了 `mathLibrary.mpp` 的导出接口。编译器还会生成一个目标文件（`mathLibrary.o`），链接器需要它来链接模块以生成可执行文件。

所以基本上，使用模块时，需要额外的处理步骤来生成中间产物 BMI 文件和目标文件。这也是与使用头文件的一个本质区别：使用头文件包含时，我们没有额外耗时的生成步骤。然而，巨大的优势在于，无论有多少个翻译单元导入该模块，这个步骤只需执行一次。例如，在程序中各处使用“`import <iostream>`”代替“`#include <iostream>`”，可以避免反复编译 `<iostream>` 头文件中成千上万行代码。

但这同时也意味着我们有了严格的时间顺序。导入一个模块会形成一个序列，即编译器必须先处理模块以获得 BMI 文件，然后才能编译导入该模块的翻译单元。

提高构建性能（尤其是在构建大型项目时）最重要的方面之一是并行化。特别是在 CI/CD^(⁴)环境中，使用持续构建链非常频繁地构建项目，单次构建必须运行得非常快。开发团队需要快速获得构建是否成功以及所有自动化测试是否无错运行的反馈。因此，并行化在这里至关重要。

使用 C++模块时存在严格的顺序处理步骤，这使得并行化更加困难。尤其是在具有高 DAG^(⁵)深度（即模块相互导入的长链）的更复杂的导入图中，通过并行化加速编译的潜力可能会显著降低。为著名的 Boost 库做出贡献的 Rene Rivera，就模块使用对编译器性能的影响进行了研究，特别是在不同程度的并行化下。他得出以下结论：

> 鉴于当前编译器的能力限制，只能得出结论：在较低并行度的环境中，模块化构建非常有利。但尚不清楚它们在高并行构建环境中是否具有优势。换句话说，模块目前无法像传统编译那样进行扩展。
>
> —Rene Rivera，“模块快吗？” [Rivera19]

### 使用模块的三种选项

在正在进行的项目中迁移到 C++模块也应该很容易实现。如果在旧的头文件包含概念和新的模块导入概念之间没有过渡阶段，那将是一个巨大的障碍。因此，新的 C++20 语言标准提供了三种导入选项，我现在简要介绍一下。

#### 包含翻译

在正在进行的项目中迈向 C++模块的最简单步骤是使用（头文件）包含翻译。基本上，包含翻译意味着将头文件包含视为模块导入。如果满足某些约束条件，特别是头文件是可导入的，那么代码中无需进行任何调整或更改，无论是在客户端还是供应端。然而，需要指出的是，包含翻译是一个依赖于编译器的特性。

头文件何时可导入？
一个既适用于包含翻译又适用于头文件导入的头文件必须足够自包含，即它必须以模块化的方式不依赖于预定义（如宏或声明）或后取消定义（宏）。

例如，像 `#include <iostream>` 这样的包含指令将自动映射为该头文件的 `import`。幸运的是，根据 C++20 标准的规定，编译器供应商必须以可导入的格式提供其标准库头文件。相比之下，所有 C 标准库的 C++包装器，例如 `<cstdio>`、`<cmath>` 或 `<cstdlib>`，将不可导入。但这不应困扰我们这些追求干净代码的开发者，因为无论如何，现代 C++程序都不应使用这些库中的大部分内容。

C++20 的包含翻译解决了一些我们仍然在旧式头文件包含中遇到的问题。首先，翻译速度得到了提升。此外，还防止了一些 ODR 违规，因为不同头文件中的相同定义不再引起冲突。头文件不能再操纵其他头文件，导入的翻译单元也不能更改已导入头文件的代码。

#### 头文件导入

迈向 C++ 模块的下一步是头文件导入，有时也称为头文件单元，这需要在客户端（即模块的使用者）的代码中进行一些微小的改动。这些改动非常简单：将每个头文件的 `include` 替换为对该头文件的显式 `import`。换句话说，就是用新的 `import` 关键字替换 `#include` 指令，如代码清单 6-35 所示。

```cpp
import <iostream>; // ...替代 #include <iostream>
int main() {
std::cout << "头文件导入" << '\n';
return 0;
}
```

代码清单 6-35
头文件导入示例

使用头文件导入带来的优势，与上一节介绍的包含翻译基本相同。

#### 模块导入

使用 C++ 模块的最高级别当然是模块导入，即使用为现代 C++ 程序设计的模块。在这个阶段，理想情况下不再有头文件，整个软件由翻译单元和导入的模块构建而成。

在代码清单 6-36 中，你可以找到一个简单模块的示例，这是一个小型金融数学函数库，目前只包含一个函数。

```cpp
module;
#include <cmath>
export module financialmath;
namespace financialmath {
export long double calculateCompoundedInterest(const long double initialCapital,
                                               const long double rate,
                                               const unsigned short term) {
    return initialCapital * pow((1.0 + rate / 100.0), term);
}
}
// 代码清单 6-36
// 一个仅提供一个函数的简单模块
```

你可能首先注意到，头文件中典型的样板代码，例如 `include` 保护或 `#pragma once` 语句，已经消失了。取而代之的是，我们在第一行看到了所谓的*全局模块片段*的开始。这个区域的内容不会被导出，并且仅在模块内部可见。例如，预处理器指令可以放在这里（例如 `#include` 指令）。在我们的简单示例中，我们只在这里包含了 `<cmath>`。接下来的 `export` 关键字后跟模块名称，引入了*模块声明*。它声明并暴露了一个名为 `financialmath` 的模块的主要接口。在 `financialmath` 命名空间内，我们看到一个名为 `calculateCompoundedInterest` 的函数，该函数根据给定的初始资本、利率和以年为单位的时间，执行复利计算。

值得注意的是，该函数前面有一个 `export` 关键字。使用这个关键字，模块开发者可以决定模块的哪些部分可以从外部（例如，被使用者）访问，哪些不能。因此，我们看到了模块带来的另一个巨大优势：更好地支持我们在第 3 章学到的信息隐藏原则。

该模块的使用方式在代码清单 6-37 的单元测试中进行了演示，该测试测试了导出的函数。

```cpp
import financialmath;
TEST(FinancialmathModuleTest, FinalCapitalIsCalculatedCorrectly) {
    const auto finalCapital = financialmath::calculateCompoundedInterest(3500.0, 4.0, 3);
    EXPECT_DOUBLE_EQ(3937.024, finalCapital);
}
// 代码清单 6-37
// 在单元测试中调用导出的函数
```

模块导入在之前提到的头文件翻译和头文件导入的优势之外，还提供了许多额外的好处。特别值得注意的是，头文件和源文件之间的分离不复存在了。所有内容都位于一个单一的模块文件中（这也有一些缺点，我马上会谈到）。此外，模块的 `import` 语句的顺序不再重要，因为使用者可以以任意顺序导入它们。循环导入是不可能的。违反 ODR 的情况几乎已成为过去。

#### 分离接口与实现

正如我刚才暗示的，模块只有一个单一文件并不总是优势。特别是当模块变得非常复杂时，将模块的接口与其实现分离开来会很有帮助，因为这样模块接口文件就能保持干净，不包含任何实现细节。

因此，即使使用模块，也有可能将通常稳定的公共接口（**模块接口单元**）与可能更频繁更改的模块实现（**模块实现单元**）分离开来。我们的小型 `financialmath` 模块将被分成两个单元，如代码清单 6-38 和 6-39 所示。

```cpp
module;
#include <cmath>
module financialmath;
namespace financialmath {
long double calculateCompoundedInterest(const long double initialCapital,
                                        const long double rate,
                                        const unsigned short term) {
    return initialCapital * pow((1.0 + rate / 100.0), term);
}
}
// 代码清单 6-39
// financialmath 模块的模块实现单元
```

```cpp
export module financialmath;
export namespace financialmath {
long double calculateCompoundedInterest(const long double initialCapital,
                                        const long double rate,
                                        const unsigned short term);
}
// 代码清单 6-38
// financialmath 模块的模块接口单元
```

当然，这种划分也有一些缺点。正如众所周知的头文件和源代码文件的分离一样，将模块分离成接口和实现单元违反了 DRY 原则（参见第 3 章）。

好了，以上就是对模块的简要介绍。关于模块还有很多可以讲述的内容，例如模块分区或子模块的创建，但这将远远超出本书的范围。现在，让我们来看看这个新概念对编写整洁代码的开发者意味着什么，以及它对软件架构有何影响。

### 模块的影响

C++20 模块最常被提及的优势是，这个新的语言特性提高了编译速度。这基本上是正确的，也是个好消息，但这只是一个非常小的方面，而且我认为不是最有趣的方面。

我相信 C++20 模块对整个 C++ 生态系统的影响，将比 C++98 之后添加的任何其他特性都要大。模块有潜力减少——并最终消除——预处理器，并摆脱大部分或全部 C 风格的宏。它们改变了 C++ 项目的编译方式，也就是说，它们将对构建系统和 CI/CD 工具链产生影响。即使软件架构远不止定义组件和结构化代码，模块也会对 C++ 项目的组织和结构方式产生影响。

模块提供了真正的封装，也就是说，我们从第 3 章了解到的信息隐藏原则得到了极大的支持。你可以显式指定应该导出的模块接口；因此，你可以定义哪些是公开可访问的，哪些不是。我们可以将一组模块捆绑成一个更大的模块，这使你能够构建一个逻辑结构，例如，即使在组件级别也能构建如图 6-1 所示的分层分解结构。所有这些特性都能显著提高大型复杂 C++ 开发项目的可理解性、可维护性和可扩展性。并且从整洁代码开发者的角度来看，我们可以摆脱许多丑陋的 C 风格宏。

脚注 1   2