# 20. 观察者

观察者模式是一种流行且必要的模式，因此令人惊讶的是，与其他语言（例如 C#）不同，C++ 和标准库都没有提供现成的实现。尽管如此，一个安全、正确实现的观察者（如果存在这样的东西）在技术上是复杂的构造，因此在本章中，我们将详细研究它的所有细节。

## 属性观察者

人会变老。这是生活的事实。但当一个人年长一岁时，我们可能想在他们生日时祝贺他们。但如何做到呢？给定如下定义：

```cpp
struct Person
{
    int age;
    Person(int age) : age{age} {}
};
```

我们如何知道一个人的 `age` 发生了变化？我们不知道。要观察变化，我们可以尝试轮询：每 100 毫秒读取一次人的年龄，并将新值与之前的值进行比较。这种方法可行，但很繁琐且不可扩展。我们需要更聪明地处理这个问题。

我们知道我们希望在每次*写入*一个人的 `age` 字段时得到通知。好吧，捕获这一点的唯一方法是创建一个设置器，即：

```cpp
struct Person
{
    int get_age() const { return age; }
    void set_age(const int value) { age = value; }
private:
    int age;
};
```

设置器 `set_age()` 正是我们可以通知任何关心 `age` 实际上已发生变化的地方。但如何通知呢？

## Observer<T>

一种方法是定义一个基类，任何希望获取 `Person` 变更通知的类都需要继承它：

```cpp
struct PersonListener
{
    virtual void person_changed(Person& p,
                                const string& property_name) = 0;
};
```

然而，这种方法相当受限，因为属性变更可能发生在 `Person` 以外的类型上，我们不想为此再衍生出额外的类。下面是一个更通用的方案：

```cpp
template <typename T>
struct Observer
{
    virtual void field_changed(T& source,
                               const string& field_name) = 0;
};
```

`field_changed()` 中的两个参数，希望不言自明。第一个参数是实际发生字段变更的对象的引用，第二个参数是字段的名称。是的，名称以 `string` 形式传递，这确实会损害代码的可重构性（如果字段名变了怎么办？）。^(³³)

这个实现允许我们观察 `Person` 类的变更，例如，将其写入命令行：

```cpp
struct ConsolePersonObserver : Observer<Person>
{
    void field_changed(Person& source, const string& field_name) override
    {
        if (field_name == "age")
        {
            cout << "Person's age has changed to "
                 << source.get_age() << ".\n";
        }
    }
};
```

我们引入的这种灵活性，允许我们观察多个类的属性变更。例如，如果我们在系统中加入 `Creature` 类，现在可以同时观察两者：

```cpp
struct ConsolePersonObserver : Observer<Person>, Observer<Creature>
{
    void field_changed(Person& source, ...) { ... }
    void field_changed(Creature& source, ...) { ... }
};
```

另一种替代方案是使用 `std::any` 并放弃泛型实现。试试看！

## Observable<T>

让我们回到 `Person` 类。由于它即将成为一个可观察类，它必须承担新的职责，即：

*   维护一个私有列表，记录所有对 `Person` 变更感兴趣的观察者
*   允许观察者 `subscribe()/unsubscribe()` 对 `Person` 的变更
*   当实际发生变更时，通过 `notify()` 通知所有观察者

所有这些功能都可以方便地移到一个单独的基类中，以避免为每个潜在的可观察对象重复实现：

```cpp
template <typename T>
struct Observable
{
    void notify(T& source, const string& name) { ... }
    void subscribe(Observer<T>* f) { observers.push_back(f); }
    void unsubscribe(Observer<T>* f) { ... }
private:
    vector<Observer<T>*> observers;
};
```

`subscribe()` 方法只是将一个新的观察者添加到私有的观察者列表中。这个观察者列表不向任何人暴露——甚至不向派生类暴露。我们不希望人们随意操作这个集合。

接下来，我们需要实现 `notify()`。思路很简单——遍历每个观察者，并依次调用其 `field_changed()`：

```cpp
void notify(T& source, const string& name)
{
    for (auto obs : observers)
        obs->field_changed(source, name);
}
```

不过，仅仅继承 `Observable<T>` 是不够的：我们的类还需要在字段发生变更时主动调用 `notify()`。

以 setter `set_age()` 为例。它现在有三项职责：

*   检查名称是否真的发生了变化。如果 `age` 是 20，而我们又要将其赋值为 20，那么执行任何赋值或通知都没有意义。
*   将字段赋值为适当的值。
*   使用正确的参数调用 `notify()`。

因此，`set_age()` 的新实现如下所示：

```cpp
struct Person : Observable<Person>
{
    void set_age(const int age)
    {
        if (this->age == age) return;
        this->age = age;
        notify(*this, "age");
    }
private:
    int age;
};
```

## 连接观察者与可观察对象

现在，我们可以开始使用我们创建的基础设施来获取 `Person` 字段变更的通知了（实际上，我们可以称它们为*属性*）。以下是我们的观察者样貌的提醒：

```cpp
struct ConsolePersonObserver : Observer<Person>
{
    void field_changed(Person& source,
                       const string& field_name) override
    {
        cout << "Person's " << field_name << " has changed to "
             << source.get_age() << ".\n";
    }
};
```

以下是使用方式：

```cpp
Person p{ 20 };
ConsolePersonObserver cpo;
p.subscribe(&cpo);
p.set_age(21); // Person's age has changed to 21.
p.set_age(22); // Person's age has changed to 22.
```

只要你不关心属性依赖和线程安全/重入问题，你可以就此打住，采用这个实现并开始使用它。如果你想了解更复杂方法的讨论，请继续阅读。

## 依赖问题

年满 16 岁（在你的国家可能不同）的人可以投票。因此，假设我们希望在一个人投票权发生变化时得到通知。首先，假设我们的 `Person` 类型有以下 getter：

```cpp
bool get_can_vote() const { return age >= 16; }
```

注意，`get_can_vote()` 没有后备字段，也没有 setter（我们*可以*引入这样一个字段，但这显然是多余的），然而我们仍然觉得有义务对其调用 `notify()`。但怎么做呢？好吧，我们可以尝试找出是什么*导致*了 `can_vote` 的变化……没错，是 `set_age()`！所以，如果我们想获得投票状态变化的通知，这些通知需要在 `set_age()` 中完成。准备好了，你会大吃一惊的！

```cpp
void set_age(int value)
{
    if (age == value) return;
    auto old_can_vote = can_vote(); // 存储旧值
    age = value;
    notify(*this, "age");
    if (old_can_vote != can_vote()) // 检查值是否已变化
        notify(*this, "can_vote");
}
```

这个函数内部发生了太多事情。我们不仅检查 `age` 是否改变，还检查 `can_vote` 是否改变并对其发出通知！你大概能猜到这种方法扩展性不好，对吧？想象一下 `can_vote` 依赖于*两个*字段，比如 `age` 和 `citizenship`——这意味着它们的 setter 都必须处理 `can_vote` 的通知。如果 `age` 还以这种方式影响其他十个属性呢？这是一个不可行的解决方案，会导致代码脆弱且难以维护，因为变量之间的关系需要手动跟踪。

在这种情况下，`can_vote` 是 `age` 的一个*依赖属性*。依赖属性的挑战本质上就是 Excel 等工具面临的挑战：给定不同单元格之间的众多依赖关系，当其中一个单元格发生变化时，你如何知道哪些单元格需要重新计算？

当然，属性依赖关系*可以*通过某种 `map<string, vector<string>>` 来表达，该映射会维护一个受某个属性影响的属性列表（或者反过来，所有影响某个特定属性的属性）。遗憾的是，这个映射必须手动定义，并且使其与实际代码保持同步相当棘手。

## 取消订阅与线程安全

我此前忽略讨论的一个问题是观察者如何从可观察对象中执行 `unsubscribe()`（取消订阅）。通常，你需要将自己从观察者列表中移除，在单线程场景下，这只需如下操作：

```cpp
void unsubscribe(Observer<T>* observer)
{
    observers.erase(
        remove(observers.begin(), observers.end(), observer),
        observers.end());
};
```

虽然从技术上讲，使用 erase-remove 惯用法是正确的，但它仅在单线程场景下有效。`std::vector` 并非线程安全，因此，如果同时调用 `subscribe()` 和 `unsubscribe()`，由于这两个方法都会修改 vector，可能会导致意外后果。

这个问题很容易解决，只需为可观察对象的所有操作加锁即可：

```cpp
template <typename T>
struct Observable
{
    void notify(T& source, const string& name)
    {
        scoped_lock lock{ mtx };
        ...
    }
    void subscribe(Observer<T>* f)
    {
        scoped_lock lock{ mtx };
        ...
    }
    void unsubscribe(Observer<T>* o)
    {
        scoped_lock lock{ mtx };
        ...
    }
private:
    vector<Observer<T>*> observers;
    mutex mtx;
};
```

另一个非常可行的替代方案是使用 PPL/TPL 中的 `concurrent_vector` 之类的容器。^(³⁴) 当然，这会失去顺序保证（换句话说，连续添加两个对象并不能保证它们按顺序收到通知），但它确实能让你免于自行管理锁。

## 重入问题

上一个实现通过对三个关键方法中的任何一个在需要时加锁，提供了一定的线程安全性。但现在让我们设想以下场景：你有一个 `TrafficAdministration` 组件，它会持续监控一个人，直到其达到法定驾驶年龄。当这个人 17 岁时，该组件取消订阅：

```cpp
struct TrafficAdministration : Observer<Person>
{
    void field_changed(
        Person& source, const string& field_name) override
    {
        if (field_name == "age")
        {
            if (source.get_age() < 17)
                cout << "嘿，你还不到驾驶年龄！\n";
            else
            {
                // 哦，好吧，他们够年龄了，我们不再监控他们了
                cout << "我们不再关心了！\n";
                source.unsubscribe(this);
            }
        }
    }
};
```

当年龄变为 17 岁时，整个调用链将是：

`notify() -> field_changed() -> unsubscribe()`

这是一个问题，因为在 `unsubscribe()` 中，我们最终会尝试获取一个已经被占用的锁。这是一个*重入*问题。有几种不同的方式来处理这个问题：

*   一种方法是直接禁止此类情况发生。毕竟，至少在这个特定案例中，重入的发生是非常明显的。

*   另一种方法是放弃从集合中移除元素的想法。相反，我们可以采用类似下面的做法：

```cpp
void unsubscribe(Observer<T>* o)
{
    auto it = find(observers.begin(), observers.end(), o);
    if (it != observers.end())
        *it = nullptr;
}
```

然后，在 `notify()` 时，你只需要增加一个额外的检查：

```cpp
void notify(T& source, const string& name)
{
    for (auto obs : observers)
        if (obs)
            obs->field_changed(source, name);
}
```

当然，这只能解决 `notify()` 和 `subscribe()` 之间可能存在的争用。例如，如果你同时执行 `subscribe()` 和 `unsubscribe()`，这仍然是对集合的并发修改——并且仍然可能失败。因此，至少你可能需要在那里保留一个锁。

还有一种可能性是在 `notify()` 中复制整个集合。你*确实*仍然需要锁；只是不将其应用于通知过程。我的意思是：

```cpp
void notify(T& source, const string& name)
{
    vector<Observer<T>*> observers_copy;
    {
        lock_guard lock{ mtx };
        observers_copy = observers;
    }
    for (auto obs : observers_copy)
        if (obs)
            obs->field_changed(source, name);
}
```

在这个实现中，我们确实获取了锁，但是，到我们调用 `field_changed` 时，锁已经被释放了，因为它只创建在用于复制 vector 的人为作用域内。我不担心这里的效率问题，因为一个指针 vector 占用的内存并不多。

最后，总是可以用 `recursive_mutex` 替换 `mutex`。一般来说，大多数开发者都讨厌递归互斥锁（在 StackOverflow 上可以找到大量证据），这不仅是因为性能影响，更多是因为在大多数情况下（就像观察者示例一样），如果你能稍微改进代码设计，就可以使用普通的非递归变体来解决问题。

这里还有一些我们尚未讨论的有趣的实际问题。它们包括：

*   如果同一个观察者被添加两次会发生什么？
*   如果允许重复的观察者，`unsubscribe()` 会移除每一个实例吗？
*   如果我们使用不同的容器，行为会受到什么影响？例如，我们决定使用 `std::set` 或 `boost::unordered_set` 来防止重复；这对常规操作意味着什么？
*   如果我想要按优先级排序的观察者呢？

一旦你的基础扎实了，这些以及其他实际问题都是可以处理的。我们在此不再花更多时间讨论它们。

## 使用 Boost.Signals2 的观察者模式

有许多预打包的观察者模式实现，其中最著名的可能是 Boost.Signals2 库。^(³⁵) 本质上，这个库提供了一个名为 `signal` 的类型，它在 C++ 术语中代表一个*信号*（在其他地方称为*事件*）。可以通过提供一个函数或 lambda 来订阅这个信号。也可以取消订阅，并且当你想要通知时，可以触发它。

使用 Boost.Signals2，我们可以定义 `Observable<T>`：

```cpp
template <typename T>
struct Observable
{
    signal<void(T&, const string&)> property_changed;
};
```

其调用方式如下：

```cpp
struct Person : Observable<Person>
{
    ...
    void set_age(const int age)
    {
        if (this->age == age) return;
        this->age = age;
        property_changed(*this, "age");
    }
};
```

API 的实际使用会直接使用 `signal`，当然，除非你决定添加成员函数以使其更简单：

```cpp
Person p{123};
auto conn = p.property_changed.connect([](Person&, const string& prop_name)
{
    cout << prop_name << " has been changed" << endl;
});
p.set_age(20); // age has been changed
// 稍后，可选地
conn.disconnect();
```

`connect()` 调用的结果是一个 `connection` 对象，当你不再需要来自该信号的通知时，也可以使用它来取消订阅。

## 观点

属性观察器存在一个巨大且显而易见的问题：这种方式具有侵入性，明显违背了关注点分离的原则。变更通知本身是一个独立的关注点，因此将其直接嵌入领域对象中可能并非最佳选择——尤其考虑到这只是众多关注点之一（其他还包括验证、自动数据类型转换等），而这些关注点可能在领域已经明确定义后的后期阶段才会显现。

因此，假设你决定改变主意，从使用`Observable<T>`转向使用某种完全不同的结构。如果你已经在领域对象中到处散布了`Observable`，那么你将不得不逐一仔细检查每个对象，修改每个属性以使用新的范式，更不用说你还得修改那些类，使其停止使用旧接口并开始使用新接口。这既繁琐又容易出错，正是我们试图避免的情况。

那么，如果你希望变更通知在发生变更的对象外部处理，应该将它们添加到哪里呢？这应该不难——毕竟，我们已经见过像装饰器（Decorator）这样的模式，正是为此目的而设计的。

一种方法是在你的领域对象前面放置另一个对象，由它来处理变更通知以及其他事务。这就是我们通常所说的`视图`——例如，它会被绑定到用户界面。

要使用视图，你需要保持对象的简洁，使用普通的属性（甚至公共字段！），而不添加任何额外的行为：
```
struct Person
{
string name;
};
```
事实上，保持数据对象尽可能简单是值得的；这就是在 Kotlin 等语言中所说的`数据类`。现在你要做的是在对象之上构建一个视图。该视图可以包含其他关注点，包括属性观察器：
```
struct PersonView : Observable
{
explicit PersonView(const Person& person)
: person(person) {}
string& get_name()
{
return person.name;
}
void set_name(const string& value)
{
if (value != person.name) return;
person.name = value;
property_changed(person, "name");
}
protected:
Person& person;
};
```
我们创建的这个视图，当然，就是一个装饰器。它用执行通知的 getter/setter 包装了底层对象。如果你需要更复杂的功能，这里就是添加它们的地方。

现在，视图构建完成后，它可以被插入到应用程序的其他部分。例如，如果你的应用有一个带有可编辑文本字段的用户界面，该字段可以与视图中的`name` getter 和 setter 进行交互。

## 总结

让我们回顾一下实现观察者模式时的主要设计决策：

*   决定你希望可观察对象传达哪些信息。例如，如果你正在处理字段/属性的变更，你可以包含属性的名称。你也可以指定旧值/新值，但传递类型可能会带来问题。

*   你希望观察者是整个类，还是只接受一个虚函数列表？

*   你希望如何处理观察者取消订阅？
    *   如果你不打算支持取消订阅，恭喜你，你将在实现`Observer`时节省大量精力，因为在重入场景中没有移除问题。
    *   如果你计划支持显式的`unsubscribe()`函数，也许你不想在函数内部直接进行擦除-移除操作，而是将元素标记为待移除，稍后再移除它们？
    *   如果你不喜欢在（可能为空的）原始指针上进行分发的想法，可以考虑使用`weak_ptr`代替。

*   `Observer<T>`的函数是否会从多个不同的线程中被调用？如果是，你需要保护你的订阅列表：
    *   你可以在所有相关函数上放置一个`scoped_lock`。
    *   或者你可以使用线程安全的集合，例如 TBB/PPL 的`concurrent_vector`。你会失去顺序保证，但获得了线程安全，这是一个不错的权衡。

*   是否允许来自同一源的多次订阅？如果允许，你就不能使用`std::set`。

毫无疑问，本章中展示的一些代码是过度思考和过度设计问题的例子，其复杂程度远超大多数人的需求。

遗憾的是，并没有一个能完美满足所有条件的观察者模式实现。无论你选择哪种实现，都需要做出一些妥协。

脚注 1   2   3