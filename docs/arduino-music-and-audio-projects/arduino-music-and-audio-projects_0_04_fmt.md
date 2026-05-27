# 第 4 章 MIDI 操控

本章涵盖
- MIDI 操控
- 双轨和三轨录音
- 三和弦的自动生成
- MIDI 琶音器
- 延迟和回声
- MIDI 循环踏板

在上一章中，你了解了各种可用的 MIDI 消息。现在是时候施展一些魔法，操控 MIDI 来实现一些时髦的技巧了。你在本章中将要做的项目都具有相同的整体结构：它们查看传入的 MIDI 消息，然后对它们进行一些操作。这基本上涉及修改消息，然后输出修改后的内容。通过简单地在音符消息经过时加上或减去一个数字，你可以移调该音符，或者你可以保留该消息并在稍后发送，甚至重复发送一条 MIDI 消息。通过这种方式可以获得多种多样的音乐效果，毫无疑问，你也可以想出自己独特的新点子来实现。

## MIDI 设置

本章中的项目会拦截来自键盘或其他 MIDI 乐器的 MIDI 数据，在将其传递出去之前对其进行一些处理。因此，你需要一个带有 MIDI 输入和输出的 Arduino 系统。你在第 2 章看到的 MIDI 扩展板非常适合这类用途。基本配置如图 4-1 所示。

![图 4-1. 两种基本的 MIDI 设置](http://dx.doi.org/10.1007/978-1-4842-1721-4_2)
图 4-1 显示了两种可能的设置。两者都有一个 MIDI 键盘向 MIDI 扩展板输出标准 MIDI 信号。在上面的配置中，MIDI 扩展板连接到音源模块，进而连接到音频放大器和扬声器。这非常适合现场表演，并且完全独立于任何计算机。下面的配置显示 MIDI 扩展板的输出通过 USB/MIDI 线或接口连接到计算机或笔记本电脑。这两种配置都需要一个带有传统 MIDI 输出的键盘。

如今许多较便宜的键盘只有 USB 输出；使用这类键盘时，你需要采用不同的配置。正如我们在第 2 章中看到的，Arduino 或 Teensy 可以被设置为充当 USB HID MIDI 设备，所以如果你对 USB 了解不多，你可能会认为可以直接将键盘连接到这些设备之一。不幸的是，USB 设备有两种类型：主机和客户端。主机设备基本上就是你的计算机或笔记本电脑所扮演的角色；它是控制和收集 USB 客户端设备信息的设备。客户端设备有时被称为从设备。它们的工作是表现得像一个 USB 设备，并响应主机发送的请求。因此，虽然制作一个表现得像客户端的系统相对容易，但表现得像主机则要复杂得多。

这样做的结果是，你不能将键盘直接插入 Arduino 或 Teensy，因为它们很难被设置成主机。因此，要解决这个问题，你需要使用另一种类型的配置，即首先将键盘通过 USB 连接到计算机，然后将其路由到 USB/MIDI 接口或支持 USB HID MIDI 的 Arduino 或 Teensy。这也包括使用普通 Arduino 并在计算机上运行像 Hairless 这样的辅助程序的情况。这两种配置如图 4-2 所示。

![图 4-2. 两种 USB 键盘设置](http://dx.doi.org/10.1007/978-1-4842-1721-4_2)
同样，上面的配置非常适合现场工作，尽管需要带着笔记本电脑去演出。下面的配置最适合录音或与 Ableton Live 等其他程序交互。这些配置的唯一缺点是，你必须将键盘路由到 MIDI/USB 转换器或 MIDI USB 设备 HID 设备。具体实现方式取决于你计算机上的 MIDI 软件，但操作流程与你系统中其他 MIDI 路由设置完全相同。例如，使用 Hairless 应用时，你需要将键盘路由至 Arduino 的 MIDI 输入接口，并将 Hairless 的 MIDI 输出路由至你的音源模块或 DAW（数字音频工作站）。

我曾尝试在 GarageBand 中使用这种配置，但会遇到各种困难。这是因为 GarageBand 对 MIDI 的处理能力有限。最终我陷入了无限循环，输出音符触发了输入音符，形成了一种 MIDI 啸叫。通过 PD 这类语言进行路由则要容易得多。

不过，最简单的方法是使用 MIDI 跳线盘应用（`http://notahat.com/midi_patchbay/`）。该应用允许你轻松设置哪个 MIDI 输入或输出对应哪个设备。如果你使用的是运行 OSX 10.8 或更高版本的 Mac，双击后可能会收到提示，称该应用来自未识别的开发者且无法运行。幸运的是，有一个简单的解决方法：点击图标并选择“打开”，然后在弹出的对话框中绕过运行限制即可。

虽然无法让 Arduino 充当 USB 主机直接连接 USB 键盘，但可以让其他处理器充当主机，再将其连接到 Arduino。为此，市面上有多种所谓的 USB 主机扩展板，可连接在键盘与 Arduino 之间，替代图 4-2 中所示的笔记本电脑。其中一款流行的扩展板由 Circuits@home (`http://www.circuitsathome.com`) 制造。他们提供两个版本：全尺寸 5V 系统和微型 3.3V 系统。虽然没有现成的 MIDI 示例，但 Xbox USB 接口可作为 MIDI 主机使用。

## 双轨录音

你能实现的最简单效果是双轨录音，即每当一个输入音符开或音符关消息在另一个通道上重复时，就会产生这种效果。该通道可以播放相同的音色，也可以是另一个互补音色。这样做的一个风险是可能产生镶边效果，导致整体声音不自然（当然，这未必不受欢迎）。克服此效果的一种方法是为重复的声音添加一点延迟，但这需要采用不同的编程方法，我将在本章后面介绍。

### 基础双轨录音

实现双轨录音的 Arduino 草图概念上很简单：只需读取每个传入的字节，并在输出端重复它。然后监控输入流中的音符开和音符关消息，一旦发现，就将该音符发送到下一个通道。使用 Arduino 和 MIDI 扩展板实现此功能的代码如清单 4-1 所示。

**清单 4-1.** 扩展板双轨录音

```c
/* MIDI 双轨录音 - Mike Cook
 * -----------------
 * 监听 MIDI 音符开/关数据，
 * 并在下一个轨道上播放
 */

// 变量设置
boolean noteDown = LOW;
byte channel = 0; // 要响应的 MIDI 通道（此处为通道 1）
// 修改此值以更改通道号
// MIDI 通道 = 'channel' 中的值 + 1

// 设置：声明输入输出并启动串口
void setup() {
  Serial.begin(31250); // 以 MIDI 波特率启动串口
}

// 循环：等待串口数据并解释消息
void loop () {
  checkIn(); // 检查输入是否有数据到达
}

void checkIn(){
  static byte note = 60;
  static byte state=0; // 状态机变量 0 = 等待命令
                       // : 1 = 等待音符 : 2 = 等待力度

if (Serial.available() > 0) {
    // 读取传入的字节：
    byte incomingByte = Serial.read();
    Serial.write(incomingByte); // 充当 MIDI THRU

switch (state){
      case 0:
        // 查找状态字节、本通道、音符开
        if (incomingByte == ( 0x90 | channel)){ // 仅读取一个通道
          noteDown = HIGH;
          state=1;
        }
        // 查找状态字节、本通道、音符关
        if (incomingByte == (0x80 | channel)){ // 仅读取一个通道
          noteDown = LOW;
          state=1;
        }
        // 查找任何触后或程序消息
        if ((incomingByte & 0xE0) == 0xC0){
          state=4; // 仅等待数据
        }
        // 查找任何控制或复音触后
        if ((incomingByte & 0xE0) == 0xA0){
          state=3; // 仅等待两个字节的数据
        }
        // 查找任何弯音轮或通道模式数据
        if ((incomingByte & 0xF0) == 0xA0 || (incomingByte & 0xF0) == 0xB0){
          state=3; // 仅等待两个字节的数据
        }
        break;

case 1:
        // 获取要播放或停止的音符
        if(incomingByte < 128) {
          note=incomingByte;
          state=2;
        }
        else {
          state = 0; // 重置状态机，因为此处应为音符编号
        }
        break;

case 2:
        // 获取力度
        if(incomingByte < 128) {
          doNote(note, incomingByte, noteDown);
        }
        state = 0; // 重置状态机以重新开始
        break;

case 3: // 要丢弃的两个字节中的第一个
        state = 4; // 下一个要丢弃的字节
        break;

case 4: // 要丢弃的数据
        state = 0; // 重置状态机
    }
  }
}

void doNote(byte note, byte velocity, int down){
  // 如果 '音符开' 命令的力度为 0，则将其视为音符关
  if ((down == HIGH) && (velocity == 0)){
    down = LOW;
  }
  // 发送此音符消息
  if(down == LOW) noteSend(0x80,note,velocity); // 音符关
  else noteSend(0x90,note,velocity); // 音符开
}

void noteSend(byte cmd, byte data1, byte data2) {
  cmd = cmd | byte((channel +1) & 0xf); // 下一个通道号
  Serial.write(cmd);
  Serial.write(data1);
  Serial.write(data2);
}
```

*注：*
- 用于跨多个字节读取 MIDI 消息的状态机
- 这是第一个字节，因此查看它可能是什么类型的消息
- 音符消息中的第二个字节是音符编号
- 第三个字节是力度 - 现在我们拥有了完整的音符消息
- 我们不感兴趣的多字节消息，因此仅让数据通过

代码的主体部分在 `checkIn()` 函数中，该函数依次读取每个字节，并锁定本通道的音符开和关消息。一旦找到，只需在下一个通道上输出该音符即可。代码并非简单地将通道加一，而是在函数中加一后，将结果与 `0xf` 进行按位与运算。这确保了通道的正确循环。也就是说，如果你设置系统响应的通道是最高通道 15（MIDI 通道 16），加一后会产生一个五字节长的数字，会干扰字节的消息部分。按位与运算仅保留通道编号的低四位，清除其余位。

### 模拟双轨录音

有一种模拟录音室效果称为 ADT（模拟双轨录音），它通常将声音声像定位在立体声舞台中央附近，然后通过将一个音符发送到左声道，另一个发送到右声道来实现加倍效果。修改代码实现此效果很容易；你只需替换 `setup` 函数并添加另一个名为 `controlSend` 的函数，如清单 4-2 所示。

**清单 4-2.** 针对 ADT 效果对清单 4-1 的修改

```c
void setup() {
  Serial.begin(31250); // 以 MIDI 波特率启动串口
  // 设置两个通道的声像
  controlSend(10, 0, channel); // MSB
  controlSend(42, 0, channel); // LSB
  controlSend(10, 127, (channel+1) & 0xf); // MSB
  controlSend(42, 127, (channel+1) & 0xf); // LSB
}

void controlSend(byte CCnumber, byte CCdata, byte CCchannel) {
  CCchannel |= 0xB0; // 转换为控制器消息
  Serial.write(CCchannel);
  Serial.write(CCnumber);
  Serial.write(CCdata);
}
```

*注：*
- 设置每个通道的立体声位置
- 向特定通道发送控制器变化消息的函数

这里展示的是，`setup` 函数生成了一条控制器消息，用于将两个声道的声像位置分别设置为极左和极右。额外的 `controlSend` 函数与 `noteSend` 函数非常相似，但区别在于，`noteSend` 传入的是命令号并与声道号合并，而这里传入的是声道号，并与控制器变更消息的命令号合并。

### 三重音轨

嗯，如果两个音符不错，那么三个可能更好。这被称为三重音轨。你可以对这个效果进行变体：发送三个音符，一个在左声道，一个在右声道，第三个在声道中央。为了让声音听起来更饱满，中央音符可以降低一个八度，并且音量不要那么大。你需要做的修改如清单 4-3 所示。（请注意，这些是对原始清单 4-1 的修改。）

**清单 4-3.** 针对三重音轨效果对清单 4-1 的修改

```c
void setup() {

Serial.begin(31250); // 以 MIDI 波特率启动串口

// 设置三个声道的声像

controlSend(10, 0, channel); // MSB

controlSend(42, 0, channel); // LSB

controlSend(10, 127, (channel+1) & 0xf); // MSB

controlSend(42, 127, (channel+1) & 0xf); // LSB

controlSend(10, 64, (channel+2) & 0xf); // MSB

controlSend(42, 0, (channel+2) & 0xf); // LSB

}

void doNote(byte note, byte velocity, int down){

// 如果 'Note ON' 命令的力度值为 0，则将其视为音符关闭

if ((down == HIGH) && (velocity == 0)){

down = LOW;

}

// 发送此音符消息

if(down == LOW){ // 音符关闭

noteSend(0x80,note,velocity, 0x1);

noteSend(0x80,note-12,velocity, 0x2);

}

else { // 音符开启

noteSend(0x90,note,velocity, 0x1);

float v = (float)velocity * 0.75;

noteSend(0x90,note-12,(byte)v, 0x2); // 发送第三个音符

}

}

void noteSend(byte cmd, byte data1, byte data2, byte offset) {

cmd = cmd | byte((channel + offset) & 0xf); // 下一个声道号递增

Serial.write(cmd);

Serial.write(data1);

Serial.write(data2);

}

void controlSend(byte CCnumber, byte CCdata, byte CCchannel) {

CCchannel |= 0xB0; // 转换为控制器消息

Serial.write(CCchannel);

Serial.write(CCnumber);

Serial.write(CCdata);

}
```

# 设置每个声道的立体声位置

# 音符降低一个八度或 12 个半音

# 将音量降低 75%

你可以看到，`controlSend` 函数与 ADT 效果中的完全相同，而 `setup` 函数中多了一个声道。然而，主要的改动是用清单中的 `doNote` 函数替换了原来的，并修改了 `noteSend` 函数，使其接受一个声道偏移参数。特别值得关注的是以下几行：

```
float v = (float)velocity * 0.75;

noteSend(0x90,note-12,(byte)v, 0x2); // 发送第三个音符
```

这做了两件事。首先，它将音符降低了一个八度。这只需从音符编号中减去 12 即可实现。由于音符编号之间的每个间隔是一个半音，因此减去 12 会将其降低 12 个半音，即一个八度。其次，它将力度值降低了 75%，从而降低了音符的音量。这是通过将力度值乘以 0.75 实现的。由于力度值通常是一个字节，直接乘以小数会使其变为零，因此我们首先创建一个 `float` 类型的新变量来保存乘法结果，然后将力度变量 `v` 强制转换为 `float` 类型。强制转换（Cast）是一个 C 语言术语，意思是临时将此变量视为另一种类型。请注意，我们还需要将结果强制转换回 `byte` 类型，以便用于 `noteSend` 函数。你需要注意音源模块的复音数，因为每按下一个键，你都会发送三个音符，任何时刻同时发声的音符总数可能会迅速增加。

额外技巧：使用三重音轨加倍音符

最后，为了增添一点趣味，可以尝试修改程序，让音符在通道 9 上重复或加倍。在通用 MIDI 标准中，这是打击乐器的默认音轨，每个音符对应一种不同的打击乐器。这会使输出变成一串看似随机、由砰砰声、口哨声和鸣叫声组成的搞笑集合。我不确定这有多高的艺术性，但确实能博人一笑。

所有这些都适用于 Arduino 和 MIDI 扩展板。如果你想在纯 USB 环境下使用 Teensy，可以通过代码清单 4-4 实现。该清单展示了代码的三重音轨版本。

代码清单 4-4. Teensy 的三重音轨

```
/* MIDI 双轨 3 - Mike Cook
* 适用于 Teensy 板
* -----------------
* 监听 MIDI 音符开/关数据，
* 并在下一个音轨上播放
* 将该声道声像极左，另一个声道极右
* 发送第三个音符，声像居中
*/

// 变量设置
const int led = 13;
long time;
boolean noteDown = LOW;
const byte ourChannel = 1; // 响应的 MIDI 通道（此处为通道 1）

// 设置：声明输入和输出
void setup() {
pinMode(led, LOW);
time = millis() + 2000;

// 设置回调通道 #A
usbMIDI.setHandleNoteOff(doNoteOff);
usbMIDI.setHandleNoteOn(doNoteOn);
usbMIDI.setHandleVelocityChange(doVelocityChange);
usbMIDI.setHandleControlChange(doControlChange);
usbMIDI.setHandleProgramChange(doProgramChange);
usbMIDI.setHandleAfterTouch(doAfterTouch);
usbMIDI.setHandlePitchChange(doPitchChange);

// 设置三个通道的声像 #B
usbMIDI.sendControlChange(10, 0, ourChannel); // MSB
usbMIDI.sendControlChange(42, 0, ourChannel); // LSB
usbMIDI.sendControlChange(10, 127, (ourChannel+1) & 0xf); // MSB
usbMIDI.sendControlChange(42, 127, (ourChannel+1) & 0xf); // LSB
usbMIDI.sendControlChange(10, 64, (ourChannel+2) & 0xf); // MSB
usbMIDI.sendControlChange(42, 0, (ourChannel+2) & 0xf); // LSB
}

// 循环：等待串行数据，并解释消息
void loop () {
usbMIDI.read(); #C
}

// 回调函数，基本用于回传大部分数据
void doVelocityChange(byte channel, byte note, byte velocity){ #D
usbMIDI.sendPolyPressure(note, velocity, channel);
}

void doControlChange(byte channel, byte control, byte value){ #D
usbMIDI.sendControlChange(control, value, channel);
}

void doProgramChange(byte channel, byte program){ #D
usbMIDI.sendProgramChange(program, channel);
}

void doAfterTouch(byte channel, byte pressure){ #D
usbMIDI.sendAfterTouch(pressure, channel);
}

void doPitchChange(byte channel, int pitch){ #D
usbMIDI.sendPitchBend(pitch, channel);
}

void doNoteOn(byte channel, byte note, byte velocity){ #E
digitalWrite(led, HIGH);
usbMIDI.sendNoteOn(note, velocity, channel);
if( channel == ourChannel){ // 选出我们正在寻找的音符
doNote(note, velocity, true);
}
}

void doNoteOff(byte channel, byte note, byte velocity){ #E
digitalWrite(led, LOW);
usbMIDI.sendNoteOn(note, velocity, channel);
if( channel == ourChannel){ // 选出我们正在寻找的音符
doNote(note, velocity, false);
}
}

void doNote(byte note, byte velocity, int down){
// 如果 'Note ON' 命令中速度为 0，则将其视为音符关闭
if ((down == HIGH) && (velocity == 0)){
down = LOW;
}
// 发送此音符消息
if(down == LOW){ // 音符关闭
usbMIDI.sendNoteOff(note, velocity, (ourChannel + 1) & 0xf);
usbMIDI.sendNoteOff(note, velocity, (ourChannel + 2) & 0xf);
}
else { // 音符开启
usbMIDI.sendNoteOn(note, velocity, (ourChannel + 1) & 0xf);
float v = (float)velocity * 0.75;
usbMIDI.sendNoteOff(note -12,(byte)v, (ourChannel + 2) & 0xf);
}
}
```

告诉内置 MIDI 库在每个 MIDI 事件发生时调用哪个函数

向你的音源模块发送立体声位置信息

检查是否有任何 MIDI 消息，如果有，则调用先前声明的函数

我们不想对这些消息做任何处理，只需透传它们

这是我们想要处理的消息

![](img/index-94_1.png)

![](img/index-94_2.png)

![](img/index-94_3.png)

![](img/index-94_4.png)

![](img/index-94_5.png)

![](img/index-94_6.png)

![](img/index-94_7.png)

![](img/index-94_8.jpg)

![](img/index-94_9.png)

![](img/index-94_10.jpg)

![](img/index-94_11.png)

![](img/index-94_12.jpg)

![](img/index-94_13.png)

![](img/index-94_14.png)

![](img/index-94_15.jpg)

![](img/index-94_16.png)

![](img/index-94_17.png)

![](img/index-94_18.jpg)

![](img/index-94_19.png)

![](img/index-94_20.jpg)

![](img/index-94_21.png)

![](img/index-94_22.jpg)
![](img/index-94_23.png)
![](img/index-94_24.jpg)
![](img/index-94_25.png)
![](img/index-94_26.png)
![](img/index-94_27.jpg)
![](img/index-94_28.png)
![](img/index-94_29.jpg)
![](img/index-94_30.png)
![](img/index-94_31.jpg)
![](img/index-94_32.png)
![](img/index-94_33.jpg)
![](img/index-94_34.png)
![](img/index-94_35.png)
![](img/index-94_36.jpg)
![](img/index-94_37.png)
![](img/index-94_38.jpg)
![](img/index-94_39.png)
![](img/index-94_40.jpg)
![](img/index-94_41.png)
![](img/index-94_42.jpg)
![](img/index-94_43.png)
![](img/index-94_44.jpg)
![](img/index-94_45.png)
![](img/index-94_46.jpg)

在这里你可以看到，通过使用 MIDI 库函数，代码变得非常简短。大部分代码涉及设置回调函数以及编写仅充当 MIDI THRU 的函数。然后，当检测到音符开和关消息时，执行流程被导向 `doNote` 函数，该函数与普通的 Arduino 函数差别不大。通过学习这个程序，你应该能够看出如何修改本章中的其他示例代码以适用于 Teensy。

## 单指和弦

想象一下，如果你的键盘技巧有限，但可以用一根手指弹出一个音符，就能产生一个完整的华丽和弦。这就是“单指和弦”程序能为你做到的。这与双轨程序类似，不同之处在于这里使用 Arduino 从任何输入音符生成一个三和弦。此外，和弦的类型可以通过外部开关改变，并且整个效果可以通过脚踏开关开启和关闭，从而形成一个更具可配置性的效果。这需要在 Arduino 上添加几个硬件开关，但仅此而已。不过，首先让我们来研究一下三和弦的结构。

### 三和弦基础

顾名思义，三和弦由三个音符组成——一个根音与另外两个音符同时演奏，这两个音符与根音分别相差三度和五度。实际上，有四种类型的三和弦：大三和弦、小三和弦、减三和弦和增三和弦。它们的区别在于根音上方的两个音符有细微变化。表 4-1 展示了这四种不同类型及其构成音符。

**表 4-1.** 四种类型的三和弦

| 类型 | 三度音 | 五度音 |
| :--- | :--- | :--- |
| 大三和弦 | 距根音 +4 个半音 | 距根音 +7 个半音 |
| 小三和弦 | 距根音 +3 个半音 | 距根音 +7 个半音 |
| 减三和弦 | 距根音 +3 个半音 | 距根音 +6 个半音 |
| 增三和弦 | 距根音 +4 个半音 | 距根音 +8 个半音 |

从音乐角度来看，三和弦如图 4-3 所示。

**图 4-3.** 谱表上的四种三和弦类型

### 用 Arduino 创建三和弦

控制三和弦类型的最佳方法是使用一个四路旋转开关，将其接线以产生两位二进制计数。为此，你需要一个四路双刀开关；然而，你在元件供应商那里找到的通常是四路三刀开关。这也没问题；忽略另一刀即可。

开关的接线如图 4-4 所示。注意，不需要上拉电阻，因为内部上拉电阻将在软件中启用。

![](img/index-94_43.png)

**图 4-4.** 用于“单指和弦”的 Arduino 接线图

图 4-4 展示了物理布局和原理图。请注意，四路开关上的两个极点通过虚线连接表示。这表明它们被称为*联动*开关；也就是说，它们会一起移动。在物理图中展示的是一个三极开关，因为这是最常见类型，其中一个极点未被使用。要准确找出哪个触点对应哪个功能可能比较困难。

如有疑问，可使用通断测试仪进行检查。开关位置标记为 0 到 3，这些位置对应表 4-1 中显示的和弦类型。如果三和弦开关实现为脚踏开关可能效果最佳，因为它能让演奏者轻松开启或关闭效果。连接好开关后，你需要为 Arduino 输入代码清单 4-5 中所示的代码。

**代码清单 4-5.** 一指神功

```cpp
/* MIDI 一指神功 - Mike Cook
 * -----------------
 * 生成三和弦
 */

// 变量设置
boolean noteDown = LOW;
byte channel = 0; // 要响应的 MIDI 通道
// MIDI 通道 = 'channel' 中的值 + 1
boolean bass = true, enableTriad = true;
byte triad = 0;
const int bassPin = 12, triadPin = 10;
const int triadPin1 = 8, triadPin2 = 6;
// 大三、小三、减三、增三
byte thirds [] = {4, 3, 3, 4};
byte fifths [] = {7, 7, 6, 8};

// 设置：声明输入输出并启动串口
void setup() {
  pinMode(bassPin, INPUT_PULLUP); #A
  pinMode(triadPin, INPUT_PULLUP); #A
  pinMode(triadPin1, INPUT_PULLUP); #A
  pinMode(triadPin2, INPUT_PULLUP); #A
  Serial.begin(31250); // 以 MIDI 波特率启动串口
}

// 循环：等待串口数据，并解释消息
void loop () {
  checkIn(); // 检查输入是否有数据到达
  getControls(); // 获取开关值
}

void getControls(){ #B
  bass = digitalRead(bassPin);
  triad = (digitalRead(triadPin1) & 0x1) | ((digitalRead(triadPin2) & 0x1) << 1);
  enableTriad = digitalRead(triadPin);
}

void doNote(byte note, byte velocity, int down){
  // 如果 'Note ON' 命令中速度为 0，则将其视为音符关闭
  if ((down == HIGH) && (velocity == 0)){
    down = LOW;
  }

  // 发送三和弦的其他音符
  if(down == LOW) { // 音符关闭
    if(enableTriad){ #C
      noteSend(0x80,note+thirds[triad],velocity);
      noteSend(0x80,note+fifths[triad],velocity);
      if(bass) noteSend(0x80,note-12,velocity);
    }
  }
  else{ // 音符开启
    if(enableTriad){ #C
      noteSend(0x90,note+thirds[triad],velocity);
      noteSend(0x90,note+fifths[triad],velocity);
      if(bass) noteSend(0x90,note-12,velocity);
    }
  }
}

void noteSend(char cmd, char data1, char data2) {
  cmd = cmd | char(channel); // 下一个通道号
  Serial.write(cmd);
  Serial.write(data1);
  Serial.write(data2);
}

void checkIn(){
  static byte note = 60;
  static byte state=0; // 状态机变量
  if (Serial.available() > 0) {
    // 读取传入的字节：
    byte incomingByte = Serial.read();
    Serial.write(incomingByte);
    switch (state){ #D
      case 0:
        // 查找状态字节、我们的通道、音符开启
        if (incomingByte == ( 0x90 | channel)){ // 仅读取一个通道
          noteDown = HIGH;
          state=1;
        }
        // 查找状态字节、我们的通道、音符关闭
        if (incomingByte == (0x80 | channel)){ // 仅读取一个通道
          noteDown = LOW;
          state=1;
        }
        break;
      case 1:
        // 获取要播放或停止的音符
        if(incomingByte < 128) {
          note=incomingByte;
          state=2;
        }
        else {
          state = 0; // 重置状态机，因为此处应为音符编号
        }
        break;
      case 2:
        // 获取力度值
        if(incomingByte < 128) {
          doNote(note, incomingByte, noteDown); // 对音符开启消息执行操作
        }
        state = 0; // 重置状态机以重新开始
    }
  }
}
```

#A 告知 Arduino 启用内部上拉电阻，使输入引脚不会悬空。

#B 检查开关状态，以防它们发生变化。

### #C 发送三个音符，均相对于原始音符

### #D 我们在其他代码清单中已见过此操作 - 从输入流中解析 MIDI 消息

有些函数与你之前在其他代码示例中看到的非常相似。`checkIn` 函数稍微简单一些，因为它只需要筛选出音符开（note on）和音符关（note off）消息。然而，还需要其他函数来处理开关输入。你需要使用的四个物理引脚在代码中被设置为 `const int` 数据类型，这意味着你无法在代码中更改它们，否则会产生编译错误。如果你想将开关输入分配到其他引脚，可以在这里更改分配。代码中声明了两个数组，名为 `thirds` 和 `fifths`。它们存储的是相对于根音偏移的半音数。`setup` 函数将这些引脚设置为输入模式，并启用内部上拉电阻。这意味着当引脚未连接任何东西时，它们会读取为逻辑 1。同样，当引脚接地时，它会读取为逻辑 0。

`loop` 函数执行两项任务——它像之前一样调用 `checkIn` 函数，并调用 `getControls` 函数来读取开关状态。设置 `enableTriad` 和 `bass` 变量只需读取相应的引脚；然而，对于 `triad` 变量，它由四路开关构成，将从 `triadPin1` 引脚读取的值放入字节的最低有效位。从 `triadPin2` 输入读取的值则放入下一个高位。这样就形成了一个范围从 0 到 3 的两位数字，它被用作查找表或数组的索引。

当有音符需要发送时，会调用 `doNote` 函数。如果三和弦（Triad）开关设置为开，则通过查找要使用的音符偏移量，生成构成三度和五度音程的两个音符。然后将此偏移量加到根音的音符编号上，以计算出要使用的音符编号。然后，如果低音音符已启用，则会生成第三个音符，其音高比演奏的音符低一个八度。

结果听起来相当不错。丰满、富有戏剧性的和弦取代了单薄的音符，你会感觉初学者刚刚提升到了一个新的水平。

# 琶音器

琶音器会以固定的时间间隔重复演奏任何按住的音符。因此，按住一个音符，你会得到该音符的持续重复。按住两个音符，这两个音符会交替连续演奏。当按住多个音符时也是如此。这引入了一个你之前未曾见过的概念。在本章之前的程序中，Arduino 仅在接收到其他音符时才生成一个或多个音符，但现在，即使没有任何键盘输入，也必须生成音符。这需要两种新技术。首先，音符及其必须播放的时间必须存储在处理器内存的某个区域，或者用我们的话说，一个`缓冲区`中。其次，当需要发送该音符时，你必须小心，不要让它在一个正在接收或转发的 MIDI 消息中间产生，因为这会打乱两条消息。这是通过检查状态变量来实现的，只有当状态变量指示它正在等待消息开始，并且到了输出消息的时间时，才会生成 MIDI 消息。如果在发送新音符消息的过程中开始了一条 MIDI 消息，这没有问题，因为它会被保存在 Arduino 的串行缓冲区中，直到有时间读取完为止。这听起来可能会造成延迟，但在实践中，一切运行得非常快，任何引入的额外延迟都是完全无法察觉的。

## 构建一个简单的琶音器

在琶音器的简单版本中，你只需要实现一个外部控制——即一个电位器，或称`pot`，它控制音符之间的延迟。图 4-5 展示了物理接线和原理图接线。

+5V

ARDUINO

AREF

速度控制

GND

速度控制

A0

RESET

3V3

5V

10K

Gnd

ARDUINO

Gnd

Vin

10K

Gnd

A0

A1

A2

A3

TX 1

A4

RX 0

A5

***图 4-5.** 琶音器速度控制*

请注意，电位器上中间的连接点才是需要连接到模拟输入端的滑动端。最佳电位器阻值为 10K，但最高可使用 50K（若阻值更大，读数容易受到干扰，你将无法从电位器获得稳定的数值）。

接线完成后，即可输入清单 4-6 所示的代码。

***清单 4-6.** 一个简单的琶音器*

```c
/* MIDI 琶音器 - Mike Cook
* -----------------
* 重复所有按下的音符
* 间隔由 A0 引脚上的电位器控制
*/

#define bufferLength 40

//变量设置
boolean noteDown = LOW;

const int led = 13;

byte channel = 0; // MIDI 通道 = 'channel' 中的值 + 1

byte state=0; // 状态机变量 0 = 等待命令 :
// 1 = 等待音符 : 2 = 等待力度

// 延迟音符的缓冲区
byte storeNote[bufferLength];
byte storeVel[bufferLength];

unsigned long aDelay = 300;
unsigned long time = 0;

//设置：声明输入输出并启动串口
void setup() {
pinMode(led,OUTPUT); // LED 点亮
digitalWrite(led,LOW); // 关闭 LED
Serial.begin(31250); // 以 MIDI 波特率启动串口
time = millis() +aDelay;
}

//循环：等待串口数据，并解释消息
void loop () {
checkIn(); // 检查是否有数据到达输入
if(state == 0) checkOut(); // 检查是否需要发送数据 #A
aDelay = analogRead(0); // 读取延迟值
}

void checkIn(){ #B
static byte note = 60;
if (Serial.available() > 0) {
// 读取传入的字节：
byte incomingByte = Serial.read();
Serial.write(incomingByte); // 直通所有接收到的数据
switch (state){
case 0:
// 查找状态字节、我们的通道、音符开
if (incomingByte == ( 0x90 | channel)){ // 仅读取一个通道
noteDown = HIGH;
state=1;
}
// 查找状态字节、我们的通道、音符关
if (incomingByte == (0x80 | channel)){ // 仅读取一个通道
noteDown = LOW;
state=1;
}
// 查找触后信息、我们的通道
if (incomingByte == (0xD0 | channel)){ // 仅读取一个通道
state=3;
}
break;
case 1:
// 获取要演奏或停止的音符
if(incomingByte < 128) {
note=incomingByte;
state=2;
}

else {
state = 0; // 重置状态机，因为此处应为音符编号
}
break;
case 2:
// 获取力度
if(incomingByte < 128) {
doNote(note, incomingByte, noteDown); // 对音符开消息进行处理
}
state = 0; // 重置状态机以重新开始
break;
case 3: // 触后数据
state = 0; // 重置状态机
}
}
}

void doNote(byte note, byte velocity, int down){
// 如果 '音符开' 命令的力度为 0，则将其视为音符关
if ((down == HIGH) && (velocity == 0)){
down = LOW;
}
// 对音符消息进行处理
if(down == LOW) { // 从缓冲区中移除该音符
bufferRemove(note,velocity);
digitalWrite(led, LOW); // 关闭 LED
}
else{ // 将音符开信息保存到缓冲区
bufferSave(note,velocity);
digitalWrite(led, HIGH); // 打开 LED
}
}

void noteSend(byte cmd, byte data1, byte data2) {
cmd = cmd | channel; // 添加通道
Serial.write(cmd);
Serial.write(data1);
Serial.write(data2);
}

void bufferSave(byte note, byte vel){ #C
// 查找空闲位置
int place = 0;
while( storeNote[place] !=(byte)0 && place < bufferLength) place++;
if(place < bufferLength){ // 找到空闲位置
storeNote[place] = note;
storeVel[place] = vel;
time = millis() + aDelay; // 重置琶音器定时
}
}

void bufferRemove(byte note, byte vel){ #D
// 查找该音符
int place = 0;
while( storeNote[place] != note && place < bufferLength) place++;
if(place < bufferLength){ // 找到该音符
noteSend(0x80, storeNote[place], 0); // 停止该音符发声
storeNote[place] = 0;
}
}
```

# 增强型琶音器与回声效果器

## 基础琶音器代码

```c
void checkOut(){ // 检查是否需要从缓冲区发送数据
static int place =0;
int count = 0;
if(millis() > time){ #E
place++;
if(place >= bufferLength) place = 0;
time = millis() + aDelay;
while(storeNote[place] == 0 && count < bufferLength){
place++;
if(place >= bufferLength) place = 0;
count++;
}
if(count < bufferLength) { // 找到下一个要输出的音符
noteSend(0x80, storeNote[place], 0); // 关闭上一个音符
noteSend(0x90, storeNote[place], storeVel[place]); // 再次触发该音符
}
}
}
```

#A 仅在等待消息开始时才尝试发送 MIDI 消息，否则正在发送的消息会被打乱
#B 正如我们之前所见，只有状态变量是全局的，这样其他例程才能看到它，并且不会在消息发送中途输出内容
#C 存储音符和力度，以便稍后回放
#D 该音符键已被释放，因此无需继续演奏
#E 检查是否到了演奏音符的时间，如果是，则从缓冲区中取出一个音符并再次演奏

这段代码在很大程度上借鉴了之前的项目。`checkIn` 函数的主要变化在于，状态变量不再是该函数的局部变量，而是全局变量。这意味着它可以在代码中的任何位置被读取。

这样做存在风险，即它可能在代码中的任何位置被修改，从而扰乱状态机。你只需小心避免这种情况即可。

用于保存当前按下音符信息的存储缓冲区由两个数组组成：`storeNote` 和 `storeVel`。两者大小相同，由 `bufferLength` 宏定义控制。其思路是：当接收到音符开消息时，`bufferSave` 函数将该音符及其力度存储到缓冲区中；当接收到音符关消息时，`bufferRemove` 函数将该音符从缓冲区中移除。移除操作仅需将音符编号设置为零即可。

音符的开启和关闭可能以任意顺序发生，这会导致缓冲区中出现空洞。也就是说，缓冲区中任何位置都可能存在正在使用的条目。因此，当需要从缓冲区演奏一个音符时，程序必须搜索整个缓冲区，直到找到一个非零的音符值。然后演奏该音符，并记住找到该音符的位置，以便下次演奏音符时从下一个条目开始查找。

缓冲区输出速度由连接到模拟输入端的电位器控制。该电位器提供 0 到 1023 之间的读数，该值可直接用作以毫秒为单位的延迟值。本程序使用毫秒系统时钟，该时钟返回自 Arduino 上电以来经过的毫秒数。当前时间加上电位器的读数，即可生成时间变量，该变量是系统时钟必须达到的值，之后才会输出下一个音符。`checkOut` 函数将测试是否到了产生下一个音符的时间，如果是，它将在缓冲区中搜索该音符。找到音符后，它会发送一个音符关消息来停止上一个音符，然后发送一个音符开消息来再次演奏它。

## 构建增强型琶音器

虽然这个简单的琶音器既实用又有趣，但通过添加几个开关和 LED，你可以让它变得更加有趣，甚至能够自行生成节奏。图 4-6 展示了增强型琶音器的原理图接线。当组件数量达到这个程度时，接线的实物图就没什么帮助了，看起来就像一团乱麻。而原理图则尽可能简洁，在这种情况下非常容易理解。

引脚 19 A5
引脚 16 A2
引脚 18 A4
引脚 15 A1
引脚 2
引脚 3
引脚 4
引脚 5
引脚 6
引脚 7
引脚 8
引脚 9
引脚 10
引脚 11
引脚 12
引脚 13
510R
510R
510R
510R
510R
510R
510R
510R
+5V

ARDUINO

速度控制
LED
LED
LED
LED
LED
LED
LED
LED
A0
10K
Gnd

使能 1
使能 2
使能 3
使能 4
使能 5
使能 6
使能 7
使能 8

***图 4-6.** 增强型琶音器*

其原理是，每个开关控制是否将音符从缓冲区发送出去，而开关旁边的 LED 会在音符播放时亮起。我使用了一个 510R 的电阻来限制 LED 的电流。这不会让它们完全点亮，但亮度足以直接观察。如果你在低光照环境下使用，甚至可以考虑使用更大的电阻；1K 或 2K2 的阻值也并非不可行。另外请注意，我将一些模拟输入用作数字输入或输出：输入 A0 对应引脚 14，A1 对应引脚 15，以此类推。驱动此功能的代码与简单的琶音器基本相同，只做了少量修改。这些修改如清单 4-7 所示。

### 清单 4-7. 对简单琶音器（清单 4-6）的修改

```c
byte inPins[] = {12, 10, 8, 6, 4, 2, 15, 16}; #A
byte outPins[] = {13, 11, 9, 7, 5, 3, 18, 19};
byte sequenceLength = 8;

void setup() {
  for(int i=0; i<8;i++){
    pinMode(inPins[i], INPUT_PULLUP);
    pinMode(outPins[i], OUTPUT);
  }
  Serial.begin(31250); //以 MIDI 波特率启动串口
  time = millis() + aDelay;
}

void checkOut(){ // 检查是否需要从缓冲区发送数据
  static int place =0;
  static int lastStep = 0, arpStep = 0;
  int count = 0;
  if(millis() > time){
    place++;
    if(place >= bufferLength) place = 0;
    time = millis() + aDelay;
    while(storeNote[place] == 0 && count < bufferLength){
      place++;
      if(place >= bufferLength) place = 0;
      count++;
    }
    if(count < bufferLength) { // 找到下一个要输出的音符
      arpStep++;
      if(arpStep >= sequenceLength) arpStep = 0;
      digitalWrite(outPins[lastStep],LOW); // 关闭上一个 LED
      if(digitalRead(inPins[arpStep])){ #B
        noteSend(0x80, storeNote[place], 0); // 关闭上一个音符
        noteSend(0x90, storeNote[place], storeVel[place]); // 再次触发音符
        digitalWrite(outPins[arpStep],HIGH);
      }
      lastStep = arpStep;
    }
  }
}
```

#A 定义用于输入和输出的引脚
#B 仅当该演奏位置被开关启用时，才播放音符并点亮 LED

定义输入和输出引脚的前两行应放在代码的开头，任何函数之外，而 `setup` 和 `checkOut` 函数应替换清单 4-6 中的函数代码。现在，按住一个键，观察 LED 随着每个音符的产生而依次亮起。

点击开关会在输出中制造间隙，并为琶音音符赋予节奏。由于一个序列在重复前有八个步骤，因此它非常适合 4:4 拍的音乐。如果你想要更适合其他拍号的设置，可以将变量 `sequenceLength` 改为其他值，比如 6 或 5，实际上任何小于 8 的值都可以。Arduino 上甚至还有一个空闲的输入引脚，即引脚 17 或 A3。你可以为此添加一个开关，用来选择两种不同的序列长度。

## 回声与延迟

回到双轨或三轨录音项目，还记得我说过避免镶边效果的一种方法是在键盘音符和重复音符之间加入一个小的延迟吗？嗯，这种东西就叫做*回声*。与之前的项目一样，这个效果有两个版本——一个简单的单回声和一个可配置的多回声系统。我们先从简单的开始。

### 单回声

你需要像在简单琶音器项目（如图 4-5 所示）中那样，为你的 Arduino 添加一个速度控制电位器。这用于控制回声的延迟量。从某种程度上说，这是琶音器和双轨录音的结合。每当检测到音符开或音符关消息时，该音符就会被放入一个缓冲区，只是在这个项目中，音符需要播放的时间也会被存储在另一个数组中。这个时间由当前时间（即系统时钟给出的音符播放时间）加上电位器读数给出的延迟时间组成。当需要输出音符时，播放函数必须搜索时间数组中的所有条目，找到一个非零且其时间值已超过当前系统时间的条目。如果找到，则发送该音符消息，并通过将时间数组条目设置为零来清除缓冲区条目。让我们看看实现此功能的代码，如清单 4-8 所示。

### 清单 4-8. 单回声

```c
/* Midi Echo 1 - Mike Cook
 * -----------------
 * 在延迟后，在同一通道上回声一个音符
 */

#define bufferLength 20

//变量设置 #A
boolean noteDown = LOW;
byte channel = 0; // MIDI 通道 = 'channel' 中的值 + 1
static int state=0; // 状态机变量 0 = 等待命令

// 用于延迟音符的缓冲区
unsigned long time [bufferLength];
byte storeAction[bufferLength];
byte storeNote[bufferLength];
byte storeVel[bufferLength];
unsigned long eDelay = 800;

//setup: 声明输入和输出并启动串口
void setup() {
  Serial.begin(31250); //以 MIDI 波特率启动串口
}

//loop: 等待串口数据，并解释消息
void loop () {
  checkIn(); // 检查输入是否有数据到达
  if(state == 0) checkOut(); // 检查是否需要发送数据
  eDelay = analogRead(0); // 读取延迟值
}

void checkIn(){ #B
  static byte note = 60;
  if (Serial.available() > 0) {
    // 读取传入的字节：
    byte incomingByte = Serial.read();
    Serial.write(incomingByte);
    switch (state){
      case 0:
        // 查找状态字节、我们的通道、音符开
        if (incomingByte == ( 0x90 | channel)){ // 只读取一个通道
          noteDown = HIGH;
          state=1;
        }
        // 查找状态字节、我们的通道、音符关
        if (incomingByte == (0x80 | channel)){ // 只读取一个通道
          noteDown = LOW;
          state=1;
        }
        // 查找任何触后或程序消息
        if ((incomingByte & 0xE0) == 0xC0){
          state=4; // 只等待数据
        }
        // 查找任何控制或复音触后
        if ((incomingByte & 0xE0) == 0xA0){
          state=3; // 只等待两个字节的数据
        }
        // 查找任何弯音轮或通道模式数据
        if ((incomingByte & 0xF0) == 0xA0 || (incomingByte & 0xF0) == 0xB0){
          state=3; // 只等待两个字节的数据
        }
        break;
      case 1:
        // 获取要播放或停止的音符
        if(incomingByte < 128) {
          note=incomingByte;
          state=2;
        }
        else {
          state = 0; // 重置状态机，因为这里应该是一个音符编号
        }
        break;

      case 2:
        // 获取力度值
        if(incomingByte < 128) {
          doNote(note, incomingByte, noteDown); // 对音符开消息进行处理
        }
        state = 0; // 重置状态机以重新开始
        break;
      case 3: // 要丢弃的第一个字节
        state = 4; // 下一个要丢弃的字节
        break;
      case 4: // 要丢弃的数据
        state = 0; // 重置状态机
    }
  }
}

void doNote(byte note, byte velocity, int down){
  // 如果 '音符开' 命令的力度为 0，则将其视为音符关
  if ((down == HIGH) && (velocity == 0)){
    down = LOW;
  }
  // 对音符消息进行处理
  if(down == LOW) { // 将音符关保存到缓冲区
    bufferSave(0x80,note,velocity);
  }
  else{ // 将音符开保存到缓冲区
    bufferSave(0x90,note,velocity);
  }
}

void noteSend(byte cmd, byte data1, byte data2) {
  cmd = cmd | ((channel+1) & 0xf); // 下一个通道号
  Serial.write(cmd);
  Serial.write(data1);
  Serial.write(data2);
}

void bufferSave(byte action, byte note, byte vel){
  // 搜索空闲空间
  int place = 0;
  while( time[place] !=0 && place < bufferLength) place++;
  if(place < bufferLength){ // 找到了空闲空间
    time[place] = millis() + eDelay;
    storeAction[place] = action; #C
    storeNote[place] = note;
    storeVel[place] = vel;
  }
}

void checkOut(){ // 检查是否需要从缓冲区发送数据
  for( int place=0; place < bufferLength; place++){
    if(time[place] !=0 && millis() > time[place]){ // 到达发送时间
      noteSend(storeAction[place], storeNote[place], storeVel[place]);
      time[place] = 0; // 清除缓冲区条目
    }
  }
}
```

#A 这些是用于控制和存储音符的全局变量
#B 你现在应该对这个函数很熟悉了
#C 我们在此存储消息类型，而非音符开或音符关

与之前的程序不同，这个程序使用四个数组构成缓冲区。多出的两个数组分别是：`time` 用于存储 MIDI 消息必须重放时的系统时间，`storeAction` 用于存储消息类型——音符开或音符关。大部分代码与之前相同，因此我们重点关注新增和不同的部分。目前，从电位器读取的值可提供略超过一秒的最大延迟。要轻松地将此范围加倍或减半，只需对读取代码的行应用简单的移位操作，如下所示：
`eDelay = analogRead(0) << 1; // 提供 2 秒最大延迟`
`eDelay = analogRead(0) >> 1; // 提供 0.5 秒最大延迟`

如果你想改变电位器的延迟范围，可以用上述其中一行替换函数中的原始行。将单个回声设置为较长时间，你可以演奏短乐句并使其自动重复；而将延迟设置为极短时间，则能让单音符听起来更饱满。你还可以像三重跟踪程序那样，尝试降低回声音符的开启力度。这是因为回声通常会逐渐减弱，但如果你愿意，也可以让它们越来越响。

### 多重回声

好吧，如果一个回声不错，那更多回声呢？如果你愿意添加一些额外的硬件，就可以控制回声的数量以及它们之间的时间间隔。根据你设定的延迟值，这会产生多种效果。例如，如果你启用最大数量的回声（四个，加上原始音符共五个音符），并将它们之间的时间设置得非常短，使用吉他类音色就能获得非常好的多重“拨片弹奏”效果，这种效果在许多独立吉他歌曲中都有使用。

因此，要控制这种效果，你需要添加四个电位器来设置延迟，四个开关来启用每个回声，以及两个开关来设置延迟模式。如图 4-7 的电路图所示。

引脚 12

引脚 2

ARDUINO

相同

相同

延迟

通道

引脚 4

引脚 6

引脚 8

引脚 10

回声 1

回声 2

回声 3

回声 4

启用

启用

启用

启用

A3

A2

A1

+5V

+5V

+5V

+5V

回声 1

回声 2

回声 3

回声 4

延迟

延迟

延迟

延迟

A0

Gnd

10K

10K

10K

10K

***图 4-7.** 增强型回声电路图*

我再次附上了电路图，因为对于这么多元件，物理布局图看起来比实际更复杂。注意使用接地符号来标示连接在一起并接地的点，这样可以避免大量导线交叉。模拟电位器上的 5V 连接也是如此。

回声启用开关控制是否在四个可能的延迟时间点产生回声。这些开关决定音符是否被存入内存缓冲区。相同延迟开关控制所有回声之间的延迟是否相同。如果相同，则所有回声都由第一个电位器（称为回声延迟 1）控制。如果不同，则每个电位器控制到下一个回声音符的延迟。这包括延迟被禁止的情况，因为被禁止的延迟时间仍然会贡献给下一个音符的延迟。这些逻辑如何在软件中实现，如清单 4-9 所示。这次我包含了完整代码，因为与简单回声代码相比，改动足够大，使得直接使用完整代码是最简单的选择。

## 清单 4-9. 增强型回声代码

```cpp
/* Midi Echo 2 - Mike Cook
* -----------------

*   在同一通道上延迟后回显一条音符信息
*   最多四个回显，每个可单独控制时间
*   以及计时模式控制。

*/

#define bufferLength 80 #A

//变量设置

boolean noteDown = LOW;

const int led = 13;

byte channel = 0; // MIDI 通道 = 'channel' 中的值 + 1

static int state=0; // 状态机变量 0 = 等待命令

// 延迟音符的缓冲区

unsigned long time [bufferLength];

byte storeAction[bufferLength];

byte storeNote[bufferLength];

byte storeVel[bufferLength];

unsigned long eDelay1 = 800, eDelay2 = 800, eDelay3 = 800, eDelay4 = 800;

boolean echoChan = false, delay1 = false, delay2 = false, delay3 = false;

boolean delay4 = false, sameDelay = false;

const byte echoChanPin = 12; #B

const byte delay1Pin = 10; #B

const byte delay2Pin = 8; #B

const byte delay3Pin = 6; #B

const byte delay4Pin = 4; #B

const byte sameDelayPin = 2; // 通过一个电位器为所有回显设置相同延迟

//setup: 声明输入输出并启动串口

void setup() {

pinMode(led,OUTPUT); // LED 指示灯

pinMode(echoChanPin, INPUT_PULLUP);

pinMode(delay1Pin, INPUT_PULLUP);

pinMode(delay2Pin, INPUT_PULLUP);

pinMode(delay3Pin, INPUT_PULLUP);

pinMode(delay4Pin, INPUT_PULLUP);

pinMode(sameDelayPin, INPUT_PULLUP);

digitalWrite(led,LOW); // 关闭 LED

Serial.begin(31250); // 以 MIDI 波特率启动串口

}

//loop: 等待串口数据，并解释消息

void loop () {

checkIn(); // 检查输入是否有数据到达

if(state == 0)digitalWrite(led,LOW); else digitalWrite(led,HIGH);

if(state == 0) checkOut(); // 检查是否需要发送数据

else {

getControls();

}

}

void getControls(){

// 获取模拟延迟值

eDelay1 = analogRead(0)<< 1; #C

eDelay2 = analogRead(1)<< 1;

eDelay3 = analogRead(2)<< 1;

eDelay4 = analogRead(3)<< 1;

// 获取数字控制值

echoChan = digitalRead(echoChanPin);

delay1 = digitalRead(delay1Pin);

delay2 = digitalRead(delay2Pin);

delay3 = digitalRead(delay3Pin);

delay4 = digitalRead(delay4Pin);

sameDelay = digitalRead(sameDelayPin);

}

void checkIn(){

static byte note = 60;

if (Serial.available() > 0) {

// 读取传入的字节：

byte incomingByte = Serial.read();

Serial.write(incomingByte);

switch (state){

case 0:

// 查找状态字节、我们的通道、音符开

if (incomingByte == ( 0x90 | channel)){ // 仅读取一个通道

noteDown = HIGH;

state=1;

}

// 查找状态字节、我们的通道、音符关

if (incomingByte == (0x80 | channel)){ // 仅读取一个通道

noteDown = LOW;

state=1;

}

// 查找任何触后或程序消息

if ((incomingByte & 0xE0) == 0xC0){

state=4; // 仅等待数据

}

// 查找任何控制或复音触后

if ((incomingByte & 0xE0) == 0xA0){

state=3; // 仅等待两个字节的数据

}

// 查找任何弯音轮或通道模式数据

if ((incomingByte & 0xF0) == 0xA0 || (incomingByte & 0xF0) == 0xB0){

state=3; // 仅等待两个字节的数据

}

break;

case 1:

// 获取要演奏或停止的音符

if(incomingByte < 128) {

note=incomingByte;

state=2;

}

else {

state = 0; // 重置状态机，因为此处应为音符编号

}

break;

case 2:

// 获取力度值

if(incomingByte < 128) {

doNote(note, incomingByte, noteDown); // 对音符开消息进行处理

}

state = 0; // 重置状态机以重新开始

break;

case 3: // 要丢弃的第一个字节

state = 4; // 下一个要丢弃的字节

break;

case 4: // 要丢弃的数据

state = 0; // 重置状态机

}

}

}

void doNote(byte note, byte velocity, int down){

// 如果 '音符开' 命令的力度为 0，则将其视为音符关

if ((down == HIGH) && (velocity == 0)){

down = LOW;

}

// 对音符消息进行处理

byte action = 0x90;

if(down == LOW) { // 将音符关信息保存到缓冲区

action = 0x80;

}

if (sameDelay){// 使用一个电位器控制所有延迟 #D

if(delay1) bufferSave(action,note,velocity,eDelay1);

if(delay2) bufferSave(action,note,velocity,eDelay1*2);

if(delay3) bufferSave(action,note,velocity,eDelay1*3);

if(delay4) bufferSave(action,note,velocity,eDelay1*4);

}

else { // 为每个延迟使用独立的电位器 #E

if(delay1) bufferSave(action,note,velocity,eDelay1);

if(delay2) bufferSave(action,note,velocity,eDelay1+eDelay2);

if(delay3) bufferSave(action,note,velocity,eDelay1+eDelay2+eDelay3);

if(delay4) bufferSave(action,note,velocity,eDelay1+eDelay2+eDelay3+eDelay4);

}

}

void noteSend(byte cmd, byte data1, byte data2) {

if(echoChan) {

cmd = cmd | channel;

}

else{

// cmd = cmd | 9; // 在鼓通道上发送

cmd = cmd | ((channel+1) & 0xf); // 使用下一个通道号

}

Serial.write(cmd);

Serial.write(data1);

Serial.write(data2);

}

void bufferSave(byte action, byte note, byte vel, long int echo){

// 寻找空闲位置

int place = 0;

while( time[place] !=0 && place < bufferLength) place++;

if(place < bufferLength){ // 找到了空闲位置
```

time[place] = millis() + echo;

storeAction[place] = action;

storeNote[place] = note;

storeVel[place] = vel;

}

}

void `checkOut()`(){ // 检查是否需要从缓冲区发送数据 #F

for( int `place`=0; `place` < `bufferLength`; `place`++){

if(`time[place]` !=0 && millis() > `time[place]`){ // 是时候发送数据了 noteSend(`storeAction[place]`, `storeNote[place]`, `storeVel[place]`);

`time[place]` = 0; // 清除缓冲区条目

}

}

}

#A 设置缓冲区大小。Arduino 的空闲内存不多，因此不要设置过大。
#B 设置用于回声抑制开关的引脚。
#C 左移一位是乘以 2 的快捷方式。
#D 所有延迟在时间上等距分布。
#E 延迟由电位器数值加上之前所有延迟的总和决定。
#F 由于管道中存在所有延迟，缓冲区将比之前的程序更满。虽然许多函数是相同的，但也有不少新函数。开头有几行代码定义了用于控制的引脚和逻辑变量。然后，`setup` 函数必须将这些引脚初始化为输入，并启用上拉电阻。此外，还有 `getControls` 函数，用于读取开关和电位器。请注意，这里的电位器数值被左移（即乘以 2），以使每个电位器的最大时间略超过两秒。和之前一样，如果你愿意，可以更改这个值。

`doNote` 函数稍微复杂一些。`down` 变量用于将 `action` 变量设置为音符开或音符关消息。然后，`sameDelay` 变量用于用不同的延迟来填充缓冲区。这是一个递增的延迟，源自单个电位器的读数，或者是所有延迟值累加至所需延迟的总和。

## MIDI 循环器

本章的最后一个项目是对你之前见过的一些功能进行交叉组合，并加入一个新花样——一个 MIDI 循环踏板。在这里，当按住录音按钮或踏板时，演奏的音符会被录制下来。当松开时，这些音符会以连续循环的方式播放，直到进行新的录制或按下停止按钮。这类似于采样踏板，但针对的是 MIDI 数据。

首先需要组装几个用于控制和反馈的开关和 LED。

如图 4-8 所示。

AREF

GND

录音开关

RESET

3V3

5V

Gnd

ARDUINO

Gnd

停止开关

Vin

220R

A0

+

-

A1

A2

A3

录音 LED

TX 1

A4

220R

RX 0

A5

+

-

回放 LED

Pin 10

Pin 12

ARDUINO

220R

Pin 5

录音开关

停止开关

220R

Pin 7

回放 LED

Gnd

录音 LED

图 4-8 显示了一个非常简单的电路，因此同时给出了原理图和物理布局图。在本章之前的所有项目中，我都使用了拨动开关。然而，这些开关是按压式开关——准确地说，是按下即接通。请注意，它们有不同的原理图符号——一个可以按下以连接两个端子的横条。对于这个项目，最好这两个开关都是脚踏式开关。

LED 可以使用不同的颜色，以便指示更清晰。请注意，物理布局图在 LED 的阴极上显示了一个平面。偶尔，你可能会发现 LED 的阳极上有平面，但这比较罕见。

通常，较长的引脚代表阳极，但我也遇到过少数例外情况。如果 LED 不亮，请尝试将其反向连接。

与其他使用缓冲区的项目不同，本项目从一开始就填充缓冲区，并且永远不会清空；也就是说，缓冲区中永远不会出现空洞。在录音开始时，整个缓冲区——实际上是时间分量——被清零。然后，每当检测到一个音符事件时，它就被放入缓冲区的下一个条目中。在回放时，如果遇到时间值为零的条目，就表示已到达缓冲区末尾，此时应循环回去，从头开始重新读取缓冲区。

在录制音符事件时，你无法预知何时回放它们，因为你不知道录音会持续多久，所以初始时时间条目被填入当前系统时间。然后，当录音结束时，你就知道了录音的时长，因此可以遍历缓冲区，并将这个录音时长加到每个时间条目上。这样就将时间条目设置为系统时钟必须达到的值，之后才会播放该音符。当每个音符被播放时，这个录音时长会再次被加到时间条目上，以设置它在循环中下一次应该播放的时间。掌握了这些信息后，请查看清单 4-10 中的所需代码。

### 清单 4-10. MIDI 循环踏板

```cpp
/* MIDI 循环器 - Mike Cook
* -----------------
* 录制 MIDI 输入，然后连续播放
*/

#define bufferLength 100
//变量设置
boolean noteDown = LOW;
const int recordLed = 7, replayLed =5; // 板载 LED
byte channel = 0; // MIDI 通道 = 'channel' 中的值 + 1
int state=0; // 状态机变量
int place;
// 用于延迟音符的缓冲区
unsigned long time [bufferLength];
byte storeAction[bufferLength];
byte storeNote[bufferLength];
byte storeVel[bufferLength];
unsigned long startTime=0, endTime=0, bufferTime=0;
boolean recording = false, playback = false, empty = false;
const byte recordPin = 12, stopPin = 10;

//setup: 声明输入输出并启动串口
void setup() {
  pinMode(recordLed,OUTPUT); // 录制时点亮的 LED
  pinMode(replayLed,OUTPUT); // 回放时点亮的 LED
  digitalWrite(recordLed,LOW); // 关闭 LED
  digitalWrite(replayLed,LOW); // 关闭 LED
  pinMode(recordPin, INPUT_PULLUP);
  pinMode(stopPin, INPUT_PULLUP);
  Serial.begin(31250); // 以 MIDI 波特率启动串口
}

//loop: 等待串口数据，并解释消息
void loop () {
  checkIn(); // 检查是否有数据到达输入
  if(state == 0) checkOut(); // 检查是否需要发送任何数据
  getControls(); // 读取开关状态
}

void getControls(){
  static long debounce = 0;
  static long debounceTime = 25; #A
  boolean rec = !digitalRead(recordPin);
  if(!recording && rec && digitalRead(stopPin) && millis() > debounce){
    recording = true;
    debounce = millis() + debounceTime;
    if(playback){
      playback = false;
      wipeBuffer();
    }
    startTime = millis();
    digitalWrite(recordLed, HIGH);
  }
  if(recording && !rec && millis() > debounce){ //去抖动
    recording = false;
    playback = true;
    debounce = millis() + debounceTime;
    time[place] = 0; // 标记缓冲区末尾
    bufferTime = millis() - startTime;
    digitalWrite(recordLed, LOW);
    prepBuffer();
  }
  if(!digitalRead(stopPin)){
    recording = false;
    playback = false;
    wipeBuffer();
  }
}

void wipeBuffer(){ #B
  for(int i =0; i<bufferLength; i++){
    time[i] = 0L;
  }
  place = 0;
}

void prepBuffer(){ // 设置缓冲区，为下一次播放做准备 #C
  int i=0;
  while(time[i] != 0){
    time[i] += bufferTime;
    i++;
  }
  place = 0;
}

void checkIn(){
  static byte note = 60;
  if (Serial.available() > 0) {
    // 读取传入的字节：
    byte incomingByte = Serial.read();
    Serial.write(incomingByte);
    switch (state){
      case 0:
        // 查找状态字节、我们的通道、音符开
        if (incomingByte == ( 0x90 | channel)){ // 只读取一个通道
          noteDown = HIGH;
          state=1;
        }
        // 查找状态字节、我们的通道、音符关
        if (incomingByte == (0x80 | channel)){ // 只读取一个通道
          noteDown = LOW;
          state=1;
        }
        // 查找任何触后或程序消息
        if ((incomingByte & 0xE0) == 0xC0){
          state=4; // 只需等待数据
        }
        // 查找任何控制或复音触后
        if ((incomingByte & 0xE0) == 0xA0){
          state=3; // 只需等待两个字节的数据
        }
        // 查找任何音高轮或通道模式数据
        if ((incomingByte & 0xF0) == 0xA0 || (incomingByte & 0xF0) == 0xB0){
          state=3; // 只需等待两个字节的数据
        }
        break;
      case 1:
        // 获取要播放或停止的音符
        if(incomingByte < 128) {
          note=incomingByte;
          state=2;
        }
        else {
          state = 0; // 重置状态机，因为这里应该是音符编号
        }
        break;
      case 2:
        // 获取力度
        if(incomingByte < 128) {
          doNote(note, incomingByte, noteDown); // 对音符开消息进行处理
        }
        state = 0; // 重置状态机以重新开始
        break;
      case 3: // 要丢弃的第一个字节
        state = 4; // 下一个要丢弃的字节
        break;
      case 4: // 要丢弃的数据
        state = 0; // 重置状态机
    }
  }
}

void doNote(byte note, byte velocity, int down){
  // 如果在 '音符开' 命令中力度为 0，则将其视为音符关
  if ((down == HIGH) && (velocity == 0)){
    down = LOW;
  }
  // 对音符消息进行处理
  if(down == LOW) { // 在缓冲区中记录音符关
    bufferSave(0x80,note,velocity);
  }
  else {
    bufferSave(0x90,note,velocity);
  }
}

void noteSend(byte cmd, byte data1, byte data2) {
  cmd = cmd | channel;
  Serial.write(cmd);
  Serial.write(data1);
  Serial.write(data2);
}

void bufferSave(byte action, byte note, byte vel){
  // 将音符放入缓冲区中的下一个位置 #D
  if(recording){
    time[place] = millis();
    storeAction[place] = action;
    storeNote[place] = note;
    storeVel[place] = vel;
    place++; // 为下一次做准备
    if(place >= bufferLength) { // 到达缓冲区末尾
      // 因为录制键仍被按住，所以让它重新开始录制
      recording = false;
      playback = true;
    }
  }
}

void checkOut(){ // 检查是否需要从缓冲区发送任何数据
  if(playback && time[0] != 0L) {
    digitalWrite(replayLed,HIGH);
    if(millis() > time[place]){
      noteSend(storeAction[place], storeNote[place], storeVel[place]);
      time[place] += bufferTime; // 设置缓冲区条目，为下一次播放做准备 #E
      place++; // 指向下一个要播放的条目
      if(time[place] ==0) place = 0; // 回绕指针
    }
    digitalWrite(replayLed,LOW);
  }
}
```

#A 以毫秒为单位的时间，允许开关在状态转换后稳定下来
#B 仅擦除缓冲区的时间元素，因为当时间为零时，该条目被视为空
#C 现在我们知道录音持续了多长时间，可以将该时长加到事件的时间上，从而得到再次播放它的时间
#D 无需搜索空闲条目，每次发生音符事件时都会填充缓冲区
#E 现在我们已经播放了它，通过加上总录音时间来设置再次播放它的时间

至此，代码的整体结构应该看起来很熟悉了，但这里有一些新的元素。

`getControls` 函数实际上控制着录制和回放之间的功能切换。在开发过程中，我遇到了一些触点抖动的问题，因此有一个名为 `debounceTime` 的变量，用于控制模式切换的速度。当模式改变时，这个时间会被加到系统时间上，并且在此时间过去之前，即使开关似乎处于正确状态，也无法再次发生模式切换。

`checkOut` 函数在检查每个缓冲区条目时，会打开和关闭 Replay LED。由于程序大部分时间都在判断是否到了播放下一条目的时机，因此 LED 仅在极短时间内熄灭。结果就是它看起来一直亮着，但一旦缓冲区停止被读取，它就会熄灭。在 `bufferSave` 函数中，有一行代码用于检查是否达到缓冲区上限。缓冲区长度为 100 条消息，你不太可能超过这个限制。如果超过了，代码会循环回开头并开始覆盖之前的笔记。你或许想为系统添加一个溢出 LED，并在此处将其点亮，然后在 `wipeBuffer` 函数中将其关闭，但我认为这并无必要。

## 总结

好了，以上就是通过拦截和操控 MIDI 消息所能实现的一些技巧。毕竟，MIDI 消息告诉音响系统该做什么，而且正如你所见，操控起来很简单。它只涉及对某个参数进行加减某个数值，或者存储消息并在稍后发送。

利用本章学到的相同技术，你还可以实现更多技巧。比如，一个系统可以定期发送声像变化的控制器变化消息，让乐器在立体声场中自动来回扫掠；或者让某个音符触发快速的扫掠或位置变化。又或者，制作一个 MIDI 循环踏板，但这次拥有两个或更多缓冲区，可以同时写入和输出，从而实现循环叠加。再比如，一个系统让你可以继续用 C 调演奏，但能自动移调到任何你想要的调式。一旦掌握了这些基本技能，想象力就是你唯一的限制。

以上所有内容都局限于修改 MIDI 消息。在下一章中，你将学习如何制作 MIDI 控制器或乐器，将某些物理动作转化为 MIDI 信号。这将开启一个充满可能性的全新世界。