# 11. 理解并在应用开发中使用 Zephyr ZBus

## Zephyr ZBus

ZBus 与 Linux 系统中使用的 DBus 有许多共同的概念。DBus 关注的是运行在不同虚拟内存空间中的进程之间的通信，而 ZBus 关注的是 Zephyr RTOS 线程之间的通信。

ZBus 的底层模式是观察者模式，其中一个线程可以向所有对接收此类消息感兴趣的观察者广播消息。ZBus 也可用于多对多的通信目的。ZBus 支持的通信模式是发布/订阅和消息传递。基于 ZBus 的通信利用共享内存，本质上可以是同步或异步的。

ZBus 的基本抽象是通道。Zephyr 线程向通道发布消息并从通道读取消息。线程也可以观察通道，并在通道被修改时从总线接收通知。

ZBus 架构的概念性说明如图 11-1 所示。

![](img/600499_1_En_11_Fig1_HTML.jpg)

图 11-1 ZBus 架构的概念性概览

使用 ZBus 的应用逻辑与硬件无关。应用程序线程通过此总线与其他线程通信。通过 ZBus 相互通信的线程无需了解彼此的细节。从这个意义上说，线程之间是解耦的。

## ZBus 架构

ZBus 的架构如下图所示，包含以下组成部分：

*   一组通道，每个通道具有唯一的标识符和控制元数据信息

*   一个虚拟分布式事件分发器（VDED），提供向观察者发送通知的总线逻辑

*   线程（订阅者线程）和回调（监听者线程），负责从总线发布、读取和接收通知

如图 11-2 所示。

![](img/600499_1_En_11_Fig2_HTML.jpg)

图 11-2 ZBus 架构示意图

可在通道上执行的 ZBus 操作包括发布、读取和订阅。

发布和读取不能在 ISR（中断服务例程）上下文中使用，因为底层操作可能会阻塞。这是因为发布和复制涉及互斥锁步骤，随后是对共享内存区域进行内存拷贝。

ZBus 观察者的注册可以是静态的，也可以是动态的。静态观察者注册在编译时定义，且无法移除。但可以通过调用 `zbus_obs_set_enable()` 方法来抑制它。动态观察者注册可以根据需要在运行时添加和移除。

Zephyr 文档提供了一个在基于传感器的应用中使用 ZBus 的典型示例。该示例的场景如图 11-3 所示。

![](img/600499_1_En_11_Fig3_HTML.jpg)

图 11-3 ZBus 使用场景示例

在此场景中，当定时器被触发时，它会将一个动作推送到工作队列，该工作队列随后向“启动触发”通道发布消息。这是让中断处理程序向 ZBus 发送内容的标准方式。订阅了“启动触发”通道的传感器线程在收到通知后，将开始检索传感器数据。事件分发器将执行闪烁回调，因为它监听了“启动触发”通道。一旦传感器数据准备就绪，传感器线程会将其发布到“传感器数据”通道。

核心线程是“传感器数据”通道的订阅者，它检索并处理通过 ZBus 发送的传感器数据，并将其存储在内部采样缓冲区中。此过程重复进行，直到采样缓冲区变满。此时，核心线程聚合存储的采样信息，进行打包，并将其发布到“有效载荷”通道。LoRa 线程作为“有效载荷”通道的订阅者，接收此消息并进行传输。传输完成后，LoRa 线程会发布一个合适的事件，因为此回调是“传输完成”通道上的监听者。

ZBus 的强大之处在于其使用的灵活性。例如，代码可以修改为使用按键中断，而不是使用定时器中断来触发所描述的事件序列。将传输介质从 LoRa 更改为低功耗蓝牙（BLE）只需要将 LoRa 线程替换为类似的 BLE 线程即可。

## ZBus 与代码可重用性

假设某个模块具有一组定义良好的行为，并且仅使用 ZBus 通道而非硬件通道。这样的模块可以很容易地在其他应用中重用。如果新应用实现了该模块工作所需的接口（通道集），那么该新应用就可以与该模块协同工作。

## ZBus 的局限性

ZBus 更适合解决某些问题，而非所有问题，因此了解 ZBus 的局限性非常重要。例如，ZBus 基准测试将揭示 ZBus 不适合用于在线程之间高速传输（每秒兆比特或更高）字节流。该特定需求可能更适合使用 Pipe 内核对象来满足。需要考虑的局限性包括消息传递保证和消息传递顺序保证。

## ZBus 消息传递保证与消息传递速率

尽管 ZBus 始终会将消息传递给监听者，但对于订阅者而言却未必如此。这是因为订阅者会收到一个通知，而消息的读取将取决于订阅者的实现方式。

可用于提高传递速率的启发式方法包括：

*   使监听者快速运行，并在必要时通过将耗时较长的处理任务提交到工作队列来卸载这些任务

*   为生产者线程分配高优先级以避免丢失

*   确保有足够的 CPU 资源供观察者及时消费生成的数据

*   考虑使用消息队列或管道来快速传输字节流

## ZBus 消息传递顺序保证

监听者作为同步观察者，其通知和消息消费顺序将遵循通道定义顺序。另一方面，订阅者表现为异步行为，尽管它们会按照通道定义顺序接收通知，但会在下次运行时消费数据。因此，分配给订阅者的优先级将用于定义反应顺序。

在 ZBus 应用中，所有监听者（无论是静态还是动态）都会在任何订阅者收到消息通知之前，先收到该消息。传递顺序的规则是，从先到后依次为（SRLSRS）：

*   静态监听者，然后

*   运行时监听者，然后

*   静态订阅者，最后

*   运行时订阅者

## ZBus 编程实践

这涉及定义 ZBus 通道、ZBus 消息、必要的回调函数、订阅者和监听器。与大多数“Zephyr 相关事物”一样，实际细节需要掌握各种 ZBus 框架宏、数据结构和 ZBus API。本节将对这些内容进行概述。

消息由一些与应用相关的数据结构定义。

例如，用于加速度计传感器读取的数据结构可能如下所示：

```
struct acc_msg {
    int x;
    int y;
    int z;
};
```

ZBus 框架广泛使用宏，这有助于隐藏许多底层代码细节。`ZBUS_CHAN_DEFINE` 宏用于定义通道。

```
ZBUS_CHAN_DEFINE(_name, _type, _validator, _user_data, _observers, _init_val)
```

参数的含义如下：

*   `_name` – 通道的名称。

*   `_type` – 消息类型。必须是结构体或联合体。

*   `_validator` – 验证器函数。

*   `_user_data` – 指向用户数据的指针。

*   `_observers` – 观察者列表。顺序表示观察者的优先级。第一个优先级最高。

*   `_init_val` – 消息初始化。

以下代码片段说明了如何使用它：

```
ZBUS_CHAN_DEFINE(acc_chan,                               /* 名称 */
                struct acc_msg,                         /* 消息类型 */
                NULL,                                   /* 验证器 */
                NULL,                                   /* 用户数据 */
                ZBUS_OBSERVERS(my_listener, my_subscriber), /* 观察者 */
                ZBUS_MSG_INIT(.x = 0, .y = 0, .z = 0)  /* 初始值 {0} */
);
```

实际上，每个 ZBus 通道都关联有一个 `zbus_channel` 结构体，其中包含控制通道访问和使用所需的信息。

*   `name` – 通道名称

*   `message_size` – 通道消息的大小

*   `user_data` – 可用于扩展 ZBus 功能的数据，但使用此字段前必须先声明通道

*   `message` – 指向消息的引用，该引用指向存储消息的实际共享内存区域

*   `validator` – 指向消息验证器函数的函数指针，该函数将在实际发布消息之前执行验证

    *   无效消息将不会被发布。

    *   如果此字段为空，则每条消息都将被视为有效。

*   `mutex` – 指向访问控制互斥锁的指针，用于避免访问通道时的竞态条件

*   `observers` – 通道观察者列表，可以为空，也可以包含任意顺序混合的监听器和订阅者

# ZBus 通道

以下代码展示了 `zbus_channel` 结构体定义：

```
struct zbus_channel {
    const char *const name;
    void *const message;
    const size_t message_size;
    void *const user_data;
    bool (*const validator)(const void *msg, size_t msg_size);
    struct zbus_channel_data *const data;
};
```

## 监听器与订阅者

以下代码片段展示了如何实现回调：

```
void listener_callback_example (const struct zbus_channel *chan)
{
    const struct acc_msg *acc;
    if (&acc_chan == chan) {
        acc = zbus_chan_const_msg(chan);
        LOG_DBG("来自监听器 -> 加速度 x=%d, y=%d, z=%d", acc->x, acc->y, acc->z);
    }
}
```

在 `acc = zbus_chan_const_msg(chan);` 之后，`acc` 直接指向该消息。在前面的示例中，访问了消息数据结构中的字段，这里是 `acc->x`、`acc->y`、`acc->z`，然后将它们用作 `LOG_DBG` 的参数。

Zephyr 提供了以下用于定义监听器和订阅者的实用宏。

*   `ZBUS_LISTENER_DEFINE` 用于定义监听器。
*   `ZBUS_SUBSCRIBER_DEFINE` 用于定义订阅者。

### `ZBUS_SUBSCRIBER_DEFINE` 宏

`ZBUS_SUBSCRIBER_DEFINE(_name, _queue_size)` 定义并初始化一个订阅者。它通过初始化定义订阅者的 `struct zbus_observer` 实例，来定义一种订阅者类型的观察者以及订阅者将异步接收通知的消息队列。

*   `_name` 是订阅者名称。
*   `_queue_size` 是通知队列的大小。

### `ZBUS_LISTENER_DEFINE` 宏

`ZBUS_LISTENER_DEFINE(_name, _cb)` 定义并初始化一个监听器，通过初始化定义观察者的 `struct zbus_observer` 实例，提供监听器被通知时要使用的回调函数。

*   `_name` 是监听器的名称。
*   `_cb` 是回调函数。

### `struct zbus_observer` 结构体

`struct zbus_observer` 结构体的源代码包含大量 Doxygen 文档，可以通过定义 `DOXYGEN` 来有条件地包含这些文档。这些与条件包含 `#if defined(__DOXYGEN__)` 关联的文档代码，在后续的大多数代码片段中都被编辑掉了。

```
struct zbus_observer {
#if defined(CONFIG_ZBUS_OBSERVER_NAME)
    const char *const name;
#endif
    enum zbus_observer_type type;
    bool enabled;
    union {
        struct k_msgq *const queue;
        void (*const callback)(const struct zbus_channel *chan);
#if defined(CONFIG_ZBUS_MSG_SUBSCRIBER)
        struct k_fifo *const message_fifo;
#endif /* CONFIG_ZBUS_MSG_SUBSCRIBER */
    };
};
```

在此结构体中：

*   `name` 是观察者名称。
*   `enabled` 是启用标志，指示观察者是否正在接收通知。
*   `queue` 是观察者消息队列，实际上，它将观察者转变为订阅者。
*   `callback` 是指向观察者回调函数的函数指针。
*   `message_fifo` 是消息订阅者的 fifo。

该结构体的实际细节取决于预处理阶段的结果，并且将取决于是否已 `#define` 了 `CONFIG_ZBUS_OBSERVER_NAME` 和 `CONFIG_ZBUS_MSG_SUBSCRIBER`。

## 使用辅助宏

以下来自 Zephyr 文档的代码片段展示了如何使用这些辅助宏：

```
ZBUS_LISTENER_DEFINE(my_listener, listener_callback_example);
ZBUS_SUBSCRIBER_DEFINE(my_subscriber, 4);
void subscriber_task (void) {
    const struct zbus_channel *chan;
    while (!zbus_sub_wait(&my_subscriber, &chan, K_FOREVER)) {
        struct acc_msg acc = {0};
        if (&acc_chan == chan) {
            // 间接消息访问
            zbus_chan_read(&acc_chan, &acc, K_NO_WAIT);
            LOG_DBG("来自订阅者 -> 加速度 x=%d, y=%d, z=%d", acc.x, acc.y, acc.z);
        }
    }
}
```

## 订阅者任务

订阅者任务与一个必须适当定义的线程相关联，例如：

```
K_THREAD_DEFINE(subscriber_task_id, 512, subscriber_task, \
                NULL, NULL, NULL, 3, 0, 0);
```

订阅者任务使用 ZBus API 函数

```
int zbus_sub_wait(const struct zbus_observer *sub,
                  const struct zbus_channel **chan, k_timeout_t timeout)
```

来等待通道通知。参数是订阅者引用 (`sub`)、通道通知引用 (`chan`) 和一个超时时间，该超时时间可以是 `K_NO_WAIT`、`K_FOREVER` 或一个显式的超时值。

可能的返回值如下：

*   `0` – 已收到通知。
*   `-ENOMSG` – 未等待即返回。
*   `-EAGAIN` – 等待超时。
*   `-EINVAL` – 该观察者不是订阅者。
*   `-EFAULT` – 参数不正确，或函数上下文无效（例如，在 ISR 内部）。此函数仅在启用 `CONFIG_ZBUS_ASSERT_MOCK` 时返回此值。

## 硬通道与消息验证

硬通道是一种只允许发布有效消息的通道。这一要求通过提供验证器（Validator）函数来强制执行。以下 Zephyr 文档中的代码片段演示了如何实现一个仅发布移动值为 0 的消息的通道。

以下代码定义并初始化了一个硬通道及其依赖项。只有有效的消息才能发布到硬通道。之所以能做到这一点，是因为在通道的定义中传入了一个验证器函数。在此示例中，只有移动值为 0、1 或 -1 的消息才是有效的。

```
struct control_msg {
    int move;
};
bool control_validator(const void* msg, size_t msg_size) {
    const struct control_msg* cm = msg;
    bool is_valid = (cm->move == -1) || (cm->move == 0) || (cm->move == 1);
    return is_valid;
}
static int message_count = 0;
ZBUS_CHAN_DEFINE(control_chan,     /* 名称 */
                 struct control_msg,      /* 消息类型 */
                 control_validator,       /* 验证器 */
                 &message_count,          /* 用户数据 */
                 ZBUS_OBSERVERS_EMPTY,    /* 观察者 */
                 ZBUS_MSG_INIT(.move = 0) /* 初始值 {.move=0} */
);
```

## ZBus 功能及其用途概述

关键的 ZBus API 函数（操作）包括用于以下功能的函数：

*   向通道发布消息
*   从通道读取消息
*   强制通道通知
*   声明通道和观察者
*   遍历通道和观察者
*   声明和完成通道
*   运行时观察者注册

## 向通道发布消息和从通道读取消息

向通道发布消息使用函数 `zbus_chan_pub`：

```
int zbus_chan_pub (const struct zbus_channel *chan, const void *msg, k_timeout_t timeout)
```

从通道读取消息使用函数 `zbus_chan_read`：

```
int zbus_chan_read (const struct zbus_channel *chan, void *msg, k_timeout_t timeout)
```

对于这两个函数，`chan` 是通道引用，`timeout` 是一个超时值，可以是 `K_NO_WAIT`、`K_FOREVER` 或一个显式的超时值。

可能的返回值是成功时返回 0，或返回以下错误值之一。

# 错误代码

*   `-ENOMSG` – 未等待即返回。

*   `-EAGAIN` – 等待超时。

*   `-EINVAL` – 观察者不是订阅者。

*   `-EFAULT` – 参数不正确，或函数上下文无效（例如，在 ISR 内部）。仅当启用了 `CONFIG_ZBUS_ASSERT_MOCK` 时，该函数才会返回此值。

对于 `zbus_chan_pub`，参数 `msg` 是发布函数从中复制通道消息数据的引用；而对于 `zbus_chan_read`，参数 `msg` 是读取到的消息被复制到的目标位置的引用。

## 声明和完成通道

`zbus_channel` 结构体中的 `user_data` 指针可用于将元数据（额外信息）与 ZBus 通道关联起来。在多线程上下文中处理此元数据需要能够安全地访问这些数据。为此，提供了 API 函数 `zbus_chan_claim()` 和 `zbus_chan_finish()`。一旦通道被声明，与该通道关联的操作将不可用。要使操作再次可用，需要对该通道执行完成操作。

Zephyr 文档提供了一个示例片段，展示了在涉及统计通道交换消息次数的场景中，如何使用通道声明和完成。在此场景中，`user_data` 是一个 32 位整数。以下代码片段通常会是监听器代码的一部分：

```
if (!zbus_chan_claim(&acc_chan, K_MSEC(200))) {
    int *message_counting = (int *) zbus_chan_user_data(acc_chan);
    *message_counting += 1;
    zbus_chan_finish(&acc_chan);
}
```

由于声明和完成是可能阻塞的操作，因此不应在 ISR 中使用它们。

## 确保通知期间消息不会被更改

监听器可以直接访问接收到的通道消息，因为它们拥有该消息的互斥锁。为了在不更改消息的情况下访问消息，应使用 `zbus_chan_const_msg` 函数而不是 `zbus_chan_read`。这样做的原因是，作为参数传递给监听器函数的通道是一个指向该通道的常量指针，其意图是在通知过程中保持消息本身不变。

以下代码片段展示了这一点：

```c
void listener_callback_example(const struct zbus_channel *chan) {
    const struct acc_msg *acc;
    if (&acc_chan == chan) {
        acc = zbus_chan_const_msg(chan); // 使用此函数
        LOG_DBG("来自监听器 -> Acc x=%d, y=%d, z=%d", acc->x, acc->y, acc->z);
    }
}
```

## 遍历通道和观察者

由于 ZBus 的使用涉及多个通道和多个观察者，因此显然需要一种便捷的机制来遍历这些通道和观察者的集合。Zephyr 对此的解决方案是可迭代段（Iterable Sections）及其相关 API。

可迭代区域是一块内存，其中包含多个大小相同的数据结构，可以使用 `STRUCT_SECTION_FOREACH` 宏对其进行迭代。

设置可迭代段时，需要后台链接器处理。作为编译过程的一部分，必须指示链接器使用诸如 `ITERABLE_SECTION_RAM` 或 `ITERABLE_SECTION_ROM` 之类的链接器宏，将可迭代结构放置在连续的内存段中。可以使用 `zephyr_linker_sources()` CMake 函数之一声明自定义链接器片段，并提供相应的段标识符，即 RAM 结构使用 `DATA_SECTIONS`，基于 ROM 的结构使用 `SECTIONS`。

ZBus 子系统为通道和观察者提供了可迭代段的实现，并提供了支持的 API 函数，例如 `zbus_iterate_over_channels()`、`zbus_iterate_over_channels_with_user_data()`、`zbus_iterate_over_observers()` 和 `zbus_iterate_over_observers_with_user_data()`。这使得可以在所有已声明的通道上调用一个过程，该过程的参数类型为指向 `zbus_channel` 的指针。执行顺序按通道名称的字母顺序进行。

ZBus 为 `zbus_observer` 实现了类似的功能。

以下代码片段展示了遍历通道和观察者的典型实现模式。它涉及实现合适的“迭代器”函数，这些函数可用于在迭代过程中收集和提取信息，然后应用这些函数。

```c
static bool print_channel_data_iterator(const struct zbus_channel *chan, void *user_data) {
    int *count = user_data;
    LOG_INF("%d - 通道 %s:", *count, zbus_chan_name(chan));
    LOG_INF("      消息大小: %d", zbus_chan_msg_size(chan));
    LOG_INF("      观察者:");
    ++(*count);
    struct zbus_channel_observation *observation;
    for (int16_t i = *chan->observers_start_idx, limit = *chan->observers_end_idx;
         i < limit; ++i) {
        observation = &chan->observations[i];
        LOG_INF("      - %s", observation->obs->name);
    }
    struct zbus_observer_node *obs_nd, *tmp;
    SYS_SLIST_FOR_EACH_CONTAINER_SAFE(chan->observers, obs_nd, tmp, node) {
        LOG_INF("      - %s", obs_nd->obs->name);
    }
    return true;
}
static bool print_observer_data_iterator(const struct zbus_observer *obs, void *user_data) {
    int *count = user_data;
    LOG_INF("%d - %s %s", *count, obs->queue ? "订阅者" : "监听器",
            zbus_obs_name(obs));
    ++(*count);
    return true;
}
int main(void)  {
    int count = 0;
    LOG_INF("通道列表:");
    zbus_iterate_over_channels_with_user_data(print_channel_data_iterator, &count);
    count = 0;
    LOG_INF("观察者列表:");
    zbus_iterate_over_observers_with_user_data(print_observer_data_iterator, &count);
    return 0;
}
```

运行上述代码将产生如下输出：

```
D: 通道列表:
D: 0 - 通道 acc_chan:
D:       消息大小: 12
D:       观察者:
D:       - my_listener
D:       - my_subscriber
D: 1 - 通道 version_chan:
D:       消息大小: 4
D:       观察者:
D: 观察者列表:
D: 0 - 监听器 my_listener
D: 1 - 订阅者 my_subscriber
```

## 虚拟分布式事件分发器 (VDED) 概述

虚拟分布式事件分发器 (VDED) 实现了负责向观察者发送通知/消息的总线逻辑。VDED 逻辑在与发布动作相同的线程上下文中运行。由于它可能会阻塞，VDED 无法在中断服务例程 (ISR) 内运行，因此，ISR 只能使用某种延迟处理机制（例如工作队列）间接访问通道。

分发事件所涉及的 VDED 步骤序列遵循以下模式：

*   获取通道互斥锁。

*   通过直接的原始 `memcpy()` 接收要分发到通道的新消息。

*   执行监听器回调方法。

*   向每个消息订阅者发送一份消息副本，并按照它们在通道观察者列表中的相同顺序，将通道引用推送到每个订阅者的通知消息队列中。

*   监听器可以使用 `zbus_chan_const_msg()` 函数直接对常量消息引用执行非复制快速访问，因为通道仍处于锁定状态。

*   最后，发布函数解锁通道。

## VDED 执行场景演练

以下示例来自 Zephyr 文档，说明了一个基本的 VDED 执行场景。即使对于这样一个相对简单的场景，实现所有底层代码也需要大量的工作和代码测试。值得注意的是，Zephyr RTOS 代码在发布之前经过了相当严格的测试。

考虑一个由四个线程（按优先级升序排列：S1、MS2、MS1 和 T1（最高优先级））、两个监听器（L1 和 L2）以及单个通道 A 组成的场景。在此场景中，L1、L2、MS1、MS2 和 S1 观察通道 A。优先级顺序为 T1 > MS1 > MS2 > S1，其中 T1 具有最高优先级。

图 11-4 显示了上述状态。

![](img/600499_1_En_11_Fig4_HTML.jpg)

一个 Z 总线系统，通道 A 连接到各种组件。它包括来自 T1 和 S1 的输入以及到 L1 和 L2 的输出。该通道还与 MS1 和 MS2 交互。

图 11-4

示例虚拟分布式事件分发器 (VDED) 场景

假设通道 A 定义如下（出于说明目的）：

```c
ZBUS_CHAN_DEFINE(a_chan,                        /* 名称 */
struct a_msg,                               /* 消息类型 */
NULL,                                       /* 验证器 */
NULL,                                       /* 用户数据 */
ZBUS_OBSERVERS(L1, L2, MS1, MS2, S1),       /* 观察者 */
ZBUS_MSG_INIT(0)                            /* 初始值 {0} */
);
```

图 11-5 说明了此特定场景下的 VDED 执行。

![](img/600499_1_En_11_Fig5_HTML.jpg)

Z 总线系统中通道 A 的优先级与时间关系条形图。它描绘了 T1、MS1、MS2 和 S1 随时间推移的交互和优先级，并标记了从 a 到 o 的特定事件。

图 11-5

示例虚拟分布式事件分发器 (VDED) 场景时序

所涉及的步骤如下：

*   a `–` T1 启动，并在某个时刻向通道 A 发布消息。

*   b `–` 发布 (VDED) 过程开始。
    *   VDED 锁定通道 A 的互斥锁。

*   c `–` VDED 将 T1 消息复制到通道 A 消息中。

*   d, e `–` VDED 依次执行 L1 和 L2。
    *   在监听器内部，通常会调用 `zbus_chan_const_msg()` 函数，该函数直接访问通道 A 的消息，无需复制。

*   f, g `–` VDED 复制消息并依次发送给 MS1 和 MS2。
    *   这些线程在收到通知后立即变为就绪状态。

*   然而，由于它们的优先级低于 T1，因此它们进入挂起状态。

*   h `–` VDED 将通知消息推送到 S1 的队列中。
    *   该线程在收到通知后立即变为就绪状态。

*   然而，由于它无法访问此时仍处于锁定状态的通道，因此它进入挂起状态。

*   i `–` VDED 通过解锁通道 A 完成发布操作。
    *   MS1 离开挂起状态并开始执行。

*   j `–` MS1 完成执行。
    *   MS2 离开挂起状态并开始执行。

*   k `–` MS2 完成执行。
    *   S1 离开挂起状态并开始执行。

*   l, m, n `–` S1 离开挂起状态，因为通道 A 不再被锁定。
    *   S1 开始执行。

*   由于 S1 收到了来自通道 A 的通知，它执行一次通道读取（使用锁定、内存复制、解锁序列），然后继续执行。

*   o `–` S1 完成其工作负载。

在以下 VDED 执行场景中，优先级顺序现在变为 T1 < MS1 < MS2 < S1。

图 11-6 说明了此场景，其后给出了所涉及的步骤序列。

![](img/600499_1_En_11_Fig6_HTML.jpg)

Z 总线系统中通道 A 的优先级与时间关系条形图，显示了 S1、MS2、MS1 和 T1 随时间推移的不同交互和优先级顺序，事件标记为 a 到 l。

图 11-6

更改优先级后的示例虚拟分布式事件分发器 (VDED) 场景时序

*   a `–` T1 启动，并在某个时刻向通道 A 发布消息。

*   b `–` 发布 (VDED) 过程开始，VDED 锁定通道 A 的互斥锁。

*   c `–` VDED 将 T1 消息复制到通道 A 消息元素中。

*   d, e `–` VDED 按顺序执行监听器 L1 和 L2。
    *   通常，监听器调用 `zbus_chan_const_msg()` 直接访问消息，无需复制。

*   f `–` VDED 复制消息并将其发送给 MS1。
    *   MS1 抢占 T1 并开始工作。

*   当 MS1 完成后，T1 可以继续执行。

*   g `–` VDED 复制消息并将其发送给 MS2。
    *   MS2 抢占 T1 并开始工作。

*   之后 T1 可以执行。

*   h `–` VDED 将通知消息推送到 S1 的队列中。
    *   该线程在收到通知后变为就绪状态，但进入挂起状态，因为此时通道仍处于锁定状态。

*   此时，T1 线程的优先级被提升（互斥锁的优先级继承机制）到最高挂起线程（被通道 A 不可用阻塞的线程）的优先级。在这种情况下，它是 S1 的优先级。

*   这应该使得 T1 能够及时完成 VDED 执行，而不会被优先级低于相关线程的线程抢占。

*   i `–` VDED 通过解锁通道 A 完成发布。

*   j, k, l `–` S1 离开挂起状态，因为通道 A 未被锁定。

*   S1 现在可以运行并开始执行。
    *   由于它收到了来自通道 A 的通知，它将执行一次通道读取（使用锁定、内存复制、解锁序列），并继续执行以完成手头的工作。

## 解读一些精选的 Zephyr ZBus 示例

Zephyr 仓库包含多个示例，演示了在 Zephyr RTOS 应用程序中使用 ZBus 的各种方式。在文档中，这些示例的描述涉及在 QEMU 模拟器中运行代码。它们也可以使用 Renode 并在各种目标板上运行。

在本节中，探讨的 Zephyr 仓库 ZBus 示例是在 `nRF52840 DK` 板上运行的。

最后一节探讨了一个原型控制器应用程序，该应用程序涉及一个传感器、一个执行器和一个 Wi-Fi 网络控制器。它使用 `nRF70002 DK`，并展示了如何扩展或重构 Zephyr Wi-Fi 章节中的一些示例，以利用 ZBus 框架。

### Zephyr ZBus Hello World

此示例位于 `samples/subsys/zbus/hello_world`。

它涉及设置多个线程，并通过 ZBus 通道在它们之间建立通信。此示例的重要性在于它涵盖了大部分 ZBus API 功能，并且可以轻松地改编和修改以用于实际应用。

`prj.conf` 文件展示了典型 ZBus 应用所需的配置。具体如下：

```
CONFIG_LOG=y
CONFIG_LOG_MODE_MINIMAL=y
CONFIG_BOOT_BANNER=n
CONFIG_MAIN_THREAD_PRIORITY=5
CONFIG_ZBUS=y
CONFIG_ZBUS_LOG_LEVEL_INF=y
CONFIG_ZBUS_CHANNEL_NAME=y
CONFIG_ZBUS_OBSERVER_NAME=y
CONFIG_ZBUS_RUNTIME_OBSERVERS=y
```

`CMakeLists.txt` 文件相当简单：

```cmake
# SPDX-License-Identifier: Apache-2.0
cmake_minimum_required(VERSION 3.20.0)
find_package(Zephyr REQUIRED HINTS $ENV{ZEPHYR_BASE})
project(hello_world)
FILE(GLOB app_sources src/*.c)
target_sources(app PRIVATE ${app_sources})
```

该应用涉及两种消息，其结构如下面的代码片段所示，该片段还展示了需要包含的头文件和日志模块的声明。

```c
#include <zephyr/kernel.h>
#include <zephyr/drivers/sensor.h>
#include <zephyr/zbus/zbus.h>
#include <zephyr/logging/log.h>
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

## 通道定义

ZBUS_CHAN_DEFINE 宏用于定义通道。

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

## 验证器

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

## 观察者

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

## 订阅者任务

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

## 迭代器函数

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

此函数打印通道的信息，从名称和消息大小开始，接着是字符串 `"Observers:"`，然后是计数值（后递增），最后是观察该通道的观察者。`for` 循环执行数组遍历。`SYS_SLIST_FOR_EACH_CONTAINER_SAFE` 用于 ZBus 观察者。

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

## 主函数

应用的 `main()` 函数代码如下：

int main(void) {
int err, value;
struct acc_msg acc1 = {.x = 1, .y = 1, .z = 1};
const struct version_msg *v = zbus_chan_const_msg(&version_chan);
LOG_INF("Sensor sample started raw reading, version %u.%u-%u!", v->major, v->minor, v->build);
int count = 0;
LOG_INF("Channel list:");
zbus_iterate_over_channels_with_user_data(print_channel_data_iterator, &count);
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

该应用初始化了一个 `struct acc_msg` 类型的变量 `acc1`。
它还初始化了一个指向版本通道中版本信息的常量指针：
```c
const struct version_msg *v = zbus_chan_const_msg(&version_chan);
```
并将详细信息输出到日志记录器：
```c
LOG_INF("Sensor sample started raw reading, version %u.%u-%u!",
v->major, v->minor, v->build);
```
通过使用相应的迭代器 `print_channel_data_iterator` 和 `print_observer_data_iterator`，可以获取通道和观察者的信息。
随后，两组（模拟）加速度计读数被发布到加速度计通道 `acc_data_chan` 上。
接着，通过尝试向 `simple_chan` 通道发布一个有效整数值和一个无效整数值，来检查该通道上验证器方法的正确性。
使用 `LOG_INF` 输出到串行终端的结果如下：
```
I: SI: Sensor sample started raw reading, version 0.1-2!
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
```c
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
```c
// sensors.c
#include 
#include 
LOG_MODULE_DECLARE(zbus, CONFIG_ZBUS_LOG_LEVEL);
ZBUS_CHAN_DECLARE(sensor_data_chan);
void peripheral_thread(void) {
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
K_THREAD_DEFINE(peripheral_thread_id, 1024, peripheral_thread, NULL, NULL, NULL, 5, 0, 0);
```
在此示例中，模拟的压力、温度和湿度传感器读数每 500 毫秒发布一次。
该示例使用了两个 ZBus 通道：`version_chan` 和 `sensor_data_chan`，定义如下一个代码片段所示：

# Zbus中的通道定义

## 版本数据通道

```
#include <zephyr/kernel.h>
#include <zephyr/zbus/zbus.h>
#include <zephyr/logging/log.h>
#include <zephyr/sys/sys_heap.h>
LOG_MODULE_DECLARE(zbus, CONFIG_ZBUS_LOG_LEVEL);
ZBUS_CHAN_DEFINE (version_chan,         /* 名称 */
                  struct version_msg, /* 消息类型 */
                  NULL,               /* 验证器 */
                  NULL,               /* 用户数据 */
                  ZBUS_OBSERVERS_EMPTY, /* 观察者 */
                  ZBUS_MSG_INIT(.major = 0, .minor = 1,
                                .build = 1023) /* 初始值 major 0, minor 1, build 1023 */
);
```

版本数据通道没有观察者。

## 传感器数据通道

```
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

传感器数据通道有多种观察者，包括监听器和订阅者。监听器回调演示了处理消息的各种方式，而各种订阅者则展示了实现订阅者行为的不同方法。

### 快速处理器（监听器）

三个快速处理器的回调代码基本相同；它们都使用`LOG_INF`打印日志信息。

以下代码片段是`fast_handler1_lis`监听器的代码，并展示了该监听器是如何定义的：

```
static void fh1_cb(const struct zbus_channel *chan) {
    const struct sensor_msg *msg = zbus_chan_const_msg(chan);
    LOG_INF("Sensor msg processed by CALLBACK fh1: temp = %u, press = %u, humidity = %u", msg->temp, msg->press, msg->humidity);
}
ZBUS_LISTENER_DEFINE (fast_handler1_lis, fh1_cb) ;
```

### 延迟处理器（监听器与工作队列）

三个“延迟”处理器将工作提交到系统工作队列，并且都运行基本相同的代码。

以下代码片段是`delay_handler1_lis`监听器的代码，并展示了该监听器是如何定义的，以及工作队列和通道回调是如何设置的：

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
    LOG_INF("Sensor msg processed by WORK QUEUE handler dh%u: temp = %u, "
            "press = %u, humidity = %u",
            sens->handle, msg.temp, msg.press, msg.humidity);
}
static void dh1_cb (const struct zbus_channel *chan) {
    wq_handler1.chan = chan;
    k_work_submit(&wq_handler1.work);
}
ZBUS_LISTENER_DEFINE(delay_handler1_lis, dh1_cb);
```

### 订阅者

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

每个订阅者任务的线程都在编译时使用`K_THREAD_DEFINE`创建。

### 主函数示例

此处展示的`main()`代码相当简单：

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

它只是设置了工作队列，然后从版本通道检索版本信息，并使用`LOG_DBG`将其打印出来。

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