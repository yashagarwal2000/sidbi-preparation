# Mixed mini-mock | From past patterns to new questions

[All new sets](../past-and-forecast.md) · [Full-length mocks](README.md)

**Original forecast, not a previous SIDBI paper.** This is a short diagnostic, not a full-length mock. Write your choices before opening [Solutions](#solutions). Allow 8 minutes for Q1–8, 12 for Q9–18 and 10 each for Q19–20 outlines. Count correct, wrong and skipped separately. These practice timings and counts are not the exam pattern.

## Evidence behind this selection

- [2023 Grade A publisher reconstruction](https://www.bankersadda.com/wp-content/uploads/multisite/2024/11/09163520/SIDBI-Grade-A-Previous-Year-Paper-2023.pdf): try Q46–49 for inequalities, Q71 for work rates, Q96–100 for data interpretation and Q1–10 for comprehension. This is not an authenticated Systems/IT paper.
- [September 2025 Grade A/B candidate feedback](https://www.bankersadda.com/ga-questions-asked-in-sidbi-grade-a-b-exam-2025/) mentions MSME classification and deposit insurance. [January 2025 Phase II report](https://www.bankersadda.com/sidbi-grade-a-b-phase-2-exam-analysis-2025/) describes a municipal letter concerning accessibility.
- [IBPS SO IT 2024](https://www.bankersadda.com/ibps-so-mains-exam-analysis-2024-14-december/) and [2025](https://www.bankersadda.com/ibps-so-mains-exam-analysis-2025/) report SQL, normalization and programming. For actual comparable past questions on scheduling and routing see [GATE CS2 2025 Q26 and Q17](https://gate2025.iitr.ac.in/doc/2025/2025_QP/CS2.pdf).
- [SIDBI notification pp. 28, 33–34](https://www.sidbi.in/head/uploads/career_document/SIDBI_DETAILED_WEB_ADVT_ENGLISH_211126_21_11_2026.pdf#page=33) and [information handout pp. 2–3, 2026, mirrored copy](https://www.bankersadda.com/wp-content/uploads/multisite/2026/12/19184752/SIDBI_AM_Gr_A_Manager_Gr_B_2026_IH_EN.pdf#page=2) describe the actual format. IT objective questions have **1 or 2 marks**, not a fixed 1.5. Wrong answers lose a quarter of the assigned marks. Do not extrapolate this mini-mock to a cut-off.

## Phase I | Two per section

### Q1. Reasoning

Given P ≥ Q, Q > R and R = S, which conclusion must follow?

(a) P = Q (b) S > P (c) P > S (d) P < R (e) Q = S

### Q2. Reasoning

Four files K, L, M and N are processed once each. K precedes L. M comes immediately after L. N is not first or last. Which is the order?

(a) K N L M (b) K L N M (c) N K L M (d) K L M N (e) L M N K

### Q3. English

Choose the verb: “Each of the applications ___ a reference number.”

(a) have (b) were (c) are having (d) has (e) do have

### Q4. English

“The bank shortened the application form. More businesses completed it, but the proportion receiving approval stayed unchanged.” Which conclusion is supported?

(a) Approval standards were relaxed (b) Completions rose without a rise in the approval percentage (c) Fewer applications were approved (d) All applicants were approved (e) The shorter form caused defaults

### Q5. Quantitative aptitude

One team clears a batch in 12 hours and another clears the same batch in 6 hours. Working together at constant rates without overlap, how long will they take?

(a) 3 hours (b) 5 hours (c) 6 hours (d) 9 hours (e) 4 hours

### Q6. Quantitative aptitude

Branch A approved 90 of 120 applications. Branch B approved 120 of 180. What was the combined approval percentage?

(a) 65% (b) 70% (c) 72% (d) 75% (e) 80%

### Q7. General awareness

Under the MSME limits effective April 2025, a firm reports qualifying investment of ₹26 crore and turnover of ₹90 crore. What is the smallest category that covers both?

(a) Micro (b) Small (c) Outside MSME (d) Medium (e) Micro or small at the firm's choice

### Q8. General awareness

An individual has ₹4.8 lakh principal and ₹35,000 accrued interest in one insured bank in one capacity. What is the maximum DICGC cover?

(a) ₹5 lakh (b) ₹4.8 lakh (c) ₹5.15 lakh (d) ₹35,000 (e) ₹4.45 lakh

## Phase II | Professional knowledge

### Q9. SQL

A table has three rows for one branch. The fee column contains 0, NULL and 30. What are `COUNT(fee)` and `AVG(fee)`?

(a) 3 and 10 (b) 1 and 30 (c) 2 and 15 (d) 3 and 15 (e) 2 and 30

### Q10. Database design

In Loan(loan_id, branch_id, branch_city), loan_id is the only candidate key. Each loan determines its branch; a branch determines its city. Many loans can share a branch. Assuming atomic values and no other independent dependencies, which normal form first fails?

(a) 1NF (b) 2NF (c) Only BCNF (d) Only 4NF (e) 3NF

### Q11. Operating systems

Two CPU-only tasks are ready at time 0. Their bursts are 9 and 3 ms. Under non-preemptive shortest-job-first, what is their average waiting time?

(a) 0 ms (b) 1.5 ms (c) 3 ms (d) 4.5 ms (e) 6 ms

### Q12. Networking

A router learns the topology of its area using OSPF. Which algorithm calculates routes from that router?

(a) Kruskal (b) Prim (c) Merge sort (d) Dijkstra (e) Round Robin

### Q13. Algorithms

On a sorted array of 1,023 distinct values, a binary search compares the target to the middle value once per step, using a three-way comparison. What is the maximum number of steps for a successful search?

(a) 10 (b) 9 (c) 11 (d) 512 (e) 1,023

### Q14. Programming

In Python, `a = [2, 4]` and `b = a`. After `b.append(6)`, what is `len(a)`?

(a) 0 (b) 1 (c) 3 (d) 2 (e) An exception occurs

### Q15. Software testing

Valid loan terms range from 6 through 60 months inclusive, in whole months. Which test set checks just below, at and just above both boundaries?

(a) 6,60 (b) 1,10,20,30 (c) 5,61 (d) 6,7,59,60 (e) 5,6,7,59,60,61

### Q16. Architecture

A byte-addressable cache uses 64-byte blocks. How many low-order address bits locate a byte inside a block?

(a) 4 (b) 6 (c) 8 (d) 32 (e) 64

### Q17. IT governance

A loan application allows its creator to approve the same application. Which change directly enforces maker-checker control?

(a) Require longer descriptions (b) Encrypt backups (c) Increase retention (d) Enforce approval by another authorised identity on the server (e) Add a second confirmation button for the creator

### Q18. Analytics

A model flags 50 applications for review. Reviewers confirm that 20 of these were fraudulent. Which metric is 40%?

(a) Precision (b) Recall (c) Overall accuracy (d) Specificity (e) False-negative rate

## Phase II | Written practice

### Q19. IT descriptive

A borrower submits a repayment and the app times out. The borrower tries again. Explain how the bank can avoid duplicate posting while giving the borrower an accurate status. Include one test.

### Q20. English correspondence

Write a 100–130 word email to a branch manager proposing an accessible alternative while the branch lift is being repaired. State the problem, the proposed action and how customers will be notified.

## Solutions

**Key:** 1 c · 2 a · 3 d · 4 b · 5 e · 6 b · 7 d · 8 a · 9 c · 10 e · 11 b · 12 d · 13 a · 14 c · 15 e · 16 b · 17 d · 18 a

| Q | Answer | Reason |
|---|---|---|
| 1 | c | P is at least Q, which strictly exceeds R and hence S. Equality of P and Q is possible, not compulsory. |
| 2 | a | Treat LM as one block. K must be before it; N must sit inside the sequence without splitting LM. |
| 3 | d | The subject is singular “each”, not “applications”. |
| 4 | b | The text reports a change in the count, not the approval rate or its cause. |
| 5 | e | Add rates: 1/12 + 1/6 = 1/4 of a batch per hour. |
| 6 | b | Use totals: 210 ÷ 300 = 70%. Branch sample sizes differ. |
| 7 | d | ₹26 crore exceeds the small investment ceiling of ₹25 crore. Both amounts fit medium under [Udyam](https://udyamregistration.gov.in/). |
| 8 | a | ₹5.15 lakh including interest exceeds the [DICGC](https://www.dicgc.org.in/FAQs) cap by ₹15,000. |
| 9 | c | NULL drops out, but zero counts: (0 + 30) ÷ 2 = 15. |
| 10 | e | The key is a single column, so no partial dependency exists. The non-key branch determines a non-prime city, violating 3NF. |
| 11 | b | The short task waits zero and the long task waits three. Divide by two. |
| 12 | d | OSPF computes shortest paths from a source. Prim and Kruskal minimize the total cost of a spanning tree. |
| 13 | a | A perfectly balanced search over 2¹⁰ − 1 items has ten levels, including the first comparison. |
| 14 | c | Assignment shares the list; appending through either name changes the same object. |
| 15 | e | Test each limit and both of its immediate neighbours, including invalid inputs. |
| 16 | b | 2⁶ = 64. Offset bits select a byte, not a cache line. |
| 17 | d | The second decision has to come from someone other than the creator. A second click is not independent approval. |
| 18 | a | Precision = confirmed positives ÷ predicted positives = 20/50. Recall needs the total true fraud count. |

### Model outline for Q19

1. A timeout says the response did not arrive, not that the payment failed. Show **pending** until the bank knows the outcome.
2. Assign one reference to the intended repayment. A retry carries the same reference; a genuinely new payment gets a new one.
3. Enforce uniqueness for that account and reference in the database. Record the ledger change and its result atomically. Reject a different amount presented with the same reference.
4. A duplicate request returns the existing result or a pending status. If a payment partner is involved, reconcile its reference before resubmitting.
5. Test by losing the response after commit, then sending two retries at once. Expect one ledger posting, one receipt reference and the same final status on both retries.

### Model email for Q20

**To:** Branch Manager  
**Subject:** Temporary ground-floor service during lift repairs

Dear Branch Manager,

The lift is out of service, and customers who cannot use the stairs are unable to reach the first-floor loan desk. I recommend moving one loan officer to the ground-floor meeting room during normal service hours until repairs are complete.

The room offers step-free access and privacy for discussing financial documents. Reception staff could direct customers there and offer appointments by telephone. Please arrange a notice at the entrance and an update on the branch website. Staff should also contact customers with existing appointments before they travel.

Please confirm the temporary staffing arrangement by tomorrow so that we can notify customers promptly.

Yours sincerely,  
Customer Service Officer
