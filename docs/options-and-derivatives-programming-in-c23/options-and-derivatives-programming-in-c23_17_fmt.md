# 17. 处理金融数据

处理 XML 格式的金融数据涉及从包含金融数据的 XML 文件中提取、解析和分析信息。XML（可扩展标记语言）是一种流行的结构化数据格式，广泛应用于包括金融在内的多个行业。

在本章中，我们将分享一份关于如何处理 XML 格式金融数据的入门指南。

## 金融领域中的 XML 简介

XML 代表“可扩展标记语言”。它是一种广泛使用的标记语言，旨在存储和传输结构化数据。XML 并不规定数据的含义，而是描述其结构。它提供了一种定义自定义标签和元素的方法，用于以人类可读和机器可读的格式组织和表示数据。

XML 的主要特性包括：

*   **分层结构：** XML 文档由具有嵌套元素的分层结构组成，类似于 HTML 或其他标记语言。元素被包含在开始和结束标签内。
*   **标签和元素的使用：** XML 使用标签来定义元素及其关系。标签被括在尖括号中（例如，`<tag>`）。元素可以拥有提供元素附加信息的属性。
*   **自描述格式：** XML 文档是自描述的，这意味着它们既包含数据，也包含关于数据结构的信息。这使得人类和机器都能轻松理解数据。
*   **可定制性：** 与 HTML 等预定义语言不同，XML 允许用户定义自己的自定义标签和元素，使其在各种应用中具有高度通用性。
*   **基于文本：** XML 文件是人类可读的，因为它们基于文本，并且可以使用简单的文本编辑器进行编辑。
*   **平台无关性：** XML 是平台无关的，可以在各种操作系统和编程语言上使用。

XML 通常用于不同系统、应用程序和平台之间的数据交换，允许数据在不同环境中共享和处理。以 XML 格式存储的数据可以针对文档类型定义（DTD）或 XML 模式进行验证，确保数据符合预定义的结构。

XML 中的“可扩展”表明了其可扩展性；可以轻松添加新的标签和元素以适应不断变化的数据需求。

### XML 在金融领域的应用

由于 XML 能够表示结构化数据并促进不同系统、应用程序和组织之间的数据交换，它在金融行业有多种用途。以下是 XML 在金融领域的一些应用方式：

*   **数据交换：** 金融机构通常需要与其他组织（如监管机构、交易伙伴和客户）交换数据。XML 提供了一种标准化的数据表示格式，使得准确共享和解释金融信息更加容易。
*   **消息传递与协议：** 基于 XML 的消息传递协议用于金融服务中的通信。例如，FIX（金融信息交换）协议使用 XML 消息来促进经纪商和交易所等金融实体之间的交易执行通信。
*   **数据集成：** 金融组织处理来自各种来源的广泛数据，例如市场数据源、交易执行系统、风险管理系统等。XML 通过提供一种通用格式来组合和分析不同类型的数据，从而实现数据集成。
*   **监管报告：** 监管机构要求金融机构报告各种金融活动的数据。XML 用于准确构建和传输监管报告，确保符合 MiFID II、多德-弗兰克法案等法规。
*   **SWIFT 消息：** 用于国际金融交易的 SWIFT（环球银行金融电信协会）消息通常以 XML 格式表示。SWIFT 消息是标准化的，用于各种目的，包括资金转账、证券交易和跟单信用证。
*   **财务报表：** XML 可用于表示财务报表和报告。金融机构通常需要生成财务报表并与审计师、投资者和其他利益相关者进行交换。
*   **数据源：** XML 用于金融数据源，向交易系统、分析工具和其他应用程序提供实时或历史市场数据。
*   **投资组合与账户管理：** XML 可用于表示和交换有关投资组合、持仓和账户的信息，以便在金融机构及其客户之间进行交换。
*   **支付与发票：** 像 ISO 20022 这样基于 XML 的格式用于表示支付消息、发票和汇款信息。这有助于实现安全、标准化的支付处理。
*   **风险管理：** XML 可用于表示风险评估和管理数据，帮助金融机构有效地分析和降低风险。

## 理解 XML 结构

理解 XML 结构是处理 XML 格式金融数据的关键步骤。XML（可扩展标记语言）使用分层结构，通过嵌套元素、属性和文本内容来组织数据。

以下是关于理解 XML 结构的更详细说明。

### XML 标签和元素

XML 文档由包含在开始和结束标签内的元素组成。例如：

```xml
<Transaction>
  <Date>2023-08-19</Date>
  <Amount>1000.00</Amount>
  <Currency>USD</Currency>
</Transaction>
```

在此示例中，`<Transaction>` 是父元素，而 `<Date>`、`<Amount>` 和 `<Currency>` 是子元素。

### 属性

元素也可以拥有属性，这些属性是与元素关联的附加信息片段。属性提供关于元素的元数据或特性。例如：

```xml
<Account id="12345" type="Savings">
  <Balance>5000.00</Balance>
</Account>
```

在这种情况下，`<Account>` 元素具有 `id` 和 `type` 属性。而余额的数据则存储为一个新元素。

### 层次结构与嵌套

XML 元素可以嵌套在其他元素中，从而形成层次结构。这反映了不同数据点之间的关系。例如：

```xml
<Portfolio>
  <Account>
    <Balance>100000.00</Balance>
  </Account>
</Portfolio>
```

元素可以包含文本内容，这些文本内容代表了与该元素关联的实际数据。例如，前面例子中的 `<Balance>` 元素就包含了作为文本内容的货币值。

XML 文档还可以使用命名空间来避免命名冲突并对元素进行分类。命名空间通过命名空间声明来定义，如下面的 XML 片段所示：

```xml
<Transaction xmlns:ns="http://example.com/finance">
  <!-- 使用 ns 命名空间的元素 -->
</Transaction>
```

在此示例中，`xmlns:ns` 属性为 `Transaction` 元素定义了一个命名空间。

### XML 模式 (XSD) 与文档类型定义 (DTD)

XML 模式和 DTD 用于定义 XML 文档应遵循的结构和规则。它们规定了有效的元素、属性、数据类型及其关系。使用模式或 DTD 可以确保一致性，并有助于验证 XML 数据。

理解 XML 结构至关重要，因为它指导你如何导航和从 XML 文件中提取数据。在处理金融数据时，你需要知道哪些元素包含相关信息、它们的属性以及它们是如何按层次组织的。这些知识将有助于你编写代码，从而有效地解析、提取和处理金融数据。

## C++ 中的 XML 解析

虽然 XML 解析是一项复杂的任务，但在现代 C++ 中，大部分 XML 解析工作可以通过使用各种库来完成。流行的选择包括一些开源库，例如 RapidXML 和 pugixml。

在本章的示例中，我将考虑使用 `pugixml` 库，它提供了一个高效且用户友好的 XML 解析接口。其他库也可用，并且同样能很好地工作。在本节的剩余部分，你将看到一个使用 C++ 中的 `pugixml` 进行 XML 解析的完整示例。

### 安装 pugixml 库

首先，你需要下载并安装 `pugixml` 库。你可以在其官方网站上轻松找到该库及其文档：[`https://pugixml.org/`](https://pugixml.org/)。按照必要的步骤在你的特定操作系统中安装该库。

下一步是在你的 C++ 程序中包含必要的头文件。以下是示例中需要的包含行：

```cpp
#include <iostream>
#include "pugixml.hpp"
```

### 使用 pugixml 进行 XML 解析

下一步是使用该库对给定的 XML 数据进行解析。假设你有一个名为 `financial_data.xml` 的文件，其中包含以下示例 XML 数据：

```xml
<Portfolio>
  <Account id="12345" type="Savings">
    <Balance>5000.00</Balance>
  </Account>
</Portfolio>
```

此示例定义了一个投资组合数据条目，其字段包括账户 ID、类型和余额。现在，让我们使用 `pugixml` 库来解析这个 XML：

## 使用 pugixml 库解析和分析 XML 数据

以下是一个 C++ 程序示例，演示如何使用 `pugixml` 库来解析一个金融相关的 XML 文件 (`financial_data.xml`) 并提取信息。

```cpp
int main() {
    // 加载 XML 文件
    pugi::xml_document doc;
    if (!doc.load_file("financial_data.xml")) {
        std::cerr << "加载 XML 文件时出错。" << std::endl;
        return 1;
    }
    // 访问根节点 (Portfolio)
    pugi::xml_node portfolioNode = doc.child("Portfolio");
    // 遍历 Account 节点
    for (pugi::xml_node accountNode = portfolioNode.child("Account"); accountNode; accountNode = accountNode.next_sibling("Account")) {
        // 访问属性
        std::string id = accountNode.attribute("id").as_string();
        std::string type = accountNode.attribute("type").as_string();
        // 访问 Balance 节点
        pugi::xml_node balanceNode = accountNode.child("Balance");
        double balance = balanceNode.text().as_double();
        // 打印账户信息
        std::cout << "账户 ID: " << id << std::endl;
        std::cout << "账户类型: " << type << std::endl;
        std::cout << "余额: " << balance << std::endl;
    }
    return 0;
}
```

在此示例中，我们使用 `child()` 函数访问根节点 (Portfolio)，并使用 `next_sibling()` 函数遍历每个 `Account` 节点。在循环内部，我们使用 `attribute()` 函数访问属性，并使用 `text()` 函数检索元素的文本内容。

该库中有几个关键函数用于导航 XML 结构：

*   `child(“element_name”)`：访问具有指定名称的子元素。
*   `next_sibling(“element_name”)`：移动到具有指定名称的下一个同级元素。
*   `attribute(“attribute_name”)`：访问当前元素的属性。
*   `text()`：检索当前元素的文本内容。
*   请记住根据你的特定 XML 结构和要提取的数据调整代码。

这种处理机制可以用于任何 XML 数据集。你只需要根据你的 XML 结构调整 C++ 代码，以便访问你想要提取的数据。

如你所见，`pugixml` 库通过提供简洁直观的接口简化了 XML 解析。它自动处理节点遍历、属性访问和文本内容检索。你仍然需要确保处理错误情况，例如当 XML 文件无法加载或找不到节点时。

请记住，C++ 还提供了其他可用于处理 XML 数据的库。例如，用于 XML 解析的 Boost.PropertyTree 和 TinyXML2。在开始一个新项目之前，你需要选择一个最适合你需求以及金融数据处理任务所需复杂程度的 XML 库。

### 执行数据处理与分析

提取数据后，你可以根据目标执行各种类型的分析。这可能包括计算总计、生成报告、识别趋势或基于金融数据执行计算。

以下是一个使用股票交易数据进行 XML 处理的示例。假设你有一个名为 `trading_data.xml` 的 XML 文件，其中包含股票交易信息：

```xml
AAPL
150.25

2023-08-19T10:15:00

GOOG
2800.50

2023-08-19T11:30:00
```

以下是一个 C++ 程序，演示了如何使用 `pugixml` 库处理和分析这些股票交易数据：

```cpp
#include 
#include "pugixml.hpp"
int main() {
    pugi::xml_document doc;
    if (!doc.load_file("trading_data.xml")) {
        std::cerr << "加载 XML 文件时出错。" << std::endl;
        return 1;
    }
    int totalTrades = 0;
    double totalVolumeWeightedPrice = 0.0;
    // 遍历每个 Trade 节点并计算总交易次数和成交量加权价格
    for (auto tradeNode = doc.child("Trades").child("Trade"); tradeNode; tradeNode = tradeNode.next_sibling("Trade")) {
        std::string symbol = tradeNode.child_value("Symbol");
        double price = std::stod(tradeNode.child_value("Price"));
        int quantity = std::stoi(tradeNode.child_value("Quantity"));
        std::string timestamp = tradeNode.child_value("Timestamp");
        double tradeValue = price * quantity;
        totalVolumeWeightedPrice += tradeValue;
        std::cout << "股票代码: " << symbol << std::endl;
        std::cout << "价格: " << price << std::endl;
        std::cout << "数量: " << quantity << std::endl;
        std::cout << "时间戳: " << timestamp << std::endl;
        std::cout << "交易价值: " << tradeValue << std::endl;
        std::cout << "----------------------" << std::endl;
        totalTrades++;
    }
    double averageVolumeWeightedPrice = totalVolumeWeightedPrice / totalTrades;
    std::cout << "总交易次数: " << totalTrades << std::endl;
    std::cout << "平均成交量加权价格: " << averageVolumeWeightedPrice << std::endl;
    return 0;
}
```

在此示例中，程序计算了给定股票交易数据的总交易次数、成交量加权价格和平均成交量加权价格。这演示了如何导航 XML 结构、提取数据并执行计算。计算结束时，结果通过 C++ 标准输出显示。你可以根据自己的数据使用此代码结构，只需根据实际的 XML 结构和数据处理需求调整代码即可。

### 错误处理

错误处理是 C++ 中 XML 处理的一个重要方面。它有助于程序优雅地处理意外情况，例如格式错误的 XML、缺失元素或无效数据。

`pugixml` 库提供了在 XML 解析期间检测和处理错误的机制。以下是使用 `pugixml` 库在 C++ 中执行 XML 处理错误处理的方法。

### 加载 XML 文件并检查错误

加载 XML 文件时，请检查文件是否成功加载。如果文件无法加载，则意味着 XML 文件本身存在错误或文件不存在。

```cpp
pugi::xml_document doc;
if (!doc.load_file("financial_data.xml")) {
    std::cerr << "加载 XML 文件时出错。" << std::endl;
    return 1;
}
```

### 检查节点是否存在

在访问特定元素或属性之前，最好检查它们是否存在。这是为了防止因数据缺失而导致的潜在崩溃。

```cpp
pugi::xml_node accountNode = doc.child("Portfolio").child("Account");
if (!accountNode) {
    std::cerr << "未找到 Account 节点。" << std::endl;
    return 1;
}
```

如果你的 XML 处理涉及数据转换（例如，将文本内容转换为数字）或其他可能引发异常的操作，请务必将这些操作包装在 `try-catch` 块中，以优雅地处理异常。

```cpp
try {
    double balance = accountNode.child("Balance").text().as_double();
} catch (const pugi::xml_text::convertor::convertor_error& e) {
    std::cerr << "将文本内容转换为 double 时出错: " << e.what() << std::endl;
    return 1;
}
```

### 处理缺失的属性

访问属性时，请使用 `attribute()` 函数检查属性是否存在，然后提取其值。这有助于避免因属性缺失而导致的错误。

```
pugi::xml_attribute idAttribute = accountNode.attribute("id");
if (idAttribute) {
std::string id = idAttribute.as_string();
} else {
std::cerr << "未找到属性 'id'。" << std::endl;
return 1;
}
```

## 其他错误检查技术

如果你的 XML 数据包含复杂结构或遵循特定模式，你可能希望执行额外的验证和错误检查，以确保数据符合你的预期。

首先，你可以使用 `std::cerr` 或其他日志记录机制来输出错误消息。这有助于你在开发和调试期间识别和诊断问题。通过结合这些错误处理技术，你可以创建更健壮的 XML 处理代码，优雅地处理意外情况，提供有意义的错误消息，并避免崩溃或数据损坏。

根据你的目标，你可能希望以不同的格式（例如 CSV、Excel）输出处理后的数据，或使用图表和图形将其可视化。为此，请利用相关的库或工具。

你可能还想使用不同的 XML 文件测试你的代码，以确保它能正确处理各种场景。这样，你可以根据已知数据验证结果的准确性。

你还可以检查生成的代码，寻找优化和性能改进的机会。根据 XML 文件的大小和处理任务的复杂性，你可能需要优化代码以提高性能和内存使用效率。

## 使用 HDF5 格式

HDF5（分层数据格式第 5 版）是一种数据模型、文件格式和软件库，专为高效存储和管理大型复杂数据集而设计。它通常用于科学计算、工程以及需要存储、访问和共享结构化数据的数据密集型应用。HDF5 特别适用于数据集太大而无法完全放入内存，或者数据需要分层组织的情况。

HDF5 的主要特性包括以下内容：

*   *分层结构：* HDF5 文件将数据组织成类似于文件系统的层次结构。该结构由组（类似于目录）和数据集（类似于文件）组成，允许用户为其数据创建逻辑组织。

*   *支持多种数据类型：* HDF5 支持多种数据类型，包括整数、浮点数、字符串、复数以及用户自定义类型。这种灵活性使其适用于表示各种科学和工程数据。

*   *压缩与分块：* HDF5 提供了数据压缩和分块机制，有助于减少存储需求并改善大型数据集的访问时间。

*   *高效 I/O：* HDF5 专为高效的 I/O 操作而设计，即使处理大量数据，也能高效地读写数据集。

*   *并行 I/O：* HDF5 支持并行 I/O，这对于高性能计算以及处理分布在多个进程或节点上的数据至关重要。

*   *元数据：* 元数据可以与组和数据集关联，提供关于数据的附加信息，例如单位、标签、描述等。

*   *外部链接：* HDF5 支持外部链接，允许一个文件中的数据集引用另一个文件中的数据集。这对于跨多个文件组织数据非常有用。

*   *跨平台兼容性：* HDF5 文件被设计为平台无关的，这意味着它们可以在一个系统上创建，并在另一个系统上读取，无论底层硬件和操作系统如何。

HDF5 是一种成熟的格式，其核心代码为多种编程语言提供了 API 和库。存在针对 C、C++、Fortran、Python、Java 等语言的接口。

HDF5 在广泛的领域中得到应用，包括科学模拟、图像和信号处理、气候建模、基因组学等。它特别适用于数据集太大而无法放入内存、需要在不同应用程序或研究组之间共享，或者需要复杂分层组织的场景。这些特性使得该格式在衍生品交易的金融应用中非常有用。

要使用 HDF5 文件，你通常需要使用一个 HDF5 库，例如 HDF Group 提供的库。该库允许你使用你选择的编程语言创建、读取、写入和操作 HDF5 文件。

### 使用 HDF5

在 C++ 中使用 HDF5 涉及一系列步骤，包括安装 HDF5 库、创建 HDF5 文件、写入和读取数据集，以及管理属性和组。在本节中，我们将提供关于如何在 C++ 中使用 HDF5 的基本指南。

开始之前，请确保你的系统上已安装 HDF5 库。你可以从 HDF 集团的网站下载该库并找到安装说明：[`www.hdfgroup.org/downloads/hdf5/`](https://www.hdfgroup.org/downloads/hdf5/)。

接下来，你需要在 C++ 代码中包含 HDF5 C++ 头文件：

```
#include 
#include  // HDF5 C++ 头文件
```

接下来，让我们看看如何使用 HDF5 库提供的 `H5::H5File` 类创建一个 HDF5 文件。我们假设你可以创建数据集并向其中写入数据。

```
int main() {
H5::H5File file("example.h5", H5F_ACC_TRUNC);
const int data[4][4] = {
{1, 2, 3, 4},
{5, 6, 7, 8},
{9, 10, 11, 12},
{13, 14, 15, 16}
};
hsize_t dims[2] = {4, 4};
H5::DataSpace dataspace(2, dims);
H5::DataSet dataset = file.createDataSet("my_dataset", H5::PredType::NATIVE_INT, dataspace);
dataset.write(data, H5::PredType::NATIVE_INT);
// 读取数据集：
//      使用以下代码从数据集中读取数据：
int readData[4][4];
dataset.read(readData, H5::PredType::NATIVE_INT);
// 创建和管理组：
// 你可以创建组来分层组织数据：
H5::Group group = file.createGroup("/my_group");
// 属性：
// 你可以将属性附加到数据集和组：
H5::Attribute attr =
dataset.createAttribute(
"units",H5::PredType::C_S1, H5::DataSpace(H5S_SCALAR));
const char* units = "pixels";
attr.write(H5::PredType::C_S1, units);
//            错误处理：
//            使用 try-catch 块处理错误：
try {
// HDF5 操作
} catch (H5::Exception& e) {
e.printErrorStack();
return -1;
}
// 关闭资源：
//  完成操作后，请确保关闭数据集、数据空间和文件对象：
dataset.close();
dataspace.close();
file.close();
}
```

### 编译和运行

你可以使用 HDF5 库编译上述 C++ 代码。例如，使用 g++，你可以这样操作：

```
g++ -o hdf5_example hdf5_example.cpp -lhdf5_cpp -lhdf5
```

这只是一个基本示例，展示了如何在 C++ 中使用 HDF5 的部分功能。该库还为高级用例提供了更多功能，例如复合数据类型、分块、压缩、并行 I/O 等。

### 用于交易数据的 HDF5

以下是一个完整的示例，演示如何在 C++ 中使用 HDF5 构建一个简单的交易应用程序。在此示例中，我们将创建一个 HDF5 文件来存储交易数据，包括股票代码、价格、数量和时间戳。

```
#include 
#include 
int main() {
// 创建一个 HDF5 文件
H5::H5File file("trading_data.h5", H5F_ACC_TRUNC);
// 为交易创建一个组
H5::Group tradesGroup = file.createGroup("/trades");
// 示例交易数据
const int numTrades = 3;
std::string symbols[numTrades] = {"AAPL", "GOOG", "MSFT"};
double prices[numTrades] = {150.25, 2800.50, 300.75};
int quantities[numTrades] = {100, 50, 75};
std::string timestamps[numTrades] = {"2023-08-19T10:15:00", "2023-08-19T11:30:00", "2023-08-19T12:45:00"};
// 为交易数据创建数据集
H5::DataSpace dataspace(H5S_SCALAR);
H5::StrType stringType(H5::PredType::C_S1, H5T_VARIABLE);
H5::DataSet symbolDataset = tradesGroup.createDataSet("symbols", stringType, dataspace);
H5::DataSet priceDataset = tradesGroup.createDataSet("prices", H5::PredType::NATIVE_DOUBLE, dataspace);
H5::DataSet quantityDataset = tradesGroup.createDataSet("quantities", H5::PredType::NATIVE_INT, dataspace);
H5::DataSet timestampDataset = tradesGroup.createDataSet("timestamps", stringType, dataspace);
// 将数据写入数据集
symbolDataset.write(symbols, stringType);
priceDataset.write(prices, H5::PredType::NATIVE_DOUBLE);
quantityDataset.write(quantities, H5::PredType::NATIVE_INT);
timestampDataset.write(timestamps, stringType);
// 关闭资源
symbolDataset.close();
priceDataset.close();
quantityDataset.close();
timestampDataset.close();
tradesGroup.close();
file.close();
std::cout << "交易数据已写入 trading_data.h5" << std::endl;
return 0;
}
```

在此示例中，我们首先创建一个名为`trading_data.h5`的 HDF5 文件。该文件将存储应用程序创建的数据。接下来，我们创建一个名为`trades`的组来存储交易数据。我们还定义了股票代码、价格、数量和时间戳的示例交易数据数组。

接着，我们为每种类型的交易数据创建数据集。我们将交易数据数组写入各自的数据集。然后，我们关闭数据集、组和文件。

要编译并运行该程序，你可以使用如下命令：

```
g++ -o trading_app trading_app.cpp -lhdf5_cpp -lhdf5
./trading_app
```

此示例提供了使用 HDF5 存储交易数据的基本演示。在实际场景中，你可能会扩展此示例以处理更复杂的数据结构、错误处理以及 HDF5 库的其他功能。

## 结论

金融数据的存储和处理是金融软件系统的一个重要方面。衍生品交易中使用的许多数据都以标准格式存储，例如 XML 和 HDF5。

在本章中，我们介绍了如何使用 C++ 处理外部格式的数据。我们讨论了如何处理 XML 和 HDF5 格式数据的示例。你已经学习了如何应用现代库来处理 XML 数据。我还解释了如何使用 HDF5 项目提供的 C++ 库。

虽然这些常见格式可能用于存储期权和衍生品领域软件使用的大量金融数据，但这些格式只是完整数据基础设施的开端。在大多数金融公司中，这还包括从存储在简单文本文件、逗号分隔值（CSV）中的数据，到更传统的数据库系统（如 Oracle 和 MySQL）中的数据。在每种情况下，C++ 都为你提供了访问库的途径，以执行必要的任务。

# 索引

## A
- `addObserver` 和 `removeObserver` 函数
- 应用程序编程接口（`API`）
- 套利
- 赋值运算符
- `attribute()` 函数

## B
- 回测
- `C++` 代码
- 公司行动
- 创建引擎
- 数据清洗/处理
- 开发引擎
- 历史市场数据
- 测试交易算法
- 交易策略，设计
- 验证阶段
- 基础线性代数子程序（`BLAS`）
- 二叉树模型
- 算法实现
- 美式期权定价
- 树状结构
- 可视化
- 二叉树
- 布莱克-舒尔斯-默顿模型
- 布莱克-舒尔斯模型
- 输入参数
- 数值解
- 偏微分方程
- 布莱克-舒尔斯定价策略
- `Boost` 库
- 组件
- 直方图
- 安装
- 项目仓库
- 仓库
- 简单常微分方程求解
- 常微分方程

## C
- `C++23` 可用性
- 编码技能
- 表现力
- 金融与期权相关编程
- 国际标准
- 性能
- `C++` 语言
- `auto` 关键字
- 构建/测试类
- 完整代码
- 计算期权价值，到期
- 初始化变量
- 打印值
- 技术
- `callBasePtr` 函数
- `CDSSolver::solve`
- `child()` 函数
- 清算公司/清算机构
- 担保债务凭证（`CDO`）
- 逗号分隔值（`CSV`）
- 紧凑日期实现
- 构建/测试类
- `DateCompact`
- 比较运算符
- 完整代码
- 日期对象
- 编译时多态
- 计算技术
- `computePriceStep` 成员函数
- `computeRandomStep` 成员函数
- 固定期限信用违约互换（`CMCDS`）
- “`constexpr`” 关键字
- 拷贝构造函数
- 信用违约互换（`CDS`）
- 信用衍生品
- 障碍期权
- 定义
- `QuantLib` 求解器类
- 类型
- 类别
- 完整代码
- 定义
- 衍生品合约建模
- `QuantLib`
- 违约风险
- 加密货币
- 曲线拟合策略

## D
- 数据清洗
- 日期和时间处理
- 完整代码
- 日期操作
- 星期几，计算
- 成员函数
- `operator++`
- 交易日
- 金融应用
- `DateCompact`
- `dayOfTheWeek()`
- `daysToExpiration` 成员函数
- 默认构造函数
- `DEMathFunction`
- 衍生品
- 衍生品定价（参见金融衍生品）
- 衍生品定价模型
- 设计模式
- 算法
- 编码问题
- 定义
- 示例
- 工厂方法
- 单例
- 析构函数
- `diffByOne` 成员函数
- 微分方程（`DE`）
- 应用
- 定义
- 数学导数
- 常微分
- 文档类型定义

## E
- 经济模型
- 封装
- 欧拉方法
- 函数实现
- 莱昂哈德·欧拉
- 切线
- 目标函数
- 交易所交易基金（`ETF`）
- 交易所交易票据（`ETN`）
- 可扩展标记语言（`XML`）

## F
- 工厂设计模式
- 工厂方法
- 快节奏投资策略
- 金融，`C++` 库
- 应用
- `Boost` 项目
- `QuantLib`
- 金融应用
- 金融数据
- 数据处理与分析
- 错误检查
- 错误处理
- 示例
- 缺失属性
- 节点存在性
- `XML` 文件/检查错误
- `XML`
- `XML` 解析，`C++`
- `XML` 结构
- 金融衍生品
- 套利
- 二叉树
- `CDO`
- `CDS`
- `C++` `STL`
- 算法
- 构建/测试
- 完整代码
- 容器
- 生成随机游走
- 模板
- 方程
- 示例
- 公允价值
- 外汇
- 数学特性
- 数值模型
- 随机游走模型
- 模拟模型
- 标准协议
- 金融信息交换（`FIX`）
- 金融软件系统
- 函数式编程
- 优势
- `bind` 函数
- 完整代码
- 属性
- 关于
- `lambda`
- `Functional.cpp` 文件
- `lambda` 函数
- `lambda`
- 尾置返回类型
- 定义
- 函数式谓词
- 函数对象
- `lambda` 函数，`C++23` 风格
- 交易期权/衍生品
- 函数调用运算符
- 外汇衍生品

## G
- 高斯分布
- 通用衍生品
- `generateWalk()`
- `generic_max` 函数
- 泛型/模板编程
- `getFunctionRoot` 函数
- `getIntegral` 成员函数
- `get_uniform_int` 函数
- 希腊字母

## H
- 分层数据格式第 5 版（`HDF5`）
- `C++` 编译/运行
- 定义
- 特性
- 交易数据
- 霍纳方法

## I, J, K
- 继承
- 整数递归函数
- `integrate_adaptive` 函数
- 积分算法
- 投资策略
- `isTradingDay` 成员函数

## L
- `Lambda` 函数
- 格点模型
- 线性代数
- 算法
- 线性代数（`LA`）技术
- 完整代码
- 金融衍生品
- 数学运算
- 矩阵实现
- 多维下标，`C++23`
- 传统方法
- `uBLAS` 库
- 向量运算
- 标量到向量
- 向量到向量
- 向量或矩阵
- 线性代数包（`LAPACK`）
- `linear_congruential_engine`

## M
- 矩阵
- 混合模型
- 现代计算机系统
- 蒙特卡洛方法
- 创建随机游走
- 定义
- 示例
- 数学模型与方程
- 随机数生成
- 常见概率分布
- 生成器实例化
- 生成器
- 通用算法
- 概率分布
- 伪随机数生成
- 随机游走
- 基于模拟的算法
- 蒙特卡洛模型

## N
- 基于网络的算法
- 网络
- 构建/测试
- 完整代码
- 字典对象
- `IBM/CAT`
- 最短路径
- 字符串生成问题
- 牛顿法
- 类定义
- 成员函数
- 值序列
- `next_sibling()` 函数
- 非虚成员函数
- `Notify`
- 数值分析
- 完整代码
- 求方程根
- 霍纳方法
- 积分
- 数学函数表示
- 数学技术

## O
- 面向对象编程（`OOP`）
- `C++`
- `C++23`
- 类层次结构
- 元素
- 封装
- 特性
- 高级抽象
- 继承
- 对象组合
- 期权与衍生品分析
- 多态
- 通过虚表实现多态
- 软件编程风格
- 虚析构函数
- 虚函数
- 面向对象技术
- 观察者设计模式
- 抽象接口
- 抽象观察者接口
- 完整代码
- 方案
- 主题
- `TradingLedger` 类
- 观察者模式
- `odeint` 库
- 期权
- 平值期权
- 自动化方法
- 盈亏平衡价格
- `C++` 在金融行业的使用
- 定义
- 行权
- 行权方式
- 到期
- 特性
- `IBM` 股票
- 内在价值
- 利润图表
- 卖出
- 结算
- 标准合约
- 执行价格
- 交易
- 标的工具
- 期权投资
- 期权定价
- 二叉树模型
- 完整代码
- 格点模型
- 期权合约
- 期权/衍生品合约
- 常微分方程（`ODE`）

## P
- 偏微分方程（`PDE`）
- 基于偏微分方程的算法
- 多态
- `print_prices` 函数
- `processNewTrade` 函数
- `public` 关键字
- `pugixml` 库

## Q
- 量化金融编程
- `QuantLib` 库
- 布莱克-舒尔斯方程，创建解
- 日历，使用
- `C++` 接口
- 完整代码
- 定义
- 处理日期
- 量化算法

## R
- `RandomWalkGenerator`
- 随机游走模型
- 递归函数
- 资源获取即初始化（`RAII`）
- 求根算法
- 龙格-库塔（`RK`）方法
- 完整代码
- 实现
- 提高精度
- 求解策略

## S
- `sell()` 成员函数
- 基于模拟的算法
- 模拟模型
- 模拟技术
- 单例模式
- 缓存对象
- 清算所
- 示例
- 对象
- 智能指针
- 环球银行金融电信协会（`SWIFT`）
- `sort_dates` 函数
- 排序
- 标准模板库（`STL`）
- 算法
- `C++23`
- `C++` 库
- 复制容器数据
- 查找元素
- 选择期权数据
- 排序算法
- 定义
- 频率
- 数据成员函数
- 标准比较运算符
- 模板算法
- `std::chrono` 库
- `strcmp` 函数
- 结构化编程

## T
- 基于模板的算法
- 基于模板的编程
- 类
- 编译时多态
- 容器对象
- 容器/智能指针
- 冗长模板实例化，避免
- `C++23` `constexpr`，`C++23` 库
- 预实例化模板
- 性能提升技术
- 实践
- 递归函数
- 智能指针
- 模板函数
- `test_poly_function` 函数
- `text()` 函数
- 传统数据库系统
- `transform` 函数
- 树状方法
- `triggerNotifications` 函数
- 三项式模型

## U
- `uBLAS` 函数

## V
- 向量到向量运算
- `virtual` 关键字
- 访问者模式

## W
- 单词生成

## X, Y, Z
- 基于 `XML` 的消息协议
- `XML` 模式