# Binary heaps: keep the highest priority on top

[Study order](README.md) | [Retry Q17–Q19](dsa.md)

Imagine a help desk where a larger number means a more urgent ticket. You need the most urgent ticket **now**, but you don't need every ticket sorted. A **max-heap** keeps that ticket at the top.

## 1. Two rules

```text
          40
        /    \
       30     25
      /  \   /  \
     10  20 5   15
```

1. **Shape:** fill each level from left to right before starting the next. This is a complete binary tree.
2. **Order:** each parent is at least as large as each child. In a min-heap the parent is at most as large as each child.

Why can 25 sit to the **right** of 40 even though it's smaller? This is not a BST. Compare children with their parent, not with their siblings. That's also why a heap cannot guide a search for 15 by saying "go left" or "go right".

## 2. Store the drawing as an array (Q19)

Read one row at a time, left to right. Indices start at **0** here.

```text
Index:  0 |  1   2 |  3   4   5   6
Value: 40 | 30  25 | 10  20   5  15
```

Index 0 gets children 1, 2. Index 1 gets 3, 4. Index 2 gets 5, 6. Each parent gets the next pair.

| Given index i | Formula | For i = 9 in a larger heap |
|---|---|---|
| Parent (except root) | floor((i - 1)/2) | floor(8/2) = 4 |
| Left child | 2i + 1 | 19 |
| Right child | 2i + 2 | 20 |

`floor` means round down. A child exists only if its index is less than the heap size. Use the **index**, not the stored value. If numbering starts at 1 instead, the children are `2i` and `2i + 1`.

## 3. Insert one ticket at a time (Q17)

First put it in the next free place. If it outranks its parent, swap them. Keep comparing upward until it belongs. This is **sift up**.

| Insert | What moves? | Array afterward |
|---|---|---|
| 10 | First ticket | 10 |
| 20 | Passes 10 | 20, 10 |
| 15 | Stays below 20 | 20, 10, 15 |
| 30 | Passes 10, then 20 | 30, 20, 15, 10 |
| 40 | Passes 20, then 30 | 40, 30, 15, 10, 20 |
| 5 | Stays below 15 | 40, 30, 15, 10, 20, 5 |
| 25 | Passes 15, stops below 40 | 40, 30, 25, 10, 20, 5, 15 |

Why compare 25 with 15? The new index is 6. Its parent is at `floor((6 - 1)/2) = 2`, holding **15** before the swap. After the swap, 25 is at index 2 and its parent is 40.

**Trap:** several arrays can form valid heaps. The question asks for the one produced by this insertion order.

## 4. Serve the top ticket (Q18)

Remove 40. Move the **last** item, 15, to the root so there is no hole. Compare it with the larger child each time. This is **sift down**.

```text
15, 30, 25, 10, 20, 5     30 is larger than 25
30, 15, 25, 10, 20, 5     20 is larger than 10
30, 20, 25, 10, 15, 5     done
```

Choosing the smaller child at the first step would leave 30 above the new root in priority, breaking the rule.

| Operation on max-heap | Worst-case time | Why |
|---|---|---|
| Read maximum | O(1) | Look at the root |
| Insert or remove maximum | O(log n) | Move along one path |
| Find minimum or search for an arbitrary key | O(n) | The minimum could be at any leaf; no left/right search rule |
| Build bottom-up from an array | O(n) | About half the nodes are leaves and do no work; few nodes move far |

Bottom-up building starts at the last parent and sifts downward back to the root. It differs from n separate insertions, which can cost O(n log n) together.

## Try without looking

1. Insert 35 into `[40, 30, 25, 10, 20, 5, 15]`. Which parent does it meet first?
2. Can `[40, 15, 30]` be a max-heap?
3. In zero-based indexing, find the parent and possible children of index 6.

<details><summary>Check your reasoning</summary>

1. Index 7 has parent index 3, holding 10. Pass 10, then 30, and stop below 40: `[40, 35, 25, 30, 20, 5, 15, 10]`.
2. Yes. Both children are at most 40. Siblings need not be sorted.
3. Parent 2; children 13 and 14 if present.

</details>

**Retry [Q17–Q19](dsa.md).** Write a new row after each insertion. Next: [hashing](Hashing.md).
