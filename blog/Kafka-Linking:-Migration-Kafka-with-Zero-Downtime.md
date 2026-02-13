







## Overview

[AutoMQ](https://www.automq.com) Kafka Linking represents a significant advancement in Kafka migration technology, offering organizations the ability to transfer their data and metadata from existing Kafka deployments to AutoMQ with zero downtime. This report examines the key features, advantages, and workflow of AutoMQ Kafka Linking based on technical documentation.

## Features of AutoMQ Kafka Linking

## Fully Managed Migration Solution

AutoMQ Kafka Linking is built directly into the AutoMQ platform, eliminating the need for additional components like Connectors or third-party tools. This integration makes the migration process fully automated and significantly reduces the operational complexity typically associated with Kafka migrations1. The fully managed nature of the solution means that organizations can initiate migrations with minimal technical overhead or specialized knowledge.

## Comprehensive Data and Metadata Migration

One of the most powerful capabilities of AutoMQ Kafka Linking is its ability to migrate both data and metadata from source Kafka clusters. The solution provides Offset-Preserving Replication, ensuring that all consumer offsets are maintained during the transition1. This comprehensive approach allows for the smooth transition of consumers, Flink jobs, Spark jobs, and other infrastructure to the new clusters without disruption or data loss.

## Zero-Downtime Migration Capability

Perhaps the most significant feature of AutoMQ Kafka Linking is its support for zero-downtime migration. Unlike alternative solutions that require stopping producers and consumers during the migration process, AutoMQ allows for continuous operation throughout the transition1. This capability is particularly valuable for mission-critical applications where even brief outages can have significant business impacts.

## Advantages Over Alternative Solutions

When compared to other Kafka migration solutions such as Confluent's Cluster Linking and Mirror Maker 2 \(MM2), AutoMQ Kafka Linking demonstrates several notable advantages:


| **Feature**<br/> | **AutoMQ Kafka Linking**<br/> | **Confluent Cluster Linking**<br/> | **Mirror Maker 2**<br/> |
| - | - | - | - |
| Zero-downtime Migration<br/> | Yes<br/> | No<br/> | No<br/> |
| Offset-Preserving<br/> | Yes<br/> | Yes<br/> | Limited<br/> |
| Fully Managed<br/> | Yes<br/> | No<br/> | No<br/> |

The comparative analysis reveals that AutoMQ Kafka Linking provides a more comprehensive migration solution, particularly for organizations prioritizing business continuity during migrations1. Neither Confluent's Cluster Linking nor Mirror Maker 2 can achieve zero-downtime migration like AutoMQ, as they typically require stopping producers or consumers while the target cluster synchronizes all data and metadata.

## Workflow of AutoMQ Kafka Linking

The migration process with AutoMQ Kafka Linking follows a well-defined workflow designed to minimize risk and ensure data integrity:

## Step 1: Configuration and Preparation

![](https://image.automq.com/wiki/blog/kafka-linking-migration-kafka-with-zero-downtime/1.png)



The process begins with configuring a Kafka Linking migration task in the AutoMQ console. During this initial setup, administrators need to:

- Add source cluster access points, ACL, and other connection information

- Select topics for migration \(with support for wildcard selection and rule-based renaming)

- Specify initial synchronization points

- Provide consumer group ID information for the cluster being migrated1

This preparation phase establishes the foundation for a successful migration by defining the scope and parameters of the operation.

## Step 2: Initiating the Migration Task

![](https://image.automq.com/wiki/blog/kafka-linking-migration-kafka-with-zero-downtime/2.png)



Once configured, the migration task is started through the console. During this phase, Kafka Linking automatically creates the necessary topics and consumer groups on the target cluster. The built-in migration task then begins automatically migrating data and offsets between clusters1. This automation eliminates many of the manual steps typically required in traditional migration approaches.

## Step 3: Rolling Update of Producers

![](https://image.automq.com/wiki/blog/kafka-linking-migration-kafka-with-zero-downtime/3.png)



Users can choose whether to migrate producers or consumers first, though the documentation recommends starting with producers for easier rollback if issues arise. When producers are migrated to the new cluster, their data is automatically forwarded to the old cluster1. This means the AutoMQ cluster initially acts as a proxy, forwarding writes to the original cluster rather than writing directly to its own partitions, which preserves data ordering and integrity.

## Step 4: Rolling Update of Consumers

![](https://image.automq.com/wiki/blog/kafka-linking-migration-kafka-with-zero-downtime/4.png)



After confirming that producers are functioning properly, organizations can perform a rolling upgrade of consumer applications to connect them to the new cluster. At this stage, consumers connect to the new cluster but don't immediately begin consuming data1. Kafka Linking automatically monitors for specific preconditions before enabling consumption, ensuring that all consumer group members from the old cluster have successfully migrated to the new environment.

## Step 5: Automatic Group Promotion

![](https://image.automq.com/wiki/blog/kafka-linking-migration-kafka-with-zero-downtime/5.png)



Once the migration preconditions are met, AutoMQ Kafka Linking automatically executes "group promotion," allowing consumers to begin actively consuming data from the new cluster1. This contrasts with Confluent's Cluster Linking, which requires manual intervention to trigger promotion after ensuring producers and consumers are stopped and mirroring lag reaches zero.

## Step 6: Completing the Migration

![](https://image.automq.com/wiki/blog/kafka-linking-migration-kafka-with-zero-downtime/6.png)



In the final phase, users can choose when to stop the migration task and disconnect synchronization between the old and new clusters. This operation, called "topic promotion" in Kafka Linking's implementation, automatically migrates any remaining data and metadata1. After this disconnection, the data and metadata on the AutoMQ cluster begin to truly serve client requests rather than acting as a proxy, and the old cluster can be safely decommissioned.

## Compatibility and Integration Considerations

AutoMQ emphasizes that their solution is 100% compatible with Apache Kafka, meaning that existing Kafka migration work should apply equally to AutoMQ1. This compatibility helps reduce the risk of integration challenges when implementing AutoMQ Kafka Linking. The documentation notes that the solution has been successfully implemented with large enterprises like Grab and JD, providing evidence of its scalability and reliability in production environments.

## Conclusion

AutoMQ Kafka Linking represents a significant advancement in Kafka migration technology, offering organizations a fully managed, zero-downtime approach to migrating Kafka workloads. By preserving offsets and providing automatic handling of migration complexities, it addresses many of the challenges typically associated with Kafka migrations. The clearly defined workflow and built-in automation reduce operational risk and technical complexity, making it a compelling option for organizations looking to migrate their Kafka deployments with minimal business disruption.



If you find this content helpful, you might also be interested in our product [AutoMQ](https://automq.com/). AutoMQ is a cloud-native alternative to Kafka by decoupling durability to S3 and EBS. 10x Cost-Effective. No Cross-AZ Traffic Cost. Autoscale in seconds. Single-digit ms latency. AutoMQ now is [source code available](https://github.com/AutoMQ/automq) on github. Big Companies Worldwide are Using AutoMQ. Check the following case studies to learn more:

- [Grab: Driving Efficiency with AutoMQ in DataStreaming Platform](https://www.youtube.com/watch?v=IB8sh639Rsg)

- [Palmpay Uses AutoMQ to Replace Kafka, Optimizing Costs by 50%\+](https://www.automq.com/blog/palmpay-uses-automq-to-replace-kafka)

- [AutoMQ help Geely Auto\(Fortune Global 500) solve the pain points of Kafka elasticity in the V2X scenario](https://www.automq.com/blog/automq-help-geely-auto-solve-the-pain-points-of-kafka-elasticity-in-the-v2x-scenario)

- [How Asia’s Quora Zhihu uses AutoMQ to reduce Kafka cost and maintenance complexity](https://www.automq.com/blog/how-asias-quora-zhihu-use-automq-to-reduce-kafka-cost-and-maintenance-complexity)

- [XPENG Motors Reduces Costs by 50%\+ by Replacing Kafka with AutoMQ](https://www.automq.com/blog/xpeng-motors-reduces-costs-by-50-by-replacing-kafka-with-automq)

- [Asia's GOAT, Poizon uses AutoMQ Kafka to build observability platform for massive data\(30 GB/s)](https://www.automq.com/blog/asiax27s-goat-poizon-uses-automq-kafka-to-build-a-new-generation-observability-platform-for-massive-data)

- [AutoMQ Helps CaoCao Mobility Address Kafka Scalability During Holidays](https://www.automq.com/blog/automq-helps-caocao-mobility-address-kafka-scalability-issues-during-mid-autumn-and-national-day)

- [JD.com](https://www.automq.com/blog/jdcom-automq-cubefs-trillion-scale-kafka-messaging)[ x AutoMQ x CubeFS: A Cost-Effective Journey at Trillion-Scale Kafka Messaging](https://www.automq.com/blog/jdcom-automq-cubefs-trillion-scale-kafka-messaging)

![](https://image.automq.com/wiki/blog/kafka-linking-migration-kafka-with-zero-downtime/7.png)








