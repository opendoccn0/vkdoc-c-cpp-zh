# 4. 算法

前一章讨论了标准库提供的用于存储数据的容器。与此正交的是，库还提供了大量算法来处理这些数据或其他数据。算法独立于容器：它们仅基于迭代器完成工作，因此只要提供了合适的迭代器，就可以在任何元素范围上执行。

本章首先简要定义输入/输出迭代器，然后按功能分类详细概述所有可用的算法。本章最后讨论迭代器适配器。

## 输入和输出迭代器

前一章简要解释了容器提供的不同迭代器类别：前向迭代器、双向迭代器和随机访问迭代器。在算法上下文中还使用了另外两种迭代器类别，它们的要求比其他三种更低。本质上：

*   *输入迭代器*：必须可解引用以读取元素。除此之外，只需要 `++`、`==` 和 `!=` 运算符。
*   *输出迭代器*：只需要 `++` 运算符，但解引用后必须能够向它们写入元素。

对于两者而言，它们只需提供单次遍历访问即可。也就是说，一旦递增，它们原则上可能会使所有先前的副本失效。如第 3 章所述，这两个类别也提供了两个相应的迭代器标签：`std::input_iterator_tag` 和 `output_iterator_tag`。

标准容器返回的所有迭代器以及指向 C 风格数组的指针都是有效的输入迭代器。只要它们不指向 `const` 元素，它们也是有效的输出迭代器。

## 通用指南

首先也是最重要的：尽可能使用标准算法而不是自己编写的循环，因为它们通常更高效且不易出错。此外，尤其是在引入 lambda 表达式之后，使用算法通常能产生更短、更易读、不言自明的代码。

然而，每当容器提供了与算法等效的特化成员函数时（参见第 3 章），这些成员函数效率更高，因此应优先于通用算法使用。在接下来的算法描述中，我们始终会列出这些替代方案。

我们其余的指南涉及通常传递给算法的两类参数：迭代器，更具体地说是这些迭代器指向的*元素*，以及类似函数的*可调用对象*。

### 算法参数

许多算法会移动或交换元素。如果没有合适的移动和/或交换函数，这些算法将退而求其次使用复制。因此，为了获得最佳性能，您应始终考虑为非平凡的自定义数据类型实现专门的移动和/或交换函数（当然，除非隐式生成的成员已足够：记住零规则！）。标准库提供的类型在适当的地方始终提供移动和交换函数。有关移动语义和交换函数的更多信息，请参阅第 2 章。

大多数算法还接受一个或多个`可调用对象`——通常是下一节定义的一元或二元操作或谓词。此类可调用对象可以是 lambda 表达式、函数指针或函数对象（函数对象在第 2 章中讨论）。对于大多数算法，适用以下限制：

*   可调用对象不允许通过它们作为输入参数接收的引用来修改任何元素。
*   算法通常可以随意复制它们接收的可调用对象。因此，传递所谓的`有状态函数对象`可能并不总是按预期工作：每当函数运算符更新成员变量时，它可能正在更新原始函数对象的某个*副本*的状态。一种解决方案是在将此类函数对象传递给算法之前，将其包装在 `std::reference_wrapper` 中（参见第 2 章）。

唯一不适用这些限制的算法是 `for_each()` 和 `for_each_n()`：正如后面所述，这些算法允许其可调用对象更新元素，并且保证从不复制其可调用对象（除非使用了并行执行，这将在本章末尾介绍）。

## 术语

在算法的定义中，以下术语和缩写用于类型：

*   *Function*：`可调用对象`——即 lambda 表达式、函数对象或函数指针。
*   *InIt, OutIt, FwIt, BidIt, RanIt*：输入、输出、前向、双向或随机访问迭代器。
*   *UnaOp, BinOp*：一元或二元操作——即接受一个或两个参数的可调用对象。
*   *UnaPred, BinPred*：一元或二元谓词，谓词是返回布尔值的操作。
*   *Size*：表示大小的类型——例如，元素的数量。
*   *DiffType*：表示两个迭代器之间距离的类型。
*   *T*：元素类型。
*   *Compare*：用于比较元素的函数对象。如果未指定，则使用 `operator<`。该函数对象接受两个参数，如果第一个参数小于第二个参数则返回 `true`，否则返回 `false`。强加的排序必须是严格弱排序，就像默认的 `operator<` 一样。

## 算法 `<algorithm>`

本节概述 `<algorithm>` 头文件中所有可用的算法，并根据功能组织成子节。其他头文件提供的算法将在后续章节中列出。

### 对范围应用函数

*   对范围 `[first, last)` 中的每个元素调用给定的`一元函数`，并返回 `std::move(function)`。该函数通过解引用输入范围的迭代器来调用。它通常是一个 `void` 函数（尽管不一定是：返回值会被忽略），并且允许修改作为输入参数接收的元素。`for_each()` 不会复制 `function`。
*   请注意，当顺序遍历整个容器或 C 风格数组时，基于范围的 `for` 循环更为方便。`std::for_each()` 主要用于对子范围或并行地对所有元素应用函数（参见本章后续内容）。

```
Function for_each(InIt first, InIt last, Function function)
```

![../images/417649_2_En_4_Chapter/417649_2_En_4_Figa_HTML.png]
*   与 `for_each()` 类似，区别在于它操作的范围是 `[first, first + n)`，并返回结束迭代器 `first + n`。
*   转换范围 `[first1, last1)` 中的所有元素，并将结果存储在以 `target` 开头的范围中。输出迭代器 `target` 允许等于 `first1` 或 `first2`，以执行原地转换。对于第一个版本，对每个元素调用一元操作。对于第二个版本，对两个输入范围中对应的元素执行二元操作。设 *length* = `(last1 - first1)`，则二元操作在 `(*(first1 +` *n*`), *(first2 +` *n*`))` 对上执行，其中 0 ≤ *n* < *length*。两个版本都按顺序将这些调用的返回值写入目标范围。与 `for_each()` 和 `for_each_n()` 不同，给定的 `operation` 不允许修改作为输入参数接收的元素。两个版本都返回目标范围的结束迭代器，即 `(target +` *length*`)`。

```
OutIt transform(InIt first1, InIt last1, OutIt target, UnaOp operation)
OutIt transform(InIt1 first1, InIt1 last1, InIt2 first2,
OutIt target, BinOp operation)
```

#### 示例
以下示例首先使用 `transform()` 通过 lambda 表达式将 `vector` 中的所有元素加倍，然后再次使用标准函数对象对元素取反。接着，它使用 `for_each()` 将所有数字递增。最后，它使用 `for_each_n()` 将所有元素输出到控制台。此代码片段还需要包含 `<functional>` 以使用 `std::negate`：

```
std::vector<int> vec{ 1,2,3,4,5,6 };
std::transform(cbegin(vec), cend(vec), begin(vec),
    [](const auto& element) { return element * 2; });
std::transform(cbegin(vec), cend(vec), begin(vec), std::negate<>());
std::for_each(begin(vec), end(vec), [](int& i) { i += 1; });
std::for_each_n(cbegin(vec), size(vec),
    [](const auto& element) { std::cout << element << " "; });
```

输出如下：

```
-1 -3 -5 -7 -9 -11
```

### 检查元素是否存在

*   如果范围 `[first, last)` 中的所有元素、没有元素或至少有一个元素满足一元 `predicate`，则分别返回 `true`。如果范围为空，则 `all_of()` 和 `none_of()` 返回 `true`，而 `any_of()` 返回 `false`。

```
bool all_of(InIt first, InIt last, UnaPred predicate)
bool none_of(InIt first, InIt last, UnaPred predicate)
bool any_of(InIt first, InIt last, UnaPred predicate)
```

*   返回范围 `[first, last)` 中等于给定 `value` 或满足一元 `predicate` 的元素数量。
    *[替代方案：所有关联容器都有一个 `count()` 成员。]*

```
DiffType count(InIt first, InIt last, const T& value)
DiffType count_if(InIt first, InIt last, UnaPred predicate)
```

#### 示例
以下示例演示了使用 `all_of()` 检查所有元素是否均为偶数：
![../images/417649_2_En_4_Chapter/417649_2_En_4_Figb_HTML.png](img/417649_2_En_4_Figb_HTML.png)

### 查找元素

本节中的算法在范围内搜索满足某个条件的第一个元素。要获取满足此类条件的所有元素而不仅仅是单个元素，你可以改用 `std::copy_if()`。该算法将在本章后面介绍。使用反向迭代器可以扫描最后一个元素，而不是第一个元素。

*   在范围 `[first, last)` 中搜索第一个等于 `value`、满足一元 `predicate` 或不满足 `predicate` 的元素。返回指向找到的元素的迭代器，如果未找到则返回 `last`。
    *[替代方案：所有关联容器都有一个 `find()` 成员。]*

```
InIt find(InIt first, InIt last, const T& value)
InIt find_if(InIt first, InIt last, UnaPred predicate)
InIt find_if_not(InIt first, InIt last, UnaPred predicate)
```

*   返回指向 `[first1, last1)` 中第一个与 `[first2, last2)` 中某个元素相等的元素的迭代器。如果未找到此类元素或 `[first2, last2)` 为空，则返回 `last1`。如果提供了二元谓词，则用它来判断两个范围中元素是否相等。

```
InIt find_first_of(InIt first1, InIt last1,
    FwIt first2, FwIt last2[, BinPred predicate])
```

*   返回指向范围 `[first, last)` 中第一对相邻且相等或匹配二元 `predicate` 的元素的迭代器。如果未找到合适的相邻元素，则返回 `last`。

```
FwIt adjacent_find(FwIt first, FwIt last[, BinPred predicate])
```

#### 示例
以下代码片段使用 `find_if()` 算法在人员列表中查找名为 Waldo 的人：

```
auto people = { Person("Wally"), Person("Wilma"), Person("Wenda"),
    Person("Odlaw"), Person("Waldo"), Person("Woof") };
auto iter = std::find_if(begin(people), end(people),
    [](const Person& p) { return p.GetFirstName() == "Waldo"; });
```

### 查找最小/最大元素

在第 1 章中，我们介绍了由 `<algorithm>` 头文件定义的 `min()`、`max()` 和 `minmax()` 函数。与大多数其他 `<algorithm>` 函数不同，这些函数不操作迭代器范围，而是操作两个元素或一个初始化列表。要查找范围中的最小和/或最大元素，可以使用以下算法：

*   返回指向范围 `[first, last)` 中最小元素的迭代器、最大元素的迭代器，或包含最小和最大元素迭代器的 `pair`。如果范围为空，则返回 `last` 或 `pair(first, first)`。

```
FwIt min_element(FwIt first, FwIt last[, Compare comp])
FwIt max_element(FwIt first, FwIt last[, Compare comp])
pair minmax_element(FwIt first, FwIt last[, Compare comp])
```

### 二分查找

以下所有算法都要求给定的范围 `[first, last)` 是已排序的^([¹¹)。如果不满足此前提条件，算法的行为是未定义的：

*   如果范围 `[first, last)` 中存在等于 `value` 的元素，则返回 `true`。

```
bool binary_search(FwIt first, FwIt last, const T& value[, Compare comp])
```

*   返回一个迭代器，指向 `[first, last)` 中第一个不小于 `value` 的元素（对于 `lower_bound()`），或第一个大于 `value` 的元素（对于 `upper_bound()`）。在已排序范围内插入时，这两个位置都是插入 `value` 的合适位置，前提是插入发生在迭代器之前（如顺序容器的 `insert()` 方法所示：请参阅下一个“示例”小节）。
    *[替代方案：所有有序关联容器都有 `lower_bound()` 和 `upper_bound()` 成员。]*

```
FwIt lower_bound(FwIt first, FwIt last, const T& value[, Compare comp])
FwIt upper_bound(FwIt first, FwIt last, const T& value[, Compare comp])
```

*   返回一个包含下界和上界的 `pair`。
    *[替代方案：所有关联容器（包括无序容器）都有一个 `equal_range()` 成员。]*

```
pair equal_range(FwIt first, FwIt last,
    const T& value[, Compare comp])
```

#### 示例
以下代码片段演示了如何将新值插入到 `vector` 的正确位置以保持元素有序：
![../images/417649_2_En_4_Chapter/417649_2_En_4_Figc_HTML.png](img/417649_2_En_4_Figc_HTML.png)

下一个示例使用 `equal_range()` 来查找等于 2 的值的范围。它返回一个迭代器的 `pair`。第一个迭代器指向第一个等于 2 的元素，第二个迭代器指向最后一个 2 之后的元素：
![../images/417649_2_En_4_Chapter/417649_2_En_4_Figd_HTML.png](img/417649_2_En_4_Figd_HTML.png)

### 子序列搜索

多个子序列搜索算法接受一个可选的二元谓词，用于判断元素是否相等：

- 返回一个迭代器，指向 `[first1, last1)` 中第一个（`search()`）或最后一个（`find_end()`）与范围 `[first2, last2)` 相等的子序列的开头。如果第二个范围为空，则返回 `first1`/`last1`；如果未找到相等的子序列，则返回 `last1`。

```
FwIt1 search(FwIt1 first1, FwIt1 last1,
FwIt2 first2, FwIt2 last2[, BinPred predicate])
FwIt1 find_end(FwIt1 first1, FwIt1 last1,
FwIt2 first2, FwIt2 last2[, BinPred predicate])
```

- 返回一个迭代器，指向 `[first, last)` 中第一个由 `value` 重复 `count` 次组成的子序列的开头。如果 `count` 为零，则返回 `first`；如果未找到合适的子序列，则返回 `last`。

```
FwIt search_n(FwIt first, FwIt last, Size count,
const T& value[, BinPred predicate])
```

- 返回一个迭代器，指向 `first, last)` 中第一个与 `searcher` 构造函数中指定的子序列相等的子序列的开头（请参阅下一个“示例”小节）。搜索空子序列时返回 `first`，未找到子序列时返回 `last`。`<functional>` 头文件提供了以下搜索器类型：
  - `std::default_searcher`：朴素的线性算法（与未提供搜索器仿函数时的 `std::search()` 相同）
  - `std::boyer_moore_searcher`：使用 Boyer-Moore 字符串搜索算法，在构造时构建一个有限状态机以实现亚线性性能
  - `std::boyer_moore_horspool_searcher`：使用 Boyer-Moore-Horspool 字符串搜索算法。通常比 Boyer-Moore 搜索器慢，但内存消耗也更少
- 你可以在构造搜索器时传递自定义的二元相等谓词。对于两种基于 Boyer-Moore 的搜索器类型，你可能还需要提供一个兼容的 `std::hash` 仿函数（参见第 [3 章）——即，对于任意两个相等的元素，该仿函数计算出相同的哈希值。

```
FwIt search(FwIt first, FwIt last, const Searcher& searcher)
```

#### 示例

Boyer-Moore 算法主要用于在较大的文本中高效搜索字符串。以下示例需要 `<string>` 和 `<functional>` 头文件：

```
std::string needle = "hat";
std::string stack = "Burn the haystack. What's left is the needle.";
const std::boyer_moore_searcher searcher(begin(needle), end(needle));
const auto found = std::search(begin(stack), end(stack), searcher);
std::cout << "Found at position " << std::distance(begin(stack), found);
```

如果需要针对同一子序列搜索多个文本（例如在文件中搜索时经常出现的情况），则应重用同一个搜索器对象。

### 序列比较

所有序列比较算法都接受一个可选的二元谓词，用于判断元素是否相等：

- 令 *n* = `(last1 - first1)`，如果范围 `[first1, last1)` 和 `[first2, first2 +` *n*`)` 中的所有元素成对匹配，则返回 `true`。第二个范围必须至少有 *n* 个元素。因此，更推荐使用稍后讨论的四参数版本，以避免越界访问。

```
bool equal(InIt1 first1, InIt1 last1, InIt2 first2[, BinPred predicate])
```

- 令 *n* = `(last1 - first1)`，返回一个迭代器的 `pair`，指向范围 `[first1, last1)` 和 `[first2, first2 +` *n*`)` 中第一个不成对匹配的元素。第二个范围必须至少有 *n* 个元素。因此，更推荐使用接下来讨论的四参数版本，以避免越界访问。

```
pair mismatch(InIt1 first1, InIt1 last1,
InIt2 first2[, BinPred predicate])
```

- 前面三个参数版本的更安全版本，它们也知道第二个范围的长度。要使 `equal()` 返回 `true`，两个范围必须等长。对于 `mismatch()`，如果在到达 `last1` 或 `last2` 之前未找到不匹配的对，则返回一个 `pair (first1 + m, first2 + m)`，其中 `m = min(last1 - first1, last2 - first2)`。

```
bool equal(InIt1 first1, InIt1 last1,
InIt2 first2, InIt2 last2[, BinPred predicate])
pair mismatch(InIt1 first1, InIt1 last1,
InIt2 first2, InIt2 last2[, BinPred predicate])
```

### 生成序列

- 将 `value` 赋值给范围 `[first, last)` 或 `[first, first + count)` 中的所有元素。如果 `count` 为负数，则不执行任何操作。`fill_n()` 的范围必须足够大以容纳 `count` 个元素。`fill_n()` 返回 `(first + count)`，如果 `count` 为负数则返回 `first`。

  *[替代方案：* `array::fill()`。]*

```
void fill(FwIt first, FwIt last, const T& value)
OutIt fill_n(OutIt first, Size count, const T& value)
```

- 生成器是一个不带任何参数并返回一个值的函数。它被调用来为范围 `first, last)` 或 `[first, first + count)` 中的每个元素计算一个值。如果 `count` 为负数，则不执行任何操作。`generate_n()` 的范围必须足够大以容纳 `count` 个元素。`generate_n()` 返回 `(first + count)`，如果 `count` 为负数则返回 `first`。

```
void generate(FwIt first, FwIt last, Generator gen)
OutIt generate_n(OutIt first, Size count, Generator gen)
```

- 此算法定义在 `<numeric>` 头文件中。范围 `[first, last)` 中的每个元素被设置为 `value`，然后 `value` 递增，因此

```
void iota(FwIt first, FwIt last, T value)
```

```
*first = value++
*(first + 1) = value++
*(first + 2) = value++
...
```

#### 示例

以下示例演示了 `generate()` 和 `iota()`：

![../images/417649_2_En_4_Chapter/417649_2_En_4_Fige_HTML.png](../images/417649_2_En_4_Chapter/417649_2_En_4_Fige_HTML.png)

### 复制、移动与交换

- 将范围 `first, last)` 中的所有元素（`copy()`）或仅满足一元`谓词`（`predicate`）的元素（`copy_if()`），复制到以 `targetFirst` 起始的范围。对于 `copy()`，`targetFirst` 不允许位于 `[first, last)` 内：若出现此情况，可考虑使用 `copy_backward()`。对于 `copy_if()`，两个范围不允许重叠。对于这两种算法，目标范围必须足够大以容纳被复制的元素。返回结果范围的尾后迭代器。

```
OutIt copy(InIt first, InIt last, OutIt targetFirst)
OutIt copy_if(InIt first, InIt last, OutIt targetFirst, UnaPred predicate)
```

- 将范围 `[first, last)` 中的所有元素复制到以 `targetLast` 结尾的范围，`targetLast` 不在范围 `[first, last)` 内。目标范围必须足够大以容纳被复制的元素。复制是向后进行的，从复制元素 `(last-1)` 到 `(targetLast-1)` 开始，一直回溯到 `first`。返回指向目标范围起始处的迭代器，即 `(targetLast - (last - first))`。

```
BidIt2 copy_backward(BidIt1 first, BidIt1 last, BidIt2 targetLast)
```

- 将从 `start` 开始的 `count` 个元素复制到以 `target` 起始的范围。目标范围必须足够大以容纳这些元素。返回目标范围的尾后迭代器，即 `(target + count)`。

```
OutIt copy_n(InIt start, Size count, OutIt target)
```

- 与 `copy()` 和 `copy_backward()` 类似，但移动元素而非复制。

```
OutIt move(InIt first, InIt last, OutIt targetFirst)
BidIt2 move_backward(BidIt1 first, BidIt1 last, BidIt2 targetLast)
```

- 将范围 `[first1, last1)` 中的元素与范围 `[first2, first2 + (last1 - first1))` 中的元素进行交换。两个范围不允许重叠，且第二个范围必须至少与第一个范围一样大。返回指向第二个范围中最后一个被交换元素的下一个位置的迭代器。

```
FwIt2 swap_ranges(FwIt1 first1, FwIt1 last1, FwIt2 first2)
```

- 交换 `x` 指向的元素与 `y` 指向的元素，即 `swap(*x, *y)`。

```
void iter_swap(FwIt1 x, FwIt2 y)
```

#### 示例

以下示例将一个 `vector` 中的所有偶数复制到另一个 `vector` 中。为确保目标范围始终足够大，我们先将目标 `vector` 预分配得比实际需要更大，然后使用 `erase()` 移除多余元素：

![../images/417649_2_En_4_Chapter/417649_2_En_4_Figf_HTML.png](../images/417649_2_En_4_Chapter/417649_2_En_4_Figf_HTML.png)

像这样预分配再擦除相当繁琐。在本章末尾，我们将展示如何结合迭代器适配器更便捷地使用 `copy_if()`。

### 移除与替换

- 将范围 `first, last)` 中所有不等于 `value`，或不满足一元`谓词`（`predicate`）的元素，移动到该范围的开头，之后 `[first, result)` 包含所有要保留的元素。返回指向最后一个要保留元素的下一个位置的 `result` 迭代器。这些算法是稳定的，意味着保留的元素保持其相对顺序。`[result, last)` 中的元素不应再被使用，因为它们可能因移动操作而处于未指定状态。通常这些算法之后会调用 `erase()`。这被称为*移除-擦除惯用法*，将在第 [3 章讨论。

  *[替代方案：* `list` *和* `forward_list` *拥有* `remove()` *和* `remove_if()` *成员函数。]*

```
FwIt remove(FwIt first, FwIt last, const T& value)
FwIt remove_if(FwIt first, FwIt last, UnaPred predicate)
```

- 从范围 `[first, last)` 中连续的相等元素里移除除一个之外的所有元素。如果提供了二元谓词，则用它来判断元素是否相等。否则与 `remove()` 等效，包括通常应在其后调用 `erase()` 这一事实。`unique()` 的典型用法见下一个“示例”小节。

  *[替代方案：* `list::unique()` *和* `forward_list::unique()`。]*

```
FwIt unique(FwIt first, FwIt last[, BinPred predicate])
```

- 将范围 `[first, last)` 中所有等于 `oldVal`，或满足一元`谓词`（`predicate`）的元素替换为 `newVal`。

```
void replace(FwIt first, FwIt last, const T& oldVal, const T& newVal)
void replace_if(FwIt first, FwIt last, UnaPred predicate, const T& newVal)
```

- 与前述算法类似，但将结果复制到以 `target` 起始的范围。目标范围必须足够大以容纳被复制的元素。输入范围和目标范围不允许重叠。返回指向复制到目标范围的最后一个元素的下一个位置的迭代器。

```
OutIt remove_copy(InIt first, InIt last, OutIt target, const T& value)
OutIt remove_copy_if(InIt first, InIt last, OutIt target, UnaPred pred)
OutIt unique_copy(InIt first, InIt last, OutIt target[, BinPred predicate])
OutIt replace_copy(InIt first, InIt last, OutIt target,
const T& oldVal, const T& newVal)
OutIt replace_copy_if(InIt first, InIt last, OutIt target,
UnaPred predicate, const T& newVal)
```

#### 示例

以下示例演示了使用 `unique()` 和移除-擦除惯用法，从一个 `vector` 中过滤掉所有连续的相等元素：

![../images/417649_2_En_4_Chapter/417649_2_En_4_Figg_HTML.png](../images/417649_2_En_4_Chapter/417649_2_En_4_Figg_HTML.png)

### 反转与旋转

- 反转范围 `[first, last)` 中的元素。

  *[替代方案：* `list::reverse()` *和* `forward_list::reverse()`。]*

```
void reverse(BidIt first, BidIt last)
```

- 将范围 `[first, last)` 中的元素向左旋转，使得 `middle` 指向的元素成为范围中的第一个元素，而 `(middle - 1)` 指向的元素成为范围中的最后一个元素（见下一个“示例”小节）。返回 `(first + (last - middle))`。

```
FwIt rotate(FwIt first, FwIt middle, FwIt last)
```

- 与 `reverse()` 和 `rotate()` 类似，但将结果复制到以 `target` 起始的范围。目标范围必须足够大以容纳被复制的元素。输入范围和目标范围不允许重叠。返回指向复制到目标范围的最后一个元素的下一个位置的迭代器。

```
OutIt reverse_copy(BidIt first, BidIt last, OutIt target)
OutIt rotate_copy(FwIt first, FwIt middle, FwIt last, OutIt target)
```

#### 示例

下面的代码片段旋转了 `vector` 中的元素。结果是 `5,6,1,2,3,4`：

```
std::vector vec{ 1,2,3,4,5,6 };
std::rotate(begin(vec), begin(vec) + 4, end(vec));
```

# 分区

- 如果范围 `[first, last)` 内的元素已分区，即所有满足一元谓词的元素都位于不满足该谓词的元素之前，则返回 `true`。如果范围为空，也返回 `true`。

    ```
    bool is_partitioned(InIt first, InIt last, UnaPred predicate)
    ```

- 对范围 `[first, last)` 进行分区，使得所有满足一元谓词的元素都位于不满足该谓词的元素之前。返回指向第一个不满足谓词的元素的迭代器。`stable_partition()` 会保持两个分区内元素的相对顺序。

    ```
    FwIt partition(FwIt first, FwIt last, UnaPred predicate)
    BidIt stable_partition(BidIt first, BidIt last, UnaPred predicate)
    ```

- 通过将所有满足或不满足一元谓词的元素分别复制到起始于 `outTrue` 或 `outFalse` 的输出范围，来对范围 `[first, last)` 进行分区。两个输出范围都必须足够大以容纳被复制的元素。输入和输出范围不允许重叠。返回一个包含两个输出范围结束迭代器的 `pair`。

    ```
    pair partition_copy(InIt first, InIt last,
    OutIt1 outTrue, OutIt2 outFalse, UnaPred predicate)
    ```

- 要求范围 `[first, last)` 已基于一元 `predicate` 进行了分区。返回指向第二个分区第一个元素的迭代器：即第一个不满足谓词的元素。

    ```
    FwIt partition_point(FwIt first, FwIt last, UnaPred predicate)
    ```

# 排序

- 对范围 `[first, last)` 内的元素进行排序。稳定版本会保持相等元素的顺序。

    *[替代方案：* `list::sort()` 和 `forward_list::sort()`。*]*

    ```
    void sort(RanIt first, RanIt last[, Compare comp])
    void stable_sort(RanIt first, RanIt last[, Compare comp])
    ```

- 对范围 `[first, last)` 中的 `(middle - first)` 个最小元素进行排序，并将其移动到范围 `[first, middle)`。未排序的元素以未指定的顺序移动到范围 `[middle, last)`。

    ```
    void partial_sort(RanIt first, RanIt middle, RanIt last[, Compare comp])
    ```

- 将范围 `[first, last)` 中的 `min(last - first, targetLast - targetFirst)` 个元素排序并复制到目标范围。返回 `min(targetLast, targetFirst + (last - first))`。

    ```
    RanIt partial_sort_copy(InIt first, InIt last,
    RanIt targetFirst, RanIt targetLast[, Compare comp])
    ```

- 如果范围 `[first, last)` 是一个已排序序列，则返回 `true`。

    ```
    bool is_sorted(FwIt first, FwIt last[, Compare comp])
    ```

- 返回最后一个迭代器 `iter`，使得 `[first, iter)` 是一个已排序序列。

    ```
    FwIt is_sorted_until(FwIt first, FwIt last[, Compare comp])
    ```

- 返回范围 `[first1, last1)` 内的元素是否按字典序小于范围 `[first2, last2)` 内的元素。

    ```
    bool lexicographical_compare(InIt1 first1, InIt1 last1,
    InIt2 first2, InIt2 last2[, Compare comp])
    ```

- 移动范围 `[first, last)` 内的元素，使得在重新排列后，给定的迭代器 `nth` 指向如果整个范围被排序时该位置上的元素。整个范围实际上并未被排序。然而，它（非稳定地）基于 `nth` 指向的元素进行了分区。

    ```
    void nth_element(RanIt first, RanIt nth, RanIt last[, Compare comp])
    ```

## 示例

`partial_sort()` 和 `partial_sort_copy()` 算法可用于查找序列中最大的 *n* 个、最小的 *n* 个、最差的 *n* 个、最好的 *n* 个……元素。这比排序整个序列更快。例如：

```cpp
std::vector vec{ 9,2,4,7,3,6,1 };
std::vector threeSmallestElements(3);
std::partial_sort_copy(begin(vec), end(vec),
begin(threeSmallestElements), end(threeSmallestElements));
```

`nth_element()` 是一种所谓的*选择算法*，用于查找序列中第 n 小的数，平均具有线性复杂度。例如，它可用于计算具有奇数个元素的序列的中位数：

![../images/417649_2_En_4_Chapter/417649_2_En_4_Figh_HTML.png](img/417649_2_En_4_Figh_HTML.png)

不过，`nth_element()` 不仅是一种选择算法，也是一种分区算法。如果不需要排序，它可用于检索序列中最小的 n 个元素，甚至比 `partial_sort()` 更快。

![../images/417649_2_En_4_Chapter/417649_2_En_4_Figw_HTML.png](img/417649_2_En_4_Figw_HTML.png)

# 采样与洗牌

本节讨论的算法从第 1 章介绍的均匀随机数生成器中获取随机性。

![../images/417649_2_En_4_Chapter/417649_2_En_4_Figi_HTML.png](img/417649_2_En_4_Figi_HTML.png)

- 将范围 `[first, last)` 中随机选择的 `min(last - first, n)` 个元素复制到起始于 `out` 的范围。每个元素被选中的概率相等，且每个元素不会被选中超过一次。如果输入迭代器是前向迭代器，则该算法是稳定的（即输出中的元素与输入范围中的顺序相同）。

- 打乱范围 `[first, last)` 内的元素。

    ```
    void shuffle(RanIt first, RanIt last, UniformRanGen generator)
    ```

## 示例

以下示例首先从一个 `vector` 中随机采样六个数字，然后打乱这些数字。有关随机数生成库的更多信息，请参见第 [1 章。该代码片段还需要 `<random>` 和 `<ctime>`：

![../images/417649_2_En_4_Chapter/417649_2_En_4_Figj_HTML.png](img/417649_2_En_4_Figj_HTML.png)

# 已排序范围上的操作

以下所有操作都要求输入范围是已排序的。如果未满足此前提条件，算法的行为将是未定义的。请注意，`merge()` 和 `set_union()` 的区别在于，当两个输入范围中出现等价元素时，它们的行为不同：

- 如果已排序范围 `[first2, last2)` 中的所有元素都位于已排序范围 `[first1, last1)` 中，或者前者为空，则返回 `true`，否则返回 `false`。

    ```
    OutIt merge(InIt1 first1, InIt1 last1,
    InIt2 first2, InIt2 last2, OutIt target[, Compare comp])
    ```

- 将已排序范围 `[first1, last1)` 和 `[first2, last2)` 中的所有元素合并到以 `target` 起始的范围中，使得目标范围也是已排序的。目标范围必须足够大以容纳所有元素。输入范围不允许与目标范围重叠。返回目标范围的结束迭代器。该算法是稳定的；也就是说，相等元素的顺序得以保持。对于在两个范围中都出现的元素，第一个范围的元素会在第二个范围的元素之前被复制到输出中。

    *[替代方案：* `list`、`forward_list` 以及所有关联容器都提供了 `merge()` 成员函数。*]*

    ```
    void inplace_merge(BidIt first, BidIt middle, BidIt last[, Compare comp])
    ```

- 将已排序范围 `[first, middle)` 和 `[middle, last)` 合并为一个存储在范围 `[first, last)` 中的已排序序列。该算法是稳定的，因此相等元素的顺序得以保持。

    ```
    bool includes(InIt1 first1, InIt1 last1,
    InIt2 first2, InIt2 last2[, Compare comp])
    ```

- 对两个已排序范围 `[first1, last1)` 和 `[first2, last2)` 执行集合操作（参见以下列表），并将结果存储在以 `target` 起始的范围中。复制到目标范围的元素是已排序的。目标范围必须足够大以容纳所有输出元素。输入和输出范围不允许重叠。返回构造的目标范围的结束迭代器。如果一个元素在第一个输入范围中出现 *m* 次，在第二个输入范围中出现 *n* 次，那么：
    - *并集*：该元素从第一个范围复制 m 次，然后从第二个范围复制 max(0, *n*-m) 次。因此，该元素在输出中出现 max(*m*, *n*) 次。

    - *交集*：该元素从第一个范围复制 min(*m*, *n*) 次。

    - *差集*：该元素从第一个范围复制 max(0, m-n) 次。

    - *对称差集*：如果 *m* > *n*，则从第一个输入范围复制最后的 *m*-*n* 个等价元素；如果 *n* > *m*，则从第二个输入范围复制最后的 *n*-*m* 个等价元素。因此，该元素在输出中出现 |*m*-*n*| 次。

    ```
    OutIt set_union(InIt1 first1, InIt1 last1,
    InIt2 first2, InIt2 last2, OutIt target[, Compare comp])
    OutIt set_intersection(InIt1 first1, InIt1 last1,
    InIt2 first2, InIt2 last2, OutIt target[, Compare comp])
    OutIt set_difference(InIt1 first1, InIt1 last1,
    InIt2 first2, InIt2 last2, OutIt target[, Compare comp])
    OutIt set_symmetric_difference(InIt1 first1, InIt1 last1,
    InIt2 first2, InIt2 last2, OutIt target[, Compare comp])
    ```

# 排列

- 如果第二个范围是第一个范围的一个排列，则返回 `true`。对于三个参数的版本，第二个范围定义为 `[first2, first2 + (last1 - first1))`，并且该范围必须至少与第一个范围一样大。因此，推荐使用四个参数的版本以防止越界访问（如果范围长度不同，它们会返回 `false`）。如果提供了二元 `谓词`，则用它来判断两个范围之间的元素是否相等。

    ```
    bool is_permutation(FwIt1 first1, FwIt1 last1,
    FwIt2 first2[, BinPred predicate])
    bool is_permutation(FwIt1 first1, FwIt1 last1,
    FwIt2 first2, FwIt2 last2[, BinPred predicate])
    ```

- 将范围 `[first, last)` 中的元素变换为字典序的下一个/上一个排列。如果存在这样的下一个/上一个排列，则返回 `true`，否则返回 `false` 并将元素变换为字典序可能的最小/最大排列。

    ```
    bool next_permutation(BidIt first, BidIt last[, Compare comp])
    bool prev_permutation(BidIt first, BidIt last[, Compare comp])
    ```

# 堆

在此上下文中，术语 *堆* 并非指 C++ 运行时的动态内存池。在计算机科学中，堆也是一系列基于树的基本数据结构（众所周知的变体包括二叉堆、二项堆和斐波那契堆）。这些数据结构是高效实现各种图算法和排序算法的关键构建块（经典例子包括普里姆算法、迪杰斯特拉算法和堆排序）。它也是实现优先队列的一种常见策略：事实上，上一章讨论的 C++ `priority_queue` 容器适配器可以很容易地使用接下来定义的堆算法来实现。

对于以下 C++ 算法，堆的树被展平为一个以特定方式排序的连续元素序列。尽管确切的排序方式是实现特定的，但它必须满足以下关键属性：其第一个元素始终是最大的（或最大的元素之一），并且移除这个最大元素（`pop_heap()`）和添加新元素（`push_heap()`）都可以在对数时间内重复完成。

- 将范围 `[first, last)` 转换为一个堆（在线性时间内完成）。

    ```
    void make_heap(RanIt first, RanIt last[, Compare comp])
    ```

- 将范围 `[first, last)` 的最后一个元素移动到正确的位置，使其成为一个堆。在调用 `push_heap()` 之前，要求范围 `[first, last - 1)` 是一个堆。

    ```
    void push_heap(RanIt first, RanIt last[, Compare comp])
    ```

- 通过交换 `*first` 和 `*(last - 1)`，并确保新范围 `[first, last - 1)` 仍然是一个堆，来从堆 `[first, last)` 中移除最大的元素。

    ```
    void pop_heap(RanIt first, RanIt last[, Compare comp])
    ```

- 对范围 `[first, last)` 中的所有元素进行排序。在调用 `sort_heap()` 之前，要求该范围是一个堆。

    ```
    void sort_heap(RanIt first, RanIt last[, Compare comp])
    ```

- 如果范围 `[first, last)` 表示一个堆，则返回 `true`。

    ```
    bool is_heap(RanIt first, RanIt last[, Compare comp])
    ```

- 返回最后一个迭代器 `iter`，使得 `[first, iter)` 表示一个堆。

    ```
    RanIt is_heap_until(RanIt first, RanIt last[, Compare comp])
    ```

# 数值算法 **<numeric>**

### 归约

`归约`函数（也称为`累加`、`聚合`、`压缩`、`折叠`或`注入`函数）接收一个元素范围，并反复将两个元素组合，直到只剩下一个值。默认的组合运算符通常是求和。

*   返回 `result`，其计算方式为：用 `startValue` 初始化 `result`，然后对范围 `[first, last)` 中的每个 `element` 执行 `result = result + element` 或 `result = op(result, element)`。因此，`accumulate()` 执行的是所谓的`左折叠`。若要执行`右折叠`，则需要反转输入范围（或使用反向迭代器）以及二元运算符的参数顺序。

```
T accumulate(InIt first, InIt last, T startValue[, BinOp op])
```

![../images/417649_2_En_4_Chapter/417649_2_En_4_Figk_HTML.png](img/417649_2_En_4_Figk_HTML.png)

*   与 `accumulate()` 相同，区别在于默认使用 `std::plus<>` 而非 `operator+`，并且在累加过程中元素可以被任意分组和重排。后者有助于该算法的高效并行化（本章后续会讨论），但也意味着 `op` 应同时满足交换律和结合律。

![../images/417649_2_En_4_Chapter/417649_2_En_4_Figl_HTML.png](img/417649_2_En_4_Figl_HTML.png)

*   与 `reduce()` 相同，区别在于在将输入范围内的每个元素与其他值组合之前，先对其应用一个给定的一元运算符。该一元运算不会应用于 `start`。

*   `transform_reduce()` 也可以对两个范围执行归约。这些重载将在下一节讨论。

#### 示例

以下代码片段使用 `reduce()` 算法计算序列中所有元素的总和：

![../images/417649_2_En_4_Chapter/417649_2_En_4_Figm_HTML.png](img/417649_2_En_4_Figm_HTML.png)

### 内积

`内积`（也称为`点积`或`标量积`）不是将一个范围，而是将两个范围归约为单个值：首先组合两个范围中对应的元素，然后将这些组合值再次归约为单个值：

*   返回 `result`，其计算方式为：从 `result` 等于 `startValue` 开始，然后对范围 `[first1, last1)` 中的每个 `el1` 和范围 `[first2, first2 + (last1 - first1))` 中的每个 `el2` 按顺序执行 `result = result + (el1 * el2)` 或 `result = op1(result, op2(el1, el2))`。第二个范围必须至少与第一个范围一样大。

```
T inner_product(InIt1 first1, InIt1 last1, InIt2 first2,
T startValue[, BinOp1 op1, BinOp2 op2])
```

![../images/417649_2_En_4_Chapter/417649_2_En_4_Fign_HTML.png](img/417649_2_En_4_Fign_HTML.png)

*   与 `inner_product()` 相同，区别在于默认使用 `std::plus<>` 和 `multiplies<>`，并且在累加过程中两个范围中的对应元素可以被任意分组和重排。后者有助于该算法的高效并行化（本章后续会讨论），但也意味着 `transform_reduce()` 应仅应用于满足交换律和结合律的 `op1` 运算符。

#### 示例

两个向量的点积是三维几何中非常常见的运算：

![../images/417649_2_En_4_Chapter/417649_2_En_4_Figo_HTML.png](img/417649_2_En_4_Figo_HTML.png)

### 前缀和

一个数字序列的`前缀和`（也称为`累积和`、`部分和`或`扫描`）是另一个由这些数字的和组成的序列，其中每个后续的和都会从输入序列中多加入一个数字：

*   计算 `[first, last)` 范围内递增子区间的部分和，并将结果写入从 `target` 开始的范围内。使用默认运算符 `+` 时，结果的计算方式如下：

```
OutIt partial_sum(InIt first, InIt last, OutIt target[, BinOp op])
```

*   返回目标范围的结束迭代器，即 `(target + (last - first))`。目标范围必须足够大以容纳结果。通过指定 `target` 等于 `first`，可以就地完成计算。

```
*(target) = *first
*(target + 1) = *first + *(first + 1)
*(target + 2) = *first + *(first + 1) + *(first + 2)
...
```

![../images/417649_2_En_4_Chapter/417649_2_En_4_Figp_HTML.png](img/417649_2_En_4_Figp_HTML.png)

*   与 `partial_sum()` 相同，区别在于默认使用 `std::plus<>`，并且求和可以按任意顺序执行。后者有助于该算法的高效并行化（本章后续会讨论），但也意味着 `op` 应始终满足交换律和结合律。如果提供了 `startValue`，则每个部分和都会用该值初始化。

![../images/417649_2_En_4_Chapter/417649_2_En_4_Figq_HTML.png](img/417649_2_En_4_Figq_HTML.png)

*   与 `inclusive_scan()` 相同，区别在于第 `i` 个部分和中不包含 `*(first + i)`（因此称为“排他性”）。换句话说，输出可以按如下方式计算：

*   （当然，与 `inclusive_scan()` 一样，计算可以自由重排，并且默认使用 `std::plus<>` 而非 `operator+`。）

```
*(target) = startValue
*(target + 1) = startValue + *first
*(target + 2) = startValue + *first + *(first + 1)
...
```

![../images/417649_2_En_4_Chapter/417649_2_En_4_Figr_HTML.png](img/417649_2_En_4_Figr_HTML.png)

*   与 `inclusive_scan()` / `exclusive_scan()` 相同，区别在于在将值相加之前，会对输入范围内的每个元素应用一个给定的一元运算（该一元运算不会应用于 `startValue`）。

### 元素差分

*   计算范围 `[first, last)` 内相邻元素的差分，并将结果写入从 `target` 开始的范围内。使用默认运算符 `-` 时，结果的计算方式如下：

```
OutIt adjacent_difference(InIt first, InIt last, OutIt target[, BinOp op])
```

*   返回目标范围的结束迭代器，即 `(target + (last - first))`。目标范围必须足够大以容纳结果。通过指定 `target` 等于 `first`，可以就地完成计算。

```
*(target) = *first
*(target + 1) = *(first + 1) - *first
*(target + 2) = *(first + 2) - *(first + 1)
...
```

## 未初始化内存的算法 `<memory>`

由于本节中的大多数算法从不调用任何析构函数或赋值运算符来销毁目标范围内的任何已有对象，因此要求这些目标范围由未初始化的内存组成。你可以通过 C++ 分配器（参见第 3 章）或更底层的 C 风格分配设施（例如 `malloc()` 和 `aligned_alloc()`，两者均在 `<cstdlib>` 中定义，但本书不作进一步解释）来获取未初始化动态内存块。

![../images/417649_2_En_4_Chapter/417649_2_En_4_Figs_HTML.png](img/417649_2_En_4_Figs_HTML.png)

*   初始化一个值序列，如同通过 placement new 使用默认构造（`new (地址) T`）或值构造（`new (地址) T()`）一样。接受迭代器和 `count` 的变体返回一个指向最后一个已构造元素之后位置的迭代器。

![../images/417649_2_En_4_Chapter/417649_2_En_4_Figt_HTML.png](img/417649_2_En_4_Figt_HTML.png)

*   将一个值范围复制/移动到以 `result` 起始的范围，如同通过 placement new 使用复制/移动构造一样。这与使用赋值（或等价操作）的常规 `copy()` / `move()` 算法不同。前三个算法返回一个指向*目标*范围中最后一个被复制/移动元素之后位置的迭代器。在 `uninitialized_move_n()` 返回的迭代器 `pair` 中，第二个元素也等于该迭代器。该 `pair` 的第一个迭代器指向*源*范围中最后一个被移动（且未引发异常）元素之后的位置。

*   用 `value` 的副本填充整个给定范围，如同通过 placement new 使用复制构造一样。这与普通的 `fill()` 算法不同，后者使用复制赋值（或等价操作）。第二个算法返回一个指向最后一个已初始化元素之后位置的迭代器。

```
void uninitialized_fill(FwIt first, FwIt last, const T& value)
FwIt uninitialized_fill_n(FwIt first, Size count, const T& value)
```

![../images/417649_2_En_4_Chapter/417649_2_En_4_Figu_HTML.png](img/417649_2_En_4_Figu_HTML.png)

*   调用给定位置元素或给定范围内所有元素的析构函数，但不释放任何内存。结果是得到一个未初始化内存块，可用作本节中任何其他算法的目标。`destroy_n()` 返回一个指向最后一个被销毁元素之后位置的迭代器。

## 并行算法 `<execution>`

从 C++17 开始，`<algorithm>`、`<numeric>` 和 `<memory>` 头文件中定义的几乎所有算法都可以通过简单地将所谓的*执行策略对象*作为第一个参数传递来并行执行。例如，在以下代码片段中，我们使用 `std::sort()` 对 `largeVector` 容器进行并行排序：

```
using namespace std::execution;
std::sort(par, begin(largeVector), end(largeVector));
```

通过传递 `std::execution::par`（一个类型为 `std::execution::parallel_policy` 的全局常量），我们向库发出信号，表明它可以在任意数量的处理单元上使用任意数量的线程（调用线程可能是其中之一）。

`<execution>` 头文件定义了以下三个执行策略对象和类型，全部位于 `std::execution` 命名空间中：

| 对象 | 类型 | 摘要 |
| --- | --- | --- |
| `seq` | `sequenced_policy` | 执行不可并行化。 |
| `par` | `parallel_policy` | 执行可以*并行化*。算法函数调用在同一线程上不会交错执行。 |
| `par_unseq` | `parallel_unsequenced_policy` | 执行可以*并行化*。为便于*向量化*，算法函数调用可以在同一线程上交错执行。 |

实现可以自由定义额外的执行策略类型。唯一的要求是 `std::is_execution_policy_v<PolicyType>` 求值为 `true`。

### 提示

在处理大数据范围，和/或需要对每个元素执行大量工作时，使用并行执行。后者主要出现在诸如 `std::for_each` 或任何归约算法中。无论如何，最好始终进行性能分析，以验证并行执行是否确实更高效。

### 警告

如果在使用三种标准执行策略中的任何一种（即使你使用 `sequenced_policy` 类型的策略对象）并行执行算法期间，用户提供的函数因未捕获的异常而退出，则会调用 `std::terminate()`，默认情况下会终止进程（参见第 8 章）。

**注意** 在撰写本文时，并非所有编译器都（完全）支持并行算法：在我们验证的编译器中，只有 GCC 9.1 最近添加了完整支持（需要 `-ltbb` 链接 Intel TBB 2018 或更高版本），Visual Studio 2019 仅部分支持（所有重载都已添加，但并非所有算法都有效并行化），而 Clang 8 尚不支持并行算法。请查阅编译器的文档以获取更多详细信息。如果你的编译器尚不支持并行算法，可以考虑第三方实现，例如 Intel Parallel STL 或 HPX。

### 并行执行

使用 `std::execution::par` 时，你有责任确保并行函数调用不会导致数据竞争或死锁。考虑以下示例：

```
std::for_each(par, begin(input), end(input),
&vector { vector.push_back(process(elem)); });
```

如果 `vector` 是一个常规的 `std::vector`，并行执行显然会导致数据竞争：在没有同步的情况下并发写入共享数据是不安全的。要修复此示例，你可以在 `process()` 完成后、调用 `push_back()` 之前获取一个共享互斥锁。当然，前提是并发运行 `process()` 是安全的。如果不是，那么并行运行此循环实际上毫无意义。有关并发问题和线程同步的更多信息，请参阅第 7 章。

### 并行无序执行

术语*无序*指的是，当你将 `par_unseq` 传递给算法时，即使是在单个执行线程上，也允许交错执行多个算法函数调用的指令。允许更自由地重新排序多个调用的指令有助于*向量化*。向量化是用单个*向量指令*（一种特殊的硬件指令，可同时对多个值执行相同的（数值）操作）替换多个硬件指令。在数据量足够的情况下，这些向量指令甚至可以在多个线程上同时运行，从而实现更大的加速。

然而，无序执行确实有代价：它限制了你在算法函数内部可以使用的功能。用技术术语来说，你不允许调用任何被指定为与另一个函数*同步*的标准库函数，也不允许调用任何其他函数被指定为与之同步的函数。内存分配和释放函数不受此限制。同步函数的显著示例包括互斥锁的 `lock()` 和 `unlock()` 函数，以及需要锁的 `std::atomic` 的函数。有关同步的更多详细信息，我们再次参考第 7 章。

## 迭代器适配器 `<iterator>`

标准库提供了五种迭代器适配器。前两种由给定迭代器创建，通常用于算法的*输入*范围：
- `move_iterator`：对解引用给定迭代器的结果应用 `std::move()`（或等效操作）
- `reverse_iterator`：反转给定迭代器的顺序

另外三种迭代器适配器由给定容器（而非迭代器）创建，通常作为算法的特殊*输出*迭代器：
- `back_insert_iterator`：使用 `push_back()` 向给定容器添加元素
- `front_insert_iterator`：使用 `push_front()` 向给定容器添加元素
- `insert_iterator`：使用 `insert()` 向给定容器添加元素

为简化后三种适配器的创建，标准库提供了这些工厂函数：`std::back_inserter()`、`front_inserter()` 和 `inserter()`。示例如下：
```cpp
std::vector nums{ 1, 1, 2, 3, 5, 8, 13, 21, 34, 55, 89, 144 };
std::vector evens;
auto is_even = [](int x) { return x % 2 == 0; };
std::copy_if(cbegin(nums), cend(nums), back_inserter(evens), is_even);
```

另请注意，当目标为标准容器时，依赖于实参的查找（ADL）允许你省略 `std::back_inserter()` 中的`std::`。

你经常像上一个示例那样，将 `std::back_insert_iterator` 与 `std::copy_if()`、`unique_copy()` 等算法结合使用，以将未知数量的元素复制到顺序容器中。即使目标范围的大小已知，使用 `back_insert_iterator` 通常也比先调整目标容器大小更方便。当插入大量数据时，你仍可考虑先使用 `reserve()` 来增加容量。

如果目标容器是关联容器，则应改用 `insert_iterator`。除了容器之外，还需要传入插入位置：
```cpp
std::set odds;
std::remove_copy_if(cbegin(nums), cend(nums),
inserter(odds, begin(odds)), is_even);
```

### 注意

另外两种迭代器适配器也存在工厂函数：`std::make_reverse_iterator()` 和 `make_move_iterator()`。但自从 C++17 引入类模板实参推导后，这些工厂函数已失去吸引力。考虑 `std::reverse_iterator(iter)`——自 C++17 起这是一个有效的构造函数调用。由于这已经比 `std::make_reverse_iterator(iter)` 更简短，因此几乎没有理由再使用后者。

### 注意

三种插入迭代器适配器不能用作并行算法的输出迭代器。从技术角度讲，原因是这些输出迭代器不是前向迭代器，而并行算法函数通常对其输出迭代器有此要求。不过实际原因也很清楚：并发地向容器中插入元素根本不安全。

脚注 1