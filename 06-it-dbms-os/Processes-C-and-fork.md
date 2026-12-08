# Processes, C, and fork()

A calm, step-by-step operating systems lesson, from fundamentals to more advanced ideas.

Use this file for revision. Read the sections in order the first time; use the contents to revisit individual concepts later.

## Contents

1. [Program versus process](#1-program-versus-process)
2. [What a process contains](#2-what-a-process-contains)
3. [Scheduling and process states](#3-scheduling-and-process-states)
4. [The C basics you need](#4-the-c-basics-you-need)
5. [What fork does](#5-what-fork-does)
6. [Understanding the return value](#6-understanding-the-return-value)
7. [A complete C example](#7-a-complete-c-example)
8. [Separate variables after fork](#8-separate-variables-after-fork)
9. [Copy-on-write](#9-copy-on-write)
10. [Counting processes](#10-counting-processes)
11. [Output buffering and inherited files](#11-output-buffering-and-inherited-files)
12. [fork, exec, and waitpid](#12-fork-exec-and-waitpid)
13. [Zombies and orphans](#13-zombies-and-orphans)
14. [Quick revision](#14-quick-revision)
15. [Practice with answers](#15-practice-with-answers)

## 1. Program versus process

**A program is stored instructions. A process is a running instance of a program.**

Think of cooking:

- The recipe is the program.
- Someone following the recipe is the running process.
- The CPU executes the instructions.
- The operating system manages execution and resources.

One program can have several running instances:

```text
                Program
            [C executable]
                  |
          +-------+-------+
          |               |
      Process A       Process B
      Instance 1      Instance 2
```

Same program does not mean same process.

Each process has a **PID**, a process identifier. Example PID numbers in this lesson are illustrative, not values your machine must produce.

## 2. What a process contains

A process is more than its code.

```text
              PROCESS MEMORY
    +-----------------------------+
    | Code / text                 | Instructions
    +-----------------------------+
    | Global and static data      | Long-lived variables
    +-----------------------------+
    | Heap                        | Dynamic allocations
    |                             | e.g. malloc()
    +-----------------------------+
    | Stack                       | Function calls and
    |                             | local variables
    +-----------------------------+
```

This is a conceptual picture, not an exact memory layout.

The OS also tracks:

- PID and parent PID.
- CPU registers and execution context.
- Scheduling state.
- Open file descriptors.
- Other resources and accounting information.

The **program counter** identifies the next instruction to execute.

## 3. Scheduling and process states

On a single CPU core, one thread executes at a time. The scheduler switches between runnable work.

```text
Time ------------------------------------------------->

CPU:  [Process A] [Process B] [Process A] [Process C]
```

- **Concurrency:** tasks make progress during overlapping periods.
- **Parallelism:** tasks execute simultaneously, for example on different cores.
- **Context switch:** saving one execution context and restoring another.

### Basic states

```text
                    Scheduler selects
       +-------+ ----------------------> +---------+
       | Ready |                         | Running |
       +-------+ <---------------------- +---------+
           ^          Preempted               |
           |                                  | Waits for I/O
           | Event completes                  v
           |                             +---------+
           +-----------------------------| Waiting |
                                         +---------+

       Running ---- Finishes ----> Terminated
```

**Ready** means the process can run but is waiting for CPU time.

**Waiting** means it cannot proceed until an event occurs, such as input becoming available.

## 4. The C basics you need

A normal hosted C program begins execution at `main()`.

```c
#include <stdio.h>

int main(void)
{
    printf("Hello\n");
    return 0;
}
```

```text
C source
   |
   | Compile
   v
Executable program
   |
   | Launch
   v
Running process
   |
   v
main()
```

For this lesson, remember:

- A variable holds a value.
- Statements normally execute in sequence.
- `if` chooses a branch.
- A function can return a value.
- `return` from `main()` terminates that process normally.

**Platform:** `fork()` is a POSIX interface used on Linux and other Unix-like systems. It is not a native Windows C interface. On Windows, run these examples inside WSL.

## 5. What fork does

**`fork()` creates a child process from the process that calls it.**

The original process is the **parent**.

```text
BEFORE:

       Parent process
          PID 4200
              |
           fork()

AFTER SUCCESS:

       Parent process
          PID 4200
              |
              +--------------------+
              |                    |
              v                    v
       Parent continues      Child continues
          PID 4200              PID 4201
```

The most important rule:

> Both processes continue from the point where fork() returns. The child does not restart from main().

Statements before the call are not executed again merely because a child was created.

## 6. Understanding the return value

One successful call produces a return in each of two processes.

| Where the call returns | Return value |
| --- | --- |
| Parent | Child's PID, a positive number |
| Child | `0` |
| Failure, in the original process | `-1`; no child was created |

```text
                  pid = fork()
                       |
          +------------+------------+
          |                         |
       Parent                     Child
    pid = child PID              pid = 0
          |                         |
       pid > 0                   pid == 0
```

**The child's actual PID is not zero.** Zero is the return value of `fork()` inside the child.

Use `getpid()` to obtain the calling process's actual PID, and `getppid()` to obtain its current parent's PID.

## 7. A complete C example

Save this code as `fork_demo.c` inside a Linux or WSL environment to try it.

```c
#include <errno.h>
#include <stdio.h>
#include <stdlib.h>
#include <sys/types.h>
#include <sys/wait.h>
#include <unistd.h>

int main(void)
{
    pid_t pid = fork();

    if (pid == -1) {
        perror("fork");
        return EXIT_FAILURE;
    }

    if (pid == 0) {
        printf("Child: my PID is %ld\n", (long)getpid());
        return EXIT_SUCCESS;
    }

    printf("Parent: my PID is %ld, child PID is %ld\n",
           (long)getpid(), (long)pid);

    pid_t waited;
    do {
        waited = waitpid(pid, NULL, 0);
    } while (waited == -1 && errno == EINTR);

    if (waited == -1) {
        perror("waitpid");
        return EXIT_FAILURE;
    }

    printf("Parent: child has finished\n");
    return EXIT_SUCCESS;
}
```

### Meaning of the unfamiliar pieces

| Code | Meaning |
| --- | --- |
| `pid_t` | Type used for process IDs |
| `getpid()` | Gets the calling process's PID |
| `perror()` | Prints a description of the current error |
| `waitpid(pid, NULL, 0)` | Waits for this child and reaps it, without requesting its status |
| `errno == EINTR` | The wait was interrupted by a signal; retry it |
| `EXIT_SUCCESS` | Successful termination |
| `(long)` with `%ld` | Prints the PID as a `long` |

### Trace

1. The original process enters `main()`.
2. It calls `fork()`.
3. On success, the parent receives the child's PID; the child receives zero.
4. The child takes the `pid == 0` branch, prints, and terminates.
5. The parent prints its message and calls `waitpid()`.
6. Once the child has terminated and been reaped, the parent prints its final message.

```text
Parent                              Child
------                              -----
pid == 0 is false                   pid == 0 is true
Print parent message                Print child message
waitpid()                           return
   |
   | Child has terminated
   v
Print "child has finished"
```

### Possible output

```text
Parent: my PID is 4200, child PID is 4201
Child: my PID is 4201
Parent: child has finished
```

The first two lines may appear in the opposite order. The final parent message is reached only after the child terminates.

If the child has already terminated by the time the parent calls `waitpid()`, the parent does not need to block waiting for it to finish.

### Compile and run

```bash
gcc -Wall -Wextra -std=c11 fork_demo.c -o fork_demo
./fork_demo
```

These are study examples. They have not been compiled or executed as part of creating this note.

## 8. Separate variables after fork

Ordinary variables are separate after `fork()`.

Initially, both processes see the same values. Changing a normal variable in one process does not change it in the other.

The following is an illustrative fragment inside `main()`, using the headers above:

```c
int x = 10;
pid_t pid = fork();

if (pid == -1) {
    perror("fork");
    return EXIT_FAILURE;
}

if (pid == 0) {
    x = 20;
    printf("Child: x = %d\n", x);
    return EXIT_SUCCESS;
}

pid_t waited;
do {
    waited = waitpid(pid, NULL, 0);
} while (waited == -1 && errno == EINTR);

if (waited == -1) {
    perror("waitpid");
    return EXIT_FAILURE;
}

printf("Parent: x = %d\n", x);
```

Expected values:

```text
Child: x = 20
Parent: x = 10
```

```text
Immediately after fork:

     Parent memory          Child memory
     +-----------+          +-----------+
     | x = 10    |          | x = 10    |
     +-----------+          +-----------+

After the child changes x:

     Parent memory          Child memory
     +-----------+          +-----------+
     | x = 10    |          | x = 20    |
     +-----------+          +-----------+
```

Waiting does not make their variables shared.

Processes exchange information using mechanisms such as pipes, sockets, or explicitly shared memory.

## 9. Copy-on-write

On modern Linux systems, `fork()` generally uses **copy-on-write** rather than immediately copying every memory page.

```text
Initially:

Parent virtual memory ----+
                          +----> Same physical memory page
Child virtual memory -----+

After the child writes to that page:

Parent virtual memory ---------> Original page
Child virtual memory ----------> Private copied page
```

The OS can share physical pages initially while preserving separate ordinary memory from the program's perspective.

Keep these two ideas distinct:

- **Programming model:** separate ordinary memory.
- **Implementation:** physical pages can initially be shared.

Explicit shared-memory mappings are different: they are designed to let changes be visible across processes.

## 10. Counting processes

Consider this simplified fragment:

```c
fork();
fork();
printf("Hello\n");
```

For counting exercises only, assume every call succeeds. Real programs must check errors and manage their children.

### First call

```text
       P
       |
     fork
     /  \
    P    C1
```

There are now two processes.

### Second call

Both existing processes reach the next call:

```text
       P              C1
       |               |
     fork            fork
     /  \            /  \
    P   C2          C1   C3
```

There are now four processes. Each executes `printf()`, so `Hello` is printed four times.

### Formula and its limits

For `n` unconditional sequential calls, reached by every existing process, with all calls successful:

```text
Total processes = 2^n
New processes   = 2^n - 1
```

| Calls | Total processes | Newly created |
| --- | --- | --- |
| 0 | 1 | 0 |
| 1 | 2 | 1 |
| 2 | 4 | 3 |
| 3 | 8 | 7 |

Branches, early exits, and failed calls change the count.

**Safety:** never run uncontrolled loops that repeatedly call `fork()`. They can exhaust system resources.

## 11. Output buffering and inherited files

### Scheduling does not guarantee output order

After a successful fork, the scheduler decides which process runs next.

`sleep()` is not a reliable substitute for synchronization. Use `waitpid()` when the parent needs to wait for the child to finish.

### Buffered output can be duplicated

Consider this simplified fragment:

```c
printf("Before fork");
fork();
```

If the text is still in the C output buffer when the fork occurs, both processes inherit a copy of the buffer.

```text
Before fork:
    Parent buffer: ["Before fork"]

After fork:
    Parent buffer: ["Before fork"]
    Child buffer:  ["Before fork"]
```

If both processes later terminate normally and flush their buffers, the text may appear twice.

To avoid inheriting pending output, flush it before forking:

```c
if (fflush(stdout) == EOF) {
    perror("fflush");
    return EXIT_FAILURE;
}
```

A newline often flushes terminal output, but does not guarantee flushing in every situation, especially when output is redirected.

This is why counting print calls and counting visible output can differ when output was buffered before a fork.

### Inherited file descriptors

Ordinary memory is separate, but inherited file descriptors can refer to the same underlying **open file description**.

For example, parent and child can share a file offset.

Separate processes do not mean every resource is completely independent.

## 12. fork, exec, and waitpid

| Operation | Purpose |
| --- | --- |
| `fork()` | Creates a child process |
| `exec()` family | Replaces the current process's program |
| `waitpid()` | Waits for and reaps a child |

A simplified shell launching a foreground command:

```text
Shell process
     |
   fork()
     |
     +-----------------------------+
     |                             |
Parent shell                  Child process
     |                             |
  waitpid()                    exec(command)
     |                             |
     |                        Runs new program
     |                             |
     |                         Terminates
     v
Shell continues
```

**`exec()` does not create another process.** It replaces the program in the existing process, retaining its PID.

A successful `exec()` does not return to the old program. If it returns, it failed, and the program must handle that error.

### Advanced caution: threads

If a multithreaded process calls `fork()`, the child contains only the thread that called it. Locks held by other threads can remain locked in the copied memory.

In that child, only async-signal-safe operations are permitted until an `exec()` call. The simple examples in this note assume a single-threaded program.

## 13. Zombies and orphans

### Zombie

A child has terminated, but its parent has not yet collected its termination status.

```text
Child terminates
      |
      v
OS retains a small termination record
      |
      | Parent calls wait() or waitpid()
      v
Record is collected
```

A zombie is not still executing. It is not a complete running process with all its original memory.

### Orphan

A child is still alive when its parent exits.

On Linux, it is reparented to an appropriate subreaper or ultimately the relevant init process.

```text
Parent exits
      |
      v
Child remains alive
      |
      v
Child gets a new parent
```

Memory aid:

- **Zombie:** child finished; status has not been collected.
- **Orphan:** parent finished while child remains alive.

## 14. Quick revision

1. A process is a running program instance.
2. `fork()` creates a child process.
3. Both continue after the call; the child does not restart `main()`.
4. Parent receives the child's PID; child receives zero.
5. On failure, the original process receives `-1`, and no child is created.
6. Ordinary variables are separate after the fork.
7. Parent/child execution order is not guaranteed.
8. `waitpid()` waits for and reaps a child.
9. `exec()` replaces a program; it does not create another process.
10. Count processes by tracing which ones actually reach each call.

## 15. Practice with answers

For these fragments, assume all forks succeed. They illustrate control flow, not complete runnable programs.

### Exercise A: Print counts

```c
fork();
printf("A\n");
fork();
printf("B\n");
```

Predict the number of processes reaching each print.

<details>
<summary>Answer</summary>

- Two processes execute the `A` print.
- Four processes execute the `B` print.
- Four processes exist after the second fork.
- The exact overall output order is not fixed.
- Each individual process executes its instructions in order, but output from different processes can interleave.

</details>

### Exercise B: Only the child forks again

```c
pid_t pid = fork();

if (pid == 0) {
    fork();
}

printf("Hello\n");
```

<details>
<summary>Answer</summary>

There are three processes:

```text
Original parent P
      |
      +---- Child C
                |
                +---- Grandchild G
```

Only C reaches the second fork. P does not.

All three execute the print, so `Hello` is printed three times.

</details>

### Exercise C: Variable values

Before a fork, `x` is 5. Afterward, the child sets its ordinary local variable `x` to 99. The parent waits for the child and then prints its own `x`.

<details>
<summary>Answer</summary>

The parent prints 5. The child's change does not modify the parent's ordinary variable, and waiting does not copy the child's memory back.

</details>

### Exercise D: Return value versus PID

Inside the child, `pid = fork()` has returned zero. Decide whether `getpid()` also returns zero.

<details>
<summary>Answer</summary>

No. Zero identifies the child branch of the fork return. `getpid()` returns the child's actual process identifier.

</details>

## How to revise this topic

1. Explain program versus process in your own words.
2. Draw one successful fork and label both return values.
3. Trace the complete C example without looking at the explanation.
4. Predict the practice answers before revealing them.
5. Review buffering, copy-on-write, and exec only after the basic fork picture feels clear.

**Core habit:** at each fork, split every process that reaches it into a parent path and a child path.
