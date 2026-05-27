![](img/cover.jpeg)

![图片 1](img/index-1_1.png)

[www.it-ebooks.info](http://www.it-ebooks.info/)

# 专家级 C++/CLI：面向 Visual C++ 程序员的 .NET 开发

马库斯·希格

[www.it-ebooks.info](http://www.it-ebooks.info/)

**《专家级 C++/CLI：面向 Visual C++ 程序员的 .NET 开发》** 版权所有 © 2007 马库斯·希格

保留所有权利。未经版权所有者及出版人事先书面许可，不得以任何形式或任何方式（电子或机械，包括影印、录制，或通过任何信息存储或检索系统）复制或传播本作品的任何部分。

ISBN-13: 978-1-59059-756-9
ISBN-10: 1-59059-756-7

在美国印刷并装订 9 8 7 6 5 4 3 2 1

本书中可能出现商标名称。我们不在每次出现商标名称时都使用商标符号，而是仅以编辑方式使用这些名称，以维护商标所有者的利益，且无意侵犯商标权。

首席编辑：詹姆斯·赫德尔斯顿
技术审校：斯坦利·李普曼
编辑委员会：史蒂夫·安格林、尤安·白金汉、加里·康奈尔、杰森·吉尔摩、乔纳森·根尼克、乔纳森·哈塞尔、詹姆斯·赫德尔斯顿、克里斯·米尔斯、马修·穆迪、杰夫·佩珀、保罗·萨克斯纳斯、多米尼克·谢克沙夫特、吉姆·萨姆瑟、马特·韦德
项目经理：伊丽莎白·西摩
文案编辑经理：妮可·弗洛雷斯
文案编辑：达蒙·拉尔森
助理制作总监：卡里·布鲁克斯-科波尼
制作编辑：洛里·布林
排版员：吉娜·雷克斯罗德
校对员：帕特里克·文森特
索引编制员：布伦达·米勒
插画师：艾普丽尔·米尔恩
封面设计师：库尔特·克拉梅斯
制造总监：汤姆·德博尔斯基

本书通过 Springer-Verlag New York, Inc. 向全球图书贸易发行，地址：233 Spring Street, 6th Floor, New York, NY 10013。电话：1-800-SPRINGER，传真：201-348-4505，电子邮件：`orders-ny@springer-sbm.com`，或访问 <http://www.springeronline.com>。

如需了解翻译信息，请直接联系 Apress，地址：2560 Ninth Street, Suite 219, Berkeley, CA 94710。电话：510-549-5930，传真：510-549-5939，电子邮件：`info@apress.com`，或访问 <http://www.apress.com>。

本书中的信息按“原样”提供，不提供任何担保。尽管在编写本作品时已采取一切预防措施，但作者和 Apress 均不对因本作品所含信息直接或间接造成的任何损失或损害向任何个人或实体承担任何责任。

本书的源代码可在 `http://www.apress.com` 的“源代码/下载”部分获取。

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 内容概览

# 关于作者

演讲

演讲目录
*   模型准备
*   预训练
*   指令微调
*   最终部署

演讲内容

关于作者
*   张尧，小米大模型团队负责人
*   2019年加入小米，负责自然语言处理，推荐算法，信息流算法等
*   在加入小米之前，任职于腾讯高级工程师，负责搜索广告算法
*   毕业于清华大学计算机科学与技术系

模型准备

硬件选型
*   GPU 与 TPU 对比
*   NVIDIA A100 vs TPU v4
*   A100: 80GB HBM2e, 312 TFLOPS (BF16)
*   TPU v4: 32GB HBM2, 275 TFLOPS (BF16)
*   互联
*   A100: NVLink 600 GB/s
*   TPU v4: ICI 4.8 TB/s (bisection bandwidth)
*   大模型训练常用组合：8 x A100 或 16 x TPU v4
*   为什么不用消费级 GPU？
*   显存不足 (例如 RTX 3090: 24GB)
*   算力不足 (例如 RTX 3090: 35.6 TFLOPS)
*   互联带宽不足 (PCIe Gen4 x16: 32 GB/s)

数据准备
*   数据清洗
*   去重
*   去除低质量内容
*   去除有害内容
*   分词
*   使用 SentencePiece 或 BPE
*   构建词表
*   词表大小：32k ~ 128k
*   示例：GPT-2 (50,257), LLaMA (32,000)
*   数据格式
*   纯文本、JSON、TFRecord
*   示例：`{"text": "大语言模型很强大"}`

预训练

训练目标
*   自回归语言建模 (Causal Language Modeling)
*   输入：`[x_1, x_2, ..., x_t]`
*   目标：最大化 `P(x_{t+1} | x_1, ..., x_t)`
*   损失函数：交叉熵损失

优化器
*   AdamW
*   参数：`lr=1e-4, beta1=0.9, beta2=0.999, weight_decay=0.01`
*   学习率调度
*   Warm-up：前 1-2% 的步数
*   余弦退火：从 `lr_max` 衰减到 `lr_min`
*   梯度累积
*   用于模拟大 batch size
*   示例：`micro_batch_size=1, accumulation_steps=16` 等效于 `batch_size=16`

训练流程
*   数据并行 (Data Parallelism)
*   模型并行 (Model Parallelism)
*   张量并行 (Tensor Parallelism)
*   流水线并行 (Pipeline Parallelism)
*   混合精度训练 (Mixed Precision Training)
*   使用 BF16 或 FP16
*   节省显存，加速计算
*   梯度检查点 (Gradient Checkpointing)
*   用计算换显存

指令微调

数据构建
*   格式：`(instruction, input, output)`
*   示例：
*   instruction: "请总结以下文本。"
*   input: "大语言模型正在改变世界。"
*   output: "文本主要讨论了大语言模型的变革性影响。"
*   数据来源
*   人工标注
*   自蒸馏：用大模型生成小模型的训练数据
*   开源数据集：Alpaca, Dolly 等

训练技巧
*   参数高效微调 (Parameter-Efficient Fine-Tuning)
*   LoRA (Low-Rank Adaptation)
*   QLoRA (Quantized LoRA)
*   全参数微调 (Full Fine-Tuning)
*   通常需要更多计算资源
*   对话模板
*   使用特殊标记，例如 `<s>`, `</s>`, `[INST]`, `[/INST]`

最终部署

优化技术
*   量化 (Quantization)
*   INT8 量化
*   INT4 量化 (例如 GPTQ, AWQ)
*   KV 缓存 (KV Cache)
*   加速自回归推理
*   推测解码 (Speculative Decoding)
*   使用小草稿模型生成候选，大模型验证

服务框架
*   Hugging Face TGI (Text Generation Inference)
*   vLLM
*   DeepSpeed-Inference
*   示例启动命令 (使用 vLLM)
```bash
python -m vllm.entrypoints.openai.api_server \
    --model meta-llama/Llama-2-7b-chat-hf \
    --tensor-parallel-size 2
```

评估与监控
*   基准测试 (Benchmarks)
*   MMLU, GSM8K, HumanEval
*   人工评估
*   在线 A/B 测试
*   监控指标
*   延迟 (Latency)
*   吞吐量 (Throughput)
*   每秒迭代次数 (Iterations Per Second)

Q&A

感谢聆听！

# 托管与非托管转换

Java程序设计

基本规则
1.  程序以`main`方法为入口开始执行，如`public static void main(String[] args)`。
2.  代码区分大小写，例如`int`与`Int`是不同的。
3.  语句以分号`;`结尾。
4.  代码块用花括号`{}`包裹。

标识符命名规则
标识符用于给变量、方法、类等命名。规则如下：
- 必须以字母、下划线`_`或美元符号`$`开头。
- 后续字符可以是字母、数字、下划线或美元符号。
- 不能使用关键字作为标识符。
- 见名知意，例如`studentName`。

关键字
关键字是Java语言保留的具有特殊含义的单词。常见的包括：
- 用于定义数据类型：`byte`, `short`, `int`, `long`, `float`, `double`, `boolean`, `char`。
- 用于定义流程控制：`if`, `else`, `for`, `while`, `switch`, `case`, `break`, `continue`, `return`。
- 用于定义访问权限：`public`, `protected`, `private`。
- 其他：`class`, `interface`, `extends`, `implements`, `new`, `this`, `super`, `void`, `static`, `final`。

注释
注释用于解释代码，不会被执行。
- 单行注释：`// 这是一个单行注释`
- 多行注释：`/* 这是一个多行注释 */`
- 文档注释：`/** 用于生成API文档 */`

常量与变量
常量
常量指其值在程序运行期间不可改变的量。使用`final`关键字声明。
```java
final double PI = 3.14159;
```

变量
变量是存储数据值的容器。
声明语法：`数据类型 变量名;`
初始化：`数据类型 变量名 = 初始值;`
```java
int age;
age = 25;
String name = "Alice";
```

基本数据类型
| 类型 | 大小 | 示例 |
| :--- | :--- | :--- |
| `byte` | 1字节 | `byte b = 100;` |
| `short` | 2字节 | `short s = 10000;` |
| `int` | 4字节 | `int i = 123456;` |
| `long` | 8字节 | `long l = 9876543210L;` |
| `float` | 4字节 | `float f = 3.14F;` |
| `double` | 8字节 | `double d = 3.1415926535;` |
| `boolean` | 1位 | `boolean flag = true;` |
| `char` | 2字节 | `char c = 'A';` |

运算符和表达式
算术运算符
用于基本数学运算。
- 加法：`+`
- 减法：`-`
- 乘法：`*`
- 除法：`/` (整数除法会截断小数部分)
- 取模：`%` (求余数)

示例：
```java
int a = 10;
int b = 3;
int sum = a + b;      // sum = 13
int diff = a - b;     // diff = 7
int product = a * b;  // product = 30
int quotient = a / b; // quotient = 3 (不是3.333)
int remainder = a % b;// remainder = 1
```

关系运算符
用于比较两个值，结果为`boolean`类型。
- 等于：`==`
- 不等于：`!=`
- 大于：`>`
- 小于：`<`
- 大于等于：`>=`
- 小于等于：`<=`

示例：
```java
int x = 5;
int y = 10;
boolean result = (x < y); // result 为 true
```

逻辑运算符
用于组合多个`boolean`表达式。
- 逻辑与：`&&` (两边都为真则为真)
- 逻辑或：`||` (一边为真则为真)
- 逻辑非：`!` (取反)

示例：
```java
boolean p = true;
boolean q = false;
boolean r1 = p && q; // false
boolean r2 = p || q; // true
boolean r3 = !p;     // false
```

赋值运算符
用于给变量赋值。
- 基本赋值：`=`
- 复合赋值：`+=`, `-=`, `*=`, `/=`, `%=`

示例：
```java
int num = 10;
num += 5; // 等价于 num = num + 5; 结果为 15
num -= 3; // 等价于 num = num - 3; 结果为 12
```

表达式
表达式是由变量、常量、运算符和方法调用组成的符合语法规则的序列。
```java
int result = (a + b) * c / d;
boolean isValid = (age >= 18) && (status.equals("active"));
```

条件语句
用于根据不同条件执行不同代码块。
`if-else`语句：
```java
if (score >= 90) {
    System.out.println("优秀");
} else if (score >= 60) {
    System.out.println("及格");
} else {
    System.out.println("不及格");
}
```

`switch`语句：
```java
switch (dayOfWeek) {
    case 1:
        System.out.println("星期一");
        break;
    case 2:
        System.out.println("星期二");
        break;
    // ... 其他case
    default:
        System.out.println("其他");
}
```

循环语句
用于重复执行代码块。
`for`循环：
```java
for (int i = 0; i < 10; i++) {
    System.out.println(i);
}
```

`while`循环：
```java
int count = 0;
while (count < 5) {
    System.out.println(count);
    count++;
}
```

`do-while`循环：
```java
int count = 0;
do {
    System.out.println(count);
    count++;
} while (count < 5);
```

数组
用于存储相同类型元素的集合。
声明与初始化：
```java
int[] numbers = new int[5]; // 声明并创建一个长度为5的int数组
numbers[0] = 10; // 赋值

String[] names = {"Alice", "Bob", "Charlie"}; // 声明并初始化
```

遍历数组：
```java
// 使用for循环
for (int i = 0; i < names.length; i++) {
    System.out.println(names[i]);
}

// 使用增强for循环
for (String name : names) {
    System.out.println(name);
}
```

## 第 6 章

### 类型可见性
### 友元程序集
### 值类型定义
### 托管枚举
### 类型成员可见性
### 可见性与命名约定
### 方法
### 不支持默认参数
### 不支持 const 方法
### 字段
### 告别 const
### 类型初始化
### 继承
### 继承与版本控制
### 虚函数
### 重写接口成员
### 接口不可变
### Has-A 关系
### 组件
### 处理组件的事件
### 定义自定义组件类
### 定义自定义事件
### 事件处理委托
### 非平凡事件
### 总结
### 特殊成员函数与

# 第1章 初识Vue

## 1.1 Vue概述

### 1.1.1 什么是Vue.js

### 1.1.2 Vue.js与其他前端框架的区别

## 1.2 Vue.js的核心思想

## 1.3 Vue.js的开发环境搭建

## 1.4 第一个Vue.js应用程序

## 1.5 本章小结

---

# 第2章 Vue.js基础

## 2.1 Vue实例

### 2.1.1 创建Vue实例

### 2.1.2 Vue实例的生命周期

### 2.1.3 数据与方法

### 2.1.4 计算属性

### 2.1.5 侦听器

## 2.2 模板语法

### 2.2.1 文本插值

### 2.2.2 原始HTML

### 2.2.3 属性绑定

### 2.2.4 指令

## 2.3 列表渲染

## 2.4 事件处理

## 2.5 表单输入绑定

## 2.6 组件基础

## 2.7 本章小结

---

# 第3章 Vue.js进阶

## 3.1 组件通信

### 3.1.1 父子组件通信

### 3.1.2 跨级组件通信

### 3.1.3 非父子组件通信

## 3.2 插槽

## 3.3 动态组件

## 3.4 异步组件

## 3.5 边界情况

## 3.6 组件样式作用域

## 3.7 本章小结

---

# 第4章 Vue Router路由管理

## 4.1 路由基础

### 4.1.1 什么是前端路由

### 4.1.2 Vue Router简介

### 4.1.3 安装与配置

### 4.1.4 动态路由匹配

### 4.1.5 嵌套路由

## 4.2 导航守卫

## 4.3 路由懒加载

## 4.4 路由信息获取

## 4.5 本章小结

---

# 第5章 状态管理Vuex

## 5.1 Vuex基础

### 5.1.1 什么是Vuex

### 5.1.2 安装与配置

### 5.1.3 State

### 5.1.4 Getters

### 5.1.5 Mutations

### 5.1.6 Actions

### 5.1.7 Modules

## 5.2 Vuex的辅助函数

## 5.3 表单处理

## 5.4 严格模式

## 5.5 本章小结

---

# 第6章 Vue.js动画与过渡

## 6.1 过渡与动画基础

## 6.2 Vue的Transition组件

## 6.3 CSS过渡

## 6.4 CSS动画

## 6.5 JavaScript钩子

## 6.6 多元素/组件过渡

## 6.7 列表过渡

## 6.8 本章小结

---

# 第7章 实战项目：任务管理系统

## 7.1 项目需求分析

## 7.2 技术选型

## 7.3 项目初始化

## 7.4 组件开发

### 7.4.1 任务列表组件

### 7.4.2 任务编辑组件

### 7.4.3 任务统计组件

## 7.5 状态管理集成

## 7.6 路由配置

## 7.7 样式与布局

## 7.8 本章小结

---

# 第8章 Vue.js性能优化

## 8.1 代码分割与懒加载

## 8.2 响应式数据优化

## 8.3 组件渲染优化

## 8.4 网络请求优化

## 8.5 缓存策略

## 8.6 本章小结

---

# 第9章 Vue.js测试

## 9.1 测试基础

## 9.2 单元测试

## 9.3 组件测试

## 9.4 端到端测试

## 9.5 测试覆盖率

## 9.6 本章小结

---

# 第10章 部署与发布

## 10.1 构建与打包

## 10.2 环境变量配置

## 10.3 持续集成/持续部署

## 10.4 监控与日志

## 10.5 本章小结

---

# 附录A 常用API速查表

## A.1 全局API

## A.2 选项API

## A.3 实例属性与方法

## A.4 内置指令

## A.5 内置组件

---

# 附录B Vue.js生态工具

## B.1 Vue CLI

## B.2 Vue Devtools

## B.3 Vite

## B.4 ESLint与Prettier

## B.5 TypeScript集成

---

# 附录C 常见问题解答

## C.1 安装与配置问题

## C.2 响应式数据问题

## C.3 组件通信问题

## C.4 路由问题

## C.5 状态管理问题

---

# 术语表

## V

## P

## N

## C

## M

## O

## D

## E

## A

## I

## S

## R

## U

## L

## W

## F

## B

## G

## T

## H

## J

## K

## Q

## X

## Y

## Z

# 第 6 章 auto_handle

## auto_handle . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 135

### auto_handle 与清理 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 137

## 复制构造函数与赋值运算符 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 140

## 小结 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 141

# 第 7 章 使用 C++/CLI 通过托管代码扩展 Visual C++ 项目 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 143

## 前期考虑 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 143

### 应选择哪种编译模型？ . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 145

### 对其他 DLL 的加载时依赖 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 146

### 为何要使用 `/clr:pure`？ . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 148

### 编译模型与 .NET 安全性 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 151

## 使用 C++/CLI 互操作性调整程序集的安全策略 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 154

### 与其他编译器开关的兼容性 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 154

### 托管编译与 C/C++ 运行时库 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 155

### 托管编译与异常处理 (`/EHa`) . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 155

### 与 C++/CLI 不兼容的功能 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 155

### 回顾编译模型 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 156

## 分步指南 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 157

### 第 1 步：在项目级别修改设置 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 158

### 第 2 步：创建第二个预编译头 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 159

### 第 3 步：构建与测试 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 160

### 第 4 步：添加使用 `/clr` 编译的额外源文件 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 161

### 第 5 步：仅在必要时使用 `/clr` 编译现有文件 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 162

### 跨托管-非托管边界处理异常 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 162

### 将 SEH 异常映射到 .NET 异常 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 164

### 捕获 C++ 异常 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 166

### 在本机代码中捕获托管异常 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 167

## 混合编译的一般提示 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 168

### 避免使用 `#pragma (un)managed` . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 168

### 自动选择编译模型：避免警告 4793！ . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 169

### 编译模型的预定义宏 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 169

### 编译模型与模板 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 170

# 目录

**ix**

## 第 8 章 混合托管类型系统与本机类型系统
173

### 在托管代码中使用本机类型
174

### 在托管代码中使用 C 结构体
177

### 在托管代码中使用 C++ 类
180

#### 字符串字面量
182

### 将托管内存传递给本机函数
183

#### 在托管字符串与本机字符串之间转换
186

### 定义数据成员时混合类型系统
188

#### 在 C++ 类中引用托管对象
190

### `gcroot` 和 `auto_gcroot` 的其他用途
192

小结
171

[www.it-ebooks.info](http://www.it-ebooks.info/)

# 关于 `gcroot` 和 `auto_gcroot` 的通用提示

`gcroot` 和 `auto_gcroot` 是用于管理 .NET 托管对象引用的 RAII 封装器。它们确保在 C++ 作用域内持有的托管引用不会被垃圾回收器意外回收，从而保证了混合模式编程中内存的安全。

`gcroot<T>` 是一个模板类，其中 `T` 是指向 .NET 对象的指针类型（例如 `System::String^`）。它通常用于成员变量，以在非托管类中长期持有对托管对象的引用。

`auto_gcroot<T>` 是 `gcroot<T>` 的一个变体，主要用于局部变量。它提供了 `operator->` 和 `operator*`，使得访问其管理的托管对象更加直观。

当 `gcroot` 或 `auto_gcroot` 离开作用域时，它们的析构函数会自动将持有的 .NET 对象引用置为 `nullptr`，从而允许垃圾回收器在适当的时候回收该对象。

以下是一些使用这些类型的典型场景和注意事项：

*   **成员变量**：在 C++ 类中存储从 .NET 方法接收的 `String` 或其他托管对象引用时，应使用 `gcroot` 成员。
    ```cpp
    ref class ManagedWrapper {
    private:
        gcroot<System::String^> m_cachedName;
    public:
        void UpdateName(System::String^ newName) {
            m_cachedName = newName;
        }
    };
    ```

*   **局部变量**：在 C++ 函数中临时持有托管对象时，使用 `auto_gcroot` 更为便捷。
    ```cpp
    void ProcessString(System::String^ input) {
        auto_gcroot<System::String^> temp(input);
        // 使用 temp-> 访问字符串方法
        int length = temp->Length;
    }
    ```

*   **性能考量**：`gcroot` 的构造和析构会涉及对垃圾回收器的调用（通过 `GCHandle`）。在性能关键的紧密循环中，频繁创建和销毁大量 `gcroot`/`auto_gcroot` 对象可能带来开销。可以考虑将引用移出循环。

*   **线程安全**：`gcroot` 本身不是线程安全的。如果多个线程需要访问同一个 `gcroot` 实例，必须使用外部同步机制。

*   **移动语义**：自 C++/CLI 11 起，`auto_gcroot` 支持移动语义，允许高效地转移所有权。
    ```cpp
    auto_gcroot<System::String^> CreateString() {
        auto_gcroot<System::String^> result("Hello");
        return result; // 高效移动，而非复制
    }
    ```

*   **与原始指针的区别**：不要将 `gcroot<T>` 隐式转换为其管理的原始指针 `T`。如果需要传递原始指针给其他 API，必须显式地解引用（例如 `*m_cachedName`）。

正确使用 `gcroot` 和 `auto_gcroot` 是编写健壮、高效的 C++/CLI 代码的关键，它们桥接了非托管 C++ 生态与 .NET 托管运行时之间的内存管理差异。

# String

`String` 对象用于表示和操作一系列字符。

`String` 对象是不可变的。这意味着 `String` 一旦被创建，其内容就不能被改变。每次对 `String` 的修改操作（如连接、替换）都会生成一个新的 `String` 对象。

## String literal

字符串字面量直接在代码中用双引号括起来定义。

`String s1 = "xyz";`

字符串字面量会被存储在字符串池中。如果字符串池中已经存在相同内容的字面量，则直接返回该引用，而不会创建新对象。因此，以下代码中的 `s1` 和 `s2` 引用同一个对象：

```java
String s1 = "xyz";
String s2 = "xyz";
```

## new String()

使用 `new` 关键字显式创建一个新的 `String` 对象。

`String s3 = new String("xyz");`

通过 `new` 创建的 `String` 对象总是会在堆内存中分配一个新空间，即使字符串内容与字符串池中的字面量相同。因此，`s3` 与 `s1`、`s2` 是不同的对象：

```java
String s1 = "xyz";
String s3 = new String("xyz");
```

## == and .equals()

-   `==` 比较运算符：用于比较两个基本数据类型的值是否相等，或者比较两个引用类型（对象）的内存地址是否相同（即是否引用同一个对象）。
-   `.equals()` 方法：用于比较两个对象的内容（逻辑）是否相等。

对于 `String` 对象：

```java
String s1 = "xyz";
String s2 = "xyz";
String s3 = new String("xyz");

// == 比较引用
s1 == s2;      // true，因为 "xyz" 字面量被缓存在字符串池中，s1和s2引用同一个对象
s1 == s3;      // false，因为s3是通过new创建的新对象，位于堆内存中

// .equals() 比较内容
s1.equals(s2); // true，因为内容都是 "xyz"
s1.equals(s3); // true，因为内容都是 "xyz"
```

## HashCode

`hashCode()` 方法用于获取对象的哈希码。哈希码是一个整数，用于在基于哈希的集合（如 `HashMap`、`HashSet`）中快速定位对象。

`String` 类重写了 `Object` 类的 `hashCode()` 方法，使其基于字符串内容生成哈希码。因此，内容相同的 `String` 对象，其 `hashCode()` 值相同。

根据 Java 规范，如果两个对象通过 `equals()` 方法判断是相等的，那么它们的 `hashCode()` 值也必须相等。这是正确使用哈希集合的前提。

```java
String s1 = "hello";
String s2 = new String("hello");

s1.equals(s2);    // true
s1.hashCode() == s2.hashCode(); // true
```

# 关于技术审校

**斯坦利·李普曼**在 `C++/CLI` 四年的开发期间，担任 `Visual C++` 团队的架构师。他目前是 `Emergent Game Technologies` 的高级软件工程师，该公司为大型多人在线游戏提供中间件软件。Stan 还为 `MSDN` 杂志撰写双月刊专栏“Netting `C++`”。

![Image 3](img/index-13_1.jpg)

Marcus 在 `www.heege.net/blog` 上撰写关于 `C++` 和 `.NET` 主题的博客，并为多种杂志撰写了数十篇文章。Marcus 是 `Visual C++` 的 `MVP`，自 1997 年以来一直是微软认证解决方案开发专家和微软认证培训师。

---

# 致谢

**本**书的完成离不开许多人的帮助，他们值得在此被提及。我要感谢 `Apress` 团队的 `Elizabeth Seymour`、`Lori Bring`、`Jim Huddleston` 和 `Damon Larson`。

我还要感谢本书的技术审校 `Stan Lippman`。他的反馈不断推动我改进这本书。没有他的反馈，这本书的准确性会大打折扣，可读性也会差很多。此外，`Richard Dutton` 也提供了宝贵的审阅意见。

`Visual C++` 团队的几位成员为我提供了关于 `C++/CLI` 和 `CLR` 实现细节的深入信息，他们是 `Martyn Lovell`、`Brandon Bray`、`Arjun Bijanki`、`Jeff Peil`、`Herb Sutter`、`Ayman Shoukry` 和 `Bill Dunlap`。本书涵盖的许多主题都源于我从他们那里获得的见解。

在过去几年中，我与 `DevelopMentor` 的同事们（包括 `Dominick Baier`、`Richard Blewett`、`Mark Vince Smit` 和 `Mark Smith`）以及其他聪明的软件开发人员（包括 `Mirko Matytschak`、`Klaus Jaroslawsky` 和 `Ian Griffiths`）的讨论中，学到了许多关于软件开发各个领域的知识。

此外，我还要感谢我 `C++/CLI` 课程的学生们。他们提出了许多有趣的问题，让我得以在许多不同的实际场景中审视自己的知识。

最深的感谢要献给我的妻子 `Marion`，以及我的两个孩子 `Lisa Maria` 和 `Jule`。

自从他们成为我世界的中心以来，他们一直用全部的爱和力量支持着我。在我撰写本书的这几个月里，他们不得不接受我必须将大部分时间用于研究和写作，而不是做一个好丈夫和好父亲。

`Marcus Heege`

*德国，凯瑟塞施*

*2007 年 2 月*