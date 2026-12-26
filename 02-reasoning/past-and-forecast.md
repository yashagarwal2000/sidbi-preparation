# Past and forecast · Reasoning (12 questions)

[← Chapter README](README.md) · [Mistake log](../mistake-log.md)

**Target: SIDBI Grade A (Systems/IT), Phase I.** Try the set in 12 minutes. Attempt each question **before** opening its solution.

The [2022–23 Grade A recruitment](https://www.ixambee.com/blog/sidbi-grade-a-exam-analysis-and-expected-cut-off) was for the **General stream**. Use its reasoning tasks for practice, not its paper pattern.

## What was reported?

- **Past tasks · Grade A, 2023.** The [BankersAdda paper, pp. 7–18](https://www.bankersadda.com/wp-content/uploads/multisite/2024/11/09163520/SIDBI-Grade-A-Previous-Year-Paper-2023.pdf#page=7) is a third-party reconstruction, not an official Systems/IT paper. Its Q31–34 linked people, flats and pets. The publisher places Q in flat B on floor 2 and identifies T as the cat owner (solutions, p. 34). In Q48, tracing two chains establishes both strict comparisons (p. 38).
- **Reported topics only.** The [16 April 2022 Grade A review](https://www.bankersadda.com/sidbi-grade-a-exam-analysis-16th-april-2022/) lists circular seating, syllogism and letter–number series. The [28 January 2023 Grade A review](https://www.bankersadda.com/sidbi-grade-a-exam-analysis-2023/) lists mixed-facing seating, data sufficiency and logical reasoning. The [22 December 2024 Grade A/B Phase I review](https://www.bankersadda.com/sidbi-exam-analysis-2024/) mentions seating, puzzles, logic and series without giving the questions.

**Q1–Q6** are fresh examples of the 2023 tasks. **Q7–Q12** forecast variations on the reported topics. All 12 are original, not past questions or guaranteed repeats.

---

## Past pattern · Floors and flats (Q1–Q2)

*2023 paper, Q31–34: locate a resident and match a pet using a common grid.*

A building has three floors numbered 1 (bottom) to 3 (top). Each has a west flat and an east flat. One person lives in each flat. “Directly above” means one floor higher on the same side.

- Asha lives in an east flat directly above Dev.
- Bala lives higher than Asha. Esha lives in the west flat on Bala's floor.
- Chen lives directly above Farah.
- The fish owner lives directly below Esha.

### Q1. Where does Dev live?
(a) Floor 2, west  (b) Floor 1, west  (c) Floor 1, east  (d) Floor 3, east  (e) Floor 2, east

<details><summary>Solution</summary>

**Answer: (c)**

Asha needs a floor below for Dev and a floor above for Bala. She must be on floor 2, east. Dev is therefore on floor 1, east.

**Concept:** A person with someone strictly above and below cannot occupy an end floor.
</details>

### Q2. Who owns the fish?
(a) Chen  (b) Bala  (c) Farah  (d) Dev  (e) Asha

<details><summary>Solution</summary>

**Answer: (a)**

| Floor | West | East |
|---|---|---|
| 3 | Esha | Bala |
| 2 | Chen | Asha |
| 1 | Farah | Dev |

The two vacant west flats must take Chen above Farah. The flat directly below Esha is Chen's.

**Concept:** Keep attributes such as pets attached to their cells until you know the occupants.
</details>

## Past pattern · Input–output and comparisons (Q3–Q4)

*2023 paper, Q35–38 and Q46–49: inspect an intermediate machine step and test conclusions from linked inequalities.*

### Q3. Which element is fourth from the left after step II?

Input: `41 mint 18 rose 27 fern`. Each step takes the smallest unplaced number to the leftmost free position and the alphabetically first unplaced word to the rightmost free position. The other unplaced elements keep their order. Placed elements stay fixed.

(a) rose  (b) 41  (c) fern  (d) mint  (e) 27

<details><summary>Solution</summary>

**Answer: (a)**

Step I: `18 41 mint rose 27 fern`. Step II: `18 27 41 rose mint fern`. The fourth element is **rose**.

**Concept:** Lock both ends after each step. Do not sort the middle until the rule moves an element.
</details>

### Q4. Given A ≥ B = C > D and E ≤ D < F, which conclusions follow?

I. A > E.  
II. F > C.

(a) Only II  (b) Both  (c) Neither  (d) Only I  (e) Exactly one must hold, but which one is unknown

<details><summary>Solution</summary>

**Answer: (d)**

A ≥ C > D ≥ E, so A > E. Both F and C exceed D, but either can be larger. For D = 1 and C = 3, F could be 2 or 4.

**Concept:** One strict sign makes a consistent chain strict. A change in direction breaks the comparison.
</details>

## Past pattern · Distance and coded signs (Q5–Q6)

*2023 paper, Q52 and Q54 asked for separation and direction; Q65 replaced comparison signs with symbols.*

### Q5. From a kiosk, Mira walks 12 m north, 15 m east and 4 m south. What is her shortest distance from the kiosk?
(a) 19 m  (b) 17 m  (c) 23 m  (d) 31 m  (e) 13 m

<details><summary>Solution</summary>

**Answer: (b)**

Net movement is 8 m north and 15 m east. The straight line is √(8² + 15²) = √289 = **17 m**. The 31 m figure is the route length.

**Concept:** Cancel opposite moves before applying Pythagoras.
</details>

### Q6. If @ means “at most”, # means “equal to” and % means “greater than”, what must follow from P @ Q # R % S?
(a) P > S  (b) P = R  (c) S ≥ Q  (d) P < S  (e) Q > S

<details><summary>Solution</summary>

**Answer: (e)**

Decode the chain: P ≤ Q = R > S. Since Q equals R, **Q > S**. P could be above, below or equal to S.

**Concept:** “At most” includes equality. Substitute equal quantities before comparing.
</details>

---

## Forecast · Circular seating and data sufficiency (Q7–Q9)

*Seating appeared in all three reviews. Practise changing viewpoints and deciding when clues are sufficient, as in the 2023 paper, Q41–45 and Q66–68.*

For **Q7–Q8**, J, K, L, M, N and P sit at equal intervals around a circle. J, L and N face the centre; the others face outwards.

- M sits opposite J. P is a neighbour of J.
- K sits two places clockwise from P. L sits immediately clockwise from K.
- N sits immediately clockwise from M.

### Q7. Who sits second to K's right?
(a) P  (b) N  (c) J  (d) M  (e) L

<details><summary>Solution</summary>

**Answer: (d)**

Fix J at the top. If P were immediately clockwise from J, K would occupy M's seat opposite J. So P sits anticlockwise from J. Clockwise order: **J, K, L, M, N, P**. K faces out, so right is clockwise: L, then M.

**Concept:** Fix one seat to remove rotations. Use the named person's facing direction for left and right.
</details>

### Q8. Who sits opposite the person immediately to J's left?
(a) M  (b) N  (c) L  (d) K  (e) P

<details><summary>Solution</summary>

**Answer: (b)**

Clockwise from J the order is J, K, L, M, N, P. J faces inwards, so J's left neighbour is K. Three places from K is **N**.

**Concept:** In a six-seat circle, opposite means three moves, independent of facing direction.
</details>

### Q9. Five files A–E occupy different shelves numbered 1 to 5 from the bottom. Which shelf holds C?

I. C is two shelves above A.  
II. E is two shelves above C.

(a) I alone suffices  (b) II alone suffices  (c) Either alone suffices  (d) Not even both suffice  (e) Both together are needed and sufficient

<details><summary>Solution</summary>

**Answer: (e)**

I allows C on 3, 4 or 5. II allows C on 1, 2 or 3. Only shelf **3** appears in both lists.

**Concept:** Test each statement separately before combining the possible answers.
</details>

## Forecast · Logic and series (Q10–Q12)

*The 2022 review names syllogism and alphanumeric series. The 2024 review again mentions logic and series; these examples test what follows, not what merely sounds plausible.*

### Q10. All urgent files are tagged. No tagged file is archived. Some loan files are urgent. What must be true?
(a) All loan files are urgent  (b) Some archived files are tagged  (c) Some loan files are not archived  (d) No loan file is archived  (e) All tagged files are urgent

<details><summary>Solution</summary>

**Answer: (c)**

The urgent loan files are tagged and therefore cannot be archived. We know nothing about the remaining loan files, so “no loan file” goes too far.

**Concept:** Track the group known to exist. “Some” does not justify “all”.
</details>

### Q11. A branch credits a reminder message for a fall in missed appointments from 18% to 9%. Which finding most weakens that explanation?

- (a) A similar branch without reminders saw the same fall after both branches extended opening hours.
- (b) Most customers read the reminder within an hour.
- (c) Appointment lengths did not change.
- (d) The reminder included the appointment time.
- (e) Messages cost less than phone calls.

<details><summary>Solution</summary>

**Answer: (a)**

The comparison branch improved without reminders. Longer opening hours provide another explanation for the fall at both branches. Cost does not explain attendance.

**Concept:** To weaken a causal claim, look for the same outcome without the proposed cause.
</details>

### Q12. What comes next? B3, E6, I12, N24, ?
(a) S48  (b) T36  (c) U48  (d) T48  (e) S36

<details><summary>Solution</summary>

**Answer: (d)**

Letter positions 2, 5, 9, 14 rise by 3, 4, 5. Add 6 to reach 20 = T. The numbers double: 24 × 2 = 48.

**Concept:** Separate the letter rule from the number rule, then recombine.
</details>

## Answer key

| Q | Ans | Q | Ans | Q | Ans |
|---|---|---|---|---|---|
| 1 | c | 5 | b | 9 | e |
| 2 | a | 6 | e | 10 | c |
| 3 | a | 7 | d | 11 | a |
| 4 | d | 8 | b | 12 | d |
