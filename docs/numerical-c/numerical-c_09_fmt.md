# 9. 文件访问

本章介绍如何将数据移入和移出文件。文件访问的基本命令包括`fopen`（用于打开文件）、`fclose`（用于关闭文件）、`fread`（用于从已打开的文件中读取数据）和`fwrite`（用于向已打开的文件写入数据）。我们稍后还会遇到一两个其他的文件命令。

在前面的章节中，我们已经接触过一些文件访问命令。在第 7 章研究放射性模拟程序时，我们将输出数据写入了一个文件，该文件随后可用于将数据点输入到图形包中以绘制图形。在第 8 章中，我们需要将大量的 12x13 数组数据输入到程序中。我们通过在程序中预设数组来实现这一点。另一种做法是编写一个单独的程序，将相同的数组写入文件——这样我们的第一个程序就可以直接从该文件中读取数据。如果不同的程序需要读取相同的数据，这个想法就很有用。因此，我们只需创建一次文件，然后任何程序都可以读取它。

我们将在本章中探讨这些技术。

## 第一个写入文件的程序

在第 7 章的`radioact`程序中，我们将图形的坐标写入了一个名为`"radioact.dat"`的文件。程序中有一个指针，指向我们正在访问的文件。我们在程序开头使用指令`FILE *fptr`声明了该指针。星号`*`表示该变量是一个指针。它的名称是`fptr`，每当我们在程序中访问该文件时，都会使用`fptr`。我们使用`fopen`命令来设置指针的值。在程序中，我们有：

```
fptr = fopen("radioact.dat","w");
```

这表示我们要创建一个名为“radioact.dat”的文件。`"w"`表示我们想要对该文件进行写入访问。`fopen`命令返回一个指针，该指针被存储在`fptr`中。代码如下所示。

```
/*radioact4A */
/* radioactive decay simulation */
#define _CRT_SECURE_NO_WARNINGS
#include 
#include 
#include 
#include 
main()
{
int j,timelimit,nuc;
double randnumber,timeinc,lambda,timecount,probunittime;
FILE *fptr; /* pointer to file */
time_t  t;
srand((unsigned) time(&t)); /* random number generator seed */
fptr=fopen("radioact.dat","w");
/* Ask user to input specific data */
/* initial number of nuclei, the value of lambda, time for experiment */
printf("Enter initial number of nuclei : ");
scanf("%d",&nuc);
printf("Enter lambda : ");
scanf("%lf",&lambda);
printf("Enter time  : ");
scanf("%d",&timelimit);
/* time increment of loop */
timeinc=0.001/lambda;
printf("Time increment :%lf",timeinc);
/* (delta t * lambda) */
probunittime=0.001*lambda;
timecount=0;
/* Monte Carlo loop */
while(timecount<=timelimit)
{
fprintf(fptr,"%lf %d\n",timecount,nuc);/* write two items to file */
timecount=timecount+timeinc;
for(j=0;j<=nuc;j++)
{
randnumber=rand()%1000;
randnumber=randnumber/1000;
/* Monte Carlo method checks random number less than (delta t * lambda) */
if(randnumber<=probunittime)
nuc=nuc-1;/* If less, then prob. that nucleus has decayed */
if(nuc<=0)
goto nuclimitreached;
}
}
nuclimitreached:      fclose(fptr); /* nuclei limit or time limit reached */
}
```

在这个程序中，我们使用`fprintf`命令来写入文件。除了将数据写入文件而非屏幕之外，其形式与`printf`几乎相同。因此，我们这里使用了：

```
fprintf(fptr,"%f %d\n",timecount,nuc);
```

从外观上看，这与`printf`类似，只是我们将数据写入了由`fptr`指向的文件。我们将变量`timecount`和`nuc`写入文件。当所有数据都写入文件后，我们调用：

```
fclose(fptr);
```

这会关闭由`fptr`指向的文件。

我们在`randwalk`程序中做了类似的事情。这里我们打开一个名为“randwalk.dat”的文件，并在`fopen`调用中提供参数`"w"`，表示我们要写入该文件。这里指向文件的指针名为“output”。然后我们在`fprintf`调用中使用这个名称来写入数据，并在`fclose`中关闭文件。

随机游走程序如下所示。

```
/* randwalk6 */
/* simple random walk simulation in 1 dimension */
#define _CRT_SECURE_NO_WARNINGS
#include 
#include 
#include 
#include 
FILE *output;
time_t  t;
main()
{
int i;
double xrand;
double x,randwalkarr[20001];
output= fopen ("randwalk6.dat", "w");      /* external file name */
for (i=0; i<=20000; i++)
randwalkarr [i]=0.0;               /* clear array */
srand((unsigned) time(&t));               /* set the number generator */
x=0.0;
for (i=1;i<=20000; i++)
{
/* generate x random number */
xrand=rand()%1000;
xrand=xrand/1000;
if(xrand<0.5)
x=x+1.0;
else
x=x-1.0;
randwalkarr[i] = sqrt(x*x);/* store randwalkarr to total */
}
/* Write values to file */
for (i=0; i<=200; i++)
{
fprintf(output,"%d %lf\n", i, randwalkarr[i*100]);
}
fclose (output);
}
```

在这个例子中，我们的`fprintf`写入了变量`i`和`randwalkarr[i*100]`中包含的值。

你可以运行你的`radioact`程序和`randwalk`程序，然后在每个程序运行后，检查每个程序生成的文件。在每种情况下，你都可以查看收集到的数据。在相关章节中，你可以看到通过将这些数据导入到 Graph 包中生成的图形。

## 写入大型数据文件

我们的下一个程序将我们在矩阵章节中使用的 12x13 数组写入一个文件。该数组在程序中的定义方式与第 8 章的程序中相同。我们将其复制到输出数组中。在这个程序中，我们使用了一个结构体定义。这种定义的使用方式将在本章后面更清楚地说明。它主要用于当我们想要多次将相同类型的数据写入文件时，例如，如果我们有一个包含学院人员姓名、年龄和考试成绩的文件。我们会为每个人创建一个结构体，该结构体将包含此人的年龄、姓名和考试成绩。年龄和考试成绩可以在结构体中使用`int`，而姓名可以使用`char`数组，如下所示。

```
struct Examdata {
int age;
char name[15];
int examscore;
};
```

我们会为每个要写入文件的学生设置一个这样的结构体。

对于我们的 12x13 数组，我们只需在结构体中包含该数组。我们通过`data_record.matrix`来引用它。在这个程序中，我们的输出文件名为`"testaug.bin"`，我们希望该文件保存二进制类型的数据，因此我们在`fopen`命令中使用了`"wb"`表示写入二进制。代码如下所示。

# C语言文件读写操作

## 文件写入

这里文件指针被称为`ptr`。如果调用`fopen`命令时出现任何问题，它将向`fptr`返回一个错误代码。命令`if(!ptr)`会检查这一点，如果检测到错误，它会输出相应的错误信息并关闭程序。

```c
/* filewriteE */
#define _CRT_SECURE_NO_WARNINGS
#include
#include 
int main()
{
struct record
{
double matrix[12][13];
};
int /*counter,*/ i, j;
FILE *ptr;
struct record data_record;
size_t r1;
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
/* Copy preset array to output array */
for (i = 0;i < 12;i++)
{
for (j = 0;j < 13;j++)
{
data_record.matrix[i][j] = inmat[i][j];
}
}
/* Open output file (write/binary) */
ptr = fopen("testaug.bin", "wb");
if (!ptr)
{
printf("Can not open file");
return 1;
}
/* Write output matrix to output file */
r1 = fwrite(data_record.matrix, sizeof(data_record.matrix), 1, ptr);
printf("wrote %d elements \n", r1);
printf("size of data_record.matrix is %d \n", sizeof(data_record.matrix));
/* Print matrix written to file */
for (i = 0;i < 12;i++)
{
for (j = 0;j < 13;j++)
{
data_record.matrix[i][j] = inmat[i][j];
printf("data_record.matrix[%d][%d] = %lf \n", i, j, data_record.matrix[i][j]);
}
}
fclose(ptr);
return 0;
}
```

在这种情况下，数据是使用`fwrite`命令写入文件的。`fwrite`命令有四个参数。

```c
fwrite(data_record.matrix, sizeof(data_record.matrix),1,ptr);
```

这里第一个参数是`data_record.matrix`，它是包含要写入数据的结构体。第二个参数是该结构体的大小。第三个参数是1，表示我们要写入一个结构体。第四个参数是指向我们要写入的文件的文件指针。

数据写入后，我们调用`fclose`来关闭文件。

## 文件读取

我们可以编写一个程序，仅用于读取文件并将其中的所有数据输出到屏幕上，以此作为测试。该程序与写入程序类似，区别在于打开文件时，我们在`fopen`命令中使用了“`rb`”，这表示文件将以二进制模式进行读取。为了读取数据，我们使用`fread`函数，其参数与写入程序中的`fwrite`相同，但它会将文件中的结构体读取到输入数组中。我们通过`data_record.matrix`来引用它。代码如下所示。

```c
/* filereadE */
#define _CRT_SECURE_NO_WARNINGS
#include
#include 
struct record
{
double matrix[12][13];
};
int main()
{
int counter, i;
FILE *ptr;
struct record data_record;
size_t r1;
/* 打开输入文件（读取/二进制） */
ptr = fopen("testaug.bin", "rb");
if (!ptr)
{
printf("无法打开文件") ;
return 1;
}
/* 从输入文件读取输入矩阵 */
r1 = fread(data_record.matrix, sizeof(data_record.matrix), 1, ptr);
printf("读取了 %d 个元素 \n", r1);
printf("结构体 record 的大小为 %d \n", sizeof(struct record));
/* 打印从文件读取的矩阵 */
for (counter = 0; counter < 12; counter++)
{
for (i = 0; i < 13; i++)
{
printf("matrix[%d][%d] = %lf \n", counter, i, data_record.matrix[counter][i]);
}
}
fclose(ptr);
return 0;
}
```

我们打印出读取的内容，以检查写入程序和读取程序是否都能正常工作。最后，我们关闭文件。

## 医疗记录文件

本章的下一个程序展示了如何将包含不同类型数据的结构体写入文件。在这个例子中，数据是关于不同患者的医疗数据，这些患者可能注册在同一个家庭医生名下。数据包含他们的患者标识符、姓名和血压。结构体定义如下所示。

```c
struct Patient {
int PatientID;
char name[13];
int BloodPressure;
};
```

每位患者对应一个这样的结构体。第一个程序创建了一个包含这些数据的文件。每位患者的结构体数据在程序开始时被预设好。代码如下所示。

# /* filewrite */

```c
/* filewrite */
/* 从文件读取 */
/* 顺序打印出所有记录 */
/* 查找特定记录并打印 */
#define _CRT_SECURE_NO_WARNINGS
#include
struct Patient {
    int PatientID;
    char name[13];
    int BloodPressure;
};
int main()
{
    int i, numread;
    FILE *fp;
    struct Patient s1;
    struct Patient s2;
    /* 预设每位患者的数据 */
    struct Patient s10 = { 10,"Brown       ",50 };
    struct Patient s11 = { 11,"Jones       ",51 };
    struct Patient s12 = { 12,"White       ",52 };
    struct Patient s13 = { 13,"Green       ",53 };
    struct Patient s14 = { 14,"Smith       ",54 };
    struct Patient s15 = { 15,"Black       ",55 };
    struct Patient s16 = { 16,"Allen       ",56 };
    struct Patient s17 = { 17,"Stone       ",57 };
    struct Patient s18 = { 18,"Evans       ",58 };
    struct Patient s19 = { 19,"Royle       ",59 };
    struct Patient s20 = { 20,"Stone       ",60 };
    struct Patient s21 = { 21,"Weeks       ",61 };
    struct Patient s22 = { 22,"Owens       ",62 };
    struct Patient s23 = { 23,"Power       ",63 };
    struct Patient s24 = { 24,"Bloom       ",63 };
    struct Patient s28 = { 28,"Haver       ",68 };
    struct Patient s29 = { 29,"James       ",69 };
    /* 打开患者文件 */
    fp = fopen("patients.bin", "w") ;
    /* 将每位患者的详细信息写入文件 */
    /* 数据来自上面定义的结构体 */
    fwrite(&s10, sizeof(s1), 1, fp);
    fwrite(&s11, sizeof(s1), 1, fp);
    fwrite(&s12, sizeof(s1), 1, fp);
    fwrite(&s13, sizeof(s1), 1, fp);
    fwrite(&s14, sizeof(s1), 1, fp);
    fwrite(&s15, sizeof(s1), 1, fp);
    fwrite(&s16, sizeof(s1), 1, fp);
    fwrite(&s17, sizeof(s1), 1, fp);
    fwrite(&s18, sizeof(s1), 1, fp);
    fwrite(&s19, sizeof(s1), 1, fp);
    fwrite(&s20, sizeof(s1), 1, fp);
    fwrite(&s21, sizeof(s1), 1, fp);
    fwrite(&s22, sizeof(s1), 1, fp);
    fwrite(&s23, sizeof(s1), 1, fp);
    fwrite(&s24, sizeof(s1), 1, fp);
    fwrite(&s28, sizeof(s1), 1, fp);
    fwrite(&s29, sizeof(s1), 1, fp);
    /* 关闭文件 */
    fclose(fp);
    /* 重新打开文件 */
    fopen("patients.bin", "r");
    /* 读取并打印文件中的所有记录 */
    for (i = 0;i < 17;i++)
    {
        numread = fread(&s2, sizeof(s2), 1, fp);/* 读取到结构体 s2 中 */
        if (numread == 1)
        {
            /*printf( "读取的项目数 = %d ", numread );*/
            /* 通过 s2.PatientID 等方式引用结构体元素 */
            printf("\n 患者 ID : %d", s2.PatientID);
            printf("\n 姓名 : %s", s2.name);
            printf("\n 血压 : %d", s2.BloodPressure);
        }
        else {
            /* 如果读取时发生错误，则打印消息 */
            if (feof(fp))
                printf("读取 patients.bin 出错：意外到达文件末尾，fp 为 %p\n", fp);
            else if (ferror(fp))
            {
                perror("读取 patients.bin 出错");
            }
        }
    }
    /* 关闭文件 */
    fclose(fp);
}
```

我们首先打开文件。指令是

`fp = fopen("patients.bin", "w");`

其中 `patients.bin` 是文件名，`fp` 是文件指针。

我们使用多个 `fwrite` 调用将数据写入文件。

我们关闭文件，然后重新打开它，以便检查写入的内容。在读取部分，我们有

`numread=fread(&s2, sizeof(s2), 1, fp);`

其中 `numread` 是读取到的结构体数量。根据 `fread` 中的第三个参数，我们期望读取到一个结构体。如果 `numread` 为 1，我们就打印该记录。如果它不为 1，我们就检查错误。通过调用 `feof(fp)` 命令，我们可以检查是否意外到达了文件末尾。如果是，则打印相应的消息。

最后，我们关闭文件。

# /* filereadCh */

我们的下一个程序将读取并显示文件中的数据。同样，我们打开文件，这次是只读模式（在 `open` 调用中使用 `"r"`）。

以下代码展示了这一点。

```c
/* filereadCh */
/* 从文件读取 */
/* 顺序读取并打印 */
/* 读取并打印特定记录 */
#define _CRT_SECURE_NO_WARNINGS
#include
struct Patient {
    int PatientID;
    char name[13];
    int BloodPressure;
};
int main()
{
    FILE *fp;
    struct Patient s2;
    int numread, i;
    /* 打开患者文件 */
    fp = fopen("patients.bin", "r") ;
    for (i = 0;i  63)
    {
        /* 打印所有血压高于 63 的患者姓名 */
        printf("\nName : %s", s2.name);
    }
}
    /* 回到文件开头 */
    rewind(fp);
    /* 读取并打印文件中的前 3 位患者 */
    numread = fread(&s2, sizeof(s2), 1, fp);
    if (numread == 1)
    {
        printf("\nPatientID : %d", s2.PatientID);
        printf("\nName : %s", s2.name);
        printf("\nBloodPressure : %d", s2.BloodPressure);
    }
    numread = fread(&s2, sizeof(s2), 1, fp);
    if (numread == 1)
    {
        printf("\nPatientID : %d", s2.PatientID);
        printf("\nName : %s", s2.name);
        printf("\nBloodPressure : %d", s2.BloodPressure);
    }
    numread = fread(&s2, sizeof(s2), 1, fp);
    if (numread == 1)
    {
        printf("\nPatientID : %d", s2.PatientID);
        printf("\nName : %s", s2.name);
        printf("\nBloodPressure : %d", s2.BloodPressure) ;
    }
    /* 关闭文件 */
    fclose(fp);
}
```

我们在 `fread` 中指定要将数据读入程序中的结构体。这里的结构体是 `s2`，在程序顶部，我们有与 `filewrite` 程序相同的结构体定义。在 `s2` 的定义中，我们将其标识为 `"structure Patient"` 类型。这与 `int` 定义程序顶部 `numread` 的类型方式相同。

我们关闭文件然后重新打开，以说明我们可以用文件访问操作做什么。

除了关闭并重新打开文件，我们还可以调用 `rewind`，它将文件指针重置到开头。

# 文件操作与结构体遍历示例

## 程序一：顺序查找与条件打印
首先，我们要找到 `PatientID` 为 23 的患者。我们设置一个 `for` 循环来依次读取每个结构体，并检查其 `PatientID` 是否为 23。如果是，程序会打印该患者的姓名，然后使用 `"break"` 退出循环。我们将文件倒回到开头。这次我们要找出所有血压高于 63 的患者。我们再次设置一个 `for` 循环来遍历文件中的每个结构体。如果血压高于 63，我们就打印该患者的姓名。这次我们没有从 `for` 循环中 `break`，因为可能有不止一个患者的血压高于 63。

最后，我们再次倒回文件，只打印文件中的前三位患者，并展示变量 `numread` 的用法。

## 程序二：使用 `fseek` 进行文件定位与覆盖
我们的最后一个程序展示了 `fseek` 命令的用法。该命令允许你直接访问文件中的不同位置。代码与之前的程序类似，但它展示了 `fseek` 的实用性。

代码如下。

```c
/* fileseek6ra */
/* 从文件读取 */
/* 顺序读取并打印 */
/* 读取并打印特定记录 */
/* 仅在找到记录时进行 seek（不回到开头） */
#define _CRT_SECURE_NO_WARNINGS
#include
struct Patient {
int PatientID;
char name[13];
int BloodPressure;
};
int main()
{
FILE *fp;
/*FILE *fpout;*/
struct Patient s2;
struct Patient s1 = { 68,"Warne       ",95 };
int numread, i;
int posn;
long int minusone = -1;
/* 打开患者文件 */
fp = fopen("patients.bin", "r+");
for (i = 0;i < 18;i++)
{
/* 从文件中顺序读取每位患者数据 */
fread(&s2, sizeof(s2), 1, fp);
if (s2.PatientID == 23)
{
/* 打印 PatientID 为 23 的患者姓名 */
printf("\nName : %s", s2.name);
break;
}
}
/* 回到文件开头 */
rewind(fp);
for (i = 0;i < 18;i++)
{
/* 从文件中顺序读取每位患者数据 */
fread(&s2, sizeof(s2), 1, fp);
if (s2.BloodPressure > 63)
{
/* 打印所有血压高于 63 的患者姓名 */
printf("\nName : %s", s2.name);
}
}
/* 回到文件开头 */
rewind(fp);
/* 读取并打印文件中的前 3 位患者 */
numread = fread(&s2, sizeof(s2), 1, fp);
if (numread == 1)
{
printf("\nPatientID : %d", s2.PatientID) ;
printf("\nName : %s", s2.name);
printf("\nBloodPressure : %d", s2.BloodPressure);
}
numread = fread(&s2, sizeof(s2), 1, fp);
if (numread == 1)
{
printf("\nPatientID : %d", s2.PatientID);
printf("\nName : %s", s2.name);
printf("\nBloodPressure : %d", s2.BloodPressure);
}
numread = fread(&s2, sizeof(s2), 1, fp);
if (numread == 1)
{
printf("\nPatientID : %d", s2.PatientID);
printf("\nName : %s", s2.name);
printf("\nBloodPressure : %d", s2.BloodPressure);
}
/* 演示使用 fseek 移动文件中的当前位置 */
/* 然后用新结构体覆盖当前位置的结构体 */
posn = ftell(fp);/* 查找当前文件位置 */
printf("\n file posn is : %d", posn);/* 打印当前文件位置 */
/* 文件指针现在指向文件中的第 4 个（下一个）记录 */
fseek(fp, minusone*sizeof(s2), SEEK_CUR);/* 将其设置回指向第三个 */
posn = ftell(fp);/* 查找当前文件位置 */
printf("\n file posn is : %d", posn);/* 打印当前文件位置 */
fwrite(&s1, sizeof(s1), 1, fp);/* 覆盖该位置（第三个）的内容 */
fclose(fp);
fp = fopen("patients.bin", "r") ;
for (i = 0;i < 18;i++)
{
/* 从文件中顺序读取每位患者数据 */
fread(&s2, sizeof(s2), 1, fp);
/* 打印每位患者的 ID、姓名和血压 */
printf("\nPatientID : %d", s2.PatientID);
printf("\n Name : %s", s2.name);
printf("\nBloodPressure : %d", s2.BloodPressure);
}
/* 关闭文件 */
fclose(fp);
}
```

在这个程序中，我们首先读取整个文件并将其内容打印到屏幕上。我们需要这样做来测试我们下一步操作是否成功。现在我们移动到上一个程序的中段，即我们从文件中读取前三个结构体的地方。

文件的位置现在位于第四个结构体的开头。我们使用 `ftell` 命令来确认这一点。`ftell` 只是返回文件的当前位置。然后我们将其打印出来。接着我们调用 `fseek` 命令，如下所示。

```c
fseek(fp, -sizeof(s2), SEEK_CUR);
```

它的作用是获取当前文件位置（`SEEK_CUR`）并向后移动一个结构体。这是通过 `fseek` 中的 `-sizeof(s2)` 参数实现的。`sizeof` 前面的负号表示向后移动。我们可以通过调用 `fseek` 并传入 `-2*sizeof(s2)` 来向后移动两个结构体。或者，我们可以通过调用 `fseek` 并传入 `3*sizeof(s2)` 来向前移动三个结构体。注意，这个参数前面没有负号。在这种情况下，它会将文件位置向前移动三个结构体。注意，在 `fseek` 的代码中，我们没有直接指定 `-sizeof`，而是使用了预定义的 `long int minusone`，我们将其预设为 -1。然后我们使用 `minusone*sizeof(s2)`。

在我们的程序中，我们向后移动了一个结构体。现在我们可以向文件写入一个新的结构体，这会覆盖该位置的现有结构体。最后，我们可以打印文件以显示覆盖操作的效果。我们可以将现在的文件与我们在执行覆盖操作之前程序启动时的文件进行比较。

## 扩展的结构体定义
我们可以扩展文件，使其包含更多关于患者的信息，以便寻找疾病趋势或两种疾病之间可能的关联。扩展后的结构如下所示。

```c
struct Patient {
int PatientID;
char name[13];
int BloodPressure;
char allergies;
char leukaemia;
char anaemia;
char asthma;
char epilepsy;
char famepil;
};
```

结构中新增元素的信息仅用 `y` 或 `n` 表示患者是否曾患过其中任何一种疾病。最后一个元素 `"famepil"` 表示，如果你本人从未患过癫痫，但你的家族中有人患过。

相应的程序如下所示。

# 患者记录文件操作示例

本段代码展示了如何将结构体数组（代表患者信息）写入二进制文件，然后从同一文件中读取并打印这些记录。

```c
/* filewritepatients */
/* reads from file */
/* prints out the records sequentially */
#define _CRT_SECURE_NO_WARNINGS
#include <stdio.h>
struct Patient {
    int PatientID;
    char name[13];
    int BloodPressure;
    char allergies;
    char leukaemia;
    char anaemia;
    char asthma;
    char epilepsy;
    char famepil;
};
int main()
{
    int i, numread ;
    FILE *fp;
    struct Patient s1;
    struct Patient s2;
    /* Preset data for each patient */
    struct Patient s10 = { 10,"Brown       ",50,'y','n','n','y','n','y' };
    struct Patient s11 = { 11,"Jones       ",51,'y','y','n','y','y','n' };
    struct Patient s12 = { 12,"White       ",52,'y','n','y','y','n','n' };
    struct Patient s13 = { 13,"Green       ",53,'y','n','y','y','n','n' };
    struct Patient s14 = { 14,"Smith       ",54,'y','y','n','y','y','n' };
    struct Patient s15 = { 15,"Black       ",55,'y','n','n','y','n','n' };
    struct Patient s16 = { 16,"Allen       ",56,'y','n','n','y','n','y' };
    struct Patient s17 = { 17,"Stone       ",57,'y','n','n','y','y','n' };
    struct Patient s18 = { 18,"Evans       ",58,'y','y','n','y','n','n' };
    struct Patient s19 = { 19,"Royle       ",59,'y','n','y','y','n','n' };
    struct Patient s20 = { 20,"Stone       ",60,'y','y','n','y','n','n' };
    struct Patient s21 = { 21,"Weeks       ",61,'y','n','n','y','y','y' };
    struct Patient s22 = { 22,"Owens       ",62,'y','n','n','y','y','y' };
    struct Patient s23 = { 23,"Power       ",63,'y','n','n','y','n','n' };
    struct Patient s24 = { 24,"Bloom       ",63,'y','n','y','y','n','n' };
    struct Patient s28 = { 28,"Haver       ",68,'y','y','n','y','n','n' };
    struct Patient s29 = { 29,"James       ",69,'y','y','n','y','n','n' };
    /* Open the Patients file */
    fp = fopen("patientex.bin", "w");
    /* Write details of each patient to file*/
    /* From the structures defined above */
    fwrite(&s10, sizeof(s1), 1, fp);
    fwrite(&s11, sizeof(s1), 1, fp);
    fwrite(&s12, sizeof(s1), 1, fp);
    fwrite(&s13, sizeof(s1), 1, fp);
    fwrite(&s14, sizeof(s1), 1, fp);
    fwrite(&s15, sizeof(s1), 1, fp);
    fwrite(&s16, sizeof(s1), 1, fp) ;
    fwrite(&s17, sizeof(s1), 1, fp);
    fwrite(&s18, sizeof(s1), 1, fp);
    fwrite(&s19, sizeof(s1), 1, fp);
    fwrite(&s20, sizeof(s1), 1, fp);
    fwrite(&s21, sizeof(s1), 1, fp);
    fwrite(&s22, sizeof(s1), 1, fp);
    fwrite(&s23, sizeof(s1), 1, fp);
    fwrite(&s24, sizeof(s1), 1, fp);
    fwrite(&s28, sizeof(s1), 1, fp);
    fwrite(&s29, sizeof(s1), 1, fp);
    /* Close the file */
    fclose(fp);
    /* Reopen the file */
    fopen("patientex.bin", "r");
    /* Read and print out all of the records on the file */
    for (i = 0;i < 17;i++)
    {
        numread = fread(&s2, sizeof(s2), 1, fp);
        if (numread == 1)
        {
            /*printf( "Number of items read = %d ", numread );*/
            printf("\nPatientID : %d", s2.PatientID) ;
            printf("\nName : %s", s2.name);
            printf("\nBloodPressure : %d", s2.BloodPressure);
            printf("\nAllergies %c leukaemia %c anaemia %c", s2.allergies, s2.leukaemia, s2.anaemia);
            printf("\nAsthma %c epilepsy %c famely epilepsy %c", s2.asthma, s2.epilepsy, s2.famepil);
        }
        else {
            /* If an error occurred on read then print out message */
            if (feof(fp))
                printf("Error reading patients.bin : unexpected end of file fp is %p\n", fp);
            else if (ferror(fp))
            {
                perror("Error reading patients.bin");
            }
        }
    }
    /* Close the file */
    fclose(fp);
}
```

我们将在本章的练习部分探讨如何查询此文件。

## 公司记录文件

下一个文件使用示例涉及一个包含多家公司数据的文件。这里的数据只是你可以存储的公司信息类型的一个示例，以及如何利用这些信息预测商业实践趋势。下面展示的程序创建了数据文件。该文件名为 `Companyex.bin`。文件中每个公司条目所使用的结构如下所示。

```c
struct Company {
    int CompanyID;
    char companyname[13];
    float salesprofitpct; /* 利润占销售额的百分比 */
    float totalctrypop; /* 所有销售国家的总人口（以百万计） */
    float advertpct; /* 广告费用占销售额的百分比 */
    float salprofpct; /* 总工资占利润的百分比 */
    float mwpct; /* 女性员工占总员工数的百分比 */
    float alienwpct; /* 外籍员工占总员工数的百分比 */
};
```

结构的第一个元素只是一个用于标识公司的 `ID`。接着是公司名称。其他元素则是我们感兴趣的详细信息。我们为每家公司存储以下数据：利润除以销售额得到的百分比、所有销售国家的总人口、广告成本除以销售额得到的百分比、总工资支出除以销售额得到的百分比、女性员工数除以总员工数得到的百分比，以及最后，外籍员工数除以非外籍员工数得到的百分比。

程序为多家公司设置了结构体，然后将其写入文件。程序如下所示。

```c
/* filewriteex3 */
/* 创建公司文件 */
/* 顺序打印出所有记录 */
#define _CRT_SECURE_NO_WARNINGS
#include
struct Company {
int CompanyID;
char companyname[13];
double salesprofitpct;/* 利润占销售额的百分比 */
double totalctrypop;/* 销售覆盖国家的总人口（单位：百万） */
double advertpct;/* 广告费用占销售额的百分比 */
double salprofpct;/* 总工资占利润的百分比 */
double mwpct;/* 女性员工占总员工数的百分比 */
double alienwpct;/* 外籍员工占总员工数的百分比 */
};
int main()
{
int i, numread;
FILE *fp;
struct Company s1 ;
struct Company s2;
/* 为每个要写入输出文件的公司预设一个结构体 */
struct Company s10 = { 10,"Brown Co    ",20.2,402,0.3,45.5,43.2,2.7 };
struct Company s11 = { 11,"CompuFix    ",1.3,354,2.6,60.3,27.5,1.6 };
struct Company s12 = { 12,"Wall's      ",12.6,766,5.8,14.7,54.6,3.8 };
struct Company s13 = { 13,"Goldman Inc ",29.5,876,12.6,21.6,43.9,9.3 };
struct Company s14 = { 14,"Stocks LLC  ",0.7,1252,8.2,18.4,38.4,3.8 };
struct Company s15 = { 15,"Black & Blue",1.4,984,5.8,12.7,27.9,10.6 };
struct Company s16 = { 16,"Allenby     ",52.8,1325,32.9,14.3,47.2,3.9 };
struct Company s17 = { 17,"StoneWorks  ",16.3,1548,4.6,28.9,51.3,4.1 };
struct Company s18 = { 18,"Evans LLC   ",51.0,1006,19.6,51.7,43.7,11.7 };
struct Company s19 = { 19,"Royle & Co  ",19.6,983,14.3,26.2,48.1,12.3 };
struct Company s20 = { 20,"Stone Inc   ",24.8,1030,8.5,13.5,34.6,5.6 };
struct Company s21 = { 21,"WeeksAway   ",16.9,547,0.9,12.9,43.9,2.9 };
struct Company s22 = { 22,"Owens Co    ",45.7,792,2.7,31.6,33.6,1.7 };
struct Company s23 = { 23,"PowerTools  ",32.6,1563,17.5,29.3,51.8,13.3 };
struct Company s24 = { 24,"Bloom       ",27.2,1869,23.9,18.7,40.4,9.6 };
struct Company s28 = { 28,"HaverGoodOne",33.8,489,3.6,12.7,43.8,3.7 };
struct Company s29 = { 29,"James & Co  ",15.5,639,17.4,15.9,36.5,4.5 };
/* 打开公司文件 */
fp = fopen("Companyex.bin", "w");
/* 将每个公司的详细信息写入文件 */
/* 数据来自上面定义的结构体 */
fwrite(&s10, sizeof(s1), 1, fp) ;
fwrite(&s11, sizeof(s1), 1, fp);
fwrite(&s12, sizeof(s1), 1, fp);
fwrite(&s13, sizeof(s1), 1, fp);
fwrite(&s14, sizeof(s1), 1, fp);
fwrite(&s15, sizeof(s1), 1, fp);
fwrite(&s16, sizeof(s1), 1, fp);
fwrite(&s17, sizeof(s1), 1, fp);
fwrite(&s18, sizeof(s1), 1, fp);
fwrite(&s19, sizeof(s1), 1, fp);
fwrite(&s20, sizeof(s1), 1, fp);
fwrite(&s21, sizeof(s1), 1, fp);
fwrite(&s22, sizeof(s1), 1, fp);
fwrite(&s23, sizeof(s1), 1, fp);
fwrite(&s24, sizeof(s1), 1, fp);
fwrite(&s28, sizeof(s1), 1, fp);
fwrite(&s29, sizeof(s1), 1, fp);
/* 关闭文件 */
fclose(fp);
/* 重新打开文件 */
fopen("Companyex.bin", "r");
/* 读取并打印文件中的所有记录 */
for (i = 0;i < 17;i++)
{
numread = fread(&s2, sizeof(s2), 1, fp);
if (numread == 1)
{
printf("\nCompanyID : %d", s2.CompanyID) ;
printf("\ncompanyname : %s", s2.companyname);
printf("\nprofit as a percentage of sales : %lf", s2.salesprofitpct);
printf("\ntotal populations countries for sales (in millions) %lf ", s2.totalctrypop);
printf("\nAdvertising as a percentage of sales %lf ", s2.advertpct);
printf("\nTotal salaries as a percentage of profit %lf ", s2.salprofpct);
printf("\nWomen as a percentage of total workers %lf ", s2.mwpct);
printf("\nForeign workers as a percentage of total %lf ", s2.alienwpct);
}
else {
/* 如果读取时发生错误，则打印提示信息 */
if (feof(fp))
printf("Error reading Companys.bin : unexpected end of file fp is %p\n", fp);
else if (ferror(fp))
{
perror("Error reading Companys.bin");
}
}
}
/* 关闭文件 */
fclose(fp);
}
```

所有结构体写入文件后，程序关闭文件，然后重新打开它，读取并打印文件中的所有数据。我们将在本章的练习部分探讨如何查询这个文件。

### 练习

1.  对于扩展后的患者文件，我们希望编写一个程序来收集重要信息。因此，我们可以扩展读取原始较小文件的程序。新程序应首先读取文件中的所有结构体，并打印出每个患者或每个元素。然后关闭文件并重新打开。现在，我们要读取每个患者的数据，并打印出同时患有哮喘和癫痫的患者。我们可以打印出他们的名字。同时，我们需要统计同时患有哮喘和癫痫的患者人数，并计算该人数占文件总患者数的百分比。

2.  现在，我们要对公司文件执行与问题 1 类似的操作。首先，我们扩展本章中用于读取文件的程序，以便能够读取扩展后的文件。同样，我们首先读取文件中的所有数据并打印出来。然后关闭文件并重新打开。接下来，我们遍历文件中的每个公司，筛选出女性员工占比超过 40%且销售利润占比超过 40%的公司。找到这些公司后，将其打印出来。我们还需要计算这些公司的数量占总公司数的百分比，并打印出这个百分比。