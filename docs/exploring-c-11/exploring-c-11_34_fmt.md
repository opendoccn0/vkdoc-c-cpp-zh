# 34. 更多关于成员函数的内容

**摘要**

成员函数和构造函数比你目前所学到的更有趣。本探索将继续揭示它们的奥秘。

## 重新审视项目 1

关于项目 1（探索 28），你觉得最令人沮丧的是什么？如果你和我一样（虽然为了你自己，我希望你不是），你可能会对必须定义几个独立的向量来存储一组记录感到失望。然而，在不知道类的情况下，那是唯一可行的方法。既然你已经了解了类，就可以修复这个程序了。编写一个类定义来存储一条记录。有关详细信息，请参考探索 28。总结一下，每条记录记录了一个以厘米为单位的整数身高、一个以千克为单位的整数体重、计算出的 BMI（你可以将其四舍五入为整数）、该人的性别（字母 `'M'` 或 `'F'`）以及该人的姓名（一个 `string`）。

接下来，编写一个 `read` 成员函数，该函数从 `istream` 读取一条记录。它接受两个参数：一个 `istream` 和一个整数。通过写入 `std::cout` 来提示用户输入每条信息。整数参数是记录编号，你可以在提示中使用它。编写一个 `print` 成员函数，用于打印一条记录；它接受一个 `ostream` 和一个整数阈值作为参数。

最后，修改程序以利用你编写的新类。将你的解决方案与我的解决方案进行比较，如清单 34-1 所示。

### 清单 34-1. 新的 BMI 程序

```cpp
#include <algorithm>
#include <cstdlib>
#include <iomanip>
#include <iostream>
#include <limits>
#include <locale>
#include <string>
#include <vector>

/// 根据以厘米为单位的身高和以千克为单位的体重计算身体质量指数。
int compute_bmi(int height, int weight)
{
    return static_cast<int>(weight * 10000 / (height * height) + 0.5);
}

/// 跳过输入行的其余部分。
void skip_line(std::istream& in)
{
    in.ignore(std::numeric_limits<int>::max(), '\n');
}

/// 表示一个人的记录，存储该人的姓名、身高、体重、
/// 性别和身体质量指数（BMI），该指数根据身高和体重计算得出。
struct record
{
    record() : height_{0}, weight_{0}, bmi_{0}, sex_{'?'}, name_{}
    {}

    /// 获取此记录，覆盖数据成员。
    /// 为简洁起见，省略了错误检查。
    /// @return 成功返回 true，遇到 eof 或输入失败返回 false
    bool read(std::istream& in, int num)
    {
        std::cout << "姓名 " << num << ": ";
        std::string name{};
        if (not std::getline(in, name))
            return false;

        std::cout << "身高 (cm): ";
        int height{};
        if (not (in >> height))
            return false;
        skip_line(in);

        std::cout << "体重 (kg): ";
        int weight{};
        if (not (in >> weight))
            return false;
        skip_line(in);

        std::cout << "性别 (M 或 F): ";
        char sex{};
        if (not (in >> sex))
            return false;
        skip_line(in);
        sex = std::toupper(sex, std::locale());

        // 仅在成功读取所有信息后，才将信息存储到数据成员中。
        name_ = name;
        height_ = height;
        weight_ = weight;
        sex_ = sex;
        bmi_ = compute_bmi(height_, weight_);
        return true;
    }

    /// 将此记录打印到 @p out。
    void print(std::ostream& out, int threshold)
    {
        out << std::setw(6) << height_
            << std::setw(7) << weight_
            << std::setw(3) << sex_
            << std::setw(6) << bmi_;
        if (bmi_ >= threshold)
            out << '*';
        else
            out << ' ';
        out << ' ' << name_ << '\n';
    }

    int height_;       ///< 以厘米为单位的身高
    int weight_;       ///< 以千克为单位的体重
    int bmi_;          ///< 身体质量指数
    char sex_;         ///< 'M' 表示男性，'F' 表示女性
    std::string name_; ///< 人的姓名
};

/**
 * 打印表格。
 * 打印身高、体重、性别、BMI 和姓名的表格。
 * 仅打印性别与 @p sex 匹配的记录。
 * 在每个表格的末尾，打印平均和中位 BMI。
 */
void print_table(char sex, std::vector<record>& records, int threshold)
{
    std::cout << "身高(cm) 体重(kg) 性别  BMI  姓名\n";
    float bmi_sum{};
    long int bmi_count{};
    std::vector<int> tmpbmis{}; // 仅存储被打印的 BMI，以便计算中位数
    for (auto rec : records)
    {
        if (rec.sex_ == sex)
        {
            bmi_sum = bmi_sum + rec.bmi_;
            ++bmi_count;
            tmpbmis.push_back(rec.bmi_);
            rec.print(std::cout, threshold);
        }
    }
    // 如果向量非空，则输出基本统计量。
    if (bmi_count != 0)
    {
        std::cout << "平均 BMI = "
                  << std::setprecision(1) << std::fixed << bmi_sum / bmi_count
                  << '\n';
        // 中位数 BMI 的处理稍显复杂。简单的方法是排序
        // 向量，然后选出中间的一个或两个元素。
        std::sort(tmpbmis.begin(), tmpbmis.end());
        std::cout << "中位数 BMI = ";
        // 中位数元素的索引。
        std::size_t i{tmpbmis.size() / 2};
        if (tmpbmis.size() % 2 == 0)
            std::cout << (tmpbmis.at(i) + tmpbmis.at(i-1)) / 2.0 << '\n';
        else
            std::cout << tmpbmis.at(i) << '\n';
    }
}

/** 计算 BMI 的主程序。 */
int main()
{
    std::locale::global(std::locale{""});
    std::cout.imbue(std::locale{});
    std::cin.imbue(std::locale{});
    std::vector<record> records{};
    int threshold{};
    std::cout << "输入 BMI 阈值: ";
    if (not (std::cin >> threshold))
        return EXIT_FAILURE;
    skip_line(std::cin);

    std::cout << "输入每个人的姓名、身高（厘米）"
                 "和体重（公斤）:\n";

    record rec{};
    while (rec.read(std::cin, records.size()+1))
    {
        records.push_back(rec);
    }
    print_table('M', records, threshold);
    std::cout << '\n';
    print_table('F', records, threshold);
}
```

## 常量成员函数

```cpp
std::cout << "BMI = " << rec.bmi_ << '\n';
}
// 输出数据。
std::cout << "\n\n 男性数据\n";
print_table('M', records, threshold);
std::cout << "\n 女性数据\n";
print_table('F', records, threshold);
}
```

内容很多，需要慢慢消化。我会在这里等你读完。面对一个需要阅读和理解的新类时，先从阅读注释（如果有的话）开始。一种方法是先快速浏览类，识别出成员（函数和数据），然后重新阅读类以深入理解成员函数。一次只攻克一个成员函数。

你可能会问，为什么我没有重载 `>>` 和 `<<` 运算符来读写 `record` 对象。程序的需求比这些运算符所能提供的要复杂一些。例如，读取一个 `record` 还涉及打印提示信息，并且每个提示都包含一个序号，这样用户就知道要输入哪个记录。某些记录的打印方式会因阈值而异。`>>` 运算符没有便捷的方式来指定阈值。重载 I/O 运算符对于简单类型来说很好，但通常不适用于更复杂的情况。

仔细看看 `print_table` 函数。注意到它的参数有什么不寻常或可疑的地方吗？`records` 参数是通过引用传递的，但该函数从未修改它，因此你实际上应该将其作为对 `const` 的引用来传递。请继续做出这个修改。会发生什么？

*   \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

*   \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

你应该会看到编译器报错。当 `records` 是 `const` 时，`auto rec : records` 的类型也必须将 `rec` 声明为 `const`。因此，当 `print_table` 调用 `rec.print()` 时，在 `print()` 函数内部，`this` 指向一个 `const record` 对象。尽管 `print()` 没有修改 `record` 对象，但它有可能修改，编译器必须考虑到这种可能性。你必须告诉编译器 `print()` 是安全的，并且不会修改任何数据成员。通过在 `print()` 函数签名和函数体之间添加 `const` 修饰符来实现。清单 34-2 展示了 `print` 成员函数的新定义。

**清单 34-2. 为 `print` 添加 `const` 修饰符**

```cpp
/// 将此记录输出到 @p out。
void print(std::ostream& out, int threshold)
const
{
out << std::setw(6) << height_
<< std::setw(7) << weight_
<< std::setw(3) << sex_
<< std::setw(6) << bmi_;
if (bmi_ >= threshold)
out << '*';
else
out << ' ';
out << ' ' << name_ << '\n';
}
```

作为一般规则，对于任何不修改数据成员的成员函数，都使用 `const` 修饰符。这确保了当你拥有一个 `const` 对象时，可以调用该成员函数。复制清单 33-4 中的代码，并在适当的位置添加 `const` 修饰符进行修改。将你的结果与清单 34-3 中的结果进行比较。

**清单 34-3. `point` 类的 `const` 成员函数**

```cpp
#include <cmath> // 用于 sqrt 和 atan2
struct point
{
/// 到原点的距离。
double distance()
const
{
return std::sqrt(x*x + y*y);
}
/// 相对于 x 轴的角度。
double angle()
const
{
return std::atan2(y, x);
}
/// 为 x 和 y 添加偏移量。
void offset(double off)
{
offset(off, off);
}
/// 为 x 添加偏移量，为 y 添加偏移量
void offset(double xoff, double yoff)
{
x = x + xoff;
y = y + yoff;
}
/// 缩放 x 和 y。
void scale(double mult)
{
this->scale(mult, mult);
}
/// 缩放 x 和 y。
void scale(double xmult, double ymult)
{
this->x = this->x * xmult;
this->y = this->y * ymult;
}
double x;
double y;
};
```

`scale` 和 `offset` 函数会修改数据成员，因此它们不能是 `const`。`angle` 和 `distance` 成员函数不修改任何成员，因此它们是 `const`。

给定一个 `point` 变量，你可以调用任何成员函数。然而，如果对象是 `const`，你只能调用 `const` 成员函数。最常见的情况是，当你在另一个函数中发现自己有一个 `const` 对象，并且该对象是通过对 `const` 的引用传递的，如清单 34-4 所示。

**清单 34-4. 调用 `const` 和非 `const` 成员函数**

```cpp
#include <cmath>
#include <iostream>
// 使用与清单 34-3 相同的 point 定义
… 为简洁起见省略 …

void print_polar(point const& pt)
{
std::cout << "{ r=" << pt.distance() << ", angle=" << pt.angle() << " }\n";
}

void print_cartesian(point const& pt)
{
std::cout << "{ x=" << pt.x << ", y=" << pt.y << " }\n";
}

int main()
{
point p1{}, p2{};
double const pi{3.141592653589792};
p1.x = std::cos(pi / 3);
p1.y = std::sin(pi / 3);
print_polar(p1);
print_cartesian(p1);
p2 = p1;
p2.scale(4.0);
print_polar(p2);
print_cartesian(p2);
p2.offset(0.0, -2.0);
print_polar(p2);
print_cartesian(p2);
}
```

成员函数的另一个常见用途是限制对数据成员的访问。想象一下，如果一个使用 BMI `record` 类型的程序意外修改了 `bmi_` 成员会发生什么。更好的设计是让你可以调用 `bmi()` 函数来获取 BMI，但隐藏 `bmi_` 数据成员，以防止意外修改。你可以防止此类意外，下一次探索将向你展示如何做到这一点。