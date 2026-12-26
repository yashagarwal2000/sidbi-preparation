# Programming, software engineering and architecture — past patterns and forecasts

← [Chapter 08 notes](README.md) · **15 MCQs · 18 minutes.** Choose one option before opening each solution.

**What is verified?** The [SIDBI 2026–27 notice, p. 33](https://www.sidbi.in/head/uploads/career_document/SIDBI_DETAILED_WEB_ADVT_ENGLISH_211126_21_11_2026.pdf#page=33) lists a common Systems/IT Paper III syllabus for Assistant Manager (Grade A) and Manager (Grade B); difficulty may differ. This set targets Grade A. The [January 2025 SIDBI A/B report](https://www.bankersadda.com/sidbi-grade-a-b-phase-2-exam-analysis-2025/) does not identify Systems/IT questions for either grade. No SIDBI technical past question could be verified here.

**How to read this set:** The past-paper notes summarise numbered questions from [official GATE papers and keys](https://gate2025.iitr.ac.in/question-papers.html). IBPS reports identify topics only. **All 15 MCQs are new**: Q1–3, Q6–7 and Q11–14 practise comparable material; the other six are forecasts, not predictions of exact questions.

---

## Programming — comparable questions

**Past paper:** [GATE 2025 CS-1 Q34](https://gate2025.iitr.ac.in/doc/2025/2025_QP/CS1.pdf#page=34) asked for the printed value after a function wrote through a pointer. The caller's variable changed to 25.

### Q1. What does this C fragment leave in the two variables?

```c
int paid = 6, due = 11;
int *p = &due;
*p -= paid;
p = &paid;
*p += 2;
```

What are `paid` and `due`, in that order?

(a) 6, 5 (b) 8, 3 (c) 8, 5 (d) 8, 11 (e) 6, 7

<details><summary>Solution</summary>

**Answer: (c)**

The first write sets `due` to `11 − 6 = 5`. After `p` moves to `paid`, the second write makes `paid` equal to 8. It does not recalculate `due`.

**Concept:** Assigning to `p` changes the address; assigning to `*p` changes the value at that address.
</details>

**Past paper:** [GATE 2025 CS-1 Q61](https://gate2025.iitr.ac.in/doc/2025/2025_QP/CS1.pdf#page=61) used recursion to count contiguous groups of equal array elements. The original array had five groups.

### Q2. How many changes does this function count?

```python
def changes(s):
    if len(s) < 2:
        return 0
    return int(s[0] != s[1]) + changes(s[1:])
```

What is `changes("AABBBAAC")`?

(a) 3 (b) 4 (c) 5 (d) 7 (e) 8

<details><summary>Solution</summary>

**Answer: (a)**

Split the text as `AA | BBB | AA | C`. Each boundary contributes 1; the final single character contributes 0. There are three boundaries, not four.

**Concept:** For a non-empty sequence, the number of runs is one more than the number of changes.
</details>

**Past paper:** [GATE 2025 DA Q23](https://gate2025.iitr.ac.in/doc/2025/2025_QP/DA.pdf#page=15) asked which Python list operation adds another list's elements individually. The operation was `extend`.

### Q3. What does Python print?

```python
items = [8]
items.append([4, 6])
items.extend([2, 9])
print(len(items), items[1][0])
```

(a) 5 4 (b) 3 6 (c) 4 6 (d) 5 6 (e) 4 4

<details><summary>Solution</summary>

**Answer: (e)**

The final list is `[8, [4, 6], 2, 9]`. It has four top-level items. The nested list at index 1 begins with 4.

**Concept:** `append` adds one object; `extend` takes items from an iterable one by one.
</details>

## Programming — forecasts

**Why these two?** SIDBI p. 33 names Java, C++ and object-oriented systems. The [IBPS SO 2025 IT Officer report](https://www.bankersadda.com/ibps-so-mains-exam-analysis-2025/) also mentions Java OOP and basic C++. The examples test two different meanings of a reference.

### Q4. Which Java method runs?

```java
class Form { String label() { return "Form"; } }
class Loan extends Form {
    @Override String label() { return "Loan"; }
}
```

In the same package, a method executes `Form f = new Loan();` then `System.out.println(f.label());`. What happens?

(a) Prints Form (b) Prints Loan (c) Prints both labels (d) Prints null (e) Compilation fails

<details><summary>Solution</summary>

**Answer: (b)**

`Form` declares the method, so the call is legal. The object is a `Loan`, so its override runs.

**Concept:** Runtime polymorphism selects an overridden instance method using the actual object type.
</details>

### Q5. What remains after this C++ call?

```cpp
void adjust(int &x, int y) {
    x += 3;
    y += x;
}
```

The caller runs `int a = 4, b = 6; adjust(a, b);`. What are `a` and `b` now?

(a) 4, 6 (b) 4, 10 (c) 7, 13 (d) 7, 6 (e) 4, 13

<details><summary>Solution</summary>

**Answer: (d)**

`x` is another name for `a`, so `a` becomes 7. `y` reaches 13 inside the function, but it is only a copy of `b`.

**Concept:** A reference parameter can update the caller's variable; a by-value integer parameter cannot.
</details>

## Software engineering — reported topics

**Past evidence, not exact questions:** The [IBPS SO December 2024 IT Officer report](https://www.bankersadda.com/ibps-so-mains-exam-analysis-2024-14-december/) mentions identifying testing types. The [2025 IT Officer report](https://www.bankersadda.com/ibps-so-mains-exam-analysis-2025/) mentions requirements analysis, testing and the development life cycle. Neither supplies the scenarios below.

### Q6. Which test is the team running?

After changing the fee calculator, testers repeat older tests for statements and refunds to check whether previously working features still work.

(a) Load testing (b) Usability testing (c) Confirmation of the fee fix alone (d) Regression testing (e) Installation testing

<details><summary>Solution</summary>

**Answer: (d)**

The team is looking for side effects outside the change. Rerunning only the test that exposed the original fee defect would be confirmation testing.

**Concept:** Confirmation asks “Was it fixed?” Regression asks “Did anything else break?”
</details>

### Q7. Which requirement specifies a measurable quality target?

(a) Generate a receipt (b) Return 95% of searches within 2 seconds at 100 requests per second (c) Allow a branch filter (d) Export a PDF (e) Calculate overdue fees

<details><summary>Solution</summary>

**Answer: (b)**

The search target gives a time limit, a proportion and a workload. A tester can measure whether the service meets it. The others describe functions.

**Concept:** Functional requirements describe what the system does; non-functional requirements include how well it does it.
</details>

## Software engineering — forecasts

**Why these three?** The [SIDBI full-stack role, p. 21](https://www.sidbi.in/head/uploads/career_document/SIDBI_DETAILED_WEB_ADVT_ENGLISH_211126_21_11_2026.pdf#page=21) includes translating requirements into designs and reviewing maintainability. A small rule change can test validation, change impact and module design.

### Q8. Which four tests straddle both limits?

An application accepts terms of **6 to 24 whole months inclusive**. Test each endpoint and its nearest invalid neighbour.

(a) 6, 7, 23, 24 (b) 5, 7, 23, 25 (c) 5, 6, 7, 24 (d) 6, 12, 18, 24 (e) 5, 6, 24, 25

<details><summary>Solution</summary>

**Answer: (e)**

The lower transition is reject 5 → accept 6. The upper transition is accept 24 → reject 25. Testing only valid terms misses both rejection checks.

**Concept:** Boundary-value analysis targets the points where an input changes from valid to invalid or vice versa.
</details>

### Q9. Which document helps find affected tests?

Requirement R17 changes the maximum term to 36 months. The lead needs the IDs of all tests linked to R17. Which record should she open first?

(a) Requirements traceability matrix (b) Deployment calendar (c) Organisation chart (d) Daily build log (e) Sprint burndown chart

<details><summary>Solution</summary>

**Answer: (a)**

A traceability matrix links each requirement to the tests that cover it. Following the R17 row gives a starting list for updates.

**Concept:** Traceability supports change-impact analysis and helps identify requirements without tests.
</details>

### Q10. Which change improves cohesion?

A single class validates loan terms, prints receipts and sends reminder messages. The team wants each class to have one clear responsibility.

(a) Rename the class (b) Make every method public (c) Split validation, printing and messaging into separate classes (d) Add a common global variable (e) Move all methods into one longer method

<details><summary>Solution</summary>

**Answer: (c)**

The validation rules can now change without editing the receipt printer or reminder sender. Renaming the original class does not separate its responsibilities.

**Concept:** High cohesion means the work inside a module belongs together. Coupling concerns dependencies between modules.
</details>

## Computer architecture — comparable questions

**Past paper:** [GATE 2025 CS-1 Q36](https://gate2025.iitr.ac.in/doc/2025/2025_QP/CS1.pdf#page=36) asked how much space all cache tags occupy. It required six tag bits for each of 1,024 lines.

### Q11. How many bits hold the tags alone?

A direct-mapped cache has **1 KiB of data**, 16-byte lines and 16-bit byte addresses. Ignore status bits. One KiB is 1,024 bytes.

(a) 64 (b) 96 (c) 256 (d) 384 (e) 1,024

<details><summary>Solution</summary>

**Answer: (d)**

There are `1,024 ÷ 16 = 64` lines, needing 6 index bits. A 16-byte line needs 4 offset bits. Each tag has `16 − 6 − 4 = 6` bits. For all lines, `64 × 6 = 384` bits.

**Concept:** In direct mapping, address bits split into tag, line index and byte offset.
</details>

**Past paper:** [GATE 2025 CS-1 Q37](https://gate2025.iitr.ac.in/doc/2025/2025_QP/CS1.pdf#page=37) asked how much space remained for an immediate value after encoding the operation and a register. The original had 20 bits left.

### Q12. How wide can the immediate field be?

A 24-bit instruction has a fixed-width opcode for 20 operations, two register fields selecting from 16 registers each, and an immediate constant. There are no other fields.

(a) 8 bits (b) 9 bits (c) 11 bits (d) 12 bits (e) 15 bits

<details><summary>Solution</summary>

**Answer: (c)**

Four bits give only 16 operation codes, so the opcode needs 5 bits. Each register needs 4 bits. The remaining width is `24 − 5 − 4 − 4 = 11`.

**Concept:** For a fixed-width field, choose the smallest number of bits giving enough distinct codes.
</details>

**Past paper:** [GATE 2025 CS-2 Q56](https://gate2025.iitr.ac.in/doc/2025/2025_QP/CS2.pdf#page=43) combined unequal stage delays, latch overhead and the time to finish a batch of instructions without stalls.

### Q13. When does the last instruction finish?

An initially empty four-stage pipeline has stage delays of 2, 4, 3 and 2 ns. Add 1 ns of latch overhead per clock cycle. It completes one instruction per cycle once full. How long do nine instructions take without stalls?

(a) 60 ns (b) 45 ns (c) 48 ns (d) 65 ns (e) 99 ns

<details><summary>Solution</summary>

**Answer: (a)**

The slowest stage sets the cycle time: `4 + 1 = 5 ns`. The first instruction takes four cycles, then eight more instructions take eight more cycles. Total: `12 × 5 = 60 ns`.

**Concept:** An ideal pipeline with `k` stages needs `k + n − 1` cycles for `n` instructions.
</details>

**Past paper:** [GATE 2025 CS-2 Q55](https://gate2025.iitr.ac.in/doc/2025/2025_QP/CS2.pdf#page=43) asked for average access time through two cache levels and main memory. Its weighted result was 4 ns.

### Q14. What is the average read time?

Every request costs 2 ns to check L1. Of all requests, 20% miss L1 and cost another 5 ns to check L2. Of **those reaching L2**, 10% miss and cost another 100 ns. Lookups are sequential.

(a) 2 ns (b) 3 ns (c) 8 ns (d) 13 ns (e) 5 ns

<details><summary>Solution</summary>

**Answer: (e)**

For 100 reads, all 100 check L1, 20 check L2 and only 2 reach memory. The average is `(100 × 2 + 20 × 5 + 2 × 100) ÷ 100 = 5 ns`.

**Concept:** A local miss rate applies only to requests that reach that level.
</details>

## Computer architecture — forecast

**Why this one?** SIDBI p. 33 includes computer architecture and application-based questions. A bulk data transfer tests the division of work between processor and device without another cache calculation.

### Q15. Which mechanism moves the block?

The CPU sets up a disk read. A controller transfers the block directly into RAM, then signals completion. The CPU does not copy each word. What performs the transfer?

(a) Programmed I/O with CPU copying (b) Direct memory access (DMA) (c) Branch prediction (d) Instruction pipelining (e) Cache replacement

<details><summary>Solution</summary>

**Answer: (b)**

DMA lets a controller move data between a device and memory. The completion interrupt tells the CPU that the transfer finished; it is not the data-moving mechanism.

**Concept:** Distinguish who transfers the bytes from how completion is reported.
</details>

## Answer key

| Q | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Answer | c | a | e | b | d | d | b | e | a | c | d | c | a | e | b |
