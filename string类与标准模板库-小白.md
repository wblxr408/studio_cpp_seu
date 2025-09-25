# C++ string类与标准模板库 - 小白指南 🌟

> 从字符串处理到泛型编程，掌握现代C++的核心工具箱！

---

## 🎯 第16.1章 string类

### 📖 **定义**
`string`类是C++标准库提供的字符串类，用于处理文本数据。它封装了字符序列，提供了比C风格字符数组更安全、更方便的字符串操作方式。

### 🔧 **基本语法**

#### 16.1.1 构造字符串
```cpp
#include <string>
using namespace std;

// 各种构造方式
string s1;                    // 空字符串
string s2("Hello");          // 用字符串字面量构造
string s3(5, 'A');           // 5个'A'："AAAAA"
string s4(s2);               // 拷贝构造
string s5(s2, 1, 3);         // 从s2的位置1开始取3个字符："ell"
```

#### 16.1.2 string类输入
```cpp
string name;
cin >> name;           // 读取单词（遇空格停止）
getline(cin, name);    // 读取整行（包含空格）
```

#### 16.1.3 使用字符串
```cpp
string s = "Hello";
cout << s << endl;        // 输出
cout << s.length() << endl;  // 长度
s += " World";           // 拼接
s[0] = 'h';             // 修改字符
```

#### 16.1.4 string还提供了哪些功能
```cpp
string s = "Hello World";

// 查找功能
size_t pos = s.find("World");     // 查找子串位置
size_t pos2 = s.find('o');        // 查找字符位置

// 子串操作
string sub = s.substr(6, 5);      // 从位置6开始取5个字符："World"

// 替换操作
s.replace(0, 5, "Hi");           // 把前5个字符替换为"Hi"

// 插入和删除
s.insert(2, "XXX");              // 在位置2插入"XXX"
s.erase(2, 3);                   // 从位置2删除3个字符
```

#### 16.1.5 字符串种类
```cpp
// 不同的字符串类型
string s1 = "普通字符串";        // 基本string
wstring s2 = L"宽字符串";        // 宽字符string（支持Unicode）
u16string s3 = u"UTF-16字符串";  // UTF-16编码
u32string s4 = U"UTF-32字符串";  // UTF-32编码
```

### 🎯 **作用**
1. **安全的字符串处理**：自动管理内存，避免缓冲区溢出
2. **丰富的操作接口**：提供查找、替换、拼接等常用操作
3. **与STL容器兼容**：可以像容器一样使用迭代器
4. **国际化支持**：支持多种字符编码

### ⚖️ **优劣对比**

| 对比项 | string类 | C风格字符数组 |
|--------|----------|---------------|
| **安全性** | ✅ 自动内存管理，不会越界 | ❌ 需手动管理，易越界 |
| **易用性** | ✅ 丰富的成员函数 | ❌ 需要使用C库函数 |
| **性能** | ⚠️ 稍有开销 | ✅ 性能最优 |
| **灵活性** | ✅ 动态大小调整 | ❌ 固定大小 |

### 💡 **简单例子**
```cpp
#include <iostream>
#include <string>
using namespace std;

int main() {
    // 🎭 像魔法师一样操作字符串
    string spell = "Abra";
    spell += "cadabra";              // 施展魔法："Abracadabra"
    
    cout << "魔法咒语：" << spell << endl;
    cout << "咒语长度：" << spell.size() << endl;
    
    // 查找魔法关键词
    //npos是一个静态常量成员，表示"无效位置"或"未找到"。是STL标准
    if (spell.find("cada") != string::npos) {
        cout << "找到了魔法核心！" << endl;
    }
    
    // 变换咒语
    spell.replace(4, 4, "CADA");     // "AbraCAdabra"
    cout << "变换后：" << spell << endl;
    
    return 0;
}
```

---

## 🧠 第16.2章 智能指针模板类

### 📖 **定义**
智能指针是C++11引入的自动内存管理工具，它们是模板类，能够自动释放所管理的动态内存，避免内存泄漏和悬空指针问题。

### 🔧 **基本语法**

#### 16.2.1 使用智能指针

| 智能指针类型   | 所有权模式   | 引用计数 | 核心特点                   |
| ------------- | ------------ | -------- | -------------------------- |
| unique_ptr    | 独占所有权  | 无       | 一个对象只能有一个主人     |
| shared_ptr    | 共享所有权   | 有       | 多个指针可以共同拥有对象   |
|weak_ptr	|无所有权	|无	|观察对象但不影响生命周期|

| 特性         | unique_ptr             | shared_ptr                  | weak_ptr                   |
| ------------ | --------------------- | --------------------------- | -------------------------- |
| 内存开销     | 最小（一个指针）      | 较大（指针+控制块）         | 中等（指针+控制块指针）    |
| 性能         | 最快（零开销）        | 较慢（原子操作）            | 中等（访问需lock）         |
| 线程安全     | 不共享，无问题        | 引用计数线程安全            | 需要lock检查               |
| 循环引用     | 不会产生              | 容易产生                    | 专门解决                   |
| 使用复杂度   | 简单                  | 中等                        | 较复杂                     |
| 适用场景     | 独占资源              | 共享资源                    | 观察模式                   |

### 🌟 **记忆口诀**
- unique_ptr：🏠 "我的房子我做主" - 独占所有权
- shared_ptr：🤝 "兄弟姐妹共家产" - 共享所有权
- weak_ptr：👀 "隔窗观火不掺和" - 只看不拥有
- 选择原则：默认用unique_ptr，需要共享用shared_ptr，避免循环用weak_ptr！

```cpp
#include <memory>
using namespace std;

// unique_ptr：独占所有权
unique_ptr<int> ptr1(new int(42));
unique_ptr<int> ptr2 = make_unique<int>(42);  // 推荐方式

// shared_ptr：共享所有权
shared_ptr<int> ptr3(new int(100));
shared_ptr<int> ptr4 = make_shared<int>(100);  // 推荐方式

// weak_ptr：弱引用，不影响对象生命周期
weak_ptr<int> ptr5 = ptr3;
```

#### 16.2.2 有关智能指针的注意事项
```cpp
// ❌ 错误用法
int* raw_ptr = new int(42);
unique_ptr<int> ptr1(raw_ptr);
unique_ptr<int> ptr2(raw_ptr);  // 危险！双重删除

// ✅ 正确用法
auto ptr1 = make_unique<int>(42);
// unique_ptr<int> ptr2 = ptr1;  // 编译错误，不能拷贝
auto ptr2 = move(ptr1);          // 转移所有权
```

#### 16.2.3 unique_ptr为何优于auto_ptr
```cpp
// auto_ptr的问题（已废弃）
// auto_ptr<int> ap1(new int(42));
// auto_ptr<int> ap2 = ap1;  // ap1变为空，容易出错

// unique_ptr的改进
unique_ptr<int> up1 = make_unique<int>(42);
// unique_ptr<int> up2 = up1;     // 编译错误，明确禁止
unique_ptr<int> up2 = move(up1);  // 明确的转移语义
```

#### 16.2.4 选择智能指针
```cpp
// 根据需求选择
class Resource {
public:
    Resource(int id) : id_(id) { cout << "Resource " << id_ << " created\n"; }
    ~Resource() { cout << "Resource " << id_ << " destroyed\n"; }
private:
    int id_;
};

// 独占所有权
unique_ptr<Resource> createResource(int id) {
    return make_unique<Resource>(id);
}

// 共享所有权
shared_ptr<Resource> shareResource() {
    static auto resource = make_shared<Resource>(999);
    return resource;  // 多个地方可以持有
}
```

### 🎯 **作用**
1. **自动内存管理**：RAII原则，自动释放内存
2. **异常安全**：即使抛出异常也能正确清理资源
3. **所有权语义**：明确表达对象的所有权关系
4. **防止内存泄漏**：替代原始指针的安全选择

### ⚖️ **优劣对比**

| 智能指针类型 | 优点 | 缺点 | 适用场景 |
|-------------|------|------|----------|
| **unique_ptr** | 零开销、移动语义 | 不能共享 | 独占资源 |
| **shared_ptr** | 可共享、引用计数 | 有开销、循环引用 | 共享资源 |
| **weak_ptr** | 打破循环引用 | 需要检查有效性 | 观察者模式 |

### 💡 **简单例子**
```cpp
#include <memory>
#include <iostream>
using namespace std;

class Cat {
private:
    string name_;
public:
    Cat(const string& name) : name_(name) {
        cout << "🐱 " << name_ << " 出生了！" << endl;
    }
    ~Cat() {
        cout << "🌈 " << name_ << " 去了彩虹桥..." << endl;
    }
    void meow() { cout << name_ << ": 喵~ " << endl; }
};

int main() {
    cout << "=== 智能指针的魔法 ===" << endl;
    
    {
        // 🎩 unique_ptr：独占的宠物
        auto myCat = make_unique<Cat>("小白");
        myCat->meow();
        
        // 🤝 shared_ptr：可以分享的宠物
        auto sharedCat = make_shared<Cat>("小黑");
        {
            auto anotherOwner = sharedCat;  // 两个主人
            sharedCat->meow();
            cout << "引用计数: " << sharedCat.use_count() << endl;
        }  // anotherOwner出作用域，但小黑还活着
        cout << "引用计数: " << sharedCat.use_count() << endl;
        
    }  // 作用域结束，所有猫咪自动被清理
    
    cout << "程序结束，没有内存泄漏！" << endl;
    return 0;
}
```

---

## 📦 第16.3章 标准模板库

### 📖 **定义**
标准模板库（STL）是C++标准库的核心部分，提供了通用的数据结构（容器）和算法，采用泛型编程思想，让代码更加可复用和高效。

### 🔧 **基本语法**

#### 16.3.1 模板类vector
```cpp
#include <vector>
using namespace std;

// 创建vector
vector<int> v1;                    // 空vector
vector<int> v2(5);                 // 5个元素，默认值0
vector<int> v3(5, 10);             // 5个元素，每个都是10
vector<int> v4{1, 2, 3, 4, 5};     // 列表初始化

// 基本操作
v1.push_back(100);                 // 尾部添加
v1.pop_back();                     // 删除尾部
cout << v1.size() << endl;         // 大小
cout << v1[0] << endl;             // 访问元素
```

#### 16.3.2 可对矢量执行的操作
```cpp
vector<int> v{10, 20, 30, 40, 50};

// 迭代器操作
for (auto it = v.begin(); it != v.end(); ++it) {
    cout << *it << " ";
}

// 插入和删除
v.insert(v.begin() + 2, 25);       // 在位置2插入25
v.erase(v.begin() + 1);            // 删除位置1的元素

// 容量操作
v.reserve(100);                     // 预留容量
v.resize(10, 0);                   // 调整大小为10，新元素为0
```

#### 16.3.3 对矢量可执行的其他操作
```cpp
vector<int> v1{1, 2, 3};
vector<int> v2{4, 5, 6};

// 赋值操作
v1 = v2;                           // 赋值
v1.assign(5, 100);                 // 赋值5个100

// 查找操作
auto it = find(v1.begin(), v1.end(), 100);
if (it != v1.end()) {
    cout << "找到了！" << endl;
}

// 排序
sort(v2.begin(), v2.end());        // 升序排序
```

#### 16.3.4 基于范围的for循环（C++11）
```cpp
vector<string> names{"Alice", "Bob", "Charlie"};

// 传统循环
for (size_t i = 0; i < names.size(); ++i) {
    cout << names[i] << " ";
}

// 基于范围的for循环（更简洁）
for (const auto& name : names) {
    cout << name << " ";
}

// 修改元素
for (auto& name : names) {
    name += "!";  // 每个名字后加感叹号
}
```

### 🎯 **作用**
1. **数据结构抽象**：提供常用容器，如vector、list、map等
2. **算法复用**：提供排序、查找、遍历等通用算法
3. **类型安全**：模板机制保证类型安全
4. **性能优化**：经过优化的高效实现

### ⚖️ **优劣对比**

| 对比项 | STL容器 | 原始数组 | 自己实现 |
|--------|---------|----------|----------|
| **易用性** | ✅ 丰富接口 | ❌ 基础操作 | ⚠️ 需要编写 |
| **安全性** | ✅ 边界检查 | ❌ 容易越界 | ⚠️ 取决于实现 |
| **性能** | ✅ 优化良好 | ✅ 最优 | ⚠️ 取决于水平 |
| **可移植性** | ✅ 标准库 | ✅ 语言内置 | ❌ 自定义 |

### 💡 **简单例子**
```cpp
#include <vector>
#include <algorithm>
#include <iostream>
using namespace std;

int main() {
    // 🎒 vector就像一个魔法背包
    vector<string> adventure_items;
    
    // 📦 往背包里装东西
    adventure_items.push_back("🗡️ 剑");
    adventure_items.push_back("🛡️ 盾");
    adventure_items.push_back("🧪 药水");
    adventure_items.push_back("🗝️ 钥匙");
    
    cout << "冒险背包里有 " << adventure_items.size() << " 样物品：" << endl;
    
    // 🎭 展示背包内容（基于范围的for循环）
    for (const auto& item : adventure_items) {
        cout << "- " << item << endl;
    }
    
    // 🔍 寻找特定物品
    auto sword = find(adventure_items.begin(), adventure_items.end(), "🗡️ 剑");
    if (sword != adventure_items.end()) {
        cout << "\n找到了武器！准备战斗！" << endl;
    }
    
    // 📊 按字母排序（魔法整理）
    sort(adventure_items.begin(), adventure_items.end());
    cout << "\n使用整理魔法后：" << endl;
    for (const auto& item : adventure_items) {
        cout << "- " << item << endl;
    }
    
    return 0;
}
```

---

## 🚀 第16.4章 泛型编程

### 📖 **定义**
泛型编程是一种编程范式，通过模板机制编写与数据类型无关的代码，实现代码复用。在C++中主要通过模板（template）来实现泛型编程。

### 🔧 **基本语法**

#### 16.4.1 为何使用迭代器
```cpp
#include <vector>
#include <list>
using namespace std;

// 传统方式：为每种容器写不同代码
void print_vector(const vector<int>& v) {
    for (size_t i = 0; i < v.size(); ++i) {
        cout << v[i] << " ";
    }
}

void print_list(const list<int>& l) {
    for (auto it = l.begin(); it != l.end(); ++it) {
        cout << *it << " ";
    }
}

// 泛型方式：一个函数处理所有容器
template<typename Iterator>
void print_range(Iterator first, Iterator last) {
    for (auto it = first; it != last; ++it) {
        cout << *it << " ";
    }
}
```

#### 16.4.2 迭代器类型
```cpp
#include <vector>
#include <list>
#include <forward_list>

// 不同的迭代器类型
vector<int> v{1, 2, 3, 4, 5};
vector<int>::iterator it1 = v.begin();        // 随机访问迭代器
it1 += 2;  // 可以跳跃

list<int> l{1, 2, 3, 4, 5};
list<int>::iterator it2 = l.begin();          // 双向迭代器
++it2; --it2;  // 可以前进后退，但不能跳跃

forward_list<int> fl{1, 2, 3, 4, 5};
forward_list<int>::iterator it3 = fl.begin(); // 前向迭代器
++it3;  // 只能前进
```

#### 16.4.3 迭代器层次结构
```cpp
// 迭代器的继承层次（概念上的）
/*
输入迭代器     输出迭代器
    ↓             ↓
  前向迭代器 ← 合并
    ↓
  双向迭代器
    ↓
 随机访问迭代器
*/

// 不同算法需要不同级别的迭代器
template<typename InputIt, typename T>
InputIt find(InputIt first, InputIt last, const T& value) {
    // 只需要输入迭代器
    for (; first != last; ++first) {
        if (*first == value) return first;
    }
    return last;
}

template<typename RandomIt>
void sort(RandomIt first, RandomIt last) {
    // 需要随机访问迭代器（可以跳跃访问）
    // ... 快速排序实现
}
```

#### 16.4.4 概念、改进和模型
用于对模板参数进行约束和验证。它让模板参数必须满足特定的要求，提供更清晰的错误信息和更安全的模板编程。

| 特性       | 传统SFINAE     | 概念约束     |
|------------|---------------|-------------|
| 可读性     | ❌ 复杂难懂    | ✅ 清晰直观  |
| 错误信息   | ❌ 冗长模糊    | ✅ 简洁明确  |
| 编译速度   | ⚠️ 较慢        | ✅ 更快      |
| 可组合性   | ❌ 难以组合    | ✅ 易于组合  |
| 标准化     | ⚠️ 各种技巧    | ✅ 统一语法  |

requires 是现代C++模板编程的核心：
| 特点         | 说明                                 |
|--------------|--------------------------------------|
| 🎪 双重身份   | 既能定义概念，又能应用约束           |
| 🔍 四种要求   | 简单、类型、复合、嵌套               |
| 🌈 灵活语法   | 三种位置，多种组合                   |
| 💡 设计哲学   | 让编译器理解你的意图                 |
```cpp
// C++20概念（Concepts）示例
#include <concepts>

// 定义概念
template<typename T>
concept Printable = requires(T t) {//requires是concepts的关键字，定义概念时描述类型需要满足的要求
    std::cout << t;  // T必须支持输出
    //在此处写明要求，再比如下文
    /*template<typename Ingredient>
  concept Cookable = requires(Ingredient i) {
      i.wash();    // 必须能清洗
      i.cut();     // 必须能切，只是检查类型是否有这个方法，它不会自动为你创建这个方法
      i.cook();    // 必须能烹饪，即这些需要自己定义，且满足i有权限调动
  };*/
};

// 使用概念约束模板
template<Printable T>
void print_value(const T& value) {
    std::cout << value << std::endl;
}

// 改进的迭代器概念
template<typename It>
concept InputIterator = requires(It it) {
    *it;        // 可解引用
    ++it;       // 可递增
    it == it;   // 可比较
};
```

#### 16.4.5 容器种类

| **类别**      | **容器**                | **核心语义/用途**         | **典型复杂度**<br>（查 / 插 / 删 / 随机访问） | **优势**                              | **劣势**                              | **典型场景**                  |
|:------------:|:----------------------:|:------------------------:|:--------------------------------------------:|:--------------------------------------:|:--------------------------------------:|:-----------------------------:|
| 序列容器     | `array`                | 固定大小顺序存放         | - / - / - / **O(1)**                         | 零开销、栈上分配、缓存友好             | 大小编译期固定                         | 固定长度数据、嵌入式          |
| 序列容器     | `vector`               | 连续内存、按位置         | 线性查找 / 末尾**O(1)**<br>中间**O(n)** / 同左 / **O(1)** | 默认首选、缓存友好、支持预留容量        | 中间插删慢、扩容需搬移                  | 动态数组、批量处理、算法搭配  |
| 序列容器     | `deque`                | 分段连续、两端高效       | 线性查找 / 头尾**O(1)**<br>中间**O(n)** / 同左 / **O(1)** | 头尾操作高效、不需整体搬移              | 中间操作慢、缓存性次于vector            | 双端队列、任务/缓冲区         |
| 序列容器     | `list`                 | 双向链表                 | 线性 / **O(1)定位后** / **O(1)定位后** / 无   | 任意位置插删**O(1)**、迭代器稳定        | 无随机访问、节点额外内存、遍历慢         | 频繁中间插删且需迭代器稳定    |
| 序列容器     | `forward_list`         | 单向链表                 | 线性 / **O(1)定位后** / **O(1)定位后** / 无   | 更省内存、结构极简                     | 只能前向、接口最简                      | 流式处理、极低开销单向结构    |
| 有序关联     | `set`                  | 唯一键、自动排序         | **O(log n)** / **O(log n)** / **O(log n)** / 无 | 自动有序、支持范围查询                 | 节点开销、比哈希慢                       | 去重集合、区间检索            |
| 有序关联     | `multiset`             | 可重复键、自动排序       | **O(log n)** / **O(log n)** / **O(log n)** / 无 | 允许重复、同上                         | 同上                                    | 频次统计、排名                |
| 有序关联     | `map`                  | 键值对、自动排序         | **O(log n)** / **O(log n)** / **O(log n)** / 无 | 有序遍历、下界/上界                    | 节点开销                                | 配置表、按键范围查询          |
| 有序关联     | `multimap`             | 多值映射、自动排序       | **O(log n)** / **O(log n)** / **O(log n)** / 无 | 一键多值                               | 节点开销                                | 反向索引、多条记录            |
| 无序关联     | `unordered_set`        | 唯一键、哈希存储         | 平均**O(1)** / **O(1)** / **O(1)** / 无       | 查找最快、吞吐高                       | 无序、最坏**O(n)**、桶内存               | 高速存在性判断                |
| 无序关联     | `unordered_multiset`   | 可重复键、哈希存储       | 平均**O(1)** / **O(1)** / **O(1)** / 无       | 允许重复、快速                         | 无序                                    | 词频/计数                     |
| 无序关联     | `unordered_map`        | 键值对、哈希存储         | 平均**O(1)** / **O(1)** / **O(1)** / 无       | 查找/插入最快                          | 无序、需调桶                            | 缓存、路由、索引              |
| 无序关联     | `unordered_multimap`   | 多值映射、哈希存储       | 平均**O(1)** / **O(1)** / **O(1)** / 无       | 一键多值、快速                         | 无序                                    | 反向索引（多匹配）            |
| 容器适配器   | `stack`                | LIFO 栈                  | - / push **O(1)** / pop **O(1)** / -         | 语义清晰、接口极简                     | 不可遍历/查找                            | 调用栈、撤销操作               |
| 容器适配器   | `queue`                | FIFO 队列                | - / push **O(1)** / pop **O(1)** / -         | 入队出队简单                           | 不可遍历/查找                            | 任务排队、消息队列             |
| 容器适配器   | `priority_queue`       | 堆（默认最大堆）         | - / push **O(log n)** / pop **O(log n)** / top **O(1)** | 快速取极值                             | 不支持遍历/查找                           | 调度、事件驱动、TopK           |
```cpp
#include <vector>
#include <list>
#include <deque>
#include <set>
#include <map>
#include <unordered_map>
#include <stack>
#include <queue>

// 序列容器
vector<int> v;        // 动态数组
list<int> l;          // 双向链表
deque<int> d;         // 双端队列

// 关联容器
set<int> s;           // 有序集合
map<string, int> m;   // 有序映射
unordered_map<string, int> um;  // 哈希表

// 容器适配器
stack<int> st;        // 栈
queue<int> q;         // 队列
priority_queue<int> pq;  // 优先队列
```

#### 16.4.6 关联容器
```cpp
#include <set>
#include <map>

// set：存储唯一元素的有序集合
set<int> numbers{5, 2, 8, 2, 1};  // 自动去重和排序：{1, 2, 5, 8}
numbers.insert(3);                 // 插入元素
if (numbers.count(5)) {            // 查找元素
    cout << "找到了5" << endl;
}

// map：键值对的有序映射
map<string, int> ages;
ages["Alice"] = 25;
ages["Bob"] = 30;
ages.insert({"Charlie", 22});

for (const auto& [name, age] : ages) {  // C++17结构化绑定
    cout << name << " is " << age << " years old" << endl;
}
```

#### 16.4.7 无序关联容器（C++11）
```cpp
#include <unordered_set>
#include <unordered_map>

// 基于哈希表的无序容器
unordered_set<string> words{"hello", "world", "cpp"};
words.insert("programming");

unordered_map<string, string> dictionary;
dictionary["hello"] = "你好";
dictionary["world"] = "世界";

// 查找更快，但无序
for (const auto& word : words) {
    cout << word << " ";  // 输出顺序不确定
}
```

### 🎯 **作用**
1. **代码复用**：一套代码处理多种数据类型
2. **类型安全**：编译时检查类型匹配
3. **性能优化**：模板展开，无运行时开销
4. **抽象层次**：提供统一的编程接口

### ⚖️ **优劣对比**

| 对比项 | 泛型编程 | 面向对象 | 过程式编程 |
|--------|----------|----------|------------|
| **代码复用** | ✅ 类型无关 | ⚠️ 继承机制 | ❌ 重复编写 |
| **性能** | ✅ 编译时优化 | ⚠️ 虚函数开销 | ✅ 直接调用 |
| **复杂度** | ⚠️ 模板复杂 | ⚠️ 继承复杂 | ✅ 简单直接 |
| **维护性** | ✅ 统一接口 | ✅ 封装良好 | ❌ 分散重复 |

### 💡 **简单例子**
```cpp
#include <vector>
#include <list>
#include <algorithm>
#include <iostream>
using namespace std;

// 🎯 泛型函数：可以处理任何容器
template<typename Container, typename Value>
bool contains(const Container& container, const Value& value) {
    return find(container.begin(), container.end(), value) != container.end();
}

// 🎨 泛型打印函数
template<typename Container>
void print_container(const Container& container, const string& name) {
    cout << name << ": [";
    bool first = true;
    for (const auto& item : container) {
        if (!first) cout << ", ";
        cout << item;
        first = false;
    }
    cout << "]" << endl;
}

int main() {
    cout << "=== 泛型编程的魔力 ===" << endl;
    
    // 🚗 不同的"车库"（容器）
    vector<string> sports_cars{"Ferrari", "Lamborghini", "Porsche"};
    list<string> family_cars{"Toyota", "Honda", "Volkswagen"};
    
    print_container(sports_cars, "跑车车库");
    print_container(family_cars, "家用车车库");
    
    // 🔍 通用搜索功能
    string target = "Ferrari";
    if (contains(sports_cars, target)) {
        cout << "在跑车车库找到了 " << target << "！🏎️" << endl;
    }
    
    if (contains(family_cars, target)) {
        cout << "在家用车车库找到了 " << target << "！🚗" << endl;
    } else {
        cout << "家用车车库里没有 " << target << " 😅" << endl;
    }
    
    return 0;
}
```

---

## 🔢 第16.5章 函数对象

### 📖 **定义**
函数对象（Function Object，也称为仿函数Functor）是重载了函数调用运算符`operator()`的类的对象。就相当于重载了（），它们可以像函数一样被调用，但比普通函数更灵活，可以保存状态。（函数对象确实是运算符重载的一种，但运算符重载的概念更广泛。函数对象是让对象具有函数行为的一种优雅方式）

### 🔧 **基本语法**

#### 16.5.1 函数符概念
```cpp
#include <iostream>
using namespace std;

// 简单的函数对象
class Multiply {
private:
    int factor_;
public:
    Multiply(int factor) : factor_(factor) {}
    
    // 重载函数调用运算符
    int operator()(int x) const {
        return x * factor_;
    }
};

// 使用函数对象
int main() {
    Multiply double_it(2);      // 创建一个"乘以2"的函数对象
    Multiply triple_it(3);      // 创建一个"乘以3"的函数对象
    
    cout << double_it(5) << endl;   // 输出：10
    cout << triple_it(4) << endl;   // 输出：12
    
    return 0;
}
```

#### 16.5.2 预定义的函数符
STL标准库已经写好的常用函数对象，我们不需要自己定义，直接使用就行。
**STL预定义函数对象（三线表）**

| 类别         | 函数对象             | 语法                    | 功能/功能描述      |
|:------------:|:--------------------:|:-----------------------:|:------------------:|
| 算术         | plus<T>              | plus<int>()             | 加法 a + b         |
|              | minus<T>             | minus<int>()            | 减法 a - b         |
|              | multiplies<T>        | multiplies<int>()       | 乘法 a * b         |
|              | divides<T>           | divides<int>()          | 除法 a / b         |
|              | modulus<T>           | modulus<int>()          | 取模 a % b         |
|              | negate<T>            | negate<int>()           | 取负 -a            |
| 比较         | less<T>              | less<int>()             | 小于 a < b         |
|              | greater<T>           | greater<int>()          | 大于 a > b         |
|              | less_equal<T>        | less_equal<int>()       | 小于等于 a <= b    |
|              | greater_equal<T>     | greater_equal<int>()    | 大于等于 a >= b    |
|              | equal_to<T>          | equal_to<int>()         | 等于 a == b        |
|              | not_equal_to<T>      | not_equal_to<int>()     | 不等于 a != b      |
| 逻辑         | logical_and<T>       | logical_and<bool>()     | 逻辑与 a && b      |
|              | logical_or<T>        | logical_or<bool>()      | 逻辑或 a \|\| b    |
|              | logical_not<T>       | logical_not<bool>()     | 逻辑非 !a          |
| 位运算       | bit_and<T>           | bit_and<int>()          | 按位与 a & b       |
|              | bit_or<T>            | bit_or<int>()           | 按位或 a \| b      |
|              | bit_xor<T>           | bit_xor<int>()          | 按位异或 a ^ b     |
|              | bit_not<T>           | bit_not<int>()          | 按位非 ~a          |

位运算是直接对整数的二进制位进行操作的运算，不涉及进位，逐位计算。
- 速度快：直接操作二进制位，比普通运算快
- 节省内存：可以用一个整数表示多个布尔值
- 底层控制：直接控制硬件层面的位操作
- 算法优化：很多算法用位运算可以大大优化

| 类别         | 适配器               | 语法                              | 功能描述               | 使用场景           | 解决的问题                   |
|:------------:|:--------------------:|:----------------------------------:|:----------------------:|:------------------:|:----------------------------:|
| 绑定器       | bind1st<F,T>         | bind1st(plus<int>(), 10)           | 绑定第一个参数         | 固定函数参数       | 二元函数变一元函数           |
|              | bind2nd<F,T>         | bind2nd(greater<int>(), 5)         | 绑定第二个参数         | 固定函数参数       | 二元函数变一元函数           |
|              | bind<F,Args...>      | bind(func, _1, 5)                  | 通用绑定器(C++11)      | 复杂参数绑定       | 灵活的参数组合               |
| 否定器       | not1<F>              | not1(is_even)                      | 一元函数否定           | 逻辑取反           | 避免写重复的否定逻辑         |
|              | not2<F>              | not2(less<int>())                  | 二元函数否定           | 逻辑取反           | 避免写重复的否定逻辑         |
| 函数指针适配器 | ptr_fun<F>          | ptr_fun(my_func)                   | 普通函数指针适配       | 普通函数适配       | 让C风格函数配合STL           |
|              | ptr_fun<F>           | ptr_fun(&Class::static_method)      | 静态成员函数适配       | 普通函数适配       | 让C风格函数配合STL           |
| 成员函数适配器 | mem_fun<F>          | mem_fun(&Class::method)            | 对象指针成员函数       | 对象指针成员函数   | 面向对象编程配合STL           |
|              | mem_fun_ref<F>       | mem_fun_ref(&Class::method)        | 对象引用成员函数       | 对象引用成员函数   | 值语义对象配合STL             |
| 智能指针适配器 | mem_fn<F>           | mem_fn(&Class::method)             | 通用成员函数适配(C++11)| 通用成员函数       | 统一处理各种对象类型           |
```cpp
#include <functional>
#include <vector>
#include <algorithm>

// STL预定义的函数对象
vector<int> numbers{5, 2, 8, 1, 9, 3};

// 使用预定义函数对象排序
sort(numbers.begin(), numbers.end(), greater<int>());  // 降序
// 结果：{9, 8, 5, 3, 2, 1}

// 算术函数对象
plus<int> add;
minus<int> subtract;
multiplies<int> multiply;

cout << add(10, 20) << endl;        // 30
cout << subtract(10, 3) << endl;    // 7
cout << multiply(4, 5) << endl;     // 20

// 比较函数对象
less<int> is_less;
equal_to<int> is_equal;

cout << is_less(3, 5) << endl;      // true
cout << is_equal(3, 3) << endl;     // true
```

#### 16.5.3 自适应函数符和函数适配器
```cpp
#include <functional>
#include <algorithm>
#include <vector>

vector<int> numbers{1, 2, 3, 4, 5, 6, 7, 8, 9, 10};
vector<int> result;

// 使用bind创建新的函数对象
auto multiply_by_3 = bind(multiplies<int>(), placeholders::_1, 3);

// 将每个元素乘以3
transform(numbers.begin(), numbers.end(), back_inserter(result), multiply_by_3);
// result: {3, 6, 9, 12, 15, 18, 21, 24, 27, 30}

// 使用lambda表达式（C++11，更现代的方式）
transform(numbers.begin(), numbers.end(), result.begin(), 
          [](int x) { return x * 3; });
```

### 🎯 **作用**
1. **状态保存**：可以在调用之间保持状态
2. **参数化行为**：通过构造函数参数定制行为
3. **性能优化**：比函数指针更容易被内联优化
4. **STL兼容性**：与STL算法完美配合

### ⚖️ **优劣对比**

| 对比项 | 函数对象 | 普通函数 | Lambda表达式 |
|--------|----------|----------|--------------|
| **状态保存** | ✅ 可以保存 | ❌ 无状态 | ⚠️ 捕获变量 |
| **性能** | ✅ 易内联 | ✅ 直接调用 | ✅ 易内联 |
| **代码量** | ⚠️ 需要类定义 | ✅ 简洁 | ✅ 简洁 |
| **复用性** | ✅ 可复用 | ✅ 可复用 | ⚠️ 局部定义 |

### 💡 **简单例子**
```cpp
#include <vector>
#include <algorithm>
#include <functional>
#include <iostream>
using namespace std;

// 🎰 创建一个计数器函数对象
class Counter {
private:
    mutable int count_;  // mutable允许const函数修改
public:
    Counter() : count_(0) {}
    
    int operator()() const {
        return ++count_;
    }
    
    int get_count() const { return count_; }
};

// 🎯 创建一个条件检查器
class InRange {
private:
    int min_, max_;
public:
    InRange(int min, int max) : min_(min), max_(max) {}
    
    bool operator()(int value) const {
        return value >= min_ && value <= max_;
    }
};

int main() {
    cout << "=== 函数对象的魔法世界 ===" << endl;
    
    // 🎰 计数器魔法
    Counter magic_counter;
    cout << "魔法计数器：";
    for (int i = 0; i < 5; ++i) {
        cout << magic_counter() << " ";  // 每次调用都会递增
    }
    cout << "\n总共计数了 " << magic_counter.get_count() << " 次" << endl;
    
    // 🎯 范围检查魔法
    vector<int> magic_numbers{1, 5, 10, 15, 20, 25, 30};
    InRange in_teen_range(10, 19);  // 10-19范围检查器
    
    cout << "\n魔法数字：";
    for (int num : magic_numbers) {
        cout << num << " ";
    }
    
    // 找出在青少年范围内的数字
    auto teen_count = count_if(magic_numbers.begin(), magic_numbers.end(), in_teen_range);
    cout << "\n在10-19范围内的数字有 " << teen_count << " 个" << endl;
    
    // 🚀 使用STL预定义函数对象
    cout << "\n按降序排列：";
    sort(magic_numbers.begin(), magic_numbers.end(), greater<int>());
    for (int num : magic_numbers) {
        cout << num << " ";
    }
    cout << endl;
    
    return 0;
}
```

---

## 🧮 第16.6章 算法

### 📖 **定义**
STL算法是一组通用的函数模板，用于处理容器中的数据。它们通过迭代器与容器解耦，提供了查找、排序、变换、数值计算等常用操作。


| 分类     | 算法名                | 语法                                   | 功能描述         | 时间复杂度     | 头文件           |
|----------|----------------------|----------------------------------------|------------------|---------------|------------------|
| 查找     | find                 | find(beg, end, val)                    | 查找指定值       | O(n)          | \<algorithm\>    |
|          | find_if              | find_if(beg, end, pred)                | 条件查找         | O(n)          | \<algorithm\>    |
|          | binary_search        | binary_search(beg, end, val)           | 二分查找         | O(log n)      | \<algorithm\>    |
|          | lower_bound          | lower_bound(beg, end, val)             | 下界位置         | O(log n)      | \<algorithm\>    |
|          | upper_bound          | upper_bound(beg, end, val)             | 上界位置         | O(log n)      | \<algorithm\>    |
| 排序     | sort                 | sort(beg, end)                         | 排序             | O(n log n)    | \<algorithm\>    |
|          | stable_sort          | stable_sort(beg, end)                  | 稳定排序         | O(n log n)    | \<algorithm\>    |
|          | partial_sort         | partial_sort(beg, mid, end)            | 部分排序         | O(n log n)    | \<algorithm\>    |
|          | nth_element          | nth_element(beg, nth, end)             | 第n小元素        | O(n)          | \<algorithm\>    |
| 复制     | copy                 | copy(beg, end, dest)                   | 复制元素         | O(n)          | \<algorithm\>    |
|          | copy_if              | copy_if(beg, end, dest, pred)          | 条件复制         | O(n)          | \<algorithm\>    |
|          | copy_n               | copy_n(beg, n, dest)                   | 复制n个元素      | O(n)          | \<algorithm\>    |
| 变换     | transform            | transform(beg, end, dest, op)          | 变换元素         | O(n)          | \<algorithm\>    |
|          | replace              | replace(beg, end, old, new)            | 替换值           | O(n)          | \<algorithm\>    |
|          | replace_if           | replace_if(beg, end, pred, new)        | 条件替换         | O(n)          | \<algorithm\>    |
| 删除     | remove               | remove(beg, end, val)                  | 删除值           | O(n)          | \<algorithm\>    |
|          | remove_if            | remove_if(beg, end, pred)              | 条件删除         | O(n)          | \<algorithm\>    |
|          | unique               | unique(beg, end)                       | 去重             | O(n)          | \<algorithm\>    |
| 重排     | reverse              | reverse(beg, end)                      | 反转             | O(n)          | \<algorithm\>    |
|          | rotate               | rotate(beg, mid, end)                  | 旋转             | O(n)          | \<algorithm\>    |
|          | shuffle              | shuffle(beg, end, gen)                 | 随机打乱         | O(n)          | \<algorithm\>    |
| 数值     | accumulate           | accumulate(beg, end, init)             | 累加             | O(n)          | \<numeric\>      |
|          | partial_sum          | partial_sum(beg, end, dest)            | 部分和           | O(n)          | \<numeric\>      |
|          | adjacent_difference  | adjacent_difference(beg, end, dest)    | 相邻差           | O(n)          | \<numeric\>      |
| 集合     | merge                | merge(beg1, end1, beg2, end2, dest)    | 合并有序序列     | O(n+m)        | \<algorithm\>    |
|          | includes             | includes(beg1, end1, beg2, end2)       | 包含关系         | O(n+m)        | \<algorithm\>    |
| 堆操作   | make_heap            | make_heap(beg, end)                    | 建堆             | O(n)          | \<algorithm\>    |
|          | push_heap            | push_heap(beg, end)                    | 入堆             | O(log n)      | \<algorithm\>    |
|          | pop_heap             | pop_heap(beg, end)                     | 出堆             | O(log n)      | \<algorithm\>    |
| 最值     | min_element          | min_element(beg, end)                  | 最小元素位置     | O(n)          | \<algorithm\>    |
|          | max_element          | max_element(beg, end)                  | 最大元素位置     | O(n)          | \<algorithm\>    |
| 计数     | count                | count(beg, end, val)                   | 计数特定值       | O(n)          | \<algorithm\>    |
|          | count_if             | count_if(beg, end, pred)               | 条件计数         | O(n)          | \<algorithm\>    |
### 🔧 **基本语法**

#### 16.6.1 算法组
```cpp
#include <algorithm>
#include <numeric>
#include <vector>

vector<int> data{5, 2, 8, 1, 9, 3};

// 非修改算法
auto it = find(data.begin(), data.end(), 8);        // 查找
int count = count_if(data.begin(), data.end(), 
                    [](int x) { return x > 5; });   // 计数

// 修改算法
sort(data.begin(), data.end());                     // 排序
reverse(data.begin(), data.end());                  // 反转
transform(data.begin(), data.end(), data.begin(),
          [](int x) { return x * 2; });             // 变换

// 数值算法
int sum = accumulate(data.begin(), data.end(), 0);  // 求和
```

#### 16.6.2 算法的通用特征
```cpp
#include <algorithm>
#include <iterator>

// 大多数算法都有类似的签名模式：
// algorithm(first, last, other_params...)

vector<int> source{1, 2, 3, 4, 5};
vector<int> dest(5);

// 复制算法
copy(source.begin(), source.end(), dest.begin());

// 带谓词的算法
auto even_count = count_if(source.begin(), source.end(),
                          [](int x) { return x % 2 == 0; });

// 返回迭代器的算法
auto max_it = max_element(source.begin(), source.end());
if (max_it != source.end()) {
    cout << "最大值：" << *max_it << endl;
}
```

#### 16.6.3 STL和string类
```cpp
#include <string>
#include <algorithm>
#include <cctype>

string text = "Hello World";

// string也支持STL算法
sort(text.begin(), text.end());  // 对字符串排序

// 转换为大写
transform(text.begin(), text.end(), text.begin(),
          [](char c) { return toupper(c); });

// 查找字符
auto pos = find(text.begin(), text.end(), 'W');
if (pos != text.end()) {
    cout << "找到字符W" << endl;
}

// 反转字符串
reverse(text.begin(), text.end());
```

#### 16.6.4 函数和容器方法
```cpp
#include <vector>
#include <list>
#include <algorithm>

// 一些容器有自己的成员函数版本
list<int> my_list{5, 2, 8, 1, 9, 3};

// 使用成员函数（通常更高效）
my_list.sort();         // list自己的排序方法
my_list.reverse();      // list自己的反转方法

// 而不是使用通用算法
// sort(my_list.begin(), my_list.end());  // 这对list无效！

vector<int> my_vector{5, 2, 8, 1, 9, 3};
// vector没有自己的sort方法，使用通用算法
sort(my_vector.begin(), my_vector.end());
```

#### 16.6.5 使用STL
```cpp
#include <vector>
#include <algorithm>
#include <numeric>
#include <iterator>
#include <iostream>

int main() {
    vector<int> numbers{1, 2, 3, 4, 5, 6, 7, 8, 9, 10};
    
    // 综合使用多个算法
    
    // 1. 找出偶数
    vector<int> evens;
    copy_if(numbers.begin(), numbers.end(), back_inserter(evens),
            [](int x) { return x % 2 == 0; });
    
    // 2. 对偶数求平方
    transform(evens.begin(), evens.end(), evens.begin(),
              [](int x) { return x * x; });
    
    // 3. 求和
    int sum = accumulate(evens.begin(), evens.end(), 0);
    
    cout << "偶数的平方和：" << sum << endl;  // 4+16+36+64+100 = 220
    
    return 0;
}
```

### 🎯 **作用**
1. **代码复用**：避免重复实现常用算法
2. **性能优化**：经过高度优化的实现
3. **类型安全**：模板保证类型匹配
4. **标准化**：统一的算法接口

### ⚖️ **优劣对比**

| 对比项 | STL算法 | 手写循环 | 容器成员函数 |
|--------|---------|----------|--------------|
| **开发效率** | ✅ 现成可用 | ❌ 需要编写 | ✅ 针对优化 |
| **错误率** | ✅ 经过测试 | ⚠️ 容易出错 | ✅ 经过测试 |
| **性能** | ✅ 高度优化 | ⚠️ 取决于水平 | ✅ 最优化 |
| **通用性** | ✅ 适用所有容器 | ✅ 灵活 | ❌ 特定容器 |


| 容器                  | 函数名             | 语法                        | 功能描述               | 返回值                  |
|-----------------------|--------------------|-----------------------------|------------------------|-------------------------|
| **vector**            | size()             | vec.size()                  | 返回当前元素个数       | size_t                  |
|                       | capacity()         | vec.capacity()              | 返回当前容量           | size_t                  |
|                       | empty()            | vec.empty()                 | 检查是否为空           | bool                    |
|                       | max_size()         | vec.max_size()              | 返回最大容量           | size_t                  |
|                       | resize(n)          | vec.resize(n)               | 调整大小为n            | void                    |
|                       | resize(n, val)     | vec.resize(n, val)          | 调整大小并用val填充    | void                    |
|                       | reserve(n)         | vec.reserve(n)              | 预留容量n              | void                    |
|                       | shrink_to_fit()    | vec.shrink_to_fit()         | 释放多余容量           | void                    |
|                       | at(i)              | vec.at(i)                   | 安全访问第i个元素      | T&                      |
|                       | operator[]         | vec[i]                      | 直接访问第i个元素      | T&                      |
|                       | front()            | vec.front()                 | 返回第一个元素引用     | T&                      |
|                       | back()             | vec.back()                  | 返回最后一个元素引用   | T&                      |
|                       | data()             | vec.data()                  | 返回内部数组指针       | T*                      |
|                       | push_back(x)       | vec.push_back(x)            | 尾部添加元素           | void                    |
|                       | pop_back()         | vec.pop_back()              | 删除最后一个元素       | void                    |
|                       | insert(pos, x)     | vec.insert(pos, x)          | 在pos位置插入x         | iterator                |
|                       | insert(pos, n, x)  | vec.insert(pos, n, x)       | 插入n个x               | void                    |
|                       | erase(pos)         | vec.erase(pos)              | 删除pos位置元素        | iterator                |
|                       | clear()            | vec.clear()                 | 清空所有元素           | void                    |
|                       | assign(n, val)     | vec.assign(n, val)          | 用n个val替换           | void                    |
|                       | emplace_back(args) | vec.emplace_back(args)      | 尾部构造元素           | void                    |
| **list**              | push_front(x)      | lst.push_front(x)           | 头部添加元素           | void                    |
|                       | pop_front()        | lst.pop_front()             | 删除第一个元素         | void                    |
|                       | sort()             | lst.sort()                  | 排序                   | void                    |
|                       | sort(comp)         | lst.sort(comp)              | 使用比较函数排序       | void                    |
|                       | reverse()          | lst.reverse()               | 反转                   | void                    |
|                       | merge(other)       | lst.merge(other)            | 合并有序链表           | void                    |
|                       | splice(pos, other) | lst.splice(pos, other)      | 移动元素               | void                    |
|                       | remove(val)        | lst.remove(val)             | 删除所有val            | void                    |
|                       | remove_if(pred)    | lst.remove_if(pred)         | 条件删除               | void                    |
|                       | unique()           | lst.unique()                | 去重                   | void                    |
| **deque**             | push_front(x)      | dq.push_front(x)            | 头部添加元素           | void                    |
|                       | pop_front()        | dq.pop_front()              | 删除第一个元素         | void                    |
|                       | push_back(x)       | dq.push_back(x)             | 尾部添加元素           | void                    |
|                       | pop_back()         | dq.pop_back()               | 删除最后一个元素       | void                    |
| **set/multiset**      | find(key)          | s.find(key)                 | 查找键key              | iterator                |
|                       | count(key)         | s.count(key)                | 返回键key数量          | size_t                  |
|                       | lower_bound(key)   | s.lower_bound(key)          | 返回第一个不小于key的迭代器 | iterator           |
|                       | upper_bound(key)   | s.upper_bound(key)          | 返回第一个大于key的迭代器   | iterator           |
|                       | equal_range(key)   | s.equal_range(key)          | 返回键key的范围        | pair<iterator,iterator> |
|                       | insert(key)        | s.insert(key)               | 插入键key              | pair<iterator,bool>     |
|                       | insert(pos, key)   | s.insert(pos, key)          | 在pos位置提示插入      | iterator                |
|                       | emplace(args)      | s.emplace(args)             | 构造并插入元素         | pair<iterator,bool>     |
|                       | erase(key)         | s.erase(key)                | 删除键key              | size_t                  |
|                       | erase(pos)         | s.erase(pos)                | 删除pos位置元素        | iterator                |
|                       | clear()            | s.clear()                   | 清空所有元素           | void                    |
| **map/multimap**      | find(key)          | m.find(key)                 | 查找键key              | iterator                |
|                       | count(key)         | m.count(key)                | 返回键key数量          | size_t                  |
|                       | lower_bound(key)   | m.lower_bound(key)          | 返回第一个不小于key的迭代器 | iterator           |
|                       | upper_bound(key)   | m.upper_bound(key)          | 返回第一个大于key的迭代器   | iterator           |
|                       | equal_range(key)   | m.equal_range(key)          | 返回键key的范围        | pair<iterator,iterator> |
|                       | insert({key,val})  | m.insert({key,val})         | 插入键值对             | pair<iterator,bool>     |
|                       | emplace(key,val)   | m.emplace(key,val)          | 构造并插入键值对       | pair<iterator,bool>     |
|                       | erase(key)         | m.erase(key)                | 删除键key              | size_t                  |
|                       | operator[]         | m[key]                      | 访问键key对应的值      | T&                      |
|                       | at(key)            | m.at(key)                   | 安全访问键key对应的值  | T&                      |
| **unordered_set/multiset** | insert(key)    | us.insert(key)              | 插入键key              | pair<iterator,bool>     |
|                       | emplace(args)      | us.emplace(args)            | 构造并插入元素         | pair<iterator,bool>     |
|                       | erase(key)         | us.erase(key)               | 删除键key              | size_t                  |
|                       | find(key)          | us.find(key)                | 查找键key              | iterator                |
|                       | count(key)         | us.count(key)               | 计数键key              | size_t                  |
|                       | bucket_count()     | us.bucket_count()           | 返回桶数量             | size_t                  |
|                       | load_factor()      | us.load_factor()            | 返回当前负载因子       | float                   |
|                       | rehash(n)          | us.rehash(n)                | 重新哈希               | void                    |
|                       | reserve(n)         | us.reserve(n)               | 预留空间               | void                    |
| **unordered_map/multimap** | insert({key,val}) | um.insert({key,val})     | 插入键值对             | pair<iterator,bool>     |
|                       | emplace(key,val)   | um.emplace(key,val)         | 构造并插入键值对       | pair<iterator,bool>     |
|                       | erase(key)         | um.erase(key)               | 删除键key              | size_t                  |
|                       | find(key)          | um.find(key)                | 查找键key              | iterator                |
|                       | count(key)         | um.count(key)               | 计数键key              | size_t                  |
|                       | operator[]         | um[key]                     | 访问键key对应的值      | T&                      |
|                       | at(key)            | um.at(key)                  | 安全访问键key对应的值  | T&                      |
|                       | bucket_count()     | um.bucket_count()           | 返回桶数量             | size_t                  |
|                       | load_factor()      | um.load_factor()            | 返回当前负载因子       | float                   |
|                       | rehash(n)          | um.rehash(n)                | 重新哈希               | void                    |
|                       | reserve(n)         | um.reserve(n)               | 预留空间               | void                    |
| **通用容器接口**      | size()             | container.size()            | 返回元素个数           | size_t                  |
|                       | empty()            | container.empty()           | 检查是否为空           | bool                    |
|                       | max_size()         | container.max_size()        | 返回最大容量           | size_t                  |
|                       | clear()            | container.clear()           | 清空所有元素           | void                    |
|                       | swap(other)        | container.swap(other)       | 与other交换内容        | void                    |
|                       | begin()            | container.begin()           | 返回开始迭代器         | iterator                |
|                       | end()              | container.end()             | 返回结束迭代器         | iterator                |
|                       | rbegin()           | container.rbegin()          | 返回反向开始迭代器     | reverse_iterator        |
|                       | rend()             | container.rend()            | 返回反向结束迭代器     | reverse_iterator        |
|                       | cbegin()           | container.cbegin()          | 返回const开始迭代器    | const_iterator          |
|                       | cend()             | container.cend()            | 返回const结束迭代器    | const_iterator          |
|                       | crbegin()          | container.crbegin()         | 返回const反向开始迭代器| const_reverse_iterator  |
|                       | crend()            | container.crend()           | 返回const反向结束迭代器| const_reverse_iterator  |
### 💡 **简单例子**
```cpp
#include <vector>
#include <algorithm>
#include <numeric>
#include <iostream>
#include <string>
using namespace std;

// 🏫 学生成绩管理系统
struct Student {
    string name;
    int score;
    
    Student(const string& n, int s) 
            : name(n), score(s) {}
};

int main() {
    cout << "=== STL算法 ===" << endl;
    
    // 📚 学生成绩单
    vector<Student> students{
        {"Alice", 85}, {"Bob", 92}, {"Charlie", 78},
        {"Diana", 95}, {"Eve", 88}, {"Frank", 72}
    };
    
    // 🔍 查找最高分学生
    auto top_student = max_element(students.begin(), students.end(),
        [](const Student& a, const Student& b) {
            return a.score < b.score;
        });//使用 lambda 表达式定义比较规则：[](const Student& a, const Student& b) { return a.score < b.score; }
           //当 a.score < b.score 返回 true 时，表示 a 的分数小于 b 的分数
           //max_element 会找到使得这个比较返回 false 的元素，即分数最高的学生
           //[] 写法是 C++ 中的 lambda 表达式（lambda expression），也叫匿名函数。
           //空括号 [] 表示不捕获任何外部变量
    
    cout << "🏆 最高分学生：" << top_student->name 
         << " (" << top_student->score << "分)" << endl;
    
    // 📊 计算平均分
    int total_score = accumulate(students.begin(), students.end(), 0,
        [](int sum, const Student& s) {
            return sum + s.score;
        });
    
    double average = static_cast<double>(total_score) / students.size();
    cout << "📈 班级平均分：" << average << "分" << endl;
    
    // 🎯 找出优秀学生（分数 >= 90）
    int excellent_count = count_if(students.begin(), students.end(),
        [](const Student& s) {
            return s.score >= 90;
        });
    
    cout << "⭐ 优秀学生人数：" << excellent_count << "人" << endl;
    
    // 📝 按分数排序
    sort(students.begin(), students.end(),
         [](const Student& a, const Student& b) {
             return a.score > b.score;  // 降序排列
         });
    
    cout << "\n🏅 成绩排名：" << endl;
    for (size_t i = 0; i < students.size(); ++i) {
        cout << (i + 1) << ". " << students[i].name 
             << " - " << students[i].score << "分" << endl;
    }
    
    return 0;
}
```

---

## 📚 第16.7章 其他库

### 📖 **定义**
C++标准库除了STL容器和算法外，还提供了其他重要的工具库，包括更多容器类、初始化列表等现代C++特性，为程序开发提供更丰富的选择。

### 🔧 **基本语法**

#### 16.7.1 vector、valarray和array
```cpp
#include <vector>
#include <valarray>
#include <array>

// vector：动态数组，最常用
vector<double> v1{1.1, 2.2, 3.3, 4.4};
v1.push_back(5.5);  // 可以动态增长

// valarray：数值数组，支持数学运算
valarray<double> v2{1.0, 2.0, 3.0, 4.0};
valarray<double> v3{2.0, 3.0, 4.0, 5.0};
valarray<double> result = v2 + v3;  // 元素级运算
// result: {3.0, 5.0, 7.0, 9.0}

// array：固定大小数组（C++11）
array<int, 5> arr{1, 2, 3, 4, 5};
// arr.push_back(6);  // 编译错误！大小固定
cout << arr.size() << endl;  // 始终是5
```

#### 16.7.2 模板initializer_list（C++11）

-- 是 C++11 引入的一个模板类，用于表示初始化列表。它允许你用花括号 {} 来初始化对象，这在现代 C++ 中非常常见。
| 特性       | std::initializer_list | std::list         |
|------------|----------------------|-------------------|
| 用途       | 初始化和参数传递      | 数据存储和操作    |
| 数据所有权 | 不拥有数据            | 拥有数据          |
| 生命周期   | 临时存在              | 持久存在          |
| 内存管理   | 不管理                | 管理              |
| 操作能力   | 只读访问              | 完整操作          |
| 使用场景   | 初始化、函数参数      | 数据存储、动态操作|
```cpp
#include <initializer_list>
#include <vector>
#include <iostream>

// 函数接受初始化列表
void print_values(initializer_list<int> values) {
    for (const auto& value : values) {
        cout << value << " ";
    }
    cout << endl;
}

// 类使用初始化列表
class MyContainer {
private:
    vector<int> data_;
public:
    MyContainer(initializer_list<int> init) : data_(init) {}
    
    void print() const {
        for (int value : data_) {
            cout << value << " ";
        }
        cout << endl;
    }
};

int main() {
    // 使用初始化列表
    print_values({1, 2, 3, 4, 5});
    
    MyContainer container{10, 20, 30, 40};
    container.print();
    
    // vector也支持初始化列表
    vector<string> words{"hello", "world", "cpp"};
    
    return 0;
}
```

#### 16.7.3 使用initializer_list
```cpp
#include <algorithm>
#include <initializer_list>

// 模板函数使用initializer_list
template<typename T>
T find_max(initializer_list<T> values) {
    return *max_element(values.begin(), values.end());
}

template<typename T>
T calculate_sum(initializer_list<T> values) {
    T sum = T{};  // 零初始化
    for (const auto& value : values) {
        sum += value;
    }
    return sum;
}

int main() {
    // 直接传递初始化列表
    cout << "最大值：" << find_max({3, 7, 2, 9, 1}) << endl;
    cout << "和：" << calculate_sum({1.5, 2.5, 3.5, 4.5}) << endl;
    
    // 初始化列表可以用于任何接受它的地方
    auto max_val = find_max({100, 200, 50, 300, 150});
    
    return 0;
}
```

### 🎯 **作用**
1. **容器选择**：根据需求选择最适合的容器类型
2. **数值计算**：valarray提供高效的数学运算
3. **初始化便利**：initializer_list简化对象初始化
4. **性能优化**：array提供零开销的固定大小数组

### ⚖️ **优劣对比**

| 容器类型 | 优点 | 缺点 | 适用场景 |
|----------|------|------|----------|
| **vector** | 动态大小、通用性强 | 内存重分配开销 | 一般用途 |
| **array** | 零开销、栈分配 | 固定大小 | 编译时已知大小 |
| **valarray** | 数学运算优化 | 功能有限 | 数值计算 |
| **C数组** | 最小开销 | 不安全、功能少 | 底层编程 |

### 💡 **简单例子**
```cpp
#include <vector>
#include <array>
#include <valarray>
#include <initializer_list>
#include <iostream>
#include <algorithm>
using namespace std;

// 🧮 数学计算器类
class Calculator {
public:
    // 使用initializer_list让输入更方便
    static double average(initializer_list<double> values) {
        if (values.size() == 0) return 0.0;
        
        double sum = 0.0;
        for (double value : values) {
            sum += value;
        }
        return sum / values.size();
    }
    
    // 使用valarray进行向量运算
    static valarray<double> vector_add(const valarray<double>& a, 
                                       const valarray<double>& b) {
        return a + b;  // valarray的魔法：元素级运算
    }
};

int main() {
    cout << "=== 多样化容器的魔法实验室 ===" << endl;
    
    // 🎯 array：固定大小的魔法阵
    array<int, 5> magic_circle{1, 2, 3, 4, 5};
    cout << "魔法阵元素：";
    for (int element : magic_circle) {
        cout << element << " ";
    }
    cout << "\n魔法阵大小固定为：" << magic_circle.size() << endl;
    
    // 🧮 valarray：数学魔法
    valarray<double> force_a{10.0, 20.0, 30.0};
    valarray<double> force_b{5.0, 15.0, 25.0};
    
    cout << "\n⚡ 力量合成实验：" << endl;
    cout << "力量A："; 
    for (double f : force_a) cout << f << " ";
    cout << "\n力量B："; 
    for (double f : force_b) cout << f << " ";
    
    valarray<double> combined_force = Calculator::vector_add(force_a, force_b);
    cout << "\n合成力量：";
    for (double f : combined_force) cout << f << " ";
    cout << endl;
    
    // 📊 initializer_list：便捷计算
    cout << "\n📈 成绩分析：" << endl;
    double math_avg = Calculator::average({85, 92, 78, 96, 88});
    double english_avg = Calculator::average({90, 85, 92, 87, 93});
    
    cout << "数学平均分：" << math_avg << endl;
    cout << "英语平均分：" << english_avg << endl;
    
    // 🚀 vector：动态魔法容器
    vector<string> spell_components;
    cout << "\n🔮 调配魔法药水：" << endl;
    
    spell_components.push_back("🌿 薄荷叶");
    spell_components.push_back("⭐ 星辰粉末");
    spell_components.push_back("💧 月亮露水");
    
    cout << "药水成分(" << spell_components.size() << "种)：" << endl;
    for (const auto& component : spell_components) {
        cout << "- " << component << endl;
    }
    
    return 0;
}
```

---

## 🎯 **总结**

通过学习string类与标准模板库，我们掌握了：

1. **🔤 string类**：安全便捷的字符串处理工具
2. **🧠 智能指针**：自动内存管理的现代解决方案  
3. **📦 STL容器**：丰富的数据结构选择
4. **🚀 泛型编程**：代码复用的高级技巧
5. **🎰 函数对象**：灵活的行为定制机制
6. **🧮 STL算法**：高效的通用算法库
7. **📚 其他工具**：多样化的辅助库

这些工具构成了现代C++编程的核心，让我们能够写出更安全、更高效、更易维护的代码！ 🌟
