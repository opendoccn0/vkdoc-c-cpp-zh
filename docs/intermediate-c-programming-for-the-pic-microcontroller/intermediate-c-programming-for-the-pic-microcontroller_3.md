# 3. 24 小时时钟

在本章中，你将创建一个运行 24 小时时钟的项目。最初，时钟将显示在一组七段数码管上。然后，时钟将显示在液晶显示器（LCD）上。

七段数码管将显示分钟和小时，但 LCD 将显示秒、分钟、小时和星期几。

首先，你将研究如何解决在不同时刻递增显示的逻辑问题。这是因为一分钟有 60 秒，一小时有 60 分钟，但一天有 24 小时。

为了解决这个问题，实际上是为了解决你想解决的任何问题，你必须将其分解为可识别的步骤。然后，你创建一系列指令，使你能够将这些事件整合在一起，并为任务提供解决方案。

阅读本章后，你将了解以下内容：

*   如何将任务分解为小步骤

*   什么是 LCD

*   如何使用 C 语言编程控制 LCD

*   开关抖动问题以及如何克服它

*   如何使用 `#define` 函数为一系列指令创建宏

*   如何使用 switch 和 case 语句

## 七段数码管

由于此示例仅显示分钟和小时，因此你只需要四个七段数码管。请注意，分钟和小时都将有单位和十位。为了便于引用这些不同的数码管，你将创建四个变量，名称如下：

*   `minUnits`

*   `minTens`

*   `hourUnits`

*   `hourTens`



## 使用七段数码管实现 24 小时制时钟的算法

以下步骤是我对如何解决该任务的解读。可能存在其他方法，但我认为这是一种可用于完成任务的逻辑方法。你应该先明确系统需要做什么，然后设计一个解决方案，使系统能够执行这些步骤。

你已经确定需要四个七段数码管，每个数码管用于显示一位数字。

`minUnits` 和 `hourUnits` 将显示 0 到 9 之间的值。`minTens` 将显示 0 到 6 之间的值，`hourTens` 将显示 0 到 2 之间的值。但是，你需要理解，当 `hourTens` 从 0 变为 1 时，`hourUnits` 也会从 0 变为 9。然而，当 `hourTens` 显示数字 2 时，`hourUnits` 只会从 0 变为 3。这是因为当时钟显示 23:59 时，在分钟个位的下一次递增时，整个显示将回到 00:00。

1.  **确定数码管的变化方式**
    1.  由于系统是一个时钟，数码管将以分钟为单位变化（即每分钟显示变化一次）。这意味着你需要一个一分钟的延时。

2.  **设置时钟**
    1.  你需要一种方法来将时钟设置为正确的时间，然后让时钟从该时间开始递增。这可以通过使用三个按钮来实现。为了标识这些按钮，给它们命名如下：
        1.  `incButton`

2.  `decButton`

3.  `setButton`

3.  它们的名称应能暗示其功能，但为了明确起见，功能如下：
    1.  `incButton` 每次短暂按下时，将当前数字增加一。

2.  `decButton` 每次短暂按下时，将当前数字减少一。

3.  `setButton` 将当前数字设置为其已更改的值，并移动到下一个要设置的数字，或结束时间设置。

4.  一旦显示设置完成，它将每分钟递增一次，并按以下方式变化：
    1.  `minUnits` 将从 0 递增到 9，下一次变化时，个位将回到 0，并且 `minTens` 将递增。

2.  `minUnits` 将继续以相同方式变化。

3.  `minTens` 将相应递增，直到 `minTens` 的值为 5 且 `minUnits` 的值为 9（即 59）。
        1.  在下一次递增时，`minUnits` 和 `minTens` 将回到 0，并且 `hourUnits` 将递增。

2.  现在，由于 `minUnits` 和 `minTens` 继续递增，那么当从 `minTens = 5` 和 `minUnits = 9` 变化时，它们都将回到 0，并且 `hourUnits` 将再次递增。这将持续到 `hourUnits` 显示 9。在 `hourUnits` 的下一次递增时，它将回到 0，并且 `hourTens` 将从 0 递增到 1。

5.  此序列将持续到 `hourTens` 显示 2。然后，在 `hourUnits` 从 3 递增到（本应是）4 的下一次变化时，整个显示将回到 0。

6.  为了控制程序中的序列，你需要一个以分钟为单位递增的定时器。

7.  系统将需要以下输入、输出和定时器：
    1.  三个瞬时开关作为输入

2.  四个 8 位端口，用于控制四个七段数码管的显示

3.  一个以分钟计时的定时器

4.  四个输出端口将是：
        1.  PORTA

2.  PORTB

3.  PORTC

4.  PORTD

5.  一个输入端口将是 PORTE。

6.  没有模拟输入，因此可以关闭 ADC。

8.  你将使用内部振荡器模块来生成主振荡器。这是因为你不能将 PORTA 用于晶振。

9.  在你按照需要初始化 PIC 之后，程序的第一部分将是设置小时和分钟，从而设置时钟的时间。请注意，时钟最初应在所有四个七段数码管上显示零。

10.  最后一部分将是每分钟相应地递增显示。

11.  现在你有了算法，可以开始设计程序了。这一步通常涉及构建流程图。然而，流程图会占用大量篇幅，我更感兴趣的是向你展示如何用 C 语言对 PIC 进行编程。

## PIC 的初始化

由于你使用内部振荡器模块并关闭了 WDT 和 LVP，你可以使用之前创建的 `conFigInternalOscNoWDTNoLVP.h` 头文件。你也可以使用另一个头文件 `PICSetUp.h`，但你可能需要更改一些设置，如下所述：

*   `TRISA = 0X00;` 将 PORTA 从输入改为输出

*   `TRISD = 0x00;` 将 PORTD 从输入改为输出

*   `TRISE = 0xFF;` 将 PORTE 从输出改为输入

一如既往，创建一些有助于程序阅读的定义是很有用的。在第 2 章中，你为在七段数码管上显示数字 0 到 9 的二进制数创建了一些定义。它们是：

```
#define zero    0b01000000
#define one     0b01111001
#define two     0b00100100
#define three   0b00110000
#define four    0b00011001
#define five    0b00010010
#define six     0b00000011
#define seven   0b01111000
#define eight   0b00000000
#define nine    0b00011000
```

你还会为三个按钮使用以下定义：

```
#define incButton PORTEbits.RE0
#define decButton PORTEbits.RE1
#define setButton PORTEbits.RE2
```

由于程序将响应这些按钮的激活，它将使用 `if` 语句（例如 *if (incButton)，则递增显示*）。此外，每分钟它都会根据显示上的当前值来更改显示。这也将涉及 `if` 语句的使用。

程序的完整列表如清单 3-1 所示。



```
1\. /* 一个用于控制 24 小时时钟的程序
2\. 显示在 4 个七段数码管上
3\. 由 H. H. Ward 先生为 PIC18f4525 编写
4\. 日期：2019 年 1 月 15 日 */
5\. #include 
6\. #include 
7\. #include 
8\. //一些定义
9\. #define zero    0b01000000
10\. #define one     0b01111001
11\. #define two     0b00100100
12\. #define three   0b00110000
13\. #define four    0b00011001
14\. #define five    0b00010010
15\. #define six     0b00000011
16\. #define seven   0b01111000
17\. #define eight   0b00000000
18\. #define nine    0b00011000
19\. #define incButton PORTEbits.RE0
20\. #define decButton PORTEbits.RE1
21\. #define setButton PORTEbits.RE2
22\. //一些变量
23\. unsigned char n, m;
24\. unsigned char minUnits = 0, minTens = 0, hourUnits = 0, hourTens = 0;
25\. //一些子程序
26\. void debounce ()
27\. {
28\. TMR0 = 0;
29\. while (TMR0  0) minUnits --;
65\. else minUnits = 0;
66\. while (decButton);
67\. PORTA = displaynumber [minUnits];
68\. }
69\. if (setButton) debounce ();
70\. if (setButton) goto mintensset;
71\. goto minunitsset ;
72\. //**************************************************
73\. mintensset:while (setButton);
74\. PORTB = displaynumber [minTens];
75\. if (incButton)debounce ();
76\. if (incButton)
77\. {
78\. if (minTens  0)
88\. minTens --;
89\. else minTens = 0;
90\. while (decButton);
91\. PORTB = displaynumber [minTens];
92\. }
93\. if (setButton) debounce ();
94\. if (setButton) goto hoursunitsset;
95\. goto mintensset;
96\. //设置小时
97\. hoursunitsset: while (setButton);
98\. PORTC = displaynumber [hourUnits];
99\. if (incButton)debounce ();
100\. if (incButton)
101\. {
102\. hourUnits ++;
103\. while (incButton);
104\. PORTC = displaynumber [hourUnits];
105\. }
106\. if (decButton)debounce ();
107\. if (decButton)
108\. {
109\. if (hourUnits > 0)
110\. hourUnits --;
111\. else hourUnits = 0;
112\. while (decButton);
113\. PORTC = displaynumber [hourUnits];
114\. }
115\. if (setButton) debounce () ;
116\. if (setButton) goto hourstensset;
117\. goto hoursunitsset;
118\. //**************************************************
119\. hourstensset: while (setButton);
120\. PORTD = displaynumber [hourTens];
121\. if (incButton)debounce ();
122\. if (incButton)
123\. {
124\. if (hourTens  0)
134\. hourTens --;
135\. else hourTens = 0;
136\. while (decButton);
137\. PORTD = displaynumber [hourTens];
138\. }
139\. if (setButton) debounce ();
140\. if (setButton) goto clock;
141\. goto hourstensset;
142\. //*************************************************
143\. clock: while (1)
144\. {
145\. for (m = 0; m <60; m++)
146\. {
147\. for (n = 0; n <29; n++)
148\. {
149\. TMR0 = 0;
150\. while (TMR0 < 255);
151\. }
152\. }
153\. minUnits ++;
154\. if (minUnits == 10)
155\. {
156\. minUnits = 0;
157\. minTens ++;
158\. if (minTens == 6)
159\. {
160\. minTens = 0;
161\. hourUnits ++;
162\. if (hourTens < 2)
163\. {
164\. if (hourUnits == 10)
165\. {
166\. hourUnits = 0;
167\. hourTens ++;
168\. }
169\. }
170\. else if (hourTens == 2)
171\. {
172\. if (hourUnits == 4)
173\. {
174\. hourUnits = 0;
175\. hourTens =0;
176\. }
177\. }
178\. }
179\. }
180\. PORTA = displaynumber [minUnits];
181\. PORTB = displaynumber [minTens];
182\. PORTC = displaynumber [hourUnits];
183\. PORTD = displaynumber [hourTens];
184\. }
185\. }
清单 3-1
七段数码管上的 24 小时时钟
```

## 清单 3-1 分析

我希望第 1 行到第 25 行的指令对你来说并不陌生，因为你之前已经使用过它们。我将从第 26 行开始讲解。

```
第 26 行: void debounce ()
```

这是一个子程序，我在第 2 章中介绍了如何设置和使用子程序。然而，这个子程序所实现的功能需要一些解释。

这个子程序创建了一个软件解决方案，用于解决开关抖动引起的问题。当您尝试闭合开关或断开开关时，开关会在断开和闭合状态之间物理弹跳。这种弹跳动作是由开关遵循牛顿运动定律（每一个作用力都有一个大小相等、方向相反的反作用力）引起的，它会导致连接到开关的输入引脚上的电压发生物理弹跳，如图 3-1 所示。

![../images/497005_1_En_3_Chapter/497005_1_En_3_Fig1_HTML.jpg](img/497005_1_En_3_Fig1_HTML.jpg)

图 3-1

来自任何输入引脚上开关的弹跳电压

黑线是开关闭合时的理想电压响应。红线是实际电压响应。该图仅用于展示当您闭合开关时，开关两端的电压会发生什么变化。

微控制器响应的逻辑电平具有以下电压范围：

*   逻辑 0：输入电压为 0V 至 0.8V。
*   逻辑 1：输入电压为 2V 至 5V。
*   逻辑 0：输出电压为 0V 至 0.4V。
*   逻辑 1：输出电压为 2.7V 至 5V。

因此，在这段弹跳时间内，微控制器实际上会认为输入端的逻辑电平多次变为逻辑 1。然而，程序员期望逻辑电平只变为一次逻辑 1，因为他们只按了一次按钮。

工程师们有几种方法可以尝试解决这个问题。一些开关内部装有弹簧，试图防止这种弹跳动作。其他系统使用去抖电路，这些电路可以由两个交叉连接或交叉耦合的与非门（NAND）或或非门（NOR）构成来解决这个问题。但是，你是一名程序员，你实际上会使用一种软件方法，即添加一些程序指令来克服这个问题。

这种方法背后的原理是识别出有人按下了开关，因为输入引脚会变为逻辑 1。然后，PIC 会等待一小段时间，再次检查输入引脚，确认它是否真的变为逻辑 1，然后再对该动作做出响应。这一小段等待时间是为了让弹跳动作平息下来，如图 3-1 所示，从而确保 PIC 不会看到逻辑在 0 和 1 之间多次弹跳。让弹跳动作平息下来的一个合理时间大约是 13 毫秒。这就是你的程序将要做的。每次来自开关的输入变为高电平时，程序会等待大约 13 毫秒，然后检查输入是否真的处于逻辑 1 状态，之后再做出相应处理。通过这种方式，程序会认为输入只变为高电平一次，而不是像图 3-1 所示的那样，认为它变高了三四次。

请注意，这个去抖子程序可以用来克服开关上的噪声。开关上的噪声是指输入引脚拾取到一个电压尖峰，使微控制器误以为输入引脚已变为逻辑 1。然而，实际上输入引脚并未变为高电平。

第 27、28、29 和 30 行创建了一个 13 毫秒的延迟。这是因为你让 PIC 什么都不做，直到 TMR0 特殊功能寄存器（SFR）中的值达到 101；参见第 29 行。由于 TMR0 计数 1 需要 128 微秒，因此需要 101 X 128 微秒 = 12.928 毫秒。

第 31 行只是程序清单的一种分隔方式。

```
第 32 行:  unsigned char displaynumber [10] =
```

这设置了一个包含 10 个存储单元的数组，并将第 33 行到第 44 行之间列出的数据加载到每个存储单元中。因此，该数组存储了用于在七段数码管上显示数值 0 到 9 的二进制数。



```
Line 45: void main ()
```

这是 C 程序的主循环，所有 C 程序都必须包含它。第 46 行是这个循环的左花括号。

```
Line 47: initialise ();
```

这会调用子程序 `initialise`，该子程序写在头文件 `PICSetup.h` 中。这是一个按你的需求设置 PIC 的子程序。你可以在第 48、49 和 50 行更改 PORTA、PORTD 和 PORTE 的使用方式。

程序的第一部分允许用户在七段数码管上设置当前时间。这就是第 51 行的内容：

```
Line 51:  // 设置分钟
```

我使用注释在 IDE 中分割程序列表。你不必这样做，但我认为这很有用。

```
Line 52: minunitsset:
```

这是我创建的一个标签，因为我将使用 `goto` 指令，该指令需要一个跳转目标标签。请注意，标签不必单独占一行。下面的指令本可以写在第 52 行，但放在标签之后：

```
Line 53: PORTA = displaynumber [minUnits];
```

这会将数组 `displaynumber []` 中存储的数据副本加载到 PORTA 的 8 个位上。数组中实际的内存位置（其 8 位数据被复制到 PORTA）由变量 `minUnits` 控制。在第 24 行，这个变量以及其他三个变量被创建并初始化为 0。因此，这会将存储在数组 `displaynumber` 的第一个位置（即位置 0）的数据加载到 PORTA 的 8 个位上。

你可以用 `PORTA = displaynumber [0];` 替换这条指令，因为当前变量 `minUnits` 中存储的值为 0。然而，使用像 `minUnits` 这样的变量可以更方便地递增该值，因此效率更高。

如果你查看第 32 到 44 行创建的数组，你会看到存储在该数组第一个位置的数据是名为“zero”的 8 位数据。

第 9 行将这 8 位数据定义为 `0b01000000`。这是在第一个七段数码管上显示数字 0 所需的 8 位数据。这是分钟显示的个位。因此，在这个例子中，你让连接到 PORTA 的数码管显示数字 0。

```
Line 54: if (incButton) debounce ();
```

这询问：`incButton` 是否被按下？如果被按下，则调用 `debounce` 子程序，等待按键抖动平息。

如果 `incButton` 未被按下，微控制器将执行第 55 行的下一条指令。由于 `incButton` 未被按下，微控制器将跳转到第 61 行，询问 `decbutton` 是否被按下。如果 `decbutton` 未被按下，微控制器将跳转到第 69 行，询问 `setbutton` 是否被按下。如果 `setbutton` 未被按下，微控制器将跳转到第 71 行，在那里它将被强制跳转到第 52 行的标签 `minunitsset`。

这段描述虽然冗长，但希望能向你展示如何使用 `if` 语句来控制微控制器的行为。

```
Line 55: if (incButton)
```

这里你再次询问：`incButton` 是否被按下？不同之处在于，此时开关的抖动已经平息。如果它被按下，那么 PIC 必须执行下一个左花括号和右花括号之间列出的指令。因此，这两行代码处理输入开关的抖动。

第 56 行是 `if` 语句的左花括号。

```
Line 57:  minUnits ++;
```

这将变量 `minUnits` 中的值递增。这是为第 59 行的指令准备 `minUnits` 的值；不过，现在 `minUnits` 的值是 1，而不是 0。

```
Line 58: while (incButton);
```

这使 PIC 在连接到 `incButton` 的输入逻辑为 1 时不做任何操作。这是为了确保 PIC 等待用户松开 `incButton`。实际上，在这里再次调用 `debounce` 子程序会很有用，因为开关从高电平切换到低电平时也会像从低电平切换到高电平时一样产生抖动。然而，切换到逻辑 0 的过程不如切换到逻辑 1 的过程重要。在某些程序中，它可能同样重要，因此在这些情况下你也应该考虑开关抖动。

```
Line 59: PORTA = displaynumber [minUnits];
```

这是对第 53 行指令的重复，但这次 `minUnits` 的值已经递增（在此例中为 1），因此存储在数组第二个内存位置的数据被复制到 PORTA。这意味着第一个七段数码管上显示的是数字 1。这就是为什么你在第 53 行没有写 `PORTA = displaynumber[0]` 这条指令。

```
Line 60: }
```

这是 `if` 语句的右花括号。

```
Line 64: if (minUnits > 0) minUnits --;
```

这是为了确保 PIC 仅在变量 `minUnits` 的当前值大于 0 时才递减它。这是一个单行的 `if` 测试，因此你不需要左花括号和右花括号。

```
Line 65: else minUnits = 0;
```

这说明了如果第 64 行的测试结果为假（即 `minUnits` 不大于 0）时微控制器必须执行的操作。这可以防止程序使 `minUnits` 变为负数。请注意，如果微控制器执行了第 64 行的指令，它将跳过第 65 行的这条指令。在 C 语言中，`if` 和 `else` 是关联在一起的。只有当之前的 `if` 测试结果为假时，微控制器才会执行带有 `else` 语句的指令。

```
Line 66: while (decButton);
```

这确保微控制器等待递减按钮被释放，并且该输入的逻辑电平恢复到逻辑 0。

```
Line 67: PORTA = displaynumber [minUnits];
```

现在，微控制器将数组 `displaynumber` 中的当前值加载到连接到 PORTA 的七段数码管（即分钟的个位）上。

第 68 行是 `if` 循环的右花括号。

```
Line 69: if (setButton) debounce ();
```

这检查 `setButton` 是否被按下。如果被按下，程序调用 `debounce` 子程序。

```
Line 70: if (setButton) goto mintensset;
```

这询问 `setButton` 是否真的被按下。如果被按下，它告诉 PIC 跳转到第 73 行的标签 `mintensset`。

```
Line 71: goto  minunitsset;
```

这是当 `setButton` 未被按下时 PIC 应该去的地方。它返回到第 52 行，在那里程序询问 `incButton` 是否被按下。

通过这种方式，PIC 将持续更改七段数码管的 `minUnits`，直到 `setButton` 被按下。

```
Line 72: //***********
```

这只是为了在 IDE 中分割程序列表。

```
Line 73: mintensset: while(setButton);
```

这是当 `setButton` 被按下且用户已完成设置 `minUnits` 时，PIC 必须跳转到的标签。注意冒号的使用。这告诉编译器这是一个标签，并且在程序下载到 PIC 时，它必须在 PIC 的程序存储器中为其分配一个位置。`while(setButton);` 用于确保微控制器在执行其他任何操作之前，等待 `setButton` 输入的逻辑电平恢复到逻辑 0。如果不这样做，微控制器可能会在设置输入处看到逻辑 1，从而跳过部分或全部后续步骤。

```
Line 74: PORTB = displaynumber [minTens];
```

这将 `displaynumber` 数组中由变量 `minTens` 的值标识的当前数字加载到第二个七段数码管上。初始时，这个数字将是 0。



第 75 至 95 行允许用户递增和递减`minTens`变量中的值，从而设置连接到 PORTB 的七段数码管上分钟的十位数值。

第 96 至 141 行执行类似操作，但针对的是小时个位和分钟的七段数码管。

```
Line 142: //*************
```

这定义了在七段数码管上设置正确时间的结束位置。

```
Line 143: clock: while (1)
```

这是第 140 行中`goto`语句的标签。当用户完成时钟正确时间的设置后，PIC 会跳转到此标签。`while (1)`建立了一个无限循环，确保程序不会再次执行设置时钟的指令。

```
Line 144: {
```

这只是无限循环的左花括号。

```
Line 145      for (m = 0; m <60; m++)
Line 146           {
Line 147                for (n = 0; n <29; n++)
Line 148                    {
Line 149                          TMR0 = 0;
Line 150                         while (TMR0 < 255);
Line 151                    }
Line 152          }
```

第 145 至 152 行创建了一分钟的延时。这使用了两个嵌套的`for do`循环。第 149 和 150 行创建了 33ms 的延时（即 256 x 128μs = 32.77ms）。然后第 147 行设置了内部的`for do`循环，使 PIC 执行这个 32ms 延时 29 次，从而产生一秒的延时。第 145 行设置了外部的`for do`循环，使 PIC 将这一秒的延时再执行 60 次。这大致产生了一分钟的延时。该延时无法做到极其精确，因为你无法精确计算出 PIC 执行循环中其余指令所需的时间。要实现非常精确的唯一方法是实际计时，测量计数分钟所需的时间，然后调整`for do`循环中的数值，直到数码管显示精确的一分钟变化。不过，我使用这里的代码以一秒为间隔控制一盏灯的开关。然后我用示波器实际测量了输出，看起来确实非常精确。

```
Line 153: minUnits ++;
```

在 PIC 等待一分钟延时后，它会递增存储在变量`minUnits`中的值。

```
Line 154: if (minUnits == 10)
```

这检查存储在`minUnits`中的值是否已达到 10。如果是，PIC 必须执行第 156 和 157 行的指令。在这里，PIC 会将`minUnits`重置为零，并将存储在变量`minTens`中的值加一。

```
Line 158: if (minTens == 6)
```

由于`minTens`已在第 157 行递增，程序现在必须检查`minTens`中的值是否已达到 6。如果是，则程序必须将`minTens`重置为 0；这由第 160 行完成。程序还必须将`hoursUnits`加一；这由第 161 行完成。

然而，递增`hoursUnits`变量最终会影响`hoursTens`变量。`hoursUnits`变量递增影响`hoursTens`变量的值取决于`hoursTens`变量的当前值。这是因为小时显示遵循如下序列：

00, 01, 02, 03, 04, 05, 06, 07, 08, 09, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23。

然后，当小时和分钟的完整显示达到 23:59 时，分钟的下一次递增会使显示回到 00:00。

这表明`hoursUnits`变量可以计数到 9 的情况有两种，分别是：

*   首先，当`hoursTens`变量为 0 时
*   其次，当`hoursTens`变量为 1 时

请注意，当`hoursTens`变量为 2 时，`hourUnits`变量只能按如下方式计数：

0, 1, 2, 3。

在下一次递增时，即当`hourUnits`变量试图从 3 变为 4 时，`hourUnits`和`hourTens`变量都回到 0。分钟变量也是如此。

这一操作在第 162 至 178 行中实现。

```
Line 162          if (hourTens < 2)
Line 163               {
Line 164                    if (hourUnits == 10)
Line 165                         {
Line 166                              hourUnits = 0;
Line 167                              hourTens ++;
Line 178                         }
Line 169                         }
Line 170                    else if (hourTens == 2)
Line 171                         {
Line 172                              if (hourUnits == 4)
Line 173                                   {
Line 174                                   hourUnits = 0;
Line 175                                   hourTens =0;
Line 176                                   }
Line 177                         }
Line 178               }
```

我希望你从前面的分析中已经学到足够的知识，能够理解嵌套的`if`语句如何执行所需的操作。

```
Line 179: }
```

这是第 158 行`if`语句的右花括号。

第 180、181、182 和 183 行强制四个输出端口上的七段数码管显示各自变量中的当前值。

第 184 和 185 行是程序的右花括号。

我希望这个分析能在一定程度上解释这个程序的工作原理。该项目的完整电路和仿真如图 3-2 所示。

![../images/497005_1_En_3_Chapter/497005_1_En_3_Fig2_HTML.png](img/497005_1_En_3_Fig2_HTML.png)

图 3-2

七段数码管 24 小时时钟的仿真

请注意使用了输入和输出节点，以避免仿真中线路过多而显得杂乱。同时注意所有输出端都串联了 220Ω电阻。这是为了限制流向七段数码管中每个 LED 的电流。

## 带 LCD 显示屏的 24 小时时钟

上一个项目使用七段数码管显示当前时间。虽然七段数码管不算太贵，但它们能显示的内容有限。使用一个简单的 16 字符两行 LCD 可以实现更有趣的显示。LCD 种类繁多，但这种非常流行，它可以用来显示文本和数字。

以下部分将详细介绍如何对该 LCD 进行编程以显示 24 小时时钟。我总喜欢在我的书中对程序进行全面分析，但关于 LCD 如何工作（即如何向 LCD 发送指令和数据，以及如何将其设置为 4 位或 8 位运行模式）的完整描述，请参阅我的第一本关于 PIC18F4525 的书《PIC 微控制器 C 语言编程》。因此，我将把分析重点放在指令如何控制时钟的设置和运行上。

24 小时时钟的程序清单如清单 3-2 所示。


```c
1\. /* 这是一个使用 PIC 18F4525 控制 LCD 的基本程序
2\. 由 H H Ward 编写，日期为 31/01/15
3\. 于 03/01/19 扩展，增加了星期显示功能 */
4\. #include 
5\. #include 
6\. #include 
7\. // 一些定义
8\. #define firstbyte     0b00110011
9\. #define secondbyte    0b00110011
10\. #define fourBitOp      0b00110010
11\. #define twoLines      0b00101100
12\. #define incPosition   0b00000110
13\. #define cursorNoBlink  0b00001100
14\. #define clearScreen     0b00000001
15\. #define returnHome      0b00000010
16\. #define lineTwo         0b11000000
17\. #define doBlink         0b00001111
18\. #define shiftLeft       0b00010000
19\. #define shiftRight      0b00010100
20\. #define shdisright      0b00011100
21\. #define lcdPort         PORTB
22\. #define eBit            PORTBbits.RB5
23\. #define incbutton       PORTAbits.RA0
24\. #define decbutton       PORTAbits.RA1
25\. #define setbutton       PORTAbits.RA2
26\. #define Mon             lcdData = 0x4D; lcdOut ();      lcdData = 0x6F; lcdOut (); lcdData = 0x6E; lcdOut ();
27\. #define Tue             lcdData = 0x54; lcdOut ();      lcdData = 0x75; lcdOut (); lcdData = 0x65; lcdOut ();
28\. #define Wed             lcdData = 0x57; lcdOut ();     lcdData = 0x65; lcdOut (); lcdData = 0x64; lcdOut ();
29\. #define Thur            lcdData = 0x54; lcdOut ();     lcdData = 0x68; lcdOut (); lcdData = 0x72; lcdOut ();
30\. #define Fri             lcdData = 0x46; lcdOut ();     lcdData = 0x72; lcdOut (); lcdData = 0x69; lcdOut ();
31\. #define Sat             lcdData = 0x53; lcdOut ();      lcdData = 0x61; lcdOut (); lcdData = 0x74; lcdOut ();
32\. #define Sun             lcdData = 0x53; lcdOut ();      lcdData = 0x75; lcdOut (); lcdData = 0x6E; lcdOut ();
33\. // 一些变量
34\. unsigned char n, lcdData, lcdTempData, rsLine, daynumber = 1, setbutcounts = 0;
35\. char str[80];
36\. char lcdInitialise [8] =
37\. {
38\. firstbyte,
39\. secondbyte,
40\. fourBitOp,
41\. twoLines,
42\. incPosition,
43\. cursorNoBlink,
44\. clearScreen,
45\. returnHome,
46\. };
47\. // 子程序
48\. void sendData ()
49\. {
50\. lcdTempData = (lcdTempData >4);
51\. lcdData = lcdTempData & 0x0F;
52\. lcdData = lcdData | rsLine;
53\. lcdPort = lcdData;
54\. eBit = 1;
55\. eBit = 0;
56\. TMR0 = 0; while (TMR0 < 20);
57\. }
58\. void lcdOut ()
59\. {
60\. lcdTempData = lcdData;
61\. sendData ();
62\. sendData ();
63\. }
64\. void setUpTheLCD ()
65\. {
66\. TMR0 = 0; while (TMR0 <255);
67\. n = 0;
68\. rsLine = 0X00;
69\. while (n < 8)
70\. {
71\. lcdData = lcdInitialise [n];
72\. lcdOut () ;
73\. n ++;
74\. }
75\. rsLine = 0x10;
76\. }
77\. void line2 ()
78\. {
79\. rsLine = 0X00;
80\. lcdData = lineTwo;
81\. lcdOut ();
82\. rsLine = 0x10;
83\. }
84\. void clearTheScreen ()
85\. {
86\. rsLine = 0X00;
87\. lcdData = clearScreen;
88\. lcdOut ();
89\. //lcdData = returnHome;
90\. //lcdOut ();
91\. rsLine = 0x10;
92\. }
93\. void sendcursorhome ()
94\. {
95\. rsLine = 0X00;
96\. //lcdData = clearScreen;
97\. //lcdOut ();
98\. lcdData = returnHome;
99\. lcdOut ();
100\. rsLine = 0x10;
101\. }
102\. void shiftcurleft (unsigned char l)
103\. {
104\. for (n = 0; n < l; n ++)
105\. {
106\. rsLine = 0X00;
107\. lcdData = shiftLeft;
108\. lcdOut ();
109\. rsLine = 0x10;
110\. }
111\. }
112\. void shiftcurright (unsigned char r)
113\. {
114\. for (n = 0; n < r; n ++)
115\. {
116\. rsLine = 0X00;
117\. lcdData = shdisright;
118\. lcdOut ();
119\. rsLine = 0x10;
120\. }
121\. }
122\. unsigned char n, secunits = 0X30, sectens = 0X30, minunits = 0X30, mintens = 0X30, hourunits = 0X30, hourtens = 0X30;
123\. void writeString (const char *words)
124\. {
125\. while (*words)
126\. {
127\. lcdData = *words;
128\. lcdOut ();
129\. *words ++;
130\. }
131\. }
132\. void debounce ()
133\. {
134\. TMR0 = 0;
135\. while (TMR0 < 101);
136\. }
137\. // 主程序
138\. void main ()
139\. {
140\. initialise ();
141\. setUpTheLCD ();
142\. clearTheScreen ();
143\. while (1)
144\. {
145\. writeString ("设置星期");
146\. line2 ();
147\. while (!setbutton)
148\. {
149\. if (incbutton) debounce ();
150\. if (incbutton) daynumber ++;
151\. while (incbutton);
152\. if (decbutton) debounce ();
153\. if (decbutton) daynumber --;
154\. while (decbutton);
155\. if (daynumber == 1)
156\. {
157\. Mon;
158\. line2 ();
159\. }
160\. if (daynumber == 2)
161\. {
162\. Tue;
163\. line2 ();
164\. }
165\. if (daynumber == 3)
166\. {
167\. Wed;
168\. line2 ();
169\. }
170\. if (daynumber == 4)
171\. {
172\. Thur;
173\. line2 ();
174\. }
175\. if (daynumber == 5)
176\. {
177\. Fri;
178\. line2 ();
179\. }
180\. if (daynumber == 6)
181\. {
182\. Sat;
183\. line2 ();
184\. }
185\. if (daynumber == 7)
186\. {
187\. Sun;
188\. line2 ();
189\. }
190\. if (daynumber == 8) daynumber = 1;
191\. if (daynumber == 0) daynumber = 1;
192\. }
193\. debounce ();
194\. while (setbutton);
195\. clearTheScreen ();
196\. writeString ("设置时钟");
197\. while (!setbutton)
198\. {
199\. line2 ();
200\. writeString ("小时");
201\. lcdData = 0x3A;
202\. lcdOut ();
203\. lcdData = hourtens;
204\. lcdOut ();
205\. lcdData = hourunits;
206\. lcdOut ();
207\. shiftcurleft (1);
208\. if (incbutton) debounce ();
209\. if (incbutton) hourunits ++;
210\. while (incbutton);
211\. if(hourunits == 0X3A)
212\. {
213\. hourunits = 0X30;
214\. hourtens ++;
215\. }
216\. if (hourtens == 0X32 & hourunits == 0X34 )
217\. {
218\. hourtens = 0x30;
219\. hourunits = 0x30;
220\. }
221\. if (decbutton) debounce ();
222\. if (decbutton)
223\. {
224\. if (hourunits == 0x30)
225\. {
226\. hourunits = 0x39;
227\. hourtens --;
228\. }
229\. else hourunits --;
230\. }
231\. while (decbutton);
232\. if (setbutton) debounce ();
233\. if (setbutton) goto minset;
234\. }
235\. minset:   line2 ();
236\. writeString ("分钟");
237\. lcdData = 0x3A;
238\. lcdOut ();
239\. for (n = 0; n < 15; n ++)
240\. {
241\. TMR0 = 0;
242\. while (TMR0 < 255);
243\. }
244\. setmins:  lcdData = mintens;
245\. lcdOut ();
246\. lcdData = minunits;
247\. lcdOut ();
248\. shiftcurleft (2);
249\. if (incbutton) debounce ();
250\. if (incbutton) minunits ++;
251\. while (incbutton)
252\. ;
253\. if(minunits == 0X3A)
254\. {
255\. minunits = 0X30;
256\. mintens ++;
257\. }
258\. if (decbutton) debounce ();
259\. if (decbutton)
260\. {
261\. if (minunits == 0x30)
262\. {
263\. minunits = 0x39 ;
264\. mintens --;
265\. }
266\. else minunits --;
267\. }
268\. while (decbutton);
269\. if (!setbutton) goto setmins;
270\. clearTheScreen ();
271\. writeString ("当前时间/星期为");
272\. lcdData = 0xA0;
273\. lcdOut ();
274\. while (1)
275\. {
276\. if (daynumber == 1)
277\. {
278\. Mon;
279\. line2 ();
280\. }
281\. if (daynumber == 2)
282\. {
283\. Tue;
284\. line2 ();
285\. }
286\. if (daynumber == 3)
287\. {
288\. Wed ;
289\. line2 ();
290\. }
291\. if (daynumber == 4)
292\. {
293\. Thur;
294\. line2 ();
295\. }
296\. if (daynumber == 5)
297\. {
298\. Fri;
299\. line2 ();
300\. }
301\. if (daynumber == 6)
302\. {
303\. Sat;
304\. line2 ();
305\. }
306\. if (daynumber == 7)
307\. {
308\. Sun;
309\. line2 ();
310\. }
311\. for (n = 0; n < 29; n ++)
312\. {
313\. TMR0 = 0;
314\. while (TMR0 < 255);
315\. }
316\. secunits ++;
317\. if (secunits == 0X3A)
318\. {
319\. secunits = 0X30;
320\. sectens ++;
321\. if ( sectens == 0X36)
322\. {
323\. sectens = 0X30;
324\. minunits ++;
325\. if (minunits == 0X3A)
326\. {
327\. minunits = 0X30;
328\. mintens ++;
329\. if (mintens == 0X36)
330\. {
331\. mintens = 0X30;
332\. hourunits ++;
333\. if(hourunits == 0X3A)
334\. {
335\. hourunits = 0X30;
336\. hourtens ++ ;
337\. }
338\. }
339\. }
340\. }
341\. if (hourtens == 0X32 & hourunits == 0X34 )
342\. {
343\. hourtens = 0x30;
344\. hourunits= 0x30;
345\. daynumber ++;
346\. if (daynumber == 8) daynumber = 1;
347\. }
348\. }
349\. line2 ();
350\. lcdData = hourtens;
351\. lcdOut ();
352\. lcdData = hourunits;
353\. lcdOut ();
354\. lcdData = 0x3A;
355\. lcdOut ();
356\. lcdData = mintens;
357\. lcdOut ();
358\. lcdData = minunits;
359\. lcdOut ();
360\. lcdData = 0x3A;
361\. lcdOut ();
362\. lcdData = sectens ;
363\. lcdOut ();
364\. lcdData = secunits;
365\. lcdOut ();
366\. lcdData = 0xA0;
367\. lcdOut ();
368\. }
369\. }
370\. }
清单 3-2
LCD 上 24 小时制时钟的完整程序
```


第 7 至 121 行可以移除，用于为 PORTB 上的 4 位 LCD 创建头文件。但第 23 至 32 行必须排除，因为它们定义了三个按钮连接的输入以及星期几的宏。这意味着可以使用以下指令创建一个名为`4bitLCDPortb.h`的头文件，该文件可以设为全局，以便在所有使用相同类型 LCD（连接至 PORTB）的项目中使用。请注意，它必须用于 4 位操作，且 RS 引脚连接至 RB4，E 引脚连接至 RB5。

该头文件如清单 3-3 所示。

```
1\. /*这是一个用于设置 LCD 的头文件
2\. 它将仅使用 4 位，并连接至 PORTB
3\. RS 引脚连接至 RB4
4\. E 引脚连接至 RB5
5\. 由 H. H. Ward 编写，日期为 2019 年 1 月 2 日*/
6\. //一些定义
7\. #define firstbyte      0b00110011
8\. #define secondbyte     0b00110011
9\. #define fourBitOp     0b00110010
10\. #define twoLines       0b00101100
11\. #define incPosition    0b00000110
12\. #define cursorNoBlink  0b00001100
13\. #define clearScreen     0b00000001
14\. #define returnHome      0b00000010
15\. #define lineTwo         0b11000000
16\. #define doBlink         0b00001111
17\. #define shiftLeft       0b00010000
18\. #define shiftRight      0b00010100
19\. #define shdisright      0b00011100
20\. #define lcdPort         PORTB
21\. #define eBit            PORTBbits.RB5
22\. #define RSpin           PORTBbits.RB4
23\. //一些变量
24\. unsigned char n, lcdData, lcdTempData, rsLine;
25\. char str[80];
26\. char lcdInitialise [8] =
27\. {
28\. firstbyte,
29\. secondbyte,
30\. fourBitOp,
31\. twoLines,
32\. incPosition,
33\. cursorNoBlink,
34\. clearScreen,
35\. returnHome,
36\. };
37\. //一些子程序
38\. void sendData ()
39\. {
40\. lcdTempData = (lcdTempData >4);
41\. lcdData = lcdTempData & 0x0F;
42\. lcdData = lcdData | rsLine;
43\. lcdPort = lcdData;
44\. eBit = 1;
45\. eBit = 0;
46\. TMR0 = 0; while (TMR0 < 20);
47\. }
48\. void lcdOut ()
49\. {
50\. lcdTempData = lcdData;
51\. sendData ();
52\. sendData ();
53\. }
54\. void setUpTheLCD ()
55\. {
56\. TMR0 = 0; while (TMR0 <255);
57\. n = 0;
58\. rsLine = 0X00;
59\. while (n < 8)
60\. {
61\. lcdData = lcdInitialise [n];
62\. lcdOut ();
63\. n ++;
64\. }
65\. rsLine = 0x10;
66\. }
67\. void line2 ()
68\. {
69\. rsLine = 0X00;
70\. lcdData = lineTwo;
71\. lcdOut ();
72\. rsLine = 0x10;
73\. }
74\. void clearTheScreen ()
75\. {
76\. rsLine = 0X00;
77\. lcdData = clearScreen;
78\. lcdOut ();
79\. rsLine = 0x10;
80\. }
81\. void sendcursorhome ()
82\. {
83\. rsLine = 0X00;
84\. lcdData = returnHome;
85\. lcdOut ();
86\. rsLine = 0x10;
87\. }
88\. void shiftcurleft ( unsigned char l)
89\. {
90\. for (n = 0; n < l; n ++)
91\. {
92\. rsLine = 0X00;
93\. lcdData = shiftLeft;
94\. lcdOut () ;
95\. rsLine = 0x10;
96\. }
97\. }
98\. void shiftcurright (unsigned char r)
99\. {
100\. for (n = 0; n < r; n ++)
101\. {
102\. rsLine = 0X00;
103\. lcdData = shdisright;
104\. lcdOut ();
105\. rsLine = 0x10;
106\. }
107\. }
清单 3-3
LCD 头文件
```

### LCD 头文件分析

可以发送到 LCD 的信息有两种类型：

*   所有可在 LCD 上显示的字符的 ASCII（美国信息交换标准码）代码；称之为数据。
*   设置 LCD 显示的指令。

第 6 至 19 行创建了一些有意义的短语，用于表示控制 LCD 的相应指令的 8 位二进制数。例如，用于将光标发送到显示屏第二行起始位置的指令的 8 位二进制数是 0b11000000。

这在程序清单的第 15 行被定义为`lineTwo`。请注意开头的 0b 表示这是一个二进制数。

```
第 20 行：#define  lcdPort PORTB
```

这表明 LCD 连接到了 PORTB。其工作方式是，每当编译器在程序中看到`lcdPort`时，它就知道将其解读为 PORTB。

创建这些定义的一个优点是，可以轻松适应将 LCD 物理连接到另一个端口（如 PORTD）的情况。你只需在此定义处修改程序即可（例如 `#define lcdPort PORTD`）。

```
第 21 行：eBit PORTBbits.RB5
```

这对短语`eBit`做了同样的事情。在程序中写入`eBit`的地方，编译器就知道你指的是 PORTB 的第 5 位。

`eBit`是 LCD 上的一个引脚，每次向 LCD 发送信息（无论是要显示的数据还是一条指令）时，都必须先将其置高再置低，中间不能有延迟。这是为了让 LCD 内部的固件知道有新信息发送到了 LCD，并且它应该处理这些新信息。

```
第 22 行：#define RSpin PORTBbits.RB4
```

这对`RSpin`做了同样的事情。LCD 内部的固件使用此引脚上的逻辑电平来区分新信息是指令还是数据。如果此`RSpin`被设置为逻辑 0，则新信息是指令。如果`RSpin`被设置为逻辑 1，则新信息只是要在 LCD 上显示的数据。

```
第 23 行：// 一些变量
```

这只是分割清单的一种有用方式。

```
第 24 行：unsigned char n, lcdData, lcdTempData, rsLine,.
```

这里你正在设置一些内存位置，并为它们赋予有用的名称。它们是由类型`char`定义的 8 位内存位置，并且所有 8 位都用于表示其值，如术语`unsigned`所定义。这意味着它们可以保存 0 到 255 之间的值。

你使用术语`unsigned`，因为所有基于微处理器的系统都使用有符号数表示法。这是一种方法，通过它你使用 MSB（最高有效位），在此例中为第 7 位，来表示数字是正数还是负数。对于正数，MSB 将是逻辑 0；对于负数，MSB 将是逻辑 1。如果你使用有符号数表示法，意味着 MSB 不能用于构成存储在变量中的值。这意味着一个`signed char`（通常简称为`char`）可以保存-127 到+127 之间的值，而不能达到 255。因此，如果你希望能够存储高达 255 的值，你必须使用`unsigned char`，就像你在这里所做的那样。

```
第 25 行：char str[80];
```

这里你正在创建一个具有 80 个内存位置的数组。这将与`writeString`子程序一起使用。

```
第 26 行：char lcdInitialise [8] =
```

这将创建第二个具有 8 个内存位置的数组。但是，你使用了`=`号，因为接下来的几行将说明每个内存位置中存储的内容。此数组用于设置 LCD（即，它由`setUpTheLCD`子程序使用）。

```
第 27 行：{
```

这是此程序指令用于填充数组的范围的左花括号。

```
第 28 行：firstbyte,
```

这是 8 位数字 0b00110011 的短语。它是必须发送到 LCD 的第一条指令。

```
第 29 行：secondbyte,
```

这是`firstbyte`的重复，接下来必须发送到 LCD。

```
第 30 行：fourBitOp,
```



该短语代表二进制数 0b00110010。它用于将 LCD 设置为 4 位模式，而非 8 位模式。这意味着信息将以两个 4 位块的形式发送到 LCD。4 位通常被称为一个半字节（nibble）。

```
第 31 行: twoLines,
```

该短语代表二进制数 `0b00101100`。它将 LCD 设置为使用两行字符。

```
第 32 行: incPosition,
```

该短语代表二进制数 0b00000110。它将 LCD 设置为在每个字符发送到 LCD 后，递增光标位置（即向右移动一位）。

```
第 33 行: cursorNoBlink,
```

该短语代表二进制数 0b00001100。它将 LCD 设置为不将光标显示为闪烁的黑色矩形。

```
第 34 行: clearScreen,
```

该短语代表二进制数 0b00000001。它确保清除屏幕上的所有字符。

```
第 35 行: returnHome,
```

该短语代表二进制数 0b00000010。它确保光标被发送到 LCD 上第一行的起始位置。

```
第 36 行: };
```

这是该数组的结束括号。注意括号后面有一个分号。这是因为这是一条指令。还要注意花括号内的短语后面都有一个逗号。这是因为它们构成一个列表，而不是单独的指令。

```
第 37 行: // 一些子程序
```

这仅仅是为了分割代码清单。

```
第 38 行: void sendData ()
```

这是一个子程序，用于向 LCD 发送信息，无论是数据还是指令。

```
第 39 行: {
```

该子程序的左花括号。

```
第 40 行: lcdTempData = (lcdTempData >4);
```

要理解这条指令，你需要知道 8 位被称为一个字节（byte）。此外，这 8 位可以分成两个 4 位部分，每个部分被称为一个半字节（nibble）。前 4 位（即半字节）是位 0、1、2 和 3，它们被称为低半字节，另外四位被称为高半字节。这条指令的作用是交换存储在变量 `lcdTempData` 中的两个半字节。这是因为你正在以 4 位模式使用 LCD，并且希望先发送高半字节。然而，连接到 LCD 数据输入线的是 PORTB 的位 0、1、2 和 3，即低半字节。

这意味着你想要发送到 LCD 的 8 位信息必须以两个半字节的形式发送。必须先发送高半字节，然后发送低半字节。在这条指令中，你将高半字节移到位 0、1、2 和 3，准备首先将其发送到 LCD。请注意，低半字节将移动到第 4、5、6 和 7 位。

```
第 41 行: lcdData = lcdTempData & 0x0F;
```

这条指令对 `lcdTempData` 中的数据与数字 0X0F 执行按位逻辑与运算。0X0F 的二进制形式是 00001111。如果进行与运算的两个位都是逻辑 1，则逻辑与的结果为逻辑 1。例如，如果 `lcdTempData` 中的 8 位是 11001010，那么该指令将执行以下操作：

![../images/497005_1_En_3_Chapter/497005_1_En_3_Figa_HTML.jpg](img/497005_1_En_3_Figa_HTML.jpg)

这是因为在两个二进制数中，只有位 1 和位 3 是逻辑 1。

这条指令的作用是确保只将 `lcdTempData` 的前四位复制到 `lcdData` 中；`lcdData` 中的高半字节将全部为逻辑 0。这使得变量 `lcdData` 准备好发送到 LCD。

这种类型的操作称为位掩码，因为你可以“屏蔽掉”你不关心的位。

```
第 42 行:  lcdData = lcdData | rsLine;
```

这是一条非常复杂的指令。为了解释它是如何实现其目的的，让我们考虑这样一种情况：变量 `lcdData` 中的数据是上一条指令中详述的结果。换句话说，`lcdData` 中的数据是

```

```

前四位，即 1010，是将要发送到 LCD 数据引脚的信息。然而，`lcdData` 中 8 位的第 4 位也将通过 PORTB 发送到 LCD 的 RS 引脚。这将在第 43 行完成。

请记住，你在第 22 行将 `RSpin` 定义为 PORTBbits.RB4。该引脚上的逻辑电平用于告诉 LCD 这是什么类型的信息：指令还是数据。如果第 4 位上的逻辑是逻辑 0，则该信息将是控制 LCD 的指令。如果第 4 位上的逻辑是逻辑 1，则该信息将是显示在 LCD 屏幕上的数据。

这意味着你现在必须相应地修改变量 `lcdData` 的第 4 位（当前为逻辑 0）。实现此目的的方法是对 `lcdData` 的每一位与变量 `rsline` 中的 8 位执行逻辑或运算。然而，在执行按位或运算之前，你需要相应地更改 `rsline` 的第 4 位（即，如果信息是指令，则将其设为逻辑 0；如果信息只是数据，则将其设为逻辑 1）。变量 `rsline` 中的其余位将保持为逻辑 0。

通过这种方式，`rsline` 变量的第 4 位将用于告诉 LCD 当前发送到 LCD 的信息是指令还是数据。问题在于，连接到 LCD 的 RS 引脚的是 PORTB 的第 4 位，而不是变量 `rsline` 的第 4 位。因此，问题是如何让 PORTB 的第 4 位模拟变量 `rsline` 的第 4 位？

一种解决方案是对这两个位执行逻辑或运算。你应该知道，在第 41 行执行的逻辑与运算之后，`lcdData` 的第 4 位将始终为逻辑 0。如果你现在像在第 42 行那样，将 `lcdData` 的第 4 位与变量 `rsline` 的第 4 位执行逻辑或运算，那么 `lcdData` 的第 4 位将成为 `rsline` 第 4 位的副本。表 3-1 中所示的示例应该有助于解释这一点。

表 3-1

lcdData 和 rsline 第 4 位的逻辑或运算

| 示例 1 |
| --- |
| Bit4lcdDat | 0 |
| --- | --- |
| Bit4Rsline | 0 |
| **或运算结果** | **0** |
| 示例 2 |
| Bit4lcdDat | 0 |
| Bit4Rsline | 1 |
| **或运算结果** | **1** |

注意，逻辑或运算的结果就是变量 `lcdData` 的第 4 位。这应该表明，在第 42 行的逻辑或指令之后，`lcdData` 第 4 位的逻辑将是变量 `rsline` 第 4 位的副本。

通过这种方式，你可以通过预先设置变量 `rsline` 的第 4 位来设置 `lcdData` 的第 4 位。你将看到在第 58 行，你将变量 `rsline` 加载为 0X00。这将使第 4 位变为逻辑 0，准备向 LCD 发送指令。

请注意，C 语言中的符号 | 表示按位逻辑或运算。

```
第 43 行: lcdPort = lcdData;
```

这仅仅是将 `lcdData` 中的内容复制到 `lcdPort` 中。然而，`lcdPort` 就是 PORTB。LCD 连接到 PORTB，因此这条指令将信息发送到 LCD。这意味着正确的半字节将被发送到 LCD，并且 RS 引脚上也会有适当的逻辑电平。

```
第 44 行: eBit = 1;
```

这将 `eBit`（即 PORTB 的第 5 位）设置为逻辑 1。

```
第 45 行: eBit = 0;
```

这将 `eBit` 设置为逻辑 0。这意味着 LCD 上的 `eBit` 先变为高电平，然后变为低电平。这是为了告诉 LCD，其输入处的信息已更改，它应该处理该信息。

```
第 46 行: TMR0 = 0; while (TMR0 < 20);
```

这里有两条指令。第一条，`TMR0 = 0;`，只是将 TMR0 加载为值 0。TMR0 是一个寄存器，用于存储定时器 0 当前计数的值。这是为了确保你从 0 开始计数。第二条指令，`while (TMR0 < 20);`，使微控制器不做任何事情，直到 TMR0 寄存器中的值大于 20。这简单地创建了一个 20 x 128μs = 2.56ms 的延迟。

这是为了给 LCD 时间来处理刚刚发送给它的信息。

```
第 47 行: }
```

这是 `sendData` 子程序的右花括号。

```
第 48 行: void lcdOut ()
```

这是一个子程序，用于准备好要发送到 LCD 的信息，然后调用 `sendData` 子程序。

```
第 49 行: {
```

`lcdOut` 子程序的左花括号。



```
第 50 行：lcdTempData = lcdData;
```

此行将变量 `lcdData` 中的内容复制一份到变量 `lcdTempData` 中。这是为了在 `sendData` 子程序中交换其半字节做好准备。

请注意，如果一个子程序将要调用另一个子程序（即所谓的嵌套子程序），那么当前子程序将要使用的子程序必须在程序清单中列于当前子程序之前（即上方）。

```
第 51 行：sendData ();
```

此行首次调用子程序 `sendData`。它发送 `lcdTempData` 中的高半字节。请注意，这 8 个位将在第 40 行的该子程序中被交换。

```
第 52 行：sendData ();
```

此行第二次调用子程序 `sendData`。它发送 `lcdTempData` 中的低半字节。请注意，这 8 个位将在第 40 行的该子程序中被交换。

```
第 53 行：}
```

这是 `lcdOut` 子程序的结束花括号。

```
第 54 行：void setUpTheLCD ()
```

这是用于设置 LCD 的子程序。它将发送指令，按照你的使用需求配置 LCD。

```
第 55 行：{
```

这是 `setUpTheLCD` 子程序的左花括号。

```
第 56 行：TMR0 = 0; while (TMR0 <255);
```

这是两条指令，它们产生一个 32 毫秒的延时。在向 LCD 发送任何信息之前，等待这个最短时间非常重要，以便让 LCD 的内部电路稳定下来。

```
第 57 行：n = 0;
```

此行将值 0 加载到变量 `n` 中，为第 59 行的 `while` 循环做好准备。

```
第 58 行：rsline = 0X00;
```

此行将 0 加载到变量 `rsline` 中。这确保 `rsline` 的第 4 位为逻辑 0。这是为了让变量 `rsline` 为第 42 行描述的逻辑或运算做好准备。请注意，逻辑 0 表示发送到 LCD 的信息是一条指令。

```
第 59 行：while (n < 8)
```

这建立了一个 `while` 测试型循环。当 `n` 的值小于 8 时，测试结果为真。请记住你在第 57 行将值 0 加载到了 `n` 中。

当测试结果为真时，微控制器将执行下面花括号内的指令。

```
第 60 行：{
```

`while` 循环的左花括号。

```
第 61 行：lcdData = lcdInitialise [n];
```

此行将存储在由方括号内变量 `[n]` 标识的 `lcdInitialise` 数组位置中的数据加载到变量 `lcdData` 中。变量 `n` 的当前值为 0。这意味着数组第一个位置的内容将被复制到变量 `lcdData` 中。也就是说，`firstByte` 的数据将被加载到变量 `lcdData` 中。现在它已准备好发送到 LCD。

```
第 62 行：lcdOut ();
```

此行调用子程序 `lcdOut` 将信息发送到 LCD。

```
第 63 行：n ++;
```

此行递增存储在变量 `n` 中的值。这为微控制器在第 59 行执行 `while` 测试做好准备。

第 59 行到第 64 行用于发送存储在数组 `lcdInitialise` 中的前八条指令到 LCD。

```
第 64 行：}
```

这是第 59 行 `while` 循环的结束花括号。

```
第 65 行：rsline = 0X10;
```

此行将以下二进制数加载到变量 `rsline` 中：00010000。这确保最终将发送到 LCD 的 RS 引脚的第 4 位为逻辑 1。这是为了告诉 LCD，接下来要发送到 LCD 的信息是要显示的数据。

由于向 LCD 发送要显示的数据比发送指令更频繁，因此将变量 `rsline` 的第 4 位默认设置为逻辑 1 是合乎常理的。

```
第 66 行：}
```

这是第 48 行 `lcdOut` 子程序的结束花括号。

```
第 67 行：void line2 ()
```

这是一个子程序，它将向 LCD 发送指令，将光标移动到显示屏上第二行的起始位置。

```
第 68 行：{
```

这是该子程序的左花括号。

```
第 69 行：rsLine = 0X00;
```

这使得 `rsline` 的第 4 位为逻辑 0。这是因为程序接下来将向 LCD 发送一条指令。

```
第 70 行：lcdData = lineTwo;
```

此行将指令（让 LCD 将光标移动到 LCD 第二行的起始位置）加载到变量 `lcdData` 中，准备发送到 LCD。

```
第 71 行：lcdOut ();
```

此行调用子程序，开始向 LCD 发送指令的过程。

```
第 72 行：rsline = 0X10;
```

此行将 `rsline` 的第 4 位设置回逻辑 1，因为接下来要发送到 LCD 的信息很可能是要显示的数据。

```
第 73 行：}
```

这是第 67 行 `line2` 子程序的结束花括号。

第 74 行到第 80 行执行相同的操作，但针对指令 `clearTheScreen`，该指令将清除 LCD 屏幕上的所有数据，并将光标发送到 LCD 屏幕的起始位置。

第 81 行到第 87 行执行相同的操作，但针对指令 `returnhome`。该指令仅将光标发送回 LCD 屏幕的起始位置，但不会清除屏幕上的任何数据。

第 88 行到第 97 行发送指令，将光标向左移动若干位置。光标移动的位置数由局部变量 `l` 控制，该变量在主程序调用子程序时传递给子程序。

第 98 行到第 107 行执行相同的操作，但将光标向右移动指定数量的位置。请注意，在这两个移动子程序中，光标经过的任何数据都会保留在显示屏上。

以上分析希望能解释这些指令的作用。现在，这个头文件可以用于所有将 LCD 连接到 PORTB 并以 4 位模式使用的项目中。

关于 LCD 如何被控制以及如何工作的更详细描述，请参阅我的第一本书《PIC 微控制器的 C 语言编程》。



### 清单 3-2 的分析

现在我将回到 LCD 的 24 小时制时钟和日期程序的完整清单。该程序如清单 3-2 所示。

第 26 到 32 行定义了如何显示星期几。

```
Line 26: #define Mon  lcdData = 0x4D; lcdOut (); lcdData = 0x6F; lcdOut (); lcdData = 0x6E; lcdOut ();
```

这是对 MPLABX 编译器的 `#define` 操作的一个非常强大的运用。这里定义的短语是 Mon（代表星期一）。后面的信息实际上是三组双指令，每组对应“Mon”短语中的一个字符。为了帮助解释这里正在做的事情，你需要了解 LCD 将显示小时、分钟和秒的时间，同时也会以 Mon、Tue、Wed 等形式显示当前星期几。每个星期几都将用三个字符显示。

Mon 由以下三个字符组成：

*   M，其 ASCII 码为 4D
*   O，其 ASCII 码为 6F
*   N，其 ASCII 码为 6E

请参见附录 5 中的 ASCII 表。

要将这些字符发送到 LCD，你必须将字符的 ASCII 码加载到变量 `lcdData` 中。然后你必须调用子程序 `lcdOut ();`。因此，要发送字符 M，你必须执行

```
lcdData = 0x4D; lcdOut ();
```

另外两个字符也必须依次执行。

这意味着你正在使用 `#define` 来告诉编译器，每当你写下短语 Mon 时，它就知道你实际上是在写这三组双指令。这有时被称为宏，是一种非常好的方式，可以为一系列指令赋予意义，并以简洁恰当的方式将它们插入到你的程序中。

第 27 到 32 行对一周中的其余几天重复了相同的过程。

第 1 到 121 行已经分析过了，因为它们构成了我们刚刚讲解过的头文件。因此，我将继续分析第 122 行。

```
Line 122: unsigned char n, secunits = 0X30, sectens = 0X30, minunits = 0X30, mintens = 0X30, hourunits = 0X30, hourtens = 0X30;
```

这些是用于存储重要值的变量。请注意，除了 `n` 之外的所有变量都被加载了初始值 0X30。这是字符 0 的 ASCII 码。请参见附录 5 中的 ASCII 表。

```
Line 123: void writeString (const char *words)
```

这是 `writeString` 子程序的开头。它允许你将一个字符串发送到 LCD，该字符串必须在每次调用该子程序时包含在调用中。这个子程序的机制是由其他人编写的；我只是添加了自己的变量标签，例如 `lcdData` 和子程序调用 `lcdOut ()`。这就是所谓的开源代码，因此程序员可以自由地在他们的程序中使用。

其基本概念是，预留了一个包含 80 个内存位置的数组来存储字符。当子程序被调用时，数组中的可变数量的内存位置被填充，并且这些位置中的每个数据被逐一发送到 LCD。

所使用的数组是在清单 3-2 的第 35 行声明的。该数组是 `char str[80]`（即 char 类型，拥有 80 个连续创建的内存位置）。

该指令使用了在第 123 行指令中创建的局部指针 `*word`。星号 (*) 将变量 `word` 声明为一个特殊的指针，即该变量的内容实际上将是数组中某个位置的地址。

```
Line 124: {
```

这只是子程序的左花括号。

```
Line 125: while (*words)
```

这是一个非常特殊的测试。以下是我对这个 `while` 循环如何工作的理解。我相当确信它是正确的，因为它对我来说是合理的。我这样说，以防有人能纠正我。

只要指针 `*words` 所指向的地址的内容不是“空”字符，这个测试就为真。请注意，这个“空”字符是主程序调用子程序时发送给它的最后一个字符。当测试为真时，微控制器必须执行下面花括号中详述的指令。

```
Line 126: {
```

左花括号。

```
Line 127:   lcdData = *words;
```

这将指针 `*words` 所指向的地址中的信息加载到变量 `lcdData` 中。在循环的此时，这将是数组 `str [80]` 中在子程序被调用时被填充的第一个位置。

```
Line 128: lcdOut ();
```

这将调用子程序，开始将 `lcdData` 中的数据发送到 LCD 的过程。

```
Line 129: *words ++;
```

这将递增 word 指针的内容。这意味着它将指向数组中的下一个内存位置。

```
Line 130: }
```

这是 `while` 循环的右花括号。

```
Line 131: }
```

这是子程序的右花括号。这个子程序将循环执行这些指令，直到指针 `*words` 所指向的内存位置中的数据（即该数组中的那个位置）是空字符。此时，微控制器已完成将子程序被调用时标识的字符发送到屏幕。然后微控制器可以返回到程序的主循环。

```
Line 132: void debounce ()
```

这是一个用于处理开关抖动的子程序的开头。这在第 2 章中已经分析过。

```
Line 137:  // 主程序
```

这只是为了分割清单。

```
Line 138: void main ()
```

这是主循环的开头。

```
Line 139:  {
```

这是主循环的左花括号。

```
Line 140: initialise ();
```

这将调用头文件 `PICSetUp.h` 中的子程序。这只是按照你的要求设置 PIC。这在第 1 章的 `PICSetUp.h` 头文件中有详细说明。

```
Line 141: setUpTheLCD ();
```

这将调用子程序来设置 LCD。

```
Line 142: clearTheScreen ();
```

这将调用子程序来清除 LCD 并将光标发送到第一行的开头。

```
Line 143: while (1)
```

这将建立永久循环，以便微控制器不再执行第 140、141 和 142 行中的指令。

```
Line 144: {
```

这是永久循环的左花括号。

```
Line 145: writeSring ("Set The Day");
```

这将调用子程序来发送写在括号内“ ”（引号）之间的字符串。请注意，这实际上会将字符的 ASCII 码存储到数组 `char str[80]` 中。

```
Line 146: line2 ();
```

这将调用子程序将光标发送到 LCD 上第二行的开头。

```
Line 147: while (!setbutton)
```

这个测试检查 `setbutton`（位于 PORTA 的 bit0 上）的逻辑是否为逻辑 0。如果是，则测试为真，微控制器必须执行下面花括号中列出的指令。

如果 PORTA 的 bit0 上的逻辑是逻辑 1，则测试为假，微控制器必须转到第 193 行的下一条指令。

```
Line 148: {
```

这是 `while` 循环的左花括号。

```
Line 149: if (incbutton ) debounce ();
```

如果 `incbutton` 变为高电平，这将调用 `debounce` 子程序等待 13ms，以使输入端的电压稳定下来。

```
Line 150: if (incbutton ) daynumber ++;
```

如果输入端的逻辑仍然为高电平，这将递增变量 `daynumber` 的值。

这应该是成立的，因为在正常使用中，一个人松开按钮所需的时间会超过 13ms。

```
Line 151:  while (incbutton);
```

这使得微控制器等待，直到输入端的逻辑返回到逻辑 0（即用户松开了按钮）。在更关键的情况下，你可能需要考虑松开按钮时开关的抖动。



第 152 至 154 行的功能与上述相同，只是使用了减量按钮，并且你将`daynumber`中存储的值递减。

```
第 155 行：if (daynumber == 1)
```

此测试用于判断变量`daynumber`中的值是否等于 1。如果是，则测试结果为真，微控制器必须执行以下花括号之间列出的指令。

```
第 156 行：{
```

此测试的左花括号。

```
第 157 行：Mon;
```

这里使用了第 26 行定义的短语 Mon。这会使微控制器将 Mon 的三个字符发送到 LCD。

```
第 158 行：Line2 ();
```

此调用子程序，将光标移动到 LCD 第二行的起始位置。

```
第 159 行：}
```

这是用于显示 Mon 的`if`语句的右花括号。

第 160 至 189 行执行相同的功能，但针对一周中的其余天数。这样，用户可以选择时钟从一周中的哪一天开始计数。

```
第 190 行：if (daynumber == 8) daynumber = 1;
```

这是为了纠正当你将`daynumber`从 7 递增到 8 时可能发生的情况。一周只有 7 天。如果你试图将`daynumber`递增到 8，此测试将变为真，并且指令将强制`daynumber`被加载为 1。

```
第 191 行：if (daynumber == 0) daynumber = 1;
```

如果你试图将`daynumber`从 1 递减到 0，此操作相同。

```
第 192 行：}
```

这是从第 147 行开始的`while (!setbutton)`循环的右花括号。

```
第 193 行：debounce ();
```

此调用`debounce`子程序。你需要这个，因为如果微控制器执行到程序的这条指令，说明有人按下了`setbutton`，并且该引脚的电压将会抖动。

```
第 194 行：while (setbutton);
```

这使微控制器等待，直到`setbutton`输入端的逻辑电平变为低电平。这使微控制器等待，直到用户释放了`setbutton`。

作为练习，尝试注释掉第 194 和 195 行，看看会发生什么。

然后只注释掉第 194 行。

我所说的注释掉，是指你只需在每行前面插入两个正斜杠（//）。

第 195 至 200 行准备显示，以允许用户在显示屏上设置小时。

```
第 201 行：lcdData = 0X3A;
```

这将变量加载为冒号（:）字符的 ASCII 码。

```
第 202 行：lcdOut ();
```

此调用子程序`lcdOut`，开始将冒号显示在 LCD 上的过程。

第 203 至 206 行显示`hourTens`和`hourUnits`这两个变量，它们当前的值都是 0X30，即数字 0 的 ASCII 码。

```
第 207 行：shiftcurleft (1);
```

此调用子程序，将光标向左移动一位。这会将光标置于`hourUnits`显示的数字 0 下方。

第 208 至 210 行处理增量按钮被按下的情况。

```
第 211 行：if (hourtens == 0X3A)
```

此测试用于判断变量`hourtens`是否已变为 0X3A。如果变量已从 0X39（即数字 9 的 ASCII 码）递增，就会发生这种情况。请参阅附录 5 中的 ASCII 表。请注意，0X3A 是冒号的十六进制表示，这意味着你递增过头了。实际上，在正常设置中，`hourtens`的值不应超过 2。

```
第 212 行：{
```

这是如果上述测试为真时必须执行的指令的左花括号。

```
第 213 行：hourunits = 0X30;
```

这将变量`hourunits`加载为 0X30，即数字 0 的 ASCII 码。

```
第 214 行：hourtens ++;
```

这只是递增变量`hourtens`。

```
第 215 行：}
```

这是第 211 行`if`语句的右花括号。

```
第 216 行：if (hourtentens == 0X32 & hourunits == 0X34 )
```

此测试用于判断当前递增是否导致小时准备显示 24。这不应该发生，因为这是午夜，时间应变为 00:00:00。

```
第 217 行：{
```

这是此`if`语句的左花括号。

```
第 218 行：hourtens = 0X30;
```

这将变量`hourtens`加载为 0X30，即数字 0 的 ASCII 码。

```
第 219 行：hourunits = 0X30;
```

这将变量`hourunits`加载为 0X30，即数字 0 的 ASCII 码。

```
第 220 行：}
```

这是第 216 行`if`语句的右花括号。

```
第 221 行：if (decbutton) debounce ();
```

此测试用于判断`decbutton`是否已被按下。如果是，程序调用`debounce`子程序。

```
第 222 行：if (decbutton)
```

此测试用于判断是否真的按下了。

```
第 223 行：{
```

这是左花括号，用于包含如果`decbutton`被按下时程序必须执行的指令。

```
第 224 行：if (hourunits == 0X30)
```

此测试用于判断变量`hourunits`是否已经为 0。

```
第 225 行：{
```

这是如果上述测试为真时要执行的操作的左花括号。

```
第 226 行：hourunits = 0X39;
```

这将`hourunits`加载为值 0X39，即数字 9 的 ASCII 码。

```
第 227 行：hourtens --;
```

这将递减变量`hourtens`的内容。

```
第 228 行：}
```

这是第 224 行`if`语句的右花括号。

```
第 229 行：else hourunits --;
```

这是如果`hourunits`在递减时其数据不是 0X30 时要执行的操作。

```
第 230 行：}
```

这是第 222 行`if`语句的右花括号。

```
第 231 行：while (decbutton);
```

这等待，直到 decbutton 输入端的逻辑电平变为低电平。

```
第 232 行：if (setbutton ) debounce ();
```

此测试用于判断`setbutton`是否已被按下，如果是，则调用`debounce`子程序。

```
第 233 行：if (setbutton ) goto minset;
```

此测试用于判断`setbutton`是否真的被按下，如果是，则使微控制器跳转到标签`minset`。该标签位于第 235 行。

```
第 234 行：}
```

这是第 235 至 269 行的右花括号。它们执行相同的递增和递减操作，但这次处理的是`mintens`和`minunits`。

```
第 270 行：clearTheScreen ();
```

这将清除 LCD 上的所有数据，并将光标发送到第一行的起始位置，准备显示时间和日期。

```
第 271 行：writeString ("The Time/Day is ");
```

此调用子程序`writeString`，开始显示两个引号（“ ”）之间的字符的过程。

```
第 272 行：lcdData 0XA0;
```

这将数据 0XA0（即空格的 ASCII 码）加载到变量`lcdData`中，准备发送到 LCD。

```
第 273 行：lcdOut ();
```

此调用子程序`lcdOut`，开始将数据发送到 LCD 的过程。

```
第 274 行：while (1)
```

这是无限循环。

```
第 275 行：{
```

这是无限循环的左花括号。

第 276 至 310 行进行测试，以确定`daynumber`中的值，以便程序能够显示在程序前面部分设置的一周中当前日期的正确字符。

第 311 至 315 行创建一秒钟的延迟。

第 316 至 348 行根据`secunits`和其他变量的当前值递增它们。这与按下`incbutton`时描述的递增操作非常相似。

第 349 行至列表末尾将正确的字符发送到 LCD，以显示当前时间。

图 3-3 显示了在实际 LCD 显示屏上运行的 24 小时制时钟。

![../images/497005_1_En_3_Chapter/497005_1_En_3_Fig3_HTML.jpg](img/497005_1_En_3_Fig3_HTML.jpg)

图 3-3

LCD 显示屏上的 24 小时制时钟



### 24 小时制 LCD 程序的改进

清单 3-2 中有两段程序是完全重复的。它们分别是第 154 行至第 189 行以及第 276 行至第 310 行的程序段。这 36 行程序以完全相同的方式执行，因此你应该创建一个子程序，将这 36 行代码只编写一次。主程序应在两个相关位置调用该子程序。

我使用以下指令创建了名为`displayday`的子程序：

```
void displayday ()
{
if (daynumber == 1)
{
Mon;
line2 ();
}
if (daynumber == 2)
{
Tue;
line2 ();
}
if (daynumber == 3)
{
Wed;
line2 ();
}
if (daynumber == 4)
{
Thur;
line2 ();
}
if (daynumber == 5)
{
Fri;
line2 ();
}
if (daynumber == 6)
{
Sat;
line2 ();
}
if (daynumber == 7)
{
Sun;
line2 ();
}
}
```

主程序将在适当位置使用以下指令调用此子程序：

```
displayday ();
```

第一次调用将在第 154 行，第二次调用将在原第 276 行，即在

```
while (1)
{
```

之后，但在

```
for (n = 0, n <29; n ++)
```

之前。

我希望你能理解并做出这一更改，因为我想继续介绍第二个改进。你并非必须执行此操作，但我想向你展示，如果使用子程序，你的程序可以变得更高效。请记住，内存是所有程序员的窃贼，每条指令都会占用内存。

## 使用 Switch 和 Case 关键字

我并不完全确信下一个更改是一种改进，但它是一种执行此类操作的替代方法，我想向你展示 switch 和 case 函数的工作原理。

当你像在这个新子程序中一样使用多个 `if` 语句时，实现相同结果的另一种方法是使用 `switch` 和 `case` 关键字。

解释其工作原理的最简单方法是列出指令，然后进行分析。在此示例中，你将用 `switch` 和 `case` 语句替换子程序 `displayday` 中的多个 `if` 语句。清单 3-4 展示了使用这些新关键字的子程序。

```
1\. void displayday ()
2\. {
3\. switch (daynumber)
1\. {
a. case 1 :
b. {
c. Mon;
d. line2 ();
e. }
f. break;
g. case 2:
h. {
i. Tue;
j. line2 ();
k. }
l. break;
m. case 3:
n. {
o. Wed;
p. line2 ();
q. }
r. break;
s. case 4:
t. {
u. Thur;
v. line2 ();
w. }
x. break;
y. case 5:
z. {
aa. Fri;
bb. line2 ();
cc. }
dd. break;
ee. case 6:
ff. {
gg. Sat ;
hh. line2 ();
ii. }
jj. break;
kk. case 7:
ll. {
mm. Sun;
nn. line2 ();
oo. }
pp. break;
2\. }
3\. }
清单 3-4
使用 Switch 和 Case 语句
```

### 新子程序分析

第 1 行和第 2 行是创建子程序的常规方式。

```
第 3 行: switch (daynumber)
```

这是 `switch` 指令的开始。它基本上强制微控制器在通过 `case` 关键字定义的不同选项之间进行切换或选择。

它的工作方式类似于子程序，即 switch 期望主程序传递一个值，以标识微控制器应切换到哪个 case。

在此示例中，该数字将是变量 `daynumber` 中的值。请注意，此变量中的值是在主程序中使用 inc 和 dec 按钮设置的。

```
缩进第 1 行: {
```

这是 switch 语句的左花括号。

```
第 a 行: case 1:
```

这是 switch 要求微控制器考虑的第一个选项。如果变量 `daynumber` 中的值为 1，则微控制器将执行此 case 的指令。

```
第 b 行: {
```

这是 case 1 的左花括号。

```
第 c 行: Mon;
```

这告诉微控制器执行程序中之前由 Mon 定义所定义的三条指令。

这将向 LCD 发送三个字符 M、o 和 n。

```
第 d 行: line2 ();
```

这将调用子程序，将光标发送到 LCD 第二行的开头。

```
第 e 行: }
```

这是 case 1 例程的右花括号。

```
第 f 行: break;
```

这是一个关键字，强制微控制器在指令的这一点跳出子程序。

微控制器现在将返回到主程序中调用子程序之后的下一条指令。

第 g 行至第 pp 行详细说明了其他 case 值的指令。

通过这种方式，可以使微控制器根据提交给 switch 语句的值来选择必须执行的指令。switch 语句不必像此处所示放入子程序中。它们可以插入到程序中需要执行 switch 操作的代码段中。此处将它们放入子程序，只是因为 switch 的指令在主程序中它们本应插入的两个位置是完全相同的。

请注意，子程序必须在主循环之前写入 IDE，因为子程序是从主循环内部调用的。

### 摘要

在本章中，你学习了七段数码管和 LCD。你研究了如何使用这些显示器创建一个 24 小时制时钟。你学习了以下 C 编程技术：

*   数组和指针

*   使用 `#define` 语句创建宏

*   Switch 和 case 语句

在下一章中，你将探讨为何要创建方波，然后学习使用 CCP 模块来创建方波。

