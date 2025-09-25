# C++枚举与指针高级用法详解

## 目录
1. [枚举(Enum)高级用法](#枚举enum高级用法)
2. [指针(Pointer)高级用法](#指针pointer高级用法)
3. [智能指针(Smart Pointer)](#智能指针smart-pointer)

---

## 枚举(Enum)高级用法

### 1. 传统枚举 vs 强类型枚举

#### 传统枚举 (C++98)
```cpp
// 传统枚举 - 隐式转换为整数
enum Color {
    RED,    // 0
    GREEN,  // 1
    BLUE    // 2
};
```
**作用**：用于定义一组相关的常量，便于代码可读性和维护性。传统枚举可以隐式转换为整数，类型不安全。

#### 强类型枚举 (C++11+)
```cpp
// 强类型枚举 - 类型安全
enum class Color : uint8_t {
    RED = 0,
    GREEN = 1,
    BLUE = 2
};
```
**作用**：提供类型安全，不能隐式转换为整数，防止类型混淆。可指定底层类型，节省内存。

### 2. 枚举的高级特性

#### 2.1 指定底层类型
```cpp
// 指定底层类型为不同大小
enum class SmallEnum : uint8_t { A, B, C };      // 1字节
enum class MediumEnum : uint16_t { A, B, C };    // 2字节
enum class LargeEnum : uint32_t { A, B, C };     // 4字节
```
**作用**：通过指定底层类型，可以控制枚举变量的内存占用，适合嵌入式等对内存敏感的场景。

#### 2.2 枚举作为位标志
```cpp
enum class FilePermission : uint8_t {
    READ    = 1 << 0,  // 0001
    WRITE   = 1 << 1,  // 0010
    EXECUTE = 1 << 2   // 0100
};

inline FilePermission operator|(FilePermission a, FilePermission b) {
    return static_cast<FilePermission>(
        static_cast<uint8_t>(a) | static_cast<uint8_t>(b)
    );
}
```
**作用**：可用于权限、状态等需要组合多个选项的场景，通过位运算高效管理多个布尔值。

#### 2.3 枚举类模板
```cpp
template<typename T>
enum class TypedEnum : T {
    VALUE1 = 0,
    VALUE2 = 1
};
```
**作用**：通过模板参数灵活指定底层类型，适用于需要不同存储大小的枚举类型。

### 3. 枚举的现代用法

#### 3.1 枚举作为状态机
```cpp
enum class ConnectionState {
    DISCONNECTED,
    CONNECTING,
    CONNECTED,
    DISCONNECTING
};
```
**作用**：用枚举清晰表达对象的有限状态，常用于状态机、流程控制。

#### 3.2 枚举与字符串转换
```cpp
enum class ErrorCode {
    SUCCESS = 0,
    INVALID_INPUT,
    NETWORK_ERROR,
    TIMEOUT,
    UNKNOWN_ERROR
};

inline const char* toString(ErrorCode code) {
    switch (code) {
        case ErrorCode::SUCCESS: return "SUCCESS";
        case ErrorCode::INVALID_INPUT: return "INVALID_INPUT";
        case ErrorCode::NETWORK_ERROR: return "NETWORK_ERROR";
        case ErrorCode::TIMEOUT: return "TIMEOUT";
        case ErrorCode::UNKNOWN_ERROR: return "UNKNOWN_ERROR";
        default: return "UNKNOWN";
    }
}
```
**作用**：便于调试和日志输出，将枚举值与字符串互相转换。

---

## 指针(Pointer)高级用法

### 1. 指针的基础概念与内存模型

#### 1.1 指针的本质
```cpp
int value = 42;
int* ptr = &value;  // ptr存储value的地址
```
**作用**：指针用于间接访问和操作变量，支持动态内存管理和高效数据结构实现。

#### 1.2 指针与数组的关系
```cpp
int arr[5] = {1, 2, 3, 4, 5};
int* ptr = arr;  // 数组名是指向第一个元素的指针
```
**作用**：指针和数组密切相关，指针可遍历数组，支持灵活的数据访问和算法实现。

### 2. 函数指针

#### 2.1 基本函数指针
```cpp
using FunctionPtr = int(*)(int, int);
int add(int a, int b) { return a + b; }
FunctionPtr f = add;
```
**作用**：函数指针可实现回调、策略模式、函数表等灵活的程序结构。

#### 2.2 函数指针作为回调
```cpp
class EventHandler {
public:
    using CallbackFunc = void(*)(const std::string&);
    void setCallback(CallbackFunc callback) { callback_ = callback; }
private:
    CallbackFunc callback_;
};
```
**作用**：实现事件驱动、回调机制，提升代码解耦性。

#### 2.3 成员函数指针
```cpp
class Calculator {
public:
    int add(int a, int b) { return a + b; }
};
using MemberFuncPtr = int(Calculator::*)(int, int);
MemberFuncPtr func = &Calculator::add;
```
**作用**：支持面向对象的回调和多态，常用于类成员函数的动态调用。

### 3. 高级指针技巧

#### 3.1 void指针与类型擦除
```cpp
void* ptr = nullptr;
```
**作用**：void指针可指向任意类型，实现通用数据结构和类型擦除，但需手动类型转换，易出错。

#### 3.2 指针别名与类型安全
```cpp
using IntPtr = int*;
```
**作用**：通过类型别名提升代码可读性和安全性，便于维护。

#### 3.3 指针与多态
```cpp
class Shape { public: virtual double area() const = 0; };
Shape* s = new Circle(5.0);
```
**作用**：指针支持多态，允许通过基类指针操作派生类对象，实现运行时多态。

### 4. 指针安全与最佳实践

#### 4.1 空指针检查
```cpp
int* ptr = nullptr;
if (ptr == nullptr) { /* 处理空指针 */ }
```
**作用**：防止野指针和空指针解引用，提升程序健壮性。

#### 4.2 指针生命周期管理
```cpp
class ResourceManager {
    int* resource_;
public:
    ResourceManager() : resource_(new int(0)) {}
    ~ResourceManager() { delete resource_; }
};
```
**作用**：手动管理资源，需注意内存泄漏和重复释放。

---

## 智能指针(Smart Pointer)

### 1. unique_ptr - 独占所有权

#### 1.1 基本用法
```cpp
#include <memory>
std::unique_ptr<int> ptr = std::make_unique<int>(42);
```
**作用**：自动管理内存，防止泄漏，独占所有权，适合资源独享场景。

#### 1.2 自定义删除器
```cpp
auto deleter = [](FILE* file) { if (file) fclose(file); };
std::unique_ptr<FILE, decltype(deleter)> file(fopen("test.txt", "r"), deleter);
```
**作用**：可自定义资源释放方式，适合管理非new分配的资源。

### 2. shared_ptr - 共享所有权

#### 2.1 基本用法
```cpp
std::shared_ptr<int> p1 = std::make_shared<int>(10);
std::shared_ptr<int> p2 = p1;
```
**作用**：多个指针共享同一资源，自动引用计数，适合资源共享场景。

#### 2.2 循环引用问题与weak_ptr
```cpp
std::weak_ptr<int> wp = p1;
```
**作用**：weak_ptr不增加引用计数，避免shared_ptr循环引用导致的内存泄漏。

### 3. enable_shared_from_this
```cpp
class Widget : public std::enable_shared_from_this<Widget> {
public:
    std::shared_ptr<Widget> getShared() { return shared_from_this(); }
};
```
**作用**：在类内部安全获取自身的shared_ptr，防止悬空指针。

---

## 总结

本文档详细介绍了C++中枚举和指针的高级用法，并对每种写法的作用进行了说明。掌握这些基础语法和用法，有助于编写高效、安全、现代化的C++代码。 