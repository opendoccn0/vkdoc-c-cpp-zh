# 14. 字符数组与动态内存
字符数组（又称“字符串”或文本）在许多任务中都很重要。本章将介绍如何处理它们，以及如何在预先不知道大小的情况下创建这些数组或其他数组。
## 字符数组
我们从一开始就在使用 `char` 数组。第 1 章和第 13 章中的 `"Hello, world!"` 引号内容就是一个字符数组，其内容如图 14-1 所示。

![../images/477913_1_En_14_Chapter/477913_1_En_14_Fig1_HTML.png](img/477913_1_En_14_Fig1_HTML.png)
图 14-1 “Hello, world!” 字符数组字面量的内容
`'\0'`，即“空字符”，是一个标记，用于告诉 C++ 我们的字符串在此结束。`cout` 停止打印并非因为到达了分配空间的末尾——它不知道也不关心分配了多少空间——而是因为遇到了 `'\0'`。
让我们看看除了打印之外，还能用 `char` 数组做些什么。
以下是两种初始化字符数组的方法。
```
char A[] = {'d','o','g','\0'}; // 两者含义相同
char A[] = "dog";              // 但这个更易读，
//  你不觉得吗？
```
你也可以从 `cin` 或输入文件将一个单词读入字符数组。我们需要确保声明的数组有足够的空间容纳输入的内容。为此，我们会分配比可能需要的字符数多得多的空间。
```
const int  MAX_STRING_SIZE = 250;
char  name[MAX_STRING_SIZE];
cout > name;
```
这段代码读取一个单词。如果你想读取整行（比如希望用户同时输入名和姓？），你需要使用`cin.getline(name, MAX_STRING_SIZE);`。
我们可以将数组传递给函数。在示例 14-1 中，我们有一个函数，它打印一个问题并获取有效的“是”或“否”答案。我们不打算修改数组，因此将其作为 `const` 传递。
```
bool getYorNAnswer (const char question[])
{
char answer;
do
{
cout > answer;
answer = toupper (answer);
}
while (answer != 'Y' && answer != 'N');
return answer == 'Y';
}
示例 14-1
一个将 char 数组作为参数的函数
```
现在，让我们找出字符数组的长度——不是分配的内存大小，而是实际使用的部分，直到空字符为止。
```
where = 0
while 第 where 个字符不是空字符（未到字符串末尾）
将 where 加 1
```
示例 14-2 给出了完整版本。
```
unsigned int myStrlen (const char str[])
//"strlen" 是这个函数的
//   传统名称
{
int where = 0;
while (str[where] != '\0')   // 统计字符数
++where;
return where;                // 长度即为最终的 "where"
}
示例 14-2
myStrlen 函数
```
这个函数以及其他函数已在头文件 `cstring` 中提供。表 14-1 列出了最常用的几个。
表 14-1 部分 `cstring` 函数，为清晰起见已简化
| `unsigned int strlen (const char myArray[]);` | 返回 `myArray` 中字符串的长度（直到空字符的字符数） |
| `void strcpy (char destination[], const char source[]);` | 将 `source` 的内容复制到 `destination` |
| `void strcat (char destination[], const char source[]);` | 将 `source` 的内容复制到 `destination` 的末尾。如果对包含 "Mr." 和 "Goodbar" 的参数调用 `strcat`，结果目标字符串将为 "Mr.Goodbar" |
| `int strcmp (const char a[], const char b[]);` | 如果 `a` 按字母顺序排在 `b` 之后，则返回 1，如 `strcmp ("beta", "alpha")`；如果 `a` 排在 `b` 之前，则返回 -1，如 `strcmp ("alpha", "beta")`；如果两者相同，则返回 0 |

### 注意
Microsoft Visual Studio 在遇到 `strcpy` 或 `strcat` 等函数时可能会发出警告：
`warning C4996: 'strcpy': This function or variable may be unsafe. Consider using strcpy_s instead. To disable deprecation, use _CRT_SECURE_NO_WARNINGS. See online help for details.`
`strcpy_s` 和 `strcat_s` 是 `strcpy` 和 `strcat` 的版本，它们试图阻止你写入超出数组边界的内容。这听起来很明智，但并未得到普遍采用。我不使用它们，因为我希望代码能在不同编译器之间移植。或者，也许我只是喜欢冒险。
如果你愿意，可以抑制该警告：在任何引用 `strcpy` 等的文件顶部添加以下行：
`#pragma warning (disable:4996) //禁用关于 strcpy 等的警告`

### 防错指南
*   在调试器中，你的 `char` 数组看起来正常，但接近末尾处充满了随机字符。 这没问题：`'\0'` 之后的内容无论如何都不会被打印或使用。你可以忽略它。
*   你的 `char` 数组打印出正常字符，但后面跟着额外的垃圾字符。 字符串缺少末尾的 `'\0'`。解决方法：在末尾插入 `'\0'`。
*   在你还没来得及输入之前，程序就好像已经获取了你的一些输入。（如果使用文件 I/O，则会跳过文件的一部分。）示例如下：
    ```
    do
    {
    cout << "输入一行，我会告诉你它有多长。\n";
    cout << "请输入："; cin.getline (line, MAX_LINE_LENGTH);
    cout << "长度为 " << strlen (line) << " 个字符。\n";
    letsRepeat = getYOrNAnswer ("继续吗 (Y/N)? ");
    }
    while (letsRepeat);
    ```
    第一次运行时，一切正常。此后每次，当你表示想再次运行时，它都会说你的行长度为 0，并询问你是否要继续。
    将 `cin` 视为提供从键盘到程序的字符序列，如图 14-2 所示。
    ![../images/477913_1_En_14_Chapter/477913_1_En_14_Fig2_HTML.png](img/477913_1_En_14_Fig2_HTML.png)
    图 14-2 `cin` 缓冲区，其内容为用户输入的内容
    在 (a) 中，你输入了第一行 `TO BE`。`cin.getline` 取走了所有内容，直到 `'\n'`。
    在 (b) 中，你输入了对“继续吗 (Y/N)？”问题的回答。
    在 (c) 中，`getYOrNAnswer` 完成了输入：`cin>>answer`。`answer` 变为 `'y'`，`getYOrNAnswer` 执行完毕。
    我们准备再次开始循环并获取更多输入……但看看 `cin` 缓冲区中留下了什么：一个供 `cin.getline` 读取的字符串。它是一个空字符串，但仍然是一个字符串，因为它以 `'\0'` 结尾。所以 `cin.getline` 不会等待你输入；它会直接读取那个空字符串……然后我们又回到 `getYOrNAnswer` 中被询问是否要继续。
    我们需要在 `cin.getline` 被误导之前丢弃那个 `'\0'`。这里有两种方法：
*   再次调用 `cin.getline`，只是为了丢弃 `'\0'`。
*   使用 `cin.ignore (MAX_LINE_LENGTH, '\n');`。这会忽略所有字符，直到达到 `MAX_LINE_LENGTH` 或遇到第一个 `\n`，以先到者为准。
    我认为我们把它放在 `getYOrNAnswer` 中：正是这个函数提出的问题给我们带来了麻烦，所以它应该自己清理善后。
    ```
    bool getYOrNAnswer (const char question[])
    {
    ...
    cin.ignore (MAX_LINE_LENGTH, '\n');                    // 丢弃本行剩余内容
    return answer == 'Y';
    }
    ```

### 练习题
1.  编写并测试 `myStrcpy`，即表 14-1 中描述的 `strcpy` 函数的自定义版本。（本章后面有答案。）为了确保它确实在末尾放置了 `'\0'`，请在执行复制之前，先将目标数组填充为全 X（例如）。
2.  编写并测试你自己的 `strcat` 版本。
3.  ……以及 `strcmp` 版本。
4.  询问用户的姓名，并回显。如果首字母是小写，则将其大写。
5.  （使用文件 I/O）计算给定文件中行的平均长度。
6.  （使用文件 I/O）编写一个程序，找出并打印两个给定文件中共有的单词。假设每个单词在每个文件中最多出现一次。

## 数组的动态分配
有时直到程序运行时你才知道数组应该有多大。但下面这种做法是行不通的：
```
int size;
// 以某种方式计算 size
int A[size]; // 编译器会报错：size 必须是字面量、const 或 enum
```
以下是正确的做法。
首先，声明数组但不为其元素分配内存：
```
int* A;
```
`A` 不是一个 `int`，而是一个 `int` 的地址（“指向” `int` 的指针），与我们用 `[]` 声明时相同，只是还没有为这些 `int` 分配存储空间。
接下来，为其分配所需的内存：
```
A = new int [size];
```
这会请求 C++ 的一部分——“堆管理器”——给我们一块能容纳那么多 `int` 的内存。有大量的堆内存可供使用，堆管理器可以在你需要时随时分配给你。这被称为“动态分配”，因为它发生在程序运行时。而我们之前一直采用的方式，即在编译时分配，则称为“静态分配”。（以这些方式分配的内存分别称为“动态内存”或“静态内存”。）
我们像之前一样使用这个数组。使用完毕后，我们告诉堆管理器可以回收它了，如下所示：
```
delete [] myArray;
```
`[]` 是提醒堆管理器你归还的是一个数组。如果你忘记了 `[]`，唉，编译器不会告诉你搞砸了——你必须自己记住。
总结一下：要“动态分配”任意 `<类型>` 的数组：
1.  `<类型>* myArray = new <类型> [size];`。
2.  像平常一样使用该数组。
3.  使用完毕后执行 `delete [] myArray;`。
很容易忘记 `delete []`。这有关系吗？当然：如果你持续分配内存却从不归还——如果你持续造成“内存泄漏”——内存最终会耗尽，程序就会崩溃。稍后我们会介绍一种方法，让删除操作更容易记住。
### 额外内容
1992 年，人工智能研究员埃德蒙·德菲（Edmund Durfee）在美国国家人工智能会议（AAAI-92）上作了一场特邀报告：“你的计算机需要知道的，你在幼儿园就学过了”——这引用了罗伯特·富尔格姆（Robert Fulghum）的畅销书《我真正需要知道的一切，在幼儿园就学过了》。以下是德菲所说的，你的计算机需要从你的幼儿教育中学到的东西：
*   分享一切。
*   公平游戏。
*   不要打人。
*   物归原处。
*   收拾好自己的烂摊子。
*   不要拿不属于你的东西。
*   伤害了别人要说对不起。
*   冲水。
*   当你走向外面的世界时，注意交通，手拉手，团结在一起。
*   最终，一切都会消亡。
    其中许多原则在操作系统中都很有用。也许你有一个程序占用了大量内存和 CPU 时间，以至于你想与另一个程序交互时却无法做到。（分享一切。）或者它只有占满整个屏幕才能运行。（公平游戏。）
    就内存而言，我们需要“物归原处”。就像蜡笔和玩具一样，如果我们总是把它们放回原处，就更容易找到我们需要的东西。
示例 14-3 展示了如何使用动态分配。
```
//生成随机数字密码的程序
//            -- 摘自《C++ for Lazy Programmers》
#include <iostream>
#include <cstdlib>  //用于 srand, rand
#include <ctime>    //用于 time
using namespace std;
int main ()
{
srand ((unsigned int) time(nullptr));//启动随机数生成器
int codeLength;                      //获取密码长度
cout >> codeLength;
int* passcode = new int[codeLength]; //分配数组
for (int i = 0; i <codeLength; ++i)  //生成密码
passcode[i] = rand () % 10;      // 每个元素是一个数字
cout << "密码如下：\n";             //打印密码
for (int i = 0; i < codeLength; ++i)
cout << passcode[i];
cout << '\n';
cout << "但我想它已经不是秘密了！\n";
delete [] passcode;                  //释放数组
return 0;
}
示例 14-3 一个动态分配、使用并删除 int 数组的程序
```
### 防错指南
动态内存最常见的问题是程序崩溃。可能是什么原因导致的呢？
*   忘记初始化。 如果你没有初始化 `myArray`，它的地址会指向某个随机位置。这几乎肯定会崩溃。这总比得到错误输出却浑然不知要好。
    两种预防方法：
    ```
    int* A = new myArray[size];                         //声明后立即初始化
    ```
    或者
    ```
    int* A = nullptr;              //稍后我们会将其初始化为合理的值
    ```
    按照惯例，`nullptr` 表示“不指向任何地方，所以想都别想去访问任何元素。”
    在较旧的程序中，它不是 `nullptr` 而是 `NULL`。
*   忘记 delete 。 长时间这样做会导致程序耗尽内存并崩溃。
*   忘记在 `delete []` 中使用 `[]` 。 这会导致“未定义行为”，意味着它可能崩溃、完美运行，或者引发第三次世界大战。我可不想冒这个险。
    其他问题：
*   在一行中错误地声明多个指针。 这很奇怪，但 `int* myArray1, myArray2;` *并不会*创建两个数组。它创建了一个 `int` 数组 `myArray1` 和另一个（单个）`int myArray2`。为什么这么令人困惑？这是 C 标准遗留下来的问题。解决方案：
    ```
    int* myArray1;
    int* myArray2;
    ```
*   在不必要的时候使用动态内存。 这本身不是错误，但会导致错误。动态内存有更多可能出错的地方：你必须记得用 `new []` 分配，并用 `delete []` 释放。如果你没有任何收益（例如，如果你在编译时就知道数组的大小），那就省点事：用老方法分配。
### 练习题
1.  询问用户的姓名。你需要一个足够长的缓冲区来存储任何合理的姓名。然后将其存储在一个长度恰好合适的数组中。
2.  询问用户要绘制多少颗星星；生成一个随机星星的数组；绘制它们。根据需要编写函数。
3.  （使用文件 I/O）编写一个程序，首先统计文件中的行数（参见上一节中的练习 5），动态分配一个数组来存储这些行，并将它们全部读入。提示：你可以打开文件，统计行数，关闭文件，然后再次打开。
4.  （较难）动态分配一个游戏棋盘，比如棋盘，但大小可变。我不能直接分配一个二维数组，所以我们必须用一维数组来凑合。决定其大小以及如何访问第 row 行、第 clm 列的位置。
5.  （使用 SSDL。较难）编写你自己的位图：一个动态分配的数组，每个元素包含图像中一个像素的颜色。和上一个练习一样，我们需要使用一维数组。
    提供一个渲染函数：给定位图、屏幕上的起始位置以及位图的宽度和高度，在该位置显示位图。要绘制一个像素，请使用 `SSDL_SetRenderDrawColor` 和 `SSDL_RenderDrawPoint`。
    将位图设计成一个包含数组以及宽度和高度的 `struct` 是个好主意吗？

## 使用 `*` 符号

我们已经使用 `*` 来声明动态分配的数组：
```cpp
double* myArray = new double[sizeOfArray];
```
我们也可以用它来引用单个元素。`*A` 表示 `A[0]`，因为 `*A` 的意思是“`A` 指向的内容”，而 `A` 指向第 0 个元素。

`*(A+1)` 表示 `A[1]`。编译器足够智能，知道 `A+1` 指的是下一个元素的地址。（像这样对指针进行加法运算被称为“指针算术”。）

`A[1]` 比 `*(A+1)` 更容易阅读——那么为什么要使用这种新的表示法呢？一个原因是为了让你为后续使用 `*` 的操作做好准备。

另一个原因是这种遍历数组的有趣新方式。考虑本章第一部分练习 1 中的 `myStrcpy` 函数。
```cpp
void myStrcpy (char destination [], const char source[])
{
    int i = 0;
    while (source[i] != '\0')
    {
        destination[i] = source[i];
        ++i;
    }
    destination[i] = '\0'; //在末尾放置空字符
}
```
下面是一个不使用 `[]` 的版本。
```cpp
void myStrcpy (char* destination, const char* source)
{
    int i = 0;
    while (*(source + i) != '\0')
    {
        *(destination + i) = *(source+i);
        ++i;
    }
    *(destination+i) = '\0'; //在末尾放置空字符
}
```
并没有明显更好，但它是可行的。接下来我们消除对 `i` 的使用，直接更新 `source` 和 `destination`：
```cpp
void myStrcpy (char* destination, const char* source)
{
    while (*source != '\0')
    {
        *destination = *source;
        ++source; ++destination;
    }
    *destination = '\0'; //在末尾放置空字符
}
```
它能工作吗？是的。现在，每次循环时我们都给 `source` 加 1——因此每次它都指向下一个元素。（`destination` 同理。）当 `source` 到达空字符时，循环停止。

请记住，在测试条件时，0 表示 `false`，其他所有值都表示 `true`（第 4 章）。因此 `while (*source != '\0')` 可以写成
```cpp
while (*source) //如果 *source 非零——"true"——我们继续
```
因此我们可以将函数写成
```cpp
void myStrcpy (char* destination, const char* source)
{
    while (*source)
    {
        *destination = *source;
        ++source; ++destination;
    }
    *destination = '\0'; //在末尾放置空字符
}
```
我确实应该到此为止了。当你习惯之后，它是可读的，而且很简短。但就此打住未免太无趣了。

回顾第 5 章中的后置递增运算符（如 `X++`）。`Y=X++;` 实际上意味着 `Y=X; X=X+1;`。先取值，再递增。

我们可以在这里对 `destination` 和 `source` 都使用它——因为我们先使用它们的值进行赋值，然后再递增。
```cpp
void myStrcpy (char* destination, const char* source)
{
    while (*source)
        *destination++ = *source++;
    *destination = '\0'; //在末尾放置空字符
}
```
还要记住，`X=Y` 的值就是被赋值的那个值——在 `*destination++ = *source++` 的情况下，这个值就是 `*source`。只要这个值非零，我们就继续。
```cpp
void myStrcpy (char* destination, const char* source)
{
    while (*destination++ = *source++); *destination = '\0';
}
```
这近乎邪恶且无礼。我不希望像这样编写代码，但它确实展示了使用 `*` 所带来的灵活性。

### 注意

`*` 被称为“解引用”运算符——因为它接受一个事物的引用（地址），并返回该事物本身。

`&` 是其相反操作：“取引用”运算符。它接受一个对象并返回其地址：
`int x;`
`int* addressOfX = &x;`
我在 C++ 中不常使用它；它在 C 语言中更有用，因为 C 语言缺少我们的引用参数。而引用参数也使用了 `&` 符号。这让生活更加混乱。唉，好吧。如果 `*` 既可以表示解引用（`*addressOfX`）*又*可以表示乘法（`x*y`），我想 `&` 也可以表示不止一种含义。

### 防错指南

*   **编译器抱怨你用字符串常量初始化** `char*`，例如 `char* str = "some string";`。

    改为使用 `char str[] = "some string";`。

### 练习

在所有这些练习中，请使用 `*` 表示法——不要使用 `[]`：

1.  编写 `strcmp`。
2.  ……并对我们其他的基本字符数组函数执行相同操作。
3.  编写并测试一个函数 `contains`，该函数判断一个字符串是否包含另一个字符串。例如，
    ```
    contains ("'Twas brilling, and the slithy toves"
        " did gyre and gimble in the wabe",
        "slithy")
    ```
    应返回 true。
4.  （较难）编写一个函数 `myStrtok`，类似于 `cstring` 中的 `strtok`，用于获取字符数组中的下一个单词（“标记”）。其调用方式可能如下：
    ```
    char myString[] = "Mary Mary\nQuite contrary";
    const char* nextWord = myStrtok (myString, " \t\n\r");
    //我使用空格、制表符、回车和
    //较少使用的回车符 \r
    //作为“分隔符”：单词之间的分隔符
    while (nextWord)
    {
        cout << "Token:\t" << nextWord << '\n';
        nextWord = myStrtok (nullptr, " \t\n\r");
    }
    ```
    预期输出：
    ```
    Token:    Mary
    Token:    Mary
    Token:    Quite
    Token:    contrary
    ```
    当你首次为给定字符串调用它时，它应返回指向第一个单词的指针。（如果没有单词，则返回 `nullptr`。）然后，每次你传入 `nullptr` 时，它都会返回你之前使用的字符串中的下一个单词——当没有更多单词时返回 `nullptr`。

    你将需要上一个练习中的 `contains` 函数。你还需要一个 `static` 局部变量。

    就像编译器的 `strtok` 一样，你可以随意修改输入的字符串。通常的做法是在你希望当前返回的标记结束的位置放置 `'\0'`，覆盖一个空白字符。

脚注 1