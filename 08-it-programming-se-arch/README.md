# 08 · IT: Programming, Software Engineering, Computer Architecture

← [Book home](../README.md) · Phase II Paper III (objective IT): 50 MCQs, 60 min, 75 marks, ¼ negative marking

## Practice sets (do these first)

| Set | Questions | Time |
|---|---|---|
| [programming.md](programming.md): C, Java, Python and C++ code output | 25 | ≤ 29 min |
| [se.md](se.md): software engineering | 20 | ≤ 23 min |
| [architecture.md](architecture.md): computer architecture | 15 | ≤ 18 min |

Read the matching section below only when a set exposes a weak spot. Log every miss in the [mistake log](../mistake-log.md).

---

## 1. Programming: output-prediction traps

### C

| Trap | Rule | Example |
|---|---|---|
| `*p++` | Postfix binds tighter: `*(p++)`. It reads the value, then moves the pointer. | `(*p)++` increments the value instead. |
| `++*p` | Same as `++(*p)`. | Increments the value pointed to. |
| Pointer arithmetic | `p + 1` moves by `sizeof(*p)` bytes. | `int *p`: `p + 1` is 4 bytes ahead with a 4-byte `int`. |
| Arrays vs pointers | `a[i]` ≡ `*(a + i)` ≡ `i[a]`. An array name decays to a pointer, except with `sizeof` and `&`. | `sizeof(arr)` is the whole array; `sizeof(ptr)` is 4 or 8. |
| `sizeof` | Compile-time. **Its operand is not evaluated.** | `sizeof(i++)` leaves `i` unchanged. |
| Strings | `sizeof("abc")` = 4 (counts `'\0'`); `strlen` = 3. | `char s[] = "SIDBI"` → `sizeof(s)` = 6. |
| `static` local | Initialised once and keeps its value between calls. | A counter inside a function. |
| `static` global or function | Internal linkage: visible only in that file. | — |
| Precedence | Arithmetic > shift > relational > equality > `&` > `^` > `\|` > `&&` > `\|\|` > `?:` > assignment > `,` | `a & b == 3` → `a & (b == 3)`; `a >> 1 + 1` → `a >> 2` |
| Short-circuit | `&&` stops at 0; `\|\|` stops at non-zero. | A side effect on the right may never run. |
| Integer division | `7/2` = 3. `-7/2` = −3 (truncation since C99). `-7 % 2` = −1 (sign of the dividend). | `5/2*2.0` = 4.0 |
| Macros | Plain text substitution. | `#define SQ(x) x*x` → `SQ(a+1)` = `a+1*a+1` |
| `switch` | Falls through without `break`. | — |
| `char` overflow | Whether plain `char` is signed is implementation-defined; signed overflow is undefined behaviour. | Avoid these in exam answers. |
| Undefined behaviour | `i = i++ + ++i;` and `printf("%d %d", i++, i++)` | If an option says "undefined" or "compiler-dependent", it is correct for these. |

Storage classes:

| Class | Scope | Lifetime | Default value |
|---|---|---|---|
| `auto` | Block | Block | Garbage |
| `register` | Block | Block | Garbage (you cannot take its address) |
| `static` | Block or file | Program | 0 |
| `extern` | Global | Program | 0 |

### Java

- **String pool:** literals and compile-time constants are interned. `new String("x")` always creates a new object. `s1 + s2` with non-final variables is built at runtime, so it is a new object. Use `equals()` for content and `==` only for references.
- **Strings are immutable.** `StringBuilder` is mutable and not synchronised. `StringBuffer` is mutable and synchronised.
- **Integer cache:** autoboxing caches −128 to 127, so `Integer a = 127, b = 127; a == b` is true but the same test with 128 is false.
- **Overloading vs overriding:**

| Point | Overloading | Overriding |
|---|---|---|
| Resolved at | Compile time (static) | Runtime (dynamic dispatch) |
| Signature | Different parameters | Same signature; covariant return allowed |
| Access | Any | Cannot be more restrictive |
| `static`, `private`, `final` methods | Can be overloaded | Cannot be overridden (`static` methods are hidden) |
| Exceptions | Any | Cannot throw broader checked exceptions |

- **Overload resolution:** exact match or widening first, then boxing, then varargs. Widening beats boxing.
- **Fields and static methods use the reference type.** Only instance methods are polymorphic.
- **Initialisation order:** static blocks (once, on first use of the class) → instance blocks → constructor body. In a parent–child pair: parent static → child static → parent instance and constructor → child instance and constructor.
- **Exceptions:** `Throwable` has two subclasses, `Error` and `Exception`.
  - `Error`: for example `StackOverflowError` and `OutOfMemoryError`.
  - Checked exceptions: `IOException`, `SQLException` and other non-runtime `Exception`s.
  - Unchecked exceptions: `RuntimeException` and its subclasses, such as `NullPointerException`, `ArithmeticException` and `ArrayIndexOutOfBoundsException`.
  - Catch blocks must go from subclass to superclass. Putting a superclass first makes the later block unreachable, which is a compile error.
  - `finally` always runs, except after `System.exit`. A `return` in `finally` overrides earlier returns.
  - Try-with-resources needs `AutoCloseable`.
- **`final`:**
  - A `final` variable can be assigned only once.
  - A `final` method cannot be overridden.
  - A `final` class cannot be extended, for example `String`.
  - A `static final` field is a constant.
- **Pass-by-value always.** Object references are copied, so mutation is visible to the caller but reassignment is not.
- **Collections:**

| Collection | Order | Duplicates | Null | Implementation | Notes |
|---|---|---|---|---|---|
| `ArrayList` | Index | Yes | Yes | Resizable array | Random access O(1); insert in the middle O(n) |
| `LinkedList` | Index | Yes | Yes | Doubly linked list | — |
| `HashSet` | None | No | One | Backed by `HashMap` | — |
| `LinkedHashSet` | Insertion | No | — | — | — |
| `TreeSet` | Sorted | No | No null with natural ordering | Red-black tree | O(log n) |
| `HashMap` | None | One null key | Yes | Array + list / tree buckets | Treeify threshold 8; default capacity 16; load factor 0.75 |
| `Hashtable` | — | No null key | No null values | — | Synchronised, legacy |
| `ConcurrentHashMap` | — | — | No nulls | — | Thread-safe without locking the whole map |

  - `List.remove(int)` removes by index and `remove(Object)` removes by value.
  - Fail-fast iterators throw `ConcurrentModificationException`.
  - `Comparable.compareTo` defines the natural order; a `Comparator` defines a custom one.
- **JVM memory:**

| Area | Contents |
|---|---|
| Heap (shared) | Objects. Young generation (Eden plus survivor spaces) and old generation; GC runs here. |
| Stack (per thread) | Frames and local variables. Overflow throws `StackOverflowError`. |
| Metaspace (Java 8+, native memory) | Class metadata. It replaced PermGen. |
| PC register and native method stack (per thread) | — |

  - The string pool has lived on the heap since Java 7.
- **Integer arithmetic:** `int` overflow wraps silently. `'a' + 1` = 98. `"" + 1 + 2` = `"12"` but `1 + 2 + ""` = `"3"`. `5 / 0` throws `ArithmeticException`, while `5.0 / 0` = `Infinity`.
- **Interfaces (Java 8+)** can have `default` and `static` methods. Java 9+ also allows `private` methods.

### Python

| Trap | Rule |
|---|---|
| Mutable default argument | Evaluated **once**, when `def` runs. Use `None` and create the object inside the function. |
| `//` and `%` | Floor towards −∞: `-7 // 2` = −4 and `-7 % 3` = 2, because `%` takes the divisor's sign. |
| `/` | Always returns a `float`: `4 / 2` = `2.0`. |
| `round()` | Banker's rounding: `round(2.5)` = 2 and `round(3.5)` = 4. |
| Slicing | `s[start:stop:step]` excludes `stop`, never raises `IndexError` and `s[::-1]` reverses. |
| `[[0] * 2] * 3` | Three references to **one** inner list. |
| `is` vs `==` | `is` compares identity and `==` compares equality. Small ints (−5 to 256) are cached, which is an implementation detail. |
| Late binding | Lambdas in a loop capture the variable, not its value. Freeze the value with `lambda i=i:`. |
| Comprehension order | `[x for row in m for x in row]` runs the outer loop first. |
| Immutable vs mutable | Immutable: `int`, `float`, `str`, `tuple`, `frozenset`. Mutable: `list`, `dict`, `set`. A tuple can hold a mutable list. |
| `a += [x]` vs `a = a + [x]` | `+=` mutates the list in place, which affects aliases. `+` creates a new list. |
| Truthiness | `0`, `0.0`, `''`, `[]`, `{}`, `set()` and `None` are falsy. |
| `and` / `or` | Return an **operand**, not `bool`: `0 or 'x'` → `'x'` and `3 and 0` → 0. |
| GIL | One thread runs bytecode at a time in CPython. Use threads for I/O-bound work and `multiprocessing` for CPU-bound work. An optional free-threaded build exists from 3.13 (verify latest). |
| Scope | LEGB: Local → Enclosing → Global → Built-in. Use `global` or `nonlocal` to rebind an outer variable. |

### C++

- **`virtual`:** dispatch goes through the vtable (one per class) using the vptr (one per object). A non-virtual method binds statically to the pointer or reference type.
- **Pure virtual:** `virtual void f() = 0;` makes the class abstract, so it cannot be instantiated.
- **Virtual destructor:** a polymorphic base must have one. Otherwise `delete basePtr` is undefined behaviour and the derived destructor is usually skipped.
- **Construction order:** virtual bases → base classes → members (in declaration order, not initialiser-list order) → constructor body. Destruction runs in exactly the reverse order.
- **Virtual calls inside constructors and destructors** resolve to the class currently being built. Java behaves differently and dispatches to the subclass.
- **Special members:** default constructor, copy constructor `T(const T&)`, copy assignment, move constructor `T(T&&)`, move assignment and destructor. The Rule of 3/5/0 says that if you define one, you probably need all of them.
- **Constructors:** a constructor cannot be virtual; a destructor can. The copy constructor must take a reference, because taking by value would recurse infinitely.
- **Slicing:** passing a `Derived` object by value as `Base` cuts off the derived part.
- **Diamond problem:** solved with `virtual` inheritance.
- **`struct` vs `class`:** members are public by default in a `struct` and private in a `class`.
- **Friend:** a friend function can access private members, and friendship is not inherited.
- **Overloading:** `::`, `.`, `.*`, `?:` and `sizeof` cannot be overloaded.

### OOP principles

| Principle | Meaning | How it is achieved |
|---|---|---|
| Encapsulation | Bundle data with methods and hide internal state. | `private` fields with getters and setters |
| Abstraction | Expose *what*, hide *how*. | Abstract classes and interfaces |
| Inheritance | "Is-a" reuse. | `extends` / `:`. Java has single class inheritance and multiple interface inheritance. |
| Polymorphism | One interface, many forms. | Compile-time: overloading (and operator overloading in C++). Runtime: overriding. |

- **SOLID:**
  - Single responsibility.
  - Open/closed: open for extension, closed for modification.
  - Liskov substitution: a subtype can replace its base type.
  - Interface segregation.
  - Dependency inversion: depend on abstractions.
- **Association types:** association (uses-a) → aggregation (has-a, independent lifetime) → composition (owns-a, shared lifetime).

---

## 2. Software engineering

### SDLC models

| Model | Use when | Key point |
|---|---|---|
| Waterfall | Requirements are stable and well understood. | Sequential; late testing; costly to change. |
| V-model | Safety-critical systems with stable requirements. | Each development phase pairs with a test level: requirements ↔ acceptance, system spec ↔ system test, architecture ↔ integration, module design ↔ unit. |
| Incremental | Core features are needed early. | Delivers in increments. |
| Prototype | Requirements are unclear. | A throwaway or evolutionary model clarifies them. |
| Spiral (Boehm) | Large, high-risk projects. | Risk analysis in every loop. Quadrants: objectives → risk analysis → develop and test → plan. |
| RAD | Short deadlines and modular systems. | Timeboxes of about 60–90 days; heavy user involvement. |
| Agile (Scrum, XP, Kanban) | Requirements change. | Iterative; working software; customer collaboration. |

- **Agile Manifesto (2001):** 4 values, 12 principles.
  - Individuals and interactions over processes and tools.
  - Working software over comprehensive documentation.
  - Customer collaboration over contract negotiation.
  - Responding to change over following a plan.
- **Scrum (Scrum Guide 2020):**
  - 3 accountabilities: Product Owner (owns the backlog), Scrum Master (coach) and Developers.
  - 5 events: the Sprint (≤ 1 month), Sprint Planning, the Daily Scrum (15 minutes), Sprint Review and Sprint Retrospective.
  - 3 artifacts, each with a commitment: Product Backlog (Product Goal), Sprint Backlog (Sprint Goal) and Increment (Definition of Done).
- **XP:** pair programming, TDD, continuous integration, small releases and refactoring.
- **Kanban:** visual board, WIP limits and continuous flow, with no fixed sprints.

### Requirements

- **Functional requirements** describe what the system does. **Non-functional requirements** are quality attributes: performance, security, availability, usability, portability and maintainability.
- **Process:** elicitation (interviews, JAD sessions, workshops, prototyping) → analysis → specification (SRS: IEEE 830 / ISO/IEC/IEEE 29148) → validation (reviews, prototypes) → management (traceability matrix).
- **A good SRS** is correct, unambiguous, complete, consistent, verifiable, modifiable and traceable.

### Design quality

- **Cohesion**, from best to worst: functional > sequential > communicational > procedural > temporal > logical > coincidental.
- **Coupling**, from best to worst: data < stamp < control < external < common < content.
- **Goal:** high cohesion and low coupling.

### Testing

| Aspect | Black-box | White-box |
|---|---|---|
| Based on | Specification | Code structure |
| Techniques | Equivalence partitioning, BVA, decision table, state transition, cause–effect graph, use-case testing | Statement, branch, condition, MC/DC and path coverage; basis-path testing; data-flow testing; loop testing |
| Done by | Testers | Developers |

- **Boundary value analysis** for n variables under the single-fault assumption:
  - Normal BVA: **4n + 1** test cases (min, min+, nom, max−, max).
  - Robust BVA: **6n + 1** test cases (adds min− and max+).
  - Worst-case BVA: **5ⁿ** test cases.
- **Equivalence partitioning:** one test per class. A single range gives 3 classes: below, valid and above.
- **Cyclomatic complexity:** V(G) = E − N + 2P = number of predicates + 1 = number of regions. It is the number of independent paths, and so the minimum number of tests for basis-path coverage. A value of 10 or more is a common warning threshold.
- **Coverage strength:** path ⊇ MC/DC ⊇ branch ⊇ statement.
- **Test levels:** unit → integration → system → acceptance (alpha testing at the developer's site, beta testing at the user's site).
  - Integration approaches: top-down uses **stubs**; bottom-up uses **drivers**; sandwich uses both; big-bang uses neither.
- **Other test types:**

| Type | Purpose |
|---|---|
| Regression | Re-tests after a change. |
| Smoke | Broad, shallow check that the build is stable. |
| Sanity | Narrow check after a fix. |
| Load / stress / soak | Performance at expected load / beyond capacity / over a long time. |
| Mutation | Measures how good the test suite is. |
| Static (reviews, inspections, walkthroughs) | Finds defects without executing code. |

- **Verification vs validation:** verification asks "are we building the product right?" (reviews). Validation asks "are we building the right product?" (testing against user needs).

### Estimation

- **Basic COCOMO:** effort E = a·(KLOC)ᵇ person-months; development time D = c·Eᵈ months; average team size = E/D.

| Mode | a | b | c | d | Typical project |
|---|---|---|---|---|---|
| Organic | 2.4 | 1.05 | 2.5 | 0.38 | Small team, familiar problem |
| Semi-detached | 3.0 | 1.12 | 2.5 | 0.35 | Mixed |
| Embedded | 3.6 | 1.20 | 2.5 | 0.32 | Tight hardware or regulatory constraints |

  - Intermediate COCOMO adds an EAF built from 15 cost drivers.
  - COCOMO II uses application composition, early design and post-architecture models.
- **Function points (Albrecht / IFPUG):**
  - Five components, with low/average/high weights: EI 3/4/6, EO 4/5/7, EQ 3/4/6, ILF 7/10/15, EIF 5/7/10.
  - FP = UFP × VAF, where VAF = 0.65 + 0.01 × ΣFᵢ. The 14 GSCs are each rated 0–5, so the VAF ranges from 0.65 to 1.35.
  - FP measures size independently of the programming language.

### Reliability and quality

- MTBF = MTTF + MTTR.
- Availability = MTTF / (MTTF + MTTR).
- R(t) = e^(−λt), and MTTF = 1/λ.
- **Defect removal efficiency:** DRE = defects found before release / total defects. For example, 180 / (180 + 20) = 90%.
- **Defect density** = defects per KLOC.
- **CMMI maturity levels:** 1 Initial, 2 Managed, 3 Defined, 4 Quantitatively Managed, 5 Optimising.
- **Maintenance types:** corrective (fix bugs), adaptive (fit a new environment), perfective (new features or better performance; the largest share of effort) and preventive (refactoring).
- **Lehman's laws:** continuing change and increasing complexity.

### DevOps and CI/CD

- **CI** (continuous integration): frequent merges, each with an automated build and tests.
- **Continuous delivery:** every change is releasable, but the production release is manual.
- **Continuous deployment:** every change that passes the pipeline is released to production automatically.
- **Practices:** infrastructure as code (Terraform, Ansible), containers (Docker), orchestration (Kubernetes), monitoring, and shift-left testing and security (DevSecOps).
- **Release strategies:** blue-green (two environments, switch traffic), canary (a small share of users first), rolling, and feature flags.
- **DORA metrics:** deployment frequency, lead time for changes, change failure rate, and time to restore service.
- **Version control (Git):** `merge` keeps history and `rebase` rewrites it. Branching models include trunk-based development and GitFlow.

### UML 2.x: 14 diagrams

| Structural (7) | Behavioural (7) |
|---|---|
| Class, Object, Component, Deployment, Package, Composite structure, Profile | Use case, Activity, State machine, and the 4 interaction diagrams: Sequence, Communication, Timing, Interaction overview |

- **Sequence diagram:** time-ordered messages between lifelines.
- **Activity diagram:** workflow, with fork/join for parallel flows.
- **State machine diagram:** object states and transitions.
- **Use case relationships:**
  - `<<include>>`: mandatory common behaviour; the arrow points from the base to the included use case.
  - `<<extend>>`: optional behaviour; the arrow points from the extension to the base.
- **Class relationships:**
  - Association: a plain line.
  - Aggregation: hollow ◇.
  - Composition: filled ◆.
  - Generalisation: hollow △.
  - Realisation: a dashed line with △.
  - Dependency: a dashed arrow.

---

## 3. Computer architecture

### Number systems

- **Converting between bases:** Binary ↔ octal uses 3-bit groups; binary ↔ hex uses 4-bit groups. To convert decimal to base b, divide repeatedly for the integer part and multiply repeatedly for the fraction.
- **Signed integers in n bits:**
  - Sign-magnitude and one's complement range from −(2ⁿ⁻¹ − 1) to +(2ⁿ⁻¹ − 1) and have two zeros.
  - Two's complement ranges from −2ⁿ⁻¹ to 2ⁿ⁻¹ − 1. To negate, invert all bits and add 1.
- **Overflow in two's-complement addition** happens when the carry into the MSB differs from the carry out of the MSB. Equivalently, two operands with the same sign produce a result with the opposite sign.
- **IEEE 754 formats:**

| Format | Sign | Exponent | Mantissa | Bias |
|---|---|---|---|---|
| Single precision | 1 bit | 8 bits | 23 bits | 127 |
| Double precision | 1 bit | 11 bits | 52 bits | 1023 |

- **Other codes:**
  - BCD: 4 bits per decimal digit.
  - Gray code: consecutive values differ in one bit. Binary to Gray: g = b ⊕ (b >> 1).
  - Excess-3: BCD + 3.

### Boolean algebra and K-maps

- **De Morgan's laws:** (AB)′ = A′ + B′ and (A + B)′ = A′B′.
- **Absorption:** A + AB = A and A(A + B) = A.
- **Other identities:** A + A′B = A + B. The consensus theorem: AB + A′C + BC = AB + A′C.
- **Universal gates:** NAND and NOR can each build any circuit.
  - NOT from NAND takes 1 gate, AND takes 2, OR takes 3 and XOR takes 4.
- **K-maps:**
  - Use Gray-code ordering (00, 01, 11, 10).
  - Groups must be of size 1, 2, 4, 8 and so on. Make them as large as possible; edges wrap around and groups may overlap.
  - Don't-care cells (X) can be used to make groups larger.
  - SOP groups 1s and POS groups 0s.

### Combinational and sequential logic

- **Combinational circuits:**
  - Half adder: S = A ⊕ B and C = AB.
  - Full adder: S = A ⊕ B ⊕ Cin and Cout = AB + Cin(A ⊕ B).
  - A MUX with 2ⁿ inputs needs n select lines. A decoder maps n inputs to 2ⁿ outputs.
- **Flip-flops:**

| Flip-flop | Characteristic equation | Notes |
|---|---|---|
| SR | Q⁺ = S + R′Q | S = R = 1 is invalid. |
| JK | Q⁺ = JQ′ + K′Q | 00 hold, 01 reset, 10 set, 11 toggle. |
| D | Q⁺ = D | — |
| T | Q⁺ = T ⊕ Q | Equivalent to JK with J = K. |

  - **Race-around condition:** a level-triggered JK flip-flop with J = K = 1 can toggle repeatedly during one clock pulse. Master–slave or edge-triggered designs fix this.
- **Counters:** a ripple counter is asynchronous and accumulates delay; a synchronous counter uses a common clock.
  - A mod-N counter needs ⌈log₂ N⌉ flip-flops.
  - A ring counter with n flip-flops has n states; a Johnson counter has 2n.

### Instruction set and addressing

- **Instruction formats:** zero-address (stack machine), one-address (accumulator), two-address and three-address.
  - Field width = ⌈log₂ choices⌉. The opcode, register fields and immediate field must add up to the instruction length.
  - Expanding opcodes: count the free bit patterns left over at each level.
- **Addressing modes:**

| Mode | Operand or effective address (EA) | Typical use |
|---|---|---|
| Immediate | Operand is in the instruction | — |
| Direct | EA = A | — |
| Indirect | EA = M[A] | Pointers |
| Register | Operand = R | — |
| Register indirect | EA = R | — |
| Indexed | EA = A + R_index | Arrays |
| Base | EA = R_base + offset | Relocation |
| PC-relative | EA = PC + offset | Branches |
| Autoincrement / autodecrement | — | Stacks, arrays |

### Pipelining

- **Ideal speedup** for k stages and n instructions: S = nk / (k + n − 1). This approaches k as n → ∞. Efficiency = S/k.
- **Unequal stages:** cycle time = max(stage delay) + latch delay. The non-pipelined time is the sum of all stage delays.
- **Hazards:**

| Hazard | Cause | Fixes |
|---|---|---|
| Structural | Resource conflict | Duplicate resources; separate instruction and data caches (Harvard) |
| Data RAW | True dependence | Forwarding; stalls (a load-use hazard needs 1 stall even with forwarding) |
| Data WAR / WAW | Name dependences | Register renaming |
| Control | Branches | Branch prediction, delayed branch, flushing |

- **With stalls:** speedup = k / (1 + stall cycles per instruction), assuming ideal CPI = 1.
- **Amdahl's law:** S = 1 / ((1 − f) + f/s). For example, f = 0.4 and s = 10 give 1.5625.
- **CPU time** = IC × CPI × clock cycle time. MIPS = clock rate / (CPI × 10⁶).

### Cache and memory

- **Memory hierarchy:** registers → L1 → L2 → L3 (SRAM) → main memory (DRAM) → SSD → HDD → tape. Speed and cost per bit fall down the list; capacity rises.
- **Locality:** temporal means the same item is used again soon; spatial means nearby items are used soon.
- **Average access time:**
  - Hierarchical: Tavg = Tc + (1 − h)Tm.
  - Simultaneous: Tavg = hTc + (1 − h)Tm.
  - Two-level cache: Tavg = T₁ + m₁(T₂ + m₂Tm).
- **Mapping:**
  - Direct-mapped: line = block mod lines. Address fields are tag | index | offset.
  - k-way set-associative: set = block mod (lines / k). The tag grows by log₂ k bits.
  - Fully associative: there is no index; the tag is everything except the offset.
  - Offset = log₂(block size), index = log₂(lines or sets), tag = remaining bits.
- **Replacement:** LRU, FIFO, random or LFU.
- **Write policies:**
  - Write-through: memory is always updated, usually through a write buffer.
  - Write-back: a dirty bit marks changed lines, and memory is updated when the line is evicted.
  - On a miss, write-allocate loads the block before writing; no-write-allocate writes straight to memory.
- **Miss types (the 3 Cs):** compulsory, capacity and conflict.
- **Memory types:** SRAM uses flip-flops, is fast and serves as cache. DRAM uses capacitors, needs refresh and serves as main memory. ROM types: PROM, EPROM (erased with UV light), EEPROM and flash.
- **Virtual memory:** a page table maps virtual pages to frames, and the TLB caches these translations.
  - Effective access time with a TLB = h(t + m) + (1 − h)(t + 2m) for a single-level page table, where t is the TLB lookup time and m is the memory access time.

### I/O

- **Programmed I/O:** the CPU polls the device, which wastes CPU time.
- **Interrupt-driven I/O:** the device interrupts the CPU, which runs the ISR.
  - Vectored interrupts: the device supplies the ISR address.
  - Priority can be set by daisy chaining (serial) or by a priority encoder (parallel).
  - Maskable interrupts can be disabled; non-maskable interrupts (NMI) cannot.
- **DMA:** the DMA controller moves whole blocks between the device and memory, and the CPU only starts the transfer and receives the completion interrupt.
  - Burst mode: the controller holds the bus for the whole block.
  - Cycle stealing: one word at a time.
  - Transparent mode: the controller uses the bus only when the CPU is idle.
  - Bus handshake: HOLD / HLDA.
- **I/O addressing:** memory-mapped I/O uses ordinary memory instructions; isolated I/O uses separate IN/OUT instructions.
- **Bus arbitration:** daisy chain, polling or independent request lines.

### RISC vs CISC

| Feature | RISC (ARM, RISC-V, MIPS) | CISC (x86) |
|---|---|---|
| Instructions | Few and simple, fixed length | Many and complex, variable length |
| Addressing modes | Few | Many |
| Memory access | Load/store only | Memory operands allowed in many instructions |
| Registers | Many | Fewer |
| Control unit | Hardwired | Microprogrammed |
| CPI | About 1, pipeline-friendly | More than 1 |
| Code size | Larger | Smaller |
| Complexity sits in | The compiler | The hardware |

- **Von Neumann vs Harvard:** a von Neumann machine shares one memory and bus for instructions and data, which creates the von Neumann bottleneck. A Harvard machine uses separate memories, and modern CPUs use split L1 caches.
- **Flynn's taxonomy:** SISD, SIMD (GPUs and vector units), MISD (rare) and MIMD (multicore processors).
