# C. GPIO 类 3

本附录记录了 GPIO 类的静态类方法调用，适用于希望实现以下目的的用户：

*   根据 gpio 编号确定 PWM 编号和复用功能
*   因配置原因延迟一小段时间
*   获取“外设基地址”值
*   获取 `GPIO::Source` 值的文本字符串
*   返回 `GPIO::IO` 值的文本字符串
*   返回 gpio 编号和 `GPIO::IO` 值组合的描述性字符串

有关 `include` 文件和链接说明，请参阅附录 A。

## 类定义（第 3 部分）

在我们对 GPIO 类进行探讨的第三部分中，我将描述仅适用于静态方法的方法：

```cpp
class GPIO {
    bool errcode; // 如果 GPIO 打开失败，则为 errno
public:
    GPIO();
    ~GPIO();
    inline int get_error(); // 测试错误

    // 静态方法
    static int pwm(int gpio, int& pwm, IO& altf);
    static void delay();
    static uint32_t peripheral_base();
    static const char *source_name(Source src);
    static const char *alt_name(IO io);
    static const char *gpio_alt_func(int gpio, IO io);
};
```

### `GPIO::pwm`

此静态类方法根据输入的 GPIO 编号，返回所选 PWM 外设及其复用功能号的信息：

```cpp
static int pwm(int gpio, int& pwm, IO& altf);
```

示例代码比文字更能说明问题：

```cpp
int rc, pwm;
GPIO::IO altf;
rc = GPIO::pwm(13, pwm, altf);
assert(!rc);
// pwm == 1 (PWM1)
// altf == GPIO::Alt0
```

成功返回时，`rc` 将包含零（否则返回系统错误码）。成功时，`pwm` 将被填入该 GPIO 所访问的 PWM 编号。参数 `altf` 返回该 GPIO 的 PWM 所使用的复用功能。在示例中（gpio=13），返回的复用功能为 `GPIO::Alt0`。

### `GPIO::delay`

`GPIO::delay` 静态方法调用无需参数。该调用在经历短暂延迟后才会返回。`GPIO` 类的某些内部实现会用到此方法，因为 CPU 的运行速度可能快于某些外设的响应速度：

```cpp
static void delay();
```

当前实现如下，但如果未来 CPU 速度显著提升，可能会进行修改：

```cpp
void GPIO::delay() {
    for ( int i=0; i<150; i++ ) {
        asm volatile("nop");
    }
}
```

由此可见，延迟是通过在循环中执行 150 条 `nop` 指令实现的。使用示例如下：

```cpp
GPIO::delay();
```

### `GPIO::peripheral_base`

这是另一个内部使用的静态方法。该函数会打开并读取 Linux 伪文件：

```
/proc/device-tree/soc/ranges
```

此方法用于确定以下设备的外设基地址：

*   树莓派 (`0x20000000`)
*   或树莓派 2 (`0x3F000000`)

该方法调用无需参数，并返回外设基地址：

```cpp
static uint32_t peripheral_base();
```

在此特定情况下，返回的值应为上述值之一。当返回零时，表示过程失败。

### `GPIO::source_name`

此静态方法将 `GPIO::Source` 常量转换为字符串，以便打印输出：

```cpp
static const char *source_name(Source src);
```

例如：

```cpp
GPIO::Source src = GPIO::Oscillator;
const char *description = GPIO::source_name(src);
printf("Source is ’%s’\n",description); // ""Oscillator""
```

### `GPIO::alt_name`

这是另一个用于返回可打印描述性字符串的静态方法。该方法接收一个 `GPIO::IO` 常量作为输入，并返回其描述文本：

```cpp
static const char *alt_name(IO io);
```

以下示例说明了调用方式：

```cpp
GPIO::IO io = GPIO::Output;
const char *description = GPIO::alt_name(io);
printf("io = ’%s’\n",description); // "Output"
```

### `GPIO::gpio_alt_func`

此静态方法调用返回指定 GPIO 引脚和 `GPIO::IO` 设置的描述文本：

```cpp
static const char *gpio_alt_func(int gpio, IO io);
```

示例如下：

```cpp
int gpio_no = 20;
GPIO::IO io = GPIO::Alt4;
const char *desc = GPIO::gpio_alt_func(gpio_no, io);
// Returns desc = "SPI1_MOSI"
```