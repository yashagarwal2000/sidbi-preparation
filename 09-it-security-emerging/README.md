# 09 · IT: Cybersecurity and Emerging Technologies

← [Book home](../README.md) · Phase II Paper III (objective IT): 50 MCQs in 60 minutes, 75 marks, with ¼ negative marking

## Practice sets (do these first)

| Set | Questions | Time |
|---|---|---|
| [cybersecurity.md](cybersecurity.md): crypto, PKI, attacks, controls, Indian law and regulation | 30 | ≤ 35 min |
| [emerging-tech.md](emerging-tech.md): AI/ML, big data, data warehousing, cloud, APIs, IoT, MIS, blockchain, banking tech, numerical methods | 25 | ≤ 29 min |

Read the matching notes below only when a set shows up a gap. Log every miss in the [mistake log](../mistake-log.md). Items marked **(verify latest)** are regulatory or current-affairs facts. Recheck them on official sites (RBI, CERT-In, MeitY, NPCI) in the last week before the exam.

---

## Part A: Cybersecurity

### 1. Core goals

- **The CIA triad:**
  - Confidentiality is protected by encryption and access control.
  - Integrity is protected by hashes, MACs and signatures.
  - Availability is protected by redundancy, backups and anti-DDoS measures.
- **Other goals:** authentication, authorisation, accountability (audit logs) and non-repudiation (digital signatures).
- **AAA** stands for Authentication, Authorisation and Accounting. RADIUS and TACACS+ are AAA protocols.
- **Design principles:**
  - Least privilege.
  - Need-to-know.
  - Separation of duties, such as the maker-checker control in banks.
  - Defence in depth.
  - Fail-secure defaults.
  - Open design, as in Kerckhoffs's principle: only the key is secret.

### 2. Cryptography

| | Symmetric | Asymmetric |
|---|---|---|
| Keys | One shared key | A public and private key pair |
| Keys needed for n users | n(n − 1)/2 | 2n (n pairs) |
| Speed | Fast; used for bulk data | Slow; used for key exchange and signatures |
| Examples | AES, DES/3DES, ChaCha20, Blowfish, RC4 (broken) | RSA, ECC (ECDSA, ECDHE), DH, ElGamal, DSA |

| Algorithm | Key facts |
|---|---|
| **DES** | Feistel cipher; 64-bit block; 56-bit effective key (64 bits with parity); 16 rounds; 48-bit subkeys; broken by brute force |
| **3DES** | EDE mode; 112 or 168 nominal key bits; about 112 bits effective because of meet-in-the-middle; deprecated (NIST disallowed it for encryption after 2023) |
| **AES** | Rijndael; SPN (not Feistel); 128-bit block; 128-, 192- or 256-bit key; 10, 12 or 14 rounds |
| **RSA** | n = pq and φ = (p − 1)(q − 1). Choose e coprime to φ and compute d = e⁻¹ mod φ. Encrypt with c = mᵉ mod n and decrypt with m = cᵈ mod n. Security depends on factoring. Use ≥ 2048-bit keys. |
| **Diffie–Hellman** | Public values p and g. Each side sends A = gᵃ mod p and B = gᵇ mod p, and both compute K = gᵃᵇ mod p. It provides key agreement only and is open to MITM unless the parties are authenticated. |
| **ECC** | Based on the discrete-log problem on elliptic curves. A 256-bit ECC key is roughly as strong as a 3072-bit RSA key, which suits mobile, IoT and smart cards. |
| **Post-quantum** | Shor's algorithm breaks RSA, ECC and DH. NIST standardised ML-KEM (Kyber) and ML-DSA (Dilithium) in 2024. Grover's algorithm halves symmetric key strength, so use AES-256. |

- **Block cipher modes:**
  - ECB leaks patterns, so never use it.
  - CBC needs an IV.
  - CTR turns a block cipher into a stream cipher.
  - GCM is an AEAD mode that provides both encryption and integrity.
- **Classical ciphers:**
  - Caesar cipher: a shift cipher.
  - Vigenère cipher: a polyalphabetic substitution cipher.
  - One-time pad: perfectly secure only if the key is truly random, as long as the message and never reused.
  - Steganography hides the fact that a message exists; cryptography hides its content.

### 3. Hashing, MACs and signatures

- **Hash properties:**
  - Fixed-length output.
  - One-way: preimage resistance.
  - Second-preimage resistance.
  - Collision resistance.
  - Avalanche effect.
- **Common hashes:**

| Hash | Output | Status |
|---|---|---|
| MD5 | 128 bits | Collisions are practical, so it is broken for signatures. |
| SHA-1 | 160 bits | A collision was shown in 2017, so it is deprecated. |
| SHA-2 (SHA-224/256/384/512) | 224–512 bits | Uses the Merkle–Damgård construction and is open to length-extension attacks. Use HMAC. |
| SHA-3 (Keccak) | 224–512 bits | Uses a sponge construction and is not open to length-extension. |

- **Birthday bound:** with an n-bit hash, collisions are expected after about 2^(n/2) tries.
- **Password storage:** use a salted, slow hash such as Argon2id, bcrypt, scrypt or PBKDF2. A pepper is an extra secret stored outside the database.
- **MAC / HMAC:** a keyed hash that gives integrity and authenticity, but not non-repudiation because the key is shared.
- **Digital signature:**
  1. Hash the message.
  2. Encrypt the hash with the **sender's private key** to sign it.
  3. The receiver verifies it with the **sender's public key**.

  A signature gives integrity, authentication and non-repudiation, but not confidentiality.
- **To get both confidentiality and a signature,** sign with your own private key and encrypt with the recipient's public key. In practice, hybrid encryption uses a random AES key wrapped with RSA or ECDH.

### 4. PKI and certificates

- **X.509 certificate contents:** version, serial number, subject, issuer, validity dates (Not Before / Not After), the subject's **public** key, extensions (such as SAN and key usage) and the CA's signature. It never contains the private key.
- **Issuing a certificate:**
  1. The subject generates a key pair.
  2. The subject sends a CSR to the CA.
  3. The RA verifies the subject's identity.
  4. The CA signs and issues the certificate.
- **Revocation:** a CRL is a periodic list of revoked certificates. OCSP gives the status in real time, and OCSP stapling lets the server attach that status itself.
- **Chain of trust:** a root CA (self-signed and stored in the trust store) signs an intermediate CA, which signs the leaf certificate.
- **India:** the Controller of Certifying Authorities (CCA) licenses CAs under the IT Act, and the Root Certifying Authority of India (RCAI) sits at the top. DSC classes are used for e-filing and MCA filings. eSign is Aadhaar-based.

### 5. TLS

- **TLS 1.2** completes a full handshake in 2 round trips:
  1. The client sends ClientHello with its cipher suites and a random value.
  2. The server replies with ServerHello, its Certificate, ServerKeyExchange (for DHE/ECDHE) and ServerHelloDone.
  3. The client sends ClientKeyExchange, ChangeCipherSpec and Finished.
  4. The server sends ChangeCipherSpec and Finished.
- **TLS 1.3** completes a full handshake in 1 round trip (RFC 8446):
  1. The client sends ClientHello with its key share (ECDHE).
  2. The server replies with ServerHello and its key share, then sends, already encrypted, its Certificate, CertificateVerify and Finished.
  3. The client sends Finished.
- **TLS 1.3 removed** static RSA key exchange, CBC ciphers, RC4, SHA-1 and MD5, and renegotiation.
- **TLS 1.3 forward secrecy** is always on, and only AEAD ciphers are allowed: AES-GCM and ChaCha20-Poly1305.
- **TLS 1.3 0-RTT resumption** is possible, but it is open to replay attacks.
- **Where each kind of cryptography is used:** asymmetric cryptography authenticates the server and agrees the keys; symmetric cryptography encrypts the data. HTTPS uses port 443.
- **Related mechanisms:**
  - HSTS forces browsers to use HTTPS.
  - mTLS has the client present a certificate too, which suits service-to-service and bank API calls.
  - SSL 2.0, SSL 3.0, TLS 1.0 and TLS 1.1 are deprecated.

### 6. OWASP Top 10 (2021 edition)

A01 Broken Access Control · A02 Cryptographic Failures · A03 Injection (includes XSS) · A04 Insecure Design · A05 Security Misconfiguration · A06 Vulnerable and Outdated Components · A07 Identification and Authentication Failures · A08 Software and Data Integrity Failures · A09 Security Logging and Monitoring Failures · A10 Server-Side Request Forgery (SSRF).
In 2017, Injection was ranked #1 and XSS was a separate category. A 2025 edition has been published, so check whether the order or categories changed **(verify latest)**.

### 7. Attacks and defences

| Attack | How it works | Primary defence |
|---|---|---|
| **SQL injection** | User input is concatenated into a query, e.g. `' OR '1'='1` or `admin' --` | Parameterised queries such as `PreparedStatement`, least privilege, input validation, WAF |
| **XSS** | Script injected into a page. Stored = saved on the server; reflected = bounced back from a request; DOM-based = entirely client-side | Context-aware output encoding, CSP, `HttpOnly` cookies |
| **CSRF** | A forged request rides on the victim's session cookie | Anti-CSRF token, `SameSite` cookies, re-authentication for sensitive actions |
| **SSRF** | The server is tricked into calling internal URLs, such as the cloud metadata service | Allow-list outbound calls, block metadata IPs |
| **Clickjacking** | A hidden iframe tricks the user into clicking | `X-Frame-Options` or CSP `frame-ancestors` |
| **DoS / DDoS** | Volumetric floods (UDP, amplification), protocol attacks (SYN flood, Smurf, ping of death, teardrop) or application-layer floods (HTTP) | Scrubbing, CDN or anycast, rate limiting, SYN cookies |
| **MITM** | ARP poisoning, rogue Wi-Fi, SSL stripping, DNS spoofing | TLS, HSTS, certificate pinning or mTLS, Dynamic ARP Inspection |
| **Phishing family** | Phishing is mass email; spear phishing targets individuals; whaling targets executives; vishing uses voice; smishing uses SMS; pharming uses DNS or hosts-file poisoning; BEC is business email compromise | Awareness training, DMARC/SPF/DKIM, MFA |
| **Password attacks** | Brute force, dictionary, credential stuffing, rainbow tables | MFA, salted slow hashes, lockout or rate limits |
| **Replay** | A captured message is re-sent | Nonces, timestamps, sequence numbers |
| **Session hijacking or fixation** | A stolen or pre-set session ID | Regenerate the ID at login, `Secure`/`HttpOnly` cookies, short timeouts |
| **Zero-day** | An exploit with no patch available yet | Defence in depth, anomaly detection, virtual patching |
| **Supply chain** | A compromised dependency or update, e.g. SolarWinds or Log4Shell | SBOM, code signing, dependency scanning |
| **Social engineering** | Pretexting, baiting, tailgating, quid pro quo | Training, physical controls |

**Malware types:**
- A **virus** needs a host file.
- A **worm** spreads itself across the network.
- A **trojan** pretends to be legitimate software.
- **Ransomware** encrypts data or exfiltrates it and demands payment. The main defences are offline or immutable backups, patching and EDR.
- **Spyware** and **keyloggers** steal data.
- **Adware** pushes unwanted adverts.
- A **rootkit** hides itself at kernel or boot level.
- A **backdoor** gives the attacker hidden access.
- A **botnet** is a set of infected machines controlled through a command-and-control (C2) server.
- A **logic bomb** fires when a condition is met; a **time bomb** fires at a set time.
- **Fileless malware** runs in memory or through built-in tools such as PowerShell.
- **Cryptojacking** uses the victim's machine to mine cryptocurrency.

### 8. Controls

- **Firewalls:**

| Type | What it checks |
|---|---|
| Packet filter (stateless) | Headers only, at layers 3–4 |
| Stateful inspection | Also tracks connections in a state table |
| Circuit-level gateway | TCP sessions, at layer 5 |
| Application proxy / WAF | Content, at layer 7 |
| NGFW | Stateful inspection plus application awareness, IPS and threat intelligence |

  - The **DMZ** is a screened subnet for public-facing servers.
- **IDS vs IPS:** an IDS is passive, receives a copy of the traffic and raises alerts. An IPS sits inline and blocks traffic.
  - NIDS watches the network; HIDS watches a single host.
  - Signature-based detection finds known attacks and misses zero-days. Anomaly-based detection can find new attacks but raises more false positives.
  - **SIEM** collects and correlates logs. A **SOC** monitors alerts around the clock. **SOAR** automates the response. **EDR/XDR** protects endpoints and extends detection across sources.
- **Zero trust (NIST SP 800-207):**
  - "Never trust, always verify": every request is authenticated and authorised.
  - Least privilege and just-in-time (JIT) access.
  - Micro-segmentation.
  - Continuous checks on device posture.
  - Assume breach.
  - No implicit trust based on network location.
  - Components: the PDP (policy engine plus policy administrator) and the PEP.
- **MFA** combines factors from at least two different categories: something you know (password, PIN), something you have (phone, OTP token, smart card) or something you are (biometrics). Somewhere you are (location) is sometimes added as a context signal. Password + PIN is still single-factor. FIDO2 passkeys resist phishing.
- **Access control models:**

| Model | How access is decided |
|---|---|
| DAC | The owner decides |
| MAC | Labels or clearances, as in military systems |
| RBAC | Roles, the typical model in banks |
| ABAC | Attributes and policies |

- **Other controls:** VPNs (IPsec, SSL VPN); DLP (data loss prevention); PAM (privileged access management); honeypots; VAPT; red, blue and purple teams.
- **Business continuity:**
  - BCP is the business continuity plan; DR is disaster recovery.
  - **RPO** is the maximum acceptable data loss, measured in time. **RTO** is the maximum acceptable downtime.
  - Hot, warm and cold sites offer progressively slower recovery.
  - The 3-2-1 backup rule: 3 copies, on 2 different media, with 1 offsite or offline.
- **ISO/IEC 27001:2022:**
  - It sets the requirements for an ISMS, and organisations can be certified against it. It follows Plan-Do-Check-Act.
  - Annex A lists **93 controls in 4 themes**: organisational (37), people (8), physical (14) and technological (34).
  - ISO/IEC 27002 gives guidance on the controls, 27005 covers risk management, 27701 covers privacy, 27017/27018 cover cloud and ISO 22301 covers business continuity.
  - Related standards: PCI DSS (cards), the NIST CSF 2.0 functions (Govern, Identify, Protect, Detect, Respond, Recover), SOC 2 and COBIT (IT governance).

### 9. Indian legal and regulatory landscape (verify latest)

**IT Act 2000, as amended in 2008: key sections**

| Section | Subject |
|---|---|
| 3 / 3A | Digital signatures (asymmetric crypto + hash) / electronic signatures (e.g. Aadhaar eSign) |
| 43 | Penalty and compensation for unauthorised access, damage, viruses or data theft (civil) |
| 43A | Compensation for failure to protect sensitive personal data. **Omitted by Section 44 of the DPDP Act 2023** once that provision is in force (verify latest) |
| 65 | Tampering with computer source documents |
| 66 | Computer-related offences: acts under Section 43 done dishonestly or fraudulently |
| 66A | Offensive messages. **Struck down** in *Shreya Singhal v. Union of India* (2015) |
| 66B | Dishonestly receiving a stolen computer resource |
| **66C** | **Identity theft**: misuse of passwords, e-signatures or unique IDs |
| **66D** | **Cheating by personation** using a computer resource, as in many phishing frauds |
| 66E | Violation of privacy: capturing or publishing private images |
| **66F** | **Cyber terrorism**: punishable with up to life imprisonment |
| 67 / 67A / 67B | Obscene material / sexually explicit material / child sexual abuse material |
| 69 / 69A / 69B | Interception and decryption / blocking public access / monitoring traffic data |
| 70 / 70A | Protected systems / NCIIPC, the nodal agency for critical information infrastructure |
| **70B** | **CERT-In** as the national agency for incident response |
| 72 / 72A | Breach of confidentiality / disclosure of information in breach of a lawful contract |
| 79 | Safe harbour for intermediaries, subject to due diligence under the IT Rules 2021 |

**CERT-In Directions of 28 April 2022, issued under Section 70B(6) (verify latest)**
- Report specified incident types to CERT-In **within 6 hours** of noticing them or being told of them. The list includes compromise of critical systems, targeted scanning, unauthorised access, website defacement, malware or ransomware, attacks on servers, data breaches and attacks on IoT, AI or blockchain systems.
- Keep ICT system logs for a **rolling 180 days within Indian jurisdiction**.
- Synchronise system clocks with the NTP servers of **NIC or NPL**, or with servers traceable to them.
- Data centres, VPS, cloud and VPN providers must keep subscriber records for **5 years**.
- Nominate a point of contact for CERT-In.

**Digital Personal Data Protection (DPDP) Act 2023 (verify latest)**
- **Key roles:** the Data Principal is the individual, the Data Fiduciary decides the purpose and means of processing, and the Data Processor processes data on the fiduciary's behalf. Registered Consent Managers handle consents. Significant Data Fiduciaries have extra duties: a DPO based in India, a DPIA and periodic audits.
- **Lawful bases:** processing needs consent, or must fall under certain legitimate uses.
- **Consent** must be free, specific, informed, unconditional and unambiguous, and it can be withdrawn.
- **Children:** a child is a person **under 18**, and processing a child's data needs verifiable parental consent.
- **Rights of the Data Principal:** access, correction and erasure, grievance redressal and nominating another person. **Duties** also apply, such as not filing false complaints.
- **Enforcement:** the **Data Protection Board of India** adjudicates, and the highest penalty in the Schedule is **up to ₹250 crore**, for failing to take reasonable security safeguards.
- **DPDP Rules 2025:** notified in November 2025, with obligations phased in. Check which provisions are in force on the exam date.

**RBI cybersecurity: basics (verify latest)**
- **Cyber Security Framework in Banks (circular, 2 June 2016):**
  - A board-approved cyber-security policy, **separate from the IT policy**.
  - Continuous surveillance through a **C-SOC**.
  - A Cyber Crisis Management Plan.
  - A baseline set of controls.
  - Reporting unusual incidents to RBI **within 2–6 hours**.
  - A gap assessment.
  - Board and staff awareness.
- **Later directions:**
  - **Master Direction on Outsourcing of IT Services** (2023).
  - **Master Direction on IT Governance, Risk, Controls and Assurance Practices** (November 2023, effective April 2024). It covers banks, NBFCs and the AIFIs, including SIDBI, NABARD, EXIM Bank, NHB and NaBFID. It requires an IT Strategy Committee, a CISO, BCP/DR, VAPT and IS audit.
  - Digital Payment Security Controls directions (2021).
- **Also:** RBI's ReBIT supports cyber-security work for the RBI. The Indian Cyber Crime Coordination Centre (I4C) runs the national helpline **1930** and the portal cybercrime.gov.in.

---

## Part B: Emerging technologies

### 10. AI, ML and NLP

- **Types of learning:**

| Type | Examples |
|---|---|
| Supervised (labelled data) | Regression: linear, ridge, lasso. Classification: logistic regression, decision tree, random forest, SVM, KNN, Naive Bayes, gradient boosting (XGBoost) |
| Unsupervised | Clustering: K-means, hierarchical, DBSCAN. Dimensionality reduction: PCA. Association rules: Apriori (support, confidence, lift) |
| Semi-supervised and self-supervised | — |
| Reinforcement learning | Agent, environment, reward and policy; Q-learning |

- **Ensembles:** bagging trains models in parallel on bootstrap samples and reduces variance, as in random forests. Boosting trains models sequentially on the earlier errors and reduces bias, as in AdaBoost, GBM and XGBoost. Stacking combines different models.
- **Confusion matrix:**

| | Predicted positive | Predicted negative |
|---|---|---|
| **Actual positive** | TP | FN (Type II error) |
| **Actual negative** | FP (Type I error) | TN |

- **Classification metrics:**
  - Accuracy = (TP + TN) / total. It is misleading on imbalanced data, such as fraud at 1%.
  - Precision = TP / (TP + FP).
  - Recall (sensitivity, TPR) = TP / (TP + FN).
  - Specificity = TN / (TN + FP).
  - F1 = 2PR / (P + R), the harmonic mean of precision and recall.
  - ROC-AUC: the ROC curve plots TPR against FPR. An AUC of 0.5 means random guessing.
- **Regression metrics:** MAE, MSE, RMSE and R².
- **Overfitting vs underfitting:**
  - Overfitting means high variance: the model scores well on training data and badly on test data. Fix it with regularisation (L1 lasso gives sparse weights; L2 ridge shrinks them), dropout, early stopping, more data or augmentation, pruning, simpler models or cross-validation.
  - Underfitting means high bias. Fix it with more features or a more complex model.
- **Gradient descent:** learning rate, batch / mini-batch / stochastic variants, and backpropagation. Activation functions include ReLU, sigmoid, tanh and softmax.
- **Deep learning architectures:** CNNs for images, RNNs and LSTMs for sequences (they suffer from vanishing gradients), and transformers.
- **Transformers ("Attention Is All You Need", 2017):**
  - Self-attention is softmax(QKᵀ/√dₖ)·V.
  - Multi-head attention, positional encodings, and residual connections with layer normalisation.
  - BERT is encoder-only and is used for understanding tasks; it is trained with masked language modelling. GPT is decoder-only and generates text autoregressively. T5 is encoder-decoder.
- **LLM basics:**
  - Text is split into tokens, the model has a limited context window, and temperature and top-p control randomness.
  - Models can hallucinate.
  - RAG retrieves information from a vector database of embeddings.
  - Fine-tuning includes LoRA and PEFT; RLHF aligns behaviour with human feedback.
  - Prompt-injection risk is covered by the OWASP Top 10 for LLM applications.
  - Responsible AI covers bias, explainability (SHAP, LIME) and privacy.
- **NLP pipeline:** tokenisation → stop-word removal → stemming (crude, e.g. Porter) or lemmatisation (dictionary-based) → features (bag-of-words, n-grams, TF-IDF, word embeddings such as Word2Vec or GloVe, contextual embeddings such as BERT).
  - TF-IDF = (term count / document length) × log(N / df).
  - Tasks include NER, POS tagging, sentiment analysis, machine translation, summarisation and question answering.

### 11. Big data

- **The 5 Vs:** Volume, Velocity, Variety, Veracity and Value. Some sources add Variability and Visualisation.
- **Hadoop:**
  - **HDFS:** the NameNode holds metadata, DataNodes hold blocks, and the Secondary NameNode creates checkpoints; it is *not* a hot standby. The default block size is 128 MB (64 MB in Hadoop 1), the replication factor is 3 and access is write-once, read-many.
  - **YARN:** the ResourceManager and NodeManagers manage resources.
  - **MapReduce:** map produces (k, v) pairs → an optional combiner → shuffle and sort → reduce. Intermediate data is written to disk.
  - **Ecosystem:** Hive (SQL on Hadoop), Pig, HBase (a columnar NoSQL store), Sqoop (RDBMS ↔ HDFS), Flume (log ingestion), Oozie (workflow scheduling), ZooKeeper (coordination).
- **Spark:**
  - In-memory processing, often 10–100× faster than MapReduce for iterative jobs.
  - Data abstractions: RDD, DataFrame and Dataset.
  - **Lazy transformations** (map, filter, flatMap, groupByKey, join) vs **actions** (count, collect, take, save).
  - A DAG scheduler plans the work, and lost data is recovered from the lineage.
  - Libraries: Spark SQL, Structured Streaming, MLlib and GraphX.
- **Streaming:** Kafka is a distributed log with topics, partitions, offsets and consumer groups. Flink, Spark Streaming and Storm process streams.
- **Architectures:** Lambda architecture has batch, speed and serving layers. Kappa architecture uses a stream only.
- **NoSQL:**
  - Key-value stores: Redis, DynamoDB.
  - Document stores: MongoDB.
  - Column-family stores: Cassandra, HBase.
  - Graph databases: Neo4j.
  - **CAP theorem:** during a network partition, a system must choose consistency or availability. **BASE** vs **ACID**.

### 12. Data warehousing and visualisation

| | OLTP | OLAP |
|---|---|---|
| Purpose | Day-to-day transactions | Analysis and decision-making |
| Data | Current and detailed | Historical and summarised |
| Schema | Normalised (3NF) | Denormalised (star or snowflake) |
| Queries | Short reads and writes | Complex, read-heavy aggregates |
| Users | Clerks and customers | Analysts and managers |
| Example | CBS posting a transaction | MSME portfolio trend analysis |

- **Inmon's definition of a warehouse:** subject-oriented, integrated, time-variant and non-volatile.
- **Inmon vs Kimball:** Inmon designs top-down (enterprise warehouse first). Kimball designs bottom-up (dimensional data marts first).
- **Schemas:**
  - **Star:** a fact table joined to denormalised dimension tables.
  - **Snowflake:** the dimensions are normalised into sub-tables.
  - **Fact constellation (galaxy):** several fact tables share dimensions.
  - Fact types: additive, semi-additive (e.g. balances) and factless facts.
  - **SCD** (slowly changing dimensions): Type 1 overwrites, Type 2 adds a new row with history and Type 3 adds a new column.
- **ETL vs ELT:** ETL extracts → transforms → loads into the warehouse. ELT loads the raw data first and transforms it in the warehouse, as on cloud platforms such as BigQuery or Snowflake. Data is often cleaned in a staging area first.
- **Storage types:**
  - A **data mart** is a departmental subset of the warehouse.
  - A **data lake** holds raw data of every type and is schema-on-read.
  - A **lakehouse** combines the two, for example with Delta Lake or Iceberg.
  - An **ODS** (operational data store) is a near-real-time integrated store.
- **OLAP operations:**
  - Roll-up aggregates upwards (drill-up).
  - Drill-down goes to finer detail.
  - **Slice** fixes one dimension.
  - **Dice** selects on two or more dimensions to form a sub-cube.
  - Pivot rotates the view.
  - Storage options: MOLAP, ROLAP and HOLAP.
- **Data mining:** classification, clustering, association rules and anomaly detection. **KDD** is the knowledge discovery process; **CRISP-DM** is a standard methodology.
- **Choosing a chart:**

| Purpose | Chart |
|---|---|
| Comparison | Bar chart |
| Trend over time | Line chart |
| Part of a whole | Pie chart (few categories) or stacked bar |
| Distribution | Histogram or box plot (shows quartiles and outliers) |
| Relationship | Scatter plot; bubble chart for 3 variables |
| Matrix intensity | Heat map |
| Geographic data | Choropleth map |
| Hierarchy | Treemap |
| KPIs | Dashboards |

  - Tools: Power BI, Tableau, Qlik, Looker, matplotlib/seaborn.
  - Good practice: start axes at zero for bar charts and avoid 3-D pie charts.

### 13. Cloud

- **Service models:** the customer manages less as you move from on-premises to SaaS.

| Model | Customer manages | Examples |
|---|---|---|
| IaaS | OS and everything above it | EC2, Compute Engine, Azure VMs |
| PaaS | Code and data only | App Engine, Elastic Beanstalk, Azure App Service |
| SaaS | Just uses the application | Gmail, Salesforce, Microsoft 365 |
| FaaS / serverless | Functions only | Lambda, Cloud Functions |
| CaaS | Containers | — |

- **Deployment models:** public, private, hybrid and community cloud. Multi-cloud means using more than one provider.
- **NIST's 5 essential characteristics:** on-demand self-service, broad network access, resource pooling, rapid elasticity and measured service.
- **Related concepts:**
  - Virtualisation: a Type 1 hypervisor runs on bare metal (ESXi, Hyper-V); a Type 2 hypervisor runs on a host OS (VirtualBox).
  - Containers (Docker) share the host kernel, while VMs each have a full OS. Kubernetes orchestrates containers.
  - Under the shared-responsibility model, the provider secures the cloud itself and the customer secures what they put in it.
- **India:** MeitY empanels cloud providers for government use. RBI's outsourcing directions also apply to cloud services **(verify latest)**.

### 14. APIs

| | REST | SOAP |
|---|---|---|
| Type | Architectural style | Protocol |
| Format | JSON, XML and others | XML only (an envelope with header and body) |
| Transport | HTTP | HTTP, SMTP and others |
| Contract | OpenAPI (optional) | WSDL (mandatory) |
| State | Stateless | Stateless or stateful |
| Security | TLS, OAuth 2.0 | WS-Security |
| Weight | Lightweight and cacheable | Heavier; used in legacy banking integrations |

- **REST constraints:** client-server, stateless, cacheable, uniform interface, layered system and, optionally, code on demand.
- **Other API styles:** GraphQL (the client chooses the fields it needs) and gRPC (Protocol Buffers over HTTP/2).
- **HTTP methods:**

| Method | Safe | Idempotent |
|---|---|---|
| GET | ✔ | ✔ |
| HEAD | ✔ | ✔ |
| OPTIONS | ✔ | ✔ |
| PUT | ✘ | ✔ |
| DELETE | ✘ | ✔ |
| POST | ✘ | ✘ (use an idempotency key for payments) |
| PATCH | ✘ | ✘ (not guaranteed) |

- **Status codes:**
  - 1xx are informational.
  - 2xx: 200 OK, 201 Created, 202 Accepted, 204 No Content.
  - 3xx: 301 Moved Permanently, 302 Found, 304 Not Modified.
  - 4xx: 400 Bad Request, **401 Unauthorized** (not authenticated), **403 Forbidden** (authenticated but not allowed), 404 Not Found, 405 Method Not Allowed, 409 Conflict, 415 Unsupported Media Type, **429 Too Many Requests**.
  - 5xx: 500 Internal Server Error, 502 Bad Gateway, 503 Service Unavailable, 504 Gateway Timeout.
- **OAuth 2.0** is an **authorisation** framework.
  - Roles: resource owner, client, authorisation server and resource server.
  - Grants:
    - Authorisation code with **PKCE** (recommended for web, SPA and mobile apps).
    - Client credentials (machine-to-machine).
    - The implicit and password grants are deprecated.
  - Token types: the access token is short-lived, and the refresh token is used to get new access tokens.
  - **OpenID Connect** adds authentication through an ID token, which is a JWT.
- **JWT:**
  - Structure: `header.payload.signature`, each part Base64url-encoded.
  - A signed JWT (JWS) is readable by anyone, so never put secrets in it. Use JWE when the payload must be encrypted.
  - Signature algorithms: HS256 (shared secret) or RS256/ES256 (key pair).
  - Validate `exp`, `iss`, `aud` and the signature, and reject `alg: none`.
  - Revoking a JWT requires short expiry times or a deny-list.
- **API security:** an API gateway, rate limiting, API keys (which identify the caller but do not authenticate a user), mTLS, input validation and the OWASP API Security Top 10 (BOLA is #1).

### 15. IoT and mobile computing

| Protocol | Transport | Model | Notes |
|---|---|---|---|
| **MQTT** | TCP (port 1883; 8883 with TLS) | Publish/subscribe through a broker | QoS 0 = at most once, 1 = at least once, 2 = exactly once; retained messages; Last Will message |
| **CoAP** | UDP (5683; DTLS on 5684) | REST request/response (GET, PUT, POST, DELETE) | For constrained devices; has an observe option |
| AMQP | TCP | Queues and exchanges | Enterprise messaging, e.g. RabbitMQ |
| XMPP / DDS | — | — | Chat and presence / real-time publish-subscribe |
| Zigbee (IEEE 802.15.4), BLE, Z-Wave | — | Short-range, low-power links | Zigbee supports mesh networks |
| LoRaWAN, NB-IoT, Sigfox | — | LPWAN: long range, low power | — |

- **IoT architecture layers:** perception (sensors and actuators) → network → middleware or processing (edge or fog) → application.
- **IoT risks:** default passwords (as exploited by the Mirai botnet), unpatched firmware and insecure protocols.
- **Mobile generations:**
  - 1G was analog.
  - 2G GSM was digital and used TDMA. GPRS and EDGE added packet data.
  - 3G used UMTS/WCDMA.
  - 4G LTE is all-IP and uses OFDMA.
  - 5G offers eMBB, URLLC and mMTC, and uses mmWave, massive MIMO and network slicing.
- **GSM architecture:**
  - MS (the phone with its SIM, identified by IMSI) → BTS → BSC → MSC.
  - The **HLR** holds permanent subscriber data, and the **VLR** holds temporary data for visiting subscribers.
  - The AuC handles authentication and the EIR holds device IMEIs.
- **Other mobile concepts:**
  - Handoff can be hard (break before make) or soft (make before break).
  - Frequency reuse in cells.
  - Mobile IP uses a home agent, a foreign agent and a care-of address.
  - Mobile operating systems: Android and iOS.
  - Mobile app types: native, hybrid and progressive web apps (PWA).
  - Mobile threats: SIM swap, malicious APKs, overlay attacks and SMS-OTP interception.

### 16. MIS, ERP and DSS

| System | Users | Decision type | Example |
|---|---|---|---|
| TPS | Operational staff | Structured | Recording a loan disbursal |
| MIS | Middle managers | Structured, periodic reports | Monthly branch NPA report |
| DSS | Middle and senior managers | **Semi-structured**, model-based what-if analysis | Credit-pricing scenarios |
| ESS / EIS | Top executives | Unstructured, strategic | KPI dashboards |
| ES (expert system) | — | — | A knowledge base plus an inference engine, e.g. a rule-based credit scoring system |

- **ERP** integrates finance, HR, procurement and supply chain on a single database (SAP, Oracle, Microsoft Dynamics).
- **Other enterprise systems:** CRM manages customer relationships and SCM manages the supply chain. BPR (business process re-engineering) redesigns processes, often before an ERP rollout.

### 17. Blockchain

- **Ledger structure:** a distributed ledger whose blocks hold a header (previous block's hash, Merkle root, timestamp and nonce) and the transactions. Changing any block breaks every later link, so the chain is tamper-evident.
- **Consensus mechanisms:**
  - **PoW** (Bitcoin) has miners solve a hash puzzle and uses a lot of energy.
  - **PoS** (Ethereum since 2022) chooses validators by stake.
  - DPoS, PBFT and Raft are used in permissioned networks.
- **Network types:** public and permissionless (Bitcoin, Ethereum); private or consortium and permissioned (Hyperledger Fabric, R3 Corda).
- **Smart contracts** are self-executing code such as Solidity programs. Oracles feed off-chain data into them.
- **Banking uses:** trade finance, KYC sharing and cross-border payments.
- **Limits:** scalability, the "blockchain trilemma" (decentralisation, security and scalability) and the "51% attack".

### 18. Banking technology (verify latest)

- **CBS (core banking solution):** a centralised system that gives "anywhere banking". Common products include Finacle and Flexcube.
- **Payment systems:**
  - **NEFT** settles in half-hourly batches and has run 24×7 since December 2019. **RTGS** settles gross in real time, has a minimum of ₹2 lakh, and has run 24×7 since December 2020. Both are run by RBI.
  - **IMPS** (NPCI) provides instant 24×7 transfers.
  - **UPI** (NPCI, 2016) uses a VPA, the device and an MPIN. Features include UPI 123PAY (feature phones), UPI Lite (small-value offline-style payments), RuPay credit cards on UPI and UPI Circle **(verify latest)**.
  - **AePS** uses an Aadhaar number, the bank's IIN and biometric authentication at micro-ATMs for cash withdrawal, deposit, balance enquiry and transfers. It is run by NPCI.
  - **BBPS** handles bill payments. **NACH** handles bulk and recurring payments. **FASTag** is built on NETC.
- **Account Aggregator:**
  - An AA is an **RBI-regulated NBFC-AA** under a 2016 Master Direction.
  - It moves data from Financial Information Providers (FIPs) to Financial Information Users (FIUs) only **with the customer's explicit consent**.
  - It is **data-blind**: it cannot read or store the data for its own use.
  - ReBIT sets the technical standards, and Sahamati is the industry alliance.
  - It enables cash-flow-based lending to MSMEs.
- **CBDC (e₹):** RBI's digital rupee. The wholesale (e₹-W) pilot began on **1 November 2022** and the retail (e₹-R) pilot on **1 December 2022**. It is a direct liability of RBI. Programmability and offline features are being piloted.
- **MSME-related platforms:**
  - **TReDS** discounts MSME receivables; the platforms include RXIL, a SIDBI–NSE venture.
  - **Udyam** registration.
  - **GeM** (government procurement).
  - **OCEN** (open credit enablement network).
  - RBI's **ULI** (Unified Lending Interface) pilot for frictionless credit.
  - **Digital lending** is governed by RBI's digital lending directions.
- **Other banking technology:** SWIFT, ISO 20022 messaging, card networks (RuPay, Visa, Mastercard), tokenisation and CoFT (card-on-file tokenisation), and the RBI regulatory sandbox.

### 19. Numerical and statistical computing

**Root finding**

| Method | Needs | Convergence | Formula |
|---|---|---|---|
| Bisection | A sign change, f(a)·f(b) < 0 | Linear; always converges | c = (a + b)/2. After n steps the error ≤ (b − a)/2ⁿ, so n ≥ log₂((b − a)/ε). |
| Regula falsi (false position) | A sign change | Linear, usually faster than bisection | c = (a·f(b) − b·f(a)) / (f(b) − f(a)) |
| Newton–Raphson | f and f′ | **Quadratic**; can diverge if f′ ≈ 0 | xₙ₊₁ = xₙ − f(xₙ)/f′(xₙ). For √N: xₙ₊₁ = (xₙ + N/xₙ)/2 |
| Secant | Two starting points, no derivative | Superlinear (order ≈ 1.618) | — |

**Numerical integration** with step h = (b − a)/n

| Rule | Formula | Condition | Exact for polynomials up to degree |
|---|---|---|---|
| Trapezoidal | (h/2)[y₀ + 2(y₁ + … + yₙ₋₁) + yₙ] | Any n | 1 |
| Simpson's 1/3 | (h/3)[y₀ + 4(odd-indexed ordinates) + 2(even interior ordinates) + yₙ] | **n even** | 3 |
| Simpson's 3/8 | (3h/8)[y₀ + 3y₁ + 3y₂ + 2y₃ + … + yₙ] | n a multiple of 3 | 3 |

**Other numerical methods**
- **Linear systems:** Gauss elimination, Gauss–Jordan, LU decomposition, and the iterative Jacobi and Gauss–Seidel methods. Gauss–Seidel converges if the matrix is diagonally dominant.
- **Interpolation:** Lagrange; Newton forward and backward differences for equally spaced data.
- **ODEs:** Euler's method is first order. Runge–Kutta (RK4) is fourth order.
- **Errors:** absolute, relative and percentage error. Round-off error comes from finite-precision arithmetic, and truncation error comes from approximating a mathematical process.

**Statistics**
- **Averages:**
  - Mean x̄ = Σx/n.
  - The median is the middle value of the sorted data. For even n, take the average of the two middle values.
  - The mode is the most frequent value.
  - Empirical relation: Mode ≈ 3 Median − 2 Mean.
  - Skewness: mean > median means right (positive) skew.
- **Spread:**
  - Range.
  - Population variance σ² = Σ(x − μ)²/N. Sample variance s² = Σ(x − x̄)²/(n − 1), using Bessel's correction.
  - SD is the square root of the variance.
  - The coefficient of variation CV = σ/μ × 100 compares relative variability.
  - The interquartile range IQR = Q3 − Q1. In a box plot, values beyond 1.5 × IQR from the quartiles are outliers.
- **Correlation and regression:**
  - Pearson's r = cov(x, y)/(σx·σy) and lies between −1 and 1.
  - Spearman's correlation is rank-based.
  - Regression of y on x: ŷ = a + bx, with b = Σ(x − x̄)(y − ȳ)/Σ(x − x̄)² and a = ȳ − b·x̄. The line passes through (x̄, ȳ).
  - r² = b_yx·b_xy, and r² is the coefficient of determination.
- **Probability distributions:**
  - Binomial: mean np, variance npq.
  - Poisson: mean = variance = λ.
  - Normal: about 68% of values lie within 1σ, 95% within 2σ and 99.7% within 3σ. The z-score z = (x − μ)/σ.
- **Hypothesis testing:**
  - H₀ is the null hypothesis and H₁ the alternative.
  - A Type I error (α) rejects a true H₀. A Type II error (β) fails to reject a false H₀.
  - The p-value is the probability of a result at least this extreme if H₀ is true. If p < α, reject H₀.
  - Common tests: the t-test (small samples), z-test, chi-square test (categorical data) and ANOVA (comparing several means).
