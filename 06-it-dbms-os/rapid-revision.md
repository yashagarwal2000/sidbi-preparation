# DBMS and operating systems · Rapid revision

[Last look](../rapid-revision.md) · [Chapter](README.md)

**15 minutes + 5 optional.** Use a pencil for closures, schedules and page frames. These were recurring doubts in your [mistake log](../mistake-log.md). The first move matters more than memorising the answer.

## 0–3 min · Keys and normal forms

**Find a key:** start with attributes never on the right of an FD (functional dependency). Apply every rule whose left side you have, until nothing changes. If you get every column, you have a **superkey**. Remove redundant columns to get a **candidate key**. A **prime** column occurs in at least one candidate key.

Example: `R(A,B,C,D)` with `A→B, B→C`. Start with `AD`; add B, then C. `AD` is minimal: neither A nor D can be dropped. `A→B` uses only part of AD for non-prime B, so this fails **2NF**.

| Test in order | Memory rule |
|---|---|
| 1NF → 2NF | Atomic values → no non-prime column depends on only part of a candidate key. |
| 3NF → BCNF | For each non-trivial `X→A`, **3NF**: X is a superkey **or** A is prime. **BCNF**: X must be a superkey. No exception. |
| 4NF / 5NF | Non-trivial multivalued dependencies need a superkey determinant / join dependencies must follow from candidate keys. |
| Lossless split in two | Common attributes must determine **one whole side**. Standard 3NF synthesis can also preserve dependencies; BCNF decomposition may lose them. |
| ER model | 1:N → foreign key on N side. M:N → junction table. Weak entity key = owner key + partial key. |

**SQL order:** `FROM/JOIN → WHERE → GROUP BY → HAVING → SELECT → DISTINCT → ORDER BY`. Filter **rows** with WHERE, **groups** with HAVING. A right-table filter in WHERE can discard unmatched LEFT JOIN rows.

- For `10, NULL, 10, 20`: `COUNT(*)=4`, `COUNT(x)=3`, `COUNT(DISTINCT x)=2`, `AVG(x)=40/3`. Use `IS NULL`, not `= NULL`.
- `7 NOT IN (2, NULL)` is **unknown**, so WHERE drops it. For “no matching row”, consider a correlated `NOT EXISTS`. `DENSE_RANK` gives consecutive ranks despite ties.
- Relational algebra: **σ** rows, **π** columns (set semantics remove duplicates), **×** all pairs, **÷** “for every”. B+ tree: linked leaves hold data entries; good for ranges. Internal node capacity: `p pointers + (p−1) keys` must fit the block in bytes.

## 3–6 min · Transactions: draw arrows, then check commits

**ACID:** all or nothing, constraints hold, concurrent work is isolated, committed work survives. A transfer must not debit A without crediting B.

**Conflict test:** different transactions, same item, at least one write. Draw earlier → later. Read/read adds nothing. A cycle means **not conflict-serialisable**.

| Your example: `W1(X), R2(X), W2(Y), R1(Y)` | Edge |
|---|---|
| T1 writes X before T2 reads X | T1 → T2 |
| T2 writes Y before T1 reads Y | T2 → T1 |
| Both arrows together | Cycle: **neither** serial order. No values needed. |

| Cue | Decide quickly |
|---|---|
| T2 reads T1's write | Recoverable: T1 commits before T2 commits. Cascadeless: T1 commits before T2 **reads**. Strict: others cannot read **or write** that item until T1 ends. |
| Isolation, textbook guarantees | Read committed stops dirty reads; repeatable read also stops changing previously read values; serialisable also prevents phantoms (changing matching row sets). |
| Locks | Shared/shared compatible. 2PL: acquire, then release; no new locks after first release. Conflict-serialisable, but deadlock possible. Strict 2PL keeps exclusive locks to commit/abort. |
| Older requests younger's lock | Wait-die: older **waits**, younger requester aborts. Wound-wait: older **aborts the younger holder**, younger requester waits. |
| Recovery | WAL: durable log before changed page; commit record durable before acknowledging durable commit. UNDO uncommitted work, REDO committed changes if needed. |
| Distributed data | During a partition, CAP forces a consistency/availability trade-off. `R+W>N` ensures read/write quorum overlap, not by itself a complete consistency protocol. |

## 6–9 min · CPU and synchronisation

**[Scheduling shortcut](CPU-Scheduling.md):** list only arrived, unfinished processes. FCFS = earliest. SJF = shortest burst, run to completion. SRTF = shortest **remaining**, reconsider on arrival. Priority = check which number wins. Round Robin = queue and quantum, requeue unfinished jobs. Aging counters starvation.

Your `(arrival, burst, priority)` case: P1 `(0,7,3)`, P2 `(2,4,1)`, P3 `(4,1,4)`, P4 `(5,4,2)`. Lower number wins; no switch cost.

```text
Preemptive:      0 P1 2 P2 6 P4 10 P1 15 P3 16
Non-preemptive:  0 P1 7 P2 11 P4 15 P3 16
```

P1 ran 2 of 7, so **5 remain**. Preemptive P1 finishes at 15. Turnaround = finish − arrival = 15. Waiting = turnaround − burst = **8** (single CPU burst). Response = first start − arrival = **0**.

- [Fork](Processes-C-and-fork.md): successful child sees 0, parent sees child PID. `n` unconditional successful forks executed by all → `2ⁿ` total, `2ⁿ−1` new. With `&&`/`||`, trace each process separately. Threads share heap, not stacks.
- [Mutex](Synchronization-Critical-Sections-and-Semaphores.md): one owner. Counting semaphore: available permits. Critical section needs mutual exclusion, progress and bounded waiting.
- Deadlock needs mutual exclusion, hold-and-wait, no preemption and circular wait. [Banker](Bankers-Algorithm.md): `Need = Max − Allocation`. Pick a row with every need ≤ work, finish it, **add back allocation**, repeat. Unsafe does not mean already deadlocked.

## 9–12 min · Memory and storage

| Cue | Fast calculation or distinction |
|---|---|
| 32-bit byte address, 4 KiB pages, 4-byte entries | Offset = 12 bits. Pages = 2²⁰. Flat table = 2²⁰ × 4 = **4 MiB**. Inverted table counts physical frames. Paging can waste space inside the last page. |
| TLB lookup 5 ns, RAM 50 ns, 80% hits | No overlap/faults, one-level table: hit = 55, miss = 105. Miss probability = 1−0.8 = 0.2. Mean = **55 + 0.2 × 50 = 65 ns**. Miss ≠ page fault. |
| Three frames: `1 2 3 1 4` | Hit on 1 leaves FIFO order `1 2 3`, changes LRU order to `2 3 1` (oldest first). On 4, **FIFO evicts 1, LRU evicts 2**. FIFO can show Belady's anomaly; LRU and optimal do not. |
| Disk head | SSTF: nearest, may starve others. SCAN goes to end; LOOK turns at last request. C-SCAN serves one direction. Sum absolute distances, including return if specified. |
| File blocks | Contiguous: direct access, external fragmentation. Linked: sequential access. Indexed: direct access via pointer block. |

## 12–15 min · Try without looking

1. `AB→C, C→B` on `ABC`. Find both keys. 3NF or BCNF?
2. `W1(X), R2(X), C2, C1`: conflict-serialisable? Recoverable?
3. A job arrives at 3, starts at 5, finishes at 13, burst 6, no I/O. Find response, turnaround, waiting.

<details><summary>Show the checks</summary>

1. **AB and AC**. All columns prime, so 3NF. `C→B` breaks BCNF because C cannot give A.
2. **Yes, no**. Only edge T1 → T2, but reader T2 commits before writer T1.
3. **2, 10, 4**: `5−3`, `13−3`, `10−6`.

</details>

## Optional 15–20 min · Two small dry runs

1. Available `(1,1)`. A holds `(1,0)`, maximum `(2,1)`. B holds `(0,1)`, maximum `(2,1)`. Give a safe order.
2. Three empty frames, `1 2 3 1 4 1`. Count faults, including the first three loads.

<details><summary>Answers</summary>

1. A needs `(1,1)`; B needs `(2,0)`. Finish **A**, release `(1,0)` to get `(2,1)`, then **B**.
2. **FIFO 5, LRU 4**. FIFO lost 1 on the fifth reference; LRU kept it, so the last 1 is a hit.

</details>
