# 第 9 章 **更多项目**

本章涵盖内容

• 制作一个 MIDI 混沌摆
• 用 MIDI 控制儿童玩具钟琴
• 创建一个巨大的脚踏开关键盘或控制器
• 使用 MIDI 敲击物体

为了完善本书的这一部分，本章将介绍更多你可以使用 Arduino 控制声音的项目。这些项目具有中等复杂度——比第 [4](http://dx.doi.org/10.1007/978-1-4842-1721-4_4) 章和[第 5](http://dx.doi.org/10.1007/978-1-4842-1721-4_5) 章讨论的项目难，但比第 [6](http://dx.doi.org/10.1007/978-1-4842-1721-4_6) 章[和第 7](http://dx.doi.org/10.1007/978-1-4842-1721-4_7) 章的项目简单。

这些项目让你能够探索和应用你在本书这一部分学到的知识，并成为你自己进一步项目的跳板。这里有两个控制器或音乐发生器，以及两个乐器或声音发生器。

通过混沌摆，你可以制作出催眠般的重复模式，这些模式会突然改变，没有两次摆动会产生相同的模式。你可以将玩具钟琴变成 MIDI 控制的乐器，通过音序器或键盘来演奏。如果你曾想通过跑来跑去来创作音乐，MIDI 脚步声项目会告诉你如何实现。最后，使用伺服电机，你可以猛烈敲击日常物品，创造出狂躁的打击乐节奏。

**MIDI 摆**

MIDI 摆通过钟摆的摆动来创作音乐，其结果可能相当迷人且具有催眠效果。这是因为你将制作的不是普通的规则摆，而是一个受混沌定律驱动的摆。结果是看似重复的模式会以意想不到的方式突然改变。由于摆对初始条件极其敏感，每次摆动的结果都会不同。你还可以使用一些软件技巧来增加其变化性。



摆锤是一根长绳末端悬挂的重物或质量块。它具有一个规则的周期，该周期取决于绳子的长度。因此，它似乎不太可能成功产生有趣的声音；你可能会认为它更像一个节拍器。如果不是因为在试图监测其位置时，你会干扰其运动，并产生一种混乱而非规则的运动，情况就会如此。这个项目很好地诠释了科学格言：你无法在不干扰系统的情况下对其进行测量。

从科学角度来说，混沌是指一个确定性系统变得无法预测的状态，而这正是能够产生有趣音乐效果的那类系统。基本上，你需要使用的摆锤具有两个自由度——它可以左右摆动和上下摆动。它大部分时间都在某种椭圆轨迹上运动。在这个摆锤的末端，你需要放置一块磁铁，这块磁铁有两个作用。它被用来触发一个传感器，以显示摆锤经过某个特定点，同时它还会受到一个机械推力，微妙地改变摆锤的摆动，从而产生混沌运动。

检测磁铁的方法有几种，但最简单且能产生最大反冲力的方法之一可能是干簧管。干簧管是一个密封的玻璃管，内部装有电触点。这些触点对磁场敏感，当磁铁靠近时它们会闭合。它们常被用作安防系统中的门窗监控器，其中磁铁可以安装在摆动的门上，而开关则安装在门框的顶角处。你要做的是将干簧管安装在一块底板上，并在它们上方悬挂一块磁铁。磁铁每次经过都会触发一个 MIDI 音符，并提供一次机械推力。这种推力或反馈来自于从摆锤中移出的动能，以驱动干簧管触点。因此，每次开关被触发时，摆锤减速的程度都不同，而且由于接近角度从不相同，摆动也会产生微小的偏差。

传感器

使用干簧管作为传感器相当简单，但我想引入一个变化，让一个 LED 在磁铁经过时亮起。实现这一点的简单方法是使用 Arduino 控制每个 LED，并在干簧管闭合时触发它。然而，我希望这个例子比那更复杂一些，所以我设计了一个包含 LED 的传感器电路，它能在检测到磁场时自动点亮 LED。这不仅减少了电子元件，也减少了所需的接线量。

图 9-1 展示了传感器的电路。

+5V

LED

**LED 亮起**

330R

检测点

**电压低**

**磁铁存在**

**电压高**

**开关闭合**

**无磁铁**

**开关断开**

干簧管

***图 9-1.** 干簧管传感器*

你可以看到，当没有磁铁时，干簧管断开，检测点的电压为高，因为有一条路径通过电阻和 LED 连接到 5V。然而，由于这条检测线连接到 Arduino 的输入引脚，实际上几乎没有电流流过，因此 LED 不亮。现在，当磁铁靠近干簧管时，开关闭合，将检测点连接到地。Arduino 可以将其检测为低电平输入，但同时，有一条路径让电流通过 LED 和电阻流向地，从而点亮 LED。因此，检测和反馈同时发生——一举两得——我认为相当巧妙。

LED 需要非常薄，以免妨碍磁铁。你可以通过两种方式实现这一点——你可以钻一个孔并将其安装在底板上，或者像我选择的那样，使用一个靠近干簧管的表面贴装 LED。对于这个项目，你需要制作 15 个这样的传感器，为此我将它们安装在 1.4 英寸 x 0.3 英寸的小块洞洞板上，如图 9-2 所示。

***图 9-2.** 洞洞板和干簧管传感器*

每个传感器需要连接三根线：+5V、地线和检测线。除了表面贴装 LED，我还使用了一个表面贴装电阻，焊接在洞洞板的走线之间。接线的特写如图 9-3 所示。

干簧管

电阻

LED

***图 9-3.** 传感器接线特写*

这些传感器板应安装在底板上，大致覆盖摆锤将要摆动的区域。保持摆锤正下方的静止位置畅通。在安装它们之前，你必须先制作摆锤和摆锤支架。

摆锤支架

支架的长度是系统行为的关键。基本上，你需要一个刚性摆锤，由某种框架支撑，使其悬挂在装有传感器的底座上方。我用 1/2 英寸 x 5/16 英寸的 U 型槽铝制作了这两部分，尽管你也可以轻松使用更粗的铝型材。

我将摆锤做成 39 英寸长，末端粘有一个 3/4 英寸的圆形磁铁。你必须确保摆锤足够长，以便在其摆动到极限位置时，离底座不至于太远而无法触发干簧管。你可以在接线前测试这一点，因为磁铁激活干簧管时会发出咔哒声。

摆锤支架有点像绞刑架，一个直立件顶部有一个 T 形横梁，摆锤通过一根细线连接在上面。这根线必须尽可能短且柔韧，这一点很重要，这样它就不会限制摆锤的运动。你可以在图 9-4 中看到支架的横梁部分。

***图 9-4.** 摆锤和支架*

底座右上角的盒子是我放置 Arduino 的地方。我用苯乙烯板和角件制作了这个盒子，这块板为 RGB LED 提供了一个良好的扩散器，用于为项目增加一点视觉趣味。

摆锤电路原理图

电路原理图非常简单，如图 9-5 所示。为了使原理图清晰易懂，我将传感器板画在虚线框内。你需要 15 个这样的电路，每个连接到一个传感器线上。

5V

+5V

+5V

+5V

RGB LED

传感器

ARDUINO

引脚 A5

LED

引脚 A4

传感器

R

G

B

330R

引脚 A3

390R*

传感器

引脚 11

干簧管

910R*

引脚 A2

传感器

引脚 10

开关

220R*

引脚 9

引脚 A1

传感器

* 根据实际情况调整

引脚 A0

传感器

15 个传感器

引脚 2

传感器

+5V

引脚 3

传感器

2K7

引脚 4

传感器

MIDI 输出

BC212

6K8

引脚 5

传感器

从插座背面看

220R

引脚 6

传感器

220R

引脚 7

传感器

引脚 8

传感器

引脚 12

传感器

引脚 13

传感器

***图 9-5.** 摆锤电路原理图*

你会在右侧看到标准的 MIDI 输出接口和 RGB LED。因此，从电气角度来看，完全没有复杂之处。

在构造方面，我制作了一块木质底板，并涂了两层高光漆。然后，我用硅胶密封胶将传感器开关和接线粘在这块板上。我还在底板的精确中心位置粘了一小块毛毡垫，当摆锤静止时，它会悬挂在这个位置。这为设置摆锤提供了一种好方法，并确保线的长度合适，使摆锤尽可能靠近开关而又不碰到它们。

摆锤软件



混沌摆的运动本身已足够有趣且富于变化，但我还想再增添一些趣味。每个干簧管都被分配了一个特定的音符。当磁铁触发开关时，就会发送一条 MIDI 音符消息。然而，为了增加一些变化，我希望音符的分配或映射是动态的，而非固定的。因此，我让一个传感器不仅负责发送音符，还负责改变传感器到音符的映射。我通过一个二维数组定义了四组映射库，并使用库切换传感器来触发映射切换到另一个库。



我还希望有一些视觉指示，表明库已切换，并且音符已发送。每个传感器上都有一个 LED 来实现这一点，但更丰富多彩的方式是添加一个 RGB LED。

每次触发音符时，它会在两种颜色之间切换；这两种颜色会根据当前生效的传感器到音符的映射库而变化。这些映射关系在清单 9-1 所示的文件中给出。这些内容应输入到一个名为 Defines.h 的文件中，并添加到 IDE 的一个文件标签页中。

***清单 9-1.*** 摆锤项目的定义文件

// Arduino 引脚分配

#define midiChannel (byte)0

// 定义常量

#define a3 45 #A
#define b3 47 #A
#define c3 48 #A
#define d3 50 #A
#define e3 52 #A
#define f3 53 #A
#define g3 55 #A
#define a4 57 #A
#define b4 59 #A
#define c4 60 // 中央 C (MIDI 音符值 60) #A
#define d4 62 #A
#define e4 64 #A
#define f4 65 #A
#define g4 67 #A
#define a5 69 #A
#define b5 71 #A

// 变量定义

int redLED = 9, greenLED = 10, blueLED = 11; // RGB LED 的 PWM 引脚
int bankColourR[8] = { 255, 0, 64, 128, 197, 128, 255, 0 }; #B
int bankColourG[8] = { 0, 255, 128, 255, 128, 210, 255, 64 }; #B
int bankColourB[8] = { 255,255, 255, 197, 255, 128, 64, 32 }; #B
int bankchangeSensor = 2; // 用于切换库的传感器
int bank = 0; // 库切换
const int maxSensors = 15; // 使用的传感器数量
int sensorLast[maxSensors]; // 传感器的上一个状态
int sensor[] = {2,3,4,5,6,7,8,12,13,14,15,16,17,18,19}; // 传感器引脚
char notePlaying[16];
char note[16][4] = {a3, b3, c3, d3, e3, f3, g3, a4, b4, c4, d4, e4, f4, g4, a5, b5, #C
b4, c4, d4, e4, f4, g4, a5, b5, a3, b3, c3, d3, e3, f3, g3, a4, #C
e3, f3, g3, a4, a3, b3, c3, d3, f4, g4, a5, b5, b4, c4, d4, e4, #C
b5, a5, g4, f4, e4, d4, c4, b4, a4, g3, f3, e3, d3, c3, b3, a3 #C
};

#A - 每个音阶音符的 MIDI 音符编号
#B - 每个库使用的颜色
#C - 每个库要播放的 MIDI 音符值



这些库映射数组中的任何一个都可以更改，我鼓励你进行实验。例如，你可以将音符映射到 C 大调以外的音阶，或者映射到小调音阶，甚至是五声音阶。颜色的映射采用 8 位值（0 到 255），代表这些颜色的强度。颜色以叠加方式混合。如果它们都开到最大，就会得到白色。

现在剩下的文件是包含执行所有工作的代码的文件。该文件在清单 9-2 中给出，应在 IDE 中以 MIDI_Pendulum 为名输入。

***清单 9-2.*** 摆锤草图代码

/* MIDI Pendulum - Mike Cook Feb 2014
* 发送 MIDI 串行数据，用于磁簧开关传感器
*/

#include "Defines.h" #A

// #define MIDI_TEST // 取消注释此行以进行测试，将数据格式化为串行监视器显示

void setup() {

// 设置 I/O 引脚状态：
clearNotes(); // 移除所有正在播放的音符并清零数组
for(int i = 0; i<maxSensors; i++){ // 初始化传感器输入
pinMode(sensor[i],INPUT);
sensorLast[i] = digitalRead(sensor[i]);
}

// 设置串行 / MIDI
#ifdef MIDI_TEST
Serial.begin(9600); // 调试速度
#else
Serial.begin(31250); // MIDI 速度
#endif
programChange(0xc0, 14); #B
}

//********************* 主循环 ***********************************

void loop() {
int val;
for(int i = 0; i<maxSensors; i++){ // 扫描传感器输入
val = digitalRead(sensor[i]);
if( val != sensorLast[i]) {
doSensor(i,val);
sensorLast[i] = val;
}
}
} // 结束循环函数

//********************* 函数 ***********************************



void doSensor(int s, int v) { #C
if( v == LOW ) { // 如果传感器闭合
if(v == bankchangeSensor) { // 并且是库切换传感器
stopNotes(); // 循环切换传感器/音符映射库
bank++;
if(bank == 4) bank = 0;
changeLED();
}

// 播放一个音符
noteSend(0x90, note[s][bank], 0x60);
notePlaying[s] = note[s][bank];
changeLED(); // 更改 LED 颜色
}
else{ // 传感器释放
noteSend(0x80, note[s][bank], 0x00); // 关闭音符
notePlaying[s] = 0;
}
}

void changeLED(){
static int toggle = 0;
// 根据库切换 LED
analogWrite(redLED, bankColourR[((bank << 1) + toggle)]); #D
analogWrite(greenLED, bankColourG[((bank << 1) + toggle)]); #D
analogWrite(blueLED, bankColourB[((bank << 1) + toggle)]); #D
toggle ^= 1; // 下次切换颜色 #E
}

#ifdef MIDI_TEST

// 这是一个测试，因此格式化数据以便在串行监视器中查看
void noteSend(byte cmd, byte data1, byte data2) {
cmd = cmd | char(midiChannel); // 合并通道号
Serial.print(((cmd >> 4) & 0xf), HEX); // 防止显示前导 F
Serial.print((cmd & 0xf), HEX);
Serial.print(" ");
Serial.print(data1, HEX);
Serial.print(" ");
Serial.println(data2, HEX);
}

// 改变音色
void programChange(byte cmd, byte data1) {
cmd = cmd | char(midiChannel); // 合并通道号
Serial.print(((cmd >> 4) & 0xf), HEX); // 防止显示前导 F
Serial.print((cmd & 0xf), HEX);
Serial.print(" ");
Serial.println(data1, HEX);
}



#else

// 非测试模式，因此将数据发送到 MIDI
void noteSend(byte cmd, byte data1, byte data2) {
cmd = cmd | byte(midiChannel); // 合并通道号
Serial.write(cmd);
Serial.write(data1);
Serial.write(data2);
}

// 改变音色
void programChange(byte cmd, byte data1) {
cmd = cmd | byte(midiChannel); // 合并通道号
Serial.write(cmd);
Serial.write(data1);
}

#endif

// 停止所有音符的播放
void stopNotes() {
for(int i=0;i<16;i++){
if (notePlaying[i] !=0) {
noteSend(0x80, notePlaying[i], 0x00);
notePlaying[i] = 0;
}
}
}

// 停止所有音符播放并初始化数组
void clearNotes() {
for(int i=0;i<16;i++){
noteSend(0x80, note[i][bank], 0x00);
notePlaying[i] = 0;
}
}

#A - 包含你在清单 9-1 中输入的文件
#B - 更改 MIDI 音色 - 此处为钟声，你可以根据自己的喜好更改
#C - 检测到传感器变化时执行此操作
#D - 从数组中选取颜色或其相邻颜色
#E - ^ 运算符是“异或”（XOR）操作，它使此变量在 0 和 1 之间交替。

请注意，此代码包含一些额外的函数来帮助你调试输出。这是通过 `#ifdef MIDI_TEST` 语句切换的。这被称为编译器指令，因为它改变了编译器生成代码的方式。这部分代码会查找名为 `MIDI_TEST` 的标签，只有找到它时，才会编译后续的函数。如果找不到，它会跳转到 `#else` 标签并从那里开始编译，直到遇到 `#endif` 语句。在此程序中，它用于切换一组替代函数，这些函数在串行监视器屏幕上显示 MIDI 代码编号，而不是 MIDI 消息所需的二进制值。使用这些替代函数是通过取消程序开头 `#define MIDI_TEST` 行的注释来触发的。

我的最终乐器如图 9-6 所示。

![](img/index-271_1.jpg)



***图 9-6.** 混沌摆*

MIDI 脚步声



你是否曾想在展览或演出中使用一个巨大的键盘？我需要一个能触发谢泼德音调（Shepard tones）的装置。谢泼德音调是一种著名的听觉错觉，类似于 M.C.埃舍尔石版画中那种永无止境的楼梯视觉错觉，例如 1960 年名为《上升与下降》的版画。在谢泼德音调中，连续的音符似乎不断升高，每个音符都比前一个更高。当然，这只是一个错觉，音调本身保持不变。

变化的只是谐波的混合。我想在“创客嘉年华”上演示这一点，因此制作了 MIDI 脚步控制器。

这个装置大获成功，孩子们绕着圈跑得乐此不疲，就像音调一样，永远跑不到尽头。我还配合声音，让一个球在埃舍尔式的楼梯上上下弹跳（取决于他们奔跑的方向）。我在这里想介绍的是实现这一切的 MIDI 控制器。

**脚踏开关**

如果要制作一个脚踏开关，它必须既灵敏又坚固，因为孩子们看到目标时往往会用力跺脚。你可以购买安防系统中使用的压力垫开关，但对我来说它们有点太大了，而且我喜欢自己动手制作。当然，如果你想直接购买开关，肯定能找到更小的型号。

我制作开关使用的是导电泡沫。这种材料常用于包装带有突出引脚的静电敏感集成电路和电路板，比如 Arduino WiFi 扩展板。

不过，你也可以使用压敏片材；请参见 [`proto-pic.co.uk/pressure-sensitive-`](http://proto-pic.co.uk/pressure-sensitive-conductive-sheet-velostat-linqstat/) [conductive-sheet-velostat-linqstat/](http://proto-pic.co.uk/pressure-sensitive-conductive-sheet-velostat-linqstat/)。该网页还提供了一个 PDF 文件的链接，详细介绍了这种材料的多种用途。

我使用导电泡沫的方法是：在一块木头或中密度纤维板（MDF）上铣出一个凹槽，用于放置一排镀金导线，这些导线由单排 0.1 英寸间距的排针构成。然后，我在上面放一块导电泡沫。当泡沫被踩踏时，它会被压缩，从而降低相邻导线之间的电阻。我从一侧每隔一根引脚切断，另一侧则切断交替的引脚，这样我就可以简单地将每侧的所有导线连接在一起。如图 9-7 所示。

![](img/index-272_1.jpg)

![](img/index-272_2.png)



**切断交替的条带**

**导电**

**泡沫**

**连接交替的条带**

***图 9-7.** 压力传感器脚踏开关*

然后，网格和泡沫垫被普通的塑料包装泡沫包围，以提供一定的机械弹性。整个装置顶部覆盖着一块从旧窗帘样品册中获得的布料。制作开关的各个阶段如图 9-8 所示。

***图 9-8.** 制作脚踏传感器的各个阶段*



从左上角开始，图中展示了为让条带平整放置而进行的板子开槽，然后是条带的接线。左下角是条带被包装泡沫包围，接着将导电泡沫放置在上面。

**脚步原理图**

当有人踩在脚踏开关传感器上时，条带之间的电阻会降低。现在，你需要将其转换为 Arduino 能够理解的信号。

到目前为止，在本书的项目中，我都是使用 Arduino 来实际构建项目。但在我做项目时，情况并非总是如此；我经常将它们构建为独立系统，仅使用处理器和少量元件。如果项目不需要任何 USB 连接，这是一种特别有用的技术。



通信操作中的 USB 接口。如果 USB 仅用于编程和开发阶段，那么使用 USB 转 TTL 串口接口板并在板上安装一个小型排针会更经济。这样你就可以像往常一样对项目进行编程，然后将该接口板用于下一个项目。

使用 Arduino 的原理图很容易，因为要使用的引脚编号显示为 Pin x，而 AT328 芯片电路符号内部的数字是芯片的实际引脚编号。你的 USB 转 TTL 串口接口板可能没有在复位线上串联电容。这允许在编程时发生自动复位。该电容在原理图上显示为与复位线串联；如果你的接口无法实现自动复位，请尝试短接该电容。一个独立的 MIDI 脚步声项目的完整原理图如图 9-9 所示。请注意，它包含一个 5V 稳压器，用于通过 9V 或 12V 外部供电。如果你有 5V 稳压电源，可以完全绕过稳压电路，直接为芯片供电。



+5V

+5V

复位

Gnd

10K

复位

传感器 0 触发

LED

330R

复位

0.1uF

4K7

4K7

传感器 1 触发

LED

330R

TX

传感器 2 触发

LED

330R

RX

Pin0

A5

SLC

传感器 3 触发

LED

330R

RX

A4

SDA

+5V

传感器 4 触发

LED

330R

+5V

ATMEGA 328

传感器 5 触发

LED

330R

编程接口

2K7

传感器 6 触发

LED

330R

电源选择

+5V

传感器 7 触发

LED

330R

BC212

6K8

Pin1

传感器 8 触发

LED

330R

TX

22pF

传感器 9 触发

LED

330R

0.1uF

220R

传感器 10 触发

LED

16MHz

330R

传感器 11 触发

LED

330R

22pF

传感器 12 触发

LED

330R

0.1uF

传感器 13 触发

LED

330R

传感器 14 触发

LED

330R

传感器 15 触发

LED

330R

220R

MIDI OUT

从插座背面看

+5V

+5V

莲花插座

**芯片引脚**

Pin2

100K

**Arduino 引脚**

A

传感器 0

Pin5

Pin3

100R

B

传感器 1

5V1

0.1uF

Pin4

C

传感器 2

音符/CC

传感器 3

A0

传感器 4

16 个莲花插座

传感器 5

A1

传感器 6

MC14051

+5V

传感器 7

0.1uF

电源输入插孔

5V 稳压器

+5V

Vin

Vout

LM7805

电源选择

A

传感器 8

Gnd

0.1uF

4.7uF

4.7uF

B

传感器 9

C

传感器 10

传感器 11

传感器 12

传感器 13

传感器 14

+5V

MC14051

传感器 15

0.1uF

***图 9-9.** MIDI 脚步声项目原理图*

![](img/index-275_1.jpg)



脚踏传感器通过莲花插座连接到电路板，为了简化原理图，接口电路只显示了一次。但是，你需要制作 16 个这样的电路，每个传感器一个。多路复用器芯片输入端的 5V1 齐纳二极管用于保护，以防从地板传感器到设备的长引线上拾取到大的静电电压。它们不影响操作，如果你觉得运气好，可以省略它们。

每个传感器都连接到两个 4051 模拟多路复用器之一的输入端。这些多路复用器的输出连接到模拟输入 A0 和 A1。Arduino 的引脚 2 到 4 控制哪个多路复用器输入被切换到输出。23017 芯片是一个 16 位 I/O 端口扩展器，用于在每个脚踏传感器被触发时提供反馈。如果你不需要 LED 视觉反馈，可以将其从电路中完全移除。

MIDI 输出驱动器与你之前在这本书的其他项目中看到的一样。最后，Arduino 引脚 5 上的开关用于选择发送音符消息还是 CC 消息。图 9-10 显示了我完成的独立系统。LED 安装在设备的盖子上，USB 编程接口位于右上角。

***图 9-10.** MIDI 脚步声独立项目*

脚步声软件

让任何硬件活起来的是软件。虽然脚步落下会改变传感器的电阻，但你只需要关注何时触发 MIDI 消息，因此你需要监测传感器的读数，直到看到某个值低于某个阈值。然后你可以触发一个音符开启消息，或一个值为 127 的 CC 消息。当该传感器的读数高于阈值时，发送相应的音符关闭消息或值为 0 的 CC 消息。



为此，软件必须持续轮流检查每个传感器，并将当前读数与上次获取的读数进行比较，以便做出决策。与上一个项目一样，本项目也分为两个文件。第一个是定义文件，如代码清单 9-3 所示。



***代码清单 9-3.*** MIDI 脚步声项目中的定义文件

// 端口扩展器寄存器

#define IODIR (byte) 0x00 #A

#define IPOL (byte) 0x02 #A

#define GPINTEN (byte) 0x04 #A

#define DEFVAL (byte) 0x06 #A

#define INTCON (byte) 0x08 #A

#define IOCON (byte) 0x0A #A

#define GPPU (byte) 0x0C #A

#define INTF (byte) 0x0E #A

#define INTCAP (byte) 0x10 #A

#define GPIO (byte) 0x12 #A

#define OLAT (byte) 0x14 #A

// IOCON 寄存器中的位

#define BANK (byte) 0x80 #A

#define MIRROR (byte) 0x40 #A

#define SEQOP (byte) 0x20 #A

#define DISSLW (byte) 0x10 #A

#define HAEN (byte) 0x08 #A

#define ODR (byte) 0x04 #A

#define INTPOL (byte) 0x02 #A

// I2C 设备地址

#define ledAddress (0x20 | 0x0) // 触发 LED 指示器输出地址

#define ddrTrigger 0x00000 // 触发指示器 LED 的数据方向寄存器

#define midiChannel (byte)0

// Arduino 引脚分配

const int s0Pin = 2; #B

const int s1Pin = 3; #B

const int s2Pin = 4; #B

const int mux1 = 0; // 模拟端口多路复用器 1 在此读取

const int mux2 = 1; // 模拟端口多路复用器 2 在此读取

const int notesSelect = 5; // MIDI 音符或控制变更

// 变量定义

int currentState[16]; // 传感器当前状态

int lastState[16]; // 传感器上次状态

int threshold = 0x90; #C

int lastLedVal;

#A - 在 23017 端口扩展器中定义寄存器及位名称

#B - 多路复用器选择引脚

#C - 设置判断传感器是否被按下的阈值，请根据您的传感器调整此值

这里我们定义了 23017 端口扩展器的标准寄存器名称和位名称，随后定义了所使用的引脚编号。最后，定义了主代码中使用的变量。



代码的核心部分如代码清单 9-4 所示，应将其输入到 IDE 窗口中的 MIDI_Footsteps 选项卡中。

***代码清单 9-4.*** MIDI 脚步声代码

s

/* Midi Footsteps - Mike Cook 2014 年 2 月

*

* -----------------

* 发送 MIDI 串行数据，用于多路复用压力垫传感器

*

*/

#include <Wire.h>

#include "Defines.h"

char control[16] = { 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31}; #A

// C 大调音阶

char notes[16] = { 48, 50, 52, 53, 55, 57, 59, 60, 62, 64, 65, 67, 69, 71, 72, 74 }; #B

void setup() {

// 设置驱动传感器多路复用器的 I/O 引脚状态：

pinMode(s0Pin, OUTPUT);

pinMode(s1Pin, OUTPUT);

pinMode(s2Pin, OUTPUT);

pinMode(notesSelect, INPUT_PULLUP);

lastLedVal = 0;

// 设置 I2C 设备

Wire.begin(); // 启动 I2C 接口

gpio_write(ledAddress, (MIRROR | ODR)<<8, IOCON);

// 初始化寄存器

gpio_write(ledAddress, ddrTrigger, IODIR); // 设置为输出

gpio_write(ledAddress, 0, OLAT); // 全部关闭

doSensorScan(); // 获取初始状态

saveCurrentState();

Serial.begin(31250); // MIDI 波特率

}

void loop() {

doSensorScan();

#C

lookForChange();

#D

saveCurrentState();

#E

} // 循环函数结束

void doSensorScan() { // 检查所有传感器

for(int i=0; i<8; i++){

digitalWrite(s0Pin, i & 0x1); #F

digitalWrite(s1Pin, (i>>1) & 0x1); #F



digitalWrite(s2Pin, (i>>2) & 0x1); #F

currentState[i] = analogRead(mux1); // 读取 mux1，存入数组前 8 个位置

currentState[i+8] = analogRead(mux2); // 读取 mux2，存入数组后 8 个位置

}

}

void saveCurrentState(){ // 保存当前状态供下次使用

for(int i=0; i<16; i++){

lastState[i] = currentState[i];

}

}

// 阈值变量决定传感器的开/关点

void lookForChange(){

int ledVal = 0;

int ledMask = 1;

for(int i=0; i<16; i++){

if(currentState[i] < threshold) ledVal |= ledMask; #G

ledMask = ledMask << 1;

}

if(lastLedVal != ledVal) { // 状态发生变化

ledMask = 1;

for(int i=0; i<16; i++){



if((ledMask & ledVal) != (ledMask & lastLedVal)){

if((ledMask & ledVal) == 0) {

// 音符关闭

if(digitalRead(notesSelect) ){ #H

midiSend(0xB0, control[i], 0x00); // 关闭控制消息

}

else {

midiSend(0x80, notes[i], 0x00); // 音符关闭

}

}

else{

// 音符开启

if(digitalRead(notesSelect) ){ #H

midiSend(0xB0, control[i], 0x7f); // 开启控制消息

}

else {

midiSend(0x90, notes[i], velocityCalculate(currentState[i]) ); // 音符开启

}

}

}

ledMask = ledMask << 1;

}

// 更新触发 LED

gpio_write(ledAddress, ledVal, OLAT);

}

lastLedVal = ledVal; // 记录 LED 和 MIDI 音符/消息的当前状态

}



byte velocityCalculate(int reading){

int velocity;

velocity = 95; // 默认力度

// velocity = map(reading, 0, threshold, 127, 0); #I

return (byte) velocity;

}

// 发送 MIDI 消息

void midiSend(byte cmd, byte data1, byte data2) {

cmd = cmd | byte(midiChannel); // 合并通道号

Serial.write(cmd);

Serial.write(data1);

Serial.write(data2);

}

// 改变音色

void programChange(byte cmd, byte data1) {

cmd = cmd | byte(midiChannel); // 合并通道号

Serial.write(cmd);

Serial.write(data1);

}

void gpio_write(int address, int data, int reg) {

// 发送输出寄存器地址

Wire.beginTransmission(address);

Wire.write(reg);

// 连接设备并发送两个字节

Wire.write(0xff & data); // 低字节

Wire.write(data >> 8); // 高字节

Wire.endTransmission();

}

#A - 每个脚部传感器要发送的 CC 消息

#B - 每个脚部传感器要发送的音符

#C - 将所有传感器读数读入数组

#D - 检查是否有任何变化并执行相应操作

#E - 保存新读数，供下次循环使用

#F - 选择多路复用器通道

#G - 标记低于阈值的传感器位置

#H - 根据开关状态发送 MIDI CC 或音符消息

#I - 取消注释，使音符开启力度与传感器读数成比例

这里你看到的是两个数组，定义了每个脚部传感器触发时要发送的内容——一个数组用于指定要发送的 CC 消息编号，另一个数组用于指定要发送的音符。实际发送的内容由设备上的音符/CC 开关决定，该开关连接在 Arduino 的引脚 5 上。

主循环 `loop()` 函数的作用是：查看新的传感器读数，将新值与旧值进行比较，如果读数超过了阈值，则发送相应的 MIDI 消息。最后，它将最新的读数复制到一个数组中，以便在下一次循环中与新的数据进行比对。用于发送 MIDI 消息和写入端口扩展器的函数与其他项目中的相同。

由于这些是模拟传感器，你可以利用其返回的模拟数据做一些事情。`velocityCalculate` 函数中已经开始了这方面的初步实验。该函数获取实际读数，并将音符开启消息的力度映射为与读数成反比。目前这个方案并不太成功，因为一旦传感器读数低于阈值，音符就会被触发。与处理器的速度相比，读数下降到最低值需要相对较长的时间，因此你获得的力度范围非常小。必须再次选择该传感器并反复读取，直到读数稳定（即连续两次读取结果相同）。这样，该读数才能为你提供更广泛的力度分布。正如他们所说，我将把这个作为练习留给读者。

不过没关系。如果你想制作一个巨型键盘、一个音乐楼梯，或者任何其他涉及音乐和脚部的项目，MIDI 脚步声项目都值得一看。如果你对本章开头提到的谢泼德音调感兴趣，有一个 PD（Pure Data）补丁可以生成它们。只需在 PD 的帮助浏览器中查找即可（Pure Data ➤ audio.examples ➤ D09.shepard.tone.pd）。

踏出炫彩舞步

这个项目有一个快速的扩展，可以将其变成完全不同的东西。



每个脚部传感器都可以替换为光传感器，更具体地说，是光敏电阻。

这将制作出一个光触发的乐器或控制器。

实现这一目标的最佳方法是使用台灯照亮传感器，然后通过在手在传感器上方挥舞并投下阴影来演奏乐器。阴影会增加光敏电阻的阻值，传感器读数也会随之上升。这意味着你需要切换乐器的工作模式。简单的方法就是交换音符开启和音符关闭的 MIDI 信息。你还需要调整阈值。

MIDI 钟琴

本章前两个项目是关于使用 Arduino 作为控制器来触发声音，而接下来的两个项目则是关于使用 Arduino 创建乐器来实际生成声音。

我在 1993 年为 BBC 电脑创建了 MIDI 钟琴项目，后来将其改编为适用于 Arduino 和 MIDI 的版本。然而，我使用的一些电子元件已经过时，因此我决定为本书重新设计它。多年来，这个项目一直非常受欢迎，我仍然会收到想要制作它的人发来的电子邮件。

我利用了 Arduino 的快速实时处理能力来简化电子电路，并使用了现代达林顿驱动 IC。有些人会说这是一种木琴，但他们错了。木琴敲击的是木块或木条，而钟琴敲击的是金属条。

这种乐器的基础是儿童玩具。有些玩具使用的是未经调音的弯曲金属片，但你可以找到便宜的调音乐器。其思路是取一个这样的玩具，在每个音符的金属条下方安装一个电磁铁，并在激活时让电磁铁敲击金属条。图 9-11 展示了该乐器。

***图 9-11.** MIDI 钟琴*

![](img/index-281_1.jpg)



电磁铁

电磁铁本质上是在其核心中带有铁芯棒的电磁体。当电磁铁通电时，会产生磁场，将铁芯棒拉入核心。当电流切断时，磁性消失，铁芯棒在重力或弹簧的作用下恢复到原始位置。如果在铁芯棒上安装一个小直径的延伸杆，那么铁芯棒被拉入核心的动作会导致这个延伸杆从另一端推出。这种类型的电磁铁被称为*推拉式电磁铁*，正是本项目所需的那种。

在为本项目寻找电磁铁时，还需要指定其他几个重要事项。

首先是电压。你需要一个 12V 或更低电压的电磁铁，但电流要尽可能低，无论如何必须低于 400mA，以便驱动 IC 能够处理。另一个需要关注的主要参数是行程。它表示电磁铁激活时铁芯棒推出的距离。这个距离不必太长，但如果太短，你可能难以将其安装在音符金属条下方。电磁铁并不特别昂贵，但请记住，本项目需要八个，所以总成本会累积起来。

本项目的难点在于电磁铁的机械安装。我使用了一块*有机玻璃*（在英国称为*Perspex*），用螺栓固定在乐器底部。这样在有机玻璃板和音符金属条之间就留下了一个间隙，我可以用安装螺母将电磁铁固定在其中。在此之上，我放置了一个螺丝挡块，以防止铁芯棒掉落。在挡块和螺母之间，我放了一块泡沫，以减少铁芯棒从断电电磁铁中落下时的撞击声。如图 9-12 所示。

***图 9-12.** 电磁铁安装*



为了完成整体结构，我用厚角铝制作了端部构件，以便为电磁铁留出足够的空间，使其能够脱离桌面。

MIDI 钟琴原理图



本项目的电路原理图是本书中最简单的之一。只需一块 UNL2803 芯片即可。这是一款达林顿驱动器，通过它可将电流吸入地线。它内置了用于线圈的**反电动势**保护二极管；这些二极管的公共端位于引脚 10，只需连接到外部 12V 电源即可。请注意，这本身并非电源连接；它仅用于抑制当电流从螺线管断开且磁场崩溃时产生的反向电压尖峰。完整电路原理图如图 9-13 所示。

ULN2803

螺线管

12V 电源

Arduino

C

D

E

F

G

A

B

C

+

带 MIDI 扩展板

引脚 2

引脚 3

引脚 4

引脚 5

引脚 6

引脚 7

引脚 8

引脚 9

Gnd

***图 9-13.** MIDI 钟琴电路原理图*

如果你想增加一点额外的炫酷效果，或者至少有点东西可看，你可以在每个线圈两端（即与线圈并联）连接一个 LED 和电阻，这样当线圈通电时 LED 就会亮起。

我将 MIDI 输入电路和 ULN2803 螺线管驱动器搭建在一块条板（strip board）上，并将其安装在一块铝制端板上。然后 Arduino 板像反向扩展板一样安装在其顶部。如图 9-14 所示。

![](img/index-283_1.jpg)



***图 9-14.** Arduino 安装方式*

请注意，Arduino 的引脚间距使得在使用普通条板时必须采取特殊措施才能适配。

**MIDI 钟琴软件**

项目的最后一部分是软件，这里有一段巧妙的编程，使得硬件得以简化。我最初的电路使用单稳态触发器来控制螺线管的脉冲宽度。这需要一个带使能输入的驱动芯片。通过在软件中控制螺线管脉冲的持续时间，我就可以仅使用一个简单的达林顿驱动器。

你在第 [4 章](http://dx.doi.org/10.1007/978-1-4842-1721-4_4)的许多 MIDI 处理程序中已经见过这种技术。

基本上，MIDI 音符开（note on）消息会触发一个螺线管，同时系统时间的当前值会被记录在一个数组中，该数组的位置与音符相对应。然后，在每个循环开始时，检查系统时间，看是否到了关闭某个螺线管的时间。螺线管脉冲的长度可以通过单个变量设置。本项目的完整代码如清单 9-5 所示。

***清单 9-5.*** MIDI 钟琴 Arduino 代码

/* Midi Glock - Mike Cook 2014 年 2 月

* 监听 MIDI 串行数据并为单个音符触发螺线管

*/

byte incomingByte;

byte note;

byte velocity;

int state = 0; // 状态机变量

byte baseNote = 60; // 最低音符 #A



// 使用不同的 baseNote 值来选择 MIDI 八度

// 24 对应八度 1 -- 36 对应八度 2 -- 48 对应八度 3 -- 60 对应八度 4

// 72 对应八度 5 -- 84 对应八度 6 -- 96 对应八度 7

// 仅演奏 C 大调的音符（即无升号或降号）定义引脚编号：

byte playArray[] = { 2, 0, 3, 0, 4, 5, 0, 6, 0, 7, 0, 8, 9 }; #B

int channel = 0; // MIDI 通道

unsigned long noteOnTime[13]; #C

unsigned long firingTime = 40; // 螺线管保持通电时间

void setup() {

for(int i =0 ; i<13; i++){

if(playArray[i] !=0){

pinMode(playArray[i],OUTPUT); // 将螺线管引脚声明为输出

digitalWrite(playArray[i], LOW); // 设置为关闭状态

}

}

Serial.begin(31250); // 以 MIDI 波特率启动串口

}

// 循环：等待串行数据，并解释消息

void loop () {

for(int offCheck = 0; offCheck < 13; offCheck++){ #D

if((noteOnTime[offCheck] != 0) && (millis() - noteOnTime[offCheck] > firingTime) ){ #D

noteOnTime[offCheck] = 0; #D

if(playArray[offCheck] !=0) digitalWrite(playArray[offCheck], LOW); #D

}

}

// 检查是否有新数据到达

if (Serial.available() > 0) {

// 读取传入的字节：

incomingByte = Serial.read();

switch (state){

case 0:

// 查找状态字节、我们的通道、音符开

if (incomingByte== (144 | channel)){

state=1;

}

// 考虑后续模式

if(incomingByte< 128){

// 使用上次相同的 noteDown

note=incomingByte;

state=2;

}

case 1:

// 获取要演奏的音符

if(incomingByte < 128) {

note=incomingByte;

state=2;

}



else{

state = 0; // 重置状态机，因为这应该是一个音符编号

}

break;

case 2:

// 获取力度值

if(incomingByte < 128) {

playNote(note, incomingByte); // 触发螺线管

}

state = 0; // 重置状态机以重新开始

}

}

}

void playNote(byte note, byte velocity){

byte playPin;

if(velocity != 0) { // 仅当力度非零时触发螺线管

// 由于我们无法演奏所有音符，因此只处理部分音符

if(note >= baseNote && note <= (baseNote + 13)){

playPin = playArray[note - baseNote]; // 获取介于 2 和 9 之间的引脚编号

if(playPin != 0) { // 如果是音阶中的音符

digitalWrite(playPin, HIGH); // 如果是我们的音符之一，则演奏它

noteOnTime[note - baseNote] = millis(); // 记录打开音符的时间

}

}

}

}

#A - 从中央 C 开始，更改此值以改变八度

#B - 零表示不演奏此音符

#C - 螺线管首次通电的时间

#D - 检查是否需要关闭任何螺线管

`baseNote` 变量定义了钟琴将响应的八度；这里，我使用中央 C 作为最低音符。你可以轻松更改此值，以改变哪些 MIDI 消息会触发螺线管，但显然这不会改变钟琴实际发出的音符。`playArray` 变量定义了哪些引脚触发螺线管。请注意，对于 C 大调音阶，有些音符（升号和降号）是你不想演奏的。这些音符在数组中被标记为引脚编号 0。

传入消息的状态机是我在本书中多次使用过的，这里不再赘述。最后，`playNote` 函数通过从 `baseNote` 变量中减去需要演奏的音符来生成 `playArray` 的索引，并在检查结果引脚是可演奏的（非零）之后，将该引脚置为高电平，并记录该事件发生时的系统时间。

对于一个只演奏单一音阶单一八度的乐器来说，挑战在于找到适合演奏的乐曲。幸运的是，你可以在针对初学者和幼儿的音乐书中找到不少这样的曲子。

我曾见过这个想法被扩展到 88 个音符，每个音条由单独的塑料槌敲击！更有甚者，还有两套这样的装置；那真是一个令人叹为观止的景象（和声音）。

![](img/index-286_1.jpg)



**MIDI 敲击器**

本章的最后一个乐器是一件打击乐器——MIDI 敲击器。虽然你可以使用钟琴的技术用螺线管敲击物体，但更好的方法是使用*伺服机构*，简称*舵机*。其理念是，你可以用任何东西制作打击乐器，用一组舵机敲击各种物体，比如灭火器、饼干罐、烹饪锅，甚至鼓和镲。这一切都由你的 MIDI 音序器编排，音符编号定义使用哪个舵机，音符的力度值定义舵机转动的角度。因此，理解这个乐器的关键在于理解舵机。

**舵机**

舵机电机广泛用于控制模型飞机和电子动画；然而，舵机并非简单的电机，而是一个完整的电子子系统。它有一个带减速齿轮的电机来驱动转轴，还有一个电位器，通过读取电位器的值来监测转轴的位置。舵机组件内部集成了电子电路，确保转轴的位置与输入信号设定的角度相匹配。该输入信号通常是脉冲位置调制（PPM）信号。



幸运的是，Arduino 有一个库可以在任意引脚上生成 PPM 信号。这让你能够轻松设定舵机所需的角度。如果你将该角度提供给库函数调用，舵机会朝该角度移动，并在到达时停止。这是最理想的情况；但实际情况往往没那么简单。

首先，大多数舵机的运动角度是受限的，如果你发送的信号超出该范围，它们会撞到限位挡块。反复这样做可能会损坏舵机。舵机需要消耗大量电流，几乎总是需要独立的电源。它们还会产生大量电气噪声或干扰。这种干扰可能严重到导致 Arduino 复位或行为异常。最后，典型的业余舵机设计工作电压为 6.5V，这个电压并不十分友好。虽然你可以在 5V 电压下运行它们，但在此电压下无法获得全速和全功率。

舵机有多种尺寸。它们根据能产生的扭矩大小来分类，价格范围也极广——从几美元到数千美元不等。大多数业余舵机的价格在 5 到 50 美元之间。绝大多数舵机的电气连接方式相同——只有三根线：地线（黑色）、电源线（红色）和控制线（黄色），并且它们几乎都使用相同的 0.1 英寸间距三针插座。较小、较便宜的舵机由于使用塑料齿轮，磨损速度肯定会更快。金属齿轮的使用寿命会长得多，但如果你频繁使用这套系统，请做好烧坏一些舵机的准备。一个典型的业余舵机如图 9-15 所示。

电源

地线

信号

***图 9-15.** 一个典型的业余舵机*



MIDI 敲击器原理图

这个乐器的电路相当简单。它由连接到 Arduino 的舵机以及一个用于指示每个舵机有动作的 LED 组成，如图 9-16 所示。我还在这个项目中加入了一个 MIDI 活动 LED。其思路是，当接收到该乐器所设置通道的 MIDI 信息时，即使音符编号不在舵机范围内，这个 LED 也会闪烁。

舵机电源 6.5V

L1

电源插孔

1 至 10 mH

5V

舵机电源

5V

+5V

-

ARDUINO

330R

0.1uF

220uF

引脚 5

LED 0

舵机 0

+

信号

引脚 2

330R

引脚 6

LED 1

-

舵机 1

+

信号

330R

引脚 3

引脚 A4

LED 2

-

舵机 2

+

330R

信号

引脚 A3

LED 3

引脚 4

-

330R

舵机 3

+

引脚 11

LED 4

信号

引脚 8

330R

-

引脚 12

LED 5

舵机 4

+

信号

引脚 9

330R

引脚 13

LED 6

-

舵机 5

+

330R

信号

引脚 10

引脚 A2

LED 7

-

舵机 6

+

330R

引脚 7

MIDI

信号

引脚 A0

活动

-

5V

舵机 7

+

程序

680R

开关

信号

引脚 A1

引脚 0 RX

1N1418

6N139

220R

MIDI 输入

从插座背面看

***图 9-16.** MIDI 敲击器原理图*

右下角展示了 MIDI 输入电路，正如你在本书中多次看到的那样。

这里有八个 LED，通过 Arduino 的电流吸收方式供电，左侧是八个舵机。这些舵机的输入信号来自 Arduino，并且其地线与 Arduino 的地线共用。这些舵机的电源来自外部电源，通过一个电感器连接到电源插孔，以增强干扰抑制。电感器的值并不关键。还有两个电容——一个小陶瓷电容和一个大电解电容——用于辅助去耦。



电源插孔应连接到具有适当电压和电流额定值的电源。你可能无法找到电流能力足以驱动你手头特定型号舵机的电源，在这种情况下，你应该将正极电源分成两组或更多组舵机，每组配备自己的电感器、电容和电源插孔。

如果你找不到输出电压合适的电源，那么你可以自己搭建一个稳压器。


遗憾的是，输出为 6.5V 的固定电压稳压器非常少见。你可以使用可调稳压器（如 LM317）来制作一个 6.5V 输出。图 9-17 所示的电路 就是这样一个稳压器，它应该能提供略低于 1.5A 的电流。330R 电阻控制着输出电压，要调高电压，只需增大该电阻值。如果你只想将电压略微调高一点，可以串联一个额外的 10R

电阻，使总阻值达到 340R，这是精确输出 6.5V 的理论值。当然，100R 电阻的容差可能意味着实际需要的阻值会高于或低于此值。有时，这个 330R 电阻会被一个 470R 左右的骨架式电位器取代，然后通过调节它来获得精确的电压。

根据输入电压的不同，你可能需要在 LM317 上加装散热片。

LM317

输入

输出

+

电源插孔

调节

100R

4.7uF

0.1uF

4.7uF

0.1uF

6.5V

舵机电源

330R

-

***图 9-17.** 一个 6.5V 稳压电路*

我建议你先让一个舵机工作起来，然后逐个添加其他舵机，同时密切关注电流和散热情况。对于电流需求较大的大型舵机，你可能需要搭建两个或更多这样的电路。记住，要将所有这些电路的地线连接在一起，但切勿将火线连接在一起。如果你愿意，系统中使用的舵机数量可以少于八个。

MIDI Beater 软件

该软件应监控输入，寻找音符开和音符关的 MIDI 消息，并将舵机移动到音符开力度值所指定的角度。这将舵机的运动范围限制在 0 到 127 度之间，这对大多数舵机来说都适用，尽管有些舵机的角度范围甚至更窄。然而，大多数情况下，你不会希望舵机摆动幅度过大，因为从发出指令到舵机到达指定角度需要时间。因此，最好能对复位角度（即音符关角度）以及音符开角度进行某种控制。

这可以通过使用音符关力度值来实现，但对于那些使用力度值为零的音符开消息来充当音符关消息的系统，这种方法效果不佳。因此，我决定实现复位角度的方法是为每个舵机关联另一个音符编号，用于定义音符关角度。

这些影子音符编号只需发送一次，Arduino 就会将音符开力度值保存为音符关的舵机位置。当你初始化音符关位置数组时，可以在软件中预定义默认的音符关位置。代码清单 9-6 所示 是你需要的 Arduino 代码。



***代码清单 9-6.*** MIDI Beater Arduino 代码

// MIDI Beater by Mike Cook Feb 2014

#include <Servo.h>

Servo beatServo[8]; // 创建舵机对象来控制舵机

byte midiActivity = 7; // 活动指示灯

byte servoPin[] = {2, 3, 4, 8, 9, 10, 14, 15}; // 定义舵机连接的引脚 byte ledPins[] = {5, 6, 18, 17, 11, 12, 13, 16}; // 定义 LED 连接的引脚 byte servoPos[] = {0, 0, 0, 0, 0, 0, 0, 0}; // 用于判断 LED 应亮还是灭 byte servoOffPos[] = {0, 0, 0, 0, 0, 0, 0, 0}; #A byte lowestServo = 48; #B

byte lowestServoOff = 28; #B

int channel = 0;

void setup()

{

for(int i =0; i<8; i++){

beatServo[i].attach(servoPin[i]);

pinMode(ledPins[i], OUTPUT);

digitalWrite(ledPins[i], HIGH); // 关闭 LED

}

for(int i =0; i<8; i++){

beatServo[i].write(servoOffPos[i]); #C

}

pinMode(midiActivity, OUTPUT);

digitalWrite(midiActivity, HIGH); // 关闭 "MIDI for us" 指示灯

Serial.begin(31250); // 用于 MIDI

}

void loop()

{

checkMIDI();

}

void checkMIDI() { #D

static int state=0;

static boolean noteDown = LOW;

static byte note;

byte incomingByte;

if (Serial.available() > 0) {

// 读取传入的字节：

incomingByte = Serial.read();

switch (state){

case 0:

// 查找状态字节、我们的通道、音符开

if (incomingByte == (144 | channel)){

noteDown = HIGH;

state=1;

}



// 查找状态字节、我们的通道、音符关

if (incomingByte == (128 | channel)){



noteDown = LOW;

state=1;

}

if( ((incomingByte & 0xf) == channel) && (state == 1)) // 点亮指令，为我们点亮 MIDI 指示灯
digitalWrite(midiActivity, LOW); // 打开 MIDI 指示灯

else

digitalWrite(midiActivity, HIGH); // 关闭 MIDI 指示灯

break;

case 1:

// 获取要演奏或停止的音符

if(incomingByte < 128) {

note=incomingByte;

state=2;

}

else{

state = 0; // 重置状态机，因为此处应为音符编号

digitalWrite(midiActivity, HIGH); // 关闭 MIDI 指示灯

}

break;

case 2:

// 获取力度值

if(incomingByte < 128) {

playNote(note, incomingByte, noteDown); // 转动舵机

}

state = 0; // 重置状态机至起始状态

digitalWrite(midiActivity, HIGH); // 关闭 MIDI 指示灯

}

}

}

void playNote(byte note, byte velocity, int down){

byte index = note - lowestServo;

// 如果'Note ON'指令的力度值为 0，则将其视为音符关闭

if ((down == HIGH) && (velocity == 0)){

down = LOW;

}

if(note>= lowestServo && note < lowestServo + 8){ // 音符是否在我们的舵机范围内
if(down == LOW) velocity = servoOffPos[index]; // 将其设为关闭位置

beatServo[index].write(velocity); // 使舵机移动到力度值对应的角度

if(velocity > servoPos[index])

digitalWrite(ledPins[index], LOW);

else

digitalWrite(ledPins[index], HIGH);

servoPos[index] = velocity;

}



else { // 设置关闭位置

if( (note>= lowestServoOff) && (note < (lowestServoOff + 8)) ){ #E

if(down == HIGH)servoOffPos[note - lowestServoOff] = velocity; #F

}

}

}

#A - 用于音符关闭指令时舵机角度的数组

#B - 定义最低舵机对应的音符和影子音符编号

#C - 起始位置，将舵机移动到关闭点

#D - MIDI 输入状态机

#E - 是否在我们的关闭位置控制范围内

#F - 保存音符关闭位置

对于跟随本书项目至此的读者来说，这段代码应该很熟悉。许多相同的函数反复出现，尽管做了细微修改。在这里，`playNote`函数被修改为驱动舵机。在检查音符编号是否在我们为舵机指定的范围内之后，`beatServo[index].write(velocity)`命令舵机移动。或者，如果音符在影子音符编号范围内，则力度值仅被保存在定义音符关闭位置的数组中。

如果你想要更大的角度范围，可以通过将接收到的力度值加倍来实现，但这会牺牲精度。我认为你不太可能需要这样做。

**MIDI 敲击器实战**

要使用该系统，首先需要将舵机定位在你想要敲击的物体上方，并在舵机臂上固定某种敲击物。我发现，如果舵机与敲击器之间的连接具有一定的弹性，发出的声音会好得多。我最成功的方案之一是将旧电脑鼠标的滚球包裹在用螺旋金属丝（用于装订册子的那种）制成的弹簧中。这样，球在撞击铁盒后会产生一定的弹跳。使用夹具和支架会大大简化操作；在制作永久性装置之前，最好先搭建一个临时方案。

尝试用不同的物体敲击不同的目标非常有趣，也为想象力和创造力留下了广阔的空间。

要驱动它，你需要在钢琴卷帘模式下设置一个 MIDI 音序器。在这里，音符以块状显示，块的长度代表音符的时长。你需要调整这个时长，以便舵机有足够的时间完成敲击。如果舵机需要移动太远才能完成敲击，那么从触发音符到听到敲击声之间就会存在延迟。如果音符太长，两个物体接触时间过长，声音就会被闷住。通过仔细设置音符的开启时间和返回位置角度，你可以从同一个物体上发出多种不同的敲击声。关键在于不断尝试。

你并不局限于音乐制作。我有一个朋友制作了一个版本，每当收到带有特定话题标签的推文时，它就会演奏一段鼓点滚奏。实际上，不同的话题标签会触发不同的序列。

**总结**

好了，本书的第一部分到此结束。你已经了解了如何使用 Arduino 制作乐器或控制器。你学习了标准消息——包括 MIDI 和 OSC——以及如何使用 Arduino 来处理这些消息。你看到了简单和复杂的项目，我希望这已经激起了你动手实验的兴趣。

在本书接下来的两个部分中，你将看到 Arduino 如何通过合成或处理现有声音来产生各种类型的声音。还有更多精彩内容等着你。

**第二部分**

**生成波形**

本书的第二部分探讨了 Arduino 直接生成声音的方式。我们将深入研究波形计算和音调生成的技术。通过使用查找表，我们可以生成复杂的波形并创造出一些独特的声音。

