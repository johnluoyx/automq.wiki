







## Overview

Exactly Once Semantics \(EOS) represents one of the most challenging problems in distributed messaging systems. Introduced in Apache Kafka 0.11 \(released in 2017), EOS provides guarantees that each message will be processed exactly once, eliminating both data loss and duplication. This feature fundamentally changed how stream processing applications handle data reliability and consistency. The implementation of EOS in Kafka demonstrates how sophisticated distributed systems can overcome seemingly impossible theoretical constraints.

![](https://image.automq.com/wiki/blog/what-is-kafka-exactly-once-semantics/1.png)



## Understanding Messaging Semantics in Distributed Systems

![](https://image.automq.com/wiki/blog/what-is-kafka-exactly-once-semantics/2.png)



Before diving into Kafka's specific implementation, it's important to understand the spectrum of delivery guarantees in messaging systems:

![](https://image.automq.com/wiki/blog/what-is-kafka-exactly-once-semantics/3.png)



In distributed systems like Kafka, failures can occur at various points: a broker might crash, network partitions may happen, or clients could fail. These failures create significant challenges for maintaining exactly-once semantics[\[2\]](https://www.cnblogs.com/luxiaoxun/p/13048474.html)[\[7\]](https://www.confluent.io/blog/exactly-once-semantics-are-possible-heres-how-apache-kafka-does-it/).

As noted by experts like Mathias Verraes, the two hardest problems to solve in distributed systems are guaranteeing message order and achieving exactly-once delivery[\[2\]](https://www.cnblogs.com/luxiaoxun/p/13048474.html). Prior to version 0.11, Kafka only provided at-least-once semantics with ordered delivery per partition, meaning producer retries could potentially cause duplicate messages[\[7\]](https://www.confluent.io/blog/exactly-once-semantics-are-possible-heres-how-apache-kafka-does-it/).

## What Exactly-Once Semantics Really Means in Kafka

Contrary to common misunderstanding, Kafka's EOS is not just about message delivery. It's a combination of two properties:

- **Effectively Once Delivery** : Ensuring each message appears in the destination topic exactly once

- **Exactly Once Processing** : Guaranteeing that processing a message produces deterministic state changes that occur exactly once[\[6\]](https://engineering.hellofresh.com/demystifying-kafka-exactly-once-semantics-eos-390ae1c32bba)

For stream processing, EOS means that the read-process-write operation for each record happens effectively once, preventing both missing inputs and duplicate outputs[\[7\]](https://www.confluent.io/blog/exactly-once-semantics-are-possible-heres-how-apache-kafka-does-it/).

## How Kafka Implements Exactly Once Semantics

Kafka achieves exactly-once semantics through several interconnected mechanisms:

### Idempotent Producers

The idempotent producer is the foundation of EOS, upgrading Kafka's delivery guarantees from at-least-once to exactly-once between the producer and broker[\[7\]](https://www.confluent.io/blog/exactly-once-semantics-are-possible-heres-how-apache-kafka-does-it/). When enabled, each producer is assigned a unique producer ID \(PID), and each message is given a sequence number. The broker uses these identifiers to detect and discard duplicate messages that might be sent during retries[\[1\]](https://videos.confluent.io/watch/8j1udy5Qe5NiKqLe36ZCTr)[\[7\]](https://www.confluent.io/blog/exactly-once-semantics-are-possible-heres-how-apache-kafka-does-it/).

### Transactions

Kafka transactions allow multiple write operations across different topics and partitions to be executed atomically[\[7\]](https://www.confluent.io/blog/exactly-once-semantics-are-possible-heres-how-apache-kafka-does-it/). This is essential for stream processing applications that read from input topics, process data, and write to output topics.

A transaction in Kafka works as follows:

1. The producer initiates a transaction using  ``` beginTransaction\() ```

2. Messages are produced to various topics/partitions

3. The producer issues a commit or abort command

4. A transaction coordinator manages the entire process[\[1\]](https://videos.confluent.io/watch/8j1udy5Qe5NiKqLe36ZCTr)[\[2\]](https://www.cnblogs.com/luxiaoxun/p/13048474.html)

### Transaction Coordinator

The transaction coordinator is a module running inside each Kafka broker that maintains transaction state. For each transactional ID, it tracks:

- Producer ID: A unique identifier for the producer

- Producer epoch: A monotonically increasing number that helps identify the most recent producer instance[\[11\]](https://www.confluent.io/blog/simplified-robust-exactly-one-semantics-in-kafka-2-5/)

This mechanism ensures that only one producer instance with a given transactional ID can be active at any time, enabling the "single-writer guarantee" required for exactly-once semantics[\[11\]](https://www.confluent.io/blog/simplified-robust-exactly-one-semantics-in-kafka-2-5/).

### Consumer Read Isolation

On the consumer side, Kafka provides isolation levels that control how consumers interact with transactional messages:

- ``` read_uncommitted ``` : Consumers see all messages regardless of transaction status

- ``` read_committed ``` : Consumers only see messages from committed transactions[\[7\]](https://www.confluent.io/blog/exactly-once-semantics-are-possible-heres-how-apache-kafka-does-it/)

When configured for exactly-once semantics, consumers use the  ``` read_committed ```  isolation level to ensure they only process data from successful transactions[\[7\]](https://www.confluent.io/blog/exactly-once-semantics-are-possible-heres-how-apache-kafka-does-it/).

![](https://image.automq.com/wiki/blog/what-is-kafka-exactly-once-semantics/4.png)





## Conclusion

Kafka transactions provide robust guarantees for atomicity and exactly-once semantics in stream processing applications. By understanding their underlying concepts, configuration options, common issues, and best practices, developers can leverage Kafka's transactional capabilities effectively. While they introduce additional complexity and overhead, their benefits in ensuring data consistency make them indispensable for critical applications.

This comprehensive exploration highlights the importance of careful planning and monitoring when using Kafka transactions, ensuring that they align with application requirements and system constraints.



If you find this content helpful, you might also be interested in our product [AutoMQ](https://automq.com/). AutoMQ is a cloud-native alternative to Kafka by decoupling durability to S3 and EBS. 10x Cost-Effective. No Cross-AZ Traffic Cost. Autoscale in seconds. Single-digit ms latency. AutoMQ now is [source code available](https://github.com/AutoMQ/automq) on github. Big Companies Worldwide are Using AutoMQ. Check the following case studies to learn more:

- [Grab: Driving Efficiency with AutoMQ in DataStreaming Platform](https://www.youtube.com/watch?v=IB8sh639Rsg)

- [Palmpay Uses AutoMQ to Replace Kafka, Optimizing Costs by 50%\+](https://www.automq.com/blog/palmpay-uses-automq-to-replace-kafka)

- [AutoMQ help Geely Auto\(Fortune Global 500) solve the pain points of Kafka elasticity in the V2X scenario](https://www.automq.com/blog/automq-help-geely-auto-solve-the-pain-points-of-kafka-elasticity-in-the-v2x-scenario)

- [How Asia’s Quora Zhihu uses AutoMQ to reduce Kafka cost and maintenance complexity](https://www.automq.com/blog/how-asias-quora-zhihu-use-automq-to-reduce-kafka-cost-and-maintenance-complexity)

- [XPENG Motors Reduces Costs by 50%\+ by Replacing Kafka with AutoMQ](https://www.automq.com/blog/xpeng-motors-reduces-costs-by-50-by-replacing-kafka-with-automq)

- [Asia's GOAT, Poizon uses AutoMQ Kafka to build observability platform for massive data\(30 GB/s)](https://www.automq.com/blog/asiax27s-goat-poizon-uses-automq-kafka-to-build-a-new-generation-observability-platform-for-massive-data)

- [AutoMQ Helps CaoCao Mobility Address Kafka Scalability During Holidays](https://www.automq.com/blog/automq-helps-caocao-mobility-address-kafka-scalability-issues-during-mid-autumn-and-national-day)

- [JD.com](https://www.automq.com/blog/jdcom-automq-cubefs-trillion-scale-kafka-messaging)[ x AutoMQ x CubeFS: A Cost-Effective Journey at Trillion-Scale Kafka Messaging](https://www.automq.com/blog/jdcom-automq-cubefs-trillion-scale-kafka-messaging)

![](https://image.automq.com/wiki/blog/what-is-kafka-exactly-once-semantics/5.png)



### References:

1. [Confluent Video: Exactly Once Semantics](https://videos.confluent.io/watch/8j1udy5Qe5NiKqLe36ZCTr)

2. [Exactly Once Semantics in Kafka](https://www.cnblogs.com/luxiaoxun/p/13048474.html)

3. [Redpanda Issue: Exactly Once Delivery](https://github.com/redpanda-data/redpanda/issues/3279)

4. [Confluent Blog: Enabling Exactly Once in Kafka Streams](https://www.confluent.io/blog/enabling-exactly-once-kafka-streams/)

5. [Stack Overflow: Exactly Once Semantics in Kafka](https://stackoverflow.com/questions/58391671/how-to-ensure-exactly-once-semantics-while-processing-kafka-messages-in-apache-s)

6. [HelloFresh Blog: Demystifying Kafka Exactly Once Semantics](https://engineering.hellofresh.com/demystifying-kafka-exactly-once-semantics-eos-390ae1c32bba)

7. [Confluent Blog: Exactly Once Semantics in Kafka](https://www.confluent.io/blog/exactly-once-semantics-are-possible-heres-how-apache-kafka-does-it/)

8. [Stack Overflow: Confusion About Kafka Exactly Once Semantics](https://stackoverflow.com/questions/57549413/confused-about-kafka-exactly-once-semantics)

9. [Codefro Blog: Exactly Once Processing Guarantees](https://www.codefro.com/2023/10/03/exactly-once-processing-guarantees-with-kafka-streams/)

10. [Hacker News: Kafka Exactly Once Discussion](https://news.ycombinator.com/item?id=14670801)

11. [Confluent Blog: Simplified Exactly Once Semantics](https://www.confluent.io/blog/simplified-robust-exactly-one-semantics-in-kafka-2-5/)

12. [YouTube: Kafka Exactly Once Explained](https://www.youtube.com/watch?v=WscozkoXLHM)

13. [Conduktor GitHub: Kafka Protocol](https://github.com/conduktor/conduktor-poc-kafka-protocol/blob/main/README.md)

14. [Conduktor Official Website](https://conduktor.io/)

15. [YouTube: Kafka Transactions](https://www.youtube.com/watch?v=vX7J8jARUVM)

16. [Conduktor Documentation](https://docs.conduktor.io/)

17. [Redpanda Docs: Transactions](https://docs.redpanda.com/current/develop/transactions/)

18. [Hevo Blog: Kafka Exactly Once Semantics](https://hevodata.com/blog/kafka-exactly-once-semantics/)

19. [DBOS Blog: Exactly Once Processing in Kafka](https://www.dbos.dev/blog/exactly-once-apache-kafka-processing)

20. [YouTube: Apache Kafka Exactly Once](https://www.youtube.com/watch?v=Ki2D2o9aVl8)

21. [YouTube: Kafka Streams Exactly Once](https://www.youtube.com/watch?v=3q7H5o85mJU)

22. [Redpanda Guide: Kafka Architecture](https://www.redpanda.com/guides/kafka-architecture-kafka-offset)

23. [Strimzi Blog: Kafka Transactions](https://strimzi.io/blog/2023/05/03/kafka-transactions/)

24. [Responsive Blog: Kafka Streams Transactions](https://www.responsive.dev/blog/guide-to-kafka-streams-exactly-once-transactions)

25. [Confluent Video: Kafka Delivery Semantics](https://videos.confluent.io/watch/dU39seq4ALCPdrWG9AezGV)

26. [Conduktor Learning: Kafka Delivery Semantics](https://learn.conduktor.io/kafka/delivery-semantics-for-kafka-consumers/)

27. [GitHub: Redpanda Issue 3690](https://github.com/vectorizedio/redpanda/issues/3690)

28. [Apache Kafka Official Documentation](https://kafka.apache.org/documentation/)

29. [Conduktor Learning: Kafka Consumer Groups](https://learn.conduktor.io/kafka/kafka-consumer-groups-and-consumer-offsets/)

30. [Baeldung: Kafka Exactly Once](https://www.baeldung.com/kafka-exactly-once)

31. [Baeldung: Kafka Delivery Semantics](https://www.baeldung.com/kafka-message-delivery-semantics)

32. [LinkedIn: Apache Kafka Concepts](https://www.linkedin.com/posts/confluent_apache-kafka-basic-concepts-architecture-activity-7186536435464773632-LuIM)

33. [LinkedIn: Kafka Transactions Part 1](https://www.linkedin.com/pulse/kafka-transactions-part-1-exactly-once-messaging-rob-golder)

34. [Groundcover Blog: Kafka Consumer Best Practices](https://www.groundcover.com/blog/kafka-consumer-best-practices)

35. [GitHub: Kafka Learning Resources](https://github.com/pmoskovi/kafka-learning-resources)

36. [SocketDaddy: Kafka Idempotent Producer](https://socketdaddy.com/apache-kafka/kafka-idempotent-producer-exactly-once-message-delivery/)

37. [GitHub: Kafka Security Manager](https://github.com/conduktor/kafka-security-manager)

38. [Aiven Docs: Kafka Conduktor](https://aiven.io/docs/products/kafka/howto/kafka-conduktor)

39. [YouTube: Kafka Exactly Once Overview](https://www.youtube.com/watch?v=upRjuUs67S4)

40. [Conduktor Blog: Testing Kafka Data](https://conduktor.io/blog/testing-your-apache-kafka-data-with-confidence-2023)

41. [Conduktor Learning: Kafka Consumer Settings](https://learn.conduktor.io/kafka/kafka-consumer-important-settings-poll-and-internal-threads-behavior/)

42. [Conduktor Learning: Kafka Log Compaction](https://learn.conduktor.io/kafka/kafka-topic-configuration-log-compaction/)

43. [Conduktor Learning: Kafka Producer Acks](https://learn.conduktor.io/kafka/kafka-producer-acks-deep-dive/)

44. [Conduktor Learning: Kafka Topics](https://learn.conduktor.io/kafka/kafka-topics-internals-segments-and-indexes/)

45. [Conduktor Learning: Kafka Consumer with Java](https://learn.conduktor.io/kafka/complete-kafka-consumer-with-java/)

46. [Conduktor Learning: Kafka Security](https://learn.conduktor.io/kafka/kafka-security/)

47. [Conduktor Learning: Kafka Options Explorer](https://learn.conduktor.io/kafka/kafka-options-explorer/)

48. [Conduktor Learning: Kafka Producer Batching](https://learn.conduktor.io/kafka/kafka-producer-batching/)

49. [Baeldung: Kafka Streams vs Consumer](https://www.baeldung.com/java-kafka-streams-vs-kafka-consumer)

50. [Matt33 Blog: Kafka Transactions](http://matt33.com/2018/11/04/kafka-transaction/)

51. [Ankur Tyagi Blog: Exactly Once Technologies](https://theankurtyagi.com/3-technologies-that-guarantee-exactly-once-delivery/)

52. [Ably Blog: Exactly Once Processing](https://ably.com/blog/achieving-exactly-once-message-processing-with-ably)

53. [What are the courses?](https://developer.confluent.io/courses/architecture/transactions/)


