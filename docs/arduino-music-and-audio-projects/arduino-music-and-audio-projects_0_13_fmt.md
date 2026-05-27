# 第 13 章 *SpoonDuino*

我半开玩笑地将 SpoonDuino 描述为：

**世界上最精密的、基于勺子的、加法合成的波形表乐器。**

话说回来，到底有多少种基于勺子的乐器呢？好吧，我知道第 [5 章](http://dx.doi.org/10.1007/978-1-4842-1721-4_5) 里有个勺子电话（spoon-o-phone），但我想其他就不多了。SpoonDuino 的诞生是为了响应一项竞赛——设计一款由布鲁内尔大学 Beam 音乐节主办的独立便携式乐器，而我在截止日期前 10 天才得知这个比赛。因此，整个项目的设计、搭建和编程在不到 10 天内完成，我用了手头所有能找到的材料，因为没时间订购新零件。最终，我对结果相当满意。其他人想必也这么认为，因为它赢得了比赛，奖品是一个 Novotronic MIDI 键盘。这是本书中最复杂的项目，融合了其他章节探讨的多个元素，需要较高的技能水平才能完成。

你可以在此处观看 SpoonDuino 的实际演示视频：[`vimeo.com/38466551`](https://vimeo.com/38466551)。

## 什么是 SpoonDuino？

SpoonDuino 的核心是一个波形表声音发生器。它输出一组预先计算好的波形。

每组波形包含 16 个波形，每个波形有 256 个双字节（2 字节）采样点，因此每组波形需要 8K 的存储空间。每个波形由基波到第 11 次谐波的混合组成，并且该组中的每个连续波形，其每个谐波都遵循不同的包络线。

演奏 SpoonDuino 时，需要将一把勺子放在导电垫上，并计算接触点的 X 和 Y 坐标。X 位置决定音符的频率，Y 位置决定扫描波形组的速度。有几种模式可以将 X 和 Y 位置解释为声音。

SpoonDuino 的控制通过一个 LCD 显示屏实现，该显示屏显示由按钮导航的菜单。它内置了音频放大器和音量控制，以及一个多功能插座。该插座可用于连接额外的外置扬声器以增加音量，或用于波形表下载链接。SpoonDuino 由八节 AA 电池供电，如果需要，可以使用充电电池。

波形组由计算机上使用 `Processing` 编写的程序计算得出，用户界面则由运行 `TouchOSC` 应用的 iPad 或安卓平板电脑提供。一旦定义了波形组，就可以将其保存到磁盘并赋予文本名称，然后连同名称一起下载并存储在 SpoonDuino 中。波形组的定义可以从 `Processing` 中保存，并在之后重新加载以进行修改和微调。你使用的文件名的前八个字母会自动分配给波形名称。SpoonDuino 可以在其非易失性存储器中存储多达 32 个波形表组，因此一旦波形存储完毕，SpoonDuino 就可以完全独立运行。波形组在演奏前选择；一次只能演奏一个波形组。

![](img/index-332_1.jpg)

虽然 SpoonDuino 硬件支持使用两把勺子，但目前软件只使用其中一把。如果你自己制作版本，可以扩展软件以使用两把勺子。图 13-1 显示了用于定义波形组的 `Processing` 用户界面，以及右侧该组中每个波形的小型表示。

**图 13-1.** 一个典型的 SpoonDuino 波形组

其理念是每个谐波都有自己的包络线，由谐波框中的滑块控制。因此，在图 13-1 所示的波形组中，基波迅速达到峰值，然后缓慢衰减。另一方面，二次谐波一开始就全力输出，然后迅速衰减至无声。三次谐波也是如此，但衰减得更快。四次谐波延迟一段时间后才上升至峰值，然后再次衰减，七次谐波也类似。该波形不包含任何第五、六、八、九、十或十一次谐波。声音在其持续时间内谐波成分的变化是自然声音的特性，因此 SpoonDuino 试图以粗略的方式模拟这一点。

使用 iPad 作为界面，你可以通过一个连续自然的指部动作来设置滑块。

![](img/index-333_1.png)

## SpoonDuino 构建模块

既然你已经了解了 SpoonDuino 的功能，让我们看看需要哪些组件来使其工作。所有功能模块如图 13-2 所示。

**图 13-2.** SpoonDuino 框图

图 13-2 显示了 SpoonDuino 本身，以及用于定义和下载波形组的笔记本电脑和平板电脑。有一堆连接到 Arduino 的“常规”部件，比如菜单按钮、接触垫、勺子和 RGB 显示 LED。然后是一些临时性的部件，比如运行 `Processing` 并通过 Wi-Fi 与平板电脑通信以定义和下载波形组的笔记本电脑。

最后是让这一切运转起来的关键部件——挂载在 `I2C` 总线上的 LCD 和波形存储 EEPROM，以及 D/A 转换器和波形存储 SRAM（静态随机存取存储器）。

波形通过 `I2C` 总线下载到 EEPROM 中。这是一种非易失性存储，但用它来输出音频波形速度太慢了。当你想加载一组波形在 SpoonDuino 上播放时，它会从 EEPROM 传输到 SRAM 中，准备作为音频波读出。这个过程在电子学上相当缓慢，但由于只需大约半秒钟，从用户交互的角度来看几乎是瞬间完成的。这种传输并不频繁，因此 `I2C` 总线也可以用来驱动 LCD，从而减少了 Arduino 所需的引脚数量。

`SPI` 总线同时连接到 D/A 转换器和 SRAM；当需要时，从中断服务程序（`ISR`）中从 SRAM 读取一个两字节的样本，然后传输到 D/A 转换器。D/A 转换器的输出通过一个滤波器和音量控制连接到音频放大器。

接触垫的工作原理与第 5 章中使用的触摸屏类似；不过，这里是用勺子来拾取施加在垫子上的电压。通过观察拾取电压与施加电压之间的关系，可以测量出勺子接触垫子的位置距离。这样就得到了 X 坐标测量值。然后，电压会从垫子的左右两侧移除，并施加到顶部和底部。同样，从勺子拾取的电压会告诉你它在垫子上的纵向位置，即 Y 坐标测量值。

## 演奏模式

SpoonDuino 可以在四种模式之一中演奏。每种模式对返回的 X 和 Y 勺子位置有不同的利用方式。这四种模式在图 13-3 中得到了最好的总结。

| 触摸垫 | 静态模式 | 快速遍历 |
| :--- | :--- | :--- |
| **单次触发** | 波形 | 波表 |
| | 表 | 单次通过 |
| | 频率 | 频率 |
| **触摸垫** | **静态量化** | **循环** |
| | 波形 | 快速遍历 |
| | 表 | 波表 |
| | 频率 | 频率 |

**图 13-3.** SpoonDuino 演奏模式

模式的名称反映了它的功能。*静态*模式简单地根据 Y 坐标给定的波表获取波形，频率则由 X 值给出。这是一种连续变化的频率。而静态量化模式（Q 代表量化）只输出对应于全音符的频率。右侧的两种演奏模式都会自动循环遍历波表；单次触发模式对表中的所有波形执行一次单次通过。这次通过的速度由 Y 坐标决定。循环模式类似，只是表格会连续不断地重复遍历。

这些模式通过菜单控件进行访问。

## 菜单

菜单通过四个按钮——菜单、确认、减号和加号——来访问，操作非常简单。菜单按钮循环切换四个主要选项——播放、加载、保存和获取波形。一旦显示某个选项，加号和减号按钮会循环浏览该选项下的子选项。确认按钮则选择该选项。这些选项在图 13-4 中进行了总结。

| **菜单按钮** | **播放** | **加载** | **保存** | **获取波形** |
| :--- | :--- | :--- | :--- | :--- |
| | 演奏模式 | 加载要播放的波形 | 保存正在播放的波形 | 从发生器加载波形 |
| | 单次触发 | 从插槽 0 加载 | 保存到插槽 0 | |
| | + 循环 | - 静态 | | |
| | | 静态量化 | | |
| | | 从插槽 31 加载 | 保存到插槽 31 | |
| **确认按钮** | **执行所选选项** | | | |

**图 13-4.** 菜单选项

你想要播放的波形表组可以从非易失性存储器中的波形表库中加载，也可以从运行着处理波形生成程序的连接电脑上加载。这会将这些数据加载到快速但易失性的存储器中以播放声音。一旦数据位于易失性存储器中，就可以通过“保存”菜单选项将其保存到非易失性存储器中。每组波形表在生成时由电脑赋予一个八个字符的名称，该名称会与加载或保存的插槽编号一起显示在 LCD 上。

## 原理图

在书籍格式中，原理图最好分部分来考虑，但完整的、可缩放的 PDF 版本可在本书的网站上获取。

### Arduino 与电源

Arduino 本身并非官方 Arduino，而是来自 Spikenzie Labs 的一个套件或 PCB，名为 `Minuino`。我是在参加 2011 年开源硬件会议时在一个“幸运袋”里得到的。你可以使用它，或者搭建一个独立电路或洞洞板。关键在于你不需要板上的 USB 转串口转换器；那个转换器是外接的，以便用于其他项目。我使用了一根 USB 转串口 TTL 线，并将其连接到前面板上的 5 针 DIN 插座上。这与普通的 MIDI 连接器类型相同；同样，你可以使用任何插头。它还从立体声音频放大器的右侧传输了两个信号，以便使用外部扬声器。请注意，如果你能方便地使用 USB 插座，使用“真正的” Arduino 也完全没有问题。

电源来自一个装有八节 AA 电池的电池盒，提供 12V 电源。然而，我没有使用普通的线性稳压器来消耗多余的电能，而是使用了一个小型开关模式降压转换器，以高效地将这 12V 转换为 5V。我为此使用了 Austin MiniLynx 12V 电源模块，但也有很多替代方案。这确保了电池将每一分电力都用于为系统供电。最后，用于快速访问波形表的 SRAM 需要 3.3V 电源。我使用了一个 A033 稳压器从 5V 线路产生这个电压。同样，这里可以使用许多 3.3V 线性稳压器；这些只是我手头有的。这一部分的原理图如图 13-5 所示。

| | | |
| :--- | :--- | :--- |
| 传输/编程插座 | | |
| 右扬声器输出 | | |
| 复位 | | |
| TXD | | |
| RxD | | |
| **Austin MiniLynx 12V 电源模块** | +5V | Vout |
| | 100nF | Trim |
| | 47uF | 1K4 |
| ATmega 328 | Gnd | |
| Arduino | 开/关 | + |
| | Vin | |
| 电池组 | | 12V |
| 12V | Minuino | |
| | 使能 | |
| 8 X AA | | |
| 3.3V 稳压器 | +5V | +3.3V |
| | Vin | Vout |
| A033 | | 100nF |

Gnd
---

100nF

47uF

**图 13-5.** Arduino 与电源

### I2C 总线

`I2C` 总线包括用于永久保存波表库的非易失性 `EEPROM` 存储器，以及用于显示菜单选项的 `LCD`。这一部分的原理图如图 13-6 所示。

![](img/index-337_1.png)

**图 13-6.** `I2C` 总线组件

`I2C` 的数据线和时钟线上有 4.7K 上拉电阻，`LCD` 通过一个 `PCF8574AP` 接口芯片连接。如果你愿意，也可以购买集成了 `LCD` 和 `I2C` 接口的模块；你只需要使用合适的库来访问它即可。有一个备用线路可用于控制 `LCD` 的背光（如果需要的话），但我没有连接它，因为我看不出有什么理由要关闭它。我使用的 `EEPROM` 是两块 `24FC256` 芯片，同样是因为我手头有它们。然而，我只有表面贴装元件，所以我不得不用一小条 `PCB` 制作了一个转接板。

### SPI 总线

`SPI` 总线同时包含 `D/A` 转换器和 `SRAM` 存储器；它们轮流被访问。`MCP4921` 是一个 12 位 `D/A` 转换器，其参考电压来自电源轨。1.5K 电阻和 10nF 电容重建滤波器通过一个 50K 对数电位器馈入音频放大器的输入端。该放大器来自我在旧货摊上买到的一对电脑音箱。我从其中一个音箱中取出内部放大器，并将扬声器安装在电路板上。它就是 `SpoonDuino` 右侧那个不寻常的弧形舱体。`23K256` 被组织为 32K×8 位的串行存储器。这是一个 3.3V 器件，因此需要以此电压供电。此外，输入到该器件的信号不得超过 3.3V。为防止这种情况发生，从 `Arduino` 进入该芯片的信号通过一个集电极开路同相缓冲器传递。输出通过一个电阻上拉到 3.3V。这比用电阻分压法降低电压要好得多。从存储器返回的信号输出 (`SO`) 直接进入 `Arduino`，因为其电压刚好足以在 5V 系统中被识别。电路这一部分的原理图如图 13-7 所示。

![](img/index-338_1.png)

**图 13-7.** `SPI` 总线电路

### 收尾工作

电路的其余部分包括导电垫、`RGB LED`、菜单按钮和勺子。导电垫由一片导电塑料制成。这种材料最初用于电子电路板防静电储存的塑料袋。但你可以从 `Adafruit` 等地方购买，称为 `Velostat` 或 `Linqstat`。基本上，需要有四个连接点，每边一个。更多细节将在下一节介绍构造时讨论。勺子本身连接到两个模拟输入。尽管当前软件只激活了一个勺子，但我预留了使用两个勺子的接口。我用的勺子是从旧货店买的，不到 1 美元买了六个。唯一需要确保的是手柄是绝缘的，这样你就无法接触到任何金属部分。如果接触到，就会向系统注入噪声，软件将难以判断勺子是否与导电垫接触。

四个菜单按钮使用一个模拟输入引脚，并采用二进制加权 `D/A` 转换器为每个按钮提供唯一的读数。二进制加权 `D/A` 转换器已在上一章中描述过。你可能想让按钮颜色不同。我制作时只有三种不同颜色的按钮；它们是第[7 章](http://dx.doi.org/10.1007/978-1-4842-1721-4_7)的 `DunoCaster` 项目剩下的。最后，`LED` 指示灯使用了一个 `RGB LED`，尽管当前软件并未使用其全部色彩潜力。当勺子与导电垫接触时，它会从红色切换为蓝色。

这些最后的部件如图 13-8 所示。

![](img/index-339_1.png)

**图 13-8.** `SpoonDuino` 外设

### 构造

整个乐器安装在一个小型飞行箱（13 x 8.5 x 3.75 英寸）内，并在一块 2.25 英寸厚的胶合板上构建，将其切割成恰好能放入箱中的尺寸。我首先为所有部件钻孔，然后给木板涂了两层浅橡木色清漆。见图 13-9。

![](img/index-340_1.jpg)

![](img/index-340_2.jpg)

**图 13-9.** 前面板

在木板底部，我沿着两个长边用环氧树脂粘合了 3/8 x 1 英寸的 `L` 形铝条。这意味着电路板需要稍微用力推才能装入箱中。为了让环氧树脂有附着点，我在 `L` 形铝条的短边上钻了 1 毫米的孔，并在木板上钻了 3 毫米的盲孔。大部分电子元件构建在一块 5 x 3 英寸的条板上，该条板安装在三个 10 毫米的螺纹支柱上，如图 13-10 所示。支柱拧在条板上，然后用环氧树脂粘在木板上。`Minuino` 板用四个 `M3` 螺丝和螺母固定在条板上。

![](img/index-341_1.jpg)

**图 13-10.** 电子电路板和铝制导轨

然后，我将音量控制、菜单开关、勺子插座和 `DIN` 连接器添加到面板上。我安装了扬声器，并固定了从电脑音箱中拆出的放大器板。在这个阶段，项目看起来如图 13-11 所示。

![](img/index-342_1.jpg)

**图 13-11.** 大部分前面板组件

主电路板随后构建完成，上面有小型 `PCB`，通过热熔胶将表面贴装元件固定在条板上。互连采用 `30 AWG` 绕接线。主电路条板构建完成，准备连接到前面板组件。此时它看起来如图 13-12 所示。你看不到 3.3V 稳压器，因为我将元件安装在条板的底面。

![](img/index-342_1.jpg)

**图 13-12.** 准备接线的主电路板

导电垫由一块 1/16 英寸厚、6 英寸 x6 英寸的亚克力板制成。每边钻孔，两端各一个，中心位置距边缘约 1/4 英寸处再钻一个。这些孔直径为 2.5 毫米，以容纳 `M2.5` 螺丝和 `M3` 垫圈。亚克力板用 `Velostat` 包裹，覆盖顶面，并约有 1 英寸折到下面。我使用了一些喷胶，以确保亚克力板和 `Velostat` 之间没有褶皱或气泡。我在面板正面放置了粘性铜条，以便与导电垫的每一边接触。每边中心的螺丝用于与导电垫的边进行电气连接。在拧紧所有螺丝之前，我使用少量导电漆作为导电胶，以形成良好的连接。螺丝螺母上缠绕的焊片或导线用于与 `Arduino` 引脚建立电气连接。这听起来比实际复杂，从图 13-13 可以看出。

![](img/index-343_1.jpg)

**图 13-13.** 导电垫横截面

电池座用热熔胶固定在面板上，其他元件则连接到主电路板。`LCD` 在角落处用热熔胶固定。热熔胶的好处是，虽然它能形成牢固的连接，但如果需要拆开，总是可以将其剥离。在这个阶段，底面看起来非常拥挤，如图 13-14 所示。

![](img/index-344_1.jpg)

**图 13-14.** 完成的底面

勺子的手柄上使用 `M3` 螺母和螺栓连接了导线。然后，为了使其与手绝缘，我用一段自融胶带缠绕手柄。这给手柄带来了一种触感良好的橡胶质感。我确实尝试过用橙色细绳缠绕手柄，虽然看起来很棒且效果不错，但在展出不到一天后就开始出现松弛和松脱的迹象。图 13-15 展示了完成的乐器。

![](img/index-344_1.jpg)

**图 13-15.** `SpoonDuino`

### 软件

该软件由三部分组成：`Arduino` 中的嵌入式软件、笔记本电脑或计算机上的软件，以及 `iPad` 或安卓设备上的软件（更具体地说是应用程序）。

遗憾的是，`Processing` 中的波表计算程序和 `Arduino` 的代码都相当长；不过，此处提供了完整代码，以便您复现我所做的工作。

#### iPad/安卓应用

对大多数人来说，在 `iPad` 上编写应用并不容易，因为要将任何内容安装到 `iPad` 上都需要经过苹果公司的批准，且等待时间漫长。幸运的是，有一种变通方法，即使用可定制的应用。我在此选择的应用名为 `TouchOSC`，它旨在将 `iPad` 触摸屏的触控转换为 `OSC` 消息。请记住，我们在[第 8 章](http://dx.doi.org/10.1007/978-1-4842-1721-4_8)中介绍过 `OSC` 消息。此外，还有一个适用于安卓设备的版本。

除了该应用，还有一个免费下载的编辑器，允许您创建自定义布局并将其安装到设备上。我使用该编辑器制作了一组滑块，用于设置波形中每个谐波的包络。我的布局编辑器文件可在本书网站上找到。（由于是二进制文件，无法打印出来。）您可以在[此链接](http://hexler.net/blog/post/touchosc-1.9.0-for-android-and-ios-out-today)了解该应用的全部信息。制作屏幕并自定义每个预定义对象在被触摸时发送的 `OSC` 消息相当容易。图 13-16 展示了 `TouchOSC` 布局编辑器的实际运行情况。

![](img/index-345_1.jpg)

**图 13-16.** 带有 `SpoonDuino` 布局的 `TouchOSC` 编辑器

#### 波计算软件

系统中实际计算波表的部分将在您的笔记本电脑或计算机上运行。

它从平板电脑接收输入，并将数据输出到`SpoonDuino`。该软件使用`Processing`语言编写，这是一种`Java`的变体，可在`Windows`、`Mac`或`Linux`操作系统上运行。该软件可免费下载，下载地址为[ https://processing.org/](https://processing.org/)。它最近已更新至版本3，并且未来几年内可能不会再次更改。

该程序需要与平板电脑和`Arduino`进行通信，因此需要几个第三方库。幸运的是，下载和安装这些库的过程已很好地集成到`Processing 3`中。

您需要`controlP5`和`oscP5`库，其他所有库都包含在该语言的默认发行版中。您需要运行的代码清单如清单 13-1 所示，且相当长。

## 清单 13-1. Processing 中的波计算软件

```
/**

* TouchOSC 加法合成器输入 1

*

* 用于加法合成波形定义器

* 每个分音 16 步

* 作者：Mike Cook 2015 年 11 月

* 需要 Processing 3

* 以及运行 TouchOSC 的平板电脑来更改滑块

* 如果连接遇到问题，请创建一个临时网络并加入该网络

*/

import processing.serial.*;

import controlP5.*;

import oscP5.*;

import netP5.*;

OscP5 oscP5;

NetAddress myRemoteLocation;

ControlP5 synth;

Textlabel loadLab, saveLab, fund, h2, h3, h4, h5, h6, h7, h8, h9, h10, h11;

PrintWriter output;

Serial port; // 从 Serial 类创建对象

String iPadIP = "169.254.46.38"; // *** 将此更改为您的 iPad / iPhone 的地址 ***

String adaptor = "/dev/tty.usbserial-A600eudM"; // *** 要使用的设备驱动程序名称 ***

String[] lines; // 用于输入文件

String waveName="Wave Name";

String savePath;

boolean [] buttonPressed = new boolean [2];

boolean [] multiFadeNeedsRedraw = new boolean [11];

boolean mouseHit = false, loadCallback = false, saveCallback = false;

float [][] multiFade = new float [11][17];

float incSin = TWO_PI/256.0; // 用于查找表 x 轴的转换

int[][] waveform = new int[16][256];

int faderHeight = 90;

int faderWidth = 245;

int buttonNumber = -1;

void setup() {

size(850, 790);

frameRate(30);

background(0);

colorMode(RGB, 255);

for (int i = 0; i < 11; i++) multiFadeNeedsRedraw[i] = true;

buttonPressed[0] = false;

buttonPressed[1] = false;

portConnect();

// 启动 oscP5，监听端口 8000 的传入消息

oscP5 = new OscP5(this, 8000);

// 将 iPod 上的本地 IP 地址设置为此地址

myRemoteLocation = new NetAddress(iPadIP, 8080); // iPad 上的本地 IP

// 选择静态 IP 地址时，请确保其与主机位于同一域中

defineLabels();

updateiPad();

}

void oscEvent(OscMessage theOscMessage) {

String addr = theOscMessage.addrPattern();

println(addr); // 取消注释以查看原始消息

int startOfNumber = addr.indexOf("/push");

if (startOfNumber != -1) { // 收到按钮消息

buttonNumber = getNumber(addr, startOfNumber + 5);

if (theOscMessage.get(0).floatValue() != 0.0) { // 按钮按下

println("按下 "+ buttonNumber);

buttonPressed[buttonNumber - 1] = true;

} else { // 按钮释放

// println("释放 "+ buttonNumber);

buttonPressed[buttonNumber - 1] = false;

}

multiFadeNeedsRedraw[0] = true; // 仅重绘推子 0

}

// 查找推子消息

if (addr.indexOf("/1/multifader") != -1) {

int fader = 0;

String list[] = split(addr, '/');

if (list[2].length() == 12) fader = int(list[2].substring(10, 12));

if (list[2].length() == 11) fader = int(list[2].substring(10, 11));

fader--; // 补偿基于零的数组

// println(fader);

int x = int(list[3]);

multiFade[fader][x] = theOscMessage.get(0).floatValue();

// println(" x1 = "+multiFade[0][x]); // 取消注释以查看 x 值

multiFadeNeedsRedraw[fader] = true;

}

}

int getNumber(String s, int look) {

int number = -1, i = 0;

char p = '0';

if (s.length() > look) {

number = 0;

for (int k = look; k < s.length(); k++) {

p = s.charAt(look + i);

i++;

if (p >= '0' && p <= '9') number = (number * 10) + (int(p) & 0x0f);

}

}

return(number);

}

void draw() {

// 检查屏幕是否需要更新

for (int i = 0; i < 11; i++) {

if (multiFadeNeedsRedraw[i] == true) {

drawFader(i); // 仅在需要时重绘屏幕

multiFadeNeedsRedraw[i] = false;

}

}

// 检查按钮状态

if (buttonPressed[1] || saveCallback) { // 保存按钮

saveCallback = false;

calculateWaveform(); // 计算波形表

displayWaveforms();

buttonPressed[1] = false; // 标记已执行操作

saveWave(); // 保存到磁盘

}

if (buttonPressed[0] || loadCallback) { // 加载按钮

loadCallback = false;

buttonPressed[0] = false; // 标记已执行操作

loadWave(); // 从磁盘加载

}

}

void calculateWaveform() {

float sf = scaleFactor();

float temp;

// println("缩放因子为 " + sf );

for (int j = 0; j < 16; j++) {

for (int i = 0; i < 256; i++) { // 计算表中的条目

temp = 0;

for (int k = 0; k < 11; k++) { // 对于每个谐波

temp += sf * multiFade[k][j + 1] * (sin(i * incSin * (k + 1)));

}

waveform[j][i] = int(255 * temp);

}

}

}

void displayWaveforms() {

int y = 48;

fill(0, 0, 0);

rect(580, 0, 850, 790); // 清除之前的波形

strokeWeight(1);

noFill();

stroke(255, 255, 255);

for (int table = 0; table < 16; table++) {

y = 44 + (48 * table);

for (int x = 0; x < 255; x++) {

point(x + 580, y - (waveform[table][x] / 12));

}

}

}
```

float scaleFactor() { // 计算波形的整体缩放因子
    float sum, maxSum = 0.0;
    for (int j = 0; j < 16; j++) { // 遍历每个表
        sum = 0;
        for (int i = 0; i < 11; i++) {
            sum += `multiFade`[i][j + 1]; // 求和
        }
        if (sum > maxSum) maxSum = sum; // 获取最大振幅
    }
    if (maxSum <= 0.0) maxSum = 1; // 防止无穷大
    return(1.0 / maxSum);
}

`void drawFader(int fader)` { // 更新推子的屏幕图像
    int xOffset = 137, yOffset = 0;
    color cFill = `color`(0, 200, 200); // 青色
    // 绘制加载/保存按钮
    `noStroke`();
    if (`buttonPressed`[0]) `fill`(180, 180, 180);
    else `fill`(90, 90, 90);
    `rect`(65, 48, 32, 32);
    if (`buttonPressed`[1]) `fill`(180, 180, 180);
    else `fill`(90, 90, 90);
    `rect`(468, 48, 32, 32);

    // 绘制推子
    if (fader != 0) {
        xOffset = ((fader+1) % 2) * ( `faderWidth` + 30);
        yOffset = ((fader+1) / 2) * 130;
        switch(((fader+1) / 2)) {
            case 1:
                cFill = `color`(0, 153, 0); // 绿色
                break;
            case 2:
                cFill = `color`(200, 200, 0); // 黄色
                break;
            case 3:
                cFill = `color`(153, 0, 153); // 紫色
                break;
            case 4:
                cFill = `color`(240, 64, 0); // 橙色
                break;
            case 5:
                cFill = `color`(250, 30, 30); // 红色
                break;
        }
    }
    `strokeWeight`(2);
    `noFill`();
    `stroke`(cFill);
    `rect`(15+ xOffset, 15 + yOffset, `faderWidth` + 15, `faderHight` + 15); // 外框
    for (int x=1; x<17; x++) {
        `noStroke`();
        `fill`(40, 40, 40);
        `rect`( x*16+4+ xOffset, yOffset + 16, 12, `faderHight` + 13); // 空白矩形
        `fill`(cFill); // 绘制实心方块，标记推子位置
        `rect`( x*16+4+ xOffset, yOffset + 15+(1-`multiFade`[fader][x])*`faderHight`, 12, 12);
    }
    `calculateWaveform`();
    `displayWaveforms`(); // 在屏幕侧面显示波形
}

`void savePathCall(File selection)` {
    if (selection == null) {
        // 如果未选择文件
        println("未选择输出文件...");
    } else {
        // 如果选择了文件，打印文件夹路径
        `savePath`= selection.getAbsolutePath();
        waveName = `savePath`;
        println("保存路径"+`savePath`);
        // 逐步裁剪路径名，直到只剩下文件名
        while (waveName.indexOf('/') != -1) {
            waveName = waveName.substring(1, waveName.length() );
        }
        // 通过追加空格使文件名长度为 8
        while (waveName.length() < 8) waveName = waveName + " ";
        output = `createWriter`(`savePath`+".asw"); // 添加文件扩展名
        output.println(waveName); // 将文件名保存为文件的一部分
        for (int i = 0; i < 11; i++) { // 遍历每个谐波滑块
            for (int j = 1; j <17; j++) { // 遍历每个滑块
                output.println(`multiFade`[i][j]);
            }
        }
        // 整理文件
        output.flush(); // 写入剩余数据
        output.close(); // 完成文件写入
    }
}

`void saveWave()` { // 将波形定义保存到磁盘
    `selectOutput`("选择保存波表的位置", "savePathCall"); // 打开文件选择器
    // 其余操作由回调函数处理
}

`void loadWave()` { // 从磁盘加载波形定义
    `selectInput`("选择波形文件", "doLoadWave"); // 打开文件选择器
}

`void doLoadWave(File selection)` {
    int k=1;
    if (selection == null) {
        // 如果未选择文件
        println("未选择文件...");
    } else {
        String loadPath = selection.getAbsolutePath();
        println(loadPath);
        lines = `loadStrings`(loadPath);
        for (int i = 0; i < 11; i++) { // 遍历每个谐波滑块
            for (int j = 1; j <17; j++) { // 遍历每个滑块
                `multiFade`[i][j] = `Float.valueOf`(lines[k]);
                k++;
            }
        }
        for (int i =0; i<11; i++) `multiFadeNeedsRedraw`[i] = true;
        `calculateWaveform`();
        `displayWaveforms`(); // 在屏幕侧面显示波形
        waveName = lines[0];
        while (waveName.length() < 8) waveName = waveName + " "; // 针对短波形名称的文件
        // println("波形名称是 " + lines[0]);
        `updateiPad`(); // 更新 iPad
    }
}

`void updateiPad()` { // 更新 iPad
    String message, finalMessage;
    for (int i=0; i<11; i++) { // 遍历每个推子
        message = "/1/multifader" + `str`(i+1);
        for (int j = 1; j<17; j++) { // 遍历推子中的每个滑块
            finalMessage = message + "/" + `str`(j);
            `OscMessage` myMessage = new `OscMessage`(finalMessage);
            myMessage.add(`multiFade`[i][j]); // 向 OSC 消息添加一个浮点数
            `oscP5.send`(myMessage, `myRemoteLocation`);
            `bufDelay`(4); // 确保操作不会过快
        } // 结束推子中每个滑块的遍历
    } // 结束每个推子的遍历
}

`void portConnect()` { // 打开 SpoonDuino 连接的端口，并使用相同的速率
    // **********************************
    // 如果正在寻找的设备
    // 不可用，程序将
    // 连接到列表中的第一个设备
    // ************************************
    int portNumber = 99;
    String [] ports;
    // println(Serial.list()); // 取消注释可查看完整串行设备列表
    ports = `Serial.list`();
    for (int j = 0; j< ports.length; j++) {
        if (adaptor.equals(`Serial.list`()[j])) portNumber = j;
    } // 遍历所有端口
    if (portNumber == 99) portNumber = 0; // 如果未找到我们的端口，则连接到第一个端口
    String portName = `Serial.list`()[portNumber];
    println("Connected to "+portName);
    // port = new Serial(this, portName, 57600);
    port = new `Serial`(this, portName, 38400);
    `port.bufferUntil`(10); // 每次换行时调用 serialEvent
}

`void serialEvent(Serial port)` { // 每次收到换行符时调用此函数
    String recieved = port.readString();
    // println(recieved + " from serial port");
    String startTransfer [] = `match`(recieved, "send");
}

# SpoonDuino 波形表合成器代码与配置指南

## 核心函数

```processing
void sendWave() {
  // 向 SpoonDuino 发送波形表
  float sf = `scaleFactor()`;
  float temp, maxTemp = -2, minTemp = 2;
  int entry, count = 0;

  println(`"now sending " + waveName`);
  for (int i = 0; i < 8; i++) `port`.write(`waveName`.charAt(i));
  println(`"scaling factor is " + sf`);

  for (int j = 0; j < 16; j++) {
    for (int i = 0; i < 256; i++) {
      // 计算表中的条目
      temp = 0;
      for (int k = 0; k < 11; k++) {
        // 对于每个谐波
        temp += sf * `multiFade`[k][j+1] * (sin(i * `incSin` * (k+1)));
      }
      if (temp > maxTemp) maxTemp = temp;
      if (temp < minTemp) minTemp = temp;
      entry = 2048 + int(2047 * temp);
      count++;
      `port`.write((entry >> 8) & 0xff); // 发送高位字节
      `port`.write(entry & 0xff); // 发送低位字节
    }
  }
  println(`" "`);
  println(`"Entry count is " + count`);
  println(`"max value " + maxTemp + " minimum value " + minTemp`);
}

void defineLables() {
  `synth` = new `ControlP5`(this);
  `loadLab` = `synth`.addTextlabel("label1")
    .setText("Load")
    .setPosition(66, 36)
    .setColorValue(0xfff0f0f0);
  `saveLab` = `synth`.addTextlabel("label2")
    .setText("Save")
    .setPosition(470, 36)
    .setColorValue(0xfff0f0f0);
  `fund` = `synth`.addTextlabel("label3")
    .setText("Fundamental")
    .setPosition(256, 4)
    .setColorValue(0xff00c8c8);
  `h2` = `synth`.addTextlabel("label4")
    .setText("2nd")
    .setPosition(135, 130)
    .setColorValue(0xff009900);
  `h3` = `synth`.addTextlabel("label5")
    .setText("3rd")
    .setPosition(420, 130)
    .setColorValue(0xff009900);
  `h4` = `synth`.addTextlabel("label6")
    .setText("4th")
    .setPosition(135, 260)
    .setColorValue(0xffc8c800);
  `h5` = `synth`.addTextlabel("label7")
    .setText("5th")
    .setPosition(420, 260)
    .setColorValue(0xffc8c800);
  `h6` = `synth`.addTextlabel("label8")
    .setText("6th")
    .setPosition(135, 390)
    .setColorValue(0xff990099);
  `h7` = `synth`.addTextlabel("label9")
    .setText("7th")
    .setPosition(420, 390)
    .setColorValue(0xff990099);
  `h8` = `synth`.addTextlabel("label10")
    .setText("8th")
    .setPosition(135, 520)
    .setColorValue(0xfff04000);
  `h9` = `synth`.addTextlabel("label11")
    .setText("9th")
    .setPosition(420, 520)
    .setColorValue(0xfff04000);
  `h10` = `synth`.addTextlabel("label12")
    .setText("10th")
    .setPosition(135, 650)
    .setColorValue(0xfffa1e1e);
  `h11` = `synth`.addTextlabel("label13")
    .setText("11th")
    .setPosition(420, 650)
    .setColorValue(0xfffa1e1e);
}

void mousePressed() {
  int x, y;
  x = mouseX;
  y = mouseY;
  if (x > 67 && x < 97 && y > 50 && y < 82) {
    mouseHit = true;
    noStroke();
    fill(180, 180, 180);
    rect(65, 48, 32, 32);
    loadCallback = true;
  }
  if (x > 470 && x < 499 && y > 50 && y < 82) {
    mouseHit = true;
    noStroke();
    fill(180, 180, 180);
    rect(468, 48, 32, 32);
    saveCallback = true;
  }
}

void mouseReleased() {
  if (mouseHit) {
    mouseHit = false;
    noStroke();
    fill(90, 90, 90);
    rect(65, 48, 32, 32);
    rect(468, 48, 32, 32);
  }
}

void bufDelay(long pause) {
  pause = pause + millis();
  while (pause > millis()) {
    // 什么也不做
  }
}
```

## 配置与连接

你不能直接拿这段代码就指望它能运行。你需要自定义几个变量来匹配你的硬件。这通过以下两行代码完成：

```processing
String iPadIP = "169.254.46.38"; // *** 将此更改为你的 iPad / iPhone 的地址 ***
String adaptor = "/dev/tty.usbserial-A600eudM"; // *** 要使用的设备驱动名称 ***
```

从平板设备上 TouchOSC 的设置页面获取 IP 地址；它被标记为“本地 IP 地址”。

如果您的网络更改了分配给设备的 IP 地址，这种情况可能会发生变化。当您插入 Arduino 时，可以从 Arduino 工具菜单中获取适配器设备名称。许多处理应用程序会假设 Arduino 在串行设备列表中的位置，但遗憾的是，这并不总是有效。只要您修改代码行以匹配您的 Arduino，这种方法就是万无一失的。

TouchOSC 应用必须设置为在端口 `8000` 上发送数据，并在端口 `8080` 上监听，不过您可以修改 Processing 代码中的这两行，以匹配 TouchOSC 使用的默认值。此外，在 TouchOSC 应用中，“主机”必须设置为运行 Processing 的计算机的 IP 地址。Processing 与您的平板电脑之间的连接将得到确认。当您在计算机屏幕上看到滑块时，请复制您在平板电脑上移动滑块的操作。我曾在一个网络路由器上发现，这种设置无法立即生效。解决方案是在本地网络的其他频道上创建一个临时网络，并让计算机和平板电脑连接到该网络。

屏幕右侧每个独立波形的显示只是一个粗略的指示。它会根据集合中最大的样本进行缩放，以填充分配给小波形显示的空间。因此，您可能会在调整一个谐波滑块时，发现不是该波形变大，而是所有其他波形变小，这实际上就是相对意义上正在发生的事情。

## Arduino 代码

代码清单 13-2 展示了需要上传到 Arduino 的代码，如果您想复现我的项目，则需要此代码。

就页数而言，它相当长，但仅占 Uno 可用总内存的不到 `40%`。您还需要加载一个经过特殊修改的 `LCD_I2C` 库版本，名为 `LCD_I2Cm`，以及同样由我修改过的主 I2C 库，以使其能够处理更大的缓冲区。这两个库都可以在本章的书籍网站上找到。

### 代码清单 13-2. Arduino 代码

```c++
/* SpoonDuino - 一种乐器
* 带勺子演奏设备的波形表合成器
* 作者：Mike Cook，2015 年 11 月
*/

#include <SPI.h>
#include <LCD_I2Cm.h>
#include <EEPROM.h>
#include <I2C.h>

#define Xpad1 4
#define Xpad2 3
#define Ypad1 2
#define Ypad2 7
#define spoon1 0
#define blueLED 5
#define greenLED 6
#define redLED 17
#define keys 2
#define CS_BAR 9
#define LATCH 8
#define SR_CS 10 // 静态 RAM 片选引脚
```

```markdown
#define `SR_SI` 12 // 串行数据输入

int `memoryAddresBase` = 0x50;

// 使用 I2C 地址初始化库

`LCD_I2Cm` `lcd`(0x20); // 为 `PCF8574A` 发送 I2C 地址，外部地址线 = 0

boolean `button`[4]; // 菜单按钮数组

boolean `lastButton`[4];

int `menu` =0, `menuMax` = 3;

String `menuTitle` [] = { "播放 ", "加载 ", "保存 ", "获取波形"};

// `autoIncDelay` - 自动递增前的延迟时间

// `autoIncPeriod` - 自动递增的速度

long unsigned int `autoIncDelay` = 800, `autoIncPeriod` = 150, `autoIncTrigger`=0, `autoInc`=0; int `value`[] = { 3, 0, 0, 0}; // 初始值

int `valueMax` [] = { 3, 31, 31, 0}; // 最大值

int `valueMin` [] = {0, 0, 0, 0}; // 最小值

// 音符 C1 D1 E1 F1 G1 A1 B1 C2 D2 E2 F2 的增量

int `noteLookup`[] = { 0x1125, 0x133e, 0x159a, 0x16e3, 0x19b0, 0x1cd6, 0x205e, 0x224a, 0x267d, 0x2b34, 0x2dc6 }; // 量化演奏的增量

String `playMenu` [] = { "单次 ", "循环 ", "静态 ", "静态量化"}; // 演奏选项选择

char `waveName` [] = { 'b', 'l', 'a', 'n', 'k', ' ', ' ', ' ', ' '}; // 波形名称数组 int `rawButton`;

int `xVal1`, `xVal2`, `yVal1`, `yVal2`, `thresh1`, `thresh2`, `key`;

boolean `retrigger` = false;

// ISR 变量

volatile long int `index` = 0;

volatile long int `increment` = 0x700;

volatile boolean `hush` = false;

volatile int `tableOffset` = 0;

boolean `tempHush` = false;

void `setup()`

{

// 初始化 A/D 控制引脚

`pinMode`(LATCH, OUTPUT);

`digitalWrite`(LATCH, HIGH);

`pinMode`(CS_BAR, OUTPUT);

`digitalWrite`(CS_BAR, HIGH);

// 初始化 SRAM 控制引脚

`pinMode`( SR_CS, OUTPUT);

`digitalWrite`( SR_CS, HIGH);

`pinMode`( SR_SI, INPUT);

// 初始化 LED 输出

`pinMode`(blueLED, OUTPUT);

`pinMode`(greenLED, OUTPUT);

`pinMode`(redLED, OUTPUT);

`digitalWrite`(redLED, LOW); // 打开红灯

`digitalWrite`(greenLED, HIGH);

`digitalWrite`(blueLED, HIGH);

`Serial`.begin(38400); // 启动串口输出

`I2c`.begin();

`I2c`.setSpeed(1); // 我的硬件只能在 800KHz 下工作

`Serial`.println("SpoonDuino 运行中");

`SPI`.begin();

`SPI`.setBitOrder(MSBFIRST);

`SPI`.setDataMode(SPI_MODE0);

// 将状态寄存器设置为字节模式

`digitalWrite`( SR_CS,LOW);

`SPI`.transfer(0x01); // 写入状态寄存器

`SPI`.transfer(0x41); // 页模式，禁用保持

`digitalWrite`( SR_CS,HIGH);

`SPI`.setClockDivider(SPI_CLOCK_DIV2); // 最高时钟速度

`lcd`.begin(8, 2);

// 在 LCD 上打印介绍信息。

`lcd`.print("SpoonDui");

`lcd`.setCursor(0,1);

`lcd`.print("no");

`delay`(1000);

`lcd`.setCursor(0,0);

`lcd`.print("By Mike ");

`lcd`.setCursor(0,1);

`lcd`.print("Cook");

`delay`(1500);

`lcd`.clear();

`menuSteup`(`menu`); // 启动菜单系统

`autoIncTrigger` = `millis`();

`hush` = true;

// 自动加载插槽 0 中的波形

`romReadWave`(0);

`readWaveName`(0);

// 启动 ISR

`setSampleTimer`();

`TIMSK2` = `_BV`(OCIE2B); // 输出比较匹配 B 中断使能

}

boolean `dir` = true;

long `tableTime`=0;

long `tableShiftRate` = 100;

void `loop()`{

`doMenu`();

`saveButtons`();

if(`millis`() > `tableTime`) {

if(`value`[0] == 0 || `value`[0] == 1) { // 如果处于播放模式：单次或循环

if(!`hush`) { // 如果当前未静音

if(`dir`) `tableOffset` += 512; else `tableOffset` -= 512;

if(`tableOffset` >= 7680) {

`dir` = false;

if(`value`[0] == 0) `hush` = true; // 单次模式下停止

}

if(`tableOffset` <= 0) `dir` = true;

}

`spoonRead`();

if(`hush`) `tableTime` = `millis`() + 100; else `tableTime` = `millis`() + `tableShiftRate`;

}

else { // 如果处于其他模式，目前仅静态或静态 Q 模式

`spoonRead`();

`tableTime` = `millis`() + 50; // 50 毫秒后再次更新

}

}

}

ISR(TIMER2_COMPB_vect){ // 中断服务程序，用于读取采样并发送至 A/D

if(!`hush`){ // 如果正在播放音符，则输出下一个采样

`index` += `increment`;

`outA_D`(`ramRead`(`tableOffset` + ((`index`>>8) & 0x1fe)) );

}

}

void `setSampleTimer`(){ // 以输出采样率启动定时器 2

```
TCCR2A = _BV(WGM21) | _BV(WGM20); // 禁用引脚 11 和引脚 3 的输出
TCCR2B = _BV(WGM22) | _BV(CS22);
OCR2A = 124; // 定义频率：120 = 16.13 KHz 或 62uS，124 = 15.63 KHz 或 64uS，248 = 8 KHz 或 125uS
TCCR2B = TCCR2B & 0b00111000 | 0x2; // 选择系统时钟的 8:1 预分频值
```

}

static int `workingValue`;

void `doMenu`(){

if(`readButtons`()) {

if(!`button`[0] && `lastButton`[0]){ // 菜单切换按钮

`menu` ++;

if(`menu` > `menuMax`) `menu` = 0;

if(`menu` == 2) `value`[2] = `value`[1];

`workingValue` = `value`[`menu`];

`menuSteup`(`menu`);

}

if(!`button`[1] && `lastButton`[1]){ // 确认此菜单选项

`value`[`menu`] = `workingValue`; // 保存新值

// 根据选项和菜单执行相应操作

`tempHush` = `hush`;

`hush` = true;

if(`menu` == 1) {

`lcd`.setCursor(0, 0);

`lcd`.print("加载中 ");

`romReadWave`(`workingValue`);

`readWaveName`(`workingValue`);

}

if(`menu` == 2) {

`lcd`.setCursor(0, 0);

`lcd`.print("保存中 ");

`romWriteWave`(`workingValue`);

`romWaveName`(`workingValue`);

}

if(`menu` == 3) { // 从 Processing 传输波形表

`getWaveTable`();

}

`hush` = `tempHush`;

`menuSteup`(`menu`); // 恢复菜单

}

if(!`button`[2] && `lastButton`[2]) {

if(`workingValue` > `valueMin`[`menu`]) `workingValue`--; else `workingValue` = `valueMax`[`menu`]; `updateValue`(`menu`, `workingValue`);

`value`[`menu`] = `workingValue`;

}
```

```c
if(!button[3] && lastButton[3]) {
    if(workingValue < valueMax[menu]) workingValue++; else workingValue = valueMin[menu]; updateValue(menu, workingValue);
    value[menu] = workingValue;
}
}

}

void updateValue(int m, int v){
    if(m == 0) {lcd.setCursor(0, 1); lcd.print(playMenu[v]);}
    if(m == 1) { // 加载菜单
        lcd.setCursor(5, 0);
        lcd.print(v);
        lcd.spc(2);
        displayLoadWaveName(v);
    }
    if(m ==2) { // 保存菜单
        lcd.setCursor(5, 0);
        lcd.print(v);
        lcd.spc(2);
        displayWaveName();
    }
}

void menuSteup(int n){
    lcd.setCursor(0, 0);
    lcd.print(menuTitle[n]);
    if(n == 0) { lcd.spc(2); lcd.setCursor(0, 1); lcd.print(playMenu[value[0]]); lcd.spc(1);}
    if(n == 1){ // 加载菜单
        lcd.print(value[1]);
        lcd.spc(2); // 清除其他值的残留显示
        displayLoadWaveName(value[1]);
    }
    if(n ==2){ // 保存菜单
        lcd.print(value[2]);
        lcd.spc(2); // 清除其他值的残留显示
        displayWaveName();
    }
    if(n ==3){ // 获取波形菜单
        lcd.setCursor(0, 1);
        lcd.spc(8); // 清除任何名称的显示
    }
}

void readButton(int b){
    boolean pressed = true;
    switch (b) {
        case 0:
            if((rawButton > 0xc9) && (rawButton < 0xE0) ) pressed = false;
            break;
        case 1:
            if((rawButton > 0x158) && (rawButton < 0x168) ) pressed = false;
            break;
        case 2:
            if(rawButton >= 512) pressed = false;
            break;
        case 3:
            if((rawButton > 0x60) && (rawButton < 0x80) ) pressed = false;
            break;
    }
    button[b] = pressed;
}

boolean readButtons(){
    boolean change = false;
    rawButton = analogRead(keys) + 8;
    for(int i=0; i<4; i++){
        readButton(i);
        if(button[i] != lastButton[i]){
            if( ( i == 2 || i == 3) && button[i] == LOW) { // 启动自动递增计时器
                autoIncTrigger = millis();
                autoInc = millis();
            }
            delay(30); // 消抖延迟
            change= true;
        } // 状态变化时的消抖延迟
    }
    // if(change)Serial.println("button change");
    if( (button[3] == LOW || button[2] == LOW) && ( (millis() - autoIncTrigger) > autoIncDelay) ) { // 需要自动递增
        if(millis() - autoInc > autoIncPeriod) { // 执行自动递增
            autoInc = millis();
            if(button[2] == LOW) {
                if(workingValue > valueMin[menu]) workingValue--; // 自动递增时不回绕
                updateValue(menu, workingValue);
            }
            if(button[3] == LOW) {
                if(workingValue < valueMax[menu]) workingValue++; // 自动递增时不回绕
                updateValue(menu, workingValue);
            }
        } // 自动递增结束
    }
    return change;
}

void saveButtons(){
    for(int i=0; i<4; i++){
        lastButton[i] = button[i];
    }
}

void ramWrite(int add, int val){ // 将值 val 写入 SRAM 的地址 add，占用两个字节
    // digitalWrite( SR_CS,LOW);
    PORTB = PINB & 0xfb;
    SPI.transfer(0x02); // 向存储器写入数据的指令
    SPI.transfer((add>>8) & 0x7f );
    SPI.transfer(add & 0xff);
    SPI.transfer(val>>8); // 先写入高位字节
    SPI.transfer(val & 0xff);
    // digitalWrite( SR_CS,HIGH);
    PORTB = PINB | 0x04;
}

void singleRamWrite(int add, uint8_t val){ // 将值 val 作为单字节写入地址 add
    // digitalWrite( SR_CS,LOW);
    PORTB = PINB & 0xfb;
    SPI.transfer(0x02); // 向存储器写入数据的指令
    SPI.transfer((add>>8) & 0x7f );
    SPI.transfer(add & 0xff);
    SPI.transfer(val); // 写入
    // digitalWrite( SR_CS,HIGH);
    PORTB = PINB | 0x04;
}

int ramRead(int add){ // 从地址 add 读取两个字节的值
    int val;
    // digitalWrite( SR_CS,LOW); // 引脚 10
    PORTB = PINB & 0xfb;
    SPI.transfer(0x03); // 从存储器读取数据的指令
    SPI.transfer((add>>8) & 0x7f);
    SPI.transfer(add & 0xff);
    val = SPI.transfer(0) << 8; // 读取最高有效字节
    val |= SPI.transfer(0);
    // digitalWrite( SR_CS,HIGH);
    PORTB = PINB | 0x04;
    return val;
}

uint8_t singleRamRead(int add){ // 从地址 add 读取一个字节的值
    uint8_t val;
    // digitalWrite( SR_CS,LOW); // 引脚 10
    PORTB = PINB & 0xfb;
    SPI.transfer(0x03); // 从存储器读取数据的指令
    SPI.transfer((add>>8) & 0x7f);
    SPI.transfer(add & 0xff);
    val = SPI.transfer(0);
    // digitalWrite( SR_CS,HIGH);
    PORTB = PINB | 0x04;
    return val;
}

void outA_D(int value){
    int first;
    first = ( (value >> 8) &0x0f ) | 0x40 | 0x20 | 0x10;
    // A 侧 | 缓冲 | 增益 1 | 输出使能
    // 将 SS 引脚拉低以选中芯片：
    // digitalWrite(CS_BAR,LOW); // 引脚 9
    PORTB = PINB & 0xfd;
    SPI.transfer(first); // 控制字节和高位数据
    SPI.transfer(value & 0xff); // 低位数据字节
    // digitalWrite(CS_BAR,HIGH);
    PORTB = PINB | 0x02;
    // digitalWrite(LATCH, LOW); // 锁存输出引脚 8
    // digitalWrite(LATCH, HIGH);
    PORTB = PINB & 0xfe;
    PORTB = PINB | 0x01;
}

void displayWaveName(){
    // 将波形名称发送到 LCD
    lcd.setCursor(0, 1);
    for(int i =0; i<8; i++){
        lcd.print(waveName[i]);
    }
}

void getWaveTable(){ // 从 Processing 传输数据到存储器
    int val,address=0;
    lcd.setCursor(0, 0);
    lcd.print("正在获取 ");
    Serial.println("send");
    for(int numberOfBytes = 0; numberOfBytes < 8200; numberOfBytes++){ // 读取所有字节
```

# 第三部分

## 信号处理

本书的第三部分探讨信号处理，即录制真实声音并对其进行处理以产生不同的效果。在 Arduino 上有多种生成声音采样的方法，以及诸如反向说话等实时效果。本章将探索通过数学建模物理系统来生成声音的方法，以及数字滤波器。还将介绍快速傅里叶变换，以及一个充满闪烁彩色 LED 的项目。此外，还会解释通过引入额外谐波进行波形激励的方法，以及 32 位 Arduino 处理器的使用。

## 技术原理

检测勺子接触的技术可能需要稍作解释。这正是在 `touching` 函数中发生的事情。问题在于，仅通过读取勺子上的电压，你无法判断它是否与导电垫接触，因为未连接的模拟输入引脚可能因干扰拾取而读取到任意值。因此，我们必须对导电垫上的电压进行一些操作，并观察勺子拾取的电压是否与其接触状态一致。具体做法是：先将所有连接到导电垫的引脚置为高电平，观察勺子是否检测到高电压（本例中，读数大于 980）。然后将所有引脚置为低电平，观察勺子是否检测到低于 25 的电压读数。如果通过了这两项测试，就可以认为勺子与导电垫接触，并可以继续读取其位置。

`spoonRead` 函数首先检查勺子是否接触，并将 LED 从红色变为蓝色以指示此状态。然后进行两次读数：第一次，左右接触点分别施加 0V 和 5V 电压，上下接触点设置为输入模式以免影响信号；第二次读数时交换设置，即左右接触点设为输入，上下接触点设为输出，分别施加 0V 和 5V 电压。

`setPads` 函数不仅设置这些输出值，还执行一个小技巧：选择处理器内部连接到地的 A/D 转换器输入通道。这会释放之前测量中可能残留在输入端的采样保持电容上的任何电压。

当 `SpoonDuino` 想要从计算机获取波形时，它会发送一条内容为 `send` 的消息。然后它期望收到 8200 字节的数据，其中前八个字节是波形的名称。由于每个采样点占用两个字节，它按照高位字节在前、低位字节在后的顺序构建采样点。

然后，该采样点被写入快速 `SRAM` 存储器。请注意，这将在每奇数个字节时发生。

波形加载完成后，菜单选项会自动更改为保存模式，在此模式下你可以使用 + 和 - 键选择要保存到的存储槽。如果将波形表保存到已有内容的存储槽中，原有内容将被覆盖。在我的显示器上，空槽显示为八个实心方块。

如果你没有平板设备来定义波形，仍然可以加载本书网站本章示例波形文件夹中预定义的波形文件。请注意，这些文件本身不是波形表，而是计算波形表所需的每个谐波的大小。

```c
while(Serial.available() == 0){ } // 等待数据进入

if(numberOfBytes < 8) { // 获取波形名称
  waveName[numberOfBytes] = Serial.read();
}
else { // 获取波形表
  if(address & 1){ // 在奇数地址写入内存
    val |= Serial.read();
    ramWrite(address-1, val); // 将其保存到内存中
  }
  else { // 在偶数地址仅获取最高有效字节
    val = Serial.read() << 8;
  }
  address++;
} // 结束所有字节的读取

menu = 2; // 切换到保存菜单

void romWriteWave(int number){ // 将波形从 RAM 写入 ROM
  int address, pg, bufferNumber=0;
  long int time;
  uint8_t buffer[255];
  for(int page= 0; page<32; page++){ // 在 32 页上写入波形
    pg = (number * 32) + page; // 获取 EEPROM 中的绝对位置
    address = memoryAddresBase | ( pg >> 8);
    // 现在填充缓冲区
    for(int i=0; i<256; i++) buffer[i] = singleRamRead(i+(bufferNumber << 8)); bufferNumber++;
    // 现在将其写入 EEPROM
    while(I2c.write2(address, pg & 0xff, 0, buffer, 256) != 0 ) { } // 重复直到命令被接受
  }
}

void romReadWave(int number){ // 将波形从 ROM 读取到 RAM
  int c, address, pg, ramAddress = 0;
  for(int page= 0; page<32; page++){ // 在 32 页上写入波形
    pg = (number * 32) + page; // 获取 EEPROM 中的绝对位置
    address = memoryAddresBase | ( pg >> 8); // 创建要使用的芯片的 I2C 地址
    for(int i=0; i<16; i++){ // 读取该页的 16 行
      while(I2c.write(address,pg & 0xff, i<<4) != 0) { } // 设置读取起始位置
      I2c.read(address, 16); // 从内存设备请求 16 个字节（注意最大缓冲区大小为 32 字节）
      for(int j=0; j<16; j++){ // 现在逐个获取字节
        singleRamWrite(ramAddress, I2c.receive()); // 接收一个字节
        ramAddress++; // 移动到下一个地址
      }
    }
  }
}

void romWaveName(int slot){
  slot = slot << 3; // 将其转换为 EPROM 地址
  for(int i=0; i < 8; i++){ // 将名称存储在内部 EEPROM 中
    EEPROM.write(slot + i, waveName[i]);
  }
}

void displayLoadWaveName(int slot){
  slot = slot << 3; // 将其转换为 EPROM 地址
  lcd.setCursor(0, 1);
  for(int i=0; i < 8; i++){ // 从内部 EEPROM 获取名称
    lcd.print((char)EEPROM.read(slot + i));
  }
}

void readWaveName(int slot){
  slot = slot << 3; // 将其转换为 EPROM 地址
  for(int i=0; i < 8; i++){ // 从内部 EEPROM 获取名称
    waveName[i] = EEPROM.read(slot + i);
  }
}

void spoonRead(){
  key = analogRead(keys);
  if(touching()) { // 如果正在触摸触控板，则读取勺子坐标
    digitalWrite(redLED, HIGH); // LED 关闭
    analogWrite(blueLED, xVal2 >>2);
    // 进行一次读取
    setPads(true, false);
    xVal1 = analogRead(spoon1);
    setPads(false, false);
    yVal1 = analogRead(spoon1);
    switch(value[0]){
      case 0: // 播放模式：单次或循环
        if(!retrigger) break; // 如果尚未在此处重新触发，则退出
        tableOffset = 0; // 重新开始
        dir = true; // 向上
        retrigger = false;
        // - 不，我没有遗漏 break，我希望它像这样
      case 1:
        hush = false;
        tableShiftRate = (yVal1 - 130)/8;
        increment = (xVal1 - 80) << 4;
        break;
      case 2: // 静态模式
      case 3: // 静态量化模式
        hush = false;
        tableOffset = ((yVal1 - 130)/50) << 9; // 使其成为整数个表
        if(tableOffset < 0) tableOffset =0;
        if(tableOffset > 7680) tableOffset = 7680;
        if(value[0] == 2)increment = (xVal1 - 80) << 4; else increment = quantIncrement();
        break;
    }
  }
  else {
    digitalWrite(redLED, LOW); // LED 开启
    analogWrite(blueLED, 255); // LED 关闭
    switch(value[0]) {
      case 0:
        retrigger = true;
        break;
      case 1: // 播放模式：循环
      case 2: // 静态模式
      case 3: // 静态量化模式
        hush = true;
        break;
    }
  }
}

long int quantIncrement(){
  int quant;
  quant = (xVal1 - 80)/88;
  return noteLookup[quant];
}

boolean touching(){
  boolean touch1 = false, touch2 = false;
  ADMUX = 0x4F; // 选择通道 15，这将输入多路复用器电容接地
  // 将所有触控板设置为输出模式
  pinMode(Ypad1, OUTPUT);
  pinMode(Ypad2, OUTPUT);
  pinMode(Xpad1, OUTPUT);
  pinMode(Xpad2, OUTPUT);

  // 将所有感应垫置为高电平
  digitalWrite(Xpad1, HIGH);
  digitalWrite(Xpad2, HIGH);
  digitalWrite(Ypad1, HIGH);
  digitalWrite(Ypad2, HIGH);
  if( analogRead(spoon1) > 980) touch1 = true;

  // 将所有感应垫置为低电平
  digitalWrite(Xpad1, LOW);
  digitalWrite(Xpad2, LOW);
  digitalWrite(Ypad1, LOW);
  digitalWrite(Ypad2, LOW);
  if(analogRead(spoon1) < 25) touch2 = true;

  return (touch1 && touch2);
}

void setPads(boolean way, boolean pol){ // 初始化 XY 感应垫
  ADMUX = 0x4F; // 选择通道 15，将输入多路复用器电容接地
  delay(1);
  if(way){
    pinMode(Ypad1, INPUT);
    pinMode(Ypad2, INPUT);
    pinMode(Xpad1, OUTPUT);
    pinMode(Xpad2, OUTPUT);
    if(pol){
      digitalWrite(Xpad1, LOW);
      digitalWrite(Xpad2, HIGH);
    } else {
      digitalWrite(Xpad1, HIGH);
      digitalWrite(Xpad2, LOW);
    }
  }
  else {
    pinMode(Xpad1, INPUT);
    pinMode(Xpad2, INPUT);
    pinMode(Ypad1, OUTPUT);
    pinMode(Ypad2, OUTPUT);
    if(pol){
      digitalWrite(Ypad1, LOW);
      digitalWrite(Ypad2, HIGH);
    } else {
      digitalWrite(Ypad1, HIGH);
      digitalWrite(Ypad2, LOW);
    }
  }
}
```

## 最终思考

我发现长时间使用会磨损这类塑料上的导电涂层，使勺子接触更加困难。这是针对我回收的用于包装的袋子而言的，而 `Velostat` 塑料可能更耐用。不过，可以更换这种塑料来恢复仪器的触摸灵敏度。还有大量潜在的声音波形我尚未有时间亲自探索，反复使用常常会带来惊喜。