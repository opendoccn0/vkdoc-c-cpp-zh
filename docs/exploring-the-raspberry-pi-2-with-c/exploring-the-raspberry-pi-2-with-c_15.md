# A. GPIO 类 1

库类 GPIO 提供了一个非常简单的 API，用于在 C++ 程序中操作树莓派 GPIO 硬件。使用这个库类，你可以立即着手定义你的应用程序，而无需重写或改编代码。

本附录适用于那些希望：

*   了解使用 librpi2 所需的包含文件和链接选项
*   使用和理解 `GPIO::GPIO` 类构造函数。
*   将 GPIO 配置为输入/输出或备用功能
*   配置 GPIO 上拉或下拉电阻
*   配置 GPIO 驱动强度、迟滞或压摆率
*   查询 GPIO 引脚的配置
*   读取或写入 GPIO 引脚
*   配置和读取引脚（或所有引脚）上的 GPIO “事件”

## 断言宏说明

在各种程序片段中，你经常会看到 C 语言断言宏的使用。它的支持由 `include` 文件提供：

`#include <assert.h>`

当意外情况发生时，此工具用于在输出一条信息性消息后强制中止程序。例如，如果期望返回码 `rc` 成功，那么以下断言宏是一种安全措施：

`int rc;`

`...`

`assert(!rc);   // 如果 rc != 0 则中止`

宏的参数表达式必须求值为真。否则，它被设计为在终端上打印源模块名称和行号，然后中止。这在那些你预计不会失败，但仍希望进行检查以防万一的地方非常有用。这种安全机制可以节省大量的调试时间！

如果你担心增加的 CPU 开销，可以通过定义宏来禁用宏的效果：

`#define` `NDEBUG`

你可以在代码中或通过编译器命令行选项 (`-DNDEBUG`) 来执行此操作。定义了 `NDEBUG` 宏后，重新编译的生产代码将不再产生额外的开销。通常这种开销非常小，你可以保留它以增加保护。

## 包含文件

使用 GPIO 类所需的 `include` 文件由以下提供：

`#include <librpi2/gpio.hpp>`

除非你在构建和安装时更改了 `PREFIX`，否则它会被安装在 `/usr/local/include`（默认安装 `PREFIX=/usr/local`）。在你自己的 makefile 中，请确保将编译器选项 `-I /usr/local/include` 添加到你的 g++ 编译命令行中。如有必要，添加编译器选项 `-I/usr/local/include`。



## 链接 GPIO 库

使用默认构建并安装 `PREFIX=/usr/local` 时，你安装的 librpi2 库应位于以下路径：

`/usr/local/lib/librpi2.a`

链接你的程序时，请在 make 文件的链接步骤中添加选项 `-L/usr/local/lib -lrpi2`。

## 类定义（第一部分）

在我们研究 GPIO 类的第一部分中，我将只直接关注构造函数和相关的 GPIO 方法。这将使文档不那么杂乱。其他附录将记录通过此类提供的其他函数。

`Class GPIO {`

    `bool    errcode;    // 如果 GPIO 打开失败，则为 errno`

`public:`

    `GPIO();`

    `∼GPIO();`

    `inline int get_error();             // 测试错误`

    `int configure(int gpio,IO io);      // 输入/输出`

    `int configure(int gpio,Pull pull);  // 无/上拉/下拉`

    `int configure(int gpio,Event event,bool enable);`

    `int events_off(int gpio);           // 禁用所有输入事件`

    `int read_event(int gpio);           // 读取事件数据`

    `int clear_event(int gpio);          // 重置 gpio 的事件`

    `int read(int gpio);                 // 将 GPIO 读入数据`

    `int write(int gpio,int bit);        // 写入 GPIO`

    `uint32_t read_events();             // 读取所有 32 个 GPIO 事件`

    `uint32_t read();                    // 读取所有 32 个 GPIO 位`

    `int alt_function(int gpio,IO& io);`

    `int get_drive_strength(`

        `int gpio,`

        `bool& slew_limited,`

        `bool& hysteresis,`

        `int &drive);`

    `int set_drive_strength(`

        `int gpio,`

        `bool slew_limited,`

        `bool hysteresis,`

        `int drive);`

`};`

### GPIO::GPIO 构造函数

GPIO 类只需在需要的地方不带参数地实例化。例如：

`#include <librpi2/gpio.hpp>`

`int`

`main(int argc,char **argv) {`

    `GPIO gpio;`

但你应该仔细规划它的放置位置，因为在构造时，GPIO 类会在后台执行以下操作：

锁定一个内部互斥锁（为了线程安全）  
确定物理博通外设基地址  
将 GPIO 外设寄存器映射到系统分配的地址的内存中  
保存一些内存地址以便后续访问寄存器  
解锁互斥锁  

本质上，在执行互斥锁锁定后，代码会检查是否已有另一个 GPIO 类实例（可能在其他线程中）完成了此过程。如果已完成，当前类构造函数只需使用已收集的信息。因此，构造函数是线程安全的，允许你从应用程序的多个点实例化 GPIO 类。

然而，有一点需要特别注意：如果启动过程因任何原因失败，系统错误码（errno）会保存在类成员 `errcode` 中。构造函数不返回任何状态信息，因此你需要自行检查错误。下面显示了一个示例代码片段：

`#include <librpi2/gpio.hpp>`

`int`

`main(int argc,char **argv) {`

    `GPIO gpio;  // 将类 GPIO 实例化为 gpio`

    `if ( gpio.get_error() != 0 ) {`

        `fprintf(stderr,"%s: GPIO\n",strerror(errno));`

        `exit(1);`

    `}`

一个常见的失败原因是权限不足。要直接访问 GPIO 寄存器，需要将物理寄存器内存映射到你的进程地址空间。这是一个特权操作，需要 root 权限。你可以通过执行以下命令为程序授予 root 访问权限：

`$ sudo chown root` `program`

`$ sudo chmod u+s program`

如果你打算在代码的多个位置使用 GPIO，你可能更倾向于将 GPIO 实例设为全局而非函数局部，如前面的示例所示。只需将实例声明为全局，如下面的代码片段所示：

`#include <librpi2/gpio.hpp>`

`GPIO gpio; // 全局声明`

`int`

`main(int argc,char **argv) {`

    `int rc;`

    `if ( (rc = gpio.get_error()) != 0 ) {`

        `fprintf(stderr,"%s: GPIO\n",strerror(rc));`

        `exit(1);`

    `}`

在此示例中，请记住全局 `gpio` 实例是在主程序本身启动之前构造（并因此执行）的。因此，如果出现问题，对象 `gpio` 将简单地设置其内部 `errcode`。一旦你计划首次使用实例化的对象 `gpio`，只需检查构造函数是否成功。测试过一次后，就无需再次测试。

### GPIO::get_error

正如你已经看到的，这个内联方法简单地返回内部 `int gpio.errcode` 的值。此测试仅在首次使用对象（实例化为 gpio）之前需要执行一次：

`int rc;`

`if ( (rc = gpio.get_error()) != 0 ) {`

    `fprintf(stderr,"%s: GPIO\n",strerror(rc));`

    `exit(1);`

`}`

### GPIO::configure

GPIO 类中有三个（重载的）configure 方法：

`int configure(int gpio,GPIO::IO io)`  
`int configure(int gpio,GPIO::Pull pull)`  
`int configure(int gpio,GPIO::Event event,bool enable)`  

以下小节将分别描述这些方法。

#### GPIO::IO

配置方法定义为：

`int configure(int gpio,GPIO::IO io)`

它提供了配置 gpio 引脚使用方式的手段。IO 参数中使用的常量定义为 GPIO 公共枚举值：

`enum IO {       // GPIO 输入或输出：`

    `Input,      // GPIO 将成为输入引脚`

    `Output,     // GPIO 将成为输出引脚`

    `Alt0,`

    `Alt1,`

    `Alt2,`

    `Alt3,`

    `Alt4,`

    `Alt5`

`};`

例如，要将 gpio 引脚 19 配置为输出，引脚 23 配置为输入，你可以编写：

`GPIO gpio;`

`...`

`gpio.configure(19,GPIO::Output);`

`gpio.configure(23,GPIO::Input);`

如果操作失败，configure 方法返回一个整数系统错误码（errno），成功则返回零。要测试并报告错误，你可以编写：

`int rc;`

`rc = gpio.configure(19,GPIO::Output);`

`if ( rc != 0 ) {`

    `fprintf(stderr,"%s: GPIO::configure\n",strerror(rc));`

    `exit(1);`

`}`

#### GPIO::Pull

第二种形式的 configure 方法允许程序员控制 gpio 输入的上拉或下拉电阻。在 GPIO 类中，声明了一组公共枚举常量供你使用：

`enum Pull {`

    `None,       // 无上拉或下拉电阻`

    `Up,         // 激活上拉电阻`

    `Down        // 激活下拉电阻`

`};`

要将 gpio 输入 23 配置为使用上拉电阻，你可以编写：

`int rc;`

`rc = gpio.configure(23,GPIO::Up);`

`if ( rc != 0 ) {`

    `fprintf(stderr,"%s: GPIO::configure\n",strerror(rc));`

    `exit(1);`

`}`

#### GPIO::Event

第三种变体的 configure 方法允许你配置 gpio 事件。GPIO 类为此声明了一组公共枚举值：

`enum Event {        // GPIO 输入检测：`

    `Rising,         // 上升沿检测`

    `Falling,        // 下降沿检测`

    `High,           // 高电平检测`

    `Low,            // 低电平检测`

    `Async_Rising,   // 异步上升沿`

    `Async_Falling,  // 异步下降沿`

`};`

要启用 gpio 23 上上升沿 gpio 输入事件的接收，你可以编写：

`int rc;`

`rc = gpio.configure(23,GPIO::Rising,true);`

`if ( rc != 0 ) {`

    `fprintf(stderr,"%s: GPIO::configure\n",strerror(rc));`

    `exit(1);`

`}`

我将在本附录中记录 `GPIO::read_event` 方法时讨论事件处理。

### GPIO::events_off

这是一个便捷方法，用于禁用特定 gpio 引脚的所有读取事件：

`int events_off(int gpio)`

此方法将执行等效于以下的操作：

`gpio.configure(23,GPIO::Rising,false);`

`...`

`gpio.configure(23,GPIO::Async_Falling,false);`

方法 `events_off` 成功时返回零，如果出现问题则返回系统错误码。



### GPIO::read

GPIO 类提供了两种读取方法调用：

`int GPIO::read(int gpio)`   `uint32_t GPIO::read()`  

第一种读取方法根据指定 gpio 引脚读取的状态返回 1 或 0（该引脚必须配置为输入才有效）。第二种方法返回 0 到 31 号所有 GPIO 引脚的位设置。

这些函数不返回错误信息。要读取 gpio 引脚 23，你可以编写如下代码：

`if ( gpio.read(23) != 0 )`

    `puts("gpio23 引脚为高电平");`

`else`

    `puts("gpio23 引脚为低电平");`

### GPIO::write

写入方法使用以下调用原型：

`int GPIO::write(int gpio,int bit);`

第一个参数指定 gpio 引脚，第二个参数指定输出的位值（低位）。要向 gpio 引脚 19 写入 1 位，你可以编写如下代码：

`int rc;`

`rc = gpio.write(19,1);`

`if ( rc != 0 ) {`

    `fprintf(stderr,"%s: GPIO::write(19)\n",`

        `strerror(rc));`

    `exit(1);`

`}`

虽然此方法目前不返回错误，但将来可能会返回。错误的一个例子可能是 `EINVAL`，如果 gpio 引脚超出范围。目前，这并未被检查。

### GPIO::read_event

`read_event` 的调用签名如下：

`int GPIO::read_event(int gpio)`

gpio 引脚必须配置为 `GPIO::Input`，并且配置好你感兴趣的事件（例如，`GPIO::Rising`）。以下代码测试是否发生了信号上升事件：

`int rc;`

`gpio.configure(23,GPIO::Input);`

`gpio.configure(23,GPIO::Rising);`

`rc = gpio.read_event(23);`

`if ( rc != 0 ) { // 是否发生了配置的事件？`

    `// 配置的事件已发生...`

需要注意的是，可以为给定的 gpio 引脚配置多个事件。例如，你可以配置同时接收 `GPIO::Rising` 和 `GPIO::Falling` 事件（通过单独的调用——不要将它们“或”在一起）。以这种方式配置时，`read_event` 方法将指示是否发生了任一事件（即，信号改变了状态）。

gpio 事件标志在从 `read_event` 方法返回时被清除。请注意，此方法不返回错误状态。

### GPIO::clear_event

`clear_event` 方法定义如下：

`int GPIO::clear_event(int gpio)`

这将清除指示刚刚发生的事件（或多个事件）的标志。返回值为 0 表示成功，如果出现问题则返回系统错误代码。

### GPIO::read_events

`read_events` 方法声明如下：

`uint32_t GPIO::read_events()`

它返回 0 到 31 号所有 32 个 GPIO 引脚的事件标志。此调用不会重置任何事件标志。如果你需要重置一个或多个事件标志，请使用 `GPIO::clear_event` 方法。

### GPIO::alt_function

`alt_function` 方法返回指定 gpio 引脚的配置状态：

`int GPIO::alt_function(int gpio,GPIO::IO& io)`

成功时返回值为零，失败时返回系统错误代码。gpio 引脚的配置状态通过引用参数 `IO` 返回。要测试 gpio 引脚 19 是否配置为输入，你可以编写如下代码：

`int rc;`

`GPIO::IO altfun;`

`rc = gpio.alt_function(19,altfun);`

`assert(!rc);  // 检查是否成功`

`if ( altfun == GPIO::Input ) {`

    `// 引脚配置为输入`

### GPIO::get_drive_strength

此方法允许程序员获取三个感兴趣的 GPIO 值：

指示压摆率限制是否启用的布尔值   指示迟滞是否启用的布尔值   指定引脚所属的 gpio 引脚组的驱动强度（范围 0 到 7）。  

该方法调用返回一个错误指示符，同时通过引用参数传回感兴趣的值：

`int GPIO::get_drive_strength(`

    `int gpio,`

    `bool& slew_limited,`

    `bool& hysteresis,`

    `int &drive);`

请注意，这些参数是按组应用于 GPIO 引脚的。要选择组，请指定该组中的任意 gpio 编号。例如，要获取 gpio 19（及其组）的值，你可以编写如下代码：

`int rc;`

`bool slew_limited, hysteresis;`

`int drive;`

`rc = gpio.get_drive_strength(19,slew_limite,hysteresis,drive);`

`assert(!rc);`

`if ( slew_limited )`

    `...`

`if ( hysteresis )`

   `...`

`printf("驱动强度为 %d mA\n",2+drive*2);`

驱动值是一个整数，范围从 0（2 mA）到 7（16 mA）。该方法的返回值为 0 表示成功，如果出现问题则返回系统错误编号。

### GPIO::set_drive_strength

你可以通过此方法设置驱动强度、压摆率限制和迟滞：

`int set_drive_strength(int gpio,bool slew_limited,bool hysteresis,int drive);`

此函数成功时返回零，否则返回系统错误代码（来自 errno）。如果你想禁用迟滞，但保留 gpio 19（及其组）的其他配置值不变，你可以编写如下代码：

`int rc;`

`bool slew_limited, hysteresis;`

`int drive;`

`rc = gpio.get_drive_strength(19,slew_limited,hysteresis,drive);`

`assert(!rc); // 确保此操作成功`

`// 禁用迟滞`

`rc = gpio.set_drive_strength(19,slew_limited,false,drive);`

`assert(!rc);`

