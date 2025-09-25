# C++结构体与共用体详细教程

## 目录
1. [结构体(struct)基础](#结构体struct基础)
2. [共用体(union)基础](#共用体union基础)
3. [内存布局与对齐](#内存布局与对齐)
4. [高级特性与C++扩展](#高级特性与c扩展)
5. [最佳实践](#最佳实践)
6. [常见陷阱与调试技巧](#常见陷阱与调试技巧)
7. [实战应用示例](#实战应用示例)

---

## 结构体(struct)基础

### 什么是结构体？

结构体是C++中一种自定义的数据类型，允许将不同类型的数据组合在一起。在C++中，`struct`和`class`几乎相同，唯一区别是默认访问权限：
- `struct`：默认为`public`
- `class`：默认为`private`

### 基本语法

```cpp
// 定义结构体
struct Point {
    int x;
    int y;
};

// 初始化方式
Point p1;              // 默认初始化
Point p2 = {10, 20};   // 聚合初始化
Point p3{30, 40};      // 列表初始化 (C++11)
Point p4(50, 60);      // 构造函数调用（如果有构造函数）
```

### 结构体成员访问

```cpp
#include <iostream>
using namespace std;

struct Student {
    string name;
    int age;
    double gpa;
    
    // 成员函数
    void display() const {
        cout << "Name: " << name << ", Age: " << age << ", GPA: " << gpa << endl;
    }
};

int main() {
    Student s1{"Alice", 20, 3.8};
    
    // 直接访问成员
    cout << s1.name << endl;
    s1.age = 21;
    
    // 指针访问
    Student* ptr = &s1;
    cout << ptr->name << endl;
    ptr->gpa = 3.9;
    
    s1.display();
    return 0;
}
```

### 嵌套结构体

```cpp
struct Address {
    string street;
    string city;
    string zipCode;
};

struct Person {
    string name;
    int age;
    Address address;  // 嵌套结构体
    
    void printInfo() const {
        cout << "Name: " << name << "\n"
             << "Age: " << age << "\n"
             << "Address: " << address.street << ", " 
             << address.city << " " << address.zipCode << endl;
    }
};

// 使用示例
Person person = {
    "John Doe",
    25,
    {"123 Main St", "New York", "10001"}
};
```

---

## 共用体(union)基础

### 什么是共用体？

共用体是一种特殊的数据类型，其所有成员共享同一块内存空间。同一时间只能存储其中一个成员的值。

### 基本语法

```cpp
union Value {
    int i;
    float f;
    double d;
    char c[8];
};

int main() {
    Value val;
    
    val.i = 42;
    cout << "Integer: " << val.i << endl;  // 输出: 42
    
    val.f = 3.14f;
    cout << "Float: " << val.f << endl;    // 输出: 3.14
    cout << "Integer: " << val.i << endl;  // 输出: 垃圾值！
    
    return 0;
}
```

### 联合体的内存大小

```cpp
#include <iostream>
using namespace std;

union TestUnion {
    char c;      // 1 byte
    int i;       // 4 bytes
    double d;    // 8 bytes
    char arr[16]; // 16 bytes
};

int main() {
    cout << "Union size: " << sizeof(TestUnion) << " bytes" << endl;
    // 输出: Union size: 16 bytes (取最大成员的大小)
    
    TestUnion u;
    cout << "Address of c: " << (void*)&u.c << endl;
    cout << "Address of i: " << (void*)&u.i << endl;
    cout << "Address of d: " << (void*)&u.d << endl;
    cout << "Address of arr: " << (void*)&u.arr << endl;
    // 所有地址都相同！
    
    return 0;
}
```

### 带标签的联合体（Tagged Union）

```cpp
#include <iostream>
#include <string>
using namespace std;

enum DataType {
    TYPE_INT,
    TYPE_FLOAT,
    TYPE_STRING
};

struct TaggedValue {
    DataType type;
    union {
        int intVal;
        float floatVal;
        string* stringVal;  // 注意：需要指针，因为string有构造函数
    };
    
    // 构造函数
    TaggedValue(int val) : type(TYPE_INT), intVal(val) {}
    TaggedValue(float val) : type(TYPE_FLOAT), floatVal(val) {}
    TaggedValue(const string& val) : type(TYPE_STRING) {
        stringVal = new string(val);
    }
    
    // 析构函数
    ~TaggedValue() {
        if (type == TYPE_STRING) {
            delete stringVal;
        }
    }
    
    void print() const {
        switch (type) {
            case TYPE_INT:
                cout << "Integer: " << intVal << endl;
                break;
            case TYPE_FLOAT:
                cout << "Float: " << floatVal << endl;
                break;
            case TYPE_STRING:
                cout << "String: " << *stringVal << endl;
                break;
        }
    }
};
```

## 高级特性与C++扩展

### 构造函数和析构函数

```cpp
#include <iostream>
#include <string>
using namespace std;

struct Rectangle {
    double width, height;
    
    // 默认构造函数
    Rectangle() : width(0), height(0) {
        cout << "Default constructor called" << endl;
    }
    
    // 参数化构造函数
    Rectangle(double w, double h) : width(w), height(h) {
        cout << "Parameterized constructor called" << endl;
    }
    
    // 拷贝构造函数
    Rectangle(const Rectangle& other) : width(other.width), height(other.height) {
        cout << "Copy constructor called" << endl;
    }
    
    // 移动构造函数 (C++11)
    Rectangle(Rectangle&& other) noexcept : width(other.width), height(other.height) {
        other.width = other.height = 0;
        cout << "Move constructor called" << endl;
    }
    
    // 析构函数
    ~Rectangle() {
        cout << "Destructor called for Rectangle(" << width << ", " << height << ")" << endl;
    }
    
    // 成员函数
    double area() const { return width * height; }
    double perimeter() const { return 2 * (width + height); }
    
    // 操作符重载
    Rectangle operator+(const Rectangle& other) const {
        return Rectangle(width + other.width, height + other.height);
    }
    
    bool operator==(const Rectangle& other) const {
        return width == other.width && height == other.height;
    }
};
```

### 静态成员

```cpp
struct Counter {
    static int count;  // 静态成员变量
    int id;
    
    Counter() : id(++count) {
        cout << "Creating object " << id << endl;
    }
    
    static int getCount() {  // 静态成员函数
        return count;
    }
    
    static void resetCount() {
        count = 0;
    }
};

// 静态成员定义
int Counter::count = 0;

int main() {
    Counter c1, c2, c3;
    cout << "Total objects: " << Counter::getCount() << endl;  // 输出: 3
    return 0;
}
```

### 模板结构体

```cpp
template<typename T>
struct Point3D {
    T x, y, z;
    
    Point3D(T x = T{}, T y = T{}, T z = T{}) : x(x), y(y), z(z) {}
    
    T distance() const {
        return sqrt(x*x + y*y + z*z);
    }
    
    Point3D<T> operator+(const Point3D<T>& other) const {
        return Point3D<T>(x + other.x, y + other.y, z + other.z);
    }
    
    template<typename U>
    operator Point3D<U>() const {  // 类型转换操作符
        return Point3D<U>(static_cast<U>(x), static_cast<U>(y), static_cast<U>(z));
    }
};

// 特化版本
template<>
struct Point3D<string> {
    string x, y, z;
    Point3D(const string& x, const string& y, const string& z) : x(x), y(y), z(z) {}
    string toString() const {
        return "(" + x + ", " + y + ", " + z + ")";
    }
};

int main() {
    Point3D<int> pi(1, 2, 3);
    Point3D<double> pd(1.5, 2.5, 3.5);
    Point3D<string> ps("a", "b", "c");
    
    Point3D<double> converted = pi;  // 隐式转换
    cout << ps.toString() << endl;
    
    return 0;
}
```

---

## 最佳实践

### 1. 初始化方式选择

```cpp
// ✅ 推荐：使用大括号初始化
struct Config {
    string name;
    int port;
    bool enabled;
};

Config config{"Server", 8080, true};  // 清晰、类型安全

// ✅ 推荐：使用默认成员初始化 (C++11)
struct Settings {
    string host = "localhost";
    int timeout = 30;
    bool debug = false;
};
```

### 2. 使用const和引用

```cpp
struct Data {
    vector<int> values;
    
    // ✅ 返回const引用避免拷贝
    const vector<int>& getValues() const { return values; }
    
    // ✅ 参数使用const引用
    void addValues(const vector<int>& newValues) {
        values.insert(values.end(), newValues.begin(), newValues.end());
    }
    
    // ✅ 成员函数标记const
    size_t size() const { return values.size(); }
};
```

### 3. RAII原则

```cpp
struct FileHandler {
    FILE* file;
    
    FileHandler(const string& filename, const string& mode) {
        file = fopen(filename.c_str(), mode.c_str());
        if (!file) {
            throw runtime_error("Cannot open file: " + filename);
        }
    }
    
    ~FileHandler() {
        if (file) {
            fclose(file);
            file = nullptr;
        }
    }
    
    // 禁止拷贝，允许移动
    FileHandler(const FileHandler&) = delete;
    FileHandler& operator=(const FileHandler&) = delete;
    
    FileHandler(FileHandler&& other) noexcept : file(other.file) {
        other.file = nullptr;
    }
    
    FileHandler& operator=(FileHandler&& other) noexcept {
        if (this != &other) {
            if (file) fclose(file);
            file = other.file;
            other.file = nullptr;
        }
        return *this;
    }
};
```

### 4. 安全的联合体使用

```cpp
#include <variant>  // C++17

// ✅ 推荐：使用std::variant替代原始union
using SafeValue = std::variant<int, double, string>;

void processSafeValue(const SafeValue& value) {
    std::visit([](const auto& v) {
        using T = std::decay_t<decltype(v)>;
        if constexpr (std::is_same_v<T, int>) {
            cout << "Integer: " << v << endl;
        } else if constexpr (std::is_same_v<T, double>) {
            cout << "Double: " << v << endl;
        } else if constexpr (std::is_same_v<T, string>) {
            cout << "String: " << v << endl;
        }
    }, value);
}

// 如果必须使用union，提供安全包装
class SafeUnion {
private:
    enum Type { INT, DOUBLE, STRING } type_;
    union {
        int int_val;
        double double_val;
        string string_val;
    };
    
public:
    SafeUnion(int val) : type_(INT), int_val(val) {}
    SafeUnion(double val) : type_(DOUBLE), double_val(val) {}
    SafeUnion(const string& val) : type_(STRING) {
        new(&string_val) string(val);  // placement new
    }
    
    ~SafeUnion() {
        if (type_ == STRING) {
            string_val.~string();  // 显式析构
        }
    }
    
    Type getType() const { return type_; }
    
    int getInt() const {
        if (type_ != INT) throw runtime_error("Not an integer");
        return int_val;
    }
    
    double getDouble() const {
        if (type_ != DOUBLE) throw runtime_error("Not a double");
        return double_val;
    }
    
    const string& getString() const {
        if (type_ != STRING) throw runtime_error("Not a string");
        return string_val;
    }
};
```

---

## 常见陷阱与调试技巧

### 1. 内存对齐陷阱

```cpp
#include <iostream>
using namespace std;

// ❌ 错误：假设紧密打包
struct BadStruct {
    char c1;    // 偏移0, 大小1
    // 3字节填充
    int i;      // 偏移4, 大小4
    char c2;    // 偏移8, 大小1
    // 3字节填充使整个结构体对齐到4字节边界
};

void debugMemoryLayout() {
    BadStruct bs;
    cout << "BadStruct size: " << sizeof(BadStruct) << endl;  // 12, 不是6!
    cout << "c1 offset: " << offsetof(BadStruct, c1) << endl; // 0
    cout << "i offset: " << offsetof(BadStruct, i) << endl;   // 4
    cout << "c2 offset: " << offsetof(BadStruct, c2) << endl; // 8
}
```

### 2. 联合体类型安全陷阱

```cpp
// ❌ 危险：写入一个成员，读取另一个成员
union DangerousUnion {
    float f;
    int i;
};

void demonstrateDanger() {
    DangerousUnion u;
    u.f = 3.14f;
    cout << u.i << endl;  // 未定义行为！读取了错误的类型
}

// ✅ 安全：使用标记联合体
struct SafeUnion {
    enum Type { FLOAT, INT } type;
    union {
        float f;
        int i;
    };
    
    void setFloat(float val) { type = FLOAT; f = val; }
    void setInt(int val) { type = INT; i = val; }
    
    float getFloat() const {
        if (type != FLOAT) throw runtime_error("Not a float");
        return f;
    }
    
    int getInt() const {
        if (type != INT) throw runtime_error("Not an int");
        return i;
    }
};
```

### 3. 生命周期管理陷阱

```cpp
// ❌ 危险：返回局部对象的引用
struct BadExample {
    const string& getBadReference() {
        string local = "temporary";
        return local;  // 返回悬空引用！
    }
};

// ✅ 安全：返回值或智能指针
struct GoodExample {
    string getValue() {
        return "safe copy";  // 返回副本
    }
    
    unique_ptr<string> getUniquePtr() {
        return make_unique<string>("managed memory");
    }
};
```

### 4. 调试技巧

```cpp
#include <iostream>
#include <iomanip>
using namespace std;

// 调试辅助宏
#define DEBUG_STRUCT(s) \
    cout << #s << " size: " << sizeof(s) << " bytes" << endl; \
    cout << #s << " alignment: " << alignof(s) << " bytes" << endl;

#define DEBUG_MEMBER(s, m) \
    cout << #s "::" #m << " offset: " << offsetof(s, m) << endl;

// 内存十六进制打印函数
void printMemory(const void* ptr, size_t size) {
    const unsigned char* bytes = static_cast<const unsigned char*>(ptr);
    for (size_t i = 0; i < size; ++i) {
        cout << hex << setw(2) << setfill('0') << static_cast<int>(bytes[i]) << " ";
    }
    cout << dec << endl;
}

// 测试结构体
struct TestStruct {
    char c;
    int i;
    double d;
};

void debugStructure() {
    DEBUG_STRUCT(TestStruct);
    DEBUG_MEMBER(TestStruct, c);
    DEBUG_MEMBER(TestStruct, i);
    DEBUG_MEMBER(TestStruct, d);
    
    TestStruct ts = {'A', 0x12345678, 3.14159};
    cout << "Memory layout:" << endl;
    printMemory(&ts, sizeof(ts));
}
```

---

## 实战应用示例

### 1. 二进制文件格式解析

```cpp
#include <iostream>
#include <fstream>
#include <vector>
using namespace std;

#pragma pack(push, 1)  // 确保紧密打包
struct BMPHeader {
    uint16_t fileType;      // 文件类型 "BM"
    uint32_t fileSize;      // 文件大小
    uint16_t reserved1;     // 保留字段
    uint16_t reserved2;     // 保留字段
    uint32_t offsetData;    // 图像数据偏移
};

struct BMPInfoHeader {
    uint32_t size;          // 头部大小
    int32_t width;          // 图像宽度
    int32_t height;         // 图像高度
    uint16_t planes;        // 颜色平面数
    uint16_t bitCount;      // 每像素位数
    uint32_t compression;   // 压缩类型
    uint32_t sizeImage;     // 图像数据大小
    int32_t xPelsPerMeter;  // 水平分辨率
    int32_t yPelsPerMeter;  // 垂直分辨率
    uint32_t clrUsed;       // 使用的颜色数
    uint32_t clrImportant;  // 重要颜色数
};
#pragma pack(pop)

class BMPReader {
private:
    BMPHeader header_;
    BMPInfoHeader infoHeader_;
    vector<uint8_t> imageData_;
    
public:
    bool loadBMP(const string& filename) {
        ifstream file(filename, ios::binary);
        if (!file) return false;
        
        // 读取文件头
        file.read(reinterpret_cast<char*>(&header_), sizeof(header_));
        if (header_.fileType != 0x4D42) {  // "BM"
            cout << "Not a valid BMP file" << endl;
            return false;
        }
        
        // 读取信息头
        file.read(reinterpret_cast<char*>(&infoHeader_), sizeof(infoHeader_));
        
        // 跳转到图像数据
        file.seekg(header_.offsetData);
        
        // 读取图像数据
        imageData_.resize(infoHeader_.sizeImage);
        file.read(reinterpret_cast<char*>(imageData_.data()), infoHeader_.sizeImage);
        
        return true;
    }
    
    void printInfo() const {
        cout << "BMP File Information:" << endl;
        cout << "File size: " << header_.fileSize << " bytes" << endl;
        cout << "Image size: " << infoHeader_.width << "x" << infoHeader_.height << endl;
        cout << "Bit depth: " << infoHeader_.bitCount << " bits per pixel" << endl;
        cout << "Data size: " << infoHeader_.sizeImage << " bytes" << endl;
    }
};
```

### 2. 网络协议数据包

```cpp
#include <iostream>
#include <cstring>
#include <arpa/inet.h>  // Linux/macOS
// #include <winsock2.h>  // Windows

#pragma pack(push, 1)
struct EthernetHeader {
    uint8_t destMAC[6];    // 目标MAC地址
    uint8_t srcMAC[6];     // 源MAC地址
    uint16_t etherType;    // 以太网类型
};

struct IPv4Header {
    uint8_t versionIHL;    // 版本(4位) + 头长度(4位)
    uint8_t tos;           // 服务类型
    uint16_t totalLength;  // 总长度
    uint16_t id;           // 标识
    uint16_t flagsOffset;  // 标志(3位) + 片偏移(13位)
    uint8_t ttl;           // 生存时间
    uint8_t protocol;      // 协议
    uint16_t checksum;     // 头部校验和
    uint32_t srcIP;        // 源IP地址
    uint32_t destIP;       // 目标IP地址
};

struct TCPHeader {
    uint16_t srcPort;      // 源端口
    uint16_t destPort;     // 目标端口
    uint32_t seqNum;       // 序列号
    uint32_t ackNum;       // 确认号
    uint8_t dataOffset;    // 数据偏移
    uint8_t flags;         // 标志位
    uint16_t window;       // 窗口大小
    uint16_t checksum;     // 校验和
    uint16_t urgentPtr;    // 紧急指针
};
#pragma pack(pop)

class PacketParser {
public:
    static void parseEthernet(const uint8_t* data, size_t length) {
        if (length < sizeof(EthernetHeader)) return;
        
        const EthernetHeader* eth = reinterpret_cast<const EthernetHeader*>(data);
        
        cout << "Ethernet Header:" << endl;
        cout << "  Dest MAC: ";
        printMAC(eth->destMAC);
        cout << "  Src MAC: ";
        printMAC(eth->srcMAC);
        cout << "  Type: 0x" << hex << ntohs(eth->etherType) << dec << endl;
        
        if (ntohs(eth->etherType) == 0x0800) {  // IPv4
            parseIPv4(data + sizeof(EthernetHeader), length - sizeof(EthernetHeader));
        }
    }
    
    static void parseIPv4(const uint8_t* data, size_t length) {
        if (length < sizeof(IPv4Header)) return;
        
        const IPv4Header* ip = reinterpret_cast<const IPv4Header*>(data);
        
        cout << "IPv4 Header:" << endl;
        cout << "  Version: " << (ip->versionIHL >> 4) << endl;
        cout << "  Header Length: " << ((ip->versionIHL & 0xF) * 4) << " bytes" << endl;
        cout << "  Total Length: " << ntohs(ip->totalLength) << endl;
        cout << "  Protocol: " << static_cast<int>(ip->protocol) << endl;
        cout << "  Src IP: ";
        printIP(ip->srcIP);
        cout << "  Dest IP: ";
        printIP(ip->destIP);
        
        if (ip->protocol == 6) {  // TCP
            int headerLen = (ip->versionIHL & 0xF) * 4;
            parseTCP(data + headerLen, length - headerLen);
        }
    }
    
    static void parseTCP(const uint8_t* data, size_t length) {
        if (length < sizeof(TCPHeader)) return;
        
        const TCPHeader* tcp = reinterpret_cast<const TCPHeader*>(data);
        
        cout << "TCP Header:" << endl;
        cout << "  Src Port: " << ntohs(tcp->srcPort) << endl;
        cout << "  Dest Port: " << ntohs(tcp->destPort) << endl;
        cout << "  Seq Num: " << ntohl(tcp->seqNum) << endl;
        cout << "  Ack Num: " << ntohl(tcp->ackNum) << endl;
        cout << "  Flags: 0x" << hex << static_cast<int>(tcp->flags) << dec << endl;
        cout << "  Window: " << ntohs(tcp->window) << endl;
    }
    
private:
    static void printMAC(const uint8_t mac[6]) {
        for (int i = 0; i < 6; ++i) {
            cout << hex << setw(2) << setfill('0') << static_cast<int>(mac[i]);
            if (i < 5) cout << ":";
        }
        cout << dec << endl;
    }
    
    static void printIP(uint32_t ip) {
        uint8_t* bytes = reinterpret_cast<uint8_t*>(&ip);
        cout << static_cast<int>(bytes[0]) << "."
             << static_cast<int>(bytes[1]) << "."
             << static_cast<int>(bytes[2]) << "."
             << static_cast<int>(bytes[3]) << endl;
    }
};
```

### 3. 游戏开发中的组件系统

```cpp
#include <iostream>
#include <unordered_map>
#include <vector>
#include <memory>
#include <typeindex>
using namespace std;

// 基础组件接口
struct Component {
    virtual ~Component() = default;
    virtual void update(float deltaTime) {}
    virtual void render() {}
};

// 位置组件
struct Transform : Component {
    float x = 0, y = 0, z = 0;
    float rotX = 0, rotY = 0, rotZ = 0;
    float scaleX = 1, scaleY = 1, scaleZ = 1;
    
    Transform(float x = 0, float y = 0, float z = 0) : x(x), y(y), z(z) {}
    
    void setPosition(float newX, float newY, float newZ) {
        x = newX; y = newY; z = newZ;
    }
    
    void translate(float dx, float dy, float dz) {
        x += dx; y += dy; z += dz;
    }
};

// 渲染组件
struct Renderer : Component {
    string meshName;
    string textureName;
    bool visible = true;
    
    Renderer(const string& mesh, const string& texture) 
        : meshName(mesh), textureName(texture) {}
    
    void render() override {
        if (visible) {
            cout << "Rendering mesh: " << meshName 
                 << " with texture: " << textureName << endl;
        }
    }
};

// 物理组件
struct RigidBody : Component {
    float mass = 1.0f;
    float velocityX = 0, velocityY = 0, velocityZ = 0;
    float forceX = 0, forceY = 0, forceZ = 0;
    bool isKinematic = false;
    
    RigidBody(float m = 1.0f) : mass(m) {}
    
    void update(float deltaTime) override {
        if (!isKinematic) {
            // 简单的物理更新
            velocityX += (forceX / mass) * deltaTime;
            velocityY += (forceY / mass) * deltaTime;
            velocityZ += (forceZ / mass) * deltaTime;
            
            // 重置力
            forceX = forceY = forceZ = 0;
        }
    }
    
    void addForce(float fx, float fy, float fz) {
        forceX += fx; forceY += fy; forceZ += fz;
    }
};

// 实体类
class Entity {
private:
    static uint32_t nextId;
    uint32_t id_;
    unordered_map<type_index, unique_ptr<Component>> components_;
    
public:
    Entity() : id_(nextId++) {}
    
    uint32_t getId() const { return id_; }
    
    template<typename T, typename... Args>
    T* addComponent(Args&&... args) {
        auto component = make_unique<T>(forward<Args>(args)...);
        T* ptr = component.get();
        components_[type_index(typeid(T))] = move(component);
        return ptr;
    }
    
    template<typename T>
    T* getComponent() {
        auto it = components_.find(type_index(typeid(T)));
        if (it != components_.end()) {
            return static_cast<T*>(it->second.get());
        }
        return nullptr;
    }
    
    template<typename T>
    bool hasComponent() const {
        return components_.find(type_index(typeid(T))) != components_.end();
    }
    
    template<typename T>
    void removeComponent() {
        components_.erase(type_index(typeid(T)));
    }
    
    void update(float deltaTime) {
        for (auto& [type, component] : components_) {
            component->update(deltaTime);
        }
    }
    
    void render() {
        for (auto& [type, component] : components_) {
            component->render();
        }
    }
};

uint32_t Entity::nextId = 0;

// 使用示例
int main() {
    // 创建一个游戏对象
    Entity player;
    
    // 添加组件
    auto* transform = player.addComponent<Transform>(0, 0, 0);
    auto* renderer = player.addComponent<Renderer>("player_mesh", "player_texture");
    auto* rigidBody = player.addComponent<RigidBody>(75.0f);  // 75kg
    
    // 游戏循环模拟
    float deltaTime = 0.016f;  // 60 FPS
    
    for (int frame = 0; frame < 5; ++frame) {
        cout << "\n--- Frame " << frame + 1 << " ---" << endl;
        
        // 应用力（模拟跳跃）
        if (frame == 0) {
            rigidBody->addForce(0, 500, 0);  // 向上的力
        }
        
        // 应用重力
        rigidBody->addForce(0, -980, 0);  // 重力加速度
        
        // 更新所有组件
        player.update(deltaTime);
        
        // 更新变换组件（使用物理速度）
        if (auto* rb = player.getComponent<RigidBody>()) {
            transform->translate(rb->velocityX * deltaTime, 
                               rb->velocityY * deltaTime, 
                               rb->velocityZ * deltaTime);
        }
        
        // 渲染
        player.render();
        
        // 输出状态
        cout << "Position: (" << transform->x << ", " 
             << transform->y << ", " << transform->z << ")" << endl;
        cout << "Velocity: (" << rigidBody->velocityX << ", " 
             << rigidBody->velocityY << ", " << rigidBody->velocityZ << ")" << endl;
    }
    
    return 0;
}
```

### 4. 配置文件解析器

```cpp
#include <iostream>
#include <fstream>
#include <sstream>
#include <string>
#include <unordered_map>
#include <variant>
using namespace std;

// 配置值类型
using ConfigValue = variant<int, double, string, bool>;

// 配置节结构
struct ConfigSection {
    string name;
    unordered_map<string, ConfigValue> values;
    
    ConfigSection(const string& sectionName = "") : name(sectionName) {}
    
    template<typename T>
    void set(const string& key, const T& value) {
        values[key] = value;
    }
    
    template<typename T>
    T get(const string& key, const T& defaultValue = T{}) const {
        auto it = values.find(key);
        if (it != values.end()) {
            try {
                return std::get<T>(it->second);
            } catch (const std::bad_variant_access&) {
                // 类型不匹配，返回默认值
                return defaultValue;
            }
        }
        return defaultValue;
    }
    
    bool has(const string& key) const {
        return values.find(key) != values.end();
    }
    
    void print() const {
        cout << "[" << name << "]" << endl;
        for (const auto& [key, value] : values) {
            cout << key << " = ";
            visit([](const auto& v) { cout << v; }, value);
            cout << endl;
        }
        cout << endl;
    }
};

// 配置文件解析器
class ConfigParser {
private:
    unordered_map<string, ConfigSection> sections_;
    
    ConfigValue parseValue(const string& str) {
        // 尝试解析为布尔值
        if (str == "true" || str == "True" || str == "TRUE") return true;
        if (str == "false" || str == "False" || str == "FALSE") return false;
        
        // 尝试解析为整数
        if (str.find('.') == string::npos) {
            try {
                return stoi(str);
            } catch (...) {}
        }
        
        // 尝试解析为浮点数
        try {
            return stod(str);
        } catch (...) {}
        
        // 默认为字符串
        return str;
    }
    
    string trim(const string& str) {
        size_t start = str.find_first_not_of(" \t\r\n");
        if (start == string::npos) return "";
        size_t end = str.find_last_not_of(" \t\r\n");
        return str.substr(start, end - start + 1);
    }
    
public:
    bool loadFromFile(const string& filename) {
        ifstream file(filename);
        if (!file) return false;
        
        string line;
        string currentSection = "";
        
        while (getline(file, line)) {
            line = trim(line);
            
            // 跳过空行和注释
            if (line.empty() || line[0] == '#' || line[0] == ';') {
                continue;
            }
            
            // 解析节名
            if (line[0] == '[' && line.back() == ']') {
                currentSection = line.substr(1, line.length() - 2);
                sections_[currentSection] = ConfigSection(currentSection);
                continue;
            }
            
            // 解析键值对
            size_t pos = line.find('=');
            if (pos != string::npos) {
                string key = trim(line.substr(0, pos));
                string valueStr = trim(line.substr(pos + 1));
                
                ConfigValue value = parseValue(valueStr);
                sections_[currentSection].set(key, value);
            }
        }
        
        return true;
    }
    
    bool saveToFile(const string& filename) const {
        ofstream file(filename);
        if (!file) return false;
        
        for (const auto& [sectionName, section] : sections_) {
            file << "[" << sectionName << "]" << endl;
            for (const auto& [key, value] : section.values) {
                file << key << " = ";
                visit([&file](const auto& v) { file << v; }, value);
                file << endl;
            }
            file << endl;
        }
        
        return true;
    }
    
    ConfigSection& getSection(const string& name) {
        return sections_[name];
    }
    
    const ConfigSection& getSection(const string& name) const {
        static ConfigSection empty;
        auto it = sections_.find(name);
        return (it != sections_.end()) ? it->second : empty;
    }
    
    bool hasSection(const string& name) const {
        return sections_.find(name) != sections_.end();
    }
    
    void print() const {
        for (const auto& [name, section] : sections_) {
            section.print();
        }
    }
};

// 使用示例
int main() {
    ConfigParser config;
    
    // 创建示例配置
    auto& general = config.getSection("General");
    general.set("AppName", string("MyApplication"));
    general.set("Version", string("1.0.0"));
    general.set("Debug", true);
    
    auto& database = config.getSection("Database");
    database.set("Host", string("localhost"));
    database.set("Port", 5432);
    database.set("Username", string("admin"));
    database.set("Timeout", 30.5);
    
    auto& ui = config.getSection("UI");
    ui.set("Width", 1920);
    ui.set("Height", 1080);
    ui.set("Fullscreen", false);
    ui.set("Theme", string("dark"));
    
    // 保存配置
    config.saveToFile("config.ini");
    
    // 重新加载配置
    ConfigParser loadedConfig;
    if (loadedConfig.loadFromFile("config.ini")) {
        cout << "Configuration loaded successfully:" << endl;
        loadedConfig.print();
        
        // 读取配置值
        auto& dbSection = loadedConfig.getSection("Database");
        cout << "Database host: " << dbSection.get<string>("Host") << endl;
        cout << "Database port: " << dbSection.get<int>("Port") << endl;
        cout << "Connection timeout: " << dbSection.get<double>("Timeout") << endl;
        
        auto& generalSection = loadedConfig.getSection("General");
        cout << "Debug mode: " << (generalSection.get<bool>("Debug") ? "enabled" : "disabled") << endl;
    }
    
    return 0;
}
```

---

## 总结

本教程涵盖了C++结构体和共用体的：

1. **基础语法**：定义、初始化、成员访问
2. **内存管理**：对齐原理、内存布局优化
3. **高级特性**：构造析构、模板、操作符重载
4. **最佳实践**：RAII、类型安全、性能优化
5. **实战应用**：文件格式、网络协议、游戏开发、配置解析

### 关键要点回顾

- **结构体**适合组织相关数据，支持所有C++特性
- **联合体**节省内存但需要谨慎使用，推荐使用`std::variant`
- **内存对齐**影响性能和兼容性，理解对齐规则很重要
- **RAII原则**确保资源正确管理
- **类型安全**优于性能优化，除非在关键路径上

掌握这些概念和实践，您就能在C++项目中高效、安全地使用结构体和共用体了！
