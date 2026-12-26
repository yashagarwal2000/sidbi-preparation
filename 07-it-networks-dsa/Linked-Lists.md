# Linked lists: follow the arrows

[Study order](README.md) | [Retry Q9–Q10](dsa.md)

Imagine a treasure hunt. The first card says "10 points. Next card: library." At the library, the second says "20 points. Next card: canteen." To find the third card, you must follow the first two clues.

## 1. What is a node?

Each card is a **node**. It holds a value and a reference (a link telling you where the next node is). The reference is not the next node's value.

```text
head
 ↓
[10 | next] → [20 | next] → [30 | null]
 first          second        tail
```

- `head` tells you where to start. The **tail** is the last node.
- `null` means there is no next node.
- A **singly linked** list has forward links only. A **doubly linked** list also has a link back from each node to its predecessor.

In an array you can jump to index 2, the third item. In this list you start at 10, follow one link to 20 and another to 30. Reaching the last item can take `n - 1` hops: **O(n)**.

## 2. Finding a place versus changing a link

Suppose you already have the node holding 20. Insert 25 after it.

```text
Before: 10 → 20 ─────→ 30 → null
Step 1:      25 ─────→ 30    (save the way to 30 first)
Step 2: 10 → 20 → 25 → 30 → null
```

1. Give 25 the link that 20 currently holds.
2. Change 20's link to point to 25.

Two link changes take **O(1)** even in a million-node list. But if all you have is the head and the instruction "find 20", searching can take **O(n)** first.

## 3. A list that never ends (Q9)

Normally, following links eventually reaches `null`. A **cycle** means a link takes you back to a node you already visited.

```text
A → B → C → D
    ↑       |
    └───────┘
```

The path is `A, B, C, D, B, C, D, ...`. How can we detect this without keeping a list of every visited node?

**Floyd's method:** put two markers on A. Move slow one link and fast two links per round. Compare them **after moving**, not at the start.

| Round | Slow | Fast (both hops shown) |
|---|---|---|
| Start | A | A |
| 1 | A → B | A → B → C |
| 2 | B → C | C → D → B |
| 3 | C → D | B → C → D |

They meet at D. Once both are in the loop, fast gains one place per round, so it must catch slow.

- If fast is `null` or has no next node, stop: there is **no cycle**. Check before making the two hops.
- Compare the actual nodes, not their values. Two different cards can both say 10.
- **Time O(n):** reaching the loop and catching up each take at most a linear number of steps. **Extra space O(1):** only two markers, regardless of list length.

**Meeting point is not necessarily the entrance.** Here they meet at D, but the cycle starts at B. To locate the entrance, put one marker back at A, leave the other at D and move both one step per round. Here both reach B in one step.

## 4. Delete 20 without the head (Q10)

Normally you remove 20 by changing **10's** link to point to 30. But the question gives you only the node holding 20. In a singly linked list, you cannot walk back to 10.

The trick works because 20 is **not the tail**. Keep the node names A, B, C, D visible to see what actually changes:

```text
Given node:          B
                     ↓
Before:    A(10) → B(20) → C(30) → D(40) → null
Copy:      A(10) → B(30) → C(30) → D(40) → null
Bypass:    A(10) → B(30) ────────→ D(40) → null
```

1. Copy C's value, 30, into B. Now there are temporarily two 30s.
2. Give B the link that C holds. B now points to D, skipping C.

The values are now `10 → 30 → 40`. **The value 20 disappeared, but the physical node unlinked was C, not B.** This solves the exam's value-deletion problem in O(1) for fixed-size values.

Why not the tail? D has no successor to copy. And setting your own marker to `null` just makes you lose your place; it does not change the link coming from the previous node.

## 5. Quick comparison

| Task | Array | Singly linked list |
|---|---|---|
| Read item at a known index | O(1) | O(n) worst case |
| Insert in the middle at a known location | O(n) to shift items | O(1) given the preceding node |
| Search unsorted values | O(n) worst case | O(n) worst case |

Even a tail pointer does not tell you who points **to** the tail. Removing the tail generally requires a walk from the head to find its predecessor.

## 6. Try without looking

1. `A → B → C → null`: where are slow and fast after one round? What stops the next round?
2. `5 → 8 → 12 → 19`: you hold only the node containing 8. Which value do you copy, and where does its link point afterward?
3. Two nodes have the same value. Does that prove there is a cycle?

<details><summary>Check your reasoning</summary>

1. Slow is at B and fast is at C. C has no next node, so there is no cycle.
2. Copy 12 and point directly to the node containing 19. The list reads `5 → 12 → 19`.
3. No. A cycle means reaching the same **node** again, not just seeing the same value.

</details>

**Pause before trees.** Retry [Q9 and Q10](dsa.md) with the solutions closed. Draw the two markers for Q9 and the changed link for Q10. Q11 is an optional comparison check.
