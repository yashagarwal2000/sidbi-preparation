# Networks and DSA | Past-paper drills and forecast

[Chapter and short lessons](README.md) · [All new sets](../past-and-forecast.md) · [Networks](networks.md) · [DSA](dsa.md)

## Where to find the actual past questions

These are **other exams**, not verified SIDBI Systems/IT questions. Use the PDF question numbers to attempt the originals. The exercises here use fresh wording, data and five choices; only the local answer key applies to them.

| Source | Past tasks worth trying | Check originals |
|---|---|---|
| [GATE CS1, 2025](https://gate2025.iitr.ac.in/doc/2025/2025_QP/CS1.pdf) | Q16 layer functions, Q22 TCP flags, Q40 route selection | [CS1 final key](https://gate2025.iitr.ac.in/doc/2025/2025_Key/CS1_Keys.pdf) |
| [GATE CS2, 2025](https://gate2025.iitr.ac.in/doc/2025/2025_QP/CS2.pdf) | Q16 ARP and acknowledgements, Q17 routing algorithms, Q36 stop-and-wait | [CS2 final key](https://gate2025.iitr.ac.in/doc/2025/2025_Key/CS2_Keys.pdf) |
| [GATE CS1, 2025](https://gate2025.iitr.ac.in/doc/2025/2025_QP/CS1.pdf) | Q18 MST vs shortest distance, Q26 BST properties, Q33 swap count, Q65 double hashing | [CS1 final key](https://gate2025.iitr.ac.in/doc/2025/2025_Key/CS1_Keys.pdf) |
| [GATE CS2, 2025](https://gate2025.iitr.ac.in/doc/2025/2025_QP/CS2.pdf) | Q13 full binary trees, Q29 BFS/DFS, Q37 effect of changing all edge weights | [CS2 final key](https://gate2025.iitr.ac.in/doc/2025/2025_Key/CS2_Keys.pdf) |

**Why these forecasts?** The [SIDBI notice, p. 33](https://www.sidbi.in/head/uploads/career_document/SIDBI_DETAILED_WEB_ADVT_ENGLISH_211126_21_11_2026.pdf#page=33) lists networking, data structures and algorithms. [IBPS SO IT 2024](https://www.bankersadda.com/ibps-so-mains-exam-analysis-2024-14-december/) reports DHCP, ARP, inorder traversal and merge-sort complexity. [IBPS SO IT 2025](https://www.bankersadda.com/ibps-so-mains-exam-analysis-2025/) reports layers, protocols, sorting and searching. These are topic reports only. The remaining drills target gaps in the [mistake log](../mistake-log.md), not measured SIDBI frequencies.

<details><summary>After attempting the original PDFs: check four past results</summary>

- **CS1 Q22:** B and D. The first TCP message sets SYN and the second sets both SYN and ACK. This source question allows multiple answers.
- **CS2 Q17:** A. Distance vector uses Bellman-Ford; link state uses Dijkstra.
- **CS1 Q33:** 435 swaps. All pairs of 30 descending values are inverted, so the count is 30 × 29 ÷ 2.
- **CS2 Q37:** C. Adding the same positive amount to every edge adds the same total to every spanning tree because each uses V − 1 edges. Two alternative paths can use different numbers of edges, so their ranking can change.

These results belong to the GATE papers. The exercises below have their own numbering and answers.
</details>

## Networks | Comparable-paper adaptations

### Q1. OSI functions · CS1 Q16

A laptop sends an application message. Which sequence correctly pairs three jobs with the OSI layer doing them?

(a) Routing: transport; framing: network; ports: data link  
(b) Routing: network; framing: data link; ports: transport  
(c) Routing: data link; framing: transport; ports: network  
(d) Routing: session; framing: physical; ports: presentation  
(e) Routing: application; framing: session; ports: transport

<details><summary>Solution</summary>

**Answer: (b)** The router uses IP at layer 3. A local link carries a frame at layer 2. TCP or UDP ports select the destination application at layer 4.

**Concept:** The network finds the host, the transport port identifies the service.
</details>

### Q2. TCP handshake · CS1 Q22

A client sends SYN with sequence number 70 and no data. The server accepts, choosing 900 as its starting sequence number. What should the server send next?

(a) ACK only, ack 70 (b) SYN only, seq 71 (c) FIN+ACK, ack 71 (d) SYN+ACK, seq 900, ack 71 (e) SYN+ACK, seq 901, ack 70

<details><summary>Solution</summary>

**Answer: (d)** The server announces its own 900 and acknowledges the client's SYN by asking for 71. Each side counts its own sequence numbers.

**Concept:** A SYN consumes one sequence number, even without payload.
</details>

### Q3. Route choice · CS1 Q40

A router has routes 10.0.0.0/8 via A, 10.4.0.0/16 via B, 10.4.8.0/24 via C, 10.4.8.128/25 via D and a default via E. Which interface serves 10.4.8.100?

(a) A (b) B (c) C (d) D (e) E

<details><summary>Solution</summary>

**Answer: (c)** The /25 starts at .128, so .100 is outside it. The /24 includes .100 and is more specific than /16 or /8.

**Concept:** Choose the longest prefix that actually matches, not simply the longest one listed.
</details>

### Q4. ARP · CS2 Q16

A laptop sends to an IPv4 server outside its subnet through its default gateway. Its ARP cache is empty. Whose MAC address does it normally resolve for the first Ethernet frame?

(a) The local gateway's (b) The remote server's (c) The DNS server's (d) Its own (e) The remote gateway's

<details><summary>Solution</summary>

**Answer: (a)** The laptop delivers the first frame to the local router. The IP destination is still the remote server.

**Concept:** Local next hop and final IP destination are different.
</details>

### Q5. Routing algorithms · CS2 Q17

Router X learns distances from neighbours. Router Y builds a link-state map and computes a shortest-path tree. Which algorithms match X and Y respectively?

(a) Prim and Kruskal (b) Dijkstra and Bellman-Ford (c) BFS and Prim (d) Kruskal and DFS (e) Bellman-Ford and Dijkstra

<details><summary>Solution</summary>

**Answer: (e)** Distance-vector routing uses a Bellman-Ford approach. Link-state routing such as OSPF uses Dijkstra on the network map.

**Concept:** A shortest-path tree and a minimum spanning tree solve different problems. See Q11.
</details>

### Q6. Stop-and-wait · CS2 Q36

A 2,000-bit frame travels over a 1 Mbps link. One-way propagation takes 4 ms. Ignore ACK transmission and processing time. What fraction of a successful cycle is spent transmitting data?

(a) 10% (b) 20% (c) 25% (d) 33.3% (e) 50%

<details><summary>Solution</summary>

**Answer: (b)** Sending takes 2,000 ÷ 1,000,000 seconds = 2 ms. The signal travels out and back in 8 ms. Utilization = 2 ÷ (2 + 8) = 20%.

**Concept:** Count both propagation delays. [Short lesson](Link-Utilization.md)
</details>

## Networks | Original forecast

### Q7. Subnetting

Which pair gives the network and broadcast addresses for 192.168.4.173/27?

(a) .128 and .191 (b) .161 and .190 (c) .160 and .192 (d) .160 and .191 (e) .172 and .175

<details><summary>Solution</summary>

**Answer: (d)** Five host bits give blocks of 32. The block containing 173 starts at 160 and stops just before 192. The usable hosts run from .161 to .190.

**Concept:** Network and broadcast are the block boundaries, not the first and last usable hosts. [Short lesson](Subnetting.md)
</details>

### Q8. Flow vs congestion control

A receiver advertises 18 KiB of free space. The sender's congestion window is 12 KiB and 5 KiB is already unacknowledged. With no other limits, how much **more** may be sent immediately?

(a) 5 KiB (b) 12 KiB (c) 7 KiB (d) 13 KiB (e) 18 KiB

<details><summary>Solution</summary>

**Answer: (c)** Flow control protects the receiver (18). Congestion control protects the network (12). The smaller limit is 12, of which 5 is already in use. That leaves 7 KiB.

**Concept:** Additional room = smaller window minus outstanding data. [Short lesson](TCP-Connection-and-Congestion-Control.md)
</details>

### Q9. DNS and DHCP

A new computer needs a leased IPv4 configuration. Later it needs the hostname associated with an IPv4 address. Which pair handles those tasks in order?

(a) DHCP and DNS PTR (b) ARP and DNS MX (c) DNS AAAA and DHCP (d) DNS CNAME and ARP (e) SNMP and DNS A

<details><summary>Solution</summary>

**Answer: (a)** DHCP leases configuration. PTR is the reverse DNS record. An A record goes the other way, from a name to an IPv4 address.

**Concept:** Separate address assignment, name resolution and local hardware lookup. [Short lesson](DNS-and-DHCP.md)
</details>

### Q10. VLANs and switching

A switch has one access port in VLAN 10 and another in VLAN 20. A third port connects to a router. What normally allows devices in the two VLANs to exchange IP traffic?

(a) Disabling STP (b) A single shared collision domain (c) A passive hub (d) A larger MAC table (e) Layer-3 routing between VLANs

<details><summary>Solution</summary>

**Answer: (e)** Each VLAN is a separate broadcast domain. A router or Layer-3 switch forwards between them when configured to do so.

**Concept:** A trunk carries VLANs; routing connects them. [Short lesson](VLANs.md)
</details>

## DSA | Comparable-paper adaptations

### Q11. Minimum spanning tree · CS1 Q18 and CS2 Q37

Three offices A, B and C can be joined by undirected links costing AB = 2, BC = 3 and AC = 4. What are the cheapest total cost to connect all offices and the shortest distance from A to C in the original graph, respectively?

(a) 4 and 4 (b) 5 and 5 (c) 5 and 4 (d) 6 and 4 (e) 9 and 5

<details><summary>Solution</summary>

**Answer: (c)** To connect everyone, buy AB and BC for 5. To travel only from A to C, the direct link costs 4. Prim starting at A chooses AB and then BC. Kruskal considers links in increasing cost, skipping any that form a cycle.

**Concept:** MST minimizes the total network bill, not one trip. [Short lesson](MST-Prim-and-Kruskal.md)
</details>

### Q12. Binary search tree · CS1 Q26

Insert 12, 5, 20, 8, 3 into an empty BST. What is its postorder traversal?

(a) 3,8,5,20,12 (b) 3,5,8,12,20 (c) 12,5,3,8,20 (d) 8,3,5,12,20 (e) 5,3,8,20,12

<details><summary>Solution</summary>

**Answer: (a)** The root 12 has children 5 and 20. Under 5, place 3 on the left and 8 on the right. Finish both children before their parent: 3,8,5 then 20 then 12.

**Concept:** Inorder gives sorted values; postorder puts the root last. [Short lesson](BST-and-AVL-Trees.md)
</details>

### Q13. Counting swaps · CS1 Q33

Bubble sort swaps adjacent out-of-order pairs until `5,4,3,2,1` is ascending. How many swaps occur?

(a) 4 (b) 5 (c) 8 (d) 10 (e) 20

<details><summary>Solution</summary>

**Answer: (d)** The first pass moves 5 past four smaller values, then 4 passes three, then 3 passes two, then 2 passes one. Total = 4 + 3 + 2 + 1 = 10.

**Concept:** Every adjacent swap removes one inversion.
</details>

### Q14. Full binary tree · CS2 Q13

Every node has either two children or none. A tree has 15 nodes. How many have two children?

(a) 6 (b) 7 (c) 8 (d) 14 (e) 15

<details><summary>Solution</summary>

**Answer: (b)** A 15-node tree has 14 parent-child edges. Each internal node contributes two edges, so there are 14 ÷ 2 = 7 internal nodes.

**Concept:** Count edges rather than drawing every possible shape.
</details>

### Q15. BFS and shortest paths · CS2 Q29

An unweighted network has links A–B, A–C, B–D, C–E and E–D. Which method guarantees the fewest links from A to D, and how many are needed?

(a) DFS, 3 (b) Prim, 2 (c) DFS, 2 (d) BFS, 3 (e) BFS, 2

<details><summary>Solution</summary>

**Answer: (e)** BFS reaches B and C at distance 1. It reaches D through B at distance 2. DFS could first explore A–C–E–D.

**Concept:** BFS uses a queue and explores in layers. [Short lesson](Graphs-and-Shortest-Paths.md)
</details>

## DSA | Original forecast

### Q16. Loop complexity

For input n = 16, an outer loop takes values 1, 2, 4 and 8. At each value i, the inner loop does i units of work. In general the loop doubles i while i is below n. Which pair gives the work at 16 and the tight growth rate?

(a) 64 and Θ(n log n) (b) 4 and Θ(log n) (c) 15 and Θ(n) (d) 16 and Θ(n²) (e) 15 and Θ(log n)

<details><summary>Solution</summary>

**Answer: (c)** 1 + 2 + 4 + 8 = 15. For powers of two the total is n − 1, not n times the number of outer iterations.

**Concept:** Add changing loop lengths before deciding the complexity. [Short lesson](Time-Complexity.md)
</details>

### Q17. Linked lists

The chain is A → B → C → D. You have a reference to B in a singly linked list. Which change removes C while keeping D reachable from A?

(a) Set C.next to null (b) Set B.next to B (c) Set A.next to C (d) Set B.next to C.next (e) Set B.next to null

<details><summary>Solution</summary>

**Answer: (d)** C.next already points to D. Assigning it to B.next gives A → B → D. Setting B.next to null would also lose D.

**Concept:** To bypass a node, change the preceding link. [Short lesson](Linked-Lists.md)
</details>

### Q18. Max-heap insertion

The max-heap array is `[30,18,22,4,8]`. Append 26 and restore heap order. Which array results?

(a) [30,18,26,4,8,22] (b) [30,26,22,4,8,18] (c) [26,18,30,4,8,22] (d) [30,18,22,4,8,26] (e) [30,26,18,22,4,8]

<details><summary>Solution</summary>

**Answer: (a)** Index 5 has parent index (5−1) ÷ 2 = 2. Swap 26 with 22. Its next parent is 30, so stop.

**Concept:** Sift up along the new node's own parent chain. [Short lesson](Binary-Heaps.md)
</details>

### Q19. Hash collisions

Seven slots are numbered 0 to 6. Insert 6, 13 and 20 in order, starting at key mod 7 and using linear probing with wraparound. Where does 20 land?

(a) 0 (b) 2 (c) 6 (d) 3 (e) 1

<details><summary>Solution</summary>

**Answer: (e)** Every key starts at slot 6. The first gets 6, the second wraps to 0, and the third reaches 1.

**Concept:** A collision does not overwrite an occupied slot. [Short lesson](Hashing.md)
</details>

### Q20. Stable sorting

Records arrive in order `(2,A), (1,B), (2,C)`. Sort by the number only. Which result and algorithm guarantee that A stays before C in the standard stable implementation?

(a) B,C,A using insertion sort (b) B,A,C using merge sort that takes the left item on ties (c) A,C,B using bubble sort (d) B,C,A using stable merge sort (e) A,B,C using heap sort

<details><summary>Solution</summary>

**Answer: (b)** B comes first because 1 is smaller than 2. A and C are tied, so their input order must survive. Taking the left item on ties preserves that order during merging.

**Concept:** Stable means equal-key records retain their relative order. [Short lesson](Sorting-and-Searching.md)
</details>

## Answer key

1 b · 2 d · 3 c · 4 a · 5 e · 6 b · 7 d · 8 c · 9 a · 10 e  
11 c · 12 a · 13 d · 14 b · 15 e · 16 c · 17 d · 18 a · 19 e · 20 b
