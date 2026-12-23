# 05 - AVL Trees

> Summary of exercise sheet 05 of Algorithms and Data Structures 2. Not official material.

## Definition
> **Definition (balance).** For a node $p$ of a binary tree, $p.b = h(p.right) - h(p.left)$. The node is balanced if $`p.b \in \{-1, 0, +1\}`$. An AVL tree is a binary search tree in which every node is balanced.

> **Theorem (height).** A nonempty AVL tree with $n$ nodes has height $\lfloor\log_2 n\rfloor \le h \le 1.45 \log_2 n$, so $h \in \Theta(\log n)$.

So search, min and max are $\Theta(\log n)$ in the worst case without change; insertion and deletion need extra work to keep the balance, and still run in $O(\log n)$.

On paper each node gets a sign: `=` (balance 0, not written for leaves), `-` / `+` (left / right side one higher), `--` / `++` (difference two: AVL property broken). Text notation: `(left root right)`, e.g. `{[2] 4+ [(6) 8- ]}`.

## Rotations
A broken node $p$ is labelled by its own sign and the sign of its child on the heavy side. All rotations keep the search-tree order.

| Case | Shape | Fix | New balances |
|---|---|---|---|
| (++,+) | right child $q$ right-heavy | single left rotation at $p$ | $p$ and $q$ become 0 |
| $({-}{-},{-})$ | mirror | single right rotation | both 0 |
| (++,-) | $q$ left-heavy, $r = q.left$ | double: $r$ becomes the root, $p$ left, $q$ right | $r$ 0; $(p,q) = (-1,0)$, $(0,0)$ or $(0,+1)$ if $r$ was $+$, $=$, $-$ |
| $({-}{-},+)$ | mirror of (++,-) | double, mirrored | mirrored |
| (++,0) | $q$ balanced (deletion only) | single left rotation | $p$ $+1$, $q$ $-1$ |
| $({-}{-},0)$ | mirror | single right rotation | $p$ $-1$, $q$ $+1$ |

> **Rule (height after rotation).** The four rotations (++,+), (++,-), $({-}{-},{-})$, $({-}{-},+)$ make the subtree one level lower than it was while broken; (++,0) and $({-}{-},0)$ keep its height. A cheap test: the subtree shrank exactly when the new root's balance is 0.

## Insertion
1. Search for the key; if it is present, stop. Otherwise hang a new leaf in the empty spot (that subtree grew by 1).
2. Go up one level and adjust the balance: $+1$ if you come from the right, $-1$ from the left.
3. New balance 0: the shorter side caught up, height unchanged, stop.
4. New balance $\pm 1$: the subtree grew, repeat step 2 at the parent (stop at the root).
5. New balance $\pm 2$: rotate. After an insertion the rotated subtree is back to its old height, so stop.

At most one rotation per insertion.

> **Example (insert 40, 20, 60, 10, 30, 25).** After the first five keys: root `40-` with children `20=` (leaves 10, 30) and leaf 60. Insert 25 as left child of 30: 30 becomes `-`, 20 becomes `+`, 40 becomes `--` with left child `+`, so a $({-}{-},+)$ double rotation at 40.

The grandchild 30 becomes the root: `{[(10) 20 (25)] 30 [40+ (60)]}`. Since 30 was `-`, 20 gets 0 and 40 gets $+1$ (mirror of the table row).

## Deletion
1. Find the key; if absent, stop.
2. Leaf: remove it. One child: the child takes its place. Two children: remove the minimum of the right subtree (with `remMin`, rebalancing on the way) and put that node in place of the deleted one.
3. The subtree whose height dropped informs its parent: adjust the balance ($-1$ from the right, $+1$ from the left).
4. New balance $\pm 1$: height unchanged, stop. New balance 0: the subtree shrank, continue upwards. Balance $\pm 2$: rotate; if the rotation shrank the subtree, continue upwards, otherwise stop.

> **Warning.** Unlike insertion, a deletion may need a rotation on every level up to the root, and the (++,0) / $({-}{-},0)$ cases only occur here.

> **Example (deletion).** From the tree above delete 10 (20 becomes `+`, height same, stop), then 25 (20 is now a leaf; 30 goes from 0 to `+`, stop), then 20. Now 30 is `++` and its right child 40 is `+`: (++,+) rotation, result `{(30) 40 (60)}`, all balanced.

## Removing the minimum
1. From the root go left while possible; the last node is the minimum, returned through the output pointer.
2. Its parent takes over the minimum's right subtree as its new left subtree.
3. Increase the parent's balance by 1 and rotate if it reaches $+2$.
4. If the subtree did not get lower, stop; otherwise move one level up and repeat step 3.

Only (++,+), (++,-) and (++,0) can occur, since we always lose height on the left.

## Methods
- Balance bookkeeping: update signs bottom-up along the search path.
- Insertion: stop at balance 0 or after the first rotation.
- Deletion: continue upwards after a shrinking rotation or a new balance 0.
- Rotation choice: sign of the broken node plus sign of its heavy child.
- `remMin`: walk left, splice in the right subtree, rebalance upwards.
