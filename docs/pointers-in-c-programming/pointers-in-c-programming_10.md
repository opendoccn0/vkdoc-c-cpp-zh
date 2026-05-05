# 10. 泛型动态数组

在进入下一个主题（递归数据结构）之前，我想先插播一段简短的内容，再次审视一下动态数组。我们之前为整数实现了动态数组，但本章将探讨如何实现*泛型*动态数组，即能够适用于任意数据类型的动态数组。其中一些方法与指针相关，因此并未完全脱离本书的讨论范围，但并非全部如此。不过，如果我在介绍了动态数组后，却不提几句如何将代码泛化以支持多种类型，我会觉得遗漏了一个关键主题。我将在后续章节中再次涉及泛型代码，但不会像本章这样详细。我相信你能将这里学到的内容推广到其他场景。

C 语言对泛型代码的支持非常有限，几乎可以忽略不计。我们没有像 C++ 那样的模板机制，也没有 Java 中的泛型。唯一一种可以被视为泛型的数据类型是 `void *`，而且这还得算我们比较宽容。我们可以将任何指针赋值给 `void` 指针，然后再取回来，`void` 指针的能力也就到此为止了。不过，对于我们首次尝试实现泛型动态数组来说，这已经足够了，而且在很多情况下，这也够用。如果我们愿意多做一些工作，我们可以将所有类型的对象映射到由字符指针索引的缓冲区中。如果对象对齐正确，这是一种存储对象并获取其指针的有效方法。这将是我们第二次尝试。

除了 `void */char *` 表示法之外，另一种方法是使用宏来生成代码。C 预处理器是一种原始的编程语言，功能仅限于简单的文本替换。尽管如此，它足以让我们编写模板代码，然后根据需要的类型进行实例化。我们将在第三次和第四次尝试中探讨两种不同的方法。

这些方法没有哪一种绝对优于其他方法；相反，它们各有优缺点，因此你需要根据具体应用场景来选择，有时也可以混合使用。不过，当你需要泛型代码时，通常使用的就是这四种方法的变体。

## 空类型指针

我们可以使用 `void` 指针作为泛型类型，因为我们可以将任何数据指针类型存储在其中。^(⁷) 使用 `void *` 来存储数据是实现泛型数据结构最简单的方法。对于动态数组，我们只需要做最小的改动。我们之前每次需要底层数据大小时（例如测试大小溢出和计算数组大小）都使用了 `*da->data`，因此我们已经完成了处理其他类型所需的大部分工作。我们只需要在少数几个地方将 `int` 更新为 `void`（我在下面的代码清单中已高亮显示），但大部分代码保持不变：

```
struct dynarray {
size_t size;
size_t used;
// 更新 int * => void **
void **data;
};
#define da_at(da,i) (da)->data[(i)]
#define da_len(da)  (da)->used
bool da_init(struct dynarray *da,
size_t init_size,
size_t init_used)
{
assert(init_size >= init_used);
init_size = MAX(init_size, MIN_ARRAY_SIZE);
da->data = checked_malloc(init_size, *da->data);
da->size = (da->data) ? init_size : 0;
da->used = (da->data) ? init_used : 0;
return !!da->data;
}
void da_dealloc(struct dynarray *da)
{
free(da->data);
da->data = 0;
da->size = da->used = 0;
}
bool da_resize(struct dynarray *da,
size_t new_size)
{
size_t alloc_size = MAX(new_size, MIN_ARRAY_SIZE);
// 更新 int * => void **
void **new_data =
checked_realloc(da->data, alloc_size, *da->data);
if (!new_data) return false;
da->data = new_data;
da->size = alloc_size;
da->used = MIN(da->used, new_size);
return true;
}
// 更新 val 类型 int => void *
bool da_append(struct dynarray *da, void *val)
{
if (da->used == da->size) {
if (at_max_len(da->size, *da->data)) return false;
size_t new_size = capped_dbl(da->size, *da->data);
int resize_success = da_resize(da, new_size);
if (!resize_success) return false;
}
da->data[da->used++] = val;
return true;
}
```

我没有包含我们用于大小检查和分配的各种宏，因为它们没有变化。它们从 `da->data` 获取大小，因此会自动适用于新类型。

你可以像之前一样定义和初始化一个动态数组：

```
struct dynarray da;
bool success = da_init(&da, 0, 0);
if (!success) {
printf("allocation error\n");
}
```

但是，如果你想将其用于像 `int` 这样的类型，就不能再使用字面量值了。例如，你不能这样写：

```
da_append(&da, 42);
```

因为虽然你可以将所有*指针*值存储在 `void *` 中，但你不能存储所有*值*，而 42 是一个 int，不是指针。你也不能取一个值的地址，所以这样也不行：

```
da_append(&da, &42);
```

如果你想插入一个整数（或任何非指针类型），你需要一个可以取地址的变量：

```
int i = 13;
da_append(&da, &i);
```

或者你需要一个复合字面量：

```
da_append(&da, &(int){42});
```

在这两种情况下，你都创建了局部（栈分配）变量并使用它们的地址。这本身不是问题。我们设计的动态数组本身就是栈分配的，所以将值也分配在栈上可能也不是问题。然而，我们通常不想在栈上放置太多内存，因为栈是一种有限的资源，所以这并不理想。但更糟糕的是，如果我们真的打算存储变量的值，那么存储局部变量很容易让我们陷入麻烦。你可能会认为这样会将值 0 到 4 插入到动态数组中：

```
for (int i = 0; i < 5; ++i) {
da_append(&da, &i);
}
```

但显然，你五次插入了同一个地址，当循环结束时，该地址上的整数值为 5，而动态数组中的五个“值”都是这个值。更糟的是，一旦循环结束，变量 `i` 就超出了作用域，其内存可能被编译器用于其他用途。如果开启优化，这两个循环中的 `i` 很可能会使用同一块内存：

```
for (int i = 0; i < 5; ++i) {
da_append(&da, &i);
}
for (int i = 10; i < 15; ++i) {
printf("%p %d\n", (void *)&i, i);
}
```



（你需要类似 `printf()` 的调用，以防止编译器完全优化掉第二个循环）。当我测试这段代码时，数组最终包含五个 15。

使用字面量复合字面量也无济于事。它们会占据内存中的某个固定位置，因此即使你写出这样的代码：

```
for (int i = 0; i < 5; ++i) {
da_append(&da, &(int){i});
}
```

你也不会得到想要的结果。它会在数组中插入五个 4（并且像所有栈内存一样，这些内存稍后会被回收；我们并没有复制值，而是存储了一个栈地址）。

如果你想在这个 `void *` 动态数组中存储值，应该动态分配内存以避免所有这些问题。

```
for (int i = 0; i < 5; ++i) {
int *p = malloc(sizeof *p);
if (!p) continue;
*p = i;
da_append(&da, p);
}
```

当然，之后你还得记得释放它们：

```
for (int i = 0; i < da_len(&da); i++) {
free(da_at(&da, i));
}
da_dealloc(&da);
```

如果你碰巧也将一个局部变量放入了数组，那就只能祈求老天保佑了；试图释放栈变量只会带来泪水和痛苦。

此外，将值作为整数取回时，代码也不够优雅，因为我们需要同时进行类型转换和解引用：

```
for (int i = 0; i < da_len(&da); i++) {
printf("%d ", *(int *)da_at(&da, i));
}
```

不过，这个问题可以用一个宏来解决：

```
#define da_at_as(da,i,type) *(type *)da_at(da,i)
```

然后这样使用：

```
for (int i = 0; i < da_len(&da); i++) {
printf("%d ", da_at_as(&da, i, int));
}
```

我知道现在看起来这似乎是一个糟糕的泛型动态数组解决方案，但其实也没那么差。我们看到的所有问题，都是因为我们想在数组中存储非指针类型。如果你的应用程序处理的是堆分配的对象，那么这个动态数组实现是理想的。它代码简单高效；能毫无问题地处理你的对象，因为它们本身就是指针（而且你本来就需要释放这些对象），所以不会给你增加额外工作。在许多应用中，这个解决方案是最优选择。只是当你想存储的不是指针时，它就不那么理想了。

如果你处理的本来就是堆分配的对象，那么这个方案唯一失去的就是类型检查。由于你可以在任何指针类型和 `void *` 之间赋值而无需显式转换，你可以写出这样的代码：

```
double *dp = malloc(sizeof *dp);
if (!dp) { /* 处理错误 */ }
*dp = 3.14;
da_at(&da, i) = dp;
// 进行一些处理
int *ip = da_at(&da, i);
// 现在 ip 指向一个 double，这
// 很可能是个糟糕的事情
```

这里，如果索引 `i` 没有改变，`ip` *可能*指向一个 `double`。我们甚至不能保证这一点，因为我们只保证当我们将 `void *` 中的值赋回正确的指针类型时，能取回原始值。但即使地址正确，如果赋值时数据是 `double`，我们也不应该试图将其当作 `int` 来处理。我们不能这样混合类型。

不过，我认为为了得到一个简单高效的指针动态数组，这点类型安全上的小牺牲是值得的。

## 通用内存缓冲区

如果我们想在动态数组中存储指针以外的对象，也可以以泛型方式实现。我们可以分配一块能容纳数组中所需对象类型的内存，根据对象大小计算索引，并在向数组添加元素时将数据复制进去。

我们不会将动态数组限定为特定类型，而是将对象大小存储在其中。因此，我们必须更新所有溢出和大小计算的宏，使它们能处理对象大小值而非类型。之前所有使用类型的地方，现在都改为使用对象大小参数 `obj_size`：

```
#define size_check(n,obj_size)                 \
((SIZE_MAX / (obj_size)) >= (n))
// 使用对象大小代替类型
#define checked_malloc(n,obj_size)             \
(size_check((n),(obj_size)) ?                \
malloc((n) * (obj_size)) : 0)
#define checked_realloc(p,n,obj_size)          \
(size_check((n),(obj_size)) ?                \
realloc((p), (n) * (obj_size)) : 0)
#define max_array_len(obj_size)                \
(SIZE_MAX / obj_size)
#define at_max_len(n,obj_size)                 \
((n) == max_array_len(obj_size))
#define capped_dbl(n,obj_size)                 \
(((n) < max_array_len(obj_size) / 2)         \
? (2 * (n)) : max_array_len(obj_size))
```

除此之外，宏保持不变。唯一的区别在于我们如何获取单个对象的大小。

在 `dynarray struct` 中，我们添加了 `obj_size`，并将 `data` 的类型改为 `char *`。我们可以用字符指针访问所有内存，因此对于我们要做的事情来说，这是一个合适的指针类型。

```
struct dynarray {
size_t size;
size_t used;
// 新增：对象大小
size_t obj_size;
// 更新：int * => char *
char *data;
};
```

当访问数组中的元素时，我们需要计算它们的偏移量。如果 `data` 的类型与对象大小匹配，C 语言会在我们进行指针运算时自动处理。在整型数组中，`data[i]` 是第 i 个整数。当我们有一个 `char *` 缓冲区来存储数据，且对象大小为 `obj_size` 时，我们必须自己进行计算。要获取第 i 个元素，我们需要将 `i` 乘以 `obj_size`：

```
#define da_get(da,i) \
(void *)((da)->data + (i) * (da)->obj_size)
```

这里使用了 `void *` 转换，这样我们就可以根据需要，将地址赋给正确类型的指针而无需显式转换。

使用这个宏，我们仍然是在操作指针，尽管我们打算在动态数组中存储任意类型的值。这是无法避免的。当我们不知道数组是为哪种类型实现时，我们只能处理原始内存。但如果用户能告诉我们类型，我们当然可以进行类型转换和解引用，因此我们可以提供一个宏来实现：

```
#define da_at_as(da,i,type) *(type *)da_at(da,i)
```

有了这个宏，我们可以写出这样的代码：

```
// 获取第 i 个元素作为 int
int i = da_at_as(da, i, int);
// 将 i 加到第 j 个元素（作为 int）
da_at_as(da, j, int) += i;
```

并且可以像处理值一样处理这些元素。然而，我们无法让 C 语言自动推断类型，它没那么智能。

使用 `da_at_as()`，我们可以通过提供类型来读写数组中的值——但这里要小心，因为如果类型与数组中的 `obj_size` 不匹配，你将面临灾难。之前的解决方案是多态的，即你可以在同一个动态数组中存储任何指针类型，但这个解决方案不是。数组期望存储一种类型的对象——或者至少存储大小完全相同的对象——所以不要被 `da_at_as()` 的多态特性所迷惑。

初始化数组的代码只有轻微变化。我们将对象大小作为参数传入，在分配计算中使用它，并将其存储在 `struct` 中：



```
bool da_init(struct dynarray *da,
size_t init_size,
size_t init_used,
size_t obj_size)
{
assert(init_size >= init_used);
init_size = MAX(init_size, MIN_ARRAY_SIZE);
// Use obj_size for the size parameter
da->data = checked_malloc(init_size, obj_size);
da->size = (da->data) ? init_size : 0;
da->used = (da->data) ? init_used : 0;
// Remember the object size
da->obj_size = obj_size;
return !!da->data;
}
```

我们无需更新 `da_dealloc()`，因为它从一开始就不依赖于底层类型。

```
void da_dealloc(struct dynarray *da)
{
free(da->data);
da->data = 0;
da->size = da->used = 0;
}
```

当调整大小时，我们需要更改新缓冲区的类型——上一章中是 `int *`，但现在需要改为 `char *`——并且需要使用 `obj_size` 而非类型来进行分配计算。

```
bool da_resize(struct dynarray *da,
size_t new_size)
{
size_t alloc_size = MAX(new_size, MIN_ARRAY_SIZE);
// 已更新 int * => char * 并使用 obj_size
char *new_data =
checked_realloc(da->data, alloc_size, da->obj_size);
if (!new_data) return false;
da->data = new_data;
da->size = alloc_size;
da->used = MIN(da->used, new_size);
return true;
}
```

追加操作无法使用元素类型来赋值到下一个空闲位置，因为它不知道类型。这意味着，要向动态数组追加一个元素，我们必须移动对象的字节，这需要地址，即指针。`void` 指针适用于数据参数，并且由于我们已经知道对象大小，也就知道了需要复制多少内容。

```
// val 的类型为 void * 而非 int
bool da_append(struct dynarray *da, void *val)
{
if (da->used == da->size) {
if (at_max_len(da->size, da->obj_size)) return false;
size_t new_size = capped_dbl(da->size, da->obj_size);
int resize_success = da_resize(da, new_size);
if (!resize_success) return false;
}
// 复制内存...
memcpy(da->data + da->used * da->obj_size,
val, da->obj_size);
da->used++;
return true;
}
```

这意味着我们不能追加值，只能追加我们能获取地址的对象。例如，你不能追加一个整数：

```
da_append(&da, 13);
```

但你可以追加一个复合表达式：

```
da_append(&da, &(int){ 13 });
```

然而，这些值会被复制到数组中，因此

```
for (int i = 0; i < 5; ++i) {
da_append(&da, &i);
}
```

会将数字零到四添加到数组中，并且在追加其值后改变 `i` 并不会改变数组中的元素。

在某些情况下，这种解决方案很有用，比如我们管理一个对象数组，这些对象的类型我们只知道其大小。我们无需担心为放入数组的所有对象进行堆分配。然而，与之前的解决方案相比，这里的类型检查问题更为突出。`da_at_as()` 宏尤其成问题，因为我们强制转换原始内存并将其解释为可能与数组中的对象匹配也可能不匹配的类型。使用 `void` 指针解决方案时，至少我们知道正在访问指针，但在这里，如果在访问数组元素时提供了错误的类型，我们很容易发生缓冲区溢出。此解决方案要求我们在正确使用数组时格外小心，只能使用正确的类型来访问它们。

下一个解决方案通过为我们使用动态数组的每种类型生成代码，重新引入了类型检查。

## 代码生成宏

我们可以使用宏来生成特定类型的动态数组代码。这样，我们就能获得类型安全的代码，并且无需为要放入数组的每种类型实现单独的结构。唯一真正的缺点是，可执行文件也必须为每种代码包含单独的函数，因此程序的大小会增加。除非你为小型嵌入式系统编写程序，否则这很少成为问题，因此不应影响这种方法的采用。

我们需要参数化动态数组类型，使用对象的底层类型，因此需要一个宏来生成 `struct` 类型。它可以如下所示：

```
#define GEN_DYNARRAY_TYPE(TYPE)     \
typedef struct {                  \
size_t size;                    \
size_t used;                    \
TYPE *data;                     \
} TYPE##_dynarray;
```

这里我们使用 `typedef` 来命名新类型。我们也可以同样定义 `struct` 的名称：

```
#define GEN_DYNARRAY_TYPE(TYPE)     \
struct TYPE##_dynarray {          \
size_t size;                    \
size_t used;                    \
TYPE *data;                     \
};
```

但如果我们要定义类型，不如使用 `typedef`。该类型的名称将是 `<type>_dynarray`，其中 `<type>` 是我们为其生成类型的类型，因此编写

```
GEN_DYNARRAY_TYPE(int)
```

将生成一个名为 `int_dynarray` 的类型，其 `data` 的类型为 `int`。同样地，

```
GEN_DYNARRAY_TYPE(double)
```

将生成一个名为 `double_dynarray` 的类型，其 `data` 是一个 `double` 指针。

因为我们从类型参数生成名称，所以对可使用的类型有一些限制。如果参数中包含空格，例如：

```
GEN_DYNARRAY_TYPE(long long)
```

或

```
struct point { double x, y; };
GEN_DYNARRAY_TYPE(struct point)
```

编译器会报错。然而，并非无计可施，因为我们可以始终对这些类型使用 `typedef`，这样我们*就能*生成一个名称。这对于创建点的动态数组来说效果很好：

```
typedef struct { double x, y; } point;
GEN_DYNARRAY_TYPE(point)
```

这种对类型名称的限制是宏唯一的限制。我们稍后看到的代码生成宏也有同样的限制，原因相同。当我们使用宏生成名称时，无法绕过这一点。

用于按索引访问对象的宏无需更改，但现在它是类型安全的，因为它访问的是正确类型的对象。获取长度（或 `used` 对象数量）也与之前相同。

```
#define da_at(da,i)    (da)->data[(i)]
#define da_len(da)     (da)->used
```

要获取数组函数，我们可以从上一章中获取整数动态数组的代码，并在相关位置将 `int` 替换为 `TYPE`，这些位置不多，因为我们在所有处理数组大小的宏中都使用了 `*da->data`。我们需要从函数参数中设置正确的动态数组类型 `TYPE##_dynarray`，在调整大小的函数中 `new_data` 的类型应为 `TYPE *`，在追加函数中，参数 `val` 的类型应为 `TYPE`。仅此而已。



```
#define GEN_DYNARRAY_FUNCTIONS(TYPE)                \
bool TYPE##_da_init(TYPE##_dynarray *da,            \
size_t init_size,               \
size_t init_used)               \
{                                                   \
assert(init_size >= init_used);                   \
init_size = MAX(init_size, MIN_ARRAY_SIZE);       \
da->data =                                        \
checked_malloc(init_size, *da->data);           \
da->size = (da->data) ? init_size : 0;            \
da->used = (da->data) ? init_used : 0;            \
return !!da->data;                                \
}                                                   \
\
void TYPE##_da_dealloc(TYPE##_dynarray *da)         \
{                                                   \
free(da->data);                                   \
da->data = 0;                                     \
da->size = da->used = 0;                          \
}                                                   \
\
bool TYPE##_da_resize(TYPE##_dynarray *da,          \
size_t new_size)              \
{                                                   \
size_t alloc_size =                               \
MAX(new_size, MIN_ARRAY_SIZE);                  \
TYPE *new_data =                                  \
checked_realloc(da->data,                       \
alloc_size, *da->data);                       \
if (!new_data) return false;                      \
da->data = new_data;                              \
da->size = alloc_size;                            \
da->used = MIN(da->used, new_size);               \
return true;                                      \
}                                                   \
\
bool TYPE##_da_append(TYPE##_dynarray *da,          \
TYPE val)                     \
{                                                   \
if (da->used == da->size) {                       \
if (at_max_len(da->size, *da->data))            \
return false;                                 \
size_t new_size =                               \
capped_dbl(da->size, *da->data);              \
int resize_success =                          \
TYPE##_da_resize(da, new_size);             \
if (!resize_success) return false;            \
}                                                 \
da->data[da->used++] = val;                       \
return true;                                      \
}
```

该宏生成了所有函数，因此通过调用以下代码，我们就能获得类型为 `T` 的动态数组的完整实现：

```
GEN_DYNARRAY_TYPE(T)
GEN_DYNARRAY_FUNCTIONS(T)
```

然而，如果我们想在代码中的多个位置使用同一类型的动态数组，就必须小心谨慎。我们不能多次生成同名的函数，否则链接器会出问题。不过这几乎算不上问题，因为我们可以添加一个宏来生成这些函数的原型：

```
#define GEN_DYNARRAY_PROTOTYPES(TYPE)               \
bool TYPE##_da_init   (TYPE##_dynarray *da,         \
size_t init_size,            \
size_t init_used);           \
void TYPE##_da_dealloc(TYPE##_dynarray *da);        \
bool TYPE##_da_resize (TYPE##_dynarray *da,         \
size_t new_size);             \
bool TYPE##_da_append (TYPE##_dynarray *da,         \
TYPE val);
```

然后，要获得一个针对（例如）`int` 对象的动态数组，你可以将以下代码

```
GEN_DYNARRAY_TYPE(int)
GEN_DYNARRAY_PROTOTYPES(int)
```

放入一个头文件中，比如 `int_dynarray.h`，并将

```
GEN_DYNARRAY_FUNCTIONS(int)
```

放入一个实现文件中，比如 `int_dynarray.c`。

就是这样！这就是使用宏生成动态数组代码的全部内容。如果你有一个类型以及上述宏，你就可以自动生成操作该类型动态数组的代码：

```
typedef struct { double x, y; } point;
GEN_DYNARRAY_TYPE(point)
GEN_DYNARRAY_FUNCTIONS(point)
```

我们使用生成的动态数组的方式与上一节中使用 `int` 数组的方式相同，并且由于所有函数都知道该类型，我们的代码会经过类型检查器的检查。

```
int main(void)
{
point_dynarray pda;
bool success = point_da_init(&pda, 0, 0);
if (!success) exit(1); // 退出
for (int i = 0; i < pda.used; i++)
{
point *p = &pda.data[i];
printf("(%f, %f)\n", p->x, p->y);
}
point_da_dealloc(&pda);
return 0;
}
```



## 内联宏

如果你愿意为每种需要动态数组的类型生成代码，那么你可能也愿意为每个操作生成代码。我们可以编写宏，在每个使用操作的地方内联操作代码。这样我们就能获得与生成函数相同的类型安全性，因为生成的代码知道我们操作的每个动态数组的类型。内联代码可能比调用函数更快（代价是程序体积稍大，因为对动态数组执行操作的每个地方都会重复相同的代码）。

如果我们内联所有代码，就不必为生成的函数额外创建文件，但这有两个缺点。首先，错误处理会稍微复杂一些——如果你足够勇敢忽略它，代码会更简单，但你可能不应该忽略错误。其次，如果出现编程错误，编译器给出的响应会更难理解。它会指向从宏展开的代码，这意味着你需要理解宏才能修复问题。使用函数时，我们只需关心接口而无需担心实现；而使用内联宏代码时，我们就没有这么幸运了。

不过，让我们开始吧。首先，是用于获取数组元素和数组长度的宏：它们不会有太大变化，但现在我们不再使用接受指针参数的函数，因此没有理由处理数组的地址，所以我们让宏直接操作数组对象而不是指向它的指针（我们使用 `.` 而不是 `->`）：

```
#define da_at(da,i)  ((da).data[(i)])
#define da_len(da)   ((da).used)
```

这意味着我们将以 `da_at(da,i)` 和 `da_len(da)` 的形式调用它们，而不是 `da_at(&da,i)` 和 `da_len(&da)`，并且所有操作仍保持一致的调用约定。

我们需要一个用于定义动态数组 `struct` 的宏，但这次我们不会使用创建类型定义的宏。相反，我们将编写一个宏，为我们提供一个包含正确元素的匿名 `struct`：

```
#define dynarray(TYPE)        \
struct {                      \
size_t size;                \
size_t used;                \
TYPE *data;                 \
}
```

注意末尾没有分号。该宏的预期用途是使用如下语法定义动态数组对象：

```
dynarray(int) int_da;       // 一个 int 类型的动态数组
dynarray(double) double_da; // 一个 double 类型的动态数组
```

由于我们没有生成名称，因此不存在可以使用哪些类型名称的问题，所以你也可以像这样声明一个点的动态数组：

```
struct point { double x, y; };
dynarray(struct point) point_da;
```

我们需要一个用于初始化数组的操作。使用我们迄今为止使用的函数解决方案，我们会得到一个状态值来查看分配是否成功。作为第一次尝试，我们可以尝试用宏展开来做同样的事情。在 C 语言中，你不能将一般的语句序列变成一个可以获取值的表达式，所以虽然如果能简单地从之前的代码中取出函数体并将其转换为表达式会很方便，但这可能是不可能的。有一些编译器扩展允许这样做。例如，在 GCC 和 Clang 中，你可以使用所谓的*语句表达式*并编写：

```
#define da_init(da, init_size, init_used)               \
({(da).data =                                           \
checked_malloc(MAX(init_size, MIN_ARRAY_SIZE),      \
*(da).data);                         \
(da).size = (da).data ? init_size : 0;                 \
(da).used = (da).data ? init_used : 0;                 \
!!da.data;})
```

我们将代码用花括号括起来，然后再加圆括号，就得到了一个返回值的代码。我们可以像这样使用这个宏：

```
dynarray(int) int_da;
bool success = da_init(da, 0, 0);
```

然而，这不是可移植的 C 代码，如果你切换到另一个编译器，它很可能无法工作。如果所有语句都是表达式，而不是变量定义或像 `if`、`for` 这样的控制结构，那么我们可以通过*逗号运算符*实现同样的效果。如果你在表达式之间放置逗号，它们会依次求值，结果就是最后一个表达式的结果。初始化代码中只有简单的语句，所以我们可以将所有分号替换为逗号，将它们放在圆括号中，得到我们想要的结果：

```
#define da_init(da, init_size, init_used)            \
((da).data =                                         \
checked_malloc(MAX(init_size, MIN_ARRAY_SIZE),    \
*(da).data),                       \
(da).size = (da).data ? init_size : 0,              \
(da).used = (da).data ? init_used : 0,              \
!!da.data)
```

然而，对于调整大小和追加操作，我们既需要 `if` 语句，也需要定义一个变量来保存新分配的内存，这样如果 `realloc()` 失败，我们就不会覆盖数组的 `data`。我们或许可以用 `?:` 运算符处理 `if` 语句，但定义变量会是个问题。我们需要为这些操作寻找另一种解决方案，所以为了保持代码一致性，我们应该采用一个也能用于其他两个操作的初始化操作。一种选择（我们将采用）是要求用户提供一个变量，我们可以将状态写入该变量：

```
#define da_init(da, status, init_size, init_used)       \
do {                                                    \
(da).data =                                           \
checked_malloc(MAX(init_size, MIN_ARRAY_SIZE),      \
*(da).data);                         \
(da).size = (da).data ? init_size : 0;               \
(da).used = (da).data ? init_used : 0;               \
status = !!da.data;                                  \
} while (0)
```

宏的第二个参数必须是一个我们可以写入的变量，调用者必须检查该变量以查看分配是否成功。调用者不能测试返回值；他们必须提供一个变量。不过，如果我们认真对待测试分配是否成功（我们应该这样做），那么为了保持一致性，这个代价并不高——而且我们稍后无论如何都会需要它。

`status` 变量是第二个参数，我想说它仅次于动态数组，因为测试成功与否非常重要，但老实说，我宁愿它放在最后，因为它类似于返回值。然而，追加操作（原因我稍后会解释）不能将 `status` 参数放在最后，而为了保持一致性，初始化操作也不会将其放在最后。

如果你对代码周围的 `do-while` 感到困惑，我可以简要解释一下。这是一个 C 语言惯用法，允许你将宏展开用作语句。想象一下，我们定义宏：

```
#define FOOBAR(x) foo(x) ; bar(x)
```

并在某些代码中使用它：

```
FOOBAR(42);
```

这没问题；它展开为两个函数调用：

```
foo(42) ; bar(42);
```

现在把它放在一个 `if` 语句中：

```
if (x > 0)
FOOBAR(x);
```

它展开为：

```
if (x > 0)
foo(x) ; bar(x);
```

其中 `bar(x)` 将无论 `x` 的值如何都会被调用，因为只有 `foo(x)` 在 `if` 语句的主体中。这可能不是调用者的本意。你可以抱怨用户应该写成：

```
if (x > 0) {
FOOBAR(x);
}
```

但事实是，在 C 语言中，如果 `if` 主体只有一条语句，花括号并不是必需的。我们应该编写宏，使其引起最少的混淆，尤其是当用户以在 C 语言中有效的方式调用它们时（如果我们有函数而不是宏的话）。

你可以尝试用花括号修复它：

```
#define FOOBAR(x) { foo(x) ; bar(x); }
```

那么

```
if (x > 0)
FOOBAR(x);
```

的展开变为：

```
if (x > 0)
{ foo(x) ; bar(x); };
```

这可以工作。然而：

```
if (x > 0)
FOOBAR(x);
else
baz(x);
```

变为：



```
if (x > 0)
{ foo(x); bar(x); };
else
baz(x);
```

宏展开后，`else` 前面的分号会导致语法错误。如果像这样使用花括号，就必须省略 `FOOBAR(x)` 中的分号：

```
if (x > 0)
FOOBAR(x)
else
baz(x);
```

但如果我们把宏定义改为单个表达式，这种做法又会失效。

`do-while` 循环是一个单独的语句，我们可以在其中任意组合多个语句。当我们写 `while(0)` 时，循环体只会执行一次，因此效果等同于组合了一系列语句。^(⁸) 它还有一个额外的好处：我们可以使用 `break` 语句跳出展开后的语句序列，稍后我们将利用这一点。

在 `da_resize()` 函数中，我们在分配 `new_data` 时使用了数组的类型。将其传入宏的一种方法是将其作为参数，就像我们定义动态数组结构时那样。

```
#define da_resize(da, status, type, new_size)      \
do {                                               \
size_t alloc_size =                              \
MAX(new_size, MIN_ARRAY_SIZE);                 \
type new_data =                                  \
checked_realloc((da).data,                     \
alloc_size, *(da).data);                     \
if (!new_data) { status = false; break; }        \
(da).data = new_data;                            \
(da).size = alloc_size;                          \
(da).used = MIN((da).used, new_size);            \
status = true;                                   \
} while (0)
```

或者，我们可以使用编译器扩展，比如 GCC 和 Clang 的 `__typeof__` 宏，从 `struct` 中获取类型：

```
#define da_resize(da, status, new_size)         \
do {                                            \
size_t alloc_size =                           \
MAX(new_size, MIN_ARRAY_SIZE);              \
__typeof__(da.data) new_data =                \
checked_realloc((da).data,                  \
alloc_size, *(da).data);                \
if (!new_data) { status = false; break; }     \
(da).data = new_data;                         \
(da).size = alloc_size;                       \
(da).used = MIN((da).used, new_size);         \
status = true;                                \
} while (0)
```

然而，这种做法依赖于特定编译器，不具备可移植性。幸运的是，事实证明，我们并不*需要*知道所分配数据的类型。毕竟，在将其赋值给 `struct` 的 `data` 字段之前，它只是一块内存。因此，我们可以将其保留为 `void` 指针，而这正是我们从 `realloc()` 中首先得到的结果。

```
#define da_resize(da, status, new_size)             \
do {                                                \
size_t alloc_size =                               \
MAX(new_size, MIN_ARRAY_SIZE);                  \
void *new_data = checked_realloc((da).data,       \
alloc_size, *(da).data);                  \
if (!new_data) { status = false; break; }         \
(da).data = new_data;                             \
(da).size = alloc_size;                           \
(da).used = MIN((da).used, new_size);             \
status = true;                                    \
} while (0)
```

我们再次使用了 `status` 参数来报告分配错误，如果无法分配，则使用 `break` 跳出其余代码。我们可以使用 `break`，因为我们将代码放在了 `do-while` 循环体中。

从风格上看，有些人反对宏声明变量，就像我们在这里声明 `alloc_size` 和 `new_data` 一样。宏声明了用户在使用宏时无法直接看到的变量。这些语句位于它们自己的代码块中，因此不会发生名称冲突或覆盖现有变量，但如果宏声明了一个变量，它可能会遮蔽另一个变量。

变量遮蔽常常是错误的来源。例如，在以下代码中：

```
int i;
// 一些代码
for (int i = 0; i < n; i++) {
// 更多代码
foo(i);
}
```

我们本意是用第一个 `i` 还是循环变量来调用 `foo(i)`？通常，我们应该避免变量遮蔽。在宏中，我们引入的变量只在数组操作期间存在，我们不会在代码中意外使用它们持有的值。那么，为什么这是个问题呢？因为某些编译器在设置了正确的编译标志后，会警告变量遮蔽，甚至将其视为错误。这是一件好事，因为它可以帮助你避免错误，但如果你使用像我们刚刚编写的宏，它就无法正常工作——至少当它们意外生成一个遮蔽其他变量的变量时。

对于大小变量，我们可以轻松地用计算它的表达式来替换它。它是一个无需变量即可计算的值。然而，我们无法轻易去掉 `new_data`，因为我们需要一个地方来存储分配的内存，直到将其赋值给动态数组。我们无法重新计算它。如果我们检查一次 `realloc()` 的调用以判断是否成功，然后将第二次调用的结果赋值给数组，那么第二次调用可能会失败。这会导致内存泄漏，并且动态数组中会有一个 NULL 指针，而它却认为自己有数据。根据我们在本节中实现动态数组的方式，我们需要在宏展开中声明变量。如果我们接受在分配失败时可能会丢失数据（尽管不会泄漏内存），那么我们可以避免声明变量。我将在下一节中展示一个示例。不过，目前你只能接受这个潜在问题。

`Append` 看起来很像函数版本，区别在于当无法调整大小或调整失败时，我们使用 `break` 而不是 `return`，并且我们使用 `status` 参数来报告错误。

```
#define da_append(da, status, val)              \
do {                                            \
if ((da).used == (da).size) {                 \
if (at_max_len((da).size, *(da).data))      \
{ status = false; break; }                \
size_t new_size =                           \
capped_dbl((da).size, *(da).data);        \
da_resize(da, status, new_size);            \
if (!status) break;                         \
}                                             \
(da).data[(da).used++] = val;                 \
status = true;                                \
} while (0)
```

这里有一个乍看之下不明显的问题。我们希望能够追加任意表达式（这些表达式求值为正确的类型），因此我们期望像这样的代码能够工作：

```
// 宏代码在此
struct point { double x, y; };
int main(void)
{
bool success = true;
dynarray(struct point) pda;
da_init(pda, success, 0, 0);
if (!success) goto error;
for (int i = 0; i < 10; i++) {
da_append(
pda, success,
(struct point){ .x = i, .y = -i }
);
if (!success) goto error;
}
for (int i = 0; i < da_len(pda); i++) {
printf("(%g, %g) ",
da_at(pda, i).x,
da_at(pda, i).y
);
}
printf("\n");
da_dealloc(pda);
return 0;
error:
da_dealloc(pda);
return 1;
}
```

然而，你会发现表达式

```
da_append(
pda, success,
(struct point){ .x = i, .y = -i }
);
```

会失败。问题在于宏相当愚蠢。C 预处理器不理解 C，它不会将 `(struct point){ .x = i, .y = -i }` 视为单个参数。其中包含逗号，因此它将其视为两个参数：`(struct point){ .x = i` 和 `.y = -i }`。预处理器处理的是原始字符串，而不是 C 表达式，它不关心你是否打算将参数作为 C 表达式；如果你有逗号，那么参数就不止一个。

自 C99 起，预处理器就有了所谓的*可变参数宏*，即接受可变数量参数的宏。标准对此提供的功能非常有限；你可以指定宏接受可变数量的参数，然后将所有参数插入到生成的代码中，仅此而已。幸运的是，这正是我们所需要的。

你可以使用三个点 `...` 来指定宏接受可变数量的参数，并通过变量 `__VA_ARGS__` 获取调用者提供的内容。在 `da_append()` 中，我们可以这样编写一个可变参数宏：



```
#define da_append(da, status, ...)               \
do {                                             \
if ((da).used == (da).size) {                  \
if (at_max_len((da).size, *(da).data))       \
{ status = false; break; }                 \
size_t new_size =                            \
capped_dbl((da).size, *(da).data);         \
da_resize(da, status, new_size);             \
if (!status) break;                         \
}                                              \
(da).data[(da).used++] = __VA_ARGS__;          \
status = true;                                 \
} while (0)
```

我们不能将 `status` 变量放在三个点之后，这就是为什么我们将其作为所有操作的第二个参数。通过这个 `da_append()` 的定义，前面的代码将能够运行。

此实现旨在让动态数组（除数据外）在栈上分配，并用于在单个函数内局部操作它们。在函数调用中传递动态数组并非其预期用途，但当然，总会有人想要这样做。对此我们必须小心。你始终需要以引用方式传递它们。如果你按值传递动态数组，你会得到两个不同的 `struct`，它们拥有独立的 `size` 和 `used` 数据，但共享同一个数据缓冲区。如果某个函数调整了数组大小（例如通过追加元素），调用者处的数组实例不会改变，但 `data` 字段可能不再有效——它可能在调整大小的操作中被释放。因此，始终通过指针传递。

但这样做就万无一失了吗？并非完全如此。如果我们编写这样一个函数：

```
bool add_origin(dynarray(struct point) *da)
{
bool status;
da_append(
*da, status,
(struct point){ .x = 0, .y = 0 }
);
return status;
}
```

并且想在别处调用它：

```
dynarray(struct point) da;
bool success = 0;
da_init(da, success, 0, 0);
if (!success) goto error;
success = add_origin(&da); // <- 类型错误
```

我们会遇到类型错误。`dynarray()` 宏创建了一个匿名 `struct`，而两个匿名 `struct`，即使定义完全相同，也不是同一类型。如果你想将动态数组用作函数参数，则必须使用 `typedef`。你可以将同一个函数定义为：

```
typedef dynarray(struct point) point_array;
bool add_origin(point_array *da)
{
bool status;
da_append(
*da, status,
(struct point){ .x = 0, .y = 0 }
);
return status;
}
```

并这样调用它：

```
point_array da;
bool success = 0;
da_init(da, success, 0, 0);
if (!success) goto error;
success = add_origin(&da); // <- 类型正确
```

## 堆分配内联数组

我们在上一节宏中定义的变量是必要的（至少其中一部分），因为我们希望在 `realloc()` 失败时保留数据，所以需要将调用结果存储在临时变量中。如果我们能接受在无法追加到数组时丢失所有数据，那么我们可以简化代码并去掉这些变量。例如，在某个算法中使用动态数组时，如果无法追加，我们确实无法继续，那么在这种情况下，我们可能愿意接受丢失一切，反正也需要中止程序。

这是一个相对简单的改动。我们可以编写一个函数来替代 `realloc()`，该函数在无法分配内存时会 `free()` 其输入。它可能看起来像这样：

```
void *free_realloc(void *p, size_t size)
{
void *new_p = realloc(p, size);
if (!new_p) free(p);
return new_p;
}
```

你的系统可能已经提供了这样的函数。在基于 BSD 的系统（如 macOS）以及许多 Linux 系统上，它被称为 `reallocf()`。

有了这个函数，我们可以直接赋值给动态数组的 `data` 指针。假设我们有一个 `checked_free_realloc()`，其工作方式类似 `checked_realloc()` 但使用了 `free_realloc()`，那么调整大小现在可以这样写：

```
#define da_resize(da, new_size)                    \
do {                                               \
(da).data =                                      \
checked_free_realloc((da).data,                \
MAX(new_size, MIN_ARRAY_SIZE),                 \
*(da).data);                                   \
(da).size =                                      \
((da).data) ? MAX(new_size, MIN_ARRAY_SIZE)    \
: 0;                               \
(da).used =                                      \
((da).data) ? MIN((da).used, new_size)         \
: 0;                               \
} while (0)
```

我去掉了 `alloc_size`，并在使用它的两个地方替换为 `MAX(new_size, MIN_ARRAY_SIZE)`；如果分配失败，我会重置 `size` 和 `used` 的值。我还去掉了 `status` 变量，因为现在我们可以通过检查调整大小后 `da.data` 是否为 NULL 来获取状态。

```
da_resize(da, 1024);
if (!da.data) { /* 处理错误 */ }
```

这个改动太小，不值得单独开一节，所以我会再补充一些内容，向你展示关于动态内存分配和结构体的新知识。我们将整个数组分配在堆上，并将大小/已用信息与数据放在同一块分配中。这并不比我们已有的方案更好，但它给了我一个机会来教你关于结构体的*柔性数组成员*以及如何在结构体中嵌套通用元信息。

动态数组所需的元信息是 `size` 和 `used`，我们可以为它们定义一个 `struct`：

```
struct da_meta {
size_t size;
size_t used;
};
```

我们将这样的 `struct` 放在类型特定结构体的顶部，如下所示：

```
#define dynarr(TYPE)       \
struct {                   \
struct da_meta meta;     \
TYPE data[];             \
}
```

我们只会使用堆分配的动态数组，因此你应该将类型 `T` 的数组声明为：

```
dynarr(T) *da = /* 初始化 */ ;
```

我稍后会介绍其中的 `data` 数组。通过将元信息放在类型特定 `struct` 的顶部，我们知道元信息的内存位于此类结构体的首地址。如果我们将 `dynarr(T)` 指针强制转换为 `da_meta` 指针，就可以将这块内存视为元信息 `struct`。这意味着我们可以编写只关心元信息和对象大小的通用函数，而无需关心各种具体类型。例如，我们可以编写一个像下面这样为动态数组重新分配内存的函数：


```c
void *realloc_dynarray_mem(struct da_meta *p,
size_t meta_size,
size_t obj_size,
size_t new_len)
{
// 是否存在大小溢出？
if (((SIZE_MAX - meta_size) / obj_size < new_len))
goto fail;
// 重新分配内存
void *new = realloc(p, meta_size + obj_size * new_len);
if (!new) goto fail;
struct da_meta *new_da = (struct da_meta *)new;
new_da->size = new_len;
new_da->used = MIN(new_da->used, new_len);
return new_da;
fail:
free(p);
return 0;
}
```

`meta_size` 是我们为元信息预留的大小（稍后会解释），`obj_size` 是数组中对象的大小，而 `new_len` 显然是我们希望调整到的数组长度。该函数通过释放现有指针 `p` 来处理溢出检查和分配错误，如果成功分配新内存，则会设置新的 `size` 和 `used` 元信息。

我们可以将该函数用于创建新数组或将其扩展为两倍大小的通用版本：

```c
void *new_dynarray_mem(size_t meta_size,
size_t obj_size,
size_t len)
{
struct da_meta *array =
realloc_dynarray_mem(0, meta_size, obj_size, len);
if (array)
array->used = 0;
return array;
}
void *grow_dynarray_mem(struct da_meta *p,
size_t meta_size,
size_t obj_size)
{
// 能否将长度翻倍？
size_t used = meta_size + obj_size * p->size;
size_t adding = MAX(1, p->size);
if ((SIZE_MAX - used) / obj_size < adding)
return p;
return realloc_dynarray_mem(p, meta_size, obj_size,
p->size + adding
);
}
```

`new_dynarray_mem()` 函数将 `used` 设置为零。在调用 `realloc_dynarray_mem()` 时，它会被设置为 `len` 与其现有值中的最小值，但该值并未在此初始化，因此该值将是垃圾值，我们必须显式设置它。`grow_dynarray_mem()` 函数在无法将大小扩展为原长度两倍时，不会尝试获取 `SIZE_MAX`。这只是为了让代码更简单；如果你愿意，可以将其扩展为更像之前版本的工作方式。

这些函数可以在不了解底层类型的情况下处理动态数组，因为我们将元信息提取为单独的类型，并且我们将指向动态数组的指针视为指向 `da_meta` 结构的指针（只要 `meta struct` 始终是动态数组 `struct` 中的第一个成员，这样做就是安全的）。

对于具体的动态数组，即那些用 `dynarr(T)` 声明的数组，我们提供了宏来从使用的变量中获取对象的大小：

```c
#define new_da(da, init_size)                   \
new_dynarray_mem(sizeof *(da),                \
sizeof *(da)->data,          \
(init_size))
#define da_free(da)                             \
do { free(da); (da) = 0; } while(0)
#define da_at(da,i)   (da->data[(i)])
#define da_len(da)    (da->meta.used)
#define da_append(da, ...)                      \
do {                                            \
if ((da)->meta.used == (da)->meta.size) {     \
(da) = grow_dynarray_mem(                    \
(struct da_meta *)(da),                   \
sizeof *(da), sizeof *(da)->data          \
);                                          \
if (!(da)) break;                           \
}                                             \
(da)->data[(da)->meta.used++] = __VA_ARGS__;  \
} while (0)
```

在调用 `new_dynarray_mem()` 和 `grow_dynarray_mem()` 时，`meta_size` 参数是动态数组类型的大小，即 `dynarr(T) struct` 的大小。请再耐心一点，我保证稍后会解释原因。

然后，你可以像这样使用整数数组：

```c
int main(void)
{
dynarr(int) *int_array = new_da(int_array, 0);
if (!int_array) goto error;
printf("%zu out of %zu\n",
int_array->meta.used,
int_array->meta.size);
for (int i = 0; i < 5; i++) {
da_append(int_array, i);
if (!int_array) goto error;
}
for (int i = 0; i < da_len(int_array); i++) {
printf("%d ", da_at(int_array, i));
}
printf("\n");
da_free(int_array);
return 0;
error:
return 1;
}
```

`new_da()` 宏为我们提供了一个正确类型的新动态数组，所有其他操作要么为我们留下一个有效的动态数组，要么将其参数设置为 NULL。这包括 `da_free()`。它会将指针设置为 NULL，以表明它不再是一个有效的动态数组。你应该在每次可能失败的操作后检查数组是否为 NULL——这里，只有初始化和 `da_append()` 需要检查，因为我们没有包含调整大小的操作，而且 `free()` 永远不会失败。如果你正确使用数组，即一旦声明指针就将新数组赋值给变量，那么数组永远不会处于无效状态。它要么是一个数组，要么是一个 NULL 指针。

初始化将我们声明的变量作为输入，这看起来可能有点奇怪。`new_da()` 宏需要知道我们要初始化的数组的类型，并且它无法推断我们将宏调用的结果赋值给哪里，因此我们必须提供类型。我们有两个选择：显式提供类型：

```c
#define new_da(type, init_size)             \
new_dynarray_mem(sizeof(dynarr(type)),    \
sizeof(type),            \
(init_size))
```

或者像之前一样从变量中获取类型。使用类型有两个问题。首先，它更容易用错误的类型初始化数组。

```c
dynarr(T) *da = new_da(S, 10);
```

当然，你可能会说这很容易发现，确实如此，但我们在更新程序中的类型时经常犯这样的错误：

```c
int *p = malloc(sizeof(long));
```

这就是为什么我们使用惯用法：

```c
int *p = malloc(sizeof *p);
```

而我们在向 `new_da()` 宏提供变量名时使用的也是同样的惯用法。

另一个问题更微妙，而且极不可能成为问题。在接收类型的宏中，我们编写 `sizeof(dynarr(type))` 来获取数组的大小。如果我们编写：

```c
dynarr(T) *da = new_da(T, n);
```

我们会期望左边的 `dynarr(T)` 和宏展开中的 `dynarr(T)` 是相同的。从某种意义上说，它们是相同的代码，任何理智的编译器都会使用相同的填充来构造类型，因此大小相同。然而，C 标准并没有明确要求这一点。我无法想象有哪个编译器会疯狂到对相同的 `struct` 声明使用不同的填充，但说到编译器的疯狂，还是安全第一。使用我们声明的变量作为宏输入解决了这两个问题，而且这与我们使用 `malloc()` 时的惯用法相差不远，所以这并不会让我感到困扰。

现在，我们终于要讨论 `meta_size` 参数和 `struct` 的灵活数组成员了。灵活数组成员是 `struct` 中为空数组的成员，即像我们的 `TYPE data[]` 成员那样没有定义大小的数组。它们是在 C99 标准中被添加到 C 中的，尽管它们作为编译器扩展存在的时间更长（以及作为各种 hack，如零长度数组 `TYPE data[0]`，存在的时间更久）。灵活数组成员必须是 `struct` 的最后一个成员，当我解释它们的用途时，原因就会显而易见。

我们的计划是声明成员，使得元信息在前，数组对象在后。一种直接的方法是像这样分配内存：

```c
dynarr(T) *p = malloc(sizeof(da_meta) + len * sizeof(T));
```

或类似的效果。它分配了元信息所需的内存，然后为 `len` 个底层类型的副本分配内存。然而，直接的方法往往容易出错，这种方法的问题在于对齐。我们会分配足够的内存，但未必能将类型 `T` 的对象紧跟在元信息之后。如果 `T` 的对齐约束与 `da_meta` 的大小不匹配，我们就会遇到麻烦。

当我们声明一个 `struct` 时，C 语言会定义 `struct` 的内存布局，并添加必要的填充以正确对齐成员。因此，如果我们定义：

```c
struct S {
// 内容
T array[10];
};
```


我们得到一个类型 `struct S`，其中成员 `array` 位于一个偏移量处，我们可以在该偏移量处放置十个类型为 `T` 的对象。如果我们不写 `array[10]` 而写 `array[]`，我们会得到 `array` 的一个偏移量，在该偏移量处我们可以放置零个 `T`，但对齐是正确的。如果我们动态分配内存，并且 `array` 是最后一个成员，那么即使我们没有声明 `struct` 使其为 `T` 对象预留空间，这也没关系。我们仍然会得到一个可以放置它们的偏移量。而且，如果我们分配了足够的内存，那么我们就*可以*在那里放置对象。因此，使用

```
struct S {
// 其他内容
T array[];
};
```

我们可以这样分配内存：

```
struct S *p = malloc(sizeof *p + n * sizeof *(p->array));
```

这样，在结构体中首先为“其他内容”获得空间，然后额外为 `n` 个类型为 `T` 的对象获得空间。如果我们通过 `array` 成员访问它们，它们具有正确的对齐方式。这就是空数组带给我们的好处。

考虑一个像这样的 `struct`：

```
struct S {
char c[2];
int array[];
};
```

如果我们省略数组，大小将是 2。这是因为 `char` 的大小始终为 2，并且可以在任何偏移量处对齐。然而，如果我们为 `char` 数组分配空间，然后尝试在其后放置整数，如果整数不能在对齐 2 处放置（在我的机器上不能；它们需要对齐 4），我们就会得到一个错误。包含空数组会使 `struct S` 的大小变为 4（同样，在我的机器上），因为 `array` 成员必须位于我可以放置整数的偏移量处。如果我分配

```
struct S *p = malloc(sizeof(struct S) + 10 * sizeof(int));
```

我将获得结构体的成员加上 10 个 `int`，并且我可以从 `array` 所在的偏移量开始放置整数。你可以使用 `<stddef.h>` 头文件中的宏 `offsetof()` 获取结构体成员的偏移量，因此你可以通过以下代码检查在你的机器上 C 语言的表现：

```
printf("%zu %zu\n", sizeof(struct S),
offsetof(struct S, array));
```

如果数组是不同类型的，例如 `char`，对齐方式可能会改变。使用

```
struct T {
char c[2];
char array[];
};
```

和

```
printf("%zu %zu\n", sizeof(struct U),
offsetof(struct U, array));
```

它告诉我结构体的大小是 2，`array` 的偏移量也是 2。大小是 2，因为我们需要存储长度为 2 的 `char` 数组，紧接着我们有一个可以放置 `array` 的偏移量，但我们不需要为它分配任何内存——数组是空的，它不计数。填充是必要的，以便为我们提供一个有效的偏移量，但我们不会仅仅为了存储灵活数组成员而增加内存。当 `array` 是一个 `char` 数组时，它可以放在其他成员之后而无需填充，因此 `struct` 的大小与数组 `c` 相同。

然而，这并不意味着灵活数组成员位于 `struct` 的最后一个地址。它的偏移量并不总是等于结构体的大小。考虑

```
struct U {
void *p; int i;
char array[];
};
```

在我的机器上，指针必须对齐到 8 的倍数偏移量，整数对齐到 4 的倍数，而 `char` 当然可以对齐到任何位置。`p` 和 `i` 的大小：指针占 8 字节，整数占 4 字节，总共 12 字节。由于 `array` 是 `char` 类型，它可以在 `i` 之后立即对齐，当我用以下代码检查时，它的偏移量也证实了这一点：

```
printf("%zu %zu\n", sizeof(struct U),
offsetof(struct U, array));
```

尽管如此，`sizeof(struct U)` 却是 16。这是怎么回事？嗯，`struct` 的大小必须满足：如果第一个副本正确对齐，我们可以将一个副本接在另一个副本之后对齐。如果 `p` 位于一个有效的对齐地址（8 的倍数），并且我连续放置两个 `struct U`，那么第二个元素的 `p` 也必须位于 8 的倍数地址。如果 `struct U` 的大小是 12，就无法满足。在 `array` 的偏移量之后，还有额外的填充，以便使 `struct U` 能够在数组中对齐。

带有灵活数组成员的 `struct` 不应该放入数组中——我们使用该数组进行动态内存分配——但结构体大小的规则仍然适用。如果我们为一个 `struct U` 分配空间，并为 `array` 额外分配 10 字节，我们可以这样写：

```
struct U *u = malloc(sizeof *u + 10 * sizeof *u->data);
```

并且我们可以将 `u->data` 作为一个包含十个 `char` 的数组来访问。这就是我们对前面的动态数组所做的。我们为一个带有正确类型灵活数组的结构体分配空间。这保证我们获得了元信息以及为 `data` 成员获得正确对齐所需的填充空间。但是，如果结构体的大小大于 `data` 成员的偏移量，我们就会浪费一些空间。我们浪费的空间是 `sizeof(dynarr(T)) - offsetof(dynarr(T), data)`。

在我的机器上，这不算什么。我的 `size_t` 大小为 8，对齐为 8；我可以在元信息之后放置任何其他类型而无需填充，并且也没有额外的填充来对齐可能紧随其后的 `struct da_meta`。不过，我仍然使用灵活数组，以确保未来的设置不会出现对齐问题。如果我还想确保不浪费内存（无论多小），我可以为 `struct` 分配内存，只分配到 `data` 成员的偏移量，然后为数组中的元素分配内存，但不包括 `data` 偏移量之后可能存在的填充。在宏中，我可以使用 `data` 数组的偏移量，而不是使用 `sizeof *(da)`（它给出 `struct` 的大小）。

如果我们知道动态数组的类型，那么我们可以使用 `offsetof()` 宏来获取偏移量：

```
offsetof(dynarr(T), data)
```

但我们的宏使用指向数组的指针来获取类型信息。由于 `offsetof()` 需要一个类型，我们需要获取宏参数的类型。大多数编译器中的一个编译器扩展是 `__typeof__`（或 `__typeof` 或 `typeof()`；它不是标准运算符，因此有不同的名称）。它给出对象的类型，然后我们可以将其与 `offsetof()` 一起使用。使用 GCC 或 Clang，这个宏将给出动态数组的数据偏移量：

```
#define da_data_offset(da) \
offsetof(__typeof__(*(da)), data)
```

你可以在 `new_da()` 和 `da_append()` 宏中用 `da_data_offset(da)` 替换 `sizeof *(da)`，以使用偏移量而不是大小。

当然，问题在于我们依赖编译器扩展。在许多情况下，由于这是一个常见的扩展，所以不是问题。我们可以通过预处理标志选择特定于编译器的表示法。

然而，如果可能的话，我们最好还是将自己限制在 C 标准内。

我们如何计算成员的偏移量？该宏的一个常见定义是以下变体：

```
#define offsetof(type,member) \
(size_t)&((type *)0)->member
```

它创建一个给定类型的 NULL 指针，然后获取其成员的地址。如果指针指向地址零（在能够以这种方式定义 `offsetof()` 的系统上，NULL 指针就是如此），那么成员地址就是从结构体顶部开始的偏移量。我们可以使用指向 `struct` 的指针和指向其成员的指针来获得相同的信息：

```
#define offset_pointer(p,member) \
(size_t)((char *)&(p)->member - (char *)(p))
```

看起来我们在获取 `(p)->member` 时解引用了指针，但我们获取的是成员的地址，而不是它指向的内容，因此即使 `p` 是 NULL，该宏也能工作。只要它是一个有效的指针，我们就能通过这种方式获得偏移量。因此，我们可以使用：

```
#define da_data_offset(da) \
((char *)&(da)->data - (char *)(da))
```

不幸的是，我们需要它是一个有效的指针，而未初始化的指针不一定是有效的。并且在 `new_da()` 中，我们有一个未初始化的指针。即使未初始化的指针可以工作，如果你打开编译器警告，你会看到它抱怨我们使用这个宏计算它的偏移量。我们使用了未初始化变量的值，尽管我们并不关心实际值。



你可以通过在 `new_da()` 中创建新的动态数组之前将指针设置为 NULL 来解决这个问题：

```
#define new_da(da, init_size)                 \
((da) = 0, new_dynarray_mem(                \
da_data_offset(da),        \
sizeof *(da)->data,        \
(init_size)))
```

我们可以这样做，因为对 `da` 的赋值和内存分配都是表达式，可以与逗号运算符一起使用。我们不需要像语句表达式那样的编译器扩展。

这并没有太大改变使用模式，因为当你调用 `new_da()` 时，你应该将分配的值重新赋值给该指针。所以，它一开始就不应该持有任何有价值的东西。如果你编写如下代码：

```
dynarr(int) *d1 = new_da(d1, 10);
dynarr(int) *d2 = new_da(d1, 10);
```

即重复使用一个变量（并丢失对其所指向成员的访问），那么你迟早会遇到麻烦（因为两个数组的类型可能会不同）。不过，如果你不喜欢这种方式，我理解你。那么，如果你的编译器支持，就坚持使用 `typeof ()` 解决方案，或者使用 `struct` 的大小（与用于存储对象的内存相比，你并没有浪费太多字节）。

如果你想将动态数组作为参数传递给函数，你会遇到与上一节相同的类型问题。如果你编写这样一个函数，用于根据点的 x 和 y 坐标将点插入数组：

```
struct point { double x, y; };
void add_points(size_t n,
double xs[n], double ys[n],
dynarr(struct point) *da)
{
for (int i = 0; i < n; i++) {
da_append(da, (struct point){ .x = xs[i], .y = ys[i] });
}
}
```

你不能这样使用它：

```
dynarr(struct point) *points = new_da(points, 0);
size_t n = 5;
double xs[5] = { 0.0, 1.0, 2.0, 3.0, 4.0 };
double ys[5] = { 4.0, 3.0, 2.0, 1.0, 0.0 };
add_points(n, xs, ys, points);
```

因为类型不匹配（即使它们是由同一个展开的宏创建的）。你必须使用 `typedef` 定义数组类型。

```
struct point { double x, y; };
typedef dynarr(struct point) point_array;
void add_points(size_t n,
double xs[n], double ys[n],
point_array *da)
{
for (int i = 0; i < n; i++) {
da_append(da, (struct point){ .x = xs[i], .y = ys[i] });
}
}
int main(void)
{
point_array *points = new_da(points, 0);
size_t n = 5;
double xs[5] = { 0.0, 1.0, 2.0, 3.0, 4.0 };
double ys[5] = { 4.0, 3.0, 2.0, 1.0, 0.0 };
add_points(n, xs, ys, points);
return 0;
}
```

你*还*必须使用对动态数组的*引用*来调用该函数。也就是说，你必须使用指向数组的指针。看起来我们可能已经在这样做了，因为我们使用了指向 `point_array` 的指针，但在这个实现中，动态数组本身已经是一个指针。我们需要一个指向数组的指针，所以需要一个指向指针的指针。如果你运行前面的代码，然后尝试访问 `points` 数组：

```
int main(void)
{
point_array *points = new_da(points, 0);
size_t n = 5;
double xs[5] = { 0.0, 1.0, 2.0, 3.0, 4.0 };
double ys[5] = { 4.0, 3.0, 2.0, 1.0, 0.0 };
add_points(n, xs, ys, points);
for (int i = 0; i  ",
da_at(points, i).x,
da_at(points, i).y);
}
printf("\n");
da_free(points);
return 0;
}
```

你很可能会得到一个错误。在 `add_points()` 中，我们向一个初始长度为零的数组追加元素，因此我们会多次调用 `realloc()`。我们正在扩展它，所以很可能涉及释放原始数据并从 `realloc()` 获取新地址。因此，在调用 `add_points()` 之后，`points` 数组包含的是已释放内存的地址。我们无法安全地使用它。

在 `add_points()` 内部，当我们扩展数组时，指针会被更新（并且我们应该在函数中检查分配错误！）。但更新后的指针从未传回给调用代码。改变函数参数并不会改变调用方的变量。

当然，一种选择是从修改动态数组的函数中返回该动态数组，并始终记得将其重新赋值给正确的指针：

```
struct point { double x, y; };
typedef dynarr(struct point) point_array;
point_array *add_points(size_t n,
double xs[n], double ys[n],
point_array *da)
{
for (int i = 0; i  ",
da_at(points, i).x,
da_at(points, i).y);
}
printf("\n");
da_free(points);
return 0;
error:
return 1;
}
```

然而，这仅在函数从不接收多个数组作为输入，或者至少从不修改多个数组时才有效。这并不特别安全，因为很容易忘记将函数返回值重新赋值给数组。更好的解决方案是将指向指针的指针作为参数传递。如果你有一个指向动态数组指针的指针，那么你可以解引用它，将其用作动态数组。如果宏更新了它，它们也会在调用函数中更新它。

```
// 使用指向动态数组指针的指针
void add_points(size_t n,
double xs[n], double ys[n],
point_array **da)
{
for (int i = 0; i  ",
da_at(points, i).x,
da_at(points, i).y);
}
printf("\n");
da_free(points);
return 0;
error:
return 1;
}
```

这最终成了一个很长的插曲章节，但我们在过程中学到了一些东西。其中大部分与泛型代码有关，涉及 `void` 指针、原始内存或大量宏，但我们也了解了灵活数组成员以及如何使用它们。所以并非一无所获。在下一章中，我们将回到日程程序，在那里我们将研究一种不同类型的数据结构。

脚注 1   2



