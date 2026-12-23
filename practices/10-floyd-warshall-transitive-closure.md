# 10 - All-Pairs Shortest Paths, Transitive Closure, Floyd-Warshall

> Summary of exercise sheet 10 of Algorithms and Data Structures 2. Not official material.

## All-pairs shortest paths
Goal: for every ordered pair $(i,j)$ the shortest distance and a shortest path.

> **Definition (output).** $D[i,j]$: length of a shortest $i \rightsquigarrow j$ path ($\infty$ if none). $\Pi[i,j]$: the vertex before $j$ on such a path ($0$ if $i = j$ or no path).

Row $i$ of $\Pi$ is the parent array of a shortest-path tree rooted at $i$. A simple solution is to run a single-source algorithm from every vertex: with no negative edges, $n$ Dijkstra runs give $O(n(n+m)\log n)$.

## Transitive closure
Only the question "is there a path from $i$ to $j$?" matters, not its length.

> **Definition.** The transitive closure of $G$ is the relation $T$ with $(u,v) \in T$ iff there is a path from $u$ to $v$. As a bit matrix: $T[i,j] = 1$ iff $i \rightsquigarrow j$.

**Method 1 - BFS from every vertex.** A BFS from $i$ that only tracks colours marks exactly the reachable vertices: row $i$ of $T$ is "colour is not white". Cost $\Theta(n(n+m))$: $\Theta(n^2)$ for sparse and $\Theta(n^3)$ for dense graphs.

**Method 2 - Warshall.** Let $i \overset{k}{\rightsquigarrow} j$ mean a path whose *inner* vertices all have index $\le k$ (the ends may be larger).

> **Formula (Warshall).** $`T^{(0)}_{ij} = A_{ij} \lor (i = j)`$ and $`T^{(k)}_{ij} = T^{(k-1)}_{ij} \lor \left(T^{(k-1)}_{ik} \land T^{(k-1)}_{kj}\right)`$; then $T = T^{(n)}$.

Why: a path using inner vertices up to $k$ either avoids $k$, or passes through $k$ once and splits into $i \overset{k-1}{\rightsquigarrow} k$ and $k \overset{k-1}{\rightsquigarrow} j$. Row $k$ and column $k$ do not change in step $k$, so one matrix updated in place is enough. Three nested loops ($k$ outermost): $\Theta(n^3)$.

> **Example (Warshall).** Edges 1-2, 2-3, 3-1, 4-3 (directed). $k=1$ adds $3 \to 2$ (via 1); $k=2$ adds $1 \to 3$; $k=3$ adds $2 \to 1$, $4 \to 1$, $4 \to 2$; $k=4$ adds nothing.

| T | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| 1 | 1 | 1 | 1 | 0 |
| 2 | 1 | 1 | 1 | 0 |
| 3 | 1 | 1 | 1 | 0 |
| 4 | 1 | 1 | 1 | 1 |

## Floyd-Warshall
The same idea with lengths: replace "or/and" by "min/+". It allows negative edges and computes the pairs $(D^{(0)}, \Pi^{(0)}), \dots, (D^{(n)}, \Pi^{(n)})$.

> **Formula (Floyd-Warshall).** $D^{(0)} = A$ (weighted matrix); $`\Pi^{(0)}_{ij} = i`$ if $(i,j)$ is an edge, else 0. In step $k$: if $D_{ik} + D_{kj} < D_{ij}$ then $D_{ij} := D_{ik} + D_{kj}$ and $\Pi_{ij} := \Pi_{kj}$.

$`D^{(k)}_{ij}`$ is the shortest $i \overset{k}{\rightsquigarrow} j$ length. Again row and column $k$ are unchanged in step $k$, so it runs in place in one $D$ and one $\Pi$, in $\Theta(n^3)$ time.

> **Property (negative loops).** A negative entry on the diagonal appears iff the graph has a negative loop; if $D_{ii} < 0$, vertex $i$ lies on one.

> **Warning.** $\Pi_{ij}$ is updated to $\Pi_{kj}$ (the predecessor of $j$ on the $k \rightsquigarrow j$ part), not to $k$.

## Worked example
Directed graph on $1..4$: 1-2 (3), 1-4 (7), 2-1 (8), 2-3 (2), 3-1 (5), 3-4 (1), 4-1 (2).

| $D^{(0)}$ | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| 1 | 0 | 3 | $\infty$ | 7 |
| 2 | 8 | 0 | 2 | $\infty$ |
| 3 | 5 | $\infty$ | 0 | 1 |
| 4 | 2 | $\infty$ | $\infty$ | 0 |

Step $k = 1$ tries every detour through vertex 1: $D_{32} = 5 + 3 = 8$, $D_{42} = 2 + 3 = 5$, $D_{24} = 8 + 7 = 15$, each with $\Pi = \Pi_{1j}$. Later steps keep improving; the final matrices are:

| $D^{(4)}$ | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| 1 | 0 | 3 | 5 | 6 |
| 2 | 5 | 0 | 2 | 3 |
| 3 | 3 | 6 | 0 | 1 |
| 4 | 2 | 5 | 7 | 0 |

| $\Pi^{(4)}$ | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| 1 | 0 | 1 | 2 | 3 |
| 2 | 4 | 0 | 2 | 3 |
| 3 | 4 | 1 | 0 | 3 |
| 4 | 4 | 1 | 2 | 0 |

> **Example (reading a path).** Path $2 \rightsquigarrow 1$: $\Pi_{21} = 4$, $\Pi_{24} = 3$, $\Pi_{23} = 2$, so the path is 2, 3, 4, 1 with length $2 + 1 + 2 = 5 = D_{21}$.

## Methods
- All pairs via repeated single-source runs (Dijkstra from each vertex).
- Transitive closure by BFS from each vertex, $\Theta(n(n+m))$.
- Warshall: $T_{ij} \lor (T_{ik} \land T_{kj})$ for $k = 1..n$, in place, $\Theta(n^3)$.
- Floyd-Warshall: $\min(D_{ij}, D_{ik} + D_{kj})$ with $\Pi_{ij} := \Pi_{kj}$, in place, $\Theta(n^3)$; negative diagonal reveals negative loops.
- Path recovery: read $\Pi$ backwards from $j$ to $i$.
