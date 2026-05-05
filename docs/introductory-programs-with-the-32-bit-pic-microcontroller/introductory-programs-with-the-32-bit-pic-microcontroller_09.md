# 9. 实时时钟

在本章中，我们将学习如何对 RTC（实时时钟）进行编程。我们将探讨三种实时时钟的编程方法。第一种方法是简单地使用外部晶振产生一个信号，我们可以对该信号进行计数，以同步时钟的运行。第二种方法是使用 DS3231 RTC 模块，这是一个我们可以连接到 PIC 的独立设备。它使用我们在第 7 章中学习过的 I²C 协议与 PIC 进行通信。

第三种方法是使用 PIC32 自带的实际 RTC 模块。这个模块使得这款 PIC 比我过去使用的 18F4525 PIC 更加实用。

对于第一种方法，我们将使用 LCD 来显示时间，然后转而使用 TM1637 来显示时钟；而对于另外两种方法，我们将使用 LCD。

由于第一种方法使用外部晶振来同步 PIC 中的 timer1 计数器，因此我们将使用与 timer1 相关的中断。

阅读本章后，你将能够使用中断和外部晶振，通过 LCD 和一组四个七段数码管来创建数字时钟显示。

## 外部晶振 32.768kHz 振荡器

能够生成精确的时钟程序非常有用。它可以用于同步时间和日期事件，并创建日历。在本程序中，我们将使用一个能产生非常精确的 32.768kHz 频率输出的外部晶振作为 timer1 的时钟源。为了理解这个过程的工作原理，我们应该认识到，timer1 现在将仅用于计数该晶振提供的时钟脉冲。当前的计数值将存储在一个 16 位寄存器中，这意味着 timer1 可以计数的最大值是 65,535。已知振荡器以 32.768kHz 运行，那么 timer1 从 0 计数到 32,767 恰好需要一秒钟。我们可以利用这一点，将 timer1 计数的值与 timer1 预置寄存器（称为 PR1）中保存的值进行比较。当这两个值匹配时，timer1 的中断标志位 TMR1IF 被设置为逻辑“1”。这意味着，在 timer1 的值与 PR1 寄存器中存储的值完全匹配的那一刻，PIC 将产生一个中断。如果我们向 PR1 寄存器加载值 32,767，那么恰好需要一秒钟来产生一次中断。

这正是我们所做的。然而，为了利用 timer1 的值与 PR1 寄存器中的值匹配这一事实，我们必须启用 timer1 的中断。我已经说过，当发生匹配时，timer1 的中断标志位会变为逻辑“1”。但是，如果我们没有启用 timer1 的中断动作，那么该标志位的设置不会导致 PIC 产生中断。当我们分析下面的程序清单时，我们将了解如何做到这一点。

## 24 小时 LCD 时钟程序

在查看程序清单之前，我们先考虑一下我们希望程序做什么，以及实现它的方法。这基本上就是算法。

1.  我们必须允许用户设置时钟。
    1.  这需要三个按钮，分别是：

2.  一个递增按钮

3.  一个递减按钮

4.  一个设置按钮

2.  我们将允许用户设置星期几，并查看他们正在选择的日期。

3.  当我们设置日期和时间时，我们必须允许用户在 LCD 上看到显示的值。

4.  一旦用户设置好时钟，我们将显示当前的日期和时间。

5.  此显示必须每分钟更新一次。

6.  我们需要为三个按钮提供三个输入端口。

7.  我们需要一个用于 LCD 的端口。这将使用 PORTE 的全部 8 位。请注意，我们可以使用 PMP 模块，但我将使用直接方法将 LCD 连接到 PORTE。

8.  这意味着我们需要两个控制输出来连接 LCD 的 RS 和 E 引脚。

9.  由于我们使用外部晶振作为 PIC 的辅助振荡器源，因此必须在 PIC 的配置字中启用辅助振荡器。

10. 此外，我们必须使用 timer2 来控制 LCD 的延时，因为 timer1 将专门用于中断和外部振荡器。

这就是算法的基础。它实际上只是你关于如何编写程序的初步想法。你的算法制定得越精确，创建程序就越容易。

第一个时钟程序的代码清单如清单 9-1 所示。


```c
1  /* 创建实时时钟的程序
2   * 使用外部振荡器作为时钟源
3   * 将在 PORTE 上的 LCD 上显示时钟
4   * 作者：H. H. Ward 先生
5   * 为 PIC32MX360F512L 编写
6   * 创建于 2021 年 11 月 1 日，11:50
7   * 时钟可通过日期和时间进行设置
8   * 使用连接到 PIC 的三个按钮
9   */
10  // PIC32MX360F512L 配置位设置
11  // 'C' 源文件行配置语句
12  // DEVCFG3
13  #pragma config USERID = 0xFFFF
14  // DEVCFG2
15  #pragma config FPLLIDIV = DIV_2
16  #pragma config FPLLMUL = MUL_18
17  #pragma config FPLLODIV = DIV_1
18  // DEVCFG1
19  #pragma config FNOSC = PRIPLL
20  #pragma config FSOSCEN = ON
21  #pragma config IESO = OFF
22  #pragma config POSCMOD = XT
23  #pragma config OSCIOFNC = ON
24  #pragma config FPBDIV = DIV_1
25  #pragma config FCKSM = CSDCMD
26  #pragma config WDTPS = PS1048576
27  #pragma config FWDTEN = OFF
28  // DEVCFG0
29  #pragma config DEBUG = OFF
30  #pragma config ICESEL = ICS_PGx2
31  #pragma config PWP = OFF
32  #pragma config BWP = OFF
33  #pragma config CP = OFF
34  // #pragma config 语句应位于项目文件包含之前。
35  // 使用项目枚举代替 #define 来表示 ON 和 OFF。
36  #include 
37  #include 
38  // 一些定义
39  #define Mon             lcdData = 0x4D; sendData (); lcdData = 0x6F; sendData (); lcdData = 0x6E; sendData ();
40  #define Tue             lcdData = 0x54; sendData (); lcdData = 0x75; sendData (); lcdData = 0x65; sendData ();
41  #define Wed             lcdData = 0x57; sendData (); lcdData = 0x65; sendData (); lcdData = 0x64; sendData ();
42  #define Thur            lcdData = 0x54; sendData (); lcdData = 0x68; sendData (); lcdData = 0x72; sendData ();
43  #define Fri             lcdData = 0x46; sendData (); lcdData = 0x72; sendData (); lcdData = 0x69; sendData ();
44  #define Sat             lcdData = 0x53; sendData (); lcdData = 0x61; sendData (); lcdData = 0x74; sendData ();
45  #define Sun             lcdData = 0x53; sendData (); lcdData = 0x75; sendData (); lcdData = 0x6E; sendData ();
46  #define incbutton       _RD0
47  #define decbutton       _RD1
48  #define setbutton       _RD2
49  #define entryMode       0b00000110
50  #define displayCtl      0b00001110
51  #define functionSet     0b00111000
52  #define clearScreen     0b00000001
53  #define returnHome      0b00000010
54  #define lineTwo         0b11000000
55  #define shiftLeft       0b00010000
56  #define shiftRight      0b00010100
57  #define shDisRight      0b00011100
58  #define lcdPort         PORTE
59  #define RSpin           PORTBbits.RB15
60  #define eBit            PORTDbits.RD4
61  //变量
62  unsigned char count, secunits = 0x30, sectens = 0x30, minunits = 0x30, mintens = 0x30, hourunits = 0x30, hourtens = 0x30;
63  unsigned char lcdData, n,m, nt, daynumber, secUnits;
64  unsigned char lcdInitialise [5] =
65  {
66  functionSet,
67  entryMode,
68  displayCtl,
69  clearScreen,
70  returnHome,
71  };
72  //一些子程序
73  void debounce ()
74  {
75  TMR2 = 0;
76  while (TMR2 <1900 );
77  }
78  void delay(unsigned char t)
79  {
80  for(nt = 0; nt < t; nt++)
81  {
82  TMR2 = 0;
83  while (TMR2 <35160);
84  }
85  }
86  void sendData ()
87  {
88  lcdPort = lcdData;
89  eBit = 1;
90  eBit = 0;
91  TMR2 = 0; while (TMR2 < 380);
92  }
93  void setUpTheLCD ()
94  {
95  TMR2 = 0;
96  while( TMR2<6000);
97  RSpin = 0;
98  n = 0;
99  while (n < 5)
100  {
101  lcdData = lcdInitialise [n];
102  sendData ();
103  n ++;
104  }
105  RSpin = 1;
106  }
107  void line2 ()
108  {
109  RSpin = 0;
110  lcdData = lineTwo;
111  sendData ();
112  RSpin = 1;
113  }
114  void goHome ()
115  {
116  RSpin = 0;
117  lcdData = returnHome;
118  sendData ();
119  RSpin = 1;
120  }
121  void writeString (unsigned char *print)
122  {
123  while (*print)
124  {
125  lcdData = *print;
126  sendData ();
127  *print ++;
128  }
129  }
130  void clearTheScreen ()
131  {
132  RSpin = 0;
133  lcdData = clearScreen;
134  sendData ();
135  RSpin = 1;
136  }
137  void shiftcurleft ( unsigned char l)
138  {
139  RSpin = 0;
140  for (n = 0; n < l; n ++)
141  {
142  lcdData = shiftLeft;
143  sendData ();
144  }
145  RSpin = 1;
146  }
147  void shiftcurright (unsigned char r)
148  {
149  RSpin = 0;
150  for (n = 0; n < r; n ++)
151  {
152  lcdData = shiftRight;
153  sendData ();
154  }
155  RSpin = 1;
156  }
157  void shiftdisright (unsigned char r)
158  {
159  RSpin = 0;
160  for (n = 0; n < r; n ++)
161  {
162  lcdData = shDisRight;
163  sendData ();
164  }
165  RSpin = 1;
166  }
167  void cursorPos (unsigned char line, unsigned char pos)
168  {
169  switch (line)
170  {
171  case 1:
172  {
173  goHome ();
174  shiftcurright (pos);
175  break;
176  }
177  case 2:
178  {
179  line2 ();
180  shiftcurright (pos);
181  break;
182  }
183  case 3:
184  {
185  goHome ();
186  shiftcurright (pos + 20);
187  break;
188  }
189  case 4:
190  {
191  line2 ();
192  shiftcurright (pos + 20);
193  break;
194  }
195  }
196  }
197  void displayday ()
198  {
199  switch (daynumber)
200  {
201  case 1 :
202  {
203  Mon;
204  line2 ();
205  }
206  break;
207  case 2:
208  {
209  Tue;
210  line2 ();
211  }
212  break;
213  case 3:
214  {
215  Wed;
216  line2 ();
217  }
218  break;
219  case 4:
220  {
221  Thur;
222  line2 ();
223  }
224  break;
225  case 5:
226  {
227  Fri;
228  line2 ();
229  }
230  break;
231  case 6:
232  {
233  Sat;
234  line2 ();
235  }
236  break;
237  case 7:
238  {
239  Sun;
240  line2 ();
241  }
242  break;
243  }
244  }
245  void setClock ()
246  {
247  writeString ("设置日期");
248  line2 ();
249  while (!setbutton)
250  {
251  if (incbutton) debounce ();
252  if (incbutton) daynumber ++;
253  while (incbutton);
254  if (decbutton) debounce ();
255  if (decbutton) daynumber --;
256  while (decbutton);
257  if (daynumber == 8) daynumber = 1;
258  if (daynumber == 0) daynumber = 1;
259  displayday();
260  }
261  debounce ();
262  while (setbutton);
263  clearTheScreen ();
264  cursorPos (1,1);
265  writeString ("设置时钟");
266  while (!setbutton)
267  {
268  line2 ();
269  writeString ("小时");
270  lcdData = 0x3A;
271  sendData ();
272  lcdData = hourtens;
273  sendData ();
274  lcdData = hourunits;
275  sendData ();
276  shiftcurleft (1);
277  if (incbutton) debounce ();
278  if (incbutton) hourunits ++;
279  while (incbutton);
280  if(hourunits == 0x3A)
281  {
282  hourunits = 0x30;
283  hourtens ++;
284  }
285  if (hourtens == 0x32 & hourunits == 0x34 )
286  {
287  hourtens = 0x30;
288  hourunits = 0x30;
289  }
290  if (decbutton) debounce ();
291  if (decbutton)
292  {
293  if (hourunits == 0x30)
294  {
295  hourunits = 0x39;
296  hourtens --;
297  if (hourtens ==0x2F)
298  {
299  hourtens = 0x30;
300  hourunits = 0x30;
301  }
302  }
303  else hourunits --;
304  }
305  while (decbutton);
306  if (setbutton) debounce ();
307  if (setbutton) goto minset;
308  }
309  minset:   line2 ();
310  writeString ("分钟");
311  lcdData = 0x3A;
312  sendData ();
313  for (n = 0; n < 15; n ++)
314  {
315  TMR2 = 0;
316  while (TMR2 < 4609);
317  }
318  setmins:  lcdData = mintens;
319  sendData ();
320  lcdData = minunits;
321  sendData ();
322  shiftcurleft (2);
323  if (incbutton) debounce ();
324  if (incbutton) minunits ++;
325  while (incbutton);
326  if(minunits == 0X3A)
327  {
328  minunits = 0X30;
329  mintens ++;
330  }
331  if (decbutton) debounce ();
332  if (decbutton)
333  {
334  if (minunits == 0x30)
335  {
336  minunits = 0x39;
337  mintens --;
338  if (mintens ==0x2F)
339  {
340  mintens = 0x30;
341  minunits = 0x30;
342  }
343  }
344  else minunits --;
345  }
346  while (decbutton);
347  if (!setbutton) goto setmins;
348  }
349  void  __ISR(0, ipl1) T1Interrupt()
350  {
351  mT1ClearIntFlag();
352  mT1IntEnable( 0);
353  secunits ++;
354  PORTA = secunits;
355  mT1IntEnable( 1);
356  }
357  main (void)
358  {
359  // 设置定时器
360  T1CON = 0x0002;
361  T1CONSET = 0x8000;
362  T2CON = 0x0070;
363  T2CONSET = 0x8000;
364  ///初始化端口等//
365  TRISA = 0x00000000;
366  TRISB = 0x00000000;
367  TRISC = 0x00000000;
368  TRISD = 0x00000007;
369  TRISE = 0x00000000;
370  PORTA = 0;
371  PORTB = 0;
372  PORTC = 0;
373  PORTD = 0;
374  PORTE = 0;
375  AD1PCFG = 0xFFFF;
376  AD1CON1 = 0;
377  OSCCONbits.SOSCEN = 1;
378  PR1 = 32767;
379  __builtin_disable_interrupts();
380  mT1ClearIntFlag();
381  mT1SetIntPriority( 1);
382  INTEnableSystemSingleVectoredInt();
383  mT1IntEnable( 0);
384  __builtin_enable_interrupts();
385  DDPCONbits.JTAGEN = 0;
386  setUpTheLCD ();
387  cursorPos (1,1);
388  setClock ();
389  clearTheScreen ();
390  while (1)
391  {
392  mT1IntEnable( 1);
393  if (secunits == 0x3A)
394  {
395  secunits = 0x30;
396  sectens ++;
397  if ( sectens == 0x36)
398  {
399  sectens = 0x30;
400  minunits ++;
401  if (minunits == 0x3A)
402  {
403  minunits = 0x30;
404  mintens ++;
405  if (mintens == 0x36)
406  {
407  mintens = 0x30;
408  hourunits ++;
409  if(hourunits == 0x3A)
410  {
411  hourunits = 0x30;
412  hourtens ++;
413  }
414  }
415  }
416  }
417  if (hourtens == 0x32 & hourunits == 0x34 )
418  {
419  hourtens = 0x30;
420  hourunits= 0x30;
421  daynumber ++;
422  if (daynumber == 8)daynumber = 1;
423  }
424  }
425  cursorPos (1,1);
426  displayday();
427  line2 ();
428  lcdData = hourtens;
429  sendData ();
430  lcdData = hourunits;
431  sendData ();
432  lcdData = 0x3A;
433  sendData ();
434  lcdData = mintens;
435  sendData ();
436  lcdData = minunits;
437  sendData ();
438  }
439  }
清单 9-1
LCD 显示屏上的 24 小时制时钟
```


## 清单 9-1 分析

第 1–9 行是程序的常规注释。

在第 10–33 行中，我列出了配置字，而没有使用我常用的头文件，因为有一行与头文件不同。不同的那一行是

```
Line 20 #pragma config FSOSCEN = ON
```

这用于启用辅助振荡器。该振荡器将用作定时器 1 的时钟源。它是用于实时时钟时钟源的 32.768kHz 晶振。我们不能使用旧的头文件来配置字，然后再添加这一行，因为这样做会导致错误，提示我们对 FSOSCEN 有两个配置。因此，我们必须使用清单中所示的配置字。

第 36 和 37 行是常用的包含指令。请注意，我包含了完整的“plib.h”头文件；这是中断所必需的。这一点已在第 8 章中介绍过。

```
Line 39 #define Mon             lcdData = 0x4D; sendData (); lcdData = 0x6F; sendData (); lcdData = 0x6E; sendData ();
```

这是我创建的一个宏，它包含三条指令，用于将宏定义中指定的三个字符的 ASCII 码加载到变量“lcdData”中。它调用子程序“sendData ()”将字符发送到 LCD。这一行发送的是表示星期一的字符“Mon”的 ASCII 码。

第 40–45 行对一周中的其他六天执行相同的操作。这些宏将在程序后面使用。例如，无论编译器在哪里看到标签“Mon”，它都知道必须写入第 39 行定义的这三条指令。

第 46–48 行定义了用于在程序中设置日期和时间的三个按钮的输入。

第 49–60 行是与 LCD 相关的定义。这些定义取自连接到 PORTE 的 8 位 LCD 的头文件。之所以在这里列出它们，仅仅是因为头文件使用定时器 1 进行延时。然而，在这个程序中，我们必须使用定时器 2 进行 LCD 延时，因为定时器 1 专门用于中断。

第 62 和 63 行设置了程序中使用的变量。请注意，其中一些变量被赋予了初始值。这些值是用于显示设定数字的 ASCII 码的十六进制数。例如，0x30 是“0”的 ASCII 码。

第 64–71 行设置了 LCD 配置的数组。我们在第 4 章中已经看过这些内容。

第 72–196 行是 LCD 配置的子程序。请注意，第 75、76、82 和 83 行使用的是定时器 2 而不是定时器 1。这就是为什么我们不能像之前的程序那样，简单地包含 PORTE 上 8 位模式 LCD 的头文件。

在“cursorPos”子程序中，我保留了“3”和“4”的 case 语句，因为我们可能会使用连接到 PORTE 的 LCD2004，它有 4 行，每行 20 个字符。

```
Line 197 void displayday ()
```

这是创建一个子程序，用于发送正确的字符，以在 LCD 上显示当前选择的星期几。它使用 switch 和 case 指令，根据全局变量“daynumber”中存储的当前值来决定显示哪一天。

```
Line 199 switch (daynumber)
```

这是 switch 指令，它将使用变量“daynumber”中的值来确定选择哪个“case”函数。

```
Line 201 case 1 :
```

这是 PIC 可能做出的七个选择中的第一个。如果变量“daynumber”中的值是“1”，那么 PIC 将选择这个 case 函数。请注意指令末尾的“:”冒号。

```
Line 203 Mon;
```

这是第 39 行定义的宏。它使 PIC 执行三条指令，将字符“Mon”发送到 LCD。

```
Line 204 line2 ();
```

这调用子程序，将 LCD 上的光标发送到 LCD 第二行的开头。

```
Line 206 break;
```

这是 case “1”函数的最后一条指令。它将使 PIC 跳出此 switch 函数中的“case”语句列表。PIC 将退出此子程序“displayday”，并返回到调用此子程序的位置，继续执行程序的其余部分。

第 207–242 行执行完全相同的操作，但针对一周中其余六天的另外六组三个字符。

```
Line 245 void setClock ()
```

这设置了子程序，允许用户使用三个按钮设置正确的星期几和时间。

```
Line 247 writeString ("Set The Day");
```

这调用子程序“writeString”，将短语“Set The Day”发送到 LCD。

```
Line 248 line2 ();
```

这会将光标发送到 LCD 第二行的开头。我们可以使用“cursorPos”子程序实现相同的效果，即使用指令“cursor (2,0);”。

```
Line 249 while (!setbutton)
```

这设置了一个测试，当“setButton”上的逻辑为逻辑‘0’时，该测试为真。当没有人按下“setButton”时，此测试为真。按下“setButton”意味着用户想要确认该数字的设置并继续下一个。因此，只要“setButton”未被按下，这条指令就会使 PIC 执行第 250 和 260 行左右花括号之间的指令。我觉得应该指出，在这个程序中，我使用的按钮在未被按下时通常为 0V 或逻辑‘0’。当用户按下这些按钮时，它们将连接到 +3.3V，即变为逻辑‘1’。

```
Line 251  if (incbutton) debounce ();
```

这是测试“incbutton”是否被按下。按下“incbutton”会将输入的逻辑变为逻辑‘1’。如果“incbutton”被按下，PIC 必须执行指令“debounce ()”。这会调用“debounce”子程序，产生大约 13ms 的延时，以克服开关抖动的问题。

```
Line 252 if (incbutton) daynumber ++;
```

这是进行相同类型的测试，如果“incbutton”输入上的逻辑确实变为高电平逻辑‘1’，则该测试为真。如果测试为真，则 PIC 将执行指令“daynumber ++”。这只会递增存储在变量“daynumber”中的值。该变量中的值将用于在子程序“displayday”中决定在 LCD 上显示星期几。

```
Line 253  while (incbutton);
```

这使 PIC 在“incbutton”上的逻辑仍为高电平时不执行任何操作。这实际上是让 PIC 等待，直到用户释放了“incbutton”。请注意，在我们人类按下并释放一个简单按钮的时间里，PIC 本可以完成很多事情。

第 254–256 行执行与递增按钮类似的操作，不同之处在于它们测试递减按钮是否被按下。如果被按下，则 PIC 应递减变量“daynumber”中的值。

```
Line 257 if (daynumber == 8) daynumber = 1;
```

这是测试第 252 行的最后一次递增是否会将变量“daynumber”递增到 8，这超过了我们可以存储的最大值。如果是这样，则 PIC 必须将值改回 1。这意味着我们不能将变量“daynumber”增加到大于 7。这是因为一周只有七天。

```
Line 258 if (daynumber == 0) daynumber = 1;
```

这与第 257 行的前一条指令工作方式相同，不同之处在于它防止我们将“daynumber”中的值递减到低于 1。

```
Line 259  displayday();
```

这调用子程序，在 LCD 上显示由变量“daynumber”中存储的值设置的当前日期字符。这样，用户就可以在递减或递增变量时看到日期的变化。

```
Line 261 debounce ();
```



PIC 会执行到这条指令，是因为用户按下了“设置按钮”。这意味着该按钮上的逻辑电平将不再是逻辑‘0’，即非 (!setbutton) 状态。因此，第 249 行的测试结果将为假。这会导致 PIC 跳转到第 261 行的这条指令。

PIC 将进入“去抖”子程序，以使“设置按钮”上的逻辑电平稳定为逻辑‘1’。

```
Line 262 while (setbutton);
```

这会让 PIC 在“设置按钮”的逻辑电平为逻辑‘1’（即高电平）时，什么都不做。这是在等待用户松开“设置按钮”，使逻辑电平变为低电平，即逻辑‘0’。

```
line 263 clearTheScreen ();
```

这会调用子程序来清除 LCD 屏幕上的所有字符，并将光标返回到屏幕的起始位置。

```
Line 264 cursorPos (1,1);
```

这会调用子程序“cursorPos”将光标定位在第 1 行第 1 列。请注意，第 1 列是指从该行第一个字符位置向内一个字符的位置。

```
Line 265 writeString ("Set The Clock");
```

这会将短语“Set The Clock”发送到 LCD。

```
Line 266 while (!setbutton)
```

这会让 PIC 在“设置按钮”的逻辑电平为低电平（即逻辑‘0’）时，执行第 267 行和第 308 行之间花括号内的指令。这对应于没有人按下“设置按钮”的情况。

为了避免过多重复，我将只分析那些我认为需要进一步分析的指令，这些指令超出了我们之前对类似指令所做的分析。希望我没有遗漏那些你希望进一步分析的指令。

```
Line 270 lcdData = 0x3A;
```

这是将变量“lcdData”加载为 0x3A，即冒号“:”的 ASCII 码。然后，该值将通过下一条指令发送到 LCD。

```
Line 276 shiftcurleft (1);
```

这是调用子程序“shiftcurleft (1)”。这会将光标向左移动一个位置。实际上，这会将光标向后移动一个位置，使其位于我们刚刚发送到屏幕的“小时个位”数字下方。这是因为我们可能需要更改该数字，因此我们希望在我们递增或递减它时看到它的变化。

在代码清单中包含此指令是为了向您展示如何在当前显示值的屏幕上移动光标。然而，我们不需要这样做，因为我们处于一个循环中，只要“设置按钮”未被按下，我们就会不断刷新 LCD 上的所有字符。这意味着任何更改都将在下一次屏幕刷新时体现出来。

```
Line 280 if(hourunits == 0x3A)
```

第 277–279 行检查递增按钮。第 280 行的这条指令询问最后一次递增是否导致“hourunits”变量中的值变为 0x3A。这意味着我们将值增加到了超过 9。这是不允许的。因此，如果我们已将变量递增到 0x3A，那么 PIC 必须执行第 281 行和第 284 行之间花括号内的指令。

```
Line 282 hourunits = 0x30;
```

如果我们试图将变量“hourunits”中的值递增超过 9，这是我们必须执行的第一条指令，它会将变量“hourunits”中的值重置为 0x30，即数字 0 的 ASCII 码。

```
Line 283 hourtens ++;
```

这是第二条指令，它将递增“hourtens”变量中的值。但是，我们必须意识到，这次递增可能（也可能没有）使“hourtens”变量中的值超过其最大值“2”。

```
Line 285 if (hourtens == 0x32 & hourunits == 0x34 )
```

这是一个测试，用于检查两个条件是否同时为真，即变量“hourtens”是否已变为等于 0x32，并且变量“hourunits”是否已变为等于 0x34。请注意，0x32 是“2”的 ASCII 码，0x34 是“4”的 ASCII 码。因此，我们实际上是在测试小时变量是否因第 283 条指令的最后一次递增而变为等于 24。如果是，则小时时间应重置为 00。

第 286 行和第 287 行是将小时显示重置为 00 的两条指令。

```
Line 293 if (hourunits == 0x30)
```

这是测试第 290 行和第 291 行的递减指令是否导致“hourunits”变为等于 0。如果是，则“hourunits”应更改为 0x39（即 9），并且我们应该递减“hourtens”变量。

```
Line 297 if (hourtens ==0x2F)
```

这是测试第 296 行对“hourtens”的递减是否导致“hourtens”变量变为等于 0x2F。请注意，0x30 – 1 的结果是 0x2F。这里使用的是十六进制数制。

这是不允许的，因为这意味着“hourtens”的值小于 0。因此，我们必须将“hourtens”和“hourunits”变量重置为 0。这是通过第 299 行和第 300 行的指令完成的。

```
Line 303 else hourunits --;
```

这是当第 293 行的测试结果为假时，PIC 应该执行的操作。PIC 应该简单地递减变量“hourunits”。

```
Line 307 if (setbutton) goto minset;
```

这是测试“设置按钮”输入是否已变为高电平，即逻辑‘1’。这是第二个“if (setbutton)”测试，在 PIC 等待去抖时间后执行，用于确保“设置按钮”已被按下。如果测试为真且“设置按钮”已被按下，则意味着用户已设置好小时显示的时间，并希望现在继续设置分钟显示的时间。这是通过让 PIC 执行指令“goto minset”来实现的。Minset 是第 309 行上的一个标签，PIC 将跳转到那里开始设置分钟时间的过程。

如果测试为假，即“设置按钮”未被按下，则 PIC 将停留在第 249 行设置的 while 循环中，并继续更改小时显示。

```
Line 309 minset: line2 ();
```

这是 PIC 将从第 307 行跳转到的标签。

然后我们显示单词 Minutes。

```
Line 318 setmins:  lcdData = mintens;
```

在这里，我们创建了另一个标签“setmins”。当 PIC 执行第 347 行的 goto 指令时，它会再次来到这里。第 318 行的指令只是将变量“lcdData”加载为变量“mintens”中内容的副本。这是为了准备好在 LCD 上显示“mintens”。这通过下一条指令完成。

第 320 行和第 321 行将“minunits”的值发送到 LCD。

```
Line 322 shiftcurleft (2);
```

现在，这会将光标向左移回两个位置。同样，这只是为了向您展示如何在屏幕上移动光标。这不是必需的，因为程序会像我们处理小时十位和个位一样刷新显示。

第 323–345 行的指令用于设置分钟十位和个位的值，其方式与我们设置小时十位和个位的方式类似。

```
Line 347 if (!setbutton) goto setmins;
```

这就是我们让 PIC 循环回到第 318 行标签的方法。如果“设置按钮”上的逻辑电平仍然是逻辑‘0’——请注意，“!”符号在 C 语言中表示“非”，这是表示逻辑‘0’的另一种方式——那么这意味着设置按钮未被按下，我们必须继续更改分钟十位和个位的值。

至此，允许用户在时钟显示屏上设置当前时间的子程序就完成了。请注意，我将小时和分钟分成了十位和个位，因为我们使用四个字符来显示时间：小时和分钟的十位和个位。

```
Line 349 void  __ISR(0, ipl1) T1Interrupt()
```



这是为定时器 1 中断创建 ISR。注意“ISR”前有两个下划线。我们使用的是 plib 库中的宏。

```
Line 351  mT1ClearIntFlag();
```

我们做的第一件事是清除定时器 1 中断标志。这样我们就能看到它在定时器 1 的值与 PR1 的值下一次匹配时变为逻辑‘1’。如果我们让该标志保持逻辑‘1’，那么 PIC 将无法看到这一变化，而正是状态的变化触发了中断。

```
Line 352 mT1IntEnable( 0);
```

这将禁用定时器 1 中断。这样做是为了阻止 PIC 响应定时器 1 标志的状态变化，直到我们准备好让 PIC 响应为止。

```
Line 353 secunits ++;
```

这只是将变量“secunits”中的值加 1，因为现在已过去了一秒。我们知道这一点，因为定时器 1 中断已经发生。

```
Line 354 PORTA = secunits.
```

这对于实际程序并非必需，但它确实能让我们看到 PIC 已执行了 ISR，并且能让我们在秒数流逝时对其进行计数。

```
Line 355 mT1IntEnable( 1);
```

这将重新启用定时器 1 中断，以允许 PIC 响应定时器 1 中断标志的状态变化。

第 357–439 行是程序中主循环的指令。

```
Line 360 T1CON = 0x0002;
```

这在我们设置定时器 1 时将其关闭，即第 15 位 = 0，并将分频比设置为 1，即不分频。同时还将辅助振荡器（即外部 32.768kHz 晶振）设置为定时器 1 的时钟源，即第 1 位为逻辑‘1’。这意味着定时器 1 将以 32.768kHz 的频率计数，也就是说，从 0 计数到 36,767 将恰好耗时一秒。

```
Line 361 T1CON = 0x8000;
```

这只是开启定时器 1。

```
Line 362 T2CON = 0x0070;
```

这将定时器 2 设置为使用 PBCLK 作为时钟源，分频比为 256。这意味着它以 140kHz 的频率计数，每个滴答为 7.11μs。这样它就能接管定时器 1 在 LCD 例程中用于延时的职责。

第 365–376 行是设置 PIC 的常规指令。

```
Line 363 T2CON = 0x8000;
```

这只是开启定时器 2。

```
Line 377 OSCCONbits.SOSCEN = 1;
```

这条指令启用辅助振荡器。除了像第 20 行那样使用配置字之外，我们还需要执行此操作来启用外部振荡器。

```
Line 378 PR1 = 32767;
```

这将 PR1 寄存器加载为定时器 1 必须匹配的值。当匹配发生时，定时器 1 中断标志可以从逻辑‘0’变为逻辑‘1’。这假设该标志先前已被设置为逻辑‘0’。我们在 ISR 中执行此操作；参见第 351 行。

```
Line 379  __builtin_disable_interrupts();
```

这会暂时禁用所有可能的中断。在设置不同中断时执行此操作是一种良好的实践。

第 380–383 行设置定时器 1 中断。注意，在第 383 行，我们禁用了定时器 1 中断，因为我们希望在为时钟设置当前时间之后再使用该中断。

```
Line 384 __builtin_enable_interrupts();
```

现在，由于我们已经完成了中断的设置，这行代码使 PIC 能够响应中断。这使用了编译器软件中的内置指令。第 379 行也使用了内置指令。

第 385–387 行已在之前的清单中讨论过。

```
Line 388  setClock ();
```

这会调用子程序，允许用户设置时钟的当前时间。

```
Line 392 mT1IntEnable( 1);
```

这使用了 plib 库中的一个宏指令，用于启用定时器 1 中断。这样程序就可以每秒递增一次“secunits”。正是“secunits”变量同步了时钟显示的更新。我们之所以将启用定时器 1 中断延迟到现在，是因为我们不希望它中断时钟的设置过程。

第 393–424 行控制“hourtens”、“hourunits”、“mintens”和“minunits”变量如何变化以显示当前时间。这些指令的工作方式与“setClock”子程序中的指令类似。希望你能利用该分析来理解这些指令的工作原理。

```
Line 425 cursorPos (1,1);
```

这会调用“cursorPos”子程序，将光标移动到第 1 行第 1 列。圆括号中的第一个数字是行号，第二个数字是列号。这会将光标移动到 LCD 的第一行，但移动到该行的第二个位置。

```
Line 426  displayday();
```

这会调用子程序，在 LCD 上显示表示当前日期的字符。实际显示的字符集由变量“daynumber”中的值控制。

```
Line 427  line2 ();
```

这会调用子程序，将光标移动到 LCD 第二行的开头。

```
Line 428 lcdData = hourtens;
```

这将变量“hourtens”中的副本加载到变量“lcdData”中。下一行将“lcdData”的内容发送到 LCD。

第 430–437 行发送其余值以在 LCD 上显示时间。注意，第 432 行将 ASCII 码 0x3A（即冒号“:”的 ASCII 码）发送到 LCD。

第 438 和 439 行是程序中循环的结束花括号。

希望这些分析足以让你理解程序指令的工作原理，并让 PIC 按要求执行任务。在解释过多与解释不足之间总是需要权衡。希望我做得恰到好处。

图 9-1 展示了外部 RTC 程序的工作情况。

![](img/539537_1_En_9_Fig1_HTML.jpg)

一张照片，显示一块带有 PIC 微控制器、LCD 显示屏和其他元件的 PCB，通过导线和串行电缆连接到一块较小的 PCB。LCD 以 24 小时格式显示时间和日期。

图 9-1

外部 RTC 程序

下一个程序将使用一个由四个七段数码管组成的阵列来显示一个 24 小时制的时钟，显示小时和分钟。该显示屏与你微波炉上看到的相同。小时和分钟显示之间有一个闪烁的分号，用于表示秒数的流逝。

## TM1637 与四个七段数码管

为了显示时间，我们将使用 TM1637 IC，它允许 PIC 与四个七段数码管进行通信。

我们在此项目中实际使用的器件如图 9-2 所示。

![](img/539537_1_En_9_Fig2_HTML.jpg)

一张四位数码管的照片，有 4 个引脚，每个数码管有 7 个段，排列成数字 8 的形状。

图 9-2

四个七段数码管

这是一种非常便宜的显示屏，使用 TM1637 驱动 IC 与微控制器（即 PIC 微控制器）通信。该 IC 允许仅通过 PIC 的两个输出引脚来控制显示屏。它还需要 VCC 和地线，但这意味着它只需四个连接。我们在第 2 章中已经讨论过使用 PIC 驱动七段数码管。

我们必须学习 TM1637 如何与 PIC 通信。它使用一种类似于 I²C 协议的协议，但**并非** I²C。这是 Titan 公司的工程师自行设计的一种协议。以下是我对如何使用该协议通过 PIC 与 TM1637 驱动的显示屏进行通信的解释。



## TM1637 驱动芯片

这是一款 20 引脚器件，最多可控制六个七段数码管。它还能接收来自数字键盘的输入。我们将用它来控制图 9-2 所示模块上的四个七段数码管。我们必须发送一系列命令字节，随后再发送一系列数据字节，以控制七段数码管中 LED 的亮灭。

表 9-1 列出了我们将使用的四个基本命令。

表 9-1

TM1637 命令表

| 位 7 | 位 6 | 位 5 | 位 4 | 位 3 | 位 2 | 位 1 | 位 0 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 向显示寄存器写入数据<br>普通模式<br>自动增加地址指针 |
| 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 | 读取按键扫描数据 |
| 0 | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 固定地址 |
| 0 | 1 | 0 | 0 | 1 | 0 | 0 | 0 | 测试模式 |

我们将使用普通模式，因为它允许我们向显示寄存器写入数据。TM1637 使用一个地址指针，该指针从我们最初发送给它的地址开始。之后，当我们向当前显示寄存器写入数据后，TM1637 会自动增加地址指针。

表 9-2 列出了我们将使用的六个数据寄存器及其地址。

表 9-2

七段数码管数据寄存器地址

| 位 7 | 位 6 | 位 5 | 位 4 | 位 3 | 位 2 | 位 1 | 位 0 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | CH0 显示 0 |
| 1 | 1 | 0 | 0 | 0 | 0 | 0 | 1 | CH1 显示 1 |
| 1 | 1 | 0 | 0 | 0 | 0 | 1 | 0 | CH2 显示 2 |
| 1 | 1 | 0 | 0 | 0 | 0 | 1 | 1 | CH3 显示 3 |
| 1 | 1 | 0 | 0 | 0 | 1 | 0 | 0 | CH4 显示 4 |
| 1 | 1 | 0 | 0 | 0 | 1 | 0 | 1 | CH5 显示 5 |

TM1637 允许我们调节显示器的亮度。用于亮度设置的不同命令字节如表 9-3 所示。

表 9-3

设置显示器亮度的命令字节

| 位 7 | 位 6 | 位 5 | 位 4 | 位 3 | 位 2 | 位 1 | 位 0 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 1/16 PWM 设置为 1/16 |
| 1 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | 2/16 PWM 设置为 2/16 |
| 1 | 0 | 0 | 0 | 1 | 0 | 1 | 0 | 4/16 PWM 设置为 4/16 |
| 1 | 0 | 0 | 0 | 1 | 0 | 1 | 1 | 10/16 PWM 设置为 10/16 |
| 1 | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 11/16 PWM 设置为 11/16 |
| 1 | 0 | 0 | 0 | 1 | 1 | 0 | 1 | 12/16 PWM 设置为 12/16 |
| 1 | 0 | 0 | 0 | 1 | 1 | 1 | 0 | 13/16 PWM 设置为 13/16 |
| 1 | 0 | 0 | 0 | 1 | 1 | 1 | 1 | 14/16 PWM 设置为 14/16 |

这种亮度变化是通过脉宽调制信号改变 LED 两端的电压来实现的。我们将把 LED 设置为最大亮度。注意，如果命令的第 3 位被设置为逻辑‘0’，则显示器将关闭。

由于我们只使用四个显示器，因此我们将使用前四个地址。我将这些地址称为：

1.  **第一个**：0b11000000

2.  **第二个**：0b11000001

3.  **第三个**：0b11000010

4.  **第四个**：0b11000011

为了与 TM1637 正确通信，我们必须遵循正确的流程。我认为这个流程是他们的自制协议。

流程如下。

**两条** **通信线路**

与 TM1637 通信只需要两条线路，它们是：

*   **CLK**：这是我们必须创建的伪时钟信号。其频率变化必须低于 250kHz。

*   **DIO**：这是向 TM1637 传输信息的线路。该线路上的数据只能在时钟信号为高电平时改变。

这些将是 PIC 的输出，我们可以使用任何可用的输出引脚。

**TM1637 的起始信号**

我们必须创建一个起始信号：

*   从时钟线为低电平开始，我们将 CLK 设置为逻辑‘1’。

*   同时，我们将 dio 线从低电平驱动到高电平。

*   然后我们创建一个 2μs 的延迟。

*   之后，我们将 dio 线驱动回低电平。

正是这种在时钟为高电平时，dio 线从高电平到低电平的转换被 TM1637 解释为起始信号。

**发送给 TM1637 的第一个命令信号**

我们现在必须将 TM1637 置于普通模式。这是通过发送命令 0b01000000 或 0x40 来完成的；参见表 9-1。

**TM1637 的应答信号**

TM1637 现在将通过发回应答信号来通知我们它已收到命令。TM1637 必须在第八个时钟信号的下降沿（即负沿）将 DIO 线驱动为低电平，因为此时第八位信息刚刚发送完毕。这就是应答信号。

**TM1637 的停止信号**

PIC 现在必须向 TM1637 发送一个停止信号，使其有时间将自己设置为这种普通操作模式。停止信号是通过在时钟线为高电平时将 dio 线从低电平驱动到高电平来实现的。

**另一个起始信号**

PIC 现在必须发送另一个起始信号。

**第一个地址**

PIC 现在发送它想要写入的第一个寄存器的地址。这将是 CH0 的地址，即四个七段数码管中的第一个。其二进制值为 0b11000000 或 0xC0。TM1637 将打开此寄存器，准备接收 PIC 发送给它的数据。

**另一个应答**

PIC 发送第一个地址后，TM1637 将发回应答信号。

**第一个数据**

PIC 现在发送数据以打开或关闭第一个七段数码管上的 LED。

**另一个应答**

TM1637 将发回应答信号。TM1637 还会自动增加其地址指针的内容，从而打开下一个地址寄存器，准备接收新数据。

**剩余数据**

PIC 现在发送第二个、第三个和第四个七段数码管的数据，TM1637 会在它们之间发送应答信号。

**最后的停止信号**

PIC 收到最后一个应答信号后，必须发送一个停止信号。

**设置显示器亮度**

现在 PIC 发送最后一个起始信号，随后发送一个设置显示器亮度的命令。

在此最后一个命令之后，PIC 应收到来自 TM1637 的最后一个应答，然后 PIC 将发送最后一个停止信号以结束所有通信。

这个过程看起来可能与 I²C 协议类似，但起始和停止信号不同，并且信息是串行发送的，先发送最低有效位（LSB）。而 I²C 是先发送最高有效位（MSB）。

程序必须符合上述流程，我们将创建的程序将包含两个部分：

*   第一部分允许用户设置时钟时间。这将涉及使用三个开关，它们是：
    *   PORTF 位 0 上的增量按钮

*   PORTF 位 1 上的减量按钮

*   PORTF 位 2 上的设置按钮

*   然后，在我们设置好时钟后，时间将显示在一组四个七段数码管上。时间将与外部晶振的中断同步。

时钟和 dio 线的两个输出是：

*   PORTB 位 0 上的 CLK

*   PORTB 位 1 上的 DIO

该项目的程序清单如清单 9-2 所示。


```c
1  /*
2  * 文件:   rtcFour7SegProg.c
3  * 作者: Mr H. H Ward
4  * 一组四个七段数码管，用于
5  * 显示 24 小时制时钟
6  * 创建于 2021 年 12 月 18 日, 22:27
7  */
8  // PIC32MX360F512L 配置位设置
9  // 'C' 源文件行配置语句
10  // DEVCFG3
11  #pragma config USERID = 0xFFFF
12  // DEVCFG2
13  #pragma config FPLLIDIV = DIV_2
14  #pragma config FPLLMUL = MUL_18
15  #pragma config FPLLODIV = DIV_1
16  // DEVCFG1
17  #pragma config FNOSC = PRIPLL
18  #pragma config FSOSCEN = ON
19  #pragma config IESO = OFF
20  #pragma config POSCMOD = XT
21  #pragma config OSCIOFNC = ON
22  #pragma config FPBDIV = DIV_1
23  #pragma config FCKSM = CSDCMD
24  #pragma config WDTPS = PS1048576
25  #pragma config FWDTEN = OFF
26  // DEVCFG0
27  #pragma config DEBUG = OFF
28  #pragma config ICESEL = ICS_PGx2
29  #pragma config PWP = OFF
30  #pragma config BWP = OFF
31  #pragma config CP = OFF
32  // #pragma config 语句应位于项目文件包含之前。
33  // 使用项目枚举而非 #define 来定义 ON 和 OFF。
34  #include 
35  #include 
36  //一些定义
37  #define clk     PORTBbits.RB0
38  #define dio     PORTBbits.RB1
39  #define zero    0b00111111
40  #define one     0b00000110
41  #define two     0b01011011
42  #define three   0b01001111
43  #define four    0b01100110
44  #define five    0b01101101
45  #define six     0b01111100
46  #define seven   0b00000111
47  #define eight   0b01111111
48  #define nine    0b01100111
49  #define incButton PORTFbits.RF0
50  #define decButton PORTFbits.RF1
51  #define setButton PORTFbits.RF2
52  // 声明任何变量
53  unsigned char count, secUnits, minUnits = 3, minTens = 2, hourUnits = 1, hourTens = 0, first = zero, second = one,third = two, fourth = three;
54  unsigned char n,m, nt;
55  //一些子程序
56  void debounce ()
57  {
58  TMR2 = 0;
59  while (TMR2 < 1000);
60  }
61  void delayus (unsigned int d)
62  {
63  TMR3 = 0;
64  while (TMR3 < d);
65  }
66  void tmAck ()
67  {
68  clk = 0;
69  delayus (3);
70  while (dio);
71  clk = 1;
72  delayus (3);
73  }
74  void tmStart ()
75  {
76  dio = 0;
77  delayus (3);
78  clk = 0;
79  }
80  void tmStop ()
81  {
82  clk = 0;
83  delayus (3);
84  dio = 0;
85  delayus (3);
86  clk = 1;
87  delayus (3);
88  dio = 1;
89  delayus (3);
90  }
91  void tmByteWrite (unsigned char data)
92  {
93  unsigned char i;
94  for (i = 0; i < 8; i++)
95  {
96  clk = 0;
97  delayus (3);
98  if (data & 0x01)
99  dio = 1;
100  else
101  dio = 0;
102  delayus (3);
103  clk = 1;
104  delayus (3);
105  data = data >> 1;
106  }
107  clk = 0;
108  delayus (3);
109  dio = 1;
110  delayus (3);
111  clk = 1;
112  delayus (3);
113  }
114  unsigned char tmByteRead ()
115  {
116  unsigned char i, data = 0;
117  for (i = 0; i < 8; i++)
118  {
119  data = data >> 1;
120  clk = 0;
121  delayus (3);
122  if (dio)
123  data = data | 0x80;
124  clk = 1;
125  delayus (3);
126  }
127  }
128  void displaySet()
129  {
130  tmStart();
131  tmByteWrite(0x40);
132  tmAck();
133  tmStop();
134  tmStart();
135  tmByteWrite(0xc0);
136  tmAck();
137  tmByteWrite(first);
138  tmAck();
139  tmByteWrite(second);
140  tmAck();
141  tmByteWrite(third);
142  tmAck();
143  tmByteWrite(fourth);
144  tmAck();
145  tmStop();
146  tmStart();
147  tmByteWrite(0x8f);
148  tmAck();
149  tmStop();
150  }
151  void displayMsg()
152  {
153  second = second ^(0b10000000);
154  tmStart();
155  tmByteWrite(0x40);
156  tmAck();
157  tmStop();
158  tmStart();
159  tmByteWrite(0xc0);
160  tmAck();
161  tmByteWrite(first);
162  tmAck();
163  tmByteWrite(second);
164  tmAck();
165  tmByteWrite(third);
166  tmAck();
167  tmByteWrite(fourth);
168  tmAck();
169  tmStop();
170  tmStart();
171  tmByteWrite(0x8f);
172  tmAck();
173  tmStop();
174  }
175  void setTime ()
176  {
177  while (!setButton)
178  {
179  //设置小时
180  while (!setButton)
181  {
182  displaySet();
183  first = displaynumber [hourTens];
184  if (incButton)debounce ();
185  if (incButton)
186  {
187  if (hourTens < 2)hourTens ++;
188  else hourTens = 0;
189  first = displaynumber [hourTens];
190  while (incButton);
191  debounce ();
192  while (incButton);
193  }
194  if (decButton)debounce ();
195  if (decButton)
196  {
197  if (hourTens > 0)hourTens --;
198  else hourTens = 0;
199  first = displaynumber [hourTens];
200  while (decButton);
201  debounce ();
202  while (decButton);
203  }
204  }
205  while (setButton);
206  debounce ();
207  while (setButton);
208  while (!setButton)
209  {
210  displaySet();
211  second = displaynumber [hourUnits];
212  if (incButton)debounce ();
213  if (incButton)
214  {
215  if (hourUnits < 9)hourUnits ++;
216  else hourUnits = 0;
217  second = displaynumber [hourUnits];
218  while (incButton);
219  debounce ();
220  while (incButton);
221  }
222  if (decButton)debounce ();
223  if (decButton)
224  {
225  if (hourUnits > 0)hourUnits --;
226  else hourUnits = 0;
227  second = displaynumber [hourUnits];
228  while (decButton);
229  debounce ();
230  while (decButton);
231  }
232  }
233  while (setButton);
234  debounce ();
235  while (setButton);
236  //设置分钟
237  while (!setButton)
238  {
239  displaySet();
240  third = displaynumber [minTens];
241  if (incButton)debounce ();
242  if (incButton)
243  {
244  if (minTens < 5)minTens ++;
245  else minTens = 0;
246  third = displaynumber [minTens];
247  while (incButton);
248  debounce ();
249  while (incButton);
250  }
251  if (decButton)debounce ();
252  if (decButton)
253  {
254  if (minTens > 0)minTens --;
255  else minTens = 0;
256  third = displaynumber [minTens];
257  while (decButton);
258  debounce ();
259  while (decButton);
260  }
261  }
262  debounce ();
263  while (setButton);
264  debounce ();
265  while (setButton);
266  while (!setButton)
267  {
268  displaySet();
269  fourth = displaynumber [minUnits];
270  if (incButton)debounce ();
271  if (incButton)
272  {
273  if (minUnits < 9) minUnits ++;
274  else minUnits = 0;
275  fourth = displaynumber [minUnits];
276  while (incButton);
277  debounce ();
278  while (incButton);
279  }
280  if (decButton)debounce ();
281  if (decButton)
282  {
283  if (minUnits > 0) minUnits --;
284  else minUnits = 0;
285  fourth = displaynumber [minUnits];
286  while (decButton);
287  debounce ();
288  while (decButton);
289  }
290  }
291  debounce ();
292  while (setButton);
293  debounce ();
294  while (setButton);
295  return;
296  }
297  }
298  void  __ISR(0, ipl1) T1Interrupt()
299  {
300  mT1ClearIntFlag();
301  mT1IntEnable( 0);
302  secUnits ++;
303  PORTA = secUnits;
304  displayMsg();
305  mT1IntEnable( 1);
306  }
307  main (void)
308  {
309  // 设置定时器
310  T1CON = 0x8002;
311  T2CON = 0x8070;
312  T3CON = 0x8070;
313  //初始化端口等
314  TRISA = 0x00000080;
315  TRISB = 0x00000000;
316  TRISC = 0x00000000;
317  TRISD = 0x00000007;
318  TRISE = 0x00000000;
319  PORTA = 0;
320  PORTB = 0;
321  PORTC = 0;
322  PORTD = 0;
323  PORTE = 0;
324  AD1PCFG = 0xFFFF;
325  AD1CON1 = 0;
326  OSCCONbits.SOSCEN = 1;
327  DDPCONbits.JTAGEN = 0;
328  PR1 = 32767;
329  __builtin_disable_interrupts();
330  mT1ClearIntFlag();
331  mT1SetIntPriority( 1);
332  INTEnableSystemSingleVectoredInt();
333  mT1IntEnable( 0);
334  __builtin_enable_interrupts();
335  setTime ();
336  mT1IntEnable( 1);
337  while (1)
338  {
339  if (secUnits == 60)
340  {
341  minUnits ++;
342  secUnits = 0;
343  if (minUnits == 10)
344  {
345  minUnits = 0;
346  minTens ++;
347  if (minTens == 6)
348  {
349  minTens = 0;
350  hourUnits ++;
351  if (hourTens < 2)
352  {
353  if (hourUnits == 10)
354  {
355  hourUnits = 0;
356  hourTens ++;
357  }
358  }
359  else if (hourTens == 2)
360  {
361  if (hourUnits == 4)
362  {
363  hourUnits = 0;
364  hourTens =0;
365  }
366  }
367  }
368  }
369  fourth = displaynumber [minUnits];
370  third = displaynumber [minTens];
371  second = displaynumber [hourUnits];
372  first = displaynumber [hourTens];
373  }
374  }
375  }
清单 9-2.
```


## 清单 9-2 分析

第 1–35 行与清单 9-1 中的内容相同，仅部分注释有所差异。

第 37 和 38 行定义了 CLK 和 DIO 线所分配的输出端口。

第 39–48 行定义了要发送到七段数码管以显示相应数字的二进制值对应的段码。此模块上的七段数码管为共阴极类型。

第 49–51 行将三个按钮分配给 PIC 的输入引脚。

第 53 和 54 行声明了常用变量，并为其中一些变量赋予了初始值。这样做的目的是，当 PIC 上电时，四个七段数码管上会显示一些预设的数字。请注意，这里我们使用的是十进制值，而非十六进制值。这是因为我们没有使用 ASCII 码进行显示。

第 55–69 行是程序中使用的两个延时子程序。

第 70–82 行建立了一个数组，用于存储数字 0 到 9 的二进制值。请注意，这些段码已在第 40–48 行中定义。

第 84–88 行建立了名为“delayus”的子程序，用于创建基于微秒分辨率的延时。该延时使用了定时器 3。

```
第 89 行 void tmStart ()
```

该行创建了一个子程序，用于生成 TM1637 的启动信号。

```
第 91 行 clk = 1;
```

该行将时钟信号置为高电平。

```
第 92 行 dio = 1;
```

该行将 DIO 信号置为高电平。

```
第 93 行 delayμs (2);
```

该行调用微秒延时子程序，创建一个 2 微秒的延时。这仅仅是为了让 DIO 线保持高电平一小段时间。

```
第 94 行 dio = 0;
```

该行将 DIO 线置为低电平。正是当 CLK 线为高电平时，DIO 线从高电平到低电平的跳变构成了发送给 TM1637 的启动信号。

```
第 96 行 void tmAck ()
```

该行创建了一个子程序，用于设置 PIC 以等待来自 TM1637 的应答信号。

```
第 98 行 clk = 0;
```

该行简单地将时钟信号置为低电平。

```
第 99 行 delayus (5);
```

该行使 PIC 等待 5 微秒。

```
第 100 行 while (dio);
```

该行使 PIC 在 DIO 线为高电平时保持空闲状态。

TM1637 会通过将 DIO 线拉低来发送应答信号。第 98 行的指令将时钟信号置为低电平，以产生下降沿，告知 TM1637 将应答信号发送回 PIC。TM1637 通过将 DIO 线拉低来发送应答信号。第 100 行的指令使 PIC 等待此事件发生。

第 101 和 102 行将时钟信号置为高电平，然后等待 2 微秒，再于第 103 行将时钟信号置回低电平。

```
第 105 行 void tmStop ()
```

该子程序创建了 PIC 必须发送给 TM1637 的停止信号。

该子程序将 clk 和 dio 线都置为低电平。然后它将 clk 置为高电平，再将 dio 置为高电平。正是当 clk 为高电平时，dio 线从低电平到高电平的跳变构成了停止信号。

```
第 115 行 void tmByteWrite (unsigned char tmByte)
```

该子程序允许 PIC 每次一位地向 TM1637 发送 8 位数据，即一个字节。该子程序期望接收一个值，该值会被复制到局部变量“tmByte”中。

```
第 117 行 for (m = 0; m <8; m++)
```

该行创建了一个“for 循环”，循环执行八次，每次处理一个位。

```
第 119 行  clk = 0;
```

该行将 clk 线置为低电平。这是为了确保在 dio 线上发送数据时，时钟信号为低电平。

```
第 120 行 if (tmByte & 0x01) dio = 1;
```

该行测试“tmByte”的最低有效位（即位 0）是否为逻辑‘1’。这是通过将变量“tmByte”中的 8 位数据与数据 0x01（二进制为 0b00000001）进行逻辑与运算来实现的。只有当“tmByte”的最低有效位为逻辑‘1’时，此逻辑与测试结果才为真。这意味着我们只是在测试“tmByte”的最低有效位是否为逻辑‘1’。如果是，则必须将 dio 线置为逻辑‘1’。这正是第 120 行指令所执行的操作。

```
第 121 行 else dio = 0;
```

这是当第 120 行的测试结果为假时，PIC 必须执行的操作。如果测试结果为假，则意味着最低有效位是逻辑‘0’。请注意，如果第 120 行的测试结果为真，则 PIC 会跳过此指令。

```
第 122 行 delayμs (3);
```

该行创建一个 3 微秒的延时。

```
第 123 行 tmByte = tmByte >> 1;
```

该行将变量“tmByte”中的 8 位数据右移一位。表 9-4 中的示例有助于解释所发生的情况。

表 9-4.

| **示例数据** | **最高有效位****位 7** | **位 6** | **位 5** | **位 4** | **位 3** | **位 2** | **位 1** | **最低有效位****位 0** |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 移位前 | 1 | 1 | 0 | 0 | 1 | 0 | 0 | 1 |
| 移位后 | 0 | 1 | 1 | 0 | 0 | 1 | 0 | 0 |

我们可以看到，移位前最低有效位上的数据丢失了，最低有效位被原来位 1 上的数据取代。同时，最高有效位现在被逻辑‘0’取代，原来位 7 上的数据移到了位 6，依此类推。

当 PIC 循环执行“for 循环”时，此指令将数据位移动到最低有效位，为第 120 行的下一次测试做准备。

```
第 124 行 clk = 1;
```

该行现在将 clk 信号置为高电平。

```
第 125 行 delayμs (3);
```

该行创建一个 3 微秒的延时。

PIC 现在再循环执行“for 循环”七次，以便将变量“tmByte”中的所有 8 位数据发送给 TM1637。请注意，它首先发送最低有效位。

```
第 128 行 void displaySet()
```

这是一个子程序，用于向 TM1637 发送命令和数据，以初始化设置七段数码管。

```
第 130 行 tmStart();
```

该行调用子程序发送初始启动信号。

```
第 131 行 tmByteWrite(0x40);
```

该行调用子程序向 TM1637 发送一个字节的数据。该指令将发送值 0x40，该值会被复制到局部变量“tmByte”中。此值 0x40 是将 TM1637 设置为正常模式的命令数据；参见表 9-1。

```
第 132 行 tmAck();
```

该行调用“tmAck”子程序，使 PIC 等待来自 TM1637 的应答信号。

```
第 133 行 tmStop();
```

该行使 PIC 生成停止信号。

```
第 134 行 tmStart();
```

该行创建另一个启动信号。

```
第 135 行 tmByteWrite(0xC0);
```

该行将数据 0xC0 发送给 TM1637。0xC0 是第一个七段数码管的地址；参见表 9-2。

```
第 136 行 tmAck();
```

该行调用“tmAck”子程序，使 PIC 等待来自 TM1637 的应答信号。

```
第 137 行 tmByteWrite(first);
```

该行将变量“first”中的数据发送给 TM1637。这是将相应的数字发送到四个七段数码管中的第一个的数据。这将是小时十位数显示的数据。变量“first”已在第 53 行声明。它被赋予了由术语“zero”标识的初始值。术语“zero”已在第 39 行定义为将在七段数码管上显示数字“0”的二进制值。发送完此数据后，TM1637 会自动递增地址指针，使其现在指向下一个七段数码管的地址。这为下一个要发送给 TM1637 的数据做好了准备。

```
第 138 行 tmAck();
```

该行调用“tmAck”子程序，使 PIC 等待来自 TM1637 的应答。

第 139–146 行将数据发送到其余七段数码管，以显示相应的值，即变量“second、third 和 fourth”中的数据；参见第 53 行。

```
第 147 行 tmByteWrite(0x8F);
```

该行将数据 0x8F 发送给 TM1637。此值用于将显示亮度设置为最大。

PIC 现在等待来自 TM1637 的应答，然后向 TM1637 发送最终的停止信号。

```
第 151 行 void displayMsg()
```



这与第 128 行创建的“displaySet”子程序略有不同。“displaySet”子程序由允许用户设置时间的子程序调用，而“displayMsg”子程序则由 ISR 调用。

这两个子程序之间的唯一区别在于第 153 行。

```
Line 153 second = second ^(0b10000000);
```

该指令对变量“second”中的数据与数据 0b10000000 执行逻辑异或运算。每次 PIC 执行此指令时，都会使变量“second”的最高有效位（第 7 位）在逻辑‘1’和逻辑‘0’之间来回切换。正是变量“second”的这个最高有效位控制着七段数码管中小时个位与分钟十位之间的冒号是否点亮。该最高有效位为逻辑‘1’时，冒号点亮；为逻辑‘0’时，冒号熄灭。我们应该意识到，由于此子程序是在 ISR 内部调用的，因此这种切换动作将每秒发生一次。这将使冒号持续闪烁，亮一秒，灭一秒。

“displayMsg”子程序中的其余指令与“displaySet”子程序完全相同。然而，这一处差异意味着我们不能共用同一个子程序。

```
Line 175 void setTime ()
```

这将创建一个允许用户将显示时间设置为正确时间的子程序。其工作方式与清单 9-1 中的“setTime”子程序类似。这里只有几处细微差别，我们将逐一查看。

```
Line 182 displaySet();
```

这简单地调用了“displaySet”子程序，以便在我们进行更改时显示变化。

```
Line 183 first = displaynumber [hourTens];
```

这将变量“first”加载为数组“displaynumber”中由变量“hourTens”存储的值所指示的内存位置的内容。目前，由于我们尚未递增或递减变量“hourTens”，因此它仍将保持第 53 行所述的初始值“0”。这意味着 PIC 会将变量“first”加载为数组“displaynumber”中第一个内存位置的内容。这由短语“zero”表示；参见第 72 行。该短语“zero”已在第 39 行定义为二进制值 0b00111111。这是在七段数码管上显示数字 0 所需的数据。

第 183 至 192 行是递增或递减变量“hourTens”以将其设置为我们所需值的指令。

第 193 至 297 行对变量 second、third 和 fourth 执行类似操作，以正确设置时间。请注意，我使用第一个七段数码管显示“小时十位”，小时个位显示在第二个数码管，分钟十位显示在第三个数码管，分钟个位显示在第四个数码管。

第 298 至 306 行是 ISR 指令。它们与清单 9-1 的 ISR 指令类似。在第 436 行，我们调用了子程序“displayMsg();”。该子程序负责控制显示屏上冒号的亮灭。

第 307 至 375 行是程序的主要指令。其中大部分之前已经介绍过。

```
Line 312 T3CON = 0x8070;
```

这用于设置定时器 3，因为我们将其用于微秒级延时。请注意，这里与其他两个定时器一样，我在设置定时器时并未将其关闭。两种方式都可行，但您可以选择采用这种方式，也可以采用在设置定时器及任何其他控制寄存器时将其关闭的做法。

第 338 行至第 374 行之间的 while 循环允许中断以一秒的间隔更新显示。

第 369 至 372 行允许 PIC 将变量 fourth、third、second 和 first 加载为来自数组“displaynumber”中内存位置的相应更新数据。

需要查看的指令很多，但我希望这个简洁的分析，结合对另一个清单的引用，能帮助您理解这些指令的工作原理。只有更深入地理解我们所使用的指令，我们才能成为更好的程序员。

图 9-3 展示了使用四个七段数码管工作的 24 小时时钟。

![](img/539537_1_En_9_Fig3_HTML.jpg)

一张照片，显示一个四位七段数码管，上面以 24 小时格式显示时间，并通过导线连接到一块 PCB 上。

图 9-3
四个七段数码管上的 24 小时时钟

## 本章小结

在本章中，我们探讨了如何利用辅助振荡器创建一个非常精确的 24 小时时钟显示。我们学习了如何在 LCD 上显示时钟，然后在一个包含四个七段数码管的有用模块上显示时钟。我们研究了如何让 PIC 与 TM1637 IC 通信，从而控制这四个七段数码管。

在接下来的两章中，我们将研究两个完全集成的 RTC（实时时钟）系统。第一个将使用 PIC 外部的有用模块，该模块被 Arduino 用来提供实时时钟。它使用 DS1307 IC 与 RTC 模块通信。

然后，在第 11 章中，我们将研究 32 位 PIC 内部集成的实时时钟模块。这使得 32 位 PIC 非常有用，因为您无需购买昂贵的模块即可创建实时时钟程序；您只需要一个运行在 32.768kHz 的外部晶体振荡器。

