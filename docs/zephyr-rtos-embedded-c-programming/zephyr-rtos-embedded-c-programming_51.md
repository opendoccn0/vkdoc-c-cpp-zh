# SPDX-License-Identifier: Apache-2.0
cmake_minimum_required(VERSION 3.20.0)
find_package(Zephyr REQUIRED HINTS $ENV{ZEPHYR_BASE})
project(hello_world)
FILE(GLOB app_sources src/*.c)
target_sources(app PRIVATE ${app_sources})
```

该应用涉及两种消息，其结构如下面的代码片段所示，该片段还展示了需要包含的头文件和日志模块的声明。

```
#include 
#include 
#include 
#include 
LOG_MODULE_DECLARE(zbus, CONFIG_ZBUS_LOG_LEVEL);
struct version_msg {
uint8_t major;
uint8_t minor;
uint16_t build;
};
struct acc_msg {
int x;
int y;
int z;
};
```

其中一种消息类型提供版本和构建信息；另一种消息提供加速度计传感器读数信息。

本例中涉及的三个通道是：用于版本信息的 `version_chan`、用于加速度计传感器读数信息的 `acc_data_chan`，以及 `simple_chan`，这是一个硬通道，因为它有一个验证器。`simple_chan` 的数据类型是 `int`。

它们的定义如下一个代码片段所示：

```
ZBUS_CHAN_DEFINE(version_chan,       /* 名称 */
struct version_msg, /* 消息类型 */
NULL,                        /* 验证器 */
NULL,                        /* 用户数据 */
ZBUS_OBSERVERS_EMPTY, /* 观察者 */
ZBUS_MSG_INIT(.major = 0, .minor = 1,
.build = 2) /* 初始值 major 0, minor 1, build 2 */
);
ZBUS_CHAN_DEFINE(acc_data_chan,  /* 名称 */
struct acc_msg, /* 消息类型 */
NULL,               /* 验证器 */
NULL,               /* 用户数据 */
ZBUS_OBSERVERS(foo_lis, bar_sub),     /* 观察者 */
ZBUS_MSG_INIT(.x = 0, .y = 0, .z = 0) /* 初始值 */
);
ZBUS_CHAN_DEFINE(simple_chan, /* 名称 */
int,         /* 消息类型 */
simple_chan_validator, /* 验证器 */
NULL,            /* 用户数据 */
ZBUS_OBSERVERS_EMPTY,  /* 观察者 */
0            /* 初始值为 0 */
);
```

在此示例中，`version_chan` 和 `simple_chan` 没有观察者，而 `acc_data_chan` 有两个观察者，分别名为 `foo_lis`（一个监听器）和 `bar_sub`（一个订阅者）。

`simple_chan` 的验证器非常简单，其目的是演示如何设置和使用验证器。以下是其代码：

```
static bool simple_chan_validator(const void *msg, size_t msg_size) {
ARG_UNUSED (msg_size);
const int *simple = msg;
if ((*simple >= 0) && (*simple < 10)) {
return true;
}
return false;
}
```

注意使用了 `ARG_UNUSED` 宏来抑制编译器警告。

监听器回调函数简单地提取一些消息数据并记录，如下一个代码片段所示：

```
static void listener_callback_example(const struct zbus_channel *chan) {
const struct acc_msg *acc = zbus_chan_const_msg(chan);
LOG_INF("From listener -> Acc x=%d, y=%d, z=%d", acc->x, acc->y, acc->z);
}
```

`foo_lis` 和 `bar_sub` 的定义如下所示：

```
ZBUS_LISTENER_DEFINE (foo_lis, listener_callback_example);
ZBUS_SUBSCRIBER_DEFINE (bar_sub, 4);
```

可以按照此示例代码片段所示设置一个订阅者任务和运行该任务的线程：

```
static void subscriber_task(void) {
const struct zbus_channel *chan;
while (!zbus_sub_wait(&bar_sub, &chan, K_FOREVER)) {
struct acc_msg acc;
if (&acc_data_chan == chan) {
zbus_chan_read(&acc_data_chan, &acc, K_MSEC(500));
LOG_INF("From subscriber -> Acc x=%d, y=%d, z=%d", acc.x, acc.y, acc.z);
}
}
}
K_THREAD_DEFINE (subscriber_task_id, CONFIG_MAIN_STACK_SIZE, \       subscriber_task, NULL, NULL, NULL, 3, 0, 0);
```

订阅者运行一个无限循环，在每次循环迭代中调用阻塞的 `zbus_sub_wait`，并且仅在 `zbus_sub_wait` 返回错误码时才退出循环。在循环体中，通过调用 `zbus_chan_read` 获取消息数据，然后根据应用需求处理数据并执行相应操作。在此示例中，提取的数据仅输出到日志记录器。

线程本身是使用 `K_THREAD_DEFINE` 宏定义的。

该示例包含几个迭代器函数：一个通道迭代器和一个数据迭代器。

以下是 `print_channel_data_iterator()` 函数的代码：

```
static bool print_channel_data_iterator(const struct zbus_channel *chan, void *user_data) {
int *count = user_data;
LOG_INF("%d - Channel %s:", *count, zbus_chan_name(chan));
LOG_INF("      Message size: %d", zbus_chan_msg_size(chan));
LOG_INF("      Observers:");
++(*count);
struct zbus_channel_observation *observation;
for (int16_t i = chan->data->observers_start_idx,
limit = chan->data->observers_end_idx; i obs->name);
}
struct zbus_observer_node *obs_nd, *tmp;
SYS_SLIST_FOR_EACH_CONTAINER_SAFE (&chan->data->observers, \
obs_nd,tmp, node) {
LOG_INF("      - %s", obs_nd->obs->name);
}
return true;
}
```

此函数打印通道的信息，从名称和消息大小开始，接着是字符串 `"Observers:"`，然后是计数值（后递增），最后是观察该通道的观察者。for 循环执行数组遍历。`SYS_SLIST_FOR_EACH_CONTAINER_SAFE` 用于 ZBus 观察者。

观察者数据迭代器函数如下所示：

```
static bool print_observer_data_iterator(const struct zbus_observer *obs, void *user_data) {
int *count = user_data;
LOG_INF("%d - %s %s", *count,
obs->type == ZBUS_OBSERVER_LISTENER_TYPE ? "Listener" : "Subscriber",
zbus_obs_name(obs));
++(*count);
return true;
}
```

此函数统计观察者的数量，并打印观察者类型（监听器或订阅者）和观察者名称的信息。

应用的 `main()` 函数代码如下：

```
int main(void) {
int err, value;
struct acc_msg acc1 = {.x = 1, .y = 1, .z = 1};
const struct version_msg *v = zbus_chan_const_msg (&version_chan);
LOG_INF("Sensor sample started raw reading, version %u.%u-%u!", v->major, v->minor, v->build);
int count = 0;
LOG_INF("Channel list:");
zbus_iterate_over_channels_with_user_data (print_channel_data_iterator, &count);
count = 0;
LOG_INF("Observers list:");
zbus_iterate_over_observers_with_user_data(print_observer_data_iterator, &count);
zbus_chan_pub(&acc_data_chan, &acc1, K_SECONDS(1));
k_msleep(1000);
acc1.x = 2;
acc1.y = 2;
acc1.z = 2;
zbus_chan_pub(&acc_data_chan, &(acc1), K_SECONDS(1));
value = 5;
err = zbus_chan_pub(&simple_chan, &value, K_MSEC(200));
if (err == 0) {
LOG_INF("Pub a valid value to a channel with validator successfully.");
}
value = 15;
err = zbus_chan_pub(&simple_chan, &value, K_MSEC(200));
if (err == -ENOMSG) {
LOG_INF("Pub an invalid value to a channel validator successfully.");
}
return 0;
}
```

该应用初始化了一个 `struct acc_msg` 类型的变量 `acc1`。

它还初始化了一个指向版本通道中版本信息的常量指针：

```
const struct version_msg *v = zbus_chan_const_msg (&version_chan);
```

并将详细信息输出到日志记录器：

```
LOG_INF("Sensor sample started raw reading, version %u.%u-%u!",
v->major, v->minor, v->build);
```



通过使用相应的迭代器 `print_channel_data_iterator` 和 `print_observer_data_iterator`，可以获取通道和观察者的信息。

随后，两组（模拟）加速度计读数被发布到加速度计通道 `acc_data_chan` 上。

接着，通过尝试向 `simple_chan` 通道发布一个有效整数值和一个无效整数值，来检查该通道上验证器方法的正确性。

使用 `LOG_INF` 输出到串行终端的结果如下：

I: SI: Sensor sample started raw reading, version 0.1-2!

```
I: Channel list:
I: 0 - Channel acc_data_chan:
I:       Message size: 12
I:       Observers:
I:       - foo_lis
I:       - bar_sub
I: 1 - Channel simple_chan:
I:       Message size: 4
I:       Observers:
I: 2 - Channel version_chan:
I:       Message size: 4
I:       Observers:
I: Observers list:
I: 0 - Subscriber bar_sub
I: 1 - Listener foo_lis
I: From listener -> Acc x=1, y=1, z=1
I: From subscriber -> Acc x=1, y=1, z=1
I: From listener -> Acc x=2, y=2, z=2
I: From subscriber -> Acc x=2, y=2, z=2
I: Pub a valid value to a channel with validator successfully.
I: Pub an invalid value to a channel with validator successfully.
```

## Zephyr 总线工作队列示例

由于 ZBus 操作无法直接在中断服务例程（ISR）中使用，ISR 必须通过某种第二阶段的延迟处理来在 ZBus 上发布信息。一种有效的方法是将此工作委托给工作队列，而工作队列示例演示了如何实现这一点。

该示例可以在 Zephyr 或 Nordic 仓库的 `zephyr/samples/subsys/zbus/work_queue` 路径下找到。

除了演示通过将 ZBus 工作推送到系统工作队列来进行调度外，本示例还演示了如何使用监听器回调来快速响应 ZBus 事件，以及如何使用订阅者线程来检索发布在 ZBus 上的消息。

本示例中的消息结构（定义在 `message.h` 中）如下所示：

```
struct version_msg {
uint8_t major;
uint8_t minor;
uint16_t build;
};
struct sensor_msg {
uint32_t temp;
uint32_t press;
uint32_t humidity;
};
```

一个结构用于发布版本信息消息，另一个用于发布传感器读数消息。

传感器读数在一个外设线程中模拟，该线程的函数代码在 `sensors.c` 中给出，并在编译时使用 `K_THREAD_DEFINE` 创建。

```
// sensors.c
#include 
#include 
LOG_MODULE_DECLARE(zbus, CONFIG_ZBUS_LOG_LEVEL);
ZBUS_CHAN_DECLARE(sensor_data_chan);
void peripheral_thread (void) {
struct sensor_msg sm = {0};
while (1) {
LOG_DBG("Sending sensor data...");
sm.press += 1;
sm.temp += 10;
sm.humidity += 100;
zbus_chan_pub(&sensor_data_chan, &sm, K_MSEC(250));
k_msleep(500);
}
}
K_THREAD_DEFINE (peripheral_thread_id, 1024, peripheral_thread, NULL, NULL, NULL, 5, 0, 0);
```

在此示例中，模拟的压力、温度和湿度传感器读数每 500 毫秒发布一次。

该示例使用了两个 ZBus 通道：`version_chan` 和 `sensor_data_chan`，定义如下一个代码片段所示：

```
#include 
#include 
#include 
#include 
#include 
LOG_MODULE_DECLARE(zbus, CONFIG_ZBUS_LOG_LEVEL);
ZBUS_CHAN_DEFINE (version_chan,         /* 名称 */
struct version_msg, /* 消息类型 */
NULL,               /* 验证器 */
NULL,               /* 用户数据 */
ZBUS_OBSERVERS_EMPTY, /* 观察者 */
ZBUS_MSG_INIT(.major = 0, .minor = 1,
.build = 1023) /* 初始值 major 0, minor 1, build 1023 */
);
ZBUS_CHAN_DEFINE(sensor_data_chan,  /* 名称 */
struct sensor_msg, /* 消息类型 */
NULL, /* 验证器 */
NULL, /* 用户数据 */
ZBUS_OBSERVERS(fast_handler1_lis, fast_handler2_lis, fast_handler3_lis,
delay_handler1_lis, delay_handler2_lis, delay_handler3_lis,
thread_handler1_sub, thread_handler2_sub,
thread_handler3_sub), /* 观察者 */
ZBUS_MSG_INIT(0)              /* 初始值 {0} */
);
```

版本数据通道没有观察者，而传感器数据通道有多种观察者，包括监听器和订阅者。监听器回调演示了处理消息的各种方式，而各种订阅者则展示了实现订阅者行为的不同方法。

三个快速处理器的回调代码基本相同；它们都使用 `LOG_INF` 打印日志信息。

以下代码片段是 `fast_handler1_lis` 监听器的代码，并展示了该监听器是如何定义的：

```
static void fh1_cb(const struct zbus_channel *chan) {
const struct sensor_msg *msg = zbus_chan_const_msg(chan);
LOG_INF("Sensor msg processed by CALLBACK fh1: temp = %u, press = %u, humidity = %u”, msg->temp, msg->press, msg->humidity);
}
ZBUS_LISTENER_DEFINE (fast_handler1_lis, fh1_cb) ;
```

三个“延迟”处理器将工作提交到系统工作队列，并且都运行基本相同的代码。

以下代码片段是 `delay_handler1_lis` 监听器的代码，并展示了该监听器是如何定义的，以及工作队列和通道回调是如何设置的：

```
struct sensor_wq_info {
struct k_work work;
const struct zbus_channel *chan;
uint8_t handle;
};
static struct sensor_wq_info wq_handler1 = {.handle = 1};
static void wq_dh_cb(struct k_work *item) {
struct sensor_msg msg;
struct sensor_wq_info *sens = CONTAINER_OF (item, struct sensor_wq_info, work);
zbus_chan_read(sens->chan, &msg, K_MSEC(200));
LOG_INF("Sensor msg processed by WORK QUEUE handler dh%u: temp = %u,
press = %u, humidity = %u",
sens->handle, msg.temp, msg.press, msg.humidity);
}
static void dh1_cb (const struct zbus_channel *chan) {
wq_handler1.chan = chan;
k_work_submit(&wq_handler1.work);
}
ZBUS_LISTENER_DEFINE(delay_handler1_lis, dh1_cb);
```

三个订阅者观察者及其关联的线程也基本相同，以下代码片段展示了其中一个订阅者是如何设置的：

```
ZBUS_SUBSCRIBER_DEFINE (thread_handler1_sub, 4);
static void thread_handler1_task(void) {
const struct zbus_channel *chan;
while (!zbus_sub_wait(&thread_handler1_sub, &chan, K_FOREVER)) {
struct sensor_msg msg;
zbus_chan_read(chan, &msg, K_MSEC(200));
LOG_INF("Sensor msg processed by THREAD handler 1: temp = %u, "
"press = %u, humidity = %u",
msg.temp, msg.press, msg.humidity);
}
}
K_THREAD_DEFINE (thread_handler1_id, 1024, thread_handler1_task, NULL, NULL, NULL, 3, 0, 0);
```

每个订阅者任务的线程都在编译时使用 `K_THREAD_DEFINE` 创建。

此处展示的 `main()` 代码相当简单：

```
int main(void) {
k_work_init(&wq_handler1.work, wq_dh_cb);
k_work_init(&wq_handler2.work, wq_dh_cb);
k_work_init(&wq_handler3.work, wq_dh_cb);
struct version_msg *v = zbus_chan_msg(&version_chan);
LOG_DBG("Sensor sample started, version %u.%u-%u!",
v->major, v->minor, v->build);
return 0;
}
```

它只是设置了工作队列，然后从版本通道检索版本信息，并使用 `LOG_DBG` 将其打印出来。

当此应用程序运行时，输出到连接的串行终端的内容将类似于以下内容：



```
*** Booting Zephyr OS build v3.3.99-ncs1-1 ***
I: Sensor msg processed by CALLBACK fh1: temp = 10, press = 1, humidity = 100
I: Sensor msg processed by CALLBACK fh2: temp = 10, press = 1, humidity = 100
I: Sensor msg processed by CALLBACK fh3: temp = 10, press = 1, humidity = 100
I: Sensor msg processed by WORK QUEUE handler dh1: temp = 10, press = 1, humidity = 100
I: Sensor msg processed by WORK QUEUE handler dh2: temp = 10, press = 1, humidity = 100
I: Sensor msg processed by WORK QUEUE handler dh3: temp = 10, press = 1, humidity = 100
I: Sensor msg processed by THREAD handler 1: temp = 10, press = 1, humidity = 100
I: Sensor msg processed by THREAD handler 2: temp = 10, press = 1, humidity = 100
I: Sensor msg processed by THREAD handler 3: temp = 10, press = 1, humidity = 100
I: Sensor msg processed by CALLBACK fh1: temp = 20, press = 2, humidity = 200
I: Sensor msg processed by CALLBACK fh2: temp = 20, press = 2, humidity = 200
I: Sensor msg processed by CALLBACK fh3: temp = 20, press = 2, humidity = 200
I: Sensor msg processed by WORK QUEUE handler dh1: temp = 20, press = 2, humidity = 200
I: Sensor msg processed by WORK QUEUE handler dh2: temp = 20, press = 2, humidity = 200
I: Sensor msg processed by WORK QUEUE handler dh3: temp = 20, press = 2, humidity = 200
I: Sensor msg processed by THREAD handler 1: temp = 20, press = 2, humidity = 200
I: Sensor msg processed by THREAD handler 2: temp = 20, press = 2, humidity = 200
I: Sensor msg processed by THREAD handler 3: temp = 20, press = 2, humidity = 200
I: Sensor msg processed by CALLBACK fh1: temp = 30, press = 3, humidity = 300
I: Sensor msg processed by CALLBACK fh2: temp = 30, press = 3, humidity = 300
I: Sensor msg processed by CALLBACK fh3: temp = 30, press = 3, humidity = 300
I: Sensor msg processed by WORK QUEUE handler dh1: temp = 30, press = 3, humidity = 300
I: Sensor msg processed by WORK QUEUE handler dh2: temp = 30, press = 3, humidity = 300
I: Sensor msg processed by WORK QUEUE handler dh3: temp = 30, press = 3, humidity = 300
I: Sensor msg processed by THREAD handler 1: temp = 30, press = 3, humidity = 300
I: Sensor msg processed by THREAD handler 2: temp = 30, press = 3, humidity = 300
I: Sensor msg processed by THREAD handler 3: temp = 30, press = 3, humidity = 300
I: Sensor msg processed by CALLBACK fh1: temp = 40, press = 4, humidity = 400
I: Sensor msg processed by CALLBACK fh2: temp = 40, press = 4, humidity = 400
I: Sensor msg processed by CALLBACK fh3: temp = 40, press = 4, humidity = 400
I: Sensor msg processed by WORK QUEUE handler dh1: temp = 40, press = 4, humidity = 400
I: Sensor msg processed by WORK QUEUE handler dh2: temp = 40, press = 4, humidity = 400
I: Sensor msg processed by WORK QUEUE handler dh3: temp = 40, press = 4, humidity = 400
```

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

数据帧数据包包含实际数据，是唯一会从无线网络转发到有线网络的数据包。数据帧类型包括数据帧和空功能帧。

Wi-Fi 层头部比相应的有线以太网层头部更复杂。它提供诸如信道、数据速率和信号强度等信息。

*   信道（频率）是必需的，因为无线 LAN 可能支持 3 到 25 个不同的信道。
*   数据速率信息，关于正在使用的数据速率。
*   信号强度 `–` 指示以 dBm 为单位的功率电平。它是预期信号质量的度量。



## 接入点

接入点可以看作一座桥梁，用于桥接客户端（移动站）与可访问网络上的其他设备之间的流量。在移动站能够通过接入点发送流量之前，它必须建立一个关联，使其进入适当的连接状态 [4]。

## 发现接入点

扫描附近的接入点可以采用被动或主动两种方式。

在主动方式中，搜索设备将其无线电依次调谐到每个支持的频道，发送一个探测请求帧，并等待大约 20`–`40 毫秒以收集该频道上接入点的探测响应帧，然后移动到下一个频道。

在被动扫描中，搜索设备依次调谐到每个频道，并等待一个典型的信标间隔（约 100 毫秒）以收集信标。被动扫描比主动扫描慢。

## 认证与关联

三种 802.11 连接状态如下：

*   未认证且未关联
*   已认证但未关联
*   已认证且已关联

为了实现桥接，移动站必须处于已认证且已关联的状态。认证涉及移动站与接入点交换一系列 802.11 管理帧。

交换序列如下图所示：

![](img/600499_1_En_12_Fig1_HTML.jpg)

移动站与接入点之间交换序列的示意图。依次为：探测请求、探测响应、开放认证序列 1、开放认证序列 2、关联请求、关联响应和数据。

图 12-1

认证与关联序列图

1.  移动站发送探测请求以发现其附近的 802.11 网络。探测请求会通告移动站支持的数据速率和 802.11 能力，例如 802.11ac。由于探测请求是从移动站发送到目标二层地址，其 BSSID（接入点无线电卡的 48 位 MAC 地址）为 ff:ff:ff:ff:ff:ff，因此所有接收到它的接入点都会响应。

2.  接收到探测请求的接入点会检查移动站是否至少有一个共同支持的数据速率。如果发现存在共同速率，则会发送一个探测响应，通告 SSID（无线网络名称）、支持的数据速率、所需的加密类型以及接入点的其他 802.11 能力。

移动站从其接收到的探测响应中选择兼容的网络。兼容性可能会考虑加密类型。当发现一个兼容的可连接网络时，移动站将尝试与该兼容的接入点进行低层 802.11 认证。初始的 802.11 认证使用开放的认证帧，并且几乎总是会成功。

3.  移动站向接入点发送一个低层 802.11 认证帧，将认证设置为开放，序列设置为 0x0001。

4.  接入点接收认证帧，并向移动站响应一个设置为开放的认证帧，指示序列为 0x0002。

如果接入点从尚未认证的移动站接收到除认证帧或探测请求之外的任何帧，它将响应一个解除认证帧，将移动站置于未认证且未关联的状态。该站点将需要从低层认证步骤重新开始关联过程。此时，移动站已认证但尚未关联。

某些 802.11 能力允许移动站对多个接入点进行低层认证，这可以加快在接入点之间移动时的关联过程。尽管移动站可能已对多个接入点进行了 802.11 认证，但它一次只能主动关联并通过单个接入点传输数据。

5.  一旦移动站确定它想要关联到哪个接入点，它将向该接入点发送一个关联请求。关联请求包含所需的加密类型（如果需要）以及其他兼容的 802.11 能力。

一旦接入点从已认证但尚未关联的移动站接收到一个帧，它将响应一个解除关联帧，将移动站置于已认证但未关联的状态。

6.  如果关联请求中的元素与接入点的能力匹配，接入点将为移动站创建一个关联 ID，并响应一个关联响应成功消息，授予移动站网络访问权限。

7.  现在，移动站已成功关联到接入点，数据传输可以开始。

如果在无线网络上需要 WPA/WPA2/WPA3 或 802.1X 认证，则在 802.11 关联完成后，必须进行动态密钥生成和认证，移动站才能发送数据。

## Zephyr RTOS 与 Wi-Fi 应用开发

Zephyr RTOS 框架包含对 Wi-Fi 的支持，通常通过支持各种扩展板和开发板来实现。兼容 Arduino 的扩展板示例包括 Inventek es-WIFI Shield、Adafruit WINC1500 WiFi Shield 以及基于 ESP32 处理器的 MikroElektronika WIFI and BLE Shield。Zephyr 还支持各种带有片上 Wi-Fi 的 ESP32 处理器的 ESP32 开发板，例如 Olimex ESP32 EVB。

由于本书大量使用了 Nordic Semiconductor 的 nRF 开发板，本章使用的主板将是 nRF7002 DK，它集成了 Nordic 的 nRF7002 作为 Wi-Fi 6 配套 IC [8, 9]。nRF7002 DK 使用 nRF5340 多协议系统级芯片 (SoC) 作为 nRF7002 的主机处理器。nRF7002 Wi-Fi 配套 IC 设计为高能效，支持 2.4 GHz 和 5 GHz 双频 Wi-Fi、Wi-Fi 6 站点 (STA)、符合 802.11a/b/g/n/ac/ax 标准以及 OFDMA（正交频分多址接入）（包括下行链路和上行链路）、Wi-Fi BLE 共存接口、波束成形和目标唤醒时间。它还支持 WPA3。

![](img/600499_1_En_12_Fig2_HTML.jpg)

nRF7002 DK 开发板的照片。它包括电源按钮、复位按钮、端口、电池、天线、电源、NFC、USB、LED 和多个引脚。

图 12-2

nRF7002 DK 开发板俯视图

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

```
#include 
LOG_MODULE_REGISTER(scan, CONFIG_LOG_DEFAULT_LEVEL);
#include 
#if defined(CLOCK_FEATURE_HFCLK_DIVIDE_PRESENT) || NRF_CLOCK_HAS_HFCLK192M
#include 
#endif
#include 
#include 
#include 
#include 
#include 
#include 
#include 
#include 
#include 
#include 
#include 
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

```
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

```
static struct net_mgmt_event_callback wifi_shell_mgmt_cb;
```

该结构体定义在 `zephyr/include/zephyr/net/net_mgmt.h` 中，由网络管理代码内部使用。其组成部分（其中一些是联合体）如下：

```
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

```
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

应用代码包含几个用于处理原始扫描结果的辅助工具函数，例如处理频率信息的函数，比如 `wifi_freq_to_channel`、`wifi_frequency_to_band`，以及下面展示的 `handle_raw_scan_result`，以演示所使用的技术。

```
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
if ((frequency  >= 2401) && (frequency = 5170) && (frequency info;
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
for (i = 0; i data + i));
}
}
printk("\n");
}
```

工具函数 `handle_wifi_scan_done` 打印扫描完成信息，并释放与扫描操作关联的信号量。

```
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

Wi-Fi 管理事件处理程序负责根据所涉及的管理事件调用相应的结果处理程序。它使用一个简单的 switch 语句，如下所示：

```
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

函数 `wifi_scan` 驱动实际的扫描过程，并在与 `main()` 函数关联的线程中无限循环运行。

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
LOG_ERR("Incorrect value(s) in
CONFIG_WIFI_SCAN_BANDS_LIST: %s",
CONFIG_WIFI_SCAN_BANDS_LIST);
free(buf);
return -ENOEXEC;
}
free(buf);
}
if (sizeof(CONFIG_WIFI_SCAN_CHAN_LIST) - 1) {
if (wifi_utils_parse_scan_chan(CONFIG_WIFI_SCAN_CHAN_LIST,
params.chan)) {
LOG_ERR("Incorrect value(s) in
CONFIG_WIFI_SCAN_CHAN_LIST: %s",
CONFIG_WIFI_SCAN_CHAN_LIST);
return -ENOEXEC;
}
}
if (net_mgmt(NET_REQUEST_WIFI_SCAN, iface, &params,
sizeof(struct wifi_scan_params))) {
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
net_mgmt(NET_REQUEST_WIFI_SCAN, iface, &params,
sizeof(struct wifi_scan_params))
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
net_mgmt_init_event_callback(&wifi_shell_mgmt_cb,
wifi_mgmt_event_handler, WIFI_SHELL_MGMT_EVENTS);
net_mgmt_add_event_callback(&wifi_shell_mgmt_cb);
#if defined(CLOCK_FEATURE_HFCLK_DIVIDE_PRESENT) || NRF_CLOCK_HAS_HFCLK192M
nrfx_clock_divider_set(NRF_CLOCK_DOMAIN_HFCLK,
NRF_CLOCK_HFCLK_DIV_1);
#endif
k_sleep(K_SECONDS(1));
printk("Starting %s with CPU frequency: %d MHz\n",
CONFIG_BOARD, SystemCoreClock / MHZ(1));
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
ret = net_bytes_from_str(params.mac_address.addr,
sizeof(CONFIG_WIFI_MAC_ADDRESS),
CONFIG_WIFI_MAC_ADDRESS);
if (ret) {
LOG_ERR("解析 MAC 地址失败: %s (%d)", CONFIG_WIFI_MAC_ADDRESS, ret);
return ret;
}
net_mgmt(NET_REQUEST_ETHERNET_SET_MAC_ADDRESS, iface,
&params, sizeof(params));
ret = net_if_up(iface);
if (ret) {
LOG_ERR("无法启动接口 (%d)", ret);
return ret;
}
LOG_INF("OTP 未编程，使用本地 MAC: %s",
net_sprint_ll_addr(
net_if_get_link_addr(iface)->addr,
net_if_get_link_addr(iface)->len));
}
while (1) {
wifi_scan();
k_sleep(K_SECONDS(CONFIG_WIFI_SCAN_INTERVAL_S));
}
return 0;
}
```

当选择基本扫描选项时，输出应类似于以下内容：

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
