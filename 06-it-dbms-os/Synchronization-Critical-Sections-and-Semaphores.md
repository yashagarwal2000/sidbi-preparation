# OS Synchronization: Critical Sections and Semaphores

This lesson builds from the problem of a lost update to a bounded-buffer solution. It is aimed at SIDBI IT exam preparation; examples use **pseudocode**, not runnable C.

## 1. Why synchronization?

Processes or threads can run concurrently and share data. Their instructions may interleave because of scheduling or execute on different CPU cores. The final result should not depend accidentally on the timing of those instructions.

A **race condition** occurs when the outcome depends on the uncontrolled relative timing or order of concurrent operations on shared state.

Suppose shared `count = 0`, and threads A and B each perform `count = count + 1`. An increment is not necessarily atomic: it can involve a read, an addition, and a write.

| Step | A | B | Shared `count` |
|---|---|---|---:|
| 1 | Reads 0 into a local value | | 0 |
| 2 | | Reads 0 into a local value | 0 |
| 3 | Computes 1 and writes 1 | | 1 |
| 4 | | Computes 1 and writes 1 | 1 |

Both increments occurred, but the result is **1 rather than 2**: B overwrote A's update. A different interleaving, in which A finishes before B reads, gives 2. Source-level simplicity does not make an operation atomic.

## 2. Critical sections

A **critical section (CS)** is the part of a program that accesses shared data or a shared resource in a way that must not overlap with conflicting access by other participants.

```text
              shared data
                  |
       +----------+----------+
       |                     |
   Thread A              Thread B
   entry section         entry section
       |                     |
   critical section  <--- only one at a time
       |                     |
   exit section          exit section
       |                     |
   remainder section     remainder section
```

The **entry section** requests permission; the **exit section** releases it. The **remainder section** is everything else. Every conflicting access must follow the same synchronization protocol: protecting only some accesses is insufficient.

### Three classical solution requirements

These are requirements for a *critical-section solution*, not automatic promises of every semaphore or program using one.

1. **Mutual exclusion (safety):** at most one participant is in the protected CS at any instant.
2. **Progress (liveness):** if no participant is in the CS and some wish to enter, selection of the next entrant cannot be postponed indefinitely. Only participants interested in entering take part in that selection; a participant in its remainder section must not prevent others from entering.
3. **Bounded waiting (liveness):** after a participant requests entry, there is a finite bound on the number of times other participants may enter their CS before that request is granted. The exact bound depends on the algorithm.

Progress does not imply bounded waiting for each individual: the system may keep admitting someone while one unlucky requester starves. Liveness reasoning also needs appropriate assumptions, such as participants eventually leaving the CS and runnable participants getting CPU time; no algorithm can make progress if an occupant stops forever.

**Counterexample: strict alternation.** Let `turn` initially be A, and permit entry only when `turn` names the participant; on exit, set it to the other participant. This prevents simultaneous entry if followed correctly. However, if B is not interested and A finishes once, `turn` becomes B; A's next request waits for B even though the CS is empty. This violates **progress**.

## 3. Semaphores

A **semaphore** is a synchronization object that tracks permits and provides two **atomic** operations, traditionally called `wait`/`signal` or `P`/`V`:

```text
wait(S):   acquire one permit; if none is available, wait
signal(S): release one permit, possibly enabling a waiter
```

Think of permits as admission tickets:

```text
       wait(S)                        signal(S)
  entrant -----> [ permits: S ] -----> release / enable waiter
                 no permit? wait
```

The permit test and acquisition are one indivisible operation: two threads cannot both take the same single permit. Releasing a permit and coordinating with waiters is atomic too. This is a conceptual interface, **not** an implementation such as an unprotected `if (S > 0) S--`; that would itself have a race.

In a blocking implementation, an unsuccessful `wait` suspends the caller until it can acquire a permit. A `signal` can make a waiter eligible to run; it does not mean that waiter runs immediately. Implementations may represent waiters and internal counts differently, including using negative internal values. The conceptual available-permit model need not expose those details.

Unless a specific implementation documents otherwise, do **not** assume FIFO order, fairness, bounded waiting, or that a newly enabled waiter wins the next permit. An unfair semaphore can let one thread wait indefinitely while others repeatedly acquire. Correctly paired synchronization operations also provide the memory visibility/order needed for protected data; ordinary unsynchronized reads and writes are not a substitute.

### Binary versus counting

| Feature | Binary semaphore | Counting semaphore |
|---|---|---|
| Conceptual available permits | 0 or 1 | 0 up to a supported limit |
| Typical use | One-at-a-time admission or an event | Count available items, slots, or identical resources |
| Example initialization | `gate = 1` for an initially free gate; `event = 0` for an event not yet signaled | `slots = N` for N initially free slots |

The protocol must pair operations correctly. Some APIs enforce a binary limit, while an ordinary counting semaphore initialized to 1 may exceed 1 if incorrectly signaled multiple times. A semaphore is not automatically an ownership-enforcing mutex: depending on the API, one thread may signal a semaphore that another thread waited on. A mutex normally has an **owner**, and only that owner may unlock it. Mutexes are usually preferable for protecting a critical section; semaphore signaling is also useful between different threads.

## 4. Protecting a critical section with a binary semaphore

Initialize the shared semaphore **once**, before the threads start:

```text
binary semaphore gate = 1
shared count = 0

each thread:
    wait(gate)
    count = count + 1       // critical section
    signal(gate)
    do other work           // remainder section
```

If A acquires the only permit, B cannot successfully acquire it until a signal makes a permit available. Thus the protected increments do not overlap and, if both complete, `count` becomes 2. In real code, ensure release even on errors or early exit, using the language's supported cleanup mechanism.

**Do not overclaim:** the semaphore protocol supplies mutual exclusion when used consistently. Progress and bounded waiting require additional assumptions about scheduling, eventual release, and semaphore implementation/algorithm; a generic semaphore does not promise fairness.

## 5. Bounded buffer: producer and consumer

A producer creates items; a consumer removes them. The buffer can hold at most `N` items, where `N > 0`. A producer must not insert into a full buffer; a consumer must not remove from an empty buffer.

```text
                       bounded buffer, capacity N
  producer --insert--> [ slot | slot | ... | slot ] --remove--> consumer
                 ^                                      ^
          wait for empty slot                    wait for full slot

  empty = free-slot permits   full = available-item permits
  mutex = exclusive access to buffer and its indices
```

Initially the buffer is empty. Create these **shared** semaphores once before starting any producer or consumer:

```text
counting semaphore empty = N
counting semaphore full  = 0
binary semaphore   mutex = 1
```

Use the following pseudocode. `insert` and `remove` update the shared buffer and its indices. `produce` and `consume` do not access the shared buffer.

```text
producer, repeated:
    item = produce()
    wait(empty)          // reserve a free slot; may block
    wait(mutex)          // enter buffer critical section
    insert(item)
    signal(mutex)        // leave buffer critical section
    signal(full)         // publish one available item

consumer, repeated:
    wait(full)           // reserve an available item; may block
    wait(mutex)          // enter buffer critical section
    item = remove()
    signal(mutex)        // leave buffer critical section
    signal(empty)        // publish one free slot
    consume(item)
```

Assume each successful reservation eventually completes and is matched by its corresponding signal, participants do not fail midway, and buffer operations complete. For real systems, cancellation and errors require careful cleanup, including returning a reservation when appropriate.

### Why the order works

- `empty` prevents too many insertions; `full` prevents removal before an item is available. `mutex` makes the actual buffer and index updates mutually exclusive, including with multiple producers or consumers.
- Wait for a slot/item **before** acquiring `mutex`. A blocked producer or consumer then does not hold the lock needed by its counterpart.
- Release `mutex` before signaling the opposite permit. The data change is already complete when the permit is published. This arrangement lets the newly enabled participant acquire the mutex without waiting for the signaling participant to release it.
- Producers can produce and consumers can consume concurrently **outside** the buffer CS. Different participants may reserve permits and do other work concurrently, but their `insert` and `remove` operations do not overlap.

For `N = 2`, one possible execution is:

| Event | Buffer | Available `empty` | Available `full` |
|---|---|---:|---:|
| Initially | `[]` | 2 | 0 |
| Producer reserves, inserts A, publishes | `[A]` | 1 | 1 |
| Producer reserves, inserts B, publishes | `[A, B]` | 0 | 2 |
| Consumer reserves, removes A, publishes space | `[B]` | 1 | 1 |

These rows show completed operations, with no pending reservations. Between those points, `empty + full` need not equal `N`: a permit can be reserved or a completed buffer change may not yet have been published. The important invariant is that reserved slots/items and unpublished changes are accounted for as well; the protocol never inserts beyond capacity or removes an unavailable item.

### A deadlock caused by reversing the waits

Suppose a producer instead executes `wait(mutex)` **before** `wait(empty)`, and the buffer is full:

```text
Producer: owns mutex -> waits for empty
Consumer: can reserve full -> waits for mutex
```

The consumer cannot remove an item and signal `empty` until it gets `mutex`; the producer will not release `mutex` until `empty` becomes available. Both wait forever. The symmetric mistake on the consumer side can deadlock when the buffer is empty. Taking the availability permit first avoids this particular lock/permit cycle.

## 6. Common pitfalls and exam distinctions

- **Deadlock:** participants wait in a cycle for events or resources that the cycle itself prevents. Consistent lock ordering and avoiding blocking for a buffer permit while holding its mutex help prevent particular deadlocks, not every possible deadlock.
- **Starvation:** one participant waits indefinitely while others continue. An unfair semaphore or scheduler can cause this even without deadlock. FIFO or another fairness guarantee must be stated, not assumed.
- **Busy waiting versus blocking:** a spin wait repeatedly checks a condition and consumes CPU while waiting. A blocking wait suspends the caller and incurs wake-up/scheduling overhead. Semaphores can be implemented with blocking or spinning; their name alone does not determine which.
- **Wrong initialization:** `mutex = 0` initially prevents anyone from entering; `full = N` incorrectly claims the empty buffer contains N items; `empty = 0` incorrectly claims it has no free space.
- **Missing or extra signals:** missing one can leave waiters stuck; an extra one can invent a permit and break the resource or mutual-exclusion invariant. A counting semaphore initialized to 1 is not safe as a lock if accidental extra signals raise it above 1.
- **`signal` without the intended work:** advertising an item before inserting it, or a free slot before removing an item, can let another participant act on a false claim. Reservation and publication must match the actual state changes.
- **Semaphore versus mutex:** a semaphore has permits and is useful for both resource counting and signaling; a mutex is an ownership-based lock. Do not assume a semaphore automatically detects wrong-thread releases or supplies mutex-specific features.
- **Atomicity scope:** `wait` and `signal` are atomic, but the operations *between* them are protected only if every conflicting participant uses the same protocol.

## 7. Quick practice

Try each question before reading its answer. Unless stated otherwise, assume all operations described complete successfully.

1. **Two threads increment a shared zero once each without synchronization. What final values can the interleaving in section 1 produce?**  
   **Answer:** 1 for the shown lost-update interleaving; 2 if one completes its increment before the other reads. With exactly those read/write steps, these are the possible final values.

2. **Which requirement does strict alternation violate when the other participant stays in its remainder section?**  
   **Answer:** Progress: a participant can be blocked even while the CS is empty and nobody else wants entry.

3. **Does a semaphore initialized to 1 automatically guarantee bounded waiting?**  
   **Answer:** No. Correct pairing can provide mutual exclusion, but bounded waiting depends on the algorithm, scheduling assumptions, and the semaphore's fairness guarantees.

4. **For an initially empty buffer of capacity 5, initialize the three semaphores.**  
   **Answer:** `empty = 5`, `full = 0`, `mutex = 1`.

5. **Why must the producer wait on `empty` before `mutex` in this solution?**  
   **Answer:** If the buffer is full, waiting on `empty` while holding `mutex` prevents a consumer from removing an item and freeing a slot, causing deadlock.

6. **Can a producer produce an item while a consumer consumes another? Can their buffer updates overlap?**  
   **Answer:** Production and consumption outside the CS can overlap. Their protected buffer updates cannot overlap under the shared `mutex`.

7. **Does `signal(full)` immediately execute a blocked consumer?**  
   **Answer:** No. It makes a permit available or enables a waiter, depending on implementation; scheduling and waiter selection determine what runs next.

8. **Does `empty + full = N` always hold at every instant?**  
   **Answer:** No. It holds at the completed-operation checkpoints above, but an in-flight reservation or an unpublished change can temporarily reduce the sum of available permits.

### Revision checklist

Remember: **protect shared state; reserve before locking; update before publishing; do not infer fairness from the word semaphore.**
