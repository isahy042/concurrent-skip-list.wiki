Isa L & Raghu R

15-418/15-618: Parallel Computer Architecture and Programming, Fall 2024

## Summary
We will implement versions of skip list that enable efficient concurrent insertions, deletions, and lookups. Our project focuses on optimizing our implementations for high-throughput and low-latency access, and benchmarking their performance against each other on multi-core CPUs.

## Background
Skip lists are probabilistic data structures that maintain a sorted set of elements, enabling efficient insertions, deletions, and searches with an O(log(n)) average complexity. They achieve this by using multiple linked lists, forming a hierarchical structure that facilitates fast traversal and searching. Conceptually, skip lists can be thought of as a multi-level extension of a sorted linked list, with higher levels "skipping" over more nodes, thereby allowing for rapid access.
In concurrent settings, skip lists can be adapted to allow multiple threads to access and modify the structure simultaneously. This introduces opportunities for parallelism but also challenges, particularly when multiple operations occur in overlapping regions of the list. Lock-based approaches may employ fine-grained locks to reduce contention, but this can introduce performance bottlenecks and limit scalability. Conversely, lock-free implementations utilize atomic operations, such as Compare-And-Swap (CAS), to achieve thread safety while minimizing blocking behavior. This makes concurrent skip lists an attractive choice for multi-threaded applications seeking high throughput and low latency.
The potential for parallelism in this context arises from the ability to distribute insertion and deletion operations across multiple cores while preserving consistency, making skip lists well-suited for high-performance, concurrent environments.


