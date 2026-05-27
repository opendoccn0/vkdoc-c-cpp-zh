# 8. 必备的网络套接字编程技能

在第 7 章“使用 C 编程处理进程间活动”中，我们学习了如何在系统上使用 Linux IPC 结构通过 C 编程实现进程间通信活动。在本章中，我们将学习如何使用 Linux 套接字编程在 C 语言中实现网络应用程序。我们将首先介绍互联网、TCP/IP 协议栈以及网络应用程序架构。接下来，你将学习如何使用诸如传输控制协议（TCP）和用户数据报协议（UDP）等基础传输协议来实现网络应用程序。具体来说，你将学习如何使用 TCP/UDP 套接字在 C 语言中实现客户端-服务器网络应用程序。

在实现网络应用程序之前，你将首先学习 TCP/UDP 客户端和服务器应用程序的结构。接着，你将通过探索 TCP 细节，学习使用 TCP 套接字实现可靠的网络应用程序。然后，你将探索 UDP 的重要性，并实践 UDP 套接字编程。你将通过基础动手活动来练习 TCP/UDP 套接字编程。

最后，你将学习如何使用诸如 `libpcap` 等开源 C 库来实现与检查 TCP/UDP 流量相关的应用程序。你将通过 C 编程实践实现基本的 TCP 流量检查和 UDP 流量检查的动手活动。本章主要涵盖以下主题：
1. TCP/IP 协议栈与网络应用快速入门
2. TCP 套接字编程
3. UDP 套接字编程
4. 用于监控和检查 TCP/UDP 应用流量的 C 编程方法

## TCP/IP 协议栈与网络应用快速入门

互联网由网络之网络构成。广义上讲，互联网包括接入网络、企业网络和互联网服务提供商（ISP）网络。接入网络其实就是你的家庭网络以及 Wi-Fi/移动网络。用户通过诸如 Wi-Fi 网络（家庭网络）和移动网络等接入网络连接到互联网。另一方面，企业网络有助于为大量用户提供各种服务。例如，大学、跨国公司会建立更大的网络来满足用户的互联网服务需求，并部署各种服务，如 Web 服务、电子邮件、电子商务服务器。这些服务器应可通过互联网访问，这意味着它们必须能从任何接入网络到达。这时就需要 ISP 网络，例如区域性和全球性的 ISP 网络，它们将所有网络互联起来。例如，家庭 Wi-Fi 网络或企业局域网与区域性 ISP 网络连接，而蜂窝或移动网络则与全球性 ISP 网络连接。

![展示网络连接性的示意图。图片显示了三个主要部分：家庭/移动网络、ISP 网络和企业网络。家庭/移动网络包括智能手机和连接到无线路由器的笔记本电脑等设备。ISP 网络由相互连接的路由器表示。企业网络的特点是一台服务器连接到多台计算机。所有部分都相互连接，展示了数据通过互联网的流动。](img/652338_1_En_8_Fig1_HTML.jpg)

图 8-1 简化的互联网

从图 8-1 中，观察一个简化的互联网基础设施和组件。

- 终端设备其实就是手机、笔记本电脑、计算机和服务器。这些设备有助于部署和访问互联网服务。例如，手机或笔记本电脑有助于访问互联网，而物理服务器则托管各种互联网服务，如电子邮件、Web 服务器、电子商务服务器。
- 互联设备，如交换机、Wi-Fi 接入点和路由器，有助于在互联网上转发或路由用户流量。这些设备有助于将各种网络连接在一起。具体来说，路由器作为建立互联网的一部分，有助于互联更大的网络。
- 通信信道，如无线频谱、以太网、光纤和光缆，有助于在设备之间建立连接。

接下来，我们将学习在 C 语言中实现网络应用程序所必需的互联网协议栈基础知识。

### TCP/IP 协议栈

互联网是一个复杂的基础设施，网络应用程序为了交换数据流量，需要遵循许多规则。这时，互联网标准 TCP/IP 协议栈就派上了用场，它用于在互联网上交换流量。互联网之父：文顿·瑟夫和罗伯特·卡恩，设计了用于在互联网上传输数据的 TCP/IP 协议栈。

#### TCP/IP 层

TCP/IP 协议套件通过以下五个重要层来处理网络应用数据交换的复杂性，并为数据交换制定了必要的规则，如图 8-2 所示。

![一张显示网络层列表的表格。最顶行是一个蓝色单元格，标注为“应用层”。下方交替使用浅蓝色和白色单元格，依次为：“传输层”、“网络层”、“数据链路层”和“物理层”。](img/652338_1_En_8_Fig2_HTML.jpg)

图 8-2 TCP/IP 协议栈

理解主机上协议栈的处理顺序非常重要。在发送端，数据通过从顶层（应用层）到底层（物理层）强制执行规则进行传输。另一方面，在接收端，数据通过检查规则从底层（物理层）到顶层（应用层）进行接收。

- **应用层**：定义特定于应用的规则，例如互联网上的消息类型、消息结构、消息交换顺序以及错误处理。
    - 它使用高级且用户可读的地址（例如主机名）来寻址发送方或接收方的网络应用。
    - 示例：`HTTP` 旨在处理 Web 应用的消息交换。
    - 示例：`SMTP` 旨在处理电子邮件消息交换。
- **传输层**：定义互联网上从源进程到目标进程的消息交换规则。它从应用层获取应用消息，并创建传输层特定的消息结构，以可靠的方式处理源网络应用和目标网络应用之间的消息交换。通常，传输层消息结构将网络应用的源端口号和目标端口号定义为地址；它设置用于可靠性检查的序列号和确认号、用于流量控制的接收缓冲区大小，以及用于连接和控制消息类型的标志。
    - 它使用 16 位端口号作为源或目标进程地址。
    - `TCP` 被定义为一种面向连接的协议，用于网络应用之间的可靠消息交换。它主要处理错误控制、流量控制和拥塞控制活动，以实现源网络应用和目标网络应用之间的可靠消息交换。
    - `UDP` 被定义为一种无连接协议，允许网络应用在消息大小、交换间隔和快速交付方面对消息交换进行精细控制，且开销较低。它不需要连接过程和可靠性算法来进行数据传输。但是，它不提供像 `TCP` 那样的可靠消息交换服务。
- **网络层**：定义互联网上从源主机到目标主机的消息交换规则。它获取传输层消息并创建网络层数据报，以便通过互联网从源主机传输到目标主机。它主要定义与网络设备寻址、数据报在互联网上的路由以及错误处理相关的规则。
    - `IP` 用于处理互联网设备地址管理和 `IP` 数据包的路由，以实现互联网消息交换。
        - 它使用 36 位数字作为源或目标 `IP` 地址。
    - 互联网控制消息协议（`ICMP`）用于处理源主机到目标主机消息交换过程中的错误。
- **数据链路层**：定义链路（或信道）访问规则以及互联网上节点到下一节点的消息交换规则。它获取网络层数据报并创建数据链路层帧，以便在数据从源到目标通过互联网传输期间，从一个节点传输到下一个节点。
    - 它使用 48 位数字作为源或目标介质访问控制（`MAC`）地址。
    - 它定义信道访问规则。
- **物理层**：定义与通过物理信道（例如无线或有线介质）传输数据相关的规则。

### TCP/IP 协议栈与网络交互

接下来，我们将学习 TCP/IP 层如何在互联网基础设施上工作。任何需要连接到互联网的主机（手机、笔记本电脑、计算机或服务器）和网络设备都必须安装 TCP/IP 协议栈。

#### 网络设备及其 TCP/IP 协议栈层

运行在主机上的网络应用可以使用 TCP/IP 层服务（如图 8-3 所示）和规则，通过互联网交换消息。例如，安装在手机上的 Web 浏览器想要访问 Web 服务器；它需要通过 TCP/IP 协议栈进行通信，以使用 `HTTP` 服务、`TCP` 服务、`IP` 服务和信道访问服务。通常，网络应用使用网络套接字作为通过互联网发送或接收消息的端点来连接 TCP/IP 协议栈。

类似地，路由器和交换机等互连设备也需要运行 TCP/IP 的部分协议栈（如图 8-3 所示），以支持端主机消息在互联网上转发。例如，网络交换机旨在建立局域网。要在局域网内交换消息，不需要路由服务；但是，它需要信道访问和节点到下一节点的消息传递服务。为了处理这些服务，交换机安装了数据链路层（`DLL`）和物理层（`PL`）协议。

![图表说明了客户端和服务器之间的网络通信过程。流程图显示了三个主要部分：客户端、两个网络节点和服务器。每个部分列出了 OSI 模型的各层：应用层、传输层、网络层、数据链路层和物理层。客户端和服务器部分包含所有层，而网络节点部分侧重于网络层、数据链路层和物理层。线条将客户端连接到网络节点，然后连接到服务器，表示数据传输路径。](img/652338_1_En_8_Fig3_HTML.jpg)

图 8-3 跨多个网络的源和目标网络流量交换

另一方面，要互连多个网络，除了 `DLL` 和 `PL` 之外，还需要路由服务。因此，路由器安装了网络层（`NL`）、`DLL` 和 `PL`。

#### 协议地址基础

协议地址是 `IP` 地址（32 位）和端口号（16 位）的组合。`IP` 地址用于在互联网上唯一标识网络设备（主机或服务器）。另一方面，端口号用于唯一标识网络主机上的网络应用（或进程）。在套接字编程中，我们称之为套接字地址。套接字是网络应用通过网络发送和接收消息的 API。当网络应用发送消息时，它使用 `IP` 地址通过网络到达特定主机，而端口号则用于在主机上标识唯一的网络应用以传递消息。通常，要为网络应用分配端口号，我们应该选择一个大于 1024 的唯一数字。因为小于 1024 的端口号是保留的且是特权端口号。接下来，我们将讨论 `IP` 地址的详细信息。

##### IP 地址

任何想要连接互联网并交换流量的设备，都必须被分配一个 `IP` 地址。为了简化网络设备的 `IP` 地址分配任务，`DHCP`（动态主机配置协议）客户端和服务器应用程序非常有用。网络设备运行 `DHCP` 客户端，通过联系 `DHCP` 服务器来获取一个唯一的 `IP` 地址并进行配置。`IPv4` 地址是分配给网络设备的一个 32 位唯一地址。除了 `IP` 地址之外，`DHCP` 服务器还会向网络设备提供以下重要的配置细节，以便其访问互联网：

- **唯一的 IP 地址和子网掩码**：在 `IPv4` 寻址中，一个 `IP` 地址块表示为 `a.b.c.d/n`，其中 `a.b.c.d` 定义了其中一个地址，`/n` 定义了子网掩码。
- **例如**：`205.24.37.39/28` 表示设备 `IP` 为 `205.24.37.39`，子网掩码为 28 位。
- **默认路由器 IP 地址**：它有助于将主机流量路由到互联网或其他网络。
- **DNS 服务器地址**：它有助于将主机名转换为 `IP` 地址。

让我们详细检查一个 `IP` 地址，以从无类别 `IP` 地址计算子网和主机地址，如图 8-4 所示。

![IP 地址示意图，显示 "205.24.37.39/28" 及其二进制表示 "11001101 00011000 00100101 00100111"。该图将子网部分高亮为 "Part 28 bits"，主机部分高亮为 "4 bits"。箭头指示子网和主机之间的划分。](img/652338_1_En_8_Fig4_HTML.jpg)

图 8-4 从无类别 `IP` 地址中提取子网和主机 ID

子网长度 “n” 表示从 32 位 `IP` 地址的最高有效位（`MSB`）开始，前 n 位用于计算子网地址。这意味着，从 `IP` (`205.24.37.39`) 来看，前 28 位（`MSB`）表示该 `IP` 地址的子网 (`205.24.37.32`)，而 32 位中剩余的 4 位用于计算主机标识符 (7)。

也可以使用以下公式计算属于某个子网的 `IP` 地址总数：`2^(32−n)`。在我们的例子中，`2^(32-28) = 16` 个地址。

子网的第一个地址可以通过将最右边的 `32 − n` 位设置为 0，并与给定的 `IP` 进行 `AND` 运算来计算，如下所示：

```
11001101 00011000 00100101 00100111
11001101 00011000 00100101 00100000
```

子网的第一个地址是 `205.24.37.32`。但是，此 `IP` 地址不能用于配置网络中的任何主机。它表示网络 `ID`。

子网的最后一个地址可以通过将最右边的 `32 − n` 位设置为 1，并与给定的 `IP` 进行 `AND` 运算来计算，如下所示：

```
11001101 00011000 00100101 00100111
11001101 00011000 00100101 00101111
```

子网的最后一个地址是 `205.24.37.47`。但是，此 `IP` 地址不能用于配置网络中的任何主机。它表示一个子网定向广播地址。它有助于在网络中发送广播消息。

了解互联网的公有和私有 `IP` 地址的详细信息也是必要的。

公有 `IP` 地址是有限的，需要向 ISP 购买。我们使用公有 `IP` 地址在互联网上托管服务。

另一方面，私有 `IP` 地址（如图 8-5 所示）可供所有网络免费用于其内部网络设备。这些地址有助于处理属于本地或内部网络的大量设备的寻址问题。

![表格显示私有网络 IP 地址范围。第一列列出网络前缀：10.0.0.0/24、172.16.0.0/20 和 192.168.0.0/16。第二列显示相应的 IP 地址范围：10.0.0.0 到 10.255.255.255、172.16.0.0 到 172.31.255.255 以及 192.168.0.0 到 192.168.255.255。](img/652338_1_En_8_Fig5_HTML.jpg)

图 8-5 私有 `IP` 网络和地址

私有 `IP` 地址用于为局域网或互联网设备分配网络地址。如果这些私有 `IP` 地址主机需要联系互联网上的公共服务器，则配置了网络地址转换（`NAT`）的私有网络路由器有助于将这些私有 `IP` 地址转换为公有 `IP`。以下是可用于互联网或局域网设备的私有 `IP` 地址块。

## TCP 套接字编程

传输控制协议（`TCP`）作为传输层的一部分实现，用于在互联网上提供可靠的数据交换。`TCP` 提供可靠的服务；它在网络应用程序之间强制执行以下重要规则。

![图示说明客户端和服务器之间的 TCP 三次握手过程。客户端从 "LISTEN" 状态开始，发送一个序列号为 x 的 SYN 数据包，转换到 "SYN SENT" 状态。服务器处于 "LISTEN" 状态，收到 SYN 后，进入 "SYN RCVD" 状态，并回复 SYN 和 ACK 数据包，序列号为 y，确认号为 x+1。客户端发送一个确认号为 y+1 的 ACK，建立连接。客户端和服务器都达到 "ESTAB" 状态。](img/652338_1_En_8_Fig6_HTML.jpg)

图 8-6 TCP 连接建立：三次握手过程

例如，一个 TCP 客户端和一个 TCP 服务器应用程序需要以可靠的方式交换数据，如图 8-6 所示；TCP 强制执行以下三个高级规则：
1. TCP 客户端和 TCP 服务器之间的连接建立规则
2. 通过确认进行数据交换的规则
3. TCP 客户端和 TCP 服务器之间的连接关闭规则

### TCP 规则

TCP 网络应用程序之间的数据交换涉及许多规则，以便在网络中进行可靠传输。在本节中，我们将讨论这些规则。首先，我们讨论 TCP 连接建立规则。

#### TCP 连接建立

TCP 连接建立涉及 TCP 客户端和 TCP 服务器之间的三次握手过程，如图 8-6 所示。此过程有助于在客户端和服务器之间建立可靠的数据交换配置（就数据交换的序列号、用于流量控制的接收方缓冲区大小达成一致，并估算合适的重传超时时间）。从图 8-6 中，我们应该检查三次握手消息中的以下细节：

1. TCP 客户端最初处于 `LISTEN` 状态。TCP 客户端通过发送一个序列号为 (x) 的 `SYN` 段开始与 TCP 服务器建立连接。然后，TCP 客户端进入 `SYNSENT` 状态。
2. TCP 服务器最初也处于 `LISTEN` 状态。TCP 服务器在接受连接后，进入 `SYN RCVD` 状态。它通过发送确认（`ACK`）为 `x+1` 来确认 TCP 客户端的序列号，并且服务器也发送其起始序列号为 y。
3. TCP 客户端在收到 TCP 服务器的 `ACK` 后，进入连接已建立（`ESTAB`）状态。TCP 客户端通过发送确认（`ACK`）为 `y+1` 来确认 TCP 服务器的序列号。然后，TCP 服务器在收到来自 TCP 客户端的 `ACK` 后，也进入连接已建立（`ESTAB`）状态。

在客户端和服务器成功建立连接后，它们就序列号和接收方缓冲区大小达成一致。此外，这还有助于估算客户端和服务器之间的往返时间，并设置合适的重传超时时间，以处理丢失 TCP 段的重传。

然后，客户端和服务器就可以开始以可靠的方式交换数据。因此，如果任何 TCP 数据或 `ACK` 丢失，TCP 会通过重传填充间隙，并在顺序错误的情况下根据序列号重新排序来处理。

## TCP 连接关闭

正如我们所观察到的，TCP 需要管理诸如序列号、计时器和缓冲区等重要细节；因此，在成功交换数据后，TCP 连接必须由相应的 TCP 应用程序关闭。因此，TCP 会优雅地释放各个 TCP 主机上这些与连接相关的资源，以优化计算和内存资源的利用。

TCP 连接关闭过程涉及四次握手，如图 8-7 所示：

![图示说明了客户端和服务器之间的 TCP 连接终止过程。客户端侧显示的状态有：ESTAB、FIN_WAIT_1、FIN_WAIT_2、TIMED_WAIT 和 CLOSED。服务器侧显示的状态有：ESTAB、CLOSE_WAIT、LAST_ACK 和 CLOSED。箭头指示了状态转换，并带有诸如 "FINbit=1, seq=x" 和 "ACKbit=1; ACKnum=x+1" 等标签，以表示 FIN 和 ACK 数据包的交换。](img/652338_1_En_8_Fig7_HTML.jpg)

图 8-7 TCP 连接关闭：四次握手过程

1.  TCP 客户端初始处于连接已建立状态。TCP 客户端希望通过发送一个带有序列号 (x) 的 FIN 段来关闭与 TCP 服务器的连接。然后，TCP 客户端进入 `FIN_WAIT_1` 状态，表示连接正在关闭。在此状态下，TCP 客户端不能再向 TCP 服务器发送任何数据。但是，在连接关闭过程中，它仍然可以接收数据。

2.  TCP 服务器初始也处于连接已建立状态。TCP 服务器在接收到 FIN 后，进入 `CLOSE_WAIT` 状态。它通过发送确认 (ACK) 为 x+1 来向 TCP 客户端确认，并且 TCP 服务器仍然可以发送任何待处理的数据。在收到 ACK 后，TCP 客户端进入 `FIN_WAIT_2` 状态，以允许 TCP 服务器发送任何剩余数据。

3.  在发送完剩余数据后，TCP 服务器通过发送一个带有序列号 (y) 的 FIN 段来关闭连接，并进入 `LAST_ACK` 已发送状态。此后，TCP 服务器不能再向 TCP 客户端发送任何数据。

4.  TCP 客户端在收到 FIN 后，进入 `TIMED_WAIT` 状态。TCP 客户端通过发送确认 (ACK) 为 y+1 来确认 TCP 服务器的序列号。然后，TCP 服务器在收到来自 TCP 客户端的 ACK 后，也将连接移至 `CLOSED` 状态。
    *   TCP 客户端在等待两倍的最大报文段生存时间后，将连接移至 `CLOSED` 状态。这有助于处理丢失的 ACK，并防止任何新的即时连接出现重复报文段问题。

接下来，我们将学习这些与连接建立、关闭和可靠性相关的规则是如何通过 TCP 头部嵌入到 TCP 协议中的，如图 8-8 所示。标准 TCP 头部大小为 20 字节。

![TCP 头部结构图。它包括源端口和目的端口字段，各 16 位。序列号和确认号各 32 位。头部长度为 4 位，后跟标志位：NU、A、P、R、S、F。接收窗口为 16 位。校验和与紧急指针各 16 位。选项和应用数据长度可变。头部总共 20 字节。](img/652338_1_En_8_Fig8_HTML.jpg)

图 8-8 TCP 头部及其字段

图 8-8 所示的 TCP 头部包含以下重要字段信息，用于处理连接建立、关闭、可靠性、流量控制和拥塞控制任务：

*   `源端口` (16 位)：指示发送方的网络应用进程端口号。
*   `目的端口` (16 位)：指示接收方的网络应用进程端口号。
*   `序列号` (32 位)：指示接收到的 TCP 报文段的起始字节地址。它帮助 TCP 接收方处理丢失的报文段和数据的重新排序。
*   `确认号` (32 位)：指示下一个应按序接收的 TCP 报文段的序列号。
*   `头部长度` (4 位)：TCP 头部长度可以在最小 20 字节到最大 60 字节之间变化。头部长度的值用于计算实际的头部长度。它有助于计算数据的实际偏移量。
*   `NU` (7 位)：未使用的位，用于未来扩展。
*   `ACK` (确认) 标志 (1 位)：A 表示该 TCP 报文段是一个 ACK 段，确认号用于确认数据的接收。
*   `P` (推送) 标志 (1 位)：指示接收方 TCP 立即将缓冲的数据交付给应用程序。
*   `SYN` (同步) 标志 (1 位)：S 表示该 TCP 报文段是一个连接建立段，称为 SYN 段。
*   `FIN` (结束) 标志 (1 位)：F 表示该 TCP 报文段是一个连接关闭段，称为 FIN 段。
*   `RST` (重置) 标志 (1 位)：R 表示该 TCP 报文段是一个连接重置段，称为 RST 段。它用于在检测到错误时终止正在进行的 TCP 连接。
*   `接收窗口大小` (16 位)：用于处理 TCP 发送方和接收方之间的流量控制。它具体指示了 TCP 接收方能够接受的最大数据量。
*   `校验和` (16 位)：用于错误检测，以确保传输过程中的数据完整性。
*   `紧急指针` (16 位)：与紧急标志结合使用，指向报文段内的紧急数据。
*   `选项` (可变长度)：TCP 选项有助于高带宽网络配置更大的窗口大小，并在数据交换期间启用选择性确认。例如：
    *   `窗口缩放`：在高带宽网络中，可以交换大小超过 65535 的数据段；在这种情况下，TCP 可以设置一个合适的窗口缩放因子，以乘以实际的接收窗口大小。
*   `选择性确认` (`SACK`)：有助于仅重传丢失的报文段。
*   `时间戳`：用于计算往返时间。
*   `选项列表结束`：用于指示选项列表的结束。
*   `无操作` (`NOP`)：用于将 TCP 报文段大小对齐到 32 位边界。

## TCP 套接字编程结构

TCP 客户端-服务器应用程序的实现涉及以下重要的系统调用。首先，我们将讨论通用的和 TCP 客户端特定的系统调用。

TCP 客户端在数据交换前需要与 TCP 服务器建立连接。为了建立 TCP 连接，按顺序使用以下系统调用。首先，我们使用以下系统调用来创建一个 TCP 套接字，如下所示：

```c
int tcp_ls = socket(AF_INET, SOCK_STREAM, 0);
```

`socket` 系统调用接受以下参数：

*   `域`（或协议族）：`AF_INET` 用于 IPv4，`AF_INET6` 用于 IPv6，或 `AF_UNIX` 用于 Unix 域套接字。
*   `类型`：`SOCK_STREAM` 用于可靠的、面向连接的通信（TCP），或 `SOCK_DGRAM` 用于无连接的通信（UDP）。
*   `协议`：指定在域内使用的特定协议。
    *   例如：在 `SOCK_STREAM` 下设置为 0，表示 TCP 套接字。
*   例如：在 `SOCK_DGRAM` 下设置为 0，表示 UDP 套接字。
*   当我们创建原始套接字时，必须指定套接字将接收的特定协议数据包。

`socket()` 系统调用返回一个新的 TCP 套接字描述符；TCP 网络应用程序使用它通过 TCP/IP 协议栈发送/接收数据，并以透明的方式访问所有底层协议栈层的服务。因此，网络应用程序消息可以通过互联网以可靠的方式进行交换。

创建套接字后，需要为其分配一个唯一的协议地址（IP 加端口号）。为了分配 IP 地址，使用以下 C 套接字地址结构：

```c
struct sockaddr_in {
short sin_family;
unsigned short sin_port;
struct in_addr sin_addr;
char sin_zero[8];
};
```

例如，要为服务器分配一个 TCP 协议地址，我们应该按如下方式定义：

```c
struct sockaddr_in server;
bzero(&server, sizeof(server));
server.sin_family = AF_INET;
```

要为服务器分配一个特定的端口号，我们应该按如下方式定义：

```c
server.sin_port = htons(12345);
```

要为服务器分配一个特定的 IP 地址，我们应该按如下方式定义：

```c
server.sin_addr.s_addr = inet_addr("127.0.0.1");
```

如果一台多宿主主机有多个网络接口，并且服务器需要监听所有 IP 地址，我们应该按如下方式定义：

```c
server.sin_addr.s_addr = INADDR_ANY;
server.sin_port = htons(12345);
```

在这里，我们注意到在分配协议地址时使用了 `htons` 或 `htonl` 函数。这些函数用于处理网络字节序和主机字节序不匹配的问题。使用这些函数可以在数据通过网络传输之前将主机数据转换为网络字节序。

接下来，使用 `bind` 系统调用，将套接字协议地址分配给套接字描述符：

`bind` 系统调用接受以下参数：

*   `套接字描述符`：由 `socket()` 返回的套接字描述符。
*   `指向 sockaddr 结构的指针`：`sockaddr_in` 用于 IPv4，或 `sockaddr_in6` 用于 IPv6。
*   `地址长度`：地址结构的大小。

当绑定到一个已使用的协议地址（IP+端口），或使用保留端口（如端口号 < 1024）时，`bind()` 调用会失败。因此，我们应该按如下方式处理这些错误：

```c
if (bind(tcp_ls, (const struct sockaddr *)&server, sizeof(server)) < 0)
{
    perror("Socket binding failed");
    close(tcp_ls);
    exit(EXIT_FAILURE);
}
```

接下来，让我们检查如何使用 `connect` 系统调用连接到 TCP 服务器。TCP 客户端使用 `connect` 系统调用与 TCP 服务器连接，以建立一个可靠的通信通道，该通道通过执行三次握手消息交换来建立，如图 8-7 所示。

```c
int connect(int sockfd, const struct sockaddr *addr, socklen_t addrlen);
```

`connect` 系统调用接受以下参数：

*   `sockfd`：由 TCP 客户端 `socket()` 系统调用返回的套接字描述符。
*   `addr`：指向包含 TCP 服务器协议地址的套接字地址结构的指针。
*   `addrlen`：服务器地址结构的大小。

默认情况下，`connect` 以阻塞模式工作。这意味着在 TCP 客户端和 TCP 服务器之间的三次握手完成之前，此系统调用会阻塞。它返回以下内容：

*   连接建立成功时，`connect()` 返回 0。
*   失败时，`connect()` 返回 -1 并设置 `errno` 变量以指示特定错误。以下是应处理的常见错误：
    *   `ETIMEDOUT`：连接超时时，将引发此错误。
*   `ECONNREFUSED`：当没有 TCP 服务器在指定的端口地址上监听时，将引发此错误。
*   `EHOSTUNREACH`：当不存在具有指定 IP 地址的 TCP 服务器时，将引发此错误。
*   `ENETUNREACH`：当不存在到达 TCP 服务器 IP 网络的路由时，将引发此错误。
*   `EINPROGRESS`：对于非阻塞套接字，如果 TCP 服务器和 TCP 客户端之间的三次握手正在进行中，将返回此错误。

对于 UDP 应用程序，UDP 客户端也可以调用 `connect` 系统调用。但是，这不会导致 UDP 客户端和 UDP 服务器之间交换任何握手消息。因此，UDP 客户端可以使用 `send()` 和 `recv()` 或 `read()` 和 `write()` 系统调用，而无需为每次操作指定目标地址。

接下来，我们将讨论用于设置 TCP 服务器的特定系统调用：第一个系统调用是 `listen`。`listen` 系统调用接收一个 TCP 服务器套接字，将其置于被动状态，并准备服务器接受来自 TCP 客户端的连接。

`listen()` 系统调用接受以下参数：

*   `sockfd`（套接字文件描述符）：这是一个 TCP 套接字描述符。
*   `Backlog`（积压）：TCP 服务器管理两个队列来处理 TCP 连接。当任何新的 TCP 客户端连接请求到达时，首先将客户端连接请求放入未完成连接队列；完成三次握手后，连接完成的套接字将被放入已完成连接队列。`Backlog` 值表示已完成和未完成队列的总队列长度。

接下来，我们将讨论用于从 TCP 服务器接受 TCP 客户端连接以处理三次握手过程的系统调用：

```c
int accept(int sockfd, struct sockaddr *addr, socklen_t *addrlen);
```

`accept` 系统调用接受以下参数：

*   `sockfd`：TCP 服务器监听套接字描述符
*   `addr`：指向客户端 `sockaddr` 结构的指针，用于将客户端的协议地址复制到其中
*   `addrlen`：存储客户端地址的实际大小

`accept` 返回以下三个重要值：

*   `已连接套接字`：在与 TCP 客户端成功完成三次握手后，返回已连接的套接字
*   `addr`：客户端协议地址被复制到此指针
*   `addrlen`：客户端协议地址长度

TCP 客户端的 `connect` 系统调用向 TCP 服务器发起三次握手。然后，TCP 服务器通过 `accept()` 系统调用接受握手过程。一旦三次握手完成，它会返回一个已连接的套接字描述符，用于与客户端交换数据。默认情况下，`accept()` 是一个阻塞调用；它会阻塞，直到 TCP 客户端和 TCP 服务器之间的三次握手完成。

如果监听套接字配置为非阻塞模式，并且没有待处理的连接，`accept()` 将返回一个错误（例如，`EWOULDBLOCK` 或 `EAGAIN`）。

接下来，让我们讨论用于通过套接字交换数据的系统调用。首先，让我们讨论如何通过 TCP 套接字发送数据：

```c
ssize_t send(int sockfd, const void *buf, size_t len, int flags);
```

`send` 系统调用接受以下参数，通过连接套接字交换数据。默认情况下，它以阻塞模式工作。这意味着，在发送几个字节之前，`send` 会阻塞；成功返回时，它指示已发送的字节数。因此，要发送特定长度的消息，需要使用剩余数据多次调用 `send` 系统调用。如果监听套接字设置为非阻塞模式，也可以以非阻塞模式使用它。`send` 系统调用接受以下参数：

## TCP Socket 系统调用与程序结构

### send() 系统调用

`send()` 系统调用用于向已连接的套接字发送数据。其参数如下：

*   `sockfd`：已连接的套接字描述符。
*   `buf`：指向包含待发送消息的字符缓冲区的指针。
*   `len`：消息的长度（以字节为单位）。
*   `flags`：一个标志位掩码，用于修改 `send()` 调用的行为。例如：
    *   要发送带外数据，应设置 `MSG_OOB` 标志。
    *   要防止在连接断开时生成 `SIGPIPE` 信号，应设置 `MSG_NOSIGNAL`。

`send()` 系统调用的返回值：

*   成功时，`send()` 返回实际发送的字节数。
*   返回 -1 时，它会设置 `errno` 变量以指示具体错误。

在使用 `send()` 时，我们应该处理以下常见错误：

*   `EPIPE`：当对端已关闭其 TCP 连接时，将返回此错误。
*   `EAGAIN` 或 `EWOULDBLOCK`：如果设置了非阻塞模式，并且没有可用的发送缓冲区空间来发送任何数据，将返回此错误。
*   `ECONNRESET`：如果对端 TCP 连接关闭，将返回此错误。
*   `EDESTADDRREQ`：如果是无连接套接字且未设置对端地址，将返回此错误。
*   `ENOTCONN`：如果是无连接套接字且套接字未连接，将返回此错误。
*   `EBADF`：传入了无效的套接字描述符。

例如：

```c
#include <sys/socket.h>
#include <errno.h>
#include <unistd.h>
ssize_t sc = send(sockfd, buf, len, 0);
if (sc == -1)
{
    if (errno == EPIPE)
    {
        //处理对端 TCP 连接关闭错误
    }
    else if (errno == EAGAIN || errno == EWOULDBLOCK)
    {
        //处理非阻塞模式下的错误
    }
    else
    {
        //处理无连接套接字错误
    }
} else if (sc < len)
{
    //处理部分数据已发送的逻辑
} else
{
    //处理全部数据已发送的逻辑
}
```

### recv() 系统调用

`recv()` 系统调用用于从已连接的套接字接收数据。默认情况下，它以阻塞模式工作。这意味着，在接收到几个字节之前，`recv` 会阻塞；成功返回时，它指示已接收的字节数。因此，要接收特定长度的消息，需要使用剩余数据多次调用 `recv` 系统调用。如果监听套接字设置为非阻塞模式，也可以以非阻塞模式使用它们。

```c
ssize_t recv(int sockfd, const void *buf, size_t len, int flags);
```

`recv()` 系统调用接受以下参数：

*   `sockfd`：已连接的套接字描述符。
*   `buf`：指向用于存放接收数据的缓冲区的指针。
*   `len`：要接收到缓冲区中的数据大小。
*   `flags`：可选的标志，用于修改调用的行为。
    *   `MSG_WAITALL` 用于阻塞，直到接收到全部数据。

`recv()` 系统调用的返回值：

*   成功时，`recv()` 返回实际接收到的字节数。
    *   返回 0 表示连接已关闭。
*   返回 -1 时，它会设置 `errno` 变量以指示具体错误。
*   如果指定了 `MSG_WAITALL` 标志，则等待接收全部数据。

在使用 `recv()` 时，我们应该处理以下常见错误：

*   `EAGAIN` 或 `EWOULDBLOCK`：如果设置了非阻塞模式，并且接收缓冲区中没有可用数据，将返回此错误。
*   `ECONNRESET`：如果对端 TCP 连接关闭，将返回此错误。
*   `ENOTCONN`：如果是无连接套接字且套接字未连接，将返回此错误。
*   `EBADF`：传入了无效的套接字描述符。
*   `EINTR`：在接收到任何数据之前，`recv()` 调用被信号中断。在这种情况下，应用程序通常应重试 `recv()` 调用。

例如：

```c
ssize_t sc = recv(sockfd, buf, len, 0);
if (sc == -1)
{
    if (errno == EINTR)
    {
        //重试接收数据
    }
    else if (errno == EAGAIN || errno == EWOULDBLOCK)
    {
        //处理非阻塞模式下的错误
    }
    else
    {
        //处理连接重置或描述符错误
    }
} else if (sc < len)
{
    //处理部分数据已接收的逻辑
} else
{
    //处理全部数据已接收的逻辑
}
```

### close() 和 shutdown() 系统调用

数据交换结束后，需要关闭套接字以释放连接资源。`close()` 会递减套接字描述符的引用计数（共享该套接字描述符的进程数），当所有进程都关闭该套接字且其引用计数达到零时，将启动 TCP 四次挥手。

`close()` 调用接受以下参数：

*   `sockfd`：要关闭的套接字的文件描述符。

关闭时，会通过向对端发送一个 FIN 段来启动 TCP 连接终止的四次挥手序列。在四次挥手进行期间，关闭发起方可以在连接完全关闭前发送任何剩余的缓冲数据。但是，如果使用超时时间为零的套接字选项 `SO_LINGER`，则可以丢弃任何剩余的缓冲数据并重置连接。如果使用具有特定超时值的套接字选项 `SO_LINGER`，则 `close` 会等待，直到剩余的缓冲数据被发送或超时到期。我们将在下一章讨论各种 TCP 套接字选项。

`shutdown()` 系统调用用于禁用套接字上的发送、接收或两者。

`shutdown()` 调用接受以下参数：

*   `sockfd`：要关闭的套接字的文件描述符。
*   `SHUT_RD`：禁用套接字上的进一步接收。
*   `SHUT_WR`：禁用套接字上的进一步发送。
*   `SHUT_RDWR`：禁用套接字上的进一步发送和接收。

**注意**：作为错误处理的一部分，我们在少数地方调用了 `exit()` 系统调用。`exit` 系统调用会结束进程并释放其所有资源，例如内存、文件和套接字描述符。因此，无需再调用 `close()`。

### TCP 服务器和客户端程序结构

接下来，在练习 TCP 套接字编程之前，我们将学习 TCP 服务器和客户端程序结构。

#### 通用 TCP 服务器程序结构

首先，我们将介绍一个通用的 TCP 服务器程序结构。这个 TCP 服务器结构是一种迭代式服务器结构，意味着它以迭代方式处理多个客户端，而非并行处理。

*   创建一个 TCP 套接字。
*   将 TCP 套接字与服务器 IP 和端口号绑定。
*   在 TCP 套接字上监听。
*   在一个无限循环中，执行以下操作：
    *   接受 TCP 客户端连接并返回已连接客户端的套接字描述符。
    *   使用已连接的 TCP 套接字与 TCP 客户端交换数据。
    *   处理数据交换过程中的错误。
    *   数据交换完成后关闭客户端连接。

```c
//包含网络、套接字和地址相关的头文件
#include <sys/socket.h>
#include <netinet/in.h>
#include <arpa/inet.h>
#include <unistd.h>
#include <string.h>
#include <stdio.h>
#include <stdlib.h>
#define PORT 12345
#define BUF_SIZE 10
int main()
{
    int tcp_ls, tcpc_cs;
    struct sockaddr_in server, client;
    socklen_t slen;
    char buf[BUF_SIZE];
    //创建一个 TCP 套接字
    tcp_ls = socket(AF_INET, SOCK_STREAM, 0);
    if (tcp_ls < 0)
    {
        //处理套接字错误
    }
    //绑定 IP 和端口
    bzero(&server, sizeof(server));
    server.sin_family = AF_INET;
    server.sin_addr.s_addr = INADDR_ANY; // 在所有可用接口上监听
    server.sin_port = htons(PORT);
    if (bind(tcp_ls, (const struct sockaddr *)&server, sizeof(server)) < 0)
    {
        //处理绑定错误
    }
    //在套接字上监听
    if (listen(tcp_ls, 10) < 0)
    {
        //处理监听错误
    }
    printf("服务器正在监听端口 %d...\n", PORT);
    slen = sizeof(client);
    //等待客户端连接
    while (1)
    {
        //获取已连接的套接字
        tcpc_cs = accept(tcp_ls, (struct sockaddr *)&client, &slen);
        if (tcpc_cs < 0)
        {
            //处理接受连接错误
        }
        printf("已接受来自 %s:%d 的连接\n", inet_ntoa(client.sin_addr), ntohs(client.sin_port));
        //使用已连接的套接字进行数据交换
        while(1)
        {
            ssize_t rcnt = recv(tcpc_cs, buf, sizeof(buf) - 1, 0);
            //处理接收错误和连接终止
            ssize_t scnt = send(tcpc_cs, buf, strlen(buf), 0);
            //处理发送错误和连接终止
        }
    }
    close(tcp_ls);
    return 0;
}
```

接下来，我们将学习如何使用多进程 TCP 服务器并行处理多个客户端。

#### 多进程 TCP 服务器程序结构

首先，我们将介绍一个通用的 TCP 服务器程序结构：

*   创建一个 TCP 套接字。
*   将 TCP 套接字与服务器 IP 和端口号绑定。
*   在 TCP 套接字上监听。
*   在一个无限循环中，执行以下操作：
    *   接受 TCP 客户端连接并返回已连接客户端的套接字描述符。
    *   使用 `fork` 启动一个新进程来处理新的客户端请求。
        *   在父进程中，关闭已连接客户端的套接字；在子进程中，关闭监听套接字。
        *   在子进程中，使用已连接的 TCP 套接字与 TCP 客户端交换数据。
        *   处理数据交换过程中的错误。
        *   数据交换完成后关闭客户端连接。
    *   退出时关闭服务器套接字。

示例：这里我们只展示了连接处理部分，因为其余部分是通用的。

```c
while (1)
{
    tcp_cs = accept(tcp_ls, (struct sockaddr *)&client, &client_len);
    if (tcp_cs < 0)
    {
        //处理接受连接错误
    }
    printf("已接受来自 %s:%d 的连接\n", inet_ntoa(client.sin_addr), ntohs(client.sin_port));
    //创建一个新进程来处理新的客户端请求
    pid_t cpid=fork();
    if (cpid<0)
    {
        //处理 fork 错误
    }
    else if (cpid==0)
    {
        close(tcp_ls);
        while(1)
        {
            //处理客户端数据交换
        }
    }
    else  //父进程
    {
        close(tcp_cs);
        wait(NULL); //等待客户端终止
    }
}
close(tcp_cs);
close(tcp_ls);
return 0;
```

#### 通用 TCP 客户端程序结构

我们将介绍一个通用的 TCP 客户端程序结构：

*   创建一个 TCP 套接字以连接 TCP 服务器。
*   将 TCP 套接字与服务器 IP 和端口号绑定。
*   向 TCP 服务器协议地址发送连接请求。
*   在一个无限循环中，执行以下操作：
    *   使用 TCP 服务器套接字与 TCP 客户端交换数据。
    *   处理数据交换过程中的错误。
    *   数据交换完成后关闭客户端连接。

```c
#include <sys/socket.h>
#include <netinet/in.h>
#include <arpa/inet.h>
#include <unistd.h>
#define BUF_SIZE 10
#define SERVER_IP_ADDRESS "127.0.0.1"
#define PORT_NUMBER 12345
int main()
{
    int tcp_cs;
    struct sockaddr_in server_address;
    char buf[BUF_SIZE];
    //创建一个 TCP 套接字
    tcp_cs = socket(AF_INET, SOCK_STREAM, 0);
    if (tcp_cs == -1)
    {
        //处理套接字错误
    }
    //绑定 TCP 服务器的 IP 和端口地址
    server_address.sin_family = AF_INET;
    server_address.sin_port = htons(PORT_NUMBER);
    server_address.sin_addr.s_addr = inet_addr(SERVER_IP_ADDRESS);
    //连接到 TCP 服务器
    if (connect(tcp_cs, (struct sockaddr *)&server_address, sizeof(server_address)) == -1)
    {
        //处理连接错误
    }
    printf("已连接到服务器 %s:%d\n", SERVER_IP_ADDRESS, PORT_NUMBER);
    //使用已连接的套接字进行数据交换
    while(1)
    {
        ssize_t scnt = send(tcp_cs, buf, strlen(buf), 0);
        //处理发送错误和连接终止
        ssize_t rcnt = recv(tcp_cs, buf, sizeof(buf) - 1, 0);
        //处理接收错误和连接终止
    }
    close(tcp_cs);
    return 0;
}
```

### TCP 套接字编程实践

在本节中，我们将进行以下动手练习：

*   实现 TCP 客户端和 TCP 服务器程序以连续交换消息。
*   消息应从示例文本文件中读取。
*   处理与数据交换相关的错误，例如文件结束、套接字连接、接受、发送和接收。

#### 用于等待消息的 TCP 服务器程序

首先，我们将介绍 TCP 服务器程序结构：

*   TCP 服务器将执行以下任务：
    *   设置一个 TCP 套接字并与协议地址绑定。
    *   打开一个 `sample.txt` 文件（示例内容：`abcdefghij\nabcdefghij\nabcdefghij\nabcdefghij\n`）。
    *   在一个循环中，等待 TCP 客户端连接请求。
        *   显示已连接客户端的协议地址（IP+端口）。
        *   在一个无限循环中，等待接收来自 TCP 客户端的消息。
            *   然后，TCP 服务器从 `sample.txt` 中读取指定长度（例如 10）的文本消息。
            *   将文本作为回复发送给 TCP 客户端。
            *   重复上述过程，直到文件内容读取完毕。
            *   文件内容读取完毕后，关闭 TCP 客户端连接。
    *   退出时，关闭 TCP 服务器套接字。

我们在 `itcps.c` 中实现以下程序：

```c
#include <sys/socket.h>
#include <netinet/in.h>
#include <arpa/inet.h>
#include <unistd.h>
#include <string.h>
#include <stdio.h>
#include <stdlib.h>
#include <errno.h>
#include <sys/wait.h>
#define BUF_SIZE 10
#define PORT 12346
int main()
{
    int tcp_ls, tcpc_cs;
    struct sockaddr_in server, client;
    socklen_t slen;
    FILE *fptr;
    char buf[BUF_SIZE];
    tcp_ls = socket(AF_INET, SOCK_STREAM, 0);
    if (tcp_ls < 0)
    {
        perror("套接字创建失败");
        exit(EXIT_FAILURE);
    }
    bzero(&server, sizeof(server));
    server.sin_family = AF_INET;
    server.sin_addr.s_addr = INADDR_ANY;
    server.sin_port = htons(PORT);
    if (bind(tcp_ls, (struct sockaddr *)&server, sizeof(server)) < 0)
    {
        perror("绑定失败");
        close(tcp_ls);
        exit(EXIT_FAILURE);
    }
    if (listen(tcp_ls, 10) < 0)
    {
        perror("监听失败");
        close(tcp_ls);
        exit(EXIT_FAILURE);
    }
    printf("服务器正在监听端口 %d...\n", PORT);
    slen = sizeof(client);
    while (1)
    {
        tcpc_cs = accept(tcp_ls, (struct sockaddr *)&client, &slen);
        if (tcpc_cs < 0)
        {
            perror("接受连接失败");
            continue;
        }
        printf("已接受来自 %s:%d 的连接\n", inet_ntoa(client.sin_addr), ntohs(client.sin_port));
        fptr = fopen("sample.txt", "r");
        if (fptr == NULL)
        {
            perror("打开文件失败");
            close(tcpc_cs);
            continue;
        }
        while (1)
        {
            ssize_t rcnt = recv(tcpc_cs, buf, BUF_SIZE - 1, 0);
            if (rcnt < 0)
            {
                if (errno == EINTR) continue;
                perror("接收数据出错");
                break;
            }
            else if (rcnt == 0)
            {
                printf("客户端已断开连接或发生错误。\n");
                break;
            }
            buf[rcnt] = '\0';
            printf("客户端: %s %zd\n", buf, rcnt);
            ssize_t bytesRead = fread(buf, 1, BUF_SIZE - 1, fptr);
            if (bytesRead > 0)
            {
                buf[bytesRead] = '\0';
                if (send(tcpc_cs, buf, strlen(buf), 0) == -1)
                {
                    perror("发送数据时出错");
                    break;
                }
                printf("已发送: %s\n", buf);
            }
            else
            {
                printf("文件已关闭\n");
                fclose(fptr);
                break;
            }
        }
        close(tcpc_cs);
    }
    close(tcp_ls);
    return 0;
}
```

使用以下命令编译并执行代码：

```
#gcc itcps.c -o its
#./its
服务器正在监听端口 12346...
已接受来自 127.0.0.1:41244 的连接
客户端: abcdefghij 10
已发送: abcdefghij
客户端:
abcdefghi 10
已发送:
abcdefghi
客户端: abcdefghij 10
已发送: j
abcdefgh
客户端: j
abcdefgh 10
已发送: ij
abcdefg
客户端:
abcdefghi 10
已发送: hij
客户端: ij
abcdefg 10
文件已关闭
客户端已断开连接或发生错误。
```

观察以下细节：

*   当客户端连接时，会显示客户端 IP + 端口。
*   一旦客户端开始发送消息，服务器就会为每条消息发送回复，直到 `sample.txt` 中包含文本消息。
*   文件关闭时，客户端连接将被关闭。

## 用于消息交换的 TCP 客户端程序

TCP 客户端程序结构：
*   TCP 客户端将执行以下任务：
    *   设置 TCP 套接字并与协议地址绑定
    *   打开一个 `sample.txt` 文件（示例内容：`abcdefghij\nabcdefghij\nabcdefghij\nabcdefghij\n`）
    *   与 TCP 服务器建立连接
    *   在一个无限循环中：
        *   客户端从 `sample.txt` 中读取指定长度（例如 10）的文本消息。
        *   将该文本作为请求消息发送给 TCP 客户端。
        *   接收来自 TCP 服务器的响应并显示。
        *   重复上述过程，直到文件内容读取完毕。
        *   文件内容读取完毕后，关闭 TCP 客户端连接。

我们在 `itcpc.c` 中实现以下程序：

```c
#include 
#include 
#include 
#include 
#include 
#include 
#include 
#include 
#include 
#define PORT_NUMBER 12346
#define SERVER_IP_ADDRESS "127.0.0.1"
#define BUF_SIZE 10
int main()
{
int tcp_cs;
struct sockaddr_in server_address;
FILE *fptr;
char buf[BUF_SIZE];
char buf2[10];
fptr = fopen("sample.txt", "r");
if (fptr == NULL)
{
printf("Error: Could not open file.\n");
return 1;
}
tcp_cs = socket(AF_INET, SOCK_STREAM, 0);
if (tcp_cs == -1)
{
perror("Error creating socket");
exit(EXIT_FAILURE);
}
server_address.sin_family = AF_INET;
server_address.sin_port = htons(PORT_NUMBER);
server_address.sin_addr.s_addr = inet_addr(SERVER_IP_ADDRESS);
if (connect(tcp_cs, (struct sockaddr *)&server_address, sizeof(server_address)) == -1)
{
perror("Error connecting to server");
exit(EXIT_FAILURE);
}
printf("Connected to server %s:%d\n", SERVER_IP_ADDRESS, PORT_NUMBER);
while (fread(buf,1, BUF_SIZE, fptr)>0)
{
printf("Line1:%s", buf);
if (send(tcp_cs, buf, strlen(buf), 0) == -1)
{
perror("Error sending data");
break;
}
printf("Sent: %s\n", buf);
ssize_t rcnt = recv(tcp_cs, buf2, sizeof(buf2), 0);
if (rcnt == EINTR)
{
perror("Error receiving data");
continue;
}
if (rcnt == 0)
{
perror("closing connection");
exit(EXIT_FAILURE);
}
buf2[rcnt] = '\0';
printf("Received: %s %d\n", buf2,rcnt);
}
fclose(fptr);
printf("End of the file");
close(tcp_cs);
return 0;
}
```

使用以下命令在另一个终端中编译并执行代码：

```bash
#gcc itcpc.c -o itc
#./itc
Connected to server 127.0.0.1:12346
Sent: abcdefghij
Received: abcdefghij 10
Sent:
abcdefghiabcdefghij
Received:
abcdefghi 10
Sent: j
abcdefgh
abcdefghi
Received: j
abcdefgh 10
Sent: ij
abcdefgj
abcdefgh
Received: ij
abcdefg 10
End of the file
```

观察以下细节：
*   当客户端连接时，会显示客户端 IP + 端口
*   一旦客户端开始发送消息，服务器会为每条消息发送回复，直到 `sample.txt` 中包含文本消息
*   文件关闭时，客户端连接也将关闭

`itcps.c` 的实现支持以迭代方式处理客户端请求。因此，如果你在两个终端中并行运行两个 TCP 客户端，你仍会观察到 TCP 服务器仅按顺序处理请求。我们建议读者自行测试以加深理解。

接下来，让我们学习如何使用多进程 TCP 服务器并行处理多个客户端请求。

## 多进程 TCP 服务器程序

多进程 TCP 服务器程序任务：
*   TCP 服务器将执行以下任务：
    *   设置 TCP 套接字并与协议地址绑定
    *   打开一个 `sample.txt` 文件
    *   在一个循环中等待 TCP 客户端连接请求；对于每个新的 TCP 客户端连接请求：
        *   显示已连接客户端的协议地址（IP+端口）
        *   使用 `fork` 创建一个新进程
        *   `fork` 之后，监听套接字和已连接套接字由父进程和子进程共享。
        *   父进程关闭已连接套接字，并使用 `waitpid` 以非阻塞模式等待子进程终止
        *   子进程关闭监听套接字，并使用已连接套接字处理 TCP 客户端消息交换，具体如下：
            *   在一个无限循环中，等待接收来自 TCP 客户端的消息：
            *   然后，TCP 服务器从 `sample.txt` 中读取指定长度的文本消息。
            *   将该文本作为回复发送给 TCP 客户端。
            *   重复上述过程，直到文件内容读取完毕。
            *   文件内容读取完毕后，关闭 TCP 客户端连接。
    *   退出时关闭 TCP 服务器套接字

为了实现这一点，我们将对 `itcps.c` 进行以下主要修改，并将其保存为 `mtcps.c`。使用以下代码替换迭代服务器的 `while (1)` 循环代码：

```c
while (1)
{
tcpc_cs = accept(tcp_ls, (struct sockaddr *)&client, &client_len);
if (tcpc_cs 0)
{
printf("Line1:%s", buf);
if (send(tcpc_cs, buf, strlen(buf), 0) == -1)
{
perror("Error sending data");
break;
}
printf("Sent: %s\n", buf);
ssize_t rcnt = recv(tcpc_cs, buf, sizeof(buf) - 1, 0);
if (rcnt == 0)
{
printf("Client disconnected or error occurred.\n");
break;
}
}
else
{
printf("File closed\n");
fclose(fptr);
exit(0);
}
}
}
else
{
close(tcpc_cs);
int stat;
waitpid(-1,&stat,WNOHANG);
}
}
```

按如下方式测试多进程 TCP 服务器：
*   首先启动多进程 TCP 服务器
*   启动两个 TCP 客户端后，观察以下现象：
    *   服务器在处理第一个 TCP 客户端的同时接受第二个 TCP 客户端。
    *   服务器使用两个进程并行响应两个客户端。
    *   TCP 客户端终止后，服务器仍在运行并等待新的客户端。

```bash
#gcc mtcps.c -o mts
#./mts
Server listening on port 12346...
Connection accepted from 127.0.0.1:55962
Client: abcdefghij
Sent: abcdefghij
Client: abcdefghij
Sent:
abcdefghi
Connection accepted from 127.0.0.1:55966
Client: abcdefghij
Sent: abcdefghij
Client:
abcdefghi
Sent: j
abcdefgh
Client: abcdefghij
Sent:
abcdefghi
Client: j
abcdefgh
Sent: ij
abcdefg
Client:
abcdefghi
Sent: j
abcdefgh
Client: ij
abcdefg
Sent: hij
Client: j
abcdefgh
Sent: ij
abcdefg
Client disconnected or error occurred.
Accept failed: Socket operation on non-socket
Client: ij
abcdefg
Sent: hij
Client disconnected or error occurred.
Accept failed: Socket operation on non-socket
```

启动多进程 TCP 服务器后，修改 TCP 客户端代码，在打印接收到的消息之前引入 `sleep()`。然后使用 `gcc` 命令按如下方式启动两个 TCP 客户端：
*   在两个终端中启动两个 TCP 客户端后，观察以下现象：
    *   服务器在处理第一个 TCP 客户端的同时接受第二个 TCP 客户端
    *   服务器使用两个进程并行响应两个客户端
    *   文件内容读取完毕后，客户端终止

```bash
Client-1:
#gcc itcpc.c -o itc
#./itc
Connected to server 127.0.0.1:12346
Sent: abcdefghij
Received: abcdefghij 10
..
Received: hij

End of the file
Client-2:
#./itc
Connected to server 127.0.0.1:12346
Sent: abcdefghij
Received: abcdefghij 10
..
Received: hij

End of the file
```

在本节中，我们学习了如何实现基本的 TCP 客户端-服务器应用程序。我们成功实现并测试了迭代式和多进程 TCP 服务器。关于可靠性测试和更多 TCP 选项，我们将在下一章中探讨。接下来，我们将探索 UDP 套接字编程。

## UDP 套接字编程

UDP 协议作为传输层的一部分实现，是一种低开销的协议。与 TCP 不同，UDP 被称为无连接协议。UDP 应用在发送数据前无需建立连接。因此，UDP 应用可以立即发送数据，而无需承受连接建立延迟。此外，在 UDP 应用的数据交换过程中，无需等待确认。这些特性使得 UDP 网络应用能够精细控制数据交换的时机和数据大小。许多有趣的网络应用，例如域名系统（DNS）、DHCP、简单网络管理协议（SNMP）、广播和多播应用，都使用 UDP。我们可以总结出使用 UDP 协议的以下优点：
*   连接管理开销更低
*   适合快速传输短消息
*   没有因等待确认和流量控制任务而产生的延迟问题
*   由于协议本身无额外开销，头部开销更小（仅 8 字节）
*   UDP 服务器可以处理更多客户端
*   适合对丢包容忍的应用，例如多媒体网络应用

然而，由于缺乏可靠性协议实现细节，UDP 协议存在以下主要缺点：
*   不可靠的数据交换
*   UDP 应用可能用大量流量淹没网络
*   UDP 应用可能导致安全攻击

由于 UDP 的简单性，其协议开销远低于 TCP。UDP 协议主要为其应用提供以下服务：
*   从源网络进程到目标网络进程的消息传递
*   以数据报（作为一个整体单元）的形式发送或接收消息
*   源和目标应用寻址
*   接收数据时的错误检查

UDP 协议规则体现在其头部中，如图 8-9 所示。

![数据包结构图，显示头部和应用数据。头部为 8 字节，分为四个 16 位字段：源端口、目标端口、长度和校验和。应用数据紧随其后，长度可变。](img/652338_1_En_8_Fig9_HTML.jpg)

图 8-9 UDP 头部及其字段

我们来讨论 UDP 头部字段的详细信息：
*   源端口：长度为 16 位，标识源 UDP 进程地址。
*   目标端口：长度为 16 位，标识目标 UDP 进程地址。
*   长度：长度为 16 位，用于检查 UDP 消息（头部+应用数据或有效载荷）的总长度。
*   校验和：长度为 16 位，用于检测 UDP 消息（头部和数据）的损坏。校验和由 UDP 发送方计算并发送，UDP 接收方使用它来验证传输过程中数据的完整性。

### C 语言中的 UDP 套接字编程

在本节中，我们将学习与 UDP 套接字编程相关的系统调用。以下是实现 UDP 网络应用所需的基本系统调用：
*   创建 UDP 套接字
*   为 UDP 套接字分配 UDP 协议地址
*   使用无连接或有连接套接字进行数据交换
*   使用 UDP 套接字发送和接收 UDP 数据报

使用 `socket` 系统调用创建 UDP 套接字，如下所示：

```c
int ufd;
if ((ufd = socket(AF_INET, SOCK_DGRAM, 0)) < 0)
{
perror("socket creation failed");
exit(EXIT_FAILURE);
}
```

成功创建 UDP 套接字后，它会返回一个 UDP 数据报套接字描述符，网络应用将使用该描述符来交换 UDP 数据报。

接下来，使用套接字地址结构为 UDP 套接字分配协议地址（IP 地址和端口号），如下所示：

```c
struct sockaddr_in server;
memset(&server, 0, sizeof(server));
server.sin_family = AF_INET;
server.sin_addr.s_addr =inet_addr("172.16.80.34");
server.sin_port = htons(12345);
```

接下来，将协议地址（IP 地址和端口号）绑定到 UDP 套接字，如下所示：

```c
if (bind(ufd, (const struct sockaddr *)&server, sizeof(server)) < 0)
{
perror("bind failed");
exit(EXIT_FAILURE);
}
```

UDP 应用可以使用 `connect` 或不使用 `connect` 与另一个 UDP 对等端通信。让我们了解有连接和无连接 UDP 应用数据交换之间的区别。

#### 面向连接套接字对 UDP 客户端的重要性

与 TCP 应用类似，UDP 应用也可以使用 `connect`、`send` 和 `recv` 系统调用进行数据交换。但与 TCP 使用 `connect` 系统调用相比，存在以下显著差异：
*   当 UDP 客户端使用 `connect` 连接到 UDP 服务器协议地址时，不会有握手过程，也不保证数据交换的可靠性。
*   `Connect` 帮助 UDP 客户端接收和处理 ICMP 错误，例如连接重置。
*   在与同一服务器通信时，`Connect` 通过消除不必要的路由表查找，有助于更快的数据交换。
*   此外，UDP 应用可以再次调用 `connect` 来断开与先前对等端协议地址的连接，或连接到新的对等端协议地址。
*   当 UDP 客户端使用 `connect` 连接到 UDP 服务器协议地址时：UDP 客户端只能从该 UDP 服务器地址接收数据，无法从任何其他协议地址接收数据。

UDP 客户端与 UDP 服务器交换数据时，不需要连接。但是，要与对等 UDP 网络应用交换数据，必须填充目标协议地址（IP+端口）。因此，对于 UDP 应用的数据交换，不能使用 `send` 和 `recv`，而必须使用 `sendto` 和 `recvfrom` 系统调用来处理网络应用之间的数据交换。我们将在下一节讨论这些系统调用。

#### UDP 流量交换系统调用

如果 UDP 客户端使用的是面向连接的套接字，那么它可以像 TCP 应用程序一样使用 `send` 和 `recv` 系统调用。另一方面，如果 UDP 客户端使用的是无连接套接字，那么它应通过填充目标协议地址来使用以下系统调用。

`sendto()` 系统调用用于通过套接字发送数据。具体来说，它用于通过 UDP 套接字或原始套接字，以数据报的形式发送数据，并附带目标 IP 地址和端口号。默认情况下，它以阻塞模式工作；也可以设置为非阻塞模式。这意味着，在成功返回之前，`sendto` 会阻塞直到发送了若干字节，返回值指示已发送的字节数。因此，要发送特定长度的消息，需要使用剩余数据多次调用 `sendto` 系统调用。

```
ssize_t sendto(int sockfd, const void *buf, size_t len, int flags,
               const struct sockaddr *dest_addr, socklen_t addrlen);
```

`sendto()` 接受以下参数：

*   `sockfd`：配置了目标协议地址的 UDP 套接字描述符
*   `buf`：包含待发送数据的缓冲区地址
*   `len`：待发送数据的大小
*   `flags`：要修改 `sendto` 的默认行为，我们可以设置合适的标志
    *   设置 `MSG_DONTWAIT` 以实现非阻塞操作
*   `dest_addr`：指向包含目标地址和端口的套接字地址结构的指针
*   `addrlen`：`dest_addr` 结构的大小

`sendto()` 的返回值：

*   成功时，返回已发送的字节数。
*   失败或出错时，返回 -1 并在 `errno` 中设置错误码。

`sendto()` 应处理以下错误：

*   `EAGAIN` 或 `EWOULDBLOCK`：当设置了非阻塞模式，且没有可用的发送缓冲区空间来发送任何数据时，将返回此错误。
*   `EMSGSIZE`：当超过最大 UDP 数据包大小时，将引发此错误。
*   `EAFNOSUPPORT`：当套接字不支持该地址族时（例如，尝试在仅支持 IPv4 的套接字上发送到 IPv6 地址），将引发此错误。
*   `EINVAL`：当传递了无效的套接字描述符或长度时。
*   `EACCES`：当在没有权限的情况下使用非特权端口号作为协议地址的一部分时，将引发此错误。
    *   例如，端口号 < 1024 是保留的。
*   `EHOSTUNREACH`：当不存在具有指定 IP 地址的 UDP 对等端时，将引发此错误。
*   `ENETUNREACH`：当不存在到达 UDP 对等端 IP 网络的路由时，将引发此错误。

例如，要从客户端向 UDP 服务器套接字发送 UDP 消息，以下代码片段很有用：

```
while (1)
{
  ..
  char msg[10];
  printf("Enter Server Message\n");
  scanf("%s",msg);
  strcat(msg,"\n");
  msg[strlen(msg)]='\0';
  sendto(ufd, (const char *)msg, strlen(msg), 0,
         (const struct sockaddr *)&server, len);
  ..
}
```

接下来，检查如何从网络应用程序通过 UDP 套接字接收数据。`recvfrom()` 用于从 UDP 套接字或原始套接字接收数据。网络应用程序还可以接收数据报的源 IP 地址和端口号，并将其复制到套接字地址结构中。默认情况下，它以阻塞模式工作；也可以设置为非阻塞模式。这意味着，在接收到若干字节之前，`recvfrom` 会阻塞；成功返回时，返回值指示已接收的字节数。因此，要接收特定长度的消息，需要使用剩余数据或合适的标志 `MSG_WAITALL` 多次调用 `recvfrom` 系统调用。

```
ssize_t recvfrom(int sockfd, void *buf, size_t len, int flags,
                 struct sockaddr *src_addr, socklen_t *addrlen);
```

`recvfrom()` 接受以下参数：

*   `sockfd`：用于接收数据的 UDP 套接字描述符
*   `buf`：用于存储接收数据的缓冲区地址
*   `len`：待接收数据的大小
*   `flags`：要修改 `recvfrom` 的默认行为，我们可以设置合适的标志
    *   设置 `MSG_WAITALL` 以等待直到接收到指定长度的数据
*   `src_addr`：指向包含源地址和端口（待复制）的套接字地址结构的指针
*   `addrlen`：`src_addr` 结构的大小

`recvfrom()` 的返回值：

*   成功时，返回已接收的字节数。
*   失败或出错时，返回 -1 并在 `errno` 中设置错误码。

`recvfrom()` 应处理以下错误：

*   `EAGAIN` 或 `EWOULDBLOCK`：当设置了非阻塞模式，且缓冲区中没有可读数据时，将返回此错误。
*   `ECONNRESET`：对于面向连接的套接字，在接收数据时，如果对等连接已关闭，则将引发此错误。
*   `ETIMEDOUT`：基于套接字选项 `SO_RCVTIMEO`，等待接收数据的最大超时时间。
*   `EINTR`：在接收到任何数据之前，`recvfrom()` 调用被信号中断。在这种情况下，应用程序通常应重试 `recvfrom()` 调用。
*   `EBADF`：提供的套接字描述符无效。
*   `ENOMEM` 或 `ENOBUFS`：当没有足够的内存或缓冲区空间来处理接收操作时，将引发此错误。

例如，要从 UDP 服务器地址接收 UDP 消息，以下代码片段很有用：

```
while (1)
{
  ..
  len = sizeof(server);
  mlen = recvfrom(ufd, (char *)buffer, 10, 0,
                  (struct sockaddr *)&server, &len);
  if (mlen < 0)
  {
    perror("recvfrom failed");
    exit(EXIT_FAILURE);
  }
  buffer[mlen] = '\0';
  printf("Server message from %s:%d: %s\n",
         inet_ntoa(server.sin_addr), ntohs(server.sin_port), buffer);
  ..
}
```

最后，在数据交换之后，UDP 套接字可以按如下方式关闭：

```
close(ufd);
```

### C 语言中的 UDP 套接字编程

在实践 UDP 编程之前，我们首先讨论通用的 UDP 服务器和客户端程序结构。

#### 通用 UDP 服务器程序结构

通用的 UDP 服务器程序结构包含以下步骤：

*   创建一个 UDP 套接字
*   将 UDP 套接字与服务器 IP 和端口号绑定
*   在一个无限循环中执行以下操作
    *   使用 UDP 套接字与 UDP 客户端进行流量交换
    *   处理数据交换期间的错误
    *   在数据交换后关闭客户端连接

```
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include <arpa/inet.h>
#include <sys/socket.h>

//Define server port and buffer size
#define SRV_PORT 12345
#define BUF_SIZE 1024

int main()
{
    int ufd;
    struct sockaddr_in server, client;
    char buffer[BUF_SIZE];

    //create a UDP socket
    if ((ufd = socket(AF_INET, SOCK_DGRAM, 0)) < 0)
    {
        perror("socket creation failed");
        exit(EXIT_FAILURE);
    }

    //bind IP and port number to UDP server
    memset(&server, 0, sizeof(server));
    server.sin_family = AF_INET;
    server.sin_addr.s_addr = INADDR_ANY;
    server.sin_port = htons(SRV_PORT);
    if (bind(ufd, (const struct sockaddr *)&server, sizeof(server)) < 0)
    {
        perror("bind failed");
        exit(EXIT_FAILURE);
    }

    //wait for incoming messages and respond
    printf("UDP Server listening on port %d...\n", SRV_PORT);
    socklen_t len;
    ssize_t mlen;

    while (1)
    {
        len = sizeof(client);
        mlen = recvfrom(ufd, (char *)buffer, BUF_SIZE - 1, 0,
                        (struct sockaddr *)&client, &len);
        //handle recv data errors
        ..

        char msg[1024];
        sendto(ufd, (const char *)msg, strlen(msg), 0,
               (const struct sockaddr *)&client, len);
        //handle send data errors
        ..
    }

    close(ufd);
    return 0;
}
```

#### 通用 UDP 无连接客户端程序结构

一个通用的 UDP 客户端程序结构包含以下步骤：

*   创建一个 UDP 套接字
*   在服务器套接字地址结构中，为 UDP 套接字分配服务器 IP 和端口号
*   在一个无限循环中，执行以下操作：
    *   使用 `sendto` 和 `recvfrom` 系统调用，通过 UDP 套接字与 UDP 客户端交换流量
    *   处理数据交换过程中的错误
    *   数据交换后关闭客户端套接字

```
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include <arpa/inet.h>
#include <sys/socket.h>

//分配 UDP 服务器 IP 和端口
#define SRV_IP "127.0.0.1"
#define SRV_PORT 12345
#define BUFFER_SIZE 1024

int main()
{
    int ufd;
    ssize_t scnt,rcnt;
    struct sockaddr_in server;
    char buffer[BUFFER_SIZE];
    socklen_t server_len = sizeof(server);

    //创建一个 UDP 套接字
    ufd = socket(AF_INET, SOCK_DGRAM, 0);
    if (ufd < 0)
    {
        perror("创建套接字错误");
        exit(EXIT_FAILURE);
    }

    //在服务器地址结构中分配 UDP 服务器 IP 和端口
    memset(&server, 0, sizeof(server));
    server.sin_family = AF_INET;
    server.sin_port = htons(SRV_PORT);
    if (inet_pton(AF_INET, SRV_IP, &server.sin_addr) <= 0)
    {
        perror("无效地址/地址不受支持");
        close(ufd);
        exit(EXIT_FAILURE);
    }

    //在一个无限循环中交换数据
    while(1)
    {
      ..
      scnt = sendto(ufd, buffer, strlen(buffer), 0,
                    (const struct sockaddr *)&server, sizeof(server));
      //处理发送数据错误
      rcnt = recvfrom(ufd, buffer, BUFFER_SIZE - 1, 0,
                      (struct sockaddr *)&server, &server_len);
      //处理接收数据错误
    }

    close(ufd);
    printf("套接字已关闭。\n");
    return 0;
}
```

接下来，我们将学习如何在两个进程之间访问一个 FIFO 文件，如下所示。

#### 通用 UDP 面向连接客户端程序结构

一个通用的 UDP 客户端程序结构包含以下步骤：

*   创建一个 UDP 套接字
*   在服务器套接字地址结构中，为 UDP 套接字分配服务器 IP 和端口号
*   连接到 UDP 服务器 IP
*   在一个无限循环中，执行以下操作：
    *   使用 `send` 和 `recv` 系统调用，通过 UDP 套接字与 UDP 客户端交换流量
    *   处理数据交换过程中的错误
    *   数据交换后关闭客户端套接字

```
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include <arpa/inet.h>
#include <sys/socket.h>

//分配 UDP 服务器 IP 和端口
#define SRV_IP "127.0.0.1"
#define SRV_PORT 12345
#define BUFFER_SIZE 1024

int main()
{
    int ufd;
    ssize_t scnt,rcnt;
    struct sockaddr_in server;
    char buffer[BUFFER_SIZE];
    socklen_t server_len = sizeof(server);

    //创建一个 UDP 套接字
    ufd = socket(AF_INET, SOCK_DGRAM, 0);
    if (ufd < 0)
    {
        perror("创建套接字错误");
        exit(EXIT_FAILURE);
    }

    //在服务器地址结构中分配 UDP 服务器 IP 和端口
    memset(&server, 0, sizeof(server));
    server.sin_family = AF_INET;
    server.sin_port = htons(SRV_PORT);
    if (inet_pton(AF_INET, SRV_IP, &server.sin_addr) <= 0)
    {
        perror("无效地址/地址不受支持");
        close(ufd);
        exit(EXIT_FAILURE);
    }

    //连接到 UDP 服务器
    if (connect(ufd, (const struct sockaddr *)&server, sizeof(server)) < 0)
    {
        perror("连接失败");
        exit(EXIT_FAILURE);
    }

    //在一个无限循环中交换数据
    while(1)
    {
      ..
      scnt = send(ufd, buffer, strlen(buffer), 0);
      //处理发送数据错误
      rcnt = recv(ufd, buffer, BUFFER_SIZE - 1, 0);
      //处理接收数据错误
    }

    close(ufd);
    printf("套接字已关闭。\n");
    return 0;
}
```

接下来，让我们通过实现一个简单的聊天网络应用程序来进行 UDP 套接字编程。

# 动手实践活动-1

在此动手实践活动中，我们将通过完成以下任务来实现一个简单的聊天应用程序：

*   我们将实现基本的 UDP 服务器和 UDP 无连接客户端应用程序。
*   UDP 服务器应用程序将执行以下主要任务：
    *   绑定到特定的服务器 IP 和端口号。
    *   等待任何客户端消息。
    *   向客户端消息发送响应。

## UDP 服务器

1.  我们在 `budps.c` 文件中实现此动手实践活动。
2.  首先，包含以下必要的头文件以进行此动手实践活动：

```c
    #include 
    #include 
    #include 
    #include 
    #include 
    #include 
```

3.  在 `main` 函数中，我们执行以下操作：
    1.  分配特定的服务器端口。
    2.  定义用于消息处理的特定缓冲区大小。
    3.  创建一个 UDP 套接字并绑定服务器协议地址。

```c
    #define SRV_PORT 12345
    #define BUF_SIZE 1024

    int main()
    {
        int ufd;
        struct sockaddr_in server, client;
        char buffer[BUF_SIZE];
        if ((ufd = socket(AF_INET, SOCK_DGRAM, 0)) < 0)
        {
            perror("套接字创建失败");
            exit(EXIT_FAILURE);
        }
        memset(&server, 0, sizeof(server));
        server.sin_family = AF_INET;
        server.sin_addr.s_addr = INADDR_ANY;
        server.sin_port = htons(SRV_PORT);
        if (bind(ufd, (const struct sockaddr *)&server, sizeof(server)) < 0)
        {
            perror("绑定失败");
            exit(EXIT_FAILURE);
        }
```

4.  接下来，UDP 服务器在一个无限循环中等待接收来自 UDP 客户端的消息，并向其发送回复：

```c
        printf("UDP 服务器正在监听端口 %d...\n", SRV_PORT);
        socklen_t len;
        ssize_t mlen;
        while (1)
        {
            len = sizeof(client);
            mlen = recvfrom(ufd, (char *)buffer, BUF_SIZE - 1, 0,
                (struct sockaddr *)&client, &len);
            if (mlen < 0)
            {
                perror("recvfrom 失败");
                exit(EXIT_FAILURE);
            }
            buffer[mlen] = '\0';
            printf("来自 %s:%d 的客户端消息: %s\n",
                inet_ntoa(client.sin_addr), ntohs(client.sin_port), buffer);
            char msg[BUF_SIZE];
            printf("输入服务器消息\n");
            scanf("%s",msg);
            strcat(msg,"\n");
            msg[strlen(msg)]='\0';
            sendto(ufd, (const char *)msg, strlen(msg), 0,
                (const struct sockaddr *)&client, len);
        }
```

5.  退出服务器时，关闭 UDP 套接字以释放资源：

```c
        close(ufd);
        return 0;
    }
```

6.  使用以下命令编译并测试 `budps.c`：
    1.  等待 UDP 客户端发送数据。
    2.  收到 `hi` 后，发送 `hello`。
    3.  按 `CTRL+C` 退出。

```bash
    #gcc budps.c -o bus
    #./bus
    UDP 服务器正在监听端口 12345…
    来自 127.0.0.1:45948 的客户端消息: hi
    输入服务器消息
    hello
```

接下来，让我们实现一个 UDP 客户端应用程序并发送数据，以测试 UDP 服务器和 UDP 客户端之间的数据交换。

接下来，我们将在 UDP 客户端应用程序中实现以下任务：

*   UDP 客户端应用程序将执行以下主要任务：
    *   绑定到特定的服务器 IP 和端口号。
    *   等待任何客户端消息。
    *   向客户端消息发送响应。

## UDP 客户端

1.  我们在 `budpc.c` 文件中实现此动手实践活动。
2.  首先，包含以下必要的头文件以进行此动手实践活动：

```c
    #include 
    #include 
    #include 
    #include 
    #include 
    #include 
    #include 
```

3.  在 `main` 函数中，我们执行以下操作：
    1.  定义服务器 IP 和端口。
    2.  定义用于消息处理的特定缓冲区大小。
    3.  创建一个 UDP 套接字。
    4.  定义一个 UDP 服务器地址结构，并为其分配服务器 IP 和端口。

```c
    #define SRV_IP "127.0.0.1"
    #define SRV_PORT 12345
    #define BUFFER_SIZE 1024

    int main()
    {
        int ufd;
        ssize_t scnt,rcnt;
        struct sockaddr_in server;
        char buffer[BUFFER_SIZE];
        socklen_t server_len = sizeof(server);
        ufd = socket(AF_INET, SOCK_DGRAM, 0);
        if (ufd < 0)
        {
            perror("Error creating socket");
            exit(EXIT_FAILURE);
        }
        memset(&server, 0, sizeof(server));
        server.sin_family = AF_INET;
        server.sin_port = htons(SRV_PORT);
        if (inet_pton(AF_INET, SRV_IP, &server.sin_addr) <= 0)
        {
            perror("Invalid address/ Address not supported");
            close(ufd);
            exit(EXIT_FAILURE);
        }
```

4.  接下来，UDP 客户端向 UDP 服务器发送一条消息：

```c
        while(1)
        {
            char msg[100];
            printf("Enter message");
            scanf("%s",msg);
            strcat(msg,"\n");
            msg[strlen(msg)]='\0';
            scnt = sendto(ufd, msg, strlen(msg), 0,
                (const struct sockaddr *)&server, sizeof(server));
            if (scnt < 0)
            {
                perror("Error sending message");
                close(ufd);
                exit(EXIT_FAILURE);
            }
            printf("Message sent: \"%s\" (%zd bytes)\n", msg, scnt);
```

5.  等待接收来自 UDP 服务器的消息：

```c
            server_len = sizeof(server);
            rcnt = recvfrom(ufd, buffer, BUFFER_SIZE - 1, 0,
                (struct sockaddr *)&server, &server_len);
            printf("Rcvd from %s:%d\n", inet_ntoa(server.sin_addr), ntohs(server.sin_port));
            if (rcnt < 0)
            {
                perror("Error receiving response");
                close(ufd);
                exit(EXIT_FAILURE);
            }
            else if (rcnt == 0)
            {
                printf("No data received\n");
            }
            else
            {
                buffer[rcnt] = '\0';
                printf("Response from server: \"%s\" (%zd bytes)\n", buffer, rcnt);
            }
        }
```

6.  退出时，最后通过关闭 UDP 套接字来释放资源。

```c
        close(ufd);
        return 0;
    }
```

7.  使用以下命令编译并测试 `budpc.c`：
    1.  在 UDP 服务器运行时，发送一条消息 `hi`。
    2.  等待接收回复。
    3.  再发送一条消息 `hi`，并观察它永远等待（因为 UDP 服务器已关闭）。

```bash
    #gcc budpc.c
    #sudo ./a.out
    ./a.out
    Enter messagehi
    Message sent: "hi
    " (3 bytes)
    Rcvd from 127.0.0.1:12345
    Response from server: "hello
    " (6 bytes)
    Message sent: "hi" (3 bytes)
```

从结果中，我们观察到当 UDP 服务器在线时，UDP 服务器和客户端应用程序都能成功交换数据。然而，当 UDP 服务器退出时，UDP 客户端会阻塞等待接收回复。这意味着在 UDP 服务器关闭时，UDP 客户端没有收到任何可处理的错误消息。实际上，ICMP 会发送一条错误消息来指示服务器不可用。开发人员应该处理这些错误。接下来，我们将检查如何使用面向连接的套接字来处理这些错误。

接下来，我们将在 UDP 客户端应用程序中实现以下任务：

*   UDP 客户端应用程序将执行以下主要任务：
    *   绑定到特定的服务器 IP 和端口号。
    *   等待任何客户端消息。
    *   向客户端消息发送响应。

## UDP 面向连接的客户端

1.  我们在 `cbudpc.c` 中实现这个动手实践活动。
2.  在 `main` 函数中，我们做了以下主要更改：
    1.  定义服务器 IP 和端口。
    2.  定义用于消息处理的特定缓冲区大小。
    3.  创建一个 UDP 套接字。
    4.  定义一个 UDP 服务器地址结构，并为其分配服务器 IP 和端口。
    5.  然后，使用 `connect` 系统调用并传入 UDP 服务器地址，连接到 UDP 服务器。
    6.  分别用 `send` 和 `recv` 替换 `sendto` 和 `recvfrom`。

```c
        ..
        int main()
        {
            ..
            if (inet_pton(AF_INET, SRV_IP, &server.sin_addr) <= 0)
            {
                perror("Invalid address/ Address not supported");
                close(ufd);
                exit(EXIT_FAILURE);
            }
            if (connect(ufd, (const struct sockaddr *)&server, sizeof(server)) < 0)
            {
                perror("connect failed");
                exit(EXIT_FAILURE);
            }
            ..
            while(1)
            {
                ..
                msg[strlen(msg)]='\0';
                scnt = send(ufd, msg, strlen(msg), 0);
                ..
                rcnt = recv(ufd, buffer, BUFFER_SIZE - 1, 0);
                ..
            }
            close(ufd);
            return 0;
        }
```

3.  使用以下命令编译并测试 `cbudpc.c`：
    1.  首先启动一个 UDP 服务器。
    2.  发送一条消息 `hi`。
    3.  等待接收回复。
    4.  停止 UDP 服务器。
    5.  然后，再发送一条消息 `hi`，并观察它因 UDP 服务器关闭而收到一条错误消息。

```bash
    #gcc cbudpc.c -lpcap
    #sudo ./a.out
    ./a.out
    Enter messagehi
    Message sent: "hi
    " (3 bytes)
    Rcvd from 127.0.0.1:12345
    Response from server: "hello
    " (6 bytes)
    Message sent: "hi" (3 bytes)
    Rcvd from 127.0.0.1:12345
    Error receiving response: Connection refused
```

从结果中，我们观察到当 UDP 服务器在线时，UDP 服务器和客户端应用程序都能成功交换数据。当 UDP 服务器退出时，ICMP 会发送一条错误消息来指示服务器不可用，并且 UDP 客户端能够接收到该消息并打印出来。

接下来，让我们学习并实践如何实现 TCP 和 UDP 流量检查网络应用程序。

# 用于监控和检查 TCP/UDP 应用程序流量的 C 编程方法

在前面的章节中，我们学习了如何使用 C 编程实现基本的 TCP/UDP 网络应用程序。在本节中，我们将学习如何使用 C 编程监控和检查 TCP/UDP 网络应用程序流量。网络应用程序流量检查活动是网络工程师处理网络应用程序调试和安全活动的基本技能。为了快速聚焦于网络应用程序流量活动，我们将使用一个标准的开源数据包捕获库（`pcap.h`）来进行动手实践活动。首先，我们将学习如何使用 `pcap.h` 库函数来执行网络应用程序流量检查活动。

## 数据包监控与过滤活动

首先，我们将检查用于执行网络应用流量检查活动的 `pcap.h` 重要库函数。

*   `pcap_open_live(dev, snaplen, promisc, to_ms, errbuf)`：此函数用于打开网络设备进行数据包捕获。我们需要为以下参数传递合适的值来调用此函数：
    *   `dev`：网络设备名称（例如 `eth0`）。
    *   `snaplen`：要捕获的数据包的最大大小。
    *   `promisc`：将此参数设置为 `1` 可在网络设备上启用混杂模式，以捕获设备接收到的所有网络流量。
    *   `to_ms`：在 `pcap_loop` 等待返回之前的最大超时时间（毫秒）。
    *   `errbuf`：用于捕获任何错误或警告信息的字符数组。
*   `pcap_close(handle)`：在数据包捕获结束时，应关闭数据包捕获句柄以释放与设备关联的资源。
*   `pcap_loop(handle, N, packet_handler, *args)`：此函数在网络设备上循环以监控和收集数据包，然后可以使用用户指定的回调函数进行处理。我们需要为以下参数传递合适的值来调用此函数：
    *   `handle`：从 `pcap_open_live` 函数返回的 `pcap` 句柄。
    *   `N`：数据包数量。
        *   捕获 `N` 个数据包。
        *   例如，传递 `0` 表示持续捕获数据包，直到发生错误或调用 `pcap_breakloop()`。
    *   `packet_handler`：用于处理收集到的数据包的回调函数。
    *   `*args`：传递给 `packet_handler` 的用户输入指针。
*   `packet_handler`：实际由用户定义的数据包检查函数，该指针指向此函数，并在每个捕获的数据包上执行。

接下来，我们将讨论实现网络流量检查应用程序的通用程序结构。

# 基本流量监控与检查程序结构

为了实现大多数流量监控和检查应用程序，通常使用以下通用程序结构：

*   首先，定义一个具有以下参数的特定网络应用数据包检查函数：
    *   自定义输入参数持有指针：`u_char *args`
    *   类型为 `const struct pcap_pkthdr` 的指针
    *   一个字符指针，用于保存包含捕获的原始数据包的缓冲区
        *   将指针转换为特定的数据包类型（例如 TCP 或 UDP）
        *   使用指针遍历检查头部及其字段

            示例：

            ```c
            void tcp_inspect(u_char *args, const struct pcap_pkthdr *hdr, const u_char *tpkt)
            {
            ..
            //检查捕获的数据包
            struct ip *iphdr;
            struct tcphdr *tcph;
            u_int ipsz;
            u_int tcpsz;
            iphdr = (struct ip*)(tpkt + 14);
            ipsz = iphdr->ip_hl * 4;
            ..
            }
            ```

*   接下来，在 `main()` 函数中，执行以下步骤：
    *   在捕获数据包之前，使用 `pcap_open_live` 打开你的网络设备（例如 eth0），并传入合适的参数：
        *   网络设备
        *   启用混杂模式以捕获所有网络数据包
        *   设置等待捕获数据包的最大超时时间（毫秒）
        *   使用字符缓冲区收集任何警告或错误信息
    *   处理打开网络设备期间的错误
    *   使用 `pcap_loop` 通过网络设备捕获数据包，并传入以下重要参数：
        *   设备句柄
        *   要捕获的数据包数量：0 表示持续捕获数据包
        *   指向数据包检查函数的函数指针
        *   任何自定义输入参数
    *   在数据包捕获活动结束时关闭句柄以释放资源

示例：

```c
int main()
{
char *dev = "eth0";
pcap_t *handle;
char errbuf[PCAP_ERRBUF_SIZE];
handle = pcap_open_live(dev, BUFSIZ, 1, 1000, errbuf);
if (handle == NULL)
{
fprintf(stderr, "无法打开网络设备 %s: %s\n", dev, errbuf);
return 1;
}
pcap_loop(handle, 0, tcp_inspect, NULL);
pcap_close(handle);
return 0;
}
```

接下来，我们将进行以下动手实践活动：

*   检查 TCP 连接打开和关闭消息
*   检查属于 DNS 或消息长度大于 64 字节的 UDP 消息
*   监控特定 TCP 连接的详细信息

## 动手实践-1

在本动手实践中，我们将实现一个简单的数据包捕获 C 程序，用于完成以下任务：

*   在以太网接口上持续捕获网络流量
*   专门捕获并检查仅 TCP 连接的数据包
    *   检查源 IP 地址和目标 IP 地址
*   检查源端口号和目标端口号
*   序列号和确认号
*   接收窗口
*   专门捕获并检查仅 TCP 连接关闭的数据包

### 检查 TCP 流量

1.  我们在 `insptcp.c` 文件中实现此动手实践。

2.  首先，包含以下必要的头文件以完成此动手实践：

    ```c
    #include 
    #include 
    #include 
    #include 
    #include 
    #include 
    #include 
    ```

3.  我们定义以下回调函数，用于检查 TCP 连接建立和关闭消息：
    1.  显示每个 TCP 连接建立和关闭数据包：源 IP、源端口、目标 IP 和目标端口详情
    2.  显示每个 TCP 连接的序列号、确认号、接收窗口

    ```c
        void tcp_inspect(u_char *args, const struct pcap_pkthdr *hdr, const u_char *tpkt)
        {
        ```

4.  定义指向 TCP 和 IP 头的指针，以检查相应的协议细节。

    ```c
        struct ip *iphdr;
        struct tcphdr *tcph;
        u_int ipsz;
        u_int tcpsz;
        ```

5.  使用如下指针遍历 IP 头的起始字节：

    ```c
        iphdr = (struct ip*)(tpkt + 14);
        ipsz = iphdr->ip_hl * 4;
        if (ipsz ip_p != IPPROTO_TCP)
        {
        return;
        }
        ```

6.  使用如下指针遍历 TCP 头的起始字节：

    ```c
        tcph = (struct tcphdr*)(tpkt + 14 + ipsz);
        tcpsz = tcph->th_off * 4;
        if (tcpsz < 20)
        {
        printf("   * 无效的 TCP 头长度: %u 字节\n", tcpsz);
        return;
        }
        ```

7.  通过检查 SYN 标志过滤 TCP 连接建立消息，并显示连接段详情：

    ```c
    int syn = (tcph->th_flags & TH_SYN) ? 1 : 0;
    if (syn==1)
    {
    printf(" TCP 新连接\n");
    printf("  源 IP: %s\n", inet_ntoa(iphdr->ip_src));
    printf("  目标 IP: %s\n", inet_ntoa(iphdr->ip_dst));
    printf("  源端口: %d\n", ntohs(tcph->th_sport));
    printf("  目标端口: %d\n", ntohs(tcph->th_dport));
    printf("  序列号: %u\n", ntohl(tcph->th_seq));
    printf("  确认号: %u\n", ntohl(tcph->th_ack));
    printf("  头长度: %d\n", tcph->th_off * 4);
    printf("  窗口大小: %d\n", ntohs(tcph->th_win));
    printf("  校验和: %d\n", ntohs(tcph->th_sum));
    printf("  紧急指针: %d\n", ntohs(tcph->th_urp));
    }
    ```

8.  通过检查 FIN 标志过滤 TCP 连接关闭消息，并显示连接段详情：

    ```c
    int fin = (tcph->th_flags & TH_FIN) ? 1 : 0;
    int rst = (tcph->th_flags & TH_RST) ? 1 : 0;
    if (fin==1 || rst==1)
    {
    printf(" TCP 连接关闭或中止\n");
    printf("  源 IP: %s\n", inet_ntoa(iphdr->ip_src));
    printf("  目标 IP: %s\n", inet_ntoa(iphdr->ip_dst));
    printf("  源端口: %d\n", ntohs(tcph->th_sport));
    printf("  目标端口: %d\n", ntohs(tcph->th_dport));
    }
    }
    ```

9.  在 `main` 函数中，执行以下操作以检查 TCP 流量：
    1.  使用 pcap 库函数等待 1000 毫秒，在您的以太网设备上捕获网络流量
    2.  使用回调函数（`tcp_inspect`）处理 TCP 消息
    3.  关闭数据包处理句柄

    ```c
        int main()
        {
        char *dev = "enx00e04d6df09d"; //使用您的以太网设备
        char errbuf[PCAP_ERRBUF_SIZE];
        pcap_t *handle;
        handle = pcap_open_live(dev, BUFSIZ, 1, 1000, errbuf);
        if (handle == NULL)
        {
        fprintf(stderr, "无法打开网络设备 %s: %s\n", dev, errbuf);
        return 2;
        }
        pcap_loop(handle, 0, tcp_inspect, NULL);
        pcap_close(handle);
        return 0;
        }
        ```

10. 使用以下命令编译并测试 `insptcp.c`：

    ```bash
    #gcc insptcp.c -lpcap
    #sudo ./a.out
    TCP 新连接
    源 IP: 172.16.80.34
    目标 IP: 142.250.206.3
    源端口: 37560
    目标端口: 443
    序列号: 1309084086
    确认号: 0
    头长度: 40
    窗口大小: 64240
    校验和: 22879
    紧急指针: 0
    ..
    TCP 连接关闭或中止
    源 IP: 172.16.80.34
    目标 IP: 142.250.206.3
    源端口: 37560
    目标端口: 443
    ```

从结果中，我们可以观察到 TCP 连接建立和关闭的段已从网络流量中过滤出来，并显示了详细信息。

接下来，让我们练习如何实现一个 UDP 流量检查应用程序。

### 动手实践-2

在本动手实践中，我们将实现一个简单的数据包捕获 C 程序，用于完成以下任务：

*   在以太网接口上持续捕获网络流量
*   具体来说，仅捕获并检查类型为 DNS 或报文长度大于 64 字节的 UDP 数据包
    *   检查源 IP 地址和目标 IP 地址
*   检查源端口号和目标端口号
*   报文长度
*   有效载荷

检查 UDP 流量

1.  我们在`inspudp.c`中实现此动手实践。
2.  首先，包含以下必要的头文件以完成此动手实践：
    ```c
    #include <stdio.h>
    #include <stdlib.h>
    #include <string.h>
    #include <pcap.h>
    #include <netinet/ip.h>
    #include <netinet/udp.h>
    #include <netinet/ether.h>
    #include <arpa/inet.h>
    #include <net/ethernet.h>
    ```
3.  我们定义以下回调函数，用于检查类型为 DNS 或报文长度大于 64 字节的 UDP 报文：
    1.  显示每个 UDP 数据包：源 IP、源端口、目标 IP 和目标端口的详细信息
    2.  显示 UDP 数据包的有效载荷字节
    ```c
    void udp_inspect(u_char *user_data, const struct pcap_pkthdr *pkthdr, const u_char *upkt)
    {
    ```
4.  定义指向以太网和 IP 头的指针，以检查相应的协议细节。
    ```c
    struct ethhdr *eth_header = (struct ethhdr *)upkt;
    if (ntohs(eth_header->h_proto) != ETHERTYPE_IP)
    {
        return; // 不是 IP 数据包
    }
    struct iphdr *ip_header = (struct iphdr *)(upkt + ETH_HLEN);
    if (ip_header->protocol != IPPROTO_UDP)
    {
        return; // 不是 UDP 数据包
    }
    ```
5.  使用如下指针遍历 UDP 头的起始字节：
    ```c
    struct udphdr *udp_header = (struct udphdr *)(upkt + ETH_HLEN + (ip_header->ihl * 4));
    u_char *contents = (u_char *)(upkt + ETH_HLEN + (ip_header->ihl * 4) + sizeof(struct udphdr));
    int contents_len = ntohs(udp_header->len) - sizeof(struct udphdr);
    ```
6.  具体来说，仅捕获并检查类型为 DNS 或报文长度大于 64 字节的 UDP 数据包：
    ```c
    if (ntohs(udp_header->dest)==53 || contents_len>64)
    {
        printf("UDP 数据包 (DNS 或报文长度>64) \n");
        printf("源 IP: %s\n", inet_ntoa(*(struct in_addr *)&ip_header->saddr));
        printf("目标 IP: %s\n", inet_ntoa(*(struct in_addr *)&ip_header->daddr));
        printf("源端口: %d\n", ntohs(udp_header->source));
        printf("目标端口: %d\n", ntohs(udp_header->dest));
        printf("UDP 长度: %d\n", ntohs(udp_header->len));
        printf("内容长度: %d\n", contents_len);
        printf("内容: ");
        for (int i = 0; i < contents_len ; i++)
        {
            printf("%02x ", contents[i]);
        }
        printf("\n\n");
    }
    }
    ```
7.  在 `main` 函数中，执行以下操作以检查 UDP 流量：
    1.  使用 `pcap` 库函数，通过等待 1000 毫秒来捕获以太网设备上的网络流量
    2.  使用回调函数（`udp_inspect`）处理 UDP 报文
    3.  关闭数据包处理句柄
    ```c
    int main()
    {
        char *dev = "enx00e04d6df09d";  // 使用你的接口
        char errbuf[PCAP_ERRBUF_SIZE];
        pcap_t *handle;
        handle = pcap_open_live(dev, BUFSIZ, 1, 1000, errbuf);
        if (handle == NULL)
        {
            fprintf(stderr, "无法打开网络设备 %s: %s\n", dev, errbuf);
            return 2;
        }
        pcap_loop(handle, 0, udp_inspect, NULL);
        pcap_close(handle);
        return 0;
    }
    ```
8.  使用以下命令编译并测试 `inspudp.c`：
    ```bash
    #gcc inspudp.c -lpcap
    #sudo ./a.out
    ..
    UDP 数据包 (DNS 或报文长度>64)
    源 IP: 172.16.40.3
    目标 IP: 172.16.80.34
    源端口: 53
    目标端口: 36276
    UDP 长度: 106
    内容长度: 98
    内容: 4d 85 81 80 00 01 00 00 00 01 00 01 08 61 63 63 6f 75 6e 74 73 06 67 6f 6f 67 6c 65 03 63 6f 6d 00 00 41 00 01 c0 15 00 06 00 01 00 00 00 07 00 26 03 6e 73 31 c0 15 09 64 6e 73 2d 61 64 6d 69 6e c0 15 2f 36 4c 56 00 00 03 84 00 00 03 84 00 00 07 08 00 00 00 3c 00 00 29 0f a0 00 00 00 00 00 00
    ..
    ```

从结果中，我们可以观察到，类型为 DNS 或报文长度大于 64 字节的 UDP 报文已从网络流量中过滤出来，并显示了详细信息。

在本节中，我们学习了如何实现基本的 TCP/UDP 流量监控和检查应用程序。这有助于你设计和实现各种网络流量过滤活动。

## 总结

在本章中，我们学习了互联网、TCP/IP 协议栈以及 TCP/UDP 网络应用程序结构的基础知识。我们实践了在 C 语言中实现迭代式和多进程 TCP 服务器。我们学习了如何测试 TCP 客户端-服务器应用程序。我们还探索了 UDP 编程，并实现了面向连接或无连接的 UDP 客户端应用程序。最后，我们探索了使用 C 语言开源库（如 `pcap`）实现网络数据包监控和检查应用程序。你完成了大量的动手实践活动，以练习在 C 语言中进行 TCP/UDP 套接字编程和流量检查应用程序。

在下一章中，我们将学习如何处理 TCP/UDP 应用程序的可靠性问题、重要的套接字选项以及非阻塞套接字编程。

## 实践任务

1.  实现一个 TCP 客户端-服务器程序，以完成以下操作：
    *   TCP 服务器执行以下操作：
        *   处理以下选项：1. 检查是否为素数；2. 生成小于给定 N 的素数；3. 退出
        *   并行处理多个 TCP 客户端
    *   TCP 客户端执行以下操作：
        *   显示以下选项：1. 检查 N 是否为素数；2. 获取小于 N 的素数；3. 退出
        *   向 TCP 服务器发送请求
        *   收集结果并在客户端显示
2.  实现 UDP 客户端-服务器程序，以完成以下操作：
    *   UDP 服务器执行以下操作：
        *   处理以下选项：1. 在给定文件中搜索单词；2. 统计单词数、行数和字符数；3. 退出
        *   处理多个 UDP 客户端
    *   UDP 客户端执行以下操作：
        *   显示以下选项：1. 在给定文件中搜索单词；2. 统计单词数、行数和字符数；3. 退出
        *   向 UDP 服务器发送请求
        *   收集结果并在客户端显示
        *   处理错误
3.  实现以下网络流量监控和检查应用程序：
    *   每 10 秒执行以下任务：
        *   打印发送的 TCP 数据包总数
        *   打印接收的 TCP 数据包总数
        *   打印接收的 UDP 数据包总数
        *   打印发送的 UDP 数据包总数
        *   打印生成的 DNS 报文总数
        *   打印生成的 TCP 连接请求总数
        *   打印关闭的 TCP 连接总数
        *   打印生成的长度大于 512 的 UDP 报文总数