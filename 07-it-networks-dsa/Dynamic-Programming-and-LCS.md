# Dynamic programming: solve once, reuse the answer

[Study order](README.md) | [Retry Q29–Q30](dsa.md)

Imagine calculating Monday's expenses twice because two different totals need them. Instead, write Monday's total down once and reuse it. **Dynamic programming (DP)** saves answers to smaller, repeated problems and uses them to solve a larger one.

## 1. Start with a number, not a big table (Q29)

The question gives two starting answers, called **base cases**: `f(0) = 1` and `f(1) = 1`. For each larger n:

```text
f(n) = f(n - 1) + 2 × f(n - 2)
       previous    twice the one before it
```

Why save answers? To find `f(5)` we need `f(4)` and `f(3)`. But `f(4)` also needs `f(3)`. Without saving it, we solve `f(3)` again.

```text
             f(5)
            /    \
         f(4)    f(3)    ← same problem
        /    \
     f(3)    f(2)
```

The branches show which answers are needed. The coefficient 2 means **multiply the returned value by 2**, not double the input.

| n | Read the two earlier answers | Store |
|---|---|---:|
| 0 | Given | 1 |
| 1 | Given | 1 |
| 2 | 1 + 2 × 1 | 3 |
| 3 | 3 + 2 × 1 | 5 |
| 4 | 5 + 2 × 3 | 11 |
| 5 | 11 + 2 × 5 | 21 |

Two ways to save work:

- **Memoization (top-down):** ask for `f(5)` first. Each time you solve a smaller problem, save it. Look it up when asked again.
- **Tabulation (bottom-up):** start with the known answers and fill the rows in order, as above.

Here the table takes O(n) arithmetic steps. If you only want the last answer, keep just the previous two numbers instead of all the rows.

## 2. What is a longest common subsequence?

A **subsequence** lets you cross out letters without changing the order of the remaining letters.

```text
Original: A B C D E
Keep:     A . C . E    → ACE is a subsequence
```

`ACE` is not a **substring**, because a substring must be consecutive. `ECA` is not a subsequence here: crossing out letters cannot reverse their order.

**Common** means you can get the same result from both strings. **Longest** means keeping as many letters as possible. The question asks for the length, not how many different answers exist.

## 3. Solve Q30 by inspection first

```text
X:  A C B D E A       keep A . B D . A
Y:  A B C D A         keep A B . D A
```

Both give `ABDA`, so the answer is **at least 4**. Could it be 5?

Y has only five letters. To keep five, we must keep all of `ABCDA`. In X, the only C comes **before** B. Once you choose B you cannot go back for C. So 5 is impossible. The answer is **4**. `ACDA` also works.

## 4. How the DP table finds it

Each cell answers a smaller question: **how long is the LCS using only the letters reached so far in each string?** A prefix means the beginning of a string. For example, the first three letters of X are `ACB`.

Write X down the side and Y across the top. The dash stands for an empty string, so the first row and column are zero. Fill left to right, one row at a time.

```text
                      above
                        ↓
         diagonal ↘  [cell] ← left
```

- **Same letters:** take the number diagonally above-left and add 1. The two matching end letters contribute one shared letter.
- **Different letters:** take the larger of above and left. Either ignore the current X letter (above) or ignore the current Y letter (left). Do not add the two values.

Start with the first two letters of each:

```text
          -  A  B
       -  0  0  0
       A  0  1  1
       C  0  1  1
```

1. Row A, column A: match. Diagonal 0 + 1 = 1.
2. Row A, column B: mismatch. Above 0, left 1. Keep 1.
3. Row C, column A: mismatch. Above 1, left 0. Keep 1.
4. Row C, column B: mismatch. Above 1, left 1. Keep 1. `AC` and `AB` share only A.

Continue the same way:

```text
             Y →  -  A  B  C  D  A
           X ↓
             -    0  0  0  0  0  0
             A    0  1  1  1  1  1
             C    0  1  1  2  2  2
             B    0  1  2  2  2  2
             D    0  1  2  2  3  3
             E    0  1  2  2  3  3
             A    0  1  2  2  3  4
```

The last two letters match: A and A. The diagonal entry (row E, column D) is 3. Add 1 to get **4** in the bottom-right corner.

For lengths m and n there are `m × n` non-border cells, each taking constant work. Time is O(mn); storing the full table uses O(mn) space.

## Try without looking

1. Continue the number table to `f(6)`.
2. For `ABC` and `AC`, find the longest common subsequence. Is it also a substring of `ABC`?
3. At a mismatch, above is 2, left is 3 and diagonal is 2. Which value do you write, and why?

<details><summary>Check your reasoning</summary>

1. `21 + 2 × 11 = 43`.
2. `AC`, length 2. It skips B, so it's not a substring of `ABC`.
3. Write 3, the larger of above and left. A mismatch adds no new shared letter.

</details>

**Retry [Q29–Q30](dsa.md).** For Q30, give one valid sequence and explain why no longer one fits. Then revisit any [logged questions](../mistake-log.md) you still had to guess.
