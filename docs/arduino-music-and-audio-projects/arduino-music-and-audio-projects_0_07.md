# 第 7 章 **DunoCaster**

本章涵盖

• 创建 MIDI 吉他
• 模拟六根弦的行为
• 使用 I2C 端口扩展器
• 创建触摸传感器
• 使用隐藏式 LED 构造技术
• 使用连续旋转编码器

到目前为止，你已经了解了 MIDI 系统及其消息。你已经操作过 MIDI 流以产生一些奇妙的效果，并研究过简单的乐器和控制器。在上一章中，项目规模要大得多，制作了一个能演奏真实竖琴的 MIDI 声音模块。现在是时候研究制作一个复杂的乐器——DunoCaster 了。这基本上是一个具有吉他感觉的 MIDI 乐器。有时这些乐器被称为 *keytars*，因为它们以吉他的形式使用琴键。然而，DunoCaster 是一款独特的乐器，它易于演奏，却能产生让人联想到真实吉他的 MIDI 模式。发明 Reactable 乐器系统的团队主管 Sergi Jorda 曾对我说，除非你能把它弹得很糟糕，否则它就不是真正的乐器。所以，从这个意义上说，DunoCaster 绝对是一件真正的乐器。然而，它也是一件非常容易学会弹奏得还算不错的乐器。

概念

据我五岁的儿子说，吉他很容易弹奏，因为你只需要在一端移动手指，在另一端用手拨动琴弦就行了。基本上是这样，但就像所有事情一样，细节决定成败。



手指放置的位置至关重要。你必须按住琴弦上的特定位置才能生成和弦。这需要一定的机械灵活性和力量，更不用说指尖还需要磨出一定的茧子。我儿子十几岁时，为了保住指尖的状态，他以此为借口好几年不洗碗。另一只手也需要学习一些技巧。没错，你可以扫弦；但也可以用重复的指弹方式拨动单根琴弦。拨弦有很多种模式，但都需要学习。我对这件乐器的设想是，两只手的功能应该更容易掌握。完成的乐器如图 7-1 所示。

![](img/index-185_1.jpg)



***图 7-1.** 完成的 DunoCaster*

**吉他和弦**

标准吉他有六根弦，标准定音从最低音（低音 E）到最高音（高音 E）依次为 E、A、D、G、B、E。虽然还有其他多种调弦方式，但这被视为标准调弦。

吉他琴颈上的每个品柱都会将音符的音高升高一个半音，而演奏和弦时，需要在特定品柱上按住一组琴弦。人手的局限性限制了一些和弦的指法，使其无法获得所有正确的音符，因此有些和弦在音乐上是一种妥协。

某些和弦不会弹奏所有琴弦。在电子乐器中，绕过这些限制很容易，但为了让电子乐器听起来像真乐器，至少重现其中部分限制是很重要的。

我的想法是，在 DunoCaster 的琴颈上设置一系列开关，将琴弦设定为特定的和弦（例如 E 到 D），这样只需按下开关就能生成和弦。因此，七个开关就能覆盖所有和弦。不过事情并没有那么简单，因为和弦不止七个。当然有七个大三和弦，但还有七个小三和弦，更不用说大七和小七和弦了，而这仅仅是个开始。如果每个和弦都配一个按钮，那按钮数量会非常庞大，乐器就会像键盘一样。事实上，手风琴就有大量按键来实现这一点。

解决这个问题的关键在于，要记住你最多有四根手指可以自由地按动按键，因此我想出了一套独特的和弦设定系统。用食指按下一个按键/开关。这定义了根音和弦。如果没有按下其他按键，就会得到该和弦的大三版本。然而，如果按下根音和弦下方琴颈上的三个开关，和弦的类型就会被改变。例如，如果按下下一个按键，就会得到该和弦的小三版本；如果按下根音后的第二个按键，就会得到大七版本；如果按下根音后的两个按键，就会得到小七版本。由于根音和弦之后还有三个额外的按键可以按下，每个和弦最多可以有八种变体，总共能产生 56 种不同的和弦。最棒的是，你的手指只需要学会一种和弦变体的按键模式，然后只需在琴颈上上下移动手指，就能产生该类型的任何和弦。如图 7-2 所示。

***图 7-2.** 选择和弦的方法*



这种布局使得在这件乐器上学习和演奏和弦变得容易。同时，它将琴颈上所需的开关数量设定为：七个用于根音和弦，再加上三个用于最高和弦的扩展。

为了在按住按键时提供反馈机制，乐器上安装了会发光的 LED 灯。

由琴颈上最高按键设定的根音和弦对应的 LED 灯显示为红色。其后的三个按键用作和弦修饰键，对应的 LED 灯显示为绿色。如果这三个按键中的任何一个被按下，绿灯就会变成黄色。这样你就能立刻看到自己按下的模式，以及哪些按键可用于修改该和弦。

为了获得更宽的动态范围，这件乐器配备了一个八度移位开关。这是一个简单的三档开关，可以选择构成和弦的音符向上或向下移动一个八度。

**拨弦**

（对于右手习惯的演奏者来说）右手负责拨动琴弦，这有很多种技巧。最简单的是扫弦。用拇指或拨片从最低音到最高音扫过琴弦，或者你也可以轻松地反向操作，从最高音到最低音拨弦。

但还有更多演奏方式，比如以某种模式（称为*指弹*）单独拨动琴弦。

这也不仅限于单根琴弦——可以同时弹奏两根或多根琴弦。

为了让这项操作易于学习，我让乐器预设了自动生成的拨弦模式。有一个“拇指”开关，用于控制拨弦模式序列的重复触发。只要按住这个开关，琴弦就会持续被拨动或扫弦。还有四个（每根手指一个）触敏开关，用于触发一次拨弦模式的单次扫描，每个开关对应不同的模式。由于这样只能给乐器提供四种不同的拨弦模式，因此使用了一个三路*拨弦库选择开关*，将其增加到 12 种。

决定乐器声音最重要的参数之一是拨弦模式的速度。如果速度慢，你可以听到单个音符的产生；如果速度快，听起来就像扫弦。因此，乐器上需要某种拨弦速度控制。

然而，这需要非常宽的动态范围，所以我使用了一个旋转编码器旋钮来控制乐器的速度。

**其他控制**

和弦与拨弦是乐器的两个主要控制部分，但像这样的乐器还有一些其他需要控制的东西。首先是音量。第二个旋转编码器旋钮用于定义音量，或者更准确地说，是 MIDI 音符开启消息的音符力度。当 DunoCaster 告诉 MIDI 音源模块使用什么音色时，这个旋钮也用作音色选择旋钮。

一个按钮将发送 MIDI 程序变更消息。

另一个控制开关标有“fret”（品柱）。它有两个功能，取决于乐器处于演奏模式还是音色变更模式。在演奏模式下，每当和弦改变时，它会打开/关闭一个品柱噪音音效，该音效在下一个 MIDI 通道上播放。在程序模式下，品柱开关会在变更音色和设置变调夹之间切换。“变调夹”是一种用于吉他上的装置，可以将所有琴弦夹在特定的品柱上。这让你可以轻松改变演奏的调性。这个控制允许你选择虚拟变调夹要放置的位置，向下最多六个品柱。实际上，每向下一个品柱，只是将产生的音符升高一个半音。

**指示灯**

除了控制开关，还有多个 LED 用作指示灯。我已经谈过琴颈上用于显示哪些和弦开关被按下的 LED，但还有其他一些。每根琴弦都有一个 LED，当该弦发声时会亮起。这些 LED 有双重功能，因为在音色变更或程序模式下，它们作为反馈指示器，显示你正在向音源模块发送哪个乐器编号。音色编号以二进制显示，因此乐器最多可以调用 64 种不同的音色。



接着，有三个 LED 分别反映八度移位、拨弦模式切换和品丝开关的状态。还有一个 RGB LED，会根据按下的和弦显示不同颜色——这更多是为了炫酷而非实用功能。最后，还有一个 RGB LED 会根据拨弦速度闪烁。这对于调整拨弦速度旋钮很有用，让你在弹奏任何一个音符之前就能调准速度。

这件乐器更有趣的特点之一是，除了和弦 LED 之外，所有 LED 都是隐藏的。这意味着在它们亮起之前，你完全看不出那个位置有 LED。这是通过在前盖上钻盲孔并将 LED 粘在孔内实现的。当它们亮起时，光线会透过半透明的苯乙烯盖板透射出来。

除了 RGB LED，其他所有 LED 都是共阴极红/绿双色 LED，一个封装内有两个 LED。这样就能实现三种颜色：当红色和绿色 LED 同时亮起时，会呈现黄色。对于这种隐藏式 LED 来说，这一点尤其有用，因为当它们不亮时，你根本看不见它们。为了指示两种状态之一，用两种颜色来区分，比单纯用亮灭来表示要好得多。

关于这件乐器，我还想避免使用标签。在真正的吉他上，你不会看到拾音器开关上贴着标签说明控制哪个拾音器，也不会看到旋钮上贴着标签说明影响音色的哪个部分，所以你在 DunoCaster 上会看到一个简洁的界面。我唯一破例的地方是琴颈上的和弦按钮。我用了一些泡沫字母贴纸来标记和弦 LED，以帮助初学者（比如我自己）。

电路部件

在查看 DunoCaster 的完整原理图之前，最好先了解电路的一些组成部分。这样在下一节看到完整电路时，会更容易理解。

我们在前面的章节中已经介绍过一些部件，但其他部件你将在这里首次见到。

这件乐器的核心是一个 Arduino，它控制着四个 16 位 I2C 端口扩展器。我选择在这里构建一个独立的 Arduino，而不是使用现成的系统，因为还有很多其他元件，而且为 ATmega 处理器芯片多加一个芯片也不是什么大问题。不过，你也可以使用像 Arduino Mini 这样的预装微型 Arduino 板。你只需要一个 USB 适配器板来编程，就像使用独立系统一样，但最大的好处是，一旦编程完成，你就可以在下一个项目及后续项目中使用这个适配器板。你不需要包含那个现在已多余的 USB 适配器。

端口扩展器

这些端口扩展器是第 5 章（I2C 在第 1 章中讨论过）中使用的扩展器的 I2C 版本。

在 I2C 总线上添加八个这样的扩展器很容易，但在这个项目中你只需要四个。这些端口扩展器负责处理 LED、开关和按钮。

LED 是直接驱动的，但开关输入利用了端口扩展器的一些特性。例如，每个输入位都有一个可选的上拉电阻，就像 Arduino 上一样。然而，与 Arduino 不同的是，还可以选择反转输入位的逻辑电平。这意味着你可以将输入开关“正确”地连接为仅将地线连接到输入，并且仍然将按下动作读取为逻辑 1。通常，输入接地会被读取为逻辑 0，但将其读取为 1 会使其余代码中的逻辑稍微简单一些，因为动作（按下按钮）可以与真逻辑状态相关联。这让你能够编写更具英语语言感的代码。

当端口扩展器用作输入时，另一个很棒的特性是中断触发系统。这是端口扩展器上的一个输出引脚，当选定的一组输入引脚中有一个或多个改变状态时，该引脚会变为低电平。这可以用来触发 Arduino 上的中断，但这里不需要这样做。相反，在这个项目中，这个中断引脚会被定期读取，或者如我们所说，进行轮询，以判断是否需要读取端口扩展器。这是一种非常高效的使用端口扩展器的方式，因为它意味着只有在发生状态变化时才需要读取所有位。

读取所有位并不需要太长时间（400 微秒），但确实需要一些时间，所以最好不要仅仅为了检查是否有变化而进行读取。

开关

我使用的开关没有什么特别之处，但有些是现成的，有一种类型我们将自己制作。

市购开关

琴颈上的和弦开关是 NKK 公司生产的薄型触觉开关，外观相当漂亮，价格也不贵。它们有圆形或矩形款式，并配有多种颜色的顶部。对于这个项目，我使用了红色顶部的 JF15SP1C、蓝色顶部的 JF15SP1G 和灰色顶部的 JF15SP1H。还有橙色和绿色的顶部可供选择。当然，你也可以使用任何其他类型的开关，只要它是瞬时按压导通型即可。

对于拨动开关，我使用了三位开关。这些开关类似于普通的转换开关，但有一个中间位置，公共连接端不与任何东西相连。这样，通过将地线连接到公共连接端，并将输入连接到另外两个开关触点，就可以制作一个三态开关。因此，在读取时，你会得到没有引脚接地、左侧接地或右侧接地的状态。

两个输入同时接地的第四种组合是不可能的。

制作触摸开关

这里使用了一种非常不同的开关，即触摸开关。我用它们来触发特定拨弦模式的一次运行。这些开关制作起来非常简单，只需在前面板上安装两个靠近但不接触的螺丝头即可。如果你将手指跨放在这两个螺丝头上，皮肤的导电性会导致极微小的电流流过，这可以被检测并放大为逻辑电平。基本电路如图 7-3 所示，它使用了一个 CMOS 工艺的逻辑门。

这些逻辑门具有非常高的输入阻抗，非常适合这种把戏。我说是把戏，因为它们并非为此设计，但可以这样用。

5V

5V

5V

触摸触点

5V

触摸触点

470R

R2

3K3

R3

6M8

0.1uF

0.1uF

0.1uF

R1

**吸收噪声**

**极弱下拉**

**弱**

***图 7-3.** 用逻辑门制作的触摸传感器*

其原理是电路使用了一个逻辑与非门。如果任何一个输入为逻辑 0，该门将输出逻辑 1；否则输出 0。在电路中，你会看到其中一个输入直接连接到 5V，因此是逻辑 1。另一个输入通过一个 6M8 的电阻 R1 接地，该电阻阻值高达 6,800,000 欧姆。这足以使其被视为逻辑 0，因此门的输出为逻辑 1。



触摸触点允许你通过一些低阻值电阻和手指皮肤的电阻将输入连接到+5V。这足以使逻辑门在输出端产生逻辑低电平。两个电阻——R2 和 R3——用于保护电路。首先，R2 的作用是，如果你身上带有静电，它可以防止过大的电流流入逻辑门的输入端；而 R3 的作用是，如果触摸触点意外连接到任何接地的金属物体，它可以防止过大的电流流过。

电容的作用是吸收任何短暂但高压的静电脉冲，同时作为滤波器，滤除你身体像天线一样自然拾取的交流电源产生的干扰。

反射式光电开关

最后一个开关是保持手指模式持续运行的开关。这是一个反射式光电开关，由一个红外发光二极管和一个传感器组成。其原理是，当有物体靠近时，红外光被物体反射并触发传感器。它由拇指或你弓起的手掌触发；你只需将手在传感器孔上方上下移动不到一英寸的距离。这种技术有助于屏蔽传感器免受强外部光线的干扰。互联网上的一些自动翻译服务将术语 *reflective optical switch* 翻译成了 *contemplative optical switch*，虽然这完全错误，但却相当有趣。

旋转编码器

最后一个新元件是旋转编码器。我使用了两个这样的编码器来提供连续旋转控制。

你在第 [4](http://dx.doi.org/10.1007/978-1-4842-1721-4_4) 章中使用电位器来控制回声延迟，它们对于简单的控制很有用。然而，它们的旋转角度有限，通常约为 240°，并且控制范围受限于模数转换器的分辨率。这意味着范围是有限的，如果你想要一个宽泛的控制范围，它会被压缩在这个小的旋转角度内。

为了克服这些问题，你可以使用增量式旋转轴编码器。这些编码器每转产生大约 8 到 16 个脉冲。你可以获得分辨率高得多的编码器，但它们体积更大，价格也贵得多。使用它们的缺点是你需要一台计算机来读取它们，幸运的是，Arduino 就是一台计算机。其工作原理是，编码器输出两个信号，A 和 B，它们的高低电平变化指示旋钮已被旋转。如果你只想知道是否发生了旋转，那么任何一个信号都能指示。然而，为了判断旋钮的旋转方向，这两个信号处于所谓的正交状态，即它们相位相差 90°。如图 7-4 左侧所示。



顺时针旋转

5V

旋转步进

3K3

Q

220R

旋转方向

A

A

CK

1uF

边沿触发

D 型触发器

5V

CM

锁存器

B

3K3

220R

D

B

**锁存点**

1uF

逆时针旋转

**抖动**

A

B

**锁存点**

**去抖**

***图 7-4.** 来自旋转编码器的正交信号*

为了判断旋钮移动的方向，你需要比较移动前后信号的状态。由此，你可以推断出是顺时针还是逆时针运动。

由于这些是低成本的机械式旋转轴编码器，它们容易产生抖动，这使问题进一步复杂化。也就是说，信号上的跳变并不干净，在跳变后的一小段时间内看起来像是快速的开和关。

有许多读取此类控制信号的技术，但我在这里选择使用的方法是：采用施密特输入缓冲器和电容来消除抖动，然后使用一个数据锁存器从脉冲中生成方向信号。其工作原理如图 7-4 所示。来自编码器的信号通过一个电阻/电容网络进行清理，或者如我们所说的去抖。这意味着边沿上的任何抖动都会被该网络吸收。施密特输入缓冲器恢复了信号边沿的陡峭度，其作用是设定一个阈值，高于该阈值的电压被视为逻辑 1，低于该阈值的电压被视为逻辑 0。你可能会认为这是普通逻辑门的作用，在某种程度上确实如此。然而，施密特输入在阈值电压上具有迟滞特性。这意味着对于正向和负向脉冲有不同的阈值电压，这可以防止带有噪声的慢速信号通过阈值电压时产生振荡。它还能处理比普通逻辑门慢得多的上升沿。因此，在施密特缓冲器的输出端，你得到的信号就像图 7-4 中的理论信号。三角形原理图符号内部的小符号就是用来表示这种迟滞特性的。

边沿触发的 D 型锁存器会在某一瞬间记住一个逻辑电平；数据输入 (D) 上的逻辑电平会在时钟信号的上升沿传输到输出 (Q)。换句话说，它在时钟输入从 0 到 1 跳变时对 D 上的逻辑电平进行快照。这是一种存储器，因为它会将该逻辑电平保持在输出端，直到下一个时钟到来。这正是我们感知旋转编码器方向所需要的：当一个信号发生特定跳变（从 0 到 1）时，另一个信号的状态将指示旋转方向。因此，你会得到独立的步进信号和方向信号。



要使用它，只需保持一个运行总数，并根据方向信号的状态在每个步进脉冲上对总数进行递增或递减。这种方法非常适合我将在本项目中使用的不频繁轮询方式。你会在图 7-4 中注意到，信号 A 的下降沿被标记为锁存点。这是因为去抖电路也会反转逻辑信号，所以编码器上的下降沿被转换为锁存器上的上升沿来触发它。

原理图

不幸的是，DunoCaster 的原理图太大，无法印在本书的一页上；即使我们把它印在折叠插页上，也还是太大。我必须像专业人士那样做，将其分解成一系列五张图。为了帮助你理解它们，这些图是以所谓的层次化方式绘制的。这意味着有一个关键图，其中包含具有特定功能但并非详细原理图的模块——它们只是被绘制成模块。要记住的关键点是，这些模块中的每一个本身都是另一张原理图。那张图可能又包含其他模块，这些模块在层次结构中进一步向下具有更分组的功能。这是一种更好的绘制原理图的方法；比创建一张跨越数页并带有跨页链接的平面图要好。

处理器

图 7-5 显示了层次结构的顶层，其中包含处理器以及其他元件。正如我提到的，这可以是某种 Arduino，但这里显示为一个独立的 Arduino 类型系统。

+5V

+5V

复位

10K

4K7

4K7

**用于开发**

0.1uF

Pin0

A5

SLC

A4

SDA

+5V

编程接口

Pin4

INT1

电源选择

扩展端口

Pin5

INT2

2K7

Pin2

INT3

ATMEGA 328

MIDI 输出

BC212

6K8

22pF

Pin1

从插座背面看

16MHz

**图 7.6 和 7.7 中的**

220R

**原理图**

220R

22pF

**原理图位于**



0.1uF

**图 7.9**

引脚 7

RD1

Vout

Vin

Austin MimiLynx 12V 电源模块

Gnd

引脚 8

RD2

旋转编码器

DC-DC 转换器

设置为 5V 输出

+5V

和弦指示灯

+5V

RGB LED

+5V

LM339

+5V

100K

100R

R

G

B

引脚 3

+

390R*

10K

引脚 11

拇指检测器

910R*

引脚 10

C

拨弦模式重复

220R*

E

引脚 9

反射式光电开关

* 根据实际情况调整

***图 7-5.** 处理器：顶层层级*



它不仅包含处理器，还包含反射式光电开关、MIDI 输出电路、电源稳压器以及和弦切换 RGB LED。

MIDI 输出与你在这本书中其他项目里看到的完全一样；不过，在这个项目中，我使用了一根特殊的 MIDI 线，利用其中一个未使用的 MIDI 引脚将未经稳压的电源传输到乐器上，这样只需一根线接入即可。我制作这根线时，使用了一个 MIDI 插头（五针 DIN 型插头）连接到一个配套的电缆安装插座。从该插座背面引出两根电源线。插座正面则用一根普通的 MIDI 连接线连接到音源模块或其他 MIDI 接口。

这个 12V 电压随后被送入一个稳压器，将 12V 转换为 5V。我在这里使用了一个开关稳压器，因为它们体积小、效率高且运行温度低。我选择的这款并无特别之处，任何开关稳压器都可以。如果你愿意，甚至可以使用线性稳压器，不过它们往往运行温度稍高，因为它们只是将多余的电能转化为热量。如果使用线性稳压器，最好将其固定在 DunoCaster 的金属框架上，以起到一定的散热作用。电路中有一个电源选择跳线，这样在开发和测试期间，你可以将电源从稳压器切换到 USB 供电。

和弦指示灯 RGB LED 由 Arduino 上的三个 PWM（脉冲宽度调制）引脚驱动。这些引脚产生快速变化的开/关信号，并且开与关的时间比例可以轻松改变，无需软件干预即可持续运行。这些 LED 采用电流吸收方式供电，这意味着当输出引脚为低电平时 LED 点亮。这使得电流能够流过器件。从软件角度来看，这导致信号是反相的：模拟写入值 255 对应关闭，而 0 对应开启。通过将你想要使用的亮度值从 255 中减去，可以巧妙地避开这个问题。

反射式光电开关的输出经过一个 LM339 比较器，将来自红外传感器的缓慢变化信号转换为陡峭的开/关跳变。该芯片比较其正极和负极输入端的两个电压。如果正极输入端的电压高于负极输入端的电压，则输出为高电平；否则为低电平。另一个电压来自一个电位器，用于设置阈值点。

同样在图 7-5 中，还有另外两个模块，代表层级结构中更下方的原理图——一个用于旋转编码器，另一个用于扩展器端口。接下来我们看看这些。

端口扩展器

实际上，构成端口扩展器的原理图有两个，分别如图 7-6 和 7-7 所示。我们逐一来看。



SCL

Arduino 的 A5

SDA

Arduino 的 A4

INT1

Arduino 的引脚 4 (6)

和弦 LED 扩展器

和弦开关扩展器

端口 A

地址 = 1

680R

红/绿中的红色

地址 = 0

端口 A

C

C

SCL

SCL

SDA

680R

红/绿中的红色

SDA

D

C

D

h

INT A

680R

红/绿中的红色

INT A

E

o

E

INT

B

r

INT

B

C

680R

红/绿中的红色

F

d

F

h

o

680R

红/绿中的红色

G

L

G

r

E

d

680R

红/绿中的红色

A

D

A

s

S

680R

红/绿中的红色

B

B

w

i

680R

红/绿中的红色

t

c

端口 B

端口 B

h

+5V

e

680R

红/绿中的红色

s

复位

+5V

A0

680R

红/绿中的红色

复位

C

Vdd

Vdd

510R

红/绿中的绿色

h

180R

红/绿中的绿色

0.1uF

C

o

0.1uF

C

S

r

180R

t

510R

红/绿中的绿色

红/绿中的绿色

A2

A2

D

d

D

r

180R

i

A1

510R

红/绿中的绿色

A1

红/绿中的绿色

E

L

E

n

E

A0

g

Vss

510R

红/绿中的绿色

180R

红/绿中的绿色

F

D

Vss

F

s

L

510R

红/绿中的绿色

180R

红/绿中的绿色

E

G

G

D

510R

红/绿中的绿色

180R

红/绿中的绿色

s

A

A



***图 7-6.** 端口扩展器 0 和 1*

图 7-6 展示了端口扩展器两个示意图中较简单的一个，因为它们仅连接了 LED 或开关。地址为 1 的端口扩展器（和弦 LED 扩展器）包含了和弦指示灯的所有红色 LED 以及六个绿色 LED。剩下的四个绿色 LED 被安排在地址为 2 的端口扩展器上，如图 7-7 所示。这虽然使得编程不像想象中那么简单，但由于每种颜色我们需要 10 个 LED，处理起来也不算太复杂。请注意，红色 LED 的电阻值比绿色 LED 的更高。这是因为绿色 LED 的正向电压更高，因此使用相同的电阻无法获得相同的亮度。这里的目标是得到漂亮的黄色，因此你可能需要尝试不同的电阻值以获得良好的混合效果。

地址为 0 的端口扩展器（和弦开关扩展器）主要用于连接十个定义所弹和弦的开关。由于端口扩展器内部有上拉电阻，这些开关只需通过开关连接到地即可。该扩展器上剩余的六个位正好用于连接六根绿色琴弦 LED。

离开此原理图的信号是两条 I2C 线路以及来自端口地址 0 的两个组合端口中断信号。这些信号直接进入处理器。现在，让我们将注意力转向图 7-7 中所示的另一对端口扩展器。



SCL
Arduino 的 A5
SDA
Arduino 的 A4
INT2
旋转步进
Arduino 的 PIN5 (7)
端口 A
端口 A
RS1
琴弦扩展器
控制扩展器
旋转编码器
地址 = 2
180R
红/绿中的绿色
地址 = 4
RS2
SCL
拨弦
SCL
**图中**
SDA
180R
红/绿中的绿色
SDA
品丝
**图 7.9**
M
INT3
INT A
INT A
演奏
o
Arduino 的 PIN2 (4)
INT B
INT B
d
e
品丝
琴弦触摸
传感器
S
八度
w
i
t
**图 7.8 中的示意图**
c
拨片
h
680R
红/绿中的红色
e
E 弦
S
端口 B
s
680R
红/绿中的红色
t
**中心断开开关**
+5V
A 弦
+5V
r
端口 B
i
更换音色
680R
红/绿中的红色
复位
D 弦
n
复位
A1
680R
g
A2
270R
红/绿中的红色
红/绿中的红色
G 弦
八度
Vdd
Vdd
L
510R
红/绿中的红色
270R
红/绿中的红色
E
0.1uF
B 弦
0.1uF
D
拨弦
510R
红/绿中的红色
270R
红/绿中的红色
A0
s
E 弦
品丝
A2
510R
红/绿中的绿色
C
A1
180R
红/绿中的绿色
B
h
八度
o
A0
Vss
510R
红/绿中的绿色
200R*
+5V
r
Vss
d
510R
红/绿中的绿色
910R*
L
R
G
B
E
510R
红/绿中的绿色
390R*
D
s
* 根据实际情况调整
拨弦模式速度 RGB LED

***图 7-7.** 端口扩展器 2 和 4*

图 7-7 中涉及的内容要多得多，因为需要处理更多的信号。地址为 2 的琴弦扩展器上包含了六个红色琴弦 LED 和四个剩余的绿色和弦 LED。此外，还有连接到琴弦触摸传感器的线路，这些传感器将在层级结构更下方的另一张图中展示。

最后，该扩展器上还有 LED 的绿色部分，用于指示拨弦库和品丝开关状态。

该扩展器有一个直接连接到处理器的中断信号，用于监控琴弦触摸传感器状态何时发生变化。

地址为 4 的控制端口扩展器上包含了控制开关和按钮。演奏开关和品丝开关是单侧接线的转换开关，而八度移位和拨片模式库则是三路（中心断开）拨动开关。最后，更换音色按钮是一个普通的按压式开关。

该扩展器上的其他输入来自层级结构更下方的另一张图，用于监控旋转编码器。这些是步进输入；请注意，方向输入直接连接到处理器。控制开关或旋转编码器的任何变化都会通过该端口的两个中断引脚发出信号。

在这里，它们以“线或”配置连接，以指示来自扩展器任一侧（端口）的变化。



本扩展器的其余部分将介绍控制开关反馈 LED 和拾音速度指示 RGB LED。请注意，与和弦 LED 不同，此 LED 无法单独控制每个颜色的亮度——它们要么亮要么灭。这意味着你可以从该 LED 获得总共七种颜色。



琴弦触摸传感器

图 7-8 展示了四个琴弦触摸传感器的原理图。本质上，它们与图 7-3 所示的电路相同，只是同一个封装内使用了四个与非门。

5V

5V

470R

0.1uF

5V

触摸触点

3K3

23017 的引脚 22 地址 2

6M8

0.1uF

5V

触摸触点

3K3

23017 的引脚 23 地址 2

6M8

0.1uF

**这些连接到图 7.7**

CD4011B

5V

触摸触点

3K3

23017 的引脚 24 地址 2

6M8

0.1uF

5V

触摸触点

3K3

23017 的引脚 25 地址 2

6M8

0.1uF

***图 7-8.** 琴弦触摸传感器*

请注意，所有与非门都集成在一个 CD4011B 集成电路内，并且每个传感器的+5V 连接都由同一个上拉电阻保护。每个门的输出都连接到图 7-7 中端口扩展器的一个引脚上。



旋转编码器

最后，图 7-9 展示了两个旋转编码器的电路原理图。

RS2

RS1

5V

旋转步进

23017 的引脚 22 地址 4

5V

旋转步进

23017 的引脚 21 地址 4

3K3

3K3

拾音模式速度

Q

音量

Q

RD2

旋转编码器 2

旋转编码器 1

RD1

220R

旋转方向

Arduino 的引脚 8 (14)

220R

旋转方向

Arduino 的引脚 7 (13)

A

A

5V

CK

CK

74HC74

74LS14

74HC74

Vcc

CM

CM

1uF

1uF

74LS14

5V

PR

(1)

(2)

CLR

220R

220R

D

PR

D

B

B

CLR

0.1uF

5V

5V

GND

**实际 IC 封装引脚编号**

3K3

1uF

3K3

1uF

**软件引脚编号**

**同一芯片**

***图 7-9.** 旋转编码器*

该电路的工作原理已在上一节中介绍过，但这里是实际的原理图。请注意，一个 74HC74 IC 中包含两个边沿触发的 D 型锁存器，因此你可以仅用一个芯片来实现两个电路。另外，一个 74LS14 中包含六个施密特输入缓冲器，因此你还有两个备用。该 IC 的电源连接以单独模块的形式显示。

构建电路

看完电路后，现在是时候实际搭建它了。这涉及两个方面：电路本身的构建以及容纳它的外壳。

制作外壳

从外壳开始，我认为最好至少让它看起来大致像吉他的形状，尽管这不是必须的。我用 1 x 9/16 英寸的角铝制作了琴颈，将两块铝材安装在一起形成一个方形截面的管状。它的长度为 21 1/4 英寸，尽管这个尺寸并不关键。三角形的琴体框架是一个底边为 8 3/4 英寸的等腰三角形，另外两边为 11 ¾英寸。它由 7/8 x 3/8 英寸的 U 型槽铝制成，琴颈和三角形框架的两部分固定在一起，使顶部边缘齐平。沿着琴颈钻了一些孔，用于安装开关和指示和弦的 LED。开了一个槽，使三角形框架和琴颈对齐，以便电线穿过。如图 7-10 和 7-11 所示。

![](img/index-198_1.jpg)

![](img/index-198_2.jpg)



***图 7-10.** DunoCaster 框架*

***图 7-11.** 末端固定件*

![](img/index-199_1.jpg)

![](img/index-199_2.jpg)



MIDI 插座安装在三角形框架与琴颈同侧的角上。它安装得恰到好处，如图 7-12 所示。

***图 7-12.** MIDI 插座*

为了将三角形框架的三块部件固定在一起，我用黄铜制作了一些角码。这些角码经过钻孔并用 M3 丝锥攻丝，用于保持整个框架的形状。每个角需要一个角码；图 7-13 展示了其中一个角码。

***图 7-13.** 黄铜角码固定件*



三角形的前盖由 1/8 英寸厚的苯乙烯板制成，在强光照射下几乎呈半透明状态。板材越薄，透光性越好。后盖由 1/8 英寸厚的灰色 ABS 塑料板制成，不过如果你喜欢，也可以使用苯乙烯板。后盖上有用固定在钻床上的铣刀钻出的沉头盲孔，这样它就能与固定三角形框架的部分盘头螺钉齐平贴合。其中两个孔如图 7-14 所示。

![](img/index-200_1.jpg)

![](img/index-200_2.jpg)



***图 7-14.** 后板上的盲孔*

在琴颈上，我对开关连接器的孔进行了扩孔处理，这样安装时它们就不会与铝材短路。我在开关中心涂了一小团胶水来固定它们。然后将开关穿过孔并推入到位。我调整了旋转角度，使其与琴颈的线条完全对齐，并确保引脚没有接触到铝材。

请花些时间处理这一步，因为没有什么比方形开关角度略有偏差更难看的了。你可以使用环氧树脂，但我用了硅酮密封胶，这样在必要时可以撬下开关。同时，我也将红/绿和弦指示灯 LED 粘入了琴颈。图 7-15 展示了开关和 LED 的公共接地已就位时的状态。

***图 7-15.** 开关和 LED 开始接入琴颈的线路*

![](img/index-201_1.jpg)



我连接了所有 LED 和反射式光电开关，如图 7-16 所示。我将琴颈内部开关周围的区域涂成黑色，以尽量减少铝材的反射。

***图 7-16.** 反射式光电开关*

构建电路

为了构建逻辑组件电路，我使用了一块欧卡原型板。这是标准尺寸，为 160×100 毫米。我不得不切掉一个角，才能将其装入三角形的 C 形铝材中。你可以在图 7-17 中看到这一点。

![](img/index-202_1.jpg)



***图 7-17.** 逻辑板*

一旦将其与和弦和开关连接好，就可以开始处理前面板了。你可以选择指示灯和控制器的位置。图 7-18 展示了我使用的布局。



状态指示灯

八度、拨弦库、品

拨弦模式

选择与单次触发

拨弦模式

拨弦模式

重复

速度指示器

音量

和弦变换

演奏/编程

切换音色/设置变调夹

品

和弦指示灯

弦 LED/音色编号

拨弦模式

库选择

八度移位

拨弦模式速度

***图 7-18.** 前面板布局*

我将所有开关和旋钮安装在三角形截面的边缘上。然后，我标记了拇指放在光电开关上时手指自然放置的位置，并将这些位置用于弦触传感器开关。我使用了两颗 M2 螺丝，尽可能靠近但不接触地安装作为触点。在每对触点周围，我用设置为 3/8 英寸的分规划出一条圆形线。然后，我在凹槽中灌满黑色墨水，并迅速擦掉任何沾到表面的墨水。这样，我刻出的凹槽就有了漂亮的黑色线条效果。接着，将 LED 安装在苯乙烯前盖的底面。我使用台钻小心地钻入苯乙烯板四分之三的深度，留下一个盲孔。我将 LED 放入孔中，并用热熔胶固定它们。图 7-19 展示了刚粘好时 LED 立在苯乙烯板中的样子。

![](img/index-204_1.jpg)

![](img/index-204_2.jpg)



***图 7-19.** 将 LED 固定到前面板背面*



前面板 LED 安装到位后，就该进行接线了。在这个阶段会有大量线缆，使用扎线带是让它们看起来更整洁的好方法。我的接线情况如图 7-20 所示。

***图 7-20.** 前面板接线*

接线完成后，接下来就是软件部分了。



软件部分

软件是为乐器注入生命力的魔法，其代码量比本书目前所见的大多数代码都要长一些。为简化操作，我将部分代码拆分到了单独的文件中。这些文件应与主代码放在同一文件夹内。请在你的操作系统中，找到 Arduino IDE 存储程序的位置，创建一个名为 DunoCaster 的文件夹。在该文件夹中，用文本编辑器创建四个空白文件，分别命名为：

• DunoCaster.ino

• Defines.h

• Variables.h

• Chords.h

然后打开 Arduino IDE，打开 DunoCaster 项目。你应该会看到一个包含四个选项卡的空白项目。这些就是输入以下代码清单的位置。

头文件

本节中的文件是头文件；它们不包含供处理器执行的代码，而是设置主代码将要使用的名称和值。

哈希定义

首先，将代码清单 7-1 中的代码输入到名为 Defines.h 的选项卡中。

***代码清单 7-1.*** 哈希定义

// 哈希定义

// 端口扩展器寄存器

#define IODIR (byte) 0x00

#define IPOL (byte) 0x02

#define GPINTEN (byte) 0x04

#define DEFVAL (byte) 0x06

#define INTCON (byte) 0x08

#define IOCON (byte) 0x0A

#define GPPU (byte) 0x0C

#define INTF (byte) 0x0E

#define INTCAP (byte) 0x10

#define GPIO (byte) 0x12

#define OLAT (byte) 0x14

// IOCON 寄存器中的位

#define BANK (byte) 0x80

#define MIRROR (byte) 0x40

#define SEQOP (byte) 0x20

#define DISSLW (byte) 0x10

#define HAEN (byte) 0x08

#define ODR (byte) 0x04

#define INTPOL (byte) 0x02



// I2C 设备地址

#define chordSwitchAddress 0x20 // 和弦开关地址

#define chordLEDaddress 0x21 // 和弦红色 LED 指示灯地址

#define stringSwitchAddress 0x22 // 琴弦开关地址

#define controlSwitchaddress 0x24 // 控制开关及指示灯地址

// 控制开关设备位掩码

// 控制开关设备位掩码

#define R1S 0x01 // 旋转编码器 1 步进

#define R2S 0x02 // 旋转编码器 2 步进

#define playSwitch 0x04 // 播放

#define fretSwitch 0x08 // 品丝控制

#define octave1Switch 0x10 // 八度 1

#define octave2Switch 0x20 // 八度 2

#define pick1Switch 0x40 // 拨片 1

#define pick2Switch 0x80 // 拨片 2

#define pushB 0x0100 // 按钮

#define octaveLEDr 0x0200 // 八度 LED 红色

#define octaveLEDg 0x1000 // 八度 LED 绿色

#define fretLEDr 0x0800 // 品丝 LED 红色

#define fretLEDg 0x02 // 品丝 LED 绿色

#define pickingLEDr 0x0400 // 模式 2 LED 红色

#define pickingLEDg 0x01 // 模式 2 LED 绿色

#define pickingSpeedLEDr 0x2000 // RGB LED 2 红色

#define pickingSpeedLEDg 0x4000 // RGB LED 2 绿色

#define pickingSpeedLEDb 0x8000 // RGB LED 2 蓝色

// 琴弦开关设备位掩码

#define m2LEDg 0x01 // 模式 2 LED 绿色

#define m3LEDg 0x02 // 模式 3 LED 绿色

#define finger1 0x20 // 手指 1 触摸开关

#define finger2 0x04 // 手指 2 触摸开关

#define finger3 0x08 // 手指 3 触摸开关

#define finger4 0x10 // 手指 4 触摸开关

#define ddrString 0x03c // 琴弦开关数据方向寄存器

#define ddrChord 0x03ff // 和弦开关数据方向寄存器

#define ddrControl 0x01ff // 控制开关数据方向寄存器

// Arduino 引脚分配

#define stringChange 2 // 琴弦切换按钮

#define thumbIn 3 // 拇指光学开关

#define chordChange 4 // 和弦切换按钮

#define controlChange 5 // 控制 I2C 指示灯

#define R1D 7 // 旋转编码器 1 方向

#define R2D 8 // 旋转编码器 2 方向

#define chordShowLEDr 9 // RGB LED 红色（PWM）

#define chordShowLEDg 10 // RGB LED 绿色（PWM）

#define chordShowLEDb 11 // RGB LED 蓝色（PWM）

#define FRET_NOISE 52 // 品丝滑音噪声





这设置了一堆预定义的数值，在编译时这些数值将替换名称，使代码更易读。例如，如果你想了解代表手指 1 触摸传感器的位，将其读作`finger1`比直接读取数字`0x20`要容易得多。

变量定义

接下来是一个文件，用于设置代码将要使用的所有变量。如代码清单 7-2 所示，应将其输入到 Arduino IDE 的 Variables.h 选项卡中。

***代码清单 7-2.*** 变量定义

// 变量设置

// 每根琴弦要演奏的 MIDI 音符值（空弦音 e3 a3 d4 g4 b4 e5）
byte note[6] = {52, 57, 62, 67, 71, 76};

int notePlaying[6] = {0,0,0,0,0,0}; // 每根琴弦正在演奏的音符 - 0 表示未发声

// 扫弦模式，琴弦 0 到 5，模式以 6 结尾
const prog_uchar PROGMEM pattern[12][12] = {
  0,1,2,3,4,5,6,6,6,6,6,6,
  5,4,3,2,1,0,6,6,6,6,6,6,
  0,1,2,3,4,5,4,3,2,1,0,6,
  5,4,3,2,1,0,1,2,3,4,5,6,
  1,2,4,3,1,2,4,3,6,6,6,6, // 库 2
  2,3,5,4,2,5,3,4,6,6,6,6,
  1,4,5,2,4,0,5,2,4,6,6,6,
  0,4,2,5,0,4,2,5,6,6,6,6,
  0,5,1,4,2,3,4,2,1,5,0,6, // 库 3
  0,2,4,1,3,5,6,6,6,6,6,6,
  0,1,2,3,0,1,2,3,4,5,6,6,
  0,1,2,3,4,5,3,4,5,6,6,6
};

// 拨弦模式中音符之间的延迟
const prog_uchar PROGMEM patternDelay[12][12] = {
  2,2,2,2,2,2,2,1,1,1,1,1,
  2,2,2,2,2,2,2,1,1,1,1,1,
  1,1,1,1,1,1,1,1,1,1,1,1,
  1,1,1,1,1,1,1,1,1,1,1,1,
  1,1,1,1,1,1,1,1,1,1,1,1, // 库 2
  1,0,1,2,1,1,1,1,1,1,1,1,
  0,0,0,1,1,2,1,1,2,1,1,1,
  1,1,1,1,1,1,1,1,1,1,1,1,
  0,2,0,2,0,2,0,2,0,2,1,1, // 库 3
  2,2,2,2,2,2,1,1,1,1,1,1,
  1,1,1,1,1,1,1,1,1,1,1,1,
  1,1,1,1,1,1,1,1,1,1,1,1
};



byte chordColourR[8] = { 0, 255, 196, 128, 64, 128, 0, 255 }; // 和弦的红色分量
byte chordColourG[8] = { 0, 0, 128, 0, 128, 32, 0, 196 };   // 和弦的绿色分量
byte chordColourB[8] = { 0, 0, 0, 64, 0, 128, 196, 230 };   // 和弦的蓝色分量

// 时间变量
int metronome = 0;
unsigned long pickTime, quench;
int currentTriggerState, lastChord = 0, currentChord, lastControl = 0, lastString = 0;

// 用于 LED 的位操作
int redChordLED = 0, greenChordLED = 0, stringLED = 0, modeLED = 0;
int pickPat = 0;   // 拨弦模式编号
int patShift = 0;  // 添加到拨弦模式编号的偏移量

// 演奏
int midiChannel = 0; // 使用的通道
boolean patPlaying = false, playing = true;
int playString = 0;  // 拨弦模式中要演奏的琴弦
int picksInPat = 10; // 此模式中的拨弦次数
int pickNum = 0;     // 在模式中已进行的步数
int delCount = 0, lastDel = 0; // 用于间隔拨弦时间的倒计时
int pat = 0;         // 要使用的拨弦模式
int voice = 0;       // 要发送的音色编号索引
boolean capoMode = false; // 是否使用变调夹
boolean push = false;     // 按钮变量
int capo = 0;        // 变调夹增加的数字
int octave = 0;      // 从开关得出的八度值

// 控制开关状态
boolean pick2SwitchState = false, pick1SwitchState = false;
boolean octave1SwitchState = false, octave2SwitchState = false;
int rot1 = 0x40, rot2 = 100;
int rot2PlayStore = 100, rot2StoreVoice = 0;

首先是定义每根琴弦将产生什么音符的数组。当按下和弦开关时，这个数组会被改变，然后是存储当前正在演奏的音符的数组。当新音符发声时，你需要用这个数组来关闭之前的音符。接着是定义拨弦模式的数组。

`pattern[][]`数组定义了演奏哪些琴弦以及演奏顺序。一个拨弦模式可以是任意长度，最多 12 个音符。如果你想提前结束它，只需用 6 填充数组中剩余的条目即可。

例如，数组中定义的第一个拨弦模式是：
0,1,2,3,4,5,6,6,6,6,6,6,
这简单地依次演奏了从 0 到 5 的所有六根琴弦。剩余的六个条目将被忽略，因此它们的值都是 6。这定义了琴弦被拨动的顺序；然而，时序由`patternDelay[][]`数组定义。它给出了每次拨弦之间的时间，通常对于简单的“下一个拨弦节拍”来说会是 1。但有时你希望同时拨动两根或更多琴弦，在这种情况下，使用的延迟值应为 0。如果你希望在拨弦中有更长的停顿，可以使用其他拨弦延迟值。我没有使用过大于 2 的值，但请随意尝试这个值以及拨弦模式。



三个`chordColour`数组定义了 RGB 和弦指示 LED 的颜色——这些定义了构成颜色的红、绿、蓝分量，可以更改为你选择的颜色。为了知道哪些 LED 已被代码的其他部分设置，在`for bit manipulation of LEDs`注释下定义了一些变量。每当一段代码需要改变一个 LED 时，它通过改变这些变量中对应所需 LED 的位来实现，然后将该变量写入端口扩展器。这样，一个部分的代码就不会无意中改变另一部分设置的 LED 状态。其余定义的变量用于运行草图时的通用用途。

定义和弦

最后，对于头文件，代码清单 7-3 中的内容应输入到 Arduino IDE 的 Chords.h 选项卡中。

***代码清单 7-3.*** 定义和弦

// 琴弦音符的查找表
const PROGMEM byte chordBank[29][6] = {
  40, 45, 50, 55, 59, 64, // 空弦音
  40, 47, 52, 56, 59, 64, // E 大调
  41, 41, 53, 57, 60, 65, // F 大调
  43, 47, 50, 55, 59, 67, // G 大调
  33, 45, 52, 57, 61, 64, // A 大调
  35, 47, 54, 59, 63, 66, // B 大调
  36, 48, 52, 55, 60, 64, // C 大调
  38, 38, 50, 57, 62, 66, // D 大调
  40, 47, 52, 55, 59, 64, // E 小调
  41, 41, 53, 56, 60, 65, // F 小调
  43, 50, 55, 58, 62, 67, // G 小调
  33, 45, 52, 57, 60, 64, // A 小调
  35, 47, 54, 59, 62, 66, // B 小调
  36, 48, 55, 60, 63, 67, // C 小调
  38, 47, 52, 55, 59, 64, // D 小调
  40, 47, 50, 56, 59, 64, // E7 大调
  41, 41, 51, 57, 60, 65, // F7 大调
  43, 47, 50, 55, 59, 65, // G7 大调
  33, 45, 52, 57, 61, 67, // A7 大调
  35, 47, 51, 57, 59, 66, // B7 大调
  36, 48, 52, 58, 60, 64, // C7 大调
  38, 38, 50, 57, 60, 66, // D7 大调
  40, 47, 52, 55, 62, 64, // E7 小调
  41, 48, 51, 56, 60, 65, // F7 小调
  43, 0, 53, 58, 62, 67,  // G7 小调
  45, 0, 55, 60, 64, 69,  // A7 小调
  35, 47, 54, 57, 62, 66, // B7 小调
  36, 48, 55, 58, 63, 67, // C7 小调
  38, 50, 53, 65, 62, 69, // D7 小调
};



const PROGMEM byte soundBank[] = {
  25,25,25,25,25,
  26,26,26,26,26,26,
  27,27,27,
  28,28,
  29,29,29,29,29,
  30,30,
  31,31,31,
  32,32,32,
  33,33,33,
  34,34,34,34,34,34,34,
  35,35,
  36,36,36,36,36,36,
  37,37,37,
  38,38,
  39,39,39,39,39,39,39,39,39,39,
  40,40 };

const PROGMEM byte bankLSB[] = {
  0,16,25,43,96,
  0,16,35,40,41,96,
  0,18,32,
  0,32,
  0,40,41,43,45,
  0,43,
  0,40,41,
  0,65,66,
  0,40,45,
  0,18,27,40,43,45,65,
  0,28,
  0,32,33,34,96,97,
  0,27,32,
  0,43,
  0,18,20,24,35,40,64,65,66,96,
  0,64};

这些数组像拨弦模式和延迟一样存储在处理器的程序存储器空间中。这通常是代码存放的地方，但对于存储不会变化的表格也很有用。这样做很有用，因为它们不占用处理器的 SRAM 空间，而 SRAM 是用于存储代码中的变量以及使 C 语言工作的额外代码的地方。在所有嵌入式处理器上，SRAM 都是有限的，所以最好不要使用它。事实上，如果没有这个技巧，你会耗尽内存，并发生奇怪的事情，比如变量丢失其值。



此列表展示了 56 个和弦以及和弦键可用的空弦音。这些数字是弹奏和弦时需要发送的基本 MIDI 音符编号。这适用于和弦开关及其后的三个开关。前两个开关用于选择和弦的大调与小调版本，以及大调和小调和弦的增七音。当用小指按下第三个开关时，可以定义另外四种和弦类型。这四种和弦类型不像前四种那样能整齐地归入一个体系，你可以根据自己的意愿随意定义它们。你可能希望它们与我定义的和弦有所不同，例如，加入升和弦与降和弦。



你会注意到，有些和弦的第一个或前两个数字向左偏移了。这不会影响数组，但你或许想要修改这些数字。这些音符在真实吉他上是无法实现的，要么是因为它们低于空弦音，要么是因为你的手指根本弯曲不到按弦的程度。如果你不想要这些音符，请将这些数字替换为零。

列表的后半部分定义了不同类型吉他的 MIDI 音色编号。它们被设计用于兼容雅马哈 MU10 类型的音源模块，在这种模块中，基本的 MIDI 音色变更编号会通过音色库选择 CC 号的 LSB（最低有效位）来补充该音色的额外变体。

我这样布局，希望能使其清晰明了——soundBank 数组中的每一行都具有相同的 MIDI 音色变更值，而 bankLSB 数组中的每一行则是对应的 LSB 音色库选择值。

因此，由数值 24（尼龙弦原声吉他）给出的 MIDI 音色，有五种变体，分别由音色库编号 0、16、25、43 和 96 提供。这些变体可以是对原始音色的处理，也可以是完全不同的替代音色。对于 MU10 上的第一个吉他音色 MIDI 24，其变体如下：

0 = 基本通用 MIDI 音色

16 = 明亮

25 = 释放

43 = 力度切换

96 = 替代音色 - 尤克里里

这些同样可以根据你的音源模块进行定制。如果你有一个简单的模块，不接受音色库参数，代码仍然可以工作；只是其中一些编号会给出相同的音色。事实上，MU10 还有更多变体，但由于变体编号显示在琴弦 LED 上，并且只有六个 LED，因此你可以选择的乐器音色最大数量被限制为 64 个。我特意选择只在此列表中包含吉他音色，因为我认为这符合乐器本身及其演奏方式。然而，这并不妨碍你为你的音源模块选择音色列表中的任何其他乐器。话虽如此，当演奏方式与自然乐器的声音一致时，音色通常会更加逼真。（你很少会在小号上听到指弹模式，对吧？）

主代码

现在是时候看看主代码了。但在那之前，最好先了解一下草图（sketch）的整体策略和流程。

该乐器基本上有两种模式：演奏模式，其目的是产生 MIDI 音符消息；以及编程模式，在此模式下你可以设置演奏模式中要使用的 MIDI 音色。

在这两种模式下，乐器的操作方式根本不同，因此主循环要做的第一件事就是判断当前处于哪种模式，并采取相应的行动。图 7-21 展示了代码的顶层流程图。



初始化

是

演奏中

编程

该演奏了？

模式？

另一个音符？

演奏音符

否

并设置时间

是

**列表 7.8**

用于下一个

控件

改变了？

**再次**

是

和弦

改变了？

否

**列表 7.6**

**列表 7.5**

更新

控件

否

读取新

和弦

是

模式

在变调夹

是

否

改变了？

模式下？

否

读取新

模式

拇指

是

更新

更新

改变了？

音色

变调夹

**列表 7.7**

停止 / 开始

**列表 7.8**

否

**列表 7.9**

音符

继续

控件

是

更新

改变了？

控件

否



***图 7-21.** 主代码流程图*

这里展示的是各项检查的执行顺序。在查看循环函数时，了解代码的实际运行逻辑会很有帮助。为了避免主代码变成一大块难以消化的内容，我将其拆分为六个代码清单。每个清单应按照此处给出的顺序，添加到 Arduino IDE 的 DunoCaster 选项卡中。



设置与循环函数

设置函数和循环函数如代码清单 7-4 所示。

***代码清单 7-4.*** 设置与循环函数

/* DunoCaster Midi 吉他 - Mike Cook

*/

// 需要包含的库

#include <Wire.h>

#include <Arduino.h>

#include "Chords.h"

#include "Defines.h"

#include "Variables.h"

// 代码开始

void setup() {

// I2C 变更输入

pinMode(chordChange, INPUT_PULLUP); #A

pinMode(stringChange, INPUT_PULLUP); #A

pinMode(controlChange, INPUT_PULLUP); #A

pinMode(thumbIn, INPUT_PULLUP); // 拇指开关 #A

pinMode(R1D, INPUT); // 旋转开关 1 方向 #A

pinMode(R2D, INPUT); // 旋转开关 2 方向 #A

pinMode(chordShowLEDr, OUTPUT); // 三色 LED 红色 #A

pinMode(chordShowLEDg, OUTPUT); // 三色 LED 绿色 #A

pinMode(chordShowLEDb, OUTPUT); // 三色 LED 蓝色 #A

analogWrite(chordShowLEDr, 255); // 三色 LED 红色 #A

analogWrite(chordShowLEDg, 255); // 三色 LED 绿色 #A

analogWrite(chordShowLEDb, 255); // 三色 LED 蓝色 #A

// 设置 I2C 设备

Wire.begin(); // 启动 I2C 接口

expander_write(chordSwitchAddress, (MIRROR | ODR)<<8, IOCON); #B

expander_write(stringSwitchAddress, (MIRROR | ODR)<<8, IOCON); #B

expander_write(controlSwitchaddress, (MIRROR | ODR)<<8, IOCON); #B

expander_write(chordLEDaddress, (MIRROR | ODR)<<8, IOCON); #B

expander_write(chordLEDaddress, 0x0, IODIR); // 设置为全部输出

expander_write(stringSwitchAddress, ddrString, IODIR); // 琴弦触发

expander_write(stringSwitchAddress, ddrString, GPINTEN); // 启用变化中断 expander_write(controlSwitchaddress, ddrControl, IODIR); // 控制开关

expander_write(controlSwitchaddress, ddrControl, IPOL); // 反转开关输入 expander_write(controlSwitchaddress, ddrControl, GPINTEN); // 启用变化中断 expander_write(controlSwitchaddress, ddrControl & 0xfffC, GPPU); // 启用上拉电阻 expander_write(chordSwitchAddress, ddrChord, IODIR); // 高 6 位输出，其余全部输入 198



expander_write(chordSwitchAddress, ddrChord, IPOL); // 反转开关输入，使 1 表示按下 expander_write(chordSwitchAddress, ddrChord, GPINTEN); // 启用变化中断 expander_write(chordSwitchAddress, ddrChord, GPPU); // 在输入上启用上拉电阻

// 设置 LED 的初始状态

expander_write(chordLEDaddress, redChordLED, OLAT); // 关闭所有 LED

expander_write(stringSwitchAddress, greenChordLED, OLAT); // 关闭所有 LED

expander_write(chordSwitchAddress, stringLED, OLAT); // 关闭所有 LED

expander_write(controlSwitchaddress, modeLED, OLAT); // 初始化模式红色 LED lastString = expander_read(stringSwitchAddress); // 获取开关初始状态 lastControl = expander_read(controlSwitchaddress);

// 设置串口 / MIDI

Serial.begin(31250); // MIDI 速度

// Serial.begin(9600); // 调试速度

programChange(midiChannel, 25); // 将 MIDI 音色设置为吉他

programChange(midiChannel +1 , 120); // 将下一个通道音色设置为品丝噪音

pickTime = millis() + rot2; // 音符的初始基本速度

// 确保软件认为所有输入都已变化

lastControl = ~expander_read(controlSwitchaddress);

doControl();

quench = millis() + 60000UL;

}

//********************* 主循环 ***********************************

void loop() {

if(playing) {

if(millis() > quench){ #C

stopNotes(); #C

quench = millis() + 60000UL; // 60 秒内不执行任何操作

}

if(millis() > pickTime){ // 更新音符或速度 LED 的时间 #D

if(patPlaying) {

if(delCount==0) doNextPick(); else delCount--; #D

}

else {pickTime = millis() + rot2; } // 设置下次检查音符的时间

metronome++; // 计数周期 #D

if(metronome > 7){ // 每 8 个节拍切换一次指示灯

// digitalWrite(LEDpin, !digitalRead(LEDpin)); #D

if((modeLED & pickingSpeedLEDr) == 0) modeLED ^= pickingSpeedLEDg;

modeLED ^= pickingSpeedLEDr; #D

expander_write(controlSwitchaddress, modeLED , OLAT); #D

metronome = 0; #D

// Serial.print(" time "); Serial.println(rot2, HEX);

}

}



// 检查和弦变化 #E

if(digitalRead(chordChange) == LOW){changeChord();} #E

// 检查触摸传感器

if(digitalRead(stringChange) == LOW){doString();} #E

// 检查拇指触发

if(digitalRead(thumbIn) == LOW && patPlaying == false){patPlaying = true;} #E

// 检查控制开关变化

if(digitalRead(controlChange) == LOW){doControl();} #E

}

else { // 如果未在演奏

if(digitalRead(controlChange) == LOW){ #F

doControl(); #F

if(!playing) { // 防止模式开关已切换至演奏状态 #F

if(capoMode) doCapo(); #F

else doChangeSound(); #F

}

}

}

} // 结束循环函数

#A 设置处理器 I/O 引脚的状态

#B 初始化端口扩展器 INT 内部连接 + 开漏中断

#C 检查挂起的音符

#D 检查是否需要更新声音并进行更新

#E 从控制输入更新变量

#F 更新编程模式的变量

首先要做的是包含外部库以及我们在定义变量和常量时放入其他选项卡的头文件。设置函数基本上分为三个部分。

初始化 I/O

第一部分初始化 Arduino 上的 I/O 引脚，并设置和弦显示 LED 的状态。这部分很直接，没有什么特别之处。

初始化 I2C

然而，下一部分稍微复杂一些。这部分用于设置四个 I2C 端口扩展器的状态。

我的配置方式是，端口扩展器上的两个 8 位端口在软件看来就像一个 16 位端口，其中端口 A 是低字节，端口 B 是高字节。这样可以最大限度地减少对 expander_write 函数的调用次数。对于每个扩展器，您需要设置哪些位是输入，哪些是输出。这是通过向数据方向寄存器 (DDR) 写入数据来完成的，逻辑 1 表示该位为输入，逻辑 0 表示输出。对于作为输入的位，有一个中断极性寄存器可以反转读取结果，因此输入上的逻辑 0 会被读取为逻辑 1。然后还有一个寄存器，用于设置输入引脚上的变化是否会导致中断输出被激活。最后还有一个寄存器，用于设置是否在输入上启用上拉电阻。如果您希望这些设置适用于所有输入，只需将相同的位模式写入不同的寄存器即可。



初始化外部设备

设置函数的最后一部分设置串口速度，发送程序变更（音色变更）消息，并设置一些变量的初始值。请注意，有一行注释掉的 9600 波特率代码。这是为了在您希望通过串口终端窗口运行调试会话时使用，因为该窗口无法以 MIDI 速度运行。在整个代码中，有一些注释掉的打印语句，如果您想查看程序运行进度，可以取消注释，但请确保在向 MIDI 模块发送数据时这些语句未处于激活状态。它们会被解释为奇怪的 MIDI 消息。

主循环函数



循环函数主要遵循图 7-20；ho 中的逻辑，但前几行中未显示的是悬挂音符检测器。当你从某根弦弹奏一个音符时，之前从该弦弹奏的音符会作为音符关闭消息发送。但当你完全停止弹奏时，由于没有下一个音符要弹奏，你的音源模块就永远不会收到音符关闭消息。这对某些音色来说无关紧要，因为它们会自然衰减，但其他音色则具有无限延音。因此，当你在最后一个音符弹奏后的两秒内没有产生新音符时，当前所有正在发声的音符都会被关闭。`quench` 变量用于实现此功能。每次发送音符开启消息时，它都会被更新为当前时间加上两秒。在循环顶部，代码会检查这个时间是否已过期，如果已过期，则调用一个函数来关闭所有正在发声的音符。

`millis` 系统时钟也用于计时音符何时应该产生，就像第[4 章](http://dx.doi.org/10.1007/978-1-4842-1721-4_4)中的 MIDI 操作程序一样。下一次拨弦的时间是旋转编码器的值加上 `millis` 计时器的当前状态，因此这个计时可以动态更改。每经过八个拨弦时间间隔，时间指示 LED 就会改变以显示速度。我在这里使用了八这个值，因为看起来合适；如果它与拨弦指示器以相同速度变化，看起来会太快，尤其是在设置为快速拨弦或听起来像扫弦时。

代码清单的其余部分定义了函数，因此我也会将它们分成几块。不过，这些函数可以按任意顺序输入到 DunoCaster 选项卡末尾的选项卡中。

**下一个拨弦函数**

清单 7-5 展示了下一个拨弦函数。

***清单 7-5.*** 下一个拨弦函数

```c
void doNextPick(){ // 输出拨弦模式中的下一个音符

do{

if(pgm_read_byte_near(&pattern[pat][pickNum]) != 6){ #A

int lastString = playString;

playString = pgm_read_byte_near(&pattern[pat][pickNum]); // 获取要弹奏的弦 if(note[playString] !=0) { // 该和弦中是否有音符要弹奏

if(notePlaying[playString]) { // 如果弦正在发声，则将其关闭

noteSend(0x80, notePlaying[playString], 0x00, midiChannel);

}

if(note[playString] !=0){

notePlaying[playString] = note[playString];

noteSend(0x90, note[playString], rot1, midiChannel);

quench = millis() + 2000; // 2 秒自动音符关闭

// 关闭其他弦的 LED，除非上一个延迟为零

Chapter 7 ■ the DunoCaster

if(lastDel !=0 ) stringLED &= 0xf003 ;

stringLED |= 1 << (playString + 6); // 打开此弦的 LED

expander_write(stringSwitchAddress, stringLED , OLAT);

}

delCount = lastDel = pgm_read_byte_near(&patternDelay[pat][pickNum]);

}

pickTime = millis() + rot2; #B

}

else { // 序列结束

patPlaying = false;

delCount = 0;

lastDel = 1; // 以便在下次拨弦时关闭 LED

pickNum = -1; // 递增后将为 0

// 不更新 pickTime

// 以便下一个模式的开始紧跟在最后一个模式之后

}

pickNum++;

} while(pgm_read_byte_near(&patternDelay[pat][pickNum]) == 0); #C

}

A# 仅当不是序列中的最后一个音符时才弹奏音符
B# 如果模式中还有其他内容，则设置下次拨弦的时间
C# 持续进行直到出现延迟，以便一次可以拨动多根弦
```

这基本上是在拨弦模式中获取下一个要弹奏的弦，关闭上一个音符，并开始新音符。如果上一个音符和这个音符之间的延迟为零，它会保持音符开启直到下一次。此外，代码还会更新弦 LED，以便你在灯光上看到拨弦模式的反映。在序列结束时，它会设置一些变量，以便下次调用此函数时，所有内容都将被关闭。代码被编写为 `do ... while` 循环，以便至少执行一次，但在零延迟的情况下，它会持续获取音符并弹奏它们。

**更改和弦**



清单 7-6 中的代码展示了变和弦时乐器的动作。它需要更新 LED，并从和弦数组中获取每根琴弦的新音符编号集合。

***清单 7-6.*** 变和弦

// 我们需要变和弦

void changeChord() {

int newState =0;

int mask;

int chord = 1;

if(capoMode) { #A

noteSend(0x80, FRET_NOISE, 0x00, midiChannel + 1);

}

newState = expander_read(chordSwitchAddress); // 获取和弦开关的位模式 if((newState & 0x7f) != 0){ // 和弦被按下

redChordLED = 1; // 设置顶部和弦 LED

greenChordLED = 0xE; // 并点亮其后的三个 LED



mask = 0xf;

while( (newState & redChordLED) == 0) { #B

redChordLED = redChordLED << 1;

greenChordLED = greenChordLED << 1;

mask = mask << 1;

chord++; // 移动到下一个和弦

}

rgbSet(chordColourR[chord],chordColourG[chord],chordColourB[chord]);

LEDwrite(newState & mask, greenChordLED);

// 如果启用，发送品丝噪音

if(capoMode) {

noteSend(0x90, FRET_NOISE, rot1, midiChannel + 1);

}

// 将任何修饰键添加到基础和弦

redChordLED = redChordLED << 1;

if( (redChordLED & newState) !=0 ) chord += 7; // 第一个修饰键

redChordLED = redChordLED << 1;

if( (redChordLED & newState) !=0 ) chord += 14; // 第二个修饰键

redChordLED = redChordLED << 1;

if( (redChordLED & newState) !=0 ) chord += 28; // 第三个修饰键

} // 和弦按下结束

else { // 和弦释放

LEDwrite(0, 0); // 关闭 LED

rgbSet(0,0,0); // 关闭和弦颜色 LED

chord = 0;

stopNotes(); // 所有音符关闭

} // 和弦释放结束

// 将库复制到当前音符

for(int j=0;j<6;j++){

note[j]=pgm_read_byte_near(&chordBank[chord][j]);

if(note[j] != 0) note[j] += octave + capo; #C

// Serial.print(octave,DEC); Serial.print(" note number "); Serial.println(note[j], DEC);

}

}

#A 如果启用，关闭之前的品丝噪音

#B 移动 LED 模式直到与开关匹配

#C 不调整零值/非演奏音符

仅当和弦开关状态发生变化时才会调用此函数，因此开关的新状态会被读入一个名为 newState 的变量中。它会检查是否是七个和弦键之一发生了变化，而不是末尾的三个补充键。然后，通过滑动位模式使其与最高位匹配，计算出最顶部键的红色 LED 以及其后三个绿色 LED 的位模式。chord 变量将包含所按下的根和弦的编号。据此，可以设置和弦指示灯 LED。

你还需要知道所需和弦的变体，这由根和弦开关之后的三个开关决定。完成后，你可以使用和弦查找表将音符复制到音符数组中，并在复制时根据八度和变调夹移位变量对其进行修改。如果没有检测到任何键被按住，则关闭和弦 LED。如果该模式已启用，此函数还会发送品丝噪音 MIDI 消息。



设置新的拨弦模式

下一个函数，如清单 7-7 所示，展示了当其中一个琴弦触摸控件被激活时，如何设置新的指弹模式。

***清单 7-7.*** 设置新的拨弦模式

void doString(){

int string, stringState;

string = expander_read(stringSwitchAddress);

// Serial.print(string, HEX); Serial.print(" - ");

stringState = string ^ lastString; #A

if( ( stringState & finger1) !=0 ) {

if(((string & finger1) == 0) && (patPlaying == false)){

patPlaying = true; #B

pat=patShift; #C

} }

if( ( stringState & finger2) !=0 ) {

if(((string & finger2) == 0) && (patPlaying == false)){

patPlaying = true;

pat=1 + patShift; // 要演奏的模式

} }

if( ( stringState & finger3) !=0 ) {

if(((string & finger3) == 0) && (patPlaying == false)){

patPlaying = true;

pat=2 + patShift; // 要演奏的模式

} }

if( ( stringState & finger4) !=0 ) {

if(((string & finger4) == 0) && (patPlaying == false)){

patPlaying = true;

pat=3 + patShift; // 要演奏的模式

} }

lastString = string; #D

}



#A - 仅筛选出自上次以来发生变化的字符串

#B - 触发某个模式的播放

#C - 设置要播放的模式

#D - 记住字符串的新状态，以便下次调用此函数时使用

只有当拇指开关未产生连续的拨弦信号时，此操作才会改变拨弦模式。否则，它将根据手指开关被按下的情况设置一个新模式，并预置系统以发送一轮该模式。`patShift` 变量取自模式库开关，并与手指传感器结合，生成指向 `pattern` 和 `patternDelay` 数组的索引。使用数组可以让这段代码更简洁，但当前的写法更易于理解。

更新控制函数

接下来，我们来看清单 7-8 中的更新控制函数。该函数的作用是：当控件状态发生变化时，检查这些变化，梳理出具体变更内容，据此设置模式变量，并更新状态 LED。该函数的整体流程如图 7-22 所示。



**这是清单 7.8**

获取已发生变化的控件

**需要处理两个控件**

是

旋转控件

更新

根据模式约束数值

数值

已变化

否

是

按钮

更新

变量

已变化

否

是

品丝开关

更新

更新

LED

变量

已变化

否

是

八度开关

更新

更新

LED

变量

已变化

否

拨弦

是

模式库开关

更新

更新

LED

变量

已变化

**这样旋转控件的数值**

否

**就能与你上次处于此模式时保持一致。**

是

演奏/编程

更新

开关已变化

存储并检索旋转控件变量

LED

否

结束

***图 7-22.** 更新控制流程图*



***清单 7-8.*** 更新控制函数

```c
void doControl(){

int control = expander_read(controlSwitchaddress); // 获取输入当前状态
int change = control ^ lastControl; // 找出已变化的内容

// Serial.print(control,HEX); Serial.print(" "); Serial.println(change, HEX);
if((change & R1S) != 0) { #A

if(digitalRead(R1D) == LOW) rot1++;

else {

if(rot1 > 0) rot1--;

}

if(rot1 > 127) rot1=127;

// Serial.print(rot1, DEC); Serial.print(" / "); Serial.println(rot2, DEC);

}

if((change & R2S) != 0) {

if(digitalRead(R2D) == LOW) rot2++;

else {

if(rot2 > 0) rot2--;

}

// Serial.print(rot1, DEC); Serial.print(" / "); Serial.println(rot2, DEC);

}

if( (change & pushB) !=0 ){ #B

// Serial.println("push");

if((control & pushB) == 0) push = true; else push = false;

}

// 处理品丝开关

if((change & fretSwitch) != 0){

if(control & fretSwitch) {

modeLED &= ~fretLEDr; // 红色关闭

stringLED |= fretLEDg; // 绿色开启

capoMode = true;

}

else {

modeLED |= fretLEDr; // 红色开启

stringLED &= ~fretLEDg; // 绿色关闭

capoMode = false;

}

expander_write(controlSwitchaddress, modeLED , OLAT);

expander_write(stringSwitchAddress, stringLED , OLAT);

} // 品丝开关处理结束

// 处理八度开关

if( ((change & octave1Switch) !=0 ) || ((change & octave2Switch) !=0 ) ){

if((control & octave1Switch) == 0) {

modeLED &= ~octaveLEDr; // 红色关闭 #C

octave1SwitchState =true; #C

}



else { #C

modeLED |= octaveLEDr; // 红色开启 #C

octave1SwitchState =false; #C

}

if((control & octave2Switch) == 0) { #C

modeLED &= ~octaveLEDg; // 绿色关闭 #C

octave2SwitchState =true; #C

}

else {

modeLED |= octaveLEDg; // 绿色开启 #C

octave2SwitchState =false; #C

}

expander_write(controlSwitchaddress, modeLED , OLAT); #D

octave = 12;

if(octave1SwitchState) octave = 0; #D

if(octave2SwitchState) octave = 24; #D

} // 八度开关代码处理结束

// 处理拨弦库开关

if( ((change & pick2Switch) !=0 ) || ((change & pick1Switch) !=0 ) ){

if((control & pick2Switch) == 0) {

stringLED &= ~pickingLEDg;

pick1SwitchState =true;

}

else {

stringLED |= pickingLEDg;

pick1SwitchState =false;

}

if((control & pick1Switch) == 0) {

modeLED &= ~pickingLEDr;

pick2SwitchState = true;

}

else {

modeLED |= pickingLEDr;

pick2SwitchState = false;

}

expander_write(stringSwitchAddress, stringLED , OLAT);
```


expander_write(controlSwitchaddress, modeLED , OLAT);

patShift=4;

if(pick2SwitchState) patShift = 0;

if(pick1SwitchState) patShift = 8;

} // 拨片库选择代码结束

// 演奏/编程开关

if( (change & playSwitch) !=0 ){

// Serial.println("开关 1");

if((control & playSwitch) == 0) {

playing = false;

stopNotes();



rot2PlayStore = rot2; #E

rot2= rot2StoreVoice;

// 打开绿色琴弦 LED 作为计数器显示的背景

expander_write(chordSwitchAddress, 0xfc00 , OLAT);

stringLED &= 0xf03f; // 移除红色 LED

stringLED |= (rot2 << 6) & 0x0fc0; // 根据 rot2 控制设置 LED expander_write(stringSwitchAddress, stringLED , OLAT); // 显示计数

// Serial.print(" 进入音色设置 "); Serial.println(rot2, HEX);

}

else {

playing = true;

expander_write(chordSwitchAddress, 0x0000 , OLAT); // 关闭绿色 LED

stringLED &= 0xf03f; // 移除红色 LED

expander_write(stringSwitchAddress, stringLED , OLAT);

rot2StoreVoice = rot2; // 保存并恢复旋转编码器 2 的值

rot2 = rot2PlayStore;

// Serial.print(" 进入演奏模式 "); Serial.println(rot2, HEX);

}

}

lastControl = control & 0x1FF; // 保存状态以便下次检测变化

}

#A 检查并调整旋转输入

#B 检查并更新按钮开关

#C 更新三位（中间断开）开关

#D 根据开关状态更新 LED 和偏移值

#E 为不同模式保存并恢复旋转编码器 2 的值

这是一个相当长的函数，但它需要处理很多事情。它首先获取控制开关的新状态，然后将其与上一次状态进行异或运算，得到一个名为`change`的变量，该变量指示自上次调用此函数以来哪些位发生了变化。该函数仅在相应的位（开关）发生变化时才执行操作。

首先，它检查两个旋转编码器是否需要更新。如果需要，则根据方向引脚递增或递减控制变量。代码还对变量中的值进行了限制，旋转编码器 1 的值不允许超出 0 到 127 的范围（用于音符力度）。旋转编码器 2

仅在下限受到限制，不允许低于零。该控制没有上限，因为它以毫秒为单位设置拨弦速度，并且实际上没有慢到需要施加限制的速度。

然后更新按钮状态。注意，它不对信息做任何处理——只是更新变量供其他函数使用。检查品丝、八度移位和拨弦模式库的控制开关，并更新其状态 LED 和设置变量。

最后一部分检查演奏/编程模式开关，并更新琴弦 LED 以反映控制状态。注意，由于旋转编码器 2 在两种模式下具有不同的功能，它会将适当的值保存并恢复到名为`rot2`的控制变量中。在演奏模式下，它控制速度；在编程模式下，它控制音色编号。通过在切换模式时保存/恢复这些值，可以将控制与模式变化隔离开来。当从更改音色切换回来时，拨弦速度保持不变，这感觉很自然，但就像嵌入式系统中大多数“自然”的事情一样，你需要为此付出努力。



MIDI 函数

下一部分是处理所有 MIDI 消息的函数。这些函数见代码清单 7-9。

***代码清单 7-9.*** MIDI 函数

void doChangeSound(){

if(rot2 > 63) rot2=63; #A

if(push){

// Serial.print(" 音色编号 "); Serial.print(pgm_read_byte_near(&soundBank[rot2]), DEC);

// Serial.print(" 库编号 "); Serial.println(pgm_read_byte_near(&bankLSB[rot2]), DEC); bankChange(0,0);

bankChange(32, pgm_read_byte_near(&bankLSB[rot2])); // 更改库 LSB

programChange(midiChannel, pgm_read_byte_near(&soundBank[rot2])); // 更改 MIDI 音色 expander_write(chordSwitchAddress, 0x0000 , OLAT); // 关闭绿色 LED



while((expander_read(controlSwitchaddress) & pushB) ==0){ delay(10) ;} #B

expander_write(chordSwitchAddress, 0xFC00 , OLAT); // 点亮绿色 LED

expander_write(stringSwitchAddress, (rot2 << 6) & 0x0fc0 , OLAT); // 显示计数

}

else { #C

stringLED &= ~0x0fc0; // 清除红色 LED

// 显示计数

expander_write(stringSwitchAddress, ((rot2 << 6) & 0x0fc0) | stringLED , OLAT);

}

}

// 演奏一个 MIDI 音符

void noteSend(byte cmd, byte data1, byte data2, byte chan) {

cmd = cmd | chan; // 合并通道号

Serial.write(cmd);

Serial.write(data1);

Serial.write(data2);

}

// 改变音色

void programChange(byte chan, byte data1) {

chan |= 0xC0; // 音色改变指令

Serial.write(chan);

Serial.write(data1);

}

// 改变音色库

void bankChange(byte cmd, byte data1) {

Serial.write(0xB0 | midiChannel); // 控制改变

Serial.write(cmd);

Serial.write(data1);

}



// 停止所有琴弦上的音符演奏

void stopNotes() {

boolean first = false;

for(int i=0;i<6;i++){

if (notePlaying[i] != 0) {

noteSend(0x80, notePlaying[i], 0x00, midiChannel);

first = true; #D

notePlaying[i] = 0;

}

}

if(first) noteSend(0x80, FRET_NOISE, 0x00, midiChannel + 1);

stringLED &= 0xf003; // 关闭红色琴弦 LED

expander_write(stringSwitchAddress, stringLED, OLAT);

}

void doCapo(){

int bar=0;

if(rot2 > 6) rot2=6; #E

bar = (0x3f << rot2) & 0x0fc0;

if(push){

capo = rot2;

expander_write(chordSwitchAddress, 0x0000 , OLAT); // 关闭绿色 LED

}

else {

expander_write(chordSwitchAddress, 0xFC00 , OLAT); // 点亮绿色 LED

stringLED &= ~0x0fc0; // 清除红色 LED

}

expander_write(stringSwitchAddress, bar | stringLED, OLAT);

if(push) {

// 按住时不做任何操作

while((expander_read(controlSwitchaddress) & pushB) ==0){ delay(10) ;}

expander_write(chordSwitchAddress, 0xFC00 , OLAT); // 点亮绿色 LED

}

}

#A 需要此值，因为与变调夹模式的最大值不同

#B 保持——当按钮仍被按住时不执行任何操作

#C 按钮未按下——仅在琴弦 LED 上显示旋转编码器数值

#D 标记，用于稍后同时发送品丝噪音关闭信号

#E 需要此值，因为与改变音色模式的最大值不同

第一个函数——doChangeSound——在按下按钮时会发送一条改变音色消息（音色库改变加音色改变）。其余代码确保该函数仅在乐器处于程序模式时被调用。音量/音色旋转编码器的最大值限制为 63，

并将使用 bankLSB 数组恢复音色库编号，以及使用 soundBank 数组获取程序（音色）编号。请注意，由于这些数组存储在处理器程序存储器中，你需要使用函数 pgm_read_byte_near 来提取编号。

数据发送完毕后，程序会进入一个 while 循环，直到按钮被释放。这可以防止发送多条消息。如果按钮尚未按下，则当前值



音量/音色旋转编码器的数值会以二进制形式显示在琴弦 LED 上；或者在变调夹模式下，会显示为一个长度递增的条形，代表变调夹所在的品丝位置。这些 LED 是隐藏的，因此你不能依赖 LED 熄灭来表示逻辑 0，因为缺少位置信息。绿色 LED 作为背景常亮，因此逻辑 1 由红色 LED 点亮表示，呈现橙/黄色；逻辑 0 则无红色 LED 点亮，呈现绿色。

如果你一直从头阅读本书，那么其他 MIDI 函数应该很熟悉了。

它们只是在乐器通过全局变量 midiChannel 设定的通道号上发送一条 MIDI 消息。

轻量级函数

接下来是一些用于控制 LED 等的轻量级函数。这些函数如代码清单 7-10 所示。

***代码清单 7-10.*** 小型函数

// 输出红/绿 LED

void LEDwrite(int r, int g) {

int i;

i = r | (g << 10);

expander_write(chordLEDaddress, i , OLAT);

stringLED &= 0x0fc3; // 保留琴弦 LED 不变



stringLED |= (g << 6) & 0xf003; /// 加入绿色和弦 LED

expander_write(stringSwitchAddress, stringLED , OLAT);

}

void rgbSet(int r, int g, int b){

analogWrite(chordShowLEDr, 255-r);

analogWrite(chordShowLEDg, 255-g);

analogWrite(chordShowLEDb, 255-b);

}

LEDwrite 函数能够轻松应对红色/绿色和弦 LED 在单个扩展器上不连续分布的情况。它只需接收每种颜色的独立位模式，然后生成一个名为 i 的临时变量，将两种颜色的位组合在一起，仿佛它们位于连续的位置。由于该变量是整数（16 位），任何高于此的位都会被直接移除，结果值被写入 chordLEDaddress。这样，绿色 LED 位模式的高四位会被写入 stringSwitchAddress 扩展器。然而，该扩展器还连接了琴弦 LED，因此绿色和弦 LED 位会与琴弦 LED 的当前值合并，生成一个位模式，写入扩展器时不会影响任何不应改变的 LED。

另一个函数通过从最大值 255 中减去所需亮度级别，为电流沉配置设置和弦显示 LED。

扩展器通信函数

最后一组函数被称为内务函数，因为它们处理程序与端口扩展器之间的通信。你可以通过两种根本不同的方式配置多路复用器的控制寄存器 IOCON，这两种方式决定了扩展器寄存器的布局和地址。可以将其配置为端口 A 和端口 B 的独立寄存器组，也可以将端口交错排列，使得每隔一个地址在两个端口之间切换。在本程序中，我选择了后者，因为这意味着我可以将每个扩展器视为拥有 16 位寄存器。这反过来使编程更加容易，因为许多硬件（如和弦开关和和弦 LED）需要超过 8 位，尽管如此，我仍然可以在同一地址访问它们。这些函数被编写为将传入的 16 位数值拆分为两个 8 位数值，并以两个独立字节的形式送入扩展器。在 IOCON 寄存器中，我启用了地址递增（实际上这是默认选项），这样如果我连续写入两个字节，它们将进入两个连续的寄存器。这些函数如清单 7-11 所示。

***清单 7-11.*** 扩展器通信函数

void expander_write(int address, int data, int reg) {

Wire.beginTransmission(address); #A

Wire.write(reg);

Wire.write(0xff & data); // 低字节 #B

Wire.write(data >> 8); // 高字节 #B

Wire.endTransmission();

}

int expander_read(int address) {

int data = 0;

// 发送输入寄存器地址

Wire.beginTransmission(address);

Wire.write((byte)GPIO);

Wire.endTransmission();

// 连接设备并请求两个字节

Wire.requestFrom(address, 2);

if (!Wire.available()) { } #C

data = Wire.read();

if (!Wire.available()) { } #C

data |= Wire.read() << 8;

Wire.endTransmission();

return data;

}

#A 设置输出寄存器地址

#B 连接设备并发送两个字节

#C 等待数据到达

写入函数是最简单的。它接收扩展器的地址、要写入的数据以及要写入的寄存器。因此，你首先将寄存器编号写入扩展器，然后使用按位与运算将数据拆分为两个字节，仅保留低八位。接着，你使用右移操作将高八位移到低八位以便发送。在这两次写入之间，扩展器的寄存器编号会自动递增。

读取函数实际上只读取扩展器的 GPIO 寄存器，但这正是你所需要的全部功能。

因此，你只需将扩展器的地址传入函数。从扩展器返回的两个字节被组合成一个 16 位整数，并从函数返回。

成品乐器

现在，如果你已正确遵循所有步骤，你应该已经拥有一个成品乐器。是时候探索它所能创造的各种声音和演奏风格的可能性了。

我在 YouTube 上有一个展示其演奏的视频，地址为[`www.youtube.com/watch?v=ehy9xgl4YCs`](http://www.youtube.com/watch?v=ehy9xgl4YCs)，它的受欢迎程度让我非常惊讶。视频中有几张制作阶段的照片，以及它被“演奏”的示例。你将看到每个触摸传感器产生的不同拨弦风格，以及拇指传感器产生的连续重复模式。

快速的拨弦模式听起来像扫弦，而模仿弗拉门戈风格也很容易实现。如果你拿一些以表格格式（有时称为指法谱格式）发布的吉他乐谱，只需按住相应的按键即可得到指法谱和弦。大多数和弦，尤其是在简易版指法谱中，最多只需三个手指即可完成。这包括大三和弦、小三和弦、大七和弦和小七和弦的组合。

总结

最终的乐器易于演奏，并能产生多种多样的声音变化。我甚至很快学会了演奏《日升之屋》。虽然它使用 MIDI，但最终的声音和演奏风格却一点也不像 MIDI。简而言之，它实现了我的初衷：制作一种易于学习，并在所需演奏技巧与学习投入之间取得恰当平衡的乐器。

待办事项

有很多方法可以扩展这个乐器。一种方法是添加独奏模式，其中琴弦触摸传感器仅触发和弦中的一根弦。你可以加入一个摇把来为音符添加一点弯音，或者添加颤音控制，或任何其他类型的 MIDI CC 控制器。你可以将琴弦触摸传感器更换为你在[第 5 章](http://dx.doi.org/10.1007/978-1-4842-1721-4_5)中研究过的力传感器，从中获取音符力度数据以及触发数据。

另一个想法是将你在[第 4 章](http://dx.doi.org/10.1007/978-1-4842-1721-4_4)中研究过的一些 MIDI 效果（例如琶音器）集成到乐器中。虽然端口扩展器上的所有 I/O 都已使用，但处理器上还有几个空闲输入线可用于控制这些效果。

该乐器可以建造在不同风格的外壳中，比我的设计小得多或大得多。

你甚至可以改变形状，使其看起来不像吉他。我非常期待听到和看到你的创意。

