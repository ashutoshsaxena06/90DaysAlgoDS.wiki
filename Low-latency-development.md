# Low Latency Concepts in Java

## 1. Basic Concepts

### 1.1 Understanding Low Latency
- **Definition of Low Latency**
  - Importance in real-time applications.
- **Latency Measurement and Metrics**
  - Key metrics (e.g., round-trip time, throughput).
  - Tools for measuring latency.

### 1.2 Java Memory Model and Garbage Collection
- **Java Memory Model**
  - Overview of memory areas (heap, stack).
- **Garbage Collection Basics**
  - Types of garbage collectors (e.g., Serial, Parallel).
  - Impact of GC pauses on performance.

### 1.3 Data Structures for Low Latency
- **Choosing the Right Data Structures**
  - Comparison of ArrayList, LinkedList, HashMap.
- **Immutable Objects**
  - Benefits of immutability.
- **Concurrent Collections**
  - Overview of `java.util.concurrent` collections.

### 1.4 Concurrency Basics
- **Thread Management**
  - Creating and managing threads.
- **Synchronization Techniques**
  - Synchronized blocks vs. Locks.
- **Thread Pooling**
  - Using `ExecutorService` for task management.

## 2. Advanced Concepts

### 2.1 Advanced Garbage Collection Techniques
- **Garbage Collection Algorithms**
  - In-depth look at G1 and ZGC.
- **Tuning Garbage Collection**
  - JVM flags for GC tuning.
- **Impact of GC on Performance**
  - Understanding pause times.

### 2.2 Java NIO and Asynchronous I/O
- **Introduction to Java NIO**
  - Overview of NIO vs. traditional I/O.
- **Non-Blocking I/O Operations**
  - Implementing non-blocking sockets.
- **Asynchronous Programming**
  - Using CompletableFuture.

### 2.3 Network Programming for Low Latency
- **Socket Programming Basics**
  - Creating TCP and UDP sockets.
- **Optimizing Network Communication**
  - Techniques for reducing latency.
- **Real-Time Communication**
  - Implementing low-latency messaging systems.

### 2.4 Profiling and Benchmarking
- **Profiling Java Applications**
  - Tools for profiling.
- **Benchmarking Techniques**
  - Using JMH for microbenchmarking.
- **Latency Reduction Techniques**
  - Analyzing and optimizing critical code paths.

## Continuous Learning
- **Join Communities**: Engage in performance-focused forums.
- **Stay Updated**: Follow relevant blogs and conferences on Java performance.

Resources :
- Books - [Java Concurrency in Practice](https://github.com/ashutoshsaxena06/90DaysAlgoDS/blob/main/Ebooks/Java%20Concurrency%20in%20Practice.pdf)

* https://epickrram.blogspot.com/2015/09/reducing-system-jitter.html
* https://epickrram.blogspot.com/2015/11/reducing-system-jitter-part-2.html
* https://epickrram.blogspot.com/2015/07/seek-write-vs-pwrite.html
* https://shipilev.net/jvm/anatomy-quarks/
* https://github.com/real-logic/aeron (read about architecture and drivers of this architecture)
* https://mechanical-sympathy.blogspot.com/2011/07/memory-barriersfences.html (Martin Thompson is king in the topic)
* https://blog.allegro.tech/2024/03/kafka-performance-analysis.html
* https://github.com/async-profiler/async-profiler (tracing is key to finding bottlenecks)
* https://github.com/OpenHFT/Chronicle-Queue
* http://blog.ragozin.info/2011/06/understanding-gc-pauses-in-jvm-hotspots.html
* http://psy-lob-saw.blogspot.com/2014/10/the-jvm-write-barrier-card-marking.html (this one is pretty crazy)
* https://questdb.io/blog/billion-row-challenge-step-by-step/
* https://blog.vanillajava.blog/
* https://blog.vanillajava.blog/ (one of the guys behind OpenHFT. Especially his posts from 5-10 years ago. Methodology for benchmarking hft systems)
* https://java-performance.info/blog/ (historically good posts benchmarking high-performance collections)
* https://github.com/paritytrading  (collection of open-source FIX, SoupTCP, and exchange implementations)
* https://blog.janestreet.com/how-to-build-an-exchange/ (How most exchanges were/are built since INET came around)
* https://medium.com/@bless2k/low-latenc* y-java-part-i-f3c29b9f5bed
* https://stratoflow.com/low-latency-java-applications/
