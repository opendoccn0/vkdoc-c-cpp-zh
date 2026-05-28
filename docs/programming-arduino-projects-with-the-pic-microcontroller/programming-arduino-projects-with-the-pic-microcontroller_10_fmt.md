# 10. 使用 I²C 协议

在本章中，我们将探讨如何使用 I²C 通信协议。我们将学习 24LC256（一种使用 I²C 的串行 EEPROM）和 TC74（一种同样使用 I²C 协议的温度传感器）。我们将创建一个程序，使用 PIC 作为主设备与这两个设备进行通信。

阅读本章后，您将了解 I²C 协议的工作原理以及如何在 PIC 上进行配置。您还将学习如何使用 TC74 温度传感器和 24LC256 EEPROM。此外，您还应了解什么是 EEPROM 以及我们为何使用它们。

## I²C 通信协议

I²C 代表内部集成电路（Inter-Integrated Circuit），是飞利浦公司于 1982 年设计的一种协议。它是一种同步串行通信设置，仅使用两根线：`SDA` 和 `SCL`。这就是它有时被称为 TWI（两线接口）的原因。该总线可以支持多个主设备和多个从设备。一个简单的设置如图 10-1 所示。

![一个典型的 I²C 总线](img/512435_1_En_10_Fig1_HTML.jpg)

*图 10-1*

与我们在第 9 章中研究的 SPI 通信系统相比，它仅需两根线这一事实是一个优势。然而，该协议还有一些额外的方面使其更加严谨。

## EEPROM

EEPROM 用于永久存储数据。这种 EEPROM 是一种外部设备，但某些 PIC（PIC18F4525 就是其中之一）具有一些内部 EEPROM 存储器。EEPROM 这个术语最初来源于 ROM（只读存储器）。ROM 曾用于存储系统的 BIOS 程序。它们使用非易失性存储器，即断电后不会丢失数据的存储器。

随后，ROM 发展为 PROM（可编程只读存储器）。这意味着用户和制造商都可以将数据永久编程到其中。

接着，我们有了 EPROM，它增加了“可擦除”这一特性。这意味着程序或数据可以被擦除，以便重新编程。EPROM 的唯一问题是必须使用紫外线才能擦除。

最后，我们迎来了 EEPROM，它增加了“电”这一特性。这意味着可以通过向存储器发送适当的电信号来擦除它。这使得 EEPROM 成为一种非常有用的存储器类型，因为它可用于永久存储您不希望因断电而丢失的重要数据。同时，您现在可以轻松更改其内容，使其更加实用。

### 24LC256 EEPROM

这是一款由 Microchip 公司生产的 32k x 8 位串行 EEPROM。它符合 I²C 协议，采用八引脚双列直插式封装以及其他封装形式。这些封装如图 10-2 所示。

![24LC256 的可用封装](img/512435_1_En_10_Fig2_HTML.jpg)

*图 10-2*

我们将使用 PDIP 双列直插式封装。

引脚功能详见表 10-1。

*表 10-1*

| 引脚编号 | 功能 |
| --- | --- |
| 1 | `A0`：三个地址线中的第一个 |
| 2 | `A1`：三个地址线中的第二个 |
| 3 | `A2`：三个地址线中的第三个 |
| 4 | `VSS`：接地端 |
| 5 | `SDA`：数据端；可作为数据输入（数据进入器件）和数据输出（数据从器件输出） |
| 6 | `SCL`：时钟输入端 |
| 7 | `WP`：写保护端 |
| 8 | `VCC`：正电源端 |

24LC256 使用三个地址线 `A0`、`A1` 和 `A2`，使得同一主设备最多可以单独寻址八个 EEPROM。

`WP` 可用于防止对 EEPROM 的意外写入。该引脚为高电平有效，这意味着如果它为逻辑“1”，则无法对 EEPROM 进行写入操作。

24LC256 仅需两个连接即可与主设备通信。它们是：

*   `SCL`，用于将主设备的时钟信号提供给从设备。
*   `SDA`，当主设备向 24LC256 写入数据时，它作为数据输入；当 24LC256 向主设备发送数据时，它作为数据输出。

### 写入 EEPROM

要向 24LC256 写入数据，主机必须发送一个起始位，即在时钟信号为高电平时，数据线从高电平跳变到低电平。该起始位后跟随一个控制字节。该字节的前四位是控制码，即 `1010`。接下来的三位是 EEPROM 的地址位：`A0`、`A1` 和 `A2`。它们必须与实际 EEPROM 上这三个地址引脚所连接的逻辑电平相匹配。最后一位用于确定主机是向 EEPROM 写入数据还是从中读取数据。如果该位为逻辑‘1’，则主机将从 EEPROM 读取数据。如果该位为逻辑‘0’，则主机将向 EEPROM 写入数据。由于我们正在写入 EEPROM，因此该位必须为逻辑‘0’。

被选中的从机现在将生成一个应答位，该应答位在主机生成的第九个时钟脉冲为高电平时，将 `SDA` 线拉低。在主机每传输完一个字节后，都会生成这个应答位。

主机现在将发送它想要写入或读取的 16 位地址的高字节。请注意，由于这是一个 32KB 的设备，它实际上只需要 15 条地址线。这意味着这个高字节的最高有效位无关紧要。从机将再次应答此字节。

然后主机发送地址的低字节，从机应答此字节。

主机现在将发送它想要写入所选地址的数据字节。从机将应答此字节。

主机现在发送一个停止位，即在 `SCL` 线为高电平时，`SDA` 线从低电平到高电平的跳变。

写入操作的这一系列动作如图 10-3 所示。

![写入操作](img/512435_1_En_10_Fig3_HTML.jpg)

*图 10-3*

您可以通过在第一个数据被应答之后、主机发送停止位之前，简单地发送更多数据，来一次性向 EEPROM 中的多个地址写入数据。每写入一个字节的数据后，EEPROM 会自动打开下一个存储位置。

### 从 EEPROM 读取数据

主机将首先发送相同的起始位，随后是带有从机地址的控制字节。该控制字节的最后一位被设置为逻辑‘0’，与写入操作相同。这仍然是一个写入操作，因为主机必须首先写入它想要开始读取操作的地址。

在从机应答了控制字节之后，主机将发送它想要开始读取的地址的高字节和低字节。现在从机将发送一个应答位，之后主机必须发送一个新的起始位。随后是相同的控制码和从机地址信息。然而，这个新控制字节的最后一位被设置为逻辑‘1’，表示主机想要从刚刚发送给从机的地址读取数据。

然后，在从机应答了这个新的控制字节之后，从机将把请求的数据放到 `SDA` 总线上。该数据之后跟随一个非应答位，然后主机发送一个停止位。此读取操作如图 10-4 所示。

![读取操作](img/512435_1_En_10_Fig4_HTML.jpg)

*图 10-4*

同样，您可以通过在发送非应答位和停止位之前简单地请求更多数据，来一次性从多个地址读取数据。每读取一个字节的数据后，EEPROM 会自动打开下一个存储位置。

## TC74 温度传感器

这是一款由 Microchip 公司生产的温度传感器。它采用我使用的五引脚 TO22 封装，或五引脚 SOT-23A 封装。这些封装如图 10-5 所示。

![TC74 的封装](img/512435_1_En_10_Fig5_HTML.jpg)

*图 10-5*

引脚用途详见表 10-2。

*表 10-2*

| 引脚编号 | 用途 |
| --- | --- |
| 1 | `NC`：无连接 |
| 2 | `SDA`：数据输入/输出 |
| 3 | `GND` 注：对于 TO-220 封装，外部散热片连接到地 |
| 4 | `SCL`：时钟输入 |
| 5 | `VCC`：正电源 |

通信方式与 EEPROM 类似，通常只是读取操作。但是，有时可能需要向 TC74 写入数据。

### 读取温度

要读取 TC74 刚刚获取的当前温度，主机必须向 TC74 写入代码 `0X00`。这意味着主机必须首先告诉 TC74 它正在写入一个命令。然后，主机必须告诉 TC74 它想要从中读取数据。TC74 随后将响应温度读数。过程如下：

1.  主机向从机发送一个起始位。
2.  然后主机发送 TC74 的七位地址。默认地址为 `1001 101`。还有另外七个地址，但这些必须由 Microchip 设置。
3.  然后主机将地址字节的第八位设置为逻辑‘0’，以表示它正在向 TC74 写入数据。
4.  然后主机等待来自从机的应答位。
5.  然后主机发送命令字节 `0X00`。
6.  然后主机等待来自从机的应答位。
7.  然后主机发出另一个起始位。
8.  随后是 `1001 101` 地址字节，但这次第八位被设置为逻辑‘1’，以表示主机想要从 TC74 读取数据。
9.  然后主机等待应答位。
10. TC74 随后将发送代表温度读数的八个位。

11. 主机必须响应非应答位和停止位。

此过程如图 10-6 所示。

![../images/512435_1_En_10_Chapter/512435_1_En_10_Fig6_HTML.jpg](img/512435_1_En_10_Fig6_HTML.jpg)

## 图 10-6 读取温度

### 将 I²C 与 24LC256 和 TC74 结合使用

清单 10-1 将演示如何使用此协议与串行 EEPROM 和温度传感器进行通信。

# 清单 10-1 I2C 协议

```c
/*
 * 文件:   12cEEPROMPIC18F4525Prog.c
 * 作者: H. H. Ward 先生
 *
 * 创建于 2018 年 7 月 25 日, 13:19
 */
#include 
#include 
#include 
#include 

// 声明任何变量
unsigned char a,b, i, disData, temp, tempr, thigh, tlow, adhigh, adlow;
float sysTemperature;
unsigned char rxData[12];
unsigned char dataout [8] =
{
    0x41,
    0x6E,
    0x6E,
    0x2C,
    0x57,
    0x61,
    0x72,
    0x64,
};

//声明任何子程序
void ms13delay (unsigned char (t))
{
    for (n = 0; n <t; n++)
    {
        TMR0 = 0;
        while (TMR0 < 255);
    }
}

void MSSP2CInit()
{
    SSPCON1 = 0x28;
    SSPCON2 = 0x00;
    SSPSTAT = 0x00;
    SSPADD =  0x13;
    TRISCbits.RC3 = 1;
    TRISCbits.RC4 = 1;
}

void MSSP2Cidle()
{
    while ((SSPSTAT & 0x04) || (SSPCON2 & 0x1F));
}

void MSSP2Cwait()
{
    while(!PIR1bits.SSPIF);
    PIR1bits.SSPIF=0;
}

void MSSP2CStart()
{
    MSSP2Cidle();
    SSPCON2bits.SEN = 1;
}

void MSSP2CStop()
{
    MSSP2Cidle();
    SSPCON2bits.PEN = 1;
}

void MSSP2CRestart()
{
    MSSP2Cidle();
    SSPCON2bits.RSEN = 1;
}

void MSSP2CNACK()
{
    MSSP2Cidle();
    SSPCON2bits.ACKDT = 1;
    SSPCON2bits.ACKEN = 1;
}

void MSSP2CWrite(unsigned char data)
{
    MSSP2Cidle();
    SEND: SSPBUF=data;
    MSSP2Cidle();
    while(SSPCON2bits.ACKSTAT)
    {
        SSPCON2bits.RSEN=1;
        MSSP2Cwait();
        goto SEND;
    }
}

//-------------------------------------------------
unsigned char MSSP2Cread()
{
    SSPCON2bits.RCEN=1;
    while(!BF);
    SSPCON2bits.RCEN=0;
    return SSPBUF;
}

unsigned char MSSP2CreadNAck()
{
    SSPCON2bits.RCEN=1;
    while(!BF);
    SSPCON2bits.RCEN=0;
    SSPCON2bits.ACKDT=1;
    SSPCON2bits.ACKEN=1;
    MSSP2Cwait();
    return SSPBUF;
}

void writeToEEPROM(unsigned char adhigh, unsigned char adlow, unsigned char edata)
{
    MSSP2Cidle();
    MSSP2CStart();
    MSSP2CWrite(0xA0);
    MSSP2CWrite(adhigh);
    MSSP2CWrite(adlow);
    MSSP2CWrite(edata);
    MSSP2CStop();
    //ms13delay (2);
}

unsigned char readFromEEPROM(unsigned char adhigh, unsigned char adlow)
{
    MSSP2Cidle();
    MSSP2CStart();
    MSSP2CWrite(0XA0);
    MSSP2CWrite(adhigh);
    MSSP2CWrite(adlow);
    MSSP2CRestart();
    MSSP2CWrite(0xA1);
    temp = MSSP2CreadNAck ();
    MSSP2CStop();
    return temp;
}

void displayTemp(float dp)
{
    sprintf(str, "%.1f OC   ", dp);
    writeString(str);
}

void displayTempNeg(float dp)
{
    sprintf(str, "-%.1f OC   ", dp);
    writeString(str);
}

void main()
{
    PORTA = 0;
    PORTB = 0;
    PORTC = 0;
    PORTD = 0;
    TRISA = 0XFF;
    TRISB = 0;
    TRISC = 0;
    TRISD = 0;
    ADCON0 = 0;
    ADCON1 = 0X0F;
    OSCCON = 0X74;
    T0CON = 0XC7;
    setUpTheLCD ();
    MSSP2CInit();
    writeString ("Hello EEPROM");
    line2 ();
    adhigh = 0x01;
    for(adlow=0,b=0;adlow<8;adlow++)
    {
        a = dataout [b];
        writeToEEPROM(adhigh,adlow, a);
        ms13delay (3);
        b++;
    }
    for(adlow=0, b=0;adlow<8;adlow++)
    {
        disData = readFromEEPROM(adhigh,adlow);
        rxData [b] = disData;
        ms13delay (10);
        lcdData = rxData[b];
        lcdOut ();
    }
    ms13delay(30);
    while (1)
    {
        clearTheScreen ();
        writeString ("Temp is");
        line2 ();
        MSSP2Cidle ();
        MSSP2CStart ();
        MSSP2CWrite (0x9A);
        MSSP2CWrite (0x00);
        MSSP2CRestart();
        MSSP2CWrite(0x9B);
        thigh = MSSP2CreadNAck ();
        MSSP2CStop();
        if (thigh & 0b10000000)
        {
            thigh = (~thigh + 1);
            sysTemperature = thigh;
            displayTempNeg(sysTemperature);
        }
        else
        {
            sysTemperature = thigh;
            displayTemp(sysTemperature);
        }
        ms13delay(61);
    }
}
```

### 清单 10-1 分析

第 1 行到第 6 行是标准注释。

第 7 行到第 10 行是常见的包含文件；然而，在第 8 行，我们包含了一个新的头文件 `stdio.h`。这是为了使用 `sprintf` 函数，该函数将用于在 LCD 上显示温度。请注意，由于我在此程序中使用的原型板是 `PICdem2 plus` 板，因此第 10 行中用于 LCD 的包含文件是 `<4BitLCDDemoBoard.h>`。

在第 12 行，我们设置了一些 `unsigned char` 类型的变量，并在第 13 行设置了一个名为 `sysTemperature` 的 `float` 类型变量。这是为了让我们可以选择使用带有小数点的数字。但是，`TC74` 的最大分辨率为 1 `°C`，因此实际上并不需要浮点数。

第 14 行 `unsigned char rxData[12];` 这建立了一个包含 12 个存储位置的空数组。它将用于存储从 `EEPROM` 读回的数据。然而，这将限制我们能从 `EEPROM` 接收的字符数为 12 个。如果你需要更多，则必须在此处增大这个值。

第 15 行 `unsigned char dataout [8] =` 这建立了一个包含八个存储位置的数组，并用以下八个 `ASCII` 值加载它们。这八个 `ASCII` 值将拼出短语“Ann Ward”，即我妻子的名字。这可能与第 14 行存在相同的问题。

第 27 行到第 34 行创建了一个子程序，用于产生一个最小延迟时间为 `13ms` 的可变延迟。

第 35 行 `void MSSP2CInit()` 这设置了将由 `MSSP`（主同步串行端口）用于 `I²C` 操作的一系列子程序中的第一个。第一个子程序将初始化 `MSSP`。

第 37 行 `SSP1CON = 0X28;` 这将 `SSP1CON` 寄存器加载为 `0b00101000`。这意味着 `SSPEN` 位为逻辑‘1’，从而开启 `MSSP` 模块。`CKP` 位在 `I²C` 模式下不使用。然后，位 3 为逻辑‘1’，位 2、1 和 0 均为逻辑‘0’，这将 `MSSP` 设置为 `I²C` 模式，时钟为振荡器频率除以 (`4 × (SSPADD + 1)`)。我们稍后会讨论这一点。

第 38 行 `SSP2CON = 0x00;` 这将 `SSP2CON` 寄存器中的所有位加载为逻辑‘0’。这基本上关闭了所有功能。我们稍后会讨论这些位的用途。

第 39 行 `SSPSTAT = 0X00;` 这将 `SSPSTAT` 寄存器中的所有位加载为逻辑‘0’。这基本上关闭了所有功能。我们稍后会讨论这些位的用途。

第 40 行 `SSPADD = 0X13;` 这将 `SSPADD` 加载为 `0x13`。要理解其作用，我们需要知道对于 `24LC256 EEPROM`，时钟信号的最大频率是 `100kHz` 或 `400kHz`。我们将使用 `100kHz`。在第 37 行，我们选择将 `I²C` 模块的时钟频率设置为振荡器频率除以 (`4 × (SSPADD + 1)`)。在第 150 行，我们将振荡器频率设置为 `8MHz`。因此，要将其分频到 `100kHz`，我们必须将 `8MHz` 除以 `80`。这个值 `80` 将由 `4 × (SSPADD +1)` 组成。这意味着 `SSPADD` 寄存器中的值必须是 19，即十六进制的 `13`。这就是我们将 `SSPADD` 寄存器加载为 `0X13` 的原因。

第 41 行 `TRISCbits.RC3 = 1;`
第 42 行 `TRISCbits.RC4 = 1;` 这两行将相应的位设置为输入。

第 44 行 `void MMSP2Cidle ()` 这创建了一个用于检查 `I²C` 模块是否空闲的子程序。在尝试任何操作之前都应执行此检查，以避免总线上的任何冲突。

第 46 行 `while ((SSPSTAT & 0x04) || (SSPCON2 & 0x1F));` 第一个测试检查主设备是否正在发送数据。第二个测试检查确认、接收使能、停止、重复起始或起始是否处于激活状态。如果这些测试中的任何一个结果为真，则 `PIC` 必须等待，直到它们变为假（即 `I²C` 处于空闲状态）。

第 48 行 `void MSSP2Cwait()` 这设置了一个子程序，使 `PIC` 等待，直到 `MSSP2` 模块完成操作。

第 50 行 `while(!PIR1bits.SSPIF);` 这使 `PIC` 等待，直到 `MSSP` 模块的中断标志 `PIR1bits.SSPIF` 变为逻辑‘1’。当主设备从从设备接收到完整的八位数据时，就会发生这种情况。请注意，我们没有使用此操作来产生中断，因为我们没有使能任何中断。我们只是用它来检查主设备是否已从从设备接收到完整数据。

第 51 行 `PIR1bits.SSPIF = 0;` 这将中断标志复位回逻辑‘0’，以便我们可以在从从设备接收到接下来的八位数据后，测试它是否再次变为逻辑‘1’。请注意，此中断标志不会自动复位回逻辑‘0’。

第 53 行 `void MSSP2CStart()` 这是一个子程序，用于生成向从设备发送数据所需的起始位。

第 55 行 `MSSP2idle ();` 在这个 `MSSP2start` 子程序内部，我们做的第一件事是调用 `MMSP2idle` 子程序。这是为了确保 `MMSP` 没有仍在执行某些操作。

第 56 行 `SSPCON2bits.SEN = 1;` 接下来我们要做的是将 `SSPCON2` 控制寄存器的位 0 设置为逻辑‘1’。这将生成序列的起始位。

第 58 行 `void MSSP2CStop()` 这创建了一个生成停止位的子程序。

第 60 行 `MSSP2idle ();` 在这个 `MSSP2Stop` 子程序内部，我们做的第一件事是调用 `MMSP2idle` 子程序。这是为了确保 `MMSP` 没有仍在执行某些操作。

第 61 行 `SSPCON2bits.PEN = 1;` 接下来我们要做的是将 `SSPCON2` 控制寄存器的位 2 设置为逻辑‘1’。这将生成序列的停止位。

第 63 行 `void MSSP2CRestart()` 这创建了一个生成重启位的子程序。如果我们产生了冲突，可能需要用到它。

第 65 行 `MSSP2idle ();` 在这个 `MSSP2CRestart` 子程序内部，我们做的第一件事是调用 `MMSP2idle` 子程序。这是为了确保 `MMSP` 没有仍在执行某些操作。

第 66 行 `SSPCON2bits.RSEN = 1;` 接下来我们要做的是设置 `SSPCON2` 寄存器的位 1。这将重新发送起始位。

第 68 行 `void MSSP2CNACK()` 这创建了一个子程序，用于生成主设备在传输结束时将发送给从设备的非确认信号。

第 70 行 `MSSP2idle ();` 在 `MSSP2CNACK` 子程序内部，我们做的第一件事是调用 `MMSP2idle` 子程序。这是为了确保 `MMSP` 没有仍在执行某些操作。

第 71 行 `SSPCON2bits.ACKDT = 1;` 接下来我们要做的是设置非确认脉冲。

第 72 行 `SSPCON2bits.ACKEN = 1;` 这将启动时钟，以向从设备发送 `NACK` 信号。

第 74 行 `void MSSP2CWrite(unsigned char data)` 这设置了一个子程序，用于向从设备写入一个字节的数据。

第 76 行 `MSSP2idle ();` 在这个 `MSSP2CWrite` 子程序内部，我们做的第一件事是调用 `MMSP2idle` 子程序。这是为了确保 `MMSP` 没有仍在执行某些操作。

第 77 行 `SEND: SSPBUF = data;` 我们创建了一个名为“SEND”的标签，因为程序可能需要从其他地方跳转到这一行。接下来我们要做的是将待发送给从设备的数据加载到 `SSPBUF` 中。请注意，`data` 是该子程序的一个局部变量。当我们调用此子程序时，必须发送一些信息，这些信息将被加载到这个名为 `data` 的局部变量中。

第 78 行 `MSSP2idle ();` 接下来我们要做的是调用子程序 `MSSP2idle`，以确保我们等待直到 `PIC` 空闲。

第 79 行 `while (SSPCON2bits.ACKSTAT)` 这测试从设备是否已发回确认信号。如果已发回，则 `ACKSTAT` 位上的逻辑电平会变低。如果它仍然是逻辑‘1’，则表示尚未发送确认，此测试的结果将为真。微控制器随后必须执行花括号内列出的以下指令。

第 81 行 `SSPCON2bits.RSEN = 1;` 这将 `RSEN`（重新发送使能位）设置为逻辑‘1’。这使得 `PIC` 能够尝试重新发送相同的数据。这是必要的，因为从机尚未将 `ACKSTAT` 位设置为逻辑‘0’。该信号用于告知主机，从机已接收到主机发送的数据。

第 82 行 `MSSP2wait ();` 这将调用 `MSSP2wait` 子程序，使 `PIC` 等待，直到其停止。

第 83 行 `goto SEND;` 这将使 `PIC` 返回到第 77 行，在那里它将尝试再次发送数据。这利用了程序中的标签。

# I²C与EEPROM通信代码讲解

## 第 87 行 `unsigned char MSSP2Cread()`

这将创建一个子程序，用于读取 I²C 总线上的内容。它将把一个 `unsigned char` 类型的变量发送回调用该子程序的位置。

## 第 89 行 `SSPCON2bits.RCEN = 1;`

我们做的第一件事是设置 SSPCON2 SFR 的第 3 位。这是 MSSP 的接收使能引脚。这使得 MSSP 能够在 I²C 总线上接收数据。

## 第 90 行 `while (!BF);`

这用于测试 SSPSTAT SFR 的 BF（缓冲区满）标志是否为逻辑‘0’。如果是，则主机的 SSPBUF 尚未满，从机仍在发送数据。因此，PIC 必须等待，直到 SSPBUF 满为止。

请注意，这种格式标识了实际的位，而没有使用之前使用的 `SSPSTATbits.BF` 方法。使用哪种方法实际上是个人的偏好。我倾向于包含 SFR 引用，因为它能提醒我该位实际关联的是哪个 SFR。

## 第 91 行 `SSPCON2bits.RCEN = 0;`

一旦 BF 位变为逻辑‘1’，PIC 就可以继续执行这条指令。这将实际关闭 MSSP2C 接收数据的能力。这也意味着主机已将来自从机的八个位读入其 SSPBUF。因此，我们可以结束该子程序。

## 第 92 行 `return SSPBUFF;`

这将使用 `return` 指令结束子程序，并将 SSPBUF 中的数据作为 `unsigned char` 发送回调用它的位置。

## 第 94 行 `unsigned char MSSP2CreadNAck()`

这将创建一个从从机读取数据的子程序。该子程序还将产生非应答信号。在子程序结束时，PIC 会将一个变量发送回调用它的位置。

## 第 96 行 `SSPCON2bits.RCEN = 1;`

这将该位设置为逻辑‘1’，从而使模块能够从从机接收数据。

## 第 97 行 `while (!BF);`

这将使 PIC 等待其 SSPBUF 填满来自从机的数据。

## 第 98 行 `SSPCON2bits.RCEN = 0;`

现在禁用 I²C 模块的接收模式。

## 第 99 行 `SSPCON2bits.ACKDT=1;`

这将设置 SSPCON2 SFR 的第 5 位。这将在此引脚上放置一个逻辑‘1’，即非应答信号。

## 第 100 行 `SSPCON2bits.ACKEN=1;`

这将设置 SSPCON2 SFR 的第 4 位。这将启动 SDA 和 SCL 引脚上的应答序列。这将传输 ACKDT 位上的数据。

## 第 101 行 `MSSP2wait ();`

这将调用等待子程序。

## 第 102 行 `return SSPBUF;`

这将使用 `return` 指令结束子程序，并将 SSPBUF 中的数据作为 `unsigned char` 发送回调用它的位置。

## 第 104 行 `void writeToEEPROM (unsigned char adhigh, unsigned char adlow, unsigned char edata)`

这将创建一个用于写入 EEPROM 的子程序。当它被调用时，它期望接收三个 `unsigned char` 类型的变量。这三个变量是：

*   `adhigh`：此变量将保存我们要写入的 EEPROM 地址的高字节数值。
*   `adlow`：此变量将保存我们要写入的 EEPROM 地址的低字节数值。
*   `edata`：此变量将保存我们要写入刚刚指定地址的数据。

## 第 106 行 `MSSP2idle ();`

这将调用基本子程序，以确保 I²C 总线不忙。

## 第 107 行 `MSSP2CStart();`

这将调用子程序，向从机发送起始信号。

## 第 108 行 `MSSP2Write(0XA0);`

这将调用子程序写入 EEPROM。它将数据 `0XA0` 发送给它。`0XA0` 构成了必须首先发送给 EEPROM 的控制字节。其二进制形式为 `0b10100000`，其中 `0b1010` 是用于读写操作的四位控制码。然后，位 3、2 和 1 均为逻辑‘0’，因为这是该特定 EEPROM 的地址。请注意，三个地址引脚 A2、A1 和 A0 都连接到逻辑‘0’。最后一位，即位 0，用于告知 EEPROM 主机是写入还是读取 EEPROM。该位为逻辑‘0’表示主机想要写入 EEPROM，这正是我们现在想要做的；而该位为逻辑‘1’表示主机想要从 EEPROM 读取数据。

## 第 109 行 `MSSP2Write(adhigh);`

现在写入我们想要写入的 16 位地址的高字节。

## 第 110 行 `MSSP2Write(adlow);`

现在写入我们想要写入的 16 位地址的低字节。

## 第 111 行 `MSSP2Write(edata);`

现在我们已经告知了 EEPROM 我们要写入的地址，我们可以写入实际想要写入的数据。请注意，在此数据写入后，EEPROM 将自动使下一个地址可供写入。通过这种方式，主机只需发送下一个数据字节。

## 第 112 行 `MSSP2Stop ();`

这将调用子程序，向从机发送停止位。

## 第 114 行 `unsigned char readFromEEPROM(unsigned char adhigh, unsigned char adlow)`

这将创建一个从 EEPROM 读取数据的子程序。当它被调用时，它期望接收两个字节。第一个字节是我们要开始读取的第一个地址的高字节。第二个字节是低字节。

第 116 行到第 121 行与写入 EEPROM 子程序相同。您会注意到，第 119 行的控制字节与我们写入 EEPROM 时相同，目的是告知它我们要读取的第一个数据字节的地址。

## 第 122 行 `MSSP2Restart ();`

这将调用重启子程序，因为我们要发送第二个起始信号。

## 第 123 行 `MSSP2Write (0XA1);`

这将向 EEPROM 发送另一个控制字节，但这次位 0 是逻辑‘1’。这是因为我们现在要从刚刚发送的地址读取数据。

## 第 124 行 `temp = MSSP2ReadNAck ();`

这将调用子程序从该地址读取数据，同时向从机发送一个非应答信号。请注意，变量 `temp` 将加载此子程序返回的数据。这意味着在子程序结束时，SSPBUF 的最终内容将被加载到 `temp` 中。这就是你如何利用第 101 行的 `return` 指令。

## 第 125 行 `MSSP2Stop ();`

这将调用 MSSP2Stop 子程序来产生一个停止信号。

## 第 126 行 `return temp;`

这将结束子程序并返回 `temp` 的值。

## 第 128 行 `void displayTemp(float dp)`

这将创建一个子程序，用于向 LCD 发送一个 `float` 类型的变量（基本上是一个带小数的数字）。它期望接收一个值，该值将被加载到局部变量 `dp` 中。

## 第 130 行 `sprintf(str, “%.1f OC ”, dp);`

这将调用 `sprintf` 函数，该函数位于头文件 `stdio.h` 中。这是一个开源的头文件，包含程序员可以免费使用的各种函数。

它将使用变量 `str`，该变量是 `stdio.h` 文件的一部分。`“%.1f”` 用于设置显示中使用的小数位数。数字‘1’表示我只使用一位小数。`OC` 是显示读数单位为摄氏度的字符。最后的 `dp` 是变量，调用子程序时发送给它的数据将被加载到该变量中。

## 第 131 行 `writeString (str);`

这将调用子程序 `writeString`，该子程序位于我的头文件 `4BitLCDDemoBoard.h` 中。它将变量 `str` 中的数据发送给该子程序。

## 第 133 行 `displayTempNeg(float dp)`

这与之前创建的子程序类型相同，但这次用于显示负温度值。区别在于第 135 行，其中包含一个负号，如下所示：`sprintf(str, "-%.1f OC ", dp);`。在这条指令中，我们添加了一个“-”符号，它将显示在 LCD 读数前面。

第 139 至 151 行是主循环中的标准设置指令。

## 第 152 行 `setUpTheLCD ();`

这调用子程序来设置 LCD。

## 第 153 行 `MSSP2Init ();`

这调用子程序将 MSSP 模块设置为 I²C 通信模式。

第 154 和 155 行向 LCD 写入数据，然后将光标发送到 LCD 第二行的开头。

## 第 156 行 `adhigh = 0X01;`

这将地址高字节的期望值加载到变量 `adhigh` 中。

## 第 157 行 `for (adlow=0,b=0;adlow<8;adlow++)`

这设置了一个 `for` 循环，首先将两个全局变量 `adlow` 和 `b` 加载为零。然后询问变量 `adlow` 是否小于 8，由于它刚被设置为零，所以条件成立。这使得 PIC 执行循环内的指令，并在循环结束时递增变量 `adlow` 的值。然后它会再次询问 `adlow` 是否小于 8。

# PIC微控制器I²C通信程序分析

这使得PIC执行循环指令八次。

### 第 159 行 `a = dataout [b];`
这是for循环中的第一条指令。它将数组`dataout`中第一个内存位置的内容加载到全局变量`a`中。这是因为此时方括号内的变量`b`的值为`0`。请注意，数组`dataout`的内容在第16至25行中定义。

### 第 160 行 `writeToEEPROM (adhigh, adlow, a);`
这调用`writeToEEPROM`子程序，并向其发送它期望的三个变量：
*   `adhigh`是包含我们要写入地址的高字节的字节。它在第155行被设置为`0X01`。
*   `adlow`是包含我们要写入地址的低字节的字节。由于这是第一次运行循环，该字节将为第157行设置的`0`。然而，每次我们通过循环时，它都会递增。
*   `a`是加载了我们要存储在EEPROM中的数据的字节。由于这是第一次运行循环，该数据将是存储在数组`dataout`的第一个（即第0个）位置的数据。然而，每次我们通过循环时，它都会递增。

这三个字节将被加载到子程序的局部变量中；参见第104行。

### 第 160 行 `13msdelay (3);`
这调用可变延迟子程序并运行三次，产生大约40毫秒的延迟。这允许写入操作完成。

### 第 161 行 `b++;`
这递增变量`b`中的值。这是必需的，以便在第159行中，数组`dataout`中下一个内存位置的内容将被加载到变量`a`中。

通过这种方式，数组`dataout`的全部内容（拼写为“Ann Ward”）将被写入EEPROM中的指定地址。

第164至171行创建了一个类似的for循环，但这次用于从相同的内存位置读回相同的数据，并将其存储在数组`rxdata`中。然后将数据显示在LCD上。

最有趣的指令如下：

### 第 165 行 `disData = readFromEEPROM(adhigh, adlow);`
这利用了以下事实：在创建子程序`unsigned char readFromEEPROM(unsigned char adhigh, unsigned char adlow)`时，我们在声明中使用了术语“unsigned char”。这意味着该子程序将使用`return`关键字返回一个`unsigned char`类型的变量，供调用指令使用：`return temp;`。在这种情况下，调用会将这个变量`temp`加载到变量`disData`中。

我解释所有这些的原因是，如果你不打算将变量连接到子程序的调用指令，那么你应该在子程序的声明中使用术语“void”。此外，你也不需要子程序末尾的“return”指令。

思考一下，在这部分编程中节省了一条指令。你能想到是什么吗？我将在本章末尾向你展示。

### 第 172 行 `13msdelay (30);`
这产生大约1秒的延迟。

### 第 173 行 `while (1)`
程序的第一阶段已完成，即我们已将数据写入EEPROM，然后将其读回并显示在LCD上。下一阶段是使用TC74（一个使用I²C协议的温度传感器）持续监测温度。

这条指令设置了一个无限循环，以确保我们不会再次运行任何先前的指令。

### 第 175 行 `clearTheScreen ();`
这调用子程序清除LCD显示屏上的所有数据，并将光标发送到第一行的第一个位置（即“起始”位置）。此子程序位于我的头文件中。

### 第 176 行 `writeString (“Temp is”);`
这将字符串“Temp is”写入LCD。

### 第 177 行 `line2 ();`
这调用子程序将LCD上的光标移动到第2行的开头。这是为了准备显示温度。

### 第 178 行 `MSSP2idle ();`
这调用子程序检查I²C总线是否空闲。

### 第 179 行 `MSSP2Start ();`
这调用子程序生成起始位。

### 第 180 行 `MSSP2Write (0X9A);`
这调用子程序将数据`0X9A`写入TC74。十六进制值`0X9A`对应二进制`0b10011010`；有关十六进制转二进制等的说明，请参阅附录。数据`1001 101x`是TC74的默认地址。还可以有七个其他地址，但要使用其中一个，你必须向制造TC74的Microchip公司进行设置。最低有效位（LSB），即位0，显示为无关位`X`，它决定了主设备是向TC74写入还是从TC74读取。如果该位是逻辑`0`（就像本指令中的情况），则主设备想要写入TC74。逻辑`1`则表示主设备想要从TC74读取。

### 第 181 行 `MSSP2Write (0X00);`
这调用`MSSP2Write`子程序，并将数据`0X00`发送到TC74。这是主设备接下来将要读取的寄存器的地址，也是TC74获取温度后存储温度的地址。

这两条指令共同准备让TC74将当前温度读数发送给主设备。

### 第 182 行 `MSSP2Restart ();`
这调用重启子程序以生成另一个启动信号。

### 第 183 行 `MSSP2Write (0X9B);`
这再次调用写入子程序，但这次将发送默认地址，但位0设置为逻辑`1`。十六进制值`0X9B`对应二进制`0b10011011`；有关十六进制转二进制等的说明，请参阅附录。这是为了告诉TC74，主设备想要从TC74读取，并且从它上次发送的地址（即地址`0X00`）读取。

### 第 184 行 `thigh = MSSP2ReadNAck ();`
这调用带有无应答（No Acknowledgment）的读取子程序。这将把该子程序完成时返回的数据加载到`thigh`变量中。通过这种方式，TC74的温度读数将被加载到变量`thigh`中。请注意，我们不会像使用TC72那样使用`tlow`，因为TC74的定义是 `±` 1`°`C。我们不需要小数值。而且，我们只需要一个八位寄存器。

### 第 185 行 `MSSP2Stop ();`
这调用子程序生成停止位。

至此，TC74的读取结束。

### 第 186 行 `if (thigh & 0b10000000)`
这是用于测试温度读数是否为负值的指令。要理解该指令的工作原理，你必须明白TC74是通过对实际二进制数值进行**补码**运算来表示负值的。这样一来，它能确保二进制数的第7位为逻辑`1`。

该指令会对两个值的每一位执行逻辑与运算。唯一会产生逻辑`1`的与运算，发生在`thigh`变量的第7位与二进制数`0b10000000`的第7位之间。通过这种方式，该指令用于测试`thigh`变量的第7位是否为逻辑`1`。如果它是逻辑`1`，则测试结果为真，这意味着发送的值是一个负值的补码。

此操作称为位测试。

### 第 188 行 `thigh = (~thigh + 1);`
如果第186行的测试结果为真，这是PIC必须执行的一系列指令中的第一条。该指令对`thigh`中的值执行补码运算。这是通过反转`thigh`中的所有位来实现的；`~`是C语言中用于位反转的指令。然后它会将结果加1，以完成补码运算。这样一来，`thigh`中的二进制数将成为温度的实际值，但我们知道它是负值，因此必须在其前面显示`-`号。

### 第 189 行 `sysTemperature = thigh;`
该指令将`thigh`中的值复制一份加载到变量`sysTemperature`中。

### 第 190 行 `displayTempNeg (sysTemperature );`
该指令调用显示负值的子程序，并将变量`sysTemperature`中的数据发送给该子程序。

### 第 192 行 `else`
该指令创建了一个条件语句，用于说明如果第186行的测试结果为假时PIC应执行的操作。请注意，只有当测试结果为假时，PIC才会执行这些指令。如果测试结果为真，PIC将跳过这些指令，直接执行到第197行。

### 第 193 行 `sysTemperature = thigh;`
该指令将`thigh`的副本加载到`sysTemperature`中，但我们现在知道这个值是正数。

### 第 194 行 `displayTemp (sysTemperature);`
该指令调用子程序来显示温度，且温度前面不显示负号。

### 第 195 行 `13msdelay (61);`
该指令产生一个2秒的延时。

我希望这个分析能帮助你理解如何在PIC微控制器上使用I²C通信。

图10-7和图10-8展示了程序运行的情况。我使用的是PIC演示板，因为我手头没有TC74和24LC256。不过，我希望你能看到程序是正常工作的。

![../images/512435_1_En_10_Chapter/512435_1_En_10_Fig8_HTML.jpg](img/512435_1_En_10_Fig8_HTML.jpg)
图 10-8 来自TC74的温度读数

![../images/512435_1_En_10_Chapter/512435_1_En_10_Fig7_HTML.jpg](img/512435_1_En_10_Fig7_HTML.jpg)

图 10-7 显示来自 EEPROM 数据的显示屏

### 一点思考

回顾第 166 行和第 167 行：

*   `disData = readFromEEPROM(adhigh,adlow);`

*   `rxData [b] = disData;`

这两行可以合并如下：

`rxData[b] = readFromEEPROM(adhigh,adlow);`

这样同样可以正常工作，并且节省了一行程序代码。子程序末尾有返回指令。该返回指令会简单地将子程序返回的数据加载到数组 `rxData` 中由变量 `b` 的值所指示的位置。

## 总结

在本章中，我们学习了 PIC 如何使用 I²C 协议与外部设备通信。我们还学习了单个主设备如何与两个从设备通信。

我们研究了如何使用 24LC256 EEPROM 在外部永久存储数据，以及如何对其进行写入和读取操作。

我们学习了如何使用 TC74 监测温度，以及它如何被 PIC 控制。

在下一章中，我们将学习 PIC18F4525 中的最后一个通信模块，即 UART：通用异步收发传输器。