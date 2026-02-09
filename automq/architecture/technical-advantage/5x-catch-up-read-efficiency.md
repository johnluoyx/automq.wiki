---
title: "5x Catch-up Read Efficiency"
description: "AutoMQ offers 5x catch-up read efficiency over Apache Kafka with cold and hot data isolation, cloud-native scalability, Kafka compatibility, and better cost efficiency."
---
Apache Kafka users have long been plagued by KAFKA-7504\[1\], a performance issue that remains unresolved to this day. When a cold read occurs in an Apache Kafka cluster, if it cannot be quickly resolved, more and more tail read operations will also be slowed down, gradually exerting a significant impact on the traffic write operations.

## Apache Kafka Cold Read Issue

<img src="/automq/architecture/technical-advantage/5x-catch-up-read-efficiency/1.png" />


Apache Kafka's read and write paths introduce two key technologies: Page Cache\[2\] and zero-copy SendFile\[3\] system call.

- The Page Cache greatly simplifies Kafka's memory management burden, which is entirely handled by the kernel. However, there is an issue where hot and cold data cannot be separated. If a service continuously performs cold reads, it will compete for memory resources with hot data, leading to a continuous decline in tail read capabilities.

- SendFile is a critical technology for Kafka's zero-copy feature, but this call occurs in Kafka's network thread pool. If SendFile needs to copy data from the disk (in a cold read scenario), it will partially block this thread pool. Since this thread pool handles Kafka requests, including write requests, the blocking behavior of SendFile will significantly impact Kafka's write operations.

## AutoMQ Cold and Hot Data Isolation Architecture

<img src="/automq/architecture/technical-advantage/5x-catch-up-read-efficiency/2.gif" />


From the very first day of its design, AutoMQ fully considered the cold and hot data isolation issue faced by asynchronous message middleware. In AutoMQ's architecture, there are three key data paths:

- Write Path: Data is persistently written into WAL storage in the form of Direct IO, without relying on Page Cache. The data is written through to WAL before returning success to the client, completely separating it from the data read path.

- Tail Read Path

- Cold Read Path

## Cold Read Performance Evaluation of AutoMQ

The following table results are derived from the actual benchmark of AutoMQ vs. Kafka ([Benchmark: AutoMQ vs. Apache Kafka▸](/automq/benchmarks/automq-vs-apache-kafka-benchmarks-and-cost)), demonstrating that under the same load and machine types, AutoMQ maintains the same level of cold read performance as Kafka without affecting write throughput and latency.


| Comparison Item<br/> | Send Latency During Cold Read<br/> | Impact on Send Traffic During Cold Read<br/> | Cold Read Efficiency<br/>(Time to Read 4TiB Data)<br/> |
| - | - | - | - |
| AutoMQ<br/> | Less than **3ms**<br/> | Read-write isolation, maintains **800 MiB/s**<br/> | 42 minutes<br/> |
| Apache Kafka<br/> | Approximately **800ms**<br/> | Mutual impact, drops to **150 MiB/s**<br/> | 215 minutes<br/> |

From the results, it can be seen that AutoMQ has no impact on send latency during cold reads, whereas Apache Kafka deteriorates to second-level latency, and write traffic continuously drops. In terms of cold read efficiency, reading 4TiB of data, AutoMQ offers a 5-fold improvement in efficiency.

## Advantages of Hot and Cold Data Isolation

After resolving performance issues related to hot and cold data isolation, AutoMQ's architecture becomes more tenant-friendly. Although AutoMQ benefits from second-level scalability, it is recommended to configure separate clusters for each business to avoid mixing workloads, thereby reducing costs. However, for businesses with very low traffic, mixing workloads within a single cluster can effectively reduce the number of clusters. AutoMQ's hot and cold data isolation feature completely addresses stability issues in multi-tenant scenarios.



Additionally, AutoMQ fully leverages the high throughput characteristics of object storage, achieving a 5-fold increase in cold read efficiency. This allows for quick data replay to meet business needs promptly.

## Reference

\[1\] Kafka Cold Read Performance Issue: https://issues.apache.org/jira/browse/KAFKA-7504

\[2\] Linux Page Cache: https://en.wikipedia.org/wiki/Page_cache

\[3\] Linux SendFile: https://man7.org/linux/man-pages/man2/sendfile.2.html



