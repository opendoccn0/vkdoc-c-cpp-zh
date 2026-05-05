# enum 指定了该字符串属性可能采用的已知值
Maximum-speed:
type: string
required: false
description: 配置 USB 控制器以在特定速度下工作。
enum:
- "low-speed"
- "full-speed"
- "high-speed"
- "super-speed"
