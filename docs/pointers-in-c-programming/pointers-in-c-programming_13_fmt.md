# 13. 函数指针

现在我们暂时离开数据结构，来讨论一个新话题：指向函数的指针。与指向数据的指针类似，函数指针提供了一层间接性，让我们可以在变量中保存对象的地址，而非对象本身。此外，通过指针，同一个变量可以随时间指向不同的对象。

当你编写函数时，需要在函数名前写返回类型，在名称后写参数，最后写函数体。如果声明函数指针，则应将名称放在括号内，并在名称前加上`*`。因此，下面定义了一个`void`类型且无参数的函数`f`，以及一个指向该类型函数的指针`fp`：

```c
void f(void) {}
void (*fp)(void) = f;
```

与所有非常量指针一样，你可以改变函数指针指向的值：

```c
void f2(void) {}
fp = f2;
```

来看一个更复杂的例子：定义一个函数`g`，它返回`double`类型，接受两个参数，第一个是`int`类型，第二个是`float`类型：

```c
double g(int x, float y) { return x + y; }
```

指向相同类型的指针如下所示：

```c
double (*gp)(int, float) = g;
```

对于`fp`和`gp`，我们分别将函数`f`和`g`赋值给了它们。如果是数据指针，我们需要取地址：

```c
fp = &f;
gp = &g;
```

这也是有效的语法。与数组类似，如果你将对象用作指针，它就会变成指针。因此，你可以直接将函数赋值给函数指针，而无需取地址——在这种情况下，你会自动获得其地址。同样，与数组一样，这并不意味着函数指针的地址与指针本身相同。虽然你可以将`&f`和`f`都赋值给`fp`，但不能这样赋值：

```c
void (*fp2)(void) = &fp;
```

这里，`fp`是一个指向函数的指针，而`&fp`是一个指向函数指针的指针。

如果你需要单独使用函数指针类型，例如将一种函数类型转换为另一种，可以使用常规的强制类型转换语法：将类型放在括号内。对于函数指针类型，你需要省略`*`后面的名称，因此强制类型转换看起来像这样：

```c
fp = ( void (*)(void) ) g;
```

函数类型的表示法可能使复杂表达式难以阅读。考虑这个函数：

```c
void (* complex(int x, int (*p)(int)) )(void)
{
printf("%d\n", p(x));
return f;
}
```

完全不清楚这部分

```c
void (* /*...*/ )(void)
```

指定的是函数的返回类型——它返回一个`void`到`void`的函数——但事实确实如此。函数名是`complex`，而

```c
(int x, int (*p)(int))
```

是它的参数。参数

```c
int (*p)(int)
```

是一个`int`到`int`的函数指针。面对这样的表达式，`typedef`是你的好帮手。要`typedef`一个函数类型，你需要将类型名放在通常放置指针名的位置：

```c
typedef void (*void_fn)(void);
typedef int  (*int_fn)(int);
void_fn simple(int x, int_fn p)
{
printf("%d\n", p(x));
return f;
}
```

这个例子还展示了如何调用指针指向的函数：`p(x)`。如果你有一个函数指针，使用它的方式与使用函数完全相同。

函数指针在 C 标准中属于不同类别，并有一些略微不同的规则。最重要的是，**不能保证**将函数指针强制转换为`void *`再转换回来会正常工作。POSIX 标准确实提供了这种保证，但如果你的环境仅符合标准 C，则无法保证。因此，不要将函数指针放入保存`void *`的数据结构中，这不安全。不过，可以保证你可以在任何函数指针之间安全地相互转换，因此你可以选择任何函数指针类型来存储指针。但是，如果通过错误类型的指针调用函数，则会导致未定义行为。

## 高阶函数的函数指针

我认为，通过几个例子来学习如何使用函数指针是最容易的。我们从需要函数指针的最简单情况开始：在其他函数中参数化行为。我们使用函数参数来参数化函数的行为，但当需要参数化的内容很复杂时（例如`qsort()`中的元素比较），我们无法轻易通过数据来实现。相反，与`qsort()`一样，我们可以要求调用者提供一个函数，来处理我们的函数必须执行的某部分计算。`qsort()`函数不知道如何比较元素，因此调用者必须提供一个能够执行此操作的函数。有了这样的函数，`qsort()`就可以对任何类型的数组进行排序。

接受函数参数的函数被称为**高阶函数**，与许多现代编程语言相比，C 对此类函数的支持较为基础。尽管如此，借助函数指针，我们仍然可以实现一些基本的高阶函数。在以下示例中，我将使用第 11 章的双向链表，并且为了使代码更易读，我将使用这两个宏：

```c
#define abort_append(x,v)             \
do {                                \
if (!append((x), (v))) {          \
free_list(x); return 0;         \
}                                 \
} while(0)
#define for_each(var,x)               \
for (struct link *var = front(x);   \
var != x; var = var->next)
```

第一个宏检查`append()`操作是否失败，如果失败，它将释放链表并返回 NULL。对于以下所有函数，这是处理分配错误的适当方式。第二个宏使遍历链表的循环编写更加容易。当我们想要遍历链表中的所有链接时，这就是`for`循环的头部。

现在来看我们的高阶函数。我们要编写的第一个函数是`map()`。它接受一个链表和一个函数作为参数，并通过将函数应用于输入链表中的所有元素来创建一个新链表。因此，使用这样一个函数：

```c
int add2(int x) { return 2 + x; }
```

该函数将输入值加 2，调用

```c
y = map(x, add2);
```

将生成一个包含 x 中所有数字加 2 的链表。

`map()`函数如下所示：

```c
list map(list x, int (*f)(int))
{
list y = new_list();
if (!y) return 0;
for_each(link, x) {
abort_append(y, f(link->value));
}
return y;
}
```

代码很直接。我们使用函数指针参数`f`作为函数来创建新值`f(link->value)`，并将其追加到`y`中。

对于下一个函数`filter()`，我们需要一个接受链表和谓词（返回布尔值的函数）的函数，并返回一个包含所有满足谓词的元素的新链表。这个函数编写起来与`map()`一样简单，可以如下所示：

```c
list filter(list x, bool (*p)(int))
{
list y = new_list();
if (!y) return 0;
for_each(link, x) {
if (p(link->value))
abort_append(y, link->value);
}
return y;
}
```

使用一个判断数字是否为偶数的函数：

```c
bool is_even(int i) { return i % 2 == 0; }
```

调用

```c
y = filter(x, is_even);
```

将得到 x 中的偶数。

`fold()`函数稍微复杂一些。当我们用链表`x`和函数`f`调用`fold()`时，我们希望迭代地将`f`应用于`x`中的元素，并将一次调用的结果作为下一次调用`f`的第一个参数。我们需要一种方法来指定第一次调用`f`时的第一个参数，我们采用简单的方法，将其作为`fold()`的参数。实现如下所示：

```c
int fold(list x, int (*f)(int, int), int x0)
{
list y = new_list();
if (!y) return 0;
int res = x0;
for_each(link, x) {
res = f(res, link->value);
}
return res;
}
```

第一次调用`f`将是`f(x0,x1)`，其中`x1`是`x`中的第一个值。下一次调用将是`f(f(x0,x1),x2)`，其中`x2`是`x`中的第二个值，依此类推。

使用 `fold()`，我们可以实现例如对列表中所有元素求和或求积的函数。我们需要为 `fold()` 提供一个用于两数相加的函数，并以初始值零开始求和；还需要一个用于两数相乘的函数，并以初始值一开始求积。

```
int add(int x, int y) { return x + y; }
int sum(list x)       { return fold(x, add, 0); }
int mul(int x, int y) { return x * y; }
int prod(list x)      { return fold(x, mul, 1); }
```

这些是简单的高阶函数，并且可以变得更复杂。然而，使用函数指针参数的方式并不会比这更复杂。你将一个函数指针作为参数，然后像使用其他任何函数一样使用它。当你需要调用者的函数来完成你无法独自完成的任务时，就调用它。在 C 语言中，高阶函数除此之外便没有太多内容了。

## `回调函数`

我们使用函数指针的目的远不止于高阶函数。在事件驱动系统（如图形用户界面）中，它们经常被用来解耦 GUI 代码和应用程序逻辑。一种设计是将 GUI 元素连接到所谓的`回调函数`上，这些函数是 GUI 框架在特定事件发生时调用的。

设想一个（有些简化的）GUI 框架，其中有按钮，并且按钮可以有不同的事件。我们希望在不将代码与 GUI 处理过度耦合的情况下，获知某个给定按钮所经历的事件。实现这一机制的途径就是函数指针。每个按钮持有一个函数指针，它们会在每个事件发生时调用该函数。

```
enum button_events {
    MOUSEDOWN, MOUSEUP,
    CLICKED, DBLCLICKED,
    // 更多...
};
struct button;
typedef void (*button_cb)(struct button *,
                           enum button_events);
struct button {
    char *text; // 按钮显示的文本
    // 此处包含大量 GUI 相关内容
    button_cb cb_func; // <- 回调函数
};
```

应用程序员可以创建一个按钮并安装一个回调函数，之后框架将负责处理 GUI。

```
struct button *but = new_button("我的按钮");
install_button_callback(but, my_callback);
```

在回调函数中，应用程序员可以检查发生了哪个事件并进行相应处理：

```
void my_callback(struct button *but,
                 enum button_events event)
{
    switch (event) {
        case CLICKED:
            printf("按钮 %s 被点击了\n", but->text);
            break;
        default:
            // 不做任何操作
            break;
    }
}
```

在大多数框架中，其机制更为复杂，因此事件、GUI 对象和回调函数是松散耦合的，但原理是相同的。如果你想获知特定事件，就安装一个回调函数，当该事件发生时，这个回调函数就会被调用。回调函数也不仅限于 GUI。在网络编程中，你可能会有回调函数来通知你数据包到达某个端口；或者在一个复杂的工作流中，你可能希望在管道的特定步骤中插入一些处理逻辑。^(¹⁰)

回调函数（和钩子）主要用于框架中，而不是像本书中能包含的这样简单的程序中，所以很抱歉，我无法给出比前面更真实的例子。你需要相信它们确实很有用。但在接下来的例子中，我将向你展示我们如何以各种方式组合数据和函数指针，并产生同样有趣的结果。

## 通用字符串迭代器

在第 7 章中，我们编写了两个迭代器，用于在文本中查找单词和整数，并且我们使用宏来将通用代码与迭代器特定代码分离。我们需要宏是因为我们有不同的函数来将单个字符分类为数字或单词的一部分，但绝大多数代码是通用的，而宏帮助我们避免了重复编写这些代码。至少在源代码中是这样，当然，一旦宏展开，代码就会被重复。

现在，我们将解决同样的问题，但使用函数指针来处理代码中变化的部分。我们的迭代器基于两个函数构建：一个用于查找下一个属于某类别的字符，另一个用于跳过属于该类别的字符。例如，对于单词，我们有：

```
char *find_word(char *x)
{
    while (*x && !isalpha(*x))
        x++;
    return x;
}
char *skip_word(char *x)
{
    while (*x && isalpha(*x))
        x++;
    return x;
}
```

有了这两个函数，字符串 `x` 中的第一个实例将位于 `y = find_word(x);`，后续实例则位于 `y = find_word(skip_word(y));`。变化的部分是字符类别，我们使用宏来替换不同的函数，否则就会生成相同的代码。

现在，让我们改用函数指针。像 `isalpha()` 这样的函数类型是 `int (*)(int)`，也就是说，它们是整数到整数的函数。我们可以轻松地修改前面的函数，使其接受这样一个函数作为参数：

```
char *find(int (*char_class)(int), char *x)
{
    while (*x && !char_class(*x))
        x++;
    return x;
}
char *skip(int (*char_class)(int), char *x)
{
    while (*x && char_class(*x))
        x++;
    return x;
}
```

为了得到一个迭代器，我们可以将一个字符类别函数和一个指向当前位置的字符指针收集到一个 `struct` 中。我们可以用一个函数和一个字符串来初始化它，并返回第一个匹配项（如果没有则返回 `NULL`）。

```
typedef struct {
    char *x;
    int (*char_class)(int);
} find_skip_iter;
#define NULLIFY(x) ((*x) ? (x) : 0)
char *init_iter(find_skip_iter *iter, char *x,
                int (*char_class)(int))
{
    iter->char_class = char_class;
    iter->x = find(iter->char_class, x);
    return NULLIFY(iter->x);
}
#define init_word_iter(itr, x) \
    init_iter((itr),(x), isalpha)
#define init_int_iter(itr, x) \
    init_iter((itr),(x), isnumber)
```

这些宏为我们提供了一种简便的方法来初始化一个用于遍历单词或数字的迭代器。

每次我们获取下一个匹配项时，都会先执行一次跳过操作，再执行一次查找操作：

```
char *next(find_skip_iter *iter)
{
    iter->x = skip(iter->char_class, iter->x);
    iter->x = find(iter->char_class, iter->x);
    return NULLIFY(iter->x);
}
```

在实际使用中，我们可以像这样使用迭代器：

```
int main(void)
{
    char *x = "123 sss 321 xxx 123";
    find_skip_iter itr;
    for (char *y = init_word_iter(&itr, x);
         y; y = next(&itr)) {
        printf("%s\n", y);
    }
    for (char *y = init_int_iter(&itr, x);
         y; y = next(&itr)) {
        printf("%s\n", y);
    }
    return 0;
}
```

这个例子中的控制流与高阶函数不同。我们并非使用函数指针来参数化单个函数调用内部的行为。相反，我们通过函数指针对一个对象（即迭代器）的行为进行参数化。当我们需要从迭代器中获取下一个元素时，我们使用保存的函数指针来达到目的。除此之外，使用函数指针来参数化行为的方式是相似的。

## 抽象数据结构的函数指针

*抽象数据结构*是由其操作而非具体实现来定义的数据结构。例如，栈是一种可以执行压入和弹出操作的结构，你可以用多种方式实现它。在开发算法时，抽象数据结构是我们使用的概念性工具，但在实现时，我们当然需要具体的表示形式。然而，使用具体类型会使得后续难以更换实现方式，例如当出现更好的实现时。同时，这也使得尝试不同的实现方案变得困难，因为每次更改都需要更新所有使用该数据结构的代码。有时我们希望保持数据结构的接口是抽象的，而借助函数指针，我们可以做到这一点。

我们以栈为例。在适当定义了类型 `stack` 以及栈中存放的元素类型 `elem` 后，栈的接口可能如下所示：

```
typedef ??? stack;
typedef ??? elem;
stack new_stack  (void);
bool empty_stack (stack);
elem statck_top  (stack);
bool stack_push  (stack, elem);
elem stack_pop   (stack);
void free_stack  (stack);
```

# 基于函数指针的栈抽象实现

隐藏底层实现的一个简单方法是让 `stack` 成为一种不透明类型，例如 `void *`，或者一个不向用户暴露其内部结构的 `struct` 指针。例如，一个整数栈可以这样定义类型：
```c
typedef struct stack *stack;
typedef int            elem;
```
这样，我们就可以自由地以任何方式实现 `struct stack`，而用户只能通过前面声明的函数来访问它。如果我们的应用程序只需要一种栈的实现，这种方法可以完美运行；但如果我们在程序的不同部分使用了不同的实现，它就会失效。我们可能隐藏了实现细节，但栈函数是链接器对象，同一时间我们只能有一个具有给定名称的函数。

## 基于函数指针的方案

解决这个问题有多种方法，但由于本章是关于函数指针的，我们将采用指针方案。我们可以将栈操作封装在一个结构体中，该结构体持有指向不同操作的指针。这些操作将作用于一个特定于实现的栈，我们可以将其表示为一个 `void` 指针。然后，我们将所有内容封装在一个 `stack` 结构体中，该结构体将接口和实现绑定在一起。定义栈接口具体实现的操作结构体如下所示：
```c
typedef void * impl_stack;
typedef int    elem;
typedef struct {
    impl_stack  (*new_stack)   (void);
    bool        (*empty_stack) (impl_stack);
    elem        (*top)         (impl_stack);
    bool        (*push)        (impl_stack, elem);
    elem        (*pop)         (impl_stack);
    void        (*free_stack)  (impl_stack);
} stack_type;
```
这些是来自原始原型的接口的函数指针，只是我们使用了 `impl_stack`（一个 `void *`）作为栈类型。一个栈将是一个指向 `struct` 的指针，该结构体包含一个指向实现栈类型的指针和一个指向实现栈操作的函数的指针：
```c
struct stack {
    impl_stack  impl_stack;
    stack_type *type;
};
typedef struct stack * stack;
```

## 接口实现

现在，我们可以实现原始的栈接口，操作一个 `stack` 类型，但每个操作都委托给 `stack_type` 结构体中指向的函数。与之前原型唯一的区别是 `new_stack()` 函数接受一个参数，即 `stack_type`：
```c
stack new_stack(stack_type *type)
{
    void *impl_stack = type->new_stack();
    stack stack = malloc(sizeof *stack);
    if (!impl_stack || !stack) goto error;
    stack->impl_stack = impl_stack;
    stack->type = type;
    return stack;
    error:
    free(stack);
    if (impl_stack)
        type->free_stack(impl_stack);
    return 0;
}
```
当我们创建一个栈时，我们使用类型中的函数创建底层的栈表示，然后将该实现栈和类型封装到 `stack` 对象中。

其余的函数从 `stack_type` 指针中获取实现函数并调用它们。这是一个简单的转发调用。
```c
bool empty_stack(stack stack)
{
    return stack->type->empty_stack(stack->impl_stack);
}
elem stack_top(stack stack)
{
    return stack->type->top(stack->impl_stack);
}
bool stack_push(stack stack, elem elem)
{
    return stack->type->push(stack->impl_stack, elem);
}
elem stack_pop(stack stack)
{
    return stack->type->pop(stack->impl_stack);
}
void free_stack(stack stack)
{
    stack->type->free_stack(stack->impl_stack);
    free(stack);
}
```

## 具体实现示例

如果你想实现一个具体的栈，你必须为 `stack_type` 结构体提供每一个函数。一个使用第 11 章中链表的实现可能如下所示：
```c
impl_stack list_stack_new(void)
{
    return new_list();
}
bool list_stack_empty(impl_stack stack)
{
    return is_empty((list)stack);
}
elem list_stack_top(impl_stack stack)
{
    return front((list)stack)->value;
}
bool list_stack_push(impl_stack stack, elem elem)
{
    return prepend(stack, elem);
}
elem list_stack_pop(impl_stack stack)
{
    elem elem = front((list)stack)->value;
    delete_link(front((list)stack));
    return elem;
}
void list_stack_free(impl_stack stack)
{
    free_list(stack);
}
stack_type list_stack = {
    .new_stack   = list_stack_new,
    .empty_stack = list_stack_empty,
    .top         = list_stack_top,
    .push        = list_stack_push,
    .pop         = list_stack_pop,
    .free_stack  = list_stack_free
};
```

如果你想使用第 9 章中的动态数组，你可以像这样实现一个栈：
```c
impl_stack da_stack_new(void)
{
    struct dynarray *da = malloc(sizeof *da);
    if (!da) return 0;
    if (!da_init(da, 1, 0)) {
        free(da);
        return 0;
    }
    return da;
}
bool da_stack_empty(impl_stack stack)
{
    return ((struct dynarray *)stack)->used == 0;
}
elem da_stack_top(impl_stack stack)
{
    struct dynarray *da = stack;
    assert(da->used > 0);
    return da->data[da->used - 1];
}
bool da_stack_push(impl_stack stack, elem elem)
{
    return da_append(stack, elem);
}
elem da_stack_pop(impl_stack stack)
{
    struct dynarray *da = stack;
    assert(da->used > 0);
    return da->data[--(da->used)];
}
void da_stack_free(impl_stack stack)
{
    da_dealloc(stack);
    free(stack);
}
stack_type da_stack = {
    .new_stack   = da_stack_new,
    .empty_stack = da_stack_empty,
    .top         = da_stack_top,
    .push        = da_stack_push,
    .pop         = da_stack_pop,
    .free_stack  = da_stack_free
};
```

## 完整示例与使用

你可以在同一段代码中使用这两种类型的栈，以及你可能编写的任何其他实现。每当你拥有所有操作的实现时，你可以将它们收集到一个 `stack_type` 实例中，并从中创建一个新的栈。之后，你对栈执行的任何操作都将调用具体实现的正确函数。在栈创建之后，使用不同具体栈的方式没有任何区别：

## 用于多态数据结构的函数指针

我们可以将数据与函数指针结合的想法再推进一步，用它来实现带有动态分派的基本面向对象编程。这与抽象数据结构的思路相同，但我们需要允许派生对象携带比其继承类型更多的数据，并且必须允许派生类拥有比其基类更多的函数。同时，派生类的任何对象都必须具备一种形式，使得我们可以将其强制转换为基类并像基类一样使用。

为了满足这些要求，我们可以利用 C 标准的一项保证：放入 `struct` 的第一个对象位于该 `struct` 实例的第一个内存地址。如果你有一个指向 `struct` 实例的指针，那么你可以安全地将其强制转换为指向第一个元素的指针。这意味着，如果你嵌套了 `struct`，你就可以通过强制转换来访问嵌套结构。例如，对于：

```c
struct A {
    int a;
};
struct B {
    struct A a;
    int b;
};
struct C {
    struct B b;
    int c;
};
```

你可以像访问嵌套的 `struct B` 或 `struct B` 中嵌套的 `struct A` 的成员一样，访问 `struct C` 的成员。

```c
struct C *x = /* 某些分配 */;
assert(((struct B*)x)->b == x->b.b);
assert(((struct A*)x)->a == x->b.a.a);
```

任何接受指向 `struct A` 或 `struct B` 指针的函数，你都可以用指向 `struct C` 实例的指针来调用它。（当然，它们必须是指针，否则你会复制成员，并且只会复制函数所期望类型的成员）。

C 标准对结构体的内存布局有更多保证，你在这里甚至不必嵌套它们。如果结构体共享相同的前缀成员，那也是可行的。

```c
struct A {
    int a;
};
struct B {
    int a;
    int b;
};
struct C {
    int a;
    int b;
    int c;
};
```

不过，如果你想将一个 `struct` 当作另一个来使用，嵌套它们会更简单。

### 单继承对象与类

我们可以利用这一点，以面向对象编程的意义来创建类和对象（或实例）。这非常接近 C++ 最初作为 C 预处理器实现的方式。对对象使用嵌套的 `struct`，这样派生对象就包含了其基类所拥有的数据。对于类，则使用一个 `struct` 来存放虚函数（或具有动态分派的函数，随你怎么称呼），并对派生类使用嵌套的 `struct`。

由于我们需要能够扩展实例（以便派生类的对象可以携带比基类更多的数据），并且扩展类（以便派生类可以拥有比基类更多的虚函数），我们需要两个并行的嵌套 `struct` 层次结构。显然，我们不能将这两者都放在一个 `struct` 的顶部，因此强制转换技巧无法那样工作。相反，我们将对象和类设为独立的 `struct`。每个对象都需要知道它的类，因此对象将包含一个指向其类 `struct` 的指针。这也节省了一些内存，因为每个对象不必携带所有的函数指针；它们只需要一个指针，通过它就能找到这些函数。当我们需要对对象应用多态函数时，我们可以从对象中获取函数指针的 `struct`，并调用其中适当的函数。

我们可以将类指针定义为 `void *`，这样它可以指向任何结构，并将最基本的对象定义为包含这样一个指针的东西。我还定义了一个宏 `basetype()` 用于强制转换，只是为了明确我们在做什么。然后，我定义了一个宏 `vtbl`，用于获取虚函数表，并将其强制转换为类类型。

```c
typedef void * cls;
typedef struct obj { cls *cls; } obj;
#define basetype(x, base) ((base *)x)
#define vtbl(inst, base) \
    basetype(((obj *)inst)->cls, base)
```

你可以通过进入嵌套类而不是强制转换来使 `basetype()` 更类型安全，但这会对 `struct` 的嵌套方式施加约束，并且如果你修改了类之上的类型层次结构，就需要更新代码。如果你小心使用，强制转换就能完成它应该做的事情。

要调用在类 `A_cls` 中定义的多态函数 `f`，你需要在对象的 `vtbl` 中查找它，即 `vtbl(x,A_cls)->f`。你可能希望通过将调用包装在一个函数中来做到这一点，例如：

```c
int f(A *x, double d) { return vtbl(x,A_cls)->f(d); }
```

类在使用前必须被分配和初始化。这里有一个函数和宏用于此目的：

```c
void *alloc_cls(size_t cls_size)
{
    cls *cls = malloc(cls_size);
    if (!cls) abort(); // 错误处理
    return cls;
}
#define INIT_CLS(p, init)       \
    do {                          \
        if (!p) {                   \
            p = alloc_cls(sizeof *p); \
            init(p);                  \
        }                           \
    } while(0)
```

`INIT_CLS()` 接收一个指向类的指针，我期望它是一个全局变量，初始为 NULL。如果该类尚未初始化，我们就分配它，并使用提供的 `init` 函数进行初始化。

对于对象，我们可以使用：

```c
void *alloc_obj(size_t obj_size, cls cls)
{
    obj *obj = malloc(obj_size);
    if (!obj) abort(); // 错误处理
    obj->cls = cls;
    return obj;
}
#define NEW_OBJ(p, cls) alloc_obj(sizeof *p, cls)
```

`NEW_OBJ()` 宏创建一个对象并设置其类。这里没有初始化函数，因为我期望初始化函数需要参数，所以我们无法通用地处理。类可能也是如此，但如果那一天到来，我们可以届时再处理。

```c
void print_expr(EXP e)  { vtbl(e, base_expr_cls)->print(e); }
double eval_expr(EXP e) { return vtbl(e, base_expr_cls)->eval(e); }
```

### 表达式类的层次结构

以一个具体的例子来说，我们可以实现通用的算术表达式。我们可以将其主接口定义为包含 `print()` 和 `eval()` 函数。

```c
// 通用表达式类型
typedef struct base_expr *EXP;
// 基类，类定义
typedef struct base_expr_cls {
    void    (*print)(EXP);
    double  (*eval) (EXP);
} base_expr_cls;
```

这些函数是通用的，因此实现会通过类中的函数表进行分发。

---

以这种方式使用函数指针是分离接口与实现的绝佳工具。然而，如果你将其用于编写数据结构，且运行时性能至关重要，那么就必须小心谨慎。通过指针调用函数比直接调用函数要慢。显而易见的开销是在调用函数前需要加载指针变量的值，但这只是很小的开销。更关键的是，当你调用需要先计算地址的函数时，计算机的缓存和分支预测功能无法良好运作。这可能会显著降低函数调用的速度。对于频繁调用且性能关键的函数，如果能够避免，最好不要使用间接调用。

在许多情况下，对抽象数据结构调用某个操作并非时间关键。重要的是该操作要高效，但这取决于我们将操作分派到正确的实现函数之后的代码。间接调用的开销并不是问题。但在算法的紧密内循环中，将数据结构的具体实现与算法紧密耦合，并由此获得相应的性能提升，通常比保持数据结构的抽象性更为有利。如果存在所谓“正确”的选择，那也取决于具体的应用场景。

---

```c
int main(void)
{
    // 尝试使用链表栈
    stack stack = new_stack(&list_stack);
    for (int i = 0; i < 5; i++) {
        stack_push(stack, i);
    }
    while (!empty_stack(stack)) {
        int x = stack_pop(stack);
        printf("%d\n", x);
    }
    free_stack(stack);

    // 尝试使用动态数组栈
    stack = new_stack(&da_stack);
    for (int i = 0; i < 5; i++) {
        stack_push(stack, i);
    }
    while (!empty_stack(stack)) {
        int x = stack_pop(stack);
        printf("%d\n", x);
    }
    free_stack(stack);

    return 0;
}
```

# 初始化表达式类系统

当我们初始化这个类时，我们不会在其中放入任何方法。它们是抽象的。

```
void   print(EXP e) { vtbl(e, base_expr_cls)->print(e); }
double eval (EXP e) { return vtbl(e, base_expr_cls)->eval(e); }
```

基类的实例中不包含任何内容（除了用于类指针的嵌套 `obj` 对象）。

## 基类

```
// 基类，对象定义
typedef struct base_expr { obj obj; } base_expr;
// 基类，方法（init 不做任何事）
void init_base_expr(base_expr *inst) {}
```

```
void init_base_expr_cls(base_expr_cls *cls)
{
cls->print = 0; // 抽象方法
cls->eval  = 0; // 抽象方法
}
```

## 值表达式类

一种具体的表达式类型是仅保存一个值的类型。它可以像这样定义：

```
// 值表达式
typedef struct value_expr_cls {
base_expr_cls base_expr_cls;
} value_expr_cls;
typedef struct value_expr {
base_expr base_expr;
double value;
} value_expr;
```

类 `struct` 将基类 `struct` 作为其第一个（也是唯一一个）成员，而对象 `struct` 将基表达式对象 `struct` 作为其第一个成员，并包含该类应保存的值。

这不是一个抽象类，而是一个我们可以实例化的类，因此我们需要一个地方来存放类 `struct`，并为其定义一个指针：

```
// 具体类，因此必须有一个 struct
value_expr_cls *VALUE_EXPR_CLS = 0; // 必须被初始化
```

我们稍后会初始化它。

### 实现 `print()` 和 `eval()`

该类应定义 `print()` 和 `eval()` 函数，因此我们编写相应的函数，并在初始化该类的函数中，将它们插入到嵌套的/基类 `struct` 中。

```
void value_expr_print(EXP val)
{
printf("%.3f", ((value_expr *)val)->value);
}
double value_expr_eval(EXP val)
{
return ((value_expr *)val)->value;
}
void init_value_expr_cls(value_expr_cls *cls)
{
init_base_expr_cls(basetype(cls, base_expr_cls));
// 覆盖虚函数
base_expr_cls *base_expr = basetype(cls, base_expr_cls);
base_expr->print = value_expr_print;
base_expr->eval  = value_expr_eval;
}
```

### 初始化对象

为了初始化该类型的对象，我们需要一个函数来调用基类初始化器并设置值：

```
void init_value_expr(value_expr *val, double value)
{
init_base_expr(basetype(val, base_expr));
val->value = value;
}
```

我们还需要一个用于创建对象的函数，即所谓的构造函数，它可以像这样定义：

```
EXP value(double value)
{
INIT_CLS(VALUE_EXPR_CLS, init_value_expr_cls);
value_expr *val = NEW_OBJ(val, VALUE_EXPR_CLS);
init_value_expr(val, value);
return (EXP)val;
}
```

它首先初始化类（如果尚未创建），然后分配一个新对象，初始化它，并返回该对象。

## 二元运算符类

我们需要二元运算符，我们可以为此定义一个类。我将编写一个实现了 `print()` 虚方法，但未实现 `eval()` 方法的类；我们将在子类中添加 `eval()`。实现可以如下所示：

```
typedef struct binexpr_cls {
base_expr_cls base_expr_cls;
} binexpr_cls;
typedef struct binexpr {
base_expr base_expr;
char symb; EXP left, right;
} binexpr;
void print_binexpr(EXP exp)
{
binexpr *binop = (binexpr *)exp;
putchar('('); print(binop->left); putchar(')');
putchar(binop->symb);
putchar('('); print(binop->right); putchar(')');
}
void init_binexpr_cls(binexpr_cls *cls)
{
init_base_expr_cls(basetype(cls, base_expr_cls));
base_expr_cls *base_expr = basetype(cls, base_expr_cls);
base_expr->print = print_binexpr;
}
void init_binexpr(binexpr *binop, char symb,
EXP left, EXP right)
{
init_base_expr(basetype(binop, base_expr));
binop->symb = symb;
binop->left = left;
binop->right = right;
}
```

它遵循我们之前在值类中看到的模式，区别在于我们没有为该类定义指针或构造函数，因为我们不应该创建此类的实例。它没有定义 `eval()`，因此如果我们创建了实例并尝试计算表达式，程序将会崩溃。接下来，你可以阅读加法和减法类的实现：

# C语言表达式实现示例

## 加法与减法表达式

```c
// 加法
typedef struct add_expr_cls {
binexpr_cls binexpr_cls;
} add_expr_cls;
typedef struct add_expr {
binexpr binexpr;
} add_expr;
add_expr_cls *ADD_EXPR_CLS = 0;
double eval_add_expr(EXP expr)
{
binexpr *base = basetype(expr, binexpr);
return eval(base->left) + eval(base->right);
}
void init_add_expr_cls(add_expr_cls *cls)
{
init_binexpr_cls(basetype(cls, binexpr_cls));
base_expr_cls *base_expr = basetype(cls, base_expr_cls);
base_expr->eval = eval_add_expr;
}
void init_add_expr(add_expr *expr, EXP left, EXP right)
{
init_binexpr(basetype(expr, binexpr), '+', left, right);
}
// 构造函数
EXP add(EXP left, EXP right)
{
INIT_CLS(ADD_EXPR_CLS, init_add_expr_cls);
add_expr *expr = NEW_OBJ(expr, ADD_EXPR_CLS);
init_add_expr(expr, left, right);
return (EXP)expr;
}
// 减法
typedef struct sub_expr_cls {
binexpr_cls binexpr_cls;
} sub_expr_cls;
typedef struct sub_expr {
binexpr binexpr;
} sub_expr;
sub_expr_cls *SUB_EXPR_CLS = 0;
double eval_sub_expr(EXP expr)
{
binexpr *base = basetype(expr, binexpr);
return eval(base->left) - eval(base->right);
}
void init_sub_expr_cls(sub_expr_cls *cls)
{
init_binexpr_cls(basetype(cls, binexpr_cls));
base_expr_cls *base_expr = basetype(cls, base_expr_cls);
base_expr->eval = eval_sub_expr;
}
void init_sub_expr(add_expr *expr, EXP left, EXP right)
{
init_binexpr(basetype(expr, binexpr), '-', left, right);
}
// 构造函数
EXP sub(EXP left, EXP right)
{
INIT_CLS(SUB_EXPR_CLS, init_sub_expr_cls);
add_expr *expr = NEW_OBJ(expr, SUB_EXPR_CLS);
init_sub_expr(expr, left, right);
return (EXP)expr;
}
```

这段代码再次遵循了我们在 `value_expr` 类中看到的相同模式。

## 变量表达式

我要给出的最后一个例子是一个表示变量的表达式。它是一个带有命名变量的表达式，但我们可以将值绑定到该变量，也可以解除绑定。我们将这两个操作设为虚函数（即通过类进行动态分发的函数），以展示如何实现。我想不出有什么情况会不使用普通的旧函数来实现，但这只是一个例子，所以就这样吧。这就是你将得到的内容。

该类将包含 `bind()` 和 `unbind()` 虚函数，而实例将包含变量名称以及我们已绑定到该变量的值。

```c
// 变量
typedef struct var_expr *VAR;
typedef struct var_expr_cls {
base_expr_cls base_expr_cls;
void (*bind)  (VAR var, EXP val);
void (*unbind)(VAR var);
} var_expr_cls;
typedef struct var_expr {
base_expr base_expr;
char const *name;
double value;
} var_expr;
// 新的虚函数
void bind(VAR var, EXP e) { vtbl(var, var_expr_cls)->bind(var, e); }
void unbind(VAR var)      { vtbl(var, var_expr_cls)->unbind(var); }
```

我们为 `bind()` 函数提供的实现将计算第二个参数，并将其放入第一个参数的 `value` 中。对于 `unbind()`，我们将值设置为 `NAN`（非数字，定义在 `<math.h>` 中）。

```c
// 新虚函数的实现
void var_expr_bind  (VAR var, EXP e) { var->value = eval(e); }
void var_expr_unbind(VAR var)        { var->value = NAN; }
```

从这里开始，我们遵循我们已经见过的模式。它是一个具体类，因此我们为其定义一个指针，编写用于初始化类和实例的代码，并为该类型提供一个构造函数。

```c
var_expr_cls *VAR_EXPR_CLS = 0;
// 重写虚函数
void var_expr_print(EXP expr)
{
VAR var = (VAR)expr;
if (isnan(var->value)) { // isnan 来自 <math.h>
printf("%s", var->name);
} else {
printf("%f", var->value);
}
}
double var_expr_eval(EXP expr)
{
VAR var = (VAR)expr;
return var->value;
}
void init_var_expr_cls(var_expr_cls *cls)
{
init_base_expr_cls(basetype(cls, base_expr_cls));
// 重写虚函数
base_expr_cls *base_expr = basetype(cls, base_expr_cls);
base_expr->print = var_expr_print;
base_expr->eval  = var_expr_eval;
// 新增虚函数
cls->bind        = var_expr_bind;
cls->unbind      = var_expr_unbind;
}
void init_var_expr(var_expr *var, char const *name)
{
init_base_expr(basetype(var, base_expr));
var->name = name;
var->value = NAN; // NAN 来自 <math.h>
}
// 构造函数
VAR var(char const *name)
{
INIT_CLS(VAR_EXPR_CLS, init_var_expr_cls);
VAR var = NEW_OBJ(var, VAR_EXPR_CLS);
init_var_expr(var, name);
return var;
}
```

## 使用示例

你可以通过如下代码进行实际尝试：

```c
int main(void)
{
VAR x = var("x");
EXP expr = add(value(1.0), sub((EXP)x, value(2.0)));
// 打印变量时显示 'x'，求值时得到 nan
print(expr); putchar('\n');
printf("计算结果为 %f\n", eval(expr));
// 将 x 绑定为 42
bind(x, add(value(40.0), value(2.0)));
// 现在打印变量时显示 42，求值结果为 41
print(expr); putchar('\n');
printf("计算结果为 %f\n", eval(expr));
return 0;
}
```

我们创建一个变量并跟踪它，以便后续绑定。然后我们构建表达式 `1.0 + (x - 2.0)`，以表达式形式表示。如果打印该表达式，输出中变量部分显示为 `x`；如果对其求值，由于计算中使用了来自 `x` 的 `nan`，结果会得到 `nan`。为 `x` 赋予一个值后，情况就会改变。

## 生成函数

如果我们有函数指针，能否将其指向一个随机的内存地址并开始执行那里的代码？答案是既行也不行。在人们尚未担忧安全问题的美好旧时光里，你可以将机器码写入缓冲区，将缓冲区地址赋值给函数指针，然后调用该函数。如今情况复杂得多。话虽如此，你通常仍然可以做到这一点，尽管无法以可移植的方式实现。在本章的最后一节中，我将向你介绍如何创建并运行代码，但这只是浅尝辄止。其中涉及的内容远不止这些，但由于我们考虑的是架构和平台相关的代码，我不会深入探讨。

现代操作系统中的典型内存保护机制会在内存位置设置*保护位*，允许你任意组合读取、写入和执行权限。编译器生成的代码位于可读且可执行的内存中。栈上的内存以及从堆中分配的内存可以被读取和写入。但一个经验法则是，你不应该拥有既可写入又可执行的内存（某些操作系统会强制执行此规则）。要生成代码，我们需要可写入的内存；而要执行代码，我们必须更改保护位，使其变为可读且可执行。你的操作系统中会有一个系统调用允许你更改保护位，但保护位的粒度并非单个字节，而是所谓的*页*，其大小由硬件和/或操作系统指定。如果你有一个内存地址恰好位于页的边界（即页的内存对齐位置），你就可以更改该内存的保护位；否则无法更改。使用 `malloc()` 时，我们不一定能获得正确对齐的内存，但我们可以使用 `aligned_alloc()` 并实现如下函数来获取一块可以更改权限的内存：

```
#include 
void *alloc_code_block(size_t size)
{
long pagesize = sysconf(_SC_PAGE_SIZE);
// 使用 aligned_alloc 时，大小必须是对齐大小的倍数
size_t pages = (size + pagesize - 1) / pagesize;
return aligned_alloc(pagesize, pages * pagesize);
}
```

我们使用 `sysconf()` 函数（POSIX 标准中指定）获取页面大小。然后向上取整所需的内存大小，因为 `aligned_alloc()` 要求我们分配对齐值的整数倍，从而获得一块对齐的内存。

不过，仅对齐可能还不够。各种其他约束因系统而异，因此更常见的做法是使用（POSIX）`mmap()` 函数。这是一个 POSIX 标准函数，但遗憾的是，它并非标准化到能让你随心所欲。某些系统对我们可以更改保护位的内存有进一步要求，但在我熟悉的 macOS 和 Linux 系统上，以下函数可用于分配：

```
#include 
// 使用 mmap() 分配页对齐的内存
void *alloc_code_block(size_t size)
{
// 我们需要一个可读/写的块
int protection = PROT_READ | PROT_WRITE;
// MAP_ANONYMOUS 并非 POSIX 标准，但在某些系统上是必需的
// 例如 SELinux
int flags = MAP_ANONYMOUS | MAP_PRIVATE;
char *buf = mmap(0, size, protection, flags, -1, 0);
return (buf != MAP_FAILED) ? buf : 0;
}
```

在 Windows 机器上，你应该改用 `VirtualAlloc()` 函数。

这样我们就获得了一个正确分配且可写入的内存块。一旦生成了代码，我们需要更改保护位，这可以通过另一个 POSIX 函数 `mprotect()` 来实现：

```
void *set_exec_prot(void *buf, size_t size)
{
// 更改为可读/可执行块
int res = mprotect(buf, size, PROT_READ | PROT_EXEC);
if (res == -1) {
// munmap 可能失败，但这里我们无能为力...
munmap(buf, size);
return 0;
}
return buf;
}
```

`munmap()` 函数是我们必须用来释放内存的调用。我们并非通过 `malloc()` 或其同类函数分配内存，因此 `free()` 不可用。无论如何，我们已将保护位设置为 `PROT_READ` 和 `PROT_EXEC`，所以现在可以在缓冲区中执行代码。

要释放代码缓冲区，完成使用后，我们使用

```
void free_code_block(void *buf, size_t size)
{
// munmap 可能会失败，但对此我们无能为力...
munmap(buf, size);
}
```

在 Windows 上，你需要使用 `VirtualProtect()` 来更改权限，并使用 `VirtualFree()` 来释放缓冲区。

有了这三个函数，我们可以为代码分配内存，将代码放入缓冲区并使其可执行，并在使用完毕后释放缓冲区。当然，你需要将原始机器码生成到缓冲区中，这很繁琐，但你总可以编写一个库来帮助你。一个简单的代码生成示例如下：

```
int main(void)
{
// 对输入加 2 并返回结果
unsigned char code[] = {
0x8d, 0x47, 0x02,        // lea eax,[rdi+0x2]
0xc3                     // ret
};
/*
Solaris、Linux、FreeBSD 和 macOS 使用 System V AMD64 ABI
其中第一个整数/指针参数通过寄存器 rdi 传递。
在 Windows 上，它会通过 rcx 传递。
如果你在 Windows 上，请将 "rdi+0x2" 改为 "rcx+0x2"。
*/
// 原始内存...
void *code_block = alloc_code_block(sizeof code);
if (!code_block) abort();
memcpy(code_block, code, sizeof code);
code_block = set_exec_prot(code_block, sizeof code);
if (!code_block) abort();
int (*f)(int) = (int (*)(int))code_block;
printf("%d\n", f(3));
free_code_block(code_block, sizeof code);
return 0;
}
```

这段代码适用于 x64 芯片，对函数的第一个参数加 2 并返回结果，它可以在 Solaris、Linux、FreeBSD 和 macOS（以及任何使用 System V AMD64 ABI 调用约定的系统）上运行。它不能在 Windows 上运行，因为尽管 Windows 运行在相同的硬件上，但函数获取输入参数的约定不同。在 Windows 上，输入位于寄存器 `rcx` 中，而不是 `rdi`。抱歉，当你直接面向机器编写代码时，很难编写可移植的代码。

将代码写入内存并执行之间可能还存在另一个问题，尽管在我的架构上不会出现。指令缓存和数据缓存/总线可能不是同一个。因此，你可能会将代码作为数据写入内存，然后在相同的地址执行代码，但获取到的却是旧的缓存数据。如果是这种情况，你需要刷新缓存，你的编译器或系统会有办法做到这一点——不过这些方法并不可移植。

### 标记指针

既然我们已经放弃了编写可移植代码的任何尝试，我觉得可以向你展示一个并非完全可移植，但你通常仍能使用的技巧。我们正在为指针是简单 64 位整数的机器编写代码，并且我们可以将其视为整数。C 标准并不保证这一点，但实际上所有架构都允许我们将指针作为整数来操作，如果我们足够大胆，就可以利用这一点。

虚拟机利用这一点有一个技巧。如果我们拥有的数据具有比 `char` 更严格的对齐规则，即不能位于所有可能的地址上，那么指向这些数据的指针中就会有始终为零的位。例如，如果整数在偏移量 4 处对齐，那么最低两位必须始终为零。这意味着我们可以将这些位用于其他目的，只要记得在使用它们作为指针之前将其重置为零。想象一下，我们有一个虚拟机，它将整数表示为某种可以具有任意大小的结构，可能编码为 `int` 数组。这意味着通用整数是 `int *`。但较小的整数可以放入一个指针中，因此如果我们不需要将它们放在堆上，就可以将它们放在那里。如果指针的位 0 始终为 0，我们可以将其设置为 1，以表示我们已将实际整数放入指针中。对于小整数，我们将其上移一位，并将最低位设置为 1，这就是它们的表示形式。对于通用整数，我们有一个指针。要提取整数，检查最低位。如果为 0，则解引用；如果为 1，则将剩余位下移。这样表示小整数的位数会少一位，但你可以将所有整数保存在同一个（整数指针）结构中：

```markdown
#include 
#define smallint(i)     (int *)((i) > 1)
#define is_smallint(p)  ((int)(p) & 1)
#define get_int(p) \
(is_smallint(p) ? get_smallint(p) : (*(p)))
int main(void)
{
int *p1 = smallint(1);
int *p2 = smallint(2);
printf("%d + %d = %d\n",
get_int(p1), get_int(p2),
get_int(p1) + get_int(p2));
int i3 = 3;
p2 = &i3;
printf("%d + %d = %d\n",
get_int(p1), get_int(p2),
get_int(p1) + get_int(p2));
return 0;
}
```

我们可以利用这一点来编码我们在生成代码时分配的内存块大小。我们可以一次分配整个页面，这是必须的，因为保护位的粒度是整个页面，然后在指针的低位中编码我们分配了多少个页面。然后我们将它们打包成我称之为 JIT 指针（用于即时编译，这个术语通常用于我们动态生成代码的情况）。如果页面大小为 4k（在我的机器上是这样），那么我们有 12 位用于表示大小。通过适当的掩码操作，我们可以将指针和大小打包到一个指针中。下面的`jit_ptr()`宏使用简单的二进制或运算将大小和指针打包在一起。`jit_pages()`宏屏蔽掉低 12 位以得到大小，而`jit_func()`宏屏蔽掉大小位。该宏使用编译器扩展`__typeof__()`进行类型转换。我们不再编写可移植代码，因此我将使用我的编译器提供的内容。如果你没有`__typeof__()`或类似的东西，则必须在使用宏的地方进行强制类型转换。

```
// 你可以从 POSIX 的 sysconf(_SC_PAGESIZE) 获取 PAGESIZE；
// 来自 <unistd.h> 的 sysconf()
#define PAGESIZE 4096
// 你可以从 POSIX 的 ffs() 获取空闲位数；
// 来自 <strings.h> 的 ffs(page_size) - 1;
#define CODE_SIZE_BITS  12
#define CODE_SIZE_MASK  ((1ull << CODE_SIZE_BITS) - 1)
#define jit_ptr(f,s)    (void *)((uint64_t)f | s)
#define jit_pages(p)    ((uint64_t)p & CODE_SIZE_MASK)
// 使用编译器扩展 __typeof__ 进行强制类型转换
#define jit_func(p)     ((__typeof__(p))((uint64_t)p & CODE_PTR_MASK))
void jit_free_void(void *p)
{
free_code_block((void *)jit_func(p), jit_pages(p));
}
// 避免函数/空指针警告
#define jit_free(p) jit_free_void((void*)(p))
```

这是一个生成代码并返回指针（包含编码后的大小）的函数：

```
void *create_exec_buf(unsigned char *code, size_t size)
{
size_t pages = (size + PAGESIZE - 1) / PAGESIZE;
if (pages > MAX_CODE_PAGES) {
// 对我们来说太大，无法存储大小
return 0;
}
size_t alloc_size = PAGESIZE * pages;
char *buf = alloc_code_bock(alloc_size);
if (!buf) return 0;
memcpy(buf, code, size);
buf = set_exec_prot(buf, alloc_size);
if (!buf) return 0;
return jit_ptr(buf, pages);
}
```

你可以用它来生成新函数，而无需担心记住分配的大小：

```
typedef int (*ii_fn)(int);
ii_fn adder(int j)
{
unsigned char code[] = {
// lea eax,[rdi+] (0x87 是因为我们现在使用 32 位 int)
0x8d, 0x87, // j 从索引 2 开始...
0x00, 0x00, 0x00, 0x00,
// ret
0xc3
};
// int 从索引 2 开始，占用接下来的四个
// 字节，小端序...
unsigned char *j_code = code + 2;
for (int offset = 0; offset < 32; offset += 8) {
j_code[offset / 8] = (j >> offset) & 0xff;
}
return (ii_fn)create_exec_buf(code, sizeof code);
}
```

这里，我们生成的函数给一个整数加上一个数。这并不令人兴奋，但我不想列出太长的机器码。

你像这样使用生成的函数，并且必须记得在使用完毕后调用`jit_free()`释放它们：

```
ii_fn add2 = adder(2);
ii_fn add5 = adder(5);
for (int i = 0; i < 5; i++) {
printf("%d, %d, %d\n", i,
jit_func(add2)(i), jit_func(add5)(i));
}
jit_free(add2);
jit_free(add5);
```

如果你没有从页面对齐中获得 12 位，而是少得多，你也可以将大小编码在高位中。在 x64 架构上，指针是 64 位，但只使用了其中的 48 位。其余位留给未来扩展。因此，你有 16 个高位可以自由使用！制定机器架构的人知道我们会做类似的事情，所以他们制定了规则来阻止它。我们不能随意设置这些位，并依赖系统忽略它们。相反，所有高位必须与第 47 位相同。如果第 47 位被设置，所有高位都必须被设置。如果第 47 位是零，所有高位都必须为零。这并非严格的加密，因此我们可以轻松绕过他们为防止我们做我们现在正在做的事情而制定的规则。^(¹¹) 我们可以通过将大小左移 48 位来将其放入高 16 位。当我们想要取回大小时，我们将大小右移回来。当我们想要将指针用作实际指针时，我们移除大小并将高位设置为其规范形式：

```
#define CODE_SIZE_BITS  16
#define MAX_CODE_PAGES  ((1ull << CODE_SIZE_BITS) - 1)
#define CODE_PTR_MASK   ((1ull << 48) - 1)
#define jit_ptr(f,s) \
(void *)(((uint64_t)f & CODE_PTR_MASK) | ((uint64_t)s << 48))
// 如果第 47 位被设置，则高 16 位被设置
#define upper_bits(p) \
~(((uint64_t)p & (1ull << 47)) - 1)
#define lower_bits(p) \
((uint64_t)p & CODE_PTR_MASK)
#define canonical_ptr(p) \
(lower_bits(p) | upper_bits(p))
// 使用编译器扩展 __typeof__ 进行类型转换
#define jit_func(p) \
((__typeof__(p))(canonical_ptr(p)))
```

我不建议你以这种方式使用高位，但如果你愿意，也可以这样做。当机器最终更新以使用更多位时，你会面临风险，但对于这种底层代码以及代码生成来说，这可能是你愿意付出的代价。

脚注 1   2
```