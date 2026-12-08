# Set 03 · Reasoning (25 questions)

[← Chapter README](README.md) · [Mistake log](../mistake-log.md)

**Time: 15 minutes for the first 15 questions (sectional practice), or 25 minutes for the full set**

Attempt each question **before** you open its solution. ¼ mark is deducted for each wrong answer.

---

## Directions (Q1–Q5): Scheduling puzzle

Seven persons — J, K, L, M, N, O and P — have meetings in seven different months of the same year: January, March, April, June, July, September and November (only these months, in this calendar order). Each person uses a different programming language: C, Go, Java, Kotlin, Python, Rust and Swift.

- J has a meeting in a month that has 30 days.
- Only one person has a meeting between J and the one who uses C. The C user's meeting comes after J's.
- L uses C. N has a meeting in the month immediately after L's (among the given months).
- Only two persons have meetings between M and J.
- K's meeting is immediately before P's meeting.
- The one who uses Python has a meeting immediately before P.
- The Rust user's meeting comes before the Python user's meeting.
- Only one person has a meeting between the Rust user and the Java user.
- The Go user's meeting is immediately after the Java user's meeting.
- The Kotlin user has a meeting in a month that has 30 days.

### Q1. Who has a meeting in July?
(a) O (b) N (c) P (d) L (e) K

<details><summary>Solution</summary>

**Answer: (a)**

Number the months: Jan = 1, Mar = 2, Apr = 3, Jun = 4, Jul = 5, Sep = 6, Nov = 7. The 30-day months are Apr (3), Jun (4), Sep (6) and Nov (7).

1. J is in a 30-day month and C = J + 2, so J = 3 or 4 (J = 6 or 7 would push C beyond 7).
2. L uses C, and N = L + 1.
   - J = 3 gives L = 5 and N = 6. Then M = J ± 3 = 0 or 6, but 6 is taken. ✘
   - J = 4 gives L = 6, N = 7, and M = 1 (since 7 is taken). ✔
3. Slots 2, 3 and 5 remain. K is immediately before P, so K = 2, P = 3 and O = 5.
4. The Python user is immediately before P, so K (2) uses Python. Rust comes before Python, so Rust = 1 (M).
5. Java = Rust + 2 = 3 (P), and Go = 4 (J).
6. Swift and Kotlin are left for slots 5 and 7. Kotlin needs a 30-day month, so Kotlin = 7 (N) and Swift = 5 (O).

| Month | Person | Language |
|---|---|---|
| January | M | Rust |
| March | K | Python |
| April | P | Java |
| June | J | Go |
| July | O | Swift |
| September | L | C |
| November | N | Kotlin |

July belongs to **O**.

**Concept / shortcut:** With a non-consecutive month list, first convert the months to slot numbers 1–7. "Immediately after" then means the next slot in the list, not the next calendar month.
</details>

### Q2. Which language does J use?
(a) Java (b) Swift (c) Go (d) Rust (e) Kotlin

<details><summary>Solution</summary>

**Answer: (c)**

J (June) uses **Go**.

**Concept / shortcut:** Use clue pairs such as "Java → Go immediately after" together with "Rust ± 2 Java" to settle the languages.
</details>

### Q3. How many persons have meetings between M and the Swift user?
(a) Two (b) Four (c) One (d) Three (e) None

<details><summary>Solution</summary>

**Answer: (d)**

M is in slot 1 and the Swift user (O) is in slot 5. K, P and J sit between them, so there are **three**.

**Concept / shortcut:** Count slots in the given list, not calendar months.
</details>

### Q4. Which of the following combinations is correct?
(a) April – P – Java (b) June – J – Kotlin (c) September – N – C (d) March – K – Rust (e) November – L – Kotlin

<details><summary>Solution</summary>

**Answer: (a)**

From the table, April – P – Java is correct. Each of the other options has at least one wrong part.

**Concept / shortcut:** For a combination question, reject an option as soon as one part is wrong.
</details>

### Q5. Who has a meeting immediately after the Rust user?
(a) P (b) J (c) N (d) O (e) K

<details><summary>Solution</summary>

**Answer: (e)**

The Rust user is M (January). The next slot, March, belongs to **K**.

**Concept / shortcut:** Read the answer straight from the final table.
</details>

---

## Standalone questions (Q6–Q15)

**Directions (Q6–Q8):** Each question gives some statements followed by conclusions. Treat the statements as true, even if they seem to conflict with commonly known facts. Then decide which conclusion(s) logically follow.
Options: (a) Only I follows (b) Only II follows (c) Either I or II follows (d) Neither I nor II follows (e) Both I and II follow

### Q6. Statements: All servers are machines. Some machines are routers. All routers are cables.
Conclusions: I. Some cables are machines. II. Some servers are routers.

(a) Only I (b) Only II (c) Either I or II (d) Neither I nor II (e) Both I and II

<details><summary>Solution</summary>

**Answer: (a)**

I: The machines that are routers are also cables, so some cables are machines. ✔ II: The routers that are machines need not overlap with servers. ✘

**Concept / shortcut:** Some + All (in that order) gives Some: Some A are B and All B are C, so Some A are C.
</details>

### Q7. Statements: No bank is a branch. Some branches are offices. All offices are buildings.
Conclusions: I. Some buildings are not banks. II. Some banks being offices is a possibility.

(a) Only I (b) Only II (c) Either I or II (d) Neither I nor II (e) Both I and II

<details><summary>Solution</summary>

**Answer: (e)**

I: The branches that are offices are buildings, and they are not banks. So some buildings are not banks. ✔ II: Offices that are not branches can overlap with banks, and no statement forbids it. ✔

**Concept / shortcut:** A "No" statement blocks only its own two terms. Every other overlap stays possible.
</details>

### Q8. Statements: Only a few pens are pencils. Only a few pencils are erasers.
Conclusions: I. All pencils being erasers is a possibility. II. Some pens are not pencils.

(a) Only I (b) Only II (c) Either I or II (d) Neither I nor II (e) Both I and II

<details><summary>Solution</summary>

**Answer: (b)**

I: "Only a few pencils are erasers" means some pencils are **not** erasers, so "all pencils are erasers" is impossible. ✘ II: This is directly implied by "Only a few pens are pencils". ✔

**Concept / shortcut:** "Only a few A are B" gives you two definite facts for free: Some A are B, and Some A are not B.
</details>

**Directions (Q9–Q10):** Options: (a) Only I is true (b) Only II is true (c) Either I or II is true (d) Neither I nor II is true (e) Both I and II are true

### Q9. Statements: A > B ≥ C; C = D; D ≤ E < F
Conclusions: I. E > A II. F > B

(a) Only I (b) Only II (c) Either I or II (d) Neither I nor II (e) Both I and II

<details><summary>Solution</summary>

**Answer: (d)**

The combined chain is A > B ≥ C = D ≤ E < F.
I: Between A and E the signs change direction at D, so there is no relation. ✘
II: Between B and F the signs also change direction at D, so there is no relation. ✘

**Concept / shortcut:** As soon as the arrows reverse (≥ … ≤), no relation can be drawn across that point.
</details>

### Q10. In the following question, `P @ Q` means P is not greater than Q; `P # Q` means P is neither smaller than nor equal to Q; `P % Q` means P is neither greater than nor smaller than Q; `P & Q` means P is not smaller than Q; and `P ^ Q` means P is neither greater than nor equal to Q.
Statements: `R & S`, `S # T`, `T @ U`, `U % V`
Conclusions: I. `R % T` II. `T @ V`

(a) Only I (b) Only II (c) Either I or II (d) Neither I nor II (e) Both I and II

<details><summary>Solution</summary>

**Answer: (b)**

The decoded symbols are @ = ≤, # = >, % = =, & = ≥ and ^ = <. This gives R ≥ S > T ≤ U = V.
I: R > T, so R = T is false. ✘ II: T ≤ U = V, so T ≤ V, which is `T @ V`. ✔

**Concept / shortcut:** For worded codes, translate them as follows: "not greater" = ≤, "not smaller" = ≥, "neither smaller nor equal" = >, "neither greater nor equal" = <, and "neither greater nor smaller" = =.
</details>

### Q11. In a code, 'A # B' means A is the son of B, 'A @ B' means A is the wife of B, 'A % B' means A is the daughter of B, and 'A & B' means A is the father of B. If `A % B & C @ D`, how is A related to D?
(a) Sister-in-law (b) Sister (c) Daughter (d) Wife (e) Mother-in-law

<details><summary>Solution</summary>

**Answer: (a)**

A is the daughter of B, and B is the father of C, so A and C are siblings and A is female. C is the wife of D. A is therefore the sister of D's wife, which makes her D's **sister-in-law**.

**Concept / shortcut:** Spouse's sibling = brother-in-law or sister-in-law. The gender comes from the sibling.
</details>

### Q12. Introducing a woman, Arjun said, "She is the daughter of the only son of my paternal grandfather." How is the woman related to Arjun?
(a) Cousin (b) Niece (c) Daughter (d) Sister (e) Aunt

<details><summary>Solution</summary>

**Answer: (d)**

The only son of Arjun's paternal grandfather is Arjun's father. The daughter of Arjun's father is Arjun's **sister**.

**Concept / shortcut:** "Only son of my paternal grandfather" = my father. "Only daughter of my maternal grandmother" = my mother.
</details>

### Q13. Sunil starts from point A and walks 15 m south to B. He turns left and walks 20 m to C. He turns left again and walks 30 m to D. Then he turns left and walks 20 m to E. How far is E from A, and in which direction?
(a) 15 m, South (b) 20 m, North (c) 30 m, North (d) 15 m, North (e) 25 m, North-East

<details><summary>Solution</summary>

**Answer: (d)**

Take A = (0, 0). Walking south takes him to B (0, −15). Turning left from south means facing east, so C = (20, −15). Turning left from east means facing north, so D = (20, 15). Turning left from north means facing west, so E = (0, 15). E is **15 m north** of A.

**Concept / shortcut:** Three left turns equal one right turn. The east–west legs (20 m and 20 m) cancel, leaving only the net north–south distance: 30 − 15 = 15.
</details>

### Q14. In a certain code, PLANET is written as QKBMFS. How is MARKET written in that code?
(a) NBSJFS (b) LZSJFS (c) NZSJFS (d) NZSLFS (e) NZRJFS

<details><summary>Solution</summary>

**Answer: (c)**

The pattern of shifts is +1, −1, +1, −1, +1, −1 (P→Q, L→K, A→B, N→M, E→F, T→S). For MARKET: M+1 = N, A−1 = Z, R+1 = S, K−1 = J, E+1 = F and T−1 = S, giving **NZSJFS**.

**Concept / shortcut:** The alphabet wraps around: A − 1 = Z and Z + 1 = A.
</details>

### Q15. In a certain code language, 'save money every month' is written as 'ri ko na tu', 'money grows every year' is written as 'ko ve na pa', and 'save every year now' is written as 'ri na pa ze'. Which of the following may be the code for 'month now'?
(a) ri ze (b) na tu (c) ko pa (d) tu ze (e) ve ze

<details><summary>Solution</summary>

**Answer: (d)**

- "every" appears in all three sentences, so every = na.
- Sentences 1 and 2 share "money" and "every" and the codes {ko, na}, so money = ko.
- Sentences 1 and 3 share "save" and "every" and the codes {ri, na}, so save = ri.
- Sentences 2 and 3 share "every" and "year" and the codes {na, pa}, so year = pa.

That leaves month = tu, grows = ve and now = ze. So 'month now' = **tu ze**.

**Concept / shortcut:** Start with the word that appears in every sentence, then remove it from each pairwise intersection.
</details>

---

## Directions (Q16–Q20): Parallel-row seating

Ten persons sit in two parallel rows of five each, with equal distance between neighbours. In Row 1, A, B, C, D and E sit facing south. In Row 2, P, Q, R, S and T sit facing north. Each person in one row faces a person in the other row. They are not necessarily seated in that order.

- P sits third to the left of Q.
- Q sits at one of the extreme ends of the row.
- B faces Q and sits to the immediate left of D.
- E faces P.
- Only one person sits between A and C.
- R sits to the immediate right of T.
- S does not face A.

### Q16. Who faces T?
(a) C (b) E (c) A (d) D (e) B

<details><summary>Solution</summary>

**Answer: (c)**

Number the columns 1–5 from West to East. Row 2 faces north, so left = West and right = East. Row 1 faces south, so left = East and right = West.

1. P is third to the left of Q, so P = Q − 3. This means Q is 4 or 5. Q is at an extreme end, so Q = 5 and P = 2.
2. B faces Q, so B = 5. B is to the immediate left of D. D faces south, so D's left is East: B = D + 1, which gives D = 4.
3. E faces P, so E = 2. A and C take columns 1 and 3, which also satisfies "one person between them".
4. R is to the immediate right of T, so R = T + 1. The free columns in Row 2 are 1, 3 and 4, so T = 3, R = 4 and S = 1.
5. S (column 1) does not face A, so A = 3 and C = 1.

| Column (West → East) | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| Row 1 (facing south) | C | E | A | D | B |
| Row 2 (facing north) | S | P | T | R | Q |

T is in column 3, facing **A**.

**Concept / shortcut:** Write the left/right rule for each row next to the table before you place anyone. Most mistakes in this puzzle type come from the south-facing row.
</details>

### Q17. Who sits at the extreme left end of Row 1, as seen by the persons sitting in Row 1?
(a) C (b) B (c) E (d) A (e) D

<details><summary>Solution</summary>

**Answer: (b)**

Row 1 faces south, so its left end is the East end, which is column 5: **B**.

**Concept / shortcut:** For south-facing persons, the left end is the East end, which is on your right in a North-up sketch.
</details>

### Q18. Who sits second to the left of R?
(a) S (b) T (c) P (d) Q (e) None of these

<details><summary>Solution</summary>

**Answer: (c)**

R faces north in column 4, so its left is West. Two places to the left is column 2, which is **P**.

**Concept / shortcut:** For north-facing persons, left = West, which matches your own sketch.
</details>

### Q19. Four of the following five pairs are alike in a certain way. Which pair does not belong to the group?
(a) C–S (b) E–P (c) D–R (d) B–Q (e) A–R

<details><summary>Solution</summary>

**Answer: (e)**

Pairs (a) to (d) are persons who face each other. A faces T, not R.

**Concept / shortcut:** Facing pairs share the same column number.
</details>

### Q20. Which of the following statements is true?
- (a) E sits at an extreme end of Row 1.
- (b) D faces R.
- (c) S sits second to the left of P.
- (d) A sits to the immediate right of E.
- (e) T sits at an extreme end of Row 2.

<details><summary>Solution</summary>

**Answer: (b)**

D and R are both in column 4, so (b) is true. The others are false:
- (a) E is in column 2.
- (c) S is to the *immediate* left of P.
- (d) E's immediate right (West) is C, not A.
- (e) T is in the middle.

**Concept / shortcut:** Re-derive the left/right sense for each statement from the person who is named in it.
</details>

---

## Standalone questions (Q21–Q25)

### Q21. In a class, Riya is 9th from the top and 32nd from the bottom. How many students are there in the class?
(a) 39 (b) 41 (c) 42 (d) 38 (e) 40

<details><summary>Solution</summary>

**Answer: (e)**

Total = 9 + 32 − 1 = **40**.

**Concept / shortcut:** Total = rank from top + rank from bottom − 1. Riya is counted twice, so subtract 1.
</details>

### Q22. Study the following arrangement:

```
7 H @ 2 P # Q 5 % N 8 E & 3 L * B 6 $ Y 4
```

Which element is 5th to the left of the 9th element from the right end?
(a) 5 (b) % (c) N (d) Q (e) 8

<details><summary>Solution</summary>

**Answer: (a)**

The arrangement has 21 elements. The 9th from the right is `&`, the 13th from the left. Five places to its left is the 8th from the left, which is **5**. (Check: E, 8, N, %, 5.)

**Concept / shortcut:** "kth to the left of the mth from the right" = the (m + k)th from the right. Here 9 + 5 = 14th from the right = 21 − 14 + 1 = 8th from the left.
</details>

### Q23. If the letters of the word MANAGER are arranged in alphabetical order, how many letters will remain in the same position?
(a) None (b) One (c) Two (d) Three (e) More than three

<details><summary>Solution</summary>

**Answer: (c)**

| Position | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|
| Original | M | A | N | A | G | E | R |
| Sorted | A | A | E | G | M | N | R |

Positions 2 (A) and 7 (R) match, so **two** letters stay in place.

**Concept / shortcut:** Write the sorted word directly under the original and compare position by position.
</details>

### Q24. A word and number arrangement machine rearranges an input line step by step, following a particular rule. Here is an illustration:

```
Input:    79 gnu 48 26 96 emu elk hen
Step I:   hen 79 gnu 48 96 emu elk 26
Step II:  hen gnu 79 96 emu elk 48 26
Step III: hen gnu emu 96 elk 79 48 26
Step IV:  hen gnu emu elk 96 79 48 26
```

Step IV is the last step. Using the same rule, which element will be 4th to the right of 'fox' in Step III for the input below?

```
Input: emu 92 55 fox 38 87 gnu 90 owl bat
```

(a) 92 (b) bat (c) 90 (d) 87 (e) emu

<details><summary>Solution</summary>

**Answer: (b)**

**Rule:** In each step, the word that comes *last* in alphabetical order moves to the left side, just after the words already arranged. At the same time, the *smallest* remaining number moves to the right side, just before the numbers already arranged.

- Step I: owl emu 92 55 fox 87 gnu 90 bat 38
- Step II: owl gnu emu 92 fox 87 90 bat 55 38
- Step III: owl gnu fox emu 92 90 bat 87 55 38

In Step III, counting 4 places to the right of fox gives emu, 92, 90 and then **bat**.

**Concept / shortcut:** When the words are arranged in reverse alphabetical order, check whether the numbers are also arranged in a reversed sense (smallest at the far right).
</details>

### Q25. Point M is 10 m north of point N. Point O is 10 m east of M. Point P is 5 m south of O. Point Q is 15 m west of P. In which direction is Q with respect to N?
(a) North-East (b) South-West (c) West (d) North (e) North-West

<details><summary>Solution</summary>

**Answer: (e)**

Take N = (0, 0). Then M = (0, 10), O = (10, 10), P = (10, 5) and Q = (−5, 5). Q is west and north of N, so the direction is **North-West**.

**Concept / shortcut:** The sign of the x and y coordinates gives the quadrant directly: (−, +) = North-West.
</details>

---

## Answer key

| Q | Ans | Q | Ans | Q | Ans | Q | Ans | Q | Ans |
|---|---|---|---|---|---|---|---|---|---|
| 1 | a | 6 | a | 11 | a | 16 | c | 21 | e |
| 2 | c | 7 | e | 12 | d | 17 | b | 22 | a |
| 3 | d | 8 | b | 13 | d | 18 | c | 23 | c |
| 4 | a | 9 | d | 14 | c | 19 | e | 24 | b |
| 5 | e | 10 | b | 15 | d | 20 | b | 25 | e |

[← Set 02](set-02.md) · [Back to README](README.md) · Next: [Set 04 →](set-04.md)
