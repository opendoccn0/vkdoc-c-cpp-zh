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

```
static int process_tcp(struct data *data) {
int client;
int slot;
struct sockaddr_in client_addr;
socklen_t client_addr_len = sizeof(client_addr);
LOG_INF("Waiting for TCP connection on port %d (%s)...",
MY_PORT, data->proto);
client = accept(data->tcp.sock,
(struct sockaddr *)&client_addr, &client_addr_len);
if (client proto, -errno);
return 0;
}
slot = get_free_slot(data);
if (slot tcp.accepted[slot].sock = client;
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

```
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

```
struct {
int sock;
char recv_buffer[RECV_BUFFER_SIZE];
uint32_t counter;
}
```

`accepted` 数组可视为一个槽位数组，每个槽位可分配给某个连接处理线程，也可能未被分配。函数 `get_free_slot()` 遍历 `accepted` 数组，寻找一个空闲槽位（即 `sock` 值小于零的槽位），并返回找到的第一个“空闲”槽位。

```
static int get_free_slot(struct data *data)
{
int i;
for (i = 0; i tcp.accepted[i].sock < 0) {
return i;
}
}
return -1;
}
```

`accepted` 数组在函数 `start_tcp()` 中使用以下代码进行初始化：

```
for (i = 0; i < CONFIG_NET_SAMPLE_NUM_HANDLERS; i++) {
conf.ipv6.tcp.accepted[i].sock = -1;
conf.ipv4.tcp.accepted[i].sock = -1;
#if defined(CONFIG_NET_IPV4)
tcp4_handler_in_use[i] = false;
#endif
...
}
```



## 用于管理 TCP/IP 服务器连接线程的线程结构池

用于处理连接线程的线程结构池在`tcp.h`中定义为一个全局变量数组，其元素类型为`struct k_thread`；定义如下：

```
static struct k_thread
tcp4_handler_thread[CONFIG_NET_SAMPLE_NUM_HANDLERS];
static APP_BMEM bool
tcp4_handler_in_use[CONFIG_NET_SAMPLE_NUM_HANDLERS];
```

该数组中的元素会被初始化，使得所有有效索引值对应的元素满足：

```
tcp4_handler_in_use[i] = false;
```

在`start_tcp`函数中，当启用`CONFIG_USERSPACE`时，处理访问权限的代码如下：

```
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

```
slot = get_free_slot(data);
if (slot tcp.accepted[slot].sock = client;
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
```

需要重点注意的是动态创建线程来处理数据这一操作。一旦`handle_data`函数返回，该线程将终止。

以下是静态（因此对`tcp.h`私有）的`handle_data`函数代码。由于本例中未使用 TLS，相关代码已省略。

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
} else if (received proto, errno);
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
data->tcp.accepted[slot].recv_buffer)-offset,
MSG_PEEK | MSG_DONTWAIT) tcp.accepted[slot].recv_buffer,
offset);
if (ret proto);
break;
}
LOG_DBG("TCP (%s): \
Received and replied with %d bytes",
data->proto, offset);
if (++data->tcp.accepted[slot].counter % 1000 == 0U
{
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

不同的目标开发板会展现出各自的“特性和差异”，这取决于供应商实现的代码是完全集成到 Zephyr 代码树中，还是仅部分集成。向开发板烧录代码也可能是一个问题。例如，STM32 Nucleo 开发板通常预装了 ST-LINK 固件。为了使用 Segger JLink，需要将此固件替换为 Segger JLink 固件。使用 Segger JLink 固件时，有时可能会遇到许可问题，即使尝试使用 Segger 为 STM32 Nucleo 等开发板提供的“免费”非商业用途许可也是如此。这意味着，有时在运行`west flash --runner jlink`等命令时遇到困难，可能需要使用其他 Segger 工具（例如 Segger Ozone 调试工具）来烧录代码——顺便提一句，Segger Ozone 确实是一款非常优秀的集成调试工具。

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
[00:00:29.570,000]  net_echo_server_sample: process_udp: (udp4): UDP (IPv4): 收到并回复了 21 字节
[00:00:29.582,000]  net_echo_server_sample: process_udp: (udp4): UDP (IPv4): 收到并回复了 21 字节
[00:00:29.588,000]  net_echo_server_sample: process_udp: (udp4): UDP (IPv4): 收到并回复了 21 字节
[00:00:29.593,000]  net_echo_server_sample: process_udp: (udp4): UDP (IPv4): 收到并回复了 21 字节
[00:00:29.597,000]  net_echo_server_sample: process_udp: (udp4): UDP (IPv4): 收到并回复了 21 字节
[00:00:29.602,000]  net_echo_server_sample: process_udp: (udp4): UDP (IPv4): 收到并回复了 21 字节
[00:00:29.608,000]  net_echo_server_sample: process_udp: (udp4): UDP (IPv4): 收到并回复了 21 字节
[00:00:29.613,000]  net_echo_server_sample: process_udp: (udp4): UDP (IPv4): 收到并回复了 21 字节
[00:00:29.619,000]  net_echo_server_sample: process_udp: (udp4): UDP (IPv4): 收到并回复了 21 字节
[00:01:02.213,000]  net_echo_server_sample: IPv4 UDP: 收到 3 B/秒
[00:01:19.815,000]  net_echo_server_sample: TCP (IPv4): 已接受连接
[00:01:19.815,000]  net_echo_server_sample: 正在等待端口 4242 上的 TCP 连接 (IPv4)...
[00:01:19.816,000]  net_echo_server_sample: handle_data: TCP (IPv4): 收到并回复了 21 字节
[00:01:19.833,000]  net_echo_server_sample: handle_data: TCP (IPv4): 收到并回复了 21 字节
[00:01:19.841,000]  net_echo_server_sample: handle_data: TCP (IPv4): 收到并回复了 21 字节
[00:01:19.848,000]  net_echo_server_sample: handle_data: TCP (IPv4): 收到并回复了 21 字节
[00:01:19.853,000]  net_echo_server_sample: handle_data: TCP (IPv4): 收到并回复了 21 字节
[00:01:19.858,000]  net_echo_server_sample: handle_data: TCP (IPv4): 收到并回复了 21 字节
[00:01:19.864,000]  net_echo_server_sample: handle_data: TCP (IPv4): 收到并回复了 21 字节
[00:01:19.869,000]  net_echo_server_sample: handle_data: TCP (IPv4): 收到并回复了 21 字节
[00:01:19.874,000]  net_echo_server_sample: handle_data: TCP (IPv4): 收到并回复了 21 字节
[00:01:19.884,000]  net_echo_server_sample: TCP (IPv4): 连接已关闭
uart:~$
```

## 本章小结

本章概述了用于实现和配置基本 TCP/IP 应用程序（包括 UDP 和 TCP）的数据结构和 API。我们仔细讲解了如何实现一个多线程 TCP 服务器应用程序的示例。此外，还介绍了 Zephyr 提供的基本命令行界面。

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

多个 SPI 设备可以连接到一条 SPI 总线上；然而，在任何时间点，只有两个设备可以参与数据传输。在 SPI 中，一个设备是主设备，它控制时钟信号。另一个设备是从设备，它只能在主设备允许时发送数据。为了从多个连接的从设备中选择一个，每个设备都有一个“从设备选择”（SS）引脚，并且一条“从设备选择”线从主设备的一个引脚连接到从设备的“选择”引脚。因此，一个主设备可以控制多个从设备。然而，每增加一个从设备，就会消耗微控制器上的一个额外引脚。

![](img/600499_1_En_9_Fig1_HTML.jpg)

一个 SPI 总线配置，主控制器连接到三个从设备，每个从设备都有 MOSI、SCLK 和 MISO 线。

图 9-1

简单的 SPI 网络原理图

图 9-1 [1]展示了一个简单的 SPI 网络设置，该网络采用多点总线配置，包含一个主设备和三个从设备。

*   MOSI（主设备输出/从设备输入）——主设备用来向从设备发送数据的线
*   MISO（主设备输入/从设备输出）——从设备用来向主设备发送数据的线
*   SCLK（时钟）——时钟信号的线
*   SS/CS（从设备选择/芯片选择）——主设备用来选择将要向其发送数据的从设备的线

SPI 是一种“全双工”协议，因为数据可以同时从主设备发送到从设备以及从从设备发送到主设备。数据在两条独立的线上发送，即 MOSI 和 MISO 线。

SPI 的最高速度为 10 Mbps；然而，在实践中，会使用较低的速度。从设备的数量理论上没有限制；然而，在实际应用中，一次通常只有少数几个 SPI 从设备连接到微控制器。

数据传输要求总线主设备将 SPI 时钟配置为从设备支持的频率，通常高达几 MHz。传输本身涉及主设备通过在所选的选择线上置位逻辑电平 0 来选择从设备。在必要的延迟之后（例如，当设备需要时间完成模数转换时），主设备通过开始发出时钟周期来启动传输。在每个 SPI 时钟周期，都会进行一次全双工数据传输。主设备在 MOSI 线上发送一个位，从设备读取它；同时，从设备在 MISO 线上发送一个位，主设备读取它。即使只进行单向数据传输，也会使用此序列。

## SPI 的优缺点

优点

*   由于没有起始位和停止位，数据可以连续不断地流式传输，不会中断。
*   由于从设备是显式选择的，因此没有 I2C 中的寻址系统，这会给应用增加额外的复杂性。
*   SPI 能够实现比 I2C 更快的数据传输速率。
*   独立的 MISO 和 MOSI 线的存在意味着可以同时发送和接收数据。

缺点

*   与 I2C 相比，SPI 会占用更多的 I/O 引脚（SPI 涉及四根线，而 I2C 涉及两根线）。
*   在 SPI 中，与 I2C 不同，没有自动确认数据已成功接收的机制。
*   SPI 不提供任何形式的错误检查。
*   SPI 网络只能有一个主设备。

## I2C 详解

I2C 由飞利浦公司在 20 世纪 80 年代早期开发，作为一种简单的串行协议，支持双线接口，可用于连接嵌入式系统中速度相对较低的设备，如微控制器、EEPROM、模/数和数/模转换器、I/O 接口以及各种其他外设芯片。由于多个 I2C 设备可以连接到同一条总线，并且没有选择引脚，因此每个连接的设备必须有一个唯一的地址。最初的 I2C 版本只能以高达 100 kHz 的速度运行，地址为 7 位宽。后来，在 1992 年的第一个公开规范中，该规范包含了 400 kHz 的快速模式和增强的 10 位宽地址空间。该规范的后续补充包括三种额外模式：1 MHz 的快速模式、3.4 MHz 的高速模式和 5 MHz 的超快速模式，尽管这些速度在标准微控制器中并不常见。

还有一种由英特尔开发的 I2C 变体，称为 SMBus（系统管理总线），它最初设计用于在 PC 主板上部署的 IC 之间提供更可预测的通信。SMBus 速度相对较低，范围从 10 kHz 到 100 kHz。除了“标准”I2C 之外，英特尔在 1995 年还引入了一种称为“系统管理总线”（SMBus）的变体。SMBus 还具有时钟超时模式，旨在使极低速操作无效。

I2C 总线使用两条线：SDA（数据线）和 SCL（时钟线）。主设备和从设备之间的数据传输是半双工的，要么从主设备到从设备，要么从从设备到主设备。从设备和主设备之间的数据传输始终由主设备发起。主设备发起数据传输并生成所有同步信号。从设备只有在主设备请求时才会开始发送数据。除了多个从设备之外，一条总线上也可以有多个主设备。然而，在任何时候只能有一个主设备处于活动状态。

I2C 设备通过集电极开路或漏极开路连接到总线。这意味着设备可以输出逻辑 0 或什么都不输出（输出处于高阻抗状态）。如果所有连接设备的输出都处于高阻抗状态，则必须存在的两个外部上拉电阻 Rp 将把线路保持在高电压电平（逻辑 1 状态）。电阻值通常在 1K 到 10K 的范围内。图 9-2 中的原理图展示了一个典型设置[2]。

![](img/600499_1_En_9_Fig2_HTML.jpg)

一个 I2C 总线配置的原理图，包含两个主设备和三个从设备，以及在 SDA 和 SCL 线上连接到 VDD 的上拉电阻。

图 9-2

简单的 I2C 网络原理图



## 设备树配置

前述关于 I2C 和 SPI 设备的介绍，应已提供足够的背景知识，以便您能够理解本章稍后介绍的 I2C 和 SPI 设备树配置及编程示例。然而，首先有必要熟悉一下设备树的语法，以及在 Zephyr 应用程序构建过程中设备树是如何被处理的。

设备树的全部意义在于，最大限度地减少那些在应用上大体相似、但所用设备细节不同的项目中，涉及设备和板卡的独立应用程序代码项目的数量。本质上，设备树是一种描述硬件的分层数据结构。

设备树规范定义了源代码和二进制两种表示形式。在 Zephyr 项目中，设备树用于描述支持的板卡上可用的硬件，以及该硬件的初始配置。涉及两种类型的设备树输入文件：即设备树源文件（包含设备树本身）和设备树绑定文件（描述其内容，包括数据类型）。

Zephyr 构建系统使用设备树源文件和绑定文件来生成一个“生成的”C 头文件。这个生成的头文件的内容由 `devicetree.h` API 抽象，该 API 包含一组宏，可用于从项目的设备树中提取与设备相关的信息。这种使用模式在图 9-3 的示意图中进行了概述。

![](img/600499_1_En_9_Fig3_HTML.jpg)

一个从设备树源文件和绑定文件生成 C 头文件的流程图，最终生成一个被 Zephyr 和应用程序源代码文件使用的设备树点 h 文件。

图 9-3

生成 devicetree.h

Zephyr 和应用程序源代码文件可以包含并使用 `devicetree.h`。在 Zephyr 项目中，设备树与 Kconfig 结合使用。通过 Kconfig，可以覆盖从设备树获取的默认值，此外，还可以通过使用 Kconfig 函数从 Kconfig 中引用设备树信息。

## 设备树的设备树源文件表示

接下来的几节是对 Zephyr 设备树文档和各种 Zephyr 示例的“提炼”，旨在提供对设备树语法以及在构建 Zephyr 应用程序时设备树文件如何处理的基本理解。

设备树源代码提供了设备树的人类可读表示形式。完整的语法可在设备树规范 [3] 中找到。

设备树起源于一个起始根节点，其下是一系列节点，这些节点又拥有子节点，以此类推。节点具有命名的属性和属性值。这些表示为名称-值对。

图 9-4 中的示例展示了一个非常简单的设备树 [4]。

![](img/600499_1_En_9_Fig4_HTML.jpg)

一个点 d t s 文件中设备树语法的示例，包含一个节点、一个子节点和一个属性。

图 9-4

简单的设备树示例

第一行中的 `/dts-v1/;` 语句表明该文件的内容符合 DTS 语法版本 1。

该树有三个节点：

*   一个根节点：`/`
*   一个标记为（命名为）`a-node` 的节点，它是根节点的子节点
*   一个标记为（命名为）`a-sub-node` 的节点，它是 `a-node` 的子节点

节点标签可用作该节点的唯一简写，以便从设备树中的其他位置引用该节点。实际上，一个设备树节点可以有零个或多个节点标签。节点在设备树中的位置由从根节点到该节点的路径给出。设备树路径由斜杠 (/) 分隔的字符串组成。

根节点的路径是一个单独的斜杠：/。对于非根节点，到该节点的设备树路径是通过连接该节点的所有祖先节点的名称和该节点本身的名称形成的。对于给出的示例设备树，到 `a-sub-node` 的完整路径是：

```
/a-node/a-sub-node
```

设备树节点的属性是名称/值对。属性值是一个字节序列，值可以是一个单元数组，其中单元就是一个 32 位无符号整数。在前面的设备树片段中，节点 `a-sub-node` 有一个名为 `foo` 的属性，`foo` 的值是一个值为 3 的单元。与 `foo` 关联的值的大小和类型由 DTS 中的尖括号（< 和 >）隐含表示。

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

理解并处理单元地址是成功使用设备树的关键。单元地址是节点名称中“at”符号（@）之后的部分，例如 `i2c@40003000` 中的 `40003000`，或 `apds9960@39` 中的 `39`。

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

设备树 `status` 属性是一个字符串，描述节点是否启用。根据设备树规范，此属性允许的值为 `"okay"`、`"disabled"`、`"reserved"`、`"fail"` 和 `"fail-sss"`。在 Zephyr 的情况下，仅使用 `"okay"` 和 `"disabled"` 这两个值。在 Zephyr 中，如果节点的 status 属性为 `"okay"` 或未定义（即，在设备树源中不存在），则该节点被视为已启用。状态为 `"disabled"` 的节点被明确禁用。对应于物理设备的设备树节点必须被启用，以便在 Zephyr 驱动程序模型中分配和初始化相应的 `struct device`。

`interrupts` 属性包含有关设备生成的中断的信息，编码为一个或多个中断说明符的数组。每个中断说明符有一定数量的单元，并且中断说明符中的每个单元都可以被赋予一个名称。

下表总结了属性值类型及其在设备树源中的表示方式。

![](img/600499_1_En_9_Figb_HTML.jpg)

一个设备树中属性值类型的总结表，包括一列中的字符串、整数、布尔值、数组和 phandle 属性。第二列提到如何编写它们，第三列列出了示例。

在 Zephyr 设备树中，也可以通过使用别名或 chosen 节点来指定一个节点，而无需使用其完整路径。`/aliases` 和 `/chosen` 节点并不指代实际的硬件设备——它们用于指定设备树中的其他节点。

`/chosen` 节点的属性可用于配置系统级或子系统级的值。这在以下示例代码片段中进行了说明，其中 `my-uart` 是路径为 `/soc/serial@12340000` 的节点的别名。

使用其节点标签 `uart0`，该节点可以被设置为 chosen 节点 `zephyr,console` 的值，如图 9-8 中的设备树片段所示。

![](img/600499_1_En_9_Fig8_HTML.jpg)

一个设备树文件的示例，定义了控制台的 chosen 节点、UART 的别名以及 SoC 节点下的 UART 节点。

图 9-8

说明 chosen 和别名用法的设备树片段



## 设备树处理

设备树的处理相当复杂，此处仅概述其流程。它通常涉及多个输入文件并生成多个输出文件。

设备树输入文件共有四种类型，即：源文件（`.dts` 扩展名）、包含文件（`.dtsi` 扩展名）、叠加文件（`.overlay` 扩展名）和绑定文件（`.yaml` 扩展名）。在 Zephyr 仓库的板级目录中，特定的设备树文件位于按 `boards/<ARCH>/<BOARD>/<BOARD>.dts`、`dts/common/skeleton.dtsi`、`dts/<ARCH>/.../<SOC>.dtsi` 和 `dts/bindings/.../binding.yaml` 模式描述的目录中。

通常，一个受支持的板卡会有一个 `BOARD.dts` 文件来描述其硬件，该文件会包含一个或多个 `.dtsi` 文件，例如描述 Zephyr 所运行的 CPU 或片上系统的 `.dtsi` 文件，而这些文件又可能包含其他的 `.dtsi` 文件。`BOARD.dts` 文件也描述了板卡的具体硬件。

设备树处理的流程在 Zephyr 文档 [4] 提供的图 9-9 的示意图中进行了概述。

![](img/600499_1_En_9_Fig9_HTML.jpg)

设备树构建过程的流程图，展示了从 DTS 文件和绑定到生成的 C 头文件以及构建输出中的最终设备树的过程。

图 9-9

设备树处理流程的示意图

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

```
