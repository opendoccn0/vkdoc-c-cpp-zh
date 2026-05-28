# 6. 在 Zephyr 应用程序中使用文件系统

许多 IoT 和 IIoT 系统及其上运行的应用程序属于“中间地带”，其中裸机多任务处理在“跨平台”可移植性和标准化 API（应用程序编程接口）的使用方面存在影响。使用此“中间地带”系统的应用程序有时需要使用某种文件系统以“结构化方式”存储持久性信息。

在此处考虑的系统类型中，SRAM 是一种有限的资源，因此，在 RAM 中实现小型文件系统可能不是最佳解决方案。

本节讨论的文件系统 `FatFs` 和 `LittleFS` 通常构建在 QSPI 闪存或基于 SD/MMC 卡的系统中。

本章将首先介绍 QSPI 闪存和 SD/MMC，以及它们在 `Zephyr RTOS` 中的支持方式。随后将介绍和概述 `FatFs` 和 `LittleFS` 文件系统，以及它们在 `Zephyr RTOS` 中的支持方式。

接着，将介绍和概述 `Zephyr RTOS` 对“通用类 POSIX”文件系统 API 的支持。

## 四线串行外设接口 (QSPI)

四线串行外设接口 [3, 6-9] 本质上是一种串行接口标准，它使用四条数据线来读取、写入和擦除闪存芯片。`QSPI` 设备（外设）可用于与支持 QSPI 的闪存进行交互。

图 6-1 所示的示意图来自 ARM mbed-os 文档 (4)，展示了一种典型配置。

![四线串行外设接口与闪存的连接配置图。两者均包含一个 C L K 信号和一个 n C S 信号，以及其他一些带有箭头指示数据流方向的输入输出端口。](img/600499_1_En_6_Fig1_HTML.jpg)

图 6-1 典型的四线串行外设接口配置

`SPI` 作为四线串行外设接口，使用四条数据线（`I0`、`I1`、`I2` 和 `I3`），而传统 `SPI` 仅使用两条数据线（`MOSI` 和 `MISO`）。

`SPI` 的数据传输速率最高可达 16 Mbps，对于从传感器读取数据以及向执行器或输出设备发送数据等应用场景来说，这已经足够。

然而，传统 `SPI` 在用作与闪存之间传输数据的总线时存在局限性。尽管闪存价格低廉且耐用（在嵌入式系统应用中是一个有吸引力的选择），但其本质上是慢速的，并且闪存设备无法以 `SPI` 所能达到的最大数据速率发送数据。在 `QSPI` 开发之前，为了从闪存获得可接受的高数据传输速率，通常采用并行存储器方案，即使用 8、16 或 32 个引脚（取决于地址范围）将外部存储器设备与微控制器连接。这种方法的缺点是会导致 PCB 设计更复杂，并且需要专门为一颗特定芯片预留一组引脚以实现快速性能。但这种方法有两个主要缺点。

`QSPI` 方法是对 `SPI` 协议进行修改，增加两条额外的数据线，并使所有四条数据线均为双向。

常规的普通 `SPI` 使用独立的数据线进行输入和输出（`MISO` 和 `MOSI`），而四线串行外设接口则动态配置数据线，使其能够最佳地用作输出来向闪存发送数据，或用作输入来从闪存读取数据。从输入切换到输出需要两个时钟周期，如图 6-2 所示。

![四线串行外设接口的时序图。它包括信号 n C S、S C L K、输入输出端口 0、1、2 和 3。各个阶段包括指令、地址、a l t、空转周期和数据，输入和输出线在空转周期阶段之后从输出切换为输入。](img/600499_1_En_6_Fig2_HTML.jpg)

图 6-2 四线串行外设接口时钟周期轨迹

每个时钟周期传输四位数据，位顺序为：在第一个时钟周期，`IO0` 发送位 0，`IO1` 发送位 1；在第二个时钟周期，发送位 4、5、6 和 7。实际上，一个字节仅需两个时钟周期即可传输完毕。

`QSPI` 还定义了一种双倍数据速率模式，在该模式下，数据线上的电压可以在上升沿和下降沿都发生变化，其效果是每个时钟周期发送 2 位数据，从而使有效传输速率翻倍。

这在图 6-3 的示意图中进行了展示。在此图中，顶部的线（迹线）是时钟周期。要使双倍模式工作，微控制器和闪存芯片都必须支持该模式。

![包含三个信号的时序图。顶部信号是一系列高低脉冲。第二个信号标记为模式，指示两个状态之间的转换。第三个信号具有值 M 7 和 M 6，转换由垂直虚线指示。](img/600499_1_En_6_Fig3_HTML.jpg)

图 6-3 `QSPI` 双倍数据速率模式

现代闪存芯片通常与 `SPI` 和 `QSPI` 引脚兼容。

使用四线串行外设接口的优势在于，与使用并行存储器总线的解决方案相比，它涉及的引脚数量更少，并且可以将多个设备连接到单个 `QSPI` 接口，通过使用片选引脚来选择特定设备。

特定处理器上 `QSPI` 的细节因制造商而异，并且可能包括诸如 `DMA`（直接存储器访问）支持等功能。底层芯片特定的驱动程序代码可通过芯片供应商提供的相应 `HAL`（硬件抽象层）代码进行访问。

接下来的两节将概述 Nordic Semiconductor 和 STM32 设备中的 `QSPI` 支持示例。

Nordic `nRF52840` 处理器中的 `QSPI` 外设是一种多功能设备，支持单线/双线/四线 `SPI` 输入/输出，时钟频率可在 2–32 MHz 范围内配置，支持对外部闪存的单字读/写访问，并支持用于块读写传输的 `DMA`（使用 Nordic EasyDMA `DMA` 架构）。`EasyDMA` 可实现高达 16 MB/秒的读取速率。此外，Nordic `nRF52840` `QSPI` 外设允许直接从外部闪存执行程序代码（即 `XIP`，就地执行）。`XIP` 的一个关键优势是，要执行的代码无需加载到 RAM 或处理器闪存代码存储器中。如图 6-4 所示。

![一个 Q S P I 系统，带有连接到 Q S P I 模块的各种操作信号：激活、读取开始、写入开始、擦除开始、停用和读取停止。在 Q S P I 模块内部，有两个标记为 easy D M A 和 X I P 的模块。](img/600499_1_En_6_Fig4_HTML.jpg)

图 6-4 `QSPI` 与就地执行 (`XIP`)

为了使用 `QSPI` 外设进行就地执行 (`XIP`)，必须将 `XIP` 存储器区域的起始地址映射到外部闪存的 `XIPOFFSET` 地址处开始（见图 6-5）。

![一个包含不同存储器区域的系统地址映射图。系统地址映射包括 R A M、外设、S R A M、X I P 和代码区域，并带有地址。右侧是一个外部闪存，包含一个 X I P 区域和一个 X I P 偏移量。](img/600499_1_En_6_Fig5_HTML.jpg)

图 6-5 显示 `XIP` 存储器映射的系统地址映射图

有关在 Nordic Semiconductor 设备上使用 `QSPI` 的更多信息，请参阅 Nordic Semiconductor 文档 [1, 2]。

`QSPI` 在其他处理器架构（例如 STM32 系列处理器）中的实现方式存在差异。STM32 处理器系列各成员中 `QSPI` 外设实现的详细信息，请参见 ST `AN4760` 应用笔记《STM32 微控制器和微处理器上的四线串行外设接口》[3]。

不同处理器系列成员之间的细节有所不同。例如，STM32F4 系统架构围绕一个 32 位多层 `AHB` 总线矩阵构建，该矩阵将多个主设备与多个从设备互连。`Cortex-M4` 处理器可以通过 `S` 总线访问外部四线串行外设接口存储器。`AHB` 总线矩阵上的所有主设备（如 `DMA1`、`DMA2`、`USB OTG HS`、`MAC 以太网`、`LTDC` 和 `DMA2D`）都可以访问四线串行外设接口外设。对四线串行外设接口的访问可以是基于寄存器的访问，也可以是内存映射区域访问，并且可以在必要时使用 `DMA`。

图 6-6 中的示意图说明了 `QSPI` 设备如何融入处理器架构。

![一个微控制器系统的框图，包含 Cortex M 4 内核、G P D M A、M A C、以太网、U S B H S、O T G H S 和 Chrom A R T。这些组件与存储器及其他外设总线元素之间的连接已突出显示。](img/600499_1_En_6_Fig6_HTML.jpg)

图 6-6 STM32 处理器中的 `QSPI`

Nordic 设备中用于操作 `QSPI` 闪存的驱动程序代码位于源文件 `zephyr/drivers/flash/nrf_qspi_nor.c` 中，而 STM32 设备中用于操作 `QSPI` 闪存的驱动程序代码则位于源文件 `zephyr/drivers/flash/flash_stm32_qspi.c` 中。

## SDC 与 MMC 卡

`SDC` 和 `MMC` 卡本质上由闪存阵列与内置的板载（微）控制器组成。读取、写入、擦除、磨损均衡以及错误处理与报告等闪存操作均在存储卡内部完成。存储卡与主机控制器之间的数据传输以 512 字节的数据块形式进行。实际上，从上层软件的角度来看，可以将 `SDC` 或 `MMC` 卡视为一种通用硬盘。

图 6-7 中的框图示意性地展示了 `SDC` 和 `MMC` 卡的架构。

![一个存储卡接口系统的示意图，包含接口驱动程序、内部时钟和卡接口控制器。卡接口控制器连接至多个寄存器和 SCR。内存核心接口连接至内存核心。](img/600499_1_En_6_Fig7_HTML.jpg)

图 6-7 `SDC` 和 `MMC` 卡的架构示意图

Zephyr RTOS 支持多种 SD 卡控制器，并提供了通过 SPI 连接 SD 卡的支持。这些驱动程序利用磁盘驱动接口，使得文件系统能够通过磁盘访问 API 访问 SD 卡。Zephyr 支持标准容量和高容量 SD 卡。

当前的 Zephyr 固件不支持在系统运行时插入或移除卡，这意味着所使用的卡必须在启动时存在，并且在系统运行期间不得移除。

Zephyr SD 存储卡（SDMMC）子系统由 Zephyr RTOS 磁盘驱动 API 透明地使用。它也可以用于直接在块级别访问存储卡中的数据。SDMMC 子系统使用 SD 主机控制器 API 与连接的 SD 卡进行通信。

## 通过 SPI 支持 SD 卡

要构建一个通过 SPI 访问 SD 卡的应用，需要在设备树中添加一个适当的片段，以便为给定的处理器 SPI 接口添加一个 SD 卡节点。后续章节将介绍设备树配置。所示的设备树片段展示了将引脚 PA27 设置为片选，并在 SD 卡初始化后以 24 MHz 运行 SPI 总线：

```
&spi1 {
status = "okay";
cs-gpios = ;
sdhc0: sdhc@0 {
compatible = "zephyr,sdhc-spi-slot";
reg = ;
status = "okay";
label = "SDHC_0";
mmc {
compatible = "zephyr,sdmmc-disk";
status = "okay";
label = "SDMMC_0";
};
spi-max-frequency = ;
};
};
```

在正确的设备树配置下，当应用构建完成且电路板启动时，文件系统驱动程序将自动检测并初始化 SD 卡。

## Zephyr RTOS 磁盘访问 API

配置选项为 `CONFIG_DISK_ACCESS`。

该 API 有一个用于在执行任何 IO 调用前进行初始化的函数：`int disk_access_init(const char *pdrv)`，其中 `pdrv` 是磁盘名称。

还有一个用于获取磁盘状态的函数：`int disk_access_status(const char *pdrv)`。

将数据从磁盘读取到内存缓冲区的函数为：

```
int disk_access_read(const char *pdrv, uint8_t *data_buf,
                     uint32_t start_sector, uint32_t num_sector)
```

其中 `pdrv` 是磁盘名称，`data_buf` 是指向用于存放读取数据的内存缓冲区的指针，`start_sector` 是要读取的起始磁盘扇区，`num_sector` 是要读取的磁盘扇区数量。

对应的写入函数为：

```
int disk_access_write(const char *pdrv, const uint8_t *data_buf,
                      uint32_t start_sector, uint32_t num_sector)
```

还有一个 `ioctl` 函数 `int disk_access_ioctl(const char *pdrv, uint8_t cmd, void *buff)`，可用于获取磁盘参数和配置磁盘参数。

## Zephyr 文件系统 API

Zephyr RTOS 文件系统 API 基于虚拟文件系统交换层（VFS）的概念，应用程序通过它可以在不同的挂载点（例如 `/fatfs` 和 `/lfs`）挂载多个文件系统。

挂载点是一个数据结构，包含实例化、挂载和操作文件系统所需的信息。文件系统交换层将应用程序与直接访问特定文件系统 API 的需求解耦。在 Zephyr 中，文件系统的实现或库通过文件系统注册 API 进行插入或移除。一个文件系统实现拥有一个全局唯一的整数标识符。`FS_TYPE_EXTERNAL_BASE` 用于避免与树内标识符冲突。

```
int fs_register(int type, const struct fs_file_system_t *fs);
int fs_unregister(int type, const struct fs_file_system_t *fs);
```

挂载点用作磁盘卷名，文件系统库在格式化或挂载磁盘时使用此名称。

文件系统的声明如下代码片段所示：

```
static struct fs_mount_t mp = {
    .type = FS_FATFS,
    .mnt_point = FATFS_MNTP,
    .fs_data = &fat_fs,
};
```

此处，`FS_FATFS` 是文件系统类型，例如 FatFs 或 LittleFS；`FATFS_MNTP` 是文件系统将被挂载的挂载点，而 `fat_fs` 是 `fs_mount()` API 使用的文件系统数据。

Zephyr 文件系统 API 与标准 POSIX 文件系统 API 非常相似。访问给定文件系统的句柄是一个指向 `struct fs_file_t` 类型数据结构的指针，并且在首次使用前，需要通过 `fs_file_t_init()` 进行初始化。

```
static inline void fs_file_t_init(struct fs_file_t *zfp)
```

对于文件目录，在调用 `fs_opendir()` 之前，需要使用 `fs_dir_t_init()` 初始化一个 `struct fs_dir_t` 类型的变量。

```
static inline void fs_dir_t_init(struct fs_dir_t *zdp)
```

文件通过 `struct fs_file_t` 实例进行引用，并通过 `fs_open()` 打开/创建，并与数据流关联。

```
int fs_open(struct fs_file_t *zfp, const char *file_name, fs_mode_t flags)
```

标志位可以是 0，或者是以下一个或多个标志的二进制组合：`FS_O_READ`（以读方式打开）、`FS_O_WRITE`（以写方式打开）、`FS_O_RDWR`（以读写方式打开，即 `FS_O_READ | FS_O_WRITE`）、`FS_O_CREATE`（如果文件不存在则创建）、`FS_O_APPEND`（每次写入前将位置移动到文件末尾）。如果标志位设置为 0，该函数将尝试打开一个已存在的文件，但不具有读写权限；这可用于，例如，检查文件是否存在。

`fs_open()` 成功时返回 0，如果文件已在使用中则返回 `-EBUSY`，如果文件名无效则返回 `-EINVAL`，如果尝试以写方式打开只读文件，或尝试在已使用 `FS_MOUNT_FLAG_READ_ONLY` 标志挂载的系统上创建文件则返回 `-EROFS`，如果文件路径不可用（例如由于挂载点错误）则返回 `-ENOENT`，如果底层文件系统驱动程序未实现则返回 `-ENOTSUP`。负的 errno 码取决于所使用的文件系统后端。文件使用 `int fs_close(struct fs_file_t *zfp)` 关闭，并使用 `int fs_unlink(const char *path)` 取消链接/删除。

文件和目录可以使用 `int fs_rename(const char *from, const char *to)` 重命名。

源路径（`from`）可以指向文件或目录。目标路径中的所有中间目录必须已存在。如果源路径指向一个文件，则目标路径必须包含完整的文件名路径，而不仅仅是新的父目录。如果指定目标路径处已存在对象，则在重命名操作生效之前，该对象将被取消链接（即，目标位置已存在的文件将被删除）。在 Zephyr RTOS 中（目前），文件不能在不同的挂载点之间移动。

`fs_read()` 用于从文件中读取数据：

```
ssize_t fs_read(struct fs_file_t *zfp, void *ptr, size_t size)
```

`fs_read()` 从文件中读取最多 `size` 字节的数据到 `ptr` 指向的缓冲区，并返回实际读取的字节数。返回值（实际读取的字节数）可能小于请求的字节数，如果在读取请求时可用字节较少的话。

数据通过 `fs_write()` 写入文件：

```
ssize_t fs_write(struct fs_file_t *zfp, const void *ptr, size_t size)
```

返回值是实际写入的字节数。如果函数返回负值，则文件指针未前进；如果函数返回一个小于 `size`（要写入的字节数）的非负数，则应检查全局 `errno` 变量以获取错误码，因为设备可能没有足够的空闲空间来存储所有要写入的数据。

从概念上讲，文件可以被视为一个大的字节数组，遍历文件时，一个（概念上的）游标会跟踪文件中的当前位置。`fs_seek()` 函数用于将游标移动到新的文件位置。

```
int fs_seek(struct fs_file_t *zfp, off_t offset, int whence)
```

偏移量根据 `whence` 参数添加到文件位置，`whence` 可以是 `FS_SEEK_SET`（文件开头）、`FS_SEEK_CUR`（当前位置）或 `FS_SEEK_END`（文件末尾）。`fs_tell()` 可用于检索当前文件位置：

```
off_t fs_tell(struct fs_file_t *zfp)
```

还有一个 `fs_truncate()` 函数，可用于将打开的文件截断或扩展到指定大小。

```
int fs_truncate(struct fs_file_t *zfp, off_t length)
```

`fs_sync()` 函数可用于刷新打开文件的缓存写入数据缓冲区。

```
int fs_sync(struct fs_file_t *zfp)
```

一个典型的用例是确保数据立即写入存储介质，例如，避免意外断电导致数据丢失。

## 使用目录

可以使用 `fs_mkdir()` 创建新目录：

```
int fs_mkdir(const char *path)
```

其中 `path` 是要创建的目录的路径。`fs_readdir()` 可用于读取已打开目录的条目。

```
int fs_readdir(struct fs_dir_t *zdp, struct fs_dirent *entry)
```

可以使用 `fs_closedir()` 关闭目录：

```
int fs_closedir(struct fs_dir_t *zdp)
```

`fs_mount()` 命令用于挂载文件系统并将挂载点添加到系统的已挂载文件系统列表中：

```
int fs_mount(struct fs_mount_t *mp)
```

`fs_unmount()` 可用于卸载文件系统：

```
int fs_unmount(struct fs_mount_t *mp)
```

其余的文件系统 API 函数包括：`fs_readmount()`，它遍历挂载点列表并返回指定索引处挂载点的目录名称；`fs_stat()`，它检查由 `path` 参数指定的文件或目录的状态；以及 `fs_statvfs()`，可用于获取文件系统卷的总空间和可用空间。

文件系统需要向虚拟文件系统注册。这通过以下方式完成：

```
int fs_register(int type, const struct fs_file_system_t *fs)
```

允许注册的文件系统类型数量可以通过 `CONFIG_FILE_SYSTEM_MAX_TYPES` Kconfig 选项进行控制。

## 文件系统 – 高级概述

文件系统，本质上，是在磁盘驱动器上组织存储。从系统角度来看，典型的文件系统设计是分层设计。最底层由安装文件系统的物理设备提供。该层之上是 I/O 控制层及其相关的低级设备驱动程序。再上一层是基本文件系统层，负责检索和存储原始数据块。原始块或数据的读写无需知道每个块中具体包含什么内容。再往上一层与文件组织相关。文件组织模块了解文件、文件的逻辑块以及这些逻辑块如何映射到磁盘上的物理块。其职责包括逻辑块到物理块的转换、维护空闲块列表以及根据需要将空闲块分配给文件。逻辑文件系统层处理文件细节（文件元数据），这些细节与文件本身包含的数据是分开的。

文件系统实现采用分层方法的主要优点是，它使得同一代码能够用于各种不同的文件系统，并且仅针对某些特定于文件系统的层。参见图 6-8。

![](img/600499_1_En_6_Fig8_HTML.jpg)

图 6-8 展示文件系统分层方法的概念图

## FAT 文件系统与 FatFs 概述

FAT 文件系统代表文件分配表（FAT）文件系统。其最初的设计和实现归功于比尔·盖茨和马克·麦克唐纳。FAT 规定了一种格式和程序，用于在某种存储设备（例如磁盘驱动器或某种基于内存的存储设备）上存储和组织文件。FAT 文件系统软件提供了用于访问文件和目录、为文件创建或修改时间添加时间戳、以及检索和存储文件属性（如文件大小和文件读/写属性）的 API，例如，文件可能是只读文件，或者在显示目录内容时文件是否应被隐藏。关于 FAT 起源和演变的相当详细的历史可以在维基百科上找到（[`https://en.wikipedia.org/wiki/File_Allocation_Table`](https://en.wikipedia.org/wiki/File_Allocation_Table)）。FAT 的技术细节及其设计如何演变在以下维基百科文章中描述：[`https://en.wikipedia.org/wiki/Design_of_the_FAT_file_system`](https://en.wikipedia.org/wiki/Design_of_the_FAT_file_system)。

最初，FAT 是为用于软盘而开发的，后来扩展到处理更大的硬盘驱动器。因此，存在面向不同大小文件系统的各种 FAT 版本，包括 FAT12（12 位版本 – 于 1980 年推出）、FAT16（16 位版本 – 于 1984 年随基于 DOS 3.0 的 PC 推出）和 FAT32（使用 28 位的 32 位版本 – 于 1996 年在 Windows 95 OSR2 中推出）。

文件系统的描述包括扇区和簇等术语。扇区是磁盘驱动器的存储单元。它取决于驱动器，对于 RAM 磁盘通常为 256 字节，对于硬盘通常为 512 字节。簇是文件系统的存储单元，通常是扇区大小的整数倍。

文件系统中的块可以使用连续分配策略（文件的所有块都是连续的）或链接分配策略（文件数据块作为链表存储）进行分配。FAT 使用链表方法，如图 6-9 中的示意图所示。

![](img/600499_1_En_6_Fig9_HTML.jpg)

图 6-9 FatFs 中的块分配

许多嵌入式系统应用中使用的 FAT 实现是由 ChaN 实现的，这也是 Zephyr RTOS 中使用的 FAT 实现。

FatFs 使用 ANSI C 实现，以便于移植到各种处理器架构。FatFs 代码也被设计为线程安全的，以使其适用于基于嵌入式操作系统的应用程序。FatFs 不依赖于任何特定的操作系统平台或存储介质，并定义了用于与存储设备控制模块通信的媒体接口。

给定设备控制模块的接口实现是依赖于实现的。这种将用户应用程序抽象与平台代码分离，并且低级磁盘 I/O 层（驱动程序）必须单独实现的方法，意味着一个应用系统可以有多个存储设备，每个设备都有自己的特定驱动程序。应用程序需要确保在构建时安装了正确的库和驱动程序，但从应用程序开发人员的角度来看，使用的是标准 API，底层物理介质的细节是隐藏的。

最低限度的驱动程序层实现必须提供对 `disk_status`、`disk_initialize` 和 `disk_read` 接口的支持。

`disk_status` 返回块设备状态信息，`disk_initialize` 初始化物理设备，`disk_read` 从物理设备读取数据块。

更完整的驱动程序层实现还将提供对 `disk_write()`（将扇区写入磁盘）、`disk_ioctl()`（控制设备特定功能）和 `get_fattime()`（返回当前时间）的支持。

## LittleFS 文件系统概述

LittleFS 是一个适用于微控制器的小型故障安全文件系统。最初的实现是为了实验性地获取关于如何实现一个能够抵抗断电、实现闪存磨损均衡，并且其实现使用有限内存的文件系统的知识。LittleFS 针对的典型系统是大约具有 32 KiB RAM 和 512 KiB ROM 的 32 位微控制器，此外，这些微控制器可能还配有针对大约 4 MiB 闪存存储的 SPI NOR 闪存芯片。

LittleFS 的关键特性，即断电恢复能力、磨损均衡和代码体积小，源于以下原因：嵌入式系统运行时可能随时发生断电，写入闪存具有破坏性，并且嵌入式系统的内存（RAM 和 ROM）有限。因断电导致的任何持久性数据结构的损坏都可能导致设备无法恢复。重复写入同一闪存块（即未实现磨损均衡）将导致该块磨损。在存储频繁更新的元数据时未考虑闪存磨损可能导致设备过早失效。有限的设备内存意味着依赖存储相对大量临时文件系统元数据的技术是不可行的。

LittleFS 开发中使用的设计和实现方法在 LittleFS GitHub 站点 [4] 上有详细描述。

## LittleFS 示例程序详解

本节将探讨 Zephyr 源代码仓库中提供的 LittleFS 示例 [5]。该示例涉及在 nRF52840 DK 开发板上创建并挂载基于 QSPI 的文件系统，使用 SOC（片上系统）闪存。该文件系统示例包含两个文件：一个文件用于存储系统重启次数的计数值，另一个文件则保存一个字节值模式，该模式会在每次重启时被系统地修改。此演示旨在展示数据如何在重启之间持久化，同时也说明了如何使用 Zephyr RTOS 文件系统 API。通过适当修改项目配置文件，该应用程序也可以在具有基于 SD/MMC 卡的文件系统的开发板上运行。

标记为`storage`的分区用于文件系统。如果该区域尚未包含兼容的 LittleFS 文件系统，则其内容将被替换为一个空文件系统。

构建并运行该应用程序，然后多次运行并重启，将产生类似如下的输出：

# LittleFS 读写文件示例日志

## 第一次启动与格式化

*** Booting Zephyr OS build `v3.3.99-ncs1-1` ***
在 `littlefs` 上读写文件的示例程序
区域 3 位于 `flash-controller@4001e000` 的 `0xf8000` 处，大小为 `32768` 字节
I: LittleFS 版本 `2.5`，磁盘版本 `2.0`
I: `flash-controller@4001e000:0xf8000` 处的文件系统为 `8` 个 `0x1000` 字节的块，具有 `512` 个周期
I: 大小：rd `16` ; pr `16` ; ca `64` ; la `32`
E: `WEST_TOPDIR/modules/fs/littlefs/lfs.c:1234`: 在 `{0x0, 0x1}` 处发现损坏的目录对
W: 无法挂载 (`LFS -84`)；正在格式化
I: `/lfs` 已挂载

`/lfs` 挂载：`0`
`/lfs`: `bsize` = `16` ; `frsize` = `4096` ; `blocks` = `8` ; `bfree` = `6`
列出目录 `/lfs` ...

`/lfs/boot_count` 读取计数：`0` (字节数：`0`)
`/lfs/boot_count` 写入新的启动计数 `1`：`[wr:1]`
I: 测试文件：`/lfs/pattern.bin` 未找到，正在创建一个！

------ 文件：`/lfs/pattern.bin` ------
```
01 55 55 55 55 55 55 55 02 55 55 55 55 55 55 55
03 55 55 55 55 55 55 55 04 55 55 55 55 55 55 55
05 55 55 55 55 55 55 55 06 55 55 55 55 55 55 55
07 55 55 55 55 55 55 55 08 55 55 55 55 55 55 55
09 55 55 55 55 55 55 55 0a 55 55 55 55 55 55 55
0b 55 55 55 55 55 55 55 0c 55 55 55 55 55 55 55
0d 55 55 55 55 55 55 55 0e 55 55 55 55 55 55 55
0f 55 55 55 55 55 55 55 10 55 55 55 55 55 55 55
11 55 55 55 55 55 55 55 12 55 55 55 55 55 55 55
13 55 55 55 55 55 55 55 14 55 55 55 55 55 55 55
.... 更多输出行
2f 55 55 55 55 55 55 55 30 55 55 55 55 55 55 55
31 55 55 55 55 55 55 55 32 55 55 55 55 55 55 55
33 55 55 55 55 55 55 55 34 55 55 55 55 55 55 55
35 55 55 55 55 55 55 55 36 55 55 55 55 55 55 55
37 55 55 55 55 55 55 55 38 55 55 55 55 55 55 55
39 55 55 55 55 55 55 55 3a 55 55 55 55 55 55 55
3b 55 55 55 55 55 55 55 3c 55 55 55 55 55 55 55
3d 55 55 55 55 55 55 55 3e 55 55 55 55 55 55 55
3f 55 55 55 55 55 55 55 40 55 55 55 55 55 55 55
41 55 55 55 55 55 55 55 42 55 55 55 55 55 55 55
43 55 55 55 55 55 55 55 44 55 55 55 55 55 55 55
45 55 aa
```

I: `/lfs` 已卸载
`/lfs` 卸载：`0`

## 第二次启动

*** Booting Zephyr OS build `v3.3.99-ncs1-1` ***
在 `littlefs` 上读写文件的示例程序
区域 3 位于 `flash-controller@4001e000` 的 `0xf8000` 处，大小为 `32768` 字节
I: LittleFS 版本 `2.5`，磁盘版本 `2.0`
I: `flash-controller@4001e000:0xf8000` 处的文件系统为 `8` 个 `0x1000` 字节的块，具有 `512` 个周期
I: 大小：rd `16` ; pr `16` ; ca `64` ; la `32`

`/lfs` 挂载：`0`
`/lfs`: `bsize` = `16` ; `frsize` = `4096` ; `blocks` = `8` ; `bfree` = `5`
列出目录 `/lfs` ...
`[文件] boot_count (大小 = 1)`
`[文件] pattern.bin (大小 = 547)`

`/lfs/boot_count` 读取计数：`1` (字节数：`1`)
`/lfs/boot_count` 写入新的启动计数 `2`：`[wr:1]`

------ 文件：`/lfs/pattern.bin` ------
```
02 55 55 55 55 55 55 55 03 55 55 55 55 55 55 55
04 55 55 55 55 55 55 55 05 55 55 55 55 55 55 55
06 55 55 55 55 55 55 55 07 55 55 55 55 55 55 55
08 55 55 55 55 55 55 55 09 55 55 55 55 55 55 55
0a 55 55 55 55 55 55 55 0b 55 55 55 55 55 55 55
0c 55 55 55 55 55 55 55 0d 55 55 55 55 55 55 55
0e 55 55 55 55 55 55 55 0f 55 55 55 55 55 55 55
10 55 55 55 55 55 55 55 11 55 55 55 55 55 55 55
12 55 55 55 55 55 55 55 13 55 55 55 55 55 55 55
14 55 55 55 55 55 55 55 15 55 55 55 55 55 55 55
... 更多输出行
2c 55 55 55 55 55 55 55 2d 55 55 55 55 55 55 55
2e 55 55 55 55 55 55 55 2f 55 55 55 55 55 55 55
30 55 55 55 55 55 55 55 31 55 55 55 55 55 55 55
32 55 55 55 55 55 55 55 33 55 55 55 55 55 55 55
34 55 55 55 55 55 55 55 35 55 55 55 55 55 55 55
36 55 55 55 55 55 55 55 37 55 55 55 55 55 55 55
38 55 55 55 55 55 55 55 39 55 55 55 55 55 55 55
3a 55 55 55 55 55 55 55 3b 55 55 55 55 55 55 55
3c 55 55 55 55 55 55 55 3d 55 55 55 55 55 55 55
3e 55 55 55 55 55 55 55 3f 55 55 55 55 55 55 55
40 55 55 55 55 55 55 55 41 55 55 55 55 55 55 55
42 55 55 55 55 55 55 55 43 55 55 55 55 55 55 55
44 55 55 55 55 55 55 55 45 55 55 55 55 55 55 55
46 55 ab
```

I: `/lfs` 已卸载
`/lfs` 卸载：`0`

## 第三次启动

*** Booting Zephyr OS build `v3.3.99-ncs1-1` ***
在 `littlefs` 上读写文件的示例程序
区域 3 位于 `flash-controller@4001e000` 的 `0xf8000` 处，大小为 `32768` 字节
I: LittleFS 版本 `2.5`，磁盘版本 `2.0`
I: `flash-controller@4001e000:0xf8000` 处的文件系统为 `8` 个 `0x1000` 字节的块，具有 `512` 个周期
I: 大小：rd `16` ; pr `16` ; ca `64` ; la `32`

`/lfs` 挂载：`0`
`/lfs`: `bsize` = `16` ; `frsize` = `4096` ; `blocks` = `8` ; `bfree` = `5`
列出目录 `/lfs` ...
`[文件] boot_count (大小 = 1)`
`[文件] pattern.bin (大小 = 547)`

`/lfs/boot_count` 读取计数：`2` (字节数：`1`)
`/lfs/boot_count` 写入新的启动计数 `3`：`[wr:1]`

------ 文件：`/lfs/pattern.bin` ------
```
03 aa aa aa aa aa aa aa 04 aa aa aa aa aa aa aa
05 aa aa aa aa aa aa aa 06 aa aa aa aa aa aa aa
07 aa aa aa aa aa aa aa 08 aa aa aa aa aa aa aa
09 aa aa aa aa aa aa aa 0a aa aa aa aa aa aa aa
0b aa aa aa aa aa aa aa 0c aa aa aa aa aa aa aa
0d aa aa aa aa aa aa aa 0e aa aa aa aa aa aa aa
0f aa aa aa aa aa aa aa 10 aa aa aa aa aa aa aa
11 aa aa aa aa aa aa aa 12 aa aa aa aa aa aa aa
13 aa aa aa aa aa aa aa 14 aa aa aa aa aa aa aa
15 aa aa aa aa aa aa aa 16 aa aa aa aa aa aa aa
... 更多输出行
33 aa aa aa aa aa aa aa 34 aa aa aa aa aa aa aa
35 aa aa aa aa aa aa aa 36 aa aa aa aa aa aa aa
37 aa aa aa aa aa aa aa 38 aa aa aa aa aa aa aa
39 aa aa aa aa aa aa aa 3a aa aa aa aa aa aa aa
3b aa aa aa aa aa aa aa 3c aa aa aa aa aa aa aa
3d aa aa aa aa aa aa aa 3e aa aa aa aa aa aa aa
3f aa aa aa aa aa aa aa 40 aa aa aa aa aa aa aa
41 aa aa aa aa aa aa aa 42 aa aa aa aa aa aa aa
43 aa aa aa aa aa aa aa 44 aa aa aa aa aa aa aa
45 aa aa aa aa aa aa aa 46 aa aa aa aa aa aa aa
47 aa ac
```

I: `/lfs` 已卸载
`/lfs` 卸载：`0`

## 第四次启动

*** Booting Zephyr OS build `v3.3.99-ncs1-1` ***
在 `littlefs` 上读写文件的示例程序
区域 3 位于 `flash-controller@4001e000` 的 `0xf8000` 处，大小为 `32768` 字节
I: LittleFS 版本 `2.5`，磁盘版本 `2.0`
I: `flash-controller@4001e000:0xf8000` 处的文件系统为 `8` 个 `0x1000` 字节的块，具有 `512` 个周期
I: 大小：rd `16` ; pr `16` ; ca `64` ; la `32`

`/lfs` 挂载：`0`
`/lfs`: `bsize` = `16` ; `frsize` = `4096` ; `blocks` = `8` ; `bfree` = `5`
列出目录 `/lfs` ...
`[文件] boot_count (大小 = 1)`
`[文件] pattern.bin (大小 = 547)`

`/lfs/boot_count` 读取计数：`3` (字节数：`1`)
`/lfs/boot_count` 写入新的启动计数 `4`：`[wr:1]`

------ 文件：`/lfs/pattern.bin` ------
```
04 55 55 55 55 55 55 55 05 55 55 55 55 55 55 55
06 55 55 55 55 55 55 55 07 55 55 55 55 55 55 55
08 55 55 55 55 55 55 55 09 55 55 55 55 55 55 55
0a 55 55 55 55 55 55 55 0b 55 55 55 55 55 55 55
0c 55 55 55 55 55 55 55 0d 55 55 55 55 55 55 55
0e 55 55 55 55 55 55 55 0f 55 55 55 55 55 55 55
10 55 55 55 55 55 55 55 11 55 55 55 55 55 55 55
12 55 55 55 55 55 55 55 13 55 55 55 55 55 55 55
14 55 55 55 55 55 55 55 15 55 55 55 55 55 55 55
... 更多输出行
2e 55 55 55 55 55 55 55 2f 55 55 55 55 55 55 55
30 55 55 55 55 55 55 55 31 55 55 55 55 55 55 55
32 55 55 55 55 55 55 55 33 55 55 55 55 55 55 55
34 55 55 55 55 55 55 55 35 55 55 55 55 55 55 55
36 55 55 55 55 55 55 55 37 55 55 55 55 55 55 55
38 55 55 55 55 55 55 55 39 55 55 55 55 55 55 55
3a 55 55 55 55 55 55 55 3b 55 55 55 55 55 55 55
3c 55 55 55 55 55 55 55 3d 55 55 55 55 55 55 55
3e 55 55 55 55 55 55 55 3f 55 55 55 55 55 55 55
40 55 55 55 55 55 55 55 41 55 55 55 55 55 55 55
42 55 55 55 55 55 55 55 43 55 55 55 55 55 55 55
44 55 55 55 55 55 55 55 45 55 55 55 55 55 55 55
46 55 55 55 55 55 55 55 47 55 55 55 55 55 55 55
48 55 ad
```

I: `/lfs` 已卸载
`/lfs` 卸载：`0`

# `prj.conf` 配置文件

`prj.conf` 文件内容相当直观：

```
# 可选：强制重新创建文件系统
#CONFIG_APP_WIPE_STORAGE=y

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

# `main.c` 文件包含与初始化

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

## `littlefs_flash_erase` 函数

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

## `littlefs_mount` 函数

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

## 主函数中的文件操作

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

错误处理代码使用 `goto` 语句跳转到公共的函数退出点，以处理错误情况。保留错误处理代码的编辑后代码片段展示了该函数的工作原理。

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

```c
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

本章概述了作为 `Zephyr RTOS` 框架一部分的文件系统 API，并逐步讲解了一个示例应用程序，展示了如何将这些 API 与特定的文件系统 `littlefs` 结合使用。此外，还概述了 `QSPI` 接口及其用途，以及 `SD/MMC` 架构及其可能的应用场景。