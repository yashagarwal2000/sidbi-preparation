# DBMS: 40 MCQs

[← Chapter README](README.md) · 50 questions ≈ 60 min in the exam → aim for ≤ 70 s per question.

Negative marking is ¼ mark. If you cannot eliminate two options, skip the question. Log every wrong or guessed question in the [mistake log](../mistake-log.md).

---

### Q1. Which statement about a weak entity set is correct?
(a) It always has a primary key of its own (b) Its primary key is formed from the owner entity set's primary key plus its own discriminator (partial key) (c) It participates partially in its identifying relationship (d) It is drawn as a double ellipse in an ER diagram (e) Its entities can continue to exist after the owner entity is deleted

<details><summary>Solution</summary>

**Answer: (b)**
Explanation: A weak entity cannot be identified without its owner, so its key is the owner's PK + the discriminator (for example, Loan# + Payment#). Its participation in the identifying relationship is **total**, not partial, so (c) is wrong. A double ellipse means a multivalued attribute; a weak entity is a double *rectangle*.
**Concept:** Weak entity = owner's PK + partial key, with total participation.
</details>

### Q2. A 1:N relationship *WorksIn* links Department (1) to Employee (N), and the relationship has no attributes. What is the standard relational mapping with the fewest tables?
(a) Store a multivalued column of employee IDs in the Department table (b) Always create a separate WorksIn table (c) Place Employee's primary key as a foreign key in Department (d) Place Department's primary key as a foreign key in the Employee table (e) Merge Department and Employee into one table

<details><summary>Solution</summary>

**Answer: (d)**
Explanation: In a 1:N mapping, the FK goes on the "many" side, because each employee has exactly one department. Option (c) would need a multivalued FK, which violates 1NF. A separate table is required only for M:N relationships, so (b) is wrong.
**Concept:** 1:N → FK on the N side; M:N → separate table.
</details>

### Q3. A relation R(A, B, C, D, E) has exactly two candidate keys: {A} and {B, C}. How many superkeys does R have?
(a) 16 (b) 24 (c) 20 (d) 12 (e) 28

<details><summary>Solution</summary>

**Answer: (c)**
Explanation: Supersets of A: 2⁴ = 16. Supersets of BC: 2³ = 8. Supersets of both (that is, of ABC): 2² = 4. By inclusion–exclusion, 16 + 8 − 4 = **20**. The tempting 24 counts the overlap twice.
**Concept:** Count superkeys by inclusion–exclusion over the candidate keys.
</details>

### Q4. R(A, B, C, D, E) has the FDs F = {A→B, BC→D, D→E, E→A}. How many candidate keys does R have?
(a) 1 (b) 2 (c) 3 (d) 5 (e) 4

<details><summary>Solution</summary>

**Answer: (e)**
Explanation: C never appears on any RHS, so every key must contain C. C⁺ = {C}, which is not a key. AC⁺: A→B, BC→D, D→E gives ABCDE. BC⁺: D, E, A gives ABCDE. CD⁺: E, A, B gives ABCDE. CE⁺: A, B, D gives ABCDE. That makes **4 keys: AC, BC, CD, CE**. All of them are 2-attribute sets, so each is minimal.
**Concept:** An attribute absent from every RHS belongs to every key.
</details>

### Q5. For the relation in Q4 (keys AC, BC, CD, CE), what is the highest normal form it satisfies?
(a) 1NF (b) 2NF (c) 3NF (d) BCNF (e) 4NF

<details><summary>Solution</summary>

**Answer: (c)**
Explanation: All five attributes are prime, so every FD has a prime RHS and 3NF is guaranteed. BCNF fails because in A→B the LHS A is not a superkey. The tempting answer BCNF ignores the requirement that the LHS be a superkey.
**Concept:** All attributes prime ⇒ 3NF. BCNF additionally needs every LHS to be a superkey.
</details>

### Q6. R(P, Q, R, S, T, U) has the FDs F = {P→Q, QR→S, S→TP, U→R}. What is (PR)⁺?
(a) {P, Q, R, S, T} (b) {P, Q, R} (c) {P, Q, R, S, T, U} (d) {P, Q, R, S} (e) {P, R, S, T}

<details><summary>Solution</summary>

**Answer: (a)**
Explanation: Start with PR. P→Q adds Q. QR→S adds S. S→TP adds T. Nothing determines U, so U is never added. Option (c) assumes PR is a key, but it is not; every key needs U.
**Concept:** Closure: keep firing FDs whose LHS is already inside the set.
</details>

### Q7. Which of the following inferences is NOT valid for functional dependencies?
(a) If X→Y and Y→Z, then X→Z (b) If X→Y, then XZ→YZ (c) If X→Y and X→Z, then X→YZ (d) If XY→Z, then X→Z (e) If X→YZ, then X→Y

<details><summary>Solution</summary>

**Answer: (d)**
Explanation: You cannot drop attributes from the LHS. For example, (Roll, Course)→Grade does not imply Roll→Grade. Options (a), (b), (c) and (e) are transitivity, augmentation, union and decomposition, all of which are sound.
**Concept:** Armstrong's axioms let you shrink the RHS, never the LHS.
</details>

### Q8. R(A, B, C, D) has candidate key AB and the FDs {AB→C, B→D}. What is the highest normal form of R?
(a) 1NF (b) 2NF (c) 3NF (d) BCNF (e) R is not even in 1NF

<details><summary>Solution</summary>

**Answer: (a)**
Explanation: B→D is a **partial dependency**: D is non-prime and depends on B, which is only part of the key AB. That violates 2NF. To fix it, decompose into (A, B, C) and (B, D).
**Concept:** 2NF forbids non-prime attributes that depend on part of a key.
</details>

### Q9. R(A, B, C, D) has the FDs F = {A→B, C→D}. Which decomposition is lossless?
(a) R1(A, B), R2(C, D) (b) R1(A, B), R2(B, C, D) (c) R1(A, B), R2(A, C, D) (d) R1(A, C), R2(B, D) (e) R1(A, B, D), R2(C, D)

<details><summary>Solution</summary>

**Answer: (c)**
Explanation: The common attribute is A, and A→B makes A a key of R1, so the decomposition is lossless. In (a) and (d) there is no common attribute, so the join is a Cartesian product. In (b) the common attribute is B, and in (e) it is D; neither is a key of either side.
**Concept:** Binary decomposition is lossless ⇔ R1∩R2 is a superkey of R1 or of R2.
</details>

### Q10. Which statement about decomposing a relation into BCNF is correct?
(a) It is always both lossless and dependency-preserving (b) It is always dependency-preserving but may be lossy (c) Neither losslessness nor dependency preservation can be guaranteed (d) It is possible only when the relation has a single candidate key (e) A lossless BCNF decomposition always exists, but it may not preserve all FDs

<details><summary>Solution</summary>

**Answer: (e)**
Explanation: The standard BCNF decomposition algorithm always yields a lossless join, but some FDs may span two tables. The classic case is R(Student, Course, Teacher) with Teacher→Course and (Student, Course)→Teacher. Only 3NF synthesis guarantees both properties, so (a) describes 3NF, not BCNF.
**Concept:** BCNF: lossless always, dependency preservation not guaranteed. 3NF: both.
</details>

### Q11. The relation Faculty(fid, course, hobby) stores every course a faculty member teaches paired with every hobby they have, and courses and hobbies are independent of each other. There are no non-trivial FDs. Which statement is correct?
(a) It violates 2NF because of a partial dependency (b) It has the non-trivial MVDs fid ↠ course and fid ↠ hobby, where fid is not a superkey, so it violates 4NF and should be split into (fid, course) and (fid, hobby) (c) It is in 4NF because it has no FDs (d) It violates 1NF (e) It is in 4NF but must be split into three tables to reach 5NF

<details><summary>Solution</summary>

**Answer: (b)**
Explanation: With no FDs the relation is already in BCNF, but independent multivalued facts cause redundancy, and 4NF exists to catch exactly that case. Option (c) is the trap: 4NF is about MVDs, not FDs.
**Concept:** 4NF: every non-trivial MVD X↠Y needs X to be a superkey.
</details>

### Q12. Given the following tables, what is the result of Enrolled ÷ Course?
```
Enrolled(sid, cid): (1,C1) (1,C2) (1,C3) (2,C1) (2,C3) (3,C1) (3,C2) (3,C3) (3,C4) (4,C2)
Course(cid):        C1, C2, C3
```
(a) {1} (b) {3} (c) {1, 3, 4} (d) {1, 3} (e) {1, 2, 3}

<details><summary>Solution</summary>

**Answer: (d)**
Explanation: Division returns the sids enrolled in **all** of C1, C2 and C3. Student 1 qualifies. Student 3 also qualifies, because the extra C4 does not disqualify anyone. Student 2 is missing C2 and student 4 has only C2. A common mistake is to exclude 3 because of C4.
**Concept:** ÷ answers "for all" queries; extra values on the left side are harmless.
</details>

### Q13. Which of the following is NOT a fundamental (primitive) relational-algebra operation, meaning it can be expressed using the others?
(a) Selection σ (b) Projection π (c) Set difference − (d) Cartesian product × (e) Natural join ⋈

<details><summary>Solution</summary>

**Answer: (e)**
Explanation: R ⋈ S = π(σ(R × S)), so the join is derived. The fundamental set is σ, π, ∪, −, ×, ρ. Set difference *is* fundamental and cannot be built from the others; intersection is the derived one, R ∩ S = R − (R − S).
**Concept:** Primitives: σ π ∪ − × ρ. Derived: ∩, ⋈, ÷.
</details>

### Q14. How many rows does this query return?
```sql
-- Emp(id, name, dept_id): (1,'A',10) (2,'B',20) (3,'C',NULL) (4,'D',30)
-- Project(dept_id, pname): (10,'P1') (10,'P2') (20,'P3') (40,'P4')
SELECT e.name, p.pname
FROM Emp e LEFT JOIN Project p ON e.dept_id = p.dept_id;
```
(a) 3 (b) 4 (c) 5 (d) 6 (e) 7

<details><summary>Solution</summary>

**Answer: (c)**
Explanation: A matches P1 and P2 (2 rows). B matches P3 (1 row). C has a NULL dept_id, which never matches anything, so it produces 1 row with NULL. D has dept 30, which has no project, so it produces 1 row with NULL. That is 2 + 1 + 1 + 1 = **5**. P4 is dropped because this is a left join, not a full join. Choosing 4 assumes one row per employee.
**Concept:** LEFT JOIN: k matches give k rows; zero matches give one NULL-padded row.
</details>

### Q15. Which regions does this query return?
```sql
-- Sales(region, amount): ('N',100) ('N',200) ('S',50) ('S',NULL) ('E',300) ('W',80) ('W',90) ('W',40)
SELECT region, COUNT(amount), SUM(amount)
FROM Sales
GROUP BY region
HAVING COUNT(*) >= 2 AND SUM(amount) > 150;
```
(a) N only (b) N, S, W (c) W only (d) N, E, W (e) N, W

<details><summary>Solution</summary>

**Answer: (e)**
Explanation: N has COUNT(*) = 2 and SUM = 300, so it qualifies. S has COUNT(*) = 2 (NULL rows are counted by `*`), but SUM = 50 because NULL is ignored, so it fails. E has only 1 row. W has 3 rows and SUM = 210, so it qualifies.
**Concept:** COUNT(*) counts rows; SUM and COUNT(col) skip NULLs.
</details>

### Q16. What does this query return?
```sql
-- A(x): 1, 2, 3        B(y): 2, NULL
SELECT x FROM A WHERE x NOT IN (SELECT y FROM B);
```
(a) 1, 3 (b) 1, 2, 3 (c) 1 (d) No rows (e) A runtime error

<details><summary>Solution</summary>

**Answer: (d)**
Explanation: For x = 1, `1 NOT IN (2, NULL)` expands to `1<>2 AND 1<>NULL`, which is `TRUE AND UNKNOWN`, which is UNKNOWN, so the row is filtered out. The same happens for 3. For 2 the result is FALSE. So no rows are returned. `NOT EXISTS` or adding `WHERE y IS NOT NULL` would return 1, 3.
**Concept:** A NULL inside a NOT IN list empties the result (three-valued logic).
</details>

### Q17. Table T(x) contains the values 5, NULL, 5, 7, NULL, 9. What does this query output?
```sql
SELECT COUNT(*), COUNT(x), COUNT(DISTINCT x), AVG(x) FROM T;
```
(a) 6, 4, 3, 6.5 (b) 6, 6, 3, 4.33 (c) 4, 4, 3, 6.5 (d) 6, 4, 4, 6.5 (e) 6, 4, 3, 4.33

<details><summary>Solution</summary>

**Answer: (a)**
Explanation: There are 6 rows. There are 4 non-NULL values, of which 3 are distinct (5, 7, 9). AVG = (5+5+7+9)/4 = 6.5, because the denominator counts non-NULL values only. 4.33 wrongly divides by 6.
**Concept:** Aggregates other than COUNT(*) ignore NULLs.
</details>

### Q18. Which query is INVALID in standard SQL?
(a) `SELECT dept, COUNT(*) FROM emp GROUP BY dept HAVING COUNT(*) > 5;` (b) `SELECT dept FROM emp WHERE salary > 50000 GROUP BY dept;` (c) `SELECT dept, AVG(salary) FROM emp WHERE AVG(salary) > 60000 GROUP BY dept;` (d) `SELECT dept, MAX(salary) FROM emp GROUP BY dept HAVING MAX(salary) < 90000;` (e) `SELECT COUNT(*) FROM emp HAVING COUNT(*) > 0;`

<details><summary>Solution</summary>

**Answer: (c)**
Explanation: WHERE filters rows *before* grouping, so aggregates are not yet available there. That condition belongs in HAVING. Option (e) is valid because the whole table is treated as one group.
**Concept:** Aggregates go in HAVING or SELECT, never in WHERE.
</details>

### Q19. What values does this query give for U?
```sql
-- Scores(name, score): (P,90) (Q,85) (R,90) (S,80) (T,85) (U,75)
SELECT name,
       RANK()       OVER (ORDER BY score DESC) AS r,
       DENSE_RANK() OVER (ORDER BY score DESC) AS dr
FROM Scores;
```
(a) (4, 4) (b) (6, 4) (c) (6, 6) (d) (5, 4) (e) (6, 5)

<details><summary>Solution</summary>

**Answer: (b)**
Explanation: In descending order the scores are 90, 90, 85, 85, 80, 75. RANK leaves gaps (1, 1, 3, 3, 5, 6), so U gets 6. DENSE_RANK has no gaps (1, 1, 2, 2, 3, 4), so U gets 4.
**Concept:** RANK skips numbers after ties; DENSE_RANK does not; ROW_NUMBER is always unique.
</details>

### Q20. How many rows does this query return?
```sql
-- Emp(name, salary): (A,500) (B,700) (C,700) (D,600) (E,400) (F,600)
SELECT name FROM Emp e1
WHERE 2 > (SELECT COUNT(DISTINCT e2.salary)
           FROM Emp e2 WHERE e2.salary > e1.salary);
```
(a) 2 (b) 3 (c) 6 (d) 4 (e) 5

<details><summary>Solution</summary>

**Answer: (d)**
Explanation: A row qualifies if fewer than 2 distinct salaries are higher than its own, which means it holds one of the top-2 distinct salaries. 700 has 0 higher salaries (B, C), and 600 has 1 higher (D, F). That is **4 rows**. Answering 2 forgets the ties.
**Concept:** A correlated COUNT(DISTINCT) gives top-N distinct values including ties.
</details>

### Q21. Under ANSI isolation levels, which anomaly is possible under READ COMMITTED but prevented under REPEATABLE READ?
(a) Dirty read (b) Non-repeatable read (c) Phantom read (d) Dirty write (e) None; the two levels are identical

<details><summary>Solution</summary>

**Answer: (b)**
Explanation: READ COMMITTED already blocks dirty reads. REPEATABLE READ additionally guarantees that re-reading the same row gives the same value. Phantoms (new rows matching a predicate) are prevented only at SERIALIZABLE in the ANSI table.
**Concept:** RU → RC (no dirty reads) → RR (no non-repeatable reads) → SERIALIZABLE (no phantoms).
</details>

### Q22. Which statement about DELETE, TRUNCATE and DROP is correct?
(a) TRUNCATE is a DDL command that removes all rows while keeping the table structure, and it cannot take a WHERE clause (b) DELETE without a WHERE clause also removes the table definition (c) TRUNCATE fires row-level DELETE triggers for each row (d) DROP removes the rows but keeps the structure for reuse (e) DELETE is a DDL command that auto-commits

<details><summary>Solution</summary>

**Answer: (a)**
Explanation: DELETE is DML: it can be filtered, works row by row, can be rolled back and fires triggers. TRUNCATE deallocates the data pages, typically resets identity counters and does not fire row triggers. DROP removes both the data and the definition.
**Concept:** DELETE = rows (DML); TRUNCATE = all rows (DDL); DROP = the whole object.
</details>

### Q23. A disk block is 4096 bytes, a search key is 12 bytes and a block pointer is 8 bytes. What is the order p (maximum number of child pointers) of a B+ tree internal node?
(a) 204 (b) 341 (c) 205 (d) 206 (e) 256

<details><summary>Solution</summary>

**Answer: (c)**
Explanation: An internal node holds p pointers and p−1 keys: 8p + 12(p−1) ≤ 4096 ⇒ 20p ≤ 4108 ⇒ p = **205**. 204 is the *leaf* capacity if record pointers are also 8 bytes, because 20·p_leaf + 8 (next-leaf pointer) ≤ 4096 gives 204.
**Concept:** Internal node: p·P + (p−1)·K ≤ B.
</details>

### Q24. Which statement best distinguishes a B+ tree from a B tree?
(a) A B+ tree stores data pointers in both internal and leaf nodes (b) A B tree always has more levels than a B+ tree for the same data (c) A B+ tree is not height-balanced (d) A B tree cannot be used for database indexing (e) In a B+ tree all data pointers are at the leaf level and the leaves are linked, which makes range queries efficient

<details><summary>Solution</summary>

**Answer: (e)**
Explanation: Internal nodes of a B+ tree hold only keys, which gives a higher fan-out, and the linked leaves allow a sequential scan for `BETWEEN` queries. Option (b) uses "always", which is too strong: a B tree can occasionally find a key in an internal node, and its height is not always larger.
**Concept:** B+ tree: data only in the leaves, with the leaves chained.
</details>

### Q25. An ordered file has 40,000 records of 200 bytes each, and the block size is 2048 bytes (unspanned). A primary (sparse) index on the ordering key has 16-byte entries (10-byte key + 6-byte pointer). How many block accesses does a binary search through the index take to fetch a record?
(a) 5 (b) 6 (c) 7 (d) 12 (e) 13

<details><summary>Solution</summary>

**Answer: (b)**
Explanation: The data blocking factor is ⌊2048/200⌋ = 10, so the file has 4000 blocks. The index has one entry per block, so 4000 entries. The index blocking factor is 2048/16 = 128, so the index has ⌈4000/128⌉ = 32 blocks. Binary search on the index takes ⌈log₂32⌉ = 5 accesses, plus 1 data block = **6**. Without the index, a binary search takes ⌈log₂4000⌉ = 12, which is the tempting option (d).
**Concept:** Index search = ⌈log₂(index blocks)⌉ + 1.
</details>

### Q26. Which statement about indexes is correct?
(a) A table can have several clustering indexes on different columns (b) A primary (sparse) index needs one entry per record (c) A secondary index on a non-ordering field must be dense (d) Hash indexes are the best choice for `BETWEEN` range queries (e) A dense index has entries for only some of the search-key values

<details><summary>Solution</summary>

**Answer: (c)**
Explanation: The file is not ordered on a secondary field, so the index must point to every value, or to buckets of record pointers. A file can be physically ordered in only one way, so it has one clustering index. Hash indexes support only equality lookups.
**Concept:** Sparse index ⇒ the file is ordered on that key; a secondary index ⇒ dense.
</details>

### Q27. Which pairing of DBMS components and ACID properties is correct?
(a) The concurrency-control manager ensures isolation, and the recovery manager ensures atomicity and durability (b) The recovery manager ensures isolation, and the concurrency-control manager ensures durability (c) The query optimizer ensures consistency (d) The buffer manager alone ensures isolation (e) The application programmer alone ensures durability

<details><summary>Solution</summary>

**Answer: (a)**
Explanation: Undo logs give atomicity, and redo logs plus stable storage give durability. Locks, timestamps and MVCC give isolation. Consistency comes from integrity constraints plus correct transaction logic.
**Concept:** A and D come from recovery; I comes from concurrency control; C comes from constraints and the program.
</details>

### Q28. Consider the following schedule. Which serial order is it conflict-equivalent to?
```
R2(A) W2(A) R3(C) W2(B) W3(A) W3(C) R1(A) R1(B) W1(A) W1(B)
```
(a) T1 → T2 → T3 (b) T2 → T1 → T3 (c) T3 → T2 → T1 (d) T2 → T3 → T1 (e) The schedule is not conflict-serializable

<details><summary>Solution</summary>

**Answer: (d)**
Explanation: The conflict edges are:
- T2→T3: W2(A) comes before W3(A)
- T2→T1: W2(A) before R1(A), and W2(B) before R1(B)
- T3→T1: W3(A) comes before R1(A)

There is no cycle, and the only topological order is T2, T3, T1.
**Concept:** Precedence graph acyclic ⇒ serializable; the topological order gives the serial order.
</details>

### Q29. Which statement is correct?
(a) Every view-serializable schedule is conflict-serializable (b) A schedule that is view-serializable but not conflict-serializable must contain a blind write (c) Testing view serializability takes polynomial time (d) Conflict serializability is tested by comparing only the final writes (e) Two schedules are conflict-equivalent whenever they contain the same set of transactions

<details><summary>Solution</summary>

**Answer: (b)**
Explanation: View serializability is a superset of conflict serializability, and the extra schedules arise from blind writes (a write without a prior read). Testing view serializability is NP-complete. Final writes are part of the *view*-equivalence test.
**Concept:** Conflict-SR ⊂ View-SR; the gap is caused by blind writes.
</details>

### Q30. Classify this schedule, given that T1 may still abort:
```
W1(X) R2(X) W2(Y) C2 C1
```
(a) Strict (b) Cascadeless but not strict (c) Recoverable but not cascadeless (d) Not recoverable (e) Serial

<details><summary>Solution</summary>

**Answer: (d)**
Explanation: T2 reads X, which was written by the uncommitted T1, and T2 commits **before** T1. If T1 then aborts, T2's committed result rests on data that never existed. If C1 came before C2, the schedule would be recoverable but still not cascadeless.
**Concept:** Recoverable ⇔ a reader commits only after the writer it read from commits.
</details>

### Q31. Which statement about two-phase locking (2PL) is correct?
(a) Basic 2PL guarantees both conflict serializability and freedom from deadlock (b) A transaction under 2PL may acquire new locks after it has released one (c) Strict 2PL holds all exclusive locks until commit or abort, producing conflict-serializable, cascadeless schedules, although deadlocks remain possible (d) Conservative 2PL can still deadlock (e) Rigorous 2PL releases shared locks as soon as the read finishes

<details><summary>Solution</summary>

**Answer: (c)**
Explanation: Every form of 2PL gives conflict serializability. Deadlock freedom comes only from conservative 2PL, which pre-claims all locks. Strict 2PL prevents dirty reads, so schedules are cascadeless, but two transactions can still wait on each other's locks.
**Concept:** 2PL ⇒ serializable, not deadlock-free; strict ⇒ cascadeless.
</details>

### Q32. TS(T1) = 5 and TS(T2) = 10, so T1 is older. T2 holds a lock on X, and T1 requests it. What happens under wait-die and under wound-wait?
(a) Wait-die: T1 waits; wound-wait: T2 is rolled back (b) Wait-die: T1 is rolled back; wound-wait: T1 waits (c) T1 waits under both schemes (d) Wait-die: T2 is rolled back; wound-wait: T1 waits (e) T1 is rolled back under both schemes

<details><summary>Solution</summary>

**Answer: (a)**
Explanation: In wait-die (non-preemptive), an older requester waits and a younger requester dies. In wound-wait (preemptive), an older requester wounds, that is aborts, the younger holder. A restarted transaction keeps its original timestamp, so it eventually becomes the oldest and avoids starvation.
**Concept:** Wait-die: old waits, young dies. Wound-wait: old wounds, young waits.
</details>

### Q33. Under timestamp ordering, transaction T with TS(T) = 20 issues Write(X), where R-TS(X) = 15 and W-TS(X) = 25. Which statement is correct?
(a) T is rolled back under both basic TO and Thomas's write rule (b) The write is performed under both (c) Basic TO rolls back T, while Thomas's write rule ignores the obsolete write and lets T continue (d) Thomas's write rule rolls back the transaction that wrote X at timestamp 25 (e) T waits until W-TS(X) ≤ 20

<details><summary>Solution</summary>

**Answer: (c)**
Explanation: R-TS(X) = 15 < 20, so no younger transaction has read X and the write is not dangerous. W-TS(X) = 25 > 20 means a younger write has already happened, so T's write is obsolete. Basic TO aborts T, while Thomas's rule simply skips the write. The resulting schedules are view-serializable but not necessarily conflict-serializable.
**Concept:** Thomas's write rule: ignore outdated writes instead of aborting.
</details>

### Q34. A Spring Boot service updates an `Account` entity annotated with JPA `@Version`. Which statement about this optimistic concurrency control is correct?
(a) It takes an exclusive row lock when the entity is read (b) It can never abort or reject a transaction (c) It is the best choice for heavily contended hot rows (d) It behaves exactly like strict 2PL (e) It reads without locks and validates at write time, using `UPDATE … WHERE id=? AND version=?`; if no row matches, it raises an optimistic-lock exception

<details><summary>Solution</summary>

**Answer: (e)**
Explanation: Optimistic CC has read, validation and write phases. A conflict is detected only at commit, and the losing transaction must retry. It works well when conflicts are rare. Under heavy contention, many retries make pessimistic locking (`SELECT … FOR UPDATE`) better, so (c) is wrong.
**Concept:** OCC = validate at commit; use it for low contention.
</details>

### Q35. What does the Write-Ahead Logging (WAL) rule require?
(a) Data pages are flushed to disk before their log records (b) The log record for an update is forced to stable storage before the modified page is written to disk, and all of a transaction's log records are forced before its commit completes (c) Logs are needed only for deferred-update recovery (d) The buffer manager must use a no-steal policy (e) The buffer manager must use a force policy

<details><summary>Solution</summary>

**Answer: (b)**
Explanation: The first half of the rule makes UNDO possible if a dirty page reaches disk (steal). The second half makes REDO possible without forcing data pages at commit (no-force). WAL is precisely what *allows* a steal/no-force policy.
**Concept:** WAL: log before data; log before commit.
</details>

### Q36. A system uses immediate update with UNDO/REDO logging and crashes. The log contains:
```
<T1 start> ... <T1 commit> <T2 start> ... <CHECKPOINT {T2}> <T3 start> ... <T2 commit> <T4 start> ... <T3 commit> ... CRASH
```
Which recovery actions are taken?
(a) Redo T1, T2, T3; undo T4 (b) Redo T3; undo T2, T4 (c) Undo T2, T3, T4 (d) Redo T2, T3; undo T4; T1 needs no action (e) Redo T2; undo T3, T4

<details><summary>Solution</summary>

**Answer: (d)**
Explanation: T1 committed before the checkpoint, and its updates were flushed at the checkpoint, so it is ignored. T2 and T3 committed after the checkpoint, so they are redone. T4 has no commit record, so it is undone.
**Concept:** Checkpoint ⇒ skip transactions committed before it; redo those committed after it; undo active ones.
</details>

### Q37. In the deferred database-update technique (changes are applied to the database only after commit), which recovery approach is needed?
(a) UNDO/REDO (b) UNDO/NO-REDO (c) NO-UNDO/REDO (d) NO-UNDO/NO-REDO (e) Only shadow paging can be used

<details><summary>Solution</summary>

**Answer: (c)**
Explanation: Uncommitted transactions never touched the database, so no undo is needed. Committed transactions may not have reached disk before the crash, so redo is needed. Immediate update needs UNDO/REDO, and shadow paging is NO-UNDO/NO-REDO.
**Concept:** Deferred update = NO-UNDO/REDO.
</details>

### Q38. Which statement about the CAP theorem is correct?
(a) During a network partition, a distributed store must choose between consistency and availability; Cassandra (with tunable consistency) is usually classified AP, and HBase is classified CP (b) A "CA" distributed system can tolerate network partitions (c) The C in CAP means the same as the C in ACID (d) A single-node RDBMS is the textbook example of an AP system (e) Partition tolerance means that the database supports horizontal sharding

<details><summary>Solution</summary>

**Answer: (a)**
Explanation: In CAP, "P" means a *network* partition, a communication failure between nodes, not data sharding, so (e) is wrong. CAP's C is linearizability, whereas ACID's C means that integrity constraints hold.
**Concept:** In a partition, choose C or A.
</details>

### Q39. Which matching of NoSQL databases to data models is entirely correct?
(a) Redis: document; MongoDB: key-value (b) Neo4j: wide-column; Cassandra: graph (c) HBase: document; Redis: graph (d) MongoDB: graph; Neo4j: key-value (e) Cassandra: wide-column; Neo4j: graph; MongoDB: document; Redis: key-value

<details><summary>Solution</summary>

**Answer: (e)**
Explanation: MongoDB stores BSON documents, Redis is an in-memory key-value store, Cassandra and HBase are wide-column (column-family) stores, and Neo4j is a property-graph database.
**Concept:** NoSQL types: KV, document, column-family, graph.
</details>

### Q40. A Dynamo-style store keeps N = 5 replicas and uses write quorum W = 2. What is the minimum read quorum R that guarantees every read sees the latest acknowledged write?
(a) 2 (b) 3 (c) 5 (d) 4 (e) 1

<details><summary>Solution</summary>

**Answer: (d)**
Explanation: Strong consistency needs the read and write sets to overlap: R + W > N ⇒ R > 3 ⇒ R = **4**. R = 3 gives R + W = N, so a read could miss both replicas that hold the new value.
**Concept:** Quorum overlap: R + W > N.
</details>

---

## Answer key

| Q | Ans | Q | Ans | Q | Ans | Q | Ans |
|---|---|---|---|---|---|---|---|
| 1 | b | 11 | b | 21 | b | 31 | c |
| 2 | d | 12 | d | 22 | a | 32 | a |
| 3 | c | 13 | e | 23 | c | 33 | c |
| 4 | e | 14 | c | 24 | e | 34 | e |
| 5 | c | 15 | e | 25 | b | 35 | b |
| 6 | a | 16 | d | 26 | c | 36 | d |
| 7 | d | 17 | a | 27 | a | 37 | c |
| 8 | a | 18 | c | 28 | d | 38 | a |
| 9 | c | 19 | b | 29 | b | 39 | e |
| 10 | e | 20 | d | 30 | d | 40 | d |

Numerical / output questions (14): Q3, Q4, Q6, Q12, Q14–Q17, Q19, Q20, Q23, Q25, Q28, Q40.
