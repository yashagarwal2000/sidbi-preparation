# DBMS and OS | Past-paper drills and forecast

[Chapter](README.md) · [All new sets](../past-and-forecast.md) · [DBMS practice](dbms.md) · [OS practice](os.md)

## Past papers: what to solve first

No verified SIDBI Grade A Systems/IT past paper was located for these questions. The references below are **comparable exams**, not SIDBI. Open the named question in the original PDF if you want the actual past problem. Its answer key is separate from this set.

| Verified GATE 2025 paper | Questions to try in that PDF | Official answers |
|---|---|---|
| [CS1](https://gate2025.iitr.ac.in/doc/2025/2025_QP/CS1.pdf) | Q15 rollback after an abort; Q21 B+ tree insertion; Q55 SQL aggregate over related tables | [CS1 key](https://gate2025.iitr.ac.in/doc/2025/2025_Key/CS1_Keys.pdf) |
| [CS2](https://gate2025.iitr.ac.in/doc/2025/2025_QP/CS2.pdf) | Q27 simultaneous bank transfers; Q53 conflict serializability; Q57 B+ tree insertion | [CS2 key](https://gate2025.iitr.ac.in/doc/2025/2025_Key/CS2_Keys.pdf) |
| [CS1](https://gate2025.iitr.ac.in/doc/2025/2025_QP/CS1.pdf) | Q14 page-table entries; Q38 priority scheduling; Q51 linked file allocation; Q54 page replacement with limited look-ahead | [CS1 key](https://gate2025.iitr.ac.in/doc/2025/2025_Key/CS1_Keys.pdf) |
| [CS2](https://gate2025.iitr.ac.in/doc/2025/2025_QP/CS2.pdf) | Q26 SRTF; Q47 frame history; Q48 resource allocation; Q58 hierarchical paging | [CS2 key](https://gate2025.iitr.ac.in/doc/2025/2025_Key/CS2_Keys.pdf) |

<details><summary>After attempting the original PDFs: check four past results</summary>

- **CS1 Q14:** A 2 KiB page uses 11 offset bits. A 32-bit virtual address therefore gives 2²¹ possible page entries, option A. Physical address width is not the deciding figure.
- **CS1 Q15:** Both later transactions are affected by the abort, option C. Trace which uncommitted writes each one read.
- **CS1 Q55:** The minimum age after filtering is 26. Work inside out: coach → teams → members → player ages.
- **CS2 Q53:** Only schedule B works. The conflicts on both X and Y require T2 before T1, with no reverse arrow.

These are answers to the original GATE questions, not the drills below.
</details>

**Banking exam evidence:** [IBPS SO IT 2024](https://www.bankersadda.com/ibps-so-mains-exam-analysis-2024-14-december/) and [2025](https://www.bankersadda.com/ibps-so-mains-exam-analysis-2025/) both report normalization and SQL. These are topic reports, not transcripts. [SIDBI's notice, p. 33](https://www.sidbi.in/head/uploads/career_document/SIDBI_DETAILED_WEB_ADVT_ENGLISH_211126_21_11_2026.pdf#page=33) names DBMS and operating systems. That overlap informed the forecasts; no frequency or weight is assumed.

**Practice order:** Try Q1–4 and Q9–12 first. They are new, simplified versions of comparable question patterns. Then try the forecasts. Each has exactly one correct choice, even if the source paper used a different format.

## DBMS | Comparable-paper adaptations

### Q1. Cascading rollback · CS1 Q15

T1 writes X. Before T1 commits, T2 reads that X and writes Y. T3 reads that Y. T1 aborts while T2 and T3 are still active. Who else must roll back under cascading rollback?

(a) Only T2 (b) Only T3 (c) Both T2 and T3 (d) Neither (e) Only the last writer of X

<details><summary>Solution</summary>

**Answer: (c)** T2 used a value that T1 withdrew. T3 then used T2's invalid result. Follow the dependency chain T1 → T2 → T3.

**Concept:** A dirty read can spread beyond the first reader.
</details>

### Q2. Concurrent debits · CS2 Q27

Two requests read ₹900 from the same account. One deducts ₹200, the other ₹300. Each writes its own result using that original ₹900. The ₹600 write occurs last. Which anomaly explains the final ₹600 instead of ₹400?

(a) Lost update (b) Phantom read (c) Deadlock (d) Cascading abort (e) Disk fragmentation

<details><summary>Solution</summary>

**Answer: (a)** The first write saved ₹700. The second overwrote it with ₹600 rather than deducting ₹300 from ₹700. Neither operation waited for the other.

**Concept:** Two calculations on the same stale starting value can erase an update.
</details>

### Q3. B+ tree insertion · CS1 Q21 and CS2 Q57

A B+ tree consists solely of a root leaf holding 10, 30 and 50. Its capacity is three keys. Insert 40 using ordinary split-on-overflow, with no redistribution. What is the new shape?

(a) One leaf with four keys (b) Four leaves (c) Two disconnected leaves (d) One internal root with two leaf children (e) A root with just one child

<details><summary>Solution</summary>

**Answer: (d)** Sort the four keys, then split them into [10, 30] and [40, 50]. A new root uses a separator and child pointers to direct searches.

**Concept:** A pointer is a reference to another node. A root split increases the tree's height.
</details>

### Q4. SQL over related tables · CS1 Q55

`Loan(id,amount)` contains (1,90), (2,40), (3,70), (4,20). `Review(loan_id,status)` contains (1,'Y'), (2,'N'), (3,'Y'), (3,'Y'). What does this query return?

```sql
SELECT MIN(amount) FROM Loan
WHERE id IN (SELECT loan_id FROM Review WHERE status = 'Y');
```

(a) 20 (b) 70 (c) 40 (d) 90 (e) 230

<details><summary>Solution</summary>

**Answer: (b)** The inner query selects IDs 1 and 3. Their amounts are 90 and 70. The repeated 3 does not change membership; 20 never qualifies.

**Concept:** Filter first, aggregate second.
</details>

## DBMS | Original forecast

### Q5. Candidate keys

In R(A,B,C,D), the only given dependencies are A → B, B → A and C → D. Which list contains all candidate keys?

(a) A, B (b) AB only (c) AC only (d) ABC only (e) AC and BC

<details><summary>Solution</summary>

**Answer: (e)** C cannot be derived, so include it. C gives D. Add A to get B, or B to get A. Neither smaller subset determines the whole row.

**Concept:** A candidate key determines every column and has no removable column. ABC is a superkey but not minimal.
</details>

### Q6. Normalization

In `Enrol(student,course,student_name,grade)`, values are atomic. The sole candidate key is (student, course). Student alone determines student_name; the pair determines grade. What is the highest normal form?

(a) 1NF (b) 2NF (c) 3NF (d) BCNF (e) 4NF

<details><summary>Solution</summary>

**Answer: (a)** Student_name is not part of a candidate key. It depends on just one part of the two-column key. That breaks 2NF. Move the name into a separate student table.

**Concept:** Test for partial dependencies before checking 3NF.
</details>

### Q7. A schedule in four operations

Read `W1(X)` as “transaction 1 writes X”. For `W1(X), R2(X), W2(Y), R1(Y)`, which conflict-equivalent serial order exists?

(a) T1 then T2 only (b) T2 then T1 only (c) Both (d) Neither (e) Cannot tell without the values

<details><summary>Solution</summary>

**Answer: (d)** On X, T1 must precede T2. On Y, T2 must precede T1. The arrows form a cycle, so neither serial order works.

**Concept:** Draw an arrow for operations on the same item in different transactions when at least one operation writes.
</details>

### Q8. SQL and missing values

Three applications have IDs 10, 20 and 30. A subquery returns 20 and NULL. How many records survive `WHERE id NOT IN (subquery)`?

(a) Three (b) Two (c) Zero (d) One (e) The query must fail

<details><summary>Solution</summary>

**Answer: (c)** ID 20 fails outright. For 10 and 30, comparison with NULL is unknown. A WHERE clause keeps only true conditions.

**Concept:** Exclude NULLs deliberately or use a correlated `NOT EXISTS` for an absence test.
</details>

## Operating systems | Comparable-paper adaptations

### Q9. Page-table size · CS1 Q14 and CS2 Q58

A byte-addressable process has 24-bit virtual addresses, 4 KiB pages and 4-byte entries. How large is a full single-level page table?

(a) 4 KiB (b) 16 KiB (c) 64 KiB (d) 1 MiB (e) 16 MiB

<details><summary>Solution</summary>

**Answer: (b)** 4 KiB = 2¹² bytes. There are 2²⁴ ÷ 2¹² = 4,096 virtual pages. Each needs 4 bytes: 16,384 bytes = 16 KiB.

**Concept:** Count virtual pages, then multiply by the entry size. Do not multiply by the page size again.
</details>

### Q10. Shortest remaining time · CS2 Q26

P1 arrives at 0 with a CPU burst of 7 ms. P2 arrives at 2 with a burst of 2 ms. No switching cost. Under SRTF what is the average turnaround time?

(a) 2 ms (b) 3.5 ms (c) 4.5 ms (d) 6.5 ms (e) 5.5 ms

<details><summary>Solution</summary>

**Answer: (e)** P1 runs 0–2. P2 needs 2 ms versus P1's remaining 5, so P2 runs 2–4. P1 finishes at 9. Turnarounds are 9−0 and 4−2; their mean is 5.5 ms.

**Concept:** SRTF can interrupt a running job. Turnaround starts at arrival.
</details>

### Q11. Page replacement · CS2 Q47

Three initially empty frames receive pages `1, 2, 3, 1, 4`. Which page is evicted on the last reference under FIFO and under LRU, respectively?

(a) 1 and 2 (b) 1 and 1 (c) 2 and 1 (d) 2 and 3 (e) 3 and 1

<details><summary>Solution</summary>

**Answer: (a)** FIFO remembers that 1 entered first. LRU remembers that 1 was just used again, so 2 has waited longest since its last use.

**Concept:** Arrival order and last-use order need not match.
</details>

### Q12. File allocation · CS1 Q51

In linked allocation, every 1,024-byte block reserves 4 bytes for a pointer, including the last block. How many blocks hold 2,041 bytes of file data?

(a) 1 (b) 2 (c) 4 (d) 3 (e) 5

<details><summary>Solution</summary>

**Answer: (d)** Each block carries 1,020 data bytes. Two carry only 2,040, leaving one byte for a third block.

**Concept:** Subtract pointer space before rounding the block count up.
</details>

## Operating systems | Original forecast

### Q13. Banker's algorithm

Available resources (A,B) = (1,1). For each process, the pairs below are **allocation** and **maximum**:

| Process | Allocation | Maximum |
|---|---|---|
| P1 | (1,0) | (3,1) |
| P2 | (1,1) | (2,2) |
| P3 | (0,1) | (3,2) |

Which safe order works?

(a) P1,P2,P3 (b) P3,P1,P2 (c) P2,P1,P3 (d) P2,P3,P1 (e) None

<details><summary>Solution</summary>

**Answer: (c)** Remaining needs are (2,1), (1,1), (3,1). Only P2 fits. After P2 releases its allocation, available becomes (2,2). P1 can finish and release (1,0), leaving (3,2) for P3.

**Concept:** Need = maximum − allocation. Check every resource separately and return only the allocation when a process finishes.
</details>

### Q14. TLB access time

A translation cache lookup takes 5 ns; a RAM access takes 50 ns. A hit needs one RAM access, a miss two. With an 80% hit rate and no overlap or page faults, what is the mean time?

(a) 55 ns (b) 65 ns (c) 75 ns (d) 85 ns (e) 105 ns

<details><summary>Solution</summary>

**Answer: (b)** Hits take 55 ns and misses 105 ns. Average = 0.8 × 55 + 0.2 × 105 = 65 ns.

**Concept:** A translation-cache miss is not necessarily a page fault.
</details>

### Q15. Process creation

A Unix process calls `fork()` once. Only the child calls `fork()` once more. All calls succeed. Every process then prints one line. How many lines appear?

(a) 1 (b) 2 (c) 4 (d) 8 (e) 3

<details><summary>Solution</summary>

**Answer: (e)** The original parent prints once. Its child creates one more process. Both of those print, giving 1 + 2 = 3.

**Concept:** Count the processes that reach each call; not every fork doubles the entire population.
</details>

### Q16. Synchronization

Two workers need locks A and B. Which rule directly eliminates circular wait for those locks?

(a) Both must acquire A before B (b) Give both the same priority (c) Use a shorter time slice (d) Create a second queue (e) Increase the number of CPU cores

<details><summary>Solution</summary>

**Answer: (a)** A worker holding B cannot be waiting to acquire A if everyone follows this order. One worker may still wait, but no A–B cycle can form.

**Concept:** Global lock ordering prevents circular wait; it does not guarantee fairness.
</details>

## Answer key

1 c · 2 a · 3 d · 4 b · 5 e · 6 a · 7 d · 8 c · 9 b · 10 e · 11 a · 12 d · 13 c · 14 b · 15 e · 16 a
