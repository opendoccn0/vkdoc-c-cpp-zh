# 4. 蒙特卡洛积分

本章将向你展示另一种求曲线下面积的方法，适用于那些无法通过常规微积分积分求解的曲线。随后，我们可以将此方法扩展到求体积，甚至更高维度。虽然这听起来可能有些令人生畏，但该方法与你可能已经见过的某些技巧类似。

## 求不规则形状的面积

你可能在学校的数学课或杂志的谜题中见过这样的例子：通过数点来求一个不规则形状的面积（如图 4-1 所示）。

![蒙特卡洛方法](../images/480762_1_En_4_Chapter/480762_1_En_4_Fig1_HTML.jpg)

图 4-1 蒙特卡洛方法

在图 4-1 中，我们想要求矩形内那个形状的面积。如果我们知道矩形的长和宽分别是 7 和 6 个单位长度，那么我们可以计算出矩形的面积是 `7 X 6 = 42` 个平方单位。然后，我们可以数出矩形内包含的点数。

如果点数是 956，那么我们可以说 956 个点占据了 42 个平方单位。这些点在矩形内是均匀分布的。为了估算矩形内我们感兴趣的那个形状的面积，我们可以数出该形状内部的点数。

然后我们可以说，形状内的点数除以矩形内的总点数所得的分数，必须等于形状的面积除以矩形的面积所得的分数。如果我们数出形状内的点数为 379，那么可以得到：

`379 / 956 = (形状的面积) / 42`

或者

`形状的面积 = (42 x 379) / 956`

或者

`形状的面积 = 16.65` 平方单位

如果覆盖纸张的点更多，那么使用这种方法估算的面积会更精确。

## 图形的蒙特卡洛面积

我们可以利用这个想法来估算曲线下的面积。与梯形积分法一样，当我们需要求一个无法用微积分积分的函数曲线下的面积时，这种方法就变得非常有用。

在图 4-2 中，我们关注的是曲线 `y = x²` 下方的面积。这个函数可以用微积分积分，但它是一个展示此技术如何运作的简单例子。

![y=x² 与 x 轴之间的面积](../images/480762_1_En_4_Chapter/480762_1_En_4_Fig2_HTML.png)

图 4-2 y=x² 与 x 轴之间的面积

我们想要求曲线在 `x = 1` 和 `x = 3` 之间与 `x` 轴所围成的面积。

我们创建一个类似于之前例子的情景，即在一个布满点的矩形内有一个形状。

图 4-3 显示，我们在待求面积的区域周围创建了一个矩形 `abcd`。

线段 `bc` 从 `x` 轴上的点 `x = 1` 处垂直上升到图形，线段 `ad` 从点 `x = 3` 处垂直上升。

![蒙特卡洛示意图](../images/480762_1_En_4_Chapter/480762_1_En_4_Fig3_HTML.png)

图 4-3 蒙特卡洛示意图

现在我们可以求出这个矩形的面积。我们知道它的宽度必须是 `3 – 1 = 2` 个单位。我们可以求出 `ad` 的长度，因为 `ad` 在 `x = 3` 处与图形相交。所以，如果我们把 `x = 3` 代入公式 `y = x²`，得到 `y = 3² = 9`，因此 `ad` 的长度必须是 9。由于 `abcd` 是一个矩形，那么我们现在知道它的面积必须是 `长 x 宽 = 9 x 2 = 18` 个平方单位。

现在，我们有了一个包含在矩形内的、想要求面积的形状。这很接近我们那个布满点的矩形的例子。但是点在哪里呢？而且，手动数点会有点烦人（并且容易出错）。

这就是蒙特卡洛方法的用武之地。蒙特卡洛技术广泛应用于数学、科学和技术的许多领域。基本上，它们都依赖于计算机生成随机数的能力。如果你有一个科学计算器，你可以使用它的随机数键（通常是 `RAN` 或 `RAN#` 或类似键）来获取 0 到 1 之间的随机数。

在我们之前的矩形中，我们将使用随机数生成器在矩形内随机选择坐标。我们想要生成一个介于 `x = 1` 和 `x = 3` 之间的随机 `x` 坐标。由于我们的 `C` 语言随机数生成器通常生成 0 到 1 之间的数，我们必须使用一个公式将其转换为 1 到 3 之间的数。公式是

`xvalue = xlower + xrange*(rand)`

其中

`xvalue` 是我们想要生成的 `x` 坐标

`xlower` 是我们想要的范围的下限值（此处为 1）

`xrange` 是 `x` 的取值范围（此处为 3–1=2）

而 `rand` 是由 `C` 命令 `rand()` 生成的随机数，介于 0 和 1 之间。

我们使用类似的公式来生成介于 0 和 9 之间的随机 `y` 坐标。

`yvalue = ylower + yrange*(rand)`

其中

`yvalue` 是我们想要生成的 `y` 坐标

`ylower` 是我们想要的范围的下限值（此处为 0）

`yrange` 是 `y` 的取值范围（此处为 9–0=9）

而 `rand` 是由 `C` 命令 `rand()` 生成的随机数，介于 0 和 1 之间。

因此，使用这些公式，我们生成介于 1 和 3 之间的随机 `x` 坐标，以及介于 0 和 9 之间的随机 `y` 坐标。

当我们生成这两个坐标时，我们将已生成的点数计数加 1。然后，我们测试这些值，看它们是否位于曲线下方。如果我们把生成的 `x` 值代入公式 `y = x²`，我们可以测试对应的 `y` 值是否大于我们生成的 `y` 值。如果是，那么我们知道这个点位于曲线下方，因此我们可以将曲线下方的点数计数加 1。如果不是，那么我们就继续处理下一个生成的点。

因此，我们生成的所有点实际上等同于我们最初例子中的点。之前我们数的是形状内部的点，而现在我们数的是我们生成的、位于曲线下方的坐标点。

![通用方法的逻辑流程图](../images/480762_1_En_4_Chapter/480762_1_En_4_Fig4_HTML.png)

图 4-4 通用方法的逻辑流程图

在图 4-4 中，流程图展示了该方法的逻辑。当程序完成点的生成后，你将得到两个计数。一个是生成点的总数（等同于我们最初示例中矩形上的总点数），另一个是曲线下方的点数（等同于我们原始形状中的点数）。我们可以使用与最初计算类似的公式：

`目标面积 / 矩形面积 = 曲线下方点数 / 矩形内总点数`

即 `面积 = 18 * (曲线下方点数 / 矩形内总点数)`。

以下是用于计算曲线 `y=x²` 与 `x` 轴之间在 `x=1` 到 `x=3` 区间内面积的 `C` 语言代码。

```c
/* Montecarlo */
/* integration using monte carlo */
/* by counting relative areas */
/* integrates y=x² to your specified limits */
#define _CRT_SECURE_NO_WARNINGS
#include <stdio.h>
#include <stdlib.h>
#include <math.h>
main()
{
double x, y;
double yupper, ylower, xupper, xlower;
double montearea, area;
double totalexparea, totalarea;
int j;
int iterations;
printf("enter lower limit\n");
scanf("%lf", &xlower);
printf("enter upper limit\n");
scanf("%lf", &xupper);
printf("xlower %lf xupper %lf\n", xlower, xupper);
yupper = pow(xupper, 2);
ylower = pow(xlower, 2);
printf("ylower %lf yupper %lf\n", ylower, yupper);
area = yupper * (xupper - xlower);
printf("outer area is %lf\n", area);
printf("enter iterations \n");
scanf("%d", &iterations);
totalarea = 0;
totalexparea = 0;
for (j = 1;j <= iterations;j++)
{
x = xlower + (xupper - xlower) * ((double)rand() / RAND_MAX);
y = ylower + (yupper - ylower) * ((double)rand() / RAND_MAX);
if (y <= yupper && x >= xlower)
{
totalarea = totalarea + 1;/* add 1 to count of points within whole area */
/* test if this y value is below the curve */
if (y <= pow(x, 2))
{
totalexparea = totalexparea + 1;/* add 1 to count of points below the curve */
}
}
}
if (totalarea != 0)
{
montearea = area * (totalexparea / totalarea);/* calculate the area below the curve */
}
printf("monte area is %lf\n", montearea);
}
```

# 蒙特卡洛方法示例

如果你复制这段代码并编译运行，设置 `x` 的下限为 1，上限为 3，你应该会得到一个介于 8.6 和 8.7 之间的值。使用微积分计算得到的值是 8.6667。

在程序中，我们使用了一种技术：调用随机函数 `rand%1000`，该函数生成最大为 1000 的数字。然后我们将该数字除以 1000，得到最大为 1 的值。这仅仅是为了让我们的数字更精确。

以下是使用微积分得到的值。

![$$ {\displaystyle \begin{array}{l}\underset{1}{\overset{3}{\int }}{x}²\kern0.125em dx\\ {}={\left[{\mathrm{x}}³/3\right]}_1³\\ {}=9-1/3=8.667\end{array}} $$](images/480762_1_En_4_Chapter/480762_1_En_4_Chapter_TeX_Equa.png)

当你运行上述程序时，你应该会得到一个接近该值的数值（可能是 8.682）。

### 圆的面积

我们的下一个程序是求四分之一圆的面积。该圆的圆心位于原点，半径为 2 个单位。我们将求第一象限内的面积，即图 4-5 中右上角的四分之一圆。

![图 4-5 x² + y² = 4 的图形](img/480762_1_En_4_Fig5_HTML.jpg)

此代码与我们之前求 y=x² 下方面积的代码类似。这里我们希望所有的 x 点和 y 点都在 0 到 2 之间，但 `x² + y²` 的值必须小于圆的半径。代码如下所示。

```c
/* Montecarlo2 */
/* integration using monte carlo */
/* by counting relative areas */
/* integrates x² + y² = 4 in the first quadrant */
#define _CRT_SECURE_NO_WARNINGS
#include 
#include 
#include 
main()
{
double x, y;
double yupper, ylower, xupper, xlower;
double  montearea, area;
double totalexparea, totalarea;
int j;
int iterations;
printf("enter lower limit\n");
scanf("%lf", &xlower);
printf("enter upper limit\n");
scanf("%lf", &xupper);
printf("xlower %lf xupper %lf\n", xlower, xupper);
yupper = 2;/* fixed at 2 -see graph of function */
ylower = pow(xlower, 2);
printf("ylower %lf yupper %lf\n", ylower, yupper);
area = yupper * (xupper - xlower);
printf("area is %lf\n", area);
printf("enter iterations up to 1000000\n");
scanf("%d", &iterations);
totalarea = 0;
totalexparea = 0;
for (j = 1;j <= iterations;j++)
{
x = ((double)rand() / (RAND_MAX))*(xupper - xlower) + xlower;
y = ((double)rand() / (RAND_MAX))*(yupper - ylower) + ylower;
if (y <= yupper && y >= ylower && x <= xupper && x >= xlower)
{
totalarea = totalarea + 1;/* add 1 to count of points within whole area */
/* test if these coordinates are within the curve */
if (pow(x, 2) + pow(y, 2) < 4)
{
totalexparea = totalexparea + 1;/* add 1 to count of points below the curve */
}
}
}
if (totalarea != 0)
{
montearea = area * (totalexparea / totalarea);/* calculate the area below the curve */
}
printf("monte area is %lf\n", montearea);
}
```

如果你创建此程序并运行，设置 `x` 和 `y` 的值在 0 到 2 之间，你应该会得到一个大约 3.1645 的值。这应该是半径为 2 个单位的四分之一圆的面积。如果你使用半径为 2 的圆面积公式，然后取其四分之一，你将得到 3.1416。

我们可以求出位于第一象限（图形的右上四分之一部分）的整个圆的面积。

图 4-6 展示了一个半径为 2 个单位、圆心位于坐标 (2,2) 的圆的图形。

![图 4-6 (x–2)² + (y–2)² = 4 的图形](img/480762_1_En_4_Fig6_HTML.jpg)

圆心在 `(2,2)`、半径为 2 个单位的圆的方程是 `(x–2)² + (y–2)² = 4`。我们可以在圆周围画一个边长为 4 个单位的正方形。这就是包围我们需要求面积的形状的矩形。我们生成 `x` 值在 0 到 4 之间、`y` 值在 0 到 4 之间的点。我们记录生成的所有坐标的数量，并单独记录那些被圆包围的坐标的数量。如果我们的坐标 `(x,y)` 满足 `(x–2)² + (y–2)²` 的值小于 4，我们就将第二个计数加一。

代码如下所示。

```c
/* 蒙特卡洛圆（第一象限内的完整圆）*/
/* 使用蒙特卡洛方法计算体积 */
/* 通过计数相对体积 */
/* 对 (x-2)² + (y-2)² = 2² 在指定范围内积分（半径固定为 2，圆心在(2,2)） */
#define _CRT_SECURE_NO_WARNINGS
#include 
#include 
#include 
main()
{
double x, y;
double yupper, ylower, xupper, xlower;
double  montearea, area;
double totalexparea, totalarea;
int j;
int iterations;
printf("请输入 x 下限\n");
scanf("%lf", &xlower);
printf("请输入 x 上限\n");
scanf("%lf", &xupper);
printf("x 下限 %lf x 上限 %lf\n", xlower, xupper);
printf("请输入 y 下限\n");
scanf("%lf", &ylower);
printf("请输入 y 上限\n");
scanf("%lf", &yupper);
printf("y 下限 %lf y 上限 %lf\n", ylower, yupper);
area = (xupper - xlower)*(yupper - ylower);
printf("总面积为 %lf\n", area);
printf("请输入迭代次数\n");
scanf("%d", &iterations);
totalarea = 0;
totalexparea = 0;
for (j = 1;j <= iterations;j++)
{
x = ((double)rand() / (RAND_MAX))*(xupper - xlower) + xlower;
y = ((double)rand() / (RAND_MAX))*(yupper - ylower) + ylower;
if (x >= xlower && y >= ylower)
{
totalarea = totalarea + 1; /* 包含总点数 */
if ((pow((y - 2), 2) + pow((x - 2), 2)) < 4)
{
totalexparea = totalexparea + 1;/* 包含目标区域内的点数 */
}
}
}
if (totalarea != 0)
{
montearea = area * (totalexparea / totalarea);/* 蒙特卡洛面积是外部面积的比例 */
}
printf("蒙特卡洛面积为 %lf\n", montearea);
}
```

运行此程序，你应该得到约 12.6178 的面积。你可以用计算器验证一下，看看程序的精确度如何。

如果你认为蒙特卡洛方法不如常规数学方法精确，那你是对的。但是……蒙特卡洛方法的一大优势在于处理高维问题时。我们将把第一象限内圆面积的计算扩展到球体体积的计算。由于现在是三维空间，我们找的不再是四分之一。我们可以将二维图形分成四个部分（或象限），但对于三维图形，我们将其分成八个部分。

### 高维图形

从二维程序扩展到三维程序相当直接。我们只需对 z 坐标执行与二维中对 x 和 y 坐标相同的操作。

## 蒙特卡洛方法计算体积

当我们生成 3 个点 `(x,y,z)` 后，检查它们是否在球体内。本例中，球体的半径与圆心在原点的圆相同，即 2 个单位。因此，我们在程序中检查 `x² + y² + z² < 4`。

代码如下。

```c
/* 蒙特卡洛球体 */
/* 使用蒙特卡洛方法计算体积 */
/* 通过计数相对体积 */
/* 对 x² + y² + z² = 2² 在指定范围内积分（半径固定为 2） */
#define _CRT_SECURE_NO_WARNINGS
#include 
#include 
#include 
main()
{
double x, y, z;
double zupper, zlower, yupper, ylower, xupper, xlower;
double  montevol,volume;
double totalexpvol, totalvol;
int j;
int iterations;
printf("请输入 x 下限\n");
scanf("%lf", &xlower);
printf("请输入 x 上限\n");
scanf("%lf", &xupper);
printf("x 下限 %lf x 上限 %lf\n", xlower, xupper);
printf("请输入 y 下限\n");
scanf("%lf", &ylower);
printf("请输入 y 上限\n");
scanf("%lf", &yupper);
printf("y 下限 %lf y 上限 %lf\n", ylower, yupper);
printf("请输入 z 下限\n");
scanf("%lf", &zlower);
printf("请输入 z 上限\n");
scanf("%lf", &zupper);
printf("z 下限 %lf z 上限 %lf\n", zlower, zupper);
volume = (xupper - xlower)*(yupper - ylower)*(zupper - zlower);
printf("体积为 %lf\n", volume);
printf("请输入迭代次数（最多 1000000）\n");
scanf("%d", &iterations);
totalvol = 0;
totalexpvol = 0;
for (j = 1;j <= iterations;j++)
{
x = ((double)rand() / (RAND_MAX))*(xupper - xlower) + xlower;
y = ((double)rand() / (RAND_MAX))*(yupper - ylower) + ylower;
z = ((double)rand() / (RAND_MAX))*(zupper - zlower) + zlower;
if (x >= xlower && z >= zlower && y >= ylower)
{
totalvol = totalvol + 1; /* 包含总点数 */
if ((pow(y, 2) + pow(x, 2) + pow(z, 2)) < 4)
{
totalexpvol = totalexpvol + 1;/* 包含目标体积内的点数 */
}
}
}
if (totalvol != 0)
{
montevol = volume * (totalexpvol / totalvol);/* 蒙特卡洛体积是立方体体积的比例 */
}
printf("蒙特卡洛体积为 %lf\n", montevol);
}
```

对于半径为 2 个单位的圆，使用体积公式 V

![$$ V=\frac{4}{3}\kern0.125em \pi {r}³ $$](img/480762_1_En_4_Chapter_TeX_Equb.png)

整个球体的值为 33.5103，但我们只需要八分之一，即 4.1888。如果你运行上述程序，你的值应该相当接近这个数。如果你觉得不够接近，那可能是对的，但我们已经开始向更高维度迈进，在那里蒙特卡洛可能成为唯一的积分方法。

另一个可以看看的三维例子是圆柱体。这里，圆柱体的底面位于原点，其长度沿 y 轴向上延伸。图 4-7 展示了该示意图。

![../images/480762_1_En_4_Chapter/480762_1_En_4_Fig7_HTML.png](img/480762_1_En_4_Fig7_HTML.png)
图 4-7 圆柱体

因此，如果圆柱体底面的半径为 2 个单位（即直径为 4 个单位），高度为 5 个单位，那么我们可以想象其外接盒子的尺寸为 4x4x5 个单位。我们需要生成 x 和 z 坐标在 0 到 4 之间，y 坐标在 0 到 5 之间。

代码如下。

```c
/* 蒙特卡洛圆柱体 */
/* 使用蒙特卡洛方法计算体积 */
/* 通过计算相对体积 */
/* 对 x² + y² * z 在指定范围内进行积分 */
#define _CRT_SECURE_NO_WARNINGS
#include 
#include 
#include 
main()
{
double x, y, z;
double zupper, zlower, yupper, ylower, xupper, xlower;
double  montevol,  volume;
double totalexpvol, totalvol;
int j;
int iterations;
printf("输入 x 的下限\n");
scanf("%lf", &xlower);
printf("输入 x 的上限\n");
scanf("%lf", &xupper);
printf("x 下限 %lf x 上限 %lf\n", xlower, xupper);
printf("输入 y 的下限\n");
scanf("%lf", &ylower);
printf("输入 y 的上限\n");
scanf("%lf", &yupper);
printf("y 下限 %lf y 上限 %lf\n", ylower, yupper);
printf("输入 z 的下限\n");
scanf("%lf", &zlower);
printf("输入 z 的上限\n");
scanf("%lf", &zupper);
printf("z 下限 %lf z 上限 %lf\n", zlower, zupper);
volume = (xupper - xlower)*(yupper - ylower)*(zupper - zlower);
printf("体积是 %lf\n", volume);
printf("输入迭代次数 \n");
scanf("%d", &iterations);
totalvol = 0;
totalexpvol = 0;
for (j = 1;j = xlower && z >= zlower && y >= ylower)
{
totalvol = totalvol + 1; /* 这包含了总条目数 */
if ((pow(y, 2) + pow(x, 2)) < 4)
{
totalexpvol = totalexpvol + 1;/* 这包含了所需体积内的条目数 */
}
}
}
if (totalvol != 0)
{
montevol = volume * (totalexpvol / totalvol);/* 蒙特卡洛体积是立方体体积的一部分 */
}
printf("蒙特卡洛体积是 %lf\n", montevol);
}
```

底面半径为 r、高为 L 的圆柱体的体积公式为

![$$ V=\pi {r}²L $$](img/480762_1_En_4_Chapter_TeX_Equc.png)

同样，你可以将此结果与运行上述程序时得到的值进行核对。别忘了将公式计算出的答案除以 8，因为我们只计算圆柱体在正八分之一区域内的体积。

以下是一些供你练习的例子。其中一个例子要求你计算圆锥体的体积。同样，为了简化，我们只计算正八分之一部分。圆锥底面是一个半径为 2 个单位的圆，高为 6 个单位。因此，我们将圆锥体包围在一个尺寸为 4x4x6 的盒子内。图 4-8 展示了一个圆锥体的图形。

![../images/480762_1_En_4_Chapter/480762_1_En_4_Fig8_HTML.png](img/480762_1_En_4_Fig8_HTML.png)
图 4-8 圆锥体

我们生成的 x 和 z 坐标将在 0 到 2 之间，生成的 y 坐标将在 0 到 6 之间。在这种情况下，对于给定的 x 和 z 值，我们希望 y 值位于圆锥体的斜边下方。对于给定的一对 x 和 z 坐标，我们可以从该点向上画一条垂直于斜边的线，z 值必须位于这条线上的某处，才能将其计入内部体积计数。下图展示了可用于计算此值的一种方法。

![../images/480762_1_En_4_Chapter/480762_1_En_4_Fig9_HTML.png](img/480762_1_En_4_Fig9_HTML.png)
图 4-9 圆锥体逻辑

在图 4-9 中，底面上显示的半径包含了我们的 `(x,z)` 点 `b`。我们的垂直线与斜边相交于点 `c`。我们生成的 `y` 坐标必须位于这条线上才能被计入。`ac` 与底面半径所成的角度始终相同。所示的三角形说明了这一点。如果我们考虑底面圆周上的一点，那么该点的半径与垂线形成一个角度 `theta`，由 `Tan(theta) = 高/半径` 给出。我们知道圆锥体的高是 6 个单位，底面半径是 2 个单位，所以 `tan(theta) = 6/2 = 3`。这个角度与我们之前三角形 `abc` 中的角度相同。

因此，一旦我们有了点 `b` 的坐标，我们就可以求出高度 `ab`，然后将其与我们生成的 `y` 值进行比较，以确定生成的三个点是否可以被计入。

### 更高维度

我们可以将三维球体程序扩展到四维程序。这并非进入科幻领域。尽管我们可能无法想象四维空间，但四维图形并没有什么奇怪的。如果我们想绘制气体压力随体积变化的图形，可以用二维图形来实现。如果我们想为此添加另一个变量（例如气体的温度），可以在三维图形上显示。如果我们需要将气体中的磁场作为一个变量添加进去，这虽然合理，但我们无法在图形上显示出来。这类情况发生在所有使用图形来说明一个事物如何随其他多个事物变化的领域。例如，在经济学中，我们可能有来自 1000 家公司的数据。对于每家公司，我们有员工人数、销售额、女性员工比例以及海外员工比例。这是四个变量，我们只需在三维图形上增加一个坐标，就可以从四维“图形”中推导出信息。

这种通过添加另一个变量，并对其执行与其他三个变量相同操作，从而将三维数学扩展到四维的想法，也可以应用于计算机软件中。

你可以在以下练习之一中演示这一点。

### 练习

1. 将第一象限中圆的例子扩展到正 `(x, y, z)` 区域中的三维球体。用球体的体积公式检查你的答案。
2. 完成程序，计算文本中指定的圆锥体的体积。
3. 将正 `(x, y, z)` 区域中三维球体的例子扩展到正 `(x, y, z, w)` 区域中的四维“球体”。