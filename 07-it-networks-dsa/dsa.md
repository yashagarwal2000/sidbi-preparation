# Data Structures & Algorithms: 30 MCQs

[← Chapter README](README.md) · 50 questions ≈ 60 min in the exam → aim for ≤ 70 s per question.

For traversal and heap questions, sketch the tree in the margin. It is faster and safer than doing it in your head. Log every wrong or guessed question in the [mistake log](../mistake-log.md).

---

### Q1. Which ordering is correct in increasing order of asymptotic growth?
(a) log n < (log n)² < √n < n/log n < n log n < n² < 2ⁿ (b) (log n)² < log n < √n < n/log n < n log n < n² < 2ⁿ (c) log n < √n < (log n)² < n/log n < n log n < n² < 2ⁿ (d) log n < (log n)² < n/log n < √n < n log n < n² < 2ⁿ (e) log n < (log n)² < √n < n log n < n/log n < n² < 2ⁿ

<details><summary>Solution</summary>

**Answer: (a)**
Explanation: Any power of log n grows more slowly than any positive power of n, so (log n)² < √n = n^0.5. Next, n/log n > √n, because n^0.5 > log n. Finally, n/log n < n < n log n.
**Concept:** polylog < polynomial < exponential.
</details>

### Q2. What is the time complexity of this Java fragment as a function of n?
```java
int count = 0;
for (int i = 1; i < n; i *= 2)
    for (int j = 0; j < i; j++)
        count++;
```
(a) O(log n) (b) O(n log n) (c) O(n) (d) O(n²) (e) O(log² n)

<details><summary>Solution</summary>

**Answer: (c)**
Explanation: The inner loop runs 1 + 2 + 4 + … + 2^(k), where 2^(k) < n, and this geometric series sums to less than 2n. So the total is **O(n)**. For example, n = 1024 gives a count of 1023. The common mistake is to multiply log n outer iterations by n inner iterations to get n log n.
**Concept:** A geometric series is dominated by its largest term.
</details>

### Q3. What does the recurrence T(n) = 4T(n/2) + n² solve to?
(a) Θ(n²) (b) Θ(n² log n) (c) Θ(n³) (d) Θ(n log n) (e) Θ(n² log² n)

<details><summary>Solution</summary>

**Answer: (b)**
Explanation: Here a = 4 and b = 2, so log_b a = 2, which equals d = 2. This is the "equal" case of the Master theorem, so T(n) = Θ(n^d log n) = **Θ(n² log n)**. If the extra term were n instead of n², the answer would be Θ(n²).
**Concept:** Master theorem: when d = log_b a, multiply by log n.
</details>

### Q4. A Java `ArrayList` grows its backing array by a constant factor (1.5×) when it is full. What is the cost of `add()` at the end of the list?
(a) Every add takes O(n) (b) The amortized cost is O(log n) (c) The cost is O(1) in the worst case for every add (d) The amortized cost is O(n) (e) The amortized cost is O(1), although an occasional add that triggers a resize costs O(n)

<details><summary>Solution</summary>

**Answer: (e)**
Explanation: Resizes happen at geometrically increasing sizes, so the total copying for n adds is O(n). Spread across n operations, that is O(1) each. A single add can still take O(n) when it triggers a resize, which is why (c), "worst case O(1)", is wrong.
**Concept:** Geometric growth gives amortized O(1) appends.
</details>

### Q5. Evaluate the postfix expression below, where `^` means exponentiation.
```
7 2 3 * - 4 2 ^ 8 / +
```
(a) 1 (b) 3 (c) 5 (d) 9 (e) 2

<details><summary>Solution</summary>

**Answer: (b)**

| Step | Stack after the step |
|---|---|
| Push 7, 2, 3 | 7 2 3 |
| `*`: 2 × 3 | 7 6 |
| `-`: 7 − 6 | 1 |
| Push 4, 2 | 1 4 2 |
| `^`: 4² | 1 16 |
| Push 8 | 1 16 8 |
| `/`: 16 ÷ 8 | 1 2 |
| `+`: 1 + 2 | **3** |

When you pop for an operator, the first value popped is the **right** operand.
**Concept:** Postfix: pop b, then pop a, and push a op b.
</details>

### Q6. Which of the following is NOT typically implemented using a stack?
(a) Managing function calls and recursion (b) Checking for balanced parentheses (c) Converting infix to postfix (d) Breadth-first traversal of a graph (e) Undo operations in an editor

<details><summary>Solution</summary>

**Answer: (d)**
Explanation: BFS visits vertices level by level, which needs FIFO order, so it uses a **queue**. DFS is the traversal that uses a stack, either explicitly or through recursion.
**Concept:** BFS uses a queue; DFS uses a stack.
</details>

### Q7. A circular queue is stored in an array of size n, and one slot is always kept empty to tell "full" from "empty". Which statement is correct?
(a) The queue is full when (rear + 1) % n == front, and it holds at most n − 1 elements (b) The queue is full when front == rear (c) The queue is full when rear == n − 1 (d) The queue is full when (front + 1) % n == rear (e) The queue can hold n + 1 elements

<details><summary>Solution</summary>

**Answer: (a)**
Explanation: front == rear means the queue is **empty**. Sacrificing one slot keeps the two conditions distinct. Option (c) describes the "full" test of a linear, non-circular queue.
**Concept:** Circular queue: full when (rear + 1) mod n = front.
</details>

### Q8. A queue is implemented with two stacks: enqueue pushes onto stack `in`, and dequeue pops from stack `out`, first moving everything from `in` to `out` only when `out` is empty. What is the cost per operation?
(a) Every dequeue costs O(n) (b) The amortized cost is O(1), because each element is moved from `in` to `out` at most once (c) Enqueue costs O(n) (d) A queue cannot be built from stacks (e) The amortized cost is O(log n)

<details><summary>Solution</summary>

**Answer: (b)**
Explanation: Each element is pushed twice and popped twice over its lifetime, so n operations cost O(n) in total. One dequeue can cost O(n) when it triggers a transfer, but that cannot happen on every dequeue.
**Concept:** Amortized analysis by counting the moves made per element.
</details>

### Q9. Which statement about Floyd's cycle-detection algorithm on a singly linked list is correct?
(a) It needs an O(n) hash set (b) The fast pointer must move 3 steps at a time (c) A slow pointer moves 1 step and a fast pointer moves 2 steps; they meet if and only if there is a cycle, using O(n) time and O(1) extra space (d) It works only on doubly linked lists (e) It takes O(n²) time

<details><summary>Solution</summary>

**Answer: (c)**
Explanation: Inside the cycle, the gap between the two pointers shrinks by one step on each move, so they must meet. To find the start of the cycle, reset one pointer to the head and move both 1 step at a time; they meet at the start. A hash set also works but uses O(n) space.
**Concept:** Tortoise and hare: O(1) space.
</details>

### Q10. In a singly linked list, you are given only a pointer to a node that is **not the last** node, with no head pointer. How can you delete that node, and what does it cost?
(a) It is impossible without the head pointer (b) Set the node pointer to null, in O(1) (c) Traverse from the head, in O(n) (d) Copy the next node's data into this node and unlink the next node, in O(1) (e) Use method (d), which also works for the last node

<details><summary>Solution</summary>

**Answer: (d)**
Explanation: `node.val = node.next.val; node.next = node.next.next;`. This trick fails for the tail, because there is no next node to copy, so (e) is wrong. Setting a local pointer to null does not change the list at all.
**Concept:** Delete a node by copying its successor into it.
</details>

### Q11. Which statement comparing arrays and linked lists is correct?
(a) A linked list gives O(1) access by index (b) Inserting at the front of an array is O(1) (c) Inserting into a singly linked list after a given node is O(1), but reaching the k-th element is O(n), whereas an array gives O(1) access by index but O(n) insertion in the middle (d) Linked lists have better CPU-cache locality than arrays (e) Deleting the last node of a singly linked list is O(1) when a tail pointer is kept

<details><summary>Solution</summary>

**Answer: (c)**
Explanation: Option (e) is the trap. A tail pointer lets you *append* in O(1), but to delete the tail you must find its predecessor, which takes O(n) unless the list is doubly linked. Arrays are contiguous in memory, so their cache locality is better.
**Concept:** Arrays give random access; linked lists give cheap local insertion.
</details>

### Q12. A binary tree has the preorder and inorder traversals below. What is its postorder traversal?
```
Preorder: M G C A K H P N T S
Inorder:  A C G H K M N P S T
```
(a) A C K H G N S T P M (b) A C H K G N T S P M (c) C A H K G N S T P M (d) A C H K G N S T P M (e) A C H K G S N T P M

<details><summary>Solution</summary>

**Answer: (d)**
Explanation: Rebuild the tree one root at a time. The first preorder letter of each part is its root, and the inorder sequence splits the rest into left and right.

| Part | Root | Left (inorder) | Right (inorder) |
|---|---|---|---|
| Whole tree | M | A C G H K | N P S T |
| Left subtree | G | A C | H K |
| Under G, left | C | A | — |
| Under G, right | K | H | — |
| Right subtree | P | N | S T |
| Under P, right | T | S | — |

Postorder (left, right, root) is A C | H K | G | N | S T | P | M.
**Concept:** Preorder gives the root; inorder splits the left and right subtrees.
</details>

### Q13. These keys are inserted, in order, into an empty BST: 45, 20, 65, 10, 30, 55, 80, 25, 35, 70. What is the postorder traversal?
(a) 10 25 30 35 20 55 70 80 65 45 (b) 10 20 25 30 35 45 55 65 70 80 (c) 10 35 25 30 20 55 70 80 65 45 (d) 25 35 30 10 20 70 55 80 65 45 (e) 10 25 35 30 20 55 70 80 65 45

<details><summary>Solution</summary>

**Answer: (e)**
Explanation: The tree looks like this:

| Node | Left child | Right child |
|---|---|---|
| 45 (root) | 20 | 65 |
| 20 | 10 | 30 |
| 30 | 25 | 35 |
| 65 | 55 | 80 |
| 80 | 70 | — |

Postorder: the left subtree gives 10 25 35 30 20, the right subtree gives 55 70 80 65, and the root 45 comes last. Option (b) is the inorder traversal, which is always sorted for a BST.
**Concept:** Postorder visits the left subtree, then the right, then the root.
</details>

### Q14. A node with two children is deleted from a BST. Which replacement keeps it a valid BST?
(a) Its inorder successor (the minimum of its right subtree) or its inorder predecessor (the maximum of its left subtree), after which that successor or predecessor, which has at most one child, is deleted from its old position (b) Its parent (c) Any leaf of the tree (d) Its entire subtree is deleted (e) The root of the tree

<details><summary>Solution</summary>

**Answer: (a)**
Explanation: The successor is larger than everything in the left subtree and smaller than everything else in the right subtree, so the ordering is preserved. It cannot have a left child, so removing it is easy.
**Concept:** BST deletion with two children uses the inorder successor or predecessor.
</details>

### Q15. The keys 30, 10, 20 are inserted, in that order, into an empty AVL tree. Which rebalancing happens?
(a) A single right rotation at 30 (b) A single left rotation at 30 (c) A left rotation at 10 followed by a right rotation at 30 (the LR case), making 20 the new root (d) A right rotation at 10 followed by a left rotation at 30 (e) No rotation, because the tree stays balanced

<details><summary>Solution</summary>

**Answer: (c)**
Explanation: 20 goes into the **right** subtree of 30's **left** child, which is the LR case. A single right rotation at 30 would leave the tree unbalanced. First rotate left at 10, which turns this into the LL case, then rotate right at 30. The result is 20 with children 10 and 30.
**Concept:** LR case → left rotation, then right rotation (a double rotation).
</details>

### Q16. Which statement about AVL trees is correct?
(a) Deleting from an AVL tree never needs more than one rotation (b) An AVL tree's height is O(log n), at most about 1.44 log₂ n, so search, insert and delete are O(log n) in the worst case, and one insertion needs at most one single or double rotation (c) A valid AVL tree may have a balance factor of ±2 (d) Searching an AVL tree takes O(n) in the worst case (e) Red-black trees are more strictly balanced than AVL trees

<details><summary>Solution</summary>

**Answer: (b)**
Explanation: A deletion can trigger rotations at every ancestor, up to O(log n) of them. AVL trees are *more* strictly balanced than red-black trees, so lookups are faster but updates need more rotations. This is why Java's `TreeMap` uses a red-black tree.
**Concept:** AVL: the balance factor is always in {−1, 0, 1} and the height is O(log n).
</details>

### Q17. The keys 10, 20, 15, 30, 40, 5, 25 are inserted **one at a time** into an initially empty binary **max-heap**. What is the final array, in level order?
(a) 40 30 25 10 20 5 15 (b) 40 30 15 10 20 5 25 (c) 40 20 30 10 15 5 25 (d) 40 30 25 20 10 5 15 (e) 40 25 30 10 20 5 15

<details><summary>Solution</summary>

**Answer: (a)**

| Insert | Sift-up swaps | Array afterwards |
|---|---|---|
| 10 | — | [10] |
| 20 | 20 with 10 | [20, 10] |
| 15 | — | [20, 10, 15] |
| 30 | with 10, then with 20 | [30, 20, 15, 10] |
| 40 | with 20, then with 30 | [40, 30, 15, 10, 20] |
| 5 | none (its parent is 15) | [40, 30, 15, 10, 20, 5] |
| 25 | with 15 | [40, 30, 25, 10, 20, 5, 15] |

Option (b) forgets the final sift-up of 25.
**Concept:** Heap insert: append at the end, then sift up while the parent is smaller.
</details>

### Q18. Which statement about binary heaps is correct?
(a) Building a heap from n elements always needs Θ(n log n) time (b) Searching for an arbitrary key takes O(log n) (c) The minimum of a max-heap can be found in O(1) (d) Heap sort is a stable sort (e) Bottom-up build-heap takes O(n), extract-max takes O(log n), and finding the minimum of a max-heap takes O(n) because it can be any leaf

<details><summary>Solution</summary>

**Answer: (e)**
Explanation: In bottom-up heapify, most nodes are near the bottom and sift down only a few levels, so the total work, Σ (number of nodes at height h) × h, is O(n). A heap is not ordered for searching, so finding an arbitrary key takes O(n). Heap sort moves equal keys past each other, so it is unstable.
**Concept:** build-heap O(n); insert/extract O(log n).
</details>

### Q19. A complete binary tree is stored level by level in a 0-indexed array. For the node at index 9, what are the parent's index and the children's indices?
(a) Parent 4; children 18 and 19 (b) Parent 5; children 19 and 20 (c) Parent 4; children 20 and 21 (d) Parent 4; children 19 and 20 (e) Parent 3; children 18 and 19

<details><summary>Solution</summary>

**Answer: (d)**
Explanation: With 0-based indexing, the parent is ⌊(i − 1)/2⌋ = ⌊8/2⌋ = 4, and the children are 2i + 1 = 19 and 2i + 2 = 20. Option (a) applies the 1-based formulas (2i and 2i + 1) to a 0-based array.
**Concept:** 0-based array: children at 2i + 1 and 2i + 2, parent at ⌊(i − 1)/2⌋.
</details>

### Q20. A hash table has 10 slots, uses h(k) = k mod 10 and resolves collisions by linear probing. The keys 42, 15, 52, 23, 35, 92, 18, 62 are inserted in that order. In which slot does 62 end up?
(a) 2 (b) 7 (c) 9 (d) 8 (e) 0

<details><summary>Solution</summary>

**Answer: (c)**

| Key | Home slot | Slot used |
|---|---|---|
| 42 | 2 | 2 |
| 15 | 5 | 5 |
| 52 | 2 | 3 |
| 23 | 3 | 4 |
| 35 | 5 | 6 |
| 92 | 2 | 7 (after probing 2–6) |
| 18 | 8 | 8 |
| 62 | 2 | **9** (after probing 2–8, 8 probes in all) |

These long probe runs are exactly the *primary clustering* that linear probing suffers from.
**Concept:** Linear probing: try h, h + 1, h + 2, … (mod m).
</details>

### Q21. Which statement about hashing is correct?
(a) Linear probing suffers from primary clustering; quadratic probing removes primary clustering but still has secondary clustering; double hashing reduces both; and with separate chaining the load factor may exceed 1 (b) Open addressing allows a load factor greater than 1 (c) Separate chaining guarantees O(1) search in the worst case (d) Quadratic probing causes worse primary clustering than linear probing (e) Java's `HashMap` resolves collisions by open addressing

<details><summary>Solution</summary>

**Answer: (a)**
Explanation: Open addressing stores every key inside the table, so α ≤ 1. With chaining, the worst case is O(n), when all keys collide in one bucket. Java 8's `HashMap` uses chaining and converts a bucket into a red-black tree once it holds 8 entries, which makes its worst case O(log n).
**Concept:** Clustering: linear (primary) > quadratic (secondary) > double hashing.
</details>

### Q22. Which statement about BFS and DFS is correct?
(a) DFS finds shortest paths in an unweighted graph (b) BFS uses a queue and finds shortest paths, counted in edges, in an unweighted graph; with adjacency lists both BFS and DFS run in O(V + E) (c) BFS takes O(V²) time with adjacency lists (d) BFS is implemented with a stack (e) DFS cannot detect cycles

<details><summary>Solution</summary>

**Answer: (b)**
Explanation: BFS discovers vertices in order of their distance from the source. With an adjacency *matrix*, both traversals take O(V²). In an undirected graph, DFS finds a cycle when it meets a non-parent visited vertex; in a directed graph, the sign is a back edge.
**Concept:** BFS gives unweighted shortest paths; both traversals are O(V + E).
</details>

### Q23. Which statement about topological sorting is correct?
(a) A graph always has exactly one topological order (b) Topological sorting applies to undirected graphs (c) It requires Dijkstra's algorithm (d) A cross edge found during DFS proves that the graph has a cycle (e) A topological order exists only for a DAG; it can be found with Kahn's in-degree algorithm or by reversing the DFS finishing order, and a back edge during DFS means a cycle

<details><summary>Solution</summary>

**Answer: (e)**
Explanation: A DAG can have many valid orders. Back edges, which point to an ancestor that is still on the recursion stack, prove a cycle. Cross edges do not. Typical uses are build systems, course prerequisites and Spring bean dependency ordering.
**Concept:** Topological order exists ⇔ the graph is a DAG; a back edge means a cycle.
</details>

### Q24. Which statement about shortest-path algorithms is correct?
(a) Dijkstra's algorithm can give wrong answers when some edge weights are negative, even with no negative cycle, while Bellman-Ford handles negative edges in O(VE) and can detect negative cycles (b) Dijkstra's algorithm works correctly with negative edges as long as there is no negative cycle (c) Bellman-Ford runs in O(E log V) (d) Floyd-Warshall cannot handle negative edge weights (e) Plain BFS gives shortest paths in weighted graphs

<details><summary>Solution</summary>

**Answer: (a)**
Explanation: Dijkstra finalizes a vertex as soon as it is popped. A negative edge discovered later could make that vertex's distance shorter, but it is never revisited. Bellman-Ford relaxes every edge V − 1 times; if a V-th pass still improves some distance, there is a negative cycle. Floyd-Warshall works with negative edges as long as there are no negative cycles.
**Concept:** Use Dijkstra for non-negative weights and Bellman-Ford for negative ones.
</details>

### Q25. Run Dijkstra's algorithm from S on this directed graph. What are the shortest distances to D and to E?
```
S→A 4   S→B 1   B→A 2   B→C 8   B→D 7
A→C 5   C→D 1   C→E 3   D→E 2
```
(a) D = 9, E = 11 (b) D = 8, E = 11 (c) D = 9, E = 10 (d) D = 8, E = 10 (e) D = 7, E = 9

<details><summary>Solution</summary>

**Answer: (d)**

| Vertex | Shortest distance | How it is reached |
|---|---|---|
| B | 1 | S→B |
| A | 3 | S→B→A |
| C | 8 | S→B→A→C (3 + 5), better than S→B→C (1 + 8 = 9) |
| D | **8** | S→B→D (1 + 7), better than via C (8 + 1 = 9) |
| E | **10** | via D (8 + 2), better than via C (8 + 3 = 11) |

Option (a) wrongly routes everything through C.
**Concept:** Always take the minimum over all the edges into a vertex.
</details>

### Q26. Which statement about minimum spanning trees is correct?
(a) The MST always includes the heaviest edge of the graph (b) Prim's algorithm fails when some edge weights are negative (c) Kruskal's algorithm sorts the edges and adds them using union-find in O(E log E), Prim's algorithm grows a single tree from a start vertex, and the MST is unique when all edge weights are distinct (d) The MST is the same as the shortest-path tree from any vertex (e) Kruskal's algorithm may create cycles, which are removed at the end

<details><summary>Solution</summary>

**Answer: (c)**
Explanation: Both algorithms rely on the cut property, which does not care about the sign of the weights, so negative weights are fine. The heaviest edge of a cycle is never needed. Kruskal *skips* any edge whose endpoints are already in the same union-find set, so a cycle never forms. The MST minimizes the total weight, which is not the same as minimizing the distance from one source.
**Concept:** Distinct weights ⇒ a unique MST; any MST has V − 1 edges.
</details>

### Q27. Which set contains only stable sorting algorithms, in their standard implementations?
(a) Merge sort, insertion sort, bubble sort (b) Quick sort, heap sort, merge sort (c) Selection sort, insertion sort, merge sort (d) Heap sort, bubble sort, insertion sort (e) Quick sort, selection sort, bubble sort

<details><summary>Solution</summary>

**Answer: (a)**
Explanation: A stable sort keeps equal keys in their original relative order. Selection sort's long-distance swap breaks this; for example, sorting 2a 2b 1 gives 1 2b 2a. Heap sort and quick sort are also unstable. Java's `Collections.sort` uses TimSort, which is stable.
**Concept:** Stable: merge, insertion, bubble, counting, TimSort. Unstable: quick, heap, selection.
</details>

### Q28. Which statement about sorting and searching complexities is correct?
(a) Merge sort takes O(n²) in the worst case (b) Quick sort with the first element as its pivot takes O(n²) on already-sorted input, although its average case is O(n log n) (c) Heap sort needs O(n) extra space (d) A comparison-based sort can run in O(n) in the worst case for arbitrary input (e) Binary search on a sorted singly linked list takes O(log n)

<details><summary>Solution</summary>

**Answer: (b)**
Explanation: On sorted input, each partition splits the array into sizes 0 and n − 1, so the total work is n + (n−1) + … = n². Merge sort is always n log n. Heap sort sorts in place. Any comparison sort needs Ω(n log n). Binary search needs O(1) random access, which a linked list does not have.
**Concept:** Quick sort's worst case comes from a bad pivot; the comparison-sort lower bound is n log n.
</details>

### Q29. What does `f(5)` return?
```java
static int f(int n) {
    if (n <= 1) return 1;
    return f(n - 1) + 2 * f(n - 2);
}
```
(a) 11 (b) 15 (c) 43 (d) 31 (e) 21

<details><summary>Solution</summary>

**Answer: (e)**

| n | f(n) | Working |
|---|---|---|
| 0 | 1 | base case |
| 1 | 1 | base case |
| 2 | 3 | 1 + 2·1 |
| 3 | 5 | 3 + 2·1 |
| 4 | 11 | 5 + 2·3 |
| 5 | **21** | 11 + 2·5 |

Building the table bottom-up like this is exactly what DP tabulation does. The naive recursion takes exponential time because it recomputes the same subproblems.
**Concept:** Trace a recursion bottom-up from the base cases.
</details>

### Q30. What is the length of the longest common subsequence (LCS) of X = "ACBDEA" and Y = "ABCDA"?
(a) 3 (b) 5 (c) 4 (d) 2 (e) 6

<details><summary>Solution</summary>

**Answer: (c)**
Explanation: "ABDA" (A, B, D, A) is a common subsequence; so is "ACDA". No length-5 subsequence exists, because Y has only 5 characters and "ABCDA" is not a subsequence of X: after "AB", X has no C left. So the DP table L[6][5] = **4**. The recurrence is L[i][j] = L[i−1][j−1] + 1 when the characters match, and max(L[i−1][j], L[i][j−1]) otherwise, which takes O(mn) time.
**Concept:** LCS DP: O(mn) using a 2-D table.
</details>

---

## Answer key

| Q | Ans | Q | Ans | Q | Ans |
|---|---|---|---|---|---|
| 1 | a | 11 | c | 21 | a |
| 2 | c | 12 | d | 22 | b |
| 3 | b | 13 | e | 23 | e |
| 4 | e | 14 | a | 24 | a |
| 5 | b | 15 | c | 25 | d |
| 6 | d | 16 | b | 26 | c |
| 7 | a | 17 | a | 27 | a |
| 8 | b | 18 | e | 28 | b |
| 9 | c | 19 | d | 29 | e |
| 10 | d | 20 | c | 30 | c |

Numerical / output questions (10): Q2, Q3, Q5, Q12, Q13, Q17, Q20, Q25, Q29, Q30.
