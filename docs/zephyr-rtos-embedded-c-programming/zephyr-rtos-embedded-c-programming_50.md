# This sample is specific to x_nucleo_iks01a2 shield. Enforce -DSHIELD option
set(SHIELD x_nucleo_iks01a2_shub)
find_package(Zephyr REQUIRED HINTS $ENV{ZEPHYR_BASE})
project(x_nucleo_iks01a2_sensorhub)
FILE(GLOB app_sources src/*.c)
target_sources(app PRIVATE ${app_sources})
```

以及项目的覆盖文件，该文件位于 zephyr\boards\shields\x_nucleo_iks01a2\x_nucleo_iks01a2.overlay

其内容如下所示：

```
&arduino_i2c {
hts221@5f {
compatible = "st,hts221";
reg = ;
label = "HTS221";
};
lps22hb-press@5d {
compatible = "st,lps22hb-press";
reg = ;
label = "LPS22HB";
};
lsm6dsl@6b {
compatible = "st,lsm6dsl";
reg = ;
label = "LSM6DSL";
irq-gpios = ; /*D4*/
};
lsm303agr-magn@1e {
compatible = "st,lis2mdl","st,lsm303agr-magn";
reg = ;
label = "LSM303AGR-MAGN";
irq-gpios = ;       /*A3*/
};
lsm303agr-accel@19 {
compatible = "st,lis2dh", "st,lsm303agr-accel";
reg = ;
label = "LSM303AGR-ACCEL";
irq-gpios = ;       /*A3*/
};
};
```

`zephyr\drivers\sensor\lsm6dsl` 目录包含 lsm6dsl 的驱动程序代码。它包含用于传感器功能、SPI 功能、I2C 功能和 I2C 集线器功能的 .h 文件和 .c 文件。最好在查阅相应的数据手册（包含 114 页的技术细节）[7] 时研究此代码，此处不再赘述。应用程序代码文件 `main.c` 如下所示。它遵循经典的嵌入式系统应用程序编程模式：首先初始化系统，然后进入无限的数据采集和显示循环。



```
#include 
#include 
#include 
#include 
#include 
#ifdef CONFIG_LSM6DSL_TRIGGER
static int lsm6dsl_trig_cnt;
static void lsm6dsl_trigger_handler(const struct device *dev, struct sensor_trigger *trig) {
sensor_sample_fetch_chan(dev, SENSOR_CHAN_ALL);
lsm6dsl_trig_cnt++;
}
#endif
#define LSM6DSL_DEVNAME      DT_LABEL(DT_INST(0, st_lsm6dsl))
void main(void) {
#ifdef CONFIG_LSM6DSL_TRIGGER
int cnt = 1;
#endif
#ifdef CONFIG_LSM6DSL_EXT0_LPS22HB
struct sensor_value temp, press;
#endif
#ifdef CONFIG_LSM6DSL_EXT0_LIS2MDL
struct sensor_value magn[3];
#endif
struct sensor_value accel[3];
struct sensor_value gyro[3];
const struct device *lsm6dsl =
device_get_binding(LSM6DSL_DEVNAME);
if (lsm6dsl == NULL) {
printf("Could not get LSM6DSL device\n");
return;
}
/* set LSM6DSL accel/gyro sampling frequency to 104 Hz */
struct sensor_value odr_attr;
odr_attr.val1 = 104;
odr_attr.val2 = 0;
if (sensor_attr_set(lsm6dsl, SENSOR_CHAN_ACCEL_XYZ,
SENSOR_ATTR_SAMPLING_FREQUENCY, &odr_attr) < 0) {
printk("Cannot set sampling frequency for accelerometer\n");
return;
}
if (sensor_attr_set(lsm6dsl, SENSOR_CHAN_GYRO_XYZ,
SENSOR_ATTR_SAMPLING_FREQUENCY, &odr_attr) < 0) {
printk("Cannot set sampling frequency for gyro.\n");
return;
}
#ifdef CONFIG_LSM6DSL_TRIGGER
struct sensor_trigger trig;
trig.type = SENSOR_TRIG_DATA_READY;
trig.chan = SENSOR_CHAN_ACCEL_XYZ;
sensor_trigger_set(lsm6dsl, &trig, lsm6dsl_trigger_handler);
#endif
while (1) { /* Get sensor samples */
#ifndef CONFIG_LSM6DSL_TRIGGER
if (sensor_sample_fetch(lsm6dsl) < 0) {
printf("LSM6DSL Sensor sample update error\n");
return;
}
#endif
/* Get sensor data */
sensor_channel_get(lsm6dsl,
SENSOR_CHAN_ACCEL_XYZ, accel);
sensor_channel_get(lsm6dsl, SENSOR_CHAN_GYRO_XYZ, gyro);
#ifdef CONFIG_LSM6DSL_EXT0_LPS22HB
sensor_channel_get(lsm6dsl,
SENSOR_CHAN_AMBIENT_TEMP, &temp);
sensor_channel_get(lsm6dsl, SENSOR_CHAN_PRESS, &press);
#endif
#ifdef CONFIG_LSM6DSL_EXT0_LIS2MDL
sensor_channel_get(lsm6dsl, SENSOR_CHAN_MAGN_XYZ, magn);
#endif
/* Display sensor data and erase previous data */
printf("\0033\014");
printf("X-NUCLEO-IKS01A2 sensor dashboard\n\n");
/* lsm6dsl accel */
printf("LSM6DSL: Accel (m.s-2):"
" x: %.1f, y: %.1f, z: %.1f\n",
sensor_value_to_double(&accel[0]),
sensor_value_to_double(&accel[1]),
sensor_value_to_double(&accel[2]));
/* lsm6dsl gyro */
printf("LSM6DSL: Gyro (dps):"
" x: %.3f, y: %.3f, z: %.3f\n",
sensor_value_to_double(&gyro[0]),
sensor_value_to_double(&gyro[1]),
sensor_value_to_double(&gyro[2]));
#ifdef CONFIG_LSM6DSL_EXT0_LPS22HB
printf("LSM6DSL: Temperature: %.1f C\n",
sensor_value_to_double(&temp));
printf("LSM6DSL: Pressure:%.3f kpa\n",
sensor_value_to_double(&press));
#endif
#ifdef CONFIG_LSM6DSL_EXT0_LIS2MDL
printf("LSM6DSL: Magn (gauss):"
" x: %.3f, y: %.3f, z: %.3f\n",
sensor_value_to_double(&magn[0]),
sensor_value_to_double(&magn[1]),
sensor_value_to_double(&magn[2]));
#endif
#ifdef CONFIG_LSM6DSL_TRIGGER
printk("%d:: lsm6dsl acc trig %d\n",
cnt++, lsm6dsl_trig_cnt);
#endif
k_sleep(K_MSEC(2000));
}
}
```

## 总结

本章介绍了 Zephyr RTOS 设备驱动模型以及设备树在其中扮演的关键角色。回顾了设备树语法，以及如何使用绑定文件（以 YAML 语法编写）来描述设备树内容必须遵守的规则（包括数据类型）。回顾了基于设备树的设备头文件的生成过程，以及这些文件在实际应用程序中的使用方法。还回顾了 I2C 和 SPI 协议的基础知识，最后探讨了一个涉及使用实际 I2C 传感器设备的应用示例。

# 10. 使用 Renode 构建 Zephyr RTOS 应用程序

在开发相对复杂的嵌入式系统应用时，在实际硬件可用之前就开始开发固件和应用软件会很有帮助。基于所选目标处理器的开发套件很有用，但也有局限性，因为它们可能无法支持实际应用中会用到的所有外设。许多开发套件支持添加（插入）外设，要么是因为它们提供了 Arduino 连接器，可以使用包含所需外设的扩展板，要么是因为它们提供了 PMod [1] 连接器或 Mikroe [2] 连接器，用于连接各种传感器和外设。另一种方法是使用像 Renode 这样的模拟器来模拟目标系统，并在其上开发和测试应用程序代码。

Zephyr RTOS 在物联网嵌入式应用（即涉及多个设备、包含有线和无线通信链路的网络应用）开发中的使用正在迅速增长，这得益于 Nordic、STM、Microchip 和 Silabs 等公司对 Zephyr RTOS 的采用。

越来越多复杂的应用程序正在越来越紧迫的开发期限内被开发出来。其中一些应用除了要满足实时性要求外，还具有安全关键性和安全性要求。因此，有必要在硬件开发的同时，并行开发和测试应用程序代码及相关的固件。

现代的持续集成和持续交付方法依赖于能够自动化测试、版本控制和交付。测试和测试自动化可以受益于像 Renode 这样强大且可扩展的模拟器。

除了用于开发和测试网络化多节点应用外，Renode 还可用于单节点应用的开发，尤其是在实际目标板尚未可用的情况下。

模拟器（Emulator）与仿真器（Simulator）不是一回事。区分两者的一个好方法是想象一个汽车模拟器或飞行模拟器。如果汽车或飞行模拟器真的能把用户从一个地方带到另一个地方，那它就是一个模拟器（Emulator）。

复杂的应用开发可能涉及部分仿真和部分模拟，例如，模拟微控制器内核，但仿真外设、传感器或通信链路。

为了正确理解 Renode 的定位，区分仿真器（Simulator）和模拟器（Emulator）很重要，并要考虑在嵌入式系统应用开发中使用模拟器和仿真器的优缺点。

|  | 模拟器 (Emulator) | 仿真器 (Simulator) |
| --- | --- | --- |
| 目的 | 替代实际设备 | 揭示应用行为 |
| 编码 | 汇编语言和编译的高级语言代码 | 使用仿真器 API 的高级语言 |
| 模拟的环境 | 软件和硬件方面 | 软件的最终行为（用户将体验到的） |
| 性能 | 可能较慢 | 通常运行编译后的代码，因此更快 |
| 用例 | 在详细的内部行为层面进行测试 | 测试外部（可见/可体验的）行为 |

## 仿真器 (Simulator) 用例

*   在目标设备尚未确定、不可用或价格昂贵时开发软件
*   评估应用程序如何与用户或某些外部环境交互时
*   检查使用不同类型外设的效果，例如：
    *   使用具有不同屏幕尺寸和不同屏幕分辨率的 UI（用户界面）设备



## 模拟器使用场景

*   检查应用软件如何与硬件或硬件与操作系统（OS）的组合进行交互
    *   注意：可能无法模拟所有硬件单元。

*   在持续集成测试方法中，例如，当使用敏捷开发方法论时，需要在项目生命周期的早期阶段进行测试

*   基于模拟器的自动化测试使得在开发生命周期过程中并行测试成为可能

*   更强大/深入的调试，涉及测量诸如
    *   CPU 负载

    *   内存消耗

    *   网络负载

## 模拟器与仿真器的优势

*   在测试网络应用性能时节省成本，因为无需实际构建和管理物理网络

*   能够利用云计算的可扩展性和按需付费优势，根据需要扩展规模
    *   以及云部署的相对便利性

*   使用虚拟仿真器和模拟器设备进行测试自动化的便利性

## 模拟器与仿真器的劣势

*   由于模拟器和仿真器是虚拟副本而非实际设备，测试结果可能不完全准确。需要注意可能出现误报和漏报结果。

*   并非所有功能都能用仿真器和模拟器进行测试，例如：
    *   电池性能

    *   CPU 性能

    *   内存消耗

    *   视频和音频质量

    *   涉及 Wi-Fi 和 BLE 网络等的连接问题

    *   色彩显示细节

*   保持与底层物理设备及其外设和驱动程序的同步更新。

## Renode

*   Renode [3] 被设计成一个“全系统仿真器”，可用于多设备的持续集成和持续开发（CI/CD）场景。

*   它能够模拟具有多核和多个异构 CPU 的系统。

*   它支持多种网络协议。

*   它内置了对常用处理器架构（如 ARM、RISC-V、PowerPC 和 x86）的仿真。

*   它是在与硬件无关的环境中探索 Zephyr RTOS 编程的良好环境。

*   Renode 可以使用与生产环境相同的固件，并针对仿真的内核、外设，甚至传感器和执行器运行该固件。

*   由于其广泛的网络支持和多系统仿真能力，它非常适合测试由多个通信设备组成的系统。

*   它使得在硬件准备就绪之前即可开始开发，并在多个目标架构上测试固件成为可能。

*   它实现了更快的迭代周期，因为它避免了将编译后的代码加载到实际目标时固有的闪存加载延迟。

*   由于 Renode 是使用 Mono/C# 框架构建的，它可以在多种工作站操作系统上无需修改即可运行。

*   它专注于嵌入式设备，这与 QEMU 不同，后者更侧重于仿真为使用高级操作系统（例如 Linux 计算机）而设计的系统。
    *   但是，Zephyr 应用程序可以在使用 QEMU 仿真的系统上运行。

## Renode 安装

Renode 使用 C# 实现，在 Windows 上运行需要最新版本的 .Net。

Windows 10 通常已预装 .Net。

在 Linux 系统和 macOS 上，需要最新版本的 Mono（> 5.2）。

在 Windows 上安装 Renode 最简单的方法是从 Renode GitHub 站点下载 `.msi` 安装程序。当在文件资源管理器中点击 .msi 文件启动 Microsoft 安装程序时，会显示一条警告。安装在 Program Files 目录需要管理员权限 `–` 通过在出现的模态对话框中允许安装来激活。

![](img/600499_1_En_10_Fig1_HTML.jpg)

Microsoft Defender Smart Screen 的截图，警告正在运行一个名为 renode1 dot 13 dot1 dot m s i 的无法识别的应用程序，发布者未知。提供了运行或不运行该应用程序的选项。

图 10-1

Renode 设置与安装

![](img/600499_1_En_10_Fig2_HTML.jpg)

Renode 安装向导的截图，欢迎用户并提议在计算机上安装 Renode。用户可以点击“下一步”继续。

图 10-2

Renode 设置与安装（续）

点击“仍要运行”按钮会弹出安装向导的欢迎界面，点击“下一步”按钮会弹出一个用于指定安装目录的对话框，然后点击“下一步”按钮会弹出一个“安装选项”对话框。

![](img/600499_1_En_10_Fig3_HTML.jpg)

提示用户选择 Renode 安装目标文件夹的窗口截图，默认路径设置为 C 冒号斜杠 Program Files 斜杠 Renode。

图 10-3

Renode 设置与安装（续）

再次点击“下一步”按钮会弹出开始安装的对话框。点击“安装”按钮开始安装过程，期间会显示一个带有进度条的对话框。最后，会显示一个确认安装成功的对话框，点击“完成”按钮结束安装过程。

![](img/600499_1_En_10_Fig4_HTML.jpg)

Renode 设置页面的截图。用户会看到安装选项。包括添加到 Path、创建桌面快捷方式和添加开始菜单快捷方式。

图 10-4

Renode 设置与安装（续）

![](img/600499_1_En_10_Fig5_HTML.jpg)

Renode 安装页面的截图。安装程序已准备好安装 Renode。用户可以通过点击“安装”开始安装，或返回查看设置。

图 10-5

Renode 设置与安装（续）

![](img/600499_1_En_10_Fig6_HTML.jpg)

Renode 安装页面的截图。Renode 的安装过程正在进行中，状态栏指示正在发布产品信息。

图 10-6

Renode 设置与安装（续）

![](img/600499_1_En_10_Fig7_HTML.jpg)

Renode 设置页面的截图，显示 Renode 安装向导完成界面，带有一个完成设置的按钮。

图 10-7

Renode 设置与安装（续）

可以通过在终端 shell 窗口中输入 `renode` 命令来启动 Renode。

当前终端将充当 Renode 日志窗口，并会弹出一个新窗口用于“监视器”`–` Renode 的 CLI（命令行界面）。

```
PS C:\> renode
15:01:46.3231 [INFO] Loaded monitor commands from: C:\Program Files\Renode\scripts/monitor.py
```

![](img/600499_1_En_10_Fig8_HTML.jpg)

Renode 命令的截图。PowerShell 窗口命令导航到 Renode 目录并指示已加载监视器命令。

图 10-8

使用 renode 命令启动 Renode

![](img/600499_1_En_10_Fig9_HTML.jpg)

Renode 应用程序界面的截图，版本为 1 dot 13 dot 1 dot 21690，带有一个提示符。

图 10-9

Renode 监视器窗口

在监视器提示符下输入 help 将列出可用命令。



输入 help <某个命令> 将提供关于该命令的一些帮助信息，例如：

```
start [ s ]
启动仿真。
用法：
start - 启动整个仿真
start @path - 执行脚本并启动仿真
```

Renode CLI 外壳具有以下功能：

*   当使用不正确或不完整的参数时，打印命令的帮助字符串。

*   基本的自动补全
    *   按一次 Tab 键即可补全当前命令。

*   按 Tab 键将显示所有可用的建议。

*   当提供文件参数时，`@` 符号表示文件的路径，例如 `@/path/to/script.resc`。

![](img/600499_1_En_10_Fig10_HTML.jpg)

一张 Renode 应用程序界面的截图，显示了可用命令及其描述。

图 10-10

Renode 命令

常用的 Renode 命令有单字母缩写，例如：

```
start - s
quit - q
```

与 Bash 类似，在 Renode 中：

*   监视器 CLI 具有命令历史记录（上/下箭头）和交互式搜索（Control-r），这加快了重新执行先前命令的速度。

*   也支持使用 Control-Shift-v 以及右键单击上下文菜单进行粘贴。

*   Control-c 会清除当前命令并返回到一个干净的命令提示符。

## Renode 脚本

Renode 是一种脚本语言。

*   最简单的脚本是单行的 Renode 命令。

*   脚本可以通过组合命令来构建。

*   反过来，脚本可以包含命令和其他脚本。

Renode 脚本涉及创建和运行单个仿真（客户）平台或网络化平台集合的仿真。

Renode 命令可用于与仿真机器的外部接口（外设）进行交互，例如 UART 或以太网控制器。

当以交互方式运行 Renode 时，用户通常会通过一系列命令来创建仿真，这些命令构建、配置并连接相关的仿真（客户）平台（称为“机器”）。

这通常通过嵌套的 `.resc` 脚本来完成，这些脚本有助于封装此活动中一些可重复的元素（通常，用户希望在多次运行之间反复创建相同的平台，甚至完全通过脚本控制执行）。

当仿真创建完成并且所有必要的元素（例如，要执行的二进制文件）都已加载后，就可以启动仿真本身了——为此，需要在监视器中输入 `start` 命令。

此时，可以在日志窗口中看到关于仿真环境运行的大量信息，提取额外信息，并使用监视器（或诸如 Wireshark 之类的插件）操纵正在运行的仿真——以及与仿真机器的外部接口（如 UART 或以太网控制器）进行交互。

Renode 脚本可以保存在文件中，这些文件通常具有 `.resc` 扩展名。

可以使用 `include` 命令加载脚本，例如：

*   Renode 框架可用于设置和配置各种要仿真的嵌入式系统。

*   Renode 学习曲线较陡峭，这里仅使用与示例嵌入式系统目标平台相对应的少数脚本。

*   在 Renode 中运行的 Zephyr 应用程序的构建方式，就好像它们的目标是真实的嵌入式系统板一样，然而
    *   编译后的代码在仿真设备上运行，输出日志可用于研究应用程序的实际运行情况。

    *   这使得可以专注于 Zephyr RTOS 编程，而无需担心将编译后的代码烧录到目标设备并在其上运行。

```
include @/path/to/script.resc
```

## 使用 Renode 仿真 Zephyr 应用程序需要什么？

*   处理器内核的仿真器

*   各种设备和外设的某种仿真
    *   当外设状态改变时，发出某种文本消息（例如，日志消息）

    *   使用某种图形“动画”/“可视化”来说明外设，例如 LED、输入引脚的值或舵机的位置
        *   然而，执行此操作的代码需要显式实现，通常使用 `C#`，因为 Renode 本身是一个 `C#` 应用程序。

*   为那些没有 Zephyr 设备驱动程序实现的设备实现实际的设备驱动程序

## Zephyr 支持且 Renode 也支持的开发板和处理器

Renode 网站有一个由 CI（持续集成）运行生成的仪表板，该仪表板构建 Zephyr RTOS 中支持的所有开发板，并尝试在 Renode 中运行它们。

图 10-11 显示了仪表板网页（[`https://zephyr-dashboard.renode.io/`](https://zephyr-dashboard.renode.io/)）。

![](img/600499_1_En_10_Fig11_HTML.jpg)

一张 Renode Zephyr 仪表板的截图，显示了各种二进制文件和架构的状态矩阵，大多数测试标记为通过。

图 10-11

Renode 仪表板

重点将放在为 nRF52840 DK 开发套件板构建的应用程序上。nRF52840 DK 板的 Renode 仪表板信息如图 10-12 所示。

![](img/600499_1_En_10_Fig12_HTML.jpg)

一张 nRF52840 DK 开发板的文档页面截图，包含 Hello World 示例以及其他软件模块，如 Shell 模块、Philosophers 和 TensorFlow Lite Micro。

图 10-12

Renode 仪表板 – nRF52840 DK 板的信息

运行示例应用程序产生的 UART 输出可以显示在仪表板处理器网页的 UART 输出窗口中。

![](img/600499_1_En_10_Fig13_HTML.jpg)

一张 UART 输出的截图，显示了 Zephyr OS 启动并输出一条针对 nRF52840 DK 开发板的 Hello World 消息。

图 10-13

Renode 为 nRF52840 DK 板运行的 Hello World 示例

点击“外设”选项卡可提供关于 Renode 仿真中支持的各种设备外设的信息。

![](img/600499_1_En_10_Fig14_HTML.jpg)

nRF52840 开发板的外设列表，包括 USB、QSPI、SPI、GPIO、加密和中断控制器，以及相关的地址和供应商。

图 10-14

Renode – 仿真中可用的受支持仿真外设

点击 Zephyr（蓝色风筝）图标会调出 Zephyr 设备驱动程序源代码。

点击“外设”选项卡表格第二列中的链接（如果存在）将调出用 C# 编写的仿真器代码，例如，用于 `uart0` 的代码。

![](img/600499_1_En_10_Fig15_HTML.jpg)

一张来自 Renode 基础设施的代码截图，展示了用 C# 实现的 UART 外设。

图 10-15

Renode – UART 驱动仿真的 C# 源代码

研究设备驱动程序源代码和仿真器源代码是学习如何为新设备编写驱动程序代码以及如何为这些设备编写仿真器代码的好方法。



## 构建 nRF52840 DK 应用并在 Renode 中运行

“哲学家就餐”示例是一个广泛使用的场景，用于演示多线程以及“死锁的可能性”。

它是用于测试目标板及其 Renode 仿真的示例之一。当该示例在 Renode 中运行时，结果会显示在 Renode 板卡仪表盘中。

可以通过手动输入相应的监视器命令，在 Renode 中运行哲学家就餐示例。之后，这些命令可以收集在一起，形成一个 Renode 脚本。

第一步是使用 Zephyr 的 west 工具为特定的目标板构建哲学家就餐演示，例如：

```
west build -b nrf52840dk_nrf52840 -p=auto --force -d \ dining_philosophers_demo ./zephyr/samples/philosophers
```

west 工具会创建一个构建目录，项目将在其中构建。

如果一切顺利，该目录下将包含一个 `zephyr` 子目录，其中存放着编译好的应用程序，名为 `zephyr.elf`。

要在 Renode 中运行应用程序代码，需要启动 renode，然后在监视器窗口中输入单个命令，或者调用包含多个命令的 renode 脚本文件。

在包含 renode 的目录中，运行 `renode` 命令，这将打开 renode 监视器窗口。

当命令输入到监视器窗口时，输出会写入启动 renode 的 PowerShell 窗口。

在 renode 中运行仿真的基本模式如下：

1.  创建一台机器（如果你不提供显式名称，则会自动生成一个，例如 `machine-0`）`mach create.`

2.  为目标设备加载 renode 平台描述 `machine, LoadPlatformDescription @platforms/cpus/nrf52840.repl.`

3.  加载要在 renode 仿真器中运行的二进制文件 `sysbus LoadELF @C:\ncs\dining_philosophers_demo\zephyr\zephyr.elf.`

4.  显示用于显示 uart 消息的 uart 控制台：
    *   `showAnalyzer sysbus.uart0`

5.  使用 `start` 命令启动仿真。

6.  注意：可以使用 `pause` 命令暂停仿真。

以下屏幕截图展示了运行仿真的过程。

![](img/600499_1_En_10_Fig16_HTML.jpg)

Renode 终端截图，显示了 nRF52840 平台的各种系统日志和调试信息。

图 10-16

运行应用程序时的 PowerShell 控制台输出

![](img/600499_1_En_10_Fig17_HTML.jpg)

Renode 终端截图，显示了加载平台描述、加载 ELF 文件以及启动和暂停仿真的命令。

图 10-17

运行应用程序时的 Renode 监视器控制台输出

![](img/600499_1_En_10_Fig18_HTML.jpg)

Renode 终端截图，运行哲学家就餐演示，显示了每位哲学家的状态和执行时间。

图 10-18

运行应用程序时的 Renode UART 终端窗口输出

## 总结与下一步

本章概述了 Renode 及其在开发和测试 Zephyr 应用程序中的实用性。Renode 是一个庞大而复杂的工具，学习曲线陡峭。值得探索的领域包括使用 C# 创建设备和外设的仿真 [4]，以及利用 Renode 集成的 Robot 框架测试套件 [5] 开发自动化测试流程。Renode 提供了多种 Python 钩子 [6]。Python 可用于仿真简单设备，并且可以从 Renode 命令行监视器调用 Python 脚本。

# 11. 理解并在应用开发中使用 Zephyr ZBus

## Zephyr ZBus

ZBus 与 Linux 系统中使用的 DBus 有许多共同的概念。DBus 关注的是运行在不同虚拟内存空间中的进程之间的通信，而 ZBus 关注的是 Zephyr RTOS 线程之间的通信。

ZBus 的底层模式是观察者模式，其中一个线程可以向所有对接收此类消息感兴趣的观察者广播消息。ZBus 也可用于多对多的通信目的。ZBus 支持的通信模式是发布/订阅和消息传递。基于 ZBus 的通信利用共享内存，本质上可以是同步或异步的。

ZBus 的基本抽象是通道。Zephyr 线程向通道发布消息并从通道读取消息。线程也可以观察通道，并在通道被修改时从总线接收通知。

ZBus 架构的概念性说明如图 11-1 所示。

![](img/600499_1_En_11_Fig1_HTML.jpg)

一个框图，显示了连接到传感器、定时器、LED 和 NET 的应用逻辑，并与 Z 总线交互。Z 总线有多个通道，从通道 1 到 N。

图 11-1

ZBus 架构的概念性概览

使用 ZBus 的应用逻辑与硬件无关。应用程序线程通过此总线与其他线程通信。通过 ZBus 相互通信的线程无需了解彼此的细节。从这个意义上说，线程之间是解耦的。



## ZBus 架构

ZBus 的架构如下图所示，包含以下组成部分：

*   一组通道，每个通道具有唯一的标识符和控制元数据信息
*   一个虚拟分布式事件分发器（VDED），提供向观察者发送通知的总线逻辑
*   线程（订阅者线程）和回调（监听者线程），负责从总线发布、读取和接收通知

如图 11-2 所示。

![](img/600499_1_En_11_Fig2_HTML.jpg)

ZBus 架构包含多个线程和一个订阅者。ZBus 包含带有元数据和消息的通道，每个通道连接到相应的监听者回调。

图 11-2

ZBus 架构示意图

可在通道上执行的 ZBus 操作包括发布、读取和订阅。

发布和读取不能在 ISR（中断服务例程）上下文中使用，因为底层操作可能会阻塞。这是因为发布和复制涉及互斥锁步骤，随后是对共享内存区域进行内存拷贝。

ZBus 观察者的注册可以是静态的，也可以是动态的。静态观察者注册在编译时定义，且无法移除。但可以通过调用 `zbus_obs_set_enable()` 方法来抑制它。动态观察者注册可以根据需要在运行时添加和移除。

Zephyr 文档提供了一个在基于传感器的应用中使用 ZBus 的典型示例。该示例的场景如图 11-3 所示。

![](img/600499_1_En_11_Fig3_HTML.jpg)

一个包含线程的 ZBus 系统包括传感器线程、核心线程和一个 LoRa 线程。ZBus 处理诸如启动触发、传感器数据、有效载荷和传输等任务。它还包含一个定时器、一个工作队列和一个闪烁回调。

图 11-3

ZBus 使用场景示例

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
NULL,                                           /* 验证器 */
NULL,                                           /* 用户数据 */
ZBUS_OBSERVERS(my_listener, my_subscriber), /* 观察者 */
ZBUS_MSG_INIT(.x = 0, .y = 0, .z = 0)           /* 初始值 {0} */
);
```

实际上，每个 ZBus 通道都关联有一个 `zbus_channel` 结构体，其中包含控制通道访问和使用所需的信息。

*   `name –` 通道名称
*   `message_size –` 通道消息的大小
*   `user_data –` 可用于扩展 ZBus 功能的数据，但使用此字段前必须先声明通道
*   `message –` 指向消息的引用，该引用指向存储消息的实际共享内存区域
*   `validator –` 指向消息验证器函数的函数指针，该函数将在实际发布消息之前执行验证
    *   无效消息将不会被发布。
*   如果此字段为空，则每条消息都将被视为有效。
*   `mutex –` 指向访问控制互斥锁的指针，用于避免访问通道时的竞态条件
*   `observers –` 通道观察者列表，可以为空，也可以包含任意顺序混合的监听器和订阅者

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

在 `acc = zbus_chan_const_msg(chan);` 之后，`acc` 直接指向该消息。

在前面的示例中，访问了消息数据结构中的字段，这里是 `acc->x, acc->y, acc->z`，然后将它们用作 `LOG_DBG` 的参数。

Zephyr 提供了以下用于定义监听器和订阅者的实用宏。

`ZBUS_LISTENER_DEFINE` 用于定义监听器，`ZBUS_SUBSCRIBER_DEFINE` 用于定义订阅者。

`ZBUS_SUBSCRIBER_DEFINE(_name, _queue_size)` 定义并初始化一个订阅者。

它通过初始化定义订阅者的 `struct zbus_observer` 实例，来定义一种订阅者类型的观察者以及订阅者将异步接收通知的消息队列。

`_name` 是订阅者名称。

`_queue_size` 是通知队列的大小。

`ZBUS_LISTENER_DEFINE(_name, _cb)` 定义并初始化一个监听器，通过初始化定义观察者的 `struct zbus_observer` 实例，提供监听器被通知时要使用的回调函数。

`_name` 是监听器的名称。

`_cb` 是回调函数。

`struct zbus_observer` 结构体的源代码包含大量 Doxygen 文档，可以通过定义 DOXYGEN 来有条件地包含这些文档。这些与条件包含 `#if defined(__DOXYGEN__)` 关联的文档代码，在后续的大多数代码片段中都被编辑掉了。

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

可能的返回值是成功时返回 0，或返回以下错误值之一：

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

```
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

```
static bool print_channel_data_iterator(const struct zbus_channel *chan, void *user_data) {
int *count = user_data;
LOG_INF("%d - 通道 %s:", *count, zbus_chan_name(chan));
LOG_INF("      消息大小: %d", zbus_chan_msg_size(chan));
LOG_INF("      观察者:");
++(*count);
struct zbus_channel_observation *observation;
for (int16_t i = *chan->observers_start_idx, limit = *chan->observers_end_idx;
i obs->name);
}
struct zbus_observer_node *obs_nd, *tmp;
SYS_SLIST_FOR_EACH_CONTAINER_SAFE(chan->observers, obs_nd, tmp, node) {
LOG_INF("      - %s", obs_nd->obs->name);
}
return true;
}
static bool print_observer_data_iterator(const struct zbus_observer *obs, void *user_data) {
int *count = user_data;
LOG_INF("%d - %s %s", *count, obs->queue ? "订阅者" : "监听器", \ zbus_obs_name(obs));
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

```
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

在本节中，探讨的 Zephyr 仓库 ZBus 示例是在 nRF52840 DK 板上运行的。

最后一节探讨了一个原型控制器应用程序，该应用程序涉及一个传感器、一个执行器和一个 Wi-Fi 网络控制器。它使用 nRF70002 DK，并展示了如何扩展或重构 Zephyr Wi-Fi 章节中的一些示例，以利用 ZBus 框架。



## Zephyr ZBus Hello World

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

```
