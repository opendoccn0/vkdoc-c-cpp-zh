# 'string-array-with-default = "foo", "bar"'
uint8-array-with-default:
type: uint8-array
required: false
default: [0x12, 0x34] # 等同于 'uint8-array-with-default = [12 34]'
```

对于属性的默认值，使用 YAML 数据类型作为默认值，并且将 `default:` 与 `required: false` 结合使用才有意义。将 `default` 与 `required: true` 结合使用会引发错误。使用默认值的一个潜在风险是，对于某些特定的板卡或硬件配置，绑定中的值可能不正确。在这种情况下，更好的方法可能是将属性设置为 `required: true`，这将要求设备树维护者显式提供所需的值。

当一个节点具有共享相同属性的子节点时，可以使用 `child-binding`。在这种情况下，每个子节点都将被分配 child-binding 的内容作为其绑定。但是，如果子节点上存在显式的 `compatible = ...` 并且可以找到其绑定，则该显式声明将优先。以下示例显示了一个 PWM LED 节点的绑定，其中子节点需要具有 `pwms` 属性：

```
pwmleds {
compatible = "pwm-leds";
red_pwm_led {
pwms = ;
};
green_pwm_led {
pwms = ;
};
/* ... */
};
```

那么，相应的绑定将类似于以下内容：

```
compatible: "pwm-leds"
child-binding:
description: 使用 PWM 的 LED
properties:
pwms:
type: phandle-array
required: true
```

Child-binding 也可以递归工作，例如，以下绑定

```
compatible: foo
child-binding:
child-binding:
Properties:
My-property:
type: int
required: true
```

将应用于此处所示代码片段中的孙节点：

```
parent {
compatible = "foo";
child {
grandchild {
my-property = ;
};
};
};
```



## 绑定与总线控制器节点

当节点是总线控制器时，在绑定中使用 `bus``:` 来指定总线类型。例如，SoC 上 SPI 外设的绑定应写为：

```
compatible: "manufacturer,spi-peripheral"
bus: spi
```

绑定中 `bus` 键的存在会告知构建系统：任何与此绑定匹配的节点的子节点，都对应于出现在此类总线上的设备。这会影响 `on-bus:` 用于匹配子节点绑定的方式。当节点作为设备出现在总线上时，该节点的绑定中使用 `on-bus:` 键来指定所涉及的总线类型，例如，外部 SPI 设备的情况为 `on-bus: spi`，基于 I2C 的温度传感器的情况为 `on-bus: i2c`。当为连接到总线的节点搜索绑定时，构建系统会检查父节点的绑定是否包含 `bus: <总线类型>`。如果包含，则仅考虑具有匹配 `on-bus: <总线类型>` 的绑定以及没有显式 `on-bus` 键的绑定。

具有显式 `on-bus: <总线类型>` 的绑定会在没有显式 `on-bus` 的绑定之前被搜索。因此，同一设备可能根据其所在的总线具有不同的绑定；例如，一个兼容值为 `manufacturer,sensor` 的传感器设备可以通过 I2C 或 SPI 使用。这在下一个 devicetree 片段代码示例中进行了说明：

```
spi-bus@0 {
/* ... 某些兼容值为 'bus: spi' 等 ... */
sensor@0 {
compatible = "manufacturer,sensor";
reg = ;
/* ... */
};
};
i2c-bus@0 {
/* ... 某些兼容值为 'bus: i2c' 等 ... */
sensor@79 {
compatible = "manufacturer,sensor";
reg = ;
/* ... */
};
};
```

在这种情况下，即使这些独立的传感器节点具有相同的兼容值，也可能存在两个独立的绑定文件来匹配它们，例如：

```
