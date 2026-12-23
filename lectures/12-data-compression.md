# 12 - Data Compression

> Summary of lecture 12 of Algorithms and Data Structures 2. Not official material.

## Basics
Compression (encoding) turns data into a shorter representation; decompression (decoding) turns it back. It saves storage and transmission time.

- **Lossless:** decoding gives back exactly the original. Needed for text and programs, where one wrong bit matters (zip).
- **Lossy:** the result is only close to the original (JPEG, MP3).

All methods in this lecture are lossless and produce binary codewords over $`\{0, 1\}`$. A code can be drawn as a binary *code tree*: edges are labelled 0 and 1, and the path from the root to a node spells its codeword.

> **Definition (character coding).** Each letter of the input alphabet $\Sigma$ gets its own codeword, via an injective map $`\Sigma \to \{0,1\}^*`$. The input is then coded letter by letter.

## Naive (fixed-length) coding
Give every letter a codeword of the same length. With $d = |\Sigma|$ letters actually used, the shortest common length is $\lceil \log_2 d \rceil$ bits, since $b$ bits give $2^b$ different words and we need $2^b \ge d$.

> **Formula (naive size).** A text of $n$ letters over $d$ letters takes $n \cdot \lceil \log_2 d \rceil$ bits, plus a decoding table (letter to code) stored with it.

> **Example (naive).** CABBAGE uses $d = 5$ letters (A, B, C, E, G), so 3 bits per letter and $7 \cdot 3 = 21$ bits. ASCII is the same idea with 8 bits for every letter.

Simple and fast, but frequent and rare letters cost the same. The table is a fixed overhead, so long texts profit more.

## Huffman coding
Variable-length *character* coding: frequent letters get short codewords, rare ones long codewords. Typical savings are large (tens of percent).

> **Definition (prefix-free code).** No codeword is a prefix of another. Then a bit string can be cut into codewords unambiguously while reading left to right, with no separators. In the code tree, all codewords sit at leaves.

### Building the code
1. Count the frequency of every letter (first pass over the input).
2. Put one single-node tree per letter into a min-priority queue, keyed by frequency.
3. While more than one tree is left: take the two with the smallest frequencies, make them the children of a new node whose frequency is their sum, label the two edges 0 and 1, and put the new tree back.
4. A letter's codeword is the sequence of labels from the root to its leaf.
5. Second pass: replace every letter by its codeword. Store the tree (or a table of letter, length, code) with the output.

**Decoding:** start at the root; on 0 go left, on 1 go right; at a leaf output its letter and restart at the root. Each bit costs constant time.

> **Example (Huffman).** MISSISSIPPI: frequencies I 4, S 4, P 2, M 1. Merge M+P into 3, then 3+I into 7, then 7+S into 11.

Codes: S = 0, I = 11, M = 100, P = 101. Encoded length: $4 \cdot 1 + 4 \cdot 2 + 1 \cdot 3 + 2 \cdot 3 = 21$ bits, against $11 \cdot 2 = 22$ bits for a fixed 2-bit code. With the tie broken the other way (merge 3 with S), I and S swap code lengths and the total is still 21.

> **Theorem (Huffman).** (1) *Invariance:* however ties and the 0/1 labels are chosen, the total encoded length is the same. (2) *Optimality:* among all prefix-free character codes for the given text, Huffman's is the shortest.

The tree is always a full binary tree (every inner node has two children). Weak points: two passes over the input, and the code must be sent with the data.

## LZW (Lempel-Ziv-Welch)
A *dictionary* method: codewords stand for whole letter sequences, so repeated patterns become cheap. It needs a single pass for both compression and decompression, and the dictionary is never stored: the decoder rebuilds it.

> **Property (dictionary).** It starts with every single letter. If a string is in it, so are all its prefixes. All codes have the same length (in practice 12-15 bits, i.e. a few thousand entries).

### Compression
Keep the current string $s$ (start: first letter) and read the next letter $c$.

1. If $sc$ is in the dictionary: $s := sc$ and read on.
2. Otherwise: output the code of $s$, add $sc$ as a new entry, and set $s := c$.
3. At the end of the input: output the code of $s$.

In words: always output the code of the *longest known* string, then learn that string plus one letter.

> **Example (LZW compression).** Alphabet A = 1, B = 2; input ABABABA. Output 1 (A), add AB = 3. Output 2 (B), add BA = 4. Output 3 (AB), add ABA = 5. The rest ABA is known: output 5. Code: 1 2 3 5.

### Decompression
Read codes one by one and output their strings. When strings $X$ then $Y$ are output in a row, add $X$ + (first letter of $Y$) to the dictionary: that is exactly the entry the compressor created one step earlier.

> **Warning (code not yet known).** The decoder may receive the code that is just about to be created. Then $Y$ must be $X$ + first letter of $X$. In the example: after 1 2 3 the decoder has entries up to 4 and receives 5; it takes $X$ = AB, so $Y$ = ABA, adds ABA as 5, and outputs ABABABA.

Limits of the method: the dictionary grows and searching it gets slow. In practice one caps the number of entries, caps the entry length, or freezes the dictionary after a prefix of the input.

## Huffman vs LZW
| | Huffman | LZW |
|---|---|---|
| Codes for | single letters | letter sequences |
| Code length | variable | fixed |
| Passes (compress) | 2 | 1 |
| Stored with data | tree or table | nothing |
| Optimal? | among prefix-free character codes | heuristic, often better in practice |

Both compress and decompress in linear time; zip-style tools build on the LZW family.

## Common mistakes
- Fixed-length size with $\log_2 d$ not rounded up, or with $d$ = size of the whole character set instead of the letters actually used.
- Huffman: merging the two *largest* trees, or forgetting to put the merged tree back into the queue.
- Thinking a different but valid Huffman tree is wrong: codes may differ, the total length may not.
- LZW: adding $s$ instead of $sc$ to the dictionary, or forgetting to output the last $s$.
- LZW decoding: getting stuck on a code that is not in the dictionary yet instead of using the $X$ + first letter of $X$ rule.

## In one minute
- Lossless vs lossy; code trees give codewords as root-to-node paths.
- Naive: $\lceil \log_2 d \rceil$ bits per letter, $n \lceil \log_2 d \rceil$ in total plus a table.
- Huffman: repeatedly merge the two rarest trees; prefix-free, optimal among character codes, length independent of ties.
- Huffman needs two passes and must send its tree.
- LZW: output code of the longest known string, add it plus the next letter; one pass, dictionary rebuilt by the decoder.
- Decoder rule: add previous string + first letter of current string; unknown code means previous + its own first letter.
