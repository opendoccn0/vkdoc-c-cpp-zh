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

```
CONFIG_SHELL=y
```

意味着回显服务器应用程序将包含 shell 和 shell 网络命令。

`prj.conf` 语句

```
CONFIG_NET_CONNECTION_MANAGER=y
```

意味着该应用程序在构建时支持 IPv4、IPv6、UDP 和 TCP。

回显服务器应用程序的初始化由函数 `init_app()` 处理。

如果应用程序在构建时启用了 TLS 支持（此处并非如此），则会条件性地包含用于初始化 TLS 的代码。在本文探讨的 `init_app()` 代码片段中，将不涉及与 TLS 相关的代码。

```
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

此代码中的以下语句很重要：

```
k_sem_init(&quit_lock, 0, K_SEM_MAX_LIMIT);
```

它初始化了应用程序的 `quit_lock` 信号量。其效果是，任何试图获取此信号量的线程都将阻塞。

在应用程序中，当用户在 shell 中运行 `sample quit` 命令时，该信号量会被释放。函数 `main()` 的最后几行展示了这如何影响与 `main()` 关联的应用程序线程：

```
k_sem_take(&quit_lock, K_FOREVER);
if (connected) {
stop_udp_and_tcp();
}
}
```

在调用 `k_sem_take` 之后，线程将阻塞，直到信号量被释放。一旦解除阻塞，它将（优雅地）停止 UDP 和 TCP 服务。

在 `main()` 中，调用 `init_app()` 之后，接下来的代码行负责启动 TCP 和 UDP 以及回显服务器服务：

```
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

```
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

在 `start_udp()` 中，线程 `udp4_thread_id` 和 `udp6_thread_id`（如果应用程序配置为支持 IPv6）通过调用 `k_mem_domain_add` 被添加到 `app_domain` 内存域中。`print_stats` 处理程序与可延迟工作队列项 `conf.ipv4.udp.stats_print` 和 `conf.ipv6.udp.stats_print`（如果应用程序配置为支持 IPv6）相关联，用于执行统计信息的打印；线程名称被分配，然后 udp4 和 udp6 线程被启动。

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

用于处理 tcp4 和 tcp6 的线程在 `tcp.c` 中类似地定义。

```c
K_THREAD_DEFINE(tcp4_thread_id, STACK_SIZE,
process_tcp4, NULL, NULL, NULL,
THREAD_PRIORITY,
IS_ENABLED(CONFIG_USERSPACE) ? K_USER : 0, -1);
K_THREAD_DEFINE(tcp6_thread_id, STACK_SIZE,
process_tcp6, NULL, NULL, NULL,
THREAD_PRIORITY,
IS_ENABLED(CONFIG_USERSPACE) ? K_USER : 0, -1);
```

函数 `process_udp4()` 和 `process_udp6()` 非常相似，仅在套接字创建的细节上有所不同。以下代码片段展示了 `process_udp4()` 的实现方式：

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

上述函数通过将协议成员 `sin_family` 指定为 `AF_INET`（表示 IPv4）来初始化一个 `sockaddr_in` 结构体。在 `process_udp6()` 中，协议是 `AF_INET6`（表示 IPv6）。`sin_port` 成员被初始化为服务器端口号（#defined 为 MY_PORT），并使用函数 `htons()` 来确保通过 IP 发送数据时的字节序（即网络字节序）是正确的（即大端序）。UDP 处理的下一步由函数 `start_udp_proto()` 执行。以下代码片段展示了该函数中执行的套接字绑定细节：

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

回到 `process_udp4`，如果 `start_udp_proto` 返回成功，则调用 `k_work_reschedule()` 来更新网络统计信息打印工作队列的工作，然后调用 `process_udp()` 来处理接收到的 UDP 数据。由于 UDP 无论运行在 IPv4 还是 IPv6 上都是相同的，因此 `process_udp()` 也用于处理通过 IPv6 发送的 UDP 数据。

`process_udp()` 使用 `recvfrom()` 来处理到达的 UDP 数据报，并使用 `sendto()` 来发送响应数据报。`process_udp()` 函数实现了 UDP echo 服务器的行为。本质上，该函数将接收到的数据报复制到接收缓冲区，然后将其发送回原始客户端，如下面的 `process_udp()` 代码片段所示：


```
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

```
import socket
testMessageStart       = "Test message number"
serverAddressAndPort   = ("192.0.2.1", 4242)
bufferSize             = 1024
