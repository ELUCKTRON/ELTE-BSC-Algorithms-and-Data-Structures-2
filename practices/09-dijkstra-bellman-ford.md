# 09 - Single-Source Shortest Paths: Dijkstra, DAGs, Bellman-Ford

> Summary of exercise sheet 09 of Algorithms and Data Structures 2. Not official material.

## The problem
Given a weighted graph and a source $s$, find a minimum-weight path from $s$ to every vertex reachable from $s$. Without weights BFS already does this.

> **Definition (negative loop).** A directed loop whose edge weights add up to a negative number. Going around it again and again makes paths arbitrarily short.

> **Theorem (solvability).** The problem has a solution iff no negative loop is reachable from $s$. Undirected graphs are treated as two opposite directed edges, so there a single reachable negative edge already forms a negative loop.

Output: $d(v)$ is the shortest distance and $\pi(v)$ the vertex before $v$ on a shortest path; unreachable vertices keep $d(v) = \infty$ and $\pi(v) =$ none; $d(s) = 0$.

> **Rule (relaxation of $`(u,v)`$).** If $d(u) + w(u,v) < d(v)$, then going through $u$ is better: set $d(v) := d(u) + w(u,v)$ and $\pi(v) := u$.

All three algorithms start from $d(s) = 0$, everything else $\infty$, and differ only in the order in which they relax edges.

## Dijkstra (no negative edges)
1. Initialise $d$ and $\pi$; put all vertices except $s$ in a min-priority queue keyed by $d$; $u := s$.
2. While $d(u) < \infty$ and the queue is not empty: relax every edge $(u,v)$ (adjusting $v$ in the queue), then $u := Q.remMin()$.
3. A vertex taken out of the queue is final: its $d$ never changes again.

> **Rule (cost).** With a binary heap $O((n+m)\log n)$. The structure is the same as Prim, but the key is $d(u) + w(u,v)$ (whole path) instead of $w(u,v)$ (one edge).

> **Example (Dijkstra).** Digraph: s-a 4, s-b 1, b-a 2, b-c 5, b-d 8, a-c 1, c-d 3 (all directed away from s). Order of removal and the final labels are in the table.

| Removed | a | b | c | d |
|---|---|---|---|---|
| s | 4/s | 1/s | $\infty$ | $\infty$ |
| b | 3/b | | 6/b | 9/b |
| a | | | 4/a | |
| c | | | | 7/c |
| d | | | | |

Result: $d(a) = 3$, $d(b) = 1$, $d(c) = 4$, $d(d) = 7$; e.g. the path to d is s, b, a, c, d.

> **Mistake.** Dijkstra with a negative edge can finalise a vertex too early and give wrong distances, even without negative loops.

## Shortest paths in a DAG
A DAG has no loops at all, so negative edges are allowed.

1. Topologically sort the vertices with DFS (a back edge means it is not a DAG: stop).
2. Visit the vertices in that order and relax all outgoing edges of each one.

Every vertex is handled after all its predecessors, so one pass suffices: $\Theta(n+m)$.

> **Example (DAG).** Edges s-a 2, s-b 6, a-b $-3$, a-c 4, b-c 1; order s, a, b, c. From s: a = 2, b = 6. From a: b = $-1$, c = 6. From b: c = 0. Final: 2, $-1$, 0.

## Queue-based Bellman-Ford (QBF)
Works on any graph with no reachable negative loop, so negative edges are fine. It is like BFS with a FIFO queue, but a vertex may enter the queue many times (never twice at the same moment; a flag `inQ` tracks this).

> **Definition ($`e(v)`$).** The number of edges on the path that currently gives $d(v)$; it is set to $e(u) + 1$ whenever $(u,v)$ improves $d(v)$.

1. Initialise; $d(s) = 0$, $e(s) = 0$; put $s$ in the queue.
2. Take $u$ from the queue and relax every edge $(u,v)$.
3. When $d(v)$ improves, also set $\pi(v)$ and $e(v)$, and enqueue $v$ if it is not already waiting.
4. Stop when the queue is empty. Cost $O(n \cdot m)$.

> **Example (QBF).** Edges s-a 4, s-b 2, b-a $-1$, a-c 2, b-c 4. Queue after each step: `a b`, `b c`, `c a`, `a`, `c`, empty. Vertex a improves from 4 to 1 via b, so it is queued again and later improves c from 6 to 3.

Final: $d(a) = 1$, $d(b) = 2$, $d(c) = 3$, with $e(c) = 3$ for the path s, b, a, c.

## Detecting a negative loop
A simple path has at most $n-1$ edges. If some $e(v)$ grows to $n$ or more, the path to $v$ repeats a vertex, and since every relaxation made it shorter, the repeated part is a negative loop.

To print the loop: follow $\pi$ from $v$ back $n$ times to be sure to stand inside the loop, then keep following $\pi$ until you return to the same vertex.

> **Example (negative loop).** Edges s-a 1, a-b 2, b-c $-1$, c-a $-2$ ($n = 4$). The loop a, b, c, a weighs $-1$. QBF keeps lowering a, b, c until $e(a) = 4$; following $\pi$ from a gives c, b, a: the loop.

## Methods
- Relaxation as the common step of all three algorithms.
- Dijkstra: min-priority queue on $d$, no negative edges, $O((n+m)\log n)$.
- DAG: DFS topological order, then one relaxation pass, $\Theta(n+m)$, negative edges allowed.
- QBF: FIFO queue with re-entry, $O(nm)$, edge counter $e$ to catch negative loops.
- Negative loop extraction: walk $\pi$ back $n$ steps, then around the loop.
