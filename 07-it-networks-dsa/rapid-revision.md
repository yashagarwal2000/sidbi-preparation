# Networks and DSA · Rapid revision

[Last look](../rapid-revision.md) · [Chapter](README.md)

**15 minutes + 5 optional.** First recognise the problem, then calculate. For a graph, decide whether the question wants a **route** or a **network connecting everyone**.

## 0–3 min · Addressing and routing

**[Subnetting](Subnetting.md):** write the weights, then add 1-bits from the left. The weights are **not** mask values.

```text
Octet weights:    128  64  32  16   8   4   2   1
Mask bits on:  0    1   2   3   4   5   6   7   8
Mask value:    0  128 192 224 240 248 252 254 255
```

Example: `192.168.1.77/26`. First 24 bits fill three octets; 2 more give **192**. Block = `256−192=64`. Starts: 0, 64, 128, 192. The 77 falls in **64–127**. Network `.64`, broadcast `.127`, hosts `.65–.126`. Ordinary subnet: `2^(32−26)−2=62` usable. Don't subtract two for a point-to-point `/31` or a `/32` host route.

| Cue | Answer |
|---|---|
| Need 6 equal subnets of a /24 | Borrow 3 bits (`2³=8`), giving **/27**. Reverse: four contiguous, correctly aligned /24s aggregate to /22. |
| Several routes match | **Longest matching prefix** wins: /26 beats /24, then /16, then default /0. Not the lowest metric across different prefixes. |
| Private IPv4 | `10/8`, `172.16–172.31` (second octet), `192.168/16`. PAT lets hosts share one public address via ports. IPv6: 128 bits, no broadcast. |
| Packet going outside LAN | Destination IP is the remote host; first frame's destination MAC is the **gateway**. ARP finds the IPv4 next-hop MAC. IPv6 uses neighbour discovery. |
| Routing family | RIP: distance vector, hops (16 unreachable). OSPF: link state, Dijkstra. BGP: path vector between autonomous systems, TCP 179. |

## 3–6 min · Follow a packet

| Clue | Rule |
|---|---|
| OSI, top down | Application, presentation, session → TCP/IP application. Transport = segments/ports; network = packets/IP; data link = frames/MAC; physical = bits. |
| Switching | Switch learns **source** MAC, forwards by **destination** MAC. VLAN separates broadcasts; trunk carries multiple VLANs. STP prevents L2 loops. Router connects subnets. |
| Transport | TCP reliable ordered byte stream; UDP datagrams. TCP setup: SYN → SYN-ACK → ACK. SYN and FIN each use one sequence number; a plain ACK uses none. |
| Byte arithmetic | `SEQ 1000` with 300 data bytes covers 1000–1299. If all earlier bytes arrived, **ACK 1300** = next byte wanted. |
| TCP windows | **rwnd** protects receiver, **cwnd** protects network. Limit ≈ smaller window. Slow start roughly doubles per RTT; congestion avoidance adds ≈1 segment per RTT. Classic Reno: timeout → restart small; 3 duplicate ACKs → fast retransmit/recovery. |
| Lookups | DNS 53 UDP/TCP: A = IPv4, AAAA = IPv6, PTR = reverse, MX = mail, CNAME = alias. DHCP UDP 67 server / 68 client: **Discover, Offer, Request, ACK**. |
| Ports by job | SSH 22; FTP control 21; SMTP 25; HTTP 80; HTTPS 443; POP3 110; IMAP 143; TFTP UDP 69; NTP UDP 123; SNMP 161 queries / 162 traps. |
| Link and tunnel | Shared half-duplex Ethernet: CSMA/CD; full duplex: no collisions. Wi-Fi: CSMA/CA. IPsec AH authenticates; ESP can encrypt. |

**[Windows](Link-Utilization.md):** transmission `Tt = frame bits / bit rate`; propagation `Tp = distance / signal speed`. Neglect ACK time, errors and processing: cycle `Tt + 2Tp`. With 8 ms and 20 ms, cycle = **48 ms**. Window 3: `3×8/48=50%`; 6 fills the link. Cap at 100%.

- `k` sequence bits: Go-Back-N sender ≤ `2^k−1`; equal Selective Repeat windows ≤ `2^(k−1)`. Window 25 needs **5 bits vs 6**.
- Hamming: smallest `r` with `2^r ≥ data bits + r + 1`; for 12 bits, 16 < 17, so **5**. CRC: append generator-degree zeros, divide using XOR, append remainder to original data.

## 6–9 min · Growth, trees, heaps, hashing

| See this | Think this |
|---|---|
| Divide by 2 repeatedly | `log₂ n` steps. Doing n work per level → `n log n`. But `1+2+4+…+n=2n−1` is **linear**. |
| `4T(n/2)+n²` | Four children each cost `(n/2)²`, so **n² per level** for log n levels → `Θ(n² log n)`. |
| List vs array | Array indexing O(1); linked-list lookup O(n). Given predecessor, unlink in O(1). Slow/fast pointers detect cycles. Stack LIFO; queue FIFO. |
| BST traversal | Root first = preorder, middle = inorder (sorted), last = postorder. Two-child deletion: successor or predecessor. Search O(height), worst O(n). Full binary tree: leaves = internal nodes + 1. |
| AVL imbalance | LL → rotate right; RR → left; LR → left on child then right; RL → right then left. |
| Max-heap | Complete tree, parent ≥ children, siblings unordered. Zero-based parent `floor((i−1)/2)` for i>0; children `2i+1,2i+2`. Insert up, remove root down, each O(log n); build bottom-up O(n). |
| Hash collision | Chaining: bucket list. Linear probing: next slot, wrap around. Quadratic: squared offsets. Double hashing: second step function. Load factor = keys/slots. Average search O(1) under suitable conditions, worst O(n). |

## 9–12 min · Graphs, sorting and dynamic programming

| Question | Pick |
|---|---|
| Fewest edges / deep exploration | BFS queue / DFS recursion or stack. Both O(V+E) with adjacency lists; O(V²) scanning a matrix. |
| Prerequisites | Kahn: take zero in-degree, decrement neighbours. Stuck before finishing → directed cycle. |
| Shortest distances | Dijkstra: non-negative edges. Bellman-Ford: negative edges and reachable negative-cycle detection. Floyd-Warshall: all pairs O(V³). |
| Cheapest connected cable network | MST of a connected undirected graph. Prim grows one tree; Kruskal sorts edges, skips cycles. `AB4 AC5 BC2 BD8 CD6` → **BC2 + AB4 + CD6 = 12**. AC would close a cycle. |
| Sort equal keys without disturbing ties | Standard insertion, bubble and merge are stable. Insertion: linear on sorted input. Merge: O(n log n), extra array space. Heap: O(n log n), usually unstable. Quick: average O(n log n), worst O(n²) with bad pivots. Counting: O(n+k) for small key range k. |
| [LCS](Dynamic-Programming-and-LCS.md) | May skip characters, never reorder. Start row/column at zero. Match → diagonal + 1; mismatch → max(above, left). `ACBDEA` and `ABCDA` → `ABDA`, length **4**. Time O(mn). |

## 12–15 min · Cover and solve

1. `10.0.0.145/28`: network, broadcast, usable count?
2. A SYN has sequence 70. What ACK follows? What if the next segment carries 20 bytes?
3. In a zero-based heap, find parent and children of index 9 if present.
4. A delivery graph has a negative edge, no negative cycle. One source: which algorithm?

<details><summary>Answers</summary>

1. Block 16: `.144–.159`, **14** usable.
2. **71**, then **91**. SYN consumes 1; the data consumes 20.
3. **4, 19, 20**. Do not use the one-based formulas.
4. **Bellman-Ford**. Dijkstra can fail even without a negative cycle.

</details>

## Optional 15–20 min · Do three traces

Insert 35 into max-heap `[30,20,25,10]`. Separately insert 9, 16, 23 into an empty seven-slot table using `key mod 7` and linear probing. Finally sort tasks `A→C, B→C, C→D` by prerequisites.

<details><summary>Trace check</summary>

35 swaps with 20 then 30 → **[35,30,25,10,20]**. All keys hash to 2; they occupy **2, 3, 4**. **A and B** can swap, then **C, D**. Add `D→C` and neither C nor D can start.

</details>
