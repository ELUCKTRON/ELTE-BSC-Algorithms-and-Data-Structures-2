# 04 - Depth-First Search

> Summary of exercise sheet 04 of Algorithms and Data Structures 2. Not official material.

## How DFS works
DFS (here on digraphs) always pushes forward to a still undiscovered vertex; when the current vertex has no white child left, it is finished and the search backs up to the vertex it came from. Unlike BFS, the colours are essential here.

> **Definition (labels).** $color(v)$: white = untouched, grey = discovered but not finished, black = finished. $d(v)$: discovery time. $f(v)$: finishing time. $\pi(v)$: the vertex $v$ was discovered from (none for a root).

A global clock `time` starts at 0 and is increased at every discovery and every finish, so all $2n$ time stamps are different.

- `DFS(G)`: colour every vertex white, then for each still white vertex $r$ start `DFvisit(r)` with $\pi(r) :=$ none.
- `DFvisit(u)`: $d(u) :=$ `++time`, colour grey; for each child $v$: if white, $\pi(v) := u$ and recurse; then colour $u$ black, $f(u) :=$ `++time`.

Each `DFvisit` started from `DFS` builds one *depth-first tree*; together they form the *depth-first forest*. Convention on paper: try vertices and children in increasing index (or alphabetical) order.

## Edge classification
> **Rule (classify $(u,v)$ when it is examined from $u$).** $v$ white: **tree edge**. $v$ grey: **back edge** ($v$ is an ancestor of $u$). $v$ black and $d(u) < d(v)$: **forward edge** (to a finished descendant). $v$ black and $d(u) > d(v)$: **cross edge** (another branch or another tree).

## Worked example
Digraph on $1..6$ with children lists `1: 2 3`, `2: 3`, `3: 1`, `4: 3 5`, `5: 6`, `6: -`.

| Step | Event | Edge found |
|---|---|---|
| 1 | discover 1 (d=1), 2 (d=2), 3 (d=3) | (1,2), (2,3) tree |
| 2 | 3 sees 1, which is grey | (3,1) back |
| 3 | finish 3 (f=4), 2 (f=5) | |
| 4 | 1 sees 3: black, $d(1) < d(3)$ | (1,3) forward |
| 5 | finish 1 (f=6); new root 4 (d=7) | |
| 6 | 4 sees 3: black, $d(4) > d(3)$ | (4,3) cross |
| 7 | discover 5 (d=8), 6 (d=9); finish 6, 5, 4 (f=10, 11, 12) | (4,5), (5,6) tree |

Forest: tree 1-2-3 and tree 4-5-6. The back edge (3,1) together with tree edges 1-2-3 closes the loop 1, 2, 3, 1.

## Running time
`DFS` itself does $\Theta(n)$ work in its two loops; `DFvisit` is called once per vertex and examines every edge exactly once with lists. Total $\Theta(n + m)$ with adjacency lists and $\Theta(n^2)$ with a matrix (each visit scans a whole row).

## DAG test
> **Theorem.** A digraph is a DAG iff DFS finds no back edge.

Why: a back edge $(u,v)$ points to a grey ancestor $v$, so the tree path $v \rightsquigarrow u$ plus $(u,v)$ is a directed loop. The loop itself is read off by walking $u, \pi(u), \pi(\pi(u)), \dots$ until $v$ and reversing.

**Homework 1** asks for `backEdge(u,v)` that prints the loop in $O(n)$: walk the parent chain from $u$ up to $v$ (at most $n$ steps), store it, print it reversed. **Homework 2** adapts DFS to undirected graphs: there each edge appears in both directions, so the edge back to the parent $\pi(u)$ must not count; any other edge to a grey vertex is a loop.

## Topological sort
> **Definition.** A topological order lists all vertices so that every edge $(u,v)$ goes from an earlier to a later vertex. It exists iff the graph is a DAG, and it is usually not unique.

1. Start with an empty stack.
2. Run DFS; whenever a vertex finishes, push it.
3. If a back edge appears, stop: no topological order exists.
4. Otherwise pop the stack: decreasing finishing time is a topological order.

> **Example.** DAG with edges a-b, a-c, b-d, c-d (all pointing right). DFS from a: a (d=1), b (2), d (3, f=4), b (f=5), c (d=6; edge to d is a cross edge), c (f=7), a (f=8). Reversed finishing order: a, c, b, d.

**Homework 3** asks for structograms of DFS and topological sort with lists and with a matrix: both are $\Theta(n+m)$ with lists and $\Theta(n^2)$ with a matrix, since only the neighbour scan changes.

## Methods
- DFS with colours, discovery/finish times and parents, children in index order.
- Edge type from the colour of the target (white/grey/black) and $d(u)$ vs $d(v)$.
- Cycle detection: a back edge exists; recover the loop through the parent chain.
- Topological sort: push on finish, read in decreasing finishing time.
