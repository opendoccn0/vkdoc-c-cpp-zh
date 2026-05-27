![](img/A978-1-4842-1739-9_CoverFigure_HTML.jpg)

![A978-1-4842-1739-9_CoverFigure_HTML.jpg](img/A978-1-4842-1739-9_CoverFigure_HTML.jpg)沃伦·盖伊《用 C++ 探索 Raspberry Pi 2》

![A978-1-4842-1739-9_BookFrontmatter_Figa_HTML.png](img/A978-1-4842-1739-9_BookFrontmatter_Figa_HTML.png)

作者在本文中引用的任何源代码或其他补充材料，读者均可访问 [`www.apress.com/9781484217382`](http://www.apress.com/9781484217382) 获取。有关如何找到本书源代码的详细信息，请访问 [www.​apress.​com/​source-code/​](http://www.apress.com/source-code/)。读者还可以在 SpringerLink 上各章节的“补充材料”部分访问源代码。ISBN 978-1-4842-1738-2e-ISBN 978-1-4842-1739-9 DOI 10.1007/978-1-4842-1739-9 © 沃伦·盖伊 2015《用 C++ 探索 Raspberry Pi 2》常务董事：韦尔莫德·斯帕尔 首席编辑：米歇尔·洛曼 编辑委员会：史蒂夫·安格林、路易丝·科里根、乔纳森·根尼克、罗伯特·哈钦森、米歇尔·洛曼、詹姆斯·马卡姆、苏珊·麦克德莫特、马修·穆迪、杰弗里·佩珀、道格拉斯·庞迪克、本·雷诺-克拉克、格温南·斯皮林 协调编辑：马克·鲍尔斯 文字编辑：特蕾莎·霍顿 排版：SPi Global 索引编制：SPi Global 插图制作：SPi Global 如需了解翻译相关信息，请发送电子邮件至 `rights@apress.com`，或访问 [`www.apress.com`](http://www.apress.com/)。Apress 及 friends of ED 图书可批量购买，用于学术、企业或促销用途。大多数图书也提供电子书版本和许可证。如需更多信息，请参阅我们的特殊批量销售–电子书许可网页：[`www.apress.com/bulk-sales`](http://www.apress.com/bulk-sales)。本作品受版权保护。出版商保留所有权利，无论涉及全部或部分材料，具体包括翻译、重印、插图重用、朗诵、广播、微缩胶片复制或任何其他物理方式，以及电子改编、计算机软件或现在已知或未来开发的类似或不同方法的传输或信息存储与检索。法律保留的例外情况包括与评论或学术分析相关的简短摘录，或专门为输入计算机系统并执行而提供的材料，仅供购买者独家使用。未经出版商所在地现行版权法许可，不得复制本出版物或其部分内容，且必须始终获得 Springer 的许可。可通过版权清算中心的 RightsLink 获取使用许可。违反相关版权法将面临起诉。本书中可能出现商标名称、标识和图像。我们不会在每次出现商标名称、标识或图像时都使用商标符号，而是仅以编辑方式使用这些名称、标识和图像，以维护商标所有者的利益，无意侵犯商标权。本出版物中使用的商品名称、商标、服务标志及类似术语，即使未明确标识，也不应被视为对其是否受专有权利保护的表达意见。尽管本书中的建议和信息在出版时被认为是真实准确的，但作者、编辑和出版商均不对可能存在的任何错误或遗漏承担法律责任。出版商对本书所含内容不作任何明示或暗示的保证。本书通过 Springer Science+Business Media New York 在全球图书贸易中发行，地址：233 Spring Street, 6th Floor, New York, NY 10013。电话：1-800-SPRINGER，传真：(201) 348-4505，电子邮件：orders-ny@springer-sbm.com，或访问 www.springeronline.com。Apress Media, LLC 是一家加利福尼亚有限责任公司，其唯一成员（所有者）是 Springer Science + Business Media Finance Inc (SSBM Finance Inc)。SSBM Finance Inc 是一家特拉华州公司。献给我的妻子杰基、我的孩子和孙辈。

## 致谢

我要向 Apress 的各位同仁表示感谢，感谢他们的创意、支持和耐心。特别感谢米歇尔·洛曼推动这个项目，以及马克·鲍尔斯指挥整个团队。最后但同样重要的是，感谢乐团本身，音乐会由此拉开序幕。

# 目录

## 第 1 章：引言
- 概述 1
- 本书所需软件 2
- 软件安装 3
- 安装说明 4
- 致谢 4

## 第 2 章：工作站
- Raspberry Pi 2 到货 5
- Raspberry Pi 2 电路板 6
- 构建工作站 7
- 面包板扩展 11
- RS-232 连接 13
- 面板仪表 16
- Arduino/AVR 18
- 总结 18

## 第 3 章：矩阵（CPU 利用率）
- LED 矩阵 19
- 电平转换器 20
- 将 GPIO 连接到 MAX7219 21
- 绝对最大额定值 22
- MAX7219 命令 23
  - 显示数据命令 24
  - 译码模式命令 24
  - 亮度命令 25
  - 扫描限制命令 25
  - 关断命令 25
  - 测试模式命令 25
  - 空操作命令 26
- 矩阵信号 26
- CPU 仪表 27
- `mtop` 命令 28
- 参考文献 29

## 第 4 章：安装内核
- 总体流程 31
- 磁盘空间 32
- 下载源码 32
- Raspberry 工具 33
- 准备配置 33
- 构建配置 33
- 内核编译 34
- 模块构建 36
- 安装内核 37
- 重启 39
- 从启动失败中恢复 39
- 安装 `rpidma` 内核模块 40
- 自动加载 `rpidma` 42
- 特定内核版本 43
- 总结 46
- 参考文献 46

## 第 5 章：3 GPIO `gp` 命令
- Unix 命令行约定 47
- `gp` 命令 49
- 显示 GPIO 设置 50
- 将 GPIO 配置为输入 51
- 将 GPIO 配置为输出 51
- 将 GPIO 配置为复用功能 51
- 复用功能表 52
- 配置 GPIO 上拉/下拉 52
- 设置 GPIO 输出 53
- 读取 GPIO 输入 53
- 将 GPIO 值返回给 Shell 54
- 读取 32 个 GPIO 54
- 读取 GPIO 复用功能 54
- 闪烁输出 GPIO 55
- 监控 GPIO 输入 55
- 配置 GPIO 压摆率 56
- 配置 GPIO 迟滞 57
- 配置 GPIO 驱动能力 58
- 总结 59
- 参考文献 59

## 第 6 章：通用时钟
- `piclk` 命令 61
- 显示时钟设置 62
- 时钟源 64
- 时钟分频器整数部分 64
- MASH 和时钟分频器小数部分 65
- 确定分频器整数部分和小数部分 66
- 差频振荡器 67
- 音频覆盖范围 69
- 最大 GPIO 输出频率 70
- 射频生成 70
- 总结 71
- 参考文献 71

## 第 7 章：脉冲宽度调制
- `pipwm` 命令 73
- 显示 PWM 设置 74
- PWM 模式 77
- M/S 和 PWM 数据模式 77
- M/P = M/S 模式 (`-Am`) 78
- M/P = PWM 模式 (`-Ap`) 80
- 数据模式 82
- 总结 82
- 参考文献 82

## 第 8 章：GPIO 接口物理原理
- CMOS 83
- MOSFET 工作原理 84
- CMOS 配置 85
- CMOS 输入 87
- 输入保护 87
- CMOS 输出 88
- 逻辑电平 90
- GPIO 驱动 92
- CMOS 使用规则 93
- 总结 94
- 参考文献 94

## 第 9 章：PiSpy
- `pispy` 简介 95
- `pispy` 命令选项 95
- 捕获长度 96
- 捕获分辨率 96
- 详细选项 97
- 选项 `-x` 97
- 触发器 98
- GtkWave 98
- 调用 GTKWave 99
- 使用 GTKWave 100
- 测试 PiSpy 101
- GTKWave 提示 101
- PiSpy 概要 102
- 总结 103
- 参考文献 103

## 第 10 章：去抖动
- 引言 105
- 瞬时去抖动 107
- 切换去抖动 107
- `MC14490` 109
- 总结 112

## 第 11 章：C++ 快速入门
- C++ 标准 113
- 从 C 到 C++ 114
- 类与结构体 115
- 标准模板库 115
- 容器 `std::vector` 118
- STL 迭代器 119
- [`容器::operator[ ]`](#A978-1-4842-1739-9_11_Chapter.html#Sec7) 120
- `容器::at( )` 120
- 有序映射与无序映射 120
- 初始化列表 122
- 遍历映射 122
- 引用 122
- 映射 vs. 集合 124
- 容器 `std::deque` 125
- 安全迭代器 125
- 容器的容器 126
- C++ 字符串 128
- 字符串流 130
- 预定义编译器宏 131
- 总结 131
- 参考文献 131

## 第 12 章：多核 Web 服务器
- `libevent` 133
- 类 `WebMain` 133
- `WebMain::start()` 135
- 工作线程设计 136
- 服务器关闭 137
- HTTP 处理 137
- 权限 138
- 需要多少个线程？ 139
- 待办事项 139
- 总结 139

## 附录 A：类 GPIO 1
- 断言宏说明 141
- 包含文件 142
- 链接 GPIO 库 142
- 类定义（第 1 部分） 142
- `GPIO::GPIO` 构造函数 143
- `GPIO::get_error` 145
- `GPIO::configure` 145
- `GPIO::events_off` 147
- `GPIO::read` 147
- `GPIO::write` 147
- `GPIO::read_event` 148
- `GPIO::clear_event` 148
- `GPIO::read_events` 149
- `GPIO::alt_function` 149
- `GPIO::get_drive_strength` 149
- `GPIO::set_drive_strength` 150

## 附录 B：类 GPIO 2
- 类定义（第 2 部分） 151
- `GPIO::config_clock` 152
- `GPIO::start_clock` 154
- `GPIO::stop_clock` 155
- `GPIO::pwm_configure` 155
- `GPIO::pwm_ratio` 157
- `GPIO::pwm_enable` 157
- `GPIO::pwm_clear_status` 158
- `GPIO::pwm_write_fifo` 159
- `GPIO::pwm_fifo_full` 159
- `GPIO::pwm_fifo_empty` 159
- `GPIO::get_pwm_ratio` 160
- `GPIO::pwm_control` 160
- `GPIO::pwm_status` 161

## 附录 C：类 GPIO 3
- 类定义（第 3 部分） 163
- `GPIO::pwm` 164
- `GPIO::delay` 164
- `GPIO::peripheral_base` 164
- `GPIO::source_name` 165
- `GPIO::alt_name` 165
- `GPIO::gpio_alt_func` 165

## 附录 D：类 MAX7219
- 包含文件 167
- 链接 167
- 类定义 168
- `MAX7219::MAX7219` 168
- `MAX7219::enable` 169
- `MAX7219::config_intensity` 169
- `MAX7219::config_digits` 170
- `MAX7219::config_decode` 170
- `MAX7219::data` 171
- `MAX7219::test` 171
- `MAX7219::shutdown` 171
- `MAX7219::nop` 172
- 初始化流程 172

## 附录 E：类 Matrix
- 包含文件 173
- 链接 173
- 类定义 174
- `Matrix::Matrix` 174
- `Matrix::display` 175
- `Matrix::Pi` 175
- `Matrix::set_meter` 176
- `Matrix::set_deflection` 177

## 附录 F：类 MTop 和 Diskstat
- 包含文件 179
- 链接 179
- `MTop` 类定义 179
- `MTop::MTop` 180
- `MTop::sample` 180
- `MTop::total_cpu_pct` 181
- `MTop::memory_pct` 181
- `MTop::swap_pct` 182
- `MTop` 采样循环时序 182
- `Diskstat` 类定义 183
- `Diskstat::Diskstat` 183
- `Diskstat::pct_io` 184

## 附录 G：其他 librpi2 类
- `DMA` 分配 185
- 警告 186

## 索引 187