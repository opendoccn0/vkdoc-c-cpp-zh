# 10. 密码系统

本章我们将讨论与密码学相关的应用程序。在爱情、战争和商业中，我们都需要秘密地发送信息。保护信息安全的技术与科学被称为密码学。待发送的消息也称为明文。加密是将明文转换为一种混乱、不可读消息的过程。这种消息称为密文。将混乱的消息转换回明文的过程称为解密。

用于消息加密/解密的各种方法如下：

*   `Reverse` `cipher`（反转密码）。在`反转密码`中，文本被简单地反转顺序以进行加密。除非文本是回文，否则加密后的文本对任何人来说都如同天书。例如，单词“computer”在反转密码中被加密为“retupmoc”。解密时，将密文反转以恢复明文。
*   `Caesar` `cipher`（凯撒密码）。`凯撒密码`由尤利乌斯·凯撒发明，因此得名。如果密钥 = 2，则明文中的字母 A, B, C,…, X, Y, Z 分别被替换为字母 C, D, E,…, Z, A, B，从而得到密文。解密时，密文中的字母 C, D, E,…, Z, A, B 分别被替换为字母 A, B, C,…, X, Y, Z，以恢复明文。在程序中，字母首先被转换为其 ASCII 码，然后从 ASCII 码中加上（加密时）或减去（解密时）密钥。
*   `Transposition` `cipher`（换位密码）。在`换位密码`中，首先将明文写入一个二维数组，然后交换该二维数组的维度（即行变为列，列变为行），然后从这个修改后的二维数组中读取文本，该文本即为密文。参见图 10-1。

    ![A433744_1_En_10_Fig1_HTML.jpg](img/A433744_1_En_10_Fig1_HTML.jpg)

    图 10-1.

    使用换位密码的密码学。此处密钥为 7，因此列数为 7。
*   `Multiplicative` `cipher`（乘法密码）。`乘法密码`类似于`凯撒密码`。然而，执行的是乘法/除法，而非加法/减法。加密时，明文中字母的 ASCII 码乘以密钥得到密文。解密时，密文中字母的 ASCII 码乘以密钥的逆函数以恢复明文。
*   `Affine` `cipher`（仿射密码）。`仿射密码`是`凯撒密码`和`乘法密码`的组合。
*   `Simple Substitution` `cipher`（简单替换密码）。在`简单替换密码`中，字母表中的每个字母被随机替换为另一个字母以得到密钥。因此，此密码中的密钥不过是随机顺序的 26 个字母（字母表）字符串。使用此密钥执行加密和解密。
*   `Vigenère` `cipher`（维吉尼亚密码）。`维吉尼亚密码`不过是具有多个密钥的`凯撒密码`。由于它使用多个密钥，因此被称为“`多表替换密码`”。让单词 CAT 作为`维吉尼亚密码`文本密钥（参见图 10-2）。此处，字母 C 表示密钥为 2，字母 A 表示密钥为 0，字母 T 表示密钥为 19。在加密和解密过程中，这些密钥按循环顺序使用。加密时，明文中的第一个字母使用密钥 = 2 加密，第二个字母使用密钥 = 0 加密，第三个字母使用密钥 = 19 加密，第四个字母使用密钥 = 2 加密，依此类推。解密时也按相同顺序使用这些密钥。

    ![A433744_1_En_10_Fig2_HTML.jpg](img/A433744_1_En_10_Fig2_HTML.jpg)

    图 10-2.

    字母 A 到 Z 按顺序编号为 0 到 25，如图所示
*   `One-Time Pad` `cipher`（一次性密码本密码）。这种密码无法破解，但使用起来也不方便。它不过是具有以下附加功能的`维吉尼亚密码`：(a) 密钥长度与明文消息完全一致，(b) 密钥由随机选择的字符组成，(c) 密钥使用一次后即被丢弃，永不重复使用。像许多消耗品一样，这个密钥也信奉“用完即扔”的原则。
*   `RSA` `cipher`（RSA 密码）。`RSA 密码`以其发明者 Ron Rivest、Adi Shamir 和 Leonard Adleman 的名字命名。此密码使用两种类型的密钥，即公钥和私钥。公钥用于加密明文。私钥用于解密密文。此密码的强度源于这样一个事实：如果将两个大素数相乘，则得到的数很难进行因式分解。

## 10-1. 使用反转密码方法

### 问题

您希望使用反转密码方法实现一个密码系统。

优点：

*   易于实现
*   程序执行速度快
*   所需内存少

缺点：

*   不太难破译
*   不能用于高级应用程序

### 解决方案

编写一个 C 程序，使用`反转密码`方法实现一个密码系统，具体要求如下：

*   程序定义以下函数：(a) `menu()` 用于在屏幕上向用户显示菜单，(b) `encryptMsg()` 用于加密明文，(c) `decryptMsg()` 用于解密密文。
*   函数 `encryptMsg()` 简单地反转明文以进行加密。函数 `decryptMsg()` 简单地反转加密后的文本以恢复明文。
*   程序还定义了字符类型数组 `msgOriginal`、`msgEncrypt` 和 `msgDecrypt` 来存储消息。数组应能容纳 100 个字符。

#### 代码

根据这些规范编写的 C 程序代码如下。在文本编辑器中键入以下 C 程序，并将其保存在文件夹 `C:\Code` 中，文件名为 `crypt1.c`：



```
/* 本程序使用反向密码方法实现加密系统。 */
/* 空行 */
#include                                                  /* L1 */
#include                                                 /* L2 */
/* 空行 */
char msgOriginal[100];                                             /* L3 */
char msgEncrypt[100];                                              /* L4 */
char msgDecrypt[100];                                              /* L5 */
int intChoice, length;                                             /* L6 */
/* 空行 */
void menu()                                                        /* L7 */
{                                                                  /* L8 */
printf("\n 输入 1 加密消息。");                       /* L9 */
printf("\n 输入 2 解密已加密的消息。");            /* L10 */
printf("\n 输入 3 停止程序运行。");           /* L11 */
printf("\n 现在输入您的选择 (1、2 或 3) 并按回车键: ");  /* L12 */
scanf("%d", &intChoice);                                         /* L13 */
}                                                                  /* L14 */
/* 空行  */
void encryptMsg()                                                  /* L15 */
{                                                                  /* L16 */
int i, j;                                                        /* L17 */
fflush(stdin);                                                   /* L18 */
printf("输入要加密的消息 (最多 100 个字符): \n");  /* L19 */
gets(msgOriginal);                                               /* L20 */
length = strlen(msgOriginal);                                    /* L21 */
j = length - 1;                                                  /* L22 */
for (i = 0; i < length; i++) {                                   /* L23 */
msgEncrypt[j] = msgOriginal[i] ;                               /* L24 */
j--;                                                           /* L25 */
}                                                                /* L26 */
msgEncrypt[length] = '\0';                                       /* L27 */
printf("\n 加密后的消息: %s", msgEncrypt);                   /* L28 */
}                                                                  /* L29 */
/* 空行  */
void decryptMsg()                                                  /* L30 */
{                                                                  /* L31 */
int i, j;                                                        /* L32 */
fflush(stdin);                                                   /* L33 */
printf("输入要解密的消息 (最多 100 个字符): \n"); /* L34 */
gets(msgEncrypt);                                                /* L35 */
length = strlen(msgEncrypt);                                     /* L36 */
j = length - 1;                                                  /* L37 */
for (i = 0; i < length; i++) {                                   /* L38 */
msgDecrypt[j] = msgEncrypt[i] ;                                /* L39 */
j--;                                                           /* L40 */
}                                                                /* L41 */
msgDecrypt[length] = '\0';                                       /* L42 */
printf("\n 解密后的消息: %s", msgDecrypt);                   /* L43 */
}                                                                  /* L44 */
/* 空行  */
void main()                                                        /* L45 */
{                                                                  /* L46 */
do {                                                             /* L47 */
menu();                                                        /* L48 */
switch (intChoice) {                                           /* L49 */
case 1:                                                      /* L50 */
encryptMsg();                                       /* L51 */
break;                                              /* L52 */
case 2:                                                      /* L53 */
decryptMsg();                                       /* L54 */
break;                                              /* L55 */
default:                                                     /* L56 */
printf("\n 谢谢。\n");                           /* L57 */
exit(0);                                            /* L58 */
}                                                              /* L59 */
} while (1);                                                     /* L60 */
}                                                                  /* L61 */
```

编译并执行此程序。该程序的一次运行示例如下：

```
输入 1 加密消息。
输入 2 解密已加密的消息。
输入 3 停止程序运行。
现在输入您的选择 (1、2 或 3) 并按回车键: 1
输入要加密的消息 (最多 100 个字符):
C and Cryptography is very powerful combination.
加密后的消息: .noitanibmoc lufrewop yrev si yhpargotpyrC dna C
输入 1 加密消息。
输入 2 解密已加密的消息。
输入 3 停止程序运行。
现在输入您的选择 (1、2 或 3) 并按回车键: 2
输入要解密的消息 (最多 100 个字符):
.noitanibmoc lufrewop yrev si yhpargotpyrC dna C
解密后的消息: C and Cryptography is very powerful combination.
输入 1 加密消息。
输入 2 解密已加密的消息。
输入 3 停止程序运行。
现在输入您的选择 (1、2 或 3) 并按回车键: 3
谢谢。
```

### 工作原理

`反向密码`是一种简单的明文加密方法。在这种方法中，要加密的明文被简单地反转。例如，如果明文是“computer”，那么根据反向密码加密后的文本就是“retupmoc”。此方法可以使用递归实现。然而，在本程序中，为了保持逻辑简单，避免了递归。

在第 3-5 行代码中，声明了三个`char`类型的数组，分别是`msgOriginal`、`msgEncrypt`和`msgDecrypt`。第 7-14 行代码包含了函数`menu()`的定义。此函数在屏幕上为用户显示菜单，以便方便地使用本程序中的各种选项。第 9-12 行代码要求用户输入适当的选择，并描述可供用户使用的各种选项。第 13 行代码读取用户输入的选择，并将此选择存储在`int`变量`intChoice`中。

第 15-29 行代码包含了函数`encryptMsg()`的定义。此函数简单地反转明文，并将加密后的文本存储在数组`msgEncrypt`中。第 19 行代码要求用户输入明文。用户输入的明文存储在变量`msgOriginal`中。第 23-26 行代码包含一个`for`循环，该循环反转存储在`msgOriginal`中的明文，并将处理后的文本存储在变量`msgEncrypt`中。

第 30-44 行代码包含了函数`decryptMsg()`的定义。此函数再次反转存储在数组`msgEncrypt`中的密文，并将处理后的文本存储在数组`msgDecrypt`中。

第 45-61 行代码包含了函数`main()`的定义。第 47-61 行代码包含一个`do-while`循环。这看起来是一个无限循环，然而，第 58 行代码中的函数`exit()`有效地停止了此循环的执行。第 48 行代码调用函数`menu()`，该函数在屏幕上为用户显示菜单。用户输入的选择存储在`int`变量`intChoice`中。第 49-59 行代码包含`switch`语句。存储在`intChoice`中的值被传递给此语句。如果`intChoice`的值为 1，则调用函数`encryptMsg()`。如果`intChoice`的值为 2，则调用函数`decryptMsg()`。如果`intChoice`的值为其他值，则调用函数`exit()`，该函数终止`do-while`循环的执行，并终止此程序的运行。

## 10-2\. 使用凯撒密码方法



### 问题

你希望使用`凯撒密码`方法实现一个加密系统。

优点：

*   基于简单逻辑
*   具有历史重要性
*   可进行修改以增加密文破译难度
*   实现成本低廉

缺点：

*   密文可通过暴力破解技术破译
*   未经修改无法用于高级应用
*   密钥的安全传输较为困难

### 解决方案

编写一个 C 程序，使用`凯撒密码`方法实现加密系统，具体要求如下：

*   程序定义以下函数：(a) `menu()` 用于在屏幕上向用户显示菜单，(b) `encryptMsg()` 用于加密明文，(c) `decryptMsg()` 用于解密密文。
*   为 KEY 假定一个合适的值。函数 `encryptMsg()` 通过将字母的 ASCII 值加上 KEY 来加密明文。函数 `decryptMsg()` 通过从字母的 ASCII 值中减去 KEY 来解密密文。
*   程序还定义了字符类型数组 `msgOriginal`、`msgEncrypt` 和 `msgDecrypt` 来存储消息。数组应能容纳 100 个字符。

#### 代码

根据这些规格编写的 C 程序代码如下。请在文本编辑器中输入以下 C 程序，并将其保存在文件夹 `C:\Code` 中，文件名为 `crypt2.c`：

```
/* 该程序使用凯撒密码方法实现了一个加密系统。 */
/* BL */
#include                                                  /* L1 */
#include                                                 /* L2 */
/* BL */
#define  KEY  5                                                    /* L3 */
/* BL */
char msgOriginal[100];                                             /* L4 */
char msgEncrypt[100];                                              /* L5 */
char msgDecrypt[100];                                              /* L6 */
int intChoice, length;                                             /* L7 */
/* BL */
void menu()                                                        /* L8 */
{                                                                  /* L9 */
printf("\n 输入 1 加密消息。");                                       /* L10 */
printf("\n 输入 2 解密已加密的消息。");                              /* L11 */
printf("\n 输入 3 停止程序执行。");                                   /* L12 */
printf("\n 现在输入您的选择（1、2 或 3）并按回车键：");              /* L13 */
scanf("%d", &intChoice);                                         /* L14 */
}                                                                  /* L15 */
/* BL  */
void encryptMsg()                                                  /* L16 */
{                                                                  /* L17 */
int i, ch;                                                       /* L18 */
fflush(stdin);                                                   /* L19 */
printf("输入要加密的消息，不要包含空格和\n");                     /* L20 */
printf("标点符号（最多 100 个字母）：\n");                          /* L21 */
gets(msgOriginal);                                               /* L22 */
length = strlen(msgOriginal);                                    /* L23 */
for(i = 0; i = 'a' && ch  'z')                                               /* L28 */
ch = ch - 'z' + 'a' - 1;                                 /* L29 */
msgEncrypt[i] = ch;                                       /* L30 */
}                                                            /* L31 */
else if(ch >= 'A' && ch  'Z')                                               /* L34 */
ch = ch - 'Z' + 'A' - 1;                                 /* L35 */
msgEncrypt[i] = ch;                                        /* L36 */
}                                                            /* L37 */
}                                                              /* L38 */
msgEncrypt[length] = '\0';                                       /* L39 */
printf("\n 加密后的消息：%s", msgEncrypt);                         /* L40 */
}                                                                  /* L41 */
/* BL  */
void decryptMsg()                                                  /* L42 */
{                                                                  /* L43 */
int i, ch;                                                       /* L44 */
fflush(stdin);                                                   /* L45 */
printf("输入要解密的消息（最多 100 个字母）：\n");                  /* L46 */
gets(msgEncrypt);                                                /* L47 */
length = strlen(msgEncrypt);                                     /* L48 */
for(i = 0; i = 'a' && ch = 'A' && ch <= 'Z'){                               /* L57 */
ch = ch - KEY;                                               /* L58 */
if(ch < 'A')                                                 /* L59 */
ch = ch + 'Z' - 'A' + 1;                                   /* L60 */
msgDecrypt[i] = ch;                                          /* L61 */
}                                                              /* L62 */
}                                                                /* L63 */
msgDecrypt[length] = '\0';                                       /* L64 */
printf("\n 解密后的消息：%s", msgDecrypt);                         /* L65 */
}                                                                  /* L66 */
/* BL  */
void main()                                                        /* L67 */
{                                                                  /* L68 */
do {                                                             /* L69 */
menu();                                                        /* L70 */
switch (intChoice) {                                           /* L71 */
case 1:                                                      /* L72 */
encryptMsg();                                       /* L73 */
break;                                              /* L74 */
case 2:                                                      /* L75 */
decryptMsg();                                       /* L76 */
break;                                              /* L77 */
default:                                                     /* L78 */
printf("\n 谢谢。\n");                               /* L79 */
exit(0);                                            /* L80 */
}                                                              /* L81 */
} while (1);                                                     /* L82 */
}                                                                  /* L83 */
```

编译并执行此程序。该程序的运行示例如下：

```
输入 1 加密消息。
输入 2 解密已加密的消息。
输入 3 停止程序执行。
现在输入您的选择（1、2 或 3）并按回车键：1
输入要加密的消息，不要包含空格和
标点符号（最多 100 个字母）：
CandCryptographyIsVeryPowerfulCombination
加密后的消息：HfsiHwduytlwfumdNxAjwdUtbjwkzqHtrgnfynts
输入 1 加密消息。
输入 2 解密已加密的消息。
输入 3 停止程序执行。
现在输入您的选择（1、2 或 3）并按回车键：2
输入要解密的消息（最多 100 个字母）：
HfsiHwduytlwfumdNxAjwdUtbjwkzqHtrgnfynts
解密后的消息：CandCryptographyIsVeryPowerfulCombination
输入 1 加密消息。
输入 2 解密已加密的消息。
输入 3 停止程序执行。
现在输入您的选择（1、2 或 3）并按回车键：3
谢谢。
```



### 工作原理

`凯撒密码`由尤利乌斯·凯撒发明。在该密码中，加密时，密钥被加到明文字母的 ASCII 值上，从而得到密文。同样，解密时，密钥从密文字母的 ASCII 值中减去，以恢复明文。

例如，如果密钥值为 3，那么在加密时，A 会被加密为 D，B 会被加密为 E，……，W 会被加密为 Z，X 会被加密为 A，Y 会被加密为 B，Z 会被加密为 C。小写字母同理。解密时，过程则相反。

在第 3 行，`KEY`的值被设为 5。在第 4-6 行，声明了三个`char`类型的数组，分别是`msgOriginal`、`msgEncrypt`和`msgDecrypt`。第 8-15 行包含了函数`menu()`的定义。该函数在屏幕上为用户显示菜单，以便方便地使用本程序中的各种选项。第 10-13 行要求用户输入一个合适的选项，并描述了可供用户使用的各种选项。第 14 行读取用户输入的选项，并将其存储在`int`变量`intChoice`中。

第 16-41 行包含了函数`encryptMsg()`的定义。该函数将明文转换为密文。第 20-21 行要求用户输入明文。第 22 行读取该明文并将其存储在变量`msgOriginal`中。第 24-38 行包含一个`for`循环。在这个`for`循环中，使用`凯撒密码`方法将明文转换为密文。密文存储在变量`msgEncrypt`中。第 40 行在屏幕上显示密文。

第 42-66 行包含了函数`decryptMsg()`的定义。该函数从密文中恢复明文。第 46 行要求用户输入密文。用户输入的密文在第 47 行被读取并存储在变量`msgEncrypt`中。第 49-63 行包含一个`for`循环。在这个`for`循环中，密文被解密为明文，并存储在变量`msgDecrypt`中。第 65 行在屏幕上显示解密后的文本。

第 67-83 行包含了函数`main()`的定义。第 69-82 行包含一个`do-while`循环。这看起来是一个无限循环，然而，第 80 行中的函数`exit()`有效地停止了该循环的执行。第 70 行调用函数`menu()`，该函数在屏幕上为用户显示菜单。用户输入的选项存储在`int`变量`intChoice`中。第 71-81 行包含一个`switch`语句。存储在`intChoice`中的值被传递给该语句。如果`intChoice`的值为 1，则调用函数`encryptMsg()`。如果`intChoice`的值为 2，则调用函数`decryptMsg()`。如果`intChoice`的值为其他，则调用函数`exit()`，该函数终止`do-while`循环的执行，并终止本程序的执行。

## 10-3\. 使用换位密码方法

### 问题

你想使用换位密码方法实现一个密码系统。

优点：

*   比凯撒密码更安全
*   可以修改以增加密文破译的难度
*   有不同版本的换位密码可供选择，我们可以选择最适合解决问题的方法

缺点：

*   逻辑不简单，因此程序调试起来有些困难
*   提供的安全级别中等
*   对于短消息效果不佳
*   密钥的安全传输比较困难

### 解决方案

编写一个 C 程序，使用`换位密码`方法实现一个密码系统，具体要求如下：

*   程序定义以下函数：(a) `menu()` 用于在屏幕上为用户显示菜单，(b) `encryptMsg()` 用于加密明文，(c) `decryptMsg()` 用于解密密文。
*   程序还定义了`char`类型的数组`msgOriginal`、`msgEncrypt`和`msgDecrypt`来存储消息。数组应能容纳 100 个字符。

#### 代码

按照这些规范编写的 C 程序代码如下。在文本编辑器中输入以下 C 程序，并将其保存在文件夹`C:\Code`中，文件名为`crypt3.c`：



```
/* 本程序使用换位密码方法实现了一个加密系统。 */
/* BL */
#include                                                  /* L1 */
#include                                                 /* L2 */
/* BL */
#define  KEY  7                                                    /* L3 */
/* BL */
char msgToEncrypt[110];                                            /* L4 */
char msgToDecrypt[110];                                            /* L5 */
char msgEncrypt[20][KEY];                                          /* L6 */
char msgDecrypt[20][KEY];                                          /* L7 */
int intChoice, length;                                             /* L8 */
/* BL */
void menu()                                                        /* L9 */
{                                                                  /* L10 */
printf("\n 输入 1 加密一条消息。");                               /* L11 */
printf("\n 输入 2 解密一条已加密的消息。");                        /* L12 */
printf("\n 输入 3 停止程序执行。");                               /* L13 */
printf("\n 现在输入您的选择（1、2 或 3）并按回车键：");  /* L14 */
scanf("%d", &intChoice);                                         /* L15 */
}                                                                  /* L16 */
/* BL  */
void encryptMsg()                                                  /* L17 */
{                                                                  /* L18 */
int row, col, rows, cilr, length, k = 0;                         /* L19 */
printf("输入要加密的消息（20 到 110 个字母）：\n");  /* L20 */
fflush(stdin);                                                   /* L21 */
gets(msgToEncrypt);                                              /* L22 */
length = strlen(msgToEncrypt);                                   /* L23 */
rows = (length/KEY) + 1 ;                                        /* L24 */
cilr = length % KEY; /* cilr - 最后一行的字符数 */         /* L25 */
for(row = 0; row = cilr) && (row == (rows-1)))                       /* L35 */
continue;                                                   /* L36 */
printf("%c", msgEncrypt[row][col]);                           /* L37 */
}                                                               /* L38 */
}                                                                /* L39 */
}                                                                  /* L41 */
/* BL  */
void decryptMsg()                                                  /* L42 */
{                                                                  /* L43 */
int row, col, rows, cilr, length, k = 0;                         /* L44 */
printf("输入要解密的消息（20 到 110 个字母）：\n");  /* L45 */
fflush(stdin);                                                   /* L46 */
gets(msgToDecrypt);                                              /* L47 */
length = strlen(msgToDecrypt);                                   /* L48 */
rows = (length/KEY) + 1 ;                                        /* L49 */
cilr = length % KEY;    /* cilr - 最后一行的字符数 */      /* L50 */
for(col = 0; col = cilr) && (row == (rows-1)))                       /* L53 */
continue;                                                   /* L54 */
msgDecrypt[row][col] = msgToDecrypt[k++];                     /* L55 */
if (k == length) break;                                       /* L56 */
}                                                               /* L57 */
}                                                                /* L58 */
printf("\n 解密后的消息：\n");                               /* L59 */
for(row = 0; row < rows; row++) {                                /* L60 */
for(col = 0; col < KEY; col++) {                                /* L61 */
printf("%c", msgDecrypt[row][col]);                           /* L62 */
}                                                               /* L63 */
}                                                                /* L64 */
}                                                                  /* L65 */
/* BL  */
void main()                                                        /* L66 */
{                                                                  /* L67 */
do {                                                             /* L68 */
menu();                                                        /* L69 */
switch (intChoice) {                                           /* L70 */
case 1:                                                      /* L71 */
encryptMsg();                                       /* L72 */
break;                                              /* L73 */
case 2:                                                      /* L74 */
decryptMsg();                                       /* L75 */
break;                                              /* L76 */
default:                                                     /* L77 */
printf("\n 谢谢。\n");                           /* L78 */
exit(0);                                            /* L79 */
}                                                              /* L80 */
} while (1);                                                     /* L81 */
}                                                                  /* L82 */
```

编译并执行此程序。该程序的一次运行示例如下：

```
输入 1 加密一条消息。
输入 2 解密一条已加密的消息。
输入 3 停止程序执行。
现在输入您的选择（1、2 或 3）并按回车键：1
输入要加密的消息（20 到 110 个字母）：
C and Cryptography is very powerful combination.
加密后的消息：
Cra o a ypvwctapheeointyrrmodo yfbn gi ui.Crspln
输入 1 加密一条消息。
输入 2 解密一条已加密的消息。
输入 3 停止程序执行。
现在输入您的选择（1、2 或 3）并按回车键：2
输入要解密的消息（20 到 110 个字母）：
Cra o a ypvwctapheeointyrrmodo yfbn gi ui.Crspln
解密后的消息：
C and Cryptography is very powerful combination.
输入 1 加密一条消息。
输入 2 解密一条已加密的消息。
输入 3 停止程序执行。
现在输入您的选择（1、2 或 3）并按回车键：3
谢谢。
```



### 工作原理

首先，我们来讨论一下`Transposition cipher`（换位密码）的工作原理。换位密码如图 10-1 所示。按照图中所示绘制表格。该表格的列数应与密钥相等。此处密钥为 7，因此列数也为 7。现在按如下方式将明文写入表格：在第一行（即第 0 行）写入前 7 个字符（因为密钥是 7），然后在第二行（即第 1 行）写入接下来的 7 个字符，以此类推。最后一行中的最后一个单元格是空的，因此用阴影表示。现在按如下方式对明文进行加密：首先，写入第一列（即第 0 列）的字符，然后写入第二列（即第 1 列）的字符，以此类推。通过这种方式，你就得到了加密后的文本。解密过程只是加密过程的逆过程。

现在我们来讨论这个程序的工作原理。在第 3 行代码中，`KEY`的值被设置为 7。第 4-8 行代码包含变量声明。在第 4-5 行代码中，声明了两个一维的`char`类型数组，即`msgToEncrypt`和`msgToDecrypt`。在第 6-7 行代码中，声明了两个二维的`char`类型数组，即`msgEncrypt`和`msgDecrypt`。

第 9-16 行代码包含了函数`menu()`的定义。该函数在屏幕上为用户显示菜单，以便方便地使用此程序中的各种选项。第 11-14 行代码要求用户输入一个合适的选择，并描述了可供用户使用的各种选项。第 15 行代码读取用户输入的选择，并将该选择存储在`int`变量`intChoice`中。

第 17-41 行代码包含了函数`encryptMsg()`的定义。该函数将明文转换为密文。第 20 行代码要求用户输入明文。第 22 行代码读取该明文并将其存储在变量`msgToEncrypt`中。第 24 行代码计算存储消息所需的行数。第 25 行代码计算`cilr`，即最后一行的字符数。此处`cilr`为 6，因此最后一行中有一个单元格是空的，并用阴影表示。第 26-31 行代码包含嵌套的`for`循环。在这个嵌套的`for`循环中，消息被加密并存储在变量`msgEncrypt`中。第 32-39 行代码在屏幕上显示加密后的消息。

第 42-65 行代码包含了函数`decryptMsg()`的定义。该函数从密文中恢复出明文。第 45 行代码要求用户输入密文。用户输入的密文在第 47 行代码中被读取并存储在变量`msgToDecrypt`中。第 49 行代码计算所需行数。第 50 行代码计算`cilr`，即最后一行的字符数。第 51-58 行代码包含嵌套的`for`循环。在这些嵌套循环中，从密文中恢复出明文。第 59-64 行代码在屏幕上显示解密后的消息。

第 66-82 行代码包含了函数`main()`的定义。第 68-81 行代码包含一个`do-while`循环。这看起来是一个无限循环，然而，第 79 行代码中的函数`exit()`有效地停止了此循环的执行。第 69 行代码调用函数`menu()`，该函数在屏幕上为用户显示菜单。用户输入的选择存储在`int`变量`intChoice`中。第 70-80 行代码包含一个`switch`语句。存储在`intChoice`中的值被传递给此语句。如果`intChoice`的值为 1，则调用函数`encryptMsg()`。如果`intChoice`的值为 2，则调用函数`decryptMsg()`。如果`intChoice`为其他值，则调用函数`exit()`，该函数终止`do-while`循环的执行，并终止此程序的执行。

## 10-4\. 使用乘法密码方法

### 问题

你想使用乘法密码方法实现一个密码系统。

优点：

*   提供的安全级别良好
*   系统要求不是很高

缺点：

*   逻辑不简单，因此程序在实现和调试上有些困难
*   明文中的字母 A 加密后总是变成 A
*   使用高速计算机可以通过暴力破解技术破译密文
*   密钥的安全传输很困难

### 解决方案

编写一个 C 程序，使用`Multiplicative cipher`（乘法密码）方法实现一个密码系统，具体要求如下：

*   程序定义以下函数：(a) `menu()` 用于在屏幕上为用户显示菜单，(b) `encryptMsg()` 用于加密明文，(c) `decryptMsg()` 用于解密密文。
*   程序还定义了`char`类型的数组`msgOriginal`、`msgEncrypt`和`msgDecrypt`来存储消息。数组应能容纳 100 个字符。

#### 代码

按照这些规范编写的 C 程序代码如下。在文本编辑器中输入以下 C 程序，并将其保存在文件夹`C:\Code`中，文件名为`crypt4.c`：



```
/* 该程序使用乘法密码方法实现了一个加密系统。 */
/* 空行 */
#include                                                  /* L1 */
#include                                                 /* L2 */
/* 空行 */
char msgOriginal[100];                                             /* L3 */
char msgEncrypt[100];                                              /* L4 */
char msgDecrypt[100];                                              /* L5 */
int length, intChoice, a = 3;    /* a 是密钥 */                     /* L6 */
/* 空行 */
void menu()                                                        /* L7 */
{                                                                  /* L8 */
printf("\n 输入 1 加密消息。");                                    /* L9 */
printf("\n 输入 2 解密已加密的消息。");                             /* L10 */
printf("\n 输入 3 停止程序运行。");                                 /* L11 */
printf("\n 现在输入您的选择（1、2 或 3）并按回车键：");            /* L12 */
scanf("%d", &intChoice);                                         /* L13 */
}                                                                  /* L14 */
/* 空行 */
void encryptMsg()                                                  /* L15 */
{                                                                  /* L16 */
int i ;                                                          /* L17 */
printf("输入要加密的消息，请使用大写字母，不要包含\n");           /* L18 */
printf("空格和标点符号（最多 100 个字符）：\n");                  /* L19 */
fflush(stdin);                                                   /* L20 */
gets(msgOriginal);                                               /* L21 */
length = strlen(msgOriginal);                                    /* L22 */
for (i = 0; i < length; i++)                                     /* L23 */
msgEncrypt[i] = (((a * msgOriginal[i]) % 26) + 65);            /* L24 */
msgEncrypt[length] = '\0';                                       /* L25 */
printf("\n 加密后的消息：%s", msgEncrypt);                         /* L26 */
}                                                                  /* L27 */
/* 空行 */
void decryptMsg()                                                  /* L28 */
{                                                                  /* L29 */
int i;                                                           /* L30 */
int aInv = 0;                                                    /* L31 */
int flag = 0;                                                    /* L32 */
printf("输入要解密的消息（最多 100 个字符）：\n");                /* L33 */
fflush(stdin);                                                   /* L34 */
gets(msgEncrypt);                                                /* L35 */
length = strlen(msgEncrypt);                                     /* L36 */
for (i = 0; i < 26; i++) {                                      /* L37 */
flag = (a * i) % 26;                                          /* L38 */
if (flag == 1)                                         /* L39 */
aInv = i;                                          /* L40 */
}                                                               /* L41 */
for (i = 0; i < length; i++)                                    /* L42 */
msgDecrypt[i] = (((aInv * msgEncrypt[i]) % 26) + 65);        /* L43 */
msgDecrypt[length] = '\0';                                      /* L44 */
printf("\n 解密后的消息：%s", msgDecrypt);                        /* L45 */
}                                                                  /* L46 */
/* 空行 */
void main()                                                        /* L47 */
{                                                                  /* L48 */
do {                                                             /* L49 */
menu();                                                        /* L50 */
switch (intChoice) {                                           /* L51 */
case 1:                                                      /* L52 */
encryptMsg();                                       /* L53 */
break;                                              /* L54 */
case 2:                                                      /* L55 */
decryptMsg();                                       /* L56 */
break;                                              /* L57 */
default:                                                     /* L58 */
printf("\n 谢谢。\n");                                /* L59 */
exit(0);                                            /* L60 */
}                                                              /* L61 */
} while (1);                                                     /* L62 */
}                                                                  /* L63 */
```

编译并执行该程序。程序的一次运行示例如下：

```
输入 1 加密消息。
输入 2 解密已加密的消息。
输入 3 停止程序运行。
现在输入您的选择（1、2 或 3）并按回车键：1
输入要加密的消息，请使用大写字母，不要包含
空格和标点符号（最多 100 个字符）：
CANDCRYPTOGRAPHYISVERYPOWERFULCOMBINATION
加密后的消息：TNAWTMHGSDFMNGIHLPYZMHGDBZMCVUTDXQLANSLDA
输入 1 加密消息。
输入 2 解密已加密的消息。
输入 3 停止程序运行。
现在输入您的选择（1、2 或 3）并按回车键：2
输入要解密的消息（最多 100 个字符）：
TNAWTMHGSDFMNGIHLPYZMHGDBZMCVUTDXQLANSLDA
解密后的消息：CANDCRYPTOGRAPHYISVERYPOWERFULCOMBINATION
输入 1 加密消息。
输入 2 解密已加密的消息。
输入 3 停止程序运行。
现在输入您的选择（1、2 或 3）并按回车键：3
谢谢。
```



### 工作原理

首先，我们来讨论一下`乘法密码`的工作原理。在`凯撒密码`中，密钥是加到明文字母的序号上的。而在`乘法密码`中，密钥是乘以明文字母的序号来进行加密的。解密时，密文字母的序号乘以密钥的逆函数，以恢复出明文。为简单起见，我们只考虑大写字母。因此，符号集仅包含 26 个字符。大写字母的序号如下：A → 0, B → 1, C → 2, …, I → 8, …, K → 10, …, U → 20, …, X → 23, Y → 24, Z → 25。假设密钥是 3。使用此密钥，字母 A（序号为 0）的加密过程如下：

```
A 将被加密为 → (A 的序号 x 密钥) = 0 x 3 = 0 = A
```

使用相同的密钥，字母 B（序号为 1）的加密过程如下：

```
B 将被加密为 → (B 的序号 x 密钥) = 1 x 3 = 3 = D
```

使用相同的密钥，字母 C（序号为 2）的加密过程如下：

```
C 将被加密为 → (C 的序号 x 密钥) = 2 x 3 = 6 = G
```

使用相同的密钥，字母 K（序号为 10）的加密过程如下：

```
K 将被加密为 → (D 的序号 x 密钥) = 10 x 3 = 30 = 30 - 26 = 4 = E
```

使用相同的密钥，字母 U（序号为 20）的加密过程如下：

```
U 将被加密为 → (U 的序号 x 密钥) = 20 x 3 = 60 = 60 - 26 - 26 = 8 = I
```

如果乘积（序号 `×` 密钥）超过 25，则反复从中减去 26，直到结果小于 26。在程序中，这是通过取模运算符 % 实现的。请注意下面给出的第 24 行代码：

```
msgEncrypt[i] = (((a * msgOriginal[i]) % 26) + 65);          /* L24 */
```

在这行代码中，`a` 是密钥，其值在第 6 行被设置为 3。`msgOriginal[i]` 就是明文中第 `(i+1)` 个字母的 ASCII 值。此外，结果加上 65 是为了将字母的序号转换为其 ASCII 值，因为字母 A 的 ASCII 值是 65。

第 43 行主要负责密文的解密，下面将其复制出来供您快速参考：

```
msgDecrypt[i] = (((aInv * msgEncrypt[i]) % 26) + 65);        /* L43 */
```

这里，`aInv` 是 `(a % 26)` 的模逆元，而 `msgEncrypt[i]` 就是密文中第 `(i+1)` 个字母的 ASCII 值。此外，26 是符号集的大小。只有大写字母用于构成明文，因此符号集仅包含 26 个字符。模逆元使用以下公式计算。设 `i` 是 `(a % m)` 的模逆元，则满足以下关系：

```
(a * i) % m = 1
```

第 37-41 行包含一个 `for` 循环，用于计算 `aInv`，即 `(a % 26)` 的模逆元，其中 `a` 是密钥，26 是符号集的大小。

在这个程序中，密钥是 7。通常，密钥会设置得非常大，以使得通过暴力破解技术破解它变得非常困难。在`乘法密码`中，7 位或 8 位的密钥并不罕见。但与`凯撒密码`不同，在`乘法密码`中，你不能随便拿一个整数作为密钥。例如，如果你选择密钥 = 8。那么 B 和 O 都会加密成同一个字母 I。同样，C 和 P 都会加密成同一个字母 Q。显然，这个密钥是无用的。理想情况下，字母表 A 到 Z 中的每个字母都必须加密成字母表 A 到 Z 中的一个唯一字母，否则密码将无法工作。`乘法密码`中有用的密钥是通过以下公式选择的：

注意

密钥和符号集的大小必须互质。当两个数 m 和 n 的最大公约数（也称为“最大公因数”）为 1 时，它们互质。

有一种欧几里得算法可以求两个正数 m 和 n 的最大公约数，如下所示：

```
步骤 1：用 m 除以 n，设 r 为余数。
步骤 2：如果 r 为 0，则 n 即为答案；如果 r 不为 0，则转到步骤 3。
步骤 3：设 m = n，n = r。返回步骤 1。
```

在这个程序中，密钥是 3，符号集的大小是 26。由于这些数字很小，可以立即看出它们的最大公约数是 1，并且这些数字是互质的。但是，如果数字很大，则需要使用欧几里得算法来验证密钥的有效性。

现在让我们讨论一下这个程序的工作原理。第 3-6 行包含变量声明。在第 3-5 行中，声明了三个`char`类型数组，即`msgOriginal`、`msgEncrypt`和`msgDecrypt`。在第 6 行，变量`a`的值被设置为 3。

第 7-14 行包含函数`menu()`的定义。此函数在屏幕上为用户显示菜单，以便可以方便地使用此程序中的各种选项。第 9-12 行要求用户输入适当的选择，并描述可供用户使用的各种选项。第 13 行读取用户输入的选择，并将此选择存储在`int`变量`intChoice`中。

第 15-27 行包含函数`encryptMsg()`的定义。此函数将明文转换为密文。第 18-19 行要求用户输入明文。第 21 行读取此明文并将其存储在变量`msgOriginal`中。第 23-24 行包含一个`for`循环。在此`for`循环中，根据乘法密码逻辑将明文转换为密文。第 26 行在屏幕上显示加密后的消息。

第 28-46 行包含函数`decryptMsg()`的定义。此函数从密文中恢复出明文。第 33 行要求用户输入密文。用户输入的密文在第 35 行被读取并存储在变量`msgEncrypt`中。第 37-43 行包含两个连续的`for`循环。在这些`for`循环中，从密文中恢复出明文。在第 45 行，解密后的消息显示在屏幕上。

第 47-63 行包含函数`main()`的定义。第 49-62 行包含一个`do-while`循环。这看起来像一个无限循环，但是，第 60 行的函数`exit()`有效地停止了此循环的执行。第 50 行调用函数`menu()`，该函数在屏幕上为用户显示菜单。用户输入的选择存储在`int`变量`intChoice`中。第 51-61 行包含一个`switch`语句。存储在`intChoice`中的值被传递给此语句。如果`intChoice`的值为 1，则调用函数`encryptMsg()`。如果`intChoice`的值为 2，则调用函数`decryptMsg()`。如果`intChoice`为其他值，则调用函数`exit()`，该函数终止`do-while`循环的执行，并终止此程序的执行。

## 10-5. 使用仿射密码方法

### 问题

您希望使用仿射密码方法实现一个密码系统。

优点：

*   提供的安全级别优于乘法密码
*   系统要求不是很高
*   利用了凯撒密码和乘法密码的优点

缺点：

*   逻辑不简单，因此程序实现和调试有些困难
*   使用高速计算机可以通过暴力破解技术破译密文
*   密钥的安全传输很困难

### 解决方案

编写一个 C 程序，使用`仿射密码`方法实现一个密码系统，具体要求如下：

*   程序定义以下函数：(a) `menu()` 用于在屏幕上为用户显示菜单，(b) `encryptMsg()` 用于加密明文，(c) `decryptMsg()` 用于解密密文。
*   程序还定义`char`类型数组`msgOriginal`、`msgEncrypt`和`msgDecrypt`来存储消息。数组应能容纳 100 个字符。

#### 代码

按照这些规范编写的 C 程序代码如下。在文本编辑器中输入以下 C 程序，并将其保存在文件夹`C:\Code`中，文件名为`crypt5.c`：



```
/* 本程序使用仿射密码方法实现了一个加密系统。 */
/* BL */
#include                                                  /* L1 */
#include                                                 /* L2 */
/* BL */
char msgOriginal[100];                                             /* L3 */
char msgEncrypt[100];                                              /* L4 */
char msgDecrypt[100];                                              /* L5 */
int intChoice, length, a = 3, b = 5;                               /* L6 */
/* BL */
void menu()                                                        /* L7 */
{                                                                  /* L8 */
printf("\n 输入 1 加密消息。");                                   /* L9 */
printf("\n 输入 2 解密已加密的消息。");                            /* L10 */
printf("\n 输入 3 停止程序运行。");                               /* L11 */
printf("\n 现在输入您的选择（1、2 或 3）并按回车键："); /* L12 */
scanf("%d", &intChoice);                                         /* L13 */
}                                                                  /* L14 */
/* BL  */
void encryptMsg()                                                  /* L15 */
{                                                                  /* L16 */
int i;                                                           /* L17 */
printf("请输入要加密的消息（全部大写，不要包含\n"); /* L18 */
printf("空格和标点符号，最多 100 个字符）：\n"); /* L19 */
fflush(stdin);                                                   /* L20 */
gets(msgOriginal);                                               /* L21 */
length = strlen(msgOriginal);                                    /* L22 */
for (i = 0; i < length; i++)                                     /* L23 */
msgEncrypt[i] = ((((a * msgOriginal[i]) + b) % 26) + 65);      /* L24 */
msgEncrypt[length] = '\0';                                       /* L25 */
printf("\n 加密后的消息：%s", msgEncrypt);                   /* L26 */
}                                                                  /* L27 */
/* BL */
void decryptMsg()                                                  /* L28 */
{                                                                  /* L29 */
int i;                                                            /* L30 */
int aInv = 0;                                                    /* L31 */
int flag = 0;                                                    /* L32 */
printf("请输入要解密的消息（最多 100 个字符）：\n");     /* L33 */
fflush(stdin);                                                   /* L34 */
gets(msgEncrypt);                                                /* L35 */
length = strlen(msgEncrypt);                                     /* L36 */
for (i = 0; i < 26; i++) {                                       /* L37 */
flag = (a * i) % 26;                                           /* L38 */
if (flag == 1)                                                 /* L39 */
aInv = i;                                                  /* L40 */
}                                                               /* L41 */
for (i = 0; i < length; i++)                                    /* L42 */
msgDecrypt[i] = (((aInv * ((msgEncrypt[i] - b)) % 26)) + 65);   /* L43 */
msgDecrypt[length] = '\0';                                      /* L44 */
printf("\n 解密后的消息：%s", msgDecrypt);                  /* L45 */
}                                                                  /* L46 */
/* BL  */
void main()                                                        /* L47 */
{                                                                  /* L48 */
do {                                                             /* L49 */
menu();                                                        /* L50 */
switch (intChoice) {                                           /* L51 */
case 1:                                                      /* L52 */
encryptMsg();                                       /* L53 */
break;                                              /* L54 */
case 2:                                                      /* L55 */
decryptMsg();                                       /* L56 */
break;                                              /* L57 */
default:                                                     /* L58 */
printf("\n 谢谢。\n");                           /* L59 */
exit(0);                                            /* L60 */
}                                                              /* L61 */
} while (1);                                                     /* L62 */
}                                                                  /* L63 */
```

编译并执行此程序。该程序的一次运行示例如下：

```
输入 1 加密消息。
输入 2 解密已加密的消息。
输入 3 停止程序运行。
现在输入您的选择（1、2 或 3）并按回车键：1
请输入要加密的消息（全部大写，不要包含
空格和标点符号，最多 100 个字符）：
CANDCRYPTOGRAPHYISVERYPOWERFULCOMBINATION
加密后的消息：YSFBYRMLXIKRSLNMQUDERMLIGERHAZYICVQFSXQIF
输入 1 加密消息。
输入 2 解密已加密的消息。
输入 3 停止程序运行。
现在输入您的选择（1、2 或 3）并按回车键：2
请输入要解密的消息（最多 100 个字符）：
YSFBYRMLXIKRSLNMQUDERMLIGERHAZYICVQFSXQIF
解密后的消息：CANDCRYPTOGRAPHYISVERYPOWERFULCOMBINATION
输入 1 加密消息。
输入 2 解密已加密的消息。
输入 3 停止程序运行。
现在输入您的选择（1、2 或 3）并按回车键：3
谢谢。
```



### 工作原理

首先，我们来讨论 `Affine cipher`（仿射密码）的工作原理。`Multiplicative cipher`（乘法密码）的一个显著缺点是，明文中的字母 A 加密后始终是 A。这是一个漏洞。为了解决这个缺点，`Multiplicative cipher` 被改进为 `Affine cipher`。`Affine cipher` 是 `Multiplicative cipher` 和 `Caesar cipher`（凯撒密码）的结合。因此，`Affine cipher` 有两个密钥，即 key_A 和 key_B；在本程序中，这两个密钥分别由变量 `a` 和 `b` 表示。此外，在第 6 行，它们的值被设置为 3（对应 `a`）和 5（对应 `b`）。第一个密钥 key_A 用于 `Affine cipher` 的乘法部分，第二个密钥 key_B 用于 `Affine cipher` 的凯撒部分。`Affine cipher` 中对 key_A 选择的限制与 `Multiplicative cipher` 相同。与 `Caesar cipher` 类似，对 key_B 的选择几乎没有限制。

第 24 行主要将明文加密为密文，下面将其复制出来供您快速参考：

```
msgEncrypt[i] = ((((a * msgOriginal[i]) + b) % 26) + 65);      /* L24 */
```

这里，`msgOriginal[i]` 表示明文中第 `(i+1)` 个字符的 ASCII 值。同时，`a` 和 `b` 分别是第一个和第二个密钥。密钥 `a` 用于乘法部分，密钥 `b` 用于凯撒部分。26 是符号集的大小，因为只使用大写字母 A..Z 来构成明文。最后，整数 65 是字母 A 的 ASCII 值。

第 43 行主要解密密文以还原明文，下面将其复制出来供您快速参考：

```
msgDecrypt[i] = (((aInv * ((msgEncrypt[i] - b)) % 26)) + 65);     /* L43 */
```

这里，`aInv` 是 `(a % 26)` 的模逆元，`b` 是用于凯撒部分的第二个密钥，`msgEncrypt[i]` 是密文中第 `(i+1)` 个字符的 ASCII 值，26 是符号集的大小，65 是 A 的 ASCII 值。

现在我们来讨论这个程序的工作原理。第 3-6 行包含变量声明。在第 3-5 行，声明了三个 `char` 类型数组，即 `msgOriginal`、`msgEncrypt` 和 `msgDecrypt`。在第 6 行，变量 `a` 的值被设置为 3，变量 `b` 的值被设置为 5。

第 7-14 行包含函数 `menu()` 的定义。此函数在屏幕上为用户显示菜单，以便方便地使用本程序中的各种选项。第 9-12 行要求用户输入适当的选择，并描述可供用户使用的各种选项。第 13 行读取用户输入的选择，并将此选择存储在 `int` 变量 `intChoice` 中。

第 15-27 行包含函数 `encryptMsg()` 的定义。此函数将明文转换为密文。第 18-19 行要求用户输入明文。第 21 行读取此明文并将其存储在变量 `msgOriginal` 中。第 23-24 行包含一个 `for` 循环。在此 `for` 循环中，根据仿射密码逻辑将明文转换为密文。第 26 行在屏幕上显示加密后的消息。

第 28-46 行包含函数 `decryptMsg()` 的定义。此函数从密文中还原明文。第 33 行要求用户输入密文。用户输入的密文在第 35 行被读取并存储在变量 `msgEncrypt` 中。第 37-43 行包含两个连续的 `for` 循环。在这些 `for` 循环中，从密文中还原出明文。在第 45 行，解密后的消息显示在屏幕上。

第 47-63 行包含函数 `main()` 的定义。第 49-62 行包含一个 `do-while` 循环。这看起来是一个无限循环，然而，第 60 行的函数 `exit()` 有效地停止了此循环的执行。第 50 行调用函数 `menu()`，该函数在屏幕上为用户显示菜单。用户输入的选择存储在 `int` 变量 `intChoice` 中。第 51-61 行包含一个 `switch` 语句。存储在 `intChoice` 中的值被传递给此语句。如果 `intChoice` 的值为 1，则调用函数 `encryptMsg()`。如果 `intChoice` 的值为 2，则调用函数 `decryptMsg()`。如果 `intChoice` 为其他值，则调用函数 `exit()`，该函数终止 `do-while` 循环的执行，并终止此程序的运行。

## 10-6\. 使用简单替换密码方法

### 问题

您希望使用简单替换密码方法实现一个密码系统。

优点：

*   提供的安全级别良好
*   系统要求不高
*   使用的逻辑易于实现

缺点：

*   程序执行速度不是很快
*   使用高速计算机可以通过暴力破解技术破译密文
*   密钥的安全传输很困难

### 解决方案

编写一个 C 程序，使用 `Simple Substitution cipher`（简单替换密码）方法实现一个密码系统，具体要求如下：

*   程序定义以下函数：(a) `generateKey()` 用于生成加密密钥和解密密钥，(b) `menu()` 用于在屏幕上为用户显示菜单，(c) `encryptMsg()` 用于加密明文，(d) `decryptMsg()` 用于解密密文。
*   程序还定义了 `char` 类型数组 `msgOriginal`、`msgEncrypt` 和 `msgDecrypt` 来存储消息。数组应能容纳 100 个字符。

#### 代码

根据这些规范编写的 C 程序代码如下。在文本编辑器中输入以下 C 程序，并将其保存在文件夹 `C:\Code` 中，文件名为 `crypt6.c`：


```c
/* 本程序使用简单替换密码方法实现加密系统 */
/* BL */
#include                                                  /* L1 */
#include                                                 /* L2 */
#include                                                 /* L3 */
/* BL */
char msgOriginal[100];                                             /* L4 */
char msgEncrypt[100];                                              /* L5 */
char msgDecrypt[100];                                              /* L6 */
int intEncryptKey[26], intDecryptKey[26];                          /* L7 */
int intChoice, i, j, seed, length, randNum, num, flag = 1, tag = 0;   /* L8 */
/* BL */
void generateKey()                                                 /* L9 */
{                                                                  /* L10 */
printf("\n 输入种子 S (1 <= S <= 30000): ");                      /* L11 */
scanf("%d", &seed);                                              /* L12 */
srand(seed);                                                     /* L13 */
for(i=0; i < 26; i++)                                            /* L14 */
intEncryptKey[i] = -1;                                         /* L15 */
for(i=0; i < 26; i++) {                                          /* L16 */
do {                                                           /* L17 */
randNum = rand();                                            /* L18 */
num = randNum % 26;                                          /* L19 */
flag = 1;                                                    /* L20 */
for(j = 0; j < 26; j++)                                      /* L21 */
if (intEncryptKey[j] == num)                               /* L22 */
flag = 0;                                               /* L23 */
if (flag == 1){                                            /* L24 */
intEncryptKey[i] = num;                                  /* L25 */
tag = tag + 1;                                           /* L26 */
}                                                          /* L27 */
} while ((!flag) && (tag < 26 ));                              /* L28 */
}                                                                /* L29 */
printf("\n 加密密钥 = ");                                         /* L30 */
for(i=0; i < 26; i++)                                            /* L31 */
printf("%c", intEncryptKey[i] + 65);                           /* L32 */
for(i = 0; i < 26; i++) {                                        /* L33 */
for(j = 0; j < 26; j++) {                                      /* L34 */
if(i  == intEncryptKey[j]) {                                 /* L35 */
intDecryptKey[i] = j ;                                     /* L36 */
break;                                                     /* L37 */
}                                                            /* L38 */
}                                                              /* L39 */
}                                                                /* L40 */
printf("\n 解密密钥 = ");                                         /* L41 */
for(i=0; i < 26; i++)                                            /* L42 */
printf("%c", intDecryptKey[i] + 65);                           /* L43 */
}                                                                  /* L44 */
/* BL  */
void menu()                                                        /* L45 */
{                                                                  /* L46 */
printf("\n 输入 1 加密消息。");                                   /* L47 */
printf("\n 输入 2 解密已加密的消息。");                           /* L48 */
printf("\n 输入 3 停止程序执行。");                               /* L49 */
printf("\n 现在输入您的选择 (1、2 或 3) 并按回车键: ");          /* L50 */
scanf("%d", &intChoice);                                         /* L51 */
}                                                                  /* L52 */
/* BL  */
void encryptMsg()                                                  /* L53 */
{                                                                  /* L54 */
printf("请输入要加密的消息，全部使用大写字母，不要包含 \n");     /* L55 */
printf("空格和标点符号（最多 100 个字符）: \n");                 /* L56 */
fflush(stdin);                                                   /* L57 */
gets(msgOriginal);                                               /* L58 */
length = strlen(msgOriginal);                                    /* L59 */
for (i = 0; i < length; i++)                                     /* L60 */
msgEncrypt[i] = (intEncryptKey[(msgOriginal[i]) - 65]) + 65;   /* L61 */
msgEncrypt[length] = '\0';                                       /* L62 */
printf("\n 加密后的消息: %s", msgEncrypt);                        /* L63 */
}                                                                  /* L64 */
/* BL */
void decryptMsg()                                                  /* L65 */
{                                                                  /* L66 */
printf("请输入要解密的消息（最多 100 个字符）: \n");             /* L67 */
fflush(stdin);                                                   /* L68 */
gets(msgEncrypt);                                                /* L69 */
length = strlen(msgEncrypt);                                     /* L70 */
for (i = 0; i < length; i++)                                     /* L71 */
msgDecrypt[i] = (intDecryptKey[(msgEncrypt[i]) - 65]) + 65;     /* L72 */
msgDecrypt[length] = '\0';                                      /* L73 */
printf("\n 解密后的消息: %s", msgDecrypt);                        /* L74 */
}                                                                  /* L75 */
/* BL  */
void main()                                                        /* L76 */
{                                                                  /* L77 */
generateKey();                                                   /* L78 */
do {                                                             /* L79 */
menu();                                                        /* L80 */
switch (intChoice) {                                           /* L81 */
case 1:                                                      /* L82 */
encryptMsg();                                       /* L83 */
break;                                              /* L84 */
case 2:                                                      /* L85 */
decryptMsg();                                       /* L86 */
break;                                              /* L87 */
default:                                                     /* L88 */
printf("\n 谢谢。\n");                               /* L89 */
exit(0);                                            /* L90 */
}                                                              /* L91 */
} while (1);                                                     /* L92 */
}                                                                  /* L93 */
```


编译并执行此程序。该程序的一次运行示例如下：

```
Enter seed S (1 <= S <= 30000): 2000
Encryption KEY = KJVWBAIZRUHNFXGDMTLPOQSCEY
Decryption KEY = FEXPYMOKGBASQLUTVIWRJCDNZH
Enter 1 to Encrypt a Message.
Enter 2 to Decrypt an Encrypted Message.
Enter 3 to Stop the Execution of Program.
Now Enter Your Choice (1, 2, or 3) and Strike Enter Key: 1
Enter the Message to Encrypt in FULL CAPS, Do Not Include
Spaces and Punctuation Symbols (upto 100 characters):
CANDCRYPTOGRAPHYISVERYPOWERFULCOMBINATION
Encrypted Message: VKXWVTEDPGITKDDZERLQBTEDGSBTAONVGFJRXKPRGX
Enter 1 to Encrypt a Message.
Enter 2 to Decrypt an Encrypted Message.
Enter 3 to Stop the Execution of Program.
Now Enter Your Choice (1, 2, or 3) and Strike Enter Key: 2
Enter the Message to Decrypt (upto 100 characters):
VKXWVTEDPGITKDDZERLQBTEDGSBTAONVGFJRXKPRGX
Decrypted Message: CANDCRYPTOGRAPHYISVERYPOWERFULCOMBINATION
Enter 1 to Encrypt a Message.
Enter 2 to Decrypt an Encrypted Message.
Enter 3 to Stop the Execution of Program.
Now Enter Your Choice (1, 2, or 3) and Strike Enter Key: 3
Thank you.
```

### 工作原理

首先，我们来讨论`Simple Substitution cipher`（简单替换密码）的工作原理。在`Simple Substitution cipher`中，加密密钥和解密密钥的长度均为 26 个字母。这里，为了简单起见，明文仅由大写字母 A..Z 组成。要创建加密密钥，只需将全部 26 个大写字母按随机顺序逐一排列，即可得到加密密钥。该程序一次示例运行中生成的加密密钥如下所示：

```
Encryption KEY = KJVWBAIZRUHNFXGDMTLPOQSCEY
```

对于`Simple Substitution cipher`，可能的加密密钥数量高达 403,291,461,126,605,635,584,000,000 个。这排除了破解`Simple Substitution cipher`生成的密文的可能性。即使你使用一台每秒尝试十亿个密钥的计算机，也需要大约一百二十亿年才能尝试完所有可能的密钥。

假设你的明文是 CAT。我们来加密它。下面将加密密钥与标准字母表并列显示，以便快速比较：

```
Standard Alphabet = ABCDEFGHIJKLMNOPQRSTUVWXYZ
Encryption KEY    = KJVWBAIZRUHNFXGDMTLPOQSCEY
```

字母 C（标准字母表中的第三个字母）将被加密为字母 V，因为加密密钥中的第三个字母是 V。字母 A（标准字母表中的第一个字母）将被加密为字母 K，因为加密密钥中的第一个字母是 K。字母 T（标准字母表中的第二十个字母）将被加密为字母 P，因为加密密钥中的第二十个字母是 P。因此，密文是 VKP。

现在我们来解密这个密文。与该加密密钥对应的解密密钥如下所示，并与标准字母表并列显示，以便快速比较：

```
Standard Alphabet = ABCDEFGHIJKLMNOPQRSTUVWXYZ
Decryption KEY    = FEXPYMOKGBASQLUTVIWRJCDNZH
```

密文是 VKP。字母 V 将被解密为字母 C，因为解密密钥中的第二十二个字母是 C。字母 K 将被解密为字母 A，因为解密密钥中的第十一个字母是 A。字母 P 将被解密为字母 T，因为解密密钥中的第十六个字母是 T。因此，从密文中恢复出的明文是 CAT，与预期一致。

加密密钥是通过随机逐一放置 26 个字母生成的。然而，解密密钥的生成依赖于加密密钥。让我们看看上面给出的解密密钥是如何生成的。

解密密钥的第一个字母是 F，因为在加密密钥中，A 是第六个字母，而标准字母表中的第六个字母是 F。解密密钥的第二个字母是 E，因为在加密密钥中，B 是第五个字母，而标准字母表中的第五个字母是 E。解密密钥的第三个字母是 X，因为在加密密钥中，C 是第二十四个字母，而标准字母表中的第二十四个字母是 X。以此类推。

在此程序中生成加密密钥时，使用函数`rand()`生成随机数。计算机中的随机数生成并非真正的随机。然而，在此程序中，提供了输入“种子”（一个整数）的功能，这可以使计算机中的随机数生成接近真正的随机数生成。用户每次运行程序时都可以输入不同的`seed`，从而获得不同的加密密钥。

现在我们来讨论这个程序的工作原理。第 4-8 行包含变量声明。在第 4-6 行中，声明了三个`char`类型数组，即`msgOriginal`、`msgEncrypt`和`msgDecrypt`。这些`char`数组的大小为 100。在第 7 行中，声明了两个`int`类型数组，即`intEncryptKey`和`intDecryptKey`。这些`int`数组的大小为 26。在第 8 行中，声明了几个`int`类型变量。

第 9-44 行包含函数`generateKey()`的定义。此函数生成两个密钥，即加密密钥和解密密钥。第 11 行要求用户输入“种子”，它只是一个范围在 1 到 30,000 之间的整数。用户输入的“种子”在第 12 行被读取并存储在变量`seed`中。此“种子”用于生成随机数。第 14-15 行包含一个`for`循环，该循环将数字-1 放入数组`intEncryptKey`的每个单元格中。任何单元格中的数字-1 表示该单元格尚未放置正确的密钥。第 16-29 行包含一个`for`循环。在此`for`循环中，生成加密密钥，即随机地将 26 个大写字母填入数组`intEncryptKey`。此加密密钥在第 30-32 行显示在屏幕上。第 31-40 行再次包含一个`for`循环。在此`for`循环中，生成解密密钥。然而，此解密密钥依赖于加密密钥，并在第 41-43 行显示在屏幕上。

第 45-52 行包含函数`menu()`的定义。此函数在屏幕上为用户显示菜单，以便方便地使用此程序中的各种选项。第 47-50 行要求用户输入适当的选择，并描述可供用户使用的各种选项。第 51 行读取用户输入的选择，并将此选择存储在`int`变量`intChoice`中。

第 53-64 行包含函数`encryptMsg()`的定义。此函数将明文转换为密文。第 55-56 行要求用户输入明文。第 58 行读取此明文并将其存储在变量`msgOriginal`中。第 60-61 行包含一个`for`循环。在此`for`循环中，根据简单替换密码逻辑将明文转换为密文。第 63 行在屏幕上显示加密后的消息。

第 65-75 行包含函数`decryptMsg()`的定义。此函数从密文中恢复明文。第 67 行要求用户输入密文。用户输入的密文在第 69 行被读取并存储在变量`msgEncrypt`中。第 71-72 行包含一个`for`循环，该循环从密文中恢复明文并将其存储在`msgDecrypt`中。在第 74 行，解密后的消息显示在屏幕上。

第 76-93 行包含函数`main()`的定义。第 78 行包含对函数`generateKey()`的调用。第 79-92 行包含一个`do-while`循环。这看起来像一个无限循环，然而，第 90 行中的函数`exit()`有效地停止了此循环的执行。第 80 行调用函数`menu()`，该函数在屏幕上为用户显示菜单。用户输入的选择存储在`int`变量`intChoice`中。第 81-91 行包含一个`switch`语句。存储在`intChoice`中的值被传递给此语句。如果`intChoice`的值为 1，则调用函数`encryptMsg()`。如果`intChoice`的值为 2，则调用函数`decryptMsg()`。如果`intChoice`的值为其他值，则调用函数`exit()`，该函数终止`do-while`循环的执行，并终止此程序的执行。

## 10-7. 使用维吉尼亚密码方法



### 问题

你希望使用维吉尼亚密码方法实现一个加密系统。

优点：

*   提供的安全级别优于凯撒密码方法。在大约 300 年的时间里，这种密码被认为无法破解，然而，查尔斯·巴贝奇和弗里德里希·卡西斯基在 19 世纪中期各自独立发明了一种破解方法。
*   实现和调试起来不太困难。
*   结合了凯撒密码方法和多密钥的优点。

缺点：

*   所使用的逻辑并非十分简单。
*   密文可以使用高速计算机通过暴力破解技术进行解密。
*   密钥的安全传输很困难。

### 解决方案

编写一个 C 程序，使用`Vigenère cipher`方法实现一个加密系统，具体要求如下：

*   程序定义以下函数：(a) `getKey()` 用于接收用户输入的文本密钥，(b) `menu()` 用于在屏幕上向用户显示菜单，(c) `encryptMsg()` 用于加密明文，以及 (d) `decryptMsg()` 用于解密密文。
*   程序还定义了`char`类型的数组`msgOriginal`、`msgEncrypt`和`msgDecrypt`来存储消息。数组应能容纳 100 个字符。

#### 代码

根据上述规范编写的 C 程序代码如下。在文本编辑器中输入以下 C 程序，并将其保存在文件夹`C:\Code`中，文件名为`crypt7.c`：

```
/* 该程序使用维吉尼亚密码方法实现一个加密系统。 */
/* BL */
#include                                                  /* L1 */
#include                                                 /* L2 */
/* BL */
char msgOriginal[100];                                             /* L3 */
char msgEncrypt[100];                                              /* L4 */
char msgDecrypt[100];                                              /* L5 */
char msgKey[15];                                                   /* L6 */
int intChoice, lenKey, lenMsg, intKey[15];                         /* L7 */
/* BL */
void getKey()                                                      /* L8 */
{                                                                  /* L9 */
int i, j;                                                        /* L10 */
fflush(stdin);                                                   /* L11 */
printf("\n 请输入全大写的文本密钥，不要包含空格和\n"); /* L12 */
printf("标点符号（最多 15 个字符）：\n");          /* L13 */
gets(msgKey);                                                    /* L14 */
lenKey = strlen(msgKey);                                         /* L15 */
for(i = 0; i = 'a' && ch  'z')                                               /* L40 */
ch = ch - 'z' + 'a' - 1;                                 /* L41 */
msgEncrypt[i] = ch;                                       /* L42 */
}                                                            /* L43 */
else if(ch >= 'A' && ch  'Z')                                               /* L46 */
ch = ch - 'Z' + 'A' - 1;                                 /* L47 */
msgEncrypt[i] = ch;                                        /* L48 */
}                                                            /* L49 */
}                                                              /* L50 */
msgEncrypt[lenMsg] = '\0';                                       /* L51 */
printf("\n 加密后的消息：%s", msgEncrypt);                   /* L52 */
}                                                                  /* L53 */
/* BL  */
void decryptMsg()                                                  /* L54 */
{                                                                  /* L55 */
int i, j, ch;                                                    /* L56 */
fflush(stdin);                                                   /* L57 */
printf("请输入要解密的消息（最多 100 个字母）：\n"); /* L58 */
gets(msgEncrypt);                                                /* L59 */
lenMsg = strlen(msgEncrypt);                                     /* L60 */
for(i = 0; i = 'a' && ch = 'A' && ch <= 'Z'){                               /* L70 */
ch = ch - intKey[j];                                         /* L71 */
if(ch < 'A')                                                 /* L72 */
ch = ch + 'Z' - 'A' + 1;                                   /* L73 */
msgDecrypt[i] = ch;                                          /* L74 */
}                                                              /* L75 */
}                                                                /* L76 */
msgDecrypt[lenMsg] = '\0';                                       /* L77 */
printf("\n 解密后的消息：%s", msgDecrypt);                   /* L78 */
}                                                                  /* L79 */
/* BL  */
void main()                                                        /* L80 */
{                                                                  /* L81 */
getKey();                                                        /* L82 */
do {                                                             /* L83 */
menu();                                                        /* L84 */
switch (intChoice) {                                           /* L85 */
case 1:                                                      /* L86 */
encryptMsg();                                       /* L87 */
break;                                              /* L88 */
case 2:                                                      /* L89 */
decryptMsg();                                       /* L90 */
break;                                              /* L91 */
default:                                                     /* L92 */
printf("\n 谢谢。\n");                           /* L93 */
exit(0);                                            /* L94 */
}                                                              /* L95 */
} while (1);                                                     /* L96 */
}                                                                  /* L97 */
```

编译并执行此程序。该程序的一次运行示例如下：

```
请输入全大写的文本密钥，不要包含空格和
标点符号（最多 15 个字符）：
WORLDPEACE
输入 1 加密消息。
输入 2 解密已加密的消息。
输入 3 停止程序执行。
现在输入您的选择（1、2 或 3）并按回车键：1
请输入要加密的消息（最多 100 个字母），不要包含
空格和标点符号：
CandCryptographyIsVeryPowerfulCombination
加密后的消息：YoeoFgcpvscfraknMsXinmGzztvfwpYcdmlcetksj
输入 1 加密消息。
输入 2 解密已加密的消息。
输入 3 停止程序执行。
现在输入您的选择（1、2 或 3）并按回车键：2
请输入要解密的消息（最多 100 个字母）：
YoeoFgcpvscfraknMsXinmGzztvfwpYcdmlcetksj
解密后的消息：CandCryptographyIsVeryPowerfulCombination
输入 1 加密消息。
输入 2 解密已加密的消息。
输入 3 停止程序执行。
现在输入您的选择（1、2 或 3）并按回车键：3
谢谢。
```



### 工作原理

首先，我们来讨论一下 `Vigenère cipher` 的工作原理。`Vigenère cipher` 本质上就是使用多个密钥的 `Caesar cipher`。它以意大利密码学家布莱斯·德·维吉尼亚（Blaise de Vigenère）的名字命名。然而，它极有可能是由另一位意大利密码学家吉奥万·巴蒂斯塔·贝拉索（Giovan Battista Bellaso）发明的。由于它使用了多个密钥，因此也被称为 `Polyalphabetic Substitution cipher`。假设单词 CAT 是 `Vigenere cipher` 的密钥。字母 A 到 Z 分别按顺序编号为 0 到 25，如图 10-2 所示。这里，字母 C 表示密钥为 2，字母 A 表示密钥为 0，字母 T 表示密钥为 19。在加密和解密过程中，这些密钥按循环顺序使用。加密时，明文的第一个字母使用密钥 2 加密，明文的第二个字母使用密钥 0 加密，明文的第三个字母使用密钥 19 加密，明文的第四个字母使用密钥 2 加密，依此类推。解密时，也按相同顺序使用这些密钥。

为简单起见，我们仅使用大写字母来构造一个示例明文。不过，在程序中，同时考虑了大写和小写字母。假设明文是 COMPUTER，我们使用密钥 CAT 对其进行加密。密钥将按以下顺序使用：

```
明文    =     C     O     M     P     U     T     E     R
密钥    =     2     0     19    2     0     19    2     0
密文    =     E     O     F     R     U     M     G     R
```

明文中的第一个字母是 C，其序号为 2，密钥也为 2，因此它加密为（C 的序号 + 密钥 = 2 + 2 = 4 =）E。明文中的第二个字母是 O，其序号为 14，密钥为 0，因此它加密为（O 的序号 + 密钥 = 14 + 0 = 14 =）O。明文中的第三个字母是 M，其序号为 12，密钥为 19，因此它加密为（M 的序号 + 密钥 = 12 + 19 = 31 = 31 - 26 = 5 =）F。明文中的第四个字母是 P，其序号为 15，密钥为 2，因此它加密为（P 的序号 + 密钥 = 15 + 2 = 17 =）R。按此方式继续，我们得到密文 EOFRUMGR。只需逆向操作，即可从密文中还原出明文。

现在我们来讨论这个程序的工作原理。第 3-7 行包含变量声明。在第 3-6 行中，声明了四个 `char` 类型数组，分别是 `msgOriginal`、`msgEncrypt`、`msgDecrypt` 和 `msgKey`。前三个 `char` 数组的大小为 100，第四个数组的大小为 15。在第 7 行中，声明了一个大小为 15 的 `int` 类型数组 `intKey`。此外，在第 7 行中还声明了几个 `int` 类型变量。

第 8-18 行包含了函数 `getKey()` 的定义。此函数接收用户输入的文本密钥。第 12-13 行要求用户输入大写形式的文本密钥。用户输入的文本密钥在第 14 行被读取并存储在变量 `msgKey` 中。第 16-17 行包含一个 `for` 循环，在此循环中，`msgKey` 中字母的序号被填充到数组 `intKey` 中。

第 19-26 行包含了函数 `menu()` 的定义。此函数在屏幕上为用户显示菜单，以便方便地使用此程序中的各种选项。第 21-24 行要求用户输入适当的选择，并描述了可供用户使用的各种选项。第 25 行读取用户输入的选择，并将此选择存储在 `int` 变量 `intChoice` 中。

第 27-53 行包含了函数 `encryptMsg()` 的定义。此函数将明文转换为密文。第 31-32 行要求用户输入明文。第 33 行读取此明文并将其存储在变量 `msgOriginal` 中。第 35-50 行包含一个 `for` 循环。在此 `for` 循环中，根据 `Vigenere cipher` 逻辑将明文转换为密文。第 52 行在屏幕上显示加密后的消息。

第 54-79 行包含了函数 `decryptMsg()` 的定义。此函数从密文中还原出明文。第 58 行要求用户输入密文。用户输入的密文在第 59 行被读取并存储在变量 `msgEncrypt` 中。第 61-76 行包含一个 `for` 循环，该循环从密文中还原出明文并将其存储在 `msgDecrypt` 中。在第 78 行，解密后的消息被显示在屏幕上。

第 80-97 行包含了函数 `main()` 的定义。第 82 行包含对函数 `getKey()` 的调用。第 83-96 行包含一个 `do-while` 循环。这看起来是一个无限循环，然而，第 94 行中的函数 `exit()` 有效地停止了此循环的执行。第 84 行调用函数 `menu()`，该函数在屏幕上为用户显示菜单。用户输入的选择存储在 `int` 变量 `intChoice` 中。第 85-95 行包含一个 `switch` 语句。存储在 `intChoice` 中的值被传递给此语句。如果 `intChoice` 的值为 1，则调用函数 `encryptMsg()`。如果 `intChoice` 的值为 2，则调用函数 `decryptMsg()`。如果 `intChoice` 为其他值，则调用函数 `exit()`，该函数终止 `do-while` 循环的执行，并终止此程序的执行。

## 10-8\. 使用一次性密码本加密方法

### 问题

您希望使用一次性密码本加密方法实现一个密码系统。

优点：

*   几乎不可破解的密码；除非密钥泄露，否则无法破解
*   基于简单的逻辑
*   系统要求不高

缺点：

*   密钥与明文等长，因此如果消息很长，生成密钥会很耗时
*   密钥需要按“即用即弃”的原则生成
*   由于密钥长度异常，密钥的处理和存储很麻烦
*   与其他方法相比，安全传输密钥非常困难

### 解决方案

编写一个 C 程序，使用 `One-Time Pad cipher` 方法实现一个密码系统，具体要求如下：

*   程序定义以下函数：(a) `generateKey()` 用于生成密钥，(b) `menu()` 用于在屏幕上为用户显示菜单，(c) `encryptMsg()` 用于加密明文，以及 (d) `decryptMsg()` 用于解密密文。
*   程序还定义了 `char` 类型数组 `msgOriginal`、`msgEncrypt` 和 `msgDecrypt` 来存储消息。数组应能容纳 100 个字符。

#### 代码

根据这些规范编写的 C 程序代码如下。在文本编辑器中输入以下 C 程序，并将其保存在文件夹 `C:\Code` 中，文件名为 `crypt8.c`：



```
/* 本程序使用一次性密码本加密方法实现了一个密码系统。 */
/* BL */
#include                                                  /* L1 */
#include                                                 /* L2 */
/* BL */
char msgOriginal[100];                                             /* L3 */
char msgEncrypt[100];                                              /* L4 */
char msgDecrypt[100];                                              /* L5 */
char msgKey[100];                                                  /* L6 */
int intChoice, lenKey, lenMsg, intKey[100];                        /* L7 */
/* BL */
void generateKey()                                                 /* L8 */
{                                                                  /* L9 */
int i, randNum, num, seed;                                       /* L10 */
lenKey = lenMsg;                                                 /* L11 */
printf("\n 输入种子 S (1 <= S <= 30000): ");                        /* L12 */
scanf("%d", &seed);                                              /* L13 */
srand(seed);                                                     /* L14 */
printf("密钥: ");                                                 /* L15 */
for(i = 0; i < lenKey; i++)                                      /* L16 */
{                                                                /* L17 */
randNum = rand() % 26;                                         /* L18 */
intKey[i] = randNum;                                           /* L19 */
num = 'A' + randNum;                                           /* L20 */
msgKey[i] = num;                                               /* L21 */
printf("%c", msgKey[i]);                                       /* L22 */
}                                                                /* L23 */
msgKey[lenKey] = '\0';                                           /* L24 */
}                                                                  /* L25 */
/* BL */
void menu()                                                        /* L26 */
{                                                                  /* L27 */
printf("\n 输入 1 加密消息。");                                      /* L28 */
printf("\n 输入 2 停止程序执行。");                                  /* L29 */
printf("\n 现在输入您的选择 (1 或 2) 并按回车键: ");                /* L30 */
scanf("%d", &intChoice);                                         /* L31 */
}                                                                  /* L32 */
/* BL */
void encryptMsg()                                                  /* L33 */
{                                                                  /* L34 */
int i, j, ch;                                                    /* L35 */
fflush(stdin);                                                   /* L36 */
printf("\n 输入要加密的消息（最多 100 个字母），不要包含\n");       /* L37 */
printf("空格和标点符号:\n");                                      /* L38 */
gets(msgOriginal);                                               /* L39 */
lenMsg = strlen(msgOriginal);                                    /* L40 */
generateKey();                                                   /* L41 */
for(i = 0; i < lenMsg; i++)                                      /* L42 */
{                                                                /* L43 */
ch = msgOriginal[i];                                           /* L44 */
if(ch >= 'a' && ch <= 'z')                                     /* L45 */
{                                                              /* L46 */
ch = ch + intKey[i];                                         /* L47 */
if(ch > 'z')                                                 /* L48 */
ch = ch - 'z' + 'a' - 1;                                   /* L49 */
msgEncrypt[i] = ch;                                          /* L50 */
}                                                              /* L51 */
else if(ch >= 'A' && ch <= 'Z')                               /* L52 */
{                                                              /* L53 */
ch = ch + intKey[i];                                         /* L54 */
if(ch > 'Z')                                                 /* L55 */
ch = ch - 'Z' + 'A' - 1;                                   /* L56 */
msgEncrypt[i] = ch;                                          /* L57 */
}                                                              /* L58 */
}                                                                /* L59 */
msgEncrypt[lenMsg] = '\0';                                       /* L60 */
printf("\n 加密后的消息: %s", msgEncrypt);                         /* L61 */
}                                                                  /* L62 */
/* BL */
void decryptMsg()                                                  /* L63 */
{                                                                  /* L64 */
int i, j, ch;                                                    /* L65 */
fflush(stdin);                                                   /* L66 */
printf("\n 输入要解密的消息（最多 100 个字母）:\n");                /* L67 */
gets(msgEncrypt);                                                /* L68 */
lenMsg = strlen(msgEncrypt);                                     /* L69 */
for(i = 0; i < lenMsg; i++)                                      /* L70 */
{                                                                /* L71 */
ch = msgEncrypt[i];                                           /* L72 */
if(ch >= 'a' && ch <= 'z')                                     /* L73 */
{                                                              /* L74 */
ch = ch - intKey[i];                                         /* L75 */
if(ch < 'a')                                                 /* L76 */
ch = ch + 'z' - 'a' + 1;                                   /* L77 */
msgDecrypt[i] = ch;                                          /* L78 */
}                                                              /* L79 */
else if(ch >= 'A' && ch <= 'Z')                               /* L80 */
{                                                              /* L81 */
ch = ch - intKey[i];                                         /* L82 */
if(ch < 'A')                                                 /* L83 */
ch = ch + 'Z' - 'A' + 1;                                   /* L84 */
msgDecrypt[i] = ch;                                          /* L85 */
}                                                              /* L86 */
}                                                                /* L87 */
msgDecrypt[lenMsg] = '\0';                                       /* L88 */
printf("\n 解密后的消息: %s", msgDecrypt);                         /* L89 */
}                                                                  /* L90 */
/* BL */
void main()                                                        /* L91 */
{                                                                  /* L92 */
do {                                                             /* L93 */
menu();                                                        /* L94 */
switch (intChoice) {                                           /* L95 */
case 1:                                                      /* L96 */
encryptMsg();                                       /* L97 */
decryptMsg();                                       /* L98 */
break;                                              /* L99 */
default:                                                     /* L100 */
printf("\n 谢谢。\n");                              /* L101 */
exit(0);                                            /* L102 */
}                                                              /* L103 */
} while (1);                                                     /* L104 */
}                                                                  /* L105 */
```

编译并执行此程序。该程序的一次运行示例如下：

```
输入 1 加密消息。
输入 2 停止程序执行。
现在输入您的选择 (1 或 2) 并按回车键: 1
输入要加密的消息（最多 100 个字母），不要包含
空格和标点符号:
CandCryptographyIsVeryPowerfulCombination
输入种子 S (1 <= S <= 30000): 2000
密钥: KJVWBAIZRUHRKNAFFHRBXNKUGHDMJHTDKLRWTZVMZ
加密后的消息: MjizDrgokinikchdNzMfolZiclurdsVrwmzjtsdam
输入要解密的消息（最多 100 个字母）:
MjizDrgokinikchdNzMfolZiclurdsVrwmzjtsdam
解密后的消息: CandCryptographyIsVeryPowerfulCombination
输入 1 加密消息。
输入 2 停止程序执行。
现在输入您的选择 (1 或 2) 并按回车键: 2
谢谢。
```



### 工作原理

首先，我们来讨论一下`一次性密码本`的工作原理。`一次性密码本`是一种无法破解的加密方式。它是`维吉尼亚密码`的一种变体，并做了以下修改：

*   文本密钥的长度与明文完全相同。
*   文本密钥的生成方式很简单，就是逐个放入随机选取的字符。
*   文本密钥遵循“一次一密”的原则。使用过的密钥将不再重复使用。

假设明文是 COMPUTER。现在要加密这段明文，你需要生成一个长度为八个字符的密钥，且该密钥由随机选取的字符组成。假设文本密钥为 BDLVACFX。这些字母对应的密钥如下所示（另请参见图 10-2）：

```
文本密钥中的字母   =    B    D    L    V    A    C    F    X
密钥值            =    1    3    11   21   0    2    5    23
```

使用这些密钥，明文 COMPUTER 的加密过程如下：

```
明文              =    C    O    M    P    U    T    E    R
密钥值            =    1    3    11   21   0    2    5    23
密文              =    D    R    X    K    U    V    J    O
```

明文 COMPUTER 被加密为 DRXKUVJO。解密过程则是加密的逆过程。

现在我们来讨论这个程序的工作原理。第 3-7 行是变量声明。在第 3-6 行，声明了四个`char`类型的数组，每个数组大小为 100，分别命名为`msgOriginal`、`msgEncrypt`、`msgDecrypt`和`msgKey`。在第 7 行，声明了一个大小为 100 的`int`类型数组`intKey`。同样在第 7 行，还声明了几个`int`类型的变量。

第 8-23 行是函数`generateKey()`的定义。该函数用于生成密钥。密钥的长度与明文（即`msgOriginal`）相同。第 12 行要求用户输入“种子”，它本质上是一个介于 1 到 30000 之间的整数。用户输入的“种子”在第 13 行被读取，并存储在`int`变量`seed`中。第 15-20 行是一个`for`循环，在该循环中生成密钥并存储在变量`msgKey`中。密钥仅由大写字母组成。第 22 行在屏幕上显示密钥。

第 24-30 行是函数`menu()`的定义。该函数在屏幕上为用户显示菜单，以便方便地使用此程序中的各种选项。第 26-28 行要求用户输入一个合适的选择，并描述了可供用户使用的各种选项。第 29 行读取用户输入的选择，并将其存储在`int`变量`intChoice`中。

第 31-57 行是函数`encryptMsg()`的定义。该函数将明文转换为密文。第 35-36 行要求用户输入明文。第 37 行读取此明文并将其存储在变量`msgOriginal`中。第 38 行计算`msgOriginal`的长度。第 39 行调用函数`generateKey()`。第 40-54 行是一个`for`循环。在这个`for`循环中，根据`一次性密码本`的逻辑将明文转换为密文。第 56 行在屏幕上显示加密后的消息。

第 58-82 行是函数`decryptMsg()`的定义。该函数从密文中还原出明文。第 62 行要求用户输入密文。用户输入的密文在第 63 行被读取并存储在变量`msgEncrypt`中。第 65-79 行是一个`for`循环，它从密文中还原出明文并存储在`msgDecrypt`中。在第 81 行，解密后的消息被显示在屏幕上。

第 83-97 行是函数`main()`的定义。第 85-96 行是一个`do-while`循环。这看起来像一个无限循环，然而，第 94 行的函数`exit()`有效地停止了此循环的执行。第 86 行调用函数`menu()`，该函数在屏幕上为用户显示菜单。用户输入的选择存储在`int`变量`intChoice`中。第 87-95 行是一个`switch`语句。`intChoice`中存储的值被传递给此语句。如果`intChoice`的值为 1，则激活 case 1，并依次调用函数`encryptMsg()`和`decryptMsg()`。如果`intChoice`的值是其他值，则调用函数`exit()`，该函数终止`do-while`循环的执行，同时也终止此程序的执行。

## 10-9\. 使用 RSA 密码方法

### 问题

你想使用 RSA 密码方法实现一个加密系统。

优点：

*   几乎无法破解的密码
*   作为公钥加密系统，解决了密钥安全传输的问题
*   此密码（或任何公钥密码）提供不可否认的数字签名

缺点：

*   使用复杂的算术运算，因此难以实现和调试
*   系统要求高
*   实现此密码可能不经济
*   程序执行速度慢

### 解决方案

编写一个 C 程序，使用`RSA 密码`方法实现一个加密系统，具体要求如下：

*   程序定义函数`prime()`、`findPrime()`、`computeKeys()`、`cd()`、`encryptMsg()`和`decryptMsg()`。函数`prime()`检测给定整数是否为素数。函数`findPrime()`查找第`n`个素数。函数`cd()`和`computeKeys()`共同找出`d`和`e`的允许值。函数`encryptMsg()`将明文转换为密文。函数`decryptMsg()`从密文中还原出明文。
*   程序定义`char`类型数组`msgOriginal`，以及`int`类型数组`d`、`e`、`temp`、`msgEncrypt`和`msgDecrypt`。所有数组的大小应为 100。

#### 代码

根据这些规范编写的 C 程序代码如下。在文本编辑器中输入以下 C 程序，并将其保存在文件夹`C:\Code`中，文件名为`crypt9.c`：


```c
/* 该程序使用 RSA 密码方法实现了一个加密系统。 */
/* BL */
#include                                                 /* L1 */
#include                                                  /* L2 */
#include                                                /* L3 */
/* BL */
long int i, j, p, q, n, t, flag;                                  /* L4 */
long int e[100], d[100], temp[100], msgDecrypt[100], msgEncrypt[100]; /* L5 */
char msgOriginal[100];                                            /* L6 */
int prime(long int);                                              /* L7 */
int findPrime(long int s);                                        /* L8 */
void computeKeys();                                               /* L9 */
long int cd(long int);                                            /* L10 */
void encryptMsg();                                                /* L11 */
void decryptMsg();                                                /* L12 */
/* BL  */
void main() {                                                     /* L13 */
long int s;                                                     /* L14 */
do{                                                             /* L15 */
printf("请输入第 1 个质数的序号 S（10 < S < 40）：");               /* L16 */
scanf("%d",&s);                                                 /* L17 */
}while(s <= 10 || s > 40);                                      /* L18 */
p = findPrime(s);                                               /* L19 */
printf("第 1 个质数 p 为：%d \n", p) ;                              /* L20 */
do{                                                             /* L21 */
printf("请输入第 2 个质数的序号 S（10 < S < 40）：");               /* L22 */
scanf("%d",&s);                                                 /* L23 */
}while(s <= 10 || s > 40);                                      /* L24 */
q = findPrime(s);                                               /* L25 */
printf("第 2 个质数 q 为：%d \n", q) ;                              /* L26 */
printf("\n 请输入要加密的消息，请勿包含空格：\n");                 /* L27 */
fflush(stdin);                                                  /* L28 */
scanf("%s",msgOriginal);                                        /* L29 */
for (i = 0; msgOriginal[i] != NULL; i++)                        /* L30 */
msgDecrypt[i] = msgOriginal[i];                               /* L31 */
n = p * q;                                                      /* L32 */
t = (p - 1) * (q - 1);                                          /* L33 */
computeKeys();                                                  /* L34 */
printf("\ne 和 d 的可能取值如下：\n");                              /* L35 */
for (i = 0; i < k - 1; i++)                                     /* L36 */
printf("\n%d\t%d", e[i], d[i]);                               /* L37 */
encryptMsg();                                                   /* L38 */
decryptMsg();                                                   /* L39 */
getch();                                                        /* L40 */
}                                                                 /* L41 */
/* BL  */
int prime(long int pr)                                           /* L42 */
{                                                                 /* L43 */
int i;                                                          /* L44 */
j = sqrt(pr);                                                   /* L45 */
for (i = 2; i <= j; i++)                                        /* L46 */
{                                                               /* L47 */
if(pr % i == 0)                                               /* L48 */
return 0;                                                   /* L49 */
}                                                               /* L50 */
return 1;                                                       /* L51 */
}                                                                 /* L52 */
/* BL  */
int findPrime(long int s)                                        /* L53 */
{                                                                 /* L54 */
int count = 0, k = 0;                                           /* L55 */
long int i;                                                     /* L56 */
for(i = 1; i <= 1000; i++)                                      /* L57 */
{                                                               /* L58 */
if(prime(i) != 0)                                             /* L59 */
{                                                             /* L60 */
count++;                                                    /* L61 */
if(count == s)                                              /* L62 */
{                                                           /* L63 */
k = i;                                                    /* L64 */
break;                                                    /* L65 */
}                                                           /* L66 */
}                                                             /* L67 */
}                                                               /* L68 */
return k;                                                       /* L69 */
}                                                                 /* L70 */
/* BL  */
void computeKeys()                                               /* L71 */
{                                                                 /* L72 */
int k = 0;                                                      /* L73 */
for(i = 2; i < t; i++)                                          /* L74 */
{                                                               /* L75 */
if(t % i == 0)                                                /* L76 */
continue;                                                     /* L77 */
flag = prime(i);                                                /* L78 */
if(flag == 1 && i != p && i != q)                               /* L79 */
{                                                             /* L80 */
e[k] = i;                                                     /* L81 */
flag = cd(e[k]);                                               /* L82 */
d[k] = flag;                                                   /* L83 */
k++;                                                          /* L84 */
}                                                             /* L85 */
if(k == 99)                                                   /* L90 */
break;                                                        /* L91 */
}                                                             /* L92 */
}                                                                 /* L93 */
}                                                                 /* L94 */
/* BL  */
long int cd(long int x)                                           /* L95 */
{                                                                 /* L96 */
long int k = 1;                                                 /* L97 */
while(1) {                                                      /* L98 */
k = k + t;                                                    /* L99 */
if(k % x == 0)                                                /* L100 */
return(k/x);                                                /* L101 */
}                                                               /* L102 */
}                                                                 /* L103 */
/* BL   */
void encryptMsg()                                                 /* L104 */
{                                                                 /* L105 */
long int pt, ct, key = e[0], k, length;                         /* L106 */
i = 0;                                                          /* L107 */
length = strlen(msgOriginal);                                   /* L108 */
while(i != length) {                                            /* L109 */
pt = msgDecrypt[i];                                           /* L110 */
pt = pt-96;                                                   /* L111 */
k = 1;                                                        /* L112 */
for (j = 0; j < key; j++) {                                   /* L113 */
k = k * pt;                                                 /* L114 */
k = k % n;                                                  /* L115 */
}                                                             /* L116 */
temp[i] = k;                                                  /* L117 */
ct = k + 96;                                                  /* L118 */
msgEncrypt[i] = ct;                                           /* L119 */
i++;                                                          /* L120 */
}                                                               /* L121 */
msgEncrypt[i] =- 1;                                             /* L122 */
printf("\n 加密后的消息：\n");                                   /* L123 */
for (i = 0; msgEncrypt[i] != -1; i++)                           /* L124 */
printf("%c", msgEncrypt[i]);                                  /* L125 */
}                                                                 /* L126 */
/* BL   */
void decryptMsg()                                                 /* L127 */
{                                                                 /* L128 */
long int pt, ct, key = d[0], k;                                 /* L129 */
i = 0;                                                          /* L130 */
while(msgEncrypt[i] != -1) {                                    /* L131 */
ct = temp[i];                                                 /* L132 */
k = 1;                                                        /* L133 */
for (j = 0; j < key; j++) {                                   /* L134 */
k = k * ct;                                                 /* L135 */
k = k % n;                                                  /* L136 */
}                                                             /* L137 */
pt = k + 96;                                                  /* L138 */
msgDecrypt[i] = pt;                                           /* L139 */
i++;                                                          /* L140 */
}                                                               /* L141 */
msgDecrypt[i] =- 1;                                             /* L142 */
printf("\n 解密后的消息：\n");                                   /* L143 */
for (i = 0; msgDecrypt[i] != -1; i++)                           /* L144 */
printf("%c", msgDecrypt[i]);                                  /* L145 */
printf("\n 感谢使用。\n ");                                      /* L146 */
}                                                                 /* L147 */
```

编译并执行该程序。该程序的一次运行结果如图 10-3 所示。

![A433744_1_En_10_Fig3_HTML.jpg](img/A433744_1_En_10_Fig3_HTML.jpg)

图 10-3.

程序 crypt9 的一次示例运行。为节省篇幅，输出结果的一部分已被裁剪。


### 工作原理

首先，我们来讨论一下`RSA 密码`的工作原理。前面所有的密码系统都属于私钥密码系统。在私钥密码系统中，你需要向消息接收者发送：(a) 密文和(b) 密钥。但是，当你将密文和密钥一起发送时，加密的根本目的就受到了挑战。因为任何拥有密钥的人都可以解密密文。在实践中，当双方（发送方和接收方）同意使用私钥密码学时，他们会亲自会面以共享密钥，然后才将密文发送给接收方，并定期如此操作。

共享密钥的问题通过公钥密码系统得到了解决。第一个这样的系统被称为 RSA 密码。它也是最流行的密码系统。它由罗恩·李维斯特、阿迪·萨莫尔和伦纳德·阿德曼于 1977 年首次描述，因此得名 RSA（R 代表罗恩，S 代表萨莫尔，A 代表阿德曼）。

公钥密码有两个密钥，一个用于加密，另一个用于解密。私钥密码只有一个密钥，既用于加密也用于解密。前面所有的密码系统都是私钥密码系统。在前面的一些程序中，提到了两个密钥，一个用于加密，另一个用于解密（例如，配方 10.6，简单替换密码）。但实际上它只是一个密钥，解密密钥不过是加密密钥的另一种合适形式。

`私钥密码`也称为`对称密码`，而`公钥密码`也称为`非对称密码`。在`公钥密码`中，加密密钥称为公钥，解密密钥称为私钥。公钥与所有人共享，然而，私钥是保密的，并且仅由（消息的）接收方持有。因此，公钥用于加密，私钥用于解密。

在`RSA 密码`中，加密和解密的通用过程如下：

*   随机创建两个非常大的质数。这些数字称为 p 和 q。
*   将 p 乘以 q，结果称为 n。因此，n = p * q。
*   计算乘积 (p - 1) * (q - 1)，并将其称为 t。因此，t = (p - 1) * (q - 1)。
*   创建一个随机数 e，使得 e 与 t 互质。同时，1 < e < t。
*   计算 (e % t) 的模逆元，并将其称为 d。这意味着，找到值 d，使得 (d * e) % t = 1。同时 d < t。
*   公钥是 (e, n)，私钥是 (d, n)。
*   将明文中的字母 M 加密为字母 C。操作如下：C = M^e % n。
*   将密文中的字母 C 解密回 M。操作如下：M = C^d % n。

`RSA 密码`的安全性源于这样一个事实：如果将两个大质数相乘，得到的数字很难进行因式分解。

现在我们来讨论这个程序的工作原理。第 4-6 行包含变量声明。第 4 行声明了几个`long int`类型的变量。第 5 行声明了五个`long int`类型的数组。第 6 行声明了一个`char`类型的数组`msgOriginal`。所有数组的大小都是 100。第 7-12 行包含六个函数原型。

第 13-42 行包含函数`main()`的定义。第 15-18 行包含一个`do-while`循环。这个循环要求用户输入第一个质数的序号`S`，其中`S`是范围在 10 到 40 之间的整数。用户输入的数字在第 17 行被读取，并存储在变量`s`中。在第 19 行，调用了函数`findPrime()`，并将`s`作为输入参数传递给它。函数`findPrime()`找到第`s`个质数并返回它，返回值被赋给变量`p`。在第 20 行，第一个质数`p`的值显示在屏幕上。第 21-26 行包含的代码与第 15-20 行的代码类似。唯一的区别是，第 15-20 行的代码与第一个质数`p`相关，而第 21-26 行的代码与第二个质数`q`相关。第 27 行要求用户输入明文。用户输入的明文在第 28 行被读取，并赋给变量`msgOriginal`。第 30-31 行包含一个`for`循环，它将数组`msgOriginal`复制到数组`msgDecrypt`。这样做是为了方便函数`encryptMsg()`中的一些计算。然而，在函数`decryptMsg()`中，`msgDecrypt`的内容会被覆盖。

在第 32 行，计算了`n`的值。在第 33 行，计算了`t`的值。在第 34 行，调用了函数`computeKeys()`。在第 35-37 行，屏幕上显示了`e`和`d`的允许值。在第 38-39 行，屏幕上显示了示例公钥和示例私钥。在第 40 行，调用了函数`encryptMsg()`，它将明文转换为密文。在第 41 行，调用了函数`decryptMsg()`，它从密文中恢复出明文。

第 43-64 行包含函数`findPrime()`的定义。这个函数找到第`s`个质数，`s`作为输入参数传递给它。第一个质数是 2，第二个质数是 3，第三个质数是 5，依此类推。这个函数从整数 2 开始（见第 46 行，变量`f`用于此整数），然后检查每个后续整数是否为质数。如果该整数是质数并且其序号是`s`，则返回它（见第 58 行）。

第 65-74 行包含函数`prime()`的定义。`Long integer`变量`pr`作为输入参数传递给这个函数。这个函数检查`pr`是否为质数；如果`pr`是质数，则返回 1（见第 73 行），否则返回 0（见第 71 行）。

第 75-94 行包含函数`computeKeys()`的定义。第 95-103 行包含函数`cd()`的定义。这两个函数一起使用`RSA 密码`方法中的标准公式来计算`d`和`e`的允许值。

第 104-126 行包含函数`encryptMsg()`的定义。这个函数将明文转换为密文。在这个函数中，使用`RSA 密码`方法中的标准公式将明文转换为密文。密文存储在变量`msgEncrypt`中。加密后的消息在第 123-125 行显示在屏幕上。

第 127-147 行包含函数`decryptMsg()`的定义。这个函数使用`RSA 密码`方法中的标准公式从密文中恢复出明文。恢复出的明文（即解密后的消息）存储在变量`msgDecrypt`中。解密后的消息在第 143-145 行显示在屏幕上。



