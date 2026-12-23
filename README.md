# 🕸️ Algorithms and Data Structures 2 — Course Materials

<p align="center">
  <img alt="University: ELTE" src="https://img.shields.io/badge/University-ELTE-1F4E79?style=for-the-badge">
  <img alt="Program: BSc Computer Science" src="https://img.shields.io/badge/Program-BSc%20Computer%20Science-1F4E79?style=for-the-badge">
  <img alt="Semester: 3" src="https://img.shields.io/badge/Semester-3-6A1B9A?style=for-the-badge">
  <img alt="Summaries: 14" src="https://img.shields.io/badge/Summaries-14-B26A00?style=for-the-badge">
  <img alt="Status: Completed" src="https://img.shields.io/badge/Status-Completed-2E7D32?style=for-the-badge">
</p>

> **Lecture summaries, practice summaries and exam practice for the course Algorithms and Data Structures 2, sorted class by class.** Made for students who take this course now, prepare for the exam, or want to learn the topic on their own.

---

## 📖 Table of Contents

- [📚 About the Course](#-about-the-course)
- [🧠 Topics Covered](#-topics-covered)
- [📅 Class by Class](#-class-by-class)
- [📂 Repository Structure](#-repository-structure)
- [🔗 External Resources](#-external-resources)
- [📜 Disclaimer](#-disclaimer)
- [🌟 Star This Repo](#-star-this-repo)

---

## 📚 About the Course

| Detail | Info |
|---|---|
| **🏫 University** | Eötvös Loránd University (ELTE), Budapest |
| **🎓 Program** | BSc Computer Science |
| **📆 Semester** | 3 |
| **📘 Lectures** | 5 summaries (PDF and Markdown) |
| **📝 Practices** | 9 summaries (PDF and Markdown) |
| **🧾 Exams** | 10 files in [`exams/`](exams) |

Semester 3 continuation of Algorithms and Data Structures. It covers graph representations, breadth-first and depth-first search, AVL and B+ trees, minimum spanning trees (Prim, Kruskal with disjoint sets), single-source shortest paths (Dijkstra, DAGs, Bellman-Ford), all-pairs shortest paths with Floyd-Warshall and transitive closure, string matching and data compression.

🎯 In this course we learned to model problems as graphs, find shortest paths and spanning trees, and keep search trees balanced.

---

## 🧠 Topics Covered

- **Balanced trees** — AVL rotations and B+ trees
- **Graph basics** — adjacency matrix and adjacency list
- **Graph search** — breadth-first and depth-first search, topological order
- **Minimum spanning trees** — Prim and Kruskal with disjoint sets
- **Shortest paths** — Dijkstra, DAG and Bellman-Ford
- **All pairs** — Floyd-Warshall and transitive closure
- **String matching** — brute force, Quick Search and Knuth-Morris-Pratt
- **Data compression** — Huffman coding and LZW

---

## 📅 Class by Class

The number of a class is also the number at the start of the file names, so every file with `01-` belongs to class 1. A missing number means that there is no summary for this class.

| Class | Lecture | Practice |
|:---:|---|---|
| **01** | – | [Elementary Graphs](<practices/01-elementary-graphs.pdf>) |
| **03** | – | [Breadth-First Search](<practices/03-breadth-first-search.pdf>) |
| **04** | – | [Depth-First Search](<practices/04-depth-first-search.pdf>) |
| **05** | [AVL Trees and General Trees](<lectures/05-avl-trees.pdf>) | [AVL Trees](<practices/05-avl-trees.pdf>) |
| **06** | [B+ Trees](<lectures/06-b-plus-trees.pdf>) | [B+ Trees](<practices/06-b-plus-trees.pdf>) |
| **07** | – | [Weighted Graphs and Prim's Algorithm](<practices/07-prim-mst.pdf>) |
| **08** | – | [Kruskal's Algorithm and Disjoint Sets](<practices/08-kruskal-mst.pdf>) |
| **09** | – | [Single-Source Shortest Paths: Dijkstra, DAGs, Bellman-Ford](<practices/09-dijkstra-bellman-ford.pdf>) |
| **10** | – | [All-Pairs Shortest Paths, Transitive Closure, Floyd-Warshall](<practices/10-floyd-warshall-transitive-closure.pdf>) |
| **11** | [String Matching](<lectures/11-string-matching.pdf>) | – |
| **12** | [Data Compression](<lectures/12-data-compression.pdf>) | – |
| **13** | [Dynamic Programming: Transitive Closure and Floyd-Warshall](<lectures/13-dynamic-programming.pdf>) | – |

---

## 📂 Repository Structure

Click a name to open it. ✅ is in this repository, 🔒 is not included.

<pre>
<b>Algorithms and Data Structures 2/</b>
│
├── ✅ <a href="README.md">README.md</a>
│
├── <b>lectures/</b>  <i>5 summaries (PDF + md) + notes</i>
│   ├── ✅ <a href="lectures/05-avl-trees.pdf">05-avl-trees</a>  (<a href="lectures/05-avl-trees.md">md</a>)
│   ├── ✅ <a href="lectures/06-b-plus-trees.pdf">06-b-plus-trees</a>  (<a href="lectures/06-b-plus-trees.md">md</a>)
│   ├── ✅ <a href="lectures/11-string-matching.pdf">11-string-matching</a>  (<a href="lectures/11-string-matching.md">md</a>)
│   ├── ✅ <a href="lectures/12-data-compression.pdf">12-data-compression</a>  (<a href="lectures/12-data-compression.md">md</a>)
│   ├── ✅ <a href="lectures/12-data-compression-huffman-coding-my-notes.pdf">12-data-compression-huffman-coding-my-notes.pdf</a>
│   └── ✅ <a href="lectures/13-dynamic-programming.pdf">13-dynamic-programming</a>  (<a href="lectures/13-dynamic-programming.md">md</a>)
│
├── <b>practices/</b>  <i>9 summaries (PDF + md)</i>
│   ├── ✅ <a href="practices/01-elementary-graphs.pdf">01-elementary-graphs</a>  (<a href="practices/01-elementary-graphs.md">md</a>)
│   ├── ✅ <a href="practices/03-breadth-first-search.pdf">03-breadth-first-search</a>  (<a href="practices/03-breadth-first-search.md">md</a>)
│   ├── ✅ <a href="practices/04-depth-first-search.pdf">04-depth-first-search</a>  (<a href="practices/04-depth-first-search.md">md</a>)
│   ├── ✅ <a href="practices/05-avl-trees.pdf">05-avl-trees</a>  (<a href="practices/05-avl-trees.md">md</a>)
│   ├── ✅ <a href="practices/06-b-plus-trees.pdf">06-b-plus-trees</a>  (<a href="practices/06-b-plus-trees.md">md</a>)
│   ├── ✅ <a href="practices/07-prim-mst.pdf">07-prim-mst</a>  (<a href="practices/07-prim-mst.md">md</a>)
│   ├── ✅ <a href="practices/08-kruskal-mst.pdf">08-kruskal-mst</a>  (<a href="practices/08-kruskal-mst.md">md</a>)
│   ├── ✅ <a href="practices/09-dijkstra-bellman-ford.pdf">09-dijkstra-bellman-ford</a>  (<a href="practices/09-dijkstra-bellman-ford.md">md</a>)
│   └── ✅ <a href="practices/10-floyd-warshall-transitive-closure.pdf">10-floyd-warshall-transitive-closure</a>  (<a href="practices/10-floyd-warshall-transitive-closure.md">md</a>)
│
├── <b>exams/</b>  <i>exam papers, solutions and review notes</i>
│   ├── ✅ <a href="exams/endterm-sample-test-2024-my-solution.pdf">endterm-sample-test-2024-my-solution.pdf</a>
│   ├── ✅ <a href="exams/endterm-sample-test-2024.pdf">endterm-sample-test-2024.pdf</a>
│   ├── ✅ <a href="exams/example-test-1-2024-my-solution.pdf">example-test-1-2024-my-solution.pdf</a>
│   ├── ✅ <a href="exams/example-test-1-2024-with-solution.pdf">example-test-1-2024-with-solution.pdf</a>
│   ├── ✅ <a href="exams/final-exam-review-trees-compression-strings-floyd-warshall-my-notes.pdf">final-exam-review-trees-compression-strings-floyd-warshall-my-notes.pdf</a>
│   ├── ✅ <a href="exams/midterm-review-graphs-avl-b-plus-trees-my-notes.pdf">midterm-review-graphs-avl-b-plus-trees-my-notes.pdf</a>
│   ├── ✅ <a href="exams/midterm-sample-test-2024-my-solution.pdf">midterm-sample-test-2024-my-solution.pdf</a>
│   ├── ✅ <a href="exams/midterm-sample-test-2024.pdf">midterm-sample-test-2024.pdf</a>
│   ├── ✅ <a href="exams/written-exam-2024-01-04-my-solution.pdf">written-exam-2024-01-04-my-solution.pdf</a>
│   └── ✅ <a href="exams/written-exam-example-questions-2024.pdf">written-exam-example-questions-2024.pdf</a>
│
└── <b>university/</b>  <i>course sheets and class notes</i>
    ├── <b>lectures/</b>
    │   ├── ✅ <a href="university/lectures/05-avl-trees-and-b-plus-trees-handwritten-notes.pdf">05-avl-trees-and-b-plus-trees-handwritten-notes.pdf</a>
    │   ├── ✅ <a href="university/lectures/11-string-matching-handwritten-notes.pdf">11-string-matching-handwritten-notes.pdf</a>
    │   ├── ✅ <a href="university/lectures/12-data-compression-handwritten-notes.pdf">12-data-compression-handwritten-notes.pdf</a>
    │   ├── ✅ <a href="university/lectures/13-dynamic-programming-handwritten-notes.pdf">13-dynamic-programming-handwritten-notes.pdf</a>
    │   └── 🔒 <i>5 files not included</i>
    └── 🔒 <i>other folders: 15 files not included</i>
</pre>

---

## 🔗 External Resources

| Resource | What it is good for |
|---|---|
| [VisuAlgo](https://visualgo.net/en) | Animations of graphs and shortest paths |
| [CS Visualizations (USF)](https://www.cs.usfca.edu/~galles/visualization/Algorithms.html) | AVL and B+ trees step by step |
| [CP-Algorithms](https://cp-algorithms.com/) | Graph algorithms with proofs and code |

---

## 📜 Disclaimer

This repository is for learning only. It is a student project, not an official page of ELTE, and not connected to it.

- Slides, exercise sheets, official solutions and exam papers belong to the university and their authors.
- There can be mistakes. Check important things with the official course material.
- Use this material to learn, not to submit it as homework.

---

## 🌟 Star This Repo

If these materials help you, please give this repository a ⭐. It costs one click and helps other students to find it.

Found a mistake? Open an issue, every correction is welcome.

---

<p align="center">
  Made with 🕸️ by <a href="https://github.com/ELUCKTRON">ELUCKTRON</a> for computer science students
</p>
