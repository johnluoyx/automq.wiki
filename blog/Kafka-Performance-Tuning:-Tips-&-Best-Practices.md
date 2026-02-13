







## Overview

Performance tuning in Apache Kafka involves optimizing various components to achieve efficient operation and maximize throughput while maintaining acceptable latency. This report examines key performance tuning strategies based on authoritative sources to help you optimize your Kafka deployment for high performance and reliability.

## Understanding Kafka Performance Fundamentals

Kafka's performance is primarily measured through two critical metrics: throughput and latency. Kafka latency measures how long it takes for Kafka to fetch or pull a single message, while throughput measures how many messages Kafka can process in a given period\[7\]. Achieving optimal performance requires carefully balancing these often competing objectives.

Performance tuning in Kafka encompasses multiple layers, from broker configurations to client-side settings, hardware specifications, and operating system parameters. According to Instaclustr, "Successful Kafka performance tuning requires a deep understanding of Kafka's internal mechanisms and how different components interact"\[13\]. This holistic approach ensures that all aspects of the Kafka ecosystem are optimized for peak performance.

![](https://image.automq.com/wiki/blog/apache-kafka-performance-tuning-tips-best-practices/1.png)



## Key Performance Metrics

Monitoring appropriate metrics is essential for identifying bottlenecks and opportunities for optimization. The most important metrics fall into several categories\[11\]:

**Broker Metrics** : Network throughput, disk I/O rates, request latency, CPU utilization, memory usage, and under-replicated partitions provide insights into broker health and performance limitations.

**Producer Metrics** : Production rate, request latency, acknowledgment latency, error rates, and retry rates help identify issues in data production and transmission.

**Consumer Metrics** : Consumer lag, fetch rates, fetch latency, commit latency, and rebalance frequency highlight problems in data consumption and processing.

**System Metrics** : Underlying system metrics such as CPU load, memory usage, disk I/O, network bandwidth, and JVM metrics \(garbage collection times, heap memory usage) affect overall Kafka performance.

## Component-Level Optimization

### Broker Tuning Strategies

Brokers form the backbone of a Kafka cluster, making their optimization crucial for overall system performance. The following configurations significantly impact broker performance:

### Thread and Socket Configuration

The number of network and I/O threads directly affects how efficiently brokers can handle incoming connections and disk operations. Instaclustr recommends adjusting  ``` num.network.threads ```  and  ``` num.io.threads ```  based on your hardware capabilities\[13\]. For systems with more CPU cores, increasing these values can enhance network and I/O operations, respectively.

Socket buffer sizes should be tuned to match network interface card \(NIC) buffer sizes. The  ``` socket.send.buffer.bytes ```  and  ``` socket.receive.buffer.bytes ```  settings can significantly improve data transfer rates when properly configured\[13\].

### Log Segment Management

Segments are the fundamental units in which Kafka stores log files. The  ``` log.segment.bytes ```  configuration defines the size of a single log segment. Instaclustr notes that "a larger segment size means the Kafka broker creates fewer segments, reducing the required file descriptors and handles. However, a larger segment may also increase the time to clean up old messages"\[13\].

For log compaction, which can dramatically reduce streams restoration time but may affect performance, Reddit discussions highlight the importance of tuning the  ``` log.cleaner ```  parameters. Specifically, throttling I/O with  ``` log.cleaner.io.max.bytes.per.second ```  can help balance compaction benefits with performance concerns\[1\].

### Partition and Replication Settings

The number of partitions per broker influences throughput and resource utilization. While higher partition counts enable more parallelism, they also create additional overhead. Finding the right balance is essential for optimizing broker performance.

Similarly, replication factor affects data durability and availability but impacts resource usage. Instaclustr recommends setting the  ``` min.insync.replicas ```  parameter appropriately "to ensure a minimum number of replicas are in sync before acknowledging writes"\[13\].

## Producer Optimization

Kafka producers are responsible for sending messages to the Kafka cluster. Their configuration significantly impacts overall system throughput and latency.



*Kafka end-to-end latency* is the time between an application publishing a record via *KafkaProducer.send\()* and consuming that record via *KafkaConsumer.poll\()*. A Kafka record goes through several distinct phases:

1. Produce Time - The duration from when an application calls *KafkaProducer.send\()* until the record reaches the topic partition's leader broker.

2. Publish Time - The duration from when Kafka's internal Producer sends a batch of messages to the broker until those messages are appended to the leader's replica log.

3. Commit Time - The duration needed for Kafka to replicate messages across all in-sync replicas.

4. Catch-up Time - When a message is committed and the Consumer lags N messages behind, this is the time needed for the Consumer to process those N messages.

5. Fetch Time - The duration needed for the Kafka Consumer to retrieve messages from the leader broker.



![](https://image.automq.com/wiki/blog/apache-kafka-performance-tuning-tips-best-practices/2.png)



### Batching and Linger Time

Batching multiple messages together before sending them to Kafka brokers reduces overhead and improves throughput. The  ``` batch.size ```  parameter defines the maximum batch size in bytes, while  ``` linger.ms ```  specifies how long the producer waits to accumulate messages before sending a batch.

Increasing the batch size leads to higher throughput but may also increase latency as the producer waits to accumulate enough messages to fill the batch\[7\]. A Confluent Developer tutorial emphasizes testing different combinations of these parameters to find the optimal settings for specific workloads\[12\].

*max.inflight.requests.per.connection* - Controls the number of message batches a Producer can send without receiving responses. A higher value improves throughput but increases memory usage.



![](https://image.automq.com/wiki/blog/apache-kafka-performance-tuning-tips-best-practices/3.png)



### Compression

Enabling compression reduces network bandwidth and storage requirements, potentially leading to increased throughput. The  ``` compression.type ```  parameter determines which algorithm to use:

![](https://image.automq.com/wiki/blog/apache-kafka-performance-tuning-tips-best-practices/4.png)



Choosing a compression algorithm that best balances resource usage and bandwidth savings for your specific use case is crucial\[7\].

### Asynchronous Production

Conduktor strongly recommends using asynchronous message production: "Using asynchronous is *extremely* recommended to improve throughput and performance significantly. By sending messages asynchronously, the producer can continue processing additional messages without waiting for each individual send\() operation to complete"\[15\].

## Consumer Tuning

Optimizing Kafka consumers is essential for achieving low latency and high throughput in data consumption and processing.

### Fetch Configuration

The fetch size directly impacts how many messages a consumer retrieves from brokers in a single request. Strimzi notes that the  ``` fetch.min.bytes ```  parameter "defines the minimum amount of data, in bytes, that the broker should return for a fetch request"\[8\].

Increasing this value leads to fewer fetch requests, reducing network communication overhead. However, it may also increase latency as the consumer waits for enough messages to accumulate. Balancing these trade-offs is crucial for optimal performance.

### Consumer Group Rebalancing

Consumer group rebalancing occurs when consumers join or leave a group, or when partitions are reassigned. Frequent rebalancing can disrupt processing and affect performance.

The  ``` session.timeout.ms ```  parameter defines how long a consumer can be idle before triggering a rebalance. The  ``` heartbeat.interval.ms ```  setting determines how often consumers send heartbeats to the group coordinator\[7\].

Properly configuring these parameters helps minimize unnecessary rebalances while ensuring failed consumers are detected promptly. As noted in a Reddit discussion, "You don't really have to worry about cluster rebalance events. The kafka libraries and brokers should handle that automatically"\[2\].

### Parallel Consumption

For topics with multiple partitions, using an appropriate number of consumers can significantly improve throughput. As highlighted in a Reddit thread, "If your topic has 10 partitions you can run anywhere from 1 to 10 consumers at the same time. If you run 1 consumer it will read from all 10 partitions. If you run 2 consumers each will read from 5 partitions"\[2\].

This principle allows for horizontal scaling of consumption capacity, but requires careful configuration to avoid over-allocation of resources.



## Kafka - Producer Consumer Optimization Axes

We can visualize this understanding by creating a Kafka Producer-Consumer axis diagram that illustrates key configurations and their impact on application performance.

![](https://image.automq.com/wiki/blog/apache-kafka-performance-tuning-tips-best-practices/5.png)



## Infrastructure Optimization

### Topic and Partition Strategies

Effective partitioning is critical for performance and scalability in Kafka.

### Partition Count Considerations

Conduktor warns about the dangers of incorrect partition counts: "Avoiding too many or too few partitions" is crucial for performance\[15\]. Too few partitions limit parallelism and throughput, while too many increase broker overhead and can lead to resource contention.

When increased throughput is needed, increasing the number of partitions in a Kafka topic improves low-latency message delivery by increasing the parallelism of message processing\[10\]. However, this must be balanced against the additional resource requirements.

### Partition Key Selection

Proper partition key selection ensures even distribution of messages across partitions. A Reddit discussion highlighted an issue where using string keys caused "excessive increase in resource usage"\[5\]. The resolution involved adjusting the  ``` linger.ms ```  and  ``` batch.size ```  parameters to optimize batching behavior.

For real-time applications with high message volumes, the partitioning strategy significantly impacts performance. In a case involving streaming Postgres changes to Kafka, the implementation specifically noted, "We have full support for Kafka partitioning. By default, we set the partition key to the source row's primary key"\[4\], ensuring related messages are processed in the correct order.

## Hardware and System Configuration

### Storage Considerations

Reddit discussions highlight the performance difference between SSDs and HDDs for Kafka: "I suspect compaction would run way better with SSDs but I cannot find any documents supporting this"\[1\]. Instaclustr confirms this, recommending SSDs for Kafka storage "due to their high I/O throughput and low latency"\[13\].

An expert from Instaclustr advises: "Kafka benefits from fast disk I/O, so it's critical to use SSDs over HDDs and to avoid sharing Kafka's disks with other applications. Ensure you monitor disk usage and use dedicated disks for Kafka's partitions"\[13\].

### Scaling Strategies

Aiven documentation outlines two primary scaling approaches for Kafka clusters\[9\]:

**Vertical Scaling** : Replacing existing brokers with higher capacity nodes while maintaining the same number of brokers. This is appropriate when application constraints prevent increasing partition or topic counts.

**Horizontal Scaling** : Adding more brokers to distribute the load. This approach shares the work across more nodes, improving overall cluster capacity and fault tolerance.

Aiven recommends "a minimum of 6 cluster nodes to avoid situations when a failure in a single cluster node causes a sharp increase in load for the remaining nodes"\[9\].

### TLS Performance Considerations

Enabling TLS for security can impact performance. Jack Vanlightly's comparative analysis revealed that "With TLS, Redpanda could only manage 850 MB/s with 50 producers, where as Kafka comfortably managed the target 1000 MB/s"\[16\]. This highlights the importance of considering security overhead when planning for performance requirements.

## System-Level Optimization

### Operating System Tuning

File system optimization, network settings, and kernel parameters should be tuned for Kafka workloads. Key areas include "file system tuning, network settings, and kernel parameters"\[7\].

### JVM Garbage Collection

An expert from Instaclustr provides specific recommendations for JVM garbage collection settings\[13\]:

- For high throughput: Use Parallel GC \(-XX:\+UseParallelGC)

- For low latency: Choose G1GC \(-XX:\+UseG1GC)

- For minimal pauses: Try ZGC or Shenandoah

- Avoid CMS, as it is deprecated

## Common Performance Issues and Solutions

Several common issues can impact Kafka performance. Understanding these problems and their solutions can help maintain optimal operation.

### Producer Count Impact

Jack Vanlightly's benchmarking revealed that "By simply changing the producer and consumer count from 4 to 50, Redpanda performance drops significantly"\[16\]. This highlights how client scaling can unexpectedly impact performance, requiring careful testing with realistic workloads.

### Handling Large Data Volumes

For applications managing large data volumes, optimizing for real-time processing presents challenges. A Reddit discussion about handling \>40,000 rows in a real-time searchable table using Kafka revealed the importance of properly configuring the entire pipeline, from producers through Kafka to consumers and the application layer\[6\].

### Log Compaction Performance

Log compaction can dramatically reduce streams restoration time but may impact performance, especially with HDDs. A Reddit discussion noted significant parallel I/O issues with compaction on SATA disks. Tuning  ``` log.cleaner.io.max.bytes.per.second ```  was suggested as a solution to throttle I/O and reduce impact\[1\].

## Conclusion

Kafka performance tuning is a multifaceted process requiring careful consideration of brokers, producers, consumers, topics, hardware, and operating system components. The optimal configuration depends on specific use cases, data volumes, and performance requirements.

Key recommendations include:

1. Monitor critical metrics to identify bottlenecks and opportunities for optimization

2. Tune broker configurations based on hardware capabilities and workload characteristics

3. Optimize producer settings to balance throughput and latency

4. Configure consumers to efficiently process messages without unnecessary overhead

5. Design an appropriate partition strategy for your specific workload

6. Select hardware that meets your performance requirements, particularly storage

7. Consider both vertical and horizontal scaling approaches based on application constraints

8. Optimize operating system and JVM settings for Kafka workloads

Remember that performance tuning is an iterative process. As workloads evolve, continuous monitoring and adjustment are necessary to maintain optimal performance. By following these best practices, you can achieve a high-performance Kafka deployment that meets your specific requirements for throughput, latency, and reliability.



If you find this content helpful, you might also be interested in our product [AutoMQ](https://automq.com/). AutoMQ is a cloud-native alternative to Kafka by decoupling durability to S3 and EBS. 10x Cost-Effective. No Cross-AZ Traffic Cost. Autoscale in seconds. Single-digit ms latency. AutoMQ now is [source code available](https://github.com/AutoMQ/automq) on github. Big Companies Worldwide are Using AutoMQ. Check the following case studies to learn more:

- [Grab: Driving Efficiency with AutoMQ in DataStreaming Platform](https://www.youtube.com/watch?v=IB8sh639Rsg)

- [Palmpay Uses AutoMQ to Replace Kafka, Optimizing Costs by 50%\+](https://www.automq.com/blog/palmpay-uses-automq-to-replace-kafka)

- [AutoMQ help Geely Auto\(Fortune Global 500) solve the pain points of Kafka elasticity in the V2X scenario](https://www.automq.com/blog/automq-help-geely-auto-solve-the-pain-points-of-kafka-elasticity-in-the-v2x-scenario)

- [How Asia’s Quora Zhihu uses AutoMQ to reduce Kafka cost and maintenance complexity](https://www.automq.com/blog/how-asias-quora-zhihu-use-automq-to-reduce-kafka-cost-and-maintenance-complexity)

- [XPENG Motors Reduces Costs by 50%\+ by Replacing Kafka with AutoMQ](https://www.automq.com/blog/xpeng-motors-reduces-costs-by-50-by-replacing-kafka-with-automq)

- [Asia's GOAT, Poizon uses AutoMQ Kafka to build observability platform for massive data\(30 GB/s)](https://www.automq.com/blog/asiax27s-goat-poizon-uses-automq-kafka-to-build-a-new-generation-observability-platform-for-massive-data)

- [AutoMQ Helps CaoCao Mobility Address Kafka Scalability During Holidays](https://www.automq.com/blog/automq-helps-caocao-mobility-address-kafka-scalability-issues-during-mid-autumn-and-national-day)

- [JD.com](https://www.automq.com/blog/jdcom-automq-cubefs-trillion-scale-kafka-messaging)[ x AutoMQ x CubeFS: A Cost-Effective Journey at Trillion-Scale Kafka Messaging](https://www.automq.com/blog/jdcom-automq-cubefs-trillion-scale-kafka-messaging)

![](https://image.automq.com/wiki/blog/apache-kafka-performance-tuning-tips-best-practices/6.png)



### References:

1. [Kafka Log Compaction Performance](https://www.reddit.com/r/apachekafka/comments/ih9qn9/kafka_log_compaction_performance/)

2. [Need Help in Deciding Correct Approach with Kafka](https://www.reddit.com/r/apachekafka/comments/qnjjda/need_help_in_deciding_correct_approach_with/)

3. [Solutions for Event-based Communication Between Services](https://www.reddit.com/r/ExperiencedDevs/comments/17lwdbk/solutions_for_eventbased_communication_between/)

4. [Stream Postgres Changes to Kafka in Realtime](https://www.reddit.com/r/apachekafka/comments/1hba140/stream_postgres_changes_to_kafka_in_realtime/)

5. [Using a String Key in Messages: Excessive Increase](https://www.reddit.com/r/apachekafka/comments/137gpeg/using_a_string_key_in_messages_excessive_increase/)

6. [Help: Realtime Searchable Table Handling Large Data](https://www.reddit.com/r/reactjs/comments/1iabq9z/help_realtime_searchable_table_handling_large/)

7. [Kafka Performance & Performance Tuning Guide](https://www.redpanda.com/guides/kafka-performance-kafka-performance-tuning)

8. [Consumer Tuning](https://strimzi.io/blog/2021/01/07/consumer-tuning/)

9. [Horizontal & Vertical Scaling](https://aiven.io/docs/products/kafka/concepts/horizontal-vertical-scaling)

10. [Kafka Performance & Latency Guide](https://www.redpanda.com/guides/kafka-performance-kafka-latency)

11. [Kafka Use Cases & Metrics Guide](https://www.redpanda.com/guides/kafka-use-cases-metrics)

12. [Producer Hands-on Architecture Course](https://developer.confluent.io/courses/architecture/producer-hands-on/)

13. [7 Critical Best Practices for Kafka Performance](https://www.instaclustr.com/education/kafka-performance-7-critical-best-practices/)

14. [Optimizing Kafka Performance: Advanced Tuning Tips for High Throughput](https://www.codefro.com/2024/08/27/optimizing-kafka-performance-advanced-tuning-tips-for-high-throughput/)

15. [Top 5 Tips to Build More Robust and Performant Kafka Applications](https://conduktor.io/blog/top-5-tips-to-build-more-robust-and-performant-kafka-applications)

16. [Kafka vs Redpanda Performance Part 1: 4 vs 50 Producers](https://jack-vanlightly.com/analyses/2023/5/15/kafka-vs-redpanda-performance-part-1-4-vs-50-producers)

17. [Kafka Performance & Optimization Guide](https://www.redpanda.com/guides/kafka-performance-kafka-optimization)

18. [Confluent Video Resource](https://videos.confluent.io/watch/US97FzPBarbN6pwQrxRqjg)

19. [Confluent Video Resource](https://videos.confluent.io/watch/ej4SE3Vc5KqqPi7Dris4Vs)

20. [DCOS Kafka Performance](https://github.com/ably77/DCOS-Kafka-Performance)

21. [Searching in Large Kafka Topic](https://www.reddit.com/r/apachekafka/comments/1fh8yn7/searching_in_large_kafka_topic/)

22. [In What Cases/Scenarios Should You Not Use Kafka?](https://www.reddit.com/r/apachekafka/comments/kt6xsn/in_what_casesscenarios_should_you_not_use_kafka/)

23. [Tuning Elastic Stack Index Performance on Heavy Load](https://www.reddit.com/r/elasticsearch/comments/1is6gv6/tuning_elastic_stack_index_performance_on_heavy/)

24. [Scaling Down Kafka](https://www.reddit.com/r/apachekafka/comments/15ngovx/scaling_down_kafka/)

25. [Want to Create 100k Topics on AWS MSK](https://www.reddit.com/r/apachekafka/comments/1amxm1l/want_to_create_100k_topics_on_aws_msk/)

26. [Does Kafka Make Sense for Real-time Stock Quote?](https://www.reddit.com/r/apachekafka/comments/1ah9pim/does_kafka_make_sense_for_real_time_stock_quote/)

27. [Questions on MSK Configurations](https://www.reddit.com/r/apachekafka/comments/kwvne1/questions_on_msk_configurations/)

28. [Best Way to Optimize a Streaming Pipeline](https://www.reddit.com/r/dataengineering/comments/zqia5w/best_way_to_optimize_a_streaming_pipeline/)

29. [Apache Kafka Logdirs Best Practices Question](https://www.reddit.com/r/apachekafka/comments/blwv1p/apache_kafka_logdirs_best_practices_question/)

30. [My DOT Characters Feel Weak and I Don't Know What to Do](https://www.reddit.com/r/KafkaMains/comments/1e3prg2/my_dot_characters_feel_weak_and_i_dont_know_what/)

31. [Kafka Transactions Impact on Throughput of High Performance Apps](https://www.reddit.com/r/apachekafka/comments/1avmuc6/kafka_transactions_impact_on_throughput_of_high/)

32. [Experience with Elasticsearch Sink Connector](https://www.reddit.com/r/apachekafka/comments/qtot46/experience_with_elasticsearch_sink_connector/)

33. [Updating Clients is Painful: Any Tips or Tricks?](https://www.reddit.com/r/apachekafka/comments/1fbgw0g/updating_clients_is_painful_any_tips_or_tricks/)

34. [Apache Kafka vs Fluvio Benchmarks](https://www.reddit.com/r/rust/comments/1invl4e/apache_kafka_vs_fluvio_benchmarks/)

35. [Broker Tuning](https://strimzi.io/blog/2021/06/08/broker-tuning/)

36. [Troubleshooting Common Kafka Conundrums](https://lumigo.io/blog/troubleshooting-common-kafka-conundrums/)

37. [Kafka Logging Guide](https://www.groundcover.com/blog/kafka-logging)

38. [Kafka vs Redpanda Performance: Do the Claims Add Up?](https://jack-vanlightly.com/blog/2023/5/15/kafka-vs-redpanda-performance-do-the-claims-add-up)

39. [Common Kafka Performance Issues and How to Fix Them](https://www.meshiq.com/common-kafka-performance-issues-and-how-to-fix-them/)

40. [Learn Kafka Performance](https://developer.confluent.io/learn/kafka-performance/)

41. [Red Hat Streams for Apache Kafka: Configuration Tuning](https://docs.redhat.com/en/documentation/red_hat_streams_for_apache_kafka/2.6/html/kafka_configuration_tuning/con-broker-config-properties-str)

42. [Troubleshooting Kafka Clusters: Common Problems and Solutions](https://www.meshiq.com/troubleshooting-kafka-clusters-common-problems-and-solutions/)

43. [Optimizing Your Apache Kafka Deployment](https://www.confluent.io/resources/white-paper/optimizing-your-apache-kafka-deployment/)

44. [Beyond Limits: Produce Large Records Without Undermining Apache Kafka](https://conduktor.io/blog/beyond-limits-produce-large-records-without-undermining-apache-kafka)

45. [Redpanda vs Kafka: Simplifying High Performance Stream Processing](https://risingwave.com/blog/redpanda-vs-kafka-simplifying-high-performance-stream-processing/)

46. [How Are You Using Kafka?](https://www.reddit.com/r/dotnet/comments/qgvlxd/how_are_you_using_kafka/)

47. [Cloud-native Kafka Blog Series](https://www.reddit.com/r/apachekafka/comments/owhabb/cloudnative_kafka_blog_series/)

48. [Apache Kafka Subreddit](https://www.reddit.com/r/apachekafka/)

49. [Looking for Reviews on MSK in Production](https://www.reddit.com/r/aws/comments/oof5aw/looking_for_reviews_on_msk_in_production/)

50. [What Are All Prerequisites to Learn Kafka?](https://www.reddit.com/r/apachekafka/comments/1f9m1xh/what_are_all_prerequisites_to_learn_kafka/)

51. [Kafka Self Deployment vs Confluent](https://www.reddit.com/r/apachekafka/comments/ym0o0b/kafka_self_deployment_vs_confluent/)

52. [The Egregious Costs of Cloud with Kafka](https://www.reddit.com/r/dataengineering/comments/1ftw5is/the_egregious_costs_of_cloud_with_kafka/)

53. [Questions Surrounding Kafka as a Service](https://www.reddit.com/r/ExperiencedDevs/comments/pzbtu1/i_have_some_questions_surrounding_kafka_as_a/)

54. [Realistically How Long Does It Take to Get Kafka?](https://www.reddit.com/r/apachekafka/comments/v367ib/realistically_how_long_does_it_take_to_get_kafka/)

55. [What Big Problems with Apache Kafka Do You Have?](https://www.reddit.com/r/apachekafka/comments/spbj8r/what_big_problems_with_apache_kafka_do_you_have/)

56. [Confluent Local Kafka Start Doesn't Work](https://www.reddit.com/r/apachekafka/comments/1aphde9/confluent_local_kafka_start_doesnt_work/)

57. [Apache Kafka Hot Posts](https://www.reddit.com/r/apachekafka/hot/)

58. [Tuning Kafka for Maximum Performance](https://www.linkedin.com/pulse/tuning-kafka-maximum-performance-maria-hatfield-phd)

59. [Powering Real-time Analytics with Confluent Kafka and OneHouse](https://www.onehouse.ai/blog/powering-real-time-analytics-with-confluent-kafka-and-onehouse?830fc854_page=2)

60. [Apache Kafka Documentation](https://kafka.apache.org/documentation/)

61. [Kafka Performance Tuning Repository](https://github.com/mssrinivas/Kafka-Performance-Tuning)

62. [Optimizing Throughput in Client Applications](https://docs.confluent.io/cloud/current/client-apps/optimizing/throughput.html)

63. [Kafka Post-deployment Configuration](https://docs.confluent.io/platform/current/kafka/post-deployment.html)

64. [Confluent Kafka Consumer Best Practices](https://www.limepoint.com/blog/confluent-kafka-consumer-best-practices)

65. [Confluent Kafka Go Issue \#214](https://github.com/confluentinc/confluent-kafka-go/issues/214)

66. [How Network Latency Affects Apache Kafka](https://www.reddit.com/r/apachekafka/comments/1geag5a/how_network_latency_affects_apache_kafka/)

67. [How Do You Guys Consume Message from Kafka](https://www.reddit.com/r/rails/comments/1bc7egf/how_do_you_guys_consume_message_from_kafka/)

68. [How to Scale Sink Connectors in K8s](https://www.reddit.com/r/apachekafka/comments/1gnetpp/how_to_scale_sink_connectors_in_k8s/)

69. [The Case for Shared Storage](https://www.reddit.com/r/apachekafka/comments/1gv4hhz/the_case_for_shared_storage/)

70. [Using PyFlink for High Volume Kafka Stream](https://www.reddit.com/r/dataengineering/comments/1gelfvr/using_pyflink_for_high_volume_kafka_stream/)

71. [Reduce Kafka Producer Latency](https://www.reddit.com/r/apachekafka/comments/1fxsf5f/reduce_kafka_producer_latency/)

72. [Strict Ordering of Messages](https://www.reddit.com/r/apachekafka/comments/1fzqcjc/strict_ordering_of_messages/)

73. [Better Practices to Deploy Auto Scaling Kafka](https://www.reddit.com/r/apachekafka/comments/594uhi/better_practices_to_deploy_auto_scaling_kafka_in/)

74. [Kafka vs NATS JetStream](https://www.reddit.com/r/apachekafka/comments/198sftu/kafka_vs_nats_jetstream/)

75. [Kafka Performance Optimization Overview](https://www.reddit.com/r/java/comments/qdb8l1/kafka_performance_optimization_overview/)

76. [Optimizing Kafka Performance](https://granulate.io/blog/optimizing-kafka-performance/)

77. [Fine-tune Kafka Performance: Kafka Optimization Theorem](https://developers.redhat.com/articles/2022/05/03/fine-tune-kafka-performance-kafka-optimization-theorem)

78. [Tuning Kafka Producers and Consumers for Maximum Efficiency](https://www.meshiq.com/tuning-kafka-producers-and-consumers-for-maximum-efficiency/)

79. [Scaling Kafka Cluster](https://www.scaler.com/topics/kafka-tutorial/scaling-kafka-cluster/)

80. [Kafka Performance Monitoring Metrics](https://www.metricfire.com/blog/kafka-performance-monitoring-metrics/)

81. [Kafka Consumer Performance](https://www.scaler.com/topics/kafka-tutorial/kafka-consumer-performance/)

82. [Producer Tuning](https://strimzi.io/blog/2020/10/15/producer-tuning/)

83. [Scale Spring Kafka Consumers App Horizontally](https://stackoverflow.com/questions/65946520/scale-spring-kafka-consumers-app-horizontally)

84. [Latency and Throughput](https://karafka.io/docs/Latency-and-Throughput/)

85. [Kafka Metrics](https://signoz.io/guides/kafka-metrics/)

86. [Top 10 Tips for Tuning Kafka Performance](https://www.meshiq.com/top-10-tips-for-tuning-kafka-performance/)

87. [Kafka Configuration Tuning](https://docs.redhat.com/en/documentation/red_hat_streams_for_apache_kafka/2.8/html/kafka_configuration_tuning/con-producer-config-properties-str)

88. [Tuning Apache Kafka and Confluent Platform](https://www.reddit.com/r/apachekafka/comments/uto9pt/tuning_apache_kafka_and_confluent_platform_for/)

89. [Configure Kafka for High Throughput](https://www.reddit.com/r/dataengineering/comments/10wop9z/article_configure_kafka_for_high_throughput/)

90. [Best Affordable Way to Deploy & Host a Kafka Setup](https://www.reddit.com/r/dataengineering/comments/1739kqr/best_affordable_way_to_deploy_host_a_kafka_setup/)

91. [Code Masters in Kafka Needed](https://www.reddit.com/r/apachekafka/comments/17a8f7c/code_masters_in_kafka_needed/)

92. [How to Increase Throughput on Kafka Connect Source Connectors](https://www.confluent.io/blog/how-to-increase-throughput-on-kafka-connect-source-connectors/)

93. [Tuning Apache Kafka and Confluent Platform for Graviton2 Using Amazon Corretto](https://aws.amazon.com/blogs/developer/tuning-apache-kafka-and-confluent-platform-for-graviton2-using-amazon-corretto/)

94. [Kafka Tuning for Low Latency](https://www.linkedin.com/posts/confluent_kafka-tuning-for-low-latencybuilding-a-dynamic-activity-7088201326366494720-KCwa)

95. [Apache Kafka Performance Tuning](https://www.youtube.com/watch?v=XNCcnT75Hm0)

96. [Red Hat Streams for Apache Kafka Configuration Tuning](https://docs.redhat.com/en/documentation/red_hat_streams_for_apache_kafka/2.7/html-single/kafka_configuration_tuning/index)

97. [Reducing Kafka Lag: Optimizing Kafka Performance](https://socprime.com/blog/reducing-kafka-lag-optimizing-kafka-performance/)

98. [Is There Any Way to Produce a Really Big File](https://www.reddit.com/r/apachekafka/comments/10hbxap/is_there_any_way_to_produce_a_really_big_file/)

99. [Architectural Advice for Slow Processes](https://www.reddit.com/r/apachekafka/comments/xoch03/architectural_advice_for_slow_processes/)

100. [Analysing up to 100k Messages per Second](https://www.reddit.com/r/aws/comments/hpqf22/analysing_up_to_100k_messages_per_second_what/)

101. [Performance Analysis of Apache Kafka vs Redpanda](https://www.reddit.com/r/apachekafka/comments/13ituxw/performance_analysis_of_apache_kafka_vs_redpanda/)

102. [Kafka Performance Testing](https://www.confluent.io/learn/kafka-performance-testing/)

103. [Kafka Performance Tuning Best Practices & Tips](https://www.linkedin.com/pulse/kafka-performance-tuning-best-practices-tips-mayank-modi-lulec)

104. [Dell Technologies Kafka Performance Guide](https://infohub.delltechnologies.com/static/media/48e14554-a272-4cb0-8996-80ac6dd016b8.pdf)

105. [Introducing Kafka-lag-go: A High-performance Tool](https://www.reddit.com/r/golang/comments/1f72xxq/introducing_kafka_lag_go_a_highperformance/)

106. [How Many Different Groups/Consumers for X Topics](https://www.reddit.com/r/apachekafka/comments/reuxwt/how_many_different_groupsconsumers_for_x_topics/)

107. [How Do We Implement Auto Scaling with Kafka](https://www.reddit.com/r/apachekafka/comments/sa5am2/how_do_we_implement_auto_scaling_with_kafka/)

108. [Configure Apache Kafka for High Throughput](https://www.reddit.com/r/apachekafka/comments/ytyiri/configure_apache_kafka_for_high_throughput_article/)

109. [Correct Kafka Producer Choice for REST Endpoint](https://www.reddit.com/r/golang/comments/1geh4zd/correct_kafka_producer_choice_for_rest_endpoint/)

110. [Estimating Pi with Kafka](https://www.reddit.com/r/apachekafka/comments/1cn2fgy/estimating_pi_with_kafka/)

111. [How to Consume Messages in Batches of N Messages](https://www.reddit.com/r/apachekafka/comments/12z0cws/how_to_consume_messages_in_batches_of_n_messages/)

112. [Optimizing Kafka Producers and Consumers](https://www.dhaval-shah.com/optimizing-kafka-producers-consumers/)


