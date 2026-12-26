# Defensive security and emerging technology — past patterns and forecasts

← [Chapter 09 notes](README.md) · **15 MCQs · 18 minutes.** Try each question before opening its solution.

**Which exam?** The [SIDBI 2026–27 notice, p. 33](https://www.sidbi.in/head/uploads/career_document/SIDBI_DETAILED_WEB_ADVT_ENGLISH_211126_21_11_2026.pdf#page=33) gives Assistant Manager (Grade A) and Manager (Grade B) a common Systems/IT Paper III syllabus, but notes that difficulty may vary. This is Grade A practice. The [January 2025 SIDBI A/B report](https://www.bankersadda.com/sidbi-grade-a-b-phase-2-exam-analysis-2025/) lists finance and MSME examples, not identifiable Systems/IT questions. No technical past question for either grade could be verified here.

**What is historical?** Q7–10 follow summaries of numbered GATE Data Science and AI (DA) questions. Q1–2 and Q12–13 follow reported IBPS IT Officer topics, not recovered question texts. **All 15 MCQs are original.** Q3–6, Q11 and Q14–15 are forecasts based on the notice, not claims about what will appear.

---

## Defensive security — reported topics

**Past evidence:** The [December 2024 IBPS SO IT Officer report](https://www.bankersadda.com/ibps-so-mains-exam-analysis-2024-14-december/) specifically mentions next-generation firewalls. The [2025 IT Officer report](https://www.bankersadda.com/ibps-so-mains-exam-analysis-2025/) again lists firewalls and network security. These reports do not give the exact questions or answers.

### Q1. Which feature distinguishes these two applications?

Two recognised applications use the same network port. A branch wants a firewall policy that treats them differently even though the port is identical. Which feature directly supports this?

(a) Address translation (b) Application identification (c) Port-only filtering (d) Link aggregation (e) Round-robin routing

<details><summary>Solution</summary>

**Answer: (b)**

A port-only rule sees the same port for both applications. Application-aware filtering can use the recognised application itself as a policy condition.

**Concept:** A next-generation firewall can base decisions on application identity, not just network addresses and ports.
</details>

### Q2. Why was the reply allowed?

A firewall permits an approved outbound connection and recognises its returning traffic. An unrelated new inbound connection is not permitted. Which mechanism explains this distinction?

(a) Compression (b) Load balancing (c) Packet scheduling (d) Stateful inspection (e) Data replication

<details><summary>Solution</summary>

**Answer: (d)**

The firewall records the connection's state and matches the reply to that record. A new connection is evaluated separately.

**Concept:** Stateful filtering considers the relationship between packets, not just each packet in isolation.
</details>

## Defensive security — forecasts

**Why these four?** The [SIDBI security role, p. 21](https://www.sidbi.in/head/uploads/career_document/SIDBI_DETAILED_WEB_ADVT_ENGLISH_211126_21_11_2026.pdf#page=21) includes control checks before release, audits and incident review. [Infrastructure duties, p. 22](https://www.sidbi.in/head/uploads/career_document/SIDBI_DETAILED_WEB_ADVT_ENGLISH_211126_21_11_2026.pdf#page=22) include availability. The following cases ask which control or recovery measure fits a particular need.

### Q3. Which permission fits the assignment?

An auditor must read only this quarter's approved summary reports for five days. Which access arrangement best follows least privilege?

(a) Read those summaries only, expiring after five days  
(b) Read every report for five days  
(c) Permanently read this quarter's summaries  
(d) Edit those summaries for five days  
(e) Read all source records for five days

<details><summary>Solution</summary>

**Answer: (a)**

Only (a) limits the data, permitted action and duration to the stated task. Even read-only access can be too broad.

**Concept:** Least privilege limits what someone may do, to which resources and for how long.
</details>

### Q4. What would prove that maker–checker is enforced?

Before launch, the team tests a rule: one officer prepares a change and a different authorised officer must approve it. Which result checks **both** sides of that rule?

(a) The change appears in a report  
(b) The preparer receives a confirmation email  
(c) Two officers can view the same change  
(d) The system records the time of submission  
(e) Self-approval is rejected and a separate authorised checker can approve

<details><summary>Solution</summary>

**Answer: (e)**

The test checks that the prohibited action fails and the permitted action succeeds. A record of submission alone does not establish either outcome.

**Concept:** Separation of duties prevents one person from controlling both preparation and approval.
</details>

### Q5. Which recovery target was missed?

A service must resume within **60 minutes** (RTO) and lose at most **15 minutes of updates** (RPO). It stops at 10:00 and resumes at 10:45 using data current through 09:40. No later updates are recovered.

(a) RTO only (b) Both targets (c) RPO only (d) Neither target (e) Cannot tell without the backup size

<details><summary>Solution</summary>

**Answer: (c)**

Downtime was 45 minutes, within 60. The lost updates span 20 minutes, exceeding 15. Measure the data gap back from the interruption, not from the restart.

**Concept:** Recovery time objective (RTO) limits downtime. Recovery point objective (RPO) limits how far back the recovered data may be.
</details>

### Q6. Which action addresses the root cause?

A reporting service stopped when its storage filled. The team restored service by clearing expired reports. Review showed that the scheduled retention process had been disabled during migration. Which follow-up best prevents recurrence?

(a) Record the restart time only  
(b) Increase the report font size  
(c) Repeat the manual cleanup after each outage  
(d) Restore and verify the retention schedule, then alert on missed runs  
(e) Close the incident because the service is online

<details><summary>Solution</summary>

**Answer: (d)**

The immediate cleanup freed space. Restoring the schedule tackles the reason the files accumulated; monitoring shows whether the fix keeps working.

**Concept:** Recovery restores service. Root-cause analysis identifies what must change to prevent a repeat.
</details>

## AI and machine learning — comparable questions

**Past paper:** [GATE 2024 DA Q18](https://gate2025.iitr.ac.in/doc/download/2024/DA24S1.pdf#page=12) matched learning methods to their roles. PCA reduced dimensions, naïve Bayes was generative and logistic regression was discriminative. [Official 2024 key](https://gate2025.iitr.ac.in/doc/download/2024/DAFinalAnswerKey.pdf)

### Q7. Which method produces the requested summary?

A team has 40 correlated numeric measurements and no labels. It wants three mutually perpendicular directions that together retain as much variance as possible. Which technique should it use?

(a) Logistic regression (b) Principal component analysis (c) Naïve Bayes classification (d) Decision tree classification (e) K-nearest neighbours classification

<details><summary>Solution</summary>

**Answer: (b)**

Principal component analysis (PCA) combines the original measurements into new axes. Keeping the first three components gives the requested three-dimensional summary.

**Concept:** PCA reduces the number of dimensions; it does not require class labels.
</details>

**Past paper:** [GATE 2024 DA Q63](https://gate2025.iitr.ac.in/doc/download/2024/DA24S1.pdf#page=40) asked for the smallest odd neighbourhood that gave a plotted point a particular class. In that diagram the majority changed at `k = 5`.

### Q8. Which label wins the vote?

A support request's five nearest examples, from closest to farthest, are **Card, Loan, Loan, Card, Card**. An unweighted classifier uses `k = 3`. What does it predict, and by what vote?

(a) Card, 1–0 (b) Card, 3–2 (c) Loan, 2–1 (d) Card, 2–1 (e) Loan, 3–0

<details><summary>Solution</summary>

**Answer: (c)**

Take only the first three neighbours: Card, Loan, Loan. Loan wins by two votes to one. Counting all five would answer a different question.

**Concept:** Unweighted k-nearest neighbours gives one vote to each of the `k` closest labelled examples.
</details>

**Past paper:** [GATE 2025 DA Q30](https://gate2025.iitr.ac.in/doc/2025/2025_QP/DA.pdf#page=17) tested how two clustering rules measure separation: single linkage takes the closest pair and complete linkage the farthest. [Official 2025 key](https://gate2025.iitr.ac.in/doc/2025/2025_Key/DA_Keys.pdf)

### Q9. How far apart are the two clusters?

The four distances between points in different clusters are 8, 3, 11 and 6. What are the **single-linkage** and **complete-linkage** distances, respectively?

(a) 11, 3 (b) 3, 7 (c) 7, 11 (d) 6, 8 (e) 3, 11

<details><summary>Solution</summary>

**Answer: (e)**

The smallest distance is 3 and the largest is 11. The mean, 7, would answer an average-linkage question instead.

**Concept:** Single linkage uses the minimum cross-cluster distance; complete linkage uses the maximum.
</details>

**Past paper:** [GATE 2025 DA Q22](https://gate2025.iitr.ac.in/doc/2025/2025_QP/DA.pdf#page=14) asked what happens to a misclassified positive example's score after a linear classifier updates its weight and bias. The score increases, but need not become positive immediately.

### Q10. Does one update correct this prediction?

A classifier computes `score = w × x + b`. Only a score above zero predicts positive. For one positive example, `x = 2`, `w = −4` and `b = 0`. Training adds `x` to `w` and 1 to `b`. What is the new score and prediction?

(a) −3, negative (b) −8, negative (c) −4, negative (d) 1, positive (e) 3, positive

<details><summary>Solution</summary>

**Answer: (a)**

The new weight is `−4 + 2 = −2` and the new bias is 1. The score becomes `−2 × 2 + 1 = −3`. It improved from −8 but did not cross zero.

**Concept:** A learning step can reduce an error without changing the predicted class.
</details>

## Language processing — forecast

**Why this one?** The [SIDBI AI/ML role, p. 20](https://www.sidbi.in/head/uploads/career_document/SIDBI_DETAILED_WEB_ADVT_ENGLISH_211126_21_11_2026.pdf#page=20) includes classification and natural language processing (NLP). Routing support requests is a simple way to test both.

### Q11. What task is the model performing?

Each incoming message gets exactly one label from **statement request**, **address change** or **other**, based on what the writer wants. Which NLP task is this?

(a) Language translation (b) Text summarisation (c) Intent classification (d) Named entity recognition (e) Sentiment analysis

<details><summary>Solution</summary>

**Answer: (c)**

The model identifies the request's purpose. Extracting a city name would be entity recognition; labelling the writer's mood would be sentiment analysis.

**Concept:** Intent classification maps a message to a predefined goal or action.
</details>

## Cloud and reporting — reported topics

**Past evidence:** The [IBPS SO 2025 IT Officer report](https://www.bankersadda.com/ibps-so-mains-exam-analysis-2025/) describes cloud service models, virtualisation and Power BI dashboard questions. The scenarios below illustrate those topics; they are not recalled stems.

### Q12. Which cloud service model fits?

A development team deploys its own application code. The supplier maintains the servers, operating system and language runtime. The team controls its code and application settings. Which standard service model fits best?

(a) Platform as a Service (b) Infrastructure as a Service (c) Software as a Service (d) On-premises hosting (e) Hardware colocation

<details><summary>Solution</summary>

**Answer: (a)**

The supplier provides a managed platform for the team's application. With basic infrastructure rental, the team usually manages the guest operating system. With ready-made software, it uses the supplier's application.

**Concept:** Identify the service model by asking which layers the customer manages.
</details>

### Q13. Which chart makes the comparison clearest?

A dashboard must compare the number of pending requests across eight branches on one date. The manager wants to rank the branches and see small differences between them.

(a) A line showing the bank-wide monthly total (b) A single total card (c) A pie chart of eight similar slices (d) A map showing branch locations only (e) A sorted horizontal bar chart with a common zero baseline

<details><summary>Solution</summary>

**Answer: (e)**

Sorting makes the rank visible. Bar lengths measured from the same baseline make small differences easier to judge than similar slice angles.

**Concept:** Use bars for category comparisons, lines for trends and cards for single headline values.
</details>

## IoT and data warehousing — forecasts

**Why these two?** SIDBI p. 33 explicitly includes the Internet of Things (IoT), analytics and data warehousing. These cases test where to process a reading and how to summarise historical data.

### Q14. Where should the immediate decision run?

A branch temperature sensor must trigger a local warning within one second, even when the internet link is down. The central dashboard may update later. Which design meets both needs?

(a) Wait for a cloud response before every warning  
(b) Check the threshold on a local gateway and queue readings for later upload  
(c) Review a daily central report  
(d) Send every reading to a remote dashboard for manual review  
(e) Wait for an hourly synchronisation before deciding

<details><summary>Solution</summary>

**Answer: (b)**

The local gateway can issue a warning without a round trip to a remote service. Queued readings can reach the central dashboard once connectivity returns.

**Concept:** Edge computing puts time-critical processing near the data source.
</details>

### Q15. What should one fact row represent?

A warehouse keeps exactly one row per **branch per calendar day**, with a count of applications received that day. A region has 12 branches and all report daily, including zero-count days. How many fact rows are stored for a 30-day month?

(a) 12 (b) 30 (c) 42 (d) 360 (e) It depends on the number of applications

<details><summary>Solution</summary>

**Answer: (d)**

Each day contributes 12 rows, so `12 × 30 = 360`. A day with no applications still has a row with a count of zero.

**Concept:** The grain of a fact table defines what one row represents. A measure such as application count is a value in that row.
</details>

## Answer key

| Q | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Answer | b | d | a | e | c | d | b | c | e | a | c | a | e | b | d |
