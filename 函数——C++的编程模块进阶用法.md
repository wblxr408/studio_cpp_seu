## 函数——C++的编程模块（进阶用法）

### 定义（进阶视角）
- 在进阶层面，函数不仅是“可调用单元”，还包括：
  - **重载（Overload）**：同名函数按参数列表区分。
  - **模板函数（Function Template）**：对类型进行抽象的可调用单元。
  - **`constexpr` 函数**：可在编译期求值的函数。
  - **Lambda（匿名函数）与仿函数（Function Object）**：可在表达式内定义行为并作为参数传递。
  - **`std::function`**：类型擦除后的通用可调用包装器。
  - 其他：`noexcept`、尾置返回类型、自动返回类型推导等。

### 作用（进阶）
- **泛型复用**：模板函数与概念（Concepts）实现“对类型的复用”。
- **性能与时机**：`constexpr` 提前计算；内联/优化减少开销。
- **高阶抽象**：把行为当数据传递（函数作为参数/返回值）。
- **接口解耦**：`std::function` 统一接入多种可调用对象。

### 优劣（进阶）
- **优点**：表达力强、性能潜力大、可组合度高。
- **可能的缺点**：
  - **编译复杂度**：模板/`constexpr` 增加编译时间与错误复杂度。
  - **二进制膨胀**：模板实例化可能产生代码膨胀。
  - **运行时开销**：`std::function` 有类型擦除与堆分配开销（取决于实现与对象大小）。

---

### 专题一：函数重载与默认参数的规则
```cpp
#include <iostream>

void print(int x)   
    { std::cout << "int: "   << x << "\n"; }
void print(double x)
    { std::cout << "double: "<< x << "\n"; }
void print(const char* s)
    { std::cout << "cstr: "<< s << "\n"; }

// 默认参数只能从右往左连续；声明与定义必须一致
int add(int a, int b = 10);

int main() {
    print(42);      // 匹配 void print(int)
    print(3.14);    // 匹配 void print(double)
    print("hi");    // 匹配 void print(const char*)

    std::cout << add(5)    << "\n"; // 15
    std::cout << add(5, 2) << "\n"; // 7
    return 0;
}

int add(int a, int b) { // 定义处不要重复写默认值
    return a + b;
}
```

- **注意**：重载与默认参数可能产生二义性，应保持接口清晰，避免模糊匹配。

---

### 专题二：模板函数与约束（C++20 Concepts）
```cpp
#include <concepts>
#include <numeric>
#include <vector>

template <typename T>
concept Number = std::integral<T> || std::floating_point<T>;//定义概念“Number”：T 必须是整数类型或浮点类型。

// 仅允许算术类型参与求和
template <Number T>
T sumVector(const std::vector<T>& v) {
    return std::accumulate(v.begin(), v.end(), static_cast<T>(0));
}
```

- **好处**：接口更安全（不接受不合适的类型），错误更早暴露且更易读。

---

### 专题三：`constexpr` 函数（编译期计算）
```cpp
#include <cassert>

constexpr int square(int x) {
    return x * x;
}

static_assert(square(7) == 49, "compile-time check");

int main() {
    // 即使在运行期也可正常调用
    int r = square(12); // 144
    assert(r == 144);
}
```

- **说明**：`constexpr` 函数在满足常量表达式语境时可于编译期求值，否则退化为普通函数运行期求值。

---

### 专题四：Lambda、仿函数 与 `std::function`
```cpp
#include <algorithm>
#include <functional>
#include <iostream>
#include <vector>

// 仿函数（重载 operator() 的对象）
struct Doubler {
    int operator()(int x) const { return x * 2; }
};

// 模板接收“任意可调用”（零开销抽象）
template <typename Func>
void applyAndPrint(const std::vector<int>& v, Func f) {
    for (int x : v) std::cout << f(x) << " ";
    std::cout << "\n";
}

int main() {
    std::vector<int> v{1, 2, 3};

    //ambda 有“匿名类型”，不能直接写出它的类型名，用 auto 接。
    // 1) Lambda（闭包可捕获上下文）语法[captures] (params) qualifiers -> ReturnType { body }
    int factor = 3;
    auto times = [factor](int x) { return x * factor; }; // 按值捕获 factor

    // 2) 仿函数
    //有名字、好复用、可放头文件暴露 API，适合策略/高性能场景。
    Doubler doubler;

    // 3) std::function（类型擦除，运行期开销更大）
    //通用可调用包装器（类型擦除），接口统一但可能有额外开销；若追求性能/泛型，优先仿函数或模板参数。
    std::function<int(int)> f = times; // 可存放任意符合签名的可调用对象
    applyAndPrint(v, times);   // 3 6 9
    applyAndPrint(v, doubler); // 2 4 6
    applyAndPrint(v, f);       // 3 6 9
}
```

- **建议**：泛型上下文优先使用模板参数（零成本抽象）；仅在需要“类型擦除/统一接口/存储异类可调用”时再用 `std::function`。

---

### 专题五：`noexcept`、尾置返回类型、自动返回类型
```cpp
#include <stdexcept>

auto safeDiv(int a, int b) -> double { // 尾置返回类型
    if (b == 0) throw std::runtime_error("divide by zero");
    return static_cast<double>(a) / b;
}

// 当函数承诺不会抛出异常时可标注 noexcept（利于某些优化与强异常保证）
int addNoThrow(int a, int b) noexcept {
    return a + b;
}
```

- **要点**：尾置返回类型在模板/长类型场景下更清晰；`noexcept` 表达承诺并可影响生成的异常安全策略与优化。

---

### 专题六：传参策略与性能（进阶建议）
- **标量/小型轻量类型**（如 `int`, `double`）按值传递即可。
- **大型对象**优先 `const T&`；若需要转移所有权且不再使用，考虑 `T&&` 并配合 `std::move`。
- **输出参数**尽量用返回值（含聚合类型）而不是可修改引用，提升可读性与异常安全。

---

### 专题七：递归（进阶）
- **要点**：
  - 明确基例与递归式；分析递归深度与复杂度。
  - C++ 不保证尾递归优化（Tail Call Elimination），深递归可能栈溢出；可改写为迭代或使用显式栈。
  - 对有重叠子问题的递归（如斐波那契、编辑距离），应使用记忆化或动态规划。

示例 1：尾递归与迭代改写
```cpp
#include <iostream>

// 尾递归形式：把部分结果累加到参数 acc 中
long long sum_tail(int n, long long acc = 0) {
    if (n == 0) return acc;            // 基例
    return sum_tail(n - 1, acc + n);   // 尾递归调用
}

// 迭代改写：一般更可靠，不依赖尾递归优化
long long sum_iter(int n) {
    long long acc = 0;
    for (int i = 1; i <= n; ++i) acc += i;
    return acc;
}

int main() {
    std::cout << sum_tail(100) << " " << sum_iter(100) << "\n"; // 5050 5050
    return 0;
}
```

示例 2：二叉树最大深度（递归 vs 显式栈 DFS）
```cpp
#include <algorithm>
#include <iostream>
#include <stack>

struct Node {
    int   val;
    Node* left;
    Node* right;
    Node(int v, Node* l = nullptr, Node* r = nullptr) : val(v), left(l), right(r) {}
};

int maxDepthRec(Node* root) {
    if (!root) return 0; // 基例
    return 1 + std::max(maxDepthRec(root->left), maxDepthRec(root->right));
}

int maxDepthIter(Node* root) {
    if (!root) return 0;
    std::stack<std::pair<Node*, int>> st;
    st.push({root, 1});
    int ans = 0;
    while (!st.empty()) {
        auto [node, d] = st.top(); st.pop();
        ans = std::max(ans, d);
        if (node->left)  st.push({node->left,  d + 1});
        if (node->right) st.push({node->right, d + 1});
    }
    return ans;
}

int main() {
    // 构建简单树：   1
    //              / \
    //             2   3
    //            /   / \
    //           4   5   6
    Node* root = new Node(1,
        new Node(2, new Node(4)),
        new Node(3, new Node(5), new Node(6))
    );

    std::cout << maxDepthRec(root)  << "\n"; // 3
    std::cout << maxDepthIter(root) << "\n"; // 3

    // 示例代码略去释放内存
    return 0;
}
```

流程图：尾递归 sum(n, acc) 调用逻辑
```mermaid
flowchart TD
    A["sum(n, acc)"] -->|"n == 0"| B["return acc"]
    A -->|"n > 0"| C["sum(n-1, acc+n)"]
```

---

### 流程图：`std::function` 包装与调用路径（示意）
```mermaid
flowchart TD
    A[main] --> B[构造 std::function<sig>]
    B --> C[存入 lambda/仿函数/函数指针]
    C --> D[调用 f(args...)]
    D --> E[内部转发到实际目标]
    E --> F[返回结果]
```

---

### 专题八：函数指针、成员函数指针 与 `std::invoke`
```cpp
#include <functional>
#include <iostream>

int inc(int x) { return x + 1; }

struct Acc {
    int base{10};
    int add(int x) const { return base + x; }
};

int main() {
    // 普通函数指针
    int (*pf)(int) = &inc;
    std::cout << pf(5) << "\n"; // 6

    // 成员函数指针
    int (Acc::*pmf)(int) const = &Acc::add;
    Acc a{20};
    std::cout << (a.*pmf)(5) << "\n"; // 25

    // std::invoke 统一调用入口（函数、成员函数、成员指针）
    std::cout << std::invoke(&inc, 7) << "\n";              // 8
    std::cout << std::invoke(&Acc::add, a, 7) << "\n";      // 27
}
```

- `std::invoke` 可以统一处理：函数指针、函数对象、成员函数指针、成员指针等，简化模板上下文中的调用写法。

---

### 专题九：完美转发（Forwarding References + `std::forward`）
```cpp
#include <iostream>
#include <utility>

void handle(int&  x) { std::cout << "Lvalue\n"; }
void handle(int&& x) { std::cout << "Rvalue\n"; }

template <typename T>
void relay(T&& x) {                 // T&& 为转发引用（依赖推导）
    handle(std::forward<T>(x));     // 保留值类别：lvalue 仍是 lvalue，rvalue 仍是 rvalue
}

int main() {
    int a = 42;
    relay(a);       // Lvalue
    relay(42);      // Rvalue
}
```

- 规则：只有在模板形参推导场景下的 `T&&` 才是“转发引用”，需要配合 `std::forward<T>` 保留值类别。

流程图：完美转发分派
```mermaid
flowchart TD
    A[relay(T&& x)] --> B{x 是左值?}
    B -- 是 --> C[forward<T>(x) 为左值]
    B -- 否 --> D[forward<T>(x) 为右值]
    C --> E[调用 handle(int&)]
    D --> F[调用 handle(int&&)]
```

---

### 专题十：复制省略与 RVO/NRVO（C++17 保障部分场景）
```cpp
#include <iostream>

struct Big { Big(){ std::cout << "ctor\n"; } Big(const Big&){ std::cout << "copy\n"; } };

Big makeBig() {
    return Big(); // C++17 起此处为强制性复制省略（不调用拷贝）
}

int main() {
    Big b = makeBig(); // 一般只见到 ctor，不见 copy
}
```

- RVO（返回值优化）与 NRVO（具名返回值优化）常消除中间对象复制；但具体情形与编译器优化相关。避免过度依赖副作用顺序。

---

### 专题十一：返回类型推导、`decltype(auto)` 与值类别保留
```cpp
#include <vector>

// 错误演示：auto 会丢失引用性质
auto front_value(std::vector<int>& v) {
    return v.front(); // 返回值是 int（拷贝），不是引用
}

// 正确：decltype(auto) 保留被返回表达式的类型和值类别
decltype(auto) front_ref(std::vector<int>& v) {
    return (v.front()); // 返回 int&
}
```

- 当返回值应当“完美保留”被返回表达式的类型时，使用 `decltype(auto)`；否则默认的 `auto` 会丢失引用与 cv 限定。

---

### 专题十二：重载决议（Overload Resolution）与 ADL（Argument-Dependent Lookup）
```cpp
#include <iostream>
namespace N {
    struct X { };
    void print(const X&) { std::cout << "N::print(X)\n"; }
}

void print(int) { std::cout << "::print(int)\n"; }

int main() {
    print(1);        // 选 ::print(int)
    N::X x;
    print(x);        // 通过 ADL 找到 N::print(const X&)
}
```

- ADL 依据实参的关联命名空间参与查找，常用于运算符与与之同命名空间的重载函数（如 `operator<<`）。
- 重载决议优先级：精确匹配 > 提升转换 > 标准转换 > 用户自定义转换。避免设计导致二义性。

---

### 专题十三：条件 `noexcept`（对被调用目标的异常保证进行转发）
```cpp
#include <type_traits>
#include <utility>

template <typename F, typename... Args>
decltype(auto) call(F&& f, Args&&... args)
    noexcept(noexcept(std::declval<F&&>()(std::declval<Args&&>()...)))
{
    return std::forward<F>(f)(std::forward<Args>(args)...);
}
```

- 模板包装器的 `noexcept` 应反映内部调用是否可能抛异常。

---

### 专题十四：Lambda 捕获进阶与 `std::bind` 对比
```cpp
#include <iostream>
#include <memory>

int main() {
    int v = 1;

    // 引用捕获：对外部变量的修改可见；注意悬垂引用风险
    auto refCap = [&v]{ ++v; };
    refCap(); // v = 2

    // 值捕获：获得当前快照；默认不可修改捕获（除非加 mutable）
    auto valCap = [v]() mutable { v += 10; /* 修改副本 */ };
    valCap(); // 外部 v 仍为 2

    // 初始化捕获：可移动捕获（C++14），适合 move-only 类型
    auto ptr = std::make_unique<int>(7);
    auto moveCap = [p = std::move(ptr)](){ /* 使用 p */ };

    // std::bind 一般被 lambda 取代，但了解写法有助于阅读旧代码
    // auto f = std::bind(inc, std::placeholders::_1);
}
```

- 建议优先使用 lambda：语义直接、类型安全、可读性更好；`std::bind` 适合兼容历史代码或偏函数等特定需求。

---

### 综合示例（进阶）
```cpp
#include <algorithm>
#include <concepts>
#include <functional>
#include <iostream>
#include <numeric>
#include <vector>

constexpr int squareConstexpr(int x) { return x * x; }

template <typename T>
concept Number = std::integral<T> || std::floating_point<T>;

template <Number T>
T sumVector(const std::vector<T>& v) {
    return std::accumulate(v.begin(), v.end(), static_cast<T>(0));
}

int main() {
    std::vector<int> v{1, 2, 3, 4, 5};

    // 1) 过滤：移除偶数（erase-remove 惯用法）
    auto isEven = [](int x){ return x % 2 == 0; };
    v.erase(std::remove_if(v.begin(), v.end(), isEven), v.end()); // v: {1,3,5}

    // 2) 变换：元素 *2
    std::vector<int> doubled;
    doubled.reserve(v.size());
    std::transform(v.begin(), v.end(), std::back_inserter(doubled), [](int x){ return x * 2; }); // {2,6,10}

    // 3) constexpr：编译期可验证
    static_assert(squareConstexpr(5) == 25);

    // 4) std::function：类型擦除（有一定运行期开销）
    std::function<int(int)> f = [](int x){ return squareConstexpr(x); };
    int r = f(10); // 100

    // 5) 概念约束的模板函数
    int s = sumVector(doubled); // 2+6+10=18

    std::cout << "r=" << r << ", s=" << s << "\n";
    return 0;
}
```

### 小结
- 进阶主题涵盖重载、模板与 Concepts、`constexpr`、Lambda/仿函数/`std::function`、`noexcept` 与尾置返回类型等。
- 根据需求选择合适的可调用形式与参数策略，平衡接口清晰度、编译复杂度与运行时性能。
