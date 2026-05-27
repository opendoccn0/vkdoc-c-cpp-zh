# 15. 解释器

你可能已经猜到，解释器设计模式的目标是解释输入，特别是*文本*输入——不过，公平地说，这其实并不重要。解释器的概念直接与编译器理论以及大学里讲授的类似课程相关。由于我们在这里没有足够的篇幅深入探讨不同类型解析器等的复杂性，本章的目的仅仅是展示一些你可能想要解释的内容的例子。

以下是一些相当明显的例子：

*   像`42`或`1.234e12`这样的数字字面量需要被解释，以便高效地以二进制形式存储。在C++中，这些操作既可以通过C语言API（如`stof()`）实现，也可以通过更复杂的库（如`Boost.LexicalCast`）实现。

*   正则表达式帮助我们找到文本中的模式，但它们本身是一种独立的、嵌入式的领域特定语言。自然，在使用它们之前，必须正确地解释它们。

*   任何结构化数据，无论是CSV、XML、JSON还是更复杂的数据，在使用之前都需要进行解释。

*   在解释器应用的顶峰，我们有成熟的编程语言。毕竟，像C或Python这样的语言的编译器或解释器，在生成可执行代码之前，必须真正理解该语言。

鉴于与解释相关的挑战的多样性和广泛性，我们只需看一些例子。这些例子旨在说明如何构建一个解释器：要么从头开始构建，要么利用一个能在工业规模上完成这些工作的库。

## 解析整数

数字的解析是一项关键操作，经常被算法交易系统的开发者优化（重新设计）。标准库提供的默认实现非常灵活，可以处理多种不同的数字格式，但在现实生活中，股票市场通常以单一的统一格式（例如，仅限正整数）向你提供数据，这使我们能够用灵活性换取性能，并创建速度更快（数量级）的解析器。

考虑一个像`atoi()`这样的方法。这个方法非常强大：它不仅能解析字符串`"12345"`，还能执行以下操作：

*   执行验证，如果数字无法解析则返回一个错误值。

*   解析以零（例如`007`）或加号（例如`+88`）为前缀的数字。

*   解析带有小数点的数字（即使它们是整数）。

*   检测大于最大值或小于最小值的数字。

一个类似的函数`stoi()`使用异常，这样解析无效数据不会导致未定义行为。

这一切都很好，但如果我们的数据总是有效且落在某个可预测的范围内（正如市场资产价格通常那样），这些功能就完全多余了。因此，我们可以摒弃各种花哨的功能，定义一个像这样的函数：

```cpp
int better_atoi(const char* str)
{
    int val{0};
    while(*str) {
        val = val*10 + (*str++ - '0');
    }
    return val;
}
```

在我的机器上，这个函数相比系统调用提供了五倍的性能提升。我相信你会同意，对于一个零投入的实现来说，这是一个非常大的性能提升！

一个在算法交易系统中“实战”使用的真实世界整数解析函数，提供了亚纳秒级的性能，这意味着与标准的`atoi()`调用相比，性能提升了25倍。对于这样的实现，仅靠C++是不够的，这迫使我们深入SIMD内部指令的领域。

## 数值表达式求值器

假设我们决定解析*非常*简单的数学表达式，例如`3+(5-4)`，也就是说，我们将自己限制在加法、减法和圆括号内。我们想要一个能够读取此类表达式并计算其最终值的程序。

我们将*手工*构建这个计算器，而不借助任何解析框架。这应该能突出显示解析文本输入所涉及的*一些*复杂性。

### 词法分析

解释表达式的第一步称为*词法分析*，它将字符序列转换为*词法单元*序列。一个词法单元通常是一个基本的语法元素，我们最终应该得到一个由这些元素组成的扁平序列。在我们的例子中，一个词法单元可以是：

*   一个整数

*   一个运算符（加号或减号）

*   一个左括号或右括号

因此，我们可以定义以下结构：

```cpp
struct Token
{
    enum Type { integer, plus, minus, lparen, rparen } type;
    string text;
    explicit Token(Type type, const string& text)
        : type{type}, text{text} {}
    friend ostream& operator<<(ostream& os, const Token& obj)
    {
        return os << "`" << obj.text << "`";
    }
};
```

你会注意到`Token`不是一个`enum`，因为除了类型之外，我们还想存储与该词法单元相关的文本，因为它并不总是预定义的。在这个特定的例子中，我们将词法单元存储为`string`，而如果我们假设词法单元的生命周期与输入相同且不需要修改，我们可以改用`string_view`。

所以现在，给定一个包含表达式的`string`，我们可以定义一个词法分析过程，将文本输入转换为`vector<Token>`：

```cpp
vector<Token> lex(const string& input)
{
    vector<Token> result;
    for (int i = 0; i < input.size(); ++i)
    {
        switch (input[i])
        {
            case '+':
                result.emplace_back(Token::plus, "+");
                break;
            case '-':
                result.emplace_back(Token::minus, "-");
                break;
            case '(':
                result.emplace_back(Token::lparen, "(");
                break;
            case ')':
                result.emplace_back(Token::rparen, ")");
                break;
            default:
                // 数字 ???
        }
    }
}
```

解析预定义的词法单元很容易。事实上，我们可以将它们添加为一个`map`来简化事情。但解析数字就没那么容易了。如果我们遇到一个`1`，我们应该等待并查看下一个字符是什么。为此，我们定义了一个单独的程序：

```cpp
ostringstream buffer;
buffer << input[i];
while (i + 1 < input.size() && isdigit(input[i + 1]))
    buffer << input[++i];
string str = buffer.str();
if (str.size() > 0)
    result.emplace_back(Token::integer, str);
```

基本上，当我们持续读取（泵入）数字时，我们将它们添加到缓冲区。完成后，我们从整个缓冲区创建一个`Token`并将其添加到结果`vector`中——这可以在我们遇到非数字字符（如括号）时发生，或者在我们到达输入末尾时发生。

### 解析

*解析*的过程是将一系列标记转换为有意义的、通常是面向对象的结构。在顶层，拥有一个所有树元素都实现的抽象父类型通常很有用：

```cpp
struct Element
{
    virtual int eval() const = 0;
};
```

该类型的`eval()`函数用于计算此元素的数值。接下来，我们可以创建一个用于存储整数值（例如1、5或42）的元素：

```cpp
struct Integer : Element
{
    int value;
    explicit Integer(const int value)
        : value(value) {}
    int eval() const override { return value; }
};
```

如果我们没有`Integer`，那么我们必须有一个操作，例如加法或减法。在我们的例子中，所有操作都是*二元*的，这意味着它们有两个部分。例如，我们模型中的`2+3`可以用伪代码表示为`BinaryOperation{Literal{2}, Literal{3}, addition}`：

```cpp
struct BinaryOperation : Element
{
    enum Type { addition, subtraction } type;
    shared_ptr<Element> lhs, rhs;
    int eval() const override
    {
        if (type == addition)
            return lhs->eval() + rhs->eval();
        return lhs->eval() - rhs->eval();
    }
};
```

请注意，在上面的代码中，我使用了`enum`而不是`enum class`，以便稍后可以编写`BinaryOperation::addition`。

无论如何，让我们继续解析过程。我们需要做的就是把一系列`Token`转换成一个由`Expression`组成的二叉树。从开始看，它可能如下所示：

```cpp
shared_ptr<Element> parse(const vector<Token>& tokens)
{
    auto result = make_unique<BinaryOperation>();
    bool have_lhs = false; // 这需要一些解释 :)
    for (size_t i = 0; i < tokens.size(); i++)
    {
        auto token = tokens[i];
        switch(token.type)
        {
            // 依次处理每个标记
        }
    }
    return result;
}
```

我们唯一需要讨论的是`have_lhs`变量。请记住，我们试图得到的是一个树，并且在该树的*根*节点，我们期望得到一个`BinaryExpression`，根据定义，它有左侧和右侧。但是，当我们遇到一个数字时，我们如何知道它是表达式的左侧还是右侧呢？没错，我们不知道，这就是我们跟踪这个变量的原因。

现在让我们逐个情况进行分析。首先，整数——这些直接映射到我们的`Integer`结构，所以我们所要做的就是将文本转换为数字。（顺便提一下，如果我们愿意，也可以在词法分析阶段完成此操作。）

```cpp
case Token::integer:
{
    int value = boost::lexical_cast<int>(token.text);
    auto integer = make_shared<Integer>(value);
    if (!have_lhs) {
        result->lhs = integer;
        have_lhs = true;
    }
    else result->rhs = integer;
}
```

`plus`和`minus`标记简单地决定了我们当前正在处理的操作的类型，因此它们很容易处理：

```cpp
case Token::plus:
    result->type = BinaryOperation::addition;
    break;
case Token::minus:
    result->type = BinaryOperation::subtraction;
    break;
```

然后是左括号。是的，只有左括号，我们没有显式地检测右括号。基本上，这里的想法很简单：找到匹配的右括号（我现在忽略嵌套括号），提取出整个子表达式，递归地调用`parse()`进行解析，并将其设置为当前正在处理的表达式的左侧或右侧：

```cpp
case Token::lparen:
{
    int j = i;
    for (; j < tokens.size(); ++j)
        if (tokens[j].type == Token::rparen)
            break;
    vector<Token> subexpression(&tokens[i + 1], &tokens[j]);
    auto element = parse(subexpression);
    if (!have_lhs)
    {
        result->lhs = element;
        have_lhs = true;
    }
    else result->rhs = element;
    i = j; // 前进
}
```

在现实场景中，您会希望在其中加入更多的安全特性：不仅仅是处理嵌套括号（我认为这是必须的），还要处理右括号缺失的错误表达式。如果它确实缺失了，您会如何处理？抛出异常？尝试解析剩余部分并假设右括号在最后？还是其他方法？所有这些问题都留给读者作为练习。

从C++本身的经验来看，我们知道为解析错误生成有意义的错误消息是*非常*困难的。事实上，您会发现一种称为*跳过*的现象，当不确定时，词法分析器或解析器会尝试跳过不正确的代码，直到遇到有意义的内容：静态分析工具正是采用了这种方法，以便在用户输入不完整代码时也能正确工作。

### 使用词法分析器和解析器

在实现了`lex()`和`parse()`之后，我们终于可以解析表达式并计算其值了：

```cpp
string input{ "(13-4)-(12+1)" };
auto tokens = lex(input);
auto parsed = parse(tokens);
cout << input << " = " << parsed->eval() << endl;
// 输出 "(13-4)-(12+1) = -4"
```

# 使用 Boost.Spirit 进行解析

在现实世界中，除非涉及 SIMD 等微优化，否则几乎没有人会为复杂的事情手动编写解析器。当然，如果您正在解析像 XML 或 JSON 这样的“简单”数据存储格式，手动编写解析器很容易。但是，如果您正在实现自己的 DSL（领域特定语言）或编程语言，这就不是一个选项了。

`Boost.Spirit` 是一个库，它通过提供简洁（尽管不是特别直观）的 API 来帮助创建解析器。该库并不试图显式地分离词法分析和解析阶段（除非您真的想这样做），而是允许您定义文本结构如何映射到您定义的类型对象上。

让我向您展示一些使用 `Boost.Spirit` 与 `Tlön` 编程语言的示例。^(²⁸)

## 抽象语法树

首先，您需要您的 `AST`（抽象语法树）。在这方面，我只是简单地创建了一个支持访问者设计模式的基类，因为遍历这些结构非常重要：

```
struct ast_element
{
virtual ~ast_element() = default;
virtual void accept(ast_element_visitor& visitor) = 0;
};
```

然后，这个接口被用来定义我的语言中的不同代码结构，例如：

```
struct property : ast_element
{
vector names;
type_specification type;
bool is_constant{ false };
wstring default_value;
void accept(ast_element_visitor& visitor) override
{
visitor.visit(*this);
}
};
```

这个属性的定义有四个不同的部分，每个部分都存储在一个可公开访问的字段中。请注意，它使用了 `type_specification`，它本身是另一个 `ast_element`。

`AST` 的每一个类都需要适配 `Boost.Fusion`——另一个 Boost 库，它支持编译时（元编程）和运行时算法的融合（因此得名）。适配代码非常简单：

```
BOOST_FUSION_ADAPT_STRUCT(
tlön::property,
(vector, names),
(tlön::type_specification, type),
(bool, is_constant),
(wstring, default_value)
)
```

`Spirit` 可以轻松地解析为常见的数据类型，例如 `std::vector` 或 `std::optional`。它在处理多态性方面会遇到更多问题：`Spirit` 更倾向于使用 `variant`，而不是让您的 `AST` 类型相互继承，即：

```
typedef variant class_member;
```

## 解析器

`Boost.Spirit` 允许我们将解析器定义为一组规则。所使用的语法与正则表达式或 BNF 表示法非常相似，不同之处在于运算符放在符号*之前*，而不是之后。以下是一个示例规则：

```
class_declaration_rule %=
lit(L"class ") >> +(alnum) % '.'
>> -(lit(L"(") >> -parameter_declaration_rule % ',' >> lit(")"))
>> "{"
>> *(function_body_rule | property_rule | function_signature_rule)
>> "}";
```

上述规则期望类声明以单词 `class` 开头。然后期望一个或多个单词（每个单词由一个或多个字母数字字符组成，因此是 `+(alnum)`），用句点 `'.'` 分隔——这就是 `%` 运算符的用途。你可能已经猜到，结果会映射到一个 `vector`。随后，在花括号之后，我们期望零个或多个函数、属性或函数签名的定义——这些字段将映射到我们之前使用 `variant` 定义的内容。

自然，某个元素是整个 `AST` 元素层次结构的“根”。在我们的例子中，这个根被称为 `file`（惊讶吧！），下面是一个既能解析文件又能漂亮打印它的函数：

```
template
wstring parse(Iterator first, Iterator last)
{
using spirit::qi::phrase_parse;
file f;
file_parser fp{};
auto b = phrase_parse(first, last, fp, space, f);
if (b)
{
return TLanguagePrinter{}.pretty_print(f);
}
return wstring(L"FAIL");
}
```

`TLanguagePrinter` 类型本质上是一个访问者，它知道如何以特定语言（例如 C++）渲染我们的 `AST`。

## 打印机

解析完语言后，我们可能想要编译它，或者在我的例子中，将其转译成另一种语言。考虑到我们之前已经在整个 `AST` 层次结构中实现了 `accept()` 方法，这相当容易。

唯一的挑战是如何处理 `variant` 类型，因为它们需要特殊的访问者。对于 `std::variant`，你需要的是 `std::visit()`，但由于我们使用的是 `boost::variant`，需要调用的函数是 `boost::accept_visitor()`。这个函数要求你提供一个继承自 `static_visitor` 的类的实例，并为每种可能的类型提供函数调用重载。以下是一个示例：

```
struct default_value_visitor : static_visitor
{
cpp_printer& printer;
explicit default_value_visitor(cpp_printer& printer)
: printer{printer} {}
void operator()(const basic_type& bt) const
{
// 对于标量值，我们直接输出其默认值
printer.buffer operator()(e.type);
printer.buffer << ", ";
}
printer.backtrack(2);
}
};
```

然后你可以调用 `accept_visitor(foo, default_value_visitor{...})`，根据 `variant` 中实际存储的对象类型，将调用正确的重载。

## 总结

相对而言，解释器设计模式有些不太常见——如今构建解析器的挑战被认为并非必要，这就是为什么我看到许多大学的计算机科学课程正在移除它。此外，除非你计划从事语言设计或静态代码分析工具制作等工作，否则你不太可能发现构建解析器的技能有很高的需求。

话虽如此，解释的挑战是计算机科学中一个完全独立的领域，设计模式书籍中的单一章节无法合理地全面涵盖。如果你对这个主题感兴趣，我建议你查看诸如 `Lex/Yacc`、`ANTLR` 等专门用于词法分析器/解析器构建的框架。我还建议为流行的 IDE 编写静态分析插件——这是感受真实 `AST` 外观以及如何遍历和修改它们的好方法。

脚注 1