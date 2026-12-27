
目录

- [[#0. 为什么需要面向对象]]
- [[#1. 类与对象]]
- [[#2. 重载]]
- [[#3. 继承]]
- [[#4. 多态]]
- [[#5. 关系总览]]

---

## 0. 为什么需要面向对象

面向过程（C ）的核心问题：**数据和操作是分离的**。结构体里的数据完全暴露，任何函数都能改，程序若含有大量的全局变量，无人能保证数据的合法性。

面向对象（OOP）的意义：C++ 通过**类（Class）** 和**访问控制**，把数据和操作绑在了一起，从而实现了三大改变：

- 物理隔离（private）： 把数据锁在类内部使得外部代码根本碰不到。
- 唯一入口（public）： 外部想改类内部私有数据，必须调用编写者提供的**公有成员函数**。
- 统一校验： 在类的 public 函数里写好校验逻辑，只要数据进来了，就一定是合法的。

面向对象（C++）的逻辑：通过**抽象**出数据和操作数据的函数并将其打包在一起，再用访问控制保护数据，这就是**封装**；再往上，用**继承**复用已有类型，用**多态**让同一接口表现出不同行为。


示例：
```cpp
#include <cmath>
#include <iostream>

//两点间距离公式示意
// ---- C 风格：数据与操作分离，数据裸奔 ----
struct CPoint { double x, y; };

double dist(const CPoint& a, const CPoint& b) {
    return std::sqrt((a.x - b.x) * (a.x - b.x) + (a.y - b.y) * (a.y - b.y));
}

// ---- C++ 风格：数据与操作捆绑，数据受保护 ----
class Point {
    double x_, y_;                       // 外部改不了
public:
    Point(double x, double y) : x_(x), y_(y) {}
    double distTo(const Point& o) const {
        return std::sqrt((x_ - o.x_) * (x_ - o.x_) + (y_ - o.y_) * (y_ - o.y_));
    }
};

int main() {
    CPoint a{0, 0}, b{3, 4};
    a.x = -100;        // C语言结构体的语法，虽然合法但可能破坏业务约束，缺乏阻止外部的非法修改的自我保护机制
    std::cout << dist(a, b) << '\n';

    Point p(0, 0), q(3, 4);
    // p.x_ = -100   <----错误：private 成员，编译期就被拦下
    std::cout << p.distTo(q) << '\n';    // 5
}
```

这段的C++风格更好的写法：
```cpp
#include <iostream>
#include <cmath> // 引入数学库，用于使用 sqrt 函数

class Point {
private:
    double x_, y_;  // 数据私有，外部无法直接访问

public:
    // 构造函数：初始化坐标
    Point(double x = 0, double y = 0) : x_(x), y_(y) {}

    // --- 更好的写法：提供受控的 Setter 和 Getter 方法 ---
    
    void setX(double newX) {
        // 业务约束：假设合法坐标范围是 -1000 到 1000
        if (newX >= -1000.0 && newX <= 1000.0) {
            x_ = newX; 
        } else {
            std::cout << "[拦截] 错误：X坐标超出合法范围！\n";
        }
    }

    void setY(double newY) {
        if (newY >= -1000.0 && newY <= 1000.0) {
            y_ = newY; 
        } else {
            std::cout << "[拦截] 错误：Y坐标超出合法范围！\n";
        }
    }

    // const 后缀表示这个函数绝对不会修改对象内部的成员变量
    double getX() const { return x_; }
    double getY() const { return y_; }

    // --- 核心：计算两点间距离的完整实现 ---
    
    /**
     * 计算当前点到另一个点 other 的欧几里得距离
     * 参数使用 const 引用 (const Point&) 避免对象拷贝，提高效率
     * 函数末尾的 const 表示该函数不会修改当前对象的状态
     */
    double distanceTo(const Point& other) const {
        // 计算横纵坐标的差值
        double dx = x_ - other.x_;
        double dy = y_ - other.y_;
        
        // 根据勾股定理：sqrt(dx^2 + dy^2)
        return std::sqrt(dx * dx + dy * dy);
    }
};

int main() {
    // 1. 创建两个点
    Point p1(0, 0);
    Point p2(3, 4);

    // 2. 演示受控的修改（合法）
    std::cout << "尝试将 p1 的 X 坐标修改为 -100...\n";
    p1.setX(-100); 
    std::cout << "修改后 p1 的坐标为: (" << p1.getX() << ", " << p1.getY() << ")\n";

    // 3. 演示受控的修改（非法，被拦截）
    std::cout << "\n尝试将 p1 的 X 坐标修改为 9999...\n";
    p1.setX(9999); 
    std::cout << "修改失败，p1 的 X 坐标依然为: " << p1.getX() << "\n";

    // 4. 演示完整的距离计算
    // 重新设置 p1 为原点，方便计算
    p1.setX(0);
    double dist = p1.distanceTo(p2);
    
    std::cout << "\n计算结果：p1(0,0) 和 p2(3,4) 之间的距离为: " << dist << "\n"; // 预期输出 5

    return 0;
}
```




## 1. 类与对象

### 1.1 class 与 struct

**概念**：类（class）是用户自定义的类型，包括数据和操作；对象（object）是类的占据实际内存的实例。

**为什么需要**：内置类型（int、double）无法表达「学生」「账户」这类业务实体，类可把实体建模成模板，并自带属性和行为。

**语法格式**：

```cpp
class 类名 {
    访问说明符:
        成员变量;
        成员函数;
};   // 注意分号
```

 在 C++ 中，类（`class`）和结构体（`struct`）的功能几乎完全一样，它们都可以包含数据成员、成员函数、构造函数，也都支持继承和多态等面向对象的核心特性。class 与 struct 的唯一语法区别是**默认访问权限**。

```cpp
#include <iostream>

class A {
    int x;          // 默认 private
};

struct B {
    int x;          // 默认 public
};

int main() {
    A a;
    // a.x = 1;     // 错误：class 默认 private
    B b;
    b.x = 1;        // OK：struct 默认 public
    std::cout << b.x << '\n';
}
```

**易错点**：
- 类定义末尾的 `;` 不能丢
- 默认继承方式不同：`class D : B` 是 private 继承，`struct D : B` 是 public 继承
- 使用惯例：实现纯数据聚合，无需复杂逻辑保护用 struct，有行为（成员函数）、有不变量（成员变量）、需要通过**封装**来保护其内部状态不被随意修改时的用 class。


### 1.2 成员变量与成员函数

**概念**：类中的数据叫**成员变量（描述状态）**，函数叫**成员函数（描述行为）**。

**为什么需要它**：通过将数据（成员变量）和操作数据的行为（成员函数）打包在一起，行为可以直接通过**this指针机制**访问**本对象的状态**，不需要像 C 那样在编写和调用函数时需要传送结构体指针。

**语法格式**：成员函数可以**类内定义（隐式 inline）**，也可以**类内声明、类外定义**。

***注：隐式 inline  

当函数在类或结构体内部直接定义时，编译器会自动将其视为 inline 函数，无需写 inline 关键字和“类名::“，例如类内成员函数与类内定义的 friend 函数都属于隐式 inline。


```cpp
class Counter {
public:
    void add(int n);      // 类内声明
private:
    int count_ = 0;       // 类内默认初始化（C++11）
};

inline void Counter::add(int n) { count_ += n; }   // 类外定义要加 类名::
```

**完整示例**：

```cpp
#include <iostream>

class Counter {
    int count_ = 0;
public:
    void add(int n) { count_ += n; }
    int get() const { return count_; }   // const：承诺不修改对象状态
};

int main() {
    Counter c1, c2;         // 每个对象有独立的 count_
    c1.add(5);
    c2.add(100);
    std::cout << c1.get() << ' ' << c2.get() << '\n';  // 5 100

    const Counter c3;       // const 对象只能调用 const 成员函数
    std::cout << c3.get() << '\n';
    // c3.add(1);           // 错误：add 不是 const 成员函数
}
```

**易错点**：
- 类里的每个对象各有一份成员变量，**占用着各自对象的内存空间**，但成员函数的代码只有一份，由全类共享，**完全不占用每个对象自身的内存空间**。
- 为了让不同对象有不同地址，编译器会隐式给空类插入一个 1 字节的占位符，使得空类 `class E {};` 的 `sizeof(E)` **是 1 而不是 0**。如果空类大小是 0，我们将无法通过地址区分类内的对象。
- 不修改对象状态的成员函数记得加 `const`，否则 const 对象/引用无法调用它，**const 对象只能调用 const 成员函数**。

**关联知识点**：[[#1.5 this 指针]] 



### 1.3 访问控制

**概念**：三种**访问修饰符**说明了控制成员的开放访问范围。

| 说明符 | 类内 | 派生类 | 类外 |
|---|---|---|---|
| public | ✔ | ✔ | ✔ |
| protected | ✔ | ✔ | ✘ |
| private | ✔ | ✘ | ✘ |

**为什么需要**：**访问控制是封装的主要语法落地手段。** 把数据设为 private，通过 public 函数暴露受控的修改入口，以保证数据永远合法。

**语法格式**：`public:` / `private:` / `protected:` 标签，每个标签作用到下一个标签之前为止。

**完整示例**：

```cpp
#include <iostream>

class Age {
    int value_ = 0;
public:
    bool set(int v) {                 // 受控入口：非法值直接拒绝
        if (v < 0 || v > 150) return false;
        value_ = v;
        return true;
    }
    int get() const { return value_; }
};

int main() {
    Age a;
    std::cout << a.set(200) << '\n';  // 0（拒绝）
    std::cout << a.set(25) << '\n';   // 1
    std::cout << a.get() << '\n';     // 25
    // a.value_ = -1;                 // 错误：private
}
```

**易错点**：
- 访问控制只适用于**编译期**，服务于编译器对代码的严格检查，一旦代码通过了编译，进入了**运行期**，生成了可执行文件，**`public / private / protected` 的概念在内存里就彻底消失了**。
- 访问控制以「类」为单位而不是以「对象」为单位，编译器只检查访问私有变量的代码所属的是哪个类的成员函数，以及目标访问的private成员所属的类，同类的代码访问同类的私有成员完全合法，因此同类对象之间亦可以互访 private 成员（拷贝构造函数就靠这一点）。
- protected 对类外和 private 一样不可见，两者区别只体现在继承时，基类的protected成员**可以被派生类直接访问**，但基类的private成员对派生类**不可见**。
- `friend` 可以打破既定封装秩序，授权特定函数/类访问 private成员。

**关联知识点**：[[#2.3 流运算符]]、[[#3.2 构造与析构的调用顺序]]。

### 1.4 构造函数与析构函数

**概念**：构造函数在对象诞生时自动执行（初始化资源），析构函数在对象消亡时自动执行（释放资源）。

**为什么需要它**：保证类的新对象一被创建就处于合法状态，生命周期一结束就释放占用的资源，**把资源的生命周期和对象的生命周期绑定在一起**，不依赖使用者自觉。这是 RAII（资源获取即初始化）思想的基础。

**常用类型**:
构造函数：默认构造函数，带参构造函数，拷贝构造函数
析构函数：默认析构函数，自定义析构函数，虚析构函数



**语法格式**：

```cpp
class T {
public:
    T();                  // 默认构造函数：无参
    T(int x);             // 带参构造函数：可重载
    T(const T& other);    // 拷贝构造函数
    ~T();        // 析构函数：无参、无返回值、不能重载
};
```

**完整示例**（含拷贝构造与三法则）：

```cpp
#include <cstring>
#include <iostream>

class String {
    char* data_;
public:
    String(const char* s = "") {                    // 默认构造 + 带参合一
        data_ = new char[std::strlen(s) + 1];
        std::strcpy(data_, s);
        std::cout << "构造: " << data_ << '\n';
    }
    String(const String& o) {                       // 拷贝构造：深拷贝
        data_ = new char[std::strlen(o.data_) + 1];
        std::strcpy(data_, o.data_);
        std::cout << "拷贝构造: " << data_ << '\n';
    }
    ~String() {
        std::cout << "析构: " << data_ << '\n';
        delete[] data_;
    }
    // 三法则：管理裸资源时，析构/拷贝构造/拷贝赋值 要么都写，要么都不写
    String& operator=(const String& o);             // 见 2.4
    const char* c_str() const { return data_; }
};

String& String::operator=(const String& o) {
    if (this != &o) {                               // 防自赋值
        delete[] data_;
        data_ = new char[std::strlen(o.data_) + 1];
        std::strcpy(data_, o.data_);
    }
    return *this;
}

int main() {
    String a("hello");        // 构造
    String b = a;             // 拷贝构造（初始化，不是赋值！）
    b = a;                    // 拷贝赋值
    String c(a);              // 拷贝构造
}                             // 逆序析构 c、b、a
```

**易错点**：
- `String b = a;`（**b 是一个全新的对象**） 是**初始化**，这里的`=`不是赋值运算符，而是初始化语法，用于调用拷贝构造函数；`b = a;`（**b 已存在**）才是赋值，调用赋值运算符`operator=`。两者常被混淆。
- 只要你写了任意构造函数，编译器就不再赠送默认构造函数`T t;` ，此时再写`T t;`会报错，如果确实还需要无参构造，可用 `T() = default;` 找回，因为 C++ 支持**构造函数重载（Constructor Overloading）**，此时两个构造函数都可以使用。
- 编译器默认生成的拷贝构造是**浅拷贝**。由于编译器通过**对逐个成员变量进行按位复制**来自动生成拷贝构造函数，当类里有裸指针时，由于编译器**只复制了地址值**，而没有复制地址背后的那块堆内存，导致原对象和新对象的指针指向了堆内存中的**同一块地址**。这就是所谓的**浅拷贝**。
  因此若进行两次析构，将直接导致对同一块内存执行了 **Double Free（双重释放）**，导致程序直接崩溃。
  所以，**如果自定义了析构函数、拷贝构造函数、拷贝赋值运算符（`operator=`）中的任何一个，那么几乎肯定需要自定义全部三个**,这就是所谓的**三法则**。
- 析构顺序与构造顺序严格相反（局部对象按定义的逆序析构）。
- 想创建对象，别在类名后面加空的`()`，要么什么都不写，要么用 `{}`。因为当我们写下`T t();` 时，编译器的判定是，这不是定义了一个对象，而是声明了一个返回 T 的函数！这就是C++中著名的 **Most Vexing Parse（最令人烦恼的解析）**。所以，写 `T t;` 或 `T t{};`，不要写`T t();` 。

**注意事项：** 如果类里面**只有基本数据类型**（如 `int`、`double`、`char`）或者**不需要手动释放内存的自定义类型**（比如 `std::string` 或 `std::vector`），不用写析构函数；如果类在运行过程中，**通过 `new`或 `malloc` 在堆区（Heap）手动申请了内存**，或者**打开了文件、网络连接等系统资源**，那就必须自己写析构函数

**关联知识点**：[[#1.6 成员初始化列表与初始化顺序]]、[[#2.4 特殊运算符]]、[[#3.2 构造与析构的调用顺序]]、[[#4.5 虚析构函数为什么重要]]。

### 1.5 this 指针

**概念**：每个**非静态成员函数**内部都有一个可省略的隐含指针 `this`，指向「调用这个函数的那个对象」。

**为什么需要它**：成员函数需要依靠 `this` 知道操作的是哪个对象的数据。`count_ += n;` 实际上是 `this->count_ += n;`。

**语法格式**：`this` 类型为 `T*`（const 成员函数中为 `const T*`），无需声明，直接使用。

**完整示例**（返回 `*this` 实现链式调用）：

```cpp
#include <iostream>

class Builder {
    int x_ = 0, y_ = 0;
public:
    Builder& setX(int x) { this->x_ = x; return *this; }  // this-> 区分同名参数
    Builder& setY(int y) { this->y_ = y; return *this; }
    void print() const { std::cout << x_ << ',' << y_ << '\n'; }
};

int main() {
    Builder b;
    b.setX(1).setY(2).print();    // 1,2  链式调用
}
```

**易错点**：
- 静态成员函数没有 this（它属于类不属于对象），所以不能访问非静态成员。
- 返回 `*this` 时返回类型要用引用 `T&`；写成 `T` 会拷贝出一个新对象，链式调用改的就不是原对象了。
- `operator=` 里用 `if (this != &o)` 判断对象是否出现自赋值（见[[#1.4 构造函数与析构函数]]的示例）。

**关联知识点**：2.2 成员方式重载运算符、2.4 运算符=。

### 1.6 成员初始化列表与初始化顺序

**概念**：构造函数参数列表后、函数体前的 `: 成员(初值), ...` 部分，是成员真正「诞生」的地方，即**成员初始化列表**；如果采用函数体内赋值法，需要「先默认构造再赋值」。

**为什么需要初始化列表**：
1. 效率：避免「默认构造 + 赋值」两步；
2. 有些成员**只能**在初始化列表里初始化：const 成员、引用成员、没有默认构造函数的类类型成员、基类部分。

**语法格式**：

```cpp
T::T(参数) : 基类(实参), 成员1(初值), 成员2(初值) { 函数体 }
```

**完整示例**（初始化顺序陷阱）：

```cpp
#include <iostream>

class Buffer {
    int size_;        // 声明在前 → 先初始化
    int* data_;
public:
    // 列表里故意把 data_ 写在前面，但实际顺序仍按声明顺序！
    Buffer(int n) : data_(new int[n]), size_(n) {}
    ~Buffer() { delete[] data_; }
    int size() const { return size_; }
};

class Bad {
    int b_;
    int a_;
public:
    // a_ 先于 b_ 初始化（按声明顺序），a_(b_) 读到的是未初始化的 b_！
    Bad(int x) : b_(x), a_(b_) {}
    int a() const { return a_; }
};

int main() {
    Buffer buf(10);
    std::cout << buf.size() << '\n';   // 10
    Bad bad(42);
    std::cout << bad.a() << '\n';      // 垃圾值！不是 42
}
```

**易错点**：
- **初始化顺序 = 成员声明顺序，与初始化列表的书写顺序无关**。列表顺序和声明顺序不一致时编译器会警告（-Wreorder）。
- 成员间有依赖（**某个成员的初始化表达式里用到了其他成员变量的值**，如用 size_ 初始化数组，`data_(new char[size_]`)时，务必让被依赖者`size_`声明在前。
- 基类部分的成员先于所有成员初始化（见 3.3）。

**关联知识点**：[[#1.4 构造函数与析构函数]]、[[#3.2 构造与析构的调用顺序]]、[[#3.4 多继承、菱形问题与虚继承]]。

---

## 2. 重载

### 2.1 函数重载

**概念**：同一作用域内，允许多个**同名函数**共存，只要它们的**参数列表不同**（个数、类型或顺序不同）。

**为什么需要**：**重载**使得同一语义的操作不必起一堆名字。`print(int)`、`print(double)`、`print(string)` 都叫 `print`，调用者只记一个名字。

**语法格式**：

```cpp
void print(int v);
void print(double v);            // OK：参数类型不同
void print(const char* v);       // OK
void print(int a, int b);        // OK：参数个数不同
// int print(int v);             // 错误：仅返回值不同，不构成重载
```

**完整示例**（含重载决议与二义性）：

```cpp
#include <iostream>

void f(long v)   { std::cout << "long: "   << v << '\n'; }
void f(double v) { std::cout << "double: " << v << '\n'; }

void g(int a, int b = 0) { std::cout << "g2: " << a << ',' << b << '\n'; }
void g(int a)            { std::cout << "g1: " << a << '\n'; }

int main() {
    f(1L);      // long：精确匹配优先
    f(1.5);     // double：精确匹配
    // f(1);    // 错误：int→long 和 int→double 都是"转换"级，二义性！

    // g(1);    // 错误：因为g(int,int=0)的第二个形参有可被省略的默认值，因此g(int,int=0) 和 g(int) 都能匹配，二义性！
    g(1, 2);    // 只有两参版本能匹配
}
```

**易错点**：
- **返回值类型不能作为重载依据**,例如`int  f()`,将导致编译器报错；**顶层 const** 也不能,例如`void f(int)` 与 `void f(const int)` 是同一个函数,但**底层const**可以重载,例如`f(int&)` 与 `f(const int&)` 。
- 重载决议优先级：精确匹配（实参和形参类型**完全一样**，无需任何转换） > 类型提升（如 **整型提升**`char`→`int`，**浮点提升**`float` → `double`）> 标准转换（如 int→double）。
- 如果**同一优先级**里有多个函数都能匹配，编译器无法判断选谁，会直接报**二义性错误**。
  例：
```cpp
void f(char);
void f(long);
int x = 10;
f(x);  // ❌ 编译错误：int→char 和 int→long 都是"标准转换"，
 //    优先级相同，无法区分谁更优
```

- **默认参数**和**函数重载**同时使用时最经典的陷阱：`g(int, int=0)` 和 `g(int)` 单独都合法，`g(1)` 一调就二义性。
- 重载是**同一作用域**的事；派生类同名函数会**隐藏**基类全部同名重载，而不是和它们构成重载（见 3.4）。
- 底层原理：编译器按参数类型对函数名做「名字修饰」（name mangling），链接层面其实是不同符号。

**关联知识点**：[[#2.2 运算符重载]]、[[#3.3 同名成员隐藏]]、[[#4.1 静态多态 vs 动态多态]]。

### 2.2 运算符重载

**概念**：让自定义类型也能用 `+ - * / == <<` 等运算符，本质是调用名为 `operator+` 之类的函数。

**为什么需要它**：`c3 = c1 + c2` 远比 `c3 = c1.add(c2)` 直观，数学类型、容器、迭代器都靠它获得自然语法。

**语法格式**：

```cpp
// 成员方式：左操作数必须是本类对象，隐式的this 就是左操作数
T T::operator+(const T& rhs) const;

// 友元/非成员方式：左右操作数都是显式参数
friend T operator+(const T& lhs, const T& rhs);
```

**完整示例**（为什么 `2.0 + c` 必用友元）：

```cpp
#include <iostream>

class Complex {
    double re_, im_;
public:
    Complex(double re = 0, double im = 0) : re_(re), im_(im) {}

    // 成员方式：c + x 可以（x 隐式转 Complex），x + c 不行！
    Complex operator+(const Complex& o) const {
        return Complex(re_ + o.re_, im_ + o.im_);
    }

    // 友元方式：左右对称，2.0 + c 也能匹配
    friend Complex operator-(const Complex& a, const Complex& b);
    friend std::ostream& operator<<(std::ostream& os, const Complex& c);
};

Complex operator-(const Complex& a, const Complex& b) {
    return Complex(a.re_ - b.re_, a.im_ - b.im_);   // 友元可访问 private
}
std::ostream& operator<<(std::ostream& os, const Complex& c) {
    return os << c.re_ << '+' << c.im_ << 'i';
}

int main() {
    Complex c1(1, 2), c2(3, 4);
    std::cout << c1 + c2 << '\n';     // 4+6i
    std::cout << c1 + 2.0 << '\n';    // 3+2i（2.0 隐式转 Complex）
    // std::cout << 2.0 + c1;         // 错误：成员版左操作数必须是 Complex
    std::cout << 2.0 - c1 << '\n';    // 1+-2i（友元版左右都行）
}
```

**易错点**：
- 成员方式重载二元运算符时**只有一个显式参数**（右操作数），左操作数是 `*this`；友元方式有两个。
- 需要**左操作数可隐式转换**的运算符（如 `2.0 + c`）必须用非成员方式。
- 至少有一个操作数是自定义类型才能重载；运算符重载不能改变**运算符的优先级、结合性和操作数个数**。
- 语义不直观时（如用 `+` 表示「删除」时）宁可用普通函数名，也不要滥用运算符重载。

**关联知识点**：[[#1.5 this 指针]]、[[#2.3 流运算符]]、[[#2.4 特殊运算符]]。

### 2.3 流运算符

**概念**：流插入 `<<` / 流提取 `>>` 的左操作数是 `std::ostream` / `std::istream`，不是你的自定义类，**右操作数才是你的自定义类对象**。

**为什么需要**：在C++中，如果你把运算符重载为类的成员函数，那么左操作数必须是这个类的对象，按照规则，这个函数得写在 `std::ostream` 这个类里面。但 `std::ostream` 是C++标准库自带的，我们**无法修改标准库的源码**；而且调用形式会变成完全反直觉的 `obj << cout`。
所以**流插入（`<<`）和流提取（`>>`）运算符**只能写成非成员函数，把流对象作为第一个参数，类对象作为第二个参数，比如：  
`std::ostream& operator<<(std::ostream& os, const MyClass& obj)`。
因为既要保留全局函数的正确参数顺序（`cout << obj`），又要赋予它访问类内部私有数据的特权，我们通常将其声明为 `friend`。

**语法格式**：

```cpp
std::ostream& operator<<(std::ostream& os, const T& obj);  // 返回 ostream&
std::istream& operator>>(std::istream& is, T& obj);        // obj 不能 const
```

**完整示例**：

```cpp
#include <iostream>

class Vec2 {
    int x_, y_;
public:
    Vec2(int x = 0, int y = 0) : x_(x), y_(y) {}
    friend std::ostream& operator<<(std::ostream& os, const Vec2& v);
    friend std::istream& operator>>(std::istream& is, Vec2& v);
};

std::ostream& operator<<(std::ostream& os, const Vec2& v) {
    return os << '(' << v.x_ << ',' << v.y_ << ')';   // 必须 return os
}
std::istream& operator>>(std::istream& is, Vec2& v) {
    return is >> v.x_ >> v.y_;
}

int main() {
    Vec2 a(1, 2), b(3, 4);
    std::cout << a << ' ' << b << '\n';   // (1,2) (3,4)  链式输出
}
```

**易错点**：
- **必须返回流对象的引用**（ `std::ostream&` 或 `std::istream&`），这样第一个 `<<` 执行完后可以把 `cout` 本身原封不动地传出去，作为第二个 `<<` 的左操作数，否则 `cout << a << b` 第二个 `<<` 没有流可用，编译失败。
- `operator>>` 的第二个参数不能加 `const`,`operator<<`的第二个参数**必须加 `const`**。
- 友元函数不是成员函数，它是一个独立的全局函数，所以定义时不加类名 `Vec2::`，也可以写在类的任何位置，不受 public/private 区域限制。
- 如果类提供了公开的 `getX()`、`getY()` 等 getter 方法，也可以不用 friend，直接写**普通非成员函数**来调用这些公开接口以获取数据并输出。能用普通非成员函数解决的，就不用 `friend`。

**关联知识点**：[[#1.3 访问控制]]、[[#2.2 运算符重载]]。

### 2.4 特殊运算符

**概念**：`=`（赋值）、`[]`（下标）、`()`（调用）、`->`（成员访问）这四个**只能**作为成员函数重载。

**为什么需要它**：**C++ 语言规定，这四个运算符的操作对象必须是当前类的实例本身。** 它们都强绑定运算符重载为**成员函数**的「左操作数永远是 `this` 指针，即对象本身」的语义，语言强制它们为成员形式，以避免写成**全局函数**（非成员函数）时极易引发的**荒谬语法**（例：`6[arr]`）和**二义性**。

**完整示例**：

```cpp
#include <iostream>
#include <stdexcept>

class IntArray {
    int data_[10] = {};
public:
    // []：返回引用，才能既读又写
    int& operator[](int i) {
        if (i < 0 || i >= 10) throw std::out_of_range("index");
        return data_[i];
    }
    const int& operator[](int i) const { return data_[i]; }  // const 对象用

    // ()：让对象像函数一样被调用（仿函数/函数对象）
    int operator()(int a, int b) const { return a + b; }
};

int main() {
    IntArray arr;
    arr[3] = 42;                        // 写：靠返回 int&
    std::cout << arr[3] << '\n';        // 读
    std::cout << arr(1, 2) << '\n';     // 3：对象当函数用

    const IntArray cArr;
    std::cout << cArr[3] << '\n';       // 调用 const 版本
    // cArr[3] = 1;                     // 错误：const 版返回 const int&
}
```

**易错点**：
- 赋值运算符重载`operator=` 必须做三件事：**防自赋值**（`if (this != &o)`）、释放旧资源、返回 `*this`（支持链式赋值 `a = b = c`，否则编译器会报错）。完整实现见 [[#1.4 构造函数与析构函数]] 的 String。
- `[]` 必须返回 **`int&`（引用）** 才能当左值；为了照顾只能读不能写的常量对象（例如 `const IntArray cArr;`），所以必须给它提供一个返回 `const int&` 的const重载版本。
- **函数调用运算符** `operator()` 的作用是**让对象变成函数**，因此它的参数个数任意。
- 前置 `++` 与后置 `++` 靠一个没用的 `int` 参数（哑元） 区分：`T& operator++()`（前置）vs `T operator++(int)`（后置）。后置要保存旧值再自增+1，最后再返回旧值副本，前置没有拷贝，直接自己加 1后**返回自己的引用**，所以**前置效率更高**，在写循环或者遍历容器时（比如 `++it`），只要不依赖“返回旧值”这个特性，**永远优先写前置 `++`**。

**关联知识点**：1.4 三法则、1.5 this、4.1 静态多态（模板 + 仿函数）。

### 2.5 不可重载的运算符与底线规则

**概念**：少数运算符禁止重载，重载也不得改变运算符的基本性质。

**不可重载清单**（记口诀「类成员三目尺寸」）：

| 运算符 | 名称 |
|---|---|
| `::` | 作用域解析 |
| `.` | 成员访问 |
| `.*` | 成员指针访问 |
| `?:` | 三目条件 |
| `sizeof` | 尺寸（`typeid`、对齐相关同样不行） |

**底线规则**：
- 不能发明新运算符（如试图重载 `**` 来表示幂运算）。
- 不能改变运算符的优先级、结合性、操作数个数（如你不能把永远是二元的`+` 重载成一元的）。
- 至少一个操作数是自定义类型，不能跑去重载两个内置类型（比如 `int + int`）的运算。
- 慎用 `&&`、`||` 和逗号 `,`
  `&&`  `||` 重载后**失去短路求值效果**（变成先把所有参数算出来的普通函数调用，这就导致无论如何左右两个参数都会被执行），同理，逗号运算符重载也将失去从左到右依次执行的顺序语义。所以，**千万别去重载它们**。

**易错点**：重载 `==` 时顺手把 `!=` 也重载（C++20 前编译器不会自动生成），保持语义成对、一致。



---

## 3. 继承

### 3.1 继承的基本语法

**概念**：派生类在基类的基础上扩展，自动获得基类的成员，并可以访问基类中所有的非私有成员。

**为什么需要它**：使得创建新类时无需重新编写新的数据成员和成员函数，实现代码复用 。例如：`Dog is-a Animal`，`Cat is-a Animal`，通过继承，`Dog`和`Cat`的公共逻辑只需写一遍，存放在基类`Animal`即可。

**语法格式**：

```cpp
class 派生类 : 继承方式 基类 { ... };   // 继承方式省略时：class 默认 private
```

**完整示例**：

```cpp
#include <iostream>
#include <string>

class Animal {
    std::string name_;
public:
    explicit Animal(std::string name) : name_(std::move(name)) {}
    void eat() const { std::cout << name_ << " is eating\n"; }
protected:
    const std::string& name() const { return name_; }  // 给派生类的受控入口
};

class Dog : public Animal {          // public 继承：Dog is-a Animal
public:
    explicit Dog(std::string name) : Animal(std::move(name)) {}
    void bark() const { std::cout << name() << " barks\n"; }
};

int main() {
    Dog d("旺财");
    d.eat();                         // 继承来的行为
    d.bark();                        // 扩展的行为
    Animal* p = &d;                  // public 继承：派生类指针可隐式转基类指针
    p->eat();
}
```

**易错点**：
- 基类 private 成员虽然**在派生类对象里占据内存空间**，但是派生类代码**无法直接访问**，要通过基类的**public/protected 接口**才可访问。
- 只有 **public 继承**才能够表达**接口继承 / 子类型关系** is-a、才允许实现把派生类指针转成基类指针的**向上转型** `Derived* → Base*`，所以我们常说，**只有 public 继承适合多态**。
- 继承的核心在于扩展而非修改，不能为了复用一些代码而强行继承，导致基类和派生类不满足 is-a ，在这种情况下，使用组合（class内部的成员对象）往往更合适。


### 3.2 构造与析构的调用顺序

**概念**：
创建派生类对象时：**基类构造 → 成员对象构造（按成员对象声明顺序）→ 派生类构造函数体**；
对象消亡时：**派生类析构函数体 → 成员对象析构（按成员对象声明顺序的逆序） → 基类析构**
析构顺序与构造顺序严格相反

**为什么需要它**：派生类建立在基类之上，必须先把基类中的成员建好，派生类函数体才能安全使用它们。

**语法格式**：派生类构造函数通过初始化列表调用基类构造函数；不写则调用基类的默认构造函数。

**完整示例**：

```cpp
#include <iostream>

struct Member {
    Member()  { std::cout << "成员构造\n"; }
    ~Member() { std::cout << "成员析构\n"; }
};

class Base {
public:
    Base()  { std::cout << "基类构造\n"; }
    ~Base() { std::cout << "基类析构\n"; }
};

class Derived : public Base {
    Member m_;
public:
    Derived()  { std::cout << "派生构造\n"; }
    ~Derived() { std::cout << "派生析构\n"; }
};

int main() {
    Derived d;
}
// 输出：基类构造 → 成员构造 → 派生构造 → 派生析构 → 成员析构 → 基类析构
```

**易错点**：
- 基类没有默认构造函数时，派生类**必须**在初始化列表显式调用基类的某个构造函数。
- 多继承时基类构造顺序按**继承列表的书写顺序**，不是初始化列表顺序。
- 构造函数、析构函数**不能被继承**（C++11 的 `using Base::Base` 是继承构造函数的特殊语法，另论）。
- 在构造/析构函数里调用虚函数不会发生多态（见 4.6）。

**关联知识点**：[[#1.6 成员初始化列表与初始化顺序]]、[[#4.5 虚析构函数为什么重要]]、[[#4.6 高频陷阱：构造期虚调用与对象切片]]。

### 3.3 同名成员隐藏

**概念**：派生类只要定义了与基类**同名**的成员（函数或变量），**不管参数是否相同**，基类**所有**同名重载在派生类作用域中都将全部被隐藏。

**为什么需要它**：C++ 的名字查找服从「先找到作用域就停」的铁律。如果编译器在**派生类**作用域里找到了名字，就不再往基类找。因此，如果想在派生类里继续使用基类的同名重载函数，必须显式地用 `using Base::f;` 把它们拉进派生类的作用域里。

```cpp
#include <iostream>

class Base {
public:
    void f()          { std::cout << "Base::f()\n"; }
    void f(int x)     { std::cout << "Base::f(int): " << x << '\n'; }
    void f(double x)  { std::cout << "Base::f(double): " << x << '\n'; }
};

class Derived : public Base {
public:
    void f(const char* s) { std::cout << "Derived::f(str): " << s << '\n'; }
    using Base::f;    // 把基类全部 f 重载重新引入作用域
};

int main() {
    Derived d;
    d.f("hi");        // Derived 版本
    d.f(42);          // 有 using：Base::f(int)；没有 using 则报错或误转
    d.f();            // 有 using：Base::f()
    d.Base::f(1.5);   // 任何时候都可显式指定作用域调用
}
```

**易错点**：
- **隐藏 ≠ 重载 ≠ 覆盖**，三个概念必须分清：
  - 重载（Overload）：多个函数位于**同一个类**，持有**同一个函数名**，但**参数列表不同**（参数个数、类型或顺序不同），互不干扰，各司其职；
  - 隐藏（Hide）：在**派生类**里定义了和基类**同名**的函数，基类里所有同名的函数都会被屏蔽，与参数是否相同无关；
  - 覆盖（override）：基类函数必须是 virtual，派生类中写拥有**完全相同签名（函数名、参数、const 属性都一致）** 的函数来重新定义它，这是实现运行时多态的基石（见 4.2）。
- 忘写 `using Base::f;` 时，`d.f(42)` 不会出现把 int 隐式转成 `const char*`的情况，此时聪明的编译器会直接报错；但若是 `f(double)` 对 `f(int)` 这类可转换场景，可能**静默调错版本**，例如把`42.5` 隐式转换（截断）成 `42` 然后调用派生类的 f(int)，这种Bug在复杂的机器人控制代码里**极难排查**。
- 重写虚函数时参数列表必须一致，否则结果是隐藏而不是覆盖。为了防范参数列表不一样的情况，**绝对**要在函数末尾加上 `override`，让编译器帮你检查（见 4.3）。

**关联知识点**：[[#2.1 函数重载]]、[[#4.2 虚函数与 vtable 机制]]、[[#4.3 override 与 final]]。

### 3.4 多继承、菱形问题与虚继承

**概念**：一个类可同时继承多个基类，这种情况被称为**多继承**。若一个派生类的两条继承路径汇聚到同一个祖先基类，此时该派生类默认会含有**两份**祖先子对象，产生**菱形问题**。**虚继承**则指的是在中间类继承基类时，加上 virtual 关键字，使得最底层的派生类**只保留唯一一份**祖先类的子对象，防止数据冗余和产生二义性。

**为什么需要它**：现实中一个类可能兼具多种角色，由此就可能用到多继承，菱形问题则是多继承的代价，虚继承是菱形问题的解药。

**语法格式**：

```cpp
class D : public B, public C { ... };          // 多继承
class B : virtual public A { ... };            // 虚继承
```

**完整示例**：

```cpp
#include <iostream>

struct A { int data = 0; };

// ---- 普通多继承：两份 A ----
struct B1 : A {};
struct C1 : A {};
struct D1 : B1, C1 {};

// ---- 虚继承：共享一份 A ----
struct B2 : virtual A {};
struct C2 : virtual A {};
struct D2 : B2, C2 {};

int main() {
    D1 d1;
    // d1.data = 1;              // 错误：二义性，B1::A 还是 C1::A？
    d1.B1::data = 1;             // 只能显式指定路径
    d1.C1::data = 2;             // 两份数据互不相干！

    D2 d2;
    d2.data = 42;                // OK：只有一份 A
    std::cout << d2.B2::data << ' ' << d2.C2::data << '\n';  // 42 42
}
```

**易错点**：
- 菱形问题的本质是**数据冗余 + 访问二义**，虚继承让公共祖先只保留一份子对象。
- 虚基类由**最派生类**（在继承链中位于最末端、最终实例化的类型）负责初始化：**为了确保祖先 `A` 只被初始化一次**，`D2` 的构造函数初始化列表里要直接写 `A(...)`，中间层 B2和C2 写的 A 初始化会被忽略。
- 虚基类子对象**先于**所有非虚基类构造。
- 虚继承有额外开销（占用8 字节的内存的虚基类指针），且因为强制要求最派生类必须亲自去初始化最顶层的**随时可以加新的构造参数**的祖先，维护最派生类的过程极其痛苦。因此，有一个工程惯例：**多继承尽量只用于继承无数据成员的纯接口类**，有数据的菱形能避则避。

**关联知识点**：[[#3.2 构造与析构的调用顺序]]、[[#4.4 纯虚函数与抽象类]]。

---

## 4. 多态

### 4.1 静态多态 vs 动态多态

**概念**：多态的核心思想是**同一个行为，作用在不同的对象上，会产生不同的结果**。按确定调用哪个函数的时机分为两种：

|      | 静态多态（编译期） | 动态多态（运行期）         |
| ---- | --------- | ----------------- |
| 实现手段 | 函数重载、模板   | 虚函数、继承            |
| 绑定发生 | 编译时确定     | 运行时按对象实际类型确定      |
| 开销   | 零运行时开销    | 一次间接跳转（vtable 查表） |
| 灵活性  | 类型必须编译期已知 | 可处理「未来才出现」的派生类    |

**为什么需要它**：没有动态多态，假设要写一个图形绘制系统，处理「一组不同形状」就得写 `if (type == CIRCLE) ... else if (type == RECT) ...`，每加一种类型，就必须修改这个 draw 函数，加一个 `else if`。多态把**极易漏改或引发 Bug**的**分支**变成**基类**定义，**子类**各自实现的**统一接口**，新增类型只需要新建一个类并重写接口函数即可，无需修改原来就写好的旧代码（开闭原则）。

**开闭原则（OCP，Open/Closed Principle）**：
- 对扩展开放：允许你随时增加新的子类。
- 对修改关闭：不需要修改已经写好、测试通过的旧代码。


**完整示例**（同一调用，不同行为）：

```cpp
#include <iostream>

class Shape {
public:
    virtual void draw() const { std::cout << "Shape\n"; }
    virtual ~Shape() = default;
};
class Circle : public Shape {
public:
    void draw() const override { std::cout << "Circle\n"; }
};
class Rect : public Shape {
public:
    void draw() const override { std::cout << "Rect\n"; }
};

void render(const Shape& s) { s.draw(); }   // 只认识 Shape，却能画出任何形状

int main() {
    Circle c; Rect r;
    render(c);    // Circle
    render(r);    // Rect
}
```

**易错点**：动态多态生效的三个条件缺一不可——**① 基类函数是虚函数`virtual`；② 派生类要提供完全相同签名的函数来实现覆盖`Override`；③ 通过基类指针或引用调用**。如果用对象值调用，编译器在编译期就形成静态绑定（见 4.6 切片），不会触发多态。

**关联知识点**：[[#2.1 函数重载]]、[[#4.2 虚函数与 vtable 机制]]、[[#4.6 高频陷阱：构造期虚调用与对象切片]]。

### 4.2 虚函数与 vtable 机制

**概念**：`virtual` 成员函数支持运行期动态绑定。实现上，每个含虚函数的类有一张**虚函数表（vtable）**，存着该类各虚函数的实际地址；每个对象头部藏一个**虚表指针（vptr）** 指向所属类的表。

**为什么需要vtable**：`p->draw()` 编译时不知道 p 指向哪个具体的派生类，编译器在运行时通过 `对象→vptr→vtable→函数地址` 进行两次间接寻址，最终找到查出它真正的内存地址并跳转，执行实际的函数代码。

**语法格式**：

```cpp
class Base {
public:
    virtual void f();          // 声明为虚函数
};
class Derived : public Base {
public:
    void f() override;         // virtual 可省略（继承了虚性），override 建议写
};
```

**完整示例**（观察 vptr 带来的尺寸变化）：

```cpp
#include <iostream>

class NoVirtual { int x; };
class WithVirtual {
    int x;
public:
    virtual void f() {}
    virtual ~WithVirtual() = default;
};

int main() {
    std::cout << sizeof(NoVirtual) << '\n';    // 4
    std::cout << sizeof(WithVirtual) << '\n';  // 16（64 位机：vptr 8 + int 4 + 对齐 4）

    WithVirtual obj;
    WithVirtual* p = &obj;
    p->f();     // 运行时：p → obj.vptr → WithVirtual 的 vtable → f 的地址
}
```

**易错点**：
- vtable 是**每类一张**，每一个含有虚函数的类只有一张静态表，里面存着该类所有虚函数的地址。
  vptr 是**每对象一个**，每一个对象里的隐藏指针指向该类对应的 vtable，因为每个对象都多了一个隐藏的指针，所以只要类里有虚函数，对象的大小就至少比原来多出一个指针的大小。
- 构造函数不能是虚函数，因为虚函数调用依赖的 vptr 恰恰是在构造函数执行时被初始化，如果构造函数是虚函数，对象还没建好，vptr 还没初始化，编译器将无法找到 vtable，且创建对象时知道对象的确切类型；
  析构函数可以且常常应该是虚函数（4.5）。
- 虚函数调用比普通调用多一次**查表**，且因为虚函数在编译期不知道调用哪个子类版本，通常无法在编译期就能拿到函数体并展，实现**内联**，因此对延迟极度敏感的**热点路径上的极小函数**慎用 virtual。
- 派生类覆盖时返回类型可以依据协变规则返回**派生类的指针或引用***，但**签名必须一致**（含 函数名、参数类型列表、const 成员限定、引用限定符），否则变成隐藏（3.4）。这也是为什么强烈建议在派生类重写时加上 override 关键字。

**关联知识点**：[[#3.3 同名成员隐藏]]、[[#4.3 override 与 final]]、[[#4.5 虚析构函数为什么重要]]。

### 4.3 override 与 final

**概念**：C++11 的两个**上下文关键字**。
`override` 显式声明**某个函数在覆盖基类虚函数**；`final` 禁止虚函数被进一步覆盖（函数级功能）或禁止类被继承（类级功能）。

**为什么需要这两**：覆盖时手滑写错签名（即使是少个 const），编译器都不会报错，而是将其识别成在派生类里定义新函数的**隐藏**，此时多态直接失效，执行的依然是基类的版本，而且编译器全程不吭声，这种 Bug 在运行时极难排查。**`override` 让编译器强制校验，写错直接报错。**
在调用虚函数时，程序在运行时需要通过对象的 `this` 指针找到虚函数表，再查表跳转。这种**间接跳转**不仅增加了指令开销，还会破坏 CPU 的分支预测和缓存。而**去虚拟化优化**可以使得编译器不需要去查虚函数表，而是直接生成**静态的直接调用**指令，而函数变成直接调用后，编译器就可以把这个函数**内联（Inline）** 到调用点，彻底消除函数调用的开销。**`final` 就具有使得编译器开始去虚拟化优化的效果，还可以告知后续接手代码的人无需扩展/修改该函数/类。**


**语法格式**：

```cpp
void f() const override;        // 必须是覆盖，否则编译错误
void g() final;                 // 不许再覆盖
class X final { ... };          // 不许被继承
```

**完整示例**：

```cpp
#include <iostream>

class Base {
public:
    virtual void f(int x) const { std::cout << "Base " << x << '\n'; }
    virtual ~Base() = default;
};

class Good : public Base {
public:
    void f(int x) const override { std::cout << "Good " << x << '\n'; }
};

class Bad : public Base {
public:
    // void f(int x) override {}   // 编译错误！少了 const，签名不匹配，不是覆盖
    void f(int x) {}               // 不加 override 就静默隐藏，多态失效
};

int main() {
    Good g; Bad b;
    Base* p = &g; p->f(1);   // Good 1
    p = &b;       p->f(2);   // Base 2  ← 静默调了基类版本，这就是不写 override 的代价
}
```

**易错点**：
- 牢记`override`/`final` 是**上下文关键字**，不是保留字，只有在特定的位置（比如成员函数声明的末尾，或者类名后面）才会被编译器识别为有特殊含义的标识符，虽然在别处可当普通标识符，但*别这么干!*  这会极大地破坏代码的可读性。
- **所有覆盖一律写 override**，成本为零，收益巨大。
- `final` 的破坏力很强，会阻断多态扩展，所以**不能滥用**，只在确有理由（保护函数不被修改/安全、为提升运行效率提示编译器执行去虚化）时用。

**关联知识点**：[[#3.3 同名成员隐藏]]、[[#4.2 虚函数与 vtable 机制]]。

### 4.4 纯虚函数与抽象类

**概念**：`virtual void f() = 0;` 是只定接口不给默认实现的**纯虚函数**。含纯虚函数的类是**抽象类**，抽象类不能实例化对象，唯一的使命就是**作为基类被继承**。

**为什么需要它**：纯虚函数本质是一份**强制子类独立自主实现特定功能的契约**，例如 Shape 本身画不出来具体形状，但其可以规定所有形状必须能算面积。抽象类把「做什么」（由纯虚函数来体现）与「怎么做」（由派生类来完成）彻底分离，不稳定的底层实现与稳定的上层逻辑被统一接口隔开，由此，抽象类使得上层代码摆脱了对具体实现的依赖（依赖倒置原则），成为**面向接口编程**的基石。

**语法格式**：

```cpp
class 接口类 {
public:
    virtual 返回值 函数名(参数) = 0;    // 纯虚
    virtual ~接口类() = default;        // 接口类务必虚析构
};
```

**完整示例**：

```cpp
#include <iostream>

class Shape {                       // 抽象类：接口
public:
    virtual double area() const = 0;
    virtual ~Shape() = default;
};

class Square : public Shape {
    double side_;
public:
    explicit Square(double s) : side_(s) {}
    double area() const override { return side_ * side_; }
};

class HalfSquare : public Square {  // 没覆盖全部纯虚函数？看下面
public:
    explicit HalfSquare(double s) : Square(s) {}
};

int main() {
    // Shape s;                     // 错误：抽象类不能实例化
    // Shape* p = new Shape;        // 错误：同上
    Square sq(3);
    Shape* p = &sq;                 // OK：抽象类指针可以指向具体派生类
    std::cout << p->area() << '\n'; // 9
    HalfSquare h(2);                // OK：Square 已实现全部纯虚函数
    std::cout << h.area() << '\n';  // 4
}
```

**易错点**：
- 派生类必须实现**所有**继承来的纯虚函数才能实例化，从而成为普通类，漏一个纯虚函数没有重写就还是抽象类。
- 抽象类可以有数据成员、构造函数、普通成员函数的实现，「抽象」这个属性**只由纯虚函数决定**。
- 纯虚函数虽然通常不写函数体，但C++也允许开发者在类外给它写一份具体的实现，即使基类提供了这份实现，派生类依然必须重写它，否则派生类还是抽象类。这种用法非常少见。
- 接口类的析构函数必须是 virtual（或 protected 非虚），否则通过基类指针 delete 派生类对象是未定义行为（4.5）。

**关联知识点**：[[#3.4 多继承、菱形问题与虚继承]]、[[#4.5 虚析构函数为什么重要]]

### 4.5 虚析构函数为什么重要

**概念**：通过基类指针 `delete` 派生类对象时，若基类析构**不是虚函数**，编译器只会调用基类的普通析构函数，不释放派生类的资源，导致严重的资源泄漏，且这是可能引发程序崩溃的**未定义行为**。在通过基类指针删除派生类对象时，应确保**先调用派生类析构函数再调用基类析构函数**，从而避免派生类资源泄漏。

**为什么需要它**：多态的入口是统一管理各种派生类对象的**基类指针**，出口（销毁对象）也必须通过虚函数触发多态，否则对象就会「进得去、出不来」。

**语法格式**：`virtual ~Base() = default;`

**完整示例**：

```cpp
#include <iostream>

class BadBase {
public:
    ~BadBase() { std::cout << "~BadBase\n"; }          // 非虚函数！
};
class BadDerived : public BadBase {
    int* buf_ = new int[100];
public:
    ~BadDerived() { delete[] buf_; std::cout << "~BadDerived\n"; }
};

class GoodBase {
public:
    virtual ~GoodBase() { std::cout << "~GoodBase\n"; }
};
class GoodDerived : public GoodBase {
    int* buf_ = new int[100];
public:
    ~GoodDerived() override { delete[] buf_; std::cout << "~GoodDerived\n"; }
};

int main() {
    BadBase* p1 = new BadDerived;
    delete p1;      // 未定义行为！通常只打印 ~BadBase，buf_ 泄漏

    GoodBase* p2 = new GoodDerived;
    delete p2;      // ~GoodDerived → ~GoodBase，资源正确释放
}
```

**易错点**：
- 牢记经验法则：**类会被继承且可能经基类指针销毁 → 析构必须为 virtual**；反之，不打算被多态使用的类就不要加虚析构，你也不想白付 vptr 开销罢。
- `std::unique_ptr<Base>` 同样依赖虚析构，使用时也要保证基类的析构函数不是虚函数；虽然`shared_ptr` 因构造时记住了删除器而例外，但在工程实践中绝对不要依赖它。
- 析构函数覆盖时，`~Derived()` 自动覆盖虚的 `~Base()`，析构函数之所以名字不同也可以覆盖，是因为编译器在底层对析构函数的名称做了特殊处理（在编译阶段，编译器会将所有析构函数的名称统一重命名为 `destructor`）。

**关联知识点**：[[#1.4 构造函数与析构函数]]、[[#4.2 虚函数与 vtable 机制]]、[[#4.4 纯虚函数与抽象类]]。

### 4.6 高频陷阱：构造期虚调用与对象切片

**概念**：两个最容易让多态「静默失效」的场景。

**陷阱一： 构造期虚调用（Construction-time Virtual Call）**
对象构造期间，虚函数指针`vptr`的指向是动态变化的。只有当基类构造完全结束，准备进入派生类构造函数之前，编译器才会将 `vptr` 更新为指向**派生类的虚函数表**。所以执行 Base 构造函数时，Derived 部分还没出生，若此时就调用虚函数， `vptr` 指向的是基类虚表，自然会执行基类的虚函数版本，而不会调用派生类重写的版本。析构期同理。

**陷阱二：对象切片（slicing）**
把派生类对象**按值**赋给基类对象（例如值传递、值返回、或者存入存放基类对象的 `std::vector`）或按值传参时，编译器只知道目标基类对象的大小，因此**只会拷贝基类部分的数据**，生成的这个新对象的 `vptr` 也会被重置为指向**基类的虚函数表**。
因此，拷贝后生成的这个新对象已经变成了一个纯粹的基类对象，派生类的类型信息彻底丧失，多态机制随之失效。

**完整示例**：

```cpp
#include <iostream>

class Base {
public:
    Base() { init(); }                       // 构造期调用虚函数
    virtual void init() { std::cout << "Base::init\n"; }
    virtual void show() const { std::cout << "Base\n"; }
    virtual ~Base() = default;
};

class Derived : public Base {
public:
    void init() override { std::cout << "Derived::init\n"; }
    void show() const override { std::cout << "Derived\n"; }
};

void byValue(Base b)  { b.show(); }          // 按值传参 → 对象切片
void byRef(const Base& b) { b.show(); }      // 按引用 → 多态正常

int main() {
    Derived d;          // 打印 Base::init 而不是 Derived::init
    d.show();           // Derived
    byValue(d);         // Base   ← 切片
    byRef(d);           // Derived
    Base b = d;         // 切片：此时 b 是个纯 Base对象！
    b.show();           // Base
}
```

**易错点**：
- 很多时候我们需要在对象创建时执行一些依赖派生类实现的初始化逻辑，此时多态初始化的动作需要**推迟到对象完全构造之后**。我们可以将对象通过 `new` 或智能指针在堆上创建，等构造函数全部执行完毕、虚函数指针正确指向派生类虚表后，再通过基类指针或引用显式调用虚函数（如 `ptr->init()`）。
- 多态容器**必须存储指针**，但如果用`std::vector<Base>` ，存入派生类对象时会发生切片，所以强烈建议存 `std::vector<std::unique_ptr<Base>>`，既能保持多态，又能自动管理内存，杜绝内存泄漏。
- **按值传参、按值返回、按值捕获、按值拷贝**基类对象的地方都要警惕切片；被设计为多态基类的基类不应该被按值拷贝，为让编译器直接在有人试图按值拷贝基类对象时拦截报错，将基类中的拷贝构造函数和拷贝赋值运算符设为 `protected`,或者直接 `= delete`，以此来防御。

**关联知识点**：[[#3.3 同名成员隐藏]]、[[#4.1 静态多态 vs 动态多态]]。

