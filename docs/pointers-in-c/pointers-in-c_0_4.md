# 第 5 章 指针与多维数组

多维数组是任何编程语言中最重要的编程结构之一。从二维、三维及更高维开始，数组都被视为多维数组。C 语言中有多种用于访问多维数组的语法。这些语法有时可能非常晦涩难懂。本章深入探讨多维数组的内存布局以及借助指针访问数组索引的方法。

在开始阅读本章之前，你应该记住，本章列出的一些源代码会输出内存地址。当你在自己的设备上执行这些程序时，与内存地址相关的输出可能会有所不同。内存地址输出的差异可能是由于使用了不同的编译器和底层硬件造成的。但你不必过于担心这种差异，因为只有地址的范围会发生变化。

数组布局

二维数组可以看作是一维数组的堆叠，如图 5-1 所示。每个一维行在内存中都是线性排列的。

![9781430259114_Fig05-01.jpg](img/9781430259114_Fig05-01.jpg)

图 5-1. 一个二维数组

如上图所示，第 0 行首先排列，然后是第 1 行，依此类推。

下面的源代码说明了如何访问二维数组。在代码中，使用了表达式 *<变量名>[行][列] ( data[i][j] )*。

***源代码。*** MultiDim1.c

```
int main(int argc, char* argv[])
{
        int data[5][5];
        int i, j;
        for(i = 0; i<5;i++)
        {
                for(j = 0; j<5; j++)
                {
                        data[i][j] = -1;
                }
        }
        return 0;
}
```

指向二维数组的指针

要理解指针与多维数组的关系，你需要清楚理解数组语法及其含义。让我们来考察以下语法的含义。

一维上下文中的语法含义

以下部分介绍一维数组的语法。

指定数组变量的名称

假设我们有一个一维数组 `int arr[10];` 如果我们只指定数组变量的名称，它等同于第 0 个元素的地址。

```
arr = 第 0 个元素的起始地址
```

数组算术

```
<数组变量名> + 偏移量
```

该表达式的结果是距离第 0 个元素偏移量为 offset 的元素的地址。

访问位置处的值

要访问不同位置或索引处的值，我们使用下标表示法。当涉及到多维数组时，下标的使用、语法的含义以及表达式产生的值会略有变化。在本节中，你将详细了解在多维数组中访问任何特定位置的值的方法。

为了回顾下标表示法在一维数组中的用法，让我们重申其概念。如果 *arr[i] == i[arr] == *(arr+i)*，那么我们可以从数组开头访问第 i 个元素。所有这些表达式都会产生数组第 i 个索引位置的值。

二维上下文中的语法含义

以下部分介绍二维数组的语法。

指定数组变量的名称

当指定变量名称时，在二维数组的情况下，它会产生一个地址。因此，假设 *int arr[5][5]*，名为 *arr* 的变量只是一个数组变量的名称。在二维数组的情况下，指定数组名称将产生第 0 行的地址（这是一个一维数组）。并且，给变量名加上偏移量将产生第 i 行的起始地址。我们可以通过以下代码片段看到相同的结果。

***源代码。*** MultiDim2.c

```
#include <stdio.h>
int main(int argc, char* argv[])
{
        int data[5][5];
        int i, j;
        int count = 0;
        for(i = 0; i<5;i++)
        {
                for(j = 0; j<5; j++)
                {
                        data[i][j] = count++;
                }
        }
        printf(“Starting address of the array %p\n”, data);
        for(i = 0; i <5 ; i++)
        {
        printf(" %dth row location = %p\n", i, data[i]);
        printf(“Loc %d,1 = %p\n”, &data[i][0]);
        }
        return 0;
}
```

输出：

数组起始地址 0046F904

```
0th row location = 0046F904
Loc 0,1 = 0046F904
1th row location = 0046F918
Loc 1,1 = 0046F918
2th row location = 0046F92C
Loc 2,1 = 0046F92C
3th row location = 0046F940
Loc 3,1 = 0046F940
4th row location = 0046F954
Loc 4,1 = 0046F954
```

在上面的代码中，每一行（其本身是一个一维数组）都借助变量名和第一个索引（即 *data[i]*）来访问。

因此，表达式 *<变量名> + 索引 == <变量名>[索引]* 将产生第 i 行的起始地址。

示例：*arr + i == arr[i]*

对数组地址的算术运算



对于表达式 *<变量名>[i] + offset*，我们是在加上该对象所能容纳的类型的偏移量。由于这是一个整型数组，因此会在数组的基地址上加上四个字节。最终，这将定位到同一行中第二列的位置。下面的代码说明了如何使用上述表达式来访问每一行的各个列。

***源代码。*** MultiDim3.c

```
#include <stdio.h>
int main(int argc, char* argv[])
{
        int data[5][5];
        int i, j;
        int count = 0;
        for(i = 0; i<5;i++)
        {
                for(j = 0; j<5; j++)
                {
                        data[i][j] = count++;
                }
        }
        for(i = 0; i<5;i++)
        {
                printf(" %d row = %p\n",i, data[i]);
                printf("Columns\n");
                for(j = 0; j<5; j++)
                {
                        printf("%d = %p, ",j, data[i] + j);
                }
                        printf("\n");
        }
        return 0;
}
```

输出：

```
0 row = 002AFD08
Columns
0 = 002AFD08, 1 = 002AFD0C, 2 = 002AFD10, 3 = 002AFD14, 4 = 002AFD18,
1 row = 002AFD1C
Columns
0 = 002AFD1C, 1 = 002AFD20, 2 = 002AFD24, 3 = 002AFD28, 4 = 002AFD2C,
2 row = 002AFD30
Columns
0 = 002AFD30, 1 = 002AFD34, 2 = 002AFD38, 3 = 002AFD3C, 4 = 002AFD40,
3 row = 002AFD44
Columns
0 = 002AFD44, 1 = 002AFD48, 2 = 002AFD4C, 3 = 002AFD50, 4 = 002AFD54,
4 row = 002AFD58
Columns
0 = 002AFD58, 1 = 002AFD5C, 2 = 002AFD60, 3 = 002AFD64, 4 = 002AFD68,
```

位置处的值

在二维数组中，要访问第 i 行第 j 列的值，我们按如下方式指定：

```
<数组变量名>[行][列]
```

其中行和列是索引。

例如：*arr[i][j];*

我们也可以用指针表示法来指定。由于我们知道 *arr[i] == 第 i 行的地址*，如果我们将索引 *j* 加到该位置上，就会得到该特定行的第 j 列 *(arr[i] + j)*。因此，*arr[i][j]* 元素的地址可以通过 &*arr[i][j]* 或 *(arr[i] + j)* 获得。

要获取第 i 行第 j 列的值，我们可以对上述两个表达式使用“取值”运算符，如 **(&arr[i][j] )* 或 *( arr[i] + j)*。因此我们得到 *arr[i][j] == *( &arr[i][j] )* 或 **( arr[i] + j ) —— 表达式 1。

同样，在一维数组的上下文中，*arr[i]* 的地址 = &arr[i] 或 *(arr + i)*，第 i 个位置的值可以按如下方式获得：

```
arr[i] == *(&arr[i] ) == * ( arr + i ) —— 表达式 2
```

因此，从表达式 2 中，我们可以将值代入表达式 1，从而得到

```
*( arr[ i] + j ) == *( *(arr + i ) + j )
```

你需要理解一个细微的差别，即编译器在处理多维数组时如何解释表达式。在一维数组的情况下，**( arr + i )* 将产生第 i 个索引处的值，而在二维数组的情况下，相同的表达式将产生第 i 行的地址。

如前所述，二维数组是一维指针数组的堆叠；我们可以将其可视化如下：

![9781430259114_unFig05-01.jpg](img/9781430259114_unFig05-01.jpg)

我们可以使用指针数组来访问数组元素。给定 *int arr[5][5];* 我们可以写成 *int (*arrptr)[5] = arr;*

下面的代码说明了如何到达每个一维数组的基地址。

***源代码。*** MultiDim4.c

```
#include <stdio.h>
int main(int argc, char* argv[])
{
        int data[5][5];
        int i, j;
        int count = 0;
        int (*aptr)[5];
        for(i = 0; i<5;i++)
        {
                for(j = 0; j<5; j++)
                {
                        data[i][j] = count++;
                }
        }
        aptr = data;
        for(i = 0; i <5 ; i++)
        {
                printf("%dth row = %p\n",i, *aptr++);
        }
        return 0;
}
```

输出：

```
0th row = 0036F74C
1th row = 0036F760
2th row = 0036F774
3th row = 0036F788
4th row = 0036F79C
```

*注意：*在 Mac 上的 OS X (Xcode) 下，返回以下结果：*

```
0th row = 0x7fff5fbff8e0
1th row = 0x7fff5fbff8f4
2th row = 0x7fff5fbff908
3th row = 0x7fff5fbff91c
4th row = 0x7fff5fbff930
```

在上面的代码中，使用了一个指针数组来指向每一行的基地址（即 **aptr*）。

下面的代码说明了如何使用指针变量数组来访问二维数组的值。

***源代码。*** MultiDim5.c

```
#include <stdio.h>
int main(int argc, char* argv[])
{
        int data[5][5];
        int i, j;
        int count = 0;
        int (*aptr)[5];
        for(i = 0; i<5;i++)
        {
                for(j = 0; j<5; j++)
                {
                        data[i][j] = count++;
                }
        }
        aptr = data;
        for(i = 0; i <5 ; i++)
        {
                for(j = 0; j<5; j++)
                {
                        printf("%d,%d = %p val = %d \n",i, j, (*aptr + j), *(*aptr + j));
                }
                printf("\n");
                aptr++;
        }
        return 0;
}
```

输出：

```
0,0 = 0048FA94 val = 0
0,1 = 0048FA98 val = 1
0,2 = 0048FA9C val = 2
0,3 = 0048FAA0 val = 3
0,4 = 0048FAA4 val = 4
1,0 = 0048FAA8 val = 5
1,1 = 0048FAAC val = 6
.
.
```

在上面的代码中，指针数组指向每一行的基地址（即 **aptr*）。一旦到达一维数组的基地址，就可以将第二个索引用作偏移量来访问数组的各个元素。因此 *(*aptr + j)* 产生第 i 行第 j 列的地址。而 **(*aptr + j)* 产生第 i 行第 j 列地址处的值。

在二维数组情况下使用指针变量访问索引

这里的想法是借助指针变量来访问二维索引。这可以类似于使用指针变量访问一维数组的方式来完成。为此，我们需要将每一行的地址赋值给指针变量。

***源代码。*** MultiDi6.c

```
#include <stdio.h>
int main(int argc, char* argv[])
{
        int data[5][5];
        int i, j;
        int count = 0;
        int (*aptr)[5];
        int *dataptr;
        for(i = 0; i<5;i++)
        {
                for(j = 0; j<5; j++)
                {
                        data[i][j] = count++;
                }
        }
        aptr = data;
        for(i = 0; i <5 ; i++)
        {
                printf("Address of %d row = %p\n", i,(*aptr + i));
                dataptr = (*aptr + i*5);
                for(j = 0; j<5; j++)
                {
                        printf("%d,%d = %p val = %d \n",i, j, dataptr, *(dataptr));
                        dataptr++;
                }
                printf("\n");
        }
        return 0;
}
```

在上面的代码中，每一行的地址被赋值给整型指针 *int * dataptr*。

```
dataptr = (*aptr + i*5);
```

然后，解引用该整型指针以获取每个索引处的值，直到每行的末尾，使用 **(dataptr)* 获取值，并使用 *dataptr++* 递增以到达该行的下一个索引。

三维数组布局

与二维数组类似，三维数组可以被认为或可视化为数组的堆叠，但有一个例外：这里的每个堆叠元素都是一个二维数组。

![9781430259114_unFig05-02.jpg](img/9781430259114_unFig05-02.jpg)

在线性视图中，三维数组的布局如下：

![9781430259114_unFig05-03.jpg](img/9781430259114_unFig05-03.jpg)

三维数组基础

三维数组借助三个索引按如下方式指定。假设三维数组的元素是整数，并且维度是 5、5、5，我们可以将变量定义为

```
int data[5][5][5];
```

下面的源代码说明了如何在三维数组中访问数组元素。

***源代码。*** MultiDim7.c



```
#include <stdio.h>
int main(int argc, char* argv[])
{
        int data[3][3][3];
        int i, j, k;
        int count = 0;
        for(i = 0; i<3;i++)
        {
                for(j = 0; j<3; j++)
                {
                        for(k = 0; k <3; k++)
                        {
                                data[i][j][k] = count++;
                        }
                }
        }
        for(i = 0; i <3 ; i++)
        {
                for(j = 0; j<3; j++)
                {
                        for(k = 0; k <3; k++)
                        {
                                printf("%d%d%d= %d ",i,j,k,data[i][j][k]);
                        }
                        printf("\n");
                }
                printf("\n");
        }
        return 0;
}
```

输出：

```
000= 0 001= 1 002= 2
010= 3 011= 4 012= 5
020= 6 021= 7 022= 8

100= 9 101= 10 102= 11
110= 12 111= 13 112= 14
120= 15 121= 16 122= 17

200= 18 201= 19 202= 20
210= 21 211= 22 212= 23
220= 24 221= 25 222= 26
```

理解三维数组表达式及其含义

以下章节将介绍三维数组表达式。

指定数组变量的名称

假设我们声明了一个三维数组 *int data[5][5][5]。* 该数组的变量名将返回第 0 行的地址。由于在三维数组的上下文中，每一行都包含一个二维数组，因此它也是一维数组第 0 行的地址，以及一维数组第 0 个元素（0, 0, 0）的地址。

***源代码。*** MultiDim8.c

```
#include <stdio.h>
int main(int argc, char* argv[])
{
        int data[3][3][3];
        int i, j, k;
        int count = 0;
        for(i = 0; i<3;i++)
        {
                for(j = 0; j<3; j++)
                {
                        for(k = 0; k <3; k++)
                        {
                                data[i][j][k] = count++;
                        }
                }
        }
        printf("三维数组的第 0 行 = %p\n", data);
        printf("二维数组的第 0 行 = %p\n", data[0][0]);
        printf("一维数组的第 0 行 = %p\n", &data[0][0][0]);
        return 0;
}
```

输出：

```
三维数组的第 0 行 = 0043F798
二维数组的第 0 行 = 0043F798
一维数组的第 0 行 = 0043F798

<变量名> == 三维数组第 0 行的地址

<变量名>[0][0] == 二维数组第 0 行的地址

&<变量名>[0][0][0] = 一维数组第 0 个元素的地址
```

数组算术

下面的表达式返回的是距离第 0 个元素偏移量为 offset 的元素的地址。

```
<数组变量名> + offset
```

请记住，在处理三维数组时存在三个间接层级。在第一层级，我们将三维数组视为二维数组的数组。因此，如果在此层级添加偏移量，它将增加相当于二维数组大小的偏移量。

***源代码。*** MultiDim9.c

```
int main(int argc, char* argv[])
{
        int data[3][3][3];
        int i, j, k;
        int count = 0;
        for(i = 0; i<3;i++)
        {
                for(j = 0; j<3; j++)
                {
                        for(k = 0; k <3; k++)
                        {
                                data[i][j][k] = count++;
                        }
                }
        }
        for(i = 0; i<3;i++)
        {
                for(j = 0; j<3; j++)
                {
                        for(k = 0; k <3; k++)
                        {
                                printf("%d%d%d=%d addr %p ", i,j,k, data[i][j][k],&data[i][j][k]);
                        }
                        printf("\n");
                }
                printf("\n");
        }
        printf("索引值地址\n");
        for(i = 0; i<3; i++)
        {
                printf("第 %d 行地址 = %p\n",i, data+i);
        }
        return 0;
}
```

输出：

```
索引值地址

000=0 addr 003AF8BC 001=1 addr 003AF8C0 002=2 addr 003AF8C4
010=3 addr 003AF8C8 011=4 addr 003AF8CC 012=5 addr 003AF8D0
020=6 addr 003AF8D4 021=7 addr 003AF8D8 022=8 addr 003AF8DC

100=9 addr 003AF8E0 101=10 addr 003AF8E4 102=11 addr 003AF8E8
110=12 addr 003AF8EC 111=13 addr 003AF8F0 112=14 addr 003AF8F4
120=15 addr 003AF8F8 121=16 addr 003AF8FC 122=17 addr 003AF900

200=18 addr 003AF904 201=19 addr 003AF908 202=20 addr 003AF90C
210=21 addr 003AF910 211=22 addr 003AF914 212=23 addr 003AF918
220=24 addr 003AF91C 221=25 addr 003AF920 222=26 addr 003AF924

第 0 行地址 = 003AF8BC
第 1 行地址 = 003AF8E0
第 2 行地址 = 003AF904
```

正如你在输出中所见，索引 0,0,0 - 第 0 行地址、100 – 第 1 行地址、200 – 第 2 行地址的值是相同的。

表达式 *data[i] == data + i* 是等价的，它将指向二维数组第 i 行的索引。

在第二层级，我们看到一个二维数组。每个二维数组都是一维数组的堆叠。我们通过解引用第一层级的表达式来到达第二层级。因此，**(data[i] + i) == data[i][j]* 是等价的，并将指向一个二维数组。同时，**data[i]* 将返回第 i 个二维数组的基地址，即三维数组中每个元素的地址。

***源代码。*** MultiDim10.c

```
#include <stdio.h>
int main(int argc, char* argv[])
{
        int data[3][3][3];
        int i, j, k;
        int count = 0;
        for(i = 0; i<3;i++)
        {
                for(j = 0; j<3; j++)
                {
                        for(k = 0; k <3; k++)
                        {
                                data[i][j][k] = count++;
                        }
                }
        }
        for(i = 0; i<3;i++)
        {
                for(j = 0; j<3; j++)
                {
                        for(k = 0; k <3; k++)
                        {
                                printf("%d%d%d=%d addr %p ", i,j,k, data[i][j][k],&data[i][j][k]);
                        }
                        printf("\n");
                }
                printf("\n");
        }
        for(i = 0; i<3; i++)
        {
                printf("第 %d 行地址 = %p\n",i, data[0][i]);
        }
        printf("二维数组行地址\n");
        for(i = 0; i<3; i++)
        {
                printf("三维数组第 %d 行\n", i);
                for(j = 0; j<3; j++)
                {
                        printf("二维数组第 %d 行地址 = %p %p \n",j, data[i][j], *(data[i] + j));
                }
        }
        return 0;
}
```

输出：

```
000=0 addr 003BFCD0 001=1 addr 003BFCD4 002=2 addr 003BFCD8
010=3 addr 003BFCDC 011=4 addr 003BFCE0 012=5 addr 003BFCE4
020=6 addr 003BFCE8 021=7 addr 003BFCEC 022=8 addr 003BFCF0

100=9 addr 003BFCF4 101=10 addr 003BFCF8 102=11 addr 003BFCFC
110=12 addr 003BFD00 111=13 addr 003BFD04 112=14 addr 003BFD08
120=15 addr 003BFD0C 121=16 addr 003BFD10 122=17 addr 003BFD14

200=18 addr 003BFD18 201=19 addr 003BFD1C 202=20 addr 003BFD20
210=21 addr 003BFD24 211=22 addr 003BFD28 212=23 addr 003BFD2C
220=24 addr 003BFD30 221=25 addr 003BFD34 222=26 addr 003BFD38

第 0 行地址 = 003BFCD0
第 1 行地址 = 003BFCDC
第 2 行地址 = 003BFCE8

二维数组行地址

三维数组第 0 行

二维数组第 0 行地址 = 003BFCD0 003BFCD0
二维数组第 1 行地址 = 003BFCDC 003BFCDC
二维数组第 2 行地址 = 003BFCE8 003BFCE8

三维数组第 1 行

二维数组第 0 行地址 = 003BFCF4 003BFCF4
二维数组第 1 行地址 = 003BFD00 003BFD00
二维数组第 2 行地址 = 003BFD0C 003BFD0C

三维数组第 2 行

二维数组第 0 行地址 = 003BFD18 003BFD18
二维数组第 1 行地址 = 003BFD24 003BFD24
二维数组第 2 行地址 = 003BFD30 003BFD30
```

在第三层级，当我们解引用时，会看到一维数组及其值。我们通过解引用第二层级的表达式来到达第一层级。因此，*(*(data[i] + i) + k) == data[i][j]+k* 是等价的，并将指向一维数组的元素。而要获取这些地址处的元素，我们需要使用“取值”运算符。

```
*((*(data[i] + i) + k)) == *(data[i][j]+k) = d[i][j][k]
```

下面的代码说明了上述表达式的用法。

***源代码。*** MultiDim11.c



```
#include <stdio.h>
int main(int argc, char* argv[])
{
        int data[3][3][3];
        int i, j, k;
        int count = 0;
        for(i = 0; i<3;i++)
        {
                for(j = 0; j<3; j++)
                {
                        for(k = 0; k <3; k++)
                        {
                                data[i][j][k] = count++;
                        }
                }
        }
        printf("Index=val addr <>\n");
        for(i = 0; i<3;i++)
        {
                for(j = 0; j<3; j++)
                {
                        for(k = 0; k <3; k++)
                        {
                                printf("%d%d%d=%d addr %p ", i,j,k, data[i][j][k],&data[i][j][k]);
                        }
                        printf("\n");
                }
                printf("\n");
        }
        for(i = 0; i<3; i++)
        {
                printf("row %d addr = %p\n",i, data[0][i]);
        }
        printf("2D row address\n");
        for(i = 0; i<3; i++)
        {
                printf("3D %d ROW\n", i);
                for(j = 0; j<3; j++)
                {
                        printf("2D row %d addr = %p %p \n",j, data[i][j], *(data[i] + j));
                }
        }
        printf("1D element address\n");
        for(i = 0; i<3; i++)
        {
                printf("3D %d ROW\n", i);
                for(j = 0; j<3; j++)
                {
                        printf("2D %d row\n", j);
                        for(k = 0; k<3; k++)
                        {
                        printf("%d%d%d = %p val = %d ",i,j,k, *(data[i] + j) + k, *(*(data[i] + j) + k));
                        }
                        printf("\n");
                }
        }
        return 0;
}
```

输出：

```
Index=val addr <>

000=0 addr 0031FD24 001=1 addr 0031FD28 002=2 addr 0031FD2C
010=3 addr 0031FD30 011=4 addr 0031FD34 012=5 addr 0031FD38
020=6 addr 0031FD3C 021=7 addr 0031FD40 022=8 addr 0031FD44

100=9 addr 0031FD48 101=10 addr 0031FD4C 102=11 addr 0031FD50
110=12 addr 0031FD54 111=13 addr 0031FD58 112=14 addr 0031FD5C
120=15 addr 0031FD60 121=16 addr 0031FD64 122=17 addr 0031FD68

200=18 addr 0031FD6C 201=19 addr 0031FD70 202=20 addr 0031FD74
210=21 addr 0031FD78 211=22 addr 0031FD7C 212=23 addr 0031FD80
220=24 addr 0031FD84 221=25 addr 0031FD88 222=26 addr 0031FD8C

row 0 addr = 0031FD24
row 1 addr = 0031FD30
row 2 addr = 0031FD3C

2D row address

3D 0 ROW

2D row 0 addr = 0031FD24 0031FD24
2D row 1 addr = 0031FD30 0031FD30
2D row 2 addr = 0031FD3C 0031FD3C

3D 1 ROW

2D row 0 addr = 0031FD48 0031FD48
2D row 1 addr = 0031FD54 0031FD54
2D row 2 addr = 0031FD60 0031FD60

3D 2 ROW

2D row 0 addr = 0031FD6C 0031FD6C
2D row 1 addr = 0031FD78 0031FD78
2D row 2 addr = 0031FD84 0031FD84

1D element address

3D 0 ROW

2D 0 row
000 = 0031FD24 val = 0 001 = 0031FD28 val = 1 002 = 0031FD2C val = 2
2D 1 row
010 = 0031FD30 val = 3 011 = 0031FD34 val = 4 012 = 0031FD38 val = 5
2D 2 row
020 = 0031FD3C val = 6 021 = 0031FD40 val = 7 022 = 0031FD44 val = 8

3D 1 ROW

2D 0 row
100 = 0031FD48 val = 9 101 = 0031FD4C val = 10 102 = 0031FD50 val = 11
2D 1 row
110 = 0031FD54 val = 12 111 = 0031FD58 val = 13 112 = 0031FD5C val = 14
2D 2 row
120 = 0031FD60 val = 15 121 = 0031FD64 val = 16 122 = 0031FD68 val = 17

3D 2 ROW

2D 0 row
200 = 0031FD6C val = 18 201 = 0031FD70 val = 19 202 = 0031FD74 val = 20
2D 1 row
210 = 0031FD78 val = 21 211 = 0031FD7C val = 22 212 = 0031FD80 val = 23
2D 2 row
220 = 0031FD84 val = 24 221 = 0031FD88 val = 25 222 = 0031FD8C val = 26
```

使用指针变量访问三维数组中的每个元素

访问单个数组元素时，可以采用与二维数组元素访问相同的技术。指针变量必须指向作为每个二维数组组成部分的一维数组的基地址。反过来，这个二维数组又作为整个三维数组的一个单独元素。下面的代码说明了如何实现这一点。

***源代码。*** MultiDim12.c

```
#include <stdio.h>
int main(int argc, char* argv[])
{
        int data[3][3][3];
        int i, j, k;
        int count = 0;
        int *dataptr = NULL;
        for(i = 0; i<3;i++)
        {
                for(j = 0; j<3; j++)
                {
                        for(k = 0; k <3; k++)
                        {
                                data[i][j][k] = count++;
                        }
                }
        }
        for(i = 0; i<3; i++)
        {
                printf("3D %d ROW\n", i);
                for(j = 0; j<3; j++)
                {
                        printf("2D %d row\n", j);
                        dataptr = *(data[i]+j);
                        for(k = 0; k<3; k++)
                        {
                                printf("%d%d%d = %p val = %d ",i,j,k, dataptr, *dataptr++);
                        }
                        printf("\n");
                }
        }
        return 0;
}
```

在上面的代码中，表达式 `*(data[i] + j)` 获取第 i 个二维行，并在该二维行中指向第 j 个一维行的基地址。在表达式 `dataptr = *(data[i]+j)` 中，指针变量 `dataptr` 将指向该一维数组，我们可以通过对同一个 `dataptr` 进行解引用来访问其值，并且还可以通过对指针变量执行递增操作（即 `dataptr++`）来遍历整个数组。

总结

理解并将二维数组视为一维数组的堆叠，将三维数组视为二维数组的堆叠，是本章的主要亮点。此外，重点强调了使用指针进行引用和解引用。本章还阐明了与指针和二维/三维数组相关的晦涩语法的含义。

在下一章中，你将看到关于结构体与指针使用的详细信息。结构体是创建特定数据结构最基础的部分，而指针在操作这些数据结构中扮演着重要角色。

