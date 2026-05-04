# 18. 枚举

摘要

枚举是一种用户定义的类型，由固定列表的命名常量组成。在下面的示例中，枚举类型称为 `Color`，包含三个常量：`Red`、`Green` 和 `Blue`。

枚举是一种用户定义的类型，由固定列表的命名常量组成。在下面的示例中，枚举类型称为 `Color`，包含三个常量：`Red`、`Green` 和 `Blue`。

`enum Color { Red, Green, Blue };`

`Color` 类型可用于创建可以保存这些常量值之一的变量。

`int main()`

`{`

  `Color c = Red;`

`}`

为了避免命名冲突，常量可以用枚举的名称进行限定。

`Color c = Color.Red;`

## 枚举示例

switch 语句提供了一个很好的例子，说明枚举何时有用。与使用普通常量相比，枚举的优势在于它允许程序员明确指定变量应包含哪些值。

`switch(c)`

`{`

  `case Red:   break;`

  `case Green: break;`

  `case Blue:  break;`

`}`

## 枚举常量值

通常不需要知道常量所代表的底层值，但在某些情况下它可能很有用。默认情况下，枚举列表中的第一个常量的值为零，每个后续常量值加一。

`enum Color`

`{`

  `Red   // 0`

  `Green // 1`

  `Blue  // 2`

`};`

这些默认值可以通过为常量赋值来覆盖。这些值可以是计算出来的，并且不必是唯一的。

`enum Color`

`{`

  `Red   = 5,        // 5`

  `Green = Red,      // 5`

  `Blue  = Green + 2 // 7`

`};`

## 枚举转换

编译器可以隐式地将枚举常量转换为整数。但是，将整数转换回枚举变量需要显式强制转换，因为这种转换可能会分配一个不在枚举常量列表中的值。

`int i = Red;`

`Color c = (Color)i;`

## 枚举作用域

枚举不必全局声明。它也可以作为类成员放在类内部，或者局部地放在函数内部。

`class MyClass`

`{`

  `enum Color { Red, Green, Blue };`

`};`

`void myFunction()`

`{`

  `enum Color { Red, Green, Blue };`

`}`

