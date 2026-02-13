







# Introduction to Kafka Latency

Kafka latency is the time delay between when a message is produced and when it's consumed. This critical performance metric directly impacts real-time data processing capabilities and application responsiveness. In today's data-driven environments where milliseconds matter, understanding and optimizing Kafka latency has become essential for maintaining competitive advantage.

Kafka latency is the time it takes a message to be published by a producer and then delivered to a consumer. In performance-critical applications such as financial trading, real-time monitoring, or fraud detection, minimizing this delay is crucial. Low latency enables near-real-time data processing and analysis, making it possible to make decisions based on the most current information available3.

When discussing Kafka performance, it's important to distinguish between latency and throughput. While related, these metrics represent different aspects of system performance. Throughput measures the rate at which Kafka can process messages, typically expressed as messages per second or megabytes per second. Latency measures the delay experienced by individual messages. The relationship between these metrics is often inversely proportional – optimizing for maximum throughput might increase latency, while optimizing for minimum latency might reduce throughput313.

## Understanding Kafka Latency Components

End-to-end latency in Kafka comprises several distinct components that occur sequentially as a message travels through the system:

1. **Producer Latency** : The time it takes for a producer to send a record to a broker and receive an acknowledgment. This includes the produce, publish, and \(potentially) commit times1.

2. **Broker Processing Time** : Includes time spent in the request queue and the actual processing by the leader broker6.

3. **Storage Time** : The period a message waits in Kafka storage before being fetched by a consumer6.

4. **Consumer Latency** : How long it takes to send a fetch request to the broker and for the broker to return the response to the consumer1.

5. **Consumer Processing Time** : The time required by the application to process the consumed message6.

Looking deeper at producer latency, it can be further broken down into:

- **Produce Time** : Time to send the message to the broker

- **Publish Time** : Time for the leader broker to write the message to its local log

- **Commit Time** : Time for followers to replicate the message \(if acks=all)1

Understanding these components is crucial for identifying bottlenecks and optimizing specific areas of your Kafka deployment.

## Performance Analysis

### Benchmarking Kafka Latency

Benchmarking is essential for understanding how Kafka performs under different conditions and for comparing different configurations or alternatives.

### Benchmark Tools and Methodologies

Several tools are commonly used for benchmarking Kafka:

- **The Linux Foundation's OpenMessaging Benchmark** : A standardized way to measure messaging system performance5

- **Kafka's own performance tools** : Built-in tools for measuring producer and consumer performance

- **Confluent's Performance Testing Tool** : Specialized tools from Kafka's commercial distributor

- **JMeter and custom applications** : For more specialized testing scenarios8

When benchmarking, it's important to collect various metrics:

- **End-to-End Latency** : Total time from production to consumption

- **Producer Latency** : Time for message production acknowledgment

- **Consumer Latency** : Time for message consumption

- **Percentile Latencies** : p50, p95, p99, and p99.9 to understand tail latencies

### AutoMQ's Kafka Benchmark Tool\(Recommended)

![](https://image.automq.com/wiki/blog/kafka-latency-optimization-strategies-best-practices/1.png)



AutoMQ provides a Benchmark tool based on OpenMessaging. It is easier to use and get started with compared to OpenMessaging. For details, you can refer to their article: "[How to Perform a Performance Test on AutoMQ](https://www.automq.com/blog/how-to-perform-a-performance-test-on-automq#test-cases-and-results)".

Since AutoMQ and Apache Kafka are 100% fully compatible, this OpenMessaging-optimized testing tool is also applicable to other Kafka-compatible systems.

Conducting comprehensive and accurate performance tests is a challenging task. You can refer to the "[AutoMQ vs. Apache Kafka Benchmark Report](https://docs.automq.com/automq/what-is-automq/difference-with-apache-kafka)" to learn how to perform performance testing on Kafka.

![](https://image.automq.com/wiki/blog/kafka-latency-optimization-strategies-best-practices/2.png)



## Optimization Strategies

### Optimizing Kafka for Low Latency

### Broker Configuration

Kafka brokers can be tuned significantly to optimize latency:

![](https://image.automq.com/wiki/blog/kafka-latency-optimization-strategies-best-practices/3.png)



It's important to note that many of Kafka's default settings are already optimized for latency by minimizing artificial delays1.

### Producer Configuration

Producer settings have a significant impact on latency:

1. [linger.ms](http://linger.ms): By default, this is set to 0, meaning messages are sent as soon as possible. While this minimizes latency for individual messages, setting it to a small value \(5-10ms) can sometimes reduce tail latencies by improving batching without significantly affecting average latency19.

2. **batch.size** : Controls the amount of memory used for batching. Smaller batches lead to lower latency but may affect throughput. The default is 16 KB9.

3. **acks** : The acknowledgment level. "acks=1" provides a balance between performance and data durability. "acks=all" increases latency but provides stronger durability guarantees9.

A Confluent experiment showed that increasing [linger.ms](http://linger.ms) from 0 to just 5ms significantly improved batching \(requests decreased from 2,800 to 1,100) and had a dramatic impact on the 99th percentile latency, with smaller but still notable improvements to the median latency1.

### Consumer Configuration

Consumer settings also affect end-to-end latency:

1. **fetch.min.bytes** : Determines the minimum amount of data the server should return. Higher values reduce network requests but may increase latency. The default is 1 byte, which prioritizes latency9.

2. [fetch.max.wait.ms](http://fetch.max.wait.ms): Maximum time the server will block before answering the fetch request if there isn't sufficient data. Lower values reduce latency but increase network requests9.

3. **max.poll.records** : Limits the maximum number of records returned in a single call to poll\(). Adjusting this can help balance processing time and latency9.

### Hardware and OS Optimization

Hardware choices significantly impact Kafka latency:

1. **Storage** : SSDs offer substantially better latency than HDDs, especially for random access patterns10.

2. **CPU** : Faster CPUs with higher clock speeds often benefit latency-sensitive workloads more than adding cores2.

3. **Network** : High-bandwidth, low-latency networking is crucial for Kafka clusters.

OS-level optimizations include:

- Adjusting JVM garbage collection settings to minimize pause times

- Optimizing file system caches

- Configuring network parameters like TCP buffer sizes9

## Troubleshooting

### Common Latency Issues and Solutions

### High Consumer Lag

**Problem** : Consumers falling behind producers, leading to delayed processing.

**Solutions** :

- Adjust fetch settings \(increase fetch.min.bytes, lower [fetch.max.wait.ms](http://fetch.max.wait.ms))

- Scale consumers by adding more to the consumer group

- Monitor consumer lag in real-time and set up alerts1011

### Under-Replicated Partitions

**Problem** : Replicas not in sync with leaders, potentially causing increased commit times.

**Solutions** :

- Check for broker overload or network issues

- Increase replication bandwidth if necessary

- Consider scaling cluster resources or redistributing partitions10

### Broker Overload

**Problem** : Overloaded brokers leading to high CPU usage, memory pressure, and disk I/O bottlenecks.

**Solutions** :

- Ensure even partition distribution

- Optimize JVM settings

- Monitor and upgrade resources as needed10

### Network Issues

**Problem** : Network congestion or poor configuration leading to increased latency.

**Solutions** :

- Optimize network infrastructure

- Ensure sufficient bandwidth between components

- Configure appropriate TCP settings

## Best Practices and Recommendations

### Balance Durability and Latency

Durability requirements directly impact latency. Higher replication factors increase durability but add replication overhead to latency and increase broker load1.

The replication factor defines how many copies of data exist in the cluster. Higher replication factors allow for greater fault tolerance but impact performance:

- RF=1: Minimal latency, weakest durability

- RF=3: Recommended for production, balances durability and performance

### Understand Batching Benefits

While batching is typically associated with throughput optimization, properly configured batching can actually improve tail latencies by reducing per-record overhead. Confluent's experiments showed that with multiple producers, a small [linger.ms](http://linger.ms) value \(5-10ms) significantly improved the 99th percentile latency1.

### Monitor Key Metrics

Regular monitoring is essential for maintaining low latency:

1. **Consumer Lag** : The difference between the latest produced offset and the consumer's current position.

2. **Request Queue Time** : How long requests wait in the broker's queue before processing.

3. **Request Processing Time** : How long the broker takes to process requests.

4. **Garbage Collection Metrics** : Especially important for detecting JVM pauses that can cause latency spikes.

### Scale Appropriately

Proper scaling helps maintain low latency as demand grows:

1. **Partition Scaling** : Ensure enough partitions to distribute load, but not so many that overhead becomes problematic.

2. **Broker Scaling** : Add brokers when existing ones approach resource limits.

3. **Consumer Scaling** : Ensure consumer groups have enough instances to handle the workload without falling behind.

## Conclusion

Optimizing Kafka for low latency requires a comprehensive understanding of its components, careful configuration, and ongoing monitoring. While Kafka was traditionally associated with high-throughput use cases, it can be effectively tuned for low-latency applications as well.

The key takeaways for maintaining low-latency Kafka deployments are:

1. Understand the tradeoffs between latency, throughput, and durability

2. Configure producers, consumers, and brokers appropriately for your use case

3. Choose the right hardware and optimize at the OS level

4. Monitor performance continuously and address issues proactively

5. Scale intelligently as demands grow

By following these guidelines and best practices, organizations can achieve reliable, low-latency performance from their Kafka deployments, enabling real-time data processing capabilities essential for modern data-driven applications.



If you find this content helpful, you might also be interested in our product [AutoMQ](https://automq.com/). AutoMQ is a cloud-native alternative to Kafka by decoupling durability to S3 and EBS. 10x Cost-Effective. No Cross-AZ Traffic Cost. Autoscale in seconds. Single-digit ms latency. AutoMQ now is [source code available](https://github.com/AutoMQ/automq) on github. Big Companies Worldwide are Using AutoMQ. Check the following case studies to learn more:

- [Grab: Driving Efficiency with AutoMQ in DataStreaming Platform](https://www.youtube.com/watch?v=IB8sh639Rsg)

- [Palmpay Uses AutoMQ to Replace Kafka, Optimizing Costs by 50%\+](https://www.automq.com/blog/palmpay-uses-automq-to-replace-kafka)

- [AutoMQ help Geely Auto\(Fortune Global 500) solve the pain points of Kafka elasticity in the V2X scenario](https://www.automq.com/blog/automq-help-geely-auto-solve-the-pain-points-of-kafka-elasticity-in-the-v2x-scenario)

- [How Asia’s Quora Zhihu uses AutoMQ to reduce Kafka cost and maintenance complexity](https://www.automq.com/blog/how-asias-quora-zhihu-use-automq-to-reduce-kafka-cost-and-maintenance-complexity)

- [XPENG Motors Reduces Costs by 50%\+ by Replacing Kafka with AutoMQ](https://www.automq.com/blog/xpeng-motors-reduces-costs-by-50-by-replacing-kafka-with-automq)

- [Asia's GOAT, Poizon uses AutoMQ Kafka to build observability platform for massive data\(30 GB/s)](https://www.automq.com/blog/asiax27s-goat-poizon-uses-automq-kafka-to-build-a-new-generation-observability-platform-for-massive-data)

- [AutoMQ Helps CaoCao Mobility Address Kafka Scalability During Holidays](https://www.automq.com/blog/automq-helps-caocao-mobility-address-kafka-scalability-issues-during-mid-autumn-and-national-day)



![](https://image.automq.com/wiki/blog/kafka-latency-optimization-strategies-best-practices/4.png)





### References:

1. [Configure Kafka to Minimize Latency](https://www.confluent.io/blog/configure-kafka-to-minimize-latency/)

2. [How Does Kafka Perform When You Need Low Latency](https://chronicle.software/how-does-kafka-perform-when-you-need-low-latency/)

3. [Kafka Performance: Understanding and Optimizing Latency](https://www.redpanda.com/guides/kafka-performance-kafka-latency)

4. [Simulate Network Latency with Conduktor Gateway](https://docs.conduktor.io/gateway/interceptors/chaos-testing/chaos-simulate-latency/)

5. [RedPanda vs Kafka Performance Benchmark](https://www.redpanda.com/blog/redpanda-vs-kafka-performance-benchmark)

6. [How to Measure End-to-End Latency in Kafka with JMX Metrics](https://stackoverflow.com/questions/76813888/how-to-measure-end-to-end-latency-in-a-kafka-scenario-with-jmx-metrics)

7. [Kafka Performance Guide](https://developer.confluent.io/learn/kafka-performance/)

8. [Kafka Benchmark Analysis: Performance and Latency](https://risingwave.com/blog/kafka-benchmark-analysis-performance-and-latency/)

9. [Optimizing Kafka for Low-Latency Messaging](https://reintech.io/blog/optimizing-kafka-low-latency-messaging)

10. [Common Kafka Performance Issues and How to Fix Them](https://www.meshiq.com/common-kafka-performance-issues-and-how-to-fix-them/)

11. [Reducing Kafka Lag: Optimizing Kafka Performance](https://socprime.com/blog/reducing-kafka-lag-optimizing-kafka-performance/)

12. [Is Kafka the Fastest Messaging System?](https://www.confluent.io/blog/kafka-fastest-messaging-system/)

13. [Kafka Performance Tuning Guide](https://www.redpanda.com/guides/kafka-performance-kafka-performance-tuning)

14. [7 Critical Best Practices for Kafka Performance](https://www.instaclustr.com/education/kafka-performance-7-critical-best-practices/)

15. [How to Minimize Latency in Kafka Messaging Framework](https://stackoverflow.com/questions/20520492/how-to-minimize-the-latency-involved-in-kafka-messaging-framework)

16. [Kafka Performance for Low Latency Requirements](https://foojay.io/today/how-does-kafka-perform-when-you-need-low-latency/)

17. [Kafka Gateway Performance and Throughput](https://docs.conduktor.io/gateway/demos/performance/throughput/)

18. [Kafka vs RedPanda Performance: Long Running Tests](https://jack-vanlightly.com/analyses/2023/5/15/kafka-vs-redpanda-performance-part-2-long-running-tests)

19. [Monitoring End-to-End Latency in Kafka](https://docs.cloudera.com/cdf-datahub/7.3.1/nifi-kafka-ingest/topics/smm-monitoring-end-to-end-latency.html)

20. [Optimizing Latency in Confluent Cloud](https://docs.confluent.io/cloud/current/client-apps/optimizing/latency.html)

21. [Understanding and Fixing Kafka Slow Consumer Issues](https://www.groundcover.com/blog/kafka-slow-consumer)

22. [Kafka vs Kora: Latency Comparison](https://www.confluent.io/blog/kafka-vs-kora-latency-comparison/)

23. [Conduktor Gateway Latency Demo](https://github.com/conduktor/conduktor-gateway-demos/blob/main/latency/Readme.md)

24. [KRaft vs RedPanda Performance 2023](https://www.redpanda.com/blog/kafka-kraft-vs-redpanda-performance-2023)

25. [Fine-tune Kafka Performance: The Optimization Theorem](https://developers.redhat.com/articles/2022/05/03/fine-tune-kafka-performance-kafka-optimization-theorem)

26. [Configure Kafka for Low Latency](https://krishnakrmahto.hashnode.dev/configure-kafka-for-low-latency)

27. [Kafka Performance Case Studies](https://dattell.com/data-architecture-blog/kafka-case-studies/)

28. [Monitoring Kafka: Tools and Techniques](https://www.statsig.com/perspectives/monitoring-kafka-tools-techniques)

29. [Understanding and Managing Kafka Lag](https://www.redpanda.com/guides/kafka-performance-kafka-lag)

30. [Complete Guide to Optimizing Kafka Performance](https://granulate.io/blog/optimizing-kafka-performance/)

31. [Kafka Best Practices Guide](https://newrelic.com/blog/best-practices/kafka-best-practices)

32. [Essential Kafka Monitoring Tools](https://logit.io/blog/post/kafka-monitoring-tools/)

33. [Common Kafka Issues and Solutions](https://www.scaler.com/topics/kafka-tutorial/kafka-issues/)


