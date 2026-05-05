# 因此，在拥挤环境中使用更高的超时时间。
CONFIG_NET_MGMT_EVENT_QUEUE_TIMEOUT=5000
```

所有这些配置的复杂性在于，正在构建的应用程序是一个单体应用程序，这与类似的 Linux 应用程序不同，在 Linux 中，大部分功能都内置于内核中，并可通过合适的实用程序和系统调用来访问。



## 使用 nRF7002 DK 进行基本 TCP/IP 应用编程

Wi-Fi 接入点兼具集线器和桥接器的行为特性。与集线器类似，同一时间只能成功传输一个帧，且会发生冲突。接入点必须在转发前接收完整的帧，并根据目标 MAC 地址进行转发或过滤，这体现了桥接器的行为。与接入点（AP）关联的无线客户端构成一个局域网（LAN），可以为这些客户端配置静态（手动配置）IP 地址。另一种方法是使用 DHCP 协议动态配置客户端 IP 地址。实现此目的的一种方式是在本地 Wi-Fi LAN 上设置 DHCP 服务器。或者，如果接入点与路由器结合（即作为 Wi-Fi 路由器的一部分），则可以利用路由器本身的 DHCP 服务器。通过使用可作为网状中继器的 AP [6]（例如使用 Cisco Meraki MR 接入点），可以创建更复杂的 Wi-Fi 设置。由于此类中继器也支持通过其有线接口连接有线客户端，因此它们还可用于将远程 LAN 段桥接到主网络。采用这种方法，可以在办公室或仓库等建筑内部署大型 Wi-Fi 传感器网络。

一旦基于 nRF7002 的设备被分配了 IP 地址，就可以构建常规的 TCP/IP 应用程序以及客户端和服务器应用程序，并在该设备上运行它们。下一节将探讨实现一些相对简单的 TCP 和 UDP 客户端及服务器的应用程序。这些示例基于 nRF Connect SDK 的 sta（站点）示例以及来自“abluethinginthecloud”的 BSD 套接字编程案例研究（[`https://github.com/abluethinginthecloud/nrf7002-bsd-sockets-example`](https://github.com/abluethinginthecloud/nrf7002-bsd-sockets-example)）。

## nRF Connect SDK Wi-Fi sta 示例的结构化探索

Station 示例位于 nRF Connect SDK 仓库的 v2.5.0/nrf/samples/wifi/sta 路径下。它展示了如何实现应用程序代码，以将 nRF7002 DK 板上的 Wi-Fi 站点连接到指定的接入点，并使用动态主机配置协议（DHCP）来配置 IP 寻址和 TCP/IP。

该示例实现了 LED 支持，用于指示连接和断开事件。

LED 1：

*   当示例连接到接入点时开始闪烁
*   当示例与接入点断开连接时停止闪烁

必须在“prj.conf”文件中提供给定 AP 的 Wi-Fi 凭据，即：

*   网络名称（SSID）
*   要使用的密钥管理协议
*   密码

在该示例中，Zephyr 的电源管理策略默认启用，这会在 nRF5340 处理器空闲时将其设置为低功耗模式。

该示例使用 DHCP 为 Wi-Fi 接口获取 IP 地址。但是，可以配置静态 IP 地址来处理没有 DHCP 服务器的网络，或者处理 DHCP 服务器不可用的情况。成功的 DHCP 握手将覆盖默认的静态 IP 地址配置。

默认的静态 IP 地址配置在 prj.conf 文件中提供，例如：

```
CONFIG_NET_CONFIG_MY_IPV4_ADDR="192.168.1.98"
CONFIG_NET_CONFIG_MY_IPV4_NETMASK="255.255.255.0"
CONFIG_NET_CONFIG_MY_IPV4_GW="192.168.1.1"
```

该应用程序的构建目标是“nrf7002dk_nrf5340_cpuapp”。

prj.conf 文件相当大，为了确保应用程序正常工作，必须确保配置设置对于所使用的 AP 类型是正确的。配置设置如下所示：

```
CONFIG_WIFI=y
CONFIG_WIFI_NRF700X=y
