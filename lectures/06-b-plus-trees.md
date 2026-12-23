# 06 - B+ Trees

> Summary of lecture 06 of Algorithms and Data Structures 2. Not official material.

## Why B+ trees
Databases keep their data on disk, and a disk is read and written one block at a time (for example 4 KB). A binary search tree node holds a single key, so most of every block read would be wasted. A B+ tree packs many keys into one node so that one node fills one block, and the tree becomes very flat: a few block reads reach any key among millions.

> **Definition (degree $d$).** Each node has at most $d$ child pointers and at most $d-1$ keys. In practice $d$ is chosen as large as a disk block allows.

> **Example (choosing $d$).** Block of 4096 bytes, 4-byte keys, 6-byte pointers: we need $4(d-1) + 6d \le 4096$, so $10d \le 4100$ and $d = 410$.

With $d = 410$ a tree of height 3 or 4 already covers around a billion keys, and the top levels can stay in memory.

## Structure and invariants
Internal nodes only guide the search; the actual keys (with pointers to their records) live in the leaves. Leaves are often chained left to right, so a sorted scan just walks along the leaf level.

> **Property (invariants).** (1) Every internal node has one more child than keys. (2) All leaves are at the same depth. (3) The root has at least 2 children, unless it is the only node. (4) Every other internal node has at least $\lfloor d/2 \rfloor$ children. (5) Every leaf has at least $\lfloor d/2 \rfloor$ keys. (6) Every key appears in a leaf, leaves sorted left to right.

> **Rule (search order).** For an internal node with keys $k_1 < \dots < k_m$: keys in child 1 are $< k_1$, keys in child $i$ satisfy $k_{i-1} \le r < k_i$, keys in the last child are $\ge k_m$.

Note the $\le$ on the left: a separator key equals the smallest key of the subtree on its right (at the time it was created). With $d = 4$: leaves hold 2 or 3 keys and internal nodes have 2 to 4 children.

## Search
Start at the root. In each internal node pick the child whose key range contains the searched key, until you reach a leaf. Then look for the key in that leaf. The cost is one node visit per level, so $O(\log_{d} n)$ block reads.

## Insertion
Search the leaf where the new key belongs.

1. If the leaf has a free slot, put the key there (keep it sorted). Done.
2. If the leaf is full, split its $d$ keys into two halves. *Copy* the smallest key of the right half up into the parent as a new separator.
3. If the parent is now overfull, split it too, but here the middle key is *moved* up (it does not stay in either half).
4. Repeat upward. If the root splits, a new root with one key is created and the tree grows by one level.

> **Warning.** Leaf split: the separator is a copy, the key stays in the leaf. Internal split: the middle key leaves the node and goes up. Mixing these two is the classic mistake.

Bracket notation used below: `(..)` is a leaf, `[..]` an internal node, keys between them are separators.

> **Example (insertion, d = 4).** Start from root `[10 20]` with leaves `(2 5 7) (10 14) (20 25 30)`. Steps are listed below.

- Insert 8: leaf `(2 5 7)` is full, so it splits into `(2 5)` and `(7 8)`; 7 is copied up and the root becomes `[7 10 20]`.
- Insert 35: leaf `(20 25 30)` splits into `(20 25)` and `(30 35)`; copying 30 up gives the root 4 keys `7 10 20 30`, one too many.
- So the root splits: left `[7 10]`, right `[30]`, and the middle key 20 moves up into a new root.

```
                [ 20 ]
       [ 7 10 ]          [ 30 ]
 (2 5) (7 8) (10 14)  (20 25) (30 35)
```

## Deletion
Search the leaf holding the key and remove it.

1. If the leaf still has at least $\lfloor d/2 \rfloor$ keys, stop. (The separator above may keep the old value; it still routes correctly.)
2. Underflow, and an adjacent sibling has more than the minimum: *borrow*. Move one key over and update the separator in the parent to the new boundary.
3. Underflow, and the sibling is at the minimum: *merge* the two nodes and delete their separator from the parent. For internal nodes, the parent separator comes down into the merged node.
4. The parent may now underflow: repeat steps 2-3 one level higher. If the root loses its last key, its single child becomes the new root and the tree gets one level shorter.

> **Example (deletion, d = 4).** Use the tree above after also inserting 40, so the last leaf is `(30 35 40)`. The three deletions below each show one case.

- Delete 25: leaf `(20)` underflows; its right sibling has 3 keys, so it lends 30. Leaves become `(20 30)` and `(35 40)`, the separator in `[30]` becomes `[35]`.
- Delete 14: leaf `(10)` underflows; its left sibling `(7 8)` is at the minimum, so they merge into `(7 8 10)` and separator 10 is removed: left internal node becomes `[7]`.
- Delete 40: leaf `(35)` underflows, merges with `(20 30)` into `(20 30 35)`, and the right internal node is left with no key and one child. Its sibling `[7]` cannot lend, so the two internal nodes merge, pulling root key 20 down. The root is now empty and disappears.

```
          [ 7 20 ]
 (2 5) (7 8 10) (20 30 35)
```

## Common mistakes
- Letting leaves end up at different depths: a B+ tree only grows or shrinks at the root.
- Forgetting that every key must still be in a leaf: internal keys are only copies used as signposts.
- Merging when a sibling could lend a key (borrowing is preferred because it stops the repair at once).
- Moving a key straight between internal siblings: when an internal node borrows, the parent separator comes down to it and a key of the sibling goes up to replace it.

## In one minute
- B+ trees fit one node into one disk block, so $d$ is large and the tree is very shallow.
- At most $d$ children and $d-1$ keys per node; at least $\lfloor d/2 \rfloor$ children (internal) or keys (leaf), root excepted.
- All data keys sit in the leaves at equal depth; internal keys only route the search.
- Child $i$ holds keys $r$ with $k_{i-1} \le r < k_i$.
- Insert: put into leaf; on overflow split, copy the leaf separator up, move the internal middle key up.
- Delete: remove from leaf; on underflow borrow from a sibling if possible, else merge and fix the parent.
- Height changes only at the root: a root split adds a level, an emptied root removes one.
