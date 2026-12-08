# Answers 03: Emerging and Business IT

> AI/ML · NLP · Big Data · Data Warehousing · Microservices · REST APIs · IoT · Blockchain/TReDS · MIS/DSS · UPI and Account Aggregator
> 10 questions: **5 × 15 marks** (Q1, Q3, Q4, Q5, Q10) and **5 × 10 marks** (Q2, Q6, Q7, Q8, Q9).
> Regulatory and ecosystem specifics are marked **(verify latest)**. Confirm them on official RBI, NPCI, Sahamati, SIDBI and RXIL sources. Back to [README](README.md).

---

### Q1. How can AI/ML be used for credit scoring of MSMEs? Discuss the data, models, bias and explainability. (15 marks)
**Plan (2 min):**
- The problem: MSMEs are often "thin-file" (little credit history), so traditional scorecards fall short.
- Data sources: bureau, GST, bank statements via AA, UPI flows, financials, alternative data.
- ML pipeline diagram; models (logistic regression, tree ensembles); evaluation metrics.
- Bias and fairness; explainability (SHAP/LIME, reason codes); model governance.
- Advantages, limitations, conclusion.

<details><summary>Model answer</summary>

#### Introduction
**Credit scoring** estimates the **probability of default (PD)** of a borrower. Many MSMEs have limited formal credit history and audited financials, so traditional, collateral-heavy assessment excludes them. **AI/ML models** use richer, often real-time data to assess **cash-flow-based creditworthiness**. This supports faster, more inclusive lending, which matches SIDBI's mandate of promoting MSME credit.

#### Data sources
| Category | Examples |
|---|---|
| Bureau data | Repayment history, enquiries, existing exposure (commercial and consumer bureaus) |
| Transaction data | Bank statements (obtained with consent through the **account aggregator**), cheque bounces, inflow regularity |
| Tax and business data | GST returns (turnover trends, buyer concentration), e-invoices, Udyam registration |
| Digital payments | UPI/POS collections, marketplace sales |
| Financial statements | Ratios: leverage, current ratio, DSCR |
| Alternative data | Utility payments, e-way bills, IoT/telematics (with consent) |

#### ML pipeline
```
[Data ingestion: AA, GST, bureau APIs] → [Cleaning, feature engineering (e.g., 6-month avg inflow,
 GST growth, bounce ratio)] → [Train/validate/test split, out-of-time test] → [Model training]
 → [Evaluation & fairness checks] → [Model risk approval] → [Deploy as scoring API]
 → [Monitoring: drift, performance, overrides] → retrain
```

#### Models
- **Logistic regression scorecard:** interpretable and the regulatory favourite; uses WoE/IV binning.
- **Decision trees, Random Forest, Gradient Boosting (XGBoost/LightGBM):** higher accuracy on tabular data and capture non-linear relationships.
- **Neural networks:** for large and alternative data; harder to explain.
- **Anomaly detection** to flag fraud or synthetic applications.
- The output is a PD, which maps to a risk grade, which drives the decision, limit and pricing. Use it together with **policy rules** (KYC, exposure limits).

**Evaluation:**
- Discrimination: **AUC-ROC, Gini, KS statistic**.
- Precision and recall at the cut-off.
- Calibration of the PD.
- Stability over time (PSI).

#### Bias and fairness
- **Sources:** historical lending bias in the training labels; unrepresentative samples (for example, few women-led or rural MSMEs); **proxy variables** (a PIN code acting as a proxy for community or region).
- **Mitigation:** exclude protected attributes and test their proxies; measure fairness metrics (approval-rate parity, equal opportunity) across segments; rebalance or reweight the data; review rejected-applicant samples (reject inference); human review of borderline cases.

#### Explainability
- Credit decisions must be explainable to customers, auditors and regulators.
- **Global explainability:** feature importance; partial dependence plots.
- **Local explainability:** **SHAP** values or **LIME** for each applicant, converted into **reason codes** (for example, "high cheque-bounce ratio", "declining GST turnover").
- Prefer an interpretable model, or a "champion-challenger" setup with an explainable surrogate.

#### Governance
- A board-approved **model risk management** policy.
- Independent validation, documentation, versioning, audit trails and periodic back-testing.
- Consent-based data use (DPDP Act; verify latest) and adherence to RBI digital-lending norms (verify latest).

#### Advantages
- Faster turnaround (minutes instead of weeks); credit for thin-file MSMEs; consistent decisions.
- Early-warning signals from continuous monitoring after disbursement.

#### Limitations
- Data quality and availability; model drift during economic shocks.
- Black-box risk; privacy concerns; manipulation of alternative data; heavy dependence on data-sharing infrastructure.

#### Conclusion
AI/ML can make MSME lending **faster and more inclusive**, provided models are **fair, explainable, monitored and governed**, with human judgment for edge cases.

**Examiner keywords:** probability of default, thin-file, cash-flow-based lending, account aggregator, GST data, feature engineering, logistic regression, scorecard, gradient boosting, AUC, Gini, KS, PSI, model drift, bias, fairness, proxy variable, explainability, SHAP, LIME, reason codes, model risk management, consent.
</details>

---

### Q2. Explain how NLP-based chatbots can be used in banking. Describe their architecture and risks. (10 marks)
**Plan (2 min):**
- Define NLP and chatbots (rule-based, ML/NLU, LLM-based).
- Architecture diagram: channel → NLU (intent, entities) → dialogue manager → backend APIs → NLG.
- Banking use cases (balance, loan status, FAQs, grievances, multilingual).
- Risks: privacy, hallucination, security; mitigations (RAG, guardrails, human handoff).

<details><summary>Model answer</summary>

#### Definition
**Natural Language Processing (NLP)** enables computers to understand and generate human language. A **chatbot** is a conversational agent that uses NLP to interact through text or voice. Types:
- **Rule-based:** decision trees.
- **ML/NLU-based:** intent classification.
- **LLM-based (generative):** often grounded through **Retrieval-Augmented Generation (RAG)** on the bank's own documents.

#### Architecture
```
[User: web / app / WhatsApp / IVR voice]
        │ (speech-to-text for voice)
[NLU] → intent ("loan_status"), entities (application ID, date), language detection
        │
[Dialogue manager] → context/state, authentication check, business rules
        │                     │
[Knowledge base / RAG]   [Backend APIs: CBS, LOS, CRM via API gateway]
        │
[NLG / response templates] → reply (text-to-speech for voice)
        │
[Escalation to human agent]   +   [Logging, analytics, feedback loop]
```
**NLP tasks involved:** tokenization, intent classification, named-entity recognition, sentiment analysis, language translation.

#### Banking use cases
- 24×7 FAQs: interest rates, scheme eligibility (for example, MSME loan schemes), documents needed.
- After authentication: balance, mini-statement, **loan application status**, EMI due date, card blocking.
- Lead generation and pre-qualification for MSME loans.
- **Grievance registration** and complaint classification, with sentiment-based prioritization.
- **Multilingual** support in Indian languages for inclusion.
- Internal assistants that help staff search policies and circulars.

#### Risks and mitigations
| Risk | Mitigation |
|---|---|
| Privacy and data leakage | Mask PII; process data within approved infrastructure; DPDP-compliant consent (verify latest) |
| Hallucination or wrong advice | RAG on approved content; guardrails; refuse out-of-scope questions; citations |
| Social engineering and prompt injection | Strong authentication before account data; input filtering; no direct transaction rights for the model |
| Misunderstood intent | Confidence thresholds; clarifying questions; **human handoff** |
| Bias or offensive output | Content filters; testing; monitoring |
| Regulatory and audit gaps | Conversation logs, audit trails, periodic review |

#### Advantages
Lower cost per query, 24×7 availability, scalability, consistency, and insights from conversation analytics.

#### Conclusion
NLP chatbots improve service and inclusion when **grounded, secured and backed by human escalation**.

**Examiner keywords:** NLP, NLU, NLG, intent classification, entity extraction, dialogue manager, LLM, RAG, sentiment analysis, multilingual, omnichannel, human handoff, hallucination, prompt injection, PII masking, guardrails.
</details>

---

### Q3. Describe a big-data architecture for a bank. Compare Hadoop and Spark. (15 marks)
**Plan (2 min):**
- Define big data: the 5 Vs (volume, velocity, variety, veracity, value).
- Layered architecture: sources → ingestion (Kafka) → storage (data lake/HDFS/object store) → processing (batch/stream) → serving → consumers (diagram); Lambda vs Kappa.
- Hadoop ecosystem (HDFS, YARN, MapReduce, Hive) vs Spark (in-memory, RDD/DataFrame, streaming, MLlib); table.
- Banking use cases: fraud, 360° customer view, AML.
- Challenges; conclusion.

<details><summary>Model answer</summary>

#### Definition
**Big data** refers to datasets whose **volume, velocity and variety** exceed the capability of traditional RDBMS tools, with **veracity** (data quality) and **value** as further dimensions. Banks generate it through transactions, digital channels, logs, call-centre text, market feeds and alternative data.

#### Reference architecture
```
SOURCES            INGESTION              STORAGE                  PROCESSING              SERVING / CONSUMERS
CBS, cards, UPI ─┐  Batch: Sqoop/ETL,    Data lake (HDFS or       Batch: Spark / Hive     Data warehouse / marts
LOS, CRM        ─┼─> CDC tools           object storage)          Stream: Spark Structured  Dashboards (BI)
Web/app logs    ─┤   Stream: Kafka  ──>  raw → cleansed → curated  Streaming / Flink        ML models (fraud, credit)
Bureau, GST, AA ─┘                       (Parquet/ORC)            ML: Spark MLlib          APIs, alerts, reports
                       ↑_________ Governance: catalog, lineage, data quality, security, masking _________↑
```
**Patterns:**
- **Lambda architecture:** a batch layer for accuracy and completeness, plus a speed (stream) layer for low latency, merged in a serving layer.
- **Kappa architecture:** everything is treated as a stream, and history is replayed from Kafka. Simpler, with one code path.
- **Lakehouse:** data-lake storage with warehouse-like ACID tables (open table formats).

#### Hadoop ecosystem
- **HDFS:** distributed file system; blocks replicated (by default 3 replicas) across commodity nodes; NameNode plus DataNodes.
- **YARN:** cluster resource management and scheduling.
- **MapReduce:** a batch programming model (map → shuffle/sort → reduce) that writes intermediate results to disk.
- **Ecosystem:** Hive (SQL on Hadoop), HBase (NoSQL), Sqoop, Oozie, ZooKeeper.

#### Apache Spark
- A unified, **in-memory** distributed processing engine with APIs in Scala, Java, Python and SQL.
- Abstractions: **RDDs, DataFrames and Datasets**; a DAG scheduler with lazy evaluation.
- Libraries: **Spark SQL, Structured Streaming, MLlib, GraphX**.
- Runs on YARN, Kubernetes or standalone, and reads HDFS, object stores, Kafka and JDBC sources.

#### Hadoop (MapReduce) vs Spark
| Basis | Hadoop MapReduce | Spark |
|---|---|---|
| Processing | Disk-based between stages | In-memory (spills to disk when needed) |
| Speed | Slower, especially for iterative jobs | Much faster for iterative and interactive workloads |
| Workloads | Batch only | Batch, streaming, SQL, ML, graph |
| Ease of use | Verbose Java map/reduce code | High-level APIs; Python/SQL |
| Fault tolerance | Re-execution plus HDFS replication | RDD lineage (recompute lost partitions) and checkpoints |
| Cost | Cheap disks | Needs more RAM |
| Storage | HDFS is part of Hadoop | No storage layer of its own; uses HDFS, object stores and others |

They are **complementary**: Spark often runs on YARN over HDFS. Spark has largely replaced MapReduce as the processing engine.

#### Banking use cases
- **Real-time fraud detection:** card and UPI events flow into Kafka, then Spark Streaming or Flink applies features and an ML model, and alerts are raised within seconds.
- **AML:** network and graph analysis of fund flows across accounts.
- **Customer 360 and cross-selling** (for example, offering working-capital loans to MSMEs with growing UPI collections).
- **Regulatory reporting** and stress testing on full portfolios; log analytics for security (SIEM data lakes).

**Practical note:** the Kafka layer is the natural ingestion backbone. Topics partitioned by account ID preserve per-account ordering, and the retention period allows reprocessing after a model change.

#### Challenges
- Data quality and governance; skills gaps; cluster cost.
- Security and privacy: masking, encryption, access control under the DPDP Act (verify latest).
- The small-files problem; keeping streaming and batch results consistent.

#### Conclusion
A modern bank big-data platform uses **Kafka for ingestion, a governed data lake or lakehouse for storage and Spark for unified batch and stream processing**, feeding analytics, ML and regulatory reporting.

**Examiner keywords:** 5 Vs, data lake, lakehouse, ingestion, Kafka, HDFS, NameNode, DataNode, replication, YARN, MapReduce, Hive, Spark, RDD, DataFrame, DAG, in-memory, Structured Streaming, MLlib, Lambda architecture, Kappa architecture, data governance, lineage, fraud detection.
</details>

---

### Q4. Design a data warehouse for MSME loan portfolio analysis using a star schema. Identify the fact table, dimensions and typical queries. (15 marks)
**Plan (2 min):**
- Define a DW (Inmon's characteristics) and OLTP vs OLAP.
- Choose the grain: one row per loan per month (periodic snapshot), plus a disbursement/repayment transaction fact.
- Star diagram: FACT_LOAN_MONTHLY + DIM_DATE, BORROWER, PRODUCT, BRANCH, INDUSTRY, ASSET_CLASS, SCHEME.
- Measures (additive vs semi-additive); SCD Type 2; ETL flow.
- OLAP operations, a sample SQL query, star vs snowflake, conclusion.

<details><summary>Model answer</summary>

#### Definition
A **data warehouse (DW)** is a **subject-oriented, integrated, time-variant and non-volatile** collection of data that supports management decision-making (Inmon). It is separate from OLTP systems (LOS, CBS) and optimized for **analytical (OLAP)** queries.

#### Business questions
- Outstanding portfolio and NPA ratio by state, industry and product, month on month.
- SMA/NPA migration trends; scheme-wise disbursement; branch performance; concentration risk.

#### Grain
**Grain:** one row per loan account per month-end. This is a periodic snapshot fact. A second transaction-grain fact (FACT_LOAN_TXN) can hold individual disbursements and repayments.

#### Star schema
```
                          DIM_DATE
                  (date_key, day, month, quarter, FY, year)
                                │
   DIM_BORROWER ────────┐       │       ┌──────── DIM_PRODUCT
 (borrower_key, name,   │       │       │  (product_key, product_type: term loan /
  PAN (masked), Udyam   │       │       │   working capital / refinance, tenure band)
  category: micro/small/│       │       │
  medium, constitution, │  ┌───────────────────────────┐
  SCD2: valid_from/to)  └──│   FACT_LOAN_MONTHLY        │──── DIM_BRANCH
                           │ date_key (FK)              │   (branch_key, branch, region, state, zone)
   DIM_INDUSTRY ───────────│ borrower_key (FK)          │
 (industry_key, NIC code,  │ product_key (FK)           │──── DIM_ASSET_CLASS
  sector, sub-sector)      │ branch_key (FK)            │   (asset_class_key: standard, SMA-0/1/2,
                           │ industry_key (FK)          │    sub-standard, doubtful, loss)
   DIM_SCHEME ─────────────│ asset_class_key (FK)       │
 (scheme_key, scheme name, │ scheme_key (FK)            │
  guarantee cover Y/N)     │ ── measures ──             │
                           │ sanctioned_amt, disbursed_amt_month, outstanding_principal,
                           │ overdue_amt, days_past_due, interest_accrued, provision_amt,
                           │ collateral_value, loan_count (=1)
                           └───────────────────────────┘
```

#### Measures
- **Additive:** `disbursed_amt_month`, `interest_accrued`. These can be summed across all dimensions.
- **Semi-additive:** `outstanding_principal`. It can be summed across borrowers and branches, but **not across time**; use the month-end value or an average.
- **Non-additive:** ratios such as the NPA percentage. Compute them from additive parts (NPA outstanding ÷ total outstanding).

#### Design points
- **Surrogate keys** in dimensions, independent of source-system IDs.
- **SCD Type 2** on DIM_BORROWER and DIM_BRANCH keeps history, for example when an MSME moves from micro to small or a branch is re-mapped to another region.
- **Conformed dimensions** (date, branch, borrower) are shared with other marts (deposits, recovery).
- Mask or tokenize PII; role-based access.
- Partition the fact table by `date_key`; use bitmap or columnar indexes.

#### ETL / ELT
```
[LOS] [CBS] [CRM] [Bureau] ──extract──> [Staging] ──transform: cleanse, dedupe, map codes,
 derive DPD & asset class, lookup surrogate keys──> [DW star schema] ──> [Data marts / OLAP cubes] ──> [BI dashboards]
```
Batch at month-end, with daily incremental loads through CDC if needed. Data-quality checks: reconcile the totals with the general ledger.

#### OLAP operations
- **Roll-up:** branch → region → state.
- **Drill-down:** state → branch → borrower.
- **Slice:** FY 2025-26 only.
- **Dice:** micro enterprises + term loans + Maharashtra.
- **Pivot:** product vs quarter.

#### Sample query: NPA ratio by state for the latest month
```sql
SELECT b.state,
       SUM(CASE WHEN a.is_npa = 'Y' THEN f.outstanding_principal ELSE 0 END)
         / NULLIF(SUM(f.outstanding_principal), 0) * 100 AS npa_pct
FROM fact_loan_monthly f
JOIN dim_branch b       ON f.branch_key = b.branch_key
JOIN dim_asset_class a  ON f.asset_class_key = a.asset_class_key
JOIN dim_date d         ON f.date_key = d.date_key
WHERE d.month_end_date = DATE '2026-11-30'
GROUP BY b.state
ORDER BY npa_pct DESC;
```

#### Star vs snowflake
| Star | Snowflake |
|---|---|
| Denormalized dimensions; fewer joins; faster, simpler queries | Normalized dimensions (e.g., branch → region → state tables); less redundancy; more joins |
| Preferred for BI performance | Used when dimensions are very large or shared hierarchies are needed |

#### Advantages
- A single version of truth for management, regulators and MIS.
- Fast analysis; history for trend and migration analysis.

#### Limitations
- ETL complexity and data latency (usually T+1).
- Governance effort. A lakehouse can complement it for unstructured data.

#### Conclusion
A star schema with a **monthly loan snapshot fact** and **conformed, SCD-managed dimensions** gives SIDBI-style management fast, reliable insight into MSME portfolio quality and growth.

**Examiner keywords:** subject-oriented, integrated, time-variant, non-volatile, OLAP, grain, fact table, dimension table, star schema, snowflake schema, surrogate key, SCD Type 2, conformed dimension, additive, semi-additive measure, ETL, staging, data mart, roll-up, drill-down, slice, dice, pivot.
</details>

---

### Q5. Compare monolithic and microservices architectures. Design a microservices-based lending platform using event-driven communication. (15 marks)
**Plan (2 min):**
- Definitions with a diagram for each; comparison table.
- Service decomposition for lending by bounded context (application, KYC, bureau, scoring, sanction, document, disbursement, repayment, notification).
- Kafka event flow; saga for distributed transactions; outbox; idempotency; DLQ.
- Platform concerns: API gateway, discovery, config, observability, CI/CD, containers.
- When a monolith or modular monolith is better; strangler-fig migration; conclusion.

<details><summary>Model answer</summary>

#### Definitions
- **Monolith:** a single deployable unit containing all modules (UI, business logic, data access), usually sharing one database.
- **Microservices:** an application built as a suite of **small, independently deployable services**. Each owns a **business capability and its own data**, and services communicate over APIs or events.

```
MONOLITH                               MICROSERVICES
┌───────────────────────────┐           [API Gateway]
│ UI | Application | KYC |  │           /     |      \
│ Scoring | Disbursement |  │   [Application] [KYC] [Scoring] ...
│ Repayment | Notification  │        │DB       │DB     │DB      (database per service)
└────────────┬──────────────┘         \_______ Kafka event bus _______/
         [Single DB]
```

#### Comparison
| Basis | Monolith | Microservices |
|---|---|---|
| Deployment | Whole application redeployed | Each service independently |
| Scaling | Scale everything together | Scale only the hot service (e.g., scoring) |
| Technology | One stack | Polyglot is possible |
| Fault isolation | One bug can bring down everything | Failures contained (with circuit breakers) |
| Data | Shared DB; easy ACID | DB per service; eventual consistency |
| Complexity | Simple to build, test and debug at first | Distributed-systems complexity: network, tracing, DevOps |
| Team fit | Small team, early stage | Multiple autonomous teams |

#### Lending platform design
**Services (bounded contexts):**
1. **Application service:** captures the MSME loan application (REST).
2. **KYC service:** PAN, Udyam and CKYC checks.
3. **Bureau service:** pulls the commercial and consumer bureau reports.
4. **Data service:** fetches bank statements through the account aggregator and GST data.
5. **Scoring service:** rules plus the ML model.
6. **Sanction/underwriting service:** maker-checker workflow and the sanction letter.
7. **Document service:** e-sign, storage.
8. **Disbursement service:** integrates with CBS and payment rails.
9. **Repayment/collection service.**
10. **Notification service:** SMS, email, app.
11. **Audit service:** consumes all events into an immutable log.

**Event flow (Kafka, choreography-based saga):**
```
Application ──> topic: loan.application.submitted
   ├─> KYC ──> kyc.verified / kyc.failed
   ├─> Bureau + AA/GST data ──> applicant.data.collected
   └─> Notification ("application received")
Scoring (consumes kyc.verified + data.collected) ──> loan.score.computed
Sanction ──> loan.sanctioned ──> Document (e-sign) ──> loan.agreement.signed
Disbursement ──> loan.disbursed | loan.disbursement.failed ──> compensating: sanction.reversed
Every event ──> Audit service, Data lake (analytics)
```

#### Key design patterns
- **Saga:** the business transaction spans services without a 2PC lock. Each step publishes an event, and failures trigger **compensating actions**. An orchestrated saga (a central workflow service) suits complex lending flows that need visibility.
- **Transactional outbox:** write the DB change and the event to an outbox table in one local transaction; a relay or CDC process publishes it to Kafka. This prevents "DB updated but event lost".
- **Idempotent consumers:** deduplicate on event ID or application ID, so a redelivered `loan.sanctioned` never causes a double disbursement.
- **Partitioning** by `applicationId` preserves per-application ordering; **consumer groups** scale horizontally.
- **Dead-letter topics** and retries with backoff; a **schema registry** (Avro/JSON Schema) for contract evolution.
- **CQRS** for read-heavy dashboards (application status views).

#### Platform concerns
- **API gateway:** OAuth2/JWT, rate limiting, routing.
- **Service discovery** and central configuration.
- **Resilience:** circuit breakers, timeouts and bulkheads (e.g., Resilience4j) around bureau and AA calls.
- **Observability:** centralized logs, metrics and **distributed tracing** with correlation IDs.
- **Containers:** Docker on Kubernetes/Rancher, with autoscaling of the scoring service at peak.
- **CI/CD per service:** tests, security scans, image build, staged rollout (blue-green/canary).
- **Security:** mTLS between services; secrets in a vault.

**Practical note (experience):** in production Spring Boot + Kafka systems, common incident sources are duplicate or out-of-order messages and slow downstream APIs. Idempotency keys, partition keys, DLQs and circuit breakers address exactly these issues.

#### When not to use microservices
- A small team, an unclear domain or low scale: start with a **modular monolith** (clear module boundaries, one deployment).
- To migrate, use the **strangler-fig pattern**: carve out services gradually behind the gateway.

#### Conclusion
For a lending platform with variable load, many integrations and frequent changes, **event-driven microservices on Kafka** give scalability, resilience and agility. They need disciplined patterns (saga, outbox, idempotency) and mature DevOps to manage the added complexity.

**Examiner keywords:** monolith, microservices, bounded context, database per service, independent deployment, API gateway, event-driven architecture, Kafka, topic, partition, consumer group, saga, choreography, orchestration, compensating transaction, transactional outbox, idempotency, dead-letter queue, schema registry, CQRS, circuit breaker, distributed tracing, containers, CI/CD, strangler fig, modular monolith.
</details>

---

### Q6. Design a RESTful API for a loan application service. Explain REST principles, endpoints, status codes and best practices. (10 marks)
**Plan (2 min):**
- REST constraints: client-server, stateless, cacheable, uniform interface, layered system.
- Resource model and endpoint table with HTTP methods.
- Sample request and response; status codes.
- Best practices: versioning, pagination, idempotency key, ETag, validation errors, security, OpenAPI.

<details><summary>Model answer</summary>

#### REST principles
**REST (Representational State Transfer)** is an architectural style built on resources identified by URIs and manipulated through standard HTTP methods. Its constraints are:
- **Client-server** separation.
- **Statelessness:** each request carries its own authentication and context.
- **Cacheability.**
- **Uniform interface:** resources, representations, self-descriptive messages, optionally HATEOAS.
- **Layered system.**
- Code on demand (optional).

#### Endpoints
| Method | URI | Purpose | Success code |
|---|---|---|---|
| POST | `/api/v1/loan-applications` | Create a draft application | 201 Created + `Location` header |
| GET | `/api/v1/loan-applications/{id}` | Fetch one application | 200 OK |
| GET | `/api/v1/loan-applications?status=SUBMITTED&page=0&size=20` | List and filter (paginated) | 200 OK |
| PATCH | `/api/v1/loan-applications/{id}` | Partially update a draft | 200 OK |
| POST | `/api/v1/loan-applications/{id}/documents` | Upload a document (multipart) | 201 Created |
| POST | `/api/v1/loan-applications/{id}/submission` | Submit for processing (asynchronous scoring) | 202 Accepted |
| GET | `/api/v1/loan-applications/{id}/status` | Track progress | 200 OK |
| DELETE | `/api/v1/loan-applications/{id}` | Withdraw a draft | 204 No Content |

Use nouns, plural names and kebab-case. Actions are modelled as sub-resources (`/submission`), not verbs such as `/submitLoan`.

#### Sample
```http
POST /api/v1/loan-applications
Authorization: Bearer <access-token>
Idempotency-Key: 7f3c9a1e-...
Content-Type: application/json

{ "udyamNumber": "UDYAM-XX-00-0000000", "productType": "TERM_LOAN",
  "amountRequested": 2500000, "tenureMonths": 60, "purpose": "Machinery purchase" }
```
```http
HTTP/1.1 201 Created
Location: /api/v1/loan-applications/LA-2026-000123

{ "applicationId": "LA-2026-000123", "status": "DRAFT", "createdAt": "2026-11-29T10:15:00+05:30" }
```

#### Error status codes
- **400** bad request (malformed input); **422** validation failure (or 400, by convention).
- **401** unauthenticated; **403** forbidden (not the owner).
- **404** not found.
- **409** conflict (application already submitted); **412** precondition failed (ETag mismatch).
- **429** too many requests.
- **500** server error; **503** a dependency is unavailable.

Use a consistent error body (RFC 9457 "problem details"): `type`, `title`, `status`, `detail`, plus field errors.

#### Best practices
- **Versioning** (`/v1` or a header); backward-compatible changes only within a version.
- **Idempotency-Key** on POSTs that create or move money; PUT and DELETE are idempotent by design.
- **Optimistic concurrency** with `ETag` / `If-Match`.
- **Pagination**, filtering and sorting; return only the needed fields; never expose internal IDs or PII unnecessarily.
- **Security:** HTTPS, OAuth2/JWT scopes, object-level authorization, input validation, rate limiting.
- **Documentation:** an **OpenAPI** specification and contract tests. Long-running steps return 202 and are polled through `/status` or pushed by webhook or event.

**Practical note:** in Spring Boot, use `@RestController` with `@Valid` DTOs, a `ResponseEntity.created(uri)` response, a global `@ControllerAdvice` for problem-details errors, and springdoc-openapi for the specification.

#### Conclusion
A well-designed REST API is **resource-oriented, stateless, secure, versioned and well documented**, which makes it easy for channels and partners to integrate.

**Examiner keywords:** REST, resource, URI, stateless, uniform interface, HATEOAS, GET, POST, PUT, PATCH, DELETE, idempotency, status codes, 201, 202, 409, 429, pagination, versioning, ETag, OpenAPI, problem details, OAuth2, JWT.
</details>

---

### Q7. Explain IoT architecture and discuss its applications in MSME financing. (10 marks)
**Plan (2 min):**
- Define IoT; layered architecture (perception, network, edge/processing, application) as a diagram; protocols (MQTT, CoAP, LoRaWAN, NB-IoT).
- MSME finance applications: collateral and asset monitoring, inventory and warehouse-receipt finance, usage-based lending, supply-chain visibility, insurance.
- Risks: security, privacy, cost, data integrity.
- Conclusion.

<details><summary>Model answer</summary>

#### Definition
The **Internet of Things (IoT)** is a network of physical devices (sensors, actuators, machines, vehicles) that **collect and exchange data over the Internet**, often with little human intervention, so that monitoring, analytics and automation can follow.

#### Architecture
```
[Perception layer]   sensors: GPS, temperature, RFID, energy meters, machine-hour counters
        │
[Network layer]      Wi-Fi, 4G/5G, NB-IoT, LoRaWAN; protocols MQTT / CoAP / HTTP
        │
[Edge / gateway]     local filtering, aggregation, buffering when offline
        │
[Cloud / platform]   device management, data ingestion (e.g., Kafka), storage, analytics/ML
        │
[Application layer]  lender dashboards, alerts, credit-monitoring APIs, insurer systems
            ↕ Security across all layers: device identity, encryption, firmware updates
```

#### Applications in MSME financing
1. **Collateral monitoring:** telematics on financed vehicles and machinery (GPS, engine hours) confirms that the asset exists and is in use, and helps recovery.
2. **Inventory and warehouse-receipt financing:** RFID or weight sensors and cameras in warehouses track pledged stock in real time, reducing the risk of fraud and double pledging.
3. **Cash-flow and usage-based lending:** machine utilisation or energy consumption indicates production levels. This is an alternative data signal for credit assessment and early-warning systems (with consent).
4. **Equipment-as-a-service and pay-per-use financing:** repayments are linked to usage measured by IoT meters.
5. **Agri and food MSMEs:** cold-chain temperature sensors reduce spoilage risk, which matters to lenders and insurers.
6. **Supply-chain finance:** IoT-tracked shipments trigger invoice financing when goods are delivered.
7. **Energy-efficiency and green loans:** smart meters verify energy savings (relevant to green-finance schemes).

#### Benefits
- Real-time **visibility of collateral**, lower monitoring cost and better risk pricing.
- Credit for asset-light or thin-file MSMEs using operational data.

#### Risks and limitations
- **Security:** weak device credentials, unpatched firmware and botnets. Use device certificates, encryption and secure OTA updates.
- **Privacy and consent:** DPDP Act obligations (verify latest).
- **Cost and connectivity** in remote areas; tampering with sensors; data accuracy and standardisation; integration with lender systems.

#### Conclusion
IoT turns physical assets into **continuously monitored, data-rich collateral**. It can widen and de-risk MSME credit if security, consent and cost are addressed.

**Examiner keywords:** IoT, sensors, actuators, perception layer, network layer, edge computing, gateway, MQTT, CoAP, NB-IoT, LoRaWAN, telematics, collateral monitoring, warehouse receipt finance, RFID, usage-based lending, early warning system, device security, OTA updates.
</details>

---

### Q8. Explain blockchain technology and its use in trade finance and invoice discounting, with reference to TReDS. (10 marks)
**Plan (2 min):**
- Blockchain definition: distributed ledger, hashing, consensus, immutability, smart contracts; permissioned vs public.
- Trade-finance pain points: paper documents, double financing, delays, fraud.
- TReDS flow (MSME → buyer accepts → financiers bid → settlement); where blockchain helps.
- Limitations; conclusion.

<details><summary>Model answer</summary>

#### Blockchain
A **blockchain** is a **distributed, append-only ledger** shared among participants. Transactions are grouped into blocks, each linked to the previous block by a **cryptographic hash**, so any tampering is evident. Participants agree on the ledger state through a **consensus** mechanism. **Smart contracts** are programs on the ledger that execute automatically when conditions are met.
- **Public, permissionless chains:** anyone can join.
- **Permissioned (consortium) chains,** such as Hyperledger Fabric or Corda: only vetted participants such as banks, which suits finance (privacy, performance, governance).

```
[Block n-1: hash H1] ← [Block n: prev = H1, txns, hash H2] ← [Block n+1: prev = H2 ...]
   copies held by: Bank A | Bank B | Buyer | Platform | Regulator node (optional)
```

#### Trade-finance pain points
- Paper-heavy letters of credit and bills of lading; slow, manual verification.
- **Duplicate financing:** the same invoice is financed by several lenders. Fake invoices.
- Low visibility across banks, buyers and logistics; reconciliation effort.

#### TReDS (Trade Receivables Discounting System)
TReDS is an **RBI-authorised electronic platform** on which MSME sellers' receivables from large buyers (corporates, PSUs, government departments) are financed by multiple financiers through competitive bidding, **without recourse to the MSME**. Platforms include **RXIL (promoted by SIDBI and NSE)** and others (verify the latest list of authorised platforms).
```
MSME seller uploads invoice → Buyer accepts (creates a "factoring unit") → Financiers bid
→ MSME accepts best bid → MSME receives funds → Buyer pays financier on due date
```
- Related levers: the MSMED Act's payment-timeline provisions, and mandates for large companies and CPSEs to onboard onto TReDS (verify latest).

#### Where blockchain helps
1. **Shared invoice registry:** a hash of each invoice (for example, linked to the GST e-invoice reference number) is recorded across platforms and banks, so duplicate financing is detected instantly without revealing the invoice details.
2. **Smart contracts:** automatic settlement on the due date, release of funds when shipment is confirmed, and automatic notification to all parties.
3. **Digitised LCs and trade documents:** lower turnaround times and less fraud. Indian bank consortia have explored blockchain-based LC platforms (verify latest).
4. An **immutable audit trail** for regulators and auditors.

#### Limitations
- Interoperability between platforms; the legal recognition of electronic trade documents.
- Governance of the consortium; scalability; integration cost.
- "Garbage in, garbage out": the ledger is only as good as the data entered.

#### Conclusion
TReDS already digitises MSME invoice discounting. **Permissioned blockchain** can strengthen it by preventing duplicate financing and automating settlement, provided governance and legal frameworks keep pace.

**Examiner keywords:** distributed ledger, hash, block, consensus, immutability, smart contract, permissioned blockchain, Hyperledger Fabric, trade finance, letter of credit, double financing, invoice discounting, factoring, TReDS, RXIL, without recourse, reverse auction, e-invoice, audit trail.
</details>

---

### Q9. What are MIS and DSS? Explain how they support management decision-making in a development financial institution. (10 marks)
**Plan (2 min):**
- Definitions; the hierarchy TPS → MIS → DSS → EIS (pyramid).
- DSS components: data management, model management, user interface (dialogue), knowledge base; types of DSS.
- MIS vs DSS table.
- DFI (SIDBI-like) examples: portfolio MIS, what-if analysis, dashboards.
- Conclusion.

<details><summary>Model answer</summary>

#### Definitions
- **MIS (Management Information System):** an organized system that collects, processes and presents **structured, periodic reports** from transaction data to support **planning, control and routine decisions** by middle management.
- **DSS (Decision Support System):** an interactive, computer-based system that helps managers make **semi-structured or unstructured decisions** using **data, analytical models and what-if analysis**.

```
             ┌───────┐
             │  EIS  │  Top management: dashboards, KPIs, strategic trends
            ┌┴───────┴┐
            │   DSS   │  Senior/middle: what-if, simulation, optimisation
           ┌┴─────────┴┐
           │    MIS    │  Middle: periodic & exception reports
          ┌┴───────────┴┐
          │     TPS     │  Operational: loan booking, repayments, GL postings
          └─────────────┘
```

#### DSS components
1. **Data management:** data warehouse, internal and external data.
2. **Model management:** statistical, forecasting, optimisation and simulation models.
3. **User interface / dialogue:** dashboards, query tools, visualisation.
4. **Knowledge base** (optional): rules and expert knowledge.

**Types:** data-driven (OLAP), model-driven, knowledge-driven (expert systems), document-driven and communication-driven (group DSS).

#### MIS vs DSS
| Basis | MIS | DSS |
|---|---|---|
| Decision type | Structured, recurring | Semi-structured or unstructured |
| Output | Scheduled and exception reports | Interactive analysis, scenarios |
| Focus | Efficiency and control | Effectiveness of decisions |
| Users | Middle management | Senior management and analysts |
| Flexibility | Low (predefined) | High (ad hoc, what-if) |

#### Use in a development financial institution (SIDBI-like)
- **MIS reports:** monthly sanctions and disbursements by scheme, state and sector; NPA and SMA ageing; refinance utilisation; branch and partner-institution performance; exception reports (breach of exposure limits, overdue reviews).
- **DSS:**
  - **What-if:** the impact of a 50-basis-point rate change on NIM.
  - **Stress tests:** a sector-specific shock (for example, textiles) on portfolio NPAs and capital.
  - **Forecasting:** demand by cluster.
  - **Optimisation:** allocating refinance or fund-of-funds limits across partners.
- **EIS / dashboards:** board-level KPIs for credit growth, asset quality, outreach to micro enterprises and women-led enterprises, and development-impact indicators.
- **Data sources:** LOS, CBS, the treasury system and the data warehouse (star schema); external data such as GST and bureau trends; visualised through BI tools.

#### Benefits and limitations
- Pros: timely, consistent, data-driven decisions; early warning; better accountability.
- Cons: only as good as the data; risk of information overload; model assumptions can mislead; requires user training.

#### Conclusion
MIS gives management **control through reliable reporting**, and DSS adds **analytical depth for complex choices**. Built on a sound data warehouse, both are essential for a DFI's strategic and developmental decisions.

**Examiner keywords:** TPS, MIS, DSS, EIS, structured decision, semi-structured decision, exception report, what-if analysis, sensitivity analysis, model base, data base, dialogue, OLAP, dashboard, KPI, data warehouse, stress testing, forecasting.
</details>

---

### Q10. Explain the architecture of UPI and the Account Aggregator framework. How can they together transform MSME lending? (15 marks)
**Plan (2 min):**
- UPI: participants (payer/payee PSPs, remitter/beneficiary banks, NPCI switch), VPA, UPI PIN; transaction flow diagram; settlement.
- AA: FIP, FIU, AA (data-blind), consent artefact, encrypted flow; regulation (NBFC-AA; verify latest).
- Combined use: cash-flow-based MSME lending journey (data → score → offer → disburse/collect via UPI).
- Related rails: OCEN, ULI, GST data (verify latest).
- Benefits, risks, conclusion.

<details><summary>Model answer</summary>

#### Part A: Unified Payments Interface (UPI)
**UPI**, operated by **NPCI**, is a real-time, interoperable payment system. It links multiple bank accounts to a mobile app and enables instant 24×7 transfers using a **Virtual Payment Address (VPA/UPI ID)**, account plus IFSC, or a QR code.

**Participants:**
- **Payer PSP** and **payee PSP** (the apps or banks providing the UPI interface).
- **Remitter (issuer) bank** and **beneficiary bank**.
- The **NPCI UPI switch.**
- The customer.

**Transaction flow (push payment):**
```
Payer ──(1) enter VPA, amount, UPI PIN (encrypted on device)──> Payer PSP app
Payer PSP ──(2) request──> NPCI UPI Switch ──(3) resolve VPA──> Payee PSP (returns account details)
NPCI ──(4) debit request + encrypted PIN──> Remitter Bank (validates PIN, debits) ──(5) OK──> NPCI
NPCI ──(6) credit request──> Beneficiary Bank (credits) ──(7) OK──> NPCI
NPCI ──(8) confirmation──> Payer PSP & Payee PSP (both users notified, seconds)
Interbank settlement: NPCI computes net positions; settled in banks' RBI accounts in cycles (deferred net settlement)
```
**Security:**
- **Two-factor authentication:** device binding with the SIM (possession) and the UPI PIN (knowledge).
- Encryption; PIN validation by the issuer bank.

**Features:** collect requests, **UPI AutoPay** (mandates for recurring payments such as EMIs), merchant QR codes, and credit lines on UPI (verify latest features and limits).

#### Part B: Account Aggregator (AA) framework
An **Account Aggregator** is an **RBI-regulated entity (NBFC-AA)** that enables **consent-based, secure sharing of financial data** between institutions. It is part of India's data-empowerment architecture (verify latest master direction).

**Entities:**
- **FIP (Financial Information Provider):** holds the data. Examples: banks, insurers, mutual-fund depositories, and GSTN for GST data (verify latest list of FIP categories).
- **FIU (Financial Information User):** uses the data, for example a lender.
- **AA:** the consent broker. It is **data-blind**: it transmits encrypted data and cannot read or store it for its own use.
- **Customer:** controls consent through the AA app.

```
(1) MSME applies for loan at Lender (FIU) → FIU raises consent request via AA
(2) Customer reviews & approves consent artefact in AA app
      [purpose, data types, accounts, date range, frequency, data life, FIU identity]
(3) AA sends consent + request ──> FIP (bank / GSTN)
(4) FIP sends data ENCRYPTED for the FIU ──> AA (cannot decrypt) ──> FIU
(5) FIU decrypts, analyses; consent can be revoked anytime
Technical standards: ReBIT specifications; industry alliance: Sahamati (verify latest)
```

#### Part C: Transforming MSME lending
```
AA: bank statements + GST returns ──┐
UPI: collection history (via bank   ├─> Cash-flow analytics + ML score ─> Instant offer
     statements / PSP data, consent) ┘       (e.g., working capital line)
          ─> Digital KYC + e-sign ─> Disbursal (IMPS/UPI) ─> Repayment via UPI AutoPay / e-NACH
          ─> Ongoing monitoring via periodic AA consent (early warning)
```
1. **Cash-flow-based underwriting:** verified, real-time data replaces manually collected and possibly tampered PDFs, which helps thin-file and collateral-light MSMEs.
2. **Speed and lower cost:** paperless journeys cut turnaround from weeks to hours or minutes and lower the cost of small-ticket loans.
3. **Embedded and flow-based credit:** credit offered at the point of need (for example, on a marketplace), linked to frameworks such as **OCEN** and RBI's **Unified Lending Interface (ULI)** (verify latest status).
4. **Collections:** UPI AutoPay mandates and QR-based repayments improve repayment discipline.
5. **Monitoring:** recurring consent gives an early warning of stress (falling inflows).
6. **Inclusion:** fits SIDBI's role in deepening MSME credit, especially for micro enterprises.

#### Risks and mitigations
- **Consent fatigue or misuse:** use clear purpose and minimum data (DPDP Act; verify latest).
- **Cyber and fraud risk:** strong authentication, fraud analytics on UPI flows.
- **Data quality and coverage gaps** while FIPs join the network; dependence on uptime; over-reliance on models. Keep human review for larger loans.

#### Conclusion
**UPI moves money and AA moves data, both instantly and with consent.** Together they let lenders shift MSME credit from collateral-based to **cash-flow-based, digital and inclusive** lending, provided privacy, security and governance are maintained.

**Examiner keywords:** UPI, NPCI, VPA, PSP, remitter bank, beneficiary bank, UPI PIN, device binding, two-factor authentication, deferred net settlement, UPI AutoPay, Account Aggregator, NBFC-AA, FIP, FIU, consent artefact, data-blind, ReBIT, Sahamati, cash-flow-based lending, OCEN, ULI, e-NACH, early warning, DPDP.
</details>
