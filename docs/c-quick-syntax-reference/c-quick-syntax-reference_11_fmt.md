# 12. 类
类是用于创建对象的模板。要定义一个类，需要使用`class`关键字，后跟名称、代码块和分号。类的命名约定是混合大小写，即每个单词的首字母应大写。

```cpp
class MyRectangle {};
```

类成员可以在类内部声明；两种主要的成员是字段和方法。字段是变量，它们保存对象的状态。方法是函数，它们定义了对象可以做什么。

```cpp
class MyRectangle
{
  int x, y;
};
```

## 类方法

属于类的方法通常作为原型在类内部声明，而实际的实现则放在类的定义之后。类外部的方法名需要以类名和作用域解析运算符作为前缀，以指明该方法定义属于哪个类。

```cpp
class MyRectangle
{
  int x, y;
  int getArea();
};

int MyRectangle::getArea() { return x * y; }
```

## 内联方法

如果方法很短，并且你想建议编译器将该函数的代码插入（内联）到调用者的代码中，一种方法是在方法的定义中使用`inline`关键字。

```cpp
inline int MyRectangle::getArea() { return x * y; }
```

一个更方便的方法就是直接在类内部定义该方法。这会隐式地向编译器建议该方法应该被内联。

```cpp
class MyRectangle
{
  int x, y;
  int getArea() { return x * y; }
};
```

## 对象创建

现在类定义已经完成。为了使用它，你首先必须创建一个该类的对象，也称为实例。这可以通过与声明变量相同的方式来完成。

```cpp
int main()
{
  MyRectangle r; // 对象创建
}
```

## 访问对象成员

在访问该对象包含的成员之前，首先需要在类定义中使用`public`关键字后跟冒号，将它们声明为公有成员。

```cpp
class MyRectangle
{
  public:
    int x, y;
    int getArea() { return x * y; }
};
```

现在，可以使用实例名后的点运算符（`.`）来访问该对象的成员。

```cpp
r.x = 10;
r.y = 5;
int z = r.getArea(); // 50 (5*10)
```

可以基于一个类创建任意数量的对象，每个对象都将拥有自己的一组字段和方法。

```cpp
MyRectangle r2; // MyRectangle 的另一个实例
r2.x = 25;      // 与 r.x 不同
```

当使用对象指针时，箭头运算符（`->`）允许访问对象的成员。该运算符的行为类似于点运算符，不同之处在于它首先解引用指针。它专门用于指向对象的指针。

```cpp
MyRectangle r;
MyRectangle *p = &r; // 对象指针
p->getArea();
(*p).getArea();      // 替代语法
```

## 前向声明

类与函数一样，必须在被引用之前进行声明。如果存在循环引用，那么改变类定义的顺序将无法解决问题。在这种情况下，需要做的是声明一个类原型。这个原型声明允许类在定义之前被引用，如下例中通过使用指针所示。请注意，即使有了原型，在类被定义之前，你仍然不能创建该类的对象。

```cpp
class MyClass; // 类原型
class OtherClass
{
  MyClass* m;
};
class MyClass
{
  OtherClass* o;
};
```