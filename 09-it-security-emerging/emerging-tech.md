# Emerging Technologies, Data, APIs and Numerical Methods (25 MCQs)

← [Chapter 09 notes](README.md) · **Aim for ≤ 70 s per question.** Each question carries ¼ negative marking, so skip it if you can't eliminate at least two options.

The numeric answers (metrics, TF-IDF, HDFS, Newton–Raphson, Simpson's rule, statistics and regression) were checked with Python. Regulatory and banking details are marked **(verify latest)**.

---

### Q1. Which of these algorithms is unsupervised?
(a) Logistic regression (b) Support vector machine (c) K-means clustering (d) Random forest classifier (e) Linear regression

<details><summary>Solution</summary>

**Answer: (c)**
K-means groups unlabelled data into k clusters. It repeatedly assigns each point to the nearest centroid and then recomputes the centroids. The other four algorithms learn from labelled data. Logistic regression (a) is a **classification** algorithm despite its name.
**Concept:**
- Supervised learning: regression and classification.
- Unsupervised learning: clustering, PCA (dimensionality reduction) and association rules (Apriori).
- Reinforcement learning: an agent learns from rewards.
</details>

### Q2. A loan-default model gives TP = 40, FP = 10, FN = 20 and TN = 130. What is its F1 score?
(a) 0.73 (b) 0.80 (c) 0.67 (d) 0.85 (e) 0.75

<details><summary>Solution</summary>

**Answer: (a)**
- Precision = 40 / 50 = 0.80.
- Recall = 40 / 60 ≈ 0.667.
- F1 = 2PR / (P + R) = 2 × 0.8 × 0.667 / 1.467 ≈ 0.727.

The distractors are the other metrics: (b) is the precision, (c) the recall and (d) the accuracy, 170 / 200 = 0.85. F1 is a harmonic mean, so it sits closer to the lower value.
**Concept:**
- Precision = TP / (TP + FP). Use it when false alarms are costly.
- Recall = TP / (TP + FN). Use it when misses are costly, as in fraud detection or disease screening.
</details>

### Q3. In a GSM or cellular network, which database sits with the MSC and stores temporary information about the subscribers currently roaming in that MSC's area?
(a) HLR (b) AuC (c) EIR (d) VLR (e) BSC

<details><summary>Solution</summary>

**Answer: (d)**
The **Visitor Location Register (VLR)** holds temporary data for subscribers in its area. The other options are:
- (a) The Home Location Register (HLR) is the permanent master record for each subscriber.
- (b) The AuC stores authentication keys.
- (c) The EIR lists device IMEIs.
- (e) The BSC controls base stations.

**Concept:** In mobile computing, a handoff (handover) moves an active call between cells. 5G has three service classes:
- eMBB: enhanced mobile broadband.
- URLLC: ultra-reliable low-latency communication.
- mMTC: massive machine-type communication, which supports IoT.
</details>

### Q4. Which of these does NOT help reduce overfitting?
(a) L1 or L2 regularisation (b) Dropout in neural networks (c) More training data or data augmentation (d) Early stopping based on validation loss (e) Adding many high-degree polynomial features, or growing a decision tree to full depth without pruning

<details><summary>Solution</summary>

**Answer: (e)**
Option (e) makes the model more complex. That raises its variance, so it memorises noise and overfits further. An overfit model shows high accuracy on training data but low accuracy on test data.
**Concept:** The bias–variance trade-off:
- Underfitting means high bias: the model is too simple.
- Overfitting means high variance: the model is too complex.
- Use k-fold cross-validation to estimate how well a model generalises.
</details>

### Q5. A random forest is an example of which technique?
(a) Boosting, where trees are trained sequentially on the errors of earlier trees (b) Bagging (bootstrap aggregation) of decision trees, with a random subset of features at each split (c) Stacking neural networks (d) Unsupervised clustering (e) A single deep decision tree

<details><summary>Solution</summary>

**Answer: (b)**
A random forest trains each tree in parallel on its own bootstrap sample of the data. It then combines the trees by majority vote (classification) or by averaging (regression), which reduces variance. Option (a) describes AdaBoost, gradient boosting and XGBoost, which mainly reduce bias.
**Concept:** Other common algorithms:
- Naive Bayes assumes the features are conditionally independent.
- KNN is a lazy, instance-based learner.
- SVM finds the maximum-margin hyperplane and can use kernels for non-linear boundaries.
</details>

### Q6. In transformer self-attention, softmax(QKᵀ/√dₖ)·V, why are the scores divided by √dₖ?
(a) To make attention run in linear time (b) To normalise the value vectors V to unit length (c) To stop the dot products from growing with the dimension. Large dot products push softmax into saturated regions where the gradients are tiny. (d) To make the attention matrix symmetric (e) To add positional information

<details><summary>Solution</summary>

**Answer: (c)**
For random vectors, the variance of q·k grows in proportion to dₖ. Dividing by √dₖ keeps the scores at a stable scale. Self-attention is still O(n²) in sequence length, so (a) is wrong. Positional information (e) comes from separate positional encodings or embeddings.
**Concept:** The transformer was introduced in "Attention Is All You Need" (2017). It uses multi-head attention and feed-forward layers with residual connections and layer normalisation. BERT is encoder-only, GPT is decoder-only and T5 is encoder-decoder.
</details>

### Q7. SIDBI wants an LLM chatbot that answers questions about its schemes from the latest circulars and cites its sources, without retraining the model each time a circular changes. Which approach fits best?
(a) Retrieval-augmented generation (RAG): embed document chunks, retrieve the most relevant ones by vector search, and add them to the prompt (b) Raise the sampling temperature (c) Pre-train a new foundation model from scratch (d) Shrink the context window (e) One-hot encode the circulars

<details><summary>Solution</summary>

**Answer: (a)**
RAG grounds answers in current documents, which reduces hallucination and makes citations possible. Updating the knowledge only requires re-indexing the documents. A higher temperature (b) makes output more random, not more accurate. Option (c) is extremely expensive and still goes stale.
**Concept:** LLM basics:
- Text is split into tokens, and the model has a limited context window.
- Temperature and top-p control how random the output is.
- The model can hallucinate, so answers need grounding.
- Fine-tuning changes the model's behaviour or style. RAG supplies knowledge.
- Other techniques include prompt engineering and guardrails.
</details>

### Q8. A term appears 3 times in a 100-word document. 10 of the 1,000 documents in the corpus contain the term. Using TF = count / document length and IDF = log₁₀(N / df), what is the TF-IDF value?
(a) 0.03 (b) 2 (c) 0.3 (d) 0.6 (e) 0.06

<details><summary>Solution</summary>

**Answer: (e)**
- TF = 3 / 100 = 0.03.
- IDF = log₁₀(1000 / 10) = 2.
- TF-IDF = 0.03 × 2 = 0.06.

Options (a) and (b) are the TF and IDF factors on their own.
**Concept:** TF-IDF gives a high weight to terms that are frequent in one document but rare in the corpus. Common NLP pipeline steps are tokenisation, stop-word removal, stemming or lemmatisation, then features such as bag-of-words, TF-IDF or embeddings (Word2Vec, BERT). Typical tasks include named-entity recognition (NER), sentiment analysis and POS tagging.
</details>

### Q9. A 1 GB file is stored in HDFS with the default block size of 128 MB (Hadoop 2 and later) and a replication factor of 3. How many logical blocks does the file have, and how many block replicas are stored in total?
(a) 8 and 8 (b) 8 and 24 (c) 16 and 48 (d) 10 and 30 (e) 3 and 24

<details><summary>Solution</summary>

**Answer: (b)**
- 1024 MB / 128 MB = 8 blocks.
- 8 blocks × 3 replicas = 24 block replicas.

Option (c) uses the Hadoop 1 default block size of 64 MB.
**Concept:**
- The NameNode holds the metadata and is a single point of failure unless high availability is configured.
- DataNodes store the blocks and send heartbeats to the NameNode.
- HDFS is designed for write-once, read-many access.
- YARN manages cluster resources.
</details>

### Q10. In Apache Spark, which operation triggers the actual execution of the job?
(a) `map()` (b) `filter()` (c) `flatMap()` (d) `count()` (e) `groupByKey()`

<details><summary>Solution</summary>

**Answer: (d)**
Transformations are **lazy**: they only build a DAG (lineage) of steps. **Actions** such as `count()`, `collect()`, `take()` and `saveAsTextFile()` run that DAG. `groupByKey()` (e) is a wide transformation that causes a shuffle, but it is still lazy.
**Concept:** Spark keeps data in memory between stages, while MapReduce writes to disk between the map and reduce phases. That makes Spark much faster for iterative workloads such as ML. The core data abstractions are RDDs, DataFrames and Datasets. A lost RDD partition can be recomputed from its lineage.
</details>

### Q11. In a data warehouse, the dimension tables are normalised into several related sub-dimension tables, for example Product → Category → Department. What is this schema called?
(a) Snowflake schema (b) Star schema (c) Fact constellation (galaxy) schema (d) Flat-file schema (e) Network model

<details><summary>Solution</summary>

**Answer: (a)**
A snowflake schema normalises its dimensions, which reduces redundancy but needs more joins. In a star schema (b), each dimension is a single denormalised table joined directly to the fact table, which makes queries faster. A fact constellation (c) has several fact tables that share dimensions.
**Concept:** Fact tables hold the measures, such as loan amount, along with foreign keys to the dimensions. Dimension tables hold descriptive attributes such as time, branch and product.
</details>

### Q12. Which storage approach keeps raw structured, semi-structured and unstructured data cheaply, and applies a schema only when the data is read?
(a) Data mart (b) Enterprise data warehouse (c) Data lake (d) OLTP database (e) Operational data store

<details><summary>Solution</summary>

**Answer: (c)**
A data lake is schema-on-read and usually built on object storage or HDFS. A data warehouse (b) is schema-on-write and holds cleaned, integrated data. A data mart (a) is a subject-specific subset of a warehouse, such as one for the MSME lending department.
**Concept:**
- ETL transforms data before loading it into the warehouse.
- ELT loads raw data first and transforms it inside the warehouse or lake.
- A **lakehouse** combines the two, for example with Delta Lake or Iceberg.
</details>

### Q13. An OLAP cube has the dimensions Time, Region and Product. An analyst fixes Time = 2025 and views the Region × Product sub-cube. Which OLAP operation is this?
(a) Roll-up (b) Drill-down (c) Dice (d) Pivot (e) Slice

<details><summary>Solution</summary>

**Answer: (e)**
Fixing a single value on **one** dimension is a slice. A dice (c) selects ranges or values on **two or more** dimensions. Roll-up (a) aggregates to a coarser level, for example from month to year. Drill-down (b) goes to finer detail. Pivot (d) rotates the axes of the view.
**Concept:**
- OLAP is for analysis: read-heavy, historical, denormalised data and complex aggregate queries.
- OLTP is for transactions: many short reads and writes, normalised data and ACID guarantees.
</details>

### Q14. A team deploys a Spring Boot JAR to a cloud service. The provider manages the operating system, runtime, patching and scaling, and the team manages only its code and data. Which service model is this?
(a) IaaS (b) PaaS (c) SaaS (d) On-premises (e) Colocation

<details><summary>Solution</summary>

**Answer: (b)**
In **PaaS**, examples include Google App Engine, Azure App Service and AWS Elastic Beanstalk. With IaaS (a), the customer manages the OS and runtime on rented VMs, as with EC2 or Compute Engine. With SaaS (c), the customer simply uses the finished application, such as Gmail or Salesforce.
**Concept:**
- Under the shared-responsibility model, the customer's share shrinks from on-premises to IaaS to PaaS to SaaS.
- Deployment models: public, private, hybrid and community cloud.
- Serverless or FaaS (for example AWS Lambda) is a further step beyond PaaS.
</details>

### Q15. Which statement about HTTP APIs is correct?
(a) POST is idempotent. (b) PUT is not idempotent. (c) 401 means authenticated but not allowed. (d) GET, PUT and DELETE are idempotent, 201 Created is the usual response to a successful POST that creates a resource, and 429 signals rate limiting. (e) 5xx status codes indicate client errors.

<details><summary>Solution</summary>

**Answer: (d)**
An operation is idempotent if repeating it leaves the same server state. POST is not idempotent, which is why payment APIs use an **idempotency key**. PATCH is not guaranteed to be idempotent. Option (c) describes 403 Forbidden; **401** means the client is unauthenticated or its credentials are invalid. 5xx codes are server errors (e).
**Concept:** Key status codes:
- 200 OK, 201 Created, 204 No Content.
- 301/302 redirect, 304 Not Modified.
- 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found, 409 Conflict, 429 Too Many Requests.
- 500 Internal Server Error, 502 Bad Gateway, 503 Service Unavailable, 504 Gateway Timeout.
</details>

### Q16. Which chart best shows how loan sizes are distributed across 10,000 MSME borrowers, so that skew and outliers stand out?
(a) Histogram (b) Pie chart (c) Line chart (d) Scatter plot (e) Gantt chart

<details><summary>Solution</summary>

**Answer: (a)**
A histogram groups a continuous variable into bins and shows its shape. A box plot would also work. A pie chart (b) shows parts of a whole for a few categories. A line chart (c) shows a trend over time. A scatter plot (d) shows the relationship between **two** variables.
**Concept:** Choose the chart by purpose:

| Purpose | Chart |
|---|---|
| Comparison | Bar chart |
| Trend | Line chart |
| Composition | Stacked bar or pie chart |
| Distribution | Histogram or box plot |
| Relationship | Scatter plot or bubble chart |
| Geography | Choropleth map |
| Density | Heat map |

Common tools include Power BI, Tableau and matplotlib.
</details>

### Q17. Which statement about OAuth 2.0 and JWT is correct?
(a) A JWT payload is encrypted by default, so it is safe to put passwords in it. (b) OAuth 2.0 is an authentication protocol. (c) In a signed JWT (JWS), the payload is only Base64url-encoded, so anyone can read it. The signature proves integrity, so secrets must not go in the payload. (d) A stateless JWT can be revoked instantly without any server-side state. (e) The implicit grant is the recommended flow for single-page apps today.

<details><summary>Solution</summary>

**Answer: (c)**
A JWT has the form `header.payload.signature`, and signing does not hide the payload. If confidentiality is needed, use JWE. OAuth 2.0 is an **authorisation** framework (b); OpenID Connect adds authentication with an ID token. Revoking a stateless token (d) requires short expiry times, a deny-list or token introspection. Current best practice for SPAs and mobile apps (e) is the authorisation code flow with **PKCE**.
**Concept:**
- OAuth roles: resource owner, client, authorisation server and resource server.
- Common grants: authorisation code with PKCE, and client credentials for machine-to-machine access.
- REST vs SOAP: REST is an architectural style that uses HTTP verbs and commonly JSON. SOAP is an XML protocol with a WSDL contract and WS-Security.
</details>

### Q18. Which statement about IoT protocols is correct?
(a) CoAP runs over TCP and uses a publish/subscribe broker. (b) MQTT runs over UDP and uses REST methods. (c) MQTT QoS 2 means at-most-once delivery. (d) HTTP/2 was designed for 8-bit microcontrollers. (e) MQTT is a lightweight publish/subscribe protocol that runs over TCP through a broker and offers QoS 0, 1 and 2. CoAP is a RESTful request/response protocol over UDP for constrained devices.

<details><summary>Solution</summary>

**Answer: (e)**
MQTT QoS levels are:
- 0: at most once.
- 1: at least once.
- 2: exactly once.

MQTT's default ports are 1883, or 8883 with TLS. CoAP uses GET, PUT, POST and DELETE over UDP port 5683 and can be secured with DTLS.
**Concept:** Other IoT protocols include Zigbee, BLE, LoRaWAN and NB-IoT for low-power communication, and AMQP for enterprise messaging. In a typical IoT architecture, data flows from sensors through a gateway to the cloud, with edge or fog computing in between.
</details>

### Q19. Which statement about blockchain is correct?
(a) Any node can easily edit the data in a public blockchain. (b) Each block stores the hash of the previous block, so changing an earlier block breaks the chain for every later block unless consensus is redone. (c) Proof of Work picks validators according to the stake they hold. (d) All blockchains are permissionless. (e) Smart contracts are paper legal agreements.

<details><summary>Solution</summary>

**Answer: (b)**
Linking blocks by hash, together with a consensus mechanism, makes the ledger tamper-evident. Option (c) describes **Proof of Stake**. Proof of Work makes miners solve a costly hash puzzle. Permissioned blockchains such as Hyperledger Fabric are common in banking, so (d) is false. Smart contracts (e) are self-executing code stored on the chain.
**Concept:** A blockchain is a distributed ledger that uses Merkle trees, consensus algorithms (PoW, PoS, PBFT and Raft) and smart contracts.
</details>

### Q20. Which statement about India's Account Aggregator (AA) framework is correct? (verify latest)
(a) An AA may store and analyse customer data to cross-sell products. (b) AAs are regulated only by SEBI. (c) The AA network is a payment system operated by NPCI. (d) An AA is an RBI-regulated NBFC (NBFC-AA). It passes financial data from Financial Information Providers to Financial Information Users only with the customer's explicit consent, and it is data-blind: it cannot read the data it transmits. (e) Customers must share their net-banking passwords with the AA.

<details><summary>Solution</summary>

**Answer: (d)**
The framework is based on RBI's NBFC-AA Master Direction of 2016. ReBIT publishes the technical standards, and Sahamati is the industry alliance. An AA may not store, sell or use customer data for its own purposes, so (a) is false.
**Concept:** Other banking technology:
- **UPI**, operated by NPCI since 2016, uses a VPA, MPIN and IMPS rails.
- **AePS** uses an Aadhaar number, biometric authentication and the bank's IIN to run micro-ATM transactions.
- **CBS** (core banking solution) gives "anywhere banking" from a central server.
- RBI's **e₹ CBDC** pilots began in 2022: wholesale (e₹-W) in November and retail (e₹-R) in December (verify latest).
</details>

### Q21. Which type of information system supports semi-structured decisions by middle and senior managers, using models, data and what-if analysis?
(a) Transaction processing system (TPS) (b) Management information system (MIS) (c) Enterprise resource planning (ERP) (d) Office automation system (e) Decision support system (DSS)

<details><summary>Solution</summary>

**Answer: (e)**
A DSS combines data, models and an interactive interface for "what-if" and goal-seek analysis. An MIS (b) produces structured, periodic summary reports for middle management. A TPS (a) records day-to-day operational transactions. An ERP (c) integrates business functions such as finance, HR and supply chain on a single database, as SAP and Oracle do.
**Concept:** From the operational level upwards: TPS → MIS → DSS → executive support system (ESS/EIS). A data warehouse with business intelligence and data mining supports the upper levels.
</details>

### Q22. Use one Newton–Raphson iteration with f(x) = x² − 10 and starting value x₀ = 3 to approximate √10. What is x₁?
(a) 3.1667 (b) 3.1623 (c) 3.5000 (d) 3.3333 (e) 2.8333

<details><summary>Solution</summary>

**Answer: (a)**
- x₁ = x₀ − f(x₀)/f′(x₀) = 3 − (9 − 10)/(2 × 3) = 3 + 1/6 ≈ 3.1667.
- A second iteration gives about 3.16228.

Option (b) is the true value of √10, not the result after one step. Option (e) comes from a sign error.
**Concept:** Newton–Raphson converges **quadratically**, but it needs f′(x) and can fail when f′ ≈ 0. The bisection method needs f(a)·f(b) < 0 and converges linearly, halving the interval each step. After n steps the error is at most (b − a)/2ⁿ. The secant method needs no derivative.
</details>

### Q23. Use Simpson's 1/3 rule with h = 0.5 to evaluate ∫₀¹ 1/(1 + x²) dx. What is the result?
(a) 0.7750 (b) 0.7854 (c) 0.7833 (d) 0.8000 (e) 0.7000

<details><summary>Solution</summary>

**Answer: (c)**
- f(0) = 1, f(0.5) = 0.8 and f(1) = 0.5.
- Simpson's rule gives (h/3)[f₀ + 4f₁ + f₂] = (0.5/3)(1 + 3.2 + 0.5) = 4.7/6 ≈ 0.7833.

Option (a) is the trapezoidal-rule result: (h/2)[f₀ + 2f₁ + f₂] = 0.775. Option (b) is the exact value, π/4.
**Concept:** Simpson's 1/3 rule needs an **even** number of intervals and is exact for polynomials up to degree 3. Simpson's 3/8 rule needs the number of intervals to be a multiple of 3. The trapezoidal rule is exact only for linear functions.
</details>

### Q24. What are the mean, the median and the **population** standard deviation of the data set 6, 10, 10, 12, 17?
(a) 11, 10, 4.00 (b) 11, 10, 3.58 (c) 11, 11, 3.58 (d) 10, 11, 12.8 (e) 11, 10, 12.8

<details><summary>Solution</summary>

**Answer: (b)**
- Mean = 55 / 5 = 11.
- Median = 10, the middle value of the sorted data.
- The deviations from the mean are −5, −1, −1, 1 and 6. Their squares sum to 64.
- Population variance = 64 / 5 = 12.8, so the population SD = √12.8 ≈ 3.58.

Option (a) uses the **sample** SD, √(64/4) = 4. Option (e) gives the variance instead of the SD.
**Concept:** Here mean (11) > median (10) = mode (10), so the data is positively (right) skewed. An empirical rule of thumb is Mode ≈ 3 × Median − 2 × Mean.
</details>

### Q25. Fit a least-squares regression line of y on x to these points, then predict y at x = 6.

| x | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| y | 3 | 5 | 6 | 8 | 9 |

(a) 10.5 (b) 11.0 (c) 10.2 (d) 10.7 (e) 12.2

<details><summary>Solution</summary>

**Answer: (d)**
1. x̄ = 3 and ȳ = 6.2.
2. Σ(x − x̄)(y − ȳ) = 15 and Σ(x − x̄)² = 10.
3. Slope b = 15 / 10 = 1.5.
4. Intercept a = ȳ − b·x̄ = 6.2 − 4.5 = 1.7.
5. Prediction: ŷ(6) = 1.7 + 1.5 × 6 = 10.7.

Option (b) extends the visible pattern by eye, which is not a least-squares fit.
**Concept:**
- b_yx = r·(σy/σx), and r² = b_yx·b_xy.
- The regression line always passes through (x̄, ȳ).
- Pearson's r lies between −1 and 1.
</details>

---

## Answer key

| Q | Ans | Q | Ans | Q | Ans | Q | Ans | Q | Ans |
|---|---|---|---|---|---|---|---|---|---|
| 1 | c | 6 | c | 11 | a | 16 | a | 21 | e |
| 2 | a | 7 | a | 12 | c | 17 | c | 22 | a |
| 3 | d | 8 | e | 13 | e | 18 | e | 23 | c |
| 4 | e | 9 | b | 14 | b | 19 | b | 24 | b |
| 5 | b | 10 | d | 15 | d | 20 | d | 25 | d |
