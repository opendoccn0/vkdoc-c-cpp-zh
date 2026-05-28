# 9. 理解并操作设备树：通用知识及 SPI 与 I2C 专项

在开发涉及自定义板卡，或为现有板卡添加外设（如 I2C 或 SPI 外设）的应用程序时，需要理解 Zephyr 设备树及其在应用程序开发中的使用方式。

Zephyr 中使用的设备树概念源于 Linux，其主要目的是提供一种描述不可发现硬件的方法，即通过 I2C、SPI、UART 和 GPIO 等不可发现协议连接的硬件。控制硬件的内核需要知道连接的设备是什么，以及如何与这些附加设备通信。

在引入设备树方法之前，有关此类设备的信息必须硬编码在源代码中。设备树方法本身源于 Sun Microsystems 的 OpenBoot 框架，该框架后来被纳入 IEEE 开放固件标准。在 Zephyr 应用程序开发的背景下，设备树框架提供了一种以 Zephyr 设备驱动模型可利用的格式来描述硬件的方法。

操作设备树需要使用设备树语法以及设备树模式语法，后者可用于描述不同类型设备的结构和语法细节。此外，还有用于解析和处理设备树信息的工具，以及用于根据相应模式定义检查特定设备树部分的工具。在 Zephyr 中，与项目关联的设备树是通过包含各种设备树组件来构建的，这些组件随后被处理以生成头文件，而这些头文件又用于创建应用程序本身中使用的设备驱动实例。

## 应用开发中的固件开发方面

在专用且资源受限的嵌入式系统上开发应用程序，通常需要对底层硬件有比在 PC 或服务器上开发 Windows、Linux 和 Mac OS X 应用程序更深入的理解。

需要考虑的固件设计问题包括，例如：决定用于控制特定设备的硬件、处理所涉及硬件设备的设备驱动程序的细节、实现支持相关硬件所需的代码，以及理解硬件如何与应用程序代码交互。

Zephyr 实现设备驱动程序的方法涉及将驱动程序分类为各种类型的驱动程序。给定类型的驱动程序具有与之关联的通用 API（应用程序编程接口）。Zephyr 定义了一个设备模型以及用于配置应用程序中使用的驱动程序的机制。

Zephyr 设备模型为配置构成系统的驱动程序提供了一致的设备模型。该设备模型负责初始化系统中配置的所有驱动程序。API 可以被视为对应设备类型的接口函数集合，而给定类型设备的实例由类型为 `struct device` 的变量定义，其结构如下：

```
struct device {
const char *name;
const void *config;
const void *api;
void * const data;
};
```

在此结构中，`config` 成员指向一个内存区域，该区域保存着在构建时设置的只读设备配置数据。配置数据包括诸如设备的基础内存映射 IO 地址以及与设备关联的 IRQ 线号等内容。`data` 元素指向一个内存区域，该区域由驱动程序在运行时使用，可能包含诸如引用计数、信号量和驱动程序所需的临时缓冲区等对象。`api` 元素指向一个函数指针集合，这些指针定义了驱动程序的实际行为。通常，此元素是只读的，并在构建时填充指向实际 API 方法的指针。

给定设备中的不同固件组件可以被视为子系统的集合。通常，应用程序中使用的驱动程序将为该类型设备实现（使用）一个与设备无关的、特定于子系统的 API。这带来的结果是，当应用程序使用设备实例时，它不需要了解所涉及的各种 API 函数的内部实现细节。这种方法大大简化了将应用程序从一个架构移植到另一个架构的任务。

以下代码片段说明了这种方法：

```
typedef int (*subsys_api_func1)(const struct device *dev,
int param1, int param2);
typedef void (*subsys_api_func2)(const struct device *dev, void *pparam);
struct subsystem_api {
subsys_api_func1 do_it;
subsys_api_func2 do_other;
};
static inline int subsys_do_this(const struct device *dev, int param1, int param2)
{
struct subsystem_api *api;
api = (struct subsystem_api *)dev->api;
return api->do_it(dev, param1, param2);
}
static inline void subsys_do_other(const struct device *dev, void *pparam)
{
struct subsystem_api *api;
api = (struct subsystem_api *)dev->api;
api->do_other(dev, pparam);
}
```

特定子系统的实际 API 将通过实现实际 API 函数的代码来实现。相应的函数指针值将用于初始化 API 的函数指针数据结构。对于前面显示的代码片段，假设实际的驱动程序函数定义如下：

```
static int real_driver_do_it(const struct device *dev, int param1, int param2)
{
...
}
static void real_driver_do_other(const struct device *dev, void *pparam)
{
...
}
```

那么，API 的函数指针集合可以按如下方式初始化：

```
static struct subsystem_api real_driver_api_funcs = {
.do_it = real_driver_do_this,
.do_other = real_driver_do_other,
};
```

实现设备驱动程序是需要通过经验和研究实际设备驱动程序实现来学习的。Zephyr 中设备驱动程序实现的一个更高级的方面包括实现设备特定的扩展，例如，某个特定的驱动程序可以被转换为驱动程序子系统（如 GPIO 子系统）的实例，但提供了无法通过标准 API 暴露的附加功能。另一个高级主题是存在设备子系统的多个实例，这些实例在其 `config` 和 `data` 元素上有所不同。其他复杂主题涉及诸如驱动程序可能依赖于其他驱动程序先被初始化、驱动程序需要使用内核服务，或者驱动程序涉及多个 MMIO（内存映射输入/输出）区域等场景。诸如此类的场景是本书未涵盖的高级主题。

## SPI 和 I2C 概述

本章研究的示例将涉及 I2C 和 SPI 传感器及外设。可用的 I2C 和 SPI 设备数量众多，包括加速度计传感器、气体传感器、SPI EEPROM、SPI 闪存、SPI 以太网控制器和 SPI CAN 总线控制器等设备。

I2C 是一种串行总线，仅消耗微控制器的少量引脚，并且可以连接多个设备。当只连接少量 SPI 设备时，SPI 消耗的引脚相对较少。然而，由于每个 SPI 设备都需要一个片选线，因此连接到 SPI 的设备越多，所需的引脚数量就越多。例如，五个 SPI 设备需要五个片选线，加上总线本身的三根引脚，总共需要八个引脚。

在项目中决定使用 SPI 或 I2C 设备时，基本的通用行动计划通常涉及回答诸如哪些引脚可用于 I2C 或 SPI 使用，以及这些引脚是固定的还是可配置的等问题。然后，需要考虑使用 I2C 或 SPI 外设是否合适，以及对于给定的功能，应该使用 I2C 还是 SPI 设备变体。在功耗很重要的情况下，还需要考虑所考虑的各种可能设备的功耗特性。

尽管 SPI、I2C 和 UART 等串行协议比 USB、以太网、蓝牙和 Wi-Fi 等高速串行协议慢得多，但它们具有更简单、在代码和硬件使用上更经济的优点。它们非常适用于微控制器之间或微控制器与传感器之间的通信场景，这些场景中需要传输的数据量相对较小，且不需要高数据传输速率。

在串行协议中，实际的数据位通过单根导线发送，发送串行数据主要有两种策略，即异步与同步。在同步协议中，除了沿一根导线发送数据位外，还会沿另一根导线发送时钟信号。时钟信号告诉接收器何时读取数据线上的信号电平。在异步协议中，只发送数据位，发送方和接收方需要事先约定一个共同的数据速率。此外，在异步协议中，还需要发送起始位和停止位来“帧化”数据位。

## SPI 详解

串行外设接口（SPI）广泛应用于嵌入式系统应用中。例如，它被用于 SD 存储卡模块、RFID 读卡器模块，以及 2.4 GHz 无线收发器中，以便与微控制器进行通信。SPI 是一种同步协议。这意味着时钟信号在一根线上发送，而数据信号在另一根线上发送。这使得数据位能够以连续流的形式发送，而不是作为独立的成帧数据包。SPI 协议已经存在相当长一段时间，最初由摩托罗拉公司在 20 世纪 80 年代中期开发。

# SPI 设备总线与设备树

多个 SPI 设备可以连接到一条 SPI 总线上；然而，在任何时间点，只有两个设备可以参与数据传输。在 SPI 中，一个设备是主设备，它控制时钟信号。另一个设备是从设备，它只能在主设备允许时发送数据。为了从多个连接的从设备中选择一个，每个设备都有一个“从设备选择”（SS）引脚，并且一条“从设备选择”线从主设备的一个引脚连接到从设备的“选择”引脚。因此，一个主设备可以控制多个从设备。然而，每增加一个从设备，就会消耗微控制器上的一个额外引脚。

![一个 SPI 总线配置，主控制器连接到三个从设备，每个从设备都有 MOSI、SCLK 和 MISO 线。](img/600499_1_En_9_Fig1_HTML.jpg)

**图 9-1** 简单的 SPI 网络原理图

图 9-1 [1]展示了一个简单的 SPI 网络设置，该网络采用多点总线配置，包含一个主设备和三个从设备。

*   MOSI（主设备输出/从设备输入）——主设备用来向从设备发送数据的线
*   MISO（主设备输入/从设备输出）——从设备用来向主设备发送数据的线
*   SCLK（时钟）——时钟信号的线
*   SS/CS（从设备选择/芯片选择）——主设备用来选择将要向其发送数据的从设备的线

SPI 是一种“全双工”协议，因为数据可以同时从主设备发送到从设备以及从从设备发送到主设备。数据在两条独立的线上发送，即 MOSI 和 MISO 线。

SPI 的最高速度为 10 Mbps；然而，在实践中，会使用较低的速度。从设备的数量理论上没有限制；然而，在实际应用中，一次通常只有少数几个 SPI 从设备连接到微控制器。

数据传输要求总线主设备将 SPI 时钟配置为从设备支持的频率，通常高达几 MHz。传输本身涉及主设备通过在所选的选择线上置位逻辑电平 0 来选择从设备。在必要的延迟之后（例如，当设备需要时间完成模数转换时），主设备通过开始发出时钟周期来启动传输。在每个 SPI 时钟周期，都会进行一次全双工数据传输。主设备在 MOSI 线上发送一个位，从设备读取它；同时，从设备在 MISO 线上发送一个位，主设备读取它。即使只进行单向数据传输，也会使用此序列。

## SPI 的优缺点

### 优点

*   由于没有起始位和停止位，数据可以连续不断地流式传输，不会中断。
*   由于从设备是显式选择的，因此没有 I2C 中的寻址系统，这会给应用增加额外的复杂性。
*   SPI 能够实现比 I2C 更快的数据传输速率。
*   独立的 MISO 和 MOSI 线的存在意味着可以同时发送和接收数据。

### 缺点

*   与 I2C 相比，SPI 会占用更多的 I/O 引脚（SPI 涉及四根线，而 I2C 涉及两根线）。
*   在 SPI 中，与 I2C 不同，没有自动确认数据已成功接收的机制。
*   SPI 不提供任何形式的错误检查。
*   SPI 网络只能有一个主设备。

## I2C 详解

I2C 由飞利浦公司在 20 世纪 80 年代早期开发，作为一种简单的串行协议，支持双线接口，可用于连接嵌入式系统中速度相对较低的设备，如微控制器、EEPROM、模/数和数/模转换器、I/O 接口以及各种其他外设芯片。由于多个 I2C 设备可以连接到同一条总线，并且没有选择引脚，因此每个连接的设备必须有一个唯一的地址。最初的 I2C 版本只能以高达 100 kHz 的速度运行，地址为 7 位宽。后来，在 1992 年的第一个公开规范中，该规范包含了 400 kHz 的快速模式和增强的 10 位宽地址空间。该规范的后续补充包括三种额外模式：1 MHz 的快速模式、3.4 MHz 的高速模式和 5 MHz 的超快速模式，尽管这些速度在标准微控制器中并不常见。

还有一种由英特尔开发的 I2C 变体，称为 SMBus（系统管理总线），它最初设计用于在 PC 主板上部署的 IC 之间提供更可预测的通信。SMBus 速度相对较低，范围从 10 kHz 到 100 kHz。除了“标准”I2C 之外，英特尔在 1995 年还引入了一种称为“系统管理总线”（SMBus）的变体。SMBus 还具有时钟超时模式，旨在使极低速操作无效。

I2C 总线使用两条线：SDA（数据线）和 SCL（时钟线）。主设备和从设备之间的数据传输是半双工的，要么从主设备到从设备，要么从从设备到主设备。从设备和主设备之间的数据传输始终由主设备发起。主设备发起数据传输并生成所有同步信号。从设备只有在主设备请求时才会开始发送数据。除了多个从设备之外，一条总线上也可以有多个主设备。然而，在任何时候只能有一个主设备处于活动状态。

I2C 设备通过集电极开路或漏极开路连接到总线。这意味着设备可以输出逻辑 0 或什么都不输出（输出处于高阻抗状态）。如果所有连接设备的输出都处于高阻抗状态，则必须存在的两个外部上拉电阻 Rp 将把线路保持在高电压电平（逻辑 1 状态）。电阻值通常在 1K 到 10K 的范围内。图 9-2 中的原理图展示了一个典型设置[2]。

![一个 I2C 总线配置的原理图，包含两个主设备和三个从设备，以及在 SDA 和 SCL 线上连接到 VDD 的上拉电阻。](img/600499_1_En_9_Fig2_HTML.jpg)

**图 9-2** 简单的 I2C 网络原理图

## 设备树配置

前述关于 I2C 和 SPI 设备的介绍，应已提供足够的背景知识，以便您能够理解本章稍后介绍的 I2C 和 SPI 设备树配置及编程示例。然而，首先有必要熟悉一下设备树的语法，以及在 Zephyr 应用程序构建过程中设备树是如何被处理的。

设备树的全部意义在于，最大限度地减少那些在应用上大体相似、但所用设备细节不同的项目中，涉及设备和板卡的独立应用程序代码项目的数量。本质上，设备树是一种描述硬件的分层数据结构。

设备树规范定义了源代码和二进制两种表示形式。在 Zephyr 项目中，设备树用于描述支持的板卡上可用的硬件，以及该硬件的初始配置。涉及两种类型的设备树输入文件：即设备树源文件（包含设备树本身）和设备树绑定文件（描述其内容，包括数据类型）。

Zephyr 构建系统使用设备树源文件和绑定文件来生成一个“生成的”C 头文件。这个生成的头文件的内容由 `devicetree.h` API 抽象，该 API 包含一组宏，可用于从项目的设备树中提取与设备相关的信息。这种使用模式在图 9-3 的示意图中进行了概述。

![一个从设备树源文件和绑定文件生成 C 头文件的流程图，最终生成一个被 Zephyr 和应用程序源代码文件使用的设备树点 h 文件。](img/600499_1_En_9_Fig3_HTML.jpg)

**图 9-3** 生成 devicetree.h

Zephyr 和应用程序源代码文件可以包含并使用 `devicetree.h`。在 Zephyr 项目中，设备树与 Kconfig 结合使用。通过 Kconfig，可以覆盖从设备树获取的默认值，此外，还可以通过使用 Kconfig 函数从 Kconfig 中引用设备树信息。

## 设备树的设备树源文件表示

接下来的几节是对 Zephyr 设备树文档和各种 Zephyr 示例的“提炼”，旨在提供对设备树语法以及在构建 Zephyr 应用程序时设备树文件如何处理的基本理解。

设备树源代码提供了设备树的人类可读表示形式。完整的语法可在设备树规范 [3] 中找到。

设备树起源于一个起始根节点，其下是一系列节点，这些节点又拥有子节点，以此类推。节点具有命名的属性和属性值。这些表示为名称-值对。

图 9-4 中的示例展示了一个非常简单的设备树 [4]。

![一个点 d t s 文件中设备树语法的示例，包含一个节点、一个子节点和一个属性。](img/600499_1_En_9_Fig4_HTML.jpg)

**图 9-4** 简单的设备树示例

第一行中的 `/dts-v1/;` 语句表明该文件的内容符合 DTS 语法版本 1。

该树有三个节点：

*   一个根节点：`/`
*   一个标记为（命名为）`a-node` 的节点，它是根节点的子节点
*   一个标记为（命名为）`a-sub-node` 的节点，它是 `a-node` 的子节点

节点标签可用作该节点的唯一简写，以便从设备树中的其他位置引用该节点。实际上，一个设备树节点可以有零个或多个节点标签。节点在设备树中的位置由从根节点到该节点的路径给出。设备树路径由斜杠 (`/`) 分隔的字符串组成。

根节点的路径是一个单独的斜杠：`/`。对于非根节点，到该节点的设备树路径是通过连接该节点的所有祖先节点的名称和该节点本身的名称形成的。对于给出的示例设备树，到 `a-sub-node` 的完整路径是：

```
/a-node/a-sub-node
```

设备树节点的属性是名称/值对。属性值是一个字节序列，值可以是一个单元数组，其中单元就是一个 32 位无符号整数。在前面的设备树片段中，节点 `a-sub-node` 有一个名为 `foo` 的属性，`foo` 的值是一个值为 3 的单元。与 `foo` 关联的值的大小和类型由 DTS 中的尖括号（`<` 和 `>`）隐含表示。

通常，在设备树中，设备树节点对应于硬件组件，节点层次结构与硬件的物理组织相关。

例如，对于一个具有三个 I2C 外设、连接到 SoC 内置的 I2C 总线控制器的板卡，这可以在下图中所示的设备树片段中表示。

I2C 外设节点将是总线控制器节点的子节点，描述此设置的相应 DTS 看起来类似于图 9-5 [4] 所示。

![](img/600499_1_En_9_Fig5_HTML.jpg)

一个带有分层设备树表示的图表，包含一个 S o C、一个 I 平方 C 总线控制器和三个 I 平方 C 外设。

图 9-5

描述一个片上 I2C 总线控制器及三个连接 I2C 外设的设备树片段

![](img/600499_1_En_9_Figa_HTML.jpg)一个设备树文件示例，定义了在 S o C 节点下的一个 I 平方 C 总线控制器和三个 I 平方 C 外设。

节点将具有属性，一个更真实的设备树片段可能类似于图 9-6 [4] 所示。

![](img/600499_1_En_9_Fig6_HTML.jpg)

设备树的详细流程模型，包含一个 S o C 和一个连接到三个传感器的 I 平方 C 总线控制器，每个传感器都具有兼容性、标签和寄存器属性。

图 9-6

更真实的设备树片段

## 单元地址与设备树

理解并处理单元地址是成功使用设备树的关键。单元地址是节点名称中“at”符号（`@`）之后的部分，例如 `i2c@40003000` 中的 `40003000`，或 `apds9960@39` 中的 `39`。

单元地址是可选的；例如，在前面展示的设备树示例中的 `soc` 节点，就没有与之关联的单元地址。从技术上讲，在设备树中，单元地址是该节点在其父节点地址空间中的地址。单元地址必须与该节点所关联组件的硬件类型相匹配。

对于内存映射外设，单元地址是该外设的寄存器映射基地址。例如，对于名为 `i2c@40003000` 的节点，该名称代表一个 I2C 控制器，其寄存器映射基地址为 `0x40003000`。对于 I2C 外设，该地址是外设在 I2C 总线上的地址。

因此，对于 I2C 控制器的子节点 `apds9960@39`，所引用的地址是一个 I2C 总线地址。对于 SPI 外设，该地址是一个索引，代表该特定外设的片选线编号。（如果没有片选线，则使用 0。）当引用内存时，该地址是物理内存块的起始地址。例如，对于名为 `memory@2000000` 的节点，该地址代表从物理地址 `0x2000000` 开始的 RAM。

内存（例如闪存）可以被分区。图 9-7 所示的设备树片段演示了如何在设备树中处理分区 [4]。

![](img/600499_1_En_9_Fig7_HTML.jpg)

一个带有分区的闪存设备的设备树表示示例，包括指定地址的闪存设备和两个位于偏移量处的分区。

图 9-7

描述闪存分区的设备树片段

物理闪存有一个起始地址。因此，名为 `flash@8000000` 的节点代表一个物理起始地址为 `0x8000000` 的闪存设备。固定闪存分区的分区组件通过提供相对于起始地址的偏移量来标识。在前面的示例中，名为 `partition@0` 的节点是一个偏移量为 0 的分区（相对于其闪存设备的起始地址）。因此，该分区的基地址是 `0x8000000`。类似地，名为 `partition@20000` 的节点的基地址是 `0x8020000`。

`compatible` 属性可用于表示给定节点所代表的硬件设备的名称。兼容字符串属性值的标准格式包括一个起始的供应商名称，后跟一个逗号，再跟设备部件的名称 `("vendor,device")`，例如 `"avago,apds9960"`，或者一系列这样的字符串，例如 `"ti,hdc"` 和 `"ti,hdc1010"`。供应商部分通常是供应商的缩写名称。在 Zephyr 发行版中，文件 `dts/bindings/vendor-prefixes.txt` 包含一个普遍接受的供应商名称列表。设备部分是该设备数据手册中使用的名称。对于通用硬件值，可以使用诸如 `"gpio-keys"`、`"mmio-sram"` 或 `"fixed-clock"` 之类的值。

`compatible` 属性的重要性在于它可用于查找特定节点的正确绑定。设备驱动程序使用 `devicetree.h` 来查找具有相关兼容性的节点，以确定要管理的实际硬件。`compatible` 属性可以有多个值。当设备是一个更通用系列中的特定实例时，额外的值很有用。使用额外的值使得在构建过程中，可以从最特定到最不特定的设备驱动程序进行匹配。正式地说，根据 Zephyr 的绑定语法，`compatible` 属性的类型是字符串数组。

`label` 属性是根据 Zephyr 设备驱动程序模型的设备名称。它的值可以传递给函数 `device_get_binding()` 以检索相应的驱动程序级别的 `struct device*` 指针。然后，该指针可以在与设备交互时传递给应用程序代码中正确的驱动程序 API。例如，调用 `device_get_binding("I2C_0")` 应返回一个指向设备结构的指针，该指针可以传递给 I2C API 函数，例如 `i2c_transfer()`。生成的 C 头文件将包含一个扩展为该字符串的宏。

设备树节点属性 `reg` 包含用于寻址设备的信息。该值特定于设备（取决于 `compatible` 属性）。`reg` 属性本身是一个（地址，长度）对的序列。每一对被称为一个“寄存器块”。例如，对于通过内存映射 I/O 寄存器访问的设备（如 `i2c@40003000`），地址通常是该设备 I/O 寄存器空间的基地址，长度是这些寄存器占用的字节数。

对于 I2C 设备（例如 `apds9960@39` 及其同类设备），地址是 I2C 总线上的从设备地址。对于 SPI 设备，地址是片选线编号，在这种情况下，没有长度值。

设备树 `status` 属性是一个字符串，描述节点是否启用。根据设备树规范，此属性允许的值为 `"okay"`、`"disabled"`、`"reserved"`、`"fail"` 和 `"fail-sss"`。在 Zephyr 的情况下，仅使用 `"okay"` 和 `"disabled"` 这两个值。在 Zephyr 中，如果节点的 `status` 属性为 `"okay"` 或未定义（即，在设备树源中不存在），则该节点被视为已启用。状态为 `"disabled"` 的节点被明确禁用。对应于物理设备的设备树节点必须被启用，以便在 Zephyr 驱动程序模型中分配和初始化相应的 `struct device`。

`interrupts` 属性包含有关设备生成的中断的信息，编码为一个或多个中断说明符的数组。每个中断说明符有一定数量的单元，并且中断说明符中的每个单元都可以被赋予一个名称。

下表总结了属性值类型及其在设备树源中的表示方式。

![](img/600499_1_En_9_Figb_HTML.jpg)

一个设备树中属性值类型的总结表，包括一列中的字符串、整数、布尔值、数组和 phandle 属性。第二列提到如何编写它们，第三列列出了示例。

在 Zephyr 设备树中，也可以通过使用别名或 `chosen` 节点来指定一个节点，而无需使用其完整路径。`/aliases` 和 `/chosen` 节点并不指代实际的硬件设备——它们用于指定设备树中的其他节点。

`/chosen` 节点的属性可用于配置系统级或子系统级的值。这在以下示例代码片段中进行了说明，其中 `my-uart` 是路径为 `/soc/serial@12340000` 的节点的别名。

使用其节点标签 `uart0`，该节点可以被设置为 `chosen` 节点 `zephyr,console` 的值，如图 9-8 中的设备树片段所示。

![](img/600499_1_En_9_Fig8_HTML.jpg)

一个设备树文件的示例，定义了控制台的 `chosen` 节点、UART 的别名以及 SoC 节点下的 UART 节点。

图 9-8

说明 `chosen` 和别名用法的设备树片段

## 设备树处理

设备树的处理相当复杂，此处仅概述其流程。它通常涉及多个输入文件并生成多个输出文件。

设备树输入文件共有四种类型，即：源文件（`.dts` 扩展名）、包含文件（`.dtsi` 扩展名）、叠加文件（`.overlay` 扩展名）和绑定文件（`.yaml` 扩展名）。在 Zephyr 仓库的板级目录中，特定的设备树文件位于按 `boards/<ARCH>/<BOARD>/<BOARD>.dts`、`dts/common/skeleton.dtsi`、`dts/<ARCH>/.../<SOC>.dtsi` 和 `dts/bindings/.../binding.yaml` 模式描述的目录中。

通常，一个受支持的板卡会有一个 `BOARD.dts` 文件来描述其硬件，该文件会包含一个或多个 `.dtsi` 文件，例如描述 Zephyr 所运行的 CPU 或片上系统的 `.dtsi` 文件，而这些文件又可能包含其他的 `.dtsi` 文件。`BOARD.dts` 文件也描述了板卡的具体硬件。

设备树处理的流程在 Zephyr 文档 [4] 提供的图 9-9 的示意图中进行了概述。

![](img/600499_1_En_9_Fig9_HTML.jpg)

设备树构建过程的流程图，展示了从 DTS 文件和绑定到生成的 C 头文件以及构建输出中的最终设备树的过程。

图 9-9

# 设备树处理流程的示意图

设备树处理的核心是 `dts/common` 目录，其中包含 `skeleton.dtsi`，这是一个用于定义完整设备树的最小包含文件。架构特定的子目录（`dts/<ARCH>`）包含用于 CPU 或 SoC 的 `.dtsi` 文件，这些文件扩展了 `skeleton.dtsi`。所有设备树文件都会经过 C 预处理器处理，以展开宏引用。包含通常通过 `#include <filename>` 指令实现。DTS 也支持 `/include/ "<filename>"` 语法。`BOARD.dts` 文件可以通过叠加文件进行扩展或修改。叠加文件也是一个 DTS 文件，用于针对特定目标用途调整基础设备树。

Zephyr 应用程序可以将叠加文件用于各种目的，例如启用默认禁用的外设，或为目标板上的传感器选择特定于应用程序的用途。通过将设备树与 Kconfig 结合使用，可以在无需修改应用程序源代码的情况下重新配置内核和设备驱动程序。叠加文件也可用于设置连接到开发板或套件的扩展板。

Zephyr 构建系统会自动从某些定义好的位置拾取叠加文件。也可以通过 `DTC_OVERLAY_FILE` CMake 变量显式指定要包含的叠加文件列表。构建系统通过拼接 `BOARD.dts` 和 `.overlay` 文件来合并它们。叠加文件最后添加。此过程利用了 DTS 语法，该语法允许合并设备树中节点的重叠定义。

设备树绑定是 YAML 文件。其目的是描述哪些设备树源文件、包含文件和叠加文件的内容可以被视为有效。构建系统使用设备树绑定来生成 C 宏，这些宏随后可在设备驱动程序和应用程序代码中使用。

处理设备树及设备树相关文件的大部分工作由 Python 脚本执行。`scripts/dts/` 目录和 `scripts/dts/python-devicetree` 目录包含在设备树处理过程中用于从输入文件创建输出文件的库和脚本。其中包括：`dtlib.py`，一个底层 DTS 解析库；`edtlib.py`，一个构建在 `dtlib` 之上的库，它使用绑定来解释属性并提供设备树的更高级别视图；以及 `gen_defines.py`，它使用 `edtlib` 从设备树和绑定生成 C 预处理器宏。如果安装了标准的 `dtc`（设备树编译器）工具，则可以在最终设备树上运行它以捕获错误或警告。

在 Zephyr 应用程序构建过程中，从设备树处理生成的输出文件会创建在应用程序的构建目录中。这些文件包括头文件，这些头文件并非旨在直接使用，而是从 C/C++ 代码中访问。相关的头文件是 `devicetree_unfixed.h` 和 `device_fixups.h`，它们通过 `devicetree.h` 开头的 `#include` 语句被包含进来。`devicetree.h` 是 Zephyr 发行版源代码的一部分，可以在 `zephyr/include/zephyr/devicetree.h` 找到。

从上述概述可以看出，作为 Zephyr 应用程序构建过程一部分的设备树构建和构建过程相当复杂，并且涉及使用一些“功能强大且非平凡”的 Python 脚本。从“大局”来看，这种方法的好处在于它提供了灵活性、API 一致性、代码可重用性和可移植性。

## 设备树绑定

设备树绑定通过声明节点内容必须满足的要求以及关于节点内容的语义信息，提供了更详细的硬件描述。在构建过程的配置阶段，构建系统会尝试将设备树中的每个节点与一个绑定文件进行匹配。绑定文件中的信息既用于验证节点的内容，也用于为在应用程序中处理该节点而生成宏的过程。

以下基于 Zephyr 文档的基本示例说明了绑定过程的各个方面。它涉及一个假设的 DTS 节点 `bar-device` 和一个匹配的 YAML 绑定。

假设 `bar-device` 在 DTS 文件中的节点条目为：

```
bar-device {
    compatible = "foo-company,bar-device";
    num-foos = <3>;
};
```

并且匹配的 YAML 绑定为：

```
compatible: "foo-company,bar-device"
Properties:
  num-foos:
    type: int
    required: true
```

构建系统会将 `bar-device` 节点与其 YAML 绑定匹配，因为节点的 `compatible` 属性与绑定的 `compatible:` 行匹配。在将设备树的内容转换为生成的 `devicetree_unfixed.h` 头文件时，构建系统将使用给定的绑定来检查 `bar-device` 节点中是否存在必需的 `num-foos` 属性，并且其值 `<3>` 具有正确的类型。然后，构建系统将为 `bar-device` 节点的 `num-foos` 属性生成一个宏，该宏将展开为整数字面量 `3`。此宏可用于在 C/C++ 应用程序代码中获取该属性的值。

如果某个节点的 `compatible` 属性中有多个字符串，构建系统会按列出的顺序查找兼容的绑定，并使用它找到的第一个匹配项。如果某个节点没有 `compatible` 属性，则会尝试匹配与父节点关联的绑定。如果某个节点描述了总线（例如 I2C 或 SPI 总线）上的硬件，则在将节点与其绑定匹配时，也会考虑总线类型。

构建系统会在 Zephyr 仓库中的 `dts/bindings` 子目录、应用程序源目录、应用程序的板级目录以及 `DTS_ROOT` CMake 变量指定的目录中查找绑定，还会在任何在其构建设置中定义了 `dts_root` 的模块中查找。在将节点与绑定匹配时，构建系统会考虑这些位置（包括其子目录）中的任何 YAML 文件。

## 绑定文件的语法

本节旨在提供绑定文件语法的实用介绍，足以让你理解在 Zephyr 示例项目以及实际开发工作中遇到的 Zephyr 应用程序中的绑定文件。绑定文件中的顶层值是一个 YAML 映射，它由一组键值对组成。此类文件的内容可以通过一个教学示例文件来说明，如下所示，该文件包含注释和相关的键值组合。

```yaml
# 绑定所适用设备的高级描述：
description: |
  这是 Vendomatic 公司的 foo-device。
  跨越多行的描述（如此处所示）是允许的，
  并且对于复杂的绑定，我们鼓励这样做。
  有关格式帮助，请参阅 https://yaml-multiline.info/。

# 你可以使用此语法从其他绑定中包含定义：
include: other.yaml

# 用于将节点与此绑定匹配，如上所述：
compatible: "manufacturer,foo-device"
Properties:

# 此绑定节点需要满足的属性的要求和描述在此处。
Child-binding:

# 你可以使用此键约束匹配此绑定的节点的子节点。

# 如果节点描述的是总线硬件，例如 SoC 上的 SPI 总线控制器，

# 请使用 'bus:' 来指定是哪种总线，如下所示：
bus: spi

# 如果节点反而作为总线上的设备出现，例如外部

# SPI 内存芯片，请使用 'on-bus:' 来指定总线类型，如下所示。

# 与 'compatible' 类似，此键也会影响节点匹配绑定的方式。
on-bus: spi
Foo-cells:

# 用于 'foo' 域的“说明符”单元名称在此处；

# 'foo' 值的示例有 'gpio'、'pwm' 和 'dma'。

# 有关更多信息，请参见下文。
```

`Properties` 键描述了匹配绑定的节点可以包含的属性。以下示例说明了 UART 外设的绑定可能是什么样子：

```yaml
compatible: "manufacturer,serial"
Properties:
  Reg:
    type: array
    description: UART 外设 MMIO 寄存器空间
    required: true
  Current-speed:
    type: int
    description: 当前波特率
    required: true
  Label:
    type: string
    description: 人类可读的名称
    required: false
```

如下示例片段所示的设备树节点将通过前面显示的绑定进行验证。

```dts
my-serial@abcdcdef {
    compatible = "manufacturer,serial";
    reg = <0x12340000 0x1000>;
    current-speed = <115200>;
    label = "UART_0";
};
```

除了特殊属性（例如 `reg`，其含义由设备树规范本身定义）之外，只有列在 `Properties:` 键下的属性才会生成关联的宏。

绑定中的每个属性条目必须遵循以下语法：

```yaml
<property-name>:
  required: <true|false>
  type: <string|int|array|...>
  deprecated: <true|false>
  default: <default-value>
  description: <description>
  Enum:
    - <enum-value-1>
    - <enum-value-2>
    ...
    - <enum-value-n>
  const: <constant-value>
```

以下片段说明了此语法在实际中如何使用：

# 设备树绑定文档

## 属性（Properties）配置示例

```yaml
# 描述一个属性，'current-speed = ;' 对于此示例节点是
# 必需的，因此设置 'required: true'。
Current-speed:
type: int
required: true
description: bar-device 的初始波特率

# 'keys = "foo", "bar";' 描述了一个可选属性
Keys:
type: string-array
required: false
description: bar-device 的键

# 'maximum-speed = "full-speed";' 是一个可选的字符串属性，并且，
# enum 指定了该字符串属性可能采用的已知值
Maximum-speed:
type: string
required: false
description: 配置 USB 控制器以在特定速度下工作。
enum:
- "low-speed"
- "full-speed"
- "high-speed"
- "super-speed"

# 下一个条目描述了一个可选属性，此处为 'resolution = ;'
# enum 指定了该 int 属性可能采用的已知值
resolution:
type: int
required: false
enum:

Array-with-default:
type: array
required: false
default: [1, 2, 3] # 等同于 'array-with-default = '
String-with-default:
type: string
required: false
default: "foo"
String-array-with-default:
type: string-array
required: false
default: ["foo", "bar"] # 等同于
# 'string-array-with-default = "foo", "bar"'
uint8-array-with-default:
type: uint8-array
required: false
default: [0x12, 0x34] # 等同于 'uint8-array-with-default = [12 34]'
```

对于属性的默认值，使用 YAML 数据类型作为默认值，并且将 `default:` 与 `required: false` 结合使用才有意义。将 `default` 与 `required: true` 结合使用会引发错误。使用默认值的一个潜在风险是，对于某些特定的板卡或硬件配置，绑定中的值可能不正确。在这种情况下，更好的方法可能是将属性设置为 `required: true`，这将要求设备树维护者显式提供所需的值。

当一个节点具有共享相同属性的子节点时，可以使用 `child-binding`。在这种情况下，每个子节点都将被分配 child-binding 的内容作为其绑定。但是，如果子节点上存在显式的 `compatible = ...` 并且可以找到其绑定，则该显式声明将优先。以下示例显示了一个 PWM LED 节点的绑定，其中子节点需要具有 `pwms` 属性：

```c
pwmleds {
    compatible = "pwm-leds";
    red_pwm_led {
        pwms = ;
    };
    green_pwm_led {
        pwms = ;
    };
    /* ... */
};
```

那么，相应的绑定将类似于以下内容：

```yaml
compatible: "pwm-leds"
child-binding:
    description: 使用 PWM 的 LED
    properties:
        pwms:
            type: phandle-array
            required: true
```

`child-binding` 也可以递归工作，例如，以下绑定

```yaml
compatible: foo
child-binding:
    child-binding:
        Properties:
            My-property:
                type: int
                required: true
```

将应用于此处所示代码片段中的孙节点：

```c
parent {
    compatible = "foo";
    child {
        grandchild {
            my-property = ;
        };
    };
};
```

## 绑定与总线控制器节点

当节点是总线控制器时，在绑定中使用 `bus:` 来指定总线类型。例如，SoC 上 SPI 外设的绑定应写为：

```yaml
compatible: "manufacturer,spi-peripheral"
bus: spi
```

绑定中 `bus` 键的存在会告知构建系统：任何与此绑定匹配的节点的子节点，都对应于出现在此类总线上的设备。这会影响 `on-bus:` 用于匹配子节点绑定的方式。当节点作为设备出现在总线上时，该节点的绑定中使用 `on-bus:` 键来指定所涉及的总线类型，例如，外部 SPI 设备的情况为 `on-bus: spi`，基于 I2C 的温度传感器的情况为 `on-bus: i2c`。当为连接到总线的节点搜索绑定时，构建系统会检查父节点的绑定是否包含 `bus: <总线类型>`。如果包含，则仅考虑具有匹配 `on-bus: <总线类型>` 的绑定以及没有显式 `on-bus` 键的绑定。

具有显式 `on-bus: <总线类型>` 的绑定会在没有显式 `on-bus` 的绑定之前被搜索。因此，同一设备可能根据其所在的总线具有不同的绑定；例如，一个兼容值为 `manufacturer,sensor` 的传感器设备可以通过 I2C 或 SPI 使用。这在下一个 devicetree 片段代码示例中进行了说明：

```c
spi-bus@0 {
    /* ... 某些兼容值为 'bus: spi' 等 ... */
    sensor@0 {
        compatible = "manufacturer,sensor";
        reg = ;
        /* ... */
    };
};

i2c-bus@0 {
    /* ... 某些兼容值为 'bus: i2c' 等 ... */
    sensor@79 {
        compatible = "manufacturer,sensor";
        reg = ;
        /* ... */
    };
};
```

在这种情况下，即使这些独立的传感器节点具有相同的兼容值，也可能存在两个独立的绑定文件来匹配它们，例如：

```yaml
# manufacturer,sensor-spi.yaml,
# 匹配 SPI 总线上的 sensor@0：
compatible: "manufacturer,sensor"
on-bus: spi

# manufacturer,sensor-i2c.yaml,
# 匹配 I2C 总线上的 sensor@79：
compatible: "manufacturer,sensor"
properties:
    uses-clock-stretching:
        type: boolean
        required: false
on-bus: i2c
```

只有 `sensor@79` 可以拥有 `uses-clock-stretching` 属性。

这种总线敏感逻辑在搜索 `sensor@0` 的绑定时会忽略文件 `manufacturer,sensor-i2c.yaml`。

## 句柄、句柄数组类型属性和说明符单元名称

在 devicetree 术语中，句柄值提供了一种引用 devicetree 中另一个节点的方法。任何可被引用的节点都定义了一个具有唯一 <u32> 值的 `phandle` 属性，该数字用于具有 `phandle` 值类型的属性的值。句柄数组是一个以逗号分隔的 p 值列表。例如，描述设备脉宽调制值的句柄数组可以写为：

```c
my-device {
    pwms = , ;
};
```

当处理此类条目时，工具会从该属性的属性名称中去除末尾的 `s`，得到 `pwm`。然后，在每个 PWM 控制器节点 `pwm0` 和 `pwm3` 中查找 `#pwm-cells` 属性的值，如下所示：

```c
pwm0: pwm@0 {
    compatible = "foo,pwm";
    #pwm-cells = ;
};

pwm3: pwm@3 {
    compatible = "bar,pwm";
    #pwm-cells = ;
};
```

属性值 `&pwm0 1 2` 部分有两个单元，1 和 2，与 `#pwm-cells = <2>;` 匹配，因此这些单元被视为与句柄数组中的 `pwm0` 关联的说明符。类似地，单元 4 是与 `pwm3` 关联的说明符。

`pwms` 中说明符的 PWM 单元数量必须与相应的 `#pwm-cells` 值匹配，如前例所示。如果不匹配，将引发错误。例如，如下节点将导致错误：

```c
my-bad-device {
    /* 错误：说明符中给出了 2 个单元，
       但 pwm3 中的 #pwm-cells 是 1。 */
    pwms = ;
};
```

每个 PWM 控制器的绑定还必须有一个 `*-cells` 键，其中 `*` 在实际文件中将被替换为某个特定字符串。在给出的 `pwm` 示例中，它将是 `pwm-cells`。正是这个键为每个说明符中的单元提供了名称。

以下 .yaml 文件片段展示了可以编写的绑定类型：

```yaml
# foo,pwm.yaml
compatible: "foo,pwm"
...
pwm-cells:
- channel
- period

# bar,pwm.yaml
compatible: "bar,pwm"
...
pwm-cells:
- period
```

节点上也可以出现 `*-names`（例如 `pwm-names`）属性，从而为每个条目提供名称。这使得可以通过名称访问说明符中的单元，例如使用 `DT_PWMS_CHANNEL_BY_NAME` 等 API。由于其他属性名称是通过去除属性名称末尾的 `s` 从属性名称派生而来的，因此属性名称必须以 `s` 结尾，否则将引发错误。需要注意的一个特殊情况是 `*-gpios` 属性。在这里，像 `foo-gpios` 这样的属性将解析为 `gpio-cells`，而不是 `foo-gpio-cells`。

对于 `phandle-array` 类型的属性，它们支持通过 `*-map` 属性进行映射，例如 `gpio-map`。

## 包含 .yaml 绑定文件

常用的属性定义绑定可以通过使用 `include:` 键包含其他文件来共享，该键的值可以是字符串或列表。例如，`include: foo.yaml` 将导致任何找到的名为 `foo.yaml` 的文件被包含到绑定中。包含的文件通过递归字典合并的方式合并到绑定文件中。构建系统将检查生成的合并绑定是否格式良好。除一种情况外，如果某个键在绑定及其包含的文件中出现不同的值，则视为错误。该例外情况是，绑定中某个属性定义为 `required: true`，而包含的文件中为 `required: false`。在这种特定情况下，`required: true` 将优先。这说明了绑定如何强化来自包含文件的要求。基于强化的模式是，例如，文件 `base.yaml` 包含许多公共属性的定义，然后使用强化合并使 `base.yaml` 中定义的属性成为必需属性。

相反，弱化要求是一种模式，其中绑定具有 `required: false`，而包含的文件具有 `required: true`。这是不允许的，并将导致错误。

可以通过使用以下语法指定文件列表来包含多个文件：

```yaml
Include:
- foo.yaml
- bar.yaml
```

或使用语法 `[foo.yaml, bar.yaml]` 来包含，例如，文件 `foo.yaml` 和 `bar.yaml`。

当包含多个文件时，包含文件中属性上任何重叠的必需键将进行“或”运算，以确保始终遵守 `required: true`。

在映射元素中，可以包含 `property-allowlist` 或 `key`，但不能同时包含两者。既没有 `property-allowlist` 也没有 `property-blocklist` 的映射元素是有效的，这意味着不会进行额外的过滤。

也可以在单个 `include:` 列表中混合使用字符串和映射，如下一个代码片段所示：

```yaml
Include:
- foo.yaml
- name: bar.yaml
  Property-blocklist:
  - do-not-include-this-one
  - or-this-one
```

也可以从子绑定中进行过滤，如下一个代码片段所示：

```yaml
include:
- name: bar.yaml
  Child-binding:
    Property-allowlist:
    - child-prop-to-allow
```

## 在 C 和 C++ 应用程序代码中访问设备树

Zephyr 设备树构建过程会生成一个 C 头文件，其中所有必需的设备树数据都通过宏 API 框架进行抽象。通过使用相应的 C 宏（称为该设备的节点标识符）来获取特定设备树节点的信息。从设备树到 `struct device` 定义的设备树构建过程有时被称为“设置设备的柴郡猫模型”[5]。这是一个基于刘易斯·卡罗尔的《爱丽丝梦游仙境》的隐喻，其中角色柴郡猫逐渐消失，只留下它的微笑。粗略地说，Zephyr 设置设备的方法涉及“摆弄设备树”，然后“与构建系统斗争”，以便在运行构建系统时，设备树“消失”，只剩下“设备”。

Zephyr 应用程序使用 API 来请求驱动程序在真实硬件上执行实际工作。API 位于 C 头文件中，驱动程序位于 C 文件中。图 9-10 示意性地展示了这一点。

![](img/600499_1_En_9_Fig10_HTML.jpg)

一个框图描述了应用程序代码、API 头文件和驱动程序实现之间的关系，说明了应用程序如何与设备驱动程序交互。

**图 9-10**

位于 C 头文件中的 API 和位于 .c 文件中的驱动程序

Zephyr 中关键的设备驱动程序抽象是，从设备的角度来看，一切都是 `struct device`，特定类型的 `struct device` 对应于特定类型的驱动程序。

应用程序将有一个 `.conf` Kconfig 文件，指定需要哪些驱动程序。对于支持的开发板，Zephyr 源代码中会有一个基础设备树。可以通过提供设备树覆盖文件来针对特定应用程序修改此基础设备树。最终的设备树由设备驱动程序源代码文件使用，这些文件将使用它来分配相应的 `struct device` 结构。应用程序代码中对设备的访问将通过指向实际设备结构实例的指针进行。

### 在应用程序中使用设备

要在应用程序中使用设备，有必要从应用程序设备树中“获取”一个节点标识符。有多种方法可以做到这一点，这些方法涉及使用设备树（DT）宏。如果已知设备树中节点的完整路径，则可以通过提供设备树中节点的完整路径来使用宏 `DT_PATH()`。宏 `DT_NODELABEL()` 可用于从节点标签获取节点标识符。节点标签通常由 SoC `.dtsi` 提供，它给出了与 SoC 数据手册匹配的节点名称，例如 `i2c1`、`spi2` 等。

`DT_ALIAS()` 宏可用于获取特殊 `/aliases` 节点属性的节点标识符。当实例号可用时，可以使用 `DT_INST()` 宏。还有其他方法，包括使用宏 `DT_CHOSEN()` 获取 `/chosen` 节点属性的节点标识符，或者使用 `DT_PARENT()` 和 `DT_CHILD()` 从某个给定的节点标识符开始获取父节点或子节点的节点标识符。

从编码的角度来看，引用同一节点的两个节点标识符是相同的，可以互换使用。这种丰富的宏“生态系统”是 TIMTOWODI（做事方法不止一种）的一个例子，发音为“tim tau dee”。

使用这些宏并不像乍看起来那么令人生畏。希望接下来的几个例子能说明各种 `DT_` 宏的使用是相当直接的。

本节探讨的例子基于 Zephyr 文档中的例子。

它们将基于以下 dts 示例代码片段：

```dts
/dts-v1/;
/ {
    aliases {
        sensor-controller = &i2c1;
    };
    soc {
        i2c1: i2c@40002000 {
            compatible = "vnd,soc-i2c";
            label = "I2C_1";
            reg = <0x40002000 0x1000>;
            status = "okay";
            clock-frequency = <100000>;
        };
    };
};
```

获取 `i2c@40002000` 节点标识符的可能方法是：

```c
DT_PATH(soc, i2c_40002000)
DT_NODELABEL(i2c1)
DT_ALIAS(sensor_controller)
DT_INST(x, vnd_soc_i2c) // 对于某个未知数 x。
```

使用 `DT_` 宏时，设备树名称中的非字母数字字符（如短划线（`-`）和 at 符号（`@`））会转换为下划线（`_`），并且 DTS 中的名称会转换为小写。

为避免错误，务必记住节点标识符不是值，并且节点标识符不能存储在变量中。

如下语句将导致编译器错误：

```c
void *i2c_0 = DT_INST(0, vnd_soc_i2c);
unsigned int i2c_1 = DT_INST(1, vnd_soc_i2c);
long my_i2c = DT_NODELABEL(i2c1);
```

给定变量：

```c
void *i2c_0;
unsigned int i2c_1;
long my_i2;
```

Zephyr 初始化这些变量的方法是使用 C 宏，例如：

```c
#define MY_I2C DT_NODELABEL(i2c1)
#define INST(i) DT_INST(i, vnd_soc_i2c)
#define I2C_0 INST(0)
#define I2C_1 INST(1)
```

`DT_NODE_HAS_PROP()` 宏可用于检查节点是否具有特定属性。例如，在前面显示的示例设备树的情况下：

# 设备树宏使用指南

`DT_NODE_HAS_PROP(DT_NODELABEL(i2c1), clock_frequency)` 展开为 `1`，而 `DT_NODE_HAS_PROP(DT_NODELABEL(i2c1), not_a_property)` 展开为 `0`。

## 属性读取 (`DT_PROP`)

`DT_PROP(node_id, property)` 宏可用于读取基本的整数、布尔值、字符串、数值数组和字符串数组属性。例如，前面示例中的 `clock-frequency` 属性值可以通过几种不同的方式读取：

```c
DT_PROP(DT_PATH(soc, i2c_40002000), clock_frequency)
DT_PROP(DT_NODELABEL(i2c1), clock_frequency)
DT_PROP(DT_ALIAS(sensor_controller), clock_frequency)
```

回想一下，DTS 属性 `clock-frequency` 在 C 中拼写为 `clock_frequency`，这是因为规则要求将特殊字符替换为下划线并将名称转换为全小写。

`DT_PROP()` 宏在字符串的情况下展开为字符串字面量，在布尔值的情况下展开为数字 0 或 1，例如：

```c
#define I2C1 DT_NODELABEL(i2c1)
DT_PROP(I2C1, status) /* 展开为字符串字面量 "okay" */
```

对于类型为 `array`、`uint8-array` 和 `string-array` 的属性，`DT_PROP()` 展开为一个数组初始化器。

对于以下示例设备树片段：

```c
foo: foo@1234 {
    a = <1000 2000 3000>; /* array */
    b = [aa bb cc dd]; /* uint8-array */
    c = "bar", "baz"; /* string-array */
};
```

可以如下访问其属性：

```c
#define FOO DT_NODELABEL(foo)
int a[] = DT_PROP(FOO, a); /* {1000, 2000, 3000} */
unsigned char b[] = DT_PROP(FOO, b);/* {0xaa, 0xbb, 0xcc, 0xdd} */
char* c[] = DT_PROP(FOO, c); /*{"foo", "bar"} */
```

Zephyr 提供了 `DT_PROP_LEN()` 宏来获取逻辑数组长度，例如：

```c
size_t a_len = DT_PROP_LEN(FOO, a); /* 3 */
size_t b_len = DT_PROP_LEN(FOO, b); /* 4 */
size_t c_len = DT_PROP_LEN(FOO, c); /* 2 */
```

但是，`DT_PROP_LEN()` 不能与特殊的 `reg` 或 `interrupts` 属性一起使用。

## 使用 `reg` 和 `interrupts` 属性

有一些专门（特定）的宏用于处理 `reg` 和 `interrupts` 属性。

### 处理 `reg` 属性

对于一个只有一个寄存器块的节点，可以使用 `DT_REG_ADDR(node_id)` 获取该节点的寄存器块地址，并使用 `DT_REG_SIZE(node_id)` 获取其大小。

当节点有多个寄存器块时，应改用宏 `DT_REG_ADDR_BY_IDX(node_id, idx)` 或 `DT_REG_SIZE_BY_IDX(node_id, idx)`。`DT_REG_ADDR_BY_IDX(node_id, idx)` 返回索引 `idx` 处寄存器块的地址，而 `DT_REG_SIZE_BY_IDX(node_id, idx)` 返回索引 `idx` 处寄存器块的大小。`idx` 参数必须是整数字面量，或者是一个无需任何算术运算即可展开为整数字面量的宏。特别地，`idx` 不能是变量。以下代码片段将导致编译器错误：

```c
for (size_t i = 0; i < DT_NUM_REGS(node_id); i++) {
    size_t addr = DT_REG_ADDR_BY_IDX(node_id, i);
}
```

### 处理 `interrupts` 属性

还有一些用于处理 `interrupts` 属性的宏。

给定一个节点标识符 `node_id`，可以使用 `DT_NUM_IRQS(node_id)` 获取该节点 `interrupts` 属性中中断说明符的总数。中断说明符可以通过宏 `DT_IRQ_BY_IDX(node_id, idx, val)` 访问，其中 `idx` 是 `interrupts` 数组中的逻辑索引，`val` 参数是中断说明符中某个单元的名称。

### `phandle` 相关宏

宏 `DT_PHANDLE()`、`DT_PHANDLE_BY_IDX()` 和 `DT_PHANDLE_BY_NAME()` 提供了一种将 `phandle` 转换为节点标识符的方法。

## 使用设备

需要掌握的技能包括：了解如何分配和配置设备，以及如何创建设备实例并在应用程序中使用它。为了便于说明，将考虑一个涉及博世 BME280 环境传感器和基于 nRF52840 的开发板的场景。BME280 是一款功能相当丰富的传感器，是“气象站”项目中的热门组件。它是一款湿度传感器，不仅能测量相对湿度，还能测量气压和环境温度。它专为移动应用和可穿戴设备而设计，在这些设备中，尺寸和低功耗是关键设计参数。该湿度传感器功耗低，并且在相当宽的温度范围内具有高精度。

用于处理 BME 传感器的覆盖文件可以按如下方式编写：

```c
&spi3 {
    compatible = "nordic,nrf-spim";
    status = "okay";
    cs-gpios = <&gpio0 13 0>;
    mysensor: bme280@0 {
        compatible = "bosch, bme280";
        label = "BME280";
        reg = <0>;
        spi-max-frequency = <1000000>;
    };
};
```

设备树中的节点根据其描述的硬件类型进行划分。在此示例中，`spi3` 节点描述了 `nordic, nrf-spim` 硬件。不同硬件元素的节点将具有不同的 `compatible` 属性。例如，对于 `mysensor: bme280`，需要描述连接到 SPI 总线的传感器设备是如何配置的。

Zephyr 文档提供了关于绑定的信息。API 文档的顶级网页位于 [Zephyr API Overview](https://docs.zephyrproject.org/latest/develop/api/overview.xhtml)。它有一个表格，列出了各种 Zephyr API，并提供了指向相关信息的链接。I2C 链接将带您进入 I2C 文档 API，其中包含 Zephyr I2C API 的详细信息。

关于绑定的信息可以在设备树绑定网页中找到，网址为 [Device Tree Bindings](https://docs.zephyrproject.org/latest/build/dts/api/bindings.xhtml)。该页面有一个包含硬件供应商索引的部分。点击供应商名称将显示该供应商的绑定列表。点击 Bosch Sensortec GmbH (`bosch`) 将进入一个子部分，其中包含指向各种博世传感器的链接，包括 `bosch,bme280`（在 SPI 总线上）和 `bosch,bme280`（在 I2C 总线上）。点击链接将进入一个页面，其中包含一个基本属性表和一个未从基本绑定文件继承的属性表。

对于 SPI 总线上的 `bosch,bme280`，基本属性表如下：

| 名称 | 类型 | 详情 |
| --- | --- | --- |
| `status` | 字符串 | 指示设备的操作状态。合法值：'ok'、'okay'、'disabled'、'reserved'、'fail'、'fail-sss' |
| `compatible` | 字符串数组 | 兼容字符串。此属性是必需的。 |
| `reg` | 数组 | 寄存器空间。此属性是必需的。 |
| `reg-names` | 字符串数组 | 每个寄存器空间的名称 |
| `interrupts` | 数组 | 设备的中断 |
| `interrupts-extended` | 复合类型 | 设备的扩展中断说明符 |
| `interrupt-names` | 字符串数组 | 每个中断的名称 |
| `interrupt-parent` | phandle | 中断控制器节点的句柄 |
| `label` | 字符串 | 描述设备的人类可读字符串（用作 `device_get_binding()` 参数）。此属性已弃用。 |
| `clock-names` | 字符串数组 | 每个时钟的名称 |
| `#address-cells` | 整数 | `reg` 属性中地址单元的数量 |
| `#size-cells` | 整数 | `reg` 属性中大小单元的数量 |

# 设备树属性参考

## 通用属性

| 名称 | 类型 | 详情 |
| :--- | :--- | :--- |
| `dmas` | `phandle-数组` | DMA 通道说明符 |
| `dma-names` | `字符串数组` | DMA 通道说明符的提供名称 |
| `io-channels` | `phandle-数组` | IO 通道说明符 |
| `io-channel-names` | `字符串数组` | 邮箱/IPM 通道说明符 |
| `mboxes` | `phandle-数组` | 邮箱/IPM 通道说明符 |
| `mbox-names` | `字符串数组` | 邮箱/IPM 通道说明符的提供名称 |
| `wakeup-source` | `布尔值` | 标识设备可用作唤醒源的属性。当提供此属性时，设备中会设置一个特定标志，告知系统该设备能够唤醒系统。默认情况下，具有唤醒能力的设备是禁用的（中断不会唤醒系统），但必要时可以在运行时启用。 |
| `power-domain` | `phandle` | 设备所属的电源域。当设备所属的电源域被挂起或恢复时，设备将收到通知。 |

## SPI 设备属性

对于 SPI 总线上的 Bosch BME280，节点特定属性表如下：

| 名称 | 类型 | 详情 |
| :--- | :--- | :--- |
| `friendly-name` | `字符串` | 描述传感器的人类可读字符串。可用于向主机操作系统区分同一型号的多个实例（例如，笔记本电脑中的盖子加速度计与底座加速度计）。 |
| `spi-max-frequency` | `整数` | 设备 SPI 接口的最大时钟频率，单位为 Hz。此属性是必需的。 |
| `duplex` | `整数` | 双工模式，全双工或半双工。默认情况下，始终为全双工，因此值为 0，这是迄今为止最常见的模式。请使用宏，而不是实际的枚举值；以下是对应列表（参见 `dt-bindings/spi/spi.h`）：`0` `SPI_FULL_DUPLEX`，`2048` `SPI_HALF_DUPLEX`。合法值：0, 2048 |
| `frame-format` | `整数` | Motorola 或 TI 帧格式。默认情况下，始终为 Motorola 格式，因此值为 0，这是迄今为止最常见的格式。请使用宏，而不是实际的枚举值；以下是对应列表（参见 `dt-bindings/spi/spi.h`）：`0` `SPI_FRAME_FORMAT_MOTOROLA`，`32768` `SPI_FRAME_FORMAT_TI`。合法值：0, 32768 |
| `supply-gpios` | `phandle-数组` | 控制设备电源的 GPIO 说明符。当设备有一个专用开关控制其电源时，应提供此属性。电源状态完全由设备驱动程序负责。与 `vin-supply` 对比。 |
| `vin-supply` | `phandle` | 控制设备电源的稳压器的引用。引用的设备树节点必须具有 `regulator` 兼容性。当设备电源由共享稳压器提供时，应提供此属性。电源状态取决于由该稳压器供电的所有设备的请求状态。与 `supply-gpios` 对比。如果同时提供了这两个属性，则必须在将 `supply GPIOS` 设置为活动状态之前请求稳压器，并且在释放稳压器之前必须将 `supply GPIOS` 设置为非活动状态。 |

## Nordic nRF SPIM 设备属性

Nordic nRF 处理器支持一种名为 EasyDMA 的 Nordic 专用 DMA（直接存储器访问）形式。带有 EasyDMA 的 SPI 主机是一个 `nordic,nrf-spim` 设备。该设备是一个 SPI 总线节点。上表中的基本属性是 SPI 设备的基础属性。下表总结了 Nordic nRF 系列 SPIM（带有 EasyDMA 的 SPI 主机）节点的节点特定属性。

| 名称 | 类型 | 详情 |
| :--- | :--- | :--- |
| `cs-gpios` | `phandle-array` | 要使用的片选 GPIO 数组。数组中的每个元素指定一个 GPIO。数组中的索引对应于该 CS GPIO 所控制的子节点。示例见下方代码块。子节点 `spi-device@0` 指定了一个 SPI 设备，其片选控制器为 `gpio0`，引脚 23，以及设备树 GPIO 标志 `GPIO_ACTIVE_LOW`。类似地，`spi-device@1` 的 CS GPIO 控制器为 `gpio1`，引脚 10，标志为 `GPIO_ACTIVE_LOW`。其他设备可以以相同方式配置。如果不确定标志单元，对于典型的 “CSn” 引脚，`GPIO_ACTIVE_LOW` 通常是安全的选择。如果中间硬件反转了发送到外设的信号，或者线路本身是高电平有效，则可以使用 `GPIO_ACTIVE_HIGH`。如果未定义此属性，则不会设置任何片选 GPIO。具有专用 CS 引脚的 SPI 控制器无需定义 `cs-gpios` 属性。 |
| `pinctrl-0` | `phandles` | 第一种状态的引脚配置。内容特定于所选引脚控制器驱动程序的实现。 |
| `pinctrl-1` | `phandles` | 第二种状态的引脚配置。内容特定于所选引脚控制器驱动程序的实现。 |
| `pinctrl-2` | `phandles` | 第三种状态的引脚配置。内容特定于所选引脚控制器驱动程序的实现。 |
| `pinctrl-3` | `phandles` | 第四种状态的引脚配置。内容特定于所选引脚控制器驱动程序的实现。 |
| `pinctrl-4` | `phandles` | 第五种状态的引脚配置。内容特定于所选引脚控制器驱动程序的实现。 |
| `pinctrl-names` | `string-array` | 为所提供的状态指定的名称。名称数量需要与状态数量匹配。 |
| `memory-regions` | `phandle-array` | 内存区域句柄列表 |
| `memory-region-names` | `string-array` | 名称列表，每个名称对应 `memory-region` 中的一个句柄 |

### Nordic 特定布尔与数值属性

| 名称 | 类型 | 详情 |
| :--- | :--- | :--- |
| `miso-pull-up` | `boolean` | 在 MISO 线上启用上拉 |
| `miso-pull-down` | `boolean` | 在 MISO 线上启用下拉 |
| `anomaly-58-workaround` | `boolean` | 启用针对 nRF52832 SoC SPIM PAN 58 异常的解决方法。必须与 `CONFIG_SOC_NRF52832_ALLOW_SPIM_DESPITE_PAN_58=y` 结合使用 |
| `rx-delay-supported` | `boolean` | 指示 SPIM 实例是否具有延迟 MISO 采样的能力。此属性需要在 SoC 级别的 DTS 文件中定义。 |
| `rx-delay` | `int` | 从 SCK 的采样边沿（取决于所使用的 `CPHA` 设置，为前沿或后沿）到实际采样 MISO 上的输入串行数据之间的 64 MHz 时钟周期（15.625 ns）延迟数。如果未设置 `rx-delay-supported` 属性，则此属性无效。合法值：0, 1, 2, 3, 4, 5, 6, 7 |
| `max-frequency` | `int` | SPI 外设可以驱动的最大数据速率，单位为 Hz。此属性必须在 SoC 级别的 DTS 文件中设置。此属性是必需的。 |
| `overrun-character` | `int` | 当 TX 缓冲区中的所有字节都已发送，但由于 RX 原因传输仍在继续时，使用溢出字符（ORC）。默认为 `0xff`（线路高电平），这是 SPI 传输中最常用的值。默认值：255 |
| `clock-frequency` | `int` | SPI 外设被驱动的时钟频率，单位为 Hz。 |

对于 `cs-gpios` 属性，必须给出片选的 GPIO 端口、引脚号和标志，例如，在以下代码片段中：

```
&spi3 {
    compatible = "nordic,nrf-spim";
    status = "okay";
    cs-gpios = <&gpio1 12 GPIO_ACTIVE_LOW>;
    mysensor: bme280@0 {
        compatible = "bosch, bme280";
        label = "BME280";
        reg = <0>;
        spi-max-frequency = <1000000>;
    };
};
```

在 `cs-gpios = <&gpio1 12 GPIO_ACTIVE_LOW>;` 这一行中：

*   `&gpio1` 指的是 GPIO 端口
*   `12` 是引脚号
*   `GPIO_ACTIVE_LOW` 是一个标志

从前面的代码片段可以推断，低电平有效驱动片选。Zephyr 有一个兼容 `bme280` 传感器的驱动程序，但该传感器并未内置于板卡中。该节点是总线控制器的子节点。对于 SPI 设备，有必要为特定传感器指定片选，这由 `reg` 属性处理。这里，`reg = <0>` 表示使用 `cs-gpios` 属性的索引 0。

`mysensor`（第 5 行）是一个节点标签……不要与 `label` 属性（第 6 行）混淆。在实现应用程序代码时，两者都可以用来获取设备指针。

以下代码片段展示了如何编写代码来获取设备结构体的指针，然后使用该设备。它展示了宏 `DEVICE_DT_GET` 和 `DT_NODELABEL` 宏的使用。

```
const struct device *dev = DEVICE_DT_GET(DT_NODELABEL(mysensor));
if (!device_is_ready(dev)) { return; }
struct sensor_value temp;
sensor_sample_fetch(dev);
sensor_channel_get (dev, SENSOR_CHAN_AMBIENT_TEMP, &temp);
printk("temperature in degrees C: %d.%06d\n", temp.val1, temp.val2);
```

如果在 nRF5 设备上使用 I2C 接口并使用 EasyDMA，则该节点将是 Nordic nRF 系列 TWIM（带有 EasyDMA 的 TWI 主机）的 “i2c” 总线节点，即 `nordic,nrf-twim`。此类节点的节点特定属性可以在 Zephyr 文档 [8] 和 nRF Connect SDK 文档 [9] 中找到。

连接到 I2C 总线控制器的 BME280 传感器的 overlay 如下所示：

```
&i2c0 {
compatible = "nordic, nrf-twim";
status = "okay";
sda_pin = ;
scl-pin = ;
mysensor: bme280@77 {
compatible = "bosch, bme280";
reg = ;
label = "BME280";
};
};
```

当设置连接到 I2C 总线的传感器设备时，该传感器是 I2C 总线控制器 `–` 的子节点，其中总线节点是 `i2c0`。BME280 节点具有与前面介绍的 SPI 示例相同的 `compatible`，但由于总线树层次结构，驱动程序将知道通信是针对 I2C 的，并且应使用 I2C。这里，`reg = <0x77>`，这是 `i2c0` 总线主机用于与传感器通信的地址。

使用前面的 overlay，使用 I2C 传感器的代码将与前面为 SPI 传感器显示的代码相同：

```
const struct device *dev = DEVICE_DT_GET(DT_NODELABEL(mysensor));
if (!device_is_ready(dev)) { return; }
struct sensor_value temp;
sensor_sample_fetch(dev);
sensor_channel_get (dev, SENSOR_CHAN_AMBIENT_TEMP, &temp);
printk("temperature in degrees C: %d.%06d\n", temp.val1, temp.val2);
```

## DEVICE_DT_GET 宏的工作原理概述

`DEVICE_DT_GET` 宏的调用展开过程如下所示：

```
const struct device *dev = DEVICE_DT_GET(DT_NODELABEL(mysensor));
```

展开为

```
const struct device *dev = (&__device_dt_ord_63);
```

要理解这一展开过程，有必要先了解实例编号与 `compatible` 属性的关系。

在文件 `zephyr/drivers/sensor/bme280/bme280.h` 中，定义了以下宏：

```
#define DT_DRV_COMPAT bosch_bme280
```

该值是一个标记（token），而非字符串。其基本思想是：每个驱动程序都对应一个 `compatible` 属性。

在文件 `zephyr/drivers/sensor/bme280/bme280.c` 中，可以找到以下代码片段：

```
#define BME280_DEFINE(inst)                                     \
static struct bme280_data bme280_data_##inst;             \
static const struct bme280_config bme280_config_##inst =  \
COND_CODE_1(DT_INST_ON_BUS(inst, spi),                  \
(BME280_CONFIG_SPI(inst)),              \
(BME280_CONFIG_I2C(inst)));                  \
\
PM_DEVICE_DT_INST_DEFINE(inst, bme280_pm_action);             \
\
DEVICE_DT_INST_DEFINE(inst,                               \
bme280_chip_init,                       \
PM_DEVICE_DT_INST_REF(inst),                \
&bme280_data_##inst,                    \
&bme280_config_##inst,                      \
POST_KERNEL,                             \
CONFIG_SENSOR_INIT_PRIORITY,                    \
&bme280_api_funcs);
/* 为设备树中每个状态为 "okay" 的节点创建 struct device。 */
DT_INST_FOREACH_STATUS_OKAY(BME280_DEFINE)
```

在上述来自 `bme280.c` 驱动程序的代码片段中，`BME280_DEFINE(inst)` 接收一个实例编号。`BME280_DEFINE` 宏被传递给宏 `DT_INST_FOREACH_STATUS_OKAY(BME280_DEFINE)`，然后该宏被展开。接着，其内部的宏会进一步展开。运行此宏的效果是为设备树中每个已启用（状态为 `okay`）的 BME280 节点分配一个设备。

展开宏

```
DEVICE_DT_INST_DEFINE(inst,                         \
bme280_chip_init,                \
PM_DEVICE_DT_INST_REF(inst),          \
&bme280_data_##inst,             \
&bme280_config_##inst,                \
POST_KERNEL,                     \
CONFIG_SENSOR_INIT_PRIORITY,                  \
&bme280_api_funcs);
```

涉及使用 `##` 连接运算符，其在此处的目的是生成具有唯一名称的全局变量，而唯一性实际上来源于设备树中的信息。

在驱动程序中，宏展开会产生类似如下的结果：

```
const struct device __device_dts_ord_63 = {
...
}
```

因此，全局变量标记中包含序号 63。

该序号是对设备树中节点进行枚举的结果。每个节点都会关联一个唯一的序号，这确保了设备会与名称唯一的全局变量相关联。

在多实例驱动程序应用中，会有多个来自不同设备树节点但具有相同 `compatible` 属性的不同 `struct device` 结构体。以下示例对此进行了说明，该示例涉及两个 `compatible` 属性，一个用于连接到 I2C 总线的设备，另一个用于连接到 SPI 总线的设备。

```
&spi3 {
/* ... */
onspi: bme280@0 {
compatible = "bosch, bme280";
label = "BME280";
reg = <0>;
spi-max-frequency = <1000000>;
};
};
```

驱动程序宏展开将导致在待编译的 C 文件中创建具有唯一名称的设备全局变量，如下所示：

```
const struct device __device_dts_ord_65 = {
...
}
const struct device __device_dts_ord_70 = {
...
}
```

## 设备树与序号概述

需要注意的是，实例编号与序号并非同一概念。在接下来的这个示例中，实例编号为 0 和 1。在应用程序中，宏展开将产生两个设备。以下宏展开

```c
const struct device
*spidev = DEVICE_DT_GET(DT_NODELABEL(onspi)),
*i2cdev = DEVICE_DT_GET(DT_NODELABEL(oni2c));
```

的结果如下：

```c
const struct device
*spidev = (&__device_dts_ord_70),
*i2cdev = (&__device_dts_ord_65);
```

设备树处理过程会生成一个头文件，该头文件预先声明了所有潜在的设备，因此应用程序开发者在获取这些设备的地址之前无需再自行声明。

从代码角度看，其结果与访问全局数据结构具有相同的开销。然而，基于宏的方法结合了分层配置语言，同时避免了因显式执行树遍历而带来的额外开销和性能损失。

总之，基于设备树的设计实现了以下成果：

*   设备树捕获了依赖关系，并且这些依赖信息在构建时即可获取。
*   序号捕获了设备树的依赖结构，并且这些依赖信息在预处理阶段即可获取。
    *   此外，还有用于查询节点正向和反向依赖关系的设备树 API。在设备结构中拥有依赖信息，使得可以在链接时控制设备初始化步骤的顺序，从而在应用程序运行时，设备能够按正确的顺序完成初始化。
*   了解设备依赖关系对于设备电源管理也至关重要，因为它有助于确保设备按正确顺序关闭，例如在进入休眠模式时。

### I2C 案例研究示例

本示例基于 X-NUCLEO-IKS01A2 板，这是一款用于 STM32 Nucleo 的运动 MEMS 和环境传感器扩展板，采用 Arduino UNO R3 连接器布局。它包含一系列传感器，即 LSM6DSL 3D 加速度计和 3D 陀螺仪、LSM303AGR 3D 加速度计和 3D 磁力计、HTS221 湿度和温度传感器以及 LPS22HB 压力传感器。X-NUCLEO-IKS01A2 通过 I²C 与 STM32 微控制器接口。

该板的图片如图 9-11 所示。

![图 9-11: X-NUCLEO-IKS01A2 板图片](img/600499_1_En_9_Fig11_HTML.jpg)

一张 ST Nucleo 开发板的照片，PCB 上有各种组件和连接器。

LSM6DSL 具有一个 I²C 传感器集线器，通过它，它可以作为连接到 `I2Caux` 总线的其他设备（从设备）的 I²C 主设备。此扩展板的 Zephyr 示例要求将板配置为模式 2（传感器集线器 I2C 模式）。在传感器集线器 I²C 模式下，LSM6DSL 通过 I²C 总线连接到外部主板；所有其他设备都是通过 `I2Caux` 连接到 LSM6DSL 的从设备。这需要通过设置板上的某些跳线来配置板，如图 9-12 所示，JP7：2-3（I²C1 = I²Cx）和 JP8：2-3（I²C1 = I²Cx）。

![图 9-12: 显示 LSM6DSL 设备 I2C 连接的原理图](img/600499_1_En_9_Fig12_HTML.jpg)

一个 STM32 Nucleo 板的框图，通过 I²C 总线连接到各种传感器 `LSM6DSL`、`LSM303AGR`、`LPS22HB`、`HTS221`、`DIL24`。

图 9-12 中的原理图说明了此场景中使用的逻辑配置。此处将要探讨的示例可在 Zephyr 源码 [6] 中找到。

此示例启用了 `LSM6DSL` 传感器，并且由于扩展板上的所有其他设备都连接到 `LSM6DSL`，因此 `LSM6DSL` 驱动程序被配置为传感器集线器模式（`CONFIG_LSM6DSL_SENSORHUB=y`），并且仅从 `LPS22HB` 和 `LSM303AGR` 中选择一个从设备（默认为 `LSM303AGR`）。应用程序代码定期显示以下传感器数据：作为主要选项的 `LSM6DSL` 6 轴加速度和角速度以及 `LSM6DSL` 3 轴磁场强度（来自 `LSM303AGR` 的磁力计）。还有一个次要选项，显示 `LSM6DSL` 环境温度和大气压力（来自 `LPS22HB`）。

可以通过运行以下命令来构建和烧录示例：

```bash
west build -p -b nucleo_f767zi  \
./zephyr/samples/shields/x_nucleo_iks01a2/sensorhub/
west flash --runner jlink
```

应用程序通过串行链路发送的输出将类似于以下内容：

```
X-NUCLEO-IKS01A2 sensor dashboard
LSM6DSL: Accel (m.s-2): x: 0.0, y: -0.5, z: 9.9
LSM6DSL: Gyro (dps): x: -0.014, y: -0.029, z: -0.516
LSM6DSL: Magn (gauss): x: 0.093, y: 0.059, z: -0.386
38:: lsm6dsl acc trig 7633
```

`prj.conf` 文件包含以下配置设置：

```ini
CONFIG_LOG=y
CONFIG_STDOUT_CONSOLE=y
CONFIG_I2C=y
CONFIG_SENSOR=y
CONFIG_SENSOR_LOG_LEVEL_DBG=y
CONFIG_LSM6DSL=y
CONFIG_LSM6DSL_TRIGGER_OWN_THREAD=y

# The LSM6DSL shub driver only permits one sensor

# connected at a time
CONFIG_LSM6DSL_SENSORHUB=y
CONFIG_LSM6DSL_EXT0_LPS22HB=n
CONFIG_LSM6DSL_EXT0_LIS2MDL=y
CONFIG_CBPRINTF_FP_SUPPORT=y
```

接下来显示用于此项目的 `CMakeLists.txt` 文件脚本：

```cmake
cmake_minimum_required(VERSION 3.20.0)

# This sample is specific to x_nucleo_iks01a2 shield. Enforce -DSHIELD option
set(SHIELD x_nucleo_iks01a2_shub)
find_package(Zephyr REQUIRED HINTS $ENV{ZEPHYR_BASE})
project(x_nucleo_iks01a2_sensorhub)
FILE(GLOB app_sources src/*.c)
target_sources(app PRIVATE ${app_sources})
```

以及项目的覆盖文件，该文件位于 `zephyr\boards\shields\x_nucleo_iks01a2\x_nucleo_iks01a2.overlay`

其内容如下所示：

```dts
&arduino_i2c {
hts221@5f {
compatible = "st,hts221";
reg = ;
label = "HTS221";
};
lps22hb-press@5d {
compatible = "st,lps22hb-press";
reg = ;
label = "LPS22HB";
};
lsm6dsl@6b {
compatible = "st,lsm6dsl";
reg = ;
label = "LSM6DSL";
irq-gpios = ; /*D4*/
};
lsm303agr-magn@1e {
compatible = "st,lis2mdl","st,lsm303agr-magn";
reg = ;
label = "LSM303AGR-MAGN";
irq-gpios = ;       /*A3*/
};
lsm303agr-accel@19 {
compatible = "st,lis2dh", "st,lsm303agr-accel";
reg = ;
label = "LSM303AGR-ACCEL";
irq-gpios = ;       /*A3*/
};
};
```

`zephyr\drivers\sensor\lsm6dsl` 目录包含 `lsm6dsl` 的驱动程序代码。它包含用于传感器功能、SPI 功能、I2C 功能和 I2C 集线器功能的 `.h` 文件和 `.c` 文件。最好在查阅相应的数据手册（包含 114 页的技术细节）[7] 时研究此代码，此处不再赘述。应用程序代码文件 `main.c` 如下所示。它遵循经典的嵌入式系统应用程序编程模式：首先初始化系统，然后进入无限的数据采集和显示循环。

```
#include 
#include 
#include 
#include 
#include 
#ifdef CONFIG_LSM6DSL_TRIGGER
static int lsm6dsl_trig_cnt;
static void lsm6dsl_trigger_handler(const struct device *dev, struct sensor_trigger *trig) {
    sensor_sample_fetch_chan(dev, SENSOR_CHAN_ALL);
    lsm6dsl_trig_cnt++;
}
#endif
#define LSM6DSL_DEVNAME      DT_LABEL(DT_INST(0, st_lsm6dsl))
void main(void) {
#ifdef CONFIG_LSM6DSL_TRIGGER
    int cnt = 1;
#endif
#ifdef CONFIG_LSM6DSL_EXT0_LPS22HB
    struct sensor_value temp, press;
#endif
#ifdef CONFIG_LSM6DSL_EXT0_LIS2MDL
    struct sensor_value magn[3];
#endif
    struct sensor_value accel[3];
    struct sensor_value gyro[3];
    const struct device *lsm6dsl =
        device_get_binding(LSM6DSL_DEVNAME);
    if (lsm6dsl == NULL) {
        printf("Could not get LSM6DSL device\n");
        return;
    }
    /* set LSM6DSL accel/gyro sampling frequency to 104 Hz */
    struct sensor_value odr_attr;
    odr_attr.val1 = 104;
    odr_attr.val2 = 0;
    if (sensor_attr_set(lsm6dsl, SENSOR_CHAN_ACCEL_XYZ,
            SENSOR_ATTR_SAMPLING_FREQUENCY, &odr_attr) < 0) {
        printk("Cannot set sampling frequency for accelerometer\n");
        return;
    }
    if (sensor_attr_set(lsm6dsl, SENSOR_CHAN_GYRO_XYZ,
            SENSOR_ATTR_SAMPLING_FREQUENCY, &odr_attr) < 0) {
        printk("Cannot set sampling frequency for gyro.\n");
        return;
    }
#ifdef CONFIG_LSM6DSL_TRIGGER
    struct sensor_trigger trig;
    trig.type = SENSOR_TRIG_DATA_READY;
    trig.chan = SENSOR_CHAN_ACCEL_XYZ;
    sensor_trigger_set(lsm6dsl, &trig, lsm6dsl_trigger_handler);
#endif
    while (1) { /* Get sensor samples */
#ifndef CONFIG_LSM6DSL_TRIGGER
        if (sensor_sample_fetch(lsm6dsl) < 0) {
            printf("LSM6DSL Sensor sample update error\n");
            return;
        }
#endif
        /* Get sensor data */
        sensor_channel_get(lsm6dsl,
            SENSOR_CHAN_ACCEL_XYZ, accel);
        sensor_channel_get(lsm6dsl, SENSOR_CHAN_GYRO_XYZ, gyro);
#ifdef CONFIG_LSM6DSL_EXT0_LPS22HB
        sensor_channel_get(lsm6dsl,
            SENSOR_CHAN_AMBIENT_TEMP, &temp);
        sensor_channel_get(lsm6dsl, SENSOR_CHAN_PRESS, &press);
#endif
#ifdef CONFIG_LSM6DSL_EXT0_LIS2MDL
        sensor_channel_get(lsm6dsl, SENSOR_CHAN_MAGN_XYZ, magn);
#endif
        /* Display sensor data and erase previous data */
        printf("\0033\014");
        printf("X-NUCLEO-IKS01A2 sensor dashboard\n\n");
        /* lsm6dsl accel */
        printf("LSM6DSL: Accel (m.s-2):"
               " x: %.1f, y: %.1f, z: %.1f\n",
               sensor_value_to_double(&accel[0]),
               sensor_value_to_double(&accel[1]),
               sensor_value_to_double(&accel[2]));
        /* lsm6dsl gyro */
        printf("LSM6DSL: Gyro (dps):"
               " x: %.3f, y: %.3f, z: %.3f\n",
               sensor_value_to_double(&gyro[0]),
               sensor_value_to_double(&gyro[1]),
               sensor_value_to_double(&gyro[2]));
#ifdef CONFIG_LSM6DSL_EXT0_LPS22HB
        printf("LSM6DSL: Temperature: %.1f C\n",
               sensor_value_to_double(&temp));
        printf("LSM6DSL: Pressure:%.3f kpa\n",
               sensor_value_to_double(&press));
#endif
#ifdef CONFIG_LSM6DSL_EXT0_LIS2MDL
        printf("LSM6DSL: Magn (gauss):"
               " x: %.3f, y: %.3f, z: %.3f\n",
               sensor_value_to_double(&magn[0]),
               sensor_value_to_double(&magn[1]),
               sensor_value_to_double(&magn[2]));
#endif
#ifdef CONFIG_LSM6DSL_TRIGGER
        printk("%d:: lsm6dsl acc trig %d\n",
               cnt++, lsm6dsl_trig_cnt);
#endif
        k_sleep(K_MSEC(2000));
    }
}
```

## 总结

本章介绍了 Zephyr RTOS 设备驱动模型以及设备树在其中扮演的关键角色。回顾了设备树语法，以及如何使用绑定文件（以 YAML 语法编写）来描述设备树内容必须遵守的规则（包括数据类型）。回顾了基于设备树的设备头文件的生成过程，以及这些文件在实际应用程序中的使用方法。还回顾了 I2C 和 SPI 协议的基础知识，最后探讨了一个涉及使用实际 I2C 传感器设备的应用示例。