# 因此，在拥挤环境中使用更高的超时时间。
CONFIG_NET_MGMT_EVENT_QUEUE_TIMEOUT=5000
```

有关这些参数的详细信息，请查阅 nRF Connect SDK 文档。

项目构建需要 IP 网络代码，并且需要在 CMakeLists.txt 文件中指定其位置：



```
cmake_minimum_required(VERSION 3.20.0)
find_package(Zephyr REQUIRED HINTS $ENV{ZEPHYR_BASE})
project(nrf_wifi_sta)
target_include_directories(app PUBLIC ${ZEPHYR_BASE}/subsys/net/ip)
target_sources(app PRIVATE
src/main.c
)
```

站点代码由一个文件 `main.c` 组成，接下来将对其进行详细解析。

代码以日志模块注册开始，随后是一系列 `#define` 定义：

```
#include 
LOG_MODULE_REGISTER(sta, CONFIG_LOG_DEFAULT_LEVEL);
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
#include 
#include "net_private.h"
```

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

用于报告 Wi-Fi 状态的命令相当直接，它依赖于了解要使用的各种 Wi-Fi API 方法以及如何生成适合 `LOG_INF` 使用的格式化文本字符串。

```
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

接下来是各种事件处理设置函数，它们展示了执行此类操作的标准模式，并假定读者已了解本章前面描述的 Wi-Fi 协议以及 Wi-Fi API 函数和宏。

```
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

上述代码基本上是样板代码。它为典型的 Wi-Fi 应用提供了一个模板。`print_dhcp_ip()` 函数展示了如何实现一个函数来提取 IPv4 地址，然后使用 `net_addr_ntop()` 工具函数将其转换为字符串形式。

`__wifi_args_to_params()` 函数展示了如何初始化 Wi-Fi 连接请求参数数据结构。

```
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

为了使应用程序正常工作，所使用的接入点必须能够提供所需的安全级别，这一点至关重要。

函数 `wifi_connect()` 尝试建立 Wi-Fi 连接。从概念上讲，它是一个直接的函数，用于初始化 `struct wifi_connect_req_params` 连接参数结构体以及控制 LED0 行为的 `context` 结构体，然后使用请求 Wi-Fi 连接所需的参数调用 Wi-Fi API 函数 `net_mgmt()`。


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

## Wi-Fi BSD 套接字编程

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

在多线程应用程序中，一种代码组织方式是将应用程序的 main.c 文件放在项目 src 目录下，并将各种任务以及与任务相关的 .c 和 .h 文件放在一个名为 Task 的任务相关子目录中。然后，在 CMakeLists.txt 中，会有类似如下的条目：

```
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

与设备相关的配置细节可以放在一个合适的头文件中，例如名为“deviceinformation.h”的文件，其中包含实际和默认参数值的 `#define` 宏定义，以及一个类似如下结构体的 Wi-Fi 连接上下文信息数据结构：

```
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

是将建立 Wi-Fi 连接的代码放在应用程序的 main() 函数中，还是将其作为单独的线程运行，这是一个设计决策。在本示例中，该工作被委托给一个单独的线程，并且与线程相关的代码位于文件 Wifi_Setup.c 中。`Wifi_Setup.c` 包含了 Wi-Fi 事件处理的代码、用于打印日志和错误信息的实用程序，以及 DHCP 接口配置的详细信息。

负责初始化并创建用于建立和管理 Wi-Fi 连接的线程的函数是 `ask_Wifi_Setup_Init()`，其代码如下所示：

```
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

Wifi_Setup() 函数负责处理与 Wi-Fi 接入点建立连接的细节、设置各种事件处理程序，以及执行报告和日志记录。通常，具体细节取决于应用程序。本示例的实现如下所示：

```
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

用于线程工作以及初始化和启动线程的代码位于文件 Led.c 中。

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

UDP_Server.c 文件包含两个函数：`Task_UDP_Server_Init()`，用于创建并启动 UDP 服务器线程；以及 `UDP_Server(void)`，包含 UDP 服务器代码。该服务器是一个简单的回显服务器，它只是将接收到的任何消息回显给发送该消息的客户端。以下显示的代码是使用 Zephyr RTOS 支持的 BSD Sockets API 的标准实现。它本质上创建并初始化一个套接字，绑定该套接字，然后等待连接。

对于每个连接，它提取发送的数据并将其发送回客户端。以下代码显示了本示例中使用的实现。在函数开始时，代码会轮询（等待），直到与接入点建立连接并且 DHCP 为开发板分配了 IP 地址。

```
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

```
import socket
import sys
