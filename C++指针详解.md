# C++指针详解 - 从基础到高级

## 目录
1. [指针基础概念](#指针基础概念)
2. [原始指针(Raw Pointer)](#原始指针raw-pointer)
3. [函数指针(Function Pointer)](#函数指针function-pointer)
4. [成员函数指针(Member Function Pointer)](#成员函数指针member-function-pointer)
5. [void指针(Void Pointer)](#void指针void-pointer)
6. [智能指针(Smart Pointer)](#智能指针smart-pointer)
7. [指针与数组](#指针与数组)
8. [指针与多态](#指针与多态)
9. [指针安全与最佳实践](#指针安全与最佳实践)

---

## 指针基础概念

### 什么是指针？
指针是存储内存地址的变量。它指向内存中的某个位置，通过这个地址可以访问或修改该位置的数据。

```cpp
int value = 42;        // 声明一个整型变量value，值为42，存储在内存的某个位置
int* ptr = &value;     // 声明一个整型指针ptr，&value表示取value变量的内存地址，ptr存储这个地址
```

### 指针的基本操作
```cpp
int x = 10;            // 声明整型变量x，值为10
int* p = &x;           // 声明整型指针p，&x表示取x的内存地址，p存储这个地址
int y = *p;            // 声明整型变量y，*p表示解引用操作，读取p指向的内存中的值（即x的值10）
*p = 20;               // 通过指针p修改其指向的内存中的值，将x的值从10改为20
```

### 指针的大小
```cpp
std::cout << "int* 大小: " << sizeof(int*) << " bytes" << std::endl;    // 输出int指针的大小
std::cout << "char* 大小: " << sizeof(char*) << " bytes" << std::endl;  // 输出char指针的大小
std::cout << "void* 大小: " << sizeof(void*) << " bytes" << std::endl;  // 输出void指针的大小
// 在64位系统上都是8字节，32位系统上都是4字节
// 指针的大小取决于系统架构，与指向的数据类型无关
```

---

## 原始指针(Raw Pointer)

### 1. 基本语法
```cpp
int* ptr1;             // 声明指针ptr1（未初始化，包含垃圾值，危险！）
int* ptr2 = nullptr;   // 声明指针ptr2并初始化为空指针（推荐做法）
int* ptr3 = &value;    // 声明指针ptr3并指向变量value的内存地址
int* ptr4 = new int;   // 声明指针ptr4并指向动态分配的内存（堆内存）
```

### 2. 指针的层次
```cpp
int value = 42;                    // 声明整型变量value，值为42
int* ptr1 = &value;                // 一级指针：ptr1指向value的内存地址
int** ptr2 = &ptr1;                // 二级指针：ptr2指向ptr1的内存地址（指向指针的指针）
int*** ptr3 = &ptr2;               // 三级指针：ptr3指向ptr2的内存地址

// 访问数据：通过不同层次的指针访问同一个数据
std::cout << "value: " << value << std::endl;      // 直接访问value的值：42
std::cout << "*ptr1: " << *ptr1 << std::endl;      // 通过一级指针访问：42
std::cout << "**ptr2: " << **ptr2 << std::endl;    // 通过二级指针访问：42
std::cout << "***ptr3: " << ***ptr3 << std::endl;  // 通过三级指针访问：42
```

### 3. 指针算术
```cpp
int arr[5] = {1, 2, 3, 4, 5};      // 声明整型数组arr，包含5个元素
int* ptr = arr;                    // 声明整型指针ptr，指向数组arr的第一个元素

// 指针算术操作：指针加减整数会按数据类型大小进行偏移
std::cout << "ptr: " << ptr << std::endl;           // 输出ptr的地址值
std::cout << "ptr + 1: " << ptr + 1 << std::endl;   // ptr地址 + sizeof(int) = ptr地址 + 4
std::cout << "ptr + 2: " << ptr + 2 << std::endl;   // ptr地址 + 2*sizeof(int) = ptr地址 + 8

// 等价操作：数组下标访问和指针算术访问是等价的
std::cout << "arr[2]: " << arr[2] << std::endl;     // 数组下标访问第3个元素：3
std::cout << "*(ptr + 2): " << *(ptr + 2) << std::endl; // 指针算术访问：3
std::cout << "ptr[2]: " << ptr[2] << std::endl;     // 指针下标访问：3
```

### 4. const指针
```cpp
int value = 42;                                    // 声明整型变量value，值为42
const int* ptr1 = &value;                          // 指向常量的指针：不能通过ptr1修改value的值
int* const ptr2 = &value;                          // 常量指针：ptr2不能指向其他变量
const int* const ptr3 = &value;                    // 指向常量的常量指针：既不能修改指向，也不能修改值

// ptr1 = &other;     // 可以修改ptr1的指向（指向其他变量）
// *ptr1 = 100;       // 错误！不能通过ptr1修改value的值

// ptr2 = &other;     // 错误！ptr2不能指向其他变量
*ptr2 = 100;         // 可以修改ptr2指向的value的值

// ptr3 = &other;     // 错误！ptr3不能指向其他变量
// *ptr3 = 100;       // 错误！不能通过ptr3修改value的值
```

---

## 函数指针(Function Pointer)

### 1. 基本语法
```cpp
// 函数声明：定义三个具有相同签名的函数
int add(int a, int b) { return a + b; }            // 加法函数
int multiply(int a, int b) { return a * b; }       // 乘法函数
int subtract(int a, int b) { return a - b; }       // 减法函数

// 函数指针类型定义：using关键字创建类型别名
using FunctionPtr = int(*)(int, int);              // 定义函数指针类型，指向接受两个int参数返回int的函数

// 函数指针变量：将函数地址赋值给函数指针
FunctionPtr ptr1 = add;                            // ptr1指向add函数的地址
FunctionPtr ptr2 = multiply;                       // ptr2指向multiply函数的地址
FunctionPtr ptr3 = subtract;                       // ptr3指向subtract函数的地址

// 调用函数指针：通过函数指针调用对应的函数
int result1 = ptr1(10, 5);   // 等价于 add(10, 5)，结果为15
int result2 = ptr2(10, 5);   // 等价于 multiply(10, 5)，结果为50
int result3 = ptr3(10, 5);   // 等价于 subtract(10, 5)，结果为5
```

### 2. 函数指针数组
```cpp
// 函数指针数组：将多个函数指针存储在数组中
FunctionPtr operations[] = {add, multiply, subtract};  // 创建函数指针数组

// 通过索引调用：使用循环遍历数组中的函数指针
for (int i = 0; i < 3; ++i) {
    std::cout << "Result: " << operations[i](10, 5) << std::endl;  // 依次调用add、multiply、subtract
}
```

### 3. 函数指针作为参数
```cpp
// 接受函数指针作为参数的函数：实现策略模式
void processNumbers(int a, int b, FunctionPtr operation) {
    int result = operation(a, b);                   // 调用传入的函数指针
    std::cout << "Result: " << result << std::endl; // 输出结果
}

// 使用：传入不同的函数指针实现不同的操作
processNumbers(10, 5, add);      // 输出: Result: 15
processNumbers(10, 5, multiply); // 输出: Result: 50
```

### 4. 回调函数示例
```cpp
class Button {
private:
    using ClickCallback = void(*)(const std::string&);  // 定义回调函数类型：接受string参数无返回值的函数指针
    ClickCallback callback_;                            // 成员变量：存储回调函数的指针
    std::string name_;                                  // 成员变量：按钮的名称
    
public:
    Button(const std::string& name) : name_(name), callback_(nullptr) {}  // 构造函数：初始化按钮名称，回调函数指针设为空
    
    void setClickCallback(ClickCallback callback) {
        callback_ = callback;                           // 设置回调函数：将传入的函数指针存储到callback_中
    }
    
    void click() {
        if (callback_) {                                // 检查回调函数是否已设置
            callback_(name_);                           // 调用回调函数，传入按钮名称作为参数
        }
    }
};

// 回调函数：定义按钮点击时要执行的具体操作
void onButtonClick(const std::string& buttonName) {
    std::cout << "Button clicked: " << buttonName << std::endl;  // 输出按钮点击信息
}

// 使用：创建按钮，设置回调，模拟点击
Button button("OK");                                   // 创建名为"OK"的按钮对象
button.setClickCallback(onButtonClick);               // 设置点击回调函数为onButtonClick
button.click();                                       // 模拟点击按钮，输出: Button clicked: OK
```

---

## 成员函数指针(Member Function Pointer)

### 1. 基本语法
```cpp
class Calculator {
public:
    int add(int a, int b) { return a + b; }          // 成员函数：加法
    int multiply(int a, int b) { return a * b; }     // 成员函数：乘法
    int subtract(int a, int b) { return a - b; }     // 成员函数：减法
};

// 成员函数指针类型：指向Calculator类成员函数的指针类型
using MemberFuncPtr = int(Calculator::*)(int, int);  // 指向Calculator类的成员函数，接受两个int参数返回int

// 成员函数指针变量：将成员函数地址赋值给函数指针
MemberFuncPtr ptr1 = &Calculator::add;               // ptr1指向Calculator::add成员函数
MemberFuncPtr ptr2 = &Calculator::multiply;          // ptr2指向Calculator::multiply成员函数
MemberFuncPtr ptr3 = &Calculator::subtract;          // ptr3指向Calculator::subtract成员函数

// 使用成员函数指针：需要对象实例和特殊的调用语法
Calculator calc;                                      // 创建Calculator对象实例
int result1 = (calc.*ptr1)(10, 5);                   // 通过对象和函数指针调用add：等价于calc.add(10, 5)
int result2 = (calc.*ptr2)(10, 5);                   // 通过对象和函数指针调用multiply：等价于calc.multiply(10, 5)
int result3 = (calc.*ptr3)(10, 5);                   // 通过对象和函数指针调用subtract：等价于calc.subtract(10, 5)
```

### 2. 成员函数指针数组
```cpp
// 成员函数指针数组：将多个成员函数指针存储在数组中
MemberFuncPtr operations[] = {&Calculator::add, &Calculator::multiply, &Calculator::subtract};  // 创建成员函数指针数组

Calculator calc;                                      // 创建Calculator对象实例
for (int i = 0; i < 3; ++i) {
    int result = (calc.*operations[i])(10, 5);       // 通过循环调用不同的成员函数
    std::cout << "Result: " << result << std::endl;  // 输出结果
}
```

### 3. 通过指针调用成员函数
```cpp
class Widget {
public:
    void show() { std::cout << "Widget shown" << std::endl; }    // 成员函数：显示widget
    void hide() { std::cout << "Widget hidden" << std::endl; }   // 成员函数：隐藏widget
};

using WidgetFuncPtr = void(Widget::*)();             // 定义Widget类成员函数指针类型

Widget widget;                                        // 创建Widget对象实例
WidgetFuncPtr showFunc = &Widget::show;              // 函数指针指向show成员函数
WidgetFuncPtr hideFunc = &Widget::hide;              // 函数指针指向hide成员函数

(widget.*showFunc)();                                 // 通过函数指针调用show：输出Widget shown
(widget.*hideFunc)();                                 // 通过函数指针调用hide：输出Widget hidden
```

---

## void指针(Void Pointer)

### 1. 基本概念
void指针是一种通用指针，可以指向任意类型的数据，但不能直接解引用。

```cpp
int intValue = 42;                                   // 声明整型变量
double doubleValue = 3.14;                           // 声明双精度浮点型变量
std::string stringValue = "Hello";                   // 声明字符串变量

void* voidPtr1 = &intValue;                          // void指针指向int变量的地址
void* voidPtr2 = &doubleValue;                       // void指针指向double变量的地址
void* voidPtr3 = &stringValue;                       // void指针指向string变量的地址

// 不能直接解引用void指针
// int x = *voidPtr1;  // 错误！编译器不知道void*指向什么类型

// 需要先转换为具体类型才能使用
int x = *static_cast<int*>(voidPtr1);                // 将void*转换为int*，然后解引用
double y = *static_cast<double*>(voidPtr2);          // 将void*转换为double*，然后解引用
std::string z = *static_cast<std::string*>(voidPtr3); // 将void*转换为string*，然后解引用
```

### 2. void指针的用途
```cpp
// 通用内存操作：封装malloc和free函数
void* allocateMemory(size_t size) {
    // void* 可以指向任意类型的内存，这里返回分配的原始内存地址
    return malloc(size);                             // 调用C标准库函数malloc分配内存
}

void freeMemory(void* ptr) {
    // 释放由malloc分配的内存，ptr可以是任意类型的指针
    free(ptr);                                       // 调用C标准库函数free释放内存
}

// 使用：通过void指针进行类型无关的内存操作
// allocateMemory返回void*，即"通用指针"，可以指向任何类型的内存
int* intPtr = static_cast<int*>(allocateMemory(sizeof(int))); // 分配int大小的内存，将void*转换为int*
*intPtr = 42;                                        // 通过int*指针操作分配到的内存，存储值42
freeMemory(intPtr);                                  // 释放内存，intPtr会被隐式转换为void*传递给free

// 说明：
// void* 本身不带类型信息，只是一个内存地址。你需要在使用时将其转换为具体类型的指针，
// 这样才能正确访问和操作内存中的数据。
```

### 3. 类型擦除示例
```cpp
class TypeEraser {
private:
    void* data_;                                     // 存储任意类型数据的void指针
    void (*destroy_)(void*);                         // 函数指针：用于销毁data_指向的数据
    void* (*clone_)(const void*);                    // 函数指针：用于克隆data_指向的数据
    
public:
    template<typename T>
    TypeEraser(const T& value) 
        : data_(new T(value))                        // 在堆上分配T类型的内存，存储value的副本
        , destroy_([](void* ptr) { delete static_cast<T*>(ptr); })  // lambda函数：删除T类型的数据
        , clone_([](const void* ptr) -> void* { 
            return new T(*static_cast<const T*>(ptr));  // lambda函数：克隆T类型的数据
        }) {}
    
    ~TypeEraser() {
        if (destroy_) destroy_(data_);               // 析构时调用destroy_函数释放内存
    }
    
    TypeEraser(const TypeEraser& other) 
        : data_(other.clone_(other.data_))           // 调用clone_函数复制数据
        , destroy_(other.destroy_)                   // 复制destroy_函数指针
        , clone_(other.clone_) {}                    // 复制clone_函数指针
    
    TypeEraser& operator=(const TypeEraser& other) {
        if (this != &other) {                        // 避免自赋值
            if (destroy_) destroy_(data_);           // 先释放当前数据
            data_ = other.clone_(other.data_);       // 复制新数据
            destroy_ = other.destroy_;               // 复制destroy_函数指针
            clone_ = other.clone_;                   // 复制clone_函数指针
        }
        return *this;                                // 返回当前对象的引用
    }
};

// 使用：TypeEraser可以存储任意类型的数据
TypeEraser e1 = std::string("Hello");               // 存储string类型
TypeEraser e2 = 42;                                 // 存储int类型
TypeEraser e3 = 3.14;                               // 存储double类型
```

---

## 智能指针(Smart Pointer)

### 1. unique_ptr - 独占所有权
```cpp
#include <memory>                                    // 包含智能指针头文件

// 创建unique_ptr：使用make_unique函数创建智能指针
std::unique_ptr<int> ptr1 = std::make_unique<int>(42);           // 创建指向int的unique_ptr，值为42
std::unique_ptr<std::string> ptr2 = std::make_unique<std::string>("Hello"); // 创建指向string的unique_ptr

// 自动管理内存：离开作用域时自动释放内存
{
    auto ptr = std::make_unique<MyClass>();         // 创建MyClass对象的unique_ptr
    ptr->doSomething();                             // 调用对象的方法
    // 离开作用域时自动删除，无需手动释放
}

// 转移所有权：unique_ptr不能复制，只能移动
std::unique_ptr<int> ptr3 = std::move(ptr1);        // 将ptr1的所有权转移给ptr3，ptr1变为nullptr

// 检查是否为空：unique_ptr可以转换为bool类型
if (ptr3) {                                         // 检查ptr3是否为空
    std::cout << "Value: " << *ptr3 << std::endl;   // 输出ptr3指向的值
}

// 释放资源：手动释放内存
ptr3.reset();                                       // 手动释放ptr3指向的内存，ptr3变为nullptr
```

### 2. unique_ptr自定义删除器
```cpp
// 自定义删除器：用于管理非new分配的资源
auto fileDeleter = [](FILE* file) {                 // lambda函数作为删除器
    if (file) {                                     // 检查文件指针是否有效
        fclose(file);                               // 关闭文件
        std::cout << "File closed" << std::endl;    // 输出关闭信息
    }
};

std::unique_ptr<FILE, decltype(fileDeleter)> file(  // 创建unique_ptr，使用自定义删除器
    fopen("test.txt", "r"),                         // 打开文件
    fileDeleter                                     // 指定删除器
);

// 数组删除器：用于管理数组内存
struct ArrayDeleter {                               // 结构体作为删除器
    void operator()(int* ptr) {                     // 重载operator()，接受int*参数
        delete[] ptr;                               // 使用delete[]释放数组内存
        std::cout << "Array deleted" << std::endl;  // 输出删除信息
    }
};

std::unique_ptr<int, ArrayDeleter> array(           // 创建unique_ptr，使用ArrayDeleter
    new int[10],                                    // 分配int数组
    ArrayDeleter{}                                  // 创建删除器对象
);
```

### 3. shared_ptr - 共享所有权
```cpp
// 创建shared_ptr：使用make_shared函数创建智能指针
std::shared_ptr<std::string> ptr1 = std::make_shared<std::string>("Hello"); // 创建shared_ptr
std::shared_ptr<std::string> ptr2 = ptr1;          // 复制shared_ptr，引用计数+1

// 检查引用计数：查看有多少个shared_ptr指向同一个对象
std::cout << "Reference count: " << ptr1.use_count() << std::endl;  // 输出引用计数：2

// 弱引用避免循环引用：weak_ptr不增加引用计数
std::weak_ptr<std::string> weakPtr = ptr1;         // 创建weak_ptr，不增加引用计数
std::cout << "Weak reference count: " << weakPtr.use_count() << std::endl;  // 输出引用计数：2

// 检查weak_ptr是否有效：尝试将weak_ptr转换为shared_ptr
if (auto sharedPtr = weakPtr.lock()) {             // 如果对象仍然存在，lock()返回shared_ptr
    std::cout << "Weak pointer is valid: " << *sharedPtr << std::endl;  // 输出对象值
}
```

### 4. 循环引用问题与解决
```cpp
// 循环引用问题：两个shared_ptr互相指向对方，导致内存泄漏
class Node {
public:
    std::shared_ptr<Node> next;                     // 指向下一个节点的shared_ptr
    std::shared_ptr<Node> prev;                     // 指向前一个节点的shared_ptr
    
    ~Node() {
        std::cout << "Node destroyed" << std::endl; // 析构时输出信息
    }
};

// 使用weak_ptr解决循环引用：weak_ptr不增加引用计数
class SafeNode {
public:
    std::shared_ptr<SafeNode> next;                 // 指向下一个节点的shared_ptr
    std::weak_ptr<SafeNode> prev;                   // 指向前一个节点的weak_ptr（不增加引用计数）
    
    ~SafeNode() {
        std::cout << "SafeNode destroyed" << std::endl; // 析构时输出信息
    }
};

// 使用示例：创建两个节点并建立双向链接
auto node1 = std::make_shared<SafeNode>();         // 创建第一个节点
auto node2 = std::make_shared<SafeNode>();         // 创建第二个节点

node1->next = node2;                               // node1指向node2
node2->prev = node1;                               // node2的prev指向node1（weak_ptr，不增加引用计数）

// 当node1和node2离开作用域时，都会被正确删除（没有循环引用）
```

### 5. enable_shared_from_this
```cpp
class Widget : public std::enable_shared_from_this<Widget> {  // 继承enable_shared_from_this
public:
    std::shared_ptr<Widget> getShared() {
        return shared_from_this();                  // 安全地获取指向自身的shared_ptr
    }
    
    void doSomething() {
        // 在成员函数中获取自身的shared_ptr
        auto self = shared_from_this();             // 获取指向自身的shared_ptr
        // 使用self...
    }
};

// 使用示例：在对象内部获取指向自身的shared_ptr
auto widget = std::make_shared<Widget>();          // 创建Widget的shared_ptr
auto shared = widget->getShared();                 // 安全地获取指向同一个对象的shared_ptr
```

---

## 指针与数组

### 1. 数组名是指针
```cpp
int arr[5] = {1, 2, 3, 4, 5};                      // 声明整型数组，包含5个元素
int* ptr = arr;                                     // 数组名arr是指向第一个元素的指针

// 等价操作：数组下标访问和指针算术访问是等价的
std::cout << arr[2] << std::endl;                  // 数组下标访问第3个元素：3
std::cout << *(arr + 2) << std::endl;              // 指针算术访问：3
std::cout << ptr[2] << std::endl;                  // 指针下标访问：3
std::cout << *(ptr + 2) << std::endl;              // 指针算术访问：3
```

### 2. 指针遍历数组
```cpp
int arr[5] = {1, 2, 3, 4, 5};                      // 声明整型数组

// 方法1：使用指针算术遍历数组
for (int* p = arr; p != arr + 5; ++p) {            // p从arr开始，到arr+5结束
    std::cout << *p << " ";                         // 输出每个元素
}

// 方法2：使用范围for循环（C++11）
for (int value : arr) {                             // 直接遍历数组元素
    std::cout << value << " ";                      // 输出每个元素
}

// 方法3：使用迭代器
for (auto it = std::begin(arr); it != std::end(arr); ++it) {  // 使用标准库迭代器
    std::cout << *it << " ";                        // 输出每个元素
}
```

### 3. 多维数组与指针
**访问二位数组1**
1. matrixPtr 指向第1行（地址0x1000）
2. *matrixPtr 解引用，得到第1行数组 {1, 2, 3, 4}
3. (*matrixPtr)[1] 访问第1行数组的第2个元素（索引1）
4. 结果是 2

**访问二位数组2**
1. matrixPtr + 1 移动到第2行（地址0x1010）
2. *(matrixPtr + 1) 解引用，得到第2行数组 {5, 6, 7, 8}
3. (*(matrixPtr + 1))[2] 访问第2行数组的第3个元素（索引2）
4. 结果是 7

```cpp
int (*matrixPtr)[4] = matrix;

// 访问第1行第2个元素（值为2）
int value1 = (*matrixPtr)[1];     // 先解引用得到第1行数组，再访问第2个元素

// 访问第2行第3个元素（值为7）
int value2 = (*(matrixPtr + 1))[2];  // 先移动到第2行，再访问第3个元素
```

**推荐使用 (*(matrixPtr + 1))[2]，因为：**
- ✅ 可读性更好 - 明确表示访问数组元素
- ✅ 理解更容易 - 不需要深入理解指针算术
- ✅ 代码更清晰 - 括号嵌套较少
- ✅ 维护性更强 - 修改时不容易出错

**避免使用 *(*(matrixPtr + 1) + 2)，因为：**
- ❌ 可读性差 - 需要理解指针算术
- ❌ 容易出错 - 括号嵌套深，容易遗漏
- ❌ 维护困难 - 修改时容易引入bug


```cpp
int matrix[3][4] = {                                // 声明3x4的二维数组
    {1, 2, 3, 4},                                   // 第1行
    {5, 6, 7, 8},                                   // 第2行
    {9, 10, 11, 12}                                 // 第3行
};

// 指向一行的指针：matrix[0]是第1行的数组名
int* row = matrix[0];                               // row指向第1行（一维数组）

// 指向整个矩阵的指针：指向包含4个int的数组的指针
int (*matrixPtr)[4] = matrix;                       // matrixPtr指向整个二维数组

// 访问元素：三种方式访问matrix[1][2]
std::cout << matrix[1][2] << std::endl;            // 数组下标访问：7
std::cout << matrixPtr[1][2] << std::endl;         // 指针下标访问：7
std::cout << *(*(matrixPtr + 1) + 2) << std::endl; // 指针算术访问：7
```

---

## 指针与多态

### 1. 基类指针指向派生类对象
```cpp
class Shape {                                       // 基类：形状
public:
    virtual ~Shape() = default;                     // 虚析构函数，确保正确析构派生类
    virtual double area() const = 0;                // 纯虚函数：计算面积
    virtual void draw() const = 0;                  // 纯虚函数：绘制形状
};

class Circle : public Shape {                       // 派生类：圆形
private:
    double radius_;                                 // 成员变量：半径
    
public:
    Circle(double radius) : radius_(radius) {}      // 构造函数：初始化半径
    
    double area() const override {                  // 重写基类的area函数
        return 3.14159 * radius_ * radius_;         // 计算圆形面积
    }
    
    void draw() const override {                    // 重写基类的draw函数
        std::cout << "Drawing circle with radius " << radius_ << std::endl;  // 输出绘制信息
    }
};

class Rectangle : public Shape {                    // 派生类：矩形
private:
    double width_, height_;                         // 成员变量：宽度和高度
    
public:
    Rectangle(double width, double height) 
        : width_(width), height_(height) {}         // 构造函数：初始化宽度和高度
    
    double area() const override {                  // 重写基类的area函数
        return width_ * height_;                    // 计算矩形面积
    }
    
    void draw() const override {                    // 重写基类的draw函数
        std::cout << "Drawing rectangle " << width_ << "x" << height_ << std::endl;  // 输出绘制信息
    }
};

// 使用多态指针：基类指针指向派生类对象
Shape* shapes[] = {new Circle(5.0), new Rectangle(4.0, 6.0)};  // 创建基类指针数组，指向派生类对象

for (Shape* shape : shapes) {                       // 遍历形状数组
    shape->draw();                                  // 调用虚函数，根据实际对象类型执行相应函数
    std::cout << "Area: " << shape->area() << std::endl;  // 调用虚函数计算面积
    delete shape;                                   // 手动释放内存
}
```

### 2. 智能指针与多态
```cpp
// 使用智能指针进行多态：自动管理内存
std::vector<std::unique_ptr<Shape>> shapes;        // 创建智能指针向量
shapes.push_back(std::make_unique<Circle>(5.0));   // 添加圆形对象
shapes.push_back(std::make_unique<Rectangle>(4.0, 6.0)); // 添加矩形对象

for (const auto& shape : shapes) {                  // 遍历智能指针向量
    shape->draw();                                  // 调用虚函数绘制
    std::cout << "Area: " << shape->area() << std::endl;  // 调用虚函数计算面积
}
// 自动管理内存，无需手动删除
```

### 3. 类型转换
```cpp
Circle circle(5.0);                                 // 创建Circle对象
Shape* shapePtr = &circle;                         // 基类指针指向派生类对象

// 向下转换（危险！）：static_cast不进行运行时检查
Circle* circlePtr = static_cast<Circle*>(shapePtr); // 将基类指针转换为派生类指针

// 安全的向下转换：dynamic_cast进行运行时类型检查
if (Circle* safeCirclePtr = dynamic_cast<Circle*>(shapePtr)) {  // 尝试转换为Circle*
    // 转换成功
    std::cout << "It's a circle!" << std::endl;     // 输出确认信息
} else {
    // 转换失败
    std::cout << "It's not a circle!" << std::endl; // 输出失败信息
}
```

---

## 指针安全与最佳实践

### 1. 空指针检查
```cpp
// 现代C++空指针：使用nullptr关键字
int* ptr1 = nullptr;                               // C++11推荐的空指针初始化
int* ptr2 = NULL;                                  // 传统方式，不推荐

// 安全的指针使用：检查指针是否为空
void processData(int* data) {
    if (data == nullptr) {                         // 检查指针是否为空
        throw std::invalid_argument("Data pointer is null");  // 抛出异常
    }
    // 处理数据
}

// 使用引用避免空指针：引用不能为空
void processDataSafe(const int& data) {
    // 不需要检查，引用不能为空
}
```

### 2. RAII原则
```cpp
class ResourceManager {                             // 资源管理类：实现RAII原则
private:
    int* resource_;                                // 成员变量：指向动态分配的资源
    
public:
    ResourceManager() : resource_(new int(0)) {}   // 构造函数：分配资源
    
    // 析构函数：自动释放资源
    ~ResourceManager() {
        delete resource_;                           // 释放动态分配的内存
    }
    
    // 拷贝构造函数：深拷贝
    ResourceManager(const ResourceManager& other) 
        : resource_(new int(*other.resource_)) {}   // 分配新内存并复制值
    
    // 拷贝赋值运算符：深拷贝赋值
    ResourceManager& operator=(const ResourceManager& other) {
        if (this != &other) {                      // 避免自赋值
            *resource_ = *other.resource_;          // 复制值
        }
        return *this;                              // 返回当前对象引用
    }
    
    // 移动构造函数：转移资源所有权
    ResourceManager(ResourceManager&& other) noexcept 
        : resource_(other.resource_) {              // 转移资源指针
        other.resource_ = nullptr;                  // 将原对象的指针设为空
    }
    
    // 移动赋值运算符：转移资源所有权
    ResourceManager& operator=(ResourceManager&& other) noexcept {
        if (this != &other) {                      // 避免自赋值
            delete resource_;                       // 释放当前资源
            resource_ = other.resource_;            // 转移资源指针
            other.resource_ = nullptr;              // 将原对象的指针设为空
        }
        return *this;                              // 返回当前对象引用
    }
};
```

### 3. 指针别名
```cpp
// 使用using创建类型别名：提高代码可读性
using UserId = uint64_t;                           // 用户ID类型别名
using UserPtr = User*;                             // 用户指针类型别名
using UserArray = User[10];                        // 用户数组类型别名

// 更安全的指针类型：智能指针类型别名
template<typename T>
using UniquePtr = std::unique_ptr<T>;              // unique_ptr类型别名

template<typename T>
using SharedPtr = std::shared_ptr<T>;              // shared_ptr类型别名

// 使用示例：使用类型别名创建智能指针
UniquePtr<User> user = std::make_unique<User>();   // 创建unique_ptr
SharedPtr<User> sharedUser = std::make_shared<User>(); // 创建shared_ptr
```

### 4. 常见错误与避免
```cpp
// 错误1：未初始化的指针
int* ptr;                                          // 危险！包含垃圾值
int* safePtr = nullptr;                            // 安全：初始化为空指针

// 错误2：悬空指针
int* ptr = new int(42);                            // 分配内存
delete ptr;                                        // 释放内存
// *ptr = 100;                                     // 危险！访问已释放的内存
ptr = nullptr;                                     // 安全做法：将指针设为空

// 错误3：内存泄漏
void leakyFunction() {
    int* ptr = new int(42);                        // 分配内存
    // 忘记delete，导致内存泄漏
}

// 正确做法：使用智能指针
void safeFunction() {
    auto ptr = std::make_unique<int>(42);          // 使用智能指针
    // 自动管理内存
}

// 错误4：数组与指针混淆
int* ptr = new int[5];                             // 分配数组
delete ptr;                                        // 错误！应该用delete[]
delete[] ptr;                                      // 正确：使用delete[]释放数组

// 正确做法：使用智能指针
auto arrayPtr = std::make_unique<int[]>(5);        // 使用智能指针管理数组
// 自动使用正确的删除器
```

---

## 总结

本文档详细介绍了C++中各种指针类型的使用方法、内部机制和最佳实践：

### 指针类型总结：
1. **原始指针**：最基础的指针类型，需要手动管理内存
2. **函数指针**：指向函数的指针，实现回调机制
3. **成员函数指针**：指向类成员函数的指针
4. **void指针**：通用指针，需要类型转换
5. **智能指针**：自动管理内存的现代指针类型

### 关键要点：
- 理解指针的本质是内存地址
- 掌握各种指针的语法和用法
- 注意指针安全和内存管理
- 优先使用智能指针而非原始指针
- 遵循RAII原则和现代C++最佳实践

掌握这些指针知识将大大提高C++编程能力和代码质量。 