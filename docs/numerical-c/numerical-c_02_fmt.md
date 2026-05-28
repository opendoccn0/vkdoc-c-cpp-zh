# 2. 解方程

我们将为其编写 C 程序的第一个数学应用是解二次方程。然后我们将编写一些程序来解更高次幂的方程。

## 二次方程

二次方程是最高次幂为平方变量的方程。

因此 `x² + 2x + 1 = 0`、`2x² – 6x + 7 = 0` 和 `–x² + 2x –15 = 0` 都是二次方程，但 `x³ + 2x² – 3x + 7 = 0`、`2x⁵ –3x = 0` 和 `3x – 2 = 0` 不是二次方程。

解二次方程的常规分析方法有：
*   因式分解法
*   配方法
*   使用二次公式

### 因式分解法

任何普通整数的因数就是那些能整除该整数的数。所以 15 的因数是 1, 3, 5, 和 15。如果我们被要求找出像 `x² + 5x + 6` 这样的二次方程的因式，我们想要找到两个代数项，它们相乘得到 `x² + 5x + 6`。在这种情况下，这两个项是 `(x + 2)` 和 `(x + 3)`。你可以通过将这两个项相乘来验证。

现在，如果我们被要求解方程 `x² + 5x + 6 = 0`，我们可以将方程重写为 `(x + 2)(x + 3) = 0`。现在，如果两个数相乘得 0，那么其中一个数或两个数都必须为 0。所以我们可以说要么 `(x + 2) = 0`，要么 `(x + 3) = 0`。因此，分别重新排列这些方程得到 `x = –2` 或 `x = –3`。这些是 `x² + 5x + 6 = 0` 的因式分解解。

当你第一次看到二次公式时，它可能看起来有点令人生畏，但它只是从“配方法”推导出来的。接下来将展示这一点。

### 配方法

如果我们有一个二次方程 `x² + 8x + 7 = 0`，我们可以通过取 `x²` 项和 `8x` 项并从中构造一个完全平方来解它。我们通过从 `(x + ?)²` 开始。我们需要知道在问号处放什么，以便我们最终得到方程的第一部分 `x² + 8x`。如果我们把 8 平分并代入，那么我们得到 `(x + 4)²` 作为我们的完全平方。现在，如果我们展开它，我们得到 `x² + 8x + 16`。但这比我们想要的多 16。所以我们减去它。所以现在我们可以说 `x² + 8x` 等同于 `(x + 4)² – 16`。

你可能会想为什么要这样做。

1.  好吧，我们现在可以通过将原始方程中的 `x² + 8x` 替换为 `(x + 4)² – 16`，将原始方程重写为 `(x + 4)² – 16 + 7 = 0`。
2.  所以现在我们得到 `(x + 4)² – 16 + 7 = 0`。
3.  重新整理得到 `(x + 4)² = 16 – 7`。
4.  或者 `(x + 4)² = 9`。
5.  所以现在我们对两边开平方根得到 `x = –4 +3` 或 `–3`。
6.  最后得到 `x = –4 + 3` 或 `x = –4 –3`。
7.  或者 `x= –1` 或 `–7`。

“配方法”的优点是当原始方程难以因式分解时很有用（尽管在这个例子中我们可以因式分解它）。

你只需要记住将 x 项前面的系数平分并放入平方中。

1.  所以对于 `x² + 94x – 53 = 0`。
2.  我们可以直接写成 `(x + 47)² –47² –53 = 0`。
3.  所以 `(x + 47)² = 53 + 47²`。
4.  所以开平方根 `(x + 47) = +–(53 + 47²)^(1/2)`。
5.  所以 `x = –47 + (53 + 47²)^(1/2)`。
6.  或者 `–47 – (53 + 47²)^(1/2)`。

如果 `x²` 的系数为 1，会更容易。所以如果我们必须因式分解 `2x² + 4x – 23 = 0`，最好两边都除以 `x²` 的系数。这里系数是 2，所以这样做我们得到
`x² + 2x – 23/2 = 0`
然后我们可以像之前那样继续。

### 二次公式

在一般情况下，当 `x²` 和 `x` 的系数以及常数项可以是任意数值时，我们可以写成
`ax² + bx + c = 0`
其中 `a`、`b`、`c` 是任意数值（但 `a` 不能为 0，否则就不是二次方程了）。

如果我们用常规方法对这个方程进行配方法：
1.  首先，除以 `x²` 前的系数，得到 `x² + (b/a)x + (c/a) = 0`。
2.  现在，通过将 x 前的系数减半来构造完全平方：`(x + (b/2a))² – (b/2a)²`（别忘了减去该数的平方）。
3.  然后我们可以写成 `(x + (b/2a))² – (b/2a)² = –(c/a)`。
4.  因此 `(x + (b/2a))² = (b/2a)² – (c/a)`。
5.  两边开平方根：`(x + (b/2a)) = ±((b/2a)² – (c/a))^(1/2)`。
6.  所以 `x = –(b/2a) ± ((b/2a)² – (c/a))^(1/2)`。
7.  我们可以将平方根内的分数项合并为 `b²/4a² – c/a = (b² – 4ac)/4a²`。
8.  于是平方根项变为 `((b² – 4ac)/4a²)^(1/2)`。
9.  分母的平方根可以取为 `2a`。
10. 因此现在有 `x = –b/2a ± (b² – 4ac)^(1/2) /2a`。
11. 合并两项得到 `x = (–b ± (b² – 4ac)^(1/2))/2a`

这就是二次公式。

在我们的程序中，只需让用户输入 `a`、`b`、`c` 的值，然后使用二次公式求出 `x` 的值，这就是二次方程的解。

以下代码实现了这一功能。

```c
/*quad3 - 二次方程求解器的首次尝试*/
#define _CRT_SECURE_NO_WARNINGS
#include 
#include 
main()
{
double a, b, c, xa, xb;
/* 提示并读取 x²、x 的系数和常数项 */
printf("请输入 a 的值");
scanf("%lf", &a);
printf("请输入 b 的值");
scanf("%lf", &b);
printf("请输入 c 的值");
scanf("%lf", &c);
if (pow(b, 2) < 4 * a*c) /* 判断是否为实根 */
{
/* 非实根 */
printf("不是实根");
}
else
{
/* 实根 */
xa = (-b + sqrt(pow(b, 2) - (4 * a*c))) / (2 * a);
xb = (-b - sqrt(pow(b, 2) - (4 * a*c))) / (2 * a);
printf("根为 %lf 和 %lf", xa, xb);
}
}
```

尝试用这段代码求解之前的方程 `x²+8x+7=0`。因此输入 `a=1`, `b=8`, `c=7`。

这里，`pow(b,2)` 是将 `b` 提升到 2 次幂的数学函数。

注意对 `b² < 4ac` 的检验。

如果这个条件成立，那么当我们在公式中计算 `b² – 4ac` 时，会得到一个负数。因此当我们试图对这个负数开平方根时，程序会失败。

如果你了解复数的存在，那么你可以处理负数的平方根。以下代码展示了这一点。

```c
/*quad1 - 支持复数的二次方程求解器*/
#define _CRT_SECURE_NO_WARNINGS
#include 
#include 
main()
{
double a, b, c, xra, xia, xrb, xib, xa, xb;
/* 提示并读取 x²、x 的系数和常数项 */
printf("请输入 A 的值");
scanf("%lf", &a);
printf("请输入 B 的值");
scanf("%lf", &b);
printf("请输入 C 的值");
scanf("%lf", &c);
if (pow(b, 2) < 4 * a*c) /* 判断是否为复根 */
{
/* 复根 */
/* 交换 b² 和 4ac 以求出正根，然后在答案后加上 i */
printf("复根\n");
xra = -b / (2 * a);
xia = sqrt((4 * a*c) - (pow(b, 2))) / (2 * a);
xrb = -b / (2 * a);
xib = -sqrt((4 * a*c) - (pow(b, 2))) / (2 * a);
printf("根为 %lf +%lfi 和 %lf - %lfi", xra, xia, xra, xia);
}
else
{
/* 实根 */
xa = (-b + sqrt(pow(b, 2) - (4 * a*c))) / (2 * a);
xb = (-b - sqrt(pow(b, 2) - (4 * a*c))) / (2 * a);
printf("根为 %lf 和 %lf", xa, xb);
}
}
```

尝试输入 `a=5`, `b=2`, `c=1`。

你应该得到答案 `x=–0.2+0.4i` 和 `x=–0.2–0.4i`。

## 高次方程

让我们来看一些高次方程。

### 试错法

在上一节中，我们研究了求解二次方程的方法。这相对简单。当 x 的幂次更高时，情况会变得更复杂。有一种方法乍看之下有点非解析的味道。从某些方面来说，它确实是非解析的，但这也正是计算机发挥威力的地方。你可以用纸笔来使用试错法。

具体做法是：猜测一个 `x` 的值，代入方程。如果得到的答案比我们想要的值大，就尝试一个更小的 `x` 值。如果这个值给出的答案比第一个小，那么我们就知道 `x` 的实际正确值一定介于我们尝试的两个值之间。如果你尝试这种方法，最好的方式是使用表格来理清思路。

如果我们想求解方程 `x³ + x –12 = 0`，首先需要知道它的图形是什么样的。图 2-1 是来自图形包的曲线截图。

曲线对应 `y = x³ + x – 12`，因此如果我们的方程是 `x³ + x – 12 = 0`，那么就是在求 `y = 0` 时的 `x` 值。所以观察曲线与 `x` 轴的交点。

![../images/480762_1_En_2_Chapter/480762_1_En_2_Fig1_HTML.jpg](img/480762_1_En_2_Fig1_HTML.jpg)

**图 2-1**

`y = x³ + x – 12` 的截图

这表明我们的解必须在 `x=2` 和 `x=3` 之间。

我们尝试将 `x = 2` 代入 `x³ + x –12`。

得到答案 `-2`，从图形上看大致正确。然后尝试 `x = 3`，得到 `+18`。因此我们现在可以尝试 `x = 2` 和 `x = 3` 之间的值，看看它们是大于 0 还是小于 0。

我们可以画一个表格来理清这一点（图 2-2）。

![../images/480762_1_En_2_Chapter/480762_1_En_2_Fig2_HTML.png](img/480762_1_En_2_Fig2_HTML.png)

**图 2-2**

试错法步骤表格

你可以看到 `x` 的值必须在 2.1 和 2.2 之间。如果我们继续在过高和过低的界限之间输入 `x` 的值，就会越来越接近目标值 0。如果答案精确到小数点后 25 位，那么这可能会花费一些时间。而一个 `C` 程序可以在几秒钟内完成。

你可能已经想到，这种反复插入不同值并进行测试的技术，听起来有点像我们之前使用 `for` 循环所做的工作。这正是我们在这里使用的。我们可以指定在 `for` 循环中测试“过高”和“过低”条件的次数。我们需要预先知道的是解的大致位置。对于 `x³ + x –12 = 0`，我们已经知道了这一点，但在下一个例子中，我们要求解 `x² –8x + 12 = 0`。

### 我们在寻找哪个解？

在我们的第一个程序中，我们会将方程直接编码到程序里，但在后续的示例中，我们将能够每次输入不同的方程。在这个程序中，要求解的方程是 `x² –8x –13 = 0`。

图 2-3 是该曲线的截图。

我们可以看到有两个解。我们将关注曲线左侧的那个解。该解位于 `x = –1` 和 `x = –2` 之间。通过观察曲线，`x=–1` 的值会使曲线处于一个相当低的位置，而 `x=–2` 则远高于 `x` 轴。因此，我们的起始低值将是 `x=–1`，起始高值将是 `x=–2`。请注意，“低”值不一定是你两个 `x` 值中较小的那个。在这里，对于曲线左侧的解，`x=–2` 是高值，`x=–1` 是低值，因为 `x=–2` 是曲线位于 `x` 轴上方的 `x` 值，而 `x=–1` 是曲线位于 `x` 轴下方的 `x` 值。

![../images/480762_1_En_2_Chapter/480762_1_En_2_Fig3_HTML.jpg](img/480762_1_En_2_Fig3_HTML.jpg)

**图 2-3**

`y = x² –8x –13` 的截图

图 2-4 是一个流程图，展示了此过程的基本逻辑。

![../images/480762_1_En_2_Chapter/480762_1_En_2_Fig4_HTML.png](img/480762_1_En_2_Fig4_HTML.png)

**图 2-4**

试错改进法流程图

代码如下所示。

```c
/*    trialimp */
/*    program uses x² -8x - 13 =0*/
/*    equation is solved by trial & improvement */
#define _CRT_SECURE_NO_WARNINGS
#include 
#include 
main()
{
float p2, p1, lower, upper;
double testhigh, testlow, testvalue, middle;
float constval;
int i, iterations;
/* Your curve should cross the x-axis */
/* Here, your lower value is a value of x where your curve is below the x-axis */
/* Your upper value is a value of x where your curve is above the x-axis */
/* Both values should be close to where your curve crosses the x-axis */
printf("enter initial lower value");
scanf("%f", &lower);
printf("enter initial upper value");
scanf("%f", &upper);
printf("enter number of iterations");
scanf("%d", &iterations);
/* Preset constant values  */
p2 = 1;/* coefficient of power of x squared */
p1 = -8;/* coefficient of x */
constval = -13; /* numeric constant*/
testlow = lower;
testhigh = upper;
printf("Equation is:-%f x**2 %f x %f=0\n", p2, p1, constval);
/*printf("%f x**2 %f x= %f\n", p2,p1,constval);*/
for (i = 0;i  0)
{
testhigh = middle; /* replace upper value with this one */
}
else
{
testlow = middle; /* replace lower value with this one */
}
}
printf("x is %f", middle);
}
```

第二个解位于 9 和 10 之间。观察图表，9 会给出一个小于 0 的值，而 10 会给出一个大于 0 的值。因此，这里 9 是我们的低值，10 是我们的高值。

### 三个解

我们的下一个示例是一个三次方程。其方程为 `y=x³ + 2x² – x`。该曲线的截图如图 2-5 所示。

![../images/480762_1_En_2_Chapter/480762_1_En_2_Fig5_HTML.jpg](img/480762_1_En_2_Fig5_HTML.jpg)

**图 2-5**

`y= x³ + 2x² – x` 的截图

该曲线在三个位置与 `x` 轴相交。最左边的交点位于 `x = –2` 和 `x = –3` 之间。另外两个交点都位于 `x = 0` 和 `x = 1` 之间。我们需要进一步放大才能找到这里的上下界。我们发现，对于左侧的解，上下界是 –0.1 和 0.1；对于右侧的解，上下界是 0.3 和 0.5。这凸显了试错改进法的一个潜在问题。你不能总是随意选取上下值。你需要了解图形的形状以及它与 `x` 轴的交点位置；否则，你会得到错误的答案。

此函数的代码如下所示。

```
/*    trialimp */
/*    program uses x³ +2x² - x =0*/
/*    equation is solved by trial & improvement */
#define _CRT_SECURE_NO_WARNINGS
#include 
#include 
main()
{
float p3, p2, p1, lower, upper;
double testhigh, testlow, testvalue, middle;
float constval;
int i, iterations;
/* Your curve should cross the x-axis */
/* Here, your lower value is a value of x where your curve is below the x-axis */
/* Your upper value is a value of x where your curve is above the x-axis */
/* Both values should be close to where your curve crosses the x-axis */
printf("enter initial lower value");
scanf("%f", &lower);
printf("enter initial upper value");
scanf("%f", &upper);
printf("enter number of iterations");
scanf("%d", &iterations);
/* Preset constant values  */
p3 = 1;/* coefficient of power of x power 3 */
p2 = 2;/* coefficient of power of x squared */
p1 = -1;/* coefficient of x */
constval = 0; /* numeric constant*/
testlow = lower;
testhigh = upper;
/*printf("Equation is:-%f x**2 %f x %f=0\n", p3,p2,constval);*/
printf("Equation is:%f x**3 %f x**2 %f x= 0\n", p3, p2, p1);
for (i = 0;i < iterations; i++)
{
middle = (testhigh + testlow) / 2.0;
testvalue = (p3 * middle * middle * middle) + (p2 * middle * middle) + (p1 * middle);
if (testvalue > 0)
{
testhigh = middle;/* replace upper value with this one */
}
else
{
testlow = middle;/* replace lower value with this one */
}
}
printf("x is %f", middle);
}
```

如你所见，这段代码与之前的几乎相同。只是指定了不同的函数。

### 用户输入函数

和之前一样，我们可以让用户输入他们自己的方程。这里我们将最高次幂设为 6。你可以在自己的程序中自行选择最高次幂。最高次幂为 6 的代码如下。

```
/*    trialimp */
/*    user enters an equation.*/
/*    equation is solved by trial & improvement */
#define _CRT_SECURE_NO_WARNINGS
#include 
#include 
main()
{
float p6, p5, p4, p3, p2, p1, lower, upper;
double testhigh, testlow, testvalue, middle;
float constval;
int i,  iterations, highpower;
/* Preset constant values to zero */
p6 = 0.0;
p5 = 0.0;
p4 = 0.0;
p3 = 0.0;
p2 = 0.0;
p1 = 0.0;
constval = 0.0;
/* Enter the highest power of x in your equation */
/* (so that you don't have to enter values if you don't have higher powers) */
printf("enter highest power of x (max 6)");
scanf("%d", &highpower);
/* Enter the coefficient for each of your powers */
switch (highpower) {
case 6:
printf("enter coefficient of x power 6(-9 to 9)");
scanf("%f", &p6);
case 5:
printf("enter coefficient of x power 5(-9 to 9)");
scanf("%f", &p5);
case 4:
printf("enter coefficient of x power 4(-90 to 9)");
scanf("%f", &p4);
case 3:
printf("enter coefficient of x power 3(-9 to 9)");
scanf("%f", &p3);
case 2:
printf("enter coefficient of x power 2(-9 to +9)");
scanf("%f", &p2);
case 1:
printf("enter coefficient of x (-9 to +9)");
scanf("%f", &p1);
case 0:
printf("enter numeric constant (-999 to +999)");
scanf("%f", &constval);
default:
printf("default");
}
/* Display the equation you have entered */
printf("Equation is:- ");
printf("%f x**6+%f x**5+%f x**4+%f x**3 +%f x**2 %f x= %f\n", p6, p5, p4, p3, p2, p1, constval);
/* Your curve should cross the x-axis */
/* Here, your lower value is a value of x where your curve is below the x-axis */
/* Your upper value is a value of x where your curve is above the x-axis */
/* Both values should be close to where your curve crosses the x-axis */
printf("enter initial lower value");
scanf("%f", &lower);
printf("enter initial upper value");
scanf("%f", &upper);
printf("enter number of iterations");
scanf("%d", &iterations);
testlow = lower;
testhigh = upper;
for (i = 0;i < iterations; i++)
{
middle = (testhigh + testlow) / 2.0;
testvalue = (p6 * middle * middle * middle * middle * middle * middle) + (p5 * middle * middle * middle * middle * middle) + (p4 * middle * middle * middle * middle) + (p3 * middle * middle * middle) + (p2 * middle * middle) + (p1 * middle) + constval;
if (testvalue > 0)
{
testhigh = middle;
}
else
{
testlow = middle;
}
}
printf("x is %f", middle);
}
```

### 练习

通过试错法求解下列方程，你可以像之前的示例那样，将公式输入代码并编译新程序，或者将其输入到后面的程序中。你需要先找到函数的图像，以便确定初始的上下界。你可以使用任何你拥有的绘图软件来完成此操作，例如 Graph 和 Autograph。如果没有绘图软件，你可以在附录中找到上下界值。

1. `y = x² – 6x + 8`
2. `y = x² – 8x +12`
3. `y = 2.6x³ –17.3x – 6.5`
4. `y = 5x⁶ –13x⁴ +2x`
5. `y = x³ + 5`
6. `y = x⁴ + 2x³ – 6x²`
7. `y = 2x² + x + 3`
8. 修改你的程序，使其包含一个含有反函数的函数，用于试错法。你需要包含的函数是`y = 2x² – 2/x²`。
9. 执行与问题 8 类似的操作，但使用函数`y = 0.75x² – 0.8x³`。
10. 执行与问题 8 类似的操作，但这次使用函数`y = 1/(10x⁵) – 7x⁶/10`。