# E. Matrix 类

本附录记录了项目中使用的 `Matrix` 类，如第 3 章所示。此类可用于驱动 LED 矩阵，如第 3 章所示，例如：

*   使用 MAX7219 在 LED 矩阵中显示条形图时
*   使用 PWM 控制 CPU 仪表
*   在矩阵上显示 Pi 符号

与 GPIO 和 MAX7219 的类相比，此类非常简单。在接下来的章节中，你会立即注意到 `Matrix` 类继承自 MAX7219 类。通过这样做，它支持 MAX7219 提供的所有方法，但增加了一些与矩阵操作相关的方法。

## 包含文件

使用默认构建和安装 `PREFIX=/usr/local`，你安装的 librpi2 头文件应位于 `/usr/local/include`。在你的程序中，使用：

```c++
#include <librpi2/matrix.hpp>
```

如有必要，添加编译器选项 `-I/usr/local/include`。

## 链接

使用默认构建和默认安装 `PREFIX=/usr/local`，你安装的 librpi2 库应位于此处：

`/usr/local/lib/librpi2.a`

链接你的程序时，在 make 文件的链接步骤中添加选项 `-L/usr/local/lib -lrpi2`。

## 类定义

`Matrix` 类的公共部分如下所示（注意此类继承自 MAX7219，后者在附录 D 中有文档记录）：

```c++
class Matrix : public MAX7219 {
    // ...为清晰起见已省略...
public:
    Matrix(int clk, int din, int load);
    ~Matrix();
    void set_meter(int gpio_pin);   // 配置 1 mA 仪表
    void set_deflection(double pct);// 设置仪表偏转
    int display(int row, int v07);   // 显示一个条形
    int Pi();                       // 绘制 Pi
};
```

### Matrix::Matrix

与 MAX7219 构造函数类似，此构造函数也需要参数：

```c++
Matrix(int clk, int din, int load);
```

三个参数决定了 `Matrix` 与树莓派 GPIO 引脚的连接方式：

*   `clk`：此 GPIO 输出连接到 MAX7219 的 CLK 输入（时钟）
*   `din`：此 GPIO 输出连接到 MAX7219 的 DIN 输入（数据输入）
*   `load`：此 GPIO 输出连接到 MAX7219 的 LOAD 输入（加载选通）

`Matrix` 构造函数会调用 MAX7219 构造函数来初始化设备（设备初始化步骤请参见附录 D）。

与 MAX7219 类类似，`Matrix` 构造函数初始化过程的一部分也包含了 `GPIO` 类。然而，如果 GPIO 访问失败（GPIO 访问需要 root 权限，这是常见的失败原因），构造函数不会返回任何错误指示。因此，你应该在 `Matrix` 之前实例化 `GPIO` 类并测试其是否成功（请参见附录 A）。一旦一个 GPIO 实例成功，其他实例也保证会成功，因为它们共享公共资源。

下面给出了 GPIO 实例化和测试的示例：

```c++
GPIO gpio;
if ( gpio.get_error() != 0 ) {  // 测试 GPIO 是否成功打开
    fprintf(stderr, "%s: GPIO\n", strerror(errno));
    exit(1);
}
Matrix matrix(16, 26, 21);      // 实例化 matrix 类
```

### Matrix::display

要在 Matrix 显示屏上显示条形图行，请使用 `display()` 方法：

```c++
int display(int row, int v07);
```

该函数成功时返回零，失败时返回系统错误代码。

`row` 参数选择矩阵行（0 到 7），而 `v07` 参数选择条形图高度（0 到 8）。值为零时显示空白行，值为 1 到 8 时显示相应数量的 LED 像素点组成的条形图。以下示例说明了如何在第 3 行显示高度为 4 个 LED 像素点的条形图：

```c++
Matrix matrix(16, 26, 21);
int rc;
rc = matrix.display(3, 4);  // 第 3 行条形图高度为 4 个像素点
assert(!rc);
```

### Matrix::Pi

当 `mtop` 命令退出时，它会在 Matrix 显示屏上留下一个 π（Pi）符号。这是通过调用 `Pi()` 方法实现的：

```c++
int Pi();
```

该方法成功时返回零，失败时返回系统错误代码。示例如下：

```c++
Matrix matrix(16, 26, 21);
int rc;
rc = matrix.Pi();
assert(!rc);
```

图 E-1 显示了 Pi 符号在显示屏上的形成方式：

![A978-1-4842-1739-9_17_Fig1_HTML.jpg](img/A978-1-4842-1739-9_17_Fig1_HTML.jpg)

图 E-1. LED 矩阵上显示的 Pi 符号

### Matrix::set_meter

如果你希望仪表与总使用量同步移动，可以使用 `set_meter()` 方法为其配置 GPIO 引脚：

```c++
void set_meter(int gpio_pin);
```

使用此方法，你可以配置哪个 GPIO 引脚用于 PWM 调制输出。但它必须是 PWM 引脚之一：

*   GPIO 12 或 18 用于 PWM0
*   GPIO 13 或 19 用于 PWM1

不返回错误代码。

### Matrix::set_deflection

`set_deflection()` 方法接受一个百分比形式的浮点数值（0 到 100.0），并调整 PWMx 外设以提供仪表偏转。更多信息请参见第 3 章。

```c++
void set_deflection(double pct);
```

以下方法调用将仪表偏转设置为 75%：

```c++
Matrix matrix(16, 26, 21);
int rc;
matrix.set_deflection(75.0);
```