15-418/15-618: Parallel Computer Architecture and Programming, Fall 2024

Isa L & Raghu R

## Summary
Skip lists are probabilistic data structures that maintain a sorted set of elements, enabling efficient insertions, deletions, and searches with an O(log(n)) average complexity. They achieve this by using multiple linked lists, forming a hierarchical structure that facilitates fast traversal and searching. Conceptually, skip lists can be thought of as a multi-level extension of a sorted linked list, with higher levels "skipping" over more nodes, thereby allowing for rapid access.

We will implement versions of skip lists that support efficient concurrent insertions, deletions, and lookups. Our project focuses on optimizing these implementations for high throughput and low-latency access, and benchmarking their performance against each other on multi-core CPUs. The three versions of the skip list will be parallelized using three different methods: coarse-grained locks, fine-grained locks, and lock-free atomic synchronization primitives

Proposal: [Concurrent Skip List | Proposal](https://github.com/isahy042/concurrent-skip-list/wiki/Concurrent-Skip-List-%7C-Proposal)

Milestone Report: [Concurrent Skip List | Project Milestone](https://github.com/isahy042/concurrent-skip-list/wiki/Project-Milestone)

Final Report: [Concurrent Skip List | Final Report](https://github.com/isahy042/concurrent-skip-list/blob/main/15618_Final_Project.pdf)

| **Week**  | **Dates**        | **Tasks**                                                                 | **Members**        | **Status**        |
|-----------|------------------|---------------------------------------------------------------------------|--------------------|-------------------|
| **Week 1**| Nov 11 - 13  | - Research Topic   | Isa & Raghu| Done|
|| Nov 11 - 13   | - Project Proposal | Isa |Done|
|| Nov 14 - 17   | - Data structure simulation Script and Code    | Isa |Done|
|| Nov 14 - 17   | - Implement Linear Skip List    | Isa |Done|
| **Week 2**| Nov 18 - 24      | - Data structure simulation correctness verification | Raghu |Done|
|| Nov 18 - 24      | - Implement Coarse-Grained Lock Skip List  | Isa |Done|
| **Week 3**| Nov 25 - Dec 1   | - Project Milestone Report | Raghu| Done|
|**Week 4** | Dec 2 - 5   | - Implement Lock-Free Skip List | Isa | Done|
|| Dec 2 - 5      | - Implement Fine-Grained Lock Skip List  | Raghu |Done|
|| Dec 2 - 5  | - Benchmarking Script |Raghu | Done|
|| Dec 6 - 8        | - Benchmarking and Performance Analysis |Raghu| Done|
|**Week 5**| Dec 9 - 13        | - Poster |Isa & Raghu| Done|
| | Dec 9 - 15       | - Final Project Report |Isa & Raghu| Done|
