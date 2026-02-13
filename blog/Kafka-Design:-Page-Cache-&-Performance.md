







# Overview

Apache Kafka's exceptional performance and reliability as a distributed event streaming platform are largely attributed to its intelligent use of the operating system's page cache. This core design decision enables Kafka to achieve high throughput and low latency without requiring extensive application-level caching. This blog explores how Kafka leverages the page cache, its performance implications, configuration best practices, and common challenges.

Although Kafka Page Cache brings many advantages to Kafka, it can cause serious performance issues due to Page Cache pollution when disk reads occur. If you are looking for a solution to this problem, you can read: [How AutoMQ addresses the disk read side effects in Apache Kafka](https://www.automq.com/blog/how-automq-addresses-the-disk-read-side-effects-in-apache-kafka)



![](https://image.automq.com/wiki/blog/kafka-design-page-cache-performance/1.png)



## Understanding the Page Cache in Kafka's Architecture

The page cache is a transparent buffer maintained by the operating system that keeps recently accessed file data in memory. Kafka's architecture is specifically designed to take advantage of this system feature, rather than implementing its own complex caching mechanisms.

### Zero Copy Principle

At its core, Kafka operates on the "Zero Copy" principle, which is fundamental to its performance\[8\]. This means:

1. Kafka transfers data in byte format without inspecting or modifying it

2. No data verification occurs at the cluster level

3. Data moves directly from disk to network \(or vice versa) without unnecessary copying

This approach provides significant performance improvements compared to traditional methods that involve multiple data copies between channels\[8\]. The zero-copy mechanism allows Kafka to avoid copying data into user space, reducing CPU overhead and improving throughput\[10\].

### How Kafka Utilizes the Page Cache

Kafka brokers make heavy use of the operating system's page cache to maintain performance\[11\]. When data is written to Kafka:

1. Data is written to the page cache first

2. The OS eventually flushes these pages to disk asynchronously

3. Kafka doesn't explicitly issue commands to ensure messages are persisted \(sync)

4. It relies on the OS to efficiently manage when data is written to physical storage

For reads, Kafka similarly leverages the page cache:

1. Consumer requests are served from the page cache when possible

2. The OS handles prefetching data through techniques like readahead

3. Sequential read patterns are automatically detected and optimized by the kernel

This approach differs from many databases that implement application-level caches. Kafka's reliance on the page cache is particularly effective because messaging workloads typically involve sequential reads and writes, which the Linux kernel has been optimized to handle efficiently\[10\].

## Performance Implications of Page Cache Usage

Kafka's page cache utilization directly impacts its performance metrics, particularly throughput and latency.

### Throughput Benefits

In benchmark tests, Kafka has demonstrated impressive throughput capabilities:

- Achieving 200K messages/second or 200 MB/second on appropriate hardware\[10\]

- Performance scaling with increased disk throughput \(from HDD to SSD to NVMe)\[13\]

![](https://image.automq.com/wiki/blog/kafka-design-page-cache-performance/2.png)



*Table 1: Kafka performance scaling with storage technology \(benchmark with 600M 100-byte messages)*\[13\]

### Latency Benefits

The page cache significantly reduces latency for Kafka operations:

- Reads served from the cache have consistently low latency

- When consumers keep up with producers, almost all reads come from the cache rather than disk

- End-to-end latency can be kept in the millisecond range even at high throughput\[10\]

## Configuring Systems for Optimal Page Cache Usage

To maximize Kafka's performance, proper system configuration is essential, particularly related to memory management and virtual memory behavior.

### Critical Linux Kernel Parameters

![](https://image.automq.com/wiki/blog/kafka-design-page-cache-performance/3.png)



These parameters can be set persistently by adding them to  ``` /etc/sysctl.conf ``` \[11\].

### Memory Allocation Considerations

For optimal Kafka performance:

1. **Dedicated Resources** : Run Kafka standalone on its own VM or physical server so available RAM is primarily used for page cache\[12\]

2. **JVM Heap Size** : Configure the JVM heap size appropriately

    - Too large: Reduces memory available for page cache

    - Too small: Increases garbage collection overhead

3. **Memory Mapping** : Each log segment requires index files that need memory map areas

    - Production deployments with many partitions may exceed default OS limits

    - Increase  ``` vm.max_map_count ```  accordingly\[11\]

## Common Challenges and Solutions

### Running Kafka in Kubernetes

Kubernetes environments present unique challenges for Kafka's page cache utilization:

1. **Shared Resources** : In Kubernetes, the page cache is shared between multiple applications, meaning the amount of data Kafka can cache is never guaranteed\[14\]

2. **Resource Competition** : When other applications run on the same node as Kafka, they can evict Kafka's data from the page cache

3. **Pod Isolation** : Kubernetes cgroups limit memory but don't provide isolation for page cache usage

**Solutions:** 

- Use node affinity/anti-affinity rules to isolate Kafka pods

- Consider dedicated nodes for Kafka brokers

- Implement resource limits that account for both heap and page cache needs

### Interference from Other Applications

When Kafka coexists with other disk-intensive applications, performance can degrade due to page cache competition:

1. **Cassandra Co-location Issue** : Running Cassandra alongside Kafka can increase page faults in Kafka pods even when memory resources appear available\[7\]

2. **Increased Disk I/O** : More page faults lead to more writes to disk, hampering sequential I/O benefits and potentially depleting storage burst capacity\[7\]

**Solutions:** 

- Isolate Kafka from other disk-intensive applications

- Consider application-specific tuning \(e.g., Cassandra uses  ``` fadvise ```  to optimize its page cache footprint)\[7\]

- For AWS EBS or similar volumes, monitor burst balance carefully

## Best Practices for Kafka and Page Cache

### Hardware Recommendations

1. **Storage Selection** :

    - SSDs significantly outperform HDDs for Kafka workloads

    - NVMe drives provide even greater performance benefits\[13\]

    - Higher drive throughput directly translates to higher sustainable message rates

2. **Memory Sizing** :

    - Allocate sufficient RAM for both JVM heap and page cache

    - General guideline: 32GB\+ RAM for production Kafka brokers

    - More memory allows more data to remain cached

3. **Network Configuration** :

    - Ensure network bandwidth isn't a bottleneck

    - In test environments with 10Gb NICs, storage was typically the limiting factor\[13\]

### Operational Recommendations

1. **Monitoring Page Cache Efficiency** :

    - Track cache hit ratios

    - Monitor disk I/O patterns

    - Watch for unexpected page faults

2. **Scaling Considerations** :

    - Scale horizontally when individual broker performance reaches limits

    - Add brokers when page cache pressure becomes too high

    - Consider partition reassignment to balance load across brokers

3. **Maintenance Operations** :

    - Schedule maintenance operations during low-traffic periods

    - Be aware that operations like partition reassignment can flush cache contents

    - Allow time for page cache to "warm up" after maintenance

### Swap Space Management

Despite common advice to disable swap entirely for Kafka, some research suggests that maintaining a small amount of swap can be beneficial:

- Setting  ``` vm.swappiness=1 ```  \(not 0) allows the kernel to swap out truly inactive pages

- This can free up more memory for the page cache

- Only completely unused applications or libraries get swapped, not active Kafka data\[1\]

## Alternative Approaches: Beyond Page Cache

### Redpanda's Custom Memory Management

Redpanda, a Kafka-compatible streaming platform, uses a different approach:

1. Allocates RAM specifically for the Redpanda process instead of relying on the page cache\[14\]

2. Implements hyper-efficient caching with buffers adjusted according to hardware performance\[14\]

3. Uses Direct Memory Access \(DMA) and aligns cache with the filesystem\[14\]

4. Shares cache across all open files, allowing heavily used partitions to access additional buffer space during spikes\[14\]

This approach potentially offers advantages in containerized environments where page cache behavior is less predictable.

### In-Memory Solutions

For specific use cases where extreme performance is required:

- Some specialized systems use memory-mapped files to keep latency low

- However, these require careful consideration of durability guarantees

- May require fsync\() calls to ensure data is persisted\[3\]

## Conclusion

Kafka's intelligent use of the Linux page cache is a key architectural decision that enables its high performance and efficiency. By leveraging the operating system's existing mechanisms rather than implementing complex application-level caching, Kafka achieves impressive throughput and latency characteristics while maintaining reliability.

Proper configuration of both the operating system and Kafka itself is essential to maximize the benefits of page cache usage. This includes tuning Linux kernel parameters, allocating appropriate resources, and implementing operational best practices.

As workloads grow and environments evolve, particularly with the rise of containerization, understanding Kafka's page cache utilization becomes increasingly important. Whether optimizing existing Kafka deployments or considering alternative platforms like Redpanda, knowledge of how these systems interact with memory and storage is critical for achieving optimal performance.



If you find this content helpful, you might also be interested in our product [AutoMQ](https://automq.com/). AutoMQ is a cloud-native alternative to Kafka by decoupling durability to S3 and EBS. 10x Cost-Effective. No Cross-AZ Traffic Cost. Autoscale in seconds. Single-digit ms latency. AutoMQ now is [source code available](https://github.com/AutoMQ/automq) on github. Big Companies Worldwide are Using AutoMQ. Check the following case studies to learn more:

- [Grab: Driving Efficiency with AutoMQ in DataStreaming Platform](https://www.youtube.com/watch?v=IB8sh639Rsg)

- [Palmpay Uses AutoMQ to Replace Kafka, Optimizing Costs by 50%\+](https://www.automq.com/blog/palmpay-uses-automq-to-replace-kafka)

- [AutoMQ help Geely Auto\(Fortune Global 500) solve the pain points of Kafka elasticity in the V2X scenario](https://www.automq.com/blog/automq-help-geely-auto-solve-the-pain-points-of-kafka-elasticity-in-the-v2x-scenario)

- [How Asia’s Quora Zhihu uses AutoMQ to reduce Kafka cost and maintenance complexity](https://www.automq.com/blog/how-asias-quora-zhihu-use-automq-to-reduce-kafka-cost-and-maintenance-complexity)

- [XPENG Motors Reduces Costs by 50%\+ by Replacing Kafka with AutoMQ](https://www.automq.com/blog/xpeng-motors-reduces-costs-by-50-by-replacing-kafka-with-automq)

- [Asia's GOAT, Poizon uses AutoMQ Kafka to build observability platform for massive data\(30 GB/s)](https://www.automq.com/blog/asiax27s-goat-poizon-uses-automq-kafka-to-build-a-new-generation-observability-platform-for-massive-data)

- [AutoMQ Helps CaoCao Mobility Address Kafka Scalability During Holidays](https://www.automq.com/blog/automq-helps-caocao-mobility-address-kafka-scalability-issues-during-mid-autumn-and-national-day)

- [JD.com](https://www.automq.com/blog/jdcom-automq-cubefs-trillion-scale-kafka-messaging)[ x AutoMQ x CubeFS: A Cost-Effective Journey at Trillion-Scale Kafka Messaging](https://www.automq.com/blog/jdcom-automq-cubefs-trillion-scale-kafka-messaging)

![](https://image.automq.com/wiki/blog/kafka-design-page-cache-performance/4.png)



### References:

1. [Linux Performance: Almost Always Add Swap Space](https://www.reddit.com/r/linux/comments/1huwqcj/linux_performance_almost_always_add_swap_space/)

2. [In-Memory Cache Middleware for PostgreSQL](https://www.reddit.com/r/PostgreSQL/comments/18e214o/inmemory_cache_middleware_for_pg_any/)

3. [Fsync Memory Mapped Files: Speed vs Accuracy](https://www.reddit.com/r/linuxmint/comments/18f2fyh/fsync_memory_mapped_files_speed_vs_accuracy/)

4. [Help: Realtime Searchable Table Handling Large Data](https://www.reddit.com/r/reactjs/comments/1iabq9z/help_realtime_searchable_table_handling_large/)

5. [Explain Why Kubernetes and Containers Are Better](https://www.reddit.com/r/devops/comments/112r20w/explain_why_kubernetes_and_containers_are_better/)

6. [How We've Saved 98% in Cloud Costs](https://www.reddit.com/r/programming/comments/1bvzfhr/how_weve_saved_98_in_cloud_costs_by_writing_our/)

7. [How to Manage Page Cache Resources When Running Kafka in Kubernetes](https://stackoverflow.com/questions/48609979/how-to-manage-page-cache-resources-when-running-kafka-in-kubernetes)

8. [What is the Schema Registry and Why Do You Need to Use It](https://conduktor.io/blog/what-is-the-schema-registry-and-why-do-you-need-to-use-it)

9. [The mmap Pattern](https://www.reddit.com/r/programming/comments/24fsqw/the_mmap_pattern/)

10. [Kafka Performance Guide](https://developer.confluent.io/learn/kafka-performance/)

11. [Kafka Performance Tuning Guide](https://canonical.com/data/docs/kafka/iaas/r-performance-tuning)

12. [Kafka Consumers: Reading from Disk vs Cache](https://stackoverflow.com/questions/45451542/kafka-consumers-reading-from-disk-vs-cache)

13. [Improve Apache Kafka Performance with Flash Storage](https://sg.micron.com/about/blog/company/innovations/improve-apache-kafka-performance-with-flash-storage1)

14. [What Makes Redpanda Fast](https://www.redpanda.com/blog/what-makes-redpanda-fast)

15. [Memory Usage Increases in Service While Reading](https://www.reddit.com/r/golang/comments/150ax0g/memory_usage_increases_in_service_while_reading/)

16. [Strategies for Caching and Improving Performance](https://www.reddit.com/r/softwarearchitecture/comments/v3sfs7/strategies_for_caching_and_improving_performance/)

17. [You Don't Need a Dedicated Cache Service](https://www.reddit.com/r/PostgreSQL/comments/16y4mdr/you_dont_need_a_dedicated_cache_service/)

18. [The Case for Shared Storage](https://www.reddit.com/r/apachekafka/comments/1gv4hhz/the_case_for_shared_storage/)

19. [Can You Query for All Events in a Topic Similar](https://www.reddit.com/r/apachekafka/comments/17s9cum/can_you_query_for_all_events_in_a_topic_similar/)

20. [Searching 1TB/sec: Systems Engineering Before Optimization](https://www.reddit.com/r/programming/comments/b4xfea/searching_1tbsec_systems_engineering_before/)

21. [Does Kafka Make Sense for Real Time Stock Quote](https://www.reddit.com/r/apachekafka/comments/1ah9pim/does_kafka_make_sense_for_real_time_stock_quote/)

22. [6 Event-Driven Architecture Patterns Breakdown](https://www.reddit.com/r/programming/comments/wul10d/6_eventdriven_architecture_patterns_breakdown/)

23. [Analysing up to 100k Messages per Second](https://www.reddit.com/r/aws/comments/hpqf22/analysing_up_to_100k_messages_per_second_what/)

24. [Which Protocol is More Complex to Implement](https://www.reddit.com/r/devops/comments/1eblamt/which_protocol_is_more_complex_to_implement/)

25. [Reimplemented Go Service in Rust: Throughput](https://www.reddit.com/r/rust/comments/1egfd1i/reimplemented_go_service_in_rust_throughput/)

26. [Kafka Streams: Track Website Activity Users at a Time](https://www.reddit.com/r/apachekafka/comments/uqep9a/kafka_streams_track_website_activity_users_at_a/)

27. [Dozer: The Future of Data APIs](https://www.reddit.com/r/dataengineering/comments/12db1ol/dozer_the_future_of_data_apis/)

28. [Event-Driven Architectures vs Request Response](https://www.reddit.com/r/microservices/comments/1c880z4/eventdriven_architectures_vs_request_response/)

29. [File System Design: Constant Time](https://docs.confluent.io/kafka/design/file-system-constant-time.html)

30. [Apache Kafka Best Practices](https://www.youtube.com/watch?v=Mo2ubks39Hw)

31. [Why Kafka Index Files Use Memory Mapped Files but Log Files Don't](https://stackoverflow.com/questions/48665257/why-kafka-index-files-use-memory-mapped-files-but-log-files-dont)

32. [Kafka Post-Deployment Guide](https://docs.confluent.io/platform/current/kafka/post-deployment.html)

33. [Why Kafka Has High Throughput](https://www.automq.com/blog/why-kafka-high-throughput)

34. [Redpanda vs Kafka Performance Benchmark](https://www.redpanda.com/blog/redpanda-vs-kafka-performance-benchmark)

35. [Page Cache in Kafka](https://serverfault.com/questions/1096322/page-cache-in-kafka)

36. [Kafka Design Guide](https://docs.confluent.io/platform/6.2/kafka/design.html)

37. [What Makes Kafka So Performant](https://blog.devgenius.io/what-makes-kafka-so-performant-df5dbecb7f3a)

38. [Kafka Deployment Guide](https://docs.confluent.io/platform/current/kafka/deployment.html)

39. [Kafka Consumer Important Settings: Poll and Internal Threads Behavior](https://learn.conduktor.io/kafka/kafka-consumer-important-settings-poll-and-internal-threads-behavior/)

40. [Write Caching Performance Benchmark](https://www.redpanda.com/blog/write-caching-performance-benchmark)

41. [Kafka Performance Tuning Guide](https://www.redpanda.com/guides/kafka-performance-kafka-performance-tuning)

42. [Understanding Kafka System Design](https://www.linkedin.com/pulse/understanding-kafka-system-design-diving-persistence-thatisetti-jezqc)

43. [Kafka to Fetch Data from Another Microservices](https://www.reddit.com/r/apachekafka/comments/uxbj7l/kafka_to_fetch_data_from_another_microservices/)

44. [HSR Characters Discussion](https://www.reddit.com/r/HonkaiStarRail/comments/14vgoca/out_of_all_the_characters_in_hsr_who_do_you_think/?tl=fr)

45. [Feature Complete Kafka Client Written in Go](https://www.reddit.com/r/golang/comments/lblu6m/feature_complete_kafka_client_written_in_go/)

46. [Apache Kafka log.dirs Best Practices Question](https://www.reddit.com/r/apachekafka/comments/blwv1p/apache_kafka_logdirs_best_practices_question/)

47. [Favorite and Least Favorite Java Features](https://www.reddit.com/r/java/comments/182uh7c/favorite_and_least_favorite_features_from_any/)

48. [Apache Flink Subreddit](https://www.reddit.com/r/apacheflink/)

49. [The Egregious Costs of Cloud with Kafka](https://www.reddit.com/r/dataengineering/comments/1ftw5is/the_egregious_costs_of_cloud_with_kafka/)

50. [ETL in .NET](https://www.reddit.com/r/dotnet/comments/1b56qp4/etl_in_net/)

51. [Database or Query Engine for Heavy Read](https://www.reddit.com/r/dataengineering/comments/x29lkc/database_or_query_engine_for_heavy_read/)

52. [Configuring Conduktor](https://docs.conduktor.io/desktop/miscellaneous/configuring-conduktor/)

53. [Kafka Design Guide](https://docs.confluent.io/platform/6.1/kafka/design.html)

54. [Optimizing Kafka Performance: Advanced Tuning Tips for High Throughput](https://www.codefro.com/2024/08/27/optimizing-kafka-performance-advanced-tuning-tips-for-high-throughput/)

55. [Conduktor Gateway 2.6.0 Changelog](https://docs.conduktor.io/changelog/Gateway-2.6.0/)

56. [Kafka Performance Tuning Guide](https://docs.cloudera.com/runtime/7.3.1/kafka-performance-tuning/kafka-performance-tuning.pdf)

57. [Best Practices for Gateway Cases](https://support.conduktor.io/hc/en-gb/articles/22458553229969-Best-Practices-for-Gateway-Cases)

58. [How to Clear the Cache of Your Browser](https://support.conduktor.io/hc/en-gb/articles/17660167902865-How-to-clear-the-cache-of-your-browser)

59. [Kafka Deployment Guide](https://docs.confluent.io/platform/7.0/kafka/deployment.html)

60. [Conduktor Gateway 2.1.6 Changelog](https://docs.conduktor.io/changelog/Gateway-2.1.6/)

61. [Best Practices for Right-Sizing Your Apache Kafka Clusters](https://aws.amazon.com/blogs/big-data/best-practices-for-right-sizing-your-apache-kafka-clusters-to-optimize-performance-and-cost/)

62. [Conduktor Changelog](https://docs.conduktor.io/changelog/)

63. [Java Consumer Rebalance Listener](https://learn.conduktor.io/kafka/java-consumer-rebalance-listener/)

64. [Advanced Kafka Producers](https://learn.conduktor.io/kafka/kafka-producers-advanced/)

65. [Why is Kafka So Fast?](https://www.linkedin.com/pulse/why-kafka-so-fast-aman-gupta)

66. [Choosing Replication Factor and Partitions Count](https://learn.conduktor.io/kafka/kafka-topics-choosing-the-replication-factor-and-partitions-count/)

67. [Kafka Options Explorer](https://learn.conduktor.io/kafka/kafka-options-explorer/)

68. [Consumer Incremental Rebalance and Static Group Membership](https://learn.conduktor.io/kafka/consumer-incremental-rebalance-and-static-group-membership/)

69. [Kafka KRaft Mode](https://learn.conduktor.io/kafka/kafka-kraft-mode/)

70. [Gateway Encryption Configuration](https://docs.conduktor.io/gateway/interceptors/data-security/encryption/encryption-configuration/)

71. [Conduktor Console Reference](https://docs.conduktor.io/platform/reference/resource-reference/console/)

72. [What is Your Opinion of Google?](https://www.reddit.com/r/linux/comments/3al6rz/serious_what_is_your_opinion_of_google/)

73. [Apache Kafka Important Designs](https://blog.det.life/apache-kafka-important-designs-2a0e6aa6c5bf)

74. [Kafka Streams Memory Management](https://kafka.apache.org/22/documentation/streams/developer-guide/memory-mgmt.html)

75. [Kafka Performance Optimization](https://cloud.tencent.com/developer/article/1807349)

76. [Do You Skip the Service Layer?](https://www.reddit.com/r/golang/comments/1e7fc7b/do_you_skip_the_service_layer/)

77. [Specific Cache Problem in Rails](https://www.reddit.com/r/rails/comments/4sby0y/i_have_a_very_specific_cache_problem_to_solve_and/)

78. [How to Handle Event State in Event-Driven Architecture](https://www.reddit.com/r/ExperiencedDevs/comments/13elij1/event_driven_architects_how_to_handle_event_state/)

79. [When Should You Not Use Kafka?](https://www.reddit.com/r/apachekafka/comments/kt6xsn/in_what_casesscenarios_should_you_not_use_kafka/)

80. [Tuning Kafka for High Performance and Scalability](https://www.linkedin.com/pulse/tuning-kafka-high-performance-scalability-mostafa-ghadimi)

81. [Kafka on Kubernetes: Deploy Best Practices](https://www.automq.com/blog/kafka-on-kubernetes-deploy-best-practices)

82. [Gain Visibility into Your Amazon MSK Cluster with Conduktor](https://aws.amazon.com/blogs/big-data/gain-visibility-into-your-amazon-msk-cluster-by-deploying-the-conduktor-platform/)

83. [Top 5 Tips for Building Robust Kafka Applications](https://conduktor.io/blog/top-5-tips-to-build-more-robust-and-performant-kafka-applications)

84. [Kafka Security Manager](https://github.com/conduktor/kafka-security-manager)

85. [Conduktor Metric Reference](https://docs.conduktor.io/platform/reference/metric-reference/)

86. [Does Kafka Lose Messages?](https://www.reddit.com/r/apachekafka/comments/kxqvc0/does_kafka_lose_messages_even_when_it_is_used/)

87. [Sled: A Modern Embedded Database](https://www.reddit.com/r/rust/comments/78x425/sled_a_modern_embedded_database/)

88. [Rustaceans Q&A - 13/2023](https://www.reddit.com/r/rust/comments/123efep/hey_rustaceans_got_a_question_ask_here_132023/)

89. [Rustaceans Q&A - 16/2023](https://www.reddit.com/r/rust/comments/12p5xh4/hey_rustaceans_got_a_question_ask_here_162023/)

90. [Does mmap Directly Access the Page Cache?](https://stackoverflow.com/questions/46190787/does-mmap-directly-access-the-page-cache-or-a-copy-of-the-page-cache)

91. [Tuning Default mmap Advice in Apache Pinot](https://docs.pinot.apache.org/operators/operating-pinot/tuning/tuning-default-mmap-advice)

92. [Understanding mmap and Page Cache in Kafka](https://guosmilesmile.github.io/2020/02/11/kafka%E4%B8%AD%E4%BD%BF%E7%94%A8%E7%9A%84mmap%E5%92%8Cpage-cache/)

93. [How AutoMQ Addresses Disk Read Side Effects in Kafka](https://www.automq.com/blog/how-automq-addresses-the-disk-read-side-effects-in-apache-kafka)


