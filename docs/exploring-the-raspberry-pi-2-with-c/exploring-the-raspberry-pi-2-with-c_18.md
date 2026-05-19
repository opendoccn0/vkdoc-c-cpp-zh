# D. 类 MAX7219

本附录记录了 MAX7219 类，以便于与同名芯片进行通信，适用于以下需求的用户：

*   使用 MAX7219（或 MAX7221）控制显示器
*   启用/禁用显示器
*   显示测试图案
*   配置显示位数和解码模式
*   配置显示亮度
*   驱动显示器

## 包含文件

使用默认构建和安装 `PREFIX=/usr/local` 时，您安装的 librpi2 头文件应位于 `/usr/local/include`。在您的程序中使用：

`#include <librpi2/max7219.hpp>`

如有必要，请添加编译器选项 `-I/usr/local/include`。

## 链接

使用默认构建和安装 `PREFIX=/usr/local` 时，您安装的 librpi2 库应位于：

`/usr/local/lib/librpi2.a`

链接您的程序时，请在 Makefile 的链接步骤中添加选项 `-L/usr/local/lib -lrpi2`。

## 类定义

MAX7219 类公开的部分如下所示：

`class MAX7219 {`

    `...为清晰起见，隐藏了私有和保护部分...`

`public:`

    `MAX7219(int clk,int din,int load);`

    `int nop();                                // 空操作`

    `int shutdown();                           // 关闭设备`

    `int test(bool on);                        // 显示测试模式`

    `int enable();                             // 启用正常操作`

    `int config_decode(int digit,bool decode); // 每位数的解码模式`

    `int config_digits(int n_digits);          // 配置 1-8 位数`

    `int config_intensity(int n);              // 配置亮度 0-15`

    `int data(int digit,int data);`

`};`

### MAX7219::MAX7219

该类的构造函数需要以下参数：

`MAX7219::MAX7219(int clk,int din,int load);`

三个参数决定了 MAX7219 与树莓派 GPIO 引脚的连接方式：

`clk`：连接到 MAX7219 CLK 输入（时钟）的 GPIO 输出   `din`：连接到 MAX7219 DIN 输入（数据输入）的 GPIO 输出   `load`：连接到 MAX7219 LOAD 输入（加载选通）的 GPIO 输出  

作为构造函数执行的一部分，将执行以下步骤（请查看 librpi 子目录中的 max7219.cpp）：

`clk` GPIO 引脚被配置为输出   `din` GPIO 引脚被配置为输出   `load` GPIO 引脚被配置为输出   `clk` 引脚被设置为低电平 (0)   `din` 引脚被设置为高电平 (1)   `load` 引脚被设置为低电平 (0)   为 max7219 设备配置了一些默认时序  

作为此构造函数初始化的一部分，会使用 GPIO 类。但是，如果 GPIO 访问失败，构造函数不会返回任何错误指示。因此，您应在此之前实例化 GPIO 类并测试其是否成功（请参阅附录 A）。一旦一个 GPIO 实例成功，其他实例也保证成功，因为它们共享公共资源。

下面给出一个实例化示例：

`GPIO gpio;`

`if ( gpio.get_error() != 0 ) {  // 测试 GPIO 是否打开成功`

    `fprintf(stderr,"%s: GPIO\n",strerror(errno);`

    `exit(1);`

`}`

`MAX7219 max7219(16,26,21);      //` `实例化 max7219 设备`

### MAX7219::enable

使用此方法启用 MAX7219 芯片。在上电和配置 GPIO 引脚的过程中，芯片可能会进入“关闭”状态。

然而，Maxim 数据手册警告：

*   通常，MAX7219/MAX7221 退出关闭模式所需时间少于 250μs。显示驱动器可以在关闭模式下进行编程，并且关闭模式可以被显示测试功能覆盖。

因此，在使设备退出关闭模式时，请留出一些时间。

方法原型如下：

`int MAX7219::enable();`

如果 GPIO 操作失败，该调用将返回错误（非零值）。以下是一些示例代码：

`MAX7219 max7219(16,26,21);`

`int rc;`

`rc = max7219.enable();`

`assert(!rc);`

### MAX7219::config_intensity

此方法控制 MAX7219 驱动器输出的亮度，级别范围为 0 到 15：

`int config_intensity(int n);`

如果值 n 超出范围，该方法调用返回 `EINVAL`。否则返回零表示成功。初始化显示器时，最好先将其配置为最低亮度级别，直到完全配置完毕，以避免烧坏 LED 段或像素（取决于设备连接的对象）。此处给出一个示例：

`MAX7219 max7219(16,26,21);`

`int rc;`

`rc = max7219.config_intensity(0); // 设置最低亮度`

`assert(!rc);`



### MAX7219::config_digits

为驱动器设置低强度后，需要选择显示的位数。这一步同样重要，因为例如，如果设备当前只显示一位数字，由于没有其他数字进行多路复用，显示电流会很大。以下是该方法的调用签名：

`int config_digits(int n_digits);`

调用成功时返回零，否则返回系统错误码。如果位数超出范围，则返回 `EINVAL`。

以下代码演示了如何将显示器设置为使用八位数字：

`MAX7219 max7219(16,26,21);`

`int rc;`

`rc = max7219.config_digits(8);`

`assert(!rc);`

### MAX7219::config_decode

MAX7219 驱动芯片能够将 LED 作为独立数据位驱动，或将模式解码为七段数码管（带小数点）显示。要控制此功能，请使用：

`int config_decode(int digit,bool decode);`

调用成功时返回零，否则返回系统错误码。

要将设备设置为不解码指定位数（正如我们在矩阵项目中所做的那样），请使用如下所示的循环（针对八行）：

`MAX7219 max7219(16,26,21);`

`int rc;`

`for ( int dx=0; dx<=7; ++dx ) {`

    `max7219.config_decode(dx,0); // 不进行 BCD 解码`

`}`

如果你驱动的是七段数码管，那么你可能希望为每个数字使用芯片的段解码逻辑。将循环改为：

`for ( int dx=0; dx<=7; ++dx ) {`

    `max7219.config_decode(dx,1<<dx); // 为数字 dx 解码 BCD`

`}`

上述循环为每个需要解码的位配置了 1 位。

### MAX7219::data

要更改指定位数的显示数据，请使用 `data()` 方法：

`int data(int digit,int data);`

成功时返回零，否则返回系统错误码。数字从零开始选择，直到你配置的最大数量。该芯片最多支持数字 7（最多八位显示）。要显示的数据由 data 参数提供。

当不使用 BCD 解码时，data 参数的全部 8 位将映射到八条驱动线（连接到段或独立 LED）。当使用 BCD 编码时，低 4 位用于映射到段显示（映射关系请参见 MAX7219 数据手册）。在 BCD 模式下，发送 `0x04` 将使七段数码管显示数字 4，不带小数点。通过将第 7 位设置为 1 来启用小数点。例如，`0x84` 显示带小数点的数字 4。

以下是一个示例：

`MAX7219 max7219(16,26,21);`

`int rc;`

`rc = max7219.data(3,0x84); // 数字 3 == 带小数点的 4`

`assert(!rc);`

### MAX7219::test

此类方法告诉 MAX7219 芯片进入“测试模式”，当参数为 true 时，显示所有可能的段或 LED。将参数设置为 false 以禁用测试模式：

`int test(bool on);`

以下示例演示了如何将设备置于测试模式 1 秒钟：

`MAX7219 max7219(16,26,21);`

`int rc;`

`rc = max7219.test(true);`

`assert(!rc);`

`sleep(1);`

`rc = max7219.test(false);`

`assert(!rc);`

### MAX7219::shutdown

此类方法向 MAX7219 设备发送命令，使其进入“关断模式”。使用 `enable()` 方法重新启动设备（留出一些时间进行初始化）。

来自 Maxim 数据手册：

*   当 MAX7219 处于关断模式时，扫描振荡器停止，所有段电流源被拉至地，所有位驱动器被拉至 V+，从而熄灭显示。... 数字和控制寄存器中的数据保持不变。关断模式可用于节省功耗，或通过连续进入和退出关断模式来作为警报闪烁显示。

方法原型如下：

`int shutdown();`

调用成功时返回零，否则返回系统错误码。下面提供了一个关断示例：

`MAX7219 max7219(16,26,21);`

`int rc;`

`rc = max7219.shutdown();`

`assert(!rc);`

### MAX7219::nop

此方法导致发送设备的“空操作”命令。在生成需要精确时序的显示效果时，你可能会用到它。该方法调用签名不需要参数：

`int nop();`

当 GPIO 正常工作时返回零，否则返回系统错误码。以下是一个代码片段示例：

`MAX7219 max7219(16,26,21);`

`int rc;`

`rc = max7219.nop();`

`assert(!rc);`

## 初始化流程

必须记住，MAX7219 芯片与其他外设一样，可能无法像你的树莓派那样快速地处理命令。使用此类驱动 MAX7219 芯片显示器的推荐流程如下（假设引脚分配来自构造函数）：

等待 250 μs，以防设备刚进入关断模式   调用 MAX7219::enable   等待 250 μs，以防设备正在退出关断模式（并进行初始化）   使用 MAX7219::config_intensity 配置最低强度   使用 MAX7219::config_digits 配置最大显示位数   使用 MAX7219::config_intensity 配置正常强度（3 是一个值得尝试的好值）   使用循环和 MAX7219::config_decode 为所有数字配置解码模式   可选地，使用 MAX7219::data 为每个数字清空显示（初始化）

