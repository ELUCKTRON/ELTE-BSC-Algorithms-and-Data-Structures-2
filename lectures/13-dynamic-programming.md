# 13 - Dynamic Programming: Transitive Closure and Floyd-Warshall

> Summary of lecture 13 of Algorithms and Data Structures 2. Not official material.

## The idea of dynamic programming
Like divide and conquer, dynamic programming (DP) solves small base cases directly and builds larger answers from answers to subproblems. The difference: divide and conquer (merge sort) assumes the subproblems are independent. When the same subproblems come up again and again, DP solves each one only once, stores the result, and reuses it.

> **Example (Fibonacci).** $F_0 = 0$, $F_1 = 1$, $F_n = F_{n-1} + F_{n-2}$. The plain recursion for $F_n$ computes $F_{n-k}$ about $F_{k+1}$ times, which adds up to exponential time.

Computing $F_2, F_3, \dots, F_n$ in this order while keeping only the last two values takes $\Theta(n)$ time and $\Theta(1)$ memory. This is the simplest DP; below, the stored partial results are whole matrices.

Both algorithms of this lecture work on the adjacency matrix of a graph with vertices $1..n$, run in $\Theta(n^3)$, and are classic DP examples.

## Transitive closure (Warshall)
Question: for every pair $(i, j)$, is there *any* path from $i$ to $j$? We care neither about the path nor its length.

> **Definition (transitive closure).** $T \subseteq V \times V$ with $(i,j) \in T$ iff some path leads from $i$ to $j$. As a Boolean matrix: $T[i,j] = 1$ iff such a path exists (every vertex reaches itself by the empty path).

DP trick: restrict which vertices may appear *inside* the path. Let $`T^{(k)}_{ij}`$ say "there is a path from $i$ to $j$ whose inner vertices are all from $1..k$". Then $T^{(0)}$ allows only direct edges and $T^{(n)} = T$.

> **Rule (Warshall recursion).** $`T^{(0)}_{ij} = A[i,j] \lor (i = j)`$ and $`T^{(k)}_{ij} = T^{(k-1)}_{ij} \lor \bigl(T^{(k-1)}_{ik} \land T^{(k-1)}_{kj}\bigr)`$.

Why: a path through inner vertices $\le k$ either avoids $k$, or goes $i \to k \to j$ with both halves using inner vertices $\le k-1$.

Row $k$ and column $k$ do not change in step $k$ (going through $k$ to reach $k$ adds nothing). So one matrix can be updated in place:

```
T := A with 1 on the diagonal
for k := 1 to n
  for i := 1 to n
    for j := 1 to n
      T[i,j] := T[i,j] or (T[i,k] and T[k,j])
```

> **Example (closure).** Vertices 1..4, edges $1 \to 2$, $2 \to 3$, $3 \to 4$. Step $k=1$ adds nothing (no edge enters 1). Step $k=2$ adds $1 \to 3$. Step $k=3$ adds $1 \to 4$ and $2 \to 4$. Step $k=4$ adds nothing. So vertex 1 reaches everything, 2 reaches $`\{2,3,4\}`$, 3 reaches $`\{3,4\}`$, 4 only itself.

> **Note (closure with BFS).** One BFS from vertex $i$ marks exactly the vertices reachable from $i$, giving row $i$ of $T$ in $\Theta(n+m)$. All rows: $\Theta(n(n+m))$, which is $\Theta(n^2)$ on sparse graphs (better than Warshall) but $\Theta(n^3)$ with larger constants on dense graphs (worse).

## All-pairs shortest paths (Floyd-Warshall)
Input: a weighted digraph with adjacency matrix $A$ over $`\mathbb{R} \cup \{\infty\}`$ ($A[i,i] = 0$, $\infty$ = no edge). An undirected graph is modelled with edges in both directions. Negative edges are allowed, negative cycles are not; the algorithm detects them.

Output: $D[i,j]$ = length of a shortest path from $i$ to $j$ ($\infty$ if none), and $\pi[i,j]$ = the predecessor of $j$ on such a path (0 if $i = j$ or no path). Row $i$ of $\pi$ describes a shortest-path tree rooted at $i$.

> **Definition (matrix sequence).** $`D^{(k)}_{ij}`$ = length of a shortest cycle-free path from $i$ to $j$ whose inner vertices are from $1..k$, $`\pi^{(k)}_{ij}`$ its predecessor of $j$. $D^{(0)} = A$, $`\pi^{(0)}_{ij} = i`$ if $(i,j)$ is an edge and $i \ne j$, else 0. The answer is $D^{(n)}, \pi^{(n)}$.

> **Rule (FW step).** If $`D^{(k-1)}_{ik} + D^{(k-1)}_{kj} < D^{(k-1)}_{ij}`$ then $`D^{(k)}_{ij} = D^{(k-1)}_{ik} + D^{(k-1)}_{kj}`$ and $`\pi^{(k)}_{ij} = \pi^{(k-1)}_{kj}`$; otherwise both entries stay.

Why the predecessor is $\pi_{kj}$: the new path ends with the part from $k$ to $j$, so the vertex before $j$ is the one on that part. As in Warshall, row and column $k$ do not change in step $k$, so a single pair of matrices is updated in place.

```
D := A;  pi[i,j] := i if i != j and A[i,j] < inf, else 0
for k := 1 to n
  for i := 1 to n
    for j := 1 to n
      if D[i,k] + D[k,j] < D[i,j]
        D[i,j] := D[i,k] + D[k,j];  pi[i,j] := pi[k,j]
        if i = j and D[i,i] < 0: return i   // i lies on a negative cycle
return 0
```

> **Rule (negative cycle).** A negative value on the diagonal of $D$ means a negative cycle through that vertex; the algorithm stops and reports it.

Running time: three nested loops, $\Theta(n^3)$ in the worst case (it can stop early only on a negative cycle).

> **Example (FW).** Edges $1 \to 2$ (4), $1 \to 3$ (11), $2 \to 3$ (2), $3 \to 1$ (3). Each step $k$ allows vertex $k$ as an inner vertex; the changes are listed below.

- $k=1$: $3 \to 2$ via 1 costs $3 + 4 = 7$ (was $\infty$), $\pi[3,2] := \pi[1,2] = 1$.
- $k=2$: $1 \to 3$ via 2 costs $4 + 2 = 6 < 11$, $\pi[1,3] := 2$.
- $k=3$: $2 \to 1$ via 3 costs $2 + 3 = 5$ (was $\infty$), $\pi[2,1] := 3$.
- Final $D$ rows: $(0, 4, 6)$, $(5, 0, 2)$, $(3, 7, 0)$. Path $2 \to 1$ read backwards from $\pi$: $\pi[2,1] = 3$, $\pi[2,3] = 2$, so it is $2, 3, 1$.

Link to the closure: when FW finds no negative cycle, $T[i,j]$ holds exactly when $D[i,j] < \infty$. Warshall is still faster in practice because its loop body is simpler.

## FW or n single-source runs?
Row $i$ of FW's result solves single-source shortest paths from $i$, and conversely running a single-source algorithm from every vertex solves all pairs. Which is faster depends on the graph ($m$ edges):

| Graph | Method | Time | vs FW $\Theta(n^3)$ |
|---|---|---|---|
| DAG | $n \times$ DAG shortest paths | $\Theta(n(n+m))$ | $\Theta(n^2)$ if sparse: much faster; dense: same order, slower constants |
| unweighted | $n \times$ BFS | $\Theta(n(n+m))$ | same as the DAG row |
| no negative edge | $n \times$ Dijkstra | $O(n(n+m)\log n)$ | sparse $O(n^2 \log n)$: faster; dense $O(n^3 \log n)$: slower |
| no negative cycle | $n \times$ queue-based Bellman-Ford | $O(n^2 m)$ | never a better bound unless extremely sparse |

## Common mistakes
- Putting the $k$ loop inside the $i, j$ loops: $k$ must be the *outer* loop, otherwise the subproblems are not ready.
- Setting $\pi[i,j] := k$ on an improvement; the correct value is $\pi[k,j]$.
- Forgetting the diagonal: $T^{(0)}$ needs $1$ and $D^{(0)}$ needs $0$ on it.
- Running FW on a graph with a negative cycle and trusting the result instead of checking the diagonal.
- Saying Warshall/FW need a fresh matrix per $k$: row and column $k$ stay fixed, so in-place updates are correct.

## In one minute
- DP = solve each repeated subproblem once and store it (Fibonacci in $\Theta(n)$ instead of exponential).
- Subproblems here: paths whose inner vertices are limited to $1..k$, for $k = 0, 1, \dots, n$.
- Warshall: $T_{ij} := T_{ij} \lor (T_{ik} \land T_{kj})$, $\Theta(n^3)$.
- Floyd-Warshall: $D_{ij} := \min(D_{ij}, D_{ik} + D_{kj})$, on improvement $\pi_{ij} := \pi_{kj}$, $\Theta(n^3)$.
- Negative diagonal entry = negative cycle, algorithm stops.
- One matrix suffices because row and column $k$ do not change in round $k$.
- On sparse graphs $n$ runs of BFS, DAG-SP or Dijkstra beat FW; on dense graphs FW is usually the better choice.
