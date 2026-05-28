# 5. 消息队列、管道、邮箱和工作队列

消息队列、邮箱和管道既提供了生产者与消费者（发送方与接收方）之间的同步机制，也提供了必要时的数据临时存储功能。工作队列则用于存储待处理的工作请求。

这些机制底层依赖于数据结构、算法和 API（应用程序编程接口）。

对于消息队列而言，当其实例被创建时，消息的最大尺寸以及与该消息队列关联的环形缓冲区所能存储的最大消息数量是固定的。而邮箱则允许线程发送和接收任意大小的消息，并使用消息描述符——一种包含指向相关消息指针的数据结构。

消息队列和邮箱处理的是完整的消息，而管道则用于流式数据传输。与 POSIX 管道不同，Zephyr 管道不与文件描述符关联。

图 5-1 展示了一个常见的嵌入式系统应用场景。

![图 5-1 常见的嵌入式系统应用场景](img/600499_1_En_5_Fig1_HTML.jpg)

流程图表示一个序列，依次经过传感器、传感器读数采样器、输入队列、数据分析器、事件队列、事件记录器和存储。

在此场景中，存在三个线程：一个负责获取传感器数据并将其写入输入队列的线程，一个负责分析输入数据并据此识别应用事件的线程，以及最后一个负责从事件队列中检索事件信息并将事件详情写入日志文件的线程。

更复杂的场景可能涉及应用程序从多个传感器拉取数据、向执行器写入命令，以及通过 BLE 或以太网等通信链路接收指令和命令。

## Zephyr 消息队列

Zephyr 消息队列可以被视为一个能够容纳固定大小数据项集合的容器。数据项的大小及其包含的数据由所实现的应用程序决定。创建消息队列时，也会指定其能容纳的最大数据项数量。Zephyr 消息队列 API 及其实现提供了向队列添加和移除数据项的逻辑，并提供了阻塞语义：当线程试图从空消息队列中检索消息时，会表现出可配置的阻塞行为（立即返回（`K_NO_WAIT`）、无限期阻塞（`K_FOREVER`）、阻塞指定超时时间）。类似地，当消息队列为空时，尝试从中读取数据也会表现出阻塞语义。

在使用消息队列时，必须考虑可能的使用场景。这些场景包括：处理消息队列已满时消息发送者尝试向队列投递消息的情况，以及消息接收者尝试从空消息队列接收消息的情况。配置消息队列时，需要决定要使用的消息大小以及队列要容纳的最大消息数量。

## 消息队列 – 技术细节与消息队列 API

Zephyr 消息队列是一种内核对象，可供线程和 ISR（中断服务例程）用于异步发送和接收固定大小的数据项。

一个应用程序可以有多个消息队列，可定义的消息队列数量受可用 RAM 限制。消息队列的大小是固定的，无法由运行中的线程动态更改。从应用程序的角度来看，消息队列的主要特征是它拥有一个环形缓冲区，该缓冲区最多可容纳指定数量的数据项。这些数据项具有固定的字节大小，环形缓冲区能容纳的数据项数量以及数据项的大小在创建消息队列实例时定义。

Zephyr 要求消息队列的环形缓冲区按 N 字节边界对齐，其中 N 是 2 的幂（即 1、2、4、8 等），并且数据项大小也必须是 N 字节的倍数。创建后，必须初始化消息队列，使其环形缓冲区设置为空（数据项计数为 0）。

ISR 或线程可以向消息队列发送一个数据项。发送数据项时，如果有线程正在等待，则数据项会被发送给该等待线程；否则，数据项会被复制到消息队列的环形缓冲区中。消息被复制到的内存区域必须与为内存队列数据项定义的大小相同。

如果线程在环形缓冲区已满时尝试发送数据项，发送线程可以选择等待空间变得可用。多个发送线程可以等待一个已满的环形缓冲区，当空间变得可用时，被解除阻塞的将是优先级最高的线程，或者，在多个线程优先级相同的情况下，是等待时间最长的线程。

当从消息队列中获取（接收）数据时，数据会被复制到接收线程提供的指定区域，该区域的大小等于数据项的大小。

如果线程尝试从空缓冲区中获取数据项，可以为该尝试指定一个线程等待的超时时间。多个线程可以等待一个空的邮箱，并且，与发送数据时的情况类似，当数据变得可用时，被解除阻塞的将是优先级最高的线程，或者，在多个线程优先级相同的情况下，是等待时间最长的线程。

Zephyr 消息队列 API 还提供了一种方法，用于窥视队列头部的消息，而无需将其从队列中移除。

使用消息队列时需要注意的一个重要点是经由消息队列传输的数据量。通常，消息队列应用于传输相对少量的数据。这是因为在写入或读取数据时，数据中断会被锁定，因此涉及的数据量越大，延迟就越高。传输较大数据量时的常见做法是使用指向相关数据项的指针，而不是直接传输数据项本身。

## 消息队列 API 函数概述

该 API 包含用于创建和初始化消息队列的函数，以及用于向消息队列发送消息和从消息队列获取消息的函数。

其功能总结如下：

`void k_msgq_init(struct k_msgq *msgq, char *buffer, size_t msg_size, uint32_t max_msgs)` 用于在消息队列结构和消息队列缓冲区的内存已分配后，初始化一个消息队列。

`int k_msgq_alloc_init(struct k_msgq *msgq, size_t msg_size, uint32_t max_msgs)` 用于初始化一个消息队列，并从调用线程的内存资源池中分配所需的内存。

`int k_msgq_put(struct k_msgq *msgq, const void *data, k_timeout_t timeout)` 用于将消息放入（发送到）消息队列，或者放入一个正在等待空队列的线程（如果有线程在等待）。

`int k_msgq_get(struct k_msgq *msgq, void *data, k_timeout_t timeout)` 用于从消息队列中获取一条消息。

还有一些方法用于窥探队列头部的消息项，以及丢弃消息队列中所有未接收的消息。在窥探操作中，数据项会被复制到一个足够容纳该数据的指定区域。窥探的一个可能用途是检查数据的有效性和安全性，如果数据检查通过，则可以从消息队列中检索该数据以供应用程序处理，否则检索并丢弃。

`int k_msgq_peek(struct k_msgq *msgq, void *data)` 执行一次读取操作，但不会将该数据项从消息队列中移除。

`void k_msgq_purge(struct k_msgq *msgq)` 通过丢弃消息队列中所有未接收的消息来执行清理操作。同时，任何因等待向该消息队列发送消息而阻塞的线程都将被解除阻塞。与这些解除阻塞的线程相关联的 `put` 调用将返回一个 `ENOMSG` 错误码。

其他 API 方法包括：

`uint32_t k_msgq_num_free_get(struct k_msgq *msgq)` 用于查询消息队列中的可用空闲空间。

`void k_msgq_get_attrs(struct k_msgq *msgq, struct k_msgq_attrs *attrs)` 用于查询消息队列的属性。

`uint32_t k_msgq_num_used_get(struct k_msgq *msgq)` 用于查询消息队列中的消息数量，以及一个用于释放与消息队列环形缓冲区相关联的内存的方法。

`int k_msgq_cleanup(struct k_msgq *msgq)` 用于释放为队列分配的缓冲区以及为环形缓冲区分配的内存。

## 消息队列示例

此示例涉及一个场景：按下某个按钮会触发向消息队列写入一条消息，而按下另一个不同的按钮则会触发从该消息队列中检索一条消息。

这些消息包含供消息接收者使用的信息。

一条消息数据项包含两个字段：一个用于标识要闪烁的 LED，另一个用于指定该 LED 需要闪烁的次数。本例中的闪烁周期设置为一个常数值，此处为 200 毫秒。消息项是从启动期间生成的一组可能消息中随机选取的。检索消息项的线程不仅会按指定次数闪烁目标 LED，还会在执行闪烁序列期间设置一个忙碌标志。

当忙碌标志被设置时，按下触发接收消息的按钮将不会产生任何效果。

所演示的示例描述的是针对 nRF52840 DK 开发板的构建，但该示例也可以为其他开发板构建，并能在 Renode 和 QEMU 中运行。

这些按钮连接到配置为具有边沿触发中断的 GPIO 引脚。

按钮按下将由检测目标按钮上边沿触发中断的中断处理程序来处理。中断将通过使用二进制计数信号量来触发数据的发送或接收。

在这种情况下，中断处理程序将控制那些向消息队列写入消息和从消息队列读取消息的线程的行为。

此示例的目的是提供一些见解，说明 Zephyr 应用程序如何利用 Zephyr 中可用的一些同步和消息传递机制，一些使用 Zephyr GPIO 驱动程序框架的方法，此外，还说明了 Zephyr 如何支持伪随机数生成。

## 练习场景描述

本场景的要点如图 5-2 所示。

![图 5-2 按钮控制消息队列的读写](img/600499_1_En_5_Fig2_HTML.jpg)

该图展示了按钮 1 和按钮 2 被按下时的场景。当按钮 1 被按下时，ISR 释放写信号量。当按钮 2 被按下时，ISR 释放读信号量。

在此场景中，按钮 1 按下中断处理程序对一个同步二进制信号量（即发送者信号量）执行 `give` 操作，而消息发送线程正阻塞在该信号量上。

消息发送线程本身在一个循环中运行。在循环开始时，该线程对同步二进制信号量执行 `take` 操作。这意味着，除非按钮 1 被按下并释放了同步发送者信号量，否则该线程将在下一次循环迭代时阻塞。一旦解除阻塞，该线程就会向消息队列发送一条消息。消息数据指定了要闪烁哪个 LED 以及闪烁次数。当消息队列已满时，控制台会输出一条“邮箱已满”的消息，并且按钮 1 的按下将不再产生其他效果。

按钮 2 按下中断处理程序对一个同步二进制信号量（即接收信号量）执行 `give` 操作，而接收线程正阻塞在该信号量上。同样，消息接收线程本身也在一个循环中运行。在循环开始时，该线程对同步二进制信号量执行 `take` 操作。这意味着，除非按钮 2 被按下并释放了同步发送者信号量，否则该线程将在下一次循环迭代时阻塞。一旦解除阻塞，该线程就会从消息队列中获取一条消息。接收线程会将接收到的消息的详细信息发送到控制台，并根据消息中的信息，使指定的 LED 闪烁指定的次数。在 LED 闪烁期间，会设置一个忙碌标志，如果在闪烁过程中按下了按钮 2，则控制台会输出一条“忙碌”消息，并且按钮 2 按下处理程序不会从邮箱队列中检索消息。如果消息队列为空，则控制台会输出一条“邮箱为空”的消息。

用于定义存储在消息队列中的消息类型以及为消息队列设置环形缓冲区内存的代码片段如下所示：

```
struct k_msgq shd_msgq;
struct data_item_type {
    uint32_t num_flashes;
    uint32_t which_led;
};
char __aligned(4) shd_msgq_buffer[10U * sizeof(struct data_item_type)];

void main(void) {
    ...
    k_msgq_init(
        &shd_msgq, shd_msgq_buffer, sizeof(struct data_item_type), 10U);
    ...
}
```

应用程序中使用的消息数组按如下方式设置和初始化：

```
struct data_item_type {
    uint32_t num_flashes;
    uint32_t which_led;
};

struct data_item_type test_patterns[10];

struct patternsCollection {
    uint32_t size;
    struct data_item_type * patterns;
} patternData;

void init_test_patterns(struct data_item_type* test_patterns_arry, uint32_t arr_size) {
    int i;
    for (i = 0; i < 10; i++) {
        test_patterns_arry[i].num_flashes =
            (sys_rand32_get() % 10U) + 1;
        test_patterns_arry[i].which_led =
            (sys_rand32_get() % 2U) + 1;
    }
}

void main(void) {
    ...
    init_test_patterns(test_patterns,
        sizeof(test_patterns) / sizeof (struct data_item_type));
    patternData.size =
        sizeof(test_patterns) / sizeof (struct data_item_type);
    patternData.patterns = test_patterns;
    ...
}
```

与两个按钮及其关联的回调结构相对应的全局变量按以下方式定义：

```
static const struct gpio_dt_spec button1 =
    GPIO_DT_SPEC_GET_OR(SW0_NODE, gpios, {0});
static struct gpio_callback button1_cb_data;

static const struct gpio_dt_spec button2 =
    GPIO_DT_SPEC_GET_OR(SW1_NODE, gpios,{0});
static struct gpio_callback button2_cb_data;
```

全局“工作”标志以及按钮按下中断回调函数的代码定义如下一个代码片段所示：

```
uint32_t working = 0;

void button1_pressed(const struct device *dev,
                     struct gpio_callback *cb, uint32_t pins)
{
    printk("Button1 pressed at %" PRIu32 "\n", k_cycle_get_32());
    /* triggers posting of data to message queue */
    k_sem_give(&b1_sem);
    printk("button1 press sem give \n");
}

void button2_pressed(const struct device *dev,
                     struct gpio_callback *cb,uint32_t pins){
    printk("Button2 pressed at %" PRIu32 "\n", k_cycle_get_32());
    if (!working){
        /* Triggers retrieval of message from message queue */
        k_sem_give(&b2_sem);}
    else {
        printk("Busy\n");
    }
}
```

`main` 函数中用于设置按钮中断处理程序的代码如下所示：

```
void main(void) {
    ...
    if (!device_is_ready(button1.port)) {
        printk("Error: button1 device %s is not ready\n", button1.port->name);
        return;
    }
    if (!device_is_ready(button2.port)) {
        printk("Error: button2 device %s is not ready\n", button2.port->name);
        return;
    }

    ret = gpio_pin_configure_dt(&button1, GPIO_INPUT);
    if (ret != 0) {
        printk("Error %d: failed to configure %s pin %d\n",
            ret, button1.port->name, button1.pin);
        return;
    }
    ret = gpio_pin_configure_dt(&button2, GPIO_INPUT);
    if (ret != 0) {
        printk("Error %d: failed to configure %s pin %d\n",
            ret, button1.port->name, button1.pin);
        return;
    }

    ret = gpio_pin_interrupt_configure_dt(&button1,
                                          GPIO_INT_EDGE_TO_ACTIVE);
    if (ret != 0) {
        printk("Error %d: failed to configure interrupt on %s pin %d\n",
            ret, button1.port->name, button1.pin);
        return;
    }
    ret = gpio_pin_interrupt_configure_dt(&button2,
                                          GPIO_INT_EDGE_TO_ACTIVE);
    if (ret != 0) {
        printk("Error %d: failed to configure interrupt on %s pin %d\n",
            ret, button2.port->name, button2.pin);
        return;
    }

    gpio_init_callback(&button1_cb_data, button1_pressed,
                       BIT(button1.pin));
    gpio_add_callback(button1.port, &button1_cb_data);
    printk("Set up button at %s pin %d\n", button1.port->name,
           button1.pin);

    gpio_init_callback(&button2_cb_data, button2_pressed,
                       BIT(button2.pin));
    gpio_add_callback(button2.port, &button2_cb_data);
    printk("Set up button at %s pin %d\n", button2.port->name,
           button2.pin);
    ...
}
```

如说明代码工作原理的图表以及应用程序工作方式的描述所示，可以看出该应用程序相对简单。大部分细节工作在于理解 Zephyr 的 GPIO 框架以及它如何在特定的目标处理器和目标板上实现。

这涉及到理解如何使用 Zephyr 提供的各种便捷宏来将 GPIO 引脚配置为输入引脚或输出引脚。在此示例中，相关的输出引脚是驱动目标板上 LED 的那些引脚。在此示例中，仅使用了两个 LED，即 `led1` 和 `led2`。设置这些 LED 的代码片段如下所示：

可以使用 Zephyr 便捷宏，基于设备树配置文件中设置的别名来定义全局变量 `led1` 和 `led2`。

```c
static struct gpio_dt_spec led1 =
GPIO_DT_SPEC_GET_OR(DT_ALIAS(led0), gpios, {0});
static struct gpio_dt_spec led2 =
GPIO_DT_SPEC_GET_OR(DT_ALIAS(led1), gpios, {0});
```

LED 的配置和设置如下代码所示：

```c
void main (void) {
...
if (led1.port && !device_is_ready(led1.port)) {
printk("Error %d: LED device %s is not ready; ignoring it\n",
ret, led1.port->name);
led1.port = NULL;
}
if (led1.port) {
ret = gpio_pin_configure_dt(&led1, GPIO_OUTPUT);
if (ret != 0) {
printk("Error %d: failed to configure LED device %s pin %d\n",
ret, led1.port->name, led1.pin);
led1.port = NULL;
} else {
printk("Set up LED at %s pin %d\n",
led1.port->name, led1.pin);
}
}
if (led2.port && !device_is_ready(led2.port)) {
printk("Error %d: LED device %s is not ready; ignoring it\n",
ret, led2.port->name);
led2.port = NULL;
}
if (led2.port) {
ret = gpio_pin_configure_dt(&led2, GPIO_OUTPUT);
if (ret != 0) {
printk("Error %d: failed to configure LED device %s pin %d\n",
ret, led2.port->name, led2.pin);
led2.port = NULL;
} else {
printk("Set up LED at %s pin %d\n",
led2.port->name, led2.pin);
}
}
...
}
```

发送和接收线程的代码并不特别复杂。

以下是发送线程函数（入口点）的代码：

```c
void senderTF(struct k_msgq * shd_mqueue, struct k_sem * postSem, struct
patternsCollection * patts ) {
uint32_t which_pattern;
uint32_t res;
while(1) {
k_sem_take(postSem, K_FOREVER);
which_pattern = (sys_rand32_get() % patts->size);
printk("Sending %d %d \n",
patts->patterns[which_pattern].which_led,
patts->patterns[which_pattern].num_flashes);
res = k_msgq_put(shd_mqueue,
&(patts->patterns[which_pattern]), K_NO_WAIT);
if (res != 0) {
printk("Mailbox full\n");
}
}
}
```

这是接收线程函数（入口点）的代码：

```c
void receiverTF(struct k_msgq * shd_mqueue,
struct k_sem * recvSem, void * param) {
uint32_t ret;
struct data_item_type msg;
struct gpio_dt_spec * ledp = NULL;
uint32_t num_flashes;
uint32_t i;
while(1) {
k_sem_take(&b2_sem, K_FOREVER);
ret = k_msgq_get(shd_mqueue, &msg, K_NO_WAIT);
if(ret != 0) {
printk("Mailbox empty\n");
}
else {
switch (msg.which_led) {
case 1:
ledp = &led1;
break;
case 2:
ledp = &led2;
break;
default:
printk("Invalid LED\n");
}
num_flashes = msg.num_flashes;
working = 1;
printk("Led %d, number of flashes %d\n",
msg.which_led, msg.num_flashes);
for (i = 0; i < num_flashes; i++) {
ret = gpio_pin_toggle_dt(ledp);
if (ret < 0) {
return;
}
k_msleep(SLEEP_TIME_MS);
ret = gpio_pin_toggle_dt(ledp);
if (ret < 0) {
return;
}
k_msleep(SLEEP_TIME_MS);
}
working = 0;
}
}
}
```

接收器和发送器线程可以使用 Zephyr 便捷宏进行实例化。

```c
K_THREAD_DEFINE(msgq_sender_id, STACKSIZE, senderTF, \
&shd_msgq, &b1_sem, &patternData, PRIORITY, 0, 0);
K_THREAD_DEFINE(msgq_receiver_id, STACKSIZE, receiverTF, &shd_msgq, \ &b2_sem, NULL, PRIORITY, 0, 0);
```

`prj.conf` 文件非常简单：

```
CONFIG_GPIO=y
CONFIG_ENTROPY_GENERATOR=y
CONFIG_TEST_RANDOM_GENERATOR=y
```

除了 GPIO 之外，该项目还使用了生成伪随机数所需的 Zephyr 模块。

为 nRF52840 目标板构建项目，并使用 PuTTY 提供终端控制台，会产生如下输出：

```
*** Booting Zephyr OS build v3.1.99-ncs1-1  ***
Set up button at gpio@50000000 pin 11
Set up button at gpio@50000000 pin 12
Set up LED at gpio@50000000 pin 13
Set up LED at gpio@50000000 pin 14
Button1 pressed at 332343
button1 press sem give
Sending 2 5
Button1 pressed at 460261
button1 press sem give
Sending 1 4
Button1 pressed at 658118
button1 press sem give
Sending 1 9
Button2 pressed at 770119
Led 2, number of flashes 5
Button2 pressed at 862307
Led 1, number of flashes 4
Button2 pressed at 899629
Busy
Button2 pressed at 971006
Led 1, number of flashes 9
Button2 pressed at 1061342
Busy
Button2 pressed at 1102722
Mailbox empty
```

## Zephyr 邮箱

# Zephyr 邮箱机制概述

邮箱是一种内核对象，它扩展了消息队列对象的功能。线程可以使用邮箱以同步或异步方式发送和接收任意大小的消息，可定义的邮箱数量仅受可用 RAM 限制。邮箱实例通过其内存地址引用，并拥有一个已发送但尚未接收的消息的发送队列，以及一个等待接收消息的线程的接收队列。在开始使用邮箱之前，必须对其进行初始化，将其两个队列都设置为空。由于邮箱是为线程间的消息交换而设计的，ISR（中断服务例程）不能使用邮箱交换消息，因为 ISR 不与任何线程关联。

邮箱的使用模式涉及发送线程发送消息和接收线程接收消息。一条消息只能被一个线程接收，因为 Zephyr 的实现不支持点对多点（多播）和广播消息。此外，使用邮箱交换的消息是以非匿名方式处理的。参与交换的线程知道另一个线程的身份。实际上，一个线程甚至可以指定它感兴趣的邮件消息的线程身份。例如，此功能可用于实现一个管理和监控线程，该线程根据从多个被管理线程接收到的信息来控制这些线程。当需要同步多个任务时，可以使用 Zephyr 事件。事件可用于指示已发生某些条件集，并可通知多个线程。当只涉及少量数据时，事件提供了一种将少量数据同时传递给多个线程的方法。

## 邮箱消息格式

邮箱消息与一个消息描述符（一种数据结构）相关联，该描述符指定消息数据的起始地址以及邮箱应如何处理该消息。邮箱消息发送线程和邮箱消息接收线程在访问邮箱时需要提供一个消息描述符。兼容的发送和接收线程之间进行消息交换需要消息描述符。在消息交换期间，邮箱会修改（更新）消息描述符字段，以便发送线程和接收线程可以跟踪消息交换。邮箱消息本身可以包含零个或多个字节的消息数据。应用程序定义了要交换的邮件消息的大小和格式，并且这些格式可能因消息而异。发送和接收线程必须提供用于保存消息的消息缓冲区内存。

没有关联缓冲区，因此没有数据字节的消息是空消息。在 Zephyr 邮箱术语中，有关联消息缓冲区但该消息缓冲区中没有数据的消息不是空消息。

## 邮箱消息生命周期

邮箱消息的生命周期相对简单。消息由发送线程创建并传递给邮箱。邮箱拥有该消息的所有权，直到该消息实际被交给接收线程。接收线程可以选择在从邮箱接收消息时检索消息数据，也可以在后续的邮箱操作中执行数据检索。一旦接收线程完成数据检索，邮箱就可以删除该邮箱消息。

## 邮箱发送与接收线程的兼容性

在 Zephyr 邮箱实现中，如前所述，发送线程可以指定消息要发送到的线程的地址（标识）。`K_ANY` 标识符表示“发送给任意接收线程”。同样，接收线程可以指定其希望从中接收消息的线程地址。`K_ANY` 可用于表示该线程愿意接收来自任何发送线程的消息。消息只能在兼容的线程之间交换。

例如，当线程 A 专门向线程 B 发送消息时，如果线程 B 表示愿意接收来自线程 A 的消息，或者愿意接收任何消息，那么线程 B 就可以接收该消息。如果线程 B 试图接收来自线程 C 的消息，则消息交换不会发生。线程 C 无法接收专门发送给线程 B 的消息，即使线程 C 愿意接收来自线程 A 的消息，或者愿意接收来自任何线程的消息。

## 邮箱消息发送——同步与异步

邮箱消息的发送方和接收方可以使用同步方式或异步方式。同步交换涉及阻塞发送线程，直到接收线程完全接收到消息。在异步交换中，发送线程不会阻塞，可以继续运行并执行后续工作。发送策略（同步或异步）由发送线程决定。

在同步交换中，流控制是隐式的，因为发送线程发送消息的速度不能快于它们被接收的速度。该技术提供了一种隐式的流控制形式，防止发送线程生成消息的速度快于接收线程消费它们的速度。在异步消息交换中，可以通过让发送线程在尝试发送另一条消息之前，先检查先前发送的消息是否仍在邮箱中来实现流控制。

## 邮箱 API——数据类型与函数

Zephyr 邮箱 API 看似简单。这里将描述和解释该 API。“真正的乐趣”始于实现有效利用此 API 的实际应用程序。与嵌入式系统一贯的情况一样，牢记“资源有限，必须节约且有效地使用”这一原则非常重要。另一个重要的观察点是，Zephyr RTOS API 可用于发送可变大小（包括大小为零）的消息，这在来自各种连接传感器（例如，不同的 I2C 和 SPI 传感器）的数据响应大小可能不同的应用中非常有用。

Zephyr 邮箱对象通过定义正确类型的变量然后初始化它来创建。邮箱变量的类型为 `k_mbox`，初始化方法是 `k_mbox_init()`，定义和初始化一个空邮箱的基本代码模式是：

```
struct k_mbox some_mailbox;
k_mbox_init(&some_mailbox);
```

Zephyr 提供了 `K_MBOX_DEFINE` 宏，用于在编译时定义和初始化邮箱，以下代码片段将产生与前一个片段中两行代码相同的效果：

```
K_MBOX_DEFINE(some_mailbox);
```

## 消息描述符

消息描述符是类型为 `k_mbox_msg` 的结构体实例。该结构体包含可在应用程序中使用的字段，以及其他仅供邮箱内部使用的字段。供应用程序使用的字段是 `info`、`size`、`tx_data`、`tx_target_thread` 和 `rx_source_thread`：

*   `info` 是一个应用程序定义的 32 位值，可以在发送方和接收方之间交换。这种交换可以双向进行。发送方可以在消息交换期间向接收方传递一个值。接收方可以在同步消息交换中向发送方传递一个值。回想一下，在同步交换中，发送线程会阻塞，直到消息被接收线程完全处理；而在异步交换中，发送线程不会等待消息被另一个线程接收才继续执行。

*   `size` 是消息数据的大小（以字节为单位），在发送空消息或发送不包含任何数据的缓冲区时可以设置为零。接收消息时，`size` 指定所需的最大数据量，如果不需要消息数据则设置为零。当消息被接收时，邮箱会将该字段更新为实际交换的数据字节数。

*   `tx_data` 是指向发送线程使用的消息缓冲区的指针。发送空消息时，它被设置为 `NULL`；接收消息时，此字段未初始化。

*   `tx_target_thread` 是消息目标线程的地址（ID）。如果意图允许任何线程接收消息，则将其设置为 `K_ANY`。接收消息时此值不会被初始化，因为邮箱会用实际接收消息的接收者的地址来更新此字段。

*   `rx_source_thread` 是期望从中接收消息的线程的地址。如果接受任何线程发送的消息，则将其设置为 `K_ANY`。发送消息时此字段不会被初始化，因为当消息放入邮箱时，邮箱会用实际发送者的地址来更新此字段。

## 发送和接收 Zephyr 邮箱消息

Zephyr 邮箱具有许多功能，要充分利用它，几乎肯定需要决定使用哪些功能以及如何使用它们。尝试构建一个涵盖所有这些功能的 UML 时序图将导致一个非常大、复杂且难以理解的图表，这违背了使用 UML 图表的初衷。更好的方法可能是设计各种场景，说明可能的使用模式和多个线程通过公共邮箱交换信息的情况，然后在检查示例时，考虑实践中遵循的各种模式。同样值得考虑的是，分析此类模式和场景对于应用程序代码的单元测试有很大帮助。

以下是几个示例场景：

### 场景 1

邮箱为空。

一个消费者线程正在等待消息，并且它是邮箱接收队列中唯一的线程。

发送线程发送一条不针对任何特定线程 ID 的消息。

消息直接发送给接收线程。

### 场景 2

邮箱不为空。

邮箱接收队列为空。

发送线程发送一条消息，该消息被放入邮箱发送队列，该队列按优先级和到达时间顺序对消息进行排序。

一个消费者线程请求一条消息。

这些场景存在变体，涉及针对特定线程的消息以及仅对某些消息感兴趣的线程。

## 发送消息

发送消息时所遵循的步骤顺序是完全合乎逻辑的。要发送消息，发送线程会先创建（获取）它想要发送的数据（如果有的话）。然后，它会创建一个描述待发送消息的消息描述符。

最后，发送线程调用邮箱发送 API 来启动消息交换。如果已经有一个等待中的兼容线程，消息会立即传递给该线程；否则，消息会被添加到邮箱的发送队列中。

邮箱的发送队列可以包含多条消息，这些消息会根据发送线程的优先级进行排序。相同优先级的消息则按照从最旧到最新的顺序排列，以便最旧的消息能够被优先接收。

在同步发送操作的情况下，正常完成意味着接收线程已经收到了消息，并且实际上已经取回了消息数据。如果在发送线程指定的超时时间之前消息未被接收，那么该消息会从邮箱的发送队列中移除，并且该发送操作被视为失败。

当发送操作成功完成时，发送线程可以通过读取消息描述符的 `rx_source_thread` 字段来找出是哪个线程实际接收了消息。类似地，通过读取相应的字段，它可以找出实际交换了多少数据，以及接收线程提供的应用程序定义的信息值。

在同步传输中，一旦消息被接收，接收线程取回消息数据并解除发送线程阻塞所需的时间没有限制。

因此，同步发送操作可能会无限期地阻塞发送线程，即使该线程指定了最大等待时间。这是因为超时时间只限制了邮箱在消息被其他线程接收之前等待的时间。在使用邮箱实现和测试应用程序时，需要考虑出现这种情况的可能性。

在异步发送操作的情况下，操作会立即完成，发送线程可以继续执行其他任务。发送线程可以选择指定一个信号量，当消息被邮箱删除时（例如，在消息被接收线程接收并且其数据被取回后立即发生），邮箱会给出该信号量。该信号量可用作流量控制机制的一部分，以确保邮箱在任何给定时间点，来自一个发送线程（或一组发送线程）的消息数量不超过应用程序指定的数量。

同样值得注意的是，当消息是异步发送时，发送线程无法确定哪个线程接收了消息、交换了多少数据，或者接收线程提供的应用程序定义的信息值。

以下代码片段展示了如何使用邮箱，以同步方式将 4 字节的随机值传递给任何需要随机值的消费线程。在这种情况下，由于消息的“info”字段包含了所有需要的数据，因此无需使用消息的数据部分。

```c
void producer_thread(void) {
struct k_mbox_msg send_msg;
while (1) {
/* 生成要发送的随机值 */
uint32_t some_random_value = sys_rand32_get();
/* 设置要发送的空消息 */
send_msg.info = some_random_value;
send_msg.size = 0;
send_msg.tx_data = NULL;
send_msg.tx_block.data = NULL;
send_msg.tx_target_thread = K_ANY;
/* 以同步模式发送消息 */
k_mbox_put(&some_mailbox, &send_msg, K_FOREVER);
}
}
```

下一个代码片段展示了一种编码习惯，用于使用消息缓冲区将数据同步发送到邮箱，以便传递给任何希望接收该数据的消费线程。

这段代码使用邮箱，以同步方式将可变大小的请求从生产线程传递给任何想要接收它的消费线程。在这里，消息的“info”字段用于交换关于每个线程可以处理的最大消息缓冲区大小的信息。

```c
void producer_thread(void){
char buffer[128];
int buffer_bytes_used;
struct k_mbox_msg send_msg;
while (1) {
/* 生成/获取要发送的数据 */
...
buffer_bytes_used = ... ;
memcpy(buffer, data_to_send, buffer_bytes_used);
/* 填充 k_mbox_msg 字段 */
send_msg.info = buffer_bytes_used;
send_msg.size = buffer_bytes_used;
send_msg.tx_data = buffer;
send_msg.tx_block.data = NULL;
send_msg.tx_target_thread = K_ANY;
/* 以同步模式发送消息 */
k_mbox_put(&some_mailbox, &send_msg, K_FOREVER);
/* 到达此处时，info、size 和 tx_target_thread
字段已被更新 */
/* 然后可以检查消息数据是否被
完全接收 */
if (send_msg.size < buffer_bytes_used) {
printf("可能丢失数据");
printf("接收者取回了 %d 字节", send_msg.info);
}
}
}
```

## 接收邮箱消息

线程为接收邮箱消息所需遵循的步骤顺序非常直接：

*   首先，线程为其希望接收的消息创建一个消息描述符。
*   然后，它使用邮箱接收 API 来检索消息。
*   邮箱会通过搜索其发送队列来尝试满足请求，如果邮箱中存在合适的消息，它将从找到的第一个兼容线程中取出该消息。
*   如果没有兼容的线程，接收线程可以选择阻塞等待，直到有消息到达，或等待 API 调用中指定的时间。如果在到期时间限制到达之前没有兼容的线程到达，则视为失败。
*   一旦接收操作完成，接收线程可以检查消息描述符中的消息详情。

多个线程可以同时在邮箱的接收队列上等待。

*   线程按优先级排序，在多个线程具有相同优先级的情况下，选择的是等待时间最长的线程（即最先到达邮箱的线程）。

消息接收的顺序将受到消息描述符中指定的线程兼容性约束的影响。这可能导致线程不一定按先进先出（FIFO）顺序接收消息，例如，在这样一种场景中：线程 A 正在等待仅从线程 X 接收消息，稍后线程 B 到达并等待从线程 Y 接收消息。在这种情况下，来自线程 Y 且指向任何线程的消息将被传递给线程 B，而线程 A 将继续等待。

接收线程可以控制它从传入消息中检索的数据量以及这些数据的存放位置。例如，线程可以选择获取全部消息数据、部分数据或完全不获取。

检索消息数据的可能选项要么是在接收时检索数据，要么是在稍后的时间点将数据检索到指定的消息缓冲区中。

以下示例将概述通过在接收消息时指定消息缓冲区的实际位置和大小，在接收时从邮箱检索数据的惯用方法。在这种情况下，邮箱会将消息数据复制到指定的接收缓冲区，作为接收操作的一部分。如果消息缓冲区的大小小于发送的数据量，则未复制的数据将丢失。如果数据量小于缓冲区大小，则缓冲区的未使用部分保持不变。邮箱将使用已复制的字节数（如果有）更新接收线程的消息描述符。即时数据检索技术非常适合处理小尺寸消息。

以下代码片段演示了一个场景，该场景涉及使用邮箱通过即时数据检索来处理来自任何生产线程的可变大小请求。消息“info”字段提供了关于每个线程可以处理的最大消息缓冲区大小的数据交换信息。

```c
void consumer_thread(void) {
struct k_mbox_msg recv_msg;
char buffer[128];
int i;
int total;
while (1) {
/* 设置接收消息字段 */
recv_msg.info = 128;
recv_msg.size = 128;
recv_msg.rx_source_thread = K_ANY;
/* 同步检索到达的消息 */
k_mbox_get(&some_mailbox, &recv_msg, buffer, K_FOREVER);
/* 到达此代码段时，
info、size 和 rx_source_thread 字段
已被更新 */
/* 检查是否收到了所有消息数据 */
if (recv_msg.info != recv_msg.size) {
printf("部分数据丢失 ");
printf("发送者尝试发送 %d 字节", recv_msg.info);
}
/* 处理接收到的数据 */
...
}
}
```

下一个代码片段说明了在稍后的时间点检索消息数据的场景。

接收线程通过指定消息缓冲区位置为 NULL 以及一个表示其愿意稍后检索的最大数据量的 size 值，来表明其打算在稍后的时间点检索消息数据。

在这种情况下，邮箱不会复制作为接收操作一部分发送的任何消息数据，但会更新接收线程的消息描述符，以指示有多少数据字节可供检索。

涉及接收线程的响应场景可以是以下之一：

*   如果消息描述符的 size 为零，则要么发送者的消息不包含数据，要么接收线程不想接收任何数据。在这种情况下，接收线程无需采取任何进一步操作，因为邮箱已经完成了数据检索并删除了消息。
*   如果消息描述符的 size 非零且接收线程打算检索数据，它将调用 `k_mbox_data_get()` 并提供一个消息缓冲区来保存数据。然后，邮箱会将数据复制到消息缓冲区中，并从邮箱中删除该消息。如果消息描述符的 size 非零但接收线程不希望检索数据，则线程必须调用 `k_mbox_data_get()` 并指定一个 NULL 的消息缓冲区。在这种情况下，邮箱将删除消息而不复制数据。

接下来的代码片段展示了如何在消息满足特定条件时，使用延迟数据检索机制从生产线程获取消息数据。实际上，这种机制可以过滤掉不需要的消息。在此示例中，由发送者提供的消息“info”字段充当消息分类器。

```c
void consumer_thread(void) {
struct k_mbox_msg recv_msg;
char buffer[10000];
while (1) {
/* 准备接收消息 */
recv_msg.size = 10000;
recv_msg.rx_source_thread = K_ANY;
/* 获取消息，但不检索其数据 */
k_mbox_get(&some_mailbox, &recv_msg, NULL, K_FOREVER);
/* 基于 info 字段应用消息过滤器 */
if (is_message_type_ok(recv_msg.info)) {
/* 检索消息数据并删除消息 */
k_mbox_data_get(&recv_msg, buffer);
/* 处理 "buffer" 中的数据 */
...
} else {
/* 忽略消息数据并删除消息 */
k_mbox_data_get(&recv_msg, NULL);
}
}
}
```

## Zephyr 邮箱入门示例

# Zephyr 邮箱发送与接收示例

## 场景概述

本示例涉及两个线程：发送线程和接收线程。发送线程将文本文件中的文本块发布到共享邮箱，接收线程检索这些文本块，并使用 `printk()` 在控制台中显示它们。

在此示例中，使用了同步传输模式。数据一旦到达共享邮箱，接收线程就会立即获取。发送线程向特定的接收线程发送邮件消息，而接收线程则从特定的发送线程接收消息。以此示例为起点，可以探索更复杂的 Zephyr 邮箱场景，以及分配和管理缓冲区的不同方案。与消息队列示例一样，按钮按下操作用于驱动发送和接收过程。

发送的数据包括刘易斯·卡罗尔（Lewis Carroll）的荒诞诗《炸脖龙》（Jabberwocky）的标题、作者和诗句。

## 数据与缓冲区定义

要发送的数据设置如下代码片段所示：

```c
const char title[] = "Jabberwocky\nBy Lewis Carroll\n";
const char verse1[] = "\'Twas brillig, and the slithy toves\n\tDid gyre and gimble in the wabe:\nAll mimsy were the borogoves,\n\tAnd the mome raths outgrabe.\n";
const char verse2[] = "\"Beware the Jabberwock, my son!\n\tThe jaws that bite, the claws that catch!\nBeware the Jubjub bird, and shun\n\tThe frumious Bandersnatch!\"";
const char verse3[] = "He took his vorpal sword in hand;\n\tLong time the manxome foe he sought—\nSo rested he by the Tumtum tree\n\tAnd stood awhile in thought.\n";
const char verse4[] = "And, as in uffish thought he stood,\n\tThe Jabberwock, with eyes of flame,\nCame whiffling through the tulgey wood,\n\tAnd burbled as it came!\n";
const char verse5[] = "One, two! One, two! And through and through\n\tThe vorpal blade went snicker-snack!\nHe left it dead, and with its head\n\tHe went galumphing back.\n";
const char verse6[] = "\"And hast thou slain the Jabberwock?\n\tCome to my arms, my beamish boy!\nO frabjous day! Callooh! Callay!\"\n\tHe chortled in his joy.\n";
const char verse7[] = "\'Twas brillig, and the slithy toves\n\tDid gyre and gimble in the wabe:\nAll mimsy were the borogoves,\n\tAnd the mome raths outgrabe.";
const char* poem[] = {title, verse1, verse2, verse3, verse4, verse5, verse6, verse7};
```

发送和接收使用全局固定大小的缓冲区：

```c
char mailbox_send_buffer[256];
char mailbox_receive_buffer[256];
```

在此示例中，每次只交换一个数据块。一个很好的后续练习是设计一个场景，涉及向邮箱发送多条消息，并拥有多个发送线程和多个接收线程。

## 线程定义

可以使用便捷宏 `K_THREAD_DEFINE` 在编译时定义生产者和消费者线程。

```c
K_THREAD_DEFINE(mbox_sender_tid, STACKSIZE, senderTF, &shd_mbox, &b1_sem, poem, PRIORITY, 0, 0);
K_THREAD_DEFINE(mbox_receiver_tid, STACKSIZE, receiverTF, &shd_mbox, &b2_sem, NULL, PRIORITY, 0, 0);
```

## 发送线程代码

发送线程的代码将类似于以下内容：

```c
void senderTF(struct k_mbox * shd_mbox_ptr, struct k_sem * postSem, char ** messages ){
    uint32_t pos = 0;
    uint32_t poem_part_data_len  = 0;
    uint32_t num_parts = sizeof(poem)/sizeof(char*);
    struct k_mbox_msg send_msg;
    int buffer_bytes_used;
    while(1) {
        k_sem_take(postSem, K_FOREVER);
        busy_sending = 1;
        printk("poem part %d\n", pos);
        printk("Sending %s \n", poem[pos]);
        poem_part_data_len =  strlen(poem[pos]) + 1;
        if(poem_part_data_len > 256) {
            printk("Truncating message\n");
        }
        strncpy(mailbox_send_buffer, poem[pos], 255);
        printk("poem part length %d\n", poem_part_data_len);
        buffer_bytes_used = strlen(mailbox_send_buffer);
        send_msg.info = pos;
        send_msg.size = poem_part_data_len + 1;
        send_msg.tx_data = mailbox_send_buffer;
        send_msg.tx_block.data = NULL;
        send_msg.tx_target_thread = mbox_receiver_tid;
        k_mbox_put(shd_mbox_ptr, &send_msg, K_FOREVER);
        if (send_msg.size < buffer_bytes_used) {
            printk("possible loss of data");
            printk("the receiver retrieved %d bytes", send_msg.info);
        }
        pos = (pos + 1)%num_parts;
        busy_sending = 0;
    }
}
```

在这段代码中，消息的目标是一个特定的线程，即线程 ID 为 `mbox_receiver_tid` 的接收线程，并且要发送的数据被复制到一个指定的缓冲区 `mailbox_send_buffer` 中。由于超时时间为 `K_FOREVER`，因此发送是同步的。

## 接收线程代码

接收线程的代码将类似于以下内容：

```c
void receiverTF(struct k_mbox * shd_mbox_ptr,
                struct k_sem * recvSem, void * param) {
    struct k_mbox_msg recv_msg;
    while (1) {
        /* 设置接收消息字段 */
        recv_msg.size = 256;
        recv_msg.rx_source_thread = mbox_sender_tid;
        /* 同步检索邮件消息 */
        k_mbox_get(shd_mbox_ptr, &recv_msg,
                   mailbox_receive_buffer, K_FOREVER);
        busy_reading = 1;
        /* 此时，info、size 和 rx_source_thread
           字段已被更新 */
        printk("Received:\n%s", mailbox_receive_buffer);
        busy_reading = 0;
    }
}
```

构建并运行此程序将产生如下输出：

```
*** Booting Zephyr OS build v3.1.99-ncs1-1  ***
Set up button at gpio@50000000 pin 11
Set up button at gpio@50000000 pin 12
Button1 pressed at 278817
button1 press sem give
poem part 0
Sending Jabberwocky
By Lewis Carroll
poem part length 30
Received:
Jabberwocky
By Lewis Carroll
Button2 pressed at 456169
Button1 pressed at 554245
button1 press sem give
poem part 1
Sending 'Twas brillig, and the slithy toves
Did gyre and gimble in the wabe:
All mimsy were the borogoves,
And the mome raths outgrabe.
poem part length 131
Received:
'Twas brillig, and the slithy toves
Did gyre and gimble in the wabe:
All mimsy were the borogoves,
And the mome raths outgrabe.
Button1 pressed at 666316
button1 press sem give
poem part 2
Sending "Beware the Jabberwock, my son!
The jaws that bite, the claws that catch!
Beware the Jubjub bird, and shun
The frumious Bandersnatch!"
poem part length 137
Received:
"Beware the Jabberwock, my son!
The jaws that bite, the claws that catch!
Beware the Jubjub bird, and shun
The frumious Bandersnatch!"
```

# Zephyr RTOS 工作队列

工作队列本质上是一个线程和一组工作队列项的集合。它是一种内核对象，使用专用线程以先进先出的方式处理工作项。工作项包含一个函数指针，指向执行“工作项任务”的函数。

工作队列提供了一种机制，使 `ISR` 或高优先级线程能够将不太紧急的处理任务传递给较低优先级的线程。

一个项目可以拥有多个工作队列，每个工作队列通过其内存地址进行引用。工作队列线程的优先级是可配置的，这意味着可以根据项目需求创建协作式或抢占式的工作队列线程。无论工作队列线程具有何种优先级，它都会在提交的每个工作项之间主动让出 `CPU`。这可以防止协作式工作队列线程饿死其他线程。

工作队列在使用前必须先初始化。初始化会将队列设置为空，并生成该工作队列的线程。工作队列线程会永远运行，当队列中没有工作项时，它会进入休眠状态。

提交到工作队列的“工作”是一个“工作处理函数”。没有提供显式的机制来向工作处理函数传递数据。向工作处理函数传递数据的一种方法是将工作项放置在一个包含工作项所需数据的数据结构中。然后，可以使用 Zephyr 的 `CONTAINER_OF()` 宏来访问该结构体中的数据，该宏在 `include/zephyr/sys/util.h` 中定义如下：

```
#define CONTAINER_OF(ptr, type, field) \
((type *)(((char *)(ptr)) - offsetof(type, field)))
```

`offsetof()` 宏是 `ANSI C` 库的一部分，可以在 `stddef.h` 中找到。它用于获取结构体或联合体类型中某个给定成员的偏移量（以字节为单位）。它接受两个参数：第一个是结构体名称，第二个是该结构体内某个成员的名称。

Zephyr 应用程序已经拥有一个系统工作队列，无需创建特定于应用程序的工作队列即可使用。在应用程序中，可以通过将 `CONFIG_SYSTEM_WORKQUEUE_STACK_SIZE` 的值设置为适当的值来配置系统工作队列的栈大小。

以下代码片段演示了如何在响应按钮按下时，将一个工作项放入系统工作队列。

```
/* 定义一个按钮按下的工作处理函数 */
void button_press_work_handler (struct k_work *work) {
button_press_response();
}
/* 注册工作处理函数 */
K_WORK_DEFINE(button_press_work, button_press_work_handler);
/* 从按钮中断处理函数向系统工作队列添加一个工作项 */
void button_pressed(const struct device *dev,
struct gpio_callback *cb, uint32_t pins) {
k_work_submit(&button_press_work);
}
```

## 可延迟工作

Zephyr 提供了一种可延迟的工作项，可以将其添加到工作队列中。`ISR` 或线程可以使用此类项来安排在指定时间延迟后处理工作项。可延迟工作项包含一个标准工作项和一个指定何时何地提交该项的字段。使用可延迟工作的 `API` 函数和宏来初始化可延迟工作项并将其调度到工作队列。当可延迟工作项被提交到工作队列时，内核会启动一个超时机制，该机制在指定的时间延迟过后触发。当超时触发时，内核会将工作项提交到指定的工作队列。然后，它将作为一个常规（普通）工作项被处理。用于可延迟工作的工作处理函数接收一个指向底层不可延迟工作结构的指针，该结构无法从 `k_work_delayable` 公开访问。要访问包含可延迟工作对象的对象，可以使用如下代码片段所示的惯用方法：

```
static void work_handler(struct k_work *work)
{
struct k_work_delayable *dwork =
k_work_delayable_from_work(work);
struct work_context *ctx =
CONTAINER_OF(dwork, struct work_context,
timed_work);
...
}
```

## 简单工作队列示例 1

此示例使用了前面描述的按钮按下中断处理程序代码。仅涉及一个按钮。

当按钮被按下时，中断处理程序会向系统工作队列添加一个工作项，该工作项将使与该按钮关联的 `LED`（`led1`）闪烁五次。

```
#define SW0_NODE DT_ALIAS(sw0)
#if !DT_NODE_HAS_STATUS(SW0_NODE, okay)
#error "Unsupported board: sw0 devicetree alias is not defined"
#endif
#define SLEEP_TIME_MS 200
static const struct gpio_dt_spec button1 = GPIO_DT_SPEC_GET_OR(SW0_NODE,
gpios,{0});
static struct gpio_callback button1_cb_data;
extern void led_flash_work_handler(struct k_work *work);
K_WORK_DEFINE(button_press_work, led_flash_work_handler);
static struct gpio_dt_spec led1 = GPIO_DT_SPEC_GET_OR(DT_ALIAS(led0), gpios, {0});
```

前面的代码片段检查目标板是否支持按钮 1 (`sw0`)，并定义了按钮 1 变量和按钮 1 回调数据变量 `button1_cb_data`。

按钮 1 按下事件回调处理程序定义如下代码片段所示：

```
void button1_pressed(const struct device *dev,
struct gpio_callback *cb, uint32_t pins){
printk("Button1 pressed at %" PRIu32 "\n", k_cycle_get_32());
k_work_submit(&button_press_work);
printk("Work submitted\n");
}
```

发布到系统工作队列的 `k_work` 工作项中的按钮按下工作处理函数定义如下代码片段所示：

```
void led_flash_work_handler (struct k_work *work) {
    uint32_t num_flashes = 5;
    int ret;
    int i;

    for (i = 0; i < num_flashes; i++) {
        ret = gpio_pin_toggle_dt(&led1);
        if (ret < 0) {return;}
        k_msleep(SLEEP_TIME_MS);

        ret = gpio_pin_toggle_dt(&led1);
        if (ret < 0) {return;}
        k_msleep(SLEEP_TIME_MS);
    }
}
```

`main()` 函数使用与前面示例相同的方法设置 `led1`、按钮 1 以及按钮按下中断回调函数。

构建并运行此代码将向控制台输出如下内容：

```
*** Booting Zephyr OS build v3.1.99-ncs1-1  ***
Set up button at gpio@50000000 pin 11
Set up LED at gpio@50000000 pin 13
Button1 pressed at 133805
Work submitted
Button1 pressed at 215116
Work submitted
Button1 pressed at 292387
Work submitted
```

并且当按钮 1 被按下时，`led1` 将闪烁五次。

## 简单工作队列示例 2

本示例与前一示例类似，区别在于此处向系统工作队列提交了一个延迟工作项。延迟时间设置为五秒。结果是，按下按钮 1 后，LED 闪烁序列会延迟五秒才开始显示。

此示例的代码与示例 1 非常相似，只是使用了延迟工作提交 API。

以下代码片段展示了设置按键中断处理程序以提交延迟工作队列工作项的详细信息：

```
#define SLEEP_TIME_MS 200
#define DELAY_TIME_MS 5000

static const struct gpio_dt_spec button1 = GPIO_DT_SPEC_GET_OR(SW0_NODE, gpios, {0});
static struct gpio_callback button1_cb_data;
extern void led_flash_work_handler(struct k_work *work);
K_WORK_DELAYABLE_DEFINE(delayed_button_press_work, led_flash_work_handler);
static struct gpio_dt_spec led1 =
    GPIO_DT_SPEC_GET_OR(DT_ALIAS(led0), gpios, {0});

void button1_pressed(const struct device *dev,
                     struct gpio_callback *cb, uint32_t pins){
    printk("Button1 pressed at %" PRIu32 "\n", k_cycle_get_32());
    k_work_schedule(&delayed_button_press_work,
                    K_MSEC(DELAY_TIME_MS));
    printk("Work submitted\n");
}
```

`K_WORK_DELAYABLE_DEFINE` 宏用于创建一个可延迟的工作项，该工作项在被调用时将执行 `led_flash_work_handler`。

```
K_WORK_DELAYABLE_DEFINE(delayed_button_press_work,
                        led_flash_work_handler);
```

延迟工作通过 API 函数 `k_work_schedule` 提交，该函数接受指向工作项的指针和所需的时间延迟作为参数。

```
k_work_schedule(&delayed_button_press_work,
                K_MSEC(DELAY_TIME_MS));
```

当应用程序构建并运行后，LED 闪烁序列将在按下按钮五秒后开始。发送到控制台的输出将类似于以下内容：

```
*** Booting Zephyr OS build v3.1.99-ncs1-1  ***
Set up button at gpio@50000000 pin 11
Set up LED at gpio@50000000 pin 13
Button1 pressed at 284551
Work submitted
Button1 pressed at 536600
Work submitted
```

## 简单工作队列示例 3

本示例涉及按钮 1 和按钮 2。当按下按钮 1 时，中断回调函数向工作队列提交一个工作项，并将要闪烁的 LED 和闪烁次数传递给工作项函数。它通过使用一个数据结构来实现这一点，该数据结构包含 LED 编号和闪烁次数信息以及一个 `k_work` 工作项，然后使用前面描述的 `CONTAINER_OF` 宏在工作项函数中访问这些信息。

按钮和 LED 的设置如前所示。工作项的定义如下一个代码片段所示：

```
extern void led_flash_work_handler(struct k_work *work);

typedef struct work_details {
    uint32_t led_num;
    uint32_t num_flashes;
} work_data;

typedef struct parameterised_work {
    struct k_work work_to_do;
    work_data work_info;
} parameterised_work_instance;

parameterised_work_instance parameterised_work_instance1;
parameterised_work_instance parameterised_work_instance2;

K_WORK_DEFINE(button_press_work1, led_flash_work_handler);
K_WORK_DEFINE(button_press_work2, led_flash_work_handler);
```

按钮 1 和按钮 2 的按键中断处理程序如下所示：

```
void button1_pressed(const struct device *dev,
                     struct gpio_callback *cb, uint32_t pins){
    printk("Button1 pressed at %" PRIu32 "\n", k_cycle_get_32());
    k_work_submit(&parameterised_work_instance1.work_to_do);
    printk("Work submitted\n");
}

void button2_pressed(const struct device *dev,
                     struct gpio_callback *cb, uint32_t pins){
    printk("Button2 pressed at %" PRIu32 "\n", k_cycle_get_32());
    k_work_submit(&parameterised_work_instance2.work_to_do);
    printk("Work submitted\n");
}
```

每个处理程序通过指向其嵌入的参数化工作实例结构的指针（即指向数据结构实例中某个字段的指针，例如按钮 1 的 `k_work_submit(&parameterised_work_instance1.work_to_do);`）来接收工作项。

在工作处理程序代码内部，使用 `CONTAINER_OF` 宏来获取工作处理函数要使用的参数。然后可以获取 LED 编号和闪烁次数。工作处理程序的代码如下：

```
```

```
void led_flash_work_handler(struct k_work *work_item) {
uint32_t num_flashes;
uint32_t led_num;
int ret;
int i;
parameterised_work_instance * pwi_p;
pwi_p = CONTAINER_OF(work_item, struct parameterised_work,\
work_to_do);
num_flashes = (pwi_p->work_info).num_flashes;
led_num = (pwi_p->work_info).led_num;
struct gpio_dt_spec * pled;
switch (led_num) {
case 1:
pled = &led1;
break;
case 2:
pled = &led2;
break;
default:
pled = NULL;
printk("Invalid led\n");
break;
}
if (pled != NULL) {
for (i = 0; i < num_flashes; i++) {
ret = gpio_pin_toggle_dt(pled);
if (ret < 0) {
return;
}
k_msleep(SLEEP_TIME_MS);
ret = gpio_pin_toggle_dt(pled);
if (ret < 0) {
return;
}
k_msleep(SLEEP_TIME_MS);
}
}
}
```

`parameterised_work_instance1`和`parameterised_work_instance2`在`main`函数中初始化，如下所示：

```
parameterised_work_instance1.work_to_do = button_press_work1;
parameterised_work_instance1.work_info.led_num = 1;
parameterised_work_instance1.work_info.num_flashes = 4;
parameterised_work_instance2.work_to_do = button_press_work2;
parameterised_work_instance2.work_info.led_num = 2;
parameterised_work_instance2.work_info.num_flashes = 7;
```

当应用程序构建并运行后，按下按钮1将导致`LED1`闪烁四次，按下按钮2将导致`LED2`闪烁七次。

发送到控制台的输出应类似于以下内容：

```
*** Booting Zephyr OS build v3.1.99-ncs1-1  ***
Set up button at gpio@50000000 pin 11
Set up button at gpio@50000000 pin 12
Set up LED at gpio@50000000 pin 13
Set up LED at gpio@50000000 pin 14
Button1 pressed at 207499
Work submitted
Button2 pressed at 431291
Work submitted
```

## 总结
本章介绍了关键的 Zephyr RTOS 机制（消息队列、邮箱和管道），用于在多线程应用程序中移动数据，以及使用这些机制实现的同步和进程间通信。所探讨的各种示例展示了编码习惯和模式，这些模式可用于提供生产者和消费者（发送者和接收者）之间的同步，以及在必要时临时存储数据，还可用于将数据和信息从中断处理程序移动到消费这些数据的线程。这些编码习惯和模式可以整合到更复杂的实际应用程序中。