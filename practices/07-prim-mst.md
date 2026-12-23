# 07 - Weighted Graphs and Prim's Algorithm

> Summary of exercise sheet 07 of Algorithms and Data Structures 2. Not official material.

## Weighted graphs
> **Definition.** A weighted graph has a weight function $w : E \to \mathbb{R}$; $w(u,v)$ is also called the length or cost of the edge. The weight of a path is the sum of its edge weights.

- **Matrix:** `A : R∞[n,n]` with $A[i,j] = w(v_i,v_j)$ for an edge, $A[i,i] = 0$, and $A[i,j] = \infty$ when there is no edge. A 0 off the diagonal means an edge of weight 0, not a missing edge. Undirected graphs give a symmetric matrix.
- **Lists:** each list node stores the neighbour `v`, the weight `w` and `next`. Textually: `1: 2,5; 3,1` means edges to 2 (weight 5) and 3 (weight 1).
- Space stays $\Theta(n^2)$ for the matrix and $\Theta(n+m)$ for the lists.

## Exercises 1-2: converting representations
**Exercise 1** - undirected weighted graph, sorted lists to matrix:

1. Fill the matrix with $\infty$ and put 0 on the diagonal: $\Theta(n^2)$.
2. For every list node $p$ of vertex $i$ set `A[i,p.v] := p.w`: $\Theta(m)$ in total.

Total $\Theta(n^2)$. Each undirected edge is written twice, once from each end, which keeps the matrix symmetric automatically.

**Exercise 2** - directed weighted matrix to lists sorted by `v`: for each row $i$ scan $j = n$ down to 1, and when $j \ne i$ and $A[i,j] < \infty$, insert the node `(j, A[i,j])` at the front of list $i$. Front insertion in decreasing order produces increasing lists with no searching. Total $\Theta(n^2)$.

## Minimum spanning trees
> **Definition (MST).** For a connected undirected weighted graph, a spanning tree is a tree containing all vertices; a minimum spanning tree has the smallest total weight among them. It has $n-1$ edges and need not be unique.

> **Definition (cuts).** A cut $(S, V \setminus S)$ splits the vertices in two. An edge *crosses* the cut if its ends are on different sides. A cut *respects* an edge set $A$ if no edge of $A$ crosses it. A *light edge* of a cut is a crossing edge of minimum weight.

> **Theorem (safe edge).** Let $A$ be contained in some MST and let a cut respect $A$. Then any light edge crossing that cut is *safe*: $A$ plus that edge is still contained in some MST.

General MST method: start with $`A = \{\}`$; while $|A| < n-1$, choose a cut respecting $A$, take a light edge crossing it and add it to $A$. Prim and Kruskal differ only in how they choose the cut.

## Prim's algorithm
Grow one tree from a start vertex $r$. The cut is "vertices already in the tree" versus the rest, and each step adds the cheapest edge leaving the tree.

> **Definition (labels).** $c(v)$: cheapest known cost of attaching $v$ to the tree ($\infty$ if none). $p(v)$: the tree vertex giving that cost, so the attaching edge is $(p(v), v)$.

1. Set $c(v) := \infty$, $p(v) :=$ none for all $v$; $c(r) := 0$.
2. Put all vertices except $r$ into a min-priority queue $Q$ keyed by $c$; let $u := r$.
3. While $Q$ is not empty: for each neighbour $v$ of $u$ that is still in $Q$ with $w(u,v) < c(v)$, set $c(v) := w(u,v)$, $p(v) := u$ and adjust $Q$. Then $u := Q.remMin()$.
4. The edges $(p(v), v)$, $v \ne r$, form the MST.

> **Rule (cost).** With a binary heap every `remMin` and every `adjust` is $O(\log n)$: $n$ removals plus at most $m$ adjustments give $O(m \log n)$ on a connected graph.

## Worked example
Undirected graph on $1..5$: 1-2 (2), 1-3 (3), 2-3 (1), 2-4 (4), 3-4 (5), 3-5 (6), 4-5 (2). Start at 1; ties go to the smaller index.

| Added $u$ | Label changes $c(v)/p(v)$ | Next pick |
|---|---|---|
| 1 | 2: 2/1, 3: 3/1 | 2 |
| 2 | 3: 1/2 (better than 3), 4: 4/2 | 3 |
| 3 | 5: 6/3; 4 keeps 4/2 since edge 3-4 costs 5 | 4 |
| 4 | 5: 2/4 (better than 6) | 5 |
| 5 | none | done |

> **Example (result).** MST edges 1-2, 2-3, 2-4, 4-5 with total weight $2+1+4+2 = 9$.

> **Mistake.** $c(v)$ is the weight of one edge into the tree, not a distance from $r$. Adding $c(u)$ to $w(u,v)$ turns Prim into Dijkstra and gives a wrong tree.

## Methods
- Weighted matrix: $\infty$ for no edge, 0 on the diagonal; lists carry `(v, w)` pairs.
- Lists to matrix / matrix to sorted lists: $\Theta(n^2)$, insert at the front while scanning indices downward.
- Safe edge theorem: a light edge of a cut respecting $A$ can be added.
- Prim: priority queue on attachment cost $c$, relax $c(v)$ to $w(u,v)$, $O(m \log n)$.
