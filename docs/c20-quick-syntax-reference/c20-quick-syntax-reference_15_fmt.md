# 16. 访问级别

每个类成员都有一个可访问性级别，它决定了该成员在何处可见。C++ 中有三种可访问性级别：`public`、`protected` 和 `private`。类成员的默认访问级别是 `private`。要更改类中某个区域的访问级别，需要使用访问修饰符，后跟冒号。此标签之后的每个字段或方法都将具有指定的访问级别，直到设置另一个访问级别或类声明结束。

```
class MyClass
{
int myPrivate;
public:
int myPublic;
void publicMethod();
};
```

## 私有访问

所有成员，无论其访问级别如何，都可以在声明它们的类（称为封闭类）中访问。这是唯一可以访问私有成员的地方。

```
class MyClass
{
// 无限制访问
public: int myPublic;
// 仅定义类或派生类
protected: int myProtected;
// 仅定义类
private: int myPrivate;
void test()
{
myPublic = 0; // 允许
myProtected = 0; // 允许
myPrivate = 0; // 允许
}
};
```

## 受保护访问

受保护成员也可以从派生类内部访问，但不能从不相关的类访问。

```
class MyChild : public MyClass
{
void test()
{
myPublic = 0; // 允许
myProtected = 0; // 允许
myPrivate = 0; // 不可访问
}
};
```

## 公有访问

公有访问允许从代码中的任何位置进行无限制的访问。

```
class OtherClass
{
void test(MyClass& c)
{
c.myPublic = 0; // 允许
c.myProtected = 0; // 不可访问
c.myPrivate = 0; // 不可访问
}
};
```

## 访问级别指南

作为指南，在选择访问级别时，通常最好使用限制性最强的级别。这是因为成员能被访问的地方越多，它被错误访问的地方就越多，这会使代码更难调试。使用限制性访问级别还能让你更容易地修改类，而不会破坏使用该类的其他程序员的代码。

在实际编码中，字段应始终为`private`，并且只能通过`public`或`protected`的getter和setter方法暴露。这有助于确保字段被正确访问，因为setter可以检查赋给特定字段的值是否有效。通过省略getter或setter方法，还可以限制字段只能从类外部进行写入或读取访问。

```
class Person
{
private:
int age;
public:
// Setter
void setAge(int a)
{
if (age > 200) age = 200;
else if (age < 0) age = 0;
else age = a;
}
// Getter
int getAge()
{
return age;
}
};
```

## 友元类和友元函数

通过将某个类声明为友元，可以允许该类访问另一个类的私有和受保护成员。这是通过使用 `friend` 修饰符来实现的。友元被允许访问定义该友元的类中的所有成员，但反之则不行。

```
class MyClass
{
int myPrivate;
// 授予 OtherClass 访问权限
friend class OtherClass;
};
class OtherClass
{
void test(MyClass& c) {
c.myPrivate = 0; // 允许
}
};
```

同样，另一个类的方法可以被标记为友元，以允许其访问定义类中的所有成员。

```
class MyClass;
class OtherClass
{
public:
void test(MyClass& c);
void test2(MyClass& c);
};
class MyClass
{
int myPrivate;
friend void OtherClass::test(MyClass&);
};
void OtherClass::test(MyClass& c) {
c.myPrivate = 0; // 允许
}
void OtherClass::test2(MyClass& c) {
c.myPrivate = 0; // 不允许
}
```

全局函数也可以被声明为某个类的友元，以获得相同级别的访问权限。

```
class MyClass
{
int myPrivate;
// 授予 myFriend 访问权限
friend void myFriend(MyClass& c);
};
void myFriend(MyClass& c) {
c.myPrivate = 0; // 允许
}
```

## 公有、受保护和私有继承

在 C++ 中继承类时，可以更改继承成员的访问级别。`public`继承允许所有成员保持其原始访问级别。`protected`继承将公有成员的访问级别降低为受保护。`private`继承将所有继承的成员限制为私有访问。

```
class MyChild : private MyClass
{
// myPublic 现在是私有
// myProtected 现在是私有
// myPrivate 现在是私有
};
```

`private`是默认的继承级别，尽管`public`继承几乎是唯一常用的方式。