# 18. 枚举类型

枚举是一种用户定义的类型，由固定列表的命名常量组成。在以下示例中，枚举类型称为`Color`，它包含三个常量：`Red`、`Green`和`Blue`。

```
enum Color { Red, Green, Blue };
```

`Color`类型可用于创建可以保存这些常量值之一的变量。

```
int main()
{
    Color c = Red;
}
```

枚举常量可以加上枚举名称作为前缀以增加清晰度。但是，这些常量始终是无作用域的，因此必须注意避免命名冲突。

```
Color c = Color::Red;
```

## 枚举示例

`switch`语句提供了一个很好的例子，说明枚举何时有用。与使用普通常量相比，枚举的优势在于它允许程序员明确指定变量应包含哪些值。

```
switch(c)
{
    case Red:   break;
    case Green: break;
    case Blue:  break;
}
```

## 枚举常量值

通常不需要知道常量所代表的底层值，但在某些情况下这可能很有用。默认情况下，枚举列表中的第一个常量的值为零，每个后续常量依次递增一。

```
enum Color
{
    Red   // 0
    Green // 1
    Blue  // 2
};
```

可以通过为常量赋值来覆盖这些默认值。这些值可以是计算出来的，并且不必是唯一的。

```
enum Color
{
    Red = 5,      // 5
    Green = Red,  // 5
    Blue  = Green + 2 // 7
};
```

## 枚举转换

编译器可以将枚举常量隐式转换为整数。但是，将整数转换回`enum`变量需要显式强制转换，因为这种转换可能会赋值为枚举常量列表中未包含的值。

```
int i = Red;
Color c = (Color)i;
```

## 枚举作用域

枚举不必在全局范围内声明。它也可以作为类成员放在类内部，或者放在函数内部作为局部声明。

```
class MyClass
{
    enum Color { Red, Green, Blue };
};

void myFunction()
{
    enum Color { Red, Green, Blue };
}
```

## 强类型枚举

C++11引入了`enum class`，以提供比常规枚举更安全的替代方案。这些新枚举的定义方式与常规枚举相同，只是增加了`class`关键字。

```
enum class Speed
{
    Fast,
    Normal,
    Slow
};
```

使用新枚举时，指定的常量属于`enum class`名称的作用域，而不是像常规枚举那样属于外部作用域。因此，要访问`enum class`常量，必须使用枚举名称进行限定。

```
Speed s = Speed::Fast;
```

常规枚举的底层整数类型并非由标准定义，可能因实现而异。相比之下，`class`枚举默认始终使用`int`类型。此类型可以覆盖为其他整数类型，如下所示。

```
enum class MyEnum : unsigned short {};
```

枚举类的最后一个重要优势是其类型安全性。与常规枚举不同，枚举类是强类型的，因此不会隐式转换为整数类型。

```
if (s == Speed::Fast) {} // 正确
if (s == 0) {} // 错误
```