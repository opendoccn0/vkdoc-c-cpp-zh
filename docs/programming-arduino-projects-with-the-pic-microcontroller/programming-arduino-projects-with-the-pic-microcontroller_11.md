# 11. 使用 UART

在本章中，我们将学习 PIC18f4525 的通用异步收发传输器（UART）模块。这是一个非常通用的模块，许多系统都会用到。我们将研究如何使用 UART 通过终端软件程序（如 Tera Term）与外部终端进行通信。我们将先使用无握手协议与终端通信，然后再使用握手协议。

阅读完本章后，你应该理解 UART 的功能以及如何在各种情况下使用它。



## UART 概览

UART 是一种用于大多数与外界通信的微处理器中的电路。这是因为微处理器的内部世界使用并行总线系统进行内部通信。这使得通信速度远快于串行通信。

然而，这需要大量的线路。最早的并行总线只有 4 位宽，因为微处理器以半字节（nibble）为单位进行数据通信。如今的总线宽度可达 64 位，这意味着即使使用相同的时钟（实际上它们并不使用相同的时钟），它们的通信速度也快了 16 倍。

在与外界通信时，我们无法负担包含 64 根导线的电缆。早期的打印机确实使用了所谓的带状电缆，其宽度为 8 位或 16 位，但长度限制在最大约 3 米。因此，为了降低成本，与外界通信一直采用仅使用两根导线的串行方式。

这意味着我们需要一种设备，能够将微处理器内部的并行信号转换为外部的串行信号，同时也能将外部的串行信号转换为微处理器内部的并行信号。这就是 UART；它包含 PISO（并行输入串行输出）移位寄存器和 SIPO（串行输入并行输出）移位寄存器。

这意味着，即使是现在，对于未来的嵌入式程序员来说，理解如何使用 UART 也是至关重要的。在本章中，你将学习到这一点以及如何应用它。

与 SPI 模块不同，这种通信方式是异步的，这意味着它不与时钟同步，因此不需要时钟信号。实际上，使用 UART 你只需要两根导线，分别连接到 PIC 上的发送引脚 TX 和接收引脚 RX。如果你愿意，还可以使用所谓的“握手”协议，即在每个设备之间添加 RTS（请求发送）和 CTS（清除发送）信号；然而，这会占用更多的 I/O 引脚并需要更多的布线。

为了演示如何使用 UART，我将讲解一个执行以下操作的程序：

1.  LCD 将显示以下信息：“Coded Uart”。

2.  主程序随后将简单地让一个 LED 以 1 秒的间隔闪烁。

3.  然而，会有一个终端连接到 PIC，当在终端输入一个字符时，该字符将通过 UART 发送到 PIC。

4.  当 PIC 接收到该字符时，将触发一个中断，PIC 会在 LCD 上显示该字符。

5.  然后，PIC 会将数字 1 到 9 发送到终端，终端会将其显示在屏幕上。

6.  每当一个字符显示在终端上时，PIC 还会发送换行指令，以便每个新字符都显示在新的一行上。

请注意，该程序不会在终端和 PIC 之间使用任何握手协议。

我们将使用一台运行终端软件（如 Tera Term 或 PuTTY）的笔记本电脑来充当终端。这意味着我们可以使用笔记本电脑的键盘输入字符。

该项目的电路如图 11-1 所示。

![../images/512435_1_En_11_Chapter/512435_1_En_11_Fig1_HTML.jpg](img/512435_1_En_11_Fig1_HTML.jpg)

图 11-1

UART 程序电路图

电路图上的 USB 通信符号是 USB 转串行通信端口转换器，用于将笔记本电脑连接到 PIC 内部的 UART。该项目的代码如代码清单 11-1 所示。

```
1\.   /*This is a basic program to control the LCD and the UART using the PIC 18F4525
2\.   Written by H H Ward dated 02/04/16.
3\.   modified 24/06/16 to include running from an interrupt whilst main program is simply flashing an led
4\.   the ISR sends out the character received at the uart back to a terminal and then sends the numbers 1 to 9
5\.   inserting a line after each number has been sent to the terminal.
6\.   The program also echos the character received onto the LCD connected to the pic.
7\.   using the LCD connected to PORTB
8\.   */
9\.   #include 
10\.   #include 
11\.   #include 
12\.   //some variables
13\.   unsigned char n, count, newdatain = 0;
14\.   //the subroutines
15\.   void shortdelay ()
16\.   {
17\.   TMR0 = 0;
18\.   while (TMR0 < 255);
19\.   }
20\.   void delay (unsigned char t)
21\.   {
22\.   for (n = 0; n < t; n ++)
23\.   {
24\.   TMR0 = 0;
25\.   while (TMR0 < 255);
26\.   }
27\.   }
28\.   void interrupt  isr1 ()
29\.   {
30\.   if (PIR1bits.RCIF == 1)
31\.   {
32\.   PIR1bits.RCIF = 0;
33\.   newdatain = RCREG;
34\.   lcdData = newdatain;
35\.   lcdOut ();
36\.   TXREG = newdatain;
37\.   shortdelay ();
38\.   TXREG = 0x0a;
39\.   shortdelay ();
40\.   for (n = 0x30; n < 0x3A; n++)
41\.   {
42\.   TXREG = 0X0A;
43\.   shortdelay ();
44\.   TXREG = 0x0D;
45\.   shortdelay ();
46\.   TXREG = n;
47\.   shortdelay ();
48\.   TXREG = 0x0A;
49\.   }
50\.   }
51\.   }
52\.   void main ()
53\.   {
54\.   PORTA = 0;
55\.   PORTB = 0;
56\.   PORTC = 0;
57\.   PORTD = 0;
58\.   TRISA = 0X01;
59\.   TRISB = 0x00;
60\.   TRISC = 0b10000000;
61\.   TRISD = 0x00;
62\.   ADCON0 = 0x00;
63\.   ADCON1 = 0x0F;
64\.   OSCTUNE = 0b10000000;
65\.   OSCCON = 0b01110000;
66\.   T0CON = 0b11000111;
67\.   INTCON = 0b11000000;
68\.   PIE1bits.RC1IE = 1;
69\.   TXSTA = 0b00100000;
70\.   RCSTA = 0b10010000;
71\.   BAUDCON = 0b00000000;
72\.   SPBRG = 12;
73\.   setUpTheLCD ();
74\.   clearTheScreen ();
75\.   writeString ("Coded Uart");
76\.   line2 ();
77\.   while (1)
78\.   {
79\.   PORTDbits.RD1 = PORTDbits.RD1¹;
80\.   delay (20);
81\.   }
82\.   }
代码清单 11-1
UART 程序
```



### 中断及其工作原理

在继续深入之前，或许先解释一下中断的概念会有所帮助。中断会使 PIC 执行一个你必须编写的特殊子程序，称为 ISR（中断服务程序）。这个子程序包含一系列指令，PIC 在执行完这些指令后才会返回主程序。不过，你无需编写任何调用这个特殊子程序的指令。那么 PIC 如何知道何时该运行这个 ISR 呢？答案是：PIC 每执行一条指令时，都会检查是否有中断发生，从而强制其运行 ISR。在每条指令都会经历的“取指与执行”周期中，PIC 会检查一个称为“中断标志”的特殊位，即使没有中断被触发也是如此。这个中断标志可以由一系列事件置位，其中之一就是 UART 从外部源接收数据。然而，要使用这些中断源，作为程序员的你必须先启用它们。PIC18f4525 使用了十个寄存器来控制中断。其他型号的 PIC 可能寄存器数量会更多或更少。对于 PIC18f4525，这些寄存器如下：

1.  INTCON 中断控制寄存器
2.  INTCON2 中断控制寄存器 2
3.  INTCON3 中断控制寄存器 3
4.  PIR1 外设中断请求控制寄存器 1
5.  PIR2 外设中断请求控制寄存器 2
6.  PIE1 外设中断使能控制寄存器 1
7.  PIE2 外设中断使能控制寄存器 2
8.  IPR1 中断优先级请求控制寄存器 1
9.  IPR2 中断优先级请求控制寄存器 2
10. RCON 复位控制寄存器

我们控制中断的过程并不像控制寄存器列表看起来那么复杂。我在这里会先讲解基本概念，随着我们使用更多中断，我会再进一步解释。

中断主要分为两大类：

*   **全局中断**：涵盖所有外部中断以及所有中断。
*   **外设中断**：来自 PIC 所有外设模块的内部中断，例如：
    *   定时器
    *   捕捉/比较/PWM（即 CCP 1 和 2 模块）
    *   UART 1 和模块
    *   I²C 模块
    *   MSSP 模块

要使用任何中断，我们必须先启用全局中断，这通过将 INTCON 寄存器的第 7 位（GIE 位）设置为逻辑‘1’来实现。然后，要启用任何外设中断，我们还需要设置 INTCON 寄存器的第 6 位（PIE 位）。这在清单 11-1 中通过以下代码完成：

**第 67 行 INTCON = 0b11000000;**

这两个位的具体作用取决于 IPEN 位的设置。IPEN 位是中断优先级使能位，即 RCON 寄存器的第 7 位。该位使 PIC 能够为某些中断赋予高于可能正在运行的中断的优先级。在本程序中我们不会使用这个选项，其用法将在后续讨论。

除了设置 GIE 和 PIE 这两个位之外，要使用任何外设中断（就像本程序所做的那样），我们还必须设置该特定中断的使能位。对于 PIC18F4525，有众多外设设备可能成为中断源。有两个外设使能寄存器：PIE1 和 PIE2。由于我们利用了 UART 接收寄存器（RXREG）接收数据这一特性，我们需要启用该中断。这在清单 11-1 中通过以下代码完成：

**第 68 行 PIE1bits.RC1IE = 1;**

每个外设中断或全局中断都有一个标志位，当该外设或全局中断想要触发中断时，该位会变为逻辑‘1’。这些位被称为标志位，对于外设中断，它们列在两个外设请求寄存器 PIR1 和 PIR2 中。当某个设备向 UART 发送数据时，PIC 会自动将该位（PIR1bits.RCIF）设置为逻辑‘1’。请注意，每次 UART 接收数据时都会发生这种情况，但要确保此操作能产生中断，必须事先设置好相应的外设使能位。由于我们已经通过第 68 行完成了设置，因此当 RCIF 位变为逻辑‘1’时，就会产生一个中断，并且在“取指与执行周期”中被检查的中断标志位也会变为逻辑‘1’。

接下来会发生的是，PIC 会立即停止当前正在执行的任务，跳转到 ISR 去执行其中的指令。

你可能会认为用普通的子程序也能实现同样的功能。但 PIC 只有在程序执行到调用子程序的那一行时才会执行子程序调用。而通过中断，无论 PIC 当前执行到程序的哪个位置，它都会跳转到 ISR。这是因为无论当前指令是什么，PIC 每获取一条指令都会检查中断标志位。通过这种方式，PIC 永远不会错过任何已启用的中断。

希望这个关于中断是什么以及它们如何工作的简要解释能帮助你理解中断的用法。现在，我们将回到程序清单的分析中。



### 清单 11-1 分析

许多指令已在之前的章节中分析过，因此我将把分析重点放在新的和重要的指令上。

第 16 至 19 行创建了一个约 33 毫秒的短延时。这是必需的，因为在向终端发送数据之间需要有一个小的间隔。

第 20 至 27 行创建了标准的可变延时。该延时在主程序的第 80 行中使用。

**第 28 行 void interrupt isr1 ()**

这创建了中断服务程序（ISR）。请注意，我使用的是 XC8 编译器软件的 1.35 版本。后续版本可能需要在此处使用不同的指令来创建 ISR。

**第 30 行 if (PIR1bits.RCIF == 1)**

在程序中启用多个中断源是很常见的。如果是这种情况，由于它们都使用同一个 ISR，那么你应该做的第一件事就是确定是哪个源引起了中断。这条指令正是执行此操作。该指令是一个 if 类型测试，用于检查 UART 中的接收器是否引起了中断（即，其 RCIF 位是否变为逻辑‘1’）。当然，在这个程序中，它必定是引起中断的源，但如果还有其他中断源，你可以添加相同的 if 类型测试位，来检查它们的中断标志是否被设置为逻辑‘1’。

**第 32 行 PIR1bits.RCIF = 0;**

这清除了与 UART1 接收相关的中断标志。这样做是为了确保在我们准备好之前，它不会引发任何进一步的中断，并且也使其准备好，以便在 UART1 接收到新数据时变为逻辑‘1’。

**第 33 行 newdatain = RCREG;**

这将 RCREG 寄存器中的数据（该寄存器刚刚被来自终端的数据填满）加载到变量‘newdatain’中。

**第 34 行 lcdData = newdatain;**

这将该数据的一个副本移动到变量 lcdData 中，准备将其发送到 LCD。我本可以通过编写`lcdData = RCREG`来节省一行代码，但我希望在第 36 行使用 newdatain 变量，以便稍后将数据回显到终端。

**第 35 行 lcdOut ();**

这调用了子程序`lcdOut`，该子程序位于头文件`4bitLCDPortb.h`中。这将把从终端接收到的数据发送到 LCD 上进行显示。

**第 36 行 TXREG = newdatain;**

这将我们刚刚从终端接收到的数据加载到 UART 的发送寄存器 TXREG 中。这将启动将数据传输到终端的过程。通过这种方式，我们可以将字符回显到终端上。请注意，我将关闭终端自动将其字符回显到屏幕的功能。

**第 37 行 shortdelay ();**

这调用了短延时子程序，该延时是终端在处理与终端相关的其他操作之前，处理我们刚刚发送的数据所必需的。

**第 38 行 TXREG = 0X0a;**

这将换行的 ASCII 码加载到 TXREG 中。这将把该 ASCII 码发送到终端，终端将把光标移动到当前光标正下方的下一行。请注意，它不会将光标返回到下一行的开头。字母‘a’是十六进制数 1001 或 9。使用小写或大写‘A’都没有关系；效果相同。

**第 39 行 shortdelay ();**

只是另一个短延时。

**第 40 行 for (n = 0x30; n < 0x3A; n++)**

这设置了一个“for 循环”。它将变量‘n’的初始值设置为 0x30。这是数字‘0’的 ASCII 码。它将测试 n 是否小于 0x3A，即‘10’的 ASCII 码。它将执行“for 循环”，每次递增‘n’的值，直到 n 等于 0X3A。当 n = 0X3A 时，PIC 将跳出这个 for 循环。

**第 42 行 TXREG 0x0A;**

这将此字符发送到终端。这将使终端将屏幕上的光标向下移动到下一行。

**第 33 行 shortdelay ();**

只是另一个短延时。

**第 44 行 TXREG 0x0D;**

这将发送 ASCII 码，使光标返回到当前行的开头。这样，第 42 行和第 44 行的这两条指令结合起来，将终端屏幕上的光标移动到屏幕下一行的开头。

作为练习，请注释掉第 44 行，看看会发生什么。

**第 45 行 shortdelay ();**

只是另一个短延时。

**第 46 行 TXREG = n;**

这将变量‘n’中存储的实际数字发送到终端。通过这种方式，我们将数字 0 到 9 发送到终端，并将它们显示在屏幕上新行的开头。

**第 47 行 shortdelay ();**

只是另一个短延时。

**第 48 行 TXREG 0x0A;**

这将在数字 0 到 9 之间在屏幕上发送一个额外的空行。

**第 52 行 void main ()**

这是主程序的开始。

第 54 至 66 行设置了 PIC 的常规方面。

**第 67 行 INTCON = 0b11000000;**

这将第 7 位和第 6 位设置为逻辑‘1’。这同时启用了全局中断和外围设备中断。这是必需的，因为我们使用的是 UART 中断，它是一个外围设备。但是，我们仍然必须启用全局中断。

**第 68 行 PIRE1bits.RC1IE = 1;**

这使 UART 能够产生中断。请注意，PIC18f4525 有两个 UART，因此编号为‘1’。此外，有相当多的外围设备可以引起中断，因此我们需要两个外围设备中断使能寄存器。

**第 69 行 TXSTA = 0b00100000;**

这设置了 TXSTA（发送状态）寄存器的第 5 位。这使 UART 能够发送数据。

**第 70 行 RCSTA = 0b10100000;**

这设置了 RCSTA（接收状态）寄存器的第 7 位和第 5 位。第 7 位使能串行端口并设置 RX 和 TX 引脚的正确方向。第 5 位使能 UART 的接收功能。

**第 71 行 BAUDCON = 0b00000000;**

这清除了 BAUDCON（波特率控制）寄存器中的所有位。重要的是，第 3 位是逻辑‘0’，这会将 UART 设置为八位波特率发生器；因此它只使用 SPBRG 寄存器，而忽略 SPBRGH 寄存器。

**第 72 行 SPBRG = 12;**

这将波特率控制值的低字节 SPBRG 加载为 12。这个数字是产生 9600 波特率所需的数值。请参阅本章后面关于波特率的说明。

其余大部分指令已在之前的分析中讨论过。

此程序清单展示了如何让 PIC18F4525 使用 UART 与带有键盘的终端（例如 PC）进行通信。实际上，任何带有 UART 的系统都可以通过这种方式与 PIC 通信。该程序假设的一个前提是用户小心地发送信息。它没有考虑可能发生的任何冲突；这需要对程序进行一些补充。它也没有使用任何形式来验证发送和接收的数据是否相同。

主程序所做的只是以 0.5 秒的间隔闪烁 LED。但是，如果连接到 PIC 上 UART 的终端向 PIC 发送一个字符，就会发生中断，PIC 会中断主程序的执行，并执行 ISR 中的指令。

图 11-2 显示了当用户在笔记本电脑上键入字符“H”时，终端软件上显示的内容。我已关闭了 Tera Term 软件的自动回显功能。是 PIC 将“H”回显并显示在这里。然后，PIC 发送数字 0 到 9 进行显示，如图 11-2 所示。

![../images/512435_1_En_11_Chapter/512435_1_En_11_Fig2_HTML.jpg](img/512435_1_En_11_Fig2_HTML.jpg)

图 11-2

Tera Term 软件上的显示

图 11-3 显示了连接到 PIC 的 LCD 上的相应显示。

![../images/512435_1_En_11_Chapter/512435_1_En_11_Fig3_HTML.jpg](img/512435_1_En_11_Fig3_HTML.jpg)

图 11-3

LCD 上的相应显示



## 波特率

在串行通信中，所有数据都是一位一位发送的。每秒能发送的位数决定了系统的速度。波特率是指通信系统设定的每秒位数。波特率的一个典型值是 9600，这表示每秒发送 9600 位。存在多种不同的标准波特率，例如：

*   110
*   300
*   600
*   1200
*   2400
*   4800
*   9600
*   14400
*   19200
*   38400
*   57600
*   115200
*   230400
*   460800
*   921600

对于大多数串行通信，必须设置波特率才能成功进行通信操作。这意味着 PIC 必须有一种方法，使其能够被设置为任意一种标准波特率。PIC 用于此目的的主要公式如公式 11-1 所示。

![$$ BaudRate=\frac{Fosc}{Mode\left(n+1\right)} $$](img/512435_1_En_11_Chapter_TeX_IEq1.png) **公式 11-1 波特率公式**

以下是对各项的定义：

*   *Fosc* = 振荡频率。
*   *Mode* 是一个数值，根据 BRG 和 ESUART 的模式设置，其值可以是 64、16 或 4（参见表 11-2）。
*   *n* 是一个取决于所需波特率的数值。该数值存储在 BRGH 和 BRG 寄存器对中。

表 11-1 显示了 UART 的设置。

表 11-1

UART 的设置

| 配置位 | BRGH（TXSTA 的位 2） | BRG 模式 | ESUART 模式 | 波特率公式 |
| --- | --- | --- | --- | --- |
| SYNC | BRG16（BAUDCON 的位 3） |
| --- | --- |
| 0 | 0 | 0 | 8 位 | 异步 | ![$$ \frac{Fosc}{64\left(n+1\right)} $$](img/512435_1_En_11_Chapter_TeX_IEq2.png) |
| 0 | 0 | 1 | 8 位 | 异步 | ![$$ \frac{Fosc}{16\left(n+1\right)} $$](img/512435_1_En_11_Chapter_TeX_IEq3.png) |
| 0 | 1 | 0 | 16 位 | 异步 |
| 0 | 1 | 1 | 16 位 | 异步 | ![$$ \frac{Fosc}{4\left(n+1\right)} $$](img/512435_1_En_11_Chapter_TeX_IEq4.png) |
| 1 | 0 | x | 8 位 | 同步 |
| 1 | 1 | x | 16 位 | 同步 |

使用公式 11-1 时，通常已知所需的波特率以及振荡器频率。同时也会知道使用的是 8 位还是 16 位模式，以及 BRG 和 ESUART 的模式设置。这意味着必须对公式 11-1 进行变换，以求解 *n*（即要加载到寄存器对中的数值）。公式 11-2 即为变换后的表达式。

![$$ n=\frac{Fosc}{Mode\times BaudRate}-1 $$](img/512435_1_En_11_Chapter_TeX_IEq5.png) **公式 11-2 寄存器对的数值 'n'**

为了说明其工作原理，我们假设所需波特率为 9600，振荡器频率为 8MHz。模式数值为 64，因为我们使用的是八位异步模式 UART，且 BRGH 和 BRG16 均设置为逻辑'0'（参见清单 11-1 的第 71 和 72 行）。

将这些数值代入公式 11-2，得到：

![$$ {\displaystyle \begin{array}{l}n=\frac{8{E}⁶}{64\times 9600}-1\\ {}\therefore n=12.0208\end{array}} $$](img/512435_1_En_11_Chapter_TeX_Equa.png)

因此，令 *n* = 12，因为它必须是一个整数，以便存储在寄存器对 BRGH 和 BRG 中。这意味着 SPBRGH（即数值 *n* 的高字节）中存储 0，而 SPBRG 中存储十进制数 12。这在清单 11-1 的第 71 和 72 行中已完成。我们需要寄存器对的原因是，如果 *Fosc* 为 20MHz 且模式数值为 4，那么对于 9600 的波特率，计算出的 n 值将为 519.8。四舍五入后为 520，其二进制表示为 0b1000001000。这需要十位（即两个八位寄存器）来存储。

实际存储在寄存器对中的数值将取决于您为 PIC 程序选择的设置，例如振荡器频率和波特率生成器使用的模式。不过，我希望前面的内容能解释如何为您的 PIC 设置和使用 UART。


## 使用 Tera Term

这是一款免费软件，可让您将个人电脑用作终端，用于发送和接收数据。我使用的版本详见图 11-4。

![../images/512435_1_En_11_Chapter/512435_1_En_11_Fig4_HTML.jpg](img/512435_1_En_11_Fig4_HTML.jpg)

图 11-4

Tera Term 的版本

使用该软件时，我使用了 Moyina USB 转串口转换器将 PIC 连接到我的笔记本电脑。这是因为我的笔记本电脑没有串行通信端口。

要使用 Tera Term 软件，请点击 Tera Term 图标。软件启动后，将显示如图 11-5 所示的初始界面。

![../images/512435_1_En_11_Chapter/512435_1_En_11_Fig5_HTML.jpg](img/512435_1_En_11_Fig5_HTML.jpg)

图 11-5

Tera Term 的初始界面

如果您点击串口选项，如图 11-5 所示，软件应自动找到您的 USB 转换器所连接的正确 COM 端口。如图 11-5 所示。如果未能找到或找到了错误的 COM 端口，则可能需要使用设备管理器来查找正确的 COM 端口。

一旦选择了正确的串行 COM 端口并点击“确定”，主终端界面应如图 11-6 所示。

![../images/512435_1_En_11_Chapter/512435_1_En_11_Fig6_HTML.jpg](img/512435_1_En_11_Fig6_HTML.jpg)

图 11-6

Tera Term 的主界面

在这里，您将看到程序运行时 PIC 的响应。如果您在主菜单栏上选择“设置”选项，然后从下拉菜单中选择“串口”，将出现如图 11-7 所示的窗口。

![../images/512435_1_En_11_Chapter/512435_1_En_11_Fig7_HTML.jpg](img/512435_1_En_11_Fig7_HTML.jpg)

图 11-7

串口设置界面

这应能确认正确的 COM 端口，同时也会让您设置一些其他参数，详情如下：

*   **速度**。设置所需的波特率，单位为比特每秒。最常见的波特率是 9600，这也是我们在程序中使用的波特率。还有其他几种可能的波特率。

*   **数据**。设置作为数据发送的位数。我们将使用 8 位。

*   **校验**。这是一种系统检查接收内容是否与发送内容一致的方法。这将在后面讨论。目前，我们将使用“无”，因为我们不会检查发送和接收的内容。可用的校验类型有：
    *   无
    *   奇校验
    *   偶校验
    *   标记
    *   空格

*   **停止位**。设置以此方式使用的位数。我们将只使用 1 位。选项有：
    *   1
    *   1.5
    *   2

*   **流控制**。用于确保安全地来回发送数据。如果在系统未准备好时尝试发送数据，可能会导致冲突，数据将无法发送，但您可能误以为已发送。这有时被称为“握手”。可用的选项有：
    *   无，这是我们目前将使用的
    *   Xon/Xoff 软件控制
    *   RTS/CTS，这相当流行，我们将在下一个 UART 程序中使用；这是硬件控制
    *   DSR/DTR。这是硬件控制。

您可能想要设置的软件唯一其他方面是实际的终端窗口。如果您在点击“设置”后出现的下拉菜单中选择第一个选项“终端”，将出现如图 11-8 所示的窗口。

![../images/512435_1_En_11_Chapter/512435_1_En_11_Fig8_HTML.jpg](img/512435_1_En_11_Fig8_HTML.jpg)

图 11-8

终端设置窗口

您可以保留默认设置，但您可能想要更改的设置如下：

**终端大小**：当前设置为 80 个字符宽，24 行深。

**换行**：对于接收和发送，默认设置都是 CR。这意味着要将光标移动到新行的开头，必须分别发送 LF 和 CR 的 ASCII 码。这正是我们在程序中要做的。这些设置可以配置为仅发送 LF 或 CR 的 ASCII 码即可产生相同效果。

如果您勾选“本地回显”旁边的复选框，终端将自动将其正在发送的字符显示在屏幕上。但是，我们希望 PIC 将字符回显到终端屏幕；因此，我们保持此选项未勾选。

希望这些解释能帮助您设置 Tera Term 软件，以便您能在实际情况下运行程序，如图 11-1 所示。您应该明白，当 Tera Term 软件运行时，您在笔记本电脑键盘上输入的任何内容都将被传输到 PIC。

图 11-9 和 11-10 显示了 UART 通信的响应。

![../images/512435_1_En_11_Chapter/512435_1_En_11_Fig10_HTML.jpg](img/512435_1_En_11_Fig10_HTML.jpg)

图 11-10

通过 UART 与 PIC 通信时 Tera Term 上的显示

![../images/512435_1_En_11_Chapter/512435_1_En_11_Fig9_HTML.jpg](img/512435_1_En_11_Fig9_HTML.jpg)

图 11-9

UART 程序在自制板上运行

## 使用握手

有时可能会出现 PIC 正在向终端写入数据，而终端尚未准备好，或者终端正试图向 PIC 写入数据的情况。事实上，如果您尝试过快地从终端向 PIC 输入数据，程序可能会挂起；您可以尝试一下看看会发生什么。

我们可以用来尝试避免这种情况的一种方法称为“握手”。这是指终端和 PIC（或我们试图与之通信的任何设备）相互发送信号，表明可以发送（CTS）和准备发送（RTS）。在下一个程序中，我们将研究如何实现这一点（列表 11-2）。



```
1\.   /*这是一个使用 PIC 18F4525 控制 LCD 和 UART 的基础程序
2\.    由 H H Ward 编写，日期为 2016 年 2 月 4 日。
3\.    * 修改于 2016 年 6 月 24 日，增加了从中断运行的功能，而主程序仅用于闪烁 LED
4\.    * ISR 将 UART 接收到的字符回显到终端，然后发送数字 0 到 9
5\.    * 每发送一个数字到终端后插入一个换行符。
6\.    * 该程序还将接收到的字符回显到连接到 PIC 的 LCD 上。
7\.    * 注意：该程序增加了使用 CTS 和 RTS 信号的握手功能。
8\.    */
9\.   #include 
10\.   #include 
11\.   #include 
12\.   //一些定义
13\.   #define RTS PORTDbits.RD0
14\.   #define CTS PORTDbits.RD1
15\.   //一些变量
16\.   unsigned char n, count, newdatain = 0;
17\.   //子程序
18\.   void shortdelay ()
19\.   {
20\.       TMR0 = 0;
21\.       while (TMR0 < 255);
22\.   }
23\.   void delay (unsigned char t)
24\.   {
25\.   for (n = 0; n < t; n ++)
26\.   {
27\.       TMR0 = 0;
28\.       while (TMR0 < 255);
29\.   }
30\.   }
31\.   void sendDeviceChar(char byte)
32\.   {
33\.       TXREG = byte;
34\.       while(!TXIF);
35\.       while(!TRMT);
36\.       shortdelay ();
37\.   }
38\.   void sendDeviceString(const char* meshw)
39\.   {
40\.       RTS = 1;
41\.       while(*meshw)
42\.       {
43\.       while(!TXIF);
44\.       TXREG = (*meshw++);
45\.       shortdelay ();
46\.       }
47.
48\.   }
49\.    void interrupt  isr1 ()
50\.   {
51\.       if (PIR1bits.RCIF == 1)
52\.                  {
53\.                       RTS = 1;
54\.                       PIR1bits.RCIF = 0;
55\.                       if(OERR)
56\.                           {
57\.                               CREN = 0;
58\.                               CREN = 1;
59\.                           }
60\.                       while(!RCIF);
61\.                       newdatain = RCREG;
62\.                       lcdData = newdatain;
63\.                       lcdOut ();
64\.                       PORTA = newdatain;
65\.                       while (CTS);
66\.                       TXREG = newdatain;
67\.                       shortdelay ();
68\.                       TXREG = 0x0a;
69\.                       shortdelay ();
70\.                       for (n = 0x30; n < 0x3A; n++)
71\.                        {
72\.                           TXREG = 0X0A;
73\.                           shortdelay ();
74\.                           TXREG = 0x0D;
75\.                           shortdelay ();
76\.                           TXREG = n;
77\.                           shortdelay ();
78\.                           TXREG = 0x0A;
79\.                        }
80\.                       RTS = 0;
81\.                  }
82\.   }
83\.   void main ()
84\.   {
85\.       PORTA = 0;
86\.       PORTB = 0;
87\.       PORTC = 0;
88\.       PORTD = 0;
89\.       TRISA = 0X00;
90\.       TRISB = 0x00;
91\.       TRISC = 0b10000000;
92\.       TRISD = 0b00000010;
93\.       ADCON0 = 0x00;
94\.       ADCON1 = 0x0F;
95\.       OSCTUNE = 0b10000000;
96\.       OSCCON = 0b01110000;
97\.       T0CON = 0b11000111;
98\.       INTCON = 0b11000000;
99\.       PIE1bits.RC1IE = 1;
100\.       TXSTA = 0b00100000;
101\.       RCSTA = 0b10010000;
102\.       BAUDCON = 0b00000000;
103\.       SPBRG = 12;
104\.       setUpTheLCD ();
105\.       clearTheScreen ();
106\.       writeString ("编码握手");
107\.       sendDeviceString ("编码握手正在工作");
108\.       sendDeviceChar (0X0A);
109\.       sendDeviceChar (0X0D);
110\.       line2 ();
111\.               while (1)
112\.               {
113\.                   RTS = 0;
114\.                   PORTDbits.RD3 = PORTDbits.RD3¹;
115\.                   delay (20);
116\.               }
117\.   }
清单 11-2
带握手的 UART
```

### 清单 11-2 分析

我仅讨论此程序的不同之处。电路图如图 11-12 所示。

第一个不同之处在于，我们将 PORTD 的 bit0 定义为 PIC 的 RTS 引脚，bit1 定义为 CTS 引脚。此外，我们将 LED 连接到 PORTD 的 bit3。如果查看图 11-12 所示的电路图，您会看到 PIC 的 RTS 通过 USB 转换器连接到终端的 CTS。同样，PIC 的 CTS 连接到终端的 RTS。这是因为 PIC 会通过将此线路上的逻辑电平设置为逻辑“0”，来告知终端它已准备好让终端向 PIC 发送(RTS)数据。这在程序主部分的第 113 行完成。这意味着终端的 CTS 输入正在告知终端，它可以向 PIC 发送(CTS)数据。

程序在将消息“编码握手”写入 LCD 后所做的第一件事，就是将消息“编码握手正在工作”发送到终端。这是通过以下指令完成的：

**第 107 行 sendDeviceString (“编码握手正在工作”);**

这会调用第 38 行到第 48 行之间的子程序‘sendDeviceString’。

**第 38 行 void sendDeviceString(const char* meshw)**

定义了子程序。在普通括号内，我们声明了一个类型为 `const char * meshw` 的局部变量（即只能在此子程序中使用的变量）。这是一个指针，用于指向数组中的后续位置。术语‘const’用于确保传递给子程序的地址不能被子程序中的任何指令更改。它所引用的数组不需要我们设置，而是在第 107 行调用子程序时自动创建的。

当我们调用此子程序时，指针将指向第 107 行调用指令中的第一个字符。在这种情况下，这将是‘C’。

**第 40 行 RTS = 1;**

这是为了告知终端，PIC 尚未准备好让终端向 PIC 发送数据。这是因为 PIC 将要向终端发送数据。

**第 43 行 TXREG = (*meshw++);**

这将 UART 的 TXREG 加载到 PIC 中，并带有第一个字符，然后将其发送到终端。同时，在加载 TXREG 之后，PIC 会递增指针*meshw 的内容，使其现在指向下一个等待传输的字符。

然后我们调用一个短延时，给终端时间来显示第一个字符。

整个过程重复进行，直到指针*meshw 实际指向重要的“空”字符。该空字符会自动添加到我们试图从 PIC 发送的数据中，写在第 107 行的普通括号内。这一点很重要，因为它表示消息的结束，并且 PIC 不会发送它。然而，它确实结束了第 41 行的 while 测试。

当我们从子程序返回时，PIC 发送第 108 行和第 109 行的指令，将光标发送到终端显示下一行的开头。

**第 110 行 line2 ();**

这会调用子程序 line2，将 LCD 上的光标发送到第二行的开头。

**第 111 行 while (1)**

这会创建一个无限循环。

**第 113 行 RTS = 0;**

这将 RTS 引脚设置为逻辑“0”，允许终端向 PIC 发送任何数据。

**第 114 行 PORTDbits.RD3 = PORTDbits.RD3¹;**

这使 PIC 对 PORTD 的 bit3 上的当前逻辑与逻辑“1”执行逻辑异或运算，由符号‘^’表示。如果当 PIC 执行此指令时 bit3 上的逻辑为逻辑“0”，则此操作将使 bit3 上的逻辑变为逻辑“1”。如果 bit3 上的逻辑已经是逻辑“1”，那么它将变为逻辑“0”。因此，此指令将使连接到 bit3 的 LED 闪烁。

**第 115 行 delay (20);**



这段代码调用了延时子程序，并向其传递了数值 20。这将在 PORTD 的 bit3 逻辑状态变化之间产生四分之一秒的延时。

当终端向 PIC 发送数据时，UART 会产生一个中断。这使得 PIC 暂停当前正在执行的操作，并跳转到第 49 行至第 82 行之间的 ISR（中断服务程序）。作为预防措施，我们在处理初始数据时，阻止终端发送更多数据。这是通过将 RTS 引脚设置为逻辑‘1’来实现的（见第 53 行）。如果我们期望从终端接收更多数据，那么一旦处理完初始数据，就需要立即将此 RTS 引脚设置为逻辑‘0’。然而，在本程序中，我们像之前一样发送数字 0 到 9。之后，我们将 RTS 引脚重新设置为逻辑‘0’（见第 80 行）。

**第 55 行 if(OERR)**

这是一个 if 类型的测试，用于检查 OERR 位是否为逻辑‘1’。

OERR 位是 UART 的 RCSTA 寄存器的 bit1。如果在你的程序清空前一个字节之前，新的数据到达了 UART 的接收寄存器，该位将被设置为逻辑‘1’。如果你的编码正确，这种情况不应发生。然而，如果确实发生了，那么你必须清除 OERR 位，并尝试重新接收新数据。

第 61 行至第 79 行已在清单 11-1 的分析中讨论过。

**第 81 行 RTS 0;**

这将该位重置为逻辑‘0’。这会告知终端可以发送更多数据。

图 11-11 显示了 Tera Term 软件上的显示内容，其中包含 PIC 发送给它的文本和数据。

![../images/512435_1_En_11_Chapter/512435_1_En_11_Fig12_HTML.jpg](img/512435_1_En_11_Fig12_HTML.jpg)

图 11-12

带握手功能的 UART

![../images/512435_1_En_11_Chapter/512435_1_En_11_Fig11_HTML.jpg](img/512435_1_En_11_Fig11_HTML.jpg)

图 11-11

显示 PIC 初始消息的 Tera Term 截图

希望这个分析能帮助你理解这个程序的工作原理。下一个程序将探讨如何使用 UART 使两个 PIC 相互通信。

## 两个 PIC 通过 UART 通信

在下一个练习中，我们将对两个 PIC 进行编程，使它们通过 UART 相互通信。一个 PIC 将被称为 PIC1，另一个被称为 PIC2。我使用了我的两个原型板来实际演示这个项目。PIC1 使用矩阵板，其 LCD 连接到 PORTB。因此，它使用了头文件 `4bitLCDPortb.h`。PIC2 位于 Microchip 演示板上，其 LCD 连接到 PORTD。因此，它使用了头文件 `4bitLCDDemoBoard.h`。这意味着 TRIS 寄存器存在一些细微差别。另一个区别是，PIC1 上的 RTS 连接到 PORTD 的 bit0，CTS 连接到 PORTD 的 bit1。对于 PIC2，RTS 连接到 PORTB 的 bit0，CTS 连接到 bit1。请注意，PIC1 的 RTS 连接到 PIC2 的 CTS，而 PIC1 的 CTS 连接到 PIC2 的 RTS（图 11-13）。

![../images/512435_1_En_11_Chapter/512435_1_En_11_Fig13_HTML.jpg](img/512435_1_En_11_Fig13_HTML.jpg)

图 11-13

两个 UART 的连接

另请注意，如图 11-13 所示，PIC1 的 TXD 连接到 PIC2 的 RXD，而 PIC1 的 TXD 连接到 PIC2 的 RXD。

图 11-14 显示了两个 PIC 在来回发送和接收数据后的显示内容。

![../images/512435_1_En_11_Chapter/512435_1_En_11_Fig14_HTML.jpg](img/512435_1_En_11_Fig14_HTML.jpg)

图 11-14

两个 PIC 的显示内容

两个 PIC 的代码如清单 11-3 和 11-4 所示。

```
1\.   /*这是一个使用 UART 的基本程序
2\.   用于两个 PIC 之间的通信
3\.   这是 PIC 一的程序
4\.   由 H H Ward 为 PIC18F4525 编写
5\.   日期 03/04/2021*/
6\.   #include 
7\.   #include 
8\.   #include 
9\.   unsigned char n, count, newdatain = 0;
10\.       unsigned char mess[30], *messpointer;
11\.       #define repeatButton PORTAbits.RA4
12\.       #define RTS PORTDbits.RD0
13\.       #define CTS PORTDbits.RD1
14\.       void shortdelay ()
15\.       {
16\.       TMR0 = 0;
17\.       while (TMR0 < 255);
18\.       }
19\.       void delay (unsigned char t)
20\.       {
21\.       for (n = 0; n < t; n ++)
22\.       {
23\.       TMR0 = 0;
24\.       while (TMR0 < 255);
25\.       }
26\.       }
27\.       void sendDeviceString(const char* meshw)
28\.       {
29\.       while(*meshw)
30\.       {
31\.       while (CTS);
32\.       RTS = 1;
33\.       while(!TXIF);
34\.       TXREG = (*meshw++);
35\.       shortdelay ();
36\.       RTS = 0;
37\.       }
38\.       }
39\.       void interrupt  isr1 ()
40\.       {
41\.       if (PIR1bits.RCIF == 1)
42\.       {
43\.       RTS = 1;
44\.       do
45\.       {
46\.       if(OERR)
47\.       {
48\.       CREN = 0;
49\.       CREN = 1;
50\.       }
51\.       while(!RCIF);
52\.       newdatain = RCREG;
53\.       lcdData = newdatain;
54\.       lcdOut ();
55\.       shortdelay ();
56\.       }while (RCIF);
57\.       RTS = 0;
58\.       }
59\.       }
60\.       void main ()
61\.       {
62\.       PORTA = 0;
63\.       PORTB = 0;
64\.       PORTC = 0;
65\.       PORTD = 0;
66\.       TRISA = 0b00010000;
67\.       TRISB = 0x00;
68\.       TRISC = 0b10000000;
69\.       TRISD = 0x02;
70\.       ADCON0 = 0x00;
71\.       ADCON1 = 0x0F;
72\.       OSCCON = 0b01110000;
73\.       OSCTUNE = 0b10000000;
74\.       T0CON = 0b11000111;
75\.       INTCON = 0b11000000;
76\.       PIE1bits.RC1IE = 1;
77\.       TXSTA = 0b00100000;
78\.       RCSTA = 0b10010000;
79\.       BAUDCON = 0b00000000;
80\.       SPBRG = 12;
81\.       messpointer = mess;
82\.       setUpTheLCD ();
83\.       clearTheScreen ();
84\.       writeString ("Coded PIC1");
85\.       line2 ();
86\.       while (1)
87\.       {
88\.       while (!repeatButton);
89\.       while (CTS);
90\.       sendDeviceString ("Hi");
91\.       delay (10);
92\.       while (!repeatButton);
93\.       while (CTS);
94\.       sendDeviceString ("Good work");
95\.       delay (10);
96\.       while (!repeatButton);
97\.       delay (10);
98\.       }
99\.       }
清单 11-3
PIC1
```



### 清单 11-3 分析

这里没有真正的新指令，所以我只讨论程序原理。两个 PIC 都在其 LCD 上显示一条开场白（见第 84 行）。接着，它们都进入一个无限 while 循环（见第 86 行）。我们从 PIC1 开始执行序列：在等待重复按钮变为高电平后（见第 88 行），它将向 PIC2 发送第一条消息“Hi”（见第 90 行）。然而，这仅在 PIC2 已将 CTS 输入到 PIC1 拉低至逻辑‘0’时才会发生。两个 PIC 都会确保这一点，因为在其各自的中断服务程序中，它们都确保自己的 RTS 引脚（即另一个 PIC 的 CTS 引脚）被置为逻辑‘0’（见第 57 行）。第 91 行创建了约 135ms 的延时，这只是为了确保重复按钮已返回逻辑‘0’。第 92 行等待重复按钮再次变为高电平，之后 PIC1 才能发送下一条消息。但在此之前，你应该让 PIC2 发送其第一条消息。

该过程重复进行：PIC1 将接收来自 PIC2 的两条消息，并将自己的消息发送给 PIC2（两个显示屏见图 11-14）。

```
1\.   /*这是一个使用 UART 的基本程序
2\.   用于两个 PIC 之间的通信
3\.   这是 PIC2 的程序
4\.   由 H H Ward 为 PIC18F4525 编写
5\.   日期 03/04/2021*/
6\.   #include 
7\.   #include 
8\.   #include 
9\.   unsigned char n, count, newdatain = 0;
10\.         unsigned char mess[30], *messpointer;
11\.         #define repeatButton PORTAbits.RA4
12\.         #define RTS PORTBbits.RB0
13\.         #define CTS PORTBbits.RB1
14\.         void shortdelay ()
15\.         {
16\.         TMR0 = 0;
17\.         while (TMR0 < 255);
18\.         }
19\.         void delay (unsigned char t)
20\.         {
21\.         for (n = 0; n < t; n ++)
22\.         {
23\.         TMR0 = 0;
24\.         while (TMR0 < 255);
25\.         }
26\.         }
27\.         void sendDeviceString(const char* meshw)
28\.         {
29\.         while(*meshw)
30\.         {
31\.         while (CTS);
32\.         RTS = 1;
33\.         while(!TXIF);
34\.         TXREG = (*meshw++);
35\.         shortdelay ();
36\.         RTS = 0;
37\.         }
38\.         }
39\.         void interrupt  isr1 ()
40\.         {
41\.         if (PIR1bits.RCIF == 1)
42\.         {
43\.         RTS = 1;
44\.         do
45\.         {
46\.         if(OERR)
47\.         {
48\.         CREN = 0;
49\.         CREN = 1;
50\.         }
51\.         while(!RCIF);
52\.         newdatain = RCREG;
53\.         lcdData = newdatain;
54\.         lcdOut ();
55\.         shortdelay ();
56\.         }while (RCIF);
57\.         RTS = 0;
58\.         }
59\.         }
60\.         void main ()
61\.         {
62\.         PORTA = 0;
63\.         PORTB = 0;
64\.         PORTC = 0;
65\.         PORTD = 0;
66\.         TRISA = 0b00010000;
67\.         TRISB = 0x02;
68\.         TRISC = 0b10000000;
69\.         TRISD = 0x00;
70\.         ADCON0 = 0x00;
71\.         ADCON1 = 0x0F;
72\.         OSCCON = 0b01110000;
73\.         OSCTUNE = 0b10000000;
74\.         T0CON = 0b11000111;
75\.         INTCON = 0b11000000;
76\.         PIE1bits.RC1IE = 1;
77\.         TXSTA = 0b00100000;
78\.         RCSTA = 0b10010000;
79\.         BAUDCON = 0b00000000;
80\.         SPBRG = 12;
81\.         messpointer = mess;
82\.         setUpTheLCD ();
83\.         clearTheScreen ();
84\.         writeString ("Coded PIC2");
85\.         line2 ();
86\.         while (1)
87\.         {
88\.         while (repeatButton);
89\.         while (CTS);
90\.         sendDeviceString ("Hello");
91\.         delay (10);
92\.         while (repeatButton);
93\.         while (CTS);
94\.         sendDeviceString ("OK Will Do");
95\.         delay (10);
96\.         while (repeatButton);
97\.         delay (10);
98\.         }
99\.         }
清单 11-4
PIC2
```

至此，该程序已无真正需要分析的方面。图 11-15 展示了 PIC 间 UART 项目的电路。

![../images/512435_1_En_11_Chapter/512435_1_En_11_Fig15_HTML.jpg](img/512435_1_En_11_Fig15_HTML.jpg)

图 11-15

PIC 间 UART 项目的电路

## 本章小结

在本章中，我们学习了 PIC 如何利用 UART 与终端设备进行通信。同样的方法也可用于许多其他设备。我们初步了解了中断，学习了中断是什么，以及 PIC 如何控制和使用它们。

在下一章中，我们将学习如何使用中断在 LCD 上创建实时时钟（RTC）显示。我们还将学习如何使用 DS1307 模块来创建 RTC。

