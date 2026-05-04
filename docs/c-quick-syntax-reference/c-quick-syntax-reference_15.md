# 16. 访问级别

摘要

每个类成员都有一个可访问性级别，该级别决定了成员在何处可见。C++ 中有三种可访问性级别：`public`、`protected` 和 `private`。类成员的默认访问级别是 `private`。要更改一段代码的访问级别，需要使用访问修饰符后跟一个冒号。此标签之后的每个字段或方法都将具有指定的访问级别，直到设置了另一个访问级别或类声明结束。

每个类成员都有一个可访问性级别，该级别决定了成员在何处可见。C++ 中有三种可访问性级别：`public`、`protected` 和 `private`。类成员的默认访问级别是 `private`。要更改一段代码的访问级别，需要使用访问修饰符后跟一个冒号。此标签之后的每个字段或方法都将具有指定的访问级别，直到设置了另一个访问级别或类声明结束。

`class MyClass`

`{`

  `int myPrivate;`

 `public:`

  `int myPublic;`

  `void publicMethod();`

`};`

## 私有访问

无论访问级别如何，所有成员都可以在声明它们的类（即封闭类）中访问。这是唯一可以访问私有成员的地方。

`class MyClass`

`{`

  `// 无限制访问`

  `public: int myPublic;`

  `// 仅限定义类或派生类`

  `protected: int myProtected;`

  `// 仅限定义类`

  `private: int myPrivate;`

  `void test()`

  `{`

    `myPublic    = 0; // 允许`

    `myProtected = 0; // 允许`

    `myPrivate   = 0; // 允许`

  `}`

`};`

## 受保护访问

受保护成员也可以从派生类内部访问，但不能从不相关的类访问。

`class MyChild : public MyClass`

`{`

  `void test()`

  `{`

    `myPublic    = 0; // 允许`

    `myProtected = 0; // 允许`

    `myPrivate   = 0; // 不可访问`

  `}`

`};`

## 公有访问

公有访问允许从代码中的任何位置进行无限制访问。

`class OtherClass`

`{`

  `void test(MyClass& c)`

  `{`

    `c.myPublic    = 0; // 允许`

    `c.myProtected = 0; // 不可访问`

    `c.myPrivate   = 0; // 不可访问`

  `}`

`};`

## 访问级别指南

作为指南，在选择访问级别时，通常最好使用最严格的级别。这是因为成员可以被访问的地方越多，它被错误访问的地方就越多，这使得代码更难调试。使用严格的访问级别还可以更容易地修改类，而不会破坏使用该类的其他程序员的代码。

## 友元类和友元函数

通过将一个类声明为友元，可以允许该类访问另一个类的私有和受保护成员。这是通过使用 `friend` 修饰符完成的。友元可以访问定义该友元的类中的所有成员，但反之则不行。

`class MyClass`

`{`

  `int myPrivate;`

  `// 授予 OtherClass 访问权限`

  `friend class OtherClass;`

`};`

`class OtherClass`

`{`

  `void test(MyClass c) { c.myPrivate = 0; } // 允许`

`};`

全局函数也可以被声明为某个类的友元，以获得相同级别的访问权限。

`class MyClass`

`{`

  `int myPrivate;`

  `// 授予 myFriend 访问权限`

  `friend void myFriend(MyClass c);`

`};`

`void myFriend(MyClass c) { c.myPrivate = 0; } // 允许`

## 公有、受保护和私有继承

在 C++ 中继承一个类时，可以更改继承成员的访问级别。公有继承允许所有成员保持其原始访问级别。受保护继承将公有成员的访问级别降低为受保护。私有继承将所有继承成员的访问限制为私有。

`class MyChild : private MyClass`

`{`

  `// myPublic 现在是私有的`

  `// myProtected 现在是私有的`

  `// myPrivate 现在是私有的`

`};`

私有是默认的继承级别，尽管公有继承是几乎总是使用的那个。

