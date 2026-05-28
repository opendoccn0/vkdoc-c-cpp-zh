# 二十六、练习

## 26.1 继承

写一个程序，定义一个叫 `Person` 的基类。该类有以下成员:

*   名为 `name` 的类型为 `std::string` 的数据成员
*   单参数，用户定义的构造器，初始化 `name`
*   一个类型为 `std::string` 的 getter 函数，名为 `getname()`，返回 `name` 的值

然后，编写一个名为 `Student` 的类，它继承了类 `Person`。类 `Student` 有以下成员:

*   名为 `semester` 的整数数据成员
*   用户提供的构造器，用于初始化 `name` 和 `semester` 字段
*   一个类型为 `int` 的 getter 函数，名为 `getsemester()`，返回 `semester` 的值

简而言之，我们将有一个基类 `Person`，并在派生的 `Student` 类中扩展它的功能:

```cpp
#include <iostream>
#include <string>

class Person
{
private:
    std::string name;
public:
    explicit Person(const std::string& aname)
        : name{ aname }
    {}

    std::string getname() const { return name; }
};

class Student : public Person
{
private:
    int semester;
public:
    Student(const std::string& aname, int asemester)
        : Person::Person{ aname }, semester{ asemester }
    {}

    int getsemester() const { return semester; }

};

int main()
{
    Person person{ "John Doe." };
    std::cout << person.getname() << '\n';

    Student student{ "Jane Doe", 2 };
    std::cout << student.getname() << '\n';
    std::cout << "Semester is: " << student.getsemester() << '\n';
}
```

说明:我们有两个类，一个是基类(`Person`)，一个(`Student`)是派生类。单参数构造器应该用 `explicit` 标记，以防止编译器进行隐式转换。`Person` 用户提供的单参数构造器就是这种情况:

```cpp
explicit Person(const std::string& aname)
    : name{ aname }
{}
```

不修改成员字段的成员函数应该标记为 `const`。成员函数中的 `const` 修饰符保证函数不会修改数据成员，并且更易于编译器优化代码。两个 `getname()` 都是这种情况:

```cpp
std::string getname() const { return name; }
```

和 `getsemester()` 成员函数:

```cpp
int getsemester() const { return semester; }
```

`Student` 类继承自 `Person` 类，并附加数据字段 `semester` 和成员函数 `getsemester()`。`Student` 类拥有基类所拥有的一切，并且通过添加新的字段扩展了基类的功能。`Student` 的用户提供的构造器使用其初始化列表中的基类构造器来初始化 `name` 字段:

```cpp
Student(const std::string& aname, int asemester)
    : Person::Person{ aname }, semester{ asemester }
{}
```

在 `main()` 程序中，我们实例化了两个类:

```cpp
Person person{ "John Doe." };
```

以及:

```cpp
Student student{ "Jane Doe", 2 };
```

并调用它们的成员函数:

```cpp
person.getname();
```

以及:

```cpp
student.getname();
student.getsemester();
```

> **Important**
>
> 在本书的后面，当我们讨论智能指针时，我们将做一个多态性练习。这是因为我们不想使用 `new` 和 `delete` 以及原始指针。