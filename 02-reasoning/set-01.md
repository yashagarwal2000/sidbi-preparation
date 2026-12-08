# Set 01 · Reasoning (25 questions)

[← Chapter README](README.md) · [Mistake log](../mistake-log.md)

**Time: 15 minutes for the first 15 questions (sectional practice), or 25 minutes for the full set**

Attempt each question **before** you open its solution. ¼ mark is deducted for each wrong answer.

---

## Directions (Q1–Q5): Linear seating arrangement

Eight persons — P, Q, R, S, T, U, V and W — sit in a straight row, all facing north. They are not necessarily seated in that order.

- P sits fourth from the left end.
- Two persons sit between P and Q.
- S sits to the immediate right of Q.
- Only R sits between V and T.
- T is an immediate neighbour of P.
- W sits second to the left of Q.
- V does not sit to the right of T.

### Q1. Who sits third to the right of R?
(a) P (b) U (c) T (d) W (e) Q

<details><summary>Solution</summary>

**Answer: (d)**

Facing north, "right" means towards the right end. Number the seats 1–8 from the left.

1. P = 4. Two persons between P and Q, so Q = 1 or 7.
2. W is second to the left of Q, so Q cannot be 1. Hence Q = 7, W = 5 and S (immediately right of Q) = 8.
3. T is next to P, so T = 3 or 5. Seat 5 is taken by W, so T = 3.
4. Only R sits between V and T, and V is not to the right of T. So V = 1 and R = 2.
5. The only remaining seat, 6, goes to U.

| Seat | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|
| Person | V | R | T | P | W | U | Q | S |

R = 2, so third to the right is seat 5, which is **W**.

**Concept / shortcut:** Begin with the fixed seat (P = 4). Then use the clue that links two people who are still unplaced (W–Q), because it removes a whole case at once.
</details>

### Q2. How many persons sit between V and U?
(a) Three (b) Two (c) Five (d) None (e) Four

<details><summary>Solution</summary>

**Answer: (e)**

V = 1 and U = 6. The persons between them sit in seats 2–5 (R, T, P, W), so there are **four**.

**Concept / shortcut:** Persons between seats x and y = |x − y| − 1.
</details>

### Q3. Four of the following five pairs are alike in a certain way based on their positions in the arrangement. Which pair does not belong to the group?
(a) T–U (b) V–T (c) R–P (d) W–Q (e) U–S

<details><summary>Solution</summary>

**Answer: (a)**

In each pair, the second person sits second to the right of the first: V(1)–T(3), R(2)–P(4), W(5)–Q(7) and U(6)–S(8). In T(3)–U(6), the gap is 3 seats, so this pair is the odd one out.

**Concept / shortcut:** Turn each pair into seat numbers and compare the differences.
</details>

### Q4. Who sits at the extreme right end of the row?
(a) Q (b) U (c) S (d) V (e) W

<details><summary>Solution</summary>

**Answer: (c)**

Seat 8 belongs to **S**.

**Concept / shortcut:** For a row facing north, the extreme right is the last seat in your table.
</details>

### Q5. Which of the following statements is true?
- (a) U sits to the immediate left of W.
- (b) T sits exactly between R and P.
- (c) Q sits at the extreme right end.
- (d) Three persons sit between V and P.
- (e) W sits to the immediate right of U.

<details><summary>Solution</summary>

**Answer: (b)**

R = 2, T = 3 and P = 4, so T sits exactly between R and P. Why the others are false: (a) U is to the immediate *right* of W. (c) S is at the extreme right end. (d) Only two persons sit between V and P. (e) W is to the immediate *left* of U.

**Concept / shortcut:** Test each statement against the table. Do not rely on memory.
</details>

---

## Standalone questions (Q6–Q15)

**Directions (Q6–Q8):** Each question gives some statements followed by conclusions. Treat the statements as true, even if they seem to conflict with commonly known facts. Then decide which conclusion(s) logically follow.
Options: (a) Only I follows (b) Only II follows (c) Either I or II follows (d) Neither I nor II follows (e) Both I and II follow

### Q6. Statements: All pens are books. Some books are tables. No table is a chair.
Conclusions: I. Some pens are tables. II. Some books are not chairs.

(a) Only I (b) Only II (c) Either I or II (d) Neither I nor II (e) Both I and II

<details><summary>Solution</summary>

**Answer: (b)**

I: The books that are tables need not include any pens, so I does **not** follow. II: Some books are tables, and no table is a chair. Those books, therefore, are not chairs, so II **follows**.

**Concept / shortcut:** Some + No gives "Some … not": Some A are B and No B is C, so Some A are not C.
</details>

### Q7. Statements: Only a few cups are plates. All plates are bowls.
Conclusions: I. All cups are bowls. II. All cups being plates is a possibility.

(a) Only I (b) Only II (c) Either I or II (d) Neither I nor II (e) Both I and II

<details><summary>Solution</summary>

**Answer: (d)**

"Only a few cups are plates" means some cups are plates **and** some cups are not plates. I: The cups that are plates are bowls, but the other cups may or may not be bowls, so I does not follow. II: "All cups are plates" contradicts "some cups are not plates", so it is impossible. Neither conclusion follows.

**Concept / shortcut:** "Only a few A are B" = Some A are B + Some A are not B. So "All A are B" is never possible.
</details>

### Q8. Statements: Some apples are mangoes. No mango is a grape.
Conclusions: I. Some apples are not grapes. II. All grapes being apples is a possibility.

(a) Only I (b) Only II (c) Either I or II (d) Neither I nor II (e) Both I and II

<details><summary>Solution</summary>

**Answer: (e)**

I: The apples that are mangoes cannot be grapes, so I follows. II: Grapes must stay outside mangoes, but they can lie entirely inside the part of "apples" that is not mango. No statement forbids this, so II is possible.

**Concept / shortcut:** A possibility conclusion is true if you can draw at least one valid diagram for it. It is false only when a statement directly forbids it.
</details>

**Directions (Q9–Q10):** Options: (a) Only I is true (b) Only II is true (c) Either I or II is true (d) Neither I nor II is true (e) Both I and II are true

### Q9. Statement: P > Q ≥ R = S < T ≤ U
Conclusions: I. P > S II. U > R

(a) Only I (b) Only II (c) Either I or II (d) Neither I nor II (e) Both I and II

<details><summary>Solution</summary>

**Answer: (e)**

I: P > Q ≥ R = S, so P > S. ✔ II: U ≥ T > S = R, so U > R. ✔

**Concept / shortcut:** If every sign along the path between the two letters points the same way, the result is strict as soon as one sign is strict.
</details>

### Q10. In the following question, `A @ B` means A ≥ B, `A # B` means A > B, `A % B` means A = B, `A & B` means A ≤ B, and `A ^ B` means A < B.
Statement: `M # N % O & P ^ Q`
Conclusions: I. `N ^ Q` II. `M # P`

(a) Only I (b) Only II (c) Either I or II (d) Neither I nor II (e) Both I and II

<details><summary>Solution</summary>

**Answer: (a)**

Decoded: M > N = O ≤ P < Q.
I: N = O ≤ P < Q, so N < Q, which is `N ^ Q`. ✔
II: M > N = O ≤ P. The signs point in opposite directions, so no relation can be drawn between M and P. ✘

**Concept / shortcut:** Decode the statement into real signs once, write it down, and then solve it like a direct inequality.
</details>

### Q11. A is the father of B. B is the sister of C. C and D are a married couple, and E is their son. How is A related to E?
(a) Father (b) Grandfather (c) Uncle (d) Maternal uncle (e) Cannot be determined

<details><summary>Solution</summary>

**Answer: (b)**

B and C are siblings, so A is the father of C as well. E is the son of C, so A is E's **grandfather**. C's gender is unknown, but that does not change the answer "grandfather".

**Concept / shortcut:** Draw generations as rows: A → (B, C) → E. Two rows apart, with A male, the answer is grandfather.
</details>

### Q12. In a code, 'P + Q' means P is the mother of Q, 'P − Q' means P is the brother of Q, 'P × Q' means P is the father of Q, and 'P ÷ Q' means P is the sister of Q. If `J + K − L × M`, how is M related to J?
(a) Grandson (b) Granddaughter (c) Son (d) Nephew (e) Cannot be determined

<details><summary>Solution</summary>

**Answer: (e)**

J is the mother of K. K is the brother of L, so J is also L's mother. L is the father of M. M is therefore J's grandchild, but **M's gender is not given**. We cannot choose between grandson and granddaughter.

**Concept / shortcut:** Before you answer, check the gender of the person being asked about. This is the most common trap in blood relations.
</details>

### Q13. Ravi walks 10 m north, turns right and walks 6 m, turns right again and walks 4 m, and then turns left and walks 2 m. How far is he from his starting point, and in which direction?
(a) 10 m, North-East (b) 8 m, East (c) 10 m, North-West (d) 12 m, North-East (e) 14 m, South-East

<details><summary>Solution</summary>

**Answer: (a)**

Start at (0, 0). Walking 10 m north takes him to (0, 10). Turning right means he now faces east; 6 m takes him to (6, 10). Turning right again means he faces south; 4 m takes him to (6, 6). Turning left means he faces east; 2 m takes him to (8, 6).
Distance = √(8² + 6²) = **10 m**. He is east and north of the start, so the direction is **North-East**.

**Concept / shortcut:** Track the net east–west and north–south movement, then use Pythagorean triples (6-8-10, 3-4-5, 5-12-13).
</details>

### Q14. In a certain code, BRANCH is written as CTDRHN. How is CREDIT written in that code?
(a) DTHHMZ (b) DSHHNZ (c) DTGHNZ (d) DTHHNZ (e) DTHINZ

<details><summary>Solution</summary>

**Answer: (d)**

BRANCH → CTDRHN uses shifts of +1, +2, +3, +4, +5 and +6. Applying the same shifts: C+1 = D, R+2 = T, E+3 = H, D+4 = H, I+5 = N, T+6 = Z. The code is **DTHHNZ**.

**Concept / shortcut:** Learn the letter positions using EJOTY = 5, 10, 15, 20, 25. With these, every shift takes a second.
</details>

### Q15. In a certain code language, 'loan rate is high' is written as 'ka mi to ru', 'high rate low risk' is written as 'pe mi ru zo', and 'risk is low today' is written as 'zo to pe ga'. Which of the following is the code for 'is today'?
(a) ka ga (b) to pe (c) to ga (d) ga zo (e) mi to

<details><summary>Solution</summary>

**Answer: (c)**

- Sentences 1 and 3 share only the word "is" and only the code "to", so is = to.
- Sentences 2 and 3 share "low" and "risk", which match the codes {pe, zo}.
- In sentence 3, the only code left for "today" is "ga".

So 'is today' = **to ga**.

**Concept / shortcut:** Compare sentences in pairs. A word they share takes the code they share. Work first on the word that appears in exactly two sentences.
</details>

---

## Directions (Q16–Q20): Floor puzzle

Seven persons — A, B, C, D, E, F and G — live on seven different floors of a building. The lowest floor is numbered 1 and the topmost is numbered 7. Each person likes a different fruit: Apple, Banana, Cherry, Grapes, Mango, Orange and Papaya.

- E lives on an even-numbered floor and likes Papaya.
- Only two persons live between A and E.
- D lives immediately above E.
- The one who likes Grapes lives on an odd-numbered floor above D's floor.
- A likes Grapes.
- Only one person lives between the one who likes Grapes and C.
- C lives on a floor above F, who likes Apple.
- G lives immediately above the one who likes Cherry.
- B likes Banana and lives on an odd-numbered floor.
- The one who likes Mango lives on a floor above the one who likes Orange.

### Q16. Who lives on floor 4?
(a) G (b) D (c) F (d) B (e) A

<details><summary>Solution</summary>

**Answer: (a)**

1. E is on an even floor (2, 4 or 6) and D = E + 1. A = E ± 3, and A (Grapes) is on an odd floor above D.
   - E = 2 gives D = 3 and A = 5. ✔
   - E = 4 gives D = 5 and A = 7 (A = 1 is not above D).
   - E = 6 gives D = 7, which leaves no odd floor above D for A. ✘
2. C = A ± 2. If A = 7, C would have to be 5 (taken by D) or 9. ✘ So E = 2, D = 3, A = 5 and C = 7.
3. Floors 1, 4 and 6 remain for B, F and G. B is on an odd floor, so B = 1.
4. G is immediately above the Cherry lover. If G = 6, the Cherry lover would be A (floor 5), but A likes Grapes. ✘ So G = 4, F = 6, and D (floor 3) likes Cherry.
5. Mango and Orange are left for C and G. Mango is above Orange, so C (7) likes Mango and G (4) likes Orange.

| Floor | Person | Fruit |
|---|---|---|
| 7 | C | Mango |
| 6 | F | Apple |
| 5 | A | Grapes |
| 4 | G | Orange |
| 3 | D | Cherry |
| 2 | E | Papaya |
| 1 | B | Banana |

Floor 4 belongs to **G**.

**Concept / shortcut:** Turn "only n persons between" into "± (n + 1) floors". Case-split on the variable with the fewest possible values (here, E's floor).
</details>

### Q17. Which fruit does C like?
(a) Orange (b) Apple (c) Mango (d) Cherry (e) Banana

<details><summary>Solution</summary>

**Answer: (c)**

From the table, C on floor 7 likes **Mango**.

**Concept / shortcut:** Clues like "Mango is above Orange" are usually the last ones you use. They fix the final pair of values.
</details>

### Q18. How many persons live between F and the one who likes Cherry?
(a) One (b) Three (c) None (d) Two (e) Four

<details><summary>Solution</summary>

**Answer: (d)**

F is on floor 6 and the Cherry lover (D) is on floor 3. The people between them are on floors 4 and 5, so there are **two**.

**Concept / shortcut:** Persons between = difference in floors − 1.
</details>

### Q19. Four of the following five are alike in a certain way based on the given arrangement. Which one does not belong to the group?
(a) C–Apple (b) A–Orange (c) G–Cherry (d) E–Banana (e) D–Grapes

<details><summary>Solution</summary>

**Answer: (e)**

The pattern is: person – fruit of the person immediately below. C(7)–Apple(F, 6), A(5)–Orange(G, 4), G(4)–Cherry(D, 3) and E(2)–Banana(B, 1) all fit. The person below D is E, who likes Papaya, not Grapes.

**Concept / shortcut:** For odd-one-out questions, find the rule from two options first, then test the rest.
</details>

### Q20. Which of the following statements is true?
- (a) B likes Orange.
- (b) D lives on floor 4.
- (c) A lives immediately below F.
- (d) The one who likes Mango lives on floor 6.
- (e) G likes Apple.

<details><summary>Solution</summary>

**Answer: (c)**

A is on floor 5 and F is on floor 6, so (c) is true. The others are false: B likes Banana, D is on floor 3, the Mango lover is on floor 7, and G likes Orange.

**Concept / shortcut:** Check each statement against the table. In this type of question, exactly one option matches it.
</details>

---

## Standalone questions (Q21–Q25)

### Q21. In a row of 40 students, Anil is 14th from the left end and Bina is 19th from the right end. How many students sit between Anil and Bina?
(a) 6 (b) 8 (c) 7 (d) 9 (e) 5

<details><summary>Solution</summary>

**Answer: (c)**

Bina's position from the left = 40 − 19 + 1 = 22. Anil is 14th, so the students between them = 22 − 14 − 1 = **7**.

**Concept / shortcut:** Position from the other end = Total − position + 1. Then subtract and remove 1.
</details>

### Q22. Study the following arrangement:

```
B 4 % R 7 @ K E 2 # 9 M & T 5 * U 3 $ H 8 W
```

How many symbols in the arrangement are immediately preceded by a number and immediately followed by a letter?
(a) Four (b) Two (c) Three (d) Five (e) None

<details><summary>Solution</summary>

**Answer: (a)**

Check every symbol:
- `4 % R` ✔
- `7 @ K` ✔
- `2 # 9` ✘ (followed by a number)
- `M & T` ✘ (preceded by a letter)
- `5 * U` ✔
- `3 $ H` ✔

That gives **4**.

**Concept / shortcut:** Scan only the symbols (there are few of them) and look at each one's two neighbours. Do not scan every element.
</details>

### Q23. Which letter is 7th to the right of the 15th letter from the left end of the English alphabet?
(a) U (b) V (c) W (d) T (e) X

<details><summary>Solution</summary>

**Answer: (b)**

15 + 7 = 22, and the 22nd letter is **V**.

**Concept / shortcut:** "To the right" means add and "to the left" means subtract. For counting from the right end, use 27 − position.
</details>

### Q24. A word and number arrangement machine rearranges an input line step by step, following a particular rule. Here is an illustration:

```
Input:    ant 83 65 81 elk dog 18 van
Step I:   ant 65 81 elk dog 18 van 83
Step II:  ant dog 65 elk 18 van 81 83
Step III: ant dog elk 18 van 65 81 83
Step IV:  ant dog elk van 18 65 81 83
```

Step IV is the last step. Using the same rule, which of the following will be Step III for the input below?

```
Input: mat 26 jar bus 84 64 pen sky 29 80
```

- (a) bus jar mat 26 64 pen sky 29 80 84
- (b) bus jar mat 26 pen sky 29 64 80 84
- (c) bus jar mat pen 26 sky 29 64 80 84
- (d) bus jar mat 26 pen 29 sky 64 80 84
- (e) bus jar pen mat 26 sky 29 64 80 84

<details><summary>Solution</summary>

**Answer: (b)**

**Rule:** In each step, the word that comes earliest in alphabetical order moves to the left side, just after the words already arranged there. At the same time, the largest remaining number moves to the right side, just before the numbers already arranged there. All other elements keep their order.

- Step I: bus mat 26 jar 64 pen sky 29 80 84
- Step II: bus jar mat 26 64 pen sky 29 80 84
- Step III: bus jar mat 26 pen sky 29 64 80 84
- Step IV: bus jar mat pen 26 sky 29 64 80 84
- Step V: bus jar mat pen sky 26 29 64 80 84

**Concept / shortcut:** Compare the Input with Step I. Note which word and which number moved, and to which end. You will usually see one word and one number move per step.
</details>

### Q25. Early one morning, Meena and Kiran stand facing each other. Meena's shadow falls exactly to her right. Which direction is Kiran facing?
(a) South (b) East (c) West (d) North (e) Cannot be determined

<details><summary>Solution</summary>

**Answer: (d)**

In the morning the sun is in the east, so shadows fall to the west. Meena's right is west, which means she faces south. Kiran faces her, so Kiran faces **north**.

**Concept / shortcut:** Morning shadows point west and evening shadows point east. At noon there is effectively no shadow.
</details>

---

## Answer key

| Q | Ans | Q | Ans | Q | Ans | Q | Ans | Q | Ans |
|---|---|---|---|---|---|---|---|---|---|
| 1 | d | 6 | b | 11 | b | 16 | a | 21 | c |
| 2 | e | 7 | d | 12 | e | 17 | c | 22 | a |
| 3 | a | 8 | e | 13 | a | 18 | d | 23 | b |
| 4 | c | 9 | e | 14 | d | 19 | e | 24 | b |
| 5 | b | 10 | a | 15 | c | 20 | c | 25 | d |

[← Back to README](README.md) · Next: [Set 02 →](set-02.md)
