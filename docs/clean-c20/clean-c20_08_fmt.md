# 8. 测试驱动开发

> “水星计划采用非常短（半天）的迭代，并设定了时间盒。开发团队对所有变更进行技术审查，有趣的是，他们应用了极限编程的测试优先实践，在每个微增量之前进行规划、编写测试。”
>
> ——克雷格·拉曼和维克多·R·巴西利，《迭代与增量开发：简史》。IEEE，2003 年

在第 2 章“构建安全网”中，我们了解到一套精心编写且快速的单元测试可以确保我们的代码正确工作。到目前为止，一切顺利。但测试驱动开发（TDD）有何特别之处，以至于这个主题值得用专门的一章来讨论？

尤其是在最近几年，测试驱动开发这门学科，即所谓的测试优先方法，越来越受欢迎。TDD 已成为软件工匠工具箱中的重要组成部分。这有点令人惊讶，因为测试优先方法的基本思想并非新事物。开篇引言中提到的`水星计划`是美国首个载人航天计划，由 NASA 于 1958 年至 1963 年指导实施。尽管大约 60 年前在该项目中实践的“测试优先开发”肯定不完全是我们今天所知的 TDD，但我们可以说，其基本思想在专业软件开发中很早就出现了。

但随后，这种方法似乎被遗忘了数十年。在无数拥有数十亿行代码的项目中，测试被推迟到开发过程的最后。这种将测试在项目进度中“右移”有时带来的毁灭性后果是众所周知的：如果项目时间紧迫，开发团队通常首先放弃的便是那些重要的测试。

随着敏捷实践在软件开发中的日益普及，以及 21 世纪初一种名为`极限编程`（XP）的新方法的兴起，测试驱动开发被重新发现。肯特·贝克撰写了其著名著作《测试驱动开发：通过示例》[Beck02]，像 TDD 这样的测试优先方法经历了一次复兴，并成为软件工匠工具箱中日益重要的工具。

在本章中，我不仅会解释尽管“测试”一词包含在测试驱动开发中，但它主要并非关乎质量保证。TDD 提供的益处远不止简单验证代码的正确性。相反，我将解释 TDD 与有时被称为`普通旧式单元测试`（POUT）之间的区别，随后详细讨论 TDD 的工作流程，并通过一个详细的实践示例展示如何在 C++中实现它。

## 传统单元测试（POUT）的弊端

毫无疑问，正如我们在第 2 章中所见，拥有一套单元测试套件基本上比完全没有测试要好得多。但在许多项目中，单元测试的编写方式与待测代码的实现是并行的，有时甚至是在待开发模块完全定稿之后才编写。图 8-1 所示的 UML 活动图直观地展示了这一过程。

![../images/429836_2_En_8_Chapter/429836_2_En_8_Fig1_HTML.jpg](img/429836_2_En_8_Fig1_HTML.jpg)

图 8-1 传统单元测试中的典型流程

这种广泛采用的方法有时也被称为传统单元测试（POUT）。基本上，POUT 意味着软件是“先写代码”，而不是“先写测试”；也就是说，单元测试总是在待测代码编写完成之后才编写。对许多开发者而言，这种顺序似乎是唯一合乎逻辑的流程。他们认为，要测试某个东西，显然需要先构建好待测对象。在某些开发组织中，这种方法甚至被错误地称为“测试驱动开发”，这完全是错误的。

正如我所说，传统单元测试总比完全没有单元测试要好。尽管如此，这种方法仍有一些缺点：

*   没有强制要求事后编写单元测试。一旦某个功能可以工作（……或者更确切地说，看起来能工作），就很少有动力去为代码补充单元测试。这毫无乐趣可言，而且对许多开发者来说，转向下一个激动人心的任务的诱惑实在太大了。
*   最终生成的代码可能难以测试。通常，为现有代码补充单元测试并不容易，因为最初的开发者并不重视代码的可测试性。这往往会导致紧耦合代码的出现。
*   通过事后补充的单元测试很难达到很高的测试覆盖率。在代码编写之后才编写单元测试，容易导致某些问题或缺陷被遗漏。

## 测试驱动开发：颠覆性的变革

测试驱动开发（TDD）彻底颠覆了传统的开发模式。对于尚未接触过 TDD 的开发者来说，这种方法代表了一种范式转变。

作为一种所谓的“测试优先”方法，与 POUT 相反，TDD 不允许在编写证明某段代码合理性的相关测试之前，编写任何生产代码。换句话说，TDD 意味着我们总是在编写相应的生产代码**之前**，先为新特性或功能编写测试。这个过程严格地逐步进行：每实现一个测试后，只编写刚好能让该测试通过的生产代码，绝不多写！并且，只要待开发模块还有未实现的需求，这个过程就会持续进行。

乍一看，为尚不存在的东西编写单元测试似乎有些矛盾，甚至有点荒谬。这怎么可能行得通呢？

别担心，这是可行的。在下一节我们详细讨论了 TDD 背后的流程之后，所有的疑虑想必都会烟消云散。

### TDD 的工作流程

在执行测试驱动开发时，会反复经历图 8-2 所示的步骤，直到待开发单元的所有已知需求都得到满足为止。

![../images/429836_2_En_8_Chapter/429836_2_En_8_Fig2_HTML.jpg](img/429836_2_En_8_Fig2_HTML.jpg)

图 8-2 TDD 的详细工作流程（UML 活动图）

首先，值得注意的是，在标记为“开始进行 TDD”的初始节点之后，第一个动作是开发者应该思考要满足哪个需求。这里指的是哪些类型的需求呢？

嗯，首先也是最重要的是软件系统必须满足的需求。这既包括业务利益相关者在顶层对整个系统提出的需求，也包括位于较低抽象层级的需求，即从业务利益相关者需求中衍生出的组件、类和函数的需求。通过 TDD 及其测试优先的方法，需求在编写生产代码之前就被单元测试牢牢固定下来。在我们针对单元开发的测试优先方法中，即在测试金字塔的最底层（参见第 2 章的图 2-1），这里当然指的是最底层的需求。自然，这种测试优先的方法也可以应用于更高的抽象层级，例如一种名为`验收测试驱动开发`（ATDD）的方法，这是一种包含验收测试的开发方法论，但它主张在开发者开始编码之前就编写验收测试。

接下来，需要编写一个小型测试，同时要设计公共接口（API）。这可能会令人惊讶，因为在第一次循环中，我们还没有编写任何生产代码。那么，在还是一张白纸的情况下，我们能设计什么接口呢？

嗯，简单的答案是：这张“白纸”正是我们现在要填充的内容，但要从一个与以往不同的视角出发。我们站在未来外部客户端（即待开发软件的使用者）的角度。我们通过一个小型测试来定义我们希望如何使用将要开发的代码。换句话说，这一步应该引导我们开发出易于测试、因此也易于使用的软件单元。

在测试中编写了相应的代码行之后，我们当然还必须满足编译器的要求，并提供测试所请求的接口。

紧接着下一个令人惊讶的地方：新编写的单元测试必须（最初）失败。为什么？

答案很简单：我们必须确保测试确实能够失败。即使是单元测试本身也可能被错误地实现，例如，无论我们在生产代码中做什么，它总是能通过。因此，我们必须确保新编写的测试是“有武装的”。

现在我们来到了这个小工作流程的高潮部分：我们只编写刚好能让新单元测试（……以及任何先前存在的测试）通过的生产代码——一行也不多写！在这一点上保持自律非常重要，不要编写超出需求的代码（记住第 3 章中的 KISS 原则）。由开发者根据具体情况决定什么是合适的。有时，一行代码，甚至只是一个语句就足够了；在其他情况下，你可能需要调用一个库函数。如果是后一种情况，那么现在就该考虑如何集成和使用这个库，特别是如何用测试替身来替换它（参见第 2 章中关于测试替身的章节）。

如果我们现在运行单元测试，并且我们做的一切都是正确的，那么测试将会通过。

我们在流程中已经达到了一个显著的节点。**如果测试通过，在此步骤中我们始终拥有 100%的单元测试覆盖率。** 始终如此！这不仅仅是指技术测试覆盖率指标（如条件覆盖率、分支覆盖率或语句覆盖率）上的 100%。不，更重要的是，对于此时已实现的需求，我们拥有 100%的单元测试覆盖率！是的，在此时，对于待开发的代码片段，可能仍然存在一些或许多未实现的需求。这没问题，因为我们会反复经历 TDD 循环，直到所有需求都得到满足。但对于此时已满足的那部分需求子集，我们拥有 100%的单元测试覆盖率。

**这一事实赋予了我们巨大的力量！** 有了这个无缝的单元测试安全网，我们现在可以毫无畏惧地进行重构。代码坏味道（例如重复代码）或设计问题都可以得到修复。我们无需担心破坏功能，因为定期执行的单元测试会立即向我们反馈这一点。而令人愉快的是：如果在重构阶段有一个或多个测试失败，那么导致失败的代码改动是非常小的。

重构完成后，我们可以通过继续 TDD 循环来实现另一个尚未满足的需求。如果没有更多需求，我们就大功告成了。

图 8-2 详细描绘了 TDD 循环。将其归结为图 8-3 所示的三个基本主要步骤，TDD 循环通常被称为“红 – 绿 – 重构”。

![../images/429836_2_En_8_Chapter/429836_2_En_8_Fig3_HTML.jpg](img/429836_2_En_8_Fig3_HTML.jpg)

图 8-3 TDD 的核心工作流程

*   **红**：我们编写一个会失败的单元测试。
*   **绿**：我们编写刚好足够的——而不是多一行！——生产代码，使得新测试和所有之前编写的测试都能通过。
*   **重构**：消除生产代码以及单元测试中的代码重复和其他代码坏味道。

术语“红”和“绿”指的是各种 IDE（集成开发环境）中常见的单元测试框架集成，其中通过的测试显示为绿色，失败的测试显示为红色。

理论说得够多了，现在我将通过一个小例子，解释如何使用 TDD 完整开发一个软件。

## TDD 实例：罗马数字代码套路

如今被称为`代码套路`的基本思想，最初由戴夫·托马斯（Dave Thomas）提出，他是著名书籍《程序员修炼之道》[Hunt99]的两位作者之一。戴夫认为，开发者应该像音乐家一样，在非工作相关的小型代码库上反复练习，从而精通自己的技艺。他说，开发者应该不断学习和自我提升，为此，他们需要练习环节来反复应用理论，并利用反馈每次都能做得更好。

代码套路是一种小型编程练习，正是为了达到这个目的。术语`套路`源自武术。在远东格斗运动中，他们使用套路来反复练习基本动作，目标是使动作流程达到完美。

这种练习方式被借鉴到了软件开发中。为了提高编程技能，开发者应该借助小型练习来磨练技艺。套路成为了软件工艺运动的一个重要方面。它们可以针对开发者应具备的不同能力，例如，熟悉 IDE 的键盘快捷键、学习一门新的编程语言、专注于某些设计原则，或者练习 TDD。互联网上存在多个针对不同目的的合适套路目录，例如，戴夫·托马斯在 [`http://codekata.com`](http://codekata.com) 上的合集。

对于我们的 TDD 初体验，我们使用一个侧重于算法的代码套路：著名的罗马数字代码套路。

**TDD 套路：将阿拉伯数字转换为罗马数字**

罗马人使用字母来表示数字。例如，他们用“V”表示阿拉伯数字 5。

**你的任务是使用测试驱动开发（TDD）方法开发一段代码，将 1 到 3,999 之间的阿拉伯数字转换为其对应的罗马数字表示。**

罗马系统中的数字由拉丁字母的组合来表示。今天使用的罗马数字基于七个字符：

```
1 ⇒ I
5 ⇒ V
10 ⇒ X
50 ⇒ L
100 ⇒ C
500 ⇒ D
1,000 ⇒ M
```

数字通过组合字符并累加其值来形成。例如，阿拉伯数字 12 表示为“XII”（10 + 1 + 1）。而数字 2017 的罗马等价形式是“MMXVII”。

例外情况是 4、9、40、90、400 和 900。为了避免连续重复四个相同字符，例如，数字 4 不表示为“IIII”，而是“IV”。这被称为减法记数法，即由前导字符 I 表示的数字从 V 中减去（5 - 1 = 4）。另一个例子是“CM”，表示 900（1,000 - 100）。

顺便提一下，罗马人没有与 0（零）对应的表示；此外，他们也不知道负数。

### 准备工作

在编写第一个测试之前，我们需要做一些准备工作并搭建测试环境。

作为本次编程练习的单元测试框架，我使用`Google Test` ([`https://github.com/google/googletest`](https://github.com/google/googletest))，这是一个基于`New BSD License`发布的跨平台C++单元测试框架。当然，本次练习也可以使用任何其他C++单元测试框架。

同时强烈建议使用版本控制系统。除少数例外情况，我们将在每次完成TDD循环后向版本控制系统提交一次代码。这样做的一大优势是，我们可以回溯并撤销可能错误的决策。

此外，我们还需要考虑源代码文件的组织方式。对于本次练习，我建议最初只使用一个文件，该文件将包含所有未来的单元测试：`ArabicToRomanNumeralsConverterTestCase.cpp`。由于TDD会逐步引导我们完成软件单元的构建过程，因此可以在后续阶段再决定是否需要添加其他文件。

为了进行基础功能检查，我们编写一个初始化Google Test并运行所有测试的`main`函数，同时编写一个始终故意失败的简单单元测试（命名为`PreparationsCompleted`），如代码示例清单8-1所示。

```cpp
#include 
int main(int argc, char** argv) {
    testing::InitGoogleTest(&argc, argv);
    return RUN_ALL_TESTS();
}

TEST(ArabicToRomanNumeralsConverterTestCase, PreparationsCompleted) {
    GTEST_FAIL();
}
清单 8-1
ArabicToRomanNumeralsConverterTestCase.cpp 的初始内容
```

编译并链接后，我们执行生成的二进制文件来运行测试。程序在标准输出（`stdout`）上的输出应如清单8-2所示。

```
[==========] Running 1 test from 1 test case.
[----------] Global test environment set-up.
[----------] 1 test from ArabicToRomanNumeralsConverterTestCase
[ RUN      ] ArabicToRomanNumeralsConverterTestCase.PreparationsCompleted
../ ArabicToRomanNumeralsConverterTestCase.cpp:9: Failure
Failed
[  FAILED  ] ArabicToRomanNumeralsConverterTestCase.PreparationsCompleted (0 ms)
[----------] 1 test from ArabicToRomanNumeralsConverterTestCase (2 ms total)
[----------] Global test environment tear-down
[==========] 1 test from 1 test case ran. (16 ms total)
[  PASSED  ] 0 tests.
[  FAILED  ] 1 test, listed below:
[  FAILED  ] ArabicToRomanNumeralsConverterTestCase.PreparationsCompleted
1 FAILED TEST
清单 8-2
测试运行的输出
```

注意

根据所使用的单元测试框架及其版本，输出可能与示例中展示的不同。

不出所料，测试失败了。`stdout`上的输出对于理解问题所在非常有帮助。它指明了失败测试的名称、文件名、行号以及失败原因。在本例中，这是由Google Test的一个特殊宏强制触发的失败。

如果现在将测试中的`GTEST_FAIL()`宏替换为`GTEST_SUCCEED()`宏，重新编译后测试应该通过，如清单8-3所示。

```
[==========] Running 1 test from 1 test case.
[----------] Global test environment set-up.
[----------] 1 test from ArabicToRomanNumeralsConverterTestCase
[ RUN      ] ArabicToRomanNumeralsConverterTestCase.PreparationsCompleted
[       OK ] ArabicToRomanNumeralsConverterTestCase.PreparationsCompleted (0 ms)
[----------] 1 test from ArabicToRomanNumeralsConverterTestCase (0 ms total)
[----------] Global test environment tear-down
[==========] 1 test from 1 test case ran. (4 ms total)
[  PASSED  ] 1 test.
清单 8-3
成功测试运行的输出
```

这样很好，因为现在我们知道了所有准备工作都已就绪，可以开始我们的编程练习了。

### 第一个测试

第一步是决定我们要实现第一个小需求是什么。然后，我们将为其编写一个会失败的测试。在我们的示例中，我们决定从将一个阿拉伯数字转换为罗马数字开始：我们希望将阿拉伯数字1转换为“I”。

因此，我们将已有的虚拟测试转换为一个真正的单元测试，该测试可以证明这个小需求的实现。同时，我们还需要考虑转换函数的接口应如何设计（清单8-4）。

```cpp
TEST(ArabicToRomanNumeralsConverterTestCase, 1_isConvertedTo_I) {
    ASSERT_EQ("I", convertArabicNumberToRomanNumeral(1));
}
清单 8-4
第一个测试（省略了源代码中无关的部分）
```

如您所见，我们决定使用一个简单的函数，该函数接受一个阿拉伯数字作为参数，并返回一个字符串。

但这段代码无法通过编译，因为`convertArabicNumberToRomanNumeral()`函数尚不存在。在TDD中，无法编译的测试代码被视为失败的单元测试。

这意味着我们现在必须停止编写测试代码，转而编写足够的生产代码，使其能够无错误地编译。因此，我们现在就来创建转换函数，并且直接将该函数写入包含测试的源代码文件中。当然，我们很清楚这种方式不能长期维持。请参见清单8-5。

```cpp
#include 
#include 

int main(int argc, char** argv) {
    testing::InitGoogleTest(&argc, argv);
    return RUN_ALL_TESTS();
}

std::string convertArabicNumberToRomanNumeral(const unsigned int arabicNumber) {
    return "";
}

TEST(ArabicToRomanNumeralsConverterTestCase, 1_isConvertedTo_I) {
    ASSERT_EQ("I", convertArabicNumberToRomanNumeral(1));
}
清单 8-5
函数桩代码满足编译器要求
```

现在代码可以再次无错误地编译了。目前该函数只返回一个空字符串。

此外，我们现在有了第一个可执行的测试，它必须失败（RED），因为测试期望返回“I”，但函数返回了一个空字符串（清单8-6）。

```
[==========] Running 1 test from 1 test case.
[----------] Global test environment set-up.
[----------] 1 test from ArabicToRomanNumeralsConverterTestCase
[ RUN      ] ArabicToRomanNumeralsConverterTestCase.1_isConvertedTo_I
../ArabicToRomanNumeralsConverterTestCase.cpp:14: Failure
Value of: convertArabicNumberToRomanNumeral(1)
  Actual: ""
  Expected: "I"
[  FAILED  ] ArabicToRomanNumeralsConverterTestCase.1_isConvertedTo_I (0 ms)
[----------] 1 test from ArabicToRomanNumeralsConverterTestCase (0 ms total)
[----------] Global test environment tear-down
[==========] 1 test from 1 test case ran. (6 ms total)
[  PASSED  ] 0 tests.
[  FAILED  ] 1 test, listed below:
[  FAILED  ] ArabicToRomanNumeralsConverterTestCase.1_isConvertedTo_I
1 FAILED TEST
清单 8-6
执行故意失败的单元测试后 Google Test 的输出（RED）
```

好的，这正是我们所期望的。

现在我们需要修改`convertArabicNumberToRomanNumeral()`函数的实现，以使测试通过。规则是：做最简单且可能有效的事情。还有什么比从函数返回“I”更简单的呢？请参见清单8-7。

```cpp
std::string convertArabicNumberToRomanNumeral(const unsigned int arabicNumber) {
    return "I";
}
清单 8-7
修改后的函数（省略了源代码中无关的部分）
```

您可能会说：“等等！这根本不是将阿拉伯数字转换为罗马数字的算法。这是在作弊！”

当然，算法还没有完成。您需要转变思路。TDD的规则指出，我们应该编写能通过当前测试的最简单的代码。这是一个渐进的过程，而我们才刚刚开始。

```
[==========] 从 1 个测试用例中运行 1 个测试。
[----------] 全局测试环境设置完成。
[----------] 1 个测试来自 ArabicToRomanNumeralsConverterTestCase
[ RUN      ] ArabicToRomanNumeralsConverterTestCase.1_isConvertedTo_I
[       OK ] ArabicToRomanNumeralsConverterTestCase.1_isConvertedTo_I (0 毫秒)
[----------] 1 个测试来自 ArabicToRomanNumeralsConverterTestCase (总计 0 毫秒)
[----------] 全局测试环境拆除完成
[==========] 1 个测试用例中的 1 个测试运行完毕。（总计 1 毫秒）
[  PASSED  ] 1 个测试。
```

太棒了！测试通过了（**绿色**），我们可以进入重构步骤了。实际上，目前还没有什么需要重构的，所以我们只需继续执行TDD周期的下一轮即可。但首先，我们必须将更改提交到源代码仓库。

### 第二个测试

对于第二个单元测试，我们将测试数字2，它应该被转换为“II”。

```cpp
TEST(ArabicToRomanNumeralsConverterTestCase, 2_isConvertedTo_II) {
    ASSERT_EQ("II", convertArabicNumberToRomanNumeral(2));
}
```

不出所料，这个测试必须立即失败（**红色**），因为我们的`convertArabicNumberToRomanNumeral()`函数返回的是“I”。在确认测试失败后，我们补充实现代码，使测试能够通过。再次强调，我们只做最简单可行的事情（清单8-8）。

```cpp
std::string convertArabicNumberToRomanNumeral(const unsigned int arabicNumber) {
    if (arabicNumber == 2) {
        return "II";
    }
    return "I";
}
清单 8-8
我们添加一些代码以通过新测试
```

两个测试都通过了（**绿色**）。

现在需要重构吗？也许还不需要，但你可能隐约感觉到我们很快就要进行重构了。目前，我们继续第三个测试……

### 第三个测试及后续整理

不出所料，第三个测试将测试数字 3 的转换：

```cpp
TEST(ArabicToRomanNumeralsConverterTestCase, 3_isConvertedTo_III) {
  ASSERT_EQ("III", convertArabicNumberToRomanNumeral(3));
}
```

当然，这个测试会失败（红色）。通过这个测试以及之前所有测试（绿色）的代码可能如下所示：

```cpp
std::string convertArabicNumberToRomanNumeral(const unsigned int arabicNumber) {
  if (arabicNumber == 3) {
    return "III";
  }
  if (arabicNumber == 2) {
    return "II";
  }
  return "I";
}
```

你在第二个测试时可能就有的、关于这种设计趋势的不良预感并非空穴来风。至少现在，作为熟练的整洁代码开发者，我们应该对明显的代码重复感到完全不满。很明显，我们不能继续这样走下去。无休止的 `if` 语句序列不可能是解决方案，因为最终会导致糟糕的设计。是时候进行重构了，而且我们可以毫无畏惧地进行，因为 100% 的单元测试覆盖率带来了舒适的安全感！

如果我们看一下 `convertArabicNumberToRomanNumeral()` 函数内部的代码，可以发现一种模式。阿拉伯数字就像其罗马数字等价物中 `I` 字符的计数器。换句话说，只要待转换的数字在减到 0 之前可以不断减 1，就会在罗马数字字符串中添加一个“I”。

嗯，这可以通过使用 `while` 循环和字符串拼接以优雅的方式实现，如清单 8-9 所示。

```cpp
std::string convertArabicNumberToRomanNumeral(unsigned int arabicNumber) {
  std::string romanNumeral;
  while (arabicNumber >= 1) {
    romanNumeral += "I";
    arabicNumber--;
  }
  return romanNumeral;
}
// 清单 8-9
// 重构后的转换函数
```

看起来相当不错。我们消除了代码重复，并找到了一个紧凑的解决方案。我们还不得不从 `arabicNumber` 参数中移除 `const` 声明，因为我们需要在函数内部操作这个阿拉伯数字。而且，现有的三个单元测试仍然通过。

我们可以继续下一个测试。当然，你也可以继续测试数字 5，但我决定先测试“10 是 X”。我希望数字 10 的组别能像 1、2、3 一样揭示出类似的模式。数字 5 当然会在后面处理。参见清单 8-10。

```cpp
TEST(ArabicToRomanNumeralsConverterTestCase, 10_isConvertedTo_X) {
  ASSERT_EQ("X", convertArabicNumberToRomanNumeral(10));
}
// 清单 8-10
// 第四个单元测试
```

嗯，这个测试失败（红色）应该不会让任何人感到惊讶。以下是 Google Test 在 `stdout` 上关于这个新测试的输出：

```
[ RUN      ] ArabicToRomanNumeralsConverterTestCase.10_isConvertedTo_X
../ArabicToRomanNumeralsConverterTestCase.cpp:31: 失败
Value of: convertArabicNumberToRomanNumeral(10)
实际值: "IIIIIIIIII"
期望值: "X"
[  FAILED  ] ArabicToRomanNumeralsConverterTestCase.10_isConvertedTo_X (0 毫秒)
```

测试失败了，因为 10 不是“IIIIIIIIII”，而是“X”。然而，看到 Google Test 的输出，我们可能会产生一个想法。也许我们用于阿拉伯数字 1、2、3 的相同方法，也可以用于 10、20 和 30？

**停！** 嗯，这是可以想象的，但我们不应该在没有单元测试引导我们走向解决方案的情况下，就为未来创建代码。如果我们一次性为 10、20 和 30 实现生产代码，那就不再是测试驱动开发了。所以，我们再次只做最简单可行的事情。参见清单 8-11。

```cpp
std::string convertArabicNumberToRomanNumeral(unsigned int arabicNumber) {
  if (arabicNumber == 10) {
    return "X";
  } else {
    std::string romanNumeral;
    while (arabicNumber >= 1) {
      romanNumeral += "I";
      arabicNumber--;
    }
    return romanNumeral;
  }
}
// 清单 8-11
// 转换函数现在也能转换 10 了
```

好的，测试和之前所有的测试都通过了（绿色）。我们可以逐步为阿拉伯数字 20 添加一个测试，然后再为 30 添加一个。在我们为这两种情况都运行完 TDD 周期后，我们的转换函数看起来就像清单 8-12 所示。

```cpp
std::string convertArabicNumberToRomanNumeral(unsigned int arabicNumber) {
  if (arabicNumber == 10) {
    return "X";
  } else if (arabicNumber == 20) {
    return "XX";
  } else if (arabicNumber == 30) {
    return "XXX";
  } else {
    std::string romanNumeral;
    while (arabicNumber >= 1) {
      romanNumeral += "I";
      arabicNumber--;
    }
    return romanNumeral;
  }
}
// 清单 8-12
// 第六次 TDD 周期重构前的结果
```

至少现在迫切需要一次重构。出现的代码有一些坏味道，比如一些冗余和高圈复杂度。然而，我们的怀疑也得到了证实：处理数字 10、20 和 30 的模式与处理数字 1、2 和 3 的模式相似。让我们试试看；见清单 8-13。

```cpp
std::string convertArabicNumberToRomanNumeral(unsigned int arabicNumber) {
  std::string romanNumeral;
  while (arabicNumber >= 10) {
    romanNumeral += "X";
    arabicNumber -= 10;
  }
  while (arabicNumber >= 1) {
    romanNumeral += "I";
    arabicNumber--;
  }
  return romanNumeral;
}
// 清单 8-13
// 重构后，所有的 if-else 判断都消失了
```

太棒了，所有测试立即通过了！看来我们走在了正确的轨道上。

然而，我们必须牢记 TDD 周期中重构步骤的目标。在本节前面，你可以读到以下内容：代码重复和其他代码坏味道被消除，**既包括生产代码，也包括单元测试**。

我们应该批判性地审视我们的测试代码。目前它看起来像清单 8-14。

```cpp
TEST(ArabicToRomanNumeralsConverterTestCase, 1_isConvertedTo_I) {
  ASSERT_EQ("I", convertArabicNumberToRomanNumeral(1));
}
TEST(ArabicToRomanNumeralsConverterTestCase, 2_isConvertedTo_II) {
  ASSERT_EQ("II", convertArabicNumberToRomanNumeral(2));
}
TEST(ArabicToRomanNumeralsConverterTestCase, 3_isConvertedTo_III) {
  ASSERT_EQ("III", convertArabicNumberToRomanNumeral(3));
}
TEST(ArabicToRomanNumeralsConverterTestCase, 10_isConvertedTo_X) {
  ASSERT_EQ("X", convertArabicNumberToRomanNumeral(10));
}
TEST(ArabicToRomanNumeralsConverterTestCase, 20_isConvertedTo_XX) {
  ASSERT_EQ("XX", convertArabicNumberToRomanNumeral(20));
}
TEST(ArabicToRomanNumeralsConverterTestCase, 30_isConvertedTo_XXX) {
  ASSERT_EQ("XXX", convertArabicNumberToRomanNumeral(30));
}
// 清单 8-14
// 出现的单元测试有很多代码重复
```

还记得我在第 2 章中关于测试代码质量的论述吗：测试代码的质量必须和生产代码的质量一样高。换句话说，我们的测试需要重构，因为它们包含大量重复，并且应该设计得更优雅。此外，我们还想提高它们的可读性和可维护性。但我们能做什么呢？

看看这六个测试。测试中的验证总是相同的，可以更通用地理解为：“检查阿拉伯数字 `<x>` 是否被转换为罗马数字 `<string>`。”

一个解决方案是为此提供一个专用的断言（也称为*自定义断言*或*自定义匹配器*），它可以以同样的方式阅读：

```cpp
checkIf(x).isConvertedToRomanNumeral("string");
```

### 使用自定义断言进行更复杂的测试

为了实现我们的自定义断言，我们首先编写一个会失败的单元测试，但这与我们之前编写的单元测试不同：

```
TEST(ArabicToRomanNumeralsConverterTestCase, 33_isConvertedTo_XXXIII) {
checkIf(33).isConvertedToRomanNumeral("XXXII");
}
```

33 的转换已经成功的可能性非常高。因此，我们通过故意指定一个错误的结果作为期望值（“XXXII”）来强制测试失败（红色）。但这个新测试也会因为另一个原因失败：编译器无法无错误地编译这个单元测试。一个名为 `checkIf()` 的函数尚不存在，同样 `isConvertedToRomanNumeral()` 也不存在。

所以，我们必须首先通过编写自定义断言来满足编译器的要求。这将由两部分组成（清单 8-15）：
*   一个自由的 `checkIf(<parameter>)` 函数，返回一个自定义断言类的实例。
*   自定义断言类，包含真正的断言方法，用于验证被测试对象的一个或多个属性。

```
class RomanNumeralAssert {
public:
RomanNumeralAssert() = delete;
explicit RomanNumeralAssert(const unsigned int arabicNumber) :
arabicNumberToConvert(arabicNumber) { }
void isConvertedToRomanNumeral(std::string_view expectedRomanNumeral) const {
ASSERT_EQ(expectedRomanNumeral, convertArabicNumberToRomanNumeral(arabicNumberToConvert));
}
private:
const unsigned int arabicNumberToConvert;
};
RomanNumeralAssert checkIf(const unsigned int arabicNumber) {
RomanNumeralAssert assert { arabicNumber };
return assert;
}
```
清单 8-15
一个用于罗马数字的自定义断言

注意
除了自由函数 `checkIf()`，也可以在断言类中使用一个静态的公共类方法。当你面临 ODR 违规时，例如相同函数名的冲突，这可能是必要的。当然，在使用类方法时，必须加上命名空间名称作为前缀：`RomanNumeralAssert::checkIf(33).isConvertedToRomanNumeral("XXXIII");`

现在代码可以无错误地编译，但新测试在执行时将会如预期般失败。见清单 8-16。

```
[ RUN      ] ArabicToRomanNumeralsConverterTestCase.33_isConvertedTo_XXXIII
../ArabicToRomanNumeralsConverterTestCase.cpp:30: Failure
Value of: convertArabicNumberToRomanNumeral(arabicNumberToConvert)
Actual: "XXXIII"
Expected: expectedRomanNumeral
Which is: "XXXII"
[  FAILED  ] ArabicToRomanNumeralsConverterTestCase.33_isConvertedTo_XXXIII (0 ms)
```
清单 8-16
Google Test 输出到标准输出的一段摘录

因此，我们需要修改测试，并更正我们期望作为结果的罗马数字。见清单 8-17。

```
TEST(ArabicToRomanNumeralsConverterTestCase, 33_isConvertedTo_XXXIII) {
checkIf(33).isConvertedToRomanNumeral("XXXIII");
}
```
清单 8-17
我们的自定义断言器允许更紧凑的测试代码写法

现在我们可以将之前所有的测试汇总到一个测试中，如清单 8-18 所示。

```
TEST(ArabicToRomanNumeralsConverterTestCase, conversionOfArabicNumbersToRomanNumerals_Works) {
checkIf(1).isConvertedToRomanNumeral("I");
checkIf(2).isConvertedToRomanNumeral("II");
checkIf(3).isConvertedToRomanNumeral("III");
checkIf(10).isConvertedToRomanNumeral("X");
checkIf(20).isConvertedToRomanNumeral("XX");
checkIf(30).isConvertedToRomanNumeral("XXX");
checkIf(33).isConvertedToRomanNumeral("XXXIII");
}
```
清单 8-18
所有检查都可以优雅地汇集到一个测试函数中

现在看看我们的测试代码：无冗余、干净、易于阅读。我们自制的断言非常直接且优雅。而且现在添加更多测试变得极其简单，因为每个新测试我们只需编写一行代码。

你可能会抱怨这次重构也有一个小缺点。测试方法的名称现在不如重构前所有测试方法的名称具体（参见第 2 章关于单元测试命名的部分）。我们能容忍这些小缺点吗？我认为可以。我们在这里做了一个折衷：这个小缺点被测试在可维护性和可扩展性方面的优势所弥补。

现在我们可以继续 TDD 周期，并依次为以下三个测试实现生产代码：

```
checkIf(100).isConvertedToRomanNumeral("C");
checkIf(200).isConvertedToRomanNumeral("CC");
checkIf(300).isConvertedToRomanNumeral("CCC");
```

经过三次迭代后，重构步骤之前的代码将如代码清单 8-19 所示。

```
std::string convertArabicNumberToRomanNumeral(unsigned int arabicNumber) {
std::string romanNumeral;
if (arabicNumber == 100) {
romanNumeral = "C";
} else if (arabicNumber == 200) {
romanNumeral = "CC";
} else if (arabicNumber == 300) {
romanNumeral = "CCC";
} else {
while (arabicNumber >= 10) {
romanNumeral += "X";
arabicNumber -= 10;
}
while (arabicNumber >= 1) {
romanNumeral += "I";
arabicNumber--;
}
}
return romanNumeral;
}
```
代码清单 8-19
第九个 TDD 周期中重构前的转换函数

同样，与之前处理 1、2、3 以及 10、20、30 时相同的模式再次出现。我们也可以对百位数使用类似的循环，如代码清单 8-20 所示。

```
std::string convertArabicNumberToRomanNumeral(unsigned int arabicNumber) {
std::string romanNumeral;
while (arabicNumber >= 100) {
romanNumeral += "C";
arabicNumber -= 100;
}
while (arabicNumber >= 10) {
romanNumeral += "X";
arabicNumber -= 10;
}
while (arabicNumber >= 1) {
romanNumeral += "I";
arabicNumber--;
}
return romanNumeral;
}
```
代码清单 8-20
模式逐渐显现，代码中哪些部分可变、哪些部分相同也清晰可辨

### 是时候再次清理了

此时，我们应该再次批判性地审视我们的代码。如果我们继续这样下去，代码将包含大量重复，因为三个 `while` 语句看起来非常相似。不过，我们可以利用这些相似性，将三个 `while` 循环中相同的代码部分抽象出来。

重构时间到了！三个 `while` 循环中唯一不同的代码部分是阿拉伯数字及其对应的罗马数字。我们的想法是将这些可变部分与循环中稳定的其余部分分离开来。

第一步，我们引入一个 `struct`，用于将阿拉伯数字映射到其对应的罗马数字。此外，我们还需要一个该结构体的数组（这里我们将使用 C++ 标准库中的 `std::array`）。最初，我们只向数组中添加一个元素，将字母 "C" 分配给数字 100。参见代码清单 8-21。

```
struct ArabicToRomanMapping {
unsigned int arabicNumber;
std::string romanNumeral;
};
const std::array arabicToRomanMappings {
ArabicToRomanMapping { 100, "C" }
};
```
代码清单 8-21
引入一个数组，用于保存阿拉伯数字与其对应罗马数字之间的映射关系

完成这些准备工作后，我们修改转换函数中的第一个 `while` 循环，以验证基本思路是否可行。参见代码清单 8-22。

```
std::string convertArabicNumberToRomanNumeral(unsigned int arabicNumber) {
std::string romanNumeral;
while (arabicNumber >= arabicToRomanMappings[0].arabicNumber) {
romanNumeral += arabicToRomanMappings[0].romanNumeral;
arabicNumber -= arabicToRomanMappings[0].arabicNumber;
}
while (arabicNumber >= 10) {
romanNumeral += "X";
arabicNumber -= 10;
}
while (arabicNumber >= 1) {
romanNumeral += "I";
arabicNumber--;
}
return romanNumeral;
}
```
代码清单 8-22
用新数组中的条目替换字面量

所有测试都通过了。因此，我们可以继续用映射 "10-is-X" 和 "1-is-I" 填充数组。参见代码清单 8-23。

```
const std::array arabicToRomanMappings {
ArabicToRomanMapping { 100, "C" },
ArabicToRomanMapping {  10, "X" },
ArabicToRomanMapping {   1, "I" }
};
std::string convertArabicNumberToRomanNumeral(unsigned int arabicNumber) {
std::string romanNumeral;
while (arabicNumber >= arabicToRomanMappings[0].arabicNumber) {
romanNumeral += arabicToRomanMappings[0].romanNumeral;
arabicNumber -= arabicToRomanMappings[0].arabicNumber;
}
while (arabicNumber >= arabicToRomanMappings[1].arabicNumber) {
romanNumeral += arabicToRomanMappings[1].romanNumeral;
arabicNumber -= arabicToRomanMappings[1].arabicNumber;
}
while (arabicNumber >= arabicToRomanMappings[2].arabicNumber) {
romanNumeral += arabicToRomanMappings[2].romanNumeral;
arabicNumber -= arabicToRomanMappings[2].arabicNumber;
}
return romanNumeral;
}
```
代码清单 8-23
模式再次出现：明显的代码冗余可以通过一个循环来消除

同样，所有测试都通过了。太棒了！但是仍然存在大量重复代码，因此我们必须继续重构。好消息是，我们现在可以看到，三个 `while` 循环的唯一区别仅仅是数组索引。这意味着，如果我们遍历数组，只需一个 `while` 循环就够了。参见代码清单 8-24。

```
std::string convertArabicNumberToRomanNumeral(unsigned int arabicNumber) {
std::string romanNumeral;
for (const auto& mapping : arabicToRomanMappings) {
while (arabicNumber >= mapping.arabicNumber) {
romanNumeral += mapping.romanNumeral;
arabicNumber -= mapping.arabicNumber;
}
}
return romanNumeral;
}
```
代码清单 8-24
通过基于范围的 for 循环，DRY 原则不再被违反

所有测试均通过。哇，这太棒了！看看这段简洁且可读性强的代码。现在，只需在数组中添加更多条目，就能支持更多阿拉伯数字到罗马数字的映射。我们来试试 1000，它必须被转换为 M。下面是我们的下一个测试：

```
checkIf(1000).isConvertedToRomanNumeral("M");
```

测试按预期失败。通过在数组中添加一个“1000 对应 M”的新元素，这个新测试以及之前的所有测试都应该能通过。

```
const std::array arabicToRomanMappings {
ArabicToRomanMapping { 1000, "M" },
ArabicToRomanMapping {  100, "C" },
ArabicToRomanMapping {   10, "X" },
ArabicToRomanMapping {    1, "I" }
};
```

经过这个小改动后，一次成功的测试运行证实了我们的假设：它起作用了！这相当简单。现在我们可以添加更多测试，例如针对 2000 和 3000 的测试。甚至 3333 也应该能立即生效：

```
checkIf(2000).isConvertedToRomanNumeral("MM");
checkIf(3000).isConvertedToRomanNumeral("MMM");
checkIf(3333).isConvertedToRomanNumeral("MMMCCCXXXIII");
```

很好。我们的代码即使在这些情况下也能正常工作。然而，还有一些罗马数字尚未实现。例如，必须转换为“V”的 5。

```
checkIf(5).isConvertedToRomanNumeral("V");
```

不出所料，这个测试失败了。有趣的问题是：我们现在应该怎么做才能让测试通过？也许你会考虑对这个情况进行特殊处理。但这真的是一个特殊情况吗？还是说我们可以用与之前已实现转换相同的方式来处理这个转换？

可能最简单且有效的方法就是在数组的正确索引处添加一个新元素？嗯，也许值得一试……

```
const std::array arabicToRomanMappings {
ArabicToRomanMapping { 1000, "M" },
ArabicToRomanMapping {  100, "C" },
ArabicToRomanMapping {   10, "X" },
ArabicToRomanMapping {    5, "V" },
ArabicToRomanMapping {    1, "I" }
};
```

我们的假设是正确的：所有测试都通过了！即使是像 6 和 37 这样的阿拉伯数字，也应该能正确转换为其对应的罗马数字。我们通过为这些情况添加断言来验证这一点：

```
checkIf(6).isConvertedToRomanNumeral("VI");
//...
checkIf(37).isConvertedToRomanNumeral("XXXVII");
```

## 接近终点线

毫不意外，我们可以用基本相同的方法来处理“50 对应 L”和“500 对应 D”。

接下来，我们需要处理所谓的减法记数法的实现；例如，阿拉伯数字 4 必须转换为罗马数字“IV”。我们如何才能优雅地实现这些特殊情况呢？

### 提示

如果你想知道如何为这个代码 kata 找出所有重要的测试用例，我只想提醒你回忆一下第 2 章中讨论的等价类划分和边界值分析主题。

嗯，稍加思考就会明白，这些情况其实并没有什么特别之处！归根结底，在数组中添加一条字符串包含两个字符（而非一个字符）的映射规则当然并不被禁止。例如，我们只需在 `arabicToRomanMappings` 数组中添加一个新的“4 对应 IV”条目。你可能会说：“这难道不是一种 hack 吗？”不，我不这么认为。这种做法既务实又简单，而且没有把事情变得不必要的复杂。

因此，我们首先添加一个会失败的新测试：

```
checkIf(4).isConvertedToRomanNumeral("IV");
```

为了让新测试通过，我们为 4 添加相应的映射规则（参见数组中的倒数第二个条目）：

```
const std::array arabicToRomanMappings {
    ArabicToRomanMapping { 1000, "M"  },
    ArabicToRomanMapping {  500, "D"  },
    ArabicToRomanMapping {  100, "C"  },
    ArabicToRomanMapping {   50, "L"  },
    ArabicToRomanMapping {   10, "X"  },
    ArabicToRomanMapping {    5, "V"  },
    ArabicToRomanMapping {    4, "IV" },
    ArabicToRomanMapping {    1, "I"  }
};
```

在执行所有测试并确认它们通过后，我们可以确信我们的解决方案对 4 也有效！因此，我们可以对“9 对应 IX”、“40 对应 XL”、“90 对应 XC”等重复此模式。模式总是相同的，所以我在此不再展示生成的源代码（包含完整代码的最终结果如清单 8-25 所示），但我认为这并不难理解。

## 完成！

有趣的问题是：我们何时知道已经完成了？是当我们必须实现的软件片段完成且所有需求都满足时？还是当我们能够停止运行 TDD 循环时？我们真的需要通过单元测试逐一测试从 1 到 3999 的所有数字，才能知道我们完成了吗？

简单的答案是：如果代码片段上的所有需求都已成功实现，并且我们找不到会导致新生产代码的新单元测试，那么我们就完成了！

这正是我们 TDD 练习中的情况。我们仍然可以向测试方法中添加更多断言；每次测试都会通过，而无需更改生产代码。这就是 TDD 向我们“传达”的方式：“嘿，我的朋友，你完成了！”

结果如清单 8-25 所示。

```
#include <gtest/gtest.h>
#include <string>
#include <array>

int main(int argc, char** argv) {
    testing::InitGoogleTest(&argc, argv);
    return RUN_ALL_TESTS();
}

struct ArabicToRomanMapping {
    unsigned int arabicNumber;
    std::string romanNumeral;
};

const std::array<ArabicToRomanMapping, 13> arabicToRomanMappings {
    ArabicToRomanMapping { 1000, "M"  },
    ArabicToRomanMapping {  900, "CM" },
    ArabicToRomanMapping {  500, "D"  },
    ArabicToRomanMapping {  400, "CD" },
    ArabicToRomanMapping {  100, "C"  },
    ArabicToRomanMapping {   90, "XC" },
    ArabicToRomanMapping {   50, "L"  },
    ArabicToRomanMapping {   40, "XL" },
    ArabicToRomanMapping {   10, "X"  },
    ArabicToRomanMapping {    9, "IX" },
    ArabicToRomanMapping {    5, "V"  },
    ArabicToRomanMapping {    4, "IV" },
    ArabicToRomanMapping {    1, "I"  }
};

std::string convertArabicNumberToRomanNumeral(unsigned int arabicNumber) {
    std::string romanNumeral;
    for (const auto& mapping : arabicToRomanMappings) {
        while (arabicNumber >= mapping.arabicNumber) {
            romanNumeral += mapping.romanNumeral;
            arabicNumber -= mapping.arabicNumber;
        }
    }
    return romanNumeral;
}

// 测试代码从这里开始...

class RomanNumeralAssert {
public:
    RomanNumeralAssert() = delete;
    explicit RomanNumeralAssert(const unsigned int arabicNumber) :
        arabicNumberToConvert(arabicNumber) { }
    void isConvertedToRomanNumeral(std::string_view expectedRomanNumeral) const {
        ASSERT_EQ(expectedRomanNumeral, convertArabicNumberToRomanNumeral(arabicNumberToConvert));
    }
private:
    const unsigned int arabicNumberToConvert;
};

RomanNumeralAssert checkIf(const unsigned int arabicNumber) {
    return RomanNumeralAssert { arabicNumber };
}

TEST(ArabicToRomanNumeralsConverterTestCase, conversionOfArabicNumbersToRomanNumerals_Works) {
    checkIf(1).isConvertedToRomanNumeral("I");
    checkIf(2).isConvertedToRomanNumeral("II");
    checkIf(3).isConvertedToRomanNumeral("III");
    checkIf(4).isConvertedToRomanNumeral("IV");
    checkIf(5).isConvertedToRomanNumeral("V");
    checkIf(6).isConvertedToRomanNumeral("VI");
    checkIf(9).isConvertedToRomanNumeral("IX");
    checkIf(10).isConvertedToRomanNumeral("X");
    checkIf(20).isConvertedToRomanNumeral("XX");
    checkIf(30).isConvertedToRomanNumeral("XXX");
    checkIf(33).isConvertedToRomanNumeral("XXXIII");
    checkIf(37).isConvertedToRomanNumeral("XXXVII");
    checkIf(50).isConvertedToRomanNumeral("L");
    checkIf(99).isConvertedToRomanNumeral("XCIX");
    checkIf(100).isConvertedToRomanNumeral("C");
    checkIf(200).isConvertedToRomanNumeral("CC");
    checkIf(300).isConvertedToRomanNumeral("CCC");
    checkIf(499).isConvertedToRomanNumeral("CDXCIX");
    checkIf(500).isConvertedToRomanNumeral("D");
    checkIf(1000).isConvertedToRomanNumeral("M");
    checkIf(2000).isConvertedToRomanNumeral("MM");
    checkIf(2017).isConvertedToRomanNumeral("MMXVII");
    checkIf(3000).isConvertedToRomanNumeral("MMM");
    checkIf(3333).isConvertedToRomanNumeral("MMMCCCXXXIII");
    checkIf(3999).isConvertedToRomanNumeral("MMMCMXCIX");
}
```

清单 8-25
此版本已使用提交信息“Done”提交到 GitHub

> **注意**
>
> 完整的罗马数字练习源代码（包括其版本历史）可在 GitHub 上找到：[`https://github.com/Apress/clean-cpp20`](https://github.com/Apress/clean-cpp20)。

等等！还有一个非常重要的步骤需要完成：我们必须将生产代码与测试代码分离。我们一直将 `ArabicToRomanNumeralsConverterTestCase.cpp` 文件当作工作台使用，但现在是将成品从台钳上取下来的时候了。换句话说，生产代码现在需要移到一个不同的、尚待创建的新文件中；当然，单元测试仍然应该能够测试这些代码。

在这个最后的重构步骤中，可以做出一些设计决策。例如，是保留一个独立的转换函数，还是将转换方法和数组封装到一个新类中？我明确倾向于后者（将代码嵌入类中），因为这更符合面向对象设计，并且借助封装更容易隐藏实现细节。

无论生产代码将如何提供并集成到其使用环境中（这取决于具体用途），我们无间隙的单元测试覆盖使得出问题的可能性微乎其微。

## TDD 的优势

测试驱动开发是一种用于软件组件增量设计与开发的工具和技术。这就是为什么缩写 TDD 也常被称为“测试驱动设计”。它是在编写生产代码之前，梳理需求或设计的一种方式，当然，这不是唯一的方式。

TDD 的显著优势如下：

*   如果正确实施，TDD 会迫使你在编写软件时采取小步快跑的方式。这种方法确保你始终只需编写几行生产代码，就能再次回到一切正常运行的舒适状态。这也意味着，你距离一切正常运行的状况最多只差几行代码。这与传统方法（即事先编写并修改大量生产代码）的主要区别在于，传统方法往往伴随着软件有时会连续数小时甚至数天无法编译和正常运行的问题。

*   TDD 建立了非常快速的反馈循环。开发者必须始终清楚自己是否仍在正确的系统上工作。因此，对他们来说，拥有一个快速的反馈循环，能在瞬间知道一切是否正常运行，这一点至关重要。复杂的系统测试和集成测试，尤其是那些仍需手动执行的测试，无法做到这一点，而且速度太慢（请回忆第 2 章中的测试金字塔）。

*   先创建单元测试有助于开发者真正思考需要完成什么。换句话说，TDD 确保代码不是简单地从大脑“敲”到键盘上。这很好，因为以这种方式编写的代码通常容易出错、难以阅读，有时甚至是多余的。许多开发者的工作速度往往超过了他们交付高质量工作的实际能力。TDD 是一种从积极意义上让开发者慢下来的方法。管理者们，别担心，让您的开发人员慢下来是件好事，因为当高测试覆盖率展现出其积极效果时，开发过程的质量和速度将很快得到显著提升，这就是回报。

*   通过 TDD，会以可执行代码的形式产生一份无间隙的规格说明。例如，使用办公套件中的文字处理程序以自然语言编写的规格说明是不可执行的——它们是“死产物”。

*   开发者会更自觉、更负责任地处理依赖关系。如果需要另一个软件组件甚至一个外部系统（例如数据库），这种依赖关系可以通过抽象（接口）来定义，并在测试时用测试替身（模拟对象）来替代。由此产生的软件模块（例如类）更小、耦合度更低，并且只包含通过测试所需的代码。

*   通过 TDD 产生的生产代码默认将拥有 100% 的单元测试覆盖率。如果 TDD 被正确执行，那么生产代码中不应该有一行不是由先前编写的单元测试所驱动的。

测试驱动开发可以成为良好且可持续软件设计的驱动因素和促成因素。与许多其他工具和方法一样，TDD 的实践并不能保证良好的设计。它不是解决设计问题的银弹。设计决策仍然由开发者做出，而不是工具。至少，TDD 是一种有助于避免可能被视为糟糕设计的有用方法。许多在日常工作中使用 TDD 的开发者可以证实，使用这种方法很难产生或容忍糟糕混乱的代码。

而且，关于开发者何时完成所有必需功能的实现，这一点是毫无疑问的：如果所有单元测试都通过，并且他们再也找不到任何会导致新代码的新测试用例，那就意味着单元上的所有需求都已满足，工作完成了！一个令人愉悦的附带效果是，这项工作是以高质量完成的。

此外，TDD 工作流程也驱动着待开发单元的设计，尤其是其接口。通过 TDD 和测试优先，API 的设计和实现由其测试用例来指导。任何曾尝试为遗留代码添加单元测试的人都知道这有多困难。这些系统通常是“代码优先”构建的。许多不便的依赖关系和糟糕的 API 设计使得在此类系统中进行测试变得复杂。而如果一个软件单元难以测试，那么它也难以（重复）使用。换句话说，TDD 能对软件单元的可用性提供早期反馈，即该软件在其预期的执行环境中被集成和使用的简便程度。

## 何时不应使用 TDD

最后一个问题是：我们是否应该用测试优先的方法来开发每一段代码？

我明确的答案是：很可能不是！

毫无疑问，测试驱动开发是指导软件设计与实现的绝佳实践。理论上，甚至可以用这种方式开发软件系统的几乎所有部分。作为一种积极的副作用，由此产生的代码默认就是 100% 经过测试的。

但项目中有些部分过于简单、微小或复杂度较低，以至于不值得采用这种方法。如果你能凭经验快速写出代码，因为复杂度和风险都很低，那么你当然可以这样做。这类情况的例子包括：没有功能性的纯数据类（顺便说一句，这本身可能是一种坏味道，但原因另当别论；参见第 6 章关于贫血类的章节），或者用于耦合两个模块的简单胶水代码。

此外，使用 TDD 进行原型开发可能非常困难。当你进入一个全新领域，或者需要在缺乏领域经验的创新环境中开发软件时，有时你并不确定该走哪条路来找到解决方案。在需求非常不稳定且模糊的项目中，先编写单元测试可能是一项极具挑战性的任务。有时，最好先快速轻松地写出一个初步解决方案，然后在后续步骤中通过补充单元测试来确保其质量。

另一个 TDD 无法帮助解决的重大挑战是获得良好的架构。TDD 并不能替代对软件系统粗粒度结构（子系统、组件等）的必要思考。当你面临关于框架、库、技术或架构模式的根本性决策时，TDD 可能不是做出这些决策的合适方法。

UI 代码似乎也抗拒这种实践。以测试驱动的方式开发应用程序的（图形）用户界面似乎很困难，甚至不可能。这其中的原因之一可能是，需要一定的想象力才能对 UI 应该是什么样子有一个概念：用户应该如何通过视觉引导完成用例流程？我们讨论的是多少个屏幕或对话框？前置条件是什么？在发生错误时，给用户的视觉反馈应该是什么样子？所有这些问题，即使是领域专家和其他利益相关者，也可能不容易回答。

在这种情况下，一种称为*行为驱动开发*（BDD）的方法可能会有所帮助，它是 TDD 的扩展。BDD 提倡与业务人员和 QA 人员一起编写包含验收标准的规格故事。这些故事可以（虚拟地或真实地）逐步执行，从而驱动待开发的软件改变其状态。通过 BDD，可以系统地探索用户与软件的交互，并推导出对 UI 的需求。

对于其他所有情况，我强烈推荐使用 TDD。当你必须用 C++ 开发一个软件单元（如函数或类）时，这种方法可以节省大量时间、避免很多头疼的问题和错误的起步。

> *“对于任何比几行代码更复杂的东西，软件工匠用测试驱动代码的速度，可以和其他开发者不用测试写代码的速度一样快，甚至更快。”*
> 
> ——桑德罗·曼库索

### 提示

如果你想更深入地了解 C++ 的测试驱动开发，我推荐 Jeff Langr 的精彩著作《现代 C++ 编程与测试驱动开发》[Langr13]。Jeff 的书提供了对 TDD 更深刻的见解，并为你提供了关于在 C++ 中进行 TDD 的挑战和回报的实践课程。

### TDD 不能替代代码审查

> *“只要眼球足够多，所有 bug 都会变浅。”*
> 
> ——埃里克·S·雷蒙德，林纳斯定律，《大教堂与集市》，1999 年

让我们用一个不仅在 C++ 开发项目环境中扮演重要角色的话题来结束本章：代码审查。

在当今世界，代码审查中应用的所谓多眼原则可能看起来有些过时且耗时，但它是软件开发中经过验证的知识共享和质量保证手段。谁没有过这样的经历——有时只需让同事快速看一眼你苦思冥想了好几个小时的棘手问题，她就能立刻给你决定性的提示来解决它？

代码审查远不止是让另一位开发者审查和改进一段代码。在团队中，代码审查还有助于开发者更好地了解他们的代码库。他们可以分享关于如何更好地实现某段软件的想法，同时也能学习到新的技术和实践来提升自己的技能。代码审查简化了关于代码库的讨论，使新团队成员更容易、更快地理解正在开发的系统。

以下问题和要点可以在代码审查中澄清和讨论：

*   被审查的代码中是否存在明显的 bug？
*   被审查的代码是否满足可读、可理解和可良好维护的代码要求？是否遵循了整洁代码原则？是否存在不良或不必要的依赖？
*   被审查代码的所有需求是否都已被考虑并实现？
*   被审查代码的测试是否充分？
*   新代码是否符合现有的风格和格式指南？
*   被审查代码的实现是否恰当且高效，或者是否有更短、更优雅、更好的方法来实现相同的结果（例如，开发者不知道的某个库函数）？
*   我能否从被审查代码的开发者那里学到、借鉴或吸取一些经验教训，例如，一个特别优雅且优秀的解决方案，或者一个我之前不知道的库特性？

代码审查可以通过多种方式进行。非正式的代码审查可以是简单地请你的同事快速看一下你刚写的代码，看看他们是否注意到什么问题（“肩后审查”）。在一些开发组织中，审查是正式化的，甚至有一个定义好的流程。在其他一些组织中，代码审查被组织成定期的团队社交活动，例如，开发团队每周花一两个小时，边喝咖啡吃蛋糕边审查和讨论一些代码。通过结对编程，可以说实现了持续的代码审查，因为在编写代码时，多眼原则就已经生效了。

除了少数团队成员聚在一起一两个小时的实体（同行）代码审查技术外，还有具备代码审查功能的集中式软件工具，这些工具通常与版本控制系统和开发者的 IDE 集成。它们既有优点也有缺点。优点是这类工具能自动确保可追溯性，并且通常也提供报告功能。此外，它们似乎还能节省时间，因为不需要召开耗时的代码审查会议。

这些工具的缺点是，你必须找到一个能很好地融入你开发流程的工具。此外，应确保这些工具绝不能取代团队不可或缺的面对面沟通：软件开发也是一种社交活动，而直接沟通是成功的关键因素。

有人说，有了测试驱动开发（TDD），基本上就可以不用代码审查了。他们认为，在 TDD 的帮助下，开发者被迫产出高质量的代码，以至于审查不再能带来任何进一步的改进。

**但请注意：这是一个谬论！** 如果每个开发者都只为自己编写测试用例、代码和 API，那么就缺少了另一位开发者的视角，即能够从不同角度检查上述要点的人。每个开发者都会陷入自己的思维定势。因此，既无法进行知识共享，人们也无法相互学习。从中长期来看，代码质量将会受损。

一种将代码审查和 TDD 结合起来并并行执行的方法是前面提到的*结对编程*。结对伙伴可以讨论测试用例、算法、结构、命名和 API 设计，从而共同改进。错误可以更早地被发现，因为四只眼睛比两只眼睛看得更多。早期且频繁的反馈可以显著提高代码质量，而你能得到的最早反馈莫过于来自你的结对伙伴。并且，通过更换结对伙伴，知识可以持续地在整个团队中传播。