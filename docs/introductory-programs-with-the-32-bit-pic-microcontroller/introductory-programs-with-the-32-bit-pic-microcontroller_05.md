# 5. 点阵显示器

## 8×8 点阵板

在本章中，我们将研究另一种显示字符的方法。我们将研究使用点阵板。最初，我们将只使用单个点阵显示器，然后我们将继续控制四个级联在一起的点阵显示器。最后，我们将编写一个程序，在四个点阵显示器上滚动显示一些文本。

阅读本章后，您将能够使用 Max7219 驱动 IC 控制单个 8×8 点阵显示器以及一系列四个级联在一起的点阵显示器。

我们还将学习如何设置和使用二维数组。

## 单个点阵显示器

我们在第一个程序中使用的点阵板如图 5-1 所示。

![](img/539537_1_En_5_Fig1_HTML.jpg)

一张 8×8 点阵显示器的照片。

图 5-1

8×8 点阵显示器

点阵可以作为单独的元件购买，但您需要直接驱动它。它也可以像图 5-1 所示那样购买，上面连接了一个 Max7219 驱动 IC。Max7219 可用于使矩阵仅通过来自 PIC 的五根线即可驱动。板的另一侧还有五个端子。这些端子可以使该板与其他矩阵板级联。

## Max7219 驱动 IC

在我们查看程序清单之前，先了解一下这个 IC 会很有帮助。为了更容易使用 8×8 点阵显示器，该 IC 已内置于 PCB 板中，如图 5-1 所示。这确实意味着我们只需使用五根线即可使用点阵显示器。它们是：

*   VCC 用于 +5V
*   GND 用于 0V
*   DIN 用于发送到显示器的数据
*   CS 或 Load 用于同步 16 位数据的锁存
*   Clk 用于同步显示器的操作

与 Max7219 的通信是通过 DIN 和 DOUT 线串行进行的。负载线和时钟线用于同步数据在 IC 中锁存的时间。通信可以通过使用 SPI 协议或通过控制各个位的输入来实现。我们将使用后一种方法，因为本书要到第 6 章才会介绍 SPI 协议。我们将把驱动器的 DIN、Load/CS 和 Clk 输入连接到 PIC 的三个输出，它们将用于控制向 Max7219 发送数据。



## 写入 Max7219

使用 Max7219 时，我们必须首先发送一些控制信息，按照我们的使用需求来配置该芯片。完成芯片配置后，我们只需发送数据，告知 7219 矩阵中哪些 LED 需要点亮，从而创建显示内容。

所有信息均以两个 8 位字节的形式发送，共计 16 位数据。当时钟信号（clk）变为高电平时，每一位数据都会被锁存到 7219 内部的移位寄存器中。这也意味着，在向 7219 发送每一位数据之前，时钟信号必须为低电平。该时钟信号将是由软件生成的伪模拟时钟。

当两个字节中的第二个字节发送完毕，即所有 16 位数据都已到达 7219 时，加载信号（load）会被拉高，以表示所有 16 位数据已发送完毕，芯片必须将这两个字节锁存到 7219 中。这意味着，当我们开始向 7219 发送这 16 位数据时，加载信号必须为低电平。在分析程序清单时，我们实现这一目标的方法将会变得清晰。

在查看程序之前，还有几个概念需要了解。在 7219 内部，有五个控制寄存器：

*   **关断寄存器**：用于将芯片置于关断或非关断状态。

*   **模式寄存器**：用于设置芯片如何解码待显示的数据。

*   **亮度寄存器**：用于设置如何控制显示器的亮度。

*   **扫描限制寄存器**：用于设置数码管如何被扫描以进行显示。

*   **显示测试寄存器**：用于将显示器置于正常模式或测试模式。

当向这些寄存器写入控制信息时，我们必须首先告知 7219 要写入哪个寄存器，然后告知要写入该寄存器的命令字节。

当发送要显示的数据时，数据同样会以两个字节的形式发送。这些字节将控制要点亮哪一列上的哪些 LED。同样，在分析程序清单时，我们实现这一目标的方法将会变得更加清晰。程序清单如清单 5-1 所示。



```
1  /* 文件:   64DotMatrixBoard.c
2  作者: H. H. Ward
3  使用 7219 矩阵控制器
4  创建于 2019 年 2 月 1 日, 16:36
5  */
6  #include 
7  #include 
8  #define decodeModeReg       0b00001001
9  #define intensityReg        0b00001010
10  #define scanLimitReg        0b00001011
11  #define shutdownReg         0b00001100
12  #define displayTestReg      0b00001111
13  #define disableDecode       0b00000000
14  #define codeB0              0b00000001
15  #define codeB4              0b00001111
16  #define codeB8              0b11111111
17  #define brightMax           0b00001111
18  #define brightMin           0b00000001
19  #define scanAll             0b00000111
20  #define normalOperation     0b00000001
21  #define shutdown            0b00000000
22  #define noTest              0b00000000
23  #define maxin               _RA0
24  #define maxload             _RA1
25  #define maxclk              _RA2
26  #define nzero       maxWrite (0,0x00); maxWrite(1,0x08); maxWrite(2,0x14); maxWrite(3,0x22); maxWrite(4,0x26); maxWrite(5,0x2A); maxWrite(6,0x32); maxWrite(7,0x14); maxWrite(8,0x08);
27  #define none        maxWrite (0,0x00); maxWrite (1,0x08); maxWrite (2,0x18); maxWrite (3,0x28); maxWrite (4,0x08); maxWrite (5,0x08); maxWrite (6,0x08); maxWrite (7,0x08); maxWrite (8,0x3E);
28  #define ntwo        maxWrite (0,0x00); maxWrite(1,0x1C); maxWrite(2,0x22); maxWrite(3,0x22); maxWrite(4,0x02); maxWrite(5,0x3C); maxWrite(6,0x20); maxWrite(7,0x20); maxWrite(8,0x3E);
29  #define nthree      maxWrite (0,0x00); maxWrite (1,0x38); maxWrite (2,0x04); maxWrite (3,0x04); maxWrite (4,0x04); maxWrite (5,0x1C); maxWrite (6,0x04); maxWrite(7,0x04); maxWrite(8,0x38);
30  #define nfour       maxWrite (0,0x00); maxWrite (1,0x04); maxWrite (2,0x0C); maxWrite (3,0x14); maxWrite (4,0x24); maxWrite (5,0x7C); maxWrite (6,0x04); maxWrite (7,0x04); maxWrite (8,0x3F);
31  unsigned char n, row, col;
32  unsigned const char show [62][9]=
33  {
34  {0x00,0x08,0x14,0x22,0x26,0x2A,0x32,0x14,0x08}, //0
35  {0x00,0x08,0x18,0x28,0x08,0x08,0x08,0x08,0x3E}, //1
36  {0x00,0x1C,0x22,0x22,0x02,0x3C,0x20,0x20,0x3E}, //2
37  {0x00,0x3C,0x04,0x04,0x04,0x1C,0x04,0x04,0x3C}, //3
38  {0x00,0x04,0x0C,0x14,0x24,0x7C,0x04,0x04,0x3F}, //4
39  {0x00,0x3C,0x20,0x20,0x3C,0x04,0x04,0x04,0x3C}, //5
40  {0x00,0x3C,0x20,0x20,0x3C,0x24,0x24,0x24,0x3C}, //6
41  {0x00,0x7F,0x01,0x02,0x04,0x08,0x10,0x20,0x40}, //7
42  {0x00,0x1C,0x22,0x22,0x1C,0x1C,0x22,0x22,0x1C}, //8
43  {0x00,0x1C,0x22,0x22,0x22,0x1E,0x02,0x02,0x1E}, //9
44  {0x00,0x10,0x28,0x44,0x44,0x7C,0x44,0x44,0x44}, //A
45  {0x00,0x70,0x48,0x48,0x70,0x48,0x44,0x44,0x78}, //B
46  {0x00,0x1C,0x20,0x40,0x40,0x40,0x40,0x20,0x1C}, //C
47  {0x00,0x78,0x24,0x22,0x22,0x22,0x22,0x24,0x78}, //D
48  {0x00,0x7E,0x40,0x40,0x7C,0x40,0x40,0x40,0x7E}, //E
49  {0x00,0x7E,0x40,0x40,0x7C,0x40,0x40,0x40,0x40}, //F
50  {0x00,0x3E,0x41,0x80,0x80,0x8E,0x91,0x41,0x3E}, //G
51  {0x00,0x42,0x42,0x42,0x7E,0x42,0x42,0x42,0x42}, //H
52  {0x00,0x7E,0x08,0x08,0x08,0x08,0x08,0x08,0x7E}, //I
53  {0x00,0x7E,0x08,0x08,0x08,0x08,0x08,0x48,0x30}, //J
54  {0x00,0x44,0x48,0x50,0x60,0x50,0x48,0x44,0x42}, //K
55  {0x00,0x70,0x20,0x20,0x20,0x20,0x22,0x22,0x3C}, //L
56  {0x00,0x81,0xC3,0xA5,0x99,0x81,0x81,0x81,0x81}, //M
57  {0x00,0x81,0xC1,0xA1,0x91,0x89,0x85,0x83,0x81}, //N
58  {0x00,0x18,0x24,0x42,0x42,0x42,0x42,0x24,0x18}, //O
59  {0x00,0xF8,0x44,0x44,0x48,0x70,0x40,0x40,0x40}, //P
60  {0x00,0x3C,0x42,0x81,0x81,0x81,0x4A,0x24,0x1A}, //Q
61  {0x00,0xF0,0x48,0x44,0x48,0x70,0x50,0x48,0xE4}, //R
62  {0x00,0x7C,0x80,0x80,0x78,0x04,0x04,0x04,0xF8}, //S
63  {0x00,0xFF,0x89,0x08,0x08,0x08,0x08,0x08,0x1C}, //T
64  {0x00,0x81,0x81,0x81,0x81,0x81,0x81,0x42,0x3C}, //U
65  {0x00,0x41,0x41,0x41,0x41,0x41,0x22,0x14,0x08}, //V
66  {0x00,0x81,0x81,0x42,0x5A,0x24,0x24,0x24,0x00}, //W
67  {0x00,0x82,0x44,0x28,0x10,0x28,0x44,0x82,0x00}, //V
68  {0x00,0x82,0x44,0x28,0x10,0x20,0x40,0x80,0x00}, //Y
69  {0x00,0xFE,0x04,0x08,0x10,0x20,0x40,0xFE,0x00}, //Z
70  {0x00,0x30,0x48,0x04,0x3C,0x44,0x44,0x3E,0x00}, //a
71  {0x00,0x40,0x40,0x40,0x78,0x44,0x44,0x78,0x00}, //b
72  {0x00,0x00,0x18,0x20,0x40,0x40,0x20,0x18,0x00}, //c
73  {0x00,0x08,0x08,0x08,0x18,0x28,0x28,0x18,0x00}, //d
74  {0x00,0x30,0x48,0x48,0x30,0x40,0x48,0x30,0x00}, //e
75  {0x00,0x18,0x24,0x20,0x78,0x20,0x20,0x70,0x00}, //f
76  {0x00,0x18,0x24,0x24,0x18,0x04,0x24,0x18,0x00}, //g
77  {0x00,0x20,0x20,0x20,0x38,0x24,0x24,0x24,0x00}, //h
78  {0x00,0x20,0x00,0x20,0x20,0x20,0x20,0x70,0x00}, //i
79  {0x00,0x08,0x00,0x08,0x08,0x08,0x48,0x38,0x10}, //j
80  {0x00,0x20,0x20,0x24,0x28,0x30,0x28,0x24,0x00}, //k
81  {0x00,0x20,0x60,0x20,0x20,0x20,0x20,0x78,0x00}, //l
82  {0x00,0x00,0x00,0x00,0x66,0x5A,0x42,0x42,0x00}, //m
83  {0x00,0x00,0x00,0x18,0x64,0x42,0x42,0x42,0x00}, //n
84  {0x00,0x00,0x00,0x18,0x24,0x24,0x24,0x18,0x00}, //o
85  {0x00,0x00,0x00,0x38,0x24,0x38,0x20,0x20,0x20}, //p
86  {0x00,0x00,0x18,0x24,0x24,0x1C,0x04,0x06,0x04}, //q
87  {0x00,0x00,0x58,0x24,0x20,0x20,0x20,0x20,0x00}, //r
88  {0x00,0x00,0x18,0x24,0x20,0x18,0x04,0x38,0x00}, //s
89  {0x00,0x10,0x38,0x10,0x10,0x10,0x14,0x08,0x00}, //t
90  {0x00,0x00,0x64,0x24,0x24,0x24,0x14,0x0A,0x00}, //u
91  {0x00,0x00,0x00,0xC2,0x44,0x28,0x10,0x00,0x00}, //v
92  {0x00,0x00,0x00,0x82,0x44,0x54,0x28,0x28,0x00}, //w
93  {0x00,0x00,0x00,0x44,0x28,0x10,0x28,0x44,0x00}, //x
94  {0x00,0x00,0x00,0x44,0x28,0x10,0x20,0x40,0x00}, //y
95  {0x00,0x00,0x00,0x78,0x08,0x10,0x20,0x78,0x00}  //z
96  };
97  void delay (unsigned char t)
98  {
99  for (n = 0; n < t; n ++)
100  {
101  TMR1 = 0;
102  while (TMR1 < 35050);
103  }
104  }
105  void sendByte(char info)
106  {
107  for(n = 0 ; n < 8 ; n ++ )
108  {
109  maxclk = 0;
110  maxin = ( (info << n) & 0x80 ) ? 1 : 0;
111  maxclk = 1;
112  }
113  }
114  void maxWrite(char add,char data)
115  {
116  maxload = 0;
117  sendByte(add);
118  sendByte(data);
119  maxload = 1;
120  }
121  void maxSetup()
122  {
123  maxWrite(decodeModeReg,disableDecode);
124  maxWrite (intensityReg,brightMax);
125  maxWrite(scanLimitReg,scanAll);
126  maxWrite(shutdownReg,normalOperation);
127  maxWrite(displayTestReg,noTest);
128  }
129  void main ()
130  {
131  // 设置定时器和端口
132  T1CON = 0x8030;
133  TRISA = 0x0080;
134  TRISB = 0x00FF;
135  TRISC = 0X00FF;
136  TRISD = 0X0000;
137  TRISE = 0x0000;
138  PORTA = 0;
139  PORTB = 0;
140  PORTC = 0;
141  PORTD = 0;
142  PORTE = 0;
143  AD1PCFG = 0XFFFF;
144  AD1CON1 = 0;
145  DDPCONbits.JTAGEN = 0;
146  maxSetup ();
147  while (1)
148  {
149  maxWrite( 0, 0x00);
150  maxWrite( 1, 0x66);
151  maxWrite( 2, 0x66);
152  maxWrite( 3, 0x66);
153  maxWrite( 4, 0x7E);
154  maxWrite( 5, 0x7E);
155  maxWrite( 6, 0x66);
156  maxWrite( 7, 0x66);
157  maxWrite( 8, 0x66);
158  delay (60);
159  maxWrite( 0, 0x00);
160  maxWrite( 1, 0xC3);
161  maxWrite( 2, 0xC3);
162  maxWrite( 3, 0xC3);
163  maxWrite( 4, 0xDB);
164  maxWrite( 5, 0x5A);
165  maxWrite( 6, 0x7E);
166  maxWrite( 7, 0x66);
167  maxWrite( 8, 0x24);
168  delay (60);
169  nzero;
170  delay (60);
171  none;
172  delay (60);
173  ntwo;
174  delay (60);
175  nthree;
176  delay (60);
177  nfour;
178  delay (60);
179  for (row = 0; row < 62; row  ++)
180  {
181  for(col = 0; col < 9; col++)
182  {
183  maxWrite( col, show[row][col]);
184  }
185  delay (60);
186  }
187  }
188  }
清单 5-1
8×8 点阵显示的程序清单
```



## 清单 5-1 分析

在深入分析之前，我们首先应关注第 32 行到第 96 行之间设置的二维数组。我们在第 32 行创建了该数组，并在初始化时填充了数据。

我们需要二维数组的原因是，我们希望存储信息，以便在点阵显示屏上显示 62 个不同的字符。每个字符需要 9 字节的数据才能让矩阵显示屏显示该字符。因此，该数组将有 62 行（每行对应一个字符），每行包含 9 字节（即 9 列）。创建并填充该数组的指令位于清单的第 32 行。

```
Line 32  unsigned const char show [62] [9] =
```

这条指令创建了数组。其创建方式与我们之前在第 3 章和第 4 章中创建的一维数组类似。不同之处在于，我们增加了一对方括号。数组的两个维度分别对应数组中的行和列。第一对方括号 `[62]` 设置了数组的行数。第二对方括号 `[9]` 设置了数组的列数。我们再次在指令中包含了“=”等号。这是因为我们将通过这条指令来定义数组中存储的内容。数组中每一行的内容都列在随后第 33 行到第 96 行的左花括号和右花括号之间。我们使用了术语“const”，如 `const char`，以确保数组中的内容不能被更改。

```
Line 34 {0x00,0x08,0x14,0x22,0x26,0x2A,0x32,0x14,0x08}, //0
```

这定义了数组第一行中存储的内容。这 9 个十六进制数存储在该数组第一行的 9 列中。这 9 个字节将使矩阵显示字符“0”，因此行末有注释 `//0`。

第 35 行到第 95 行定义了二维数组剩余行中存储的内容。

## 为二维数组的每一行创建数据

我们可以使用与第 4 章中计算四个特殊字符的二进制数据时类似的过程，来确定每列中 8 位的数据。在第 4 章中，我们还研究了使用“pixel to matrix”软件。由于需要确定 62 组共九种不同的二进制值，我们将使用“pixel to matrix”软件来为矩阵显示屏创建像素映射。该软件可以从互联网上免费下载。这里唯一真正的区别在于，第 7、6 和 5 位可能既是逻辑‘1’也是逻辑‘0’，而在第 4 章中，它们始终是逻辑‘0’。

如何将矩阵与二维数组关联起来的概念如图 5-2 所示。

![](img/539537_1_En_5_Fig2_HTML.jpg)

一个具有 8 行 8 列的像素映射。它突出显示了第 1 行的第一个块、第 2 行的第二个块以及第 3 行的第三个块。

图 5-2

8×8 点阵网格

图 5-2 中整个显示的数据仅对应我们想在矩阵上显示的一个字符。我们将创建 8 字节的数据——注意，一个字节由 8 位组成——这些数据将用于在矩阵显示屏上显示一个字符。每个字节将构成图 5-2 所示显示屏上一行的 8 位。整个 8 个字节加上第九个字节将构成存储在二维数组 62 行中某一行的数据。

对于图 5-2 所示的网格，顶行是第 1 行，每行有 8 个单元格。我们可以通过在我们想要点亮的单元格中指示逻辑‘1’，在不想点亮的单元格中指示逻辑‘0’来打开每个单元格。这意味着，要仅点亮第 1 行的最后一个单元格（即单元格 8），如图 5-2 所示，8 位二进制数将是 `0b1000 0000`，即十六进制的 `0x80`。

第 2 行的数据将是 `0b0100 0000` 或 `0x40`。

第 3 行的数据将是 `0b0010 0000` 或 `0x20`。

对于其余五行，数据将是 `0b0000 0000` 或 `0x00`。因此，生成图 5-2 所示显示效果的完整数据将是：

`0x80,0x40,0x20,0x00,0x00,0x00,0x00,0x00`

这 8 个字节，再加上一个字节，将存储在 62 行 9 列的二维数组的某一行中。

我们可以将每个想要显示的字符绘制在如图 5-2 所示的网格上，然后计算出所需的 8 个字节，但正如我已经说过的，我们将使用“pixel to matrix”软件。我已经使用该程序为字母“H”创建了二进制代码，我们将在程序开始时在矩阵上显示它。我们在软件的 Form1 中创建该字符，如图 5-3 所示。

![](img/539537_1_En_5_Fig4_HTML.jpg)

一个标题为“Form 2”的窗口截图，显示了 8 位二进制值。

图 5-4

包含用于显示“H”的 8 字节数据的 Form2

![](img/539537_1_En_5_Fig3_HTML.jpg)

一个对话框截图，展示了排列成 8 行 8 列的块簇。它突出显示了一些块，形成大写字母 H 的形状。有生成、清除全部和填充全部三个选项。

图 5-3

我在 Pixel to Matrix 程序中绘制的 Form1



图 5-4 显示了在 form1 显示界面上点击“生成”按钮后创建的 form2。该表单会列出用于创建所需符号（此处为字母 H）的 8 位二进制和十六进制值，供您存储在数组的某一行中。我在使用此数组时发现了一个问题：需要在列表开头额外添加一个字节。这就是我在此处添加的 **0x00**，以粗体显示：

**0x00**,0x66,0x66,0x66,0x7E,0x7E,0x66,0x66,0x66

我使用这个像素转矩阵程序，为数组“show”中的 62 行创建了一个包含 9 个字节的列表。当程序访问此数组时，显示屏会依次显示数字 0–9，然后是大写字母表，最后是小写字母表。我在每行末尾添加了注释，以指明该行将显示哪个字符。这就是数组中有 62 行的原因：10 行用于数字 0–9，26 行用于大写字母，26 行用于小写字母。

希望我对如何创建二维数组以及如何使用像素转矩阵软件来生成填充数组的数据的描述对您有所帮助。现在，我们可以继续分析程序清单了。

第 1–5 行是我们常用的注释。

第 6 行和第 7 行是常见的包含指令。

第 8–22 行定义了用于设置 Max7219 的所有控制短语及其二进制值。前五个是控制寄存器的实际地址。我们为这些地址定义了一些措辞恰当的短语。

接下来的十个定义是用于加载到先前定义的寄存器中的适当设置的二进制值。

第 23–25 行将 Max7219 的三个输入分配给 PORTA 上的位。

```
第 26 行 #define nzero       maxWrite (0,0x00); maxWrite(1,0x08); maxWrite(2,0x14); maxWrite(3,0x22); maxWrite(4,0x26); maxWrite(5,0x2A); maxWrite(6,0x32); maxWrite(7,0x14); maxWrite(8,0x08);
```

这定义了短语“nzero”的含义。当编译器在程序清单中看到短语“nzero”时，它就知道我的意思是程序应执行此处第 25 行定义的九条指令及其数据字节。这九条指令调用子程序“maxWrite”，并发送在矩阵上显示带斜线的“0”所需的 9 个字节。

在第 169 行，有短语“nzero”。这使 PIC 执行此处第 25 行定义的九条指令。这九条指令调用子程序“maxWrite”，并将第 25 行定义的参数发送给子程序“maxWrite”，用于 9 个数据字节中的每一个。在指令的普通括号内，有两个值。第一个值指示矩阵显示屏上的特定行，下一个值是用于打开或关闭该行 LED 的数据。例如，指令 maxWrite (1,0x08); 发送数据 0x08 以打开或关闭矩阵显示屏第 1 行的 LED。在此例中，它将仅打开第 1 行第 4 列的一个 LED。

这是 C 编译器 define 功能的一个相当强大的用法。它允许我们仅用一个短语列出（在此例中）九条指令。其工作方式类似于文字处理软件中的“宏”，只需一个特殊的按键操作即可写入一组预定义的单词或字符。随着您在 C 语言编程方面经验越来越丰富，您可以更多地利用这个概念。

第 27–30 行对数字 1、2、3 和 4 执行相同的操作。

第 31 行创建了程序中使用的三个无符号字符全局变量。

第 32–95 行创建了前面描述的二维数组。

第 97–104 行创建了我们常用的可变延迟子程序。

```
第 105 行 void sendByte (char info)
```

这将创建一个子程序，用于向 Max7219 的 DIN 引脚发送一个字节。我将连接到矩阵显示屏 DIN 引脚的 PIC 输出称为“maxin”；请参见清单的第 23 行。此子程序期望在从程序调用时 PIC 向其发送一个字节。然后，子程序会将该字节加载到局部变量“info”中，以便在子程序中使用。

```
第 107 行 for (n = 0; n < 8; n ++)
```

这设置了一个标准的 for 循环，该循环执行八次，对应于已加载到“info”中的字节的每一位。

```
第 109 行 maxclk = 0;
```

这将逻辑“0”置于 PORTA 上的输出引脚 RA2 上；请参见第 25 行。该引脚连接到 Max7219 的“clk”输入。这意味着我们将时钟设置为逻辑“0”，准备将其恢复为逻辑“1”，这是将第一位锁存到 7219 中的信号。

```
第 110 行 maxin = ( (info << n) & 0x80 ) ? 1 : 0;
```

这是一条相当复杂的指令。它执行普通括号内详述的操作，然后测试该操作是否产生真结果。然后，它根据测试结果告诉 PIC 将什么逻辑电平置于输出引脚“maxin”上。

外部括号内列出的操作是 **(info << n) & 0x80**。其作用是执行变量“info”的内容与数字 0X80 的逻辑 AND 运算，但*仅在*该变量中的内容左移*之后*。变量内容移位的位数由变量“n”中的值控制。

为了帮助解释此指令的操作，我们假设当子程序被调用时，加载到变量“info”中的信息是 0x66 或二进制 0b01100110。

如果我们现在假设这是子程序中“for 循环”的第一次运行，那么 n = 0。

这意味着我们不会移动变量“info”中的数据，即将其左移 0 位。

那么，将要进行 AND 运算的两个字节将如表 5-1 所示。

表 5-1

当 n = 0 时的逻辑 AND 运算

|     | 位 7 | 位 6 | 位 5 | 位 4 | 位 3 | 位 2 | 位 1 | 位 0 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 移位后的信息 | 0   | 1   | 1   | 0   | 0   | 1   | 1   | 0   |
| 0x80 | 1   | 0   | 0   | 0   | 0   | 0   | 0   | 0   |
| **结果** | **0** | **0** | **0** | **0** | **0** | **0** | **0** | **0** |

这将导致测试结果为假。您应该明白，我们只测试变量“info”的位 7，因为数据 0x80 的二进制形式是 0b10000000。实际上，只有当变量“info”的位 7 是逻辑“1”时，测试结果才为真。这是因为逻辑 AND 运算只有在两个位都是逻辑“1”时才会产生“1”。那么，现在结果不成立会发生什么？问得好。您可以看到括号后面有以下内容：

```
? 1 : 0
```

问号与指令的测试部分相关。“1”是如果测试结果为真，引脚“maxin”将置为的逻辑电平。冒号后面的“0”是如果测试结果为假，引脚“maxin”将置为的逻辑电平。这意味着，在此例中，由于测试结果为假，引脚“maxin”将置为逻辑“0”。

在 PIC 执行完此指令一次后，PIC 将执行第 111 行的下一条指令。

```
第 111 行 maxclk = 1;
```

这将使“clk”引脚置高，这是 Max7219 将 DIN 引脚的数据锁存到 7219 内部寄存器的信号。请注意，此时，这将是 7219 内部 16 位数据寄存器的 MSB（最高有效位，位 15）。

现在 PIC 返回到第 107 行，在此处递增“n”中的值。现在 n = 1，仍然小于 8，因此 PIC 转到第 109 行，在此处将“clk”线重置为逻辑“0”。

现在，当我们执行第 110 行的指令时，“info”中的数据左移一位。这意味着逻辑 AND 运算如表 5-2 所示。

表 5-2



n = 1 时的逻辑与运算

|   | 位 7 | 位 6 | 位 5 | 位 4 | 位 3 | 位 2 | 位 1 | 位 0 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 移位后的信息 | 1 | 1 | 0 | 0 | 1 | 1 | 0 | 0 |
| 0x80 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 结果 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

这一次，与运算产生了一个真值，这意味着引脚“maxin”被置为逻辑‘1’。这也意味着 7219 上 DIN 引脚的逻辑被置为逻辑‘1’。现在，当 PIC 将“clk”置为高电平时，如同第 111 行一样，7219 锁存了逻辑‘1’，但这次是锁存到 7219 内部数据寄存器的第 14 位。此循环重复进行，直到 n = 8。最终结果是，7129 数据寄存器的第 15 位到第 8 位将包含与加载到变量 info 中相同的数据。在本例中，它将为：

```
0b01100110xxxxxxxx
```

请注意，剩余的 8 个低位尚未加载。

因此，这条指令会将一个字节的数据拆分成 8 个单独的位，并一次一位地发送到 7219 的 DIN 引脚。这是一条非常复杂的指令，需要详细解释其工作原理。希望你能轻松理解这个解释。

```
第 114 行 void maxWrite(char add,char data)
```

这建立了一个子程序，用于向 7219 写入两个字节的数据。它期望 PIC 向该子程序发送两个字节的信息。这些信息将被加载到两个局部变量“add”和“data”中。

第一个变量“add”将是“data”要写入的控制寄存器的地址（如果该信息用于控制命令）。然而，如果该信息是要显示的字符，那么“add”将是矩阵的“行”号。如果我们向 7219 发送命令，那么“data”将是我们要发送的命令。但是，如果我们发送一个字符，那么“data”将是列号。

```
第 116 行 maxload = 0;
```

这将“maxload”引脚上的逻辑设置为逻辑‘0’。这是为了让 7216 的加载引脚准备好变为逻辑‘1’，而逻辑‘1’是向 7219 锁存完整的 16 位并使其响应的信号。

```
第 117 行 sendByte (add);
```

这将调用子程序“sendByte”，向 7219 发送所需两个字节中的第一个字节。它发送的是调用“maxWrite”子程序时加载到变量“add”中的信息。我们已经了解了子程序“sendByte”如何将一个字节拆分成 8 个单独的位并将它们发送到 7219。这将是高字节。

```
第 118 行 sendByte (data);
```

这将第二次调用子程序“sendByte”，向 7219 发送所需两个字节中的第二个字节。它发送的是调用“maxWrite”子程序时加载到变量“data”中的信息。这再次使用了子程序“sendByte”。这次，它将是低字节。

通过这两条指令，我们可以向 7219 发送完整的 16 位命令指令或“待显示数据指令”。

```
第 119 行 maxload = 1;
```

这将 7219 的“maxload”引脚上的逻辑设置为逻辑‘1’。这是使 7219 锁存这 16 位到寄存器并对其进行响应所需的操作。

```
第 121 行 void maxSetup ()
```

这建立了一个子程序，用于发送命令，按照我们想要的方式设置 Max7219。

第 123–127 行发送以下操作的命令：

*   设置 7219 以禁用译码

*   设置为最大亮度

*   设置为扫描所有输入

*   设置为使用正常操作

*   不进行测试操作

这五个子程序调用发送两个字节。第一个是要写入的特定寄存器的地址。第二个是特定命令的二进制值。

第 129–145 行创建主循环并照常设置 PIC。

```
第 146 行 maxSetup ();
```

这是程序的第一个实际操作，即调用设置子程序并根据该子程序设置 7219。

```
第 147 行 while (1)
```

这建立了一个“无限循环”，使得 PIC 不会再次执行第 131–146 行的指令。

第 149–157 行调用子程序“maxWrite”，并发送信息以在点阵上显示符号“H”。

```
第 158 行 delay (60);
```

这仅创建了大约两秒的延迟。

第 159–168 行对符号“W”执行相同操作。

```
第 169 行 nzero;
```

这是第 26 行定义的短语。PIC 现在将执行该行中列出的指令，这些指令将符号 0 发送到显示器。

第 170–178 行对数字 1、2、3 和 4 执行相同操作，但每个数字之间有两秒的延迟。

```
第 179 行 for (row = 0; row < 62; row  ++)
```

这建立了一个外层循环，用于访问在第 32 行到第 96 行之间创建的二维数组“show”。

```
第 181 行 for(col = 0; col < 9; col++)
```

这建立了内层循环，用于访问数组“show”中每一行的各列。

```
第 183 行 maxWrite( col, show[row][col]);
```

这访问数组“show”并将信息发送给子程序“maxWrite”。“row”的值从 0 变化到 62，因此访问数组中的所有行。“col”的值从 0 变化到 9，这样当“row”值从 0 变化到 62 时，PIC 可以访问数组中的每一列。

第 183 行发送“col”编号，以控制我们正在写入矩阵显示器中的哪一列。然后，通过“show[row][col]”，它选择数组“show”中的哪个字节将显示在矩阵显示器的当前列上。当 PIC 循环执行内层循环时，“row”编号最初保持为 0，而“col”编号递增直到达到值 9。这确保了 PIC 检索到要在矩阵显示器上显示的第一个字符的 9 个字节数据。然后 PIC 进入外层循环，将“row”的值递增到 1。PIC 然后重复内层循环，从数组“show”中获取 9 个字节来显示下一个字符。然后 PIC 返回到第 179 行，并重复整个过程 62 次。通过这种方式，PIC 可以循环遍历数组中的所有行，从而从数组“show”的所有 62 行中获取所有 9 个字节。

```
第 185 行 delay (60);
```

这在显示每个字符之间调用两秒的延迟。

希望你能理解对这个程序的分析，因为它是一个相当复杂的程序，涵盖了一些新的且具有挑战性的概念。

## 控制四个 64 位点阵板

在接下来的这个程序中，我们将研究如何一起控制四个这样的点阵板。这样我们就可以显示由四个字符组成的消息。然后，我们将扩展这个程序，以创建一种滚动类型的消息，该消息可以在任意数量的单词中使用超过四个字符。

这个新矩阵程序的程序清单如代码清单 5-2 所示。


```c
1  /* 文件: 64BitMatrixCaseSmallProg.c
2  作者: H. H. Ward
3  使用 7219 矩阵控制器控制四个矩阵板
4  创建于 2021 年 10 月 1 日, 16:36
5  */
6  #include 
7  #include 
8  #define decodeModeReg       0b00001001
9  #define intensityReg        0b00001010
10  #define scanLimitReg        0b00001011
11  #define shutdownReg         0b00001100
12  #define displayTestReg      0b00001111
13  #define disableDecode       0b00000000
14  #define codeB0              0b00000001
15  #define codeB4              0b00001111
16  #define codeB8              0b11111111
17  #define brightMax           0b00001111
18  #define brightMin           0b00000001
19  #define scanAll             0b00000111
20  #define normalOperation     0b00000001
21  #define shutdown            0b00000000
22  #define noTest              0b00000000
23  #define maxin               _RA0
24  #define maxload             _RA1
25  #define maxclk              _RA2
26  #define nzero       maxWrite (0,0x00); maxWrite(1,0x08); maxWrite(2,0x14); maxWrite(3,0x22); maxWrite(4,0x26); maxWrite(5,0x2A); maxWrite(6,0x32); maxWrite(7,0x14); maxWrite(8,0x08);
27  #define none        maxWrite (0,0x00); maxWrite (1,0x08); maxWrite (2,0x18); maxWrite (3,0x28); maxWrite (4,0x08); maxWrite (5,0x08); maxWrite (6,0x08); maxWrite (7,0x08); maxWrite (8,0x3E);
28  #define ntwo        maxWrite (0,0x00); maxWrite(1,0x1C); maxWrite(2,0x22); maxWrite(3,0x22); maxWrite(4,0x02); maxWrite(5,0x3C); maxWrite(6,0x20); maxWrite(7,0x20); maxWrite(8,0x3E);
29  #define nthree      maxWrite (0,0x00); maxWrite (1,0x38); maxWrite (2,0x04); maxWrite (3,0x04); maxWrite (4,0x04); maxWrite (5,0x1C); maxWrite (6,0x04); maxWrite(7,0x04); maxWrite(8,0x38);
30  #define nfour       maxWrite (0,0x00); maxWrite (1,0x04); maxWrite (2,0x0C); maxWrite (3,0x14); maxWrite (4,0x24); maxWrite (5,0x7C); maxWrite (6,0x04); maxWrite (7,0x04); maxWrite (8,0x3F);
31  #define nfive       maxWrite (0,0x00); maxWrite (1,0x7C); maxWrite (2,0x40); maxWrite (3,0x40); maxWrite (4,0x40); maxWrite (5,0x7C); maxWrite (6,0x04); maxWrite (7,0x04); maxWrite (8,0x7C);
32  #define nsix        maxWrite (0,0x00); maxWrite (1,0x7C); maxWrite (2,0x40); maxWrite (3,0x40); maxWrite (4,0x40); maxWrite (5,0x7C); maxWrite (6,0x44); maxWrite (7,0x44); maxWrite (8,0x7C);
33  #define nseven      maxWrite (0,0x00); maxWrite (1,0xFF); maxWrite (2,0x02); maxWrite (3,0x04); maxWrite (4,0x08); maxWrite (5,0x10); maxWrite (6,0x20); maxWrite (7,0x40); maxWrite (8,0x80);
34  #define neight      maxWrite (0,0x00); maxWrite (1,0x1C); maxWrite (2,0x22); maxWrite (3,0x22); maxWrite (4,0x22); maxWrite (5,0x1C); maxWrite (6,0x22); maxWrite (7,0x22); maxWrite (8,0x1C);
35  #define nnine       maxWrite (0,0x00); maxWrite (1,0x1C); maxWrite (2,0x22); maxWrite (3,0x22); maxWrite (4,0x22); maxWrite (5,0x1E); maxWrite (6,0x02); maxWrite (7,0x02); maxWrite (8,0x02);
36  #define letA        maxWrite (0,0x00); maxWrite (1,0x10); maxWrite (2,0x28); maxWrite (3,0x44); maxWrite (4,0x44); maxWrite (5,0x7C); maxWrite (6,0x44); maxWrite (7,0x44); maxWrite (8,0x44);
37  #define letB        maxWrite (0,0x00); maxWrite (1,0x70); maxWrite (2,0x48); maxWrite (3,0x48); maxWrite (4,0x70); maxWrite (5,0x48); maxWrite (6,0x44); maxWrite (7,0x44); maxWrite (8,0x78);
38  #define letC        maxWrite (0,0x00); maxWrite (1,0x1C); maxWrite (2,0x20); maxWrite (3,0x40); maxWrite (4,0x40); maxWrite (5,0x40); maxWrite (6,0x20); maxWrite (7,0x1C); maxWrite (8,0x00);
39  #define letD        maxWrite (0,0x00); maxWrite (1,0x70); maxWrite (2,0x48); maxWrite (3,0x44); maxWrite (4,0x44); maxWrite (5,0x44); maxWrite (6,0x48); maxWrite (7,0x70); maxWrite (8,0x00);
40  #define letE        maxWrite (0,0x00); maxWrite (1,0x78); maxWrite (2,0x40); maxWrite (3,0x40); maxWrite (4,0x70); maxWrite (5,0x40); maxWrite (6,0x40); maxWrite (7,0x78); maxWrite (8,0x00);
41  #define letF        maxWrite (0,0x00); maxWrite (1,0x78); maxWrite (2,0x40); maxWrite (3,0x40); maxWrite (4,0x70); maxWrite (5,0x40); maxWrite (6,0x40); maxWrite (7,0x40); maxWrite (8,0x00);
42  #define letG        maxWrite (0,0x00); maxWrite (1,0x38); maxWrite (2,0x44); maxWrite (3,0x40); maxWrite (4,0x58); maxWrite (5,0x44); maxWrite (6,0x44); maxWrite (7,0x38); maxWrite (8,0x00);
43  #define letH        maxWrite (0,0x00); maxWrite (1,0x44); maxWrite (2,0x44); maxWrite (3,0x44); maxWrite (4,0x7C); maxWrite (5,0x44); maxWrite (6,0x44); maxWrite (7,0x44); maxWrite (8,0x00);
44  #define letI        maxWrite (0,0x00); maxWrite (1,0x7C); maxWrite (2,0x10); maxWrite (3,0x10); maxWrite (4,0x10); maxWrite (5,0x10); maxWrite (6,0x10); maxWrite (7,0x7C); maxWrite (8,0x00);
45  #define letJ        maxWrite (0,0x00); maxWrite (1,0x00); maxWrite (2,0x3E); maxWrite (3,0x08); maxWrite (4,0x08); maxWrite (5,0x08); maxWrite (6,0x48); maxWrite (7,0x38); maxWrite (8,0x10);
46  #define letK        maxWrite (0,0x00); maxWrite (1,0x44); maxWrite (2,0x48); maxWrite (3,0x50); maxWrite (4,0x60); maxWrite (5,0x50); maxWrite (6,0x48); maxWrite (7,0x44); maxWrite (8,0x00);
47  #define letL        maxWrite (0,0x00); maxWrite (1,0x70); maxWrite (2,0x20); maxWrite (3,0x20); maxWrite (4,0x20); maxWrite (5,0x20); maxWrite (6,0x22); maxWrite (7,0x3C); maxWrite (8,0x00);
48  #define letM        maxWrite (0,0x00); maxWrite (1,0x41); maxWrite (2,0x63); maxWrite (3,0x55); maxWrite (4,0x49); maxWrite (5,0x41); maxWrite (6,0x41); maxWrite (7,0x41); maxWrite (8,0x00);
49  #define letN        maxWrite (0,0x00); maxWrite (1,0x42); maxWrite (2,0x62); maxWrite (3,0x52); maxWrite (4,0x4A); maxWrite (5,0x46); maxWrite (6,0x42); maxWrite (7,0x42); maxWrite (8,0x00);
50  #define letO        maxWrite (0,0x00); maxWrite (1,0x18); maxWrite (2,0x24); maxWrite (3,0x42); maxWrite (4,0x42); maxWrite (5,0x42); maxWrite (6,0x24); maxWrite (7,0x18); maxWrite (8,0x00);
51  #define letP        maxWrite (0,0x00); maxWrite (1,0xF8); maxWrite (2,0x44); maxWrite (3,0x44); maxWrite (4,0x78); maxWrite (5,0x40); maxWrite (6,0x40); maxWrite (7,0xE0); maxWrite (8,0x00);
52  #define letQ        maxWrite (0,0x00); maxWrite (1,0x18); maxWrite (2,0x24); maxWrite (3,0x42); maxWrite (4,0x42); maxWrite (5,0x42); maxWrite (6,0x24); maxWrite (7,0x1C); maxWrite (8,0x02);
53  #define letR        maxWrite (0,0x00); maxWrite (1,0xF0); maxWrite (2,0x48); maxWrite (3,0x44); maxWrite (4,0x48); maxWrite (5,0x70); maxWrite (6,0x50); maxWrite (7,0x48); maxWrite (8,0xE4);
54  #define letS        maxWrite (0,0x00); maxWrite (1,0x30); maxWrite (2,0x48); maxWrite (3,0x40); maxWrite (4,0x30); maxWrite (5,0x08); maxWrite (6,0x48); maxWrite (7,0x30); maxWrite (8,0x00);
55  #define letT        maxWrite (0,0x00); maxWrite (1,0x7C); maxWrite (2,0x94); maxWrite (3,0x10); maxWrite (4,0x10); maxWrite (5,0x10); maxWrite (6,0x10); maxWrite (7,0x38); maxWrite (8,0x00);
56  #define letU        maxWrite (0,0x00); maxWrite (1,0xE4); maxWrite (2,0x64); maxWrite (3,0x64); maxWrite (4,0x64); maxWrite (5,0x64); maxWrite (6,0x24); maxWrite (7,0x18); maxWrite (8,0x00);
57  #define letV        maxWrite (0,0x00); maxWrite (1,0x41); maxWrite (2,0x41); maxWrite (3,0x22); maxWrite (4,0x22); maxWrite (5,0x14); maxWrite (6,0x14); maxWrite (7,0x08); maxWrite (8,0x00);
58  #define letW        maxWrite (0,0x00); maxWrite (1,0x81); maxWrite (2,0x81); maxWrite (3,0x42); maxWrite (4,0x5A); maxWrite (5,0x24); maxWrite (6,0x24); maxWrite (7,0x24); maxWrite (8,0x00);
59  #define letX        maxWrite (0,0x00); maxWrite (1,0x82); maxWrite (2,0x44); maxWrite (3,0x28); maxWrite (4,0x10); maxWrite (5,0x28); maxWrite (6,0x44); maxWrite (7,0x82); maxWrite (8,0x00);
60  #define letY        maxWrite (0,0x00); maxWrite (1,0x82); maxWrite (2,0x44); maxWrite (3,0x28); maxWrite (4,0x10); maxWrite (5,0x20); maxWrite (6,0x40); maxWrite (7,0x80); maxWrite (8,0x00);
61  #define letZ        maxWrite (0,0x00); maxWrite (1,0xFE); maxWrite (2,0x04); maxWrite (3,0x08); maxWrite (4,0x10); maxWrite (5,0x20); maxWrite (6,0x40); maxWrite (7,0xFE); maxWrite (8,0x00);
62  #define sma         maxWrite (0,0x00); maxWrite (1,0x38); maxWrite (2,0x44); maxWrite (3,0x04); maxWrite (4,0x04); maxWrite (5,0x3C); maxWrite (6,0x44); maxWrite (7,0x44); maxWrite (8,0x3F);
63  #define smb         maxWrite (0,0x00); maxWrite (1,0x40); maxWrite (2,0x40); maxWrite (3,0x40); maxWrite (4,0x40); maxWrite (5,0x78); maxWrite (6,0x44); maxWrite (7,0x44); maxWrite (8,0x78);
64  #define smc         maxWrite (0,0x00); maxWrite (1,0x00); maxWrite (2,0x00); maxWrite (3,0x00); maxWrite (4,0x1C); maxWrite (5,0x20); maxWrite (6,0x20); maxWrite (7,0x20); maxWrite (8,0x1C);
65  #define smd         maxWrite (0,0X00); maxWrite (1,0x04); maxWrite (2,0x04); maxWrite (3,0x04); maxWrite (4,0x04); maxWrite (5,0x3C); maxWrite (6,0x44); maxWrite (7,0x44); maxWrite (8,0x3C);
66  #define sme         maxWrite (0,0x00); maxWrite (1,0x00); maxWrite (2,0x1C); maxWrite (3,0x22); maxWrite (4,0x42); maxWrite (5,0x7C); maxWrite (6,0x40); maxWrite (7,0x20); maxWrite (8,0x1E);
67  #define smf         maxWrite (0,0x00); maxWrite (1,0x00); maxWrite (2,0x0C); maxWrite (3,0x10); maxWrite (4,0x10); maxWrite (5,0x38); maxWrite (6,0x10); maxWrite (7,0x10); maxWrite (8,0x38);
68  Write (0,0x00); maxWrite (1,0x00); maxWrite (2,0x1E); maxWrite (3,0x24); maxWrite (4,0x24); maxWrite (5,0x3C); maxWrite (6,0x04); maxWrite (7,0x24); maxWrite (8,0x18);
69  #define smh         maxWrite (0,0x00); maxWrite (1,0x00); maxWrite (2,0x00); maxWrite (3,0x20); maxWrite (4,0x20); maxWrite (5,0x20); maxWrite (6,0x38); maxWrite (7,0x24); maxWrite (8,0x24);
70  #define smi         maxWrite (0,0x00); maxWrite (1,0x00); maxWrite (2,0x00); maxWrite (3,0x10); maxWrite (4,0x00); maxWrite (5,0x30); maxWrite (6,0x10); maxWrite (7,0x10); maxWrite (8,0x38);
71  #define smj         maxWrite (0,0x00); maxWrite (1,0x00); maxWrite (2,0x00); maxWrite (3,0x04); maxWrite (4,0x00); maxWrite (5,0x1C); maxWrite (6,0x04); maxWrite (7,0x04); maxWrite (8,0x1C);
72  #define smk         maxWrite (0,0x00); maxWrite (1,0x00); maxWrite (2,0x20); maxWrite (3,0x20); maxWrite (4,0x24); maxWrite (5,0x28); maxWrite (6,0x30); maxWrite (7,0x28); maxWrite (8,0x00);
73  #define sml         maxWrite (0,0x00); maxWrite (1,0x00); maxWrite (2,0x00); maxWrite (3,0x00); maxWrite (4,0x10); maxWrite (5,0x10); maxWrite (6,0x10); maxWrite (7,0x10); maxWrite (8,0x3C);
74  #define smm         maxWrite (0,0x00); maxWrite (1,0x00); maxWrite (2,0x00); maxWrite (3,0x00); maxWrite (4,0x40); maxWrite (5,0x68); maxWrite (6,0x54); maxWrite (7,0x54); maxWrite (8,0x54);
75  #define smn         maxWrite (0,0x00); maxWrite (1,0x00); maxWrite (2,0x00); maxWrite (3,0x00); maxWrite (4,0x40); maxWrite (5,0x70); maxWrite (6,0x48); maxWrite (7,0x48); maxWrite (8,0x48);
76  #define smo         maxWrite (0,0x00); maxWrite (1,0x00); maxWrite (2,0x00); maxWrite (3,0x00); maxWrite (4,0x38); maxWrite (5,0x44); maxWrite (6,0x44); maxWrite (7,0x44); maxWrite (8,0x38);
77  #define smp         maxWrite (0,0x00); maxWrite (1,0x00); maxWrite (2,0x00); maxWrite (3,0x00); maxWrite (4,0x38); maxWrite (5,0x24); maxWrite (6,0x38); maxWrite (7,0x20); maxWrite (8,0x70);
78  #define smq         maxWrite (0,0x00); maxWrite (1,0x00); maxWrite (2,0x00); maxWrite (3,0x38); maxWrite (4,0x48); maxWrite (5,0x48); maxWrite (6,0x38); maxWrite (7,0x08); maxWrite (8,0x3C);
79  #define smr         maxWrite (0,0x00); maxWrite (1,0x00); maxWrite (2,0x00); maxWrite (3,0x00); maxWrite (4,0x58); maxWrite (5,0x20); maxWrite (6,0x20); maxWrite (7,0x20); maxWrite (8,0x78);
80  #define sms         maxWrite (0,0x00); maxWrite (1,0x00); maxWrite (2,0x00); maxWrite (3,0x18); maxWrite (4,0x24); maxWrite (5,0x20); maxWrite (6,0x18); maxWrite (7,0x04); maxWrite (8,0x38);
81  #define smt         maxWrite (0,0x00); maxWrite (1,0x00); maxWrite (2,0x00); maxWrite (3,0x20); maxWrite (4,0x20); maxWrite (5,0x78); maxWrite (6,0x20); maxWrite (7,0x20); maxWrite (8,0x38);
82  #define smu         maxWrite (0,0x00); maxWrite (1,0x00); maxWrite (2,0x00); maxWrite (3,0x00); maxWrite (4,0x00); maxWrite (5,0x64); maxWrite (6,0x24); maxWrite (7,0x24); maxWrite (8,0x1A);
83  #define smv         maxWrite (0,0x00); maxWrite (1,0x00); maxWrite (2,0x00); maxWrite (3,0x00); maxWrite (4,0x63); maxWrite (5,0x22); maxWrite (6,0x22); maxWrite (7,0x14); maxWrite (8,0x08);
84  #define smw         maxWrite (0,0x00); maxWrite (1,0x00); maxWrite (2,0x00); maxWrite (3,0x00); maxWrite (4,0x80); maxWrite (5,0x49); maxWrite (6,0x49); maxWrite (7,0x55); maxWrite (8,0x22);
85  #define smx         maxWrite (0,0x00); maxWrite (1,0x00); maxWrite (2,0x00); maxWrite (3,0x00); maxWrite (4,0x42); maxWrite (5,0x24); maxWrite (6,0x18); maxWrite (7,0x24); maxWrite (8,0x42);
86  #define smy         maxWrite (0,0x00); maxWrite (1,0x00); maxWrite (2,0x00); maxWrite (3,0x00); maxWrite (4,0x22); maxWrite (5,0x14); maxWrite (6,0x08); maxWrite (7,0x10); maxWrite (8,0x20);
87  #define smz         maxWrite (0,0x00); maxWrite (1,0x00); maxWrite (2,0x00); maxWrite (3,0x00); maxWrite (4,0x3E); maxWrite (5,0x04); maxWrite (6,0x08); maxWrite (7,0x10); maxWrite (8,0x3E);
88  unsigned char n, row, col,display, rdatain;
89  void delay (unsigned char t)
90  {
91  for (n = 0; n < t; n ++)
92  {
93  TMR1 = 0;
94  while (TMR1 < 35050);
95  }
96  }
97  void sendByte(char info)
98  {
99  for(n = 0 ; n < 8 ; n ++ )
100  {
101  maxclk = 0;
102  maxin = ( (info << n) & 0x80 ) ? 1 : 0; //逐位发送至 MAX，先发送字节的最高位。此测试用于判断该位与 0X80 相与后是否为真。若为真，则该位为'1'，否则为'0'
103  maxclk = 1;
104  }
105  }
106  void maxWrite(char add,char data)
107  {
108  switch (display)
109  {
110  case 0:
111  {
112  maxload = 0;
113  sendByte(add);
114  sendByte(data);
115  sendByte(0x00);
116  sendByte(0x00);
117  sendByte(0x00);
118  sendByte(0x00);
119  sendByte(0x00);
120  sendByte(0x00);
121  maxload = 1;
122  break;
123  }
124  case 1:
125  {
126  maxload = 0;
127  sendByte(0x00);
128  sendByte(0x00);
129  sendByte(add);
130  sendByte(data);
131  sendByte(0x00);
132  sendByte(0x00);
133  sendByte(0x00);
134  sendByte(0x00);
135  maxload = 1;
136  break;
137  }
138  case 2:
139  {
140  maxload = 0;
141  sendByte(0x00);
142  sendByte(0x00);
143  sendByte(0x00);
144  sendByte(0x00);
145  sendByte(add);
146  sendByte(data);
147  sendByte(0x00);
148  sendByte(0x00);
149  maxload = 1;
150  break;
151  }
152  case 3:
153  {
154  maxload = 0;
155  sendByte(0x00);
156  sendByte(0x00);
157  sendByte(0x00);
158  sendByte(0x00);
159  sendByte(0x00);
160  sendByte(0x00);
161  sendByte(add);
162  sendByte(data);
163  maxload = 1;
164  break;
165  }
166  }
167  }
168  void gotdata (unsigned char rdata, unsigned char dn)
169  {
170  switch (rdata)
171  {
172  case 48:
173  {
174  display = dn;
175  nzero;
176  delay(16);
177  break;
178  }
179  case 49:
180  {
181  display = dn;
182  none;
183  delay(16);
184  break;
185  }
186  case 50:
187  {
188  display = dn;
189  ntwo;
190  delay(16);
191  break;
192  }
193  case 51:
194  {
195  display = dn;
196  nthree;
197  delay(16);
198  break;
199  }
200  case 52:
201  {
202  display = dn;
203  nfour;
204  delay(16);
205  break;
206  }
207  case 53:
208  {
209  display = dn;
210  nfive;
211  delay(16);
212  break;
213  }
214  case 54:
215  {
216  display = dn;
217  nsix;
218  delay(16);
219  break;
220  }
221  case 55:
222  {
223  display = dn;
224  nseven;
225  delay(16);
226  break;
227  }
228  case 56:
229  {
230  display = dn;
231  neight;
232  delay(16);
233  break;
234  }
235  case 57:
236  {
237  display = dn;
238  nnine;
239  delay(16);
240  break;
241  }
242  case 101:
243  {
244  display = dn;
245  letA;
246  delay(16);
247  break;
248  }
249  case 102:
250  {
251  display = dn;
252  letB;
253  delay(16);
254  break;
255  }
256  case 103:
257  {
258  display = dn;
259  letC;
260  delay(16);
261  break;
262  }
263  case 104:
264  {
265  display = dn;
266  letD;
267  delay(16);
268  break;
269  }
270  case 105:
271  {
272  display = dn;
273  letE;
274  delay(16);
275  break;
276  }
277  case 106:
278  {
279  display = dn;
280  letF;
281  delay(16);
282  break;
283  }
284  case 107:
285  {
286  display = dn;
287  letG;
288  delay(16);
289  break;
290  }
291  case 110:
292  {
293  display = dn;
294  letH;
295  delay(16);
296  break;
297  }
298  case 111:
299  {
300  display = dn;
301  letI;
302  delay(16);
303  break;
304  case 112:
305  {
306  display = dn;
307  letJ;
308  delay(16);
309  break;
310  }
311  case 113:
312  {
313  display = dn;
314  letK;
315  delay(16);
316  break;
317  }
318  case 114:
319  {
320  display = dn;
321  letL;
322  delay(16);
323  break;
324  }
325  case 115:
326  {
327  display = dn;
328  letM;
329  delay(16);
330  break;
331  }
332  case 116:
333  {
334  display = dn;
335  letN;
336  delay(16);
337  break;
338  }
339  case 117:
340  {
341  display = dn;
342  letO;
343  delay(16);
344  break;
345  }
346  case 120:
347  {
348  display = dn;
349  letP;
350  delay(16);
351  break;
352  }
353  case 121:
354  {
355  display = dn;
356  letQ;
357  delay(16);
358  break;
359  }
360  case 122:
361  {
362  display = dn;
363  letR;
364  delay(16);
365  break;
366  }
367  case 123:
368  {
369  display = dn;
370  letS;
371  delay(16);
372  break;
373  }
374  case 124:
375  {
376  display = dn;
377  letT;
378  delay(16);
379  break;
380  }
381  case 125:
382  {
383  display = dn;
384  letU;
385  delay(16);
386  break;
387  }
388  case 126:
389  {
390  display = dn;
391  letV;
392  delay(16);
393  break;
394  }
395  case 127:
396  {
397  display = dn;
398  letW;
399  delay(16);
400  break;
401  }
402  case 130:
403  {
404  display = dn;
405  letX;
406  delay(16);
407  break;
408  }
409  case 131:
410  {
411  display = dn;
412  letY;
413  delay(16);
414  break;
415  }
416  case 132:
417  {
418  display = dn;
419  letZ;
420  delay(16);
421  break;
422  }
423  case 141:
424  {
425  display = dn;
426  sma;
427  delay(16);
428  break;
429  }
430  case 142:
431  {
432  display = dn;
433  smb;
434  delay(16);
435  break;
436  }
437  case 143:
438  {
439  display = dn;
440  smc;
441  delay(16);
442  break;
443  }
444  case 144:
445  {
446  display = dn;
447  smd;
448  delay(16);
449  break;
450  }
451  case 145:
452  {
453  display = dn;
454  sme;
455  delay(16);
456  break;
457  }
458  case 146:
459  {
460  display = dn;
461  smf;
462  delay(16);
463  break;
464  }
465  case 147:
466  {
467  display = dn;
468  smg;
469  delay(16);
470  break;
471  }
472  case 150:
473  {
474  display = dn;
475  smh;
476  delay(16);
477  break;
478  }
479  case 151:
480  {
481  display = dn;
482  smi;
483  delay(16);
484  break;
485  }
486  case 152:
487  {
488  display = dn;
489  smj;
490  delay(16);
491  break;
492  }
493  }
494  case 153:
495  {
496  display = dn;
497  smk;
498  delay(16);
499  break;
500  }
501  case 154:
502  {
503  display = dn;
504  sml;
505  delay(16);
506  break;
507  }
508  case 155:
509  {
510  display = dn;
511  smm;
512  delay(16);
513  break;
514  }
515  case 156:
516  {
517  display = dn;
518  smn;
519  delay(16);
520  break;
521  }
522  case 157:
523  {
524  display = dn;
525  smo;
526  delay(16);
527  break;
528  }
529  case 160:
530  {
531  display = dn;
532  smp;
533  delay(16);
534  break;
535  }
536  case 161:
537  {
538  display = dn;
539  smq;
540  delay(16);
541  break;
542  }
543  case 162:
544  {
545  display = dn;
546  smr;
547  delay(16);
548  break;
549  }
550  case 163:
551  {
552  display = dn;
553  sms;
554  delay(16);
555  break;
556  }
557  case 164:
558  {
559  display = dn;
560  smt;
561  delay(16);
562  break;
563  }
564  case 165:
565  {
566  display = dn;
567  smu;
568  delay(16);
569  break;
570  }
571  case 166:
572  {
573  display = dn;
574  smv;
575  delay(16);
576  break;
577  }
578  case 167:
579  {
580  display = dn;
581  smw;
582  delay(16);
583  break;
584  }
585  case 170:
586  {
587  display = dn;
588  smx;
589  delay(16);
590  break;
591  }
592  case 171:
593  {
594  display = dn;
595  smy;
596  delay(16);
597  break;
598  }
599  case 172:
600  {
601  display = dn;
602  smz;
603  delay(16);
604  break;
605  }
606  }
607  }
608  void maxSetup()
609  {
610  display = 0;
611  maxWrite(decodeModeReg,disableDecode);
612  maxWrite (intensityReg,brightMin);
613  maxWrite(scanLimitReg,scanAll);
614  maxWrite(shutdownReg,normalOperation);
615  maxWrite(displayTestReg,noTest);
616  display = 1;
617  maxWrite(decodeModeReg,disableDecode);
618  maxWrite (intensityReg,brightMin);
619  maxWrite(scanLimitReg,scanAll);
620  maxWrite(shutdownReg,normalOperation);
621  maxWrite(displayTestReg,noTest);
622  display = 2;
623  maxWrite(decodeModeReg,disableDecode);
624  maxWrite (intensityReg,brightMin);
625  maxWrite(scanLimitReg,scanAll);
626  maxWrite(shutdownReg,normalOperation);
627  maxWrite(displayTestReg,noTest);
628  display = 3;
629  maxWrite(decodeModeReg,disableDecode);
630  maxWrite (intensityReg,brightMin);
631  maxWrite(scanLimitReg,scanAll);
632  maxWrite(shutdownReg,normalOperation);
633  maxWrite(displayTestReg,noTest);
634  }
635  void mess1 ()
636  {
637  rdatain = 101;
638  gotdata (rdatain, 0);
639  rdatain = 102;
640  gotdata (rdatain, 1);
641  rdatain = 102;
642  gotdata (rdatain, 2);
643  rdatain = 101;
644  gotdata (rdatain, 3);
645  }
646  void mess2 ()
647  {
648  rdatain = 141;
649  gotdata (rdatain, 0);
650  rdatain = 142;
651  gotdata (rdatain, 1);
652  rdatain = 143;
653  gotdata (rdatain, 2);
654  rdatain = 144;
655  gotdata (rdatain, 3);
656  }
657  void main ()
658  {
659  // 设置定时器和端口
660  T1CON = 0x8030;
661  TRISA = 0x0080;
662  TRISB = 0x00FF;
663  TRISC = 0X00FF;
664  TRISD = 0X0000;
665  TRISE = 0x0000;
666  PORTA = 0;
667  PORTB = 0;
668  PORTC = 0;
669  PORTD = 0;
670  PORTE = 0;
671  AD1PCFG = 0XFFFF;
672  AD1CON1 = 0;
673  DDPCONbits.JTAGEN = 0;
674  maxSetup ();
675  rdatain  = 102;
676  while (1)
677  {
678      mess1 ();
679      delay(16);
680      mess2 ();
681      delay(16);
682  }
683  }
清单 5-2
四个点阵显示屏
```


控制哪个显示器显示正确字符的主要概念是：将数据发送到你希望显示当前字符的那个显示器，同时向其他三个显示器发送一个“无操作”控制指令。这样，只有一个显示器会发生变化，而其他三个显示器的显示内容保持不变。正是位于第 106 行声明的 `void maxWrite(char add,char data)` 子程序中，第 108 行到第 166 行之间的 `switch` 指令，控制了哪个显示器显示新字符，以及哪些显示器保持不变。为了帮助解释这个 `switch` 指令，我们将查看清单 5-2 中 `maxWrite` 子程序的一些指令。清单 5-3 中的部分代码列出了 `switch` 指令的第一个 `case`。用于确定 PIC 执行哪个 `case` 的关键变量是写在圆括号中的变量 `display`。

```
1  switch (display)
2  {
a  case 0:
b  {
i  maxload = 0;
ii  sendByte(add);
iii  sendByte(data);
iv  sendByte(0x00);
v  sendByte(0x00);
vi  sendByte(0x00);
vii  sendByte(0x00);
viii  sendByte(0x00);
ix  sendByte(0x00);
x  maxload = 1;
xi  break;
c  }
清单 5-3
Switch 和 Case 清单
```

## 清单 5-3 分析

```
第 1 行 switch (display)
```

这就是实际的 `switch` 指令。单词 `switch` 是一个关键字，因此在 IDE 编辑器中显示为蓝色。它允许程序员让 PIC 从下面列出的多个选项中进行切换或选择要执行的操作。为了使 PIC 能够选择要执行的操作，`switch` 指令需要一个数字来指示它从列出的 `case` 中选择哪一个。这就是为什么圆括号中包含一个全局变量的名称，在本例中为 `display`，该变量将包含 PIC 必须执行的选择编号。

```
第 2 行 {
```

这是左花括号，用于定义此 `switch` 指令的范围。

```
第 a 行. case 0:
```

这里使用了另一个指令，即 `case`，它与 `switch` 指令配合使用。这两个指令相辅相成，共同创建了这个选择列表。`case` 指令列出了当发送给 `switch` 指令的相关变量（即变量 `display`）的值与该 `case` 指令旁的值相同时必须执行的操作。在此例中，如果变量 `display` 中的值为数字 `0`，那么 PIC 必须执行后续左花括号和右花括号范围内列出的指令。请注意 `case` 指令末尾的冒号 `:`。

```
第 b 行. {
```

这是 `case 0` 的左花括号。

```
第 i 行. maxload = 0;
```

这将此输入引脚的逻辑电平发送给 7219，使其变为低电平——准备在完整的 16 位数据发送给 7219 后，再将其拉高。

```
第 ii 行 sendByte(add);
```

这会调用子程序 `sendByte`，并发送变量 `add` 中的值。

当主程序调用 `maxWrite(char add,char data)` 子程序时，它会向该子程序发送两个值。这个特定的子程序在第 608 行的 `maxSetUp` 子程序中被使用。对 `maxWrite` 子程序的第一次调用在第 612 行，调用语句为 `maxWrite(decodeModeReg,disableDecode);`。这用于设置 7219，发送给子程序的第一个变量是 `decodeModeReg`。该变量包含我们要写入的寄存器的实际地址。这个值将被加载到第一个局部变量 `add` 中。在此调用指令中，发送给子程序的第二个变量是 `disableDecode`。该变量包含在第 8 行定义的二进制值。这个值将被复制到局部变量 `data` 中。在此第一次调用指令之前，变量 `display` 的值被设置为 `0`。这发生在第 610 行。`display` 中的这个值在此 `switch 和 case` 指令中被用来确保我们将这两个局部变量发送给第一个显示器。请参见本清单 5-3 分析中的第 ii 行和第 iii 行。

```
第 iii 行 sendByte(data);
```

现在第二次调用 `sendByte` 子程序，但这次发送的是该地址线上 LED 的数据。请注意，由于 `display` 变量没有改变，因此只有显示器 0 会受到影响。

第 iv 行到第 ix 行向其他三个显示器发送“无变化”指令和零数据。

```
第 x 行 maxLoad = 1;
```

这将引脚上的逻辑电平拉高至逻辑 `1`，这是通知 7219 将数据锁存到其内部的信号。

```
第 xi 行 break;
```

这是让 PIC 跳出当前 `case` 和 `switch` 指令，并返回到主程序的指令。

我希望，当你检查其他 `case` 指令时，会发现正是变量 `add` 和 `data` 的放置位置，决定了四个显示器中哪一个会改变其显示内容并显示正确的数据。在阅读程序清单的指令时，我们将进行更多的分析。

此 `switch` 指令（第 108-166 行）中的四个 `case` 选择用于按照我们想要的格式设置四个显示器。



## 清单 5-2 分析

第 1–5 行是常规注释。

第 6 行和第 7 行是常规的包含文件。

第 8–22 行定义了命令短语及其对应的 7219 二进制数。

第 23–25 行将控制引脚分配给 PIC。

第 26–35 行定义了在矩阵上显示字符“nzero”到“nnine”（即数字 0–9）的短语和指令集。

第 36–61 行定义了在矩阵上显示字符“letA”到“letZ”的短语和指令集。

第 62–87 行定义了在矩阵上显示字符“sma”到“smz”的短语和指令集。

通过这种方式，我创建了宏，用于在点阵显示屏上显示字符 0–9 以及所有大写和小写字母。

```
第 88 行 unsigned char n, row, col,display, rdatain;
```

这只是创建了程序中将要使用的全局变量。

第 89–96 行创建了分辨率约为 250ms 的变量 delay。

第 97–105 行创建了我们在清单 5-1 中见过的“sendByte”子程序。

```
第 106 行 void maxWrite(char add,char data)
```

这创建了一个新的子程序，用于控制向四个矩阵显示屏中的哪一个写入什么内容。该子程序的指令列在第 107 行和第 167 行之间的左、右花括号内。

```
第 108 行 switch (display)
```

这设置了我们之前见过的 switch 和 case 指令。该 switch 指令使用第 109 行到第 166 行之间的指令来设置四个矩阵显示屏。

```
第 168 行 void gotdata (unsigned char rdata, unsigned char dn)
```

这创建了子程序“gotdata”，它使用第 168 行到第 607 行之间的指令。我们将在查看子程序“mess1”时再回到这个子程序。

```
第 608 行 void maxSetup()
```

这创建了一个子程序，用于使用适当的命令对点阵进行初始设置。

```
第 610 行 display = 0;
```

这将变量“display”加载为值“0”。正是变量“display”的内容使得 PIC 在第 106 行的子程序“maxWrite(char add,char data)”内部的 switch 指令中选择相应的 case 语句。这使得 PIC 选择“case”0。

```
第 611 行 maxWrite(decodeModeReg,disableDecode);
```

这将发送由短语 decodeModeReg 和 disableDecode 定义的两个字节。这些短语在第 8 行和第 13 行定义。“decodeModeReg”是我们想要向其写入命令的第一个控制寄存器的地址。“disableDecode”是我们想要写入该寄存器的命令。

第 612–615 行将其他四个命令发送到我们需要写入的其他四个控制寄存器。注意，变量“display”中的值为 0。这五个控制命令将被发送到第一个显示屏。

```
第 616 行 display = 1;
```

这将变量“display”加载为值“1”。这样我们就可以将相同的五个命令写入第二个显示屏。

第 617–634 行将相同的五个命令发送到其余的矩阵显示屏。通过这种方式，所有四个显示屏都以相同的方式设置。它们现在都已准备好接收要显示的字符。

```
第 635 行 void mess1 ()
```

这将创建一个子程序，用于将第一条消息发送到四个矩阵显示屏。

```
第 637 行 rdatain = 101;
```

这将变量“rdatain”加载为值 101。按照设计，这是字符“A”的十进制 ASCII 码。我使用变量“rdatain”来让 PIC 选择它将在子程序“gotdata”内设置的“switch”指令中执行哪个“case”语句。

```
第 638 行 gotdata (rdatain, 0);
```

这将调用子程序“gotdata”，并将两个值“rdatain”和“0”发送给该子程序。在程序的这一时刻，变量“rdatain”中的值是 101。这使得 PIC 选择“case 101:”，该 case 位于第 242 行。在这里，PIC 执行以下指令：

```
第 244 行 display = dn;
```

这将变量“display”加载为调用此子程序时加载到局部变量“dn”中的值。在程序的这一点上，变量“dn”将被加载为“0”。

```
第 245 行 letA;
```

这是第 36 行的宏“letA”。这将使 PIC 执行该行上的九条指令。通过这种方式，PIC 现在将调用子程序“maxWrite”，并发送 9 个字节以在点阵上显示字母“A”。注意，由于变量“display”当前包含值“0”，因此该字符将显示在第一个矩阵上。其他三个矩阵不会改变，无论它们之前显示的是什么。

在显示屏上显示字符“A”后，PIC 返回到第 246 行。

```
第 246 行 delay(16);
```

这只是调用子程序“delay”并创建一个四秒的延迟。这是为了让我们能够看到显示内容。

```
第 247 行 break;
```

这使得 PIC 跳出 switch 指令中列出的指令，并返回到子程序“mess1”中的指令。

第 639–645 行将字符“B”、“B”和“A”发送到点阵显示屏 1、2 和 3，即总共四个显示屏中的其余显示屏。

这样，显示屏上应该拼出消息“ABBA”。

```
第 646 行 void mess2 ()
```

该子程序包含将消息“abcd”发送到点阵显示屏的指令。

这将创建一个子程序，用于将第二条消息发送到四个矩阵显示屏。它的工作方式完全相同，只是这次显示消息“abcd”。

第 657–675 行是“main”循环中用于设置 PIC 的常规指令。

```
第 676 行 while (1)
```

这将创建永久循环，使 PIC 持续执行第 677 行和第 682 行左右花括号之间的指令。

```
第 678 行 mess1 ();
```

这将调用子程序在显示屏上显示消息 1。

```
第 679 行 delay (16);
```

这将调用子程序“delay”并创建一个四秒的延迟。

```
第 680 行 mess2 ();
```

这将调用子程序在显示屏上显示消息 2。

```
第 679 行 delay (16);
```

这将创建另一个四秒的延迟。

第 683 行是主循环的右花括号。

我创建了不同的宏以及 switch 和 case 语句，希望能扩展此程序，以便显示屏能够显示从通过 UART 模块连接到 PIC 的终端输入的字符。我们将在下一章讨论如何使用 UART 模块。我希望在阅读完那一章后，您能够扩展此程序，使用点阵显示屏来读取从终端输入的字符。

![](img/539537_1_En_5_Fig6_HTML.jpg)

点阵上显示消息 2 的照片。它展示了小写文本 a b c d

图 5-6

点阵显示屏上的消息 2

![](img/539537_1_En_5_Fig5_HTML.jpg)

点阵上显示消息 1 的照片，指示了大写文本 A B B A。

图 5-5

点阵显示屏上的消息 1

图 5-5 和 5-6 显示了在点阵显示屏上显示的两条消息。

## 在矩阵显示屏上滚动文本的程序

使用此程序，显示屏首先从右向左滚动显示数字 1–4。然后继续滚动显示名称“Hubert”。这希望能向您展示如何创建任何消息并在矩阵显示屏上滚动显示。

此程序的清单如清单 5-4 所示。


```c
1  /* 文件:   64BitMatrixScrollingDisplayProg.c
2  作者: H. H. Ward
3  使用 7219 矩阵控制器与四个矩阵板
4  创建于 2021 年 10 月 1 日, 16:36
5  */
6  #include 
7  #include 
8  #define decodeModeReg       0b00001001
9  #define intensityReg        0b00001010
10  #define scanLimitReg        0b00001011
11  #define shutdownReg         0b00001100
12  #define displayTestReg      0b00001111
13  #define disableDecode       0b00000000
14  #define codeB0              0b00000001
15  #define codeB4              0b00001111
16  #define codeB8              0b11111111
17  #define brightMax           0b00001111
18  #define brightMin           0b00000001
19  #define scanAll             0b00000111
20  #define normalOperation     0b00000001
21  #define shutdown            0b00000000
22  #define noTest              0b00000000
23  #define maxin               _RA0
24  #define maxload             _RA1
25  #define maxclk              _RA2
26  #define blank       maxWrite (0,0x00); maxWrite(1,0x00); maxWrite(2,0x00); maxWrite(3,0x00); maxWrite(4,0x00); maxWrite(5,0x00); maxWrite(6,0x00); maxWrite(7,0x00); maxWrite(8,0x00);
27  #define nzero       maxWrite (0,0x00); maxWrite(1,0x08); maxWrite(2,0x14); maxWrite(3,0x22); maxWrite(4,0x26); maxWrite(5,0x2A); maxWrite(6,0x32); maxWrite(7,0x14); maxWrite(8,0x08);
28  #define none        maxWrite (0,0x00); maxWrite (1,0x08); maxWrite (2,0x18); maxWrite (3,0x28); maxWrite (4,0x08); maxWrite (5,0x08); maxWrite (6,0x08); maxWrite (7,0x08); maxWrite (8,0x3E);
29  #define ntwo        maxWrite (0,0x00); maxWrite(1,0x1C); maxWrite(2,0x22); maxWrite(3,0x22); maxWrite(4,0x02); maxWrite(5,0x3C); maxWrite(6,0x20); maxWrite(7,0x20); maxWrite(8,0x3E);
30  #define nthree      maxWrite (0,0x00); maxWrite (1,0x38); maxWrite (2,0x04); maxWrite (3,0x04); maxWrite (4,0x04); maxWrite (5,0x1C); maxWrite (6,0x04); maxWrite(7,0x04); maxWrite(8,0x38);
31  #define nfour       maxWrite (0,0x00); maxWrite (1,0x04); maxWrite (2,0x0C); maxWrite (3,0x14); maxWrite (4,0x24); maxWrite (5,0x7C); maxWrite (6,0x04); maxWrite (7,0x04); maxWrite (8,0x3F);
32  #define nfive       maxWrite (0,0x00); maxWrite (1,0x7C); maxWrite (2,0x40); maxWrite (3,0x40); maxWrite (4,0x40); maxWrite (5,0x7C); maxWrite (6,0x04); maxWrite (7,0x04); maxWrite (8,0x7C);
33  #define nsix        maxWrite (0,0x00); maxWrite (1,0x7C); maxWrite (2,0x40); maxWrite (3,0x40); maxWrite (4,0x40); maxWrite (5,0x7C); maxWrite (6,0x44); maxWrite (7,0x44); maxWrite (8,0x7C);
34  #define nseven      maxWrite (0,0x00); maxWrite (1,0xFF); maxWrite (2,0x02); maxWrite (3,0x04); maxWrite (4,0x08); maxWrite (5,0x10); maxWrite (6,0x20); maxWrite (7,0x40); maxWrite (8,0x80);
35  #define neight      maxWrite (0,0x00); maxWrite (1,0x1C); maxWrite (2,0x22); maxWrite (3,0x22); maxWrite (4,0x22); maxWrite (5,0x1C); maxWrite (6,0x22); maxWrite (7,0x22); maxWrite (8,0x1C);
36  #define nnine       maxWrite (0,0x00); maxWrite (1,0x1C); maxWrite (2,0x22); maxWrite (3,0x22); maxWrite (4,0x22); maxWrite (5,0x1E); maxWrite (6,0x02); maxWrite (7,0x02); maxWrite (8,0x02);
37  #define letA        maxWrite (0,0x00); maxWrite (1,0x10); maxWrite (2,0x28); maxWrite (3,0x44); maxWrite (4,0x44); maxWrite (5,0x7C); maxWrite (6,0x44); maxWrite (7,0x44); maxWrite (8,0x44);
38  #define letB        maxWrite (0,0x00); maxWrite (1,0x70); maxWrite (2,0x48); maxWrite (3,0x48); maxWrite (4,0x70); maxWrite (5,0x48); maxWrite (6,0x44); maxWrite (7,0x44); maxWrite (8,0x78);
39  #define letC        maxWrite (0,0x00); maxWrite (1,0x1C); maxWrite (2,0x20); maxWrite (3,0x40); maxWrite (4,0x40); maxWrite (5,0x40); maxWrite (6,0x40); maxWrite (7,0x20); maxWrite (8,0x1C);
40  #define letD        maxWrite (0,0x00); maxWrite (1,0x70); maxWrite (2,0x48); maxWrite (3,0x44); maxWrite (4,0x44); maxWrite (5,0x44); maxWrite (6,0x44); maxWrite (7,0x48); maxWrite (8,0x70);
41  #define letE        maxWrite (0,0x00); maxWrite (1,0x78); maxWrite (2,0x40); maxWrite (3,0x40); maxWrite (4,0x70); maxWrite (5,0x40); maxWrite (6,0x40); maxWrite (7,0x40); maxWrite (8,0x78);
42  #define letF        maxWrite (0,0x00); maxWrite (1,0x78); maxWrite (2,0x40); maxWrite (3,0x40); maxWrite (4,0x70); maxWrite (5,0x40); maxWrite (6,0x40); maxWrite (7,0x40); maxWrite (8,0x40);
43  #define letG        maxWrite (0,0x00); maxWrite (1,0x38); maxWrite (2,0x44); maxWrite (3,0x40); maxWrite (4,0x58); maxWrite (5,0x44); maxWrite (6,0x44); maxWrite (7,0x44); maxWrite (8,0x38);
44  #define letH        maxWrite (0,0x00); maxWrite (1,0x44); maxWrite (2,0x44); maxWrite (3,0x44); maxWrite (4,0x7C); maxWrite (5,0x44); maxWrite (6,0x44); maxWrite (7,0x44); maxWrite (8,0x44);
45  #define letI        maxWrite (0,0x00); maxWrite (1,0x7C); maxWrite (2,0x10); maxWrite (3,0x10); maxWrite (4,0x10); maxWrite (5,0x10); maxWrite (6,0x10); maxWrite (7,0x10); maxWrite (8,0x7C);
46  #define letJ        maxWrite (0,0x00); maxWrite (1,0x00); maxWrite (2,0x3E); maxWrite (3,0x08); maxWrite (4,0x08); maxWrite (5,0x08); maxWrite (6,0x48); maxWrite (7,0x38); maxWrite (8,0x10);
47  #define letK        maxWrite (0,0x00); maxWrite (1,0x44); maxWrite (2,0x48); maxWrite (3,0x50); maxWrite (4,0x60); maxWrite (5,0x50); maxWrite (6,0x48); maxWrite (7,0x44); maxWrite (8,0x00);
48  #define letL        maxWrite (0,0x00); maxWrite (1,0x70); maxWrite (2,0x20); maxWrite (3,0x20); maxWrite (4,0x20); maxWrite (5,0x20); maxWrite (6,0x22); maxWrite (7,0x3C); maxWrite (8,0x00);
49  #define letM        maxWrite (0,0x00); maxWrite (1,0x41); maxWrite (2,0x63); maxWrite (3,0x55); maxWrite (4,0x49); maxWrite (5,0x41); maxWrite (6,0x41); maxWrite (7,0x41); maxWrite (8,0x00);
50  #define letN        maxWrite (0,0x00); maxWrite (1,0x42); maxWrite (2,0x62); maxWrite (3,0x52); maxWrite (4,0x4A); maxWrite (5,0x46); maxWrite (6,0x42); maxWrite (7,0x42); maxWrite (8,0x00);
51  #define letO        maxWrite (0,0x00); maxWrite (1,0x18); maxWrite (2,0x24); maxWrite (3,0x42); maxWrite (4,0x42); maxWrite (5,0x42); maxWrite (6,0x24); maxWrite (7,0x18); maxWrite (8,0x00);
52  #define letP        maxWrite (0,0x00); maxWrite (1,0xF8); maxWrite (2,0x44); maxWrite (3,0x44); maxWrite (4,0x78); maxWrite (5,0x40); maxWrite (6,0x40); maxWrite (7,0xE0); maxWrite (8,0x00);
53  #define letQ        maxWrite (0,0x00); maxWrite (1,0x18); maxWrite (2,0x24); maxWrite (3,0x42); maxWrite (4,0x42); maxWrite (5,0x42); maxWrite (6,0x24); maxWrite (7,0x1C); maxWrite (8,0x02);
54  #define letR        maxWrite (0,0x00); maxWrite (1,0xF0); maxWrite (2,0x48); maxWrite (3,0x44); maxWrite (4,0x48); maxWrite (5,0x70); maxWrite (6,0x50); maxWrite (7,0x48); maxWrite (8,0xE4);
55  #define letS        maxWrite (0,0x00); maxWrite (1,0x30); maxWrite (2,0x48); maxWrite (3,0x40); maxWrite (4,0x30); maxWrite (5,0x08); maxWrite (6,0x48); maxWrite (7,0x30); maxWrite (8,0x00);
56  #define letT        maxWrite (0,0x00); maxWrite (1,0x7C); maxWrite (2,0x94); maxWrite (3,0x10); maxWrite (4,0x10); maxWrite (5,0x10); maxWrite (6,0x10); maxWrite (7,0x10); maxWrite (8,0x38);
57  #define letU        maxWrite (0,0x00); maxWrite (1,0xE4); maxWrite (2,0x64); maxWrite (3,0x64); maxWrite (4,0x64); maxWrite (5,0x64); maxWrite (6,0x24); maxWrite (7,0x24); maxWrite (8,0x18);
58  #define letV        maxWrite (0,0x00); maxWrite (1,0x41); maxWrite (2,0x41); maxWrite (3,0x22); maxWrite (4,0x22); maxWrite (5,0x14); maxWrite (6,0x14); maxWrite (7,0x08); maxWrite (8,0x00);
59  #define letW        maxWrite (0,0x00); maxWrite (1,0x81); maxWrite (2,0x81); maxWrite (3,0x42); maxWrite (4,0x5A); maxWrite (5,0x24); maxWrite (6,0x24); maxWrite (7,0x24); maxWrite (8,0x00);
60  #define letX        maxWrite (0,0x00); maxWrite (1,0x82); maxWrite (2,0x44); maxWrite (3,0x28); maxWrite (4,0x10); maxWrite (5,0x28); maxWrite (6,0x44); maxWrite (7,0x82); maxWrite (8,0x00);
61  #define letY        maxWrite (0,0x00); maxWrite (1,0x82); maxWrite (2,0x44); maxWrite (3,0x28); maxWrite (4,0x10); maxWrite (5,0x20); maxWrite (6,0x40); maxWrite (7,0x80); maxWrite (8,0x00);
62  #define letZ        maxWrite (0,0x00); maxWrite (1,0xFE); maxWrite (2,0x04); maxWrite (3,0x08); maxWrite (4,0x10); maxWrite (5,0x20); maxWrite (6,0x40); maxWrite (7,0xFE); maxWrite (8,0x00);
63  #define sma         maxWrite (0,0x00); maxWrite (1,0x38); maxWrite (2,0x44); maxWrite (3,0x04); maxWrite (4,0x04); maxWrite (5,0x3C); maxWrite (6,0x44); maxWrite (7,0x44); maxWrite (8,0x3F);
64  #define smb         maxWrite (0,0x00); maxWrite (1,0x40); maxWrite (2,0x40); maxWrite (3,0x40); maxWrite (4,0x40); maxWrite (5,0x78); maxWrite (6,0x44); maxWrite (7,0x44); maxWrite (8,0x78);
65  #define smc         maxWrite (0,0x00); maxWrite (1,0x00); maxWrite (2,0x00); maxWrite (3,0x00); maxWrite (4,0x1C); maxWrite (5,0x20); maxWrite (6,0x20); maxWrite (7,0x20); maxWrite (8,0x1C);
66  #define smd         maxWrite (0,0X00); maxWrite (1,0x04); maxWrite (2,0x04); maxWrite (3,0x04); maxWrite (4,0x04); maxWrite (5,0x3C); maxWrite (6,0x44); maxWrite (7,0x44); maxWrite (8,0x3C);
67  #define sme         maxWrite (0,0x00); maxWrite (1,0x00); maxWrite (2,0x1C); maxWrite (3,0x22); maxWrite (4,0x42); maxWrite (5,0x7C); maxWrite (6,0x40); maxWrite (7,0x20); maxWrite (8,0x1E);
68  #define smf         maxWrite (0,0x00); maxWrite (1,0x00); maxWrite (2,0x0C); maxWrite (3,0x10); maxWrite (4,0x10); maxWrite (5,0x38); maxWrite (6,0x10); maxWrite (7,0x10); maxWrite (8,0x38);
69  #define smg         maxWrite (0,0x00); maxWrite (1,0x00); maxWrite (2,0x1E); maxWrite (3,0x24); maxWrite (4,0x24); maxWrite (5,0x3C); maxWrite (6,0x04); maxWrite (7,0x24); maxWrite (8,0x18);
70  #define smh         maxWrite (0,0x00); maxWrite (1,0x00); maxWrite (2,0x00); maxWrite (3,0x20); maxWrite (4,0x20); maxWrite (5,0x20); maxWrite (6,0x38); maxWrite (7,0x24); maxWrite (8,0x24);
71  #define smi         maxWrite (0,0x00); maxWrite (1,0x00); maxWrite (2,0x00); maxWrite (3,0x10); maxWrite (4,0x00); maxWrite (5,0x30); maxWrite (6,0x10); maxWrite (7,0x10); maxWrite (8,0x38);
72  #define smj         maxWrite (0,0x00); maxWrite (1,0x00); maxWrite (2,0x00); maxWrite (3,0x04); maxWrite (4,0x00); maxWrite (5,0x1C); maxWrite (6,0x04); maxWrite (7,0x04); maxWrite (8,0x1C);
73  #define smk         maxWrite (0,0x00); maxWrite (1,0x00); maxWrite (2,0x20); maxWrite (3,0x20); maxWrite (4,0x24); maxWrite (5,0x28); maxWrite (6,0x30); maxWrite (7,0x28); maxWrite (8,0x00);
74  #define sml         maxWrite (0,0x00); maxWrite (1,0x00); maxWrite (2,0x00); maxWrite (3,0x00); maxWrite (4,0x10); maxWrite (5,0x10); maxWrite (6,0x10); maxWrite (7,0x10); maxWrite (8,0x3C);
75  #define smm         maxWrite (0,0x00); maxWrite (1,0x00); maxWrite (2,0x00); maxWrite (3,0x00); maxWrite (4,0x40); maxWrite (5,0x68); maxWrite (6,0x54); maxWrite (7,0x54); maxWrite (8,0x54);
76  #define smn         maxWrite (0,0x00); maxWrite (1,0x00); maxWrite (2,0x00); maxWrite (3,0x00); maxWrite (4,0x40); maxWrite (5,0x70); maxWrite (6,0x48); maxWrite (7,0x48); maxWrite (8,0x48);
77  #define smo         maxWrite (0,0x00); maxWrite (1,0x00); maxWrite (2,0x00); maxWrite (3,0x00); maxWrite (4,0x38); maxWrite (5,0x44); maxWrite (6,0x44); maxWrite (7,0x44); maxWrite (8,0x38);
78  #define smp         maxWrite (0,0x00); maxWrite (1,0x00); maxWrite (2,0x00); maxWrite (3,0x00); maxWrite (4,0x38); maxWrite (5,0x24); maxWrite (6,0x38); maxWrite (7,0x20); maxWrite (8,0x70);
79  #define smq         maxWrite (0,0x00); maxWrite (1,0x00); maxWrite (2,0x00); maxWrite (3,0x38); maxWrite (4,0x48); maxWrite (5,0x48); maxWrite (6,0x38); maxWrite (7,0x08); maxWrite (8,0x3C);
80  #define smr         maxWrite (0,0x00); maxWrite (1,0x00); maxWrite (2,0x00); maxWrite (3,0x00); maxWrite (4,0x58); maxWrite (5,0x20); maxWrite (6,0x20); maxWrite (7,0x20); maxWrite (8,0x78);
81  #define sms         maxWrite (0,0x00); maxWrite (1,0x00); maxWrite (2,0x00); maxWrite (3,0x18); maxWrite (4,0x24); maxWrite (5,0x20); maxWrite (6,0x18); maxWrite (7,0x04); maxWrite (8,0x38);
82  #define smt         maxWrite (0,0x00); maxWrite (1,0x00); maxWrite (2,0x00); maxWrite (3,0x20); maxWrite (4,0x20); maxWrite (5,0x78); maxWrite (6,0x20); maxWrite (7,0x20); maxWrite (8,0x38);
83  #define smu         maxWrite (0,0x00); maxWrite (1,0x00); maxWrite (2,0x00); maxWrite (3,0x00); maxWrite (4,0x00); maxWrite (5,0x64); maxWrite (6,0x24); maxWrite (7,0x24); maxWrite (8,0x1A);
84  #define smv         maxWrite (0,0x00); maxWrite (1,0x00); maxWrite (2,0x00); maxWrite (3,0x00); maxWrite (4,0x63); maxWrite (5,0x22); maxWrite (6,0x22); maxWrite (7,0x14); maxWrite (8,0x08);
85  #define smw         maxWrite (0,0x00); maxWrite (1,0x00); maxWrite (2,0x00); maxWrite (3,0x00); maxWrite (4,0x80); maxWrite (5,0x49); maxWrite (6,0x49); maxWrite (7,0x55); maxWrite (8,0x22);
86  #define smx         maxWrite (0,0x00); maxWrite (1,0x00); maxWrite (2,0x00); maxWrite (3,0x00); maxWrite (4,0x42); maxWrite (5,0x24); maxWrite (6,0x18); maxWrite (7,0x24); maxWrite (8,0x42);
87  #define smy         maxWrite (0,0x00); maxWrite (1,0x00); maxWrite (2,0x00); maxWrite (3,0x00); maxWrite (4,0x22); maxWrite (5,0x14); maxWrite (6,0x08); maxWrite (7,0x10); maxWrite (8,0x20);
88  #define smz         maxWrite (0,0x00); maxWrite (1,0x00); maxWrite (2,0x00); maxWrite (3,0x00); maxWrite (4,0x3E); maxWrite (5,0x04); maxWrite (6,0x08); maxWrite (7,0x10); maxWrite (8,0x3E);
89  unsigned char n, row, col,display, rdatain;
90  void delay (unsigned char t)
91  {
92  for (n = 0; n < t; n ++)
93  {
94  TMR1 = 0;
95  while (TMR1 < 35050);
96  }
97  }
98  void sendByte(char info)
99  {
100  for(n = 0 ; n < 8 ; n ++ )
101  {
102  maxclk = 0;
103  maxin = ( (info << n) & 0x80 ) ? 1 : 0; //将位发送到 MAX，先发送字节的最高位。此测试用于判断该位与 0X80 进行与运算后是否为真。如果为真，则该位为'1'，否则为'0'
104  maxclk = 1;
105  }
106  }
107  void maxWrite(char add,char data)
108  {
109  switch (display)
110  {
111  case 0:
112  {
113  maxload = 0;
114  sendByte(add);
115  sendByte(data);
116  sendByte(0x00);
117  sendByte(0x00);
118  sendByte(0x00);
119  sendByte(0x00);
120  sendByte(0x00);
121  sendByte(0x00);
122  maxload = 1;
123  break;
124  }
125  case 1:
126  {
127  maxload = 0;
128  sendByte(0x00);
129  sendByte(0x00);
130  sendByte(add);
131  sendByte(data);
132  sendByte(0x00);
133  sendByte(0x00);
134  sendByte(0x00);
135  sendByte(0x00);
136  maxload = 1;
137  break;
138  }
139  case 2:
140  {
141  maxload = 0;
142  sendByte(0x00);
143  sendByte(0x00);
144  sendByte(0x00);
145  sendByte(0x00);
146  sendByte(add);
147  sendByte(data);
148  sendByte(0x00);
149  sendByte(0x00);
150  maxload = 1;
151  break;
152  }
153  case 3:
154  {
155  maxload = 0;
156  sendByte(0x00);
157  sendByte(0x00);
158  sendByte(0x00);
159  sendByte(0x00);
160  sendByte(0x00);
161  sendByte(0x00);
162  sendByte(add);
163  sendByte(data);
164  maxload = 1;
165  break;
166  }
167  }
168  }
169  void maxSetup()
170  {
171  display = 0;
172  maxWrite(decodeModeReg,disableDecode);
173  maxWrite (intensityReg,brightMin);
174  maxWrite(scanLimitReg,scanAll);
175  maxWrite(shutdownReg,normalOperation);
176  maxWrite(displayTestReg,noTest);
177  display = 1;
178  maxWrite(decodeModeReg,disableDecode);
179  maxWrite (intensityReg,brightMin);
180  maxWrite(scanLimitReg,scanAll);
181  maxWrite(shutdownReg,normalOperation);
182  maxWrite(displayTestReg,noTest);
183  display = 2;
184  maxWrite(decodeModeReg,disableDecode);
185  maxWrite (intensityReg,brightMin);
186  maxWrite(scanLimitReg,scanAll);
187  maxWrite(shutdownReg,normalOperation);
188  maxWrite(displayTestReg,noTest);
189  display = 3;
190  maxWrite(decodeModeReg,disableDecode);
191  maxWrite (intensityReg,brightMin);
192  maxWrite(scanLimitReg,scanAll);
193  maxWrite(shutdownReg,normalOperation);
194  maxWrite(displayTestReg,noTest);
195  }
196  void main ()
197  {
198  // 设置定时器和端口
199  T1CON = 0x8030;
200  TRISA = 0x0080;
201  TRISB = 0x00FF;
202  TRISC = 0X00FF;
203  TRISD = 0X0000;
204  TRISE = 0x0000;
205  PORTA = 0;
206  PORTB = 0;
207  PORTC = 0;
208  PORTD = 0;
209  PORTE = 0;
210  AD1PCFG = 0XFFFF;
211  AD1CON1 = 0;
212  DDPCONbits.JTAGEN = 0;
213  maxSetup ();
214  while (1)
215  {
216  display = 0;
217  blank;
218  display = 1;
219  blank;
220  display = 2;
221  blank;
222  display = 3;
223  none;
224  delay (3);
225  display = 0;
226  blank;
227  display = 1;
228  blank;
229  display = 2;
230  none;
231  display = 3;
232  ntwo;
233  delay (3);
234  display = 0;
235  blank;
236  display = 1;
237  none;
238  display = 2;
239  ntwo;
240  display = 3;
241  nthree;
242  delay (3);
243  display = 0;
244  none;
245  display = 1;
246  ntwo;
247  display = 2;
248  nthree;
249  display = 3;
250  nfour;
251  delay (3);
252  display = 0;
253  blank;
254  display = 1;
255  blank;
256  display = 2;
257  blank;
258  display = 3;
259  letH;
260  delay (3);
261  display = 0;
262  blank;
263  display = 1;
264  blank;
265  display = 2;
266  letH;
267  display = 3;
268  letU;
269  delay (3);
270  display = 0;
271  blank;
272  display = 1;
273  letH;
274  display = 2;
275  letU;
276  display = 3;
277  letB;
278  delay (3);
279  display = 0;
280  letH;
281  display = 1;
282  letU;
283  display = 2;
284  letB;
285  display = 3;
286  letE;
287  delay (3);
288  display = 0;
289  letU;
290  display = 1;
291  letB;
292  display = 2;
293  letE;
294  display = 3;
295  letR;
296  delay (3);
297  display = 0;
298  letB;
299  display = 1;
300  letE;
301  display = 2;
302  letR;
303  display = 3;
304  letT;
305  delay (3);
306  }
307  }
清单 5-4
滚动显示程序
```


我希望没有需要进一步分析的新指令。不过，我认为有必要解释一下该程序如何让显示屏滚动显示文本。该程序应有助于展示创建宏（第 26 至 88 行）的优势，这些宏定义了所用短语与九次调用“maxWrite”子程序以显示单个字符之间的关系。这种方法使得在显示屏上显示文本的过程更加简便。我们只需声明要写入的显示屏编号，然后跟上要显示字符对应的宏即可。第一个示例是第 216 和 217 行的两条指令：

*   display (0);

*   blank;

宏“blank”已在第 26 行定义。它会关闭每个显示屏上所有行的所有 LED。

为了实现显示屏滚动，我们向所有四个显示屏写入数据，将要在特定矩阵上显示的字符发送过去。第一次运行时，应向显示屏 0、1 和 2 发送“blank”显示内容。显示屏 3 应显示数字 1，即使用“none”宏。这是通过第 216 至 223 行编程实现的。

接着，我们在第 224 行调用一个¾秒的延时。

然后，我们将数字 1 向左移动一个显示屏，并在第三个矩阵显示屏上显示数字 2。这是通过第 225 至 232 行完成的。

再次，我们在第 233 行调用一个¾秒的延时。然后，我们将数字 1 和 2 向左移动一个显示屏，并在第三个矩阵显示屏上显示数字 3。

我希望你能看到，第 215 至 306 行之间的指令确实按照我们的要求显示了滚动文本。它们都位于一个永久的“while 循环”内，这使得 PIC 能够不断重复这段滚动文本。

我希望你觉得这三个程序有用，并且将来能在你的项目中使用它们。

## 总结

在本章中，我们学习了如何使用 Max7219 驱动 IC 向 8x8 点阵显示屏发送数据。我们学习了如何创建宏，用于定义代表 PIC 一系列指令的短语。接着，我们学习了如何将四个点阵显示屏级联在一起，并向其发送四个字符的消息。最后，我们学习了如何在四个点阵显示屏上显示滚动文本消息。

在下一章中，我们将学习 PIC 如何利用其内部的 SPI 和 UART 模块与其他设备进行通信。

希望你觉得本章内容有用，并期待阅读下一章。

