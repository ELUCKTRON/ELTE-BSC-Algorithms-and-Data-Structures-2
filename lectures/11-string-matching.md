# 11 - String Matching

> Summary of lecture 11 of Algorithms and Data Structures 2. Not official material.

## The problem
We have a finite alphabet $\Sigma$, a text $T[0..n)$ and a pattern $P[0..m)$ with $0 < m \le n$. We want every position where the pattern occurs in the text.

> **Definition (shifts).** Every $s \in 0..n-m$ is a *possible shift*. It is *valid* if $T[s..s+m) = P[0..m)$. The task is to compute the set $V$ of all valid shifts.

All three algorithms below look at the text through a *window* $T[s..s+m)$ of the pattern's length and compare it with $P$. They differ in how far the window moves after each comparison. The rule for every jump: never skip over a valid shift.

## Brute force (naive matching)
Try every shift $s = 0, 1, \dots, n-m$ and compare character by character from the left until a mismatch or until all $m$ characters agree.

> **Property (cost).** Worst case $\Theta((n-m+1) \cdot m)$, best case $\Theta(n-m+1)$. If $m$ is at most a constant fraction of $n$, this is $\Theta(n \cdot m)$ and $\Theta(n)$; with $m \approx n/2$ the worst case is $\Theta(n^2)$.

Worst case: text and pattern are both one repeated letter, so every comparison runs to the end. Best case: the first letter of $P$ never appears in the text, so each shift costs one comparison.

## Quick Search
A simplified Boyer-Moore, popular in text editors. Before searching, build a table from the pattern alone. After checking a window at shift $s$, look at the character just *after* the window, $\sigma = T[s+m]$, and move the window by $shift(\sigma)$.

> **Rule (shift table).** If $\sigma$ occurs in $P$: $shift(\sigma) = m - j$ where $j$ is the index of its *rightmost* occurrence; this lines that occurrence up with $T[s+m]$. If $\sigma$ does not occur in $P$: $shift(\sigma) = m + 1$, the window jumps past it completely.

Building it: set every letter to $m+1$, then for $j = 0..m-1$ set $shift(P[j]) := m - j$. Later letters overwrite earlier ones, which is exactly "rightmost occurrence". Cost $\Theta(m)$ for a constant alphabet.

> **Example (Quick Search).** $`\Sigma = \{A,B,C,D\}`$, $P$ = ABAC, so $m = 4$ and the table is A:2, B:3, C:1, D:5. Text DABACABACBDABAC ($n = 15$). The steps are listed below.

- $s=0$: DABA, no. Next letter C, move 1.
- $s=1$: ABAC, match. Next letter A, move 2.
- $s=3$: ACAB, no. Next letter A, move 2.
- $s=5$: ABAC, match. Next letter B, move 3.
- $s=8$: ACBD, no. Next letter B, move 3.
- $s=11$: ABAC, match. The window ends at the end of the text, stop. $`V = \{1, 5, 11\}`$.

> **Property (cost).** Best case $\Theta(n/(m+1) + m)$ (text and pattern share no letters, every jump is $m+1$). Worst case $\Theta((n-m+1) \cdot m)$, as for brute force. Measured on real inputs the average is close to the best case.

So Quick Search is often the practical choice, but it gives no worst-case guarantee and it may step back in the text.

## Knuth-Morris-Pratt (KMP)
KMP runs in $\Theta(n)$ on every input and never moves backwards in the text, so it also works on a sequential file.

> **Notation.** $P{:}j = P[0..j)$, the first $j$ letters. A *proper prefix-suffix* (PPS) of a string is a string that is both a proper prefix and a proper suffix of it. Example: the PPSs of ABAB are AB and the empty string.

Idea: suppose the first $j$ letters of $P$ matched the text up to position $i$, and then $P[j] \ne T[i]$ (or $j = m$, a full match). The smallest safe move puts the longest PPS of $P{:}j$ under the text part we already matched. Its length depends only on $P$ and $j$, so it can be precomputed.

> **Definition (prefix function).** $`\pi(j) = \max\{ h \in 0..j-1 \mid P{:}h \text{ is a proper suffix of } P{:}j \}`$ for $j \in 1..m$, i.e. the length of the longest PPS of $P{:}j$.

> **Property (shape of $\pi$).** $\pi(1) = 0$, $\pi(j) < j$, and $\pi(j+1) \le \pi(j) + 1$: the values grow by at most one per step, which speeds up hand calculation.

> **Lemma (no skipped solutions).** If $P{:}j$ matched ending at $T$ position $i$, there is no valid shift strictly between $i - j$ and $i - \pi(j)$. So moving the pattern to shift $i - \pi(j)$ is safe.

### The search loop
Keep $i$ (text index) and $j$ (number of matched letters), both start at 0.

1. If $P[j] = T[i]$: increase both. If now $j = m$, record shift $i - m$ and set $j := \pi(j)$.
2. Else if $j = 0$: increase $i$ only.
3. Else: set $j := \pi(j)$ and compare again with the same $T[i]$.

> **Theorem (KMP running time).** The loop runs at least $n$ and at most $2n$ times: $i$ never decreases and $2i - j$ grows in every iteration and stays in $0..2n$. With the $\Theta(m)$ table, the total is $\Theta(n)$.

Correctness is shown with the invariant: $P{:}j$ is a suffix of $T{:}i$, $0 \le j \le i \le n$, $j < m$, and $S$ already holds every valid shift below $i - j$.

### Computing $\pi$
The same trick applied to the pattern itself. Start with $\pi(1) = 0$, $i = 0$, $j = 1$. While $j < m$:

1. If $P[i] = P[j]$: $i{+}{+}$, $j{+}{+}$, $\pi(j) := i$ (the PPS got one letter longer).
2. Else if $i = 0$: $j{+}{+}$, $\pi(j) := 0$.
3. Else: $i := \pi(i)$, the next shorter PPS candidate, and try again.

Here $2j - i$ grows each step, so it takes at most $2m - 2$ iterations: $\Theta(m)$.

> **Example (prefix function).** For $P$ = AABAAB: $\pi = 0, 1, 0, 1, 2, 3$ for $j = 1..6$. For $P$ = ABABCAB: $\pi = 0, 0, 1, 2, 0, 1, 2$.

> **Example (KMP search).** $P$ = AABAAB, text AABAABAAABAAB. The first 6 letters match: shift 0 is valid, then $j := \pi(6) = 3$ (keep AAB matched). Two more letters match ($j = 5$), then $T[8] = A \ne P[5] = B$.

Now $j := \pi(5) = 2$, still a mismatch with $P[2] = B$; then $j := \pi(2) = 1$ and $P[1] = A$ matches. From here the rest matches and shift 7 is found. $`V = \{0, 7\}`$, and $i$ never went backwards.

## Comparison
| Algorithm | Preprocessing | Best case | Worst case |
|---|---|---|---|
| Brute force | none | $\Theta(n-m+1)$ | $\Theta((n-m+1) m)$ |
| Quick Search | $\Theta(m)$ | $\Theta(n/(m+1) + m)$ | $\Theta((n-m+1) m)$ |
| KMP | $\Theta(m)$ | $\Theta(n)$ | $\Theta(n)$ |

## Common mistakes
- Quick Search: looking at the last character *inside* the window instead of the one right after it.
- Quick Search table: using the leftmost occurrence of a letter; the rightmost one gives the smallest, safe jump.
- Forgetting the $m+1$ entry for letters not in the pattern.
- KMP: after a mismatch with $j > 0$, advancing $i$ as well. Only $j$ changes; the same text letter is compared again.
- KMP: forgetting $j := \pi(m)$ after a full match, which misses overlapping occurrences.
- Taking the whole string as its own prefix-suffix: $\pi(j)$ must be smaller than $j$.

## In one minute
- Goal: all valid shifts $s$ with $T[s..s+m) = P$; a window slides over the text.
- Brute force: move by 1, $\Theta((n-m+1)m)$ worst case.
- Quick Search: move by $shift(T[s+m])$, rightmost occurrence rule, $m+1$ for absent letters; fast on average, same worst case.
- KMP: $\pi(j)$ = longest proper prefix-suffix of $P{:}j$; on mismatch set $j := \pi(j)$ and never move back in the text.
- KMP total $\Theta(n + m) = \Theta(n)$; both loops bounded with a "$`2i - j`$" style termination function.
- $\pi$ grows by at most 1 per position, which makes it quick to fill in by hand.
