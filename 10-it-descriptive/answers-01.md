# Answers 01: Core Computer Science

> DBMS · Operating Systems · Networking · Data Structures · Software Engineering · OOP
> 10 questions: **5 × 15 marks** (Q1, Q2, Q5, Q9, Q10) and **5 × 10 marks** (Q3, Q4, Q6, Q7, Q8).
> Method: read the question, write your own plan or answer under a timer, then open the model answer. Back to [README](README.md).

---

### Q1. What is normalization? Explain 1NF, 2NF, 3NF and BCNF with a suitable banking example. (15 marks)
**Plan (2 min):**
- Define normalization and the 3 anomalies (insert, update, delete).
- Start from one unnormalized MSME loan table and normalize it step by step.
- At each step, state the rule, the violating dependency and the decomposed tables.
- Give a BCNF example where a non-key attribute determines part of a key.
- Close with when to denormalize (reporting, data warehouse).

<details><summary>Model answer</summary>

#### Definition
**Normalization** is the process of organizing relational tables so that each fact is stored **once**. Tables are decomposed according to **functional dependencies (FDs)** to remove redundancy and the anomalies it causes. A decomposition must be **lossless-join** (the original can be rebuilt by joining) and ideally **dependency-preserving**.

**Anomalies removed:**
- **Insert anomaly:** you cannot add a new branch until some loan exists for it.
- **Update anomaly:** a borrower's name stored in 50 rows must be changed in all 50.
- **Delete anomaly:** deleting the last loan of a branch also deletes the branch's city.

#### Starting table (unnormalized)
```
LOAN_DATA
LoanID | BorrowerPAN | BorrowerName | BranchCode | BranchCity | Collaterals
L101   | AAAPX1234A  | Sharma Tools | BR01       | Pune       | {C1:Machinery:20L, C2:Land:50L}
```
`Collaterals` is a multi-valued (repeating) group.

#### 1NF: atomic values, no repeating groups
Store one collateral per row. The key becomes **(LoanID, CollateralID)**.
```
LoanID | CollateralID | BorrowerPAN | BorrowerName | BranchCode | BranchCity | CollType | CollValue
```

#### 2NF: 1NF + no partial dependency on part of a composite key
FDs: `LoanID → BorrowerPAN, BranchCode` and `CollateralID → CollType, CollValue`. These depend on only **part** of the key, so we decompose:
```
LOAN(LoanID, BorrowerPAN, BorrowerName, BranchCode, BranchCity)
COLLATERAL(CollateralID, CollType, CollValue)
LOAN_COLLATERAL(LoanID, CollateralID, PledgedValue)
```

#### 3NF: 2NF + no transitive dependency of a non-key attribute on the key
In LOAN: `LoanID → BorrowerPAN → BorrowerName` and `LoanID → BranchCode → BranchCity`. We decompose again:
```
BORROWER(BorrowerPAN, BorrowerName)
BRANCH(BranchCode, BranchCity)
LOAN(LoanID, BorrowerPAN FK, BranchCode FK, SanctionAmt)
```
Formal test: for every non-trivial FD X → A, either X is a superkey or A is a prime attribute.

#### BCNF: for every non-trivial FD X → A, X must be a superkey
Example: `ASSIGNMENT(BorrowerPAN, Product, RelationshipOfficer)`, with two rules: each borrower has one officer per product (`(PAN, Product) → Officer`), and each officer handles only one product (`Officer → Product`). The candidate keys are (PAN, Product) and (PAN, Officer). The table is in 3NF because Product is prime, but it violates BCNF because Officer is not a superkey. Decompose into `OFFICER(Officer, Product)` and `BORROWER_OFFICER(BorrowerPAN, Officer)`. BCNF may sacrifice dependency preservation.

#### Summary
| Form | Removes |
|---|---|
| 1NF | Repeating or multi-valued groups |
| 2NF | Partial dependencies |
| 3NF | Transitive dependencies |
| BCNF | Any FD whose determinant is not a superkey |
| 4NF/5NF | Multi-valued and join dependencies |

#### Use case
In a bank's **loan origination system** (OLTP), 3NF/BCNF keeps the borrower, branch and collateral master data consistent across thousands of concurrent transactions.

#### Advantages
- Less redundancy and storage; consistent data.
- Simpler integrity enforcement through keys and FKs.

#### Limitations
- More joins, so heavy reports run slower.
- Over-normalization complicates queries.
- **Denormalization** (star schemas, materialized views) is preferred for **data warehouses and MIS**.

#### Conclusion
Normalize OLTP systems to 3NF/BCNF for integrity, and denormalize deliberately for analytics.

**Examiner keywords:** functional dependency, anomalies, atomic, partial dependency, transitive dependency, candidate key, prime attribute, superkey, lossless join, dependency preservation, BCNF, denormalization.
</details>

---

### Q2. Explain ACID properties of a transaction. Describe concurrency control techniques used in banking databases. (15 marks)
**Plan (2 min):**
- Define a transaction; explain ACID with a fund-transfer example.
- List the concurrency problems: lost update, dirty read, non-repeatable read, phantom.
- Techniques: locking (2PL/strict 2PL), timestamp ordering, optimistic/MVCC.
- Give the isolation-levels table and a recovery note (WAL).
- Add a practical note: Spring `@Transactional` and `@Version` optimistic locking.

<details><summary>Model answer</summary>

#### Definition
A **transaction** is a logical unit of work, a sequence of reads and writes that must execute **completely or not at all**. Example: transfer ₹10,000 from account A to account B: `read(A); A=A-10000; write(A); read(B); B=B+10000; write(B); commit`.

#### ACID properties
| Property | Meaning | Fund-transfer view | Ensured by |
|---|---|---|---|
| **Atomicity** | All or nothing | A is never debited without B being credited | Undo log, rollback |
| **Consistency** | Moves the DB from one valid state to another | Total of A+B is unchanged; constraints hold | Constraints, application logic |
| **Isolation** | Concurrent transactions do not interfere | Another teller's read sees either before or after, not the middle | Concurrency control |
| **Durability** | Committed changes survive crashes | After "Success", a power failure does not lose the transfer | Write-ahead log (WAL), redo, replication |

#### Concurrency problems (without control)
- **Lost update:** two ATM withdrawals both read balance 50,000; each writes its own result, so one debit is lost.
- **Dirty read:** T2 reads T1's uncommitted debit, and then T1 rolls back.
- **Non-repeatable read:** the same row read twice gives different values.
- **Phantom read:** a re-run range query returns new rows, e.g., new loans inserted.

The goal is **serializability**: a concurrent schedule must be equivalent to some serial order.

#### Concurrency control techniques
1. **Lock-based: Two-Phase Locking (2PL)**
   - Shared (S) locks for reads, exclusive (X) locks for writes.
   - Growing phase (acquire only), then shrinking phase (release only). This guarantees conflict serializability.
   - **Strict 2PL** holds X locks until commit/abort, which avoids cascading rollbacks. Most RDBMSs use it.
   - Risk: **deadlocks**, handled by wait-for-graph detection or timeouts.
2. **Timestamp ordering:** each transaction gets a timestamp; conflicting operations run in timestamp order, and a transaction that would violate it is rolled back and restarted. There is no deadlock, but restarts are possible.
3. **Optimistic (validation-based):** read and work freely, then validate at commit. The transaction aborts if another transaction changed the data. This suits low-contention workloads.
4. **MVCC (multi-version):** readers see a consistent **snapshot** and writers create new versions, so readers do not block writers. Used by PostgreSQL and Oracle.

```
T1: lock-X(A) read A write A lock-X(B) read B write B commit unlock
T2:            wait ............................................ lock-X(A) ...
```

#### Isolation levels (SQL standard)
| Level | Dirty | Non-repeatable | Phantom |
|---|---|---|---|
| Read Uncommitted | Possible | Possible | Possible |
| Read Committed | Prevented | Possible | Possible |
| Repeatable Read | Prevented | Prevented | Possible |
| Serializable | Prevented | Prevented | Prevented |

#### Banking use case
- Core banking debits and credits: strict 2PL or `SELECT … FOR UPDATE` on account rows, with at least Read Committed isolation.
- Reports: MVCC snapshots, so long queries do not block tellers.
- **Practical note (Spring Boot):** `@Transactional` gives atomic service methods. JPA `@Version` gives optimistic locking: a concurrent update throws `OptimisticLockException` and the operation is retried. In event-driven systems (Kafka), idempotent consumers prevent double posting.

#### Advantages and limitations
- Pro: correctness of balances, auditability, crash safety.
- Con: locking reduces throughput and can deadlock. Higher isolation costs performance. Distributed transactions (2PC) are slow, so microservices use the **saga** pattern instead.

#### Conclusion
ACID is non-negotiable for ledgers. Choose the isolation level and control scheme per workload: pessimistic locking for hot accounts, MVCC or optimistic control for reads and low contention.

**Examiner keywords:** atomicity, consistency, isolation, durability, serializability, lost update, dirty read, phantom, 2PL, strict 2PL, timestamp ordering, optimistic concurrency, MVCC, WAL, isolation levels, deadlock.
</details>

---

### Q3. What is a deadlock? State the necessary conditions and explain the methods of handling deadlocks. (10 marks)
**Plan (2 min):**
- Definition plus a 2-process, 2-resource example (diagram).
- The 4 Coffman conditions.
- Handling: prevention, avoidance (Banker's), detection and recovery, ignore.
- Give a database example and a conclusion.

<details><summary>Model answer</summary>

#### Definition
A **deadlock** is a state in which a set of processes are each waiting for a resource held by another process in the set, so none can proceed.

```
   P1 ──holds──> R1          P1 ──waits for──> R2
   P2 ──holds──> R2          P2 ──waits for──> R1
        Cycle in resource-allocation graph = deadlock (single-instance resources)
```

#### Necessary (Coffman) conditions: all four must hold
1. **Mutual exclusion:** the resource is non-shareable.
2. **Hold and wait:** a process holds one resource while waiting for another.
3. **No preemption:** a resource cannot be forcibly taken away.
4. **Circular wait:** a cycle P1 → P2 → … → P1 exists.

#### Handling methods
| Method | Idea | Example technique |
|---|---|---|
| **Prevention** | Break one condition | Request all resources at once (no hold-and-wait); **global ordering** of resources (no circular wait); allow preemption |
| **Avoidance** | Grant a request only if the system stays in a **safe state** | **Banker's algorithm**: needs the maximum demand in advance and checks for a safe sequence |
| **Detection and recovery** | Allow deadlocks, detect them periodically | **Wait-for graph** cycle detection; recover by aborting a victim or preempting resources and rolling back |
| **Ignore (ostrich)** | Assume deadlocks are rare | Used by general-purpose OSs; the user restarts |

#### Banking use case
Two fund transfers, A→B and B→A, lock accounts in opposite order, so a deadlock occurs. Fixes:
- **Lock accounts in a fixed order** (e.g., ascending account number). This is prevention.
- Databases detect the cycle and **roll back one transaction (the victim)**, which the application **retries**.
- Use lock timeouts in the application tier. In Java, use `tryLock(timeout)` and consistent lock ordering.

#### Advantages and limitations
- Prevention is simple but can reduce resource utilization.
- Avoidance is safe but needs advance knowledge of maximum needs and is costly at run time.
- Detection gives high utilization but needs rollback and recovery logic.

#### Conclusion
Practical systems combine **resource ordering** (prevention) with **detection plus retry**, and keep transactions short.

**Examiner keywords:** mutual exclusion, hold and wait, no preemption, circular wait, resource allocation graph, safe state, Banker's algorithm, wait-for graph, victim selection, rollback, lock ordering, starvation.
</details>

---

### Q4. Differentiate between paging and segmentation. How is a logical address translated in each? (10 marks)
**Plan (2 min):**
- Context: non-contiguous memory allocation and virtual memory.
- Paging: fixed-size pages and frames; page table; TLB; internal fragmentation.
- Segmentation: variable-size logical units; segment table (base, limit); external fragmentation.
- Comparison table; segmented paging; conclusion.

<details><summary>Model answer</summary>

#### Definitions
- **Paging** divides logical memory into fixed-size **pages** and physical memory into same-size **frames**. Any page can be placed in any free frame.
- **Segmentation** divides a program into variable-size, logically meaningful **segments** (code, data, stack, heap, a module). This matches the programmer's view.

#### Address translation
```
PAGING:   Logical address = (page no. p, offset d)
          p ──> [Page Table] ──> frame f      Physical = f × page_size + d
          (TLB cache checked first; miss → page table in memory; invalid → page fault)

SEGMENTATION: Logical address = (segment no. s, offset d)
          s ──> [Segment Table: base, limit]
          if d < limit → Physical = base + d   else → trap (segmentation fault)
```
Example: with a 4 KB page size, logical address 8200 is page 2 (8200 / 4096 = 2), offset 8. If page 2 is in frame 5, the physical address is 5 × 4096 + 8 = 20488.

#### Comparison
| Basis | Paging | Segmentation |
|---|---|---|
| Unit size | Fixed (e.g., 4 KB) | Variable |
| View | System/physical | Programmer/logical |
| Fragmentation | **Internal** (last page partly empty) | **External** (holes between segments) |
| Table | Page table (frame number) | Segment table (base, limit) |
| Protection and sharing | Per page; harder to share logical units | Natural per-segment protection (read-only code) and sharing |
| Visible to programmer | No | Yes |
| Allocation | Simple: any free frame | Needs first-fit or best-fit; may need compaction |

#### Combined approach
**Segmented paging** splits each segment into pages. This keeps logical protection and avoids external fragmentation; x86 historically used it. Multi-level and inverted page tables reduce page-table size, and the **TLB** reduces translation time.

#### Practical relevance
JVM heap tuning, container memory limits and server paging (swap) affect the latency of banking applications. Excessive page faults lead to **thrashing**.

#### Conclusion
Modern operating systems rely mainly on **demand paging** with TLBs, and keep segmentation-like protection through memory regions.

**Examiner keywords:** page, frame, page table, TLB, page fault, internal fragmentation, segment table, base, limit, external fragmentation, compaction, segmented paging, demand paging, thrashing.
</details>

---

### Q5. Explain the OSI reference model with the functions of each layer. Compare it with the TCP/IP model. (15 marks)
**Plan (2 min):**
- Definition: ISO's 7-layer conceptual model; the encapsulation idea.
- Layer table: function, PDU, protocols, devices.
- Encapsulation diagram; TCP/IP 4-layer mapping table.
- Walk through a mobile-banking request across the layers.
- Advantages, limitations, conclusion.

<details><summary>Model answer</summary>

#### Definition
The **Open Systems Interconnection (OSI) model**, developed by ISO, is a **7-layer conceptual framework** that standardizes how data moves between systems. Each layer provides services to the layer above and uses the layer below, which allows interoperability among vendors.

#### Layers (top to bottom)
| # | Layer | Key functions | PDU | Examples |
|---|---|---|---|---|
| 7 | **Application** | Network services to the user application | Data | HTTP/HTTPS, SMTP, DNS, FTP |
| 6 | **Presentation** | Translation, encoding, compression, encryption | Data | TLS (commonly mapped here), JSON/XML, JPEG |
| 5 | **Session** | Establish, maintain and terminate sessions; checkpointing | Data | RPC, NetBIOS |
| 4 | **Transport** | End-to-end delivery, segmentation, flow and error control, ports | Segment/Datagram | TCP, UDP |
| 3 | **Network** | Logical addressing, routing, fragmentation | Packet | IP, ICMP, OSPF, BGP; router |
| 2 | **Data link** | Framing, MAC addressing, error detection (CRC), medium access | Frame | Ethernet, Wi-Fi (802.11), PPP; switch |
| 1 | **Physical** | Bits on the medium: voltage, signalling, connectors | Bit | Cables, fibre, radio; hub, repeater |

Mnemonic (top-down): "**A**ll **P**eople **S**eem **T**o **N**eed **D**ata **P**rocessing".

#### Encapsulation
```
Sender                                              Receiver
L7 [Data]                                           ↑ decapsulate
L4 [TCP hdr | Data]                 = segment       |
L3 [IP hdr | TCP hdr | Data]        = packet        |
L2 [MAC hdr | IP | TCP | Data | FCS] = frame        |
L1 1011001...  ───────── medium ─────────>  1011001...
```

#### OSI vs TCP/IP
| OSI | TCP/IP |
|---|---|
| Application, Presentation, Session | **Application** (HTTP, DNS, TLS) |
| Transport | **Transport** (TCP, UDP) |
| Network | **Internet** (IP, ICMP) |
| Data link, Physical | **Network access/Link** |

| Basis | OSI | TCP/IP |
|---|---|---|
| Layers | 7 | 4 (sometimes taught as 5) |
| Nature | Reference model, protocol-independent | Practical, built around real protocols |
| Development | Model first, protocols later | Protocols first, model later |
| Usage | Teaching, troubleshooting | The Internet and enterprise networks |

#### Banking use case: a customer opens a mobile-banking app
- **L7:** the app sends `HTTPS POST /transfer` with a JSON body.
- **L6:** TLS encrypts the data, and JSON is the encoding.
- **L5:** a session or token is maintained across requests.
- **L4:** TCP gives reliable, ordered delivery to port 443.
- **L3:** IP routes the packets across ISP networks to the bank's data-centre address.
- **L2/L1:** Wi-Fi or 4G/5G frames and radio carry the bits.

At the bank, a **firewall** filters at L3/L4, a **WAF** inspects at L7 and a load balancer distributes at L4/L7. Troubleshooting goes layer by layer: link up? IP reachable (ping)? port open? certificate valid? API error?

#### Advantages
- Modularity: a change in one layer does not affect the others.
- A common vocabulary for vendors and engineers; structured troubleshooting.

#### Limitations
- The session and presentation layers are rarely separate in practice.
- It is a theoretical model; the real Internet runs on TCP/IP.

#### Conclusion
OSI is the reference framework for understanding and securing networks, while TCP/IP is the implemented stack. A bank's defence-in-depth controls map naturally to the layers.

**Examiner keywords:** ISO, seven layers, encapsulation, PDU, segment, packet, frame, MAC address, IP address, port, routing, TLS, TCP/IP model, interoperability, layered architecture.
</details>

---

### Q6. Compare TCP and UDP. Explain the TCP three-way handshake. (10 marks)
**Plan (2 min):**
- Both are transport-layer protocols; give one-line definitions.
- Comparison table (connection, reliability, order, header, speed, use).
- Handshake diagram SYN → SYN-ACK → ACK with sequence numbers; mention FIN termination.
- Banking examples; conclusion.

<details><summary>Model answer</summary>

#### Definitions
- **TCP (Transmission Control Protocol):** a connection-oriented, reliable, ordered byte-stream protocol.
- **UDP (User Datagram Protocol):** a connectionless, best-effort, message-oriented protocol with minimal overhead.

#### Comparison
| Basis | TCP | UDP |
|---|---|---|
| Connection | Required (handshake) | None |
| Reliability | ACKs and retransmission | No guarantee |
| Ordering | Sequenced | Not guaranteed |
| Flow and congestion control | Yes (sliding window, slow start) | No |
| Header | 20–60 bytes | 8 bytes |
| Speed and latency | Higher overhead | Low latency |
| Typical uses | HTTPS, SMTP, FTP, database connections, payment APIs | DNS queries, VoIP, video streaming, SNMP, syslog |

#### Three-way handshake
```
Client                                   Server (LISTEN)
  | ---- SYN, seq = x --------------------> |   (Client: SYN-SENT)
  | <--- SYN + ACK, seq = y, ack = x+1 ---- |   (Server: SYN-RECEIVED)
  | ---- ACK, seq = x+1, ack = y+1 -------> |   (Both: ESTABLISHED)
```
1. **SYN:** the client proposes a connection with an initial sequence number x.
2. **SYN-ACK:** the server acknowledges x+1 and sends its own sequence number y.
3. **ACK:** the client acknowledges y+1. Data transfer begins.

The handshake synchronizes the sequence numbers in both directions and confirms that both sides can send and receive. **Termination** uses FIN/ACK in each direction (a four-way close).
**Security note:** a **SYN flood** (a DoS attack) leaves half-open connections. Mitigations include SYN cookies, rate limiting and DDoS scrubbing.

#### Banking use case
- Fund transfers, core-banking APIs and the card-switch messages carried over TCP need **TCP** (with TLS), because no byte may be lost or reordered.
- **UDP** suits DNS lookups, NTP time sync (important for log correlation) and video KYC media streams, where low latency matters more than occasional loss.

#### Conclusion
Choose TCP when correctness matters and UDP when latency matters. Newer protocols such as **QUIC** (HTTP/3) build reliability on top of UDP.

**Examiner keywords:** connection-oriented, connectionless, reliability, sequence number, acknowledgement, flow control, congestion control, SYN, SYN-ACK, ACK, FIN, SYN flood, header size, QUIC.
</details>

---

### Q7. Differentiate between a process and a thread. Explain the benefits of multithreading with an example. (10 marks)
**Plan (2 min):**
- Definitions; PCB vs TCB; what threads share.
- Comparison table.
- Benefits: responsiveness, resource sharing, economy, scalability.
- Java example: a thread pool for a loan batch; virtual threads; synchronization issues.

<details><summary>Model answer</summary>

#### Definitions
- **Process:** a program in execution, with its own address space (code, data, heap, stack), open files and resources. It is described by a **Process Control Block (PCB)**: PID, state, registers, memory info and scheduling info.
- **Thread:** a lightweight unit of CPU execution **inside** a process. Threads share the process's code, data, heap and files, but each has its own **stack, program counter and registers** (stored in a thread control block).

```
Process (one address space)
 ├─ Code | Data | Heap | Files      ← shared
 ├─ Thread 1: stack, PC, registers
 ├─ Thread 2: stack, PC, registers
 └─ Thread 3: stack, PC, registers
```

#### Comparison
| Basis | Process | Thread |
|---|---|---|
| Memory | Separate address space | Shared within the process |
| Creation and context switch | Heavy (MMU and TLB changes) | Light |
| Communication | IPC: pipes, sockets, shared memory, message queues | Shared variables (needs synchronization) |
| Isolation | A crash is contained | A faulty thread can crash the whole process |
| Example | Two JVMs, or two Docker containers | Request-handling threads in Tomcat |

#### Benefits of multithreading
1. **Responsiveness:** the UI or API stays responsive while work runs in the background.
2. **Resource sharing:** no IPC is needed within the process.
3. **Economy:** cheaper than creating processes.
4. **Scalability:** uses multicore CPUs in parallel.

#### Example: an end-of-day interest batch
```java
ExecutorService pool = Executors.newFixedThreadPool(8);
for (List<Account> chunk : partitions) {
    pool.submit(() -> interestService.accrue(chunk));   // runs in parallel
}
pool.shutdown();
pool.awaitTermination(1, TimeUnit.HOURS);
```
Each thread processes one partition of accounts. Shared state must be protected (`synchronized`, `ReentrantLock`, `AtomicLong`, `ConcurrentHashMap`) to avoid **race conditions**. Java 21 **virtual threads** (`Executors.newVirtualThreadPerTaskExecutor()`) make large numbers of blocking I/O calls (for example, bureau API calls) cheap.

#### Limitations
- Race conditions, deadlocks and hard-to-reproduce bugs.
- Weaker fault isolation than processes. This is one reason banks deploy separate services in separate containers.

#### Conclusion
Use processes or containers for isolation and threads for concurrency within a service, with careful synchronization.

**Examiner keywords:** PCB, TCB, address space, context switch, IPC, shared memory, stack, program counter, multicore, thread pool, race condition, synchronization, virtual threads, user-level vs kernel-level threads.
</details>

---

### Q8. What is indexing in databases? Explain the B+ tree index and its advantages. (10 marks)
**Plan (2 min):**
- Index definition; types (primary/clustered, secondary, dense/sparse, hash).
- B+ tree properties; ASCII diagram.
- Search, insert (split) and range-query working.
- Banking example (loan account number, disbursement-date range); trade-offs.

<details><summary>Model answer</summary>

#### Definition
An **index** is an auxiliary data structure that maps search-key values to record locations. It speeds up lookups and avoids full table scans, much like a book index.

**Types:**
- **Primary/clustered:** the data file is ordered on the key (at most one per table).
- **Secondary/non-clustered:** a separate structure that points to rows.
- **Dense** (an entry for every record) vs **sparse** (an entry per block).
- **Hash** indexes (equality lookups only) vs **tree** indexes (equality and range).

#### B+ tree
A **balanced, multi-way search tree** in which:
- All **data pointers or records are in the leaf nodes**; internal nodes hold only keys for navigation.
- **Leaves are linked** in sorted order, which makes **range scans** fast.
- Every leaf is at the same depth. Each node except the root is at least half full.
- Height ≈ log_f(N), where the fan-out f is large (hundreds of keys per disk page). Even very large tables need only a few levels, so a lookup takes only a few disk I/Os.

```
                    [ 30 | 60 ]
                 /       |        \
        [10|20]       [40|50]       [70|80]
       /   |   \      /  |  \       /  |  \
  Leaves: [5,8]→[10,15]→[20,25]→[30,35]→[40,45]→ ... →[80,90]   (linked list)
```

#### Operations
- **Search:** start at the root, compare keys, follow the child pointer down to the leaf.
- **Insert:** insert into the leaf. On overflow, **split** the leaf and push the middle key up; splits can propagate to the root, so the tree grows at the top and stays balanced.
- **Delete:** remove from the leaf. On underflow, **borrow** from or **merge** with a sibling.
- **Range query:** find the first key, then walk the leaf chain.

#### Banking use case
- `loan_account_no` (unique B+ tree index) gives an instant account lookup at the branch.
- An index on `(branch_code, disbursement_date)` speeds up "loans disbursed in Q3 by branch" through a leaf scan.

#### Advantages
- Fast equality **and** range queries; sorted output for ORDER BY.
- Stays balanced automatically; good for disk-based storage.

#### Limitations
- Slower inserts and updates (index maintenance) and extra storage.
- Too many indexes hurt OLTP write throughput. Low-cardinality columns (e.g., gender) gain little; **bitmap indexes** suit them in data warehouses.

#### Conclusion
B+ trees are the default index in most RDBMSs (and MongoDB uses B-tree indexes). Index the columns used in WHERE, JOIN and ORDER BY, and monitor the trade-offs.

**Examiner keywords:** clustered index, secondary index, dense, sparse, B+ tree, fan-out, balanced, leaf linked list, node split, merge, range query, disk I/O, bitmap index, composite index.
</details>

---

### Q9. Compare the Waterfall and Agile SDLC models. Which would you recommend for a bank's digital lending project, and why? (15 marks)
**Plan (2 min):**
- Define SDLC and its phases.
- Waterfall: sequential phases, sign-offs (diagram); Agile: iterative sprints (diagram).
- Comparison table (requirements, delivery, documentation, risk, customer involvement).
- Bank context: regulation, audit, security, legacy core; hybrid model.
- Recommendation with justification (Agile + DevSecOps with governance gates).

<details><summary>Model answer</summary>

#### Definition
The **Software Development Life Cycle (SDLC)** is a structured process for planning, building, testing, deploying and maintaining software. Its phases are requirements, design, development, testing, deployment and maintenance.

#### Waterfall model
Linear and sequential. Each phase finishes, with a sign-off, before the next begins.
```
Requirements → Design → Implementation → Testing → Deployment → Maintenance
   (BRS/SRS sign-off)                        (UAT)
```
- Strengths: clear milestones, heavy documentation, fixed-scope contracts, easy for auditors to follow.
- Weaknesses: late feedback; a change is costly once design is frozen; working software appears only at the end.
- Variant: the **V-Model**, which pairs each development phase with a test phase (useful for compliance-heavy work).

#### Agile model
Iterative and incremental. Work is delivered in **sprints** (usually 1–4 weeks) using Scrum or Kanban.
```
Product backlog → Sprint planning → [Design-Build-Test 2 wks] → Review/Demo → Retrospective
        ↑__________________________ feedback ____________________________|
```
- Roles: Product Owner, Scrum Master, development team. Artifacts: backlog, increment. Ceremonies: daily stand-up, review, retrospective.
- Supported by **CI/CD**, automated testing and DevOps.

#### Comparison
| Basis | Waterfall | Agile |
|---|---|---|
| Requirements | Fixed up front | Evolving, prioritized backlog |
| Delivery | One big-bang release | Frequent, small increments |
| Customer involvement | At the start and at UAT | Continuous (Product Owner) |
| Change handling | Expensive (change requests) | Expected and welcomed |
| Documentation | Extensive | "Just enough"; working software first |
| Risk discovery | Late | Early (each sprint) |
| Best for | Stable, well-defined, regulated scope | Uncertain, customer-facing, fast-changing scope |

#### Bank context: digital lending (for example, an MSME loan portal)
- Requirements evolve: UX feedback, new data sources (GST, account aggregator), changing credit rules.
- Time-to-market and competition from fintechs matter.
- But banks also need **regulatory compliance, audit trails, information-security sign-offs, change-management approvals and integration with a legacy core banking system (CBS)**.

#### Recommendation: Agile with governance (a hybrid, Agile + DevSecOps)
1. **Agile sprints** for customer-facing modules: application journey, document upload, dashboards.
2. **Up-front architecture and security design** (threat modelling, data classification, privacy-by-design), plus a regulatory requirements baseline. This part is Waterfall-like.
3. **CI/CD pipeline** with quality gates: unit tests, SAST/DAST, dependency scans, an approval gate before production. These give the audit evidence for every release.
4. **Plan-driven tracks** for CBS integration and regulatory reporting, where the interfaces are fixed.
5. **Definition of Done** includes security testing, documentation and UAT sign-off by the business.

**Practical note:** in microservices projects, independent services (application, scoring, notification) on separate pipelines let teams release weekly without a full-system redeployment, while the pipeline logs give an audit trail.

#### Advantages of the recommendation
- Early value and feedback; lower risk of building the wrong product.
- Compliance is built into the pipeline rather than inspected at the end.

#### Limitations
- Agile needs business availability and cultural change. Vendor contracts in banks are often fixed-price.
- Mitigations: an empowered Product Owner, agile contracts, and steering-committee oversight.

#### Conclusion
Neither model is universally better. For a bank's digital lending project, **Agile with DevSecOps and governance gates** best balances speed with regulatory control, while Waterfall or the V-Model suits fixed regulatory interfaces.

**Examiner keywords:** SDLC phases, Waterfall, V-Model, Agile, Scrum, sprint, product backlog, product owner, iterative, incremental, CI/CD, DevSecOps, UAT, change management, hybrid model, time-to-market, compliance.
</details>

---

### Q10. Explain the four pillars of object-oriented programming with Java examples. (15 marks)
**Plan (2 min):**
- Define OOP (objects = state + behaviour; class as blueprint).
- Encapsulation (private fields + validated methods), Inheritance (`extends`), Polymorphism (overloading/overriding), Abstraction (abstract class/interface).
- One running banking example: Loan → TermLoan / WorkingCapitalLoan.
- Advantages, limitations; mention SOLID; conclusion.

<details><summary>Model answer</summary>

#### Definition
**Object-Oriented Programming (OOP)** models software as interacting **objects** that combine **state** (fields) and **behaviour** (methods). A **class** is the blueprint and an object is an instance. Its four pillars are **Encapsulation, Abstraction, Inheritance and Polymorphism**.

```
            «abstract» Loan
            - loanId, principal
            + repay(amt)
            + monthlyInterest()  {abstract}
               ▲               ▲
        TermLoan          WorkingCapitalLoan
        monthlyInterest()  monthlyInterest()   (overridden)
```

#### 1. Encapsulation: hide data, expose controlled operations
```java
public abstract class Loan {
    private final String loanId;
    private double principal;              // hidden state
    protected final double annualRate;     // e.g. 0.10 for 10%

    protected Loan(String loanId, double principal, double annualRate) {
        if (principal <= 0) throw new IllegalArgumentException("Principal must be positive");
        this.loanId = loanId;
        this.principal = principal;
        this.annualRate = annualRate;
    }
    public String getLoanId()    { return loanId; }
    public double getPrincipal() { return principal; }

    public void repay(double amount) {     // only valid changes allowed
        if (amount <= 0 || amount > principal) throw new IllegalArgumentException("Invalid amount");
        principal -= amount;
    }
    public abstract double monthlyInterest();   // see Abstraction
}
```
The principal cannot be set to a negative value from outside. Invariants are protected and the internals can change freely. (In production, money uses `BigDecimal`, not `double`.)

#### 2. Abstraction: show what an object does, hide how
An **abstract class** (as above) or an **interface** defines a contract:
```java
public interface Securable {
    double collateralCoverageRatio();      // what, not how
}
```
Callers work with `Loan` or `Securable` without knowing the implementation details.

#### 3. Inheritance: reuse and specialize (an "is-a" relationship)
```java
public class TermLoan extends Loan implements Securable {
    private final double collateralValue;
    public TermLoan(String id, double p, double r, double collateralValue) {
        super(id, p, r);
        this.collateralValue = collateralValue;
    }
    @Override public double monthlyInterest() { return getPrincipal() * annualRate / 12; }
    @Override public double collateralCoverageRatio() { return collateralValue / getPrincipal(); }
}

public class WorkingCapitalLoan extends Loan {
    private final double drawnAmount;      // interest only on the drawn portion
    public WorkingCapitalLoan(String id, double limit, double r, double drawn) {
        super(id, limit, r);
        this.drawnAmount = drawn;
    }
    @Override public double monthlyInterest() { return drawnAmount * annualRate / 12; }
}
```
Java supports single inheritance of classes and multiple inheritance of interfaces.

#### 4. Polymorphism: one interface, many forms
- **Run-time polymorphism (method overriding, dynamic dispatch):**
```java
List<Loan> portfolio = List.of(new TermLoan("T1", 5_00_000, 0.10, 8_00_000),
                               new WorkingCapitalLoan("W1", 10_00_000, 0.11, 4_00_000));
double totalInterest = 0;
for (Loan l : portfolio) totalInterest += l.monthlyInterest();  // correct subclass method called
```
- **Compile-time polymorphism (method overloading):**
```java
public void repay(double amount)                  { ... }
public void repay(double amount, String channel)  { ... }   // same name, different parameters
```

#### Banking use case
A loan-management system adds a new product (e.g., an equipment-finance loan) by writing one new subclass. Existing portfolio code (interest accrual, reports) works unchanged. This follows the **Open/Closed principle** (from **SOLID**). In Spring Boot, services depend on interfaces (`CreditScoringService`), so implementations can be swapped (a rule-based or an ML-based scorer) through dependency injection.

#### Advantages
- Modularity, reusability and maintainability; models real-world entities.
- Extensibility through polymorphism; security of state through encapsulation.

#### Limitations
- Deep inheritance hierarchies are fragile. **Prefer composition over inheritance**.
- Some overhead, and design complexity for small programs.

#### Conclusion
The four pillars together give maintainable, extensible systems, which is essential for long-lived banking software where products and rules change frequently.

**Examiner keywords:** class, object, encapsulation, access modifiers, abstraction, abstract class, interface, inheritance, extends, implements, polymorphism, overriding, overloading, dynamic dispatch, SOLID, composition over inheritance.
</details>
