# 第 1 章 排序、查找与合并

在本章中，我们将解释以下内容：

*   如何使用选择排序和插入排序对项目列表进行排序
*   如何向有序列表中添加新项目，使其保持有序
*   如何对字符串数组进行排序
*   如何对相关（并行）数组进行排序
*   如何使用*二分查找*对有序列表进行查找
*   如何对字符串数组进行查找
*   如何编写程序对一段文字中的单词进行词频统计
*   如何合并两个有序列表以创建一个有序列表

1.1 数组排序：选择排序

排*序*是将一组值按升序或降序排列的过程。排序的原因有很多。有时我们排序是为了产生更易读的输出（例如，生成按字母顺序排列的列表）。老师可能需要按姓名或平均分对学生进行排序。如果我们有一大组值并且想要识别重复项，我们可以通过排序来实现；重复的值会在有序列表中聚集在一起。



排序的另一个优势在于，某些操作在已排序的数据上可以执行得更快、更高效。例如，如果数据已排序，就可以使用二分查找进行搜索——这比顺序查找快得多。此外，合并两个独立的项目列表也比合并未排序的列表快得多。

排序的方法有很多种。在本章中，我们将讨论两种“简单”方法：*选择排序*和*插入排序*。在第 10 章中，我们将探讨更复杂的排序方法。我们从选择排序开始。

考虑以下存储在 C 语言数组`num`中的数字列表：

![9781430264002_unFig01-01.jpg](img/9781430264002_unFig01-01.jpg)

使用*选择排序*对`num`进行升序排序的过程如下：

**第 1 次**遍历

*   在整个列表中，从位置`0`到`6`找到最小的数字；最小的是`15`，位于位置`4`。
*   交换位置`0`和`4`的数字。结果如下：

![9781430264002_unFig01-02.jpg](img/9781430264002_unFig01-02.jpg)

**第 2 次**遍历

*   在位置`1`到`6`中找到最小的数字；最小的是`33`，位于位置`5`。
*   交换位置`1`和`5`的数字。结果如下：

![9781430264002_unFig01-03.jpg](img/9781430264002_unFig01-03.jpg)

**第 3 次**遍历

*   在位置`2`到`6`中找到最小的数字；最小的是`48`，位于位置`5`。
*   交换位置`2`和`5`的数字。结果如下：

![9781430264002_unFig01-04.jpg](img/9781430264002_unFig01-04.jpg)

**第 4 次**遍历

*   在位置`3`到`6`中找到最小的数字；最小的是`52`，位于位置`6`。
*   交换位置`3`和`6`的数字。结果如下：

![9781430264002_unFig01-05.jpg](img/9781430264002_unFig01-05.jpg)

**第 5 次**遍历

*   在位置`4`到`6`中找到最小的数字；最小的是`57`，位于位置`4`。
*   交换位置`4`和`4`的数字。结果如下：

![9781430264002_unFig01-06.jpg](img/9781430264002_unFig01-06.jpg)

**第 6 次**遍历

*   在位置`5`到`6`中找到最小的数字；最小的是`65`，位于位置`6`。
*   交换位置`5`和`6`的数字。结果如下：

![9781430264002_unFig01-07.jpg](img/9781430264002_unFig01-07.jpg)

现在数组已经完全排序。注意，一旦第 6 大的数字（65）被放置到其最终位置（5），最大的数字（79）就会自动位于最后一个位置（6）。

在这个例子中，我们进行了六次遍历。我们通过让变量`h`从`0`到`5`来计数这些遍历。在每次遍历中，我们从位置`h`到`6`中找到最小的数字。如果最小的数字在位置`s`，我们就交换位置`h`和`s`的数字。

一般来说，对于一个大小为`n`的数组，我们需要进行`n-1`次遍历。在我们的例子中，我们在六次遍历中对七个数字进行了排序。以下是对`num[0..n-1]`进行排序的算法伪代码大纲：

```
        for h = 0 to n - 2
           s = 从 num[h] 到 num[n-1] 中最小数字的位置
           交换 num[h] 和 num[s]
        endfor
```

我们可以使用泛型参数`list`，按如下方式实现该算法：

```
        void selectionSort(int list[], int lo, int hi) {
        //将 list[lo] 到 list[hi] 按升序排序
           int getSmallest(int[], int, int);
           void swap(int[], int, int);
           for (int h = lo; h < hi; h++) {
              int s = getSmallest(list, h, hi);
              swap(list, h, s);
           }
        }
```

`for`循环中的两条语句*可以*替换为：

```
        swap(list, h, getSmallest(list, h, hi));
```

我们可以如下编写`getSmallest`和`swap`：

```
        int getSmallest(int list[], int lo, int hi) {
        //返回 list[lo..hi] 中最小元素的位置
           int small = lo;
           for (int h = lo + 1; h <= hi; h++)
              if (list[h] < list[small]) small = h;
           return small;
        }

void swap(int list[], int i, int j) {
        //交换元素 list[i] 和 list[j]
           int hold = list[i];
           list[i] = list[j];
           list[j] = hold;
        }
```

为了测试`selectionSort`是否正常工作，我们编写程序 P1.1。这里只展示了`main`函数。要完成程序，只需添加`selectionSort`、`getSmallest`和`swap`。

*程序 P1.1*

```
        #include <stdio.h>
        #define MaxNumbers 10
        int main() {
           void selectionSort(int [], int, int);
           int num[MaxNumbers];
           printf("请输入最多 %d 个数字，以 0 结束\n", MaxNumbers);
           int n = 0, v;
           scanf("%d", &v);
           while (v != 0 && n < MaxNumbers) {
              num[n++] = v;
              scanf("%d", &v);
           }
           if (v != 0) {
              printf("输入的数字超过 %d 个\n", MaxNumbers);
              printf("仅使用前 %d 个\n", MaxNumbers);
           }
           //n 个数字存储在 num[0] 到 num[n-1] 中
           selectionSort(num, 0, n-1);
           printf("\n 排序后的数字为\n");
           for (int h = 0; h < n; h++) printf("%d ", num[h]);
           printf("\n");
        }
```

该程序请求最多十个数字（由`MaxNumbers`定义），将它们存储在数组`num`中，调用`selectionSort`，然后打印排序后的列表。

以下是该程序的一个运行示例：

```
请输入最多 10 个数字，以 0 结束
57 48 79 65 15 33 52 0
排序后的数字为
15 33 48 52 57 65 79
```

注意，如果用户输入超过十个数字，程序会识别出来并仅对前十个进行排序。

1.1.1 选择排序分析

要找到*k*个项中的最小值，我们需要进行*k*-1 次比较。在第一次遍历中，我们进行*n*-1 次比较以找到*n*个项中的最小值。在第二次遍历中，我们进行*n*-2 次比较以找到*n*-1 个项中的最小值。依此类推，直到最后一次遍历，我们进行一次比较以找到两个项中较小的那个。一般来说，在第*j*次遍历中，我们进行*n-j*次比较以找到*n-j*+1 个项中的最小值。因此：

```
        总比较次数 = 1 + 2 + ...+ n-1 = ½ n(n-1) » ½ n2
```

我们说选择排序的阶是 O(*n* ^(*2*) )（“大 O *n* 平方”）。在“大 O”表示法中，常数 ½ 并不重要，因为当 *n* 变得非常大时，该常数变得微不足道。

在每次遍历中，我们使用三次赋值来交换两个项。由于我们进行了 *n*-1 次遍历，总共进行了 3(*n-*1) 次赋值。使用“大 O”表示法，我们说赋值次数是 O(*n*)。当 *n* 变大时，常数 3 和 1 并不重要。

如果数据本身有序，选择排序的性能会更好吗？不会。找出答案的一种方法是给它一个已排序的列表，看看它会做什么。如果你仔细研究该算法，你会发现该方法对数据中的顺序不敏感。无论数据如何，它每次都会进行相同次数的比较。

正如我们将看到的，某些排序方法，例如归并排序和快速排序（参见第 6 章和第 10 章），需要额外的数组存储空间来实现。请注意，选择排序是在给定数组中“就地”执行的，不需要额外的存储空间。

作为练习，请修改编程代码，使其能够统计使用选择排序对列表进行排序时进行的比较和赋值次数。

1.2 数组排序：插入排序

考虑与之前相同的数组：

![9781430264002_unFig01-08.jpg](img/9781430264002_unFig01-08.jpg)



现在，把数字想象成桌上的牌，按照它们在数组中出现的顺序一张张拿起。因此，我们先拿起`57`，然后是`48`，接着是`79`，依此类推，直到拿起`52`。不过，每拿起一个新数字时，我们都会将其插入手中，使得手中的数字始终保持有序。

当我们拿起`57`时，手中只有一个数字。我们认为单个数字本身就是有序的。

当我们拿起`48`时，将其插入到`57`之前，于是手中包含以下内容：

```
        48 57
```

当我们拿起`79`时，将其放在`57`之后，于是手中包含以下内容：

```
        48 57 79
```

当我们拿起`65`时，将其放在`57`之后，于是手中包含以下内容：

```
        48 57 65 79
```

此时，已经拿起了四个数字，并且手中的数字是按顺序排列的。

当我们拿起`15`时，将其放在`48`之前，于是手中包含以下内容：

```
        15 48 57 65 79
```

当我们拿起`33`时，将其放在`15`之后，于是手中包含以下内容：

```
        15 33 48 57 65 79
```

最后，当我们拿起`52`时，将其放在`48`之后，于是手中包含以下内容：

```
        15 33 48 52 57 65 79
```

这些数字已按升序排列好。

上述方法展示了*插入排序*背后的思想。数组中的数字将从左到右逐个处理。这相当于从桌上一次拿起一个数字。由于第一个数字本身已排序，我们将从数组的第二个数字开始处理。

当处理到`num[h]`时，我们可以假设`num[0]`到`num[h-1]`已经有序。我们将`num[h]`插入到`num[0]`到`num[h-1]`之间，使得`num[0]`到`num[h]`变为有序。然后继续处理`num[h+1]`。此时，`num[0]`到`num[h]`有序的假设是成立的。

使用插入排序对`num`进行升序排序的过程如下：

**第 1 趟**

*   处理`num[1]`，即`48`。这需要将`48`放置到位，使得前两个数字有序；`num[0]`和`num[1]`现在包含以下内容：

![9781430264002_unFig01-09.jpg](img/9781430264002_unFig01-09.jpg)

数组的其余部分保持不变。

**第 2 趟**

*   处理`num[2]`，即`79`。这需要将`79`放置到位，使得前三个数字有序；`num[0]`到`num[2]`现在包含以下内容：

![9781430264002_unFig01-10.jpg](img/9781430264002_unFig01-10.jpg)

数组的其余部分保持不变。

**第 3 趟**

*   处理`num[3]`，即`65`。这需要将`65`放置到位，使得前四个数字有序；`num[0]`到`num[3]`现在包含以下内容：

![9781430264002_unFig01-11.jpg](img/9781430264002_unFig01-11.jpg)

数组的其余部分保持不变。

**第 4 趟**

*   处理`num[4]`，即`15`。这需要将`15`放置到位，使得前五个数字有序。为简化说明，可以想象将`15`取出并存储在一个简单变量（比如`key`）中，从而在`num[4]`处留下一个“空位”。我们可以将其描绘如下：

![9781430264002_unFig01-12.jpg](img/9781430264002_unFig01-12.jpg)

将`15`插入到正确位置的过程如下：

*   将`15`与`79`比较；`15`更小，因此将`79`移动到位置`4`，位置`3`空出。结果如下：

![9781430264002_unFig01-13.jpg](img/9781430264002_unFig01-13.jpg)

*   将`15`与`65`比较；`15`更小，因此将`65`移动到位置`3`，位置`2`空出。结果如下：

![9781430264002_unFig01-14.jpg](img/9781430264002_unFig01-14.jpg)

*   将`15`与`57`比较；`15`更小，因此将`57`移动到位置`2`，位置`1`空出。结果如下：

![9781430264002_unFig01-15.jpg](img/9781430264002_unFig01-15.jpg)

*   将`15`与`48`比较；`15`更小，因此将`48`移动到位置`1`，位置`0`空出。结果如下：

![9781430264002_unFig01-16.jpg](img/9781430264002_unFig01-16.jpg)



*   没有更多数字可以与`15`进行比较，因此它被插入到位置`0`，结果如下：

![9781430264002_unFig01-17.jpg](img/9781430264002_unFig01-17.jpg)

*   我们可以通过将`15`（`key`）与其左侧的数字进行比较（从最近的一个开始）来表达放置它的逻辑。只要`key`小于某个`k`对应的`num[k]`，我们就将`num[k]`移动到位置`num[k + 1]`，然后继续考虑`num[k-1]`（如果存在的话）。当`k`为`0`时，`num[k-1]`不存在。在这种情况下，过程停止，并将`key`插入到位置`0`。

**第 5 次**遍历

*   处理`num[5]`，即`33`。这涉及放置`33`，使得前六个数字有序。具体操作如下：

*   将`33`存入`key`，使位置`5`空出；
*   将`33`与`79`比较；它更小，因此将`79`移动到位置`5`，使位置`4`空出。
*   将`33`与`65`比较；它更小，因此将`65`移动到位置`4`，使位置`3`空出。
*   将`33`与`57`比较；它更小，因此将`57`移动到位置`3`，使位置`2`空出。
*   将`33`与`48`比较；它更小，因此将`48`移动到位置`2`，使位置`1`空出。
*   将`33`与`15`比较；它更大，因此将`33`插入到位置`1`。结果如下：

![9781430264002_unFig01-18.jpg](img/9781430264002_unFig01-18.jpg)

*   我们可以通过将`33`与其左侧的数字进行比较（从最近的一个开始）来表达放置它的逻辑。只要`key`小于某个`k`对应的`num[k]`，我们就将`num[k]`移动到位置`num[k + 1]`，然后继续考虑`num[k-1]`（如果存在的话）。如果`key`大于或等于某个`k`对应的`num[k]`，则将`key`插入到位置`k+1`。这里，`33`大于`num[0]`，因此被插入到`num[1]`。

**第 6 次**遍历

*   处理`num[6]`，即`52`。这涉及放置`52`，使得前七个（全部）数字有序。具体操作如下：

*   将`52`存入`key`，使位置`6`空出。
*   将`52`与`79`比较；它更小，因此将`79`移动到位置`6`，使位置`5`空出。
*   将`52`与`65`比较；它更小，因此将`65`移动到位置`5`，使位置`4`空出。
*   将`52`与`57`比较；它更小，因此将`57`移动到位置`4`，使位置`3`空出。
*   将`52`与`48`比较；它更大，因此将`52`插入到位置`3`。结果如下：

![9781430264002_unFig01-19.jpg](img/9781430264002_unFig01-19.jpg)

数组现在已完全排序。

以下是使用插入排序对数组`num`的前`n`个元素进行排序的概要：

```
        for h = 1 to n - 1 do
           insert num[h] among num[0] to num[h-1] so that num[0] to num[h] are sorted
        endfor
```

利用这个概要，我们使用参数`list`编写函数`insertionSort`。

```
        void insertionSort(int list[], int n) {
        //sort list[0] to list[n-1] in ascending order
           for (int h = 1; h < n; h++) {
              int key = list[h];
              int k = h - 1; //start comparing with previous item
              while (k >= 0 && key < list[k]) {
                 list[k + 1] = list[k];
                 --k;
              }
              list[k + 1] = key;
           } //end for
        } //end insertionSort
```

`while`语句是排序的核心。它表明，只要我们在数组范围内（`k >= 0`）且当前数字（`key`）小于数组中的数字（`key < list[k]`），我们就将`list[k]`向右移动（`list[k + 1] = list[k]`），并继续向左移动到下一个数字（`--k`）。

当`k`等于`-1`，或者对于某个`k`，`key`大于或等于`list[k]`时，我们退出`while`循环。在这两种情况下，`key`都会被插入到`list[k + 1]`。

如果`k`为`-1`，意味着当前数字小于列表中所有之前的数字，必须插入到`list[0]`。但当`k`为`-1`时，`list[k + 1]`*就是*`list[0]`，因此在这种情况下`key`被正确插入。



该函数按升序排序。若要按降序排序，只需将 `while` 条件中的 `<` 改为 `>` 即可，如下所示：

```
        while (k >= 0 && key > list[k])
```

现在，如果某个键值*更大*，它就会向左移动。

我们编写程序 P1.2 来测试 `insertionSort` 是否能正确工作。此处仅展示 `main` 函数。加上 `insertionSort` 函数后，程序就完整了。

*程序 P1.2*

```
        #include <stdio.h>
        #define MaxNumbers 10
        int main() {
           void insertionSort(int [], int);
           int num[MaxNumbers];
           printf("请输入最多 %d 个数字，以 0 结束\n", MaxNumbers);
           int n = 0, v;
           scanf("%d", &v);
           while (v != 0 && n < MaxNumbers) {
              num[n++] = v;
              scanf("%d", &v);
           }
           if (v != 0) {
              printf("输入的数字超过 %d 个\n", MaxNumbers);
              printf("仅使用前 %d 个\n", MaxNumbers);
           }
           //n 个数字存储在 num[0] 到 num[n-1] 中
           insertionSort(num, n);
           printf("\n 排序后的数字为\n");
           for (int h = 0; h < n; h++) printf("%d ", num[h]);
           printf("\n");
        }
```

该程序要求输入最多十个数字（由 `MaxNumbers` 定义），将它们存储在数组 `num` 中，调用 `insertionSort`，然后打印排序后的列表。

以下是该程序的一次示例运行：

```
请输入最多 10 个数字，以 0 结束
57 48 79 65 15 33 52 0
排序后的数字为
15 33 48 52 57 65 79
```

请注意，如果用户输入超过十个数字，程序会识别出来，并仅对前十个数字进行排序。

我们可以轻松地泛化 `insertionSort`，使其能够对列表的*一部分*进行排序。为了说明这一点，我们重写 `insertionSort`（将其命名为 `insertionSort1`），用于对 `list[lo]` 到 `list[hi]` 进行排序，其中 `lo` 和 `hi` 作为参数传递给函数。

由于元素 `lo` 是第一个元素，我们从 `lo+1` 开始处理元素，直到元素 `hi`。这一点体现在 `for` 语句中。此外，现在的最小下标是 `lo`，而不是 `0`。这一点体现在 `while` 条件 `k >= lo` 中。其他所有内容与之前相同。

```
        void insertionSort1(int list[], int lo, int hi) {
        //按升序排序 list[lo] 到 list[hi]
           for (int h = lo + 1; h <= hi; h++) {
              int key = list[h];
              int k = h - 1; //开始与前一项比较
              while (k >= lo && key < list[k]) {
                 list[k + 1] = list[k];
                 --k;
              }
              list[k + 1] = key;
           } //end for
        } //end insertionSort1
```

1.2.1 插入排序分析

在处理第 *j* 项时，我们可能只需进行一次比较（如果 `num[j]` 大于 `num[j-1]`），也可能需要进行多达 *j*-1 次比较（如果 `num[j]` 小于之前的所有项）。对于随机数据，平均而言，我们预计会进行 ½(*j*-1) 次比较。因此，对 *n* 项进行排序所需的平均总比较次数如下：

![image](img/Equation1-1.jpg)

我们说插入排序的时间复杂度为 O(n²)（“大 O n 平方”）。当 n 变大时，常数 ¼ 并不重要。

每次进行比较时，我们也会进行一次赋值。因此，总赋值次数也是 ¼ n(n-1) ≈ ¼ n²。

我们强调，这是针对随机数据的平均值。与选择排序不同，插入排序的实际性能取决于所提供的数据。如果给定的数组已经排序，插入排序将通过进行 n-1 次比较来快速确定这一点。在这种情况下，它的运行时间为 O(n)。可以预期，数据的有序程度越高，插入排序的性能就越好。

如果给定的数据是降序排列的，插入排序的性能最差，因为每个新数字都必须一直移动到列表的开头。在这种情况下，比较次数为 ½ n(n-1) ≈ ½ n²。赋值次数也是 ½ n(n-1) ≈ ½ n²。

因此，插入排序的比较次数范围从 n-1（最佳）到 ¼ n²（平均）再到 ½ n²（最差）。赋值次数始终与比较次数相同。

与选择排序一样，插入排序的实现不需要额外的数组存储空间。

作为练习，请修改编程代码，使其能够统计使用插入排序对列表进行排序时进行的比较和赋值次数。

1.3 原地插入元素

插入排序利用了向已排序列表中添加新元素并保持列表有序的思想。我们可以将此视为一个独立的问题（与插入排序无关）。具体来说，给定一个从 `list[m]` 到 `list[n]` 的已排序列表，我们想要添加一个新项（例如 `newItem`），使得 `list[m]` 到 `list[n + 1]` 保持有序。

添加一个新项会使列表的大小增加 1。我们假设数组有空间容纳新项。我们编写函数 `insertInPlace` 来解决这个问题。

```
        void insertInPlace(int newItem, int list[], int m, int n) {
        //list[m] 到 list[n] 已排序
        //插入 newItem，使得 list[m] 到 list[n+1] 有序
           int k = n;
           while (k >= m && newItem < list[k]) {
              list[k + 1] = list[k];
              --k;
           }
           list[k + 1] = newItem;
        } //end insertInPlace
```

使用 `insertInPlace`，我们可以重写 `insertionSort`（将其命名为 `insertionSort2`），如下所示：

```
        void insertionSort2(int list[], int lo, int hi) {
        //按升序排序 list[lo] 到 list[hi]
           void insertInPlace(int, int [], int, int);
           for (int h = lo + 1; h <= hi; h++)
              insertInPlace(list[h], list, lo, h - 1);
        } //end insertionSort2
```

1.4 对字符串数组排序

考虑按字母顺序对名称列表进行排序的问题。在 C 语言中，每个名称都存储在一个字符数组中。要存储多个名称，我们需要一个二维字符数组。例如，我们可以像图 1-1 所示那样存储八个名称。

![9781430264002_Fig01-01.jpg](img/9781430264002_Fig01-01.jpg)

图 1-1. 二维字符数组

这样做需要如下声明：

```
        char list[8][15];
```

为了容纳更长的名称，我们可以增加 `15`；为了容纳更多的名称，我们可以增加 `8`。

对 `list` 进行排序的*过程*与对整数数组进行排序基本相同。主要区别在于，比较两个数字时我们使用 `<`，而比较两个名称时必须使用 `strcmp`。在 1.3 节末尾展示的 `insertionSort` 函数中，`while` 条件从：

```
        while (k >= lo && key < list[k])
```

变为以下形式，其中 `key` 现在声明为 `char key[15]`：

```
        while (k >= lo && strcmp(key, list[k]) < 0)    
```

此外，我们现在必须使用 `strcpy`（因为不能对字符串使用 `=`）来将一个名称赋值到另一个位置。以下是完整的函数：

```
        void insertionSort3(int lo, int hi, int max, char list[][max]) {
        //按字母顺序排序 list[lo] 到 list[hi] 中的字符串。
        //最大字符串大小为 max - 1（一个字符被 \0 占用）。
           char key[max];
           for (int h = lo + 1; h <= hi; h++) {
              strcpy(key, list[h]);
              int k = h - 1; //开始与前一项比较
              while (k >= lo && strcmp(key, list[k]) < 0) {
                 strcpy(list[k + 1], list[k]);
                 --k;
              }
              strcpy(list[k + 1], key);
           } //end for
        } //end insertionSort3
```



注意参数列表中 `list`（`char list[][max]`）的声明。与一维数组类似，第一维的大小未指定。第二维的大小通过参数 `max` 指定；`max` 的值将在函数调用时确定。这为我们提供了更大的灵活性，因为可以在运行时指定第二维的大小。

我们编写一个简单的 `main` 例程来测试 `insertionSort3`，如程序 P1.3 所示。

*程序 P1.3*

```
        #include <stdio.h>
        #include <string.h>
        #define MaxNameSize 14
        #define MaxNameBuffer MaxNameSize+1
        #define MaxNames 8
        int main() {
           void insertionSort3(int, int, int max, char [][max]);
           char name[MaxNames][MaxNameBuffer] = {"Taylor, Victor", "Duncan, Denise",
              "Ramdhan, Kamal", "Singh, Krishna", "Ali, Michael",
              "Sawh, Anisa", "Khan, Carol", "Owen, David" };

insertionSort3(0, MaxNames-1, MaxNameBuffer, name);
           printf("\n 排序后的姓名为\n\n");
           for (int h = 0; h < MaxNames; h++) printf("%s\n", name[h]);
        } //end main
```

`name` 的声明使用 图 1-1 中所示的八个姓名对其进行了初始化。运行该程序时，将产生以下输出：

```
排序后的姓名为
Ali, Michael
Duncan, Denise
Khan, Carol
Owen, David
Ramdhan, Kamal
Sawh, Anisa
Singh, Krishna
Taylor, Victor
```

1.5 并行数组排序

将相关信息存储在不同的数组中是很常见的。例如，假设除了 `name` 之外，我们还有一个整数数组 `id`，使得 `id[h]` 是与 `name[h]` 关联的标识号，如 图 1-2 所示。

![9781430264002_Fig01-02.jpg](img/9781430264002_Fig01-02.jpg)

图 1-2. 包含相关信息的两个数组

考虑按字母顺序对姓名进行排序的问题。最后，我们希望每个姓名都对应其正确的 ID 号。因此，例如，排序完成后，`name[0]` 应包含“Ali, Michael”，而 `id[0]` 应包含 `6669`。

为了实现这一点，在排序过程中每次移动一个姓名时，相应的 ID 号也必须移动。由于姓名和 ID 号必须“并行”移动，我们称之为执行*并行排序*或对*并行数组*进行排序。

我们重写 `insertionSort3` 来说明如何对并行数组进行排序。我们只需在移动姓名时添加移动 ID 的代码。我们将其命名为 `parallelSort`。

```
        void parallelSort(int lo, int hi, int max, char list[][max], int id[]) {
        //将 list[lo] 到 list[hi] 中的姓名按字母顺序排序，确保
        //每个姓名与其原始 id 号保持对应。
        //最大字符串大小为 max - 1（一个字符被 \0 占用）。
           char key[max];
           for (int h = lo + 1; h <= hi; h++) {
              strcpy(key, list[h]);
              int m = id[h];        // 提取 id 号
              int k = h - 1;        // 开始与前一项比较
              while (k >= lo && strcmp(key, list[k]) < 0) {
                 strcpy(list[k + 1], list[k]);
                 id[k + 1] = id[k];  // 移动姓名时同时上移 id 号
                 --k;
              }
              strcpy(list[k + 1], key);
              id[k + 1] = m;        // 将 id 号存储在与姓名相同的位置
           } //end for
        } //end parallelSort
```

我们通过编写以下 `main` 例程来测试 `parallelSort`：

```
        #include <stdio.h>
        #include <string.h>
        #define MaxNameSize 14
        #define MaxNameBuffer MaxNameSize+1
        #define MaxNames 8
        int main() {
           void parallelSort(int, int, int max, char [][max], int[]);
           char name[MaxNames][MaxNameBuffer] = {"Taylor, Victor", "Duncan, Denise",
              "Ramdhan, Kamal", "Singh, Krishna", "Ali, Michael",
              "Sawh, Anisa", "Khan, Carol", "Owen, David" };
           int id[MaxNames] = {3050,2795,4455,7824,6669,5000,5464,6050};

parallelSort(0, MaxNames-1, MaxNameBuffer, name, id);
           printf("\n 排序后的姓名和 ID 为\n\n");
           for (int h = 0; h < MaxNames; h++) printf("%-18s %d\n", name[h], id[h]);
        } //end main
```

运行时，它会产生以下输出：

```
排序后的姓名和 ID 为
Ali, Michael      6669
Duncan, Denise    2795
Khan, Carol       5464
Owen, David       6050
Ramdhan, Kamal    4455
Sawh, Anisa       5000
Singh, Krishna    7824
Taylor, Victor    3050
```

1.6 二分查找

*二分查找*是一种在项目列表中快速查找指定项的方法，*前提是列表已排序*（升序或降序）。为了说明该方法，考虑一个包含 13 个数字的列表，按升序排序并存储在数组 `num[0..12]` 中。

![9781430264002_unFig01-20.jpg](img/9781430264002_unFig01-20.jpg)

假设我们要搜索 `66`。搜索过程如下：

1.  首先，找到列表中的中间项。这是位置 `6` 处的 `56`。我们将 `66` 与 `56` 进行比较。由于 `66` 更大，我们知道如果 `66` 在列表中，它*必须*在位置 `6` *之后*，因为数字是按升序排列的。下一步，我们将搜索范围限制在位置 `7` 到 `12`。
2.  接下来，找到位置 `7` 到 `12` 的中间项。在这种情况下，我们可以选择项目 `9` 或项目 `10`。我们将编写的算法会选择项目 `9`，即 `78`。
3.  我们将 `66` 与 `78` 进行比较。由于 `66` 更小，我们知道如果 `66` 在列表中，它*必须*在位置 `9` *之前*，因为数字是按升序排列的。下一步，我们将搜索范围限制在位置 `7` 到 `8`。
4.  接下来，找到位置 `7` 到 `8` 的中间项。在这种情况下，我们可以选择项目 `7` 或项目 `8`。我们将编写的算法会选择项目 `7`，即 `66`。
5.  我们将 `66` 与 `66` 进行比较。由于它们相同，我们的搜索成功结束，在位置 `7` 找到了所需项。

假设我们要搜索 `70`。搜索将按上述步骤进行，直到我们将 `70` 与 `66`（在位置 `7`）进行比较。

1.  由于 `70` 更大，我们知道如果 `70` 在列表中，它*必须*在位置 `7` *之后*，因为数字是按升序排列的。下一步，我们将搜索范围限制在位置 `8` 到 `8`。这只是一个位置。
2.  我们将 `70` 与项目 `8`（即 `72`）进行比较。由于 `70` 更小，我们知道如果 `70` 在列表中，它*必须*在位置 `8` *之前*。由于它不能同时在位置 `7` *之后*和位置 `8` *之前*，我们得出结论它不在列表中。

在搜索的每个阶段，我们将搜索范围限制在列表的某个部分。让我们使用变量 `lo` 和 `hi` 作为定义此部分的下标。换句话说，我们的搜索将限制在 `num[lo]` 到 `num[hi]`。

最初，我们希望搜索整个列表，因此在此示例中，我们将 `lo` 设置为 `0`，将 `hi` 设置为 `12`。

我们如何找到中间项的下标？我们将使用以下计算：

```
        mid = (lo + hi) / 2;
```

由于将执行整数除法，因此任何小数部分都将被丢弃。例如，当 `lo` 为 `0` 且 `hi` 为 `12` 时，`mid` 变为 `6`；当 `lo` 为 `7` 且 `hi` 为 `12` 时，`mid` 变为 `9`；当 `lo` 为 `7` 且 `hi` 为 `8` 时，`mid` 变为 `7`。



只要 `lo` 小于或等于 `hi`，它们就定义了列表中一个非空的部分用于搜索。当 `lo` 等于 `hi` 时，它们定义了一个待搜索的单个元素。如果 `lo` 变得大于 `hi`，则意味着我们已经搜索了整个列表，但未找到该元素。

基于这些思路，我们现在可以编写一个函数 `binarySearch`。为了更通用，我们将这样编写它：调用例程可以指定它希望搜索数组的哪个部分来查找元素。

因此，必须向该函数提供待搜索的元素（`key`）、数组（`list`）、搜索的起始位置（`lo`）和搜索的结束位置（`hi`）。例如，要在前面所示的数组 `num` 中搜索数字 `66`，我们可以发出调用 `binarySearch(66, num, 0, 12)`。

该函数必须告知我们搜索的结果。如果找到元素，函数将返回其位置。如果未找到，则返回 `-1`。

```
        int binarySearch(int key, int list[], int lo, int hi) {
        // 从 list[lo] 到 list[hi] 搜索 key
        // 如果找到，返回其位置；否则，返回 -1
           while (lo <= hi) {
              int mid = (lo + hi) / 2;
              if (key == list[mid]) return mid; // 找到
              if (key < list[mid]) hi = mid - 1;
              else lo = mid + 1;
           }
           return -1; // lo 和 hi 已交错；key 未找到
        } // 结束 binarySearch
```

如果 `item` 包含一个待搜索的数字，我们可以编写如下代码：

```
        int ans = binarySearch(item, num, 0, 12);
        if (ans == -1) printf(“%d not found\n”, item);
        else printf(“%d found in location %d\n”, item, ans);
```

如果我们想从位置 `i` 到 `j` 搜索 `item`，可以编写以下代码：

```
        int ans = binarySearch(item, num, i, j);
```

1.7 搜索字符串数组

我们可以使用与搜索整数数组相同的技术来搜索已排序的字符串数组（例如，按字母顺序排列的名称）。主要区别在于数组的声明以及使用 `strcmp` 而不是 `==` 或 `<` 来比较两个字符串。以下是 `binarySearch` 的字符串版本：

```
        int binarySearch(int lo, int hi, char key[], int max, char list[][max]) {
        // 从 list[lo] 到 list[hi] 搜索 key
        // 如果找到，返回其位置；否则，返回 -1
           while (lo <= hi) {
              int mid = (lo + hi) / 2;
              int cmp = strcmp(key, list[mid]);
              if (cmp == 0) return mid; // 找到
              if (cmp < 0) hi = mid - 1;
              else lo = mid + 1;
           }
           return -1; // lo 和 hi 已交错；key 未找到
        } // 结束 binarySearch
```

该函数可以通过程序 P1.4 中所示的 `main` 函数进行测试。

*程序 P1.4*

```
        #include <stdio.h>
        #include <string.h>
        #define MaxNameSize 14
        #define MaxNameBuffer MaxNameSize+1
        #define MaxNames 8
        int main () {
           int binarySearch(int, int, char [], int max, char [][max]);
           int n;
           char name[MaxNames][MaxNameBuffer] = {"Ali, Michael","Duncan, Denise",
              "Khan, Carol","Owen, David", "Ramdhan, Kamal",
              "Sawh, Anisa", "Singh, Krishna", "Taylor, Victor"};
           n = binarySearch(0, 7, "Ali, Michael", MaxNameBuffer, name);
           printf("%d\n", n);  // 将打印 0，即 Ali, Michael 的位置
           n = binarySearch(0, 7, "Taylor, Victor", MaxNameBuffer, name);
           printf("%d\n", n); // 将打印 7，即 Taylor, Victor 的位置
           n = binarySearch(0, 7, "Owen, David", MaxNameBuffer, name);
           printf("%d\n", n); // 将打印 3，即 Owen, David 的位置
           n = binarySearch(4, 7, "Owen, David", MaxNameBuffer, name);
           printf("%d\n", n); // 将打印 -1，因为 Owen, David 不在位置 4 到 7 中
           n = binarySearch(0, 7, "Sandy, Cindy", MaxNameBuffer, name);
           printf("%d\n", n); // 将打印 -1，因为 Sandy, Cindy 不在列表中
        } // 结束 main
```

这将按字母顺序设置数组 `name` 中的名称。然后，它使用各种名称调用 `binarySearch`，并打印每次搜索的结果。

有人可能会想，像这样的调用会发生什么：

```
        n = binarySearch(5, 10, MaxNameBuffer, "Sawh, Anisa", name);
```

这里，我们告诉 `binarySearch` 在给定数组的位置 5 到 10 中查找 "Sawh, Anisa"。然而，数组中的位置 8 到 10 并不存在。搜索结果将是不可预测的。程序可能会崩溃或返回错误的结果。调用程序有责任确保使用有效参数调用 `binarySearch`（或任何其他函数）。

1.8 示例：词频统计

让我们编写一个程序来阅读一段英文文章，并统计每个单词出现的次数。输出包括按字母顺序排列的单词列表及其频率。

我们可以使用以下大纲来开发我们的程序：

```
        while 有输入
           获取一个单词
           搜索该单词
           if 单词在表中
              将其计数加 1
           else
              将单词添加到表中
              将其计数设置为 1
           endif
        endwhile
        打印表
```

这是一个典型的“搜索并插入”场景。我们在已存储的单词中搜索下一个单词。如果搜索成功，我们只需增加其计数。如果搜索失败，则将单词放入表中，并将其计数设置为 1。

这里的一个主要设计决策是如何搜索表，而这又取决于新单词插入表中的位置和方式。以下是两种可能性：

1.  新单词插入表中下一个空闲位置。这意味着必须使用顺序搜索来查找传入的单词，因为单词不会按任何特定顺序排列。这种方法具有简单和易于插入的优点，但随着表中单词增多，搜索时间会变长。
2.  新单词以始终按字母顺序排列的方式插入表中。这可能涉及移动已存储的单词，以便将新单词插入到正确的位置。然而，由于表是有序的，可以使用二分搜索来查找传入的单词。

对于 (2)，搜索更快，但插入比 (1) 慢。由于通常情况下，搜索比插入更频繁，因此 (2) 可能更可取。

(2) 的另一个优点是，最后单词将已经按字母顺序排列，无需再进行排序。如果使用 (1)，则需要排序才能获得字母顺序。



我们将采用(2)中的方法来编写程序。完整的程序如程序 P1.5 所示。

*程序 P1.5*

```
        #include <stdio.h>
        #include <string.h>
        #include <ctype.h>
        #include <stdlib.h>
        #define MaxWords 50
        #define MaxLength 10
        #define MaxWordBuffer MaxLength+1
        int main() {
           int getWord(FILE *, char[]);
           int binarySearch(int, int, char [], int max, char [][max]);
           void addToList(char[], int max, char [][max], int[], int, int);
           void printResults(FILE *, int max, char [][max], int[], int);
           char wordList[MaxWords][MaxWordBuffer], word[MaxWordBuffer];
           int frequency[MaxWords], numWords = 0;

FILE * in = fopen("passage.txt", "r");
           if (in == NULL){
              printf("Cannot find file\n");
              exit(1);
           }

FILE * out = fopen("output.txt", "w");
           if (out == NULL){
              printf("Cannot create output file\n");
              exit(2);
           }

for (int h = 0; h < MaxWords; h++) frequency[h] = 0;

while (getWord(in, word) != 0) {
              int loc = binarySearch (0, numWords-1, word, MaxWordBuffer, wordList);
              if (strcmp(word, wordList[loc]) == 0) ++frequency[loc]; //word found
              else //this is a new word
                 if (numWords < MaxWords) { //if table is not full
                    addToList(word, MaxWordBuffer, wordList, frequency, loc, numWords-1);
                    ++numWords;
                 }
                 else fprintf(out, "'%s' not added to table\n", word);
           }
           printResults(out, MaxWordBuffer, wordList, frequency, numWords);
                } // end main

int getWord(FILE * in, char str[]) {
        // stores the next word, if any, in str; word is converted to lowercase
        // returns 1 if a word is found; 0, otherwise
           char ch;
           int n = 0;
           // read over white space
           while (!isalpha(ch = getc(in)) && ch != EOF) ; //empty while body
           if (ch == EOF) return 0;
           str[n++] = tolower(ch);
           while (isalpha(ch = getc(in)) && ch != EOF)
              if (n < MaxLength) str[n++] = tolower(ch);
           str[n] = '\0';
           return 1;
        } // end getWord

int binarySearch(int lo, int hi, char key[], int max, char list[][max]) {
        //search for key from list[lo] to list[hi]
        //if found, return its location;
        //if not found, return the location in which it should be inserted
        //the calling program will check the location to determine if found
           while (lo <= hi) {
              int mid = (lo + hi) / 2;
              int cmp = strcmp(key, list[mid]);
              if (cmp == 0) return mid; // found
              if (cmp < 0) hi = mid - 1;
              else lo = mid + 1;
           }
           return lo; //not found; should be inserted in location lo
        } //end binarySearch

void addToList(char item[], int max, char list[][max], int freq[], int p, int n) {
        //adds item in position list[p]; sets freq[p] to 1
        //shifts list[n] down to list[p] to the right
           for (int h = n; h >= p; h--) {
              strcpy(list[h+1], list[h]);
              freq[h+1] = freq[h];
           }
           strcpy(list[p], item);
           freq[p] = 1;
        } //end addToList

void printResults(FILE *out, int max, char list[][max], int freq[], int n) {
           fprintf(out, "\nWords        Frequency\n\n");
           for (int h = 0; h < n; h++)
              fprintf(out, "%-15s %2d\n", list[h], freq[h]);
        } //end printResults
```

当使用以下数据运行程序 P1.5 时，它产生了如下输出：

```
        The quick brown fox jumps over the lazy dog. Congratulations!
        If the quick brown fox jumped over the lazy dog then
        Why did the quick brown fox jump over the lazy dog?
        To recuperate!
```

以下是输出结果：

```
Words       Frequency
brown           3
congratula      1
did             1
dog             3
fox             3
if              1
jump            1
jumped          1
jumps           1
lazy            3
over            3
quick           3
recuperate      1
the             6
then            1
to              1
why             1
```

以下是对程序 P1.5 的注释：

*   出于我们的目的，我们假设单词以字母开头且仅由字母组成。如果你想包含其他字符（例如连字符或撇号），只需修改`getWord`函数即可。
*   `MaxWords`表示支持的最大不同单词数量。为了测试程序，我们将其值设为`50`。如果文章中的不同单词数量超过`MaxWords`（例如 50），则第 50 个之后的单词会被读取但不会存储，并会打印一条相应消息。但是，如果已存储的单词再次出现，其计数会增加。
*   `MaxLength`（测试时使用`10`）表示单词的最大长度。字符串使用`MaxLength+1`（定义为`MaxWordBuffer`）声明，以容纳必须在每个字符串末尾添加的`\0`。
*   `main`函数检查输入文件是否存在以及输出文件能否创建。接着，它将频率计数初始化为`0`。然后，它根据第 1.8 节开头所示的概要处理文章中的单词。
*   `getWord`函数读取输入文件，并将找到的下一个单词存储在其字符串参数中。如果找到单词则返回`1`，否则返回`0`。如果单词长度超过`MaxLength`，则仅存储前`MaxLength`个字母；其余部分被读取并丢弃。例如，使用单词长度`10`时，`congratulations`会被截断为`congratula`。
*   所有单词都被转换为小写，以便例如`The`和`the`被视为同一个单词。
*   `binarySearch`函数的编写方式为：如果找到单词，则返回其位置。如果未找到单词，则返回它*应该*被插入的位置。`addToList`函数接收插入新单词的位置。该位置及其右侧的单词会向右移动一个位置，以便为新单词腾出空间。
*   在声明*函数原型*时，某些编译器允许将二维数组参数声明为`char [][]`，而不指定任何维度的尺寸。其他编译器则要求*必须*指定第二维的尺寸。指定第二维的尺寸应该适用于所有编译器。在我们的程序中，我们使用参数`max`来指定第二维的尺寸，该值将在函数调用时提供。

1.9 合并有序列表

合并是将两个或多个有序列表组合成一个有序列表的过程。例如，给定两个数字列表`A`和`B`，如下所示：

```
        A: 21 28 35 40 61 75
        B: 16 25 47 54
```

它们可以组合成一个有序列表`C`，如下所示：

```
        C: 16 21 25 28 35 40 47 54 61 75
```

列表`C`包含来自列表`A`和`B`的所有数字。如何执行合并？

一种思考方式是，假设给定列表中的数字存储在卡片上，每张卡片一个数字，卡片面朝上放在桌子上，最小的数字在最上面。我们可以将列表`A`和`B`想象如下：

```
        21    16
        28    25
        35    47
        40    54

```

我们查看最上面的两张卡片，`21`和`16`。较小的数字`16`被移除并放入`C`中。这暴露了数字`25`。

现在最上面的两张卡片是`21`和`25`。较小的数字`21`被移除并添加到`C`中，`C`现在包含`16 21`。这暴露了数字`28`。

现在最上面的两张卡片是`28`和`25`。较小的数字`25`被移除并添加到`C`中，`C`现在包含`16 21 25`。这暴露了数字`47`。



现在最上面的两张牌是 `28` 和 `47`。较小的 `28` 被移除并添加到 `C` 中，此时 `C` 包含 `16 21 25 28`。这暴露了数字 `35`。

现在最上面的两张牌是 `35` 和 `47`。较小的 `35` 被移除并添加到 `C` 中，此时 `C` 包含 `16 21 25 28 35`。这暴露了数字 `40`。

现在最上面的两张牌是 `40` 和 `47`。较小的 `40` 被移除并添加到 `C` 中，此时 `C` 包含 `16 21 25 28 35 40`。这暴露了数字 `61`。

现在最上面的两张牌是 `61` 和 `47`。较小的 `47` 被移除并添加到 `C` 中，此时 `C` 包含 `16 21 25 28 35 40 47`。这暴露了数字 `54`。

现在最上面的两张牌是 `61` 和 `54`。较小的 `54` 被移除并添加到 `C` 中，此时 `C` 包含 `16 21 25 28 35 40 47 54`。列表 `B` 中已没有更多数字。

我们将 `A` 中剩余的元素（`61 75`）复制到 `C`，此时 `C` 包含以下内容：

```
        16 21 25 28 35 40 47 54 61 75
```

合并现已完成。

在合并的每一步中，我们比较 `A` 中剩余的最小数字和 `B` 中剩余的最小数字。其中较小的数字被添加到 `C` 中。如果较小的数字来自 `A`，我们就移动到 `A` 中的下一个数字；如果较小的数字来自 `B`，我们就移动到 `B` 中的下一个数字。

重复此过程，直到 `A` 或 `B` 中的所有数字都被使用完毕。如果 `A` 中的所有数字都已使用，则将 `B` 中剩余的数字添加到 `C`。如果 `B` 中的所有数字都已使用，则将 `A` 中剩余的数字添加到 `C`。

我们可以将合并的逻辑表达如下：

```
        while (A 和 B 中都至少还有一个数字) {
           if (A 中最小的数字 < B 中最小的数字)
              add smallest in A to C
              move on to next number in A
           else
              add smallest in B to C
              move on to next number in B
           endif
        }
        if (A 已结束) add remaining numbers in B to C
        else add remaining numbers in A to C
```

1.9.1 实现合并

假设数组 `A` 包含 *m* 个数字，存储在 `A[0]` 到 `A[m-1]` 中，数组 `B` 包含 *n* 个数字，存储在 `B[0]` 到 `B[n-1]` 中。假设这些数字按升序存储。我们希望将 `A` 和 `B` 中的数字合并到另一个数组 `C` 中，使得 `C[0]` 到 `C[m+n-1]` 包含 `A` 和 `B` 中所有按升序排序的数字。

我们将使用整数变量 `i`、`j` 和 `k` 分别作为数组 `A`、`B` 和 `C` 的下标。在数组中“移动到下一个位置”可以通过将下标变量加 `1` 来实现。我们可以用以下代码实现合并：

```
        i = 0;      //i 指向 A 中的第一个（最小的）数字
        j = 0;      //j 指向 B 中的第一个（最小的）数字
        k = -1;     //k 将在存储数字到 C[k] 之前递增
        while (i < m && j < n) {
           if (A[i] < B[j]) C[++k] = A[i++];
           else C[++k] = B[j++];
        }
        if (i == m) //将 B[j] 到 B[n-1] 复制到 C
           for ( ; j < n; j++) C[++k] = B[j];
        else        // j == n, 将 A[i] 到 A[m-1] 复制到 C
           for ( ; i < m; i++) C[++k] = A[i];
```

程序 P1.6 展示了一个简单的 `main` 函数，用于测试上述逻辑。我们将合并写成一个函数，该函数接收参数 `A`、`m`、`B`、`n` 和 `C`，执行合并并返回 `C` 中的元素个数 `m + n`。运行时，程序会打印 `C` 的内容，如下所示：

```
        16 21 25 28 35 40 47 54 61 75
```

*程序 P1.6*

```
        #include <stdio.h>
        int main () {
           int merge(int[], int, int[], int, int[]);
           int A[] = {21, 28, 35, 40, 61, 75};
           int B[] = {16, 25, 47, 54};
           int C[20];
           int n = merge(A, 6 , B, 4, C);
           for (int h = 0; h < n; h++) printf("%d ", C[h]);
           printf("\n\n");
        } //end main

int merge(int A[], int m, int B[], int n, int C[]) {
           int i = 0;  //i 指向 A 中的第一个（最小的）数字
           int j = 0;  //j 指向 B 中的第一个（最小的）数字
           int k = -1; //k 将在存储数字到 C[k] 之前递增
           while (i < m && j < n) {
              if (A[i] < B[j]) C[++k] = A[i++];
              else C[++k] = B[j++];
           }
           if (i == m) ///将 B[j] 到 B[n-1] 复制到 C
              for ( ; j < n; j++) C[++k] = B[j];
           else // j == n, 将 A[i] 到 A[m-1] 复制到 C
              for ( ; i < m; i++) C[++k] = A[i];
           return m + n;
        } //end merge
```

有趣的是，我们也可以按如下方式实现 `merge`：

```
        int merge(int A[], int m, int B[], int n, int C[]) {
           int i = 0;  //i 指向 A 中的第一个（最小的）数字
           int j = 0;  //j 指向 B 中的第一个（最小的）数字
           int k = -1; //k 将在存储数字到 C[k] 之前递增
           while (i < m || j < n) {
              if (i == m) C[++k] = B[j++];
              else if (j == n) C[++k] = A[i++];
              else if (A[i] < B[j]) C[++k] = A[i++];
              else C[++k] = B[j++];
           }
           return m + n;
        } //end merge
```

`while` 循环表达了以下逻辑：只要 `A` *或* `B` 中至少还有一个元素需要处理，我们就进入循环。如果 `A` 已处理完毕（`i == m`），则从 `B` 复制一个元素到 `C`。如果 `B` 已处理完毕（`j == n`），则从 `A` 复制一个元素到 `C`。否则，将 `A[i]` 和 `B[j]` 中较小的那个复制到 `C`。每次从某个数组复制元素时，我们都会将该数组的下标加 1。

虽然前一个版本以直接的方式实现了合并，但可以说这个版本稍微简洁一些。

练习 1

1.  对十位流行艺术家进行了一项调查。每个人通过指定艺术家的编号（从 `1` 到 `10` 的值）来投票。每位投票者可以为他们选择的艺术家投一票。投票记录为从 `1` 到 `10` 的数字。投票者人数事先未知，但投票以投票 `0` 终止。任何不是 `1` 到 `10` 的数字的投票均为废票。文件 `votes.txt` 包含候选人的姓名。第一个姓名被视为候选人 1，第二个为候选人 2，依此类推。姓名后面跟着投票。编写一个程序来读取数据并评估调查结果。

按艺术家姓名的字母顺序和得票数顺序（得票最多的在前）打印结果。将所有输出打印到文件 `results.txt` 中。



2.  编写一个程序，将姓名和电话号码读入两个数组。输入一个姓名，然后打印该人的电话号码。使用二分查找来搜索姓名。
3.  编写一个程序，将英语单词及其对应的西班牙语单词读入两个数组。要求用户输入几个英语单词。对于每个单词，打印对应的西班牙语单词。选择一个合适的数据结束标记。使用二分查找搜索输入的单词。修改程序，使用户输入的是西班牙语单词。
4.  一组 *n* 个数字（不一定互异）的*中位数*是通过将数字按顺序排列并取中间位置的数字得到的。如果 *n* 是奇数，则存在唯一的中间数字。如果 *n* 是偶数，则中位数是中间两个值的平均值。编写一个程序，读取一组 *n* 个正整数（假设 *n* < 100）并打印它们的中位数；*n* 未给出，但 `0` 表示数据结束。
5.  一组 *n* 个数字的*众数*是出现频率最高的数字。例如，`7 3 8 5 7 3 1 3 4 8 9` 的众数是 `3`。编写一个程序，读取一组 *n* 个正整数（假设 *n* < 100）并打印它们的众数；*n* 未给出，但 `0` 表示数据结束。
6.  数组 `chosen` 包含 *n* 个互异的整数，排列顺序任意。另一个数组 `winners` 包含 *m* 个互异的整数，按*升序*排列。编写代码来确定 `chosen` 中有多少数字出现在 `winners` 中。
7.  一次多选题考试包含 20 个问题。每个问题有 5 个选项，标记为 *A、B、C、D 和 E*。数据的第一行包含前 20 个*连续*字符位置上的 20 个问题的正确答案，例如：

```
    BECDCBAADEBACBAEDDBE
    ```

随后的每一行包含一个考生的答案。一行数据包含一个考生编号（整数），后跟一个或多个空格，再后跟该考生在接下来的 20 个*连续*字符位置上给出的 20 个答案。如果考生未回答某个特定问题，则使用 `X`。你可以假设所有数据都是有效的，并存储在名为 `exam.dat` 的文件中。以下是一个示例行：

```
            4325   BECDCBAXDEBACCAEDXBE
    ```

最多有 100 名考生。一行包含“考生编号” `0` 仅表示数据结束。

问题的得分规则如下——正确答案：4 分；错误答案：-1 分；未作答：0 分。

编写一个程序来处理数据并打印一份报告，报告内容包括考生编号和该考生获得的总分，*按考生编号升序排列*。最后，打印考生获得的平均分。

8.  `A` 是一个按降序排序的数组。`B` 是一个按降序排序的数组。将 `A` 和 `B` 合并到 `C` 中，使得 `C` 按*降序*排列。
9.  `A` 是一个按降序排序的数组。`B` 是一个按降序排序的数组。将 `A` 和 `B` 合并到 `C` 中，使得 `C` 按*升序*排列。
10.  `A` 是一个按升序排序的数组。`B` 是一个按降序排序的数组。将 `A` 和 `B` 合并到 `C` 中，使得 `C` 按*升序*排列。
11.  数组 A 包含的整数先递增后递减，例如：

![9781430264002_unFig01-21.jpg](img/9781430264002_unFig01-21.jpg)

不知道数字从哪一点开始递减。编写高效的代码，将 A 中的数字复制到另一个数组 B 中，使得 B 按升序排序。你的代码必须利用 A 中数字的排列方式。

12.  如果可以通过重新排列一个单词的所有字母来形成另一个单词，则这两个单词互为变位词，例如：section, notices。编写一个程序，读取两个单词并判断它们是否为变位词。

编写另一个程序，读取一个单词列表，并找出所有单词集合，使得集合内的单词互为变位词。

