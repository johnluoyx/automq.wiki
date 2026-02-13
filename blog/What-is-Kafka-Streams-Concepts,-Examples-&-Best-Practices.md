







# Overview

Kafka Streams is a powerful client library that enables developers to build applications and microservices where both input and output data reside in Apache Kafka clusters. Unlike traditional stream processing systems that require separate processing clusters, Kafka Streams integrates directly within Java applications and standard microservices architectures, making it highly accessible for developers already working within the Kafka ecosystem.

# Core Concepts of Kafka Streams

At its foundation, Kafka Streams operates on several fundamental concepts that form the basis of its architecture and functionality.

![](https://image.automq.com/wiki/blog/kafka-streams-guide-concepts-examples-best-practices/1.png)



## Streams and Tables

Streams in Kafka Streams represent a sequence of data records, where each record constitutes a self-contained datum in an unbounded dataset. Streams are particularly effective for representing events or changes occurring over time, enabling applications to process data continuously as it arrives. For example, in an IoT scenario, sensor readings create a continuous flow of data that can be processed as a stream[\[1\]](https://www.redpanda.com/guides/kafka-architecture-kafka-streams).

Tables, on the other hand, function as snapshots that capture each key's latest value at any given moment. They act like continuously updated records of the most current state of each key, analogous to a database table but backed by Kafka topics that store the table's change log. This duality allows Kafka Streams to handle both real-time data streams and maintain the current state of data objects[\[1\]](https://www.redpanda.com/guides/kafka-architecture-kafka-streams).

## Stream-Table Duality

The stream-table duality is a core concept that recognizes the complementary nature of streams and tables. Every stream can be viewed as a table, and every table can be viewed as a stream of changes. This duality creates a flexible framework for data handling and processing that accommodates various use cases and processing patterns[\[1\]](https://www.redpanda.com/guides/kafka-architecture-kafka-streams).

## Processor Topology

A processor topology defines the stream processing computational logic for an application, specifying how input data transforms into output data. A topology is essentially a graph of stream processors \(nodes) connected by streams \(edges). There are two special types of processors within any topology:

1. Source Processors: Special processors without upstream processors that produce input streams from one or multiple Kafka topics.

2. Sink Processors: Special processors without downstream processors that send records from upstream processors to specified Kafka topics[\[3\]](https://docs.confluent.io/platform/current/streams/architecture.html).

![](https://image.automq.com/wiki/blog/kafka-streams-guide-concepts-examples-best-practices/2.png)



# Key Features of Kafka Streams

Kafka Streams offers several distinguishing features that make it a powerful tool for stream processing.

## Time Windowing and Aggregation

Kafka Streams supports windowing operations to group data records by time intervals, which is essential for time-based aggregations and processing. It offers various window types including tumbling windows, hopping windows, and session windows, each serving different use cases[\[1\]](https://www.redpanda.com/guides/kafka-architecture-kafka-streams).

Session windows, for example, are dynamically sized windows created based on periods of activity. They close when there is a timeout of inactivity, making them ideal for analyzing user activity sessions within applications[\[1\]](https://www.redpanda.com/guides/kafka-architecture-kafka-streams).

## Stateful Operations

Kafka Streams maintains local state stores for stateful processing without requiring external dependencies. This enables complex operations like joins, aggregations, and windowed computations to be performed efficiently within the application[\[1\]](https://www.redpanda.com/guides/kafka-architecture-kafka-streams).

## Fault Tolerance and Scalability

Kafka Streams automatically handles failures and supports scaling out of the box, ensuring data is processed reliably in a distributed manner. The architecture is designed to recover from failures gracefully, resuming processing from where it left off using Kafka's built-in mechanisms[\[1\]](https://www.redpanda.com/guides/kafka-architecture-kafka-streams).

## Exactly-Once Processing

Kafka Streams guarantees that each record will be processed exactly once, which is crucial for accurate computations and analytics. This is achieved through Kafka's transactional capabilities and the careful management of processing state[\[1\]](https://www.redpanda.com/guides/kafka-architecture-kafka-streams).

# How Kafka Streams Works

Kafka Streams simplifies application development by building on the Apache Kafka producer and consumer APIs while leveraging Kafka's native capabilities to offer data parallelism, distributed coordination, fault tolerance, and operational simplicity[\[3\]](https://docs.confluent.io/platform/current/streams/architecture.html).

## Architecture Overview

A Kafka Streams application contains multiple stream threads, each containing multiple stream tasks. The processor topology defines how these components interact to process data[\[3\]](https://docs.confluent.io/platform/current/streams/architecture.html).

## Parallelism Model

Kafka Streams achieves parallelism through its architecture, where stream processors are distributed across multiple instances of an application. Each instance processes a subset of the partitions, allowing for horizontal scaling as demand increases[\[3\]](https://docs.confluent.io/platform/current/streams/architecture.html).

![](https://image.automq.com/wiki/blog/kafka-streams-guide-concepts-examples-best-practices/3.png)



## State Management

State in Kafka Streams is maintained locally for performance but is backed by changelog topics in Kafka for durability and fault tolerance. This dual approach ensures that state can be quickly accessed during normal operation while allowing for recovery in case of failures[\[11\]](https://www.confluent.io/blog/kafka-streams-tables-part-4-elasticity-fault-tolerance-advanced-concepts/).

![](https://image.automq.com/wiki/blog/kafka-streams-guide-concepts-examples-best-practices/4.png)



# Configuration and Setup

Setting up Kafka Streams requires configuring several key parameters to ensure optimal performance and reliability.

## Essential Configuration Parameters

1. ``` application.id ``` : An identifier for the stream processing application that must be unique within the Kafka cluster. It serves as the default client-id prefix, group-id for membership management, and changelog topic prefix[\[4\]](https://docs.redhat.com/en/documentation/red_hat_streams_for_apache_kafka/2.5/html/kafka_configuration_properties/kafka-streams-configuration-properties-str).

2. ``` bootstrap.servers ``` : A list of host/port pairs for establishing the initial connection to the Kafka cluster[\[4\]](https://docs.redhat.com/en/documentation/red_hat_streams_for_apache_kafka/2.5/html/kafka_configuration_properties/kafka-streams-configuration-properties-str).

3. ``` num.stream.threads ``` : Determines the number of threads available for parallel processing. Increasing this value can improve throughput by allowing the application to process multiple partitions concurrently[\[1\]](https://www.redpanda.com/guides/kafka-architecture-kafka-streams).

4. ``` state.dir ``` : Specifies the directory location for state stores. This path must be unique for each streams instance sharing the same underlying filesystem[\[4\]](https://docs.redhat.com/en/documentation/red_hat_streams_for_apache_kafka/2.5/html/kafka_configuration_properties/kafka-streams-configuration-properties-str).

5. ``` cache.max.bytes.buffering ``` : Controls the maximum number of memory bytes to be used for buffering across all threads[\[4\]](https://docs.redhat.com/en/documentation/red_hat_streams_for_apache_kafka/2.5/html/kafka_configuration_properties/kafka-streams-configuration-properties-str).

## Performance-Related Settings

1. ``` commit.interval.ms ``` : Determines how frequently the processor commits its state. Lower values provide more frequent updates but may impact performance[\[2\]](https://stackoverflow.com/questions/50371917/what-are-the-best-practices-to-improve-kafka-streams).

2. ``` batch.size ```  and  ``` linger.ms ``` : For producers, these control the batching of records for improved throughput[\[2\]](https://stackoverflow.com/questions/50371917/what-are-the-best-practices-to-improve-kafka-streams).

3. ``` rocksdb.config.setter ``` : Allows customization of RocksDB, the default state store used by Kafka Streams, for performance optimization[\[1\]](https://www.redpanda.com/guides/kafka-architecture-kafka-streams).

# Best Practices for Kafka Streams

Implementing best practices can significantly enhance the performance, reliability, and maintainability of Kafka Streams applications.

## State Store Management

Customize the configuration of RocksDB to improve performance by adjusting parameters like cache size and write buffer. Consider using in-memory state stores for smaller datasets to achieve faster access and lower latency[\[1\]](https://www.redpanda.com/guides/kafka-architecture-kafka-streams).

## Stream Thread Management

Increase the number of stream threads to parallelize processing by setting the  ``` num.stream.threads ```  property. This allows the application to process multiple partitions concurrently. Additionally, consider isolating critical streams or processes into separate threads to ensure heavy processing loads do not impact the entire application[\[1\]](https://www.redpanda.com/guides/kafka-architecture-kafka-streams).

## Serde Optimization

Implement custom serialization and deserialization \(Serde) for complex data types to reduce serialization overhead. Where possible, reuse Serde instances across the application to save on the overhead of Serde initialization[\[1\]](https://www.redpanda.com/guides/kafka-architecture-kafka-streams).

## Effective Partitioning

Design topics with scalability in mind by choosing a partition count that supports throughput requirements without over-partitioning, which can lead to unnecessary resource usage. Use repartitioning carefully, as it allows for greater parallelism but introduces additional overhead and complexity in the data flow[\[1\]](https://www.redpanda.com/guides/kafka-architecture-kafka-streams).

## Error Handling

Kafka Streams provides native capabilities for handling exceptions from deserialization errors. You can configure the application to use one of three handlers:

1. ``` LogAndContinueExceptionHandler ``` : Logs the error and continues processing the next records.

2. ``` LogAndFailExceptionHandler ``` : Logs the error and fails \(default behavior).

3. Custom DLQ Handler: Sends erroneous records to a Dead Letter Queue topic for later analysis and processing[\[8\]](https://docs.spring.io/spring-cloud-stream/reference/kafka/kafka-streams-binder/error-handling.html).

# Common Issues and Troubleshooting

Even with best practices in place, Kafka Streams applications may encounter several common issues.

## Performance Optimization

If a Kafka Streams application is performing slowly, consider these remedies:

1. Adjust batch sizes and linger time to balance throughput and latency requirements.

2. Implement compression to reduce data size and improve network utilization.

3. Review and optimize partitioning strategies for even data distribution.

4. Tune the  ``` cache.max.bytes.buffering ```  setting to control memory usage[\[2\]](https://stackoverflow.com/questions/50371917/what-are-the-best-practices-to-improve-kafka-streams).

## Graceful Shutdown and Recovery

Implementing proper shutdown and recovery mechanisms is crucial for maintaining data integrity:

1. Handle shutdown signals appropriately by intercepting shutdown hooks and calling the  ``` KafkaStreams.close\() ```  method.

2. Configure proper recovery settings to ensure the application can resume processing from where it left off after a restart.

3. Set up appropriate monitoring to detect and respond to failures quickly[\[16\]](https://reintech.io/blog/graceful-shutdown-recovery-kafka-streams).

## Monitoring and Alerts

Effective monitoring is essential for identifying issues before they become critical:

1. Monitor consumer lag to detect processing delays.

2. Track resource utilization \(CPU, memory, disk) to identify bottlenecks.

3. Set up alerts for critical metrics exceeding thresholds.

4. Use tools like Conduktor for comprehensive monitoring and visualization6[\[14\]](https://docs.conduktor.io/platform/navigation/monitoring/).

# Real-World Examples and Use Cases

Kafka Streams can be applied to various real-world scenarios:

## Word Count and Analysis

A classic example involves counting word occurrences in text streams, useful for analytics and natural language processing applications.

## Fraud Detection

Streaming applications can analyze transaction data in real-time to identify potentially fraudulent activities based on patterns and anomalies.

## IoT Data Processing

IoT sensors generate vast amounts of data that can be processed, filtered, and analyzed in real-time using Kafka Streams.

## User Activity Tracking

Session windows allow for analysis of user behavior within applications, providing insights into engagement patterns and potential improvements.

## Integration with Other Technologies

Kafka Streams integrates well with:

1. Spring Boot: For building microservices that process streaming data.

2. Redpanda: An Apache Kafka API-compatible system that offers performance improvements over traditional Kafka setups[\[5\]](https://www.redpanda.com/blog/kafka-streams-redpanda).

3. Confluent Platform: Provides additional enterprise features and support for Kafka Streams applications.

# Conclusion

Kafka Streams offers a powerful, flexible framework for building real-time stream processing applications integrated directly within your application code. By understanding its core concepts, configuration options, and best practices, developers can create robust, scalable solutions for a wide range of use cases.

As organizations continue to adopt event-driven architectures, Kafka Streams provides a streamlined approach to building applications that process and react to data as it arrives, without the complexity of managing separate processing clusters. With its strong integration with the broader Kafka ecosystem, it remains a compelling choice for developers working with streaming data.



If you find this content helpful, you might also be interested in our product [AutoMQ](https://automq.com/). AutoMQ is a cloud-native alternative to Kafka by decoupling durability to S3 and EBS. 10x Cost-Effective. No Cross-AZ Traffic Cost. Autoscale in seconds. Single-digit ms latency. AutoMQ now is [source code available](https://github.com/AutoMQ/automq) on github. Big Companies Worldwide are Using AutoMQ. Check the following case studies to learn more:

- [Grab: Driving Efficiency with AutoMQ in DataStreaming Platform](https://www.youtube.com/watch?v=IB8sh639Rsg)

- [Palmpay Uses AutoMQ to Replace Kafka, Optimizing Costs by 50%\+](https://www.automq.com/blog/palmpay-uses-automq-to-replace-kafka)

- [AutoMQ help Geely Auto\(Fortune Global 500) solve the pain points of Kafka elasticity in the V2X scenario](https://www.automq.com/blog/automq-help-geely-auto-solve-the-pain-points-of-kafka-elasticity-in-the-v2x-scenario)

- [How Asia’s Quora Zhihu uses AutoMQ to reduce Kafka cost and maintenance complexity](https://www.automq.com/blog/how-asias-quora-zhihu-use-automq-to-reduce-kafka-cost-and-maintenance-complexity)

- [XPENG Motors Reduces Costs by 50%\+ by Replacing Kafka with AutoMQ](https://www.automq.com/blog/xpeng-motors-reduces-costs-by-50-by-replacing-kafka-with-automq)

- [Asia's GOAT, Poizon uses AutoMQ Kafka to build observability platform for massive data\(30 GB/s)](https://www.automq.com/blog/asiax27s-goat-poizon-uses-automq-kafka-to-build-a-new-generation-observability-platform-for-massive-data)

- [AutoMQ Helps CaoCao Mobility Address Kafka Scalability During Holidays](https://www.automq.com/blog/automq-helps-caocao-mobility-address-kafka-scalability-issues-during-mid-autumn-and-national-day)



![](https://image.automq.com/wiki/blog/kafka-streams-guide-concepts-examples-best-practices/5.png)



### References:

1. [Kafka Architecture: Kafka Streams](https://www.redpanda.com/guides/kafka-architecture-kafka-streams)

2. [Best Practices to Improve Kafka Streams](https://stackoverflow.com/questions/50371917/what-are-the-best-practices-to-improve-kafka-streams)

3. [Kafka Streams Architecture](https://docs.confluent.io/platform/current/streams/architecture.html)

4. [Kafka Streams Configuration Properties](https://docs.redhat.com/en/documentation/red_hat_streams_for_apache_kafka/2.5/html/kafka_configuration_properties/kafka-streams-configuration-properties-str)

5. [Kafka Streams with Redpanda](https://www.redpanda.com/blog/kafka-streams-redpanda)

6. [Kafka Streams Tutorial](https://www.youtube.com/watch?v=oyspdjDd2Eg)

7. [Connection Issues on Conduktor Desktop](https://support.conduktor.io/hc/en-gb/articles/17867773873937-What-do-I-do-when-I-have-connection-issues-on-Conduktor-Desktop)

8. [Kafka Streams Error Handling](https://docs.spring.io/spring-cloud-stream/reference/kafka/kafka-streams-binder/error-handling.html)

9. [Restoring Restoration's Reputation in Kafka Streams](https://www.confluent.io/events/kafka-summit-london-2023/restoring-restorations-reputation-in-kafka-streams/)

10. [Kafka Benchmark Analysis](https://risingwave.com/blog/kafka-benchmark-analysis-performance-and-latency/)

11. [Kafka Streams Tables: Elasticity and Fault Tolerance](https://www.confluent.io/blog/kafka-streams-tables-part-4-elasticity-fault-tolerance-advanced-concepts/)

12. [Getting Started with Kafka Streams](https://developer.confluent.io/courses/kafka-streams/get-started/)

13. [Kafka Streams Examples](https://github.com/confluentinc/kafka-streams-examples)

14. [Conduktor Monitoring](https://docs.conduktor.io/platform/navigation/monitoring/)

15. [Troubleshooting Kafka Cluster Loading Issues](https://support.conduktor.io/hc/en-gb/articles/21871340711953-Troubleshooting-Kafka-cluster-information-taking-too-long-to-load)

16. [Graceful Shutdown and Recovery in Kafka Streams](https://reintech.io/blog/graceful-shutdown-recovery-kafka-streams)

17. [Connecting to Kafka Using Conduktor UI](https://stackoverflow.com/questions/59900953/cant-connect-to-kafka-using-conduktor-ui)

18. [Impossible Connection Setups in Conduktor](https://docs.conduktor.io/desktop/kafka-cluster-connection/setting-up-a-connection-to-kafka/impossible-connection-setups/)

19. [Configuring Kafka Streams Applications](https://docs.confluent.io/platform/current/streams/developer-guide/config-streams.html)

20. [Kafka Stream Processors](https://www.redpanda.com/blog/kafka-stream-processors)

21. [Kafka Streams Concepts](https://docs.confluent.io/platform/current/streams/concepts.html)

22. [Kafka Streams Examples - Reddit](https://www.reddit.com/r/apachekafka/comments/pf1dc6/kafka_streams_examples/)

23. [Kafka Streams Code Examples](https://docs.confluent.io/platform/current/streams/code-examples.html)

24. [Optimizing Kafka Streams](https://docs.confluent.io/platform/current/streams/developer-guide/optimizing-streams.html)

25. [Stream Processing with Redpanda](https://stackoverflow.com/questions/71649313/how-to-do-stream-processing-with-redpanda)

26. [Kafka Streams Guide](https://www.instaclustr.com/blog/kafka-streams-guide/)

27. [Learn Kafka Streams](https://www.confluent.io/learn/kafka-streams/)

28. [Kafka Streams Overview](https://docs.confluent.io/platform/current/streams/overview.html)

29. [Kafka Streams Configuration Guide](https://kafka.apache.org/24/documentation/streams/developer-guide/config-streams.html)

30. [Aggregation with Kafka Streams](https://github.com/redpanda-data-blog/2022-aggregation-with-kstreams)

31. [What is Apache Kafka](https://learn.conduktor.io/kafka/what-is-apache-kafka/)

32. [Kafka Monitoring and Operations](https://learn.conduktor.io/kafka/kafka-monitoring-and-operations/)

33. [Kafka Streams Tutorial Video](https://www.youtube.com/watch?v=VL67hAcc2Mw)

34. [Kafka Security Best Practices](https://www.linkedin.com/pulse/kafka-encryption-security-best-practices-protecting-data-conduktor-lmqge)

35. [Guide to Kafka Streams State](https://www.responsive.dev/blog/guide-to-kafka-streams-state)

36. [Confluent Kafka Streams Video](https://videos.confluent.io/watch/US97FzPBarbN6pwQrxRqjg)

37. [Shared Kafka StateStore Best Practices](https://stackoverflow.com/questions/62302561/shared-kafka-statestore-best-practices)

38. [Performance Optimization of Kafka Streams](https://forum.confluent.io/t/performance-optimization-of-realtime-kafka-streams-processing/10828)

39. [Mastering Kafka Best Practices](https://blogs.jaiboom.com/mastering-kafka-essential-best-practices-for-high-performance-data-streaming-a665cc8dec76)

40. [Tuning Kafka Streams for Speed](https://stackoverflow.com/questions/56542193/tuning-kafka-streams-for-speed)

41. [Kafka Streams Architecture \(v0.10.2)](https://kafka.apache.org/0102/documentation/streams/architecture)

42. [Kafka Streams Configuration \(v3.9)](https://kafka.apache.org/39/documentation/streams/developer-guide/config-streams)

43. [Kafka Exception Handling Best Practices](https://www.bmc.com/blogs/apache-kafka-exception-handling-best-practices/)

44. [Scaling Stateful Kafka Streams Topologies](https://www.confluent.io/events/kafka-summit-london-2023/lessons-learned-scaling-stateful-kafka-streams-topologies/)

45. [Kafka Stream Processing](https://www.openlogic.com/blog/kafka-stream-processing)

46. [Data Observability for Kafka](https://www.acceldata.io/guide/data-observability-for-kafka-d)

47. [Kafka Scalability](https://www.ibm.com/think/topics/kafka-scalability)

48. [Kafka Uses](https://kafka.apache.org/uses)

49. [Understanding Complexities of Apache Kafka](https://www.linkedin.com/pulse/understanding-complexities-challenges-apache-kafka-why-van-boekel-nvt5e)

50. [Top Kafka Streams Challenges](https://www.voltactivedata.com/blog/2024/04/top-3-kafka-streams-challenges/)

51. [Kafka Use Cases: When to Use and When Not To](https://www.upsolver.com/blog/apache-kafka-use-cases-when-to-use-not)

52. [Common Challenges Using Apache Kafka](https://www.redhat.com/en/blog/3-common-challenges-using-apache-kafka)

53. [Apache Mailing List: Kafka Streams](https://lists.apache.org/thread/t4s0n5wfkgz5g3mtscwwgnsfgppqzdkz)

54. [Kafka Streams Documentation](https://kafka.apache.org/documentation/streams/)

55. [Harnessing Kafka Streams for Data Tasks](https://hackernoon.com/real-time-tricks-harnessing-kafka-streams-for-seamless-data-tasks)

56. [Conduktor Desktop Monitoring](https://docs.conduktor.io/desktop/features/monitoring/)

57. [Conduktor Debugging Guide](https://docs.conduktor.io/platform/get-started/troubleshooting/debugging/)

58. [Conduktor Monitoring Metrics](https://docs.conduktor.io/platform/navigation/monitoring/metrics/)

59. [Bitnami Kafka Charts Issue](https://github.com/bitnami/charts/issues/16955)

60. [Conduktor Gateway SNI Routing Guide](https://support.conduktor.io/hc/en-gb/articles/29104372472977-Conduktor-Gateway-SNI-Routing-Troubleshooting-Guide)

61. [Kafka Tutorial Video](https://www.youtube.com/watch?v=Uuo-xyJup4M)

62. [Conduktor Login Troubleshooting](https://docs.conduktor.io/desktop/conduktor-first-steps/login-troubleshooting/)

63. [Conduktor Official Website](https://conduktor.io/)

64. [Kafka Stack Docker Compose Issues](https://github.com/conduktor/kafka-stack-docker-compose/issues)

65. [Kafka Configuration Video](https://www.youtube.com/watch?v=8fg0VJ3jSFc)

66. [Kafka Performance Tuning Best Practices](https://www.linkedin.com/pulse/kafka-performance-tuning-best-practices-tips-mayank-modi-lulec)

67. [Kafka Streams Deep Dive Video](https://www.youtube.com/watch?v=ghlcWNd5urg)

68. [Kafka Streams Error Handling Course](https://developer.confluent.io/courses/kafka-streams/error-handling/)

69. [Stateful Kafka Stream State Restoration](https://stackoverflow.com/questions/73854273/stateful-kafka-stream-how-to-restore-state)

70. [Kafka Performance Guide](https://developer.confluent.io/learn/kafka-performance/)

71. [Kafka Use Cases: Stream Processing](https://www.redpanda.com/guides/kafka-use-cases-stream-processing)

72. [Hands-on Kafka Streams Error Handling](https://developer.confluent.io/courses/kafka-streams/hands-on-error-handling/)

73. [Kafka StateRestoreCallback Javadoc](https://kafka.apache.org/33/javadoc/org/apache/kafka/streams/processor/StateRestoreCallback.html)

74. [Benchmarking Kafka](https://www.clairvoyant.ai/blog/benchmarking-kafka)

75. [Kafka Performance Tuning Guide](https://www.redpanda.com/guides/kafka-performance-kafka-performance-tuning)

76. [Kafka Streams Quickstart](https://docs.confluent.io/platform/6.2/streams/quickstart.html)

77. [How Kafka Streams Works](https://www.confluent.io/blog/how-kafka-streams-works-guide-to-stream-processing/)

78. [Kafka Streams Resources](https://airbyte.com/data-engineering-resources/kafka-streams)

79. [Kafka Streams Stores Javadoc](https://kafka.apache.org/21/javadoc/org/apache/kafka/streams/state/Stores.html)

80. [Mastering Kafka Streams Topology](https://www.linkedin.com/pulse/mastering-kafka-streams-topology-case-study-real-time-puneet-kumar-7cowc)

81. [Kafka Streams Core Concepts](https://kafka.apache.org/39/documentation/streams/core-concepts)

82. [Kafka Streams State Stores \(v2.3)](https://kafka.apache.org/23/javadoc/org/apache/kafka/streams/state/Stores.html)

83. [Kafka Streams Implementation Video](https://www.youtube.com/watch?v=y9a3fldlvnI)

84. [Techniques for Kafka Streams Developers](https://kestra.io/blogs/2023-02-23-techniques-kafka-streams-developer)

85. [Introduction to Kafka Streams](https://docs.confluent.io/platform/current/streams/introduction.html)

86. [Conduktor Kafka Streams Features](https://docs.conduktor.io/desktop/features/kafka-streams/)

87. [Advanced Kafka Streams Tutorial](https://www.youtube.com/watch?v=gt_5wbLF6lM)

88. [Tips for Robust Kafka Applications](https://conduktor.io/blog/top-5-tips-to-build-more-robust-and-performant-kafka-applications)

89. [Kafka Beginners Course](https://github.com/conduktor/kafka-beginners-course)

90. [Practices for Efficient Kafka Streaming](https://conduktor.io/blog/5-practices-for-kafka-leaders-to-build-an-efficient-streaming-platform)

91. [Kafka Encryption and Security](https://conduktor.io/blog/kafka-encryption-and-security-best-practices-for-protecting-data)

92. [Kafka Streams Configuration Tutorial](https://www.scaler.com/topics/kafka-tutorial/kafka-streams-configuration/)

93. [Kafka State Store Recommendations](https://www.reddit.com/r/apachekafka/comments/15gfyph/kafka_state_store_recommendations/)

94. [Kafka Stream High Throughput Low Latency](https://www.linkedin.com/pulse/kafka-stream-high-throughput-low-latency-abhishek-singh)

95. [Tuning RocksDB for Kafka Streams](https://www.confluent.io/blog/how-to-tune-rocksdb-kafka-streams-state-stores-performance/)

96. [Improving Fault Tolerance in Kafka](https://www.crowdstrike.com/en-us/blog/improving-fault-tolerance-in-apache-kafka-best-practices/)


