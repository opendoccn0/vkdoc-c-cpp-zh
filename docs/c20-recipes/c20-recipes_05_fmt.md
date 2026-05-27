# 6. 继承

C++ 允许你通过多种方式构建复杂的软件应用程序。最常见的方式之一是面向对象编程（OOP）范式。C++ 中的类用于为包含数据以及可对该数据执行操作的对象提供蓝图。

继承则更进一步，允许你构建复杂的类层次结构。在上一章中，我们以虚函数结尾，因此本章将继续深入讨论这个话题。可以说，C++ 语言提供了各种不同的特性，你可以通过 OOP 特性以逻辑方式组织代码。

## 方法 6-1：从类继承

### 问题

你正在编写一个程序，其中对象之间存在自然的 *is-a*（是一种）关系，并且希望减少代码重复。

### 解决方案

从父类继承一个类，允许你将代码添加到父类中，并在多个派生类型之间共享。

### 工作原理

在 C++ 中，一个类可以继承另一个类。继承类会获得基类的所有属性。清单 6-1 展示了一个从共享父类继承的两个类的示例。

```cpp
#include <iostream>
#include <string>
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
uint32_t GetNumberOfWheels() const
{
return m_NumberOfWheels;
}
};
class Car : public Vehicle
{
public:
Car()
: Vehicle(4)
{
}
};
class Motorcycle : public Vehicle
{
public:
Motorcycle()
: Vehicle(2)
{
}
};
int main(int argc, char* argv[])
{
Car myCar{};
cout << "A car has " << myCar.GetNumberOfWheels() << " wheels." << endl;
Motorcycle myMotorcycle;
cout << "A motorcycle has " << myMotorcycle.GetNumberOfWheels() << " wheels." << endl;
return 0;
}
```

清单 6-1 类继承

`Vehicle` 类包含一个成员变量，用于存储车辆的车轮数量。该值默认初始化为 0，或在构造函数中设置。`Vehicle` 之后是另一个名为 `Car` 的类。`Car` 类仅包含一个构造函数，用于调用 `Vehicle` 的构造函数。`Car` 构造函数将数字 4 传递给 `Vehicle` 构造函数，从而将 `m_NumberOfWheels` 设置为 4。

`Motorcycle` 类也仅包含一个构造函数，但它将 2 传递给 `Vehicle` 构造函数。由于 `Car` 和 `Motorcycle` 都继承自 `Vehicle` 类，因此它们都继承了其属性。它们都包含一个用于存储车轮数量的变量，并且都将拥有一个获取车轮数量的方法。你可以在 `main` 函数中看到这一点，其中对 `myCar` 对象和 `myMotorcycle` 对象都调用了 `GetNumberOfWheels`。图 6-1 显示了此代码生成的输出。

![../images/326982_2_En_6_Chapter/326982_2_En_6_Fig1_HTML.jpg](img/326982_2_En_6_Fig1_HTML.jpg)

图 6-1 清单 6-1 中代码生成的输出

`Car` 类和 `Motorcycle` 类都继承了 `Vehicle` 的属性，并且都在其构造函数中设置了适当的车轮数量。

## 方法 6-2：控制派生类中成员变量和方法的访问权限

### 问题

你的派生类需要能够访问其父类中的字段。

### 解决方案

C++ 访问修饰符会影响派生类中变量的访问方式。使用正确的访问修饰符对于正确构建一个防止意外修改的类层次结构至关重要。

### 工作原理

#### public 访问说明符

`public` 访问说明符授予对类中变量或方法的公共访问权限。这同样适用于成员变量和方法。任何代码都可以访问标记为 public 的变量或方法（函数）。在清单 6-2 中可以清晰地看到这一点。

```cpp
#include <iostream>
#include <string>
using namespace std;
class Vehicle
{
public:
uint32_t m_NumberOfWheels{};
Vehicle() = default;
};
class Car : public Vehicle
{
public:
Car()
{
m_NumberOfWheels = 4;
}
};
class Motorcycle : public Vehicle
{
public:
Motorcycle()
{
m_NumberOfWheels = 2;
}
};
int main(int argc, char* argv[])
{
Car myCar{};
cout << "A car has " << myCar.m_NumberOfWheels << " wheels." << endl;
myCar.m_NumberOfWheels = 3;
cout << "A car has " << myCar.m_NumberOfWheels << " wheels." << endl;
Motorcycle myMotorcycle;
cout << "A motorcycle has " << myMotorcycle.m_NumberOfWheels << " wheels." << endl;
myMotorcycle.m_NumberOfWheels = 3;
cout << "A motorcycle has " << myMotorcycle.m_NumberOfWheels << " wheels." << endl;
return 0;
}
```

清单 6-2 public 访问说明符

任何具有 `public` 访问权限的变量都可以被派生类访问。`Car` 构造函数和 `Motorcycle` 构造函数都利用了这一特性，并设置了各自适当的车轮数量。缺点是其他代码也可以访问这些公共成员变量。你可以在 `main` 函数中看到这一点，其中 `m_NumberOfWheels` 被读取并赋值给 `myCar` 对象和 `myMotorcycle` 对象。图 6-2 显示了此代码生成的输出。

![../images/326982_2_En_6_Chapter/326982_2_En_6_Fig2_HTML.jpg](img/326982_2_En_6_Fig2_HTML.jpg)

图 6-2 清单 6-2 生成的输出

#### private 访问说明符

与其将变量设为 `public`，不如将其设为 `private` 并提供公共访问器。Set 和 Get 方法可用于强制数据完整性（例如，确保变量只被赋予正值，密码具有一定长度或复杂度等），或者对于 Get 方法，它可以返回一个原本无法访问的私有变量。清单 6-3 展示了私有成员变量的使用。

```cpp
#include <iostream>
#include <string>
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
uint32_t GetNumberOfWheels() const
{
return m_NumberOfWheels;
}
};
class Car : public Vehicle
{
public:
Car()
: Vehicle(4)
{
}
};
class Motorcycle : public Vehicle
{
public:
Motorcycle()
: Vehicle(2)
{
}
};
int main(int argc, char* argv[])
{
Car myCar{};
cout << "A car has " << myCar.GetNumberOfWheels() << " wheels." << endl;
Motorcycle myMotorcycle;
cout << "A motorcycle has " << myMotorcycle.GetNumberOfWheels() << " wheels." << endl;
return 0;
}
```

清单 6-3 private 访问说明符

清单 6-3 展示了将 `private` 访问说明符与 `m_NumberOfWheels` 变量一起使用。`Car` 和 `Motorcycle` 类不能再直接访问 `m_NumberOfWheels` 变量；因此，`Vehicle` 类通过其构造函数提供了一种初始化该变量的方法。这使得类使用起来稍微复杂一些，但好处是不允许任何外部代码直接访问该成员变量。你可以在 `main` 函数中看到这一点，其中代码必须通过 `GetNumberOfWheels` 访问器方法来获取车轮数量。

#### protected 访问说明符

`protected` 访问说明符允许混合使用 `public` 和 `private` 访问说明符。对于从当前类派生的类，它表现得像 `public` 说明符；而对于外部代码（即“公共接口”），它则表现得像 `private` 说明符。清单 6-4 展示了这一行为。

```cpp
#include <iostream>
#include <string>
using namespace std;
class Vehicle
{
protected:
uint32_t m_NumberOfWheels{};
public:
Vehicle() = default;
uint32_t GetNumberOfWheels() const
{
return m_NumberOfWheels;
}
};
class Car : public Vehicle
{
public:
Car()
{
m_NumberOfWheels = 4;
}
};
class Motorcycle : public Vehicle
{
public:
Motorcycle()
{
m_NumberOfWheels = 2;
}
};
int main(int argc, char* argv[])
{
Car myCar{};
cout << "A car has " << myCar.GetNumberOfWheels() << " wheels." << endl;
Motorcycle myMotorcycle;
cout << "A motorcycle has " << myMotorcycle.GetNumberOfWheels() << " wheels." << endl;
return 0;
}
```

清单 6-4 受保护的访问说明符

清单 6-4 展示了 `Car` 和 `Motorcycle` 都可以直接从它们的父类 `Vehicle` 访问 `m_NumberOfWheels` 变量。这两个类都在其构造函数中设置了 `m_NumberOfWheels` 变量。`main` 函数中的调用代码无法访问此变量，因此必须调用 `GetNumberOfWheels` 方法才能打印该值。

## 方法 6-3：在派生类中隐藏方法

### 问题

你有一个派生类，其方法需要的行为与父类提供的行为不同。

### 解决方案

C++ 允许你通过在派生类中定义具有相同签名的方法来隐藏父类中的方法。

### 工作原理

你可以通过在基类中定义具有完全相同签名的方法来隐藏父类中的方法。此示例展示了派生类如何使用显式方法隐藏来提供与父类不同的功能。这是你在使用继承时需要理解的一个关键概念，因为它是区分类类型层次结构的主要方法。

清单 6-5 包含一个 `Vehicle` 类、一个 `Car` 类和一个 `Motorcycle` 类。`Vehicle` 类定义了一个名为 `GetNumberOfWheels` 的方法，该方法返回 0。`Car` 类和 `Motorcycle` 类中也定义了相同的方法；这些版本的方法分别返回 4 和 2。

```cpp
#include <iostream>
#include <string>
using namespace std;
class Vehicle
{
public:
Vehicle() = default;
uint32_t GetNumberOfWheels() const
{
return 0;
}
};
class Car : public Vehicle
{
public:
Car() = default;
uint32_t GetNumberOfWheels() const
{
return 4;
}
};
class Motorcycle : public Vehicle
{
public:
Motorcycle() = default;
uint32_t GetNumberOfWheels() const
{
return 2;
}
};
int main(int argc, char* argv[])
{
Vehicle myVehicle{};
cout << "A vehicle has " << myVehicle.GetNumberOfWheels() << " wheels." << endl;
Car myCar{};
cout << "A car has " << myCar.GetNumberOfWheels() << " wheels." << endl;
Motorcycle myMotorcycle;
cout << "A motorcycle has " << myMotorcycle.GetNumberOfWheels() << " wheels." << endl;
return 0;
}
```

清单 6-5 隐藏方法

清单 6-5 中的 `main` 函数调用了 `GetNumberOfWheels` 的三个不同版本，并为每个版本返回了相应的值。你可以在图 6-3 中看到此代码生成的输出。

![../images/326982_2_En_6_Chapter/326982_2_En_6_Fig3_HTML.jpg](img/326982_2_En_6_Fig3_HTML.jpg)

图 6-3 执行清单 6-5 中的代码生成的输出

通过对象或指向这些类类型的指针直接访问这些方法，将得到正确的输出。

**注意：** 当使用*多态*时，方法隐藏无法正常工作。通过指向基类的指针访问派生类，会导致调用基类中的方法。这通常不是你期望的行为。有关使用多态时的正确解决方案，请参见方法 8-5。

## 方法 6-4：使用多态基类

### 问题

你希望编写通用的抽象基类代码，该代码能够处理指向基类的指针，并且仍然能调用派生类中的正确方法。

### 解决方案

`virtual` 关键字允许你创建旨在被派生类重写的方法。

### 工作原理

`virtual` 关键字告诉 C++ 编译器，你希望某个类包含一个虚方法表（v-table）。v-table 包含方法的查找表，即使对象是通过指向其父类的指针访问的，也能为给定类型调用正确的方法。清单 6-6 展示了一个使用 `virtual` 关键字指定方法应包含在类 v-table 中的类层次结构。

```cpp
#include
class Vehicle
{
public:
    Vehicle() = default;
    virtual uint32_t GetNumberOfWheels() const
    {
        return 2;
    }
};
class Car : public Vehicle
{
public:
    Car() = default;
    uint32_t GetNumberOfWheels() const override
    {
        return 4;
    }
};
class Motorcycle : public Vehicle
{
public:
    Motorcycle() = default;
};
```

清单 6-6：创建虚方法。

清单 6-6 中的 `Car` 和 `Motorcycle` 类派生自 `Vehicle` 类。`Vehicle` 类中的 `GetNumberOfWheels` 方法被列为虚方法。这会导致任何通过指针对该方法的调用都通过 v-table 进行。清单 6-7 展示了一个完整的示例，其中包含一个通过 `Vehicle` 指针访问对象的 `main` 函数。

```cpp
#include
#include
using namespace std;
class Vehicle
{
public:
    Vehicle() = default;
    virtual uint32_t GetNumberOfWheels() const
    {
        return 2;
    }
};
class Car : public Vehicle
{
public:
    Car() = default;
    uint32_t GetNumberOfWheels() const override
    {
        return 4;
    }
};
class Motorcycle : public Vehicle
{
public:
    Motorcycle() = default;
};
int main(int argc, char* argv[])
{
    Vehicle* pVehicle{};
    Vehicle myVehicle{};
    pVehicle = &myVehicle;
    cout
    pVehicle = &myCar;
    cout
    pVehicle = &myMotorcycle;
    cout
    return 0;
}
```

清单 6-7：通过基类指针访问虚方法。

`main` 函数在第一行定义了一个指向 `Vehicle` 对象的指针。然后，在每个 `cout` 语句中使用该指针来访问当前对象的 `GetNumberOfWheels` 方法。`Vehicle` 和 `Motorcycle` 对象的 v-table 中包含 `Vehicle::GetNumberOfWheels` 方法的地址；因此，两者都返回 2 作为它们的轮子数量。

`Car` 类重写了 `GetNumberOfWheels` 方法。这导致 `Car` 将查找表中 `Vehicle::GetNumberOfWheels` 的地址替换为 `Car::GetNumberOfWheels` 的地址。因此，当同一个 `Vehicle` 指针被赋予 `myCar` 的地址并随后调用 `GetNumberOfWheels` 时，它会调用 `Car` 类中定义的方法，而不是 `Vehicle` 类中定义的方法。图 6-4 显示了清单 6-7 中代码生成的输出，你可以看到情况确实如此。

![../images/326982_2_En_6_Chapter/326982_2_En_6_Fig4_HTML.jpg](img/326982_2_En_6_Fig4_HTML.jpg)

图 6-4：执行清单 6-7 中代码生成的输出。

`override` 关键字用在 `Car` 类中 `GetNumberOfWheels` 方法签名的末尾。这个关键字是给编译器的一个提示，表明你期望此方法重写父类中的虚方法。如果你错误地输入了签名，或者你正在重写的方法的签名后来被更改，编译器将抛出错误。这个特性非常有用，我建议你使用它（尽管 `override` 关键字本身是可选的）。

## 配方 6-5. 防止方法重写

### 问题

你有一个不希望被派生类重写的方法。

### 解决方案

你可以使用 `final` 关键字来防止类重写方法。

### 工作原理

`final` 关键字通知编译器，你不希望虚方法被派生类重写。清单 6-8 展示了使用 `final` 关键字的示例。

```cpp
#include
#include
using namespace std;
class Vehicle
{
public:
    Vehicle() = default;
    virtual uint32_t GetNumberOfWheels() const final
    {
        return 2;
    }
};
class Car : public Vehicle
{
public:
    Car() = default;
    uint32_t GetNumberOfWheels() const override
    {
        return 4;
    }
};
class Motorcycle : public Vehicle
{
public:
    Motorcycle() = default;
};
int main(int argc, char* argv[])
{
    Vehicle* pVehicle{};
    Vehicle myVehicle{};
    pVehicle = &myVehicle;
    cout
    pVehicle = &myCar;
    cout
    pVehicle = &myMotorcycle;
    cout
    return 0;
}
```

清单 6-8：使用 `final` 关键字。

`Vehicle` 类中的 `GetNumberOfWheels` 方法使用 `final` 关键字来防止派生类尝试重写它。这导致清单 6-8 中的代码编译失败，因为 `Car` 类试图重写 `GetNumberOfWheels`。你可以注释掉此方法以使代码编译通过。

`final` 关键字还可以在更长的继承链中阻止对方法的进一步重写。清单 6-9 展示了如何实现这一点。

```cpp
#include
class Vehicle
{
public:
    Vehicle() = default;
    virtual uint32_t GetNumberOfWheels() const
    {
        return 2;
    }
};
class Car : public Vehicle
{
public:
    Car() = default;
    uint32_t GetNumberOfWheels() const final
    {
        return 4;
    }
};
class Ferrari : public Car
{
public:
    Ferrari() = default;
    uint32_t GetNumberOfWheels() const override
    {
        return 5;
    }
};
```

清单 6-9：在继承层次结构中防止重写。

`Vehicle` 定义了一个名为 `GetNumberOfWheels` 的虚方法，该方法返回值 2。`Car` 重写了此方法以返回 4（此示例忽略了并非所有汽车都有四个轮子的事实），并声明该方法为 `final`。不允许任何从 `Car` 派生的其他类重写相同的方法。如果需求仅支持四轮汽车，这对应用程序来说是有意义的。当编译器遇到任何从 `Car` 派生或从任何在层次结构中包含 `Car` 的其他类派生，并试图重写 `GetNumberOfWheels` 方法的类时，它将抛出错误。

## 配方 6-6. 创建接口

### 问题

你有一个基类方法，它不应定义任何行为，而应仅由派生类重写。

### 解决方案

你可以在 C++ 中创建不定义方法体的纯虚方法。

### 工作原理

在 C++ 中，你可以通过在方法声明的末尾添加 `= 0` 来定义纯虚方法。清单 6-10 展示了一个示例。

```cpp
#include
#include
using namespace std;
class Vehicle
{
public:
    Vehicle() = default;
    virtual uint32_t GetNumberOfWheels() const = 0;
};
class Car : public Vehicle
{
public:
    Car() = default;
    uint32_t GetNumberOfWheels() const override
    {
        return 4;
    }
};
class Motorcycle : public Vehicle
{
public:
    Motorcycle() = default;
    uint32_t GetNumberOfWheels() const override
    {
        return 2;
    }
};
int main(int argc, char* argv[])
{
    Vehicle* pVehicle{};
    Car myCar{};
    pVehicle = &myCar;
    cout
    Motorcycle myMotorcycle;
    pVehicle = &myMotorcycle;
    cout
    return 0;
}
```

清单 6-10：创建纯虚方法。

`Vehicle` 类将 `GetNumberOfWheels` 定义为一个纯虚方法。这确保了永远无法创建 `Vehicle` 类型的对象。编译器不允许这样做，因为它没有可供调用的 `GetNumberOfWheels` 方法。`Car` 和 `Motorcycle` 都重写了该方法，因此可以被实例化。你可以在 `main` 函数中看到这一点。图 6-5 展示了这些方法为 `Car` 和 `Motorcycle` 返回了正确的值。

![../images/326982_2_En_6_Chapter/326982_2_En_6_Fig5_HTML.jpg](img/326982_2_En_6_Fig5_HTML.jpg)

图 6-5：执行清单 6-10 中的代码所生成的输出。

包含纯虚方法的类被称为*接口*。如果一个类继承自某个接口，并且你希望能够实例化该类，则必须重写父类中的所有纯虚方法。也可以从接口派生而不重写这些方法，但这样派生出的类只能作为进一步派生类的接口使用。

## 方案 6-7：多重继承

### 问题

你有一个类，希望它能从多个父类派生。

### 解决方案

C++ 支持多重继承。

### 工作原理

在 C++ 中，你可以使用逗号分隔的父类列表，从一个或多个父类派生出一个类。清单 6-11 展示了如何实现这一点。

```cpp
#include
#include
using namespace std;
class Printable
{
public:
    virtual void Print() = 0;
};
class Vehicle
{
public:
    Vehicle() = default;
    virtual uint32_t GetNumberOfWheels() const = 0;
};
class Car
    : public Vehicle
    , public Printable
{
public:
    Car() = default;
    uint32_t GetNumberOfWheels() const override
    {
        return 4;
    }
    void Print() override
    {
        cout
    }
};
class Motorcycle
    : public Vehicle
    , public Printable
{
public:
    Motorcycle() = default;
    uint32_t GetNumberOfWheels() const override
    {
        return 2;
    }
    void Print() override
    {
        cout
    }
};
int main(int argc, char* argv[])
{
    Printable* pPrintable{};
    Car myCar;
    pPrintable = &myCar;
    pPrintable->Print();
    Motorcycle myMotorcycle;
    pPrintable = &myMotorcycle;
    pPrintable->Print();
    return 0;
}
```

清单 6-11：多重继承。

`Car` 和 `Motorcycle` 类都从多个父类派生。这些类现在既是 `Vehicle` 又是 `Printable`。你可以在重写的 `Print` 方法中看到这两个父类之间的相互作用。这些方法都调用了 `Car` 和 `Motorcycle` 中重写的 `GetNumberOfWheels` 方法。`main` 函数通过指向 `Printable` 对象的指针访问重写的 `Print` 方法，利用多态性调用正确的 `Print` 方法，并在 `Print` 中调用正确的 `GetNumberOfWheels` 方法。图 6-6 显示程序的输出是正确的。

![../images/326982_2_En_6_Chapter/326982_2_En_6_Fig6_HTML.jpg](img/326982_2_En_6_Fig6_HTML.jpg)

图 6-6：输出显示多重继承与多态性协同工作。