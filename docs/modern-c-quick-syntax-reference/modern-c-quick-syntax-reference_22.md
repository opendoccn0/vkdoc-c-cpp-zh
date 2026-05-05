# 22. 字符串与数字

标准 C 库包含几个用于在字符串和数字之间进行转换的函数。



## 字符串转换

一个内置的转换函数是 `atoi`，它可以将字符串转换为整数类型。下面的示例通过将所有命令行字符串参数转换为数字并相加，说明了该函数的用法。

```
#include  /* printf */
#include  /* atoi */
int main(int argc, char* argv[]) {
int i, sum=0;
for(i=0; i < argc; i++) {
sum += atoi(argv[i]);
}
printf("Sum is: %d\n", sum);
}
```

向 `atoi` 传递非数字参数通常会求值为零；然而，C 标准并未定义此行为，因此并非在所有实现中都能保证。此外，该函数无法区分转换失败和数字零。以下是使用正确和错误参数运行程序时的示例输出。

```
gcc myapp.c -o myapp.exe
./myapp.exe 2 3
Sum is 5
./myapp.exe Hello 0
Sum is 0
```

由于 `atoi` 不提供任何错误处理能力，因此不鼓励使用此函数。更推荐的做法是使用更安全的 `strtol` 函数来转换字符串。如下面的代码所示，该函数会尽可能多地读取字符以形成一个有效的整数值。如果无法形成有效的整数，则保证返回零。

```
#include  /* printf */
#include  /* strtol */
int main(void) {
char str[] = "-123test";
char *end;
long r;
r = strtol(str, &end, 10);
printf("Number part %ld\n", r); /* -123 */
printf("String part %s\n", end); /* "test" */
}
```

除了要转换的字符串外，`strtol` 函数还接受两个参数：一个字符指针和一个整数。字符指针将指向字符串中最后一个被解析的字符，因此如果整个字符串转换成功，它将指向字符串末尾的空字符。整数参数是预期的整数进制（介于 2 和 36 之间），因此对于十六进制数，应将其设置为 16 而不是 10，如下一个示例所示。请注意，该函数会跳过字符串开头的任何空白字符，并在遇到非数字字符时停止。

```
#include  /* printf */
#include  /* strtol */
int main(void) {
char str[] = "5 F";
char *end;
long r1, r2;
r1 = strtol(str,&end,10); /* 5 */
r2 = strtol(end,&end,16); /* 15 */
if (*end == '\0') { /* 整个字符串被解析 */
printf("%ld+%ld is %ld",r1,r2,r1+r2); /* 5+15 is 20 */
}
}
```

回想一下，某些 C 库函数会更改 `errno` 变量以指示特定错误。对于 `strtol` 函数，`errno` 变量用于指示溢出，当数字太大或太小而无法放入 long 数据类型时会发生溢出。当发生这种情况时，`errno` 会被设置为 `ERANGE`，这是在 `errno.h` 中定义的宏，用于表示范围错误。在下一个示例中，当尝试转换一个大于 long 类型所能容纳的最大值的数字时，会发生溢出。此时，long 类型将被赋值为它能容纳的最大值，`LONG_MAX` 宏提供了该值的快捷方式。

```
#include  /* printf */
#include  /* strtol */
#include  /* errno */
int main(void) {
const char* str = "9223372036854775808"; /* LONG_MAX+1 */
char *end;
long res;
errno = 0;
res = strtol(str,&end,10); /* LONG_MAX */
if (errno == ERANGE) {
printf("Overflow"); /* "Overflow" */
}
}
```

## 数字转换

当使用数字作为参数调用 `printf` 时，会发生字符串转换。标准库提供了一个名为 `snprintf` 的 `printf` 变体，可用于存储结果字符串而不是打印它，如下面的代码所示。

```
int main(void) {
int num = 123;
char buffer[4];
snprintf(buffer, sizeof(buffer), "%d", num);
}
```

除了提供给 `printf` 的典型参数外，`snprintf` 函数在开头还接受两个参数：输出缓冲区和它将存储在缓冲区中的最大字符数（包括空字符）。

### 索引

### A

聚合初始化 算术运算符 数组 声明和分配 多维数组 和 `sizeof` 运算符 赋值运算符 `atoi` 函数

### B

位域 位运算符 `break` 和 `continue` 语句

### C

`calloc` 函数 `char` 类型变量 命令行参数 比较运算符 编译和运行 注释 控制台编译 Visual Studio 编译 条件语句 `if` 语句 `switch` 语句 常量 指南 参数 指针 变量

### D

声明符列表 解引用运算符 解引用指针 `do-while` 循环

### E

`enum` 颜色 常量值 转换 作用域 `switch` 语句 变量 转义字符 精确宽度整数类型 显式转换

### F

浮点字面量后缀 浮点类型变量 `for` 循环 `free` 函数 函数 调用 定义 前向声明 内联 参数 按地址传递 按值传递 按值/地址返回 `return` 语句 可变参数列表 `void` 参数

### G

GNU 编译器套件 (GCC) `goto` 语句

### H

头文件 函数原型 包含守卫 接口与实现 共享全局变量 Hello World 集成开发环境 (IDE) IntelliSense `printf` 函数 项目 `return` 语句 源文件

### I, J, K

`if` 语句 隐式转换 类型 递增和递减运算符 中缀运算符 输入处理 错误 文件 键盘 整数类型变量 集成开发环境 (IDE) IntelliSense

### L

逻辑运算符 循环 `break` 和 `continue` `do-while` `for` `goto` 语句 `while`

### M

宏 `malloc` 函数 内存管理 `calloc` 函数 描述 `free` 函数 `malloc` 函数 `realloc` 函数 `void` 指针 多维数组

### N

空指针 数字转换

### O

运算符优先级

### P, Q

指针 取地址运算符 数据类型 解引用 空指针 指向指针的指针 预处理器 ANSI C 兼容编译器 条件编译 `define` 宏 (`#define`) 描述 错误和警告 文件 `include` (`#include`) `if` 宏已定义 (`#ifdef`) `line` 宏 宏函数 `pragma` 取消定义宏 (`#undef`) `printf` 函数

### R

`realloc` 函数

### S

一维数组 静态分配 存储类别 `auto` `extern` `register` `static` `volatile` 字符串 字符数组 转换 转义字符 函数 空字符 `strcat` (字符串拼接) `strcpy` (字符串复制) `strlen` 函数 `strtol` 函数 结构体/结构 位域 成员访问 对象 指针 用户定义类型 `switch` 语句

### T

三元运算符 类型转换 显式 隐式 `typedef`

### U

联合体 匿名结构体

### V

变量 赋值 `bool` 类型 `char` 类型 数据类型 声明 浮点类型 全局 整数大小 整数类型 字面量后缀 局部 `printf` 函数 有符号和无符号 `void` 指针 `volatile` 修饰符

### W, X, Y, Z

`while` 循环
