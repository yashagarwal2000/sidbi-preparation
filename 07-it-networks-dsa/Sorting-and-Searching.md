# Sorting and searching: what happens to a tie?

[Study order](README.md) | [Retry Q27–Q28](dsa.md)

**Sorting** puts records in order. **Searching** finds a record. If your class register is sorted by roll number, you can look for roll 42 without reading every name.

## 1. Stability (Q27)

Three students submit their tests in this order. Sort by marks, lowest first.

```text
Original:   Asha 70    Bala 70    Chen 50
Stable:     Chen 50    Asha 70    Bala 70
Unstable example:
            Chen 50    Bala 70    Asha 70
```

Both outputs have the right marks: 50, 70, 70. But Asha submitted before Bala. A **stable** sort guarantees their original order survives the tie. An unstable sort *can* reverse them; it need not do so every time.

Why can selection sort fail? It picks the smallest item, Chen, and swaps it with the first, Asha. That one swap sends Asha past Bala. For exam questions, label equal numbers `2a` and `2b` so you can see them move.

## 2. Six ways to sort the same four cards

Start each time with `[4, 2, 3, 1]`. Focus on the first action rather than memorising names.

| Method | Picture the first move | Stable in the usual version? |
|---|---|---|
| Bubble | Swap neighbours if left is larger. One pass gives `[2, 3, 1, 4]`. | Yes, don't swap equals |
| Insertion | Like arranging cards in your hand: insert 2 before 4, then slide 3 between them. | Yes, don't move an equal past another |
| Selection | Find 1 and swap with the first card: `[1, 2, 3, 4]`. | No |
| Merge | Split into `[4, 2]` and `[3, 1]`, sort the halves and merge. | Yes, take the left item on a tie |
| Quick | Pick 4 as the pivot, a reference value. All three other cards belong on its left. Sort that part next. | Usually no |
| Heap | Build a max-heap, move the largest to the end, then repair the smaller heap. | No |

**How merging works:** compare the front cards of the two sorted piles. Take the smaller each time.

```text
Left    Right    Output after the move
2,4     1,3      1       (1 beats 2)
2,4     3        1,2     (2 beats 3)
4       3        1,2,3   (3 beats 4)
4       empty    1,2,3,4
```

For Q27, remember **MIB: Merge, Insertion, Bubble**. These three preserve ties in their standard versions.

## 3. How much work? (Q28)

Typical array implementations, with tight time bounds:

| Sort | Average | Worst | Useful distinction |
|---|---|---|---|
| Bubble | Θ(n²) | Θ(n²) | Can stop after one pass with no swaps if optimised |
| Insertion | Θ(n²) | Θ(n²) | Linear on already sorted input |
| Selection | Θ(n²) | Θ(n²) | Keeps scanning even when sorted |
| Merge | Θ(n log n) | Θ(n log n) | Standard array merge uses O(n) extra storage |
| Quick | Θ(n log n) | Θ(n²) | Depends on how evenly the pivot splits the work |
| Heap | Θ(n log n) | Θ(n log n) | Iterative in-place version uses O(1) extra storage |

### Why sorted input can be bad for quicksort

Take `[1, 2, 3, 4, 5]`. Always use the first item as pivot and partition into smaller and larger values, keeping the remaining sorted order.

```text
Smaller    Pivot    Larger       Comparisons with pivot
empty        1      2 3 4 5               4
empty        2      3 4 5                 3
empty        3      4 5                   2
empty        4      5                     1
```

Total `4 + 3 + 2 + 1 = 10`. For n items this becomes `n(n - 1)/2`, quadratic. Each step removes just one item instead of splitting the problem roughly in half. **Sorted input isn't bad for every pivot strategy.**

Comparison-based sorting needs at least order `n log n` comparisons in the worst case for arbitrary distinct keys. Counting sort can do better for a small integer range because it counts by value rather than only comparing pairs.

## 4. Searching: why the storage matters

Find 23 in this sorted array. Indices start at 0.

```text
Index:  0   1   2   3   4   5   6
Value:  3   7  11  15  19  23  27
```

1. Look at middle index 3: 15. Because 23 is larger, discard indices 0 to 3.
2. Look at the middle of indices 4 to 6: index 5 holds 23. Found.

**Linear search** checks one by one, up to n items. **Binary search** halves a sorted range and takes O(log n) time on an array. A sorted linked list still requires walking to reach the middle. Few comparisons do not guarantee few link traversals.

## Try without looking

1. Sort `[3a, 1, 3b, 2]` stably by number. Does `a` stay before `b`?
2. With the first-pivot rule above, how many pivot comparisons for six increasing keys?
3. You need a stable comparison sort with a worst-case O(n log n) guarantee. Which of the six fits?

<details><summary>Check your reasoning</summary>

1. `[1, 2, 3a, 3b]`. The tied items keep their relative order.
2. `5 + 4 + 3 + 2 + 1 = 15`.
3. Standard stable merge sort. Insertion and bubble are stable but can be quadratic.

</details>

**Retry [Q27–Q28](dsa.md).** For Q27 check ties; for Q28 draw the partition sizes. Next: [dynamic programming](Dynamic-Programming-and-LCS.md).
