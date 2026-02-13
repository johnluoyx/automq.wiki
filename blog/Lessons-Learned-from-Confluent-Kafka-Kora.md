







# Overview

Kora represents Confluent's evolution of Apache Kafka into a truly cloud-native event streaming platform. As the engine powering Confluent Cloud, Kora has transformed how organizations deploy, manage, and scale Kafka in cloud environments. This blog examines the architecture, capabilities, and lessons learned from Confluent's development of Kora.

## Introduction to Kora

When Confluent Cloud launched in 2017, it was essentially open-source Kafka running on a Kubernetes-based control plane with basic billing and operational controls\[1\]\[5\]. However, Confluent recognized that achieving their vision for Kafka in the cloud required building a platform specifically designed for cloud environments rather than simply adapting the existing technology.

Kora emerged as a response to these challenges, engineered from the ground up as a cloud-native event streaming platform. Today, Kora powers over 30,000 Confluent Cloud clusters across AWS, Google Cloud, and Azure, serving thousands of customers with diverse workloads\[5\]\[8\].

![](https://image.automq.com/wiki/blog/lessons-learned-from-confluent-kafka-kora/1.png)



## Architectural Design

### Control Plane and Data Plane Separation

One of Kora's foundational design principles is the clear separation between control plane and data plane:

- **Control Plane** : Centralized, running on Kubernetes, responsible for provisioning physical resources and initializing clusters across availability zones\[2\]\[4\]

- **Data Plane** : Decentralized, consisting of independent Physical Kafka Clusters \(PKCs) that handle actual data processing\[2\]

This separation enhances scalability, reliability, and resource management by isolating operational concerns from data processing functions.

### Multi-Tenancy Architecture

Kora was built with "multi-tenant first" as a core principle, supporting thousands of customers with strong isolation capabilities\[5\]:

- The user-visible unit of provisioning is a Logical Kafka Cluster \(LKC)

- A single Physical Kafka Cluster \(PKC) may host multiple LKCs

- Each tenant receives proper isolation through authentication, authorization, and encryption\[4\]

This approach enables efficient resource utilization while maintaining performance boundaries between tenants.

### Network Design Innovations

Kora's network architecture significantly departs from traditional Kafka:

- A stateless proxy layer in each PKC routes to individual brokers using Server Name Identification \(SNI)

- The proxy scales independently from brokers, preventing bottlenecks like port exhaustion

- Network access rules and connection limits are enforced at the proxy layer\[2\]\[4\]

### Key Architectural Improvements

Kora introduced two fundamental architectural changes that distinguish it from traditional Apache Kafka:


| **Component**<br/> | **Apache Kafka**<br/> | **Confluent Kora**<br/> |
| - | - | - |
| Metadata Management<br/> | ZooKeeper \(or KRaft in newer versions)<br/> | Internal topic using KRaft consensus<br/> |
| Storage Architecture<br/> | Single-layer storage<br/> | Tiered storage \(memory, SSD, object storage)<br/> |
| Network Layer<br/> | Direct broker connections<br/> | Proxy-based routing with SNI<br/> |
| Cluster Management<br/> | Manual or basic automation<br/> | Fully automated with elastic scaling<br/> |
| Tenant Isolation<br/> | Limited \(separate clusters needed)<br/> | Built-in multi-tenancy<br/> |

### Metadata Management Evolution

In traditional Kafka, a centralized controller manages cluster metadata and broker coordination, using ZooKeeper \(or KRaft in newer versions) for leader election and configuration storage. Kora enhances this approach by:

- Incorporating telemetry to collect fine-grained information about cluster load

- Replacing ZooKeeper with an internal topic using the Kafka Raft \(KRaft) protocol

- Enabling faster leader election during failures\[4\]

### Tiered Storage Architecture

Perhaps the most significant innovation in Kora is its tiered storage approach:

- Replaces Kafka's traditional single-layer storage model with multiple tiers \(memory, SSD, object storage)

- Keeps hot data in memory or local storage for low latency

- Tiers out older data to object storage in chunks

- Retains data on SSD as a cache for some period

- Dramatically reduces data movement during scaling operations\[4\]\[5\]

## Cloud-Native Capabilities

### Resource Model: Confluent Kafka Units \(CKU)

Confluent developed the CKU resource model to provide consistent performance across diverse hardware configurations in different cloud providers. This abstraction allows customers to focus on their workload requirements rather than underlying infrastructure details\[2\]\[5\].

### Elasticity and Scaling

Kora enables 30x faster scale-up and scale-down compared to traditional Kafka deployments\[5\]. This remarkable improvement comes from:

- **Tiered storage** : Minimizing the amount of data that needs to be moved during scaling

- **Self-Balancing Clusters \(SBC)** : A component that collects metrics about load and rebalances by assigning new replicas

- **Dynamic resource allocation** : Automatically adjusting resources based on workload demands\[2\]\[4\]

### Observability Framework

Kora implements comprehensive monitoring with:

- Component-level telemetry for key performance indicators

- External health check monitors that track client-observed performance

- Distinction between cluster-wide and fleet-wide metrics

- A degradation detector that continuously monitors metrics and initiates mitigation actions when necessary\[4\]

### Performance and Operational Benefits

Confluent claims that Kora delivers significantly better performance than traditional Apache Kafka on identical hardware:

- Up to 10x faster tail latencies

- Ability to handle GBps\+ workloads and peak customer demands 10x faster

- 99.99% uptime SLA compared to typical self-managed Kafka deployments\[7\]

The operational efficiency gain is substantial—Confluent estimates they are approximately 1000x more efficient at operations than the average Kafka team\[5\].

### Multi-Cloud Support

Kora runs across more than 85 regions in three major clouds \(AWS, GCP, and Azure)\[5\]. This multi-cloud capability required specific design considerations:

- Unified experience across different cloud providers

- Abstraction of cloud-specific differences

- Standardized deployment and management processes

## Data Management and Durability

### Tenant Placement Strategy

Kora employs sophisticated algorithms for tenant placement:

1. When creating a new tenant, Kora selects two available cells at random and assigns the tenant to the one with lower load

2. This approach avoids hotspots and balances load across infrastructure

3. When tenants grow and reach a cell's capacity, one or more tenants are migrated to less-loaded cells\[5\]

### Data Protection Mechanisms

Kora implements advanced data durability protections:

- **Cluster Link** : Enables replication between Kafka clusters, allowing for all data and metadata to be replicated without mapping consumer offsets\[2\]

- **Storage health manager** : Monitors metrics around storage operations on each broker

- **Degradation detector** : Continuously monitors cluster metrics and initiates mitigation actions

- **Backup and restore** : Leverages object storage to provide data recovery capabilities\[4\]

## Configuration and Best Practices

### KRaft Mode Configuration

As Kora utilizes KRaft mode for metadata management, here's a sample configuration:

```

# The role of this server. Setting this puts us in KRaft mode
process.roles=broker

# The node id associated with this instance's roles
node.id=2

# The connect string for the controller quorum
controller.quorum.voters=1@controller1:9093,3@controller3:9093,5@controller5:9093


```

### Resource Requirements

For production deployments, typical resource requirements include:


| **Component**<br/> | **Nodes**<br/> | **Memory**<br/> |
| - | - | - |
| Broker<br/> | 3<br/> | 64 GB RAM<br/> |
| KRaft controller<br/> | 5-Mar<br/> | 4 GB RAM<br/> |
| Control Center \(Normal mode)<br/> | 1<br/> | 32 GB RAM \(JVM default 6 GB)<br/> |
| Control Center \(Reduced infrastructure)<br/> | 1<br/> | 8 GB RAM \(JVM default 4 GB)<br/> |

In production environments, you should have a minimum of three brokers and three controllers for reliability\[3\].

### Best Practices

1. **Multi-AZ Deployment** : Ensure replicas are distributed across availability zones for fault tolerance

2. **Proper Sizing** : Use the CKU model to appropriately size your clusters based on workload requirements

3. **Monitoring** : Implement comprehensive monitoring of both cluster-wide and tenant-specific metrics

4. **Quota Management** : Configure appropriate quotas to prevent "noisy neighbor" problems in multi-tenant environments

5. **Network Configuration** : Pay attention to network configuration, especially when implementing cross-region replication

## Troubleshooting Common Issues

### Health Monitoring

For effective health monitoring:

- Use Control Center to view processing status

- Check the Administration menu

- Monitor "About Control Center" for Processing Status \(Running or Not Running)

### Common Issues and Solutions

1. **Security configuration issues** : Verify security configuration for all brokers, metrics reporters, client interceptors, and Control Center

2. **Data corruption** : Watch for InvalidStateStoreException, which typically indicates data corruption in the configured data directory

3. **Insufficient resources** : Monitor for resource constraints across brokers and controllers

## Future Directions

Recent developments suggest Kora may continue to evolve significantly. Confluent's acquisition of Warpstream, another cloud-native Kafka solution, indicates potential changes in Kora's future trajectory\[9\]. Industry observers speculate that Kora might evolve to incorporate Warpstream technologies while maintaining compatibility with existing deployments.

## Conclusion

The development of Kora demonstrates several critical lessons for cloud-native event streaming platforms:

1. **Separation of concerns**  between control and data planes enables better scalability

2. **Multi-tenancy by design**  is essential for efficient cloud resource utilization

3. **Tiered storage**  provides significant advantages for elasticity and cost optimization

4. **Cloud-native architecture**  requires rethinking fundamental components rather than simply adapting existing solutions

5. **Performance optimization**  for cloud environments demands different approaches than on-premise deployments

These lessons continue to influence the evolution of event streaming platforms, with Kora setting new benchmarks for cloud-native Kafka deployments.



If you find this content helpful, you might also be interested in our product [AutoMQ](https://automq.com/). AutoMQ is a cloud-native alternative to Kafka by decoupling durability to S3 and EBS. 10x Cost-Effective. No Cross-AZ Traffic Cost. Autoscale in seconds. Single-digit ms latency. AutoMQ now is [source code available](https://github.com/AutoMQ/automq) on github. Big Companies Worldwide are Using AutoMQ. Check the following case studies to learn more:

- [Grab: Driving Efficiency with AutoMQ in DataStreaming Platform](https://www.youtube.com/watch?v=IB8sh639Rsg)

- [Palmpay Uses AutoMQ to Replace Kafka, Optimizing Costs by 50%\+](https://www.automq.com/blog/palmpay-uses-automq-to-replace-kafka)

- [AutoMQ help Geely Auto\(Fortune Global 500) solve the pain points of Kafka elasticity in the V2X scenario](https://www.automq.com/blog/automq-help-geely-auto-solve-the-pain-points-of-kafka-elasticity-in-the-v2x-scenario)

- [How Asia’s Quora Zhihu uses AutoMQ to reduce Kafka cost and maintenance complexity](https://www.automq.com/blog/how-asias-quora-zhihu-use-automq-to-reduce-kafka-cost-and-maintenance-complexity)

- [XPENG Motors Reduces Costs by 50%\+ by Replacing Kafka with AutoMQ](https://www.automq.com/blog/xpeng-motors-reduces-costs-by-50-by-replacing-kafka-with-automq)

- [Asia's GOAT, Poizon uses AutoMQ Kafka to build observability platform for massive data\(30 GB/s)](https://www.automq.com/blog/asiax27s-goat-poizon-uses-automq-kafka-to-build-a-new-generation-observability-platform-for-massive-data)

- [AutoMQ Helps CaoCao Mobility Address Kafka Scalability During Holidays](https://www.automq.com/blog/automq-helps-caocao-mobility-address-kafka-scalability-issues-during-mid-autumn-and-national-day)

- [JD.com](https://www.automq.com/blog/jdcom-automq-cubefs-trillion-scale-kafka-messaging)[ x AutoMQ x CubeFS: A Cost-Effective Journey at Trillion-Scale Kafka Messaging](https://www.automq.com/blog/jdcom-automq-cubefs-trillion-scale-kafka-messaging)

![](https://image.automq.com/wiki/blog/lessons-learned-from-confluent-kafka-kora/2.png)



### References:

1. [How Does Kora Enhance Kafka and Confluent Cloud?](https://www.somerfordassociates.com/blog/how-does-kora-enhance-kafka-and-confluent-cloud/)

2. [Understanding Confluent Kora in Depth](https://juejin.cn/post/7347210988259295242)

3. [Confluent Platform Deployment Guide](https://docs.confluent.io/platform/current/kafka/deployment.html)

4. [Paper Notes: Kora - A Cloud-Native Event Streaming Platform for Kafka](https://distributed-computing-musings.com/2023/09/paper-notes-kora-a-cloud-native-event-streaming-platform-for-kafka/)

5. [Introducing Kora: The Cloud-Native Data Streaming Engine Powering Confluent Cloud](https://www.confluent.io/blog/cloud-native-data-streaming-kafka-engine/)

6. [Current 2023: Deep Dive into Kora - The Cloud Native Kafka Engine](https://www.youtube.com/watch?v=LpB0WddDJpg)

7. [Kora: The Cloud-Native Apache Kafka Engine](https://www.confluent.io/kora-cloud-native-apache-kafka-engine/)

8. [Kora: A Cloud-Native Event Streaming Platform for Kafka \(VLDB Paper)](https://www.vldb.org/pvldb/vol16/p3822-povzner.pdf)

9. [Kafka is Reborn Cloud Native: Confluent Acquired Warpstream](https://www.linkedin.com/posts/rdmeyersf_kafka-is-reborn-cloud-native-confluent-acquired-activity-7239252866626981888-vdWi)

10. [Confluent Inc. - Google Cloud Partner](https://cloud.google.com/find-a-partner/partner/confluent-inc)

11. [Event Streaming with Kafka on Confluent Cloud](https://konghq.com/blog/engineering/kafka-event-streaming-confluent-cloud)

12. [Confluent BrightTalk Channel](https://www.brighttalk.com/channel/20456)

13. [What is Apache Kafka? - Conduktor Guide](https://learn.conduktor.io/kafka/what-is-apache-kafka/)

14. [Conduktor: Data Streaming at Devoxx](https://www.linkedin.com/posts/conduktor_devoxx-kafka-datastreaming-activity-7244308043738284033-uWNF)

15. [Kora: ACM Digital Library Paper](https://dl.acm.org/doi/abs/10.14778/3611540.3611567)

16. [Kora: A Cloud-Native Event Streaming Platform for Kafka \(ACM)](https://dl.acm.org/doi/10.14778/3611540.3611567)

17. [When to Choose Redpanda Instead of Apache Kafka](https://www.linkedin.com/posts/kaiwaehner_when-to-choose-redpanda-instead-of-apache-activity-6998485871289057280-GQM5)

18. [Kora: Cloud Native Event Streaming Platform - Murat's Blog](http://muratbuffalo.blogspot.com/2023/10/kora-cloud-native-event-streaming.html)

19. [Kafka Consumer Best Practices Guide](https://www.groundcover.com/blog/kafka-consumer-best-practices)

20. [Kora: Serverless Kafka ASDS Analysis](https://jack-vanlightly.com/analyses/2023/11/14/kora-serverless-kafka-asds-chapter-2)

21. [Kora: A Cloud-Native Event Streaming Platform for Kafka - Daily.dev](https://app.daily.dev/posts/kora-a-cloud-native-event-streaming-platform-for-kafka-euxurefrh)

22. [Kafka Summit 2023: Announcements and Trends](https://research.euranova.eu/2023/06/02/kafka-summit-2023-announcements-trends/)

23. [Kafka Options Explorer - Conduktor Learning](https://learn.conduktor.io/kafka/kafka-options-explorer/)

24. [Understanding Apache Kafka in Depth](https://developer.aliyun.com/article/784519)

25. [Detailed Analysis of Kafka Technical Architecture](https://www.51cto.com/article/745013.html)

26. [Redpanda vs Kafka vs Confluent Comparison](https://www.confluent.io/redpanda-vs-kafka-vs-confluent/)

27. [Aiven and Redpanda Discussion - Reddit](https://www.reddit.com/r/apachekafka/comments/18zhreo/aiven_and_redpanda/)

28. [Redpanda vs Confluent Comparison Guide](https://www.redpanda.com/compare/redpanda-vs-confluent)

29. [Confluent Platform Post-Deployment Guide](https://docs.confluent.io/platform/current/kafka/post-deployment.html)

30. [Kora: VLDB Conference Paper](https://vldb.org/pvldb/vol16/p3822-povzner.pdf)

31. [Apache Kafka Multi-Tenancy Overview - Orchestra](https://www.getorchestra.io/guides/apache-kafka-multi-tenancy-overview)

32. [Connecting to Kafka Running Under Docker - Conduktor Docs](https://docs.conduktor.io/desktop/kafka-cluster-connection/setting-up-a-connection-to-kafka/connecting-to-kafka-running-under-docker/)

33. [Bitnami Charts: Kafka Configuration Issue](https://github.com/bitnami/charts/issues/16955)

34. [Kora Wins VLDB Award - Confluent Blog](https://www.confluent.io/blog/cloud-native-kafka-kora-vldb-award/)


