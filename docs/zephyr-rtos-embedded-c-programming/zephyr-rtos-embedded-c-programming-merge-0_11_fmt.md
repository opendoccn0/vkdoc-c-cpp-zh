# 12. Zephyr RTOS Wi-Fi 应用

Wi-Fi 是一种无线网络技术的品牌名称，计算机（笔记本电脑和台式机）、移动设备（智能手机和可穿戴设备）以及其他设备（如打印机、摄像机和支持 Wi-Fi 的传感器）均可使用该技术连接互联网并相互交换信息。

Wi-Fi 所依据的标准属于 IEEE 802.11 标准系列。提供无线互联网连接的设备通常称为接入点。Wi-Fi 路由器是一种兼具路由器功能的接入点。

无线局域网协议工作在 ISO-OSI 七层模型的物理层和链路层。

802.11 数据链路层由两个子层组成：逻辑链路控制（LLC）层和介质访问控制（MAC）层。802.11 使用与其他 802 局域网相同的 802.2 LLC 和 48 位寻址方式。无线局域网的 MAC 协议细节与有线局域网不同。对于 802.3 以太网局域网，载波监听多点接入/碰撞检测（CSMA/CD）协议控制着以太网站点如何接入线路，以及如何检测和处理当两个或多个设备试图同时在局域网上通信时发生的碰撞。

导致 Wi-Fi MAC 协议呈现当前形态的问题（场景）包括以下内容 [1]：

*   “近/远”问题

    *   站点（网络接口）要检测碰撞，必须能够同时发送和监听。然而，在 802.11 WLAN 中，发送信号会淹没站点检测碰撞的能力。

*   “隐藏节点”问题

    *   当接入点两侧的两个站点都能听到该接入点的活动，但彼此却听不到对方时，就会出现此问题。这可能是由于距离效应或存在某些障碍物所致。

*   在电池供电设备中使用 Wi-Fi 时对能效的需求，其中电池续航时间的考量至关重要

## 解决各种 Wi-Fi MAC 问题的方法

802.11 CSMA/CA（载波监听多点接入/碰撞避免）协议，即分布式协调功能（DCF），旨在处理“近/远”问题。在该协议中，希望发送数据的站点会监听无线传输活动；如果未检测到活动，它会再等待一个随机选择的时间段，然后如果介质仍然空闲，则开始发送。这种策略有助于降低两个或多个站点同时开始发送的概率，并有助于确保一定程度的公平性。

由于 CSMA/CA 无法保证不会发生碰撞，802.11 使用了一种显式确认（ACK）方案，即接收站点发送一个 ACK 数据包来确认数据包已完整到达。如果发送站点未检测到 ACK 帧，则假定数据包未被接收，并在等待一段随机时间后重新发送。这种确认机制会带来开销，这意味着 802.11 局域网的性能将低于同等以太网局域网。

802.11 RTS/CTS 协议旨在解决“隐藏节点”问题。当使用 RTS/CTS 时，发送站点会发送一个 RTS，并等待接入点回复一个 CTS。由于网络中的所有站点都能听到接入点，CTS 将导致它们延迟任何计划中的发送，从而为发送站点提供在不发生碰撞的情况下发送和接收数据包确认的机会。由于 RTS/CTS 通过临时预留介质给网络增加了额外的处理开销，因此通常仅在发送大型数据包时使用，因为重传这些数据包的成本会很高。

## 安全议题

IEEE 802.11 涉及身份验证和加密。身份验证用于证明特定站点是其声称的身份，因此有权在给定的覆盖区域内与第二个站点进行通信。在基础设施模式下，身份验证是在 AP（接入点）和每个站点之间建立的。

802.11 规定了两种身份验证方法：开放系统或共享密钥。

开放系统允许任何符合可能已设置的任何 MAC 地址过滤策略的客户端进行身份验证。所有身份验证数据包均以未加密方式传输。

随着 Wi-Fi 标准的发展，已经开发出各种共享密钥身份验证方案。从安全性最低到最高的身份验证方案顺序是 WEP、WPA、WPA2，然后是 WPA3 [2]。

较新的协议是在早期协议中发现弱点后开发的。有线等效加密（WEP）已被证明存在许多缺陷，不应再使用。存在现成的工具可用于破解 WEP 加密。因此，Wi-Fi 联盟于 2004 年正式淘汰了 WEP Wi-Fi 加密标准。

2003 年推出的 WPA 是 2004 年推出的 WPA2 的过渡标准。

鉴于 WPA2 中发现的漏洞而开发的 WPA3 于 2018 年发布。

WPA3 新增的功能包括：

*   通过防范暴力字典攻击实现暴力破解保护

*   公共网络隐私

*   对物联网（IoT）的安全支持

*   通过支持 192 位加密实现更强的加密

现代 WPA3 路由器支持 WPA2/WPA3 过渡模式，因为并非所有连接到接入点的设备都支持 WPA2。这是一种特殊的混合模式，使用 WPA3-Personal（下文将详细介绍）和 WPA2-Personal，允许不支持 WPA3 的旧设备连接到路由器。

WPA2 容易受到密钥重装攻击（KRACK），黑客可利用此攻击在安全连接过程中拦截并操纵新加密密钥的创建。然而，这是一种相对复杂的攻击，因此在无法使用 WPA3 的情况下，WPA2 可以提供有用的安全级别。

WPA3 要求所有连接都使用受保护的管理帧（PMF），这提供了额外的安全性。WPA3 可以使用 128 位 AES，但对于 WPA3-Enterprise 连接，则需要使用 192 位 AES。

WPA3 有三个版本：

*   WPA3-Personal

*   WPA3-Enterprise

*   Wi-Fi Enhanced Open

Wi-Fi Enhanced Open 旨在为“开放”网络上的用户提供 Wi-Fi 加密。无线路由器使用密钥对网络流量进行加密。对于 WPA-Personal，此密钥是根据路由器上设置的 Wi-Fi 密码计算得出的。出于安全原因，使用难以猜测的强密码非常重要。

## WPA3 SAE 密钥交换协议

SAE（对等同步认证）是一种密钥交换协议，它消除了加密密钥的重用，并提供了“前向保密性”。前向保密性可防止攻击者解密先前记录的互联网连接，即使他们知道 WPA3 密码。SAE 还使用点对点连接来建立交换，这可以防范中间人密钥拦截攻击。

## Wi-Fi 如何使用分配给它的无线电频谱

Wi-Fi 可以使用 2.4 GHz ISM（工业、科学、医疗）频段和 5 GHz 频段。2.4 GHz 频段非常拥挤，因为它相对较窄，并且也被其他协议（如 BLE 和 Zigbee）使用。相比之下，5 GHz 频段则不那么拥挤。尽管理论上 Wi-Fi 应完全过渡到使用 5 GHz 频谱，但实际上，这在短期内不太可能发生，因为市面上有太多 Wi-Fi 设备工作在 2.4 GHz。

Wi-Fi 一直在不断演进，以提供更快的速率、更好的安全性和更低的功耗。这些标准既有 IEEE 名称，也有 Wi-Fi 联盟名称。例如，802.11ac 也被称为 Wi-Fi 5。

Wi-Fi 的演进总结在以下几个要点中 [3]：

*   IEEE 802.11 是最初的 2.4 GHz Wi-Fi 标准，于 1997 年推出，开启了 Wi-Fi 的发展，Wi-Fi 是使用最广泛的无线计算机网络协议之一。

*   IEEE 802.11b，或称 Wi-Fi 1，于 1999 年推出，使用直接序列扩频/补码键控（DSSS/CCK）技术，以应对来自其他设备（例如微波炉、无绳电话和婴儿监视器）的干扰。其室内范围约为 ~38 米，室外范围约为 ~140 米。

*   IEEE 802.11a，或称 Wi-Fi 2，于 1999 年作为 IEEE 802.11b 的继任者推出。它使用 OFDM（正交频分复用）调制来提供更高的数据速率，并支持 5 GHz 操作。

*   IEEE 802.11g，或称 Wi-Fi 3，于 2003 年推出，在与 IEEE 802.11b 相同的 2.4 GHz 频段上，利用 OFDM 的各种增强功能，提供了高达 54 Mbit/s 的更快速率。它在消费市场中很受欢迎，因为 2.4 GHz 设备比 5 GHz 设备更便宜。

*   IEEE 802.11n，或称 Wi-Fi 4，于 2009 年作为标准推出，支持 2.4 GHz 和 5 GHz 两个频段，数据速率高达 600 Mbit/s。IEEE 802.11n 的数据吞吐量促使 WLAN 网络得以开发并部署，以替代有线网络。

*   IEEE 802.11ac，或称 Wi-Fi 5，于 2013 年推出，支持高达 3.5 Gbit/s 的数据速率，提供了更大的带宽、更多的信道和改进的调制。它是第一个支持使用多输入多输出（MIMO）技术的 Wi-Fi 标准。

*   IEEE 802.11ax，或称 Wi-Fi 6，于 2021 年发布。它支持高达 9.6 Gbit/s 的理论数据速率；然而，其底层设计旨在解决 Wi-Fi 的普遍使用可能导致在 Wi-Fi 流量密集区域（如体育场馆、音乐厅和公共交通枢纽）以及路由器必须同时与大量数字设备通信的办公室和家庭环境中性能下降的问题。

## Wi-Fi 帧与 802.11 数据包结构概述

Wi-Fi 帧主要有三种类型：

*   管理帧

*   控制帧

*   数据帧

管理帧数据包用于发现 AP（接入点）和加入 BSS（基本服务集）。它们包括诸如信标帧、探测请求和响应帧、身份验证和解除身份验证帧、关联和解除关联帧等。

控制帧数据包用于确认成功传输并预留无线介质。控制帧数据包用于传递管理和数据信息。常见的控制帧子类型有 ACK、请求发送和允许发送。

# 无线网络帧与接入点

## 数据帧

数据帧数据包包含实际数据，是唯一会从无线网络转发到有线网络的数据包。数据帧类型包括数据帧和空功能帧。

## Wi-Fi 层头部

Wi-Fi 层头部比相应的有线以太网层头部更复杂。它提供诸如信道、数据速率和信号强度等信息。

*   **信道（频率）**：这是必需的，因为无线 LAN 可能支持 3 到 25 个不同的信道。
*   **数据速率信息**：关于正在使用的数据速率。
*   **信号强度**：`–` 指示以 dBm 为单位的功率电平。它是预期信号质量的度量。

## 接入点

接入点可以看作一座桥梁，用于桥接客户端（移动站）与可访问网络上的其他设备之间的流量。在移动站能够通过接入点发送流量之前，它必须建立一个关联，使其进入适当的连接状态 [4]。

## 发现接入点

扫描附近的接入点可以采用被动或主动两种方式。

在**主动方式**中，搜索设备将其无线电依次调谐到每个支持的频道，发送一个探测请求帧，并等待大约 20`–`40 毫秒以收集该频道上接入点的探测响应帧，然后移动到下一个频道。

在**被动扫描**中，搜索设备依次调谐到每个频道，并等待一个典型的信标间隔（约 100 毫秒）以收集信标。被动扫描比主动扫描慢。

## 认证与关联

三种 802.11 连接状态如下：

*   未认证且未关联
*   已认证但未关联
*   已认证且已关联

为了实现桥接，移动站必须处于**已认证且已关联**的状态。认证涉及移动站与接入点交换一系列 802.11 管理帧。

交换序列如下图所示：

![图 12-1：移动站与接入点之间交换序列的示意图。依次为：探测请求、探测响应、开放认证序列 1、开放认证序列 2、关联请求、关联响应和数据。](img/600499_1_En_12_Fig1_HTML.jpg)

**图 12-1**：认证与关联序列图

1.  移动站发送探测请求以发现其附近的 802.11 网络。探测请求会通告移动站支持的数据速率和 802.11 能力，例如 802.11ac。由于探测请求是从移动站发送到目标二层地址，其 BSSID（接入点无线电卡的 48 位 MAC 地址）为`ff:ff:ff:ff:ff:ff`，因此所有接收到它的接入点都会响应。

2.  接收到探测请求的接入点会检查移动站是否至少有一个共同支持的数据速率。如果发现存在共同速率，则会发送一个探测响应，通告 SSID（无线网络名称）、支持的数据速率、所需的加密类型以及接入点的其他 802.11 能力。

移动站从其接收到的探测响应中选择兼容的网络。兼容性可能会考虑加密类型。当发现一个兼容的可连接网络时，移动站将尝试与该兼容的接入点进行低层 802.11 认证。初始的 802.11 认证使用开放的认证帧，并且几乎总是会成功。

3.  移动站向接入点发送一个低层 802.11 认证帧，将认证设置为开放，序列设置为`0x0001`。

4.  接入点接收认证帧，并向移动站响应一个设置为开放的认证帧，指示序列为`0x0002`。

如果接入点从尚未认证的移动站接收到除认证帧或探测请求之外的任何帧，它将响应一个解除认证帧，将移动站置于未认证且未关联的状态。该站点将需要从低层认证步骤重新开始关联过程。此时，移动站已认证但尚未关联。

某些 802.11 能力允许移动站对多个接入点进行低层认证，这可以加快在接入点之间移动时的关联过程。尽管移动站可能已对多个接入点进行了 802.11 认证，但它一次只能主动关联并通过单个接入点传输数据。

5.  一旦移动站确定它想要关联到哪个接入点，它将向该接入点发送一个关联请求。关联请求包含所需的加密类型（如果需要）以及其他兼容的 802.11 能力。

一旦接入点从已认证但尚未关联的移动站接收到一个帧，它将响应一个解除关联帧，将移动站置于已认证但未关联的状态。

6.  如果关联请求中的元素与接入点的能力匹配，接入点将为移动站创建一个关联 ID，并响应一个关联响应成功消息，授予移动站网络访问权限。

7.  现在，移动站已成功关联到接入点，数据传输可以开始。

如果在无线网络上需要 WPA/WPA2/WPA3 或 802.1X 认证，则在 802.11 关联完成后，必须进行动态密钥生成和认证，移动站才能发送数据。

# Zephyr RTOS 与 Wi-Fi 应用开发

Zephyr RTOS 框架包含对 Wi-Fi 的支持，通常通过支持各种扩展板和开发板来实现。兼容 Arduino 的扩展板示例包括 Inventek es-WIFI Shield、Adafruit WINC1500 WiFi Shield 以及基于 ESP32 处理器的 MikroElektronika WIFI and BLE Shield。Zephyr 还支持各种带有片上 Wi-Fi 的 ESP32 处理器的 ESP32 开发板，例如 Olimex ESP32 EVB。

由于本书大量使用了 Nordic Semiconductor 的 nRF 开发板，本章使用的主板将是 nRF7002 DK，它集成了 Nordic 的 nRF7002 作为 Wi-Fi 6 配套 IC [8, 9]。nRF7002 DK 使用 nRF5340 多协议系统级芯片 (SoC) 作为 nRF7002 的主机处理器。nRF7002 Wi-Fi 配套 IC 设计为高能效，支持 2.4 GHz 和 5 GHz 双频 Wi-Fi、Wi-Fi 6 站点 (STA)、符合 802.11a/b/g/n/ac/ax 标准以及 OFDMA（正交频分多址接入）（包括下行链路和上行链路）、Wi-Fi BLE 共存接口、波束成形和目标唤醒时间。它还支持 WPA3。

![图 12-2：nRF7002 DK 开发板的照片。它包括电源按钮、复位按钮、端口、电池、天线、电源、NFC、USB、LED 和多个引脚。](img/600499_1_En_12_Fig2_HTML.jpg)

**图 12-2**：nRF7002 DK 开发板俯视图

## nRF7002 DK 开发板概览

由于该开发板将 nRF7002 配套集成电路 (IC) 的 Wi-Fi 6 能力与 nRF5340 系统级芯片 (SoC) 相结合，它也可用于构建 BLE 以及 Wi-Fi 应用。

nRF7002 Wi-Fi 配套 IC 提供以下功能：

*   双频 2.4 GHz 和 5 GHz Wi-Fi 6
*   兼容 IEEE 802.11ax（称为 Wi-Fi 6）及更早的标准 IEEE 802.11a/b/g/n/ac
*   20 MHz 宽信道、1x1 (SISO) 操作，以及高达 86 MHz 的 802.11 PHY 速率
*   开源 Wi-Fi 驱动程序 `–` 兼容 L2 网络技术层
*   SPI 或 QSPI 主机接口、3 线或 4 线共存接口
*   安全的 64 字一次性可编程 (OTP) 存储器，具有基于逻辑和电压水平的保护机制

nRF5340 SoC 提供的能力包括：

*   低功耗蓝牙
*   近场通信 (NFC)
*   其他无线协议
*   板载 2.4 GHz 和 2.4/5 GHz 天线
*   NFC 天线
*   2 个用户可编程 LED 和 2 个按钮
*   板载 Segger J-link 编程器/调试器
*   通过虚拟串口的 UART 接口
*   用于测量功耗的引脚
*   来自通用串行总线 (USB) 或外部锂聚合物 (Li-Poly) 电池的 1.8 V 电源
*   来自 USB 或外部 Li-Poly 电池的 3.6 V 电源，供给 nRF7002 配套 IC 的 VBAT 引脚

nRF5340 SoC 是一款双核 ARM Cortex M33 处理器，并支持 ARM TrustZone 安全技术。

## 使用 nRF7002 DK 进行 Wi-Fi 扫描示例演练

此示例位于 nRF Connect SDK 仓库的 `nrf\samples\wifi\scan` 路径下。它是一个示例应用程序，展示了如何实现一个能够发现本地 Wi-Fi 接入点的 nRF7002 DK 板卡应用程序。

该示例代码展示了如何在 2.4 GHz 和 5 GHz 频段上运行 Wi-Fi 扫描操作。扫描可以基于多种配置文件进行，具体如下：

*   默认扫描
*   主动扫描
*   被动扫描
*   2.4 GHz 主动扫描
*   2.4 GHz 被动扫描
*   5 GHz 主动扫描
*   5 GHz 被动扫描
*   仅扫描 2.4 GHz 频段中的非重叠信道
*   仅扫描 5 GHz 频段中的非 DFS（动态频率选择）信道
*   仅扫描 2.4 GHz 频段中的非重叠信道和 5 GHz 频段中的非 DFS 信道

理解此示例中的代码需要对 Zephyr 网络管理 API、如何调用它们以及如何注册特定于应用程序的回调函数有基本的了解。

## Zephyr 网络管理 – 概述

Zephyr 网络管理 API [5] 的目的是使应用程序和网络层代码能够调用特定的已定义例程，以及在网络协议栈的任何层级接收感兴趣的网络事件通知。例如，这些 API 可用于在基于 Wi-Fi 或蓝牙的网络接口上调用扫描，或在网络接口的 IP 地址发生变化时请求通知。

```
if (condVar > someVal) {console.log("xxx")}
```

# Zephyr 网络管理概述

由于 Zephyr 应用程序是单体式的，并且包含操作系统本身，因此只有那些必需的例程才会被编译到应用程序中。特定于应用程序的网络管理代码是通过使用 `NET_MGMT_REGISTER_REQUEST_HANDLER` 宏定义和注册处理程序来提供的。然后，通过一个单一的 `net_mgmt()` API 来调用过程请求，该 API 会调用已为相应请求注册的处理程序。用于收集有关接收和发送数据包信息的函数原型和宏定义在位于 `zephyr/subsys/net/ip` 文件夹中的 `net_private.h` 头文件中。

## 请求一个已定义的网络管理过程

网络管理请求的形式为 `net_mgmt(mgmt_request, ...)`。

`mgmt_request` 参数是一个位掩码，用于指示目标协议栈层级、是否隐含一个 `net_if` 对象以及正在请求哪个特定的管理过程。可用的过程请求取决于协议栈的实现方式。

## 监听网络事件

接收网络事件通知的步骤如下：注册一个回调函数，并指定一个过滤器来选择感兴趣的事件，当这些事件发生时将调用该回调函数。

可以通过调用 `net_mgmt_add_event_callback()` 函数来注册回调，并通过调用 `net_mgmt_del_event_callback()` 函数来注销回调。`net_mgmt_init_event_callback()` 函数可用于正确初始化相应的 `struct net_mgmt_event_callback` 数据结构。

当发生与回调关联的事件集中某个事件匹配的事件时，将使用实际的事件代码调用回调函数。由于集合过滤可能会将误报事件传递给回调函数，因此回调函数有责任检查（作为参数传递的）事件代码是否确实对应于它将处理的特定网络事件之一。

为了从多个层级接收事件，需要注册多个监听器，每个被监听的层级对应一个监听器。在这种情况下，一个回调处理函数可以在不同层级的事件之间共享。

## 定义网络管理过程

可以通过定义一个处理程序并使用关联的 `mgmt_request` 代码注册它，来为自定义协议栈实现提供特定的管理过程。

管理请求代码根据目标层级在相关位置定义，或者如果目标是 L2 层，则也可能根据技术来定义。例如，IP 层管理请求代码可以在 `include/zephyr/net/net_event.h` 头文件中找到。以 L2 技术以太网为例，这些代码可以在 `include/zephyr/net/ethernet.h` 中找到。

## 发出网络事件信号

可以通过调用 `net_mgmt_event_notify()` 函数并提供相应的事件代码作为参数，来发出特定网络事件发生的信号。

## 从 nRF Connect SDK 仓库构建 Wi-Fi 扫描示例

传递给 West 的 nRF7002 DK 构建目标是 “nrf7002dk_nrf5340_cpuapp”。可以使用各种命令行选项来指定要构建的扫描应用程序类型。

*   构建以仅获取设备扫描结果
    *   `west build -b nrf7002dk_nrf5340_cpuapp`
*   构建以仅获取原始扫描结果
    *   `west build -b nrf7002dk_nrf5340_cpuapp -- -DCONFIG_WIFI_MGMT_RAW_SCAN_RESULTS=y -DCONFIG_WIFI_MGMT_RAW_SCAN_RESULTS_ONLY=y`
*   构建以同时获取原始和设备扫描结果
    *   `west build -b nrf7002dk_nrf5340_cpuapp -- -DCONFIG_WIFI_MGMT_RAW_SCAN_RESULTS=y`

## nRF Connect SDK 仓库中扫描示例代码的结构化概述

通过研究单一函数 `main.c` 中的扫描应用代码，可以探索 Wi-Fi 协议标准的各个方面、主动和被动 Wi-Fi 扫描的工作原理，以及 Zephyr 网络管理 API。

正如预期的那样，该文件开头有各种 `#include` 和 `#define` 指令，并调用了 `LOG_MODULE_REGISTER`，以便输出扫描结果。其中包含的许多头文件都来自 `zephyr/net` 文件夹，这也在意料之中。此外，还有一个条件包含指令，用于根据传递给构建过程的各种宏定义来指定 `WIFI_SHELL_MGMT_EVENTS`。

```c
#include <logging/log.h>
LOG_MODULE_REGISTER(scan, CONFIG_LOG_DEFAULT_LEVEL);

#include <zephyr/kernel.h>
#if defined(CLOCK_FEATURE_HFCLK_DIVIDE_PRESENT) || NRF_CLOCK_HAS_HFCLK192M
#include <nrfx_clock.h>
#endif
#include <zephyr/net/net_if.h>
#include <zephyr/net/wifi_mgmt.h>
#include <zephyr/net/net_event.h>
#include <zephyr/net/l2/wifi/wifi_mgmt.h>
#include <zephyr/drivers/gpio.h>
#include "net_private.h"

#define WIFI_SHELL_MODULE "wifi"
#ifdef CONFIG_WIFI_MGMT_RAW_SCAN_RESULTS_ONLY
#define WIFI_SHELL_MGMT_EVENTS (NET_EVENT_WIFI_RAW_SCAN_RESULT |     \
                                 NET_EVENT_WIFI_SCAN_DONE)
#else
#define WIFI_SHELL_MGMT_EVENTS (NET_EVENT_WIFI_SCAN_RESULT |        \
                                 NET_EVENT_WIFI_SCAN_DONE |            \
                                 NET_EVENT_WIFI_RAW_SCAN_RESULT)
#endif

#define SCAN_TIMEOUT_MS 10000
```

全局变量 `test` 是一个类型为 `const struct wifi_scan_params` 的元素数组，根据请求的扫描类型进行相应的初始化，如下面的代码片段所示：

```c
const struct wifi_scan_params tests[] = {
#ifdef CONFIG_WIFI_SCAN_PROFILE_DEFAULT
	{
	},
#endif
#ifdef CONFIG_WIFI_SCAN_PROFILE_ACTIVE
	{
		.scan_type = WIFI_SCAN_TYPE_ACTIVE,
		.dwell_time_active = CONFIG_WIFI_MGMT_SCAN_DWELL_TIME_ACTIVE
	},
#endif
```

回调结构体的详细信息保存在全局变量 `wifi_shell_mgmt_cb` 中，定义如下：

```c
static struct net_mgmt_event_callback wifi_shell_mgmt_cb;
```

该结构体定义在 `zephyr/include/zephyr/net/net_mgmt.h` 中，由网络管理代码内部使用。其组成部分（其中一些是联合体）如下：

```c
struct net_mgmt_event_callback {
	sys_snode_t node;
	union {
		net_mgmt_event_handler_t handler;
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

`sys_snode_t node` 的目的是允许将回调插入到一个链表中。

*   `net_mgmt_event_handler_t handler` 是实际用于通知所有者的回调函数。
*   `struct k_sem * sync_call` 是一个信号量，内部用于同步的 `net_mgmt_event_wait()` 函数。
*   `uint32_t event_mask` 是一个网络事件掩码，当这些事件发生时，应调用上述处理程序。
*   `uint32_t raised_event` 是一个内部占位符，用于在同步事件等待成功解锁某个事件时使用。

扫描结果由特定于应用的函数 `handle_wifi_scan_result` 处理，该函数处理并格式化扫描数据以供输出。此函数的代码展示了用于处理扫描结果数据的各种技术。

## 扫描结果处理函数

`handle_wifi_scan_result`函数处理原始的Wi-Fi扫描结果并格式化输出。它将每个扫描到的网络信息（如SSID、信道、RSSI、安全类型和BSSID）打印到控制台。

```c
static void handle_wifi_scan_result(struct net_mgmt_event_callback *cb)
{
	const struct wifi_scan_result *entry =
		(const struct wifi_scan_result *) cb->info;
	uint8_t mac_string_buf[sizeof("xx:xx:xx:xx:xx:xx")];

	scan_result++;
	if (scan_result == 1U) {
		printk("%-4s | %-32s %-5s | %-4s | %-4s | %-5s | %s\n",
			"Num", "SSID", "(len)", "Chan", "RSSI", "Security", "BSSID");
	}

	printk("%-4d | %-32s %-5u | %-4u | %-4d | %-5s | %s\n",
		scan_result, entry->ssid, entry->ssid_length,
		entry->channel, entry->rssi,
		(entry->security == WIFI_SECURITY_TYPE_PSK ?
		"WPA/WPA2" :  "Open    "), ((entry->mac_length) ?
		net_sprint_ll_addr_buf(entry->mac, WIFI_MAC_ADDR_LEN,
		mac_string_buf, sizeof(mac_string_buf)) : ""));
}
```

## 辅助工具函数

应用代码包含几个用于处理原始扫描结果的辅助工具函数，例如处理频率信息的函数`wifi_freq_to_channel`、`wifi_frequency_to_band`，以及下面展示的`handle_raw_scan_result`，以演示所使用的技术。

```c
static int wifi_freq_to_channel(int frequency) {
	int channel = 0;
	if (frequency == 2484) { /* channel 14 */
		channel = 14;
	} else if ((frequency = 2412)) {
		channel = ((frequency - 2412) / 5) + 1;
	} else if ((frequency = 5180)) {
		channel = ((frequency - 5000) / 5);
	} else {
		channel = frequency;
	}

	return channel;
}

static enum wifi_frequency_bands wifi_frequency_to_band(int frequency) {
	enum wifi_frequency_bands band = WIFI_FREQ_BAND_2_4_GHZ;

	if ((frequency  >= 2401) && (frequency = 5170) && (frequency < 5825)) {
		band = WIFI_FREQ_BAND_5_GHZ;
	} else if (frequency >= 5825) {
		band = WIFI_FREQ_BAND_6_GHZ;
	}

	return band;
}

static void handle_raw_scan_result(struct net_mgmt_event_callback *cb) {
	const struct wifi_raw_scan_result *raw =
		(const struct wifi_raw_scan_result *)cb->info;
	const uint8_t *info;
	int channel;
	int band;
	int rssi;
	int i = 0;
	int raw_scan_size = raw->frame_length;
	uint8_t mac_string_buf[sizeof("xx:xx:xx:xx:xx:xx")];

	scan_result++;
	if (scan_result == 1U) {
		printk("%-4s | %-13s | %-4s |  %-15s | %-15s | %-32s\n", "Num", "Channel (Band)", "RSSI", "BSSID",
			"Frame length", "Frame Body");
	}
	rssi = raw->rssi;
	channel = wifi_freq_to_channel(raw->frequency);
	band = wifi_frequency_to_band(raw->frequency);

	printk("%-4d | %-4u (%-6s) | %-4d | %s |      %-4d        ",
		scan_result, channel,
		wifi_band_txt(band),
		rssi,
		net_sprint_ll_addr_buf(raw->data + 10, WIFI_MAC_ADDR_LEN,
		mac_string_buf,  sizeof(mac_string_buf)), raw_scan_size);

	if (raw->frame_length >
		CONFIG_WIFI_MGMT_RAW_SCAN_RESULT_LENGTH) {
		raw_scan_size =
		CONFIG_WIFI_MGMT_RAW_SCAN_RESULT_LENGTH;
	}
	if (raw_scan_size) {
		for (i = 0; i < raw_scan_size; i++) {
			printk("%02x ", *(raw->data + i));
		}
	}

	printk("\n");
}
```

## 扫描完成处理函数

工具函数`handle_wifi_scan_done`打印扫描完成信息，并释放与扫描操作关联的信号量。

```c
static void handle_wifi_scan_done(struct net_mgmt_event_callback *cb) {
	const struct wifi_status *status =
		(const struct wifi_status *)cb->info;

	if (status->status) {
		LOG_ERR("Scan request failed (%d)", status->status);
	} else {
		printk("Scan request done\n");
	}

	scan_result = 0U;
	k_sem_give(&scan_sem);
}
```

## Wi-Fi 管理事件处理程序

Wi-Fi 管理事件处理程序负责根据所涉及的管理事件调用相应的结果处理程序。它使用一个简单的`switch`语句，如下所示：

```c
static void wifi_mgmt_event_handler(struct net_mgmt_event_callback *cb, uint32_t mgmt_event, struct net_if *iface) {
	switch (mgmt_event) {
	case NET_EVENT_WIFI_SCAN_RESULT:
		handle_wifi_scan_result(cb);
		break;
#ifdef CONFIG_WIFI_MGMT_RAW_SCAN_RESULTS
	case NET_EVENT_WIFI_RAW_SCAN_RESULT:
		handle_raw_scan_result(cb);
		break;
#endif
	case NET_EVENT_WIFI_SCAN_DONE:
		handle_wifi_scan_done(cb);
		break;
	default:
		break;
	}
}
```

## 扫描驱动函数

函数`wifi_scan`驱动实际的扫描过程，并在与`main()`函数关联的线程中无限循环运行。

```
static int wifi_scan(void) {
    struct net_if *iface = net_if_get_default();
    int band_str_len;
    struct wifi_scan_params params = tests[0];

    band_str_len = sizeof(CONFIG_WIFI_SCAN_BANDS_LIST);
    if (band_str_len - 1) {
        char *buf = malloc(band_str_len);
        if (!buf) {
            LOG_ERR("Malloc Failed");
            return -EINVAL;
        }
        strcpy(buf, CONFIG_WIFI_SCAN_BANDS_LIST);
        if (wifi_utils_parse_scan_bands(buf, &params.bands)) {
            LOG_ERR("Incorrect value(s) in CONFIG_WIFI_SCAN_BANDS_LIST: %s", CONFIG_WIFI_SCAN_BANDS_LIST);
            free(buf);
            return -ENOEXEC;
        }
        free(buf);
    }

    if (sizeof(CONFIG_WIFI_SCAN_CHAN_LIST) - 1) {
        if (wifi_utils_parse_scan_chan(CONFIG_WIFI_SCAN_CHAN_LIST, params.chan)) {
            LOG_ERR("Incorrect value(s) in CONFIG_WIFI_SCAN_CHAN_LIST: %s", CONFIG_WIFI_SCAN_CHAN_LIST);
            return -ENOEXEC;
        }
    }

    if (net_mgmt(NET_REQUEST_WIFI_SCAN, iface, &params, sizeof(struct wifi_scan_params))) {
        LOG_ERR("Scan request failed");
        return -ENOEXEC;
    }

    printk("Scan requested\n");
    k_sem_take(&scan_sem, K_MSEC(SCAN_TIMEOUT_MS));
    return 0;
}
```

正如前面的代码所示，它在最终调用之前进行了大量的初始化和设置工作。

```
net_mgmt(NET_REQUEST_WIFI_SCAN, iface, &params, sizeof(struct wifi_scan_params))
```

另一个有用的辅助应用程序会测试 Wi-Fi 接口的 MAC 地址是否已设置，如果未设置，则会分配一个默认的 MAC 地址。

```
static bool is_mac_addr_set(struct net_if *iface) {
    struct net_linkaddr *linkaddr = net_if_get_link_addr(iface);
    struct net_eth_addr wifi_addr;

    if (!linkaddr || linkaddr->len != WIFI_MAC_ADDR_LEN) {
        return false;
    }

    memcpy(wifi_addr.addr, linkaddr->addr, WIFI_MAC_ADDR_LEN);
    return net_eth_is_addr_valid(&wifi_addr);
}
```

`main` 函数是一个典型的嵌入式应用程序函数，它执行大量的初始化工作，然后进入一个无限循环，在本例中是一个执行扫描的循环。

```
int main(void) {
    scan_result = 0U;

    net_mgmt_init_event_callback(&wifi_shell_mgmt_cb, wifi_mgmt_event_handler, WIFI_SHELL_MGMT_EVENTS);
    net_mgmt_add_event_callback(&wifi_shell_mgmt_cb);

#if defined(CLOCK_FEATURE_HFCLK_DIVIDE_PRESENT) || NRF_CLOCK_HAS_HFCLK192M
    nrfx_clock_divider_set(NRF_CLOCK_DOMAIN_HFCLK, NRF_CLOCK_HFCLK_DIV_1);
#endif

    k_sleep(K_SECONDS(1));
    printk("Starting %s with CPU frequency: %d MHz\n", CONFIG_BOARD, SystemCoreClock / MHZ(1));

    if (!is_mac_addr_set(net_if_get_default())) {
        struct net_if *iface = net_if_get_default();
        int ret;
        struct ethernet_req_params params;

        /* 设置一个带有 Nordic OUI 的本地 MAC 地址 */
        if (net_if_is_up(iface)) {
            ret = net_if_down(iface);
            if (ret) {
                LOG_ERR("无法关闭接口 (%d)", ret);
                return ret;
            }
        }

        ret = net_bytes_from_str(params.mac_address.addr, sizeof(CONFIG_WIFI_MAC_ADDRESS), CONFIG_WIFI_MAC_ADDRESS);
        if (ret) {
            LOG_ERR("解析 MAC 地址失败: %s (%d)", CONFIG_WIFI_MAC_ADDRESS, ret);
            return ret;
        }

        net_mgmt(NET_REQUEST_ETHERNET_SET_MAC_ADDRESS, iface, &params, sizeof(params));

        ret = net_if_up(iface);
        if (ret) {
            LOG_ERR("无法启动接口 (%d)", ret);
            return ret;
        }

        LOG_INF("OTP 未编程，使用本地 MAC: %s",
                net_sprint_ll_addr(net_if_get_link_addr(iface)->addr, net_if_get_link_addr(iface)->len));
    }

    while (1) {
        wifi_scan();
        k_sleep(K_SECONDS(CONFIG_WIFI_SCAN_INTERVAL_S));
    }

    return 0;
}
```

当选择基本扫描选项时，输出应类似于以下内容：

## nRF7002DK Wi-Fi扫描示例

```
*** Booting Zephyr OS build v3.3.99-ncs1-1 ***
[00:00:00.403,625]  wifi_nrf: Firmware (v1.2.8.1) booted successfully
Starting nrf7002dk_nrf5340_cpuapp with CPU frequency: 128 MHz
Scan requested
Num  | SSID                             (len) | Chan | RSSI | Security | BSSID
1    | BTWi-fi                          7     | 6    | -64  | Open     | EA:AD:A                                 6:E0:83:23
2    | BTBHub6-35MR                     12    | 6    | -66  | WPA/WPA2 | E8:AD:A                                 6:E0:81:22
3    | BTWifi-X                         8     | 36   | -67  | Open     | EA:AD:A                                 6:E0:82:21
4    | SKYJ6AQ5                         8     | 11   | -72  | WPA/WPA2 | 9C:31:C                                 3:7E:A0:1A
5    | HPE710n.83B7E9                   14    | 6    | -72  | Open     | 02:27:5                                 7:0F:E3:0D
6    | CommunityFibre10Gb_4B8AD         24    | 6    | -73  | WPA/WPA2 | E8:9F:8                                 0:94:B8:AE
7    | DIRECT-95-HP ENVY 7640 series    29    | 6    | -73  | WPA/WPA2 | D0:BF:9                                 C:69:AC:96
8    |                                  0     | 6    | -74  | WPA/WPA2 | EE:9F:8                                 0:94:B8:AE
9    | SKYPVCF8                         8     | 11   | -75  | WPA/WPA2 | 50:70:4                                 3:D0:96:AA
10   | VM2185960                        9     | 1    | -77  | WPA/WPA2 | 94:98:8                                 F:F0:33:4D
11   | Granie’s house                   16    | 9    | -80  | Open     | 10:27:F5:                               25:96:66
12   | TP-Link_Guest_5DC0               18    | 2    | -81  | Open     | BA:AF:9                                 7:88:5D:B2
13   | FFFFFF                           6     | 11   | -82  | WPA/WPA2 | 90:70:6                                 5:0E:8C:19
14   | CommunityFibre10Gb_73C2E         24    | 120  | -83  | WPA/WPA2 | 80:69:1                                 A:77:3C:31
15   |                                  0     | 6    | -84  | WPA/WPA2 | 86:69:1                                 A:77:3C:2F
16   | VM3343038                        9     | 1    | -85  | WPA/WPA2 | AC:F8:C                                 C:50:07:6E
17   | Virgin Media                     12    | 1    | -85  | Open     | BE:F8:C                                 C:50:07:6E
Scan request done
```

`prj.conf` 文件显示了此类应用程序应使用的配置详情。

```
CONFIG_WIFI=y
CONFIG_WIFI_NRF700X=y
CONFIG_NET_L2_WIFI_MGMT=y
CONFIG_HEAP_MEM_POOL_SIZE=25000

# 系统设置
CONFIG_NEWLIB_LIBC=y

# 网络
CONFIG_NETWORKING=y
CONFIG_NET_L2_ETHERNET=y
CONFIG_NET_NATIVE=n
CONFIG_NET_OFFLOAD=y
CONFIG_INIT_STACKS=y

# 内存
CONFIG_MAIN_STACK_SIZE=4096

# 调试
CONFIG_STACK_SENTINEL=y
CONFIG_DEBUG_COREDUMP=y
CONFIG_DEBUG_COREDUMP_BACKEND_LOGGING=y
CONFIG_DEBUG_COREDUMP_MEMORY_DUMP_MIN=y

# 日志
CONFIG_LOG=y
CONFIG_PRINTK=y

# 如果启用以下配置，printk 日志将被缓冲。

# 如需无缓冲消息，请禁用此项。
CONFIG_LOG_PRINTK=n

# 在拥挤环境中应使用更高的超时时间。
CONFIG_NET_MGMT_EVENT_QUEUE_TIMEOUT=5000

# 原始扫描选项
CONFIG_WIFI_MGMT_RAW_SCAN_RESULTS=n
CONFIG_WIFI_MGMT_RAW_SCAN_RESULTS_ONLY=n
CONFIG_WIFI_MGMT_SCAN_DWELL_TIME_ACTIVE=50
CONFIG_WIFI_MGMT_SCAN_DWELL_TIME_PASSIVE=130
```

`CMakeLists.txt` 文件非常简单：

```
cmake_minimum_required(VERSION 3.20.0)
find_package(Zephyr REQUIRED HINTS $ENV{ZEPHYR_BASE})
project(nrf_wifi_scan)
target_include_directories(app PUBLIC ${ZEPHYR_BASE}/subsys/net/ip)
target_sources(app PRIVATE
src/main.c
)
```

它提供了前述指南中讨论的包含文件`net_private.h`的路径。

### 探索 nRF Connect SDK Wi-Fi Shell 示例

此示例实现了一个 UART CLI shell，其中包含可用于测试 `nRF7002` 芯片的 Wi-Fi 命令。它不仅提供基本的 TCP/IP 命令，还提供 Wi-Fi 子命令，例如扫描、连接、断开连接、状态和统计信息，以及用于配置省电模式和选项的子命令，以及一个用于将网络（包含 `<SSID>`、`<Passphrase>` 和其他参数）添加到凭据存储的添加子命令。有关完整详情，应查阅位于 `nrf/samples/wifi/shell/README.rst` 的示例文档。

构建应用程序并与终端（例如 Windows 上的 PuTTY 或 Linux 上的 minterm）建立连接后，可以运行各种 shell 命令，例如，连接到接入点路由器，通过接入点路由器检查 `nRF7002 DK` Wi-Fi 接口的 DHCP IP 地址和 DNS 配置，然后通过例如 ping 本地网络上的另一个设备以及 ping DNS 服务器来测试连接性。

# nRF7002 DK 网络功能示例

## 设备启动与Wi-Fi连接日志

```
uart:~$
[00:00:00.357,086]  wifi_nrf: 固件 (v1.2.8.1) 启动成功
[00:00:00.516,204]  fs_nvs: 6 个扇区，每个扇区 4096 字节
[00:00:00.516,235]  fs_nvs: 分配 wra: 0, fe8
[00:00:00.516,235]  fs_nvs: 数据 wra: 0, 0
*** 正在启动 Zephyr OS 构建版本 v3.3.99-ncs1-1 ***
正在以 CPU 频率 128 MHz 启动 nrf7002dk_nrf7001_nrf5340_cpuapp
[00:00:00.516,662]  wpa_supp: wpa_supplicant 初始化成功
uart:~$
uart:~$ wifi connect BTBHub6-35MR passphrase
已请求连接
[00:05:39.711,303]  wpa_supp: wlan0: CTRL-EVENT-DSCP-POLICY clear_all
[00:05:41.388,397]  wpa_supp: wlan0: SME: 正在尝试与 e8:ad:a6:e0:81:22 进行身份验证 (SSID='BTBHub6-35MR' freq=2462 MHz)
[00:05:41.391,326]  wifi_nrf: wifi_nrf_wpa_supp_authenticate:身份验证请求已成功发送
[00:05:41.652,191]  wpa_supp: wlan0: 正在尝试与 e8:ad:a6:e0:81:22 关联 (SSID='BTBHub6-35MR' freq=2462 MHz)
[00:05:41.657,806]  wifi_nrf: wifi_nrf_wpa_supp_associate: 关联请求已成功发送
[00:05:41.673,492]  wpa_supp: wlan0: 已与 e8:ad:a6:e0:81:22 关联
[00:05:41.673,553]  wpa_supp: wlan0: CTRL-EVENT-SUBNET-STATUS-UPDATE status=0
已连接
[00:05:42.694,183]  wpa_supp: wlan0: WPA: 与 e8:ad:a6:e0:81:22 的密钥协商完成 [PTK=CCMP GTK=CCMP]
[00:05:42.694,305]  wpa_supp: wlan0: CTRL-EVENT-CONNECTED - 与 e8:ad:a6:e0:81:22 的连接已完成 [id=0 id_str=]
[00:05:49.830,993]  net_dhcpv4: 已接收: 192.168.1.87
uart:~$ wifi status
状态: 成功
==================
状态: 已完成
接口模式: 站点
链路模式: Wi-Fi 4 (802.11n/HT)
SSID: BTBHub6-35MR
BSSID: E8:AD:A6:E0:81:22
频段: 2.4GHz
信道: 11
安全: WPA2-PSK
MFP: 可选
RSSI: -73
信标间隔: 100
DTIM: 3
TWT: 不支持
uart:~$ net ipv4
IPv4 支持                              : 已启用
IPv4 分片支持                : 已禁用
系统中 IPv4 网络接口的最大数量          : 1
每个网络接口的单播 IPv4 地址最大数量   : 1
每个网络接口的多播 IPv4 地址最大数量 : 1
接口 1 (0x200016a8) (以太网) 的 IPv4 地址
====================================================
类型            状态           生存时间 (秒)  地址
DHCP    首选       192.168.1.87/255.255.255.0
uart:~$
uart:~$ net dns google.com
已发送对 'google.com' 的查询。
dns: 142.250.187.238
dns: 已收到所有结果
uart:~$ net ping 142.250.187.238
PING 142.250.187.238
来自 142.250.187.238 到 192.168.1.87 的 28 字节: icmp_seq=1 ttl=117 时间=24 毫秒
来自 142.250.187.238 到 192.168.1.87 的 28 字节: icmp_seq=2 ttl=117 时间=16 毫秒
来自 142.250.187.238 到 192.168.1.87 的 28 字节: icmp_seq=3 ttl=117 时间=20 毫秒
uart:~$
要 ping Wi-Fi 网络上的 PC，请关闭专用防火墙（用于测试目的），然后尝试 ping：
uart:~$ net ping 192.168.1.86
PING 192.168.1.86
来自 192.168.1.86 到 192.168.1.87 的 28 字节: icmp_seq=1 ttl=128 时间=14 毫秒
来自 192.168.1.86 到 192.168.1.87 的 28 字节: icmp_seq=2 ttl=128 时间=13 毫秒
来自 192.168.1.86 到 192.168.1.87 的 28 字节: icmp_seq=3 ttl=128 时间=14 毫秒
uart:~$
如果专用防火墙处于开启状态，ping 将失败。
uart:~$ net ping 192.168.1.86
PING 192.168.1.86
Ping 超时
uart:~$
```

## 主代码与配置

与 `nRF7002 DK` 板相关的主代码非常简单。

```c
#ifdef CONFIG_NET_CONFIG_SETTINGS
/* 按照此处编写的代码，
DHCPv4 始终在 Wi-Fi 接口上启动，
与顺序无关。
*/
const struct device *dev = device_get_binding("wlan0");
struct net_if *wifi_iface = net_if_lookup_by_dev(dev);
/* 由于两者都是以太网，需要设置特定接口*/
net_if_set_default(wifi_iface);
net_config_init_app(dev, "正在初始化网络");
#endif
```

`prj.conf` 文件包含大量网络配置、内存、协议栈和 shell 配置条目，如下所示：

# nRF Connect SDK Wi-Fi sta 示例的结构化探索

以下是构建 nRF7002 DK Wi-Fi 站点应用程序所需的核心配置示例。这些配置项在 `prj.conf` 文件中设置。

```
CONFIG_WIFI=y
CONFIG_WIFI_NRF700X=y

# WPA 请求方
CONFIG_WPA_SUPP=y
CONFIG_NET_L2_WIFI_SHELL=y

# 系统设置
CONFIG_NEWLIB_LIBC=y
CONFIG_NEWLIB_LIBC_NANO=n

# 网络
CONFIG_NETWORKING=y
CONFIG_NET_SOCKETS=y
CONFIG_NET_LOG=y
CONFIG_NET_IPV6=y
CONFIG_NET_IPV4=y
CONFIG_NET_UDP=y
CONFIG_NET_TCP=y
CONFIG_NET_DHCPV4=y
CONFIG_DNS_RESOLVER=y
CONFIG_NET_STATISTICS=y
CONFIG_NET_STATISTICS_WIFI=y
CONFIG_NET_STATISTICS_USER_API=y
CONFIG_NET_PKT_RX_COUNT=8
CONFIG_NET_PKT_TX_COUNT=8

# 以下部分是 SRAM 的主要贡献者，目前
# 已针对性能进行调整，但未来将重新审视。
CONFIG_NET_BUF_RX_COUNT=16
CONFIG_NET_BUF_TX_COUNT=16
CONFIG_NET_BUF_DATA_SIZE=128
CONFIG_NRF700X_RX_NUM_BUFS=16
CONFIG_NRF700X_MAX_TX_AGGREGATION=4

# nRF700x 是主要消耗者：(16 + 8) * 1600 = ~40KB + ~40KB 控制路径（实验性）
CONFIG_HEAP_MEM_POOL_SIZE=80000
CONFIG_NET_TC_TX_COUNT=1
CONFIG_NET_IF_UNICAST_IPV6_ADDR_COUNT=4
CONFIG_NET_IF_MCAST_IPV6_ADDR_COUNT=5
CONFIG_NET_MAX_CONTEXTS=5
CONFIG_NET_CONTEXT_SYNC_RECV=y
CONFIG_INIT_STACKS=y
CONFIG_NET_L2_ETHERNET=y
CONFIG_NET_SHELL=y

# 内存
CONFIG_MAIN_STACK_SIZE=4096
CONFIG_SHELL_STACK_SIZE=4096
CONFIG_SYSTEM_WORKQUEUE_STACK_SIZE=2048
CONFIG_NET_TX_STACK_SIZE=4096
CONFIG_NET_RX_STACK_SIZE=4096

# 调试
CONFIG_STACK_SENTINEL=y
CONFIG_DEBUG_COREDUMP=y
CONFIG_DEBUG_COREDUMP_BACKEND_LOGGING=y
CONFIG_DEBUG_COREDUMP_MEMORY_DUMP_MIN=y
CONFIG_SHELL_CMDS_RESIZE=n
#CONFIG_DEBUG=y
CONFIG_WPA_SUPP_LOG_LEVEL_INF=y

# 内核选项
CONFIG_ENTROPY_GENERATOR=y

# 日志
CONFIG_LOG=y
CONFIG_PRINTK=y
CONFIG_SHELL=y
CONFIG_SHELL_GETOPT=y
CONFIG_DEVICE_SHELL=y
CONFIG_POSIX_CLOCK=y
CONFIG_DATE_SHELL=y
CONFIG_NET_CONFIG_AUTO_INIT=n
CONFIG_WIFI_MGMT_EXT=y
CONFIG_WIFI_CREDENTIALS=y
CONFIG_WIFI_CREDENTIALS_BACKEND_SETTINGS=y
CONFIG_FLASH=y
CONFIG_FLASH_PAGE_LAYOUT=y
CONFIG_FLASH_MAP=y
CONFIG_NVS=y
CONFIG_SETTINGS=y
CONFIG_SETTINGS_NVS=y

# 扫描结果的打印会对 net_mgmt 中新锁定设计中的队列造成压力。
# 因此，在拥挤环境中使用更高的超时时间。
CONFIG_NET_MGMT_EVENT_QUEUE_TIMEOUT=5000
```

所有这些配置的复杂性在于，正在构建的应用程序是一个单体应用程序，这与类似的 Linux 应用程序不同，在 Linux 中，大部分功能都内置于内核中，并可通过合适的实用程序和系统调用来访问。

## 使用 nRF7002 DK 进行基本 TCP/IP 应用编程

Wi-Fi 接入点兼具集线器和桥接器的行为特性。与集线器类似，同一时间只能成功传输一个帧，且会发生冲突。接入点必须在转发前接收完整的帧，并根据目标 MAC 地址进行转发或过滤，这体现了桥接器的行为。与接入点（AP）关联的无线客户端构成一个局域网（LAN），可以为这些客户端配置静态（手动配置）IP 地址。另一种方法是使用 DHCP 协议动态配置客户端 IP 地址。实现此目的的一种方式是在本地 Wi-Fi LAN 上设置 DHCP 服务器。或者，如果接入点与路由器结合（即作为 Wi-Fi 路由器的一部分），则可以利用路由器本身的 DHCP 服务器。通过使用可作为网状中继器的 AP [6]（例如使用 Cisco Meraki MR 接入点），可以创建更复杂的 Wi-Fi 设置。由于此类中继器也支持通过其有线接口连接有线客户端，因此它们还可用于将远程 LAN 段桥接到主网络。采用这种方法，可以在办公室或仓库等建筑内部署大型 Wi-Fi 传感器网络。

一旦基于 nRF7002 的设备被分配了 IP 地址，就可以构建常规的 TCP/IP 应用程序以及客户端和服务器应用程序，并在该设备上运行它们。下一节将探讨实现一些相对简单的 TCP 和 UDP 客户端及服务器的应用程序。这些示例基于 nRF Connect SDK 的 sta（站点）示例以及来自“abluethinginthecloud”的 BSD 套接字编程案例研究（[`https://github.com/abluethinginthecloud/nrf7002-bsd-sockets-example`](https://github.com/abluethinginthecloud/nrf7002-bsd-sockets-example)）。

## nRF Connect SDK Wi-Fi sta 示例的结构化探索

Station 示例位于 nRF Connect SDK 仓库的 `v2.5.0/nrf/samples/wifi/sta` 路径下。它展示了如何实现应用程序代码，以将 nRF7002 DK 板上的 Wi-Fi 站点连接到指定的接入点，并使用动态主机配置协议（DHCP）来配置 IP 寻址和 TCP/IP。

该示例实现了 LED 支持，用于指示连接和断开事件。

LED 1：
*   当示例连接到接入点时开始闪烁
*   当示例与接入点断开连接时停止闪烁

必须在 `prj.conf` 文件中提供给定 AP 的 Wi-Fi 凭据，即：
*   网络名称（SSID）
*   要使用的密钥管理协议
*   密码

在该示例中，Zephyr 的电源管理策略默认启用，这会在 nRF5340 处理器空闲时将其设置为低功耗模式。

该示例使用 DHCP 为 Wi-Fi 接口获取 IP 地址。但是，可以配置静态 IP 地址来处理没有 DHCP 服务器的网络，或者处理 DHCP 服务器不可用的情况。成功的 DHCP 握手将覆盖默认的静态 IP 地址配置。

默认的静态 IP 地址配置在 `prj.conf` 文件中提供，例如：

```
CONFIG_NET_CONFIG_MY_IPV4_ADDR="192.168.1.98"
CONFIG_NET_CONFIG_MY_IPV4_NETMASK="255.255.255.0"
CONFIG_NET_CONFIG_MY_IPV4_GW="192.168.1.1"
```

该应用程序的构建目标是 `nrf7002dk_nrf5340_cpuapp`。

`prj.conf` 文件相当大，为了确保应用程序正常工作，必须确保配置设置对于所使用的 AP 类型是正确的。配置设置如下所示：

# NRF700X Wi-Fi STA 模式配置与代码解析

## 配置参数

以下是项目所需的基础配置，可置于 `prj.conf` 文件中。

### Wi-Fi 与 WPA 设置
```
CONFIG_WIFI=y
CONFIG_WIFI_NRF700X=y
CONFIG_WPA_SUPP=y
CONFIG_STA_SAMPLE_SSID="Myssid"
CONFIG_STA_SAMPLE_PASSWORD="Mypassword"
```

### 系统与库设置
```
CONFIG_NEWLIB_LIBC=y
CONFIG_NEWLIB_LIBC_NANO=n
```

### 网络核心配置
```
CONFIG_NETWORKING=y
CONFIG_NET_SOCKETS=y
CONFIG_NET_LOG=y
CONFIG_NET_IPV4=y
CONFIG_NET_UDP=y
CONFIG_NET_TCP=y
CONFIG_NET_DHCPV4=y
CONFIG_NET_PKT_RX_COUNT=8
CONFIG_NET_PKT_TX_COUNT=8
```

### 网络缓冲区与内存池配置
这些配置影响 Wi-Fi 的 SRAM 使用，可根据性能需求进行调整。
```
CONFIG_NET_BUF_RX_COUNT=16
CONFIG_NET_BUF_TX_COUNT=16
CONFIG_NET_BUF_DATA_SIZE=128
CONFIG_HEAP_MEM_POOL_SIZE=153600
CONFIG_NET_TC_TX_COUNT=1
CONFIG_NET_IF_UNICAST_IPV4_ADDR_COUNT=1
CONFIG_NET_MAX_CONTEXTS=5
CONFIG_NET_CONTEXT_SYNC_RECV=y
CONFIG_INIT_STACKS=y
CONFIG_NET_L2_ETHERNET=y
CONFIG_NET_CONFIG_SETTINGS=y
CONFIG_NET_CONFIG_INIT_TIMEOUT=0
CONFIG_NET_SOCKETS_POLL_MAX=6
```

### 内存与栈大小
```
CONFIG_MAIN_STACK_SIZE=4096
CONFIG_SYSTEM_WORKQUEUE_STACK_SIZE=2048
CONFIG_NET_TX_STACK_SIZE=4096
CONFIG_NET_RX_STACK_SIZE=4096
```

### 调试与内核选项
```
CONFIG_STACK_SENTINEL=y
CONFIG_DEBUG_COREDUMP=y
CONFIG_DEBUG_COREDUMP_BACKEND_LOGGING=y
CONFIG_DEBUG_COREDUMP_MEMORY_DUMP_MIN=y
CONFIG_SHELL_CMDS_RESIZE=n
CONFIG_ENTROPY_GENERATOR=y
```

### 日志与静态 IP 配置
```
CONFIG_LOG=y
CONFIG_LOG_BUFFER_SIZE=2048
CONFIG_POSIX_CLOCK=y
CONFIG_NET_CONFIG_MY_IPV4_ADDR="192.168.1.99"
CONFIG_NET_CONFIG_MY_IPV4_NETMASK="255.255.255.0"
CONFIG_NET_CONFIG_MY_IPV4_GW="192.168.1.1"
```

### 网络管理事件队列
扫描结果的打印会对 `net_mgmt` 中新锁定设计中的队列造成压力。因此，在拥挤环境中使用更高的超时时间。
```
CONFIG_NET_MGMT_EVENT_QUEUE_TIMEOUT=5000
```
有关这些参数的详细信息，请查阅 nRF Connect SDK 文档。

## 项目构建配置

项目构建需要 IP 网络代码，并且需要在 `CMakeLists.txt` 文件中指定其位置：
```
cmake_minimum_required(VERSION 3.20.0)
find_package(Zephyr REQUIRED HINTS $ENV{ZEPHYR_BASE})
project(nrf_wifi_sta)
target_include_directories(app PUBLIC ${ZEPHYR_BASE}/subsys/net/ip)
target_sources(app PRIVATE
src/main.c
)
```

## 站点代码解析

站点代码由一个文件 `main.c` 组成，接下来将对其进行详细解析。

### 头文件包含与模块注册
代码以日志模块注册开始，随后是一系列 `#include` 定义：
```
#include <zephyr/logging/log.h>
LOG_MODULE_REGISTER(sta, CONFIG_LOG_DEFAULT_LEVEL);
#include <zephyr/kernel.h>
#include <zephyr/net/socket.h>
#include <zephyr/net/dns_resolve.h>
#include <zephyr/net/net_mgmt.h>
#include <zephyr/net/wifi.h>
#include <zephyr/net/wifi_mgmt.h>
#include <zephyr/sys/slist.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <zephyr/drivers/gpio.h>
#include "net_private.h"
```

### 符号常量定义
接下来是一些符号常量的定义。
```
#define WIFI_SHELL_MODULE "wifi"
#define WIFI_SHELL_MGMT_EVENTS \
	(NET_EVENT_WIFI_CONNECT_RESULT |             \
	NET_EVENT_WIFI_DISCONNECT_RESULT)
#define MAX_SSID_LEN        32
#define STATUS_POLLING_MS   300
/* 1000 毫秒 = 1 秒 */
#define LED_SLEEP_TIME_MS   100
/* "led0" 别名的设备树节点标识符 */
#define LED0_NODE DT_ALIAS(led0)
```

### 全局变量与上下文结构
接下来是一些全局变量，用于存储上下文、事件回调和设备树规范等信息。
```
static const struct gpio_dt_spec led = GPIO_DT_SPEC_GET(LED0_NODE, gpios);
static struct net_mgmt_event_callback wifi_shell_mgmt_cb;
static struct net_mgmt_event_callback net_shell_mgmt_cb;
static struct {
	const struct shell *sh;
	union {
		struct {
			uint8_t connected            : 1;
			uint8_t connect_result       : 1;
			uint8_t disconnect_requested : 1;
			uint8_t _unused              : 5;
		};
		uint8_t all;
	};
} context;
```

### LED 控制任务
接下来定义了 LED 切换任务及其关联线程。该线程的无限轮询循环会定期检查 `context` 变量的值，并相应地切换到 LED 闪烁模式或 LED 关闭模式。
```
void toggle_led(void) {
	int ret;
	if (!device_is_ready(led.port)) {
		LOG_ERR("LED 设备未就绪");
		return;
	}
	ret = gpio_pin_configure_dt(&led, GPIO_OUTPUT_ACTIVE);
	if (ret < 0) {
		LOG_ERR("错误 %d：配置 LED 引脚失败", ret);
		return;
	}
	while (1) {
		if (context.connected) {
			gpio_pin_toggle_dt(&led);
			k_msleep(LED_SLEEP_TIME_MS);
		} else {
			gpio_pin_set_dt(&led, 0);
			k_msleep(LED_SLEEP_TIME_MS);
		}
	}
}
K_THREAD_DEFINE(led_thread_id, 1024, toggle_led, NULL, NULL, NULL,
		7, 0, 0);
```

### 状态报告命令
用于报告 Wi-Fi 状态的命令相当直接，它依赖于了解要使用的各种 Wi-Fi API 方法以及如何生成适合 `LOG_INF` 使用的格式化文本字符串。

# Wi-Fi 功能实现与事件处理

## `wifi_status` 命令实现

以下是用于查询和显示 Wi-Fi 接口状态的命令函数实现：

```c
static int cmd_wifi_status(void)
{
struct net_if *iface = net_if_get_default();
struct wifi_iface_status status = { 0 };
if (net_mgmt(NET_REQUEST_WIFI_IFACE_STATUS, iface, &status, sizeof(struct wifi_iface_status))) {
LOG_INF("状态请求失败");
return -ENOEXEC;
}
LOG_INF("==================");
LOG_INF("状态: %s", wifi_state_txt(status.state));
if (status.state >= WIFI_STATE_ASSOCIATED) {
uint8_t mac_string_buf[sizeof("xx:xx:xx:xx:xx:xx")];
LOG_INF("接口模式: %s",
wifi_mode_txt(status.iface_mode));
LOG_INF("链路模式: %s",
wifi_link_mode_txt(status.link_mode));
LOG_INF("SSID: %-32s", status.ssid);
LOG_INF("BSSID: %s",
net_sprint_ll_addr_buf(
status.bssid, WIFI_MAC_ADDR_LEN,
mac_string_buf, sizeof(mac_string_buf)));
LOG_INF("频段: %s", wifi_band_txt(status.band));
LOG_INF("信道: %d", status.channel);
LOG_INF("安全: %s", wifi_security_txt(status.security));
LOG_INF("MFP: %s", wifi_mfp_txt(status.mfp));
LOG_INF("RSSI: %d", status.rssi);
}
return 0;
}
```

## 事件处理函数

接下来是各种事件处理设置函数，它们展示了执行此类操作的标准模式，并假定读者已了解本章前面描述的 Wi-Fi 协议以及 Wi-Fi API 函数和宏。

```c
static void handle_wifi_connect_result(struct net_mgmt_event_callback *cb) {
const struct wifi_status *status = (const struct wifi_status *) cb->info;
if (context.connected) {
return;
}
if (status->status) {
LOG_ERR("连接失败 (%d)", status->status);
} else {
LOG_INF("已连接");
context.connected = true;
}
context.connect_result = true;
}
static void handle_wifi_disconnect_result(struct net_mgmt_event_callback *cb) {
const struct wifi_status *status = (const struct wifi_status *) cb->info;
if (!context.connected) {
return;
}
if (context.disconnect_requested) {
LOG_INF("断开连接请求 %s (%d)",
status->status ? "失败" : "完成",
status->status);
context.disconnect_requested = false;
} else {
LOG_INF("收到断开连接事件");
context.connected = false;
}
cmd_wifi_status();
}
static void wifi_mgmt_event_handler(struct net_mgmt_event_callback *cb, uint32_t mgmt_event, struct net_if *iface) {
switch (mgmt_event) {
case NET_EVENT_WIFI_CONNECT_RESULT:
handle_wifi_connect_result(cb);
break;
case NET_EVENT_WIFI_DISCONNECT_RESULT:
handle_wifi_disconnect_result(cb);
break;
default:
break;
}
}
static void print_dhcp_ip(struct net_mgmt_event_callback *cb)
{
/* 从 struct net_if_dhcpv4 获取 DHCP 信息并打印 */
const struct net_if_dhcpv4 *dhcpv4 = cb->info;
const struct in_addr *addr = &dhcpv4->requested_ip;
char dhcp_info[128];
net_addr_ntop(AF_INET, addr, dhcp_info, sizeof(dhcp_info));
LOG_INF("DHCP IP 地址: %s", dhcp_info);
}
static void net_mgmt_event_handler(struct net_mgmt_event_callback *cb, uint32_t mgmt_event, struct net_if *iface) {
switch (mgmt_event) {
case NET_EVENT_IPV4_DHCP_BOUND:
print_dhcp_ip(cb);
break;
default:
break;
}
}
```

上述代码基本上是样板代码，它为典型的 Wi-Fi 应用提供了一个模板。`print_dhcp_ip()` 函数展示了如何实现一个函数来提取 IPv4 地址，然后使用 `net_addr_ntop()` 工具函数将其转换为字符串形式。

## Wi-Fi 连接参数初始化

`__wifi_args_to_params()` 函数展示了如何初始化 Wi-Fi 连接请求参数数据结构。

```c
static int __wifi_args_to_params(struct wifi_connect_req_params *params) {
params->timeout =  CONFIG_STA_CONN_TIMEOUT_SEC * MSEC_PER_SEC;
if (params->timeout == 0) {
params->timeout = SYS_FOREVER_MS;
}
/* SSID */
params->ssid = CONFIG_STA_SAMPLE_SSID;
params->ssid_length = strlen(params->ssid);
#if defined(CONFIG_STA_KEY_MGMT_WPA2)
params->security = 1;
#elif defined(CONFIG_STA_KEY_MGMT_WPA2_256)
params->security = 2;
#elif defined(CONFIG_STA_KEY_MGMT_WPA3)
params->security = 3;
#else
params->security = 0;
#endif
#if !defined(CONFIG_STA_KEY_MGMT_NONE)
params->psk = CONFIG_STA_SAMPLE_PASSWORD;
params->psk_length = strlen(params->psk);
#endif
params->channel = WIFI_CHANNEL_ANY;
/* MFP（可选） */
params->mfp = WIFI_MFP_OPTIONAL;
return 0;
}
```

`params->mfp = WIFI_MFP_OPTIONAL;` 中提到的 MFP 协议是一种用于提供 Wi-Fi 管理帧保护的协议。Cisco Meraki 文档提供了一个有用的介绍 [7]。

## 总结

为了使应用程序正常工作，所使用的接入点必须能够提供所需的安全级别，这一点至关重要。

函数 `wifi_connect()` 尝试建立 Wi-Fi 连接。从概念上讲，它是一个直接的函数，用于初始化 `struct wifi_connect_req_params` 连接参数结构体以及控制 LED0 行为的 `context` 结构体，然后使用请求 Wi-Fi 连接所需的参数调用 Wi-Fi API 函数 `net_mgmt()`。

# Wi-Fi 连接示例

```c
static int wifi_connect(void) {
struct net_if *iface = net_if_get_default();
static struct wifi_connect_req_params cnx_params;
context.connected = false;
context.connect_result = false;
__wifi_args_to_params(&cnx_params);
if (net_mgmt(NET_REQUEST_WIFI_CONNECT, iface,
&cnx_params, sizeof(struct wifi_connect_req_params))) {
LOG_ERR("Connection request failed");
return -ENOEXEC;
}
LOG_INF("Connection requested");
return 0;
}
```

可以配置该示例，使其对通过 QSPI 总线发送的数据进行加密。示例代码还包含一个实用函数 `bytes_from_str()`，用于在解密 QSPI 加密密钥（如果已编程到设备中）时，将字符串转换为字节序列。有关必要细节，应查阅 Nordic Semiconductor 文档；在测试的演示程序中，由于这是一个可选功能，因此未使用该函数。

应用程序的 `main()` 函数设置各种回调，如果开发板已配置为使用 QSPI，则启用 QSPI 配置，然后进入一个无限循环，在该循环中调用 `wifi_connect()`，直到建立 Wi-Fi 连接。

```c
int main(void)
{
memset(&context, 0, sizeof(context));
net_mgmt_init_event_callback(&wifi_shell_mgmt_cb,
wifi_mgmt_event_handler,
WIFI_SHELL_MGMT_EVENTS);
net_mgmt_add_event_callback(&wifi_shell_mgmt_cb);
net_mgmt_init_event_callback(&net_shell_mgmt_cb,
net_mgmt_event_handler, NET_EVENT_IPV4_DHCP_BOUND);
net_mgmt_add_event_callback(&net_shell_mgmt_cb);
LOG_INF("Starting %s with CPU frequency: %d MHz",
CONFIG_BOARD, SystemCoreClock/MHZ(1));
k_sleep(K_SECONDS(1));
#if defined(CONFIG_BOARD_NRF7002DK_NRF7001_NRF5340_CPUAPP) || \
defined(CONFIG_BOARD_NRF7002DK_NRF5340_CPUAPP)
if (strlen(CONFIG_NRF700X_QSPI_ENCRYPTION_KEY)) {
char key[QSPI_KEY_LEN_BYTES];
int ret;
ret = bytes_from_str(CONFIG_NRF700X_QSPI_ENCRYPTION_KEY, key, sizeof(key));
if (ret) {
LOG_ERR("Failed to parse encryption key: %d\n", ret);
return 0;
}
LOG_DBG("QSPI Encryption key: ");
for (int i = 0; i  %s",
CONFIG_NET_CONFIG_MY_IPV4_ADDR,
CONFIG_NET_CONFIG_MY_IPV4_NETMASK,
CONFIG_NET_CONFIG_MY_IPV4_GW);
while (1) {
wifi_connect();
while (!context.connect_result) {
cmd_wifi_status();
k_sleep (K_MSEC(STATUS_POLLING_MS));
}
if (context.connected) {
k_sleep(K_FOREVER);
}
}
return 0;
}
```

默认时钟频率为 64 MHz，但如有必要，可通过调用以下函数将其设置为 128 MHz：

```c
nrfx_clock_divider_set(NRF_CLOCK_DOMAIN_HFCLK,
NRF_CLOCK_HFCLK_DIV_1);
```

正如“shell”示例程序中所做的那样。

运行此应用程序时，输出将类似于以下内容：

```
OK
*** BooOK
...
OK
OK
ting nRF Connect SDK v2.5.0 ***
[00:00:00.446,105]  net_config: Initializing network
[00:00:00.446,105]  net_config: Waiting interface 1 (0x20001478) to be up...
[00:00:00.446,228]  net_config: IPv4 address: 192.168.1.99
[00:00:00.446,289]  net_config: Running dhcpv4 client...
[00:00:00.446,563]  sta: Starting nrf7002dk_nrf5340_cpuapp with CPU frequency: 128 MHz
[00:00:01.446,594]  sta: QSPI Encryption disabled
[00:00:01.446,624]  sta: Static IP address (overridable): 192.168.1.99/255.255.255.0 -> 192.168.1.1
[00:00:02.230,560]  sta: Connection requested
[00:00:02.230,590]  sta: ==================
[00:00:02.230,590]  sta: State: SCANNING
[00:00:02.530,700]  sta: ==================
....
[00:00:05.531,768]  sta: State: SCANNING
[00:00:05.831,848]  sta: ==================
[00:00:05.831,848]  sta: State: SCANNING
[00:00:06.131,927]  sta: ==================
[00:00:06.131,958]  sta: State: AUTHENTICATING
[00:00:06.409,027]  sta: Connected
[00:00:06.483,825]  net_config: IPv6 address: fe80::f6ce:36ff:fe00:270a
[00:00:08.495,269]  net_config: IPv6 address: fdaa:bbcc:ddee:0:f6ce:36ff:fe00:270a
[00:00:10.445,343]  net_dhcpv4: Received: 192.168.1.87
[00:00:10.445,404]  net_config: IPv4 address: 192.168.1.87
[00:00:10.445,434]  net_config: Lease time: 86400 seconds
[00:00:10.445,434]  net_config: Subnet: 255.255.255.0
[00:00:10.445,465]  net_config: Router: 192.168.1.254
[00:00:10.445,495]  sta: DHCP IP address: 192.168.1.87
```

# Wi-Fi BSD 套接字编程

成功配置 Wi-Fi 接口后，就可以开始尝试使用 Zephyr RTOS BSD 套接字编程 API 实现简单的 BSD 套接字客户端和服务器应用程序。以下示例基于 `abluethinginthecloud` 的 `nrf7002-bsd-sockets-example`，展示了如何实现这一点，并可作为更复杂项目的起点。

## nRF7002 DK – 基本 TCP 和 UDP 示例

此示例涉及实现基本的回显服务器代码，包括客户端和服务器两种变体：一种使用 UDP，另一种使用 TCP，它们将作为独立的线程在 nRF7002 DK 开发板上运行。与这些组件配套的将是 Python 回显客户端和回显服务器应用程序，包括在 PC 上运行的 UDP 和 TCP 变体，并使用与 nRF7002 DK 开发板相同的接入点。

此练习的重要性在于展示在 Wi-Fi 接口上实现 TCP 和 UDP 应用程序所涉及的基本技术，以及如何使用在 PC 上运行的基于 Python 脚本的应用程序对其进行测试。除了使用 PC，也可以使用嵌入式 Linux 系统（例如 Raspberry Pi）。

应用程序的 `main()` 函数简单地创建并启动多个线程来完成所有工作，如下面的代码片段所示：

```c
#include 
LOG_MODULE_REGISTER(sta, CONFIG_LOG_DEFAULT_LEVEL);
#include 
#include "Task/Wifi_Setup.h"
#include "Task/Led.h"
#include "Task/TCP_Server.h"
#include "Task/TCP_Client.h"
#include "Task/UDP_Server.h"
#include "Task/UDP_Client.h"
#include "Task/deviceInformation.h"
// added
#include 
#include 
#include 
void main( void ) {
nrfx_clock_divider_set(NRF_CLOCK_DOMAIN_HFCLK,
NRF_CLOCK_HFCLK_DIV_1);
printk("Starting %s with CPU frequency: %d MHz\n", CONFIG_BOARD, SystemCoreClock/MHZ(1));
printk("Starting with CPU frequency: %d MHz\n", SystemCoreClock/MHZ(1));
Task_Wifi_Setup_Init();
Task_Toggle_Led_Init();
Task_TCP_Client_Init();
Task_TCP_Server_Init();
Task_UDP_Client_Init();
Task_UDP_Server_Init();
k_sleep( K_FOREVER );
}
```

## 项目源代码目录结构

在多线程应用程序中，一种代码组织方式是将应用程序的 `main.c` 文件放在项目 `src` 目录下，并将各种任务以及与任务相关的 `.c` 和 `.h` 文件放在一个名为 `Task` 的任务相关子目录中。然后，在 `CMakeLists.txt` 中，会有类似如下的条目：

```cmake
target_sources(app PRIVATE
src/main.c
src/Task/Led.c
src/Task/TCP_Client.c
src/Task/TCP_Server.c
src/Task/UDP_Client.c
src/Task/UDP_Server.c
src/Task/Wifi_Setup.c
)
```

与设备相关的配置细节可以放在一个合适的头文件中，例如名为 “`deviceinformation.h`” 的文件，其中包含实际和默认参数值的 `#define` 宏定义，以及一个类似如下结构体的 Wi-Fi 连接上下文信息数据结构：

```c
typedef struct sContext{
const struct shell *pShell;
union {
struct {
uint8_t connected      ;
uint8_t connect_result ;
uint8_t disconnect_requested;
uint8_t _unused ;
};
uint8_t all;
};
} tContext;
```

是将建立 Wi-Fi 连接的代码放在应用程序的 `main()` 函数中，还是将其作为单独的线程运行，这是一个设计决策。在本示例中，该工作被委托给一个单独的线程，并且与线程相关的代码位于文件 `Wifi_Setup.c` 中。`Wifi_Setup.c` 包含了 Wi-Fi 事件处理的代码、用于打印日志和错误信息的实用程序，以及 DHCP 接口配置的详细信息。

负责初始化并创建用于建立和管理 Wi-Fi 连接的线程的函数是 `Task_Wifi_Setup_Init()`，其代码如下所示：

```c
void Task_Wifi_Setup_Init( void ){
k_thread_create      (                                         \
&wifiThread,                            \
WIFI_STACK,                             \
WIFI_STACK_SIZE,                        \
(k_thread_entry_t) Wifi_Setup,          \
NULL,                                   \
NULL,                                  \
NULL,                                    \
WIFI_PRIORITY,                           \
0,                                       \
K_NO_WAIT);
k_thread_name_set(&wifiThread, "wifiSetup");
k_thread_start(&wifiThread);
}
```

`Wifi_Setup()` 函数负责处理与 Wi-Fi 接入点建立连接的细节、设置各种事件处理程序，以及执行报告和日志记录。通常，具体细节取决于应用程序。本示例的实现如下所示：

```c
void Wifi_Setup( void ) {
int i;
memset( &context, 0, sizeof( context ));
net_mgmt_init_event_callback (                                \
&wifiEventsCallback,                     \
Handle_Wifi_Events,                      \
SHELL_EVENTS_FLAG );
net_mgmt_add_event_callback( &wifiEventsCallback );
net_mgmt_init_event_callback(                                 \
&netEventsCallback,                      \
Handle_Net_Events,                 \
NET_EVENT_IPV4_DHCP_BOUND );
net_mgmt_add_event_callback( &netEventsCallback );
// to set the clock speed to 128 MHz
nrfx_clock_divider_set(NRF_CLOCK_DOMAIN_HFCLK,
NRF_CLOCK_HFCLK_DIV_1);
LOG_INF( "Starting %s with CPU frequency: %d MHz",            \
CONFIG_BOARD, SystemCoreClock/MHZ( 1 ));
k_sleep( K_SECONDS( 10 ));
LOG_INF( "Static IP address (overridable): %s/%s -> %s",      \
CONFIG_NET_CONFIG_MY_IPV4_ADDR,                           \
CONFIG_NET_CONFIG_MY_IPV4_NETMASK,                        \
CONFIG_NET_CONFIG_MY_IPV4_GW );
while ( 1 ) {
Wifi_Connect();
for ( i = 0; i < TIMEOUT_MS; i++ ) {
k_sleep( K_MSEC( STATUS_POLLING_MS ));
Cmd_Wifi_Status();
if ( context.connect_result ) {
break;
}
}
if ( context.connected ) {
LOG_INF( "============" );
k_sleep( K_FOREVER );
}
else if ( !context.connect_result ) {
LOG_ERR( "Connection Timed Out" );
}
}
}
```

## LED 闪烁任务

用于线程工作以及初始化和启动线程的代码位于文件 `Led.c` 中。

函数 `Task_Toggle_Led_Init( void )` 负责创建并启动线程。

线程函数 `Toggle_Led()` 在开发板准备好接收 TCP 或 UDP 连接时闪烁 LED。代码如下所示：

```
void Toggle_Led( void ) {
int returnCode;
if( !device_is_ready ( led.port ) ) {
LOG_ERR( "LED device is not ready" );
return;
}
returnCode = gpio_pin_configure_dt( &led, GPIO_OUTPUT_ACTIVE );
if( returnCode < 0 ) {
LOG_ERR( "Error %d: failed to configure LED pin", returnCode );
return;
}
while( 1 ) {
if( context.connected ) {
gpio_pin_toggle_dt( &led );
k_msleep ( LED_SLEEP_TIME_MS );
} else {
gpio_pin_set_dt( &led, 0 );
k_msleep( LED_SLEEP_TIME_MS );
}
}
}
```

## 目标板上的 UDP 服务器任务

`UDP_Server.c` 文件包含两个函数：`Task_UDP_Server_Init()`，用于创建并启动 UDP 服务器线程；以及 `UDP_Server(void)`，包含 UDP 服务器代码。该服务器是一个简单的回显服务器，它只是将接收到的任何消息回显给发送该消息的客户端。以下显示的代码是使用 Zephyr RTOS 支持的 BSD Sockets API 的标准实现。它本质上创建并初始化一个套接字，绑定该套接字，然后等待连接。

对于每个连接，它提取发送的数据并将其发送回客户端。以下代码显示了本示例中使用的实现。在函数开始时，代码会轮询（等待），直到与接入点建立连接并且 DHCP 为开发板分配了 IP 地址。

```c
void UDP_Server(void) {
int udpServerSocket;
struct sockaddr_in bindingAddress;
int bindingResult;
struct sockaddr clientAddress;
socklen_t clientAddressLength;
int receivedBytes;
int sentBytes = 0;
uint8_t *pTransmitterBuffer;
// Poll intermittently till a DHCP IP address is assigned to the board
while( !context.connected ) {
k_msleep( UDP_SERVER_SLEEP_TIME_MS );
}
// Create the server side socket
( void ) memset( &bindingAddress, 0, sizeof( bindingAddress ));
bindingAddress.sin_family = AF_INET;
//bindingAddress.sin_port = htons( UDP_SERVER_PORT );
bindingAddress.sin_port = htons( 31337 );
udpServerSocket = socket(                               \
bindingAddress.sin_family,        \
SOCK_DGRAM,                       \
IPPROTO_UDP);
if ( udpServerSocket < 0 ) {
LOG_ERR( "UDP Server error: socket: %d\n", errno );
k_sleep( K_FOREVER );
}
// Bind the socket
bindingResult = bind(                                   \
udpServerSocket,                                  \
( struct sockaddr * )&bindingAddress,             \
sizeof( bindingAddress ));
if ( bindingResult < 0 ) {
LOG_ERR( "UDP Server error: bind: %d\n", errno );
k_sleep( K_FOREVER );
}
// Server Sending/receiving loop
while ( 1 ) {
LOG_INF( "UDP Server waiting for UDP packets on port %d...",        \
UDP_SERVER_PORT );
do {
// Receive
clientAddressLength = sizeof( clientAddress );
receivedBytes = recvfrom(                   \
udpServerSocket,                      \
receiverBuffer,                       \
sizeof( receiverBuffer ),             \
0,                                    \
&clientAddress,                       \
&clientAddressLength );               \
if ( receivedBytes <= 0 ) {
if( receivedBytes < 0 ) {
LOG_ERR( "UDP Server: Connection error %d",
errno );
sentBytes = -errno;
}
break;
}
// Send the echo
pTransmitterBuffer = receiverBuffer;
sentBytes = sendto (              \
udpServerSocket,                      \
receiverBuffer,       \
receivedBytes,        \
0,                    \
&clientAddress,       \
clientAddressLength );    \
if ( sentBytes < 0 ) {
LOG_ERR( "UDP Server: Failed to send %d", errno );
sentBytes = -errno;
break;
} else {
pTransmitterBuffer += sentBytes;
receivedBytes -= sentBytes;
}
LOG_INF( "UDP Server mode: Received and replied with %d "   \
"bytes", sentBytes );
} while ( true );
if ( sentBytes < 0 ) {
k_sleep( K_FOREVER );
}
}
}
```

## 用于测试目标板上 UDP 服务器的 Python UDP 客户端

出于测试目的，可以使用如下所示的简单 Python 脚本：

```python
import socket
import sys

# 创建一个 UDP 套接字
sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
server_address = ('192.168.1.87', 31337)
message = b'This is the message.  It will be repeated.'
try:

    # 发送数据
    print ('sending "%s"' % message)
    sent = sock.sendto(message, server_address)

    # 接收响应
    print ('waiting to receive')
    data, server = sock.recvfrom(4096)
    print ('received "%s"' % data)
finally:
    print('closing socket')
    sock.close()
```

IP 地址和端口号可以像此处所示硬编码到代码中，也可以通过修改脚本，经由命令行参数传入。

## 目标板上的 TCP 服务器任务

`TCP_Server.c` 文件包含用于创建和启动 TCP 服务器线程的函数 `Task_TCP_Server_Init()`，以及用于初始化并启动 TCP 服务器本身的函数 `TCP_Server()`。`Task_TCP_Server_Init()` 函数遵循与 UDP 服务器相同的模式。以下代码片段展示了 `TCP_Server()` 函数的实现：
```

# TCP服务器实现与测试

```
void TCP_Server( void ){
int tcpServerSocket;
int tcpClientSocket;
struct sockaddr_in bindAddress;
int connectionsNumber = 0;
int bindingResult;
struct sockaddr_in clientAddress;
socklen_t clientAddressLength = sizeof( clientAddress );
uint8_t addressString[32];
int receivedBytes;
uint8_t *pTransmitterBuffer;
int sentBytes;
// 持续周期性检查，直到 DHCP 为板子分配 IP 地址
while ( !context.connected ) {
k_msleep( TCP_SERVER_SLEEP_TIME_MS );
}
// 创建一个服务器套接字实例
tcpServerSocket = socket( AF_INET, SOCK_STREAM, IPPROTO_TCP );
if ( tcpServerSocket < 0 )      {
LOG_ERR( "TCP Server error: socket: %d\n", errno );
k_sleep( K_FOREVER );
}
// 绑定套接字
bindAddress.sin_family = AF_INET;
bindAddress.sin_addr.s_addr = htonl(INADDR_ANY);
//bindAddress.sin_port = htons(TCP_SERVER_PORT);
bindAddress.sin_port = htons(31337);
bindingResult = bind(                                         \
tcpServerSocket,                      \
( struct sockaddr * )&bindAddress,     \
sizeof( bindAddress ));
if ( bindingResult < 0 )      {
LOG_ERR( "TCP Server error: bind: %d\n", errno );
k_sleep( K_FOREVER );
}
/* 监听连接请求*/
if ( listen ( tcpServerSocket, 5 ) < 0 )      {
LOG_ERR( "TCP Server error: listen: %d\n", errno );
k_sleep( K_FOREVER );
}
LOG_INF( "TCP server waits for a connection on port %d...",     \
TCP_SERVER_PORT );
while ( 1 ) {
// 接受连接
tcpClientSocket = accept( tcpServerSocket,  ( struct sockaddr * )&clientAddress,
&clientAddressLength );
if ( tcpClientSocket < 0 ) {
LOG_ERR( "TCP Server error: accept: %d\n", errno );
continue;
}
// 将网络地址从内部格式转换为数字 ASCII 形式
inet_ntop( clientAddress.sin_family,
&clientAddress.sin_addr, addressString,
sizeof( addressString ));
LOG_INF( "TCP Server: Connection #%d from %s",    \
connectionsNumber++, addressString );
// 接收数据循环
while ( 1 ) {
// 接收
receivedBytes = recv( tcpClientSocket,  ( char *) receiverBuffer,
sizeof( receiverBuffer ), 0 ) ;
if ( receivedBytes <= 0 ) {
if ( receivedBytes < 0 ) {
LOG_ERR( "TCP Server error: recv: %d\n", errno );
}
break;
}
// 发送
pTransmitterBuffer = receiverBuffer;
do {
// 将接收到的消息字节回显
sentBytes = send ( tcpClientSocket,
pTransmitterBuffer, receivedBytes, 0 ) ;
if ( sentBytes < 0 ) {
LOG_ERR( "TCP Server error: send: %d\n", errno );
close( tcpClientSocket );
LOG_ERR( "TCP server: Connection from %s closed\n",
addressString );
}
pTransmitterBuffer += sentBytes;
receivedBytes -= sentBytes;
LOG_INF( "TCP Server mode. "
"Received and replied with %d bytes", sentBytes );
} while ( receivedBytes );
}
}
}
```

在此实现中，数据接收过程在一个无限的 `while(1)` 循环中处理，该循环内部包含一个用于回显接收字节的 `do…while()` 循环。对于接收或发送的数据量相对较小，且不太可能出现多个并发客户端请求的小型嵌入式应用而言，前面展示的方法可能已经足够。对于要求更高的应用，则需要更严谨的设计、测试和调优方法。其中部分工作可能还需要精心的网络设计，例如包含安全设备、防火墙和代理服务器。

在 PC 上运行的、可用于测试上述 TCP 服务器的 Python 客户端代码相对简单，以下代码片段展示了一个示例实现：

```python
import socket
HOST = "192.168.1.87"  # 服务器的主机名或 IP 地址
PORT = 31337  # 服务器使用的端口
with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as s:
s.connect((HOST, PORT))
print("Sending data ",b"Hello, world - test message")
s.sendall(b"Hello, world - test message")
data = s.recv(1024)
print(f"Received {data!r}")
```

## 目标板上的 UDP 回显客户端任务

客户端任务线程的创建方式与其他应用程序工作线程相同。执行客户端代码的线程函数如下所示：

## 目标板上的 UDP 客户端任务

```c
void UDP_Client() {
    struct sockaddr_in serverAddress;
    int connectionResult;
    int sentBytes = 0;
    int errorCode = 0;
    // 使线程等待，直到 DHCP 为板子分配 IP 地址
    while( !context.connected ) {
        k_msleep( UDP_CLIENT_SLEEP_TIME_MS );
    }
    // 服务器 IPv4 地址配置
    serverAddress.sin_family = AF_INET;
    //serverAddress.sin_port = htons( UDP_CLIENT_PORT );
    // 端口号和 IP 地址应根据需要修改
    serverAddress.sin_port = htons( 31337 );
    errorCode = inet_pton( AF_INET,  "192.168.1.86",        \
            &serverAddress.sin_addr );
    // 创建客户端套接字
    udpClientSocket = socket( serverAddress.sin_family, SOCK_DGRAM,                                        IPPROTO_UDP );
    if ( udpClientSocket < 0 ) {
        LOG_ERR( "UDP Client error: socket: %d\n", errno );
        k_sleep( K_FOREVER );
    }
    // 尝试与服务器建立连接。
    connectionResult = connect( udpClientSocket,
            ( struct sockaddr * )&serverAddress,  \
            sizeof( serverAddress ));
    if ( connectionResult < 0 ) {
        LOG_ERR( "UDP Client error: connect: %d\n", errno );
        k_sleep( K_FOREVER );
    }
    LOG_INF( "UDP Client connected correctly" );
    // 发送一条 UDP 消息
    k_msleep( UDP_CLIENT_WAIT_TO_SEND_MS );
    sentBytes = send(    udpClientSocket, udpClientMessage,         sizeof( udpClientMessage ), 0 );
    LOG_INF( "UDP Client mode. Sent: %d", sentBytes );
    if ( sentBytes < 0 ) {
        LOG_ERR( "UDP Client error: send: %d\n", errno );
        close( udpClientSocket );
        LOG_ERR( "UDP Client error Connection from closed\n" );
    }
}
```

以下代码片段展示了一个在 PC 上运行的、实现简单回显回复 UDP 服务器的示例 Python 脚本：

```python
import socket
sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
server_address = '192.168.1.86'
server_port = 31337
server = (server_address, server_port)
sock.bind(server)
print("Listening on " + server_address + ":" + str(server_port))
while True:
    payload, client_address = sock.recvfrom(1000)
    print("data received: ", payload)
    print("Echoing data back to " + str(client_address))
    sent = sock.sendto(payload, client_address)
```

## 目标板上的 TCP 回显客户端任务

该任务的实现策略与其他任务类似。`TCP_Client()` 函数的详细内容如下所示：

```c
void TCP_Client( void ) {
    int tcpClientSocket;
    struct sockaddr_in serverAddress;
    int connectionResult;
    uint8_t *pTransmitterBuffer;
    int sentBytes;
    int missingBytesToSend = sizeof( TCPClientMessage );
    // 持续检查，直到 DHCP 为目标板分配 IP 地址
    while( !context.connected ){
        k_msleep( TCP_CLIENT_SLEEP_TIME_MS );
    }
    // 服务器 IPv4 地址配置
    serverAddress.sin_family = AF_INET;
    //serverAddress.sin_port = htons( TCP_CLIENT_PORT );
    serverAddress.sin_port = htons( 31337 );
    /*      inet_pton( AF_INET, CONFIG_NET_CONFIG_PEER_IPV4_ADDR,
            &serverAddress.sin_addr ); */
    INET, "192.168.1.86", &serverAddress.sin_addr );
    // 创建客户端套接字
    tcpClientSocket = socket( serverAddress.sin_family, SOCK_STREAM, IPPROTO_TCP );
    if ( tcpClientSocket < 0 )      {
        LOG_ERR( "TCP Client error: socket: %d\n", errno );
        k_sleep( K_FOREVER );
    }
    // 连接到 TCP 回显服务器
    k_msleep( TCP_CLIENT_WAIT_TO_SEND_MS );
    connectionResult = connect ( tcpClientSocket,
            ( struct sockaddr * )&serverAddress,       sizeof( serverAddress ));
    if ( connectionResult < 0 )      {
        LOG_ERR( "TCP Client error: connect: %d\n", errno );
        k_sleep( K_FOREVER );
    }
    LOG_INF( "TCP Client connected correctly" );
    pTransmitterBuffer = TCPClientMessage;
    do {
        sentBytes = send(       tcpClientSocket,TCPClientMessage,
                sizeof( TCPClientMessage ), 0 );
        if ( sentBytes < 0 ) {
            LOG_ERR( "TCP Client error: send: %d\n", errno );
            close( tcpClientSocket );
            LOG_ERR( "TCP Client error Connection closed\n" );
        }
        LOG_INF( "TCP Client mode. Sent: %d", sentBytes);
        pTransmitterBuffer += sentBytes;
        missingBytesToSend -= sentBytes;
    } while ( missingBytesToSend );
}
```

以下代码片段给出了一个用 Python 编写的 PC 端 TCP 回显服务器示例：
```

```
import socket
import sys
import string
import random
server_ip_address = '192.168.1.86'
size = 1024
server_port = 31337
sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
server_address = (server_ip_address, server_port)
sock.bind(server_address)

# 监听传入连接
sock.listen(1)
while True:
print('waiting for a connection')
connection, client_address = sock.accept()
try:
print('connection from', client_address)

# 接收数据片段并在到达时重新发送
while True:
data = connection.recv(size)
if data:
print("data received: ", data)
connection.send(data)
finally:
connection.close()
```

## 测试 BSD 套接字示例

“大爆炸”方法是先启动 PC 端的 UDP 和 TCP 服务器，将应用程序烧录到目标板，然后运行 PC 端的 UDP 和 TCP 客户端，收集从目标板发送到 PC 终端模拟器的日志消息，并记录 PC 端 Python 服务器和客户端输出的消息。

另一种方法是仅启动目标板应用程序中的部分线程（通过修改 `main()` 函数），从而可以逐个测试各个组件。