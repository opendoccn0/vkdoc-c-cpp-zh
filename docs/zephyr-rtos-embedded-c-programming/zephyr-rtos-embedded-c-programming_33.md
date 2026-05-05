# 有关更多信息，请参见下文。
```

`Properties` 键描述了匹配绑定的节点可以包含的属性。以下示例说明了 UART 外设的绑定可能是什么样子：

```
compatible: "manufacturer,serial"
Properties:
Reg:
type: array
description: UART 外设 MMIO 寄存器空间
required: true
Current-speed:
type: int
description: 当前波特率
required: true
Label:
type: string
description: 人类可读的名称
required: false
```

如下示例片段所示的设备树节点将通过前面显示的绑定进行验证。

```
my-serial@abcdcdef {
compatible = "manufacturer,serial";
reg = ;
current-speed = ;
label = "UART_0";
};
```

除了特殊属性（例如 `reg`，其含义由设备树规范本身定义）之外，只有列在 `properties:` 键下的属性才会生成关联的宏。

绑定中的每个属性条目必须遵循以下语法：

```
:
required: 
type: 
deprecated: 
default: 
description: 
Enum:
- 
- 
...
- 
const: 
```

以下片段说明了此语法在实际中如何使用：

```
Properties:
