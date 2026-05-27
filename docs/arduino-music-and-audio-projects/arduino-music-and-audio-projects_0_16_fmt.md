# 第 16 章 数字滤波器

在了解了如何使用 Arduino 实现一些数字效果之后，我想探讨一种特定形式的效果，即数字滤波器。*滤波器*是一种根据频率值改变其幅度的电路。传统上，这些滤波器采用模拟电子技术实现，由电容器、电阻器、电感器和运算放大器构成。近年来，一种用模拟电路实现滤波器的新方法被开发出来，称为开关电容滤波器。

然而，数字滤波器的发展提供了一种廉价且灵活的方式来创建可用处理器实现的滤波器。随着 CPU 资源日益廉价，这类滤波器正变得越来越有用。

## 滤波器类型

滤波器有四种基本类型——低通、高通、带通和带阻。此外还有全通和梳状滤波器等其他类型。顾名思义，高通滤波器允许高频通过并阻止低频，而低通滤波器则相反——它允许低频通过并阻止高频。带通滤波器允许两个频率点之间的频率范围通过，而带阻滤波器则相反。

当然，这只是一个粗略的简化，此外还有滤波器形状或所谓的*传递函数*这一复杂因素。设计滤波器的方法有很多，但三种标准的滤波器形状分别称为巴特沃斯滤波器、贝塞尔滤波器和考尔滤波器（有时也称为椭圆滤波器）。每种滤波器都有其自身特性，它们都显示在图 16-1 中。

![img/index-410_1.png](img/index-410_1.png)

![img/index-410_2.png](img/index-410_2.png)

通带纹波 = 0.5dB

巴特沃斯滤波器

滤波器阶数 n = 3

0 = 0.5

0.707

切比雪夫滤波器

理想低通滤波器

考尔滤波器或椭圆滤波器

频率

**图 16-1.** 标准滤波器形状

理想的滤波器形状是一个矩形，在*截止频率*（或称转折频率）之前，所有信号都不受影响地通过，而超过该频率后则没有任何信号通过。通俗地说，这被称为“砖墙式”滤波器。

这不仅不切实际，而且也不理想。这是因为在实际应用中，它无法保持稳定，会在转折频率处产生振荡或振铃。

巴特沃斯滤波器具有最平坦的特性；也就是说，通带和阻带内都没有纹波，且其衰减速度比其他两种滤波器慢。切比雪夫滤波器衰减更快，但通带内有纹波，而考尔滤波器衰减最快，并且在阻带内有一个零点。然而，为此付出的代价是阻带的衰减深度不如其他两种滤波器。对于切比雪夫和考尔滤波器，你还可以通过增加通带纹波来换取更快的衰减速度。

要描述这些参数是如何定义的，恐怕需要整本书的篇幅。这涉及大量复数数学运算，因此我仅向你展示一些以数字方式实现滤波器的方法。

> **注意** *复数*是由两部分组成的数——一部分是实数，另一部分是虚数。虚部是一个乘以负一平方根的数，由于这样的数不存在或不可能存在，因此被称为*虚数*。实际上，数的虚部只是与实数正交（即成直角）的数。在处理波形时，实数是幅度，虚数是相位。它们有自己独特的加法、减法、乘法和除法规则。

## 低通滤波器

最容易理解的滤波器之一称为*滑动平均滤波器*。它用于减少数据中的快速变化，并显示潜在趋势。在金融领域，股票或商品价格常以 200 天滑动平均值的形式报价或绘制图表。这意味着价格是过去 200 天的平均值。实际上，这是一个低通滤波器，因为它消除了快速的日常波动。然而，这些价格可以被视为连续变化价格在每日收盘时的采样，就像音频采样一样。

这种滤波器很容易实现，只需将最近 `n` 个样本相加并除以 `n`，因此不需要特殊技术。但了解如何用适用于任何其他滤波器的术语来表达这一操作是很有用的。

本章中的代码使用了 Arduino IDE 工具菜单中的串行绘图窗口。

该功能是在 1.6.6 版本中引入的。它允许你以图形方式查看数值。在开始滚动之前，它显示 500 个绘图位置，并且还会自动缩放 y 轴，有时以有用的方式进行。你可以使用它来查看缓冲区的内容，从而观察输入和输出波形。

清单 16-1 中的程序展示了一个可在 Arduino Uno 上实现的滑动平均滤波器。

**清单 16-1.** 滑动平均滤波器

```cpp
// 滑动平均滤波器 - Mike Cook

// 使用字节缓冲区

// 打开绘图窗口

const int bufferSize = 250;

byte inBuffer[bufferSize], outBuffer[bufferSize];

void setup() {

Serial.begin(250000);

displayWave(); // 清除显示

makeWave(2);

delay(600);

runningAvfilter(20);

displayWave();

}

void loop() {

}

void makeWave(int wave){

switch(wave){

case 0: makeTriangle();

break;

case 1: makeSin();

break;

case 2: makeSquare();

break;

case 3: makeNoise();

}

}

void makeTriangle(){

// (increment/bufferSize) 决定周期数

int increment = 8, wave = 0;

// 生成三角波

for(int i=0; i<bufferSize; i++){

wave += increment;

if(wave > (255 - increment) || wave < 0) {

increment = -increment;

wave += increment;

}

inBuffer[i] = (byte)wave;

}

}

void makeSin(){

// increment 控制频率

int count = 0, increment= 10;

for(int i=0; i<bufferSize; i++){

count += increment;

if(count > 360) count -= 360;

inBuffer[i] = (byte)(127+ (127.0*sin((float)count / 57.2957795 )));

}

}

void makeSquare(){

int period = 30, count = 0;

boolean change = true;

for(int i=0; i<bufferSize; i++){

count++;

if(count >= period){

count = 0;

change = !change;

}

if(change){

inBuffer[i] = 255;

}

else {

inBuffer[i] = 0;

}

}

}

void makeNoise(){

randomSeed(analogRead(4));

for(int i=0; i<bufferSize; i++){

inBuffer[i] = (byte)random(255);

}

}

void runningAvfilter(int n){

int acc;

for(int i=0; i<(bufferSize-n); i++){

acc=0;

for(int j=0; j<n; j++){

acc += inBuffer[i+j];

}

outBuffer[i]= acc/n; // 保存平均值

}

}

void displayWave(){

for(int i=0; i<bufferSize; i++){

Serial.println(inBuffer[i]);

}

for(int i=0; i<bufferSize; i++){

Serial.println(outBuffer[i]);

}

}
```

![img/index-413_1.jpg](img/index-413_1.jpg)

该程序能够生成多种不同的波形，用计算出的样本填充输入缓冲区。然后对输入缓冲区应用滤波器，并将结果存储在输出缓冲区中。最后，将输入和输出缓冲区并排绘制，以便在左侧显示输入波形，在右侧显示输出波形。所有代码都在 `setup` 函数中，因此它只运行一次。

输入波形由传递给 `makeWave` 函数的数字决定，可以是三角波、正弦波、方波和随机噪声。然后，`runningAvfilter` 函数执行实际的滤波操作；它接收一个数字，该数字决定了用于执行平均运算的样本数量。最后，绘制两个缓冲区。你只需更改调用函数时使用的数字，即可改变波形和用于平均的样本数量。通过更改每个波形函数开头的数字，可以改变输入波形的频率。

结果可能会让你感到惊讶，也可能不会。结果如图 16-2 至 16-5 所示。

**图 16-2.** 三角波

![img/index-414_1.jpg](img/index-414_1.jpg)

请注意，当输入为三角波时，输出非常接近正弦波。这是因为构成三角波的额外谐波被滤除了，只留下了基波。

**图 16-3.** 正弦波

图 16-3 中波形形状变化不大，但请注意幅度有所减小。这是因为低通滤波器的衰减作用。观察当改变平均运算所采用的样本数量时，幅度如何变化。如果你对波形中多于输入样本数量的点进行平均，幅度将会下降；否则，幅度将保持不变。

![img/index-415_1.jpg](img/index-415_1.jpg)

**图 16-4.** 方波

此处可见平均化处理的过程。在快速跳变时，该跳变的影响需要时间才能显现。因此输出会逐渐上升直至达到最大值，然后保持在该电平，直到出现相反的跳变。换句话说，你会得到一个平顶三角波。改变平均化的样本数量，会改变上升和下降的斜率。平均点越少，斜坡越陡，平顶越宽。

![img/index-416_1.jpg](img/index-416_1.jpg)

**图 16-5.** 噪声

图 16-5 中的输入波形是一组随机数，称为*白噪声*。平均后的输出信号仍然是噪声，但其频率和幅度的范围要窄得多。这种信号被称为*棕噪声*，因为“白”频谱已向光谱的红色端偏移。

> **注意** 不要将棕噪声与布朗噪声混淆。布朗噪声是通过向累加器添加小范围随机数而产生的。

本程序中使用的所有缓冲区都是字节缓冲区，这意味着每个样本的动态范围仅为 0 到 255。

## 描述滤波器

这可以用类似于硬件原理图的方式图解描述。其中使用了一些标准符号和标记，你会在任何关于数字滤波的文献中遇到它们。

## 运行平均滤波器

基本功能是延迟，用内含字母 T 的矩形表示。通常，这个延迟是一个样本的延迟，当这些延迟单元排列成链时，样本会随着时间推移从一个传递到另一个，这与第 15 章中使用的缓冲区图非常相似。一个内含 `+` 号的圆圈是加法器，内含数字的圆圈是乘法器。刚采集的样本索引为 `n`，其前一个样本索引为 `n-1`。输入样本称为 `X`，输出样本称为 `Y`。图 16-6 显示了运行平均滤波器的框图。

```
x[n]
x[n-1]
x[n-2]
x[n-3]
x[n-4]
x[n-m]
T
T
T
T
T
+
1/m
y[n]
```

**图 16-6.** `运行平均滤波器框图`

你可以看到每个样本沿着链向下传播，链的长度等于你想要平均的样本数量；在此例中，数量为 `M`。这些样本被求和，然后乘以 `1/m`，这等同于除以 `m`。因此，要得到输出样本 `y[n]`，你需要计算最后 `m` 个样本的平均值。

有一个巧妙的技巧可以最大限度地减少所需的算术运算次数，那就是只保留所有样本的累加和。然后，在乘以 `1/m` 之前，减去最后一个样本并加上最新的样本。这意味着无论你平均多少个样本，都只需要进行两次加法（就处理能力而言，减法被视为负加法）和一次乘法。通常，乘法比除法效率更高。

## 陷波滤波器

虽然运行平均滤波器可以去除噪声，但它也会对数据进行滤波。如果你有特定频率的干扰，例如来自家用交流电源的干扰，你可以专门滤除该频率，而保留其他频率不变。为此，你需要一个 `递归` 滤波器。你之前看到的滤波器是非递归滤波器，其输出由先前输入的函数决定。在递归滤波器中，输出由先前输入和先前输出的函数决定。

这些滤波器可能不稳定，因为它们是反馈系统。如果反馈的信号过多，就会产生“啸叫”或振荡。有时这简称为“反馈”，深受主音吉他手的喜爱。图 16-7 显示了陷波滤波器的框图。

```
x[n]
x[n-1]
x[n-2]
y[n-2]
y[n-1]
y[n]
T
T
T
T
-0.9483
1.8532
-1.9021
+
y[n]
非递归部分
递归部分
```

**图 16-7.** `陷波滤波器框图`

图 16-7 展示了两个短延迟链，一个处理先前的输入，另一个处理先前的输出。请注意，参与求和的三个样本首先会乘以一个有符号常数。

负值会使总和变小，正值则使其变大。

> **注意** 大多数递归滤波器都可以用非递归形式实现。然而，执行非递归滤波器需要多得多的样本，通常是 20 到 50 倍。

为了了解如何实现这一点，清单 16-2 展示了该陷波滤波器与多种输入波形一起使用的情况。

**清单 16-2.** `一个陷波滤波器`

```cpp
// 陷波滤波器 - Mike Cook
// 使用整数缓冲区
// 打开绘图窗口

const int bufferSize = 250;
int inBuffer[bufferSize];
int outBuffer[bufferSize];

void setup() {
  Serial.begin(250000);
  displayWave(); // 清除显示
  makeWave(0);   // 创建输入缓冲区波形
  notchFilter(); // 执行滤波
  displayWave(); // 输出到绘图窗口
}

void loop() {
}

void makeWave(int wave){
  // 清除缓冲区
  for(int i=0; i<bufferSize; i++){
    outBuffer[i] = 0;
  }
  for(int i=0; i<bufferSize; i++){
    inBuffer[i] = 0;
  }
  switch(wave){
    case 0:
      makeTriangle();
      makeSin();
      break;
    case 1:
      makeSquare();
    case 2:
      inBuffer[0] = 120; // 脉冲
  }
}.

void makeSin(){
  // 增量控制频率
  int count = 0;
  int increment= 18;
  for(int i=0; i<bufferSize; i++){
    count += increment;
    if(count > 360) count -= 360;
    inBuffer[i] += (int)(64.0 * sin((float)count / 57.2957795 ));
  }
}

void makeTriangle(){
  // 增量/缓冲区大小决定周期数
  int increment = 6, wave = 100;
  // 生成三角波
  for(int i=0; i<bufferSize; i++){
    wave += increment;
    if(wave > (120) || wave < -120) {
      increment = -increment;
      wave += increment;
    }
    inBuffer[i] = wave;
  }
}

void makeSquare(){
  int count = 0, limit = 10;;
  boolean wave = true;
  for(int i=0; i<bufferSize; i++){
    if(wave) inBuffer[i] = 120; else inBuffer[i] = -120;
    count++;
    if(count >= limit){
      count = 0;
      wave = !wave;
    }
  }
}

void notchFilter(){ // 针对 20 个样本的波形
  // 初始化输出缓冲区
  outBuffer[0] = 0; // inBuffer[0]
  outBuffer[1] = 0; // inBuffer[1]
  for(int i=2; i<(bufferSize); i++){
    outBuffer[i] = ((1.8523*(float)outBuffer[i-1] - 0.94833* (float) outBuffer[i-2]
      + (float)inBuffer[i] - 1.9021*(float) inBuffer[i-1] + (float)inBuffer[i-2]));
  }
}.

void displayWave(){
  for(int i=0; i<bufferSize; i++){
    Serial.println(inBuffer[i]);
  }
  for(int i=0; i<bufferSize; i++){
    Serial.println(outBuffer[i]);
  }
}
```

![](img/index-420_1.jpg)

与之前的清单一样，所有操作都在 `setup` 函数中执行，因此它只运行一次。你可以将此陷波滤波器应用于三种输入波形之一：带有干扰正弦波的三角波、方波以及一个在起始处只有一个样本、其余部分为空的输入缓冲区。关于最后一种选项，稍后会详细介绍。输入波形显示在绘图窗口的左侧，输出显示在右侧。

该陷波滤波器设计用于滤除一个周期内包含 20 个样本的信号。其对应的实际频率由你的采样率决定。对于 60Hz 的电源频率，这将是每秒 1200 个样本；对于 50Hz 的电源频率，这将是每秒 1000 个样本。请注意，缓冲区是整数缓冲区，这使代码稍微简单一些。结果如图 16-8 至 16-10 所示。

**图 16-8.** `带有干扰的三角波`

![](img/index-421_1.jpg)

图 16-8 展示了干扰信号被陷波滤波器消除的经典案例。输入波形是通过将正弦波与三角波相加得到的，右侧显示的是纯三角波。嗯，还有一些波动，但可以通过使用更高阶的滤波器来消除。

**图 16-9.** `陷波频率下的方波`

图 16-9 展示了我最喜欢给学生做的一个练习。你有一个位于陷波频率的方波。暂时忽略中间的那部分，你为什么会预期这样的输出？回想一下第 [10 章](http://dx.doi.org/10.1007/978-1-4842-1721-4_10)关于波形由一系列正弦波构成的讨论，以及方波包含无穷多个正弦波的内容。我们在这里所做的就是移除基波，留下无穷多个高次谐波。这就像拼图中拿掉最后一块。如果你向那个输出波形中加回一个正弦波，你就会得到一个方波，尽管输出波形形状如此奇特。

中间的那部分是输出缓冲区的起始位置。当你开始滤波时，由于没有之前的样本，尽管算法需要最近的两个样本，因此你并没有正确实现滤波器，需要一段时间滤波器才能稳定并产生稳定的输出。滤波器的这种特性，即对突变的响应，被称为其 `冲激响应`。滤波器的响应越陡峭，稳定所需的时间就越长。这就是我之前说理想的“砖墙”滤波器并不可取的原因，因为它稳定所需的时间太长。你可以通过给滤波器输入一个仅在起始处有一个非零样本的信号来观察其冲激响应。这就像敲击一口钟，观察它如何回响。图 16-10 展示了这一点。

![](img/index-422_1.jpg)

**图 16-10.** `滤波器的冲激响应`

在图 16-10 中很难看到输入信号，因为它与坐标轴在同一点上只有一个样本，但输出中的振铃现象却清晰可见。请注意，这个频率与陷波频率相同。在某种程度上，这显示了电路对该频率的敏感程度以及它如何能迅速将其吸收。冲激响应越大，稳定所需的时间就越长。

## 频率响应

到目前为止，你已经观察了滤波器的输入和输出波形，但大多数时候，你更关心滤波器对各种频率（而非波形形状）的作用。这就是滤波器的传递函数，或称频率响应。清单 16-3 中的程序依次绘制了七种不同滤波器的频率响应。每个滤波器先用 60 或 100 个频率波进行初始化，然后对每个波进行滤波。输入与输出的变化以分贝（dB）表示。为了稍微展开显示，每个点被打印四次。滤波器逐个循环，每个滤波器之间有两秒的延迟。

# 清单 16-3. 滤波器频率响应

```cpp
// DSP filter plot - Mike Cook

// 绘制 7 种滤波器的频率响应

// 打开绘图窗口

const int bufferSize = 250;

int inBuffer[bufferSize];

int outBuffer[bufferSize];

int displayCount = 499;

float att =0.0;

void setup() {

    int steps;

    Serial.begin(250000);

    for(int k=0; k<7; k++){

        clearPlot();

        displayCount = 499;

        if(k < 3) steps = 60; else steps = 100;

        for(int i=2; i<steps; i++){

            makeWave(i); // 创建输入缓冲区波形

            filter(k); // 执行滤波

            measure(); //

        }

        while(displayCount > 0){ // 移位至末尾

            Serial.println(att);

            displayCount--;

        }

        delay(2000);

    }

}

void loop() { // 空循环

}

void makeWave(int freq){

    float count = 0.0;

    float increment= 360.0 / ((float)(bufferSize+1) / (float)freq);

    for(int i=0; i<bufferSize; i++){

        inBuffer[i] = (int)(4960.0 * sin(count / 57.2957795 ));

        outBuffer[i] = 0;

        count += increment;

        if(count > 360.0) count -= 360.0;

    }

}

void measure(){

    int point = bufferSize - 1;

    float accIn = 0.0, accOut = 0.0;

    while(point > 0){

        if(outBuffer[point] > 0) accOut += (float)outBuffer[point];

        else

            accOut -= (float)outBuffer[point];

        if(inBuffer[point] > 0) accIn += (float)inBuffer[point];

        else

            accIn -= (float)inBuffer[point];

        point --;

    }

    att = 10* log(accOut / accIn);

    for(int i=0; i<4; i++) {

        Serial.println(att);

        displayCount--;

    }

}

void filter(int f){

    switch(f){

        case 0: average(2);

            break;

        case 1: average(3);

            break;

        case 2: average(4);

            break;

        case 3: notchFilter();

            break;

        case 4: bandPass();

            break;

        case 5: highPass(1);

            break;

        case 6: highPass(-1);

    }

}

void highPass(int n){

    for(int i=1; i<(bufferSize); i++){

        outBuffer[i] = 0.3*(float)outBuffer[i-1] +(float)n*0.3*(float)inBuffer[i] -

            0.3*(float)inBuffer[i-1];

    }

}

void bandPass(){

    for(int i=2; i<(bufferSize); i++){

        outBuffer[i] = (0.9*(float)outBuffer[i-1] - 0.8* (float) outBuffer[i-2]

            + (float)inBuffer[i] );

    }

}

void notchFilter(){ // 针对 20 个样本的波形

    for(int i=2; i<(bufferSize); i++){

        outBuffer[i] = ((1.8523*(float)outBuffer[i-1] - 0.94833* (float) outBuffer[i-2]

            + (float)inBuffer[i] - 1.9021*(float) inBuffer[i-1] + (float)inBuffer[i-2]));

    }

}

void average(int n){

    int acc;

    for(int i=0; i<(bufferSize-n); i++){

        acc=0;

        for(int j=0; j<n; j++){

            acc += inBuffer[i+j];

        }

        outBuffer[i]= acc/n; // 保存平均值

    }

}

void clearPlot(){

    for(int i=0; i<500; i++){

        Serial.println(0);

    }

}
```

`filter` 函数决定使用哪种滤波器；总共有七种。三种版本的运行平均滤波器，接着是你之前见过的陷波滤波器，然后是带通、高通和低通滤波器。

如果你查看代码，会发现并没有专门的低通滤波器，而是使用了高通滤波器，但中间项为负值。这就是将高通滤波器转变为低通滤波器所需的全部操作。

`makeWave` 函数创建一个正弦波，其频率由传入的数字决定。这个数字通常在 0 到 100 之间，但在平均滤波器的情况下，它被限制为 60，以确保平均操作不会跨越一个周期。如果跨越了一个周期，响应会像考尔滤波器那样在高频处出现增益。尝试增加传入 `average` 函数的数字，亲自观察一下。

一旦一个频率被滤波，`measure` 函数就会计算输入和输出的相对大小。这看起来可能以一种奇怪的方式完成，即累加缓冲区中所有样本的值。不仅如此，负值还会从总数中减去，从而使总数更大。这实际上就是测量波形均方根（RMS）值时发生的情况，即均方值的根。平方部分实际上就是去除负值，使其变为正数。这里不需要开根号，因为你只需要输入缓冲区总数与输出缓冲区总数的比值，因此根号实际上相互抵消了。

该比值取对数后乘以约 10，就得到了以分贝为单位的响应，因此在图上很容易观察。

这个函数为每次测量绘制四个点，并在每次绘图时递减 `displayCount` 变量。在滤波器完成一次完整扫描后，显示内容会移动到距离显示器左侧一个绘图点的位置。IDE 软件版本中有一个小问题，如果再多移动一个点，有时会完全搞乱自动缩放功能。这就是为什么 `displayCount` 变量初始设置为 499 而不是 500。图 16-11 显示了该程序输出的带通响应。

# 图 16-11. 带通滤波器响应

这些滤波器为了方便使用了浮点运算，但与整数运算相比速度较慢。因此，经常使用定点运算。这并不像看起来那么复杂；只需将所有数字放大 1000 倍左右，并记住结果也相应地放大了 1000 倍。

## 傅里叶变换

第[10](http://dx.doi.org/10.1007/978-1-4842-1721-4_10)章解释了任何波都可以由一组正弦波和余弦波构成，这被称为傅里叶合成，因为你是通过叠加各次谐波分量来构建波函数。这个过程可以反过来进行。你可以将一个波函数分解为其各次谐波分量。这被称为傅里叶分析，它涉及一组统称为傅里叶变换的数学运算。

此外，还有一种减少所需计算量的快捷方法，称为快速傅里叶变换（FFT）。这个过程比较复杂，需要一些复杂的数学知识，但幸运的是，很多人已经完成了数学推导，你可以将 FFT 视为一个黑盒。你只需要了解一点输入和输出内容即可。我发现 Open Music Labs 为 Arduino 提供的一个最佳 FFT 实现，网址是[`wiki.openmusiclabs.com/wiki/ArduinoFFT?action=AttachFile&do=get&target=ArduinoFFT2.zip`](http://wiki.openmusiclabs.com/wiki/ArduinoFFT?action=AttachFile&do=get&target=ArduinoFFT2.zip)。下载该文件并解压缩文件夹。在其中，你会找到一个名为 `FFT` 的文件夹。将其拖入你的 Arduino 库文件夹，然后重启 IDE。

## 初识 FFT

这个 FFT 库附带的一个示例叫做 `fft_adc_serial`，它从 Arduino 的 A/D 转换器采样信号，并将结果打印到串口窗口。然而，这并不是一个非常有用的操作，因为你看到的只是一大堆数字闪过。我修改了这个示例程序，使其更能说明 FFT 的功能。如代码清单 16-4 所示。

# 代码清单 16-4. FFT 入门

```cpp
/*

fft_adc_plot_slow - 作者：Mike Cook

采样频率 8.88KHz

*/

#define LOG_OUT 1 // 使用对数输出函数

#define FFT_N 256 // 设置为 256 点 FFT

#include <FFT.h> // 包含库文件

int timer0;

void setup() {

    Serial.begin(250000); // 使用串口

}
```

## 慢速采样 FFT

```cpp
timer0 = TIMSK0; // 保存正常的定时器 0 状态

TIMSK0 = 0;

pinMode(8, INPUT_PULLUP); // 用于冻结显示

// pinMode(2, OUTPUT); // 用于监控采样率

}

void loop() {

int k;

while (1) { // 减少抖动

TIMSK0 = 0; // 关闭定时器 0 以降低抖动

cli(); // 在 Arduino 1.0 上，UDRE 中断会大大减慢此过程

// PORTD |= 0x4; // 将引脚 2 置高，以计时 256 个采样点

for (int i = 0; i < 512; i += 2) { // 保存 256 个采样点

k = (analogRead(0) - 0x0200) << 6;

fft_input[i] = k; // 将实部数据放入偶数 bin

fft_input[i + 1] = 0; // 将奇数 bin 置 0

}

// PORTD ^= 0x4; // 清除引脚 2 高电平，以计时 256 个采样点

fft_window(); // 对数据进行加窗以获得更好的频率响应

fft_reorder(); // 在执行 FFT 之前重新排序数据

fft_run(); // 在 FFT 中处理数据

fft_mag_log(); // 以对数形式获取 FFT 输出

sei(); // 使能中断

TIMSK0 = timer0; // 重启定时器

// 将 bin 发送到绘图器

for (byte i = 0; i < FFT_N / 2; i++) {

for (byte j = 0; j < 3; j++) { // 每个 bin 发送三次

Serial.println(fft_log_out[i]); // 发送数据

// Serial.println(fft_oct_out[i]); // 发送数据

}

}

for (byte j = 0; j < 116; j++) Serial.println(0);

delay(2000);

// while(digitalRead(8)) { } // 保持直到此引脚为低电平

}

}
```

这段代码使用了简单的数字读取功能，并以约 `8.88KHz` 的频率从 `A0` 模拟输入采集样本。在采样期间，定时器 0 被禁用，中断被禁止，以减少采样时间的抖动。一旦采样完成，其余处理可以在正常中断运行的情况下进行，这将允许延时函数正常工作。我还添加了一个额外的可选控制，即引脚 8 上的一个按钮。这可用于触发另一组采样，或者如果作为开关实现，则可以充当运行/保持开关。每个样本显示两秒钟，然后采集下一个样本。

样本被放入一个缓冲区，称为一个 bin。偶数 bin 存放样本的实部；虚部则放入奇数 bin。对于从硬件采集的实信号，没有虚部，因此它们被填充为零。有一个被注释掉的选项，用于在采样期间拉高引脚 2，这样你就可以在示波器上对采样过程进行计时。FFT 完成后，结果会显示在串口绘图窗口中。

我使用这段代码，从信号发生器输入了不同频率的正弦波信号。结果如图 16-12 所示。

![](img/index-428_1.jpg)

100Hz
200Hz
400Hz
800Hz
1600Hz
3200Hz
6400Hz

`图 16-12.` 慢速采样 FFT 的输出

对正弦波执行 FFT 的结果应该是一个单一的 bin，其中包含一个与信号频率相对应的大数值。而实际得到的是峰值向相邻几个 bin 的扩散。你可以看到，随着频率增加，包含最大采样值的 bin 在图 16-12 中向右移动。然而，看看最后一个输出，即 `6400Hz` 的那个，它位于前一个输出的左侧——那么这是怎么回事呢？嗯，还记得你之前看过的奈奎斯特速率吗？在 `8.88KHz` 的采样率下，可以无混叠采样的最高频率是 `4.44KHz`，因此最后一个图的频率对于采样率来说太快了，这是一个*混叠*峰值。

![](img/index-429_1.jpg)

峰值扩散和峰值外的噪声是由于输入波形不是整数个周期造成的。傅里叶变换假设你有一个无限重复的信号，而显然你没有。如果你将最后一个样本与第一个样本连接起来，波形中会出现不连续性，这些不连续性表现为泄漏和噪声。为了最小化这种影响，信号在缓冲区的开始和结束处被逐渐减弱。这被称为“加窗”，调用函数 `fft_window` 即可实现。窗口函数有很多种，但这个库只使用了一种——汉宁窗。这个窗口本质上是一个应用于整个窗口的余弦函数。图 16-13 显示了汉宁函数以及输入缓冲区中的波形，分别是在应用此函数之前和之后。

`图 16-13.` 加窗

采样率与采样点数共同决定了变换后 bin 中包含的内容。实际上，FFT 的输出是对称的，包含正频率和负频率。负频率没有意义，这里没有显示；它们只是正频率的镜像。在一些书籍中，会显示这些镜像。

该库示例采用了一些技巧来加快采样速度，例如让 D/A 转换器持续运行，以便在处理和存储前一个样本的同时，可以采集下一个样本。通过这种方式，采样率可以提高到 `38.2KHz`，奈奎斯特速率为 `19.1KHz`。我修改了这段代码以适应本显示，如代码清单 16-5 所示。

### 代码清单 16-5. 快速采样 FFT

```cpp
/*

fft_adc_serial.pde - 由 Mike Cook 修改

38.2KHz 采样率

访客 openmusiclabs.com 7.7.14

用于测试 fft 库的示例草图。

它从 ADC0（模拟 0）读取数据并进行处理

使用 FFT。数据通过串口以 250kb 的速率发送出去。

*/

#define LOG_OUT 1 // 使用对数输出函数

#define FFT_N 256 // 设置为 256 点 FFT

#include <FFT.h> // 包含库文件

int timer0;

void setup() {

Serial.begin(250000); // 使用串口

timer0 = TIMSK0;

ADCSRA = 0xe5; // 将 ADC 设置为自由运行模式

ADMUX = 0x40; // 使用 ADC0

DIDR0 = 0x01; // 关闭 ADC0 的数字输入

pinMode(8, INPUT_PULLUP); // 用于冻结显示

}

void loop() {

while (1) { // 减少抖动

TIMSK0 = 0; // 关闭 timer0 以降低抖动

cli(); // 在 Arduino 1.0 上，UDRE 中断会严重拖慢此过程

for (int i = 0; i < 512; i += 2) { // 保存 256 个采样点

while (!(ADCSRA & 0x10)); // 等待 ADC 就绪

ADCSRA = 0xf5; // 重启 ADC

byte m = ADCL; // 获取 ADC 数据

byte j = ADCH;

int k = (j << 8) | m; // 组合成一个整数

k -= 0x0200; // 转换为有符号整数

k <<= 6; // 转换为 16 位有符号整数

fft_input[i] = k; // 将实部数据放入偶数位

fft_input[i + 1] = 0; // 将奇数位设为 0

}

fft_window(); // 对数据进行加窗处理以获得更好的频率响应

fft_reorder(); // 在执行 FFT 前重新排序数据

fft_run(); // 在 FFT 中处理数据

fft_mag_log(); // 以对数形式获取 FFT 输出

fft_mag_octave();

sei(); // 启用中断

TIMSK0 = timer0; // 重启定时器

// 将频段数据发送到绘图仪

for (byte i = 0; i < FFT_N / 2; i++) {

for (byte j = 0; j < 3; j++) { // 每个频段发送三次

Serial.println(fft_log_out[i]); // 发送数据

}

}

for (byte j = 0; j < 116; j++) Serial.println(0);

// while(digitalRead(8)) { } // 保持直到此引脚为低电平

delay(2000);

}

}
```

用 `400Hz` 正弦波输入运行此代码，然后切换为方波，你可以看到直至奈奎斯特频率的所有谐波。如图 16-14 所示。

![](img/index-432_1.jpg)

400 Hz 正弦波
基波
400 Hz 方波
谐波
18.8KHz

`图 16-14.` 正弦波与方波

## 总结

你已经了解了如何利用 Arduino Uno 有限的处理能力来应用数字信号处理。这些方法可用作滤波器，其频率范围受每个采样所需处理量的限制。随后，通过使用 FFT 库，你学会了如何将信号分解为其组成成分，并测量频率和谐波。这可以作为调音指示器使用，尽管它并不像听起来那么简单。对于真实乐器，谐波成分会随音符持续时间变化，且基波并不总是最强的谐波。下一章将介绍一些运用本章理论的项目。