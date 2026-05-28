# 3. Zephyr RTOS 应用开发环境与 Zephyr 应用构建原理

Zephyr 应用可以通过两种方式开发：一种是基于命令行的方式，使用 `west` 和 `CMake` 等工具；另一种是使用集成开发环境，例如安装了适用于 Zephyr 应用开发的合适扩展的 Microsoft `VS Code`。在目标平台层面，可以选择将代码下载并运行到实际的目标板上，也可以使用 `Renode` 或 `QEMU` 等模拟器。本章将介绍开发环境的搭建，下一章将介绍如何使用模拟目标环境 `Renode` 和 `QEMU` 进行应用开发。

本章将介绍 Zephyr RTOS 应用开发环境的搭建。Zephyr 已被整合到 Nordic Semiconductor 的应用开发平台 nRF Connect SDK [5] 中。nRF Connect SDK 包含了 Zephyr 框架，以及 Nordic Semiconductor 为其处理器系列开发的额外库和示例。nRF Connect SDK 也可用于开发针对非 nRF 处理器的应用。

Zephyr 拥有一个名为 Zephyr SDK [6] 的软件开发工具包，其中包含了 Zephyr 所支持的处理器架构的工具链，以及一些主机工具，例如自定义的 `QEMU` 和 `OpenOCD`。

Zephyr RTOS 应用开发可以利用拥有合适插件的 IDE，包括 `Eclipse` 和 Microsoft `VS Code`。`VS Code` 拥有 Zephyr SDK 和 nRF Connect SDK 的插件，并且被 Zephyr 应用开发者广泛使用。

当然，也可以遵循“老派”做法，使用 `vim` 和 `emacs` 等文本编辑器编写代码，然后使用 `west` 构建和烧录应用。本文将探讨如何搭建 `VS Code` 和经典命令行开发环境。在后续章节中，将介绍如何搭建基于 `QEMU` 和 `Renode` 的模拟器/仿真器开发环境。对于任何特定的环境搭建，通常首先会构建一些标准示例应用，以检查安装和配置是否正确。探索这些基础示例将有助于初步了解 Zephyr RTOS 应用构建过程的理念和思路。

在 Zephyr 应用构建过程中使用的工具（如 `CMake` 和 `Ninja`）的复杂细节，在此阶段将“略过”，仅介绍“必要细节”。`CMake` 可以被视为一种 DSL（领域特定语言）工具。它使用 C++ 实现，内嵌了大量关于 C 和 C++ 编译器的知识，其主要目的是生成 make 文件或 Ninja 文件，然后分别使用 `make` 和 `ninja` 命令来驱动构建过程。对于希望更深入学习 `CMake` 的读者，Craig Scott 的《Professional CMake: A Practical Guide》（现已出版至第 15 版）是一个很好的起点 [1]。`Ninja` 和 `Make` 之间的类比关系是：“Ninja 之于汇编语言”就如同“Make 之于高级编程语言”。在构建大型复杂项目时，`Ninja` 被开发为比 `Make` 更快的构建工具。其初衷是让开发者使用 `CMake` 等工具来生成 Ninja 构建脚本，而不是手动编写这些脚本。要深入了解 `Ninja`，需要查阅官方 Ninja 文档 [2]。

对于大型复杂项目，相应的 CMake 文件可能会变得相当复杂，因为它们通常是通过包含来自项目不同部分的 CMake 片段来构建的。Zephyr 项目就是如此。应用目录中的 CMake 文件通常很小。实际驱动构建的 CMake 文件是通过“引入”Zephyr 源代码树其他部分的 CMake 文件来构建的。`CMake` 具有用于生成详细输出的命令行选项（在构建 Zephyr 应用时会产生大量输出），可以通过 `--trace`、`--trace-expand` 和 `--trace-source=some_cmake_source` 等命令行选项来调用。在尝试理解 `CMake` 在构建 Zephyr 应用中的用法时，一个好的方法是学习如何“阅读和理解”CMake 文件，然后逐步探索各种 Zephyr CMake 文件。

## 在 Microsoft Windows 上搭建 Zephyr SDK 命令行界面（CLI）开发环境

在最新版本的 Windows 10 或 Windows 11 上安装 Zephyr 的基本步骤已在 Zephyr 项目入门指南中说明。Zephyr 项目的依赖项包括 `CMake`（3.20 或更新版本）、`Python`（3.8 或更新版本）以及 Devicetree 编译器（1.4.6 或更新版本）。通过使用适用于 Windows 的 Chocolatey 包管理工具（[`https://docs.zephyrproject.org/latest/develop/getting_started/index.xhtml`](https://docs.zephyrproject.org/latest/develop/getting_started/index.xhtml)），可以大大简化这些依赖项的安装。

Chocolatey 网站提供了易于遵循的安装说明（[`https://chocolatey.org/install`](https://chocolatey.org/install)）。然后，可以使用 Chocolatey 可执行文件 `choco`，在具有管理员权限的 `cmd.exe` 终端窗口中运行以下命令来安装所需的包：
```
choco install cmake --installargs 'ADD_CMAKE_TO_PATH=System'
choco install ninja gperf python git dtc-msys2 wget unzip
```

然后，可以在以普通用户身份运行的 `cmd.exe` 窗口中安装 Zephyr SDK 及相关工具。如果在运行多个 Python 版本并用于开发其他项目的工作站上安装，那么最好使用自定义的 Python 虚拟环境来处理构建 Zephyr 应用程序所需的各种 Python 包。这可以在 `cmd.exe` 或 PowerShell 中完成。

在 Python 虚拟环境中安装需要创建并激活 Python 虚拟环境。可以通过切换到目标目录并按如下方式创建虚拟环境（venv）：
```
cd %HOMEPATH%
python -m venv zephyrproject\.venv
```

激活虚拟环境的命令在 `cmd.exe` 中是 `zephyrproject\.venv\Scripts\activate.bat`，在 PowerShell 中是 `zephyrproject\.venv\Scripts\Activate.ps1`。

一旦 `venv` 被激活，shell 提示符将以 `(.venv)` 为前缀。可以随时通过运行 `deactivate` 命令来停用虚拟环境。

虚拟环境在停用后，或者在启动一个新的 shell 窗口进行工作时，需要重新激活。

设置好可用的 `Python` 环境后，下一步是安装 `west` 工具。`west` 是一个 Python 包，可以使用 `pip` 通过以下命令安装：
```
pip install west
```

安装完成后，可以使用 `west` 获取 `zephyr` 源代码，如下所示：
```
west init zephyrproject
cd zephyrproject
west update
```

下一步是将 Zephyr CMake 包导出到 CMake 用户包注册表。这是必需的，以便 `CMake` 能够下载构建 Zephyr 应用程序所需的样板代码。
```
west zephyr-export
```

`CMake` 是一个功能强大且复杂的工具，学习曲线陡峭。幸运的是，在开始 Zephyr 应用程序编程并使用 `west` 以及 Zephyr 源代码附带的各个示例时，只需具备基本的 `CMake` 知识就能取得很大进展。

Zephyr 本身有许多 `Python` 包依赖项，这些依赖项列在文本文件 `scripts\requirements.txt` 中。可以通过运行以下命令来安装必要的包：
```
pip install -r %HOMEPATH%\zephyrproject\zephyr\scripts\requirements.txt
```

安装过程的最后一步是安装 Zephyr 软件开发工具包（SDK）本身。SDK 包含 Zephyr 支持的每种架构的工具链。每个工具链都包含编译器、汇编器、链接器以及构建 Zephyr 应用程序所需的其他程序。SDK 还提供主机工具，例如自定义的 `QEMU`（快速模拟器）和 `OpenOCD`（开源片上调试器）构建版本，以及可用于模拟、烧录和调试 Zephyr 应用程序的软件烧录工具。

要测试安装，请构建一个基本示例，例如针对特定目标板的 LED 闪烁示例。构建命令模板为：
```
cd %HOMEPATH%\zephyrproject\zephyr
west build -p always -b  samples\basic\blinky
```
其中，板名称是特定目标板的名称。

# Zephyr 开发入门

命令`west boards`可用于获取 Zephyr 支持的所有板的列表。在构建命令中，`-p`选项用于始终强制进行全新构建。`-p auto`选项将使`west`使用启发式方法来判断是否需要全新构建。

成功构建后，可以使用以下命令将可执行文件烧录到板中：

```
west flash
```

对于某些板，为了能够成功烧录，可能需要安装一些额外的主机工具。

### 开发板与开发套件的选择

选择哪款开发板入门，可能取决于您的长期兴趣和目标。如果您对开发 BLE（低功耗蓝牙）应用感兴趣，那么基于 Nordic Semiconductor`nRF52`或`nRF53`处理器的开发板，例如`nRF52840 DK`或`nRF5340 DK`，值得考虑。这些开发板价格相对低廉且支持良好。其他价格更低的`nRF52840`开发板包括 Adafruit`nRF52840 ItsyBitsy`和 SparkFun`Pro nRF52840 Mini`蓝牙开发板。`BBC Microbit v2`也值得考虑，特别是如果您打算用它来教授更年轻的学生。它不仅对使用 MakeCode 进行积木式编程和使用 MicroPython 进行 Python 编程有良好支持，还可以用于教授 C 语言编程和 RTOS 编程。

主要不针对 BLE 的低成本 ARM Cortex M 处理器开发板是各种 STM32 Nucleo 开发板。这些开发板具有兼容 Arduino 的排针，并且支持良好。ST 公司还生产各种 Arduino 排针格式的扩展板，提供各种额外功能，例如用于直流电机和步进电机的电机驱动控制板，以及带有 MEMS（微机电系统）和环境传感器的扩展板。STM Nucleo 开发板价格实惠，非常适合学习和原型设计。针对不同的 STM32 处理器，有相应的 Nucleo 开发板。例如，图 3-1 展示了 Nucleo-F401RE。

![一张 Nucleo F401RE 开发板的照片。它包含一个 ARM 微控制器、电阻、电容、连接器，以及编程和调试接口。](img/600499_1_En_3_Fig1_HTML.jpg)
图 3-1 Nucleo-F401RE

对于涉及各种无线网络协议的物联网应用原型设计，ST 公司生产了诸如`B-L475E-IOT01A`物联网节点探索套件之类的开发板，该套件包含蓝牙 V4.1、符合 802.11 b/g/n 标准的 Wi-Fi 和动态 NFC 标签模块，其图像如图 3-2 所示。

![一张 STM B-L475E-IOT01A 开发板的照片。它包含一个 STM32L475 ARM 微控制器、额外的 IC、用于编程和供电的 USB 连接，以及各种其他电子元件，如电阻、电容和二极管。](img/600499_1_En_3_Fig2_HTML.jpg)
图 3-2 STM B-L475E-IOT01A 探索套件

谈到低成本的开发和原型设计板，Feather 板型是值得了解的。Zephyr RTOS 支持的 Feather 开发板包括 Adafruit Feather M0 Basic Proto、Adafruit Feather M0 LoRa、Adafruit Feather nRF52840 Express 和 Adafruit Feather STM32F405 Express。图 3-3 展示了一块 STM32F405 开发板。

![一张 Adafruit Feather STM32F405 Express 开发板的照片，其核心是一个 ARM 微控制器，周围环绕着电容、电阻等元件，以及用于编程和供电的 USB 接口。](img/600499_1_En_3_Fig3_HTML.jpg)
图 3-3 Adafruit Feather STM32F405 Express 开发板

一种可与符合 Feather 板型的开发板配合使用的实用原型设计技术是 Feather Click Shield，它使得可以将各种 Mikroe “Click 板” 连接到 “Feather” 开发板上。图 3-4 和 3-5 分别展示了一个裸板 Feather Click Shield 和一个已装配元件的 Feather Click Shield。Mikroe 开发了种类繁多的 “Click 板”，这些板的连接器可以在各种嵌入式系统开发套件中找到。

![一张 Feather Click Shield 板的照片，该板设计用于连接两个 MikroBus 插座，并可添加众多提供各种功能（如无线连接、传感器集成和电机控制）的 Click 板。](img/600499_1_En_3_Fig4_HTML.jpg)
图 3-4 Mikroe Feather Click Shield

![一张 Feather Click Shield 在实际设置中的照片，连接了开发板和附加模块，扩展了主板的性能，并连接了带有传感器的配件。](img/600499_1_En_3_Fig5_HTML.jpg)
图 3-5 已装配元件的 Feather Click Shield

乐鑫 ESP32 处理器广泛应用于嵌入式 Wi-Fi 和 BLE 应用中，部分原因是其成本相对较低。Zephyr 对 ESP32 有良好支持，出于学习目的，像 SparkFun ESP32 Thing 和 SparkFun ESP32 IoT 这样的开发板是入门的好选择。

最后，在介绍 Zephyr SDK 支持的嵌入式处理器时，如果不提及基于 RISC-V 处理器的系统，那将是不完整的。RISC-V 的重要性在于，与设计基于 ARM 处理器核心的系统相比，RISC-V 的核心设计和指令集是完全开源的。RISC-V 也隶属于 Linux 基金会。RISC-V 处理器架构有 32 位和 64 位两种。可与 Zephyr RTOS 配合使用的 32 位 RISC-V 开发板包括 SiFive 的 HiFive1 Rev B 开发套件和 SparkFun 的 RED-V SiFive RISC-V REDBOARD，如图 3-6 所示。乐鑫还开发了 ESP32-C3 处理器，该处理器采用 RISC-V 核心。此外，Nordic Semiconductor 已开始推出包含 ARM Cortex M33 和 RISC-V 处理器核心的多处理器系列芯片 nRF54H20。

![一张 SparkFun RED-V Red Board 的照片，该板基于 RISC-V 架构。它包含各种用于接口连接和编程的排针和组件。](img/600499_1_En_3_Fig6_HTML.jpg)
图 3-6 SparkFun 的 RED-V SiFive RISC-V REDBOARD

### 使用基于 Microsoft VS Code 的 IDE 搭建 nRF Connect SDK 开发环境

Nordic Semiconductor 的 nRF Connect SDK 基于 Zephyr RTOS SDK。本质上，它增加了许多专门针对 Nordic Semiconductor 处理器的额外库和示例。该 SDK 集成了 Zephyr RTOS SDK，因此也可用于开发针对 Zephyr RTOS SDK 支持的其他板卡的 Zephyr RTOS 应用程序。Nordic Semiconductor 还开发了一款桌面应用程序`nRF Connect for Desktop`，它极大地简化了用于开发 Zephyr RTOS 应用程序的 IDE 的安装和设置。该程序最初为 Microsoft Windows 开发，现在也有适用于 Linux 和 Mac OS X 的版本。

`nRF Connect for Desktop`可从 nordicsemi 网站下载（见图 3-7）：[`www.nordicsemi.com/Products/Development-tools/nRF-Connect-for-desktop/Download#infotabs`](http://www.nordicsemi.com/Products/Development-tools/nRF-Connect-for-desktop/Download%2523infotabs)。

![软件下载页面的截图，专门针对 Windows 32 位和 64 位系统的 nRF Connect 安装程序，这是一个用于配置和使用无线开发套件的工具。](img/600499_1_En_3_Fig7_HTML.jpg)
图 3-7 nRF Connect for Desktop 下载

`nRF Connect for Desktop`框架是一个跨平台工具框架，通过提供用于监控、测量、优化和编程应用程序的应用，来促进在 nRF 设备上进行开发。它主要面向与 Nordic 开发套件和加密狗配合使用。

可使用`nRF Connect for Desktop`安装的应用包括：用于蓝牙低功耗连接测试的蓝牙低功耗应用、用于对蓝牙低功耗设备执行测试的直接测试模式应用，以及用于在 Linux 计算机上设置 nRF Connect SDK 和工具链的入门助手应用。对于 Mac 和 Windows 开发平台，则有工具链管理器应用。

其他应用还包括 `LTE` 链路监视器应用（这是一个调制解调器客户端应用，使用 `AT` 命令监视 `LTE` 调制解调器/链路状态和活动）和功耗分析器应用（与 Nordic 功耗分析套件配合使用，用于分析和导出电流消耗测量值）。

最后，还有用于对 Nordic SoC 进行编程的编程器应用、用于扫描 2.4 GHz 频谱的 `RSSI` 查看器应用，以及用于在 `Windows` 和 `Mac` 开发工作站上管理 `nRF Connect SDK` 和工具链版本的工具链管理器应用。

工具链管理器负责安装所需的依赖项，即 `Zephyr SDK`、`CMake`、`dtc`（设备树编译器）、`Git`、`gperf`、`ninja`、`Python` 和 `west`。

工具链管理器会将所有 `Python` 依赖项安装到工具链管理器应用的本地环境中。这些依赖项包括 `anytree`、`canopen`、`cbor2`、`click`、`cryptography`、`ecdsa`、`imagesize`、`intelhex`、`packaging`、`progress`、`pyelftools`、`pylint`、`PyYAML`、`west` 和 `windows-curses`（仅在 `Windows` 上安装时）。不用担心，没有必要理解并能使用所有这些工具。`nRF Connect SDK` 和 `Zephyr SDK` 广泛使用 `Python` 脚本来管理和构建 `Zephyr RTOS` 应用程序。

安装 `nRF Connect for Desktop` 后，可以通过滚动到工具链管理器应用条目并单击“安装”按钮来安装工具链管理器（见图 3-8）。

![img/600499_1_En_3_Fig8_HTML.jpg](img/600499_1_En_3_Fig8_HTML.jpg)
图 3-8：工具链管理器界面的截图，列出了不同的应用程序和实用工具，如 `LTE` 链路监视器、功耗分析器和编程器，这些工具可供安装以支持使用 `nRF SDK` 的开发任务。

Nordic 的建议是使用工具链管理器在 `Windows`、`Ubuntu (20.04)` 和 `macOS` 机器上下载、安装和卸载 `nRF Connect SDK`。

安装程序会检查 `nRF Connect for Desktop` 的依赖项（`Segger J-link`、`Nordic` 驱动程序和 `Microsoft Visual C++` 可再发行组件）是否已安装在计算机上。如果未找到，则会安装它们。为了安装成功，需要接受所有依赖项的安装。

下一步是使用工具链管理器安装 `nRF Connect SDK`。这是一个简单的过程。首先，通过在 `nRF Connect for Desktop` 中单击工具链管理器应用图标来打开它。然后在工具链管理器中，选择要安装的 `SDK` 版本。通常，除非您正在处理需要旧版本的项目，否则这将是最新版本（见图 3-9）。

![img/600499_1_En_3_Fig9_HTML.jpg](img/600499_1_En_3_Fig9_HTML.jpg)
图 3-9：可供安装的不同版本 `nRF Connect SDK` 的截图，允许开发人员在工具链管理器环境中为其项目选择特定版本。

在可用 `SDK` 列表中，如果不是全新安装，则可以查看有关已安装 `SDK` 的详细信息。要安装 `SDK`，请单击导航栏中的“设置”，在出现的对话框中，指定 `nRF Connect SDK` 的安装位置，然后在 `SDK` 中指定要安装的 `nRF Connect SDK` 版本。一旦选定的 `nRF Connect SDK` 版本安装完成，“安装”按钮将变为“打开 `VS Code`”按钮。

按照上述方法安装 `nRF Connect SDK` 后，现在有两种可能的开发应用程序方式：使用 `nRF Connect for VS Code` 扩展在 `Visual Studio Code (VS Code)` 中工作，或使用命令行进行开发。

要使用 `VS Code` `IDE` 进行开发，请单击“打开 `VS Code`”按钮。如果是首次安装，将出现一个通知对话框，列出必须安装的缺失扩展。该列表将包含来自 `nRF Connect for Visual Studio Code` 扩展包的扩展。安装这些扩展后，单击“打开 `VS Code`”按钮将启动 `VS Code`。`nRF Connect for VS Code` 扩展与 `VS Code` 相结合，形成了一个完整的 `IDE`，可用于开发针对 `nRF91`、`nRF53` 和 `nRF52` 系列 Nordic 设备的应用程序。它包括编译器与链接器接口、支持 `RTOS` 的调试器、`nRF Connect SDK` 接口以及串行终端。

## 在 VS Code 中工作

使用 `nRF Connect for Desktop` 工具链管理器安装 `nRF Connect SDK` 时，也会同时安装 `nRF Connect for VS Code` 扩展，这使得在 `VS Code` 中开发运行于 `nRF` 设备上的 `Zephyr` 项目成为可能。接下来的几页内容，基于 `nRF Connect SDK` 文档 [3] 和一篇 `Linux` 基金会博客文章 [4]，提供了在 `VS Code` 中使用 `nRF Connect SDK` 的入门概述。更详细的信息请参考 `nRF Connect SDK` 文档。

要在 `VS Code` 中创建一个 `nRF Connect SDK` 项目，第一步是点击活动栏中的 `nRF Connect` 图标（见图 3-10）。

![img/600499_1_En_3_Fig10_HTML.jpg](img/600499_1_En_3_Fig10_HTML.jpg)
图 3-10：`Visual Studio Code` 中 `nRF Connect SDK` 扩展用户界面的截图。它突出了左侧的活动栏、侧边栏视图以及 `nRF Connect` 视图，用于查找新应用程序、管理现有应用程序以及访问特定工具和文档。

`nRF Connect SDK` 扩展的 `VS Code` 用户界面包含许多组件，初看可能会觉得有些复杂。然而，一旦掌握了其基本组织方式，大部分“表面上的复杂性”就会消失。`GUI` 的四个主要部分是：扩展视图、编辑器、面板和状态栏。开发过程中使用的大部分工具都可以在侧边栏的 `nRF Connect` 侧边栏视图中找到（见图 3-11）。

![img/600499_1_En_3_Fig11_HTML.jpg](img/600499_1_En_3_Fig11_HTML.jpg)
图 3-11：`Visual Studio Code` 的截图，一个箭头指向活动栏上的 `nRF Connect` 扩展图标，该图标允许用户直接在 `IDE` 中访问与 `nRF SDK` 相关的功能。它列出了扩展图标、侧边栏、编辑器区域和附加面板视图。

图 3-12 和图 3-13 展示了左侧和右侧的放大视图。

![img/600499_1_En_3_Fig14_HTML.jpg](img/600499_1_En_3_Fig14_HTML.jpg)
图 3-14：欢迎视图
![img/600499_1_En_3_Fig13_HTML.jpg](img/600499_1_En_3_Fig13_HTML.jpg)
图 3-13：编辑器窗口、面板视图和状态栏
![img/600499_1_En_3_Fig12_HTML.jpg](img/600499_1_En_3_Fig12_HTML.jpg)
图 3-12：活动栏和 `nRF Connect` 侧边栏视图

欢迎视图，如图 3-14 所示，提供了一些用于创建新应用程序的辅助选项，并包含几个帮助您开始创建应用程序的选项。首次启动时，会有一个“打开欢迎页面”选项，除非取消选中，否则每次启动 `VS Code` 时都会显示该页面。如果取消选中该选项，仍然可以通过点击欢迎视图中的“打开欢迎页面”选项来显示欢迎视图。

欢迎页面包含“快速设置”、“入门”等部分，以及一个用于访问其他文档和支持的部分。

“快速设置”部分可用于配置应用程序的 `nRF Connect SDK` 和 `nRF Connect` 工具链版本。欢迎视图提供了添加和创建应用程序的选项。“添加现有应用程序”选项可用于构建 `nRF Connect SDK` 附带的示例以及 `Zephyr SDK` 示例。“创建新应用程序”选项用于设置、配置和创建新应用程序。还有一个“创建新开发板”选项，用于设置自定义开发板的参数，以用作构建配置的一部分。

应用程序视图（图 3-15）位于欢迎视图下方，列出了当前工作区中的所有应用程序。与当前选定应用程序关联的图标将显示为蓝色而非白色。

![img/600499_1_En_3_Fig15_HTML.jpg](img/600499_1_En_3_Fig15_HTML.jpg)
图 3-15：应用程序视图

## 全局操作

将鼠标悬停在应用程序视图上，会显示一个视图工具栏，其中包含多个视图操作，如图 3-16 所示。

# Visual Studio Code 中的 nRF Connect 扩展界面

![](img/600499_1_En_3_Fig16_HTML.jpg)
Visual Studio Code 中 nRF Connect 侧边栏内应用程序部分的截图，包含不同的项目，如 `Blinky`、`Hello World` 和 `test-app`。每个项目都有一个针对特定设备进行构建的选项。
图 3-16

## 视图工具栏
视图工具栏中有四个图标：一个“添加文件夹作为应用程序”操作图标，用于将包含现有应用程序文件的文件夹添加到项目中；一个“刷新应用程序”操作图标，用于提示扩展程序扫描应用程序文件夹以查找新的构建配置（如果无法自动检测到新创建的构建文件夹）；一个“构建所有配置”操作图标，用于构建所有应用程序的所有配置；最后，一个“烧录所有已连接设备”操作图标，用于将构建结果烧录到所有关联的已连接设备。

## 应用程序特定操作
将鼠标悬停在应用程序特定操作上时，会显示如图 3-17 所示的图标。
![](img/600499_1_En_3_Fig17_HTML.jpg)
应用程序菜单的截图，突出显示了选定的 `test-app` 及其针对 nRF 52840 DK 的构建状态。重点在于工具栏中的操作图标，其中包括清理或构建所选应用程序的选项。
图 3-17

悬停时显示的应用程序特定图标。
有一个“添加构建配置”操作，用于为应用程序设置构建配置；还有一个“构建应用程序的所有配置”操作图标，用于构建该特定应用程序的所有配置。

## 构建特定操作
在每个应用程序中，都有适用于单个文件夹的构建文件夹操作（见图 3-18）。
![](img/600499_1_En_3_Fig18_HTML.jpg)
与 `test-app` 针对 nRF 52840 DK 的构建配置关联的上下文菜单截图。它提供了编辑构建配置、将配置保存为预设、复制构建命令以及在系统文件资源管理器中访问项目的选项。
图 3-18

构建特定操作。
“链接构建配置和设备”操作用于将构建配置链接到特定设备；“编辑配置”用于编辑所选应用程序的现有构建配置；“将配置保存为预设”操作将当前构建配置保存为预设（这是命令面板中“nRF Connect: 将配置保存为预设”命令的快捷方式），并将当前构建配置保存到 `CMakePresets.json` 文件中。“复制构建命令”可用于将所选构建的构建命令副本保存到设备剪贴板中。

## 详细信息视图
详细信息视图提供对应用程序项目内容的详细访问。它位于应用程序视图之后，并与当前选定的应用程序相关。其三个主要部分（视图）分别涉及源文件、输入文件和输出文件。源文件部分列出应用程序使用的源文件，输入文件部分列出 CMake 和设备树配置文件，输出文件部分列出构建过程生成的输出文件（见图 3-19）。将鼠标悬停在任意列出的组或文件夹上，并单击放大镜图标，将打开已设置（预填充）的 VS Code 搜索视图，用于仅搜索所选部分中的文件。
![](img/600499_1_En_3_Fig19_HTML.jpg)
Visual Studio Code 中 nRF Connect 扩展内 `TEST-APP` 构建配置的屏幕截图。它详细列出了三个类别：源文件、输入文件和输出文件。它展示了项目为构建应用程序而组织的结构。
图 3-19

详细信息视图

## 设备树视图
设备树视图位于详细信息视图下方，在需要检查应用程序的设备树配置细节时非常有用。它利用了 `nRF DeviceTree` 扩展。设备树上下文包含基本的构建目标配置以及提供用例特定配置细节的各种覆盖文件。将鼠标悬停在视图工具栏上，将显示“显示已编译的设备树输出”按钮，可用于打开设备树视图（图 3-20）。
![](img/600499_1_En_3_Fig20_HTML.jpg)
`TEST-APP` 项目中 nRF 52840 DK (nrf52840) 构建目标的详细配置视图屏幕截图。它包括特定设置，如板级配置、GPIO 设置、内存配置和总线。
图 3-20

设备树视图

## 操作视图
操作视图位于设备树视图下方，提供对与构建、配置、调试、烧录和查看内存报告相关的常见操作的访问。

当使用 `Zephyr SDK`（而非 `nRF Connect SDK`）时，可以使用适用于 VS Code 的 `PlatformIO IDE` 获得类似功能：[`https://docs.platformio.org/en/stable/integration/ide/vscode.xhtml#ide-vscode`](https://docs.platformio.org/en/stable/integration/ide/vscode.xhtml%2523ide-vscode)。

## 练习：使用 VS Code 构建并运行 Zephyr 示例应用程序
本练习的目标是在 `nRF52840 DK` 开发板等板卡上构建并运行 `blinky` 示例。以下是需要遵循的步骤顺序。

首先单击“创建新应用程序”选项，并在显示的“新建应用程序”视图中的字段中输入必要信息。

应用程序的详细信息是：它应该是一个独立应用程序（链接到并使用已安装版本的 `nRF Connect SDK`），并且 `nRF Connect` 工具链版本应与已安装的 SDK 版本相对应。需要指定用于存储应用程序文件夹的目录，以及应用程序所基于的模板。在本例中，模板应基于 `blinky` 示例，其相对于 `nRF Connect SDK` 安装目录的路径为：

`zephyr\samples\basic\blinky`

在 `nRF Connect for VS Code` 中，使用“创建新应用程序”创建新应用程序时，请指定应用程序名称，例如 `my_blinky_1`（这将创建一个以此命名的应用程序文件夹）。最后，单击“创建应用程序”按钮将添加应用程序代码，但不会进行构建。

下一步是通过将鼠标光标悬停在应用程序名称上，单击构建配置图标，然后在“添加构建配置”视图中添加所需的配置详细信息，来为应用程序添加构建配置。这些信息包括：要为其构建应用程序的目标板、项目配置文件（示例项目已有一个，即 `prj.conf`）、应用程序的 `Kconfig` 片段（如果有）、额外的 `CMake` 参数（如果有），以及应用程序构建目录和构建指令，例如是否在生成应用程序配置文件后自动构建应用程序，以及应用程序是否包含调试选项。

与各种 Nordic 开发套件板对应的板 ID 字符串汇总于表 3-1 中。

表 3-1

Nordic 开发套件板的板 ID

| 设备 | 板 ID |
| --- | --- |
| `nRF5340 DK` | `nrf5340dk_nrf5340_cpuapp_ns` |
| `nRF52840 DK` | `nrf52840dk_nrf52840` |
| `nRF52833 DK` | `nrf52833dk_nrf52833` |
| `nRF52 DK` | `nrf52dk_nrf52832` |
| `nRF9160 DK` | `nrf9160dk_nrf9160_ns` |

构建过程需要一些时间才能完成，通过单击“构建配置”按钮即可启动。

可以通过单击 `View` ➤ `Terminal` 菜单选项，在 VS Code 终端窗口中查看构建进度。当构建成功完成时，将显示一个显示应用程序内存使用情况的简要报告。

在构建过程中，在幕后，由 `west` 提供的服务（例如仓库管理和驱动应用程序构建过程）将完成大部分工作。这些服务由 `nRF Connect for VS Code` 在内部调用。

要将应用程序烧录到目标板，当然必须使用 USB 线缆将板卡连接到工作站，线缆应插入板卡上用于编程的正确 USB 端口，并连接到开发工作站上的 USB 端口。如果正确插入，板卡将可被发现，并会显示在“已连接设备”视图中列出的板卡中。单击“操作”视图中的“烧录”选项，即可将应用程序烧录到板卡。如果终端面板已打开，烧录过程的详细信息将显示在其中。如果一切顺利，将看到板卡上的 LED 开始闪烁。

## Zephyr RTOS 设备驱动模型及设备驱动 API 与数据结构简介
通常，为了熟悉构建多任务 `Zephyr RTOS` 应用而编写的 Zephyr 应用示例，通常涉及闪烁一个或多个 LED、检测按键按下以及通过串口（`UART`）向 `PC` 终端发送消息等操作。由于 `Zephyr` 运行在没有 `MMU`（内存管理单元）且因此不支持虚拟内存的硬件平台上，其设备驱动模型与 `Linux`、`Windows` 或 `macOS` 系统中的设备驱动模型不同。因此，学习 `Zephyr RTOS` 编程的一部分内容就是了解 `Zephyr RTOS` 设备驱动模型及其相关 `API`。`Zephyr` 设备驱动建模框架从 `Linux` 中借用了设备树语言来指定处理器和板级配置。然而，设备树文件在 `Zephyr RTOS` 中的使用方式与在 `Linux` 中截然不同。

如前所述，应用配置涉及 `Kconfig` 和设备树两个方面。通常的经验法则是：设备树用于描述硬件及其启动时配置，例如板上的外设、启动时钟频率、中断线等。`Kconfig` 用于配置最终镜像中需要构建哪些软件支持，例如，是否添加网络支持、应用需要哪些驱动程序等。

掌握设备树语法需要一定的努力和实践。对于许多项目而言，无需完整给出设备树细节，因为最终的设备树可以通过处理器和目标板设备树文件结合项目特定的覆盖层来构建。设备树的文本描述在构建过程中被解析和编译。图 3-21 展示了设备树的文本语法。

![](img/600499_1_En_3_Fig21_HTML.png)

嵌入式开发中 DTS 文件的截图，用于描述处理器布局、内存和外设的硬件配置。它解释了节点及其子节点，以及设备和其属性在系统中是如何定义的。

图 3-21

设备树 .dts 文件示例

`/dts-v1/;` 这一行表示文件内容采用 DTS 语法的版本 1。上述树包含三个节点：一个根节点 `"/"`、一个名为 `a-node` 的节点（它是根节点的子节点），以及一个名为 `a-sub-node` 的节点（它是 `a-node` 的子节点）。

节点可以有零个或多个标签。标签可以被视为一种唯一的简写，用于在设备树的其他地方引用被标记的节点。在上述代码片段中，`a-sub-node` 有一个标签 `subnode_label`。设备树节点具有标识其在树中位置的路径。设备树路径是由斜杠（`/`）分隔的字符串。根节点的路径是单个斜杠 `"/"`。通常，节点路径是通过将节点的所有祖先节点的名称与节点本身的名称连接起来形成的。例如，`a-sub-node` 的完整路径是 `/a-node/a-sub-node`。

设备树节点也可以有属性，这些属性简单来说就是名称/值对。属性值可以是任意字节序列。属性可以表示为单元格数组，其中单元格就是一个 32 位无符号整数。在上述代码片段中，节点 `a-sub-node` 有一个名为 `foo` 的属性，其值为一个值为 3 的单元格。`foo` 值的大小和类型由 DTS 中的尖括号（`<` 和 `>`）隐含表示。大多数情况下，设备树节点对应某个硬件部件，节点层次结构反映了硬件的物理排列/布局。

设备树还提供了别名，可用于引用设备树中的其他节点。可以拥有别名集合。在以下设备树片段中，`/aliases` 节点包含作为别名的属性，本例中只有一个别名。属性的名称就是该别名的名称，属性的值是对设备树中某个节点的引用。`&` 类似于 C 语言中的取地址运算符。

```
/ {
    aliases {
        subnode_alias = &subnode_label;
    };
};
```

上述代码片段将节点 `a-sub-node`（通过其标签 `subnode_label` 引用）赋值给别名 `subnode_alias`。

Zephyr 设备树构建过程会生成一个 C 头文件，其中包含所需的设备树数据，这些数据被抽象在 C 宏 API 框架之后。关于特定设备树节点的信息可以通过相应的 C 宏获取，该宏被称为该设备的节点标识符。实践中常用的两个宏是 `DT_NODELABEL()`（用于通过标签访问节点）和 `DT_ALIAS()`（用于通过别名访问节点）。别名可以被视为完整节点标签的缩写，可以用作更容易记忆的标签，而无需提供完整路径。使用上述片段，可以通过 `DT_NODELABEL(subnode-label)` 获取 `a-sub-node` 的节点标识符。

`DT_PROP()` 宏可用于检索分配给某个设备树属性的值。例如，要获取分配给 `foo` 属性的值，可以使用宏 `DT_PROP(DT_NODELABEL(subnode-label), foo)`。

特定的设备树节点通过其在设备树中的完整路径来引用，例如 `/external-bus/ethernet@0,0`。当用户希望回答诸如“哪个设备是 `eth0`？”之类的问题时，提供完整路径可能需要花费时间搜索设备树。别名节点可以被视为为完整设备路径提供了更简短、对用户和应用更友好的别名，例如：

```
aliases {
    ethernet0 = &eth0;
    serial0 = &serial0;
};
```

编写 Zephyr 应用可能涉及获取与特定设备树节点对应的驱动级 `struct device`。以下示例基于 Zephyr 文档，说明了如何在应用代码中实现这一点。它基于以下与串行设备 `serial@40002000` 相关的设备树片段示例：

```
/ {
    soc {
        serial0: serial@40002000 {
            status = "okay";
            current-speed = <115200>;
            /* ... */
        };
    };
    aliases {
        my-serial = &serial0;
    };
    chosen {
        zephyr,console = &serial0;
    };
};
```

`/chosen` 节点是一个特殊节点，包含描述系统范围设置值的属性，`DT_CHOSEN()` 宏可用于获取 chosen 节点的节点标识符。

设备树节点可以使用 `&` 字符和标签来引用。

要覆盖属性，必须使用 `&` 字符和标签来引用节点。设备树中后出现的条目会覆盖先出现的条目（顺序很重要）。

要获取设备级的结构体，需要提供正确的节点标识符。Zephyr 框架为此提供了许多便捷宏，包括：

*   使用节点标签的宏，例如 `#define MY_SERIAL DT_NODELABEL(serial0)`
*   使用别名的宏，例如 `#define MY_SERIAL DT_ALIAS(my_serial)`
*   使用路径的宏，例如 `#define MY_SERIAL DT_PATH(soc, serial_40002000)`

Zephyr 框架提供了各种宏，这些宏接收节点标识符，并展开为返回指向相应 `struct device` 指针的代码，例如：

```
const struct device *const uart_dev = DEVICE_DT_GET(MY_SERIAL);
if (!device_is_ready(uart_dev)) {
    /* 未就绪，请勿使用 */
    return -ENODEV;
}
```

`DEVICE_DT_GET()` 的其他变体包括 `DEVICE_DT_GET_OR_NULL()`、`DEVICE_DT_GET_ONE()` 或 `DEVICE_DT_GET_ANY()`。

出于可移植性的考虑，Zephyr 尽可能采用通用的设备驱动模型。在 nRF Connect SDK 和 Zephyr SDK 中，驱动实现与其 API 解耦，使得可以替换底层驱动实现而无需修改使用相同通用 API 的应用程序代码。

Zephyr 采用的通用 API 方法借鉴了 Linux 的许多理念，例如字符设备驱动模型，其原理经过改编后应用于 Zephyr。

图 3-22 展示了 nRF Connect SDK/Zephyr SDK 的基本设备驱动架构。

![](img/600499_1_En_3_Fig22_HTML.jpg)

嵌入式系统中设备驱动的结构。该图展示了从使用 UART 和 GPIO API 的应用程序到设备驱动实例及其使用 nRF UART 和 GPIO 驱动实现的流程。

图 3-22

Zephyr 设备驱动架构

在 Zephyr 中，存在多种设备驱动类型。它们访问设备类型实例的属性和方法的结构都类似。该结构由一组指针组成：指向设备名称字符串的指针、指向包含配置详细信息结构的指针、指向包含定义设备行为的函数指针表结构的指针，以及指向数据的指针。实际的驱动代码功能由 API 函数指针所指向的函数提供。

在应用程序中，通过指向 `const struct device` 实例的指针（句柄）来访问设备。该指针使用宏 `DEVICE_DT_GET(<node_id>)` 进行初始化，该宏以设备树节点标识符作为参数。如果设备未被驱动分配（例如，设备树中没有该设备的条目，即设备树中不存在该设备，或设备树中该设备的状态为禁用状态），`DEVICE_DT_GET()` 将在构建时失败。该失败会在链接时被检测到，并产生类似未定义引用 `__device_dts_ord<N>` 的链接器错误。

以下代码片段展示了获取设备句柄并通过调用 Zephyr 驱动 API 函数测试其有效性的标准模式。在此示例中，涉及的设备是 `uart0`。

```
const struct device *dev;
dev = DEVICE_DT_GET(DT_NODELABEL(uart0));
if (!device_is_ready(dev)) {
    return;
}
```

Zephyr 为特定设备提供了实用宏，例如，对于可能连接了 LED 的 GPIO 引脚，可以使用宏 `GPIO_DT_SPEC_GET` 来定义一个设备实例数据结构，该结构包含一个指向 `const struct device` 的指针作为其成员之一。

```
static const struct gpio_dt_spec led = GPIO_DT_SPEC_GET(LED0_NODE, gpios);
```

其用法在以下 blinky 示例代码片段中进行了说明：

# GPIO 操作

## 基本输出

```c
#include <zephyr.h>
#include <device.h>
#include <drivers/gpio.h>
#include <sys/util.h>
#include <sys/printk.h>
#include <inttypes.h>

#define SLEEP_TIME_MS   1000

#define LED0_NODE DT_ALIAS(led0)

static const struct gpio_dt_spec led = GPIO_DT_SPEC_GET(LED0_NODE, gpios);

void main(void) {
	int ret;

	if (!device_is_ready(led.port)) {
		return;
	}

	ret = gpio_pin_configure_dt(&led, GPIO_OUTPUT_ACTIVE);
	if (ret < 0) {
		return;
	}

	while (1) {
		ret = gpio_pin_toggle_dt(&led);
		if (ret < 0) {
			return;
		}
		k_msleep(SLEEP_TIME_MS);
	}
}
```

实际的驱动函数（如 `gpio_pin_configure_dt()` 和 `gpio_pin_toggle_dt()`）会接收一个指向设备实例的指针（通过取地址运算符 `&` 获得）。

`blinky` 应用程序使用与函数 `main()` 关联的（自动创建的）线程，并通过调用 `k_msleep()` 暂停该线程指定的休眠时间来实现 LED 闪烁。

使用 API 特定结构的优势在于，它使用单个变量来收集（封装）操作设备所需的所有信息。另一种方法是每次从设备树中提取一个细节信息。

特定板卡的设备树可以在 `zephyr/boards/arm/`*<board>* 目录下找到，其中 nRF52840 DK 的板卡目录为 `nrf52840dk_nrf52840`。该板卡的设备树文件是 `nrf52840dk_nrf52840.dts`，其中包含以下与板载 LED 相关的部分：

```dts
leds {
	compatible = "gpio-leds";
	led0: led_0 {
		gpios = <&gpio0 13 GPIO_ACTIVE_LOW>;
		label = "Green LED 0";
	};
	led1: led_1 {
		gpios = <&gpio0 14 GPIO_ACTIVE_LOW>;
		label = "Green LED 1";
	};
	led2: led_2 {
		gpios = <&gpio0 15 GPIO_ACTIVE_LOW>;
		label = "Green LED 2";
	};
	led3: led_3 {
		gpios = <&gpio0 16 GPIO_ACTIVE_LOW>;
		label = "Green LED 3";
	};
};
```

使用此设备树，语句

```c
static const struct gpio_dt_spec led = GPIO_DT_SPEC_GET(LED0_NODE, gpios);
```

中的宏展开会将变量 `led0` 初始化为一个 `gpio_dt_spec` 类型的结构体，其中设备指针指向 GPIO 控制器 `&gpio0`，引脚号设置为 13，标志 `led.dt_flags` 设置为 `GPIO_ACTIVE_LOW`。

## GPIO 输入

读取输入引脚主要有两种方式：一是通过反复调用 `gpio_pin_get_dt()` 轮询引脚电平，以跟踪引脚状态从而检测状态变化；二是将引脚配置为生成边沿变化中断。持续轮询引脚虽然在概念上简单且易于实现，但会导致功耗增加。而采用边沿触发中断时，当引脚状态发生变化时，CPU 会自动收到通知。这种方法使 CPU 无需持续轮询引脚状态，并且还有一个额外优势：如有需要，CPU 可在按键间隙进入休眠模式，仅在按键状态发生变化时被唤醒。边沿触发中断只能在配置为输出引脚的 GPIO 引脚上设置。

`zephyr/samples/basic/button` 示例演示了处理引脚时的轮询和中断驱动两种方法，以及如何用相应 LED 的状态来镜像按键状态。该示例说明了在应用程序中使用线程和中断的方法。

在 GPIO 引脚上设置中断涉及在该引脚上配置中断，并将回调函数（中断服务程序）与该中断关联。

在选定引脚上配置中断使用 `gpio_pin_interrupt_configure_dt()` 函数，并将设备树中给出的引脚规格和中断配置标志作为参数传入。中断配置标志用于设置触发条件，可以配置为在上升沿、下降沿或两者均触发——换句话说，即是在变为逻辑电平 1、逻辑电平 0 或两者时触发。例如，`gpio_pin_interrupt_configure_dt(&button, GPIO_INT_EDGE_TO_ACTIVE);` 将配置在 `dev.pin` 上发生逻辑电平 1 变化时触发中断。

设置中断处理回调需要编写中断服务程序的代码，然后将回调函数与中断本身关联。回调函数的签名（函数原型）如下：

```c
void pin_isr(const struct device *dev, struct gpio_callback *cb, gpio_port_pins_t pins);
```

一个用于切换与按下按键相关联的 LED 状态的处理程序可以按如下方式实现：

```c
void pin_isr(const struct device *dev, struct gpio_callback *cb, uint32_t pins) {
    gpio_pin_toggle_dt(&led);
}
```

参数 `cb` 指向一个类型为 `struct gpio_callback` 的静态（全局）变量，该变量存储了回调函数的地址以及所用引脚对应的位掩码。初始化涉及函数 `gpio_init_callback()`，该函数接受一个指向引脚回调数据结构的指针、一个指向 ISR 回调函数的函数指针，以及与目标引脚关联的位掩码，具体如下：`gpio_add_callback(button.port, &pin_cb_data);`。宏 `BIT(n)` 生成一个位位置 n 被置位的无符号整数。最后，通过调用 `gpio_add_callback()` 来添加回调函数，如下所示：`gpio_add_callback(button.port, &pin_cb_data);`

## 目标板与 PC 之间的 UART 通信

大多数现代 PC 都没有 DB9 连接器的 RS232 端口。通常，希望通过 RS232 与 PC 通信的设备是通过一个虚拟 COM 端口来实现的，该端口由提供 RS232 到 USB 接口的芯片/设备实现，并在 PC 上暴露为一个虚拟 COM 端口。

许多嵌入式处理器开发板都包含某种接口 MCU，它不仅协助目标板 MCU 之间的串行通信，还参与编程、日志记录和调试。该 MCU 将有一个用于连接 PC 工作站的 USB 接口，以及一个将其连接到核心处理器本身的串行接口。nRF52840 片上系统（SoC）上连接到接口 MCU 的 UART 连接总结在表 3-2 中。

图 3-23 中所示的 nRF52840 DK 开发板框图展示了这种方法。

![图 3-23：nRF52840 DK 开发板原理框图](img/600499_1_En_3_Fig23_HTML.jpg)

nRF52840 微控制器及其相关组件的框图。它包括与 GPIO、LED、按键、外部存储器和射频连接器的连接。还展示了各种电源、测量开关和调试接口。

表 3-2 显示了哪些处理器 GPIO 引脚对应哪些 UART 功能。

表 3-2 GPIO-UART 引脚

| nRF52840 GPIO | nRF52840 UART |
| --- | --- |
| P0.05 | RTS |
| P0.06 | TXD |
| P0.07 | CTS |
| P0.08 | RXD |

原则上，UART 只需要两条信号线即可成功通信：一条 TXD（发送数据）线和一条 RXD（接收数据）线，以及一条公共地线（用作参考点）。与另一个 UART 设备通信时，TXD 线将连接到对应的 RXD 线，反之亦然。UART 协议不使用时钟线。相反，用户需要为两个设备指定一个特定的波特率。UART 标准规定了另外两条线，即 RTS（请求发送）和 CTS（清除发送）。如果连接了 RTS 和 CTS 线，它们负责流控制。如果禁用了流控制，则不会使用这两个引脚。

接口 MCU 与 PC 之间的 USB 连接可以将从 nRF52840 处理器发送的数据转发到 PC。从 PC 的角度来看，这个 USB 连接表现为一个串行连接，带有一个虚拟 COM 端口。该虚拟 COM 端口是可配置的，波特率设置灵活，最高可达 1 Mbps。如果如此配置，它还支持动态硬件流控制（HWFC）。

# 从多线程编码模式到 Renode 仿真

从尝试各种多线程编码模式的角度来看，基于虚拟 COM 端口的 UART 很有价值，因为当 Zephyr 内核的`printk()`函数用于向 PC 控制台终端发送文本字符串时，使用的正是该端口。在某种程度上，Zephyr RTOS 的`printk()`模仿了 Linux 内核编程中使用的相应`printk()`。`printk()`是一个类似`printf()`的函数，支持`printf()`格式字符串说明符的一个子集。从应用程序的实时性能角度来看，值得记住的是，`printk()`的输出不会被延迟，而是立即发送到控制台，没有任何互斥或缓冲，并且`printk()`只有在消息的所有字节都发送完毕后才会返回。考虑到这一点，最好避免在对时间要求严格的应用程序中使用`printk()`。

## Zephyr 日志模块

另一种向 PC 控制台（终端窗口）发送消息的方式是利用 Logger 模块。Logger 模块的日志记录 API 提供了一个通用接口，用于处理开发者代码发出的消息。消息通过前端传递，然后由活动的后端进行处理。使用 Logger 模块的一个优势是它支持延迟日志记录，这允许将消息日志记录中更耗时的方面安排在更方便的时候运行，而不是立即处理和发送日志消息。

日志模块的其他功能包括消息的运行时过滤、消息的时间戳以及数据转储 API。Zephyr RTOS 的日志记录借鉴了 Linux 内核日志记录和 syslog 的思想。过滤基于日志消息的严重级别。严重级别总结在表 3-3 中。

**表 3-3 日志消息严重级别**

| 1（最严重） | 错误 | 严重的错误情况 | `LOG_LEVEL_ERR` |
| :--- | :--- | :--- | :--- |
| 2 | 警告 | 需要注意的情况 | `LOG_LEVEL_WRN` |
| 3 | 信息 | 无需操作的通知性消息 | `LOG_LEVEL_INF` |
| 4（最不严重） | 调试 | 调试消息 | `LOG_LEVEL_DBG` |

Zephyr 提供了几个用于在不同严重级别发送日志消息的“便捷”宏：`LOG_INF`、`LOG_DBG`、`LOG_WRN`和`LOG_ERR`，用法如下例所示：

```
LOG_INF("Count value %d",2);
LOG_DBG("Debug I2C sensor value %d", 33);
LOG_WRN("Temp sensor reading HIGH");
LOG_ERR("Out of range setting given");
```

Zephyr Logger 模块类似于其他嵌入式系统开发环境（例如 ESP32 日志库 [4]）提供的日志库。

Zephyr 还提供了一组`LOG_HEXDUMP_X`宏，用于将数据转储为十六进制字节值序列，其中 X 可以是`DBG`、`INF`、`WRN`或`ERR`。

`LOG_HEXDUMP_X`宏接受三个参数：指向要转储数据的指针、该数据的字节大小以及描述该数据的描述字符串，例如：

```
uint8_t data[] = { 0x00, 0x01, 0x02, 0x03, 0x04, 0x05, 0x06, 0x07, 'H', 'e', 'l', 'l','o' };
LOG_HEXDUMP_INF(data, sizeof(data), "hexy hello");
```

终端窗口中显示的数据将是

```
00 01 02 03 04 05 06 07  48 65 6c 6c 6f
```

Logger 模块可以全局配置，也可以按模块配置。全局日志设置适用于所有模块。模块特定的日志配置可用于指定模块日志级别（`LOG_LEVEL_[level]`），或通过使用设置`LOG_LEVEL_NONE`来禁用该模块的日志记录。也可以全局覆盖日志级别。但是，全局覆盖只能用于提高日志级别。

要使模块使用记录器，它必须指定一个唯一的名称并向记录器注册。当一个模块由多个源文件组成时，注册在一个文件中执行，但每个模块文件都必须声明模块名称。日志系统 API 可以被通用应用程序代码调用。Zephyr Logger 的“精细控制”日志记录功能提供了一套有用的日志调整、管理和控制机制。由开发者来制定有效的策略来处理正在进行的调试、监控和故障排除任务，并从全局日志记录方法转向更“细粒度”的日志记录方法。日志消息会自动包含时间戳，并报告它们来自应用程序的哪个部分。可以指定每条消息的重要性。这使得可以在编译时选择哪些日志消息将包含在二进制文件中。一个程序可以包含各种调试级别的消息，并且可以根据设置的构建时优先级级别来决定在构建中包含或排除消息。这可以通过在`Kconfig`文件中设置`CONFIG_LOG_MAX_LEVEL`的值来实现。这是编译时包含的最大级别，较低级别的消息将不会被编译到代码中。在运行时，也可以通过提高严重性阈值来关闭某些消息的日志记录。

Zephyr 的日志架构设计相当复杂。它有三个主要组件：前端，即应用程序日志接口；核心组件，它过滤消息并将其路由到给定的后端，后端可以是用于将日志消息发送到云端日志服务器的网络接口。通过添加一种向运行中的设备远程发送命令的方法，还可以根据系统在各种测试场景下的行为动态控制日志记录级别。

**注意**：nRF Connect for VS Code 扩展包包含一个名为 nRF Terminal 的内置终端模拟器，可用于替代外部终端模拟器，例如 Windows 中的 PuTTY。通过单击“已连接设备视图”中的“连接到串行端口”按钮即可激活它。

日志记录是一个重要的调试工具，稍后会有示例探讨各种日志记录配置和场景。

## 探索多线程和线程同步的行动计划

在下一节中，从涉及闪烁 LED、检测按钮按下和向控制台发送消息的简单示例开始，将探索涉及各种多线程和线程同步模式的更复杂场景。后续章节将介绍如何使用 I2C 和 SPI 接口、ADC 模拟数据捕获以及 PWM 输出。

本书末尾更高级的章节将介绍 Zephyr 示例，展示 BLE、以太网和 TCP/IP 的潜在用途，并为开发更复杂的 IoT 和 IIoT 应用程序奠定基础。

## 使用仿真和模拟器测试和开发 Zephyr RTOS 应用程序

用于测试嵌入式系统的两个广泛使用的仿真/模拟框架是 QEMU 和 Renode。在本节中，将介绍 Renode 以及 Renode 在 CI/CD（持续集成/持续部署）方法中用于开发和测试更复杂嵌入式系统的潜在用途。

### 使用 Renode 的 Zephyr 应用

Renode 由瑞典-波兰研究公司 Antmicro 开发，是一款用于开发有线和无线多节点嵌入式网络的开发工具。其目的是实现物联网系统的开发与测试，并特别关注此类系统的安全性。它提供了多种处理器架构的仿真器，以及向仿真处理器核心添加虚拟物理设备的方法，从而使得未经修改的编译软件能够在使用 Renode 提供的工具和接口构建的虚拟板上运行。支持的处理器架构包括 ARMv7 和 ARMv8 Cortex-A 与 Cortex-M、x86 以及 RISC-V。

Renode 使用 C# 和 C 语言实现，系统可以通过将设备（包括内存）连接到系统总线来构建，该总线连接到一个运行相应处理器指令集的核心。设备本身可以用 C# 实现并连接到系统总线。

Renode 模拟器/仿真器可以运行“设备网络”。Renode 有一个名为 Monitor 的命令行界面（CLI），通过它可以使用 Renode 的内置函数来控制仿真，这些函数提供了对外设、机器和外部连接器等仿真对象的访问。

Renode 提供了许多基本外设，包括 UART、定时器、GPIO 控制器、I2C 控制器、SPI 控制器，以及 I2C 传感器和 SPI 传感器示例。

用 Python 实现的外设也可用于实现逻辑非常简单的设备。Python 代码可以直接在 Renode Monitor 中使用`python`命令执行。Renode 还提供了一组钩子（hooks），使得在特定条件发生时可以运行诸如 Python 脚本之类的代码。这些钩子提供了特定功能，包括 UART 钩子、CPU 钩子、系统总线钩子、观察点钩子、数据包拦截钩子和用户状态钩子。

Renode 支持使用 GDB 调试器对在仿真机器上运行的应用程序进行调试。它通过利用 GDB 远程协议在 Renode 中工作。支持常见的 GDB 功能，如断点、观察点、单步执行和内存访问。

### Renode 与固件测试

CI/CD 广泛使用单元测试和版本控制。使用真实硬件进行自动化固件测试很困难，因为它依赖于稳定的固件代码（在此基础上构建测试代码）以及硬件（如代码烧录工具和电源），此外还需要提供编排测试和收集测试数据的代码。`renode-test`命令可用于运行测试脚本。Robot 框架提供了许多测试脚本，这些脚本既可以原样使用，也可以扩展（修改）。必要时，可以实现自定义测试脚本。通过将 Renode 与 GitHub Actions 结合，可以确保对项目仓库的拉取请求和提交能够通过必要的测试。尽管涉及相当陡峭的学习曲线，但这种方法对于开发复杂的物联网系统以及在目标硬件可用之前开发和测试代码非常强大。

## 在 Renode 中构建机器

在概念层面上，可以将机器视为一个系统总线，处理器核心和各种（内存映射）外设可以连接到该总线上。`Renode` 提供了一种用于构建机器和扩展现有 `Renode` 提供的机器的语言。

图 3-24 中的输出显示示意性地展示了一个基本的 RISC-V 机器，它仿真了一个 MiV 系统。

![](img/600499_1_En_3_Fig24_HTML.jpg)

一个基于 RISC-V 的机器上可用外设的截图。它列出了诸如 `clint`、`cpu`、`ddr`、`flash`、`gpio` 输入和 `gpio` 输出、`plic`、定时器和 `uart` 等组件。

> 图 3-24
>
> 一个仿真 MiV 系统的基本 RISC-V 机器

## 仿真器与模拟器

仿真器（Emulators）与模拟器（Simulators）不是一回事。区分两者的一个好方法是想象一个汽车模拟器或飞行模拟器。如果汽车或飞行模拟器实际上能将用户从一个地方运送到另一个地方，那它就是一个仿真器。

现实世界中的复杂应用开发可能涉及部分模拟和部分仿真，例如，仿真微控制器核心，但模拟外设和传感器或通信链路（见表 3-4）。

表 3-4

仿真器与模拟器

| 目的 | 仿真器 | 模拟器 |
| --- | --- | --- |
| 编码 | 替代实际设备 | 揭示应用行为 |
| 被模仿的环境 | 汇编语言和编译的高级语言代码 | 使用模拟器 API 的高级语言 |
| 性能 | 软件和硬件方面 | 软件的最终行为（用户将体验到的）。然而，模拟器中的时间将是仿真时间 |
|   | 可能较慢 | 通常运行编译后的代码，因此更快 |
| 用例 | 在详细内部行为层面进行测试 | 测试外部（可见/可体验的）行为 |

## 模拟器用例

-   当目标设备尚未确定、不可用或价格昂贵时开发软件

-   评估应用程序如何与用户或某些外部环境交互时

-   检查使用不同类型外设的效果，例如：
    -   使用具有不同屏幕尺寸和不同屏幕分辨率的 `UI`（用户界面）设备

## 仿真器用例

-   检查应用软件如何与硬件或硬件与操作系统（OS）的组合进行交互。
    -   注意：可能无法仿真所有硬件单元。

-   在持续集成测试方法中，例如，在使用敏捷开发方法论时，需要在项目生命周期的早期阶段进行测试。

-   基于仿真器的自动化测试使得与开发过程生命周期并行测试成为可能。

-   更强大/更深入的调试，涉及测量诸如
    -   CPU 负载
    -   内存消耗
    -   网络负载

## 模拟器和仿真器的优势

-   测试网络应用性能时节省资金，因为无需实际构建和管理物理网络

-   能够利用可扩展性，并利用云计算按需付费的优势在需要时进行扩展，同时利用云部署相对容易的特点

-   使用虚拟仿真器和模拟器设备进行测试自动化的便利性

## 模拟器和仿真器的劣势

-   由于模拟器和仿真器是虚拟副本而非实际设备，测试结果可能不完全准确，甚至可能非常不准确。
    -   因此，有必要意识到可能出现假阳性和假阴性结果。

-   并非所有功能都能用仿真器和模拟器进行测试。示例包括以下功能：
    -   电池性能
    -   `CPU` 性能
    -   内存消耗
    -   视频和音频质量
    -   涉及例如 Wi-Fi 和 BLE 网络的连接问题
    -   彩色显示细节

-   保持与底层物理设备及其外设和驱动程序的同步更新

## Renode 概述

-   `Renode` 被设计成一个“全系统模拟器”，可用于多设备环境下的持续集成与持续开发（`CI/CD`）场景。

-   `Renode` 能够模拟具有多核以及多个异构 `CPU` 的系统。

-   `Renode` 内置了对多种广泛使用的网络协议的支持。

-   `Renode` 内置了对常用处理器架构（如 `ARM`、`RISC-V`、`PowerPC` 和 `x86`）的模拟功能。

-   `Renode` 为在独立于硬件的环境中探索 `Zephyr RTOS` 编程提供了良好的环境。

-   `Renode` 可以使用与生产环境相同的固件，并针对模拟的内核、外设，甚至传感器和执行器运行该固件。

-   `Renode` 提供的广泛网络支持与多系统模拟能力，使其成为测试由多个通信设备组成的系统的理想选择。

-   使用 `Renode` 可以在硬件准备就绪之前就开始开发固件代码，并且可以在多个不同的目标架构上测试固件。

-   使用 `Renode` 可以避免将编译后的代码加载到实际目标设备时固有的闪存加载延迟，从而加快迭代周期。

-   由于 `Renode` 是使用 `Mono/C#` 框架构建的，因此它可以在多种工作站操作系统上无需修改即可运行。

-   与更侧重于模拟为高级操作系统（例如 `Linux` 计算机）设计的系统的 `QEMU` 不同，`Renode` 专注于嵌入式设备。

关于如何开始使用 `Renode` 以及在 `Renode` 中运行 `Zephyr RTOS` 示例的详细信息将在后续章节中介绍。