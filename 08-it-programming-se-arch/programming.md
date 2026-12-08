# Programming: C, Java, Python, C++ (25 MCQs)

← [Chapter 08 notes](README.md) · **Aim for ≤ 70 s per question.** Mark each answer before you open the solution. The official paper uses ¼ negative marking, so skip a question if you can't eliminate at least two options.

All code outputs were checked by compiling and running the code: gcc 15 (C11), g++ 15 (C++17), OpenJDK 17 and CPython 3.12.

---

## C

### Q1. What does this C program print?

```c
#include <stdio.h>
int main(void) {
    int a[] = {5, 10, 15};
    int *p = a;
    int x = *p++;
    int y = (*p)++;
    int z = ++*p;
    printf("%d %d %d %d\n", x, y, z, a[1]);
    return 0;
}
```
(a) 5 10 11 11 (b) 10 10 12 12 (c) 5 10 12 12 (d) 5 11 12 12 (e) 5 10 11 12

<details><summary>Solution</summary>

**Answer: (c)**
- `*p++` parses as `*(p++)`. It reads `a[0]` (so x = 5), then moves `p` to `a[1]`.
- `(*p)++` returns the old value of `a[1]` (so y = 10), then sets `a[1]` to 11.
- `++*p` parses as `++(*p)`. It sets `a[1]` to 12 and returns 12 (so z = 12). `a[1]` is now 12.

Option (d) is the tempting trap: a post-increment returns the old value, so y is 10, not 11.
**Concept:** Postfix `++` binds tighter than unary `*`. Prefix `++` and `*` group right to left.
</details>

### Q2. What is printed?

```c
#include <stdio.h>
int f(void) {
    static int count = 0;
    int local = 0;
    count += 2;
    local += 2;
    return count + local;
}
int main(void) {
    f();
    f();
    printf("%d\n", f());
    return 0;
}
```
(a) 4 (b) 8 (c) 6 (d) 12 (e) 18

<details><summary>Solution</summary>

**Answer: (b)**
A `static` local is initialised once and keeps its value between calls. On the third call, `count` = 6. `local` is re-created each time, so it is always 2. The function returns 6 + 2 = 8. Option (d) 12 assumes `local` also keeps its value, which it does not.
**Concept:** A static local has static storage duration (one copy for the program's lifetime) but block scope.
</details>

### Q3. Assume a 4-byte `int`. What is printed?

```c
#include <stdio.h>
#include <string.h>
int main(void) {
    char s[] = "SIDBI";
    int i = 5;
    size_t n = sizeof(i++);
    printf("%zu %zu %d %zu\n", sizeof(s), strlen(s), i, n);
    return 0;
}
```
(a) 5 5 6 4 (b) 6 6 5 4 (c) 6 5 6 4 (d) 6 5 5 4 (e) 8 5 6 8

<details><summary>Solution</summary>

**Answer: (d)**
- `sizeof(s)` = 6, because the array includes the terminating `'\0'`.
- `strlen(s)` = 5, because it does not count `'\0'`.
- The operand of `sizeof` is not evaluated (except for VLAs), so `i++` never runs and `i` stays 5.
- `sizeof(int)` = 4.

Option (c) assumes `i++` executes.
**Concept:** `sizeof` is a compile-time operator. `sizeof` an array gives the whole array; `strlen` stops at `'\0'`.
</details>

### Q4. What is printed?

```c
#include <stdio.h>
int main(void) {
    int a = 6, b = 3;
    int r1 = a & b == 3;
    int r2 = (a & b) == 2;
    int r3 = a >> 1 + 1;
    printf("%d %d %d\n", r1, r2, r3);
    return 0;
}
```
(a) 2 1 4 (b) 1 1 1 (c) 2 0 1 (d) 0 0 4 (e) 0 1 1

<details><summary>Solution</summary>

**Answer: (e)**
- `==` has higher precedence than `&`, so r1 = `6 & (3 == 3)` = `6 & 1` = 0.
- r2 = `(6 & 3) == 2` = `2 == 2` = 1.
- `+` has higher precedence than `>>`, so r3 = `6 >> 2` = 1.

Option (a) reads the expressions left to right, as many candidates do.
**Concept:** Precedence order (high to low): arithmetic, shifts, relational, equality, `&`, `^`, `|`, `&&`, `||`.
</details>

### Q5. What is printed?

```c
#include <stdio.h>
int main(void) {
    int i = 0, j = 5, k;
    k = i++ && j++;
    k = k || ++j;
    printf("%d %d %d\n", i, j, k);
    return 0;
}
```
(a) 1 6 1 (b) 1 7 1 (c) 1 5 0 (d) 0 6 1 (e) 1 6 0

<details><summary>Solution</summary>

**Answer: (a)**
1. `i++` yields 0, so `&&` short-circuits. `j++` is skipped, k = 0 and i = 1.
2. In `k || ++j`, the left side is 0, so the right side runs: j = 6 and k = 1.

Option (b) assumes `j++` ran in the first expression.
**Concept:** `&&` skips its right operand when the left is 0. `||` skips its right operand when the left is non-zero.
</details>

### Q6. What is printed?

```c
#include <stdio.h>
#define SQUARE(x) x * x
int main(void) {
    int a = 3;
    printf("%d %d\n", SQUARE(a + 1), 36 / SQUARE(3));
    return 0;
}
```
(a) 16 4 (b) 16 36 (c) 7 4 (d) 7 36 (e) Compile-time error

<details><summary>Solution</summary>

**Answer: (d)**
Macros substitute text without adding parentheses.
- `SQUARE(a + 1)` becomes `a + 1 * a + 1` = 3 + 3 + 1 = 7.
- `36 / SQUARE(3)` becomes `36 / 3 * 3` = 12 * 3 = 36, because `/` and `*` have equal precedence and group left to right.

The "mathematical" answer (a) needs `#define SQUARE(x) ((x) * (x))`.
**Concept:** Parenthesise each macro argument and the whole macro body. Better still, use an inline function.
</details>

---

## Java

### Q7. What is printed?

```java
String a = "SIDBI";
String b = "SID" + "BI";
String c = new String("SIDBI");
String d = c.intern();
String part = "SID";
String e = part + "BI";
System.out.println((a == b) + " " + (a == c) + " " + (a == d) + " " + (a == e) + " " + a.equals(c));
```
(a) true false true true true (b) true false true false true (c) false false true false true (d) true true true false true (e) true false false false true

<details><summary>Solution</summary>

**Answer: (b)**
- `"SID" + "BI"` is a compile-time constant, so `b` refers to the same pooled literal as `a` (true).
- `new String(...)` always creates a new heap object (false).
- `intern()` returns the pooled instance (true).
- `part` is not `final`, so `part + "BI"` is computed at runtime and creates a new object (false).
- `equals` compares content (true).

Option (a) forgets that a non-final variable prevents constant folding.
**Concept:** `==` compares references and `equals()` compares content. Only compile-time constants are pooled automatically.
</details>

### Q8. What is printed?

```java
static void m(long x)    { System.out.print("long "); }
static void m(Integer x) { System.out.print("Integer "); }
static void m(Object x)  { System.out.print("Object "); }
static void m(int... x)  { System.out.print("varargs "); }

public static void main(String[] args) {
    int i = 5;
    short s = 1;
    m(i); m(Integer.valueOf(5)); m(s); m(); m("5");
}
```
(a) Integer Integer Object varargs Object (b) long Integer Integer varargs Object (c) long Integer long varargs Object (d) varargs Integer long varargs Object (e) Compile-time error: ambiguous call `m(s)`

<details><summary>Solution</summary>

**Answer: (c)**
Java resolves an overload in three phases:
1. Exact match or primitive widening.
2. Boxing or unboxing.
3. Varargs.

Applying them:
- `m(i)`: widening `int` to `long` beats boxing to `Integer`, so `long`.
- `m(Integer.valueOf(5))`: exact match, so `Integer`.
- `m(s)`: `short` widens to `long`, so `long`. A `short` cannot box to `Integer`.
- `m()`: only varargs fits.
- `m("5")`: `String` is an `Object`.

Option (a) assumes boxing is preferred over widening.
**Concept:** Widening beats boxing, and boxing beats varargs. Overloading is resolved at compile time.
</details>

### Q9. What is printed?

```java
class Parent {
    String name = "P";
    static String s() { return "Ps"; }
    String show() { return "Pshow"; }
}
class Child extends Parent {
    String name = "C";
    static String s() { return "Cs"; }
    @Override String show() { return "Cshow"; }
}
// in main:
Parent p = new Child();
System.out.println(p.name + " " + p.s() + " " + p.show());
```
(a) C Cs Cshow (b) P Cs Cshow (c) C Ps Cshow (d) P Ps Pshow (e) P Ps Cshow

<details><summary>Solution</summary>

**Answer: (e)**
Fields and static methods are bound to the reference type (`Parent`), so you get `P` and `Ps`. These are field hiding and method hiding. Only instance methods are overridden and dispatched on the runtime object type (`Child`), so you get `Cshow`. Option (a) wrongly assumes everything is polymorphic.
**Concept:** Runtime polymorphism applies only to non-static, non-private, non-final instance methods.
</details>

### Q10. What is printed?

```java
static int f() {
    int x = 1;
    try { x = 2; return x; }
    finally { x = 3; }
}
static int g() {
    try { throw new RuntimeException("boom"); }
    catch (RuntimeException e) { return 10; }
    finally { return 20; }
}
// in main:
System.out.println(f() + " " + g());
```
(a) 2 20 (b) 3 20 (c) 2 10 (d) 3 10 (e) Compile-time error: unreachable `finally`

<details><summary>Solution</summary>

**Answer: (a)**
- In `f()`, the return value 2 is saved before `finally` runs. Changing the local `x` in `finally` does not change the saved value.
- In `g()`, a `return` inside `finally` overrides the `return 10` from `catch`.

This code compiles; `javac -Xlint` only warns. Option (b) confuses "finally runs" with "finally changes the returned value".
**Concept:** `finally` always runs. A `return` in `finally` replaces any pending return value or exception, which is bad practice.
</details>

### Q11. What is printed?

```java
List<Integer> list = new ArrayList<>(List.of(10, 20, 30, 40));
list.remove(1);
list.remove(Integer.valueOf(40));
Set<String> ts = new TreeSet<>(List.of("banana", "Apple", "cherry", "apple"));
System.out.println(list + " " + ts);
```
(a) [10, 20, 30] [Apple, apple, banana, cherry] (b) [10, 30] [apple, Apple, banana, cherry] (c) [10, 30] [Apple, banana, cherry] (d) [10, 30] [Apple, apple, banana, cherry] (e) [20, 30] [Apple, apple, banana, cherry]

<details><summary>Solution</summary>

**Answer: (d)**
- `remove(1)` matches `remove(int index)` exactly, so it removes the element at index 1, which is 20.
- `remove(Integer.valueOf(40))` calls `remove(Object)` and removes the value 40.
- `TreeSet` uses `String`'s natural ordering, which is case-sensitive. Uppercase letters (`'A'` = 65) sort before lowercase (`'a'` = 97). `"Apple"` and `"apple"` are distinct strings, so both stay.

Option (a) assumes `remove(1)` removes the value 1, which is not in the list.
**Concept:** `List.remove(int)` removes by index and `remove(Object)` removes by value. `TreeSet` is sorted and `HashSet` is unordered.
</details>

### Q12. What is printed?

```java
class Demo {
    static { System.out.print("S "); }
    { System.out.print("I "); }
    Demo() { System.out.print("C "); }
}
public class Main {
    public static void main(String[] args) {
        System.out.print("M ");
        new Demo();
        new Demo();
    }
}
```
(a) S M I C I C (b) M S I C S I C (c) M I S C I C (d) M S I C I C (e) M S C I C I

<details><summary>Solution</summary>

**Answer: (d)**
`Demo` is loaded and initialised when it is first used. That happens after "M" is printed, so the static block runs then, and only once. Each `new` runs the instance initialiser block before the constructor body. Option (a) would be correct only if `main` were inside `Demo`.
**Concept:** Static blocks run once at class initialisation. For each object, instance blocks run first, then the constructor body.
</details>

### Q13. What is printed?

```java
static void modify(int[] arr, int n, StringBuilder sb, String s) {
    arr[0] = 99;
    n = 99;
    sb.append("!");
    s = s + "!";
    arr = new int[]{-1};
}
// in main:
int[] arr = {1}; int n = 1;
StringBuilder sb = new StringBuilder("Hi"); String s = "Hi";
modify(arr, n, sb, s);
System.out.println(arr[0] + " " + n + " " + sb + " " + s);
```
(a) 99 1 Hi! Hi (b) -1 1 Hi! Hi (c) 99 99 Hi! Hi! (d) 1 1 Hi Hi (e) 99 1 Hi Hi

<details><summary>Solution</summary>

**Answer: (a)**
Java always passes by value. For an object, the value passed is a copy of the reference.
- Changing the shared array or `StringBuilder` through that reference is visible to the caller.
- Reassigning the parameter (`arr = new ...`, `s = s + "!"`) changes only the local copy.
- `String` is immutable.

Option (b) wrongly treats Java as pass-by-reference.
**Concept:** Mutating an object through a parameter is visible to the caller; reassigning the parameter is not.
</details>

### Q14. With default JVM settings, what is printed?

```java
Integer a = 127, b = 127, c = 128, d = 128;
System.out.println((a == b) + " " + (c == d) + " " + c.equals(d));
System.out.println('a' + 1 + "b" + 'a' + 1);
```
(a) `true true true` / `98ba1` (b) `true false true` / `98ba1` (c) `true false true` / `a1ba1` (d) `false false true` / `98b98` (e) `true false false` / `98ba1`

<details><summary>Solution</summary>

**Answer: (b)**
- Autoboxing uses `Integer.valueOf`, which caches values from −128 to 127. So `a == b` compares the same object, while 128 creates two separate objects.
- The `+` operator evaluates left to right. `'a' + 1` is `int` arithmetic (97 + 1 = 98). After a `String` appears, everything after it is concatenated: `"98b"`, then `"98ba"`, then `"98ba1"`.

Option (d) assumes arithmetic continues after the string.
**Concept:** Compare wrapper objects with `equals`. In a `+` expression, string concatenation starts at the first `String` operand.
</details>

### Q15. What is printed?

```java
static int depth = 0;
static void recurse() { depth++; recurse(); }

public static void main(String[] args) {
    try {
        recurse();
    } catch (Exception e) {
        System.out.println("Exception");
    } catch (Error e) {
        System.out.println(e.getClass().getSimpleName() + " " + (depth > 0));
    }
}
```
(a) Exception (b) OutOfMemoryError true (c) StackOverflowError true (d) Nothing; the JVM terminates with an uncaught error (e) Compile-time error: `catch (Error e)` is unreachable

<details><summary>Solution</summary>

**Answer: (c)**
Each call pushes a frame onto the thread's JVM stack. Unbounded recursion overflows the stack and throws `StackOverflowError`. That class is a subclass of `Error`, not `Exception`, so the second catch block handles it. Option (b) is wrong because `OutOfMemoryError` concerns the heap or metaspace, not the call stack.
**Concept:** JVM memory areas:
- Heap: objects, shared by all threads.
- Stack: frames and local variables, one per thread.
- Metaspace: class metadata.
- PC register: one per thread.
</details>

---

## Python

### Q16. What is printed?

```python
def add(item, bucket=[]):
    bucket.append(item)
    return bucket

a = add(1)
b = add(2)
c = add(3, [])
print(a, b, c, a is b)
```
(a) [1] [2] [3] False (b) [1] [1, 2] [3] False (c) [1, 2] [1, 2] [3] False (d) [1, 2] [1, 2] [1, 2, 3] True (e) [1, 2] [1, 2] [3] True

<details><summary>Solution</summary>

**Answer: (e)**
Default argument values are evaluated once, when the `def` statement runs. Both `add(1)` and `add(2)` therefore append to the same list. `a` and `b` refer to that one list, which is `[1, 2]` when printed. The call `add(3, [])` passes its own new list. Option (b) assumes `a` captured a snapshot of the list, but it holds a reference.
**Concept:** Use `bucket=None`, then `if bucket is None: bucket = []`.
</details>

### Q17. What is printed?

```python
s = "SIDBI2026"
print(s[::-2], s[2:-3], s[-4:], len(s[10:]))
```
(a) 60IDS DBI2 2026 0 (b) 22BI DBI2 2026 0 (c) 60IDS DBI20 2026 0 (d) 60IDS DBI2 026 0 (e) IndexError

<details><summary>Solution</summary>

**Answer: (a)**
The string has indices 0 to 8.
- `[::-2]` takes indices 8, 6, 4, 2, 0, giving `6 0 I D S`.
- `[2:-3]` takes indices 2 to 5, giving `DBI2`.
- `[-4:]` gives `2026`.
- An out-of-range slice returns `''` without an error, so the length is 0.

Option (e) is wrong because indexing `s[10]` would raise an error, but slicing never does.
**Concept:** A slice is `[start:stop:step]`. `stop` is excluded, and slices clamp out-of-range bounds silently.
</details>

### Q18. What is printed?

```python
print(7 // 2, -7 // 2, -7 % 3, 7 / 2, round(2.5), round(3.5))
```
(a) 3 -3 -1 3.5 3 4 (b) 3 -4 -1 3.5 2 4 (c) 3 -4 2 3.5 2 4 (d) 3 -3 2 3 3 4 (e) 3 -4 2 3.5 3 4

<details><summary>Solution</summary>

**Answer: (c)**
- `//` floors towards −∞, so −3.5 becomes −4.
- `%` takes the sign of the divisor: −7 = 3 × (−3) + 2, so the result is 2.
- `/` always returns a float, 3.5.
- `round()` uses banker's rounding (round half to even), so 2.5 becomes 2 and 3.5 becomes 4.

Option (a) gives C and Java behaviour, which truncate towards zero.
**Concept:** Python always satisfies `a == (a // b) * b + a % b` with floor division.
</details>

### Q19. What is printed?

```python
m = [[r * c for c in range(1, 4)] for r in range(1, 3)]
flat = [x for row in m for x in row if x % 2 == 0]
print(m, flat)
```
(a) [[1, 2], [2, 4], [3, 6]] [2, 2, 4, 6] (b) [[1, 2, 3], [2, 4, 6]] [2, 2, 4, 6] (c) [[1, 2, 3], [2, 4, 6]] [2, 4, 6] (d) [[1, 2, 3], [2, 4, 6]] [1, 3] (e) [[0, 0, 0], [1, 2, 3]] [0, 0, 0, 2]

<details><summary>Solution</summary>

**Answer: (b)**
- The outer comprehension variable `r` (1 and 2) creates the rows. The inner `c` (1 to 3) creates the columns, giving `[[1, 2, 3], [2, 4, 6]]`.
- In a flat comprehension, the `for` clauses read left to right like nested loops. The even values are 2, 2, 4 and 6, and duplicates are kept.

Option (c) wrongly removes duplicates; a list is not a set.
**Concept:** `[x for row in m for x in row]` is the same as an outer loop over `row` with an inner loop over `x`.
</details>

### Q20. What is printed?

```python
funcs = [lambda: i * 10 for i in range(3)]
fixed = [lambda i=i: i * 10 for i in range(3)]
print([f() for f in funcs], [f() for f in fixed])
```
(a) [0, 10, 20] [0, 10, 20] (b) [20, 20, 20] [20, 20, 20] (c) [0, 10, 20] [20, 20, 20] (d) [20, 20, 20] [0, 10, 20] (e) NameError: name 'i' is not defined

<details><summary>Solution</summary>

**Answer: (d)**
A closure looks up `i` when it is called, not when it is created. By then the comprehension has finished and `i` = 2, so every lambda returns 20. The default argument `i=i` captures the current value at definition time. Option (e) is wrong because the comprehension's scope stays alive in the closures.
**Concept:** Closures use late binding. Freeze a value with a default argument or `functools.partial`.
</details>

### Q21. What is printed?

```python
grid = [[0] * 2] * 3
grid[0][0] = 1
print(grid)
```
(a) [[1, 0], [0, 0], [0, 0]] (b) [[1, 1], [0, 0], [0, 0]] (c) [[1, 1], [1, 1], [1, 1]] (d) TypeError (e) [[1, 0], [1, 0], [1, 0]]

<details><summary>Solution</summary>

**Answer: (e)**
`* 3` copies the reference to the same inner list three times. Changing `grid[0]` therefore shows up in every "row". Option (a) is the result of `[[0] * 2 for _ in range(3)]`, which creates three separate lists.
**Concept:** Sequence repetition makes shallow copies. Use a comprehension or `copy.deepcopy` to get independent nested objects.
</details>

### Q22. Which statement about the CPython Global Interpreter Lock (GIL) is correct?
(a) Only one thread executes Python bytecode at a time in a process. CPU-bound pure-Python threads therefore don't speed up, and `multiprocessing` is the usual workaround. (b) The GIL stops I/O-bound threads from overlapping their waiting time. (c) The GIL makes all Python code thread-safe, so locks are never needed. (d) Jython and IronPython have the same GIL. (e) Every Python 3 release has removed the GIL.

<details><summary>Solution</summary>

**Answer: (a)**
- (b) is false: blocking I/O releases the GIL, so threads do help I/O-bound work.
- (c) is false: compound operations such as `x += 1` can still interleave between threads.
- (d) is false: Jython and IronPython have no GIL.
- (e) is false: Python 3.13 added an optional, experimental free-threaded build (PEP 703), but the default build still has the GIL (verify latest status).

**Concept:** Use threads (or asyncio) for I/O-bound work and processes for CPU-bound work in CPython.
</details>

---

## C++

### Q23. What is printed?

```cpp
#include <iostream>
using namespace std;
struct Base {
    void f() { cout << "Bf "; }
    virtual void g() { cout << "Bg "; }
    virtual ~Base() { cout << "~B "; }
};
struct Derived : Base {
    void f() { cout << "Df "; }
    void g() override { cout << "Dg "; }
    ~Derived() { cout << "~D "; }
};
int main() {
    Base* p = new Derived();
    p->f(); p->g();
    delete p;
}
```
(a) Df Dg ~D ~B (b) Bf Dg ~D ~B (c) Bf Bg ~B (d) Bf Dg ~B (e) Df Dg ~B ~D

<details><summary>Solution</summary>

**Answer: (b)**
- `f()` is not virtual, so it is bound at compile time to the pointer type and prints `Bf`.
- `g()` is virtual, so it is dispatched through the vtable to `Dg`.
- The destructor is virtual, so `delete p` runs `~Derived` first and then `~Base`.

Option (d) is what happens when `~Base` is not virtual. Deleting through a base pointer in that case is undefined behaviour and usually skips `~D`.
**Concept:** Make the destructor of a polymorphic base class virtual.
</details>

### Q24. What is printed?

```cpp
#include <iostream>
using namespace std;
struct A { A() { cout << "A "; } ~A() { cout << "~A "; } };
struct B { B() { cout << "B "; } ~B() { cout << "~B "; } };
struct C : A {
    B b;
    C() { cout << "C "; }
    ~C() { cout << "~C "; }
};
int main() { C c; }
```
(a) C B A ~A ~B ~C (b) B A C ~C ~A ~B (c) A B C ~C ~B ~A (d) A B C ~A ~B ~C (e) A C B ~B ~C ~A

<details><summary>Solution</summary>

**Answer: (c)**
Construction order is:
1. Base classes.
2. Data members, in declaration order.
3. The constructor body.

Destruction runs in exactly the reverse order. Option (d) wrongly destroys objects in the same order they were built.
**Concept:** C++ objects are destroyed in reverse order of construction (LIFO).
</details>

### Q25. What is printed?

```cpp
#include <iostream>
using namespace std;
struct Base {
    Base() { show(); }
    virtual void show() { cout << "Base "; }
    virtual ~Base() {}
};
struct Derived : Base {
    Derived() { show(); }
    void show() override { cout << "Derived "; }
};
int main() { Derived d; }
```
(a) Derived Derived (b) Base Base (c) Derived Base (d) Compile-time error (e) Base Derived

<details><summary>Solution</summary>

**Answer: (e)**
While `Base`'s constructor runs, the object's dynamic type is still `Base`, so a virtual call goes to `Base::show`. After `Derived`'s constructor starts, the call goes to `Derived::show`. Option (a) is how **Java** behaves: Java dispatches virtually even inside a superclass constructor, which can expose uninitialised subclass fields.
**Concept:** In C++, virtual calls inside constructors and destructors don't reach more-derived overrides.
</details>

---

## Answer key

| Q | Ans | Q | Ans | Q | Ans | Q | Ans | Q | Ans |
|---|---|---|---|---|---|---|---|---|---|
| 1 | c | 6 | d | 11 | d | 16 | e | 21 | e |
| 2 | b | 7 | b | 12 | d | 17 | a | 22 | a |
| 3 | d | 8 | c | 13 | a | 18 | c | 23 | b |
| 4 | e | 9 | e | 14 | b | 19 | b | 24 | c |
| 5 | a | 10 | a | 15 | c | 20 | d | 25 | e |

Score = correct × 1.5 − wrong × 0.375 (75 marks ÷ 50 questions = 1.5 per question).
