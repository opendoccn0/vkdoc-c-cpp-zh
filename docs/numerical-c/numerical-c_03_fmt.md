# 3. 数值积分

在微积分中，如果我们想要求曲线下的面积，通常有一种简单的微积分技巧可以使用。考虑图 3-1 中的曲线。这是曲线 `y = 2x – x²`。

![../images/480762_1_En_3_Chapter/480762_1_En_3_Fig1_HTML.png](img/480762_1_En_3_Fig1_HTML.png)

**图 3-1**

求曲线与 x 轴之间的面积

该技巧包括将指数加一，然后除以这个新指数。

这由下式指定：

![`$$ \underset{0.4}{\overset{1.6}{\int }}2x-{x}²\kern0.125em dx $$`](img/480762_1_En_3_Chapter_TeX_Equa.png)

在这个例子中，我们选择求 x 轴上 0.4 到 1.6 之间的面积。因此，当我们进行积分并代入 x 的值时，就得到了曲线下方的面积。

1.  对函数 `y = 2x – x²` 进行积分（指数加一，然后除以该数），我们得到 `2x²/2 – x³/3 + c`，其中 `c` 是常数。
2.  将 x 的两个上下限 1.6 和 0.4 代入，我们得到 `(1.6² – 1.6³/3 + c ) – (0.4² – 0.4³/3 + c )`
3.  计算这个表达式，我们得到面积为 1.056。

如果你使用的函数是可积的，这种方法效果完美，但在许多情况下，尤其是现实生活中的问题，情况并非如此，你需要一种不同的方法。

## 梯形积分

一种使用的方法称为“梯形法”，如图 3-2 所示。

![../images/480762_1_En_3_Chapter/480762_1_En_3_Fig2_HTML.png](img/480762_1_En_3_Fig2_HTML.png)

**图 3-2**

将面积分割成梯形

你可能已经注意到，在我们的图表上，感兴趣的区域画了一些额外的线。线 `ag`、`gd`、`db` 和 `ab` 标出了一个梯形，同样地，`bd`、`dp`、`pc` 和 `bc` 也标出了一个梯形。如果我们求出这两个梯形的面积，它应该非常接近我们刚刚用微积分求出的面积。从图表上看，它确实相当接近。

梯形的面积由以下公式给出：

面积 = 0.5 x（平行边之和）x 垂直高度。

在我们的两个梯形中，垂直高度分别是 `ab` 和 `bc`。从图中可以看出，每条边的长度都是 0.6。

1.  我们可以求出每条平行边的长度，因为曲线的公式是 `y = 2x – x²`。我们可以求出点 `g`，因为它与点 `a` (0.4) 具有相同的 x 值。
2.  因此，如果我们将这个值代入公式，我们得到 `2(0.4) – (0.4)²`。计算结果为 0.64。所以这是 `ag` 的长度。
3.  我们可以对点 `d` 和点 `p` 做类似的操作。通过这种方式，我们可以求出 `bd` 和 `cp`。
4.  当我们把 `b` 和 `c` 的 x 值代入曲线方程时，我们得到 1.0 和 0.64。
5.  因此，使用这些值来计算我们的两个梯形 `agdb` 和 `bdpc`，我们得到

    *对于 `agdb`，面积 = 0.5 x (0.64 + 1.0) x 0.6 = 0.492*

    *对于 `bdpc`，面积 = 0.5 x (1.0 + 0.64) x 0.6 = 0.492*

    我们得到相同的值，这表明图形关于直线 `x = 1` 对称。
6.  将这两个面积相加，我们得到两个梯形的总面积为 0.984。这小于我们微积分得出的答案 1.056，但我们预计它会更小，因为从图中可以看出，每个梯形的顶边与曲线之间存在间隙。然而，并非没有补救办法。我们可以通过将面积分割成四个梯形而不是两个来缩小这个间隙。

这在图 3-3 的图表中显示。

![../images/480762_1_En_3_Chapter/480762_1_En_3_Fig3_HTML.png](img/480762_1_En_3_Fig3_HTML.png)

**图 3-3**

将我们的面积分割成更多梯形

在这种情况下，我们的四个梯形是 `agme`、`emhb`、`bhqf` 和 `fqpc`。

在这种情况下，每个梯形的垂直高度是 0.3。

1.  再次使用图形方程 `y = 2x – x²`，我们可以通过代入 `g`、`m`、`h`、`q` 和 `p` 的 x 值（分别为 0.4、0.7、1.0、1.3 和 1.6）来求出它们的 y 值。
2.  因此，每个点对应的 y 值分别为 0.64、0.91、1.0、0.91、0.64。
3.  所以我们的四个梯形的面积是

    *对于 `agme`，面积 = 0.5 x (0.64 + 0.91) x 0.3 = 0.2325*

    *对于 `emhb`，面积 = 0.5 x (0.91 + 1.0) x 0.3 = 0.2865*

    *对于 `bhgf`，面积 = 0.5 x (1.0 + 0.91) x 0.3 = 0.2865*

    *对于 `fqpc`，面积 = 0.5 x (0.91 + 0.64) x 0.3 = 0.2325*
4.  所以四个梯形的总面积是 1.038。

这更接近我们微积分的值 1.056。同样，你可以从图表中看出原因。梯形面积中缺失的空间是曲线下方但每个梯形上方的部分。在第二张图中，这个缺失的空间更小。我们可以继续将每个梯形一分为二，这样我们会越来越接近微积分的答案，但这就是我们的数值计算 C 语言发挥作用的地方。这个例子可以用微积分求解。我们在这里的梯形法中使用它，只是为了看看我们离正确答案有多近。

### 公式的简化

我们可以通过一个公式来简化梯形计算。观察图 3-4 中的图形。

![../images/480762_1_En_3_Chapter/480762_1_En_3_Fig4_HTML.png](img/480762_1_En_3_Fig4_HTML.png)

**图 3-4**

试错改进公式的一般情况

线段 `ab`、`bc`、`cd` 和 `de` 的长度相等。我们始终如此设定。如果我们观察这里四个梯形的面积计算，应该得到如下结果。

1.  面积 = 0.5 x 高度 x (`af`+`bg`) + 0.5 x 高度 x (`bg`+`ch`) + 0.5 x 高度 x (`ch`+`dk`) + 0.5 x 高度 x (`dk`+`em`)
2.  我们可以稍微整理一下，因为每一项都包含 0.5 x 高度（每个梯形的高度相同）。
3.  得到 0.5 x 高度 x ((`af`+`bg`)+(`bg`+`ch`)+(`ch`+`dk`)+(`dk`+`em`))
4.  我们甚至可以合并外层括号内的项，得到

*面积 = 0.5 x 高度 x (`af`+2`bg`+2`ch`+2`dk`+`em`)*

你可以看到，例如，对于前两个梯形，`bg` 被用作第一个梯形的右边和第二个梯形的左边，以此类推，每一对相邻的梯形都是如此。唯一没有乘以 2 的边是第一个梯形的左边和最后一个梯形的右边。我们可以将此推广到任意数量梯形的情况。公式为：

*面积 = 0.5 x 高度 x (第一条边 + 最后一条边 + 2 x 所有其他边)*

如果我们只有少量梯形，并且函数相当简单，那么前面例子中的计算并不算太糟糕。但在实际应用中，函数要复杂得多，为了达到现实世界所需的高精度，我们再次求助于计算机。

以下代码展示了使用梯形法计算图形下方面积的过程。它接受一个包含 x 的幂次（最高到 x 的 6 次方）的公式。与我们之前的程序一样，它会提示用户输入公式。首先，输入一个你已经知道正确答案的函数（可能是我们之前例子中的函数 `y = 2x – x²`，范围在 `x=0.4` 和 `x=1.6` 之间）。

在这种情况下，它会要求你输入所需的条带（梯形）数量，最多为 1000 个。

你可以先尝试一个小数量，然后再尝试一个大数量，看看结果有多接近正确值。

以下是代码。

## 梯形法积分程序说明

```c
/*trapezium - first attempt at trapezium method*/
#define _CRT_SECURE_NO_WARNINGS
#include 
#include 
main()
{
double p6, p5, p4, p3, p2, p1, p0, lower, upper;
double stripwidth, xposn;
double middlevalues, zero, width, area;
double yarr[10002]; /* 用于存储每个梯形边长的数组 */
int i, strips, highpower;
/* 将常量预设为零 */
p6 = 0.0;
p5 = 0.0;
p4 = 0.0;
p3 = 0.0;
p2 = 0.0;
p1 = 0.0;
p0 = 0.0;
/* 输入方程中 x 的最高次幂 */
/* （这样如果你没有更高次幂，就不必输入值） */
printf("enter highest power of x (max 6)");
scanf("%d", &highpower);
/* 为每个次幂输入系数 */
switch (highpower) {
case 6:
printf("enter coefficient of x power 6(-9 to 9)");
scanf("%lf", &p6);
case 5:
printf("enter coefficient of x power 5(-9 to 9)");
scanf("%lf", &p5);
case 4:
printf("enter coefficient of x power 4(-90 to 9)");
scanf("%lf", &p4);
case 3:
printf("enter coefficient of x power 3(-9 to 9)");
scanf("%lf", &p3);
case 2:
printf("enter coefficient of x power 2(-9 to +9)");
scanf("%lf", &p2);
case 1:
printf("enter coefficient of x (-9 to +9)");
scanf("%lf", &p1);
case 0:
printf("enter numeric constant (-999 to +999)");
scanf("%lf", &p0);
default:
printf("default");
}
/* 显示你输入的方程 */
printf("Equation is:- ");
printf("%lf x**6+%lf x**5+%lf x**4+%lf x**3 +%lf x**2 %lf x= %lf\n", p6, p5, p4, p3, p2, p1, p0);
printf("enter lower limit");/* 积分的 x 下限 */
scanf("%lf", &lower);
printf("enter upper limit");/* 积分的 x 上限 */
scanf("%lf", &upper);
printf("enter number of strips (max 1000)");/* 将面积分割成多少个梯形 */
scanf("%d", &strips);
if (strips > 10000)
{
printf("Number of strips exceeds 10000");
return(0);
}
zero = 0;
width = upper - lower;/* 积分上下限之间的总 x 距离 */
stripwidth = width / strips; /* stripwidth 是每个梯形的垂直高度 */
/* yarr[1] 包含梯形面积公式中的第一条边 */
yarr[1] = p6 * pow(lower, 6) + p5 * pow(lower, 5) + p4 * pow(lower, 4) + p3 * pow(lower, 3) + p2 * pow(lower, 2) + (p1*lower) + p0;
/* yarr[strips+1] 包含梯形面积公式中的最后一条边 */
yarr[strips + 1] = p6 * pow(upper, 6) + p5 * pow(upper, 5) + p4 * pow(upper, 4) + (p3*pow(upper, 3)) + (p2*pow(upper, 2)) + (p1*upper) + p0;
middlevalues = zero;
/* for 循环遍历 yarr，将公式中所有梯形的边长值相加 */
for (i = 1;i < strips;i++)
{
xposn = lower + (i*stripwidth);
yarr[i + 1] = (p6*pow(xposn, 6) + p5 * pow(xposn, 5) + p4 * pow(xposn, 4) + p3 * pow(xposn, 3)) + (p2*pow(xposn, 2)) + (p1*xposn) + p0;
middlevalues = middlevalues + yarr[i + 1];
}
/* 现在收集第一条边、最后一条边以及 2 倍的中间边，并乘以 0.5 倍的 stripwidth（如公式所示） */
area = 0.5*stripwidth*(yarr[1] + 2 * middlevalues + yarr[strips + 1]);
/* 现在我们得到了面积 */
printf("Area is %lf\n", area);
}
```

用户输入其图形的方程。这里，6 被视为可输入的最高次幂，但你可以将其更改为你想要的任何次幂。数组 `yarr` 包含公式的主要数据。`yarr[1]` 包含第一个梯形左边的长度，`yarr[strips+1]` 包含最后一个梯形右边的长度。所有其他边都乘以 2。这些被称为 `middlevalues`。`for` 循环通过获取曲线与 x 轴交点的 x 坐标，并将其代入曲线公式，来计算每条边的长度。迭代次数由用户指定。这个数字越大，意味着你在循环中使用的梯形数量越多。正如我们之前所见，更多的梯形意味着我们更接近实际曲线，因此也更接近面积的实际值。

如果你使用我们之前微积分例子中的函数 y = 2x – x²（x 在 0.4 和 1.6 之间）来尝试这个程序，你可以看到结果有多接近正确答案。

### 负幂

在程序中添加输入函数 x 的负幂次项的功能相当简单，例如，如果你想积分 2/x⁴。这可以通过调用带有负数的幂函数（`pow`）来实现。因此，2/x⁴ 等同于 2x^(–4)，所以你的代码对于每个 x 值应为 `2*pow(x,-4)`。以下代码演示了这一点。如果你尝试输入函数 y = 2/x⁴，x 的上下限为 1 和 2，你应该得到答案 0.583。

```c
/*trapezium -  trapezium method using inverse functions */
#define _CRT_SECURE_NO_WARNINGS
#include 
#include 
main()
{
double p6, p5, p4, p3, p2, p1, p0, lower, upper;
double stripwidth, xposn;
double middlevalues, zero, width, area;
double yarr[10002]; /* Array to store lengths of sides of each trapezium */
int i, strips, highpower;
/* Preset constant values to zzero */
p6 = 0.0;
p5 = 0.0;
p4 = 0.0;
p3 = 0.0;
p2 = 0.0;
p1 = 0.0;
p0 = 0.0;
/* Enter the highest inverse power of x in your equation */
/* (so that you don't have to enter values if you don't have higher powers) */
printf("enter highest inverse power of x (max 6)");
scanf("%d", &highpower);
/* Enter the coefficient for each of your powers */
switch (highpower) {
case 6:
printf("enter coefficient of inverse x power 6(-9 to 9)");
scanf("%lf", &p6);
case 5:
printf("enter coefficient of inverse x power 5(-9 to 9)");
scanf("%lf", &p5);
case 4:
printf("enter coefficient of inverse x power 4(-90 to 9)");
scanf("%lf", &p4);
case 3:
printf("enter coefficient of inverse x power 3(-9 to 9)");
scanf("%lf", &p3);
case 2:
printf("enter coefficient of inverse x power 2(-9 to +9)");
scanf("%lf", &p2);
case 1:
printf("enter coefficient of inverse x (-9 to +9)");
scanf("%lf", &p1);
case 0:
printf("enter numeric constant (-999 to +999)");
scanf("%lf", &p0);
default:
printf("default");
}
/* Display the equation you have entered */
printf("Equation is:- ");
printf("%lf x**-6+%lf x**-5+%lf x**-4+%lf x**-3 +%lf x**-2 %lf x**-1= %lf\n", p6, p5, p4, p3, p2, p1, p0);
printf("enter lower limit");/* the lower x value for your integration */
scanf("%lf", &lower);
printf("enter upper limit");/* the upper x value for your integration */
scanf("%lf", &upper);
printf("enter number of strips (max 1000)");/* how many trapezia are you splitting your area into */
scanf("%d", &strips);
if (strips > 10000)
{
printf("Number of strips exceeds 10000");
return(0);
}
zero = 0;
width = upper - lower;/* overall x-distance between limits of our integration */
stripwidth = width / strips; /* stripwidth is perpendicular height of each trapezium */
/* yarr[1] contains the First side from our trapezium area formula */
yarr[1] = p6 * pow(lower, -6) + p5 * pow(lower, -5) + p4 * pow(lower, -4) + p3 * pow(lower, -3) + p2 * pow(lower, -2) + p1 * pow(lower, -1) + p0;
/* yarr[strips+1] contains the Last side from our trapezium area formula */
yarr[strips + 1] = p6 * pow(upper, -6) + p5 * pow(upper, -5) + p4 * pow(upper, -4) + (p3*pow(upper, -3)) + (p2*pow(upper, -2)) + p1 * pow(upper, -1) + p0;
middlevalues = zero;
/* forloop loops round yarr to add all the values of the sides of the trapezia in the formula */
for (i = 1;i < strips;i++)
{
xposn = lower + (i*stripwidth);
yarr[i + 1] = p6 * pow(xposn, -6) + p5 * pow(xposn, -5) + p4 * pow(xposn, -4) + (p3*pow(xposn, -3)) + (p2*pow(xposn, -2)) + p1 * pow(xposn, -1) + p0;
middlevalues = middlevalues + yarr[i + 1];
}
area = 0.5*stripwidth*(yarr[1] + 2 * middlevalues + yarr[strips + 1]);
printf("Area is %lf\n", area);
}
```

这段代码与之前的代码几乎相同，只是它要求输入并使用 x 的负幂。

### 组合幂

当然，你可以将两者结合起来，例如，如果你想求曲线 `y = 3x² – 1/x³` 下的面积。

代码只是前两个程序的混合。这里，为了清晰起见，我们将 x 的正幂和负幂的最高次幂都限制为 4。

代码如下。如果你尝试在 `x=1` 和 `x=2` 之间计算上述函数，你应该得到大约 6.375 的答案。

```c
/*trapezium -  trapezium method using a mix of direct and inverse functions */
#define _CRT_SECURE_NO_WARNINGS
#include 
#include 
main()
{
double p6, p5, p4, p3, p2, p1, p0, lower, upper;
double ip6, ip5, ip4, ip3, ip2, ip1, ip0;
double stripwidth, xposn;
double middlevalues, zero, width, area;
double yarr[10002]; /* Array to store lengths of sides of each trapezium */
int i, strips, highpower;
/* Preset constant values to zzero */
p6 = 0.0;
p5 = 0.0;
p4 = 0.0;
p3 = 0.0;
p2 = 0.0;
p1 = 0.0;
p0 = 0.0;
ip6 = 0.0;
ip5 = 0.0;
ip4 = 0.0;
ip3 = 0.0;
ip2 = 0.0;
ip1 = 0.0;
ip0 = 0.0;
/* Enter the highest inverse power of x in your equation */
/* (so that you don't have to enter values if you don't have higher powers) */
printf("enter highest inverse power of x (max 4)");
scanf("%d", &highpower);
/* Enter the coefficient for each of your powers */
switch (highpower) {
case 4:
printf("enter coefficient of inverse x power 4(-90 to 9)");
scanf("%lf", &ip4);
case 3:
printf("enter coefficient of inverse x power 3(-9 to 9)");
scanf("%lf", &ip3);
case 2:
printf("enter coefficient of inverse x power 2(-9 to +9)");
scanf("%lf", &ip2);
case 1:
printf("enter coefficient of inverse x (-9 to +9)");
scanf("%lf", &ip1);
case 0:
printf("enter numeric constant (-999 to +999)");
scanf("%lf", &ip0);
default:
printf("default");
}
/* Enter the highest power of x in your equation */
/* (so that you don't have to enter values if you don't have higher powers) */
printf("enter highest power of x (max 4)");
scanf("%d", &highpower);
/* Enter the coefficient for each of your powers */
switch (highpower) {
case 4:
printf("enter coefficient of x power 4(-90 to 9)");
scanf("%lf", &p4);
case 3:
printf("enter coefficient of x power 3(-9 to 9)");
scanf("%lf", &p3);
case 2:
printf("enter coefficient of x power 2(-9 to +9)");
scanf("%lf", &p2);
case 1:
printf("enter coefficient of x (-9 to +9)");
scanf("%lf", &p1);
case 0:
printf("enter numeric constant (-999 to +999)");
scanf("%lf", &p0);
default:
printf("default");
}
/* Display the equation you have entered */
printf("Equation is:- ");
printf("%lf x**-4+%lf x**-3 +%lf x**-2 %lf x**-1= %lf\n", p4, p3, p2, p1, p0);
printf("%lf x**-4+%lf x**-3 +%lf x**-2 %lf x**-1= %lf\n", ip4, ip3, ip2, ip1, ip0);
printf("enter lower limit");/* the lower x value for your integration */
scanf("%lf", &lower);
printf("enter upper limit");/* the upper x value for your integration */
scanf("%lf", &upper);
printf("enter number of strips (max 1000)");/* how many trapezia are you splitting your area into */
scanf("%d", &strips);
if (strips > 10000)
{
printf("Number of strips exceeds 10000");
return(0);
}
zero = 0;
width = upper - lower;/* overall x-distance between limits of our integration */
stripwidth = width / strips; /* stripwidth is perpendicular height of each trapezium */
/* yarr[1] contains the First side from our trapezium area formula */
yarr[1] = p4 * pow(lower, 4) + p3 * pow(lower, 3) + p2 * pow(lower, 2) + p1 * pow(lower, 1) + p0 + ip4 * pow(lower, -4) + ip3 * pow(lower, -3) + ip2 * pow(lower, -2) + ip1 * pow(lower, -1);
/* yarr[strips+1] contains the Last side from our trapezium area formula */
yarr[strips + 1] = p4 * pow(upper, 4) + (p3*pow(upper, 3)) + (p2*pow(upper, 2)) + p1 * pow(upper, 1) + p0 + p4 * pow(upper, -4) + (p3*pow(upper, -3)) + (p2*pow(upper, -2)) + p1 * pow(upper, -1);
middlevalues = zero;
/* forloop loops round yarr to add all the values of the sides of the trapezia in the formula */
for (i = 1;i < strips;i++)
{
xposn = lower + (i*stripwidth);
yarr[i + 1] = p4 * pow(xposn, 4) + (p3*pow(xposn, 3)) + (p2*pow(xposn, 2)) + p1 * pow(xposn, 1) + p0 + ip4 * pow(xposn, -4) + (ip3*pow(xposn, -3)) + (ip2*pow(xposn, -2)) + ip1 * pow(xposn, -1);
middlevalues = middlevalues + yarr[i + 1];
}
area = 0.5*stripwidth*(yarr[1] + 2 * middlevalues + yarr[strips + 1]);
printf("Area is %lf\n", area);
}
```

图 3-5 中的流程图展示了该程序的整体逻辑，该程序能够读取所有讨论过的数据类型——x 的幂、x 的负幂以及指数函数。

![../images/480762_1_En_3_Chapter/480762_1_En_3_Fig5_HTML.png](img/480762_1_En_3_Fig5_HTML.png)

图 3-5 通用方法的逻辑流程图

### 负面积的问题

在使用积分（无论是微积分还是我们的数值方法）求面积时，我们可能会遇到负面积的问题。请看图 3-6 中的图形。

![../images/480762_1_En_3_Chapter/480762_1_En_3_Fig6_HTML.png](img/480762_1_En_3_Fig6_HTML.png)

图 3-6 正弦曲线

这是从 0 到 360 度的正弦函数。我们可以像之前一样，使用梯形法求出曲线与 x 轴之间的面积。你应该能够自己编写这段代码，但为了完整起见，它已包含在下面的代码中。

```c
/*trapezium - 梯形法，展示负面积问题 */
#define _CRT_SECURE_NO_WARNINGS
#include 
#include 
main()
{
double lowerx, upperx;
double PI;
double stripwidth, xposn;
double middlevalues, zero, width, area;
double yarr[10002];
int i, strips;
double lowangle, uppangle, lowradianno, uppradianno;
/* 预设常量值 */
PI = 3.141592654;
zero = 0;
printf("请输入下角度（度）：\n ");
scanf("%lf", &lowangle);
printf("您输入的是 %f\n", lowangle);
lowradianno = lowangle * (2 * PI / 360);
printf("请输入上角度（度）：\n ");
scanf("%lf", &uppangle);
printf("您输入的是 %lf\n", uppangle);
uppradianno = uppangle * (2 * PI / 360);
printf("请输入条带数量");
scanf("%d", &strips);
if (strips > 10000)
{
printf("条带数量超过 10000");
return(0);
}
width = uppradianno - lowradianno;
stripwidth = width / strips;
lowerx = sin(lowradianno);
yarr[1] = lowerx;
upperx = sin(uppradianno);
yarr[strips + 1] = upperx;
middlevalues = zero;
for (i = 1;i < strips;i++)
{
xposn = sin(lowradianno + (i*stripwidth));
yarr[i + 1] = xposn;
middlevalues = middlevalues + yarr[i + 1];
}
area = 0.5*stripwidth*(yarr[1] + 2 * middlevalues + yarr[strips + 1]);
printf("面积为 %lf\n", area);
}
```

如果你运行这段代码，并输入 0 到 180 度之间的 x 值，你应该会得到大约 +2.0 的面积。如果你重新运行程序，但使用 180 到 360 度之间的 x 值，你的答案将大约是 –2.0。因此，如果你将两者结合起来，并对 0 到 360 度进行积分，你会得到零作为答案。你需要意识到这一点。如果你想要的是实际的物理面积，你必须像我们上面所做的那样，分别对这两个区域进行积分，但对于第二个区域，取 +2.0 而不是 –2.0。但要小心。请看图 3-7 中的图形。

![../images/480762_1_En_3_Chapter/480762_1_En_3_Fig7_HTML.png](img/480762_1_En_3_Fig7_HTML.png)

图 3-7 正弦曲线应用

这基本上就是我们刚刚积分过的同一个图形。在这个例子中，我们有一个现实生活中的场景：一家公司两年来的账目。如你所见，第一年公司盈利，但第二年亏损。从面积可以看出，第二年的亏损与第一年的利润相同。因此，在这两年里，利润为零。所以，在这种情况下，将负面积保留为负数是正确的做法。

## 辛普森法则积分

一种与梯形积分法密切相关的积分方法是辛普森法则。在这里，我们不是将曲线下方的区域分割成梯形，而是将其分割成顶部接近抛物线形状的区块。每个区块的底边和侧边与梯形法相同。图 3-8 说明了这一点。

![../images/480762_1_En_3_Chapter/480762_1_En_3_Fig8_HTML.png](img/480762_1_En_3_Fig8_HTML.png)

图 3-8 用于积分的辛普森法则

因此，这种方法与梯形法之间唯一的区别在于每个区段的顶部。一个限制是，你必须将你的区域分割成偶数个区段。这里我们将区域分成了六个区段。每个区段具有相同的底边长度。这里每个底边长度为 (1.9–0.1)/6 个单位，即 0.3 个单位长度。每个区段的侧边（或“纵坐标”）标记为 `y0`, `y1`, `y2`, `y3`, `y4`, `y5`, `y6`。

我们用来求面积的公式是

`面积 = (底边宽度/3) * (第一个纵坐标 + 最后一个纵坐标 + 4*奇数编号的纵坐标 + 2*偶数编号的纵坐标)`

同样，与梯形法一样，当函数无法积分时，辛普森法则比微积分具有巨大优势。在我们的程序中，我们只需应用上述公式。

*再次注意，你必须将你的区域分割成偶数个部分（在我们之前的例子中是 6 个）。*

为了使我们的程序更简单一些，我们将直接编写我们想要积分的函数，而不是要求用户输入函数的每个元素。我们可以限制用户将区域分割成的条带数量。这受到我们在程序中为存储公式数据而定义的数组大小的限制。我们还可以确保用户输入偶数个条带。你可以在代码中检查这一点。尝试找出如何做到这一点，并在数据不是偶数时拒绝它。

注意正确识别奇数和偶数编号的纵坐标。在我们的图中，`y0` 是第一个，`y6` 是最后一个，奇数编号的显然是 `y1`、`y3` 和 `y5`，偶数编号的是 `y2` 和 `y4`。你需要这样做，因为如果你注意到公式中，奇数纵坐标乘以 4，偶数纵坐标乘以 2。想出一种方法在你的程序中实现这一点。下面程序中实现的方式是一种方法。你可能会想到更好的方法。

第一个使用辛普森法则的程序如下所示。它求的是曲线 `y = sqrt(4 + x²)` 在 x 值 0 到 2 之间的下方区域面积。函数 `y = sqrt(4 + x²)` 被编码到程序中。

```c
/*simpsons - 对 sqrt(4+x²) 进行积分*/
#define _CRT_SECURE_NO_WARNINGS
#include 
#include 
main()
{
double lower, upper;
double stripwidth, xposn;
double mideven, midodd, width, area;
double yarr[10002];
int i, strips;
/* 提示并读取上下限和条带数量 */
printf("请输入下限");
scanf("%lf", &lower);
printf("请输入上限");
scanf("%lf", &upper);
printf("请输入条带数量");
scanf("%d", &strips);
if (strips > 10000)
{
printf("条带数量超过 10000");
return(0);
}
width = upper - lower;
stripwidth = width / strips;
yarr[0] = sqrt(4 + pow(lower, 2));    /* 第一个纵坐标 */
yarr[strips] = sqrt(4 + pow(upper, 2));    /* 最后一个纵坐标 */
mideven = 0;
midodd = 0;
/* 处理奇数编号的条带 */
for (i = 1;i < strips;i++)
{
xposn = lower + (i*stripwidth);
yarr[i] = sqrt(4 + pow(xposn, 2));
midodd = midodd + yarr[i];
i++;
}
/* 处理偶数编号的条带 */
for (i = 2;i < strips;i++)
{
xposn = lower + (i*stripwidth);
yarr[i] = sqrt(4 + pow(xposn, 2));
mideven = mideven + yarr[i];
i++;
}
/* 应用辛普森公式 */
area = (0.3333)*stripwidth*((yarr[0] + yarr[strips]) + 4 * midodd + 2 * mideven);
printf("面积为 %lf\n", area);
}
```

如果你复制、编译并运行此程序，输入下 `x` 值为 `0`，上 `x` 值为 `2`，条带数量为 `6`，你应该会得到答案 `4.590706`。

### 练习题

使用你的`梯形法程序`（或一个结合了不同可接受 `x` 函数的程序），求下列曲线在给定区间内与 `x` 轴所围成的面积。

1.  `y = 2x⁶ – x⁷` (`x=1` 到 `x=2`)
2.  `y = e^x` (`x=1` 到 `x=2`)
3.  `y = 2 + 2x – e^x` (`x=0` 到 `x=1`)
4.  `y = 2/x⁴` (`x=1` 到 `x=2`)
5.  `y = 2 – 1/x²` (`x=2` 到 `x=3`)
6.  `y = 3x² – 1/x³` (`x=1` 到 `x=2`)
7.  `y = e^(sin x)` (`x=0` 到 `x=PI/4`)
8.  `y = exp(x³ + 2x²)` (`x=0.2` 到 `x=0.6`)
9.  `y = e^x / (1 + e^x)` (`x=1` 到 `x=2`)
10. `y = ln(1 + x³)` (`x=1` 到 `x=2`)
11. `y = sin(e^x)` (`x=0` 到 `x=1`)
12. `y = sinh(x)` (`x=0` 到 `x=1`)
13. `y = cosh(x)` (`x=0` 到 `x=1`)
14. `y = tanh(x)` (`x=0` 到 `x=1`)

使用你修改了相关函数的`辛普森法则程序`，求下列曲线在给定区间内与 `x` 轴所围成的面积。

1.  `y = ln (x)` (`x=1` 到 `x=4`)
2.  `y = exp (–x²)` (`x=0` 到 `x=2`)
3.  `y = 1 / (1+x⁴)` (`x=1` 到 `x=2`)
4.  `y = exp (x³ + 2x²)` (`x=–1` 到 `x=0`)
5.  `y = ln (1 + x³)` (`x=1` 到 `x=2`)
6.  `y = sin (exp(x))` (`x=–1` 到 `x=1`)