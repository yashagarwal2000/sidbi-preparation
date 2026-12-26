# Binary trees, BSTs and AVL rotations

[Study order](README.md) | [Retry Q12–Q16](dsa.md)

In a linked list you follow one next link. Imagine reaching a fork instead: a card can now point to a left card and a right card. That's a **binary tree**. Either link can be empty.

```text
        20       root (starting node)
       /  \
     10    30    children of 20
          /
         25      child of 30
```

20 is the **parent** of 10 and 30. Nodes 10 and 25 have no children, so they are **leaves**. A **subtree** is a node and everything below it: the right subtree of 20 contains 30 and 25.

## 1. How to read a tree (traversal)

Imagine standing at 20 with a pencil. You visit the left branch before the right. The only question is **when to write down the current node**. Repeat that rule inside every branch.

| Order | When to write the node | Result above |
|---|---|---|
| Preorder | Before both branches | 20, 10, 30, 25 |
| Inorder | Between left and right | 10, 20, 25, 30 |
| Postorder | After both branches | 10, 25, 30, 20 |

Why is 25 before 30 in postorder? You cannot write 30 until you finish its children. Its only child is 25.

### Rebuild a tree from two lists (Q12)

With distinct labels, **preorder picks the root; inorder tells you which side each label belongs to**.

```text
Preorder: M   G C A K H   P N T S
Inorder:  A C G H K | M | N P S T
```

1. M comes first in preorder. Split inorder at M. Five letters go left, four right.
2. The next five preorder letters start with G. Split the left inorder group at G: `A C | G | H K`. C comes before A in preorder, so C is their parent. Similarly K is above H.
3. The right preorder group starts with P. Split `N | P | S T`. T comes before S in preorder, so T is above S.

```text
          M
        /   \
       G     P
      / \   / \
     C   K N   T
    /   /     /
   A   H     S
```

Postorder: finish G's side `A C H K G`, then P's side `N S T P`, then `M`. Check that the root is last.

## 2. A binary search tree adds a rule (Q13)

For distinct keys, **everything** in a node's left subtree is smaller, and everything on its right is larger. A plain binary tree need not obey this rule.

Insert `45, 20, 65, 10, 30, 55, 80, 25, 35, 70`. Start each key at the root and stop at the first empty link.

```text
             45
           /    \
         20      65
        /  \    /  \
       10  30  55  80
          /  \     /
         25  35   70
```

Trace 25: smaller than 45 (left), bigger than 20 (right), smaller than 30 (left). Trace 70: right of 45, right of 65, left of 80.

Postorder on paper:

```text
Under 30: 25 35 30
Under 20: 10 | 25 35 30 | 20
Under 65: 55 | 70 80 | 65
Whole:    10 25 35 30 20 | 55 70 80 65 | 45
```

**Trap:** the sorted answer is inorder, not postorder.

## 3. Deletion (Q14)

Using the original tree each time:

- **No children:** erase 10.
- **One child:** remove 80 by connecting 65 directly to 70.
- **Two children:** to remove 20, find its next larger key. Go right to 30, then as far left as possible to 25. Copy 25 into 20's place and remove the original 25.

```text
     20              25
    /  \            /  \
   10  30    →     10  30
      /  \               \
     25  35              35
```

Why not copy 30 directly? It would leave 25 on the right of 30, violating the rule. The safe choices are the **smallest on the right** (successor) or **largest on the left** (predecessor).

## 4. Why AVL trees rotate (Q15–Q16)

Insert `10, 20, 30, 40` into an ordinary BST. Every move goes right. Searching for 40 now visits all four nodes, like a list. An AVL tree is a BST that keeps the two sides close in height.

Count height here in levels: empty = 0, leaf = 1. At **each** node, calculate `left height - right height`. An AVL tree allows only `-1, 0, +1`. A rotation changes parent-child links while preserving the sorted inorder sequence.

Insert `30, 10, 20`. The 20 goes **left** from 30, then **right** from 10. At 30 the heights are 2 and 0, so the difference is 2. This is the **LR** case.

```text
 Start       Rotate left at 10     Rotate right at 30
    30              30                    20
   /               /                     /  \
  10              20                    10  30
    \            /
    20          10
```

First straighten the bend, then bring the middle value up. All three drawings read `10, 20, 30` in inorder.

| Path from first unbalanced ancestor after insertion | Fix |
|---|---|
| LL | Rotate right |
| RR | Rotate left |
| LR | Left at child, then right at ancestor |
| RL | Right at child, then left at ancestor |

AVL height stays O(log n), so search, insertion and deletion are O(log n) worst case. Insertion needs at most one single or double repair. Deletion can require repairs at several ancestors.

## Try without looking

1. Insert `8, 3, 12, 10` into a BST. Write its postorder.
2. For that tree, what is the successor of 8?
3. Insert `10, 30, 20` into an empty AVL tree. Name the case and new root.

<details><summary>Check your reasoning</summary>

1. `3, 10, 12, 8`. Finish 12's child before writing 12.
2. 10, the leftmost node in the right subtree.
3. Right then left gives RL. Rotate right at 30, then left at 10. Root: 20.

</details>

**Retry [Q12–Q16](dsa.md).** Draw before reading the options. Next: [binary heaps](Binary-Heaps.md).
