---
title: "Difference with Tiered Storage"
description: "AutoMQ offers seamless cloud-native scalability, cost-efficient storage, and Kafka compatibility by leveraging object storage and treating EBS as a service, ensuring stateless and rapid partition reassignments."
---
AutoMQ uses object storage as its primary storage service, while Apache Kafka® introduced tiered storage with [KIP-405](https://cwiki.apache.org/confluence/display/KAFKA/KIP-405%3A+Kafka+Tiered+Storage) starting from version 3.6.0, leveraging object storage to offload historical data.

The [Overview▸](/automq/architecture/s3stream-shared-streaming-storage/overview) of AutoMQ consists of WAL (Write-Ahead Logging) storage and data main memory, whereas Kafka's tiered storage includes primary EBS storage and secondary object storage. Developers often assume AutoMQ's WAL storage is similar to Kafka's primary EBS storage, but they fundamentally differ. This article will highlight the advantages and differences of AutoMQ in comparison to Apache Kafka's tiered storage.

## Architectural Differences

According to the design outlined in [KIP-405](https://cwiki.apache.org/confluence/display/KAFKA/KIP-405%3A+Kafka+Tiered+Storage), Apache Kafka's tiered storage version adopts a two-tier storage approach, relying on both local disk and object storage. Message data is initially written to the local disk and then asynchronously uploaded to object storage based on a cooling-off strategy. Since local disks are susceptible to failure, each message needs to be replicated across multiple disks on different nodes via the ISR mechanism to ensure durability.

Currently, when deploying the tiered storage version in a Public Cloud environment, Apache Kafka's architecture remains unchanged, still using EBS as a replacement for local disks, requiring messages to be replicated across multiple EBS instances. In summary, **Apache Kafka still treats EBS as a standard block storage device**, with no fundamental difference from a physical hard drive in a local data center.

AutoMQ employs object storage as its primary storage method, without the concept of storage tiers. However, to optimize storage efficiency, such as reducing latency for writing to object storage and improving write efficiency for large partitions, AutoMQ introduces a WAL storage mechanism. The architectural comparison is as follows:

<img src="/automq/what-is-automq/difference-with-tiered-storage/1.png" />


Since WAL storage can use EBS as storage media, developers might think it has similarities with Kafka's primary storage. However, WAL storage fundamentally differs from Kafka in terms of design philosophy and implementation, including storage responsibilities, storage efficiency, storage space, storage media, durability, and multi-AZ disaster recovery design. Please refer to the table below for detailed differences:


| -<br/> | WAL Storage<br/> | Kafka Tier 1 Storage<br/> |
| - | - | - |
| Responsibilities<br/> | Similar to a database Binlog, used for quick data persistence writes and data recovery during failures.<br/> | Core data storage, providing read, write, and replay functionalities.<br/> |
| Storage Efficiency<br/> | Centralized storage, mixing all partitions' data into one WAL file or object, offering high write efficiency and low IOPS consumption.<br/> | Decentralized storage, where the system uses independent file lists to store data of each partition, resulting in low write efficiency and high IOPS consumption.<br/> |
| Storage Space<br/> | Occupies less space, around 10GiB, with deterministic storage needs.<br/> | Occupies large and uncertain space, requiring capacity assessment, with single nodes typically needing several hundred GiB.<br/> |
| Storage Medium<br/> | Can choose block storage, object storage, or file storage provided by cloud providers based on latency level and durability requirements.<br/> | Usually recommended to use local hard drives or block storage services provided by cloud vendors.<br/> |
| Durability Guarantee<br/> | Utilizing multiple replicas or EC (Erasure Coding) technologies in cloud storage services, data durability can generally reach reliability levels between 99.999% and 99.999999999%.<br/> | Apache Kafka's ISR replica mechanism provides reliability but does not guarantee durability metrics.<br/> |
| Multi-AZ Disaster Recovery<br/> | Cloud providers offer regional EBS, object storage, and file storage (such as AWS EFS and FSx) with multi-AZ data durability, and they waive Inter-Zone replication traffic fees.<br/> | Using ISR to implement Inter-Zone data replication will incur Inter-Zone traffic replication fees.<br/> |

## Cost Advantage

In Apache Kafka's tiered storage architecture, the first tier of EBS storage is still used as the primary storage for read and write operations. Each Kafka partition must retain at least the latest active segment on the first tier storage. This leads to the following phenomenon:

- EBS space is uncertain and directly related to the number of partitions in the cluster.

- Reserving a large EBS space in the production environment is necessary to reduce risks.

- EBS reservation costs are high, and the cost reduction potential through tiered storage is limited.

<Info>

**Example:** 

Taking the default configuration of Apache Kafka® as an example, with each segment size set to 1GB, if the number of active partitions is 1000, it still requires reserving 1TB of EBS.

</Info>


In AutoMQ's architecture, object storage is used as the primary storage, and EBS is designated for fault recovery's WAL, implemented as a **loop-through bare device write**. Each AutoMQ Broker node only needs a 2GB EBS volume and can guarantee the temporary storage of approximately 500MB of data (the aforementioned space sizes are customizable).

This design ensures that AutoMQ's EBS space consumption is **predictable**, and the storage cost of EBS is extremely low, with a 2GB EBS volume costing only 1 CNY per month.

## Operations Advantage

Due to the non-fixed primary storage space in Apache Kafka's multi-tiered storage architecture, the data left on EBS for each partition is also non-fixed. Therefore, during operations like elastic scaling and fault reassignment, the time required is also uncertain, making quick scaling unachievable.

While AutoMQ's buffer only contains up to 500MB of data that needs to be uploaded to object storage, the upload can be completed within seconds, thereby supporting second-level partition reassignment.

<Info>

In the case of Confluent, an expansion operation on a high-traffic cluster takes 43 hours in a non-tiered storage architecture and still requires 1.4 hours in a tiered storage architecture.

</Info>


## Summary

Compared to Apache Kafka's tiered storage solution, AutoMQ represents a qualitative leap driven by quantitative changes. Through architectural optimization, AutoMQ achieves a "stateless" state, allowing for arbitrary scaling and second-level partition reassignments. In contrast, Apache Kafka's tiered storage architecture remains an optimized yet stateful solution, making it challenging to achieve lightweight scaling and partition reassignment.





