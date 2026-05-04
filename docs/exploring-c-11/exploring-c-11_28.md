# 28. 项目 1：身体质量指数

摘要

项目时间到！身体质量指数（BMI）是一些医疗保健专业人员用来判断一个人是否超重以及超重程度的测量指标。计算 BMI 需要知道一个人的体重（千克）和身高（米）。BMI 的计算公式为体重/身高²，结果是一个无量纲数值。

项目时间到！身体质量指数（BMI）是一些医疗保健专业人员用来判断一个人是否超重以及超重程度的测量指标。计算 BMI 需要知道一个人的体重（千克）和身高（米）。BMI 的计算公式为体重/身高²，结果是一个无量纲数值。

你的任务是编写一个程序，用于读取记录、打印记录并计算一些统计数据。程序应首先询问一个阈值 BMI。只有 BMI 大于或等于该阈值的记录才会被打印。每条记录需包含一个人的姓名（可能包含空格）、体重（千克）、身高（厘米，而非米）以及性别（`'M'`或`'F'`）。允许用户以大写或小写形式输入性别。要求用户以厘米为单位输入身高，以便你可以使用整数计算 BMI。你需要调整公式以适配厘米而非米。

在读取每条记录后立即打印该人的 BMI。收集完所有人的信息后，根据数据打印两个表格——一个用于男性，一个用于女性。在 BMI 评级后使用星号标记那些数值达到或超过阈值的记录。在每个表格之后，打印平均 BMI 和中位数 BMI。（中位数是指一半 BMI 值小于该值、一半大于该值的数值。如果用户输入了偶数条记录，则取中间两个值的平均值。）将单个 BMI 值计算为整数。将平均 BMI 和中位数 BMI 计算为浮点数，并打印保留一位小数的平均值。

清单 28-1 展示了一个示例用户会话。用户输入以粗体显示。

清单 28-1. BMI 程序的示例用户会话

`$ bmi`

`Enter threshold BMI:` `25`

`Enter name, height (in cm), and weight (in kg) for each person:`

`Name 1:` `Ray Lischner`

`Height (cm):` `180`

`Weight (kg):` `90`

`Sex (m or f):` `m`

`BMI = 27`

`Name 2:` `A. Nony Mouse`

`Height (cm):` `120`

`Weight (kg):` `42`

`Sex (m or f):` `F`

`BMI = 29`

`Name 3:` `Mick E. Mouse`

`Height (cm):` `30`

`Weight (kg):` `2`

`Sex (m or f):` `M`

`BMI = 22`

`Name 4:` `A. Nony Lischner`

`Height (cm):` `150`

`Weight (kg):` `55`

`Sex (m or f):` `m`

`BMI = 24`

`Name 5:` `No One`

`Height (cm):` `250`

`Weight (kg):` `130`

`Sex (m or f):` `f`

`BMI = 20`

`Name 6: ^Z`

`Male data`

`Ht(cm) Wt(kg) Sex  BMI  Name`

   `180     90  M    27* Ray Lischner`

    `30      2  M    22  Mick E. Mouse`

   `150     55  M    24  A. Nony Lischner`

`Mean BMI = 24.3`

`Median BMI = 24`

`Female data`

`Ht(cm) Wt(kg) Sex  BMI  Name`

   `120     42  F    29* A. Nony Mouse`

   `250    130  F    20  No One`

`Mean BMI = 24.5`

`Median BMI = 24.5`

## 提示

以下是一些提示，供你参考。

*   将数据分别存储在独立的向量中，例如 `heights`、`weights`、`sexes`、`names`、`bmis`。
*   对所有输入和输出使用本地语言环境。
*   将程序划分为多个函数，例如用 `compute_bmi` 函数根据体重和身高计算 BMI。
*   你可以仅使用目前学过的技术来编写此程序，但如果你了解其他技术，也可以自由使用。接下来的探索系列将介绍一些语言特性，这些特性将极大地简化此类程序的编写。
*   我提供的完整解决方案源代码随本书的其他文件一同提供，但请在你自行编写完程序之后再查看。

