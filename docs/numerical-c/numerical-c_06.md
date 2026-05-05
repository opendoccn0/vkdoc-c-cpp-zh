# 6. 相关性与皮尔逊积矩相关系数

相关性和皮尔逊积矩相关系数（PMCC）这两个主题是相互关联的。它们都涉及散点图。你可能见过简单的散点图，例如，将人们的身高与体重对应绘制，或者将汽车的价值与其车龄对应绘制。



## 散点图与相关性

在图 6-1 中，我们可以看到，通常情况下，人们身高越高，体重越重；而汽车车龄越长，价值越低。

![../images/480762_1_En_6_Chapter/480762_1_En_6_Fig1_HTML.png](img/480762_1_En_6_Fig1_HTML.png)

图 6-1

相关性散点图

前两张图显示，随着 x 值上升，y 值也上升，因此图形具有正斜率。第二张图显示，随着 x 值上升，y 值下降，呈现负斜率。第一张图显示正相关，第二张图显示负相关。

上述第三张图显示的是一个人的智商与其房屋或公寓门牌号的关系。正如你所料，这两者之间没有关系，因此所有点都散落在整个图表中。我们说这里不存在相关性。

对于两种相关情况，我们可以画一条直线来更清晰地显示斜率。这些直线如图 6-2 所示。

![../images/480762_1_En_6_Chapter/480762_1_En_6_Fig2_HTML.jpg](img/480762_1_En_6_Fig2_HTML.jpg)

图 6-2

最佳拟合线

在学校里，你学会了“凭眼力”画这些线，也就是猜测直线应该在哪里。这被称为“最佳拟合线”。然后我们可以利用这条线进行估算。在前面的第一张图中，我们想知道一个人的平均体重可能是多少。如果我们知道他们的身高是 h，我们可以画一条虚线穿过图表到达我们的最佳拟合线，然后再画另一条虚线向下延伸到 x 轴。这表明他们的体重应该是 w。

我们可以对我们的负相关图（图 6-3）做类似的事情。

![../images/480762_1_En_6_Chapter/480762_1_En_6_Fig3_HTML.jpg](img/480762_1_En_6_Fig3_HTML.jpg)

图 6-3

正相关程度

在前面的两张图中，第一张图显示正相关，而说第二张图也显示正相关也大致合理。我们说第一张图显示“强正相关”，第二张图显示“弱正相关”。

因此，这里涉及两件事。一是从散点图中画出一条直线，二是说明相关性的强弱。回归涉及直线的绘制，而积矩相关系数则向我们展示了如何找到一个固定的数值来赋予相关性，而不是仅仅使用“强”和“弱”这样模糊的术语。

回归技术使用统计学中的“最小二乘法”。PMCC 技术给我们一个从 0 到 1 的数字。如果所有点都位于具有正相关的直线上，则 PMCC 为 +1。如果所有点都位于具有负斜率的直线上，则 PMCC 为 –1。在我们的强正相关和弱正相关图中，强相关的 PMCC 可能约为 +0.8724，而弱相关的 PMCC 可能约为 +0.3672。

如果你要手动绘制最佳拟合线，一个好的起点是找到 x 值的平均值和 y 值的平均值，并让直线穿过这两个平均值的交点。图 6-4 显示了两条可能的最佳拟合线。这些直线在 x 和 y 的平均值处相交。

![../images/480762_1_En_6_Chapter/480762_1_En_6_Fig4_HTML.jpg](img/480762_1_En_6_Fig4_HTML.jpg)

图 6-4

两条可能的最佳拟合线

x 和 y 的平均值表示为 (![$$ \overline{x} $$](img/480762_1_En_6_Chapter_TeX_IEq1.png),![$$ \overline{y} $$](img/480762_1_En_6_Chapter_TeX_IEq2.png))。

因此，对于前面示例中的最佳拟合线，我们应该尽量让直线上方的点与下方的点数量相等。我们在示例中画出的两条线都做到了这一点。但有一种在数学上更严谨的方法。我们希望最小化每个点到最佳拟合线的距离。图 6-5 中的两张图展示了两种可能的方法。

![../images/480762_1_En_6_Chapter/480762_1_En_6_Fig5_HTML.jpg](img/480762_1_En_6_Fig5_HTML.jpg)

图 6-5

点到最佳拟合线的距离

上面的图测量的是每个点到直线的 y 方向距离。这被称为“y 对 x 的回归”。下面的图测量的是每个点到直线的 x 方向距离。这被称为“x 对 y 的回归”。两种情况都试图最小化点到直线的平均距离。在这两种情况下，我们都使用数学公式来找到正确的直线。

对于 x 值，我们使用每个 x 值与其平均值之间距离的平方和。其表达式为

![$$ {\mathrm{S}}_{\mathrm{xx}}=\sum {\left(\mathrm{x}-\overline{x}\right)}² $$](img/480762_1_En_6_Chapter_TeX_Equa.png)

对于 y 值，其平方和为

![$$ {\mathrm{S}}_{\mathrm{yy}}=\sum {\left(\mathrm{y}-\overline{y}\right)}² $$](img/480762_1_En_6_Chapter_TeX_Equb.png)

此外，还使用了 x 值与 y 值乘积的和。

![$$ {\mathrm{S}}_{\mathrm{xy}}=\sum \left(\left(\mathrm{y}-\overline{y}\right)\ \left(\mathrm{x}-\overline{x}\right)\right) $$](img/480762_1_En_6_Chapter_TeX_Equc.png)

这些公式还有更易于使用的替代形式。

![$$ {\displaystyle \begin{array}{l}{\mathrm{S}}_{\mathrm{x}\mathrm{x}}=\sum {\mathrm{x}}²-{\left(\sum \mathrm{x}\right)}²/\mathrm{n}\\ {}{\mathrm{S}}_{\mathrm{y}\mathrm{y}}=\sum {\mathrm{y}}²-{\left(\sum \mathrm{y}\right)}²/\mathrm{n}\\ {}{\mathrm{S}}_{\mathrm{x}\mathrm{x}}=\sum \mathrm{x}\mathrm{y}-\left(\sum \mathrm{x}\sum \mathrm{y}\right)/\mathrm{n}\end{array}} $$](img/480762_1_En_6_Chapter_TeX_Equd.png)

在这些公式中，n 是散点图上点的数量。对于 y 对 x 回归的情况，最佳拟合线的公式为

y = a+bx

其中

![$$ \mathrm{b}={\mathrm{S}}_{\mathrm{xy}}/{\mathrm{S}}_{\mathrm{xx}}\kern1.25em \mathrm{a}=\overline{\mathrm{y}}-\mathrm{b}\overline{x} $$](img/480762_1_En_6_Chapter_TeX_Eque.png)

对于 x 对 y 回归的情况，直线的公式为

x = c + dy

其中

![$$ \mathrm{d}={\mathrm{S}}_{\mathrm{xy}}/{\mathrm{S}}_{\mathrm{yy}}\kern1.25em \mathrm{c}=\overline{x}-\mathrm{d}\overline{y} $$](img/480762_1_En_6_Chapter_TeX_Equf.png)

在我们的程序中，我们只需读取用户为其想要找到最佳拟合线的散点图而输入的所有 (x, y) 值。代码将这些值代入上述公式，然后计算出直线方程并将其打印出来。

以下是用于查找 y 对 x 回归直线的代码。



```
/* 回归分析 */
/* 用户输入数据点。*/
/* 计算 y 对 x 的回归 */
#define _CRT_SECURE_NO_WARNINGS
#include 
#include 
main()
{
float xpoints[10],ypoints[10];
float sigmax,sigmay,sigmaxy,sigmaxsquared,xbar,ybar;
float fltcnt,sxy,sxx,b,a;
int i,points;
printf("请输入数据点数量（最多 10 个）\n");
scanf("%d", &points);
if(points>10)
{
printf("错误 - 最多 10 个数据点\n");
}
else
{
sigmax=0;
sigmay=0;
sigmaxy=0;
sigmaxsquared=0;
/* 用户从散点图输入数据点 */
for(i=0;i<points;i++)
{
printf("请输入数据点（x 和 y 用空格分隔）\n");
scanf("%f %f", &xpoints[i], &ypoints[i]);
sigmax=sigmax+xpoints[i];
sigmay=sigmay+ypoints[i];
sigmaxy=sigmaxy+xpoints[i]*ypoints[i];
sigmaxsquared=sigmaxsquared+(float)pow(xpoints[i],2);
}
printf("数据点为\n");
for(i=0;i<points;i++)
{
printf(" \n");
printf("%f %f", xpoints[i], ypoints[i]);
}
printf(" \n");
fltcnt=(float)points;
/* 计算 (xbar,ybar) - 均值点 */
/* 并根据公式计算 sxy 和 sxx */
xbar=sigmax/fltcnt;
ybar=sigmay/fltcnt;
sxy=(1/fltcnt)*sigmaxy-xbar*ybar;
sxx=(1/fltcnt)*sigmaxsquared-xbar*xbar;
/* 根据公式计算 b 和 a */
b=sxy/sxx;
a=ybar-b*xbar;
/* 打印回归线方程 */
printf("y 对 x 的回归线方程为\n ");
printf(" y=%f + %fx", a,b);
printf(" \n");
}
}
```

图 6-6 是上述代码针对以下数据点生成的回归线图形

![../images/480762_1_En_6_Chapter/480762_1_En_6_Fig6_HTML.jpg](img/480762_1_En_6_Fig6_HTML.jpg)

图 6-6

y 对 x 的回归线

```
x    1      2.2    1.4    2.8    3.2    3.4    3.8    4      5    5
y    1.4    1.6    3.2    3.8    2.8    5      4.2    6.4    5    6.4
```

上表中的散点数据已显示在图形中。

x 对 y 的回归线代码作为本章末尾的练习题给出。

## 积矩相关系数

正如本章前面所述，与其仅仅说相关性“良好”或“一般”或任何你能想到的术语，不如根据你在回归程序中刚刚使用的统计变量为其分配一个数值。这个数值就是积矩相关系数。听起来很复杂，但它只是一个介于 0 和 1 之间的数字。在这种情况下，0 表示不相关，1 表示完全相关，即散点图中的所有点都位于一条直线上。我们还会根据相关性是正相关（回归线斜率为正）还是负相关（回归线斜率为负）来给这个数字赋予正负号。

PMCC 的公式为

![$$ \mathrm{r}={\mathrm{S}}_{\mathrm{x}\mathrm{y}}/\left({\mathrm{S}}_{\mathrm{x}}\ast {\mathrm{S}}_{\mathrm{y}}\right) $$](img/480762_1_En_6_Chapter_TeX_Equg.png)

其中

![$$ {\mathrm{S}}_{\mathrm{x}}=\sqrt{{\mathrm{S}}_{\mathrm{x}\mathrm{x}}} $$](img/480762_1_En_6_Chapter_TeX_Equh.png)

且

![$$ {\mathrm{S}}_{\mathrm{x}}=\sqrt{{\mathrm{S}}_{\mathrm{yy}}} $$](img/480762_1_En_6_Chapter_TeX_Equi.png)

因此，我们可以直接使用回归计算中的 S[xx] 和 S[yy] 值。使用与回归示例相同的十个散点，我们可以找到该数据集的 PMCC。

这需要对回归代码进行相当小的修改。如下所示。

```
/*积矩相关系数 - pmcc 的首次尝试*/
#define _CRT_SECURE_NO_WARNINGS
#include 
#include 
main()
{
double xpoints[10], ypoints[10];
double sigmax, sigmay, sigmaxsquared, sigmaysquared, xbar, ybar, sigmaxy;
double sxy, sxx, syy, sx, sy, r;
int i, points;
double fltcnt;
/* 用户输入散点图中的数据点数量 */
printf("请输入数据点数量（最多 10 个）\n");
scanf("%d", &points);
if (points > 10)
{
printf("错误 - 最多 10 个数据点\n");
}
else
{
sigmax = 0;
sigmay = 0;
sigmaxy = 0;
sigmaxsquared = 0;
sigmaysquared = 0;
/* 用户输入散点图中的数据点 */
for (i = 0;i < points;i++)
{
printf("请输入数据点（x 和 y 用空格分隔）\n");
scanf("%lf %lf", &xpoints[i], &ypoints[i]);
/* 根据 x 和 y 数据点累加总和 */
sigmax = sigmax + xpoints[i];
sigmay = sigmay + ypoints[i];
sigmaxy = sigmaxy + xpoints[i] * ypoints[i];
sigmaxsquared = sigmaxsquared + pow(xpoints[i], 2);
sigmaysquared = sigmaysquared + pow(ypoints[i], 2);
}
printf("数据点为\n");
for (i = 0;i < points;i++)
{
printf(" \n");
printf("%lf %lf", xpoints[i], ypoints[i]);
}
printf(" \n");
fltcnt = points;
/* 计算 PMCC 公式中的变量 */
xbar = sigmax / fltcnt;
ybar = sigmay / fltcnt;
syy = (1 / fltcnt)*sigmaysquared - ybar * ybar;
sxx = (1 / fltcnt)*sigmaxsquared - xbar * xbar;
sx = sqrt(sxx);
sy = sqrt(syy);
sxy = (1 / fltcnt)*sigmaxy - xbar * ybar;
/* 计算 PMCC 值 */
r = sxy / (sx*sy);
printf("r 的值为 %lf", r);
}
}
```

如果你创建此程序并使用与回归程序相同的数据运行它，你应该会得到 PMCC 为 0.827936。

### 练习题

1.  从你的 y 对 x 回归程序开始，编写一个程序来求 x 对 y 的回归。使用与 y 对 x 案例相同的数据进行测试。

2.  如果你有图形绘制软件，请绘制问题 1 中方程对应的图形。

3.  使用你的积矩相关系数程序，求散点图中以下 10 个数据点的 PMCC。

    x : 1 2 3 4 5 6 7 8 9 10

    y : 10 9 8 7 6 5 4 3 2 1

