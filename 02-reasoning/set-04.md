# Set 04 · Reasoning (25 questions) · Slightly harder

[← Chapter README](README.md) · [Mistake log](../mistake-log.md)

**Time: 15 minutes for the first 15 questions (sectional practice), or 25 minutes for the full set**

Attempt each question **before** you open its solution. ¼ mark is deducted for each wrong answer. This set is pitched a notch above the exam, so do not worry if it takes longer.

---

## Directions (Q1–Q5): Circular seating (mixed facing)

Eight persons — K, L, M, N, O, P, Q and R — sit around a circular table, equally spaced. Some face the centre and some face outside (away from the centre). They are not necessarily seated in that order.

- K faces the centre. M sits second to the left of K.
- M faces the same direction as K.
- R sits to the immediate left of M.
- L sits opposite K, and L faces the opposite direction to R.
- Q sits second to the right of R.
- O sits opposite Q and is an immediate neighbour of K.
- N sits third to the right of R.
- P sits to the immediate right of N.
- Q faces the same direction as L.
- Exactly four persons face the centre.

### Q1. Which of the following persons face outside?
(a) K, M, L (b) O, R, N, P (c) R, N, Q (d) O, R, N (e) R, N, P, L

<details><summary>Solution</summary>

**Answer: (b)**

Number the seats 0–7 clockwise, with K at seat 0.
- **Facing the centre:** left = clockwise (+1), right = anticlockwise (−1).
- **Facing outside:** left = anticlockwise (−1), right = clockwise (+1).

1. K faces the centre, so M = 0 + 2 = 2. M also faces the centre.
2. R is to the immediate left of M, and M faces the centre, so R = 3.
3. L is opposite K, so L = 4.
4. Q is second to the right of R. If R faces the centre, Q = 1; if R faces outside, Q = 5.
5. O is opposite Q and next to K (seat 1 or 7). If Q = 1, then O = 5, which is not next to K. ✘ So Q = 5, O = 1, and **R faces outside**.
6. L faces the opposite way to R, so **L faces the centre**.
7. N is third to the right of R. R faces outside, so N = 3 + 3 = 6. P takes the last seat, 7.
8. P is to the immediate right of N. If N faced the centre, its right would be seat 5 (Q). ✘ So **N faces outside**, and its right is seat 7. ✔
9. Q faces the same way as L, so **Q faces the centre**. That makes four centre-facing persons (K, M, L, Q), so **O and P face outside**.

```
                  K (in)
        P (out)            O (out)
    N (out)                    M (in)
        Q (in)             R (out)
                  L (in)
```

Clockwise: K → O → M → R → L → Q → N → P → K.

The persons facing outside are **O, R, N and P**.

**Concept / shortcut:** In a mixed-facing circle, a "left/right of X" clue gives you X's facing direction when you already know both seats. Use those clues to settle the facings.
</details>

### Q2. Who sits second to the left of N?
(a) L (b) Q (c) P (d) K (e) R

<details><summary>Solution</summary>

**Answer: (a)**

N faces outside, so its left is anticlockwise: 6 → 5 → 4, which is **L**.

**Concept / shortcut:** Always check the facing of the reference person, not the person you are looking for.
</details>

### Q3. What is the position of O with respect to R?
(a) Second to the left (b) Second to the right (c) Third to the left (d) Immediate right (e) Fourth to the right

<details><summary>Solution</summary>

**Answer: (a)**

R faces outside, so its left is anticlockwise: 3 → 2 → 1, which is O. O is **second to the left** of R.

**Concept / shortcut:** If the reference person faces outside, flip the usual left/right convention.
</details>

### Q4. Counting from the right of P, how many persons sit between P and M?
(a) One (b) Three (c) Four (d) Five (e) Two

<details><summary>Solution</summary>

**Answer: (e)**

P faces outside, so its right is clockwise: 7 → 0 (K) → 1 (O) → 2 (M). The persons between are K and O, so **two**.

**Concept / shortcut:** Counting from one side gives c persons. Counting from the other side gives (n − 2 − c). Here, 6 − 2 = 4 from P's left.
</details>

### Q5. Which of the following statements is true?
- (a) Q faces outside.
- (b) K sits to the immediate right of O.
- (c) Both immediate neighbours of L face the centre.
- (d) N sits opposite M.
- (e) P faces the centre.

<details><summary>Solution</summary>

**Answer: (d)**

M = 2 and N = 6, so N sits opposite M. The others are false:
- (a) Q faces the centre.
- (b) O faces outside, so its right is seat 2 (M), not K.
- (c) R, next to L, faces outside.
- (e) P faces outside.

**Concept / shortcut:** For statement (b), use O's own facing to decide which side is "right".
</details>

---

## Standalone questions (Q6–Q15)

**Directions (Q6–Q8):** Each question gives some statements followed by conclusions. Treat the statements as true, even if they seem to conflict with commonly known facts. Then decide which conclusion(s) logically follow.
Options: (a) Only I follows (b) Only II follows (c) Either I or II follows (d) Neither I nor II follows (e) Both I and II follow

### Q6. Statements: Only a few hosts are nodes. All nodes are links. No link is a port.
Conclusions: I. Some links are not hosts. II. All hosts being links is a possibility.

(a) Only I (b) Only II (c) Either I or II (d) Neither I nor II (e) Both I and II

<details><summary>Solution</summary>

**Answer: (b)**

I: Links could be just the nodes, and all nodes could be hosts. Then every link would be a host, so I is not definite. ✘ II: The hosts that are not nodes can still lie in the "link but not node" region. Nothing forbids it. ✔

**Concept / shortcut:** "Only a few A are B" restricts A (some A are not B). It places **no** restriction on B, so all B can still be A.
</details>

### Q7. Statements: Some files are folders. Only a few folders are drives. No drive is a disk.
Conclusions: I. Some files are disks. II. No file is a disk.

(a) Only I (b) Only II (c) Either I or II (d) Neither I nor II (e) Both I and II

<details><summary>Solution</summary>

**Answer: (c)**

There is no definite link between files and disks, because the only "No" statement is about drives. Neither I nor II is certain, but "Some files are disks" and "No file is a disk" are complementary, so exactly one must be true.

**Concept / shortcut:** Some / No on the **same pair of terms**, where neither is definite, gives Either–or.
</details>

### Q8. Statements: All keys are locks. No lock is a door. Some doors are gates.
Conclusions: I. No key is a door. II. Some gates are not locks.

(a) Only I (b) Only II (c) Either I or II (d) Neither I nor II (e) Both I and II

<details><summary>Solution</summary>

**Answer: (e)**

I: Keys sit inside locks, and locks never overlap doors, so no key is a door. ✔ II: The gates that are doors cannot be locks. ✔

**Concept / shortcut:** All A are B + No B is C gives No A is C. Some C are D + No B is C gives Some D are not B.
</details>

**Directions (Q9–Q10):** Options for Q9: (a) Only I is true (b) Only II is true (c) Either I or II is true (d) Neither I nor II is true (e) Both I and II are true

### Q9. In the following question, `A @ B` means A ≥ B, `A # B` means A < B, `A % B` means A = B, `A & B` means A > B, and `A ^ B` means A ≤ B.
Statements: `P @ Q`, `Q & R`, `S # R`, `R ^ T`, `U @ T`
Conclusions: I. `U & R` II. `U % R`

(a) Only I (b) Only II (c) Either I or II (d) Neither I nor II (e) Both I and II

<details><summary>Solution</summary>

**Answer: (c)**

Decoded: P ≥ Q > R, S < R, R ≤ T and U ≥ T. The relevant chain is U ≥ T ≥ R, so U ≥ R.
I says U > R and II says U = R. Neither is certain alone, but together they cover U ≥ R, so the answer is Either–or.

**Concept / shortcut:** Extract only the chain that links the two letters in the conclusion. Ignore P, Q and S here.
</details>

### Q10. In which of the following expressions is 'X > Y' definitely true?
(a) X ≥ A < B = Y (b) X = A ≤ B > Y (c) X ≥ A ≥ B ≥ Y (d) X > A ≥ B = Y (e) X > A ≤ B < Y

<details><summary>Solution</summary>

**Answer: (d)**

- (d) X > A ≥ B = Y, so X > Y. ✔
- (c) gives only X ≥ Y, which is not strict.
- (a), (b) and (e) all contain a reversed sign, so no relation can be drawn.

**Concept / shortcut:** For "definitely X > Y", every sign must point the same way **and** at least one must be strict.
</details>

### Q11. In a family of seven members — A, B, C, D, E, F and G — there are two married couples and three generations. B is the husband of D. A is the father of B. G is the daughter of D. E is the sister of B. C is the mother of E. F is the son of B. How is F related to E?
(a) Son (b) Nephew (c) Brother (d) Cousin (e) Grandson

<details><summary>Solution</summary>

**Answer: (b)**

C is the mother of E, and E is B's sister, so C is also B's mother. That makes A and C the first couple.
- Generation 1: A + C
- Generation 2: B + D, and E (B's sister)
- Generation 3: F (son) and G (daughter) of B and D

F is the son of E's brother, so F is E's **nephew**.

**Concept / shortcut:** Use the "two couples / three generations" condition to place the one person whose parents are not stated (C).
</details>

### Q12. In a code, 'P + Q' means P is the husband of Q, 'P − Q' means P is the sister of Q, 'P × Q' means P is the son of Q, and 'P ÷ Q' means P is the mother of Q. Which of the following expressions means that M is the maternal uncle of N?
(a) `M + J ÷ N` (b) `M − J ÷ N` (c) `M × J ÷ L ÷ N` (d) `M × J + L ÷ N` (e) `N × L − M`

<details><summary>Solution</summary>

**Answer: (c)**

(c) M is the son of J, and J is the mother of L, so M is L's brother. L is the mother of N. M is therefore the brother of N's mother, which is N's **maternal uncle**. ✔

The others:
- (a) M is N's father.
- (b) M is female (N's aunt).
- (d) M and N are both children of J, so they are siblings.
- (e) M's gender is unknown.

**Concept / shortcut:** The target relation needs (i) M's gender to be male, (ii) a sibling link, and (iii) a female parent of N. Reject any option that is missing one of these.
</details>

### Q13. Point A is 12 m west of point B. Point C is 5 m north of B. Point D is 4 m south of A. What is the distance between C and D, and in which direction is D with respect to C?
(a) 15 m, South-West (b) 13 m, South-West (c) 15 m, North-East (d) 17 m, South-West (e) 15 m, South-East

<details><summary>Solution</summary>

**Answer: (a)**

Take B = (0, 0). Then A = (−12, 0), C = (0, 5) and D = (−12, −4). From C to D, the change is Δx = −12 and Δy = −9. The distance is √(144 + 81) = **15 m**, and D lies to the **South-West** of C.

**Concept / shortcut:** 9-12-15 is the 3-4-5 triple multiplied by 3. Spot multiples of common triples to save time.
</details>

### Q14. In a certain code, WINDOW is written as DLWMRD and CABLE is written as VOYZX. How is SIGNAL written in that code?
(a) HRTMZO (b) OZMTRH (c) OZNTRH (d) OAMTRH (e) OZMTSH

<details><summary>Solution</summary>

**Answer: (b)**

Each letter is replaced by its opposite letter (A↔Z, B↔Y, and so on, where the positions sum to 27), and then the word is reversed. For SIGNAL, the opposites are H R T M Z O. Reversed, this gives **OZMTRH**. Check: CABLE gives X Z Y O V, which reversed is VOYZX. ✔

**Concept / shortcut:** Memorise the opposite pairs AZ, BY, CX, DW, EV, FU, GT, HS, IR, JQ, KP, LO and MN.
</details>

### Q15. In a certain code language, 'deep blue sea' is written as '3uy 4dc 4fn' and 'open source code' is written as '4ec 6uc 4ql'. How is 'cloud native apps' written in that code language?
(a) 5eb 6pc 4cq (b) 4cq 6pc 5ef (c) 4cr 6pc 5eb (d) 4cq 6qc 5eb (e) 4cq 6pc 5eb

<details><summary>Solution</summary>

**Answer: (e)**

Each word's code is: (number of letters) + (first letter + 2) + (last letter − 2). The words are also coded in **reverse order**. Check: deep gives 4, f, n = 4fn, and it appears last. ✔
For "cloud native apps": cloud → 5eb, native → 6pc, apps → 4cq. Reversed order gives **4cq 6pc 5eb**.

**Concept / shortcut:** Match the codes to the words by length first. That reveals the order (here, reversed) before you decode any letters.
</details>

---

## Directions (Q16–Q20): Floor-and-flat puzzle

A building has four floors. The lowest floor is numbered 1 and the topmost is numbered 4. Each floor has two flats: a West flat and an East flat. The West flat of each floor is directly above the West flat of the floor below, and likewise for the East flats. Eight persons — B, D, F, G, H, J, K and M — live in these eight flats, one in each.

- G lives in the flat immediately above M's flat, and both live in West flats.
- Only one floor lies between M's floor and H's floor, and H lives in the same type of flat (West/East) as M.
- J lives on the same floor as H.
- K lives in an East flat on an even-numbered floor.
- B lives in the flat immediately above F's flat.
- F does not live on the same floor as D.
- D lives on an even-numbered floor, below G's floor.

### Q16. Who lives in the East flat of floor 3?
(a) K (b) B (c) F (d) M (e) D

<details><summary>Solution</summary>

**Answer: (c)**

1. M and G are both West, with G one floor above M. H is West and two floors from M.
   - M = 1, G = 2, H = 3 (West).
   - M = 2, G = 3, H = 4 (West).
   - M = 3, G = 4, H = 1 (West).
2. J is on H's floor, so J takes H's East flat.
3. **Case M = 1:** D must be on an even floor below G = 2, which is impossible. ✘
4. **Case M = 2:** J = 4E and K = 2E. The flats left are 1W, 1E and 3E. B must be directly above F, but the flat above each of these is already taken (2W = M, 2E = K, 4E = J). ✘
5. **Case M = 3:** G = 4W, H = 1W and J = 1E. D is on an even floor below 4, so D is in 2W or 2E.
   - F = 3E, B = 4E: then K = 2E and D = 2W. ✔
   - F = 2E, B = 3E: then K = 4E and D = 2W. But this puts F on the same floor as D. ✘

| Floor | West | East |
|---|---|---|
| 4 | G | B |
| 3 | M | F |
| 2 | D | K |
| 1 | H | J |

East flat of floor 3 = **F**.

**Concept / shortcut:** Grid puzzles are two-dimensional, so a clue like "immediately above" fixes both the floor **and** the side. Use such clues to remove cases quickly.
</details>

### Q17. Who lives immediately below K?
(a) J (b) H (c) D (d) F (e) No one

<details><summary>Solution</summary>

**Answer: (a)**

K is in 2E, and the flat below it, 1E, belongs to **J**.

**Concept / shortcut:** "Immediately below" means the same side, one floor down.
</details>

### Q18. Which of the following pairs lives on the same floor?
(a) G, F (b) M, B (c) H, D (d) D, K (e) J, K

<details><summary>Solution</summary>

**Answer: (d)**

D (2W) and K (2E) are both on floor 2.

**Concept / shortcut:** Read the answer across a row of the grid.
</details>

### Q19. How many persons live on floors above K's floor?
(a) Two (b) Three (c) Four (d) Five (e) Six

<details><summary>Solution</summary>

**Answer: (c)**

K is on floor 2. Floors 3 and 4 have two flats each, so **four** persons live above K's floor.

**Concept / shortcut:** Persons above a floor = 2 × (number of floors above it).
</details>

### Q20. Four of the following five pairs are alike in a certain way based on the arrangement. Which pair does not belong to the group?
(a) H–D (b) M–G (c) J–K (d) F–B (e) D–F

<details><summary>Solution</summary>

**Answer: (e)**

In each of the other pairs, the second person lives in the flat directly above the first (same side, next floor). D (2W) and F (3E) are diagonal, not vertical.

**Concept / shortcut:** In a grid, check both the floor difference and the side.
</details>

---

## Standalone questions (Q21–Q25)

### Q21. In a row of children facing north, Tara is 12th from the left end and Ved is 17th from the right end. When Tara and Ved interchange positions, Tara becomes 20th from the left end. How many children are there in the row?
(a) 35 (b) 37 (c) 38 (d) 36 (e) 34

<details><summary>Solution</summary>

**Answer: (d)**

After the interchange, Tara occupies Ved's old place, so Ved's old place is 20th from the left. It is also 17th from the right. Total = 20 + 17 − 1 = **36**. Tara's original rank (12th) is a distractor.

**Concept / shortcut:** In interchange problems, the new rank belongs to the *other* person's old seat. Combine that seat's two ranks.
</details>

### Q22. Study the following arrangement:

```
K 5 # T 2 @ 8 D M % 3 F & 9 R * 6 V $ H 1 Z
```

If the first eleven elements are written in reverse order (the remaining elements stay as they are), which element will be 4th to the right of the 9th element from the left end?
(a) F (b) K (c) 9 (d) & (e) R

<details><summary>Solution</summary>

**Answer: (d)**

The first eleven elements are K 5 # T 2 @ 8 D M % 3. Reversed, they become 3 % M D 8 @ 2 T # 5 K.
The new arrangement is: 3 % M D 8 @ 2 T # 5 K F & 9 R * 6 V $ H 1 Z.
The 9th from the left is `#`. Four places to its right is the 13th element, which is **&**.

**Concept / shortcut:** You only need the 13th position. Since 13 > 11, it lies in the part that was not reversed, so you can read it straight from the original series. The original 13th element is `&`.
</details>

### Q23. In the word BLOCKCHAIN, how many pairs of letters have as many letters between them in the word as in the English alphabet (counting both forward and backward)?
(a) One (b) None (c) Two (d) More than three (e) Three

<details><summary>Solution</summary>

**Answer: (e)**

The positions in the word are B1 L2 O3 C4 K5 C6 H7 A8 I9 N10.
- B(1)–H(7): the word gap is 6, and B = 2, H = 8, so the alphabet gap is also 6. ✔
- O(3)–I(9): the word gap is 6, and O = 15, I = 9, so the alphabet gap is 6. ✔
- C(6)–A(8): the word gap is 2, and C = 3, A = 1, so the alphabet gap is 2. ✔

No other pair works, so there are **three** pairs.

**Concept / shortcut:** For each letter, look ahead only as far as the alphabet allows. Remember that the same letter appearing twice (C here) creates separate pairs.
</details>

### Q24. A word and number arrangement machine rearranges an input line step by step, following a particular rule. Here is an illustration:

```
Input:    45 kernel vault array 96 router 47 63
Step I:   kernel 96 45 vault array router 47 63
Step II:  kernel 96 router 63 45 vault array 47
Step III: kernel 96 router 63 vault 47 45 array
Step IV:  kernel 96 router 63 vault 47 array 45
```

Step IV is the last step. Using the same rule, which of the following will be Step III for the input below?

```
Input: 16 stack 83 62 node socket proxy 38 34 ledger
```

- (a) node 83 stack 62 16 socket proxy 38 34 ledger
- (b) node 83 stack 62 ledger 38 16 socket proxy 34
- (c) node 83 stack 62 ledger 38 socket 34 16 proxy
- (d) node 83 stack 62 ledger 34 16 socket proxy 38
- (e) node 83 ledger 62 stack 38 16 socket proxy 34

<details><summary>Solution</summary>

**Answer: (b)**

**Rule:** In each step, the word whose **last letter** comes earliest in the alphabet is placed first, followed by the **largest** remaining number. Both are placed just after the elements already arranged at the left. In the illustration, the last letters are kernel (l), router (r), vault (t) and array (y), which run in alphabetical order.

For the new input, the last letters are node (e), stack (k), ledger (r), socket (t) and proxy (y).
- Step I: node 83 16 stack 62 socket proxy 38 34 ledger
- Step II: node 83 stack 62 16 socket proxy 38 34 ledger
- Step III: node 83 stack 62 ledger 38 16 socket proxy 34

**Concept / shortcut:** If the words fit neither alphabetical nor length order, test other features in this order: last letter, number of vowels, then second letter.
</details>

### Q25. Kunal is facing north. He turns 135° clockwise, then 270° anticlockwise, and then 45° clockwise. Which direction is he facing now?
(a) West (b) East (c) South (d) North-West (e) South-West

<details><summary>Solution</summary>

**Answer: (a)**

Count clockwise turns as positive: +135 − 270 + 45 = −90. That is a net 90° anticlockwise from north, which is **West**.

**Concept / shortcut:** Add the turns as signed angles and take the result modulo 360. Then convert it to a direction once.
</details>

---

## Answer key

| Q | Ans | Q | Ans | Q | Ans | Q | Ans | Q | Ans |
|---|---|---|---|---|---|---|---|---|---|
| 1 | b | 6 | b | 11 | b | 16 | c | 21 | d |
| 2 | a | 7 | c | 12 | c | 17 | a | 22 | d |
| 3 | a | 8 | e | 13 | a | 18 | d | 23 | e |
| 4 | e | 9 | c | 14 | b | 19 | c | 24 | b |
| 5 | d | 10 | d | 15 | e | 20 | e | 25 | a |

[← Set 03](set-03.md) · [Back to README](README.md)
