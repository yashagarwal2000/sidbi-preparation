# Time complexity: how much more work?

[Study order](README.md) | [Retry Q1–Q3](dsa.md)

Imagine a classroom with 8 students. Tomorrow there will be 16. How does your work change?

- Read the name in seat 1: still **one** name.
- Take attendance: **twice** as many names.
- Ask each student to rate every student, including themselves: **four times** as many ratings, from 64 to 256.

The class size is `n`. Time complexity describes how the work grows with `n`, not how many seconds your computer takes.

## 1. Learn five patterns

These are example counts, not guaranteed running times. Here `log` means base 2.

| Growth | What you do | n = 8 | n = 16 |
|---|---|---:|---:|
| O(1) | Read one known array position | 1 | 1 |
| O(log n) | Halve a group until one item remains | 3 | 4 |
| O(n) | Visit every item once | 8 | 16 |
| O(n log n) | Visit all n items at each halving level | 24 | 64 |
| O(n²) | For each item, visit all n items | 64 | 256 |

**Where does 3 come from?** Count the arrows, not the numbers:

```text
8 → 4 → 2 → 1       three halvings, so log₂ 8 = 3
1 → 2 → 4 → 8       three doublings give the same answer
```

Reading every name twice takes `2n` reads. Doubling the class still doubles the work, so this is linear, not quadratic.
`O` gives an upper bound; `Θ` describes a tight growth rate. When an MCQ asks for the complexity, look for the tightest applicable choice.

## 2. Comparing growth rates (Q1)

The confusing pair is `log n` and `(log n)²`. The brackets mean **find the log first, then square the answer**.

| n | log₂ n | (log₂ n)² | √n |
|---:|---:|---:|---:|
| 16 | 4 | 16 | 4 |
| 1,048,576 = 2²⁰ | 20 | 400 | 1,024 |

Notice how the order changes. An **asymptotic** question asks which grows faster eventually, not which is bigger at 16.

Build the order in pieces:

1. A log grows more slowly than its square. Even a squared log eventually grows more slowly than a square root.
2. Compare `n/log n` with `√n` by dividing one by the other. You get `√n/log n`, which eventually grows beyond any fixed number.
3. Dividing `n` by a growing log gives less than `n`; multiplying gives more. Multiplying by `n` itself grows faster still.
4. `2ⁿ` doubles every time you add **one** to n. It eventually beats any fixed power of n.

For large n, from slowest to fastest:

```text
log n < (log n)² < √n < n/log n < n < n log n < n² < 2ⁿ
```

## 3. Two loops: count before multiplying (Q2)

In the question, `i *= 2` means double `i`. The inner loop starts at zero and stops before `i`. So when `i = 4`, it runs for `j = 0, 1, 2, 3`: four increments.

Try `n = 16`. Each mark below is one `count++`.

```text
i = 1     |           1
i = 2     ||          2
i = 4     ||||        4
i = 8     ||||||||    8
i = 16    stop: 16 is not less than 16
                      total = 15
```

The outer loop runs four times, but the inner loop **doesn't do 16 increments each time**.

- At `n = 16`: `1 + 2 + 4 + 8 = 15`.
- At `n = 32`: add one more row of 16, giving 31.
- At `n = 17`: the row of 16 also runs, giving 31, not 16.

Why linear even when n isn't a power of two? If the last row has `L` marks, all previous rows together have `L - 1`. The total is `2L - 1`, and `L < n`. So the work stays below `2n` and grows linearly.

**One change matters:** if the inner loop ran to `n` instead of `i`, every row would have n marks. Then the total would be `Θ(n log n)`.

## 4. A recurrence is a description of repeated work (Q3)

`T(n)` means the work needed to solve a problem of size n. Read `T(n) = 4T(n/2) + n²` as:

- Make **4** smaller problems, each of **half** the size.
- Do **n²** work here, apart from solving those smaller problems.
- Repeat until size 1, where we assume one unit of work.

Start with size 8. Count work across a whole row:

| Level | Problems | Size of each | Work per problem | Total work |
|---|---:|---:|---:|---:|
| 0 | 1 | 8 | 64 | 64 |
| 1 | 4 | 4 | 16 | 64 |
| 2 | 16 | 2 | 4 | 64 |
| 3 | 64 | 1 | 1 | 64 |

Four times as many problems, but each costs one quarter as much. Every row still costs `n²`. Halving from n to 1 gives `log₂ n` steps, plus the starting row. Total: `Θ(n² log n)`.

**Master theorem shortcut for this form:** for `aT(n/b) + Θ(nᵈ)`, find `p` such that `bᵖ = a`. Compare p with d.

| Comparison | Result |
|---|---|
| p > d | Θ(nᵖ) |
| p = d | Θ(nᵈ log n) |
| p < d | Θ(nᵈ) |

Here `2² = 4`, so `p = 2`. The outside term is `n²`, so `d = 2`. The tie explains the extra log.

## 5. Try without looking

1. For n = 64, find `log₂ n` and `(log₂ n)²`.
2. With the Q2 loops and n = 10, write the row lengths and total.
3. For `T(n) = 2T(n/2) + n`, how much work does a whole row do?

<details><summary>Check your reasoning</summary>

1. Six doublings take 1 to 64. The answers are **6** and **36**.
2. `1 + 2 + 4 + 8 = 15`. The next row would start at 16, which is too large.
3. Two half-size problems cost `2 × n/2 = n` for that row. Each row costs n, so the total is `Θ(n log n)`.

</details>

**Retry [Q1–Q3](dsa.md) now.** For each answer, say why the closest alternative is wrong. Then start [linked lists](Linked-Lists.md).
