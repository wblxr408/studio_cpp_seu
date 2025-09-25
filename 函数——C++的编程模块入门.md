## 函数——C++的编程模块（入门）

### 定义
- **函数（Function）**：在 C++ 中，函数是完成某一特定任务的代码块。它有名称、形参列表、返回类型和函数体。通过“调用”函数来复用这段逻辑。
- **声明 vs 定义**：
  - **声明（Declaration）**：告诉编译器函数的名字、参数类型、返回类型（函数原型）。
  - **定义（Definition）**：提供函数的具体实现（函数体）。
- **调用（Call）**：在代码中使用函数名并传入实参，执行该函数的逻辑并拿到返回值。

### 作用
- **模块化**：把大问题拆为若干小的可复用模块。
- **复用与维护**：同一逻辑可在多处调用，修改只需改函数实现。
- **可读性与抽象**：通过函数名表达意图，隐藏细节，代码更易读。
- **测试便利**：针对单个函数进行单元测试，快速定位问题。

### 优劣
- **优点**：
  - **复用性强**：避免重复代码。
  - **结构清晰**：更易阅读与维护。
  - **抽象能力**：对外暴露“做什么”，隐藏“怎么做”。
- **可能的缺点**：
  - **调用开销**：存在一定栈帧与跳转成本（多数场景可忽略）。
  - **过度碎片化**：函数过多过细会降低可读性。
  - **状态管理**：滥用全局变量或隐式依赖会让函数难以理解与复用。

### 基础语法与术语
```cpp
// 声明（函数原型）
int add(int a, int b);

// 定义（实现）
int add(int a, int b) {
    return a + b;
}

// 调用
int c = add(2, 3); // c = 5
```

### 示例 1：最小可运行示例（声明、定义、调用）
```cpp
#include <iostream>

// 声明
int add(int a, int b);

// 主函数
int main() {
    int x = 2;
    int y = 3;
    int z = add(x, y); // 调用函数
    std::cout << "add(x, y) = " << z << "\n"; // 输出 5
    return 0;
}

// 定义
int add(int a, int b) {
    return a + b; // 返回两数之和
}
```

### 参数传递方式（值传递 / 引用 / const 引用）
```cpp
#include <iostream>
#include <string>

// 值传递：会拷贝实参，函数内修改不影响外部
void setByValue(std::string s) {
    s = "value"; // 只修改了副本
}

// 引用传递：不拷贝，函数内修改会影响外部
void setByRef(std::string& s) {
    s = "ref"; // 直接修改外部对象
}

// const 引用：不拷贝，且在函数内不允许修改
void printByConstRef(const std::string& s) {
    std::cout << s << "\n";
}

int main() {
    std::string name = "init";

    setByValue(name);      // 不改变 name
    printByConstRef(name); // 输出 init

    setByRef(name);        // 改变 name
    printByConstRef(name); // 输出 ref

    return 0;
}
```

### 返回值（单值与多值）
- **单值返回**：直接 `return` 一个类型。
- **多值返回**：用 `struct`/`std::pair`/`std::tuple` 封装多个结果。
```cpp
#include <tuple>
#include <string>
#include <iostream>

struct Result {
    bool ok;
    int  value;
};

//用result结构体封装函数
Result parseInt(const std::string& s) {
    // 简化：如果是单个数字字符则成功，isdigit是用来判断是否为十进制数
    if (s.size() == 1 && std::isdigit(static_cast<unsigned char>(s[0]))) {
        return {true, s[0] - '0'};
    }
    return {false, 0};
}

//用tuple封装函数
std::tuple<bool, int> parseInt2(const std::string& s) {
    if (s.size() == 1 && std::isdigit(static_cast<unsigned char>(s[0]))) {
        return {true, s[0] - '0'};
    }
    return {false, 0};
}

int main() {
    auto r1 = parseInt("7");
    std::cout << std::boolalpha << r1.ok << ", " << r1.value << "\n"; // true, 7

    auto [ok, v] = parseInt2("x");
    std::cout << ok << ", " << v << "\n"; // false, 0
    return 0;
}
```

### 默认参数（入门）
- **规则**：默认参数从右向左连续提供；声明与定义的默认值必须一致（通常只在声明处写）。
```cpp
#include <iostream>

int add(int a, int b = 10); // 声明处提供默认值

int main() {
    std::cout << add(5)    << "\n"; // 等价 add(5, 10)
    std::cout << add(5, 2) << "\n"; // 显式传参覆盖默认值
    return 0;
}

int add(int a, int b) { // 定义处不要重复写默认值
    return a + b;
}
```

### 递归（入门）
- **定义**：函数直接或间接调用自身的编程技巧。关键是两个部分：
  - **基例（Base Case）**：最小问题的直接答案（终止条件）。
  - **递归式（Recursive Case）**：把大问题分解为更小的同类子问题。
- **作用**：表达分治、树形结构遍历、组合/搜索（如 DFS/回溯）等逻辑，更贴近数学定义与问题结构。
- **优劣**：
  - **优点**：代码简洁、贴合问题；实现树/分治/搜索直观。
  - **缺点**：函数调用有开销；深度过大可能栈溢出；可能有大量重复计算（如朴素斐波那契）。C++ 不保证尾递归优化，深递归建议改迭代或用显式栈；可用记忆化/动态规划消除重复计算。

示例 1：阶乘（递归 vs 迭代）
```cpp
#include <iostream>

// 递归实现：n! = n * (n-1)!，且 0! = 1
long long fact(int n) {
    if (n <= 1) return 1;        // 基例：终止条件
    return static_cast<long long>(n) * fact(n - 1); // 递归式
}

// 迭代实现：对照版本，避免深递归栈
long long fact_iter(int n) {
    long long res = 1;
    for (int i = 2; i <= n; ++i) res *= i;
    return res;
}

int main() {
    std::cout << fact(5) << " " << fact_iter(5) << "\n"; // 120 120
    return 0;
}
```

示例 2：斐波那契（朴素递归 vs 记忆化）
```cpp
#include <iostream>
#include <vector>

// 朴素递归：存在大量重复子问题，时间复杂度指数级
long long fib_slow(int n) {
    if (n <= 1) return n;              // 基例
    return fib_slow(n - 1) + fib_slow(n - 2); // 递归式（重叠子问题）
}

// 记忆化递归：用缓存消除重复计算，时间复杂度线性
long long fib_memo(int n, std::vector<long long>& memo) {
    if (n <= 1) return n;              // 基例
    if (memo[n] != -1) return memo[n]; // 已计算过，直接返回
    memo[n] = fib_memo(n - 1, memo) + fib_memo(n - 2, memo);
    return memo[n];
}

int main() {
    int n = 10;
    std::vector<long long> memo(n + 1, -1);
    std::cout << fib_slow(10) << "\n";                 // 55（小 n 还能接受）
    std::cout << fib_memo(n, memo) << "\n";            // 55（大 n 也高效）
    return 0;
}
```

流程图：阶乘递归调用链（n=3）
```mermaid
flowchart TD
    A["fact(3)"] --> B["fact(2)"]
    B --> C["fact(1)"]
    C --> D["fact(0)"]
    D --> E["return 1"]
```

### 流程图：函数调用基本流程（入门）
```mermaid
flowchart TD
    A[main] --> B[调用 add(a, b)]
    B --> C[进入函数体: 计算 a + b]
    C --> D[return 结果]
    D --> E[main 接收返回值并继续执行]
```

### 小结
- **定义**：函数把逻辑封装成可复用模块。
- **作用**：模块化、复用、抽象、便于测试。
- **优劣**：结构清晰但需注意调用开销与过度拆分。
- **示例**：涵盖声明/定义/调用、参数传递、返回多个值、默认参数与流程图。
