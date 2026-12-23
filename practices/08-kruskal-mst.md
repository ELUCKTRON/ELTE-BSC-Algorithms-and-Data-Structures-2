# 08 - Kruskal's Algorithm and Disjoint Sets

> Summary of exercise sheet 08 of Algorithms and Data Structures 2. Not official material.

## Kruskal's idea
Look at the edges from lightest to heaviest. Keep an edge if it joins two different trees of the forest built so far, discard it if both ends are already in the same tree (it would close a cycle).

At the start every vertex is its own one-vertex tree; every accepted edge merges two trees, so after $n-1$ accepted edges (in a connected graph) one spanning tree remains.

> **Rule (why it is correct).** Let $(u,v)$ join two different trees and let $X$ be the vertex set of $u$'s tree. The cut $(X, V \setminus X)$ respects the chosen edges, and every edge crossing it is still unchecked, hence at least as heavy as $(u,v)$. So $(u,v)$ is a light edge of that cut and the safe edge theorem applies.

## The algorithm
1. `makeSet(v)` for every vertex; $`A := \{\}`$; $k := n$ (number of trees).
2. Put all edges into a min-priority queue by weight (or sort them).
3. While $k > 1$ and the queue is not empty: take the lightest $(u,v)$; $x := findSet(u)$, $y := findSet(v)$.
4. If $x \ne y$: add $(u,v)$ to $A$, `union(x,y)`, $k := k - 1$. Otherwise skip the edge.
5. Return $k$: 1 means $A$ is an MST; more means the graph was disconnected and $A$ is a minimum spanning forest with $k$ trees.

> **Rule (cost).** Sorting the edges is $O(m \log m) = O(m \log n)$; the disjoint-set operations are almost constant each, so sorting dominates.

## Disjoint-set data structure
> **Definition.** A collection of pairwise disjoint sets, each with a chosen member as representative. `makeSet(x)` creates $`\{x\}`$; `findSet(x)` returns the representative of $x$'s set; `union(x,y)` joins the sets of $x$ and $y$.

Implementation with a forest: every element stores a parent pointer $\pi(x)$, a root points to itself and is the representative, and each root also stores the size $s$ of its set.

- `makeSet(x)`: $\pi(x) := x$, $s(x) := 1$.
- `findSet(x)`: walk up to the root; on the way back set every visited $\pi$ directly to the root (*path compression*), so later searches are shorter.
- `union(x,y)` on two roots: hang the root of the smaller set under the root of the larger one and add the sizes (*union by size*), which keeps the trees shallow.

> **Example (disjoint sets).** Sets $`\{a\}, \{b\}, \{c\}`$: `union(a,b)` gives root $a$ with size 2; `union(c,a)` hangs $c$ under $a$ because $`\{c\}`$ is smaller. Now `findSet(c)` = $a$.

## Exercise: run Prim and Kruskal by hand
A typical exam task gives a weighted graph as a matrix (0 = no edge) and asks for Prim from one start vertex and then for Kruskal, breaking ties by the smaller vertex. Worked on this graph:

Graph on $a..f$: a-c (1), e-f (1), b-d (2), b-c (3), d-f (3), a-b (4), c-d (5), c-e (6), d-e (7).

| Edge (weight) | Sets before | Decision |
|---|---|---|
| a-c (1) | all separate | take |
| e-f (1) | {a,c} | take |
| b-d (2) | {a,c} {e,f} | take |
| b-c (3) | {a,c} {b,d} {e,f} | take, sets merge to {a,b,c,d} |
| d-f (3) | {a,b,c,d} {e,f} | take, $k = 1$: stop |

> **Example (result).** MST a-c, e-f, b-d, b-c, d-f with weight $1+1+2+3+3 = 10$. Edges a-b, c-d, c-e, d-e are never needed, since the loop stops as soon as one tree is left.

Running Prim on the same graph must give the same total weight (10); the edge set can differ only when there are ties.

> **Pitfall.** For ties, fix the order before starting (here: smaller weight, then smaller first vertex) and state it, otherwise two correct runs give different trees.

## Methods
- Kruskal: edges in increasing weight; accept iff the ends lie in different sets; stop when one set remains.
- Disjoint sets: parent forest with union by size and path compression.
- Hand simulation: table of edge, current sets, take/skip.
- Check: Prim and Kruskal give the same MST weight.
