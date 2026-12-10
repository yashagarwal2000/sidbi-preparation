# CRC: Cyclic Redundancy Check

## 1. Begin with the purpose

A CRC adds check bits to detect many transmission errors; the sender computes them using an agreed generator.
The receiver performs a related calculation on the received codeword.

```text
Data -> CRC calculation -> Data + check bits -> channel
                                                  |
Receiver <- check remainder <- received codeword <-+
```

CRC is **error detection**, not general correction: it does not identify the exact bit to repair.
Retransmission or an error-correcting code is a separate mechanism.

We use a **simplified textbook convention** throughout this file:

- Bits are processed left to right, most-significant coefficient first.
- Initial state is zero; no reflected bit order or final XOR is used.
- Append zeros before division, then append the resulting remainder to the data.

Real CRC variants specify initialization, reflection, final XOR and other details.
Do not substitute this classroom procedure for an unspecified real CRC variant.

## 2. Bits represent polynomial coefficients

For generator `1011`:

```text
Bit position:       3   2   1   0
Coefficient:        1   0   1   1
Polynomial:         x^3 + x + 1
```

Its degree is 3, so the CRC remainder has **3 bits**.
The generator has 4 bits; the number of check bits is one fewer.
Keep leading zeros when writing a fixed-width CRC.
For example, a three-bit remainder of value one is `001`.

## 3. Division uses XOR, not ordinary subtraction

Arithmetic is over GF(2), so addition and subtraction both use XOR.
There are no carries or borrows.

| Inputs | XOR result |
|---|---|
| 0 XOR 0 | 0 |
| 0 XOR 1 | 1 |
| 1 XOR 0 | 1 |
| 1 XOR 1 | 0 |

```text
  1101
XOR 1011
  ----
  0110
```

Ordinary binary subtraction gives a different result; this is not ordinary integer division.
At each leading 1, align the generator and XOR.
At a leading 0, move to the next position without XORing the generator.

## 4. Fully worked example

Given data `11010110` and generator `1011`.

### Step A: determine the check-bit count

Generator degree `r = 3`.
Append three zeros:

```text
Data:             11010110
Padded dividend:  11010110000
Generator:        1011
```

The 11-bit dividend and 4-bit generator give valid alignment starts at positions 0 through 7.
Position numbering here begins at the leftmost bit.

### Step B: XOR the aligned generator

Each row shows the **entire 11-bit working buffer**; zeros outside the generator pad its display.

```text
Position 0:
11010110000 XOR 10110000000 = 01100110000
Position 1:
01100110000 XOR 01011000000 = 00111110000
Position 2:
00111110000 XOR 00101100000 = 00010010000
Position 3:
00010010000 XOR 00010110000 = 00000100000
Position 4: leading bit is 0; skip.
Position 5:
00000100000 XOR 00000101100 = 00000001100
Position 6: leading bit is 0; skip.
Position 7:
00000001100 XOR 00000001011 = 00000000111
```

The last three bits are the remainder: **111**.
The earlier eight positions are zero; the three remaining bits are too short to divide further.

### Step C: append the remainder to the original data

Do not append another three zeros after the remainder.
```text
Original data:   11010110
CRC:                    111
Codeword:       11010110111
```

The transmitted codeword has `8 + 3 = 11` bits.
### Step D: verify the received codeword

Divide `11010110111` directly by `1011`, with no additional zero padding.

```text
11010110111 XOR 10110000000 = 01100110111
01100110111 XOR 01011000000 = 00111110111
00111110111 XOR 00101100000 = 00010010111
00010010111 XOR 00010110000 = 00000100111
position 4: skip
00000100111 XOR 00000101100 = 00000001011
position 6: skip
00000001011 XOR 00000001011 = 00000000000
```

Receiver remainder: **000**.
Both sender and receiver results were independently checked using Python XOR division.

## 5. Why the check works, and its limit

Under this convention, a valid codeword is divisible by the generator.
Adding the computed remainder cancels the padded data's remainder in GF(2).
If the received bits produce a nonzero remainder, an error is detected.

But a **zero remainder is not proof that no error occurred**.
An error pattern that is itself divisible by the generator can go undetected.
CRC checks consistency with the generator, not the sender's identity.
It is not encryption, a cryptographic hash or a message authentication code.
An attacker can deliberately alter data and recompute its CRC.

### A precise undetected-error example

Using the worked codeword, choose an error pattern equal to shifted generator bits:

```text
Valid codeword:  11010110111
Error pattern:  10110000000
XOR result:     01100110111
```

The error pattern is `1011` followed by seven zeros.
It is a multiple of the generator, so its remainder is zero.
The changed received word also has remainder `000`.
This illustrates why acceptance is not an absolute guarantee.

## 6. Detection strengths

For a usual degree-r generator with nonzero constant term:

- All single-bit errors are detected.
- All burst errors of length at most r bits are detected.
- Some longer bursts can be undetected; results depend on the generator.
- A generator containing factor `(x + 1)` detects all odd-weight error patterns.

Burst length runs from the first erroneous bit to the last, inclusive; intermediate bits need not all be flipped.
For `1011`, degree is 3, so all bursts of length at most 3 are detected.
Not every multi-bit error is detected. Here, `g(1) = 1 XOR 1 XOR 1 = 1`, so there is no factor `(x + 1)`.
The odd-weight guarantee therefore does not apply to this generator.

## 7. Practice

### Q1. A generator has 6 bits and degree 5. How many zeros and check bits?

<details><summary>Answer</summary>

Append five zeros before division, and keep a five-bit remainder.
The leading generator coefficient is not an extra check bit.

</details>

### Q2. Calculate the CRC for data 1001 using generator 1011.

<details><summary>Answer</summary>

```text
Padded data: 1001000
1001000 XOR 1011000 = 0010000
0010000 XOR 0010110 = 0000110
Remainder: 110
Codeword: 1001110
```

Dividing `1001110` by `1011` gives `000`; independently checked using Python.

</details>

### Q3. Does remainder 000 mean the data is authentic and definitely unchanged?

<details><summary>Answer</summary>

No. Some error patterns are divisible by the generator and escape detection.
CRC provides neither authentication nor protection against deliberate modification.

</details>

## Revision summary

- CRC is detection, not correction or cryptographic security.
- Degree r means r appended zeros and r remainder bits.
- Modulo-2 subtraction is XOR without borrowing.
- `11010110`, generator `1011` -> remainder `111`.
- Codeword `11010110111` -> receiver remainder `000`.
- Nonzero remainder detects an error; zero does not prove an error-free message.
- Real CRC variants need their complete parameter conventions.
- Aligned with `networks.md` Q28; full-buffer trace makes every XOR visible.
