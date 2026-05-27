# 二十二、策略

假设您决定接受一个包含几个字符串的数组或向量，并将它们作为一个列表输出，
*   仅仅
*   喜欢
*   这

如果您考虑不同的输出格式，您可能知道您需要获取每个元素并使用一些附加标记输出它。但是对于 HTML 或 LaTeX 这样的语言，列表也需要开始和结束标签或标记。这两种格式的列表处理既相似(需要输出每一项)，又不同(输出项的方式)。每一个都可以用单独的策略来处理。

我们可以制定一个呈现列表的策略:
*   呈现开始标记/元素。
*   对于每个列表项，呈现该项。
*   呈现结束标记/元素。

可以为不同的输出格式制定不同的策略，然后可以将这些策略输入到一个通用的、不变的算法中来生成文本。

这是另一种存在于动态(运行时可替换)和静态(模板合成、固定)实例中的模式。让我们来看看他们两个。

## 动态策略

因此，我们的目标是以下列格式打印一个简单的文本项列表:
```cpp
enum class OutputFormat
{
  markdown,
  html
};
```

我们的策略框架将在下面的基类中定义:
```cpp
struct ListStrategy
{
  virtual void start(ostringstream& oss) {};
  virtual void add_list_item(ostringstream& oss, const string& item) {};
  virtual void end(ostringstream& oss) {};
};
```

现在让我们跳到我们的文本处理组件。这个组件有一个特定于列表的成员函数，比如说，`append_list()`。
```cpp
struct TextProcessor
{
  void append_list(const vector<string> items)
  {
    list_strategy->start(oss);
    for (auto& item : items)
      list_strategy->add_list_item(oss, item);
    list_strategy->end(oss);
  }
private:
  ostringstream oss;
  unique_ptr<ListStrategy> list_strategy;
};
```

所以我们有一个名为`oss`的缓冲区，所有的输出都放在这里，这是我们用来呈现列表的策略，当然还有`append_list()`，它指定了使用给定策略来实际呈现一个列表所需要采取的一组步骤。

现在，注意这里。如前所述，组合是骨架算法的具体实现的两个可能选项之一。

相反，我们可以添加像`add_list_item()`这样的函数作为虚拟成员，由派生类重写:这就是模板方法模式所做的。

不管怎样，回到我们的讨论。我们现在可以继续为列表实现不同的策略，比如一个`HtmlListStrategy`:
```cpp
struct HtmlListStrategy : ListStrategy
{
  void start(ostringstream& oss) override
  {
    oss << "<ul>\n";
  }
  void end(ostringstream& oss) override
  {
    oss << "</ul>\n";
  }
  void add_list_item(ostringstream& oss, const string& item) override
  {
    oss << "<li>" << item << "</li>\n";
  }
};
```

通过实现覆盖，我们填补了指定如何处理列表的空白。我们将以类似的方式实现一个`MarkdownListStrategy`,但是因为 Markdown 不需要开始/结束标签，我们将只使用`override`的`add_list_item()`函数:
```cpp
struct MarkdownListStrategy : ListStrategy
{
  void add_list_item(ostringstream& oss,
                     const string& item) override
  {
    oss << " * " << item << endl;
  }
};
```

我们现在可以开始使用`TextProcessor`，给它输入不同的策略，得到不同的结果。例如:
```cpp
TextProcessor tp;
tp.set_output_format(OutputFormat::markdown);
tp.append_list({"foo", "bar", "baz"});
cout << tp.str() << endl;

// Output:
// * foo
// * bar
// * baz
```

我们可以规定策略在运行时是可切换的——这就是为什么我们称这个实现为动态策略。这是在`set_output_format()`函数中完成的，它的实现很简单:
```cpp
void set_output_format(const OutputFormat format)
{
  switch(format)
  {
    case OutputFormat::markdown:
      list_strategy = make_unique<MarkdownListStrategy>();
      break;
    case OutputFormat::html:
      list_strategy = make_unique<HtmlListStrategy>();
    break;
  }
}
```

现在，从一种策略切换到另一种策略是很简单的，您可以立即看到结果:
```cpp
tp.clear(); // clears the buffer
tp.set_output_format(OutputFormat::Html);
tp.append_list({"foo", "bar", "baz"});
cout << tp.str() << endl;

// Output:
// <ul>
//   <li>foo</li>
//   <li>bar</li>
//   <li>baz</li>
// </ul>
```

## 静态策略

多亏了模板的魔力，你可以将任何策略嵌入到类型中。仅需要对`TextProcessor`类进行最小的修改:
```cpp
template <typename LS>
struct TextProcessor
{
  void append_list(const vector<string> items)
  {
    list_strategy.start(oss);
    for (auto& item : items)
       list_strategy.add_list_item(oss, item);
    list_strategy.end(oss);
  }
  // other functions unchanged
private:
  ostringstream oss;
  LS list_strategy;
};
```

前面所发生的一切就是我们添加了`LS`模板参数，用这种类型创建了一个成员策略，并开始使用它来代替之前的指针。`append_list()`的结果是相同的:
```cpp
// markdown
TextProcessor<MarkdownListStrategy> tpm;
tpm.append_list({"foo", "bar", "baz"});
cout << tpm.str() << endl;

// html
TextProcessor<HtmlListStrategy> tph;
tph.append_list({"foo", "bar", "baz"});
cout << tph.str() << endl;
```

前面示例的输出与动态策略的输出相同。请注意，我们已经制作了两个`TextProcessor`实例，每个都有不同的列表处理策略。

## 摘要

策略设计模式允许您定义算法的框架，然后使用组合来提供与特定策略相关的缺失的实现细节。这种方法有两种表现形式:
*   动态策略只是保存一个指向所用策略的指针/引用。想换个不同的策略吗？换个参照物就行了。放轻松！
*   静态策略要求您在编译时选择策略并坚持下去——以后没有改变主意的余地。

应该使用动态策略还是静态策略？嗯，动态的允许你在对象被构造后重新配置它们。想象一个控制文本输出形式的 UI 设置:你更愿意拥有一个可切换的`TextProcessor`还是两个类型为`TextProcessor<MarkdownStrategy>`和`TextProcessor<HtmlStrategy>`的变量？这真的取决于你。

最后，您可以约束一个类型所采用的策略集:不允许使用一般的`ListStrategy`参数，而是可以使用一个`std::variant`来列出唯一允许传入的类型。