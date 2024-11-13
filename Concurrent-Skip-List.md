Isa L & Raghu R

15-418/15-618: Parallel Computer Architecture and Programming, Fall 2024

## Summary
We will implement versions of skip list that enable efficient concurrent insertions, deletions, and lookups. Our project focuses on optimizing our implementations for high-throughput and low-latency access, and benchmarking their performance against each other on multi-core CPUs.

## Background
Skip lists are probabilistic data structures that maintain a sorted set of elements, enabling efficient insertions, deletions, and searches with an O(log(n)) average complexity. They achieve this by using multiple linked lists, forming a hierarchical structure that facilitates fast traversal and searching. Conceptually, skip lists can be thought of as a multi-level extension of a sorted linked list, with higher levels "skipping" over more nodes, thereby allowing for rapid access.

In concurrent settings, skip lists can be adapted to allow multiple threads to access and modify the structure simultaneously. This introduces opportunities for parallelism but also challenges, particularly when multiple operations occur in overlapping regions of the list. Lock-based approaches may employ fine-grained locks to reduce contention, but this can introduce performance bottlenecks and limit scalability. Conversely, lock-free implementations utilize atomic operations, such as Compare-And-Swap (CAS), to achieve thread safety while minimizing blocking behavior. This makes concurrent skip lists an attractive choice for multi-threaded applications seeking high throughput and low latency.

The potential for parallelism in this context arises from the ability to distribute insertion and deletion operations across multiple cores while preserving consistency, making skip lists well-suited for high-performance, concurrent environments.

## The Challenge

The challenge of implementing a lock-free skip list arises from the inherent complexities of achieving high performance, correctness, and thread safety in a highly concurrent environment. Several key aspects make this problem difficult to parallelize effectively:

* Operations within a skip list exhibit strong interdependencies. Inserting or deleting a node affects not only the node's immediate neighbors but also its links across the tower. Ensuring consistency during such updates is non-trivial in a concurrent setting, as multiple threads may simultaneously access or modify nodes within overlapping regions.
* Additionally, memory accesses are random and operations may take different amounts of time depending on the path taken through the skip list (e.g., traversing a few levels versus many). This creates potential for divergent execution, where threads working on different parts of the skip list or different keys have varying execution paths and can lead to cache contention and load imbalance.
* The project will explore different synchronization techniques, from fine-grained locks to lock-free approaches using atomic operations such as Compare-And-Swap (CAS). Each approach presents unique challenges. Fine-grained locking can lead to contention and overhead, while lock-free methods must be carefully designed to handle concurrency conflicts, requiring advanced strategies for conflict resolution and progress guarantees without introducing performance bottlenecks.

Additionally, it would also be a challenge to verify the correctness of the performance of our data structure. Ensuring that our data structure operates correctly in a highly concurrent environment is complex due to the nondeterministic nature of parallel execution.

By tackling these challenges, the project aims to deepen our understanding of parallel algorithms for complex data structures and explore strategies for balancing concurrency, minimizing contention, and ensuring correctness in lock-free environments. 

## Resources

We will start implementation from scratch on multi-core CPUs using native C++. We will be referencing the resources listed below

## Goals and Deliverables
### Plan to Achieve
* Implement 2 versions of parallelized skip list. Once using locks, and one lock free.
* Develop scripts to test the performance and verify the correctness of the skip list implementations.
###Hope to Achieve
* Implement an additional version of a parallelized skip list, and benchmark its performance against the other two.
* Benchmark our implementations against other C++ libraries that offer similar concurrent data structure solutions to gain a comparative performance perspective.
###Deliverables
* Provide detailed visualizations of the performance metrics of different skip list versions. These displays will include:
** Latency and Throughput Graphs
** Scalability Analysis
** Memory Usage and Contention Graphs
** Comparison Summary
* A condensed description of each algorithm used in the skip list implementations, emphasizing their unique characteristics, advantages, and potential trade-offs

## Platform Choice

We will start implementation using C++. We will be using the GHC machines to test and benchmark our implementation, and use the PSC machine for further testing on the scalability of our skip list. We feel that this platform is appropriate for our project due to their accessibility and our familiarity with them.



