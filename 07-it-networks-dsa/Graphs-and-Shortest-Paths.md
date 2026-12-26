# Graphs and shortest paths: how do I get there?

[Study order](README.md) | [Retry Q22–Q25](dsa.md)

Imagine a map of bank branches. Would you rather take one bus costing ₹50 or two buses costing ₹10 each? The answer depends on whether you want the **fewest rides** or the **lowest fare**.

## 1. Read the map

A **graph** is a set of points and links. Each branch is a **vertex** (node). A direct route is an **edge**. Two points joined by an edge are **neighbours**.

```text
A ─── B ─── D
│           │
C ───────── E
```

- A line means travel both ways (**undirected**). An arrow `A → B` permits that direction only (**directed**).
- A **path** is a route along edges. `A → C → E` takes two hops, even though it names three branches.
- A **cycle** is a loop, such as A to B to D to E to C and back to A.
- A **weight** is a number on an edge, such as its fare. On this **unweighted** map, count each hop as one.

## 2. Visit the branches two ways (Q22)

Start at A. Whenever there is a choice, consider neighbours alphabetically. Mark each vertex when you first discover it so the loop cannot keep you going forever.

**Breadth-first search (BFS)** visits in layers. Use a **queue** like a bank counter: first in, first out. Start with `[A]`. Take from the left and add new neighbours at the right.

| Take out | Newly discovered | Queue afterwards |
|---|---|---|
| A | B, C | `[B, C]` |
| B | D | `[C, D]` |
| C | E | `[D, E]` |
| D | None: E is already marked | `[E]` |
| E | None | `[]` |

Order: `A, B, C, D, E`. The layers are `A` (0 hops), `B, C` (1) and `D, E` (2). BFS finds a shortest route to E via C because it checks all one-hop stops before exploring two-hop stops.

**Depth-first search (DFS)** follows one route until stuck, then backs up. A **stack** remembers the current route: last in, first out. Recursive calls do this automatically.

```text
Go deeper: A → B → D → E → C
Back up:   C → E → D → B → A
```

At C both A and E are marked. Back at E there is nothing new either. Keep backing up until A has no unvisited neighbour. The first visit to E took **three** hops via B and D. DFS does not guarantee the fewest hops.

**Time:** `V` counts vertices and `E` counts edges. An **adjacency list** stores each point's neighbours, e.g. `A: B, C`. Both searches take **O(V + E)** for a full traversal. An **adjacency matrix** is a square table of possible links. Scanning a whole row per point takes **O(V²)** overall. If part of the map is disconnected, restart at an unvisited point to cover it.

## 3. Which task can I do next? (Q23)

Now arrows mean "must happen before". Check identity (A) and address (B) before approving an account (C). Only then issue the card (D).

```text
A ──┐
    ├──→ C ──→ D
B ──┘
```

A **topological order** puts the tail of every arrow before its head. It exists exactly for a **DAG**: a directed acyclic graph, meaning no directed loop.

**Kahn's method:** count incoming arrows (**in-degree**). Pick a task with zero prerequisites left, remove its outgoing arrows and update the counts.

1. Start: `A=0, B=0, C=2, D=1`. Either A or B is ready.
2. Do A. C drops to 1, so it must still wait.
3. Do B. C drops to 0.
4. Do C. D drops to 0. Do D.

Both `A, B, C, D` and `B, A, C, D` work. Add `D → C` and neither C nor D can go first after A and B. Getting stuck with tasks left proves a cycle.

**DFS alternative:** on a DAG, write each vertex when you finish it, then reverse that list. Starting with A here gives finishes `D, C, A, B`, hence `B, A, C, D`. An arrow back to a vertex still on the current DFS route (a **back edge**) proves a directed cycle. A **cross edge** to a finished branch, like `B → C` here, does not. On an undirected map, ignore the link straight back to your parent; another visited neighbour signals a cycle.

## 4. Which shortest-path algorithm? (Q24)

The **source** is the starting point. **Distance** means the smallest total cost from the source, not necessarily kilometres.

| What does the question ask for? | Choose | Why? |
|---|---|---|
| Fewest hops, or all fares the same positive amount | BFS | Each layer adds one ride. |
| One source, all weights zero or positive | Dijkstra | The cheapest remaining distance can be made final. |
| One source, negative edges possible | Bellman-Ford | It rechecks earlier estimates. Worst-case time O(VE). |
| Every source to every destination | Floyd-Warshall | It tries each vertex as an intermediate stop. Time O(V³). Negative edges are allowed. |

**Why not Dijkstra with a negative edge?** Suppose `S → A` costs 2, `S → B` costs 5 and `B → A` costs −4 (a rebate). Dijkstra would finalise A at 2. But going via B costs `5 − 4 = 1`. There isn't even a cycle.

A **negative cycle** is a loop whose total is below zero. If you can reach it on the way to your destination, each extra lap lowers the cost. There is no finite cheapest route for that pair. Bellman-Ford checks all edges for up to `V − 1` rounds. A further improvement on the next pass reveals a negative cycle reachable from the source.

## 5. Work through Dijkstra from S (Q25)

Read each row as the outgoing arrows from one point. The number in brackets is the cost of that edge alone.

```text
S → A(4), B(1)
B → A(2), C(8), D(7)
A → C(5)
C → D(1), E(3)
D → E(2)
```

Write 0 at S and `∞` (no known route yet) elsewhere. Each round, **finalise the unfinished vertex with the smallest known total**. For each outgoing arrow, add its weight to that total. Keep the new value only if it is smaller. This check is called **relaxation**.

| Finalise | S | A | B | C | D | E | Calculations |
|---|---|---|---|---|---|---|---|
| Start | 0 | ∞ | ∞ | ∞ | ∞ | ∞ | Start at S for free. |
| S | 0 | 4 | 1 | ∞ | ∞ | ∞ | A gets `0 + 4`; B gets `0 + 1`. |
| B | 0 | 3 | 1 | 9 | 8 | ∞ | A improves to `1 + 2`; C gets `1 + 8`; D gets `1 + 7`. |
| A | 0 | 3 | 1 | 8 | 8 | ∞ | C improves from 9 to `3 + 5 = 8`. |
| C | 0 | 3 | 1 | 8 | 8 | 11 | D keeps 8 because `8 + 1 = 9` is worse. E gets `8 + 3`. |
| D | 0 | 3 | 1 | 8 | 8 | 10 | E improves from 11 to `8 + 2 = 10`. |
| E | 0 | 3 | 1 | 8 | 8 | 10 | No outgoing arrows. Done. |

C and D tied at 8. Either can go first. If D goes first, E gets 10 straight away and C's offer of 11 is rejected.

```text
To D: S → B → D      1 + 7     =  8
To E: S → B → D → E  1 + 7 + 2 = 10
```

**Q25: (d).** The 7 on `B → D` is not the cost from S. And 11 is only the first offer for E, not its final distance.

## 6. Try without looking

1. On the first map, start at A but consider C before B. What changes about the BFS route length to E?
2. Can `A, C, B, D` be a topological order for the account example?
3. One source, one negative edge, no cycle. Is Dijkstra guaranteed to work?
4. In Q25, change only `D → E` to 5. Which route now wins for E?

<details><summary>Check your reasoning</summary>

1. Nothing. The queue order changes, but E is still two hops away via C.
2. No. `B → C` requires B to come first.
3. No. A later rebate can improve a finalised distance. Bellman-Ford handles it.
4. Via D costs `8 + 5 = 13`. Via C costs `8 + 3 = 11`, so take `S → B → A → C → E`.

</details>

Retry [Q22–Q25](dsa.md) with the solutions closed. Next: [What if we pay to build the whole network?](MST-Prim-and-Kruskal.md)
