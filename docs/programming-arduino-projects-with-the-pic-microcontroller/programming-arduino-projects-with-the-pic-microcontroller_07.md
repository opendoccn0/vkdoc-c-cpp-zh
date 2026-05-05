# 7. 使用键盘

在本章中，我们将对两种类型的键盘进行编程，为我们的房屋或房间的入口提供安全保障。第一个键盘将是一个 3×4 的键盘，使用更传统的按键类型。一个典型的电路板如图 7-1 所示。

![../images/512435_1_En_7_Chapter/512435_1_En_7_Fig1_HTML.jpg](img/512435_1_En_7_Fig1_HTML.jpg)

图 7-1

传统键盘电路板

另一种键盘是更薄的薄膜型，是一个 4×4 的键盘。如图 7-2 所示。

![../images/512435_1_En_7_Chapter/512435_1_En_7_Fig2_HTML.jpg](img/512435_1_En_7_Fig2_HTML.jpg)

图 7-2

4 `×` 4 薄膜键盘

本章的最后部分将介绍如何使用 8×8 点阵显示器来显示数字或字母。矩阵显示器如图 7-3 所示。控制此显示器的程序将使用 Max7219 驱动 IC。为了使用该 IC，我们将研究二维数组的使用。

![../images/512435_1_En_7_Chapter/512435_1_En_7_Fig3_HTML.jpg](img/512435_1_En_7_Fig3_HTML.jpg)

图 7-3

8 `×` 8 点阵显示器

阅读完本章后，您将学会如何使用这些键盘，以及为什么我们需要上拉或下拉电阻。您还将学会如何实现一个二维数组来向点阵显示器加载数据，以及如何使用 Max7219 驱动芯片。



## 传统 3×4 键盘输入

通过本程序，我们将使用一个 3×4 的数字键盘来控制房间的进入。程序将允许用户设置一个四位数字密码，任何想要进入房间的人都必须匹配该密码。试图进入房间的人将有三次机会输入正确的密码。如果第三次尝试失败，他们将被锁定在外。

程序将使用 LCD 向用户显示信息。LCD 将连接到 PORTB，我们将使用 `4bitLCDPortb.h` 头文件来控制它。我们还将使用 `conFigInternalOscNoWDTNoLVP.h`，这意味着我们将使用设置为 8MHz 的内部振荡器。

本程序中使用的数字键盘如图 7-4 所示。

![../images/512435_1_En_7_Chapter/512435_1_En_7_Fig4_HTML.jpg](img/512435_1_En_7_Fig4_HTML.jpg)

图 7-4

3×4 键盘模块

这是一个由 Matrixmultimedia 制造的模块；它有一个九针 D 型连接器，可以连接到原型板上。该板的电路图如图 7-5 所示。

![../images/512435_1_En_7_Chapter/512435_1_En_7_Fig5_HTML.jpg](img/512435_1_En_7_Fig5_HTML.jpg)

图 7-5

3×4 键盘电路图

有三个内部电阻 R1、R2 和 R3，用于限制施加到开关上的电流。有四个下拉电阻 R4、R5、R6 和 R7，用于确保当开关未被按下时，逻辑电平变为逻辑‘0’。

### 上拉或下拉的必要性

图 7-6 显示了一个 4×4 键盘的基本电路。然而，其工作原理与 3×4 键盘相同。

![../images/512435_1_En_7_Chapter/512435_1_En_7_Fig6_HTML.jpg](img/512435_1_En_7_Fig6_HTML.jpg)

图 7-6

键盘高电平有效的基本电路

基本概念是，你只需接通连接到四行的其中一个开关。实际上，这些行将连接到 PIC 的输出端，PIC 会根据设备是高电平有效还是低电平有效，分别向相关输出端（进而向相关行）发送 5V（即逻辑‘1’）或 0V（即逻辑‘0’）。在图 7-6 中，我们只显示了第 1 行连接到 5V，而其他三行都连接到 0V。现在我们只需监测来自每个列的 PIC 输入。如果 PIC 的四个输入中的任何一个变为 5V（即逻辑‘1’），则意味着该行上的四个键盘按钮之一已被按下。在图 7-6 中，我们可以看到 RB3 输入上有 5V 电压，该输入连接到第 1 列。由于我们知道键盘的布局，我们可以将其解释为键盘上标记为‘1’的按键。

我们将遇到的问题是在连接到第 2、3 和 4 列的其他输入上的电压是多少。仿真软件“Tina”显示它们分别为 1.25V、1.67V 和 1.67V。在图 7-6 所示的布局中，PIC 的那三个输入就是我们所说的“悬空”状态。实际上，我们无法确定输入上会出现什么电压。它们可能浮动到逻辑‘1’或逻辑‘0’。我们理想的情况是希望 PIC 上未连接的输入浮动到逻辑‘0’，这样我们就能在四个输入中只检测到一个逻辑‘1’。这是因为只有一个按键被按下。在任何电子设备中，尤其是微电子设备中，我们绝不应让输入悬空，因为根据墨菲定律，它们很可能会浮动到错误的逻辑电平。

### 下拉电阻

对于图 7-6 所示电路的问题，解决方案是：在所有未切换到有效电平（本例中为高电平有效，即逻辑‘1’）的 PIC 输入上，我们必须将其输入拉到相反的逻辑电平。在这种情况下，我们必须将输入下拉到逻辑‘0’。

为此，我们需要将电路更改为图 7-7 所示的布局。

![../images/512435_1_En_7_Chapter/512435_1_En_7_Fig7_HTML.jpg](img/512435_1_En_7_Fig7_HTML.jpg)

图 7-7

带下拉电阻的键盘电路

在这种布局下，PIC 的所有四个输入都通过 1kΩ 电阻连接到地或 0V。如果行上的开关如图 7-7 所示，那么没有电流流过连接到三个输入 RB0、RB1 和 RB2 的任何 1kΩ 电阻，因为它们处于开路状态。这意味着这些电阻两端没有电压降，因此这些输入端的电压为 5μV 或逻辑‘0’，如图 7-7 所示。输入 RB3 的电压为 5V，因为第 1 行的开关闭合，所以 5V 连接到第 1 行。然后，如图中所示，通过键盘‘1’上的开关，将 5V（逻辑‘1’）直接提供给输入 RB3。

那么，为什么我们在输入端和地之间放置 1kΩ 电阻呢？这仅仅是为了限制流过键盘开关的电流。如果没有电阻，我们将把 5V 电源直接短路到地，很可能导致键盘起火。一个 1kΩ 的电阻会将电流限制在 5mA 左右。这种布局称为使用下拉电阻。你可以使用更高阻值的电阻来进一步限制电流；100kΩ 的电阻会将电流降低到约 50μA。

### 上拉电阻

对于某些键盘，我们可以使用相反的逻辑（即低电平有效）。实际上，选择低电平有效还是高电平有效取决于我们以及我们在电路中连接基本键盘的方式。有时低电平有效比高电平有效更可取。这就是我们在第二个程序中连接薄膜键盘的方式。电路布局如图 7-8 所示。

![../images/512435_1_En_7_Chapter/512435_1_En_7_Fig8_HTML.jpg](img/512435_1_En_7_Fig8_HTML.jpg)

图 7-8

带下拉电阻的键盘电路

在这种布局下，仍然是编号为‘1’的按键被按下，但现在我们在输入端寻找的是逻辑‘0’（即 0V）。如预期，唯一为 0V 的输入是 RB3。在这种布局下，四个电阻现在都连接到 +5V。现在，如果没有电流流过电阻，输入端将变为 5V，因为其各自的电阻上没有电压降。唯一有路径连接到地的开关是开关‘1’，因此只有输入 RB3 变为 0V。

同样，需要电阻来限制流过开关的电流，使其不超过 5mA。

这种布局称为使用上拉电阻。由于这是最常用的布局，Microchip 的所有 PIC 都在 PIC 内部的某个端口上连接了这些上拉电阻。对于 PIC18F4525，PORTB 上的所有输入都提供了这些上拉电阻供我们使用。如果我们使用 PORTB 输入上的这些内部上拉电阻，就意味着我们在电路设计中无需在外部添加它们。我们可以根据偏好启用或禁用它们的使用。

键盘程序的电路如图 7-9 所示。

![../images/512435_1_En_7_Chapter/512435_1_En_7_Fig9_HTML.jpg](img/512435_1_En_7_Fig9_HTML.jpg)

图 7-9

键盘程序的电路图



### 传统键盘程序

由于我们将使用图 7-4 所示的 Matrixmultimedia 模块，因此不需要任何上拉或下拉电阻，因为该模块在所有四个输入引脚上都使用了下拉电阻。这意味着键盘采用高电平有效配置，即按键按下时输入为逻辑“1”，未按下时输入为逻辑“0”。

完整代码如代码清单 7-1 所示。



```
1\.   /*
2\.   * 文件: keypadCodedProg.c
3\.   作者: H H Ward
4\.   用于控制房间进入的程序
5\.   为 PIC18f4525 编写*
6\.   创建于 2020 年 12 月 23 日，13:09
7\.   */
8\.   #include 
9\.   #include 
10\.   #include 
11\.   unsigned char lcdData, lcdTempData, rsLine, datain, dataout, olddatain = 0, newdatain = 0;
12\.   unsigned char n, count, code, code0, code1, code2, code3, codea, codeb, codec, coded, attempts=0;
13\.   #define motor PORTDbits.RD0
14\.   #define buzzer PORTDbits.RD1
15\.   void debounce ()
16\.   {
17\.   TMR0 = 0;
18\.   while (TMR0 < 100);
19\.   }
20\.   void delay (unsigned char t)
21\.   {
22\.   for (n = 0; n < t; n ++)
23\.   {
24\.   TMR0 = 0;
25\.   while (TMR0 < 255);
26\.   }
27\.   }
28\.   void setCode ()
29\.   {
30\.   PORTCbits.RC0 = 1;
31\.   PORTCbits.RC1 = 0;
32\.   PORTCbits.RC2 = 0;
33\.   {
34\.   if (PORTCbits.RC4 == 1)
35\.   {
36\.   debounce ();
37\.   if (PORTCbits.RC4 == 1)
38\.   {
39\.   lcdData = 0x31;
40\.   lcdOut();
41\.   code = 0x31;
42\.   }
43\.   while (PORTCbits.RC4 == 1);
44\.   }
45\.   if (PORTCbits.RC5 == 1)
46\.   {
47\.   debounce ();
48\.   if (PORTCbits.RC5 == 1)
49\.   {
50\.   lcdData = 0x34;
51\.   lcdOut();
52\.   code = 0X34;
53\.   }
54\.   while (PORTCbits.RC5 == 1);
55\.   }
56\.   if (PORTCbits.RC6 == 1)
57\.   {
58\.   debounce ();
59\.   if (PORTCbits.RC6 == 1)
60\.   {
61\.   lcdData = 0x37;
62\.   lcdOut();
63\.   code = 0x37;
64\.   }
65\.   while (PORTCbits.RC6 == 1);
66\.   }
67\.   if (PORTCbits.RC7 == 1)
68\.   {
69\.   debounce ();
70\.   if (PORTCbits.RC7 == 1)
71\.   {
72\.   lcdData = 0x2A;
73\.   lcdOut();
74\.   code = 0x2A;
75\.   }
76\.   while (PORTCbits.RC7 == 1);
77\.   }
78\.   }
79\.   PORTCbits.RC0 = 0;
80\.   PORTCbits.RC1 = 1;
81\.   PORTCbits.RC2 = 0;
82\.   {
83\.   if (PORTCbits.RC4 == 1)
84\.   {
85\.   debounce ();
86\.   if (PORTCbits.RC4 == 1)
87\.   {
88\.   lcdData = 0x32;
89\.   lcdOut();
90\.   code = 0x32;
91\.   }
92\.   while (PORTCbits.RC4 == 1);
93\.   }
94\.   if (PORTCbits.RC5 == 1)
95\.   {
96\.   debounce ();
97\.   if (PORTCbits.RC5 == 1)
98\.   {
99\.   lcdData = 0x35;
100\.   lcdOut();
101\.   code = 0x35;
102\.   }
103\.   while (PORTCbits.RC5 == 1);
104\.   }
105\.   if (PORTCbits.RC6 == 1)
106\.   {
107\.   debounce ();
108\.   if (PORTCbits.RC6 == 1)
109\.   {
110\.   lcdData = 0x38;
111\.   lcdOut();
112\.   code = 0x38;
113\.   }
114\.   while (PORTCbits.RC6 == 1);
115\.   }
116\.   if (PORTCbits.RC7 == 1)
117\.   {
118\.   debounce ();
119\.   if (PORTCbits.RC7 == 1)
120\.   {
121\.   lcdData = 0x30;
122\.   lcdOut();
123\.   code = 0x30;
124\.   }
125\.   while (PORTCbits.RC7 == 1);
126\.   }
127\.   }
128\.   PORTCbits.RC0 = 0;
129\.   PORTCbits.RC1 = 0;
130\.   PORTCbits.RC2 = 1;
131\.   {
132\.   for (n = 0; n < 3; n++)
133\.   {
134\.   if (PORTCbits.RC4 == 1)
135\.   {
136\.   debounce ();
137\.   if (PORTCbits.RC4 == 1)
138\.   {
139\.   lcdData = 0x33;
140\.   lcdOut();
141\.   code = 0x33;
142\.   }
143\.   while (PORTCbits.RC4 == 1);
144\.   }
145\.   if (PORTCbits.RC5 == 1)
146\.   {
147\.   debounce ();
148\.   if (PORTCbits.RC5 == 1)
149\.   {
150\.   lcdData = 0x36;
151\.   lcdOut();
152\.   code = 0x36;
153\.   }
154\.   while (PORTCbits.RC5 == 1);
155\.   }
156\.   if (PORTCbits.RC6 == 1)
157\.   {
158\.   debounce ();
159\.   if (PORTCbits.RC6 == 1)
160\.   {
161\.   lcdData = 0x39;
162\.   lcdOut();
163\.   code = 0x39;
164\.   }
165\.   while (PORTCbits.RC6 == 1);
166\.   }
167\.   if (PORTCbits.RC7 == 1)
168\.   {
169\.   debounce ();
170\.   if (PORTCbits.RC7 == 1)
171\.   {
172\.   lcdData = 0x23;
173\.   lcdOut();
174\.   code = 0x23;
175\.   }
176\.   while (PORTCbits.RC7 == 1);
177\.   }
178\.   }
179\.   }
180\.   }
181\.   void getCode()
182\.   {
183\.   PORTCbits.RC0 = 1;
184\.   PORTCbits.RC1 = 0;
185\.   PORTCbits.RC2 = 0;
186\.   {
187\.   if (PORTCbits.RC4 == 1)
188\.   {
189\.   debounce ();
190\.   if (PORTCbits.RC4 == 1)
191\.   {
192\.   lcdData = 0x2A;
193\.   lcdOut();
194\.   code = 0x31;
195\.   }
196\.   while (PORTCbits.RC4 == 1);
197\.   }
198\.   if (PORTCbits.RC5 == 1)
199\.   {
200\.   debounce ();
201\.   if (PORTCbits.RC5 == 1)
202\.   {
203\.   lcdData = 0x2A;
204\.   lcdOut();
205\.   code = 0X34;
206\.   }
207\.   while (PORTCbits.RC5 == 1);
208\.   }
209\.   if (PORTCbits.RC6 == 1)
210\.   {
211\.   debounce ();
212\.   if (PORTCbits.RC6 == 1)
213\.   {
214\.   lcdData = 0x2A;
215\.   lcdOut();
216\.   code = 0x37;
217\.   }
218\.   while (PORTCbits.RC6 == 1);
219\.   }
220\.   if (PORTCbits.RC7 == 1)
221\.   {
222\.   debounce ();
223\.   if (PORTCbits.RC7 == 1)
224\.   {
225\.   lcdData = 0x2A;
226\.   lcdOut();
227\.   code = 0x2A;
228\.   }
229\.   while (PORTCbits.RC7 == 1);
230\.   }
231\.   }
232\.   PORTCbits.RC0 = 0;
233\.   PORTCbits.RC1 = 1;
234\.   PORTCbits.RC2 = 0;
235\.   {
236\.   if (PORTCbits.RC4 == 1)
237\.   {
238\.   debounce ();
239\.   if (PORTCbits.RC4 == 1)
240\.   {
241\.   lcdData = 0x2A;
242\.   lcdOut();
243\.   code = 0x32;
244\.   }
245\.   while (PORTCbits.RC4 == 1);
246\.   }
247\.   if (PORTCbits.RC5 == 1)
248\.   {
249\.   debounce ();
250\.   if (PORTCbits.RC5 == 1)
251\.   {
252\.   lcdData = 0x2A;
253\.   lcdOut();
254\.   code = 0x35;
255\.   }
256\.   while (PORTCbits.RC5 == 1);
257\.   }
258\.   if (PORTCbits.RC6 == 1)
259\.   {
260\.   debounce ();
261\.   if (PORTCbits.RC6 == 1)
262\.   {
263\.   lcdData = 0x2A;
264\.   lcdOut();
265\.   code = 0x38;
266\.   }
267\.   while (PORTCbits.RC6 == 1);
268\.   }
269\.   if (PORTCbits.RC7 == 1)
270\.   {
271\.   debounce ();
272\.   if (PORTCbits.RC7 == 1)
273\.   {
274\.   lcdData = 0x2A;
275\.   lcdOut();
276\.   code = 0x30;
277\.   }
278\.   while (PORTCbits.RC7 == 1);
279\.   }
280\.   }
281\.   PORTCbits.RC0 = 0;
282\.   PORTCbits.RC1 = 0;
283\.   PORTCbits.RC2 = 1;
284\.   {
285\.   for (n = 0; n < 3; n++)
286\.   {
287\.   if (PORTCbits.RC4 == 1)
288\.   {
289\.   debounce ();
290\.   if (PORTCbits.RC4 == 1)
291\.   {
292\.   lcdData = 0x2A;
293\.   lcdOut();
294\.   code = 0x33;
295\.   }
296\.   while (PORTCbits.RC4 == 1);
297\.   }
298\.   if (PORTCbits.RC5 == 1)
299\.   {
300\.   debounce ();
301\.   if (PORTCbits.RC5 == 1)
302\.   {
303\.   lcdData = 0x2A;
304\.   lcdOut();
305\.   code = 0x36;
306\.   }
307\.   while (PORTCbits.RC5 == 1);
308\.   }
309\.   if (PORTCbits.RC6 == 1)
310\.   {
311\.   debounce ();
312\.   if (PORTCbits.RC6 == 1)
313\.   {
314\.   lcdData = 0x2A;
315\.   lcdOut();
316\.   code = 0x39;
317\.   }
318\.   while (PORTCbits.RC6 == 1);
319\.   }
320\.   if (PORTCbits.RC7 == 1)
321\.   {
322\.   debounce ();
323\.   if (PORTCbits.RC7 == 1)
324\.   {
325\.   lcdData = 0x2A;
326\.   lcdOut();
327\.   code = 0x23;
328\.   }
329\.   while (PORTCbits.RC7 == 1);
330\.   }
331\.   }
332\.   }
333\.   }
334\.   void main ()
335\.   {
336\.   PORTA = 0;
337\.   PORTB = 0;
338\.   PORTC = 0;
339\.   PORTD = 0;
340\.   TRISA = 0b00010000;
341\.   TRISB = 0x00;
342\.   TRISC = 0b11110000;
343\.   TRISD = 0x00;
344\.   ADCON0 = 0x00;
345\.   ADCON1 = 0x0F;
346\.   OSCCON = 0b01110000;
347\.   OSCTUNE = 0b10000000;
348\.   T0CON = 0b11000111;
349\.   setUpTheLCD ();
350\.   clearTheScreen ();
351\.   writeString ("Set your code");
352\.   line2 ();
353\.   code = 0x25;
354\.   while (code == 0x25) setCode ();
355\.   code0=code;
356\.   code = 0x25;
357\.   while (code == 0x25) setCode ();
358\.   code1=code;
359\.   code = 0x25;
360\.   while (code == 0x25) setCode ();
361\.   code2=code;
362\.   code = 0x25;
363\.   while (code == 0x25) setCode ();
364\.   code3=code;
365\.   clearTheScreen ();
366\.   enter: writeString ("Input Code");
367\.   line2 ();
368\.   delay(10);
369\.   code = 0X25;
370\.   while (code == 0X25) getCode ();
371\.   codea = code;
372\.   code = 0x25;
373\.   while (code == 0X25) getCode ();
374\.   codeb = code;
375\.   code = 0x25;
376\.   while (code == 0X25) getCode ();
377\.   codec = code;
378\.   code = 0x25;
379\.   while (code == 0X25) getCode ();
380\.   coded = code;
381\.   delay (30);
382\.   clearTheScreen();
383\.   if ((code0 == codea)&(code1 == codeb)&(code2 == codec)&(code3 == coded))
384\.   {
385\.   writeString ("Code OK Enter");
386\.   attempts = 0;
387\.   motor = 1;
388\.   buzzer = 1;
389\.   delay(120);
390\.   motor = 0;
391\.   buzzer = 0;
392\.   clearTheScreen ();
393\.   goto enter;
394\.   }
395\.   else
396\.   {
397\.   if (attempts < 2)
398\.   {
399\.   clearTheScreen ();
400\.   writeString ("Incorrect Code");
401\.   line2();
402\.   writeString ("Try again");
403\.   count = 0;
404\.   delay (30);
405\.   clearTheScreen ();
406\.   attempts++;
407\.   goto enter;
408\.   }
409\.   clearTheScreen ();
410\.   writeString("Locked Out");
411\.   attempts = 0;
412\.   motor = 0;
413\.   delay(240);
414\.   clearTheScreen ();
415\.   goto enter;
416\.   }
417\.   }
清单 7-1
传统 3×4 键盘
```



### 清单 7-1 分析

该程序分为两部分。第一部分允许用户设置门锁的四位密码。第二部分允许用户输入密码以进入。程序随后会将用户输入的四位密码与之前存储的密码进行比对。如果两者相同，程序将驱动连接在 PIC 其中一个输出端的电磁阀来开门。同时，它还会触发连接在 PIC 另一个输出端的蜂鸣器，作为允许进入的音频信号。然后，经过短暂时间后，这两个输出端将关闭。

如果用户输入的密码不正确，用户将还有两次尝试机会，之后将被锁定。将使用一个 LCD 屏幕向用户显示相应的信息。

程序使用第 28 行至第 180 行之间的“setCode”子程序，允许用户设置进入密码。然后，它使用第 181 行至第 333 行之间的“getCode”子程序，扫描键盘等待按键按下以允许进入。键盘的操作方式之前已经描述过。三个列通过 PIC 的三个输出端连接到+5V 电源（见图 7-9）。在本程序中，这三个输出端连接到 RC0、RC1 和 RC2。

三个列中的每一列都有四个按键，当按下时，会将特定列的 5V 电压连接到按键所在行对应的输入端；也就是说，第 0 行连接到 PIC 的一个输入端，在程序中是 RC4；第 1 行连接到 RC5；第 2 行连接到 RC6；第 3 行连接到 RC7。

其工作原理是：如果 RC0 输出 5V，而 RC1 和 RC2 为 0V，并且 RC4 输入变为逻辑‘1’，那么一定是键盘上的数字‘1’被按下了。

类似地，如果 RC0 输出 0V，而 RC1 为 5V，RC2 为 0V，并且 RC6 输入变为逻辑‘1’，那么一定是键盘上的数字 8 被按下了。

### 开关抖动

任何类型的开关都存在一个问题，即开关在物理上会发生抖动。这是由于牛顿第一定律：每一个作用力都有一个大小相等、方向相反的反作用力。这意味着当我们强制开关闭合时，开关内部会产生一个试图将其打开的相等作用力。对我们人类来说，这种开关抖动不会造成任何问题，因为抖动在我们能够察觉之前就已经停止了。然而，微控制器的运行速度比我们快得多，这种开关抖动就变成了一个真正的问题。为了帮助理解这个问题，我们可以查看图 7-10。

![../images/512435_1_En_7_Chapter/512435_1_En_7_Fig10_HTML.jpg](img/512435_1_En_7_Fig10_HTML.jpg)

图 7-10

来自任何输入端开关的抖动电压

黑线是开关闭合时的理想电压响应。红线只是为了示意当您闭合开关时，开关两端的电压会如何变化；它会先降低然后升高一段时间。微控制器响应的逻辑电平具有以下电压范围：

*   逻辑‘0’为输入端 0V 至 0.8V。
*   逻辑‘1’为输入端 2V 至 5V。
*   逻辑‘0’为输出端 0V 至 0.4V。
*   逻辑‘1’为输出端 2.7V 至 5V。

在这段抖动时间内，微控制器实际上会认为输入端的逻辑已经多次变为逻辑‘1’。然而，程序员期望逻辑只变为一次逻辑‘1’，因为他只按了一次按钮。

工程师有几种实用的方法可以尝试解决这个问题。但是，作为程序员，我们将添加一些程序指令来克服这个问题。

这种方法背后的原理是识别到有人按下了开关，因为输入将变为逻辑‘1’。PIC 将等待一小段时间，然后再次检查输入，确认其是否真的变为逻辑‘1’，然后再对该操作做出响应。这段短暂的时间是为了让这种抖动现象平息下来，如图 7-10 所示，从而确保 PIC 不会看到逻辑在‘0’和‘1’之间多次抖动。让这种抖动平息下来的一个合理时间大约是 13 毫秒。这就是我们将要做的。每次来自开关的输入变为高电平时，我们将等待大约 13 毫秒，然后检查输入是否确实处于逻辑‘1’，之后再决定是否采取行动。通过这种方式，程序会认为输入只变为高电平一次，而不是像图 7-10 所示的那样认为它变高了三四次。

我们还应该注意到，当输入从高电平切换到低电平时，也会发生相同类型的开关抖动。这意味着在这些情况下我们也应该应用去抖子程序。

去抖子程序编写在第 15 行至第 19 行之间（见清单 7-1）。该子程序也可用于克服输入端的噪声。输入端或开关上的噪声是指输入捕获到一个电压尖峰，使微控制器误以为输入已变为逻辑‘1’。然而，实际上输入并未变高。

该子程序使用了常规的延时方法，但这次仅限于 TMR0 的一个 100 个时钟周期的等待。这会产生大约 13 毫秒的延时。

这个程序没有真正需要分析的新指令，但我将在此讨论一些比较有趣的指令。

**第 353 行 code = 0x25;**

这将变量 code 加载为值 0x25。这是字符‘%’的 ASCII 码。这个字符不在键盘上，这意味着变量 code 无法通过键盘加载此值。

**第 354 行 while (code == 0x25) setCode ();**



上一条指令中，我们将变量 code 加载为 0x25，原因就在于此。其目的是让 PIC 停留在子程序 setCode 中，直到用户输入一个他们想使用的字符——在本例中，该字符将作为密码的第一位数字。只有当用户在键盘上按下某个按键时，该指令中的测试条件才会变为假。当用户按下按键时，变量 code 会被加载为所按按键对应的 ASCII 码，因此测试条件为假。这意味着 PIC 不会执行这一行的指令，也就不会调用设置密码的子程序。PIC 将继续执行下一条指令。

**第 355 行 code0 = code;**

当用户按下按键时，子程序 setCode 会将数据加载到变量 code 中，而这一行代码会将变量 code 中的数据加载到变量 code0 中。该数据将作为四位进入密码的第一位数字（即第 0 位数字）。

此操作在第 356 行至第 365 行中重复三次，以获取已设置进入密码的其余三位数字（即 code1、code2 和 code3）。

第 369 行至第 380 行采用了相同的方法，允许用户尝试输入进入密码以进入系统。这些密码将存储在变量 codea、codeb、codec 和 coded 中。

**第 383 行 if ((code0 == codea)&(code1 == codeb)&(code2 == codec)&(code3 == coded))**

这创建了一个“如果测试为真，则执行我所说的操作”类型的测试，该测试检查四个独立的条件。该测试用于判断输入的四个用于进入的密码是否与通过 setCode 子程序设置的密码相同（即相等）。如果四个数字全部相同，则 PIC 将执行第 384 行至第 394 行之间的指令。

**第 386 行 attempts = 0;**

这只是为了确保变量“attempts”被加载为值 0。这是为了确保下一个用户有三次机会输入正确的进入密码。

**第 395 行 else**

这创建了一系列指令，当第 383 行的测试条件为假时，PIC 将执行这些指令。请注意，如果测试条件为真，PIC 将不会执行到第 395 行的这条指令，因为 PIC 已经执行了第 393 行的指令，该指令强制 PIC 跳转到第 366 行的标签“enter”处。

PIC 将在此 else 指令下执行的指令编写在第 396 行至第 416 行之间。请注意，这就是为什么第 395 行末尾的 else 后面没有分号。该指令直到第 416 行才结束。不过，编译器在第 416 行末尾并不需要分号。

**第 397 行 if (attempts < 2)**

此测试用于判断变量 attempts 中的值是否小于 2。如果测试为真（如果这是用户第一次尝试输入正确密码，则应为真），PIC 将执行第 398 行至第 408 行之间的指令。这就是我们允许用户只有三次尝试机会（0、1 和 2）来输入正确密码的方式。

第 409 行至第 415 行是当用户连续三次尝试输入正确密码均失败时，PIC 所执行的操作。

**第 415 行 goto enter;**

这强制 PIC 返回到第 366 行，即标签“enter”所在的位置。这使得程序进入循环，允许用户再次尝试输入正确的进入密码。请注意，第 393 行执行的是相同的操作。

由于这些指令在之前的程序中已经分析过，我认为无需进一步分析。我认为这是一个非常有用的程序，希望你们可以尝试使用它来限制进入你们的卧室。

图 7-11 展示了该程序在我自制的原型板上的运行情况。请注意，我制作了一根电缆，用于连接到键盘上的九针 D 型连接器。

![../images/512435_1_En_7_Chapter/512435_1_En_7_Fig11_HTML.jpg](img/512435_1_En_7_Fig11_HTML.jpg)

图 7-11

传统键盘程序

## 薄膜 4×4 键盘

此键盘的工作原理与我们刚刚看过的 3×4 键盘类似，但有一个主要区别。区别在于，当你按下薄膜键盘上的任意按键时，你实际上是将输入信号拉低，发送给 PIC。这被称为“低电平有效”。该键盘的工作原理已通过图 7-8 进行了说明。对于使用低电平有效输入的薄膜键盘，我决定使用 PIC 内部的弱上拉电阻。这就是为什么我将薄膜键盘连接到 PORTB 的原因。然而，这意味着我必须将 LCD 连接到另一个端口。我将其连接到了 PORTD。这也意味着我不能使用 LCD 的头文件，因为在该头文件中，LCD 是连接到 PORTB 的（参见代码清单 7-2）。


```c
1\.   /*
2\.   * 文件:   keypadCodedProg.c
3\.   作者: H H Ward
4\.   本程序使用低电平有效的薄膜 4×4 键盘
5\.   创建于 2020 年 12 月 23 日, 13:09
6\.   */
7\.   #include 
8\.   #include 
9\.   //一些定义
10\.   #define firstbyte      0b00110011
11\.   #define secondbyte     0b00110011
12\.   #define fourBitOp     0b00110010
13\.   #define twoLines       0b00101100
14\.   #define incPosition    0b00000110
15\.   #define cursorNoBlink  0b00001100
16\.   #define clearScreen     0b00000001
17\.   #define returnHome      0b00000010
18\.   #define lineTwo         0b11000000
19\.   #define doBlink         0b00001111
20\.   #define shiftLeft       0b00010000
21\.   #define shiftRight      0b00010100
22\.   #define shdisright      0b00011100
23\.   #define lcdPort         PORTD
24\.   #define eBit            PORTDbits.RD5
25\.   #define RSpin           PORTDbits.RD4
26\.   //一些变量
27\.   unsigned char n, lcdData, lcdTempData, rsLine, dataIn;
28\.   char str[80];
29\.   char lcdInitialise [8] =
30\.   {
31\.   firstbyte,
32\.   secondbyte,
33\.   fourBitOp,
34\.   twoLines,
35\.   incPosition,
36\.   cursorNoBlink,
37\.   clearScreen,
38\.   returnHome ,
39\.   };
40\.   //一些子程序
41\.   void sendData ()
42\.   {
43\.   lcdTempData = (lcdTempData >4);
44\.   lcdData = lcdTempData & 0x0F;
45\.   lcdData = lcdData | rsLine;
46\.   lcdPort = lcdData;
47\.   eBit = 1;
48\.   eBit = 0;
49\.   TMR0 = 0; while (TMR0 < 20);
50\.   }
51\.   void lcdOut ()
52\.   {
53\.   lcdTempData = lcdData;
54\.   sendData ();
55\.   sendData ();
56\.   }
57\.   void setUpTheLCD ()
58\.   {
59\.   TMR0 = 0; while (TMR0 <255);
60\.   n = 0;
61\.   rsLine = 0X00;
62\.   while (n < 8)
63\.   {
64\.   lcdData = lcdInitialise [n];
65\.   lcdOut ();
66\.   n ++;
67\.   }
68\.   rsLine = 0x10;
69\.   }
70\.   void line2 ()
71\.   {
72\.   rsLine = 0X00;
73\.   lcdData = lineTwo;
74\.   lcdOut ();
75\.   rsLine = 0x10;
76\.   }
77\.   void clearTheScreen ()
78\.   {
79\.   rsLine = 0X00;
80\.   lcdData = clearScreen;
81\.   lcdOut ();
82\.   rsLine = 0x10;
83\.   }
84\.   void sendcursorhome ()
85\.   {
86\.   rsLine = 0X00;
87\.   lcdData = returnHome;
88\.   lcdOut ();
89\.   rsLine = 0x10;
90\.   }
91\.   void shiftcurleft ( unsigned char l)
92\.   {
93\.   for (n = 0; n < l; n ++)
94\.   {
95\.   rsLine = 0X00;
96\.   lcdData = shiftLeft;
97\.   lcdOut ();
98\.   rsLine = 0x10;
99\.   }
100\.   }
101\.   void shiftcurright (unsigned char r)
102\.   {
103\.   for (n = 0; n < r; n ++)
104\.   {
105\.   rsLine = 0X00;
106\.   lcdData = shdisright;
107\.   lcdOut ();
108\.   rsLine = 0x10;
109\.   }
110\.   }
111\.   void writeString (const char *words)
112\.   {
113\.   while (*words)
114\.   {
115\.   lcdData = *words;
116\.   lcdOut ();
117\.   *words ++;
118\.   }
119\.   }
120\.   unsigned char lcdData, lcdTempData, rsLine, datain, dataout, olddatain = 0, newdatain = 0;
121\.   unsigned char n, count, code, code0, code1, code2, code3, codea, codeb, codec, coded, attempts=0;
122\.   //#define motor PORTDbits.RD0
123\.   //#define buzzer PORTDbits.RD1
124\.   #define row4    PORTBbits.RB4
125\.   #define row3    PORTBbits.RB5
126\.   #define row2    PORTBbits.RB6
127\.   #define row1    PORTBbits.RB7
128\.   #define col4    PORTBbits.RB0
129\.   #define col3    PORTBbits.RB1
130\.   #define col2    PORTBbits.RB2
131\.   #define col1    PORTBbits.RB3
132\.   #define motor   PORTCbits.RC0
133\.   #define buzzer  PORTCbits.RC1
134\.   void debounce ()
135\.   {
136\.   TMR0 = 0;
137\.   while (TMR0 < 100);
138\.   }
139\.   void delay (unsigned char t)
140\.   {
141\.   for (n = 0; n < t; n ++)
142\.   {
143\.   TMR0 = 0;
144\.   while (TMR0 < 255);
145\.   }
146\.   }
147\.   void setCode ()
148\.   {
149\.   row1 = 0;
150\.   row2 = 1;
151\.   row3 = 1;
152\.   row4 = 1;
153\.   {
154\.   if (col1 == 0)
155\.   {
156\.   debounce ();
157\.   if (col1 == 0)
158\.   {
159\.   lcdData = 0x31;
160\.   lcdOut();
161\.   code = 0x31;
162\.   }
163\.   while (col1 == 0);
164\.   }
165\.   if (col2 == 0)
166\.   {
167\.   debounce ();
168\.   if (col2 == 0)
169\.   {
170\.   lcdData = 0x32;
171\.   lcdOut();
172\.   code = 0X32;
173\.   }
174\.   while (col2 == 0);
175\.   }
176\.   if (col3 == 0)
177\.   {
178\.   debounce ();
179\.   if (col3 == 0)
180\.   {
181\.   lcdData = 0x33;
182\.   lcdOut();
183\.   code = 0x33;
184\.   }
185\.   while (col3 == 0);
186\.   }
187\.   if (col4 == 0)
188\.   {
189\.   debounce ();
190\.   if (col4 == 0)
191\.   {
192\.   lcdData = 0x41;
193\.   lcdOut();
194\.   code = 0x41;
195\.   }
196\.   while (col4 == 0);
197\.   }
198\.   }
199\.   row1 = 1;
200\.   row2 = 0;
201\.   row3 = 1;
202\.   row4 = 1;
203\.   {
204\.   if (col1 == 0)
205\.   {
206\.   debounce ();
207\.   if (col1 == 0)
208\.   {
209\.   lcdData = 0x34;
210\.   lcdOut();
211\.   code = 0x34;
212\.   }
213\.   while (col1 == 0);
214\.   }
215\.   if (col2 == 0)
216\.   {
217\.   debounce ();
218\.   if (col2 == 0)
219\.   {
220\.   lcdData = 0x35;
221\.   lcdOut();
222\.   code = 0X35;
223\.   }
224\.   while (col2 == 0);
225\.   }
226\.   if (col3 == 0)
227\.   {
228\.   debounce ();
229\.   if (col3 == 0)
230\.   {
231\.   lcdData = 0x36;
232\.   lcdOut();
233\.   code = 0x36;
234\.   }
235\.   while (col3 == 0);
236\.   }
237\.   if (col4 == 0)
238\.   {
239\.   debounce ();
240\.   if (col4 == 0)
241\.   {
242\.   lcdData = 0x42;
243\.   lcdOut();
244\.   code = 0x42;
245\.   }
246\.   while (col4 == 0);
247\.   }
248\.   }
249\.   row1 = 1;
250\.   row2 = 1;
251\.   row3 = 0;
252\.   row4 = 1;
253\.   {
254\.   if (col1 == 0)
255\.   {
256\.   debounce ();
257\.   if (col1 == 0)
258\.   {
259\.   lcdData = 0x37;
260\.   lcdOut();
261\.   code = 0x37;
262\.   }
263\.   while (col1 == 0);
264\.   }
265\.   if (col2 == 0)
266\.   {
267\.   debounce ();
268\.   if (col2 == 0)
269\.   {
270\.   lcdData = 0x38;
271\.   lcdOut();
272\.   code = 0X38;
273\.   }
274\.   while (col2 == 0);
275\.   }
276\.   if (col3 == 0)
277\.   {
278\.   debounce ();
279\.   if (col3 == 0)
280\.   {
281\.   lcdData = 0x39;
282\.   lcdOut();
283\.   code = 0x39;
284\.   }
285\.   while (col3 == 0);
286\.   }
287\.   if (col4 == 0)
288\.   {
289\.   debounce ();
290\.   if (col4 == 0)
291\.   {
292\.   lcdData = 0x43;
293\.   lcdOut();
294\.   code = 0x43;
295\.   }
296\.   while (col4 == 0);
297\.   }
298\.   row1 = 1;
299\.   row2 = 1;
300\.   row3 = 1;
301\.   row4 = 0;
302\.   {
303\.   if (col1 == 0)
304\.   {
305\.   debounce ();
306\.   if (col1 == 0)
307\.   {
308\.   lcdData = 0x2A;
309\.   lcdOut();
310\.   code = 0x2A;
311\.   }
312\.   while (col1 == 0);
313\.   }
314\.   if (col2 == 0)
315\.   {
316\.   debounce ();
317\.   if (col2 == 0)
318\.   {
319\.   lcdData = 0x30;
320\.   lcdOut();
321\.   code = 0X30;
322\.   }
323\.   while (col2 == 0);
324\.   }
325\.   if (col3 == 0)
326\.   {
327\.   debounce ();
328\.   if (col3 == 0)
329\.   {
330\.   lcdData = 0x23;
331\.   lcdOut();
332\.   code = 0x23;
333\.   }
334\.   while (col3 == 0);
335\.   }
336\.   if (col4 == 0)
337\.   {
338\.   debounce ();
339\.   if (col4 == 0)
340\.   {
341\.   lcdData = 0x44;
342\.   lcdOut();
343\.   code = 0x44;
344\.   }
345\.   while (col4 == 0);
346\.   }
347\.   }
348\.   }
349\.   }
350\.   void getCode ()
351\.   {
352\.   row1 = 0;
353\.   row2 = 1;
354\.   row3 = 1;
355\.   row4 = 1;
356\.   {
357\.   if (col1 == 0)
358\.   {
359\.   debounce ();
360\.   if (col1 == 0)
361\.   {
362\.   lcdData = 0x2A;
363\.   lcdOut();
364\.   code = 0x31;
365\.   }
366\.   while (col1 == 0);
367\.   }
368\.   if (col2 == 0)
369\.   {
370\.   debounce ();
371\.   if (col2 == 0)
372\.   {
373\.   lcdData = 0x2A;
374\.   lcdOut();
375\.   code = 0X32;
376\.   }
377\.   while (col2 == 0);
378\.   }
379\.   if (col3 == 0)
380\.   {
381\.   debounce ();
382\.   if (col3 == 0)
383\.   {
384\.   lcdData = 0x2A;
385\.   lcdOut();
386\.   code = 0x33;
387\.   }
388\.   while (col3 == 0);
389\.   }
390\.   if (col4 == 0)
391\.   {
392\.   debounce ();
393\.   if (col4 == 0)
394\.   {
395\.   lcdData = 0x2A;
396\.   lcdOut();
397\.   code = 0x41;
398\.   }
399\.   while (col4 == 0);
400\.   }
401\.   }
402\.   row1 = 1;
403\.   row2 = 0;
404\.   row3 = 1;
405\.   row4 = 1;
406\.   {
407\.   if (col1 == 0)
408\.   {
409\.   debounce ();
410\.   if (col1 == 0)
411\.   {
412\.   lcdData = 0x2A;
413\.   lcdOut();
414\.   code = 0x34;
415\.   }
416\.   while (col1 == 0);
417\.   }
418\.   if (col2 == 0)
419\.   {
420\.   debounce ();
421\.   if (col2 == 0)
422\.   {
423\.   lcdData = 0x2A;
424\.   lcdOut();
425\.   code = 0X35;
426\.   }
427\.   while (col2 == 0);
428\.   }
429\.   if (col3 == 0)
430\.   {
431\.   debounce ();
432\.   if (col3 == 0)
433\.   {
434\.   lcdData = 0x2A;
435\.   lcdOut();
436\.   code = 0x36;
437\.   }
438\.   while (col3 == 0);
439\.   }
440\.   if (col4 == 0)
441\.   {
442\.   debounce ();
443\.   if (col4 == 0)
444\.   {
445\.   lcdData = 0x2A;
446\.   lcdOut();
447\.   code = 0x42;
448\.   }
449\.   while (col4 == 0);
450\.   }
451\.   }
452\.   row1 = 1;
453\.   row2 = 1;
454\.   row3 = 0;
455\.   row4 = 1;
456\.   {
457\.   if (col1 == 0)
458\.   {
459\.   debounce ();
460\.   if (col1 == 0)
461\.   {
462\.   lcdData = 0x2A;
463\.   lcdOut();
464\.   code = 0x37;
465\.   }
466\.   while (col1 == 0);
467\.   }
468\.   if (col2 == 0)
469\.   {
470\.   debounce ();
471\.   if (col2 == 0)
472\.   {
473\.   lcdData = 0x2A;
474\.   lcdOut();
475\.   code = 0X38;
476\.   }
477\.   while (col2 == 0);
478\.   }
479\.   if (col3 == 0)
480\.   {
481\.   debounce ();
482\.   if (col3 == 0)
483\.   {
484\.   lcdData = 0x2A;
485\.   lcdOut();
486\.   code = 0x39;
487\.   }
488\.   while (col3 == 0);
489\.   }
490\.   if (col4 == 0)
491\.   {
492\.   debounce ();
493\.   if (col4 == 0)
494\.   {
495\.   lcdData = 0x2A;
496\.   lcdOut();
497\.   code = 0x43;
498\.   }
499\.   while (col4 == 0);
500\.   }
501\.   }
502\.   row1 = 1;
503\.   row2 = 1;
504\.   row3 = 1;
505\.   row4 = 0;
506\.   {
507\.   if (col1 == 0)
508\.   {
509\.   debounce ();
510\.   if (col1 == 0)
511\.   {
512\.   lcdData = 0x2A;
513\.   lcdOut();
514\.   code = 0x2A;
515\.   }
516\.   while (col1 == 0);
517\.   }
518\.   if (col2 == 0)
519\.   {
520\.   debounce ();
521\.   if (col2 == 0)
522\.   {
523\.   lcdData = 0x2A;
524\.   lcdOut();
525\.   code = 0X30;
526\.   }
527\.   while (col2 == 0);
528\.   }
529\.   if (col3 == 0)
530\.   {
531\.   debounce ();
532\.   if (col3 == 0)
533\.   {
534\.   lcdData = 0x2A;
535\.   lcdOut();
536\.   code = 0x23;
537\.   }
538\.   while (col3 == 0);
539\.   }
540\.   if (col4 == 0)
541\.   {
542\.   debounce ();
543\.   if (col4 == 0)
544\.   {
545\.   lcdData = 0x2A;
546\.   lcdOut();
547\.   code = 0x44;
548\.   }
549\.   while (col4 == 0);
550\.   }
551\.   }
552\.   }
553\.   void main ()
554\.   {
555\.   PORTA = 0;
556\.   PORTB = 0;
557\.   PORTC = 0;
558\.   PORTD = 0;
559\.   TRISA = 0b00010000;
560\.   TRISB = 0b00001111;
561\.   TRISC = 0b00001111;
562\.   TRISD = 0x00;
563\.   ADCON0 = 0x00;
564\.   ADCON1 = 0x0F;
565\.   OSCCON = 0b01110000;
566\.   OSCTUNE = 0b10000000;
567\.   INTCON2 = 0b00000000;
568\.   T0CON = 0b11000111;
569\.   setUpTheLCD ();
570\.   clearTheScreen ();
571\.   writeString ("Coded Automation");
572\.   line2 ();
573\.   code = 0x25;
574\.   while (code == 0x25) setCode ();
575\.   code0=code ;
576\.   code = 0x25;
577\.   while (code == 0x25) setCode ();
578\.   code1=code;
579\.   code = 0x25;
580\.   while (code == 0x25) setCode ();
581\.   code2=code;
582\.   code = 0x25;
583\.   while (code == 0x25) setCode ();
584\.   code3=code;
585\.   clearTheScreen ();
586\.   enter: writeString ("Input Code");
587\.   line2 ();
588\.   delay(10);
589\.   code = 0X25;
590\.   while (code == 0X25) getCode ();
591\.   codea = code;
592\.   code = 0x25;
593\.   while (code == 0X25) getCode ();
594\.   codeb = code;
595\.   code = 0x25;
596\.   while (code == 0X25) getCode ();
597\.   codec = code;
598\.   code = 0x25;
599\.   while (code == 0X25) getCode ();
600\.   coded = code;
601\.   delay (30);
602\.   clearTheScreen();
603\.   if ((code0 == codea)&(code1 == codeb)&(code2 == codec)&(code3 == coded))
604\.   {
605\.   writeString ("Code OK Enter");
606\.   attempts = 0;
607\.   motor = 1;
608\.   buzzer = 1;
609\.   delay(120);
610\.   motor = 0;
611\.   buzzer = 0;
612\.   clearTheScreen ();
613\.   goto enter;
614\.   }
615\.   else
616\.   {
617\.   if (attempts < 2)
618\.   {
619\.   clearTheScreen ();
620\.   writeString ("Incorrect Code");
621\.   line2();
622\.   writeString ("Try again");
623\.   count = 0;
624\.   delay (30);
625\.   clearTheScreen ();
626\.   attempts++;
627\.   goto enter;
628\.   }
629\.   clearTheScreen ();
630\.   writeString("Locked Out");
631\.   attempts = 0;
632\.   motor = 0;
633\.   delay(240);
634\.   clearTheScreen ();
635\.   goto enter;
636\.   }
637\.   while (1);
638\.   }
清单 7-2
薄膜 4 × 4 键盘
```


第 10 至 119 行是 LCD 的指令说明。为了使输入和输出更易读，我将输出定义为行，输入定义为列（参见第 124 至 131 行）。唯一的实际区别在于：要关闭三行并开启一行，我们将该行设置为逻辑‘0’，其他行设置为逻辑‘1’（参见第 149 至 152 行）。此外，输入检测的是逻辑‘0’而非逻辑‘1’的变化，这是因为该键盘被设置为低电平有效。

同样，我希望无需进一步分析，您能发现这个程序确实有用。

图 7-12 展示了薄膜键盘程序在我自制的原型板上的运行情况。

![../images/512435_1_En_7_Chapter/512435_1_En_7_Fig12_HTML.jpg](img/512435_1_En_7_Fig12_HTML.jpg)

图 7-12

薄膜键盘程序

## 8 × 8 点阵板

这是本章的最后一个项目。点阵板如图 7-13 所示。

![../images/512435_1_En_7_Chapter/512435_1_En_7_Fig13_HTML.jpg](img/512435_1_En_7_Fig13_HTML.jpg)

图 7-13

8 `×` 8 点阵板

板上所示的 Max7129 驱动芯片，可用于仅通过 PIC 的五根线驱动点阵。板子另一侧还有五个端子，用于将本板与其他点阵板级联。

**Max7219 驱动 IC**

在查看程序清单之前，先了解这个 IC 会很有帮助。为便于使用，该 IC 已集成到 PCB 板上，如图 7-13 所示。这意味着我们只需五根线即可使用点阵显示器。它们分别是：

![../images/512435_1_En_7_Chapter/512435_1_En_7_Fig14_HTML.jpg](img/512435_1_En_7_Fig14_HTML.jpg)

图 7-14

Max7219 与点阵显示器的基本接口电路

*   VCC 接 +5V
*   GND 接 0V
*   DIN 用于向显示器发送数据
*   CS 或 Load；用于同步锁存 16 位数据
*   Clk 用于同步显示器的操作

我们可以不使用 Max7219 驱动，直接用 PIC 控制点阵显示器。但使用驱动只需 PIC 的 3 个输出引脚，而直接使用 PIC 则需要 16 个输出引脚。使用驱动的唯一问题在于与其通信。这通过 DIN 和 DOUT 线串行完成。负载和时钟线用于同步数据锁存。通信可通过 SPI 协议或控制单个位的输入来实现。我们将采用后一种方法，因为 SPI 协议要到第 10 章才会介绍。此外，由于我们不会级联多个显示器，因此无需连接 Max7219 的 DOUT 引脚。这就是我们使用图 7-13 所示模块的五个引脚的原因，它们基本上就是我们所需的一切。

图 7-14 展示了将 Max 驱动连接到点阵显示器的基本布局。它还显示了驱动器的 DIN、Load/CS 和 Clk 输入。这三个输入将来自 PIC，用于控制向 Max7219 发送数据。

**写入 Max7219**

由于我们不使用任何 SPI 协议，因此需要了解 7219 如何接收信息。一类信息是控制信息，用于按我们的需求配置 7219。另一类信息是数据，用于告诉 7219 我们要点亮矩阵中的哪些 LED 来创建显示内容。

所有信息都以两个字节（每个字节 8 位）的形式发送。当时钟信号变为高电平时，每个位被锁存到 7219 的内部移位寄存器中。这也意味着在向 7219 发送位之前，时钟信号必须为低电平。该时钟信号可以与 SPI 模块的时钟同步，也可以在软件中模拟。我们将采用后者。

当第二个字节发送完毕（即所有 16 位都已到达 7219）时，负载信号变为高电平以表示此状态，并将这两个字节锁存到 7219 中。这意味着在开始向 7219 发送 16 位数据时，负载信号必须为低电平。在分析程序清单时，我们如何实现这一点将变得清晰。

在查看程序之前，还有几个概念需要了解。程序首先要做的是配置 Max7219，以确定我们将如何使用它。7219 内部有五个控制寄存器：

*   关断寄存器：用于将 IC 置于关断或非关断状态。
*   模式寄存器：用于设置 IC 如何解码待显示的数据。
*   亮度寄存器：用于设置如何控制显示器的亮度。
*   扫描限制寄存器：用于设置数字的扫描显示方式。
*   显示测试寄存器：用于将显示器置于正常模式或测试模式。

当向寄存器写入控制信息时，我们必须先告诉 7219 要写入哪个寄存器，然后再写入要写入该寄存器的命令字节。

当发送要显示的数据时，数据同样以两个字节的形式发送。这些数据将控制我们要点亮哪一列上的哪个 LED。同样，在分析清单 7-3 时，我们如何实现这一点将变得更加清晰。


```c
1\.   /* 文件:   64DotMatrixBoard.c
2\.   作者: H. H. Ward
3\.   使用 7219 矩阵控制器
4\.   创建于 2019 年 2 月 1 日, 16:36
5\.   */
6\.   #include 
7\.   #include 
8\.   #define decodeModeReg    0b00001001
9\.   #define intensityReg    0b00001010
10\.   #define scanLimitReg    0b00001011
11\.   #define shutdownReg    0b00001100
12\.   #define displayTestReg    0b00001111
13\.   #define disableDecode    0b00000000
14\.   #define codeB0        0b00000001
15\.   #define codeB4        0b00001111
16\.   #define codeB8        0b11111111
17\.   #define brightMax    0b00001111
18\.   #define scanAll        0b00000111
19\.   #define normalOperation    0b00000001
20\.   #define shutdown    0b00000000
21\.   #define noTest        0b00000000
22\.   #define maxin        PORTCbits.RC0
23\.   #define maxload        PORTCbits.RC1
24\.   #define maxclk        PORTCbits.RC2
25\.   #define nzero       maxWrite (0,0x00); maxWrite(1,0x08); maxWrite(2,0x14); maxWrite(3,0x22); maxWrite(4,0x26); maxWrite(5,0x2A); maxWrite(6,0x32); maxWrite(7,0x14); maxWrite(8,0x08);
26\.   #define none        maxWrite (0,0x00); maxWrite (1,0x08); maxWrite (2,0x18); maxWrite (3,0x28); maxWrite (4,0x08); maxWrite (5,0x08); maxWrite (6,0x08); maxWrite (7,0x08); maxWrite (8,0x3E);
27\.   #define ntwo        maxWrite (0,0x00); maxWrite(1,0x1C); maxWrite(2,0x22); maxWrite(3,0x22); maxWrite(4,0x02); maxWrite(5,0x3C); maxWrite(6,0x20); maxWrite(7,0x20); maxWrite(8,0x3E);
28\.   #define nthree      maxWrite (0,0x00); maxWrite (1,0x38); maxWrite (2,0x04); maxWrite (3,0x04); maxWrite (4,0x04); maxWrite (5,0x1C); maxWrite (6,0x04); maxWrite(7,0x04); maxWrite(8,0x38);
29\.   #define nfour       maxWrite (0,0x00); maxWrite (1,0x04); maxWrite (2,0x0C); maxWrite (3,0x14); maxWrite (4,0x24); maxWrite (5,0x7C); maxWrite (6,0x04); maxWrite (7,0x04); maxWrite (8,0x3F);
30\.   unsigned char n, row, col;
31\.   unsigned const char show [62][9]=
32\.   {
33\.   {0x00,0x08,0x14,0x22,0x26,0x2A,0x32,0x14,0x08}, //0
34\.   {0x00,0x08,0x18,0x28,0x08,0x08,0x08,0x08,0x3E}, //1
35\.   {0x00,0x1C,0x22,0x22,0x02,0x3C,0x20,0x20,0x3E}, //2
36\.   {0x00,0x3C,0x04,0x04,0x04,0x1C,0x04,0x04,0x3C}, //3
37\.   {0x00,0x04,0x0C,0x14,0x24,0x7C,0x04,0x04,0x3F}, //4
38\.   {0x00,0x3C,0x20,0x20,0x3C,0x04,0x04,0x3C,0x00}, //5
39\.   {0x00,0x3C,0x20,0x20,0x3C,0x24,0x24,0x3C,0x00}, //6
40\.   {0x00,0x3E,0x02,0x02,0x04,0x08,0x10,0x20,0x00}, //7
41\.   {0x00,0x1C,0x22,0x22,0x1C,0x1C,0x22,0x22,0x1C}, //8
42\.   {0x00,0x1C,0x22,0x22,0x22,0x1E,0x02,0x02,0x1E}, //9
43\.   {0x00,0x10,0x28,0x44,0x44,0x7C,0x44,0x44,0x44}, //A
44\.   {0x00,0x70,0x48,0x48,0x70,0x48,0x44,0x44,0x78}, //B
45\.   {0x00,0x1C,0x20,0x40,0x40,0x40,0x20,0x1C,0x00}, //C
46\.   {0x00,0x70,0x48,0x44,0x44,0x44,0x48,0x70,0x00}, //D
47\.   {0x00,0x78,0x40,0x40,0x70,0x40,0x40,0x78,0x00}, //E
48\.   {0x00,0x78,0x40,0x40,0x70,0x40,0x40,0x40,0x00}, //F
49\.   {0x00,0x38,0x44,0x40,0x58,0x44,0x44,0x38,0x00}, //G
50\.   {0x00,0x44,0x44,0x44,0x7C,0x44,0x44,0x44,0x00}, //H
51\.   {0x00,0x7C,0x10,0x10,0x10,0x10,0x10,0x7C,0x00}, //I
52\.   {0x00,0x00,0x3E,0x08,0x08,0x08,0x48,0x38,0x10}, //J
53\.   {0x00,0x44,0x48,0x50,0x60,0x50,0x48,0x44,0x00}, //K
54\.   {0x00,0x70,0x20,0x20,0x20,0x20,0x22,0x3C,0x00}, //L
55\.   {0x00,0x41,0x63,0x55,0x49,0x41,0x41,0x41,0x00}, //M
56\.   {0x00,0x42,0x62,0x52,0x4A,0x46,0x42,0x42,0x00}, //N
57\.   {0x00,0x18,0x24,0x42,0x42,0x42,0x24,0x18,0x00}, //O
58\.   {0x00,0xF8,0x44,0x44,0x78,0x40,0x40,0xE0,0x00}, //P
59\.   {0x00,0x18,0x24,0x42,0x42,0x42,0x24,0x1C,0x02}, //Q
60\.   {0x00,0xF0,0x48,0x44,0x48,0x70,0x50,0x48,0xE4}, //R
61\.   {0x00,0x30,0x48,0x40,0x30,0x08,0x48,0x30,0x00}, //S
62\.   {0x00,0x7C,0x94,0x10,0x10,0x10,0x10,0x38,0x00}, //T
63\.   {0x00,0xE4,0x64,0x64,0x64,0x64,0x24,0x18,0x00}, //U
64\.   {0x00,0x41,0x41,0x22,0x22,0x14,0x14,0x08,0x00}, //V
65\.   {0x00,0x81,0x81,0x42,0x5A,0x24,0x24,0x24,0x00}, //W
66\.   {0x00,0x82,0x44,0x28,0x10,0x28,0x44,0x82,0x00}, //V
67\.   {0x00,0x82,0x44,0x28,0x10,0x20,0x40,0x80,0x00}, //Y
68\.   {0x00,0xFE,0x04,0x08,0x10,0x20,0x40,0xFE,0x00}, //Z
69\.   {0x00,0x30,0x48,0x04,0x3C,0x44,0x44,0x3E,0x00}, //a
70\.   {0x00,0x40,0x40,0x40,0x78,0x44,0x44,0x78,0x00}, //b
71\.   {0x00,0x00,0x18,0x20,0x40,0x40,0x20,0x18,0x00}, //c
72\.   {0x00,0x08,0x08,0x08,0x18,0x28,0x28,0x18,0x00}, //d
73\.   {0x00,0x30,0x48,0x48,0x30,0x40,0x48,0x30,0x00}, //e
74\.   {0x00,0x18,0x24,0x20,0x78,0x20,0x20,0x70,0x00}, //f
75\.   {0x00,0x18,0x24,0x24,0x18,0x04,0x24,0x18,0x00}, //g
76\.   {0x00,0x20,0x20,0x20,0x38,0x24,0x24,0x24,0x00}, //h
77\.   {0x00,0x20,0x00,0x20,0x20,0x20,0x20,0x70,0x00}, //i
78\.   {0x00,0x08,0x00,0x08,0x08,0x08,0x48,0x38,0x10}, //j
79\.   {0x00,0x20,0x20,0x24,0x28,0x30,0x28,0x24,0x00}, //k
80\.   {0x00,0x20,0x60,0x20,0x20,0x20,0x20,0x78,0x00}, //l
81\.   {0x00,0x00,0x00,0x00,0x66,0x5A,0x42,0x42,0x00}, //m
82\.   {0x00,0x00,0x00,0x18,0x64,0x42,0x42,0x42,0x00}, //n
83\.   {0x00,0x00,0x00,0x18,0x24,0x24,0x24,0x18,0x00}, //o
84\.   {0x00,0x00,0x00,0x38,0x24,0x38,0x20,0x20,0x20}, //p
85\.   {0x00,0x00,0x18,0x24,0x24,0x1C,0x04,0x06,0x04}, //q
86\.   {0x00,0x00,0x58,0x24,0x20,0x20,0x20,0x20,0x00}, //r
87\.   {0x00,0x00,0x18,0x24,0x20,0x18,0x04,0x38,0x00}, //s
88\.   {0x00,0x10,0x38,0x10,0x10,0x10,0x14,0x08,0x00}, //t
89\.   {0x00,0x00,0x64,0x24,0x24,0x24,0x14,0x0A,0x00}, //u
90\.   {0x00,0x00,0x00,0xC2,0x44,0x28,0x10,0x00,0x00}, //v
91\.   {0x00,0x00,0x00,0x82,0x44,0x54,0x28,0x28,0x00}, //w
92\.   {0x00,0x00,0x00,0x44,0x28,0x10,0x28,0x44,0x00}, //x
93\.   {0x00,0x00,0x00,0x44,0x28,0x10,0x20,0x40,0x00}, //y
94\.   {0x00,0x00,0x00,0x78,0x08,0x10,0x20,0x78,0x00}  //z
95\.   };
96\.   void delay (unsigned char t)
97\.   {
98\.   for (n = 0; n < t; n ++)
99\.   {
100\.   TMR0 = 0;
101\.   while (TMR0 < 250);
102\.   }
103\.   }
104\.   void sendByte(char info)
105\.   {
106\.   for(n = 0 ; n < 8 ; n ++ )
107\.   {
108\.   maxclk = 0;
109\.   maxin = ( (info << n) & 0x80 ) ? 1 : 0; //将位发送到 max，先发送字节的最高位，此测试用于判断该位与 0X80 进行与运算后的结果是否为真。若为真，则该位为'1'，否则为'0'
110\.   maxclk = 1;
111\.   }
112\.   }
113\.   void maxWrite(char add,char data)
114\.   {
115\.   maxload = 0;
116\.   sendByte(add);
117\.   sendByte(data);
118\.   maxload = 1;
119\.   }
120\.   void maxSetup()
121\.   {
122\.   maxWrite(decodeModeReg,disableDecode);
123\.   maxWrite (intensityReg,brightMax);
124\.   maxWrite(scanLimitReg,scanAll);
125\.   maxWrite(shutdownReg,normalOperation);
126\.   maxWrite(displayTestReg,noTest);
127\.   }
128\.   void main ()
129\.   {
130\.   PORTA = 0;
131\.   PORTB = 0;
132\.   PORTC = 0;
133\.   PORTD = 0;
134\.   TRISA = 0b00000111;
135\.   TRISB = 0x00;
136\.   TRISC = 0b00000000;
137\.   TRISD = 0b00000010;
138\.   ADCON0 = 0b00000000;
139\.   ADCON1 = 0b00001111;
140\.   ADCON2 = 0b00111001;
141\.   OSCCON = 0b01110100;
142\.   OSCTUNE = 0b10000000;
143\.   T0CON = 0b11000111;
144\.   maxSetup ();
145\.   while (1)
146\.   {
147\.   maxWrite( 0, 0x00);
148\.   maxWrite( 1, 0x66);
149\.   maxWrite( 2, 0x66);
150\.   maxWrite( 3, 0x66);
151\.   maxWrite( 4, 0x7E);
152\.   maxWrite( 5, 0x7E);
153\.   maxWrite( 6, 0x66);
154\.   maxWrite( 7, 0x66);
155\.   maxWrite( 8, 0x66);
156\.   delay (60);
157\.   maxWrite( 0, 0x00);
158\.   maxWrite( 1, 0xC3);
159\.   maxWrite( 2, 0xC3);
160\.   maxWrite( 3, 0xC3);
161\.   maxWrite( 4, 0xDB);
162\.   maxWrite( 5, 0x5A);
163\.   maxWrite( 6, 0x7E);
164\.   maxWrite( 7, 0x66);
165\.   maxWrite( 8, 0x24);
166\.   delay (60);
167\.   nzero;
168\.   delay (60);
169\.   none;
170\.   delay (60);
171\.   ntwo;
172\.   delay (60);
173\.   nthree;
174\.   delay (60);
175\.   nfour;
176\.   delay (60);
177\.   for (row = 0; row < 62; row  ++)
178\.   {
179\.   for(col = 0; col < 9; col++)
180\.   {
181\.   maxWrite( col, show[row][col]);
182\.   }
183\.   delay (60);
184\.   }
185\.   }
186\.   }
清单 7-3
点阵显示
```


### 清单 7-3 分析

本程序最新颖的部分是第 31 行至第 95 行之间设置的二维数组。

**第 31 行 unsigned const char show [62] [9] =**

该指令创建了数组。其创建方式与我们在第 4 章中创建的单一数组类似。然而，区别在于我们增加了一个方括号。数组的两个维度分别对应数组中的行和列。第一个方括号 [62] 设置了数组的行数，第二个方括号 [9] 设置了数组的列数。我们再次在指令中包含了“=”等号。这是因为我们将通过此指令定义数组中存储的内容。数组中每一行的内容都列在其后的大括号内。我们使用了术语“const”，即 `const char`，以确保数组中的内容不可更改。

**第 33 行 {0x00,0x08,0x14,0x22,0x26,0x2A,0x32,0x14,0x08},**

这是定义整个数组内容的那对大括号中的第一行。它定义了数组第一行中存储的内容。这九个十六进制数存储在该数组第一行的九个列中。

第 34 行至第 94 行定义了二维数组其余行中存储的内容。

### 为二维数组中的每一行创建数据

这些行中的数据将被发送到点阵显示器，以显示我们想要展示的内容。如果我们绘制一张显示器的映射图，就可以解读出显示任意字符所需的数据。图 7-15 展示了这一思路。

![../images/512435_1_En_7_Chapter/512435_1_En_7_Fig15_HTML.jpg](img/512435_1_En_7_Fig15_HTML.jpg)

图 7-15

8 `×` 8 点阵网格

顶行是第 1 行，每行有八个单元格。我们可以通过在我们想要点亮的单元格中指示逻辑‘1’，在不想点亮的单元格中指示逻辑‘0’来打开每个单元格。这意味着，要仅点亮图 7-15 中第 1 行的最后一个单元格，八位二进制数将是 0b1000 0000，即十六进制的 0X80。

第 2 行的数据将是 0b0100 0000 或 0X40。

第 3 行的数据将是 0b0010 0000 或 0X20。

对于剩下的五行，数据将是 0b0000 0000 或 0X00。因此，生成图 7-15 所示显示效果的完整数据如下：

0x80, 0x40, 0x20, 0x00, 0x00, 0x00, 0x00, 0x00。

如果你对二进制和十六进制数不太确定，附录中有一节内容解释了如何将十进制数转换为二进制数，以及如何将二进制数转换为十六进制数。

这种方法需要花费一些时间来创建你可能想要显示的一系列字符。另一种方法是使用一个程序，该程序可以将你的点阵图案转换为数组中每一行所需的十六进制数列表，从而显示你想要的字符。我使用过的一个程序是 PixeltoMatrix 程序。这个程序可以从互联网上免费下载。我使用该程序在程序开头创建了字母“H”的二进制代码。Form1 界面如图 7-16 所示。

![../images/512435_1_En_7_Chapter/512435_1_En_7_Fig17_HTML.jpg](img/512435_1_En_7_Fig17_HTML.jpg)

图 7-17

显示“H”的八个字节数据的 Form2 界面

![../images/512435_1_En_7_Chapter/512435_1_En_7_Fig16_HTML.jpg](img/512435_1_En_7_Fig16_HTML.jpg)

图 7-16

我在 PixeltoMatrix 程序中绘制的 Form1 界面

图 7-17 显示了在 Form1 界面上点击生成按钮后创建的 Form2 界面。这将列出八个二进制和十六进制值，用于创建你想要的符号（此处为 H），以便你将其存储在数组中。我发现了一个问题，那就是你需要在列表的开头添加一个额外的字节。这就是我在此处添加的 0X00。

0x00, 0x66, 0x66, 0x66, 0x7E, 0x7E, 0x66, 0x66, 0x66。

我使用这个 PixeltoMatrix 程序为数组“show”中的 62 行创建了一个包含九个字节的列表。当程序访问这个数组时，显示器将依次显示数字 0 到 9，然后是大写字母表，最后是小写字母表。我在每行的末尾添加了注释，以指示该行将显示哪个字符。

第 8 行至第 21 行定义了用于设置 Max7219 的所有控制短语及其二进制值。

第 22 行至第 24 行将 Max7219 的三个输入分配给 PORTC 上的相应位。

**第 25 行 #define nzero maxWrite (0,0x00); maxWrite(1,0x08); maxWrite(2,0x14); maxWrite(3,0x22); maxWrite(4,0x26); maxWrite(5,0x2A); maxWrite(6,0x32); maxWrite(7,0x14); maxWrite(8,0x08);**



这是对短语“nzero”含义的定义。当编译器看到短语“nzero”时，它就知道我指的是后面跟着数据字节的九条指令列表。这九条指令调用子程序“maxWrite”，并发送在矩阵上显示一个带斜线的“0”所需的九个字节。在第 167 行，有短语“nzero”。这会让 PIC 调用子程序‘maxWrite’，并将第 25 行定义的参数作为第一个数据字节发送给子程序‘maxWrite’。然后，PIC 会再次调用该子程序，发送第 25 行定义的后续八个数据字节。

第 26 到 29 行对数字 1、2、3 和 4 执行相同的操作。

这是一个使用 define 将一系列指令链接到一个短语的示例，该短语的名称将其与指令关联起来（例如，nzero 表示**数字零**）。

第 96 到 103 行创建了我们常用的可变延迟子程序。

**第 104 行 void sendByte (char info)**

这是在创建一个子程序，用于向 Max7219 的 DIN 引脚发送一个字节。我将 PIC 连接到这个 DIN 引脚的输出端命名为“maxin”。该子程序期望在程序调用它时，PIC 向其发送一个字节。然后，子程序会将该字节加载到局部变量“info”中，以便在子程序中使用。

**第 106 行 for (n = 0; n < 8; n ++)**

这建立了一个标准的 for 循环，该循环执行八次，对应已加载到“info”中的字节的每一位。

**第 107 行 maxclk = 0;**

这会将逻辑‘0’施加到 PORTC 的 RC2 输出引脚上（参见第 24 行）。该引脚连接到 Max7219 的 clk 输入。这意味着我们将时钟信号设置为逻辑‘0’。这是为了让 clk 输入准备好，以便在变回逻辑‘1’时将第一个位锁存到 7219 中。

**第 108 行 maxin = ( (info << n) & 0x80 ) ? 1 : 0;**

这是一个相当复杂的指令。它执行外层括号内详述的操作，然后测试该操作的结果是否为真。然后，它根据测试结果告诉 PIC 在输出引脚“maxin”上施加什么逻辑电平。

外层括号内列出的操作是 **(info << n) & 0x80)**。它的作用是，在变量“info”的内容左移之后，将其与数字 0x80 进行逻辑与运算。变量内容左移的位数由变量‘n’中的值控制。

为了帮助解释这条指令的操作，我们假设调用子程序时加载到变量“info”中的信息是 0x66，即二进制 0b01100110。

如果我们现在假设这是子程序中 for 循环的第一次运行，那么 n = 0。

这意味着我们不会移动变量 info 中的数据（即，左移 0 位）。

那么，将要进行与运算的两个字节将是：

|   | **位 7** | **位 6** | **位 5** | **位 4** | **位 3** | **位 2** | **位 1** | **位 0** |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 移位后的 Info | 0 | 1 | 1 | 0 | 0 | 1 | 1 | 0 |
| 0x80 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 结果 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

这将导致测试结果为假。

你应该明白，我们只测试变量 info 的第 7 位。实际上，只有当第 7 位是逻辑‘1’时，测试结果才为真。

那么，当结果为假时会发生什么？你可以看到括号后面有以下内容：

**? 1 : 0**

问号与指令的测试部分相关。‘1’是当测试结果为真时，引脚 maxin 将设置成的逻辑电平。

冒号后面的‘0’是当测试结果为假时，引脚 maxin 将设置成的逻辑电平。

这意味着，由于测试结果为假，引脚 maxin 被设置为逻辑‘0’。

在 PIC 执行完这条指令一次后，PIC 会执行下一条指令。

**第 110 行 maxclk = 1;**

这会将 clk 引脚置为高电平，这是通知 Max7219 将 DIN 引脚的数据锁存到 7219 内部寄存器的信号。请注意，此时这将是 7219 内部 16 位数据寄存器的最高有效位（msb），即位 15。

现在 PIC 回到第 105 行，在那里它将 n 的值增加 1。现在 n = 1，仍然小于 8，所以 PIC 转到第 106 行，将 clk 线重置为逻辑‘0’。

现在，当我们执行第 107 行的指令时，info 中的数据左移一位。这意味着逻辑与运算如下：

|   | **位 7** | **位 6** | **位 5** | **位 4** | **位 3** | **位 2** | **位 1** | **位 0** |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 移位后的 Info | 1 | 1 | 0 | 0 | 1 | 1 | 0 | 0 |
| 0x80 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 结果 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

与运算产生了一个真结果，因此引脚 maxin 被设置为逻辑‘1’。这意味着 7219 的 DIN 引脚上的逻辑电平被设置为逻辑‘1’。

现在，当 PIC 将 clk 置为高电平时（如第 109 行），7219 锁存逻辑‘1’，但这次是锁存到 7219 内部数据寄存器的第 14 位。

这个循环重复进行，直到 n = 8。最终结果是，7219 数据寄存器的第 15 到 8 位将拥有与加载到变量 info 中相同的数据。在这种情况下，它将是：

0b01100110xxxxxxxx

请注意，剩下的八个低位尚未加载。

因此，这条指令将一个数据字节分解成八个单独的位，并将它们一次一个地发送到 7219 的 DIN 引脚。这是一条非常复杂的指令，需要详细解释其工作原理。我希望你能不太费力地理解这个解释。

**第 113 行 void maxWrite(char add,char data)**

这建立了一个子程序，用于向 7219 写入两个字节的数据。它期望 PIC 向子程序发送两个字节的信息。这些信息将被加载到两个局部变量 add 和 data 中。

第一个变量 add，如果信息是控制命令，则将是数据要写入的控制寄存器的地址。但是，如果信息是要显示的字符，那么 add 将是矩阵的行号，而 data 将是列号。

**第 115 行 maxload = 0;**

这将 maxload 引脚上的逻辑设置为逻辑‘0’。这是为了让 7219 的 load 引脚准备好，以便在变为逻辑‘1’时将完整的 16 位锁存到 7219 中，并使其响应这些数据。

**第 116 行 sendByte (add);**

这会调用子程序 sendByte，将所需两个字节中的第一个字节发送给 7219。它发送的是调用 maxWrite 子程序时加载到变量 add 中的信息。我们已经了解了 sendByte 这个子程序如何将一个字节拆分成八个单独的位并将它们发送给 7219。这将是高字节。

**第 117 行 sendByte (data);**

这会调用子程序 sendByte，将所需两个字节中的第二个字节发送给 7219。它发送的是调用 maxWrite 子程序时加载到变量 data 中的信息。这再次使用了 sendByte 子程序，它将是低字节。

通过这两条指令，我们可以将命令指令或要显示的数据指令的完整 16 位发送给 7219。

**第 118 行 maxload = 1;**

这将 7219 的 maxload 引脚上的逻辑设置为逻辑‘1’。这是让 7219 将 16 位锁存到寄存器中并对其做出响应所需的操作。

**第 120 行 void maxSetup ()**

这建立了一个子程序，用于发送命令，按照我们的要求设置 Max7219。

第 122 到 126 行发送以下操作的命令：

*   设置 7219 以禁用译码，
*   设置为最大亮度，
*   设置为扫描所有输入，
*   使用正常操作模式，
*   并且不进行测试操作。

第 128 到 143 行创建主循环并照常设置 PIC。

**第 144 行 maxSetup ();**



这是程序的第一个实际操作，即调用设置子程序，并按照该子程序配置 7219。

**第 145 行 while (1)**

这设置了每个循环，使得 PIC 不会再次执行第 130 行到第 144 行的指令。

第 147 行到第 155 行调用子程序 maxWrite，并发送信息以在点阵上显示符号“H”。

**第 156 行 delay (60);**

这仅创建了大约 2 秒的延迟。

第 157 行到第 166 行对符号“W”执行相同操作。

**第 167 行 nzero;**

这是第 25 行定义的短语。PIC 现在将执行该行中列出的指令，这些指令将符号 0 发送到显示器。

第 168 行到第 176 行对数字 1、2、3 和 4 执行相同操作，但每个数字之间有 2 秒的延迟。

**第 177 行 for (row = 0; row < 62; row ++)**

这设置了一个外层循环，用于访问在第 31 行到第 95 行之间创建的二维数组“show”。

**第 179 行 for(col = 0; col < 9; col++)**

这设置了内层循环，用于访问数组“show”中每一行的列。

**第 181 行 maxWrite( col, show[row][col]);**

这访问数组“show”，并将信息发送给子程序 maxWrite。row 的值从 0 变化到 62，因此这会访问数组中的所有行。col 的值从 0 变化到 9，这样当 row 值从 0 变化到 62 时，PIC 可以访问数组中的每一列。

第 181 行发送列号，以控制我们要写入矩阵显示器的哪一列。然后，通过 show[row][col]，它选择数组“show”中的哪个字节将显示在矩阵显示器的当前列上。row 号初始保持为 0，而 col 号递增，直到达到值 9，此时 PIC 循环执行内层循环。这确保了 PIC 检索第一个字符的九个字节数据，以便在矩阵显示器上显示。然后 PIC 进入外层循环，将 row 中的值递增到 1。PIC 随后重复内层循环，从数组 show 中获取九个字节以显示下一个字符。然后 PIC 返回到第 177 行，并重复整个过程 62 次。通过这种方式，PIC 可以循环遍历数组中的所有行，从而从数组 show 的所有 62 行中获取所有九个字节。

**第 183 行 delay (60);**

这在显示每个字符之间调用 2 秒的延迟。

我希望您能够理解对这个程序的分析，因为它是一个相当复杂的程序，涵盖了一些新的且具有挑战性的概念。

图 7-18 展示了程序运行情况。

![../images/512435_1_En_7_Chapter/512435_1_En_7_Fig18_HTML.jpg](img/512435_1_En_7_Fig18_HTML.jpg)

图 7-18

程序运行中

## 总结

在本章中，我们学习了如何使用两种类型的键盘，以及如何使用 max7219 驱动 8×8 点阵显示器的显示。我们学习了如何设置和使用二维数组。我们还学习了如何操作一个数据字节中的位，并一次一位地通过 PIC 的输出发送它们。

在下一章中，我们将学习如何使用蓝牙设备和简单的运动传感器。

