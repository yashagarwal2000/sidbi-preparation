# SIDBI Grade A (Systems/IT): Phase II Paper III, IT Descriptive

> **Paper:** 50 marks, answered by typing. You answer **4 of 10** questions: **2 × 15 marks + 2 × 10 marks**.
> **Exam (tentative):** 27 Dec 2026. Verify the date, duration and pattern on the official notice and **call letter**.
> **How to use this book:** read the question, take 2 minutes to write your own outline (or a full answer under a timer), **then** open the model answer and compare.

---

## 1. Files

| File | Theme | Questions |
|---|---|---|
| [answers-01.md](answers-01.md) | Core CS: DBMS, OS, networks, DSA, SDLC, OOP | 10 (5 × 15, 5 × 10) |
| [answers-02.md](answers-02.md) | Security and infrastructure: banking security, crypto, OWASP, zero trust, ransomware, cloud, BCP/DR, API security, DPDP | 10 (5 × 15, 5 × 10) |
| [answers-03.md](answers-03.md) | Emerging and business IT: AI/ML, NLP, big data, DW, microservices, REST, IoT, blockchain/TReDS, MIS/DSS, UPI/AA | 10 (5 × 15, 5 × 10) |

---

## 2. The answer template (use it every time)

Examiners mark for **structure, coverage and relevance**. A fixed template saves thinking time and makes sure no section is missed.

```
1. Definition         – 2–3 crisp lines: what it is and why it exists
2. Diagram            – ASCII / text diagram (boxes and arrows) or a labelled flow
3. Key points         – 5–8 bullets (types, components, working steps)
4. Use case           – Banking / MSME / SIDBI scenario (the differentiator)
5. Advantages         – 3–4 bullets
6. Limitations        – 3–4 bullets (with mitigations if possible)
7. Conclusion         – 2 lines: recommendation and forward-looking remark
```

**Typing tips for a descriptive paper**
- Use **headings** (or bold labels) and **bullets**. They are easier to evaluate than long paragraphs.
- Draw diagrams in plain text: `[Client] --> [API Gateway] --> [Loan Service]`. Keep them 4–8 lines.
- Use a **comparison table** (pipes `|`, or aligned columns) for any "X vs Y" question. It earns marks quickly.
- Bold or underline the **examiner keywords**, if the editor allows it.
- Never leave a question half-done. A complete 250-word answer scores better than an unfinished 600-word one.

---

## 3. Word targets

| Marks | Words | Shape |
|---|---|---|
| **10 marks** | **≈ 250–300** | Definition, small diagram, 5–6 bullets, 1 use case, 2 pros, 2 cons, 1-line conclusion |
| **15 marks** | **≈ 400–500** | Full template, a table or comparison, 2 use-case points, pros and cons, conclusion |

At typing speed you can produce more words than this, but **coverage beats length**. Stop at about 500 words for a 15-mark answer and move on.

---

## 4. Time split (≈ 60 minutes total; verify duration on the call letter)

Assume about **15 minutes per answer** if the paper is timed that way. A slightly better split weights time by marks:

| Phase | Time |
|---|---|
| Read all 10 questions and select 4 | 3 min |
| Q (15 marks) #1 | 16 min (2 plan + 13 write + 1 review) |
| Q (15 marks) #2 | 16 min |
| Q (10 marks) #1 | 11 min (1 plan + 9 write + 1 review) |
| Q (10 marks) #2 | 11 min |
| Final pass: typos, headings, question numbers | 3 min |
| **Total** | **60 min** |

If the duration on the call letter differs, scale the same proportions: about 27% of the time for each 15-mark answer and about 18% for each 10-mark answer. Keep a small buffer at the start and at the end.

**Order:** start with the 15-mark question you know best. That builds momentum and locks in the biggest marks.

---

## 5. How to choose the 4 questions (in 3 minutes)

1. **Scan all 10.** Tick (✓) the ones where you can **draw the diagram** and give **one banking use case**. Those are your candidates.
2. **Prefer the familiar.** Microservices, REST, Kafka, CI/CD, DBMS and API security play to your daily work. Pick them over abstract theory you only read about.
3. **Avoid ambiguity.** Skip questions with an unclear scope ("Discuss the future of computing") unless the others are worse.
4. **Check the mark mix.** You need **2 × 15 and 2 × 10**. Do not pick three 15-mark questions you like and then find that no 10-mark question suits you.
5. **Regulatory questions** (DPDP, CERT-In, RBI cloud or outsourcing norms) are risky when exact numbers are required. Choose them only if you can answer on principles, and phrase specifics carefully ("as per current guidelines…").
6. **Decide and commit.** Do not switch questions after you have typed 100 words.

---

## 6. Bringing in your work experience (the differentiator)

Most candidates write textbook answers. A **short, concrete, real-world example** shows practical depth. Use 2–4 lines per answer, phrased generically (no employer secrets, no client names).

| Topic in the question | Experience hook (phrase it like this) |
|---|---|
| Microservices vs monolith, scalability | "In a Spring Boot microservices setup, each service (e.g., application, KYC, scoring) is deployed independently in Docker containers orchestrated via Rancher/Kubernetes, so one service can scale without redeploying the others." |
| Event-driven architecture, Kafka, loose coupling | "Using Kafka topics such as `loan.application.submitted`, downstream consumers (credit scoring, notifications, audit) react asynchronously; consumer groups give horizontal scaling and topic retention allows replay after a failure." |
| Reliability, idempotency, exactly-once | "Idempotent consumers keyed on an application ID, plus an outbox pattern, avoid duplicate disbursals when a message is redelivered." |
| CI/CD, DevSecOps, SDLC | "A pipeline of build → unit tests → static analysis/SAST → dependency scan → container image → staging → approval gate → production gives traceable, auditable releases, which banks need for change management." |
| NoSQL vs RDBMS, big data | "MongoDB suits flexible documents such as KYC payloads; an RDBMS stays the system of record for ledger entries that need ACID guarantees." |
| Search, analytics, NLP | "Solr/Lucene inverted indexes give fast full-text search over loan documents and complaint text, which is useful for grievance analytics." |
| Observability, BCP | "Health checks, centralized logs and metrics, plus multi-node deployments with rolling updates, reduce downtime and support RTO targets." |
| API security | "Services validate JWTs at the gateway, use OAuth2 client credentials for service-to-service calls and keep secrets in a vault, not in code." |

**Rule:** experience supports the textbook answer, never replaces it. Definition and structure first, the experience hook in the "Use case" or "Practical note" section.

---

## 7. 28-day plan for this paper (fits alongside the other papers)

| Days | Work |
|---|---|
| 1–7 | answers-01 (core CS): 1–2 questions per day, write the outline before reading the model |
| 8–14 | answers-02 (security): same method; memorise the 5–6 frameworks (CIA, AAA, PKI flow, OWASP list, IR phases, RPO/RTO) |
| 15–21 | answers-03 (emerging IT): add banking/MSME hooks; update "verify latest" items from official sources |
| 22–25 | Timed mocks: pick any 4 (2 × 15 + 2 × 10) and write them in 60 min under exam conditions |
| 26–28 | Revise only the **Examiner keywords** lines and diagrams; no new topics |

---

## 8. "Verify latest" items to check before the exam

Regulatory details change. Before the exam, check these against **official sources** (RBI, CERT-In, MeitY, NPCI, Sahamati, SIDBI websites):
- CERT-In incident-reporting timelines and categories (Directions of April 2022 and any later updates).
- RBI guidelines on IT outsourcing, cloud adoption and data localisation for payment data.
- RBI Master Direction on IT Governance, Risk, Controls and Assurance Practices, and the cyber-security framework for banks.
- DPDP Act 2023 and the DPDP Rules (notification status, timelines, penalty schedule).
- TReDS participant and eligibility norms; Account Aggregator (NBFC-AA) framework details; UPI features and limits.
