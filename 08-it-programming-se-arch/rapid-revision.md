# SIDBI Grade A IT · Programming, software engineering and architecture

[Last look](../rapid-revision.md) · [Chapter](README.md)

**15-minute core + 5 optional minutes** for revision, not exam timing. These syllabus priorities reflect your [mistake log](../mistake-log.md), not guaranteed questions. Cover the last column and predict each result.

## 00:00–04:00 · Programming

For C, draw `p → a[0]`. Start with `int a[]={5,10}; int *p=a;`.

| Cue | Rule | Quick trace |
|---|---|---|
| C pointers | `*p++` means `*(p++)`: move the pointer. `(*p)++` changes the value. | In sequence: `*p++` gives 5, `(*p)++` gives 10, `++*p` gives 12. Now `a[1]=12`. |
| Bitwise AND | Keep shared 1s: `110 & 011 = 010`. Equality binds before `&`. | `6 & 3 == 3` means `6 & 1` → 0. But `(6 & 3)==2` → 1. |
| Strings and size | `strlen` stops before `'\0'`; `sizeof` counts the whole array here. | `char s[]="SIDBI";` → 5 vs 6 bytes. For `int i`, `sizeof(i++)` leaves `i` unchanged. |
| State and side effects | A static local persists. Unsequenced writes to the same scalar in C are undefined. | `static int n; return ++n;` → 1, then 2. **Don't trace** `i++ + ++i`. |
| Java dispatch | Declared types select overloads, fields and static methods. The object selects an instance override. | `Base b=new Child();` → hidden `b.x` from Base; overridden `b.show()` from Child. |
| Java initialisation | Static block once; instance block before constructor body per object. | First two objects: `S I C I C`. Recursion can throw `StackOverflowError`, an `Error` missed by `catch(Exception e)`. |
| Java arguments | Pass by value copies references. Compare boxed `Integer` values with `equals`. | `a[0]=9` affects the caller's array; rebinding parameter `a` doesn't replace it. |
| Python | Default `bucket=[]` is created at definition. Slices exclude the stop. | Append 1 then 2 in separate default calls: both references show `[1,2]`. `"SIDBI2026"[::-2]` → indices 8,6,4,2,0 → `60IDS`. |
| Python closures | Call after the loop: `lambda: i` reads the final binding; `lambda i=i: i` saves each value. | For `range(3)` → `[2,2,2]` vs `[0,1,2]`. |
| C++ | Through `Base*` to Derived: nonvirtual → Base, overridden virtual → Derived. Inside Base construction, dispatch on `this` stops at Base. | Build base → members in declaration order → derived constructor body. Destroy in reverse. For polymorphic deletion, make `~Base()` virtual. |

**OOP in one account:** private balance changed through validated methods = encapsulation. A `pay()` interface hides the steps = abstraction. Savings account **is an** account = inheritance. Same `pay()` call, different implementations = polymorphism. Overloading changes parameters; overriding replaces an inherited implementation.

## 04:00–09:00 · Software engineering

| Cue | Rule | Worked check |
|---|---|---|
| Cyclomatic complexity | `V = edges − nodes + 2P`. P counts connected components, not decisions. | One connected graph: `17−13+2×1 = 6` independent paths. |
| Equivalence partitions | Pick one representative per class. | Whole months 6–24: below, valid, above → try 5, 12, 25. |
| Boundary values | Vary one input around a shared nominal case: min, min+1, max−1, max. Robust adds min−1 and max+1. | Three inputs: normal `4n+1=13`; robust `6n+1=19`. Worst-case combines all values: `5ⁿ=125`; robust worst-case `7ⁿ=343`. |
| Coverage | Full branch coverage subsumes statement coverage in the usual control-flow model. | `if (x>0) y=1;` with `x=1` executes every statement but misses false. |
| Change tests | Confirmation checks the fix; regression checks for side effects. | Recheck a fee bug vs rerun refund tests. |
| Availability | `MTTF / (MTTF + MTTR)` | 480 hours up, 20 repairing → `480/500 = 96%`. |
| Basic COCOMO | Effort `E = a × KLOCᵇ` person-months. Organic `(a,b)=(2.4,1.05)`, semi-detached `(3,1.12)`, embedded `(3.6,1.20)`. | Organic 32 KLOC: `2.4 × 32^1.05 ≈ 91.3` person-months. Duration `2.5 × E^0.38 ≈ 13.9` months. |
| Function points | Average EI/EO/EQ/ILF/EIF weights: 4/5/4/10/7. `UFP = Σ(count × weight)`. | Counts 10/8/6/4/2 → `40+40+24+40+14 = 158`. Rating sum 42 → adjusted FP `158 × (0.65+0.01×42) = 169.06`. |

- **SDLC:** stable requirements → waterfall; repeated risk analysis → spiral; changing needs → Agile. V-model: user requirements ↔ acceptance, system specification ↔ system test, architecture ↔ integration, module design ↔ unit.
- **Testing:** top-down replaces missing lower modules with stubs; bottom-up needs drivers to call them. Smoke asks whether the build is usable. Load tests expected demand; stress pushes beyond it; soak runs for a long time. Verification checks the specification; validation checks user needs.
- **Design:** high cohesion within, low coupling between modules. Grouped only at startup → temporal cohesion. Flag directing another module's logic → control coupling.
- **UML:** activity (workflow) and sequence (messages) are behavioural. Class, object, component and deployment are structural.
- **Maintenance:** bug → corrective; new runtime → adaptive; faster reports → perfective; refactoring to avert future faults → preventive.

## 09:00–15:00 · Computer architecture

| Cue | Rule | Worked check |
|---|---|---|
| Hex → octal | Four bits per hex digit; regroup integers from the right in threes. | `2AF₁₆ → 0010 1010 1111 → 001 010 101 111 → 1257₈`. |
| Two's complement | Invert within the specified width, then add 1. | 8-bit −45: `00101101 → 11010010 → 11010011` = `0xD3`. |
| K-map | Group 1s in large power-of-two rectangles; wrap and overlap allowed. Keep unchanged bits. | For ABC, minterms 0,2,4,6 give C′; 4,5 give AB′. Result: `C′ + AB′`. |
| JK flip-flop | 00 hold, 01 reset, 10 set, 11 toggle. | From Q=0, edges `10 11 00 11` → `1 0 0 1`. |
| Addressing | Immediate, direct, indirect operands: `A`, `M[A]`, `M[M[A]]`. | `A=500, M[500]=800, M[800]=1200` → 500, 800, 1200 respectively. |
| Instruction bits | Each fixed field needs `⌈log₂(choices)⌉` bits. | 50 operations need 6; two registers from 32 need 5 each. Immediate: `32−6−10 = 16` bits. |
| Cache mapping | Lines = data bytes/block bytes. Sets = lines/ways. Set = block number mod sets. | 32 KiB, 64-byte blocks, four ways → 512 lines, 128 sets. Block 173 → set 45. |
| Byte addresses | Offset = log₂(block bytes); index = log₂(sets); tag takes remaining bits. | Above, 32-bit addresses → tag/index/offset `19/7/6`. Direct-mapped instead → `17/9/6`. |
| Sequential lookups | Average time = hit time + miss rate × extra penalty. Local misses count only arrivals. | L1 2 ns (20% miss), L2 5 ns (10% miss), memory 100 ns: `2+0.20×(5+0.10×100) = 5 ns`. |
| Ideal pipeline | Empty, no stalls: `k+n−1` cycles. Equal stages, no overhead: speedup `nk/(k+n−1)`. | 5 stages, 100 instructions → 104 cycles; `500/104 ≈ 4.81×`. |
| Unequal stages | Clock = slowest stage + latch delay. Speedup = old time/new time. | Stages 2,4,3,2 ns; latch 1 ns. Nine instructions: `12×5 = 60 ns` vs `9×11 = 99 ns` serial → `1.65×`. |
| Amdahl's law | Speed up fraction `f` of original runtime by `s`: overall `1/((1−f)+f/s)`. | Double the speed of 60% of the work → `1/(0.4+0.6/2) ≈ 1.43×`. |

- **Hazards:** RAW needs a prior result → forward or stall. WAR/WAW → rename registers.
- **Memory:** write-through updates the next level on every write; write-back delays it until a dirty line is evicted or flushed. CPU seconds = instructions × cycles per instruction ÷ clock Hz.
- **Bits:** signed n-bit two's complement runs from `−2^(n−1)` to `2^(n−1)−1`. IEEE 754 single: sign/exponent/fraction `1/8/23`, bias 127. MUX selects one input; flip-flop stores one bit. NAND and NOR are each universal.
- **DMA:** cycle stealing takes one word per bus grant; burst takes a block; transparent uses idle bus time.
- **Typical designs:** RISC favours simple load/store instructions; CISC offers richer addressing modes.

**Quick check:** with 64-byte blocks, which field stays unchanged if you double the number of sets?

<details><summary>Answer</summary>

The **offset** stays at six bits. The index gains one bit; for a fixed address width the tag loses one.

</details>

## 15:00–20:00 · Optional recall

One minute each, notes covered.

1. C: `int a[]={3,8}; int *p=a; int x=(*p)++; int y=*p++;` Find `x`, `y`, `*p`.
2. Python: `a=[[0]]*2; a[0].append(7)` — what is `a`?
3. Two inputs: robust single-fault vs robust worst-case test counts?
4. Only a runtime upgrade forces a code change. Which maintenance type? Which V-model test checks architecture?
5. A two-way cache has 16 lines. Where does block 45 map? How many index bits?

<details><summary>Check answers and reasoning</summary>

1. **3, 4, 8.** First increment the element after taking 3. Then read 4 and move the pointer.
2. **`[[0,7],[0,7]]`.** Repetition copies the reference, so both positions show the same mutated list.
3. **13 vs 49.** One input at a time: `6×2+1`. All pairs: `7×7`.
4. **Adaptive; integration.** The environment changed, not the feature. Integration checks how the designed modules work together.
5. **Set 5, three bits.** `16/2 = 8` sets; `45 mod 8 = 5`; `2³ = 8`.

</details>
