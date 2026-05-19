# 第 5 章 **MIDI 乐器**

本章涵盖

• 扩展 Arduino 的输入/输出

• 使用传感器

• 制作 Spoon-o-Phone

• MIDI 特雷门琴

• MIDI 空气鼓

• 由 MIDI 控制的灯光秀

到目前为止，各章主要关注 MIDI 消息，包括如何将其输入和输出 Arduino，以及如何对其进行修改以实现延迟、自动和弦和回声等效果。在本章中，你将学习如何利用开关和传感器生成 MIDI 消息，从而制作乐器和控制器。我将解释一些技术，让你能将更多设备连接到 Arduino Uno 有限的引脚上，并介绍如何在多个 MIDI 乐器中使用一些精密的传感器。

最后，在探索一个由 MIDI 控制的照明系统时，我将继续讨论除了用于生成声音之外，你还可以用 MIDI 消息做哪些事情。

传感器与输入/输出

基本的 Arduino Uno 有 20 个输入/输出 (I/O) 引脚，对于许多项目来说这已经足够了，但总有一些项目需要更多，甚至多很多的引脚。这时你面临两个选择：换用像 Mega 这样拥有更多 I/O 引脚的 Arduino，或者通过添加额外的端口扩展器来定制自己的解决方案。我更喜欢后者，因为这样不仅更经济，而且还能更精确地匹配我项目的实际 I/O 需求。

传感器基本上是将某种物理现象转化为电信号，然后我们可以利用这个信号来监测该现象，或者用它来控制其他东西。就本书而言，这个“其他东西”通常是一个 MIDI 消息。因此，我们可以利用像旋钮转动这样简单的事情，并从中获取读数。你在上一章中已经看到了一个例子，其中使用旋钮来控制时间延迟。你可能想要一大堆旋钮，通过将旋钮转动转换为 MIDI CC（控制器变化）消息来控制你的数字音频工作站。



虽然旋钮有用，但它并不是一种特别令人兴奋的传感器形式，而是相当传统。那么，一个用于控制两个参数的 X-Y 触摸板、一个光传感器，甚至将按压触摸板的力度转化为音符开/关信息或 CC 信息形式的音乐数据，又如何呢？在本章中，我将向你展示如何将这些传感器以及更多设备连接到你的 Arduino 上。



端口扩展器

在 Arduino 上增加更多 I/O 的标准做法是使用移位寄存器，因为它们相对容易理解。然而，其主要缺点在于，输入和输出需要不同类型的移位寄存器。此外，移位寄存器不支持中断，并且除了对整个移位寄存器链进行时钟输入并检查各个输入位之外，无法得知输入是否发生了变化。在我看来，处理额外 I/O 的更好方法是使用端口扩展器芯片。这些芯片有多种形式，但最好的可能是 MCP32S17。它通过 SPI 连接，包含两个完整的 8 位 I/O 端口，分别标识为端口 A 和端口 B。更重要的是，一次最多可以轻松地将八个这样的芯片连接到 Arduino，总共提供 128 条 I/O 线。通过一些简单的调整，几乎可以容纳无限数量的芯片。那么，让我们来看看如何使用这个组件。硬件接线非常简单，如图 5-1 所示。

引脚 5
引脚 4
引脚 6
引脚 3
Arduino
引脚 2
引脚 11
引脚 12
引脚 13
引脚 10
地址 = 1
地址 = 0
SS
SS
Sclk
Sclk
MISO
MISO
MOSI
MOSI
端口 A
端口 A
A INT
A INT
B INT
B INT
+5V
A0
+5V
23S1
23S1
0.1uF
0.1uF
A2 17
A2
A1
端口 B
A1
端口 B
A0 15
电机
复位
复位

***图 5-1.** 将两个 MCP32S17 芯片连接到 Arduino*

两个芯片都连接到 Arduino 上的同一四个引脚。每个芯片通过其三条地址线上的逻辑电平获得唯一地址。每个芯片在此处的逻辑电平必须不同，这意味着连接在一起的芯片总数最多为八个，因为三条线可以有八种不同的高低电平连接方式。要确定任意数量线路的组合，只需计算 2 的线路数次方即可。



从软件方面来看，每个芯片看起来像是一系列寄存器或地址。如果你下载并查看数据手册，会看到完整的详细信息；然而，有些人觉得数据手册令人生畏，因为它们包含的信息几乎过多。这个芯片的情况更为复杂，因为数据手册包含了该芯片两个版本的信息。MCP32017 是 I2C 版本，而 MCP32S17 是 SPI 版本（也是我们这里使用的版本）。

你通过该芯片的 22 个控制寄存器与其通信。这些寄存器可以配置为两个独立的组，一组用于端口 A，另一组用于端口 B。它们也可以配置为交错组，其中每个端口 A 寄存器旁边是其对应的端口 B 寄存器。芯片在上电时处于交错模式，因此在这种模式下使用它最为简单。每个寄存器都有一个名称和一个关联的地址。芯片只识别地址，但对我们编程来说，名称最容易记忆；因此，在软件中建立名称与地址之间的关联很简单。清单 5-1 中的代码展示了如何实现这一点。

***清单 5-1.*** MCP23x17 地址名称/编号关联

// MCP23S17 在 IOCON.BANK = 0 模式下的地址
#define IODIRA (byte) 0x00
#define IODIRB (byte) 0x01
#define IPOLA (byte) 0x02
#define IPOLB (byte) 0x03
#define GPINTENA (byte) 0x04
#define GPINTENB (byte) 0x05
#define DEFVALA (byte) 0x06
#define DEFVALB (byte) 0x07
#define INTCONA (byte) 0x08
#define INTCONB (byte) 0x09
#define IOCON (byte) 0x0A
#define GPPUBA (byte) 0x0C
#define GPPUBB (byte) 0x0d
#define INTFA (byte) 0x0E
#define INTFB (byte) 0x0F
#define INTCAPA (byte) 0x10
#define INTCAPB (byte) 0x11
#define GPIOA (byte) 0x12
#define GPIOB (byte) 0x13
#define OLATA (byte) 0x14



#define OLATB (byte) 0x15

// IOCON 寄存器中的位定义

#define BANK (byte) 0x80

#define MIRROR (byte) 0x40

#define SEQOP (byte) 0x20

#define DISSLW (byte) 0x10

#define HAEN (byte) 0x08

#define ODR (byte) 0x04

#define INTPOL (byte) 0x02

请注意，我将该芯片称为 MCP23x17。中间的 x 表示存在多个变体，而此处信息涵盖了所有变体。这是元器件行业中一种标准的简写方式。我通常会将这段代码放在 Arduino 草图的单独选项卡中。这很容易做到，但初学者常常会忽略。在草图窗口的右上角有一个放大镜图标，其下方有一个向下指的图标。点击该图标，然后从下拉菜单中选择“新建选项卡”。接着，为选项卡输入一个名称，它就会出现在顶部。只需点击它，即可访问其中包含的代码。这对于隐藏此类内容非常有用。无论何时你想使用该器件，都可以将代码清单 5-1 中的代码存储在这样的新选项卡中。



这类芯片的一大特色是其中断输出。尽管名称如此，你并非必须用它来触发中断，但它可用于指示你所定义的一组输入中有一个或多个输入发生了变化。这节省了计算机读取所有输入以检查是否有变化的时间。每个芯片有两个输出，每个端口对应一个。它们可以以所谓的“线或”配置连接在一起，也可以连接到独立的引脚以实现更精细的监控。如图 5-1 所示，这些输出连接到 Arduino 的引脚 2 至 5。该芯片上还有一个复位引脚，可以将所有复位引脚连接在一起，并由一个输出引脚控制。

模拟多路复用器

好了，这就是如何获得更多数字输入输出的方法，但模拟输入呢？这需要一种不同类型的电路，称为模拟多路复用器。多路复用器是多路开关的另一种叫法，而“模拟”部分意味着，基本上你输入的电压就是你得到的电压。此外，这是一个双向过程，输入和输出可以互换，就像机械版本一样。多路复用器有多种不同的配置，但 4051 可能是最常用的一种。它有一个通道，可以分配到其他八个通道中的任意一个。这被称为八通道模拟多路复用器/解复用器。

总体布局如图 5-2 所示。请注意，你还可以获得双四通道模拟多路复用器/解复用器（4052）和三路双通道模拟多路复用器/解复用器（4053）。

其中功能最强大的是 4067；它提供 16 个通道可供选择。

开关 0

开关 1

开关 2

开关 3

串联电阻

公共端

开关 4

S0

S1

选择控制

S2

开关 5

开关 6

开关 7

***图 5-2.** 模拟多路复用器*



虽然理论上公共连接器会直接连接到开关连接器，但实际上存在一个小的串联电阻。该电阻值取决于你使用的是哪个制造商的 4051。会有前缀或后缀标识来显示制造商，相应的数据手册会列出电阻值。该参数在数据手册中标记为 R，MC14051B 的典型值约为 250Ω，尽管该值会随温度和电源电压而变化。实际上，这并不太重要，因为与你要切换的负载相比，这个电阻通常很小。另一点需要注意的是，可切换的电流量有限制，约为 25mA。尽管你在 Arduino 网站上的一些在线教程中可能会看到相反的说法，但使用这样的多路复用器来生成更多输出引脚并不是一个好主意。这是因为当多路复用器未切换时，输出端未连接到任何东西。



这里涉及逻辑电平输入。决定哪个开关输入/输出连接到公共线路的选择或控制引脚通常由 Arduino 驱动。如果你的 Arduino 型号有六个模拟输入，你可以在每个输入上放置一个 4051，从而获得 48 个模拟输入。在每个输入上挂一个电位器，你就有可能制作一个大型 MIDI 控制器。如果这还不够，那么使用 4067 可以将数量翻倍，达到 96 个模拟输入。然而，要实现几乎无限数量的输入，你可以级联多路复用器，这样信号在到达 Arduino 模拟输入之前会经过两个多路复用器。顺便提一下，Arduino 处理器本身在其单个 A/D 转换器前就有一个模拟多路复用器，这就是为什么你可以选择六个通道之一进行读取。图 5-3 展示了这两种配置。

并行多路复用器

级联多路复用器

+5V

+5V

引脚 5

A

传感器 0

引脚 2

Arduino

A

传感器 0

引脚 6

B

传感器 1

引脚 3

B

传感器 1

引脚 7

C

传感器 2

引脚 4

C

传感器 2

传感器 3

传感器 3

+5V

A0

传感器 4

传感器 4

引脚 2

Arduino

A

多路复用器 0

传感器 5

传感器 5

引脚 3

B

多路复用器 1

传感器 6

A1

传感器 6

MC14051

引脚 4

C

多路复用器 2

传感器 7

MC14051

传感器 7

A0

多路复用器 3

多路复用器 4

+5V

多路复用器 5

+5V

多路复用器 6

A

传感器 8

MC14051

B

A

传感器 8

多路复用器 7

传感器 9

C

B

传感器 9

传感器 10

C

传感器 10

传感器 11

使用电位器作为传感器

传感器 11

传感器 12

传感器 12

+5V

传感器 13

传感器 13

传感器 14

MC14051

传感器 14

传感器 15

连接至多路复用器

MC14051

传感器 15

10K

0.1uF

(可选)

***图 5-3.** 并行和级联多路复用器电路*

为简化起见，图 5-3 仅展示了级联电路中连接的两个多路复用器，但第二组最多可包含八个多路复用器。这将提供 64 个模拟输入。你还可以添加第三组多路复用器，从而获得 512 个输入，但我实在想不出有什么实际应用需要包含这么多模拟输入。

在并行电路中，每个多路复用器都接入一个独立的模拟输入，而在级联类型中，只使用 Arduino 上的一个模拟输入。级联系统确实有一个缺点，即有效电阻 R 值会加倍，因为信号在到达模拟输入之前会经过两个多路复用器。



在这两种电路中，你都面临一个问题：需要通过将对应于你想要读取的输入的适当二进制数，施加到连接多路复用器选择线的引脚上，来寻址你需要的输出。这正是初学者容易陷入各种代码混乱的地方。他们为每个想要读取的不同模拟输入编写三条数字写入指令，这会产生一些冗长乏味的代码。正确的方法是使用位操作，并分离数字中的每个二进制位来设置多路复用器输入选择引脚。代码清单 5-2 向你展示了如何做到这一点，就在“选择多路复用器通道”注释后面的三行代码中。最后，原理图中有一个小模块，展示了如何将电位器接线作为多路复用器的输入。请注意，从滑动端到地之间有一个可选电容器；仅当读数出现过多抖动时才使用它。这种抖动是由嘈杂环境或电路物理布局不良引起的干扰所导致的。

***代码清单 5-2.*** 来自多路复用输入的控制器变化消息生成器

/* 多路复用模拟输入 - Mike Cook
* 用于两个 4051 多路复用器并行接线
* 16 个输入，带阈值控制
*/

// 定义常量
const int s0Pin = 2; // 多路复用器选择引脚
const int s1Pin = 3;
const int s2Pin = 4;
const int mux1 = 0; #A
const int mux2 = 1; #A
const byte channel = 0; #A

// 变量定义
int currentState[16]; // 传感器的当前状态
int lastState[16]; // 传感器的上一个状态
int threshold = 0x4; // 设置阈值，用于判断传感器是否发生变化

// 用于发送控制数据的 MIDI 控制器通道



char control[16] = { 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31};

// 代码开始

void setup() { #B

pinMode(s0Pin, OUTPUT);

pinMode(s1Pin, OUTPUT);

pinMode(s2Pin, OUTPUT);

Serial.begin(31250); // MIDI 波特率

}

//********************* 主循环 ***********************************

void loop() {

doSensorScan();

lookForChange();

saveCurrentState();

} // 循环函数结束

//********************* 函数 ***********************************



void doSensorScan() { #C

for(int i=0; i<8; i++){

// 选择多路复用器通道

digitalWrite(s0Pin, i & 0x1);

digitalWrite(s1Pin, (i>>1) & 0x1);

digitalWrite(s2Pin, (i>>2) & 0x1);

currentState[i] = analogRead(mux1); // 虚拟读取，让采样保持电容充电

currentState[i] = analogRead(mux1); // 读取 mux1，存入数组前 8 个位置

currentState[i+8] = analogRead(mux2); // 虚拟读取，让采样保持电容充电

currentState[i+8] = analogRead(mux2); // 读取 mux2，存入数组后 8 个位置

}

}

void saveCurrentState(){ #D

for(int i=0; i<16; i++){

lastState[i] = currentState[i];

}

}

void lookForChange(){ #E

for(int i=0; i<16; i++){

if(abs(currentState[i] - lastState[i] ) > threshold) { // 如果变化足够大 controlSend(channel, control[i], currentState[i]>>3); // 发送控制变化消息

}

}

}

void lookForChange2(){ #F

for(int i=0; i<16; i++){

if(abs(currentState[i] - lastState[i] ) > threshold) { // 如果变化足够大 controlSend(channel, control[i], currentState[i]>>3); // 发送高位字节

controlSend(channel, control[i]+32, (currentState[i] &0x7) << 4); // 发送低位字节

}

}

}

void controlSend(byte channel, byte controller, byte value) {

byte cmd = 0xB0 | channel; // 合并通道号

Serial.write(cmd);

Serial.write(controller);

Serial.write(value);

}

#A 多路复用器 1 和 2 的模拟端口及 MIDI 通道

#B 设置 I/O 引脚状态以驱动传感器多路复用器

#C 查看所有传感器

#D 保存当前状态，供下次比较

#E 阈值变量决定是否发送新消息

#F 如需发送 MSB 和 LSB 的 CC 消息，请使用此函数



这段代码将监控连接到多路复用器的 16 个传感器输入，并在传感器状态发生变化时生成控制器变化（CC）MIDI 消息。从传感器读取的值首先被存入一个数组，然后搜索该数组，检查自上次读取以来是否有显著变化。

只有当检测到变化时，才会发送 CC 消息。这种策略可以防止 MIDI 通道被大量表示无变化或仅因噪声抖动的消息所淹没。最后，当前读取值会被转移到另一个数组中，以便在下一轮循环中比较变化。

需要提及的一点是，代码中对模拟输入进行了两次读取。这并非错误，而是在读取内部多路复用器的多个通道时一种有用的预防措施。当你发出`analogRead`命令时，内部多路复用器会切换到该通道，然后进行读取。有时，特别是当信号源阻抗较高时，内部 A/D 输入端的采样保持电容没有足够的时间充电到输入电压。通过读取两次并仅使用第二次读取的值，你给了电路达到正确电压的机会。为了提供更多机会，如有必要，你还可以在两次读取之间添加一个短暂的延迟。在`analogRead`之前或之后单纯添加一个延迟是完全没有作用的，尽管你仍然会在互联网上的许多程序中看到这种做法。

输入电容充电时间不足的问题，会表现为一个输入端的电压似乎改变了另一个输入端的读数。如果你现在遇到了这种情况，就知道该怎么做了。

控制器编号在`control`数组中定义，你可以根据需要更改它们。通过安排该数组中的数字（包括数字本身及其顺序），你实际上是在将传感器分配给对应的控制器。`analogRead`返回一个 10 位值，范围从 0 到 1023，这比 CC 消息所能承载的 0 到 127 范围（7 位）要宽得多。这里你有两个选择。第一种是将模拟读数右移三位（相当于除以 8，但效率更高），将其缩减为 7 位。如果你使用未经修改的代码，就会执行此操作。

第二种选择是发送两条控制器消息，一条用于最高有效部分，另一条用于最低有效部分。正如你在[第 3 章](http://dx.doi.org/10.1007/978-1-4842-1721-4_3)中看到的，这两部分消息通常发生在相差 32 的控制器编号上。因此，代码中提供了备用的`lookForChange2`函数，你可以在`loop`函数中用其替换`lookForChange`函数调用。由于一个双字节 CC 消息实际上拥有 14 位，因此 10 位的读数会被稍微重新排列，使其成为 14 位 CC 消息值中的最高 10 位。

最后，全局变量`threshold`用于确定传感器读数需要变化多少才能触发新消息。请注意，你不必将传感器限制为电位器；你可以使用本章后面讨论的任何模拟传感器，甚至包括那些我没有提到的传感器！

既然现在你可以拥有任意数量的模拟输入，是时候看看你可以与这些输入配合使用的传感器类型了。

传感器

*传感器*是将某种物理现象转换为电信号的装置。市面上有各种各样的传感器，都渴望被用于音频应用。传统的开关、按钮、旋转电位器和线性滑块是你在大多数商用 MIDI 键盘和控制器上能找到的东西。然而，还有许多其他传感器可以为你的创意工作增添新的维度。

虽然电动推子看起来很棒，尤其是在大规模排列时，但它们相当昂贵，并且只出现在顶级设备上。作为元件购买它们非常昂贵，因此对于自制设备来说吸引力不大。此外，除了成本高昂之外，使用它们并没有太多技术难点。不过，有一些你可能喜欢使用的特殊传感器。

力传感器

力传感器相对较新。这些是薄膜电阻式传感器，当施加力（例如用手指按压的力）时，其电阻会发生显著变化。它们有各种尺寸和形状。图 5-4 展示了两种这样的传感器——方形的是 1 3/4 英寸见方，圆形的是 5/8 英寸直径，大小正好适合你的手指。

![](img/index-128_1.jpg)



***图 5-4.** 电阻式力传感器*

当没有物体接触传感器时，它们具有几乎无限的电阻，这对于与 Arduino 连接来说并不太有用。最轻微的触碰会将电阻降至约 50KΩ，而用力按压则会将其降至 500Ω或更低。这种未触碰状态下的值没有帮助，因为这意味着你必须将其与一个电阻连接才能进行有意义的测量，而这样做会减少你能从传感器获得的读数范围。你可以用几种方式连接它们；图 5-5 展示了三种最常见的方式。



+5V

+5V

+5V

按压增大

力传感器

47K

100K

力传感器

传感器

模拟

模拟

模拟

输入

输入

输入

力传感器

100K

47K

力传感器

按压减小

a) 按压时读数减小

b) 按压时读数增大

c) 推挽电路

***图 5-5.** 力传感器的接线方式*



在电路 a 中，传感器连接在输入端和地线之间。这可能是最传统的电路，因为当你按压越用力时，读数会降低。有些人不喜欢这样，尽管如果你愿意，在软件中反转这一结果很简单；你只需用 1023 减去读数即可。电路 b 使用了一个下拉电阻而非上拉电阻，并且当你按压越用力时，读数会下降。这两种电路都使用了一个 100K

的电阻。电阻值越高，传感器获得的量程就越大，但在未按压时，它拾取的干扰也会越多。

电路 c 是我自己的发明，至少我还没在其他地方见过。它使用了两个力传感器。按压其中一个，读数增加；按压另一个，读数减少。同时按压两者，读数会偏向于你按压更用力的那个传感器。这种设计非常适合用于弯音控制器，因为当它未被按压时，读数会回到中间值。

压电传感器

压电传感器是非常便宜的扁平金属圆盘，有多种不同的直径。它们由一种晶体构成，当施加在其上的机械应力发生变化时，这种晶体会产生电压。与一些人的想法相反，它们在承受应力时不会产生电压，只有在应力发生变化时才会。当施加应力时，它们产生正电压；当应力移除时，产生负电压。这些电压可能高达数百伏，但它们可以直接连接到 Arduino 的输入端，因为该电压背后几乎没有功率。这就像烟花迸出的火星落在你手上却不会烧伤你一样。尽管火星温度很高，但质量极小，几乎没有任何热能。

压电传感器的情况是，其内部的体保护二极管会启动，从而防止损坏发生。如果在传感器两端并联一个 1M 的电阻，就足以提供负载，防止高压持续过长时间。因此，压电传感器在制作冲击检测器（如电子鼓套件）时很受欢迎。然而，存在一些问题。首先，从它们那里获得的脉冲持续时间非常短。

幸运的是，相比之下 Arduino 速度很快，可以轻松扫描八个传感器。但当扩展到更多传感器时，处理器在查看其他传感器期间，有可能错过一个脉冲。

![](img/index-130_1.jpg)



第二个问题是输出电压会产生振铃，也就是说在脉冲期间它会振荡，这可能导致对同一次冲击进行多次检测。传感器的输出电压与冲击速度成正比，因此可以检测到重击和轻击之间的差异。然而，由于模拟读取比数字读取耗时更长，你可能会错过脉冲。有时，在传感器两端并联一个小电容，可以将电压保持足够长的时间以便读取。图 5-6 展示了一些压电传感器的选型。

***图 5-6.** 压电传感器*

弯度传感器

弯度传感器在某种程度上与力传感器类似，但顾名思义，其电阻值与弯曲程度成正比。当它处于平直状态时，电阻约为 8.5K，当沿正确方向弯曲 90°时，电阻会增加到约 15K。如果弯曲角度更大，可能会造成永久性损坏。向另一个方向弯曲 90°只会使电阻略微降低到 7.8K，所以它基本上是一个单向弯曲的传感器。弯曲方向是使浅色方块位于弯曲的内侧半径上。

图 5-7 展示了这类传感器的照片；它有 2.2 英寸和 4.4 英寸两种长度规格。

![](img/index-131_1.jpg)



***图 5-7.** 弯度敏感电阻器*

你可以像连接力传感器一样连接它，并且不会遇到从完全未接触到轻微触碰之间变化过大的问题。你可以将两个弯度传感器背对背安装，并使用推挽电路，但我没有尝试过。弯曲传感器所需的力非常小，你可以为这个传感器设计各种机械外壳。我知道的一个应用案例是将其嵌入泰迪熊的手臂中。

在连接这类传感器和力传感器时，你可以直接将导线焊接到传感器上，但这可能会损坏柔性塑料。最好使用某种形式的插座。我使用的是圆针式 0.1 英寸间距插座，它能牢固地固定传感器。为了更整洁，我使用了一些热缩套管来防止插座的针脚端意外短路。结果如图 5-8 所示。

![](img/index-132_1.jpg)



***图 5-8.** 带插座的弯度传感器*

软电位器

软电位器有各种形状和尺寸。它基本上是一种层压塑料传感器，有点像线性滑动电位器。沿着传感器长度方向按压的位置越远，电阻值变化越大，就像普通电位器一样。还有一种圆形电位器，作用有点像旋转电位器。这类传感器并不便宜，并且存在一个问题——即当它们未被按压时，滑片（通常连接到模拟输入端的部分）未连接到任何东西。这被称为浮动输入，容易受到各种干扰。这会导致输出随机值。除此之外，当你在圆形轨道的两端尽头按压时，圆形软电位器可能会使轨道的两端短路。由于标准做法是将电位器的两端连接到电源和地线，这可能导致电源短路，有可能损坏电位器、电源或两者。

标准的建议是在输出端使用上拉电阻，就像力传感器和弯度传感器那样，但这会限制读数并扭曲读数的线性度，尤其是在圆形软电位器的末端限位处需要使用电阻的情况下。相反，我发明了一种读取软电位器的方法，没有这些限制，也没有因电位器末端导线短路而损坏的危险。

正确连接软电位器的秘诀不是将两端连接到电源和地线，而是将它们连接到数字输出线上。然后你可以使用这些线来切换电源以测试输入。对于一个简单的线性电位器，过程包括以下步骤：

1.  将两个数字引脚设置为输出模式。
2.  将一个输出设置为低电平，另一个设置为高电平，并测量模拟输入。
3.  交换数字输出状态，并测量模拟输入。
4.  如果两个读数相加之和接近最大值，则读数有效。



其工作原理是，通过交换电源电压，你将得到电阻比值的补数。如果正常连接时的读数非常高，那么通过反转施加在其上的电压，你将得到一个非常低的读数。将这两个读数相加，你就得到了最大读数，即 1023。

如果你没有得到这个值，那么输入就是浮动的，并返回一个随机值。在实践中，你永远不会得到精确值，所以必须允许一点误差。

对于圆形软电位器，在将两个输出设置为高电平和低电平进行测量之前，你首先必须判断滑片是否正在短路。因此，在这种情况下，数字引脚通常被配置为输入。当你想进行测量时，请执行以下操作：

1.  将一个数字引脚设置为输入，并启用内部上拉电阻。
2.  将另一个数字引脚设置为输出，并设为低电平。
3.  读取数字输入引脚。
4.



如果看到 LOW，则表示末端雨刷短路，应放弃测量。

5.

如果看到 HIGH，则像之前一样进行补充测量。

执行这两项操作的示例代码如清单 5-3 所示。

***清单 5-3.*** 读取软电位器

/* 软电位器读取示例 - Mike Cook
* 线性软电位器接线方式：-
* 滑片接模拟输入引脚 0
* 两端接引脚 2 和 3
* 圆形软电位器接线方式：-
* 滑片接模拟输入引脚 1
* 两端接引脚 4 和 5
*/

const byte end1a = 2, end1b = 3;
const byte end2a = 4, end2b = 5;
int threshold = 40; #A

void setup(){
  // 设置电位器两端引脚
  pinMode(end1a, OUTPUT);
  pinMode(end1b, OUTPUT);
  pinMode(end2a, INPUT_PULLUP);
  pinMode(end2b, INPUT_PULLUP);
  Serial.begin(9600);
}

void loop(){
  int pot1 = readLin();
  int pot2 = readCir();
  if(pot1 != -1) {
    Serial.print("线性电位器读数 ");
    Serial.println(pot1);
  }
  else {
    Serial.println("线性电位器未被触摸");
  }
  if(pot2 != -1) {
    Serial.print("圆形电位器读数 ");
    Serial.println(pot2);
  }
  else {
    Serial.println("圆形电位器未被触摸");
  }
  delay(800); // 防止显示过快
}

int readLin(){ #B
  digitalWrite(end1a, HIGH);
  digitalWrite(end1b, LOW);
  int read1 = analogRead(0); // 读取一个方向
  digitalWrite(end1b, HIGH);
  digitalWrite(end1a, LOW);
  int read2 = analogRead(0); // 读取另一个方向
  if( abs((read1 + read2)-1023) > threshold ) return -1; else return read1;
}

int readCir(){ // 返回 -1 表示无效读数
  pinMode(end2a, INPUT_PULLUP);
  pinMode(end2b, OUTPUT);
  digitalWrite(end2b, LOW);
  if(digitalRead(end2a) == LOW){ // 电位器两端短路
    pinMode(end2b, INPUT_PULLUP);
    return -1; // 继续操作不安全 - 放弃
  }
  pinMode(end2a, OUTPUT); #C
  digitalWrite(end2a, HIGH);
  digitalWrite(end2b, LOW);
  int read1 = analogRead(0); // 读取一个方向
  digitalWrite(end2b, HIGH);
  digitalWrite(end2a, LOW);
  int read2 = analogRead(0); // 读取另一个方向
  // 将滑片引脚恢复至安全模式
  pinMode(end2a, INPUT_PULLUP);
  pinMode(end2b, INPUT_PULLUP);
  if( abs((read1 + read2)-1023) > threshold ) return -1; else return read1;
}

#A 读数有效性的接近程度
#B 返回 -1 表示无效读数
#C 可安全进行读取



触摸板

触摸板的概念在音乐领域早已确立，例如 Korg 的 Kaoss 垫。通常，触摸板组件相当昂贵，但得益于任天堂掌上游戏机的成功，小型触摸板作为替换零件很容易获得。它们非常适合控制两个相互关联的参数，例如颤音速度和深度、滤波器的谐振频率和 Q 值，或者频率和音量。任天堂的替换屏幕盖板由玻璃制成，非常适合安装在图形印刷品或艺术品后面。

这些电阻式触摸板的工作原理是：有两层不接触的透明电阻式导电塑料薄膜。如果你在某一点按压它们，两层薄膜就会接触。如果你在一层薄膜上施加电压，触摸点就形成了一个分压器的滑片，从而可以确定触摸点在施加电压的轴上的位置。这样就能确定一个轴上的位置。

要确定另一个轴上的位置，必须交换施加电压和进行测量的薄膜层。原理图如图 5-9 所示。

测量 X 距离的电压

Y1

Y1

R1

+-

X1

X2

X1

X2

R1

R2

R2

左下角

导电侧

Y2

Y2

+

-

A3

A2

A1

A0

测量 Y 距离的电压

***图 5-9.** 电阻式触摸传感器的工作原理*

这涉及到引脚的一些巧妙操作。为了帮助检测触摸，最好所有四个引脚都具备模拟功能，尽管在紧急情况下也可以只使用两个。

有 Arduino 库可以为你完成这类工作，但自己编写代码也很容易，如清单 5-4 所示。

***清单 5-4.*** 读取电阻式触摸板

// 触摸传感器测试 - Mike Cook

void setup(){
  Serial.begin(9600);
}

void loop(){
  int xPos = measureX();
  int yPos = measureY();
  if(xPos != -1 && yPos !=-1){
    Serial.print("X = ");
    Serial.print(xPos);
    Serial.print(" & Y = ");
    Serial.println(yPos);
  }
  delay(100);
}

int measureX(){
  int v1,v2,v;
  pinMode(14,OUTPUT);
  pinMode(16,OUTPUT);
  digitalWrite(14,LOW);
  digitalWrite(16,LOW);
  v1 = analogRead(A3);
  digitalWrite(14,HIGH);
  digitalWrite(16,HIGH);
  v2 = analogRead(A3);
  if(v1 <60 && v2 > 990) {
    digitalWrite(16,LOW);
    digitalWrite(14,HIGH);
    v = analogRead(A3);
  }
  else {
    /*
    Serial.print(" 低读数 "); #A
    Serial.print(v1);
    Serial.print(" 高读数 ");
    Serial.println(v2);
    */
    v=-1;
  }
  pinMode(16,INPUT);
  digitalWrite(14,LOW);
  pinMode(14,INPUT);
  return v;
}

int measureY(){
  int v1,v2,v;
  pinMode(15,OUTPUT);
  pinMode(17,OUTPUT);
  digitalWrite(15,LOW);
  digitalWrite(17,LOW);
  v1 = analogRead(A0);
  digitalWrite(15,HIGH);
  digitalWrite(17,HIGH);
  v2 = analogRead(A0);
  if(v1 <60 && v2 > 990) {
    digitalWrite(15,LOW);
    digitalWrite(17,HIGH);
    v = analogRead(A0);
  }
  else {
    /*
    Serial.print(" 低读数 "); #A
    Serial.print(v1);
    Serial.print(" 高读数 ");
    Serial.println(v2);
    */
    v=-1;
  }
  pinMode(15,INPUT);
  digitalWrite(17,LOW);
  pinMode(17,INPUT);
  return v;
}

#A 用于查看被视为无效读数的调试代码

同样，就像软电位器一样，问题在于没有触摸时该怎么办。你试图测量的输入是浮空的。这段代码通过将两个将要施加电压的引脚都置为低电平并读取一次测量值来解决这个问题。如果有触摸，该值应为零，否则会浮空。

然后，将这两个引脚都置为高电平，再进行一次读取。如果有触摸，这应该是最大值 (1023)。接着，将其中一个引脚置为高电平，另一个置为低电平，然后读取测量位置的值。在 X 轴上，我得到的读数在 82 到 940 之间。在 Y 轴上，我得到的读数在 128 到 855 之间。

双节棍手柄

现在你可能不会立刻想到将任天堂 Wii 控制器的双节棍手柄用作音乐接口，但它实际上是一套物美价廉的接口设备，可以轻松地与 Arduino 连接。它包含两个按钮开关、一个拇指操纵杆和一个三轴加速度计。整个设备通过 I2C 总线连接，你在第 [1 章](http://dx.doi.org/10.1007/978-1-4842-1721-4_1)中已经了解过。互联网上有许多将该设备连接到 Arduino 的示例，但遗憾的是，大多数都是错误的。存在三个基本错误：

• 双节棍手柄中的芯片需要 3V3 电压，但大多数地方都告诉你将其连接到 5V。
• I2C 线路需要上拉到 3V3。
• Arduino 内部的上拉电阻保持启用状态，将其上拉到 5V。

虽然这些示例的作者无疑会反驳说“但它能工作”，但我会说“能工作多久？”。毫无疑问，这些设计给双节棍手柄内部芯片施加的电压超出了芯片的最大限制。它们不会立即烧毁的事实并不能保证芯片能够可靠工作，即使能工作，其寿命也会缩短，并且会比正常情况下更早失效。无论如何，纠正这三个错误很简单。

Arduino Uno 和许多其他板卡都有一个电流容量有限的 3V3 输出，但这足以给双节棍手柄供电。在物理连接双节棍手柄时，你可以剪断连接器，剥开电线，然后将它们直接焊接到一排排针上，以便插入 Arduino。



不过，转接头价格足够便宜，所以我用了一个。有些插头号称可以直接连接 Arduino 模拟输入引脚顶部的四个接口，但这样做需要占用两个模拟输入引脚来供电。这就犯了我之前提到的所有三个错误。我用一个双节棍插头做了一根引线：时钟线连接到 A5 引脚，数据线通过 3K 上拉电阻连接到 A4 引脚，电源则连接到 3V3 输出端，如图 5-10 所示。

![](img/index-138_1.jpg)



***图 5-10.** 将双节棍连接到 Arduino*

在读取时，双节棍的 I2C 地址固定为 0x52，必须先发送 0x40 和 0x00 两个字节进行初始化，然后才能从设备读取六个字节。要读取更多数据，必须再次发送 0x00。从双节棍返回的字节是加密的。要获取真实的字节值，需要将字节与 0x17 进行异或运算，然后在结果上加 0x17。完成这些操作后，返回的数据含义如图 5-11 所示。

字节

X7 X6 X5 X4 X3 X2 X1 X0

摇杆 X - 41 到 242 - 中间值 139

Y7 Y6 Y5 Y4 Y3 Y2 Y1 Y0

摇杆 Y - 35 到 230 - 中间值 129

AX9 AX8 AX7 AX6 AX5 AX4 AX3 AX2

加速度 X 轴 - 高 8 位

Z 按钮 = S0

AY9 AY8 AY7 AY6 AY5 AY4 AY3 AY2

加速度 Y 轴 - 高 8 位

C 按钮 = S1

AZ9 AZ8 AZ7 AZ6 AZ5 AZ4 AZ3 AZ2

加速度 Z 轴 - 高 8 位

AZ1 AZ0 AY1 AY0 AX1 AX0

S1

S0

开关及加速度低 2 位

***图 5-11.** 从双节棍返回的数据*

摇杆仅返回 8 位数据，并放入一个字节中。另一方面，加速度计返回 10 位数据：高 8 位放在一个字节中，低 2 位与开关读数一起打包在最后一个字节中。这意味着，如果你只需要加速度计数据的粗略指示，可以直接取用字节数据。否则，你需要将最低有效位拼接到末尾。

开关数据就是最后一个字节中的低两位。

还有一点——由于需要禁用 I2C 线路的内部上拉电阻，你或者需要修改 Arduino 的标准库，或者找一个允许禁用这些电阻的库。这两种方法我都试过，但最简单的可能是加载一个新的 I2C 库。我发现

[`dsscircuits.com/articles/arduino-i2c-master-library.html`](http://dsscircuits.com/articles/arduino-i2c-master-library.html) 上的库非常出色，比原来的好得多。它的用法与标准库不同，但足够简单。清单 5-5 展示了如何使用这个库读取双节棍。



***清单 5-5.*** 读取双节棍

// Nunchuck test

#include <I2C.h>

int outbuf[6]; // array to store results

void setup () {

Serial.begin (19200);

I2c.begin();

I2c.pullup(0); // disable I2C pull ups

I2c.timeOut(500); // half a second to prevent lock up

Serial.print ("Finished setup\n");

nunchuck_init (); // send the initialisation handshake

}

void nunchuck_init () {

I2c.write(0x52, 0x40, 0x00); #A

}

void send_zero () {

I2c.write(0x52, 0x00);

}

void loop () {

// I2c.read(address, numberBytes)

Serial.println(" ");

Serial.println("Raw data");

I2c.read(0x52, 6);

for(int j=0; j<6; j++){ // now get the bytes one at a time outbuf[j] = I2c.receive(); // receive a byte

if(outbuf[j] < 0x10) Serial.print("0"); // print leading zero if needed Serial.print(outbuf[j], HEX); // print the byte

Serial.print(" ");

}

Serial.println(" "); // new line

printResults();

send_zero (); // send the request for next bytes

delay (800);

}

void printResults () { #B

int z_button = 0;

int c_button = 0;

z_button = outbuf[5] & 1; #C

c_button = 1 ^ ((outbuf[5] >> 1) & 1) ^ (outbuf[5] & 1);

outbuf[2] = (outbuf[2] << 2) | (outbuf[5] >> 2) & 0x3; // acc x

outbuf[3] = (outbuf[3] << 2) | (outbuf[5] >> 4) & 0x3; // acc y

outbuf[4] = (outbuf[4] << 2) | (outbuf[5] >> 6) & 0x3; // acc x



for(int i=0; i<5; i++){

Serial.print (outbuf[i], DEC);

Serial.print ("\t");

}

Serial.print (z_button, DEC);

Serial.print ("\t");

Serial.print (c_button, DEC);

Serial.print ("\t");

Serial.println(" ");

}

#A 设置读取起始点
#B 打印接收到的输入数据。加速度数据长度为 10 位，因此我们读取 8 位，最低有效位位于最后一个字节中
#C 字节 outbuf[5] 包含 Z 和 C 按钮的位，也包含加速度数据的最低有效位，因此需要检查 outbuf[5] 的每一位

请注意，只有在按下 Z 按钮时才会打印读数。这意味着 Z 按钮始终显示为 0，因为当它为 1 时，程序不会打印读数。这样你可以测试读取双节棍的速度。`timeBetweenReads` 变量控制最大速度，如果这个速度对双节棍来说太快，它将永远无法将 Z 按钮视为 0，因此串口监视器上永远不会出现打印输出。我发现可以将此变量设置为 1 并仍能读取，但设置为 0 则不会产生打印输出。某些早期版本的双节棍无法以如此快的速度读取，远东地区的双节棍克隆版也存在问题。

由于双节棍的地址固定，你不能简单地将多个双节棍连接到 Arduino。如果使用模拟多路复用器切换 I2C 信号，则可以连接更多个。你在[第 2 章](http://dx.doi.org/10.1007/978-1-4842-1721-4_2)中已经了解了如何使用模拟多路复用器。这里你需要使用 4052 或 4053 来添加更多双节棍，如图 5-12 所示。

3V3

3K

3K

3K

3K

3K

3K

3K

3K

**公共 A 连接**

时钟

NO0A

双节棍 0

数据

NO0B

A5

时钟

COMA

A4

数据

COMB

时钟

NO1A

双节棍 1

Arduino

数据

NO1B

引脚 2

ADDA

引脚 3

ADDB

NO2A

时钟

数据

双节棍 2

NO2B

**地址或开关选择**

**常开选择 3 - 开关的 A 半部分**

时钟

NO3A

双节棍 3

数据

NO3B

**常开选择 3 - 开关的 B 半部分**

***图 5-12.** 连接多个双节棍*

![](img/index-141_1.jpg)



请注意，每个双节棍都需要自己的上拉电阻和电源连接。我使用功能名称而非引脚编号来标注 4052，以便你轻松理解其工作原理。不需要连接全部四个双节棍；你可以只使用两个或三个。开关选择线显示来自 Arduino 的引脚 2 和 3，但你可以使用任何引脚。注意，在发送 0x00 并读取数据之前，你需要通过设置这些多路复用选择线来选择要读取哪个双节棍。

距离传感器

距离传感器有几种类型——电容式、超声波式和红外式——然而，在音乐环境中，红外传感器可能是最好的。这是因为电容式距离传感器容易受环境影响，而超声波传感器在尝试使用多个时会受到干扰。



请注意，红外距离传感器不受光线干扰，但它是三者中最可靠的。其工作原理基本上是通过检测反射红外光的角度。最流行的传感器系列由夏普公司制造，有两种基本类型——固定距离和可变距离。固定距离传感器在反射物体距离小于特定距离时输出数字信号。这在许多情况下很有用，但对于音乐应用来说，远不如可变距离传感器有趣。可变距离传感器具有模拟输出，该输出以某种方式与距离相关。我之所以说“以某种方式”，是因为从传感器读取的数据并不像你期望的那样直接。市面上有几乎令人眼花缭乱的多种传感器，它们的零件编号略有不同。我选择用于实验的是 GP2Y0A21YKOF，它能在最远 80 厘米的距离内提供有效读数；其距离/读数曲线图如图 5-13 所示。

***图 5-13.** 电压/距离曲线图*



你首先会注意到曲线图并非线性。实际上，在非常小的距离内，输出随着距离增加而迅速上升，直到约 8 厘米处。此后，输出随着距离增加而下降，起初下降很快，然后逐渐变慢。如果取距离的倒数，曲线图看起来会直得多，如右侧图表所示，但请注意，该图表并未显示极近距离下的任何读数。这意味着，仅通过读取传感器的输出电压，你无法判断距离。例如，假设你读到的输出电压为 1.5V。反射物体可能位于 0.3 厘米或 17 厘米处。这时就需要用到固定距离传感器，或者你可以从机械上确保要测量的物体不会靠近到 8 厘米以内。然而，对于音乐用途来说，这并非大问题。一个你挥挥手就能获得可变信号的控制器，很多时候就足够了。

最大输出电压略高于 3V，这意味着如果你使用普通的模拟输入和测量技术，最大读数将仅为 670 左右。你可以使用一个技巧来增加这个范围，但必须小心。这个技巧是向 Aref 引脚输入一个电压。由于 Arduino Uno 上有一个 3V3 电压输出，你可以直接将它们连接在一起。但是，你必须通过在 setup 函数中包含以下代码来告知 Arduino 该引脚上有外部电压：

analogReference(EXTERNAL);

如果你在未调用该行代码的情况下尝试使用外部 Vref 电压进行模拟读取，可能会因内部生成的参考电压与外部参考电压短路而损坏你的 Arduino。使用 3V3 参考电压时，你仍然可以向模拟输入引脚施加 5V 电压而不会出现任何问题。只是对于任何超过 3.3V 的电压，你都会得到相同的最大读数 1023。使用这个技巧几乎可以使读数的分辨率翻倍，但要注意，在切换到另一个程序时，不要忘记断开 Aref 引脚与 3V3 线路的连接。

我远未穷尽你能获得的各种传感器，但现在是时候看看你可以使用上一节中介绍的一些传感器来制作一些乐器了。我鼓励你制作这些项目的自己版本。这是最好的学习方式。

MIDI 乐器

早在 60 年代中期，固态电子设备刚刚开始进入大众消费市场。

最早出现的乐器之一是 Stylophone。它于 1968 年推出，价格实惠。这与当时的电子管风琴形成了鲜明对比，后者价格几乎相当于一辆小型汽车。Stylophone 由一个触笔组成，用于触碰印刷电路板上的触点，并发出刺耳的音色，这使其非常适合大卫·鲍伊的《Space Oddity》。图 5-14 展示了我父母原版 Stylophone 的照片。

![](img/index-143_1.jpg)



***图 5-14.** Stylophone*

Stylophone 使用一个简单的锯齿波振荡器，声音嗡嗡作响。接下来我要做的是向你展示如何制作一个受 Stylophone 启发的现代乐器——名为 Spoon-o-Phone。

Spoon-o-Phone

顾名思义，Spoon-o-Phone 使用一把勺子来选择音符，就像 Stylophone 中的触笔一样；然而，由于它是一种 MIDI 乐器，它拥有现代声音发生器所有的丰富音色。更重要的是，键盘上没有升号和降号，因为它是一个智能键盘，可以在你喜欢的任何调性中演奏。Spoon-o-Phone 的秘诀在于由导电漆制成的键盘。我使用裸露的导电漆在一块中密度纤维板上画出了一个键盘，当然你也可以使用胶合板。这种漆粘度不高，稠度像牙膏，因此最好的涂抹方法是使用模板。我通过在电脑上设计琴键并打印到纸上制作了一个模板。然后，我用塑封机用的塑料薄膜覆盖纸张，并用锋利的手术刀切出需要涂漆的区域，如图 5-15 所示。

![](img/index-144_1.jpg)

![](img/index-144_2.jpg)



***图 5-15.** 切割模板*

然后，用遮蔽胶带将模板固定在木板上，并用刷子涂抹导电漆，如图 5-16 所示。

***图 5-16.** 通过模板涂漆*

![](img/index-145_1.jpg)



当漆干燥后，我小心地移除模板，对于看起来要翘起的漆，使用手术刀确保其不被撕裂。结果如图 5-17 所示。当漆在模板下渗漏时，我用手术刀将其刮除清理干净。如果再制作一次，我会使用喷胶将模板粘牢。

***图 5-17.** 揭起模板*

最终完成的乐器如图 5-18 所示。图中展示了勺子和选择演奏调性的方式。我使用黑色笔在琴键上方描边，并在螺丝旁边画出了演奏调性指示。

![](img/index-146_1.jpg)

![](img/index-146_2.png)

![](img/index-146_3.png)

![](img/index-146_4.jpg)

![](img/index-146_5.png)

![](img/index-146_6.png)

![](img/index-146_7.png)

![](img/index-146_8.png)

![](img/index-146_9.png)

![](img/index-146_10.png)

![](img/index-146_11.png)

![](img/index-146_12.png)

![](img/index-146_13.png)

![](img/index-146_14.png)

![](img/index-146_15.jpg)

![](img/index-146_16.jpg)

![](img/index-146_17.jpg)

![](img/index-146_18.jpg)



***图 5-18.** 完成的 Spoon-o-Phone*

将其连接到 Arduino 的原理图如图 5-19 所示。

引脚 2

引脚 3

Arduino

引脚 4

（带 MIDI 扩展板）

引脚 5

引脚 6

引脚 7

引脚 8

引脚 9

引脚 10

引脚 11

引脚 12

引脚 13

引脚 19 (A5)

引脚 18 (A4)

引脚 17 (A3)

引脚 16 (A2)

引脚 15 (A1)

+5V

引脚 14 (A0)

Gnd

A

B

C

D

E

F

G

1K

1K

1K

1K

1K

1K

***图 5-19.** Spoon-o-Phone 原理图*



基本上，这是一个非常简单的电路，我将除了一个模拟引脚之外的所有引脚都用作数字输入引脚。勺子连接到地电压，琴键连接到输入引脚，并启用了内部上拉电阻。当勺子触碰琴键时，它使输入变为逻辑 0，软件将其转换为 MIDI 音符开启消息。



这款键盘的智能之处在于，你可以将其设置为产生任何主要调式，而无需实际改变你在 C 大调上的演奏方式。这是通过一个模拟输入实现的，该输入使用鳄鱼夹连接到电阻链中的一个抽头点。然后，软件会将你的演奏内容移调到相应的调式上。

驱动这一切的是软件；如代码清单 5-6 所示。

***代码清单 5-6.*** Spoon-o-Phone 软件

/* MIDI Spoon-o-phone - Mike Cook

* 用于钢琴键的简单下拉输入

* 鳄鱼夹定义调式

*/

const byte keyPins[] = { 15,16,17,18,19,13,12,11,10,9,8,7,6,5,4,3,2}; #A
const byte notes[] = {0,2,4,5,7,9,11,12,14,16,17,19,21,23,24,
26,28,29,31,33,35,36,38,40,41,43,45,47,48};
const int keyThreshold[] = {85, 255, 426, 596, 767, 937, 1024};
const int musicKeyPin = A0; // 调式选择鳄鱼夹输入引脚
const int numberOfKeys = 17;
boolean keyUp[numberOfKeys];
byte channel = 0; // 发送数据的 MIDI 通道
byte octave = 3; // 中央 C 以下两个八度
byte lookUpOffset, keyOffset, playingKey;

void setup(){
Serial.begin(31250); // MIDI 波特率
for(int i=0; i<numberOfKeys; i++){
pinMode(keyPins[i], INPUT_PULLUP);
keyUp[i] = true;
}
playingKey = findKey(); // 1 到 7 对应 A 到 G
keyOffset = notes[playingKey];
lookUpOffset = 7+ (octave * 12);
// 设置使用的音色
controlSend(0, 0, channel); // 设置音色库 0 MSB
controlSend(32, 0, channel); // 设置音色库 0 LSB
programChange(19); // 发送音色编号 - 教堂管风琴
}

void loop(){ #B
boolean key;
for(int i=0; i<numberOfKeys; i++){
key = digitalRead(keyPins[i]);
if(key != keyUp[i]){ // 按键状态改变
if(keyUp[i]) {
midiSend(0x90, lookUpNote(i), 127); // 音符开
}
else {
midiSend(0x80, lookUpNote(i), 0); // 音符关
}
keyUp[i] = key; #C
}
}
}

void midiSend(byte cmd, byte d1, byte d2){
cmd = cmd | channel;
Serial.write(cmd);
Serial.write(d1);
Serial.write(d2);
}

byte lookUpNote(int i){
byte note;
note = notes[i] + lookUpOffset + keyOffset;
return note;
}

byte findKey(){ // 查找当前调式
int i = 0;
int clipVoltage = analogRead(musicKeyPin);
while(keyThreshold[i] < clipVoltage) i++;
i++;
return (byte) i;
}

void controlSend(byte CCnumber, byte CCdata, byte CCchannel) {
CCchannel |= 0xB0; // 转换为控制器消息
Serial.write(CCchannel);
Serial.write(CCnumber);
Serial.write(CCdata);
}

void programChange(byte voice){
Serial.write((byte)0xC0 | channel);
Serial.write(voice);
}

#A 基础音符 -7 (从 G 开始)
#B 检查按键是否按下 - 如果按下则发送 MIDI 消息
#C // 保存按键的新状态

代码首先定义了一个用作输入的引脚编号数组。这是根据我将乐器连接到 Arduino 的方式确定的，以便尽可能整齐地连接排线。你可以通过重新定义这个数组来改变乐器的接线方式。接下来是一个用于确定调式的电压抽头阈值数组。我计算了电阻链中每个节点的电压，并通过将电压乘以 5/1024 将其转换为预期的读数。然后，我将阈值设置为相邻节点读数之间的中间值。软件只在启动时检查这个值，所以如果你想改变调式，只需将夹子移动到另一个节点并按下复位按钮。如果你愿意，可以将这个 `findKey` 函数移到主循环中，但改变调式并非一时兴起之事。

我将音色设置为教堂管风琴，当然，这可以是任何你喜欢的 MIDI 音色。我认为它带来的庄重音色与音符的产生方式形成了鲜明对比。如果你的音源模块使用了通用 MIDI 的扩展，我包含了写入音色库选择控制器通道的调用。其他函数都是你在其他代码中见过的常见函数。请注意，这段代码是复音的；如果你愿意，可以使用两把勺子，每把都连接到一根地线上。使用勺子的好处在于，通过前后快速摇动勺子，可以轻松地在某个音符及其相邻音符上产生颤音。

你可能希望将你在第[4 章](http://dx.doi.org/10.1007/978-1-4842-1721-4_4)中看到的一些 MIDI 技巧（例如“一指奇迹”）整合到这个乐器的软件中。

特雷门琴

特雷门琴以其发明者莱昂·特雷门（Léon Theremin）的名字命名，他于 1928 年获得了该设备的专利。在当时，它的独特之处在于演奏时无需物理接触。演奏者用两只手各自控制一个电场来操纵振荡器。一只手控制音量，另一只手控制音高。你可以使用本章第一部分介绍的 IR 距离传感器来制作一个过得去的特雷门琴。

特雷门琴不是基于音符的乐器，而是使用连续可变的振荡器。虽然你可以通过使用手的离散位置来映射特定音符，使其基于 MIDI 音符，但我希望忠于原始设计。我的想法是，由左手通过音量控制触发一个固定音高的单音，并由延音踏板保持，然后右手控制一个范围宽广的弯音信号。图 5-20 显示了简单的原理图。

Pin 14 (A0)

3V3

Volume

Pitch

Aref

Arduino

with MIDI shield

Pin 15 (A1)

GP2Y0A2YK0F

GP2Y0A2YK0F

47uF

47uF

Gnd

+5V

***图 5-20.** Arduino 特雷门琴*

请注意连接到 Aref 的 3V3。在建立此连接之前上传代码，并在上传任何其他代码之前移除该连接，原因在本章前面的“距离传感器”部分已提及。唯一可能让你感到惊讶的是每个传感器电源上的 47uF 电容。这在数据手册中有提及，是稳定电源以及传感器读数的一个好方法。

原理图并不复杂，让我们来看看代码清单 5-7 中所示的软件。

***代码清单 5-7.*** 特雷门琴

// Theremin - Mike Cook

boolean playing = false;
const byte channel = 0;
const byte baseNote = 72;

void setup(){
Serial.begin(31250); // MIDI 波特率
analogReference(EXTERNAL);
controlSend(0, 0); // 设置音色库 0 MSB
controlSend(32, 0); // 设置音色库 0 LSB
programChange(52); // 发送音色编号
controlSend(101, 0); #A
controlSend(100, 0);
controlSend(6,72); // 设置为 6 个八度
controlSend(38, 0); // 零音分
}

void loop(){
int av1 = 1027 - analogRead(0);
int av2 = 1027 - analogRead(1);
if(av1 <870 && av2 < 870){
if(!playing)noteOn();
else {
trackNote(av2,av1);
}
}
else {
if(playing) noteOff();
}
}

void noteOff(){
playing= false;
noteSend(0x80,baseNote,127); #B
controlSend(64, 0);
}

void noteOn(){
// 音符开 + 延音开
noteSend(0x90,baseNote,127);
controlSend(64, 127);
playing = true;
}

int trackNote(int freq, int volume){
int pb = 0x2000 - (435 - freq);
sendPB(pb);
int vel = volume>> 3;
controlSend(7, vel);
}

void noteSend(byte cmd, byte data1, byte data2) {
cmd = cmd | channel;
Serial.write(cmd);
Serial.write(data1);
Serial.write(data2);
}

void controlSend(byte CCnumber, byte CCdata) {
byte CCchannel = channel | 0xB0; // 转换为控制器消息
Serial.write(CCchannel);
Serial.write(CCnumber);
Serial.write(CCdata);
}

void sendPB(int pb){ #C
Serial.write( (byte)0xE0 | channel);
Serial.write( pb & (byte)0x7f);
Serial.write( (pb>>7) & (byte)0x7f);
}

void programChange(byte voice){
Serial.write((byte)0xC0 | channel);



Serial.write(voice);

}

#A 设置弯音灵敏度

#B 音符关闭 + 延音关闭

#C 发送弯音消息

setup 函数用于设置音色。这次选用的是天堂合唱团音色，但任何持续性的简单音色在这里都能有不错的表现。如果音色的起音（Attack）过强，我发现效果会不太好。不过你可能不同意，所以我鼓励你亲自尝试一下。控制器 100 和 101 用于设置弯音范围，控制器 6 和 38 则用于设置范围——这是一个高达六个八度的范围。

音符开启由音量传感器和频率传感器的读数触发；当两者都被触发时，会发送 MIDI 音符开启和延音开启消息。在演奏过程中，音符会不断被调整；左手通过 CC 7 消息控制音量，右手则发送弯音消息。

**MIDI 空气鼓**

回到传感器部分，我研究过双节棍（Nunchuck）。使用相同的电路，你可以制作一个 MIDI 空气鼓。

双节棍用于触发鼓点，其按钮用于决定四种鼓声中的哪一种被触发。实现此功能的代码如清单 5-8 所示。



***清单 5-8.*** MIDI 空气鼓

```c
/* Nunchuck Air Drums - Mike Cook
* 根据按下的按钮演奏不同的鼓声
*/

#include <I2C.h>

int outbuf[6]; // 用于存储结果的数组
int z_button = 0;
int c_button = 0;
long timeBetweenReads = 2; // 最大读取速度
long timeOfNextRead=0;
boolean yTrig = false;
const byte led = 13;
byte drums[] = { 56, 49, 40, 35}; // 要使用的鼓
byte lastDrum;

void setup () {
  Serial.begin(31250); // MIDI 波特率
  I2c.begin();
  I2c.pullup(0); #A
  I2c.timeOut(500); #A
  I2c.write(0x52, 0x40, 0x00); #A
  pinMode(led,OUTPUT);
  digitalWrite(led,LOW);
  lastDrum = drums[0]; // 用于首次关闭
}

void loop () {
  readNunchuck();
  processResults();
}

void readNunchuck () {
  while(millis() < timeOfNextRead) { } #B
  I2c.read(0x52, 6); // I2c.read(地址, 字节数)
  for(int j=0; j<6; j++){ // 现在逐个获取字节
    outbuf[j] = 0x17 + (0x17 ^ I2c.receive()); // 接收一个字节
  }
  I2c.write(0x52, 0x00); // 发送请求以获取下一个字节
  timeOfNextRead = millis() + timeBetweenReads;
}

void processResults(){
  if( outbuf[3] < 120 && !yTrig) { // 准备触发
    digitalWrite(led,HIGH);
    yTrig = true;
  }
```



```c
  if( outbuf[3] > 160 && yTrig) { // 触发
    digitalWrite(led,LOW);
    noteSend(0x80,lastDrum, 0); // 关闭上一个音符
    lastDrum = drums[outbuf[5] & 0x03];
    noteSend(0x90,lastDrum, 127); #C
    yTrig = false;
  }
}

void noteSend(byte cmd, byte data1, byte data2) {
  cmd = cmd | (byte) 9; // 鼓
  Serial.write(cmd);
  Serial.write(data1);
  Serial.write(data2);
}

// 仅用于测试的函数
void TestProcessResults(){
  if( outbuf[3] < 120 && !yTrig) { // 准备触发
    digitalWrite(led,LOW);
    Serial.println("Armed trigger");
    yTrig = true;
  }
  if( outbuf[3] > 160 && yTrig) { // 触发
    digitalWrite(led,LOW);
    Serial.println("Hit");
    Serial.print("X reading ");
    Serial.print(outbuf[2]);
    Serial.print ("\t Y reading ");
    Serial.println(outbuf[4]);
    yTrig = false;
  }
}

#A 禁用 I2C 上拉，设置半秒超时以防止锁定，并发送初始化握手信号
#B 如果尝试读取过快则等待
#C 尽可能用力敲击
```

基本上，Y 轴读数触发鼓点。当它超过一个阈值时，触发器进入待命状态；当 Y 轴读数下降到另一个阈值以下时，敲击被记录。这确保了触发需要双节棍有大幅度的摆动，并防止意外触发。代码中包含一个未被调用的 `TestProcessResults` 函数；如果你希望在敲击无形鼓时研究其他传感器的读数，可以启用它。你可以利用它来修改触发哪种鼓声，或者如何修改声音，例如应用弯音。

**MIDI 灯光秀**

作为本章的最后一个项目，我想探讨乐器的反面——一个简单的 MIDI 灯光控制器。这允许你通过像编排循环一样在 DAW 中编程来设置灯光序列。该项目仅限于控制八条 LED 灯带，但很容易扩展到更多的灯和更长的灯带。首先来看这个简单的系统。图 5-21 展示了该系统的原理图。



```
Arduino
ULN2803
带 MIDI 扩展板

Pin 2  ---> + LED Strip -
Pin 3  ---> + LED Strip -
Pin 4  ---> + LED Strip -
Pin 5  ---> + LED Strip -
12V 电源 + ---> + LED Strip -
Pin 6  ---> + LED Strip -
Pin 7  ---> + LED Strip -
Pin 8  ---> + LED Strip -
Pin 9  ---> + LED Strip -
Gnd ---> - (所有 LED 灯带的负极)
不要连接
```

***图 5-21.** MIDI 灯光秀*

你会看到它使用了一个 ULN2803，这允许你同时驱动八条 12V LED 灯带。

单个缓冲器可以处理比这更多的电流，但同时点亮所有灯带会超出芯片的功耗承受能力。通过用独立的达林顿缓冲器（如 BD679、TIP101 或类似型号）替换 ULN2803，可以轻松驱动更长的灯带。

LED 灯带很容易供电；你只需将 12V 电源接入一端，另一端接地即可。柔性 LED 灯带可以每三个 LED 一组进行裁剪，并有多种颜色可选。我将八条灯带以扇形排列安装在一块底板上，如图 5-22 所示。

![](img/index-155_1.jpg)



***图 5-22.** LED 灯带*

我用气泡膜覆盖了底板作为扩散器，效果相当不错。软件非常简单；然而，对于这个项目，我使用了 Arduino MIDI 库，作为如何使用其回调函数的示例。这与 Teensy 系统非常相似。你可以从 [`playground.arduino.cc/Main/MIDILibrary`](http://playground.arduino.cc/Main/MIDILibrary) 获取 MIDI 库，其用法如清单 5-9 所示。

***清单 5-9.*** MIDI 灯光秀

```c
// MIDI Light Show - Mike Cook

#include <MIDI.h>

byte led[] = {2,3,4,5,6,7,8,9};

// 要响应的音高范围
byte minPitch = 60, maxPitch = 68;

void setup()
{
  MIDI.begin(1);
  for(int i=0; i<10;i++){
    pinMode(led[i],OUTPUT);
  }
  MIDI.setHandleNoteOn(HandleNoteOn); #A
  MIDI.setHandleNoteOff(HandleNoteOff);
}
```



```c
void loop() {
  MIDI.read();
}

void HandleNoteOn(byte channel, byte pitch, byte velocity){
  if(pitch >= minPitch && pitch <=maxPitch ){
    if(velocity == 0) digitalWrite(led[pitch - minPitch], LOW);
    else digitalWrite(led[pitch - minPitch], HIGH);
  }
}

void HandleNoteOff(byte channel, byte pitch, byte velocity){
  if(pitch >= minPitch && pitch <= maxPitch){
    digitalWrite(led[pitch - minPitch], LOW);
  }
}

#A 将 HandleNoteOn 函数连接到库，以便在接收到 NoteOn 消息时调用它。
```

音符编号 60 到 68 被映射到 `led` 数组中的引脚。代码简单地初始化引脚为输出，并设置回调函数。然后，处理程序根据相应的音符打开或关闭 LED。基本上没有其他内容了。

**总结**

你已经了解了如何将多种传感器用于充当各种 MIDI 乐器。这些项目大多简单、快速且易于实现。为了充分利用本书，我鼓励你制作这些项目的变体和自己的版本；这是一个很好的学习方式。它们都适合初学者。在下一章中，我们将研究一个复杂得多的单一 MIDI 乐器，它绝对不适合初学者。

