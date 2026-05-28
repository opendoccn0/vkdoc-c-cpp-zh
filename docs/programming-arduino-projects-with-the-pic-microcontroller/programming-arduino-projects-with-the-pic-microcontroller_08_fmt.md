# 8. 将蓝牙与 PIR 运动传感器结合使用

在本章中，我们将学习蓝牙通信。我们将研究 `PIC18F4525` 如何使用合适的蓝牙设备从您的手机发送和接收指令。我们将创建一个项目，通过手机控制家中的一些设备。我们还将研究如何使用 `HC-SR501` PIR 运动传感器。我们将对 PIC 进行编程，使其在传感器检测到移动时在 LCD 上显示一条消息。

阅读本章后，您将了解如何使用 `UART`（通用异步收发器）进行串行通信，以及如何使用 PIC 与简单的蓝牙设备 `HC-06` 进行通信。您还将了解如何使用合适的终端软件通过 `AT` 命令对 `HC-06` 进行编程，并能够使用 PIR 运动传感器。

## HC-06 模块

这是我们将在此项目中使用的蓝牙设备。与 `HC-05` 不同，`HC-06` 只能作为从机工作，这意味着它不能发起通信。它可以通过无线蓝牙与主机通信，我们将使用它来连接到我们的手机。我们将使用 PIC 上的 `UART` 模块，使 `HC-06` 能够在手机和 PIC 之间传输数据。`HC-06` 可以在大约 10 米的范围内发送和接收命令及数据。

我们将使用 `HC-06` 的默认设置。但是，如果我们想要更改这些设置，该模块使用 `AT` 命令集；请注意，`AT` 仅代表 `Attention`（注意），以允许我们进行一些更改。我们将在本章后面部分讨论这一点。

### 匹配 5V 与 3.3V

`HC-06` 可以使用标准的 5V 电源供电；然而，其 `TX` 和 `RX` 引脚实际上仅适用于 3.3V。但是，由于 3.3V 仍在 TTL 逻辑“1”的可接受范围内，因此直接将 `HC-06` 的 `TX` 输出连接到 PIC 的 `RX` 输入没有问题。当您将 PIC 的输出（来自 PIC 的 `TX` 引脚）传递到 `HC-06` 的 `RX` 时，会存在问题。这是因为 5V TTL 逻辑需要降低到 3.3V。这可以通过一个简单的分压网络来实现。这在图 8-1 所示的电路图中进行了说明。

![../images/512435_1_En_8_Chapter/512435_1_En_8_Fig1_HTML.jpg](img/512435_1_En_8_Fig1_HTML.jpg)

图 8-1

HC-06 蓝牙设备的电路

分压网络利用的概念是，电路图中电阻 R2（2.2k 电阻）两端的电压可以按如下方式计算：

![$$ {\displaystyle \begin{array}{l}{V}_{R2}=\frac{V_{IN}{R}_2}{R_1+{R}_2}\\ {}\therefore {V}_{R2}=\frac{5\times 2.2{E}³}{1{E}³+2.2{E}³}=\frac{11{E}³}{3.2{E}³}=3.438V\end{array}} $$](img/512435_1_En_8_Chapter_TeX_Equa.png)

这非常接近 `HC-06` 输入端的最大电压 3.3V。

`HC-06` 可以通过您开发的应用程序或现成的应用程序与手机进行无线通信。有多种手机应用程序可用于测试此设置。我在本项目中使用的是名为“Bluetooth Terminal”的应用程序。

### HC-06 的默认设置

`HC-06` 具有以下默认设置：

*   名称：`linvar`

*   密码：`1234`（或 `0000`）

*   类型：从机

*   波特率：`9600`，8 个数据位，无奇偶校验，1 个停止位

板上还有一个 LED，当模块未与设备配对时，该 LED 会反复闪烁。一旦模块配对成功，LED 将保持常亮。

### HC-05 蓝牙模块

另一种常见的蓝牙模块是 `HC-05`。你可以轻松区分 `HC-05` 和 `HC-06`，因为两者主要的物理区别在于 `HC-06` 只有四个端子，并且上面没有按钮。见图 8-2。

`HC-05` 模块可用于通过 `SPI` 或 `UART` 模块与 PIC 或任何设备进行通信。它还支持通过 USB 进行通信。

`HC-05` 模块的引脚如下：

1.  **VCC**。这是正电源引脚，电压为 5V。请注意，该模块自带板载 3.3V 稳压器。
2.  **GND**。这是接地引脚。
3.  **TXD**。这是模块的输出引脚，应连接到 `UART` 的 `RX` 引脚。
4.  **RX**。这是模块的输入引脚，应连接到 `UART` 的 `TX` 引脚。
5.  **EN**。这是使能引脚。当此引脚连接到 `VCC` 时，模块始终处于使能状态。如果此引脚连接到 `GND`，则模块被禁用。请注意，如果此引脚悬空（称为浮空），通常会上拉至高电平，因此模块会被使能，但强烈不建议这样做。
6.  **STATE**。这是一个状态指示引脚。当模块未连接到任何设备时，此引脚为低电平。当模块与任何设备配对时，此引脚变为高电平。此外，还有一个板载 LED，当模块未与设备配对时会反复闪烁。

模块上有一个按钮，用于将模块配置为 `AT` 命令模式。

`HC-05` 蓝牙模块可以配置为两种工作模式：

*   **命令模式**。在此模式下，可以发送 `AT` 命令来配置模块的各种设置和参数，例如：
    *   固件信息
    *   更改 `UART` 波特率
    *   更改模块名称
    *   将其设置为主设备或从设备（等等）
*   关于 `HC-05` 模块的一个重要点是，它可以在通信对中配置为主设备或从设备。要选择其中一种模式，您需要激活命令模式并发送相应的 `AT` 命令。
*   **数据模式**。在此模式下，模块用于与其他蓝牙设备通信（即，数据传输在此模式下进行）。

`HC-05` 具有以下默认设置：

![../images/512435_1_En_8_Chapter/512435_1_En_8_Fig2_HTML.jpg](img/512435_1_En_8_Fig2_HTML.jpg)

图 8-2

HC-05 和 HC-06 蓝牙模块

*   名称：`HC-05`
*   密码：`1234`（或 `0000`）
*   类型：从设备
*   模式：数据
*   波特率：`9600`，8 个数据位，无校验位，1 个停止位

### 通过 HC-06 将 PIC 连接到手机

我们将看到的第一个程序将使用 `HC-06` 模块，让我们的 PIC 能够与手机通信。该项目的思路是，我们在房屋外部连接了三组灯。我们在屋外设置了一个 PIC，它将通过 `HC-06` 接收来自手机的指令，以控制这三组灯（代码清单 8-1）。该程序的电路图如图 8-1 所示。

## 代码清单 8-1

```c
/*
 * 文件:   blueToothControlProg.c
 * 作者: H. H. Ward
 * 为 PIC18f4525 编写
 * 创建于 2021 年 5 月 12 日, 13:38
 */
//一些包含文件
#include 
#include 
//一些定义
#define DecLights       PORTDbits.RD7
#define IceLights       PORTDbits.RD6
#define FloLights       PORTDbits.RD5
//一些变量
unsigned char n, deviceValue;
//一些子程序
void delay (unsigned char t)
{
  for (n = 0; n < t; n ++)
  {
    TMR0 = 0;
    while (TMR0 < 255);
  }
}
void sendDeviceChar(char byte)
{
  TXREG = byte;
  while(!TXIF);
  while(!TRMT);
}
void sendDeviceString(const char* string)
{
  while(*string)
    sendDeviceChar(*string++);
}
void broadcastDevice()
{
  TXREG = 13;
  delay (30);
}
char receiveDeviceChar()
{
  while (!RCIF);
  if(OERR)
  {
    CREN = 0;
    CREN = 1;
  }
  if(RCIF==1) return RCREG;
  else return 0;
}
void main(void)
{
  PORTA = 0;
  PORTB = 0;
  PORTC = 0;
  PORTD = 0;
  TRISA = 0X01;
  TRISB = 0x00;
  TRISC = 0b10000000;
  TRISD = 0x00;
  ADCON0 = 0x00;
  ADCON1 = 0x0F;
  OSCTUNE = 0b10000000;
  OSCCON = 0b01110000;
  T0CON = 0b11000111;
  TXSTA = 0b00100000;
  RCSTA = 0b10010000;
  BAUDCON = 0b00000000;
  SPBRG  =12;
  sendDeviceString("准备就绪");
  sendDeviceChar (0x0A);
  sendDeviceString("等待您的指令");
  sendDeviceChar (0x0A);
  sendDeviceString("按 0 关闭装饰灯");
  sendDeviceChar(0x0A);
  sendDeviceString("按 1 打开装饰灯");
  sendDeviceChar (0x0A);
  sendDeviceString("按 2 关闭冰灯");
  sendDeviceChar(0x0A);
  sendDeviceString("按 3 打开冰灯");
  sendDeviceChar (0x0A);
  sendDeviceString("按 4 关闭花灯");
  sendDeviceChar(0x0A);
  sendDeviceString("按 5 打开花灯");
  sendDeviceChar (0x0A);
  while(1)
  {
    deviceValue = receiveDeviceChar();
    if ( deviceValue == '0')
    {
      DecLights = 0;
      sendDeviceString("装饰灯关闭");
      sendDeviceChar (0x0A);
    }
    if (deviceValue == '1')
    {
      DecLights = 1;
      sendDeviceString("装饰灯打开");
      sendDeviceChar(0x0A);
    }
    if (deviceValue == '2')
    {
      IceLights = 0;
      sendDeviceString("冰灯关闭");
      sendDeviceChar(0x0A);
    }
    if (deviceValue == '3')
    {
      IceLights = 1;
      sendDeviceString("冰灯打开");
      sendDeviceChar(0x0A);
    }
    if (deviceValue == '4')
    {
      FloLights = 0;
      sendDeviceString("花灯关闭");
      sendDeviceChar(0x0A);
    }
    if (deviceValue == '5')
    {
      FloLights = 1;
      sendDeviceString("花灯打开");
      sendDeviceChar(0x0A);
    }
  }
}
```

### HC-06 程序说明

## UART

`PIC 18f4525` 有两个 UART；要更全面地分析 UART 的工作原理，请阅读第 11 章，该章探讨了 UART 的使用。在本章中，我们将学习如何设置控制寄存器来使用 UART。UART 代表通用异步收发传输器。

### 清单 8-1 分析

该程序的主要原理是：PIC 通过 HC-06 向手机发送消息，请求手机告知 PIC 应执行的操作。随后，手机只需向 PIC 发送一个介于 0 到 5 之间的数字。PIC 将这些数字解读为六条指令之一并执行。

第 1 至 9 行是之前已介绍过的标准指令。

第 10 至 13 行定义了一些有用的短语，用于表示各个开关的实际输入状态。

第 14 和 15 行声明了程序中将要使用的一些变量。

第 17 至 24 行声明了标准的变量延时子程序。

第 25 行 `void sendDeviceChar(unsigned char byte)`

该行创建了一个子程序，用于通过 `PIC18f4525` 的 `UART1` 向连接的设备发送单个字符。该子程序期望接收一个类型为“unsigned char”的值。这意味着我们可能期望接收一个介于 0 到 255 之间的值。该值将被复制到局部变量“byte”中。

第 27 行 `TXREG = byte;`

该行将变量 `byte` 中的数据复制到 UART 的 `TXREG` 中。这将启动向连接到 UART 的设备发送数据的过程。在本例中，该设备是蓝牙模块 `HC-06`。术语 `TXREG` 代表发送寄存器。术语 TX 代表发送。`TXIF` 代表发送中断标志。

第 28 行 `while (!TXIF);`

该行使 PIC 等待，直到 UART 的中断标志 `TXIF` 变为逻辑“1”。只有当 `TXREG` 的内容被移入 UART 的 `TSR` 移位寄存器后变为空时，该标志才会变为逻辑“1”。

第 29 行 `while (!TRMT);`

该行使 PIC 等待，直到发送位 `TRMT` 变为逻辑“1”。当数据的最后一位已从 `TSR`（UART 发送移位寄存器）中移出时，该位将变为逻辑“1”。

通过这种方式，这两条指令使 PIC 等待，直到 UART 成功将数据传输到与其连接的设备。

第 31 行 `void sendDeviceString(unsigned char*string)`

该行创建了一个子程序，用于向连接到 UART 的设备发送一个字符串。该子程序期望接收字符串第一个字符在数组中临时存储位置的地址。该地址被存储在局部指针 `*string` 中。

## 代码行分析

**第 33 行** `while (*string)`

该行创建了一个测试条件，只要指针 `*string` 没有指向数组中包含空字符的地址，该条件就为真。“空”字符表示字符串的结束。

**第 34 行** `sendDeviceChar (*string++);`

该行使 PIC 调用子程序 `sendDeviceChar`。指针 `*string` 当前指向的字符将被发送到该子程序。这将是需要发送的字符串中的第一个字符。末尾的“++”表示当 PIC 从子程序返回时，它将递增指针 `*string` 的值。通过这种方式，指针将指向字符串中下一个需要发送的字符。

此过程将持续进行，直到指针指向表示字符串结束的“空”字符。该空字符不会被发送。

**第 36 行** `void broadCastDevice ()`

该行创建了一个子程序，用于向设备发送 CR（回车）字符。某些蓝牙设备可能需要此字符来强制它们向主设备发送字符。

**第 38 行** `TXREG = 13;`

这是 CR 字符对应的十进制 ASCII 值。数值 `13` 是十进制数。请注意，十进制是 MPLABX 的默认进制，我们并未通过添加 `0X`（十六进制）或 `0b`（二进制）来更改进制。

**第 39 行** `delay (30);`

该行调用延时子程序，并将值 `30` 发送给局部变量 `t` 进行复制。这将产生大约 1 秒的延时。这是为了让设备在接收到 CR 字符后有时间稳定下来。

**第 41 行** `char receiveDeviceChar()`

这将创建一个子程序，用于从连接到 UART 的设备接收一个字符。在本例中，该设备将是 HC-06，它已接收到需要从手机传递给 PIC 的字节。

该子程序期望在完成时将一个 `char` 类型的变量发送回程序。

**第 43 行** `while (!RCIF);`

这简单地让 PIC 等待，直到 UART 的接收中断标志 (`RCIF`) 变为高电平。当它的 `RXREG` 被数据填满时，就会发生这种情况。请注意，程序并未使用中断，因此我们仅将此中断标志用作 UART 已从 HC-06 接收到数据的信号。

**第 44 行** `if (OERR)`

此测试用于检查 UART 的 `OERR` 位是否已被设置为逻辑“1”。如果发生溢出错误，就会发生这种情况。第 45 至 48 行的指令是当 `OERR` 位被设置时 PIC 应执行的操作。

**第 46 行** `CREN = 0;`

这将禁用 UART 接收功能。这将清除 `OERR` 位。

**第 47 行** `CREN = 1;`

这将重新启用 UART 接收功能。

**第 49 行** `if (RCIF == 1) return RCREG;`

术语 `RCIF` 代表接收中断标志，`RCREG` 是 PIC 中的接收寄存器。

此测试用于检查 `RCIF` 标志位是否已变为逻辑“1”。当 `RCREG` 被来自连接到 UART 的设备的数据填满时，就会发生这种情况。

如果该标志已被设置，则 PIC 将执行此指令的 `return RCREG` 部分。这将使 PIC 跳出子程序，并将 `RCREG` 中的数据发送回主程序。您应该注意，当我们设置此子程序时，我们使用关键字 `char` 而不是通常的 `void`。这是因为我们知道要发送一个字节的数据回主程序。还要注意，当我们调用此子程序时，我们将在调用指令的开头插入我们想要加载此字节的变量。第 89 行的指令就是一个例子。

**第 50 行** `else return 0;`

这是当前面的测试结果为假时 PIC 应执行的操作。它简单地结束子程序并将值 `0` 发送回调用它的地方。

第 52 行创建主循环，第 54 至 66 行照常设置 PIC 的 SFR。

**第 67 行** `TXSTA = 0b00100000;`

我们将使用 UART 与 HC-06 通信。这意味着我们必须设置 UART 以供使用。此指令通过将第 5 位设置为逻辑“1”来启用 UART 的发送功能。

**第 68 行** `RCSTA = 0b10010000;`

这将第 7 位设置为逻辑“1”，从而启用串行端口并相应地设置通过 `RX` 和 `TX` 引脚的数据方向。它还将第 4 位设置为逻辑“1”，从而启用 UART 从外部设备接收数据。

**第 69 行** `BAUDCON = 0b00000000;`

这将此 SFR 中的所有位设置为逻辑“0”。更重要的是，它将 `BRG16` 位设置为逻辑“0”，从而将 BRG（波特率发生器）设置为在八位模式下工作。这意味着波特率寄存器对的高字节 `SPRGH` 被忽略。这将在第 11 章中详细解释。

**第 70 行** `SPBRG = 12;`

这将加载 `SPBRG`，即存储 BRG 数字的寄存器对的低字节。在第 69 行中，我们告诉 PIC 忽略高字节，因此正是此寄存器（`SPBRG` 寄存器）中的值设置了 UART 的波特率。第 11 章详细说明了波特率是什么以及我们如何设置它。现在，您应该知道此值 `12` 将波特率设置为 9600。这与 HC-06 的波特率相同。

**第 71 行** `sendDeviceString (“Ready to go”);`

这将调用子程序，通过 HC-06 向手机发送一串字符；这些字符已准备好发送。请注意，PIC 实际发送的是消息中每个字符的 ASCII 码。

**第 72 行** `sendDeviceChar (0X0A);`

这将调用子程序，通过 HC-06 向手机发送单个字符。要发送的字符是回车符的 ASCII 字符，因此会将手机上的显示移动到下一行的开头。

第 73 至 86 行只是向手机发送更多的字符串和回车符。这些用于向用户显示他们需要通过 HC-06 向 PIC 发送哪个数字，以打开和关闭三组灯。

第 87 至 126 行设置了一个无限循环，以便 PIC 持续仅执行以下指令。

**第 89 行** `deviceValue = receiveDeviceChar ();`

这将调用子程序 `receiveDeviceChar`，该子程序使 PIC 检查是否有来自手机的消息。它会把结果（将从子程序返回）加载到变量 `deviceValue` 中。我们将测试此变量中的值如何用于确定 PIC 被指示执行的操作。在第 11 章中，我们将研究在 UART 接收数据时使用中断。

**第 90 行** `if (deviceValue == ‘0’);`

这是六个“如果这样，则那样做”类型的测试中的第一个，用于确定 PIC 被指示执行的操作。此测试用于检查变量 `deviceValue` 中的值是否为 `‘0’`。如果是，则测试结果为真，PIC 必须执行左花括号和右花括号之间列出的行。如果该值不是 `‘0’`，则 PIC 必须继续执行第 96 行的下一个测试。

**第 92 行** `DecLights = 0;`

这简单地将逻辑“0”加载到 `PORTD` 的第 7 位（已在第 11 行定义为标签 `DecLights`），并关闭其中一组灯。

**第 93 行** `sendDeviceString (“Declights off”);`

这将调用子程序 `sendDeviceString`，并通过 HC-06 向手机发送短语 `“Declights off”`。

**第 94 行** `sendDeviceChar (0X0A);`

这将调用子程序，通过 HC-06 向手机发送单个字符。要发送的字符是回车符的 ASCII 字符，因此会将手机上的显示移动到下一行的开头。

第 102 至 125 行重复了前面的过程，但针对其他五个可能的值及其各自的操作。

我希望这个分析能帮助您理解这个程序是如何工作的。请注意，我没有包含带有左花括号和右花括号的行，因为我希望到现在您已经明白它们为什么是必需的以及它们是如何工作的了。

### 一个重要区别

在结束本分析之前，我觉得有必要澄清一下当前程序中 PIC 使用 `receiveDeviceChar` 子程序时会发生什么——目前它一直在持续调用该子程序，即使没有向 PIC 发送任何命令也是如此。

在第 50 行，我们看到`else`指令将返回值 0。你可能会问，问题在于第 90 行我们规定如果`deviceValue`是'0'，就应该关闭`declights`。那么，为什么当没有按下按钮且子程序返回 0 时，这种情况没有发生呢？这个子程序肯定会不断地将 0 发送回来，并加载到变量`deviceValue`中。之所以没有关闭`declights`，是因为 0 和'0'并不相同。我并非忘记添加引号。在第 50 行，我们将变量`deviceValue`加载为十进制值 0，即二进制下的`0b00000000`。这实际上是 ASCII 码中的“空字符”，而不是数值'0'的 ASCII 码。从某种意义上说，“空字符”告诉 PIC 不执行任何操作，这意味着 PIC 不会响应`0b00000000`（即“空字符”）。而在第 90 行，我们实际查找的是数字或数值'0'的 ASCII 码，它在八位二进制中表示为`0b00110000`；请参见附录中的 ASCII 表。这是一个非常细微但极其重要的区别。希望这个解释能消除你（如果有的话）的这个小疑虑。如果你没有这个疑虑，那么我希望它能加深你对 ASCII 的理解。另外，当我们查看使用中断的清单 8-2 时，这不会成为问题。

我希望，尽管这个程序只是简单地控制灯的开关，但它很容易进行改造。灯只是输出设备，因此你完全可以将输出改为，比如说，控制你车道大门的电磁锁，以及驱动大门打开或关闭的电机。这样一来，你就可以用手机打开你的大门，或者任何其他东西，比如你卧室的门。这个程序会变得有趣得多。

## 使用手机 APP 蓝牙终端

有很多应用程序可以将你的手机连接到蓝牙设备。我将使用蓝牙终端 HC-05。我认为这个应用程序相当直观易懂。因此，我将跳过如何使用该应用程序的说明，直接进入向 HC-06 写入命令的环节。

### 更改 HC-06 的 PIN 码

由于我们将使用 HC-06 来控制家中的一些灯光等设备，我们需要增加一些安全性。这是为了确保只有我们，而不是路过的陌生人，能够控制我们的 HC-06 以及与之相连的设备。实现这一目标的最简单方法是更改连接到我们 PIC 的 HC-06 模块的 PIN 码。以下部分将向你展示如何将 HC-06 连接到笔记本电脑，并使用 Tera Term 或 PuTTY 终端软件更改 PIN 码。

将 HC-06 连接到笔记本电脑或 PC 的方法取决于它是否具有串行 COM 端口。大多数现代笔记本电脑没有这个端口，因此你需要一个 USB 转串口适配器。有几种模块可以用来连接到笔记本电脑的 USB 端口，并与 HC-06 或 HC-05 蓝牙模块通信。这将使你能够通过 Tera Term 或 PuTTY 等终端软件对 HC-06 进行编程。我将讨论如何使用 USB 转串口模块，并分别使用 Tera Term 和 PuTTY 对 HC-06 进行编程。

图 8-3 所示的 Moyina USB 转串口转换器是你可以使用的一种模块。它采用原装 FTDI USB UART IC 'FT232RL'。它提供 TX、RX、CTS、RTS、VCC 和 GND 引脚，所有这些引脚均可提供 TTL 逻辑电平或 3.3V 逻辑电平。这使得它成为一个非常有用的接口，可以让 PC 上的终端软件与任何 UART 设备通信，例如你的 PIC 微控制器或 HC-06/05 模块。

在本章中，我们将使用它来编程我们的 HC-06 蓝牙模块。由于该模块工作在 3.3V 逻辑电平，因此我们必须将 Moyina 设置为 3.3V 逻辑电平。模块上有一个开关可以让我们选择，但要注意，将其切换到 3.3V 可能并不明智。你必须了解的另一个问题是，Moyina 模块的 TX 是输出端，它将连接到 HC-06 的 RX 引脚（输入端）。同样，Moyina 模块的 RX 是输入端，它将接收来自 HC-06 的 TX 信号。

但是，你不能将 USB 转串口转换器设置为 3.3V VCC。你需要确保它设置为 5V VCC，以便能够为 HC-06 提供其所需的 5V 电源。这意味着 RX 和 TX，以及 RTS 和 CTS，都将处于 TTL 5V 逻辑电平。这意味着 USB 串口转换器的 TX 输出必须通过电阻分压网络，将 5V 电压降至 3.3V，然后才能馈送到 HC-06 的 RX 输入端。这种方法的正确连接方式如图 8-3 所示。请注意，USB 转串口转换器已切换到 5V VCC。

![../images/512435_1_En_8_Chapter/512435_1_En_8_Fig3_HTML.jpg](img/512435_1_En_8_Fig3_HTML.jpg)

图 8-3

将 HC-06 连接到笔记本电脑的设置

按照图 8-3 所示连接好 HC-06 后，我们可以使用终端软件 Tera Term 或 PuTTY，通过 AT 命令对 HC-06 进行编程。以下是对如何以这种方式编程 HC-06 的描述。

### 使用 AT 命令

所有命令都必须用大写字母书写。输入命令的时机至关重要。时间限制约为 1 秒。这意味着你必须在 1 秒内在你使用的终端软件中键入完整的命令。如果只是简单的`AT`命令，这还不算太难。但对于任何其他命令，这都非常困难。一种解决方法是使用允许你在将命令发送到设备之前键入完整命令的终端软件，例如 Arduino 环境中的串口监视器。然而，我们将使用 PuTTY 或 Tera Term 作为我们的终端程序。这些程序可以从互联网上免费下载。这两个终端程序不允许我们在发送命令之前键入完整的命令。因此，为了解决这个 1 秒的时间问题，我们将在文字处理软件中编写要发送给设备的命令，然后将它们复制并粘贴到终端软件中。记事本就可以胜任，但我会使用 Word。

我们可以使用的 AT 命令列于表 8-1 中。

表 8-1

HC-06 的 AT 命令

| 命令 | 说明 |
| --- | --- |
| `AT` | 此命令仅用于检查你是否正确连接到设备。你应该会收到响应 OK |
| `AT+VERSION` | 此命令将得到以下响应：`LinvorV1.n`（n 是版本号） |
| `AT+BAUDx` | 使用此命令，你可以更改设备的波特率。你应该用下表中与你所需波特率对应的数字替换'x'。你将收到的响应是：`OK(你选择的波特率)` |
| `AT+NAMExxxxxxx` | 此命令允许你更改设备名称，其中用你想要的名称替换 xxxxx。你将收到的响应是：`OKsetname.........` |
| `AT+PINxxxx` | 此命令允许你更改 HC-06 的密码。你应该用你想要的四位 PIN 码数字替换'xxxx'。响应将是：`OKsetpin` |
| 如果版本号大于 5，则可以使用以下命令。 |  |
| `AT+PO` | 这些命令允许你选择所需的奇偶校验类型。PO 表示奇校验（Parity ODD）。你将收到的响应是：`OK ODD` |
| `AT+PE` | PE 表示偶校验（Parity Even）。你将收到的响应是：`OK EVEN` |
| `AT+PN` | PN 表示无校验（Parity None）。你将收到的响应是：`OK NONE` 注意，奇偶校验是一种验证传输和接收数据的基本方法。 |

#### 使用 Tera Term 修改 PIN 码

我们将介绍的第一种方法是使用 Tera Term 软件。你应该已经将 HC-06 连接到 USB 串口转换器，如图 8-3 所示。现在将 USB 插入电脑或笔记本电脑的空闲 USB 端口。然后启动 Tera Term 软件，点击串口选项后，你应该会看到如下界面（见图 8-4）。

![../images/512435_1_En_8_Chapter/512435_1_En_8_Fig4_HTML.jpg](img/512435_1_En_8_Fig4_HTML.jpg)

图 8-4

Tera Term 中的 COM 端口

如果你的 Tera Term 版本不同，且未能找到你连接 USB 转串口转换器所用的 COM 端口，则需要运行 Windows 的“设备管理器”来查找该端口。根据你使用的 Windows 版本，你可以将鼠标悬停在任务栏的 Windows 图标上，然后右键单击，即可找到“设备管理器”。此时会弹出一个窗口，其中包含启动“设备管理器”的选项。运行“设备管理器”后，你应该会看到如下窗口（见图 8-5）。然后向下浏览选项，找到端口（COM 和 LPT）选项。如图 8-5 所示。

![../images/512435_1_En_8_Chapter/512435_1_En_8_Fig5_HTML.jpg](img/512435_1_En_8_Fig5_HTML.jpg)

图 8-5

显示 COM 端口连接的设备管理器窗口

我们将向 HC-06 发送以下命令：

`AT`

`AT+VERSION`

`AT+PINXXXX`

第一个命令仅用于确认我们与`HC-06`的连接是否成功。响应应如图 8-6 所示（即`OK`）。为此，你必须将字符`AT`复制到剪贴板。要将此命令粘贴到`Tera Term`中，只需将鼠标光标定位在屏幕第一行的开头，然后单击鼠标右键。如果像我一样，你将`Tera Term`设置为不使用本地回显（即`Tera Term`软件不会在屏幕上显示你发送的命令），那么你将看不到`AT`命令，但稍等片刻后，你应该会看到显示`OK`字样。这是由`HC-06`发送的，因此确认通信正常。如图 8-6 所示。

![../images/512435_1_En_8_Chapter/512435_1_En_8_Fig6_HTML.jpg](img/512435_1_En_8_Fig6_HTML.jpg)
图 8-6 来自`HC-06`的`OK`响应

现在，如果你复制并粘贴`AT+VERSION`命令，你将得到如图 8-7 所示的响应。请注意，为了保持显示界面整洁，我在发送新命令前让`Tera Term`软件清除了屏幕。如果你不清除，屏幕上会显示两个`OK`，因为之前的`OK`仍然存在。

![../images/512435_1_En_8_Chapter/512435_1_En_8_Fig7_HTML.jpg](img/512435_1_En_8_Fig7_HTML.jpg)
图 8-7 来自`HC-06`的下一个响应

现在，要更改`HC-06`的 PIN 码或密码，你需要复制并粘贴以下命令：`AT+PINXXXX`。你必须将“XXXX”替换为你选择的四位数字。同样，我在发送此命令前清除了显示。`HC-06`将如图 8-8 所示进行响应。

![../images/512435_1_En_8_Chapter/512435_1_En_8_Fig8_HTML.jpg](img/512435_1_En_8_Fig8_HTML.jpg)
图 8-8 更改 PIN 码

至此，我们已经更改了 PIN 码，这样即使其他人发现`HC-06`是附近的蓝牙设备，也无法与之配对，因为他们不知道 PIN 码。

接下来，我们将考虑如何更改`HC-06`的名称，并看看会发生什么——仅仅是因为我们可以这样做。为此，我们必须复制以下命令并粘贴到`Tera Term`软件中：

`AT+NAME ........`

请注意，我们必须将点号 ..... 替换为我们想要为`HC-06`命名的任何名称。当你将其粘贴到软件中时，你将得到如图 8-9 所示的响应。

![../images/512435_1_En_8_Chapter/512435_1_En_8_Fig9_HTML.jpg](img/512435_1_En_8_Fig9_HTML.jpg)
图 8-9 更改名称

现在，当你将`HC-06`与手机配对并连接时，你将在手机屏幕上看到显示的名称。请注意，你需要输入正确的 PIN 码才能将手机与`HC-06`配对。

### 使用 `PuTTY` 对 `HC-06` 进行编程

你可以用来让笔记本电脑充当终端的另一款软件是`PuTTY`。它可以从互联网上免费下载。

首次打开时，你应该选择串口选项，并按图 8-10 所示进行设置。

![../images/512435_1_En_8_Chapter/512435_1_En_8_Fig10_HTML.jpg](img/512435_1_En_8_Fig10_HTML.jpg)
图 8-10 设置`PuTTY`与`HC-06`通信

请注意，你应该确认 USB 转串口模块连接到了哪个端口。正确设置好软件后（如图 8-10 所示），应点击“打开”选项。将出现如图 8-11 所示的终端屏幕。

![../images/512435_1_En_8_Chapter/512435_1_En_8_Fig11_HTML.jpg](img/512435_1_En_8_Fig11_HTML.jpg)
图 8-11 `PuTTY`的初始屏幕

现在，你应该像使用`Tera Term`软件时那样，剪切并粘贴`AT`命令。你应该会得到相同的响应。

但是，我必须补充一点，有时这种方法不起作用。可能是由于时间延迟，但我不确定。因此，你可能需要使用`Tera Term`软件。不过，在下一节中，我们将探讨一种更可靠的方法。

## 使用 `PIC` 微控制器通过 AT 指令对 `HC-06` 进行编程

希望你现在正在快速成为一名`PIC`嵌入式程序员。另外，正如我所发现的，终端软件有点不可靠。我认为我们应该尝试一种替代方法。因此，在本程序中，我们将了解如何通过从`PIC`发送 AT 指令来配置`HC-06`。这样，我们就不需要`Tera Term`或`PuTTY`软件了。程序清单如清单 8-2 所示。

## 清单 8-2 使用你的 PIC 微控制器向 HC-06 写入 AT 指令

```c
1.   /*这是一个使用 PIC 18F4525 向 HC-06 发送 AT 指令的程序
2.   由 H H Ward 编写，日期为 12/05/21。
3.   它使用 LCD 显示 HC-06 对发送给它的指令的响应
4.   */
5.   #include 
6.   #include 
7.   #include 
8.   unsigned char lcdData, lcdTempData, rsLine, datain, dataout, olddatain = 0, newdatain = 0;
9.   unsigned char n, count, m;
10.   unsigned char mess[30], *messpointer;
11.   #define repeatButton PORTCbits.RC0
12.   #define incButton   PORTCbits.RC1
13.   #define decButton   PORTCbits.RC2
14.   #define setButton   PORTCbits.RC3
15.   #define RTS PORTDbits.RD0
16.   #define CTS PORTDbits.RD1
17.   void shortdelay ()
18.   {
19.   TMR0 = 0;
20.   while (TMR0 < 255);
21.   }
22.   void debounce ()
23.   {
24.   TMR0 = 0;
25.   while (TMR0 < 100);
26.   }
27.   void delay (unsigned char t)
28.   {
29.   for (n = 0; n < t; n ++)
30.   {
31.   TMR0 = 0;
32.   while (TMR0 < 255);
33.   }
34.   }
35.   void sendDeviceString(const char* meshw)
36.   {
37.   while(*meshw)
38.   {
39.   TXREG = (*meshw++);
40.   shortdelay ();
41.   }
42.   }
43.   void showResponse ()
44.   {
45.   count = 0;
46.   while (count == 0);
47.   for (n = 0; n <count; n++)
48.   {
49.   lcdData = mess[n];
50.   lcdOut ();
51.   }
52.   }
53.   char receiveDeviceChar(void)
54.   {
55.   while (!RCIF);
56.   if(OERR)
57.   {
58.   CREN = 0;
59.   CREN = 1;
60.   }
61.   if(RCIF==1) return RCREG;
62.   else return 0;
63.   }
64.   void interrupt  isr1 ()
65.   {
66.   if (PIR1bits.RCIF == 1)
67.   {
68.   RCIF = 0;
69.   mess[count]=RCREG;
70.   count++;
71.   }
72.   }
73.   void main ()
74.   {
75.   PORTA = 0;
76.   PORTB = 0;
77.   PORTC = 0;
78.   PORTD = 0;
79.   TRISA = 0b00010000;
80.   TRISB = 0x00;
81.   TRISC = 0b10000001;
82.   TRISD = 0x02;
83.   ADCON0 = 0x00;
84.   ADCON1 = 0x0F;
85.   OSCCON = 0b01110000;
86.   OSCTUNE = 0b10000000;
87.   T0CON = 0b11000111;
88.   INTCON = 0b11000000;
89.   PIE1bits.RC1IE = 1;
90.   TXSTA = 0b00100000;
91.   RCSTA = 0b10010000;
92.   BAUDCON = 0b00000000;
93.   SPBRG = 12;
94.   messpointer = mess;
95.   setUpTheLCD ();
96.   clearTheScreen ();
97.   writeString ("Coded transmit");
98.   line2 ();
99.   while (1)
100.   {
101.   while (!repeatButton);
102.   debounce ();
103.   while (repeatButton);
104.   sendDeviceString ("AT");
105.   shortdelay ();
106.   showResponse ();
107.   while (!repeatButton);
108.   debounce ();
109.   while (repeatButton);
110.   clearTheScreen ();
111.   sendDeviceString ("AT+VERSION");
112.   shortdelay ();
113.   showResponse ();
114.   while (!repeatButton);
115.   debounce ();
116.   while (repeatButton);
117.   clearTheScreen();
118.   sendDeviceString ("AT+NAMEherb");
119.   shortdelay ();
120.   showResponse ();
121.   while (!repeatButton);
122.   debounce ();
123.   while (repeatButton);
124.   clearTheScreen();
125.   sendDeviceString ("AT+PIN5653");
126.   shortdelay ();
127.   showResponse ();
128.   delay (10);
129.   }
130.   }
```

### 对清单 8-2 的分析

本程序的设计思路是，当你想要更改 HC-06 的设置时运行它。然后，你可以运行清单 8-1 中的程序，使用你的手机和 HC-06 来控制家中的某些设备。

该程序使用了一个中断，每当 PIC 的 UART 从 HC-06 接收到数据时，该中断就会被触发。PIC 将接收到的数据是 HC-06 对 PIC 发送的 AT 指令的预期响应。由于这些数据可能是一个字符串，因此程序使用了一个名为 `mess` 的数组来存储 PIC 接收到的字符。然后，我们将在这些响应到达时将其显示在 LCD 上。

第 1 到 16 行是我们之前见过的常规注释、包含文件、定义和变量类型指令。

第 17 到 21 行创建了一个大约 33 毫秒的短延时，用于给 HC-06 时间响应 PIC 发送的指令。

第 22 到 26 行创建了去抖动子程序，用于在按下开关后让开关输入稳定下来。这是为了确保我们不会看到输入多次变为逻辑 '1'。

第 27 到 34 行创建了常规的可变延时。

第 35 到 42 行创建了 `void sendDeviceString(const char* meshw)` 子程序，用于向 HC-06 发送一个字符串。我们在清单 8-1 中已经分析过这个子程序；唯一的区别是我更改了指针的名称。

第 43 行 `showResponse ()`

这将创建一个子程序，让 PIC 在 LCD 上显示来自 HC-06 的响应。

第 45 行 `count = 0;`

这将变量 `count` 加载为值 0。这为接下来的 while 循环准备好了该变量。

第 46 行 `while (count == 0);`

# 程序执行流程分析

初看之下，这条指令似乎不正确。因为我们在第 45 行将 `count` 设置为 0，而第 46 行让 PIC 在 `count` 为 0 时什么都不做，正如现在的情况。因此，PIC 应该会永远卡在这里。然而，你应该意识到，我们几乎是在向 HC-06 发送 AT 指令后立即调用了这个子程序。我们知道 HC-06 会在大约 1 秒的短暂延迟后向 PIC 发送一个响应。PIC 会在 HC-06 发送其响应之前，正好执行到第 46 行的这条指令。当 HC-06 开始发送其响应时，UART 的 `RCIF` 位将被置位。这意味着 PIC 将跳转到第 64 到 72 行之间的 ISR（中断服务程序）并执行其中的指令。在第 70 行，PIC 递增了 `count` 中的值。因此，当 PIC 从 ISR 返回到第 46 行的这条指令时，`count` 将不再为 0，因此 PIC 将继续执行第 47 行。

`for (n = 0; n <count; n++)`

这建立了一个标准的“for 循环”，只要 `n` 小于 `count`，该循环就会执行。

`lcdData = mess[n];`

这将变量 `lcdData` 加载为数组 `mess` 中由变量 `n` 的值指示的内存位置的内容。此时，由于这是第一次运行“for 循环”，`n = 0`。因此，数组 `mess` 中第一个位置的内容将被复制到 `lcdData` 中。

`lcdOut ();`

这将变量 `lcdData` 中的数据发送到 LCD。

此循环持续进行，直到变量 `n` 等于变量 `count`。通过这种方式，PIC 会将数组 `mess` 中的所有字符发送到 LCD。请注意，在 ISR 中，数组 `mess` 被填充了从 HC-06 发送回 PIC 的字符。

第 53 到 63 行建立了一个从 HC-06 接收字符的子程序。这在清单 8-1 中已经分析过。

第 64 到 72 行是 ISR 的指令。这是一个特殊的子程序，在取指和执行周期中被调用。这将在第 11 章中进一步讨论。

`if (PIR1bits.RCIF == 1)`

这是一个 if 类型测试，用于检查是否是 RCIF 引发了中断。这是唯一激活的中断，因此必定是它。当 HC-06 向 PIC 中的 UART 发送数据时，RCIF 将被置位。

`RCIF = 0;`

这会将中断标志重置为逻辑‘0’，以便当 PIC 从 HC-06 接收到下一个字节时，该标志可以再次被置位。此外，如果我们不将其重置为逻辑‘0’，那么即使尚未接收到新字节（本不应触发中断），它也会持续引发中断。

`mess[count]=RCREG;`

由于这是该中断的首次运行，因此 `count = 0`。这意味着这条指令会将数组‘mess’中的第一个内存位置加载为 `RCREG` 的内容。这将是刚刚从 HC-06 接收到的字节。

`count ++;`

这仅仅是将变量 `count` 递增。这意味着当 PIC 返回到响应子程序时，PIC 可以继续执行到第 47 行。

第 73 行到第 87 行是设置 PIC 的常规指令。

`INTCON = 0b11000000;`

由于第 7 位是逻辑‘1’，因此 GIE（全局中断使能）被启用。同样，由于第 6 位是逻辑‘1’，PIE（外设中断使能）位也被启用。如果我们想使用 PIC 的外设中断（如 UART 接收器），则必须启用这两个位。

`PIE1bits.RC1IE = 1;`

这启用了特定的中断，即 UART1 接收器的中断。

第 90 行到第 100 行是我们已经看过的相当标准的指令。

`while (!repeatButton);`

这是在程序继续执行之前，等待此输入的逻辑变为逻辑‘1’。这样我们就可以控制 PIC 何时向 HC-06 发送 AT 命令。

`debounce ();`

这会调用子程序，以确保 PIC 不会认为输入已经多次变为逻辑‘1’。

`while (repeatButton);`

这使 PIC 等待，直到此输入的逻辑变回逻辑‘0’。

`sendDeviceString (“AT”);`

这会调用 `sendDeviceString` 子程序并发送第一条 AT 命令。HC-06 应响应消息“OK”。

`shortdelay ();`

这会调用 `shortdelay` 子程序，给 HC-06 留出时间来接收 AT 命令。

`showResponse ();`

这会调用子程序来显示 HC-06 如何响应 AT 命令。请注意，当 HC-06 发送其响应的第一个字节时，`RCIF` 将被置位，强制 PIC 跳转到 ISR。

第 107 行到第 127 行让 PIC 发送其他 AT 命令并显示 HC-06 的响应。

我希望你能看到这个程序可以向 HC-06 发送命令。我也认为它比使用终端软件程序 Tera Term 和 PuTTY 更可靠。我不确定原因，但 PIC 总能成功获取响应。然而，终端软件有时确实无法从 HC-06 获取响应。

# HC-SR501 PIR 运动传感器

这是一种相对廉价的设备，用于检测传感器周围区域内的运动。其使用简便性使其颇具吸引力。基本上，它可以被视为一个连接到 PIC 的开关。当传感器检测到其周围区域有运动时，可以认为这个开关闭合了。这是因为输出将升至约 3.3V，这足以在 TTL 中被视为逻辑‘1’。当没有运动时，输出降至约 0V 的低电压。当这个“开关”闭合时，你可以轻松地让 PIC 执行许多操作。

理解传感器实际如何检测运动并不重要，但关于 PIR 的工作原理，有一些事情你应该了解。

PIR 传感器的连接如图 8-12 所示。

![../images/512435_1_En_8_Chapter/512435_1_En_8_Fig12_HTML.jpg](img/512435_1_En_8_Fig12_HTML.jpg)

图 8-12

从底部观察的 PIR 连接

## 触发模式选择

有两种可选模式：

![../images/512435_1_En_8_Chapter/512435_1_En_8_Fig13_HTML.jpg](img/512435_1_En_8_Fig13_HTML.jpg)

图 8-13

PIR 运动传感器的范围

*   **单次触发**：这是跳线连接 J1 和 J2 时的模式。选择此模式后，当首次检测到运动时，延时立即开始。在此延时完成之前，无法进行后续检测。

*   **可重复触发**：当 J2 与 J3 连接时选择此模式。在此模式下，如果检测到运动，延时将重新开始，并且即使在延时仍在进行时也可以重新开始。

## 范围或灵敏度

要调节灵敏度，将控制旋钮顺时针完全旋转可将范围减小到 3 米（见图 8-13）。

当控制旋钮逆时针完全旋转时，范围增加到最大 7 米。

## 延时

要调节延时（即设置输出保持高电平的时间），将控制旋钮顺时针完全旋转可将此时间增加到最长 5 分钟。将其逆时针完全旋转可将时间减少到最短 3 秒。请注意，当检测到运动时，输出将变为高电平并保持高电平，直到此延时完成。然后它将变为低电平约 3 秒，之后才能再次检测运动。因此，输出的正常信号将如图 8-14 所示。

![../images/512435_1_En_8_Chapter/512435_1_En_8_Fig14_HTML.jpg](img/512435_1_En_8_Fig14_HTML.jpg)

图 8-14

PIR 运动传感器输出的表示

输出将保持高电平，持续时间为您通过调节控制旋钮设置的延时时间。然后输出将变为低电平，至少持续 3 秒。之后，当检测到下一次运动时，输出将再次变为高电平。这是在使用图 8-12 所示的跳线将触发器设置为单次模式的情况。但是，如果您将跳线设置为可重复触发，则输出可能会被触发再次变为高电平，并在图 8-14 所示输出的任何时刻开始您设置的延时。

PIR 程序的程序清单如清单 8-3 所示。

# 清单 8-3：HC S501 PIR 运动传感器

```c
/*c
 * File:   pirMotionProg.c
 * Author: H. H. Ward
 * written for the PIC18F4525
 * Created on 12 May 2021, 09:45
 */
#include
#include
#include "4bitLCDPORTD.h"
#define pir PORTBbits.RB0
#define ledout PORTCbits.RC0
void delay (unsigned char t)
{
    for (n = 0; n < t; n ++)
    {
        TMR0 = 0;
        while (TMR0 < 255);
    }
}
void main(void)
{
    PORTA = 0;
    PORTB = 0;
    PORTC = 0;
    PORTD = 0;
    TRISA = 0X01;
    TRISB = 0b00000001;
    TRISC = 0b10000000;
    TRISD = 0x00;
    ADCON0 = 0x00;
    ADCON1 = 0x0F;
    OSCTUNE = 0b10000000;
    OSCCON = 0b01110000;
    T0CON = 0b11000111;
    setUpTheLCD ();
    while (1)
    {
        while (pir)
        {
            ledout = 1;
            writeString ("Intruder");
        }
        clearTheScreen ();
        ledout = 0;
        PORTCbits.RC1 = 1;
        delay (15);
        PORTCbits.RC1 = 0;
        delay (15);
    }
}
```

## 清单 8-3 分析

这里没有真正的新指令。一个实际的变化是我为 LCD 使用了一个新的头文件。

### 第 9 行 `#include “4bitLCDPORTD.h”`

这是一个新的头文件，唯一的新变化是我将对 `PORT` 的引用从 `PORTB` 改为了 `PORTD`。这影响了以下指令：

```c
#define lcdPort             PORTD
#define eBit                PORTDbits.RD5
#define RSpin               PORTDbits.RD4
```

其他所有内容与之前保持一致。这展示了使用 `#define` 指令的一个真正优势。

我在第 38 至 42 行使用了以下指令来控制 `PIR` 检测到任何运动时的行为。

```c
while (pir)
{
    ledout = 1;
    writeString ("Intruder");
}
```

`PORTB` 第 0 位（在第 10 行定义为 `pir`）的输入将变为高电平。然后，当它为高电平时，`PIC` 将点亮 `PORTC` 第 0 位（在第 11 行定义为 `ledout`）上的 LED。它还会将短语“`Intruder`”写入 LCD。由于单词“`Intruder`”是八个字符，这将在每行上恰好重复该短语两次，从而在 LCD 上显示该短语四次。

当 `PIR` 的输出变为低电平时，`pir` 输入将不再是逻辑‘1’或高电平，因此 `PIC` 将跳出 `while` 循环，然后在第 43 和 44 行执行以下操作。

```c
clearTheScreen ();
ledout = 0;
```

这会重置 LCD 上的输出并关闭 LED。

第 45 至 48 行简单地使 `PORTC` 第 1 位上的 LED 以半秒为间隔闪烁。

我希望这个简要分析足以解释程序的工作原理。

![../images/512435_1_En_8_Chapter/512435_1_En_8_Fig17_HTML.jpg](img/512435_1_En_8_Fig17_HTML.jpg)

图 8-17 PIR 传感器检测到运动

![../images/512435_1_En_8_Chapter/512435_1_En_8_Fig16_HTML.jpg](img/512435_1_En_8_Fig16_HTML.jpg)

图 8-16 PIC 使用 AT 命令对 HC-06 进行编程

![../images/512435_1_En_8_Chapter/512435_1_En_8_Fig15_HTML.jpg](img/512435_1_En_8_Fig15_HTML.jpg)

图 8-15 PIC 通过蓝牙与我的手机通信

图 8-15、8-16 和 8-17 展示了这三个程序在自制原型板上运行的情况。

## 总结

在本章中，我们在家庭自动化方面取得了一些进展。我们学习了如何使用 `HC-06` 蓝牙设备与 `PIC` 通信。我们学习了如何使用终端软件以及通过 `PIC` 程序，用 `AT` 命令对 `HC-06` 进行编程。我们使用了一个简单的 `PIR` 运动传感器来检测一些基本的运动，并让 `PIC` 做出响应。

在下一章中，我们将研究如何使用 `PIC` 中的 `SPI` 通信模块与 `TC72` 温度传感器以及另一个 `PIC` 进行通信。