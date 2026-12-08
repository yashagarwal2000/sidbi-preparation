# Answers 02: Security and Infrastructure

> Banking security · Cryptography/PKI · OWASP · Zero Trust · Ransomware IR · Cloud · BCP/DR · Network security devices · API security · DPDP Act
> 10 questions: **5 × 15 marks** (Q1, Q2, Q3, Q5, Q7) and **5 × 10 marks** (Q4, Q6, Q8, Q9, Q10).
> Regulatory specifics are marked **(verify latest)**. Confirm them on official RBI, CERT-In and MeitY sources before the exam. Back to [README](README.md).

---

### Q1. Discuss the threats to internet and mobile banking and the security measures a bank should implement. (15 marks)
**Plan (2 min):**
- Define the channel and the CIA objectives.
- Threats: phishing, malware/overlay trojans, SIM swap, MITM, credential stuffing, session hijack, API abuse.
- Layered controls: customer authentication, device/app, channel, server/API, fraud monitoring, infrastructure, governance.
- Draw a defence-in-depth diagram.
- Customer awareness, regulatory angle, conclusion.

<details><summary>Model answer</summary>

#### Introduction
**Internet and mobile banking** let customers view accounts, transfer funds, pay bills and apply for loans remotely. Because the channel is open to the public Internet and runs on customer-controlled devices, the bank must protect **confidentiality, integrity and availability (CIA)**, together with **authentication and non-repudiation**.

#### Key threats
| Threat | Description |
|---|---|
| Phishing, vishing, smishing | Fake sites, calls or SMS that steal credentials and OTPs |
| Mobile malware or overlay trojans | Fake screens over the real app; SMS-reading malware |
| SIM swap | A fraudster obtains a duplicate SIM and receives the OTPs |
| Man-in-the-middle (MITM) | Interception on rogue Wi-Fi; fake certificates |
| Credential stuffing or brute force | Passwords leaked from other sites are tried at scale |
| Session hijacking | Stolen tokens or cookies |
| API abuse | Broken object-level authorization, scraping, enumeration |
| Rooted or jailbroken devices | OS protections are bypassed |
| DDoS | Channel unavailability |

#### Defence in depth
```
[Customer] → [Device/App controls] → [TLS channel] → [DDoS/WAF] → [API Gateway] → [App servers] → [CBS/DB + HSM]
     ↑ awareness        ↑ root detect, pinning      ↑ rate limit, authN/Z      ↑ FRM engine, SIEM/SOC monitoring
```

#### Security measures
1. **Strong customer authentication**
   - **Multi-factor authentication** (something you know, have and are): password or MPIN + device binding or OTP + biometrics.
   - **Risk-based (adaptive) authentication:** step up for a new device, an unusual location or a high value.
   - Device binding (SIM and device ID); cooling period and limits for a newly added beneficiary.
2. **Mobile app hardening**
   - Root/jailbreak and emulator detection, code obfuscation, anti-tampering and **RASP**.
   - Secure storage (Android Keystore, iOS Keychain); no sensitive data in logs or the cache; screenshot blocking on sensitive screens.
3. **Channel security**
   - TLS 1.2+ (prefer 1.3), strong cipher suites, **certificate pinning**, HSTS for web.
4. **Server and API security**
   - WAF, API gateway, OAuth 2.0/JWT with short expiry, **rate limiting**, input validation.
   - Authorization check on **every** object (prevents BOLA/IDOR); secure session management with idle timeout.
5. **Fraud risk management (FRM)**
   - Real-time scoring of transactions: velocity, device fingerprint, geolocation, behavioural biometrics.
   - Instant SMS/email alerts, transaction limits, and a quick "block" option for customers.
6. **Infrastructure**
   - Network segmentation, **HSMs** for keys and PINs, patch management, hardened builds.
   - Periodic **VAPT**, a 24×7 **SOC with SIEM**, and DDoS protection.
7. **Secure SDLC**
   - Threat modelling; SAST, DAST and SCA in CI/CD; code review; release approvals.
8. **Governance and customer awareness**
   - Board-approved cyber-security policy and incident reporting (verify latest RBI cyber-security and digital-payment-security directions).
   - Customer-liability framework for unauthorized transactions (verify latest).
   - Awareness campaigns: "the bank never asks for an OTP or PIN".

#### MSME use case
An MSME current-account holder uses corporate internet banking for bulk vendor payments. Apply **maker-checker workflows**, per-user limits, digitally signed bulk files, IP or device whitelisting, and alerts to the authorized signatory.

#### Advantages of the layered approach
- No single point of failure; it addresses both technical and social-engineering attacks.
- Supports regulatory compliance and customer trust.

#### Limitations
- Friction for users (balanced by risk-based authentication).
- Cost; and fraud tactics keep evolving, so controls need continuous tuning.

#### Conclusion
Securing digital banking needs **defence in depth**: strong authentication, a hardened app, encrypted channels, secure APIs, real-time fraud analytics and an aware customer, under continuous monitoring and governance.

**Examiner keywords:** CIA triad, MFA, device binding, risk-based authentication, phishing, SIM swap, MITM, TLS, certificate pinning, RASP, WAF, API gateway, rate limiting, BOLA, FRM, HSM, SIEM, SOC, VAPT, defence in depth, maker-checker, customer awareness.
</details>

---

### Q2. Compare symmetric and asymmetric encryption. Explain PKI and how digital signatures work. (15 marks)
**Plan (2 min):**
- Define encryption and its goals.
- Symmetric (AES) vs asymmetric (RSA/ECC) comparison table; hybrid encryption in TLS.
- PKI components: CA, RA, X.509 certificate, CRL/OCSP, repository; CCA in India.
- Digital signature: hash → sign with private key → verify with public key (diagram).
- Banking use cases; conclusion.

<details><summary>Model answer</summary>

#### Encryption
**Encryption** transforms plaintext into ciphertext using an algorithm and a key, so that only authorized parties can read it. Cryptography provides **confidentiality, integrity, authentication and non-repudiation**.

#### Symmetric vs asymmetric
| Basis | Symmetric | Asymmetric (public key) |
|---|---|---|
| Keys | One shared secret key | Key pair: public (shared) and private (secret) |
| Speed | Fast; suits bulk data | Slow; computationally heavy |
| Key distribution | Hard: the key must reach both sides securely | Easy: the public key can be published |
| Keys needed for n users | n(n−1)/2 | 2n |
| Algorithms | AES (128/256), ChaCha20; DES/3DES are legacy | RSA, ECC (ECDSA/ECDH), Diffie-Hellman |
| Uses | Data at rest, session encryption | Key exchange, digital signatures, certificates |

**Hybrid encryption (as in TLS):** asymmetric cryptography (an ECDHE key exchange, authenticated by the server's certificate) establishes a **session key**, and symmetric AES-GCM then encrypts the data. This combines the strengths of both.

**Hashing** (SHA-256) is different from encryption. It is a one-way, fixed-length digest used for integrity checks and for signatures.

#### Public Key Infrastructure (PKI)
PKI is the framework of **policies, roles, hardware, software and procedures** that creates, manages, distributes, revokes and validates **digital certificates**, which bind a public key to an identity.

```
               Root CA (offline, highly protected)
                    │ signs
             Intermediate / Issuing CA
          ┌─────────┴─────────┐
   Registration Authority   Certificate Repository + CRL/OCSP
   (verifies identity)       (publish, revocation status)
          │
   Subscriber (bank server, employee, customer) ← X.509 certificate
```
**Components:**
- **Certification Authority (CA):** issues and signs certificates.
- **Registration Authority (RA):** verifies the identity of the applicant.
- **X.509 certificate:** subject, public key, issuer, validity period, serial number and the CA's signature.
- **Revocation:** a CRL (Certificate Revocation List) or real-time **OCSP** checks.
- **Trust chain:** root → intermediate → end entity.
- **India:** under the IT Act, 2000, the **Controller of Certifying Authorities (CCA)** licenses CAs and operates the Root Certifying Authority of India.

#### Digital signature: how it works
```
SIGNING (sender)                          VERIFICATION (receiver)
Document ──hash(SHA-256)──> Digest H1     Received document ──hash──> H2
H1 ──encrypt with SENDER'S PRIVATE KEY──> Signature ──decrypt with SENDER'S PUBLIC KEY──> H1
Send: Document + Signature + Certificate  If H1 == H2 → valid (authentic, unaltered)
```
(Strictly, a signature is computed with the private key using the signing algorithm. "Encrypt the hash" is the classic RSA description.)
- **Authentication:** only the holder of the private key could have signed.
- **Integrity:** any change to the document changes the hash.
- **Non-repudiation:** the signer cannot later deny signing.

Signing does **not** give confidentiality. To keep the content secret, also encrypt it with the receiver's public key or a session key.

#### Banking and MSME use cases
- HTTPS for internet banking, using the server's TLS certificate.
- Digitally signed **loan agreements and sanction letters**, including Aadhaar-based eSign.
- Signed bulk payment files from corporate customers; interbank messaging secured with PKI.
- Class-based digital signature certificates for MCA and GST filings by MSMEs.
- Keys protected in **HSMs**; card PINs handled with symmetric cryptography.

#### Advantages and limitations
- Pro: scalable trust, legally recognized electronic signatures, secure key exchange.
- Con: PKI operations are complex (certificate lifecycle, revocation, expiry outages), and a lost or stolen private key is critical. Quantum computing threatens RSA/ECC, which is driving **post-quantum cryptography** standards.

#### Conclusion
Banks use **symmetric cryptography for speed and asymmetric cryptography for trust and key exchange**, anchored by a well-governed PKI and digital signatures.

**Examiner keywords:** plaintext, ciphertext, AES, RSA, ECC, key distribution, hybrid encryption, TLS, session key, SHA-256, PKI, CA, RA, X.509, CRL, OCSP, chain of trust, CCA, digital signature, non-repudiation, integrity, HSM, eSign, post-quantum.
</details>

---

### Q3. Explain the OWASP Top 10 web application security risks and the mitigations a bank should adopt. (15 marks)
**Plan (2 min):**
- What OWASP is; the Top 10 is an awareness document updated periodically (2021 list; verify the 2025 edition).
- Table: risk → banking example → mitigation.
- SDLC integration: threat modelling, SAST/DAST/SCA, WAF, pen testing, training.
- Mention the OWASP API Security Top 10.
- Conclusion.

<details><summary>Model answer</summary>

#### Introduction
**OWASP (Open Worldwide Application Security Project)** is a non-profit community that publishes free security guidance. The **OWASP Top 10** is a consensus awareness document of the most critical web application risks. It is widely used as a baseline for secure coding, testing and audits. The **2021 edition** is shown below. A **2025 edition** has been released, which adds software supply-chain failures and the mishandling of exceptional conditions and reorders the list (verify latest).

#### OWASP Top 10 (2021) with bank mitigations
| # | Risk | Banking example | Mitigations |
|---|---|---|---|
| A01 | **Broken Access Control** | Changing `/accounts/123` to `/accounts/124` shows another customer's account (IDOR) | Deny by default; server-side authorization for every object; role- and attribute-based access control; test for IDOR |
| A02 | **Cryptographic Failures** | Card or PAN data stored in plain text; weak TLS | TLS 1.2+/1.3; AES-256 at rest; keys in an HSM or KMS; strong password hashing (bcrypt/Argon2); tokenization |
| A03 | **Injection** (SQL, OS, LDAP; XSS is included here) | `' OR 1=1--` in a login field | Parameterized queries or ORM; input validation; output encoding; least-privilege DB accounts |
| A04 | **Insecure Design** | No limit on OTP retries; no beneficiary cooling period | Threat modelling; abuse cases; secure design patterns; business-logic limits |
| A05 | **Security Misconfiguration** | Default admin credentials, verbose stack traces, open cloud storage bucket | Hardened baselines (CIS); automated configuration scans; disable unused features; error handling without internal details |
| A06 | **Vulnerable and Outdated Components** | An old library with a known CVE in the loan portal | SBOM; software composition analysis in CI/CD; patch SLAs |
| A07 | **Identification and Authentication Failures** | Credential stuffing; session not invalidated at logout | MFA; account lockout or throttling; secure session IDs; timeouts; no default passwords |
| A08 | **Software and Data Integrity Failures** | Unsigned updates; tampered CI pipeline; insecure deserialization | Code and artifact signing; protected pipelines; integrity checks; avoid deserializing untrusted data |
| A09 | **Security Logging and Monitoring Failures** | A breach goes unnoticed for months | Centralized, tamper-evident logs; SIEM correlation; alerting; log retention as per regulation (verify latest) |
| A10 | **Server-Side Request Forgery (SSRF)** | A "fetch document from URL" feature is used to reach internal metadata services | Allow-list destination URLs; block internal IP ranges; network segmentation |

#### Building it into the SDLC (DevSecOps)
```
Requirements → Threat model → Secure coding standards → Code review
      → CI/CD: SAST + SCA (dependencies) + secrets scan → DAST in staging
      → Pen test / VAPT → WAF + RASP in production → SIEM monitoring → Feedback
```
- **Training:** developers learn secure coding using OWASP cheat sheets and the **ASVS** (Application Security Verification Standard).
- **APIs:** apply the **OWASP API Security Top 10** as well (for example, broken object-level authorization and unrestricted resource consumption), because mobile and open-banking channels are API-driven.
- **Vendors:** require VAPT reports and contractual security clauses from fintech and vendor applications.

**Practical note:** in a Spring Boot stack, use Spring Security with method-level authorization, prepared statements through JPA, dependency scanning in the CI pipeline, and secrets in a vault rather than in `application.yml`.

#### Advantages
- A common language among developers, auditors and regulators.
- Covers most real-world breaches cheaply when applied early in development.

#### Limitations
- An awareness list, not a complete standard: use the ASVS for depth.
- Business-logic fraud needs domain-specific controls as well.

#### Conclusion
A bank should treat the OWASP Top 10 as the **minimum baseline**, embedded across design, CI/CD, testing and monitoring, and supplement it with the ASVS, API Top 10 and regulatory requirements.

**Examiner keywords:** OWASP, broken access control, IDOR, cryptographic failures, injection, parameterized query, XSS, insecure design, threat modelling, misconfiguration, vulnerable components, SBOM, SCA, authentication failures, integrity failures, logging and monitoring, SSRF, SAST, DAST, WAF, ASVS, DevSecOps.
</details>

---

### Q4. What is Zero Trust Architecture? How can a bank implement it? (10 marks)
**Plan (2 min):**
- Define: "never trust, always verify"; why perimeter security fails (cloud, remote work, insiders).
- Principles: verify explicitly, least privilege, assume breach, micro-segmentation, continuous monitoring.
- Components: policy decision point and policy enforcement point (diagram).
- Implementation steps for a bank; challenges.

<details><summary>Model answer</summary>

#### Definition
**Zero Trust Architecture (ZTA)** is a security model that grants **no implicit trust** based on network location. Every access request, from an employee, device, application or API, is **authenticated, authorized and continuously validated** before and during access. It is described in **NIST SP 800-207**.

The traditional "castle and moat" model fails because of cloud services, remote work, third-party access, insider threats and attackers moving laterally after a breach.

#### Core principles
1. **Verify explicitly:** identity, device health, location, behaviour and risk on every request.
2. **Least-privilege access:** just-in-time and just-enough access; PAM for administrators.
3. **Assume breach:** micro-segment the network, encrypt everything and limit the blast radius.
4. **Continuous monitoring:** analytics feed back into policy decisions.

```
 User/Device ──request──> [Policy Enforcement Point (ZTNA gateway / API gateway)]
                                   │ ask
                          [Policy Decision Point: policy engine]
                           ↑ inputs: IdP + MFA, device posture (EDR/MDM),
                                     threat intel, SIEM, data classification
                                   │ allow / deny / step-up
                          → Resource (loan app, CBS, database) – per-session access
```

#### Implementation in a bank
1. **Inventory and classification:** users, devices, applications, data flows; identify the "crown jewels" (CBS, payment switches, customer data).
2. **Strong identity:** a central IdP, SSO, MFA for all users, phishing-resistant MFA for administrators, PAM with session recording.
3. **Device trust:** only managed and compliant devices (MDM/EDR posture checks).
4. **Micro-segmentation:** isolate CBS, SWIFT/payment zones and DB tiers; inter-service **mTLS** for microservices.
5. **ZTNA instead of a flat VPN:** application-level access for staff and vendors.
6. **Data protection:** encryption, DLP, tokenization.
7. **Monitoring:** SIEM/UEBA with automated response.

#### Use case
A credit officer working from home can reach only the loan-processing application (not the network), from a bank-managed laptop, after MFA. Downloading a large volume of customer records triggers a step-up check or a block.

#### Challenges
- Legacy systems without modern authentication; cost and cultural change.
- Policy complexity. Adopt it in phases, starting with identity and critical assets.

#### Conclusion
Zero trust is a **journey, not a product**. It greatly reduces lateral movement and insider risk, and it fits banks' move to cloud and remote access.

**Examiner keywords:** never trust always verify, NIST SP 800-207, least privilege, assume breach, micro-segmentation, policy engine, PDP, PEP, ZTNA, MFA, device posture, PAM, mTLS, continuous verification, lateral movement.
</details>

---

### Q5. Prepare a ransomware incident-response plan for a financial institution. (15 marks)
**Plan (2 min):**
- Define ransomware (encryption + double extortion) and why banks are targets.
- IR lifecycle: Preparation → Detection & Analysis → Containment → Eradication → Recovery → Lessons learned.
- Roles and communication: IR team, CISO, legal, PR; reporting to CERT-In and RBI (verify latest).
- The ransom-payment stance; backups (3-2-1, immutable); timeline diagram.
- Conclusion.

<details><summary>Model answer</summary>

#### Introduction
**Ransomware** is malware that **encrypts data or systems and demands payment** for decryption. Modern attacks also **steal data first and threaten to leak it (double extortion)**. Common entry points are phishing, exposed RDP or VPN, unpatched internet-facing systems and compromised vendors. Financial institutions face systemic, regulatory and reputational impact.

The plan below follows the **NIST incident-handling lifecycle (SP 800-61; verify the latest revision)**.

```
[Preparation] → [Detection & Analysis] → [Containment] → [Eradication] → [Recovery] → [Post-incident review]
       ↑______________________________ lessons learned ____________________________________|
```

#### 1. Preparation (before an incident)
- **IR policy and ransomware playbook**, approved by the board or its IT/risk committee. Roles in a RACI.
- **IR team:** CISO (lead), SOC, IT infrastructure, application owners, legal and compliance, corporate communications, business heads, external forensics partner.
- **Backups:** follow **3-2-1** (3 copies, 2 media, 1 offsite), with **immutable or offline** copies, regular restore tests and backup credentials isolated from the domain.
- **Hardening:** patching, MFA everywhere (especially remote access and administrators), EDR on all endpoints, least privilege, segmentation, disabling unused RDP, email filtering, application allow-listing.
- **Visibility:** SIEM with ransomware use cases (mass file renames, shadow-copy deletion, unusual SMB traffic), and log retention as per regulation (verify latest).
- An **out-of-band communication** channel, an up-to-date contact list (regulators, CERT-In, police cyber cell, insurer), and **tabletop exercises and drills**.

#### 2. Detection and analysis
- Triggers: EDR or SIEM alerts, ransom notes, user reports of inaccessible files, sudden CPU or disk spikes.
- **Triage:** confirm the incident; identify the variant, affected systems, scope and whether data was exfiltrated. Assign a severity level.
- Start an **incident log** (timeline, actions, evidence) and preserve memory images and logs for forensics.

#### 3. Containment
- **Short term:** isolate infected hosts from the network (EDR network isolation), disable compromised accounts, block command-and-control IPs and domains, and segment off critical systems (CBS, payment gateways).
- **Do not** power off machines carelessly, because volatile evidence would be lost.
- Protect the backups: verify they are untouched and disconnect them if at risk.

#### 4. Eradication
- Identify the **root cause and initial access vector**; remove the malware and any persistence (scheduled tasks, backdoors).
- Reset credentials, especially privileged and service accounts; rotate keys; patch the exploited vulnerability.
- Rebuild affected systems from **known-good images** rather than "cleaning" them.

#### 5. Recovery
- Restore from clean, verified backups in **priority order from the BIA**: payments and CBS first, then customer channels, then internal systems, within the **RTO/RPO** targets.
- Validate data integrity and reconcile transactions; keep enhanced monitoring for re-infection.
- Invoke the **BCP/DR site** if the primary site cannot recover in time.

#### 6. Communication and regulatory reporting
- **CERT-In:** report cyber incidents within the mandated window. The CERT-In Directions of April 2022 specify **6 hours** from noticing the incident (verify latest).
- **RBI:** report to the regulator as per its cyber-security incident-reporting requirements (verify latest timelines and format).
- **DPDP Act 2023:** if personal data is breached, notify the Data Protection Board and the affected data principals (verify latest Rules).
- Law enforcement (cyber crime cell), the cyber insurer, customers and the media: through approved spokespersons only.

#### 7. Ransom payment stance
- Policy: **do not pay by default**. Payment does not guarantee decryption, funds criminal activity, may breach sanctions or other laws, and invites repeat attacks. Any decision rests with the board, after legal advice.

#### 8. Post-incident activity
- Root-cause analysis, a lessons-learned meeting, a report to the board and regulator, playbook updates, control improvements and awareness training.

#### Conclusion
**Preparation decides the outcome.** Immutable backups, EDR, MFA, segmentation and a rehearsed playbook with timely CERT-In and RBI reporting let a bank contain ransomware and recover within its RTO without paying.

**Examiner keywords:** ransomware, double extortion, NIST SP 800-61, preparation, detection, triage, containment, eradication, recovery, lessons learned, playbook, EDR, SIEM, 3-2-1 backup, immutable backup, forensics, chain of custody, CERT-In 6 hours, RBI reporting, BIA, RTO, RPO, tabletop exercise.
</details>

---

### Q6. Discuss the cloud service and deployment models, and the key risks and regulatory considerations for cloud adoption in banks. (10 marks)
**Plan (2 min):**
- Define cloud (NIST characteristics); IaaS/PaaS/SaaS; public/private/hybrid/community.
- Benefits for banks.
- Risks: security, concentration, lock-in, data residency, misconfiguration.
- Regulation: RBI outsourcing directions, payment-data localisation, audit rights, exit plan (verify latest).
- The shared-responsibility model; conclusion.

<details><summary>Model answer</summary>

#### Definition
**Cloud computing** provides on-demand network access to a shared pool of configurable resources: compute, storage and applications. Its NIST characteristics are on-demand self-service, broad network access, resource pooling, rapid elasticity and measured service.

#### Service models (shared responsibility)
```
             On-prem    IaaS       PaaS       SaaS
Application   Bank      Bank       Bank       CSP
Runtime/OS    Bank      Bank       CSP        CSP
Hardware      Bank      CSP        CSP        CSP
Data & access → always the BANK's responsibility
```
- **IaaS:** VMs and storage (for example, hosting a DR environment).
- **PaaS:** managed databases and Kubernetes (for example, a lending microservices platform).
- **SaaS:** email, CRM, HRMS.

**Deployment models:**
- **Public:** shared CSP infrastructure.
- **Private:** dedicated to one bank.
- **Hybrid:** the core stays on-premises and the digital channels run in the cloud.
- **Community:** shared by institutions with common needs. A financial-sector community cloud has been proposed in India (verify latest).

#### Benefits
Elasticity for peak loads, faster time-to-market, a pay-per-use cost model, managed security services and built-in analytics and AI capability.

#### Risks
- **Data security and privacy:** multi-tenancy, and misconfiguration (a frequent cause of cloud breaches).
- **Data residency and sovereignty:** foreign legal reach over data.
- **Vendor lock-in and concentration risk:** many banks depending on a few CSPs.
- **Reduced visibility and control;** audit difficulties; CSP outages.
- **Skills gap** and cost overruns without FinOps.

#### Regulatory considerations (verify latest)
- RBI's Master Direction on **outsourcing of IT services** (2023): board-approved policy, due diligence, contracts with **audit and access rights for the bank and RBI**, **exit strategy**, and no outsourcing of core management functions (verify latest).
- RBI's directive on **storage of payment system data** (2018): payment data to be stored only in India (verify latest).
- **MeitY empanelment** of cloud service providers for government and regulated workloads (verify applicability).
- The **DPDP Act 2023** and its Rules for personal data (verify latest).
- Cyber-security framework requirements: encryption with bank-controlled keys (BYOK/HSM), logging to the bank's SOC, and incident reporting.

#### Conclusion
Banks should adopt cloud in a **risk-based, phased** way: hybrid, India-region hosting, strong encryption and key control, multi-cloud or exit planning, and full regulatory compliance.

**Examiner keywords:** IaaS, PaaS, SaaS, public, private, hybrid, community cloud, elasticity, shared responsibility, multi-tenancy, data localisation, vendor lock-in, concentration risk, exit strategy, audit rights, RBI outsourcing, BYOK, MeitY empanelment.
</details>

---

### Q7. Explain Business Continuity Planning and Disaster Recovery for a bank. Define RPO and RTO and describe DR strategies. (15 marks)
**Plan (2 min):**
- BCP vs DRP definitions; the BIA as the starting point.
- RPO, RTO and MTPD with a timeline diagram.
- DR strategies: cold, warm, hot, active-active; the three-site (DC–near DR–far DR) architecture; sync vs async replication.
- Testing (drills), governance, a tiering table, the Kafka/microservices hook.
- Conclusion.

<details><summary>Model answer</summary>

#### Definitions
- **Business Continuity Planning (BCP):** an organisation-wide plan to keep **critical business functions** running during and after a disruption (pandemic, fire, cyber attack, power failure). It covers people, processes, premises, technology and suppliers.
- **Disaster Recovery Plan (DRP):** the **IT subset** of the BCP. It covers restoring systems, applications and data at an alternate site within agreed time limits.

#### Business Impact Analysis (BIA)
Identify the critical processes (payments, CBS, treasury, loan disbursement), their dependencies, and the impact of downtime over time (financial, regulatory, reputational). The BIA sets the recovery priorities and targets.

#### Key metrics
```
         Last good backup/replica         DISASTER                 Service restored
  ───────────●──────────────────────────────✖────────────────────────────●──────────> time
             |<──────── RPO (data loss) ────>|<──────── RTO (downtime) ───>|
                                             |<───── MTPD (max tolerable) ─────────>|
```
- **RPO (Recovery Point Objective):** the maximum acceptable **data loss**, measured as time. An RPO of 15 minutes means backups or replication must be at most 15 minutes old.
- **RTO (Recovery Time Objective):** the maximum acceptable **downtime** before service is restored.
- **MTPD / MTD (Maximum Tolerable Period of Disruption):** beyond this, the impact is unacceptable. The RTO must be shorter than the MTPD.
- Lower RPO and RTO mean higher cost.

#### DR strategies
| Strategy | Description | RTO/RPO | Cost |
|---|---|---|---|
| Backup and restore (cold site) | Space and power only; restore from backups | Days / hours | Low |
| Warm site / pilot light | Core infrastructure ready, data replicated periodically; scale up on disaster | Hours / minutes–hours | Medium |
| Hot site (warm standby) | Fully equipped, near-real-time replication; switchover | Minutes / near zero | High |
| Active-active | Both sites serve live traffic; traffic is redirected on failure | Near zero / near zero | Highest |

#### Replication
- **Synchronous:** a write is committed at both sites before it is acknowledged, giving an RPO of about 0. Limited by distance and latency.
- **Asynchronous:** the remote copy lags slightly, so a small RPO exists, but it works over long distances.

#### Three-site architecture (common in banks)
```
  [Primary DC] ══sync══> [Near DR site (same metro, low latency)] ──async──> [Far DR (different seismic zone)]
       RPO≈0 for near site                                        protects against regional disaster
```

#### Tiering example
| Tier | Systems | Indicative target |
|---|---|---|
| Tier 1 | CBS, payment systems, internet/mobile banking | Lowest RTO/RPO (minutes) |
| Tier 2 | Loan origination, treasury | Hours |
| Tier 3 | HRMS, intranet, MIS | A day or more |
(The actual targets come from the bank's BIA and regulatory expectations; verify latest RBI guidance.)

#### Testing and governance
- **DR drills** at regular intervals, including actually running production from the DR site, as expected by RBI (verify latest frequency).
- Board-approved BCP policy; a BCP coordinator; call trees; alternate work sites and remote work; supplier BCP assurance.
- Review after every drill or incident; update the plan whenever the architecture changes.

#### Technology hook
In a microservices setup, stateless services in containers (Docker/Rancher/Kubernetes) are redeployed at the DR site from the CI/CD pipeline and image registry. **Kafka** clusters are replicated cross-site (for example, with MirrorMaker 2), and databases use native replication. DNS or global load balancing performs the failover, and health checks support the RTO.

#### Advantages
Regulatory compliance, customer trust, reduced financial loss and resilience against cyber and natural events.

#### Limitations
High cost; plans go stale if untested; split-brain and data-consistency issues in active-active designs; dependency on people and vendors.

#### Conclusion
An effective BCP/DR starts with the BIA, sets realistic **RPO/RTO** per tier, uses the right replication and site strategy, and above all is **tested regularly**.

**Examiner keywords:** BCP, DRP, BIA, RPO, RTO, MTPD, cold site, warm site, hot site, active-active, synchronous replication, asynchronous replication, near DR, far DR, DR drill, failover, failback, tiering, call tree, resilience.
</details>

---

### Q8. Differentiate between a firewall, an IDS and an IPS. Where would you place them in a bank network? (10 marks)
**Plan (2 min):**
- Definitions; firewall types (packet filter, stateful, proxy, NGFW, WAF).
- IDS (NIDS/HIDS; signature vs anomaly) vs IPS (inline, blocks).
- Comparison table; placement diagram (perimeter, DMZ, internal segments).
- Conclusion: layered use.

<details><summary>Model answer</summary>

#### Definitions
- **Firewall:** enforces an **access-control policy** between networks by allowing or denying traffic using rules (IP addresses, ports, protocols, applications).
  - Types: packet filter (stateless), **stateful inspection**, application proxy, **next-generation firewall (NGFW)** with application awareness and built-in IPS, and the **web application firewall (WAF)** for HTTP attacks such as SQL injection and XSS.
- **IDS (Intrusion Detection System):** **monitors** traffic or hosts and **alerts** on suspicious activity. It is passive and sits out of band (it receives a copy of the traffic).
  - **NIDS** watches network traffic; **HIDS** watches a server's logs and files.
- **IPS (Intrusion Prevention System):** sits **inline** and **detects and blocks** malicious traffic in real time (drop packets, reset connections).

**Detection methods:**
- **Signature-based:** known patterns; low false positives, but misses zero-day attacks.
- **Anomaly or behaviour-based:** deviation from a baseline; can catch new attacks, but has more false positives.

#### Comparison
| Basis | Firewall | IDS | IPS |
|---|---|---|---|
| Primary role | Allow/deny by policy | Detect and alert | Detect and prevent |
| Placement | Inline at boundaries | Out of band (SPAN/TAP) | Inline |
| Inspection depth | Headers (L3/L4); NGFW/WAF up to L7 | Deep packet inspection | Deep packet inspection |
| Effect on traffic | Blocks disallowed traffic | None (passive) | Blocks attacks; adds latency |
| Risk | Rule misconfiguration | Alert fatigue | False positives block legitimate traffic |

#### Placement in a bank
```
Internet ─> [DDoS protection] ─> [Perimeter firewall/NGFW + IPS] ─> DMZ: [WAF] ─> [Web/API servers]
                                                                     │
                                              [Internal firewall] ───┘
                                                     │
              Internal zones: [App tier] ─[FW]─ [CBS/DB tier]    [Payment/SWIFT zone (isolated)]
              NIDS sensors on core switches; HIDS/EDR on servers → all alerts → SIEM / SOC
```

#### Use case
An SQL-injection attempt on the loan portal is blocked by the WAF. A port scan from the Internet is dropped by the firewall. An IDS sensor in the CBS zone flags unusual lateral SMB traffic, and the SOC investigates.

#### Conclusion
They are **complementary, not alternatives**. Firewalls control access, IPS blocks known attacks inline and IDS gives visibility. Together with SIEM, they form defence in depth.

**Examiner keywords:** packet filtering, stateful inspection, NGFW, WAF, DMZ, IDS, IPS, NIDS, HIDS, signature-based, anomaly-based, inline, out-of-band, false positive, deep packet inspection, SIEM, defence in depth.
</details>

---

### Q9. How would you secure APIs in a banking environment? Explain OAuth 2.0, JWT and rate limiting. (10 marks)
**Plan (2 min):**
- Why APIs (mobile, open banking, partners) are an attack surface; the OWASP API Top 10.
- OAuth 2.0 roles and grants (authorization code + PKCE, client credentials) with a diagram.
- JWT structure and validation rules.
- Rate limiting (token bucket, 429); other controls (mTLS, gateway, validation, logging).

<details><summary>Model answer</summary>

#### Context
Banks expose APIs to mobile apps, fintech partners, account aggregators and internal microservices. Major risks (from the **OWASP API Security Top 10**) include broken object-level authorization, broken authentication, excessive data exposure and unrestricted resource consumption.

#### OAuth 2.0: delegated authorization framework
**Roles:**
- **Resource owner:** the customer.
- **Client:** the app.
- **Authorization server:** issues tokens.
- **Resource server:** the bank's API.
```
Customer → Mobile App ──(1) redirect + PKCE──> Authorization Server (login + MFA + consent)
Mobile App <──(2) authorization code─────────
Mobile App ──(3) code + verifier──> Authorization Server ──(4) access token (+ refresh token)
Mobile App ──(5) API call with "Authorization: Bearer <token>"──> Resource Server (validates token, scopes)
```
**Grants:**
- **Authorization Code + PKCE** for user-facing apps.
- **Client Credentials** for service-to-service calls.
- The implicit and password grants are discouraged.

**Scopes** (for example, `accounts.read`) enforce least privilege. **OpenID Connect** adds an identity layer (ID token) on top of OAuth 2.0.

#### JWT (JSON Web Token)
Structure: `header.payload.signature`, each part Base64URL-encoded.
- **Header:** the algorithm (for example, RS256).
- **Payload:** claims such as `sub`, `iss`, `aud`, `exp`, `scope`.
- **Signature:** proves integrity.

**Validation rules:**
- Verify the signature with the trusted public key (from a JWKS endpoint); reject `alg: none` and unexpected algorithms.
- Check `exp`, `iss` and `aud`.
- Keep tokens **short-lived**, use refresh-token rotation, and allow revocation (or opaque tokens with introspection) for high-risk operations.
- The payload is **encoded, not encrypted**, so never put PAN, passwords or other sensitive data in it (use JWE if encryption is needed).

#### Rate limiting
Limit requests per client, user or IP per time window to stop brute force, scraping and DoS.
- **Algorithms:** token bucket (allows bursts), leaky bucket, fixed window, sliding window.
- Respond with **HTTP 429 Too Many Requests** and a `Retry-After` header.
- Apply tighter limits on sensitive endpoints such as OTP, login and beneficiary addition.

#### Other controls
- **API gateway:** central authentication, throttling and logging.
- **mTLS** for partners and service-to-service calls.
- Schema validation, object-level authorization checks and **idempotency keys** for payments.
- Secrets in a vault; API inventory (no "shadow APIs"); logs to SIEM; regular API penetration testing.

**Practical note:** a Spring Cloud Gateway or Spring Security resource-server setup validates JWTs once at the edge and passes the identity to downstream microservices.

#### Conclusion
API security combines **strong token-based authentication and authorization, strict validation, throttling and monitoring**, and is enforced centrally at the gateway.

**Examiner keywords:** OWASP API Top 10, BOLA, OAuth 2.0, authorization server, resource server, authorization code, PKCE, client credentials, scopes, OpenID Connect, JWT, claims, signature, exp, aud, JWKS, refresh token, rate limiting, token bucket, HTTP 429, mTLS, API gateway, idempotency.
</details>

---

### Q10. Discuss the key provisions of the Digital Personal Data Protection (DPDP) Act, 2023 and their implications for a lending institution. (10 marks)
**Plan (2 min):**
- Purpose; key definitions (data principal, data fiduciary, processor, consent manager, SDF, Data Protection Board).
- Obligations: notice, consent, purpose limitation, security safeguards, breach notification, retention/erasure.
- Rights of data principals; penalties (verify latest).
- Lender implications: loan journey, LSPs/DSAs, AA data, retention vs KYC laws, children's data.
- Rules status (verify latest); conclusion.

<details><summary>Model answer</summary>

#### Introduction
The **Digital Personal Data Protection Act, 2023** is India's law on processing **digital personal data**. It balances an individual's right to protect their data with the need to process it for lawful purposes. Implementation details are in the **DPDP Rules**, which have phased commencement timelines (verify latest notification status and dates).

#### Key definitions
- **Data Principal:** the individual the data relates to (for example, the MSME proprietor or a guarantor).
- **Data Fiduciary:** decides the purpose and means of processing (the lender).
- **Data Processor:** processes data on the fiduciary's behalf (a cloud provider, a lending service provider, a collection agency).
- **Consent Manager:** a registered entity that helps principals give, manage and withdraw consent.
- **Significant Data Fiduciary (SDF):** notified by the government based on volume, sensitivity and risk. It has extra duties: a DPO based in India, an independent data auditor, and DPIAs.
- **Data Protection Board of India (DPB):** the adjudicating body.

#### Main obligations of a data fiduciary
1. **Notice and consent:** clear notice of the data collected and its purpose. Consent must be **free, specific, informed, unconditional and unambiguous, by clear affirmative action**, and as easy to withdraw as to give. Certain **legitimate uses** (for example, compliance with law) do not need consent.
2. **Purpose limitation and data minimisation:** use data only for the stated purpose.
3. **Accuracy**, where the data is used for decisions such as credit.
4. **Reasonable security safeguards:** encryption, access control, logging.
5. **Breach notification** to the DPB **and** to each affected data principal (verify the format and timelines in the Rules).
6. **Erasure** once the purpose is served, unless retention is required by law.
7. **Children's data:** verifiable parental consent; no tracking or targeted advertising.
8. **Grievance redressal** and published contact details.

**Rights of data principals:** access to a summary of their data, correction and erasure, grievance redressal, and nominating another person to exercise their rights.

**Penalties:** monetary, up to **₹250 crore** per instance for failing to take reasonable security safeguards, with other caps for other breaches (verify the latest schedule).

**Cross-border transfer:** permitted, except to countries restricted by government notification (verify latest).

#### Implications for a lender
- **Redesign the loan journey's consent flows:** separate, granular consents (application processing vs marketing), and record keeping as proof of consent.
- **Interplay with other laws:** RBI KYC and record-retention rules and digital-lending directions apply alongside the Act; where another law requires retention, the data is retained (verify latest).
- **Third parties:** contracts with LSPs, DSAs and collection agencies must impose processor obligations; audit them.
- **Data from account aggregators** stays within the consent's purpose and duration.
- **Security and breach readiness:** align DPDP breach notification with CERT-In and RBI reporting.
- **Data inventory and retention schedules;** a possible SDF designation; privacy-by-design in new systems.

#### Conclusion
For lenders, the DPDP Act turns data protection into a **board-level compliance and trust issue**. Consent management, minimisation, strong security and vendor governance are the core responses.

**Examiner keywords:** DPDP Act 2023, data principal, data fiduciary, data processor, consent manager, significant data fiduciary, Data Protection Board, notice, consent, legitimate use, purpose limitation, data minimisation, breach notification, erasure, children's data, DPO, DPIA, penalties, cross-border transfer, DPDP Rules.
</details>
