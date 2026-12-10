# Banker's Algorithm

Start with the example of four identical devices. The three-resource exam question uses the same idea, just with more columns.

## 1. What problem does it solve?

Processes sometimes need resources such as devices or memory buffers to finish. A process can hold some resources while waiting for more.

Imagine A holds the only printer and needs the scanner. B holds the only scanner and needs the printer. If neither releases what it holds while waiting, both are stuck. This is a **deadlock**.

Banker's algorithm is for **deadlock avoidance**. Before granting a request, the OS asks:

> If I grant this request now, is there still some order in which every process could finish and return its resources?

Like a banker deciding whether to make a loan, it checks not just what it can lend now, but what it can lend *safely*.

## 2. Learn four terms

Imagine the OS has **4 identical devices**. P1 already holds 2 and P2 holds 1, so only 1 device is free.

| Process | Allocation: already holds | Max: most it may need in total | Need: most it could still ask for |
| --- | ---: | ---: | ---: |
| P1 | 2 | 3 | 1 |
| P2 | 1 | 3 | 2 |

```text
Need = Max - Allocation
Available = number of free devices now = 4 - (2 + 1) = 1
```

`Max` is not an extra request. P1 may need **3 in total**, so with 2 already in hand, it could ask for **1 more**.

## 3. Can everyone finish?

For this check, make a temporary copy of `Available` called **Work**. The OS is only simulating; it does not take devices away or actually run the processes in this order.

1. **Start with `Work = 1`.** P1 needs at most 1 more, so P1 could finish. P2 needs up to 2 more, so we cannot guarantee it could finish first.
2. **Pretend P1 finishes.** P1 borrows the 1 free device, finishes with 3, and returns all 3. There are now `1 - 1 + 3 = 3` free devices.
3. **Pretend P2 finishes.** With 3 free, P2's need of 2 fits. P2 borrows 2 and returns 3. All 4 devices are free again.

```text
Work = 1 -- P1 can finish --> Work = 3 -- P2 can finish --> Work = 4
```

**P1 -> P2** is a **safe sequence**. It is one possible order, not an order the CPU scheduler must follow.

### Why do we add Allocation, not Max or Need?

The devices a process borrows during the simulation come out of `Work` and then go right back. The **net gain** is only the devices it held before we began simulating its finish.

```text
P1 borrows 1 and returns 3:  -1 + 3 = +2 (P1's existing Allocation)

Safety-check shortcut: Work = Work + Allocation of the process that finishes
```

## 4. Safe, unsafe, and deadlocked

Suppose **P2 requests 1 more device** in the original state. The OS has one free, but that alone does not make the request safe.

| If P2's request is tentatively granted | Allocation | Need |
| --- | ---: | ---: |
| P1 | 2 | 1 |
| P2 | 2 | 1 |

`Work = Available = 0`. Both could still ask for 1 more, and neither can be guaranteed to finish first. The resulting state is **unsafe**, so the OS undoes the tentative grant and makes P2 wait.

| Term | Meaning |
| --- | --- |
| **Safe** | At least one sequence lets all processes finish even if they ask for their remaining maximum needs. |
| **Unsafe** | No such guaranteed sequence exists. Deadlock is possible, but the processes are not necessarily blocked now. |
| **Deadlocked** | Some processes are already stuck waiting for resources that the others in the stuck group cannot release. |

That difference is the reason for the word **avoidance**: the OS rejects unsafe grants *before* a deadlock happens.

### Request check, in exam order

1. If `Request > Need` in any resource type, the process exceeded its declared maximum.
2. If `Request > Available` in any resource type, the process must wait; the OS cannot grant it now.
3. Otherwise, **tentatively** subtract the request from `Available`, add it to the process's `Allocation`, and subtract it from the process's `Need`.
4. Run the safety check. Keep the grant if safe. Otherwise undo the changes and make the process wait.

## 5. Multiple resource types

With resources A, B and C, compare each column separately. A process can be chosen only if **every** entry of its `Need` is less than or equal to the corresponding `Work` entry.

```text
Need = (2, 1, 2)        Work = (1, 3, 2)

A:  2 <= 1?  No
B:  1 <= 3?  Yes
C:  2 <= 2?  Yes

Result: Cannot choose this process; extra B cannot replace missing A.
```

To check a state by hand:

1. Calculate `Need = Max - Allocation` for every row and set `Work = Available`.
2. Pick an **unfinished** process whose need fits `Work` in every column. Equality is allowed.
3. Pretend that process finishes. Add its `Allocation` to `Work`, mark it finished, and record it in the sequence.
4. Repeat. If every process finishes in the simulation, the state is safe. If some remain and **none** of them fits, it is unsafe.

If two processes fit, either can go next: finishing a process only increases or leaves unchanged the amount of each resource in `Work`. To check a specific answer option, though, follow that option's order exactly.

## 6. Worked SIDBI example: OS Q17

Use this to check your work after trying [OS Q17](os.md#q17-use-the-bankers-algorithm-on-the-following-state-resource-types-a-b-c-where-available--0-1-2-which-sequence-is-a-safe-sequence).

The initial `Available` is `(0, 1, 2)`. Calculate `Need` by subtracting the `Allocation` from `Max` in each column.

| Process | Allocation | Max | Need |
| --- | --- | --- | --- |
| P0 | (1, 0, 1) | (4, 2, 3) | (3, 2, 2) |
| P1 | (2, 1, 0) | (3, 2, 2) | (1, 1, 2) |
| P2 | (0, 1, 1) | (2, 3, 3) | (2, 2, 2) |
| P3 | (1, 0, 0) | (1, 1, 2) | (0, 1, 2) |
| P4 | (0, 0, 2) | (2, 1, 4) | (2, 1, 2) |

**First decision:** only P3 fits. At the start there are zero free units of A, and every other process needs at least one more A. P3's Need equals Work exactly, so it qualifies.

| Step | Work before | Process that can finish | Allocation returned (net) | Work after |
| ---: | --- | --- | --- | --- |
| 1 | (0, 1, 2) | P3 | (1, 0, 0) | (1, 1, 2) |
| 2 | (1, 1, 2) | P1 | (2, 1, 0) | (3, 2, 2) |
| 3 | (3, 2, 2) | P2 | (0, 1, 1) | (3, 3, 3) |
| 4 | (3, 3, 3) | P0 | (1, 0, 1) | (4, 3, 4) |
| 5 | (4, 3, 4) | P4 | (0, 0, 2) | (4, 3, 6) |

**Safe sequence: P3 -> P1 -> P2 -> P0 -> P4 (option c).**

- Option (a) fails immediately: P1 needs 1 A but Work has 0.
- After P3, Work has only 1 A. Options (b) and (d) fail on their second process: P0 needs 3 A and P4 needs 2 A.
- Option (e) is false because option (c) is a valid safe sequence.

## 7. Practice

### A. One resource type

There are 5 devices. P1 holds 2 and has a Max of 5. P2 holds 1 and has a Max of 3. Find the starting `Work`, both needs, and a safe sequence if one exists.

<details>
<summary>Answer</summary>

`Work = 5 - (2 + 1) = 2`. P1 needs 3 more and P2 needs 2 more. P2 fits exactly and would return its allocation of 1, giving `Work = 3`. Now P1 fits and would return its allocation of 2, giving `Work = 5`. The state is safe: **P2 -> P1**.

</details>

### B. Check each column

`Work = (1, 2)`. X has `Need = (2, 0)`. Y has `Need = (1, 2)` and `Allocation = (1, 0)`. Which can finish first? Can the other then finish?

<details>
<summary>Answer</summary>

Y fits exactly. X cannot go first because it needs 2 units of A and Work has only 1. After Y, `Work = (1, 2) + (1, 0) = (2, 2)`, so X fits. **Y -> X** is safe.

</details>

**Remember:** Subtract to find `Need`. Compare each column with `Work`. After a simulated finish, add back `Allocation`.
