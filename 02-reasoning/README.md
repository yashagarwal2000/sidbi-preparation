# 02 · Reasoning (SIDBI Grade A Phase I)

[← SIDBI home](../README.md) · [Plan & tracker](../00-plan-and-tracker.md) · [Mistake log](../mistake-log.md)

**Section facts:** 15 questions in 15 minutes, with ¼ negative marking. The section is qualifying only, so aim for safe accuracy rather than topping it.
**Target:** attempt 11–12 questions with at least 90% accuracy (about 10 or more correct). Never chase all 15.

## Practice sets

| Set | Puzzle groups | Level |
|---|---|---|
| [Set 01](set-01.md) | Linear row (facing north) · Floor + fruit | Exam level |
| [Set 02](set-02.md) | Circle (facing centre) · Box stack + colour | Exam level |
| [Set 03](set-03.md) | Month scheduling + language · Two parallel rows | Exam level |
| [Set 04](set-04.md) | Circle (mixed facing) · Floor-and-flat grid | Slightly harder |

How to use the sets: do Q1–Q15 in **15 minutes** as a sectional test, then Q16–Q25 untimed. Alternatively, do the full set in 25 minutes. Log every wrong answer and every guess in the [mistake log](../mistake-log.md).
Suggested pace for 28 days: one set per week (days 3, 10, 17 and 24). Re-attempt your wrong questions 3 days after each set.

---

## 15-minute section strategy

**Attempt order (fastest first):**
1. **Inequality** (≈ 30 s each)
2. **Syllogism** (≈ 45 s each)
3. **Coding-decoding, direction, blood relation, ranking** (≈ 45–60 s each)
4. **Alphanumeric series / input-output** (≈ 60 s each)
5. **One puzzle group of 5 questions** (5–6 min for 5 marks) — do it last, using the time left

**Skip rules:**
- If a standalone question is not cracked within **75 s**, mark it and move on.
- Puzzle: if the setup still has **more than 2 open cases after 2 minutes**, abandon it and use the time for skipped standalones.
- With 2 or more puzzle groups, pick the one with the most "fixed" clues (for example "P is fourth from left" or "Black is at the top").
- Never re-read a question more than twice. A third reading means skip.

**Guessing maths (¼ negative, 5 options):**
- A blind guess has expected value 1/5 − (4/5)(1/4) = **0**, so don't bother.
- If you eliminate 1 option, the expected value becomes +1/16. If you eliminate 2, it is +1/6. **Guess only after eliminating at least 2 options.**

**Time checkpoints:** about 8 questions done by 7:00. Start the puzzle by 9:00 at the latest. Use 14:00–15:00 only to fill answers you are confident in.

---

## Topic notes and shortcuts

### 1. Seating arrangement — linear

- **Facing north:** left and right are the same as your sketch. **Facing south:** they are flipped, so the person's left is the right side of your sketch.
- "Only n persons between X and Y" means positions differ by n + 1.
- Start with absolute clues ("third from left", "at an end"). Then build blocks such as "X _ Y" and slide them.
- **Two parallel rows:** person i faces person i. Write the left/right rule for each row next to the sketch.
- ⏱ 5 questions in ≈ 5 min. If you have 3 or more open cases after 2 minutes, skip.

### 2. Seating arrangement — circular

- **Facing the centre:** left = clockwise and right = anticlockwise. **Facing outside:** the opposite.
- In 8 seats, the opposite seat is ±4, and kth to the right = (8 − k)th to the left.
- Fix the first-named person at the "top" (seat 0) to remove rotations.
- **Mixed facing:** a clue such as "Q sits second to the right of R", where both seats are already known, tells you R's facing direction.
- ⏱ ≈ 5–6 min per group. Mixed facing is the most time-hungry type, so attempt it last.

### 3. Puzzles — floor, box, scheduling

- **Floor and box:** 1 = bottom unless the question says otherwise. "Immediately above" = +1. "Only n between" = ±(n + 1).
- **Floor-and-flat grids:** "immediately above" fixes the same side and +1 floor. Diagonal is not "above".
- **Scheduling:** convert the given months or days into slot numbers 1..n first. 30-day months are Apr, Jun, Sep and Nov; Feb has 28 or 29 days; the rest have 31. "Immediately after" means the next slot in the given list.
- Case-split on the variable with the fewest possible values. Draw each case as one row of a table, not as separate sketches.
- ⏱ Aim for setup ≤ 3 min. After that, each question takes ≈ 20 s.

### 4. Syllogism (including "only a few" and possibility)

| Statements | Valid conclusion |
|---|---|
| All A are B + All B are C | All A are C |
| All A are B + No B is C | No A is C |
| Some A are B + All B are C | Some A are C |
| Some A are B + No B is C | Some A are not C |
| All A are B + Some B are C | No definite conclusion |
| No A is B + Some B are C | Some C are not A |

- **"Only a few A are B"** = Some A are B **and** Some A are not B. This means "All A are B" is impossible. There is no restriction on B.
- **Possibility:** true if at least one valid diagram exists. False only if a statement or a derived definite conclusion forbids it.
- **Either–or:** both conclusions fail individually **and** they form a complementary pair on the same two terms (Some/No or All/Some-not).
- Draw minimal Venn diagrams, drawing only what the statements force. Test definite conclusions on the "worst-case" diagram.
- ⏱ ≈ 45 s each.

### 5. Inequality (direct and coded)

- The path between two letters must have all signs pointing the same way. If any sign reverses, there is no relation.
- The result is strict (> or <) if at least one sign on the path is strict. "≥" alone never proves ">".
- **Either–or:** the derived relation is ≥ (or ≤) and the conclusions are ">" and "=" on the same pair.
- **Coded:** decode the whole statement into real signs **once**, then solve.
  - Worded codes: "not greater" = ≤, "not smaller" = ≥, "neither smaller nor equal" = >, "neither greater nor equal" = <, "neither greater nor smaller" = =.
- ⏱ ≈ 30 s each. These are the most reliable marks in the section.

### 6. Blood relations

- Notation: square = male, circle = female, unknown gender = plain letter. Use horizontal lines for siblings, double lines for couples and vertical lines for generations.
- **Gender trap:** if the gender of the person asked about is not given, look for "Cannot be determined".
- "Only son/daughter of my parent", when it matches the speaker's gender, is the speaker.
- In coded relations, decode left to right and draw as you go.
- ⏱ ≈ 45 s each.

### 7. Direction sense

- Use coordinates: north = +y, east = +x. Facing south, a right turn means facing west, and a left turn means facing east.
- Pythagorean triples to remember: 3-4-5, 6-8-10, 5-12-13, 8-15-17, 9-12-15.
- **Shadows:** in the morning they fall west, in the evening east, and at noon there is effectively none.
- **Turns:** add as signed angles (clockwise = +) and take the result mod 360.
- ⏱ ≈ 45 s each.

### 8. Coding-decoding (including new-pattern word coding)

- **Letter positions:** EJOTY = 5, 10, 15, 20, 25. Opposite pairs sum to 27 (AZ, BY, …, MN).
- Patterns to test in order: fixed shift → increasing shift (+1, +2, …) → alternating (+1/−1) → reverse, then shift → opposite letters.
- **Sentence coding:** a word common to two sentences takes the code common to both. Start with the word present in the most sentences.
- **New-pattern word coding:** split each code into parts (first-letter link, length or vowel count, last-letter link). Also check whether the word order is reversed.
- ⏱ ≈ 45–60 s each.

### 9. Order and ranking

- Total = rank from left + rank from right − 1. Persons between = |p₁ − p₂| − 1.
- **Interchange:** the new rank belongs to the other person's old seat. Combine that seat's two ranks.
- For heights and weights, build a single ">" chain as you read the clues.
- ⏱ ≈ 30–45 s each.

### 10. Alphanumeric series

- "kth to the left of the mth from the right" = (m + k)th from the right. Position from left = n − (position from right) + 1.
- When asked to count a pattern such as "symbol preceded by a number and followed by a letter", scan only the rarest element type.
- When elements are removed or reversed, first check whether the target position is even affected.
- For letter-pair questions, compare the gap in the word with the gap in the alphabet, both directions. Repeated letters form separate pairs.
- ⏱ ≈ 45–60 s each.

### 11. Input-output (machine)

- Compare the Input with Step I. Note **which** word or number moved, **where** it went (left end, right end, or after the arranged block), and **why** (alphabetical, reverse alphabetical, length, last letter, ascending or descending number).
- Elements that are not yet arranged keep their relative order. Use this to cross-check each step.
- The number of steps is usually equal to the number of words or numbers. A step can sometimes look unchanged, so watch for that.
- ⏱ Rule detection ≈ 60 s, then ≈ 20 s per question. In a 15-minute section, attempt it only if it is short.

---

[Set 01 →](set-01.md) · [Set 02 →](set-02.md) · [Set 03 →](set-03.md) · [Set 04 →](set-04.md)
