# 06 · IT: DBMS and Operating Systems: revision sheet

[← Book home](../README.md) · Practice: [DBMS, 40 MCQs](dbms.md) · [OS, 30 MCQs](os.md)

> Use this sheet **after** a practice set shows a weak spot. Exam pace: 50 questions in about 60 minutes, so aim for **70 seconds or less per question**. Wrong answers cost ¼ mark, so skip a question when you cannot eliminate at least 2 options.

---

## Part A: DBMS

### ER model
| Item | Key fact |
|---|---|
| Entity / weak entity | A weak entity has no key of its own. Its PK is **the owner's PK + its discriminator (partial key)**. It is drawn as a double rectangle and its identifying relationship as a double diamond. It always has **total** participation. |
| Attributes | Composite, multivalued (double ellipse), derived (dashed ellipse), key (underlined) |
| Cardinality to tables | 1:1: put the FK on either side (prefer the total-participation side). **1:N: put the PK of the "1" side as an FK in the "N" side.** M:N: create a separate table whose PK is (PK1, PK2), plus the relationship's attributes. |
| Multivalued attribute | Gets its own table: (owner PK, value) |
| Specialization / generalization | ISA. The constraints are disjoint/overlapping and total/partial. |

### Keys
- **Superkey**: a set of attributes that determines all attributes. A **candidate key** is a minimal superkey. The **primary key** is the chosen candidate key. An **alternate key** is any other candidate key. A **foreign key** refers to a PK or UNIQUE key.
- **Prime attribute**: an attribute that belongs to *some* candidate key.
- Counting superkeys of R with n attributes:
  - one candidate key of k attributes → 2^(n−k) superkeys
  - two keys K1 and K2 → |S(K1)| + |S(K2)| − |S(K1 ∪ K2)| (inclusion–exclusion)

### Functional dependencies (FDs)
- **Armstrong's axioms**: reflexivity (Y ⊆ X ⇒ X→Y), augmentation (X→Y ⇒ XZ→YZ), transitivity. The derived rules are union, decomposition and pseudo-transitivity.
- **Not valid**: XY→Z does **not** imply X→Z.
- **Closure X⁺**: start with X and keep adding the RHS of every FD whose LHS is already inside the set. X is a superkey ⇔ X⁺ = all attributes.
- **Finding keys fast**: an attribute that never appears on any RHS **must be in every key**.
- **Canonical (minimal) cover**: single-attribute RHS, no extraneous LHS attributes, no redundant FDs.

### Normal forms (each one includes the one before it)
| NF | Condition |
|---|---|
| 1NF | Atomic values; no repeating groups |
| 2NF | 1NF + no **partial dependency** (a non-prime attribute depending on *part* of a candidate key) |
| 3NF | For every non-trivial X→A: **X is a superkey OR A is prime**. Equivalently, there is no transitive dependency of a non-prime attribute on a key. |
| BCNF | For every non-trivial X→A: **X is a superkey** |
| 4NF | BCNF + for every non-trivial MVD X↠Y, **X is a superkey** |
| 5NF | Every join dependency is implied by the candidate keys |

- **Lossless binary decomposition** of R into R1 and R2 ⇔ (R1 ∩ R2) → R1 or (R1 ∩ R2) → R2. In other words, the common attributes must form a key of one side.
- **3NF synthesis** is always lossless **and** dependency-preserving. **BCNF** decomposition is always lossless but **may lose dependencies**.
- If every attribute is prime, the relation is automatically in 3NF.

### Relational algebra
- **Basic operators**: σ (select), π (project), ∪, −, × (Cartesian product), ρ (rename). **Derived operators**: ∩ (R − (R − S)), joins (π σ ×) and ÷.
- **Division** R(A,B) ÷ S(B) returns the A values paired with **every** B in S ("for all" queries).
- Tuple counts: |R × S| = |R|·|S|. A natural join with no common attribute is a Cartesian product. π removes duplicates in RA but **not** in SQL unless you write DISTINCT.

### SQL quick hits
- Clause order: `FROM → WHERE → GROUP BY → HAVING → SELECT → (window functions) → DISTINCT → ORDER BY → LIMIT`
- **You cannot use an aggregate in WHERE**; put it in HAVING.
- `COUNT(*)` counts rows. `COUNT(col)` skips NULLs. `AVG` ignores NULLs (sum ÷ non-NULL count). `SUM` of only NULLs returns NULL.
- `x NOT IN (subquery containing NULL)` returns **no rows**, because the comparison becomes UNKNOWN. `NOT EXISTS` is NULL-safe.
- A LEFT JOIN keeps every left row. A left row with k matches produces k rows; with no match it produces 1 row padded with NULLs.
- `UNION` removes duplicates; `UNION ALL` keeps them.
- Window functions on values 90, 90, 85, 85, 80:
  - `ROW_NUMBER` gives 1 2 3 4 5
  - `RANK` gives 1 1 3 3 5 (it leaves gaps)
  - `DENSE_RANK` gives 1 1 2 2 3
- Correlated "N-th highest" pattern: `WHERE N-1 = (SELECT COUNT(DISTINCT s2) ... WHERE s2 > s1)`.
- DELETE is DML (WHERE allowed, can be rolled back, fires triggers). TRUNCATE is DDL (removes all rows, keeps the structure). DROP removes the structure as well.

### Indexing
- **Dense index**: one entry per search-key value. **Sparse index**: one entry per block, so the file must be ordered.
  - A primary or clustering index is usually sparse.
  - **A secondary index must be dense.**
  - A table can have **only one clustering order**.
- Block accesses:
  - binary search on an ordered file: ⌈log₂ b⌉
  - search through a single-level index: ⌈log₂ bᵢ⌉ + 1
- **B+ tree order p** (maximum pointers in an internal node): p·P_block + (p−1)·K ≤ Block size.
  - Leaf node: p_leaf·(K + P_record) + P_next ≤ Block size.
- B tree vs B+ tree: a B+ tree keeps **all data pointers in the leaves** and the **leaves are linked**, which makes range scans fast. Its internal nodes hold only keys, so the fan-out is higher and the tree is shallower.
- **Hash index**: O(1) equality lookups, **useless for range queries**.

### Transactions and ACID
| Property | Enforced by |
|---|---|
| Atomicity | Recovery manager (undo) |
| Consistency | Integrity constraints + application logic |
| Isolation | Concurrency-control manager |
| Durability | Recovery manager (redo, stable log) |

**Isolation levels** (ANSI):

| Level | Dirty read | Non-repeatable read | Phantom |
|---|---|---|---|
| READ UNCOMMITTED | possible | possible | possible |
| READ COMMITTED | ✗ | possible | possible |
| REPEATABLE READ | ✗ | ✗ | possible |
| SERIALIZABLE | ✗ | ✗ | ✗ |

### Serializability and recoverability
- **Conflict**: two operations of different transactions on the same item where at least one is a write (RW, WR, WW).
  - Build the **precedence graph**: draw an edge Ti→Tj when Ti's operation comes before the conflicting operation of Tj.
  - **The schedule is conflict-serializable ⇔ the graph has no cycle.** Any topological order is an equivalent serial order.
- **View serializability** is a superset of conflict serializability. A schedule that is view-serializable but not conflict-serializable always contains a **blind write**. Testing view serializability is NP-complete.
- Number of serial schedules for n transactions = n!. Total interleavings of transactions with n1, n2, … operations = (n1+n2+…)! / (n1!·n2!·…).
- Recoverability classes: **Strict ⊂ Cascadeless ⊂ Recoverable**.
  - **Recoverable**: if Tj reads data written by Ti, then Ti commits before Tj commits.
  - **Cascadeless**: transactions read only committed data.
  - **Strict**: no read or write of an item until the last writer of that item has committed or aborted.

### Locking and deadlock
- **2PL** has a growing phase and then a shrinking phase. It guarantees conflict serializability but **not deadlock freedom** and not cascadelessness.
  - **Strict 2PL** holds X-locks until commit, so schedules are strict and cascadeless.
  - **Rigorous 2PL** holds all locks until commit.
  - **Conservative 2PL** acquires all locks up front, so it is deadlock-free.
- Timestamp-based deadlock prevention (older = smaller TS):

| Scheme | Older requests a lock held by younger | Younger requests a lock held by older |
|---|---|---|
| Wait-die (non-preemptive) | older **waits** | younger **dies** (restarts with its *same* TS) |
| Wound-wait (preemptive) | older **wounds** (aborts) the younger | younger **waits** |

- **Timestamp ordering**: abort Write(X) by T if TS(T) < R-TS(X).
  - If TS(T) < W-TS(X): basic TO aborts T, but **Thomas's write rule ignores the write** (gives view-serializable schedules).
- **Optimistic CC**: read → validate → write phases. It suits low contention. JPA `@Version` does `UPDATE … WHERE version = ?` and throws `OptimisticLockException` when no row is updated.

### Recovery
- **WAL**:
  - force the log record to stable storage *before* writing the data page (needed for undo)
  - force all of a transaction's log records before its commit returns (needed for redo)
- Buffer policies: steal/no-force needs both UNDO and REDO (most RDBMSs, ARIES).
- Update strategies:
  - **Deferred update** is NO-UNDO/REDO
  - **Immediate update** is UNDO/REDO
  - **Shadow paging** is NO-UNDO/NO-REDO
- After a crash with a checkpoint:
  - committed before the checkpoint → ignore
  - committed after the checkpoint → **REDO**
  - not committed (active) → **UNDO**
- ARIES has three passes: Analysis → Redo (repeat history) → Undo. Undo actions are logged as CLRs.

### NoSQL and CAP
| Type | Examples | Fit |
|---|---|---|
| Key-value | Redis, DynamoDB | cache, sessions |
| Document | MongoDB, Couchbase | JSON aggregates |
| Wide-column | Cassandra, HBase | write-heavy time series |
| Graph | Neo4j | relationships |

- **CAP**: during a network **P**artition, a system must give up either **C** (linearizable consistency) or **A** (every live node answers). CAP's C is **not** ACID's C.
  - Typical classification: Cassandra and DynamoDB are AP (tunable). HBase, ZooKeeper and MongoDB with majority writes are CP.
- **BASE**: Basically Available, Soft state, Eventually consistent.
- **Quorum**: with N replicas, a read quorum R and a write quorum W, you get strong consistency when **R + W > N**. Writes do not conflict when W > N/2.

---

## Part B: Operating Systems

### Processes and threads
- A PCB holds the PID, state, PC, registers, scheduling info, memory-management info, open files and I/O status.
- **Process states**: New → Ready ⇄ Running → Terminated, plus Running → Waiting → Ready. There is **no Waiting → Running** transition.
- **Threads share** code, data, heap and open files. **Each thread owns** its stack, registers, PC and thread ID.
- Thread models:
  - **Many-to-one**: a blocking system call blocks every thread in the process, and threads cannot run in parallel.
  - **One-to-one**: Linux and Windows.
  - **Many-to-many**: user threads multiplexed onto kernel threads.
- `fork()` returns 0 in the child and the child's PID in the parent. n sequential forks create 2ⁿ processes. With `&&` or `||`, apply short-circuit evaluation per branch.

### CPU scheduling
**Formulas**:
- TAT = Completion − Arrival
- WT = TAT − Burst
- Response time = first run − Arrival
- Throughput = jobs / time

| Algorithm | Preemptive? | Notes |
|---|---|---|
| FCFS | No | convoy effect |
| SJF | No | optimal (minimum average WT) for a given set of jobs; can starve long jobs |
| SRTF | Yes | preemptive SJF; optimal average WT when jobs arrive over time |
| Priority | Either | starvation, fixed by **aging** |
| Round Robin | Yes | a very large q makes it FCFS; a very small q means context-switch overhead |
| MLFQ | Yes | jobs move between queues; approximates SJF |

- **RR convention** (state it in your answer): a newly arrived process joins the ready queue *before* the process that was just preempted.

### Synchronization
- **Critical-section requirements**: mutual exclusion, **progress**, bounded waiting.
  - Strict alternation with a `turn` variable violates **progress**.
  - Peterson's solution satisfies all three (for 2 processes).
- **Semaphores**:
  - wait/P: S−−, then block if S < 0. signal/V: S++, then wake one waiter if S ≤ 0.
  - A negative value −k means k processes are blocked.
  - Final value = initial − (#P) + (#V), when no process remains blocked.
- **Mutex vs binary semaphore**: a mutex has an *owner*, and only the locker may unlock it.
- **Monitor**: only one process is active inside it at a time. `cond.wait()` releases the monitor. A `signal()` with no waiter is **lost**, unlike a semaphore V.
- **Producer–consumer**: call `wait(empty)` **before** `wait(mutex)`. Swapping them can deadlock when the buffer is full.
- **Priority inversion**: fixed with **priority inheritance** or a priority ceiling.

### Deadlock
- **Coffman conditions**: mutual exclusion, hold-and-wait, no preemption, circular wait. Prevention breaks one of them; for example, **resource ordering** breaks circular wait.
- **RAG**:
  - no cycle → no deadlock
  - cycle with single-instance resources → deadlock
  - cycle with multi-instance resources → deadlock possible but not certain
- **Banker's algorithm**:
  - Need = Max − Allocation.
  - Find a process with Need ≤ Available, let it finish (Available += its Allocation), and repeat. If every process can finish, the state is **safe**.
  - Unsafe ≠ deadlocked.
- **Deadlock-free minimum**: n processes each needing at most k units of one resource type need **R ≥ n(k−1) + 1** units.

### Memory management
- Logical address = page number + offset. **#pages = 2^(logical bits) / page size**. Page-table size = #pages × PTE size.
  - Example: a 32-bit address with 4 KB pages and 4 B PTEs gives a 4 MB page table.
- **TLB EAT** (single-level page table, TLB lookup time t, memory access time m, hit ratio h):
  - **EAT = h(t + m) + (1−h)(t + 2m)**
  - For a k-level page table, a miss costs t + (k+1)m.
- **EAT with page faults**: EAT = (1−p)·m + p·(page-fault service time).
- **Multilevel / inverted page tables**:
  - Multilevel tables save memory for sparse address spaces.
  - An inverted table has **one entry per frame**, which needs search or hashing and makes sharing harder.
- **Fragmentation**: paging has **internal** fragmentation (last page). Segmentation and contiguous allocation have **external** fragmentation (fixed by compaction).
- **Segmentation**: physical = base + offset if offset < limit; otherwise the OS traps.

### Page replacement
- **FIFO**: simple, but suffers **Belady's anomaly** (more frames can cause more faults).
- **Optimal (OPT)**: replace the page used farthest in the future. It gives the minimum number of faults and serves as a benchmark.
- **LRU**: a stack algorithm, so it has **no Belady's anomaly**. It is *not* always better than FIFO for every reference string.
- **Thrashing**: the sum of working sets exceeds the available frames, so the CPU sits idle while pages swap. Fix it with the working-set model or PFF, or by lowering the degree of multiprogramming.

### Disk scheduling
- Seek time dominates. Total head movement = Σ|next − current|.

| Algorithm | Behaviour |
|---|---|
| FCFS | fair but slow |
| SSTF | nearest request next; **can starve** |
| SCAN (elevator) | goes to the end of the disk, then reverses |
| C-SCAN | serves one direction only and jumps back; **more uniform waiting time** |
| LOOK / C-LOOK | like SCAN / C-SCAN, but turn at the last request |

### File systems
- Allocation methods:
  - **Contiguous**: fast sequential and direct access, but external fragmentation.
  - **Linked**: no external fragmentation, but poor random access; FAT is a variant.
  - **Indexed**: direct access through an index block (Unix inode).
- **inode**: metadata plus direct, single-, double- and triple-indirect pointers.
  - Maximum file size = (direct + P + P² + P³) × block size, where P = block size / pointer size.
- **Links**:
  - **Hard link**: another name for the same inode. It cannot span file systems and normally cannot point to a directory.
  - **Symbolic link**: stores a path, so it can dangle.

### Virtualization
- **Type-1 (bare-metal)** hypervisors: VMware ESXi, Xen, Hyper-V, KVM (in practice).
- **Type-2 (hosted)** hypervisors: VirtualBox, VMware Workstation.
- **Containers** (Docker) share the **host kernel** and isolate processes with namespaces and cgroups. They are lighter than VMs but give weaker isolation and cannot run a different OS kernel.
- **Paravirtualization**: the guest OS is modified to call the hypervisor (hypercalls). Hardware-assisted virtualization uses Intel VT-x or AMD-V.
