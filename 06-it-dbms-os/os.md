# Operating Systems: 30 MCQs

[← Chapter README](README.md) · 50 questions ≈ 60 min in the exam → aim for ≤ 70 s per question.

Numerical questions (scheduling, paging, page faults, disk) take the longest. Draw the Gantt chart or the frame table quickly, and if a question runs past 2 minutes, mark it and move on.

---

### Q1. Which of the following is NOT shared among the threads of a single process?
(a) Code (text) section (b) Global and static data (c) Open file descriptors (d) Heap (e) Stack and register set (including the program counter)

<details><summary>Solution</summary>

**Answer: (e)**
Explanation: Each thread needs its own execution context: a stack for its local variables and call frames, plus its registers and PC. Everything else belongs to the process. Many people pick "heap", but the heap is shared, which is why heap objects need synchronization.
**Concept:** Threads share the address space and resources, but each has a private stack and registers.
</details>

### Q2. Which process-state transition can NOT occur directly in the standard five-state model?
(a) Running → Ready (b) Running → Waiting (c) Waiting → Ready (d) Waiting → Running (e) Ready → Running

<details><summary>Solution</summary>

**Answer: (d)**
Explanation: When an I/O or event completes, the process moves to **Ready** and must then be dispatched by the scheduler. Running → Ready happens on preemption (a timer interrupt).
**Concept:** Waiting → Ready → Running; a process never jumps straight from Waiting to Running.
</details>

### Q3. How many times is "Hi" printed when this C program runs?
```c
#include <stdio.h>
#include <unistd.h>
int main(void) {
    if (fork() && fork())
        fork();
    printf("Hi\n");
    return 0;
}
```
(a) 3 (b) 4 (c) 5 (d) 6 (e) 8

<details><summary>Solution</summary>

**Answer: (b)**
Explanation: The first fork() creates child C1, which gets 0, so `&&` short-circuits and C1 just prints. In the parent, the first fork returned a non-zero value, so the second fork() runs and creates C2. C2 gets 0, so its condition is false and it prints. The parent's condition is now true, so it calls fork() a third time and creates C3. The processes are parent, C1, C2 and C3, giving **4** prints. The answer 8 would be correct only if all three forks ran unconditionally.
**Concept:** fork() returns 0 in the child; apply short-circuit logic separately in each process.
</details>

### Q4. Which statement about threading models is correct?
(a) In the one-to-one model, a blocking system call by one thread blocks all threads of the process (b) Kernel-level threads are invisible to the kernel scheduler (c) In the many-to-one model, a blocking system call by one thread blocks the entire process, and its threads cannot run in parallel on a multicore CPU (d) Switching between user-level threads always requires a switch into kernel mode (e) The many-to-many model gives every user thread its own dedicated kernel thread

<details><summary>Solution</summary>

**Answer: (c)**
Explanation: In the many-to-one model the kernel sees only one schedulable entity, so a single blocking call stalls all the threads. The one-to-one model, used by Linux and by Java platform threads, avoids this at the cost of creating a kernel thread for each user thread. User-level thread switches are cheap precisely because no kernel transition is needed.
**Concept:** Many-to-one: cheap, but there is no parallelism and blocking calls block everyone.
</details>

### Q5. Using **non-preemptive SJF**, what is the average waiting time for these processes? Break ties by earlier arrival.
```
Process  Arrival  Burst
P1       0        6
P2       1        8
P3       2        3
P4       3        2
P5       4        4
```
(a) 5.2 (b) 6.8 (c) 6.0 (d) 9.2 (e) 4.6

<details><summary>Solution</summary>

**Answer: (c)**
Explanation: Only P1 has arrived at time 0, so it runs from 0 to 6. At time 6, the shortest job is P4, which runs from 6 to 8, followed by P3 (8–11), P5 (11–15) and P2 (15–23).

| Process | Waiting time |
|---|---|
| P1 | 0 |
| P2 | 15 − 1 = 14 |
| P3 | 8 − 2 = 6 |
| P4 | 6 − 3 = 3 |
| P5 | 11 − 4 = 7 |

The total is 30, and 30 ÷ 5 = **6.0**. The distractor 9.2 is the FCFS average.
**Concept:** WT = start time − arrival time for non-preemptive algorithms; once a job starts, it runs to completion.
</details>

### Q6. Using **SRTF** (preemptive SJF), what is the average turnaround time?
```
Process  Arrival  Burst
P1       0        9
P2       1        3
P3       3        5
P4       4        1
```
(a) 6.50 (b) 2.75 (c) 8.00 (d) 7.25 (e) 9.75

<details><summary>Solution</summary>

**Answer: (d)**
Gantt chart: P1 0–1 | P2 1–4 | P4 4–5 | P3 5–10 | P1 10–18.

| Process | Completion | Turnaround time |
|---|---|---|
| P1 | 18 | 18 |
| P2 | 4 | 3 |
| P3 | 10 | 7 |
| P4 | 5 | 1 |

The total turnaround time is 29, and 29 ÷ 4 = **7.25**. The distractor 2.75 is the average *waiting* time, (9 + 0 + 2 + 0) ÷ 4.
**Concept:** TAT = completion − arrival; WT = TAT − burst.
</details>

### Q7. Using **Round Robin with quantum 2**, what is the average waiting time? Convention: a process that arrives while another is running joins the ready queue *before* the process being preempted.
```
Process  Arrival  Burst
P1       0        5
P2       1        3
P3       2        1
P4       3        2
```
(a) 4.5 (b) 3.75 (c) 5.25 (d) 4.0 (e) 6.0

<details><summary>Solution</summary>

**Answer: (a)**
Gantt chart: P1 0–2 | P2 2–4 | P3 4–5 | P1 5–7 | P4 7–9 | P2 9–10 | P1 10–11.

| Process | Completion | Waiting time |
|---|---|---|
| P1 | 11 | 11 − 0 − 5 = 6 |
| P2 | 10 | 10 − 1 − 3 = 6 |
| P3 | 5 | 5 − 2 − 1 = 2 |
| P4 | 9 | 9 − 3 − 2 = 4 |

The total is 18, and 18 ÷ 4 = **4.5**. Always write down the queue order: at t = 2 the queue is P2, P3, P1, and P4 joins it at t = 3.
**Concept:** RR: WT = completion − arrival − burst; the order in which processes enter the queue matters.
</details>

### Q8. Which statement about CPU scheduling is correct?
(a) Round Robin with a very large time quantum behaves like SJF (b) FCFS can cause the convoy effect, where short processes wait behind one long CPU-bound process (c) SRTF is a non-preemptive algorithm (d) SJF can never starve a process (e) Priority scheduling cannot be preemptive

<details><summary>Solution</summary>

**Answer: (b)**
Explanation: With a very large quantum, Round Robin degenerates into **FCFS**, not SJF. SJF and SRTF can starve long jobs. Priority scheduling can be either preemptive or non-preemptive.
**Concept:** Convoy effect = FCFS; a very large RR quantum also gives FCFS.
</details>

### Q9. In a priority-scheduled system, low-priority batch jobs sometimes never run. What is the standard remedy?
(a) Switch to non-preemptive priority scheduling (b) Lower the priority of a process the longer it waits (c) Forbid processes from moving between queues in a multilevel queue (d) Shorten the time quantum (e) Aging: gradually raise the priority of processes that have waited a long time

<details><summary>Solution</summary>

**Answer: (e)**
Explanation: The problem is starvation. Aging guarantees that every process eventually reaches the top priority. MLFQ also uses aging, by promoting long-waiting jobs. Option (b) is the reverse of aging and makes starvation worse.
**Concept:** Starvation is fixed by aging.
</details>

### Q10. Two processes use a strict-alternation solution: `while (turn != i); /* CS */ turn = j;`. Which critical-section requirement does this violate?
(a) Mutual exclusion (b) Progress (c) Bounded waiting (d) Both mutual exclusion and progress (e) None of them

<details><summary>Solution</summary>

**Answer: (b)**
Explanation: Mutual exclusion holds, because only the process whose turn it is can enter. However, if P0 is in its remainder section and does not want the CS, P1 still cannot enter twice in a row, because it must wait for P0 to hand over `turn`. A process outside the CS is blocking another, which violates progress. Peterson's solution fixes this by adding `flag[]`.
**Concept:** The three CS requirements are mutual exclusion, progress and bounded waiting; strict alternation fails progress.
</details>

### Q11. A counting semaphore S is implemented with a wait queue (no busy waiting), and wait() decrements S *before* checking. If S currently equals −3, what does that mean?
(a) Three processes are inside the critical section (b) Three resource units are free (c) Three processes are blocked in S's waiting queue (d) The value is invalid, because a semaphore can never be negative (e) The next signal() will wake all three processes

<details><summary>Solution</summary>

**Answer: (c)**
Explanation: In this textbook implementation, each wait() on an unavailable resource decrements S below 0 and blocks the caller, so |S| equals the number of waiters. Each signal() wakes exactly **one** waiter. Option (d) applies only to the classical busy-wait definition, which does not match the implementation described here.
**Concept:** A negative semaphore value −k means k blocked processes.
</details>

### Q12. A low-priority task L holds a mutex that a high-priority task H needs. Meanwhile, a medium-priority task M, which does not need the mutex, keeps preempting L. What is this problem called, and what is the standard fix?
(a) Priority inversion, fixed by priority inheritance: L temporarily runs at H's priority until it releases the mutex (b) Deadlock, fixed by the Banker's algorithm (c) Starvation, fixed by FCFS scheduling (d) Convoy effect, fixed by Round Robin (e) Livelock, fixed by replacing the mutex with a spin lock

<details><summary>Solution</summary>

**Answer: (a)**
Explanation: H is indirectly blocked by M, which has a *lower* priority than H. That is priority inversion (the 1997 Mars Pathfinder bug). Priority inheritance, or a priority-ceiling protocol, prevents M from delaying L. This is not deadlock, because there is no circular wait.
**Concept:** Priority inversion is fixed by priority inheritance or a priority ceiling.
</details>

### Q13. Which statement about monitors is correct?
(a) Several processes can execute monitor procedures at the same time (b) A condition variable holds an integer count like a semaphore (c) `x.wait()` keeps the monitor lock while the caller sleeps (d) `x.signal()` on a condition variable with no waiting process has no effect, unlike V() on a semaphore, which increments the count (e) Monitors are a hardware instruction such as TestAndSet

<details><summary>Solution</summary>

**Answer: (d)**
Explanation: Condition variables have no memory, so a signal with no waiter is lost. `wait()` must release the monitor, or nobody else could ever enter and call `signal()`. Java's `synchronized` with `wait()` and `notify()` is a monitor.
**Concept:** Monitor = one active process at a time; a signal with no waiter is lost.
</details>

### Q14. In the bounded-buffer problem (semaphores: mutex = 1, empty = N, full = 0), the producer is mistakenly written as follows. What can happen?
```c
wait(mutex);
wait(empty);
/* add item */
signal(mutex);
signal(full);
```
(a) Nothing goes wrong; the order of the two waits does not matter (b) When the buffer is full, the producer holds `mutex` while it blocks on `empty`, the consumer can never acquire `mutex` to remove an item, and the system deadlocks (c) A race condition corrupts the buffer (d) Only the consumer starves (e) The buffer overflows

<details><summary>Solution</summary>

**Answer: (b)**
Explanation: The correct order is to wait on the counting semaphore first (`empty`) and only then take the lock (`mutex`). Blocking while holding the lock is a classic way to cause deadlock. Mutual exclusion still holds, so (c) is wrong.
**Concept:** Never block on a condition while holding the mutex that other processes need in order to change it.
</details>

### Q15. Which technique prevents deadlock by breaking the *circular wait* condition?
(a) Allowing resources to be preempted (b) Spooling printer output (c) Requiring each process to request all its resources at once (d) Running the Banker's algorithm before granting each request (e) Numbering all resource types and requiring processes to request them in increasing order

<details><summary>Solution</summary>

**Answer: (e)**
Explanation: With a global ordering, a cycle of waits is impossible. Option (c) breaks *hold-and-wait*, (a) breaks *no preemption*, and (b) addresses mutual exclusion. The Banker's algorithm is *avoidance*, not prevention.
**Concept:** Resource ordering breaks circular wait.
</details>

### Q16. Which statement about a resource-allocation graph (RAG) is correct?
(a) If there is no cycle, there is no deadlock; with only single-instance resources a cycle means deadlock; with multi-instance resources a cycle is necessary but not sufficient for deadlock (b) Any cycle always means deadlock (c) A cycle never implies deadlock (d) A RAG cannot represent resources that have multiple instances (e) Deadlock can exist even when the RAG has no cycle

<details><summary>Solution</summary>

**Answer: (a)**
Explanation: With multiple instances, another holder may release an instance and break the wait, so a cycle alone proves nothing. With single instances, a cycle is exactly a circular wait among processes that each hold their resource, so it is a deadlock.
**Concept:** A cycle is necessary for deadlock; it is also sufficient only when every resource has a single instance.
</details>

### Q17. Use the Banker's algorithm on the following state (resource types A, B, C), where Available = (0, 1, 2). Which sequence is a safe sequence?
```
        Allocation   Max
        A B C        A B C
P0      1 0 1        4 2 3
P1      2 1 0        3 2 2
P2      0 1 1        2 3 3
P3      1 0 0        1 1 2
P4      0 0 2        2 1 4
```
(a) P1, P3, P0, P2, P4 (b) P3, P0, P1, P2, P4 (c) P3, P1, P2, P0, P4 (d) P3, P4, P1, P0, P2 (e) No safe sequence exists, so the state is unsafe

<details><summary>Solution</summary>

**Answer: (c)**
Explanation: Need = Max − Allocation gives P0 = (3,2,2), P1 = (1,1,2), P2 = (2,2,2), P3 = (0,1,2) and P4 = (2,1,2).

| Step | Process runs | Need ≤ Available? | Available afterwards |
|---|---|---|---|
| Start | — | — | (0,1,2) |
| 1 | P3 | (0,1,2) ≤ (0,1,2) | (1,1,2) |
| 2 | P1 | (1,1,2) ≤ (1,1,2) | (3,2,2) |
| 3 | P2 | (2,2,2) ≤ (3,2,2) | (3,3,3) |
| 4 | P0 | (3,2,2) ≤ (3,3,3) | (4,3,4) |
| 5 | P4 | (2,1,2) ≤ (4,3,4) | finishes |

Why the other options fail:
- (a) P1 cannot start, because its need (1,1,2) exceeds (0,1,2).
- (b) After P3, P0's need (3,2,2) exceeds (1,1,2).
- (d) After P3, P4's need (2,1,2) exceeds (1,1,2).

In fact, P3 must run first, followed by P1.
**Concept:** Banker's algorithm: Need ≤ Available, then Available += that process's Allocation, then repeat.
</details>

### Q18. A system uses 32-bit logical addresses, 8 KB pages and 4-byte page-table entries. How large is a single-level page table for one process?
(a) 1 MB (b) 4 MB (c) 512 KB (d) 2 MB (e) 8 MB

<details><summary>Solution</summary>

**Answer: (d)**
Explanation: An 8 KB page needs a 13-bit offset, which leaves 32 − 13 = 19 bits for the page number, so there are 2¹⁹ pages. The table size is 2¹⁹ × 4 B = 2²¹ B = **2 MB**. With 4 KB pages, the answer would be 4 MB, which is distractor (b).
**Concept:** Page-table size = 2^(logical bits − offset bits) × PTE size.
</details>

### Q19. A TLB lookup takes 10 ns, a memory access takes 80 ns, and the TLB hit ratio is 90%. With a single-level page table, what is the effective memory access time?
(a) 88 ns (b) 98 ns (c) 90 ns (d) 106 ns (e) 170 ns

<details><summary>Solution</summary>

**Answer: (b)**
Explanation: A TLB hit costs 10 + 80 = 90 ns. A miss costs 10 + 80 for the page table + 80 for the data = 170 ns. EAT = 0.9 × 90 + 0.1 × 170 = 81 + 17 = **98 ns**. The distractor 106 is what you get with a two-level page table, where a miss costs 10 + 3 × 80 = 250 ns.
**Concept:** EAT = h(t + m) + (1 − h)(t + 2m).
</details>

### Q20. Which statement about an inverted page table is correct?
(a) It has one entry for every virtual page of every process (b) It removes the need for a TLB (c) It is normally larger than a conventional per-process page table (d) It is used only with pure segmentation (e) It has one entry per physical frame, so its size is proportional to physical memory, but lookups need searching or hashing and shared pages are harder to support

<details><summary>Solution</summary>

**Answer: (e)**
Explanation: Each entry records which (PID, virtual page) occupies a given frame. This saves memory when address spaces are huge, such as 64-bit ones, but a lookup has to search by (PID, page), which is why hashing is used. Shared memory is awkward because each frame has only one entry.
**Concept:** Inverted page table = one entry per frame, located through a hash.
</details>

### Q21. Which statement correctly compares paging and segmentation?
(a) Paging suffers from external fragmentation (b) Segmentation suffers from internal fragmentation, but paging does not (c) Paging eliminates external fragmentation but can waste space in a process's last page (internal fragmentation), whereas pure segmentation suffers from external fragmentation (d) Both eliminate all fragmentation (e) All segments must be the same size

<details><summary>Solution</summary>

**Answer: (c)**
Explanation: Fixed-size frames always fit, so paging has no external fragmentation, while the last page is rarely full. Variable-size segments leave holes between them, which is external fragmentation, and compaction reduces it. Paged segmentation combines a logical view with frame-based allocation.
**Concept:** Paging → internal fragmentation; segmentation → external fragmentation.
</details>

### Q22. With 3 frames, all initially empty, how many page faults does **FIFO** produce for this reference string?
```
4, 7, 1, 4, 2, 7, 3, 4, 2, 1, 7, 2
```
(a) 7 (b) 8 (c) 10 (d) 9 (e) 11

<details><summary>Solution</summary>

**Answer: (d)**

| Reference | Result | Frames (oldest first) | Evicted |
|---|---|---|---|
| 4 | F | 4 | — |
| 7 | F | 4 7 | — |
| 1 | F | 4 7 1 | — |
| 4 | hit | 4 7 1 | — |
| 2 | F | 7 1 2 | 4 |
| 7 | hit | 7 1 2 | — |
| 3 | F | 1 2 3 | 7 |
| 4 | F | 2 3 4 | 1 |
| 2 | hit | 2 3 4 | — |
| 1 | F | 3 4 1 | 2 |
| 7 | F | 4 1 7 | 3 |
| 2 | F | 1 7 2 | 4 |

That gives **9** faults.
**Concept:** FIFO evicts the page that was loaded earliest, regardless of how recently it was used.
</details>

### Q23. For the same reference string as Q22 and 3 frames, how many page faults does **LRU** produce?
(a) 10 (b) 9 (c) 7 (d) 8 (e) 11

<details><summary>Solution</summary>

**Answer: (a)**

| Reference | Result | Frames | Evicted (least recently used) |
|---|---|---|---|
| 4 | F | 4 | — |
| 7 | F | 4 7 | — |
| 1 | F | 4 7 1 | — |
| 4 | hit | 4 7 1 | — |
| 2 | F | 4 1 2 | 7 |
| 7 | F | 4 2 7 | 1 |
| 3 | F | 2 7 3 | 4 |
| 4 | F | 7 3 4 | 2 |
| 2 | F | 3 4 2 | 7 |
| 1 | F | 4 2 1 | 3 |
| 7 | F | 2 1 7 | 4 |
| 2 | hit | 2 1 7 | — |

That gives **10** faults, which is *more* than FIFO's 9. Optimal (OPT) gives 7. LRU usually beats FIFO, but not on every string.
**Concept:** LRU is not universally better than FIFO; OPT is the lower bound.
</details>

### Q24. Which statement about Belady's anomaly is correct?
(a) It occurs with LRU replacement (b) With FIFO, adding frames can increase the number of page faults; stack algorithms such as LRU and Optimal never show this behaviour (c) It occurs with Optimal replacement (d) It is another name for thrashing (e) It can happen only when exactly one frame is available

<details><summary>Solution</summary>

**Answer: (b)**
Explanation: For a stack algorithm, the set of pages held in n frames is always a subset of the set held in n + 1 frames, so faults can never increase as frames are added. FIFO lacks this inclusion property. The classic demonstration is the string 1 2 3 4 1 2 5 1 2 3 4 5, which gives 9 faults with 3 frames and 10 with 4 frames.
**Concept:** Belady's anomaly affects FIFO; stack algorithms are immune.
</details>

### Q25. CPU utilization drops sharply when the degree of multiprogramming is increased, while disk paging activity soars. What is the correct diagnosis and fix?
(a) Too few processes are running, so admit more processes (b) The disk is fragmented, so defragment it (c) There is a deadlock, so run the Banker's algorithm (d) The TLB is too small, and a larger TLB will remove the problem (e) The system is thrashing because the total working-set size exceeds the available frames; reduce the degree of multiprogramming, for example by suspending processes, or control allocation with the working-set model or page-fault frequency

<details><summary>Solution</summary>

**Answer: (e)**
Explanation: Processes spend their time faulting instead of executing. A naive scheduler sees low CPU utilization and admits even more processes, which makes things worse, so (a) is the trap.
**Concept:** Thrashing occurs when Σ working sets exceeds the available frames.
</details>

### Q26. A disk has cylinders 0–199. The head is at cylinder 70, and the request queue is 25, 140, 82, 10, 160, 75, 110, 45. What is the total head movement under **SSTF**?
(a) 220 (b) 240 (c) 250 (d) 300 (e) 275

<details><summary>Solution</summary>

**Answer: (b)**

| Move | Cylinders |
|---|---|
| 70 → 75 | 5 |
| 75 → 82 | 7 |
| 82 → 110 | 28 |
| 110 → 140 | 30 |
| 140 → 160 | 20 |
| 160 → 45 | 115 |
| 45 → 25 | 20 |
| 25 → 10 | 15 |

The total is **240**. At cylinder 82, the next request is 110 (distance 28) rather than 45 (distance 37). The distractor 275 is the C-LOOK total when the head moves upward.
**Concept:** SSTF always picks the closest pending request, which can starve requests far from the head.
</details>

### Q27. Which statement about disk-scheduling algorithms is correct?
(a) C-SCAN gives more uniform waiting times than SCAN, because it serves requests in only one direction and then returns to the start (b) SSTF is free from starvation (c) FCFS minimizes total seek time (d) LOOK always travels to the last cylinder of the disk before reversing (e) SCAN and SSTF always produce the same order

<details><summary>Solution</summary>

**Answer: (a)**
Explanation: With SCAN, requests just behind the head must wait almost two full sweeps, while those in the middle are served more often. C-SCAN treats the cylinders as a circular list. LOOK reverses at the last *request*, not at the end of the disk.
**Concept:** C-SCAN/C-LOOK give uniform waits; SSTF can starve requests.
</details>

### Q28. Which statement about file-allocation methods is correct?
(a) Linked allocation provides fast direct (random) access to any block (b) Indexed allocation suffers from external fragmentation (c) Contiguous allocation supports efficient direct access, but it suffers from external fragmentation and makes files hard to grow (d) FAT is a form of contiguous allocation (e) Linked allocation needs no space for pointers

<details><summary>Solution</summary>

**Answer: (c)**
Explanation: With contiguous allocation, block i of a file sits at start + i, so access is O(1), but free holes fragment the disk. Linked allocation must follow pointers to reach block i. FAT is a linked scheme whose pointers are kept in a table. Indexed allocation, as used by Unix inodes, avoids external fragmentation.
**Concept:** Contiguous = fast but fragments; linked = flexible but slow for random access; indexed = balanced.
</details>

### Q29. On a Unix file system, `a.txt` has a hard link `h.txt` and a symbolic link `s.txt`. Then `a.txt` is deleted. Which statement is correct?
(a) Both `h.txt` and `s.txt` stop working (b) `h.txt` stops working, but `s.txt` still works (c) Both still work, because links always copy the data (d) `h.txt` still reaches the data because it shares the same inode, whose link count is still above 0, while `s.txt` becomes a dangling link to a missing path (e) Deleting `a.txt` is refused while links to it exist

<details><summary>Solution</summary>

**Answer: (d)**
Explanation: A hard link is just another directory entry pointing to the same inode, and the data is freed only when the link count reaches 0. A symbolic link stores the *pathname* `a.txt`, which no longer exists. Hard links cannot cross file systems, whereas symbolic links can.
**Concept:** Hard link = same inode; symbolic link = stored path.
</details>

### Q30. Which statement about virtualization is correct?
(a) A Type-1 (bare-metal) hypervisor such as VMware ESXi or Xen runs directly on the hardware, whereas a Type-2 hypervisor such as VirtualBox runs as an application on a host OS; Docker containers share the host's kernel and need no guest OS (b) Each Docker container boots its own full guest kernel (c) A Type-2 hypervisor runs directly on the bare hardware (d) A Linux container can natively run a program built for the Windows kernel on a Linux host kernel (e) A hypervisor and a container runtime are the same thing

<details><summary>Solution</summary>

**Answer: (a)**
Explanation: Containers isolate processes with namespaces and cgroups on one shared kernel. This makes them light and quick to start, but their isolation is weaker than a VM's, and they cannot run a different kernel. VMs virtualize the hardware, so each VM runs its own OS.
**Concept:** Type-1 runs on the hardware, Type-2 runs on a host OS, and containers share the host kernel.
</details>

---

## Answer key

| Q | Ans | Q | Ans | Q | Ans |
|---|---|---|---|---|---|
| 1 | e | 11 | c | 21 | c |
| 2 | d | 12 | a | 22 | d |
| 3 | b | 13 | d | 23 | a |
| 4 | c | 14 | b | 24 | b |
| 5 | c | 15 | e | 25 | e |
| 6 | d | 16 | a | 26 | b |
| 7 | a | 17 | c | 27 | a |
| 8 | b | 18 | d | 28 | c |
| 9 | e | 19 | b | 29 | d |
| 10 | b | 20 | e | 30 | a |

Numerical questions (10): Q3, Q5, Q6, Q7, Q17, Q18, Q19, Q22, Q23, Q26.
