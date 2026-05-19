# 第 10 章 结构体、联合体与数据存储

本章将更深入地探讨一些数据存储和串行输入/输出（I/O）操作的选项。你还将学习一些新的可用数据结构，以及如何在程序中利用它们。更具体地说，在本章中你将了解到：

> *   `struct` 关键字
> *   `union` 关键字
> *   如何在程序中使用 EEPROM 存储器
> *   其他数据存储选项

正如你在表 1-1 中看到的，µc 开发板可用的内存量是有限的。我们在前几章中讨论过闪存和 SRAM，但关于 EEPROM 存储器说得不多。在本章中，你将学习如何在程序中使用 EEPROM 存储器。然而，在深入探讨这个话题之前，你需要先绕个弯，学习一下 `struct` 关键字。之后，你将使用结构体作为组织对象，将数据存储在 EEPROM 中。

### 结构体

不久前，我参与了一个项目，需要存储为住宅提供服务的公司/人员的信息。该项目在佛罗里达州，主要针对那些部分时间居住在佛罗里达州的人。该项目需要存储服务公司的 ID 号、名称、密码和电话号码。（实际上需要更多数据，但这对我们的目的来说已经足够了。）从数据的角度来看，这些不同类型的数据带来了一系列问题，其中最主要的问题之一就是如何将这些不同的数据元素“捆绑”在一起。你可以像这样定义数据：

`int serviceID;`
`char serviceName[20];`
`char servicePW[10];`
`long servicePhone;`

在这种情况下，我们试图通过在数据名称中使用“service”这个词来将数据关联起来。虽然这比什么都不做强，但这种方法并没有真正将数据“捆绑”在一起，也无法让我们将其作为一个集成的数据单元进行操作。

在 C 语言中，将不同类型的数据项分组的问题是通过使用结构体来解决的。结构体组织不同的数据项，以便它们可以通过一个名称来引用。一个结构体通常包含两个或更多的数据项，通常是不同的数据类型。



#### 声明结构体

通过一个示例，你将了解如何在 C 语言中声明结构体。沿用我们服务人员的例子，你可以按如下方式声明相关结构体：

`struct servicePeople {`
`        int ID;`
`        char Name[20];`
`        char PW[10];`
`        long Phone;`
`};`

请注意，上述语句构成了名为 `servicePeople` 的结构体的数据声明，但并未定义结构体变量。结构体的一般语法如下：

`struct structureTag {`
`    StructureMemberList;`
`};`

该语法可见于图 10-1。

![images](img/9781430244760_Fig10-01.jpg)

***图 10-1.** 结构体声明的语法。*

声明以关键字 `struct` 开头，作为数据类型说明符，后跟结构体的名称（即结构标记）。结构标记用于标识正在声明的结构体。结构标记遵循与任何其他 C 变量相同的命名规则。结构标记后跟一个左花括号，再跟一个或多个变量定义。这些变量定义统称为结构体的成员。在结构体成员列表之后，有一个右花括号和一个分号。在我们的服务示例中，结构标记是 `servicePeople`，它有四个成员。因此，存储在 `ID`、`Name`、`PW` 和 `Phone` 中的信息被“捆绑”在名为 `servicePeople` 的统称之下。

你必须理解，名为 `servicePeople` 的结构体是一个模板或模具，你可以用它来创建 `servicePeople` 数据对象。换句话说，此时 `servicePeople` 只是一个数据声明——尚未为任何一个 `servicePeople` 变量分配内存。

#### 定义结构体

显然，你需要使用这种结构体定义来定义一个变量，才能使结构体在程序中发挥作用。其语法如下：

`struct structureTag structureVariable;`

要定义一个结构体变量，你可以使用：

`struct servicePeople myServicePeople;`

图 10-2 展示了结构体的定义。现在你有了一个名为 `myServicePeople` 的结构体变量，可以在程序中使用它。

![images](img/9781430244760_Fig10-02.jpg)

***图 10-2.** 使用 `servicePeople` 结构标记定义名为 `myServicePeople` 的结构体变量。*

另一种定义结构体的方式是：

`struct servicePeople {`
`        int ID;`
`        char Name[20];`
`        char PW[10];`
`        long Phone;`
`} myServicePeople;`

在这种情况下，`myServicePeople` 的定义紧跟在结构体声明之后，但位于同一条语句中。不过，你也可以在无结构标记的情况下定义结构体变量，如下所示：

`struct {`
`        int ID;`
`        char Name[20];`
`        char PW[10];`
`        long Phone;`
`} myServicePeople, yourServicePeople;`

请注意，结构标记（`servicePeople`）被省略了。这对编译器来说没有问题，因为数据声明和数据定义被合并到了同一条语句中。在此示例中，代码定义了两个结构体变量（`myServicePeople` 和 `yourServicePeople`），它们之间用逗号分隔。然而，后一种形式较少使用，因为你可能需要在程序的其他位置定义另一个结构体，而此时却没有可用的结构标记。

如果你有 15 家不同的公司在你家提供服务，那么你可以创建一个结构体数组，如下所示：

`struct servicePeople myServicePeople[15];`

如你所知，数组是共享完全相同数据属性的数据分组。然而，结构体允许你拥有在其成员列表中包含多种不同类型数据的数组，从而创建更复杂的数据结构。这让我的一位同事说，结构体允许你创建“面向成人的数组”。事实上，结构体类似于面向对象编程中称为类的概念。然而，主要区别在于类还可以在类内部定义函数（方法）。尽管如此，你会发现结构体确实提供了一种组织不同类型数据组的便捷方式。

#### 访问结构体成员

现在你已经将大量结构体成员整齐地收纳在结构体内部，那么如何访问它们的数据呢？假设你想检索一个服务人员的 ID。如果数据存储在名为 `myServicePeople` 的结构体变量中，语句如下：

`clientID = myServicePeople.ID;        // 检索结构体数据`

在此示例中，与该服务人员关联的 ID 被复制到 `clientID` 中。显然，这是双向的，因此你也可以将人员的标识号存储到结构体中，如下所示：

`myServicePeople.ID = clientID;        // 设置结构体数据`



##### 点运算符

请注意，结构体名称与成员变量名称之间用句点分隔。这个句点被称为*点运算符*，用于表示访问结构体的某个成员。

你可以将结构体想象成一个带有名称的黑盒子，这样理解会很有帮助。黑盒子上的名称就是结构体变量的名称，例如 `myServicePeople`。隐藏在黑盒子内部的是该结构体的各个成员。你无法“看到”这些成员，因为它们被黑盒子结构本身遮挡了。然而，黑盒子上有一扇门。你可以将点运算符视为打开这扇门的钥匙。一旦你使用了这把钥匙（即点运算符），你就可以访问黑盒子中的成员了。进入结构体后，你只需要指定你想要使用的成员即可。

如前所述，如果你在赋值运算符的右侧使用点运算符，例如：

`clientID = myServicePeople.ID;        // 检索结构体数据`

那么你就是在使用点运算符获取结构体特定成员（即 `ID`）的数据，然后将该数据复制到赋值运算符左侧的变量（即 `clientID`）中。这也意味着，该语句执行后，`myServicePeople` 结构体的状态保持不变。

然而，如果点运算符出现在赋值运算符的左侧，例如：

`myServicePeople.ID = clientID;        // 设置结构体数据`

那么 `clientID` 的右值会被复制到 `myServicePeople` 结构体成员 `ID` 的右值中。因此，该赋值语句会改变 `myServicePeople` 的状态。

让我们编写一个使用结构体和点运算符的简短程序。代码如代码清单 10-1 所示。

***代码清单 10-1.** 使用点运算符*

`/*`
`  目的：演示点运算符的使用`
`  Dr. Purdum, 2012 年 8 月 25 日`
`*/`

`struct servicePeople {`
`  int ID;`
`  char Name[20];`
`  char PW[10];`
`  long Phone;`
`} myServicePeople, yourServicePeople;`
`void setup() {`
`  Serial.begin(9600);`
`  Serial.print("myServicePeople 左值: ");`
`  Serial.print((int) &myServicePeople);`
`  Serial.print("  yourServicePeople 左值: ");`
`  Serial.println((int) &yourServicePeople);`
`  yourServicePeople.ID = 205;`
`  Serial.print("myServicePeople.ID 右值: ");`
`  Serial.print(myServicePeople.ID);`
`  Serial.print("  yourServicePeople.ID 右值: ");`
`  Serial.println(yourServicePeople.ID);`
`  myServicePeople = yourServicePeople;`
`  Serial.println("赋值后:");`
`  Serial.print("myServicePeople.ID 右值: ");`
`  Serial.print(myServicePeople.ID);`
`  Serial.print("  yourServicePeople.ID 右值: ");`
`  Serial.println(yourServicePeople.ID);`
`  Serial.print("一个 servicePerson 结构体占用 ");`
`  Serial.print(sizeof(servicePeople));`
`  Serial.println(" 字节的存储空间。");`
`}`

`void loop(){`

`}`

这段代码除了定义两个名为 `myServicePeople` 和 `yourServicePeople` 的 `servicePeople` 结构体变量之外，并没有做太多事情。程序使用多个 `Serial.print()` 函数调用来展示关于这些结构体变量的信息。如果你仔细观察图 10-3，可以看到 `myServicePeople` 存储在内存地址 456，而 `yourServicePeople` 的左值为 492。嗯...`ID` 占 2 字节，`Name` 占 20 字节，`PW` 占 10 字节，`Phone` 占 4 字节，总共 36 字节（= 2 + 20 + 10 + 4）。你可以通过查看图 10-3 的最后一行来验证这一点。显然，`myServicePeople` 的左值加上结构体所需的 36 字节存储空间，等于 `yourServicePeople` 的左值（492 = 456 + 36）。因此，我们知道这两个结构体变量在闪存中是连续存储的。

图 10-3 的第二行显示 `myServicePeople.ID` 的值为 0，而 `yourServicePeople.ID` 的值为 205。这完全符合预期，因为值 205 被赋值给了 `yourServicePeople` 的 `ID` 成员。

语句：

`myServicePeople = yourServicePeople;`

将 `yourServicePeople` 变量的内容复制到 `myServicePeople` 中。由于编译器知道每个 `servicePeople` 变量占用 36 字节的内存用于存储，因此编译器只需将从内存地址 492（`yourServicePeople` 的左值）开始的 36 字节数据复制到内存地址 456（`myServicePeople` 的左值）。结果，这两个结构体变量的每个成员现在都具有相同的右值。程序在输出的下一行显示了两个变量的 `ID` 成员的右值。图 10-3 的最后一行确认了每个结构体变量需要 36 字节的存储空间。

![images](img/9781430244760_Fig10-03.jpg)

***图 10-3.** 代码清单 10-1 的程序输出。*

这段代码表明，虽然你可以对两个结构体的每个成员分别执行赋值语句，但通过一条赋值语句直接复制整个结构体要简单得多。



#### 从函数调用返回结构体

假设你想从函数调用中返回一个结构体。这该如何实现呢？代码清单 10-2 与代码清单 10-1 几乎相同，仅注释标记的行有所不同：

***代码清单 10-2.** 修改后的点运算符示例*

`/*`
`  目的：演示点运算符的使用`
`  Dr. Purdum, 2012 年 8 月 25 日`
`*/`

`struct servicePeople {`
`  int ID;`
`  char Name[20];`
`  char PW[10];`
`  long Phone;`
`} myServicePeople, yourServicePeople;`
`struct servicePeople SetPhoneNumber(struct servicePeople temp);        // 新增`
`void setup() {`
`  Serial.begin(9600);`
`  Serial.print("myServicePeople 左值: ");`
`  Serial.print((int) &myServicePeople);`
`  Serial.print("  yourServicePeople 左值: ");`
`  Serial.println((int) &yourServicePeople);`
`  yourServicePeople.ID = 205;`
`  Serial.print("myServicePeople.ID 右值: ");`
`  Serial.print(myServicePeople.ID);`
`  Serial.print("  yourServicePeople.ID 右值: ");`
`  Serial.println(yourServicePeople.ID);`
`  myServicePeople = EmptyFunction(yourServicePeople);                 // 已修改`
`  Serial.println("赋值后:");`
`  Serial.print("myServicePeople.ID 右值: ");`
`  Serial.print(myServicePeople.ID);`
`  Serial.print("  yourServicePeople.ID 右值: ");`
`  Serial.println(yourServicePeople.ID);`
`  Serial.print("一个 servicePerson 结构体占用 ");`
`  Serial.print(sizeof(servicePeople));`
`  Serial.println(" 字节存储空间。");`
`  Serial.print("myServicePeople.Phone 右值: ");  // 新增`
`  Serial.print(myServicePeople.Phone);                       // 新增`
`}`
`void loop(){`

`}`
`// 以下所有行均为新增`
`struct servicePeople SetPhoneNumber(struct servicePeople temp)`
`{`
`  temp.Phone = 2345678;`
`  return temp;`
`}`

第一个新增行是程序顶部的函数声明。这是为了让编译器知道 `SetPhoneNumber()` 接受什么参数以及它的返回值是什么。也就是说，该语句是一个可用于类型检查的函数（原型）声明。下一个新增行出现在清单中部，并由注释“已修改”标记。在该语句中：

`myServicePeople = SetPhoneNumber(yourServicePeople);             // 已修改`

变量 `yourServicePeople` 被传递给函数。如代码清单 10-2 所示，新函数的代码将 `temp` 的电话号码设置为 2345678。该代码将 `temp` 返回给调用者，调用者再将结构体的值赋给 `myServicePeople`。`setup()` 循环底部的两个新语句显示了已复制到 `myServicePeople.Phone` 中的新电话号码。实际上，`myServicePeople` 变量的每个成员都与 `myServicePeople` 变量相同……某种程度上是这样。

调用 `SetPhoneNumber()` 后，从打印语句可以看出 `myServicePeople.Phone` 已被更改。但 `yourServicePeople.Phone` 呢？如果你再添加几条打印语句，就会发现 `yourServicePeople.Phone` 是 0。这是为什么呢？

除非另有说明，任何传递给函数的值类型都会将该变量的一个副本发送给函数，而不是变量的左值。由于发送的是副本，函数无法永久改变被传递变量的右值。这个结论同样适用于结构体。

结构体也可以用来简化向函数传递参数的过程。例如，某个函数可能需要使用四个传感器存储的数据来决定是否向大桶中添加化学物质。该函数的签名可能是：

`int AddChemical(int sensor1, int sensor2, int sensor3, int sensor4);`

相反，你可以定义一个结构体：

`struct sensors {`
`   int sensor1;`
`   int sensor2;`
`   int sensor3;`
`   int sensor4`
`} vatSensors;`

然后使用以下方式调用函数：

`AddChemical(vatSensors);`

这使函数调用变得简洁一些。此外，如果后来发现需要在函数调用中添加额外的参数，修改结构体声明来添加新参数会非常容易。所有对该函数的调用都保持不变。

如果你希望函数永久改变 `yourServicePeople.Phone` 的值呢？这将是下一节的主题。



#### 使用结构体指针

在早期的 Kernighan 和 Ritchie（K&R）版本的 C 语言中，不允许像上一个示例那样将结构体传递给函数。K&R C 强制要求在将结构体传递给函数时使用指向结构体的指针。这一限制在采用 ANSI C 标准（X3J11）后被移除。在清单 10-2 中，当你将结构体传递给`SetPhoneNumber()`函数时，使用了 38 字节的栈空间（36 字节用于结构体，2 字节用于返回地址）。如果使用指针，则只需 4 字节的栈空间（2 字节用于指针，2 字节用于返回地址）即可完成相同操作，并且可以在函数返回后移除赋值语句。清单 10-3 与清单 10-2 相同，只是使用了结构体指针。

***清单 10-3.** 使用指向结构体的指针*

`/*`
`  目的：展示指向结构体的指针的使用`
`  Dr. Purdum, 2012 年 8 月 25 日`
`*/`

`struct servicePeople {`
`  int ID;`
`  char Name[20];`
`  char PW[10];`
`  long Phone;`
`} myServicePeople, yourServicePeople;`
`void SetPhoneNumber(struct servicePeople *temp);        // 新的函数声明`
`void setup() {`
`  Serial.begin(9600);`
`  Serial.print("myServicePeople 左值: ");`
`  Serial.print((int) &myServicePeople);`
`  Serial.print("  yourServicePeople 左值: ");`
`  Serial.println((int) &yourServicePeople);`
`  yourServicePeople.ID = 205;`
`  Serial.print("myServicePeople.ID 右值: ");`
`  Serial.print(myServicePeople.ID);`
`  Serial.print("  yourServicePeople.ID 右值: ");`
`  Serial.println(yourServicePeople.ID);`
`  SetPhoneNumber(& myServicePeople);                    // 传递左值`
`  Serial.println("赋值后:");`
`  Serial.print("myServicePeople.ID 右值: ");`
`  Serial.print(myServicePeople.ID);`
`  Serial.print("  yourServicePeople.ID 右值: ");`
`  Serial.println(yourServicePeople.ID);`
`  Serial.print("一个 servicePerson 结构体占用 ");`
`  Serial.print(sizeof(servicePeople));`
`  Serial.println(" 字节的存储空间。");`
`  Serial.print("myServicePeople.Phone 右值: ");  // 新增`
`  Serial.println(myServicePeople.Phone);             // 新增`
`  Serial.print("yourServicePeople.Phone 右值: ");`
`  Serial.println(yourServicePeople.Phone);`
`}`
`void loop(){`

`}`

`// 以下行已更改`
`void SetPhoneNumber(struct servicePeople *temp)`
`{`
`  (*temp).Phone = 2345678;`
`}`

图 10-5 展示了该程序的一个运行示例。

![images](img/9781430244760_Fig10-05.jpg)

***图 10-5.** 使用指向结构体的指针。*

清单 10-2 和清单 10-3 之间有一些细微的变化。首先，在清单顶部附近，`SetPhoneNumber()`的声明已更改，以反映该函数现在不返回任何值（`void`），并且参数是一个指向结构体的指针。其次，在清单中间部分，你可以看到对该函数的调用已更改为：

`SetPhoneNumber(&myServicePeople);                    // 传递左值`

在之前的版本中，`SetPhoneNumber()`函数调用的返回值被赋值给`myServicePeople`。现在的代码使用指向结构体的指针作为参数，因此你使用取地址运算符（`&`）将`myServicePeople`的左值传递给函数。由于该函数现在可以直接访问`myServicePeople`的内存位置，因此无需像清单 10-2 那样从函数调用返回结构体并赋值给`myServicePeople`。

传递给`SetPhoneNumber()`的参数已更改为指针：

`void SetPhoneNumber(struct servicePeople *temp)`

这意味着`temp`是一个指向`myServicePeople`结构体的指针。

语句：

`  (*temp).Phone = 2345678;`

看起来有点奇怪，需要一些解释。由于点运算符的优先级高于间接运算符，你需要用括号将`temp`上的间接运算符括起来。括号使编译器获取结构体`Phone`成员的左值，并将 2345678 赋值到该地址。这意味着该语句将`Phone`的右值更改为 2345678。这正是你想要做的。

如果你没有使用括号将`temp`括起来：

`*temp.Phone = 2345678;        // 错误！`

将指示编译器获取`Phone`的右值并将其用作左值。由于`Phone`的右值为 0，这将尝试将 2345678 写入内存地址 0。这是另一个即将发生的灾难，因为清单 10-5 告诉你`myServicePeople`结构体位于内存地址 520。快速计算一下，结构体的`Phone`成员可以在内存地址 552 找到，而不是 0。将右值用作左值并将数据写入未知内存地址几乎从来都不是一个好主意。幸运的是，如果你试图误用`temp`指针，编译器会捕获此错误。

通过指针访问结构体成员的语法在 C 语言中非常常见，以至于开发了一个特殊运算符来简化语句，从：

`(*temp).Phone = 2345678;`

改为使用解引用运算符（`->`）：

`temp->Phone =2345678;`

结果与之前使用括号和星号更改电话号码的版本相同。你可能会更频繁地看到这个更短的版本。

#### 初始化结构体

如果需要，你可以在定义结构体时对其进行初始化，如下所示：

`servicePeople myServicePeople = {`
`  101,                        // ID 编号`
`  "Kack's Lawn Service",         // 公司名称`
`  "Clowder",                      // 密码`
`  2345678,                       // 电话号码`
`},`

每个成员的初始化值由逗号运算符与下一个成员分隔。上述语句将使`myServicePeople`被初始化为所示的值。请注意，这种初始化形式要求值与成员定义对齐。

![Images](img/square.jpg) **提示** 顺便提一下，在编写本节时，我从文字处理程序中复制粘贴了上述定义到 Arduino IDE 编辑器中并编译了程序。我收到一条错误消息：“error: stray ‘\’ in program。” 我不好意思告诉你我花了多长时间才克服这个“只见树木不见森林”的问题。事实证明，如果你从文本编辑器将引号粘贴到 Arduino IDE 源代码窗口中，它会保留“左倾斜”和“右倾斜”的双引号。但是，如果你擦除这些引号并在 Arduino 编辑器中重新输入，双引号会被替换为“垂直”引号，并且引用的字符串颜色会从黑色变为浅蓝色。然后程序编译无误。这又是一个“老狗学新把戏”的事情，最终导致了一个“拍脑门”的时刻...



#### 结构体数组

正如你可能猜到的，现实生活中，一户人家可能不止有一家服务公司。泳池公司、草坪公司、景观公司以及“室内”服务公司都上门服务的情况并不少见。显然，结构体数组会很有用，因为数组的每个元素可以存放一家服务公司的信息。

假设代码已经声明了 `servicePeople` 结构体，你可以像这样定义一个 `servicePeople` 类型的数组：

`struct servicePeople myCompanies[10];`

这将定义一个名为 `myCompanies[]` 的数组，它能够存储 10 家 `servicePeople` 公司的必要数据。如果你想将数组中的第五家公司的 `ID` 编号赋值为 222，那么语句

`myCompanies[4].ID = 222;`

将会改变 `myCompanies[]` 数组中第五个元素的 `ID` 右值。（数组是从零开始的，对吧？）

数组定义之后，你可以使用常规的赋值语句来设置数组不同元素的值。然而，如果你想在定义数组时初始化部分元素，可以使用：

`struct servicePeople myCompanies[10] = {`
`    {1, "This is a dummy","admin", 5555555},`
`    {101, "Kacks Lawn Service", "Clowder", 2345678}`
`};`

这段代码会初始化数组的前两个元素。（严格来说，上述语句中不需要 `struct` 关键字，因为结构体标签 `servicePeople` 已经标识了该结构体。不过，该关键字确实能表明代码正在使用结构体。）数组的其余元素，其成员的右值将被存储为零或 `null` 值。

### 联合体

`联合体`是一小块预留的内存，用于存放不同的数据类型。联合体就像一个能够容纳预定义数据类型的小缓冲区。例如，假设你有一个程序，它从一系列不同的传感器读取数据。有些传感器返回 `char` 类型，有些返回 `int` 类型，而另一些则返回 `float` 数据类型。显然，你可以定义临时工作变量，例如：

`char  tempChar;`
`int   tempInt;`
`float tempFloat;`

然后将传感器读数赋值给相应的变量。这种方法使用了 8 字节的内存。

你也可以使用下面的 `联合体`：

`union {`
`   char  tempChar;`
`   int   tempInt;`
`   float tempFloat;`
`} sensorReading;`

你也可以像使用结构体那样，使用联合体标签。你可以这样写：

`union sensorSystem {`
`   char  tempChar;`
`   int   tempInt;`
`   float tempFloat;`
`};`
`sensorSystem sensorReading;`

这里使用联合体标签名 `sensorSystem` 来定义 `sensorReading`。

定义为 `sensorReading` 的 `联合体` 足够大，可以容纳三种传感器类型中的*任意一种*，*但一次只能存放一种。* 换句话说，你可以将一个 `float` 值放入该 `联合体`，然后使用以下代码将其读回：

`float currentFloatSensorReading = 51.25;`
`sensorReading.tempFloat = currentFloatSensorReading;  // 将数据移入联合体`
`// 其他代码...`
`currentFloatSensorReading = sensorReading.tempFloat;  // 从联合体中取回数据`

注意点运算符是如何用于引用相应的 `联合体` 成员的。点运算符的工作方式与它在结构体中的用法非常相似。如果你想从 `联合体` 中读取一个 `int` 值，那么语句可能是：

`currentIntSensorReading = sensorReading.tempInt;`

联合体的一个优点是，你可以将不同类型的数据移入和移出单个 `联合体` 变量。此外，该 `联合体` 只使用 4 字节的内存，而离散变量则会使用 8 字节的内存。（一个 `联合体` 总是只分配足以容纳其成员中最大数据项的内存。如果该 `联合体` 要容纳前面讨论过的 `servicePerson` 结构体，那么它将使用 36 字节的内存。这仍然比使用离散变量所需的内存要少。）这是好消息。

坏消息是，你需要自己负责跟踪 `联合体` 中当前存放的是什么数据。如果你将一个 `float` 值放入联合体，然后像下面这样使用 `int` 成员来访问该 `联合体`：

`sensorReading.tempFloat = 55.33;`
`// 其他代码...`
`int  myInt = sensorReading.tempInt;`

那么你最终会在 `myInt` 中得到“半个 `float` 值”，尽管你以为你访问的是一个 `int`。通常这种“搬起石头砸自己脚”的代码相当容易调试，但尽管如此，危险依然存在。一些程序员会定义一组 `枚举` 来反映 `联合体` 中当前存放的是哪种数据类型，以避免这种混淆。请记住，在使用联合体时，张冠李戴几乎总会导致意想不到的麻烦。

### EEPROM 存储器

在本章前面的部分中，你已经讨论了如何将服务公司数据组织到 `结构体` 中。然后你学习了如何将这些数据存储在结构体数组中。然而，如果每次 mc 板断电（无论是有意还是意外）时公司数据都会消失，那这些工作就没多大意义了。在本节中，你将学习一种即使在断电时也能持久保存数据的方法。

正如你从 表 1-1 中学到的，每个兼容 Atmel 的 mc 板都有特定数量的闪存、SRAM 和 EEPROM 存储器。闪存和 EEPROM 都是非易失性的，这意味着这些类型的内存在断电时不会丢失数据。你还了解到，具有全局作用域的数据被分配在 SRAM 中，任何初始化的值都会从闪存复制到 SRAM。

坏消息是，全局数据比具有更严格作用域级别（例如局部作用域）的数据更容易被污染。因为程序中的每个元素都可以访问全局数据，所以很难隔离污染数据的代码段。如果你将数据移到函数体内，那么作用域就受到了限制，但数据现在被分配在栈上。由于 SRAM 比闪存少，并且 SRAM 是易失性存储器，因此断电时数组数据无法持久保存。解决这个问题的一种方法是开始使用 EEPROM 存储器。

到目前为止，我们的示例程序还没有使用过 EEPROM 存储器。这并不是我们有意避开 EEPROM 存储器。相反，我们的程序一直都非常简单，从未触及内存限制，因此没有必要使用它。另外，我们有点回避使用它，是因为 EEPROM 存储器相对较慢。

通常，EEPROM 存储器用于存储配置数据。配置数据可以是任何内容，从用于 I/O 通信的终端波特率，到初始化程序传感器所需的数据。正如我们之前指出的，EEPROM 具有有限的擦除/写入周期数，在此周期内 EEPROM 可以可靠地擦除和写入数据。虽然可能达到一百万个这样的周期，但大多数开发者认为 EEPROM 在大约 10 万个周期后就会变得不可靠。虽然这听起来可能很多，但如果你每秒更新一次存储在 EEPROM 中的变量，那么程序在不到 2 天的时间内就可能变得不稳定。尽管如此，如果数据很少更改（就像我们的 `servicePerson` 数组很可能的情况一样），EEPROM 存储器可能是一个可行的替代方案。

#### 使用 EEPROM

Arduino IDE 附带了一个 EEPROM 库，你可以在安装 Arduino 软件的 Libraries 目录中找到它。你应该花点时间阅读一下 EEPROM 库及其示例代码。



### 数据记录

在接下来的讨论中，我们的说明针对的是“板载”EEPROM，而非可能位于扩展板或其他外部设备上的外部 EEPROM。由于以下几个原因，EEPROM 存储器并非数据记录的最佳选择。首先，EEPROM 速度相当慢，可能无法跟上向其输送数据的设备。其次，数据记录通常是一个顺序过程。这意味着需要维护一个指针，指向记录数据下一个字节的写入位置。如果这个指针保存在 EEPROM 存储空间中，它可能会变得不可靠，因为需要相当频繁地更新它（即执行擦除/写入周期）。此外，EEPROM 的数据量通常非常有限，可能没有足够的存储空间来满足需求。最后，EEPROM 存储器的行为类似于环形缓冲区。也就是说，如果你的板子有 512 字节的 EEPROM，而你试图写入 EEPROM 地址 512，那么它会简单地“回绕”到 EEPROM 地址 0 并写入数据。（有效的 EEPROM 地址是 0 到 511，对吧？）显然，如果你需要地址 0 中原本存储的内容，就会出问题。由于这些限制，数据记录程序通常使用外部设备来存储记录数据。

不过，暂且假设你只有有限的数据集需要保存，并且你认为 EEPROM 目前是存储它的好地方。让我们看看这如何实现。我们不会展示一个冗长的完整代码清单，而是将其分解，以便在讨论相关代码时能保持其可见性。此外，这个例子是人为设计的，因为我们从 SRAM 存储器中存储的数据开始，然后将其移动到 EEPROM 存储器。显然，这并不能帮助解决内存限制问题。然而，这个例子确实展示了你在使用 EEPROM 存储器时需要处理的许多事项。

我们的设计是保存 10 家服务公司的信息。我们希望将信息保存在`servicePeople`结构中，但存储在 EEPROM 中。代码清单 10-4 展示了全局数据定义和声明，以及`setup()`循环代码。

代码清单 10-4 中的第一条语句是一个`#include`预处理指令，用于读取`EEPROM.h`头文件。该文件包含编译器正确使用 EEPROM 库所需的信息。`#define DEBUG`预处理指令用于在代码中切换调试打印语句的启用和禁用。你可以在`setup()`循环中看到这样的例子。例如，以下语句：

`#ifdef DEBUG`
`  Serial.print("EepromMax = ");`
`  Serial.println(eepromMax);`
`#endif`

只有在程序中定义了`DEBUG`时，才会使`Serial.print()`语句出现在程序中。由于代码在代码清单 10-4 的顶部确实有`#define DEBUG 1`预处理指令，因此这些打印语句会被编译到程序中。如果你注释掉`#define DEBUG 1`指令，那么`DEBUG`就不再被定义，`Serial.print()`语句就会从程序中被省略。这种代码通常被称为*脚手架代码*，因为它在调试完成后会从程序中被“切换掉”，就像建筑物完工后脚手架被拆除一样。

***代码清单 10-4.** setup()循环代码*

`/*`
`  目的：将数据写入 EEPROM 存储器。`
`  Dr. Purdum，2012 年 8 月 27 日`
`*/`
`#include <EEPROM.h>`
`#define DEBUG 1                         // 我们希望看到调试打印语句`
`                                        // 注释掉这些行以避免看到打印语句`
`const int MAXPEOPLE = 10;`
`struct servicePeople {                  // servicePeople 的结构定义`
`  int ID;`
`  char Name[20];`
`  char PW[10];`
`  long Phone;`
`};`

`union servicePeopleUnion {                        // myUnion 的联合体定义`
`  int testID;`
`  struct servicePeople testServicePeople;`
`} myUnion;`
`servicePeople myPeople[MAXPEOPLE] = {    // 用于测试的公司数据`
`  {0, "这是一个虚拟数据","admin",5555555},`
`  {101,"卡克草坪服务","克劳德",2345678},`
`  {222,"简的植物店","诺亚",4202513},`
`  {333,"特里斯泳池服务","比林斯",4301832}`
`};`
`// 函数声明：`
`void DataDump(struct servicePeople temp);`
`int FindEepromTop();`
`int ReadIntFlag();`
`void ReadOneRecord(int index);`
`void WriteFirstRecord();`

`int loopCounter = 0;                  // 循环的通过次数`
`int initFlag = 0;                     // EEPROM 是否已初始化？`
`struct servicePeople temp;                    // 一个临时结构体`

`void setup()`
`{`
`  int eepromMax;`
`  int i;`

`  Serial.begin(9600);`
`  eepromMax = FindEepromTop();          // 有多少 EEPROM？`
`#ifdef DEBUG`
`  Serial.print("EepromMax = ");`
`  Serial.println(eepromMax);`
`#endif`
`  initFlag = ReadIntFlag();  // 已初始化？`
`#ifdef DEBUG`
`  Serial.print("  标志 = ");`
`  Serial.println(initFlag);`
`#endif`
`  for (i = 0; i < MAXPEOPLE; i++) {`
`      WriteOneRecord(i);`
`  }`
`}`

接下来，代码定义了一个名为`MAXPEOPLE`的常量整数，用于设置允许的公司数量上限。你也可以使用`#define`，但这样如果你愿意，就有了一个可以操作的实际变量。随后是一个`servicePeople`的结构体声明，以及一个标签为`servicePeopleUnion`的联合体。虽然我们并没有真正使用这个联合体，但它至少能让你看到联合体是如何使用的。

然后，代码定义了一个`servicePeople`类型的`myPeople[]`数组，并用四条记录初始化该数组。第一条记录是虚假的。该数组元素的唯一目的是确定数组是否已被复制到 EEPROM 存储器中。如果`ID`成员为 0，则表示该数组尚未被复制到 EEPROM 存储器中。实际上，无论如何将数组复制到 EEPROM 都是一个好主意，因为代码位于`setup()`循环内，因此它实际上也是初始化步骤的一部分。事实上，只要与成员的数据类型保持一致，你可以将该数组元素的另外三个成员用于其他目的。

数组初始化之后，是几个函数声明，随后是几个全局变量的定义。然后代码进入`setup()`循环。首先要做的是找出板子上可用的最大 EEPROM 存储量。诚然，你知道你的板子是多少，但如果你以后更换板子呢？代码清单 10-5 展示了`FindEepromTop()`的代码。该代码利用了这样一个事实：可用 EEPROM 存储量保存在一个名为 E2END 的 Arduino 符号常量中，它代表所用板子 EEPROM 存储器中最大的有效地址。将该值加 1 即可返回可用的 EEPROM 大小。

***代码清单 10-5.** `FindEepromTop()`的源代码*

`/*****`
`  目的：找出这块板子有多少 EEPROM。`
`  参数列表：`
`    void`
`  返回值：`
`    int          EEPROM 大小`
`    可自由使用：econjack`
`*****/`
`int FindEepromTop()`
`{`
`   return E2END + 1;`
`}`



如果你尝试写入一个高于可用 EEPROM 地址的地址，那么 EEPROM 的地址指针会循环回到地址 0。也就是说，如果你试图写入内存地址 512，而你的开发板只有 512 字节的 EEPROM，那么它会悄悄地将数据字节写入 EEPROM 内存空间中的地址 0。原因在于，如果你只有 512 字节的 EEPROM，有效地址范围是 0 到 511。尝试写入地址 512 会“回绕”到第一个内存地址。因此，EEPROM 内存空间的行为就像一个环形缓冲区。

接下来，代码读取内存的前几个字节，以确定数组是否已被复制到 EEPROM 中。`ReadIntFlag()`的代码如清单 10-6 所示。

***清单 10-6.** `ReadIntFlag()`的源代码*

`/*****`
`  Purpose: This function reads the first two bytes of EEPROM and`
`          returns the integer found there.`
`  Parameter list:`
`    void`
`  Return value:`
`    int          0 if no records in EEPROM, 1 if there are`
`*****/`
`int ReadIntFlag()`
`{`
`  int *ptr = &myUnion.testID;`
`  *ptr = EEPROM.read(0);`
`  return myUnion.testID;`
`}`

`ReadIntFlag()`展示了读取 EEPROM 内存是多么简单。Arduino IDE 附带的 EEPROM 库只有两个 EEPROM 函数：`read()`和`write()`，尽管该库的示例也展示了如何清除 EEPROM 内存。（结合清单 10-5 中展示的`FindEepromTop()`函数，可以轻松地向库中添加一个`ClearEprom()`函数。）`ReadIntFlag()`函数将一个`int`指针初始化为名为`myUnion`的`union`中`testID`成员的左值。`read()`函数用于读取 EEPROM 内存的前 2 个字节。由于`ptr`指向`union`中的`testID`整型变量，`myUnion`的第一个成员会将它在 EEPROM 地址 0 和 1 处找到的任何内容存储为`int`。（简单地将这两个字节视为一个对象，而不是特定的数据类型，这使我们能够抽象地处理小端/大端问题，这是一个我们无需在此讨论的棘手问题。如果你想进一步探讨这个问题，只需谷歌“endian problem”即可。）

如果`ReadIntFlag()`返回 0，你就知道`myPeople[]`结构数组尚未被读入 EEPROM 内存。正如你在清单 10-4 中所见，代码确实从`ReadIntFlag()`函数调用中返回了一个值，但代码并未对该值进行任何操作。进行这个调用只是为了向你展示它是如何工作的。如果你想避免将数据复制到 EEPROM 内存中（例如，避免第二次复制），你可以测试`ReadIntFlag()`调用的返回值，以决定是否复制`myPeople[]`数组。清单 10-4 中的代码只是通过调用`WriteOneRecord()`将数组复制到 EEPROM。该函数的代码如清单 10-7 所示。

***清单 10-7.** `WriteOneRecord()`的源代码*

`/*****`
`  Purpose: This function writes one record from the myPeople[] array`
`        to EEPROM`
`  Parameter list:`
`    int index      The element of the myPeople[] array to write`
`  Return value:`
`    void`
`*****/`
`void WriteOneRecord(int index)`
`{`
`  byte *b;`
`  int i;`
`  int offset = index * sizeof(servicePeople);`

`  b = (byte *) &myPeople[index];    // Going to write this record`
`  for (i = 0; i < sizeof(servicePeople); i++)`
`    EEPROM.write(i + offset, *b++);`
`}`

`WriteOneRecord()`展示了如何使用 EEPROM 的`write()`函数。该函数接受`myPeople[]`数组的一个索引作为唯一参数。`byte`指针`b`被初始化为指向该`myPeople[]`数组元素在 SRAM 内存中存在的左值。这是通过使用取地址运算符实现的。变量`offset`用于计算该特定元素在 EEPROM 内存中应被复制到的左值。然后，对`EEPROM.write()`的调用将数组元素的每个字节写入 EEPROM 内存。`for`循环的表达式 2 决定了写入的字节数。因此，`sizeof(servicePeople)`表达式确保只有 36 个字节被写入 EEPROM 内存。对`WriteOneRecord()`的调用被调用了`MAXPEOPLE`次（即 10 次），尽管只有前四个元素包含有用的数据。注意`offset`如何确保新数据被复制到 EEPROM 内存空间中正确的左值。如果这一点不清楚，那就继续研究代码直到弄明白为止。

在`for`循环完成将数据复制到 EEPROM 内存空间后，程序进入`loop()`函数进行进一步处理。清单 10-8 展示了`loop()`函数的代码。该函数中的第一条语句定义并将`eepromIndex`变量设置为 1。这样做是因为你知道第一条记录不包含有用信息。因此，你只对`myPeople[]`数组中第一条记录之后的内容感兴趣。

***清单 10-8.** `loop()`函数的源代码*

`void loop()`
`{`
`  static int eepromIndex = 1;  // Assume there are records`
`  loopCounter++;`
`  if (initFlag > 0) {  // There are records to read`
`    ReadOneRecord(eepromIndex++);`
`    if (myUnion.testServicePeople.ID != 0) { // Read some real data`
`       DataDump(myUnion.testServicePeople);`
`    }`
`  } else {`
`    eepromIndex++;        // Make sure loop can end with no records.`
`  }`

`#ifdef DEBUG`
`  Serial.println("==========");`
`#endif`
`  if (eepromIndex == MAXPEOPLE) {`
`    TerminationStep();`
`  }`
`}`

`loop()`函数中并没有太多操作。变量`initFlag`用于测试数据是否已被复制到 EEPROM 内存空间。由于情况确实如此，程序调用`ReadOneRecord(eepromIndex)`从 EEPROM 读取一条记录。`ReadOneRecord()`的代码如清单 10-9 所示。

***清单 10-9.** `ReadOneRecord()`的源代码*

`/*****`
`  Purpose: This function reads one servicePerson record from`
`        EEPROM`
`  Parameter list:`
`    int index    The element of the myPerson[] array to read`
`                from EEPROM`

`  Return value:`
`    void`
`*****/`
`void ReadOneRecord(int index)`
`{`
`  byte *bPtr;`
`  int i;`
`  int offset;`

`  offset = index * sizeof(servicePeople);  // must offset from 0 in EEPROM`
`  bPtr = (byte *) &myUnion.testServicePeople;          // where to place the data read`
`  for (i = 0; i < sizeof(temp); i++) {  // Loop through the bytes...`
`    *bPtr = EEPROM.read(offset + i);`
`    bPtr++;`
`  }`
`}`

这段代码与清单 10-7 非常相似，只是这次你是在读取数据，而不是写入。变量`offset`用于将字节指针`bPtr`定位到 EEPROM 内存空间中正确的左值。一旦`bPtr`正确设置，代码就从 EEPROM 中读取`sizeof(servicePerson)`字节的数据（36 字节）到`union` `myUnion`中。显然，我们希望这些数据被复制到`union`的`servicePeople`结构中，这就是为什么`bPtr`被设置为`myUnion.testServicePeople`的地址。注意`offset`是如何被用来确保读取到正确数据的。

从`ReadOneRecord()`调用返回后，代码检查`myUnion.testServicePeople.ID`是否非零。如果为真，则调用`DataDump()`函数，然后……

哇哦！先停一下……



为什么语句中会出现两个点运算符：

`    if (myUnion.testServicePeople.ID != 0) { // 读取一些真实数据`

为什么不是这样呢？这个语句有点像那种“盒中盒中盒”的中国套盒。如你所知，`union` 是一种数据结构，它就像一个黑盒子，需要一把钥匙（点运算符）才能“进入”`union` 数据结构内部。于是，你掏出这把钥匙，打开 `union` 的大门，走了进去。你看到了什么？你看到了一个名为 `testID` 的 `int` 类型变量，以及另一个名为 `testServicePeople` 的黑盒子。你也知道，你需要另一把不同的钥匙（另一个点运算符）才能进入 `testServicePeople` 结构内部。因此，要想对 `testServicePeople` 结构的内容进行任何有意义的操作，就意味着你需要两套钥匙（点运算符）才能获取被两个黑盒子遮蔽的数据。这就是为什么会有两个点运算符——你需要同时进入 `myUnion` 和 `testServicePeople` 这两个数据结构内部，才能查看名为 `ID` 的结构成员。

实际上，一个语句中可以使用的“盒中盒”层级数量并没有限制。许多年前，我曾处理过一个（设计糟糕的）数据库结构，它需要 13 个点操作才能获取到我需要的数据。尽管这是一个极端（RDC）案例，但当你看到语句中有一堆点运算符时，也不必惊慌失措。只需牢记黑盒子的概念，并留意你每把钥匙（点运算符）进入的是哪个位置，那么理解起来就不会有任何困难。

最后，调用 `DataDump()` 函数来显示刚刚读取的数据。代码清单 10-10 展示了相关代码。

***代码清单 10-10.** `DataDump()` 的源代码*

`/*****`
`  目的：将参数中存储的数据发送到串口监视器`
`  参数列表：`
`    struct servicePeople temp    // 要显示的数据`
`  返回值：`
`    void`
`*****/`
`void DataDump(struct servicePeople temp)`
`{`

`    Serial.println();`
`    Serial.print("ID = ");`
`    Serial.print(temp.ID);`
`    Serial.print("  Name = ");`
`    Serial.println(temp.Name);`
`    Serial.print("  PW = ");`
`    Serial.print(temp.PW);`
`    Serial.print("  Phone = ");`
`    Serial.println(temp.Phone);`
`}`

如你所见，`DataDump()` 函数所做的全部工作，就是将刚刚从 EEPROM 存储器中读取的 `myUnion.testServicePeople` 结构的内容发送出去。在实际应用中，`myPeople[]` 数据会用于某种形式的额外处理，而不仅仅是转储到串行设备。不过，这个程序确实展示了如何使用 EEPROM 存储器来存储需要非易失性存储的数据。程序的运行示例见图 10-7。

![images](img/9781430244760_Fig10-07.jpg)

***图 10-7.** EEPROM 程序运行示例*

尽管 EEPROM 提供了一种在断电时持久化数据的方法，但你的开发板上有限的 EEPROM 存储器容量可能不足以满足你的需求。如果是这样，还有哪些其他选择呢？

### 其他存储替代方案

有几种方法可以增加 Arduino 兼容板可用的数据存储容量。例如，数据记录是微控制器的常见用途，但如果要存储大量数据，Arduino 很可能需要一些额外的帮助。

#### 扩展板

一种廉价的替代方案是给你的微控制器板添加一个 EEPROM 扩展板。*扩展板* 是一种可以附加到微控制器板上的额外电路板，可以直接连接，也可以通过线缆连接。有几家公司提供使用 I2C 线库与主微控制器板通信的 EEPROM 扩展板。小型 32K EEPROM 扩展板的价格不到 10 美元，而 256K EEPROM 扩展板的价格则不到 20 美元。快速上网搜索一下，你应该能找到几种选择。（可以在 [`http://www.dfrobot.com/wiki/index.php?title=EEPROM_Data_Storage_Module_For_Arduino_(SKU:DFR0117)`](http://www.dfrobot.com/wiki/index.php?title=EEPROM_Data_Storage_Module_For_Arduino_(SKU:DFR0117)) 找到一个小型 32K EEPROM 模块以及一些用于它的 Arduino C 代码。）

另一种替代方案是使用安全数字（SD）卡。图 10-8 展示了一个示例。图 10-8 显示，与圆珠笔相比，这个扩展板相当小巧。

![images](img/9781430244760_Fig10-08.jpg)

***图 10-8.** SD 卡和扩展板*

图 10-9 展示了同一张 SD 卡插入扩展板，并且扩展板“堆叠”在 Arduino 微控制器板上的情形。

![images](img/9781430244760_Fig10-09.jpg)

***图 10-9.** 堆叠的 SD 扩展板和主板。（扩展板和微控制器板由 Seeed Studio 提供。）*

这种堆叠之所以容易实现，是因为供应商提供的 Arduino 兼容板的引脚与微控制器板能够正确对齐。图 10-10 展示了 图 10-9 中 SD 扩展板的引脚，但这是从扩展板底部拍摄的。

![images](img/9781430244760_Fig10-10.jpg)

***图 10-10.** SD 扩展板的引脚。（照片由 Seeed Studio 提供。）*

请注意，SD 扩展板上的引脚穿过电路板，连接到引脚正上方的排针。这允许将另一个扩展板堆叠到这个扩展板上。这使得增加微控制器板的功能变得非常容易。

使用 SD 扩展板可以显著增加系统的可用存储容量——可达千兆字节级别。图 10-8 和 10-9 中展示的扩展板同时支持 SD 卡和 Micro SD 卡，并具有 UART、I2C 和 SPI 接口，以增加灵活性。该供应商还提供了一个格式化程序（FAT 16 或 FAT32）和可下载的示例代码。尽管功能如此丰富，这款扩展板的售价却不到 15 美元。由于 SD 存储介质易于移除，如果需要，可以在普通 PC 上进行后续数据处理。

#### 安全数字存储的其他用途

你可能会想到成百上千个能从额外存储中受益的项目。虽然增加 EEPROM 是一种方法，但添加 SD 扩展板则提供了可移动存储的灵活性。图 10-11 展示了一个安装在微控制器板上的 GPS 扩展板。那根连接着“焦糖色”物体的线是 GPS 天线。

![images](img/9781430244760_Fig10-11.jpg)

***图 10-11.** GPS 扩展板。（GPS 扩展板由 Libelium 提供。）*

可以将 SD 扩展板和 GPS 扩展板叠放在一起，加上一块 9V 电池，然后在你开车在城里转悠时记录 GPS 数据。图 10-12 展示了使用 Libelium 软件的输出结果。（Arduino 1.0 IDE 的库尚不可用，因此该软件是使用 22 Arduino IDE 编译的。新的 Libelium 库在你阅读本文时可能已经可用。）

![images](img/9781430244760_Fig10-12.jpg)

***图 10-12.** 通过串行链路查看的 GPS 扩展板数据*

不过，你也可以将 TinyGPS 库（[`http://arduiniana.org/libraries/TinyGPS/`](http://arduiniana.org/libraries/TinyGPS/)）与 Arduino 1.0 IDE 一起使用。图 10-13 展示了该软件的输出结果。

![images](img/9781430244760_Fig10-13.jpg)

***图 10-13.** 使用 TinyGPS 库的 GPS 数据*

根据你选择的 GPS 采样率以及写入 SD 卡的数据，你实际上可以在街道地图上绘制出你在记录 GPS 数据时去过的地方。如果你曾经想知道你十几岁的儿子借走家用车时到底去了哪里，这或许就是答案！快速上网搜索一下，可能会找到大量关于 Arduino 扩展板的创意，包括这里展示的 GPS 扩展板。（搜索“GPS tracking”时，会出现超过 10,000 个 YouTube 视频。）



### 本章小结

在本章中，你学习了如何使用 `struct` 关键字组织不同类型的数据。你还了解了 `union` 如何在程序中用作小型缓冲区，以及它如何为你节省几个字节的内存。你学习了如何读写 EEPROM。尽管 EEPROM 存储器存在一些缺点，例如访问速度相对较慢且寿命有限，但它是一种存储配置数据或不常更改数据的有效方式。最后，你了解了扩展板如何用于扩展单片机主板的功能，无论是存储方面（例如 SD 卡扩展板）还是功能方面（例如 GPS 扩展板）。请始终牢记，每当你希望单片机主板拥有更多资源（如内存）或希望它能实现某项功能（某些附加特性）时，只需在网上稍作搜索，很可能就会找到能帮你解决问题的扩展板。

### 练习题

> 1.  在清单 10-2 中，断言函数调用后 `yourServicePeople.Phone` 保持不变。这是真的吗？请证明。
> 2.  在讨论结构体数组的部分，你看到了如下定义：
> 3.  清单 10-4 中的代码调用了 `WriteOneRecord()` 10 次，尽管数组中只有 4 个元素包含有效数据。你如何避免这些冗余调用？
> 4.  图 10-7 中显示的电话号码非常糟糕。你会如何改进它？
> 5.  什么是扩展板？

