# 05 - AVL Trees and General Trees

> Summary of lecture 05 of Algorithms and Data Structures 2. Not official material.

## Why balanced search trees
A dictionary stores items with unique keys and supports insert, search, delete, min/max and remMin/remMax. On a binary search tree (BST) every one of these walks down one path, so it costs $\Theta(h)$ where $h$ is the height. Unlucky insertion orders (for example sorted keys) give a chain with $h = n - 1$. AVL trees keep the height logarithmic by repairing the shape after every change.

> **Definition (balance).** For a node $p$: $p.b = h(p.right) - h(p.left)$. The node is *balanced* if $`p.b \in \{-1, 0, +1\}`$ and *perfectly balanced* if $p.b = 0$. A binary tree is balanced if every node is. An **AVL tree** is a balanced BST.

Leaves always have balance 0. A tree in which every node is perfectly balanced is exactly a complete tree.

> **Notation.** Balances are written next to the key: `=` for 0, `+` / `-` for $\pm 1$, `++` / `--` for $\pm 2$ (broken). Textual form `(left key right)` with mixed brackets for readability, e.g. `{ [1] 3+ [(5) 7= (9)] }`. A leaf's sign is usually omitted.

> **Theorem (height).** A nonempty balanced binary tree with $n$ nodes has $\lfloor \log_2 n \rfloor \le h \le 1.45 \log_2 n$, so $h \in \Theta(\log n)$.

Why: the lower bound holds for every binary tree. For the upper bound look at the sparsest balanced trees, the *Fibonacci trees*, where no internal node is perfectly balanced. Their sizes satisfy $f_0 = 1$, $f_1 = 2$, $f_h = 1 + f_{h-1} + f_{h-2}$, which gives $f_h = F_{h+3} - 1$: exponential in $h$, so $h$ is logarithmic in $n$.

Each node stores its key, its balance $b$ and two child pointers. Search, min and max do not change the tree, so they run in $\Theta(\log n)$ unchanged. Insert and delete use the BST versions plus a repair step on the way back up.

## Rotations
After a change we go back up along the search path, update balances, and at the lowest node that became `++` or `--` we rotate. A rotation is a local relinking of 2 or 3 nodes that keeps the inorder sequence, so the result is still a BST. The case name is the sign of the broken node and the sign of its child on the heavy side.

| Case | What happens | New balances | Height of subtree |
|---|---|---|---|
| (++,+) | right child $R$ becomes root, old root $T$ goes left | $T$ and $R$ both 0 | drops by 1 |
| $({-}{-},{-})$ | mirror: left child becomes root | both 0 | drops by 1 |
| (++,-) | grandchild $L$ = left child of right child becomes root, $T$ left, $R$ right | $L$ 0; $T,R$ depend on old $L$ | drops by 1 |
| $({-}{-},+)$ | mirror: grandchild = right child of left child becomes root | mirrored | drops by 1 |
| (++,=) | like (++,+), but right child was balanced | $T$ `+`, $R$ `-` | unchanged |
| $({-}{-},=)$ | mirror | $T$ `-`, $L$ `+` | unchanged |

> **Formula (double rotation balances).** Let $b$ be the old balance of the grandchild that moves to the top. In both double rotations it gets balance 0, the node that ends up on its left gets $-\lfloor (b+1)/2 \rfloor$ and the node that ends up on its right gets $\lfloor (1-b)/2 \rfloor$. So $b = +1$ gives (left, right) $= (-1, 0)$, $b = 0$ gives $(0,0)$, $b = -1$ gives $(0, +1)$.

The four subtrees hanging below the involved nodes are never changed, only reattached in the same left-to-right order.

## Insertion
The recursive procedure gets an extra output flag $d$ meaning "this subtree became one level higher".

1. Walk down as in a BST. Key already present: $d$ = false, stop. Empty spot: create a leaf, $d$ = true.
2. Returning from the left child with $d$ true: $b := b - 1$; from the right: $b := b + 1$.
3. New $b = 0$: the shorter side caught up, height unchanged, $d$ = false.
4. New $b = \pm 1$: this subtree is higher too, keep $d$ true.
5. Would become $\pm 2$: rotate with (++,+), (++,-), $({-}{-},{-})$ or $({-}{-},+)$, then $d$ = false.

> **Rule (insertion).** At most one rotation per insertion. The rotation brings the subtree back to its height before the insertion, so nothing above it changes. The (++,=) and $({-}{-},=)$ cases cannot happen here.

> **Example (insert with a double rotation).** Tree `{ [1] 3+ [(5) 7= (9)] }`, insert 6. It becomes the right child of 5, so 5 gets `+`, 7 gets `-`, and 3 would be `++` with heavy child `-`: case (++,-). Grandchild 5 (balance `+`) becomes the root.

Result: `{ [(1) 3- ()] 5= [(6) 7= (9)] }`. Since 5 had balance $+1$, node 3 gets $-1$ and node 7 gets 0, as the formula says.

## Removing the minimum
1. Go left until there is no left child. That node is the minimum; hand it out through an output pointer and replace it by its right subtree. $d$ = true (the subtree got lower).
2. On the way up, if $d$ is true the left side shrank: $b := b + 1$.
3. New $b = 0$: still lower, continue. New $b = +1$: height unchanged, stop.
4. Balance $+2$: rotate on the right child's sign: `+` gives (++,+), `-` gives (++,-), both lower the subtree, so continue; `=` gives (++,=), which keeps the height, so stop.

Only the `++` cases can appear, because height is only ever lost on the left. remMax is the mirror image with the `--` rotations.

> **Example (remMin with two rotations).** Tree `{ [(5) 10+ [() 12+ (14)]] 20+ [[(23) 25- ()] 30+ [(32) 35+ [() 40+ (45)]]] }`. Remove the minimum 5: node 10 becomes `++` with right child `+`, so (++,+) at 10 gives `[(10) 12= (14)]`, one level lower.

Now 20 has left height 1 and right height 3, so it is `++`, with right child 30 `+`: a second (++,+), this time at the root. Result: `{ [[(10) 12= (14)] 20= [(23) 25- ()]] 30= [(32) 35+ [() 40+ (45)]] }`. Unlike insertion, the repair can climb all the way to the root.

## Deletion
1. Search the key. If missing, $d$ = false.
2. Node with at most one child: replace it by that child (or by nothing), $d$ = true.
3. Node with two children: run remMin on its right subtree, put the removed minimum node in place of the deleted one, and let it take over the old balance. If the right subtree got lower, treat it as "right side shrank".
4. Going up, a shrink on the left means $b := b + 1$, on the right $b := b - 1$. Then: new $\pm 1$ stop; new 0 continue; $\pm 2$ rotate, and continue only if the rotation lowered the subtree.

> **Warning.** Deletion can need one rotation on every level ($O(\log n)$ rotations), and it is the only operation where (++,=) and $({-}{-},=)$ occur. Each step is constant work and there are at most $1.45 \log_2 n$ levels, so deletion is still $\Theta(\log n)$.

> **Example (delete with two children).** Tree `{ [(1) 3= (5)] 7= [(8) 9- ()] }`, delete 7. It has two children, so remMin on the right subtree removes 8; node 9 is left alone as a leaf and that subtree got one level lower.

Node 8 takes the place of 7 and inherits its balance 0. The right side shrank, so the balance becomes $-1$: the height did not change, so we stop without rotating. Result: `{ [(1) 3= (5)] 8- (9) }`.

## General trees
A general (ordered rooted) tree lets each node have any finite number of children, in a fixed order. Typical uses: directory structures, program block structure, expression trees.

> **Definition (linked binary representation).** Each node stores `firstChild` (null for a leaf) and `nextSibling` (null for the root and for the last child in a list). So the children of a node form a linked list.

Text form: the root first, then its subtrees: `{ 1 [2 (5)] (3) [4 (6) (7)] }`.

> **Rule (traversals).** Preorder of the general tree = preorder of its binary representation (firstChild as left, nextSibling as right). Postorder of the general tree = *inorder* of the binary representation.

A file search is a preorder walk; evaluating an expression tree is a postorder walk.

## Common mistakes
- Balance is right height minus left height, not the other way round.
- Rotating at the root instead of at the *lowest* broken node on the path.
- Continuing to rebalance after an insertion rotation: the height is already restored.
- Stopping too early in deletion: after a height-lowering rotation the parent must be updated too.
- Using a single rotation when the heavy child leans the other way: (++,-) and $({-}{-},+)$ need the double rotation.
- Expecting postorder of a general tree from postorder of its binary representation; it is the inorder.

## In one minute
- AVL tree: BST where every node has right-minus-left height difference in $`\{-1,0,1\}`$.
- Height is between $\lfloor \log_2 n \rfloor$ and $1.45 \log_2 n$ (Fibonacci trees are the extreme case), so all operations are $\Theta(\log n)$.
- Repair by rotations named (sign of broken node, sign of heavy child); they keep the inorder order.
- Insertion: update balances upward, stop at balance 0 or after the first (and only) rotation.
- remMin / deletion: a shrink propagates upward; rotate at $\pm 2$, continue unless the rotation was (++,=) or $({-}{-},=)$.
- Two-child deletion: replace the node by the minimum of its right subtree.
- General trees: firstChild / nextSibling links; preorder maps to preorder, postorder maps to inorder.
