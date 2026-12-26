# Hashing: which locker should I try first?

[Study order](README.md) | [Retry Q20–Q21](dsa.md)

Imagine ten lockers numbered **0 to 9**. To store a student's file, try the locker matching the last digit of their roll number. For roll 42, go straight to locker 2.

## 1. How the slot is chosen

- **Key:** the identifier you look up, here 42.
- **Hash table:** the collection of slots.
- **Hash function:** the rule for choosing a starting slot. Here `h(k) = k mod 10`.

`mod` means remainder. `42 = 4 × 10 + 2`, so the home slot is 2. For 52 it is also 2. Two different keys choosing the same home slot is a **collision**. Neither file should overwrite the other.

## 2. Linear probing: walk to the next free locker (Q20)

Try the home slot. If occupied by a different key, move one step right. After slot 9, wrap to 0. Each slot inspected is one **probe**, including the first.

| Key | Home | Slots tried in order | Store at |
|---|---:|---|---:|
| 42 | 2 | 2 | 2 |
| 15 | 5 | 5 | 5 |
| 52 | 2 | 2, 3 | 3 |
| 23 | 3 | 3, 4 | 4 |
| 35 | 5 | 5, 6 | 6 |
| 92 | 2 | 2, 3, 4, 5, 6, 7 | 7 |
| 18 | 8 | 8 | 8 |
| 62 | 2 | 2, 3, 4, 5, 6, 7, 8, 9 | 9 |

```text
Slot:    0   1   2   3   4   5   6   7   8   9
Key:     -   -  42  52  23  15  35  92  18  62
```

Why doesn't 23 get slot 3? Although 3 is its home, 52 already took it. **Insertion order matters.** For 62, distinguish the three numbers: home **2**, final slot **9**, probes **8**.

## 3. Finding a file again

Search for 52 using the same rule: start at 2, see 42, move to 3 and find 52. In a table without deletions, a never-used slot tells you the key is absent. Stop after a full pass if the table is full.

Suppose 42 is removed. Marking slot 2 as never used would make a search stop before 52. One solution is a **deleted marker**: continue past it when searching. This is why a deleted slot and a never-used slot can mean different things.

## 4. Other ways to handle collisions (Q21)

| Method | What to do | What to remember |
|---|---|---|
| Linear probing | Try offsets 0, 1, 2, 3, ... | Long occupied runs grow together: **primary clustering** |
| Quadratic probing | Try offsets such as 0, 1, 4, 9, ... | Breaks up runs, but same-home keys follow the same path: **secondary clustering** |
| Double hashing | A second function picks the step size for the key | Different steps reduce both effects; a step coprime to table size visits every slot |
| Separate chaining | Keep a collection in each bucket | Several files can share one bucket |

The first three are **open addressing**: keys live in the slots themselves. With chaining, the keys from Q20 whose last digit is 2 could all sit in a single list:

```text
Bucket 2 → 42 → 52 → 92 → 62
```

**Load factor** = number of stored keys divided by number of slots or buckets. Eight keys and ten slots give `8/10 = 0.8`. Open addressing cannot hold 12 keys in 10 slots without growing. Chaining can: its load factor would be 1.2.

With a good distribution and controlled load, lookup is typically O(1) on average. If every key falls in one long chain, a lookup there can take O(n). Fast average does not mean guaranteed constant time.

## Try without looking

1. Five empty slots, `h(k) = k mod 5`. Insert 9, 14, 19 by linear probing. Where does each go?
2. For those three keys, how many probes find 19?
3. Can six keys fit in five buckets with chaining? Find the load factor.

<details><summary>Check your reasoning</summary>

1. All start at 4. Store 9 at 4, wrap to 0 for 14, then use 1 for 19.
2. Three: 4, 0, 1.
3. Yes. `6/5 = 1.2`.

</details>

**Retry [Q20–Q21](dsa.md).** Draw ten empty slots before inserting anything. Next: [graphs](Graphs-and-Shortest-Paths.md).
