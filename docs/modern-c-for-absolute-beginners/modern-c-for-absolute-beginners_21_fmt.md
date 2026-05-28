# 20. 枚举

枚举是其值为符号名称的类型。这些名称具有底层的整数值。要声明一个枚举类型，我们使用以下语法：

```c
enum MyEnumName { Some_Enum_Name1, Some_Enum_Name2 };
```

我们给枚举一个名称，然后在花括号内提供一个枚举器名称列表。这些名称也称为*枚举器*或*枚举常量*。第一个枚举器的底层值为 0。后续的枚举器的值依次为 2、3……。要声明一个枚举类型和该类型的变量，我们编写：

```c
#include <stdio.h>
int main(void)
{
    enum MyEnum
    {
        FIRST,
        SECOND,
        THIRD
    };
    enum MyEnum myEnumVar;
    myEnumVar = SECOND;
    printf("声明了一个枚举。将值设置为：%d\n", myEnumVar);
}
```

*输出：*

```
声明了一个枚举。将值设置为：1
```

此示例声明了一个名为`MyEnum`的枚举类型。该类型具有三个符号常量，我们将其命名为`FIRST`、`SECOND`和`THIRD`。这些枚举器的底层值分别为`0`、`1`和`2`。然后我们声明一个此类型的变量，并将其赋值为`SECOND`。在声明枚举类型的变量时，我们也必须使用`enum`关键字，如`enum MyEnum myEnumVar;`。

我们也可以显式指定底层的枚举值。一个示例，其中我们声明了一个第一个枚举器从 3 开始的枚举：

```c
#include <stdio.h>
int main(void)
{
    enum Days
    {
        WEDNESDAY = 3,
        THURSDAY,
        FRIDAY
    };
    enum Days myDays;
    myDays = FRIDAY;
    printf("声明了一个枚举。将值设置为：%d\n", myDays);
}
```

*输出：*

```
声明了一个枚举。将值设置为：5
```

在此示例中，我们显式指定第一个枚举的值为 3，后续枚举的值分别为 4 和 5。

声明枚举类型变量的另一种方法是将变量名称放在枚举声明之后。示例：

```c
#include <stdio.h>
int main(void)
{
    enum Days
    {
        WEDNESDAY = 3,
        THURSDAY,
        FRIDAY
    } myDays;
    myDays = FRIDAY;
    printf("声明了一个枚举。将值设置为：%d\n", myDays);
}
```

*输出：*

```
声明了一个枚举。将值设置为：5
```

枚举也可以在全局作用域中声明，并且可以转换为整数。示例：

```c
#include <stdio.h>
enum Lights
{
    RED,
    YELLOW,
    GREEN
};
int main(void)
{
    enum Lights myLights;
    myLights = GREEN;
    int x = myLights;
    printf("将枚举转换为整数。值为：%d\n", x);
}
```

*输出：*

```
将枚举转换为整数。值为：2
```

在此示例中，我们在函数`main`外部的全局/文件作用域中声明了一个`enum`类型。然后我们使用一个`enum`类型的变量来初始化另一个`int`类型的变量。

简而言之，枚举是使用符号名称表示状态的一种便捷方式。