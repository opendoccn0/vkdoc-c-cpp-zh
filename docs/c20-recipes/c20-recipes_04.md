# 5. 类

类是使 C++ 区别于 C 语言的语言特性。将类引入 C++ 使其能够用于采用面向对象编程（OOP）范式设计的程序。OOP 迅速成为全球范围内用于构建复杂应用程序的主要软件工程实践。如今，你可以在大多数主流语言（包括 Java、C# 和 Objective-C）中找到对类的支持。

## 方案 5-1. 定义类

### 问题

你的程序设计需要用到对象，并且你需要在程序中能够定义类。

### 解决方案

C++ 提供了 `class` 关键字和语法来创建类定义。

### 工作原理

C++ 中使用 `class` 关键字来创建类定义。该关键字后跟类名，然后是类的主体。你可能会注意到它们看起来与*结构体*相似；然而，类提供了许多结构体所不具备的特性。代码清单 5-1 展示了一个类定义。

```
class Vehicle
{
};
代码清单 5-1
一个类定义
```

代码清单 5-1 中的 `Vehicle` 类定义告诉编译器，它应将单词 `Vehicle` 识别为一个类型。这意味着代码现在可以创建 `Vehicle` 类型的变量。将类对象视为一个名词（人、地点或事物）。代码清单 5-2 展示了其实际应用。

```
class Vehicle
{
};
int main(int argc, char* argv[])
{
Vehicle myVehicle;
return 0;
}
代码清单 5-2
创建一个 Vehicle 变量
```

像这样创建一个变量会导致你的程序创建一个*对象*。在使用类时的常用术语中，类定义本身被称为*类*。类的变量被称为*对象*，因此你可以拥有同一个类的多个对象。从类创建对象的过程被称为*实例化*一个类。正如我们接下来将看到的，这些“名词”具有属性，例如颜色或大小，或者一个车辆可能具有“车门数量”、“发动机排量”、“车轮数量”等等。请注意，Visual Studio 和其他一些编译器可能会针对“未引用的局部变量”或类似情况生成警告。

## 方案 5-2. 向类添加数据

### 问题

你希望能够将数据存储在类中。

### 解决方案

C++ 允许类包含变量。每个对象都拥有自己独特的变量，并且可以存储自己的值。

### 工作原理

C++ 有*成员变量*的概念：一个存在于类定义中的变量。从类定义实例化出的每个对象都会获得该变量的一个副本。代码清单 5-3 展示了一个包含单个成员变量的类。

```
#include 
class Vehicle
{
public:
uint32_t m_NumberOfWheels;
};
代码清单 5-3
带有一个成员变量的 Vehicle 类
```

`Vehicle` 类包含一个 `uint32_t` 变量，用于存储车辆的车轮数量。代码清单 5-4 展示了如何设置此值并打印它。

```
#include 
#include 
using namespace std;
class Vehicle
{
public:
uint32_t m_NumberOfWheels;
};
int main(int argc, char* argv[])
{
Vehicle myCar;
myCar.m_NumberOfWheels = 4;
cout << "Number of wheels: " << myCar.m_NumberOfWheels << endl;
return 0;
}
代码清单 5-4
访问成员变量
```

代码清单 5-4 展示了你可以使用点（`.`）运算符来访问对象上的成员变量。该运算符在代码中使用了两次：一次用于将 `m_NumberOfWheels` 的值设置为 4，另一次用于检索该值并打印它。代码清单 5-5 添加了该类的另一个实例，以展示不同对象可以在其成员中存储不同的值。

```
#include 
#include 
using namespace std;
class Vehicle
{
public:
uint32_t m_NumberOfWheels;
};
int main(int argc, char* argv[])
{
Vehicle myCar;
myCar.m_NumberOfWheels = 4;
cout << "Number of wheels: " << myCar.m_NumberOfWheels << endl;
Vehicle myMotorcycle;
myMotorcycle.m_NumberOfWheels = 2;
cout << "Number of wheels: " << myMotorcycle.m_NumberOfWheels << endl;
return 0;
}
代码清单 5-5
添加第二个对象
```

代码清单 5-5 添加了第二个对象，并将其命名为 `myMotorcycle`。该类的这个实例将其 `m_NumberOfWheels` 变量设置为 2。你可以在图 5-1 中看到不同的输出值。

![../images/326982_2_En_5_Chapter/326982_2_En_5_Fig1_HTML.jpg](img/326982_2_En_5_Fig1_HTML.jpg)

图 5-1

代码清单 5-5 生成的输出

## 方案 5-3. 添加方法

### 问题

你需要能够在类上执行可重复的任务。

### 解决方案

C++ 允许程序员向类添加函数。这些函数被称为*成员方法*，并且可以访问类的成员变量。



### 工作原理

只需向类中添加一个函数，即可为其添加成员方法。添加的任何函数都可以使用属于该类的成员变量。清单 5-6 展示了两个成员方法的实际应用。*Set* 和 *Get* 成员方法的命名方式如下：“setter”将值放入可能无法从公共接口访问的变量中，以保护数据的完整性或确保其有效。“getter”从类中获取一个值并将其返回给公共接口。你不必非要这样命名，但这样做有助于提高可读性。请注意，该示例并未强制保证任何数据的完整性。我们将在后续示例中对此进行扩展。

```
#include 
class Vehicle
{
public:
uint32_t m_NumberOfWheels;
void SetNumberOfWheels(uint32_t numberOfWheels)
{
m_NumberOfWheels = numberOfWheels;
}
uint32_t GetNumberOfWheels()
{
return m_NumberOfWheels;
}
};
清单 5-6
向类中添加成员方法
```

清单 5-6 中所示的 `Vehicle` 类包含两个成员方法：`SetNumberOfWheels` 接受一个参数，用于设置成员变量 `m_NumberOfWheels`；`GetNumberOfWheels` 用于检索 `m_NumberOfWheels` 的值。清单 5-7 使用了这些方法。

```
#include 
#include 
using namespace std;
class Vehicle
{
private:
uint32_t m_NumberOfWheels;
public:
void SetNumberOfWheels(uint32_t numberOfWheels)
{
m_NumberOfWheels = numberOfWheels;
}
uint32_t GetNumberOfWheels()
{
return m_NumberOfWheels;
}
};
int main(int argc, char* argv[])
{
Vehicle myCar;
myCar.SetNumberOfWheels(4);
cout << "Number of wheels: " << myCar.GetNumberOfWheels() << endl;
Vehicle myMotorcycle;
myMotorcycle.SetNumberOfWheels(2);
cout << "Number of wheels: " << myMotorcycle.GetNumberOfWheels() << endl;
return 0;
}
清单 5-7
使用 Vehicle 类中的成员方法
```

在清单 5-7 中，成员方法用于修改和检索 `m_NumberOfWheels` 成员变量的值。此代码生成的输出如图 5-2 所示。

![../images/326982_2_En_5_Chapter/326982_2_En_5_Fig2_HTML.jpg](img/326982_2_En_5_Fig2_HTML.jpg)

图 5-2

清单 5-7 中代码生成的输出

## 方案 5-4：使用访问修饰符

### 问题

将所有成员变量暴露给调用代码可能会导致一些问题，包括高耦合度和更高的维护成本。

### 解决方案

使用 C++ 的访问修饰符来利用封装特性，并对调用代码隐藏类的实现。

### 工作原理

C++ 提供了访问修饰符，允许你控制代码是否可以访问内部的成员变量和方法。清单 5-8 展示了如何使用 `private` 访问修饰符来限制对变量的访问，以及如何使用 `public` 访问说明符来提供间接访问该成员的方法。

```
#include 
class Vehicle
{
private:
uint32_t m_NumberOfWheels;
public:
void SetNumberOfWheels(uint32_t numberOfWheels)
{
m_NumberOfWheels = numberOfWheels;
}
uint32_t GetNumberOfWheels()
{
return m_NumberOfWheels;
}
};
清单 5-8
使用 public 和 private 访问修饰符
```

要使用访问修饰符，请在类中插入关键字，后跟一个冒号。一旦调用，该访问修饰符将应用于其后的所有成员变量和方法，直到指定另一个访问修饰符为止。在清单 5-8 中，这意味着 `m_NumberOfWheels` 变量是私有的，而 `SetNumberOfWheels` 和 `GetNumberOfWheels` 成员方法是公有的。

如果你试图在调用代码中直接访问 `m_NumberOfWheels`，编译器会给出访问错误。相反，你必须通过成员方法来访问该变量。清单 5-9 展示了一个包含私有成员变量的工作示例。

```
#include 
#include 
using namespace std;
class Vehicle
{
private:
uint32_t m_NumberOfWheels;
public:
void SetNumberOfWheels(uint32_t numberOfWheels)
{
m_NumberOfWheels = numberOfWheels;
}
uint32_t GetNumberOfWheels()
{
return m_NumberOfWheels;
}
};
int main(int argc, char* argv[])
{
Vehicle myCar;
// myCar.m_NumberOfWheels = 4; -访问错误
myCar.SetNumberOfWheels(4);
cout << "Number of wheels: " << myCar.GetNumberOfWheels() << endl;
Vehicle myMotorcycle;
myMotorcycle.SetNumberOfWheels(2);
cout << "Number of wheels: " << myMotorcycle.GetNumberOfWheels() << endl;
return 0;
}
清单 5-9
使用访问修饰符
```

通过取消注释清单 5-9 中的粗体行，你可以看到编译器生成的错误。以这种方式封装数据，允许你在以后更改实现，而不会影响代码的其余部分。清单 5-10 更新了清单 5-9 中的代码，使用了一种完全不同的方法来计算车辆的车轮数量。

```
#include 
#include 
#include 
using namespace std;
class Wheel
{
};
class Vehicle
{
private:
using Wheels = vector;
Wheels m_Wheels;
public:
void SetNumberOfWheels(uint32_t numberOfWheels)
{
m_Wheels.clear();
for (uint32_t i = 0; i < numberOfWheels; ++i)
{
m_Wheels.push_back({});
}
}
uint32_t GetNumberOfWheels()
{
return m_Wheels.size();
}
};
int main(int argc, char* argv[])
{
Vehicle myCar;
myCar.SetNumberOfWheels(4);
cout << "Number of wheels: " << myCar.GetNumberOfWheels() << endl;
Vehicle myMotorcycle;
myMotorcycle.SetNumberOfWheels(2);
cout << "Number of wheels: " << myMotorcycle.GetNumberOfWheels() << endl;
return 0;
}
清单 5-10
修改 Vehicle 类的实现
```

比较清单 5-9 和清单 5-10 中的 `Vehicle` 类，可以发现 `SetNumberOfWheels` 和 `GetNumberOfWheels` 的实现完全不同。清单 5-10 中的类没有将值存储在 `uint32_t` 成员中；而是存储了一个 `Wheel` 对象的 `vector`。`SetNumberOfWheels` 方法根据其 `numberOfWheels` 参数提供的数量，向 `vector` 中添加一个新的 `Wheel` 实例。`GetNumberOfWheels` 方法返回 `vector` 的大小。两个清单中的 `main` 函数完全相同，执行代码生成的输出也相同。

## 方案 5-5：初始化类成员变量

### 问题

未初始化的变量可能导致未定义的程序行为。

### 解决方案

C++ 类可以在实例化时初始化其成员变量，并为用户提供的值提供构造函数方法。

### 工作原理



#### 统一初始化

C++ 中的类可以使用统一初始化，在实例化时为类成员提供默认值。统一初始化允许你在初始化内置类型或从类创建的对象时使用通用的语法。C++ 使用花括号语法来支持这种初始化形式。代码清单 5-11 展示了一个以这种方式初始化成员变量的类。

```
#include 
class Vehicle
{
private:
uint32_t m_NumberOfWheels{};
public:
uint32 GetNumberOfWheels()
{
return m_NumberOfWheels;
}
};
代码清单 5-11
初始化类成员变量
```

在代码清单 5-11 中，类的 `m_NumberOfWheels` 成员使用统一初始化进行初始化。这是通过在名称后使用花括号实现的。初始化器没有提供任何值，这会导致编译器将该值初始化为 0。代码清单 5-12 展示了这个类在上下文中的使用。

```
#include 
#include 
using namespace std;
class Vehicle
{
private:
uint32_t m_NumberOfWheels{};
public:
uint32_t GetNumberOfWheels()
{
return m_NumberOfWheels;
}
};
int main(int argc, char* argv[])
{
Vehicle myCar;
cout << "Number of wheels: " << myCar.GetNumberOfWheels() << endl;
Vehicle myMotorcycle;
cout << "Number of wheels: " << myMotorcycle.GetNumberOfWheels() << endl;
return 0;
}
代码清单 5-12
使用 Vehicle 类
```

图 5-3 显示了此代码生成的输出。

![../images/326982_2_En_5_Chapter/326982_2_En_5_Fig3_HTML.jpg](img/326982_2_En_5_Fig3_HTML.jpg)

图 5-3

代码清单 5-12 中代码生成的输出

图 5-3 显示每个类的输出都为 0。这比未初始化数据的代码有所改进，如图 5-4 所示。

![../images/326982_2_En_5_Chapter/326982_2_En_5_Fig4_HTML.jpg](img/326982_2_En_5_Fig4_HTML.jpg)

图 5-4

未初始化其成员变量的程序生成的输出

#### 使用构造函数

图 5-3 表示的情况比图 5-4 更好，但两者都不理想。你确实希望代码清单 5-12 中的 `myCar` 和 `myMotorcycle` 对象打印出不同的值。代码清单 5-13 添加了一个*显式*构造函数，以便你可以在实例化类时指定轮子数量。*默认*构造函数会自动为你创建，但如果你*显式*定义它们，你将能更好地控制在创建对象时发生的事情，正如你将看到的那样。

```
#include 
#include 
using namespace std;
class Vehicle
{
private:
uint32_t m_NumberOfWheels{};
public:
Vehicle(uint32_t numberOfWheels)
: m_NumberOfWheels{ numberOfWheels }
{
}
uint32_t GetNumberOfWheels()
{
return m_NumberOfWheels;
}
};
int main(int argc, char* argv[])
{
Vehicle myCar{ 4 };
cout << "Number of wheels: " << myCar.GetNumberOfWheels() << endl;
Vehicle myMotorcycle{ 2 };
cout << "Number of wheels: " << myMotorcycle.GetNumberOfWheels() << endl;
return 0;
}
代码清单 5-13
为类添加构造函数
```

代码清单 5-13 增加了在实例化时初始化 `Vehicle` 轮子数量的能力。这是通过向 `Vehicle` 类添加一个显式构造函数来实现的，该构造函数将轮子数量作为参数。使用显式构造函数让你可以依赖在对象创建时发生的函数调用。此函数用于确保类中包含的所有成员变量都已正确初始化。未初始化的数据是导致程序意外行为（如崩溃）的非常常见的原因。

`myCar` 和 `myMotorcycle` 对象以其轮子数量的不同值进行实例化。不幸的是，向类添加显式构造函数意味着你不能再构造此类的默认版本；在代码清单 5-13 中，你必须始终为轮子数量提供一个值。代码清单 5-14 通过向类添加一个显式默认运算符来克服此限制，以防没有提供值。

```
#include 
#include 
using namespace std;
class Vehicle
{
private:
uint32_t m_NumberOfWheels{};
public:
Vehicle() = default;
Vehicle(uint32_t numberOfWheels)
: m_NumberOfWheels{ numberOfWheels }
{
}
uint32_t GetNumberOfWheels()
{
return m_NumberOfWheels;
}
};
int main(int argc, char* argv[])
{
Vehicle myCar{ 4 };
cout << "Number of wheels: " << myCar.GetNumberOfWheels() << endl;
Vehicle myMotorcycle{ 2 };
cout << "Number of wheels: " << myMotorcycle.GetNumberOfWheels() << endl;
Vehicle noWheels;
cout << "Number of wheels: " << noWheels.GetNumberOfWheels() << endl;
return 0;
}
代码清单 5-14
默认构造函数
```

代码清单 5-14 中的 `Vehicle` 类包含一个显式的 `default` 构造函数。`default` 关键字与 `equals` 运算符一起使用，以告知编译器你想为此类添加一个 `default` 构造函数。得益于 `m_NumberOfWheels` 变量的统一初始化，你可以创建一个 `noWheels` 类的实例，其 `m_NumberOfWheels` 变量中包含 0。图 5-5 显示了此代码生成的输出。

![../images/326982_2_En_5_Chapter/326982_2_En_5_Fig5_HTML.jpg](img/326982_2_En_5_Fig5_HTML.jpg)

图 5-5

代码清单 5-14 生成的输出，显示 `noWheels` 类中的 0

## 方案 5-6：清理类

### 问题

某些类要求在其对象被销毁时清理其成员。

### 解决方案

C++ 提供了*析构函数*，可以将其添加到类中，允许在类被销毁时执行代码。



### 工作原理

在 C++ 中，你可以使用 `~` 语法（“波浪号”）为类添加一个特殊的*析构函数*。清单 5-15 展示了如何实现这一点。

```
#include 
#include 
using namespace std;
class Vehicle
{
private:
string m_Name;
uint32_t m_NumberOfWheels{};
public:
Vehicle() = default;
Vehicle(string name, uint32_t numberOfWheels)
: m_Name{ name }
, m_NumberOfWheels{ numberOfWheels }
{
}
~Vehicle()
{
cout << m_Name << " is being destroyed!" << endl;
}
uint32_t GetNumberOfWheels()
{
return m_NumberOfWheels;
}
};
清单 5-15
为类添加析构函数
```

清单 5-15 中的 `Vehicle` 类包含一个*析构函数*。这个*析构函数*只是打印出正在被销毁的对象名称。构造函数可以用对象名称进行初始化，而 `Vehicle` 的默认构造函数会自动调用 `string` 类的默认构造函数。清单 5-16 展示了如何在实际中使用这个类。

```
#include 
#include 
#include 
using namespace std;
class Vehicle
{
private:
string m_Name;
uint32_t m_NumberOfWheels{};
public:
Vehicle() = default;
Vehicle(string name, uint32_t numberOfWheels)
: m_Name{ name }
, m_NumberOfWheels{ numberOfWheels }
{
}
~Vehicle()
{
cout << m_Name << " is being destroyed!" << endl;
}
uint32_t GetNumberOfWheels()
{
return m_NumberOfWheels;
}
};
int main(int argc, char* argv[])
{
Vehicle myCar{ "myCar", 4 };
cout << "Number of wheels: " << myCar.GetNumberOfWheels() << endl;
Vehicle myMotorcycle{ "myMotorcycle", 2 };
cout << "Number of wheels: " << myMotorcycle.GetNumberOfWheels() << endl;
Vehicle noWheels;
cout << "Number of wheels: " << noWheels.GetNumberOfWheels() << endl;
return 0;
}
清单 5-16
使用带析构函数的类
```

从清单 5-16 的 main 函数中可以看出，你无需添加任何特殊代码来调用类的*析构函数*。当对象*超出作用域*时，*析构函数*会被自动调用。在这个例子中，对 `Vehicle` 对象的析构函数的调用发生在 `return` 之后。图 5-6 展示了该程序的输出，以证明*析构函数*代码已被执行。

![../images/326982_2_En_5_Chapter/326982_2_En_5_Fig6_HTML.jpg](img/326982_2_En_5_Fig6_HTML.jpg)

图 5-6

清单 5-16 生成的输出，显示析构函数已被执行

注意这些*析构函数*被调用的顺序非常重要。`Vehicle` 对象被销毁的顺序与它们被创建的顺序相反。如果你有依赖于正确创建和销毁顺序的资源，这一点至关重要。

如果你没有定义自己的*析构函数*，编译器会隐式地创建一个默认的*析构函数*。你也可以使用清单 5-17 所示的代码显式地定义一个*析构函数*。

```
#include 
class Vehicle
{
private:
uint32_t m_NumberOfWheels{};
public:
Vehicle() = default;
Vehicle(uint32_t numberOfWheels)
: m_NumberOfWheels{ numberOfWheels }
{
}
~Vehicle() = default;
uint32_t GetNumberOfWheels()
{
return m_NumberOfWheels;
}
};
清单 5-17
显式定义析构函数
```

始终显式地声明默认构造函数和析构函数被认为是一种良好的实践。这样做可以消除代码中的任何歧义，并让其他程序员知道你认可默认行为。省略这些代码可能会让别人认为你忽略了它们。

## 食谱 5-7：复制类

### 问题

你希望确保以正确的方式将数据从一个对象复制到另一个对象。

### 解决方案

C++ 提供了复制构造函数和赋值运算符，你可以使用它们为类添加在发生复制时执行的代码。

### 工作原理

在 C++ 中，你可以在多种场景下复制对象。当你将一个对象传递给另一个同类型对象的构造函数时，该对象会被复制。当你将一个对象赋值给另一个对象时，该对象也会被复制。通过值将对象传递给函数或方法也会导致复制操作的发生。

#### 隐式与默认的复制构造函数和赋值运算符

C++ 类通过复制构造函数和赋值运算符支持这些操作。清单 5-18 展示了在 main 方法中调用这些方法的默认版本。

```
#include 
#include 
#include 
using namespace std;
class Vehicle
{
private:
string m_Name;
uint32_t m_NumberOfWheels{};
public:
Vehicle() = default;
Vehicle(string name, uint32_t numberOfWheels)
: m_Name{ name }
, m_NumberOfWheels{ numberOfWheels }
{
}
~Vehicle()
{
cout << m_Name << " at " << this << " is being destroyed!" << endl;
}
uint32_t GetNumberOfWheels()
{
return m_NumberOfWheels;
}
};
int main(int argc, char* argv[])
{
Vehicle myCar{ "myCar", 4 };
cout << "Number of wheels: " << myCar.GetNumberOfWheels() << endl;
Vehicle myMotorcycle{ "myMotorcycle", 2 };
cout << "Number of wheels: " << myMotorcycle.GetNumberOfWheels() << endl;
Vehicle myCopiedCar{ myCar };
cout << "Number of wheels: " << myCopiedCar.GetNumberOfWheels() << endl;
Vehicle mySecondCopy;
mySecondCopy = myCopiedCar;
cout << "Number of wheels: " << mySecondCopy.GetNumberOfWheels() << endl;
return 0;
}
清单 5-18
使用复制构造函数和赋值运算符
```

`myCopiedCar` 变量是通过复制构造函数构造的。这是通过将另一个同类型对象传递给 `myCopiedCar` 的花括号初始化器来实现的。`mySecondCopy` 变量是通过默认构造函数构造的。因此，该对象被初始化为空名称和轮子数量 0。然后代码使用 `myCopiedCar` 对 `mySecondCopy` 进行赋值。你可以在图 5-7 中看到这些操作的结果。

![../images/326982_2_En_5_Chapter/326982_2_En_5_Fig7_HTML.jpg](img/326982_2_En_5_Fig7_HTML.jpg)

图 5-7

清单 5-18 生成的输出

正如预期的那样，你有三个名为 `myCar` 的对象，每个都有四个轮子。当*析构函数*打印每个对象在内存中的地址时，你可以看到这些不同的对象。

#### 显式复制构造函数和赋值运算符

清单 5-18 中的代码利用了隐式的复制构造函数和赋值运算符。当 C++ 编译器遇到会使用这些函数的代码时，它会自动将它们添加到你的类中。清单 5-19 展示了如何显式地创建这些函数。

```
#include 
#include 
#include 
using namespace std;
class Vehicle
{
private:
string m_Name;
uint32_t m_NumberOfWheels{};
public:
Vehicle() = default;
Vehicle(string name, uint32_t numberOfWheels)
: m_Name{ name }
, m_NumberOfWheels{ numberOfWheels }
{
}
~Vehicle()
{
cout << m_Name << " at " << this << " is being destroyed!" << endl;
}
Vehicle(const Vehicle& other) = default;
Vehicle& operator=(const Vehicle& other) = default;
uint32_t GetNumberOfWheels()
{
return m_NumberOfWheels;
}
};
清单 5-19
显式创建复制构造函数和赋值运算符
```

复制构造函数的签名类似于普通构造函数。它是一个没有返回类型的方法；然而，复制构造函数接受一个对同类型对象的常量引用作为参数。赋值运算符使用运算符重载来重载类的 `=` 算术运算符，当语句右侧是另一个同类型对象时（例如 `someVehicle = someOtherVehicle`）生效。`default` 关键字再次派上用场，让你能够向其他程序员传达你认可默认操作的信息。



#### 禁止拷贝与赋值

有时你会创建一些类，在这些类中你绝对不希望使用拷贝构造函数和赋值运算符。C++ 为此提供了 `delete` 关键字。清单 5-20 展示了如何实现这一点。

```
#include 
#include 
#include 
using namespace std;
class Vehicle
{
private:
string m_Name;
uint32_t m_NumberOfWheels{};
public:
Vehicle() = default;
Vehicle(string name, uint32_t numberOfWheels)
: m_Name{ name }
, m_NumberOfWheels{ numberOfWheels }
{
}
~Vehicle()
{
cout << m_Name << " at " << this << " is being destroyed!" << endl;
}
Vehicle(const Vehicle& other) = delete;
Vehicle& operator=(const Vehicle& other) = delete;
uint32_t GetNumberOfWheels()
{
return m_NumberOfWheels;
}
};
int main(int argc, char* argv[])
{
Vehicle myCar{ "myCar", 4 };
cout << "Number of wheels: " << myCar.GetNumberOfWheels() << endl;
Vehicle myMotorcycle{ "myMotorcycle", 2 };
cout << "Number of wheels: " << myMotorcycle.GetNumberOfWheels() << endl;
Vehicle myCopiedCar{ myCar };
cout << "Number of wheels: " << myCopiedCar.GetNumberOfWheels() << endl;
Vehicle mySecondCopy;
mySecondCopy = myCopiedCar;
cout << "Number of wheels: " << mySecondCopy.GetNumberOfWheels() << endl;
return 0;
}
清单 5-20
禁止拷贝与赋值
```

`delete` 关键字用于替代 `default`，以告知编译器你不希望拷贝和赋值操作对类可用。***main 函数中的代码将无法再编译和运行***。



#### 自定义拷贝构造函数与赋值运算符

除了使用这些操作的默认版本外，还可以提供自定义版本。这需要在类定义中使用相同的方法签名，但提供方法体来替代默认的赋值行为。

在现代 C++ 中，重载这些运算符的场景通常非常有限；但了解一个绝对需要这样做的场景至关重要。

默认的拷贝和赋值操作执行的是*浅拷贝*。它们会对对象的每个成员调用赋值运算符，并从传入的类中赋值。当你有一个手动管理资源（如内存）的类时，浅拷贝会导致两个类中的指针指向内存中的同一地址。如果该内存在类的析构函数中被释放，就会导致一个对象指向已被另一个对象释放的内存。在这种情况下，程序很可能会崩溃或出现其他奇怪的行为。清单 5-21 展示了一个可能发生这种情况的示例。

注意

清单 5-21 中的代码是特意构造的，旨在创建一个本应使用 STL string 类来更好解决的问题场景。此代码仅作为易于理解的示例，说明问题可能如何出现。

```
#include 
#include 
#include 
using namespace std;
class Vehicle
{
private:
char* m_Name{};
uint32_t m_NumberOfWheels{};
public:
Vehicle() = default;
Vehicle(const char* name, uint32_t numberOfWheels)
: m_NumberOfWheels{ numberOfWheels }
{
const uint32_t length = strlen(name) + 1; // 为空终止符预留空间
m_Name = new char[length]{};
strcpy(m_Name, name);  // 如果使用 VS 2019 请注意警告
}
~Vehicle()
{
delete m_Name;
m_Name = nullptr;
}
Vehicle(const Vehicle& other) = default;
Vehicle& operator=(const Vehicle& other) = default;
char* GetName()
{
return m_Name;
}
uint32_t GetNumberOfWheels()
{
return m_NumberOfWheels;
}
};
int main(int argc, char* argv[])
{
Vehicle myAssignedCar;
{
Vehicle myCar{ "myCar", 4 };
cout << "Vehicle name: " << myCar.GetName() << endl;
myAssignedCar = myCar;
cout << "Vehicle name: " << myAssignedCar.GetName() << endl;
}
cout << "Vehicle name: " << myAssignedCar.GetName() << endl;
return 0;
}
清单 5-21
浅拷贝 C 风格字符串成员
```

清单 5-21 中的 `main` 函数创建了两个 `Vehicle` 类的实例。第二个实例是在一个代码块中创建的。当该代码块结束且对象超出作用域时，`myCar` 对象会被析构。这是一个问题，因为代码块的最后一行调用了赋值运算符，并对类成员进行了浅拷贝。在此之后，`myCar` 和 `myAssignedCar` 对象的 `m_Name` 变量指向了相同的内存地址。在代码尝试打印 `myAssignedCar` 的名称之前，该内存已在 `myCar` 的析构函数中被释放。你可以在图 5-8 中看到此错误的结果。

![../images/326982_2_En_5_Chapter/326982_2_En_5_Fig8_HTML.jpg](img/326982_2_En_5_Fig8_HTML.jpg)

图 5-8

显示对象销毁前浅拷贝导致错误的输出

图 5-8 证明了浅拷贝会给代码带来危险情况。一旦 `myCar` 变量被销毁，`myAssignedCar` 中 `m_Name` 变量所指向的内存就不再有效。清单 5-22 通过提供执行类***深拷贝***的拷贝构造函数和赋值运算符解决了这个问题。它实际上复制了数据，而不是指向一个地址。

```
#include 
#include 
#include 
using namespace std;
class Vehicle
{
private:
char* m_Name{};
uint32_t m_NumberOfWheels{};
public:
Vehicle() = default;
Vehicle(const char* name, uint32_t numberOfWheels)
: m_NumberOfWheels{ numberOfWheels }
{
const uint32_t length = strlen(name) + 1; // 为空终止符预留空间
m_Name = new char[length]{};
strcpy(m_Name, name);  // 使用 Visual Studio 时此行会生成警告
}
~Vehicle()
{
delete m_Name;
m_Name = nullptr;
}
Vehicle(const Vehicle& other)
{
const uint32_t length = strlen(other.m_Name) + 1; // 为空终止符预留空间
m_Name = new char[length]{};
strcpy(m_Name, other.m_Name);
m_NumberOfWheels = other.m_NumberOfWheels;
}
Vehicle& operator=(const Vehicle& other)
{
if (m_Name != nullptr)
{
delete m_Name;
}
const uint32_t length = strlen(other.m_Name) + 1; // 为空终止符预留空间
m_Name = new char[length]{};
strcpy(m_Name, other.m_Name);
m_NumberOfWheels = other.m_NumberOfWheels;
return *this;
}
char* GetName()
{
return m_Name;
}
uint32_t GetNumberOfWheels()
{
return m_NumberOfWheels;
}
};
int main(int argc, char* argv[])
{
Vehicle myAssignedCar;
{
Vehicle myCar{ "myCar", 4 };
cout << "Vehicle name: " << myCar.GetName() << endl;
myAssignedCar = myCar;
cout << "Vehicle name: " << myAssignedCar.GetName() << endl;
}
cout << "Vehicle name: " << myAssignedCar.GetName() << endl;
return 0;
}
清单 5-22
执行深拷贝
```

这次，代码提供了在拷贝或赋值发生时执行的方法。拷贝构造函数在通过拷贝旧对象创建新对象时被调用，因此你无需担心删除旧数据。另一方面，赋值运算符无法保证现有类之前不存在。你可以在赋值运算符中看到这一点的影响，它负责任地删除了为现有 `m_Name` 变量分配的内存。这些深拷贝的结果可以在图 5-9 中看到。

![../images/326982_2_En_5_Chapter/326982_2_En_5_Fig9_HTML.jpg](img/326982_2_En_5_Fig9_HTML.jpg)

图 5-9

使用深拷贝的结果

由于使用了深拷贝，输出现在是正确的。这为 `myAssignedCar` 变量提供了自己的 `name` 字符串副本，而不是仅仅将其指针指向与 `myCar` 类相同的地址。解决此问题的正确方法是使用 STL string 代替 C 风格字符串，但如果你将来需要编写可能指向相同动态分配内存或栈内存的类，这个示例仍然有效。

## 配方 5-8：使用*移动*语义优化代码

### 问题

你的代码运行缓慢，你认为问题是由拷贝临时对象引起的。

### 解决方案

C++ 通过移动构造函数和移动赋值运算符的形式提供了对移动语义的支持。



### 工作原理

清单 5-23 中的代码对对象执行了深拷贝，以避免出现另一个对象指向无效内存地址的情况。

```
#include 
#include 
#include 
using namespace std;
class Vehicle
{
private:
char* m_Name{};
uint32_t m_NumberOfWheels{};
public:
Vehicle() = default;
Vehicle(const char* name, uint32_t numberOfWheels)
: m_NumberOfWheels{ numberOfWheels }
{
const uint32_t length = strlen(name) + 1; // 为空终止符分配空间
m_Name = new char[length]{};
strcpy(m_Name, name);  // 若使用 Visual Studio 则会生成警告
}
~Vehicle()
{
delete m_Name;
m_Name = nullptr;
}
Vehicle(const Vehicle& other)
{
const uint32_t length = strlen(other.m_Name) + 1; // 为空终止符分配空间
m_Name = new char[length]{};
strcpy(m_Name, other.m_Name);
m_NumberOfWheels = other.m_NumberOfWheels;
}
Vehicle& operator=(const Vehicle& other)
{
if (m_Name != nullptr)
{
delete m_Name;
}
const uint32_t length = strlen(other.m_Name) + 1; // 为空终止符分配空间
m_Name = new char[length]{};
strcpy(m_Name, other.m_Name);
m_NumberOfWheels = other.m_NumberOfWheels;
return *this;
}
char* GetName()
{
return m_Name;
}
uint32_t GetNumberOfWheels()
{
return m_NumberOfWheels;
}
};
int main(int argc, char* argv[])
{
Vehicle myAssignedCar;
{
Vehicle myCar{ "myCar", 4 };
cout << "Vehicle name: " << myCar.GetName() << endl;
myAssignedCar = myCar;
cout << "Vehicle name: " << myAssignedCar.GetName() << endl;
}
cout << "Vehicle name: " << myAssignedCar.GetName() << endl;
return 0;
}
清单 5-23
使用深拷贝避免无效指针
```

当你确定两个对象可能存活较长时间，但其中一个可能在另一个之前被销毁（这很可能导致程序崩溃）时，这是正确的解决方案。然而，有时你明确知道正在复制的源对象即将被销毁。C++ 允许你使用移动语义来优化此类情况。清单 5-24 为类添加了移动构造函数和移动赋值运算符，并使用 `move` 函数来调用它们。

```
#include 
#include 
#include 
using namespace std;
class Vehicle
{
private:
char* m_Name{};
uint32_t m_NumberOfWheels{};
public:
Vehicle() = default;
Vehicle(const char* name, uint32_t numberOfWheels)
: m_NumberOfWheels{ numberOfWheels }
{
const uint32_t length = strlen(name) + 1; // 为空终止符分配空间
m_Name = new char[length]{};
strcpy(m_Name, name);  // 若使用 Visual Studio 则会生成警告
}
~Vehicle()
{
if (m_Name != nullptr)
{
delete m_Name;
m_Name = nullptr;
}
}
Vehicle(const Vehicle& other)
{
const uint32_t length = strlen(other.m_Name) + 1; // 为空终止符分配空间
m_Name = new char[length]{};
strcpy(m_Name, other.m_Name);
m_NumberOfWheels = other.m_NumberOfWheels ;
}
Vehicle& operator=(const Vehicle& other)
{
if (m_Name != nullptr)
{
delete m_Name;
}
const uint32_t length = strlen(other.m_Name) + 1; // 为空终止符分配空间
m_Name = new char[length]{};
strcpy(m_Name, other.m_Name);
m_NumberOfWheels = other.m_NumberOfWheels;
return *this;
}
Vehicle(Vehicle&& other)
{
m_Name = other.m_Name;
other.m_Name = nullptr;
m_NumberOfWheels = other.m_NumberOfWheels;
}
Vehicle& operator=(Vehicle&& other)
{
if (m_Name != nullptr)
{
delete m_Name;
}
m_Name = other.m_Name;
other.m_Name = nullptr;
m_NumberOfWheels = other.m_NumberOfWheels;
return *this ;
}
char* GetName()
{
return m_Name;
}
uint32_t GetNumberOfWheels()
{
return m_NumberOfWheels;
}
};
int main(int argc, char* argv[])
{
Vehicle myAssignedCar;
{
Vehicle myCar{ "myCar", 4 };
cout << "Vehicle name: " << myCar.GetName() << endl;
myAssignedCar = move(myCar);
//cout << "Vehicle name: " << myCar.GetName() << endl;
cout << "Vehicle name: " << myAssignedCar.GetName() << endl;
}
cout << "Vehicle name: " << myAssignedCar.GetName() << endl;
return 0;
}
清单 5-24
移动构造函数和移动赋值运算符
```

*移动*语义的工作原理是提供以 `rvalue` 引用为参数的类方法。这些 `rvalue` 引用通过在参数类型上使用双与号运算符来表示。你可以使用 *move* 函数来调用 *移动* 操作；你可以在 `main` 函数中看到它的实际应用。

此处可以使用 `move` 函数，因为你明确知道 `myCar` 即将被销毁。移动赋值运算符被调用，指针地址被浅拷贝到 `myAssignedCar`。移动赋值运算符会释放对象可能已经为 `m_Name` 使用的内存。重要的是，它随后会复制 `other` 中的地址，然后将 `other.m_Name` 设置为 `nullptr`。将 `other` 对象的指针设置为 `nullptr` 可以防止该对象在其析构函数中删除该内存。在这种情况下，代码能够将 `m_Name` 的值从 `other` 移动到 `this`，而无需分配更多内存并在两者之间深拷贝这些值。最终结果是，你不能再使用 `myCar` 存储的 `m_Name` 值——清单 5-24 的 `main` 函数中被注释掉的那行代码会导致程序崩溃。

## 方案 5-9：实现虚函数

### 问题

你希望利用一个抽象基类来构建其他派生类，同时避免像非抽象基类那样占用内存。

### 解决方案

C++ 提供了对虚函数的支持，这些虚函数无法被实例化，但可以在后续的子类中被重写。

### 工作原理

虚函数是抽象类，它们无法被实例化，其设计目的是作为可实例化的派生类的构建基础。因此，可以将它们视为将在未来派生类中被重写的构建块。基类就是抽象类，不能直接用于创建新对象。你也可以在*结构体*中使用 `virtual` 关键字达到类似效果。清单 5-25 展示了一个虚基类的简单实现。

```
#include 
using namespace std;
// 抽象基类
class Invoice
{
public:
float sub_total;
void get_sub()
{
cin >> sub_total;
}
//虚函数
virtual float do_math() = 0;
};
class Discount : public Invoice
{
public:
float do_math()
{     // 10% 折扣
return (sub_total * 1 - (sub_total * .10)); // 窄化转换警告
}
};
class No_discount : public Invoice {
public:
float do_math()
{
return sub_total * 1;
}
};
int main()
{
Discount d;
No_discount n;
cout << "Enter subtotal for discount: \n";
d.get_sub();
cout << "Discount amount is: " << d.do_math() << endl;
cout << "Enter subtotal for no discount: ";
n.get_sub();
cout << "No Discount cost is: " <<n.do_math() << endl;
return 0;
}
清单 5-25
虚函数
```

