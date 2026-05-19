# 第 17 章 **DSP 项目**

了解了如何用 Arduino 进行信号处理后，现在你将看到如何利用 Due 或 Zero 中更快的处理器来创建声音和构建项目。所有这些项目都是在 Due 上完成的，但同样可以使用 Zero。两者都拥有足够的内存和处理能力，并内置了 A/D 和 D/A 转换器，能够产生比 Uno 好得多的音频质量。

本章的最后一个章节包含四个项目——在 Due 上使用 MIDI、建模合成拨弦音、利用传递函数的音频激励器，以及声光秀。

了解处理器

Due 及其后继者 Zero 相比 Uno 和基于 Atmel 8 位处理器的 Arduino，在处理器领域上了一个台阶。这些型号拥有 32 位内核，这意味着所有内部寄存器和内存都是 32 位宽的。这意味着你可以在一条指令内完成以前在 Uno 上需要多字节操作才能完成的任务。即使处理器时钟频率相同（实际上并不相同），这显然也使用了更少的指令。事实上，Due 运行在 84MHz，而 Zero 运行在 48MHz。



这两款 Arduino 的外形尺寸差异显著，Due 的尺寸较大，与 Arduino Mega 相当，而 Zero 则是 Uno 的大小。它们都工作在 3V3 电压下，因此并不完全适合初学者。此外，这些 3V3 系统比 Uno 脆弱得多，这意味着如果将其连接到需要过大电流的电路，或意外将引脚短路到地，就更容易损坏引脚。

Due 上有两种类型的引脚——高电流和低电流。高电流引脚能够提供 15mA 电流并吸收 9mA 电流，这与 Uno 上 40mA 的源电流和吸收电流的额定应力形成鲜明对比。低电流引脚仅能提供 3mA 并吸收 6mA，且非常容易损坏。

相比之下，Zero 在确定源电流和吸收电流限制方面更为复杂。最大源电流为 14mA，吸收电流为 19.5mA，但这并非针对每个引脚，而是针对每个簇，在 Zero 使用的 48 引脚封装中，一个簇可能包含 2 到 16 个引脚。所有这些都意味着你在设计时必须更加小心。

在资源方面，这些处理器无疑更胜一筹。Due 拥有 512K 的程序存储器和 96K 的 SRAM，而 Zero 拥有 256K 的程序存储器和 32K 的 SRAM。Zero 相对于 Due 的一大优势是 Atmel 嵌入式调试器 (EDBG)，它提供了一个无需任何额外硬件的调试环境。这允许在代码中插入断点，以便在程序运行的任何时刻检查变量的状态，并单步执行代码以观察变化。



处理器外设

这两款处理器都内置了比 10 位 Uno 分辨率更高的 A/D 转换器。Due 拥有真正的 12 位 D/A 转换器，而 Zero 拥有真正的 10 位 D/A 转换器，并且这两者都是 12 位转换器。它们也都拥有真正的 12 位 D/A 转换器，我指的是并非 PWM 发生器的那种。Due 上有两个这样的输出，Zero 上有一个。它们都能够以每秒 350,000 个样本的速度输出，但遗憾的是，它们无法实现轨到轨性能。

它们都有三个不同大小的计数器定时器，每个定时器关联三个通道，因此相当于有九个定时器。Zero 还有一个 32 位实时时钟定时器，带有时钟/日历功能。然而，它们甚至比 Uno 中的定时器更复杂，拥有更多不同的模式，并且与 Uno 的计数器不同，因此在 Uno 上使用定时器的代码无法在这些更大的处理器上运行。

与 Uno 相比，还有许多其他差异；例如，有一个用于充当电容式触摸传感器的外设触摸控制器。一个用于与主机或客户端通信的 USB 接口，一个用于连接数字音频系统的 I2S 音频控制器，以及一个事件系统或 DMA，允许无需 CPU 干预即可直接与外设通信。

使用 Due

Due 应该能够完成本书到目前为止你所做的所有事情，但有一件事它无法处理，那就是 MIDI 接口。这是因为它具有低电流的 3V3 接口，而 MIDI 设计为使用 5V 电压。因此，如果你要使用标准接口，则需要使用略有不同的电路。

然而，与 Uno 相比，Due 的一大优势是，像 Mega 一样，它拥有四个串行端口。这意味着你可以保留一个端口用于与 USB 和编程计算机通信，并使用其余三个端口中的一个用于 MIDI。这意味着你可以同时运行 MIDI 和向 IDE 控制台发送调试消息，并且无需用于隔离 MIDI 系统的编程开关。

图 17-1 显示了 Due MIDI 接口的原理图。

5V

220R

3V3

3K3

BC237

3K3

1N1418

6N139

BC237

220R

3K3

MIDI OUT

220R

3K3

3K3

MIDI 插座（背面视图）

Due RX

Due TX

S1

引脚 19

引脚 18

S2

引脚 17

引脚 16

MIDI IN

S3



引脚 15

引脚 14

从背面看 MIDI 插座

***图 17-1.** Due 的 MIDI 接口*



输入电路与之前非常相似，不同之处在于光耦的输出晶体管被上拉到 3V3 电源轨。在发送端，Due 的输出首先进入一个 NPN 开关晶体管，将信号提升到 5V，但此时信号是反相的，因此需要再经过另一个晶体管将其重新翻转为正相。最后，输出端采用高端开关方式，而非更传统的低端开关方式。

可以选择使用串口 1、2 或 3，图中显示了每个端口的引脚连接。无论使用哪个端口，都必须确保软件通过该端口发送 MIDI 信号。

清单 17-1 展示了 Due 使用串口 1 的 MIDI 音符触发程序。

***清单 17-1.*** Due 的 MIDI 音符触发程序

/* Due 的 MIDI 音符触发程序 - Mike Cook

* 使用串口 1

*/

#define midiChannel (byte)0 // 通道 1

// 代码开始

void setup() {

// 设置串口 1

Serial1.begin(31250); // MIDI 波特率

}

void loop() {

int val;

val = random(20,100);

noteSend(0x90, val, 127);

delay(200);

noteSend(0x80, val, 127);

delay(800);

} // 循环函数结束

// 播放一个 MIDI 音符

void noteSend(byte cmd, byte data1, byte data2) {

cmd = cmd | midiChannel; // 合并通道号

Serial1.write(cmd);

Serial1.write(data1);

Serial1.write(data2);

}

这里唯一的区别是使用了 `Serial1` 而不是 `Serial`，但由于 MIDI 是一种非常慢的协议，因此并没有带来巨大的性能提升。然而，它可以处理更多的模拟输入，并且读取模拟值的速度要快得多，达到每采样 3.2 微秒，而 Uno 是 100 微秒。这使得为大型 MIDI 控制器扫描大量电位器时，响应过程更加迅速。

MIDI 库的工作方式完全相同，唯一可能注意到的是，如果你尝试使用 `time` 作为变量名，编译时会报错。解决方法是通过搜索并替换来更改变量名。另一件事是，如果你使用该库，则必须使用默认的串口。由于我在本书的第一部分已经详细介绍了 MIDI，现在让我们来看一些更能发挥 Due 优势、对处理器性能要求更高的应用。



物理建模

到目前为止，我们探讨的生成声音的方式主要是定义波形或对信号进行采样。而物理建模则涉及建立一个乐器的数学模型，并让计算机驱动它。其理念是，通过改变模型的各个方面，声音会以可预期的方式发生变化，从而提供一种更直观的声音控制形式。例如，改变鼓膜的硬度会改变鼓的音高。

这个话题可能会涉及很多数学知识，但最容易理解的模型之一就是拨弦模型。当你拨动一根弦时，会向弦输入能量或使其产生位移，这种位移沿着弦传播到固定端，在那里位移被反射回来。这个过程在两端都会发生，每次反射都会损失一些能量，因此弦的振动会随时间推移而减弱，最终消失。此外，根据你是在靠近固定端还是中间位置拨弦，也会产生不同的声音。弦的长度以及张力决定了其振动的频率。所有这些都可以通过微分方程来建模，以表示弦上不同点的状态。

一旦获得模型，就可以对其进行简化，使得所需的计算量在可用计算能力的范围内。也许最简单的振动弦模型就是所谓的 *Karplus Strong 算法*，其效果令人印象深刻。

Karplus Strong 算法

该算法通过一个延迟线来模拟弦，延迟线的长度结合采样率决定了输出的基频。延迟线的输出被用作信号输出，此外，它还会被滤波并反馈到延迟线的起始端。延迟线的初始内容代表了弦被拨动的状态，并影响音符的音色。该过程的框图如图 17-2 所示。

y[n]

+

Y[n-z]

0.5

延迟 z 个采样

Y[n-z-1]

Y[n-z]

T

***图 17-2.** Karplus Strong 框图*

延迟是针对 *z* 个采样点的，这里用一个长框代替了每个采样的时间延迟框。滤波器是延迟线最后两个采样的简单平均值。如图所示，输出采样 Y[n-z] 被延迟一个采样周期，得到 Y[n-z-1]，然后这两个采样通过求和并除以二来求平均值。为了实现这个延迟线，你使用一个采样缓冲区，并且移动的是输入和输出指针，而不是采样本身，正如你在第 [15 章](http://dx.doi.org/10.1007/978-1-4842-1721-4_15)中看到的那样。

该算法的缓冲区表示如图 17-3 所示。



+

0.5

输出

移动指针

移动指针

缓冲区长度

***图 17-3.** Karplus Strong 缓冲区实现*

输入和输出指针之间的距离决定了缓冲区的长度。这与你在第 [15 章](http://dx.doi.org/10.1007/978-1-4842-1721-4_15)中看到的图类似，但这次不需要外部存储器，因为 Due 有足够的内部存储器来应对。代替额外延迟的是，内存中有一个指向最后两个采样的指针，这样当输出指针移动时，尾随指针会拾取到前一个输出时前导指针所指向的同一个采样。

整个系统工作的关键在于缓冲区的初始状态，一小段随机噪声的爆发就能启动整个过程。缓冲区填充得越多，模拟的拨弦力度就越强。随着时间的推移，缓冲区的内容会变得越来越小，最终衰减为零，导致弦停止振动。

要再次拨弦，你需要重新初始化缓冲区。清单 17-2 展示了此过程的代码。

***清单 17-2.*** Karplus 查看器

// Karplus 查看器 - Mike Cook

// 使用 int 缓冲区

// 打开绘图窗口

const int bufferSize = 500;

int outBuffer[bufferSize];

void setup() {

Serial.begin(250000);

primeBuffer();

delay(2000);

}

void loop() {

for(int i = 0; i < bufferSize; i++){

karplus();

}

}

void primeBuffer(){

// 清除缓冲区

int displayCount = 500;

for(int i=0; i<480; i++){

outBuffer[i] = random(16000) - 8000;

Serial.println(outBuffer[i]);

displayCount --;

}



//outBuffer[0] = 8000;

// outBuffer[1] = -8000;

while(displayCount> 0) {

Serial.println(0);

displayCount --;

}

}

void karplus(){

static int inPoint = bufferSize -1;

static int outPoint1 = 0;

static int outPoint2 = 1;

outBuffer[inPoint] = (outBuffer[outPoint1] + outBuffer[outPoint2]) >> 1;

Serial.println(outBuffer[inPoint]);

// 移动指针

inPoint++;

if(inPoint >= bufferSize -1 ) inPoint = 0;

outPoint1++;

if(outPoint1 >= bufferSize -1) outPoint1 = 0;

outPoint2++;

if(outPoint2 >= bufferSize -1) outPoint2 = 0;

Serial.flush(); // 等待缓冲区清空 - 使图形更平滑

}

这段代码显示了输出，也就是缓冲区的状态。在三到四分钟内，你会看到输出变得越来越平滑，频率越来越低。留意坐标轴的比例，你会看到轴上的数字在变小，尽管显示的画面大小似乎保持不变。衰减过程耗时如此之长，是因为图形化输出缓冲区需要很长时间。当你在实时环境中运行时，这些音符的持续时间通常不到一两秒。



为了实际实现并听到声音，你需要将 Due 板连接到扬声器。模拟输出的电流输出能力非常有限，仅为 3mA，因此你必须串联一个 1.5KΩ 的电阻来保护它。这样，你就有机会在末端挂接一个电容，用作重建滤波器。硬件连接如图 17-4 所示。注意增加了按钮来触发声音；每个音符对应一个按钮。



琴弦

E

引脚 7

Arduino Due

A

引脚 6

D

1.5KΩ

0.47μF

DAC 0

引脚 5

G

10nF

10K 电位器

引脚 4

B

引脚 3

Gnd

有源扬声器

E

引脚 2

***图 17-4.** Due 声音输出电路*

该电路设计用于触发设置为吉他空弦频率的音符。你可以使用图 [15-3](http://dx.doi.org/10.1007/978-1-4842-1721-4_15#Fig3) 中的电路，但如果你有一个有源扬声器，这个电路更简单。

为了发出音高，你需要正确设置缓冲区长度。我使用了 41KHz 的采样频率，因此缓冲区长度由下式给出：

缓冲区长度 = 41000 / 音高

清单 17-3 中的代码将在按下按钮时产生拨弦的声音。

***清单 17-3.*** 拨弦

// Due 板的 Karplus-Strong 弦乐合成器 - 作者：Mike Cook

// 适用于 Arduino Due 的代码

// 在中断中占用 3.8 微秒

// 每 22.8 微秒（采样率）

const int bufferMax = 550;

volatile int outBuffer[bufferMax];

volatile int bufferSize = 200;

volatile int inPoint = bufferSize -1;

volatile int outPoint1 = 0;

volatile int outPoint2 = 1;

const byte trigger[] = {7,6,5,4,3,2}; // 触发声音的引脚

// 41000 除以频率 = 所需的缓冲区大小

int bufferToUse [] = {535, 401, 300, 225, 179, 134};

boolean lastPush [6];

void setup() {

Serial.begin(250000);

pinMode(13,OUTPUT);

for(int i =0; i< 6; i++){

pinMode(trigger[i], INPUT_PULLUP); // 拨弦

}



analogWriteResolution(12);

analogWrite(DAC0,2048);

setupTimer();

}

void setupTimer(){

pmc_set_writeprotect(false);

pmc_enable_periph_clk(ID_TC4); // 使能定时器时钟

// 我们需要 wavesel 为 01 并配合 RC

TC_Configure(/* clock */TC1,/* channel */1, TC_CMR_WAVE |

TC_CMR_WAVSEL_UP_RC | TC_CMR_TCCLKS_TIMER_CLOCK2);

TC_SetRC(TC1, 1, 238); // 设置为约 44.1 KHz 中断率

TC_Start(TC1, 1);

// 使能定时器中断

TC1->TC_CHANNEL[1].TC_IER=TC_IER_CPCS;

TC1->TC_CHANNEL[1].TC_IDR=~TC_IER_CPCS;

// 在嵌套向量中断控制器中使能中断

// TC4_IRQn 其中 4 是定时器编号 * 定时器通道数 (3) + 通道编号 (= (1*3)+1)

// 对于定时器 1 通道 1

NVIC_EnableIRQ(TC4_IRQn);

}

void loop() {

boolean push;

for(int i=0; i<7; i++){

push = digitalRead(trigger[i]);

if(push == false && lastPush[i] == true){

bufferSize = bufferToUse[i];

primeBuffer(512,8);

noInterrupts();

inPoint = bufferSize -1;

outPoint1 = 0;

outPoint2 = 1;

interrupts();

}

lastPush[i] = push;

}

}

void primeBuffer(int energy, int stroke ){

int primeSample = 0;

for(int i=0; i<bufferSize/stroke; i++){

outBuffer[i] = random(energy) - energy >> 1;

primeSample ++;

}

while(primeSample < bufferMax-1) {

outBuffer[primeSample] = 0;

primeSample ++;

}

}



void TC4_Handler()

{

// digitalWrite(13,HIGH); // 时间 ISR - 标志开始

TC_GetStatus(TC1, 1); // 清除状态以允许定时器中断再次触发 outBuffer[inPoint] = (outBuffer[outPoint1] + outBuffer[outPoint2]) >> 1;

dacc_write_conversion_data(DACC_INTERFACE, outBuffer[inPoint]+ 2048);

// 移动指针

inPoint++;

if(inPoint >= bufferSize -1 ) inPoint = 0;

outPoint1++;

if(outPoint1 >= bufferSize -1) outPoint1 = 0;

outPoint2++;

if(outPoint2 >= bufferSize -1) outPoint2 = 0;

// digitalWrite(13,LOW); // 时间 ISR - 标志结束

}



这与本书中的其他程序非常相似；唯一的复杂之处在于，这次必须使用 Due 的定时器，而这些定时器的工作方式与 Uno 的定时器截然不同。基本上，定时器的设置方式是让定时器/计数器 1 以 41KHz 的频率产生一个中断，该中断会调用 `TC4_Handler()` 函数，而卡普拉斯-斯特朗算法正是在此函数中实现的。首先需要进行一些内务处理，即必须清除一个状态标志位。这实际上相当于确认了中断，从而允许该函数再次被触发。然后，缓冲区被更新，输出被写入内部 D/A 转换器。代码的其余部分仅涉及移动指针，并确保它们在到达末尾时能够回绕。最后，该函数被一组可选的指令包围，用于升高和降低一个位，以便在外部测量 ISR 中所花费的时间。

`primeBuffer` 函数用于初始化缓冲区，类似于拨动琴弦。它接收两个参数——`energy`（能量）和 `stroke`（拨弦幅度）。`stroke` 定义了缓冲区中有多少部分被随机数填充，而 `energy` 则定义了这些随机数的范围。两者对产生的音色都有不同的影响，我鼓励你修改它们并聆听变化。请注意，中断始终在运行，而音符停止的原因仅仅是缓冲区中的扰动衰减至零。

唯一的问题是，该程序是单声道的，即一次只能产生一个音符。因此，受到在 ISR 中花费时间如此之少的鼓舞，我编写了这个代码的多声道版本。基本上，你需要做的是将原来的单个变量转换为数组，并适当地访问它们。这如清单 17-4 所示。

***清单 17-4.*** 多声道弦乐

// 适用于 Due 的多声道卡普拉斯-斯特朗弦乐合成器 - 作者：Mike Cook

// 适用于 Arduino Due 的代码

// 中断中耗时 11.7 微秒

// 每 22.8 微秒（采样率）

const int bufferMax = 550;

volatile int outBuffer[6][bufferMax];

volatile int inPoint [6];

volatile int outPoint1[6];

volatile int outPoint2[6];

volatile int bufferSize[] = {535, 401, 300, 225, 179, 134};

const byte trigger[] = {7,6,5,4,3,2}; // 触发声音的引脚

boolean lastPush [6];



void setup() {

pinMode(13,OUTPUT);

for(int i =0; i< 6; i++){

pinMode(trigger[i], INPUT_PULLUP); // 拨动琴弦

inPoint [i] = bufferSize[i] -1;

outPoint1[i] = 0;

outPoint2[i] = 1;

}

analogWriteResolution(12);

analogWrite(DAC0,2048);

setupTimer();

}

void setupTimer(){

pmc_set_writeprotect(false);

pmc_enable_periph_clk(ID_TC4); // 启用定时器时钟

TC_Configure(TC1,1, TC_CMR_WAVE |

TC_CMR_WAVSEL_UP_RC | TC_CMR_TCCLKS_TIMER_CLOCK2);

TC_SetRC(TC1, 1, 238); // 设置为约 44.1 KHz 的中断率

TC_Start(TC1, 1);

TC1->TC_CHANNEL[1].TC_IER=TC_IER_CPCS;

TC1->TC_CHANNEL[1].TC_IDR=~TC_IER_CPCS;

NVIC_EnableIRQ(TC4_IRQn);

}

void loop() {

boolean push;

for(int i=0; i<7; i++){

push = digitalRead(trigger[i]);

if(push == false && lastPush[i] == true){

primeBuffer(512,16,i);

noInterrupts();

inPoint[i] = bufferSize[i] -1;

outPoint1[i] = 0;

outPoint2[i] = 1;

interrupts();

}

lastPush[i] = push;

}

}

void primeBuffer(int energy, int stroke, int bufferNo ){

int primeSample = 0;

for(int i=0; i<bufferSize[bufferNo]/stroke; i++){

outBuffer [bufferNo][i] = random(energy) - energy >> 1;

primeSample ++;

}



while(primeSample < bufferMax-1) {

outBuffer[bufferNo][primeSample] = 0;

primeSample ++;

}

}

void TC4_Handler()

{

// digitalWrite(13,HIGH); // 计时 ISR - 标记开始

TC_GetStatus(TC1, 1); // 清除状态以允许定时器中断再次触发 int acc = 0;

for(int b=0; b <6; b++) {

outBuffer[b][inPoint[b]] = (outBuffer[b][outPoint1[b]] + outBuffer[b][outPoint2[b]]) >> 1; acc += outBuffer[b][inPoint[b]];

// 移动指针

inPoint[b]++;

if(inPoint[b] >= bufferSize[b] -1 ) inPoint[b] = 0;

outPoint1[b]++;

if(outPoint1[b] >= bufferSize[b] -1) outPoint1[b] = 0;

outPoint2[b]++;



if(outPoint2[b] >= bufferSize[b] -1) outPoint2[b] = 0;

}

dacc_write_conversion_data(DACC_INTERFACE, acc + 2048);

// digitalWrite(13,LOW); // 时间 ISR - 标志结束

}

结果相当令人满意，因为你可以听到一个音符逐渐消失，同时另一个音符开始响起。起初，我并没有觉得单声道版本有什么异常，但在使用多声道版本后再回头听单声道版本时，我能听到当新音符开始时，前一个音符的琴弦被截断了。

另外请注意，ISR 中花费的时间并非比单声道版本多六倍。这是因为使用 `digitalWrite` 函数来拉高和拉低定时引脚会耗费相当多的时间，而将这些函数注释掉后，处理器资源甚至比测量结果所显示的还要充裕。

还有其他方法可以使用两个缓冲区来模拟拨弦，并从延迟线的中间提取采样。这些方法能产生更逼真的声音，但会占用更多内存和处理能力。我鼓励你上网搜索相关细节并亲自尝试。

**音频激励**

早在 20 世纪 70 年代，有一家公司为专业录音室生产了一款音频激励效果器。你无法购买它，只能按小时租用，并且还配有专门的技术人员来操作。它的工作原理被严格保密，但它能为最终的混音带来那种“惊艳”的效果，并被用于许多热门歌曲中。实际上，它的作用是为声音引入额外的谐波，一种谐波受控的失真。你将了解这是如何实现的，并学习如何在 Due 上制作你自己的版本。

诀窍在于使用可控的传递函数，有时也称为*波形整形*。传递函数简单来说就是系统输入和输出之间的关系，通常我们希望这个函数是一条斜率为 1 的简单直线，即输入什么就输出什么。这似乎显而易见，但请稍安勿躁，看看图 17-5，它展示了一条直线传递函数。



输出

传递函数

电压

时间

时间

输入

电压

***图 17-5.** 一对一传递函数*

这里展示的是一个输入电压通过一个函数（一条直线）传递到输出。输入上的每个点都映射到输出上一个完全相同的点。想象一下，如果这条线更陡峭，那么输入波形上的峰值就会映射到输出波形上更高的峰值。换句话说，输出信号的幅度会更大。如果斜率更小，那么输出就会小于输入。因此，音量控制可以被视为一个斜率可变的线性传递函数，音量旋钮控制着传递函数的斜率。

现在考虑一下，如果这个传递函数不是一条直线而是一条曲线，会发生什么。如图 17-6 所示。



传递函数

输出

电压

时间

时间

输入

电压

***图 17-6.** 曲线传递函数*

这里的传递函数有两个峰值，一个在输入信号较低时，另一个在输入信号较高时。

当输入波形处于中间值时，输出将处于最小值。你可以看到输出波形的频率是输入波形频率的两倍。请注意，这仅适用于覆盖传递函数整个幅度范围的波形。

那么，如何在处理器中实现这样的功能呢？嗯，请记住，输入波形只是一系列采样值，而一个采样值只是一个数字。要实现任意传递函数，你可以使用这个数字作为地址来访问一个查找表，该地址中的内容被用作输出值。因此，传递函数由查找表中的内存内容定义。如图 17-7 所示。

输入

地址

线性传递 增益 1

内存内容

输出

输入

地址

线性传递 增益 2

内存内容

输出



***图 17-7.** 查找表传递函数*



对于顶部表格，地址的内容就是地址本身，因此输入什么就输出什么。

然而，在第二个查找表中，内容是地址的两倍，从而产生增益为 2 的传递函数。是的，我知道你可以简单地将输入乘以 2，但这允许你实现任何你能想到的传递函数。只需用你希望每个输入点对应的输出值填充存储器即可。对于 12 位采样分辨率，这意味着查找表需要 4098 个条目，每个条目占用两个字节，因此查找表的总内存大小为 8K，这对于 Due 板来说是可以接受的。

顺便提一下，这正是汽车发动机管理计算机的工作原理。大量传感器构成一个查找表的地址，而表中的内容则控制执行器。例如，来自油门踏板的输入会输出到化油器和点火正时。

**该使用什么传递函数？**

拥有实现任意传递函数的机制是一回事，但了解什么传递函数会产生什么效果则是另一回事。幸运的是，这个问题很久以前由切比雪夫解决了。你可能还记得，他的名字与你曾在第 16 章中看到的一种滤波器形状相关联。他提出了一系列多项式表达式，当这些表达式在 -1 到 +1 的范围内取值时，会产生一个传递函数，该函数能从输入基频中仅生成特定的谐波。

这些函数如表 17-1 所示。

***表 17-1.** 多项式函数*

**谐波**

**多项式**

基波

X

二次谐波

2X² − 1

三次谐波

4X³ − 3X

四次谐波

8X⁴ − 8X² + 1

五次谐波

16X⁵ − 20X³ + 5X

六次谐波

32X⁶ − 48X⁴ + 18X² − 1

七次谐波

64X⁷ − 112X⁵ + 56X³ − 7X

八次谐波

128X⁸ − 256X⁶ + 160X⁴ − 32X² + 1

如果你不想彻底将波形转换为谐波，你可以混合搭配这些多项式。你只需为每个多项式添加一个乘法因子，以确定其占比。这些乘法因子的总和必须为 1，因此要得到由一半三次谐波和一半七次谐波组成的输出波形，你需要使用以下传递函数：

F = 0.5(4X³ − 3X) + 0.5(64X⁷ − 112X⁵ + 56X³ − 7X)

该函数绘制在图 17-8 中。

![](img/index-448_1.jpg)



***图 17-8.** 一半三次谐波与一半七次谐波的传递函数*

这种谐波混合可以通过使用电位器来控制每个谐波，不过即使对于 Due 板来说，计算八种谐波多项式的混合（共 4098 次计算）也需要大约七秒钟。因此，当你想要更改查找表时，必须通过按钮来触发更改。

为了将信号输入 Due 板，你可以使用图 [15-2](http://dx.doi.org/10.1007/978-1-4842-1721-4_15#Fig3) 中的放大器电路，但需要将放大器的电源连接到 3V3 而非 5V。该放大器在此电压输入下基本可以工作。这可以确保输入信号不会超出 Due 板的电源轨范围。然而，如果你不需要该电路的增益，可以使用图 17-9 中所示的任一电路。

Arduino Due

Arduino Due

3V3

3V3

1K5

1K5

3V3

0.47uF

0.47uF

-

音频输入

音频输入

模拟输入

模拟输入

+

1K5

1K5

Gnd

Gnd

***图 17-9.** 音频输入电路*



左侧的电路是你可以使用的最简电路，仅将信号偏置到中点。如果你有线路电平信号或信号发生器，这会很有用。右侧的电路通过一个电压跟随器运算放大器缓冲音频，并为 Due 板提供一定的输入保护。当然，你也可以通过添加两个电阻来使该电路提供一点增益。音频激励器的完整原理图如图 17-10 所示。

3V3

3V3

3V3

3V3

Arduino Due

基波

三次谐波


二次谐波

四次谐波

A2

A1

10K

10K

10K

10K

A0

A3

3V3

3V3

3V3

3V3

五次谐波

六次谐波

七次谐波

八次谐波

A5

A6

10K

10K

10K

10K

A4

A7

A10

Due

新传输

输入电路

引脚 2

Gnd

DAC 0

图 17 - 9

Due

输出电路

图 17 - 4

***图 17-10.** 音频激励器原理图*

该电路基本上由连接到前八个模拟输入端的八个电位器组成，音频输入被馈送到 A10。音频输出通过输出电路从 DAC 0 取出。驱动该激励器的代码如代码清单 17-5 所示。

***代码清单 17-5.*** 音频激励器

// 音频激励器 Due - Mike Cook

// 适用于 Arduino Due 的代码

// 每 22.8 微秒采样一次，44.1KHz

volatile int16_t transferFunction[4096];

const int nPots = 8;

float potPram[nPots];

int pot[nPots], lastPot[nPots];

int potPin[nPots] = {0, 1, 2, 3, 4, 5, 6, 7};

int samplePin = 10; // 用于获取音频的输入引脚

volatile boolean taken = true;

volatile int sample = 0;

const int triggerPin = 2;

const int timePin = 13;



void setup() {

Serial.begin(250000);

REG_ADC_MR = (REG_ADC_MR & 0xFFF0FFFF) | 0x00020000; // 主 A/D 时钟

adc_init(ADC, SystemCoreClock, ADC_FREQ_MAX, ADC_STARTUP_FAST);

pinMode(timePin,OUTPUT);

pinMode(triggerPin,INPUT_PULLUP); // 触发新的查找表

analogWriteResolution(12);

analogReadResolution(12);

analogWrite(DAC0,2048);

getPots();

displayTransfer(); // 如果不显示图表则移除

setupTimer(); // 开始

}

void setupTimer(){

pmc_set_writeprotect(false);

pmc_enable_periph_clk(ID_TC4); // 启用定时器时钟

/* 我们需要 wavesel 01 配合 RC */

TC_Configure(/* 时钟 */TC1,/* 通道 */1, TC_CMR_WAVE | TC_CMR_WAVSEL_UP_RC |

TC_CMR_TCCLKS_TIMER_CLOCK2);

TC_SetRC(TC1, 1, 238); // 设置为约 44.1 KHz 中断率

TC_Start(TC1, 1);

// 启用定时器中断

TC1->TC_CHANNEL[1].TC_IER=TC_IER_CPCS;

TC1->TC_CHANNEL[1].TC_IDR=~TC_IER_CPCS;

/* 在嵌套向量中断控制器中启用中断 */

/* TC4_IRQn 其中 4 是定时器编号 * 定时器通道数 (3) + 通道编号

(=(1*3)+1) 对应定时器 1 通道 1 */

NVIC_EnableIRQ(TC4_IRQn);

}

void TC4_Handler() // 测量为 3.2 微秒

{

//digitalWrite(timePin,HIGH); // 时间 ISR - 标记开始

TC_GetStatus(TC1, 1); // 清除状态以允许定时器中断再次触发 sample = transferFunction[sample];

dacc_write_conversion_data(DACC_INTERFACE, sample);

taken = true;

//digitalWrite(timePin,LOW); // 时间 ISR - 标记结束

}

void loop() {

if(taken) sample = {

analogRead(samplePin);

taken = false;

}



if(!digitalRead(triggerPin)){

noInterrupts();

getPots();

interrupts();

displayTransfer(); // 为加快更新速度可移除

}

}

void getPots(){

float sum = 0.0;

for(int i=0; i<nPots; i++){

pot[i]=analogRead(potPin[i]);

}

// 计算电位器参数

for(int i=0; i<nPots; i++){

sum += (float)(pot[i]) / 1023.0;

}

for(int i=0; i<nPots; i++){

potPram[i] = ((float)(pot[i]) / 1023.0) / sum ;

}

makeLookup(); // 创建新的查找表

}

void makeLookup(){

float res = 2.0 / 4096.0 ;

float n = -1;

float value = 0;

for(int i = 0; i<4096 ; i++){

value = potPram[0]*fundmental(n) + potPram[1]*secondH(n) + potPram[2]*thirdH(n) +

potPram[3]*forthH(n) + potPram[4]*fifthH(n) + potPram[5]*sixthH(n) +

potPram[6]*seventhH(n) + potPram[7]*eighthH(n);

transferFunction[i] = (int16_t)(value*2047 + 2047);

n += res;

}

}

float fundmental(float n){

return n;

}

float secondH(float n){

n = 2*pow(n,2.0) - 1;

return n;

}

float thirdH(float n){

n = 4*pow(n,3.0) - 3*n;

return n;

}



float forthH(float n){

n = 8*pow(n,4.0) - 8*pow(n,2.0) + 1;

return n;

}

float fifthH(float n){

n = 16*pow(n,5.0) - 20*pow(n,3.0) + 5*n;

return n;

}

float sixthH(float n){

n = 32*pow(n,6.0) - 48*pow(n,4.0) + 18*pow(n,2.0) - 1;

return n;

}

float seventhH(float n){

n = 64*pow(n,7.0) - 112*pow(n,5.0) + 56*pow(n,3.0) - 7*n;

return n;

}

float eighthH(float n){

n = 128*pow(n,8.0) - 256*pow(n,6.0) + 160*pow(n,4.0) - 32*pow(n,2.0) + 1;

return n;

}

void displayTransfer(){

for(int i=0; i<500; i++){

Serial.println(transferFunction[i*8]);

}

for(int i=0; i<96; i++){

Serial.println(0);

}

}



这里最大的问题是，你无法在中断服务程序内部使用 `analogRead` 函数从 A/D 转换器获取采样值。因此，你必须借助一个小技巧。一旦 ISR 程序使用了一个输入采样值，就会设置一个名为 `taken` 的标志。然后，在 `loop` 函数中，如果发现 `taken` 为真，就会使用 `analogRead` 来获取下一个采样值。这样一来，采样率就与处理输出的 ISR 绑定在一起了。请注意，输入采样值被用作索引来访问 `transferFunction` 数组，以获取输出采样值。

`loop` 函数仅在需要时获取一个采样值，并检查新的传递函数按钮。

当按下此按钮时，`getPots` 函数会读取电位计的值，但你在这里并不关心它们的绝对值，只关心它们的相对值。也就是说，电位计指示的是每个谐波的比例，因此当你调高一个谐波时，所有其他值都会降低，以便总和仍然为 1。

这分几个阶段完成——首先读取所有电位计的值，然后对它们进行归一化并求和。最后，将归一化后的值除以总和，得到每个谐波的乘法因子。最后，`makeLookup` 函数使用每个谐波多项式的独立函数来计算查找表。

由于多项式的 X 值范围必须在 -1 到 +1 之间，因此该值从 -1 开始，以 2/4098 的步长递增，以覆盖数字化输入信号的整个范围。

这个函数大约需要七秒钟来运行，并且在更新查找表期间，你不希望有任何东西访问它。如果发生访问，输出将会有些随机，并且输出引脚上会出现高频噪声。为了防止这种情况发生，在更新期间会关闭中断，并在过程结束后重新打开中断。`displayTransfer` 函数在查找表更新后会在绘图窗口中显示它，但如果你不需要，可以省略此步骤。

![](img/index-453_1.jpg)



第四谐波传递函数的输入和输出波形如图 17-11 所示。

***图 17-11.** 带有第四谐波输出的输入*

请注意，谐波输出并非纯正弦波，这表明输出中也包含其他谐波成分。在普通的音频混音中应谨慎使用音频激励器，因为如果过度使用，耳朵很快就会疲劳并迅速适应。然而，如果它被用在效果器单元中，比如吉他踏板，则可以永久使用。你也可以尝试其他传递函数；请记住，只有当输入信号覆盖整个输入值范围时，你才能获得传递函数的完整效果。

音乐灯光秀

将声音转化为灯光是我早在 20 世纪 60 年代就开始做的事情，借助当今的处理器和 LED 技术，可以产生一些相当惊人的效果。这也是一个非常受欢迎的项目，并且具有一定的“惊艳”因素。近年来，以 WS2812b LED 灯带形式出现的带有内置控制器的 RGB LED 的引入，对于大型 LED 项目来说是一个颠覆性的改变。本项目使用一块运行 FFT 的 Due 板来驱动由 WS2812b LED 灯带制成的 LED 矩阵，以实时显示音乐的频谱变化。

WS2812b LED 灯带有三种 LED 密度——每米 30、60 和 120 个 LED——我认为每米 60 个 LED 的版本间距对于本项目来说恰到好处。它们通常以 4 米长度出售，这样总共就有 240 个 LED。可以通过将灯带剪成段并并排放置，安装在板上，或者制作成“百叶窗”式的灯带安装在织物上以便卷起，从而制成一个矩阵。你可以选择尺寸，也许最好先让项目在一条连续的灯带上运行起来，然后再决定使用什么尺寸。



灯带有两种类型——防水型和裸 PCB 型——对于本项目，你不会期望使用防水型，非防水型更便宜。你可以用锋利的刀在每个 LED 间隔处切割 PCB，只要将一段切割末端的三根线连接到下一段起始端的三根线上，它就能正常工作。对于本项目，我决定制作一个 20 条灯带宽的矩阵，每条灯带有 12 个 LED。如图 17-12 所示。

列

d   d   d   d
Gn  Gn  Gn  Gn
a   a   a   a
Dat Dat Dat Dat
+   +   +   +

200mm

行

+   +   +   +
Data Data Data Data
Y 方向

d   d   d
Gn  Gn  Gn
X 方向

+   d
Data Gn

***图 17-12.** 矩阵接线图*

请注意，接线是如何从一列的顶部连接到下一列的顶部，以及从一列的底部连接到下一列的底部。这被称为*蛇形光栅*，是接线的最佳方式，因为它最大限度地减少了所需的接线。这意味着信号不会像以其他方式接线那样严重衰减。然而，LED 是从灯带的起始端到末端按递增数字编号的；因此，你需要使用一点数学运算，将像素在矩阵中的 X、Y 坐标位置转换为其在灯带起始端的位置。对于奇数列，这很简单。LED 位置由 Y 坐标值加上 X 坐标乘以一列中的 LED 数量得出。然而，对于偶数列，在将 Y 值加到 X 坐标乘以一列中的 LED 数量之前，必须先从（一列中的 LED 数量减一）中减去 Y 值。幸运的是，一旦编写了转换函数，就可以安全地忘记这一点。可理解的坐标输入后，就能产生连续灯带中 LED 的位置。

来自 AdaFruit 的 Neopixel 库将 LED 视为一个长缓冲区，而 Neopixels 是通用 WS2812b LED 的品牌名称。你在此缓冲区中设置值以创建任何你想要的图案，然后使用库的 `show` 方法将整个缓冲区传输到 LED 中。每个 LED 都有一个 8 位值，用于确定每个 LED 的亮度和颜色。

该项目的另一方面是将输入声音转换为频率列表，正如你在第 [16 章](http://dx.doi.org/10.1007/978-1-4842-1721-4_16)中看到的，这可以通过 FFT 完成。然而，你在那里看到的 FFT 是针对 Uno 优化的。为了获得最佳效果，你需要一个针对 Due 优化的 FFT。我在这里使用的 FFT 来自 [`coolarduino.wordpress.com/2014/09/25/splitradixreal-fft-library/`](https://coolarduino.wordpress.com/2014/09/25/splitradixreal-fft-library/)，它运行得非常好，速度惊人。更重要的是，有一个系统可以使用处理器中的 DMA 控制器自动读取 A/D 转换器。

DMA 代表直接内存访问，是一种硬件将数据块从一个位置传输到另一个位置的方式，无需处理器参与。所要做的就是设置源地址、目标地址和字节数，然后它就开始传输了。幸运的是，大部分工作都由该库附带的演示程序完成了，我为了制作这个项目，对它进行了无情的修改。



在查看代码之前，你需要先了解硬件。问题在于 Due 板输出的是 3.3V 信号，而 Neopixel 需要 5V 的数据信号。这是一个高速信号，因此普通的晶体管速度不够。我改用了一片 74LS14，它包含六个反相缓冲器。其中，我只需要使用两个：一个用于增强信号，另一个用于将信号方向校正。这些缓冲器能够轻松切换 Due 板产生的较低电压信号。输出端应串联一个电阻，以抑制来自 LED 数据线的反射。此外，电源需要额外的去耦电容，原理图中的电容是最低要求——最好使用高达 10000uF 的电容。该原理图如图 17-13 所示。

5V

L

Arduino Due

5V

E

0.1uF

D

未连接

Gnd

S

t

r

74LS14

引脚 3

i

p

A0

数据

+5V

510R

2.1mm 电源插孔

Due

680uF

输入电路

Gnd

***图 17-13.** 灯光秀原理图*



每个 LED 在三种颜色同时以最亮状态点亮时，将消耗 60mA 电流。因此，对于一条 240 个 LED 的灯带，总电流为 14.4 安培。这种规格的电源价格昂贵，在某些项目中并非必需。如果假设没有 LED 会被设置为白色，那么每个 LED 的电流将被限制在 20 到 40mA 之间（即最高约 5 到 10A）。再考虑到并非所有 LED 会同时点亮（假设只有四分之三点亮），这进一步降低了电流需求。实际上，我使用了一个 4A 5V 的电源，这在这个项目中是能勉强使用的最小规格。该电源应由外部独立的稳压电源供电。

所有部件就位后，接下来是代码——如代码清单 17-6 所示。

***代码清单 17-6.*** 灯光秀

/*

* 光谱 - FFT by Mike Cook

* 适用于 Arduino Due 和 Neopixel 灯带

* 每个频段覆盖 23.4375 Hz

*/

#include <SplitRadixRealP.h>

#include <Adafruit_NeoPixel.h>

#define NEOPIXEL_PIN 3 // 连接到 NeoPixels 的引脚

#define NUMPIXELS 240 // LED 数量 4 米内 240 个 LED

#define xMax 20 // 最大列数

#define yMax 12 // 最大行数

#define SMP_RATE 48000UL

#define CLK_MAIN 84000000UL

#define TMR_CNTR CLK_MAIN / (2 *SMP_RATE)

// FFT_SIZE 在头文件 Radix4.h 中定义

// #define FFT_SIZE 2048

#define MIRROR FFT_SIZE / 2 // 频段的镜像部分

#define INP_BUFF FFT_SIZE // 采样输入缓冲区

volatile uint16_t sptr = 0 ;

volatile int16_t flag = 0 ;

uint16_t inp[2][INP_BUFF] = { 0}; // DMA 喜欢乒乓缓冲区

int f_r[FFT_SIZE] = { 0};

int out1[MIRROR] = { 0}; // 幅度值

int out2[MIRROR] = { 0}; // 幅度值

const int dc_offset = 2047; // 虚拟地

Adafruit_NeoPixel pixels = Adafruit_NeoPixel(NUMPIXELS, NEOPIXEL_PIN, NEO_GRB + NEO_KHZ800); SplitRadixRealP radix;

//const int binSplit[] = {1,4,9,13,17,22,26,30,35,38,43,85,128,171,213,256,299,341,384, 469,512};

// 备选频段分割

const int binSplit[] ={1,4,5,7,9,12,15,20,25,32,43,55,71,92,119,154,196,252,324,427, 555,713};



int binTotal[20];

int angleInc = 360 / (xMax / 2);

int partAngleInc = angleInc / yMax;

// 用于缩放频段的修饰值 - 根据喜好设置

int scale[] = {1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1};

void pio_TIOA0 () { // 将 Arduino 引脚 2 配置为 TC0 通道 A 的输出（触发事件的副本）

PIOB->PIO_PDR = PIO_PB25B_TIOA0 ; // 禁用 PIO 控制

PIOB->PIO_IDR = PIO_PB25B_TIOA0 ; // 禁用 PIO 中断

PIOB->PIO_ABSR |= PIO_PB25B_TIOA0 ; // 切换到 B 外设

}

void timer_setup (){

pmc_enable_periph_clk(TC_INTERFACE_ID + 0 *3 + 0); // 为 TC0 通道 0 提供时钟

TcChannel * t = &(TC0->TC_CHANNEL)[0] ; // 指向 TC0 通道 0 寄存器的指针

t->TC_CCR = TC_CCR_CLKDIS ; // 在设置寄存器时禁用内部时钟

t->TC_IDR = 0xFFFFFFFF ; // 禁用中断



t->TC_SR ; // 读取中断状态寄存器以清除待处理中断
t->TC_CMR = TC_CMR_TCCLKS_TIMER_CLOCK1 | // 使用 TCLK1（预分频为 2，即 42MHz）
TC_CMR_WAVE | // 波形模式

TC_CMR_WAVSEL_UP_RC | // 以 RC 为阈值的递增 PWM 计数模式

TC_CMR_EEVT_XC0 | // 从 XC0 设置外部事件（此设置将 TIOB 配置为

输出）

TC_CMR_ACPA_CLEAR | TC_CMR_ACPC_CLEAR |

TC_CMR_BCPB_CLEAR | TC_CMR_BCPC_CLEAR ;

t->TC_RC = TMR_CNTR; // 计数器在 RC 处复位，因此以 42MHz 时钟为基准设置周期

t->TC_RA = TMR_CNTR /2; // 近似方波

t->TC_CMR = (t->TC_CMR & 0xFFF0FFFF) | TC_CMR_ACPA_CLEAR | TC_CMR_ACPC_SET ; // 通过 RA 和 RC 比较设置清除和置位

t->TC_CCR = TC_CCR_CLKEN | TC_CCR_SWTRG ; // 重新启用本地时钟并切换到硬件触发源

}

void adc_setup (){

pmc_enable_periph_clk(ID_ADC);

adc_init(ADC, SystemCoreClock, ADC_FREQ_MAX, ADC_STARTUP_FAST);

NVIC_EnableIRQ (ADC_IRQn); // 启用 ADC 中断向量

adc_disable_all_channel(ADC);

adc_enable_interrupt(ADC, ADC_IER_RXBUFF);

ADC->ADC_RPR = (uint32_t) inp[0]; // DMA 缓冲区

ADC->ADC_RCR = INP_BUFF;

ADC->ADC_RNPR = (uint32_t) inp[1]; // 下一个 DMA 缓冲区

ADC->ADC_RNCR = INP_BUFF;

ADC->ADC_PTCR = 1;

adc_set_bias_current(ADC, 0x01);



adc_enable_channel(ADC, ADC_CHANNEL_7); // AN0

adc_configure_trigger(ADC, ADC_TRIG_TIO_CH_0, 0);

adc_start(ADC);

}

void ADC_Handler (void){

if((adc_get_status(ADC) & ADC_ISR_RXBUFF) == ADC_ISR_RXBUFF){

flag = ++sptr;

sptr &= 0x01; // 交替使用的缓冲区

ADC->ADC_RNPR = (uint32_t) inp[sptr];

ADC->ADC_RNCR = INP_BUFF;

}

}

void setup(){

Serial.begin (250000); // 快速波特率

pixels.begin(); // 初始化 NeoPixel 库

wipe();

pixels.show();

adc_setup ();

timer_setup ();

pinMode( 2, INPUT); //

}

inline int mult_shft12( int a, int b){

return (( a * b ) >> 12);

}

void loop(){

if (flag){

uint16_t indx_a = flag -1;

uint16_t indx_b = 0;

for ( uint16_t i = 0, k = (NWAVE / FFT_SIZE); i < FFT_SIZE; i++ ){

uint16_t windw = Hamming[i * k];

f_r[i] = mult_shft12((inp[indx_a][indx_b++] - dc_offset), windw);

}

radix.rev_bin( f_r, FFT_SIZE);

radix.fft_split_radix_real( f_r, LOG2_FFT);

radix.gain_Reset( f_r, LOG2_FFT -1);

radix.get_Magnit1( f_r, out1);

radix.get_Magnit2( f_r, out2);

// 幅度值：-

bufferToBinTotal();

//showBins(); // 在绘图窗口中显示

binsToLEDs();

// delay(200);

flag = 0;

}

}



void bufferToBinTotal(){

int number = 0;

for(int i=0; i< 20; i++){

number = 0;

binTotal[i] = 0;

for(int k = binSplit[i]; k < binSplit[i+1]; k++){

binTotal[i] += out1[k];

number++;

}

binTotal[i] = binTotal[i] / number;

}

}

void showBins(){ // 输出到绘图窗口

int bin = 0;

for(int i=0; i< 20; i++){

for(int k=0; k < 15; k++){

Serial.println(binTotal[i]);

}

for(int k=0; k < 10; k++){

Serial.println(0);

}

}

}

void binsToLEDs(){

wipe();

for(int i=0; i< 20; i++){

setStrip(i, binTotal[i] /scale[i]);

}

pixels.show();

}

void setStrip(int strip, int height){

int stripColour;

int angle = angleInc * strip;

if(height > yMax) height = yMax;

for(int y=0; y < height; y++){

stripColour = colorH(angle + (y * partAngleInc) );

pixels.setPixelColor(getPixPos(strip,y) , stripColour);

}

}

int getPixPos(int x, int y){ // 用于蛇形光栅

int pos;

if(x &0x1) {

pos = x * yMax + (yMax -1 - y) ;

} else {

pos = x * yMax + y;

}

return pos;

}



inline int colour( int a, int b, int c){

return ((a << 16) | (b << 8) | c);

}

int colorH(int angle){ //# 返回颜色 H=角度, S=1, V=1

// # 将角度限制在 0 到 255 范围内

while (angle <0 ) angle += 256;

while (angle > 255) angle -=256;

if (angle < 85) return colour(255 - angle*3, angle*3, 0);

if (angle < 170){

angle -= 85;

return colour(0, 255 - angle * 3, angle * 3);

}

angle -= 170;

return colour(angle * 3, 0, 255 - angle * 3);

}

void wipe(){

for(int i=0;i<NUMPIXELS;i++){

pixels.setPixelColor(i, pixels.Color(0,0,0));

}

}



代码的第一部分负责设置输入采样的定时器和 DMA 处理程序。按照惯例，所有大写字母的内容都是已定义的常量，并且应该在某个文件中进行定义。定时器设置函数和处理程序中的大多数常量都是 Arduino IDE 处理器特定文件中定义的地址和位编号，其余部分则属于 FFT 库。

`loop`函数会检查标志变量的值，以判断是否已读取满缓冲区的数据。当数据准备好后，会对其应用汉明窗。不要将此与上一章中使用的汉宁窗函数混淆。随后，会调用各种函数来完成 FFT 计算。接下来，需要将数据转换为 LED 可用的形式。对于 1024 个实数频点、48KHz 的采样率，并且每个周期需要两个采样点，每个频点代表 (48000/2) / 1024 = 23.4375Hz。为了让显示效果更贴近听觉感受，这些频点应以对数方式归并到 20 个可用的显示列中。这由`binSplit`数组定义，该数组包含了每个显示列需要平均的频点编号。这些平均值在`bufferToBinTotal`函数中计算得出。然后，需要通过`binsToLEDs`函数将这些总值转换为 LED 颜色。该函数会为每个频点总值应用一个缩放除数。每个显示列可以使用不同的缩放值，但初始时全部设为 1。如果你的音乐在特定频率范围内出现峰值，可以通过为该频点总值设置缩放因子来降低响应。这主要是为了视觉效果，因此可以尝试调整，避免大多数时候都显示满列。

我安排颜色的方式是：每列都有其基础颜色，并且随着 LED 在列中向上延伸，颜色会发生微小的变化。如果你愿意，也可以让亮度随高度变化。颜色生成的基础是 HSV 色彩空间模型，这由`colorH`函数处理。它将 0 到 360 度的角度转换为一组 RGB 数值，用于填充 Neopixel 缓冲区。

`setStrip`函数根据`binTotal`数组中的数值，点亮一列中对应的 LED。

这里会用到蛇形光栅位置转换器来找到需要点亮的正确 LED。

最终结果是，显示器对音乐响应非常灵敏，当没有声音时（例如曲目之间或音乐暂停时），所有灯都不会亮起。这正是我们期望的效果，但通常很难做到。我对最终结果非常满意。



总结

Due 在处理能力和内存存储方面有了巨大的提升，这些项目充分展示了这一点。您已经看到，依赖样本处理的项目从更高分辨率的 A/D 和 D/A 转换器中受益匪浅。本书中的项目只是探索数字计算机和音频为对此感兴趣的人提供的广阔可能性领域的开端。

还有许多其他库可以帮助完成该领域的项目，其中功能最全面的之一可能是 Paul Stoffregen 为其 Teensy 板制作的基于 Web 的 DSP 处理图形输入工具。请访问[`www.pjrc.com/teensy/td_libs_Audio.html`](http://www.pjrc.com/teensy/td_libs_Audio.html)查看。

**索引**

**A**

Arduino 播放器, 159–160

Arduino 声卡框图, 377

ADwrite 函数, 317

Atmel 嵌入式调试器(EDBG), 425

触后消息, 57

音频效果

放大器, 378

代码, 392–397

模拟双轨录音(ADT), 72

消除, 383–384

模拟多路复用器, 106



FIFO 存储器, 384–386

Arduino, 303, 310, 314–315, 321, 323, 332,

声卡, 377

343, 363, 375

音频激励

Arduino 认证板, 8

音频激励器, 440–443

Arduino Uno, 10

音频输入电路, 439

音频, 9

可控传递函数, 435

克隆板, 8

曲线传递函数, 437

通信模块, 5

含四次谐波输出的输入, 444

兼容, 8

一对一传递函数, 436

构造技术

多项式函数, 438

板卡, 15

电位器, 439

手工工具, 23

setStrip 函数, 451

印刷电路板, 22

传递函数半三次和

屏蔽原型板, 20

半七次, 439

无焊面包板, 15

条板变体, 16, 19

电源去耦, 25

**B**

数据传输, 30

带通滤波器响应, 415

I2C 总线, 26

巴特沃斯滤波器, 306, 400

I/O 引脚, 29

任天堂双节棍, 120

板载外设模块, 6

**C**

端口扩展器, 104

新音乐与音频技术中心

电源控制模块, 6

(CNMAT), 215

处理器模块, 5

控制器变化 (CC) MIDI

仿冒品, 7

消息, 50–54, 110

原理图

连接点符号, 12

集成电路, 13

**D**

布局, 14

D/A 转换器, 303

元件符号, 11

D/A 接口, 310

导线连接, 12

戴立克变声器, 383

信号线, 26

数据方向寄存器 (DDR), 200

SPI 总线, 27

延迟算法, 387

用户 I/O 引脚, 5

数字电路, 379–380

■ 索引

数字滤波器

扩展器通信函数, 212

传递函数, 399

外部设备初始化, 201

类型, 399–400

哈希定义, 190

DSP 项目

头文件, 190

音频激励

I2C 初始化, 200

音频输入电路, 439

I/O 初始化, 200

代码实现, 440–443

轻量级函数, 211

主代码，流程图, 197



弯曲传递函数，437

主循环函数，201

含四次谐波输出的输入，444

MIDI 函数，209

一对一传递函数，436

新拨弦模式，204

多项式函数，438

Next Pick 函数，201

电位器，439

setup 和 loop 函数，198

setStrip 函数，451

更新控制函数，204

传递函数半三度和半

变量定义，192

七度，439

Variables.h，190

Due，426–427

市购开关，174

高电流与低电流，425

琴弦触摸传感器，181

Karplus Strong 算法

触摸开关，174

框图，428

音量，172

缓冲区实现，429

占空比，303–304

Karplus 查看器，429–430

拨弦，431–433

**E**

复音弦，433–435

primeBuffer 函数，433

回声效果，388–389

音乐灯光秀，444–451

电信号，32

Uno 与 Atmel 110 位处理器

扩展十六进制开关，392

Arduino 板，425

DunoCaster，170

**F**

变调夹，172

电路构建

快速傅里叶变换 (FFT)

盲孔，185

分量谐波，416

黄铜角码，184

快速采样 FFT，420–421

端部固定件，183

fft_adc_serial，416–417

框架，183

汉宁函数，419

前面板布局，188

奈奎斯特率，418

前面板接线，189

正弦波与方波，422

LED 固定，189

加窗，419

逻辑板，187

滤波器频率响应，412–415

MIDI 插座，184

指弹，172

光学反射式开关，186

定点小数，311

开关与 LED，185

柔性传感器，113

电路部件，173

成品乐器，212

**G**

品丝，172

吉他和弦，170

generateTable 函数，317

指示灯，172

拨弦模式，172

端口扩展器，173，178

**H**

处理器，177

竖琴演奏器

反射式光学开关，175

夹具制作，142–144

旋转编码器，172，175，182

控制，166

软件

电子设计

和弦变换，202



Arduino 播放器, 159–160

和弦定义, 194

框图, 151–152

Chords.h, 190

延时模块, 157

Defines.h, 190

触发器控制, 157

DunoCaster.ino, 190

完整电机驱动原理图, 159

■ 索引

输入/输出, 150

钟琴, 266

限位开关, 151, 153–154

Arduino 与 MIDI, 266

电机控制模块, 155–156

BBC 计算机, 266

电源分配, 160

原理图, 268

触发器, 152–153

软件, 269

固件

电磁阀, 267

软件测试, 162

竖琴演奏器 ( *参见* 竖琴演奏器)

可工作软件 ( *参见* 可工作软件)

输入, 44

安装限位开关, 149

乐器

机械设计, 142

空气鼓, 134

电机组装, 150

灯光秀, 136

拨弦机构, 144

软电位器, 115

阶梯驱动器安装座, 146

勺子电话, 126

电子琴, 125

**I, J**

特雷门琴, 132

触摸板, 118

递增变量, 312, 317

操控 ( *参见* MIDI 操控)

集成电路, 13

消息 ( *参见* MIDI 消息)

反相放大器, 378

输出, 42

iPad, 320, 332

摆锤

干簧管传感器, 248–250

**K**

原理图, 252

软件, 252

Karplus Strong 算法

支撑, 250

框图, 428

MIDI 操控

缓冲区实现, 429

琶音器

Karplus 查看器, 429–430

增强型, 86

拨弦, 431–433

简单型, 82

复音弦, 433–435

速度控制, 82

primeBuffer 函数, 433

双轨录音

模拟双轨录音, 72

**L**

基础, 70

MIDI 循环踏板, 97

LEDwrite 函数, 211

MIDI 设置, 67

限位开关, 149

多重回声, 91

低通滤波器。*参见* 运行平均滤波器

一指神功程序

Arduino, 三和弦, 78

**M**

三和弦基础, 77

单回声, 88

makeName 函数, 374

三轨录音

MCP602 运算放大器, 378

controlSend 函数, 74

MIDI

Teensy, 75

敲击棒

MIDI 消息, 215

实际应用, 277

触后消息, 57

原理图, 273

控制器变化, 50

伺服电机, 272



十六进制记数法，36

软件，274

音符关闭消息，35

连接

音符开启消息，34

Arduino 实现，38

音高轮，56

构建，41

音色变化消息，54

MIDI 输入连接，39

系统通用消息，59

MIDI 输出连接，38

系统专属消息，59

扩展板，40

系统实时消息，58

电信号，32

通用系统专属消息，60

脚步声

USB 系统

脚踏开关，257

Arduino Leonardo 和 Micro，64

光影奇观，266

Arduino Uno 和 Mega，63

原理图，259

串行 MIDI 转换器，61

软件，261

Teensy，63

■ 索引

MIDI Note Fire, Due，427

示波器测量，298

调制口哨声，384

setUpTimer 函数，301

单调性，308

二维数组，301

音乐灯光秀，444，447–451

双音系统，297

呜声与循环，302

**N**

优化，296

理论，296

NE555 芯片，157

印刷电路板，22

陷波滤波器

处理器外设，426

框图，408–409

音色变化消息，54

脉冲响应，412

脉冲宽度调制 (PWM)

输入波形，408–409

analogWrite 函数，303

方波，411

音频应用，307

三角波，干扰，410

巴特沃斯滤波器，306

奈奎斯特速率，305，359–360

截止频率，305–306

默认频率，305

**O**

占空比，303–304，311

滤波器设计，305

开放声音控制 (OSC)

高阶滤波器，305

地址结构，217

LC 滤波器，305

Arduino 代码，225

低通滤波器，305

Arduino 硬件，223

奈奎斯特速率，305

Arduino UDP_OSC 测试代码，236

品质因数，306

数据包，222

RC 滤波器，305

数据类型，218

Sallen–Key 配置，305

浮点数，218

键盘，240

**R**

小键盘，242

MAX/MSP，223

R-2R 梯形网络，309

MAX 版本，229

读取函数，212

消息，216

实时移调器，389–390



单音模组 I, 245

重建滤波器, 310

单音变体, 246

电阻电容 (RC), 305, 310

填充消息, 220

电阻抽头, 307

程序清单, 225

运行平均滤波器

纯数据, 223

框图, 407

串口, 224

描述, 406–407](#index_split_007.html#p416)

SLIP 协议, 220

实现, 401–403](#index_split_007.html#p411)

特雷门 Arduino 代码, 230

runningAvfilter 函数, 403

特雷门 PD 补丁，发声

正弦波, 404

部分, 232,](#index_split_005.html#p246) 233

方波, 405

触摸编辑器, 242

三角波, 403

触摸屏, 234

白噪声, 406

UDP 协议, 221](#index_split_004.html#p235)

WiFi 测试电路, 235

**S**

无线连接, 233](#index_split_005.html#p247)

Sallen–Key 配置, 305

**P, Q**

sampleIndex 变量, 317

采样

物理建模，Karplus Strong 算法, 428

Arduino 代码创建, 363](#index_split_007.html#p373)

压电传感器, 112

Arduino 采样播放器, 366

playfile 函数, 374

Audacity, 363

复音音调

裸导触摸板, 375](#index_split_007.html#p385)

实现

Kickstarter 众筹活动, 374](#index_split_007.html#p384)

计数器溢出, 301

makeName 函数, 374

DTMF 频率, 297

MIDI 采样播放器, 369

DTMF 音调, 297, 299

playfile 函数, 374

混合双音输出, 298

量化误差, 361

■ 索引

采样率

控制, 319

混叠, 360

谐波, 319–320

定义, 359

I2C 总线, 324

谐波, 360

iPad/安卓应用, 332

下迹线, 360

菜单, 322, 326

中迹线, 360

播放模式, 319, 322

噪声, 360

电源, 324

奈奎斯特, 359–360

预计算, 319

设置, 363

处理, 319

香农, 359](#index_split_007.html#p369)

RGB LED, 326

上迹线, 360

setPads 函数, 354

触摸触点, 375

SPI 总线, 325

Wave Shield, 369, 374

spoonRead 函数, 354

WAV 文件, 363

存储, 319

锯齿波, 310, 315

触摸函数, 354

传感器

用户界面, 319

距离, 124



波形计算软件, 333

柔性传感器, 113

波形集, 320

力, 110

spoonRead 函数, 354

与 I/O, 103

方波, 303

压电传感器, 112

Arduino 代码, 290

串行线路网际协议 (SLIP), 220

Arduino 引脚, 289

串行外设接口 (SPI), 314

电脑扬声器, 289

蛇形光栅, 445

连接扬声器, 289

伺服电机, 272

复音 ( *参见* 复音)

setPads 函数, 354

机器人说话, 290

螺线管, 267

曲调制作

声音解剖学

音符周期, 292

振幅, 286

播放曲调, 292

格雷厄姆·贝尔, 亚历山大, 281

tone 函数, 294

峰峰值振幅, 283

标准滤波器形状, 400

均方根振幅, 283

Stylophone 电子琴, 125

正弦波, 282

表面贴装陶瓷电容, 379

音色

系统专属

ADSR 包络, 286

消息 (SysEx), 59

谐波混合声音, 285

方波 206 h 谐波, 285

**T**

方波合成, 284

三波合一声音, 283

特雷门, 132

横波与纵波, 282

TouchOSC, 332, 342

波形测量, 282

声卡, 简单输入/输出, 381–382

**U**

反向语音效果, 391

SPI, 321, 325

通用系统专属

SpoonDuino, 377

消息, 60

模拟输入, 326

用户数据报协议 (UDP), 221

Arduino, 323, 343

构建模块, 321

**V**

字节, 354

导电垫, 326

Velostat 压敏导电布, 326, 330, 355

构造

铝制导轨, 328

电池座, 331

**W**

导电垫, 330

波形

电路板, 328

二进制加权 D/A, 308

前面板, 328–329](#index_split_006.html#p340)

D/A 接口, 310

M3 螺母和螺栓, 331

PWM

主电路板, 329](#index_split_006.html#p341)

analogWrite 函数, 303

Minuino 板, 328](#index_split_006.html#p340)

音频应用, 307](#index_split_006.html#p319)

■ 索引

波形 ( *续.* )

三角波, 310, 312

巴特沃斯滤波器, 306

波表输出, 314

截止频率, 305–306](#index_split_006.html#p317)

波形整形, 435

默认频率, 305](#index_split_006.html#p317)

Wave Shield 扩展板, 369, 374

占空比, 303–304

接线, 3

滤波器设计, 305

工作软件

高阶滤波器, 305

竖琴演奏程序, 164

LC 滤波器, 305

midiString, 165

低通滤波器, 305

PlayNote 函数, 166

奈奎斯特频率, 305

程序结构, 166

品质因数, 306

Write 函数, 212

RC 滤波器, 305

WS2812b LED 灯带, 444

Sallen-Key 配置, 305

R-2R 梯形网络, 309

**X, Y, Z**

电阻抽头, 307

锯齿波, 310

木琴, 266

# 文档大纲



*   内容概览
*   目录
*   关于作者
*   致谢
*   前言
*   引言
*   第一部分：MIDI 与 OSC
    *   第 1 章：Arduino 基础
        *   关于本书
        *   Arduino
        *   Arduino 架构
            *   处理器模块
            *   通信模块
            *   用户 I/O 引脚
            *   电源控制模块
            *   板载外设模块
                *   处理器内部外设
                *   板载外设
        *   Arduino 的山寨品、克隆品与兼容品
            *   山寨品
            *   克隆品
            *   Arduino 认证板
            *   兼容品
        *   自制 Arduino
            *   用于音频的 Arduino
            *   Arduino Due
            *   Arduino Uno
        *   电路图
            *   电路图是什么与不是什么
            *   符号
                *   元器件符号
                *   连接点符号
                *   导线交叉
                *   集成电路
            *   布局
        *   构建技术
            *   电路板
                *   无焊面包板
                *   万用板
                *   万用板的变体
                *   扩展板原型板
                *   印刷电路板
            *   手工工具
            *   焊接
            *   电源去耦
        *   为 Arduino 添加额外部件
            *   I2C 总线
            *   总线的本质
            *   信号线
            *   SPI 总线
            *   自制
        *   总结
    *   第 2 章：MIDI 基础
        *   什么是 MIDI？
            *   电信号
        *   MIDI 消息
            *   音符开
            *   音符关
            *   十六进制表示法
        *   MIDI 连接
            *   Arduino 实现
            *   MIDI 输出
            *   MIDI 输入
            *   MIDI 扩展板
            *   构建

*   软件 MIDI 输出
        *   软件 MIDI 输入
        *   总结
    *   第 3 章：更多 MIDI 知识
        *   更多 MIDI 消息
            *   控制器变化 (CC) MIDI 消息
            *   音色变化 MIDI 消息
            *   弯音 MIDI 消息
            *   触后 MIDI 消息
        *   系统 MIDI 消息
            *   系统实时消息
            *   系统通用消息
            *   系统专属消息
                *   通用系统专属消息
        *   MIDI 直连 USB
            *   通过串口转 USB 转换器的 MIDI
            *   通过 HID USB 的 MIDI
                *   使用 Arduino Uno 和 Mega
                *   使用 Teensy
                *   使用 Teensy 发送 MIDI 消息
                *   使用 Teensy 接收 MIDI 消息
                *   使用 Arduino Leonardo 和 Micro
        *   总结
    *   第 4 章：MIDI 操控
        *   MIDI 设置
        *   双轨录制
            *   基础双轨录制
            *   模拟双轨录制
        *   三轨录制
            *   额外技巧：用三轨录制加倍音符
        *   一指神功
            *   三和弦基础
            *   用 Arduino 创建三和弦
        *   琶音器
            *   构建一个简单的琶音器
            *   构建一个增强型琶音器
        *   回声与延迟
            *   单回声
            *   多重回声
        *   MIDI 循环器
        *   总结
    *   第 5 章：MIDI 乐器
        *   传感器与 I/O
        *   端口扩展器
        *   模拟多路复用器
        *   传感器
        *   力传感器
        *   压电传感器
        *   弯曲传感器
        *   软电位器
        *   触摸板
        *   双节棍控制器
        *   距离传感器
        *   MIDI 乐器
        *   勺子电话
        *   特雷门琴
        *   MIDI 空气鼓
        *   MIDI 灯光秀
        *   总结
    *   第 6 章：MIDI 竖琴演奏器
        *   机械设计



*   制作竖琴夹具
            *   拨弦机构
            *   制作阶梯式驱动支架
            *   在 CD 驱动器上安装限位开关
            *   安装电机
        *   电子设计
            *   系统框图
            *   触发器
            *   限位开关选择电路
            *   电机控制模块
            *   延时模块
            *   触发器
            *   分配逻辑门与封装
            *   Arduino 控制器
            *   电源分配
        *   固件
            *   测试软件
            *   工作软件
                *   MIDI 字符串
                *   程序结构
                *   PlayNote 函数
        *   控制竖琴演奏器
    *   第 7 章：DunoCaster
        *   概念
            *   吉他和弦
            *   拨弦
            *   其他控制
            *   指示灯
        *   电路部件
            *   端口扩展器
            *   开关
                *   市售开关
                *   制作触摸开关
                *   反射式光电开关
            *   旋转编码器
        *   电路原理图
            *   处理器
            *   端口扩展器
            *   琴弦触摸传感器
            *   旋转编码器
        *   构建电路
            *   制作外壳
            *   构建电路
        *   软件
            *   头文件
                *   宏定义
                *   变量定义
                *   定义和弦
            *   主代码
                *   Setup 和 Loop 函数
                *   初始化 I/O
                *   初始化 I2C
                *   初始化外部设备
                *   主循环函数
                *   Next Pick 函数
                *   更换和弦
                *   设置新的拨弦模式
                *   Update Controls 函数
                *   MIDI 函数
                *   轻量级函数

*   扩展器通信函数
            *   成品乐器
        *   总结
        *   待办事项
    *   第 8 章：OSC 及其伙伴
        *   概念
            *   消息
            *   添加数据
            *   发送消息
            *   SLIP 协议
            *   UDP 协议
            *   OSC 数据包
            *   实用 OSC
            *   链接的另一端
            *   使用 PD
            *   使用 MAX
            *   OSC 特雷门琴
            *   无线 OSC
            *   Touch OSC
            *   Arduino 代码
            *   OSC 键盘
            *   Touch OSC 屏幕
            *   Touch OSC 屏幕
            *   Monome
            *   Monome API
            *   Monome 变体
            *   总结
    *   第 9 章：更多项目
        *   MIDI 摆锤
        *   传感器
        *   摆锤支架
        *   摆锤电路原理图
        *   摆锤软件
        *   MIDI 脚步声
        *   脚踏开关
        *   脚步声电路原理图
        *   脚步声软件
        *   流光幻影
        *   MIDI 钟琴
        *   电磁铁
        *   MIDI 钟琴电路原理图
        *   MIDI 钟琴软件
        *   MIDI 敲击器
        *   舵机
        *   MIDI 敲击器电路原理图
        *   MIDI 敲击器软件
        *   MIDI 敲击器实战
        *   总结
*   第二部分：生成波形
    *   第 10 章：声音的解剖
        *   声音是如何产生的？
            *   音色：声音的个性
            *   振幅
        *   还有一件事
        *   总结
    *   第 11 章：方波
        *   从简单开始
            *   更有趣的东西
            *   制作一段旋律
        *   生成音调的更好方法
            *   Tone 函数
                *   使用 Tone 函数的代价
                *   底层原理
                *   使用 Tone 函数的特雷门琴项目



*   复音音调
            *   理论
            *   优化
            *   实现
            *   哇音与循环
    *   第 12 章：其他波形
        *   非高非低
            *   PWM
            *   电阻抽头
            *   二进制加权 D/A 转换器
            *   R-2R 梯形网络
            *   D/A 接口
        *   生成波形
            *   锯齿波示例
            *   三角波示例
            *   波形表输出
    *   第 13 章：SpoonDuino
        *   什么是 SpoonDuino？
            *   SpoonDuino 构建模块
            *   演奏模式
            *   菜单
        *   电路原理图
            *   Arduino 与电源
            *   I2C 总线
            *   SPI 总线
            *   收尾工作
        *   构建
        *   软件
            *   iPad/Android 应用
            *   波形计算软件
            *   Arduino 代码
            *   技巧
            *   总结
*   第三部分：信号处理
    *   第 14 章：采样
        *   将声音分解为片段
            *   采样率
                *   混叠
            *   量化误差
        *   播放样本
            *   获取样本
            *   创建 Arduino 代码
            *   Arduino 样本播放器
        *   更多样本
        *   更多样本
    *   第 15 章：音频效果
        *   首先构建你的声卡
            *   放大器
            *   数字电路
            *   构建
        *   使用声卡
            *   消除噪声
        *   更多效果
            *   延迟
            *   回声
            *   升调
            *   降调
            *   倒放
        *   整合
        *   终曲
    *   第 16 章：数字滤波器
        *   滤波器类型
            *   低通滤波器
                *   描述滤波器
            *   陷波滤波器

*   频率响应
        *   傅里叶变换
            *   初识 FFT
        *   总结
    *   第 17 章：DSP 项目
        *   理解处理器
            *   处理器外设
        *   使用 Due
        *   物理建模
            *   Karplus Strong 算法
        *   音频激励
            *   使用什么传递函数？
        *   音乐灯光秀
        *   总结
*   索引
