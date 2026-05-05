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

```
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

```
static int some_handler(uint32_t mgmt_event, struct net_if *iface, void *data, size_t len);
```

该处理程序将按照以下模式注册到关联的 mgmt_request 代码：

```
NET_MGMT_REGISTER_REQUEST_HANDLER(, your_handler);
```

然后，新的管理过程可以这样调用：

```
net_mgmt(, ...);
```

## 发出网络事件信号

使用 `net_mgmt_event_notify()` 函数并为其提供网络事件代码，可以发出特定网络事件的信号。事件代码也可以在特定 L2 技术管理头文件中找到，例如，如果监听 802.15.4 L2 上的事件，可以在 `include/zephyr/net/ieee802154_mgmt.h` 中找到。

函数指针 `net_mgmt_request_handler_t` 定义如下：

```
typedef int (*net_mgmt_request_handler_t)(uint32_t mgmt_request, struct net_if *iface, void *data, size_t len);
```

其中 `mgmt_request` 是调用处理程序的请求值，`iface` 是指向 `struct net_if` 的指针（如果请求绑定到网络接口，否则为 NULL），`data` 是指向处理程序要使用的数据的有效指针（否则为 NULL），`len` 是 `data` 所指向内存的字节长度。

用户的回调处理函数签名定义如下：

```
typedef void (*net_mgmt_event_handler_t)(struct net_mgmt_event_callback *cb, uint32_t mgmt_event, struct net_if *iface);
```

其中 `cb` 是拥有此处理程序的 `struct net_mgmt_event_callback`，`mgmt_event` 是被通知的网络事件，`iface` 是指向事件所属的 `struct net_if` 的指针（如果该事件是接口事件，否则为 NULL）。



## 网络管理接口函数

Zephyr 的网络管理 API 函数包括事件回调初始化函数、添加和删除回调事件的函数、事件通知函数、用于同步或异步等待事件掩码的函数，以及由网络协议栈核心用于初始化网络事件处理的函数。

```
static inline void net_mgmt_init_event_callback(
struct net_mgmt_event_callback *cb,
net_mgmt_event_handler_t handler,
uint32_t mgmt_event_mask)
```

是一个辅助函数，用于初始化 `struct` `net_mgmt_event_callback`。它接受的参数包括：`cb`，一个有效的应用程序回调结构体指针；`handler`，一个有效的处理函数指针；以及 `mgmt_event_mask`，一个与该处理函数相关的事件掩码。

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
const void **info,  size_t *info_length, k_timeout_t timeout)
```

用于在特定接口上同步等待事件掩码。参数含义与前述相同。

最后，`void` `net_mgmt_event_init(void)` 由网络协议栈核心用于初始化网络事件处理。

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

`union` `net_mgmt_event_callback``.[anonymous] [anonymous]` 是一个网络事件掩码，当这些事件发生时，应调用处理函数。这种掩码可以根据需要修改，以控制是否调用处理函数。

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

```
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

```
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
