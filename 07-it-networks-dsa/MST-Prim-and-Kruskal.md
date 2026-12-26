# Minimum spanning trees: connect every branch

[Study order](README.md) | [Retry Q26](dsa.md)

Four bank branches need cable links. You pay to lay each cable once. A message can pass through another branch, so you need not buy a direct cable between every pair. Which links give the **smallest total bill**?

## 1. Read the quotation

Each letter is a branch (**vertex**). Each line is a possible two-way cable (**undirected edge**). Its number is the cost (**weight**) in thousands of rupees.

```text
A ───4─── B
│       ╱ │
5     2   8
│   ╱     │
C ───6─── D
```

The diagonal is `B–C`, costing 2. There is no direct `A–D` cable.

- **Connected:** every branch can reach every other branch, possibly through intermediate stops.
- **Tree:** connected, with no cycle (closed loop). There is exactly one simple route between each pair.
- **Spanning:** includes every vertex of the original graph.
- **Minimum spanning tree (MST):** the spanning tree with the lowest sum of edge weights.

Start with four separate groups. Each useful link joins two groups, reducing the count by one. To get from four groups to one takes **three links**. In general, a spanning tree on `V` vertices has **V − 1 edges**. If the original graph is disconnected, no single spanning tree exists.

## 2. Prim: extend one connected network

Start at A. Each time, look at **all** cables with one end inside the connected group and the other outside. Buy the cheapest of those.

| Already connected | Eligible cables | Buy | Bill so far |
|---|---|---|---|
| A | AB 4, AC 5 | AB 4 | 4 |
| A, B | AC 5, BC 2, BD 8 | BC 2 | 6 |
| A, B, C | BD 8, CD 6 | CD 6 | 12 |

Why not start with BC at 2? Neither end touches A. Why not take AC at 5 in the last row? Both ends are already inside. It would complete the loop A–B–C–A and leave D out.

The split between inside and outside is a **cut**. The cheapest edge across that cut is safe to choose. Even if the last branch added was C, Prim can still choose an edge from A or B.

## 3. Kruskal: read the whole price list

Use the same map. This time, sort **all** edges from cheapest to dearest. Buy a cable only if its ends are in different groups.

| Next cable | Decision | Groups afterwards | Bill |
|---|---|---|---|
| BC 2 | Buy: B and C were separate. | `{A} {B,C} {D}` | 2 |
| AB 4 | Buy: A joins B's group. | `{A,B,C} {D}` | 6 |
| AC 5 | Skip: A already reaches C via B. | `{A,B,C} {D}` | 6 |
| CD 6 | Buy: D joins the group. | `{A,B,C,D}` | 12 |

Stop after three accepted edges. BD 8 is still on the list, but the job is done.

**Union-find** keeps track of the groups. **Find** tells you which group an endpoint belongs to. If the two groups differ, accept the edge and **union** (merge) them. Otherwise skip the edge **before** a cycle forms. Sorting dominates the usual running time: **O(E log E)** for `E` edges on a connected graph.

```text
Prim:      AB, BC, CD
Kruskal:   BC, AB, CD

Installed: A ──4── B ──2── C ──6── D
Bill:      4 + 2 + 6 = 12  (₹12,000)
```

Prim grows one tree. Kruskal may build several separate pieces before joining them. Here they choose the same cables in different orders.

## 4. Why this isn't a shortest-path tree

Suppose instead the numbers measure travel time and you want the quickest routes **from A**. Look at C.

```text
Via the MST:     A → B → C    4 + 2 = 6
On the full map: A → C            5 = 5
```

Prim takes BC because the **new cable** costs only 2. [Dijkstra](Graphs-and-Shortest-Paths.md) keeps AC because the **whole journey** from A costs only 5 that way.

The shortest routes from A are AB (4), AC (5) and A–C–D (11, beating A–B–D at 12). Their tree uses AB, AC and CD. Buying those links would cost `4 + 5 + 6 = 15`, not 12. A cheaper network can give a longer journey.

## 5. Spot the traps in Q26

| Claim | Check |
|---|---|
| Always include the heaviest edge. | No. BD 8 was unused. But if a costly edge is the only link to a branch, it is compulsory. |
| Prim fails with negative weights. | No. A discount can make a cable's net cost negative. Both algorithms still compare costs correctly. |
| All weights distinct means a unique MST. | Yes. Ties can allow several MSTs, but do not guarantee them. A graph already shaped like a tree has only one spanning tree even with ties. |
| An MST always gives shortest routes from the start. | No. Compare 6 with 5 for C. |
| Kruskal removes cycles at the end. | No. It rejected AC immediately. |

**Q26: (c).** Remember the precise cycle rule: the **strictly** heaviest edge on a cycle cannot be in an MST. If several edges tie for heaviest, one of them may still be selected.

## 6. Try without looking

1. Start Prim at D instead of A. Which three cables are bought, in order?
2. On the original map, why does Kruskal reject AC 5 but accept the more expensive CD 6?
3. Suppose AC now costs 4 instead of 5. Can you find two minimum trees? What is each bill?
4. A connected graph has eight vertices. How many edges does Kruskal **accept**, regardless of how many it examines?

<details><summary>Check your reasoning</summary>

1. CD 6 beats BD 8. Then BC 2 brings in B. Finally AB 4 beats AC 5. Total 12 again.
2. A and C already belong to one group. D is still separate, so CD joins two groups.
3. Take BC 2 and CD 6. Connect A with either AB 4 or AC 4. Both bills are 12.
4. Seven. Each accepted edge reduces the group count by one, from eight to one.

</details>

Retry [Q26](dsa.md) with the solution closed. For each option, say whether you are comparing a single cable, the whole bill or a journey from one branch.
