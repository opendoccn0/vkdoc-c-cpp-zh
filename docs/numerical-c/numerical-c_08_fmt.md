# 8. 增广矩阵

本章介绍一种在数学和科学中用于求解包含多个未知数的联立方程组的技术。你可能熟悉求解两个未知数的两个联立方程，但学完本章后，你将能够编写程序来求解包含 12 个未知数的 12 个方程。

## 联立方程组的手动求解

解代数方程是大多数数学、科学、技术及许多其他领域的关键部分。简单方程的手动求解相当容易，但在实际生活中，方程通常更为复杂，计算机方法能提供巨大帮助。

通常，如果我们有一个未知量，那么只需要一个方程就能求解它。

1.  对于`2x + 3 = 11`
2.  我们写成 `2x = 11 – 3`
3.  即 `2x = 8`
4.  所以 `x = 4`

如果我们有两个未知量，则需要两个独立的方程来求解它们（这里`x+y=2`和`2(x+y)=4`不是独立方程——它们实际上是同一个方程）。

1.  假设我们有
    `3x + y = 5`
    `4x – y = 2`
    这是两个包含两个未知数的独立方程。
2.  如果我们将它们相加，得到
    `7x + 0 = 7`
3.  即`x = 1`
4.  现在我们知道`x`的值，可以将其代回任意一个原始方程。
5.  得到 `3·1 + y = 5`
6.  即 `3 + y = 5`
7.  所以 `y = 2`
8.  因此我们解出了方程组，得到`x = 1`和`y = 2`。

如果我们现在有三个包含三个未知数的方程
`2x + y – z = 1`
`2x –3y + z = –1`
`4x – y +4z = 14`

这变得稍微复杂一些，但我们可以通过操作这些方程来求出`x`、`y`和`z`。当我们有更多方程和更多未知数时，求解过程会变得越来越复杂，并且需要技巧和直觉。对于许多方程（例如 12 个方程包含 12 个未知数），求解会变得极其困难。大学里教授的一种求解机制是增广矩阵法。它有时被称为行约简法（原因随着我们的学习会变得显而易见）或高斯消元法。

如果我们看前面的三个方程，我们有
`2x + y – z = 1`
`2x –3y + z = –1`
`4x – y +4z = 14`

我们取每个方程的系数以及等号后的数字，并按如下方式排列。
`2    1    –1    1`
`2    –3    1    –1`
`4    –1    4    14`

通常这些数字会像这样显示在一个矩阵内。
`$$ \left(\begin{array}{rrrr}2& 1& -1& 1\\ {}2& -3& 1& -1\\ {}4& -1& 4& 14\end{array}\right) $$`

这被称为增广矩阵。

当我们手动求解联立方程组时，我们通常会做诸如将方程两边乘以同一个数，或者将一个方程减去另一个方程之类的操作。在增广矩阵法中，我们会用到这两种技巧。

我们使用一种固定的机制来执行此操作，而不是依赖数学直觉。这种技术非常适合用计算方法来求解。

我们分阶段进行。对于求解我们的三个方程，我们将有九个阶段。

**阶段 1** – 我们将第一行除以它的第一个数。

这里第一行的第一个数是 2，所以我们将整行除以 2，得到
`$$ \left(\begin{array}{cccc}1& 0.5& -0.5& 0.5\\ {}2& -3& 1& -1\\ {}4& -1& 4& 14\end{array}\right) $$`

**阶段 2** – 我们将第二行除以第二行的第一个数，得到
`$$ \left(\begin{array}{cccc}1& 0.5& -0.5& 0.5\\ {}1& -1.5& 0.5& -0.5\\ {}4& -1& 4& 14\end{array}\right) $$`

**阶段 3** – 我们将第三行除以第三行的第一个数，得到
`$$ \left(\begin{array}{cccc}1& 0.5& -0.5& 0.5\\ {}1& -1.5& 0.5& -0.5\\ {}1& -0.25& 1& 3.5\end{array}\right) $$`

现在我们希望在第一列中得到零，除了第一行保持不变。我们通过将第二行减去第一行，然后将第三行减去第一行来实现这一点。

**阶段 4** – 我们将第二行减去第一行，得到
`$$ \left(\begin{array}{cccc}1& 0.5& -0.5& 0.5\\ {}0& -2& 1& -1\\ {}1& -0.25& 1& 3.5\end{array}\right) $$`

**阶段 5** – 我们将第三行减去第一行，得到
`$$ \left(\begin{array}{cccc}1& 0.5& -0.5& 0.5\\ {}0& -2& 1& -1\\ {}0& -0.75& 1.5& 3\end{array}\right) $$`

我们的目标是得到一个对角线为 1（从左上到右下），且 1 的下方全为 0 的矩阵。

为了得到对角线上的下一个 1，我们将第二行除以它的第二个数。

**阶段 6** – 我们将第二行除以第二行中的第二个数，得到
`$$ \left(\begin{array}{cccc}1& 0.5& -0.5& 0.5\\ {}0& 1& -0.5& 0.5\\ {}0& -0.75& 1.5& 3\end{array}\right) $$`

然后对第三行执行同样的操作。

**阶段 7** – 我们将第三行除以第三行中的第二个数，得到
`$$ \left(\begin{array}{cccc}1& 0.5& -0.5& 0.5\\ {}0& 1& -0.5& 0.5\\ {}0& 1& -2& -4\end{array}\right) $$`

然后我们可以通过减法得到对角线下方的一个零。

**阶段 8** – 我们将第三行减去第二行，得到
`$$ \left(\begin{array}{cccc}1& 0.5& -0.5& 0.5\\ {}0& 1& -0.5& 0.5\\ {}0& 0& -1.5& -4.5\end{array}\right) $$`

最后，我们可以将第三行除以它的第三个元素。

**阶段 9** – 我们将第三行除以它的第三个元素。
`$$ \left(\begin{array}{cccc}1& 0.5& -0.5& 0.5\\ {}0& 1& -0.5& 0.5\\ {}0& 0& 1& 3\end{array}\right) $$`

如果我们现在回想一下，我们的增广矩阵仅仅代表了我们经过变换后的原始三个方程。
`$$ \left(\begin{array}{cccc}2& 1& -1& 1\\ {}2& -3& 1& -1\\ {}4& -1& 4& 14\end{array}\right) $$`
变为
`$$ \left(\begin{array}{cccc}1& 0.5& -0.5& 0.5\\ {}0& 1& -0.5& 0.5\\ {}0& 0& 1& 3\end{array}\right) $$`

因此，我们可以将原始方程重写为
`x + 0.5y – 0.5 z = 0.5`
`y – 0.5z = 0.5`
`z = 3`

我们已经得到一个解，`z = 3`。我们可以通过将`z = 3`代入第二个方程来得到`y`，从而得到

`y – 3(0.5) = 0.5`

即`y = 2`

然后将`z = 3`和`y = 2`代入第一个方程，得到

`x – 2(0.5) – 3(0.5) = 0.5`

即`x = 0.5 – 1 + 1.5 = 1`

因此，原始三个方程的解为

`x = 1, y = 2, z = 3`

## 增广矩阵程序

我们的第一个程序使用了这九个阶段的机制。我们将使用上一节中的原始三个方程。

因此，增广矩阵是我们的原始 3x4 增广矩阵，即

![$$ \left(\begin{array}{cccc}2&amp; 1&amp; -1&amp; 1\\ {}2&amp; -3&amp; 1&amp; -1\\ {}4&amp; -1&amp; 4&amp; 14\end{array}\right) $$](img/480762_1_En_8_Chapter_TeX_Equm.png)

我们将把这个矩阵预设在一个名为 `matrix[3][4]` 的 3x4 数组中。

然后，我们按照描述执行九个阶段。

代码如下所示。

```c
/* augmat2 */
/* augmented matrix 3x4 */
/* uses nine row operations for a 3 equation problem */
#define _CRT_SECURE_NO_WARNINGS
#include 
#include 
main()
{
float value, x, y, z;
float matrix[3][4];
float divisor;
int i, j;
/* Augmented matrix to be input is preset */
float matrix[3][4] = {
{2,1,-1,1},
{2,-3,1,-1},
{4,-1,4,14}
};
/* Print out the preset augmented matrix */
printf("augmented matrix is\n");
for (j = 0;j < 3;j++)
{
for (i = 0;i < 4;i++)
{
printf("matrix[%d][%d] = %f\n", j, i, matrix[j][i]);
}
}
```

我们分阶段进行。对于三个方程的解，我们将有九个阶段。

### 阶段 1
我们将第一行除以它的第一个数。

这里第一行的第一个数是 2，所以我们将整行除以 2，从

![$$ \left(\begin{array}{cccc}2&amp; 1&amp; -1&amp; 1\\ {}2&amp; -3&amp; 1&amp; -1\\ {}4&amp; -1&amp; 4&amp; 14\end{array}\right) $$](img/480762_1_En_8_Chapter_TeX_Equn.png)

开始，得到

![$$ \left(\begin{array}{cccc}1&amp; 0.5&amp; -0.5&amp; 0.5\\ {}2&amp; -3&amp; 1&amp; -1\\ {}4&amp; -1&amp; 4&amp; 14\end{array}\right) $$](img/480762_1_En_8_Chapter_TeX_Equo.png)

代码继续如下。

```c
/* Nine stages on the rows of the augmented matrix for our 3 equation problem */
/* stage 1 divide first row by (row 0 col 0 ) */
divisor = matrix[0][0];
for (i = 0;i < 4;i++)
{
matrix[0][i] = (matrix[0][i]) / divisor;
}
printf("augmented matrix after division of first row is\n");
for (j = 0;j < 3;j++)
{
printf("%f %f %f %f\n", matrix[j][0], matrix[j][1], matrix[j][2], matrix[j][3]);
}
```

### 阶段 2
我们将第二行除以第二行中的第一个数，从

![$$ \left(\begin{array}{cccc}1&amp; 0.5&amp; -0.5&amp; 0.5\\ {}2&amp; -3&amp; 1&amp; -1\\ {}4&amp; -1&amp; 4&amp; 14\end{array}\right) $$](img/480762_1_En_8_Chapter_TeX_Equp.png)

开始，得到

![$$ \left(\begin{array}{cccc}1&amp; 0.5&amp; -0.5&amp; 0.5\\ {}1&amp; -1.5&amp; 0.5&amp; -0.5\\ {}4&amp; -1&amp; 4&amp; 14\end{array}\right) $$](img/480762_1_En_8_Chapter_TeX_Equq.png)

代码继续如下。

```c
/* stage 2 divide second row by (row 1 col 0 )*/
divisor = matrix[1][0];
for (i = 0;i < 4;i++)
{
matrix[1][i] = (matrix[1][i]) / divisor;
}
printf("augmented matrix after division of second row is\n");
for (j = 0;j < 3;j++)
{
printf("%f %f %f %f\n", matrix[j][0], matrix[j][1], matrix[j][2], matrix[j][3]);
}
```

### 阶段 3
我们将第三行除以第三行中的第一个数，从

![$$ \left(\begin{array}{cccc}1&amp; 0.5&amp; -0.5&amp; 0.5\\ {}1&amp; -1.5&amp; 0.5&amp; -0.5\\ {}4&amp; -1&amp; 4&amp; 14\end{array}\right) $$](img/480762_1_En_8_Chapter_TeX_Equr.png)

开始，得到

![$$ \left(\begin{array}{cccc}1&amp; 0.5&amp; -0.5&amp; 0.5\\ {}1&amp; -1.5&amp; 0.5&amp; -0.5\\ {}1&amp; -0.25&amp; 1&amp; 3.5\end{array}\right) $$](img/480762_1_En_8_Chapter_TeX_Equs.png)

代码继续如下。

```c
/* stage 3 divide third row by (row 2 col 0 )*/
divisor = matrix[2][0];
for (i = 0;i < 4;i++)
{
matrix[2][i] = (matrix[2][i]) / divisor;
}
printf("augmented matrix after division of third row is\n");
for (j = 0;j < 3;j++)
{
printf("%f %f %f %f\n", matrix[j][0], matrix[j][1], matrix[j][2], matrix[j][3]);
}
```

现在我们希望在第一列中除了第一行保持不变外，其余行都得到零。我们通过从第二行减去第一行，然后从第三行减去第一行来实现这一点。

### 阶段 4
我们从第二行减去第一行，从以下矩阵开始：

![$$ \left(\begin{array}{cccc}1&amp; 0.5&amp; -0.5&amp; 0.5\\ {}1&amp; -1.5&amp; 0.5&amp; -0.5\\ {}1&amp; -0.25&amp; 1&amp; 3.5\end{array}\right) $$](img/480762_1_En_8_Chapter_TeX_Equt.png)

得到：

![$$ \left(\begin{array}{cccc}1&amp; 0.5&amp; -0.5&amp; 0.5\\ {}0&amp; -2&amp; 1&amp; -1\\ {}1&amp; -0.25&amp; 1&amp; 3.5\end{array}\right) $$](img/480762_1_En_8_Chapter_TeX_Equu.png)

继续编写代码如下。

## 阶段 4

从第二行减去第一行。

```
/* stage 4 subtract first row from second row */
divisor = matrix[1][0];
for (i = 0;i < 4;i++)
{
matrix[1][i] = (matrix[1][i]) - matrix[0][i];
}
printf("augmented matrix after subtraction of first row from second row is\n");
for (j = 0;j < 3;j++)
{
printf("%f %f %f %f\n", matrix[j][0], matrix[j][1], matrix[j][2], matrix[j][3]);
}
```

## 阶段 5

我们从第三行减去第一行，从以下矩阵开始：

![$$ \left(\begin{array}{cccc}1&amp; 0.5&amp; -0.5&amp; 0.5\\ {}0&amp; -2&amp; 1&amp; -1\\ {}1&amp; -0.25&amp; 1&amp; 3.5\end{array}\right) $$](img/480762_1_En_8_Chapter_TeX_Equv.png)

得到：

![$$ \left(\begin{array}{cccc}1&amp; 0.5&amp; -0.5&amp; 0.5\\ {}0&amp; -2&amp; 1&amp; -1\\ {}0&amp; -0.75&amp; 1.5&amp; 3\end{array}\right) $$](img/480762_1_En_8_Chapter_TeX_Equw.png)

继续编写代码如下。

```
/* stage 5 subtract first row from third row*/
divisor = matrix[2][0];
for (i = 0;i < 4;i++)
{
matrix[2][i] = (matrix[2][i]) - matrix[0][i];
}
printf("augmented matrix after subtraction of first row from third row is\n");
for (j = 0;j < 3;j++)
{
printf("%f %f %f %f\n", matrix[j][0], matrix[j][1], matrix[j][2], matrix[j][3]);
}
```

我们的目标是得到一个对角线为 1（从左上到右下）且 1 的下方全为零的矩阵。为了得到对角线上的下一个 1，我们将第二行除以它的第二个元素。

## 阶段 6

我们将第二行除以第二行的第二个元素，从以下矩阵开始：

![$$ \left(\begin{array}{cccc}1&amp; 0.5&amp; -0.5&amp; 0.5\\ {}0&amp; -2&amp; 1&amp; -1\\ {}0&amp; -0.75&amp; 1.5&amp; 3\end{array}\right) $$](img/480762_1_En_8_Chapter_TeX_Equx.png)

得到：

![$$ \left(\begin{array}{cccc}1&amp; 0.5&amp; -0.5&amp; 0.5\\ {}0&amp; 1&amp; -0.5&amp; 0.5\\ {}0&amp; -0.75&amp; 1.5&amp; 3\end{array}\right) $$](img/480762_1_En_8_Chapter_TeX_Equy.png)

继续编写代码如下。

```
/* stage 6 divide second row by (row 1 col 1 )*/
divisor = matrix[1][1];
for (i = 0;i < 4;i++)
{
matrix[1][i] = (matrix[1][i]) / divisor;
}
printf("augmented matrix after division of second row is\n");
for (j = 0;j < 3;j++)
{
printf("%f %f %f %f\n", matrix[j][0], matrix[j][1], matrix[j][2], matrix[j][3]);
}
```

然后对第三行执行相同的操作。

## 阶段 7

我们将第三行除以第三行的第二个元素，从以下矩阵开始：

![$$ \left(\begin{array}{cccc}1&amp; 0.5&amp; -0.5&amp; 0.5\\ {}0&amp; 1&amp; -0.5&amp; 0.5\\ {}0&amp; -0.75&amp; 1.5&amp; 3\end{array}\right) $$](img/480762_1_En_8_Chapter_TeX_Equz.png)

得到：

![$$ \left(\begin{array}{cccc}1&amp; 0.5&amp; -0.5&amp; 0.5\\ {}0&amp; 1&amp; -0.5&amp; 0.5\\ {}0&amp; 1&amp; -2&amp; -4\end{array}\right) $$](img/480762_1_En_8_Chapter_TeX_Equaa.png)

继续编写代码如下。

```
/* stage 7 divide third row by (row 2 col 1) */
divisor = matrix[2][1];
for (i = 0;i < 4;i++)
{
matrix[2][i] = (matrix[2][i]) / divisor;
}
printf("augmented matrix after division of third row is\n");
for (j = 0;j < 3;j++)
{
printf("%f %f %f %f\n", matrix[j][0], matrix[j][1], matrix[j][2], matrix[j][3]);
}
```

然后我们可以通过减法得到对角线下方的零。

## 阶段 8

我们从第三行减去第二行，从以下矩阵开始：

![$$ \left(\begin{array}{cccc}1&amp; 0.5&amp; -0.5&amp; 0.5\\ {}0&amp; 1&amp; -0.5&amp; 0.5\\ {}0&amp; 1&amp; -2&amp; -4\end{array}\right) $$](img/480762_1_En_8_Chapter_TeX_Equab.png)

得到：

![$$ \left(\begin{array}{cccc}1&amp; 0.5&amp; -0.5&amp; 0.5\\ {}0&amp; 1&amp; -0.5&amp; 0.5\\ {}0&amp; 0&amp; -1.5&amp; -4.5\end{array}\right) $$](img/480762_1_En_8_Chapter_TeX_Equac.png)

继续编写代码如下。

```
/* stage 8 subtract second row from third row*/
divisor = matrix[2][0];
for (i = 0;i < 4;i++)
{
matrix[2][i] = (matrix[2][i]) - matrix[1][i];
}
printf("augmented matrix after subtraction of second row from third row is\n");
for (j = 0;j < 3;j++)
{
printf("%f %f %f %f\n", matrix[j][0], matrix[j][1], matrix[j][2], matrix[j][3]);
}
```

最后，我们将第三行除以它的第三个元素。

## 阶段 9

我们将第三行除以它的第三个元素，从以下矩阵开始：

![$$ \left(\begin{array}{cccc}1&amp; 0.5&amp; -0.5&amp; 0.5\\ {}0&amp; 1&amp; -0.5&amp; 0.5\\ {}0&amp; 0&amp; -1.5&amp; -4.5\end{array}\right) $$](img/480762_1_En_8_Chapter_TeX_Equad.png)

得到：

![$$ \left(\begin{array}{cccc}1&amp; 0.5&amp; -0.5&amp; 0.5\\ {}0&amp; 1&amp; -0.5&amp; 0.5\\ {}0&amp; 0&amp; 1&amp; 3\end{array}\right) $$](img/480762_1_En_8_Chapter_TeX_Equae.png)

继续编写代码如下。

# 高斯消元法求解线性方程组

## 代码示例：第三行除法
```c
/* stage 9 divide third row by (row 2 col 2 )*/
divisor = matrix[2][2];
for (i = 0;i < 4;i++)
{
matrix[2][i] = (matrix[2][i]) / divisor;
}
printf("augmented matrix after division of third row is\n");
for (j = 0;j < 3;j++)
{
printf("%f %f %f %f\n", matrix[j][0], matrix[j][1], matrix[j][2], matrix[j][3]);
}
```
如果我们现在回想一下，我们的增广矩阵仅仅代表了我们经过变换后的原始三个方程。

从
![$$ \left(\begin{array}{cccc}2&amp; 1&amp; -1&amp; 1\\ {}2&amp; -3&amp; -1&amp; -1\\ {}4&amp; -1&amp; 4&amp; 14\end{array}\right) $$](img/480762_1_En_8_Chapter_TeX_Equaf.png)
到
![$$ \left(\begin{array}{cccc}1&amp; 0.5&amp; -0.5&amp; 0.5\\ {}0&amp; 1&amp; -0.5&amp; 0.5\\ {}0&amp; 0&amp; 1&amp; 3\end{array}\right) $$](img/480762_1_En_8_Chapter_TeX_Equag.png)
因此我们可以将原始方程重写为：
x + 0.5y – 0.5 z = 0.5
y – 0.5z = 0.5
z = 3

## 计算并输出结果
继续编写代码如下。
```c
/* Print out x,y and z solutions */
z = matrix[2][3];
y = matrix[1][3] - z * matrix[1][2];
x = matrix[0][3] - y * matrix[0][1] - z * matrix[0][2];
printf("x = %f y= %f z = %f", x, y, z);
}
```
如果你创建并运行这个程序，你应该会得到与我们手动计算相同的解。该程序会在九个阶段中的每个阶段之后打印出增广矩阵，以便你可以检查它是否在执行正确的操作。

## 函数化与完整程序
由于我们的除法和减法阶段是相似的，我们可以为每个操作编写一个单独的函数，并根据需要调用它们，而不是为每个阶段编写单独的代码。下一个程序展示了这些过程（`funcdivide` 和 `funcsubtract`）。该程序还允许你自己输入增广矩阵，而不是使用预设的矩阵。程序会在其运行过程中的不同点打印出增广矩阵。如果你愿意，可以注释掉这些打印语句。

```c
/* augmat17A */
/* 增广矩阵 3x4 */
/* 完整程序 */
/*  */
#define _CRT_SECURE_NO_WARNINGS
#include 
#include 
void funcdivide(int first, int second, int count);
void funcsubtract(int first, int second, int count);
double matrix[12][13];
double divisor;
int i;
main()
{
double element, x, y, z;
int i, j, n;
n = 3; /* 本程序仅适用于 3x3 方阵 */
printf("方阵大小为 %d", n);
/* 输入你自己的 3x4 增广矩阵 */
printf("请输入增广矩阵的数据 \n");
for (j = 0;j < n;j++)
{
printf("第 %d 行 ", j);
for (i = 0;i < n + 1;i++)
{
printf("请输入 x\n");
scanf("%lf", &element);
matrix[j][i] = element;
}
}
printf("增广矩阵为\n");
for (j = 0;j < n;j++)
{
for (i = 0;i < n + 1;i++)
{
printf("matrix[%d][%d] = %lf\n", j, i, matrix[j][i]);
}
}
/*     执行 9 个阶段，以求得增广矩阵的行简化形式。*/
/*     除法阶段在 funcdivide 中完成 */
/*     减法阶段在 funcsubtract 中完成 */
```

## 函数调用说明
我们的除法和减法函数在以下代码中被调用。对于除法函数（`funcdivide`），调用时包含三个参数。第一个参数指定执行除法的行号。第一个和第二个参数共同指定除数所在的行号和列号。最后一个参数是我们九个阶段中的阶段编号，在测试过程中，如果你打印每个阶段的结果，可以用它来标识当前阶段。因此，调用 `funcdivide(0,1,2)` 意味着：我们正在对第 0 行（第一个参数）执行除法，除数是第 0 行第 1 列的元素（第一和第二个参数），并且当前是阶段 2（第三个参数）。
对于减法函数（`funcsubtract`），第一个参数是被减的行，第二个参数是减去的行，第三个参数是我们九个阶段中的阶段编号。因此，调用 `funcsubtract(0,1,2)` 意味着：我们将从第 0 行中减去第 1 行，并且当前是阶段 2。
本程序的后续代码如下。
```c
/* 对于 funcsubtract 函数 ...... */
/* 第一个和第二个参数指代参与运算的行 */
/* 对于 funcdivide 函数 ...... */
/* 第一个和第二个参数指代除数所在的行和列 */
/* 第三个参数是我们阶段 1-9 方法中的阶段编号 */
/* 阶段编号可以在函数末尾打印出来 */
/* 以便你监控进度 */
funcdivide(0, 0, 1);      /* 阶段 1 – 用第 0 行第 0 列的除数除第 0 行 */
funcdivide(1, 0, 2);      /* 阶段 2 – 用第 1 行第 0 列的除数除第 1 行 */
funcdivide(2, 0, 3);      /* 阶段 3 – 用第 2 行第 0 列的除数除第 2 行 */
funcsubtract(1, 0, 4);    /* 阶段 4 – 从第 1 行减去第 0 行 */
funcsubtract(2, 0, 5);    /* 阶段 5 – 从第 2 行减去第 0 行 */
funcdivide(1, 1, 6);      /* 阶段 6 – 用第 1 行第 1 列的除数除第 1 行 */
funcdivide(2, 1, 7);      /* 阶段 7 – 用第 2 行第 1 列的除数除第 2 行 */
funcsubtract(2, 1, 8);    /* 阶段 8 – 从第 2 行减去第 1 行 */
funcdivide(2, 2, 9);      /* 阶段 9 – 用第 2 行第 2 列的除数除第 2 行 */
/* 计算并打印结果 */
z = matrix[2][3];
y = matrix[1][3] - z * matrix[1][2];
x = matrix[0][3] - y * matrix[0][1] - z * matrix[0][2];
printf("x = %f y= %f z = %f", x, y, z);
}
void funcdivide(int first, int second, int count)
{
/* 将第 "first" 行中的每个元素除以元素 [first][second] */
int i, j;
divisor = matrix[first][second];
for (i = 0;i < 4;i++)
{
matrix[first][i] = matrix[first][i] / divisor;
}
printf("第 %d 次操作后的增广矩阵为\n", count);
for (j = 0;j < 3;j++)
{
printf("%lf %lf %lf %lf\n", matrix[j][0], matrix[j][1], matrix[j][2], matrix[j][3]);
}
}
void funcsubtract(int first, int second, int count)
{
/* 从第 "first" 行中减去第 "second" 行 */
int i, j;
for (i = 0;i < 4;i++)
{
matrix[first][i] = (matrix[first][i]) - matrix[second][i];
}
printf("第 %d 次操作后的增广矩阵为\n", count);
for (j = 0;j < 3;j++)
{
printf("%lf %lf %lf %lf\n", matrix[j][0], matrix[j][1], matrix[j][2], matrix[j][3]);
}
}
```

最后两个程序处理的是 3x4 的增广矩阵。在下面的程序中，你可以输入 3x4、4x5 或 5x6 的增广矩阵。程序会提示你选择输入哪一种。

该程序还设置了 `for` 循环来调用 `funcdivide` 和 `funcsubtract` 函数。对于 4x5 和 5x6 矩阵，除法和减法的阶段会超过九个。这里，我们使用基于增广矩阵行数和列数值作为限制条件的 `for` 循环。

```
/* augmat18 */
/* 适用于 3、4 或 5 个方程的增广矩阵 */
/* 调用行除法和行减法函数 */
#define _CRT_SECURE_NO_WARNINGS
#include 
#include 
void funcdivide(int first, int second, int count);
void funcsubtract(int first, int second, int count);
double matrix[12][13];
double divisor;
int i,j, row, col;
main()
{
double value, x, y, z, a, b, c, d, e;
int i,  k, n, count;
/* 输入增广矩阵的数据 - 每次一个元素 */
printf("请输入行/列数（仅限 3x3、4x4、5x5 方阵）");
scanf("%d", &n);
printf("方阵大小为 %d", n);
row = n;
col = n + 1;
for (j = 0;j < n;j++)
{
printf("第 %d 行 ", j);
for (i = 0;i < n + 1;i++)
{
printf("请输入 x\n");
scanf("%lf", &value);
matrix[j][i] = value;
}
}
/* 打印输入的矩阵 */
printf("增广矩阵为\n");
for (j = 0;j < n;j++)
{
for (i = 0;i < n + 1;i++)
{
printf("matrix[%d][%d] = %lf\n", j, i, matrix[j][i]);
}
}
```

对于我们的 3x4 增广矩阵，我们需要进行九次除法和减法操作。对于一个 4x5 的增广矩阵，我们需要进行 16 次操作；对于一个 5x6 的增广矩阵，则需要 25 次操作。与其像之前的程序那样列出所有这些调用，我们可以通过两个嵌套的 `for` 循环来调用它们。这将在下面的代码中展示。您可以通过为 `row` 和 `col` 代入适当的值来验证是否调用了正确的次数。该代码可以针对任何阶数的矩阵进行测试，例如 6x7、7x8 等，最大不超过您在程序中定义的变量 `matrix` 的大小。我们在此使用的最大矩阵是 12x13，但如果您想求解超过 12 个联立方程，只需修改 `matrix` 的定义即可。

代码继续如下。

```
/* 执行各阶段操作，以找到增广矩阵的行简化形式。*/
/* 除法阶段在 funcdivide 中完成 */
/* 减法阶段在 funcsubtract 中完成 */
count = 0;
for (i = 0;i < col;i++)
{
for (k = i;k < row;k++)
{
count = count + 1;
funcdivide(k, i, count);
}
for (j = i + 1;j < row;j++)
{
count = count + 1;
funcsubtract(j, i, count);
}
}
/* 根据方程数量打印答案 */
if (n == 3)
{
/* 3x3 矩阵 */
z = matrix[2][3];
y = matrix[1][3] - z * matrix[1][2];
x = matrix[0][3] - y * matrix[0][1] - z * matrix[0][2];
printf("x = %f y= %f z = %f", x, y, z);
}
if (n == 4)
{
/* 4x4 矩阵 */
d = matrix[3][4];
c = matrix[2][4] - d * matrix[2][3];
b = matrix[1][4] - c * matrix[1][2] - d * matrix[1][3];
a = matrix[0][4] - b * matrix[0][1] - c * matrix[0][2] - d * matrix[0][3];
printf("a = %lf b= %lf c = %lf d = %lf", a, b, c, d);
}
if (n == 5)
{
/* 5x5 矩阵 */
e = matrix[4][5];
d = matrix[3][5] - e * matrix[3][4];
c = matrix[2][5] - d * matrix[2][3] - e * matrix[2][4];
b = matrix[1][5] - c * matrix[1][2] - d * matrix[1][3] - e * matrix[1][4];
a = matrix[0][5] - b * matrix[0][1] - c * matrix[0][2] - d * matrix[0][3] - e * matrix[0][4];
printf("a = %lf b= %lf c = %lf d = %lf e = %lf", a, b, c, d, e);
}
}
/* 对一行执行除法的函数 */
void funcdivide(int first, int second, int count)
{
int i, j;
divisor = matrix[first][second];
for (i = 0;i < col;i++)
{
matrix[first][i] = matrix[first][i] / divisor;
}
/* 以下几行已被注释掉。您可以使用它们在每个阶段显示矩阵以进行测试 */
/* printf 中的项数将随矩阵大小而变化 */
/*
printf("augmented matrix after %d operation is\n",count);
for(j=0;j<row;j++)
{
printf("%lf %lf %lf %lf\n",matrix[j][0],matrix[j][1],matrix[j][2],matrix[j][3]);
}
*/
}
/* 从另一行中减去一行的函数 */
void funcsubtract(int first, int second, int count)
{
int i, j;
for (i = 0;i < col;i++)
{
matrix[first][i] = (matrix[first][i]) - matrix[second][i];
}
/* 以下几行已被注释掉。您可以使用它们在每个阶段显示矩阵以进行测试 */
/* printf 中的项数将随矩阵大小而变化 */
/*
printf("augmented matrix after %d operation is\n",count);
for(j=0;j<row;j++)
{
printf("%lf %lf %lf %lf\n",matrix[j][0],matrix[j][1],matrix[j][2],matrix[j][3]);
}
*/
}
```

用以下增广矩阵测试上述程序。这里有一个 3x4、一个 4x5 和一个 5x6 的矩阵。

![$$ \left(\begin{array}{cccc}2&amp; 3&amp; -4&amp; -4\\ {}3&amp; -2&amp; 5&amp; 14\\ {}4&amp; 5&amp; -6&amp; -4\end{array}\right) $$](img/480762_1_En_8_Chapter_TeX_Equah.png)

您的答案应为 a=1, b=2, c=3。

![$$ \left(\begin{array}{ccccc}4&amp; 3&amp; 2&amp; 1&amp; 20\\ {}5&amp; 4&amp; -3&amp; -2&amp; -4\\ {}6&amp; 5&amp; -5&amp; -3&amp; -11\\ {}7&amp; 7&amp; -7&amp; -5&amp; -20\end{array}\right) $$](img/480762_1_En_8_Chapter_TeX_Equai.png)

您的答案应为 a=1, b=2, c=3, d=4。

![$$ \left(\begin{array}{cccccc}5&amp; 3&amp; -2&amp; 1&amp; -7&amp; -26\\ {}2&amp; -5&amp; 3&amp; -2&amp; 4&amp; 13\\ {}3&amp; -2&amp; 5&amp; -7&amp; 2&amp; -4\\ {}4&amp; 1&amp; 3&amp; -4&amp; -3&amp; -16\\ {}2&amp; 4&amp; 4&amp; -5&amp; -5&amp; -23\end{array}\right) $$](img/480762_1_En_8_Chapter_TeX_Equaj.png)

答案应为 a=1, b=2, c=3, d=4, e=5。

然后尝试这个。

![$$ \left(\begin{array}{ccccc}2&amp; 3&amp; -6&amp; 5&amp; 10\\ {}4&amp; 6&amp; -5&amp; -3&amp; -11\\ {}4&amp; 5&amp; -6&amp; 2&amp; 4\\ {}3&amp; 2&amp; 5&amp; -7&amp; -6\end{array}\right) $$](img/480762_1_En_8_Chapter_TeX_Equak.png)

这个增广矩阵应该会产生一个错误。这是该技术的一个问题。在对行和列进行操作时，可能会遇到某个元素变为零的情况。例如，如果在某个减法过程中，你用 2 减去 2，那么该元素就会变成零。如果随后执行除法函数并尝试除以零，就会出错。这通常是一个 INF 错误（因为任何非零数除以零都会得到无穷大）。

我们必须添加一些额外的代码来检查这种情况。一种处理方法是交换整行与其下一行。然后，当你再次进行除法时，会遇到同样的问题，所以再次交换。最终，包含零的行会成为最后一行。你可以将其检测为零，然后不进行除法。

下图说明了这个过程。

这里我们的方程是

2a + 2b + c = 9

3a + 3b – c = 6

5a – 5b + c = –2

所以我们的 3x4 增广矩阵是

![$$ \left(\begin{array}{cccc}2&amp; 2&amp; 1&amp; 9\\ {}3&amp; 3&amp; -1&amp; 6\\ {}5&amp; -5&amp; 1&amp; -2\end{array}\right) $$](img/480762_1_En_8_Chapter_TeX_Equal.png)

经过我们的九个阶段，我们首先将每一行除以该行的第一个元素，得到

![$$ \left(\begin{array}{l}1\kern3.25em 1\kern4em 1/2\kern3em 9/2\\ {}1\kern3.25em 1\kern2.75em -1/3\kern3em 6/3\\ {}1\kern2em -1\kern3.75em \frac{1}{5}\kern3.25em -2/5\end{array}\right)=\left(\begin{array}{l}1\kern3em 1\kern3em 0.5\kern3.25em 4.5\\ {}1\kern3em 1\kern1.75em -0.3\kern3.5em 2\\ {}1\kern1.75em -1\kern3em 0.2\kern2.25em -0.4\end{array}\right) $$](img/480762_1_En_8_Chapter_TeX_Equam.png)

然后我们从第二行和第三行中减去第一行，得到

![$$ \left(\begin{array}{l}1\kern3.5em 1\kern5.25em 1/2\kern6.25em 9/2\\ {}0\kern3em 0\kern3.25em \left(-\frac{1}{3}-\frac{1}{2}\right)\kern2.5em \left(\frac{6}{3}-\frac{9}{2}\right)\\ {}0\kern1.75em -2\kern4.25em \left(\frac{1}{5}-\frac{1}{2}\right)\kern1.5em \left(-\frac{2}{5}-\frac{9}{2}\right)\end{array}\right)=\left(\begin{array}{l}1\kern2.75em 1\kern2.875em 0.5\kern4em 4.5\\ {}0\kern2.25em 0\kern1.75em -0.83\kern1.75em -2.5\\ {}0\kern1em -2\kern1.5em -0.3\kern2.75em -4.9\end{array}\right) $$](img/480762_1_En_8_Chapter_TeX_Equan.png)

这就是我们遇到障碍的地方。下一步要求将每一行除以该行的第二个元素，但在第二行中，这个元素是零——这会导致程序崩溃。因此，我们交换第 2 行和第 3 行，得到

![$$ \left(\begin{array}{l}1\kern2.5em 1\kern3em 1/2\kern6.75em 9/2\ \\ {}0\kern1em -2\kern2.25em \left(\frac{1}{5}-\frac{1}{2}\right)\kern2.25em \left(-\frac{2}{5}-\frac{9}{2}\right)\\ {}0\kern2em 0\kern2.75em \left(-\frac{1}{3}-\frac{1}{2}\right)\kern1.75em \left(\frac{6}{3}-\frac{9}{2}\right)\end{array}\right)=\left(\begin{array}{l}1\kern3.25em 1\kern3.25em 0.5\kern3.25em 4.5\\ {}0\kern1.75em -2\kern1.75em -0.3\kern2em -4.9\\ {}0\kern3em 0\kern1.875em -0.83\kern1.25em -2.5\end{array}\right) $$](img/480762_1_En_8_Chapter_TeX_Equao.png)

现在，第二行的第二个元素是 -2，所以我们用它来除，得到

![$$ \left(\begin{array}{l}1\kern2em 1\kern8.5em 1/2\kern4.25em 9/2\\ {}0\kern1.75em 1\kern2.75em \left(\frac{1}{5}-\frac{1}{2}\right)/-2\kern2.5em \left(-\frac{2}{5}-\frac{9}{2}\right)/-2\\ {}0\kern1.5em 0\kern4.75em \left(-\frac{1}{3}-\frac{1}{2}\right)\kern3.5em \left(\frac{6}{3}-\frac{9}{2}\right)\end{array}\right)=\left(\begin{array}{l}1\kern2em 1\kern3.125em 0.5\kern3.375em 4.5\\ {}0\kern1.75em 1\kern3.25em 0.15\kern2.375em 2.45\\ {}0\kern1.625em 0\kern1.875em -0.83\kern1em -2.5\end{array}\right) $$](img/480762_1_En_8_Chapter_TeX_Equap.png)

最后，我们将第三行除以它的第三个元素，得到

![$$ \left(\begin{array}{l}1\kern2.25em 1\kern2.75em 0.5\kern2.5em 4.5\\ {}0\kern2em 1\kern2.75em 0.15\kern1.625em 2.45\\ {}0\kern1.75em 0\kern2.75em 1\kern4em 3\end{array}\right) $$](img/480762_1_En_8_Chapter_TeX_Equaq.png)

至此，我们完成了整个机制。我们可以利用上述增广矩阵重写原始方程，得到

1a + 1b + 0.5c = 4.5

1b + 0.15c = 2.45

1c = 3

由于第三个方程告诉我们 c = 3，我们可以将其代入第二个方程，得到

b + 0.15*3 = 2.45

即 b = 2.45 – 0.45

即 b = 2

现在，我们将 b 和 c 的值代入第一个方程，得到

a + 2 + 0.5*3 = 4.5

即 a = 4.5 – 2 – 1.5

即 a = 1

因此，我们的答案是 a = 1，b = 2，c = 3。

下面的代码包含了对除零情况的检查。它位于`funcdivide`函数中，并在交换机制中使用了数组 `swopmatrix`。

# 增广矩阵求解程序 (`augmat18`)

本程序用于求解 3x3、4x4 或 5x5 线性方程组的增广矩阵。它调用行除法和行减法函数，并能捕获可能导致程序崩溃的零值情况。

```c
/* augmat18 */
/* 用于 3、4 或 5 个方程的增广矩阵 */
/* 调用行除法和行减法函数 */
/* 捕获会导致程序崩溃的零值情况（3x3、4x4 和 5x5 矩阵） */
#define _CRT_SECURE_NO_WARNINGS
#include <stdio.h>
#include <math.h>
```

## 全局变量与函数声明

```c
void funcdivide(int first, int second, int count);
void funcsubtract(int first, int second, int count);
double matrix[12][13];
double divisor;
int i, row, col;
```

## 主函数 `main()`

```c
main()
{
    double value, x, y, z, a, b, c, d, e;
    int i, j, k, n, count;
    /* 输入增广矩阵的数据 - 一次输入一个元素 */
    printf("输入行/列数（仅限方阵 3x3 4x4 5x5）");
    scanf("%d", &n);
    printf("方阵大小为 %d", n);
    row = n;
    col = n + 1;
    for (j = 0;j < n;j++)
    {
        printf("第 %d 行 ", j);
        for (i = 0;i < n + 1;i++)
        {
            printf("输入 x\n");
            scanf("%lf", &value);
            matrix[j][i] = value;
        }
    }
    /* 打印输入的矩阵 */
    printf("增广矩阵为\n");
    for (j = 0;j < n;j++)
    {
        for (i = 0;i < n + 1;i++)
        {
            printf("matrix[%d][%d] = %lf\n", j, i, matrix[j][i]);
        }
    }
    /* 计算矩阵的行简化形式 */
    /* 将每行的首元素设为 1 */
    /* 执行行减法 */
    count = 0;
    for (i = 0;i < col;i++)
    {
        for (k = i;k < row;k++)
        {
            count = count + 1;
            funcdivide(k, i, count);
        }
        for (j = i + 1;j < row;j++)
        {
            count = count + 1;
            funcsubtract(j, i, count);
        }
    }
    /* 根据方程数量输出答案 */
    if (n == 3)
    {
        z = matrix[2][3];
        y = matrix[1][3] - z * matrix[1][2];
        x = matrix[0][3] - y * matrix[0][1] - z * matrix[0][2];
        printf("x = %f y= %f z = %f", x, y, z);
    }
    if (n == 4)
    {
        d = matrix[3][4];
        c = matrix[2][4] - d * matrix[2][3];
        b = matrix[1][4] - c * matrix[1][2] - d * matrix[1][3];
        a = matrix[0][4] - b * matrix[0][1] - c * matrix[0][2] - d * matrix[0][3];
        printf("a = %lf b= %lf c = %lf d = %lf", a, b, c, d);
    }
    if (n == 5)
    {
        e = matrix[4][5];
        d = matrix[3][5] - e * matrix[3][4];
        c = matrix[2][5] - d * matrix[2][3] - e * matrix[2][4];
        b = matrix[1][5] - c * matrix[1][2] - d * matrix[1][3] - e * matrix[1][4];
        a = matrix[0][5] - b * matrix[0][1] - c * matrix[0][2] - d * matrix[0][3] - e * matrix[0][4];
        printf("a = %lf b= %lf c = %lf d = %lf e = %lf", a, b, c, d, e);
    }
}
```

## 函数 `funcdivide()`

对一行执行除法的函数。

```c
void funcdivide(int first, int second, int count)
{
    int i, j;
    double swopmatrix[12][13];
a1:divisor = matrix[first][second];
    printf("除数为 %lf \n", divisor);
    if (divisor == 0.0 && first != row - 1)    /* 检查除数是否为零（如果是最后一行则不尝试交换） */
    {
        /* 除数为零，因此将该行与下一行交换 */
        for (i = 0;i < col;i++)
        {
            swopmatrix[0][i] = matrix[first][i];
        }
        for (i = 0;i < col;i++)
        {
            matrix[first][i] = matrix[first + 1][i];
        }
        for (i = 0;i < col;i++)
        {
            matrix[first + 1][i] = swopmatrix[0][i];
        }
        /* 以下几行被注释掉了。您可以在测试时使用它们来显示每个阶段的矩阵 */
        /* printf 中的项数将根据矩阵大小而变化 */
        /*
        printf("交换操作后的增广矩阵为\n");
        for(j=0;j<row;j++)
        {
            if(row == 3)
                printf("%lf %lf %lf %lf\n",matrix[j][0],matrix[j][1],matrix[j][2],matrix[j][3]);
            else if(row == 4)
                printf("%lf %lf %lf %lf %lf\n",matrix[j][0],matrix[j][1],matrix[j][2],matrix[j][3],matrix[j][4]);
            else
                printf("%lf %lf %lf %lf %lf %lf\n",matrix[j][0],matrix[j][1],matrix[j][2],matrix[j][3],matrix[j][4],matrix[j][5]);
        }
        */
        divisor = matrix[first][second];
        goto a1; /* 检查下一个元素是否也是零除数 */
    }
    if (divisor == 0.0 && first == row - 1)
    {
        /* 检查最后一行是否除数为零 */
        printf("忽略零除数\n");
    }
    else
        for (i = second;i < col;i++)
        {
            matrix[first][i] = matrix[first][i] / divisor;
        }
    printf("第 %d 次操作后的增广矩阵为\n", count);
    for (j = 0;j < row;j++)
    {
        if (row == 3)
            printf("%lf %lf %lf %lf\n", matrix[j][0], matrix[j][1], matrix[j][2], matrix[j][3]);
        else if (row == 4)
            printf("%lf %lf %lf %lf %lf\n", matrix[j][0], matrix[j][1], matrix[j][2], matrix[j][3], matrix[j][4]);
        else
            printf("%lf %lf %lf %lf %lf %lf\n", matrix[j][0], matrix[j][1], matrix[j][2], matrix[j][3], matrix[j][4], matrix[j][5]);
    }
}
```

## 函数 `funcsubtract()`

对一行执行减法的函数。

```c
void funcsubtract(int first, int second, int count)
{
    int i, j;
    if (matrix[first][second] != 0.000000) /* 检查是否已交换行 */
        for (i = second;i < col;i++)
        {
            matrix[first][i] = (matrix[first][i]) - matrix[second][i];
        }
    /* 以下几行被注释掉了。您可以在测试时使用它们来显示每个阶段的矩阵 */
    /* printf 中的项数将根据矩阵大小而变化 */
    /*
    printf("第 %d 次操作后的增广矩阵为\n",count);
    for(j=0;j<row;j++)
    {
        if(row == 3)
            printf("%lf %lf %lf %lf\n",matrix[j][0],matrix[j][1],matrix[j][2],matrix[j][3]);
        else if(row == 4)
            printf("%lf %lf %lf %lf %lf\n",matrix[j][0],matrix[j][1],matrix[j][2],matrix[j][3],matrix[j][4]);
        else
            printf("%lf %lf %lf %lf %lf %lf\n",matrix[j][0],matrix[j][1],matrix[j][2],matrix[j][3],matrix[j][4],matrix[j][5]);
    }
    */
}
```

用之前程序运行失败的增广矩阵来测试这段代码。你应该会得到答案 `a=1, b=2, c=3, d=4`。

## 十二元联立方程组

到目前为止的程序都是为了说明增广矩阵行简化过程的工作原理。这项技术的意义在于求解大规模的联立方程组。

其局限性实际上仅由计算机允许的变量大小决定。我们在此处的程序中设定了求解十二元联立方程组的限制。这是由程序中的 `matrix[12][13]` 定义决定的，它将我们的增广矩阵限制为 12 行 13 列。

以下是我们要求解的十二元联立方程组的增广矩阵。

![../images/480762_1_En_8_Chapter/480762_1_En_8_Figa_HTML.jpg](img/480762_1_En_8_Figa_HTML.jpg)

以下是我们可用来执行此操作的程序。我们预先设定矩阵并将其复制到数组 “matrix” 中。

```
/* augmat19C*/
/* 12 个方程的增广矩阵 */
/* 预设 12x13 增广矩阵 */
/* 调用行除法和行减法函数      */
/* 捕获会导致程序崩溃的零值情况  */
#include 
#include 
#include 
void funcdivide(int first,int second,int count);
void funcsubtract(int first,int second,int count);
double matrix[12][13];
double divisor;
int i,row,col,rw,cl;
main()
{
double solution[12];
int i,j,k,n,count;
double inmat[12][13]={
{2.6,3.1,7.4,0.6,9.3,4.9,3.4,8.7,0.2,3.6,7.7,3.9,394.125},
{4.9,9.3,0.6,7.4,3.1,2.6,0.3,6.3,5.1,4.9,9.1,0.6,360.703},
{8.3,8.8,5.2,2.7,0.8,1.3,8.5,7.6,6.2,4.1,0.4,1.2,324.618},
{1.3,0.4,2.3,5.8,8.1,6.3,6.3,5.1,9.2,6.6,1.3,2.3,414.999},
{9.7,6.8,3.9,0.4,6.7,4.1,7.1,6.3,5.5,4.1,1.7,3.1,366.599},
{7.3,5.8,6.1,2.7,9.2,1.8,4.2,5.2,7.1,3.7,2.9,2.6,364.771},
{9.2,7.3,9.3,2.4,3.6,1.2,2.6,3.7,6.2,2.7,3.1,0.2,273.245},
{8.6,8.4,8.7,6.8,3.9,4.3,3.8,4.6,5.3,6.5,2.6,0.5,359.206},
{9.4,9.3,7.1,7.3,2.4,3.1,9.2,8.3,7.1,6.7,4.1,1.3,463.157},
{7.2,6.8,7.6,3.5,3.1,2.5,3.9,7.6,8.3,8.5,5.2,2.1,445.064},
{6.9,9.9,8.4,7.7,4.1,3.8,8.2,9.7,6.5,7.7,1.3,1.8,465.479},
{5.9,8.1,6.8,4.6,1.6,2.2,7.9,6.4,8.5,5.9,0.6,1.6,377.258}
};
/* 使用预设数组 */
n=12;/* 设置矩阵为 12x12 */
/* 将预设数组复制到输出数组 */
for(i=0;i<12;i++)
{
for(j=0;j<13;j++)
{
matrix[i][j]=inmat[i][j];
}
}
/* 打印预设矩阵 */
printf("增广矩阵为\n");
for(j=0;j<n;j++)
{
for(i=0;i<n+1;i++)
{
printf("matrix[%d][%d] = %lf\n",j,i,matrix[j][i]);
}
}
row=n; /* 行数 */
col=n+1; /* 列数 */
/* 调用函数。一个函数用于将某行除以该行的某个元素 */
/* 另一个函数用于将一行减去另一行 */
count=0;
for(i=0;i<col;i++)
{
for(k=i;k<row;k++)
{
count=count+1;
funcdivide(k,i,count);
}
for(j=i+1;j<row;j++)
{
count=count+1;
funcsubtract(j,i,count);
}
}
/* 从化简后的增广矩阵计算解 */
rw=n-1;
cl=n;
solution[rw]=matrix[rw][cl];
for(i=1;i<=cl;i++)
{
solution[rw-i]=matrix[rw-i][cl];
j=rw;
for(k=0;k<=i;k++)
{
solution[rw-i]=solution[rw-i]-matrix[rw-i][rw-i+1+k]*solution[rw-i+1+k];
j=j-1;
}
}
printf("解\n");
for(i=0;i<=rw;i++)
{
printf("\n x%d = %lf",i+1, solution[i]);
}
}
/* 对某行执行除法的函数 */
void funcdivide(int first,int second,int count)
{
int i,j;
double swopmatrix[12][13];
a1:divisor=matrix[first][second];
if(divisor == 0.0 && first != row-1)    /* 检查除数是否为零（如果是最后一行则不尝试交换） */
{
/* 除数为零，因此将该行与下一行交换 */
for(i=0;i<col;i++)
{
swopmatrix[0][i]=matrix[first][i];
}
for(i=0;i<col;i++)
{
matrix[first][i]=matrix[first+1][i];
}
for(i=0;i<col;i++)
{
matrix[first+1][i]=swopmatrix[0][i];
}
printf("交换操作后的增广矩阵为\n");
for(j=0;j<row;j++)
{
if(row == 3)
printf("%lf %lf %lf %lf\n",matrix[j][0],matrix[j][1],matrix[j][2],matrix[j][3]);
else if(row == 4)
printf("%lf %lf %lf %lf %lf\n",matrix[j][0],matrix[j][1],matrix[j][2],matrix[j][3],matrix[j][4]);
else
printf("%lf %lf %lf %lf %lf %lf\n",matrix[j][0],matrix[j][1],matrix[j][2],matrix[j][3],matrix[j][4],matrix[j][5]);
}
divisor=matrix[first][second];
goto a1; /* 检查下一个元素是否也为零除数 */
}
if(divisor == 0.0 && first == row-1)
{
/* 检查最后一行是否除数为零 */
printf("忽略零除数\n");
}else
for(i=second;i<col;i++)
{
matrix[first][i]=matrix[first][i]/divisor;
}
/* 以下几行被注释掉了。你可以用它们在每个阶段显示矩阵以进行测试 */
/* printf 中的项数会随矩阵大小而变化 */
/* printf("第%d 次操作后的增广矩阵为\n",count);
for(j=0;j<row;j++)
{
printf("%lf %lf %lf %lf %lf %lf %lf\n",matrix[j][0],matrix[j][1],matrix[j][2],matrix[j][3],matrix[j][4],matrix[j][5],matrix[j][6]);
}
*/
}
/* 对一行执行减去另一行的函数 */
void funcsubtract(int first,int second,int count)
{
int i;
for(i=0;i<col;i++)
{
matrix[first][i]=(matrix[first][i])-matrix[second][i];
}
/* 以下几行被注释掉了。你可以用它们在每个阶段显示矩阵以进行测试 */
/* printf 中的项数会随矩阵大小而变化 */
/*
printf("第%d 次操作后的增广矩阵为\n",count);
for(j=0;j<row;j++)
{
printf("%lf %lf %lf %lf %lf %lf %lf\n",matrix[j][0],matrix[j][1],matrix[j][2],matrix[j][3],matrix[j][4],matrix[j][5],matrix[j][6]);
}
*/
}
```

如果你运行这个程序，应该会得到以下结果：

```
X1 = 1.1
X2 = 2.2
```

`X3` = 3.3

`X4` = 4.4

`X5` = 5.5

`X6` = 6.6

`X7` = 7.7

`X8` = 8.8

`X9` = 9.9

`X10` = 10.10

`X11` = 11.11

`X12` = 12.12

在各种应用中，你可以从文件中读取数据，例如前面增广矩阵的数据。下一章将涉及文件操作，并给出如何读取这些数据的示例。你也可以在程序中使用预设数组来存放数据。

在本章的最后一个程序中，程序允许你选择手动输入数据或使用预设数组。

像下面程序中所用的预设数组在软件中很常见。

# augmat25

## 功能描述

用于最多 12 个方程的增广矩阵。调用行除法和行减法函数，捕获可能导致程序崩溃的零元素情况。可使用预设数组或手动输入数据。

```c
/* augmat25 */
/* 用于最多 12 个方程的增广矩阵 */
/* 调用行除法和行减法函数      */
/* 捕获可能导致程序崩溃的零元素情况  */
/* 预设增广矩阵数组 */
/* 可使用预设数组或手动输入数据 */
#define _CRT_SECURE_NO_WARNINGS
#include <stdio.h>
#include <math.h>
#include <stdlib.h>
struct record
{
    double matrix[12][13];
};
void funcdivide(int first, int second, int count);
void funcsubtract(int first, int second, int count);
double matrix[12][13];
double divisor;
int i, row, col, rw, cl;
main()
{
    double value;
    double solution[12];
    int j, k, /*m,*/ n, count;
    int pr;
    double inmat[12][13] = {
        {2.6,3.1,7.4,0.6,9.3,4.9,3.4,8.7,0.2,3.6,7.7,3.9,394.125},
        {4.9,9.3,0.6,7.4,3.1,2.6,0.3,6.3,5.1,4.9,9.1,0.6,360.703},
        {8.3,8.8,5.2,2.7,0.8,1.3,8.5,7.6,6.2,4.1,0.4,1.2,324.618},
        {1.3,0.4,2.3,5.8,8.1,6.3,6.3,5.1,9.2,6.6,1.3,2.3,414.999},
        {9.7,6.8,3.9,0.4,6.7,4.1,7.1,6.3,5.5,4.1,1.7,3.1,366.599},
        {7.3,5.8,6.1,2.7,9.2,1.8,4.2,5.2,7.1,3.7,2.9,2.6,364.771},
        {9.2,7.3,9.3,2.4,3.6,1.2,2.6,3.7,6.2,2.7,3.1,0.2,273.245},
        {8.6,8.4,8.7,6.8,3.9,4.3,3.8,4.6,5.3,6.5,2.6,0.5,359.206},
        {9.4,9.3,7.1,7.3,2.4,3.1,9.2,8.3,7.1,6.7,4.1,1.3,463.157},
        {7.2,6.8,7.6,3.5,3.1,2.5,3.9,7.6,8.3,8.5,5.2,2.1,445.064},
        {6.9,9.9,8.4,7.7,4.1,3.8,8.2,9.7,6.5,7.7,1.3,1.8,465.479},
        {5.9,8.1,6.8,4.6,1.6,2.2,7.9,6.4,8.5,5.9,0.6,1.6,377.258}
    };
    printf("请输入 1 或 2（1=使用预设矩阵，2=手动输入矩阵）");
    scanf("%d", &pr);
    if (pr == 2)
    {
        /* 手动输入数据 */
        printf("请输入行/列数（仅限最多 12 行的方阵）");
        scanf("%d", &n);
        printf("方阵大小为 %d", n);
        row = n;
        col = n + 1;
        for (j = 0;j < n;j++)
        {
            printf("第 %d 行 ", j);
            for (i = 0;i < n + 1;i++)
            {
                printf("请输入 x\n");
                scanf("%lf", &value);
                matrix[j][i] = value;
            }
        }
    }
    else
    {
        /* 使用预设数组 */
        n = 12;/* 设置矩阵为 12x12 */
        /* 将预设数组复制到输出数组 */
        for (i = 0;i < 12;i++)
        {
            for (j = 0;j < 13;j++)
            {
                matrix[i][j] = inmat[i][j];
            }
        }
    }
    /* 打印矩阵  */
    for (i = 0;i < 12;i++)
    {
        for (j = 0;j < 13;j++)
        {
            printf("matrix[%d][%d] = %lf \n", i, j, matrix[i][j]);
        }
    }
    row = n; /* 行数 */
    col = n + 1; /* 列数 */
    /* 调用函数。一个用于将某行除以该行的某个元素 */
    /* 另一个用于将一行减去另一行 */
    count = 0;
    for (i = 0;i < col;i++)
    {
        for (k = i;k < row;k++)
        {
            count = count + 1;
            funcdivide(k, i, count);
        }
        for (j = i + 1;j < row;j++)
        {
            count = count + 1;
            funcsubtract(j, i, count);
        }
    }
    /* 从化简后的增广矩阵计算解 */
    rw = n - 1;
    cl = n;
    solution[rw] = matrix[rw][cl];
    for (i = 1;i <= cl;i++)
    {
        solution[rw - i] = matrix[rw - i][cl];
        j = rw;
        for (k = 0;k <= i;k++)
        {
            solution[rw - i] = solution[rw - i] - matrix[rw - i][rw - i + 1 + k] * solution[rw - i + 1 + k];
            j = j - 1;
        }
    }
    printf("解\n");
    for (i = 0;i <= rw;i++)
    {
        printf("\n x%d = %lf", i + 1, solution[i]);
    }
}
/* 对某行执行除法的函数 */
void funcdivide(int first, int second, int count)
{
    int i, j;
    double swopmatrix[12][13];
    a1:divisor = matrix[first][second];
    if (divisor == 0.0 && first != row - 1)    /* 检查除数是否为零（如果是最后一行则不尝试交换） */
    {
        /* 除数为零，因此将该行与下一行交换 */
        for (i = 0;i < col;i++)
        {
            swopmatrix[0][i] = matrix[first][i];
        }
        for (i = 0;i < col;i++)
        {
            matrix[first][i] = matrix[first + 1][i];
        }
        for (i = 0;i < col;i++)
        {
            matrix[first + 1][i] = swopmatrix[0][i];
        }
        printf("交换操作后的增广矩阵为\n");
        for (j = 0;j < row;j++)
        {
            if (row == 3)
                printf("%lf %lf %lf %lf\n", matrix[j][0], matrix[j][1], matrix[j][2], matrix[j][3]);
            else if (row == 4)
                printf("%lf %lf %lf %lf %lf\n", matrix[j][0], matrix[j][1], matrix[j][2], matrix[j][3], matrix[j][4]);
            else
                printf("%lf %lf %lf %lf %lf %lf\n", matrix[j][0], matrix[j][1], matrix[j][2], matrix[j][3], matrix[j][4], matrix[j][5]);
        }
        divisor = matrix[first][second];
        goto a1; /* 检查下一个元素是否也为零除数 */
    }
    if (divisor == 0.0 && first == row - 1)
    {
        /* 检查是否为最后一行且除数为零 */
        printf("忽略零除数\n");
    }
    else
        for (i = second;i < col;i++)
        {
            matrix[first][i] = matrix[first][i] / divisor;
        }
    /* 以下几行已被注释掉。您可以使用它们在每个阶段显示矩阵以进行测试 */
    /* printf 中的项数将根据矩阵大小而变化 */
    /*
    printf("第 %d 次操作后的增广矩阵为\n",count);
    for(j=0;j<row;j++)
    {
        printf("%lf %lf %lf %lf %lf %lf %lf %lf %lf %lf %lf %lf %lf\n",matrix[j][0],matrix[j][1],matrix[j][2],matrix[j][3],matrix[j][4],matrix[j][5],matrix[j][6],matrix[j][7],matrix[j][8],matrix[j][9],matrix[j][10],matrix[j][11],matrix[j][12]);
    }
    */
}
/* 对一行减去另一行的函数 */
void funcsubtract(int first, int second, int count)
{
    int i;
    for (i = 0;i < col;i++)
    {
        matrix[first][i] = (matrix[first][i]) - matrix[second][i];
    }
    /* 以下几行已被注释掉。您可以使用它们在每个阶段显示矩阵以进行测试 */
    /* printf 中的项数将根据矩阵大小而变化 */
    /*
    printf("第 %d 次操作后的增广矩阵为\n",count);
    for(j=0;j<row;j++)
    {
        printf("%lf %lf %lf %lf %lf %lf %lf %lf %lf %lf %lf %lf %lf\n",matrix[j][0],matrix[j][1],matrix[j][2],matrix[j][3],matrix[j][4],matrix[j][5],matrix[j][6],matrix[j][7],matrix[j][8],matrix[j][9],matrix[j][10],matrix[j][11],matrix[j][12]);
    }
    */
}
```

# 练习

使用你的增广矩阵程序之一来求解以下联立方程组。

1.
5.2a + 2.7b – 3.4c = –2.48
7.3a – 0.9b – 2.1c = –2.18
6.7a – 8.1b + 1.9c = –1.7

2.
2.3a – 3.1b – 4.2c = –18.15
3.2a – 1.4b + 3.2c = 11
4.9a + 2.6b – 0.2c = 10.45

3.
2.6a + 3.1b +7.4c +0.6d +9.3e + 4.9f = 120.23
4.9a + 9.3b + 0.6c + 7.4d + 3.1e + 2.6 f = 94.6
8.3a + 8.8b + 5.2c + 2.7d + 0.8e + 1.3 f = 70.51
1.3a + 0.4b + 2.3c + 5.8d + 8.1e + 6.3 f = 121.55
9.7a + 6.8 b+ 3.9c + 0.4d + 6.7e + 4.1f = 104.17
7.3a + 5.8b + 6.1c + 2.7d + 9.2e + 1.8f = 115.28