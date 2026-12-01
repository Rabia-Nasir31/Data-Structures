# Data Structures & Algorithms

All of my data structures and algorithms work in one place. Every project lives in its own repository and appears here as a folder inside [`projects/`](projects).

## Projects

| Project | What it is | Data structures used | Links |
|---|---|---|---|
| **DS Quest** | A colourful web app with 25 lessons and games for learning data structures in Java: linked lists, stacks, queues, hashing, trees, heaps, sorting, graphs, P vs NP and more. | Every major structure, each with a live animated lab | [Live app](https://rabia-nasir31.github.io/ds-quest/) · [Code](https://github.com/Rabia-Nasir31/ds-quest) |
| **Intrusion Detector** | A Java tool that reads network logs and detects attacks (DoS floods, brute-force logins, port scans, blacklisted IPs, botnets). Detected 26 of 26 planted attacks in the demo, with no false positives. | Bloom filter, Count-Min Sketch, HyperLogLog, IP prefix trie, LRU cache, sliding-window queues, heaps | [Code](https://github.com/Rabia-Nasir31/intrusion-detector) |

### DS Quest

[![DS Quest](assets/ds-quest.png)](https://rabia-nasir31.github.io/ds-quest/)

Learn by playing: each page has a picture, a live lab that highlights the running Java line, a game, and copyable Java code. All the Java code (62 files in 10 topics) is in [`ds-quest/java-code`](https://github.com/Rabia-Nasir31/ds-quest/tree/main/java-code).

### Intrusion Detector

[![Intrusion Detector report](assets/intrusion-detector.png)](https://github.com/Rabia-Nasir31/intrusion-detector)

A single-pass streaming detector where every rule is backed by a data structure. Plain Java 17, no dependencies, 13 tests.

## Topics covered

| Topic | Where |
|---|---|
| Big-O, time and space complexity | DS Quest: Big-O Basics, Cheat Sheet |
| Singly, doubly and circular linked lists | DS Quest: Linked List Lab, List Types |
| Stacks, queues, circular queues, deques | DS Quest: Stack, Queue, Queue Types |
| Hashing: chaining, linear/quadratic probing, double hashing | DS Quest: Hash Map, Hashing Deep Dive |
| Trees, BST, AVL balancing, traversals | DS Quest: Tree Basics, BST |
| Binary heap, priority queue, heap sort | DS Quest: Heap |
| Sorting and binary search | DS Quest: Sorting Speedway |
| Graphs: BFS, DFS, Dijkstra, A*, Bellman–Ford, Prim, Kruskal, topological sort, Floyd–Warshall | DS Quest: Graph Basics, Pathfinder, Graph Algos |
| P, NP, NP-complete | DS Quest: P vs NP |
| Probabilistic structures: Bloom filter, Count-Min Sketch, HyperLogLog | Intrusion Detector, DS Quest: Latest |
| LRU cache, tries, union-find, skip lists | Intrusion Detector, DS Quest |

## How this repository is organised

```
Data-Structures/
├── projects/
│   ├── ds-quest/              → github.com/Rabia-Nasir31/ds-quest
│   └── intrusion-detector/    → github.com/Rabia-Nasir31/intrusion-detector
├── assets/                    screenshots for this page
└── README.md
```

The folders in `projects/` are git submodules: links to the project repositories. To download everything at once:

```bash
git clone --recurse-submodules https://github.com/Rabia-Nasir31/Data-Structures.git
```

## Author

**Rabia Nasir** · [GitHub](https://github.com/Rabia-Nasir31) · See also my [Cyber Security](https://github.com/Rabia-Nasir31/Cyber-Security) and [Artificial Intelligence](https://github.com/Rabia-Nasir31/Artifical-Intelligence) work.
