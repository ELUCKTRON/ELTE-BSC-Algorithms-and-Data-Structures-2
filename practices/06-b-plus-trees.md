# 06 - B+ Trees

> Summary of exercise sheet 06 of Algorithms and Data Structures 2. Not official material.

## The structure
A B+ tree of degree $d \ge 4$ is a very wide, perfectly height-balanced search tree used for database indexes: one node is one disk block, so with a large $d$ (around 400 for 4 KB blocks) four levels address about a billion records, and keeping the top levels in memory leaves only a few disk reads per lookup.

> **Definition (nodes).** Every node has at most $d$ pointers and at most $d-1$ keys. Internal nodes have one more child than keys. Leaves hold the keys with pointers to the records, plus one extra pointer that links the leaves into a sorted list.

> **Property (fill rules).** Root: at least 2 children, unless it is the only node. Other internal nodes: at least $\lfloor d/2 \rfloor$ children. Leaves: at least $\lfloor d/2 \rfloor$ keys. All leaves on the same level; every key of the data set appears in a leaf, strictly increasing left to right.

> **Rule (separators).** In an internal node with keys $k_1..k_m$: child 1 holds keys $< k_1$, child $i$ holds $r$ with $k_{i-1} \le r < k_i$, the last child holds keys $\ge k_m$.

For $d = 4$: leaves have 2 or 3 keys, internal nodes 2 to 4 children. Textual notation: `(..)` leaf, `[..]` internal node, separators written between children, e.g. `[ (3 7) 10 (10 15) ] 30 [ (30 35) 40 (40 45) ]`.

## Search
From the root, in every internal node take the child whose interval contains the key (go right on equality), down to a leaf; then the key is either in that leaf or nowhere. Every search visits exactly one node per level.

## Insertion: three types
The examples use $d = 4$ and start from `[ (3 7) 10 (10 15 18) 20 (20 25) ] 30 [ (30 35) 40 (40 45) 50 (50 55 60) ]`.

1. **Type I - room in the leaf.** Insert 27: leaf `(20 25)` becomes `(20 25 27)`. Nothing else changes.
2. **Type II - leaf splits, parent has room.** Insert 17: `(10 15 18)` is full, so the four keys split into `(10 15)` and `(17 18)`. The smallest key of the right half, 17, is *copied* into the parent, which becomes `[10 17 20]`.
3. **Type III - the split propagates.** Insert 22: `(20 25 27)` splits into `(20 22)` and `(25 27)`, and 25 should enter `[10 17 20]`, which is full. The internal node splits into `[10 17]` and `[25]`; its middle key 20 is *moved* (not copied) up into the root, which becomes `[20 30]`.

```
                         [ 20 30 ]
 [ 10 17 ]              [ 25 ]              [ 40 50 ]
 (3 7) (10 15) (17 18)  (20 22) (25 27)    (30 35) (40 45) (50 55 60)
```

> **Warning.** Leaf split: copy the first key of the right leaf up. Internal split: the middle key goes up and is removed from both halves. If the root itself splits, a new root appears and the height grows by one.

## Deletion: three types
Start from `[ (3 7 9) 10 (10 15) 20 (20 25) ] 30 [ (30 35) 40 (40 45) 50 (50 55 60) ]`.

1. **Type I - leaf stays legal.** Delete 9: `(3 7 9)` becomes `(3 7)`. Separators above are not touched, even when the deleted key equals a separator; they still route correctly.
2. **Type II - borrow from a sibling.** Delete 45: `(40)` is too small. Its right sibling `(50 55 60)` has a spare key and lends 50, giving `(40 50)` and `(55 60)`. The separator between them is updated to the new minimum of the right leaf: `[40 50]` becomes `[40 55]`.
3. **Type III - merge.** Delete 15: `(10)` is too small and both neighbours `(3 7)` and `(20 25)` are at the minimum. Merge with the left one into `(3 7 10)` and delete the separator 10 from the parent: `[10 20]` becomes `[20]`, which is still legal.

A merge removes a key from the parent, so the parent can underflow as well; then the same two options apply one level up.

> **Example (internal node borrows).** Tree `[ (3 7) 10 (10 15) ] 30 [ (30 35) 40 (40 45) 50 (50 55) ]`, delete 15. The leaves merge into `(3 7 10)`, and the left internal node is left with one child and no key. Its sibling has 3 children, so it can help.

To borrow, gather the keys of both internal nodes together with the parent separator: `30 40 50`. The middle one, 40, goes up to the parent; 30 goes to the left node, 50 stays in the right one, and the child `(30 35)` moves over to the left. Result: `[ (3 7 10) 30 (30 35) ] 40 [ (40 45) 50 (50 55) ]`. If the children cannot be split evenly, the node that had more keys keeps more.

> **Example (merge up to the root).** Tree `[ (3 7) 10 (10 15) ] 30 [ (30 35) 40 (40 45) ]`, delete 15. Leaves merge into `(3 7 10)`; the left internal node is empty and its sibling has only 2 children.

So the internal nodes merge too, and the parent separator 30 comes down between them: `[ (3 7 10) 30 (30 35) 40 (40 45) ]`. The old root now has no key and a single child, so it is removed and the merged node becomes the new root: the tree is one level lower.

## Methods
- Search: follow separator intervals (equal goes right) down to one leaf.
- Insert I/II/III: place in leaf; on overflow split leaf and copy up; on internal overflow split and move the middle key up.
- Delete I/II/III: remove from leaf; on underflow borrow from a sibling and fix the separator; otherwise merge and delete the separator from the parent, repeating upward.
- Internal borrow: pool sibling keys with the parent separator, send the middle up, split the rest.
