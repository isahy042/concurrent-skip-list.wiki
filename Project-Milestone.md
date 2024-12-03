## Work Completed So Far 

Our project aims to experiment with the skip-list data structure and examine the performance
of different levels of synchronization granularity in a concurrent setting. As
it stands, we have completed the research portion of our project and have begun
implementation. Moreover, we have a good understanding of the procedures with which
we will follow in order to measure the performance of the coarse-grained, fine-grained,
and lock-free skip-lists in a concurrent setting. More specifically, we are
devising a testing platform with which concurrent requests are made to the data
structure with which we will measure scalability across threads and input size and
perhaps cache performance if we deem it relevant to the task.

With regards to implementation, we have successfully implemented a sequential skip-list with
which we can base our implementations from. Moreover, we have finished the
implementation of a coarse-grained skip list and an implementation of a
fine-grained skip-list is almost complete.

## Progress & Updated Schedule

With respect to our established timeline, we are slightly behind schedule mainly with respect
to the implementation of the lock-free skip-list. This divergence from our schedule
is mainly due to Thanksgiving Break and optimistic scheduling on our part;
however, we foresee no issues with regards to presenting all originally planned
deliverables by our poster session. Our updated schedule is as follows

| **Week**  | **Dates**        | **Tasks**                                                                 | **Members**        | **Status**        |
|-----------|------------------|---------------------------------------------------------------------------|--------------------|-------------------|
| **Week 1**| Nov 11 - 13  | - Research Topic   | Isa & Raghu| Done|
|| Nov 11 - 13   | - Project Proposal | Isa |Done|
|| Nov 14 - 17   | - Data structure simulation Script and Code    | Isa |Done|
|| Nov 14 - 17   | - Implement Linear Skip List    | Isa |Done|
| **Week 2**| Nov 18 - 24      | - Data structure simulation correctness verification | Raghu |Done|
|| Nov 18 - 24      | - Implement Coarse-Grained Lock Skip List  | Isa |Done|
| **Week 3**| Nov 25 - Dec 1   | - Project Milestone Report | Raghu|Done|
|**Week 4** | Dec 2 - 5   | - Implement Lock-Free Skip List | Isa & Raghu |In Progress|
|| Dec 2 - 5      | - Implement Fine-Grained Lock Skip List  | Raghu |In Progress|
|| Dec 2 - 5  | - Benchmarking Script |Isa ||
|| Dec 6 - 8        | - Benchmarking and Performance Analysis |Isa & Raghu||
|**Week 5**| Dec 9 - 13        | - Poster |Isa & Raghu||
| | Dec 9 - 15       | - Final Project Report |Isa & Raghu||

## Goals & Deliverables Progress

### Goals

Plan to Achieve
* Implement three versions of the parallelized skip list: coarse-grained lock, fine-grained lock, and lock-free.
* Develop scripts to test the performance and verify the correctness of the skip list implementations.

All plan to achieve goals will be completed.

Hope to Achieve
* Implement an additional version of a parallelized skip list, and benchmark its performance against the other three. 
  * Potentially based on one of the unused related publications detailing fine-grained lock skip list implementations
* Benchmark our implementations against other C++ libraries that offer similar concurrent data structure solutions to gain a comparative performance perspective.

We will potentially have time to complete one of the hope to achieve goals


### Deliverables

We are ontrack for all the deliverables.

In the poster
session, we first aim to provide graphics that illustrate the Skip List data structure.
Given its unique structure, we aim to provide illustrations that explain the
overall structure as well as its associated procedures such as insertion and
deletion. We will also provide some motivation for the significance of our
investigation.

Next, we plan
to describe at a high-level how we implemented the various synchronization
granularities along with various considerations that were made throughout the
development process.

Lastly, we will
provide graphs that illustrate our experimental results. These graphs will be
the most important portion of our poster session as they will reveal the
scalability of the different Skip List implementations and the significance of
our findings.

## Concerns

Overall, there
are no major concerns with regards to the progress of our project. We are
confident that we will be able to complete all originally planned implementations
and analyses by the poster session and successfully complete our final report
by the assigned date. One mild concern is the complexity of the lock-free Skip
List. After looking at various sources online, it appears the implementation
may be a little tricky, however we have the time and resources to unblock
ourselves and make forward progress swiftly.