# 01 - Elementary Graphs

> Summary of exercise sheet 01 of Algorithms and Data Structures 2. Not official material.

## Basic notions
> **Definition (graph).** $G = (V, E)$ with a finite vertex set $V$ and edges $E \subseteq V \times V$ without self-loops. Undirected: $(u,v)$ and $(v,u)$ are the same edge. Directed (digraph): they are different.

We work with simple graphs: no self-loops and no parallel edges. Throughout the course $n = |V|$ and $m = |E|$.

> **Definition (path).** $u_0, u_1, \dots, u_k$ is a path if every $(u_{i-1}, u_i)$ is an edge. Its length is $k$, the number of edges. A subpath is any contiguous piece of it.

> **Definition (loop).** A path with $u_0 = u_k$ whose edges are pairwise different. It is a simple loop if additionally $u_0, \dots, u_{k-1}$ are all different.

- A path is *acyclic* if no subpath of it is a loop; a graph is acyclic if all its paths are. A **DAG** is a directed acyclic graph.
- The *undirected pair* of a digraph forgets the directions: $`\{u,v\}`$ is an edge if $(u,v)$ or $(v,u)$ was.
- An undirected graph is *connected* if any two vertices are joined by a path; a digraph is connected if its undirected pair is.
- *Connected component*: a maximal connected subgraph. Every graph splits into pairwise disjoint components.
- *Complement*: same vertices, $(u,v)$ is an edge exactly when it was not one before ($u \ne v$).

## Trees and forests
> **Property (undirected trees).** A tree is a connected acyclic graph. With $n$ vertices it has exactly $n-1$ edges. Equivalently: connected, but removing any edge disconnects it; or acyclic, but adding any edge creates a loop.

> **Definition (generator vertex).** In a digraph, $u$ is a generator if every vertex is reachable from $u$. A digraph with a generator is connected (the converse fails). Two or more generators force a directed loop.

> **Definition (rooted tree).** A digraph with a generator vertex (the root) whose undirected pair is acyclic. A directed tree is a rooted tree or the empty graph; a nonempty one has $n-1$ edges.

A *forest* is a graph whose components are trees. An undirected graph is a forest iff it is acyclic; a digraph is a forest iff its undirected pair is acyclic and each component has a generator.

## Representations
| Representation | Edge test $(v_i,v_j)$ | List neighbours of $v_i$ | Space |
|---|---|---|---|
| Adjacency matrix `A : bit[n,n]` | 1 step | $n$ steps | $\Theta(n^2)$ |
| Adjacency list `A : Edge*[n]` | $\deg(v_i)$ steps | $\deg(v_i)$ steps | $\Theta(n+m)$ |

In the matrix, $A[i,j] = 1$ iff $(v_i, v_j) \in E$; the diagonal is all 0 and an undirected graph gives a symmetric matrix. In the list form, $A[i]$ points to a singly linked list (S1L) of the neighbours (or children) of $v_i$; an undirected edge appears in two lists.

> **Rule (which one to use).** Sparse graph ($`m \in O(n)`$): list is much smaller. Dense graph ($`m \in \Theta(n^2)`$): both cost $\Theta(n^2)$. Many edge tests favour the matrix; many neighbour scans favour the list.

> **Example.** Undirected graph on $`\{1,2,3\}`$ with edges 1-2, 2-3. Matrix rows: `0 1 0`, `1 0 1`, `0 1 0`. Lists: `1: 2`, `2: 1 -> 3`, `3: 2`.

## Exercises and methods
**Exercise 1 - complete graph $K_n$.** Build $K_n$ (every pair connected) as (a) a matrix and (b) adjacency lists.

- Matrix: double loop, set `A[i,j] := (i != j)`. $\Theta(n^2)$.
- Lists: for each $i$, run $j$ from $n$ down to $1$ and push $j$ to the front of list $i$ when $j \ne i$; pushing in descending order leaves the list sorted. $\Theta(n^2)$, which is also the size of the output.

**Exercise 2 - matrix to lists.** For each row $i$, scan $j = n, \dots, 1$; whenever `A[i,j] = 1`, insert a new node with $j$ at the front of list $i$. Cost $\Theta(n^2)$ because every matrix cell is read.

**Exercise 3 - lists to matrix.** Fill an $n \times n$ matrix with 0 ($`\Theta(n^2)`$), then walk every list and set `A[i,p.v] := 1`. Total $\Theta(n^2 + m) = \Theta(n^2)$.

**Exercise 4 - complement in list form.** Lists are sorted by vertex index. For each $i$ walk two things in parallel: the counter $j = 1..n$ and the pointer $p$ into list $i$ (a merge-like pass).

1. If $p$ points to $j$, the edge exists: skip it and advance $p$.
2. Otherwise, if $j \ne i$, append $j$ to the new list of $i$ (keep a tail pointer).

> **Example (exercise 4).** $n = 4$, list of vertex 2 is `1 -> 4`. Walking $j = 1..4$: 1 is in the list (skip), 2 is $i$ itself (skip), 3 is missing (append), 4 is in the list (skip). The complement list of 2 is `3`.

Each row costs $O(n)$, so the whole complement is $\Theta(n^2)$; the result can have up to $n(n-1)$ entries, so no algorithm can do better in general.

> **Pitfall.** Do not forget to exclude $j = i$: a simple graph's complement still has no self-loops.

## Methods
- Matrix to/from lists: scan all $n^2$ cells; build lists by inserting at the front in descending index order, so they come out sorted.
- $K_n$: every off-diagonal pair is an edge.
- Complement of sorted lists: merge-style pass of $1..n$ against each sorted list, keeping the missing indices.
- Choosing a representation: matrix for fast edge tests and dense graphs, lists for sparse graphs and neighbour scans.
