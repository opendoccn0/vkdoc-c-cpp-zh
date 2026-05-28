# 8. Zephyr RTOS 与以太网、Wi-Fi 和 TCP/IP

网络是物联网的核心，Zephyr 提供了广泛的嵌入式 TCP/IP 网络支持。本章假设您已具备计算机网络和 TCP/IP 的基础知识。重点将放在使用 Zephyr RTOS 网络框架进行应用开发上。

Zephyr 的网络栈是 Zephyr OS 的一个栈实现。与大多数网络栈一样，它采用分层架构，其中与特定层关联的接口为其他层提供服务。在 Zephyr 中，要集成到应用程序中的网络栈功能是通过选择所需的 Kconfig 选项来指定的。

Zephyr 的网络栈包含许多组件，其架构总结在图 8-1 至 8-3 的图表中，从应用层开始，一直到物理层。

![](img/600499_1_En_8_Fig3_HTML.jpg)

示意图。网络设备驱动程序分为以太网驱动程序、802.15.4 驱动程序和其他驱动程序。

图 8-3

网络设备驱动程序

![](img/600499_1_En_8_Fig2_HTML.jpg)

各种网络协议（UDP、TCP、IPv6、IPv4、ICMPv6、ICMPv4）和网络技术（以太网、802.15.4、蓝牙、CAN）的示意图，以及套接字 API、非 IP 套接字、网络管理 API 和网络接口抽象。

图 8-2

网络协议

![](img/600499_1_En_8_Fig1_HTML.jpg)

网络应用程序及其底层应用协议，包括 CoAP、LwM2M、MQTT 等。

图 8-1

网络应用程序

Zephyr 网络应用程序可以使用 Zephyr 提供的应用层协议库。或者，也可以开发直接使用 Zephyr 实现的 BSD 套接字 API 的网络应用程序。Zephyr 还提供了一个网络管理 API，可用于配置网络和设置网络参数，例如网络链路选项、启动扫描（如果适用）、监听网络配置事件等。Zephyr 的网络接口 API 可用于执行诸如为网络接口分配 IP 地址、关闭网络接口等操作。

Zephyr 支持的应用层协议包括 CoAP、LwM2M 和 MQTT。

Zephyr 支持的 TCP/IP 第 3 层和第 4 层协议包括 IPv6、IPv4、UDP、TCP、ICMPv4 和 ICMPv6，这些协议通过 BSD 套接字 API 进行访问。

Zephyr 支持的第 2 层（链路层）网络技术包括以太网、IEEE 802.15.4、蓝牙和 CAN 总线。

底层设备驱动程序负责物理层网络数据包的发送和接收。

实现 Zephyr 网络应用程序时的常见做法是在用户空间上下文中运行应用程序代码，而在内核上下文中运行网络栈代码。

Zephyr 网络接口抽象层在为网络接口提供通用 API 功能方面发挥着重要作用，尤其是设置网络接口启动或关闭的能力。发送和接收数据的传输通过网络接口进行。在 Zephyr 中，网络接口不能在运行时创建。一个包含网络接口信息的特殊链接器部分会在构建过程中创建，并在链接时填充这些信息。网络接口通过使用 `NET_DEVICE_INIT()` 宏或其更专门的变体来创建。对于以太网，应使用 `ETH_NET_DEVICE_INIT()` 宏，因为如果启用了 `CONFIG_NET_VLAN`，它会自动创建 VLAN 接口。网络初始化宏主要用于网络设备驱动程序的实现。

可以通过调用 `net_if_up()` 来开启网络接口，通过调用 `net_if_down()` 来关闭网络接口。在 Zephyr 中，默认行为是当网络设备上电时，网络接口也会开启。网络接口可以通过 `struct net_if *` 指针或网络接口索引来引用。可以通过调用 `net_if_get_by_index()` 从索引解析网络接口，通过调用 `net_if_get_by_iface()` 从接口指针解析网络接口。

对于 IP 网络，必须正确设置网络设备的 IP 地址。IP 地址可以通过 DHCPv4 自动设置，也可以使用诸如 `net_if_ipv4_addr_add()` 之类的 API 函数手动设置。

Zephyr 网络框架提供了一种对特定类别数据包进行优先级排序的机制。其目的是使优先级较高的数据包能够比优先级较低的数据包更早地发送或接收。为了支持数据包优先级排序，Zephyr 提供了 `CONFIG_NET_TC_TX_COUNT` 和 `CONFIG_NET_TC_RX_COUNT` 选项。

`CONFIG_NET_TC_TX_COUNT` 用于定义网络设备可以拥有的 Tx（发送）流量类别数量，`CONFIG_NET_TC_RX_COUNT` 用于定义网络设备可以拥有的 Rx（接收）流量类别数量。

然后，可以将网络数据包优先级映射到流量类别，以便优先级较高的数据包可以在优先级较低的数据包之前被处理。这涉及到为每个优先级设置一个队列，每个队列的处理由单独的线程处理，并且较高的流量类别值对应较低的线程优先级值。对于发送类别，如果类别数量为 0，则网络流量将直接推送到驱动程序，无需任何队列。对于接收类别，计数值为 0 意味着所有网络流量将从驱动程序直接推送到应用程序线程，无需任何中间 RX 队列。设备驱动程序和应用程序之间存在一个接收套接字队列。禁用 RX 线程的效果是，通常运行在 IRQ 上下文中的网络设备驱动程序将一直处理数据包直到应用程序。这种处理的一个后果是，如果相对于数据包到达速率而言，RX 处理耗时较长，则其他传入数据包可能会丢失。

在启用了 USERSPACE 支持的当前实现中，至少需要启用 1 个 TX 线程和 1 个 RX 线程。

Zephyr 可用于为适用的网络技术（如以太网）配置混杂模式。如果启用了 `CONFIG_NET_PROMISCUOUS_MODE`，则网络设备驱动程序能够接收的所有网络数据包都将被接受。如果未配置混杂模式，则仅接受目标为以太网设备 MAC 地址的数据包。通常，混杂模式用于监控所有流量。在内存和处理资源有限的嵌入式系统上，通常不会配置此模式。

## Zephyr 与网络管理

RFC 2863 标准涉及管理信息库（MIB）中用于管理网络接口的被管对象部分。它定义了 Zephyr 的两种接口状态，即管理状态和运行状态。管理状态指示接口是开启（ON）还是关闭（OFF）。在 Zephyr 中，它由 `NET_IF_UP` 标志表示，该标志由应用程序控制。其值可通过调用 `net_if_up()` 或 `net_if_down()` 函数来更改。接口处于 up 状态并不意味着它已准备好发送或接收数据包。运行状态表示内部接口状态。每当应用程序将接口启用/禁用（管理状态更改）时，或当驱动程序/L2 通知接口 PHY（第 1 层）状态已更改时，或当驱动程序/L2 通知接口已加入/离开网络时，该状态都会更新。

PHY 状态由 `NET_IF_LOWER_UP` 标志表示，并可通过 `net_if_carrier_on()` 和 `net_if_carrier_off()` 函数更改。默认情况下，新初始化的接口会设置此标志。例如，在以太网的情况下，当以太网电缆连接或断开时，载波状态将会改变。

网络关联状态由 `NET_IF_DORMANT` 标志表示，并可通过 `net_if_dormant_on()` 和 `net_if_dormant_off()` 函数更改。在 Wi-Fi 的情况下，当 Wi-Fi 驱动程序成功连接到接入点时，休眠状态会改变。Wi-Fi 驱动程序在初始化期间将休眠状态设置为 ON，当检测到已建立与 Wi-Fi 网络的连接时，休眠状态设置为 OFF。

Zephyr 网络 API 提供了许多用于测试接口状态的函数，例如 `net_if_is_admin_up()`、`net_if_is_carrier_ok()` 和 `net_if_is_dormant()`。

Zephyr 的网络支持相当全面，可用的应用层 API 列表包括许多用于物联网应用的协议，例如：

*   CoAP

*   CoAP 客户端

*   HTTP 客户端

*   轻量级 M2M (LwM2M)

*   MQTT

*   MQTT-SN

*   SNTP（简单网络时间协议）

传输层和链路层 API 包括：

*   BSD 套接字

*   用于配置 IPv4/IPv6 的 API

*   用于配置 DNS 名称解析的 API

*   用于向应用程序添加网络管理和监控功能的各种 API

更多详细信息可在 Zephyr 项目文档 [1] 中找到。

在开发基于 TCP/IP 网络的应用程序时，重要的是只包含和配置那些必需的组件，因为应用程序是整体构建的最终结果，包含大量不必要的网络功能会占用大量有限的内存资源。本章的目的不是百科全书式地介绍 Zephyr 中存在的所有网络功能。相反，重点将放在那些必须理解和掌握才能开始构建有用的面向物联网应用程序的组件上。因此，重点将放在 IPv4 上。IPv6 是更高级课程的主题。所探讨的应用程序将使用 Zephyr 实现的 BSD 套接字 API。使用的开发板将是 STM32 Nucleo 板，即 Nucleo-F767ZI 板，该板搭载 ARM Cortex M7 处理器，并在 SoC（片上系统）中内置了以太网。

## Nucleo-F767ZI 板

# STM32F767ZI 与 Zephyr 网络编程示例

## STM32F767ZI 硬件概述

STM32F767ZI 微控制器具有 ARM Cortex M7 内核，并拥有 2 MB 闪存和 512 KB SRAM、具有外部中断功能的 GPIO、24 通道 12 位 ADC、12 位 DAC 通道、USART 和 UART 串行外设，以及 I2C 和 SPI 外设。该处理器还包括通用定时器、高级控制定时器、基本定时器、低功耗定时器和看门狗定时器。它还包含 CAN 2.0B、SDMMC、USB 2.0 OTG HS/FS、随机数生成器和以太网外设。

该板具有三个用户 LED、两个按钮（USER 和 RESET）以及一个以太网 RJ45 连接器。

## Nucleo-F767ZI 板

板的图片（图 8-4）及其布局（图 8-5）如下所示。

![](img/600499_1_En_8_Fig5_HTML.jpg)

一幅插图。一个微控制器开发板，标有各种连接器、按钮和其他组件，包括 USB 连接器、以太网 RJ45 连接器、复位按钮等。

图 8-5 Nucleo-F767ZI 板布局

![](img/600499_1_En_8_Fig4_HTML.jpg)

一幅插图。一个带有各种电子元件和连接器的微控制器开发板。

图 8-4 Nucleo-F767ZI 板

## 使用 STM32 Nucleo-F767ZI 板构建和调试 Zephyr 网络编程示例

Zephyr 网络编程示例涵盖了 TCP/IP 网络编程的许多方面，包括 `dhcpv4_client`、`dns_resolve`、`sockets`、`ipv4_autoconf`、`lldp`（链路层发现协议）和 `telnet`。还有一些面向物联网协议的示例，包括 `lwm2m_client`（轻量级 M2M 客户端）和 `mqtt_publisher` 示例。

在为各种板构建 Zephyr 网络示例时，可能会出现问题，因为 Zephyr 项目的目标是支持广泛的板，这导致有关单个板“特性和功能”的文档有时有限。在构建和测试网络应用程序时，通常需要进行故障排除并仔细检查诸如 IP 地址和子网掩码的分配（在手动分配 IP 地址的情况下），或者如果地址是自动分配的，则正确设置和配置 DHCP。在真实网络中运行应用程序也需要一些网络配置和故障排除知识。这可能包括处理诸如配置防火墙、网络路由和 NAT（网络地址转换）等问题，以及 IPv4 和 IPv6 配置细节，例如默认网关的 IP 地址和要使用的 DNS 解析器的 IP 地址。

Zephyr 源代码仓库包含全面的网络套接字示例集合，包括演示简单 HTTP 服务器、基本多线程 HTTP 服务器、通过 TCP 和 UDP 运行的 echo 和客户端服务器、HTTP 客户端以及自定义 TCP 套接字客户端示例。本章探讨的示例将是 UDP 和 TCP echo 服务器示例、异步 select 示例和 WebSocket 客户端示例。广义上讲，这些示例对应于介绍 Linux TCP/IP 编程时所涵盖的示例类型。这里的区别在于 Zephyr 应用程序是整体式应用程序，所需的一切都必须构建到应用程序中。历史上，Zephyr 曾集成过 CivetWeb 嵌入式 HTTP 服务器。但是，Zephyr 的 CivetWeb 模块已被弃用并移除。官方给出的原因是在外部模块中维护第三方 Civet 项目的分支存在复杂性。

Zephyr HTTP 服务器模块的要求是它应该与现有的 Zephyr 构建块交互，并支持 ZTest 框架、HTTP、WebSocket、JSON 和 mbedTLS 库，并包含用于套接字、线程和文件系统操作的 POSIX API 支持、Kconfig 和构建系统，以允许调整服务器选项。还需要支持 Zephyr 的可迭代节（`Iterable Section`），以便更灵活地指定 HTTP 服务和资源。

## BSD Sockets API

BSD Sockets API（POSIX 标准的一部分）是在伯克利设计，与 TCP/IP 协议原始版本的开发相关。

Zephyr 包含了该协议的一个实现，旨在尽可能降低开销。Zephyr BSD Sockets API 采用了一种命名空间约定，即在原生 BSD Sockets API 名称前添加 `zsock_` 前缀，例如，`zsock_socket()` 和 `zsock_close()` 分别对应 BSD 的 `socket()` 和 `close()` 函数。这是为了避免与诸如 `close()` 等名称发生冲突，这些名称可能是 `libc` 或其他 POSIX 兼容库的一部分。可以启用配置选项 `CONFIG_NET_SOCKETS_POSIX_NAMES` 来暴露原生的 POSIX 名称。支持的 BSD 函数包括：`socket()`、`close()`、`recv()`、`recvfrom()`、`send()`、`sendto()`、`connect()`、`bind()`、`listen()`、`accept()`、`fcntl()`（用于设置非阻塞模式）、`getsockopt()`、`setsockopt()`、`poll()`、`select()`、`getaddrinfo()` 和 `getnameinfo()`。

Zephyr 网络 API 的实现尽可能广泛地利用了 POSIX API 的短读/短写特性。这样做是为了最小化开销和代码复杂度。该特性允许诸如在 `SOCK_STREAM` 类型套接字上调用 `recv()` 和 `send()` 时，实际处理（接收或发送）的数据量少于用户请求的数据量。例如，像 `recv(sock, 1000, 0)` 这样的调用可能返回 100，意味着只读取了 100 字节（短读）。要检索剩余的 900 字节，应用程序需要重复调用 `recv()`，直到所有字节都被接收。

## Zephyr 回显服务器示例概述

Zephyr 的 `echo-server` 示例应用程序实现了一个 UDP/TCP 服务器，它监听传入的 IPv4（如果配置了，也包括 IPv6）数据包（由 echo 客户端发送），并简单地将它们发送回去。此外，可以通过提供合适的 overlay 文件 `overlay-tls.conf` 来配置项目以包含 TLS 1.2 支持。示例代码可以在 Zephyr 仓库 [2] 中找到。尽管回显服务器的概念很简单，但实际代码涵盖了在 Zephyr RTOS 中实现 TCP 和 UDP 服务器应用程序的许多方面。在实际应用中，由于 Zephyr RTOS 所运行的硬件资源受限，并发服务器应用程序的数量可能很少。

该服务器示例的最新版本支持客户端连接到服务器，并且服务器端口号配置为 4242。由于 TCP 和 UDP 端口号是独立的，应用程序将拥有一个 TCP 端口号 4242 和一个 UDP 端口号 4242。

可以通过设置第二块板卡运行 echo 客户端应用程序，或者在 Windows 或 Linux PC 上使用例如 C、C++ 或 Python 实现合适的测试程序来测试回显服务器。

构建服务器的 `west` 命令类似于以下内容：

```
west build -p -b nucleo_f767zi
```

并且可以使用命令 `west flash --runner jlink` 将代码烧录到板卡。

通过 USB 串行链路发送到 PuTTY 的板卡启动消息如下：

```
*** Booting Zephyr OS build v2.7.0-rc2-7-g0d538447144c  ***
[00:00:01.560,000]  net_config: Initializing network
[00:00:01.560,000]  net_config: Waiting interface 1 (0x2002260c) to be up...
[00:00:02.051,000]  net_config: Interface 1 (0x2002260c) coming up
```

实际上，该示例是多个部分的示例，因为它还包含了 Zephyr OS Services shell 命令库模块，接下来将对此进行描述。

## Zephyr OS Services 模块

Zephyr OS Services 模块使得创建和部署一个带有用户定义命令集的解释器 shell 成为可能。它可以用于提供比简单按钮和 LED 更复杂的交互和反馈支持。

该模块提供了一个（简化的）类 Unix shell，具有许多有用的特性。这些特性包括支持多个实例、与日志框架协作，以及支持静态（编译时提供）和动态（应用程序在运行时实现）命令。

更多有用的特性包括支持字典命令、使用 Tab 键进行命令自动补全，以及一组有用的内置命令，如 `clear`、`shell`、`colors`、`echo`、`history` 和 `resize`。最近执行的命令可以通过使用上箭头和下箭头键或元键来查看。命令行文本编辑可通过使用左箭头和右箭头键以及退格键、删除键、Home 键和 Insert 键来实现。该模块还支持 ANSI 转义码和多行命令编辑、用于显示命令帮助的处理程序、支持通配符 `*` 和 `?` 的使用，以及支持元键。此外，还支持 `getopt` 和 `getopt_long`。与此模块相关的各种 Kconfig 配置选项可用于仅包含所需功能，从而优化应用程序内存使用。

# Zephyr Shell 网络命令与应用分析

可以构建支持 Zephyr 网络命令的 shell，以便运行 Linux 命令行网络命令。可用的命令如下面的屏幕截图所示。

Zephyr 仓库中的示例 `zephyr\samples\net\sockets\echo_server` 可用于探索一些 Zephyr shell 网络命令。关于将 Zephyr shell 集成到应用程序中的更多详细信息，请参阅 Zephyr 文档：`https://docs.zephyrproject.org/latest/services/shell/index.xhtml`。

## 网络子命令

图 8-6 显示了可用的网络 `net` 子命令。这些子命令在远程设备的网络故障排除中非常有用。

![img/600499_1_En_8_Fig6_HTML.jpg](img/600499_1_En_8_Fig6_HTML.jpg)

一个终端窗口的截图，显示了网络命令及其描述，包括用于网络内存分配、数据包捕获、DNS 配置、接口信息等的命令。

图 8-6：可用的 `net` 子命令

同时，图 8-7 中的截图显示了使用 `net iface` 命令获取特定网络接口的详细信息。

![img/600499_1_En_8_Fig7_HTML.jpg](img/600499_1_En_8_Fig7_HTML.jpg)

一个深色屏幕，显示了以太网连接的网络接口详细信息，包括链路地址、MTU、标志、能力、IPv6 和 IPv4 地址、多播地址以及其他网络设置。

图 8-7：`net iface` 命令

图 8-8 展示了正在执行的“ping”操作。

![img/600499_1_En_8_Fig8_HTML.jpg](img/600499_1_En_8_Fig8_HTML.jpg)

一个深色屏幕，显示了向 IP 地址 `192.0.2.1` 执行 ping 命令的终端输出，三个 ICMP 回显请求均成功响应，往返时间为 0 毫秒。

图 8-8：`net ping` 命令输出

`echo_server` 示例 [2] 还演示了如何添加一个示例命令，该示例中包含一个子命令 `quit`。

在 shell 中运行该示例命令会产生以下输出：

```
uart:~$ sample - Sample application commands
sample - Sample application commands
Subcommands:
quit  :Quit the sample application
```

从 PC 向 Nucleo 板卡执行 ping 操作将产生类似如下的输出：

```
> ping 192.0.2.1
正在 Ping 192.0.2.1 具有 32 字节的数据:
来自 192.0.2.1 的回复: 字节=32 时间=1ms TTL=64
来自 192.0.2.1 的回复: 字节=32 时间=1ms TTL=64
来自 192.0.2.1 的回复: 字节=32 时间=1ms TTL=64
来自 192.0.2.1 的回复: 字节=32 时间=1ms TTL=64
192.0.2.1 的 Ping 统计信息:
    数据包: 已发送 = 4，已接收 = 4，丢失 = 0 (0% 丢失)，
往返行程的估计时间(以毫秒为单位):
    最短 = 1ms，最长 = 1ms，平均 = 1ms
>
```

要从 PC 通过 Telnet 连接到 Nucleo 板，命令是 `telnet 192.0.2.1 4242`，这会启动一个 telnet 会话。发送的每个字符都会被回显，例如，输入 `abcde` 将显示 `aabbccddee`。

## 研究和逆向工程（必要时）Zephyr 应用程序代码的策略

在阅读并尝试理解和分析 Zephyr 应用程序时，关键在于尝试理解诸如初始化细节、中断处理细节、涉及的线程数量以及这些线程之间的交互等内容。同样重要的是，要了解如何控制对线程间共享资源的访问，以及在访问共享资源时使用阻塞和异步调用的各种方式。

对于复杂的应用程序，将应用程序拆分为其组件，并将这些组件的组合合并到更简单、可以在更简单上下文中分析的局部应用程序中，会很有帮助。

以 `echo_server` 示例为例，源代码文件包含多个 `#ifdef ... #endif` 部分，可用于控制哪些代码部分包含在项目构建中，哪些被忽略。这里，关注的焦点是 TCP 和 UDP 回显服务器服务，探索 shell 网络子命令，使用基本的 `telnet` 服务功能，以及实现带有退出菜单选项的 shell 示例命令。为了说明在 PC 上运行的 Python 脚本对于测试与嵌入式设备网络连接性的实用性，我们还将介绍并探索两个 Python 脚本：一个 TCP 回显客户端脚本和一个 UDP 回显客户端脚本。

当构建基本项目（即，不使用项目源目录中任何可用的、可选的覆盖层）并将其刷写到目标板上时，终端（例如，Windows 中的 PuTTY）上显示的输出将类似于以下内容：

```
*** Booting Zephyr OS build zephyr-v3.2.0-2577-gd46b9bd12411 ***
[00:00:03.434,000]  net_config: Initializing network
[00:00:03.434,000]  net_config: Waiting interface 1 (0x20022764) to be up..               .
[00:00:03.930,000]  net_config: Interface 1 (0x20022764) coming up
[00:00:03.930,000]  net_config: IPv4 address: 192.0.2.1
[00:00:04.030,000]  net_config: IPv6 address: 2001:db8::1
[00:00:04.030,000]  net_config: IPv6 address: 2001:db8::1
[00:00:04.030,000]  net_echo_server_sample: Run echo server
[00:00:04.030,000]  net_echo_server_sample: Network connected
[00:00:04.030,000]  net_echo_server_sample: Starting...
[00:00:04.031,000]  net_echo_server_sample: Waiting for TCP connection on port 4242 (IPv6)...
[00:00:04.031,000]  net_echo_server_sample: Waiting for TCP connection on port 4242 (IPv4)...
[00:00:04.031,000]  net_echo_server_sample: Waiting for UDP packets on port    4242 (IPv6)...
[00:00:04.031,000]  net_echo_server_sample: Waiting for UDP packets on port    4242 (IPv4)...
uart:~$ sample
```

与之前探索的一些项目相比，此示例项目的 `prj.conf` 文件相当大。即便如此，它也只尝试包含那些必要的内容，以演示各种感兴趣的特性。对于初始学习，可以通过例如从包含构建中所有 IPv6 选项的配置文件中注释掉它们，来去除各种 IPv6 组件。

`echo_serverprj.cnf` 列表 [3]：

# 通用网络选项

```
CONFIG_NETWORKING=y
CONFIG_NET_UDP=y
CONFIG_NET_TCP=y
CONFIG_NET_IPV6=y
CONFIG_NET_IPV4=y
CONFIG_NET_SOCKETS=y
CONFIG_NET_SOCKETS_POSIX_NAMES=y
CONFIG_POSIX_MAX_FDS=6
CONFIG_NET_CONNECTION_MANAGER=y

# 内核选项
CONFIG_MAIN_STACK_SIZE=2048
CONFIG_ENTROPY_GENERATOR=y
CONFIG_TEST_RANDOM_GENERATOR=y
CONFIG_INIT_STACKS=y

# 日志记录
CONFIG_NET_LOG=y
CONFIG_LOG=y
CONFIG_NET_STATISTICS=y
CONFIG_PRINTK=y

# 网络缓冲区
CONFIG_NET_PKT_RX_COUNT=16
CONFIG_NET_PKT_TX_COUNT=16
CONFIG_NET_BUF_RX_COUNT=64
CONFIG_NET_BUF_TX_COUNT=64
CONFIG_NET_CONTEXT_NET_PKT_POOL=y

# IP 地址选项
CONFIG_NET_IF_UNICAST_IPV6_ADDR_COUNT=3
CONFIG_NET_IF_MCAST_IPV6_ADDR_COUNT=4
CONFIG_NET_MAX_CONTEXTS=10

# 网络 shell
CONFIG_NET_SHELL=y
CONFIG_SHELL=y

# 网络应用选项和配置
CONFIG_NET_CONFIG_SETTINGS=y
CONFIG_NET_CONFIG_NEED_IPV6=y
CONFIG_NET_CONFIG_MY_IPV6_ADDR="2001:db8::1"
CONFIG_NET_CONFIG_PEER_IPV6_ADDR="2001:db8::2"
CONFIG_NET_CONFIG_NEED_IPV4=y
CONFIG_NET_CONFIG_MY_IPV4_ADDR="192.0.2.1"
CONFIG_NET_CONFIG_PEER_IPV4_ADDR="192.0.2.2"

# 套接字描述符数量可能需要调整

# 如果定义了超过 1 个处理程序。
CONFIG_POSIX_MAX_FDS=12

# 可以同时连接到回显服务器的客户端数量
CONFIG_NET_SAMPLE_NUM_HANDLERS=1
```

作为学习过程的一部分，可以尝试更改应用程序可用的资源，例如网络发送和接收缓冲区的数量及其大小、主堆栈大小以及回显服务器可以同时处理的客户端数量。尝试不同的网络设置和配置是另一个有用且有趣的研究方向。例如，当与 Microsoft Windows 进行网络连接时，如果尝试从嵌入式目标设备 ping PC，可能需要更改一些限制性的 Windows 防火墙设置。

## Zephyr 网络管理 API

为了健壮，嵌入式网络应用程序需要能够响应网络事件以及其他事件，例如传感器中断事件和用户交互事件。可能还需要在各种条件下关闭或启动网络接口。

Zephyr 提供了各种网络管理 API，网络应用程序以及网络层代码本身可以使用这些 API，例如，在 IP 栈的任何给定网络层调用特定的网络例程，或者在感兴趣的网络事件发生时接收通知。例如，应用程序应该能够请求在网络接口 IP 地址更改时收到通知。对于使用无线接口的应用程序，可能需要请求对例如 Wi-Fi 网络接口或 BLE 网络接口执行扫描。

为了符合 Zephyr 仅在应用程序中包含必要内容的惯例，网络管理 API 的实现是模块化和可配置的。与使用静态定义的 API 进行网络管理过程不同，Zephyr 的理念是通过 `NET_MGMT_REGISTER_REQUEST_HANDLER` 宏根据需要注册定义的过程处理程序。`net_mgmt()` API 用于为其相应的请求调用已注册的处理程序。

网络管理 API 正在发展中，应被视为“正在进行的工作”。

## 如何请求一个已定义的过程

网络管理请求的形式为 `net_mgmt(mgmt_request, ...)`，其中 `mgmt_request` 参数是一个位掩码，指示关注哪个栈层。当涉及 `net_if` 对象并请求特定的管理过程时，过程请求的详细信息将取决于相应网络栈中已实现的内容。为了最小化资源使用，`net_mgmt()` 调用是直接的。

## 监听网络事件

通过注册回调函数并提供一组感兴趣的事件来过滤回调调用上下文中的传入事件，可以处理各种网络事件的通知。`net_mgmt_add_event_callback()` 函数用于注册回调函数，而 `net_mgmt_del_event_callback()` 用于注销回调。Zephyr 还提供了一个 `net_mgmt_init_event_callback()` 辅助函数，用于初始化回调结构。

当发生与回调事件集匹配的事件时，会使用实际的事件代码调用关联的回调函数。在合理的情况下，不同的事件可以由同一个回调函数处理。为了处理误报，回调处理函数必须根据其准备处理的特定网络事件来检查事件代码（作为参数传递）。

要从多个层接收事件，需要注册多个监听器，每个被监听的层对应一个监听器。不同层的事件可以共享同一个回调处理函数。

以下代码片段以模板形式说明了如何定义和注册回调：

```c
#define EVENT_IFACE_SET (NET_EVENT_IF_xxx | NET_EVENT_IF_yyy)
#define EVENT_IPV4_SET (NET_EVENT_IPV4_xxx | NET_EVENT_IPV4_yyy)
struct net_mgmt_event_callback iface_callback;
struct net_mgmt_event_callback ipv4_callback;
void callback_handler(struct net_mgmt_event_callback *cb,
uint32_t mgmt_event, struct net_if *iface)
{
    if (mgmt_event == NET_EVENT_IF_xxx) {
        /* 处理 NET_EVENT_IF_xxx */
    } else if (mgmt_event == NET_EVENT_IF_yyy) {
        /* 处理 NET_EVENT_IF_yyy */
    } else if (mgmt_event == NET_EVENT_IPV4_xxx) {
        /* 处理 NET_EVENT_IPV4_xxx */
    } else if (mgmt_event == NET_EVENT_IPV4_yyy) {
        /* 处理 NET_EVENT_IPV4_yyy */
    } else {
        /* 虚假（误报）调用。 */
    }
}
void register_cb(void)
{
    net_mgmt_init_event_callback(&iface_callback, callback_handler,
                                 EVENT_IFACE_SET);
    net_mgmt_init_event_callback(&ipv4_callback, callback_handler,
                                 EVENT_IPV4_SET);
    net_mgmt_add_event_callback(&iface_callback);
    net_mgmt_add_event_callback(&ipv4_callback);
}
```

## 如何定义网络管理过程

可以通过定义一个处理程序并将其注册到关联的 `mgmt_request` 代码，来提供特定于某个协议栈实现的额外管理过程。

管理请求代码根据所关注的层在相关位置定义。在 L2 层，部分关注点将集中在所使用的技术上。例如，在 IP 层，管理请求代码将在 `include/zephyr/net/net_event.h` 头文件中声明；而对于以太网（L2 技术），则将在 `include/zephyr/net/ethernet.h` 中声明。

处理函数的签名形式如下：

```c
static int some_handler(uint32_t mgmt_event, struct net_if *iface, void *data, size_t len);
```

该处理程序将按照以下模式注册到关联的 `mgmt_request` 代码：

```c
NET_MGMT_REGISTER_REQUEST_HANDLER(, your_handler);
```

然后，新的管理过程可以这样调用：

```c
net_mgmt(, ...);
```

## 发出网络事件信号

使用 `net_mgmt_event_notify()` 函数并为其提供网络事件代码，可以发出特定网络事件的信号。事件代码也可以在特定 L2 技术管理头文件中找到，例如，如果监听 802.15.4 L2 上的事件，可以在 `include/zephyr/net/ieee802154_mgmt.h` 中找到。

函数指针 `net_mgmt_request_handler_t` 定义如下：

```
# 网络管理接口函数

typedef int (*net_mgmt_request_handler_t)(uint32_t mgmt_request, struct net_if *iface, void *data, size_t len);
```

其中 `mgmt_request` 是调用处理程序的请求值，`iface` 是指向 `struct net_if` 的指针（如果请求绑定到网络接口，否则为 NULL），`data` 是指向处理程序要使用的数据的有效指针（否则为 NULL），`len` 是 `data` 所指向内存的字节长度。

用户的回调处理函数签名定义如下：

```
typedef void (*net_mgmt_event_handler_t)(struct net_mgmt_event_callback *cb, uint32_t mgmt_event, struct net_if *iface);
```

其中 `cb` 是拥有此处理程序的 `struct net_mgmt_event_callback`，`mgmt_event` 是被通知的网络事件，`iface` 是指向事件所属的 `struct net_if` 的指针（如果该事件是接口事件，否则为 NULL）。

Zephyr 的网络管理 API 函数包括事件回调初始化函数、添加和删除回调事件的函数、事件通知函数、用于同步或异步等待事件掩码的函数，以及由网络协议栈核心用于初始化网络事件处理的函数。

```
static inline void net_mgmt_init_event_callback(
    struct net_mgmt_event_callback *cb,
    net_mgmt_event_handler_t handler,
    uint32_t mgmt_event_mask)
```

是一个辅助函数，用于初始化 `struct net_mgmt_event_callback`。它接受的参数包括：`cb`，一个有效的应用程序回调结构体指针；`handler`，一个有效的处理函数指针；以及 `mgmt_event_mask`，一个与该处理函数相关的事件掩码。

`void net_mgmt_add_event_callback(struct net_mgmt_event_callback *cb)` 是用于添加用户回调的函数，而 `void net_mgmt_del_event_callback(struct net_mgmt_event_callback *cb)` 是用于删除用户回调的函数。

事件通过以下函数进行通知：

```
void net_mgmt_event_notify_with_info(uint32_t mgmt_event,
    struct net_if *iface,
    const void *info,
    size_t length)
```

与通知函数相关，如果未定义 `CONFIG_NET_MGMT_EVENT_INFO`，则 `info` 和 `length` 参数将被禁用。

用于同步等待事件的函数是：

```
int net_mgmt_event_wait(uint32_t mgmt_event_mask, uint32_t *raised_event, struct net_if **iface, const void **info, size_t *info_length, k_timeout_t timeout)
```

其中 `mgmt_event_mask` 是要等待的事件掩码，`raised_event` 是一个指向 `uint32_t` 的指针，用于存储被触发的事件（如果对该信息不感兴趣，可以为 NULL），`iface` 是一个指向接口占位符的指针，该接口是事件来源，`info` 是一个有效指针，用于用户希望获取与事件关联的信息的场景（否则为 NULL），`info_length` 是信息内存区域的大小（仅在 info 不为 NULL 时有效），`timeout` 是超时延迟（超时值为 `K_FOREVER` 表示无限等待）。返回值在成功时为 0，否则为负错误码。如果发生超时，则返回 `-ETIMEDOUT`。

```
int net_mgmt_event_wait_on_iface(struct net_if *iface,
    uint32_t mgmt_event_mask, uint32_t *raised_event,
    const void **info, size_t *info_length, k_timeout_t timeout)
```

用于在特定接口上同步等待事件掩码。参数含义与前述相同。

最后，`void net_mgmt_event_init(void)` 由网络协议栈核心用于初始化网络事件处理。

`struct net_mgmt_event_callback` 结构体在 `net/net_mgmt.h` 中定义如下：

```
struct net_mgmt_event_callback {
    sys_snode_t node;
    union {
        /* 用于通知所有者的实际回调函数 */
        net_mgmt_event_handler_t handler;
        /* 内部用于同步 net_mgmt_event_wait() 函数的信号量 */
        struct k_sem *sync_call;
    };
#ifdef CONFIG_NET_MGMT_EVENT_INFO
    const void *info;
    size_t info_length;
#endif
    union {
        uint32_t event_mask;
        uint32_t raised_event;
    };
};
```

它用于与向网络管理事件部分注册回调相结合，以便允许此结构体的所有者基于给定的事件掩码获取网络事件通知。其成员包括：`sys_snode_t node`，用于内部将回调插入到列表中；一个联合体，由 `net_mgmt_event_handler_t handler`（用于通知所有者的实际回调函数）和 `struct k_sem *sync_call`（内部用于同步 `net_mgmt_event_wait()` 函数的信号量）组成；以及另一个联合体，由 `uint32_t event_mask`（一个网络事件掩码，当这些事件发生时，应调用处理函数）和 `uint32_t raised_event`（一个内部占位符，用于同步事件等待成功解锁某个事件时使用）组成。

`union net_mgmt_event_callback.[anonymous]` 是一个网络事件掩码，当这些事件发生时，应调用处理函数。这种掩码可以根据需要修改，以控制是否调用处理函数。

Shell 模块实例可以连接到各种传输层，用于命令输入和输出。支持的传输层包括 Segger RTT、SMP、Telnet、UART 和 USB。

## Zephyr Shell 模块

如前所述，Shell 模块是一个类 Unix 的 Shell，可以通过添加用户定义的命令集进行扩展。

## Shell 命令

Shell 命令以树状结构组织，并分为多个类别。根命令（第 0 级命令）被收集在一起，并在专用的内存区域中按字母顺序排序。静态子命令（级别 > 0）是在编译时已知数量和语法的命令，在软件中创建。动态子命令（级别 > 0）是在软件中动态创建的，其数量和语法不必在编译时已知。

## 命令创建宏

Zephyr 提供了一组丰富的宏用于添加 Shell 命令，此处列出并附有简要说明。根命令必须具有不同的名称，可以使用 `SHELL_CMD_REGISTER` 宏创建。对于有条件创建的根命令（如果设置了编译时标志），则有 `SHELL_COND_CMD_REGISTER` 宏。

可以创建接受参数的根命令，在这种情况下，应使用 `SHELL_CMD_ARG_REGISTER` 宏。在设置了编译时标志的条件下，有条件地创建接受参数的命令的变体是 `SHELL_COND_CMD_ARG_REGISTER`。其他宏包括用于初始化命令的 `SHELL_CMD` 及其条件变体 `SHELL_COND_CMD`。其他宏还包括用于在给定编译时表达式非零时初始化命令的 `SHELL_EXPR_CMD`，以及用于初始化带参数命令的 `SHELL_CMD_ARG`。此外，还有用于在设置了编译时标志时初始化带参数命令的宏 `SHELL_COND_CMD_ARG`，以及用于在编译时表达式非零时初始化带参数命令的宏 `SHELL_EXPR_CMD_ARG`。对于创建静态子命令数组，提供了 `SHELL_STATIC_SUBCMD_SET_CREATE` 宏，而对于创建字典子命令数组，相应的宏是 `SHELL_SUBCMD_DICT_SET_CREATE`。

最后，可以使用 `SHELL_DYNAMIC_CMD_CREATE` 宏创建动态子命令数组。

命令可以在系统中任何包含 `include/zephyr/shell/shell.h` 的文件中创建，并且这些创建的命令对所有 Shell 实例都可用。

## 创建静态命令

以下代码片段基于 Zephyr 文档 [4]，说明了创建根命令和一组关联子命令的过程。

![](img/600499_1_En_8_Fig9_HTML.jpg)

一个示意图。标记为 demo 的静态数据结构，带有子节点 params、ping 和 NULL 终止符，各组件之间存在层级关系。

图 8-9

根命令和子命令示意图 [4]

```c
/* 为命令 "demo" 创建子命令（第 1 级命令）数组。 */
SHELL_STATIC_SUBCMD_SET_CREATE(sub_demo,
SHELL_CMD(params, NULL, "打印参数命令。",
cmd_demo_params),
SHELL_CMD(ping,   NULL, "Ping 命令。", cmd_demo_ping),
SHELL_SUBCMD_SET_END
);
/* 创建根（第 0 级）命令 "demo" */
SHELL_CMD_REGISTER(demo, &sub_demo, "Demo 命令", NULL);
```

## 字典命令

这些是静态命令，命令处理程序会处理一个键值对，该键值对由一个字符串（键）和与该键对应的数据（值）组成。该字符串通常是对给定数据的描述。其基本概念是将该字符串用作命令提示符语法，并在命令处理过程中使用相应的数据。

以下是一个说明性示例，涉及实现一个用于设置与 ADC 转换器关联的放大器增益的命令。在此示例中，字符串将指示增益值，而值将是相应的整数值，该整数值将用于 ADC 驱动程序 API。此场景的命令处理程序代码可能按照以下代码片段所示的方式实现：

```c
static int gain_cmd_handler(const struct shell *shell,
size_t argc, char **argv, void *data)
{
int gain;
/* data value corresponds to called command syntax */
gain = (int)data;
adc_set_gain(gain);
shell_print(shell, "ADC gain set to: %s\n"
"Value send to ADC driver: %d",
argv[0],
gain);
return 0;
}
SHELL_SUBCMD_DICT_SET_CREATE(sub_gain, gain_cmd_handler,
(gain1, 1), (gain2, 2), (gain3, 3), (gain4, 4)
);
SHELL_CMD_REGISTER(gain, &sub_gain, "Set ADC gain", NULL);
```

Zephyr shell 还支持动态添加子命令。在实际项目中动态添加子命令需要在应用程序设计阶段仔细考虑。必须考虑动态添加子命令的安全方面，这将涉及仔细的测试和分析。

## Shell 与回显服务器示例

此项目的配置如下所示：

```
# Network shell
CONFIG_NET_SHELL=y
CONFIG_SHELL=y

# Generic networking options
CONFIG_NETWORKING=y
CONFIG_NET_UDP=y
CONFIG_NET_TCP=y
CONFIG_NET_IPV6=y
CONFIG_NET_IPV4=y
CONFIG_NET_SOCKETS=y
CONFIG_NET_SOCKETS_POSIX_NAMES=y
CONFIG_POSIX_MAX_FDS=6
CONFIG_NET_CONNECTION_MANAGER=y
```

`CONFIG_SHELL=y` 意味着回显服务器应用程序将包含 shell 和 shell 网络命令。

`prj.conf` 语句 `CONFIG_NET_CONNECTION_MANAGER=y` 意味着该应用程序在构建时支持 IPv4、IPv6、UDP 和 TCP。

回显服务器应用程序的初始化由函数 `init_app()` 处理。如果应用程序在构建时启用了 TLS 支持（此处并非如此），则会条件性地包含用于初始化 TLS 的代码。在本文探讨的 `init_app()` 代码片段中，将不涉及与 TLS 相关的代码。

```c
init_app() edited code snippet :
static void init_app(void) {
#if defined(CONFIG_USERSPACE)
struct k_mem_partition *parts[] = {
#if Z_LIBC_PARTITION_EXISTS
&z_libc_partition,
#endif
&app_partition
};
int ret = k_mem_domain_init(&app_domain, ARRAY_SIZE(parts), parts);
__ASSERT(ret == 0, "k_mem_domain_init() failed %d", ret);
ARG_UNUSED(ret);
#endif
k_sem_init(&quit_lock, 0, K_SEM_MAX_LIMIT);
LOG_INF(APP_BANNER);
if (IS_ENABLED(CONFIG_NET_CONNECTION_MANAGER)) {
net_mgmt_init_event_callback(&mgmt_cb, event_handler, EVENT_MASK);
net_mgmt_add_event_callback(&mgmt_cb);
net_conn_mgr_resend_status();
}
init_vlan();
init_tunnel();
init_usb();
}
```

此代码中的以下语句很重要：`k_sem_init(&quit_lock, 0, K_SEM_MAX_LIMIT);`

它初始化了应用程序的 `quit_lock` 信号量。其效果是，任何试图获取此信号量的线程都将阻塞。在应用程序中，当用户在 shell 中运行 `sample quit` 命令时，该信号量会被释放。函数 `main()` 的最后几行展示了这如何影响与 `main()` 关联的应用程序线程：

```c
k_sem_take(&quit_lock, K_FOREVER);
if (connected) {
stop_udp_and_tcp();
}
}
```

在调用 `k_sem_take` 之后，线程将阻塞，直到信号量被释放。一旦解除阻塞，它将（优雅地）停止 UDP 和 TCP 服务。

在 `main()` 中，调用 `init_app()` 之后，接下来的代码行负责启动 TCP 和 UDP 以及回显服务器服务：

```c
if (!IS_ENABLED(CONFIG_NET_CONNECTION_MANAGER)) {
/* If the config library has not been configured to
* start the app only after we have a connection,
* then we can start it right away.
*/
k_sem_give(&run_app);
}
/* Wait for the connection. */
k_sem_take(&run_app, K_FOREVER);
start_udp_and_tcp();
```

启动和停止 TCP 和 UDP 的代码很简单。

```c
static void start_udp_and_tcp(void){
LOG_INF("Starting...");
if (IS_ENABLED(CONFIG_NET_TCP)) {
start_tcp();
}
if (IS_ENABLED(CONFIG_NET_UDP)) {
start_udp();
}
}
static void stop_udp_and_tcp(void) {
LOG_INF("Stopping...");
if (IS_ENABLED(CONFIG_NET_UDP)) {
stop_udp();
}
if (IS_ENABLED(CONFIG_NET_TCP)) {
stop_tcp();
}
}
```

实际工作由函数 `start_udp()`、`start_tcp()`、`stop_udp()` 和 `stop_tcp()` 完成。

回显服务器代码使用了以下与 TCP 和 UDP 配置及处理相关的数据结构 `struct data` 和 `struct configs`，其详细信息如下面的代码片段所示。

# Zephyr RTOS 内存分区与线程管理解析

以下是关于 `echo_server.c` 中 `struct configs conf` 的结构、`APP_DMEM` 宏的定义，以及 `start_udp()` 和 `start_tcp()` 函数如何管理内存域和线程的代码片段与说明。

```
struct data {
const char *proto;
struct {
int sock;
char recv_buffer[RECV_BUFFER_SIZE];
uint32_t counter;
atomic_t bytes_received;
struct k_work_delayable stats_print;
} udp;
struct {
int sock;
atomic_t bytes_received;
struct k_work_delayable stats_print;
struct {
int sock;
char recv_buffer[RECV_BUFFER_SIZE];
uint32_t counter;
} accepted[CONFIG_NET_SAMPLE_NUM_HANDLERS];
} tcp;
};
struct configs {
struct data ipv4;
struct data ipv6;
};
extern struct configs conf;
```

`struct configs conf` 在 `echo_server.c` 中定义并初始化如下：

```c
APP_DMEM struct configs conf = {
.ipv4 = {
.proto = "IPv4",
},
.ipv6 = {
.proto = "IPv6",
},
};
```

要彻底弄清楚 `APP_DMEM` 的作用，需要做一些“侦探工作”。

原来，`APP_DMEM` 是在文件 `common.h` 中通过 `#define` 定义的，如下所示：

```c
#if defined(CONFIG_USERSPACE)
#include 
extern struct k_mem_partition app_partition;
extern struct k_mem_domain app_domain;
#define APP_BMEM K_APP_BMEM(app_partition)
#define APP_DMEM K_APP_DMEM(app_partition)
#else
#define APP_BMEM
#define APP_DMEM
#endif
```

如果定义了 `CONFIG_USERSPACE`，那么在应用程序中，用户线程将以与内核线程不同的特权级别运行。许多实现 Zephyr RTOS 应用程序的处理器都带有 MPU（内存保护单元），而 Zephyr 提供了多种创建和管理内存分区的机制。

echo 服务器应用程序在文件 `echo-server.c` 中定义了一个 `app_partition` 和一个 `struct k_mem_domain` 类型的变量 `app_domain`。

```c
#if defined(CONFIG_USERSPACE)
K_APPMEM_PARTITION_DEFINE(app_partition);
struct k_mem_domain app_domain;
#endif
```

诸如 `app_partition` 这样的自动内存分区被配置为读写区域，并通过 `K_APPMEM_PARTITION_DEFINE()` 进行定义。然后，全局变量通过 `K_APP_DMEM()`（用于已初始化的数据）和 `K_APP_BMEM()`（用于 BSS）被路由到这个分区。

`APP_BMEM` 和 `APP_DMEM` 在 `common.h` 中的定义方式（如前面所示的代码片段）意味着：如果未定义 `CONFIG_USERSPACE`，它们将展开为空；但如果定义了，它们将分别展开为 `K_APP_BMEM` 和 `K_APP_DMEM`。

`start_udp()` 的代码片段如下：

```c
void start_udp(void){
if (IS_ENABLED(CONFIG_NET_IPV6)) {
#if defined(CONFIG_USERSPACE)
k_mem_domain_add_thread(&app_domain, udp6_thread_id);
#endif
k_work_init_delayable(&conf.ipv6.udp.stats_print, print_stats);
k_thread_name_set(udp6_thread_id, "udp6");
k_thread_start(udp6_thread_id);
}
if (IS_ENABLED(CONFIG_NET_IPV4)) {
#if defined(CONFIG_USERSPACE)
k_mem_domain_add_thread(&app_domain, udp4_thread_id);
#endif
k_work_init_delayable(&conf.ipv4.udp.stats_print,
print_stats);
k_thread_name_set(udp4_thread_id, "udp4");
k_thread_start(udp4_thread_id);
}
}
```

在 `start_udp()` 中，线程 `udp4_thread_id` 和 `udp6_thread_id`（如果应用程序配置为支持 IPv6）通过调用 `k_mem_domain_add_thread` 被添加到 `app_domain` 内存域中。`print_stats` 处理程序与可延迟工作队列项 `conf.ipv4.udp.stats_print` 和 `conf.ipv6.udp.stats_print`（如果应用程序配置为支持 IPv6）相关联，用于执行统计信息的打印；线程名称被分配，然后 udp4 和 udp6 线程被启动。

`start_tcp()` 的代码遵循相同的模式。

```c
void start_tcp(void) {
int i;
for (i = 0; i < CONFIG_NET_SAMPLE_NUM_HANDLERS; i++) {
conf.ipv6.tcp.accepted[i].sock = -1;
conf.ipv4.tcp.accepted[i].sock = -1;
#if defined(CONFIG_NET_IPV4)
tcp4_handler_in_use[i] = false;
#endif
#if defined(CONFIG_NET_IPV6)
tcp6_handler_in_use[i] = false;
#endif
}
#if defined(CONFIG_NET_IPV6)
#if defined(CONFIG_USERSPACE)
k_mem_domain_add_thread(&app_domain, tcp6_thread_id);
for (i = 0; i < CONFIG_NET_SAMPLE_NUM_HANDLERS; i++) {
k_mem_domain_add_thread(&app_domain,
&tcp6_handler_thread[i]);
k_thread_access_grant(tcp6_thread_id,
&tcp6_handler_thread[i]);
k_thread_access_grant(tcp6_thread_id,
&tcp6_handler_stack[i]);
}
#endif
k_work_init_delayable(&conf.ipv6.tcp.stats_print, print_stats);
k_thread_start(tcp6_thread_id);
#endif
#if defined(CONFIG_NET_IPV4)
#if defined(CONFIG_USERSPACE)
k_mem_domain_add_thread(&app_domain, tcp4_thread_id);
for (i = 0; i < CONFIG_NET_SAMPLE_NUM_HANDLERS; i++) {
k_mem_domain_add_thread(&app_domain,
&tcp4_handler_thread[i]);
k_thread_access_grant(tcp4_thread_id,
&tcp4_handler_thread[i]);
k_thread_access_grant(tcp4_thread_id,
&tcp4_handler_stack[i]);
}
#endif
k_work_init_delayable(&conf.ipv4.tcp.stats_print, print_stats);
k_thread_start(tcp4_thread_id);
#endif
}
```

TCP 情况下的不同之处在于，由于 TCP 是面向连接的，应用程序可能需要同时支持多个连接，这就是为什么会有多个处理程序，每个处理程序都关联一个线程。处理程序的数量是可配置的，取决于可用的处理资源以及特定实现应支持的并发 TCP 连接数。

用于处理 udp4 和 udp6 的线程在文件 `udp.c` 中使用 `K_THREAD_DEFINE` 定义，在文件 `tcp.c` 中也使用 `K_THREAD_DEFINE` 定义。

用于处理 `tcp4` 和 `tcp6` 的线程在`tcp.c`中类似地定义。

```c
K_THREAD_DEFINE(udp4_thread_id, STACK_SIZE,
process_udp4, NULL, NULL, NULL,
THREAD_PRIORITY,
IS_ENABLED(CONFIG_USERSPACE) ? K_USER : 0, -1);
K_THREAD_DEFINE(udp6_thread_id, STACK_SIZE,
process_udp6, NULL, NULL, NULL,
THREAD_PRIORITY,
IS_ENABLED(CONFIG_USERSPACE) ? K_USER : 0, -1);
```

函数`process_udp4()`和`process_udp6()`非常相似，仅在套接字创建的细节上有所不同。以下代码片段展示了`process_udp4()`的实现方式：

```c
static void process_udp4(void) {
int ret;
struct sockaddr_in addr4;
(void)memset(&addr4, 0, sizeof(addr4));
addr4.sin_family = AF_INET;
addr4.sin_port = htons(MY_PORT);
ret = start_udp_proto(&conf.ipv4, (struct sockaddr *)&addr4, sizeof(addr4));
if (ret < 0) {
quit();
return;
}
k_work_reschedule(&conf.ipv4.udp.stats_print,
K_SECONDS(STATS_TIMER));
while (ret == 0) {
ret = process_udp(&conf.ipv4);
if (ret < 0) {
quit();
}
}
}
```

上述函数通过将协议成员`sin_family`指定为`AF_INET`（表示 IPv4）来初始化一个`sockaddr_in`结构体。在`process_udp6()`中，协议是`AF_INET6`（表示 IPv6）。`sin_port`成员被初始化为服务器端口号（#defined 为`MY_PORT`），并使用函数`htons()`来确保通过 IP 发送数据时的字节序（即网络字节序）是正确的（即大端序）。UDP 处理的下一步由函数`start_udp_proto()`执行。以下代码片段展示了该函数中执行的套接字绑定细节：

```c
static int start_udp_proto(struct data *data,
struct sockaddr *bind_addr,socklen_t bind_addrlen) {
int ret;
data->udp.sock = socket(bind_addr->sa_family,
SOCK_DGRAM, IPPROTO_UDP);
if (data->udp.sock < 0) {
printk("Failed to create %s socket: %d\n",
data->proto, errno);
return -errno;
}
ret = bind(data->udp.sock, bind_addr, bind_addrlen);
if (ret < 0) {
printk("Failed to bind %s socket: %d\n",
data->proto, errno);
ret = -errno;
}
return ret;
}
```

回到`process_udp4`，如果`start_udp_proto`返回成功，则调用`k_work_reschedule()`来更新网络统计信息打印工作队列的工作，然后调用`process_udp()`来处理接收到的 UDP 数据。由于 UDP 无论运行在 IPv4 还是 IPv6 上都是相同的，因此`process_udp()`也用于处理通过 IPv6 发送的 UDP 数据。

`process_udp()`使用`recvfrom()`来处理到达的 UDP 数据报，并使用`sendto()`来发送响应数据报。`process_udp()`函数实现了 UDP echo 服务器的行为。本质上，该函数将接收到的数据报复制到接收缓冲区，然后将其发送回原始客户端，如下面的`process_udp()`代码片段所示：

```c
static int process_udp(struct data *data) {
int ret = 0;
int received;
struct sockaddr client_addr;
socklen_t client_addr_len;
NET_INFO("Waiting for UDP packets on port %d (%s)...",   MY_PORT, data->proto);
do {
client_addr_len = sizeof(client_addr);
received = recvfrom(data->udp.sock,
data->udp.recv_buffer, sizeof(data->udp.recv_buffer), 0,
&client_addr, &client_addr_len);
if (received proto, errno);
ret = -errno;
break;
} else if (received) {
atomic_add(&data->udp.bytes_received, received);
}
ret = sendto(data->udp.sock, data->udp.recv_buffer,
received, 0, &client_addr, client_addr_len);
if (ret proto, errno);
ret = -errno;
break;
}
if (++data->udp.counter % 1000 == 0U) {
NET_INFO("%s UDP: Sent %u packets", data->proto,
data->udp.counter);
}
NET_DBG("UDP (%s): Received and replied with %d bytes",
data->proto, received);
} while (true);
return ret;
}
```

UDP 回显服务器服务可以通过在 PC 上运行一个简单的 Python 脚本来测试，例如以下脚本：

```python
import socket
testMessageStart       = "Test message number"
serverAddressAndPort   = ("192.0.2.1", 4242)
bufferSize             = 1024

# Create a client side UDP socket
with socket.socket(family=socket.AF_INET, type=socket.SOCK_DGRAM)\
as UDPClientSocket:

# Send a few test messages to the Echo Server
for num in ("1","2","3","4","5","6","7","8","9") :
message = testMessageStart + " " + num
messageSize = str.encode(message)
UDPClientSocket.sendto(messageSize, serverAddressAndPort)
serverResponse = UDPClientSocket.recvfrom(bufferSize)
response = "Echo from UDP Server{}" \
.format(serverResponse[0].decode("utf-8"))
print(response)
```


在 TCP 回显服务器代码中，文件 `tcp.c` 里的函数 `process_tcp4()` 和 `process_tcp6()` 遵循与 `process_udp4()` 和 `process_udp6()` 相同的模式，并最终调用 TCP 处理函数 `process_tcp()`。由于 TCP 是一种面向连接的流式协议，通过 TCP 读写数据类似于对文件进行读写。`process_tcp()` 的代码与 `process_udp()` 的代码不同。

以下代码片段展示了 `process_tcp()` 中用于处理基于 IPv4 的 TCP 请求和响应的代码。处理基于 IPv6 的 TCP 请求和响应的代码类似，可查阅原始源代码了解详情。

```c
static int process_tcp(struct data *data) {
    int client;
    int slot;
    struct sockaddr_in client_addr;
    socklen_t client_addr_len = sizeof(client_addr);

    LOG_INF("Waiting for TCP connection on port %d (%s)...",
            MY_PORT, data->proto);
    client = accept(data->tcp.sock,
                    (struct sockaddr *)&client_addr, &client_addr_len);
    if (client < 0) {
        LOG_ERR("TCP (%s): accept error %d", data->proto, -errno);
        return 0;
    }

    slot = get_free_slot(data);
    if (slot < 0) {
        LOG_ERR("TCP (%s): no free slot", data->proto);
        close(client);
        return 0;
    }

    data->tcp.accepted[slot].sock = client;
    LOG_INF("TCP (%s): Accepted connection", data->proto);

#define MAX_NAME_LEN sizeof("tcp4[0]")
    if (client_addr.sin_family == AF_INET) {
        tcp4_handler_in_use[slot] = true;
        k_thread_create(
            &tcp4_handler_thread[slot],
            tcp4_handler_stack[slot],
            K_THREAD_STACK_SIZEOF(tcp4_handler_stack[slot]),
            (k_thread_entry_t)handle_data,
            INT_TO_POINTER(slot), data,
            &tcp4_handler_in_use[slot],
            THREAD_PRIORITY,
            IS_ENABLED(CONFIG_USERSPACE) ? K_USER |
            K_INHERIT_PERMS : 0,
            K_NO_WAIT);

        if (IS_ENABLED(CONFIG_THREAD_NAME)) {
            char name[MAX_NAME_LEN];

            snprintk(name, sizeof(name), "tcp4[%d]", slot);
            k_thread_name_set(&tcp4_handler_thread[slot], name);
        }
    }

    return 0;
}
```

由于 TCP 是面向连接的，因此需要跟踪与活动连接相关的操作。与一个服务器套接字关联的最大 TCP 连接数是可配置的。跟踪连接有几种可行的方法。一种是单线程方法，即单个线程跟踪所有连接；另一种是为每个连接分配一个独立的处理线程。示例回显服务器实现为每个连接分配了一个独立的线程，接下来将探讨相关代码。

## 配置 TCP 服务器应用程序为每个连接使用独立线程

首先，需要切实理解在服务器端和客户端建立 TCP/IP 连接所涉及的各种数据结构及 API 函数。

## 与 TCP/IP 服务器端连接相关的数据结构

`conf` 全局变量中的 `conf.ipv4.tcp` 元素类型为：

```c
struct {
    int sock;
    atomic_t bytes_received;
    struct k_work_delayable stats_print;
    struct {
        int sock;
        char recv_buffer[RECV_BUFFER_SIZE];
        uint32_t counter;
    } accepted[CONFIG_NET_SAMPLE_NUM_HANDLERS];
}
```

元素 `conf.ipv4.tcp.accepted` 是一个数组，其元素类型为：

```c
struct {
    int sock;
    char recv_buffer[RECV_BUFFER_SIZE];
    uint32_t counter;
}
```

`accepted` 数组可视为一个槽位数组，每个槽位可分配给某个连接处理线程，也可能未被分配。函数 `get_free_slot()` 遍历 `accepted` 数组，寻找一个空闲槽位（即 `sock` 值小于零的槽位），并返回找到的第一个“空闲”槽位。

```c
static int get_free_slot(struct data *data)
{
    int i;

    for (i = 0; i < CONFIG_NET_SAMPLE_NUM_HANDLERS; i++) {
        if (data->tcp.accepted[i].sock < 0) {
            return i;
        }
    }

    return -1;
}
```

`accepted` 数组在函数 `start_tcp()` 中使用以下代码进行初始化：

```c
for (i = 0; i < CONFIG_NET_SAMPLE_NUM_HANDLERS; i++) {
    conf.ipv6.tcp.accepted[i].sock = -1;
    conf.ipv4.tcp.accepted[i].sock = -1;
#if defined(CONFIG_NET_IPV4)
    tcp4_handler_in_use[i] = false;
#endif
    ...
}
```

### 用于管理 TCP/IP 服务器连接线程的线程结构池

用于处理连接线程的线程结构池在`tcp.h`中定义为一个全局变量数组，其元素类型为`struct k_thread`；定义如下：

```c
static struct k_thread
    tcp4_handler_thread[CONFIG_NET_SAMPLE_NUM_HANDLERS];
static APP_BMEM bool
    tcp4_handler_in_use[CONFIG_NET_SAMPLE_NUM_HANDLERS];
```

该数组中的元素会被初始化，使得所有有效索引值对应的元素满足：

```c
tcp4_handler_in_use[i] = false;
```

在`start_tcp`函数中，当启用`CONFIG_USERSPACE`时，处理访问权限的代码如下：

```c
#if defined(CONFIG_NET_IPV4)
#if defined(CONFIG_USERSPACE)
    k_mem_domain_add_thread(&app_domain, tcp4_thread_id);
    for (i = 0; i < CONFIG_NET_SAMPLE_NUM_HANDLERS; i++) {
        k_mem_domain_add_thread(&app_domain,
                                &tcp4_handler_thread[i]);
        k_thread_access_grant(tcp4_thread_id,
                              &tcp4_handler_thread[i]);
        k_thread_access_grant(tcp4_thread_id,
                              &tcp4_handler_stack[i]);
    }
#endif
```

找到“空闲槽位”后，下一步就是实际使用该槽位来处理与该 TCP 连接相关的数据。以下是`process_tcp()`函数中用于处理 IPv4 连接的相关代码片段。


## TCP 服务器端代码示例

```
slot = get_free_slot(data);
if (slot != -1) {
    data->tcp.accepted[slot].sock = client;
    LOG_INF("TCP (%s): Accepted connection", data->proto);
#if defined(CONFIG_NET_IPV4)
    if (client_addr.sin_family == AF_INET) {
        tcp4_handler_in_use[slot] = true;
        k_thread_create(
            &tcp4_handler_thread[slot],
            tcp4_handler_stack[slot],
            K_THREAD_STACK_SIZEOF(tcp4_handler_stack[slot]),
            (k_thread_entry_t)handle_data,
            INT_TO_POINTER(slot), data,
            &tcp4_handler_in_use[slot],
            THREAD_PRIORITY,
            IS_ENABLED(CONFIG_USERSPACE) ? K_USER |
                                          K_INHERIT_PERMS : 0,
            K_NO_WAIT);
        if (IS_ENABLED(CONFIG_THREAD_NAME)) {
            char name[MAX_NAME_LEN];
            snprintk(name, sizeof(name), "tcp4[%d]", slot);
            k_thread_name_set(&tcp4_handler_thread[slot], name);
        }
    }
#endif
}
```

需要重点注意的是动态创建线程来处理数据这一操作。一旦 `handle_data` 函数返回，该线程将终止。

## 静态 `handle_data` 函数

以下是静态（因此对 `tcp.h` 私有）的 `handle_data` 函数代码。由于本例中未使用 TLS，相关代码已省略。

```
static void handle_data(void *ptr1, void *ptr2, void *ptr3) {
    int slot = POINTER_TO_INT(ptr1);
    struct data *data = ptr2;
    bool *in_use = ptr3;
    int offset = 0;
    int received;
    int client;
    int ret;

    client = data->tcp.accepted[slot].sock;
    do {
        received = recv(client,
                        data->tcp.accepted[slot].recv_buffer + offset,
                        sizeof(
                            data->tcp.accepted[slot].recv_buffer) - offset,
                        0);
        if (received == 0) {
            /* 连接已关闭 */
            LOG_INF("TCP (%s): Connection closed", data->proto);
            break;
        } else if (received < 0) {
            LOG_INF("TCP (%s): recv failed (%d)", data->proto, errno);
            break;
        } else {
            atomic_add(&data->tcp.bytes_received, received);
        }

        offset += received;
        /* 为防止响应分片，仅在缓冲区已满或没有更多数据可读时回复 */
        if (offset ==
                sizeof(data->tcp.accepted[slot].recv_buffer) ||
            (recv(client,
                   data->tcp.accepted[slot].recv_buffer + offset,
                   sizeof(
                       data->tcp.accepted[slot].recv_buffer) - offset,
                   MSG_PEEK | MSG_DONTWAIT) == -1)) {

            ret = send(client, data->tcp.accepted[slot].recv_buffer,
                       offset, 0);
            if (ret != offset) {
                LOG_INF("TCP (%s): send failed (%d)", data->proto,
                        errno);
                break;
            }

            LOG_DBG("TCP (%s): \
Received and replied with %d bytes",
                    data->proto, offset);
            if (++data->tcp.accepted[slot].counter % 1000 == 0U) {
                LOG_INF("%s TCP: Sent %u packets", data->proto,
                        data->tcp.accepted[slot].counter);
            }
            offset = 0;
        }
    } while (true);

    *in_use = false;
    (void)close(client);
    data->tcp.accepted[slot].sock = -1;
}
```

TCP 服务器端代码看起来可能有些复杂，但其逻辑性很强，可以视为一种实现 TCP 服务器的惯用模式。

## 在 STM32 Nucleo-F767ZI 开发板上运行的回显服务器

不同的目标开发板会展现出各自的“特性和差异”，这取决于供应商实现的代码是完全集成到 Zephyr 代码树中，还是仅部分集成。向开发板烧录代码也可能是一个问题。例如，STM32 Nucleo 开发板通常预装了 ST-LINK 固件。为了使用 Segger JLink，需要将此固件替换为 Segger JLink 固件。使用 Segger JLink 固件时，有时可能会遇到许可问题，即使尝试使用 Segger 为 STM32 Nucleo 等开发板提供的“免费”非商业用途许可也是如此。这意味着，有时在运行 `west flash --runner jlink` 等命令时遇到困难，可能需要使用其他 Segger 工具（例如 Segger Ozone 调试工具）来烧录代码——顺便提一句，Segger Ozone 确实是一款非常优秀的集成调试工具。

### Python 客户端输出示例

运行 Python 回显服务器 UDP 和 TCP 客户端将产生以下输出（在 Idle IDE 中）：

```
Python 3.10.6 (tags/v3.10.6:9c7b4bd, Aug  1 2022, 21:53:49) [MSC v.1932 64 bit (AMD64)] on win32
Type "help", "copyright", "credits" or "license()" for more information.
= RESTART: C:\zsdk_Dec_2022\zephyrproject\f767zi_net_prj1-python-clients\udp_client.py
Echo from UDP Server Test message number 1
Echo from UDP Server Test message number 2
Echo from UDP Server Test message number 3
Echo from UDP Server Test message number 4
Echo from UDP Server Test message number 5
Echo from UDP Server Test message number 6
Echo from UDP Server Test message number 7
Echo from UDP Server Test message number 8
Echo from UDP Server Test message number 9
= RESTART: C:/zsdk_Dec_2022/zephyrproject/f767zi_net_prj1-python-clients/tcp_client.py
Echo from TCP Server Test message number 1
Echo from TCP Server Test message number 2
Echo from TCP Server Test message number 3
Echo from TCP Server Test message number 4
Echo from TCP Server Test message number 5
Echo from TCP Server Test message number 6
Echo from TCP Server Test message number 7
Echo from TCP Server Test message number 8
Echo from TCP Server Test message number 9
```

在 PuTTY 控制台中，相应的输出将类似于以下内容：

# Zephyr OS 回显服务器示例运行日志

```
*** 启动 Zephyr OS 构建版本 zephyr-v3.2.0-2577-gd46b9bd12411 ***
[00:00:01.614,000]  net_config: 正在初始化网络
[00:00:01.614,000]  net_config: 等待接口 1 (0x20022764) 启动...
[00:00:02.110,000]  net_config: 接口 1 (0x20022764) 已启动
[00:00:02.110,000]  net_config: IPv4 地址: 192.0.2.1
[00:00:02.211,000]  net_config: IPv6 地址: 2001:db8::1
[00:00:02.212,000]  net_echo_server_sample: 运行回显服务器
[00:00:02.212,000]  net_echo_server_sample: 网络已连接
[00:00:02.212,000]  net_echo_server_sample: 正在启动...
[00:00:02.212,000]  net_echo_server_sample: 正在等待端口 4242 上的 TCP 连接 (IPv6)...
[00:00:02.212,000]  net_echo_server_sample: 正在等待端口 4242 上的 TCP 连接 (IPv4)...
[00:00:02.213,000]  net_echo_server_sample: 正在等待端口 4242 上的 UDP 数据包 (IPv6)...
[00:00:02.213,000]  net_echo_server_sample: 正在等待端口 4242 上的 UDP 数据包 (IPv4)...
[00:00:29.570,000]  net_echo_server_sample: `process_udp`: (udp4): UDP (IPv4): 收到并回复了 21 字节
[00:00:29.582,000]  net_echo_server_sample: `process_udp`: (udp4): UDP (IPv4): 收到并回复了 21 字节
[00:00:29.588,000]  net_echo_server_sample: `process_udp`: (udp4): UDP (IPv4): 收到并回复了 21 字节
[00:00:29.593,000]  net_echo_server_sample: `process_udp`: (udp4): UDP (IPv4): 收到并回复了 21 字节
[00:00:29.597,000]  net_echo_server_sample: `process_udp`: (udp4): UDP (IPv4): 收到并回复了 21 字节
[00:00:29.602,000]  net_echo_server_sample: `process_udp`: (udp4): UDP (IPv4): 收到并回复了 21 字节
[00:00:29.608,000]  net_echo_server_sample: `process_udp`: (udp4): UDP (IPv4): 收到并回复了 21 字节
[00:00:29.613,000]  net_echo_server_sample: `process_udp`: (udp4): UDP (IPv4): 收到并回复了 21 字节
[00:00:29.619,000]  net_echo_server_sample: `process_udp`: (udp4): UDP (IPv4): 收到并回复了 21 字节
[00:01:02.213,000]  net_echo_server_sample: IPv4 UDP: 收到 3 B/秒
[00:01:19.815,000]  net_echo_server_sample: TCP (IPv4): 已接受连接
[00:01:19.815,000]  net_echo_server_sample: 正在等待端口 4242 上的 TCP 连接 (IPv4)...
[00:01:19.816,000]  net_echo_server_sample: `handle_data`: TCP (IPv4): 收到并回复了 21 字节
[00:01:19.833,000]  net_echo_server_sample: `handle_data`: TCP (IPv4): 收到并回复了 21 字节
[00:01:19.841,000]  net_echo_server_sample: `handle_data`: TCP (IPv4): 收到并回复了 21 字节
[00:01:19.848,000]  net_echo_server_sample: `handle_data`: TCP (IPv4): 收到并回复了 21 字节
[00:01:19.853,000]  net_echo_server_sample: `handle_data`: TCP (IPv4): 收到并回复了 21 字节
[00:01:19.858,000]  net_echo_server_sample: `handle_data`: TCP (IPv4): 收到并回复了 21 字节
[00:01:19.864,000]  net_echo_server_sample: `handle_data`: TCP (IPv4): 收到并回复了 21 字节
[00:01:19.869,000]  net_echo_server_sample: `handle_data`: TCP (IPv4): 收到并回复了 21 字节
[00:01:19.874,000]  net_echo_server_sample: `handle_data`: TCP (IPv4): 收到并回复了 21 字节
[00:01:19.884,000]  net_echo_server_sample: TCP (IPv4): 连接已关闭
uart:~$
```

## 本章小结

本章概述了用于实现和配置基本 TCP/IP 应用程序（包括 UDP 和 TCP）的数据结构和 API。我们仔细讲解了如何实现一个多线程 TCP 服务器应用程序的示例。此外，还介绍了 Zephyr 提供的基本命令行界面。