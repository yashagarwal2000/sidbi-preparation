# IT descriptive · Phase II, Paper III

[Last look](../rapid-revision.md) · [Chapter](README.md)

**Revision: 15 minutes + optional 5.** Cover each example, speak your outline, then check what you missed.

## 0–2 min · Practise choosing four

**Exam: 4 of 10 typed answers, 50 marks, 60 minutes (3+16+16+11+11+3).** Select two 15-mark and two 10-mark questions. Check on-screen groups and word limits.

| Exam minutes | Move |
|---|---|
| 0–3 | Scan all ten. Mark two strong choices in each group. |
| 3–19, 19–35 | Two 15-mark answers: each **2 plan + 13 type + 1 check**. |
| 35–46, 46–57 | Two 10-mark answers: each **1 plan + 9 type + 1 check**. |
| 57–60 | Verify the mark mix, question numbers, missing subparts and units. |

**Selection test:** Can I answer *every verb*, sketch the working and give a banking example? Prefer a complete comparison over a familiar topic with an unexplained second half. Break ties with a test or trade-off you can explain. Start with your strongest 15-marker if navigation permits.

## 2–5 min · Turn verbs into headings

Plan in one line: **“The bank needs ___ because ___. I would use ___; the main limitation is ___. Check success by ___.”**

| Prompt | Shape of the answer |
|---|---|
| Explain how | Definition → labelled flow → explain each transition → bank outcome. |
| Compare and recommend | Compare both on the same criteria: cost, reliability, change. Choose for this bank; say when the alternative wins. |
| Design | Requirement → components and data flow → failure path → control → acceptance test. |
| Assess or calculate | State the rule, substitute values with units, compare with the target, then recommend action. |

For **10 marks**, keep one worked example and the essential reasoning. For **15**, develop the alternatives, failure case and evidence where relevant. If asked for two risks and remedies, pair each risk with its remedy. A generic advantages list cannot replace a requested test.

## 5–11 min · Rebuild six bank scenarios

Spend one minute on each. Read the bold cue first; reconstruct the rest aloud.

### [Set 1 · Core computing](answers-01.md)

**Two branches, one credit line.** ₹60,000 and ₹45,000 each fit a ₹90,000 balance, but together exceed it by ₹15,000. Within one transaction, lock the facility row → recheck funds → debit and write balanced entries → commit. Roll back both changes on error. Concurrent test: only one drawing succeeds, leaving ₹30,000 or ₹45,000. Locking adds wait time.

**Loan portal delivery.** Waterfall fixes requirements early; Agile tests small changes with users. Choose short iterations for a changing upload form and plan stable core-banking interfaces up front. Keep automated checks, business approval and rollback plans. Track the proportion of incomplete applications, not release counts.

### [Set 2 · Security and infrastructure](answers-02.md)

**Statement API.** A valid login establishes identity, not rights over every account. Validate the access token and permitted operation, then check entitlement to the specific account before returning a statement. Limit request rates and record decisions without logging statement contents. A customer may read their own statement but not another customer's.

**Branch recovery.** Business continuity keeps essential work going; disaster recovery restores IT. At a 10:00 outage, data through 09:52 means eight minutes of potential loss. Usable service at 10:50 means 50 minutes down. A five-minute recovery point objective (RPO) and 45-minute recovery time objective (RTO) are missed by three and five minutes respectively. Reconcile postings and verify a branch transaction before reopening.

### [Set 3 · Emerging and business IT](answers-03.md)

**Disbursement timeout.** Save the payment instruction and outgoing event together in a local transaction. Deduplicate by loan and instalment. If the partner's reply is lost, show “pending”, retain the reservation and reconcile by reference. Without partner duplicate protection, establish non-execution before resubmitting. A local commit cannot guarantee a remote payment.

**MSME credit scoring.** Use permitted cash-flow data available at sanction. Exclude later repayment reminders: they reveal the future. Train on older loans and test on later loans with known outcomes. Compare missed arrears and false alarms across borrower groups. Give reasons for decisions, route doubtful cases to an officer and monitor performance over time.

## 11–15 min · Self-test: catch the overclaim

Hide the answers. Correct each claim in one sentence.

1. “The standby started at 10:25, so the branch met its RTO.”
2. “Rolling back a transfer proves the partner sent no money.”
3. “The model worked on approved loans, so it works for every applicant.”

<details><summary>Check the claims</summary>

1. The verified service time was 10:50, five minutes late.
2. Rollback affects local changes; check the partner's records.
3. Declined applicants generally lack observed outcomes on those loans, so the sample is selective.

</details>

## Optional 15–20 min · Type one outline

Choose a [case](past-and-forecast.md). Spend **1 minute** marking verbs, **3** typing headings, a flow and a worked example, then **1** checking each requested part. Replace one vague claim such as “improves reliability” with an observable result.

<details><summary>Example outline: design an MSME loan portfolio dashboard</summary>

**Aim**: compare outstanding amounts by district over time. **Flow**: core banking → validate and reconcile → warehouse → dashboard. **Grain**: one loan per month-end. **Dimensions**: borrower, branch, product, date. **Check**: sum each month's closing balances across loans and match the ledger. Do not add the same loan's balances across months. Restrict borrower-level views by role.

</details>
