# 匹配 I2C 总线上的 sensor@79：
compatible: "manufacturer,sensor"
properties:
uses-clock-stretching:
type: boolean
required: false
on-bus: i2c
```

只有 `sensor@79` 可以拥有 `use-clock-stretching` 属性。

这种总线敏感逻辑在搜索 `sensor@0` 的绑定时会忽略文件 `manufacturer,sensor-i2c.yaml`。

## 句柄、句柄数组类型属性和说明符单元名称

在 devicetree 术语中，句柄值提供了一种引用 devicetree 中另一个节点的方法。任何可被引用的节点都定义了一个具有唯一 <u32> 值的 phandle 属性，该数字用于具有 phandle 值类型的属性的值。句柄数组是一个以逗号分隔的 p 值列表。例如，描述设备脉宽调制值的句柄数组可以写为：

```
my-device {
pwms = , ;
};
```

当处理此类条目时，工具会从该属性的属性名称中去除末尾的 `s`，得到 `pwm`。然后，在每个 PWM 控制器节点 `pwm0` 和 `pwm3` 中查找 `#pwm-cells` 属性的值，如下所示：

```
pwm0: pwm@0 {
compatible = "foo,pwm";
#pwm-cells = ;
};
pwm3: pwm@3 {
compatible = "bar,pwm";
#pwm-cells = ;
};
```

属性值 `&pwm0 1 2` 部分有两个单元，1 和 2，与 `#pwm-cells = <2>;` 匹配，因此这些单元被视为与句柄数组中的 `pwm0` 关联的说明符。类似地，单元 4 是与 `pwm3` 关联的说明符。

`pwms` 中说明符的 PWM 单元数量必须与相应的 `#pwm-cells` 值匹配，如前例所示。如果不匹配，将引发错误。例如，如下节点将导致错误：

```
my-bad-device {
/* 错误：说明符中给出了 2 个单元，
但 pwm3 中的 #pwm-cells 是 1。 */
pwms = ;
};
```

每个 PWM 控制器的绑定还必须有一个 `*-cells` 键，其中 * 在实际文件中将被替换为某个特定字符串。在给出的 `pwm` 示例中，它将是 `pwm-cells`。正是这个键为每个说明符中的单元提供了名称。

以下 .yaml 文件片段展示了可以编写的绑定类型：

```
