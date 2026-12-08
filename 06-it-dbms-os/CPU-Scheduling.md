# CPU Scheduling: FCFS, SJF, SRTF, Round Robin and Priority

A step-by-step OS lesson for SIDBI preparation, from the basic idea to solved numerical questions.

## Contents

1. [Why scheduling is needed](#1-why-scheduling-is-needed)
2. [The vocabulary](#2-the-vocabulary)
3. [Preemptive versus non-preemptive](#3-preemptive-versus-non-preemptive)
4. [A common example and its rules](#4-a-common-example-and-its-rules)
5. [FCFS](#5-fcfs)
6. [SJF](#6-sjf)
7. [SRTF](#7-srtf)
8. [Round Robin](#8-round-robin)
9. [Priority scheduling](#9-priority-scheduling)
10. [Comparison and exam traps](#10-comparison-and-exam-traps)
11. [How to solve numerical questions](#11-how-to-solve-numerical-questions)
12. [Practice](#12-practice)
13. [Quick revision](#13-quick-revision)

## 1. Why scheduling is needed

Imagine several students waiting to ask one teacher a question. Only one student can speak to that teacher at a time. The teacher needs a rule to decide who goes next.

Similarly, multiple processes may be ready for the CPU. The **CPU scheduler** chooses which ready process runs next.

```text
                  Ready queue
      +--------------------------------+
      | P1 | P2 | P3 | ...             |
      +--------------------------------+
                      |
                      | Scheduler chooses
                      v
                 +---------+
                 |   CPU   |
                 +---------+
                      |
             Runs chosen process
```

In these introductory examples, we schedule processes on **one CPU**. Real operating systems often schedule threads and can use multiple CPU cores.

The scheduling policy affects waiting time, responsiveness and other measures. There is no single best policy for every goal.

### Ready versus waiting

- **Ready:** able to run, but waiting for CPU time.
- **Running:** currently executing on the CPU.
- **Waiting / blocked:** cannot proceed until an event occurs, such as I/O completion.

The scheduler selects from processes that are **ready**, not from future arrivals or processes blocked for I/O.

## 2. The vocabulary

Suppose one process arrives at time 2, first runs at time 5, needs 4 time units of CPU, and completes at time 10.

| Term | Symbol | Meaning |
| --- | --- | --- |
| Arrival time | AT | When the process becomes ready for the first time |
| Burst time | BT | CPU time required by the process |
| First start time | ST | First time it gets the CPU |
| Completion time | CT | When it finishes |
| Turnaround time | TAT | Total time from arrival to completion |
| Waiting time | WT | Total time spent in the ready queue |
| Response time | RT | Time from arrival until its first CPU allocation |

```text
TAT = CT - AT
WT  = TAT - BT       [for our CPU-only examples]
RT  = ST - AT
```

For the example above:

```text
TAT = 10 - 2 = 8
WT  =  8 - 4 = 4
RT  =  5 - 2 = 3
```

The wait after the first run can make waiting time larger than response time.

**Important:** `WT = TAT - BT` works for the examples here because each process has one CPU burst and no I/O or other blocked time. If the question includes I/O, subtract the relevant blocked time too, or add the ready-queue intervals directly.

Another measure is **throughput**: completed processes per unit of elapsed time over a stated observation period. It is not the same as CPU utilization.

## 3. Preemptive versus non-preemptive

### Non-preemptive

Once selected, a process keeps the CPU until it finishes its CPU burst or blocks. A new arrival does not immediately interrupt it.

```text
Time:      0               5
CPU:       |------ P1 -----|
P2 arrives at time 2, but waits.
```

### Preemptive

The OS may interrupt a running process and let another ready process run.

```text
Time:      0      2      4
CPU:       |--P1--|--P2--|
                  ^
          P1 is preempted
```

A preemption usually involves a **context switch**, whose time and overhead matter in real systems. Our numerical examples assume context-switch cost is zero unless stated otherwise.

## 4. A common example and its rules

We will use the same four processes for all five policies so that the differences are visible.

| Process | Arrival (AT) | Burst (BT) | Priority |
| --- | ---: | ---: | ---: |
| P1 | 0 | 7 | 3 |
| P2 | 2 | 4 | 1 |
| P3 | 4 | 1 | 4 |
| P4 | 5 | 4 | 2 |

Assumptions:

- One CPU; all burst times are known.
- Each process has a single CPU burst and does no I/O.
- Context-switch cost is zero.
- For priority, **smaller number means higher priority**. Questions may use the opposite convention, so check.
- Break selection ties using arrival order, then process ID.
- For Round Robin, use quantum `q = 2`. If a process arrives exactly when a quantum expires, add the arrival to the ready queue **before** re-queueing the expired process.

Each bar in a Gantt chart shows a time interval. For example, `0 | P1 | 7` means P1 runs from time 0 up to time 7.

## 5. FCFS

**First-Come, First-Served** picks the process that arrived earliest among those ready. It is non-preemptive.

Think of a simple queue: the first person to join is served first.

At time 0, only P1 is ready. It runs to completion. The others run in arrival order.

```text
FCFS

Time:  0          7       11   12       16
       |    P1    |   P2   | P3 |   P4   |
```

| Process | CT | TAT = CT - AT | WT = TAT - BT | RT = first start - AT |
| --- | ---: | ---: | ---: | ---: |
| P1 | 7 | 7 | 0 | 0 |
| P2 | 11 | 9 | 5 | 5 |
| P3 | 12 | 8 | 7 | 7 |
| P4 | 16 | 11 | 7 | 7 |
| **Average** | | **8.75** | **4.75** | **4.75** |

**Advantage:** simple and based on arrival order.

**Problem:** a long job can make many short jobs wait behind it. This is the **convoy effect**.

FCFS is not automatically the fastest policy for short tasks.

## 6. SJF

**Shortest Job First** selects the ready process with the shortest next CPU burst. In this lesson, SJF means the **non-preemptive** version.

At time 0, only P1 has arrived. It runs until time 7 even though shorter jobs arrive meanwhile. At time 7, P2, P3 and P4 are all ready; P3 is shortest. Then P2 and P4 tie at four units, so arrival order selects P2.

```text
Non-preemptive SJF

Time:  0          7    8        12       16
       |    P1    | P3 |   P2   |   P4   |
```

| Process | CT | TAT | WT | RT |
| --- | ---: | ---: | ---: | ---: |
| P1 | 7 | 7 | 0 | 0 |
| P2 | 12 | 10 | 6 | 6 |
| P3 | 8 | 4 | 3 | 3 |
| P4 | 16 | 11 | 7 | 7 |
| **Average** | | **8** | **4** | **4** |

For non-preemptive scheduling, if a process has only one CPU burst, its response time and waiting time are equal: after its first start, it runs until completion.

**Advantage:** it favors short jobs. If all jobs arrive together and burst times are known, shortest-first minimizes average waiting time in this simple model.

**Limitations:**

- In practice, the next CPU burst is generally unknown and must be estimated.
- A long job may suffer **starvation** if shorter jobs continue to arrive.
- With different arrival times, do not claim that a non-preemptive SJF schedule is always globally optimal; the assumptions matter.

## 7. SRTF

**Shortest Remaining Time First** is the preemptive version of SJF. At a decision point, select the ready process with the least remaining CPU time.

The word **remaining** matters. Compare a new job's burst with the current process's remaining time, not its original burst.

### Trace the decisions

1. At time 0, P1 starts with 7 units.
2. At time 2, P1 has 5 left. P2 arrives with 4, so P2 preempts P1.
3. At time 4, P2 has 2 left. P3 arrives with 1, so P3 preempts P2.
4. At time 5, P3 finishes and P4 arrives. P2 has 2 left, P4 needs 4, and P1 has 5 left. Choose P2.
5. At time 7, P2 finishes. P4 needs 4 and P1 needs 5, so choose P4.
6. At time 11, P4 finishes. P1 completes its remaining 5 units.

```text
SRTF

Time:  0    2    4   5    7        11        16
       | P1 | P2 | P3 | P2 |   P4   |    P1    |
```

| Process | First start | CT | TAT | WT | RT |
| --- | ---: | ---: | ---: | ---: | ---: |
| P1 | 0 | 16 | 16 | 9 | 0 |
| P2 | 2 | 7 | 5 | 1 | 0 |
| P3 | 4 | 5 | 1 | 0 | 0 |
| P4 | 7 | 11 | 6 | 2 | 2 |
| **Average** | | | **7** | **3** | **0.5** |

For P2, the process runs from 2 to 4, waits from 4 to 5, then finishes at 7:

```text
TAT = 7 - 2 = 5
WT  = 5 - 4 = 1
RT  = 2 - 2 = 0
```

**Advantage:** short arriving jobs can get CPU time quickly.

**Costs:** more preemptions can create more context-switch overhead; long jobs can starve; remaining burst times must be known or estimated.

## 8. Round Robin

**Round Robin (RR)** gives the process at the front of the ready queue up to a fixed **time quantum**, then moves it to the back if it is not finished.

```text
Front                          Back
  |                              |
  v                              v
[ P1 ] -> [ P2 ] -> [ P3 ]
  |
  | runs for up to q units
  v
If unfinished, P1 joins the back of the queue.
```

If a process has less remaining time than the quantum, it runs only until it finishes.

### Trace with q = 2

Remember our boundary rule: arrivals at the end of a quantum enter the queue before the just-preempted process.

| Interval | Running | What happens |
| --- | --- | --- |
| 0-2 | P1 | Has 5 left. P2 arrives at 2; queue becomes P2, P1. |
| 2-4 | P2 | Has 2 left. P3 arrives at 4; queue becomes P1, P3, P2. |
| 4-6 | P1 | Has 3 left. P4 arrived at 5; queue becomes P3, P2, P4, P1. |
| 6-7 | P3 | Finishes. |
| 7-9 | P2 | Finishes. |
| 9-11 | P4 | Has 2 left. |
| 11-13 | P1 | Has 1 left. |
| 13-15 | P4 | Finishes. |
| 15-16 | P1 | Finishes. |

```text
Round Robin, q = 2

Time:  0    2    4    6   7    9    11   13   15  16
       | P1 | P2 | P1 | P3 | P2 | P4 | P1 | P4 | P1 |
```

| Process | First start | CT | TAT | WT | RT |
| --- | ---: | ---: | ---: | ---: | ---: |
| P1 | 0 | 16 | 16 | 9 | 0 |
| P2 | 2 | 9 | 7 | 3 | 0 |
| P3 | 6 | 7 | 3 | 2 | 2 |
| P4 | 9 | 15 | 10 | 6 | 4 |
| **Average** | | | **9** | **5** | **1.5** |

For P4, `RT = 9 - 5 = 4`, but `WT = 10 - 4 = 6`. Response time counts only the wait before its first run; waiting time includes later ready-queue waits too.

### Choosing a quantum

- **Very large quantum:** RR behaves like FCFS for these finite CPU bursts.
- **Very small quantum:** frequent switches can increase overhead and reduce useful CPU time.
- RR is often used to improve responsiveness for interactive workloads, but it does not guarantee the minimum average waiting time.

Different questions may specify a different ordering for a new arrival and an expired process at the exact same time. Follow the stated rule; if none is supplied, state your convention.

## 9. Priority scheduling

Choose the ready process with the highest priority.

Priority scheduling can be **non-preemptive** or **preemptive**. The question must tell you which, or you must state your assumption.

For our example, a **smaller number means higher priority**.

### Non-preemptive priority

P1 is the only process ready at time 0, so it runs until time 7. Then select P2 (priority 1), P4 (2), and P3 (4).

```text
Time:  0          7        11       15   16
       |    P1    |   P2   |   P4   | P3 |
```

| Process | CT | TAT | WT | RT |
| --- | ---: | ---: | ---: | ---: |
| P1 | 7 | 7 | 0 | 0 |
| P2 | 11 | 9 | 5 | 5 |
| P3 | 16 | 12 | 11 | 11 |
| P4 | 15 | 10 | 6 | 6 |
| **Average** | | **9.5** | **5.5** | **5.5** |

### Preemptive priority

When P2 arrives at time 2, its priority is higher than P1's, so it preempts P1. P2 then finishes; P4 runs, followed by P1 and P3.

```text
Time:  0    2        6        10         15   16
       | P1 |   P2   |   P4   |    P1    | P3 |
```

### Starvation and aging

A low-priority process might wait indefinitely if higher-priority processes keep arriving. This is **starvation**.

**Aging** gradually increases the effective priority of a process that has waited a long time. It is a standard way to reduce starvation; the exact guarantee depends on the aging policy.

Priority numbers are just a convention. Never assume that `1` is the highest unless the problem states it.

## 10. Comparison and exam traps

| Policy | Selection rule | Preemptive? | Common issue |
| --- | --- | --- | --- |
| FCFS | Earliest ready arrival | No | Convoy effect |
| SJF | Shortest next burst among ready processes | No, in this lesson | Long jobs may starve |
| SRTF | Shortest remaining burst | Yes | More switching; long jobs may starve |
| RR | Queue order with a fixed quantum | Yes | Small quantum increases switching overhead |
| Priority | Highest priority among ready processes | Either | Low-priority starvation |

For the **specific example and assumptions above**, the average waiting times are:

```text
FCFS                     4.75
Non-preemptive SJF       4.00
SRTF                     3.00
RR, q = 2                5.00
Non-preemptive priority  5.50
```

These are not universal rankings. Change the arrivals, bursts, priorities, quantum or overhead and the result can change.

### Watch for these mistakes

1. **Choosing a future process:** only select from processes that have already arrived and are ready.
2. **Forgetting CPU idle time:** if no process is ready, draw an idle interval until the next arrival.
3. **Using original burst in SRTF:** compare remaining CPU time.
4. **Mixing response and waiting:** response ends at the first start; waiting includes every ready-queue wait.
5. **Applying `WT = TAT - BT` blindly:** account for I/O and other blocked time when present.
6. **Ignoring tie rules:** state the convention when the problem does not give one.
7. **Ignoring context-switch cost:** include it if the question specifies it.
8. **Assuming the meaning of priority numbers:** check which direction is higher.

## 11. How to solve numerical questions

1. Write down arrival time, burst time and any priority or quantum.
2. State whether the algorithm is preemptive and note tie/boundary conventions.
3. Start at the earliest arrival. If nothing is ready, mark CPU **idle**.
4. At each decision point, list only ready processes.
5. For preemptive scheduling, update remaining time whenever a process runs.
6. Draw the Gantt chart and record each process's first start and completion.
7. Calculate TAT, WT and RT using the appropriate assumptions.
8. Check that CPU time assigned to each process equals its burst and that no process ran before arrival.
9. Compute averages only after checking each row.

## 12. Practice

Try each question before opening the answer.

### Question 1: SJF versus SRTF

Assume one CPU, no I/O or switching cost, and that each process has one CPU burst.

| Process | AT | BT |
| --- | ---: | ---: |
| P1 | 0 | 8 |
| P2 | 1 | 4 |
| P3 | 2 | 2 |

Draw the non-preemptive SJF and SRTF charts. Find each process's waiting time and the average waiting time.

<details>
<summary>Answer and explanation</summary>

**Non-preemptive SJF:** only P1 is ready at time 0, so it finishes first. P3 then has the shorter burst.

```text
0 |    P1    | 8 | P3 | 10 |  P2  | 14
```

- P1: CT 8, TAT 8, WT 0.
- P2: CT 14, TAT 13, WT 9.
- P3: CT 10, TAT 8, WT 6.
- Average WT = `(0 + 9 + 6) / 3 = 5`.

**SRTF:** P2 preempts P1 at time 1; P3 preempts P2 at time 2.

```text
0 | P1 | 1 | P2 | 2 | P3 | 4 |  P2  | 7 |    P1    | 14
```

- P1: CT 14, TAT 14, WT 6.
- P2: CT 7, TAT 6, WT 2.
- P3: CT 4, TAT 2, WT 0.
- Average WT = `(6 + 2 + 0) / 3 = 8/3`, approximately 2.67.

</details>

### Question 2: Round Robin

P1 and P2 arrive at time 0, in that queue order. Their bursts are 5 and 3. Use `q = 2`, one CPU, and zero context-switch cost. Find the chart and waiting times.

<details>
<summary>Answer</summary>

```text
0 | P1 | 2 | P2 | 4 | P1 | 6 | P2 | 7 | P1 | 8
```

- P1 completes at 8: TAT 8, WT `8 - 5 = 3`, RT 0.
- P2 completes at 7: TAT 7, WT `7 - 3 = 4`, RT 2.
- Average WT = 3.5.

</details>

### Question 3: Idle time

The CPU is free at time 0. P1 arrives at time 3 and needs 2 units. When does it complete, and what is its waiting time?

<details>
<summary>Answer</summary>

```text
0 | idle | 3 | P1 | 5
```

CT is 5, TAT is `5 - 3 = 2`, and WT is 0. P1 did not wait before it arrived.

</details>

### Question 4: Priority and starvation

A stream of high-priority jobs keeps arriving while a low-priority job waits. What problem can occur? Name one common technique to address it.

<details>
<summary>Answer</summary>

The low-priority job can suffer starvation. Aging gradually improves a waiting job's effective priority.

</details>

## 13. Quick revision

- **FCFS:** arrival order, non-preemptive.
- **SJF:** shortest ready burst, non-preemptive.
- **SRTF:** shortest remaining time, preemptive.
- **RR:** ready queue plus a time quantum.
- **Priority:** choose highest priority; can be preemptive or non-preemptive.
- **TAT:** completion minus arrival.
- **WT:** turnaround minus CPU burst only when there is no blocked time.
- **RT:** first start minus arrival.
- **Best habit:** draw the timeline and update the ready queue at every arrival, completion and relevant preemption.
