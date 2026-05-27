# 第 15 章 音频效果

了解了如何使用 Arduino 播放采样后，现在是时候探索使用 Arduino 进行一些信号处理了。这就是 Arduino 接收声音，以某种方式处理它，然后输出声音，整个过程是连续的。虽然 `Arduino Uno` 上读写内存的缺乏严重限制了在这方面可以做的事情，但通过添加一些额外的芯片，你可以创造出许多惊人的音频效果。

## 首先构建你的声卡

在开始探索如何操控声音之前，你必须构建所需的额外部件，为 Arduino 提供所需的内存存储和音频输入/输出能力。

你不能添加可用于使用 C 语言存储变量和数组的内存，但可以添加所谓的*分页*内存。你在第 [13 章](http://dx.doi.org/10.1007/978-1-4842-1721-4_13) 的 `SpoonDuino` 项目中看到了这种分页内存的一个例子。主要区别在于你必须显式地处理内存地址分配。例如，在 C 语言中，如果你声明一个变量并给它命名，编译器会负责分配一个内存地址来存储它，并确保没有其他变量使用相同的地址。使用分页内存时，你的程序代码必须显式地执行此操作。因此，例如，`SpoonDuino` 项目将 `EEPROM` 存储划分为多个“槽位”，用于存储波形表及其名称。

对于这个项目，你不需要永久性内存，而是需要快速访问的读写内存作为缓冲区，以保存采样，以便你可以处理它们。你还需要添加一个 A/D 转换器以及一个输入和输出放大器。此外，为了能够在不同效果之间切换，我在板上包含了一个十六进制开关。它连接到四个引脚，是一个有 16 个位置的旋转开关。该板的框图如图 15-1 所示。请注意，每个模块都引用了该模块的完整原理图。

**麦克风** -> **模拟输入** -> **Arduino**
**M** -> **耳机插孔**
**输入放大器** -> *图 15-2*
**耳机** <- **输出放大器** <- **D/A** <- *图 15-3*
**SPI 总线** <-> **耳机插孔**
**内存** <- *图 15-4*
**十六进制开关**

***图 15-1.** 声卡框图*

### 放大器

该声卡使用带有内置麦克风的耳机，类似于呼叫中心使用的耳机。

令人惊讶的是，这些是我当地旧货店里最便宜的耳机类型。声卡需要放大器来驱动耳机，并将麦克风信号放大到驱动 Arduino 内部 A/D 转换器所需的 5V。输入放大器的原理图如图 15-2 所示。

**电路描述：**
麦克风通过一个 0.1uF 电容进行交流耦合。两级放大器均使用 `MCP602` 运算放大器。第一级增益为 10（由 47K/4K7 电阻比决定），第二级增益为 5.7（由 27K/4K7 电阻比决定），总增益为 57。两个放大器的正输入端都连接到一个虚拟信号地，该虚拟地由两个 510R 电阻构成，并跨接了去耦电容。请注意，5V 电源并非直接取自 Arduino，而是先经过滤波，因此带有后缀“f”。

***图 15-2.** 输入放大器*

虽然 `MCP602` 并非功率放大器，但其输出电流足以驱动某些耳机。其输出短路电流为 22mA，低于芯片的绝对额定电流，因此耳机不会使放大器过载。输出放大器如图 15-3 所示。

该电路用差分信号驱动耳机。输出插孔插座上并未连接地线，只有左声道和右声道信号。信号从 A/D 转换器取出，分别送入一个反相放大器和一个同相放大器，两者增益均为 1。这确保了仅用 5V 电源就能在耳机上实现完整的 10V 摆幅，从而获得最大音量。10uF 电容用于确保直流分量不会进入耳机。输入和输出放大器都应在靠近芯片的电源轨上安装一个 0.1uF 陶瓷电容。

***图 15-3.** 输出放大器*

### 数字电路

声卡板的其余部分如图 15-4 所示，包含存储器、A/D 转换器、重建滤波器、十六进制开关以及电源滤波电路。

电源滤波电路从 Arduino 引脚获取 5V 电压，并对其进行滤波以减少电源的数字噪声。它通过使用所谓的*π型电路*来实现这一点。滤波器的输出标记为 5Vf，用于为放大器电路供电。电感值不是特别关键，只需安装一个空间允许范围内尽可能大的电感即可。这种滤波器被称为*π型滤波器*。0.1uF 电容应为陶瓷电容，用于处理高频信号；而较大值的电容同样不是特别关键，可以是任何类型的电容。

`23LC1024` 是 1Mbit 存储器芯片，组织为 128K x 8 位，因此这里的两片芯片总共提供 256K 的存储空间。并非必须安装两片芯片，我在此处的大部分工作只使用了一片芯片。该存储器连接到 `SPI` 总线，并与 12 位 A/D 转换器共享该总线。

十六进制开关是一个 16 位、4 位旋转开关，会输出开关位置的二进制表示。它连接到四个模拟输入引脚，但在代码中，这些引脚仅被用作普通数字输入。有多种类型的开关可供选择，从小旋钮到螺丝刀调节，可提供 16 或 10 个位置。

***图 15-4.** 数字电路*

### 构建

我以扩展板的形式在条孔板上构建了该电路。我使用了长的双面排针，并将数字连接（引脚 8 及以上）的引脚弯折，以适应那一排连接器上额外的 0.05 英寸间距。只要可能，我在使用 IC 时总是使用插座，这样我就可以选择不安装第二片存储器芯片。构建过程的照片如图 15-5 所示。

![](img/index-391_1.jpg)

***图 15-5.** 实物电路板*

### 使用声卡

`Arduino` 中的 A/D 转换器首次转换需要 25 个时钟周期，后续转换需要 13 个时钟周期。这些时钟周期是馈送给 A/D 转换器的，由系统时钟通过预分频器电路产生。该预分频器通常设置为 128 分频，在标准的 `Arduino` 系统时钟 16MHz 下，A/D 时钟为 125KHz。这意味着你可以获得每秒 `125,000/13 = 9615` 个样本的采样率。然而，通过调整这个预分频器，你可以使其运行得更快。数据手册警告说，为了获得转换器的满分辨率，驱动 A/D 的速率不应超过 200KHz，但接着又指出，频率高达 1 MHz 时并不会显著降低 ADC 分辨率。这为你提供了绿灯，可以将预分频比改为 16 分频，从而获得略低于每秒 77K 个样本的采样率。当然，这只是读取 A/D 转换器的速度；你还需要对这些读取值进行处理，这也会消耗时间。你每秒能处理的样本数将远低于此值。

基本上，你在这里拥有的声卡是一个小型录音/回放系统；可以从 Arduino 内部的 10 位 A/D 转换器读取数据，并将其传输到 12 位 D/A 输出。当然，这不会很令人兴奋，但这是对系统的一个简单测试。该简单测试如清单 15-1 所示。

**清单 15-1.** 简单输入/输出

```cpp
// 简单输入/输出 - Mike Cook
#include <SPI.h>

#define CS1_BAR 9
#define CS2_BAR 8
#define CS_ADC_BAR 10
#define AD_LATCH 6
#define Hold_BAR 7

void setup() {
  // 初始化 SRAM 的控制引脚
  pinMode( CS1_BAR, OUTPUT);
  digitalWrite( CS1_BAR, HIGH);
  pinMode( CS2_BAR, OUTPUT);
  digitalWrite( CS2_BAR, HIGH);
  pinMode( CS_ADC_BAR, OUTPUT);
  digitalWrite(CS_ADC_BAR, HIGH);
  pinMode( AD_LATCH, OUTPUT);
  digitalWrite(AD_LATCH, HIGH);
  pinMode( Hold_BAR, OUTPUT);
  digitalWrite( Hold_BAR, HIGH);

  SPI.begin();
  SPI.setDataMode(SPI_MODE3);
}
```

## 初始代码与原理说明

```c
SPI.setClockDivider(SPI_CLOCK_DIV2); // 8MHz 时钟，这是最大时钟速度

// 设置快速 ADC 模式

ADCSRA = (ADCSRA & 0xf8) | 0x04; // 设置 16 分频

pinMode(2,OUTPUT); // 用于监控采样率

}

void loop(){

static int sampleIn;

sampleIn = analogRead(0); // 用下面的语句替换

//sampleIn = analogRead(0) << 2;

ADwrite(sampleIn);

PORTD ^= 0x4; // 每个样本切换引脚以检查采样率

}

void ADwrite(int data){

// digitalWrite(CS_ADC_BAR, LOW); - 下面的直接寻址

PORTB &= ~0x4;

SPI.transfer(((data >> 8) & 0x0f) | 0x70);

SPI.transfer(data & 0xff);

//digitalWrite(CS_ADC_BAR, HIGH); - 下面的直接寻址

PORTB |= 0x4;

//digitalWrite(AD_LATCH, LOW); - 下面的直接寻址

PORTD &= ~0x40;

//digitalWrite(AD_LATCH, HIGH); - 下面的直接寻址

PORTD |= 0x40;

}
```

代码首先初始化了用于模数转换器和存储器的 `SPI` 引脚，尽管此处未使用存储器。`setup` 函数启动 `SPI` 总线并将其速度设置为最高 8MHz。通过设置 16 倍分频比，内部模数转换器得以加速。

随后，`loop` 函数从模数转换器读取一个采样值，并将其输出到数模转换器。最后一步由 `ADwrite` 函数完成，该函数将传入的数据拆分为两个字节，并通过 `SPI` 总线发送至模数转换器。芯片使能和锁存信号通过直接端口访问发送至芯片，但等效的写入命令以注释形式显示。最后，每处理一个采样，引脚 2 的电平被翻转。

这样做的目的是，我可以在示波器上观察该引脚，并检查程序生成的采样率。

对于此程序，其采样率稳定在非常可观的 44.6KHz。

模数转换器和数模转换器之间存在一些不匹配——输入为 10 位，输出为 12 位。就目前情况而言，这将产生一个仅为数模转换器最大输出能力四分之一的信号。如果你将采样读取指令替换为下方注释掉的那一行，实际上就是将输入乘以四，从而使信号更响亮。当然，这也会使噪声更大，但你可能不会注意到的是，信号的直流电平也会移至范围中间。有时需要注意这一点，例如在下一个项目中。

### 环形调制器（戴立克变声器）

现在，虽然那段代码可能不那么令人兴奋，但有一种方法可以使其变得有趣得多。当时新播出的电视节目《神秘博士》的第二个故事涉及了戴立克及其电子变声。这让我这个 12 岁的孩子着迷不已，很快我就发现自己在制作一个环形调制器来模仿它们。只需添加几行代码，你就可以将之前的程序变成一个环形调制器。

环形调制器简单地将两个信号相乘。生成的信号是两个信号的和与差。“环形调制器”这个名称源于使用音频变压器进行调制时的电路外观。戴立克使用 30Hz 的正弦波与语音信号进行调制。一种稍微简单的生成方法是使用三角波。听起来几乎一样。因此，要制作一个戴立克变声器，请获取之前的程序，并将 `loop` 函数替换为清单 15-2 中的代码。

`清单 15-2.` 戴立克变声器

```c
float mod = 0.5;

float increment = 0.0035;

int sampleIn, sampleOut;

int midPoint = 2048;

void loop(){

// 生成三角波
mod += increment;

if(mod > 0.90 || mod < 0.02) {

increment = -increment;

mod += increment;

}

sampleIn = (analogRead(0) <<2 ) -midPoint;

sampleOut = (float)sampleIn * mod;

ADwrite(sampleOut + midPoint);

PORTD ^= 0x4; // 每采样一次翻转引脚，用于检查采样率

}
```

注意使用了浮点变量。这会大大降低速度，通常不会使用，但在此程序中，采样率仍略高于 16.5KHz，因此情况不算太糟。变量 `mod` 通过在每次采样传输时加上或减去一个小的增量，在 0.9 和 0.02 之间斜坡变化。通过更改 `if` 语句中的数字，可以轻松更改这些限制。它们用于检测调制变量范围的末端。增量的大小以及完成一次循环所需的时间决定了调制频率。虽然你可以计算这个值，但我只是观察了示波器上的输出，并调整数值直到接近 30Hz。

输入采样通过左移提升至 12 位，然后通过减去中点值将其转换为正/负数。这使得采样范围在 +/- 2047（大致如此）之间，然后乘以调制变量，就得到了一个环形调制的“戴立克”采样。

最后，在输出采样之前将中点值加回，将直流电平提升至数模转换器输出的中点。图 15-6 显示了调制口哨声的示波器轨迹。

![调制口哨声](img/index-394_1.jpg)

`图 15-6.` 调制口哨声

你可能想尝试通过更改 `if` 语句中的范围值来改变调制深度。

你可能还想尝试不同的调制波形，例如使用查找表生成正弦波来代替三角波，就像你在[第 12 章](http://dx.doi.org/10.1007/978-1-4842-1721-4_12)中所做的那样。

### 更多效果与FIFO概念

通过添加额外的存储器，你可以产生各种效果。许多代码是所有效果共用的，例如对数模转换器、存储器和设置的访问。我将要做的是逐一审视每种效果，以及实现它所需的简短代码，然后在章节末尾将它们整合成一个完整的程序清单。

但在此之前，你必须理解一个重要的概念，即 FIFO 存储器。FIFO 代表先进先出。也就是说，你可以将任意数量的采样放入一个内存缓冲区，当你取出它们时，你得到的第一个采样就是你放入的第一个采样。理论上，发生的事情是，你将一个采样放入 FIFO 的输入端，它会依次移动直到到达输出端，并停留在那里等待被提取。后续输入的采样会依次移动，在第一个采样后面形成有序队列。当一个采样被提取后，剩余的采样会向前移动以填补新空出的位置。如图 15-7 所示。

```
输入 -> FIFO -> 输出
以此类推
11 个采样长度
```

`图 15-7.` 一个 FIFO

这构成了本节所有效果的基础。然而，虽然这是 FIFO 工作原理的概念，但在实践中实现它非常耗时。将所有内存内容从一个位置移动到另一个位置需要大量时间，尤其是当你可以将这个概念颠倒过来，仍然获得相同的效果时。与其在内存中设置固定的输入和输出位置，并将数据从输入移动到输出，不如让数据保持原位，而移动你认为的输入和输出位置。如图 15-8 所示。

```
内存
输入指针
输出指针
IP    OP
开始
IP    OP
添加
IP    OP
添加
IP    OP
提取
OP    IP
输入指针回绕
```

`图 15-8.` FIFO 的实现

这里有一段内存，输出指针定义了可以从中获取输出的内存位置。输入指针是你可以放置下一个输入的内存位置。

当一个新的采样输入时，输入指针向后移动一个位置。每次你想向缓冲区添加新内容时，都重复此操作。每当你想从缓冲区取出一个采样时，你从输出指针指向的位置获取它，并将输出指针向后移动一个位置。最终你会用完内存，此时指针只需回绕到内存的起始位置。缓冲区可以容纳你为其分配内存的任意数量的采样。这种技术被称为 *环形缓冲区*。

有几种实现方法；这里，输入指针指向下一个空闲空间，输出指针指向下一个输出。但是，请注意，当输入指针与输出指针指向同一位置时，缓冲区为空。同样，当移动输入指针指向下一个空闲空间时，如果它变得与输出缓冲区相同，则缓冲区已满，通常你不会移动输入指针，并且采样可能会丢失。如果你确实移动了指针，整个缓冲区将会丢失。只要缓冲区不溢出，一切都能正常工作。

### 延迟效果

最简单的效果就是延迟，这听起来可能并不令人兴奋，但它可以非常有趣，甚至具有治疗作用。如果你将一个人说的话延迟一小段时间再反馈给他，这几乎能摧毁他的说话能力。其原理是，大脑会等待反馈，从而延迟说出下一个词。让一个人照着纸上的文字朗读一首童谣，我敢保证，99%的人会正常说出第一行，然后就会变得舌头打结。我在各种创客展上尝试过这个实验，每次都引得大家哄堂大笑。

这项技术也有严肃的一面。它可以用于训练口吃患者忽略反馈，从而最大程度地减少口吃。许多人发现，与过去相比，现在与延迟反馈对话要容易得多。这是因为手机通话中会带有轻微的回声，人们，尤其是在呼叫中心工作过的人，已经学会了应对这种情况。在所有尝试过我延迟装置的数百人中，有一个人特别突出。她抱怨说装置没起作用，但她所有的朋友都向她保证装置是正常工作的。

她完全察觉不到任何延迟，并且在开启延迟的情况下说话也毫无困难。我不知道这是天赋还是缺陷；我猜想一些研究人员可能会对她大脑中的运作机制感兴趣。

为了理解实现这一功能所需做的工作，最简单的方法是查看缓冲区的示意图，如图 15-9 所示。

```
缓冲区
输入 -> 输出
采样延迟
```

`图 15-9.` 延迟算法

这里展示的是输入缓冲区和输出缓冲区连接在一起的情况。每当向缓冲区放入一个采样时，就会从中取出一个采样。输入指针和输出指针之间的距离，结合采样率，就得到了以秒为单位的延迟时间。请注意，这里的输入和输出指针是从右向左移动的。实现这一功能的代码片段如代码清单 15-3 所示。

`代码清单 15-3.` 简单延迟

```c
void basicDelay(){ // 循环时间 48.2uS - 采样率 20.83 KHz
```

# 延迟与音频效果算法

## 延迟实现

```c
static unsigned int bufferIn=bufferSize, bufferOut=bufferSize - bufferOffset, sample; while(1){

sample = analogRead(0);

saveSample(bufferIn, sample);

sample = fetchSample(bufferOut);

ADwrite(sample);

bufferIn++;

if(bufferIn > bufferSize) bufferIn=0;

bufferOut++;

if(bufferOut > bufferSize) bufferOut=0;

}

}
```

请记住，这是一个代码片段，需要其他函数才能运行，但你可以很容易地理解其思路。延迟的长度由 `bufferOffset` 变量设置，它是输入指针和输出指针之间的采样数。从 A/D 转换器读取一个采样，并保存在 `bufferIn` 变量指定的位置。然后，从 `bufferOut` 变量指定的内存位置取出一个采样，并发送到 A/D 转换器。最后，两个指针递增，如果任何一个超过了缓冲区总大小，它们就会回绕到零。

`bufferOffset` 变量从外部设置，可以实现不同长度的延迟，最大可达你拥有的内存大小。

## 回声

回声效果不仅仅是延迟；它是延迟与当前输入混合的结果。通常，回声的延迟很小，当它非常小时，听起来更像是混响。图 15-10 展示了一个具有三次反射的回声算法。

### 缓冲区

输入

输出 4

输出 3

输出 2

输出 1

求和

输出

图 15-10. 回声

这里展示的是一个输入指针和四个输出指针。你可以根据需要设置任意数量的输出指针。所有缓冲区指针都连接在一起，因此每个输出指针之间都有固定的延迟。所有指针的内容被求和，以得到最终输出。通过指针之间不同的间距，你可以获得多种多样的类回声效果，我鼓励你进行实验。较大的间距会产生重复效果，即一个词或短语被重复。随着间距变小，它变得更像回声，再小一些，就变成了混响。指针之间的间距甚至不必相等。实现这一功能的代码片段如代码清单 15-4 所示。

代码清单 15-4. 实现回声

```c
void echo4(){ // 循环时间 95.2uS - 采样率 10.5KHz

// 设置缓冲区指针的初始位置

static int sample;

static long bufferIn=bufferSize, bufferOut1=bufferSize - bufferOffset;

static long bufferOut2=bufferSize - bufferOffset2, bufferOut3=bufferSize - bufferOffset3; static long bufferOut4=bufferSize - bufferOffset4;

while(1){

sample = analogRead(0);

saveSample(bufferIn, sample);

sample = fetchSample(bufferOut1);

sample += fetchSample(bufferOut2);

sample += fetchSample(bufferOut3);

sample += fetchSample(bufferOut4);

sample = sample >> 2; // 将增益保持在 1 以下，以避免噪声累积 ADwrite(sample); // 输出采样

// 调整缓冲区指针

bufferIn++;

if(bufferIn > bufferSize) bufferIn=0;

bufferOut1++;

if(bufferOut1 > bufferSize) bufferOut1=0;

bufferOut2++;

if(bufferOut2 > bufferSize) bufferOut2=0;

bufferOut3++;

if(bufferOut3 > bufferSize) bufferOut3=0;

bufferOut4++;

if(bufferOut4 > bufferSize) bufferOut4=0;

}

}
```

首先，根据主程序中定义为全局变量的缓冲区大小和偏移量来设置缓冲区指针。然后，读取一个采样并保存到缓冲区。接着，获取四个输出指针各自指向的采样并求和。然后，将总和除以四，以使总增益保持在 1 以下。如果不这样做，系统中的噪声将导致强烈的反馈啸叫。最后，所有缓冲区指针递增，并在必要时进行回绕。

这个效果非常适合模拟车站广播，这些广播来自站台上多个扬声器，使得广播内容很难听清。例如这样的广播：

“现在停靠在 5、6、7 号站台的列车，是侧着进来的。”

“请乘坐 6:15 开往皇后区列车的乘客将其归还，因为司机很担心。”

“现在停在售票处的列车——完全是个意外。”

“现在停在 2 号站台的列车很快将重新回到轨道上。”

我得走了。

## 音调升高

这是对吸入氦气效果的模拟，你的音调会升高，但语速不会加快。换句话说，这是一个实时移调器。这需要一种新的缓冲区输入和输出指针技术。

它们不再是锁定在一起的，而是输出指针以输入指针两倍的速度移动。

如果缓冲区非常短，只有几个音频周期的长度，这会产生输出频率加倍的效果。该算法如图 15-11 所示。

缓冲区

输入

输出

每次前进 1 个采样

每次前进 2 个采样

图 15-11. 音调升高

诀窍在于设置合适的缓冲区长度。尽管当输出缓冲区超过输入缓冲区时会产生一些噪声，但情况并不太糟。实现这一功能的代码片段如代码清单 15-5 所示。

代码清单 15-5. 音调升高

```c
void pitchUp(){

static unsigned int bufferIn=0, bufferOut=0, sample;

while(1){

sample = analogRead(0);

saveSample(bufferIn, sample);

sample = fetchSample(bufferOut);

ADwrite(sample);

bufferIn++;

if(bufferIn > bufferOffset) bufferIn=0;

bufferOut +=2;

if(bufferOut > bufferOffset) bufferOut=0;

}

}
```

这段代码与延迟效果的代码几乎相同，唯一的区别在于输出缓冲区指针进行了两次递增。不过，调用代码中隐藏了一个设置短缓冲区的操作。

## 音调降低

有升必有降，你可以通过反向操作来实现音调降低的效果。这就像吸入六氟化硫一样，但没有那些有毒的副作用。这并不像让输出指针以输入指针两倍的速度移动那么简单，因为这样会在样本中留下空洞。因此，除了这一点之外，你还需要通过每个样本存储两次来填补输入指针以两倍速度移动所留下的空洞。该算法如图 15-12 所示。

缓冲区

输入

输出

每个样本存储到两个位置

每个样本指针前进 1

图 15-12. 音调降低

这里的缓冲区同样非常短，其代码片段如代码清单 15-6 所示。

代码清单 15-6. 音调降低

```c
void pitchDown(){

static unsigned int bufferIn=0, bufferOut=0, sample;

while(1){

sample = analogRead(0);

saveSample(bufferIn, sample);

bufferIn++;

if(bufferIn > bufferOffset) bufferIn=0;

saveSample(bufferIn, sample);

bufferIn++;

if(bufferIn > bufferOffset) bufferIn=0;

sample = fetchSample(bufferOut);

ADwrite(sample);

bufferOut++;

if(bufferOut > bufferOffset) bufferOut=0;

}

}
```

每次指针递增后，都必须检查指针是否需要回绕。有人想合唱一曲《我生在一颗流浪星下》吗？

## 反向说话

最后一个效果是实时反向说话，你可能会认为这不可能，而事实上也确实如此。不过，你可以通过使用一个长缓冲区，并让输入指针和输出指针向相反方向移动，来实现一个非常好的模拟效果。这产生的实际效果是一个可变延迟，同时结合了样本的反向播放。结果是，如果时机正确，大多数时候都能听到反向的短语。图 15-13 展示了该算法，代码清单 15-7 显示了代码片段。

缓冲区

输入

输出

每个样本后退 1

每个样本前进 1

图 15-13. 反向说话

代码清单 15-7. 反向说话

```c
void reverse(){

static long bufferIn=0, bufferOut=0, sample;

while(1){

sample = analogRead(0);

saveSample(bufferIn, sample);

sample = fetchSample(bufferOut);

ADwrite(sample);

bufferIn++;

if(bufferIn > bufferOffset) bufferIn=0;

bufferOut--;

if(bufferOut < 0 ) bufferOut=bufferOffset;

}

}
```

现在，这与最初的延迟效果几乎相同，只是这次输出缓冲区指针是递减的。

奇怪的是，当你使用这个效果时，输出的声音听起来就像是在说俄语。我有时称它为我的俄语翻译。在一次演讲中演示时，我最后说了一句“hello”，它输出成了“war ler”。然后我告诉观众，在没有安全网辅助的情况下，我打算尝试把它倒过来说。我说“war ler”，它输出成了“hello”，这总是能赢得观众的一片掌声。

整合所有功能

正如我所说，这些代码片段需要通过公共函数以及用于设置缓冲区长度和清除缓冲区的额外函数拼接在一起。为了不必一直检查十六进制开关来选择我想要产生的效果，代码编写方式为：读取开关，准备效果程序，然后进入效果函数。你会注意到，这些函数都是无限循环的形式。

![img/index-402_1.jpg](img/index-402_1.jpg)

所以，当你想改变效果时，只需选择效果编号，然后按下 Arduino 的复位按钮即可。在展览中，我做了一根延长线，上面有一个物理尺寸更大的开关，与声卡上的开关并联，并增加了一个额外的复位按钮。其照片如图 15-14 所示。

**图 15-14.** 扩展的十六进制开关

所有效果的最终代码如代码清单 15-8 所示。

**代码清单 15-8.** 所有效果

```
/* 音频效果 - Mike Cook

一个 16 路输入开关决定延迟/效果

*/

/* 内存芯片为 128K 字节 - 地址从 0x0 到 0x1FFFF (十进制 131071)

因此长度为 64K 个采样点

*/

#include <SPI.h>

#define CS1_BAR 9

#define CS2_BAR 8

#define CS_ADC_BAR 10

#define AD_LATCH 6

#define Hold_BAR 7

// 所有缓冲区大小均以采样点（2 字节）为单位，而非字节

// long int bufferSize = 30000; // 两个内存芯片的环形缓冲区绝对大小 long int bufferSize = 0xFFFF; // 单个内存芯片的环形缓冲区最大地址 long int bufferOffset = 5000; // 输入点与输出点之间的距离

long int bufferOffset2, bufferOffset3, bufferOffset4;

byte program = 0;

void setup()

{

// 初始化 SRAM 的控制引脚

pinMode( CS1_BAR, OUTPUT);

digitalWrite( CS1_BAR, HIGH);

pinMode( CS2_BAR, OUTPUT);

digitalWrite( CS2_BAR, HIGH);

pinMode( CS_ADC_BAR, OUTPUT);

digitalWrite(CS_ADC_BAR, HIGH);

pinMode( AD_LATCH, OUTPUT);

digitalWrite(AD_LATCH, HIGH);

pinMode( Hold_BAR, OUTPUT);

digitalWrite( Hold_BAR, HIGH);

SPI.begin();

SPI.setDataMode(SPI_MODE3);

SPI.setClockDivider(SPI_CLOCK_DIV2); // 8MHz 时钟，这是最高时钟速度 setChipMode(0x40, CS1_BAR); // 芯片 1 的连续模式

// 设置快速 ADC 模式

ADCSRA = (ADCSRA & 0xf8) | 0x04; // 设置 16 倍分频

// 为十六进制模式开关设置输入上拉引脚

for( int i= 16; i<20; i++){

pinMode(i, INPUT_PULLUP);

}

// 读取十六进制（或 BCD）模式开关

for(int i=19; i>15; i--){

program = program << 1; // 为下一个位腾出空间

program |= digitalRead(i) & 0x1; // 添加下一个位

}

program ^= 0x0f; // 取反

setUpMyBuffers(program); // 初始化缓冲区指针

// 清空初始缓冲区的内存，以避免开机时耳机中出现噪音

if( program >7) blankMemory(bufferOffset4); else blankMemory(bufferOffset);

}

void loop(){

if(program < 5) basicDelay(); // 所有不同长度的简单延迟

if(program == 5) pitchUp();

if(program == 6) pitchDown();

if(program == 7) reverse();

if(program == 8) echo4(); // 三个回声和一个重复

if(program == 9) echo4();

}

void echo4(){ // 循环时间 95.2uS - 采样率 10.5KHz

// 设置缓冲区指针的初始位置

static int sample;

static long bufferIn=bufferSize, bufferOut1=bufferSize - bufferOffset;

static long bufferOut2=bufferSize - bufferOffset2, bufferOut3=bufferSize - bufferOffset3; static long bufferOut4=bufferSize - bufferOffset4;

while(1){

sample = analogRead(0);

saveSample(bufferIn, sample);

sample = fetchSample(bufferOut1);

sample += fetchSample(bufferOut2);

sample += fetchSample(bufferOut3);

sample += fetchSample(bufferOut4);

sample = sample >> 2; // 将增益保持在 1，以避免噪声累积 393

ADwrite(sample); // 输出采样点

// 调整缓冲区指针

bufferIn++;

if(bufferIn > bufferSize) bufferIn=0;

bufferOut1++;

if(bufferOut1 > bufferSize) bufferOut1=0;

bufferOut2++;

if(bufferOut2 > bufferSize) bufferOut2=0;

bufferOut3++;

if(bufferOut3 > bufferSize) bufferOut3=0;

bufferOut4++;

if(bufferOut4 > bufferSize) bufferOut4=0;

}

}

void reverse(){

static long bufferIn=0, bufferOut=0, sample;

while(1){

sample = analogRead(0);

saveSample(bufferIn, sample);

sample = fetchSample(bufferOut);

ADwrite(sample);

bufferIn++;

if(bufferIn > bufferOffset) bufferIn=0;

bufferOut--;

if(bufferOut < 0 ) bufferOut=bufferOffset;

}

}

void pitchDown(){

static unsigned int bufferIn=0, bufferOut=0, sample;

while(1){

sample = analogRead(0);

saveSample(bufferIn, sample);

bufferIn++;

if(bufferIn > bufferOffset) bufferIn=0;

saveSample(bufferIn, sample);

bufferIn++;

if(bufferIn > bufferOffset) bufferIn=0;

sample = fetchSample(bufferOut);

ADwrite(sample);

bufferOut++;

if(bufferOut > bufferOffset) bufferOut=0;

}

}

void pitchUp(){

static unsigned int bufferIn=0, bufferOut=0, sample;

while(1){

sample = analogRead(0);

saveSample(bufferIn, sample);

sample = fetchSample(bufferOut);

ADwrite(sample);

bufferIn++;

if(bufferIn > bufferOffset) bufferIn=0;

bufferOut +=2;

if(bufferOut > bufferOffset) bufferOut=0;

}

}

void basicDelay(){ // 循环时间 48.2uS - 采样率 20.83 KHz

static unsigned int bufferIn=bufferSize, bufferOut=bufferSize - bufferOffset, sample; while(1){

sample = analogRead(0);

saveSample(bufferIn, sample);

sample = fetchSample(bufferOut);
```

ADwrite(sample);

bufferIn++;

if(bufferIn > bufferSize) bufferIn=0;

bufferOut++;

if(bufferOut > bufferSize) bufferOut=0;

}

}

void setUpMyBuffers(byte p){

bufferSize = 30000;

switch(p) { // 根据程序模式初始化缓冲区指针

case 0 :

bufferOffset = 1000; // 输入与输出之间的采样点数 0.05 秒

break;

case 1 :

bufferOffset = 3000; // 输入与输出之间的采样点数 0.15 秒

break;

case 2 :

bufferOffset = 5000; // 输入与输出之间的采样点数 0.25 秒

break;

case 3 :

bufferOffset = 10000; // 输入与输出之间的采样点数 0.5 秒

break;

case 4 :

bufferOffset = 20000; // 输入与输出之间的采样点数 1 秒

break;

case 5 :

bufferOffset = 1000; // 音调升高缓冲区的尺寸

break;

case 6 :

bufferOffset = 1000; // 音调降低缓冲区的尺寸

break;

case 7 :

bufferOffset = 32000; // 反向缓冲区的尺寸

break;

case 8 :

// bufferSize = 100000;

bufferOffset = 3000; // 输入指针到第一次回声的距离 0.3 秒

bufferOffset2 = 6000; // 输入指针到第二次回声的距离 0.58 秒

bufferOffset3 = 9000; // 输入指针到第三次回声的距离 0.86 秒

bufferOffset4 = 22000; // 输入指针到第四次回声的距离 2 秒

break;

case 9 :

// bufferSize = 100000;

bufferOffset = 12000; // 输入指针到第一次回声的距离

bufferOffset2 = 24000; // 输入指针到第二次回声的距离

bufferOffset3 = 36000; // 输入指针到第三次回声的距离

bufferOffset4 = 48000; // 输入指针到第四次回声的距离 5.1 秒

break;

default :

bufferOffset = 1000;

}

}

void setChipMode(int value, int where){

digitalWrite( where, LOW); // CE 引脚

SPI.transfer(0xff); // 重置任何双倍或四倍模式

digitalWrite( where, HIGH); // CE 引脚

delay(2);

digitalWrite( where, LOW); // CE 引脚

SPI.transfer(0x01); // 写入模式寄存器

SPI.transfer(value); // 传入的值

digitalWrite( where, HIGH); // CE 引脚

}

int fetchSample(long address){ // 给定采样地址

int data;

address = address << 1; // 转换为字节地址

//digitalWrite(CS1_BAR, LOW); // CE 引脚 - 下方直接寻址

PORTB &= ~0x02;

SPI.transfer(0x03); // 以顺序模式从存储器读取数据

SPI.transfer((address>>16) & 0xff); // 写入 3 字节地址，最高有效位优先 SPI.transfer((address>>8) & 0xff);

SPI.transfer(address & 0xff);

data = SPI.transfer(0) << 8;

data |= SPI.transfer(0);

//digitalWrite(CS1_BAR, HIGH); // CE 引脚 - 下方直接寻址

PORTB |= 0x02;

return data;

}

void blankMemory(long bufferLen){

int blank = analogRead(0); // 获取当前输入电平并用其填充存储器 for(long memPoint = bufferSize - bufferLen; memPoint <= bufferSize; memPoint++){

saveSample(memPoint,blank);

}

}

int saveSample(long address, int data){ // 给定采样地址

address = address << 1; // 转换为字节地址

//digitalWrite(CS1_BAR, LOW); // CE 引脚 - 下方直接寻址

PORTB &= ~0x02;

SPI.transfer(0x02); // 以顺序模式将数据保存到存储器

SPI.transfer((address>>16) & 0xff); // 写入 3 字节地址，最高有效位优先 SPI.transfer((address>>8) & 0xff);

SPI.transfer(address & 0xff);

SPI.transfer(data >> 8);

SPI.transfer(data & 0xff);

//digitalWrite(CS1_BAR, HIGH); // CE 引脚 - 下方直接寻址

PORTB |= 0x02;

}

void ADwrite(int data){

// digitalWrite(CS_ADC_BAR, LOW); - 下方直接寻址

PORTB &= ~0x4;

SPI.transfer(((data >> 8) & 0x0f) | 0x70);

SPI.transfer(data & 0xff);

//digitalWrite(CS_ADC_BAR, HIGH); - 下方直接寻址

PORTB |= 0x4;

//digitalWrite(AD_LATCH, LOW); - 下方直接寻址

PORTD &= ~0x40;

//digitalWrite(AD_LATCH, HIGH); - 下方直接寻址

PORTD |= 0x40;

}

```
void setChipMode(int value, int where){
  digitalWrite( where, LOW); // CE 引脚
  SPI.transfer(0xff); // 重置任何双倍或四倍模式
  digitalWrite( where, HIGH); // CE 引脚
  delay(2);
  digitalWrite( where, LOW); // CE 引脚
  SPI.transfer(0x01); // 写入模式寄存器
  SPI.transfer(value); // 传入的值
  digitalWrite( where, HIGH); // CE 引脚
}

int fetchSample(long address){ // 给定采样地址
  int data;
  address = address << 1; // 转换为字节地址
  //digitalWrite(CS1_BAR, LOW); // CE 引脚 - 下方直接寻址
  PORTB &= ~0x02;
  SPI.transfer(0x03); // 以顺序模式从存储器读取数据
  SPI.transfer((address>>16) & 0xff); // 写入 3 字节地址，最高有效位优先 SPI.transfer((address>>8) & 0xff);
  SPI.transfer(address & 0xff);
  data = SPI.transfer(0) << 8;
  data |= SPI.transfer(0);
  //digitalWrite(CS1_BAR, HIGH); // CE 引脚 - 下方直接寻址
  PORTB |= 0x02;
  return data;
}

void blankMemory(long bufferLen){
  int blank = analogRead(0); // 获取当前输入电平并用其填充存储器 for(long memPoint = bufferSize - bufferLen; memPoint <= bufferSize; memPoint++){
    saveSample(memPoint,blank);
  }
}

int saveSample(long address, int data){ // 给定采样地址
  address = address << 1; // 转换为字节地址
  //digitalWrite(CS1_BAR, LOW); // CE 引脚 - 下方直接寻址
  PORTB &= ~0x02;
  SPI.transfer(0x02); // 以顺序模式将数据保存到存储器
  SPI.transfer((address>>16) & 0xff); // 写入 3 字节地址，最高有效位优先 SPI.transfer((address>>8) & 0xff);
  SPI.transfer(address & 0xff);
  SPI.transfer(data >> 8);
  SPI.transfer(data & 0xff);
  //digitalWrite(CS1_BAR, HIGH); // CE 引脚 - 下方直接寻址
  PORTB |= 0x02;
}

void ADwrite(int data){
  // digitalWrite(CS_ADC_BAR, LOW); - 下方直接寻址
  PORTB &= ~0x4;
  SPI.transfer(((data >> 8) & 0x0f) | 0x70);
  SPI.transfer(data & 0xff);
  //digitalWrite(CS_ADC_BAR, HIGH); - 下方直接寻址
  PORTB |= 0x4;
  //digitalWrite(AD_LATCH, LOW); - 下方直接寻址
  PORTD &= ~0x40;
  //digitalWrite(AD_LATCH, HIGH); - 下方直接寻址
  PORTD |= 0x40;
}
```

用中值采样填充存储器的代码至关重要，可以防止在切换效果时产生大量刺耳噪音。请记住，佩戴耳机时这可能会令人不适。

这是你第一次看到访问存储器的函数。存储芯片可以工作在三种模式下——字节模式、页面模式和顺序模式。你需要使用顺序模式，这样只需发送采样第一个字节的地址，后续访问后，地址会自动递增到下一个位置进行读取或写入。尽管你需要的存储器位置序列只有两个字节长（即一个采样），但仍需发送一次地址。如果使用字节模式，则每个字节都需要发送地址；而页面模式将访问限制在一个寻址页面内（32 字节）。因此，`setChipMode`函数将存储器的模式寄存器设置为顺序模式。`fetchSample`函数通过先将采样地址乘以 2 转换为存储器地址，然后发送该地址的三个字节来检索一个采样。最后，读取采样的两个字节并将其合并为一个整数。`saveSample`函数几乎相同，只是它将整型采样值拆分为两个字节进行写入。

`blankMemory`函数用模数转换器输入端的当前值填充存储器，该值通常是电路的直流电平或静音电平，除非你恰好对着它大喊大叫。

不过，最坏的情况是，当空白缓冲区开始播放时，可能会产生一个咔嗒声。

在读取十六进制开关后，`setUpMyBuffers`函数根据将要产生的效果初始化缓冲区指针。而循环函数则简单地调用对应效果的函数。因此，在操作中，如果你想改变效果，只需改变十六进制开关并按下复位按钮即可。新效果将在一两秒内生效。某些效果（如反向说话）需要一段时间才能启动。这是因为首先需要清空一个长缓冲区，然后填充采样，之后才能听到声音。其他使用短缓冲区的效果（如音调升高）则会立即启动。

这里只实现了 10 种效果，因此还有空间为十六进制开关上更高的数值添加你自己的变体。

## 终曲

当我在展览上展示这些效果时，大多数对 Arduino 有所了解的人都惊讶于 Arduino Uno 竟能产生如此效果。借助一点缓冲区存储器的帮助，你可以创造奇迹。

我待办清单上的一个项目是长延时效果，这样我就可以在看电视足球赛的同时收听广播解说（通常广播解说要好得多）。由于当今数字电视的特性，广播通常比电视画面快多达五秒，因此给广播添加一个延时应该能使其与画面同步，而不是让人觉得解说员能预知未来。