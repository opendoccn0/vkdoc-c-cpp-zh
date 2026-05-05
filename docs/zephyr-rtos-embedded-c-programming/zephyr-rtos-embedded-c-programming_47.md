# bar,pwm.yaml
compatible: "bar,pwm"
...
pwm-cells:
- period
```

节点上也可以出现 `*-names`（例如 `pwm-names`）属性，从而为每个条目提供名称。这使得可以通过名称访问说明符中的单元，例如使用 `DT_PWMS_CHANNEL_BY_NAME``,` 等 API。由于其他属性名称是通过去除属性名称末尾的 s 从属性名称派生而来的，因此属性名称必须以 s 结尾，否则将引发错误。需要注意的一个特殊情况是 `*-gpios` 属性。在这里，像 `foo-gpios` 这样的属性将解析为 `gpio-cells`，而不是 `foo-gpio-cells`。

对于 `phandle-array` 类型的属性，它们支持通过

```
*-map 属性进行映射，例如 gpio-map 。
```

## 包含 .yaml 绑定文件

常用的属性定义绑定可以通过使用 `include:` 键包含其他文件来共享，该键的值可以是字符串或列表。例如，`include:` `foo.yaml` 将导致任何找到的名为 `foo.yaml` 的文件被包含到绑定中。包含的文件通过递归字典合并的方式合并到绑定文件中。构建系统将检查生成的合并绑定是否格式良好。除一种情况外，如果某个键在绑定及其包含的文件中出现不同的值，则视为错误。该例外情况是，绑定中某个属性定义为 `required: true`，而包含的文件中为 `required: false`。在这种特定情况下，`required: true` 将优先。这说明了绑定如何强化来自包含文件的要求。基于强化的模式是，例如，文件 `base.yaml` 包含许多公共属性的定义，然后使用强化合并使 `base.yaml` 中定义的属性成为必需属性。

相反，弱化要求是一种模式，其中绑定具有 `required: false`，而包含的文件具有 `required: true`。这是不允许的，并将导致错误。

可以通过使用以下语法指定文件列表来包含多个文件：

```
Include:
- foo.yaml
- bar.yaml
```

或使用语法 `[foo.yaml, bar.yaml]` 来包含，例如，文件 `foo.yaml` 和 `bar.yaml`。

当包含多个文件时，包含文件中属性上任何重叠的必需键将进行“或”运算，以确保始终遵守 `required: true`。

在映射元素中，可以包含 `property-allowlist` 或 `key`，但不能同时包含两者。既没有 `property-allowlist` 也没有 `property-blocklist` 的映射元素是有效的，这意味着不会进行额外的过滤。

也可以在单个 `include:` 列表中混合使用字符串和映射，如下一个代码片段所示：

```
Include:
- foo.yaml
- name: bar.yaml
Property-blocklist:
- do-not-include-this-one
- or-this-one
```

也可以从子绑定中进行过滤，如下一个代码片段所示：

```
include:
- name: bar.yaml
Child-binding:
Property-allowlist:
- child-prop-to-allow
```



## 在 C 和 C++ 应用程序代码中访问设备树

Zephyr 设备树构建过程会生成一个 C 头文件，其中所有必需的设备树数据都通过宏 API 框架进行抽象。通过使用相应的 C 宏（称为该设备的节点标识符）来获取特定设备树节点的信息。从设备树到 `struct device` 定义的设备树构建过程有时被称为“设置设备的柴郡猫模型”[5]。这是一个基于刘易斯·卡罗尔的《爱丽丝梦游仙境》的隐喻，其中角色柴郡猫逐渐消失，只留下它的微笑。粗略地说，Zephyr 设置设备的方法涉及“摆弄设备树”，然后“与构建系统斗争”，以便在运行构建系统时，设备树“消失”，只剩下“设备”。

Zephyr 应用程序使用 API 来请求驱动程序在真实硬件上执行实际工作。API 位于 C 头文件中，驱动程序位于 C 文件中。图 9-10 示意性地展示了这一点。

![](img/600499_1_En_9_Fig10_HTML.jpg)

一个框图描述了应用程序代码、API 头文件和驱动程序实现之间的关系，说明了应用程序如何与设备驱动程序交互。

图 9-10

位于 C 头文件中的 API 和位于 .c 文件中的驱动程序

Zephyr 中关键的设备驱动程序抽象是，从设备的角度来看，一切都是 `struct device`，特定类型的 `struct device` 对应于特定类型的驱动程序。

应用程序将有一个 `.conf` Kconfig 文件，指定需要哪些驱动程序。对于支持的开发板，Zephyr 源代码中会有一个基础设备树。可以通过提供设备树覆盖文件来针对特定应用程序修改此基础设备树。最终的设备树由设备驱动程序源代码文件使用，这些文件将使用它来分配相应的 `struct device` 结构。应用程序代码中对设备的访问将通过指向实际设备结构实例的指针进行。

## 在应用程序中使用设备

要在应用程序中使用设备，有必要从应用程序设备树中“获取”一个节点标识符。有多种方法可以做到这一点，这些方法涉及使用设备树（DT）宏。如果已知设备树中节点的完整路径，则可以通过提供设备树中节点的完整路径来使用宏 `DT_PATH()`。宏 `DT_NODELABEL()` 可用于从节点标签获取节点标识符。节点标签通常由 SoC `.dtsi` 提供，它给出了与 SoC 数据手册匹配的节点名称，例如 i2c1、spi2 等。

`DT_ALIAS()` 宏可用于获取特殊 `/aliases` 节点属性的节点标识符。当实例号可用时，可以使用 `DT_INST()` 宏。还有其他方法，包括使用宏 `DT_CHOSEN()` 获取 `/chosen` 节点属性的节点标识符，或者使用 `DT_PARENT()` 和 `DT_CHILD()` 从某个给定的节点标识符开始获取父节点或子节点的节点标识符。

从编码的角度来看，引用同一节点的两个节点标识符是相同的，可以互换使用。这种丰富的宏“生态系统”是 TIMTOWODI（做事方法不止一种）的一个例子，发音为“tim tau dee”。

使用这些宏并不像乍看起来那么令人生畏。希望接下来的几个例子能说明各种 `DT_` 宏的使用是相当直接的。

本节探讨的例子基于 Zephyr 文档中的例子。

它们将基于以下 dts 示例代码片段：

```
/dts-v1/;
/ {
aliases {
sensor-controller = &i2c1;
};
soc {
i2c1: i2c@40002000 {
compatible = "vnd,soc-i2c";
label = "I2C_1";
reg = ;
status = "okay";
clock-frequency = ;
};
};
};
```

获取 `i2c@40002000` 节点标识符的可能方法是：

```
DT_PATH(soc, i2c_40002000)
DT_NODELABEL(i2c1)
DT_ALIAS(sensor_controller)
DT_INST(x, vnd_soc_i2c) 对于某个未知数 x。
```

使用 `DT_` 宏时，设备树名称中的非字母数字字符（如短划线（`-`）和 at 符号（`@`））会转换为下划线（`_`），并且 DTS 中的名称会转换为小写。

为避免错误，务必记住节点标识符不是值，并且节点标识符不能存储在变量中。

如下语句将导致编译器错误：

```
void *i2c_0 = DT_INST(0, vnd_soc_i2c);
unsigned int i2c_1 = DT_INST(1, vnd_soc_i2c);
long my_i2c = DT_NODELABEL(i2c1);
```

给定变量：

```
void *i2c_0;
unsigned int i2c_1;
long my_i2;
```

Zephyr 初始化这些变量的方法是使用 C 宏，例如：

```
#define MY_I2C DT_NODELABEL(i2c1)
#define INST(i) DT_INST(i, vnd_soc_i2c)
#define I2C_0 INST(0)
#define I2C_1 INST(1)
```

`DT_NODE_HAS_PROP()` 宏可用于检查节点是否具有特定属性。例如，在前面显示的示例设备树的情况下：

```
DT_NODE_HAS_PROP(DT_NODELABEL(i2c1), clock_frequency) /* 展开为 1 */
DT_NODE_HAS_PROP(DT_NODELABEL(i2c1), not_a_property) /* 展开为 0 */
```

`DT_PROP(node_id, property)` 宏可用于读取基本的整数、布尔值、字符串、数值数组和字符串数组属性。例如，前面示例中的 clock-frequency 属性值可以通过几种不同的方式读取：

```
DT_PROP(DT_PATH(soc, i2c_40002000), clock_frequency)
DT_PROP(DT_NODELABEL(i2c1), clock_frequency)
DT_PROP(DT_ALIAS(sensor_controller), clock_frequency)
```

回想一下，DTS 属性 `clock-frequency` 在 C 中拼写为 `clock_frequency`，这是因为规则要求将特殊字符替换为下划线并将名称转换为全小写。

`DT_PROP()` 宏在字符串的情况下展开为字符串字面量，在布尔值的情况下展开为数字 0 或 1，例如：

```
#define I2C1 DT_NODELABEL(i2c1)
DT_PROP(I2C1, status) /* 展开为字符串字面量 "okay" */
```

对于类型为 `array`、`uint8-array` 和 `string-array` 的属性，`DT_PROP()` 展开为一个数组初始化器。

对于以下示例设备树片段：

```
foo: foo@1234 {
a = ; /* array */
b = [aa bb cc dd]; /* uint8-array */
c = "bar", "baz"; /* string-array */
};
```

可以如下访问其属性：

```
#define FOO DT_NODELABEL(foo)
int a[] = DT_PROP(FOO, a); /* {1000, 2000, 3000} */
unsigned char b[] = DT_PROP(FOO, b);/* {0xaa, 0xbb, 0xcc, 0xdd} */
char* c[] = DT_PROP(FOO, c); /*{"foo", "bar"} */
```

Zephyr 提供了 `DT_PROP_LEN()` 宏来获取逻辑数组长度，例如：

```
size_t a_len = DT_PROP_LEN(FOO, a); /* 3 */
size_t b_len = DT_PROP_LEN(FOO, b); /* 4 */
size_t c_len = DT_PROP_LEN(FOO, c); /* 2 */
```

但是，`DT_PROP_LEN()` 不能与特殊的 `reg` 或 `interrupts` 属性一起使用。



## 使用 `reg` 和 `interrupts` 属性

有一些专门（特定）的宏用于处理 `reg` 和 `interrupts` 属性。

对于一个只有一个寄存器块的节点，可以使用 `DT_REG_ADDR(node_id)` 获取该节点的寄存器块地址，并使用 `DT_REG_SIZE(node_id)` 获取其大小。

当节点有多个寄存器块时，应改用宏 `DT_REG_ADDR_BY_IDX(node_id, idx)` 或 `DT_REG_SIZE_BY_IDX(node_id, idx)`。`DT_REG_ADDR_BY_IDX(node_id, idx)` 返回索引 `idx` 处寄存器块的地址，而 `DT_REG_SIZE_BY_IDX(node_id, idx)` 返回索引 `idx` 处寄存器块的大小。`idx` 参数必须是整数字面量，或者是一个无需任何算术运算即可展开为整数字面量的宏。特别地，`idx` 不能是变量。以下代码片段将导致编译器错误：

```
for (size_t i = 0; i < DT_NUM_REGS(node_id); i++) {
size_t addr = DT_REG_ADDR_BY_IDX(node_id, i);
}
```

还有一些用于处理 `interrupts` 属性的宏。

给定一个节点标识符 node_id，可以使用 `DT_NUM_IRQS(node_id)` 获取该节点 `interrupts` 属性中中断说明符的总数。中断说明符可以通过宏 `DT_IRQ_BY_IDX(node_id, idx, val)` 访问，其中 `idx` 是 `interrupts` 数组中的逻辑索引，`val` 参数是中断说明符中某个单元的名称。

宏 `DT_PHANDLE()`、`DT_PHANDLE_BY_IDX()` 和 `DT_PHANDLE_BY_NAME()` 提供了一种将 `phandle` 转换为节点标识符的方法。

## 使用设备

需要掌握的技能包括：了解如何分配和配置设备，以及如何创建设备实例并在应用程序中使用它。为了便于说明，将考虑一个涉及博世 BME280 环境传感器和基于 nRF52840 的开发板的场景。BME280 是一款功能相当丰富的传感器，是“气象站”项目中的热门组件。它是一款湿度传感器，不仅能测量相对湿度，还能测量气压和环境温度。它专为移动应用和可穿戴设备而设计，在这些设备中，尺寸和低功耗是关键设计参数。该湿度传感器功耗低，并且在相当宽的温度范围内具有高精度。

用于处理 BME 传感器的覆盖文件可以按如下方式编写：

```
&spi3 {
compatible = "nordic,nrf-spim";
status = "okay";
cs-gpios = ;
mysensor: bme280@0 {
compatible = "bosch, bme280";
label = "BME280";
reg = ;
spi-max-frequency = ;
};
};
```

设备树中的节点根据其描述的硬件类型进行划分。在此示例中，spi3 节点描述了 nordic, nrf-spim 硬件。不同硬件元素的节点将具有不同的 `compatible` 属性。例如，对于 `mysensor: bme280`，需要描述连接到 SPI 总线的传感器设备是如何配置的。

Zephyr 文档提供了关于绑定的信息。API 文档的顶级网页位于 [`https://docs.zephyrproject.org/latest/develop/api/overview.xhtml`](https://docs.zephyrproject.org/latest/develop/api/overview.xhtml)。它有一个表格，列出了各种 Zephyr API，并提供了指向相关信息的链接。I2C 链接将带您进入 I2C 文档 API，其中包含 Zephyr I2C API 的详细信息。

关于绑定的信息可以在设备树绑定网页中找到，网址为 [`https://docs.zephyrproject.org/latest/build/dts/api/bindings.xhtml`](https://docs.zephyrproject.org/latest/build/dts/api/bindings.xhtml)。该页面有一个包含硬件供应商索引的部分。点击供应商名称将显示该供应商的绑定列表。点击 Bosch Sensortec GmbH (bosch) 将进入一个子部分，其中包含指向各种博世传感器的链接，包括 `bosch,bme280`（在 SPI 总线上）和 `bosch,bme280`（在 I2C 总线上）。点击链接将进入一个页面，其中包含一个基本属性表和一个未从基本绑定文件继承的属性表。

对于 SPI 总线上的 bosch,bme280，基本属性表如下：

| 名称 | 类型 | 详情 |
| --- | --- | --- |
| status | 字符串 | 指示设备的操作状态。合法值：'ok'、'okay'、'disabled'、'reserved'、'fail'、'fail-sss' |
| compatible | 字符串数组 | 兼容字符串。此属性是必需的。 |
| reg | 数组 | 寄存器空间。此属性是必需的。 |
| reg-names | 字符串数组 | 每个寄存器空间的名称 |
| interrupts | 数组 | 设备的中断 |
| interrupts-extended | 复合类型 | 设备的扩展中断说明符 |
| interrupt-names | 字符串数组 | 每个中断的名称 |
| interrupt-parent | phandle | 中断控制器节点的句柄 |
| label | 字符串 | 描述设备的人类可读字符串（用作 device_get_binding() 参数）。此属性已弃用。 |
| clock-names | 字符串数组 | 每个时钟的名称 |
| #address-cells | 整数 | reg 属性中地址单元的数量 |
| #size-cells | 整数 | reg 属性中大小单元的数量 |
| dmas | phandle-数组 | DMA 通道说明符 |
| dma-names | 字符串数组 | DMA 通道说明符的提供名称 |
| io-channels | phandle-数组 | IO 通道说明符 |
| io-channel-names | 字符串数组 | 邮箱/IPM 通道说明符 |
| mboxes | phandle-数组 | 邮箱/IPM 通道说明符 |
| mbox-names | 字符串数组 | 邮箱/IPM 通道说明符的提供名称 |
| wakeup-source | 布尔值 | 标识设备可用作唤醒源的属性。当提供此属性时，设备中会设置一个特定标志，告知系统该设备能够唤醒系统。默认情况下，具有唤醒能力的设备是禁用的（中断不会唤醒系统），但必要时可以在运行时启用。 |
| power-domain | phandle | 设备所属的电源域。当设备所属的电源域被挂起或恢复时，设备将收到通知。 |

对于 SPI 总线上的 bosch bme280，节点特定属性表如下：

| 名称 | 类型 | 详情 |
| --- | --- | --- |
| friendly-name | 字符串 | 描述传感器的人类可读字符串。可用于向主机操作系统区分同一型号的多个实例（例如，笔记本电脑中的盖子加速度计与底座加速度计）。 |
| spi-max-frequency | 整数 | 设备 SPI 接口的最大时钟频率，单位为 Hz。此属性是必需的。 |
| duplex | 整数 | 双工模式，全双工或半双工。默认情况下，始终为全双工，因此值为 0，这是迄今为止最常见的模式。请使用宏，而不是实际的枚举值；以下是对应列表（参见 dt-bindings/spi/spi.h）：0 SPI_FULL_DUPLEX，2048 SPI_HALF_DUPLEX。合法值：0, 2048 |
| frame-format | 整数 | Motorola 或 TI 帧格式。默认情况下，始终为 Motorola 格式，因此值为 0，这是迄今为止最常见的格式。请使用宏，而不是实际的枚举值；以下是对应列表（参见 dt-bindings/spi/spi.h）：0 SPI_FRAME_FORMAT_MOTOROLA，32768 SPI_FRAME_FORMAT_TI。合法值：0, 32768 |
| supply-gpios | phandle-数组 | 控制设备电源的 GPIO 说明符。当设备有一个专用开关控制其电源时，应提供此属性。电源状态完全由设备驱动程序负责。与 vin-supply 对比。 |
| vin-supply | phandle | 控制设备电源的稳压器的引用。引用的设备树节点必须具有 regulator 兼容性。当设备电源由共享稳压器提供时，应提供此属性。电源状态取决于由该稳压器供电的所有设备的请求状态。与 supply-gpios 对比。如果同时提供了这两个属性，则必须在将 supply GPIOS 设置为活动状态之前请求稳压器，并且在释放稳压器之前必须将 supply GPIOS 设置为非活动状态。 |



Nordic nRF 处理器支持一种名为 EasyDMA 的 Nordic 专用 DMA（直接存储器访问）形式。带有 EasyDMA 的 SPI 主机是一个 `nordic,nrf-spim` 设备。该设备是一个 SPI 总线节点。上表中的基本属性是 SPI 设备的基础属性。下表总结了 Nordic nRF 系列 SPIM（带有 EasyDMA 的 SPI 主机）节点的节点特定属性。

| 名称 | 类型 | 详情 |
| --- | --- | --- |
| cs-gpios | phandle-array | 要使用的片选 GPIO 数组。数组中的每个元素指定一个 GPIO。数组中的索引对应于该 CS GPIO 所控制的子节点。示例：`spi@... {``cs-gpios = <&gpio0 23 GPIO_ACTIVE_LOW>,``<&gpio1 10 GPIO_ACTIVE_LOW>,`          `...;`    `spi-device@0 {`      `reg = <0>;`       `...`    `};`    `spi-device@1 {`        `reg = <1>;`        `...`    `};`    `...``};`子节点 “spi-device@0” 指定了一个 SPI 设备，其片选控制器为 gpio0，引脚 23，以及设备树 GPIO 标志 GPIO_ACTIVE_LOW。类似地，“spi-device@1” 的 CS GPIO 控制器为 gpio1，引脚 10，标志为 GPIO_ACTIVE_LOW。其他设备可以以相同方式配置。如果不确定标志单元，对于典型的 “CSn” 引脚，GPIO_ACTIVE_LOW 通常是安全的选择。如果中间硬件反转了发送到外设的信号，或者线路本身是高电平有效，则可以使用 GPIO_ACTIVE_HIGH。如果未定义此属性，则不会设置任何片选 GPIO。具有专用 CS 引脚的 SPI 控制器无需定义 cs-gpios 属性。 |
| pinctrl-0 | phandles | 第一种状态的引脚配置。内容特定于所选引脚控制器驱动程序的实现。 |
| pinctrl-1 | phandles | 第二种状态的引脚配置。内容特定于所选引脚控制器驱动程序的实现。 |
| pinctrl-2 | phandles | 第三种状态的引脚配置。内容特定于所选引脚控制器驱动程序的实现。 |
| pinctrl-3 | phandles | 第四种状态的引脚配置。内容特定于所选引脚控制器驱动程序的实现。 |
| pinctrl-4 | phandles | 第五种状态的引脚配置。内容特定于所选引脚控制器驱动程序的实现。 |
| pinctrl-names | string-array | 为所提供的状态指定的名称。名称数量需要与状态数量匹配。 |
| memory-regions | phandle-array | 内存区域句柄列表 |
| memory-region-names | string-array | 名称列表，每个名称对应 memory-region 中的一个句柄 |

| 名称 | 类型 | 详情 |
| --- | --- | --- |
| miso-pull-up | boolean | 在 MISO 线上启用上拉 |
| miso-pull-down | boolean | 在 MISO 线上启用下拉 |
| anomaly-58-workaround | boolean | 启用针对 nRF52832 SoC SPIM PAN 58 异常的解决方法。必须与 `CONFIG_SOC_NRF52832_ALLOW_SPIM_DESPITE_PAN_58=y` 结合使用 |
| rx-delay-supported | boolean | 指示 SPIM 实例是否具有延迟 MISO 采样的能力。此属性需要在 SoC 级别的 DTS 文件中定义。 |
| rx-delay | int | 从 SCK 的采样边沿（取决于所使用的 CPHA 设置，为前沿或后沿）到实际采样 MISO 上的输入串行数据之间的 64 MHz 时钟周期（15.625 ns）延迟数。如果未设置 rx-delay-supported 属性，则此属性无效。合法值：0, 1, 2, 3, 4, 5, 6, 7 |
| max-frequency | int | SPI 外设可以驱动的最大数据速率，单位为 Hz。此属性必须在 SoC 级别的 DTS 文件中设置。此属性是必需的。 |
| overrun-character | int | 当 TX 缓冲区中的所有字节都已发送，但由于 RX 原因传输仍在继续时，使用溢出字符（ORC）。默认为 0xff（线路高电平），这是 SPI 传输中最常用的值。默认值：255 |
| clock-frequency | int | SPI 外设被驱动的时钟频率，单位为 Hz。 |

对于 cs-gpios 属性，必须给出片选的 GPIO 端口、引脚号和标志，例如，在以下代码片段中：

```
&spi3 {
compatible = "nordic,nrf-spim";
status = "okay";
cs-gpios = ;
mysensor: bme280@0 {
compatible = "bosch, bme280";
label = "BME280";
reg = ;
spi-max-frequency = ;
};
};
```

在 `cs-gpios = <&gpio1 12 GPIO_ACTIVE_LOW>;` 这一行中：

*   `&gpio1` 指的是 GPIO 端口

*   12 是引脚号

*   `GPIO_ACTIVE_LOW` 是一个标志

从前面的代码片段可以推断，低电平有效驱动片选。Zephyr 有一个兼容 bme280 传感器的驱动程序，但该传感器并未内置于板卡中。该节点是总线控制器的子节点。对于 SPI 设备，有必要为特定传感器指定片选，这由 `reg` 属性处理。这里，`reg = <0>` 表示使用 cs-gpios 属性的索引 0。

`mysensor`（第 5 行）是一个节点标签……不要与 label 属性（第 6 行）混淆。在实现应用程序代码时，两者都可以用来获取设备指针。

以下代码片段展示了如何编写代码来获取设备结构体的指针，然后使用该设备。它展示了宏 `DEVICE_DT_GET` 和 `DT_NODELABEL` 宏的使用。

```
const struct device *dev = DEVICE_DT_GET(DT_NODELABEL(mysensor));
if (!device_is_ready(dev)) { return; }
struct sensor_value temp;
sensor_sample_fetch(dev);
sensor_channel_get (dev, SENSOR_CHAN_AMBIENT_TEMP, &temp);
printk("temperature in degrees C: %d.%06d\n", temp.val1, temp.val2);
```

如果在 nRF5 设备上使用 I2C 接口并使用 EasyDMA，则该节点将是 Nordic nRF 系列 TWIM（带有 EasyDMA 的 TWI 主机）的 “i2c” 总线节点，即 nordic,nrf-twim。此类节点的节点特定属性可以在 Zephyr 文档 [8] 和 nRF Connect SDK 文档 [9] 中找到。

连接到 I2C 总线控制器的 BME280 传感器的 overlay 如下所示：

```
&i2c0 {
compatible = "nordic, nrf-twim";
status = "okay";
sda_pin = ;
scl-pin = ;
mysensor: bme280@77 {
compatible = "bosch, bme280";
reg = ;
label = "BME280";
};
};
```

当设置连接到 I2C 总线的传感器设备时，该传感器是 I2C 总线控制器 `–` 的子节点，其中总线节点是 i2c0。BME280 节点具有与前面介绍的 SPI 示例相同的 compatible，但由于总线树层次结构，驱动程序将知道通信是针对 I2C 的，并且应使用 I2C。这里，`reg = <0x77>`，这是 i2c0 总线主机用于与传感器通信的地址。

使用前面的 overlay，使用 I2C 传感器的代码将与前面为 SPI 传感器显示的代码相同：

```
const struct device *dev = DEVICE_DT_GET(DT_NODELABEL(mysensor));
if (!device_is_ready(dev)) { return; }
struct sensor_value temp;
sensor_sample_fetch(dev);
sensor_channel_get (dev, SENSOR_CHAN_AMBIENT_TEMP, &temp);
printk("temperature in degrees C: %d.%06d\n", temp.val1, temp.val2);
```



## DEVICE_DT_GET 宏的工作原理概述

`DEVICE_DT_GET` 宏的调用展开过程如下所示：

```
const struct device *dev = DEVICE_DT_GET(DT_NODELABEL(mysensor));
```

展开为

```
const struct device *dev = (&__device_dt_ord_63);
```

要理解这一展开过程，有必要先了解实例编号与 compatible 属性的关系。

在文件 `zephyr/drivers/sensor/bme280/bme280.h` 中，定义了以下宏：

```
#define DT_DRV_COMPAT bosch_bme280
```

该值是一个标记（token），而非字符串。其基本思想是：每个驱动程序都对应一个 compatible 属性。

在文件 `zephyr/drivers/sensor/bme280/bme280.c` 中，可以找到以下代码片段：

```
#define BME280_DEFINE(inst)                                     \
static struct bme280_data bme280_data_##inst;             \
static const struct bme280_config bme280_config_##inst =  \
COND_CODE_1(DT_INST_ON_BUS(inst, spi),                  \
(BME280_CONFIG_SPI(inst)),              \
(BME280_CONFIG_I2C(inst)));                  \
\
PM_DEVICE_DT_INST_DEFINE(inst, bme280_pm_action);             \
\
DEVICE_DT_INST_DEFINE(inst,                               \
bme280_chip_init,                       \
PM_DEVICE_DT_INST_REF(inst),                \
&bme280_data_##inst,                    \
&bme280_config_##inst,                      \
POST_KERNEL,                             \
CONFIG_SENSOR_INIT_PRIORITY,                    \
&bme280_api_funcs);
/* 为设备树中每个状态为 "okay" 的节点创建 struct device。 */
DT_INST_FOREACH_STATUS_OKAY(BME280_DEFINE)
```

在上述来自 `bme280.c` 驱动程序的代码片段中，`BME280_DEFINE(inst)` 接收一个实例编号。`BME280_DEFINE` 宏被传递给宏 `DT_INST_FOREACH_STATUS_OKAY(BME280_DEFINE)`，然后该宏被展开。接着，其内部的宏会进一步展开。运行此宏的效果是为设备树中每个已启用（状态为 okay）的 BME280 节点分配一个设备。

展开宏

```
DEVICE_DT_INST_DEFINE(inst,                         \
bme280_chip_init,                \
PM_DEVICE_DT_INST_REF(inst),          \
&bme280_data_##inst,             \
&bme280_config_##inst,                \
POST_KERNEL,                     \
CONFIG_SENSOR_INIT_PRIORITY,                  \
&bme280_api_funcs);
```

涉及使用 `##` 连接运算符，其在此处的目的是生成具有唯一名称的全局变量，而唯一性实际上来源于设备树中的信息。

在驱动程序中，宏展开会产生类似如下的结果：

```
const struct device __device_dts_ord_63 = {
...
}
```

因此，全局变量标记中包含序号 63。

该序号是对设备树中节点进行枚举的结果。每个节点都会关联一个唯一的序号，这确保了设备会与名称唯一的全局变量相关联。

在多实例驱动程序应用中，会有多个来自不同设备树节点但具有相同 compatible 属性的不同 `struct device` 结构体。以下示例对此进行了说明，该示例涉及两个 compatible 属性，一个用于连接到 I2C 总线的设备，另一个用于连接到 SPI 总线的设备。

```
&spi3 {
/* ... */
onspi: bme280@0 {
compatible = "bosch, bme280";
label = "BME280";
reg = <0>;
spi-max-frequency = <1000000>;
};
};
```

驱动程序宏展开将导致在待编译的 C 文件中创建具有唯一名称的设备全局变量，如下所示：

```
const struct device __device_dts_ord_65 = {
...
}
const struct device __device_dts_ord_70 = {
...
}
```

需要注意的是，实例编号与序号并非同一概念。在接下来的这个示例中，实例编号为 0 和 1。在应用程序中，宏展开将产生两个设备。以下宏展开

```
const struct device
*spidev = DEVICE_DT_GET(DT_NODELABEL(onspi)),
*i2cdev = DEVICE_DT_GET(DT_NODELABEL(oni2c));
```

的结果如下：

```
const struct device
*spidev = (&__device_dts_ord_70),
*i2cdev = (&__device_dts_ord_65);
```

设备树处理过程会生成一个头文件，该头文件预先声明了所有潜在的设备，因此应用程序开发者在获取这些设备的地址之前无需再自行声明。

从代码角度看，其结果与访问全局数据结构具有相同的开销。然而，基于宏的方法结合了分层配置语言，同时避免了因显式执行树遍历而带来的额外开销和性能损失。

总之，基于设备树的设计实现了以下成果：

*   设备树捕获了依赖关系，并且这些依赖信息在构建时即可获取。

*   序号捕获了设备树的依赖结构，并且这些依赖信息在预处理阶段即可获取。
    *   此外，还有用于查询节点正向和反向依赖关系的设备树 API。在设备结构中拥有依赖信息，使得可以在链接时控制设备初始化步骤的顺序，从而在应用程序运行时，设备能够按正确的顺序完成初始化。

*   了解设备依赖关系对于设备电源管理也至关重要，因为它有助于确保设备按正确顺序关闭，例如在进入休眠模式时。



## I2C 案例研究示例

本示例基于 X-NUCLEO-IKS01A2 板，这是一款用于 STM32 Nucleo 的运动 MEMS 和环境传感器扩展板，采用 Arduino UNO R3 连接器布局。它包含一系列传感器，即 LSM6DSL 3D 加速度计和 3D 陀螺仪、LSM303AGR 3D 加速度计和 3D 磁力计、HTS221 湿度和温度传感器以及 LPS22HB 压力传感器。X-NUCLEO-IKS01A2 通过 I²C 与 STM32 微控制器接口。

该板的图片如图 9-11 所示。

![](img/600499_1_En_9_Fig11_HTML.jpg)

一张 ST Nucleo 开发板的照片，PCB 上有各种组件和连接器。

图 9-11

X-NUCLEO-IKS01A2 板图片

LSM6DSL 具有一个 I²C 传感器集线器，通过它，它可以作为连接到 I²Caux 总线的其他设备（从设备）的 I²C 主设备。此扩展板的 Zephyr 示例要求将板配置为模式 2（传感器集线器 I2C 模式）。在传感器集线器 I²C 模式下，LSM6DSL 通过 I²C 总线连接到外部主板；所有其他设备都是通过 I²Caux 连接到 LSM6DSL 的从设备。这需要通过设置板上的某些跳线来配置板，如图 9-12 所示，JP7：2-3（I²C1 = I²Cx）和 JP8：2-3（I²C1 = I²Cx）。

![](img/600499_1_En_9_Fig12_HTML.jpg)

一个 STM32 Nucleo 板的框图，通过 I²C 总线连接到各种传感器 LSM6DSL、LSM303AGR、LPS22HB、HTS221、DIL24。

图 9-12

显示 LSM6DSL 设备 I2C 连接的原理图

图 9-12 中的原理图说明了此场景中使用的逻辑配置。此处将要探讨的示例可在 Zephyr 源码 [6] 中找到。

此示例启用了 LSM6DSL 传感器，并且由于扩展板上的所有其他设备都连接到 LSM6DSL，因此 LSM6DSL 驱动程序被配置为传感器集线器模式（`CONFIG_LSM6DSL_SENSORHUB=y`），并且仅从 `LPS22HB` 和 `LSM303AGR` 中选择一个从设备（默认为 LSM303AGR）。应用程序代码定期显示以下传感器数据：作为主要选项的 LSM6DSL 6 轴加速度和角速度以及 LSM6DSL 3 轴磁场强度（来自 LSM303AGR 的磁力计）。还有一个次要选项，显示 LSM6DSL 环境温度和大气压力（来自 LPS22HB）。

可以通过运行以下命令来构建和烧录示例：

```
west build -p -b nucleo_f767zi  \
./zephyr/samples/shields/x_nucleo_iks01a2/sensorhub/
west flash --runner jlink
```

应用程序通过串行链路发送的输出将类似于以下内容：

```
X-NUCLEO-IKS01A2 sensor dashboard
LSM6DSL: Accel (m.s-2): x: 0.0, y: -0.5, z: 9.9
LSM6DSL: Gyro (dps): x: -0.014, y: -0.029, z: -0.516
LSM6DSL: Magn (gauss): x: 0.093, y: 0.059, z: -0.386
38:: lsm6dsl acc trig 7633
```

`prj.conf` 文件包含以下配置设置：

```
CONFIG_LOG=y
CONFIG_STDOUT_CONSOLE=y
CONFIG_I2C=y
CONFIG_SENSOR=y
CONFIG_SENSOR_LOG_LEVEL_DBG=y
CONFIG_LSM6DSL=y
CONFIG_LSM6DSL_TRIGGER_OWN_THREAD=y
