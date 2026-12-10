# Hamming Code

[Chapter index](README.md) | Previous: [CRC](CRC.md) | Next: [Link utilization](Link-Utilization.md)

**A single-bit error means one `0` became `1`, or one `1` became `0`. Hamming code adds check bits so the receiver can find and fix that one flipped bit.**

## 1. Start with one parity bit

Suppose the data bits are `1011`. They contain three 1s. If we add a check bit of `1`, the total becomes four 1s, which is even. This is **even parity**.

If one bit flips during transmission, the receiver counts an odd number of 1s and knows something went wrong. But it cannot tell **which** bit flipped.

Hamming code uses **several overlapping parity checks**. Think of checking a seat by row and column: one check narrows it down, and the checks together pinpoint the seat. The pattern of failed checks tells us the bit position.

## 2. How many check bits do we need?

Let `m` be the number of data bits and `r` the number of check bits. The transmitted word contains `m + r` bits.

The receiver needs a different result for:

- No error.
- An error at position 1, at position 2, and so on, up to position `m + r`. A check bit can flip too!

Each of the `r` checks has two possible results: pass or fail. So `r` checks provide `2^r` patterns.

```text
Patterns available >= patterns needed
               2^r >= m + r + 1
```

Choose the **smallest** `r` that fits.

### Worked example: 12 data bits (Networks Q29)

| Try `r` | Patterns available `2^r` | Patterns needed `12 + r + 1` | Enough? |
| ---: | ---: | ---: | --- |
| 4 | 16 | 17 | No |
| 5 | 32 | 18 | Yes |

**Answer: 5 check bits.** The codeword has `12 + 5 = 17` bits. The `+ 1` in the inequality is for the no-error result; it is **not** an extra transmitted bit.

## 3. Where do the check bits go?

Number positions from 1. This lesson numbers from **left to right**; if a question specifies the opposite order, use its convention.

Place check bits at powers of two: **1, 2, 4, 8, 16, ...**. Fill the remaining positions with data bits in order.

For 4 data bits, `r = 3` works because `2^3 = 4 + 3 + 1`.

```text
Position:  1   2   3   4   5   6   7
Contents: P1  P2  D1  P4  D2  D3  D4
```

Why powers of two? Each position number has a binary form, and each check uses **one place** in that form:

| Check | Includes positions | Pattern |
| --- | --- | --- |
| P1 | 1, 3, 5, 7 | Binary position has a 1 in the ones place |
| P2 | 2, 3, 6, 7 | Binary position has a 1 in the twos place |
| P4 | 4, 5, 6, 7 | Binary position has a 1 in the fours place |

Position `6` is `110` in binary, or `4 + 2`. So P4 and P2 check it, but P1 does not. Each check includes its own check bit.

## 4. Worked example: send `1011`, then repair a flipped bit

### Sender: fill the data positions

```text
Position:   1  2  3  4  5  6  7
Before:     ?  ?  1  ?  0  1  1
```

Choose each check bit to make the number of 1s in its group **even**:

| Check bit | Other bits in its group | Number of 1s | Set check bit to |
| --- | --- | ---: | ---: |
| P1 | positions 3, 5, 7: `1, 0, 1` | 2 | 0 |
| P2 | positions 3, 6, 7: `1, 1, 1` | 3 | 1 |
| P4 | positions 5, 6, 7: `0, 1, 1` | 2 | 0 |

The sender transmits **`0110011`**.

### Receiver: repeat the checks

Suppose position 6 flips from 1 to 0:

```text
Position:   1  2  3  4  5  6  7
Sent:       0  1  1  0  0  1  1
Received:   0  1  1  0  0  0  1
                           ^
```

| Group | Received bits in this group | Result |
| --- | --- | --- |
| P1: 1, 3, 5, 7 | `0, 1, 0, 1` | Even: pass |
| P2: 2, 3, 6, 7 | `1, 1, 0, 1` | Odd: fail |
| P4: 4, 5, 6, 7 | `0, 0, 0, 1` | Odd: fail |

**Add the weights of the failed checks: `2 + 4 = 6`.** This result is called the **syndrome**. Written in binary as `(P4 result, P2 result, P1 result)`, it is `110`. Flip bit **6**, then read positions `3, 5, 6, 7` to recover **`1011`**.

With the single-error assumption, a zero syndrome means no bit needs correction.

## 5. What if more than one bit flips?

- **Ordinary Hamming:** guarantees correction of **one** flipped bit. Two flips can also produce a nonzero syndrome, but it may point to a *different* bit. The usual decoder can miscorrect if it blindly assumes only one flip.
- **Extended Hamming (SECDED):** adds one overall parity bit to provide **single-error correction and double-error detection**. Detecting two errors does not mean it can correct two errors.
- **CRC:** mainly detects corruption; its usual check does not tell the receiver which bit to flip.

## 6. Practice

### A. How many check bits for 8 data bits?

<details>
<summary>Answer</summary>

Try `r = 3`: `8 < 8 + 3 + 1 = 12`. Try `r = 4`: `16 >= 8 + 4 + 1 = 13`. Use **4 check bits** and transmit **12 bits** in total.

</details>

### B. Checks P1 and P4 fail. P2 passes. Which bit flipped, assuming only one error?

<details>
<summary>Answer</summary>

Position **5**, because `1 + 4 = 5`. In binary the syndrome is `101`.

</details>

### C. Encode data `0101` using even parity, in the same left-to-right convention.

<details>
<summary>Answer</summary>

Place `0, 1, 0, 1` at `3, 5, 6, 7`. The check bits at `1, 2, 4` are `0, 1, 0`. The codeword is **`0100101`**.

</details>

**Remember:** Find `r` using `2^r >= m + r + 1`. Put check bits at powers of two. Add the weights of failed checks to locate a single error.
