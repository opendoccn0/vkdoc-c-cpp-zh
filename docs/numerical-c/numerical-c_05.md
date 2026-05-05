# 5. 矩阵

矩阵是一种数学结构，近年来变得越来越重要。它们开始被用于数据科学和机器学习问题等领域。

可以通过一些简单的例子来理解矩阵。

## 矩阵运算

在图 5-1 中，我们列出了在一家科技商店销售笔记本电脑和打印机的三名员工的详细信息。左侧的表格显示了店内销售团队中每个人销售每种产品的数量，右侧的表格显示了在线销售的数量。

![../images/480762_1_En_5_Chapter/480762_1_En_5_Fig1_HTML.png](img/480762_1_En_5_Fig1_HTML.png)

图 5-1

矩阵示例

这些表格中的每一个都是一个矩阵。它们都有三行（人员）和两列（销售物品）。因此，我们说这些矩阵中的每一个都是一个 3x2 矩阵（3 行 2 列）。



### 矩阵加法与减法

如果要计算每个人的总销量，这很容易做到。只需将店内售出的笔记本电脑与线上售出的笔记本电脑相加，打印机也同理。这就是**矩阵加法**。

图 5-2 展示了矩阵求和。我们可以用类似的方法进行矩阵减法。例如，如果我们知道他们的店内销售额和总销售额，就可以通过减法求出他们的线上销售额。

![../images/480762_1_En_5_Chapter/480762_1_En_5_Fig2_HTML.png](img/480762_1_En_5_Fig2_HTML.png)

图 5-2

矩阵求和

这些例子看似简单，但却是非常有用的工具。如果你在全国范围内有一千名员工，你可以轻松地详细列出他们的销售数据。

根据你到目前为止使用 C 语言程序的经验，你可能已经猜到数组对于存储矩阵非常有用。

以下是两个矩阵相加的程序。

```
/* Matrix program */
/* Add two matrices */
#define _CRT_SECURE_NO_WARNINGS
#include
main()
{
#define MAXROW  8
#define MAXCOL  8
int matarr1[MAXROW][MAXCOL];/* First matrix store (rowxcolumn)*/
int matarr2[MAXROW][MAXCOL];/* Second matrix store (rowxcolumn)*/
int matsum[MAXROW][MAXCOL];/* Sum of matrices store (rowxcolumn)*/
int i,j,numrows,numcols;
printf("enter order of the two matrices (max 8 rows max 8 columns) \n");
scanf("%d %d", &numrows, &numcols);
/* Check if user is trying to enter too many rows or columns */
if(numrows>MAXROW || numcols>MAXCOL)
{
printf("error - max of 8 for rows or columns\n");
}
else
{
/* Read in first matrix */
printf("enter first matrix\n");
for(i=0;i<numrows;i++)
{
for(j=0;j<numcols;j++)
{
scanf("%d",&matarr1[i][j]);
}
}
printf("Your first matrix is \n");
for(i=0;i<numrows;i++)
{
for(j=0;j<numcols;j++)
{
printf("%d ",matarr1[i][j]);/* first matrix in matarr1 */
}
printf("\n");
}
/* Read in second matrix */
printf("enter second matrix\n");
for(i=0;i<numrows;i++)
{
for(j=0;j<numcols;j++)
{
scanf("%d",&matarr2[i][j]);
}
}
printf("Your second matrix is \n");
for(i=0;i<numrows;i++)
{
for(j=0;j<numcols;j++)
{
printf("%d ",matarr2[i][j]);/* second matrix in matarr2 */
}
printf("\n");
}
/* add corresponding elements of the matrices into matsum */
for(i=0;i<numrows;i++)
{
for(j=0;j<numcols;j++)
{
matsum[i][j] = matarr1[i][j] + matarr2[i][j];
}
}
/* Write the solution */
printf("Your matrix sum is \n");
for(i=0;i<numrows;i++)
{
for(j=0;j<numcols;j++)
{
printf("%d ",matsum[i][j]);/* sum of matrices in matsum */
}
printf("\n");
}
}
}
```

你可以使用这个程序来计算之前三位员工的矩阵加法。你将有两个矩阵，每个都是三行两列（3x2 矩阵）。

我们可以使用非常相似的代码来对两个矩阵进行减法运算。

### 矩阵乘法

我们也可以用一个常数乘以矩阵。你只需要提示用户输入矩阵和他们想要乘的常数，代码就会将数组的每个元素乘以该乘数。

我们可以看看三位销售人员，并计算出他们的销售额。为此，我们需要知道他们销售的物品的成本。这些细节也可以存储在一个矩阵中（图 5-3）。

![../images/480762_1_En_5_Chapter/480762_1_En_5_Fig3_HTML.png](img/480762_1_En_5_Fig3_HTML.png)

图 5-3

矩阵乘法

这里我们关注的是他们在店内和线上的总销售额。我们还有另一个包含笔记本电脑和打印机价格的矩阵。对于 Anne，我们计算 13x200 和 15x25。对于 Bernard，我们计算 17x200 和 19x25，对于 Chris，则是 21x200 和 23x25。

实现此功能的代码如下。

```
/* Matrix program */
/* multiply two matrices */
#define _CRT_SECURE_NO_WARNINGS
#include
int main()
{
#define MAXROW  8
#define MAXCOL  8
int matarr1[MAXROW][MAXCOL];/* First matrix store (rowxcolumn)*/
int matarr2[MAXROW][MAXCOL];/* Second matrix store (rowxcolumn)*/
int matmult[MAXROW][MAXCOL];/* matrix answer (rowxcolumn)*/
int i,j,k;
int r1,c1,r2,c2;/* row and col for 1st and 2nd matrices */
int error;
error=0;
printf("enter order of the first matrix (max 8 rows max 8 columns) \n");
scanf("%d %d", &r1, &c1);
/* Check if user is trying to enter too many rows or columns */
/* or the number of columns in their 1st matrix is not the same as */
/* the number of rows in their 2nd matrix */
if(r1>MAXROW || c1>MAXCOL)
{
printf("error - max for rows or columns exceeded\n");
error=1;
}
if(error == 0)
{
printf("enter order of the second matrix (max %d rows max %d columns) \n",MAXROW,MAXCOL);
scanf("%d %d", &r2, &c2);
if(r2>MAXROW || c2>MAXCOL)
{
printf("error - max for rows or columns exceeded\n");
error=1;
}
else
if(c1 != r2)
{
printf("error - number of columns in 1st matrix must equal number of rows in 2nd\n");
error=1 ;
}
}
if(error == 0)
{
for(i=0;i<r1;i++)
{
for(j=0;j<c2;j++)
{
matmult[i][j]=0;/* clear the matrix */
}
}
/* Read in first matrix */
printf("enter first matrix\n");
for(i=0;i<r1;i++)
{
for(j=0;j<c1;j++)
{
scanf("%d",&matarr1[i][j]);
}
}
printf("Your first matrix is \n");
for(i=0;i<r1;i++)
{
for(j=0;j<c1;j++)
{
printf("%d ",matarr1[i][j]);/* first matrix in matarr1 */
}
printf("\n");
}
/* Read in second matrix */
printf("enter second matrix\n");
for(i=0;i<r2;i++)
{
for(j=0;j<c2;j++)
{
scanf("%d",&matarr2[i][j]);
}
}
printf("Your second matrix is \n");
for(i=0;i<r2;i++)
{
for(j=0;j<c2;j++)
{
printf("%d ",matarr2[i][j]);/* second matrix in matarr2 */
}
printf("\n");
}
/* multiply corresponding elements of the matrices into matmult */
for(i=0;i<r1;i++)
{
for(j=0;j<c2;j++)
{
for(k=0;k<r2;k++)
{
matmult[i][j] = matmult[i][j] + matarr1[i][k] * matarr2[k][j];
}
}
}
/* Write the solution */
printf("Your matrix multiplication is \n");
for(i=0;i<r1;i++)
{
for(j=0;j<c2;j++)
{
printf("%d ",matmult[i][j]);
}
printf("\n");
}
}
}
```

乘法运算后，我们得到另一个矩阵（图 5-4）。

![../images/480762_1_En_5_Chapter/480762_1_En_5_Fig4_HTML.png](img/480762_1_En_5_Fig4_HTML.png)

图 5-4

乘法结果矩阵

尝试运行代码，看看是否得到这个矩阵。

因此，我们所做的是将一个三行两列的矩阵乘以一个两行一列的矩阵，最终得到一个三行一列的矩阵。即：

(3 X 2) x (2 X 1) = (3 X 1)

对于任何矩阵乘法，第一个矩阵的列数必须等于第二个矩阵的行数。

通过查看示意图，更容易理解其工作原理。

在图 5-5 中，我们将前两个矩阵相乘得到第三个矩阵。这只是说明我们电脑商店销售数据的另一种方式。

![../images/480762_1_En_5_Chapter/480762_1_En_5_Fig5_HTML.png](img/480762_1_En_5_Fig5_HTML.png)

图 5-5

矩阵乘法



## 矩阵的逆

既然我们已经学习了矩阵的加法、减法和乘法，你可能会认为也应该能够进行除法运算。实际上有一种技巧，与除法有些类似。

考虑以下方程：

A{*x*} = {*h*}

这里 A、{x} 和 {h} 都是矩阵。因此，我们将 {x} 与 A 相乘，得到结果 {h}。

如果我们已知 A 和 {h}，想要求出 {x}，该怎么办？这类似于代数方程：

Ax = h

如果已知这里的 A 和 h，想要求出 x，我们只需将等式两边同时除以 A。

在矩阵的情况下，我们需要做的是将等式两边同时乘以 A 的逆矩阵。这记作 A^(–1)。

当你将等式两边同时乘以这个矩阵时，得到：

A^(–1)A{*x*} = A^(–1){*h*}

但在矩阵运算中，A^(–1)A 实际上等于 1。

因此我们得到：

{*x*} = A^(–1){*h*}

由于我们知道 A^(–1) 和 {h}，只需使用之前学过的矩阵乘法将它们相乘，即可求出 {x}。

现在我们唯一剩下的问题就是如何求出 A^(–1)。

这种方法只能用于“方阵”。方阵是指行数与列数相等的矩阵。最简单的情况是 2x2 矩阵。求 2x2 矩阵逆矩阵的公式如下所示。

![$$ \left(\begin{array}{cc}a&amp; b\\ {}c&amp; d\end{array}\right)=\mathrm{A} $$](img/480762_1_En_5_Chapter_TeX_Equa.png)

![$$ {\mathrm{A}}^{-1}=\frac{1}{ad- bc}\kern0.125em \left(\begin{array}{cc}d&amp; -b\\ {}-c&amp; a\end{array}\right) $$](img/480762_1_En_5_Chapter_TeX_Equb.png)

对于我们的矩阵 A，我们看到了求其逆矩阵 A^(–1) 的公式。

我们可以看一个应用此公式的例子。

这里 A 是 ![$$ \left(\begin{array}{cc}1&amp; 2\\ {}3&amp; 4\end{array}\right) $$](img/480762_1_En_5_Chapter_TeX_IEq1.png)

所以 A^(–1) 等于 ![$$ \frac{1}{4-6}\kern0.125em \left(\begin{array}{cc}4&amp; -2\\ {}-3&amp; 1\end{array}\right) $$](img/480762_1_En_5_Chapter_TeX_IEq2.png)

= ![$$ \frac{1}{-2}\kern0.125em \left(\begin{array}{cc}4&amp; -2\\ {}-3&amp; 1\end{array}\right) $$](img/480762_1_En_5_Chapter_TeX_IEq3.png)

= ![$$ \left(\begin{array}{cc}-2&amp; 1\\ {}3/2&amp; -1/2\end{array}\right) $$](img/480762_1_En_5_Chapter_TeX_IEq4.png)

我们可以通过将逆矩阵与原矩阵相乘来验证。

![$$ \left(\begin{array}{cc}-2&amp; 1\\ {}3/2&amp; -1/2\end{array}\right)\kern0.125em \left(\begin{array}{cc}1&amp; 2\\ {}3&amp; 4\end{array}\right)=\left(\begin{array}{cc}1&amp; 0\\ {}0&amp; 1\end{array}\right) $$](img/480762_1_En_5_Chapter_TeX_Equc.png)

这正是我们想要的结果。![$$ \left(\begin{array}{cc}1&amp; 0\\ {}0&amp; 1\end{array}\right) $$](img/480762_1_En_5_Chapter_TeX_IEq5.png) 是 2x2 的“单位”矩阵，相当于代数中的 1。

当我们想要求 3x3 矩阵的逆矩阵时，情况会变得稍微复杂一些。需要五个步骤：

1.  求余子式矩阵。
2.  求代数余子式矩阵。
3.  求行列式。
4.  求伴随矩阵。
5.  将行列式的倒数乘以伴随矩阵。
6.  余子式矩阵。

![$$ \mathrm{A}=\left(\begin{array}{ccc}1&amp; 2&amp; 3\\ {}3&amp; 2&amp; 1\\ {}1&amp; 2&amp; 1\end{array}\right) $$](img/480762_1_En_5_Chapter_TeX_Equd.png)

划掉第一行和第一列。观察划线之外的元素，将左上角的数字乘以右下角的数字，再将右上角的数字乘以左下角的数字。然后用第一个乘积减去第二个乘积。这里我们得到 2x1 – 1x2 = 0。所以我们将这个结果填入目标矩阵的第一行第一列位置。

![../images/480762_1_En_5_Chapter/480762_1_En_5_Figa_HTML.jpg](img/480762_1_En_5_Figa_HTML.jpg)

将划线移动到下一个位置。

![../images/480762_1_En_5_Chapter/480762_1_En_5_Figb_HTML.jpg](img/480762_1_En_5_Figb_HTML.jpg)

依此类推。

![../images/480762_1_En_5_Chapter/480762_1_En_5_Figc_HTML.jpg](img/480762_1_En_5_Figc_HTML.jpg)

![$$ \mathrm{Matrix}\ \mathrm{of}\ \mathrm{minors}=\left(\begin{array}{ccc}0&amp; 2&amp; 4\\ {}-4&amp; -2&amp; 0\\ {}-4&amp; -8&amp; -4\end{array}\right) $$](img/480762_1_En_5_Chapter_TeX_Eque.png)

1.  代数余子式矩阵

将余子式矩阵中的对应项乘以以下符号阵列。

![$$ {\displaystyle \begin{array}{ccc}+&amp; -&amp; +\\ {}-&amp; +&amp; -\\ {}+&amp; -&amp; +\end{array}} $$](img/480762_1_En_5_Chapter_TeX_Equf.png)

得到我们的代数余子式矩阵：

![$$ \left(\begin{array}{ccc}0&amp; -2&amp; 4\\ {}4&amp; -2&amp; 0\\ {}-4&amp; 8&amp; -4\end{array}\right) $$](img/480762_1_En_5_Chapter_TeX_Equg.png)

1.  行列式

这里，我们可以将原矩阵的任意一行或一列，与代数余子式矩阵的对应行或列相乘。例如，取第一行：

1x0 + 2x(–2) + 3x4 = 8

所以 8 就是我们的行列式。

2.  伴随矩阵

这里，我们将代数余子式矩阵沿其对角线进行转置。

![$$ \left(\begin{array}{ccc}0&amp; 4&amp; -4\\ {}-2&amp; -2&amp; 8\\ {}4&amp; 0&amp; -4\end{array}\right) $$](img/480762_1_En_5_Chapter_TeX_Equh.png)

3.  将行列式的倒数乘以伴随矩阵。

![$$ {\mathrm{A}}^{-1}=1/8\kern0.125em \left(\begin{array}{ccc}0&amp; 4&amp; -4\\ {}-2&amp; -2&amp; 8\\ {}4&amp; 0&amp; -4\end{array}\right) $$](img/480762_1_En_5_Chapter_TeX_Equi.png)

所以 A^(–1) 是：

![$$ \left(\begin{array}{ccc}0&amp; 0.5&amp; -0.5\\ {}-0.25&amp; -0.25&amp; 1\\ {}0.5&amp; 0&amp; -0.5\end{array}\right) $$](img/480762_1_En_5_Chapter_TeX_Equj.png)

我们可以通过将其与原矩阵相乘来验证。

![$$ \left(\begin{array}{ccc}0&amp; 0.5&amp; -0.5\\ {}-0.25&amp; -0.25&amp; 1\\ {}0.5&amp; 0&amp; -0.5\end{array}\right)\kern0.125em \left(\begin{array}{ccc}1&amp; 2&amp; 3\\ {}3&amp; 2&amp; 1\\ {}1&amp; 2&amp; 1\end{array}\right)=\left(\begin{array}{ccc}1&amp; 0&amp; 0\\ {}0&amp; 1&amp; 0\\ {}0&amp; 0&amp; 1\end{array}\right) $$](img/480762_1_En_5_Chapter_TeX_Equk.png)

这里 ![$$ \left(\begin{array}{ccc}1&amp; 0&amp; 0\\ {}0&amp; 1&amp; 0\\ {}0&amp; 0&amp; 1\end{array}\right) $$](img/480762_1_En_5_Chapter_TeX_IEq6.png) 是 3x3 矩阵的单位矩阵。

这是一个相当复杂的过程，但越熟练就会越容易。你只需要按部就班地完成这五个步骤。你需要记住这些步骤，或者将它们记录下来。



### 编写矩阵求逆代码

以下是求一个 3x3 矩阵逆矩阵的代码。

```
/* Matrix program */
/* invert a 3x3 matrix */
#define _CRT_SECURE_NO_WARNINGS
#include
int main()
{
double matarr1[3][3];/*  matrix store (rowxcolumn)*/
double mattrans[3][3];/* adjugate matrix store (rowxcolumn)*/
double matinv[3][3];/* matrix answer (rowxcolumn)*/
/* array to hold the positions of the minors for each of the 9 points in the matrix */
int posarr[78]={1,1,2,2,1,2,2,1,      /* row 0 col 0 */
1,0,2,2,1,2,2,0,          /* row 0 col 1 */
1,0,2,1,1,1,2,0,          /* row 0 col 2 */
0,1,2,2,0,2,2,1,          /* row 1 col 0 */
0,0,2,2,0,2,2,0,          /* row 1 col 1 */
0,0,2,1,0,1,2,0,          /* row 1 col 2 */
0,1,1,2,0,2,1,1,          /* row 2 col 0 */
0,0,1,2,0,2,1,0,          /* row 2 col 1 */
0,0,1,1,0,1,1,0};         /* row 2 col 2 */
double det[9];/* array to contain matrix of minors row1col1,row1col2,row1col3,row2col1 etc */
double detant;      /* The determinant (any row or col of the original matrix X corresponding one in cofactors) */
int i,j,x;
int r1,c1;
r1=3;
c1=3;
printf("enter matrix\n");
for(i=0;i<r1;i++)
{
for(j=0;j<c1;j++)
{
scanf("%lf",&matarr1[i][j]);
}
}
printf("Your matrix is \n");
for(i=0;i<r1;i++)
{
for(j=0;j<c1;j++)
{
printf("%lf ",matarr1[i][j]);/* first matrix in matarr1 */
}
printf("\n");
}
/* invert */
/* Stage 1- Matrix of minors */
for(j=0;j<9;j++)
{
x = j*8;
for(i=0;i<8;i++)
{
det[j]=matarr1[posarr[x]][posarr[x+1]]*matarr1[posarr[x+2]][posarr[x+3]]-matarr1[posarr[x+4]][posarr[x+5]]*matarr1[posarr[x+6]][posarr[x+7]];
}
}
printf("Your matrix of minors is \n");
for(j=0;j<3;j++)
{
for(i=0;i<3;i++)
{
printf("%lf ",det[i+3*j]);
}
printf("\n");
}
/* Stage 2 - Matrix of cofactors */
printf("Your matrix of cofactors is \n");
det[1]=det[1]*-1;
det[3]=det[3]*-1;
det[5]=det[5]*-1;
det[7]=det[7]*-1;
for(j=0;j<3;j++)
{
for(i=0;i<3;i++)
{
printf("%lf ",det[i+3*j]);
}
printf("\n");
}
/* Stage 3 - Determinant */
/* We can multiply any row or column of the original matrix by */
/* the corresponding row or column of the matrix of cofactors. */
/* Here we just take the first row */
detant=matarr1[0][0]*det[0]+matarr1[0][1]*det[1]+matarr1[0][2]*det[2];
printf("determinant is %lf ",detant);
/* Stage 4- Adjugate (or transpose) */
/* Transpose the cofactor matrix about its diagonal */
printf("Your matrix transpose is  \n");
for(j=0;j<3;j++)
{
for(i=0;i<3;i++)
{
mattrans[i][j]=det[i+3*j];
}
printf("\n");
}
for(j=0;j<3;j++)
{
for(i=0;i<3;i++)
{
printf("%lf ",mattrans[j][i]);
}
printf("\n");
}
/* Stage 5- Multiply inverse of determinant by adjugate */
/* Multiply the result of Stage 4 by the result of Stage 3 */
for(j=0;j<3;j++)
{
for(i=0;i<3;i++)
{
matinv[j][i]=mattrans[j][i]*(1/detant);
}
printf("\n");
}
/* Print solution */
for(j=0;j<3;j++)
{
for(i=0;i<3;i++)
{
printf("%lf ",matinv[j][i]);
}
printf("\n");
}
}
```

这五个阶段已标注出来，以便代码更易于理解。数组 `posarr` 包含了所有九个余子式的位置（行和列）。回顾一下输入矩阵的图示，计算第一个余子式的方法是：遮住输入矩阵中该位置所在的行和列，然后使用未被遮住的四个数字。我们需要将这四个数字中左上角的数字乘以右下角的数字，再将右上角的数字乘以左下角的数字，然后从第一个乘积中减去第二个乘积。以第一个数字为例，它在矩阵中的位置是第 1 行第 1 列（从 0 开始计数）。所以我们的前两个数字是 1,1。与之相乘的数字位于第 2 行第 2 列（从 0 开始计数），因此它的数字是 2,2。还有其他方法可以实现，但这种方法相当容易理解。

### 测试代码

你可以通过将求得的逆矩阵与原始矩阵相乘来测试程序是否运行正确。当你这样做时，应该得到

![$$ \left(\begin{array}{ccc}1&amp; 0&amp; 0\\ {}0&amp; 1&amp; 0\\ {}0&amp; 0&amp; 1\end{array}\right) $$](img/480762_1_En_5_Chapter_TeX_Equl.png)

如果你的答案全是零，那是因为本章开头展示的矩阵乘法程序使用了 `int` 数组。你需要将它们改为浮点数组。别忘了在打印矩阵时，将 `printf` 语句中的 `%d` 改为 `%f`。

### 练习

1.  重写你的两个矩阵相乘的程序，使其能够处理两个浮点矩阵。按照本章概述的步骤进行修改。

2.  使用以下矩阵测试你在问题 3 中的程序。

1.  重写你的两个矩阵相加的程序，使其能够处理十进制数。别忘了修改用于浮点数的 `scanf` 和 `printf` 指令。

2.  使用以下矩阵测试问题 1。
    1.  ![$$ \left(\begin{array}{ccc}1.5&amp; 0.3&amp; 1.7\\ {}2.6&amp; 0.1&amp; 0\\ {}3.1&amp; 4.0&amp; 1\end{array}\right)+\left(\begin{array}{ccc}0.2&amp; 0.7&amp; 0.4\\ {}0.5&amp; 0.3&amp; 0\\ {}0&amp; 2.2&amp; 1.3\end{array}\right) $$](img/480762_1_En_5_Chapter_TeX_IEq7.png)

    2.  ![$$ {\displaystyle \begin{array}{l}\left(\begin{array}{ccc}1.5&amp; 0.3&amp; -1.7\\ {}-2.6&amp; 0.1&amp; 0\\ {}-3.1&amp; 4.0&amp; -1\end{array}\right)\\ {}\kern2.5em +\left(\begin{array}{ccc}-0.2&amp; 0.7&amp; 0.4\\ {}-0.5&amp; 0.3&amp; -0.8\\ {}0&amp; 2.2&amp; 1.3\end{array}\right)\end{array}} $$](img/480762_1_En_5_Chapter_TeX_IEq8.png)

![$$ \left(\begin{array}{ccc}1.5&amp; 0.3&amp; 1.7\\ {}2.6&amp; 0.1&amp; 0\\ {}3.1&amp; 4.0&amp; 1\end{array}\right)\ \left(\begin{array}{ccc}0.2&amp; 0.7&amp; 0.4\\ {}0.5&amp; 0.3&amp; 0\\ {}0&amp; 2.2&amp; 1.3\end{array}\right) $$](img/480762_1_En_5_Chapter_TeX_Equm.png)

1.  通过将逆矩阵与原始矩阵相乘，测试你在本章中解决的 2x2 矩阵求逆问题的答案。确保你使用的是浮点数程序。

