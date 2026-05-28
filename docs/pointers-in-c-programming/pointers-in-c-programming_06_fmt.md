# 6. 数组操作

关于数组和指针的一般性考虑已经说得够多了——现在该看看我们如何在实践中使用它们。我将首先展示几个示例，说明如何利用数组和指针解决一些特定问题，并阐明两者之间的紧密联系。很多时候，你为操作数组编写的代码与操作指针的代码完全相同，即使你没有使用指针加偏移量（毕竟，这正是我们使用数组语法时所做的事情）。为了至少让它们看起来像是在处理两种不同类型的对象，我在本节中对函数采用了不同的约定。带有数组参数的函数将具有以下类型：

```
rettype function(int n, type array[n]);
```

而带有指针参数的函数将具有以下类型：

```
rettype function(type *begin, type *end);
```

其思路是：在第一种情况下，我们知道一个数组及其长度；在第二种情况下，我们拥有指向数组起始和结束位置的指针。这两者提供的信息完全相同（见图 6-1），但对于数组而言，知道其长度比知道指向其末尾的指针更自然；而对于指针，知道对象序列的起始和结束位置通常更方便。

![../images/500158_1_En_6_Chapter/500158_1_En_6_Fig1_HTML.png](img/500158_1_En_6_Fig1_HTML.png)

图 6-1

数组长度 `n` 与指针范围 (`begin`, `end`)

如果你想遍历数组中的每个元素，可以从零开始，只要索引小于数组长度就继续执行。例如，如果你想给整数数组中的每个元素加上一个数，可以编写如下函数：

```
void add_array(int n, int array[n], int x)
{
    for (int i = 0; i < n; i++) {
        array[i] += x;
    }
}
```

如果你通过一对指针来指定数组元素的范围，你可以做同样的事情，区别在于你不再测试索引是否小于 `n`，而是测试你用来遍历数组的指针是否小于结束地址。

```
void add_pointers(int *begin, int *end, int x)
{
    for (int *ip = begin; ip < end; ip++) {
        *ip += x;
    }
}
```

`for` 循环看起来相似，而循环体仅在我们更新所指向的整数的方式上有所不同。使用数组索引时，你这样获取整数：`array[i]`，回想一下，这等同于 `*(array + i)`。当你已经有一个指针，并且它正在递增遍历范围内的元素时，你只需解引用它即可。

对于这样的函数，你通常不需要引入额外的指针 `ip`。你可以直接使用 `begin`。虽然它是一个指针，但移动它并不会改变调用作用域中的任何内容。要做到这一点，你需要一个指向指针的指针。在这里，`begin` 只是一个局部变量，只要我们在函数后面不需要范围的起始位置，我们就可以毫无问题地将其递增到 `end`。

```
void add_pointers(int *begin, int *end, int x)
{
    for ( ; begin < end; begin++) {
        *begin += x;
    }
}
```

我使用了 `for` 循环，因为它展示了两种解决方案的紧密关联，但使用 `while (begin < end)` 循环也很常见。然而，对于这个特定问题，自然的解决方案：

```
void add_pointers(int *begin, int *end, int x)
{
    while (begin < end) {
        *begin++ += x;
    }
}
```

看起来并不优雅。在 `while` 循环体中更新指针是正常的，但将递增和加法操作结合在一起并不会使代码易于理解。

由于这些函数接受不同的参数，你当然需要用不同的参数来调用它们。如果你有一个数组和它的大小，调用 `add_array()` 很容易，但获取区间的起始位置 `array` 和结束位置 `array + n` 也同样容易。

```
int array[] = { 1, 2, 3, 4, 5 };
int n = sizeof array / sizeof *array;
add_array(n, array, 2);
add_pointers(array, array + n, -2);
```

另一个同样简单的问题是求数组中所有元素的和。使用数组或指针范围的直接解决方案如下所示：

```
int sum_array(int n, int array[n])
{
    int sum = 0;
    for (int i = 0; i < n; i++) {
        sum += array[i];
    }
    return sum;
}
int sum_pointers(int *begin, int *end)
{
    int sum = 0;
    for ( ; begin < end; begin++) {
        sum += *begin;
    }
    return sum;
}
```

不知为何，对于这个问题，我更喜欢 `while` 循环的解决方案，而不是给所有元素加一个常数的那个：

```
int sum_pointers(int *begin, int *end)
{
    int sum = 0;
    while (begin < end) {
        sum += *begin++;
    }
    return sum;
}
```

但我认为我仍然更喜欢 `for` 循环的解决方案。

在下一个示例中，我们将反转数组中的元素，这里数组方法和指针方法的自然解决方案有所不同。对于数组，我们可以将索引运行到数组的中间位置，在每个索引处，与从数组末尾开始计数的相同索引处的元素进行交换，也就是说，我们将索引 `i` 处的值与索引 `n-i-1` 处的值交换，其中 `n` 是数组的长度：

```
void swap_array(int array[], int i, int j)
{
    int tmp = array[j];
    array[j] = array[i];
    array[i] = tmp;
}
void reverse_array(int n, int array[n])
{
    for (int i = 0; i < n/2; i++) {
        swap_array(array, i, n - i - 1);
    }
}
```

使用指针时，我们可以将一个指针从范围起始位置移动，另一个指针从数组末尾移动，交换它们所指向的整数，直到它们相遇。

```
void swap_pointers(int *i, int *j)
{
    int tmp = *i;
    *i = *j;
    *j = tmp;
}
void reverse_pointers(int *begin, int *end)
{
    if (end <= begin) return;
    end--; // 指向最后一个元素
    while (begin < end) {
        swap_pointers(begin++, end--);
    }
}
```

当我们进行交换时，需要指向我们想要交换的整数，因此这里我们不能使用 `begin` 指向范围中的第一个元素、`end` 指向其后的一个元素的规则。然而，`reverse_pointers()` 提供给调用者的接口使用了该约定。有时你需要区间的起始和结束指针都指向数组内部，但你应该始终为代码用户提供一致的接口，通常的约定是 `end` 指针不指向最后一个元素，而是指向其后的一个元素。

函数中的第一行似乎多余。如果 `end` 小于或等于 `begin`，那么我们永远不会进入 `while` 循环，一切仍然会正常工作。这是正确的，我想象不出任何情况下它不会工作。然而，C 标准保证我们可以指向数组中的任何元素以及最后一个元素之后的一个位置，但它并不保证我们可以指向第一个元素之前的一个位置。如果 `begin` 和 `end` 都指向数组的第一个元素，因为我们试图反转一个空区间，那么当我们递减 `end` 时，它会指向一个无效的元素。这在理论上可能会导致下溢。

好的，作为一名高级文档工程师和翻译员，我将严格遵循您提供的注意事项和示例格式，将给定的英文文本翻译成中文。

### 埃拉托斯特尼筛法

接下来，我们看一个稍微有趣一点的例子：埃拉托斯特尼筛法。这是一种计算小于某个数 *n* 的所有质数的算法。它的工作原理如下：你创建一个候选质数列表，初始时包含从 2 到 *n* - 1 的所有数字。最小的候选数是一个质数（即 2），我们将其移到一个质数列表中。然后，我们移除所有能被它整除的数字。剩下的最小的数字也是一个质数（即 3）。每次我们移除能被最小元素整除的候选数后，剩下的最小元素就是一个质数。如果我们重复这个过程直到没有候选数剩下，我们就找到了所有的质数。

我们将看到一个简单的数组解决方案和一个同样简单的指针版本。两种方法思路相同，但采用了不同的途径。在这两个版本中，数组解决方案更快。然而，实现效率并非此示例的目的。如果我们想要更好的算法，有更聪明的方法来解决这个问题。我们这里的目标是学习数组和指针。

### 数组解决方案

# 埃拉托斯特尼筛法

在数组解决方案中，我们将通过将候选数设置为零来消除它们——我们可以使用任何我们知道不是质数的数字来表示一个数字已被消除，零和其他任何数字一样好用。我们将在外层循环中遍历候选数，当遇到一个非零元素的索引时，我们就知道找到了一个质数 `p`。然后，在内层循环中移除能被 `p` 整除的候选数时，我们将以 `p` 为步长跳跃遍历数组，并将遇到的数字设置为零。显然，我们不想消除 `p` 本身，所以我们在 `p` 之后开始内层循环。我们可以选择 `2*p`，但任何介于 `p` 和 `p²` 之间且能被 `p` 整除的数字，也都能被一个更小的质数整除。我们之前已经将它们消除了。因此，我们可以从 `p²` 开始内层循环。同理，我们可以将外层循环终止于 ![$$ \sqrt{n} $$](img/500158_1_En_6_Chapter_TeX_IEq1.png) 而不是 `n`。

完成这个过程后，候选数组中的所有合数都变为零，剩下的就是质数。然后我们可以遍历数组并将其压缩，使得质数位于数组的开头。该算法的使用者需要知道我们找到了多少个质数，这样他们才能知道我们完成后数组中有多少个数字，因此我们将让算法返回这个数字。

实现如下所示：

```
int compact0(int n, int array[n])
{
    int m = 0;
    for (int i = 0; i < n; i++) {
        if (array[i] > 0)
            array[m++] = array[i];
    }
    return m;
}
int eratosthenes(int n, int buf[n - 2])
{
    // 初始化
    for (int i = 2; i < n; i++) {
        buf[i - 2] = i;
    }
    // 筛选
    for (int i = 0; i*i < n - 2; i++) {
        if (buf[i] == 0) continue;
        int p = buf[i];
        for (int j = p*p; j < n; j += p) {
            buf[j - 2] = 0;
        }
    }
    // 压缩
    return compact0(n - 2, buf);
}
```

`compact0()` 函数是两个函数中最简单的一个。我们使用索引 `i` 遍历数组，同时跟踪我们已经将多少个非零整数放在了数组的前面。如果我们已经在前面插入了 `m` 个非零元素，那么如果还有更多元素，下一个应该插入的位置就是索引 `m`。因此，当我们看到一个非零索引时，就把它放在 `array[m]` 中，并递增计数器 `m`。当我们遍历完整个数组时，`m` 已经保存了非零元素的数量，所以我们返回它。

在 `eratosthenes()` 函数中，我们用从 `2` 到 `n` 的数字初始化 `buf` 数组。之后，我们按照前面描述的算法运行。当索引到 `buf` 时，我们减去 `2`。在算法中，我们处理从 `2` 到 `n` 的数字，因此我们不将 `0` 和 `1` 作为候选质数。因为我们没有将它们放在 `buf` 数组的开头，所以在索引时必须减去 `2` 来进行补偿。

当我们最后一步调用 `compact0()` 时，我们给它一个包含 `n-2` 个元素的缓冲区，因此这是函数的第一个参数。在 `compact0()` 内部，参数 `n` 是数组的长度，而在 `erathosthenes()` 内部，它是 `n-2`，但只要我们记得给 `compact0()` 传递正确的长度，一切就都没问题。

### 指针解决方案

在第二个解决方案中，`eratosthenes()` 函数也将一个数组作为输入。我们可以很容易地将其改为接受一个 `begin` 和 `end` 范围，但数组是函数更自然的参数。当然，你可以像使用数组一样使用指针——当你将数组传递给函数时，两者是相同的——但我们将采用不同的方法，尝试一些别的东西。

两种方法的不同之处在于筛选质数的过程。在数组版本中，我们以当前质数为步长跳跃遍历候选数，并标记那些我们想要移除的数字。然后在最后压缩数组。使用指针时，我们将在移除能被当前质数整除的数字的同时压缩输出。我们将保持以下不变性。我们已经识别出的质数将位于从 `buf`（输入数组）到指针 `candidates` 的区间内。从 `candidates` 到另一个指针 `end`，我们保留潜在的候选数。在一个循环中，我们将 `candidates` 指针向前移动一步，实际上是将最小的候选数移动到质数列表中，然后过滤 `candidates` 和 `end` 之间的区间；参见图 6-2。完成后，所有质数都位于 `buf` 和 `candidates` 之间，因此我们可以通过 `candidates - buf` 得到它们的数量。

主函数很直接。我们初始化缓冲区，设置 `candidates` 和 `end` 指针，然后在还有候选数时循环，即只要 `candidates < end`。我们获取质数并递增 `candidates` 指针，然后筛选候选数。

```
int eratosthenes(int n, int buf[n - 2])
{
    // 初始化
    for (int i = 2; i < n; i++) {
        buf[i - 2] = i;
    }
    // 筛选
    int *candidates = buf;
    int *end = buf + n - 2;
    while (candidates < end) {
        int p = *candidates++; // 获取质数并移动它
        sieve_candidates(&candidates, &end, p);
    }
    return end - buf;
}
```

![../images/500158_1_En_6_Chapter/500158_1_En_6_Fig2_HTML.png](img/500158_1_En_6_Fig2_HTML.png)

图 6-2 埃拉托斯特尼筛法的指针版本

`sieve_candidates()` 函数通过移除能被质数 `p` 整除的候选数来压缩它们。它通过扫描所有候选数，将那些不能被 `p` 整除的数字移到前面来实现这一点。其方式类似于我们在数组版本中压缩非零数字的方式。

```
void sieve_candidates(int **from, int **to, int p)
{
    int *output = *from;
    for (int *input = *from ; input < *to; input++) {
        if (*input % p != 0)
            *output++ = *input;
    }
    *to = output;
}
```

在这个函数中，我们将指向范围指针的指针作为输入，因此我们使用指针的地址来调用该函数。这样，我们就可以在函数内部更新区间。我们只更新结束指针，因为我们在调用函数之前已经递增了 `candidates` 指针。因此，我们本可以将 `from` 参数改为 `int *` 类型，但我不喜欢在调用一个带有范围的函数时出现这种不对称性，所以我更倾向于要么两个参数都是指向指针的指针，要么都不是。

如果你想要指向整数的指针，而不是它们的地址，你可以修改实现，让 `sieve_candidates()` 返回新的结束指针：

```
int *sieve_candidates(int *from, int *to, int p)
{
    int *output = from;
    for (int *input = from ; input < to; input++) {
        if (*input % p != 0)
            *output++ = *input;
    }
    return output;
}
int eratosthenes(int n, int buf[n - 2])
{
    // 初始化
    for (int i = 2; i < n; i++) {
        buf[i - 2] = i;
    }
    // 筛选
    int *candidates = buf;
    int *end = buf + n - 2;
    while (candidates < end) {
        int p = *candidates++; // 获取质数并移动它
        end = sieve_candidates(candidates, end, p);
    }
    return end - buf;
}
```

你也可以在 `sieve_candidates()` 函数中同时移动候选区间的起始和结束位置。你可以在函数内部获取素数并递增输入指针。在这种情况下，你确实需要区间的起始和结束位置都是指针的地址。

```
void sieve_candidates(int **from, int **to)
{
int p = *(*from)++; // 获取素数并移动指针
int *output = *from;
for (int *input = *from ; input < *to; input++) {
if (*input % p != 0)
*output++ = *input;
}
*to = output;
}
int eratosthenes(int n, int buf[n - 2])
{
// 初始化
for (int i = 2; i < n; i++) {
buf[i - 2] = i;
}
// 筛选
int *candidates = buf;
int *end = buf + n - 2;
while (candidates < end) {
sieve_candidates(&candidates, &end);
}
return end - buf;
}
```

我不太喜欢第三种方案，因为`sieve_candidates()`函数做了比其名称暗示更多的事情，但这属于个人品味问题。无论如何，你可以看到我们如何通过指针以多种方式解决同一个问题。

### 基数排序

在继续之前，我要展示的最后一个例子更复杂，也更有用。这个例子是`基数排序`，一种能在线性时间内对整数进行排序的算法。我们将混合使用数组和指针来实现它，根据每个子任务的便利性来选择使用哪种方式。

基数排序基于重复的`桶排序`，所以我们先以最简单的形式实现桶排序。桶排序最简单的变体被称为`计数排序`，其思路如下。如果我们有来自某个小型有序集合的元素（稍后我会使用`unsigned char`），我们可以构建一个表，该表为集合中每个可能的元素设置一个条目。然后，我们扫描输入，统计每个元素出现的次数。接着，我们按键的升序遍历该表，并根据每个键在输入中出现的次数输出它。由于我们按正确的顺序遍历表，因此得到的元素就是已排序的。

我们将表中的条目称为“桶”，因为在一般情况下，我们会将元素放入其中，但对于计数排序，我们只进行计数。实现如下所示：

```
#include 
void sort_chars(int n, unsigned char array[n])
{
int buckets[256];
for (int i = 0; i < 256; i++) {
buckets[i] = 0;
}
for (int i = 0; i < n; i++) {
unsigned int bucket = array[i];
buckets[bucket]++;
}
int k = 0;
for (int i = 0; i < 256; i++) {
for (int j = 0; j < buckets[i]; j++) {
array[k++] = (unsigned char)i;
}
}
}
int main(void)
{
unsigned char array[] = { 'f', 'o', 'o', 'b', 'a', 'r' };
int n = sizeof array / sizeof *array;
sort_chars(n, array);
for (int i = 0; i < n; i++) {
printf("%c", array[i]);
}
printf("\n");
return 0;
}
```

我们将表初始化为零——在开始之前，每个元素我们都还没见过——然后每次在输入中看到一个键，就将其计数加一。之后，我们遍历该表并相应地填充数组。

计数排序对字符很有效，因为字符只有 256 个——假设一个`char`有 8 位。如果我们对整数尝试同样的方法，`buckets`表会太大。如果整数是 32 位的，那么我们有超过 40 亿个可能的整数，并且每个桶需要包含一个整数，那就是 40 亿乘以 4 字节。你的机器可能会耗尽内存。即使没有耗尽，初始化该表以及在最后一步遍历它，也需要你遍历 40 亿个整数。这个算法不仅浪费内存，而且速度很慢。在用它排序整数之前，我们还需要做一些额外的工作。

首先，我们从计数排序过渡到桶排序。如果我们只对字符排序，那么统计每个字符出现的次数就足够了，但如果我们想用某个键（在下一个函数中，这个键也只是一个字符）来排序更复杂的东西，那么我们需要将对象存储在桶中。

我们可以创建一个包含某种数据结构的表来存储元素，但由于本章是关于数组的，我们改用数组可能不会让你感到惊讶。我们可以将桶表示为数组的子段，并在扫描输入时将输入移动到正确的桶中。

我们首先像之前一样统计每个键在输入中出现的次数。之后，我们计算一个表，对于每个键 *k*，该表告诉我们输入中键值*小于* *k* 的元素有多少个。这个表，我们称之为 `buckets`，它标识了桶的位置。如果我们有一个数组 `output` 用于写入排序后的元素，那么所有键为 `k` 的元素应该放在索引 `buckets[k]` 和 `buckets[k+1]` 之间；见图 6-3。对于每个键，在我们的例子中就是所有字符，但在图中我将其设为集合 {0, 1, 2, 3, 4}，我们都有一个计数，然后将其转换为桶编号。对于键 0，它在输入中出现两次，`buckets[0]` 指向输出中的索引 0（因为没有比 0 更小的键）。这是应该插入 0 的位置。键 1 也出现两次，`buckets[1]` 指向索引 2——不是因为输入中有两个 1，而是因为有两个 0；0 的桶在 1 的桶之前，并且占用了两个条目。还有两个 2，2 的桶从索引 4 开始（在此之前，我们有 0 的两个条目和 1 的两个条目）。输入中没有 3，但它是一个键，并且它有一个桶值。如果有 3，它们应该放在从索引 6 开始的桶中（在 3 之前有 0、1、2 各两个）。输入中有一个 4 键。4 的桶也从索引 6 开始，因为 3 的桶是空的。

当我们构建好 `buckets` 表后，我们可以扫描输入，提取每个元素的键，并找到它的桶。我们将元素放在桶的第一个索引处，然后将桶指针移动到下一个索引。这样，每次我们看到一个新键，它就会被放入其桶的下一个位置。图 6-4 展示了桶排序算法的一次运行。在 A) 中，我们准备处理第一个元素；输出为空，但我们已经准备好了桶指针。第一个元素是 2，所以我们查找 2 的桶指针，发现是 4。我们将 2 插入该索引，并将 `buckets[2]` 更新为 5。然后，在 B) 中，我们看到一个 0。由于 `buckets[0]` 是 0，这个 0 被放入输出中的索引 0，我们将 `buckets[0]` 更新为 1。我们一直遵循这个过程，直到处理完整个输入，即 H)，此时输出数组中就有了排序后的元素。

![图 6-4 桶排序的一次运行示例](img/500158_1_En_6_Fig4_HTML.png)

图 6-4

![图 6-3 桶与输出数组](img/500158_1_En_6_Fig3_HTML.png)

图 6-3

当然，如果键和输入相同，计数排序是更好的选择。它更直接，我们只需要知道每个键出现的次数。但如果键只是对象的一部分，那么在使用这种桶排序时，我们会在排序元素的同时保留完整的数据。

举个例子，我们可以将字符串作为输入数据，并根据第一个字符对它们进行排序。和之前一样，我们需要 256 个桶，我们可以统计每个字符作为输入中第一个字符出现的次数，然后计算 `buckets` 数组。我发现从右侧计算这个数组更容易，因为当我向左移动时，我可以统计已经看到多少个键，然后将索引放在从右侧偏移该数量的位置。得到该表后，扫描输入并将字符串复制到它们的桶中，就很简单了：

## 桶排序介绍

```c
#include <stdio.h>
void compute_buckets(int n, char *array[n], int buckets[256])
{
    for (int i = 0; i < 256; i++) {
        buckets[i] = 0;
    }
    for (int i = 0; i < n; i++) {
        unsigned char bucket = (unsigned char)array[i][0];
        buckets[bucket]++;
    }
    int m = n;
    for (int i = 256 - 1; i >= 0; i--) {
        int count = buckets[i];
        buckets[i] = m - count;
        m -= count;
    }
}
void sort_strings(int n, char *input[n], char *output[n])
{
    int buckets[256];
    compute_buckets(n, input, buckets);
    for (int i = 0; i < n; i++) {
        unsigned char bucket = (unsigned char)input[i][0];
        int index = buckets[bucket]++;
        output[index] = input[i];
    }
}
int main(void)
{
    char *array[] = {
        "foo", "boo", "bar", "qoo", "qar", "baz", "qux", "qaz"
    };
    int n = sizeof array / sizeof *array;
    char *output[n];
    sort_strings(n, array, output);
    for (int i = 0; i < n; i++) {
        printf("%s\n", output[i]);
    }
    return 0;
}
```

如果你运行这个程序，你会看到我们根据字符串的首字符进行了排序，但并未对剩余字符排序。首先，我们得到以 `b` 开头的字符串，然后是 `foo`，最后是以 `q` 开头的字符串。在同一个桶内（即数组中首字符相同的部分），字符串的顺序与输入时保持一致。当排序算法除了排序键之外，保持其他元素的顺序不变时，我们称该算法是*稳定*的，这对于下一步至关重要——因为现在我们终于要开始对整数进行基数排序了。

## 整数的基数排序

由于桶排序是稳定的，我们可以先以最低有效字节为键对两字节整数进行排序，再以最高有效字节为键进行排序。第一次排序后整数远未排好序，但如果我们提取出最高有效字节相同的整数，它们内部已经有序。对于前 8 位相同的数字，它们的相对顺序由接下来的 8 位决定，而第一次桶排序正是根据这些位对输入进行了排序。然后，当我们根据下一个字节排序时，将它们放入由该字节决定的桶中，在每个桶内，由于排序是稳定的，它们保持有序。因此，如果我们先按最低有效字节排序，再按下一个字节排序，我们就完成了对两个字节的排序。这个论证适用于任意数量的字节，因此我们可以对所有大小的整数进行排序——至少是所有非负整数，负整数我们稍后处理。

我们可以这样实现这个思路：

```c
void bucket_sort(int n, int offset,
                 int const input[n], int output[n])
{
    int buckets[256];
    for (int i = 0; i < 256; i++) {
        buckets[i] = 0;
    }
    for (int i = 0; i < n; i++) {
        unsigned char bucket = (input[i] >> 8 * offset) & 0xff;
        buckets[bucket]++;
    }
    int m = n;
    for (int i = 256 - 1; i >= 0; i--) {
        int count = buckets[i];
        buckets[i] = m - count;
        m -= count;
    }
    for (int i = 0; i < n; i++) {
        unsigned char bucket = (input[i] >> 8 * offset) & 0xff;
        int index = buckets[bucket]++;
        output[index] = input[i];
    }
}
void radix_sort(int n, int array[n])
{
    // 整数大小是奇数的可能性*非常*小，但如果真是奇数，
    // 你需要将结果从 helper 复制回 array。
    // 我假设字节数为偶数，因为对于 int 类型这几乎总是成立的
    static_assert(sizeof *array % 2 == 0,
                 "整数大小必须是 2 的幂");
    // 辅助缓冲区；在桶排序时处理输入/输出切换
    int helper[n];
    // 用于在两个缓冲区之间切换
    int *buffers[] = { array, helper };
    int bucket_input = 0;
    for (int offset = 0; offset < sizeof *array; offset++) {
        bucket_sort(n, offset,
                    buffers[bucket_input],
                    buffers[!bucket_input]);
        bucket_input = !bucket_input;
    }
}
```

对于桶排序，这个版本与之前版本唯一的区别在于如何从输入中获取键。这里我们有一个偏移量，它告诉我们想要整数中的哪个字节。我们通过移位和掩码提取最低有效字节来获取该字节。我们也可以通过将整数强制转换为 `char` 指针并使用偏移量来获取字节，但那样就需要处理字节序问题。移位和掩码同样能完成工作。

在 `radix_sort()` 中，我们遍历整数中的每个字节，并针对它们进行桶排序。桶排序需要输入和输出两个数组——你不能将输出写回输入数组，因为可能会覆盖稍后需要扫描的内容，所以这是不可避免的。为了处理这个问题，我们分配了一个缓冲区 `helper`。通过重复调用桶排序，我们在输入数组和辅助数组之间来回切换。我们可以使用两个固定数组，然后在每次调用后复制数据，但在数组之间切换效率更高。在第一次调用中，我们将 `array` 中的数据排序到 `helper` 中。在第二次调用中，数据从 `helper` 排序到 `array`。我们持续切换，直到完成 `sizeof *array` 次迭代。我们通过将两个数组放入另一个数组来处理切换。这使得 `buffers` 数组成为一个缓冲区数组（本例中缓冲区的类型是 `int *`，但 `array` 和 `helper` 也都是这个类型）。变量 `bucket_input` 用于选择哪个数组作为输入，哪个作为输出。在每次迭代中，我们翻转它。

在实现中，我假设字节数是偶数。我不知道有任何架构不是这样。如果字节数是奇数，你需要在排序整数后将元素从 `helper` 复制到 `array`，但我这里没有处理。^(⁴)

现在你可以尝试使用这个函数对整数进行排序：

```c
int main(void)
{
    int array[] = { -1, -2, 13, 12, 13, 6, 14, -3, 42, 13 };
    int n = sizeof array / sizeof *array;
    radix_sort(n, array);
    for (int i = 0; i < n; i++) {
        printf("%d ", array[i]);
    }
    printf("\n");
    return 0;
}
```

然而，你很可能会发现负数被排序得比正数大，而且它们还处于相反的顺序。如果发生这种情况，那是因为你的计算机使用二进制补码表示整数，而几乎所有硬件都是如此。我不会详细解释这是什么，只需说明这种格式的整数位模式使得负数在视为无符号数时比正数大且顺序相反。对于我们的目的，解决这个问题，这些信息就足够了。

## 处理负数

如果我们知道负数最终会出现在输出的错误一端，我们可以在排序之前将正数和负数分开。我们可以明确地将负数放在数组的低端，正数放在高端。

我们将编写一个函数 `split()`，它将所有负数移到左侧，所有非负数移到右侧，并返回两个分段之间的分割点。这里我们使用两个辅助函数：`scan_right()` 用于查找范围内最左边的非负数，`scan_left()` 用于查找最右边的负数：

```c
// left 和 right 都必须指向合法地址
int *scan_right(int *left, int *right)
{
    while (left < right) {
        if (*left >= 0) break;
        left++;
    }
    return left;
}
// left 和 right 都必须指向合法地址
int *scan_left(int *left, int *right)
{
    while (left < right) {
        if (*right < 0) break;
        right--;
    }
    return right;
}
```

与我们通常使用的约定（`left` 是范围的第一个元素，`right` 指向最后一个元素之后）不同，这两个函数中的 `left` 和 `right` 都指向范围内部。这样做可以让代码更容易编写，而且这些函数在本算法中除了我们自己之外不应该被任何人调用，所以在这种情况下我们可以打破约定。

分段和分割区间的工作方式如下：反复查找最左边的非负数和最右边的负数，并交换两者，直到左右指针相遇。当它们相遇时，我们就完成了。我们需要知道负数部分的大小以供后续使用，因此我们将其计算为从数组开头到左指针的距离，并返回该值。

```
void swap(int *left, int *right)
{
    int i = *left;
    *left = *right;
    *right = i;
}

int split(int n, int array[n])
{
    int *left = array, *right = array + n - 1;
    while (left < right) {
        left = scan_right(left, right);
        right = scan_left(left, right);
        swap(left, right);
    }
    return left - array;
}
```

如果将输入拆分为正数和负数两部分，且正数位于高端，那么我们可以独立地对这两个分段进行排序。这样会将非负数放到正确的位置，但负数需要反转。不过，反转数组并不困难。我们在前面几页已经实现过该功能，以下是另一个版本：

```
void reverse(int n, int array[n])
{
    int *left = array, *right = array + n - 1;
    while (left < right) {
        swap(left++, right--);
    }
}
```

对于 `split()` 和 `reverse()` 这两个函数，如果数组为空，则存在一个潜在问题。我们计算 `right` 为 `array` 偏移 `n - 1` 的地址，如果 `n` 为零，该地址可能是 `array - 1`。如果这是一个有效地址，那么 `while` 循环会正确工作（我们根本不会进入循环），但为了严格符合 C 标准，我们不能假设数组中第一个元素之前的地址是有效的。我们通过要求不能在空数组上调用这些函数来解决这个问题，并在主排序函数中确保这一点。

综合起来，我们可以像这样对整数进行基数排序：

```
void sort_int(int n, int array[n])
{
    if (n  0) {
        radix_sort(m, array);
        reverse(m, array);
    }
    if (m < n) {
        radix_sort(n - m, array + m);
    }
}
```

我们调用的所有函数都将大小和数组作为输入。当调用 `split()` 时，它应该作用于整个数组，因此传入 `n` 和 `array`。第一个 `radix_sort()` 只应对负数进行排序，因此我们告知它输入长度为 `m`。不过我们仍然将整个 `array` 传给它，因为无法将数组的一部分传递给函数。在函数调用中，数组始终是指针，但当我们指定长度为 `m` 并将 `array` 传递给函数时，实际上是在对 `array` 的前 `m` 个元素调用该函数。接下来的 `reverse()` 调用也是如此。对于最后一个 `radix_sort()`，其长度是输入中非负整数的数量，即 `n - m`。这些非负整数位于地址 `array + m` 处，因此我们使用该地址调用排序函数。

## 数组的泛型函数

泛型函数是指能够处理任何类型（满足函数所需属性）的函数。在 C 语言中，泛型类型意味着 `void` 指针。如果一个函数可以处理多种类型，它将接受一个或多个 `void` 指针作为参数。在第 4 章中，我们看到了 `qsort()` 如何利用 `void` 指针对任何可通过函数提供排序规则的数据类型进行排序。现在是时候尝试编写我们自己的、能处理任何数组类型的数组函数了。

操作 `void` 指针与其他类型指针并没有太大区别，只是不能解引用它们（即查看它们指向的内容），也不知道它们指向的对象有多大，因此无法进行指针算术运算——实际上，区别非常大，因为除了指向之外，我们基本上无法对 `void` 指针做任何操作。

如果你有一个特定类型的数组，并且想从一个元素的地址移动到下一个元素，那么你需要对该类型的指针加一。指针类型告诉编译器需要增加多少才能到达下一个元素。由于 `void` 是不完整类型，我们不知道它是什么，因此无法对 `void` 指针进行同样的操作。虽然某些编译器允许将它们视为字符指针，从而可以执行算术运算（假设对象的大小为一个 `char`），但这并非标准所保证的。然而，标准规定，你始终可以将数据强制转换为字符指针，以获取其第一个字节的地址，因此我们可以将 `void` 指针强制转换为 `char` 指针，并以此方式操作底层数据。那么，如果你想移动到正确距离的地址，就必须将你要移动的元素数量乘以对象的大小。

如果我们无论如何都必须将 `void` 指针强制转换为 `char` 来操作数据，那为什么还要首先使用 `void` 指针呢？标准保证你可以获得任何对象第一个内存地址的 `char` 指针，并且可以用它扫描到该对象的最后一个内存地址。但 `char` 指针是有类型的；你需要类型转换才能将它们指向其他数据对象，并且你的代码会表明你可以将它们指向的内容用作字符。这可能不是你希望传达的信号。如果你处理的对象，对其类型或底层表示一无所知，那么你不应该假装它们是 `char` 块。如果你需要操作它们的原始内存，或者更常见的是，如果你需要在数组中从一个对象移动到下一个对象，你必须使用字符指针，但在其他时候，为了表明数据是未知的，请使用 `void *`。

如果我们想对它们指向的内容进行操作呢？我们无法解引用它们，即使可以，也不知道它们指向什么类型的数据。我们需要使用其他泛型函数，或者需要向调用者询问信息。作为第一种情况的例子，考虑反转数组中的元素。我们在上一节已经看到了一个用于整数的反转函数，显然我们可以为其他类型编写类似的函数。因此，人们应该认为，我们能够编写一个可以反转任何类型数组的函数。

我们看到的一些解决方案使用了指向数组两端的指针，一个指向第一个元素，另一个指向最后一个元素。然后，它们交换指针所指向的对象，左指针递增一，同时右指针递减一。我们可以用 `void` 指针做同样的事情，只不过我们必须显式处理对象的大小，并且需要转换为 `char` 指针才能做到这一点。要获取第一个元素，我们不需要做任何操作。如果我们将数组的地址赋给一个 `void` 指针，它将指向数组的开头；换句话说，它指向第一个元素。对于第二个指针，我们希望它指向最后一个元素。如果数组长度为 `n`，我们希望它指向索引 `n - 1`，但只有当对象大小为 1 时，加上 `n - 1` 才有效。如果对象大小不为 1，我们必须乘以对象大小。对 `void` 指针进行加法运算不符合标准（尽管某些编译器允许），因此我们需要使用 `char *` 来进行。当我们更新指针时，也必须按对象大小进行递增和递减，因为加一或减一仅在对象大小为一时有效。

因此，我们得到了一个如下所示的解决方案：

```
void reverse(void *array, int n, int size)
{
    if (n <= 0) return; // 避免右指针下溢
    char *left = array;
    char *right = left + size * (n - 1);
    while (left < right) {
        // TODO: 交换 *left 和 *right
        left += size; right -= size;
    }
}
```

交换部分也需要知道对象的大小。对于整数，我们可以使用如下代码进行交换：

```
int tmp = *left;
*left = *right;
*right = tmp;
```

但我们不能解引用 `void` 指针，所以这行不通。即使我们可以，如果我们不知道对象的大小，那么我们就不知道要复制多少字节才能将一个值移动到另一个内存地址。然而，如果我们确实知道对象的大小，就像我们在 `reverse()` 函数中所做的那样，那么我们就可以在对象之间移动那么多字节。对于 `tmp` 变量，我们无法获取底层类型，因为我们不知道它，但我们可以使用一个能够容纳正确字节数的缓冲区。基于这个想法，完整的 `reverse()` 函数可以如下所示：

```
void reverse(void *array, int n, int size)
{
    if (n <= 0) return; // 避免右指针下溢
    char *left = array;
    char *right = left + size * (n - 1);
    char tmp[size];
    while (left < right) {
        memcpy(&tmp, left, size);
        memcpy(left, right, size);
        memcpy(right, &tmp, size);
        left += size;
        right -= size;
    }
}
```

`memcpy()` 函数盲目地将 `size` 个字节从一个地址复制到另一个地址，这正是我们这里所需要的。

如果我们知道数组包含的对象的大小，我们可以将许多算法从适用于一种类型推广到适用于所有类型。但是，如果我们需要的不仅仅是对象的大小，我们还需要调用者提供该信息，这通常涉及向泛型函数传递一个指针。我们在第 2 章中看到了 `qsort()`，但让我们尝试使用这个特性编写我们自己的函数。我们将编写一个测试数组是否已排序的函数。这样，我们就可以重用第 2 章中的比较函数。

如果一个数组，我们可以遍历它，将每个元素与下一个元素进行比较，并且发现较大的元素永远不会出现在较小的元素之前，那么该数组就是已排序的。如果我们有一个固定类型，例如 `int`，我们可以这样做：
```
bool int_is_sorted(int n, int array[n])
{
for (int i = 1; i < n; i++) {
if (array[i - 1] > array[i])
return false;
}
return true;
}
```

一个泛型版本需要一个函数来帮助我们比较 `array[i - 1]` 和 `array[i]`，并且我们需要使用一个按正确数量递增的 `void` 指针来访问元素。

如果 `array` 是一个 `void` 指针，并且 `obj_size` 是数组中单个元素的大小，那么我们可以这样获取索引：
```
void const *a = (char *)array + (i - 1) * obj_size;
void const *b = (char *)array + i * obj_size;
```
这里再次使用了类型转换，这样我们才能进行指针算术运算。我们不需要对 `a` 和 `b` 进行任何算术运算，因此它们可以保持为 `void *`。

如果我们有一个函数参数 `cmp()`，其工作方式与 `qsort()` 的函数相同，我们可以将两个元素比较为 `cmp(a, b)`。结合这两点，一个用于检查数组是否已排序的 `void` 指针函数可以如下所示：
```
typedef int (*compare_function)(void const *,
void const *);
bool is_sorted(void const *array,
size_t len, size_t obj_size,
compare_function cmp)
{
for (int i = 1; i < len; i++) {
void const *a = (char *)array + (i - 1) * obj_size;
void const *b = (char *)array + i * obj_size;
if (cmp(a, b) > 0) {
// a 大于 b，因此数组未排序
return false;
}
}
return true;
}
```
`typedef` 定义了一个函数指针类型。我们将在第 13 章中回到这些内容，但现在只需接受它定义了一种函数类型，该类型接受两个 `void const` 指针作为输入并返回一个 `int`。

你可以在以下程序中尝试它，该程序使用整数和字符串的比较函数来对数组进行排序并测试它们是否已排序：
```
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
int int_compare(void const *x, void const *y)
{
// 获取对象，并将它们解释为整数
int const *a = x;
int const *b = y;
return *a - *b;
}
int string_compare(const void *x, const void *y)
{
// 获取对象并将它们解释为字符串
char * const *a = x;
char * const *b = y;
return strcmp(*a, *b);
}
typedef int (*compare_function)(void const *, void const *);
bool is_sorted(void const *array,
size_t len, size_t obj_size,
compare_function cmp)
{
for (int i = 1; i < len; i++) {
void const *a = (char *)array + (i - 1) * obj_size;
void const *b = (char *)array + i * obj_size;
if (cmp(a, b) > 0) {
// a 大于 b，因此数组未排序
return false ;
}
}
return true;
}
int main(void)
{
int int_array[] = { 10, 5, 30, 15, 20, 30 };
int int_array_length =
sizeof int_array / sizeof *int_array;
if (is_sorted(int_array, int_array_length,
sizeof *int_array, int_compare)) {
printf("int_array 已排序\n");
} else {
printf("int_array 未排序\n");
}
qsort(int_array, int_array_length,
sizeof *int_array, int_compare);
if (is_sorted(int_array, int_array_length,
sizeof *int_array, int_compare)) {
printf("int_array 已排序\n");
} else {
printf("int_array 未排序\n");
}
char *string_array[] = { "foo", "bar", "baz" };
int string_array_length =
sizeof string_array / sizeof *string_array;
if (is_sorted(string_array, string_array_length,
sizeof *string_array, string_compare)) {
printf("string_array 已排序\n");
} else {
printf("string_array 未排序\n");
}
qsort(string_array, string_array_length,
sizeof *string_array, string_compare);
if (is_sorted(string_array, string_array_length,
sizeof *string_array, string_compare)) {
printf("string_array 已排序\n");
} else {
printf("string_array 未排序\n");
}
return 0;
}
```

作为我们的最后一项技巧，我们将稍微大胆一些，实现我们自己的泛型排序算法。我们已经拥有了实现插入排序所需的一切——我们可以比较和交换对象——所以这将是一项简单的任务。

插入排序的工作原理是迭代输入，在数组左侧维护一个已看到的元素的已排序列表。在每次迭代中，它通过将下一个元素与其左侧邻居交换（只要该邻居大于元素本身），将其移动到左侧已排序列表中的正确位置。我们已经有了交换代码，但我们可以将其提取到一个函数中，以使代码更具可读性。
```
void swap(void *a, void *b, size_t obj_size)
{
char tmp[obj_size];
memcpy(&tmp, a, obj_size);
memcpy(a, b, obj_size);
memcpy(b, &tmp, obj_size);
}
```

主算法同样简单。遍历输入中的元素并向下交换。我们可以从索引 1 开始，因为第一个元素已经有序——单个元素的数组默认就是有序的。`swap_down()` 函数应接收一个指向数组起始位置的指针，以便知道何时停止向下交换目标对象（我们需要计算该对象的地址），同时还需要对象大小和比较函数，以便处理泛型数据。计算元素的地址意味着将指针从数组起始位置向右移动 `i` 倍的对象大小。
```
void insertion_sort(void *array,
size_t len, size_t obj_size,
compare_function cmp)
{
char *start = array;
for (int i = 1; i < len; i++) {
swap_down(start, start + i * obj_size, obj_size, cmp);
}
}
```

在最终函数中，我们需要一个指向当前元素的指针，以及一个指向前一个元素（即其左侧元素）的指针。通过从 `current` 中减去 `obj_size` 来获得第二个指针。我们使用比较函数来比较这两个元素，如果当前元素大于或等于前一个元素，则处理完成，说明已找到其正确位置。否则，交换这两个元素，并将当前指针递减。我们可以通过将当前指针设置为前一个指针来实现这一点。

```
void swap_down(char *start, char *current,
size_t obj_size,
compare_function cmp)
{
while (current != start) {
char *prev = current - obj_size;
if (cmp(prev, current) <= 0) break; // 交换完成
swap(prev, current, obj_size);
current = prev;
}
}
```

除了需要显式计算数组中的位置外，通过 `void` 指针处理泛型数据并不比处理类型化数组更困难。只是计算量稍多一些，并且当数据通过 `void` 指针传递时，没有输入的类型检查，但除此之外，这通常不会构成巨大障碍。

脚注 1