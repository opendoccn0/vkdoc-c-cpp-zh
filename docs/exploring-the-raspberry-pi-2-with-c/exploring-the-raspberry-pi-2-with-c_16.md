# B. Class GPIO 2

库类 GPIO 提供了一个非常简单的 API，用于在 C++ 程序中操作 Raspberry Pi GPIO 硬件。使用这个库类，你可以立即着手定义你的应用程序，而无需重写或改编代码。

本附录适用于想要实现以下功能的人：

*   启动或停止通用时钟
*   配置 PWM 时钟
*   配置并启动 PWM 外设

有关 `include` 文件和链接说明，请参见附录 A。

## 类定义（第 2 部分）

在我们对 GPIO 类进行探讨的第二部分中，我将讨论适用于启动通用时钟和 PWM 外设的方法。

在下文中，我保留了基本的构造函数、析构函数和 `get_error()` 方法以便于参考。为了可读性，所有其他方法已被剔除：

`Class GPIO {`

    `bool    errcode;            // 如果 GPIO 打开失败，则为 errno`

`public:`

    `GPIO();`

    `∼GPIO();`

    `inline int get_error();     // 测试错误`

    `int config_clock(`

        `int gpio,`

        `Source& src,`

        `unsigned& divi,`

        `unsigned& divf,`

        `unsigned& mash,`

        `bool& enabled`

    `);`

    `// 时钟控制：GPIO 4, 12, 18, 13 或 19`

    `int start_clock(`

        `int gpio,`

        `Source src,`

        `unsigned divi,`

        `unsigned divf,`

        `unsigned mash=0,`

        `bool on_gpio=true`

    `);`

    `int stop_clock(int gpio);`

    `// PWM0: GPIO 12 或 18, PWM1: GPIO 13 或 19`

    `int pwm_configure(`

        `int gpio,`

        `PwmMode mode,`

        `bool repeat,`

        `int state,`

        `bool invert,`

        `bool fifo,`

        `PwmAlgo algorithm`

    `);`

    `int pwm_control(int gpio,s_PWM_control& control);`

    `int pwm_status(int gpio,s_PWM_status& status);`

    `int pwm_ratio(int gpio,uint32_t m,uint32_t s);`

    `int pwm_enable(int gpio,bool enable);`

    `int pwm_clear_status(int gpio,const s_PWM_status& status);`

    `int pwm_write_fifo(int gpio,uint32_t *data,size_t& n_words);`

    `bool pwm_fifo_full(int gpio);`

    `bool pwm_fifo_empty(int gpio);`

    `int get_pwm_ratio(int gpio,uint32_t& m,uint32_t& s);`

`};`



### GPIO::config_clock

该类方法返回所选通用时钟外设的信息：

`int config_clock(`

    `int gpio,`

    `Source& src,`

    `unsigned& divi,`

    `unsigned& divf,`

    `unsigned& mash,`

    `bool& enabled`

`);`

参数 `gpio` 是一个输入参数，根据表 B-1 选择一个外设。

表 B-1. GPIO 与外设

| GPIO | 外设 |
| --- | --- |
| 4 | 通用时钟 0 |
| 12 | PWM 0 时钟 |
| 18 | PWM 0 时钟 |
| 13 | PWM 1 时钟 |
| 19 | PWM 1 时钟 |

`source` 参数（通过引用）返回当前为时钟选择的振荡器源。表 B-2 记录了所使用的 GPIO 类常量。

表 B-2. GPIO 常量与时钟源

| GPIO::Source | 时钟源 |
| --- | --- |
| GPIO::Gnd | 接地（禁用） |
| GPIO::Oscillator | 振荡器（19.2 MHz） |
| GPIO::PLLA | PLLA（音频 ~393.216 MHz） |
| GPIO::PLLC | 1000 MHz（随超频变化） |
| GPIO::PLLD | 500 MHz |
| GPIO::HDMI_Aux | HDMI 辅助（216 MHz？） |

返回的 `divi` 和 `divf` 参数决定了时钟源的分频系数，这会影响频率。第 6 章 概述了如何根据这些值计算频率。

参数 `mash` 是一个返回值，取值范围为 0 到 3，表示时钟信号的变化方式。同样，第 6 章 描述了该参数的作用。

最后，返回的布尔参数 `enabled` 指示时钟是否已启用（启动）。

函数在失败时返回非零系统错误码，成功时返回零。

假设类 `GPIO` 已被实例化为 `gpio`，以下示例展示了如何查询通用时钟的当前设置：

`GPIO gpio;`

`...`

`int rc;`

`GPIO::Source src;`

`unsigned divi, divf, mash;`

`bool enabled;`

`rc = gpio.config_clock(`

    `4,      // 输入：通用时钟 GPIO`

    `src,    // 输出：返回源`

    `divi,   // 输出：返回 divi`

    `divf,   // 输出：返回 divf`

    `mash,   // 输出：返回 mash`

    `enabled // 输出：返回启用状态`

`);`

`assert(!rc);`

### GPIO::start_clock

`start_clock()` 类方法提供了一种便捷的方式来启动通用时钟或 PWM 时钟。否则，这将是一个繁琐的过程，正如库模块 `gpio.cpp` 中该方法的实现所证明的那样。您可以避免所有这些麻烦，直接调用此方法：

`int start_clock(`

    `int gpio,`

    `Source src,`

    `unsigned divi,`

    `unsigned divf,`

    `unsigned mash=0,`

    `bool on_gpio=true`

`);`

参数 `gpio` 选择时钟外设的方式与 `config_clock()` 方法相同。参数 `src`、`divi`、`divf` 和 `mash` 共同决定了如何设置时钟外设。同样，请参阅 `config_clock()` 以了解正确的输入值。参数 `mash` 在未提供时默认为零。

参数 `on_gpio` 默认为 true，这意味着涉及的 GPIO 引脚被配置为输出。这是一种便利，可以为给定的 GPIO 选择正确的备用功能，以便在外部看到时钟信号。如果您打算自己处理此操作（使用附录 A 中记录的方法之一），请提供 false。

需要注意的是，此方法在等待时钟成功启动期间会阻塞一段时间。

以下示例展示了通用时钟的启动：

`GPIO gpio;`

`...`

`int rc;`

`rc = gpio.start_clock(`

    `4,                 // 启动通用时钟`

    `GPIO::Oscillator,  // 19.2 MHz 源`

    `5,                 // divi`

    `0,                 // divf`

    `0,                 // mash`

    `true               // 在 GPIO 4 上启用时钟`

`);`

`assert(!rc);`

### GPIO::stop_clock

当您需要停止时钟外设时，请使用 `stop_clock()` 方法：

`int gpio.stop_clock(int gpio);`

时钟外设由给定的 GPIO 编号选择（请查阅 `config_clock()` 方法的值表）。`stop_clock()` 成功时返回状态零，否则返回系统错误码。

请注意，在例程等待成功状态更改并返回调用者之前，可能会有延迟。

以下是停止通用时钟的示例：

`GPIO gpio;`

`...`

`int rc;`

`rc = gpio.stop_clock(4);`

`assert(!rc);`

### GPIO::pwm_configure

`pwm_configure()` 负责完成启动所选 PWM 外设所需的多个步骤。这可能是一个难以启动的外设。

有两个用户 PWM 外设可用：

PWM0   PWM1  

两者共享同一个时钟（此时钟与通用时钟不同）。此方法调用执行以下一般步骤：

禁用 DMA（如果之前使用过）   禁用 PWM 外设   执行短暂延迟   清除外设错误标志   配置 PWM 参数   清除 FIFO   再执行 10 μs 的延迟  

在调用此方法之前，预计您已经使用 `start_clock()` 配置了 PWM 时钟，除非已经完成。调用签名如下：

`int pwm_configure(`

    `int gpio,`

    `PwmMode mode,`

    `bool repeat,`

    `int state,`

    `bool invert,`

    `bool fifo,`

    `PwmAlgo algorithm`

`);`

函数返回值在成功时为零，失败时为非零系统错误码。

使用的 PWM 外设由输入参数 `gpio` 选择。唯一有效的 GPIO 引脚如表 B-3 所示。

表 B-3. GPIO 引脚及其外设

| GPIO | 外设 |
| --- | --- |
| 12 | PWM 0 时钟 |
| 18 | PWM 0 时钟 |
| 13 | PWM 1 时钟 |
| 19 | PWM 1 时钟 |

同时假设您已经自己为 GPIO 引脚设置了正确的配置，或者已安排将其作为 `start_clock()` 的一部分完成。

`PwmMode` 输入参数 `mode` 可以取表 B-4 中列出的值之一（更多信息请参见第 7 章）。

表 B-4. PwmMode 及其值

| GPIO::PwmMode | 描述 |
| --- | --- |
| GPIO::Serialize | 串行化 PWM 数据 |
| GPIO::PWM_Mode | 生成 PWM 信号 |

布尔输入参数 `repeat` 适用于使用来自 FIFO 的输入数据。如果 FIFO 变空，请使用值 true 来重复输出 FIFO 中的最后一个值。

输入值 `state` 表示您所需信号的起始状态。这应为 0（低电平）或 1（高电平）。

如果您希望输出信号反转，布尔输入参数 `invert` 应为 true。正常使用时，提供 false。

布尔参数 `fifo`，当为 true 时，表示您将从 FIFO 队列提供值。当为 false 时，不使用 FIFO。

最后一个输入参数 `algorithm` 指示要使用的 PWM 输出算法。这些算法总结在表 B-5 中。

表 B-5. 输入算法

| GPIO::PwmAlgo | 描述 |
| --- | --- |
| GPIO::PwmAlgorithm | 使用脉冲平均得到 PWM 电平 |
| GPIO::MSAlgorithm | 使用标记/间隔信号生成 |

以下是一个示例：

`GPIO gpio;`

`int rc;`

`...`

`rc = gpio.pwm_configure(`

    `12,                 // GPIO 12 具有 PWM 0 输出`

    `GPIO::PWM_Mode,     // PWM 模式（非串行化数据）`

    `false,              // 不重复（此处不使用 FIFO）`

    `0,                  // 初始状态为低电平`

    `false,              // 不反转信号`

    `false,              // 不使用 FIFO`

    `GPIO::MSAlgorithm   // 使用标记/间隔格式`

`);`

`assert(!rc);`



### GPIO::pwm_ratio

使用此方法设置 PWM 外设的占空比。如果外设已在运行，则当前周期完成后会立即设置新的占空比：

`int pwm_ratio(int gpio,uint32_t m,uint32_t s);`

输入值 `gpio` 是选择 PWM 外设的 GPIO 引脚。输入参数 `m` 和 `s` 分别设置整数形式的标记计数和间隔计数。函数成功时返回零，否则返回系统错误码：

`GPIO gpio;`

`int rc;`

`...`

`rc = gpio.pwm_ratio(18,100,50); // 设置 50% 的占空比`

`assert(!rc);`

### GPIO::pwm_enable

可以使用以下方法调用随意启用或禁用 PWM 外设。这直接控制 ARM 外设。请注意，这不会影响其时钟：

`int pwm_enable(int gpio,bool enable);`

方法成功时返回零，否则返回系统错误码。示例如下：

`GPIO gpio;`

`int rc;`

`...`

`rc = gpio.pwm_enable(18,false); // 禁用 PWM`

`assert(!rc);`

`sleep(3);`

`rc = gpio.pwm_enable(18,true); // 重新启用 PWM`

`assert(!rc);`

### GPIO::pwm_clear_status

此方法允许调用者清除某些 PWM 外设状态标志。PWM 状态标志定义如下：

`struct s_PWM_status {`

    `uint32_t    fifo_full : 1;      // FIFO 满标志`

    `uint32_t    fifo_empty : 1;     // FIFO 空标志`

    `uint32_t    fifo_werr : 1;      // FIFO 错误标志`

    `uint32_t    fifo_rerr : 1;      // FIFO 读取错误标志`

    `uint32_t    gap_occurred : 1;   // 间隙发生标志`

    `uint32_t    bus_error : 1;      // 总线错误标志`

    `uint32_t    chan_state : 1;     // 通道状态`

`};`

方法调用原型为：

`int pwm_clear_status(int gpio,const s_PWM_status& status);`

方法调用成功时返回零，失败时返回系统错误码。

当对应的参数 `status` 中出现 1 位时，将清除以下状态标志：

*   `status.fifo_full`
*   `status.fifo_rerr`
*   `status.fifo_wrerr`
*   `status.bus_error`
*   `status.gap_occurred`

其余状态位保持不变。有关外设操作和标志的详细信息，请参阅 Broadcom 外设文档。

`GPIO gpio;`

`int rc;`

`GPIO::s_PWM_status status;`

`status.fifo_full = 0;    // 不清除这些标志`

`status.fifo_rerr = 0;`

`status.fifo_wrerr = 0;`

`status.bus_error = 1;    // 清除 bus_error`

`status.gap_occurred = 1; // 清除 gap_occurred`

`rc = gpio.pwm_clear_status(18,status);`

`assert(!rc);`

### GPIO::pwm_write_fifo

使用此方法将数据写入 PWM 外设的 FIFO。PWM 外设根据提供的 gpio 选择（请注意，PWM0 和 PWM1 之间只有一个 FIFO）：

`int pwm_write_fifo(int gpio,uint32_t *data,size_t& n_words);`

方法调用成功时返回零，失败时返回系统错误码。与其他方法一样，参数 gpio 选择要写入的 PWM 外设。指针参数指向要写入的第一个数据字，参数 `n_words` 指示要写入的字数：

`GPIO gpio;`

`int rc;`

`rc = gpio.` `pwm_write_fifo` `(18,mydata,mydata_count);`

`assert(!rc);`

### GPIO::pwm_fifo_full

`pwm_fifo_full()` 方法返回 FIFO 是否已满的指示。调用参数仅需要输入 gpio 来选择 PWM 外设：

`bool pwm_fifo_full(int gpio);`

这可以在循环或 if 语句中使用：

`GPIO gpio;`

`...`

`if ( gpio.pwm_fifo_full(18) )`

    `// 延迟，因为 FIFO 已满`

### GPIO::pwm_fifo_empty

`pwm_fifo_empty()` 方法返回 FIFO 是否为空的指示。输入参数 gpio 选择要查询的 PWM 外设：

`bool pwm_fifo_empty(int gpio);`

下面是一个示例代码片段：

`GPIO gpio;`

`...`

`if ( gpio.pwm_fifo_empty() )`

    `// FIFO 为空 – 填充它`

### GPIO::get_pwm_ratio

使用 `get_pwm_ratio()` 查询指定 PWM 外设当前配置的标记和间隔整数值：

`int get_pwm_ratio(int gpio,uint32_t& m,uint32_t& s);`

成功时返回值为零，失败时返回系统错误码。输入参数 gpio 选择 PWM 外设。参数 `m` 和 `s` 通过引用传递，因此用于返回这两个值：

`GPIO gpio;`

`int rc;`

`uint32_t m, s;`

`rc = gpio.get_pwm_ratio(18,m,s);`

`assert(!rc);`

`printf("PWM0 M=%u S=%u\n",`

    `unsigned(m),`

    `unsigned(s)`

`);`

### GPIO::pwm_control

使用此方法调用获取控制寄存器的内容：

`int pwm_control(int gpio,s_PWM_control& control);`

调用成功时返回零，否则返回系统错误码。控制状态结构定义如下：

`struct s_PWM_control {`

    `uint32_v    PWENx : 1;  // 通道使能`

    `uint32_v    MODEx : 1;  // 0=串行化/1=PWM 模式`

    `uint32_v    RPTLx : 1;  // 1 表示 FIFO 中的最后数据重复`

    `uint32_v    SBITx : 1;  // 无传输时的状态`

    `uint32_v    POLAx : 1;  // 1=输出反转`

    `uint32_v    USEFx : 1;  // 1=FIFO / 0=PWM_DATx`

    `uint32_v    MSENx : 1;  // 0=PWM 算法/ 1=M/S 传输`

`};`

以下是查询 PWM0 控制设置的示例：

`GPIO gpio;`

`GPIO::s_PWM_control ctl;`

`int rc;`

`rc = gpio.pwm_control(18,ctl);`

`assert(!rc);`

`printf("PWM0 的 FIFO %s\n",ctl.USEFx ? "已使用" : "未使用");`

### GPIO::pwm_status

方法 `pwm_status()` 返回由输入参数 gpio 指定的 PWM 外设的状态结构：

`int pwm_status(int gpio,s_PWM_status& status);`

GPIO::s_PWM_status 的定义如下：

`struct s_PWM_status {`

    `uint32_t    fifo_full : 1;      // FIFO 满标志`

    `uint32_t    fifo_empty : 1;     // FIFO 空标志`

    `uint32_t    fifo_werr : 1;      // FIFO 错误标志`

    `uint32_t    fifo_rerr : 1;      // FIFO 读取错误标志`

    `uint32_t    gap_occurred : 1;   // 间隙发生标志`

    `uint32_t    bus_error : 1;      // 总线错误标志`

    `uint32_t    chan_state : 1;     // 通道状态`

`};`

下面是一个测试 PWM0 是否发生总线错误的代码示例：

`GPIO gpio;`

`GPIO::s_PWM_status sts;`

`int rc;`

`rc = gpio.pwm_status(18,sts);`

`assert(!rc);`

`if ( sts.bus_error != 0 )`

    `puts("PWM0 发生 '总线错误'");`

