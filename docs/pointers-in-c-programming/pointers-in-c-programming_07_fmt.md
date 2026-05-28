# 7. 字符串

字符串本质上不过是指向字符序列的指针，并且我们要求该序列以零字符 `'\0'` 结尾。语言对字符串类型的支持甚至比数组还要少。你可以使用语法创建字面量字符串，但除此之外，字符串与任何其他指向 `char` 的指针并无区别。字符串以零结尾是一种约定，是处理字符串的函数所期望的，但语言并未以任何形式强制要求这一点。

使用字符串时，你可以用双引号定义一个不可变字符串（之所以不可变，是因为如果你试图修改其中的字符，其行为是未定义的）。这样的字符串是程序可执行文件中的常量，通常存储在只读内存中。即使并非如此，你也不应该通过修改它来引发未定义行为——绝不应轻易踏入未定义行为的领域。

然而，一旦你定义了这样一个字符串，你所拥有的仅仅是一个指向 `char` 的指针（尽管如果用双引号定义，为了安全起见，你应该使用 `char const`）。你可以将字符串视为任何其他指针，并且任何指向以 `'\0'` 结尾的 `char` 序列的 `char` 指针都可以视为字符串。两者之间绝对没有区别。

```c
#include
#include
#include
int main(void)
{
char const *string = "hello, world!\n";
char const *cp = string;
int n = strlen(string);
for (int i = 0; i < n; i++) {
assert(string[i] == cp[i]);
assert(string + i == cp + i);
assert(*(string + i) == *(cp + i));
}
return 0;
}
```

在这里包含 `<string.h>` 为我们提供了 `strlen()` 函数。它并不包含“字符串类型”或类似的东西。

## 字符串作为字节序列

C 语言表示字符串的方式是：一个指向 `char` 缓冲区的指针，该缓冲区以零字符 `'\0'` 结尾。^(⁵) 如果你创建字符串 `"hello, world\n"` 并将其赋值给指针 `string`，你会得到一块内存，其中依次包含字符串的各个字节，而 `string` 将指向第一个字节；参见图 7-1。C 语言不存储字符串大小的任何信息，但你总是可以通过搜索零字节来找到字符串的结尾。C 标准库已经为此提供了一个函数 `strlen()`，但我们或许可以通过自己实现来学到一些东西。

![../images/500158_1_En_7_Chapter/500158_1_En_7_Fig1_HTML.png](img/500158_1_En_7_Fig1_HTML.png)
图 7-1 “hello, world\n”的内存布局

计算字符串长度的一种直接方法是使用索引遍历字符串，直到该索引处的值为零。此时字符串的长度就是我们到达的索引值。

```c
int strlen_index(char const *s)
{
int i = 0;
while (s[i])
i++;
return i;
}
```

在 `while` 循环中，我们利用了任何非零 `char` 被视为真，而只有零 `char` 被视为假这一特性。

另一种方法是使用指针遍历字符串——这实际上与索引方法相同，只是我们不需要在每次迭代中计算偏移量 `+i`。当遇到零字符时，我们指向字符串的结尾。字符串的长度就是两个指针之间的字节数，我们可以通过将结尾指针减去起始指针来得到这个值。

```c
int strlen_pointer(char const *s)
{
char const *x = s;
while (*x)
x++;
return x - s;
}
```

从一个指针中减去另一个指针是指针运算的一种情况，正如我们在第 5 章中讨论的那样。当你减去指针时，你是在询问它们之间的距离，以底层对象大小的步长为单位。在 `strlen_pointer()` 中，`x` 指向比 `s` 高一些字节的位置——即我们迭代过的非零字符的数量，而 `x - s` 给出了这个数量；参见图 7-2。

我们这两个函数以及标准库的 `strlen()` 都返回到空字节为止的字节数，但不包括空字节本身。一个字符串占用的空间总是至少比其长度多一个字节，以便用 `'\0'` 字节结尾。在 C 语言中，忘记预留这一个额外字节是一个常见错误。现在你知道为什么必须这样做了。

![../images/500158_1_En_7_Chapter/500158_1_En_7_Fig2_HTML.png](img/500158_1_En_7_Fig2_HTML.png)
图 7-2 通过指针运算计算字符串长度

让我们再看另一个字符串操作：复制字符串。标准库有 `strcpy()`，但我们可以自己编写一个。该函数与 `strcpy()` 类似，接受两个参数：一个用于存放复制后字符串的缓冲区，以及一个指向要复制的源字符串的指针。我将第一个参数称为缓冲区，而不是字符串，尽管它们都是 `char` 指针，因为我们不知道第一个参数是否是一个字符串。只有当它指向一个以零字符 `'\0'` 结尾的字节序列时，它才是一个字符串。与第二个参数不同，函数的第一个参数并不要求这一点。通常，如果某个 `char *` 指针不要求以零结尾，并且我们打算向其中写入数据，我会称其为缓冲区；而当我们假定它以零结尾时，则称其为字符串。缓冲区必须足够大，以容纳被复制的字符串及其终止字节。这意味着它必须有足够的空间来存放字符串加上零字节。当我们使用 `strlen()` 或我们自己的变体来获取字符串长度时，我们不包括终止字符，但如果我们要将字符串存储到缓冲区中，我们必须包含它，以便最终将缓冲区转换为字符串。因此，输入必须如图 7-3 中的顶行所示。

![../images/500158_1_En_7_Chapter/500158_1_En_7_Fig3_HTML.png](img/500158_1_En_7_Fig3_HTML.png)
图 7-3 复制字符串

标准库中的 `strcpy()` 返回一个字符串——即目标（第一个参数）缓冲区。我从未遇到过这个返回值有用的情况，但经常遇到想知道复制结束位置（即插入终止零字节的位置）的情况。例如，如果我想拼接字符串，就需要从上次复制结束的位置继续复制。因此，我建议我们的复制函数返回指向该位置的指针，而不是第一个参数。

我们可以用这种方法复制字符串。将指针分别指向输入和输出的起始位置，并分别命名为 `x` 和 `y`。只要 `x` 指向非零字节，我们就还有输入内容，这可以通过测试 `*x` 是否为真来判断。当我们写 `*x` 时，得到的是 `x` 指向的内容，当且仅当该内容为零字节时，结果为假。然后，在循环中，我们让 `x` 和 `y` 沿着 `char` 序列移动。`x` 指针沿着输入移动，`y` 指针沿着输出缓冲区移动。每一步，我们将 `x` 指向的内容 `*x` 复制到 `y` 指向的位置 `*y`。当 `*x` 为零字节时，我们终止循环，但此时尚未将最后一个字节复制到输出缓冲区，因此我们将其作为函数的最后一步处理。参见图 7-3 的下半部分。

```c
#include
#include
char *string_copy(char *output, char const *input)
{
char const *x = input;
char *y = output;
for ( ; *x ; x++, y++ )
*y = *x;
*y = '\0';
return y;
}
int main(void)
{
char const *string = "hello, world\n";
int n = strlen(string);
char buffer[n + 1];
string_copy(buffer, string);
printf("%s", buffer);
return 0;
}
```

我们在 `main()` 中声明的变量并不是一个字符串。它是一个数组，为我们提供了一串 `n + 1` 个 `char` 值。它可以作为 `char *` 指针使用，但并未以零字符 `'\0'` 结尾，因此它不是字符串。如果你在其中任何位置放置了零字符，它就变成了字符串；缓冲区的长度可以大于字符串终止的位置，但不能小于。

```c
char buffer[n + 1];
```

在这段代码中，我们计算了 `string` 的长度，并在分配缓冲区时加一。这是为了给字符串和终止 `char` 都留出空间。由于缓冲区长度依赖于运行时变量，因此它是一个变长数组，正如我们在第 5 章所见，你的编译器可能不支持这种用法。如果编译器对上述代码报错，请将定义替换为：

```c
char buffer[14];
```

字符串 `"hello, world\n"` 的长度为 13，因此加上 `'\0'` 后长度为 14。

另一种更简洁的实现复制的方法是直接使用输入和输出指针。在函数内部，它们只是普通的参数。我们不会像从调用方角度修改函数其他参数那样，去修改作为函数参数的指针。在这段代码中，你不会因为改变了 `f()` 中的 `x` 就期望 `main()` 中的变量 `x` 发生变化。同样，你也不应该期望在函数内部修改指针后，指针本身会改变。

```
void f(int x)
{
x += 1;
}
int main(void)
{
int x = 2;
f(x);
// x 仍然是 2
return 0;
}
```

因此，我们可以让`output`和`input`沿着缓冲区/字符串移动，并以此方式复制字节。在下面的`while`循环中，我们在同一条语句中递增指针并复制字节。当你写`*input++`时，首先读取该地址处的字节以获取其值，然后将指针向前移动一步。同样，当你在赋值左侧写`*output++`时，在移动指针之前，先将字节赋值给当前地址。这段代码在短短几行内完成了大量操作，对于新手来说可能难以阅读，但这是一种非常符合 C 语言风格的写法。稍加经验后，阅读和编写这样的代码就会变得得心应手：

```c
char *string_copy(char *output, char const *input)
{
    while (*input) {
        *output++ = *input++;
    }
    *output = '\0';
    return output;
}
```

我们仍然需要单独用一条语句在输出末尾赋值零字节，但稍作改动就可以避免这一点。如果我们先执行复制，再测试零字节，那么在退出循环时就已经处理了它。这样的解决方案如下所示：

```c
char *string_copy(char *output, char const *input)
{
    while ( (*output = *input) ) {
        output++; input++;
    }
    return output;
}
```

在`while`循环的测试条件中，我们执行了一次赋值。如果你查看赋值语句的值，它就是你赋值的对象，在本例中就是复制的字节。因此，赋值结果为真，直到我们复制了零字节，此时结果变为假。这正是我们想要的。`while`循环体仅递增指针。

你也可以使用`do-while`结构来实现相同的功能：

```c
char *string_copy(char *output, char const *input)
{
    do {
        *output++ = *input;
    } while (*input++);
    return output;
}
```

在这里，我们总是在测试和递增输入之前进行赋值，因此我们会在终止循环之前赋值终止字符。

如果你想彻底放飞自我，可以将函数压缩成这样：

```c
char *string_copy(char *output, char const *input)
{
    while ( (*output++ = *input++) ) ;
    return output;
}
```

在这里，我们将两个版本前的“赋值并递增”方法与上一版本的“测试赋值”方法结合了起来。这是一种非常 C 风格的函数写法，你在实际代码中很可能会见到。不过对我来说，这有点过于紧凑了，但你的体验可能有所不同。

## 整数转字符串

在下一个示例中，我们将尝试反向遍历一个字符串。我们将编写一个函数，用于创建整数的字符串表示形式。思路是这样的：如果你有一个整数`n`，你可以通过`n % 10`得到最后一位数字，即除以十的余数。这并不奇怪，这正是最后一位数字的含义。然后你可以将`n`除以十取整，这样倒数第二位数字（即数字中的“十位”）就会移动到个位。现在你可以再次取余数来得到这个数字。你可以重复取余数和除法操作，直到遍历完`n`的所有数字，当剩余的数字为零时，操作就完成了。

示例请参见图 7-4。图中，我们从数字 314 开始，希望将其写入由`string`指向的字符串中。按照我们选择的策略，必须从最后一位数字开始处理，因此我们将一个指针指向字符串中该数字应放置的位置（在之后的位置放置一个零字节以终止字符串）。我们将零、负数和正数作为不同情况处理。该图仅描述了正数的情况，但其他情况将在后面讨论。对于正整数`n`，表示它所需的位数是 `⌊log₁₀ n⌋ + 1`。它也是 `⌈log₁₀ (n + 1)⌉`，并且对于`n = 0`也适用，但我们的算法不适用于零；我们需要显式处理零，因此我将坚持使用第一种计算方法。在 C 语言中，它表示为表达式 `(int)log10(n) + 1`。开始时，我们将指针`s`移动到`string`指针之后 `(int)log10(n) + 1 + 1` 的位置；在那里插入零字节，然后将其向左移动一位。接着开始算法。我们计算 `n % 10`，将其插入`*s`，将`n`除以 10，然后将`s`向左移动一步。重复此操作直到完成。

我们不希望直接将`n % 10`插入`*s`。那是一个整数，而`*s`是一个字符，数字的字符不太可能具有相同的整数值——据我所知，在任何编码中都不是这样。我们需要将数字转换为字符，但幸运的是，这非常简单。如果你有一个字符串`digits = "0123456789"`，那么你可以找到数字`'i'`和索引`digits[i]`，例如，`digits[0] == '0'`和`digits[5] == '5'`。

![../images/500158_1_En_7_Chapter/500158_1_En_7_Fig4_HTML.png](img/500158_1_En_7_Fig4_HTML.png)

图 7-4

将整数 314 转换为字符串

如果你使用的是 ASCII 字符编码（极有可能），那么数字的值满足：数字 `'1'` 的整数值为 `'0' + 1`，数字 `'2'` 的整数值为 `'0' + 2`，数字 `'3'` 的整数值为 `'0' + 3`，以此类推。因此你也可以这样获取数字：

```c
'0' + (n % 10);
```

但我个人觉得像这样的表达式：

```c
digits[n % 10];
```

更容易阅读。

我们可以这样实现：

```c
int no_digits(int n)
{
    assert(n > 0);
    return (int)log10(n) + 1;
}

void pos_int_to_string(int n, char *s)
{
    assert(n > 0);
    // 移动到最后一个位置并以零终止
    s += no_digits(n);
    *s-- = '\0';
    // 向后移动并插入数字
    char const *digits = "0123456789";
    while (n) {
        *s-- = digits[n % 10];
        n /= 10;
    }
}
```

然而，正如函数名`pos_int_to_string()`所暗示的，它只适用于正整数。对于零，我们永远不会进入`while`循环；对于负数，我们需要在字符串开头添加一个负号。

这很容易修复；我们只需处理三种不同情况：

```c
void int_to_string(int n, char *s)
{
    // 如果 n 为零，写入零并完成
    if (n == 0) {
        s[0] = '0'; s[1] = '\0';
        return;
    }
    // 如果为负数，在字符串开头写入负号
    // 并将问题转化为正数情况
    if (n < 0) {
        *s++ = '-'; n = -n;
    }
    pos_int_to_string(n, s);
}
```

然而，还有一个特殊情况，这与数字在计算机中的表示方式有关。除非你使用非常特殊的硬件，否则负数通常以所谓的“二进制补码”形式表示，在这种表示中，正数和负数的数量并不相等。负数多了一个，即你能表示的最小负数，如果`n`就是这个数，那么`-n`无法存储在`int`中。我们可以将其作为另一个特殊情况处理，或者直接注意到我们的算法同样适用于负数，并将`pos_int_to_string()`改为`neg_int_to_string()`。如果我们改变正数的符号，我们知道可以容纳`-n`的值。对于每个正数，我们都可以容纳相应的负数（以及一个额外的负数）。

不幸的是，这又带来了另一个问题。我们的麻烦会没完没了吗？如果`n`是负数，那么`no_digits()`无法工作。当然，我们不能简单地用`-n`调用`no_digits()`，因为那会让我们回到刚刚遇到的问题！

不过，计算位数并不难。在算法中，只要`n`不为零，我们就插入数字，因此我们可以用同样的方式计算位数，而不会比创建字符串花费更多时间。

```c
int no_digits(int n)
{
    int digits = 0;
    for ( ; n ; n /= 10)
        digits++;
    return digits;
}

void neg_int_to_string(int n, char *s)
{
    assert(n < 0);
    s += no_digits(n);
    *s-- = '\0';
    char const *digits = "0123456789";
    while (n) {
        *s-- = digits[-(n % 10)];
        n /= 10;
    }
}
```

现在，`int_to_string()`可以处理所有情况：

```
void int_to_string(int n, char *s)
{
if (n == 0) {
s[0] = '0'; s[1] = '\0';
return;
}
if (n < 0) {
*s++ = '-';
neg_int_to_string(n, s);
} else {
pos_int_to_string(n, s);
}
}
```

当然，如果我们不知道要构造的字符串长度，并且不想花时间计算它，我们可以直接按错误的顺序创建字符串。我们知道如何反转字符串，因为之前已经实现了数组的反转，字符串的行为方式相同：

```
void reverse_string(char *s)
{
if (*s == 0) return;
char *left = s;
char *right = s + strlen(s) - 1;
for ( ; left < right; left++, right--) {
char c = *left;
*left = *right;
*right = c;
}
}
void neg_int_to_string_rev(int n, char *s)
{
assert(n < 0);
// 需要记住起始位置以便反转
char *front = s;
char const *digits = "0123456789";
for ( ; n ; n /= 10) {
*s++ = digits[-(n % 10)];
}
// 反转字符串以获得正确顺序
*s = '\0';
reverse_string(front);
}
```

`reverse` 中的 `if (*s == 0)` 检查是为了避免空字符串。如果存在空字符串，我们会指向第一个地址左侧的位置，这是不允许的。测试起来既简单又快速，因此我们最好避免这个问题，尽管它极不可能成为问题，但确实存在。

由于我们已经有了指向十进制数字字符串开头和结尾的指针，我们不妨利用这一点，而不使用 `strlen()` 来获取要反转的字符串的结尾，因此你也可以这样写：

```
void reverse_string(char *left, char *right)
{
if (right <= left) return; // 避免 right 下溢
right--; // 移动到第一个包含的字符
for ( ; left < right; left++, right--) {
char c = *left;
*left = *right;
*right = c;
}
}
void neg_int_to_string_rev(int n, char *s)
{
assert(n < 0);
// 需要记住起始位置以便反转
char *front = s;
char const *digits = "0123456789";
for ( ; n ; n /= 10) {
*s++ = digits[-(n % 10)];
}
*s = '\0';
reverse_string(front, s);
}
```

现在让我们尝试另一种方法，同样不预先计算数字位数。如果我们不知道最终会得到多少位数字，那么在开始时我们就不知道最后一位数字应该放在哪里，但我们知道一位数字应该放在哪里——正好是字符串指针指向的位置。因此，我们可以处理大于 -10（且小于零；回想一下，我们现在处理的是负数）的整数。我们可以通过查询 `digits` 中索引为 `-(n % 10)` 的元素来获取所需的数字。整数 `n % 10` 在数值上小于最小的整数——毕竟它是一个一位整数，所以我们知道也可以表示对应的正整数 `-(n % 10)`，因此这里没有溢出的风险。但如果 n 小于或等于 -10，我们需要首先插入 `n / 10` 中的所有数字，然后才能插入最后一位。如果我们递归地实现该算法，并要求递归调用返回字符串中下一个数字应插入的位置，那么我们就可以递归地插入所有前面的数字，并在递归返回的位置插入 `-(n % 10)`。该解决方案的代码可能如下所示，其执行过程如图 7-5 所示：

![../images/500158_1_En_7_Chapter/500158_1_En_7_Fig5_HTML.png](img/500158_1_En_7_Fig5_HTML.png)

图 7-5

使用递归算法插入数字

```
char *neg_int_to_string(int n, char *s)
{
assert(n < 0);
char const *digits = "0123456789";
if (n <= -10) {
s = neg_int_to_string(n / 10, s);
}
*s = digits[-(n % 10)];
return s + 1;
}
```

在 `int_to_string()` 函数中，我们显式处理零，如果数字为负数则插入负号，将正数改为负数（当然不带负号），然后使用 `neg_int_to_string()` 函数获取各位数字。完成后，`int_to_string()` 函数会得到最后一位数字之后的位置，并通过在该位置放置 `'\0'` 来终止字符串：

```
#include 
#include 
char *neg_int_to_string(int n, char *s)
{
assert(n  0) n = -n;
s = neg_int_to_string(n, s);
*s = '\0';
}
int main(void)
{
int n = 11;
int digits = log10(n) + 1;
char buf[digits];
for (int i = -n; i < n; i++) {
int_to_string(i, buf);
printf("%d = '%s'\n", i, buf);
}
return 0;
}
```

如果你不希望递归返回下一个指针，也可以在调用中更新它；你只需要传递一个指向字符串指针的指针，以便能够修改它。

```
void neg_int_to_string(int n, char **s)
{
assert(n  0) n = -n;
neg_int_to_string(n, &s);
*s = '\0';
}
```

我们从相对简单的函数开始，它以逆序构建字符串，然后采用了另一种从左到右插入数字的方法。但我们并没有重复前两节中的示例。相反，我们看到了当算法从右向左工作时，如何递归地移动目标指针，但我们必须从左向右实现它。递归调用会沿着字符串移动指针，这样我们在需要时就能得到正确的位置。

这里没有任何操作是索引无法完成的。你需要向递归函数同时提供字符串和索引，并在遍历字符串时更新索引。除此之外，解决方案完全相同。不过，我个人认为指针解决方案更优雅，而且我们只需要一个函数参数来跟踪字符串以及我们应该插入数字的位置。

## 游程编码

在本节中，我们将编写一个游程编码程序。游程编码源于无损压缩，其核心思想很简单：如果你有一个包含大量连续相同数据的序列，那么你可以用一个数字来表示该序列的长度，然后再加上一个该数据对象的实例。对于字符串，字符串

```
"aaaabbbbbbbaabbbcbbccccc"
```

的游程编码为

```
"4a7b2a3b1c2b5c"
```

原始字符串以四个 a 开头，然后是七个 b，接着又是两个 a，以此类推。

使用游程编码压缩字符串并不总是最佳选择。如果没有超过一个重复的连续序列，你会在每个输入字符前添加一个数字，最终得到的字符串长度会是原始字符串的两倍。但这是压缩领域人员需要考虑的问题；我们关注的是指针，我们可以使用 `char` 指针来简单高效地实现游程编码算法。以下程序即可实现：

```
#include 
#include 
#include 
char const *skip(char const *x)
{
assert(*x != '\0');
char c = *x;
while (*x == c) x++;
return x;
}
void runlength_encode(char const * restrict input,
char * restrict output)
{
while (*input) {
char c = *input;
char const *next = skip(input);
int length = next - input;
output += sprintf(output, "%d%c", length, c);
input = next;
}
}
int main(void)
{
char const *x = "aaaabbbbbbbaabbbcbbccccc";
char buffer[2 * strlen(x) + 1];
runlength_encode(x, buffer);
printf("%s\n", buffer);
return 0;
}
```

函数 `skip()` 返回输入 `x` 之后的一个指针，指向第一个与 `*x`（或 `x[0]`）不同的字符。当 `x` 指向字符串的最后一个字符时（可通过 `x` 指向零字符 `char` 来识别），我们不能调用它。如果调用了，该函数将开始查看字符串之外的字节，运行时系统对此的反应无法预知。因此，我们使用 `assert()` 确保第一个字符不是 `'\0'`，然后移动 `x`，直到遇到第一个与之前不同的字符。如果输入是以零结尾的，我们总能找到一个，因此循环最终会结束，并返回新的位置。

如果在字符串 `x` 上调用 `skip()`，我们会得到一个指向 `x` 之后某个偏移量的指针。该偏移量就是 `x[0]` 在 `x` 开头重复的次数。因此，对于游程编码，重复次数为 `skip(x) - x`。两个指针之间的差值就是它们之间的字符数。

在 `runlength_encode()` 函数中，我们使用了两个指针，一个指向输入中下一个连续字符序列的起始位置，另一个指向输出中下一个编码应写入的位置。这两个指针*绝不能*指向重叠的缓冲区。你不能将字符串编码到自身中，因为编码后的长度可能超过原始字符串。如果你尝试将同一个字符串同时作为输入和输出调用该函数，可能会在需要输入之前就覆盖了它。我通过将指针限定为 `restrict` 来明确这一点，但编译器不会为你检查。如果你用重叠的缓冲区调用该函数，可能会遇到问题。

我们从 `*input` 获取下一个连续字符序列的字符，然后使用 `skip()` 来确定该序列的长度：

```c
char c = *input;
char const *next = skip(input);
int length = next - input;
```

我们将编码写入 `output`，这里使用了 `stdio.h` 中的 `sprintf()` 函数。该函数与 `printf()` 类似，但会将格式化文本写入缓冲区。这个缓冲区就是我们的 `output`——也就是我们希望编码存放的位置。`sprintf()` 返回的是不包含终止零字符的字符数（它确实会终止字符串，但返回值不包含该字符）。这正是我们需要的。我们希望将下一个编码段紧接在前一个之后，并且在写入整个编码之前不需要对输出进行零终止。不过，我们需要将 `output` 指针移动到已编码段之后，这里我们利用了 `sprintf()` 会返回写入缓冲区字符数的特性。如果将 `output` 增加这个数值，它就会指向刚刚写入字符的下一个位置。

```c
output += sprintf(output, "%d%c", length, c);
```

现在我们已经写入了 `input` 指向字符的重复编码，并将 `output` 移动到了可以写入下一个编码的位置，因此剩下的工作就是将 `input` 移动到下一个字符段。跳过字符后，`next` 就指向那里，所以循环的最后一步是：

```c
input = next;
```

一旦我们遍历完整个输入，输出必须进行零终止，但由于 `sprintf()` 已经完成了这一操作——它只是不返回额外字符的长度——所以我们可以直接返回。

如果这对你来说很简单，那么你已经掌握了字符指针如何实现字符串的诀窍。

## 查找单词

现在假设我们要遍历字符串中的所有单词。为简单起见，将单词定义为以字母开头且仅由字母组成的任何内容。C 标准库中的 `isalpha()` 函数（通过包含头文件 `<ctype.h>` 引入）用于检查字符是否为字母。我们可以定义以下两个函数：一个用于跳过单词（即字母序列），另一个用于从当前位置查找下一个单词（即搜索直到找到下一个字母）。

```c
char *skip_word(char *x)
{
    while (*x && isalpha(*x))
        x++;
    return x;
}
char *find_word(char *x)
{
    while (*x && !isalpha(*x))
        x++;
    return x;
}
```

我们希望遍历字符串中的所有单词，可以通过重复调用这两个函数来实现。

```c
#include <stdio.h>
#include <ctype.h>
char *skip_word(char *x)
{
    while (*x && isalpha(*x))
        x++;
    return x;
}
char *find_word(char *x)
{
    while (*x && !isalpha(*x))
        x++;
    return x;
}
int main(void)
{
    char const *words = "\tfoo! bar\n\tbaz qux\n";
    char *x = find_word((char *)words);
    while (*x) {
        printf("Current position: '%s'\n", x);
        x = find_word(skip_word(x));
    }
    return 0;
}
```

我将 `words` 定义为 `char const *`，但函数使用的是 `char *`。我这样做并非仅仅为了迷惑读者。我希望函数能使用 `char *`，因为用户可能想要修改他们搜索单词的字符串。如果函数返回 `char const *`，用户每次调用时都需要进行类型转换。如果我们返回 `char *` 但接受 `char const *` 作为输入，那么我们就需要转换返回类型，并且会违背我们承诺不修改输入的约定。这就是为什么我不希望这两个搜索函数处理常量字符串。那么为什么我要将 `word` 定义为常量呢？其实并非必须如此；我可以将其定义为 `char *`。C 语言允许我这样做，但这并不安全，这也是我现在要强调的第二点。

如果你修改了字面量字符串（即通过在双引号中放入字符串在程序内部定义的字符串），任何事情都可能发生。出于历史原因，C 标准允许将它们赋值给非常量的 `char` 指针，但你始终应将它们视为常量。你的字面量字符串会被编译到程序中，大多数操作系统不允许你在运行时修改程序所在的内存区域。你可以通过运行以下程序来检查操作系统在修改字面量字符串时的反应：

```c
#include <stdio.h>
int main(void)
{
    char *string = "foo";
    string[1] = 'O'; // 将 foo 改为 fOo？
    printf("成功！字符串现在是'%s'\n", string);
    return 0;
}
```

不过，即使你侥幸成功，也不应依赖可变的字面量字符串。在其他平台上，尝试修改它们很可能会导致程序崩溃。

字面量字符串是连续字节并以零终止，与其他字符串一样，但你始终应将它们视为 `const`。至于其他 `const` 类型，修改它们需自担风险。不幸的是，C 语言在类型检查时将它们视为非 `const`，但事实就是如此。不能因为 C 语言这样做，你就应该效仿。请将它们声明为 `const`。如果你需要修改程序中定义的字符串，那么必须先进行复制。

不必担心定义为 `char` 数组并复制进去的字符串。我们之前用 `string_copy()` 示例所做的操作始终是安全的。你只需要担心字面量字符串，而且仅仅是因为类型检查器不会强制它们为常量。如果你始终将它们声明为 `char const *`——并且在不该转换时不进行转换——那么你就是安全的。是的，我知道我们在前面的程序中转换了字符串，以便遍历单词，但在这种特定情况下是可以的；我们没有修改字符串，这才是关键。只要小心谨慎，有时你可以欺骗类型检查器。

我们有一个不错的程序，用于遍历字符串中的单词，但我认为可以稍作改进。当需要遍历某些内容时，我更喜欢使用*迭代器设计模式*。这种模式建议，我们应该有一种迭代的表示形式，可以将其作为对象来获取元素。通常，这意味着我们需要设置对象、初始化迭代器，要有一种请求下一个元素的方法，还要有一种识别是否已遍历所有元素的方法。在某些情况下，我们还需要在完成迭代后释放迭代器对象持有的资源。对于这个小型示例，我们不需要完整的模式，但我至少希望包含设置迭代器和请求下一个单词的部分。调用 `find_word(skip_word(x))` 来获取下一个单词，并不能明确表明我们是在请求序列中的下一个单词——我们需要先理解这两个函数的作用才能明白这一点。而检查 `*x` 来判断是否还有更多单词，也不是一个明确的迭代终止测试。

我更喜欢这样的写法：

```c
for (char *iter = first_word((char *)words);
     iter != WORD_ITER_END;
     iter = next_word(iter)) {
    printf("Current position: '%s'\n", iter);
}
```

这就是迭代器设计模式在 C++ 标准库中的实现方式，并且它与 C 语言也很契合——并非完全契合，因为我们没有析构函数来帮助释放资源，但这种情况足够常见，值得从 C++ 中借鉴思路。如果我们实现一个返回第一个单词的函数 `first_word()`，以及一个后续提供 `next_word()` 的函数，我们就可以获取单词。使用 `for` 循环时，我们通常在到达最后一个元素之后终止，因此如果我们能让迭代器返回一个表示此状态的对象（此处为 `WORD_ITER_END`），我们就知道何时终止循环。我们并不总能通过这种方式实现——在 C 语言中无法重载比较操作，但我们通常能得到*某种*可用的东西。

迭代器将是一个 `char *` 指针，当它为 NULL 指针时终止。我们可以将 `char *` 与 NULL 进行比较，由于有效的单词永远不会是 NULL 指针，因此不会与真实单词混淆。如果迭代器不是 NULL，它应该指向下一个单词。要实现该设计模式，我们只需在初始化迭代器时找到第一个单词：

```c
// 使用 NULL 指针代替指向零终止符的指针
#define NULLIFY(x) ((*x) ? (x) : 0)
#define WORD_ITER_END 0
char *first_word(char *x)
{
return NULLIFY(find_word(x));
}
```

当请求下一个单词时，我们跳过当前单词并找到下一个——与之前版本中的显式操作相同。

```c
char *next_word(char *x)
{
return NULLIFY(find_word(skip_word(x)));
}
```

宏 `NULLIFY()` 将指向零字符的指针转换为 NULL 指针，这样我们就能识别出何时越过了最后一个单词。

你是否认为值得为这样一个微型程序添加设计模式，主要取决于个人品味。如果这段代码只需要完成这些功能，我可能不会这么做。但我认为你会同意，只需添加少量额外代码，就能在代码中明确表明我们从第一个单词开始，并持续获取下一个单词直到结束。我不认为 `find_word(skip_word(x))` 有那么直观；至少我认为六个月后调试代码时，它不会那么一目了然。

使用迭代器的完整程序现在如下所示：

```c
#include 
#include 
char *skip_word(char *x)
{
while (*x && isalpha(*x))
x++;
return x;
}
char *find_word(char *x)
{
while (*x && !isalpha(*x))
x++;
return x;
}
// 使用 NULL 指针代替
// 指向零终止符的指针
#define NULLIFY(x) ((*x) ? x : 0)
#define WORD_ITER_END 0
char *first_word(char *x)
{
return NULLIFY(find_word(x));
}
char *next_word(char *x)
{
return NULLIFY(find_word(skip_word(x)));
}
int main(void)
{
char const *words = "\tfoo! bar\n\tbaz qux\n";
for (char *iter = first_word((char *)words);
iter != WORD_ITER_END;
iter = next_word(iter)) {
printf("Current position: '%s'\n", iter);
}
return 0;
}
```

偏离主要话题（指针），我们可以在这里稍微扩展一下迭代器模式。我们的单词迭代器通过两个函数工作：一个用于查找单词开头，另一个用于查找单词结尾。迭代器接口是一个“first”函数和一个“next”函数。如果我们已经有了 `find` 和 `skip` 函数，编写迭代器函数就很简单了。如果我们想遍历字符串中的整数，可以这样实现：

```c
char *find_integer(char *x)
{
while (*x && !isnumber(*x))
x++;
return x;
}
char *skip_integer(char *x)
{
while (*x && isnumber(*x))
x++;
return x;
}
char *first_integer(char *x)
{
return NULLIFY(find_integer(x));
}
char *next_integer(char *x)
{
return NULLIFY(find_integer(skip_integer(x)));
}
#define INTEGER_ITER_END 0
```

`isnumber()` 函数（同样来自 `<ctype.h>`）检查一个字符是否为数字（以及根据本地配置应解释为数字的其他字符）。这两个迭代器之间的唯一区别是函数名称以及用于识别字符类别的函数，因此我们可以使用模板生成代码。如果我们已经有了 `find` 和 `skip` 函数，可以使用这个宏：

```c
#define GEN_FIND_SKIP_ITER(name, find, skip)    \
char *first_##name(char *x)                     \
{                                               \
return NULLIFY((find)(x));                    \
}                                               \
char *next_##name(char *x)                      \
{                                               \
return NULLIFY((find)((skip)(x)));            \
}
```

然后你可以这样生成单词迭代器：

```c
GEN_FIND_SKIP_ITER(word, find_word, skip_word)
```

我们同样可以轻松创建 `find` 和 `skip` 函数：

```c
#define GEN_FIND_SKIP(name, type)      \
char *skip_##name(char *x)             \
{                                      \
while (*x && (type)(*x))             \
x++;                               \
return x;                            \
}                                      \
char *find_##name(char *x)             \
{                                      \
while (*x && !(type)(*x))            \
x++;                               \
return x;                            \
}                                      \
```

我们可以这样生成整数 `find` 和 `skip` 函数：

```c
GEN_FIND_SKIP(integer, isnumber)
```

通过以下宏可以一次性获得所有函数：

```c
#define GEN_ITER(name, type)                         \
GEN_FIND_SKIP(name, type)                            \
GEN_FIND_SKIP_ITER(name, find_##name, skip_##name)
```

同时拥有 `GEN_ITER()` 和 `GEN_FIND_SKIP_ITER()` 是有意义的，因为我们可能拥有比通过 `GEN_FIND_SKIP()` 生成的更复杂的 `find` 和 `skip` 函数。尽管如此，使用 `GEN_ITER()` 宏，我们可以轻松地为各种类型创建迭代器。例如，如果我们想要一个遍历单词（由 `isalpha()` 识别）的迭代器，可以这样写：

```c
GEN_ITER(word, isalpha)
```

如果我们想要一个整数迭代器，可以这样写：

```c
GEN_ITER(integer, isnumber)
```

在前面的单词迭代器中，我们使用 `WORD_ITER_END` 来指示何时到达末尾。通常，我们需要一个依赖于迭代对象的指示器，但由于我们的迭代器代码在没有更多元素时总会返回一个 NULL 指针，因此我们只需检查它即可。这种解决方案没有任何问题。因此，使用相同的设计模式代码，遍历单词和数字可以快速完成。

# 生成单词迭代器的宏
```c
#include <stdio.h>
#include <ctype.h>

// 使用 NULL 指针代替指向零终止符的指针
#define NULLIFY(x) ((*x) ? x : 0)

#define GEN_FIND_SKIP_ITER(name, find, skip)          \
char *first_##name(char *x)                           \
{                                                     \
    return NULLIFY((find)(x));                        \
}                                                     \
char *next_##name(char *x)                            \
{                                                     \
    return NULLIFY((find)((skip)(x)));                \
}

#define GEN_FIND_SKIP(name, type)                     \
char *skip_##name(char *x)                            \
{                                                     \
    while (*x && (type)(*x))                          \
        x++;                                          \
    return x;                                         \
}                                                     \
char *find_##name(char *x)                            \
{                                                     \
    while (*x && !(type)(*x))                         \
        x++;                                          \
    return x;                                         \
}

#define GEN_ITER(name, type)                          \
    GEN_FIND_SKIP(name, type)                         \
    GEN_FIND_SKIP_ITER(name, find_##name, skip_##name)

GEN_ITER(word, isalpha)
GEN_ITER(integer, isdigit)

int main(void)
{
    char const *x = "\tfoo! 1231 bar\n\tbaz qux12\n";

    for (char *iter = first_word((char *)x);
         iter ;
         iter = next_word(iter)) {
        printf("Current position: '%s'\n", iter);
    }

    for (char *iter = first_integer((char *)x);
         iter;
         iter = next_integer(iter)) {
        printf("Current position: '%s'\n", iter);
    }

    return 0;
}
```

## 压缩单词

我们可以采用另一种方法来获取字符串中的单词，即不逐个提取它们，而是重写字符串，使单词之间用单个空格分隔。这并没有为我们提供更简单的迭代方式，但它给了我们一个进一步探索字符串和指针的借口。

因此，目标是将诸如
```c
"\tfoo! bar\n\tbaz qux\n";
```
这样的字符串转换为
```c
"foo bar baz qux"
```

如果我们有一个指向输入的指针 `from`，以及一个指向输出目标的指针 `to`，那么我们可以复制单词，跳过其他所有内容，如下所示：
```c
void copy_words(char *from, char *to)
{
    from = find_word(from);
    while (*from) {
        copy_word(&from, &to);
        from = find_word(from);
        if (*from) *to++ = ' ';
    }
    *to = '\0';
}
```
其中 `find_word()` 是上一节中的函数，而 `copy_word()` 将在下面解释。思路是这样的：我们将 `from` 移动到第一个单词的开头。然后，只要还有更多输入，即 `from` 不指向零字节，我们就将下一个单词复制到 `to` 中，然后将 `from` 前进到下一个单词。如果还有更多单词，`from` 将指向一个字母——如果 `find_word()` 没有找到字母，它返回的字符串将指向零字节（如果你想知道原因，请查看前面函数的源代码）。在这种情况下，我们需要在输出中添加一个空格。当我们执行 `*to++ =` 时，我们在 `to` 指向的位置放置一个空格，然后将其前进，这样我们插入到输出中的下一个字符就会位于空格之后。当我们耗尽输入时，即 `*from` 为零，我们也必须终止输出字符串，方法是在 `to` 当前指向的位置放置一个零。

`copy_word()` 函数应该将一个完整的单词从 `from` 移动到 `to`。我们可以这样实现它：
```c
void copy_word(char **from, char **to)
{
    while (isalpha(**from)) {
        *(*to)++ = *(*from)++;
    }
}
```
这个函数很短，但可能需要一些解读。输入指针是指向字符串的指针，因此是指向 `char` 的指针的指针。使用指向 `char` 的指针似乎更自然，但我们想要同时前进两个字符串指针，使它们指向我们复制的单词之后的位置；如果我们使用 `char *` 参数，我们只能前进局部变量，而无法前进调用函数时使用的指针。为了在 `copy_words()` 中前进 `from` 和 `to` 指针，我们需要将它们的地址传递给 `copy_word()`，这正是我们所做的。我们调用函数的方式是 `copy_word(&from, &to)`，它会将两个指针都前进到下一个单词之后。

由于 `from` 是指向我们扫描的字符串的指针，我们必须解引用一次才能得到字符串，然后再解引用一次才能得到它指向的字符，因此 `**from` 才是我们需要查看以确定是否为字母的字符；因此，我们写 `isalpha(**from)`。

当我们复制一个字符时，我们使用 `*(*to)++ = *(*from)++`。我们解引用两个参数 `*to` 和 `*from` 以获取它们指向的字符串，然后再次解引用以获取它们指向的字符 `*(*to)` 和 `*(*from)`。我们将 `*(*from)` 处的字符复制到 `*(*to)`，然后使用后缀 `++` 运算符递增指针 `(*to)` 和 `(*from)`。

我发誓我这样写代码并不是为了混淆它。你可以将操作拆分为更多步骤，如下所示：
```c
void copy_word(char **from, char **to)
{
    char *x = *from, *y = *to;
    while (isalpha(*x)) {
        *y = *x; x++; y++;
    }
    *from = x; *to = y;
}
```
但它究竟有多大帮助，尚无定论。每条语句执行一个操作：要么检查字符，要么赋值，要么递增指针。但需要跟踪的步骤和变量也更多了。对于经验丰富的 C 语言程序员来说，第一个版本更容易阅读。虽然许多操作被压缩在寥寥数行中，但它们都是该语言的惯用写法。你会习惯看到像 `*p++` 这样的表达式，并理解这是在解引用指针，然后将其移动到下一个位置。不过要小心：`*p++` 是先解引用再递增指针，而 `(*p)++` 则是递增指针所指向的对象。递增操作 `p++` 的优先级低于解引用，因此隐式的括号是 `*(p++)`。即使你更喜欢编写像第二个函数那样的代码，其他人也可能会写出类似第一个函数的代码。习惯这种表示法是值得的。当然，不要过度使用，但解引用指针前后进行递增或递减操作，是你经常会遇到的情况。

# 字符串操作与内存安全

回到复制单词的问题。`copy_words()` 函数实现了我们的需求。给它一个字符串来读取单词，再给它一个缓冲区来存放结果，你就能得到一个以空格分隔的单词字符串。但关键在于：如果输入的字符串允许修改，你就不需要两个字符串。输入和输出字符串可以是同一个。当我们随输入一起扫描时，指针永远不会落后于输出指针。在一段时间内，两个指针可能指向字符串中的同一位置，但如果它们不指向同一位置，那么 `from` 会在 `to` 之前。因此，如果我们从字符串自身复制，当我们移除非字母字符并复制单词时，我们会将字节向开头移动。我们可以编写一个利用此思路的函数：

```c
void compact_words(char *s)
{
copy_words(s, s);
}
```

如果你用一个字符串调用它，你会将字符串本身转换为以空格分隔的单词版本，并且不需要使用任何额外的内存。

你可以用这个程序来测试：

```c
int main(void)
{
// 我们要修改用于分词的字符串，因此
// 不能使用字符串字面量。那些是不可变的。
// 这里初始化一个可变的缓冲区。当缓冲区初始化时，
// 字符串（包括零终止符）会被复制到缓冲区中。
char string[] = "\tfoo! bar\n\tbaz qux\n";
compact_words(string);
printf("'%s'\n", string);
return 0;
}
```

当我们调用 `compact_words()` 时，字符串被修改了，所以我使用了栈分配的缓冲区，而不是字符串字面量。

当我们有一种算法，它能给出输入的简化表示，但将其放在与输入相同的内存位置时，我们称之为压缩输入，这就是本节名称的由来。我们在第 6 章埃拉托斯特尼筛法的一个示例中也做了同样的事情。

## 缓冲区溢出错误

缓冲区溢出是软件错误和安全漏洞的主要原因之一，而你的编译器在警告或错误方面帮不了你太多。缓冲区溢出是一类常见的错误，其中数组的越界错误是其子类。当你访问数组内存范围之外的数据时，就会发生越界错误。如果你定义：

```c
int array[3];
```

那么你可以在数组中查找的合法位置是 `array[0]`、`array[1]` 和 `array[2]`，你不应该尝试访问索引 0 之前的条目 `array[-1]`，或索引 2 之后的条目 `array[3]`。

这看起来显而易见，也确实如此，但当索引不那么清晰时，这种情况却经常发生，例如：

```c
char buf[n];
buf[n] = '\0';
```

这里，意图是定义一个字符缓冲区并为其添加零终止符。乍一看似乎正确，但仔细检查就会发现，缓冲区的长度为 `n`，因此你可以从 `0` 索引到 `n-1`，但不能索引 `buf[n]`。同样的错误也发生在这里，可能更不明显：

```c
char const *s = "foobar";
char buf[strlen(s)];
strcpy(buf, s);
```

我们创建了一个缓冲区并将 `s` 复制进去。但我们忘记了 `strlen()` 返回的是字符串的长度，不包括终止零字节。缓冲区的大小应为 `strlen(s) + 1` 才能为零留出空间。当然，如果你想将一个未知长度的字符串写入缓冲区，情况会更糟。使用 `strcpy()` 时，如果字符串比缓冲区长，你会写入超出缓冲区的范围。如果你想安全地复制未知长度的字符串，应该使用 `strncpy()` 函数。

如果你复制的字符串没有以零终止，也会遇到麻烦。此时 `strcpy()` 会持续读取超出输入缓冲区末尾的内容，然后你又会访问到不允许索引的内存块之外的数据。

缓冲区溢出常常导致安全漏洞，因为它们可能允许攻击者更改程序中的数据，从而诱使程序执行本不该执行的操作。举一个简单的例子：

```c
bool validate_password(char const *password)
{
bool valid_password = false;
char buffer[10];
printf("Password: ");
gets(buffer);
if (strcmp(password, buffer) == 0)
valid_password = true;
return valid_password;
}
```

我们有一个缓冲区用于读取字符串，但没有验证输入是否短于缓冲区。缓冲区可以容纳 9 个字符和终止字节，但如果你输入的密码长度为 11 个字符或更长，程序就会写入缓冲区边界之外。幸运的话，你会访问到底层操作系统和硬件知道你无权访问的内存，或者随后的 `strcmp()` 调用会读取到这样的内存，然后程序崩溃。但如果 `valid_password` 正好位于 `buffer` 中十个 `char` 之后呢？那么它们的内存位置就在你的程序内部，硬件不会认为你访问它们有什么问题。如果你输入 11 个字符，`gets()` 会将第一个字符放入 `buffer`，下一个放入 `valid_password`，然后在其后放入一个终止字节。你写入的第 11 个字符很可能不是零，因此 `valid_password` 的值会从 `false` 变为 `true`。

我无法给你一个可重现的例子。这取决于编译器将局部变量放在哪里，虽然它们很可能彼此靠近——它们都在栈上——但未必会像我刚才描述的那样布局。如果 `valid_password` 在 `buffer` 之前，那么覆盖 `buffer` 不会影响它。然而，关键在于，如果你的程序写入了你为数组分配的内存之外，你就会面临严重的错误风险，尤其是当你让用户提供输入，而你未经检查就进行处理时。

如果你定义了一个数组，即一块内存区域，那么你只能安全地访问该内存；通过索引或指针访问其之外的内存，可能会引发一系列严重问题。幸运的话，数组外的内存不属于你的访问权限。操作系统可能未授予你的程序访问该内存的权限，一旦你尝试访问，程序会立即终止。这是最好的情况。更糟的是，你可能会读到垃圾数据，因为你对自己所查看对象的类型有所预期，并可能基于此做出更多假设。当你查看一块可能被用于任何用途的内存区域时，这些假设并不成立。最坏的情况是，你在数组外写入数据，而程序并未崩溃。此时，你很可能已经破坏了程序其他部分所必需的数据。缓冲区外写入是黑客常用的技术——他们让程序覆盖变量，从而诱使程序改变行为。

本章中的许多函数都容易受到这些错误的影响，因为我们没有检查溢出。虽然需要多写一点代码，但这并非难事。例如，为了限制允许复制的数量，我们可以添加一个长度参数，每复制一个字节就减少该值，当减到零时则退出。以游程编码为例，我们可以使用 `snprintf()` 代替 `sprintf()`。该函数接受一个参数，告知它最多写入的字符数，因此我们可以要求它复制到剩余缓冲区长度为止。它会返回本应复制的数量（但绝不会复制过多），因此如果返回值大于我们给定的值，我们就知道空间不足，可以结束编码。

```c
#include 
#include 
#include 
#include 
char const *skip(char const *x)
{
assert(*x != '\0');
char c = *x;
while (*x == c) x++;
return x;
}
bool runlength_encode_n(char const * restrict input,
char * restrict output, int n)
{
while (*input) {
printf("n == %d\n", n);
char c = *input;
char const *next = skip(input);
int length = next - input;
int used = snprintf(output, n, "%d%c", length, c);
output += used; n -= used;
if (n < 0) return false; // 无法全部写入
input = next;
}
return true; // 成功
}
int main(void)
{
char const *x = "aaaabbbbbbbaabbbcbbccccc";
int n = 10;
char buffer[n + 1];
bool did_we_make_it = runlength_encode_n(x, buffer, n);
if (did_we_make_it) {
printf("我们编码了整个字符串。\n");
} else {
printf("我们只得到了一个前缀。\n");
}
printf("编码结果: %s\n", buffer);
return 0;
}
```

对于标准库中所有盲目复制或写入字符串的函数，有些版本限制了它们的写入量。你自然应该使用这些更安全的函数。并且，在编写你自己的函数时，也应牢记这种防御性编程思想。