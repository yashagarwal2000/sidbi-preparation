# Set 02 · Reasoning (25 questions)

[← Chapter README](README.md) · [Mistake log](../mistake-log.md)

**Time: 15 minutes for the first 15 questions (sectional practice), or 25 minutes for the full set**

Attempt each question **before** you open its solution. ¼ mark is deducted for each wrong answer.

---

## Directions (Q1–Q5): Circular seating arrangement

Eight persons — A, B, C, D, E, F, G and H — sit around a circular table, equally spaced and all facing the centre. They are not necessarily seated in that order.

- A sits opposite B.
- C sits second to the left of A.
- H is an immediate neighbour of both B and C.
- G sits third to the left of H.
- D is not an immediate neighbour of C.
- E is not an immediate neighbour of A.

### Q1. Who sits second to the right of E?
(a) B (b) G (c) C (d) H (e) D

<details><summary>Solution</summary>

**Answer: (d)**

When everyone faces the centre, **left = clockwise** and **right = anticlockwise**. Number the seats 0–7 clockwise and put A at seat 0.

1. B is opposite A, so B = 4. C is second to the left of A, so C = 2.
2. Only seat 3 touches both C (2) and B (4), so H = 3.
3. G is third to the left of H: 3 + 3 = 6, so G = 6.
4. Seats 1, 5 and 7 remain for D, E and F. D is not next to C, so D ≠ 1. E is not next to A (A's neighbours are seats 1 and 7), so E = 5. That leaves D = 7 and F = 1.

```
              A
         D         F
       G             C
         E         H
              B
```

Clockwise from A: A → F → C → H → B → E → G → D → A.

E = 5. Second to the right means two seats anticlockwise: 5 → 4 → 3, which is **H**.

**Concept / shortcut:** For a centre-facing circle, convert every clue to clockwise steps: left = +n and right = −n. Fixing the first person at seat 0 removes rotations.
</details>

### Q2. Who sits opposite F?
(a) G (b) D (c) E (d) H (e) B

<details><summary>Solution</summary>

**Answer: (c)**

F = 1. The seat opposite is 1 + 4 = 5, which is **E**.

**Concept / shortcut:** In an 8-seat circle, the opposite seat is ±4.
</details>

### Q3. What is the position of D with respect to C?
(a) Third to the left (b) Third to the right (c) Second to the right (d) Fourth to the left (e) Immediate right

<details><summary>Solution</summary>

**Answer: (b)**

C = 2 and D = 7. Moving anticlockwise (C's right): 2 → 1 → 0 → 7. D is **third to the right** of C. This is the same as fifth to the left, which is not offered.

**Concept / shortcut:** In a circle of n seats, kth to the right = (n − k)th to the left. Check both before you mark an answer.
</details>

### Q4. Four of the following five pairs are alike in a certain way based on the arrangement. Which pair does not belong to the group?
(a) B–E (b) A–C (c) H–E (d) G–A (e) D–F

<details><summary>Solution</summary>

**Answer: (a)**

The rule is: second person = second to the left of the first. A(0)→C(2), H(3)→E(5), G(6)→A(0) and D(7)→F(1) all fit. Second to the left of B(4) is G(6), not E, so B–E is the odd one out.

**Concept / shortcut:** Write each pair as a seat difference. The odd pair has a different difference.
</details>

### Q5. Counting from the left of G, how many persons sit between G and C?
(a) Two (b) Four (c) One (d) Five (e) Three

<details><summary>Solution</summary>

**Answer: (e)**

G's left is clockwise: from 6 the seats run 7 (D), 0 (A), 1 (F) and then reach 2 (C). The three persons between them are D, A and F.

**Concept / shortcut:** "Counting from the left/right of X" fixes the direction. The count from the other direction is (n − 2) − this count. Here it is 6 − 3 = 3 as well.
</details>

---

## Standalone questions (Q6–Q15)

**Directions (Q6–Q8):** Each question gives some statements followed by conclusions. Treat the statements as true, even if they seem to conflict with commonly known facts. Then decide which conclusion(s) logically follow.
Options: (a) Only I follows (b) Only II follows (c) Either I or II follows (d) Neither I nor II follows (e) Both I and II follow

### Q6. Statements: No laptop is a phone. All phones are tablets. Some tablets are watches.
Conclusions: I. Some tablets are not laptops. II. Some watches are phones.

(a) Only I (b) Only II (c) Either I or II (d) Neither I nor II (e) Both I and II

<details><summary>Solution</summary>

**Answer: (a)**

I: Every phone is a tablet, and no phone is a laptop. So the tablets that are phones are not laptops, and I follows. II: The watches that are tablets need not be phones, so II does not follow.

**Concept / shortcut:** All B are C + No A is B gives "Some C are not A". The reverse form, "No C is A", is **not** valid.
</details>

### Q7. Statements: Some coins are notes. All notes are cards.
Conclusions: I. All coins are cards. II. Some coins are not cards.

(a) Only I (b) Only II (c) Either I or II (d) Neither I nor II (e) Both I and II

<details><summary>Solution</summary>

**Answer: (c)**

Neither conclusion is definite on its own. The coins outside "notes" may or may not be cards. But I ("All coins are cards") and II ("Some coins are not cards") are complementary, with the same subject and predicate, so exactly one of them must be true.

**Concept / shortcut:** Use "Either–or" only when both conclusions fail individually **and** they form an All / Some-not or Some / No pair on the same two terms.
</details>

### Q8. Statements: Only a few doors are windows. No window is a wall. All walls are roofs.
Conclusions: I. Some doors are walls. II. All windows are roofs.

(a) Only I (b) Only II (c) Either I or II (d) Neither I nor II (e) Both I and II

<details><summary>Solution</summary>

**Answer: (d)**

I: The doors that are not windows may or may not be walls, so I is possible but not definite. II: Windows are kept out of walls only. They may or may not lie in the "roof but not wall" region, so II is possible but not definite.

**Concept / shortcut:** "Possible" is not the same as "follows". Unless the conclusion is phrased as a possibility, it needs certainty.
</details>

**Directions (Q9–Q10):** Options: (a) Only I is true (b) Only II is true (c) Either I or II is true (d) Neither I nor II is true (e) Both I and II are true

### Q9. Statements: X ≥ Y = Z > W; V ≤ Z
Conclusions: I. X > W II. V < Y

(a) Only I (b) Only II (c) Either I or II (d) Neither I nor II (e) Both I and II

<details><summary>Solution</summary>

**Answer: (a)**

I: X ≥ Y = Z > W, so X > W. ✔ II: V ≤ Z = Y, so V ≤ Y. "V < Y" is not certain because V may equal Y. ✘

**Concept / shortcut:** "≤" never proves "<". Check whether the conclusion's sign is strict or open.
</details>

### Q10. In the following question, `A @ B` means A < B, `A # B` means A ≥ B, `A % B` means A > B, `A & B` means A = B, and `A ^ B` means A ≤ B.
Statement: `F % G & H ^ I`
Conclusions: I. `I % G` II. `I & G`

(a) Only I (b) Only II (c) Either I or II (d) Neither I nor II (e) Both I and II

<details><summary>Solution</summary>

**Answer: (c)**

Decoded: F > G = H ≤ I, so I ≥ G. I says I > G and II says I = G. Neither is certain alone, but together they make up I ≥ G. **Either I or II** is true.

**Concept / shortcut:** If the derived relation is "≥" and the conclusions are ">" and "=" on the same pair, the answer is Either–or.
</details>

### Q11. Pointing to a man in a photograph, Nisha said, "His mother is the only daughter of my mother." How is Nisha related to the man?
(a) Sister (b) Aunt (c) Grandmother (d) Daughter (e) Mother

<details><summary>Solution</summary>

**Answer: (e)**

"The only daughter of my mother" is Nisha herself, since Nisha is female. So the man's mother is Nisha, and Nisha is his **mother**.

**Concept / shortcut:** When a speaker of the same gender is described as the "only son/daughter of my parent", that person is the speaker.
</details>

### Q12. In a family of six — T, U, V, W, X and Y — U is the son of T. V is the wife of U. W and X are the children of U and V. Y is the brother of U. How is Y related to W?
(a) Father (b) Uncle (c) Brother (d) Grandfather (e) Cousin

<details><summary>Solution</summary>

**Answer: (b)**

Y is the brother of W's father U, so Y is W's (paternal) **uncle**.

**Concept / shortcut:** Father's brother = paternal uncle. Mother's brother = maternal uncle.
</details>

### Q13. Point P is 8 m east of point Q. Point R is 3 m north of P. Point S is 4 m west of R. How far is S from Q, and in which direction?
(a) 5 m, North-West (b) 7 m, North-East (c) 5 m, North-East (d) 4 m, North (e) 3 m, East

<details><summary>Solution</summary>

**Answer: (c)**

Take Q = (0, 0). Then P = (8, 0), R = (8, 3) and S = (4, 3). The distance is √(4² + 3²) = **5 m**. S is east and north of Q, so the direction is **North-East**.

**Concept / shortcut:** Coordinates beat sketches when there are three or more legs.
</details>

### Q14. In a certain code, MOUSE is written as FTVPN. How is CABLE written in that code?
(a) DBCMF (b) FMCBD (c) FMCBE (d) EMCBD (e) FLCBD

<details><summary>Solution</summary>

**Answer: (b)**

MOUSE reversed is ESUOM. Shifting each letter by +1 gives FTVPN. For CABLE: reversed it is ELBAC, and shifting by +1 gives **FMCBD**.

**Concept / shortcut:** If the code's first letter relates to the word's *last* letter, test "reverse, then shift".
</details>

### Q15. In a certain code, 'data flows' is written as 'c4b e5t' and 'server' is written as 'r6s'. How is 'cloud' written in that code?
(a) d5c (b) b5c (c) b4e (d) c5e (e) b5e

<details><summary>Solution</summary>

**Answer: (e)**

Each word's code is: (letter before the first letter) + (number of letters) + (letter after the last letter). Check: data → c 4 b ✔, flows → e 5 t ✔, server → r 6 s ✔. Applying it to cloud gives b 5 e = **b5e**.

**Concept / shortcut:** In new-pattern word coding, break each code into three parts: a first-letter link, a length or count, and a last-letter link.
</details>

---

## Directions (Q16–Q20): Box puzzle

Seven boxes — P, Q, R, S, T, U and V — are stacked one above another. The bottom position is numbered 1 and the top position is numbered 7. Each box is a different colour: Red, Blue, Green, Yellow, White, Black and Pink.

- Three boxes are placed between Q and R, and R is above Q.
- The White box is placed immediately below T.
- T is placed immediately below R.
- U is the Red box and is placed immediately above S.
- Only one box is placed between the Blue box and the White box.
- Q is placed above U.
- The Black box is at the top.
- V is placed above the Blue box but below the White box.
- The Yellow box is placed immediately above the Blue box.
- The Pink box is placed below the Yellow box.

### Q16. Which box is Green?
(a) T (b) V (c) P (d) S (e) R

<details><summary>Solution</summary>

**Answer: (a)**

1. R = Q + 4, so (Q, R) is (1, 5), (2, 6) or (3, 7).
   - (1, 5): Q must be above U, which is impossible when Q = 1. ✘
   - (2, 6): U = 1, so S would be at 0. ✘
   - (3, 7): T = 6, White = 5, U = 2 and S = 1. ✔
2. Positions 4 and 5 remain for P and V. Blue is two away from White (5), so Blue is at 3 or 7. V lies between Blue and White, so Blue = 3 (Q) and V = 4. That puts P at 5 (White).
3. Black is at the top (R). Yellow is immediately above Blue, so Yellow = 4 (V).
4. Green and Pink are left for T (6) and S (1). Pink is below Yellow, so S is Pink and T is **Green**.

| Position | Box | Colour |
|---|---|---|
| 7 | R | Black |
| 6 | T | Green |
| 5 | P | White |
| 4 | V | Yellow |
| 3 | Q | Blue |
| 2 | U | Red |
| 1 | S | Pink |

**Concept / shortcut:** Chain the "immediately" clues first (R → T → White). They behave like a single block.
</details>

### Q17. How many boxes are placed between U and the White box?
(a) One (b) Three (c) Two (d) None (e) Four

<details><summary>Solution</summary>

**Answer: (c)**

U is at 2 and White (P) is at 5. Between them are positions 3 and 4, so **two** boxes.

**Concept / shortcut:** Boxes between = position difference − 1.
</details>

### Q18. Which box is placed immediately above V?
(a) Q (b) T (c) U (d) R (e) P

<details><summary>Solution</summary>

**Answer: (e)**

V is at 4, so the box at 5 is **P**.

**Concept / shortcut:** Read the answer straight from the final table.
</details>

### Q19. Four of the following five are alike in a certain way based on the arrangement. Which one does not belong to the group?
(a) R–Green (b) P–Yellow (c) Q–Red (d) T–Blue (e) U–Pink

<details><summary>Solution</summary>

**Answer: (d)**

The rule is: box – colour of the box immediately below it. R → T (Green), P → V (Yellow), Q → U (Red) and U → S (Pink) all fit. The box below T is P, which is White, not Blue.

**Concept / shortcut:** Test the rule "immediately below/above" before trying anything more complex.
</details>

### Q20. What is the colour of box S?
(a) Yellow (b) Pink (c) Red (d) Green (e) Black

<details><summary>Solution</summary>

**Answer: (b)**

S is at the bottom and is **Pink**.

**Concept / shortcut:** The last colour pair (Green/Pink) was decided by the relative clue "Pink below Yellow".
</details>

---

## Standalone questions (Q21–Q25)

### Q21. Five friends — A, B, C, D and E — all have different heights. A is taller than B but shorter than C. D is shorter than B. E is taller than C. Who is the second shortest?
(a) A (b) D (c) C (d) B (e) E

<details><summary>Solution</summary>

**Answer: (d)**

The order from tallest is E > C > A > B > D. The second shortest is **B**.

**Concept / shortcut:** Write the chain with ">" as you read. Each new clue extends one end of the chain.
</details>

### Q22. Study the following arrangement:

```
M 3 @ J 8 # K 2 R % 6 T & E 9 * P 4 W $ 7 A
```

If all the symbols are removed from the arrangement, which element will be 7th from the right end?
(a) T (b) E (c) 9 (d) P (e) 6

<details><summary>Solution</summary>

**Answer: (b)**

Without symbols, the arrangement is M 3 J 8 K 2 R 6 T E 9 P 4 W 7 A. Counting from the right: A(1), 7(2), W(3), 4(4), P(5), 9(6), **E(7)**.

**Concept / shortcut:** You do not need to rewrite the whole series. Count from the right end and skip symbols as you go.
</details>

### Q23. What comes next in the series: AZ, CX, FU, JQ, ?
(a) OL (b) NL (c) OM (d) PL (e) OK

<details><summary>Solution</summary>

**Answer: (a)**

The first letters go A(1), C(3), F(6), J(10), adding +2, +3, +4, so the next is +5 = O(15). The second letters go Z(26), X(24), U(21), Q(17), subtracting 2, 3, 4, so the next is −5 = L(12). The answer is **OL**.

**Concept / shortcut:** Split two-letter terms into two separate series.
</details>

### Q24. A word and number arrangement machine rearranges an input line step by step, following a particular rule. Here is an illustration:

```
Input:    moon 87 stream 11 17 brook 24 sky
Step I:   sky 11 moon 87 stream 17 brook 24
Step II:  sky 11 moon 17 87 stream brook 24
Step III: sky 11 moon 17 brook 24 87 stream
Step IV:  sky 11 moon 17 brook 24 stream 87
```

Step IV is the last step. Using the same rule, how many elements will be placed between 'tree' and '66' in Step III for the input below?

```
Input: 66 71 17 meadow sky 36 brook tree 22 horizon
```

(a) Two (b) Four (c) One (d) Three (e) None

<details><summary>Solution</summary>

**Answer: (d)**

**Rule:** In each step, the shortest remaining word and then the smallest remaining number are placed, in that order, just after the elements already arranged at the left end.

- Step I: sky 17 66 71 meadow 36 brook tree 22 horizon
- Step II: sky 17 tree 22 66 71 meadow 36 brook horizon
- Step III: sky 17 tree 22 brook 36 66 71 meadow horizon

In Step III, tree is 3rd and 66 is 7th, so **three** elements lie between them (22, brook, 36).

**Concept / shortcut:** If the arranged words grow in length (3, 4, 5, …), the rule is based on the number of letters, not on alphabetical order.
</details>

### Q25. At 9:00 a.m., the minute hand of a wall clock points towards the West. In which direction will the hour hand point at 1:30 p.m.?
(a) North-East (b) South-West (c) North (d) South-East (e) North-West

<details><summary>Solution</summary>

**Answer: (e)**

At 9:00 the minute hand points to 12, so the "12" mark points West. The other marks follow: 3 → North, 6 → East and 9 → South. At 1:30 the hour hand is halfway between 12 and 3 (45° past 12). Halfway between West and North is **North-West**.

**Concept / shortcut:** Fix the 12 mark, rotate the whole compass to match, and then read the hand's angle (30° per hour).
</details>

---

## Answer key

| Q | Ans | Q | Ans | Q | Ans | Q | Ans | Q | Ans |
|---|---|---|---|---|---|---|---|---|---|
| 1 | d | 6 | a | 11 | e | 16 | a | 21 | d |
| 2 | c | 7 | c | 12 | b | 17 | c | 22 | b |
| 3 | b | 8 | d | 13 | c | 18 | e | 23 | a |
| 4 | a | 9 | a | 14 | b | 19 | d | 24 | d |
| 5 | e | 10 | c | 15 | e | 20 | b | 25 | e |

[← Set 01](set-01.md) · [Back to README](README.md) · Next: [Set 03 →](set-03.md)
