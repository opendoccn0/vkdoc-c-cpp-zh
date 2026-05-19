# F. 类 MTop 和 Diskstat

本附录记录了第 3 章中 mtop 项目所使用的 MTop 和 Diskstat 类。它们用于收集信息以显示在 LED 矩阵上，例如：

*   通用 CPU 使用率（类 MTop）
*   通用磁盘 I/O 使用率（类 Diskstat）

## 包含文件

使用默认构建和默认安装 `PREFIX=/usr/local` 时，你安装的 librpi2 头文件应位于 `/usr/local/include`。在你的程序中，使用：

`#include <librpi2/mtop.hpp>`

如有必要，请添加编译器选项 `-I/usr/local/include`。

## 链接

使用默认构建和默认安装 `PREFIX=/usr/local` 时，你安装的 librpi2 库应位于此处：

`/usr/local/lib/librpi2.a`

链接你的程序时，请在 makefile 的链接步骤中添加选项 `-L/usr/local/lib -lrpi2`。

## MTop 类定义

Matrix 类的公共部分如下所示（请注意此类如何继承自 MAX7219，后者在附录 D 中有文档说明）：

`class MTop {`

    `...为清晰起见已省略...`

`public:`

    `MTop();`

    `int sample(std::vector<double>& cpus);  // 返回 CPU 百分比`

    `double total_cpu_pct() const;           // 返回上次的总 CPU 百分比`

    `double memory_pct();                    // 返回已用内存百分比`

    `double swap_pct();                      // 返回已用交换空间百分比`

`};`

### MTop::MTop

`Mtop` 类提供了一个默认构造函数，用于在内部初始化对象：

`MTop();`

初始化后，其目的是收集有关 CPU 和内存的系统使用信息。下面给出了 MTop 的实例化示例：

`MTop mtop;`

### MTop::sample

每次调用 `sample()` 方法时，都会在内部捕获 CPU 使用信息。但是，在返回任何有意义的信息之前，必须调用此方法两次或更多次。第一次调用只是预加载统计数据，而后续每次调用将返回当前调用与前一次调用之间的使用差异。方法原型如下：

`int sample(std::vector<double>& cpus);`

值通过 `std::vector<double>` 参数返回，该参数通过引用传递。`sample()` 方法首先将向量清空为一个空容器，然后根据系统找到的 CPU 数量填充它。对于树莓派 2，这应该是四个。每个向量单元返回的值是 0 到 100.0 之间的利用率百分比。

以下代码说明了设置和调用循环的示例：

`#include <vector>`

`MTop mtop();`

`std::vector<double> cpus;`

`mtop.sample(cpus);       // 初始采样`

`for (;;) {`

    `mtop.sample(cpus);   // 返回采样差异`

    `for ( size_t cpu=0; cpu<cpus.size(); ++cpu ) {`

        `double pct_utilization = cpus[cpu];`

        `...`

    `}`

`}`

### MTop::total_cpu_pct

当在 `sample()` 方法之后立即调用 `total_cpu_pct()` 方法时，会计算出总 CPU 利用率百分比（0.0 到 100.0）。mtop 工具使用此值来驱动总 CPU 使用率仪表，如第 3 章所述。函数原型为：

`double total_cpu_pct() const;`

下面提供了使用示例：

`#include <vector>`

`MTop mtop();`

`std::vector<double> cpus;`

`double total_pct;`

`mtop.sample(cpus);       // 初始采样`

`for (;;) {`

    `mtop.sample(cpus);   // 返回采样差异`

    `total_pct = mtop.total_cpu_pct();`

    `for ( size_t cpu=0; cpu<cpus.size(); ++cpu ) {`

        `double pct_utilization = cpus[cpu];`

        `...`

    `}`

`}`



### MTop::memory_pct

`memory_pct()` 方法在调用时检查系统状态，并以可用内存总量的百分比形式确定系统内存使用率。其目的是返回一个可在矩阵显示器上显示的百分比。调用签名很简单：

`double memory_pct();`

该方法在采样循环中的使用如下所示：

`#include <vector>`

`MTop mtop();`

`std::vector<double> cpus;`

`double total_pct, pct_memory;`

`mtop.sample(cpus);       // 初始采样`

`for (;;) {`

    `mtop.sample(cpus);   // 返回采样差值`

    `total_pct = mtop.total_cpu_pct();`

    `pct_memory = mtop.memory_pct();`

    `for ( size_t cpu=0; cpu<cpus.size(); ++cpu ) {`

        `double pct_utilization = cpus[cpu];`

        `...`

    `}`

`}`

### MTop::swap_pct

此对象方法用于确定调用时正在使用的交换空间量，以百分比表示。调用签名如下：

`double swap_pct();`

该方法在采样循环中的使用如下所示：

`#include <vector>`

`MTop mtop();`

`std::vector<double> cpus;`

`double total_pct, pct_memory, pct_swap;`

`mtop.sample(cpus);       // 初始采样`

`for (;;) {`

    `mtop.sample(cpus);   // 返回采样差值`

    `total_pct = mtop.total_cpu_pct();`

    `pct_memory = mtop.memory_pct();`

    `pct_swap = mtop.swap_pct();`

    `for ( size_t cpu=0; cpu<cpus.size(); ++cpu ) {`

        `double pct_utilization = cpus[cpu];`

        `...`

    `}`

`}`

## MTop 采样循环时序

上述采样循环未显示 `mtop` 命令所使用的延迟。如果您正在修改代码或编写自己的 MTop 版本，以下是一个推荐的起点：

`#include <vector>`

`MTop mtop();`

`std::vector<double> cpus;`

`double total_pct, pct_memory, pct_swap;`

`mtop.sample(cpus);       // 初始采样`

`mswait(600);             // 延迟 600 毫秒`

`for (;;) {`

    `mtop.sample(cpus);   // 返回采样差值`

    `total_pct = mtop.total_cpu_pct();`

    `pct_memory = mtop.memory_pct();`

    `pct_swap = mtop.swap_pct();`

    `for ( size_t cpu=0; cpu<cpus.size(); ++cpu ) {`

        `double pct_utilization = cpus[cpu];`

        `...`

    `}`

    `mswait(80);          // 延迟 80 毫秒`

`}`

您可以提供自己的延迟，或复用 librpi2 库中 piutils.hpp 文件提供的延迟：

`#include <librpi2/piutils.hpp>`

可用的 C++ 函数如下：

`void nswait(unsigned long ns); // 纳秒`

`void uswait(unsigned long us); // 微秒`

`void mswait(unsigned long ms); // 毫秒`

## Diskstat 类定义

Diskstat 类是一个对象，允许调用者收集磁盘利用率统计信息，正如第 3 章中 mtop 命令所使用的那样。Diskstat 类的公共部分如下所示：

`class Diskstat {`

    `...为清晰起见已省略...`

`public:`

    `Diskstat();`

    `double pct_io();`

`};`

### Diskstat::Diskstat

默认构造函数仅为最终用户初始化对象的内部状态。其实例化示例如下：

`Diskstat diskstat;   // 磁盘统计对象，已准备就绪`

### Diskstat::pct_io

此方法计算已发生的磁盘 I/O 量，以百分比表示（0.0 到 100.0）。其调用签名很简单：

`double pct_io();`

使用示例如下所示：

`Diskstat diskstat;`

`double io_pct;`

`io_pct = diskstat.pct_io(); // 获取 I/O 百分比`

Linux 中没有指示最大 I/O 量的资源。因此，Diskstat 类通过每次调用 `pct_io()` 方法来跟踪 I/O 使用情况。当它对系统进行采样时，如果遇到更多的 I/O 时间（以毫秒为单位），该对象会将其记录为新的最大值。通过这种方式，可以计算并返回 I/O 的百分比。

这种方法的一个明显结果是，早期的 I/O 读数会偏高，直到观察到更高的最大值。请记住，此功能旨在用于 MTop 显示结果，而非精确的统计。

