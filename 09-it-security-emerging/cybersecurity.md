# Cybersecurity (30 MCQs)

← [Chapter 09 notes](README.md) · **Aim for ≤ 70 s per question.** A wrong answer costs ¼ of the question's marks, so skip a question if you can't eliminate at least two options.

The numeric answers (key counts, RSA and Diffie–Hellman) were checked with Python. Regulatory details are marked **(verify latest)**; recheck them against the official sources before the exam.

---

### Q1. An attacker intercepts a loan disbursal message in transit and changes the amount from ₹5 lakh to ₹50 lakh. Which security property does this attack primarily violate?
(a) Confidentiality (b) Integrity (c) Availability (d) Non-repudiation (e) Accountability

<details><summary>Solution</summary>

**Answer: (b)**
The attacker made an unauthorised **modification**, which violates integrity. Confidentiality (a) would be violated if the attacker only *read* the message. Integrity is protected with hashes, MACs and digital signatures.
**Concept:** The CIA triad:
- Confidentiality: protected by encryption.
- Integrity: protected by hashes, MACs and signatures.
- Availability: protected by redundancy and anti-DDoS measures.
</details>

### Q2. A group of 50 users must be able to communicate privately in any pair. How many secret keys does a symmetric scheme need, and how many keys in total (public and private) does an asymmetric scheme need?
(a) 2500 and 50 (b) 1225 and 50 (c) 1225 and 100 (d) 100 and 1225 (e) 49 and 100

<details><summary>Solution</summary>

**Answer: (c)**
- **Symmetric:** each pair needs its own shared key, so n(n − 1)/2 = 50 × 49 / 2 = 1225 keys.
- **Asymmetric:** each user needs one key pair, so 2n = 100 keys, or 50 key pairs.

Option (b) counts only the 50 key pairs, not the individual keys.
**Concept:** This key-distribution problem is why real systems use asymmetric cryptography to exchange keys and symmetric cryptography to encrypt bulk data.
</details>

### Q3. Which statement about AES-256 is correct?
(a) It uses a 128-bit block and 14 rounds. (b) It uses a 256-bit block and 14 rounds. (c) It uses a 128-bit block and 10 rounds. (d) It uses a 256-bit block and 16 rounds. (e) It uses a 64-bit block and 16 Feistel rounds.

<details><summary>Solution</summary>

**Answer: (a)**
AES (Rijndael) always uses a **128-bit block**. The key size sets the number of rounds: 128-bit keys use 10 rounds, 192-bit keys use 12 and 256-bit keys use 14. Option (b) confuses key size with block size. Option (e) describes DES.
**Concept:** AES is a substitution–permutation network, not a Feistel cipher. Each round has four steps: SubBytes, ShiftRows, MixColumns and AddRoundKey. The last round omits MixColumns.
</details>

### Q4. DES takes a 64-bit key as input. What is its effective key length?
(a) 64 bits (b) 48 bits (c) 112 bits (d) 56 bits (e) 128 bits

<details><summary>Solution</summary>

**Answer: (d)**
Eight of the 64 bits are parity bits, which leaves 56 effective key bits. Option (b), 48 bits, is the size of each **round subkey**. Option (c), 112 bits, is roughly the effective security of 3-key Triple DES (168 nominal bits) because of the meet-in-the-middle attack.
**Concept:** DES is a Feistel cipher with a 64-bit block, a 56-bit key and 16 rounds. It was broken by brute force in 1998–99. 3DES has been deprecated, and NIST disallowed it for encryption after 2023.
</details>

### Q5. In a toy RSA system, p = 5, q = 11 and the public exponent e = 3. What is the private exponent d?
(a) 7 (b) 13 (c) 37 (d) 40 (e) 27

<details><summary>Solution</summary>

**Answer: (e)**
- n = 55 and φ(n) = (5 − 1)(11 − 1) = 40.
- d is the value for which e·d ≡ 1 (mod 40). Since 3 × 27 = 81 = 2 × 40 + 1, d = 27.

To check, encrypt m = 2: c = 2³ mod 55 = 8. Decrypting gives 8²⁷ mod 55 = 2. Option (d) is φ(n), not d.
**Concept:** RSA security rests on how hard it is to factor n. Encryption is c = mᵉ mod n and decryption is m = cᵈ mod n.
</details>

### Q6. Two parties run Diffie–Hellman with public prime p = 23 and generator g = 5. Alice's secret is a = 6 and Bob's secret is b = 15. What shared key do they compute?
(a) 8 (b) 19 (c) 2 (d) 12 (e) 4

<details><summary>Solution</summary>

**Answer: (c)**
- Alice sends A = 5⁶ mod 23 = 8.
- Bob sends B = 5¹⁵ mod 23 = 19.
- Alice computes the key as B⁶ mod 23 = 2, and Bob gets the same value from A¹⁵ mod 23 = 2.

Options (a) and (b) are the **public** values the parties exchange, not the shared key.
**Concept:** Diffie–Hellman provides key agreement only; it does not encrypt and does not authenticate either party. Unauthenticated DH is open to a man-in-the-middle attack, so it is combined with signatures or certificates, as in TLS.
</details>

### Q7. Why is ECC often preferred over RSA for mobile devices, smart cards and IoT?
(a) ECC gives comparable security with much smaller keys. For example, a 256-bit ECC key is roughly as strong as a 3072-bit RSA key, which means less computation, bandwidth and storage. (b) ECC is a symmetric cipher and is therefore faster. (c) ECC does not need any private key. (d) ECC is immune to all quantum attacks. (e) ECC keys never need to be protected.

<details><summary>Solution</summary>

**Answer: (a)**
ECC relies on the elliptic-curve discrete logarithm problem, so it needs far fewer key bits than RSA for the same strength. Option (d) is false: Shor's algorithm breaks both RSA and ECC. This is why NIST has standardised post-quantum algorithms such as ML-KEM (Kyber) and ML-DSA (Dilithium).
**Concept:** ECDHE is used for key exchange and ECDSA or EdDSA for signatures. Both are standard in TLS 1.3.
</details>

### Q8. Why is MD5 unsuitable for digital signatures and certificates?
(a) Its 256-bit output is too long. (b) Practical collisions can be found, so its collision resistance is broken. (c) MD5 output can be decrypted back to the original input. (d) MD5 is a symmetric cipher, not a hash. (e) MD5's preimage resistance is broken, so any hash can be inverted instantly.

<details><summary>Solution</summary>

**Answer: (b)**
Practical MD5 collisions have been known since 2004. A forged certificate based on an MD5 collision has been seen in a real attack, by the Flame malware in 2012. A hash is one-way, so it is never "decrypted" (c). MD5's output is 128 bits, so (a) is wrong. Practical preimage attacks on MD5 are still not feasible, so (e) overstates the weakness.
**Concept:** A secure hash needs preimage resistance, second-preimage resistance and collision resistance. Output sizes:
- MD5: 128 bits.
- SHA-1: 160 bits; collision shown in 2017.
- SHA-256: 256 bits.
</details>

### Q9. What is the best way for a bank application to store customer login passwords?
(a) Encrypt them with AES and keep the key in the same database. (b) Hash them with SHA-256, unsalted. (c) Hash them with MD5 and one global salt. (d) Hash them with Argon2id or bcrypt, using a unique random salt for each user. (e) Base64-encode them.

<details><summary>Solution</summary>

**Answer: (d)**
A slow, adaptive, memory-hard or iterated hash with a per-user salt defeats rainbow tables and makes brute-force attacks expensive. Option (b) is fast and unsalted, so it is open to rainbow tables and GPU cracking. Option (e) is an encoding, not protection. Option (a) can be reversed by anyone who obtains the key.
**Concept:** Passwords should be stored with a one-way, salted, slow function such as Argon2id, scrypt, bcrypt or PBKDF2. They should never be encrypted.
</details>

### Q10. Alice digitally signs a document. Which key does Bob use to verify the signature?
(a) Bob's private key (b) Alice's private key (c) Bob's public key (d) A shared session key (e) Alice's public key

<details><summary>Solution</summary>

**Answer: (e)**
Alice signs the document's hash with **her private key**, and anyone can verify the signature with **her public key**. Option (b) is the key used to *create* the signature; Bob never has it.
**Concept:** A digital signature provides integrity, authentication and non-repudiation, but **not** confidentiality. In India, electronic signatures are legally recognised under Section 3 of the IT Act 2000 (digital signatures) and Section 3A (electronic signatures such as Aadhaar eSign).
</details>

### Q11. Alice wants to send a message to Bob that only Bob can read and that Bob can prove came from Alice. What should she do?
(a) Sign the message hash with Alice's private key, then encrypt with Bob's public key. (b) Encrypt with Alice's public key. (c) Encrypt with Bob's private key. (d) Sign with Bob's public key. (e) Sign with Alice's public key, then encrypt with Bob's private key.

<details><summary>Solution</summary>

**Answer: (a)**
- Alice's private key gives authenticity and non-repudiation.
- Bob's public key gives confidentiality, because only Bob can decrypt.

The other options use keys the sender can't hold (b, c), or apply the wrong key to each operation (d, e). In practice, systems use hybrid encryption such as PGP or S/MIME: a random AES session key encrypts the data, and Bob's public key encrypts the session key.
**Concept:** Encrypt with the **recipient's public** key. Sign with the **sender's private** key.
</details>

### Q12. Which of these is NOT contained in a standard X.509 digital certificate?
(a) The subject's public key (b) The issuer (CA) name (c) The validity period, as Not Before and Not After dates (d) The CA's digital signature (e) The subject's private key

<details><summary>Solution</summary>

**Answer: (e)**
A certificate binds an identity to a **public** key and is signed with the CA's private key. The subject's private key never leaves the subject; it is often stored in an HSM or smart card.
**Concept:** PKI components:
- CA: issues certificates.
- RA: verifies identity.
- CSR: the request sent to the CA.
- CRL or OCSP: revocation checks. A CRL is a periodic list; OCSP gives a real-time status.
- Chain of trust: root → intermediate → leaf. In India, the Controller of Certifying Authorities (CCA) licenses CAs under the IT Act.
</details>

### Q13. Which statement about TLS 1.3 is correct?
(a) It still supports static RSA key exchange. (b) A full handshake takes 1 round trip, and key exchange always uses ephemeral (EC)DHE, so it provides forward secrecy. (c) It uses MD5 for record integrity. (d) The server certificate is always sent in plaintext. (e) A full handshake needs 2 round trips, as in TLS 1.2.

<details><summary>Solution</summary>

**Answer: (b)**
TLS 1.3 removed static RSA key exchange, CBC-mode ciphers, RC4, SHA-1 and MD5. It allows only AEAD ciphers such as AES-GCM and ChaCha20-Poly1305. The handshake is 1-RTT, with optional 0-RTT resumption, which is open to replay. The server certificate is encrypted, so (d) is false. Option (e) describes TLS 1.2.
**Concept:** Asymmetric cryptography (ECDHE and certificate signatures) authenticates the parties and agrees a key. Symmetric AEAD encryption then protects the bulk data.
</details>

### Q14. In the OWASP Top 10 (2021 edition), which category is ranked first?
(a) Injection (b) Cryptographic Failures (c) Security Misconfiguration (d) Broken Access Control (e) Cross-Site Scripting

<details><summary>Solution</summary>

**Answer: (d)**
The 2021 ranking is:
1. A01 Broken Access Control.
2. A02 Cryptographic Failures.
3. A03 Injection (XSS is now part of this category).
4. A04 Insecure Design.
5. A05 Security Misconfiguration.
6. A06 Vulnerable and Outdated Components.
7. A07 Identification and Authentication Failures.
8. A08 Software and Data Integrity Failures.
9. A09 Security Logging and Monitoring Failures.
10. A10 SSRF.

Injection (a) was ranked #1 in 2017. OWASP has published a newer edition (2025); check whether its ranking has changed (verify latest).
**Concept:** Broken access control includes IDOR (insecure direct object references), privilege escalation and missing function-level authorisation.
</details>

### Q15. A login API builds its query like this:

```java
String q = "SELECT * FROM accounts WHERE user_id = '" + uid + "' AND pin = '" + pin + "'";
```
An attacker enters the user ID `admin' -- `. What is the primary fix?
(a) Validate the input with client-side JavaScript. (b) Serve the page over HTTPS. (c) Use a `PreparedStatement` with bound parameters, and run the query under a least-privilege database account. (d) Hash the PINs. (e) Only hide database error messages.

<details><summary>Solution</summary>

**Answer: (c)**
The input `admin' -- ` closes the string literal, and `--` turns the PIN check into a comment, so the attacker bypasses authentication. Parameterised queries keep code and data separate. Option (a) is easily bypassed, because attackers call the API directly. Options (b) and (d) are good practices but do not stop SQL injection.
**Concept:** Defences against SQL injection include parameterised queries or ORM bind variables, allow-list input validation, least privilege and a WAF as defence in depth.
</details>

### Q16. An attacker posts a comment containing `<script>` on a bank's community forum. The server saves it, and the script runs in the browser of every user who later views the page. What type of attack is this?
(a) Reflected XSS (b) DOM-based XSS (c) CSRF (d) Clickjacking (e) Stored (persistent) XSS

<details><summary>Solution</summary>

**Answer: (e)**
The payload is **stored** on the server and served to every visitor. Reflected XSS (a) bounces the payload off a single request, usually through a crafted link. DOM-based XSS (b) happens entirely in client-side JavaScript.
**Concept:** XSS defences are context-aware output encoding, a Content Security Policy (CSP), `HttpOnly` cookies and input sanitisation.
</details>

### Q17. A customer is logged in to net banking. They then open a malicious page that silently submits a fund-transfer form to the bank's site, and the browser attaches the session cookie automatically. What is this attack and its standard defence?
(a) CSRF; use synchronizer (anti-CSRF) tokens and `SameSite` cookies (b) XSS; use output encoding (c) SQL injection; use prepared statements (d) Clickjacking; use `X-Frame-Options` (e) Session fixation; regenerate the session ID after login

<details><summary>Solution</summary>

**Answer: (a)**
Cross-site request forgery abuses the browser's automatic sending of cookies. A random per-session or per-request token that the attacker's page cannot read blocks the forged request, and `SameSite=Lax` or `Strict` cookies help further. Clickjacking (d) tricks the user into clicking a hidden frame; it does not involve a silent form post.
**Concept:** XSS abuses the user's trust in a site. CSRF abuses the site's trust in the user's browser.
</details>

### Q18. A server's TCP backlog fills with half-open connections after a flood of SYN packets from spoofed IP addresses, so legitimate users can't connect. What is this attack and a standard mitigation?
(a) Ping of death; patch the IP stack (b) SYN flood; SYN cookies and rate limiting (c) Smurf attack; disable directed broadcasts (d) DNS amplification; restrict open resolvers (e) Teardrop attack; reassemble fragments safely

<details><summary>Solution</summary>

**Answer: (b)**
A SYN flood exploits the three-way handshake. The server allocates state for each SYN it receives and then waits for an ACK that never comes. SYN cookies encode that state in the sequence number, so the server allocates nothing until the ACK arrives. Smurf (c) and DNS amplification (d) are reflection attacks that use ICMP and UDP.
**Concept:** DDoS attacks can be volumetric (UDP or amplification floods), protocol attacks (SYN flood) or application-layer attacks (HTTP floods). Mitigations include scrubbing centres, CDNs or anycast, and rate limiting.
</details>

### Q19. On a branch LAN, an attacker sends forged ARP replies that map the gateway's IP address to the attacker's MAC address. Victims' traffic now flows through the attacker's machine. What is this attack?
(a) DNS spoofing (b) MAC flooding (c) IP spoofing (d) ARP poisoning, which enables a man-in-the-middle attack (e) Replay attack

<details><summary>Solution</summary>

**Answer: (d)**
ARP has no authentication, so a forged reply corrupts the victims' ARP caches and places the attacker in the middle of their traffic. MAC flooding (b) overflows the switch's CAM table so that the switch floods frames out of every port; it does not forge IP-to-MAC mappings.
**Concept:** Defences against MITM attacks include Dynamic ARP Inspection, static ARP entries for critical hosts, TLS with certificate validation, HSTS and mutual TLS.
</details>

### Q20. A piece of malware spreads from server to server across a network by exploiting an unpatched service. It needs no host file and no user action. What is it?
(a) Virus (b) Trojan horse (c) Worm (d) Ransomware (e) Logic bomb

<details><summary>Solution</summary>

**Answer: (c)**
A **worm** is standalone and self-propagating. A virus (a) attaches to a host file or program and needs that file to be executed. A trojan (b) poses as legitimate software. Ransomware (d) is defined by its payload, which encrypts data or extorts the victim, not by how it spreads. Some ransomware does spread like a worm.
**Concept:** Other malware types:
- Rootkit: hides itself, often at kernel level.
- Spyware or keylogger: steals data.
- Botnet: compromised machines under a C2 server.
- Logic bomb: triggers on a condition.
- Fileless malware: runs in memory or through living-off-the-land tools.
</details>

### Q21. A user types the correct net-banking URL but lands on a fake site, because the attacker has poisoned DNS records. What is this called?
(a) Spear phishing (b) Vishing (c) Smishing (d) Whaling (e) Pharming

<details><summary>Solution</summary>

**Answer: (e)**
Pharming redirects traffic by poisoning the DNS cache or tampering with the hosts file, so the user does not have to click a link at all.
- Spear phishing (a): a targeted email.
- Vishing (b): voice calls.
- Smishing (c): SMS.
- Whaling (d): targets senior executives.

**Concept:** DNSSEC and HTTPS with certificate checks (plus HSTS) defeat most pharming attacks.
</details>

### Q22. Which statement about IDS and IPS is correct?
(a) An IPS sits inline and can drop malicious traffic in real time. An IDS usually monitors a copy of the traffic out of band and raises alerts. (b) An IDS sits inline and blocks packets. (c) Signature-based detection is the best way to catch zero-day attacks. (d) Anomaly-based detection never produces false positives. (e) A host-based IDS (HIDS) monitors only network segments.

<details><summary>Solution</summary>

**Answer: (a)**
Signature-based detection matches known patterns, so it cannot detect zero-days (c). Anomaly or behaviour-based detection can catch new attacks but produces more false positives (d). A HIDS runs on the host and watches logs and file integrity (e); a NIDS watches the network.
**Concept:** IDS = detect and alert. IPS = detect and prevent, inline. A SIEM correlates logs and a SOC monitors alerts 24×7.
</details>

### Q23. Which firewall type can inspect the body of an HTTP request and block a request containing `UNION SELECT`?
(a) Stateless packet filter (b) Stateful inspection firewall (c) Circuit-level gateway (d) Application-level gateway or web application firewall (WAF) (e) NAT router

<details><summary>Solution</summary>

**Answer: (d)**
Only a layer-7 proxy or WAF parses application content.
- A packet filter (a) checks headers only: IPs, ports and protocol, at layers 3–4.
- A stateful firewall (b) also tracks connection state, but it still does not inspect payloads.
- A circuit-level gateway (c) validates TCP sessions at layer 5.

**Concept:** A next-generation firewall (NGFW) combines stateful inspection with application awareness and IPS. A DMZ hosts public-facing servers between two firewalls.
</details>

### Q24. Which practice is NOT consistent with Zero Trust Architecture as described in NIST SP 800-207?
(a) Authenticate and authorise every request explicitly, using identity, device posture and context. (b) Grant implicit trust to any device on the internal corporate LAN. (c) Enforce least privilege and just-in-time access. (d) Use micro-segmentation to limit lateral movement. (e) Assume a breach has happened and monitor continuously.

<details><summary>Solution</summary>

**Answer: (b)**
Zero trust rejects perimeter-based implicit trust: **"never trust, always verify"**. Network location alone grants nothing.
**Concept:** A zero trust architecture has a policy engine and policy administrator, which together form the policy decision point (PDP), and a policy enforcement point (PEP). Its building blocks include strong identity, MFA, device health checks and encryption everywhere.
</details>

### Q25. Which login option is genuine multi-factor authentication?
(a) A password and a security question (b) A password and a PIN (c) A password and a time-based OTP from an authenticator app on an enrolled phone (d) A fingerprint and a face scan (e) Two different passwords

<details><summary>Solution</summary>

**Answer: (c)**
MFA must combine factors from **different categories**: something you know, something you have and something you are. In option (c), the password is knowledge and the phone that generates the TOTP is possession.
- Options (a), (b) and (e) combine two knowledge factors.
- Option (d) combines two inherence factors.

**Concept:** FIDO2 or passkey hardware is phishing-resistant MFA. SMS OTP is weaker because of SIM-swap attacks. RBI requires additional factor authentication (AFA) for many card and digital payment transactions (verify latest).
</details>

### Q26. Which statement about ISO/IEC 27001 is correct?
(a) It specifies the requirements for an information security management system (ISMS), and organisations can be certified against it. ISO/IEC 27002 gives guidance on implementing the controls. (b) ISO/IEC 27002 is the standard organisations are certified against. (c) It applies only to cloud service providers. (d) It is the same as PCI DSS. (e) It covers only business continuity.

<details><summary>Solution</summary>

**Answer: (a)**
ISO/IEC 27001:2022 sets requirements for an ISMS using a Plan-Do-Check-Act approach. Its Annex A lists 93 controls in 4 themes: organisational (37), people (8), physical (14) and technological (34). Business continuity (e) is covered by ISO 22301. PCI DSS (d) is a card-industry standard.
**Concept:** 27001 is the certifiable "what"; 27002 is the guidance on "how". ISO/IEC 27005 covers information-security risk management.
</details>

### Q27. Under India's IT Act 2000, as amended in 2008, which section punishes the fraudulent or dishonest use of another person's electronic signature, password or other unique identification feature?
(a) 43A (b) 66D (c) 66F (d) 72 (e) 66C

<details><summary>Solution</summary>

**Answer: (e)**
Section 66C covers **identity theft**.
- 66D (b), the tempting distractor, covers **cheating by personation** using a computer resource.
- 66F (c) covers cyber terrorism.
- 43A (a) dealt with compensation for failure to protect sensitive personal data. The DPDP Act 2023 omits it from when the relevant provision comes into force (verify latest).
- 72 (d) covers breach of confidentiality and privacy by a person who has been granted access.

**Concept:** Section 66A was struck down in *Shreya Singhal v. Union of India* (2015).
</details>

### Q28. Under CERT-In's directions of 28 April 2022, issued under Section 70B(6) of the IT Act, what must service providers and body corporates do? (verify latest)
(a) Report cyber incidents within 72 hours and keep logs for 90 days. (b) Report specified cyber incidents to CERT-In within 6 hours of noticing them, and keep ICT system logs for a rolling 180 days within Indian jurisdiction. (c) Report within 24 hours and keep logs for one year outside India. (d) Report within 6 hours and keep logs for 30 days. (e) Report only incidents that cause financial loss.

<details><summary>Solution</summary>

**Answer: (b)**
The directions also require organisations to:
- Synchronise system clocks with NTP servers of NIC or NPL, or servers traceable to them.
- Nominate a point of contact for CERT-In.
- For VPN, cloud and data-centre providers, keep subscriber records for 5 years.

Option (a) mixes in the **72-hour** breach-notification window used by GDPR.
**Concept:** CERT-In is the national nodal agency for incident response under Section 70B (verify latest).
</details>

### Q29. Which statement about the Digital Personal Data Protection (DPDP) Act 2023 is correct? (verify latest)
(a) It uses the GDPR terms "data subject" and "controller". (b) It covers only personal data in non-digital form. (c) CERT-In adjudicates breaches and imposes penalties. (d) The individual the data relates to is the "Data Principal", and the entity that decides the purpose and means of processing is the "Data Fiduciary". The Data Protection Board of India adjudicates, and the highest penalty in the Schedule is up to ₹250 crore. (e) A "child" is a person under 16.

<details><summary>Solution</summary>

**Answer: (d)**
The Act covers digital personal data and non-digital data that is later digitised, so (b) is wrong. A "child" is a person **under 18**, and processing a child's data needs verifiable parental consent, so (e) is wrong. Other features:
- Consent must be free, specific, informed, unconditional and unambiguous. It can be managed through registered Consent Managers.
- "Significant Data Fiduciaries" carry extra duties, such as a DPO, a DPIA and audits.

The DPDP Rules 2025 were notified in November 2025, with obligations phased in. Check what is in force by the exam date (verify latest).
**Concept:** The Data Principal is like GDPR's data subject. The Data Fiduciary is like GDPR's controller. A Data Processor processes data on the fiduciary's behalf.
</details>

### Q30. Which of these was required by RBI's "Cyber Security Framework in Banks" circular of June 2016? (verify latest)
(a) Banks should outsource all security decisions to CERT-In. (b) Banks need to report cyber incidents to RBI only once a year. (c) Banks should have a board-approved cyber-security policy separate from the broader IT policy, set up a cyber security operations centre (C-SOC), and report unusual cyber incidents to RBI within 2–6 hours. (d) Only foreign banks need a cyber-security policy. (e) Banks need no SOC if they have a firewall.

<details><summary>Solution</summary>

**Answer: (c)**
The framework also called for:
- Continuous surveillance.
- A Cyber Crisis Management Plan (CCMP).
- A baseline set of controls.
- Board-level awareness.

RBI has since issued further directions, including the Master Direction on IT Governance, Risk, Controls and Assurance Practices (2023), which applies to banks, NBFCs and the AIFIs, including SIDBI. Check the current applicable directions (verify latest).
**Concept:** RBI expects a cyber-security policy that is separate from the IT policy, a C-SOC, prompt incident reporting and periodic vulnerability assessment and penetration testing (VAPT).
</details>

---

## Answer key

| Q | Ans | Q | Ans | Q | Ans | Q | Ans | Q | Ans | Q | Ans |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | b | 6 | c | 11 | a | 16 | e | 21 | e | 26 | a |
| 2 | c | 7 | a | 12 | e | 17 | a | 22 | a | 27 | e |
| 3 | a | 8 | b | 13 | b | 18 | b | 23 | d | 28 | b |
| 4 | d | 9 | d | 14 | d | 19 | d | 24 | b | 29 | d |
| 5 | e | 10 | e | 15 | c | 20 | c | 25 | c | 30 | c |
