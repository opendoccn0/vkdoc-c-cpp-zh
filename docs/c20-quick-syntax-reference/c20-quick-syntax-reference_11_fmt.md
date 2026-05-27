# 12. 类

类是用于创建对象的模板。要定义一个类，需要使用关键字 `class`，后跟名称、代码块和分号。类的一个常见命名约定是使用混合大小写，即每个单词的首字母大写。

```cpp
class MyRectangle {};
```

类成员可以在类内部声明；两种主要类型是字段和方法。*字段*是变量，它们保存对象的状态。*方法*是函数，它们定义了对象能做什么。

```cpp
class MyRectangle
{
    int x, y;
};
```

## 类方法

属于类的方法通常作为原型在类内部声明，而实际实现则放在类定义之后。类外的方法名需要以类名和作用域解析运算符作为前缀，以指明该方法定义属于哪个类。

```cpp
class MyRectangle
{
    int x, y;
    int getArea();
};

int MyRectangle::getArea() { return x * y; }
```

## 内联方法

如果方法很短，并且希望向编译器建议将该方法的代码插入（内联）到调用者的代码中，一种方法是在方法定义中包含 `inline` 关键字。

```cpp
inline int MyRectangle::getArea() { return x * y; }
```

更便捷的方法就是直接在类内部定义该方法。这会隐式地向编译器建议该方法应该被内联。

```cpp
class MyRectangle
{
    int x, y;
    int getArea() { return x * y; }
};
```

## 对象创建

现在类定义已经完成。要使用它，首先需要创建一个该类的对象，也称为*实例*。这可以通过与声明变量相同的方式来完成。

```cpp
int main()
{
    MyRectangle r; // 对象创建
}
```

## 访问对象成员

在访问对象所包含的成员之前，需要在类定义中使用 `public` 关键字后跟冒号将它们声明为公有成员。如果没有这个关键字，成员默认具有私有访问权限，从而无法在类定义外部访问。

```cpp
class MyRectangle
{
public:
    int x, y;
    int getArea() { return x * y; }
};
```

现在，可以通过实例名称后的点运算符（`.`）来访问该对象的成员。

```cpp
r.x = 10;
r.y = 5;
int z = r.getArea(); // 50 (5*10)
```

基于一个类可以创建任意数量的对象，每个对象都将拥有自己独立的字段和方法集。

```cpp
MyRectangle r2; // MyRectangle 的另一个实例
r2.x = 25; // 与 r.x 不同
```

当使用对象指针时，箭头运算符（`->`）允许访问对象的成员。该运算符的行为类似于点运算符，区别在于它首先解引用指针。它专门用于指向对象的指针。

```cpp
MyRectangle r;
MyRectangle *p = &r; // 对象指针
r.x = 2;
r.y = 3;
p->getArea(); // 6 (2*3)
(*p).getArea(); // 替代语法
```

## 前向声明

类与函数一样，必须在被引用之前进行声明。如果类定义没有出现在对该类的首次引用之前，则可以在引用之上指定一个类原型。

```cpp
class MyClass; // 类原型
```

这种前向声明允许类在任何不需要完全定义的上下文中被引用。

```cpp
class MyClass; // 类原型
// ...
MyClass* p; // 允许
MyClass f(MyClass&); // 允许
MyClass o; // 错误，需要定义
sizeof(MyClass); // 错误，需要定义
```

请注意，即使有原型，在类被定义之前仍然不能创建该类的对象。