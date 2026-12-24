# 03 - Breadth-First Search

> Summary of exercise sheet 03 of Algorithms and Data Structures 2. Not official material.

## Abstract graph notation
Algorithms are written for an abstract graph $G$ without fixing the representation: $G.V$ is the vertex set, $G.E$ the edge set and $G.A(u)$ the neighbours (or children) of $u$. Building and converting the representations (matrix to lists, lists to matrix, complement) is the topic of class 01.

> **Notation.** $u \rightsquigarrow v$ means some path leads from $u$ to $v$ ($v$ is *reachable* from $u$). The *distance* of $v$ from $u$ is the length of a shortest such path.

## What BFS computes
Given a source $s$, BFS finds a shortest path (fewest edges) from $s$ to every vertex reachable from $s$, in both directed and undirected graphs. If several shortest paths exist it keeps one.

> **Definition (labels).** $d(u)$: length of the best path found ($\infty$ = none yet). $\pi(u)$: the vertex before $u$ on that path (none for $s$ and unreached vertices). $color(u)$: white = not found yet, grey = found and waiting in the queue, black = already expanded.

The colour is only for illustration: $d(u) = \infty$ already tells that $u$ is white.

## The algorithm
1. Set every $d(u) := \infty$, $\pi(u) :=$ none, colour white. Then $d(s) := 0$, $s$ grey, put $s$ into a FIFO queue $Q$.
2. While $Q$ is not empty: remove the front vertex $u$ and expand it.
3. For each $v \in G.A(u)$ with $d(v) = \infty$: set $d(v) := d(u) + 1$, $\pi(v) := u$, colour grey, add $v$ to $Q$.
4. Colour $u$ black.

> **Rule (why it is correct).** The queue hands out vertices in non-decreasing order of $d$, so the first time a vertex is seen it is seen from a vertex at the smallest possible distance.

At the end, the edges $(\pi(v), v)$ form the *BFS tree*; following $\pi$ backwards from $v$ gives a shortest path from $s$ to $v$ in reverse.

## Worked example
Undirected graph on $a..f$ with edges a-b, a-c, b-d, c-d, c-e, d-f, e-f; neighbours are scanned in alphabetical order; source $a$.

| Expanded | Newly found (d, parent) | Queue after |
|---|---|---|
| start | a (0, -) | a |
| a | b (1, a), c (1, a) | b c |
| b | d (2, b) | c d |
| c | e (2, c) | d e |
| d | f (3, d) | e f |
| e | - (f is already grey) | f |
| f | - | empty |

> **Example (reading the result).** Shortest path to f: follow parents f, d, b, a and reverse it: a-b-d-f, length $d(f) = 3$.

Keeping such a table (expanded vertex, queue content, $d$ and $\pi$ of every vertex) is the expected way to show a BFS run on paper.

## Running time
Each reachable vertex enters the queue once and is expanded once.

- Adjacency lists: expanding $u$ costs $\deg(u)$, so the total is $O(n + m)$ (initialisation $`\Theta(n)`$).
- Adjacency matrix: expanding $u$ scans a whole row, so the total is $O(n^2)$.

> **Pitfall.** Do not set $d(v)$ when $v$ is grey or black: only white vertices get labels. Overwriting would break the shortest-path property.

## Methods
- BFS from $s$: FIFO queue, label white neighbours with $d(u)+1$ and parent $u$; gives shortest paths in edges.
- Path reconstruction: follow $\pi$ from the target back to $s$.
- Trace table: per expansion record the queue and the new labels.
- Cost: $O(n+m)$ with lists, $O(n^2)$ with a matrix.
