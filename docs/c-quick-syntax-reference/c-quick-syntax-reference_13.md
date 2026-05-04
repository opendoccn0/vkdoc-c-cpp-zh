# 14. 继承

摘要

继承允许一个类获取另一个类的成员。在下面的例子中，Square 继承自 Rectangle。这是在类名之后通过使用冒号后跟 `public` 关键字以及要继承的类名来指定的。Rectangle 因此成为 Square 的基类，而 Square 则成为 Rectangle 的派生类。除了自己的成员之外，Square 还获得了 Rectangle 中所有可访问的成员，但其构造函数和析构函数除外。

继承允许一个类获取另一个类的成员。在下面的例子中，Square 继承自 Rectangle。这是在类名之后通过使用冒号后跟 `public` 关键字以及要继承的类名来指定的。Rectangle 因此成为 Square 的基类，而 Square 则成为 Rectangle 的派生类。除了自己的成员之外，Square 还获得了 Rectangle 中所有可访问的成员，但其构造函数和析构函数除外。

`class Rectangle`

`{`

 `public:`

  `int x, y;`

  `int getArea() { return x * y; }`

`};`

`class Square : public Rectangle {};`

## 向上转型

一个对象可以向上转型为其基类，因为它包含了基类所包含的一切。向上转型是通过将对象赋值给其基类类型的引用或指针来执行的。在下面的例子中，一个 Square 对象被向上转型为 Rectangle。当使用 Rectangle 的接口时，Square 对象将被视为一个 Rectangle，因此只能访问 Rectangle 的成员。

`Square s;`

`Rectangle& r = s;  // 引用向上转型`

`Rectangle* p = &s; // 指针向上转型`

派生类可以在任何期望基类的地方使用。例如，可以将 Square 对象作为参数传递给期望 Rectangle 对象的函数。派生对象随后将被隐式向上转型为其基类型。

`void setXY(Rectangle& r) { r.x = 2; r.y = 3; }`

`int main() {`

  `Square s;`

  `setXY(s);`

`}`

## 向下转型

指向 Square 对象的 Rectangle 引用可以向下转型回 Square 对象。这种向下转型必须显式进行，因为将实际的 Rectangle 向下转型为 Square 是不允许的。

`Square& a = (Square&) r;  // 引用向下转型`

`Square& b = (Square&) *p; // 指针向下转型`

## 多重继承

C++ 允许一个派生类继承多个基类。这称为多重继承。基类在逗号分隔的列表中指定。

`class Person {}`

`class Employee {}`

`class Teacher: public Person, public Employee {}`

多重继承并不常用，因为大多数现实世界的关系可以更好地通过单继承来描述。它也往往会显著增加代码的复杂性。

