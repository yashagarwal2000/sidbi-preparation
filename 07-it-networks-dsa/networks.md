# Computer Networks: 35 MCQs

[← Chapter README](README.md) · 50 questions ≈ 60 min in the exam → aim for ≤ 70 s per question.

For subnetting questions, find the **block size** first (256 − mask octet); everything else follows from it. Log every wrong or guessed question in the [mistake log](../mistake-log.md).

---

### Q1. Which OSI layer is responsible for dialog control, meaning it manages who transmits when, and for inserting synchronization checkpoints so that a long transfer can resume after a failure?
(a) Transport (b) Presentation (c) Session (d) Data link (e) Network

<details><summary>Solution</summary>

**Answer: (c)**
Explanation: The session layer establishes, manages and terminates sessions, and it adds checkpoints for recovery. The transport layer handles end-to-end reliability and segmentation, which is a tempting choice but not what the question describes. The presentation layer handles encoding, encryption and compression.
**Concept:** Session layer = dialog control + synchronization.
</details>

### Q2. Which statement correctly maps the OSI model onto the TCP/IP model?
(a) TCP/IP's Transport layer covers OSI's Session and Transport layers (b) TCP/IP's Application layer covers OSI's Application, Presentation and Session layers (c) TCP/IP's Internet layer corresponds to OSI's Data link layer (d) The TCP/IP model also has seven layers (e) TCP/IP's Network-access layer covers OSI's Network and Data link layers

<details><summary>Solution</summary>

**Answer: (b)**
Explanation: In the TCP/IP model, OSI layers 5–7 are merged into the Application layer, the Internet layer corresponds to OSI's Network layer (L3), and the Network-access (link) layer covers OSI's L1 and L2.
**Concept:** TCP/IP = Application (5–7), Transport (4), Internet (3), Network access (1–2).
</details>

### Q3. A router has three interfaces. Interface 1 connects to a switch with 5 PCs, interface 2 connects to a hub with 4 PCs, and interface 3 connects directly to a single PC. How many broadcast domains and collision domains are there?
(a) 1 and 10 (b) 3 and 3 (c) 3 and 12 (d) 3 and 8 (e) 2 and 8

<details><summary>Solution</summary>

**Answer: (d)**
Explanation: Each router interface is a separate broadcast domain, so there are **3**.

| Segment | Collision domains |
|---|---|
| Switch: 5 PC ports + the uplink to the router | 6 |
| Hub: all its ports plus its link to the router | 1 |
| Router to the single PC | 1 |
| Total | **8** |

Answering 12 wrongly treats each hub port as a separate collision domain.
**Concept:** A hub shares one collision domain, a switch gives one per port, and a router gives one broadcast domain per interface.
</details>

### Q4. Which of these IPv4 addresses is a private address under RFC 1918?
(a) 172.20.15.9 (b) 172.32.10.5 (c) 192.169.1.1 (d) 100.64.0.1 (e) 169.254.10.1

<details><summary>Solution</summary>

**Answer: (a)**
Explanation: The RFC 1918 private ranges are 10/8, 172.16.0.0–172.31.255.255 and 192.168/16. 172.32.x and 192.169.x are just outside those ranges. 100.64.0.0/10 is shared space for carrier-grade NAT (RFC 6598), and 169.254/16 is APIPA link-local. Neither of those is an RFC 1918 range.
**Concept:** The 172 private range runs only from 172.16 to 172.31.
</details>

### Q5. What are the network address and the broadcast address of the host 192.168.10.77/26?
(a) 192.168.10.65 and 192.168.10.126 (b) 192.168.10.0 and 192.168.10.255 (c) 192.168.10.64 and 192.168.10.128 (d) 192.168.10.76 and 192.168.10.79 (e) 192.168.10.64 and 192.168.10.127

<details><summary>Solution</summary>

**Answer: (e)**
Explanation: A /26 mask is 255.255.255.192, so the block size is 64. The subnets start at .0, .64, .128 and .192, and 77 falls in the one starting at **.64**. The broadcast address is the next network minus 1, which is **.127**. Option (a) gives the first and last *usable* host addresses instead.
**Concept:** Block = 256 − mask octet; broadcast = next network − 1.
</details>

### Q6. You must split 172.16.0.0/16 into at least 50 equal subnets, and each subnet should have as many hosts as possible. How many usable hosts will each subnet have?
(a) 2046 (b) 1022 (c) 510 (d) 1024 (e) 4094

<details><summary>Solution</summary>

**Answer: (b)**
Explanation: You need 2ⁿ ≥ 50, so n = 6 borrowed bits, which gives 64 subnets and a /22 prefix. That leaves 32 − 22 = 10 host bits, so each subnet has 2¹⁰ − 2 = **1022** usable hosts. The distractor 1024 forgets to subtract the network and broadcast addresses.
**Concept:** Borrow the fewest bits that give enough subnets, so that the most host bits remain.
</details>

### Q7. Which single route summarizes 200.10.64.0/24, 200.10.65.0/24, 200.10.66.0/24 and 200.10.67.0/24 exactly?
(a) 200.10.64.0/21 (b) 200.10.0.0/16 (c) 200.10.64.0/22 (d) 200.10.67.0/22 (e) 200.10.64.0/23

<details><summary>Solution</summary>

**Answer: (c)**
Explanation: Four contiguous /24s can be aggregated with 2 fewer bits, giving a /22. The block starts at 64, which is a multiple of 4 in the third octet, so the summary is 200.10.64.0/22 and it covers .64 to .67. A /21 would also include .68 to .71, so it is not exact. A /22 written with network address .67 is invalid because .67 is not aligned on a multiple of 4.
**Concept:** 2ᵏ aligned contiguous blocks aggregate to a prefix k bits shorter.
</details>

### Q8. The full IPv6 address is `2400:0cb0:0000:0000:00a0:0000:0000:0001`. Which of the following is NOT a valid representation of it?
(a) `2400:cb0::a0:0:0:1` (b) `2400:cb0:0:0:a0::1` (c) `2400:cb0::a0::1` (d) `2400:0cb0:0:0:00a0:0:0:1` (e) `2400:cb0:0000:0000:a0:0000:0000:1`

<details><summary>Solution</summary>

**Answer: (c)**
Explanation: `::` may appear only **once**; otherwise the number of zero groups each `::` stands for would be ambiguous. Options (a) and (b) each compress one run of zeros. Under the RFC 5952 canonical form, when two runs are equally long the first one is compressed, which gives (a). Options (d) and (e) are valid but not compressed.
**Concept:** IPv6: drop leading zeros and use `::` at most once.
</details>

### Q9. Which statement about IPv6 is correct?
(a) The IPv6 base header contains a header checksum (b) Routers fragment IPv6 packets that are too large for the next link (c) IPv6 addresses are 64 bits long (d) IPv6 has a fixed 40-byte base header, has no broadcast (it uses multicast and anycast instead), and fragmentation is done only by the source host (e) IPv6 resolves link-layer addresses with ARP

<details><summary>Solution</summary>

**Answer: (d)**
Explanation: The IPv6 header was simplified for fast routing: there is no checksum and no fragmentation by routers, which send an ICMPv6 "Packet Too Big" message instead. Addresses are 128 bits long, and NDP replaces ARP.
**Concept:** IPv6: 40-byte header, no checksum, no broadcast, source-only fragmentation.
</details>

### Q10. Which of these protocols runs over UDP by default?
(a) TFTP (b) SSH (c) SMTP (d) HTTP/1.1 (e) BGP

<details><summary>Solution</summary>

**Answer: (a)**
Explanation: TFTP (port 69) uses UDP with its own simple stop-and-wait ACKs. SSH (22), SMTP (25), HTTP/1.1 (80) and BGP (179) all need TCP's reliable byte stream. Other UDP users include DNS queries, DHCP, SNMP, RIP and NTP.
**Concept:** Small, simple or broadcast-based protocols use UDP.
</details>

### Q11. A client's initial sequence number (ISN) is 1000 and the server's is 5000. After the 3-way handshake, the client sends three 100-byte segments in order. What acknowledgment number does the server send after it receives the first **two** segments?
(a) 1200 (b) 1201 (c) 1101 (d) 5201 (e) 1301

<details><summary>Solution</summary>

**Answer: (b)**
Explanation: The SYN consumes sequence number 1000, so the first data byte is 1001. Segment 1 covers bytes 1001–1100 and segment 2 covers 1101–1200. TCP's ACK names the **next byte expected**, which is **1201**. The distractor 1200 is the last byte received.
**Concept:** ACK = last byte received + 1; SYN uses up one sequence number.
</details>

### Q12. Which statement about TCP connection management is correct?
(a) A pure ACK segment consumes one sequence number (b) Closing a connection always takes exactly three segments (c) The passive closer enters the TIME_WAIT state (d) A SYN flood exploits the final ACK of the handshake (e) A SYN segment consumes one sequence number even though it carries no data

<details><summary>Solution</summary>

**Answer: (e)**
Explanation: SYN and FIN each consume one sequence number, but a pure ACK consumes none. Teardown takes four segments, or three when the FIN and ACK are combined. The **active** closer waits in TIME_WAIT for 2×MSL. A SYN flood leaves half-open connections by **never** sending the final ACK, which SYN cookies mitigate.
**Concept:** SYN and FIN each count as one byte of sequence space.
</details>

### Q13. TCP Tahoe is running in congestion avoidance when a timeout occurs at cwnd = 40 MSS. Immediately afterwards, cwnd = 1 MSS. Assume slow-start doubling is capped at ssthresh, after which cwnd grows by 1 MSS per RTT. What is cwnd after 6 more successful RTTs?
(a) 20 (b) 32 (c) 22 (d) 17 (e) 21

<details><summary>Solution</summary>

**Answer: (e)**
Explanation: After the timeout, ssthresh = 40/2 = 20. Slow start then grows cwnd as follows: 1 → 2 → 4 → 8 → 16 → 20, where the jump to 20 is capped at ssthresh, and then congestion avoidance takes it to 21. After 6 RTTs, cwnd is **21**. The distractor 32 ignores the ssthresh cap.
**Concept:** On a timeout, ssthresh = cwnd/2 and cwnd = 1; growth is exponential up to ssthresh, then linear.
</details>

### Q14. How does TCP Reno react when it receives three duplicate ACKs?
(a) It sets cwnd to 1 MSS and enters slow start (b) It retransmits the missing segment immediately (fast retransmit), sets ssthresh = cwnd/2 and cwnd ≈ ssthresh (fast recovery), then continues with additive increase (c) It doubles cwnd (d) It closes the connection (e) It sets the receiver window to 0

<details><summary>Solution</summary>

**Answer: (b)**
Explanation: Duplicate ACKs show that later segments are still arriving, so the congestion is mild and halving cwnd is enough. A **timeout** signals severe congestion and resets cwnd to 1. Option (a) describes Tahoe's reaction, and both versions' reaction to a timeout.
**Concept:** 3 duplicate ACKs → halve cwnd (Reno); timeout → cwnd = 1.
</details>

### Q15. Which statement correctly separates TCP flow control from congestion control?
(a) Flow control prevents the network from being overloaded (b) UDP provides flow control through its length field (c) Flow control protects the receiver using the receive window (rwnd) that the receiver advertises, congestion control protects the network using the sender's congestion window (cwnd), and the sender may have min(rwnd, cwnd) bytes unacknowledged (d) The sender may have max(rwnd, cwnd) bytes outstanding (e) Congestion control is driven only by the advertised rwnd

<details><summary>Solution</summary>

**Answer: (c)**
Explanation: rwnd comes from the receiver's free buffer space. cwnd is the sender's estimate of how much the network can carry, based on loss signals. The effective window is the **smaller** of the two.
**Concept:** Window = min(rwnd, cwnd).
</details>

### Q16. Which list of port assignments is entirely correct?
(a) HTTPS 443, SSH 23, Telnet 22, DNS 53 (b) SMTP 25, POP3 143, IMAP 110, SNMP 162 (c) SMTP 25, POP3 110, IMAP 143, SNMP 161 (d) FTP control 20, FTP data 21, LDAP 389, RDP 3389 (e) DHCP server 68, DHCP client 67, NTP 123, SMTPS 465

<details><summary>Solution</summary>

**Answer: (c)**
Explanation: Each distractor swaps a pair:
- (a) swaps SSH (22) and Telnet (23).
- (b) swaps POP3 (110) and IMAP (143).
- (d) swaps FTP control (21) and data (20).
- (e) swaps the DHCP server (67) and client (68).

SNMP agents listen on 161, and traps are sent to 162.
**Concept:** Memorize the paired ports: 20/21, 22/23, 67/68, 110/143, 161/162.
</details>

### Q17. Which DNS resource record is used to map an IP address back to a hostname (reverse lookup, under in-addr.arpa)?
(a) A (b) AAAA (c) MX (d) CNAME (e) PTR

<details><summary>Solution</summary>

**Answer: (e)**
Explanation: A and AAAA records map a name to an IPv4 or IPv6 address, MX names the mail exchanger for a domain, and CNAME is an alias. For reverse lookup, 10.1.168.192.in-addr.arpa has a PTR record that points to the hostname. DNS queries normally use UDP 53, while zone transfers use TCP 53.
**Concept:** PTR = reverse DNS.
</details>

### Q18. Which statement about DHCP is correct?
(a) DHCP runs over TCP port 67 (b) The client sends its first message, Discover, as a unicast to the server's IP address (c) The order of messages is Request, Offer, Discover, Acknowledge (d) The exchange is Discover, Offer, Request, Acknowledge (DORA) over UDP 67/68, the Discover is broadcast because the client has no address yet, and a relay agent can forward it across routers (e) DHCP can never serve clients on another subnet

<details><summary>Solution</summary>

**Answer: (d)**
Explanation: The client does not yet know its own IP address or the server's, so it broadcasts the Discover to 255.255.255.255. Routers do not forward broadcasts, so a DHCP relay (`ip helper-address`) forwards it to the server as a unicast. Addresses are leased for a fixed time and must be renewed.
**Concept:** DORA over UDP 67 (server) / 68 (client), with a relay to cross routers.
</details>

### Q19. Which HTTP method is NOT idempotent according to the HTTP specification?
(a) GET (b) PUT (c) DELETE (d) POST (e) HEAD

<details><summary>Solution</summary>

**Answer: (d)**
Explanation: Idempotent means that repeating a request leaves the server in the same state as making it once. PUT replaces a resource with the same representation every time, and DELETE leaves the resource deleted, so both are idempotent. Each POST may create a new resource, which is why payment APIs add idempotency keys. GET and HEAD are also *safe*: they cause no state change at all.
**Concept:** POST is not idempotent; GET, HEAD, PUT and DELETE are.
</details>

### Q20. Which statement about HTTPS and TLS is correct?
(a) TLS uses asymmetric cryptography (certificates, RSA or ECDHE) to authenticate the server and agree on keys, then encrypts the application data with a faster symmetric cipher such as AES (b) All data is encrypted with the server's public key (c) The standard port for HTTPS is 8443 (d) TLS operates at the network layer, like IPsec (e) A server certificate contains the server's private key

<details><summary>Solution</summary>

**Answer: (a)**
Explanation: Public-key operations are far too slow for bulk data, so TLS uses them only during the handshake and then switches to symmetric encryption. A certificate binds a *public* key to an identity and is signed by a CA; the private key never leaves the server. HTTPS uses port 443.
**Concept:** TLS: asymmetric handshake, symmetric data transfer.
</details>

### Q21. Which statement about email protocols is correct?
(a) SMTP is a pull protocol that clients use to fetch mail from their mailbox (b) SMTP pushes mail from client to server and between servers; POP3 usually downloads mail and removes it from the server; IMAP keeps mail on the server and synchronizes folders across devices (c) IMAP uses port 110 (d) POP3 supports folders kept on the server (e) MIME is a replacement for SMTP

<details><summary>Solution</summary>

**Answer: (b)**
Explanation: Retrieving mail needs a pull protocol, which is POP3 (110) or IMAP (143). MIME is an *extension* that encodes attachments and non-ASCII text so they can travel over SMTP.
**Concept:** SMTP sends (push); POP3 and IMAP retrieve (pull).
</details>

### Q22. Which statement about FTP is correct?
(a) FTP uses a single TCP connection for both commands and data (b) FTP is a stateless protocol (c) FTP encrypts credentials by default (d) FTP runs over UDP (e) FTP keeps a separate, persistent control connection on port 21 and opens data connections separately (port 20 in active mode), so its control information is said to be sent "out of band"

<details><summary>Solution</summary>

**Answer: (e)**
Explanation: The FTP server remembers state for each session, such as the logged-in user and current directory. Plain FTP sends the password in cleartext; FTPS (FTP over TLS) and SFTP (SSH-based) protect it. In passive mode, the server tells the client which port to connect to for data.
**Concept:** FTP: two connections, stateful, out-of-band control.
</details>

### Q23. Which statement about SNMP is correct?
(a) The manager polls agents on UDP 161, agents send unsolicited Trap messages to the manager on UDP 162, and the managed objects are described in the MIB (b) SNMP runs over TCP port 25 (c) SNMPv1 provides strong encryption (d) The MIB is a routing protocol (e) Traps are sent from the manager to the agents

<details><summary>Solution</summary>

**Answer: (a)**
Explanation: The SNMP operations are Get, GetNext, GetBulk, Set and Trap/Inform. v1 and v2c authenticate only with plaintext community strings, while v3 adds the User-based Security Model (authentication and privacy). Objects are named by OIDs within the MIB tree.
**Concept:** SNMP: manager on 161, traps to 162, objects in the MIB.
</details>

### Q24. Which statement about RIP is correct?
(a) RIP is a link-state protocol (b) RIP is a distance-vector protocol whose maximum usable hop count is 15, with 16 meaning unreachable; it suffers from count-to-infinity, which split horizon and poison reverse reduce (c) RIP computes routes with Dijkstra's algorithm (d) RIP runs over TCP port 179 (e) RIP converges faster than OSPF in large networks

<details><summary>Solution</summary>

**Answer: (b)**
Explanation: In RIP, each router shares its distance vector with its neighbours (Bellman-Ford). The hop limit of 15 restricts RIP to small networks. RIP runs over UDP 520, while TCP 179 belongs to BGP.
**Concept:** RIP = distance vector, 16 hops = ∞, slow convergence.
</details>

### Q25. Which statement about OSPF and BGP is correct?
(a) BGP is a link-state protocol (b) OSPF runs over UDP port 520 (c) BGP chooses routes using hop count as its only metric (d) OSPF is a link-state interior gateway protocol that runs Dijkstra's SPF and is organized in areas with area 0 as the backbone, while BGP is a path-vector exterior gateway protocol that runs over TCP port 179 (e) OSPF is the protocol used between autonomous systems on the Internet

<details><summary>Solution</summary>

**Answer: (d)**
Explanation: OSPF runs directly over IP (protocol 89) and floods link-state advertisements so that every router can compute the shortest paths. BGP exchanges AS paths and chooses among them by policy attributes such as LOCAL_PREF and AS_PATH length. It is the protocol that connects the Internet's autonomous systems.
**Concept:** OSPF = link state inside an AS; BGP = path vector between ASes.
</details>

### Q26. Which statement about VLANs is correct?
(a) VLANs split a switch into separate collision domains only (b) The VLAN ID field is 16 bits long (c) IEEE 802.1Q inserts a 4-byte tag with a 12-bit VLAN ID (4094 usable VLANs), and hosts in different VLANs can communicate only through Layer-3 routing (d) An access port carries frames for many VLANs, each with its own tag (e) Each VLAN needs its own physical switch

<details><summary>Solution</summary>

**Answer: (c)**
Explanation: Each VLAN is a separate *broadcast* domain. A 12-bit ID gives 4096 values, of which 0 and 4095 are reserved. **Trunk** ports carry tagged frames for many VLANs, while access ports carry one VLAN untagged. Inter-VLAN traffic needs either a router-on-a-stick or an L3 switch with SVIs.
**Concept:** VLAN = broadcast domain; 802.1Q = 4-byte tag with a 12-bit VID.
</details>

### Q27. What is the main purpose of the Spanning Tree Protocol (IEEE 802.1D)?
(a) To prevent Layer-2 loops (and the broadcast storms they cause) by placing redundant links in a blocking state, using a root bridge chosen by the lowest bridge ID (b) To elect the switch with the highest MAC address as the root bridge (c) To route packets between IP subnets (d) To increase bandwidth by using all redundant links at the same time (e) To let hubs learn MAC addresses

<details><summary>Solution</summary>

**Answer: (a)**
Explanation: Ethernet frames have no TTL, so a loop would make them circulate forever. STP builds a loop-free tree rooted at the bridge with the lowest priority, using the lowest MAC address as the tie-breaker. Using several links at once is the job of link aggregation (LACP), not STP.
**Concept:** STP = a loop-free L2 topology; the root is the bridge with the lowest bridge ID.
</details>

### Q28. The data 11010110 is sent with a CRC using the generator polynomial x³ + x + 1. What CRC (remainder) is appended?
(a) 011 (b) 101 (c) 110 (d) 111 (e) 001

<details><summary>Solution</summary>

**Answer: (d)**
Explanation: The generator is 1011, which has degree 3, so append 3 zeros to get 11010110**000**. Divide by 1011 using XOR, mod-2 long division; the successive partial remainders are 0110, 0111, 0100, 0010, 0100, 0011, 0110 and **0111**. The final remainder is **111**, so the transmitted frame is 11010110111, which leaves remainder 000 when the receiver divides it by 1011.
**Concept:** CRC: append r zeros, divide mod 2, and the remainder is the checksum.
</details>

### Q29. How many parity (check) bits does a single-error-correcting Hamming code need for 12 data bits?
(a) 3 (b) 4 (c) 5 (d) 6 (e) 7

<details><summary>Solution</summary>

**Answer: (c)**
Explanation: You need 2ʳ ≥ m + r + 1. With r = 4, 16 ≥ 17 is false. With r = 5, 32 ≥ 18 is true, so r = **5** and the codeword is 17 bits long. The distractor 4 works only up to 11 data bits, since 16 ≥ 11 + 4 + 1.
**Concept:** Hamming code: 2ʳ ≥ m + r + 1.
</details>

### Q30. A 1 Mbps link uses stop-and-wait with 1000-byte frames, and the one-way propagation delay is 20 ms. Ignoring ACK transmission and processing time, what is the link utilization?
(a) 28.6% (b) 16.7% (c) 20% (d) 33.3% (e) 8.3%

<details><summary>Solution</summary>

**Answer: (b)**
Explanation: The transmission time is Tt = 8000 bits ÷ 10⁶ bps = 8 ms. Efficiency η = Tt / (Tt + 2Tp) = 8 / (8 + 40) = 1/6 ≈ **16.7%**. The distractor 28.6% (8/28) uses only the one-way delay; stop-and-wait waits for a full round trip.
**Concept:** Stop-and-wait: η = 1 / (1 + 2a).
</details>

### Q31. On a link where the transmission time is 1 ms and the one-way propagation delay is 12 ms, a sender wants 100% utilization with **Selective Repeat**. What is the minimum number of sequence-number bits?
(a) 4 (b) 5 (c) 7 (d) 6 (e) 25

<details><summary>Solution</summary>

**Answer: (d)**
Explanation: Full utilization needs a window W ≥ 1 + 2a = 1 + 2 × 12 = 25. Selective Repeat requires W ≤ 2^(k−1), so 2^(k−1) ≥ 25 gives k − 1 = 5 and k = **6**. Go-Back-N would need only 2ᵏ − 1 ≥ 25, giving k = 5, which is the tempting option (b).
**Concept:** GBN window ≤ 2ᵏ − 1; SR window ≤ 2^(k−1).
</details>

### Q32. A CSMA/CD network runs at 100 Mbps over a maximum cable length of 2 km, and the signal speed is 2 × 10⁸ m/s. What is the minimum frame size needed so that every collision is detected?
(a) 125 bytes (b) 500 bytes (c) 250 bytes (d) 64 bytes (e) 1000 bytes

<details><summary>Solution</summary>

**Answer: (c)**
Explanation: Tp = 2000 m ÷ (2 × 10⁸ m/s) = 10 µs. The sender must still be transmitting when news of a collision returns, so Tt ≥ 2Tp. That gives a minimum frame of 2 × 10 µs × 10⁸ bps = 2000 bits = **250 bytes**. The distractor 125 bytes uses only Tp instead of 2Tp.
**Concept:** CSMA/CD: minimum frame = 2 × Tp × bandwidth.
</details>

### Q33. Why does IEEE 802.11 Wi-Fi use CSMA/CA instead of CSMA/CD?
(a) Wireless stations can detect collisions easily, so collision avoidance is not needed (b) CSMA/CA has no ACK frames, which saves airtime (c) Hidden terminals are solved simply by raising the transmit power (d) WPA2 requires CSMA/CA (e) A radio cannot reliably detect a collision while it is transmitting, and hidden terminals exist, so 802.11 avoids collisions using backoff, RTS/CTS and link-layer ACKs

<details><summary>Solution</summary>

**Answer: (e)**
Explanation: A station's own transmitted signal swamps any weak incoming signal, so it cannot sense collisions the way Ethernet does. Two stations that cannot hear each other (hidden terminals) can both reach the access point at once. RTS/CTS reserves the medium, and the absence of an ACK implies a collision.
**Concept:** Wi-Fi = CSMA/CA, because it cannot detect collisions and has hidden terminals.
</details>

### Q34. Which statement about IPsec VPNs is correct?
(a) The AH protocol encrypts the payload to provide confidentiality (b) ESP provides confidentiality (encryption) plus optional integrity and authentication, and tunnel mode encapsulates the entire original IP packet inside a new IP header, which is typical of site-to-site VPNs (c) Transport mode encrypts the original IP header as well (d) IPsec operates at the application layer (e) An SSL/TLS VPN must run on top of IPsec

<details><summary>Solution</summary>

**Answer: (b)**
Explanation: AH gives integrity and authentication only, with **no encryption**. Transport mode leaves the original IP header in place and protects only the payload. IPsec works at L3, and keys are negotiated with IKE. SSL/TLS VPNs are a separate technology that runs over TLS on port 443.
**Concept:** ESP encrypts and AH only authenticates; tunnel mode wraps the whole packet.
</details>

### Q35. An office of 200 PCs on 192.168.1.0/24 shares a single public IP address. Which mechanism does this, and what is one of its consequences?
(a) PAT (NAT overload), which maps each internal connection to a unique source port on the one public IP; external hosts cannot start connections to an internal PC unless port forwarding is configured (b) Static NAT, which maps many hosts to one address (c) NAT working at Layer 2 by rewriting MAC addresses (d) DHCP, which gives the PCs public addresses (e) NAT, which IPv6 requires because its address space is too small

<details><summary>Solution</summary>

**Answer: (a)**
Explanation: PAT tracks (private IP, private port) ↔ (public IP, public port) pairs in a translation table. Static NAT is one-to-one. NAT rewrites L3 and L4 headers, not MAC addresses. Inbound traffic with no table entry is dropped, which is why port forwarding is needed. IPv6 has abundant address space and was designed without NAT.
**Concept:** PAT = many-to-one using port numbers.
</details>

---

## Answer key

| Q | Ans | Q | Ans | Q | Ans | Q | Ans |
|---|---|---|---|---|---|---|---|
| 1 | c | 10 | a | 19 | d | 28 | d |
| 2 | b | 11 | b | 20 | a | 29 | c |
| 3 | d | 12 | e | 21 | b | 30 | b |
| 4 | a | 13 | e | 22 | e | 31 | d |
| 5 | e | 14 | b | 23 | a | 32 | c |
| 6 | b | 15 | c | 24 | b | 33 | e |
| 7 | c | 16 | c | 25 | d | 34 | b |
| 8 | c | 17 | e | 26 | c | 35 | a |
| 9 | d | 18 | d | 27 | a | | |

Numerical questions (11): Q3, Q5, Q6, Q7, Q11, Q13, Q28, Q29, Q30, Q31, Q32.
