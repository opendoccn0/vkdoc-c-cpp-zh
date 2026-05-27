# 第 8 章 OSC 及其伙伴

## 本章涵盖

• 什么是 OSC

• 为什么使用 OSC

• 如何在带有串行接口的 Arduino 上使用 OSC

• 如何将 OSC 与 MAX 和 PD 结合使用与 Arduino 通信

• 如何在配备 WiFi 扩展板的 Arduino 上使用 OSC

• 如何使用平板电脑或智能手机与 Arduino 通信

• 如何制作一个 Arduino OSC 键盘

• Monome 简介

到目前为止，本书已经探讨了使用 MIDI 消息与音频设备通信的方式。你已经了解了 MIDI 的构成以及可以使用的消息类型。你还研究了一些涉及 MIDI 的项目，无论大小。但在控制声音及其他事物方面，MIDI 并非唯一的选择。有一种名为 OSC 的新技术，它代表开放声音控制（Open Sound Control）。它比 MIDI 更快、更灵活，并且更适合现代计算机系统。目前，OSC 远未取代 MIDI——这位老将仍然充满活力——但随着本世纪的发展，你会发现 MIDI 将逐渐被取代，尤其是在控制消息的新形式传输方面。

基于 OSC 的应用程序正逐渐渗透到所有移动计算设备中，而要在手机或平板上获得自定义界面的最简单方法之一，就是使用基于 OSC 的系统。本章将介绍在 Arduino 系统中使用 OSC 消息的理论与实践，并展示如何利用它与两大主流音乐/声音生成语言——MAX/MSP 和 PD——进行通信。

最后，本章将简要介绍 Monome，这是最早一批使用 OSC 消息的控制器之一。

## 概念

OSC 源于加州大学伯克利分校新音乐与音频技术中心（CNMAT）的研究，该中心持续对其进行开发，并托管相关标准文档。话虽如此，OSC 最吸引人的特性之一是其开放、灵活的本质，尤其是在寻址方面。MIDI 是一种典型的点对点系统，具有独立的输入和输出连接，而 OSC 则更像是一种基于网络的系统，采用 URL 类型的地址结构。它在可承载的数据方面也更加灵活。使用 MIDI 时，数据被限制为 7 位或 14 位数字；而使用 OSC，数据可以具有更高的分辨率和更大的尺寸。

它可以承载 4 字节整数或浮点数，以及字符串和 `blob`（一种数据数组）。

![](img/index-230_1.png)

![](img/index-230_2.png)

OSC 设计用于通过网络传输，这为实现比 MIDI 快得多的通信提供了可能。这意味着与物理刺激和动作相关的任何延迟或等待时间都可以减少，因为传输消息的时间不受物理传输方式的限制。

OSC 消息可以以 `bundle`（包）的形式发送，这是一组必须同时执行的消息。它也可以发送到多个设备，并且设备可以决定它们将关注消息的哪些部分。最后，OSC 可以发送消息来查询其他设备，并允许系统根据连接能力动态调整自身。

## 消息

那么，OSC 消息到底是什么，它能传达什么？其核心是消息，它基本上由两部分组成——地址，即消息的投递位置；以及与消息相关的有效载荷或数据。正如你将在本章后面看到的，此消息可能会被封装在其他协议中进行传输，但消息是我们想要传输的基本内容。图 8-1 展示了 OSC 消息的基本构成。

```
地址

数据

数据

值

类型
```

***图 8-1.** 一条 OSC 消息*

使 OSC 变得复杂的一个原因是，消息的地址部分和数据类型都是我们可以阅读的普通纯文本，而数据本身是二进制的。因此，在普通的终端窗口中查看消息并理解其含义是很困难的。

### 地址

让我们从检查地址部分开始。这是一个分层系统，与网络上使用的 URL 或计算中使用的路径名非常相似。它由一系列地址组成，以正斜杠字符开头并作为分隔符。这个地址是完全开放的；你可以自由地构建任何适合你界面并以逻辑方式组织的结构。如果你正在构建一个系统以适配现有的 OSC 地址结构，那么很容易只挑选出你想在界面中使用的部分。要查看一个简单的例子，请看图 8-2。

```
结构

地址

led

/led/panel/set

矩阵

面板

设置

清除

设置

清除
```

***图 8-2.** 一个简单的 OSC 地址结构*

![](img/index-231_1.png)

![](img/index-231_2.jpg)

这里你在右侧看到地址 `/led/panel/set`，左侧显示的是通过一个可能定义该消息的系统的路径。这表明有两种类型的 LED：矩阵中的和面板上的。每个 LED 可以根据你希望其亮灭而进一步细分为设置或清除。因此，所示的地址只是简单地打开 LED。请注意，在这种方案下不需要数据；开或关的动作已嵌入地址中。一旦系统接收到消息 `/led/panel/set`，它就知道要打开 LED。同样，消息 `/led/panel/clear` 将关闭它。

这说明了“自行构建”地址系统的强大和灵活性，但它确实要求你设计出一个灵活的结构。这个例子在这方面并不好；请注意，它只能打开或关闭面板上的一个 LED，同样，你可能认为它只能控制矩阵中的一个 LED。然而，当你考虑到消息可以携带数据时，情况会更好。`/led/panel/set` 可以携带一个数字，指示要更改面板上的哪个 LED；更进一步，它可以携带两个数字，允许你指定要更改矩阵中的哪一列和哪一行。

你可以用另一种方式实现这个例子，即为每个 LED 设置一个地址，并让数字决定它是打开还是关闭。该系统可能如图 8-3 所示。

```
结构

地址

面板

/panel/led3

led1

led2

led3

led4

数据

数据

数据

数据

1 = 开

1 = 开

1 = 开

1 = 开

0 = 关

0 = 关

0 = 关

0 = 关
```

***图 8-3.** 另一种地址结构*

使用此系统，面板中的每个 LED 都有自己的地址，你可以根据发送的数据将其打开或关闭。选择权在你手中；没有“正确”的方法，尽管你可能希望与现有系统保持一致，这将决定你使用哪种系统。地址的解析方式，即将其分离为各个组成部分的方式，将根据你设计的地址结构类型而变化。

### 数据

那么，当你将数据加入其中时会发生什么？在最后一个例子中，我只是悄悄地引入了数据，但实际上还有更多内容。每条消息只能携带一种类型的数据，但可以携带该数据的多个实例。

例如，一条消息通常可以携带一个浮点数，但它可以携带多个。准确地说，这个数字是一个 32 位大端序 IEEE 754 浮点数。其结构如图 8-4 所示。

```
**位位置**

31 30

23 22

S

指数 (E)

尾数 (M)

**字段**

**符号位**

-2.456 E13 = -24560000000000
```

***图 8-4.** 浮点数的结构*

我不想过多讨论这个结构，因为大多数时候你无需关心它，但它很好地说明了为什么你不能简单地在终端中查看数据。这四个位包含三个不同的字段——一个表示正负的符号位，一个指数或 10 的幂，以及一个尾数或数字的详细信息。请注意，只有 23 位来表示尾数限制了你可以显示的小数位数，而且由于这是一个二进制分数，它无论如何都只是许多值的近似值。这几乎是所有计算机处理大数的方式。

表 8-1 显示了 OSC 消息中可以携带的五种基本数据类型。数据指示符以逗号开头，后跟一个文本字母，然后是数据。除了字符串类型之外，除非你的程序做出特殊规定来转换它们，否则很难将这些数字视为数据。

***表 8-1.** 基本 OSC 数据类型*

| 类型标签 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `i` | `int32` | 32 位大端序二进制补码整数 |
| `t` | `OSC-timetag` | 64 位大端序定点时间标签 |
| `f` | `float32` | 32 位大端序 IEEE 754 浮点数 |
| `s` | `OSC-string` | 由非空 ASCII 字符序列后跟一个空字符组成 |
| `b` | `OSC-blob` | 一个 `int32` 大小的计数，后跟相应数量的 8 位字节的任意二进制数据。 |

你可能会觉得时间标签有点奇怪，但它遵循的是互联网 NTP 格式。前 32 位表示自 1900 年午夜以来的秒数，接下来的 32 位指定秒的小数部分，精度约为 200 皮秒。有一个特殊值，即 63 个零后跟一个一，表示立即执行。

这些并不是唯一可用的数据类型。正如我所提到的，这是一个开放标准，因此你可以自由定义自己的类型。然而，当你偏离标准类型时，就存在其他应用程序无法理解的风险。OSC 标准提供了一些替代数据标签，如果它们符合你的需求，你应该在非标准数据类型中使用它们，如表 8-2 所示。

***表 8-2.** 非标准 OSC 数据类型*

| 类型标签 | 描述 |
| :--- | :--- |
| `h` | 64 位大端二进制补码整数 |
| `d` | 64 位（“双精度”）IEEE 754 浮点数 |
| `S` | 表示为 OSC 字符串的替代类型（例如，用于区分“符号”和“字符串”的系统） |
| `c` | 以 32 位形式发送的 ASCII 字符 |
| `r` | 32 位 RGBA 颜色 |
| `m` | 4 字节 MIDI 消息；从最高有效字节到最低有效字节依次为端口 ID、状态字节、数据 1 和数据 2 |
| `T` | 真；参数数据中不分配字节 |
| `F` | 假；参数数据中不分配字节 |
| `N` | 空；参数数据中不分配字节 |
| `I` | 无穷；参数数据中不分配字节 |
| `[` | 表示数组的开始；后续标签对应数组中的数据，直到遇到右括号 |
| `]` | 表示数组的结束 |

大多数时候你会使用浮点或整数类型的数据，但此表展示了标准中包含的丰富性。

## 发送消息

你已经了解了消息的基本组成部分，即地址和数据，现在你需要了解如何将这些内容封装起来形成一条实际的消息。整个消息的长度必须是 4 字节的倍数；实际上，消息的每个部分（地址、数据标签和数据）都必须是 4 字节的倍数。

# OSC消息传输与封装

## OSC消息结构与填充

这并非自然发生，因此在某些情况下，消息的这三个部分需要填充以达到正确的长度。这是通过所谓的空字节（即所有位都设置为零的字节）来完成的。数据类型标签始终是两个字节——一个逗号和一个字母——因此要填充它们，你始终需要在其后跟两个空字节。浮点数和整数数据类型已经是 4 字节长，因此无需填充，但 blob 和字符串数据类型可能需要填充。地址通常需要填充，因为它是一个以空字节结尾的任意字母序列，所以如果其长度不是 4 的倍数，则需要在表示地址大小的空字节之后额外添加一到三个空字节。

起初这可能会令人困惑，但图 8-5 应该能让事情变得清晰。

**OSC消息结构示例**

```
发送的字节
0x2F
0x61
0x2F
0x34
0x00
0x00
0x00
0x00
0x2C
0x69
0x00
0x00
0x00
0x00
0x00
0x80

含义
数据
地址
/
a
/
4
空
空
空
空
,
i
空
空
值
值
值
值
终止符
终止符
地址字符串
填充
变量类型
二进制值
填充
字符串
0x00000080 或 128
```
*图 8-5. 带填充的 OSC 消息*

你可以在顶部一行以十六进制格式的方框中看到消息的实际字节，并在底部一行看到这些字节的含义。请注意，一个空字节可以表示三种不同的含义——字符串的终止符、使消息段成为 4 字节倍数的填充，或者数值中的零。整数值只是一个直接的二进制补码数，图 8-5 显示了一个值为 128 的示例。

因此，消息已经打包好，可以准备通过网络发送了。然而，有多种方法可以实现这一点，并且所有这些方法都需要将此消息封装在另一个包中才能发送。

## SLIP 协议

通过串行线路发送网络消息的一种方法是使用 `SLIP`（串行线路互联网协议）协议。这很好，因为 `Arduino` 具有内置的串行接口，因此无需添加额外的硬件。

此外，许多你想要与之交互的软件系统中都内置了网络 `SLIP` 接收器。

从表面上看，`SLIP` 协议非常简单。消息以十六进制数 `0xC0` 开头和结尾，并且要封装一条 `OSC` 消息，你只需将这些值添加到开头和结尾，如图 8-6 所示。

**封装在 SLIP 包装器中的 OSC 消息示例**

```
发送的字节
0xC0
0x2F
0x61
0x2F
0x34
0x00
0x00
0x00
0x00
0x2C
0x69
0x00
0x00
0x00
0x00
0x00
0x80
0xC0

含义
值
地址
/
a
/
4
空
空
空
空
,
i
空
空
值
值
值
值
终止符
终止符
地址字符串
填充
变量类型
二进制值
填充
字符串
0x00000080 或 128
```
*图 8-6. 封装在 SLIP 包装器中的 OSC 消息*

你可能会认为这相当简单，直到你意识到一件事——为了使这正常工作，消息中不能包含十六进制数 `0xC0`。对于地址字符串来说，情况并非如此，因为这个数字是一个非打印字符；然而，你可能会在整数或浮点数内部找到这个字节。当这种情况发生时，`SLIP` 接收器软件会将该值视为 `SLIP` 消息已结束的信号，并传递该消息，此时消息已损坏，无法正常工作。

为了解决这个问题，在消息被标记 `SLIP` 包装器之前，会对其进行搜索，看是否包含值 `0xC0`。如果包含，则该字节会被替换为字节 `0xDB` 和 `0xDC`。但这又产生了另一个问题——如果实际消息包含字节 `0xDB` 后跟字节 `0xDC` 怎么办？我们不想将其与我们的替换混淆。解决方法是，如果我们在数据中看到 `0xDB`，那么它后面会跟一个额外的 `0xDD`。这样就解决了问题，不会再出现混淆。因此，经过修改的 `OSC` 消息的 `SLIP` 包装器可以如图 8-7 所示。

**SLIP 协议中的特殊字节处理示例**

```
混淆 - 提前结束
发送的字节: 0xC0 ... 0xC0 0xC0 (地址/头部/数据/尾部)
表示：两个字节表示 0xC0

发送 0xC0 作为值一部分的 SLIP OSC 消息
发送的字节: 0xC0 ... 0xDB 0xDC 0xC0 (地址/头部/数据/尾部)
表示：两个字节表示 0xDB

发送 0xDB 作为值一部分的 SLIP OSC 消息
发送的字节: 0xC0 ... 0xDB 0xDD 0xC0 (地址/头部/数据/尾部)
```
*图 8-7. 对 OSC 消息的 SLIP 修改*

当然，`SLIP` 接收器在传递 `OSC` 消息之前必须解开这个结。幸运的是，大多数情况下，你可以通过使用库来避免在自己的代码中实现 `SLIP` 协议。

## UDP 协议

下一步是通过有线以太网插座使用“真正的”互联网协议，但在我看来，你从中获益甚微，因为你的 `Arduino` 仍然通过电线连接到你的计算机或 `OSC` 设备。是的，它是以太网线，而不是串行（USB）线，但它仍然是一根电线。因此，下一步能给你带来优势的是通过 WiFi 传递 `OSC` 消息。为此，你需要为你的 `Arduino` 连接一个 WiFi 扩展板。我使用的扩展板是官方的 `Arduino` 扩展板，尽管还有其他一些不错的扩展板。

要通过以太网或 WiFi 发送消息，你需要使用另一种协议。标准的网络协议是 `TCP`。这涉及将你要发送的内容拆分成独立的数据包，然后逐个发送这些数据包，并在接收端重新组装它们。互联网的一个特性是数据包并不总是按照你发送的顺序到达。`TCP` 的部分工作就是按正确顺序组装带有时间戳的数据包。然而，如果你要发送的消息很短，它永远不会被拆分成独立的数据包，因此你可以使用一种更简单、因而也更快版本的 `TCP`，称为 `UDP`（用户数据报协议）。

`UDP` 用于流媒体应用，例如 `IPTV` 和 `IP` 语音（`VoIP`），以及在线多人游戏。它是一种“发送即忘”的协议，因此你永远无法知道消息是否真的送达。它可能在途中丢失。然而，其轻量级的特性使其非常适合像 `Arduino` 这样的嵌入式系统。通过省去数据包接收端确认到达、以及发送端在特定时间内未收到确认时重新传输数据包的需求，该协议的内存占用以及使用所需的时间都被最小化。

“数据报”这个名称最早在 20 世纪 70 年代初使用，由“数据”（data）和“电报”（telegram）两个词拼接而成，在此上下文中，它指的就是我们的 `OSC` 消息。你不太可能需要用自己的代码将 `OSC` 消息实际封装到 `UDP` 数据包中；这种事情可以放心地交给库来处理。不过，如果你对此感到好奇，图 8-8 展示了数据包的头部。

**UDP 数据包头部结构**

```
字节 0-3: 源端口 | 目标端口
字节 4-7: 长度 | 校验和
```
*图 8-8. UDP 数据包头部*

它只有八个字节，包含两个端口、数据包长度和一个校验和。接收端根据数据计算出一个校验和，如果与头部接收到的校验和匹配，则认为数据是有效的。

## OSC 包

最后，在这个理论部分，我们需要考虑 `OSC` 包，因为到目前为止我们只考虑了 `OSC` 消息。一个 `OSC` 包是零个或多个消息的集合。它以 `OSC` 字符串 `"#bundle"` 开头，后跟一个 `OSC` 时间标签。然后，如果有的话，后面跟着 `OSC` 包元素。

一个包元素由一个四字节的长度整数组成，后跟一个 `OSC` 消息或另一个 `OSC` 包。没错，一个包可以包含另一个包，那个包又可以包含另一个包，如此循环，直至无穷。当然，在实践中，这种层层嵌套的包总会有个尽头。

表 8-3 展示了包的一部分。它显示了前两个元素，并且可能包含更多元素。

*表 8-3. OSC 包的起始部分*

| 数据 | 大小 | 用途 |
|---|---|---|
| `OSC` 字符串 `"#bundle"` | 8 字节 | 将此数据标识为一个包 |
| `OSC` 时间标签 | 8 字节 | 适用于整个包的时间标签 |
| 第一个包元素的大小 | `int32` = 4 字节 | 第一个包元素 |
| 第一个包元素的内容 | 所需字节数 | 第二个包元素 |
| 第二个包元素的大小 | `int32` = 4 字节 | 第二个包元素 |
| 第二个包元素的内容 | 所需字节数 | 等等 |
| 额外的包元素 | | |

在可能的情况下，应优先使用消息而非包。然而，包确实具有时间戳属性，这意味着你可以精确指定消息应在何时执行。如果你愿意，甚至可以指定某件事在明年执行。

现在我们已经介绍了 `OSC` 的基本理论，是时候通过一些实际示例和项目将所有这些付诸实践了。

## 实践中的 OSC

最好的入门方法是，从 [`github.com/CNMAT/OSC`](https://github.com/CNMAT/OSC) 下载适用于 `Arduino` 的 Berkeley `OSC` 库。解压 `ZIP` 文件，将文件夹重命名为 `OSC`，放入 `Arduino` 的库文件夹中，然后重启 `IDE`。你将首先使用 `SLIP` 串行接口在 `Arduino` 上发送和接收 `OSC` 消息，因此需要准备好 `Arduino` 的硬件。

我为此第一个示例使用的示例需要 `Arduino` 配备一些开关、一些 `LED` 和一些电位器。如果你一直在跟随本书中的所有示例，那么你需要使用的设置如图 4-6（第 4 章）所示。请注意，该设置仅在模拟输入上有一个电位器，而在接下来的示例中，你可以在每个输入上都接一个电位器——总共六个。

**链接的另一端**

# PD和MAX/MSP与Arduino的通信

你必须有东西连接到另一端，而最有用的可能是一个在你的电脑或笔记本电脑上运行的应用程序。这里有很多应用程序可供选择。我选择了该领域中最流行的两个应用程序——PD（Pure Data）和 MAX/MSP。它们实际上是两种非常相似的用于生成和处理声音的编程语言。PD 是免费的，而 MAX/MSP 是一个商业程序，绝对不是免费的。它们有共同的起源，并且功能大致相似。它们都是所谓的图形化编程语言的例子，在这种语言中，生成程序是通过定义或选择功能块并用图形化互连“将它们连接起来”来完成的。大多数音乐家都使用过这两种程序中的一种。

我将首先向你展示如何使用 PD，然后再介绍 MAX/MSP。因此，如果你还没有下载，请从 [`puredata.info/downloads`](http://puredata.info/downloads) 下载 PD 扩展包，并尝试使用其附带的示例，以了解如何操作它。如果你使用的是 MAX/MSP，请不要跳过前面的内容，否则你会错过与这两种语言都相关的工作信息。

## 使用 PD

当你的 Arduino 通过 USB 线连接到电脑时，你实际上就有了一个串行端口。当 Arduino IDE 想要对 Arduino 进行编程时，它会将串行端口切换到 IDE 中，进行编程，然后释放它。如果你想查看 Arduino 的输出，点击串行监视器图标会再次将 USB/串行端口切换到 Arduino 的串行窗口。然而，它只有在 USB/串行端口未被其他应用程序使用时才能执行这两项操作。如果它正在被使用，电脑的操作系统将阻止其连接。如果 PD 或 MAX/MSP 连接到 Arduino 以读取其消息，那么 IDE 就无法访问它，因此你必须在软件中进行一些协调，才能处理或开发与 OSC 消息通信的 Arduino 应用程序。这种情况如图 8-9 所示。

![](img/index-238_1.jpg)
![](img/index-238_2.jpg)
![](img/index-238_3.jpg)
![](img/index-238_4.jpg)
![](img/index-238_5.jpg)

电脑 Arduino IDE **USB 线** **切换中** **只有一个应用程序能占用端口** 串行 AREF GND RESET 3V3 5V Gnd ARDUINO Gnd Vin A0 PD / MAX A1 A2 A3 TX 1 A4 RX 0 A5 Arduino
***图 8-9.** 切换串行端口*

### 串行端口的使用与切换

你需要做的是，将串行端口连接到 PD 或 MAX/MSP 以测试 Arduino 代码，但在尝试将新程序上传到 Arduino 之前，先断开连接。将串行端口连接到 PD 很容易；你只需双击 SLIP 块即可。然而，让语言释放并断开串行端口的方法是尝试连接到一个不存在的设备。对于 PD，这可以通过基本的 `o.io.slipserial.pd` 窗口完成。这两种语言都有两种模式：编辑模式和运行模式。

如果在运行模式下点击 `o.io.slipserial.pd` 对象，将会打开 `o.io.slipserial.pd` 窗口。随后，点击该窗口中的设备名称对象会断开与 Arduino 的连接，而点击主窗口中的设备名称对象则会连接 Arduino。如图 8-10 所示，由于这是一种图形化编程语言，该图也相当于程序清单。在 PD 和 MAX 领域中，这种程序被称为 `patch`。

![](img/index-239_1.jpg)
![](img/index-239_2.png)
![](img/index-239_3.jpg)
![](img/index-239_4.jpg)
![](img/index-239_5.jpg)
![](img/index-239_6.jpg)
![](img/index-239_7.jpg)

应用 应用 应用 应用 应用 应用 应用 应用 应用 应用 应用 应用 应用 应用 应用 应用 **点击此处** **连接** **Arduino** **点击此处** **打开** **o.io.slipserial** **窗口** **点击此处** **断开** **Arduino**
***图 8-10.** 程序清单以及如何在 PD 中连接和断开 Arduino*

### PD程序的构建与连接

如果你不想在屏幕上自行构建，也可以从本书网站下载该文件（或称 patch）。你唯一需要修改的是设备名称框中的名称，将其改为你系统上正在使用的端口名称。为此，请从“编辑”菜单中将 PD 切换到编辑模式。在我的系统上，这个名称是 `/dev/tty.usbmodem1451`，如 Arduino 的 IDE 工具 ➤ 串口菜单所示。在你的系统上，这个名称会有所不同。

### 数据路径解释

请注意，来自 slipserial 盒的传入数据会经过一个 unpackOSC 盒，然后由 routeOSC 盒将其分类到两个子地址中：一个用于模拟地址范围的 `/a`，另一个用于数字地址的 `/d`。这些数据随后会被进一步细分，以识别发送它们的特定设备编号。因此，当 Arduino 上的电位器 3 发生变化时，它发送的地址是 `/a/3`；而当开关 3 发生变化时，发送的地址将是 `/d/3`。换句话说，设备编号位于设备类型的子地址中。

在输出端，LED 盒会发送一个特定地址，例如 `/led/3`，并附带数据 0 或 1，具体取决于 `bang` 盒（即你点击的那个盒子）的状态。所有消息在发送给 slipserial 驱动程序之前，都会通过一个 `packOSC` 盒进行打包。

设置好 PD 程序后，你需要对 Arduino 进行编程，使其能够发送和接收 OSC 消息。

对于此示例，请上传代码清单 8-1 中的代码。

### 代码清单 8-1. 用于 Serial_Give_Get 的 Arduino 代码

```cpp
/*

OSC 串行发送与接收 - Mike Cook

发送并接收 OSC 消息

用于 PD 或 Max。请参见 rxMessage() 函数中的

一行代码，以切换适用于 PD 或 Max 的版本

*/

#include <OSCBundle.h>

#include <OSCBoards.h>

#include <OSCMessage.h>

// I/O 引脚映射

byte inPins[] = {12, 10, 8, 6, 4, 2}; #A
byte outPins[] = {13, 11, 9, 7, 5, 3}; #A
byte numberOfPots = 4; #A

#ifdef BOARD_HAS_USB_SERIAL
#include <SLIPEncodedUSBSerial.h>
SLIPEncodedUSBSerial SLIPSerial( thisBoardsSerialUSB );
#else
#include <SLIPEncodedSerial.h>
SLIPEncodedSerial SLIPSerial(Serial);
#endif

void setup() {
  for(int i=0; i<6; i++){
    pinMode(inPins[i], INPUT_PULLUP);
    pinMode(outPins[i], OUTPUT);
    digitalWrite(outPins[i],LOW);
  }
  SLIPSerial.begin(38400); // 设置为你的平台能稳定运行的最高速率
  #if ARDUINO >= 100
  while(!Serial)
    ; // Leonardo 需要建立 USB 设备
  #endif
}

void loop(){
  // sendAutoMessage(); // 模拟模拟信号 #B
  checkAnalogue(); // 检查真实模拟端口
  if(SLIPSerial.available() > 0) rxMessage();
  checkDigital();
  delay(10);
}

void checkDigital(){ #C
  static boolean lastSwitchState [6];
  char messageDigital[] ="/d/3";
  boolean currentSwitchState;
  for(int i = 0; i<6; i++){
    currentSwitchState = digitalRead(inPins[i]);
    if( currentSwitchState != lastSwitchState[i]){
      lastSwitchState[i] = currentSwitchState;
      messageDigital[3] = char( i | 0x30);
      OSCMessage mssageD(messageDigital);
      mssageD.add((int32_t)currentSwitchState & 1);
      SLIPSerial.beginPacket();
      mssageD.send(SLIPSerial); // 将字节发送到 SLIP 流
      SLIPSerial.endPacket(); // 标记 OSC 数据包结束
      mssageD.empty(); // 释放消息占用的空间
    }
  }
}
```

void `checkAnalogue()` { #D
  static int lastAnalogueValue [6];
  char messageAnalog[] = "/a/5";
  int currentAnalogueReading;
  for(int i=0; i<numberOfPots; i++){
    currentAnalogueReading = `analogRead(i)`;
    if(`abs(currentAnalogueReading - lastAnalogueValue[i])` > 2){
      lastAnalogueValue[i] = currentAnalogueReading;
      messageAnalog[3] = `char(i + 0x30)`;
      OSCMessage msg(messageAnalog);
      msg.add((int32_t)currentAnalogueReading);
      // 现在发送消息
      SLIPSerial.beginPacket();
      msg.send(SLIPSerial); // 将字节发送到 SLIP 流
      SLIPSerial.endPacket(); // 标记 OSC 数据包结束
      msg.empty(); // 释放消息占用的空间
    }
  }
}

void `sendAutoMessage()`(){
  static int count = 10, ch =0;
  char messageAnalog[] = "/a/5";
  count +=10;
  if(count> 1023) count = 0;
  ch++;
  if(ch>6) ch=0;
  messageAnalog[3] = `char(ch + 0x30)`;
  OSCMessage msg(messageAnalog);
  msg.add((int32_t)count);
  // 现在发送消息
  SLIPSerial.beginPacket();
  msg.send(SLIPSerial); // 将字节发送到 SLIP 流
  SLIPSerial.endPacket(); // 标记 OSC 数据包结束
  msg.empty(); // 释放消息占用的空间
}

void `rxMessage()`(){
  // Max 使用 OSCBundle，PD 使用 OSCMessage
  OSCMessage messageIN; // 为 MAX 注释掉此行 #E
  // OSCBundle messageIN; // 为 MAX 取消注释此行
  int sizeb =0;
  while(!`SLIPSerial.endofPacket()` ) {
    if( (sizeb =`SLIPSerial.available()`) > 0)
    {
      while(sizeb--){
        messageIN.fill(`SLIPSerial.read()`);
      }
    }
  }
}

if(!messageIN.hasError()) { // 无错误
    messageIN.route("/led", LEDcontrol); #F
    messageIN.dispatch("/w", Awink); #G
  }
}

void `LEDcontrol`(OSCMessage &msg, int matched){
  boolean state = LOW;
  char whatLED[] = {'/','1',0};
  for(int i=0; i<6;i++){
    whatLED[1] = `char(i | 0x30)`;
    if(`msg.match(whatLED,matched)`){
      state = LOW;
      if(msg.getInt(0) > 0) state = HIGH;
      `digitalWrite(outPins[i],state)`;
    }
  }
}

void `Awink`(OSCMessage &msg) {
  for(int i=0; i<8; i++){
    `wink(300,0)`;
  }
}

void `wink`(int del,byte pin){
  `digitalWrite(outPins[pin],HIGH)`;
  delay(del);
  `digitalWrite(outPins[pin],LOW)`;
  delay(del);
}

#A 修改这些值以匹配你的 Arduino 使用的引脚
#B 取消注释以自动发送变化的模拟数值
#C 如果开关状态发生变化，则发送开关消息
#D 如果电位器值发生变化，则发送模拟值
#E Max 使用 bundles，PD 使用 messages
#F 接收打开 LED 的消息
#G 接收闪烁 LED 的消息

这段代码的工作原理是：每当在 PD 中点击某个 LED 盒时，它就会从 PD 接收一条消息。这条消息的地址是 `/LED/n`，其中 n 是 0 到 5 之间的数字。伴随消息的数据是一个整数变量，其值为 0 或 1，具体取决于 PD 页面上该 LED 盒的值。连续点击该值会切换，从而切换连接到 Arduino 的 LED 状态。此外，还可以发送地址为 `/w` 的消息，该消息会触发 Arduino 将第一个 LED 闪烁八次。

在发送端，Arduino 会监控电位器和数字开关，并在任何状态发生变化时发送一条 OSC 消息。这些变化随后被 PD 接收，并显示为数字输入的方框或电位器值的滑块图形。所有值均作为整数变量从 PD 发送。

![](img/index-243_1.png)

## 使用 MAX

几乎完全相同的设置也可以用于 MAX。唯一需要更改的是 `rxMessage` 函数中的第一行，以使用 bundles，因为虽然 MAX 可以接收 OSC 消息，但让它发送 bundles 会容易得多。

MAX 是一款商业应用程序。有多种选项可供选择，包括功能齐全的 30 天免费试用版。

你可以按年购买许可，或者享受学生折扣；相关选项列在公司网站上：[`cycling74.com/products/max/`](http://cycling74.com/products/max/)。虽然其基本功能与 PD 类似，但用户界面要精致得多。它采用彩色设计，对用户友好。主要增强功能之一是对模块间的连接进行基本布线，从而使窗口布局更加整洁。从图 8-11 所示的 MAX 版 `OSC_Serial_Give_Get` 代码中可以看到这一点。

**图 8-11.** MAX 版 OSC_Serial_Give_Get

请注意窗口变得多么整洁，因为你可以对布线连接方式有一定控制。不过，组件与 PD 版本几乎相同。主要区别在于 `slipserial` 模块使用的参数，以及无需 `packOSC` 模块。有一个“端口”菜单，列出了计算机能识别的所有串口。Arduino 的端口被列为 `c`，因此定义端口的参数只需输入 `c`，而不必像在 PD 中那样输入完整名称。它的工作方式完全相同，控制 LED，并反映 Arduino 上的开关和电位器。同样，如果你不想手动输入，可以从本书网站下载这个文件或补丁。

MAX 在信号处理和视频处理方面还有其他扩展。虽然 PD 在这方面也有一定能力，但它是一个自愿参与的开源项目，因此有时会落后于付费产品所能实现的功能。尽管 PD 能与 MAX 一较高下，但毫无疑问，MAX 是市场领导者，也是专业和业余音乐人最常用的声音生成应用之一。该领域的另一款重要应用是 Ableton Live（[`www.ableton.com/`](https://www.ableton.com/)），它有一个可以在其内部运行的 MAX 版本。请注意，MAX 在发送数据时使用 OSC 包，因此记得修改前面清单 8-1 中提到的那行代码。

## OSC 特雷门琴

虽然开关 LED 和读取电位器是介绍系统功能的好方法，但这是一本关于音频的书，所以让我们看看如何通过 OSC 发出声音。回到第 [5 章](http://dx.doi.org/10.1007/978-1-4842-1721-4_5)，我向你展示了如何制作一个 MIDI 特雷门琴。这有点像是 MIDI 的权宜之计，而 MIDI 本质上是一个基于离散音符的系统。它根据两个距离传感器产生连续滑动的音符。现在，我想向你展示如何利用同样的硬件，让 Arduino 向 PD 发送 OSC 消息，以便 PD 本身能生成声音。

你需要做的第一件事是编写一些 Arduino 代码，将距离传感器的数据转换为 OSC 消息。然后，你需要制作一个 PD 程序来接收这些消息并将其转换为声音。清单 8-2 中的代码是我在 Arduino 上使用的。

**清单 8-2.** OSC 特雷门琴 Arduino 代码

```c
/*

OSC 特雷门琴 - Mike Cook

控制 PD 特雷门琴补丁

*/

#include <OSCBundle.h>

#include <OSCBoards.h>

#include <OSCMessage.h>

int lastAnalogueValue[2];

float lastValueSent[2];
```

```
float changeThreshold[] = { 0.2, 0.8 };

#ifdef BOARD_HAS_USB_SERIAL

#include <SLIPEncodedUSBSerial.h>

SLIPEncodedUSBSerial SLIPSerial( thisBoardsSerialUSB );

#else

#include <SLIPEncodedSerial.h>

SLIPEncodedSerial SLIPSerial(Serial);

#endif

void setup() {

analogReference(EXTERNAL);

SLIPSerial.begin(38400); #A

#if ARDUINO >= 100

while(!Serial)

; //Leonardo 要求建立 USB 设备

#endif

}

void loop(){

checkAnalogue(); // 查看模拟端口 0 和 1

delay(30); // 限制变化速率

}

void checkAnalogue(){

char messageAnalog[] ="/a/0";

int currentAnalogueReading;

float value_to_send;

for(int i=0; i<2; i++){

currentAnalogueReading = 1027 - analogRead(i); #B

currentAnalogueReading = 1027 - analogRead(i); #B

lastAnalogueValue[i] = currentAnalogueReading;

messageAnalog[3] = char(i + 0x30);

OSCMessage msg(messageAnalog);

if(i == 0){ // 右手频率的条件判断

value_to_send = mapfloat((float) currentAnalogueReading, 0.0, 1023.0, 100.0, 2000.0);

}

else { // 左手幅度的条件判断

if(lastAnalogueValue[0] < 870 && lastAnalogueValue[1] < 870){

value_to_send = mapfloat((float) currentAnalogueReading, 0.0, 870.0, 100.0, 0.0);

}

else {

value_to_send = 0.0;

}

}

msg.add((float)value_to_send);

// 现在发送消息

if( abs(value_to_send - lastValueSent[i]) > changeThreshold[i] || ( lastValueSent[1]

!=0.0 && value_to_send == 0.0 ) ) {

SLIPSerial.beginPacket();

msg.send(SLIPSerial); #C

SLIPSerial.endPacket(); #D

msg.empty(); // 释放消息占用的空间

lastValueSent[i] = value_to_send;

}

// }

}

}

float mapfloat(float x, float in_min, float in_max, float out_min, float out_max)

{

return (x - in_min) * (out_max - out_min) / (in_max - in_min) + out_min;

}
```

`#A` 如果需要更改 PD 补丁以匹配，请将此值设置为你的平台能够稳定运行的最高值。

`#B` 反转读数的意义

`#C` 将字节发送到 SLIP 流

`#D` 标记 OSC 数据包的结束

![](img/index-246_1.png)

这段代码相当直接，只是简单地发送左右传感器的浮点数值。它包含了你在其他 OSC 发送程序中见过的所有元素。传感器信息通过地址 `/a/0` 和 `/a/1` 以浮点数据的形式发送。具体如何利用这些信息，就交给 PD 来处理了。

我们希望 PD 补丁能够接收来自距离传感器的两个数值，并用其中一个控制声音的音高，另一个控制其振幅。这很容易实现，但并非像你最初想象的那么简单。首先，`PD` 必须创建一个在特定时间点与声音大小相匹配的波形样本，然后该样本需要乘以振幅数值，并将结果送入 `DAC`（数模转换器）。这种方法将在后续章节中更详细地介绍，所以如果你现在觉得这听起来太复杂，不必担心。完整的 PD 补丁如图 8-12 所示，它包含了一些用于提供反馈的元素。首先，有两个滑块指示器显示传感器给出的数值；其次，有一个打印模块，以便你查看频率传感器的结果。

***图 8-12.** OSC 特雷门琴 PD 补丁*

![](img/index-247_1.png)

该补丁的声音生成部分如图 8-13 所示。你不能直接将两路数据流送入声音发生器（虽然可以，但结果会非常不理想）。这是因为人耳对声音的不连续性和突变非常敏感，所以数据需要先进行平滑处理。这是通过 `line~` 模块完成的，它会在前一个数据和发送给它的新数据之间生成一个线性斜坡。`PD` 中模块名称末尾的 `~` 表示它是一个对波形进行操作的函数，你会看到一些名称后带有波浪号的模块。`line~` 模块接收一个包含两个值的列表。第一个值是数据值，第二个值是达到该值所需的时间（以毫秒为单位）。当对这个斜坡函数应用时，你将使用每个值来控制声音的频率和振幅。

来自 `Arduino` 的 `OSC` 输入

除以 100 以

创建一个列表

获得正确的缩放比例

50 定义了斜坡的速度

传递给 `line~`

生成一个

创建一个列表

音频斜坡

传递给 `line~`

以平滑过渡

生成一个

音频斜坡

以平滑过渡

振荡器用于

生成正弦波

将正弦波

乘以振幅值

数模转换

将样本转换为声音

左右声道接收相同的数据

***图 8-13.** OSC 特雷门琴 PD 补丁的声音生成部分*

`pack` 模块根据两个值生成一个列表——第一个值初始为零，但会被来自 `OSC` 消息的数字流替换。第二个值 50 是固定的，并附加到每个列表上，它决定了斜坡时间。`line~` 模块的输出被送入振荡器，以控制声音波形的频率。然后，使用 `*~` 模块将其与音量数据相乘，以控制波形的振幅。最后，`DAC` 将其转换为模拟信号，可以直接发送到计算机的扬声器。请注意，`DAC` 有两个输入——一个用于左声道，另一个用于右声道。波形被发送到这两个输入，以产生单声道声音输出。

## OSC 无线化

到目前为止，`Arduino` 一直通过 `MIDI` 线或 `USB` 连接与计算机相连。你可以通过以太网连接传输 `OSC` 消息，但这仍然是有线的。不过，你可以通过在 `Arduino` 上使用 `WiFi` 扩展板来摆脱线缆的束缚。我在本章前面部分讨论过将 `OSC` 消息打包成 `UDP` 格式，现在让我们看看如何在实际中实现这一点。

![](img/index-248_1.jpg)

市面上有少数几家供应商为 `Arduino` 提供 `WiFi` 扩展板，但我使用的是来自 [`arduino.cc/en/Main/ArduinoWiFiShield`](http://arduino.cc/en/Main/ArduinoWiFiShield) 的官方 `Arduino` 扩展板。它需要连接到网络，并从 `DNS` 服务器获取一个 `IP` 地址，然后同一网络上的其他设备才能与它通信。因此，为了使用带有 `WiFi OSC` 消息的 `Arduino`，你需要另一个设备能够发送和接收这些消息。在智能手机或平板电脑上执行此操作且适用于所有平台的最流行设备之一是来自 Hexler 的 `Touch OS[C (http://hexler.net/software/touchosc)](http://hexler.net/software/touchosc)`。虽然需要付费，但不到 5 美元的价格足够便宜。你可以轻松生成自己的自定义布局，并精确分配它发送的 `OSC` 消息。因此，这就是我将在本章这一部分使用的内容。

### Touch OSC

`Touch OSC` 允许你使用多个屏幕布局。对于第一个示例，我选择了该应用程序附带的一个名为“simple”的示例屏幕。它有四个屏幕布局；每个布局通过屏幕顶部的一个浅色标签进行选择。`OSC` 消息地址以屏幕编号开头，然后是控件地址。控件地址的形式为控件名称后跟一个数字。图 8-14 显示了“simple”布局的第一个屏幕的控件和地址。我将使用推子 1 到 3 来控制一个 `RGB LED`，推子 4 用于控制一个白色 `LED`。推子 5 将反映 `Arduino` 上电位器的设置，并会随着 `Arduino` 电位器的移动而实时移动。所有推子都发送一个介于 0 和 1.0 之间的浮点数。最后，拨动开关将覆盖推子对 `LED` 的控制。

***图 8-14.** Touch OSC 屏幕和地址*

作为额外内容，我还将向你展示如何读取屏幕 3 的数据。该屏幕有一个大型 `X-Y` 触摸板，它不控制 `Arduino` 上的任何东西，但会在你调整触摸板时简单地打印出一系列读数。

### Arduino 代码

# Arduino WiFi编程与LED控制

下一步是使用扩展板对Arduino进行编程，使其能够通过WiFi通信。基本上，你需要之前用到的所有OSC消息内容，再加上WiFi代码。作为第一个示例，我将向你展示如何从移动设备控制一些LED。你需要将LED和一个电位器连接到Arduino，如图8-15所示。请注意，我使用了一个共阳极RGB LED，让事情变得更有趣一些。通过控制每个LED的亮度，你可以混合出多种颜色。电位器用于演示如何将数据从Arduino发送回移动设备，并通过影响推子5上的滑块来显示。

5V

红色

绿色

蓝色

LED

LED

LED

ARDUINO

220R

220R

220R

引脚 3

引脚 5

引脚 6

引脚 9

+5V

1K

白色

LED

A0

10K

Gnd

**图8-15.** WiFi测试电路

请注意，LED的供电方式有多种。白色LED采用电流源供电，即供电电流从Arduino引脚流出，经过LED。这是Arduino世界中最常用的方式。然而，在更广泛的领域中，最常用的方式是电流沉。这用于共阳极RGB LED，电流来自5V电源，通过Arduino引脚流向地。这两种方法的区别在于，使用电流源时，你必须写入逻辑高电平来点亮LED；而使用电流沉时，你必须向引脚写入逻辑低电平。

本例的Arduino代码如代码清单8-3所示。

## 代码清单8-3. Arduino UDP_OSC测试代码

```cpp
/*

Wi-Fi UDP 发送和接收 OSC

Mike Cook 2014 年 1 月

此草图将使用 WiFi 扩展板在 localPort 上等待 OSC UDP 数据包。

用于 "simple.touchosc" 布局的第 1 页和第 3 页

基于 dlf (Metodo2 srl) 的示例

LED 引脚 3、5 和 6 为共阳极 RGB（电流沉），引脚 9 为单个 LED（电流源）

*/

#include <SPI.h>

#include <WiFi.h>

#include <WiFiUdp.h>

#include <OSCBundle.h>

#include <OSCBoards.h>

int status = WL_IDLE_STATUS;

char ssid[] = "your network"; #A

char pass[] = "your password"; #B

IPAddress iPad(192, 168, 1, 102); #C

unsigned int inPort = 8000; #D

unsigned int outPort = 8001; #E

byte leds[] = {3, 3, 5, 6, 9}; // 第一个条目仅为占位

WiFiUDP Udp; // WiFi 处理程序实例

void setup() {

// 初始化串口并等待端口打开：

Serial.begin(9600);

while (!Serial) {

; // 等待串口连接。仅 Leonardo 需要

}

Serial.println(" ");

// 检查扩展板是否存在：

if (WiFi.status() == WL_NO_SHIELD) {

Serial.println("WiFi 扩展板不存在");

// 不要继续：

while(true); // 在此处保持

}

// 尝试连接到 WiFi 网络：

while ( status != WL_CONNECTED) {

Serial.print("正在尝试连接到 SSID: ");

Serial.println(ssid);

// 连接到 WPA/WPA2 网络。如果使用开放或 WEP 网络，请更改此行：

status = WiFi.begin(ssid, pass);

// 等待 10 秒进行连接：

delay(10000);

}

Serial.println("已连接到 WiFi");

printWifiStatus();

Serial.println("\n 正在启动到服务器的连接...");

// 如果获得连接，通过串口报告：

Udp.begin(inPort);

for(int i=1 ; i<5; i++) {

pinMode(leds[i], OUTPUT);

digitalWrite(leds[i],HIGH); #F

}

delay(500); #F

digitalWrite(leds[4],LOW); #F

}

void loop() {

checkAnalogue(); // 检查真实模拟端口

// 如果有可用数据，读取一个数据包

OSCMessage messageIN;

int packetSize = Udp.parsePacket();

if(packetSize)

{

while(packetSize--)

messageIN.fill(Udp.read());

if(!messageIN.hasError())

printMessage(messageIN);

{

messageIN.route("/1", routeScreen1); // 为其他屏幕添加其他路由

messageIN.route("/3", routeScreen3);

}

}

}

void checkAnalogue(){

static int lastAnalogueValue;

int currentAnalogueReading;

currentAnalogueReading = analogRead(0);

if(abs(currentAnalogueReading - lastAnalogueValue) > 2){

lastAnalogueValue = currentAnalogueReading;

OSCMessage msg("/1/fader5");

msg.add((float)currentAnalogueReading / 1023.0);

// 现在将消息发送到 outPort

Udp.beginPacket(iPad,outPort);

msg.send(Udp);

Udp.endPacket();

msg.empty(); // 清空数据包，准备用于新消息

}

}

void printWifiStatus() {

// 打印所连接网络的 SSID：

Serial.print("SSID: ");

Serial.println(WiFi.SSID());

// 打印 WiFi 扩展板的 IP 地址：

IPAddress ip = WiFi.localIP();

Serial.print("IP 地址: ");

Serial.println(ip);

// 打印接收到的信号强度：

long rssi = WiFi.RSSI();

Serial.print("信号强度 (RSSI):");

Serial.print(rssi);

Serial.println(" dBm");

}

// 传入消息

/**

* 路由屏幕 1 - OSC 5 个滑块和 4 个拨动开关

*

* 当地址匹配 "/1" 时调用

* 预期格式：

* /1/toggle(N)

* 以及

* /1/fader(N)

* (N) = 1 到 4

* (value) = 1.0 或 0.0，或滑块可取的 0.0 到 1.0 之间的任意值

*/

void routeScreen1(OSCMessage &msg, int addrOffset ){

// 匹配输入

int match = -1;

for(int i=1; i<5; i++){

if(msg.match(prefixPulsNumOSCAddress("/toggle",i), addrOffset) != 0) match = i;

}

if(match != -1) { // 如果匹配到 /toggle 地址

float data = msg.getFloat(0);

if(match == 4)

if(data == 1.0) analogWrite(leds[match], 255); else analogWrite(leds[match], 0);

else

if(data == 1.0) analogWrite(leds[match], 0); else analogWrite(leds[match], 255);

}

else { // 如果不是拨动开关，则查找滑块

for(int i=1; i<5; i++){ // 不查找滑块 5

if(msg.match(prefixPulsNumOSCAddress("/fader",i), addrOffset) != 0) match = i;

}

if(match != -1) { // 如果匹配到 /fader 地址

float data = msg.getFloat(0);

if(match == 4)

analogWrite(leds[match], data * 255); // 设置亮度

else

analogWrite(leds[match], 255 - (data * 255)); // 设置亮度

}

}

}

/**

* 路由屏幕 3 - XY 触摸板和 4 个拨动开关（不匹配）

*

* 当地址匹配 "/1" 时调用

* 预期格式：

* /3/xy

* (value) = 两个介于 1.0 和 0.0 之间的浮点数

* 结果打印在串口监视器中

*/

void routeScreen3(OSCMessage &msg, int addrOffset ){

char pad[] = "/xy";

if(msg.match(pad, addrOffset) ){

float data = msg.getFloat(0);
```

# Arduino 与 OSC 入门

本章包含两个使用 OSC 的 Arduino 示例。第一个示例是一个简单的 OSC 控制器，用于控制 LED 的亮度。第二个示例是一个 OSC 键盘，你可以用它来演奏音符。

## OSC LED 控制器

在这个第一个示例中，我们构建一个简单的 OSC 控制器，使用触摸滑块来控制扩展板上四个 LED 的亮度。我们还将使用一个拨动开关来切换另外两个 LED 的开/关。

代码必须处理这样一个事实：LED 4 由电流源供电，因此仅需对该 LED 的电平进行反转。使用 OSC 的大部分工作在于生成一个字符串，以匹配所有可能的输入消息。虽然你可以使用固定数组来实现，但如果能在代码中动态生成，效率会高得多。这正是函数 `prefixPulsNumOSCAddress` 的作用；它生成一个字符串，其中包含末尾传入的数字。这使得搜索所有可能的消息并返回匹配编号变得容易。

请注意，Touch OSC 不太使用零作为附加数字，因此为了简化代码，我在 LED 数组中使用了虚拟的第一个元素，它会根据匹配的消息找到要更改的引脚。请注意，这些 LED 并非可以完全自由更改，因为我使用 `analogWrite` 函数来使 LED 渐亮渐暗，而该函数仅适用于某些引脚——即 Arduino 板上引脚编号旁带有 `~` 标记的引脚。

我在 RGB LED 上扣了半个乒乓球来扩散颜色，使其易于观察。

### 电路连接

要进行测试，你需要通过 USB 端口将 Arduino 连接到计算机。这是为了允许反馈消息显示在串口监视器窗口中。请注意，此代码无需 USB 连接即可运行，但这是查看运行情况的简便方法。

**代码清单 8-3. OSC LED 控制器的 Arduino 代码**

```cpp
/*
OSC LED 控制器 - Mike Cook 2014 年 1 月
*/

#include <SPI.h>
#include <WiFi.h>
#include <WiFiUdp.h>
#include <OSCBundle.h>
#include <OSCBoards.h>

const int leds[] = {0, 3, 5, 6, 9, 10}; // 0 是虚拟的，9 和 10 用于开关

int status = WL_IDLE_STATUS;
char ssid[] = "myNetwork"; // 你的网络 SSID（名称）
char pass[] = "*********"; // 你的网络密码（用于 WPA，或用作 WEP 的密钥）
IPAddress iPad(192, 168, 1, 102); // 运行 OSC 的 iPad 或设备的地址

unsigned int inPort = 8000; // 本地监听端口，需与 OSC 的发送端口匹配
unsigned int outPort = 8001; // 本地通信端口，需与 OSC 的接收端口匹配
WiFiUDP Udp; // WiFi 处理器的实例

void setup() {
  pinMode(9, OUTPUT);
  pinMode(10, OUTPUT);
  digitalWrite(9, LOW);
  digitalWrite(10, LOW); // LED 关闭

  //初始化串口并等待端口打开：
  Serial.begin(9600);
  while (!Serial) {
    ; // 等待串口连接。仅 Leonardo 需要
  }
  Serial.println(" ");

  // 检查扩展板是否存在：
  if (WiFi.status() == WL_NO_SHIELD) {
    Serial.println("未检测到 WiFi 扩展板");
    // 不要继续：
    while(true); // 在此处保持
  }

  // 尝试连接到 WiFi 网络：
  while ( status != WL_CONNECTED) {
    Serial.print("尝试连接到 SSID: ");
    Serial.println(ssid);
    // 连接到 WPA/WPA2 网络。如果使用开放或 WEP 网络，请更改此行：
    status = WiFi.begin(ssid, pass);
    // 等待 10 秒进行连接：
    delay(10000);
  }

  Serial.print("连接到 ");
  Serial.println(ssid);
  digitalWrite(9, HIGH); // 显示已连接
  digitalWrite(10, HIGH); // 显示已连接
  Udp.begin(inPort);
}

void loop() {
  OSCMessage msgIN;
  int packetSize = Udp.parsePacket();
  if(packetSize)
  {
    while(packetSize--)
      msgIN.fill(Udp.read());

    if(!msgIN.hasError())
    {
      msgIN.route("/1", routeScreen1);
    }
  }
}

void routeScreen1(OSCMessage &msg, int addrOffset) {
  // 匹配输入
  int match = -1;
  for(int i=1; i<5; i++){
    if(msg.match(prefixPulsNumOSCAddress("/slider",i), addrOffset) != 0) match = i;
  }
  if(match != -1) { // 如果匹配到/slider 地址
    float data = msg.getFloat(0);
    analogWrite(leds[match], data * 255); // 设置亮度
    Serial.print("Slider ");
    Serial.print(match);
    Serial.print(" = ");
    Serial.println(data);
  }
  match = -1;
  for(int i=5; i<7; i++){
    if(msg.match(prefixPulsNumOSCAddress("/toggle",i-4), addrOffset) != 0) match = i;
  }
  if(match != -1) { // 如果匹配到/toggle 地址
    float data = msg.getFloat(0);
    if(data == 1.0) {
      digitalWrite(leds[match], HIGH);
    } else {
      digitalWrite(leds[match], LOW);
    }
  }
}

char * prefixPulsNumOSCAddress( char * prefix, int num){
  static char s[12]; // 用于构造字符串的空间
  int i = 11; // 字符串中的最后一个位置
  int len = 0;
  while(prefix[len] != '\0') len++; // 查找前缀字符数组的长度
  s[i--]= '\0'; // 在末尾添加空字符
  do
  {
    s[i] = "0123456789"[num % 10];
    --i;
    num /= 10;
  }
  while(num && i); // 持续进行直到 num 或 i 降为零
  i++; // 补偿最后的 --i
  for(int j=0; j<len; j++){ // 反向添加前缀字符串
    s[i - len + j] = prefix[j];
  }
  return &s[i-len]; // 返回字符数组并指向第一个字节
}

void printMessage(OSCMessage &msg){
  char address[255];
  int len = msg.getAddress(address, 0);
  for(int i=0; i<len; i++)
    Serial.print(address[i]);
  Serial.print(" 附带数据 ");
  float data = msg.getFloat(0);
  Serial.print(data);
  Serial.println(" ");
}
```

**配置说明：**
*   `#A` - 你的网络 SSID（名称）
*   `#B` - 你的网络密码（用于 WPA，或用作 WEP 的密钥）
*   `#C` - 运行 OSC 的 iPad 的地址
*   `#D` - 需要监听的本地端口，必须与 OSC 的传出端口匹配
*   `#E` - 需要通信的本地端口，必须与 OSC 的传入端口匹配
*   `#F` - 点亮扩展板上的 `L9` 和白色 LED 以显示连接已建立
*   `#G` - 用于根据数字生成地址字符串的函数

**注意：** 由于滑块和拨动开关控制着相同的 LED，最后发送的消息会覆盖之前的任何设置。拨动开关的状态可能与 LED 的状态不匹配，因为 UDP 是一种发送即忘的协议，偶尔会有消息丢失。

## OSC 键盘

由于这是一本关于音频的书，本章的最后一个示例是一个 OSC 键盘。它需要你在 Touch OSC 应用程序上生成一个自定义布局，并使用它向 Arduino 发送 OSC 消息，Arduino 将使用内置的 `tone` 函数来生成音符。在本书接下来的两部分中，我将更详细地讨论如何让 Arduino 生成音频，但现在我只使用简单的 `tone` 函数。

你可以让 Arduino 引脚直接驱动一个小型扬声器或耳机；声音不会很大，但足以进行简单测试。最好的选择是将音频输出馈送到放大器。市面上有很多低成本的扬声器放大器，大多数都由计算机的 USB 端口供电。

你需要一个非常简单的电路，其中包含一个电阻器，用于将 Arduino 引脚的电流限制在安全水平，以及一个电容器，用于防止任何直流电进入扬声器或耳机。该电路如图 8-16 所示。

**图 8-16. Arduino 的音频输出电路**

Arduino 引脚 8 → 100Ω 电阻 → 47μF 电容（正极朝向电阻） → 扬声器/耳机 → `Gnd`

### Touch OSC 屏幕布局

虽然一些示例布局包含键盘以及其他一些元素，但自己制作一个或从其他布局复制粘贴该元素是很容易的。你需要下载免费的 `Touch OSC Editor` 并制作一个。如果你不想这样做，可以在本书的网站上下载布局文件。使用“触摸”控件制作琴键，其中升号键比自然键短，就像钢琴键盘一样。

将琴键命名为 `touch1` 到 `touch23`，并使用默认值：触摸时为 `1.0`，释放时为 `0.0`。我将自然键设为蓝色，升号键设为绿色。作为点缀，我在每个琴键上方放置了音符名称。图 8-17 显示了我制作键盘时 OSC Editor 的样子。

![TouchOSC Editor 截图](img/index-256_1.jpg)

**图 8-17. TouchOSC Editor**

你可以保存此布局，然后将其传输到你的移动设备上。

### Arduino 代码

现在你需要 Arduino 代码来完成这个项目。这比本章中的其他代码简单得多，因为你不需要所有的调试输出。它被设计成一个简单的独立系统。为了显示它何时连接到路由器的网络，引脚 9 被设置为高电平。这可以像上一个项目那样连接到外部 LED，但并非必需。WiFi 扩展板在这个引脚上有一个小型绿色表面贴装 LED，因此绿灯亮起表示连接成功并准备就绪。该代码如清单 8-4 所示。

**清单 8-4. OSC 键盘的 Arduino 代码**

```cpp
/*
OSC 键盘 - Mike Cook 2014 年 1 月
*/

#include <SPI.h>
#include <WiFi.h>
#include <WiFiUdp.h>
#include <OSCBundle.h>
#include <OSCBoards.h>

#define TONE_PIN 8

// #A 每个按键使用的音调值数组
int notes[] = {262, 262, 277, 294, 311, 330, 349, 370, 392, 415, 440, 466, 494,
               523, 554, 587, 622, 659, 698, 740, 784, 831, 880, 932, 988 };

int status = WL_IDLE_STATUS;
char ssid[] = "myNetwork"; // 你的网络 SSID（名称）
char pass[] = "*********"; // 你的网络密码（用于 WPA，或用作 WEP 的密钥）
IPAddress iPad(192, 168, 1, 102); // 运行 OSC 的 iPad 或设备的地址

unsigned int inPort = 8000; // 本地监听端口，需与 OSC 的发送端口匹配
unsigned int outPort = 8001; // 本地通信端口，需与 OSC 的接收端口匹配
WiFiUDP Udp; // WiFi 处理器的实例

void setup() {
  pinMode(9, OUTPUT);
  digitalWrite(9,LOW); // LED 关闭

  //初始化串口并等待端口打开：
  Serial.begin(9600);
  while (!Serial) {
    ; // 等待串口连接。仅 Leonardo 需要
  }
  Serial.println(" ");

  // 检查扩展板是否存在：
  if (WiFi.status() == WL_NO_SHIELD) {
    Serial.println("未检测到 WiFi 扩展板");
    // 不要继续：
    while(true); // 在此处保持
  }

  // 尝试连接到 WiFi 网络：
  while ( status != WL_CONNECTED) {
    Serial.print("尝试连接到 SSID: ");
    Serial.println(ssid);
    // 连接到 WPA/WPA2 网络。如果使用开放或 WEP 网络，请更改此行：
    status = WiFi.begin(ssid, pass);
    // 等待 10 秒进行连接：
    delay(10000);
  }

  digitalWrite(9,HIGH); // 显示已连接
  Udp.begin(inPort);
}

// #B 这是主函数，检查地址以 /1 开头的消息
void loop() {
  // 如果有可用数据，读取一个数据包
  OSCMessage messageIN;
  int packetSize = Udp.parsePacket();
  if(packetSize)
  {
    while(packetSize--)
      messageIN.fill(Udp.read());

    if(!messageIN.hasError())
    {
      messageIN.route("/1", routeScreen1);
    }
  }
}

// #C 此函数查找消息中附加的数字，并播放或停止音调
void routeScreen1(OSCMessage &msg, int addrOffset ){
  //匹配输入
  int match = -1;
  for(int i=1; i<24; i++){
    if(msg.match(prefixPulsNumOSCAddress("/push",i), addrOffset) != 0) match = i;
  }

  if(match != -1) { // 如果匹配到 /push 地址
    float data = msg.getFloat(0);
    if(data == 0.0) {
      noTone(TONE_PIN); // 停止播放
    }
    else {
      tone(TONE_PIN, notes[match]); // 播放音符
    }
  }
}

// #D 生成用于测试的消息，与清单 8.3 中使用的相同
char * prefixPulsNumOSCAddress( char * prefix, int num){
  static char s[12]; // 用于构造字符串的空间
  int i = 11; // 字符串中的最后一个位置
  int len = 0;
  while(prefix[len] != '\0') len++; // 查找前缀字符数组的长度
  s[i--]= '\0'; // 在末尾添加空字符
  do
  {
    s[i] = "0123456789"[num % 10];
    --i;
    num /= 10;
  }
  while(num && i); // 持续直到 num 或 i 降为零
  i++; // 补偿最后的--i
  for(int j=0; j<len; j++){ // 反向添加前缀字符串
    s[i - len + j] = prefix[j];
  }
  return &s[i-len]; // 返回字符数组并指向第一个字节
}
```

**代码说明：**
*   循环函数会查找以 `/1` 开头的消息地址。
*   当找到时，它会调用 `routeScreen1` 函数。
*   该函数随后会生成从 `/push1` 到 `/push23` 的所有消息，并设置 `match` 变量以反映接收到的具体数字。
*   接着，会检查消息数据：如果数据是 `1.0`，则会启动一个音调，其频率对应于数组中 `match` 变量索引位置的值。如果数据是 `0.0`，则会停止任何正在播放的音调。

**注意：** 如果某个音符关闭的 OSC 消息因故丢失，该音符将持续发声。这是一种控制 Arduino 发声的简单方法。

## Monome 控制器

在本章的最后，我想简要介绍一种名为 Monome 的控制器/乐器，它在音乐界引发了一场小小的革命。它由 Brian Crabtree 和 Kelli Cain 于 2006 年创造，乍看之下可能略显平淡。它基本上就是一个简单的矩形阵列，由带照明的按压开关组成，仅此而已——没有标签，没有发声能力，没有说明书，也没有演奏方法。它是一个非专用控制器，唯一的功能是以 OSC 风格的格式发送和接收消息，这些消息指示按键或点亮 LED。

正是这种缺乏特定用途的特性，使得 Monome 大获成功。它被用于各种应用，从音序器到乐器，从混音器到效果控制器，甚至游戏。此外，虽然两位发明者销售这款乐器，但它也是开源的，因此人们设计并制造了许多变体。

原始乐器的部分魅力在于其美学设计：简洁的线条和可持续木材通常是主要特色，点亮开关的标志性橙色 LED 也是如此。但 Monome 也使用了种类繁多的开关和 LED 颜色。甚至出现了一些主流的商业版本——例如 Akai 的 APC40、Novation 的 Launchpad，以及 Livid Instruments 的 Block 和 Ohm64。它们通常被称为“网格控制器”。

### Monome API

通用控制语言的使用意味着，任何为 Monome 开发应用程序的人都可以与社区其他成员分享，社区可以对其进行改进，或者直接用来创作自己的音乐。它可以被直接输入到 `PD` 和 `MAX` 中。

Monome 指令集或 API（应用协议接口）有两个版本，但两者都基于 OSC。最初的指令仅使用基于地址的指令，而新版本则使用带有数据的 OSC 地址。表 8-4 展示了一些可以发送到 Monome 的标准 Monome OSC 消息，而表 8-5 则展示了从 Monome 发回的消息。

**表 8-4. 发送到 Monome 的消息**

| 地址 | 数据 | 描述 |
| :--- | :--- | :--- |
| `/grid/led/set` | x y s | 将 (x,y) 处的 LED 设置为状态 s (0 或 1) |
| `/grid/led/all` | s | 将所有 LED 设置为状态 s (0 或 1) |
| `/grid/led/map` | x_offset y_offset s[8] | 在单条消息中设置一个象限 (8×8, 64 个按钮) |
| `/grid/led/row` | x_offset y s[..] | 在单条消息中设置一个象限中的一行。 |
| `/grid/led/col` | x y_offset s[..] | 在单条消息中设置一个象限中的一列 |
| `/grid/led/intensity` | i | 可变亮度：用于未来的设置消息 |
| `/grid/led/level/set` | x y l | 设置单个 LED 的亮度 |
| `/grid/led/level/all` | l | 设置所有 LED 的亮度 |
| `/tilt/set` | n s | 将倾斜传感器 n 的激活状态设置为 s - 1=激活，0=未激活 |

**表 8-5. 从 Monome 发送的消息**

| 地址 | 数据 | 描述 |
| :--- | :--- | :--- |
| `/grid/key` | x y s | (x,y) 处的按键状态改变为 s，1 = 按下，0 = 抬起 |
| `/tilt` | n x y z | 倾斜传感器 n 的位置变化，整数值 (8 位) x, y, z |

完整的描述和示例用法可以在 [monome.org/docs/tech:osc](http://monome.org/docs/tech:osc) 找到，同一网站上还有更多相关信息。

### Monome 变体

基于网格的 Monome 有各种尺寸。我的一个设计可能是最小的，网格尺寸为 4x4 个带照明开关。标准的 Monome 被称为“六十四”，网格为 8x8；下一个是“一百二十八”，网格为 16x8。该公司销售的最大型号是“二百五十六”，为 16x16。然而，人们还制作了许多其他尺寸。

灯光也是变体的热门目标，最初的 Monome 使用橙色 LED。人们使用了所有可用的 LED 颜色来制作他们的 Monome，以及多色 LED，并且越来越多地使用 RGB LED，从而实现了几乎无限的色彩变化。

除了最初的基于网格的 Monome，还有一种较新的圆形控制器，称为 `Acr`，它有两个或四个圆圈，每个圆圈有 256 个 LED。我的一个设计是采用六边形网格布局的 Monome。我称之为 `Hexome`。

## 总结

OSC 是另一种将关于声音和音乐的控制消息传入和传出 Arduino 的方式。它比 MIDI 更灵活，能够以自由格式更快地传输更精确的数据。它尚未达到 MIDI 那样的市场普及率，但正在迎头赶上。

由于 OSC 消息更适应网络，它已进入许多移动设备——智能手机和平板电脑——并且正日益成为移动应用的标准。它仍在积极开发中，我相信该标准在未来会继续发展和扩展。