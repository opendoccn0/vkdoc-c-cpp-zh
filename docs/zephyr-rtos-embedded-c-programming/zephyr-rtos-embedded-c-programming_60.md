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

它提供了前述指南中讨论的包含文件“`net_private.h`”的路径。

## 探索 nRF Connect SDK Wi-Fi Shell 示例

此示例实现了一个 UART CLI shell，其中包含可用于测试 nRF7002 芯片的 Wi-Fi 命令。它不仅提供基本的 TCP/IP 命令，还提供 Wi-Fi 子命令，例如扫描、连接、断开连接、状态和统计信息，以及用于配置省电模式和选项的子命令，以及一个用于将网络（包含 <SSID>、<Passphrase> 和其他参数）添加到凭据存储的添加子命令。有关完整详情，应查阅位于 `nrf/samples/wifi/shell/README.rst` 的示例文档。

构建应用程序并与终端（例如 Windows 上的 PuTTY 或 Linux 上的 minterm）建立连接后，可以运行各种 shell 命令，例如，连接到接入点路由器，通过接入点路由器检查 nRF7002 DK Wi-Fi 接口的 DHCP IP 地址和 DNS 配置，然后通过例如 ping 本地网络上的另一个设备以及 ping DNS 服务器来测试连接性。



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

与 nRF7002 DK 板相关的主代码非常简单。

```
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

```
CONFIG_WIFI=y
CONFIG_WIFI_NRF700X=y
