# 10. 微分方程

微分方程的求解是数学中最重要且最具挑战性的领域之一。微分方程在医学、经济学、物理学和工程学的许多领域中自然产生。它们通常在中学被引入，并通过积分学求解。这是对该主题的极好介绍，但正如我们在本书其他部分所见，在现实生活中，解析方法往往无法使用，需要借助计算技术。

当一个普通的代数函数被微分时，就形成了微分方程。这是一种用于求一个变量相对于另一个变量的变化率的技术。在学校里，我们使用 `x` 和 `y` 作为变量，但在现实生活中，它们可能是癌细胞生长相对于血液铁含量的变化率，或者公司利润相对于其规模的增长速率。我们可以看一个简单的代数函数。

`y = 2x³ – 5x²`

如果我们对其求导，得到

`dy/dx = 6x² – 10x`

我们可以将 `dy/dx` 写作 `f’(x)`。

因此 `f’(x) = 6x² – 10x` 就是我们的微分方程。

这可以通过微积分轻松求解。然而，微分方程通常要复杂得多。如果我们再次对之前的微分方程求导，会得到

`f”(x) = 12x – 10`

同样，这是一个简单的方程。我们可以再次求导得到 `f”’(x)`。请看下一个微分方程。

`f’(x) = (4x – 6x²) / exp(3x)`

使用微积分求解这个方程要困难得多，但我们稍后将通过一个简单的程序来求解这个微分方程。

## 泰勒级数和麦克劳林级数

我们将用于求解微分方程的两种技术都基于纯数学中的泰勒级数和麦克劳林级数。这两个级数将任何函数与其导数（`f’(x)`, `f”(x)`, `f”’(x)` 等）联系起来。泰勒级数是

`f(x) = f(a) + ((x–a)/1!)f’(a) + ((x–a)²)/2!)f”(a) + … + ((x–a)^(n+1)/(n+1)!)f^n(a)+E(x)`

不深入细节，我们只需要看到该级数将原始函数 `f(x)` 与其导数 `f’(x)`、`f”(x)` 等联系起来（其中 `f’(x) = dy/dx` 且 `f”(x) = d²y/dx²`）。

麦克劳林级数是泰勒级数的一个特例，其中 `a=0` 且 `E(x) = 0`。因此麦克劳林级数是

`f(x) = f(0) + xf’(0) + (x²/2!)f”(0)+……`

同样，这只是用其导数和 `x` 的幂次来表示原始函数。

我们将用于求解微分方程的两种方法使用了类似的关系。一种方法称为欧拉法，另一种称为龙格-库塔法。

## 欧拉方法

与我们刚刚研究的级数一样，欧拉方法将一个函数与其导数联系起来。函数与其一阶导数之间的关系如图 10-1 所示。

![图10-1](img/480762_1_En_10_Fig1_HTML.png)

图 10-1

欧拉方法

此处，曲线是我们的函数，与之相切的斜线 (ab) 是曲线在切点处的梯度。该梯度即为该点处的一阶导数值。

图 10-2 展示了线段 `ab` 和 `bc`。我们从 `a` 和 `b` 点引出水平线，从 `b` 和 `c` 点引出垂直线，从而构成了两个三角形。对于左侧三角形，从上一页的图表可以看出，底边长度必为 `x1–x0`，底边垂线的长度为 `y1–y0`。对右侧三角形进行类似操作，得到底边为 `x2–x1`，垂线为 `y2–y1`。

![图10-2](img/480762_1_En_10_Fig2_HTML.png)

图 10-2

欧拉方法分析

由于每个三角形的梯度就是垂边长度除以底边长度，我们可以得出：

左侧三角形梯度 = `(y1–y0)/(x1–x0)`

右侧三角形梯度 = `(y2–y1)/(x2–x1)`

我们可以将此与泰勒级数的前两项联系起来：

`f(x) = f(a) + (x–a)f’(a)`

可以改写为：

`(f(x) – f(a))/ (x–a) = f’(a)`

因此，左侧部分与我们三角形的梯度相同。

如果我们每个三角形的底边长度相同，可以称之为 `h`。于是我们得到：

`(f(x)– f(a))/h = f’(a)`

或者

`f(x)–f(a) = hf’(a)`

或者

`f(x) = f(a)+ hf’(a)`

利用这个公式，我们可以设置 `f(x)` 和 `a` 的初始值，并建立一个 `for` 循环，在每次循环中将 `a` 值增加 `h`。

因此，当我们递增 `x` 值时，我们计算出一个新的 `f(x)` 或 `y` 值。所以我们可以将上述方程写为：

`y[n+1]= y[n] + hf’(x)`

这就是欧拉方法，用于在已知 `f’(x)` 以及 `f(x)` 和 `a` 的初始值时求解 `f(x)`。

以下是在循环中使用欧拉公式的代码。我们拥有微分后的函数 `f’(x)` 和初始值，并在一定次数的循环后计算 `f(x)` 的值。

```
/*eulermeCh */
#define _CRT_SECURE_NO_WARNINGS
#include <stdio.h>
#include <math.h>
float func(float x, float y);
int main()
{
	float F1;
	float x0, y0, x, y, h, xn;
	printf("Enter initial x, initial y, final x, increment ");
	scanf("%f %f %f %f", &x0, &y0, &xn, &h);
	x = x0;            /* set initial value for loop */
	y = y0;            /* set initial value for loop */
	/* forloop contains Euler function */
	for (x = x0;x < xn;x = x)
	{
		F1 = h * func(x, y); /*  h f'(x) from our Euler Formula */
		y = y + F1;  /* y(n+1) = yn + h f'(x) from our Euler Formula */
		x = x + h;   /* increment the x value for the next pass of loop */
		/*printf("X = %f Y = %f\n",x,y);*/
	}
	printf("X = %f Y = %f\n", x, y);
}
float func(float x, float y)
{
	float funcval;
	funcval = 2 * x;    /* Function is dy/dx = 2x */
	return funcval;
}
```

在这个程序中，我们知道 `dy/dx = 2x`（正如你在函数 `func` 中所见，它将返回值 `funcval` 设置为 `2*x`）。因此，我们在此尝试求解的微分方程是 `dy/dx = 2x`。这是一个通过普通微积分很容易求解的方程，我们应该得到答案 `y = x²`。如果运行这个程序，系统会提示输入 `x` 和 `y` 的初始值。将两者都设置为零。然后程序会要求输入循环中 `x` 的最终值。将其设置为 2。最后，程序会要求输入每次循环中 `x` 的增量。将其设置为 0.1。完成所有这些设置后，程序应打印出 `x` 和 `y` 的最终值。它应该给出 `x=2.0` 和 `y=3.800001`。

如果你考虑微积分解 `y=x²`，那么当 `x=2` 时，我们会得到 `y=4`。因此，我们的答案 `3.800001` 相差并不太远。也许如果我们尝试使用更小的 `x` 增量，可能会更接近 4。尝试使用 0.01 的增量代替 0.1。你应该会得到 `y=4.019997`，这更接近 4。

我们可以做的是将数据点写入文件，然后将这些点绘制成图表，并与函数进行比较，看看我们有多接近。

以下代码实现了这一点，并将数据写入文件 `euler1.dat`。

# 一阶微分方程求解

## 欧拉法

```c
/*eulermeCh2 */
#define _CRT_SECURE_NO_WARNINGS
#include
#include
float func(float x, float y);
int main()
{
float F1;
float x0, y0, x, y, h, xn;
FILE *fptr;
fptr = fopen("euler1.dat", "w");
printf("Enter initial x, initial y, final x, increment ");
scanf("%f %f %f %f", &x0, &y0, &xn, &h);
x = x0;
y = y0;
/* forloop contains Euler function */
for (x = x0;x < xn;x = x)
{
F1 = h * func(x, y);
y = y + F1;
x = x + h;
fprintf(fptr, "%f\t%f\n", x, y);
/*printf("X = %f Y = %f\n",x,y);*/
}
printf("X = %f Y = %f\n", x, y);
fclose(fptr);
}
float func(float x, float y)
{
float funcval;
funcval = 2 * x; /* Function is dy/dx = 2x */
return funcval;
}
```

如果你将此文件作为“点序列”文件导入到`Graph`软件包中并显示它，然后你可以在同一张图上绘制`y=x²`的图形并进行比较。

图 10-3 是你应该得到的结果。红点来自我们的程序，连续的蓝色曲线是函数`y=x²`。

![图 10-3](img/480762_1_En_10_Fig3_HTML.jpg)

图 10-3：欧拉程序与`y=x²`的比较

你可以编写其他函数与欧拉方法一起使用。从代码中可以看出，程序中只有函数`func`包含此内容，因此你可以将其从`2*x`更改为其他函数。

## 龙格-库塔法

这是一种比欧拉法更精确的方法。其公式比欧拉法的公式稍显复杂，但编程实现相当简单。它实际上只是欧拉法的一种更精确的扩展。公式如下：

`y[x+1] = y[x] + (1/6)*(F1 + 2F2 + 2F3 + F4)`

其中

`F1 = hf(x,y)`

`F2 = hf(x+(h/2),y+(F1/2))`

`F3 = hf(x+(h/2),y+(F2/2))`

`F4 = hf(x+h,y+F3)`

所以，基本上我们只是使用了欧拉法中的`hf(x,y)`项并对其进行了扩展。我们只需像处理欧拉法一样，为此函数设置一个循环，并在循环过程中递增`x`和`y`的值。代码如下。

```c
/*rkch1 */
#define _CRT_SECURE_NO_WARNINGS
#include
#include
double func(double x, double y);
int main()
{
double F1, F2, F3, F4;
double x0, y0, x, y, h, xn;
printf("Enter initial x, initial y, final x, increment ");
scanf("%lf %lf %lf %lf", &x0, &y0, &xn, &h);
x = x0;
y = y0;
/* forloop contains Runge-Kutta function */
for (x = x0;x < xn;x = x)
{
/* Set the values of F1,F2,F3 and F4 from the formula */
F1 = h * func(x, y);
F2 = h * func(x + h / 2.0, y + F1 / 2.0) ;
F3 = h * func(x + h / 2.0, y + F2 / 2.0);
F4 = h * func(x + h, y + F3);
/* Increment our y value using the formula*/
y = y + (F1 + 2 * F2 + 2 * F3 + F4) / 6.0;
/* Increment the x-value by our chosen entered value */
x = x + h;
/* Use the following lone of code (currently commented out) */
/* If you want to monitor the progress of the forloop */
/*printf("X = %lf Y = %lf\n",x,y);*/
}
printf("X = %lf Y = %lf\n", x, y);
}
double func(double x, double y)
{
double funcval;
funcval = 3*pow(x,2); /* function is dy/dx = 3x2 */
return funcval;
}
```

该程序使用的函数是`dy/dx=3*x²`。同样，如果我们想求解不同的问题，只需更改`func`函数内的内容即可。如果你使用初始值`x0=0`, `y0=0`, `xn=5`, 以及增量`h=0.1`来运行此程序，你应该会得到结果`x=5.099998`和`y=132.650909`。

同样，在这个例子中，我们可以通过微积分知道微分方程的解。它是`y=x³`，所以当`x=5`时，`y`应为125。同样，我们可以尝试减小增量。如果我们尝试增量为`0.01`，我们会得到`125.000137`，这非常接近正确答案。

我们可以通过将点写入文件来将我们的点与正确曲线进行比较。代码如下。

```c
/*rkch2 */
#define _CRT_SECURE_NO_WARNINGS
#include
#include
double func(double x, double y);
int main()
{
double F1, F2, F3, F4;
double x0, y0, x, y, h, xn;
FILE *fptr;
fptr = fopen("runge1.dat", "w");/* ! FILE NAME ! */
printf("Enter initial x, initial y, final x, increment ");
scanf("%lf %lf %lf %lf", &x0, &y0, &xn, &h);
x = x0;
y = y0;
/* forloop contains Runge-Kutta function */
for (x = x0;x < xn;x = x)
{
F1 = h * func(x, y);
F2 = h * func(x + h / 2.0, y + F1 / 2.0);
F3 = h * func(x + h / 2.0, y + F2 / 2.0) ;
F4 = h * func(x + h, y + F3);
y = y + (F1 + 2 * F2 + 2 * F3 + F4) / 6.0;
x = x + h;
fprintf(fptr, "%lf\t%lf\n", x, y);
/*printf("X = %lf Y = %lf\n",x,y);*/
}
printf("X = %lf Y = %lf\n", x, y);
fclose(fptr);
}
double func(double x, double y)
{
double funcval;
funcval = 3*pow(x,2); /* function is dy/dx =3 x2 */
return funcval;
}
```

如果我们将这些点写入文件并与曲线`y=x³`进行比较，我们可以看到我们的程序有多接近（图 10-4）。

![图 10-4](img/480762_1_En_10_Fig4_HTML.jpg)

图 10-4：龙格-库塔程序与`y=x³`的比较

## 二阶微分方程

我们到目前为止所研究的微分方程被称为“一阶”微分方程。这意味着原函数只被微分了一次。所以，对于函数`y = 2x³`，其微分为

`dy/dx = 6x²`

所以这是一个一阶微分方程。如果我们再次对其求导，我们得到

`d²y/dx² = 12x`

这是一个二阶微分方程，因为它包含一个被微分两次的项。

为了求解二阶微分方程，我们采用一种技巧，将二阶微分方程重写为两个一阶微分方程的组合。

请看这个二阶微分方程。

`d²y/dx² = dy/dx – 6x² + 12`

我们引入一个变量`v(x)`，其中`v(x) = dy/dx`。所以我们可以说`dv(x)/dx = d²y/dx²`。因此，我们可以将原始的二阶微分方程写成两个方程。

`dv/dx = v – 6x² + 12` 和 `dy/dx = v`

现在，如果给定初始条件，当 `x=0`, `y=0`, 且 `dy/dx = v = 0` 时，我们可以使用龙格-库塔法，采用本章前面用于寻找一阶微分方程解的技巧，并对其进行修改以同时求解我们的两个方程。

在我们的程序中，我们将使用两个函数，分别对应我们的两个一阶微分方程。一个称为 `func1`（对应我们的 `dy/dx = v` 方程），另一个称为 `func2`（对应我们的 `dv/dx = v – 6x² + 12` 方程）。

在我们使用 `F1`、`F2`、`F3` 和 `F4` 执行龙格-库塔四个阶段的循环中，我们将两个方程的计算分开进行，并将第一组的这四个项重命名为 `D1F1`、`D1F2`、`D1F3` 和 `D1F4`，将第二组的重命名为 `D2F1`、`D2F2`、`D2F3` 和 `D2F4`。我们的初始值由用户输入（如果你愿意，也可以在程序中预设这些值）。初始值包括 `x` 的初始值、`y` 的初始值、`dy/dx` 的初始值（此处标记为 `y2`）、`x` 的最终值以及增量值。

我们将使用一个已知其形式的函数，以便将我们的答案与正确答案进行比较。我们同样可以使用图形包绘制正确的图形，然后将程序输出的点序列导入到同一张图中。

我们将求解二阶微分方程 `d²y/dx² = dy/dx – 6x² + 12x`。我们使用的是一个已知其解的方程。解是 `y = 2x³`。

所以我们可以说 `dy/dx = 6x²` 或 `y2 = 6x²`。

因此，我们的初始条件是当 `x = 0`, `y = 0`, 且当 `x = 0` 时 `y2 (=dy/dx) = 0`。

我们可以先尝试增量为 `0.1`，然后在第二次尝试时将其减小到，比如说，`0.01`。

以下是求解二阶微分方程的代码。

```c
/*runge2me5a */
/* 二阶微分方程 */
/* 求解 d2y/dx2 = dy/dx - 6x² + 12x */
/* 将二阶微分方程拆分为两个一阶微分方程 */
#define _CRT_SECURE_NO_WARNINGS
#include
#include
double y1a,y2;
double func1(double x,double y);
double func2(double x,double y);
int main()
{
double D1F1,D1F2,D1F3,D1F4;
double D2F1,D2F2,D2F3,D2F4;
double x0,x,h,xn;
FILE *fptr1;
printf("输入初始 x、初始 y1、初始 y2、最终 x、步长 ");
scanf("%lf %lf %lf %lf %lf",&x0,&y1a,&y2,&xn,&h) ;
x=x0;
fptr1=fopen("rk25.dat","w");
for(x=x0;x<xn;x=x)
{
/* 第一个一阶微分方程的导数 */
D1F1=h*func1(x,y1a);
D1F2=h*func1(x+h/2.0,y1a+D1F1/2.0);
D1F3=h*func1(x+h/2.0,y1a+D1F2/2.0);
D1F4=h*func1(x+h,y1a+D1F3);
y1a=y1a+(D1F1+2*D1F2+2*D1F3+D1F4)/6.0;
/* 第二个一阶微分方程的导数 */
D2F1=h*func2(x,y2);
D2F2=h*func2(x+h/2.0,y2+D2F1/2.0);
D2F3=h*func2(x+h/2.0,y2+D2F2/2.0);
D2F4=h*func2(x+h,y2+D2F3);
y2=y2+(D2F1+2*D2F2+2*D2F3+D2F4)/6.0;
x=x+h;
/*printf("X = %f Y = %f\n",x,y);*/
fprintf(fptr1,"%f\t%f\n",x,y1a);
}
printf("X = %lf Y = %lf\n",x,y1a);
fclose(fptr1);
}
double func1(double x,double y)
{
/* 一阶微分方程 1 */
double funcval;
funcval=y2;
return funcval;
}
double func2(double x,double y)
{
/* 一阶微分方程 2 */
double funcval;
funcval=y2-6*pow(x,2)+12*x;
return funcval;
}
```

`for` 循环包含两组龙格-库塔项，每组对应一个方程。第一组处理第一个一阶微分方程，并调用函数 `func1`；第二组处理第二个一阶微分方程，并调用函数 `func2`。

输出数据写入文件 `rk25.dat`。该数据与预期曲线 `y = 2x³` 的比较如图 10-5 所示。红色曲线是程序生成的龙格-库塔数据。

![../images/480762_1_En_10_Chapter/480762_1_En_10_Fig5_HTML.jpg](img/480762_1_En_10_Fig5_HTML.jpg)

图 10-5

龙格-库塔程序与 `y=2x³` 的比较

### 练习

1.  修改你的欧拉程序，使其将输出写入文件，以求解微分方程 `dy/dx = (–1)/x²`。使用初始值 `x0 = 1`, `y0 = 1`, `xn = 5`, `inc = 0.1`。
2.  对微分方程 `dy/dx = 4x/(5–x²)²` 重复问题 1。使用初始值 `x0 = 0`, `y0 = 0.4`, `xn = 2`, `inc = 0.1`。
3.  修改你的龙格-库塔程序，以求解微分方程 `dy/dx = 1/sqrt(x² + y²)`。使用初始值 `x0 = 0`, `y0 = 1`, `xn = 1`, `inc = 0.25`。
4.  求解本章开头所示的微分方程。方程为 `dy/dx = (4x – 6x²) / exp(3x)`。使用初始值 `x0 = 0`, `y0 = 0`, `xn = 1`, `inc = 0.005`。
5.  修改龙格-库塔二阶微分方程程序，以求解以下方程。
    ```
    d2y/dx2 = dy/dx – 12x +12
    ```
    输入值为 `x0 = 0.0`, `y0 = 1.0`, `y2 = 0.0`, `xn = 1.0`, `inc = 0.005`。
    该方程的正确曲线为 `y = e^x + 6x²`。
6.  修改龙格-库塔二阶微分方程程序，以求解以下方程。
    ```
    d2y/dx2 = dy/dx  – 3x2 + 6
    ```
    输入值为 `x0 = 0.0`, `y1a = 0.0`, `y2 = 0.0`, `xn = 2.0`, `h = 0.005`。
    该方程的正确曲线为 `y = x³ + 3x²`。
7.  修改龙格-库塔二阶微分方程程序，以求解以下方程。
    `d²y/dx² = dy/dx + 5y + e^(–2x)`
    输入值为 `x0 = 0.0`, `y1a = 1.0`, `y2 = –2.0`, `xn = 1.0`, `h = 0.005`。
    该方程的正确曲线为 `y = e^(–2x)`。

### 索引

## A, B

加法，两个数代码 `%d` `int` `scanf` `total` 增广矩阵程序 `funcdivide` 和 `funcsubtract` `for` 循环 函数 INF 错误 矩阵过程 交换机制 测试矩阵 `matrix[3][4]` 数组 九阶段机制 阶段 1-3，除法 阶段 4-5，减法 阶段 6-7，除法 阶段 8，减法 阶段 9，除法

## C

`char c` 命令行环境 公司记录文件 商业实践 `Companyex.bin` ID 结构 编译 配方法

## D

数据数组 `char arr` `int` 数组 读取数据 二维数组 `data_record.matrix` 数据审查 调试 十进制数，加法 微分方程 代数函数 一阶 积分学 二阶 两个数相除 Do 循环 double、float 和 integer，比较

## E

欧拉方法 分析 连续蓝色曲线 曲线梯度 for 循环 函数 *vs.* 一阶导数 `funcval` 设置循环次数 泰勒级数

## F

致命错误 文件访问 `fclose` `fopen` `fread` `fwrite` radioact 程序 FILE ∗fptr fopen 命令 放射性衰变模拟 写入权限 随机游走程序 写入大型数据文件 `data_record.matrix` 结构 `float` 流程图 逻辑 嵌套 for 循环 形状 fopen 命令 for 循环 限制 for 语句 函数 `myfunction` 参数 打印行 返回值

## G

高斯消元法 `getchar()` Goto 命令

## H

高次方程 三次方程 解 解，两个 试位法与改进法 流程图 用户输入函数

## I, J, K

If then else If then else if 反函数

## L

最小二乘法

## M, N

# 数学、逻辑与编程技术主题

## 数学与逻辑符号

### 数学函数与基础运算

*   角度转弧度
*   `arccos`, `arcsin`, `arctan`
*   对数函数
*   幂函数 (`pow`)
*   三角函数 (`math.h` 库)

### 矩阵

*   矩阵加法与示例
*   逆矩阵
*   矩阵编码
*   方阵技术
*   矩阵乘法

### 程序与测试

*   测试程序
*   矩阵程序

## 文件操作与数据结构

### 医疗记录文件处理

*   `fseek` 命令
*   `ftell` 命令
*   表达式 `minusone∗sizeof(s2)`
*   变量 `numread`
*   文件打开与关闭
*   患者记录 (癫痫, `PatientID`)
*   文件 `patients.bin`
*   读取/显示数据
*   表达式 `-sizeof(s2)`
*   参数结构定义

## 开发工具与图形编程

### 基础工具

*   Microsoft 开发工具包 (`SDK`)
*   图形包

### 流程图与图形绘制

*   流程图 (4-D 程序)
*   圆锥体 (3-D)
*   圆柱体 (3-D)
*   球体 (3-D)
*   图形显示

## 面积计算与数值方法

### 面积计算

*   圆面积
*   矩形面积
*   不规则形状面积

### 数值方法

*   梯形法
*   辛普森法则 (求抛物线形状面积)
*   限制条带与限制法

### 蒙特卡洛方法

*   使用蒙特卡洛方法
*   布丰投针
*   放射性衰变模拟
*   随机游走
*   随机数生成器
*   体积计算 (蒙特卡洛)

## 指针、函数与数据表示

### 指针与标准I/O

*   指针
*   `printf`
*   `putchar()`
*   标准库函数 (`stdio`)

### 字符串操作

*   `NULL` 字符
*   `strcat`
*   `strcmp`
*   `strcpy`
*   `strlen`

### 结构与类型

*   结构定义 (用于更大数字)
*   `sizeof` 函数
*   Switch 指令 (或符号 `||`)

## 统计与数据分析

### 散点图与相关性

*   最佳拟合线
*   `PMCC` (积矩相关系数) 公式
*   正相关与正斜率
*   回归线

### 回归分析

*   回归
*   `PMCC` 应用

## 方程求解与线性代数

### 方程求解技术

*   二次方程
*   配方法
*   因式分解
*   联立方程
*   十二个联立方程
*   手动解法

### 线性代数与矩阵方法

*   增广矩阵
*   高斯消元法
*   行简化法
*   独立方程
*   九阶段行简化法
*   未知量

## 微积分与级数

### 数值积分

*   梯形积分
*   梯形面积公式简化

### 级数

*   泰勒与麦克劳林级数
*   组合幂
*   反幂与负面积计算
*   垂直高度计算

### 方程求解方法

*   试位法与改进法
*   试位法与改进法技术
*   循环与收敛

## 编程环境与调试

### 开发环境

*   Visual Studio
*   断点调试
*   链接器属性
*   运行时消息
*   源代码管理
*   子系统设置

## 其他主题

*   两个数相乘
*   梯形法 (面积计算)
*   绘图与面积计算
*   数组 (`yarr` 数组, 二维数组)
*   测试
*   概率
*   随机游走模拟
*   龙格-库塔法 (精确扩展与比较点)