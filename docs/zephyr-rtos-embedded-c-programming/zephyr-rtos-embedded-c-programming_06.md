# fs_dirent 结构体较大
CONFIG_MAIN_STACK_SIZE=2048
CONFIG_DEBUG=y
CONFIG_LOG=y
CONFIG_LOG_MODE_MINIMAL=y
CONFIG_FLASH=y
CONFIG_FLASH_MAP=y
CONFIG_FLASH_PAGE_LAYOUT=y
CONFIG_FILE_SYSTEM=y
CONFIG_FILE_SYSTEM_LITTLEFS=y
```

`main.c` 文件以文件系统、日志和闪存映射 API 及其相关数据结构所需的 `#include` 头文件开始，接着是用于注册 main 的宏、用于路径字符串最大长度和示例中测试文件大小的 `#define` 定义，以及一个用于存储测试字节模式的全局字节数组。

```
#include 
#include 
#include 
#include 
#include 
#include 
#include 
LOG_MODULE_REGISTER(main);
/* 匹配 LFS_NAME_MAX */
#define MAX_PATH_LEN 255
#define TEST_FILE_SIZE 547
static uint8_t file_test_pattern[TEST_FILE_SIZE];
```

文件系统和挂载点借助各种辅助宏进行声明；相应的代码片段如下所示。如果所需的分区节点不存在，则会创建它。

```
#define PARTITION_NODE DT_NODELABEL(lfs1)
#if DT_NODE_EXISTS(PARTITION_NODE)
FS_FSTAB_DECLARE_ENTRY(PARTITION_NODE);
#else /* PARTITION_NODE */
FS_LITTLEFS_DECLARE_DEFAULT_CONFIG(storage);
static struct fs_mount_t lfs_storage_mnt = {
.type = FS_LITTLEFS,
.fs_data = &storage,
.storage_dev = (void *)FLASH_AREA_ID(storage),
.mnt_point = "/lfs",
};
#endif /* PARTITION_NODE */
struct fs_mount_t *mp =
#if DT_NODE_EXISTS(PARTITION_NODE)
&FS_FSTAB_ENTRY(PARTITION_NODE)
#else
&lfs_storage_mnt
#endif
;
```

`main()` 函数首先调用 `littlefs_mount(mp)` 函数，该函数又调用 `littlefs_flash_erase`。在本例中，使用的是 SoC 闪存（如 nRF52840 DK 开发板）。`littlefs_flash_erase` 仅在应用程序配置为擦除时才会擦除闪存内容。否则，它只会尝试打开闪存区域并打印相关信息。这种函数行为依赖于各种 `#define` 宏定义的方法可能会令人困惑，并且可能不被视为最佳实践。以下是 `littlefs_flash_erase` 的代码：

```
#ifdef CONFIG_APP_LITTLEFS_STORAGE_FLASH
static int littlefs_flash_erase(unsigned int id) {
const struct flash_area *pfa;
int rc;
rc = flash_area_open(id, &pfa);
if (rc fa_off, pfa->fa_dev->name,
(unsigned int)pfa->fa_size);
/* 可选：擦除闪存内容 */
if (IS_ENABLED(CONFIG_APP_WIPE_STORAGE)) {
rc = flash_area_erase(pfa, 0, pfa->fa_size);
LOG_ERR("正在擦除闪存区域 ... %d", rc);
}
flash_area_close(pfa);
return rc;
}
```

`littlefs_mount(mp)` 仅在未启用自动挂载时挂载挂载点。其代码展示了如何显式执行挂载操作。

```
#ifdef CONFIG_APP_LITTLEFS_STORAGE_FLASH
static int littlefs_mount(struct fs_mount_t *mp) {
int rc;
rc = littlefs_flash_erase((uintptr_t)mp->storage_dev);
if (rc storage_dev, mp->mnt_point, rc);
return rc;
}
LOG_PRINTK("%s 挂载: %d\n", mp->mnt_point, rc);
#else
LOG_PRINTK("%s 已自动挂载\n", mp->mnt_point);
#endif
return 0;
}
#endif /* CONFIG_APP_LITTLEFS_STORAGE_FLASH */
```

在 main 函数中操作两个测试文件的工作涉及调用相应的函数来操作这些文件，如下代码片段所示：

```
rc = littlefs_increase_infile_value(fname1);
if (rc) {
goto out;
}
rc = littlefs_binary_file_adj(fname2);
if (rc) {
goto out;
}
```

这些函数很有趣，因为它们提供了文件数据底层操作的有用示例。`littlefs_increase_infile_value` 跟踪系统重启的次数。以下是该函数的代码片段：

```
static int littlefs_increase_infile_value(char *fname) {
uint8_t boot_count = 0;
struct fs_file_t file;
int rc, ret;
fs_file_t_init(&file);
rc = fs_open(&file, fname, FS_O_CREATE | FS_O_RDWR);
if (rc < 0) {
LOG_ERR("失败: 打开 %s: %d", fname, rc);
return rc;
}
rc = fs_read(&file, &boot_count, sizeof(boot_count));
if (rc < 0) {
LOG_ERR("失败: 读取 %s: [rd:%d]", fname, rc);
goto out;
}
LOG_PRINTK("%s 读取计数:%u (字节数: %d)\n", fname, boot_count, rc);
rc = fs_seek(&file, 0, FS_SEEK_SET);
if (rc < 0) {
LOG_ERR("失败: 定位 %s: %d", fname, rc);
goto out;
}
boot_count += 1;
rc = fs_write(&file, &boot_count, sizeof(boot_count));
if (rc < 0) {
LOG_ERR("失败: 写入 %s: %d", fname, rc);
goto out;
}
LOG_PRINTK("%s 写入新的启动计数 %u: [wr:%d]\n", fname,
boot_count, rc);
out:
ret = fs_close(&file);
if (ret < 0) {
LOG_ERR("失败: 关闭 %s: %d", fname, ret);
return ret;
}
return (rc < 0 ? rc : 0);
}
```

错误处理代码使用 `goto` 语句跳转到公共的函数退出点，以处理错误情况。

保留错误处理代码的编辑后代码片段展示了该函数的工作原理。

```
fs_file_t_init(&file);
rc = fs_open(&file, fname, FS_O_CREATE | FS_O_RDWR);
rc = fs_read(&file, &boot_count, sizeof(boot_count));
LOG_PRINTK("%s 读取计数:%u (字节数: %d)\n", fname, boot_count, rc);
rc = fs_seek(&file, 0, FS_SEEK_SET);
boot_count += 1;
rc = fs_write(&file, &boot_count, sizeof(boot_count));
LOG_PRINTK("%s 写入新的启动计数 %u: [wr:%d]\n", fname,
boot_count, rc);
```

它展示了一个标准的文件处理模式，即：

```
初始化文件句柄数据结构
以读写方式打开文件
从文件中读取一些数据
将文件指针回绕到文件开头
用新值覆盖文件数据
```

`littlefs_binary_file_adj` 函数使用了几个辅助函数来初始化和操作字节测试模式；它们是 `incr_pattern`、`init_pattern` 和 `print_pattern`。这些函数相对简单，演示了创建、修改和显示字节数组的可能方法，这些方法在应用程序测试场景中可能很有用。以下是 `littlefs_binary_file_adj` 的代码（已移除错误处理代码）：

```
static int littlefs_binary_file_adj(char *fname) {
struct fs_dirent dirent;
struct fs_file_t file;
int rc, ret;
rc = fs_open(&file, fname, FS_O_CREATE | FS_O_RDWR);
rc = fs_stat(fname, &dirent);
/* 检查文件是否存在 - 如果不存在，则直接写入模式 */
if (rc == 0 && dirent.type == FS_DIR_ENTRY_FILE && dirent.size == 0) {
LOG_INF("测试文件: %s 未找到，创建一个！", fname);
init_pattern(file_test_pattern, sizeof(file_test_pattern));
} else {
rc = fs_read(&file, file_test_pattern, sizeof(file_test_pattern));
incr_pattern(file_test_pattern, sizeof(file_test_pattern), 0x1);
}
LOG_PRINTK("------ 文件: %s ------\n", fname);
print_pattern(file_test_pattern, sizeof(file_test_pattern));
rc = fs_seek(&file, 0, FS_SEEK_SET);
rc = fs_write(&file, file_test_pattern, sizeof(file_test_pattern));
ret = fs_close(&file);
return (rc < 0 ? rc : 0);
}
```

它遵循前面描述的文件数据处理模式。

## 总结

本章概述了作为 Zephyr RTOS 框架一部分的文件系统 API，并逐步讲解了一个示例应用程序，展示了如何将这些 API 与特定的文件系统 `littlefs` 结合使用。此外，还概述了 QSPI 接口及其用途，以及 SD/MMC 架构及其可能的应用场景。



# 7. 开发 Zephyr BLE 应用

Zephyr RTOS 作为开发物联网应用的实时操作系统正变得越来越重要，其应用范围不仅限于智能传感器，还包括边缘计算设备。在物联网生态系统中，BLE（低功耗蓝牙）作为一种短距离无线电通信链路的重要性不言而喻，例如，它可用于连接可穿戴传感器与移动设备，也可用于无线连接的计算机外设，如 BLE 鼠标和 BLE 键盘。因此，BLE 支持及其 API 是 Zephyr 框架中非常重要的组成部分。

本章将首先介绍 BLE（低功耗蓝牙）的概念、术语和编程，并概述 BLE 4 与更新的 BLE 5 标准之间的差异。接下来，我们将探讨 Nordic Semiconductor 支持 BLE 的 SoC（片上系统）以及 Nordic 的闭源 BLE 协议栈及其如何与 Zephyr RTOS 配合使用，同时还将介绍 Zephyr 的开源 BLE 协议栈，并探索多个基于 Zephyr RTOS 的 BLE 应用。

## BLE：简史

如今的 BLE 最初源于诺基亚的一个研究项目，该项目致力于开发一种源自蓝牙标准的无线技术，该技术能够在利用现有蓝牙技术标准的同时提供更低的功耗。持续的开发工作催生了 Wibree，它于 2006 年发布，后来作为一项蓝牙超低功耗技术被纳入不断发展的蓝牙标准规范工作中。这项技术最初被称为 Bluetooth Smart，并于 2010 年集成到核心规范 4.0 版本中。第一款实现 4.0 规范的智能手机是 2011 年 10 月发布的 iPhone 4S。

作为蓝牙 5 的一部分，BLE 的最新版本由蓝牙技术联盟于 2016 年发布。与蓝牙 4.x 相比，BLE 5 增加了多项功能，例如通过提高发射功率来增加 BLE 的通信距离、使用编码的物理层方法，以及增加低功耗蓝牙传输的广播数据长度。在更近期的进展中，蓝牙技术联盟于 2017 年发布了 Mesh Profile 和 Mesh Model 规范，用于多对多设备通信应用，例如家庭自动化和分布式传感器网络。

BLE 传输的通信距离取决于通信 BLE 设备所处的环境以及所使用的模式（标准模式 vs. 远距离模式）。典型通信距离为 10 到 30 米。

要将数据从 BLE 设备传输到互联网，需要另一个具有 IP 连接的 BLE 设备（BLE 网关）。通常，这涉及将支持 BLE 的传感器或支持 BLE 的控制器连接到可以接入互联网的 BLE 网关。

![](img/600499_1_En_7_Fig1_HTML.jpg)

一个网络图，包含一台连接互联网的 PC 和一部手机，它们连接到一个网关。该网关进一步连接到一个带有传感器和控制器的 BLE 设备。

图 7-1
BLE 传感器和 BLE 控制器网关与计算机及移动设备的连接

## BLE 的用途

BLE 可用于多种应用，例如通过低带宽连接控制执行器，用于个人和可穿戴设备（通常与支持 BLE 的智能手机配合使用），智能手机可以提供图形用户界面并将来自智能 BLE 传感器的数据中继到云端。另一个用途是部署仅广播的信标设备，这些设备广播数据，其他设备可以发现并读取这些数据。

## BLE 架构

与大多数网络协议一样，BLE 采用分层架构。图 7-2 展示了这一点，图中显示了 BLE 的各个层和子层。

![](img/600499_1_En_7_Fig2_HTML.jpg)

一个 BLE 协议栈的分层架构图，包含应用层、主机层和控制器层。应用层包含应用程序，主机层包含 GAP 和 GATT，控制器层包含链路层、直接测试模式和物理层。

图 7-2
BLE 架构协议层

BLE 涉及多种缩写。对于主机层，这些包括通用访问规范（GAP）、通用属性规范（GATT）、属性协议（ATT）、安全管理器（SM）、逻辑链路控制和适配协议（L2CAP）以及主机控制器接口（HCI）主机端。对于链路层，PHY 指物理层，HCI 指控制器端的主机控制器接口。

## BLE 物理层

BLE 物理层（PHY）涉及用于通信以及调制/解调传输数据的无线电硬件。

BLE 在较为拥挤的 ISM 频段（2.4 GHz 频谱）中运行。对于 BLE，该频段被划分为 40 个射频信道，每个信道之间间隔 2 MHz（中心频率到中心频率）。其中三个信道是主要广播信道，其余 37 个信道用于次要广播以及在连接期间进行数据传输。图 7-3 示意性地展示了这一点。

![](img/600499_1_En_7_Fig3_HTML.jpg)

一个频率图表，显示了 BLE 信道分布，频率值范围从 2402 兆赫兹到 2480 兆赫兹。其中 2402、2426 和 2480 兆赫兹被突出显示，并标注了数值 37、38 和 39。

图 7-3
BLE 射频信道，显示主要广播信道（黄色）

广播从在所有或部分三个主要广播信道上发送广播数据包开始。设备扫描广播者并读取正在广播的数据。一些广播者支持扫描请求。在这种情况下，扫描设备可以发起扫描请求，广播者可以响应并向请求此数据的设备发送额外的广播数据。

## BLE 链路层

BLE 链路层直接与物理层接口，该层负责广播、扫描以及创建/维护连接。由于驱动收发器会消耗大量能量，因此收发器不会持续开启。相反，广播和扫描活动以固定的时间间隔发生。然而，由于广播者和扫描者不同步，扫描和广播活动必须重叠才能实现发现。这涉及配置合适的广播间隔（例如 20 毫秒），并在扫描端配置扫描间隔（例如 50 毫秒）和扫描窗口（例如 25 毫秒），以便能够相对及时地进行发现，如图 7-4 [2] 所示。

![](img/600499_1_En_7_Fig4_HTML.jpg)

一个 BLE 广播和扫描间隔在信道 37、38 和 39 上的时序图。扫描间隔为 50 毫秒，扫描窗口为 25 毫秒。

图 7-4
BLE 链路层广播和扫描

BLE 设备的三种主要操作状态是广播状态、扫描状态和已连接状态。

除了处理时序，链路层还管理硬件加速操作，例如 CRC 校验和、随机数生成和加密。

BLE 链路层的用例涉及在发现/连接的各个阶段扮演的角色对。这些角色对包括广播者/扫描者（发起者）、从设备/主设备以及广播者/观察者。

BLE 区分单播（点对点）和广播连接。



## BLE 单播连接场景

一个典型的单播连接场景包含一系列步骤，起始于两个 BLE 主机最初处于待机（未连接）状态，随后进入发现状态。在此状态下，希望被发现的主机成为广播者，而希望连接的主机成为扫描者。广播者发送包含其运行主机基本信息的广播包，所有扫描者都会接收这些数据包。扫描者（在过滤/分析广播包所含信息后）可能成为发起者，并与特定的广播者建立连接。在连接阶段，发起者向广播者发送一个 `CONNECT_REQ` 广播包。如果广播者接受连接请求，则进入已连接阶段。在此阶段，广播者成为从设备，而发起者成为主设备。

单播场景中的交互序列如图 7-5 [3] 所示。

![](img/600499_1_En_7_Fig5_HTML.jpg)

一个 BLE 通信角色与过程的流程图，展示了从发现到主机 A 与主机 B 之间连接的完整流程。中间角色包括扫描者、发起者、主设备、广播者和从设备。

图 7-5

BLE 单播场景序列图

## BLE 广播连接场景

在广播连接的情况下，链路层角色保持不变，定义的角色为广播者（发送数据包的主机）和观察者。消息是单向的，BLE 标准定义了允许的广播包类型及其结构。

## BLE 链路层寻址

BLE 设备通过一个唯一的 48 位（6 字节）地址来标识。设备地址有两种类型：公共地址和随机地址，设备上可以设置其中一种或两种。公共设备地址是标准的、由 IEEE 分配的 48 位通用 LAN MAC 地址，必须从 IEEE 注册机构获取。它分为两个字段：高 24 位为 IEEE 分配的公司 ID，低 24 位为公司分配的设备 ID。随机设备地址无需向 IEEE 注册，可在设备上编程设置或在运行时生成。BLE 随机地址有两种类型：静态地址和私有地址。随机静态 BLE 地址用于替代公共地址。它可以在启动时生成，也可以在设备生命周期内保持不变。如果在启动时生成，则在下次上电复位之前不能更改。

私有地址有两种子类型：可解析地址和不可解析地址。不可解析私有地址是具有一定有效期的临时地址，在实际应用中并不广泛使用。可解析私有地址用于保护隐私，通过身份解析密钥（IRK）和一个随机数生成。可解析私有地址会定期更改（甚至在连接期间也会改变）。它们用于避免被未知的扫描者追踪。然而，受信任的设备可以使用先前存储的 IRK 来解析可解析私有地址。

## BLE 数据包类型

（BLE）链路层定义了一种单一的数据包格式，同时用于广播信道数据包和数据信道数据包。其结构如图 7-6 [4] 中的示意图所示。

![](img/600499_1_En_7_Fig6_HTML.jpg)

一个 BLE 数据包结构，包含前导码、访问地址、协议数据单元、CRC、报头、有效载荷，以及用于广播信道和数据信道的 MIC。为保障安全，包含了消息完整性校验。

图 7-6

BLE 数据包类型

它们的广播信道 PDU（协议数据单元）类型包括：用于可连接单向广播的 `ADV_IND`、用于可连接定向广播的 `ADV_DIRECT_IND`、用于不可连接非定向广播的 `ADV_NONCONN_IND`，以及用于可扫描非定向广播的 `ADV_SCAN_IND`。

扫描 PDU 是请求和响应 PDU，即 `SCAN_REQ` 和 `SCAN_RSP`。连接发起 PDU `CONNECT_REQ` 定义了诸如跳频间隔、连接间隔以及两个连接事件之间的时间等参数。

## 连接与连接事件

连接事件是主设备与从设备之间定期的数据交换。如果没有数据要发送，则会交换 0 字节的数据包。如果未收到数据包，则连接事件终止，数据将在下一个连接事件时重新发送。

一旦连接建立，链路层便充当可靠的数据承载层。接收到的数据包会通过 24 位 CRC 进行检查，并在必要时请求重传。链路层会重发数据包，直到收到确认。

BLE 单播连接会形成一种微微网（微型）网络架构，在该架构中，主设备协调与一个或多个从设备之间的数据传输，并且一个从设备只能属于一个微微网。

## HCI（主机控制器接口）层

HCI 层协议在蓝牙规范中定义，它规定了主机层如何与控制器层进行通信。主机层和控制器层可以存在于不同的芯片组中，也可以存在于同一个芯片组中。

当主机和控制器位于不同的芯片组时，HCI 层通过物理通信接口（如 UART、USB 或 SDIO（安全数字输入输出））来实现。

当两层（主机和控制器）位于同一芯片组时，HCI 层是一个逻辑接口。HCI 层的任务是将命令从主机中继到控制器，并将事件从控制器发送到主机。

## 逻辑链路控制与适配协议（L2CAP）层

逻辑链路控制与适配协议（L2CAP）层充当协议复用层。它从上层接收多种协议，并将它们封装到标准的 BLE 数据包中，然后传递给下层。它负责对超过 BLE 最大有效载荷大小的较大数据包进行分段和重组。L2CAP 层处理 BLE 属性协议（ATT）和 BLE 安全管理器协议（SMP）。

## BLE 角色 – 外设、广播者、中心和观察者

从应用开发的角度来看，实现参与其中的 BLE 角色行为的代码实现是关注的焦点。

## BLE 外设

BLE 外设设备通过发送广播包来宣告其存在，并且可以接受来自另一个 BLE 设备（BLE 中心）的连接。而 BLE 广播者（信标）是一种发送广播包但不允许中心设备连接的设备。信标通常用于提供室内定位服务。广播者和外设可以通过它们发送的不同类型的广播包来区分。



## BLE 中心设备

中心设备是一种能够发现并监听其他正在广播的 BLE 设备，并能与 BLE 外设建立连接的设备。中心设备可以与多个外设建立连接。而观察者设备虽然也能发现并监听其他 BLE 设备，但无法与外设发起连接。

下表总结了各种 BLE 角色的功能特点：

| 广播者 | 外设 | 观察者 | 中心设备 |
| --- | --- | --- | --- |
| 无需具备无线电接收器 | 必须同时具备发射器和接收器 | 无需具备无线电接收器 | 必须同时具备发射器和接收器 |
| 不支持双向数据传输 | 支持双向数据传输 | 不支持双向数据传输 | 支持双向数据传输 |
| 可使用精简硬件和精简 BLE 软件栈运行 | 需要完整的 BLE 软件栈 | 可使用精简硬件和精简 BLE 软件栈 | 需要完整的 BLE 软件栈 |

可以实现一个同时充当中心设备和外设的 BLE 设备。

这种多角色 BLE 设备的一个例子是：它可以同时监控多个传感器（外设），并同时向智能手机广播自身存在，以便通过移动应用界面访问传感器数据。

重要的 HCI（主机控制器接口）元素包括 GAP（通用访问规范）、GATT（通用属性规范）和 ATT（属性协议），以下各节将对其进行概述。

## HCI – 通用访问规范 (GAP)

通用访问规范 (GAP) 是强制性的，因为它定义了 BLE 设备如何相互交互，并且正是它使得 BLE 设备能够相互操作、通信和交换数据。它涉及 BLE 设备的各种模式和角色，包括广播（广播、扫描、广播参数、广播数据、扫描参数）、连接建立（发起、接受、连接参数）以及安全性。

## 属性协议 (ATT)

ATT 定义了服务器如何向客户端公开数据，以及这些数据的结构。

ATT 涉及两个角色：服务器角色和客户端角色。服务器公开其控制或包含的数据。它还可能公开服务器行为的其他方面，以便其他设备能够控制这些方面。服务器接受来自对等设备的传入命令，并返回响应、通知和指示。例如，一个 BLE 温度计设备在公开其周围环境的温度以及其他详细信息（可能包括测量单位、温度读数的时间间隔，以及可能的进一步信息，例如传感器设备的电池寿命）时，将充当服务器。温度计设备无需被客户端轮询数据，它可以在温度读数发生变化时通知客户端。客户端设备与服务器交互，以读取服务器公开的数据和/或控制服务器行为的一个或多个方面。客户端发送命令和请求，并接受传入的通知和指示。

## 数据属性

在 BLE 中，BLE 服务器公开的数据以属性的形式结构化。属性是服务器公开的一种数据类型的通用术语，用于定义该数据的结构。属性类型是通用唯一标识符 (UUID)。对于蓝牙 SIG 采纳的属性，它是一个 16 位数字。对于由应用程序开发者定义的自定义属性类型，它是一个 128 位数字。自定义属性 UUID 也称为供应商特定 UUID。例如，SIG 采纳的温度测量值的 UUID 是 0x2A1C。SIG 采纳的属性类型 (UUID) 共享一个特殊的 128 位基 UUID 0000**0000**-0000-1000-8000-00805F9B34FB，仅最后 16 位不同。

已发布的 16 位 UUID 值替换了基 UUID 中加粗的 2 个字节。

另一方面，自定义 UUID 是一个 128 位数字，不使用 SIG 采纳的基 UUID。使用 SIG 采纳的 UUID 的一个好处是，它可以减少数据包大小，因为它可以使用 16 位表示形式传输，而不是完整的 128 位 UUID 值。数据属性还包括属性句柄和属性权限。

属性句柄是一个 16 位值，服务器为其属性分配该值以进行标识。客户端使用它来引用给定的属性，并且服务器保证在两个设备之间的连接期间唯一地标识该属性。句柄值的范围是 0x0001-0xFFFF，因为值 0x0000 被保留。

属性权限决定了诸如属性是否可读或可写、该属性是否可以通知或指示，以及属性操作所需的安全级别等事项。权限不是通过属性协议 (ATT) 定义或发现的，而是在更高层（GATT 层或应用层）定义的。

属性的结构如图 7-7 所示。

![](img/600499_1_En_7_Fig7_HTML.jpg)

BLE 属性结构，包含属性句柄、类型、值和权限，并指示每个字段的八位字节长度。这些值分别为 2 个八位字节、2 或 16 个八位字节、可变长度以及实现特定。

图 7-7

属性的结构

## GATT 属性和数据层次结构

GATT 以分层方式组织属性。属性被组织为 GATT 服务器规范，并分组为服务，服务包含特征，特征包含属性声明、值和描述符。描述符是可选的。

一个 GATT 服务由一个或多个包含服务以及一个或多个特征组成。一个特征将具有若干属性、一个值以及零个或多个特征描述符。包含服务允许一个服务引用其他服务，例如，用于扩展被包含的服务。

主服务表示设备的主要功能，辅助服务提供设备的辅助功能，并且由设备上的至少一个其他主服务引用（包含）。

## 特征

特征是服务的基本组成部分，代表服务器希望向客户端提供的一条信息/数据。例如，电池电量特征表示设备中电池的剩余电量，客户端可以读取此信息。一个特征由属性和描述符组成，这些属性是特征所持有值定义的一部分。属性由位表示，定义了特征值的使用方式，例如读取、写入、无响应写入、通知和指示。描述符包含与特征值相关的信息，包括扩展属性、用户描述、用于订阅通知和指示的字段，以及定义值呈现方式的字段，例如值的格式和单位。

尽管对服务中可以包含的特征没有限制或约束，但合理的做法是将相关特征分组在一起，以定义设备的特定功能。



## 配置文件

配置文件的范围比服务更广，用于定义客户端和服务端行为的各个方面。这涵盖了服务、特征、连接和安全要求等内容。这需要与纯粹的服务端定义区分开来，后者仅关注服务端上服务和特征的实现。

蓝牙技术联盟（BLE SIG）采纳了多种配置文件，并已发布了相应的官方规范。一份配置文件规范通常包含角色定义、GATT 服务端与客户端之间的关系、所需服务及服务要求，以及如何使用所需服务和特征的详细说明。

配置文件规范还提供了连接建立要求的详细信息，包括广播和连接参数以及安全细节。

一个服务可以正式地以 GATT XML 文件的形式进行规范。以下示例展示了当前时间服务（Current Time Service）的规范：

## 属性操作

共有六种属性操作，分别是：命令、请求、通知、响应、指示和确认。

*   命令由客户端发送给服务端，不需要响应。
*   请求由客户端发送给服务端，并且需要响应。
    *   请求有两种类型：查找信息请求和读取请求。
*   响应由服务端发送，作为对请求的回复。
*   通知由服务端发送给客户端，用于告知客户端某个特定特征的值已发生变化，前提是该特征的通知已被客户端启用。
    *   通知不需要客户端发送响应来确认收到。
*   指示由服务端发送给客户端；它们与通知类似，但需要客户端发回确认，以告知服务端指示已成功接收。

通知和指示通过客户端特征配置描述符（CCCD）属性暴露。向该属性值写入“1”可启用通知，写入“2”可启用指示，写入“0”则同时禁用通知和指示。

确认数据包是由客户端发送给服务端的数据包，用于告知服务端客户端已成功收到指示。

## 请求 – 流控制、读取属性和写入属性

请求是顺序执行的，这意味着在发送新请求之前，必须先收到服务端对上一个请求的响应。指示也有类似的要求；在服务端收到对上一个指示的确认之前，不能发送新的指示。

然而，在顺序要求方面，请求和指示是互斥的。因此，服务端可以在响应之前收到的请求之前，先发送一个指示。

命令和通知不需要任何流控制；它们可以随时发送。因此，由于缓冲区和处理能力限制等问题，命令和通知可能会丢失。这意味着命令和通知不能被认为是可靠的。在需要可靠性的场景下，应使用请求和指示来代替命令和通知。

属性读取实际上就是请求，因为它们需要响应。读取有多种可能的类型。其中包括通过指定句柄来引用待读取属性的读取请求，以及同时提供句柄和指示读取起始位置的偏移量的读取块请求，后者仅返回指定特征值的一部分。

对属性的写入可以以写入请求或写入命令的形式发出。写入命令不需要服务端的响应，而写入请求则需要服务端确认属性已成功写入。

还有排队写入，可用于提供涉及多次写入的原子操作。排队写入涉及准备相应的写入请求，这些请求将包含一个偏移量，用于指定发送的值应写入属性值中的位置。这些发送的值也称为预备值，当需要写入一个无法放入单个消息中的大值时，就会使用它们。预备值存储在服务端的缓冲区中，不会直接写入属性。一旦所有预备值都已发送并接收，就会使用一个写入请求来请求服务端执行或取消对预备值的写入操作。服务端必须响应一个确认，表明发送给服务端的完整属性值已被写入。

## 蓝牙 5

蓝牙 5 为 BLE 增加了一些额外功能。其中包括 2M PHY，它规定了如何实现比早期蓝牙版本快一倍的速度；以及 Coded PHY，它使得扩展早期蓝牙版本的通信范围成为可能，并实现了相距数百米的设备之间的 BLE 通信。BLE 5 还支持扩展广播，它利用辅助广播信道，使设备能够广播比主广播信道允许的更多数据。对于扩展广播，在主广播信道上发送的广播数据包提供了发现卸载到辅助广播信道上的广播所需的信息。BLE 5 还支持周期性广播模式，在该模式下，两个或多个设备以无连接的方式进行通信。

在周期性广播模式下，外围设备发送同步信息和其他扩展广播数据，这将允许另一台设备与外围设备同步，并以确定的、周期性的间隔接收外围设备的扩展广播。

## BLE 安全

BLE 安全由架构中的安全管理器（SM）层处理。

安全管理器定义了在两个设备之间生成和交换密钥的协议和算法，并涉及以下机制：配对，即在两个设备之间创建共享密钥的过程；绑定，即在两端（中心和外围）创建并存储共享密钥，以便在设备后续连接中使用；认证，即验证两个设备是否共享相同密钥的过程；加密，即对设备之间交换的数据进行加密的过程；最后是消息完整性，即对发送的数据进行签名并在接收端验证签名的过程。

这些步骤如图 7-8 所示的时序图说明。

![](img/600499_1_En_7_Fig8_HTML.jpg)

BLE 配对过程的时序图，展示了从建立连接到发起方与响应方之间通过安全请求、配对请求和响应建立加密连接的步骤。

图 7-8

BLE 安全时序图

基于上述示意图，配对是阶段 1 和阶段 2 的组合，而绑定由阶段 3 表示。配对是一种临时的安全措施，不会在连接之间持久存在，每次两个设备重新连接并希望对它们之间的连接进行加密时，都必须重新发起并完成配对。为了将加密扩展到后续连接，两个设备之间必须进行绑定。



## 构建与测试外围和中央 BLE 应用

构建和测试 BLE 应用至少需要搭建一个包含多个 BLE 节点的小型 BLE 网络，这些节点运行着例如 BLE 外围应用、BLE 中央应用，以及可能的 BLE 通信扫描与协议分析应用。本文涉及的示例使用 Nordic Semiconductor nRF 设备，包括 nRF52840 DK、nRF52840 加密狗、一部手机以及 nRF Connect 低功耗蓝牙应用。另一种方法是使用 Renode 模拟 BLE 网络和 BLE 应用。

## nRF52840 加密狗及其用途

nRF52840 加密狗是一款基于 Nordic Semiconductor nRF52840 芯片组的小型（紧凑）、低成本 USB 加密狗，拥有少量 I/O 外设，包括一个按钮、两个 LED（一个绿色，一个 RGB）以及 15 个 GPIO 引脚。作为加密狗，它可用于启用 nRF Connect PC 应用，例如低功耗蓝牙应用（中央和外围模拟器）、nRF Cloud Gateway 应用以及 RSSI Viewer 应用。作为开发套件，它可用于开发自定义应用，并运行 nRF Connect SDK 中提供的示例应用以及 BLE 示例程序。该加密狗还可被编程为 BLE 嗅探器使用。

## nRF Connect 低功耗蓝牙应用

nRF Connect 应用可被视为基于桌面的 nRF 应用的单一集线器（接入点）。如图 7-9 所示，这些应用包括低功耗蓝牙应用、电源分析器、编程器和 RSSI Viewer。

![](img/600499_1_En_7_Fig9_HTML.jpg)

nRF Connect for Desktop 应用的截图，展示了电源分析器、编程器、RSSI Viewer、工具链管理器、跟踪收集器等多种工具。

图 7-9

nRF Connect for Desktop

注意

随着 nRF Connect for Desktop 更新到新版本，此处显示的屏幕截图可能与实际观察到的有所不同。

低功耗蓝牙应用有两种运行模式。它可以作为 BLE 中央设备运行，用于发现广播设备（广播者和外围设备）；也可以作为 BLE 外围设备运行，进行广播、允许连接并暴露 GATT 服务器。GATT 服务器可以使用 SIG 采用的服务和特征进行自定义，甚至可以使用自定义服务和特征。

## 设置 nRF52840 加密狗以配合 nRF Connect for Desktop nRF BLE 应用使用

为了将 nRF52840 加密狗与 nRF BLE 应用配合使用，需要为其烧录合适的固件。所需步骤包括：将加密狗插入 PC USB 端口，启动 nRF Connect for Desktop 低功耗蓝牙应用（见图 7-10），然后点击已发现设备的“选择设备”（图 7-11），接着继续对其进行编程（图 7-12）。

![](img/600499_1_En_7_Fig12_HTML.jpg)

nRF Connect for Desktop 弹出的确认对话框询问用户是否要继续对设备进行编程，并提供“是”或“否”选项。

图 7-12

确认选择已发现的设备

![](img/600499_1_En_7_Fig11_HTML.jpg)

nRF Connect for Desktop 应用的截图，显示已选中的设备以及收藏、重命名或查看设备详情的选项。

图 7-11

选择已发现的设备

![](img/600499_1_En_7_Fig10_HTML.jpg)

nRF Connect for Desktop 应用内 BLE 设备发现屏幕的截图，在服务器设置下显示已发现的设备。

图 7-10

启动 nRF Connect for Desktop 低功耗蓝牙应用

设备编程完成后，将显示设备详情，如图 7-13 所示。

![](img/600499_1_En_7_Fig13_HTML.jpg)

nRF Connect for Desktop 的截图，显示已发现的 nRF52 设备，包含通用访问和通用属性配置文件以及设备日志。

图 7-13

显示已编程设备的详情

加密狗编程完成后，即可用作 BLE 中央设备或 BLE 外围设备。

## 在 BLE 中央模式下使用加密狗

在此模式下，应用可用于发现邻近的广播设备、连接到一个广播设备，并通过读取、写入、通知以及特征指示与已连接外围设备的 GATT 服务器进行交互。扫描 BLE 外围设备涉及通过点击“开始扫描”按钮并选择感兴趣的设备来扫描正在广播的 BLE 设备。

与设备关联的广播数据可以通过点击“详情”按钮来显示。然后，可以通过在扫描结果中点击该设备旁边的“连接”按钮来建立与外围设备的连接。一旦与外围设备建立连接，就可以浏览和导航该设备上 GATT 服务器暴露的不同服务和特征。nRF Connect 低功耗蓝牙应用允许同时连接到多个外围设备。

![](img/600499_1_En_7_Fig14_HTML.jpg)

nRF Connect for Desktop 中多个已发现设备及其连接选项的截图。

图 7-14

屏幕截图展示了在中央模式下使用 BLE 加密狗

点击设备的“详情”选项将提供额外信息。



## BLE 网络连接图

蓝牙低功耗应用中的连接图视图可直观显示已建立的连接，并可用于检查和管理连接详情，如图 7-15 所示。

![](img/600499_1_En_7_Fig15_HTML.jpg)

一张 n R F Connect for Desktop 应用的截图，显示了一个已连接的 n R F 52 设备以及另一个具有通用访问和属性服务的 Nordic L B S 设备。

图 7-15

BLE 网络连接图

例如，一个公开了 LED 和按钮服务的外设应用 `nrf/samples/bluetooth/peripheral_lbs` 可以被烧录到 nRF52840 DK 开发板上，然后运行在中心模式下的蓝牙低功耗应用就可以与之交互。

在连接图中，将鼠标悬停在连接锁图标上，将显示连接的参数和属性，例如连接间隔、从机延迟、超时时间、绑定状态和配对状态，如下面的截图所示。此功能在图 7-16 中进行了演示。

![](img/600499_1_En_7_Fig16_HTML.jpg)

一张显示 n R F 52 与 Nordic L B S 之间连接详情的截图，包含连接间隔、从机延迟和超时时间，以及未绑定和未加密的链路。

图 7-16

连接详情

点击连接选项图标会弹出一个菜单（图 7-17），可用于更改连接的属性（因为加密狗充当中心角色，因此它控制参数），例如更改连接参数、发起配对和断开连接。

![](img/600499_1_En_7_Fig17_HTML.jpg)

一张在 n R F Connect for Desktop 中针对 Nordic L B S 设备的连接选项截图，包括更新连接参数、M T U、P H Y 和配对。

图 7-17

更改连接属性菜单

点击与所选链路关联的服务，会弹出一个对话框子菜单，通过该子菜单可以对外设执行读写操作，如图 7-18 和 7-19 所示。

![](img/600499_1_En_7_Fig19_HTML.jpg)

一张显示 n R F 5 x 适配器与 Nordic L B S 设备之间连接的截图，包含 Blinky 按钮状态和 Blinky L E D 状态服务。

图 7-19

写入按钮状态

![](img/600499_1_En_7_Fig18_HTML.jpg)

一张显示 Nordic L B S 设备详情的截图，包含 Blinky 按钮状态和 Blinky L E D 状态服务及其特征。

图 7-18

读取按钮状态

## 在 BLE 外设模式下使用加密狗

在外设模式下运行时，加密狗被设置为充当外设。在此模式下运行应用时，可以设置和配置模拟 GATT 服务器公开的不同参数、服务以及特征。这通过运行服务器设置来完成，可以通过导航到“服务器设置”选项卡来访问，如图 7-20 所示。

![](img/600499_1_En_7_Fig20_HTML.jpg)

一张 n R F Connect for Desktop 服务器设置选项卡的截图，包含配置通用访问和通用属性配置文件以及添加新服务的选项。

图 7-20

将加密狗设置为外设

通用访问服务是必需的服务，始终存在。在该服务中，定义了设备名称、外观和外设首选连接参数。这些特征可以通过应用点击它们，然后编辑相应的值和属性来进行修改。图 7-21 演示了配置设备名称。

![](img/600499_1_En_7_Fig21_HTML.jpg)

一张为 n R F 5 x 适配器配置新特征的截图，包括 U U I D、特征名称、属性和权限。

图 7-21

配置设备名称

一旦服务被配置/定制，可以通过点击“应用到设备”按钮来应用它，然后在“连接图”选项卡中，点击 nRF5x 加密狗列表旁边的齿轮按钮，然后点击“开始广播”，如图 7-22 所示。

![](img/600499_1_En_7_Fig22_HTML.jpg)

一张 n R F 5 x 适配器各种配置选项的截图。它包括广播设置、连接参数和安全参数。

图 7-22

显示“开始广播”选项的广播菜单

一旦加密狗开始广播，将显示一个无线图标（见图 7-23）。然后，可以使用在手机上运行的 BLE 客户端模拟器应用（例如 Nordic nRF Connect 或 LightBlue Explorer）来检查设备是否正常广播和工作。

![](img/600499_1_En_7_Fig23_HTML.jpg)

一张 n R F 5 x 适配器的截图，包含通用访问、通用属性和电池服务选项。

图 7-23

适配器正在广播



## 使用电源模式仿真设置模拟电池服务

通过导航至“服务器设置”选项卡，然后从列出的服务列表中选择要创建的服务（例如电池服务，如图 7-24 所示），即可将基于加密狗的仿真设置为一个外围设备，以暴露 GATT 服务器提供的各种服务和特征。

![](img/600499_1_En_7_Fig24_HTML.jpg)

一张显示 nRF5x 适配器电池服务配置的截图，包含服务 UUID 和名称。

图 7-24
配置加密狗以模拟电池服务

然后，通过从特征列表中选择一个特征并点击它（例如电池电量，如图 7-25 所示），即可创建一个特征。

![](img/600499_1_En_7_Fig25_HTML.jpg)

一张显示 nRF5x 适配器特征 UUID 选择界面的截图，包含电池电量、温度测量等选项。

图 7-25
选择电池电量特征

随后可以设置该特征的属性，例如其初始值以及读取、写入、通知和指示行为（图 7-26）。

![](img/600499_1_En_7_Fig26_HTML.jpg)

一张显示电池电量特征配置的截图，包含初始值、属性和权限。

图 7-26
设置电池电量特征的属性

如果像本例中那样设置了通知和指示，则需要为电池电量创建一个客户端特征配置描述符。方法是点击“新建特征”，然后点击新创建的特征，再选择“客户端特征配置描述符”。如图 7-27 所示。

![](img/600499_1_En_7_Fig27_HTML.jpg)

一张显示 nRF5u 适配器客户端特征配置描述符配置的截图，包含 UUID、名称和权限。

图 7-27
配置客户端特征

然后，通过点击“应用到设备”按钮，即可将配置应用到设备上。如果此操作会覆盖现有配置，则会显示一个要求确认重置设备的对话框（见图 7-28）。

![](img/600499_1_En_7_Fig28_HTML.jpg)

nRF Connect for Desktop 中的确认对话框询问用户是否要重置设备以应用新的服务器设置。

图 7-28
确认客户端特征配置

最后一步是导航至“连接映射”选项卡，点击 nRF5u 加密狗列表旁边的齿轮按钮，然后点击“开始广播”。

要测试该外围设备，需要一个中央设备。一种方法是使用手机，例如 iPhone 上的 LightBlue 应用程序（见图 7-29）。当此应用程序启动时，它会扫描并显示附近的外围设备列表。选择加密狗（nRF5u 外围设备）将建立连接，并通过查询所选外围设备提供的服务来发现电池服务。

![](img/600499_1_En_7_Fig29_HTML.jpg)

LightBlue 应用程序的两张截图，分别显示附近的蓝牙设备列表和已连接 nRF5u 设备的电池电量服务。

图 7-29
LightBlue 应用程序选择附近的外围设备

点击“电池电量”将显示详细信息以及通过已建立连接与服务进行交互的选项，如下方手机屏幕截图所示。

在“连接映射”选项卡中点击“电池服务”将弹出一个对话框，用于与外围设备上的电池服务进行交互。



## Zephyr 与 nRF Connect SDK 提供的 BLE 应用开发 API

Zephyr 的 BLE API 集既庞大又广泛。此处仅介绍 BLE 应用开发入门所需的最核心 API。Zephyr 的核心基础 BLE API 包括 ATT、GAP、GATT、UUID、SDP（服务发现协议）API 以及逻辑链路控制和适配协议（L2CAP）API。

在为 Nordic nRF 设备开发 Zephyr RTOS 应用时，通常使用 nRF Connect SDK，它既包含标准 Zephyr，也包含 Nordic 特有的库和源代码文件。一个低功耗蓝牙（LE）应用必须包含一个蓝牙 LE 控制器，该控制器实现了链路层——即控制蓝牙 LE 通信的低级实时协议。

nRF Connect SDK 提供了两种蓝牙 LE 控制器的实现：由 Nordic Semiconductor 实现的 SoftDevice 控制器和开源的 Zephyr 链路层实现。这两种链路层都与 Zephyr 蓝牙主机固件集成，从而在 nRF Connect SDK 中构成完整的蓝牙 LE 协议栈解决方案。通常，这两种蓝牙 LE 控制器均可用于应用开发。

SoftDevice 控制器专为 nRF52 和 nRF53 系列设备设计，以一组预编译库的形式提供，符合蓝牙 5.2 规范，并包含一些针对高性能应用的扩展，例如低延迟数据包模式（LLPM）操作。

Zephyr 低功耗蓝牙协议栈包含一个 Zephyr 蓝牙 LE 控制器，该控制器以上层和下层实现的形式实现，适用于支持多种硬件平台。要在应用中使用 Zephyr 的蓝牙 LE 控制器，需要包含仅含控制器的蓝牙 LE 协议栈构建。Zephyr 的蓝牙 LE 控制器实现支持大多数标准蓝牙 LE 功能。

从 ATT 开始，文件 `zephyr\include\zephyr\bluetooth\att.h` 定义了错误响应 PDU 和通用规范错误代码的各种错误码。它还提供了增强型和非增强型通道的枚举。

```
enum bt_att_chan_opt {
/** 增强型和非增强型通道均可使用  */
BT_ATT_CHAN_OPT_NONE = 0x0,
/** 仅使用非增强型通道  */
BT_ATT_CHAN_OPT_UNENHANCED_ONLY = BIT(0),
/** 仅使用增强型通道  */
BT_ATT_CHAN_OPT_ENHANCED_ONLY = BIT(1),
};
```

学习如何使用 Zephyr RTOS 开发低功耗蓝牙（BLE）应用，以及超越本章入门内容继续深入的方法，是研究基础及更高级的 BLE 示例：构建并运行它们，然后仔细阅读代码，并查看相应头文件中的各种数据结构、宏和函数原型。

在本节中，将探讨一些基本的 BLE 示例，以此作为开发更复杂应用的起点，并研究 nRF Connect SDK 和 Zephyr 源码中提供的一些更复杂的示例。学习这些示例也有助于熟悉 Zephyr 源代码树的结构方式，并熟练阅读和研究源代码。

一个关键文件是 `zephyr/subsys/bluetooth/host/att_internal.h`，这是与属性协议处理相关的头文件。它定义了所有相关的数据结构、函数指针类型以及与 ATT API 相关的函数原型，例如 `bt_att_init`、`bt_att_create_pdu`、`bt_att_send` 和 `bt_att_req_send`。

该代码广泛使用了 GNU C 扩展来指定数据结构的打包和对齐等细节。例如，`bt_att_signed_write_cmd` 结构体定义如下：

```
/* 签名写入命令 */
#define BT_ATT_OP_SIGNED_WRITE_CMD      0xd2
struct bt_att_signed_write_cmd {
uint16_t handle;
uint8_t  value[0];
} __packed;
```

此处，虽然零长度数组的大小为零，但这种数组成员可能会因尾部填充而增加封闭类型的大小。零长度数组成员从封闭结构体起始处的偏移量与具有一个或多个相同类型元素的数组的偏移量相同。零长度数组的对齐方式与其元素的对齐方式相同。`__packed` 限定符强制结构体/联合体的所有字段在单字节边界上对齐（即无填充）。使用 `__packed` 限定符的限制是：它不能用于包含浮点字段的结构体或联合体；也不能用于先前未使用 `__packed` 声明的结构体；并且当使用 `__packed` 声明结构体时，它适用于联合体或结构体的所有成员。特别地，数据结构成员之间或结构体末尾没有填充。此外，打包结构体的所有子结构体也必须使用 `__packed` 声明。这种字节级别的打包和对齐非常适合传输面向字节的打包数据。

处理 UUID 的头文件是 `zephyr/include/zephyr/bluetooth/uuid.h`。

它包含许多数据结构定义以及辅助宏和构建宏。

```
/** 128 位 UUID 的八位字节大小 */
#define BT_UUID_SIZE_128             16
struct bt_uuid_128 {
/** UUID 通用类型。 */
struct bt_uuid uuid;
/** UUID 值，128 位，小端格式。 */
uint8_t val[BT_UUID_SIZE_128];
};
#define BT_UUID_INIT_128(value...)      \
{                                       \
.uuid = { BT_UUID_TYPE_128 },      \
.val = { value },                   \
}
```

例如，`#define BT_UUID_INIT_128(value...)` 是一个可用于初始化 128 位 UUID 的宏，其中 `value` 是一组小端格式的 128 位 UUID 值。由于省略号（...），该宏是一个可变参数宏。在 C 可变参数宏中，当宏被调用时，其参数列表中最后一个命名参数（此宏没有）之后的所有标记（包括任何逗号）都成为可变参数。

这反过来又可用于一个辅助宏，该宏在给定可读形式的 UUID 时声明一个 128 位 UUID，如下所示：

```
#define BT_UUID_DECLARE_128(value...) \
((struct bt_uuid *) ((struct bt_uuid_128[]) \ {BT_UUID_INIT_128(value)}))
```

## Zephyr 源代码中的 BLE 源码结构

协议栈源代码在源代码树中的组织方式相当合理。

在蓝牙子系统目录中，主机协议栈代码位于 `subsys/bluetooth/host`。主机代码处理 HCI 命令和事件处理、连接跟踪以及 BLE 核心协议（包括 L2CAP、ATT 和 SMP）的实现。

`subsys/bluetooth/controller` 中的控制器协议栈代码实现了诸如 HCI（主机控制器接口）的控制器端、链路层以及访问无线电收发器的代码。

应用需要包含才能使用蓝牙功能的公共 API 头文件位于 `include/bluetooth/`，而 HCI 传输驱动程序位于 `drivers/bluetooth/`。

## 构建、编程和配置主机角色

在 Zephyr 中，对应于面向连接角色的 GAP 角色外设和中心，以及面向无连接角色的广播者和观察者，相应的 Kconfig 构建时配置选项为 `CONFIG_BT_PERIPHERAL`、`CONFIG_BT_CENTRAL`、`CONFIG_BT_BROADCASTER` 和 `CONFIG_BT_OBSERVER`。



## 基本外设示例

此处描述的示例位于 `zephyr\samples\bluetooth\peripheral_hr`，是 Zephyr 源代码树的一部分。该应用程序公开了 HR（心率）GATT 服务，一旦有设备连接到它，就会生成模拟的心率值。心率配置文件记录在 BLE 网站上，网址为 [`www.bluetooth.com/specifications/specs/heart-rate-profile-1-0/`](http://www.bluetooth.com/specifications/specs/heart-rate-profile-1-0/)。

可以使用 west 构建该命令；为 nRF52840 DK 板构建应用程序的命令是 `west build -b nrf52840dk_nrf52840`，然后使用命令 `west flash` 将其烧录到目标板。

运行该应用程序并执行连接和断开连接操作，应在终端控制台（如 PuTTY）中产生类似如下的输出：

```
*** Booting Zephyr OS build v3.1.99-ncs1-1  ***
[00Bluetooth initialized
Advertising successfully started
:00:00.004,455]  sdc_hci_driver: SoftDevice Controller build revision:
29 5c 92 f1 36 81 92 d1  b7 a9 f0 f1 99 e9 4c 19 |)\..6... ......L.
1f 23 83 4a   |.#.J
[00:00:00.007,354]  bt_hci_core: HW Platform: Nordic Semiconductor (0x0002)
[00:00:00.007,415]  bt_hci_core: HW Variant: nRF52x (0x0002)
[00:00:00.007,415]  bt_hci_core: Firmware: Standard Bluetooth controller (0x00) Version 41.37468 Build 2457941745
[00:00:00.008,575]  bt_hci_core: Identity: E9:BF:4E:DE:93:87 (random)
[00:00:00.008,605]  bt_hci_core: HCI: version 5.3 (0x0c) revision 0x11d8, manufacturer 0x0059
[00:00:00.008,636]  bt_hci_core: LMP: version 5.3 (0x0c) subver 0x11d8
Connected
[00:01:41.754,089]  bt_l2cap: Ignoring data for unknown channel ID 0x003a
[00:01:42.384,185]  hrs: HRS notifications enabled
Disconnected (reason 0x13)
[00:02:31.973,510]  hrs: HRS notifications disabled
```

以下一系列截图展示了 nRF Toolbox 应用在 iPhone 上的对应界面。

启动 nRF Toolbox 应用会显示一个可能感兴趣的服务列表。

点击心率服务（HRS）会显示一条消息，提示没有连接的设备，并显示一个“连接”按钮。

点击“连接”按钮会弹出一个对话框，显示扫描具有与心率服务对应 UUID 的服务的结果（见图 7-30）。点击心率服务会启动连接过程，一旦连接成功，就会绘制出按固定间隔发送的心率值。该应用程序的实现还支持电池服务，并且电池电量也会显示出来。可以通过点击“断开连接”按钮来终止连接（图 7-31）。

![](img/600499_1_En_7_Fig31_HTML.jpg)

nRF Toolbox 应用的截图，显示心率为 92 BPM，并附有心率数据随时间变化的图表，电池电量为 98%，以及断开连接的选项。

图 7-31

心率数据显示

![](img/600499_1_En_7_Fig30_HTML.jpg)

Light Blue 应用的截图，显示正在扫描 Zephyr 心率传感器并启用了服务 UUID 过滤。

图 7-30

Apple iPhone 连接应用扫描服务

此项目的 `prj.conf` 文件列出了要包含在应用程序构建中的各种 BLE 模块。

```
CONFIG_BT=y
CONFIG_BT_DEBUG_LOG=y
CONFIG_BT_SMP=y
CONFIG_BT_PERIPHERAL=y
CONFIG_BT_DIS=y
CONFIG_BT_DIS_PNP=n
CONFIG_BT_BAS=y
CONFIG_BT_HRS=y
CONFIG_BT_DEVICE_NAME="Zephyr Heartrate Sensor"
CONFIG_BT_DEVICE_APPEARANCE=833
```

该项目由一个单独的 `main.c` 文件组成。

应用程序所需的包含文件位于 main.c 的开头。

```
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
#include 
#include 
```

应用程序支持的服务数组被定义为一个 `struct bt_data` 值的数组。

```
static const struct bt_data ad[] = {
BT_DATA_BYTES(BT_DATA_FLAGS, (BT_LE_AD_GENERAL | BT_LE_AD_NO_BREDR)),
BT_DATA_BYTES(BT_DATA_UUID16_ALL,
BT_UUID_16_ENCODE(BT_UUID_HRS_VAL),
BT_UUID_16_ENCODE(BT_UUID_BAS_VAL),
BT_UUID_16_ENCODE(BT_UUID_DIS_VAL))
};
```

连接回调函数被定义，并且连接回调结构体被初始化，如下面的代码片段所示：

```
static void connected(struct bt_conn *conn, uint8_t err)
{
if (err) {
printk("Connection failed (err 0x%02x)\n", err);
} else {
printk("Connected\n");
}
}
static void disconnected(struct bt_conn *conn, uint8_t reason)
{
printk("Disconnected (reason 0x%02x)\n", reason);
}
BT_CONN_CB_DEFINE(conn_callbacks) = {
.connected = connected,
.disconnected = disconnected,
};
```

电池服务（BAS）和心率服务（HRS）发送模拟值的通知函数很直接，如下面的代码所示：

```
static void bas_notify(void)
{
uint8_t battery_level = bt_bas_get_battery_level();
battery_level--;
if (!battery_level) {
battery_level = 100U;
}
bt_bas_set_battery_level(battery_level);
}
static void hrs_notify(void)
{
static uint8_t heartrate = 90U;
/* Heartrate measurements simulation */
heartrate++;
if (heartrate == 160U) {
heartrate = 90U;
}
bt_hrs_notify(heartrate);
}
```

应用程序代码中的 `bt_ready()` 函数在蓝牙初始化后被调用，并调用 `bt_le_adv_start()` 函数开始广播，如果广播启动失败，则发送 `printk` 错误消息。

```
static void bt_ready(void)
{
int err;
printk("Bluetooth initialized\n");
err = bt_le_adv_start(BT_LE_ADV_CONN_NAME, ad,
ARRAY_SIZE(ad), NULL, 0);
if (err) {
printk("Advertising failed to start (err %d)\n", err);
return;
}
printk("Advertising successfully started\n");
}
```

回调函数 `auth_cancel` 报告配对取消情况，并用于初始化认证配对回调结构体 `auth_cb_display`，如下面的代码所示：

```
static void auth_cancel(struct bt_conn *conn)
{
char addr[BT_ADDR_LE_STR_LEN];
bt_addr_le_to_str(bt_conn_get_dst(conn), addr, sizeof(addr));
printk("Pairing cancelled: %s\n", addr);
}
static struct bt_conn_auth_cb auth_cb_display = {
.cancel = auth_cancel,
};
```

应用程序本身在与 `main()` 函数关联的线程中运行，相对容易阅读。BLE 细节由 Zephyr 和 Nordic 提供的 BLE 库处理（在使用 Nordic BLE 固件的情况下）。

```
void main(void)
{
int err;
err = bt_enable(NULL);
if (err) {
printk("Bluetooth init failed (err %d)\n", err);
return;
}
bt_ready();
bt_conn_auth_cb_register(&auth_cb_display);
while (1) {
k_sleep(K_SECONDS(1));
/* Heartrate measurements simulation */
hrs_notify();
/* Battery level simulation */
bas_notify();
}
}
```

这里，手机充当中央设备。Zephyr 源代码树包含许多在支持 BLE 的板（如 nRF52840 DK）上实现中央设备的示例。其中包括一个 `central_hr` 示例，接下来将对其进行介绍。



## 蓝牙：中央/心率监测器

本示例 `samples/bluetooth/central_hr` 专门用于查找心率监测器，并在连接后报告心率读数。

该代码展示了搜索特定外设，然后在找到所需外设时进行连接的典型方法。

`main()` 函数非常简单：

```
void main(void)
{
int err;
err = bt_enable(NULL);
if (err) {
printk("蓝牙初始化失败 (错误码 %d)\n", err);
return;
}
printk("蓝牙已初始化\n");
start_scan();
}
```

扫描由 `start_scan()` 函数启动，该函数定义并初始化一个 `struct bt_le_scan_param` 类型的变量，然后调用 API 函数 `bt_le_scan_start()`，其第一个参数是指向 `struct bt_le_scan_param` 变量的指针，第二个参数是一个函数指针，指向一个回调函数，该回调函数负责在发现设备时对设备详情进行初步处理。详情如下面的代码片段所示：

```
static void start_scan(void)
{
int err;
/* 使用主动扫描并禁用重复过滤，以处理那些可能在运行时更新其广播数据的设备。 */
struct bt_le_scan_param scan_param = {
.type       = BT_LE_SCAN_TYPE_ACTIVE,
.options    = BT_LE_SCAN_OPT_NONE,
.interval   = BT_GAP_SCAN_FAST_INTERVAL,
.window     = BT_GAP_SCAN_FAST_WINDOW,
};
err = bt_le_scan_start(&scan_param, device_found);
if (err) {
printk("扫描启动失败 (错误码 %d)\n", err);
return;
}
printk("扫描已成功启动\n");
}
```

主动扫描（`BT_LE_SCAN_TYPE_ACTIVE`）涉及向所有广播者发送扫描请求，要求它们除了提供广播包之外，还提供扫描响应包。在此示例中，扫描窗口（扫描持续时间）和扫描间隔（扫描之间的等待时间）都设置为快速，以便提供更快的响应。

用于报告 BLE 扫描结果的回调函数类型（`bt_le_scan_cb_t`）具有以下参数：

*   `addr –` 广播者的 LE 地址和类型
*   `rssi –` 广播者信号的强度
*   `adv_type –` 来自广播者的广播响应类型
*   `buf –` 包含广播者数据的缓冲区，类型为 `struct net_buf_simple`

`struct net_buf_simple` 在 buf.h 中定义，包含三个字段：

*   `uint8_t * data –` 指向缓冲区数据起始位置的指针
*   `uint16_t len –` 所指向数据的长度
*   `uint16_t size –` `net_buf_simple::__buf` 可以存储的数据量

`device_found` 的代码如下所示：

```
static void device_found(const bt_addr_le_t *addr, int8_t rssi, uint8_t type,
struct net_buf_simple *ad)
{
char dev[BT_ADDR_LE_STR_LEN];
bt_addr_le_to_str(addr, dev, sizeof(dev));
printk("[设备]: %s, AD 事件类型 %u, AD 数据长度 %u, RSSI %i\n",
dev, type, ad->len, rssi);
if (type == BT_GAP_ADV_TYPE_ADV_IND ||
type == BT_GAP_ADV_TYPE_ADV_DIRECT_IND) {
bt_data_parse(ad, eir_found, (void *) addr);
}
}
```

`BT_GAP_ADV_TYPE_ADV_IND` - 标识可扫描且可连接的广播
`BT_GAP_ADV_TYPE_ADV_DIRECT_IND` - 标识定向可连接的广播。

因此，逻辑表达式

```
(type == BT_GAP_ADV_TYPE_ADV_IND ||
type == BT_GAP_ADV_TYPE_ADV_DIRECT_IND)
```

用于选择可连接的广播事件。在此示例中，目标是找到一个提供可“连接”的心率（HR）服务的外设。

当识别到此类事件时，通过调用 API 函数 `bt_data_parse(ad, eir_found, (void *) addr)` 来解析与其关联的数据。这是一个辅助函数，用于解析扩展查询响应（EIR）、广播数据（AD）和 OOB 数据块中出现的基本数据类型。其常见用法是在传递给 `bt_le_scan_start()` 的回调函数内部调用它。其函数原型在头文件 "bluetooth.h" 中声明，如下所示：

```
void bt_data_parse ( struct net_buf_simple * ad,
bool(*) (struct bt_data *data, void *user_data)  func,
void *  user_data
)
```

其中参数如下：

*   `ad –` 传递给 `bt_le_scan_cb_t` 回调的广播数据
*   `func –` 一个回调函数，将为广播数据中的每个元素调用该函数，该函数返回一个布尔值（true 或 false），如果返回 true，则继续解析，如果返回 false，则停止解析
*   `user_data –` 指向用户数据的指针，该数据将传递给回调函数

`void bt_data_parse` 具有破坏性，即它在解析时会消耗 `ad`。如果原始数据之后还要使用，应用程序有责任创建原始数据的副本。

`eir_found` 的代码显示在下一个代码片段中。它查找来自具有所需 UUID 的外设的广播，如果找到，则尝试与其建立连接。

```
static bool eir_found (struct bt_data *data, void *user_data)
{
bt_addr_le_t *addr = user_data;
int i;
printk("[AD]: %u data_len %u\n", data->type, data->data_len);
switch (data->type) {
case BT_DATA_UUID16_SOME:
case BT_DATA_UUID16_ALL:
if (data->data_len % sizeof(uint16_t) != 0U) {
printk("AD 格式错误\n");
return true;
}
for (i = 0; i data_len; i += sizeof(uint16_t)) {
struct bt_le_conn_param *param;
struct bt_uuid *uuid;
uint16_t u16;
int err;
memcpy(&u16, &data->data[i], sizeof(u16));
uuid = BT_UUID_DECLARE_16(sys_le16_to_cpu(u16));
if (bt_uuid_cmp(uuid, BT_UUID_HRS)) {
continue;
}
err = bt_le_scan_stop();
if (err) {
printk("停止 LE 扫描失败 (错误码 %d)\n", err);
continue;
}
param = BT_LE_CONN_PARAM_DEFAULT;
err = bt_conn_le_create(addr, BT_CONN_LE_CREATE_CONN,
param, &default_conn);
if (err) {
printk("创建连接失败 (错误码 %d)\n", err);
start_scan();
}
return false;
}
}
return true;
}
```

回顾一下，广播数据由广播数据（AD）元素组成，每个元素具有以下结构：

*   第 1 个字节 `–` 元素的长度（不包括长度字节本身）
*   第 2 个字节 `–` AD 类型 – 指定元素中包含的数据类型
*   AD 数据 – 实际数据

可能的 AD 类型值列在蓝牙 SIG 网站上 [5]。

这里，我们关注的类型值有以下两个。

`BT_DATA_UUID16_SOME` 的 #define 值为 0x02，表示数据包含可用的 16 位服务类 UUID，但这不是完整列表，还有更多可用。

`BT_DATA_UUID16_ALL` 的 #define 值为 0x03，表示数据是完整的 16 位服务类 UUID 列表。

`data->data_len % sizeof(uint16_t) != 0U` 检查数据格式是否正确，要求数据长度是 2 字节的倍数。

`BT_UUID_DECLARE_16(sys_le16_to_cpu(u16))` 在给定一个主机字节序的 16 位 UUID 值时，返回一个指向通用 UUID 的指针。`sys_le16_to_cpu` 接收一个采用小端字节序的 16 位整数，并将其从小端字节序转换为主机字节序。

UUID 通过 `bt_uuid_cmp()` 进行比较，其函数原型（在头文件 uuid.h 中定义）如下：

```
int bt_uuid_cmp ( const struct bt_uuid *  u1, const struct bt_uuid *  u2 )
```

如果 u1 < u2，则返回负值；如果 u1 == u2，则返回 0；否则返回正值。

如果 `uuid` 与心率服务的 uuid 匹配，则返回值为 0。这被解释为 false，如果匹配，则执行的下一条语句是 `err = bt_le_scan_stop();`。如果 `bt_le_scan_stop()` 停止扫描且没有错误，则调用 `bt_conn_le_create`。

`bt_conn_le_create` 函数原型在头文件 zephyr/bluetooth/conn.h 中定义。`bt_conn_le_create` 尝试根据远程设备的地址与其建立 LE 连接。它使用 BLE 通用连接建立过程。需要注意的是，应用程序在尝试发起新的 BLE 连接之前，必须禁用显式扫描。成功时返回值为 0，否则返回非零错误码。以下是函数原型及各个参数的说明。



```
int bt_conn_le_create ( const bt_addr_le_t *  peer,
const struct bt_conn_le_create_param *  create_param,
const struct bt_le_conn_param *  conn_param,
struct bt_conn **  conn
)
```

参数说明如下：

*   peer `–` 远程地址

*   create_param `–` 待创建连接的连接参数

*   conn_param `–` 尝试创建 BLE 连接时使用的初始参数

*   conn `–` 成功时指向有效连接对象的指针

`BT_LE_CONN_PARAM_DEFAULT` 定义在 `zephyr/bluetooth/conn.h` 中，它定义了默认连接参数，即连接间隔为 30`–`50 毫秒，超时值为 4 秒。其定义如下：

```
BT_LE_CONN_PARAM(BT_GAP_INIT_CONN_INT_MIN, \
BT_GAP_INIT_CONN_INT_MAX, \
0, 400)
```

`BT_CONN_LE_CREATE_CONN` 定义了默认的 LE 创建连接参数，通过将扫描间隔设置为与扫描窗口相等，来指定连续扫描。其定义如下：

```
BT_CONN_LE_CREATE_PARAM(BT_CONN_LE_OPT_NONE, \
BT_GAP_SCAN_FAST_INTERVAL, \
BT_GAP_SCAN_FAST_INTERVAL)
```

连接事件的回调函数通过宏 `BT_CONN_CB_DEFINE` 进行设置，如下所示：

```
BT_CONN_CB_DEFINE(conn_callbacks) = {
.connected = connected,
.disconnected = disconnected,
};
```

该宏会调用其他宏来执行底层的相关工作。

`connected` 函数的主要任务是填充一个 `bt_gatt_discover_params` 实例 `static struct bt_gatt_discover_params discover_params`，然后调用 `bt_gatt_discover`。`struct bt_gatt_discover_params` 包含一个指向发现函数的指针，并按如下方式初始化：`discover_params.func = discover_func;`。`discovery` 函数的工作是通过调用 `bt_gatt_discover` 来执行发现过程，然后通过调用 `bt_gatt_subscribe` 来订阅所需的服务。传递给 `bt_gatt_discover` 的参数之一是一个 `struct bt_gatt_subscribe_params` 实例 `subscribe_params`，其中包含一个指向 `notify` 函数的函数指针，该函数将处理通知。

`discover_params` 和 `subscribe_params` 被定义为静态全局变量。

```
static struct bt_gatt_discover_params discover_params;
static struct bt_gatt_subscribe_params subscribe_params;
```

同时还定义并初始化了一个静态全局变量 uuid，其值为 0。

```
static struct bt_uuid_16 uuid = BT_UUID_INIT_16(0);
```

连接和订阅的整个过程相当符合逻辑，但一如既往，“细节之中有魔鬼”。

## Connected 函数概述

`connected` 函数的代码在以下代码片段中列出：

```
static void connected(struct bt_conn *conn, uint8_t conn_err)
{
char addr[BT_ADDR_LE_STR_LEN];
int err;
bt_addr_le_to_str(bt_conn_get_dst(conn), addr, sizeof(addr));
if (conn_err) {
printk("Failed to connect to %s (%u)\n", addr, conn_err);
bt_conn_unref(default_conn);
default_conn = NULL;
start_scan();
return;
}
printk("Connected: %s\n", addr);
if (conn == default_conn) {
memcpy(&uuid, BT_UUID_HRS, sizeof(uuid));
discover_params.uuid = &uuid.uuid;
discover_params.func = discover_func;
discover_params.start_handle = BT_ATT_FIRST_ATTRIBUTE_HANDLE;
discover_params.end_handle = BT_ATT_LAST_ATTRIBUTE_HANDLE;
discover_params.type = BT_GATT_DISCOVER_PRIMARY;
err = bt_gatt_discover(default_conn, &discover_params);
if (err) {
printk("Discover failed(err %d)\n", err);
return;
}
}
}
```

在成功建立连接后（err 中的错误码为 0），`printk` 会打印一条相应的成功消息。如果该连接是与应用程序关联的连接（即 `conn == default_conn`），则初始化全局变量 uuid 以保存与心率服务相关的信息：`memcpy(&uuid, BT_UUID_HRS, sizeof(uuid));`。

然后，在调用 `bt_gatt_discover` 之前，初始化 `discover_params` 全局变量的 `uuid`、`func`、`start_handle`、`end_handle` 和 `type` 字段。`BT_ATT_FIRST_ATTRIBUTE_HANDLE` 被定义为 0x0001，因为 0x0000 被保留供将来使用。

`BT_ATT_LAST_ATTRIBUTE_HANDLE` 被定义为 0xffff。

`BT_GATT_DISCOVER_PRIMARY` 表示发现主要服务。

`discover_func` 函数是发现属性回调函数。如果发现过程已完成，回调函数将被调用，且 `attr` 设置为 NULL。如果属性发现过程因在先前的调用中返回 `BT_GATT_ITER_STOP` 而停止，则不会发生这种情况。`attr` 参数是一个指向 `struct bt_gatt_att` 的指针，其定义如下：

```
struct bt_gatt_attr {
const struct bt_uuid *uuid;
bt_gatt_attr_read_func_t read;
bt_gatt_attr_write_func_t write;
void *user_data;
uint16_t handle;
uint16_t perm;  /* 如果从 bt_gatt_discover() 返回，则为 0 */
};
```

以下代码片段展示了该函数在此应用程序中的实现：

```
static uint8_t discover_func(struct bt_conn *conn,
const struct bt_gatt_attr *attr, struct bt_gatt_discover_params *params)
{
int err;
if (!attr) {
printk("Discover complete\n");
(void) memset (params, 0, sizeof(*params));
return BT_GATT_ITER_STOP;
}
printk("[ATTRIBUTE] handle %u\n", attr->handle);
if (!bt_uuid_cmp(discover_params.uuid, BT_UUID_HRS)) {
memcpy(&uuid, BT_UUID_HRS_MEASUREMENT, sizeof(uuid));
discover_params.uuid = &uuid.uuid;
discover_params.start_handle = attr->handle + 1;
discover_params.type = BT_GATT_DISCOVER_CHARACTERISTIC;
err = bt_gatt_discover(conn, &discover_params);
if (err) {
printk("Discover failed (err %d)\n", err);
}
} else if (!bt_uuid_cmp(discover_params.uuid,
BT_UUID_HRS_MEASUREMENT)) {
memcpy(&uuid, BT_UUID_GATT_CCC, sizeof(uuid));
discover_params.uuid = &uuid.uuid;
discover_params.start_handle = attr->handle + 2;
discover_params.type = BT_GATT_DISCOVER_DESCRIPTOR;
subscribe_params.value_handle = bt_gatt_attr_value_handle(attr);
err = bt_gatt_discover(conn, &discover_params);
if (err) {
printk("Discover failed (err %d)\n", err);
}
} else {
subscribe_params.notify = notify_func;
subscribe_params.value = BT_GATT_CCC_NOTIFY;
subscribe_params.ccc_handle = attr->handle;
err = bt_gatt_subscribe(conn, &subscribe_params);
if (err && err != -EALREADY) {
printk("Subscribe failed (err %d)\n", err);
} else {
printk("[SUBSCRIBED]\n");
}
return BT_GATT_ITER_STOP;
}
return BT_GATT_ITER_STOP;
}
```



如果 `!bt_uuid_cmp(discover_params.uuid, BT_UUID_HRS)` 为真，则属性 `discover_params.uuid` 与 `BT_UUID_HRS` 匹配。下一步是修改 `discover_params`，将 `uuid` 值设置为 `BT_UUID_HRS_MEASUREMENT`，将 `start_handle` 设置为 `attr->handle + 1`（即对 `attr->handle` 加 1 偏移量），并将 `discover_params.type` 设置为 `BT_GATT_DISCOVER_CHARACTERISTIC`，以指定发现特征值及其属性。`subscribe_params.value_handle` 被设置为 `bt_gatt_attr_value_handle(attr)`，然后使用新修改的 `discover_params` 参数调用 `bt_gatt_discover`。

最后的 `else` 分支按如下方式设置 `subscribe_params` 字段：

```
subscribe_params.notify = notify_func;
subscribe_params.value = BT_GATT_CCC_NOTIFY;
subscribe_params.ccc_handle = attr->handle;
```

并使用这些 `subscribe_params` 调用 `bt_gatt_subscribe`。成功后，会通过 `printk` 发送一条表示订阅成功的 `printk` 消息，并返回 `BT_GATT_ITER_STOP` 值。

成功完成订阅后，便使用通知回调函数 `notify_func`，该函数会打印出接收到的数据，其代码如下所示：

```
static uint8_t notify_func(struct bt_conn *conn,
struct bt_gatt_subscribe_params *params,  const void *data, uint16_t length)
{
if (!data) {
printk("[UNSUBSCRIBED]\n");
params->value_handle = 0U;
return BT_GATT_ITER_STOP;
}
printk("[NOTIFICATION] data %p length %u\n", data, length);
return BT_GATT_ITER_CONTINUE;
}
```

构建 `central_hr` 示例，并搭建一个 nRF52840 DK 开发板运行 central_hr 代码、另一块运行 peripheral_hr 代码的环境，运行 central_hr 应用的开发板将产生类似如下的 `printk` 输出：

```
*** Booting Zephyr OS build v3.3.99-ncs1-1 ***
[00:00:00.000,366]  bt_sdc_hci_driver: hci_driver_open: SoftDevice Controller build revision:
e0 7e 2e c1 5e 05 85 23  46 15 dc fa 8e 29 7d 70 |.~..^..# F....)}p
10 93 a5 fc                               |....
[00:00:00.003,326]  bt_hci_core: hci_vs_init: HW Platform: Nordic Semiconductor (0x0002)
[00:00:00.003,356]  bt_hci_core: hci_vs_init: HW Variant: nRF52x (0x0002)
[00:00:00.003,387]  bt_hci_core: hci_vs_init: Firmware: Standard Bluetooth controller (0x00) Version 224.11902 Build 2231721665
[00:00:00.004,455]  bt_hci_core: bt_dev_show_info: Identity: E9:BF:4E:DE:93:87 (random)
[00:00:00.004,486]  bt_hci_core: bt_dev_show_info: HCI: version 5.4 (0x0d) revision 0x1077, manufacturer 0x0059
[00:00:00.004,516]  bt_hci_core: bt_dev_show_info: LMP: version 5.4 (0x0d) subver 0x1077
Bluetooth initialized
Scanning successfully started
[DEVICE]: F6:89:DA:3E:20:DE (random), AD evt type 0, AD data len 11, RSSI -32
[AD]: 1 data_len 1
[AD]: 3 data_len 6
Connected: F6:89:DA:3E:20:DE (random)
[ATTRIBUTE] handle 25
[ATTRIBUTE] handle 26
[ATTRIBUTE] handle 28
[SUBSCRIBED]
[NOTIFICATION] data 0x20007e1b length 2
[NOTIFICATION] data 0x20007e1b length 2
[NOTIFICATION] data 0x20007e1b length 2
[NOTIFICATION] data 0x20007e1b length 2
[NOTIFICATION] data 0x20007e1b length 2
[NOTIFICATION] data 0x20007e1b length 2
[NOTIFICATION] data 0x20007e1b length 2
[NOTIFICATION] data 0x20007e1b length 2
[NOTIFICATION] data 0x20007e1b length 2
[NOTIFICATION] data 0x20007e1b length 2
```

## 是否可以在同一块开发板上同时运行外设和中心设备？

答案是，确实可以编写一个应用程序，让外设和中心设备在同一设备上运行。nRF Connect SDK 中的示例 `\nrf\samples\bluetooth\central_and_peripheral_hr` 展示了如何构建一个同时运行中心设备和外设角色的应用程序。正如所料，该应用程序使用了多个线程。

## 下一步做什么？

Zephyr 框架的蓝牙示例和 nRF Connect SDK 提供的 nRF 蓝牙示例共同涵盖了许多不同的场景。nRF Connect SDK 文档 [6] 提供了对 nRF Connect SDK 蓝牙示例描述的链接，而 Zephyr 文档 [7] 则提供了对已贡献给 Zephyr 框架的蓝牙示例描述的链接。Renode 可用于多节点 BLE 开发和调试，Antmicro 博客文章 [8] 描述了如何在 Renode 中一起运行 central_hr 和 peripheral_hr 应用程序。

## 总结

本章涵盖了 BLE 协议的基础知识，并解释了关键概念，例如中心设备和外设、ATT 和 GATT、广播、连接到服务以及 BLE 的客户端-服务器方面。本章逐步讲解了 Zephyr RTOS 示例，展示了如何使用 nRF52840 DK 和 nRF52840 加密狗实现外设和中心设备应用程序。此外，还概述了与 BLE API 相关的一些重要宏。



# 8. Zephyr RTOS 与以太网、Wi-Fi 和 TCP/IP

网络是物联网的核心，Zephyr 提供了广泛的嵌入式 TCP/IP 网络支持。本章假设您已具备计算机网络和 TCP/IP 的基础知识。重点将放在使用 Zephyr RTOS 网络框架进行应用开发上。

Zephyr 的网络栈是 Zephyr OS 的一个栈实现。与大多数网络栈一样，它采用分层架构，其中与特定层关联的接口为其他层提供服务。在 Zephyr 中，要集成到应用程序中的网络栈功能是通过选择所需的 Kconfig 选项来指定的。

Zephyr 的网络栈包含许多组件，其架构总结在图 8-1 至 8-3 的图表中，从应用层开始，一直到物理层。

![](img/600499_1_En_8_Fig3_HTML.jpg)

示意图。网络设备驱动程序分为以太网驱动程序、802.15.4 驱动程序和其他驱动程序。

图 8-3
网络设备驱动程序

![](img/600499_1_En_8_Fig2_HTML.jpg)

各种网络协议（UDP、TCP、IPv6、IPv4、ICMPv6、ICMPv4）和网络技术（以太网、802.15.4、蓝牙、CAN）的示意图，以及套接字 API、非 IP 套接字、网络管理 API 和网络接口抽象。

图 8-2
网络协议

![](img/600499_1_En_8_Fig1_HTML.jpg)

网络应用程序及其底层应用协议，包括 CoAP、LwM2M、MQTT 等。

图 8-1
网络应用程序

Zephyr 网络应用程序可以使用 Zephyr 提供的应用层协议库。或者，也可以开发直接使用 Zephyr 实现的 BSD 套接字 API 的网络应用程序。Zephyr 还提供了一个网络管理 API，可用于配置网络和设置网络参数，例如网络链路选项、启动扫描（如果适用）、监听网络配置事件等。Zephyr 的网络接口 API 可用于执行诸如为网络接口分配 IP 地址、关闭网络接口等操作。

Zephyr 支持的应用层协议包括 CoAP、LwM2M 和 MQTT。

Zephyr 支持的 TCP/IP 第 3 层和第 4 层协议包括 IPv6、IPv4、UDP、TCP、ICMPv4 和 ICMPv6，这些协议通过 BSD 套接字 API 进行访问。

Zephyr 支持的第 2 层（链路层）网络技术包括以太网、IEEE 802.15.4、蓝牙和 CAN 总线。

底层设备驱动程序负责物理层网络数据包的发送和接收。

实现 Zephyr 网络应用程序时的常见做法是在用户空间上下文中运行应用程序代码，而在内核上下文中运行网络栈代码。

Zephyr 网络接口抽象层在为网络接口提供通用 API 功能方面发挥着重要作用，尤其是设置网络接口启动或关闭的能力。发送和接收数据的传输通过网络接口进行。在 Zephyr 中，网络接口不能在运行时创建。一个包含网络接口信息的特殊链接器部分会在构建过程中创建，并在链接时填充这些信息。网络接口通过使用 `NET_DEVICE_INIT()` 宏或其更专门的变体来创建。对于以太网，应使用 `ETH_NET_DEVICE_INIT()` 宏，因为如果启用了 `CONFIG_NET_VLAN`，它会自动创建 VLAN 接口。网络初始化宏主要用于网络设备驱动程序的实现。

可以通过调用 `net_if_up()` 来开启网络接口，通过调用 `net_if_down()` 来关闭网络接口。在 Zephyr 中，默认行为是当网络设备上电时，网络接口也会开启。网络接口可以通过 `struct net_if *` 指针或网络接口索引来引用。可以通过调用 `net_if_get_by_index()` 从索引解析网络接口，通过调用 `net_if_get_by_iface()` 从接口指针解析网络接口。

对于 IP 网络，必须正确设置网络设备的 IP 地址。IP 地址可以通过 DHCPv4 自动设置，也可以使用诸如 `net_if_ipv4_addr_add()` 之类的 API 函数手动设置。

Zephyr 网络框架提供了一种对特定类别数据包进行优先级排序的机制。其目的是使优先级较高的数据包能够比优先级较低的数据包更早地发送或接收。为了支持数据包优先级排序，Zephyr 提供了 `CONFIG_NET_TC_TX_COUNT` 和 `CONFIG_NET_TC_RX_COUNT` 选项。

`CONFIG_NET_TC_TX_COUNT` 用于定义网络设备可以拥有的 Tx（发送）流量类别数量，`CONFIG_NET_TC_RX_COUNT` 用于定义网络设备可以拥有的 Rx（接收）流量类别数量。

然后，可以将网络数据包优先级映射到流量类别，以便优先级较高的数据包可以在优先级较低的数据包之前被处理。这涉及到为每个优先级设置一个队列，每个队列的处理由单独的线程处理，并且较高的流量类别值对应较低的线程优先级值。对于发送类别，如果类别数量为 0，则网络流量将直接推送到驱动程序，无需任何队列。对于接收类别，计数值为 0 意味着所有网络流量将从驱动程序直接推送到应用程序线程，无需任何中间 RX 队列。设备驱动程序和应用程序之间存在一个接收套接字队列。禁用 RX 线程的效果是，通常运行在 IRQ 上下文中的网络设备驱动程序将一直处理数据包直到应用程序。这种处理的一个后果是，如果相对于数据包到达速率而言，RX 处理耗时较长，则其他传入数据包可能会丢失。

在启用了 USERSPACE 支持的当前实现中，至少需要启用 1 个 TX 线程和 1 个 RX 线程。

Zephyr 可用于为适用的网络技术（如以太网）配置混杂模式。如果启用了 `CONFIG_NET_PROMISCUOUS_MODE`，则网络设备驱动程序能够接收的所有网络数据包都将被接受。如果未配置混杂模式，则仅接受目标为以太网设备 MAC 地址的数据包。通常，混杂模式用于监控所有流量。在内存和处理资源有限的嵌入式系统上，通常不会配置此模式。



## Zephyr 与网络管理

RFC 2863 标准涉及管理信息库（MIB）中用于管理网络接口的被管对象部分。它定义了 Zephyr 的两种接口状态，即管理状态和运行状态。管理状态指示接口是开启（ON）还是关闭（OFF）。在 Zephyr 中，它由 `NET_IF_UP` 标志表示，该标志由应用程序控制。其值可通过调用 `net_if_up()` 或 `net_if_down()` 函数来更改。接口处于 up 状态并不意味着它已准备好发送或接收数据包。运行状态表示内部接口状态。每当应用程序将接口启用/禁用（管理状态更改）时，或当驱动程序/L2 通知接口 PHY（第 1 层）状态已更改时，或当驱动程序/L2 通知接口已加入/离开网络时，该状态都会更新。

PHY 状态由 `NET_IF_LOWER_UP` 标志表示，并可通过 `net_if_carrier_on()` 和 `net_if_carrier_off()` 函数更改。默认情况下，新初始化的接口会设置此标志。例如，在以太网的情况下，当以太网电缆连接或断开时，载波状态将会改变。

网络关联状态由 `NET_IF_DORMANT` 标志表示，并可通过 `net_if_dormant_on()` 和 `net_if_dormant_off()` 函数更改。在 Wi-Fi 的情况下，当 Wi-Fi 驱动程序成功连接到接入点时，休眠状态会改变。Wi-Fi 驱动程序在初始化期间将休眠状态设置为 ON，当检测到已建立与 Wi-Fi 网络的连接时，休眠状态设置为 OFF。

Zephyr 网络 API 提供了许多用于测试接口状态的函数，例如 `net_if_is_admin_up()`、`net_if_is_carrier_ok()` 和 `net_if_is_dormant()`。

Zephyr 的网络支持相当全面，可用的应用层 API 列表包括许多用于物联网应用的协议，例如：

*   CoAP
*   CoAP 客户端
*   HTTP 客户端
*   轻量级 M2M (LwM2M)
*   MQTT
*   MQTT-SN
*   SNTP（简单网络时间协议）

传输层和链路层 API 包括：

*   BSD 套接字
*   用于配置 IPv4/IPv6 的 API
*   用于配置 DNS 名称解析的 API
*   用于向应用程序添加网络管理和监控功能的各种 API

更多详细信息可在 Zephyr 项目文档 [1] 中找到。

在开发基于 TCP/IP 网络的应用程序时，重要的是只包含和配置那些必需的组件，因为应用程序是整体构建的最终结果，包含大量不必要的网络功能会占用大量有限的内存资源。本章的目的不是百科全书式地介绍 Zephyr 中存在的所有网络功能。相反，重点将放在那些必须理解和掌握才能开始构建有用的面向物联网应用程序的组件上。因此，重点将放在 IPv4 上。IPv6 是更高级课程的主题。所探讨的应用程序将使用 Zephyr 实现的 BSD 套接字 API。使用的开发板将是 STM32 Nucleo 板，即 Nucleo-F767ZI 板，该板搭载 ARM Cortex M7 处理器，并在 SoC（片上系统）中内置了以太网。

## Nucleo-F767ZI 板

STM32F767ZI 微控制器具有 ARM Cortex M7 内核，并拥有 2 MB 闪存和 512 KB SRAM、具有外部中断功能的 GPIO、24 通道 12 位 ADC、12 位 DAC 通道、USART 和 UART 串行外设，以及 I2C 和 SPI 外设。该处理器还包括通用定时器、高级控制定时器、基本定时器、低功耗定时器和看门狗定时器。它还包含 CAN 2.0B、SDMMC、USB 2.0 OTG HS/FS、随机数生成器和以太网外设。

该板具有三个用户 LED、两个按钮（USER 和 RESET）以及一个以太网 RJ45 连接器。

板的图片（图 8-4）及其布局（图 8-5）如下所示。

![](img/600499_1_En_8_Fig5_HTML.jpg)

一幅插图。一个微控制器开发板，标有各种连接器、按钮和其他组件，包括 USB 连接器、以太网 RJ45 连接器、复位按钮等。

图 8-5
Nucleo-F767ZI 板布局

![](img/600499_1_En_8_Fig4_HTML.jpg)

一幅插图。一个带有各种电子元件和连接器的微控制器开发板。

图 8-4
Nucleo-F767ZI 板

## 使用 STM32 Nucleo-F767ZI 板构建和调试 Zephyr 网络编程示例

Zephyr 网络编程示例涵盖了 TCP/IP 网络编程的许多方面，包括 dhcpv4_client、dns_resolve、sockets、ipv4_autoconf、lldp（链路层发现协议）和 telnet。还有一些面向物联网协议的示例，包括 lwm2m_client（轻量级 M2M 客户端）和 mqtt_publisher 示例。

在为各种板构建 Zephyr 网络示例时，可能会出现问题，因为 Zephyr 项目的目标是支持广泛的板，这导致有关单个板“特性和功能”的文档有时有限。在构建和测试网络应用程序时，通常需要进行故障排除并仔细检查诸如 IP 地址和子网掩码的分配（在手动分配 IP 地址的情况下），或者如果地址是自动分配的，则正确设置和配置 DHCP。在真实网络中运行应用程序也需要一些网络配置和故障排除知识。这可能包括处理诸如配置防火墙、网络路由和 NAT（网络地址转换）等问题，以及 IPv4 和 IPv6 配置细节，例如默认网关的 IP 地址和要使用的 DNS 解析器的 IP 地址。

Zephyr 源代码仓库包含全面的网络套接字示例集合，包括演示简单 HTTP 服务器、基本多线程 HTTP 服务器、通过 TCP 和 UDP 运行的 echo 和客户端服务器、HTTP 客户端以及自定义 TCP 套接字客户端示例。本章探讨的示例将是 UDP 和 TCP echo 服务器示例、异步 select 示例和 WebSocket 客户端示例。广义上讲，这些示例对应于介绍 Linux TCP/IP 编程时所涵盖的示例类型。这里的区别在于 Zephyr 应用程序是整体式应用程序，所需的一切都必须构建到应用程序中。历史上，Zephyr 曾集成过 CivetWeb 嵌入式 HTTP 服务器。但是，Zephyr 的 CivetWeb 模块已被弃用并移除。官方给出的原因是在外部模块中维护第三方 Civet 项目的分支存在复杂性。

Zephyr HTTP 服务器模块的要求是它应该与现有的 Zephyr 构建块交互，并支持 ZTest 框架、HTTP、WebSocket、JSON 和 mbedTLS 库，并包含用于套接字、线程和文件系统操作的 POSIX API 支持、Kconfig 和构建系统，以允许调整服务器选项。还需要支持 Zephyr 的可迭代节（Iterable Section），以便更灵活地指定 HTTP 服务和资源。



## BSD Sockets API

BSD Sockets API（POSIX 标准的一部分）是在伯克利设计，与 TCP/IP 协议原始版本的开发相关。

Zephyr 包含了该协议的一个实现，旨在尽可能降低开销。Zephyr BSD Sockets API 采用了一种命名空间约定，即在原生 BSD Sockets API 名称前添加 `zsock_` 前缀，例如，`zsock_socket()` 和 `zsock_close()` 分别对应 BSD 的 `socket()` 和 `close()` 函数。这是为了避免与诸如 `close()` 等名称发生冲突，这些名称可能是 `libc` 或其他 POSIX 兼容库的一部分。可以启用配置选项 `CONFIG_NET_SOCKETS_POSIX_NAMES` 来暴露原生的 POSIX 名称。支持的 BSD 函数包括：`socket()`、`close()`、`recv()`、`recvfrom()`、`send()`、`sendto()`、`connect()`、`bind()`、`listen()`、`accept()`、`fcntl()`（用于设置非阻塞模式）、`getsockopt()`、`setsockopt()`、`poll()`、`select()`、`getaddrinfo()` 和 `getnameinfo()`。

Zephyr 网络 API 的实现尽可能广泛地利用了 POSIX API 的短读/短写特性。这样做是为了最小化开销和代码复杂度。该特性允许诸如在 `SOCK_STREAM` 类型套接字上调用 `recv()` 和 `send()` 时，实际处理（接收或发送）的数据量少于用户请求的数据量。例如，像 `recv(sock, 1000, 0)` 这样的调用可能返回 100，意味着只读取了 100 字节（短读）。要检索剩余的 900 字节，应用程序需要重复调用 `recv()`，直到所有字节都被接收。

## Zephyr 回显服务器示例概述

Zephyr 的 echo-server 示例应用程序实现了一个 UDP/TCP 服务器，它监听传入的 IPv4（如果配置了，也包括 IPv6）数据包（由 echo 客户端发送），并简单地将它们发送回去。此外，可以通过提供合适的 overlay 文件 `overlay-tls.conf` 来配置项目以包含 TLS 1.2 支持。示例代码可以在 Zephyr 仓库 [2] 中找到。尽管回显服务器的概念很简单，但实际代码涵盖了在 Zephyr RTOS 中实现 TCP 和 UDP 服务器应用程序的许多方面。在实际应用中，由于 Zephyr RTOS 所运行的硬件资源受限，并发服务器应用程序的数量可能很少。

该服务器示例的最新版本支持客户端连接到服务器，并且服务器端口号配置为 4242。由于 TCP 和 UDP 端口号是独立的，应用程序将拥有一个 TCP 端口号 4242 和一个 UDP 端口号 4242。

可以通过设置第二块板卡运行 echo 客户端应用程序，或者在 Windows 或 Linux PC 上使用例如 C、C++ 或 Python 实现合适的测试程序来测试回显服务器。

构建服务器的 west 命令类似于以下内容：

```
west build -p -b nucleo_f767zi  
```

并且可以使用命令 `west flash --runner jlink` 将代码烧录到板卡。

通过 USB 串行链路发送到 PuTTY 的板卡启动消息如下：

```
*** Booting Zephyr OS build v2.7.0-rc2-7-g0d538447144c  ***
[00:00:01.560,000]  net_config: Initializing network
[00:00:01.560,000]  net_config: Waiting interface 1 (0x2002260c) to be up...
[00:00:02.051,000]  net_config: Interface 1 (0x2002260c) coming up
```

实际上，该示例是多个部分的示例，因为它还包含了 Zephyr OS Services shell 命令库模块，接下来将对此进行描述。

## Zephyr OS Services 模块

Zephyr OS Services 模块使得创建和部署一个带有用户定义命令集的解释器 shell 成为可能。它可以用于提供比简单按钮和 LED 更复杂的交互和反馈支持。

该模块提供了一个（简化的）类 Unix shell，具有许多有用的特性。这些特性包括支持多个实例、与日志框架协作，以及支持静态（编译时提供）和动态（应用程序在运行时实现）命令。

更多有用的特性包括支持字典命令、使用 Tab 键进行命令自动补全，以及一组有用的内置命令，如 `clear`、`shell`、`colors`、`echo`、`history` 和 `resize`。最近执行的命令可以通过使用上箭头和下箭头键或元键来查看。命令行文本编辑可通过使用左箭头和右箭头键以及退格键、删除键、Home 键和 Insert 键来实现。该模块还支持 ANSI 转义码和多行命令编辑、用于显示命令帮助的处理程序、支持通配符 `*` 和 `?` 的使用，以及支持元键。此外，还支持 `getopt` 和 `getopt_long`。与此模块相关的各种 Kconfig 配置选项可用于仅包含所需功能，从而优化应用程序内存使用。

可以构建支持 Zephyr 网络命令的 shell，以便运行 Linux 命令行网络命令。可用的命令如下面的屏幕截图所示。

Zephyr 仓库中的示例 `zephyr\samples\net\sockets\echo_server` 可用于探索一些 Zephyr shell 网络命令。关于将 Zephyr shell 集成到应用程序中的更多详细信息，请参阅 Zephyr 文档：[`https://docs.zephyrproject.org/latest/services/shell/index.xhtml`](https://docs.zephyrproject.org/latest/services/shell/index.xhtml)。

图 8-6 显示了可用的网络 `net` 子命令。这些子命令在远程设备的网络故障排除中非常有用。

![](img/600499_1_En_8_Fig6_HTML.jpg)

一个终端窗口的截图，显示了网络命令及其描述，包括用于网络内存分配、数据包捕获、DNS 配置、接口信息等的命令。

图 8-6

可用的 net 子命令

同时，图 8-7 中的截图显示了使用 `net iface` 命令获取特定网络接口的详细信息。

![](img/600499_1_En_8_Fig7_HTML.jpg)

一个深色屏幕，显示了以太网连接的网络接口详细信息，包括链路地址、MTU、标志、能力、IPv6 和 IPv4 地址、多播地址以及其他网络设置。

图 8-7

net iface 命令

图 8-8 展示了正在执行的“ping”操作。

![](img/600499_1_En_8_Fig8_HTML.jpg)

一个深色屏幕，显示了向 IP 地址 192.0.2.1 执行 ping 命令的终端输出，三个 ICMP 回显请求均成功响应，往返时间为 0 毫秒。

图 8-8

net ping 命令输出

echo_server 示例 [2] 还演示了如何添加一个示例命令，该示例中包含一个子命令 `quit`。

在 shell 中运行该示例命令会产生以下输出：

```
uart:~$ sample - Sample application commands
sample - Sample application commands
Subcommands:
quit  :Quit the sample application
```

从 PC 向 Nucleo 板卡执行 ping 操作将产生类似如下的输出：



```
> ping 192.0.2.1
正在 Ping 192.0.2.1 具有 32 字节的数据:
来自 192.0.2.1 的回复: 字节=32 时间=1ms TTL=64
来自 192.0.2.1 的回复: 字节=32 时间=1ms TTL=64
来自 192.0.2.1 的回复: 字节=32 时间=1ms TTL=64
来自 192.0.2.1 的回复: 字节=32 时间=1ms TTL=64
192.0.2.1 的 Ping 统计信息:
    数据包: 已发送 = 4，已接收 = 4，丢失 = 0 (0% 丢失)，
往返行程的估计时间(以毫秒为单位):
    最短 = 1ms，最长 = 1ms，平均 = 1ms
>
```

要从 PC 通过 Telnet 连接到 Nucleo 板，命令是 `telnet 192.0.2.1 4242`，这会启动一个 telnet 会话。发送的每个字符都会被回显，例如，输入 abcde 将显示 aabbccddee。

## 研究和逆向工程（必要时）Zephyr 应用程序代码的策略

在阅读并尝试理解和分析 Zephyr 应用程序时，关键在于尝试理解诸如初始化细节、中断处理细节、涉及的线程数量以及这些线程之间的交互等内容。同样重要的是，要了解如何控制对线程间共享资源的访问，以及在访问共享资源时使用阻塞和异步调用的各种方式。

对于复杂的应用程序，将应用程序拆分为其组件，并将这些组件的组合合并到更简单、可以在更简单上下文中分析的局部应用程序中，会很有帮助。

以 echo_server 示例为例，源代码文件包含多个 `#ifdef ... #endif` 部分，可用于控制哪些代码部分包含在项目构建中，哪些被忽略。这里，关注的焦点是 TCP 和 UDP 回显服务器服务，探索 shell 网络子命令，使用基本的 telnet 服务功能，以及实现带有退出菜单选项的 shell 示例命令。为了说明在 PC 上运行的 Python 脚本对于测试与嵌入式设备网络连接性的实用性，我们还将介绍并探索两个 Python 脚本：一个 TCP 回显客户端脚本和一个 UDP 回显客户端脚本。

当构建基本项目（即，不使用项目源目录中任何可用的、可选的覆盖层）并将其刷写到目标板上时，终端（例如，Windows 中的 PuTTY）上显示的输出将类似于以下内容：

```
*** Booting Zephyr OS build zephyr-v3.2.0-2577-gd46b9bd12411 ***
[00:00:03.434,000]  net_config: Initializing network
[00:00:03.434,000]  net_config: Waiting interface 1 (0x20022764) to be up..               .
[00:00:03.930,000]  net_config: Interface 1 (0x20022764) coming up
[00:00:03.930,000]  net_config: IPv4 address: 192.0.2.1
[00:00:04.030,000]  net_config: IPv6 address: 2001:db8::1
[00:00:04.030,000]  net_config: IPv6 address: 2001:db8::1
[00:00:04.030,000]  net_echo_server_sample: Run echo server
[00:00:04.030,000]  net_echo_server_sample: Network connected
[00:00:04.030,000]  net_echo_server_sample: Starting...
[00:00:04.031,000]  net_echo_server_sample: Waiting for TCP connection on port 4242 (IPv6)...
[00:00:04.031,000]  net_echo_server_sample: Waiting for TCP connection on port 4242 (IPv4)...
[00:00:04.031,000]  net_echo_server_sample: Waiting for UDP packets on port    4242 (IPv6)...
[00:00:04.031,000]  net_echo_server_sample: Waiting for UDP packets on port    4242 (IPv4)...
uart:~$ sample
```

与之前探索的一些项目相比，此示例项目的 `prj.conf` 文件相当大。即便如此，它也只尝试包含那些必要的内容，以演示各种感兴趣的特性。对于初始学习，可以通过例如从包含构建中所有 IPv6 选项的配置文件中注释掉它们，来去除各种 IPv6 组件。

`echo_serverprj.cnf` 列表 [3]：

```
