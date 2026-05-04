# 22. 策略

你会惊讶地发现，你可能在日常与标准库的交互中已经使用过策略模式。毕竟，每当你指定特定的排序算法时，你就是在指定一种排序*策略*，即为整个算法提供部分定义：

```
vector values{3,1,5,2,4};
sort(values.begin(), values.end(), less{});
for (int x : values)
cout << x << ' '; // 1 2 3 4 5
```

在上述代码中，函数`less`是整个排序算法的一种排序策略。`less`只是`<`运算符的一个包装模板函数，因此排序操作会按从小到大的顺序排列元素。

用函数式编程的术语来说，`sort()`是一个*高阶函数*，即一个接受其他函数的函数。C++ 提供了两种实现方式：

*   函数将另一个函数作为模板参数。这对客户端不友好，因为代码补全提示不会提供关于函数参数签名的任何信息。

*   函数将另一个函数作为实际的函数指针、`std::function`或类似形式。这要友好得多，因为你可以看出函数参数应采用何种形式。

至于函数参数的实际构造方式，在诸如`sort()`这样的算法中，策略既可以作为对某个可调用结构（例如，仿函数）的引用来提供，也可以使用 lambda 表达式就地提供：

```
vector values{3,1,5,2,4};
sort(values.begin(), values.end(),
= { return a > b; });
for (int x : values)
cout << x << ' '; // 5 4 3 2 1
```

虽然`sort()`中使用的策略是短暂的（它仅在调用期间存在），但这并不妨碍你将策略保存在变量中，并在需要时重复使用。将策略定义为类有许多优点，包括：

*   基于类的策略可以是有状态的。
*   一个策略可以由多个方法组成，所有这些方法描述了一个策略的组成部分。
*   策略可以继承其他策略，从而便于复用。
*   策略依赖关系可以使用接口而非函数签名来描述。
*   可以在 IoC 容器中配置选定的默认策略。

换句话说，将策略定义为类可能非常有用，尤其是在策略复杂、可配置或由多个部分组成的情况下。

用 C++ 的术语来说，策略的另一个说法是*策略（policy）*。

## 动态策略

假设你决定获取一个包含多个字符串的数组或向量，并将它们输出为一个列表，例如：

*   就像
*   这样
*   展示

如果你考虑不同的输出格式，你可能会知道需要获取每个元素并为其添加一些额外的标记。但对于 HTML 或 LaTeX 这类语言，列表还需要起始和结束标签或标记。

我们可以为渲染列表制定一个策略：

*   渲染开始标签/元素。
*   对于每个列表项，渲染该项。
*   渲染结束标签/元素。

可以为不同的输出格式制定不同的策略，然后可以将这些策略输入到一个通用的、不变的算法中，以生成文本。

这是另一种以动态（运行时可替换）和静态（模板组合、固定）形式存在的模式。让我们来看看这两种形式。

我们的目标是以以下格式打印一个简单的文本项列表：

```
enum class OutputFormat
{
markdown,
html
};
```

我们策略的骨架将在以下基类中定义：

```
struct ListStrategy
{
virtual void start(ostringstream& oss) {};
virtual void add_list_item(ostringstream& oss,
const string& item) {};
virtual void end(ostringstream& oss) {};
};
```

我们决定将基类设计为非抽象类；这样，它实际上就是一种空对象（如果你需要的话）。其意图是，继承者可以只覆盖必要的方法，而其他方法则保留其无操作实现。

现在让我们转到文本处理组件。这个组件会有一个特定于列表的成员函数，比如叫做`append_list()`。

```
struct TextProcessor
{
void append_list(const vector items)
{
list_strategy->start(oss);
for (auto& item : items)
list_strategy->add_list_item(oss, item);
list_strategy->end(oss);
}
private:
ostringstream oss;
unique_ptr list_strategy;
};
```

我们有一个名为`oss`的缓冲区，所有输出都进入其中，还有我们用于渲染列表的策略，当然还有`append_list()`，它指定了使用给定策略实际渲染列表所需执行的一系列步骤。

现在请注意这里。这里使用的组合，是允许骨架算法的具体实现的两种可能选项之一。另一种方式是，我们可以将诸如`add_list_item()`之类的函数添加为虚成员，供派生类覆盖：这正是模板方法模式所做的。

无论如何，回到我们的讨论。我们现在可以继续为列表实现不同的策略，例如`HtmlListStrategy`：

```
struct HtmlListStrategy : ListStrategy
{
void start(ostringstream& oss) override
{
oss \n";
}
void end(ostringstream& oss) override
{
oss \n";
}
void add_list_item(ostringstream& oss, const string& item) override
{
oss " \n";
}
};
```

通过实现这些覆盖，我们填补了指定如何处理列表的空白。我们会以类似的方式实现`MarkdownListStrategy`，但由于 Markdown 不需要开始/结束标签，我们只需覆盖`add_list_item()`函数：

```
struct MarkdownListStrategy : ListStrategy
{
void add_list_item(ostringstream& oss,
const string& item) override
{
oss << " * " << item;
}
};
```

我们现在可以开始使用`TextProcessor`，向其提供不同的策略并获得不同的结果，例如：

```
TextProcessor tp{OutputFormat::markdown};
tp.append_list({"foo", "bar", "baz"});
cout << tp.str() << endl;
// * foo
// * bar
// * baz
```

我们可以让策略在运行时切换——这正是我们称此实现为*动态*策略的原因。这通过`set_output_format()`函数实现，其实现很简单：

```
void set_output_format(const OutputFormat format)
{
switch(format)
{
case OutputFormat::markdown:
list_strategy = make_unique();
break;
case OutputFormat::html:
list_strategy = make_unique();
break;
}
}
```

现在，从一个策略切换到另一个策略很简单，你可以立即看到结果：

```
tp.clear(); // 清除文本处理器的缓冲区
tp.set_output_format(OutputFormat::Html);
tp.append_list({"foo", "bar", "baz"});
cout 
//   foo
//   bar
//   baz
// 
```



## 静态策略

借助模板的魔力，你可以将任何策略直接嵌入到类型中。只需对 `TextStrategy` 类进行极小的改动：

```
template 
struct TextProcessor
{
void append_list(const vector items)
{
list_strategy.start(oss);
for (auto& item : items)
list_strategy.add_list_item(oss, item);
list_strategy.end(oss);
}
// 其他函数保持不变
private:
ostringstream oss;
LS list_strategy; // 在此处实例化策略
};
```

所有改动仅在于：我们添加了 `LS` 模板参数，创建了一个该类型的成员策略，并开始使用它来替代之前使用的指针。`append_list()` 的执行结果完全相同。

```
// markdown
TextProcessor tpm;
tpm.append_list({"foo", "bar", "baz"});
cout  tph;
tph.append_list({"foo", "bar", "baz"});
cout << tph.str() << endl;
```

上述示例的输出与动态策略相同。请注意，我们必须创建两个 `TextProcessor` 实例，每个实例都使用不同的列表处理策略。

## 总结

策略设计模式允许你定义算法的骨架，然后通过组合来提供缺失的实现细节。这种方法存在不同的变体：

*   **函数式策略**：将策略作为函数对象或 lambda 表达式传递，通常你并不打算长期持有它。

*   **动态策略**：保留指向所用策略的指针/引用。想切换到不同的策略？只需更改引用即可。简单！

*   **静态策略**：要求在编译时选择策略并坚持使用——之后没有更改的余地。

应该使用动态策略还是静态策略？动态策略允许在对象构造后重新配置。想象一个控制文本输出形式的 UI 设置：你更愿意拥有一个可切换的 `TextProcessor`，还是两个类型分别为 `TextProcessor<MarkdownStrategy>` 和 `TextProcessor<HtmlStrategy>` 的变量？这完全取决于你。

最后一点，你可以限制类型所接受的策略集合：与其允许通用的 `ListStrategy` 参数，不如使用 `std::variant` 来列出唯一允许传入的类型。

