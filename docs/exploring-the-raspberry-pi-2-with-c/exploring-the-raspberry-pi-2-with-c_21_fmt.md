# G. 其他 librpi2 类

还有其他一些 librpi2 类可能对高级用户有用。PiSpy 应用程序直接或间接地使用了这些类：

*   `librpi2/mailbox.hpp`：内核邮箱工具
*   `librpi2/dmamem.hpp`：DMA 内存分配
*   `librpi2/dma.hpp`：DMA 寄存器定义
*   `librpi2/rpidma.hpp`：DMA 分配定义
*   `librpi2/logana.hpp`：逻辑分析仪类
*   `librpi2/vcdout.hpp`：VCD 信号输出类 (`VCD_Out`)

这些类对于日常使用来说相当高级。然而，它们正是构建 PiSpy 实用程序所依赖的工具。

## DMA 分配

在 Linux 下，从用户模式应用程序进行 DMA 分配是不可能的（至少对于树莓派而言）。PiSpy 借助一个 Linux 内核模块（随本书提供）成功分配了 DMA。该驱动程序的源代码位于：

*   `kmodules/rpidma/rpidma.c`
*   `include/rpidma.h`

一旦加载了 `rpidma` 内核模块，PiSpy 就能以 `/dev/rpidma` 的形式打开该模块。打开驱动程序后，使用 `ioctl(2)` 调用来执行以下操作：

1.  请求（分配）一个 DMA 通道
2.  释放先前分配的 DMA 通道
3.  查询已服务的 DMA 中断计数

`rpidma` 内核模块能够进行函数调用来执行 DMA 分配和释放，因此您可以将该模块用作用户空间目的的代理。第三个用于查询 DMA 中断计数的功能使 PiSpy 能够衡量采样进度。

DMA 资源在 Linux 内核中非常宝贵。如果所有 DMA 通道都被用尽，内核最终会锁死。因此，在不再需要时释放任何已分配的 DMA 至关重要。

作为打开 `/dev/rpidma` 的一个附带好处，应用程序（PiSpy）即使崩溃，也能可靠地释放所有持有的 DMA 设施。这是因为内核会自动关闭正在执行程序的所有打开的文件描述符。当 `/dev/rpidma` 驱动程序关闭时，驱动程序能够释放其持有的所有资源，包括已分配的 DMA 通道和已注册的中断。这提供了内核安全性，即使您从用户空间使用 DMA 也是如此。

一旦使用了 DMA 通道，PiSpy 实用程序就会通过 `librpi2/dma.hpp` 中的定义来操作 DMA 控制块和外围设备。

## 警告

在进行内核模块开发和使用 DMA 外围设备时，请做好遇到意外内核崩溃和锁死的准备。崩溃的影响通常是您的文件更改尚未刷新到 SD 卡！！！问我怎么知道的。

因此，在执行危险测试之前，您应该始终先执行 `sync` 命令：

```
# sync
```

这会使您的系统写出所有未保存的更改。如果您正在运行 `MTop`，您会看到在执行此操作时 I/O 会飙升。有时我会执行两次以确保万无一失。

## 索引

### A, B
拍频振荡器 (`BFO`)

### C
- `C++` `at()` 方法
- C 语言
- 类与结构体
- 编译器宏
- 容器
- 初始化列表
- 迭代映射
- `Map` 与 `Set`
- `operator[]`
- 有序与无序映射
- 安全迭代器
- 标准
- 标准模板库 (`STL`)
- `std::vector` 容器
- `deque`
- `STL` 迭代器
- 字符串
- 字符串流
- 互补金属氧化物半导体 (`CMOS`)
- 配置
- 输入
- 保护
- `MOSFET`
- 输出
- 开关
- 类型
- 使用规则
- `CPU` 仪表

### D, E, F
- 去抖动
- `MC14490`
- 瞬时去抖动
- 切换去抖动
- `Diskstat` 类
- 构造函数
- `pct_io`
- `dispatch()` 方法
- DMA 分配

### G
- 通用时钟 (`GP0CLK`)
- 音频覆盖
- `BFO`
- `config_clock`
- 显示
- `DIVI`
- `DIVI` 与 `DIVF`
- `MASH` 与 `DIVF`
- 最大 `GPIO` 输出频率
- 振荡源
- `piclk` 命令
- 射频生成
- `gp` 命令
- `GPIO` 断言
- 宏类定义
- `alt_function`
- `clear_event` 方法
- `config_clock`
- `configure` 方法
- 构造
- 事件
- `events_off`
- `get_drive_strength` 方法
- `get_error`
- `get_pwm_ratio`
- `IO` 参数
- 上拉/下拉电阻
- `pwm_clear_status`
- `pwm_configure`
- `pwm_control`
- `pwm_enable`
- `pwm_fifo_empty`
- `pwm_fifo_full`
- `pwm_ratio`
- `pwm_status`
- `pwm_write_fifo`
- `read_events`
- `read` 方法
- `set_drive_strength`
- `start_clock`
- `stop_clock`
- `write` 方法
- 常量与时钟源
- 显示
- 闪烁
- 输出
- 复用功能图表
- 配置为复用功能
- 配置为输入
- 配置为输出
- 配置驱动电平
- 配置迟滞
- 配置上拉/下拉
- 配置压摆率
- `D` 选项
- 监控输入
- 读取复用功能
- 读取 32 个 `GPIO` 引脚
- 读取输入
- 将值返回给 `Shell`
- 设置输出
- `gp` 命令
- 包含文件
- 输入参数
- 算法
- 与库链接
- 外设
- 引脚与外设
- `PwmMode` 与值
- 静态类方法
- `alt_name`
- `delay`
- `gpio_alt_func`
- `peripheral_base`
- `pwm`
- `source_name`
- `Unix` 命令行约定
- `GPIO` 接口
- `CMOS` 配置
- `GPIO` 安全输入
- `MOSFET` 输出冲突
- 开关逻辑电平
- `CMOS` 输入与 `LED` 信号电平的组合驱动
- 3.3V 系统
- 输出驱动
- 配置驱动强度
- 使用规则
- 防静电腕带
- 静电预防措施

### H, I, J
- `HTTP` 处理

### K
- 内核可加载模块
- 自动加载
- `rpidma`
- 构建
- 配置
- 构建内核模块
- 编译内核
- 磁盘空间
- 下载源码
- 安装内核
- 安装 `rpidma` 模块
- 准备配置
- `Raspberry` 工具
- 恢复
- 从启动失败中恢复
- 特定版本

### L
- `LED` 矩阵
- 电平转换器
- `libevent` 库
- `librpi2` 库
- 类

### M
- `Matrix` 类
- 类定义
- 构造函数
- `display` 方法
- `Pi()` 方法
- `set_deflection()` 方法
- `set_meter()` 方法
- 包含文件
- 与库链接
- `Matrix` (`CPU` 利用率)
- 绝对最大额定值
- `CPU` 仪表
- 强度命令
- `MAX7219` 显示
- 无操作 (`NOP`)
- 扫描限制
- 关断/使能模式
- 测试模式
- `GPIO` 与 `MAX7219` 接口
- `LED` 矩阵
- 电平转换器
- 矩阵信号
- `MAX7219` 命令
- 译码模式
- 显示数据
- 字格式
- `mtop` 命令
- `MAX7219` 类定义
- `config_decode`
- `config_digits`
- `config_intensity`
- 构造函数
- 初始化
- `data()` 方法
- `enable`
- `nop` 命令
- `shutdown` 模式
- `test` 模式
- 包含文件
- 初始化过程
- 与库链接
- `MAX7219` 命令
- 译码模式
- 显示数据
- 强度命令
- 与 `GPIO` 接口
- 无操作 (`NOP`)
- 信号要求
- 测试模式
- 字格式
- 瞬时去抖动
- `MTop` 类
- 类定义
- 构造函数
- `memory_pct()` 方法
- `memory_pct()` 方法
- `sample()` 方法
- 采样循环
- 时序
- `swap_pct`
- `total_cpu_pct`
- `mtop` 命令
- 多核 `Web` 服务器
- `HTTP` 处理
- `libevent` 库
- 权限
- 服务器关闭
- 线程
- `WebMain` 类
- 数据成员
- 定义
- `public` 方法
- `start()` 方法
- `Worker` 类

### N
- `NMOS` 晶体管

### O
- 开源软件

### P, Q, R
- `piclk` 命令
- `piclk` 工具
- `pipwm` 命令
- `pipwm` 工具
- `PiSpy`
- 捕获长度
- 捕获分辨率
- 命令选项
- `gtkwave` 命令
- 简述
- `Option -x`
- 触发器
- `Verbose` 选项
- `PiSpy` 逻辑分析仪工具。参见内核可加载模块
- `PiSpy` 工具
- 安装过程
- `PMOS` 晶体管
- 脉冲宽度调制 (`PWM`)
- 附加选项
- `CLOCK` 列
- `C` 列
- 输出配置参数
- `D` 选项
- `F` 值
- 反相 80% `PWM` 信号
- `M/P` 模式
- `M/P` 值
- `M/S` 模式
- `pipwm` 命令
- 序列化方面
- 30% `PWM` 信号
- 40% `PWM` 信号
- 80% `PWM` 信号
- `S/P` 值

### S, T
- `set_address()` 方法
- `set_backlog()` 方法
- `set_callback()` 方法
- `set_port()` 方法
- `set_threads()` 方法
- 软件安装
- `start()` 方法

### U, V
- `Unix` 命令行约定

### W, X, Y, Z
- `Worker` 类
- 工作站
- `Arduino/AVR`
- 面包板
- 分线板
- 2x20 排线连接
- `T` 形分线板
- 制作
- 切割
- 垫片
- 使用笔和切管器
- 最终设备
- 垫片与木螺丝
- 突出的木块
- 准备
- 面板仪表
- `PCB`
- 底视图
- 顶视图
- `RS-232` 转换器
- 底视图
- 铜制安装翼
- 安装引脚
- 串口
- 终端程序
- 顶视图