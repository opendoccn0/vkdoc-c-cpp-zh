# 第 8 章 使用文件

在本章中，我们将解释以下内容：

*   如何从文件读取数据
*   如何将输出发送到文件
*   文本文件和二进制文件的区别
*   内部文件名和外部文件名的区别
*   `fopen` 和 `fclose`
*   `getc` 和 `putc`
*   `feof` 和 `ferror`
*   `fgets` 和 `fputs`
*   如何编写程序比较两个文本文件
*   如何对二进制文件执行输入/输出
*   如何处理记录型二进制文件
*   什么是随机存取文件
*   如何从随机存取文件创建和检索记录
*   什么是索引文件
*   如何使用索引更新随机存取文件

8.1 从文件读取数据

几乎所有我们需要存储在计算机上的东西都必须存储在文件中。我们使用文本文件来存储用文本编辑器或文字处理器创建的各类文档。我们使用二进制文件来存储照片图像文件、声音文件、视频文件和“记录”文件。在本章中，我们将展示如何创建和操作文本文件与二进制文件。我们还将解释如何使用那种最通用的文件类型——随机存取文件。

到目前为止，我们的大多数程序都是从标准输入流（键盘）读取数据，并将输出写入标准输出流（屏幕）。少数程序从文件读取数据并将输出发送到文件。我们现在更详细地解释文件输入/输出。

假设我们希望能够从文件 `input.txt` 读取数据。我们需要做的第一件事是声明一个称为*文件指针*的标识符。这可以通过以下语句完成：

```
        FILE * in;     // 读作 "文件指针 in"
```



单词 `FILE` 必须按所示方式拼写，全部使用大写字母。`*` 前后的空格可以省略。因此，你可以写成 `FILE* in`、`FILE *in`，甚至 `FILE*in`。我们使用了标识符 `in`；任何其他标识符也可以，例如 `inf`、`infile`、`inputFile` 或 `payData`。

第二件必须做的事是将文件指针 `in` 与文件 `input.txt` 关联起来，并告诉 C 语言我们将从该文件中读取数据。这通过使用函数 `fopen` 来完成，如下所示：

```
        in = fopen("input.txt", "r");
```

这表示“打开文件 `input.txt` 用于读取”（`"r"` 表示读取）。如果我们希望打开一个文件用于写入（即接收输出），我们将使用 `"w"`。通常将前面两条语句合并为一条，如下所示：

```
        FILE * in = fopen("input.txt", "r");
```

完成此操作后，一个数据指针将定位在文件的开头。该指针指示 C 语言开始查找下一个数据项的文件位置。随着数据项被读取，指针会在文件中移动。你可以想象它始终位于刚刚读取的最后一个数据项之后。

现在我们可以编写从文件读取数据的语句了。我们很快就会看到具体方法。

我们需要确保文件存在且包含适当的数据。否则，我们会收到类似“文件未找到”的错误消息。如果需要，我们可以指定文件的*路径*。

假设文件位于 `C:\testdata\input.txt`。

我们通过以下方式指定将从该文件读取数据：

```
        FILE * in = fopen("C:\\testdata\\input.txt", "r");
```

回想一下，转义序列 `\\` 用于在字符串中表示 `\`。

8.1.1 fscanf

一旦文件已打开用于读取，我们就使用语句（更准确地说，是函数）`fscanf` 从文件中读取数据。它的使用方式与 `scanf` 相同，只是第一个参数是文件指针 `in`。例如，如果 `num` 是 `int` 类型，以下语句将从文件 `input.txt`（与 `in` 关联的那个文件）中读取一个整数并将其存储在 `num` 中：

```
        fscanf(in, "%d", &num);
```

请注意，参数是文件指针，而不是文件名。当我们完成从文件读取数据后，应该关闭它。这通过 `fclose` 完成，如下所示：

```
        fclose(in);
```

它有一个参数，即文件指针（不是文件名）。此语句会断开文件指针 `in` 与文件 `input.txt` 的关联。如果需要，我们现在可以使用以下方式将标识符 `in` 与另一个文件（例如 `payData.txt`）链接起来：

```
        in = fopen("payData.txt", "r");
```

请注意，我们不会重复声明中的 `FILE *` 部分，因为 `in` 已经被声明为 `FILE *`。后续的 `fscanf(in, ...)` 语句将从文件 `payData.txt` 中读取数据。

8.1.2 计算文件中若干数字的平均值

为了说明 `fscanf` 的用法，让我们编写程序 P8.1 来从文件中读取若干数字并计算它们的平均值。假设文件名为 `input.txt`，其中包含若干个正整数，并以 `0` 表示结束；示例如下：

```
        24 13 55 32 19 0
```

程序 P8.1 展示了如何将文件定义为数据读取的来源，以及如何计算平均值。

*程序 P8.1*

```
        //从文件中读取数字并计算平均值；0 表示数据结束
        #include <stdio.h>
        int main() {
           FILE * in = fopen("input.txt", "r");
           int num, sum = 0, n = 0;
           fscanf(in, "%d", &num);
           while (num != 0) {
              n = n + 1;
              sum = sum + num;
              fscanf(in, "%d", &num);
           }
           if (n == 0) printf("\n 未输入任何数字\n");
           else {
              printf("\n 输入了 %d 个数字\n", n);
              printf("总和为 %d\n", sum);
              printf("平均值为 %3.2f\n", (double) sum/n);
           }
           fclose(in);
        } //结束 main
```

如果数据文件包含以下内容：

```
        24 13 55 32 19 0
```

输出将是：

```
        提供了 5 个数字
        总和为 143
        平均值为 28.60
```

文件中的数字可以以“自由格式”提供——任意数量的数字可以放在一行上。例如，示例数据可以像前面那样写在一行上，或者如下所示：

```
        24   13
        55 32
              19 0
```

**或者**

```
        24   13

32 19

```

**或者**

```

```

当你尝试运行此程序时，它可能无法正常运行，因为找不到文件 `input.txt`。这可能是因为编译器在错误的位置查找文件。有些编译器期望在程序文件所在的文件夹/目录中找到该文件。其他编译器则期望在编译器所在的文件夹/目录中找到它。

尝试将 `input.txt` 依次放置在这些文件夹中，然后运行程序。如果这不起作用，那么你需要在 `fopen` 语句中指定文件的完整路径。例如，如果文件位于 `C:` 驱动器上的 `CS10E` 文件夹中的 `data` 文件夹内，你需要使用以下语句：

```
        FILE * in = fopen("C:\\CS10E\\data\\input.txt", "r");
```

8.2 将输出发送到文件

我们刚刚学习了如何从文件读取数据。现在我们将向你展示如何将输出发送到文件。

这很重要，因为当我们将输出发送到屏幕时，退出程序或关闭计算机后输出就会丢失。如果我们需要保存输出，就必须将其写入文件。这样，只要我们希望保留该文件，输出就始终可用。

该过程与从文件读取类似。我们必须声明一个文件指针（我们将使用 `out`），并使用 `fopen` 将其与实际文件（例如 `output.txt`）关联起来。这可以通过以下方式完成：

```
        FILE * out = fopen("output.txt", "w");
```

这表示“打开文件 `output.txt` 用于写入”（`"w"` 表示写入）。执行此语句时，如果文件 `output.txt` 不存在，则会创建它。如果它存在，其内容将被销毁。换句话说，你写入文件的内容将*替换*其原始内容。请注意，不要打开一个你想保留其内容的文件进行写入。除了 `"r"` 和 `"w"` 之外，还有其他打开文件的*模式*。这些模式将在第 8.5 节中讨论。

8.2.1 fprintf

一旦文件已打开用于写入，我们就使用语句（更准确地说，是函数）`fprintf` 将输出发送到文件。它的使用方式与 `printf` 相同，只是第一个参数是文件指针 `out`。例如，如果 `sum` 是值为 `143` 的 `int` 类型，语句：

```
        fprintf(out, "总和为 %d\n", sum);
```

将把以下内容写入文件 `output.txt`：

```
        总和为 143
```

请注意，`fprintf` 的第一个参数是文件指针，而不是文件名。

当我们完成向文件写入输出后，必须关闭它。这对于输出文件尤其重要；由于某些操作系统的配置方式，¹ 这是确保所有输出都发送到文件的唯一方法。我们使用 `fclose` 关闭文件，如下所示：

```
        fclose(out);
```

它有一个参数，即文件指针（不是文件名）。此语句会断开文件指针 `out` 与文件 `output.txt` 的关联。如果需要，我们现在可以使用以下方式将标识符 `out` 与另一个文件（例如 `payroll.txt`）链接起来：

```
        out = fopen("payroll.txt", "w");
```

请注意，我们不会重复声明中的 `FILE *` 部分，因为 `out` 已经被声明为 `FILE *`。后续的 `fprintf(out, ...)` 语句将把输出发送到文件 `payroll.txt`。

例如，在程序 P8.1 中，我们可以通过将 `printf` 语句替换为 `fprintf` 来将输出发送到文件 `output.txt`，如下所示：



```
        if (n == 0) fprintf(out, "No numbers entered\n");
        else {
           fprintf(out, "%d numbers were entered\n", n);
           fprintf(out, "The sum is %d\n", sum);
           fprintf(out, "The average is %3.2f\n", (double) sum/n);
        }
```

如前所述，如果需要，你可以在 `fopen` 语句中指定文件的完整路径。例如，如果要将输出发送到 `C:` 盘 `results` 文件夹中的 `output.txt` 文件，可以使用以下代码：

```
        FILE * out = fopen("c:\\results\\output.txt", "w");
```

8.3 文本文件与二进制文件

*文本*文件是按行组织的字符序列。从概念上讲，我们认为每一行都以换行符结尾。然而，根据宿主环境的不同，可能会发生某些字符转换。例如，如果我们将换行符 `\n` 写入文件，它可能会被转换为两个字符——一个回车符和一个换行符。

因此，写入的字符与存储在外部设备上的字符之间不一定存在一一对应关系。同样，文件中存储的字符数与读取的字符数之间也可能不存在一一对应关系。

*二进制*文件只是一个字节序列，在输入或输出时*不会*发生字符转换。因此，读取或写入的内容与文件中存储的内容之间存在*一一对应*关系。

除了可能的字符转换外，文本文件和二进制文件之间还有其他区别。举例来说，如果一个整数存储在 2 个字节（16 位）中，数字 `3371` 将存储为 `00001101 00101011`。

如果我们将这个数字写入文本文件，它会被写为字符 '3'，后跟字符 '3'，再跟 '7'，最后跟 '1'，总共占用 4 个字节。然而，我们可以直接将这 2 个字节原样写入二进制文件。

尽管我们仍然可以将它们视为两个字符的序列，但它们包含的值可能不代表任何有效字符。在这种情况下，这两个字节的十进制值分别是 `13` 和 `43`，如果将其解释为两个 ASCII 字符，则分别是回车符 (CR) 和 `'+'`。

另一种理解方式是，通常文本文件中的每个字节都包含一个人类可读的字符，而二进制文件中的每个字节通常包含一个任意的位模式。二进制文件对于将数据从其内部表示形式直接写入外部设备（通常是磁盘文件）非常重要。

标准输入和输出被视为文本文件。磁盘文件可以创建为文本文件或二进制文件。我们稍后将介绍如何操作。

8.4 内部文件名与外部文件名

使用计算机的通常方式是通过其操作系统。我们通常使用文字处理器或文本文件编辑器创建和编辑文件。当我们创建文件时，我们会给它一个名称，每当需要对文件进行任何操作时，我们都会使用这个名称。这是操作系统所识别的文件名。

我们将此类名称称为*外部*文件名。（此处使用术语*外部*表示“C 程序外部”。）在编写程序时，我们可能需要指定，例如，从文件中读取数据。程序需要使用文件名，但出于多种原因，此名称不应是外部文件名。主要原因如下：

*   要读取的文件可能尚未创建。
*   如果外部名称与程序绑定，则该程序只能读取具有该名称的文件。如果数据位于不同名称的文件中，则要么必须修改程序，要么必须重命名文件。
*   程序的可移植性会降低，因为不同的操作系统有不同的文件命名约定。在一个系统上有效的外部文件名在另一个系统上可能无效。

出于这些原因，C 程序使用*内部*文件名——这就是前面提到的文件指针。例如，当我们编写以下代码时，我们将内部名称 `in` 与外部文件 `input.txt` 关联起来：

```
        FILE * in = fopen("input.txt", "r");
```

这是唯一提到外部文件名的语句。程序的其余部分都是使用 `in` 编写的。当然，我们甚至可以更灵活地编写如下代码：

```
        FILE * in = fopen(fileName, "r");
```

当程序运行时，我们通过 `fileName` 提供文件名，如下所示：

```
        printf("Enter file name: ");
        gets(fileName);
```

在接下来的几节中，我们将讨论一些处理文件所需的常用函数。

8.5 fopen 和 fclose

到目前为止，我们已经了解了如何在简单情况下使用 `fopen` 和 `fclose`。在本节中，我们将更详细地研究这些函数。

标准函数 `fopen` 返回一个指向 `FILE` 的指针，其原型在 `stdio.h` 中声明如下：

```
        FILE *fopen(char name[], char mode[]);
```

或

```
        FILE *fopen(char *name, char *mode);
```

或

```
        FILE *fopen(char *, char *);
```

两个参数都是字符串（更准确地说，是字符指针）。第一个参数指定外部文件名，第二个参数指定文件的使用方式，例如，是文本文件还是二进制文件，是用于读取还是写入。有效的模式如下：

*   `"r"`：打开文本文件进行读取。文件必须存在。
*   `"w"`：创建文本文件进行写入。如果文件存在，其内容将被销毁；否则，如果可能，则创建该文件。
*   `"a"`：打开文本文件进行追加（在末尾写入）。如果文件不存在，如果可能，则创建该文件；某些系统可能会报告错误。
*   `"r+"`：打开文本文件进行读取和写入。文件必须存在。
*   `"w+"`：创建文本文件进行读取和写入。如果文件存在，其内容将被销毁；否则，如果可能，则创建该文件。
*   `"a+"`：打开文本文件进行读取和追加。如果文件存在，其内容将被保留。如果文件不存在，如果可能，则创建该文件；某些系统可能会报告错误。

以读取模式（`"r"` 或 `"r+"`）打开的文件必须存在。如果不存在，则 `fopen` 返回 `NULL`。如前所述，某些模式（例如 `"w"` 或 `"a"`）要求创建文件。如果无法创建（例如，用户可能已超出分配的磁盘空间，或磁盘可能处于写保护状态），则 `fopen` 返回 `NULL`。如果外部文件存在，则以写入模式打开会导致旧内容被销毁。

如果文件以 `"a"` 或 `"a+"` 模式打开，则所有写入操作都发生在文件末尾。即使使用 `fseek` 或 `rewind`（第 8.10.1 节）重新定位了文件指针，这一点也成立。当即将发生写入操作时，文件指针会定位到文件末尾。这确保了现有数据不会被覆盖。

当将 `"b"` 添加到上述模式中时，文件将被视为二进制文件，而不是文本文件。因此，以下也是有效的模式：

*   `"rb"`：打开二进制文件进行读取。文件必须存在。
*   `"wb"`：创建二进制文件进行写入。如果文件存在，其内容将被销毁；否则，如果可能，则创建该文件。
*   `"ab"`：打开二进制文件进行追加（在末尾写入）。如果文件不存在，如果可能，则创建该文件；某些系统可能会报告错误。
*   `"rb+"`：打开二进制文件进行读取和写入。文件必须存在。
*   `"wb+"`：创建二进制文件进行读取和写入。如果文件存在，其内容将被销毁；否则，如果可能，则创建该文件。
*   `"ab+"`：打开二进制文件进行读取和追加。如果文件存在，其内容将被保留。如果文件不存在，如果可能，则创建该文件；某些系统可能会报告错误。



请注意，基本模式为读取（`"r"`）、写入（`"w"`）和追加（`"a"`）。添加 `"+"` 可同时允许读取和写入，而添加 `"b"` 则指定文件按二进制文件处理。模式 `"rb+"`、`"wb+"` 和 `"ab+"` 也可分别写作 `"r+b"`、`"w+b"` 和 `"a+b"`。

考虑以下语句：

```
        FILE *inPay = fopen("payrollNov.txt", "r");
```

该语句表示以读取方式打开外部文件 `payrollNov.txt`。如果该文件不存在，则会产生错误，并且 `fopen` 会返回 `NULL`。如果文件存在，则 `fopen` 会返回内存中存储该文件信息位置的地址。

在示例中，该地址被赋值给 `inPay`，从而在外部文件名 `payrollNov.txt` 与内部名称 `inPay` 之间建立了连接。后续对外部文件的访问仅通过内部名称进行。文件打开后，我们可以使用 `fscanf` 等函数从中读取数据。例如，以下语句表示从与 `inPay` 关联的文件中读取 `name`、`hours` 和 `rate` 的值：

```
        fscanf(inPay, "%s %f %f", name, &hours, &rate);
```

`fscanf` 的使用方式与 `scanf` 相同，区别在于第一个参数现在是一个文件指针。

当我们完成文件的使用后，必须将其关闭。这通过标准函数 `fclose` 完成。之前的文件可以通过以下方式关闭：

```
        fclose(inPay);
```

在示例中，该语句切断了内部名称 `inPay` 与外部文件 `payrollNov.txt` 之间的关联。如果需要，名称 `inPay` 现在可以用于另一个外部文件。

在程序终止之前关闭所有文件非常重要。未能这样做可能导致输出丢失或文件损坏。

如前所述，外部文件名 `payrollNov.txt` 与程序绑定，因为它被用在 `fopen` 语句中。如果要处理的数据位于另一个文件中，例如 `payrollDec.txt`，则打开文件的语句必须更改为以下内容：

```
        FILE *inPay = fopen("payrollDec.txt", "r");
```

或者，必须将文件名更改为 `payrollNov.txt`，但这可能并不理想。

更灵活的方法是让用户在运行时提供外部文件的名称。例如，如果 `payFile` 是一个足够容纳文件名的字符数组，那么我们可以这样使用：

```
        printf("请输入工资数据文件名：");
        gets(payFile);
        inPay = fopen(payFile, "r");
```

为了防止用户输入错误的文件名或忘记创建文件，我们可以利用 `fopen` 会返回 `NULL` 这一事实来进行检查，如下所示：

```
        do {
           printf("请输入工资数据文件名：");
           gets(payFile);
           inPay = fopen(payFile, "r");
           if (inPay == NULL) printf("文件不存在或不可用\n");
        } while (inPay == NULL);
```

现在，只有当输入了存在的文件名时，才会退出 `do...while` 循环。像往常一样，对 `inPay` 的赋值和（与 `NULL` 的）测试可以在一条语句中完成。

```
        if ((inPay = fopen(payFile, "r")) == NULL) printf("文件不存在\n");
```

继续这个例子，假设我们想将工资报告写入一个名为 `payReportNov.txt` 的外部文件。假设 `outPay` 声明如下：

```
        FILE *outPay;
```

那么以下语句会将内部名称 `outPay` 与文件 `payReportNov.txt` 关联起来：

```
        outPay = fopen("payReportNov.txt", "w");
```

然后，可以使用 `fprintf` 等函数将输出发送到该文件，如下所示：

```
        fprintf(outPay, "姓名：%s,  净工资：$%7.2f\n", name, salary);
```

`fprintf` 与 `printf` 相同，区别在于第一个参数现在是一个文件指针，指示输出发送的目标位置。

如前所述，最好让用户在运行时提供文件名，并使用字符数组变量作为 `fopen` 的第一个参数。

8.6 getc 和 putc

逐个字符地读取和写入是许多 C 程序的基础。我们曾使用 `getchar()` 从标准输入读取一个字符，并使用 `putchar()` 将一个字符发送到标准输出。

要从命名文件中读取一个字符，我们使用 `getc`，如下所示，其中 `filePtr` 是指向正在读取字符的文件的指针：

```
        int ch = getc(filePtr);
```

返回下一个字符的整数值。在文件末尾，返回 `EOF`（在 `stdio.h` 中定义）。由于 `EOF` 必须与任何*可能*返回的字符区分开来，因此它不能是任何字符的值。`EOF` 的值是一个整数（通常为 0），该值不能是任何字符的值。出于这个原因，`getc` 返回一个 `int` 而不是 `char`。

要向文件写入一个字符，我们可以使用 `putc`，如下所示：

```
        putc(ch, filePtr);
```

请注意，文件指针是 `putc` 的*第二个*参数。

在 C 语言中，文件指针 `stdin` 和 `stdout` 被预定义为分别指向标准输入和标准输出。因此，`getchar()` 等同于 `getc(stdin)`，而 `putchar(ch)` 等同于 `putc(ch, stdout)`。

8.7 feof 和 ferror

为了保持程序简单，我们之前没有过多担心输入/输出可能出现的错误。然而，尽管我们希望此类错误不会发生，但可能性是真实存在的，我们现在将更详细地讨论这个主题。

当从文件读取数据时，可能会出现几种情况。

*   数据可能被成功读取。
*   可能会尝试读取超出文件末尾的数据。
*   可能发生读取错误；例如，磁盘可能已损坏。

如果尝试读取超出文件末尾，读取数据的函数会返回 `EOF`。然而，如果遇到错误（例如，尝试写入一个仅为读取而打开的文件），这些函数中的许多也会返回 `EOF`。程序如何确定是哪种情况呢？

函数 `feof` 可用于检查文件的文件结束条件。其原型为：

```
        int feof(FILE *fp);
```

`feof` 的参数是一个文件指针（例如 `fp`）。如果已到达与 `fp` 关联的文件的末尾，则返回非零值（真）；否则，返回零（假）。例如，要将一个文件（与 `fp` 关联）复制到标准输出，我们可以这样使用：

```
        while (!feof(fp)) putchar(getc(fp));
```

然而，这里存在一个微妙的危险。如果由于某种原因文件变得不可用，`feof` 将不会返回真，程序将陷入循环。因此，最好编写以下代码（`ch` 是一个 `int`）：

```
        while ((ch = getc(fp)) != EOF) putchar(ch);
```

现在，如果遇到文件错误，`getc` 将返回 `EOF`，循环将终止。

对于*文本*文件，使用 `EOF` 测试文件末尾是可行的。这是因为 C 语言保证 `EOF` 的（整数）值与任何其他字符的值都不同。因此，只有当实际到达文件末尾时，才会返回 `EOF`。

不幸的是，对于二进制文件，情况并非如此。这是因为二进制文件由任意的位模式组成（与表示字符的位模式相反）。因此，任意字节的值完全有可能与 `EOF` 的值相同。将这样的字节与 `EOF` 进行比较会导致错误地认为已到达文件末尾。因此，对于二进制文件，测试文件末尾最安全的方法是使用函数 `feof`。

函数 `ferror` 接受一个文件指针（例如 `fp`），如果在上次尝试的文件操作中发生错误，则返回非零值（真）；否则，返回零（假）。其原型如下：

```
        int ferror(FILE *fp);
```



并且可以像以下示例那样使用（`chFile` 是一个 `FILE *`）：

```
        fscanf(chFile, "%d %f", &age, &allowance); // int age; float allowance;
        if (ferror(chFile)) fprintf(stderr, "读取年龄、津贴时出错\n");
```

由于（针对给定文件的）错误指示可能由任何文件操作设置，因此在某个操作之后立即测试它非常重要。如果不这样做，错误可能会丢失。例如，假设执行了两次 `scanf`，然后调用了 `ferror`。如果它返回真，我们将无法知道错误是由于第一次还是第二次调用 `scanf` 引起的。

8.8 fgets 和 fputs

这是两个可用于任意文件的标准函数：`fgets` 用于读取整个字符串（直到并包括下一个换行符），而 `fputs` 用于输出一个可能包含也可能不包含换行符的字符串。

`fgets` 的原型如下：

```
        char *fgets(char line[], int max, FILE *infile);
```

字符数组 `line` 必须至少有 `max` 个元素。从 `infile` 读取字符并存储在 `line` 中，直到遇到 `newline` 或已存储 `max-1` 个字符，以先到者为准。如果遇到 `newline` 且尚未存储 `max-1` 个字符，则将 `\n` 添加到 `line`。无论哪种情况，`line` 都以 `\0` 结尾。

如果 `line` 中至少存储了一个字符（`\0` 除外），则 `fgets` 返回 `line`（实际上是指向存储字符的指针）。如果遇到文件结尾且 `line` 中未存储任何字符，则 `fgets` 返回 `NULL`。如果发生错误，`fgets` 也返回 `NULL`。由于文件结尾和错误条件都返回 `NULL`，因此必须使用函数 `feof` 和/或 `ferror` 来确定发生了哪一种情况。请注意，文件指针是*最后一个*参数，而不是像 `fscanf` 或 `fprintf` 中那样是第一个参数。

`fgets` 对于读取可能包含空格或制表符的字符串很有用。回想一下，`fscanf` 的 `%s` 选项不能用于读取包含空格或制表符的字符串。

`fputs` 的原型如下：

```
        int fputs(char strng[], FILE *outFile);
```

`strng` 包含要写入 `outFile` 的字符串（以 `\0` 正确终止）。它可以包含*任何*字符，包括换行符。终止的 `\0` 不会被写入。如果成功，`fputs` 返回一个非负值；如果不成功，则返回 `EOF`。

8.8.1 示例：比较两个文件

此示例使用 `fgets` 比较两个文件，打印它们不同的第一行（如果有的话）。

程序 P8.2 从两个文件中读取行（使用 `fgets`），直到发现不匹配或其中一个文件结束。它还说明了一种使用函数 `getFileName` 验证用户输入文件名的方法。

*程序 P8.2*

```
        #include <stdio.h>
        #include <string.h>
        #define MaxName 20
        #define MaxLine 101
        int main() {
           char name1[MaxName], name2[MaxName];
           char line1[MaxLine], line2[MaxLine];
           FILE *file1, *file2, *getFileName(char *, char *);
           char *eof1, *eof2;

int lineNum = 0;
           file1 = getFileName("第一个文件？", name1);
           file2 = getFileName("第二个文件？", name2);

while (((eof1 = fgets(line1, MaxLine, file1)) != NULL) &&
                    ((eof2 = fgets(line2, MaxLine, file2)) != NULL) &&
                    (strcmp(line1, line2) == 0))
              lineNum++;
           // 此时，linenum 是找到的匹配行数
           if (eof1 == NULL) //第一个文件结束
              if (fgets(line2, MaxLine, file2) == NULL) //第二个也结束
                 printf("\n 文件完全相同\n\n");
              else    //第一个文件结束，第二个文件未结束
                 printf("\n%s（共 %d 行）是 %s 的子集\n", name1, lineNum, name2);
           else if (eof2 == NULL)  //第一个文件未结束，第二个文件结束
              printf("\n%s（共 %d 行）是 %s 的子集\n", name2, lineNum, name1);
           else {  //发现不匹配
              printf("\n 文件在第 %d 行不同\n", ++lineNum);
              printf("这两行分别是 \n%s 和 \n%s\n", line1, line2);
           }
           fclose(file1);
           fclose(file2);
        } //结束 main

FILE * getFileName(char *prompt, char *name) {
        //将文件名存储在 'name' 中并返回指向该文件的指针
           FILE *filePtr;
           do {
              printf("%s ", prompt); gets(name);
              if ((filePtr = fopen(name, "r")) == NULL)
                 printf("文件不存在或访问被拒绝\n");
           } while (filePtr == NULL);
           return filePtr;
        } //结束 getFileName
```

如果第一个文件包含以下内容：

```
one and one are two
two and two are four
three and three are six
four and four are eight
five and five are ten
six and six are twelve
```

并且第二个文件包含以下内容：

```
one and one are two
two and two are four
three and three are six
four and four are eight
this is the fifth line
six and six are twelve
```

程序将打印以下内容：

```
文件在第 5 行不同
这两行分别是
five and five are ten
 和
this is the fifth line
```

以下几点需要注意：

*   支持的最大文件名称长度为 `MaxName–1`。
*   支持的最大行长度（包括 `\n`）为 `MaxLine–1`。
*   文件名使用 `gets` 读取，因此可能包含空格。使用 `gets` 时，`\n` 永远不会成为返回字符串的一部分。
*   为简洁和简单起见，我们假设读取文件时不会发生错误——文件被读取直到其中一个结束。为了处理错误，我们可以使用 `ferror` 来确定是否是读取错误导致 `fgets` 返回 `NULL`。或者，我们可以使用 `feof` 来确定是否确实到达了文件结尾。

8.9 二进制文件的输入/输出

如前所述，二进制文件包含的数据形式与数据的内部表示完全对应。例如，如果一个 `float` 变量占用 4 字节内存，将其写入二进制文件只需制作这 4 个字节的精确副本。另一方面，将其写入文本文件会导致其转换为字符形式，并将获得的字符存储在文件中。

通常，二进制文件只能从程序内部创建，并且其内容只能由程序读取。例如，列出二进制文件只会产生“乱码”，有时还会产生错误。相比之下，文本文件可以通过键入内容来创建，其内容可以由人类列出和读取。然而，二进制文件具有以下优点：

*   数据与二进制文件之间的传输速度比文本文件快得多，因为无需进行数据转换；数据按原样读写。
*   诸如数组和结构体之类的数据类型值可以写入二进制文件。对于文本文件，必须写入单个元素。
*   存储在二进制文件中的数据通常比存储在文本文件中的相同数据占用更少的空间。例如，整数 –25367（六个字符）在文本文件中占用 6 个字节，但在二进制文件中仅占用 2 个字节。



C 语言提供了函数 `fread` 和 `fwrite` 用于处理二进制文件。

8.9.1 fread 和 fwrite

考虑这样一个问题：从标准输入读取整数，并将其以内部形式写入一个（二进制）文件。假设这些数字要存储在外部文件 `num.bin` 中。这可以通过程序 P8.3 来实现。

*程序 P8.3*

```
        #include <stdio.h>
        int main() {
           FILE *intFile;
           int num;

if ((intFile = fopen("num.bin", "wb")) == NULL) {
              printf("Cannot open file\n");
              return -1;
           }
           while (scanf("%d", &num) == 1)
              fwrite(&num, sizeof(int), 1, intFile);
           fclose (intFile);
        } //end main
```

该程序从标准输入读取数据，直到读取到无效整数或遇到文件结束符（例如，用户输入 `Ctrl-z`）。

在程序 P8.3 中，`num.bin` 以 `"wb"` 模式打开，这意味着“以写入方式打开一个二进制文件”。如果文件无法打开，则会打印一条消息，并终止程序。（`main` 函数中的 `return` 语句将控制权返回给操作系统。）

在语句中：

```
        fwrite(&num, sizeof(int), 1, intFile);
```

*   `&num` 指定了要写入数据的起始地址。
*   `sizeof(int)` 指定了每个要写入数据项的大小。
*   `1` 指定了要写入一个数据项。
*   `intFile` 指定了要写入数据的文件。

通常，`fwrite` 将指定数量的数据项写入一个二进制文件。其原型为（将 `size_t` 视为 `int`）：

```
        size_t fwrite(void *buffer, size_t unitSize, size_t numItems, FILE *fp);
```

其中

*   `buffer` 是要写入数据项的起始地址。
*   `unitSize` 是每个数据项的大小。
*   `numItems` 是要写入的数据项数量。
*   `fp` 是文件指针。

`fwrite` 返回实际写入的完整数据项数量；如果发生错误，该值可能小于 `numItems`。我们通常使用 `sizeof` 运算符来指定 `unitSize`。这对于结构体以及确保可移植性特别有用。再举一个例子，如果 `poly` 是一个大小为 20 的 `double` 数组，那么以下语句会将整个数组写入 `fp` 指定的文件：

```
        fwrite(poly, sizeof(double), 20, fp);
```

回想一下，数组名是其第一个元素地址的同义词。

给定声明：

```
        struct child {
           char name[20];
           int age;
           char gender;
           double allowance;
        } sassy;
```

我们可以将整个结构体 `sassy` 写入文件：

```
        fwrite(&sassy, sizeof(struct child), 1, fp);
```

如果 `class` 是一个结构体数组，定义如下：

```
        struct child class[100];
```

那么可以将这 100 个结构体元素写入文件：

```
        fwrite(class, sizeof(struct child), 100, fp);
```

函数 `fread` 的格式与 `fwrite` 相同，用于从二进制文件中读取指定数量的数据项。其原型为：

```
        size_t fread(void *buffer, size_t unitSize, size_t numItems, FILE *fp);
```

其中

*   `buffer` 是存储读取数据项的地址。
*   `unitSize` 是每个数据项的大小。
*   `numItems` 是要读取的数据项数量。
*   `fp` 是文件指针。

`fread` 返回实际读取的完整数据项数量；如果发生错误，或者在读取完 `numItems` 之前到达文件末尾，该值可能小于 `numItems`。可以使用函数 `feof` 或 `ferror` 来区分读取错误和文件结束条件。

程序 P8.4 读取之前创建的整数文件，并将其打印到标准输出。该文件以 `"rb"` 模式打开，这意味着以读取方式打开一个二进制文件。每次读取一个数字时，`fread` 的返回值应为 `1`；如果不是，则要么到达了文件末尾，要么发生了错误。

*程序 P8.4*

```
        #include <stdio.h>
        int main() {
           FILE *intFile;
           int num;



```c
if ((intFile = fopen("num.bin", "rb")) == NULL) {
              printf("Cannot open file\n");
              return -1;
           }

while (fread(&num, sizeof(int), 1, intFile) == 1)
              printf("%d\n", num);

if (feof(intFile)) printf("\nEnd of list\n");
           else printf("\nError reading file\n");

fclose(intFile);
        } //end main
```

8.10  随机访问文件

在常规操作模式下，数据按照存储顺序从文件中读取。当文件被打开时，可以想象有一个虚拟指针位于文件开头。（这不要与之前讨论的数据类型 `FILE *` 混淆。）随着数据项从文件中读取，该指针会按读取的字节数向前移动。换句话说，该指针指示下一次读取（或写入）操作将发生的位置。

通常，该指针由读取或写入操作隐式移动。然而，C 语言提供了将指针显式移动到文件中任意位置的工具。我们将讨论 `rewind` 和 `fseek` 函数。`rewind` 可用于文本文件或二进制文件，而 `fseek` 建议仅用于二进制文件。对于文本文件，字符转换会导致 `fseek` 产生意外结果。

8.10.1 rewind 和 fseek

函数 `rewind` 将指针定位到文件开头。其原型为：

```c
        void rewind(FILE *fp);
```

`rewind` 不返回值。如果文件设置了文件结束或错误条件，调用 `rewind` 会清除该条件。

函数 `fseek` 允许在文件内进行更灵活的移动。其原型为：

```c
        int fseek(FILE *fp, long offset, int origin);
```

它将文件指针移动到距离 `origin` 为 `offset` 字节的位置。如果成功，`fseek` 返回 `零`；否则，返回非零值。

`origin` 必须是以下预定义常量之一（定义在 `stdio.h` 中）：

*   `SEEK_SET`：文件开头
*   `SEEK_CUR`：文件指针的当前位置
*   `SEEK_END`：文件末尾

`offset` 是一个 `long` 整数；如果实际参数不是 `long` 类型，则函数原型会强制将其转换为 `long` 类型。例如，以下代码将文件指针移动到距离文件开头 32 字节的位置，即第 33 个字节的开头：

```c
        fseek(intFile, 32, SEEK_SET);
```

由于 32 是 `int` 类型，在传递给 `fseek` 之前会自动转换为 `long int` 类型。我们也可以使用 `32L`。

`fseek` 最常见的用途之一是以随机顺序检索文件中的记录。下一个示例将对此进行说明。

考虑以下声明：

```c
        struct partRecord {
           char partNum[7];   // 零件编号
           char name[25];     // 零件名称
           int amtInStock;    // 库存数量
           double unitPrice;  // 单价
        };
```

假设我们要创建一个包含多个零件记录的文件。每个零件的数据将从文本文件 `parts.txt` 中读取；存储到一个临时结构体中；然后作为一个整体写入二进制文件。

假设零件编号是一个六字符的字符串（例如，PKL070），零件名称最多 24 个字符长。（声明的额外字符用于存储 `\0`。）为简单起见，我们假设零件名称不包含任何空格。这里显示了一些示例数据：

```
        PKL070 Park-Lens 8 6.50
        BLJ375 Ball-Joint 12 11.95
        FLT015 Oil-Filter 23 7.95
        DKP080 Disc-Pads 16 9.99
        GSF555 Gas-Filter 9 4.50
```

程序 P8.5 读取数据并将其存储到二进制文件 `parts.bin` 中。数据存储的顺序与文本文件中的顺序相同。

该程序通过检查 `fwrite` 的返回值来确认给定的零件记录已成功写入零件文件。在此示例中，如果成功，`fwrite` 应返回 `1`。请注意用于将值读入 `double` 变量的格式说明符 `%lf`（“百分号 ell f”）。

*程序 P8.5*

```c
        #include <stdio.h>

typedef struct partRecord {
           char partNum[7];
           char name[25];
           int amtInStock;
           double unitPrice;
        } PartRecord;

int main() {
           FILE *ftxt, *fbin;
           PartRecord part;

if ((ftxt = fopen("parts.txt", "r")) == NULL) {
              printf("Cannot open parts file\n");
              return -1;
           }

if ((fbin = fopen("parts.bin", "wb")) == NULL) {
              printf("Cannot create file\n");
              return -1;
           }

while (fscanf(ftxt, "%s %s %d %lf", part.partNum, part.name,
                             &part.amtInStock, &part.unitPrice) == 4)
              if (fwrite(&part, sizeof(PartRecord), 1, fbin) != 1) {
                 printf("Error in writing file\n");
                 return -1;
              }

fclose(ftxt);
           fclose(fbin);
        } //end main
```

要理解如何对二进制零件文件使用 `fseek`，可以将记录视为从 1 开始连续编号，并假设每条记录长度为 40 字节。记录从字节 0 开始存储在文件中。

```
        记录 1 占用字节 0 – 39；
        记录 2 占用字节 40 – 79；
        记录 3 占用字节 80 – 119；
```

通常，记录 *n* 从字节编号 (*n* – 1)*40 开始，并占用接下来的 40 个字节。

现在，假设我们要读取记录 *n*；我们必须执行以下操作：

1.  将文件指针定位到第 *n* 条记录的开头。
2.  读取等于一条记录大小的字节数。

这可以通过以下方式完成：

```c
        fseek(fbin, (n - 1)*sizeof(PartRecord), SEEK_SET);
        fread(&part, sizeof(PartRecord), 1, fbin);
```

像往常一样，我们可以检查返回值以确保操作成功完成。程序 P8.6 请求一个记录编号，从文件中读取该记录，并在屏幕上打印记录信息。*它假设提供的记录编号是有效的*，但请记住，健壮的程序必须验证这一点。

*程序 P8.6*

```c
        #include <stdio.h>

typedef struct partRecord {
           char partNum[7];
           char name[25];
           int amtInStock;
           double unitPrice;
        } PartRecord;

int main() {
           FILE *fbin;
           PartRecord part;
           int n;

if ((fbin = fopen("parts.bin", "rb")) == NULL) {
              printf("Cannot open file\n");
              return -1;
           }
           printf("Enter record number: ");
           scanf("%d", &n);
           while (n != 0) {
              fseek(fbin, (n - 1) * sizeof(PartRecord), SEEK_SET);
              fread(&part, sizeof(PartRecord), 1, fbin);

printf("\nPart number: %s\n", part.partNum);
              printf("Part name: %s\n", part.name);
              printf("Amount in stock: %d\n", part.amtInStock);
              printf("Price: $%3.2f\n\n", part.unitPrice);

printf("Enter record number: ");
              scanf("%d", &n);
           }
           fclose(fbin);
        } //end main
```

假设 `parts.bin` 是使用此处显示的示例数据创建的：

```
        PKL070 Park-Lens 8 6.50
        BLJ375 Ball-Joint 12 11.95
        FLT015 Oil-Filter 23 7.95
        DKP080 Disc-Pads 16 9.99
        GSF555 Gas-Filter 9 4.50
```

以下是 P8.6 的示例运行结果。

```
        Enter a record number: 3
        Part number: FLT015
        Part name: Oil-Filter
        Amount in stock: 23
        Price: $7.95

Enter a record number: 1
        Part number: PKL070
        Part name: Park-Lens
        Amount in stock: 8
        Price: $6.50

Enter a record number: 4
        Part number: DKP080
        Part name: Disc-Pads
        Amount in stock: 16
        Price: $9.99

Enter a record number: 0
```

8.11 索引文件



上一节展示了如何根据记录编号检索零件记录。但这并非最自然的检索方式。更常见的情况是，我们希望根据某个*键*（此处为零件编号）来检索记录。更自然的问法是：“我们有多少个 BLJ375？”而不是“记录 2 有多少个？”那么问题就变成了：如何根据零件编号检索记录。

一种方法是使用*索引*。就像书籍索引能让我们快速定位书中的信息一样，文件索引使我们能够快速找到文件中的记录。索引在文件加载时创建，随后当记录被添加或删除时，必须进行更新。在我们的示例中，一个索引条目将由一个零件编号和一个记录编号组成。

我们将使用以下声明来定义索引条目：

```
        struct indexEntry {
           char partNum[7];
           int recNum;
        };
```

将使用此类结构体的数组来保存整个索引。例如，如果我们需要支持最多 100 个条目，可以使用：

```
        struct indexEntry index[100];
```

索引将按零件编号排序。下面演示如何为以下记录创建索引：

```
        PKL070 Park-Lens    8  6.50
        BLJ375 Ball-Joint  12 11.95
        FLT015 Oil-Filter  23  7.95
        DKP080 Disc-Pads   16  9.99
        GSF555 Gas-Filter   9  4.50
```

我们假设记录按所示顺序存储在文件中。当读取并存储第一条记录时，索引将包含以下内容，表示 `PKL070` 的记录是零件文件中的记录编号 1：

```
        PKL070 1
```

读取并存储第二条记录后，由于索引按零件编号排序，索引将变为：

```
        BLJ375 2
        PKL070 1
```

读取并存储第三条记录后，索引将变为：

```
        BLJ375 2
        FLT015 3
        PKL070 1
```

读取并存储第四条记录后，索引将变为：

```
        BLJ375 2
        DKP080 4
        FLT015 3
        PKL070 1
```

读取并存储第五条记录后，索引将变为：

```
        BLJ375 2
        DKP080 4
        FLT015 3
        GSF555 5
        PKL070 1
```

程序 P8.7 演示了如何按上述方式创建索引。

*程序 P8.7*

```
        #include <stdio.h>
        #include <stdlib.h>
        #include <string.h>

#define  PartNumSize  6
        #define  MaxName  24
        #define  MaxRecords  100

typedef struct partRecord {
           char partNum[PartNumSize + 1];
           char name[MaxName + 1];
           int amtInStock;
           double unitPrice;
        } PartRecord;
        typedef struct indexEntry {
           char partNum[PartNumSize + 1];
           int recNum;
        } IndexEntry;

int main() {
           IndexEntry index[MaxRecords + 1];
           void createMaster(char *, IndexEntry[], int);
           void saveIndex(char *, IndexEntry[], int);
           createMaster("parts.bin", index, MaxRecords);
           saveIndex("index.bin", index, MaxRecords + 1);
        } //end main

void createMaster(char *fileName, IndexEntry index[], int maxRecords) {
        // 将记录存储到 'fileName' 中；支持 maxRecords 个索引条目；
        // 将实际使用的索引条目数量设置到 index[0].recNum
           FILE *ftxt, *fbin;
           PartRecord part;
           int searchResult, search(char[], IndexEntry[], int);
           int numRecords = 0;

if ((ftxt = fopen("parts.txt", "r")) == NULL) {
              printf("无法打开零件文件\n"); return;
           }

if ((fbin = fopen("parts.bin", "wb")) == NULL) {
              printf("无法创建文件\n");
              return;
           }

while (fscanf(ftxt, "%s %s %d %lf", part.partNum, part.name,
                                &part.amtInStock, &part.unitPrice) == 4) {
              searchResult = search(part.partNum, index, numRecords);
              if (searchResult > 0)
                 printf("重复零件: %s 已忽略\n", part.partNum);
              else { //这是一个新零件编号
                 if (numRecords == maxRecords) {
                    printf("记录过多：最多允许 %d 条\n", maxRecords);
                    exit(1);
                 }
                 //索引有空间；移动条目以容纳新零件

for (int j = numRecords; j >= -searchResult; j--)
                       index[j + 1] = index[j];
                 strcpy(index[-searchResult].partNum, part.partNum);
                 index[-searchResult].recNum = ++numRecords;
                 if (fwrite(&part, sizeof(PartRecord), 1, fbin) != 1) {
                    printf("写入文件时出错\n"); exit(1);
                 }
                 printf("%s %-11s %2d %5.2f\n", part.partNum, part.name,
                                   part.amtInStock, part.unitPrice);
              }
           }
           index[0].recNum = numRecords;
           fclose(fbin);
        } //end createMaster

int search(char key[], IndexEntry list[], int n) {
        // 在 list[1..n] 中搜索 key。如果找到，返回其位置；否则
        // 返回 key 应插入位置的负值。
           int lo = 1;  int hi = n;
           while (lo <= hi) {               // 只要还有剩余元素需要考虑
              int mid = (lo + hi) / 2;
              int cmp = strcmp(key, list[mid].partNum);
              if (cmp == 0) return mid;     // 搜索成功
              if (cmp < 0) hi = mid - 1;    // key '小于' list[mid].partNum
              else lo = mid + 1;            // key '大于' list[mid].partNum
           }
           return -lo;                      // 未找到 key；应在位置 lo 插入
        } //end search

void saveIndex(char *fileName, IndexEntry index[], int max) {
        // 将索引保存到 fileName 中；max 是索引的大小。
           FILE *indexFile;
           if ((indexFile = fopen(fileName, "wb")) == NULL) {
              printf("无法创建文件 %s。索引未保存\n", fileName);
              exit(1);
           }

fwrite(&max, sizeof(int), 1, indexFile);           // 先保存索引大小
           fwrite(index, sizeof(IndexEntry), max, indexFile); // 保存索引
           fclose(indexFile);
        } //end saveIndex
```

当读取一个零件编号时，我们在索引中查找它。由于索引按零件编号排序，我们使用二分查找进行搜索。如果零件编号存在，说明该零件已存储，因此忽略此记录。如果不存在，则这是一个新零件，只要尚未存储 `MaxRecords` 条记录，就将该记录存储到零件文件 `parts.bin` 中。

程序会维护一个计数器（`numRecords`）来记录已读取的记录数量。然后将零件编号和记录编号插入到 `index` 数组中的适当位置。

当所有记录存储完毕后，索引会被保存到另一个文件 `index.bin` 中。`MaxRecords` 的值是发送到文件的第一个值，随后是 `index[0]` 到 `index[MaxRecords]`。请记住，`index[0].recNum` 包含 `numRecords` 的值。

假设 `parts.txt` 包含以下内容：

```
        PKL070 Park-Lens 8 6.50
        BLJ375 Ball-Joint 12 11.95
        PKL070 Park-Lens 8 6.50
        FLT015 Oil-Filter 23 7.95
        DKP080 Disc-Pads 16 9.99
        GSF555 Gas-Filter 9 4.50
        FLT015 Oil-Filter 23 7.95
```

程序 P8.7 将输出以下内容：



```
        PKL070 Park-Lens    8  6.50
        BLJ375 Ball-Joint  12 11.95
        Duplicate part: PKL070 ignored
        FLT015 Oil-Filter  23  7.95
        DKP080 Disc-Pads   16  9.99
        GSF555 Gas-Filter   9  4.50
        Duplicate part: FLT015 ignored
```

接下来，我们编写一个程序来测试我们的索引，首先从文件中检索索引。然后要求用户逐一输入零件编号。对于每个编号，程序会在索引中搜索该零件编号。如果找到，索引条目将指示零件文件中的记录号。利用该记录号，即可检索到零件记录。如果在索引中未找到该零件编号，则说明该零件没有对应记录。程序如程序 P8.8 所示。

*程序 P8.8*

```
        #include <stdio.h>
        #include <string.h>
        #include <stdlib.h>
        #define PartNumSize  6
        #define MaxName  24
        #define MaxRecords 100
        typedef struct partRecord {
           char partNum[PartNumSize + 1];
           char name[MaxName + 1];
           int amtInStock; double unitPrice;
        } PartRecord;
        typedef struct indexEntry {
           char partNum[PartNumSize + 1];
           int recNum;
        } IndexEntry;

int main() {
           FILE *partFile;
           IndexEntry index[MaxRecords + 1];
           void retrieveIndex(char *, IndexEntry[]);
           void retrieveRecords(IndexEntry[], FILE *);

if ((partFile = fopen("parts.bin", "rb")) == NULL) {
              printf("Cannot open file\n");  return -1;
           }
           retrieveIndex("index.bin", index);
           retrieveRecords(index, partFile);
           fclose(partFile);
        } //end main

void retrieveRecords(IndexEntry index[], FILE *pf) {
           char pnum[PartNumSize * 2]; //to cater for extra characters typed
           PartRecord part;
           int search(char[], IndexEntry[], int);

int numRecords = index[0].recNum;
           printf("\nEnter a part number (E to end): ");
           scanf("%s", pnum);
           while (strcmp(pnum, "E") != 0) {
              int n = search(pnum, index, numRecords);
              if (n < 0) printf("Part not found\n");
              else {
                 fseek(pf, (index[n].recNum - 1)*sizeof(PartRecord), SEEK_SET);
                 fread(&part, sizeof(PartRecord), 1, pf);
                 printf("\nPart number: %s\n", part.partNum);
                 printf("Part name: %s\n", part.name);
                 printf("Amount in stock: %d\n", part.amtInStock);
                 printf("Price: $%3.2f\n", part.unitPrice);
              }
              printf("\nEnter a part number (E to end): ");
              scanf("%s", pnum);
           } //end while
        } //end retrieveRecords

void retrieveIndex(char *fileName, IndexEntry index[]) {
           FILE *indexFile;
           int maxRecords;

if ((indexFile = fopen(fileName, "rb")) == NULL){
              printf("cannot open index file.\n");
              exit(1);
           }
           fread(&maxRecords, sizeof(int), 1,indexFile);
           fread(index, sizeof(IndexEntry), maxRecords, indexFile);
           fclose(indexFile);
        } //end retrieveIndex

int search(char key[], IndexEntry list[], int n) {
        //searches list[1..n] for key. If found, it returns the location; otherwise
        //it returns the negative of the location in which key should be inserted.
           int lo = 1;  int hi = n;
           while (lo <= hi) {               // as long as more elements remain to consider
              int mid = (lo + hi) / 2;
              int cmp = strcmp(key, list[mid].partNum);
              if (cmp == 0) return mid;     // search succeeds
              if (cmp < 0) hi = mid - 1;    // key is 'less than' list[mid].partNum
              else lo = mid + 1;            // key is 'greater than' list[mid].partNum
           }
           return -lo;                      // key not found; insert in location lo
        } //end search
```

以下是程序 P8.8 的一次示例运行：



```
        输入零件编号（输入 E 结束）：DKP080
        零件编号：DKP080
        零件名称：Disc-Pads
        库存数量：16
        价格：$9.99

输入零件编号（输入 E 结束）：GSF555
        零件编号：GSF555
        零件名称：Gas-Filter
        库存数量：9
        价格：$4.50

输入零件编号（输入 E 结束）：PKL060
        未找到该零件

输入零件编号（输入 E 结束）：PKL070
        零件编号：PKL070
        零件名称：Park-Lens
        库存数量：8
        价格：$6.50

输入零件编号（输入 E 结束）：E
```

如果需要，我们可以利用索引按零件编号顺序打印记录。只需按照索引中记录出现的顺序打印即可。例如，使用我们的示例数据，可以得到以下索引：

```
        BLJ375 2
        DKP080 4
        FLT015 3
        GSF555 5
        PKL070 1
```

如果我们先打印记录 2，接着打印记录 4，再打印记录 3，然后打印记录 5，最后打印记录 1，就能按零件编号升序打印所有记录。这可以通过以下代码实现：

```
   for (int n = 1; n <= numRecords; n++) {
      fseek(partFile, (index[n].recNum - 1)*sizeof(PartRecord), SEEK_SET);
      fread(&part, sizeof(PartRecord), 1, partFile);
      printf("%s %-11s %2d %5.2f\n", part.partNum, part.name, part.amtInStock, part.unitPrice);
   }
```

8.12 更新随机访问文件

文件中的信息通常不是一成不变的。它需要不时地进行更新。对于我们的零件文件，我们可能需要更新它以反映销售后的新库存数量，或反映价格的变化。我们可能决定增加新零件的库存，因此必须向文件中添加记录；也可能停止销售某些商品，因此需要从文件中删除这些记录。

添加新记录的方式与最初加载文件的方式类似。我们可以通过在索引中将其标记为已删除，或直接从索引中移除，来逻辑上删除一条记录。稍后，在文件重组时，该记录可以被物理删除（即在新文件中不再存在）。但是，我们如何*更改*现有记录中的信息呢？为此，我们必须执行以下步骤：

1.  在文件中定位该记录。
2.  将其读入内存。
3.  更改所需字段。
4.  将更新后的记录写回文件中的*相同位置*。

这要求我们的文件以读写模式打开。假设文件已存在，则必须以模式 `"rb+"` 打开。下面我们解释如何更新零件编号存储在 `key` 中的记录。

首先，我们在索引中搜索 `key`。如果未找到，则说明该零件不存在记录。假设它在位置 `k` 处被找到。那么 `index[k].recNum` 给出了它在零件文件中的记录号（例如 `n`）。然后我们按以下步骤进行（为清晰起见，省略了错误检查）：

```
        fseek(partFile, (n - 1) * sizeof(PartRecord), SEEK_SET);
        fread(&part, sizeof(PartRecord), 1, partFile);
```

现在，该记录已位于内存中的结构体变量 `part` 中。假设我们需要从库存数量中减去 `amtSold`。可以通过以下代码实现：

```
        if (amtSold > part.amtInStock)
           printf("不能销售超过库存的数量：已忽略\n");
        else part.amtInStock -= amtSold;
```

其他字段（零件编号除外，因为它用于标识记录）也可以类似地更新。当所有更改完成后，更新后的记录位于内存中的 `part` 中。现在必须将其写回文件中的相同位置。这可以通过以下代码完成：

```
        fseek(partFile, (n - 1) * sizeof(PartRecord), SEEK_SET);
        fwrite(&part, sizeof(PartRecord), 1, partFile);
```

注意，我们必须再次调用 `fseek`，因为在之前的 `fread` 之后，文件指针定位到了*下一条*记录的开头。我们必须将其重新定位到刚刚读取的记录的开头。最终效果是更新后的记录覆盖了旧记录。

程序 P8.9 更新了零件文件中记录的 `amtInStock` 字段。程序要求用户输入零件编号和销售数量。程序使用二分查找在索引中搜索零件编号。如果找到，则从文件中检索该记录，在内存中更新，然后写回文件。此过程重复进行，直到用户输入一个虚拟零件编号 `"E"`。

*程序 P8.9*

```
        #include <stdio.h>
        #include <string.h>
        #include <stdlib.h>

#define PartNumSize  6
        #define MaxName  24
        #define MaxRecords 100

typedef struct partRecord {
           char partNum[PartNumSize + 1];
           char name[MaxName + 1];
           int amtInStock;
           double unitPrice;
        } PartRecord;

typedef struct indexEntry {
           char partNum[PartNumSize + 1];
           int recNum;
        } IndexEntry;

int main() {
           FILE *partFile;
           IndexEntry index[MaxRecords + 1];
           void retrieveIndex(char *, IndexEntry[]);
           void updateRecord(int, FILE *);
           int search(char[], IndexEntry[], int);
           char pnum[PartNumSize + 1];

if ((partFile = fopen("parts.bin", "rb+")) == NULL) {
              printf("无法打开文件\n");
              return -1;
           }
           retrieveIndex("index.bin", index);
           int numRecords = index[0].recNum;

printf("\n 输入零件编号（输入 E 结束）：");
           scanf("%s", pnum);
           while (strcmp(pnum, "E") != 0) {
              int n = search(pnum, index, numRecords);
              if (n < 0) printf("未找到该零件\n");
              else updateRecord(index[n].recNum, partFile);
              printf("\n 输入零件编号（输入 E 结束）：");
              scanf("%s", pnum);
           } // 结束 while 循环
           fclose(partFile);
        } //结束 main 函数

void updateRecord(int n, FILE *pf) {
        //更新文件 pf 中的第 n 条记录
           PartRecord part;
           int amtSold;

fseek(pf, (n - 1) * sizeof(PartRecord), SEEK_SET);
           fread(&part, sizeof(PartRecord), 1, pf);
           printf("输入销售数量：");
           scanf("%d", &amtSold);
           if (amtSold > part.amtInStock)
              printf("库存只有 %d：无法销售更多，已忽略\n", part.amtInStock);
           else {
              part.amtInStock -= amtSold;
              printf("剩余数量：%d\n", part.amtInStock);
              fseek(pf, (n - 1) * sizeof(PartRecord), SEEK_SET);
              fwrite(&part, sizeof(PartRecord), 1, pf);
              printf("%s %-11s %2d %5.2f\n", part.partNum, part.name, part.amtInStock, part.unitPrice);
           } //结束 if 语句
        } //结束 updateRecord 函数

void retrieveIndex(char *fileName, IndexEntry index[]) {
           FILE *indexFile;
           int maxRecords;

if ((indexFile = fopen(fileName, "rb")) == NULL){
              printf("无法打开索引文件。\n");
              exit(1);
           }
           fread(&maxRecords, sizeof(int), 1,indexFile);
           fread(index, sizeof(IndexEntry), maxRecords, indexFile);
           fclose(indexFile);
        } //结束 retrieveIndex 函数

int search(char key[], IndexEntry list[], int n) {
        //在 list[1..n] 中搜索 key。如果找到，返回其位置；否则
        //返回 key 应插入位置的负值。
           int lo = 1;  int hi = n;
           while (lo <= hi) {               // 只要还有更多元素需要考虑
              int mid = (lo + hi) / 2;
              int cmp = strcmp(key, list[mid].partNum);
              if (cmp == 0) return mid;     // 搜索成功
              if (cmp < 0) hi = mid - 1;    // key '小于' list[mid].partNum
              else lo = mid + 1;            // key '大于' list[mid].partNum
           }
           return -lo;                      // 未找到 key；应插入到位置 lo
        } //结束 search 函数
```

以下是程序 P8.9 的一次示例运行：



```
        输入零件编号（输入 E 结束）：BLJ375
        输入销售数量：2
        剩余数量：10
        BLJ375 球头关节  10 11.95

输入零件编号（输入 E 结束）：BLJ375
        输入销售数量：11
        库存仅剩 10：无法销售更多，已忽略

输入零件编号（输入 E 结束）：DKP080
        输入销售数量：4
        剩余数量：12
        DKP080 刹车片    12  9.99

输入零件编号（输入 E 结束）：GSF55
        未找到该零件

输入零件编号（输入 E 结束）：GSF555
        输入销售数量：1
        剩余数量：8
        GSF555 气体过滤器  8  4.50

输入零件编号（输入 E 结束）：E
```

练习 8

1.  以 `"r+"` 模式打开的文件与以 `"w+"` 模式打开的文件有何区别？
2.  编写一个程序，判断两个二进制文件是否完全相同。如果不同，则打印出它们第一个不同字节的编号。
3.  编写一个程序，读取一个整数（二进制）文件，对整数进行排序，然后将排序后的整数写回同一文件。假设所有数字均可存储在一个数组中。
4.  重复练习 3，但假设内存（数组）中一次只能存储 20 个数字。提示：你至少需要使用两个额外的文件作为临时输出。
5.  编写一个程序，读取两个已排序的整数文件，并将它们的值合并到第三个已排序的文件中。
6.  编写一个程序，读取一个文本文件，并生成另一个文本文件，其中所有行的长度都小于某个给定值。确保在合理的位置换行；例如，避免拆分单词或在行首放置孤立的标点符号。
7.  为文件创建索引的目的是什么？

以下是一些来自员工文件的记录。字段分别为：员工编号（主键）、姓名、职位、电话号码、月薪以及应扣除的税款。

```
    STF425, Julie Johnson, 秘书, 623-3321, 2500, 600
    COM319, Ian McLean, 程序员, 676-1319, 3200, 800
    SYS777, Jean Kendall, 系统分析师, 671-2025, 4200, 1100
    JNR591, Lincoln Kadoo, 操作员, 657-0266, 2800, 700
    MSN815, Camille Kelly, 文员助理, 652-5345, 2100, 500
    STF273, Anella Bayne, 数据录入经理, 632-5324, 3500, 850
    SYS925, Riaz Ali, 高级程序员, 636-8679, 4800, 1300
    ```

*   a.   给定记录编号，如何检索一条记录？
    *   b.   给定记录的主键，如何检索一条记录？
    *   c.   在加载文件时，创建一个索引，其中键按给定顺序排列。如何在此索引中搜索给定的键？
    *   d.   在加载文件时，创建一个索引，其中键已排序。给定一个键，如何检索对应的记录？

讨论当向文件中添加或删除记录时，索引需要做出哪些更改。

8.  针对本章讨论的“零件文件”应用程序，编写用于 (i) 添加新记录和 (ii) 删除记录的函数。

¹ 例如，它们将输出发送到内存中的临时缓冲区，只有当缓冲区满时才会将数据发送到文件。如果不关闭文件，某些输出可能会留在缓冲区中，永远不会被发送到文件。

