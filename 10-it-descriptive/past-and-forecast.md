# IT descriptive | Comparable questions and SIDBI forecasts

[Chapter](README.md) · [Mistake log](../mistake-log.md)

**SIDBI Grade A, Systems/IT · Phase II, Paper III.** Choose **two from Q1–Q5 and two from Q6–Q10**. Type four answers in 60 minutes. The [2026–27 notice, p. 33](https://www.sidbi.in/head/uploads/career_document/SIDBI_DETAILED_WEB_ADVT_ENGLISH_211126_21_11_2026.pdf#page=33) specifies ten questions, two answers worth 15 marks each and two worth 10 each, for 50 marks. The order, allocation of practice topics and compact model answers here are editorial choices.

**Evidence boundary:** I could not verify a public SIDBI Grade A Systems/IT descriptive paper. GATE is used for released CS problems, not as a banking exam or a model of SIDBI difficulty. NABARD is a development-bank comparison; its handout contains illustrative objective items, not a past paper. The summaries identify the source task. All descriptive questions and scenarios below are new.

## 15 marks each · choose two

### Q1. Two branches draw against the same limit

**Comparable past paper · [GATE 2025, Computer Science and IT, CS2, Q27, p. 22](https://gate2025.iitr.ac.in/doc/2025/2025_QP/CS2.pdf#page=22):** concurrent bank transfers relied on the same starting balance. This adaptation uses a credit line.

A firm has ₹90,000 of available credit. Two branches independently request ₹60,000 and ₹45,000. Both checks pass before either update commits. Explain two possible failures, design an atomic posting process and specify the tests that would convince you it works.

<details><summary>Solution</summary>

**Invariant:** Successful drawings must not exceed the approved balance. These requests total ₹1,05,000. Each fits alone, but the pair exceeds the balance by ₹15,000.

**Failure modes:** If both writers save balances calculated from ₹90,000, the last write may leave ₹30,000 or ₹45,000 even though both drawings were posted. This is a lost update. If both instead subtract from the current balance but rely on an earlier check, the final balance can be negative. Making subtraction atomic is insufficient unless the condition is enforced at the same point.

`Authorised request → unique drawing reference → conditional debit → ledger → commit`

1. Authenticate and authorise the instruction. Validate a positive amount, currency, facility and approved status. Use integer minor units or exact decimals.
2. Within one transaction, reserve a unique drawing reference. For a repeat, return the recorded outcome only if the business details match.
3. Execute a guarded update such as `UPDATE facility SET available = available - :amt WHERE id = :id AND available >= :amt`. Require exactly one affected row. Use a database that serialises conflicting updates and rechecks the predicate; otherwise lock the facility row before testing.
4. On success, insert balanced ledger entries and record the outcome before committing. On failure, post nothing. Roll back the entire transaction on technical errors; retry transient conflicts with the same reference.
5. If another system moves the money, store a durable instruction with the posting and reconcile its outcome. A local database transaction cannot guarantee a remote payment.

**Prove it:** Start both requests at a barrier. With no other activity, exactly one succeeds, leaving ₹30,000 or ₹45,000. Replay the winner; there must still be one posting. Interrupt processing after the update but before the ledger insert; neither change should survive. Reconcile the facility balance to committed entries.

</details>

### Q2. How far should a failed transaction spread?

**Comparable past paper · [GATE 2025, Computer Science and IT, CS1, Q15, p. 15](https://gate2025.iitr.ac.in/doc/2025/2025_QP/CS1.pdf#page=15):** identifying rollback dependencies when one transaction aborts.

In a hypothetical system allowing dirty reads, T1 writes a provisional payment status. T2 reads it and writes an eligibility flag. T3 reads that flag and prepares a notification. T4 independently updates a branch address. None has committed when T1 aborts. Which work must be undone? Distinguish a recoverable schedule from a cascadeless one and redesign notification delivery.

<details><summary>Solution</summary>

**Dependency graph:** `T1 → T2 → T3`. T4 has no edge. An arrow means that the later transaction consumed the earlier one's uncommitted output.

T1's work is rolled back. T2 must abort because its flag relied on a payment that never became final. T3 must also abort because the notification depended on that flag. T4 need not abort merely because it ran at the same time. This chain is a **cascading rollback**.

| Schedule | Rule | Consequence |
|---|---|---|
| Recoverable | A reader cannot commit before the transaction whose value it read commits. | Dirty reads can occur, so a later abort can still invalidate work. |
| Cascadeless | A transaction reads another's writes only after that writer commits. | The dirty-read chain cannot form. |
| Strict | No other transaction reads or overwrites a written item until its writer commits or aborts. | Also prevents dirty writes. |

**Redesign:** Use an isolation level that excludes dirty reads. Only compute eligibility from a committed, authoritative status. Store the eligibility change and a notification request in the same transaction. A sender reads committed requests, delivers each with a stable message identifier and records the outcome. Where supported, the recipient deduplicates that identifier. If the sender crashes after delivery but before recording success, delivery may repeat; do not promise exactly-once communication.

**Boundary:** Rolling back a database cannot recall a message already delivered. If an incorrect message escaped, stop pending sends, identify affected recipients, notify operations and issue an approved correction. Test by aborting the payment and verifying that no eligible flag or send request becomes visible.

</details>

### Q3. A timeout after loan disbursement

**Original forecast · Why:** API exchange and software engineering are on p. 33. A timeout tests implementation decisions that a definition of REST would miss.

A lender submits a disbursement to a payment partner. The response is lost and the borrower presses “Submit” again. Design the API, transaction states and reconciliation process. What changes if the partner offers no duplicate protection?

<details><summary>Solution</summary>

**Design goal:** One authorised instalment must create at most one economic payment. A timeout means the result is unknown, not that the partner rejected the transfer.

`Approved → Queued → Sent → Confirmed / Definitively failed / Unknown → Reconciled`

- **Identity:** Bind a durable business reference to the loan and instalment. Authenticate the user and verify entitlement, approval, amount and destination. Store a request key, a fingerprint of the business fields and the status. A unique constraint on the instalment also protects against a second click that creates a different key.
- **Local transaction:** Reserve the amount and save the instruction and dispatch record together. Return the existing status for an identical retry; reject contradictory details. A status endpoint lets authorised callers check progress without creating a new transfer.
- **Partner boundary:** Pass the same reference on every permitted retry. On a timeout, mark the instruction unknown, retain the reservation and query the partner. Never release the funds solely because a timer expired.
- **Settlement:** Match the partner's reference, amount, currency and destination to the internal record. Apply confirmed outcomes once, using guarded state transitions. Finalise a successful posting or release a reservation on a definitive failure. Reject a late failure event that conflicts with confirmed success and investigate it.
- **No partner deduplication:** Do not automatically resubmit an ambiguous instruction. Use a status enquiry, settlement file or an authorised operations review to establish non-execution first. This sacrifices speed to limit duplicate payment risk.

**Test:** Simulate acceptance followed by a dropped reply, concurrent button presses and duplicate callbacks. Check one settled instruction, balanced postings, an auditable timeline and a clear pending message for the customer. Track the number and age of unresolved items.

</details>

### Q4. A recovery drill passes the server test but fails the branch

**Original forecast · Why:** Infrastructure, networks and database management meet in a recovery decision. A measurable target makes the trade-off explicit.

A simulated outage starts at 10:00. The recovery objective is 45 minutes of downtime and at most five minutes of lost data. The standby has commits through 09:52. It starts at 10:25, but the first verified end-to-end branch transaction is at 10:50. Assess both objectives and recommend a safer runbook.

<details><summary>Solution</summary>

**Measurements:** Recovery time objective (RTO) concerns service restoration. Recovery point objective (RPO) concerns the age of recoverable data relative to the disruption.

| Check | Target | Observed | Gap |
|---|---:|---:|---:|
| First verified usable service | 45 minutes | 50 minutes | 5 minutes late |
| Latest recoverable point at failover, assuming no further logs | 5 minutes | 8 minutes | 3 minutes too old |

Starting the standby in 25 minutes is not proof of usable service. The eight-minute window represents **potential** loss, not proof that every transaction in that period disappeared.

`Declare outage → isolate old writer → recover logs → reconcile → validate → reopen`

1. Name an incident lead and record the last trusted commit. Prevent the old site from writing before promoting a new primary. Otherwise both sites could accept contradictory payments.
2. Seek additional durable logs. Restore and replay them in order, then validate totals, sequence gaps and duplicate references against independent settlement records. Escalate a recovery-point breach; do not silently assume the missing window was idle.
3. Check identity services, routing, branch connectivity and payment dependencies in parallel. Validate a controlled end-to-end transaction including its ledger and acknowledgement. Reopen in stages after business sign-off; provide a pending-status channel for unresolved instructions.
4. After stabilisation, resynchronise the old site and rehearse a controlled return. Retain evidence of actual recovery times and corrective actions.

**Improvement:** Alert on replication lag before the limit is reached. Consider a closer synchronous copy for critical postings if added write latency and availability risks are acceptable. Practise with branch staff and time each step. A technically healthy standby is only one part of a working bank.

</details>

### Q5. A risk model appears to improve overnight

**Original forecast · Why:** The official outline includes ML, statistical computing and analytics. Credit data tests whether a candidate can distinguish useful signals from information unavailable at decision time.

A model predicts arrears within 90 days of sanction. Its strongest feature is the number of reminders sent during the first month after sanction. Random validation shows excellent performance. Design a credible evaluation and a safe pilot. Explain why a model developed only on approved loans cannot automatically be trusted on all applicants.

<details><summary>Solution</summary>

**Diagnosis:** The proposed decision occurs at sanction. Future reminders cannot be known then and may already reflect repayment trouble. This is temporal leakage. Random splitting preserves the faulty feature in both sets, so a high score does not demonstrate useful prediction.

`Application snapshot → eligible features → chronological test → shadow scoring → review`

1. Define arrears precisely, including the start date and observation period. Use only records old enough for the complete 90-day outcome to be observed. Do not label recent loans with unknown outcomes as good.
2. Reconstruct each feature as it was available at sanction. Remove reminders, collection actions and later corrections. Fit imputers and encoders only on training data.
3. Train on older cohorts, validate on later ones and keep a final untouched period. Ensure training labels would have been available before each simulated deployment. Check for duplicate loans or repeated borrower information that could overstate performance on new customers.
4. Compare with a simple policy baseline. If arrears are rare, accuracy can look good even when all cases are missed. Report precision, recall, calibration and the cost of false alerts at the proposed review capacity.
5. Historical approvals reflect earlier lending rules. Declined applicants generally lack observed repayment outcomes on those loans. Treating them all as defaulters or assuming identical behaviour would bias the result. State where evidence is missing and seek an approved validation plan before extending use.

**Pilot:** Run without changing credit decisions. Review discrepancies with credit officers, examine errors across relevant segments and provide a route to correct inaccurate data. Record the model version and reasons, monitor input drift and delayed repayment outcomes, and retain a tested return to the prior policy. Predictive value is useful only at the actual decision point.

</details>

## 10 marks each · choose two

### Q6. The document store is mounted, but yesterday's files vanished

**Comparable official sample · [NABARD Grade A RDBS Specialist, 2025 handout, Computer/IT Q1, p. 3](https://www.nabard.org/auth/writereaddata/CareerNotices/1548165838Information%20Handout%20Grade%20A%20RDBS%20%28Specialist%29%202025%20English.pdf#page=3):** the meaning of mounting in UNIX. This is not a recalled exam question.

A loan service wrote documents to a local directory while the intended volume was unavailable. After the volume was mounted there, the earlier files seemed to disappear. Explain why and propose recovery and prevention.

<details><summary>Solution</summary>

Mounting makes a filesystem accessible at a directory in the existing namespace. It does not copy the directory's old contents into the mounted volume. While the volume is mounted, ordinary lookups through that path reach its contents, hiding the local files beneath it.

`Before: application → local directory`  
`After: application → same path → mounted volume`

Pause affected writes and preserve both stores. Verify the actual volume identity, mount history and affected application references. Under an approved maintenance procedure, inspect the underlying directory separately without detaching an active production volume unexpectedly. Compare each file with the document register and the mounted copy. Check integrity and permissions, quarantine conflicts and restore missing documents through an audited process. Verify retrieval from the application before resuming normal service.

Prevent recurrence by making service readiness depend on the **correct mounted filesystem**, not merely the existence of a writable directory. Deny application writes to the unmounted location, alert on mount loss and test a restart with storage unavailable. Return a clear retryable error rather than claiming receipt of a document stored in the wrong place.

</details>

### Q7. Why can a branch reach the router but not the loan portal?

**Comparable official sample · [NABARD Grade A RDBS Specialist, 2025 handout, Computer/IT Q2, p. 3](https://www.nabard.org/auth/writereaddata/CareerNotices/1548165838Information%20Handout%20Grade%20A%20RDBS%20%28Specialist%29%202025%20English.pdf#page=3):** recognising a link-layer technology. This case extends the idea beyond the sample.

Explain the role of Ethernet, IP, TCP and HTTP in a typical HTTPS request over TCP. A workstation can communicate with its local gateway but the portal fails. What does that evidence establish and what should support check next?

<details><summary>Solution</summary>

`HTTP request → TLS protection → TCP stream → IP packet → Ethernet frame`

- **Ethernet** delivers frames across a local link. For an off-site destination the next hop is normally a router, not the portal's server.
- **IP** addresses and routes packets between networks. Each routed hop uses an appropriate local link frame.
- **TCP** supplies an ordered, reliable byte stream between endpoints. It cannot establish that the bank successfully processed a loan.
- **TLS** protects the connection and authenticates the server when validation succeeds. **HTTP** carries the application request and response.

Successful gateway communication demonstrates some local connectivity at that time. It proves neither remote routing nor successful name resolution, certificate validation or application health.

Compare the scope of failure across authorised branch devices. Check the configured name service, route and approved network policy, then connection, certificate and service error logs. Correlate the time with recent changes. An HTTP error returned by the intended service narrows the problem differently from a failure to resolve its name. Preserve certificate checks and access controls while investigating. Confirm recovery through a permitted end-to-end portal action, not merely a successful gateway check.

</details>

### Q8. Return each overdue borrower once

**Comparable past paper · [GATE 2025, Computer Science and IT, CS2, Q54, p. 42](https://gate2025.iitr.ac.in/doc/2025/2025_QP/CS2.pdf#page=42):** evaluating SQL alternatives that select people with matching enrolment records. The banking schema and query below are new.

Given `borrower(id PRIMARY KEY, name)` and `instalment(id PRIMARY KEY, borrower_id, due_date, outstanding)`, list each borrower with at least one unpaid instalment **before** a supplied date. Two borrowers may share a name. Explain duplicates, the date boundary and a useful index.

<details><summary>Solution</summary>

```sql
SELECT b.id, b.name
FROM borrower AS b
WHERE EXISTS (
    SELECT 1
    FROM instalment AS i
    WHERE i.borrower_id = b.id
      AND i.due_date < :as_of
      AND i.outstanding > 0
);
```

`EXISTS` tests whether a matching row exists; it does not produce an outer row for every match. The outer table contains one row per borrower ID. An ordinary join could repeat someone with two overdue instalments, while `DISTINCT name` would wrongly merge different people with the same name.

The strict inequality excludes amounts due on the supplied date. A fully paid instalment does not qualify. An unknown balance is not evidence of arrears; flag such records separately. An index on `(borrower_id, due_date)` supports an equality lookup followed by a date range. Check the actual execution plan before adding more columns.

**Test:** Two overdue rows for ID 7 and one for ID 8, both named Ravi, must return IDs 7 and 8 once each. A third person with only today's dues is excluded. The query assumes `outstanding` reflects the requested snapshot; historical reporting needs dated balances or payment history.

</details>

### Q9. A dashboard doubles the value of loans

**Original forecast · Why:** Data warehousing, modelling and management information systems feature in the SIDBI outline. A wrong total can survive a technically successful data load.

One ₹4 lakh loan has two guarantors and another ₹4 lakh loan has one. An analyst joins loans to guarantors and sums sanctioned amounts. Calculate the result, correct it and explain why `SUM(DISTINCT amount)` is not the answer.

<details><summary>Solution</summary>

The joined rows carry ₹4 lakh, ₹4 lakh and ₹4 lakh. The report shows **₹12 lakh** instead of **₹8 lakh**. The join changed the unit of observation from a loan to a loan–guarantor relationship. Distinct amounts would count ₹4 lakh only once, understating the total.

Keep the sanction fact at one row per loan for this example. Sum it directly for the total portfolio. If the report needs only loans with guarantors, use an existence check. If it needs a guarantor count, first group the relationship table by loan ID and then join that single result per loan. Use a left join if loans without guarantors must remain in scope.

`Loan fact (one per loan) ← aggregated guarantor counts (one per loan)`

Validate uniqueness, loan counts and totals before and after the join. Include equal amounts, zero guarantors and multiple guarantors in the test fixture. If management requests a breakdown by individual guarantor, agree on an allocation rule or clearly mark the subtotals as overlapping. Do not present overlapping subtotals as additive.

</details>

### Q10. Prioritise cases without starving ordinary applicants

**Original forecast · Why:** Data structures and algorithm analysis can be tested through a branch operations problem with a fairness constraint.

A review desk handles urgent and ordinary applications. Within each class the oldest arrival is served first. While both queues contain work, no more than three urgent cases may be taken consecutively. Choose a data structure, trace the order for five urgent and two ordinary cases waiting initially, and state the performance and limitations.

<details><summary>Solution</summary>

Maintain two first-in, first-out queues, `U` and `O`, and a consecutive urgent counter initially zero.

1. If both are empty, wait. If `O` is nonempty and either `U` is empty or the counter is three, serve the head of `O` and reset the counter.
2. Otherwise serve the head of `U`, increasing the counter up to a maximum of three. Never leave the desk idle solely to preserve a ratio.
3. Record the selection atomically so that two reviewers cannot claim the same case.

The trace is **U1, U2, U3, O1, U4, U5, O2**. If urgent arrivals never stop, the ordinary head still receives a turn after at most three urgent selections. This bounds selections, not minutes: one complex urgent review could take an hour.

With linked queues and head/tail pointers, insertion and removal take constant time, and storage is linear in waiting cases. A durable multi-worker implementation also pays for locking and persistence. Monitor the oldest waiting time in each class. Add an escalation rule if deadlines matter more than a fixed service ratio.

</details>
