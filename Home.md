15-418/15-618: Parallel Computer Architecture and Programming, Fall 2024

Isa L & Raghu R

## Summary
Skip lists are probabilistic data structures that maintain a sorted set of elements, enabling efficient insertions, deletions, and searches with an O(log(n)) average complexity. They achieve this by using multiple linked lists, forming a hierarchical structure that facilitates fast traversal and searching. Conceptually, skip lists can be thought of as a multi-level extension of a sorted linked list, with higher levels "skipping" over more nodes, thereby allowing for rapid access.

We will implement versions of skip lists that support efficient concurrent insertions, deletions, and lookups. Our project focuses on optimizing these implementations for high throughput and low-latency access, and benchmarking their performance against each other on multi-core CPUs. The three versions of the skip list will be parallelized using three different methods: coarse-grained locks, fine-grained locks, and lock-free atomic synchronization primitives

Proposal: [Concurrent Skip List | Proposal](https://github.com/isahy042/concurrent-skip-list/wiki/Concurrent-Skip-List-%7C-Proposal)

## Schedule
| **Week**  | **Dates**        | **Tasks**                                                                 | **Members**        |
|-----------|------------------|---------------------------------------------------------------------------|--------------------|
| **Week 1**| Nov 11 - 13  | - Research Topic   | Isa & Raghu|
|| Nov 11 - 13   | - Project Proposal | Isa |
|| Nov 14 - 17   | - Data structure simulation Script and Code    | Isa |
|| Nov 14 - 17   | - Implement Linear Skip List    | Isa |
| **Week 2**| Nov 18 - 24      | - Data structure simulation correctness verification | Raghu |
|| Nov 18 - 24      | - Implement Coarse-Grained Lock Skip List | Isa |
|| Nov 18 - 24      | - Implement Fine-Grained Lock Skip List   | Raghu |
| **Week 3**| Nov 25 - 27   | - Project Milestone Report ||
|| Nov 25 - Dec 1   | - Implement Lock-Free Skip List | |
|| Nov 25 - Dec 1   | - Benchmarking Script | |
| **Week 4**| Dec 2 - 8        | - Benchmarking and Performance Analysis ||
|| Dec 2 - 13        | - Poster ||
| **Week 5**| Dec 9 - 15       | - Final Project Report Submission ||
