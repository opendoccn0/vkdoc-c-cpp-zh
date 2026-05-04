# 15. 重写

摘要

派生类中的新方法可以重新定义基类中的方法，以便为其提供新的实现。

派生类中的新方法可以重新定义基类中的方法，以便为其提供新的实现。



## 隐藏派生成员

在下面的示例中，`Rectangle` 的 `getArea` 方法在 `Triangle` 中以相同的签名被重新声明。该签名包括方法的名称、参数列表和返回类型。

`class Rectangle`

`{`

 `public:`

  `int x, y;`

  `int getArea() { return x * y; }`

`};`

`class Triangle : public Rectangle`

`{`

 `public:`

  `Triangle(int a, int b) { x = a; y = b; }`

  `int getArea() { return x * y / 2; }`

`};`

如果创建了一个 `Triangle` 对象并调用了 `getArea` 方法，那么将调用 `Triangle` 版本的方法。

`Triangle t = Triangle(2,3);`

`t.getArea(); // 3 (2*3/2) 调用 Triangle 的版本`

然而，如果将 `Triangle` 向上转型为 `Rectangle`，则将转而调用 `Rectangle` 的版本。

`Rectangle& r = t;`

`r.getArea(); // 6 (2*3) 调用 Rectangle 的版本`

这是因为重新定义的方法仅仅隐藏了继承的方法。这意味着 `Triangle` 的实现是在类层次结构中向下重新定义，适用于 `Triangle` 的任何子类，但不会向上作用于基类。

## 覆盖派生成员

为了在类层次结构中向上重新定义一个方法——即所谓的覆盖——需要在基类中使用 `virtual` 修饰符声明该方法。此修饰符允许该方法在派生类中被覆盖。

`class Rectangle`

`{`

 `public:`

  `int x, y;`

  `virtual int getArea() { return x * y; }`

`};`

现在，通过 `Rectangle` 的接口调用 `getArea` 方法将调用 `Triangle` 的实现。

`Rectangle& r = t;`

`r.getArea(); // 3 (2*3/2) 调用 Triangle 的版本`

## 基类作用域

仍然可以通过键入类名后跟作用域解析运算符来从派生类访问重新定义的方法。这称为基类作用域，可用于访问类层次结构中任意深度的重新定义的方法。

`class Triangle : public Rectangle`

`{`

 `public:`

  `Triangle(int a, int b) { x = a; y = b; }`

  `int getArea() { return Rectangle::getArea() / 2; }`

`};`

## 调用基类构造函数

基类作用域另一个重要的应用场景是在派生类的构造函数中。在 C++ 中，派生类的构造函数会隐式调用无参的基类构造函数。要调用另一个基类构造函数，需要在派生类构造函数的初始化列表开头显式调用它。

`class Rectangle`

`{`

 `public:`

  `int x, y;`

  `Rectangle(int a, int b) { x = a; y = b; }`

`};`

`class Triangle : public Rectangle`

`{`

 `public:`

  `Triangle(int a, int b) : Rectangle(a,b) {}`

`};`

请注意，基类构造函数不必用类名限定。

