# Software Engineering (20 MCQs)

← [Chapter 08 notes](README.md) · **Aim for ≤ 70 s per question.** Each question carries ¼ negative marking, so skip it if you can't eliminate at least two options.

The numeric answers were checked with Python.

---

### Q1. A program's control-flow graph has 17 edges and 13 nodes and forms one connected component. What is the minimum number of test cases needed for basis-path testing?
(a) 4 (b) 5 (c) 6 (d) 30 (e) 7

<details><summary>Solution</summary>

**Answer: (c)**
McCabe's cyclomatic complexity is V(G) = E − N + 2P = 17 − 13 + 2 × 1 = 6. V(G) equals the number of linearly independent paths, which is also the number of basis-path test cases. Option (a) forgets the `+2P` term, and option (b) uses `+1`. The `+1` version applies only when a single exit node is joined back to the entry node.
**Concept:** V(G) = E − N + 2P = (number of binary decision predicates) + 1 = number of regions in a planar CFG.
</details>

### Q2. A function takes three independent integer inputs, each with a defined range. Under the single-fault assumption, how many test cases does normal (not robust) boundary value analysis produce?
(a) 13 (b) 15 (c) 19 (d) 125 (e) 9

<details><summary>Solution</summary>

**Answer: (a)**
For each variable, normal BVA uses min, min+, nominal, max− and max, while the other variables stay at their nominal values. That gives 4n + 1 = 4 × 3 + 1 = 13 test cases.
- Robust BVA also adds min− and max+, giving 6n + 1 = 19 (option c).
- Worst-case BVA tests every combination, giving 5ⁿ = 125 (option d).

**Concept:** Normal BVA = 4n + 1, robust = 6n + 1, worst-case = 5ⁿ, robust worst-case = 7ⁿ.
</details>

### Q3. A "number of instalments" field accepts integers from 1 to 120. Considering integer inputs only, what is the minimum number of test cases for equivalence partitioning with one test per class?
(a) 2 (b) 3 (c) 4 (d) 6 (e) 120

<details><summary>Solution</summary>

**Answer: (b)**
There are three classes:
- Invalid low: values below 1.
- Valid: values from 1 to 120.
- Invalid high: values above 120.

One representative from each class gives 3 test cases. Option (d) mixes this up with BVA values such as 0, 1, 2, 119, 120 and 121.
**Concept:** Equivalence partitioning assumes every value in a class behaves the same, so one value tests the whole class.
</details>

### Q4. Using Basic COCOMO in organic mode (a = 2.4, b = 1.05), what is the approximate effort for a 32 KLOC project?
(a) 77 person-months (b) 145 person-months (c) 230 person-months (d) 91 person-months (e) 38 person-months

<details><summary>Solution</summary>

**Answer: (d)**
E = 2.4 × 32^1.05 ≈ 2.4 × 38.05 ≈ 91.3 PM. The development time is D = 2.5 × E^0.38 ≈ 13.9 months.

How each wrong option arises:
- (a) uses a linear formula: 2.4 × 32.
- (b) uses the semi-detached constants (3.0, 1.12).
- (c) uses the embedded constants (3.6, 1.20).
- (e) drops the coefficient a.

**Concept:** Basic COCOMO constants:
| Mode | a | b | c | d |
|---|---|---|---|---|
| Organic | 2.4 | 1.05 | 2.5 | 0.38 |
| Semi-detached | 3.0 | 1.12 | 2.5 | 0.35 |
| Embedded | 3.6 | 1.20 | 2.5 | 0.32 |

Effort is E = a·KLOCᵇ and development time is D = c·Eᵈ.
</details>

### Q5. A system has the following function counts, all of average complexity:
- 10 external inputs (EI)
- 8 external outputs (EO)
- 6 external inquiries (EQ)
- 4 internal logical files (ILF)
- 2 external interface files (EIF)

The 14 general system characteristics total 42. What is the adjusted function point count?
(a) 158 (b) 169 (c) 148 (d) 179 (e) 103

<details><summary>Solution</summary>

**Answer: (b)**
Average weights: EI = 4, EO = 5, EQ = 4, ILF = 10, EIF = 7.
- UFP = 40 + 40 + 24 + 40 + 14 = 158.
- VAF = 0.65 + 0.01 × 42 = 1.07.
- FP = 158 × 1.07 ≈ 169.06.

Option (a) is the unadjusted count.
**Concept:** FP = UFP × (0.65 + 0.01 × ΣFᵢ), where each Fᵢ is rated 0 to 5. The VAF therefore ranges from 0.65 to 1.35.
</details>

### Q6. A module named `StartupTasks` opens the log file, loads configuration, warms the cache and resets counters. These tasks are unrelated except that they all run at system start. What type of cohesion does the module have?
(a) Logical (b) Coincidental (c) Procedural (d) Communicational (e) Temporal

<details><summary>Solution</summary>

**Answer: (e)**
The elements are grouped only because they run at the same time, which is temporal cohesion.
- Logical cohesion (a) means similar kinds of operations are grouped and one is selected by a flag.
- Coincidental cohesion (b) means there is no relationship at all.

**Concept:** Cohesion from best to worst: functional > sequential > communicational > procedural > temporal > logical > coincidental.
</details>

### Q7. Module A passes a Boolean `isRetailCustomer` to module B, and B uses it to choose which internal logic to run. What type of coupling is this?
(a) Data (b) Stamp (c) Content (d) Control (e) Common

<details><summary>Solution</summary>

**Answer: (d)**
Passing a flag that steers the callee's internal logic is control coupling. Data coupling (a) passes only the elementary data the callee needs, not a flag that tells it how to behave. Stamp coupling (b) passes a whole data structure when only part of it is used.
**Concept:** Coupling from best (lowest) to worst: data < stamp < control < external < common < content. Good design aims for high cohesion and low coupling.
</details>

### Q8. A large, high-budget core-banking replacement has unclear and evolving requirements and significant technical risk. The team wants explicit risk analysis and a prototype in every iteration. Which model fits best?
(a) Waterfall (b) Spiral (c) RAD (d) Big-bang (e) V-model

<details><summary>Solution</summary>

**Answer: (b)**
Boehm's spiral model is risk-driven. Each loop has four quadrants:
1. Determine objectives.
2. Identify and resolve risks, often by prototyping.
3. Develop and test.
4. Plan the next iteration.

The waterfall and V-models (a, e) need stable requirements upfront. RAD (c) suits small, modular systems with strong user involvement and short deadlines.
**Concept:** Spiral = iterative + risk analysis. It is sometimes called a "meta-model" because it can contain the other models.
</details>

### Q9. Which V-model pairing of a development phase with its test level is correct?
(a) User requirements analysis ↔ acceptance testing (b) Coding ↔ integration testing (c) Requirements analysis ↔ unit testing (d) Detailed module design ↔ system testing (e) Architectural design ↔ acceptance testing

<details><summary>Solution</summary>

**Answer: (a)**
The left arm of the V is paired with the right arm, top to bottom:
- Requirements ↔ acceptance testing.
- System specification ↔ system testing.
- Architectural or high-level design ↔ integration testing.
- Module or low-level design ↔ unit testing.

Coding sits at the bottom of the V. Options (b) to (e) shift the pairs by one or more levels.
**Concept:** In the V-model, test planning for each level starts during the matching development phase, which is verification paired with validation.
</details>

### Q10. Under the Scrum Guide (2020), who is accountable for ordering the Product Backlog?
(a) Scrum Master (b) Developers (c) Product Owner (d) Project Manager (e) Stakeholders, by vote

<details><summary>Solution</summary>

**Answer: (c)**
The Product Owner is accountable for maximising the product's value and for managing the Product Backlog, including its ordering. The Scrum Master (a) is accountable for the team's effectiveness and for Scrum adoption, and serves as a coach and facilitator. Scrum defines no "Project Manager" role.
**Concept:** Scrum has three accountabilities: Product Owner, Scrum Master and Developers. The Developers own the Sprint Backlog.
</details>

### Q11. Which of these is NOT an event defined in the Scrum Guide?
(a) Sprint Review (b) Sprint Retrospective (c) Daily Scrum (d) Sprint Planning (e) Hardening Sprint

<details><summary>Solution</summary>

**Answer: (e)**
The Scrum events are:
- The Sprint itself, which lasts one month or less.
- Sprint Planning.
- The Daily Scrum, time-boxed to 15 minutes.
- Sprint Review.
- Sprint Retrospective.

A "hardening sprint" is a team practice and an anti-pattern, not a Scrum event. Product Backlog refinement is an ongoing activity, not a formal event.
**Concept:** There are 5 events, 3 artifacts (Product Backlog, Sprint Backlog, Increment) and 3 commitments (Product Goal, Sprint Goal, Definition of Done).
</details>

### Q12. Which statement about the Agile Manifesto (2001) is correct?
(a) It has 12 values and 4 principles. (b) It values comprehensive documentation over working software. (c) It values following a plan over responding to change. (d) It has 4 values and 12 principles, and it treats working software as the primary measure of progress. (e) It says the items on the right, such as processes, tools and documentation, have no value.

<details><summary>Solution</summary>

**Answer: (d)**
The four values are:
- Individuals and interactions over processes and tools.
- Working software over comprehensive documentation.
- Customer collaboration over contract negotiation.
- Responding to change over following a plan.

Options (b) and (c) reverse two of these values. Option (e) is false because the Manifesto says the items on the right still have value; the items on the left are simply valued more.
**Concept:** 4 values and 12 principles. One principle is "Working software is the primary measure of progress".
</details>

### Q13. Which of these is a functional requirement for a loan-origination system?
(a) 95% of balance enquiries must respond within 2 seconds (b) The system must be available 99.9% of the time each month (c) The system shall generate a sanction letter in PDF format once a loan is approved (d) Passwords must be stored with a salted, slow hash (e) The application must run on both Linux and Windows servers

<details><summary>Solution</summary>

**Answer: (c)**
A functional requirement states what the system does: a behaviour or service. The other options are non-functional requirements, which are quality attributes:
- (a) Performance.
- (b) Availability.
- (d) Security.
- (e) Portability.

**Concept:** Functional = what the system does. Non-functional = how well it does it. Requirements engineering covers elicitation, analysis, specification (the SRS, IEEE 830 / ISO/IEC/IEEE 29148), validation and management.
</details>

### Q14. Which statement about integration testing is correct?
(a) Top-down integration uses stubs in place of lower-level modules not yet integrated; bottom-up integration uses drivers in place of higher-level callers. (b) Top-down integration uses drivers in place of lower-level modules. (c) Bottom-up integration needs stubs for the main control module. (d) Big-bang integration makes faults easy to localise. (e) Sandwich integration needs neither stubs nor drivers.

<details><summary>Solution</summary>

**Answer: (a)**
- A **stub** is a dummy callee and a **driver** is a dummy caller.
- Top-down integration starts from the main module, so the missing lower modules are replaced by stubs.
- Bottom-up integration starts from the leaves, so drivers call them.
- Sandwich (hybrid) integration needs both.
- Big-bang integration makes fault localisation hard.

**Concept:** Stub = called program (used in top-down). Driver = calling program (used in bottom-up).
</details>

### Q15. Which statement about white-box coverage criteria is correct?
(a) 100% statement coverage guarantees 100% branch coverage. (b) 100% branch (decision) coverage guarantees 100% statement coverage. (c) 100% path coverage is always feasible for programs that contain loops. (d) Branch coverage and condition coverage are always identical. (e) Statement coverage is a black-box metric.

<details><summary>Solution</summary>

**Answer: (b)**
Executing both outcomes of every decision necessarily executes every statement, so branch coverage subsumes statement coverage. The reverse fails: `if (x > 0) y = 1;` reaches 100% statement coverage with one test where x > 0, but the false branch is never taken. Path coverage is usually infeasible with loops because the number of paths can be unbounded.
**Concept:** Strength ordering: path ⊇ MC/DC ⊇ branch/condition ⊇ branch ⊇ statement.
</details>

### Q16. A payment switch has an MTTF of 480 hours and an MTTR of 20 hours. What is its steady-state availability?
(a) 4.0% (b) 95.8% (c) 96.0% (d) 97.9% (e) 99.0%

<details><summary>Solution</summary>

**Answer: (c)**
- Availability = MTTF / (MTTF + MTTR) = 480 / 500 = 0.96.
- MTBF = MTTF + MTTR = 500 h.

Option (b) incorrectly computes (MTTF − MTTR) / MTTF, and option (a) is the unavailability.
**Concept:** Availability = MTTF / MTBF. For an exponential (constant failure rate λ) model, reliability is R(t) = e^(−λt) and MTTF = 1/λ.
</details>

### Q17. A bank upgrades its runtime from Java 11 to Java 21 and moves to a newer database version. The loan module is changed only so that it keeps working on the new platform, with no new features. What type of maintenance is this?
(a) Corrective (b) Perfective (c) Preventive (d) Reverse engineering (e) Adaptive

<details><summary>Solution</summary>

**Answer: (e)**
Adaptive maintenance changes software to fit a changed environment, such as a new OS, platform, regulation or interface.
- Corrective maintenance fixes faults.
- Perfective maintenance adds features or improves performance.
- Preventive maintenance refactors code to reduce future problems.

**Concept:** ISO/IEC 14764 defines four maintenance types: corrective, adaptive, perfective and preventive. Perfective maintenance usually takes the largest share of effort.
</details>

### Q18. Which statement correctly separates continuous delivery from continuous deployment?
(a) Continuous delivery keeps every change in a releasable state, but releasing to production is a manual business decision. Continuous deployment releases to production automatically every change that passes the pipeline. (b) Continuous integration means deploying every commit to production. (c) Continuous deployment needs a manual approval gate before each production release. (d) Both skip automated tests to speed up delivery. (e) Continuous delivery is used only with the waterfall model.

<details><summary>Solution</summary>

**Answer: (a)**
- CI = merging frequently, with an automated build and tests on every commit.
- Continuous delivery = always deployable, with a manual push to production.
- Continuous deployment = automatic push to production, with no human gate.

Option (c) describes continuous delivery, not continuous deployment.
**Concept:** A typical CI/CD pipeline runs build → unit tests → static analysis → package (for example, a Docker image) → deploy to staging → integration/acceptance tests → production. It is often paired with blue-green or canary releases.
</details>

### Q19. Which of these is NOT a UML structural diagram?
(a) Class diagram (b) Component diagram (c) Deployment diagram (d) Object diagram (e) Activity diagram

<details><summary>Solution</summary>

**Answer: (e)**
An activity diagram is a behavioural diagram, similar to a flowchart that can show parallel flows.
- Structural diagrams: class, object, component, deployment, package, composite structure and profile.
- Behavioural diagrams: use case, activity and state machine, plus the interaction diagrams (sequence, communication, timing and interaction overview).

**Concept:** UML 2.x has 14 diagrams: 7 structural and 7 behavioural, with the 4 interaction diagrams counted among the behavioural ones.
</details>

### Q20. A `LoanApplication` owns its `Document` objects. A document cannot exist without its application, and deleting the application deletes its documents. Which UML relationship models this?
(a) Association (b) Aggregation (hollow diamond) (c) Generalisation (hollow triangle) (d) Composition (filled diamond at the `LoanApplication` end) (e) Dependency (dashed arrow)

<details><summary>Solution</summary>

**Answer: (d)**
Composition is a strong "whole–part" relationship in which the parts share the whole's lifetime. It is drawn with a filled diamond at the whole's end. Aggregation (b) is a weak whole–part relationship in which the parts can exist independently, such as a `Department` and its `Employee` objects.
**Concept:** In descending order of strength: composition > aggregation > association > dependency. Generalisation ("is-a") is inheritance.
</details>

---

## Answer key

| Q | Ans | Q | Ans | Q | Ans | Q | Ans |
|---|---|---|---|---|---|---|---|
| 1 | c | 6 | e | 11 | e | 16 | c |
| 2 | a | 7 | d | 12 | d | 17 | e |
| 3 | b | 8 | b | 13 | c | 18 | a |
| 4 | d | 9 | a | 14 | a | 19 | e |
| 5 | b | 10 | c | 15 | b | 20 | d |
