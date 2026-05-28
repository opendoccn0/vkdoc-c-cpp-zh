# 18. Typedef

`typedef` 声明为现有类型创建一个同义词。我们使用 `typedef` 为现有类型名创建一个*别名*。其用法遵循以下语法：

```
typedef 某种类型 我们的新名称;
```

## 基本用法

要为 `int` 类型创建一个新的同义词，并例如将其命名为 `MyInteger`，我们输入：

```
typedef int MyInteger;
```

现在，我们可以像使用 `int` 一样使用新的 `MyInteger` 别名。示例：

```
#include 
typedef int MyInteger;
int main(void)
{
MyInteger x = 123;
printf("值是: %d\n", x);
}
```

输出：

```
值是: 123
```

## 为指针类型创建别名

我们也可以为指针类型创建别名：

```
#include 
typedef char* MyString;
int main(void)
{
MyString s = "Hello World!";
printf("值是: %s\n", s);
}
```

输出：

```
值是: Hello World!
```

## 为结构体类型创建别名

要为结构体类型创建别名，我们编写：

```
#include 
typedef struct MyStruct MyStruct;
struct MyStruct
{
char c;
int x;
double d;
};
int main(void)
{
MyStruct s;
printf("已声明类型为 MyStruct 的变量 s。\n");
}
```

输出：

```
已声明类型为 MyStruct 的变量 s。
```

或者我们可以选择等效且更常用的 `typedef struct {} MyStruct;` 方法：

```
#include 
typedef struct
{
char c;
int x;
double d;
} MyStruct;
int main(void)
{
MyStruct s;
printf("已声明类型为 MyStruct 的变量 s。\n");
}
```

输出：

```
已声明类型为 MyStruct 的变量 s。
```

在这种情况下，别名 `MyStruct` 与结构体标签同名，这是允许的。现在，我们无需输入冗长的结构体类型 `struct MyStruct`，只需输入 `MyStruct` 即可。

注意

对于结构体，整个 `struct MyStruct` 字样代表类型名。为了避免输入冗长的 `struct MyStruct` 名称，我们使用 `typedef struct {} MyStruct;` 方法创建一个*类型别名*。现在我们的类型简称为 `MyStruct`。