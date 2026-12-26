# Security, emerging IT and numerical methods · Rapid revision

[Last look](../rapid-revision.md) · [Chapter](README.md)

**15 minutes + 5 optional.** Work from the clue in the question. Your most useful checks here are **which control, which denominator, which data model and which formula**.

## 0–4 min · Protect a bank transaction

| Question clue | Match it to the control |
|---|---|
| Who can see, change or use it? | **Confidentiality**: encryption and permissions. **Integrity**: detect changes. **Availability**: redundancy and recovery. Authentication = who; authorisation = what; accounting = record actions. |
| Maker cannot approve the same loan | Separation of duties. Least privilege gives just the access needed. RBAC uses roles; ABAC uses attributes such as department and context. MFA needs different factor types, not two passwords. |
| Detect, stop, coordinate | IDS alerts; IPS can block. Firewall filters traffic; WAF protects web apps. SIEM correlates logs; SOC is the team/function; SOAR automates response. EDR monitors endpoints. |
| Which protection? | Hash = fingerprint, HMAC = shared-secret integrity/authenticity, signature = sign privately and verify publicly. AES always has a **128-bit block**; key sizes 128/192/256 correspond to 10/12/14 rounds. DH agrees a secret, not a signature. |
| Trust a server | Certificate binds an identity to a public key. CA issues; CRL lists revoked certificates; OCSP checks status. TLS protects data in transit. A typical full TLS 1.3 handshake needs one round trip before normal application data. |
| Application controls | SQL injection → parameterised queries. XSS → context-appropriate output encoding. CSRF → anti-CSRF tokens for cookie-based actions. Account access → check ownership on **every** request, not only login. |
| Continuity | BCP keeps business operating; DR restores IT. **RPO** = tolerable data loss in time, **RTO** = target downtime. Outage at 10:00, data through 09:54, service back 10:40 → compare **6 min** to RPO, **40 min** to RTO. |

**India, December 2026: distinguish the two reporting duties.**

- [RBI AIFI Directions, para 177](https://www.rbi.org.in/Scripts/BS_ViewMasDirections.aspx?id=13597): SIDBI reports cyber incidents through **DAKSH within 6 hours of detection**, and proactively notifies CERT-In.
- [CERT-In directions](https://www.cert-in.org.in/PDF/CERT-In_Directions_70B_28.04.2022.pdf): specified incidents within **6 hours** of noticing or being notified; ICT logs **180 rolling days** in Indian jurisdiction. Financial cyberfraud helpline **1930**.
- IT Act: **66C** identity theft, **66D** cheating by personation, **66E** privacy, **66F** cyberterrorism; **69A** blocking, **70A** critical infrastructure, **70B** CERT-In. 66A struck down.
- DPDP: Principal = individual; Fiduciary chooses purpose/means; Processor acts for it. [Phased commencement](https://egazette.gov.in/WriteReadData/2025/267647.pdf#page=2): §44(2), omitting IT Act §43A, is in the **18-month phase (May 2027)**, not the date of enactment.

## 4–7 min · AI, ML and language

**Fraud is positive.** Of 100 transactions, 10 are fraudulent. The model flags 8; 6 really are fraud. Draw this before using any formula:

| Actual | Flagged | Not flagged |
|---|---:|---:|
| Fraud | TP 6 | FN 4 (miss) |
| Genuine | FP 2 (false alarm) | TN 88 |

- **Precision**: of flagged, how many were fraud? `6/8 = 75%`. **Recall / sensitivity**: of frauds, how many caught? `6/10 = 60%`.
- Specificity `TN/(TN+FP) = 88/90`. Accuracy `94/100` hides misses. F1 `2TP/(2TP+FP+FN) = 12/18`. ROC plots true positive rate against false positive rate.

| Cue | Recall |
|---|---|
| Predict amount / yes-no | Supervised regression / classification. Logistic regression classifies. KNN uses labelled neighbours; K-means clusters unlabelled points. PCA reduces dimensions. Reinforcement learning uses rewards. |
| Many models | Bagging: independent bootstrap models, e.g. random forest. Boosting: sequential corrections. Stacking: another model combines predictions. |
| Great training, poor test | Overfit/high variance → regularise, prune, early stop. L1 can zero weights; L2 shrinks. Both poor → check underfitting/data. Avoid future data in training. |
| Text or image | CNN: local image patterns. LSTM: sequences. Transformer: attention; divide scores by `√dₖ` to limit large values before softmax. BERT reads, GPT generates, T5 transforms. RAG retrieves relevant documents before generation. |
| NLP | Stemming chops; lemmatisation finds a dictionary form. NER locates names/entities. `TF-IDF = (3/100) × log₁₀(1000/10) = 0.06`. Document frequency counts **documents**, not occurrences. |

## 7–10 min · Data, cloud, APIs and banking

| Cue | Decision |
|---|---|
| Hadoop / Spark / Kafka | HDFS NameNode = metadata, DataNodes = blocks, Secondary = checkpoints. YARN allocates resources. Map → shuffle/sort → reduce. Spark `filter` is lazy; `count` triggers work. Kafka ordering is per partition. |
| Transactions vs analysis | OLTP posts loans; OLAP analyses trends. Fact **grain** = what one row means. Star: denormalised dimensions. Snowflake: normalised dimensions. SCD 1 overwrites; 2 keeps history in new rows. Lake = raw/schema on read. |
| OLAP / visualisation | Slice fixes one dimension; dice selects a subcube; roll-up summarises; drill-down adds detail. Compare = bar; trend = line; distribution = histogram; outliers = box plot; relationship = scatter. |
| Management | TPS records a transaction; MIS produces regular reports; DSS models **what if**; ERP integrates departments. |
| Cloud | IaaS: manage OS up. PaaS: code/data. SaaS: use app. FaaS: functions. VMs have guest OSs; containers share a kernel. Kubernetes orchestrates containers. |
| API | REST: stateless style. SOAP: XML protocol. GET safe and idempotent; PUT/DELETE idempotent, not safe. Payment POST retries need duplicate protection. 401 credentials, 403 refusal, 429 rate limit, 503 unavailable. OAuth delegates access; OIDC adds login. Signed JWT ≠ encrypted. |
| Mobile / IoT | GSM HLR: home record, VLR: visitor record. MQTT: broker publish/subscribe, usually TCP. CoAP: constrained request/response, usually UDP. Edge processing reduces latency. |
| Ledger / banking | Permissioned chain restricts participation; consensus agrees on state, not real-world truth. CBS: anywhere banking. AA: consented data; UPI: payments; CBDC: central bank money. [Payment systems and TReDS](../05-general-awareness/rapid-revision.md). |

## 10–13 min · Numerical and statistical shortcuts

| See | Use |
|---|---|
| Root of a continuous function | Bisection halves a sign-changing bracket. False position uses a line through the endpoints. Newton: `x − f(x)/f′(x)` near a simple root; secant uses two guesses, no explicit derivative. For √10 from 3: `(3 + 10/3)/2 = 19/6`. |
| Area, `h=(b−a)/n` | Trapezoid `h/2 × [1,2,…,2,1]`. Simpson 1/3: even **intervals**, `h/3 × [1,4,2,4,…,1]`. Simpson 3/8: multiple of 3, `3h/8`, interior weights 3 except every third is 2. Multiply each weight by its own height. |
| Other methods | Jacobi uses old values; Gauss-Seidel uses updates immediately. Strict row diagonal dominance suffices for convergence. Euler first order, RK4 fourth. Round-off = finite precision; truncation = approximating a process. |
| Spread / prediction | Variance: squared deviations divided by population **N** or sample **n−1**. SD = square root. `z=(x−μ)/σ`. Pearson measures linear association; Spearman ranks. Least-squares slope = sum of cross-deviations / sum of squared x-deviations; line passes through both means. |
| Probability / tests | Binomial mean `np`, variance `np(1−p)`; Poisson both λ. Normal within 1/2/3 SD ≈ 68/95/99.7%. Type I rejects true null; II misses false null. `p<α` → reject null, not “probability null is true”. |

## 13–15 min · Cover and answer

1. All 100 transfers predicted genuine; 1 was fraud. Accuracy and fraud recall?
2. Five equally spaced heights. Can you use composite Simpson 1/3? What weights?
3. A 1 GiB file, 128 MiB blocks, three copies. Logical blocks vs replicas?

<details><summary>Answers</summary>

1. **99% accuracy, 0% recall**. The only fraud was missed.
2. **Yes**, four intervals. `1,4,2,4,1` then multiply the weighted sum by `h/3`.
3. **8 blocks, 24 replicas**: `1024/128=8`, then `8×3`.

</details>

## Optional 15–20 min · Redo the calculations you missed

1. Integrate using Simpson 1/3 with `h=0.5`, heights `1, 0.8, 0.5`. Do not substitute the exact integral.
2. Data `6, 10, 10, 12, 17`: find mean, median, population variance and SD.
3. Using the outage above, compare with RPO 5 minutes and RTO 45 minutes.

<details><summary>Check each step</summary>

1. `(0.5/3) × (1+4×0.8+0.5) = 4.7/6 ≈ 0.7833`.
2. Mean `55/5=11`, median **10**. Squared deviations `25+1+1+1+36=64`; population variance **12.8**, SD **≈3.58**. Sample variance would be 16.
3. **RPO missed by 1 minute**; RTO met with 5 minutes to spare.

</details>
