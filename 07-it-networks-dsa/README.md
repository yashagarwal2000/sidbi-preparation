# 07 · IT: Computer Networks and Data Structures & Algorithms: revision sheet

[← Book home](../README.md) · Practice: [Networks, 35 MCQs](networks.md) · [DSA, 30 MCQs](dsa.md)

> Exam pace: 50 questions in about 60 minutes, so aim for **70 seconds or less per question**. Wrong answers cost ¼ mark, so attempt a question only when you can eliminate at least two options. Subnetting and complexity questions are quick marks once the formulas below are automatic.

---

## Part A: Computer Networks

### Step-by-step topic lessons

Read these in order when a topic is unfamiliar, then return to the MCQs:

1. [Subnetting](Subnetting.md)
2. [TCP connection and congestion control](TCP-Connection-and-Congestion-Control.md)
3. [Ports and protocols](Ports-and-Protocols.md)
4. [DNS and DHCP](DNS-and-DHCP.md)
5. [Routing](Routing.md)
6. [VLANs](VLANs.md)
7. [CRC](CRC.md)
8. [Hamming code](Hamming-Code.md)
9. [Link utilization](Link-Utilization.md)
10. [CSMA/CD vs CSMA/CA](CSMA-CD-vs-CSMA-CA.md)
11. [IPsec and VPNs](IPsec-and-VPN.md)
12. [PAT](PAT.md)

### OSI vs TCP/IP
| OSI layer | PDU | Job | TCP/IP layer | Examples |
|---|---|---|---|---|
| 7 Application | data | user services | Application | HTTP, DNS, SMTP, FTP |
| 6 Presentation | data | encoding, encryption, compression | Application | TLS*, JPEG, ASCII |
| 5 Session | data | dialog control, **synchronization checkpoints** | Application | RPC, NetBIOS |
| 4 Transport | segment / datagram | **end-to-end (process-to-process) delivery**, ports, flow control | Transport | TCP, UDP |
| 3 Network | packet | logical addressing, **routing** (host-to-host) | Internet | IP, ICMP, OSPF |
| 2 Data link | frame | MAC addressing, hop-to-hop delivery, error detection | Network access | Ethernet, PPP, 802.11 |
| 1 Physical | bit | signals, media | Network access | cables, NRZ |

\*TLS sits between the transport and application layers. The mnemonic for the OSI layers from layer 7 down is "All People Seem To Need Data Processing".

### Devices by layer
| Layer | Device | Collision domains | Broadcast domains |
|---|---|---|---|
| L1 | hub, repeater | 1 for the whole hub | 1 |
| L2 | switch, bridge | **one per port** | 1 (per VLAN) |
| L3 | router, L3 switch | one per interface | **one per interface** |
| L4–L7 | gateway, firewall, load balancer | — | — |

### IPv4 addressing
| Class | First octet | Default mask | Private range (RFC 1918) |
|---|---|---|---|
| A | 1–126 (127 = loopback) | /8 | 10.0.0.0/8 |
| B | 128–191 | /16 | **172.16.0.0 – 172.31.255.255** (/12) |
| C | 192–223 | /24 | 192.168.0.0/16 |
| D | 224–239 | multicast | — |
| E | 240–255 | reserved | — |

Look-alike special ranges:
- 169.254.0.0/16 is APIPA (link-local).
- 100.64.0.0/10 is carrier-grade NAT shared space. It is **not** an RFC 1918 private range.

**Subnetting essentials**:
- Usable hosts = 2^(host bits) − 2.
- Subnets created by borrowing n bits = 2ⁿ.
- **Block size** = 256 − (mask value in the interesting octet).
- Network address = the largest multiple of the block size that is ≤ the address. Broadcast address = next network − 1.

| Prefix | Mask | Block | Hosts |
|---|---|---|---|
| /24 | 255.255.255.0 | 256 | 254 |
| /25 | .128 | 128 | 126 |
| /26 | .192 | 64 | 62 |
| /27 | .224 | 32 | 30 |
| /28 | .240 | 16 | 14 |
| /29 | .248 | 8 | 6 |
| /30 | .252 | 4 | 2 |

- **CIDR / supernetting**: 2ᵏ contiguous blocks that are aligned on a multiple of 2ᵏ aggregate to a prefix that is k bits shorter.

### IPv6
- 128-bit addresses written as 8 groups of 16-bit hex numbers.
- Compression rules:
  - drop leading zeros in each group
  - replace **one** run of all-zero groups with `::`; using `::` twice is ambiguous and therefore invalid
- **Fixed 40-byte base header**.
  - There is **no header checksum**.
  - **Routers never fragment**; only the source does, using an extension header and path-MTU discovery.
- There is **no broadcast**; IPv6 uses unicast, multicast and anycast.
- ARP is replaced by **NDP** (ICMPv6).
- Special addresses: `::1` is loopback, `fe80::/10` is link-local, and `2000::/3` is global unicast.
- Transition mechanisms: dual stack, tunnelling (6to4) and NAT64.

### TCP vs UDP
| | TCP | UDP |
|---|---|---|
| Connection | 3-way handshake | connectionless |
| Reliability | ACKs, retransmission, ordering | none |
| Header | 20–60 B | **8 B** |
| Flow / congestion control | yes (rwnd / cwnd) | no |
| Used by | HTTP(S), SMTP, FTP, SSH, BGP | DNS queries, **DHCP, SNMP, TFTP**, RIP, VoIP, QUIC |

- **Handshake**:
  1. The client sends SYN(seq = x).
  2. The server replies SYN+ACK(seq = y, ack = x + 1).
  3. The client sends ACK(ack = y + 1).
- **SYN and FIN each consume 1 sequence number**; a pure ACK consumes none. The first data byte has sequence number ISN + 1.
- **ACK numbers** are cumulative: the ACK carries the next byte expected.
- **Teardown** takes four segments (FIN, ACK, FIN, ACK), or three if piggybacked. The **active closer** enters TIME_WAIT for 2×MSL.
- **Effective window** = min(rwnd, cwnd).
  - Flow control protects the receiver.
  - Congestion control protects the network.
- **Congestion control**:
  - **Slow start**: cwnd doubles every RTT (exponential growth) until it reaches ssthresh.
  - **Congestion avoidance**: cwnd grows by 1 MSS per RTT.
  - **Timeout**: ssthresh = cwnd/2, cwnd = 1 MSS, then slow start again (Tahoe and Reno).
  - **3 duplicate ACKs** (Reno): fast retransmit; ssthresh = cwnd/2, cwnd = ssthresh (fast recovery); additive increase continues from there.

### Well-known ports
| Port | Service | Port | Service |
|---|---|---|---|
| 20/21 | FTP data / control | 110 | POP3 |
| 22 | SSH / SFTP | 123 | NTP (UDP) |
| 23 | Telnet | 143 | IMAP |
| 25 | SMTP | 161/162 | SNMP / SNMP trap (UDP) |
| 53 | DNS | 179 | BGP (TCP) |
| 67/68 | DHCP server / client (UDP) | 389 | LDAP |
| 69 | TFTP (UDP) | 443 | HTTPS |
| 80 | HTTP | 3389 | RDP |

Secure variants: SMTPS 465, submission 587, IMAPS 993, POP3S 995.

### Application-layer protocols
- **DNS**: queries normally use UDP 53, while zone transfers (AXFR) and large responses use TCP 53.
  - A **recursive** resolver returns the final answer; an **iterative** server returns a referral.
  - Record types: A (IPv4), AAAA (IPv6), CNAME (alias), MX (mail server), NS, **PTR (reverse lookup, in-addr.arpa)**, SOA, TXT.
- **DHCP** uses **DORA**: Discover (broadcast), Offer, Request, Ack. It runs over UDP 67/68. A relay agent (`ip helper-address`) forwards requests across routers. The server assigns a **lease**.
- **HTTP** is stateless; state is carried in cookies and sessions.
  - **Idempotent** methods: GET, HEAD, PUT, DELETE, OPTIONS. **POST** (and usually PATCH) is not idempotent.
  - Status codes: 301 permanent / 302 temporary redirect, 304 not modified, 401 unauthenticated, 403 forbidden, 404 not found, 500 server error, 503 unavailable.
  - Versions: HTTP/1.1 added keep-alive, HTTP/2 multiplexes over one TCP connection, and HTTP/3 runs over QUIC (UDP).
- **HTTPS** is HTTP over TLS (port 443). The TLS handshake uses asymmetric cryptography (certificates, RSA or ECDHE) to authenticate the server and agree on keys. The data itself is then encrypted with a **symmetric** cipher such as AES-GCM.
- **Email**:
  - **SMTP** (25/587) *pushes* mail, both from client to server and from server to server.
  - **POP3** (110) downloads mail and usually deletes it from the server.
  - **IMAP** (143) keeps mail on the server and syncs folders and flags.
  - **MIME** lets non-ASCII content and attachments travel over SMTP.
- **FTP** opens **two connections**: control on port 21 (persistent, "out-of-band") and data on port 20 in active mode, or a server-chosen port in passive mode. It is stateful and sends credentials in plaintext; FTPS and SFTP are the secure alternatives.
- **SNMP**: a manager polls agents (UDP 161), and agents send unsolicited **traps** to the manager (UDP 162). Managed objects are defined in the **MIB** and named by OIDs. Only v3 adds authentication and encryption.

### Routing
| | RIP | OSPF | BGP |
|---|---|---|---|
| Type | distance vector (IGP) | **link state** (IGP) | **path vector** (EGP, between ASes) |
| Metric | hop count (**max 15; 16 = ∞**) | cost (bandwidth) | AS-path and policy attributes |
| Algorithm | Bellman-Ford | **Dijkstra SPF** | best-path selection |
| Transport | UDP 520 | IP protocol 89 | **TCP 179** |
| Notes | slow convergence; count-to-infinity, mitigated by split horizon and poison reverse | areas, with **area 0 as the backbone**; fast convergence | iBGP and eBGP |

### Switching and VLANs
- A switch learns MAC addresses from source addresses, forwards frames using the destination address, and floods frames whose destination is unknown or broadcast.
- **VLAN (802.1Q)** adds a **4-byte tag** containing a **12-bit VLAN ID**, so there are 4096 IDs, of which 4094 are usable.
  - An access port carries one VLAN untagged; a trunk carries many tagged VLANs, plus a native VLAN.
  - Traffic between VLANs needs **L3 routing**, either router-on-a-stick or an SVI on an L3 switch.
- **STP (802.1D)** blocks redundant links so that L2 loops and broadcast storms cannot form. The **root bridge** is the switch with the lowest bridge ID (priority, then MAC address). RSTP (802.1w) converges faster.

### Error detection and correction
- **Parity** detects an odd number of bit errors.
- **CRC**: append r zeros to the data (r = degree of the generator), divide modulo 2 by the generator, and append the remainder. The receiver accepts the frame if the remainder is 0. CRC detects all burst errors of length ≤ r.
- **Hamming code**: the number of parity bits r is the smallest value with **2^r ≥ m + r + 1**, where m is the number of data bits. Parity bits sit at positions 1, 2, 4, 8, …
  - Examples: 4 data bits need 3 parity bits, 11 need 4, and 12 need 5.
- **Minimum Hamming distance**: to detect d errors you need d + 1; to correct t errors you need **2t + 1**.

### Flow control (sliding window)
- Basic quantities:
  - transmission time **Tt = L / B** (frame length ÷ bandwidth)
  - propagation time **Tp = d / v** (distance ÷ signal speed)
  - **a = Tp / Tt**
- **Stop-and-wait efficiency**: η = Tt / (Tt + 2Tp) = **1 / (1 + 2a)**.
- **Window W** (Go-Back-N or Selective Repeat): η = min(1, W / (1 + 2a)). Full utilization needs W ≥ 1 + 2a.
- **Throughput** = η × B. **Bandwidth-delay product** = B × RTT.
- Maximum windows with k-bit sequence numbers:
  - **Go-Back-N**: sender window ≤ 2ᵏ − 1, receiver window = 1
  - **Selective Repeat**: sender = receiver window ≤ **2^(k−1)**
- **CSMA/CD** (Ethernet): **minimum frame size = 2 × Tp × B**. For classic 10 Mbps Ethernet, this is why the minimum frame is 64 bytes.

### Wireless
- **802.11 uses CSMA/CA**, not CSMA/CD, for two reasons: a radio cannot detect collisions while it is transmitting, and **hidden terminals** exist. It relies on DIFS/SIFS spacing, random backoff, link-layer **ACKs** and optional **RTS/CTS**.
- Wi-Fi standards:
  - 802.11n (Wi-Fi 4): 2.4 and 5 GHz
  - 802.11ac (Wi-Fi 5): 5 GHz
  - 802.11ax (Wi-Fi 6/6E): adds OFDMA; 6E adds the 6 GHz band
- Security: WEP is broken, WPA2 uses AES-CCMP, and WPA3 uses SAE.
- Other technologies:
  - Bluetooth (802.15.1): PAN
  - Zigbee (802.15.4): low-power IoT
  - WiMAX (802.16)

### VPN and NAT
- **IPsec** works at layer 3.
  - **AH** provides integrity and authentication only, with **no encryption**.
  - **ESP** provides **confidentiality**, plus optional integrity.
  - **Transport mode** protects only the payload (host-to-host).
  - **Tunnel mode** encapsulates the whole original IP packet in a new one (site-to-site VPN gateways).
  - Keys are negotiated with **IKE**.
- An **SSL/TLS VPN** works through a browser or client over 443 and does not need IPsec.
- **NAT types**:
  - **Static NAT** is one-to-one.
  - **Dynamic NAT** maps hosts to a pool of public addresses.
  - **PAT (NAT overload)** maps *many* private hosts to *one* public IP by giving each connection a different **source port**.
- NAT breaks end-to-end transparency, so inbound connections need **port forwarding**. NAT is not part of the IPv6 design.

---

## Part B: Data Structures and Algorithms

### Step-by-step DSA lessons

1. [Time complexity and recurrences](Time-Complexity.md) → retry **Q1–Q3**.
2. [Linked lists](Linked-Lists.md) → retry **Q9–Q11**.
3. [Binary trees, BSTs and AVL rotations](BST-and-AVL-Trees.md) → retry **Q12–Q16**.
4. [Binary heaps](Binary-Heaps.md) → retry **Q17–Q19**.
5. [Hashing and collisions](Hashing.md) → retry **Q20–Q21**.
6. [Graphs and shortest paths](Graphs-and-Shortest-Paths.md) → retry **Q22–Q25**.
7. [Minimum spanning trees, Prim's and Kruskal's](MST-Prim-and-Kruskal.md) → retry **Q26**.
8. [Sorting and searching](Sorting-and-Searching.md) → retry **Q27–Q28**.
9. [Dynamic programming and LCS](Dynamic-Programming-and-LCS.md) → retry **Q29–Q30**.

Use the [DSA question sheet](dsa.md) with solutions closed. Explain each answer before checking it.

### Complexity
- **Growth order**: 1 < log n < (log n)² < √n < n/log n < n < n log n < n² < n³ < 2ⁿ < n! < nⁿ.
- **Master theorem** for T(n) = aT(n/b) + Θ(n^d):
  - d < log_b a → Θ(n^(log_b a))
  - d = log_b a → **Θ(n^d log n)**
  - d > log_b a → Θ(n^d)
- Common recurrences:
  - T(n) = T(n/2) + 1 → log n (binary search)
  - 2T(n/2) + n → n log n (merge sort)
  - T(n−1) + n → n²
  - 2T(n−1) + 1 → 2ⁿ (Tower of Hanoi)
- **Loop tricks**:
  - an `i *= 2` loop runs **log n** times
  - an inner loop that runs i times while i doubles does 1 + 2 + 4 + … + n ≈ 2n of work, which is **O(n)**, not n log n
- **Amortized cost**: appending to a dynamic array (Java `ArrayList` grows by 1.5×) is amortized O(1), although a single resize costs O(n).

### Arrays, stacks and queues
- Array: access O(1); insertion or deletion in the middle O(n).
- **Stack (LIFO)** uses:
  - function calls and recursion
  - parenthesis matching
  - infix → postfix conversion
  - postfix evaluation
  - DFS
  - undo
- **Queue (FIFO)** uses: BFS, CPU scheduling, buffers.
- **Postfix evaluation**: push operands. When you meet an operator, pop **b**, then pop **a**, and push **a op b**; the order matters for − and ÷.
- **Infix → postfix**: operators go onto a stack. Precedence is ^ (right-associative) > * / > + −. Pop operators of higher or equal precedence (except for ^) before pushing a new one. `(` is pushed; `)` pops until the matching `(`.
- **Circular queue** of size n (with one slot kept empty):
  - empty when `front == rear`
  - **full when `(rear + 1) % n == front`**
  - capacity n − 1
- **Queue using two stacks**: amortized O(1) per operation. **Deque**: insertion and deletion at both ends. **Priority queue**: heap.

### Linked lists
| Operation | Singly linked | Doubly linked |
|---|---|---|
| Access k-th element | O(n) | O(n) |
| Insert at head | O(1) | O(1) |
| Insert after a known node | O(1) | O(1) (4 pointer updates) |
| Delete a known node | O(n) to find its predecessor | **O(1)** |
| Delete the tail, given a tail pointer | **O(n)** | O(1) |

- **Floyd's cycle detection** (tortoise and hare) runs in O(n) time with O(1) space.
- Reversing a list takes O(n) time with O(1) space using 3 pointers.
- The middle element is found with slow and fast pointers.

### Trees
- **Binary tree facts**:
  - At most 2^h nodes at level h; a tree of height h has at most 2^(h+1) − 1 nodes (taking the root as height 0).
  - **n₀ = n₂ + 1**: the number of leaves is one more than the number of nodes with two children.
  - A full binary tree with L leaves has L − 1 internal nodes and 2L − 1 nodes in total.
- **Array representation** (0-indexed): the children of node i are at **2i + 1** and **2i + 2**, and its parent is at **⌊(i − 1)/2⌋**. For a 1-indexed array, the children are at 2i and 2i + 1.
- **Traversals**:
  - Preorder: root, left, right.
  - Inorder: left, root, right. **Inorder of a BST is sorted.**
  - Postorder: left, right, root.
  - Level order: BFS with a queue.
  - **Preorder + inorder (or postorder + inorder) determines a unique tree.** Preorder + postorder alone does not, unless the tree is full.
- **BST**: search, insert and delete are O(h), so O(log n) when balanced and O(n) when skewed (sorted input).
  - Deleting a node with two children: replace it with its **inorder successor** (minimum of the right subtree) or its predecessor.
- **AVL tree**: balance factor ∈ {−1, 0, 1}; height ≤ 1.44 log₂ n.
  - Rotations: LL → single right rotation; RR → single left rotation; LR → left rotation then right; RL → right rotation then left.
  - An insertion needs at most **one** (single or double) rotation. A deletion may need O(log n) rotations.
  - The minimum number of nodes in an AVL tree of height h is N(h) = N(h−1) + N(h−2) + 1, with N(0) = 1 and N(1) = 2.
- **Red-black trees** are less strictly balanced than AVL trees but need fewer rotations. They back Java's `TreeMap` and the tree bins of `HashMap`.
- **Binary heap** (complete tree):
  - insert and extract are O(log n)
  - peek is O(1)
  - **bottom-up build-heap is O(n)**
  - finding the minimum in a max-heap is O(n), since it must be one of the leaves
  - heap sort is O(n log n), in-place and **unstable**
- **B / B+ trees**: multiway trees used for disk indexes (see chapter 06).

### Hashing
- Collision resolution:
  - **Chaining**: the load factor α can exceed 1; average search cost is O(1 + α).
  - **Open addressing** (α < 1):
    - **linear probing** causes *primary clustering*
    - **quadratic probing** causes secondary clustering
    - **double hashing** is the best of the three
- A prime table size spreads keys better.
- Java `HashMap`: chaining, treeifies a bucket into a red-black tree once it holds 8 entries, and resizes at a 0.75 load factor.

### Graphs
- Representation:
  - Adjacency matrix: O(V²) space; checking an edge is O(1).
  - Adjacency list: O(V + E) space.
- **BFS** uses a queue and finds **shortest paths by edge count** in unweighted graphs. **DFS** uses a stack or recursion and is the basis of cycle detection, topological sort and SCCs. Both run in **O(V + E)** with adjacency lists, or O(V²) with a matrix.
- A **back edge** in a DFS of a directed graph means there is a cycle.
- A **topological order** exists only for DAGs. Compute it with Kahn's algorithm (in-degree queue) or as the reverse of DFS finish order.
- Shortest-path algorithms:

| Algorithm | Handles | Time |
|---|---|---|
| Dijkstra | **non-negative weights only** | O((V + E) log V) with a binary heap |
| Bellman-Ford | negative edges; detects negative cycles | O(VE) |
| Floyd-Warshall | all pairs, negative edges allowed (no negative cycles) | O(V³) |

- **MST**:
  - **Kruskal**: sort the edges, then add them using union-find; O(E log E).
  - **Prim**: grow the tree from one vertex using a priority queue; O(E log V).
  - The MST is **unique if all edge weights are distinct**.
  - Every spanning tree of a graph with V vertices has V − 1 edges.

### Sorting and searching
| Algorithm | Best | Average | Worst | Extra space | Stable? |
|---|---|---|---|---|---|
| Bubble (with an early-exit flag) | n | n² | n² | 1 | Yes |
| Insertion | **n** | n² | n² | 1 | Yes |
| Selection | n² | n² | n² | 1 | **No** |
| Merge | n log n | n log n | n log n | **n** | Yes |
| Quick | n log n | n log n | **n²** (sorted input with first/last pivot) | log n | **No** |
| Heap | n log n | n log n | n log n | 1 | **No** |
| Counting / Radix | n + k | — | d(n + k) | n + k | Yes |

- **Comparison-sort lower bound: Ω(n log n).** Counting and radix sort escape it because they do not compare elements.
- Java's `Arrays.sort` uses dual-pivot quicksort for primitives and **TimSort** (stable) for objects.
- **Binary search** is O(log n) and needs sorted data with **random access**; it is O(n) on a linked list. Worst-case comparisons = ⌊log₂ n⌋ + 1.
- Interpolation search averages O(log log n) on uniformly distributed data.

### Recursion and dynamic programming
- Recursion needs a base case. Its stack depth equals the recursion depth, which is why deep recursion causes a StackOverflowError.
- Tail recursion can be turned into a loop, although Java does not perform tail-call optimization.
- **DP** applies when there are **overlapping subproblems** and **optimal substructure**. It can be top-down (memoization) or bottom-up (tabulation). Greedy algorithms need the greedy-choice property instead.
- **Classic DP problems**:

| Problem | Recurrence | Time |
|---|---|---|
| Fibonacci | — | O(n) |
| **LCS** | L[i][j] = L[i−1][j−1] + 1 if the characters match; otherwise max(L[i−1][j], L[i][j−1]) | O(mn) |
| 0/1 knapsack | — | O(nW), pseudo-polynomial |
| Edit distance | — | O(mn) |
| Matrix-chain multiplication | — | O(n³) |
| Coin change | — | O(n · amount) |
| LIS | — | O(n²), or O(n log n) |
