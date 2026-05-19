# 第 2 章 结构体

在本章中，我们将解释以下内容：

*   什么是结构体
*   如何声明结构体
*   如何使用 `typedef` 更方便地处理结构体
*   如何处理结构体数组
*   如何搜索结构体数组
*   如何对结构体数组进行排序
*   如何声明*嵌套*结构体
*   如何使用结构体处理分数
*   如何使用结构体解决“投票”问题
*   如何将结构体传递给函数

2.1 定义结构体

在 C 语言中，结构体是一个或多个变量（可能类型不同）的集合，它们被组合在一个名称下以便于处理。

在许多情况下，我们需要处理关于某个实体或对象的数据，但这些数据由各种类型的项组成。例如，一个学生的数据（*学生记录*）可能包含多个*字段*，如姓名、地址和电话号码（均为字符串类型）、所修课程数量（整数）、应付费用（浮点数）、课程名称（字符串）、获得的成绩（字符）等等。

一辆汽车的数据可能包括制造商、型号和注册号（字符串）、座位容量和燃油容量（整数）、里程和价格（浮点数）。对于一本书，我们可能希望存储作者和书名（字符串）、价格（浮点数）、页数（整数）、装订类型——精装、平装、螺旋装订（字符串）以及库存数量（整数）。

假设我们想在一个程序中存储 100 名学生的数据。一种方法是为每个字段设置一个单独的数组，并使用下标将字段链接在一起。因此，`name[i]`、`address[i]`、`fees[i]` 等指的是第 *i* 个学生的数据。

这种方法的问题是，如果字段很多，处理多个并行数组会变得笨拙且不便。例如，假设我们想通过参数列表将学生的数据传递给一个函数。这将涉及传递多个数组。此外，如果我们按姓名对学生进行排序，例如，每次交换两个姓名时，我们还必须编写语句来交换其他数组中的数据。在这种情况下，使用 C 语言的结构体会很方便。

2.2 如何声明结构体

考虑在程序中存储日期的问题。一个日期由三部分组成：日、月和年。这些部分中的每一个都可以用整数表示。例如，日期“2006 年 9 月 14 日”可以用日（14）、月（9）和年（2006）来表示。我们说一个日期由三个*字段*组成，每个字段都是一个整数。

如果需要，我们也可以使用月份的*名称*（而不是其数字）来表示日期。在这种情况下，一个日期由三个字段组成，其中一个是字符串，另外两个是整数。

在 C 语言中，我们可以使用关键字 `struct` 将*日期类型*声明为*结构体*。考虑以下声明：

```
        struct date {int day, month, year;};
```

它由单词 `struct` 后跟我们为结构体选择的某个名称（示例中为 `date`）组成；然后是包含在左右花括号中的字段声明。注意声明末尾右花括号前的分号——这是分号结束声明的常见情况。右花括号后跟一个分号，结束 `struct` 声明。

我们也可以将声明写成如下形式，其中每个字段单独声明：

```
        struct date {
          int day;
          int month;
          int year;
        } ;
```

这也可以写成如下形式，但前一种风格因其可读性更受青睐：

```
        struct date {int day; int month; int year;};
```

给定 `struct` 声明后，我们可以声明 `struct date` 类型的变量，如下所示：

```
        struct date dob; //用于保存“出生日期”
```



这段代码将 `dob` 声明为 `date` 类型的“结构变量”。它包含三个字段：`day`、`month` 和 `year`。其结构可图示如下：

![9781430264002_unFig02-01.jpg](img/9781430264002_unFig02-01.jpg)

我们分别用 `dob.day` 表示日期字段、`dob.month` 表示月份字段、`dob.year` 表示年份字段。在 C 语言中，此处使用的句点（`.`）被称为*结构成员运算符*。

通常，*字段由结构变量名、句点以及字段名依次组成*。

我们也可以一次性声明多个变量，示例如下：

```
        struct date borrowed, returned; // 例如，用于图书馆中的一本书
```

每个变量都包含三个字段：`day`、`month` 和 `year`。`borrowed` 的字段分别通过 `borrowed.day`、`borrowed.month` 和 `borrowed.year` 引用；`returned` 的字段则通过 `returned.day`、`returned.month` 和 `returned.year` 引用。

在此示例中，每个字段都是 `int` 类型，可在任何允许使用 `int` 变量的上下文中使用。例如，要将日期“2013 年 11 月 14 日”赋值给 `dob`，可以这样写：

```
        dob.day = 14;
        dob.month = 11;
        dob.year = 2013;
```

其结构可图示如下：

![9781430264002_unFig02-02.jpg](img/9781430264002_unFig02-02.jpg)

我们还可以通过以下方式读取 `day`、`month` 和 `year` 的值：

```
        scanf("%d %d %d", &dob.day, &dob.month, &dob.year);
```

如果 `today` 是一个 `struct date` 类型的变量，且包含某个日期，我们可以将 `today` 的所有字段赋值给 `dob`，示例如下：

```
        dob = today;
```

这一条语句等价于以下内容：

```
        dob.day = today.day;
        dob.month = today.month;
        dob.year = today.year;
```

我们可以通过以下方式打印 `dob` 的“值”：

```
        printf("The party is on %d/%d/%d\n", dob.day, dob.month, dob.year);
```

对于此示例，将输出以下内容：

```
        The party is on 14/11/2013
```

请注意，每个字段都必须单独打印。我们也可以编写一个名为 `printDate` 的函数，用于打印作为参数传入的日期。例如，给定以下函数：

```
        void printDate(struct date d) {
           printf("%d/%d/%d \n", d.day, d.month, d.year);
        }
```

以下调用：

```
        printDate(dob);
```

将输出：

```
        14/11/2013
```

我们顺便提一下，C 语言在标准库中提供了一个日期和时间结构 `tm`。除了日期之外，它还提供了精确到秒的时间等信息。要使用它，程序开头必须包含以下内容：

```
        #include <time.h>
```

与 `int` 或 `double` 等单字类型相比，`struct date` 结构使用起来略显繁琐。幸运的是，C 语言提供了 `typedef`，使得处理结构更加方便。

2.2.1 typedef

我们可以使用 `typedef` 为某个现有类型赋予一个名称，然后使用该名称声明该类型的变量。我们也可以使用 `typedef` 为预定义的 C 类型或用户声明的类型（如结构）构建更短或更有意义的名称。例如，以下语句声明了一个新的类型名称 `Whole`，它与预定义类型 `int` 同义：

```
        typedef int Whole;
```

请注意，`Whole` 出现在通常变量所在的位置，而不是紧跟在 `typedef` 之后。然后我们可以按如下方式声明 `Whole` 类型的变量：

```
        Whole amount, numCopies;
```

这完全等价于以下内容：

```
        int amount, numCopies;
```

对于习惯使用 Pascal 或 FORTRAN 等语言中 `real` 术语的人来说，以下语句允许他们声明 `Real` 类型的变量：

```
        typedef float Real;
```

在本书中，我们至少使用一个大写字母来区分通过 `typedef` 声明的类型名称。

我们可以通过以下声明，为前面展示的日期结构赋予一个简短而有意义的名称 `Date`：



```
        typedef struct date {
           int day;
           int month;
           int year;
        } Date;
```

回顾一下，C 语言区分大小写，因此 `date` 与 `Date` 是不同的。如果我们愿意，也可以使用任何其他标识符，例如 `DateType`，来代替 `Date`。

现在我们可以声明 `Date` 类型的“结构体变量”，如下所示：

```
        Date dob, borrowed, returned;
```

请注意，与下面的写法相比，这要简洁得多：

```
        struct date dob, borrowed, returned;
```

由于几乎没有理由使用第二种形式，我们可以从之前的声明中省略 `date`，并这样写：

```
        typedef struct {
           int day;
           int month;
           int year;
        } Date;
```

此后，只要需要用到 `struct`，我们就可以使用 `Date`。例如，我们可以将 `printDate` 重写如下：

```
        void printDate(Date d) {
           printf("%d/%d/%d \n", d.day, d.month, d.year);
        }
```

继续以日期为例，假设我们要存储月份的“短”名称——例如 Aug，即前三个字母。我们需要使用如下声明：

```
        typedef struct {
           int day;
           char month[4]; // 为字符串结束符 \0 预留一个位置
           int year;
        } Date;
```

我们可以用以下方式在 `Date` 类型的变量 `dob` 中表示日期“2013 年 11 月 14 日”：

```
        dob.day = 14;
        strcpy(dob.month, "Nov");
        dob.year = 2013;
```

并且我们可以将 `printDate` 编写如下：

```
        void printDate(Date d) {
           printf("%s %d, %d \n", d.month, d.day, d.year);
        }
```

以下调用……

```
        printDate(dob);
```

将打印出：

```
        Nov 14, 2013
```

假设我们要存储学生的信息。对于每个学生，我们要存储他们的姓名、年龄和性别（男或女）。假设姓名长度不超过 30 个字符，我们可以使用以下声明：

```
        typedef struct {
           char name[31];
           int age;
           char gender;
        } Student;
```

现在我们可以声明 `Student` 类型的变量，如下所示：

```
        Student stud1, stud2;
```

`stud1` 和 `stud2` 各自拥有自己的字段——`name`、`age` 和 `gender`。我们可以这样引用这些字段：

```
        stud1.name   stud1.age   stud1.gender
        stud2.name   stud2.age   stud2.gender
```

像往常一样，我们可以为这些字段赋值或向其中读入值。并且，如果我们愿意，可以使用以下语句将 `stud1` 的所有字段赋值给 `stud2`：

```
        stud2 = stud1;
```

2.3 使用结构体数组

假设我们要存储 100 名学生的数据。我们需要一个大小为 100 的数组，数组的每个元素将保存一名学生的数据。因此，每个元素必须是一个结构体——我们需要一个“结构体数组”。

我们可以像声明“`int pupil[100]`”来声明一个大小为 100 的整数数组一样，使用以下方式声明该数组：

```
        Student pupil[100];
```

这将为 `pupil[0]`、`pupil[1]`、`pupil[2]`、……、直到 `pupil[99]` 分配存储空间。每个元素 `pupil[j]` 包含三个字段，可以如下引用：

```
        pupil[j].name   pupil[j].age   pupil[j].gender
```

首先，我们需要在数组中存储一些数据。假设我们有以下格式的数据（姓名、年龄、性别）：

```
        "Jones, John" 24 M
        "Mohammed, Lisa" 33 F
        "Singh, Sandy" 29 F
        "Layne, Dennis" 49 M
        "END"
```

假设数据存储在文件 `input.txt` 中，并且 `in` 声明如下：

```
        FILE * in = fopen("input.txt", "r");
```

如果 `str` 是一个字符数组，假设我们可以调用函数 `getString(in, str)` 将下一个带引号的字符串（不含引号）存储到 `str` 中。同时假设 `readChar(in)` 将读取数据并返回下一个非空白字符。

**练习**：编写 `getString` 和 `readChar` 函数。

我们可以使用以下代码将数据读入数组 `pupil`：

```
        int n = 0;
        char temp[31];
        getString(in, temp);
        while (strcmp(temp, "END") != 0) {
           strcpy(pupil[n].name, temp);
           fscanf(in, "%d", &pupil[n].age);
           pupil[n].gender = readChar(in);
           n++;
           getString(in, temp);
        }
```

最后，`n` 包含已存储的学生数量，`pupil[0]` 到 `pupil[n-1]` 包含这些学生的数据。

为了确保我们不会尝试存储超出数组容量的数据，应检查 `n` 是否在数组边界内。假设 `MaxItems` 的值为 `100`，可以通过将 `while` 条件更改为以下内容来实现：

```
        while (n < MaxItems && strcmp(temp, "END") != 0)
```

或者在循环内部的语句 `n++;` 之后插入以下内容：

```
        if (n == MaxItems) break;
```

2.4 搜索结构体数组

将数据存储在数组中后，我们可以以各种方式操作它。例如，我们可以编写一个函数来搜索给定的姓名。假设数据没有按特定顺序存储，我们可以使用如下顺序搜索：

```
        int search(char key[], Student list[], int n) {
        // 在 list[0] 到 list[n-1] 中搜索 key
        // 如果找到，返回位置；如果未找到，返回 -1
           for (int h = 0; h < n; h++)
              if (strcmp(key, list[h].name) == 0) return h;
           return -1;
        } // 结束 search
```

给定之前的数据，以下调用：

```
        search("Singh, Sandy", pupil, 4)
```

将返回 `2`，而以下调用将返回 `-1`：

```
        search("Layne, Sandy", pupil, 4)
```

2.5 对结构体数组进行排序

假设我们希望学生列表按姓名字母顺序排列。这需要对数组 `pupil` 进行排序。以下函数使用插入排序来完成此任务。该*过程*与对 `int` 数组进行排序完全相同，只是使用 `name` 字段来控制排序。

```
        void sort(Student list[], int n) {
        // 使用插入排序按姓名对 list[0] 到 list[n-1] 进行排序
           for (int h = 1; h < n; h++) {
              Student temp = list[h];
              int k = h - 1;
              while (k >= 0 && strcmp(temp.name, list[k].name) < 0) {
                 list[k + 1] = list[k];
                 k = k - 1;
              }
              list[k + 1] = temp;
           } // 结束 for
        } // 结束 sort
```

请注意以下语句：

```
        list[k + 1] = list[k];
```

这将 `list[k]` 的*所有*字段赋值给 `list[k + 1]`。

如果我们想按年龄对学生进行排序，只需更改 `while` 条件即可。要按*升序*排序，我们这样写：

```
        while (k >= 0 && temp.age < list[k].age) // 将较小的数字移到左边
```

要按*降序*排序，我们这样写：

```
        while (k >= 0 && temp.age > list[k].age) // 将较大的数字移到左边
```

我们甚至可以通过对 `gender` 字段进行排序来将列表分为男生和女生。由于按字母顺序 *F* 排在 *M* 之前，我们可以这样写将女生排在前面：

```
        while (k >= 0 && temp.gender < list[k].gender) // 将 F 移到左边
```

我们可以这样写将男生排在前面：

```
        while (k >= 0 && temp.gender > list[k].gender ) // 将 M 移到左边
```

2.6 如何读取、搜索和排序结构体

我们在程序 P2.1 中说明了前面讨论的思想。该程序执行以下操作：

*   从文件 `input.txt` 读取学生数据，并将其存储在结构体数组中
*   按数组中的存储顺序打印数据
*   通过读取几个姓名并在数组中查找它们来测试 `search` 函数
*   按 `name` 的字母顺序对数据进行排序
*   打印排序后的数据



该程序还演示了如何编写 `getString` 和 `readChar` 函数。`getString` 允许我们读取由*任意*“分隔符”字符括起来的字符串。例如，我们可以将字符串指定为 `$John Smith$` 或 `"John Smith"`。这是一种非常灵活的字符串指定方式。*每个*字符串都可以使用自己的分隔符来指定，下一个字符串的分隔符可能不同。这在指定可能包含特殊字符（如双引号）的字符串时特别有用，无需使用像 `\"` 这样的转义序列。

*程序 P2.1*

```
        #include <stdio.h>
        #include <stdlib.h>
        #include <string.h>
        #include <ctype.h>
        #define MaxStudents 100
        #define MaxNameLength 30
        #define MaxNameBuffer MaxNameLength+1
        typedef struct {
           char name[MaxNameBuffer];
           int age;
           char gender;
        } Student;

int main() {
           Student pupil[MaxStudents];
           char aName[MaxNameBuffer];
           void getString(FILE *, char[]);
           int getData(FILE *, Student[]);
           int search(char[], Student[], int);
           void sort(Student[], int);
           void printStudent(Student);
           void getString(FILE *, char[]);

FILE * in = fopen("input.txt", "r");
           if (in == NULL) {
              printf("Error opening file: %s.\n", strerror(errno));
              exit(1);
           }

int numStudents = getData(in, pupil);
           if (numStudents == 0) {
              printf("No data supplied for students");
              exit(1);
           }

printf("\n");
           for (int h = 0; h < numStudents; h++) printStudent(pupil[h]);
           printf("\n");

getString(in, aName);
           while (strcmp(aName, "END") != 0) {
              int ans = search(aName, pupil, numStudents);
              if (ans == -1) printf("%s not found\n", aName);
              else printf("%s found at location %d\n", aName, ans);
              getString(in, aName);
           }

sort(pupil, numStudents);
           printf("\n");
           for (int h = 0; h < numStudents; h++) printStudent(pupil[h]);
        } //end main

void printStudent(Student t) {
           printf("Name: %s Age: %d Gender: %c\n", t.name, t.age, t.gender);
        } //end printStudent

int getData(FILE *in, Student list[]) {
           char temp[MaxNameBuffer];
           void getString(FILE *, char[]);
           char readChar(FILE *);

int n = 0;
           getString(in, temp);
           while (n < MaxStudents && strcmp(temp, "END") != 0) {
              strcpy(list[n].name, temp);
              fscanf(in, "%d", &list[n].age);
              list[n].gender = readChar(in);
              n++;
              getString(in, temp);
           }
           return n;
        } //end getData

int search(char key[], Student list[], int n) {
        //search for key in list[0] to list[n-1]
        //if found, return the location; if not found, return -1
           for (int h = 0; h < n; h++)
              if (strcmp(key, list[h].name) == 0) return h;
           return -1;
        } //end search

void sort(Student list[], int n) {
        //sort list[0] to list[n-1] by name using an insertion sort
           for (int h = 1; h < n; h++) {
              Student temp = list[h];
              int k = h - 1;
              while (k >= 0 && strcmp(temp.name, list[k].name) < 0) {
                 list[k + 1] = list[k];
                 k = k - 1;
              }
              list[k + 1] = temp;
           } //end for
        } //end sort

void getString(FILE * in, char str[]) {
        //stores, in str, the next string within delimiters
        // the first non-whitespace character is the delimiter
        // the string is read from the file 'in'

char ch, delim;
           int n = 0;
           str[0] = '\0';
           // read over white space
           while (isspace(ch = getc(in))) ; //empty while body
           if (ch == EOF) return;



delim = ch;
           while (((ch = getc(in)) != delim) && (ch != EOF))
              str[n++] = ch;
           str[n] = '\0';
        } // 结束 getString

char readChar(FILE * in) {
           char ch;
           while (isspace(ch = getc(in))) ; // 空循环体
           return ch;
        } //结束 readChar
```

如果文件 `input.txt` 包含以下数据：

```
        "Jones, John" 24 M
        "Mohammed, Lisa" 33 F
        "Singh, Sandy" 29 F
        "Layne, Dennis" 49 M
        "Singh, Cindy" 16 F
        "Ali, Imran" 39 M
        "Kelly, Trudy" 30 F
        "Cox, Kerry" 25 M
        "END"
        "Kelly, Trudy"
        "Layne, Dennis"
        "Layne, Cindy"
        "END"
```

程序将输出以下内容：

```
        姓名: Jones, John 年龄: 24 性别: M
        姓名: Mohammed, Lisa 年龄: 33 性别: F
        姓名: Singh, Sandy 年龄: 29 性别: F
        姓名: Layne, Dennis 年龄: 49 性别: M
        姓名: Singh, Cindy 年龄: 16 性别: F
        姓名: Ali, Imran 年龄: 39 性别: M
        姓名: Kelly, Trudy 年龄: 30 性别: F
        姓名: Cox, Kerry 年龄: 25 性别: M

Kelly, Trudy 位于位置 6
        Layne, Dennis 位于位置 3
        Layne, Cindy 未找到

姓名: Ali, Imran 年龄: 39 性别: M
        姓名: Cox, Kerry 年龄: 25 性别: M
        姓名: Jones, John 年龄: 24 性别: M
        姓名: Kelly, Trudy 年龄: 30 性别: F
        姓名: Layne, Dennis 年龄: 49 性别: M
        姓名: Mohammed, Lisa 年龄: 33 性别: F
        姓名: Singh, Cindy 年龄: 16 性别: F
        姓名: Singh, Sandy 年龄: 29 性别: F
```

2.7 嵌套结构

C 语言允许我们将一个结构体作为另一个结构体定义的一部分——即结构体中的结构体，称为*嵌套*结构体。以学生结构体为例。假设我们想存储学生的出生日期，而不是年龄。这可能是一个更好的选择，因为学生的出生日期是固定的，而年龄会变化，且该字段每年都需要更新。

我们可以使用以下声明：

```
        typedef struct {
           char name[31];
           Date dob;
           char gender;
        } Student;
```

如果 `mary` 是 `Student` 类型的变量，那么 `mary.dob` 指的是她的出生日期。但 `mary.dob` *本身*是一个 `Date` 结构体。如果需要，我们可以通过 `mary.dob.day`、`mary.dob.month` 和 `mary.dob.year` 来引用*它的*字段。

如果我们想以更灵活的方式存储姓名，例如名字、中间名首字母和姓氏，我们可以使用如下结构体：

```
        typedef struct {
           char first[21];
           char middle;
           char last[21];
        } Name;
```

现在 `Student` 结构体变为以下形式，其中包含两个结构体 `Name` 和 `Date`：

```
        typedef struct {
           Name name;
           Date dob;
           char gender;
        } Student;
```

如果 `st` 是 `Student` 类型的变量，

`st.name` 引用一个 `Name` 类型的结构体，

`st.name.first` 引用学生的名字，而

`st.name.last[0]` 引用其姓氏的第一个字母。

现在，如果我们想按姓氏对数组 `pupil` 进行排序，`while` 条件变为以下形式：

```
        while (k >= 0 && strcmp(temp.name.last, pupil[k].name.last) < 0)
```

结构体可以按需要嵌套任意多层。点（`.`）运算符从左到右结合。如果 `a`、`b` 和 `c` 是结构体，如下所示：

```
        a.b.c.d
```

其解释如下：

```
        ((a.b).c).d
```

2.8 处理分数

考虑处理分数的问题，其中分数由两个整数值表示：一个代表分子，另一个代表分母。例如，由数字 5 和 9 表示。

我们将使用以下结构体来表示分数：

```
        typedef struct {
           int num;
           int den;
        } Fraction;
```

如果 `a` 是 `Fraction` 类型的变量，我们可以这样将值存入 `a`：

```
        a.num = 5;
        a.den = 9;
```

这可以图示如下：



![9781430264002_unFig02-03.jpg](img/9781430264002_unFig02-03.jpg)

我们也可以读取代表分数的两个值，并通过如下语句将它们存储到 `a` 中：

```
        scanf("%d %d", &a.num, &a.den);
```

我们可以编写一个函数来打印分数。例如，当使用 `printFraction(a)` 调用时，以下代码将打印 `5/9`：

```
        void printFraction(Fraction f) {
           printf("%d/%d", f.num, f.den);
        }
```

2.8.1 操作分数

我们可以编写函数来对分数执行各种运算。例如，由于以下等式成立：

我们可以编写一个函数来对两个分数进行加法运算，如下所示：

```
        Fraction addFraction(Fraction a, Fraction b) {
           Fraction c;
           c.num = a.num * b.den + a.den * b.num;
           c.den = a.den * b.den;
           return c;
        }
```

类似地，我们可以编写函数来对分数进行减法、乘法和除法运算。

```
        Fraction subFraction(Fraction a, Fraction b) {
           Fraction c;
           c.num = a.num * b.den - a.den * b.num;
           c.den = a.den * b.den;
           return c;
        }

Fraction mulFraction(Fraction a, Fraction b) {
           Fraction c;
           c.num = a.num * b.num;
           c.den = a.den * b.den;
           return c;
        }

Fraction divFraction(Fraction a, Fraction b) {
           Fraction c;
           c.num = a.num * b.den;
           c.den = a.den * b.num;
           return c;
        }
```

为了说明它们的用法，假设我们想要求解以下表达式：

我们可以通过以下语句来实现：

```
        Fraction a, b, c, sum, ans;
        a.num = 2; a.den = 5;
        b.num = 3; b.den = 7;
        c.num = 5; c.den = 8;
        sum = addFraction(b, c);
        ans = mulFraction(a, sum);
        printFraction(ans);
```

严格来说，变量 `sum` 和 `ans` 并非必需，但我们使用它们是为了简化说明。由于函数的参数可以是一个表达式，我们可以通过以下方式得到相同的结果：

```
        printFraction(mulFraction(a, addFraction(b, c)));
```

运行时，这段代码将打印以下内容，这是正确的答案：

```
        118/280
```

然而，如果你愿意，你可以编写一个函数来将分数约简到最简形式。这可以通过找到分子和分母的最大公因数（HCF）来实现。然后，将分子和分母同时除以它们的最大公因数。例如，`118` 和 `280` 的最大公因数是 `2`，因此 `118/280` 约简为 `59/140`。编写这个函数留作练习。

2.9 投票问题

这个示例将用于说明关于向函数传递参数的几个要点。它进一步突出了数组参数和简单变量参数之间的区别。我们将展示一个函数如何通过使用结构体向调用函数返回多个值。

*   *问题*：在一次选举中，有七位候选人。每位选民可以为他们选择的候选人投一票。投票记录为从 `1` 到 `7` 的数字。选民人数事先未知，但投票以 `0` 票终止。任何不是 `1` 到 `7` 的数字的投票都是无效（废）票。
*   *练习*：一个名为 `votes.txt` 的文件包含候选人的姓名。第一个姓名被视为候选人 1，第二个为候选人 2，依此类推。姓名后面跟着投票数据。编写一个程序来读取数据并评估选举结果。将所有输出打印到文件 `results.txt` 中。

你的输出应指定总票数、有效票数和废票数。随后是每位候选人获得的票数以及选举的获胜者。

以下是原始数据：

```
        Victor Taylor
        Denise Duncan
        Kamal Ramdhan
        Michael Ali
        Anisa Sawh
        Carol Khan
        Gary Owen

3 1 2 5 4 3 5 3 5 3 2 8 1 6 7 7 3 5
        6 9 3 4 7 1 2 4 5 5 1 4 0
```



您的程序应将以下输出发送到 `results.txt`：

```
Invalid vote: 8
Invalid vote: 9

Number of voters: 30
Number of valid votes: 28
Number of spoilt votes: 2

Candidate       Score

Victor Taylor     4
Denise Duncan     3
Kamal Ramdhan     6
Michael Ali       4
Anisa Sawh        6
Carol Khan        2
Gary Owen         3

The winner(s):
Kamal Ramdhan
Anisa Sawh
```

现在我们来解释如何使用 C 语言结构体解决这个问题。考虑以下声明：

```
        typedef struct  {
           char name[31];
           int numVotes;
        } PersonData;
        PersonData candidate[8];
```

这里，`candidate` 是一个结构体数组。我们将使用 `candidate[1]` 到 `candidate[7]` 来代表七位候选人；不使用 `candidate[0]`。这样能让我们更自然地处理选票。对于一张选票（例如 `v`），我们将更新 `candidate[v]`。如果使用 `candidate[0]`，就会出现尴尬的情况：对于选票 `v`，必须更新 `candidate[v-1]`。

元素 `candidate[h]` 并非单一数据项，而是一个包含两个字段的结构体。这些字段可以这样引用：

```
        candidate[h].name 和 candidate[h].numVotes
```

为了使程序更灵活，我们将使用以下方式定义符号常量：

```
        #define MaxCandidates 7
        #define MaxNameLength 30
        #define MaxNameBuffer MaxNameLength+1
```

并将之前的声明修改为：

```
        typedef struct  {
           char name[MaxNameBuffer];
           int numVotes;
        } PersonData;
        PersonData candidate[MaxCandidates+1];
```

解决方案基于以下大纲：

```
        initialize
        process the votes
        print the results
```

函数 `initialize` 将从文件 `in` 中读取姓名，并将票数设置为 `0`。该文件作为参数传递给函数。我们将分两部分（名和姓）读取候选人的姓名，然后将它们拼接成一个完整的姓名，存储在 `person[h].name` 中。将为 `max` 个人读取数据。函数如下：

```
        void initialize(PersonData person[], int max, FILE *in) {
           char lastName[MaxNameBuffer];
           for (int h = 1; h <= max; h++) {
              fscanf(in, "%s %s", person[h].name, lastName);
              strcat(person[h].name, " ");
              strcat(person[h].name, lastName);
              person[h].numVotes = 0;
           }
        } //end initialize
```

处理选票将基于以下大纲：

```
        get a vote
        while the vote is not 0
           if the vote is valid
              add 1 to validVotes
              add 1 to the score of the appropriate candidate
           else
              print invalid vote
              add 1 to spoiltVotes
           endif
           get a vote
        endwhile
```

处理完所有选票后，此函数需要返回有效票和废票的数量。但函数如何返回多个值呢？如果将这些值存储在一个结构体中，并将该结构体作为函数的“值”返回，就可以实现。

我们将使用以下声明：

```
        typedef struct {
           int valid, spoilt;
        } VoteCount;
```

并将 `processVotes` 编写如下：

```
        VoteCount processVotes(PersonData person[], int max, FILE *in, FILE *out) {
           VoteCount temp;
           temp.valid = temp.spoilt = 0;

int v;
           fscanf(in, "%d", &v);
           while (v != 0) {
              if (v < 1 || v > max) {
                 fprintf(out, "Invalid vote: %d\n", v);
                 ++temp.spoilt;
              }
              else {
                 ++person[v].numVotes;
                 ++temp.valid;
              }
              fscanf(in, "%d", &v);
           } //end while
           return temp;
        }  //end processVotes
```

接下来，我们编写 `main` 函数，前面加上编译器指令和结构体声明。

```
        #include <stdio.h>
        #include <string.h>
        #define MaxCandidates 7
        #define MaxNameLength 30
        #define MaxNameBuffer MaxNameLength+1

typedef struct  {
           char name[MaxNameBuffer];
           int numVotes;
        } PersonData;
        PersonData candidate[MaxCandidates];

typedef struct {
           int valid, spoilt;
        } VoteCount;

int main() {
           void initialize(PersonData[], int, FILE *);
           VoteCount processVotes(PersonData[], int, FILE *, FILE *);
           void printResults(PersonData[], int, VoteCount, FILE *);

PersonData candidate[MaxCandidates+1];
           VoteCount count;
           FILE *in = fopen("votes.txt", "r");
           FILE *out = fopen("results.txt", "w");

initialize(candidate, MaxCandidates, in);
           count = processVotes(candidate, MaxCandidates, in, out);
           printResults(candidate, MaxCandidates, count, out);

fclose(in);
           fclose(out);
        } //end main
```

`PersonData` 和 `VoteCount` 的声明放在 `main` 之前。这样做是为了让其他函数能够引用它们，而无需重复完整的声明。如果它们在 `main` 中声明，那么名称 `PersonData` 和 `VoteCount` 就只在 `main` 中可见，其他函数将无法访问它们。

现在我们已经知道如何读取和处理选票，剩下的就是确定获胜者并打印结果。我们将此任务委托给函数 `printResults`。

使用示例数据，在所有选票统计完毕后，数组 `candidate` 将包含 图 2-1 中所示的值（请记住，我们没有使用 `candidate[0]`）。

![9781430264002_Fig02-01.jpg](img/9781430264002_Fig02-01.jpg)

图 2-1. 选票处理后的候选数组

要找到获胜者，首先必须找到数组中的最大值。为此，我们将调用函数 `getLargest`，如下所示，它将把 `win` 设置为 `candidate[1]` 到 `candidate[7]`（因为 `MaxCandidates` 为 `7`）中 `numVotes` 字段最大值的*下标*：

```
        int win = getLargest(candidate, 1, MaxCandidates);
```

在我们的示例中，`win` 将被设置为 `3`，因为最大值 `6` 位于位置 `3`。（`6` 也位于位置 `5`，但我们只需要最大值，可以从任一位置获取。）

以下是 `getLargest`：

```
        int getLargest(PersonData person[], int lo, int hi) {
        //返回从 person[lo] 到 person[hi] 中最高票数的索引
           int big = lo;
           for (int h = lo + 1; h <= hi; h++)
              if (person[h].numVotes > person[big].numVotes) big = h;
           return big;
        } //end getLargest
```

现在我们知道最大值在 `candidate[win].numVotes` 中，我们可以“遍历”数组，寻找具有该值的候选人。这样，如果存在多个得票最高的候选人，我们就能找到所有候选人，并宣布他们为获胜者。

`printResults` 的大纲如下：

```
        printResults
           print the number of voters, valid votes and spoilt votes
           print the score of each candidate
           determine and print the winner(s)
```

具体细节在函数 `printResults` 中给出：

```
        void printResults(PersonData person[], int max, VoteCount c, FILE *out) {
           int getLargest(PersonData[], int, int);
           fprintf(out, "\nNumber of voters: %d\n", c.valid + c.spoilt);
           fprintf(out, "Number of valid votes: %d\n", c.valid);
           fprintf(out, "Number of spoilt votes: %d\n", c.spoilt);
           fprintf(out, "\nCandidate       Score\n\n");

for (int h = 1; h <= max; h++)
              fprintf(out, "%-15s %3d\n", person[h].name, person[h].numVotes);
```


```
fprintf(out, "\nThe winner(s)\n");
           int win = getLargest(person, 1, max);
           int winningVote = person[win].numVotes;
           for (int h = 1; h <= max; h++)
              if (person[h].numVotes == winningVote)
                 fprintf(out, "%s\n", person[h].name);
        } //end printResults
```

假设需要按 `numVotes` 的*降序*打印候选人姓名。为此，必须使用 `numVotes` 字段控制排序，对结构体数组 `candidate` 进行降序排序。这可以通过以下函数调用来实现：

```
        sortByVote(candidate, 1, MaxCandidates);
```

`sortByVote` 使用插入排序，并使用形式参数 `person`（任何名称均可）编写，如下所示：

```
        void sortByVote(PersonData person[], int lo, int hi) {
        //将 person[lo..hi] 按 numVotes 降序排序
           PersonData insertItem;
           for (int h = lo + 1; h <= hi; h++) { // 处理 person[lo+1] 到 person[hi]
              // 将 person[h] 插入到其正确位置
              insertItem = person[h];
              int k = h -1;
              while (k >= lo && insertItem.numVotes > person[k].numVotes) {
                 person[k + 1] = person[k];
                 --k;
              }
              person[k + 1] = insertItem;
           }
        } //end sortByVote
```

观察可知，该函数的结构与对简单整数数组进行排序几乎相同。主要区别在于 `while` 条件，我们必须在此指定用于确定排序顺序的字段。（在此示例中，我们使用 `>` 而非 `<`，因为我们要进行降序排序而非升序排序。）当我们要处理 `person[h]` 时，将其复制到临时结构体 `insertItem` 中。这释放了 `person[h]`，以便在必要时可以将 `person[h-1]` 移动到位置 `h`。要将数组元素右移，我们使用以下简单赋值语句：

```
        person[k + 1] = person[k];
```

这将移动整个结构体（在此示例中为两个字段）。

如果需要按字母顺序对候选人进行排序，我们可以使用函数 `sortByName`：

```
        void sortByName(PersonData person[], int lo, int hi) {
        //将 person[lo..hi] 按名称字母顺序排序
           PersonData insertItem;
           for (int h = lo + 1; h <= hi; h++) { // 处理 person[lo+1] 到 person[hi]
              // 将 person[j] 插入到其正确位置
              insertItem = person[h];
              int k = h -1;
              while (k > 0 && strcmp(insertItem.name, person[k].name) < 0) {
                 person[k + 1] = person[k];
                 --k;
              }
              person[k + 1] = insertItem;
           }
        } //end sortByName
```

函数 `sortByName` 与 `sortByVote` 相同，只是 `while` 条件指定了比较中使用的字段，并且使用 `<` 进行升序排序。注意使用了标准字符串函数 `strcmp` 来比较两个名称。如果 `strcmp(s1, s2)` 为负，则表示字符串 `s1` 在字母顺序上排在字符串 `s2` 之前。

作为练习，重写解决投票问题的程序，使其按票数降序和字母顺序打印结果。

2.10  将结构体传递给函数

在投票问题中，我们看到了将结构体数组 `candidate` 传递给各种函数的示例。现在讨论将结构体传递给函数时出现的其他一些问题。

考虑一个“书籍类型”的结构体，包含以下字段：

```
        typedef struct {
           char author[31];
           char title[51];
           char binding;        //平装、精装、螺旋装订等
           double price;
           int quantity;        //库存数量
        } Book;
        Book text;
```

这声明了一个名为 `Book` 的新类型，并且 `text` 被声明为 `Book` 类型的变量。

我们可以像通常一样将单个字段传递给函数；对于简单变量，传递其值；但对于数组变量，传递其地址。因此：

```
        fun1(text.quantity);    // 传递 text.quantity 的值
        fun2(text.binding);     // 传递 text.binding 的值
        fun3(text.price);       // 传递 text.price 的值
```

但是，

```
        fun4(text.title);       // 传递数组 text.title 的地址
```

我们甚至可以传递标题的第一个字母，如下所示：

```
        fun5(text.title[0]);    // 传递标题第一个字母的值
```

要传递整个结构体，我们使用：

```
        fun6(text);
```

当然，这些函数中的每一个的头部都必须使用适当的参数类型编写。

在最后一个示例中，`text` 的字段被复制到一个临时位置（称为*运行时堆*），并将副本传递给 `fun6`；也就是说，结构体是“按值”传递的。如果结构体很复杂或包含数组，则复制操作可能很耗时。此外，当函数返回时，结构体元素的值必须从堆中移除；这增加了开销——执行函数调用所需的额外处理。

为了避免这种开销，可以传递结构体的*地址*。我们将在下一章讨论指针时展示如何做到这一点。

练习 2

1.  使用结构体完成第 1 章的练习 1。
2.  编写一个程序，将姓名和电话号码读入结构体数组。请求输入一个姓名并打印该人的电话号码。使用二分查找来查找姓名。
3.  使用结构体数组保存单词，完成第 1 章的练习 3。
4.  使用结构体保存候选人的数据，完成第 1 章的练习 6。
5.  编写一个函数，给定两个日期结构体 `d1` 和 `d2`，如果 `d1` 在 `d2` 之前则返回 `-1`，如果 `d1` 与 `d2` 相同则返回 `0`，如果 `d1` 在 `d2` 之后则返回 `1`。
6.  编写一个函数，给定两个日期结构体 `d1` 和 `d2`，返回 `d2` 比 `d1` 提前的天数。如果 `d2` 在 `d1` 之前，则返回负值。
7.  24 小时制的时间由两个数字表示；例如，`16 45` 表示时间 `16:45`，即下午 4:45。使用结构体表示时间，编写一个函数，给定两个时间结构体 `t1` 和 `t2`，返回从 `t1` 到 `t2` 的分钟数。例如，如果给定的两个时间是 `16 45` 和 `23 25`，你的函数应返回 `400`。
8.  修改该函数，使其按如下方式工作：如果 `t2` 小于 `t1`，则将其视为*次日*的时间。例如，给定时间 `20:30` 和 `6:15`，将其视为晚上 8:30 到次日上午 6:15。你的函数应返回 `585`。
9.  以米和厘米表示的长度由两个整数表示。例如，长度 3 米 75 厘米由 `3 75` 表示。使用结构体表示长度，编写函数来比较、相加和相减两个长度。
10. 一个文件包含运动员在跳远比赛中的姓名和跳远距离。使用结构体保存姓名和距离（距离本身是如第 8 题中的结构体），编写一个程序读取数据，并按名次（最佳跳远者优先）打印姓名和跳远距离列表。
11. 在学校集市上，活动被分成多个摊位。集市结束时，每个摊位的经理向校长提交信息，包括摊位名称、收入和支出。以下是一些示例数据：

```
            Games 2300.00 1000.00
            Sweets 900.00 1000.00
```



12.  使用结构体存储摊位数据，编写一个程序读取数据并生成报告，报告内容包括摊位名称和净收入（收入-支出），*按净收入降序排列*（即利润最高的摊位排在最前，利润最低的摊位排在最后）。此外，还需打印摊位数量、集市的总利润或亏损，以及利润最高的摊位。假设仅包含`xxxxxx`的行表示数据结束。
13.  一个数据文件包含六门课程（CS20A、CS21A、CS29A、CS30A、CS35A 和 CS36A）的注册信息。每行数据由一个七位数的学生注册号后跟六个（有序的）值组成，每个值为`0`或`1`。值为`1`表示该学生注册了对应课程；`0`表示未注册。因此，`1 0 1 0 1 1`表示该学生注册了 CS20A、CS29A、CS35A 和 CS36A，但未注册 CS21A 和 CS30A。你可以假设学生人数不超过 100 人，且注册号为`0`时数据结束。编写一个程序读取数据并为每门课程生成一份名单。每份名单包含选修该课程学生的注册号。

