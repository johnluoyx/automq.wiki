







> AutoMQ is a next-generation Kafka that is 100% compatible with Apache Kafka®, offering up to 10 times cost reduction and rapid elasticity. Its full compatibility with Kafka allows seamless integration with existing big data infrastructure like Flink. Flink is a significant stream processing engine that has a close relationship with Kafka. This article focuses on how to manage Flink checkpoints to ensure a smooth transition when migrating a production Kafka cluster to AutoMQ.



# Introduction

In the fields of cloud computing and big data, Apache Kafka® and Apache Flink are two highly regarded open-source projects. Kafka is a high-throughput, low-latency distributed publish-subscribe messaging system widely used for real-time data streaming, log collection, and event-driven microservices. Flink, on the other hand, is a flexible and efficient big data processing engine that supports both batch and stream processing, making it suitable for event-driven applications and real-time analytics.

AutoMQ has attracted many enterprise customers with its rapid scalability, self-healing capabilities, and cost-effectiveness. During the actual production deployment, in addition to migrating Kafka, it is also necessary to handle the associated Flink cluster to ensure the smooth migration of the entire data stack. The key here is to properly manage the Flink checkpoints that consume Kafka. This article will first introduce the basic principles of checkpoints in Kafka and Flink, and then analyze several specific migration solutions and applicable scenarios during the actual migration process.

# Kafka and Flink Offset Management Mechanism

## The Importance of Offset in Kafka

In Kafka, each message has a unique identifier—an offset, which indicates its position within a specific partition. Each partition is an ordered, immutable sequence of messages, with new messages always appended to the end of the partition. The offset is a simple integer that denotes the exact position of a message within a partition.

1. Data Load Balancing: The offset ensures that consumers can process messages in order and distribute the data evenly across multiple consumer groups, achieving load balancing.

2. Support for Data Recovery: In the event of data processing failures, the saved offset allows consumers to resume processing from where they left off, ensuring the accuracy and consistency of data processing. The offset acts like a "pointer," helping consumers accurately locate the messages they need to process.

## How Flink Manages Kafka Offset Information

The Flink Kafka Connector offers a powerful way to manage Kafka offset information, enabling seamless integration between Flink and Kafka. The Flink Kafka Connector provides multiple ways to determine the starting position of consumption and can manage state through Savepoint and Checkpoint mechanisms, ensuring consistency and reliability in consumption.

### Starting Position Settings

The Flink Kafka Connector offers several ways to configure the starting position for consumption, specifically as follows:

- - Start from the earliest record

- Starting from the latest record

- Starting from a specified timestamp

- Starting from the Consumer Group committed offset

- Starting from a specific Offset

Below is an example code of Flink Kafka Connector, demonstrating how to configure the starting position for consumption

```

// FlinkKafkaConsumer 
FlinkKafkaConsumer<String> consumer = new FlinkKafkaConsumer<>("topic", new SimpleStringSchema(), properties);
consumer.setStartFromEarliest();  
consumer.setStartFromLatest();    
consumer.setStartFromTimestamp(1657256176000L); 
consumer.setStartFromGroupOffsets(); 
consumer.setStartFromSpecificOffsets(...); 

// KafkaSource 
KafkaSource<String> source = KafkaSource.<String>builder()
    .setBootstrapServers("broker:9092")
    .setGroupId("myGroup")
    .setStartingOffsets(OffsetsInitializer.earliest())  
    .setStartingOffsets(OffsetsInitializer.latest())    
    .setStartingOffsets(OffsetsInitializer.timestamp(1657256176000L)) 
    .setStartingOffsets(OffsetsInitializer.committedOffsets(OffsetResetStrategy.EARLIEST))
    .build();

```

## Flink State Management: Checkpoint and Savepoint

To better manage offset information and achieve fault recovery, Flink has built-in mechanisms for Checkpoint and Savepoint.

**Checkpoint** 

- Function: Checkpoint is an automated state snapshot mechanism provided by Flink, used for recovering from job failures. Checkpoints are typically triggered automatically by Flink and save the state periodically based on predefined intervals.

- Usage: When a Flink task fails or restarts, it can be recovered based on the last successfully saved Checkpoint, ensuring exactly-once semantics.

**Savepoint** 

- Function: Savepoint is a user-triggered state snapshot used for planned job state reassignment and recovery. It is similar to manual backups in databases.

- Using: Users can actively trigger a Savepoint and recover from a specified Savepoint path when needed. This is suitable for scenarios where manual control of the recovery process is required.

### Differences in handling offset information between Flink and regular Kafka clients

Regular Kafka clients typically rely on Kafka's automatic or manual offset commit mechanisms:

1. Automatic Commit: By configuring \`enable.auto.commit\` and \`auto.commit.interval.ms\`, Kafka clients can periodically auto-commit offsets, reducing latency but potentially causing data consistency issues.

2. Manual Commit: By using the \`commitSync\()\` method, consumers can manually manage offset commits, which is more suitable for scenarios requiring fine-grained control over the data processing workflow.

Compared to it, the Flink Kafka Consumer does not rely on committed offsets for fault tolerance. Instead, it stores offsets in Flink's state using the Checkpoint mechanism. When Checkpointing is enabled, Flink automatically commits offsets after each successful Checkpoint, ensuring that the offsets committed to the Kafka Broker are consistent with the offsets in the Checkpoint state.

### Behavior during Flink task failure and recovery

When a Flink task fails, it can be recovered using Checkpoints or Savepoints:

1. - Automatic recovery: With Checkpointing enabled, Flink will automatically recover tasks from the most recent successful Checkpoint.

2. - Manual recovery: Users can choose to recover from a specific Savepoint or Checkpoint, accommodating different application scenarios.

During recovery, Flink uses the saved Offset to continue processing messages, ensuring exactly-once semantics. If the offset information does not match during recovery \(such as after a Kafka cluster reassignment), additional steps must be taken to ensure data consistency.

Below is an example code for recovering tasks from Savepoint and Checkpoint via command line:

```

# From Savepoint 
$ bin/flink run -s :savepointPath [:runArgs]

# From CheckPoint 
$ bin/flink run -s :checkpointMetaDataPath [:runArgs]

```

# Impact of Flink offset management on Kafka reassignment

During data reassignment, the Apache Kafka community provides a widely used tool—MirrorMaker2. One key feature of MirrorMaker2 during data reassignment is offset translation. Since the offset in Kafka is a unique identifier within a partition, the offsets are often different in different clusters. MirrorMaker2 can convert the Consumer Group offsets from the old cluster to the corresponding offsets in the new cluster to ensure that consumers' positions in the new cluster are consistent with their positions in the old cluster.

## Simplified reassignment process example

1. Setting up and starting MirrorMaker2:

    - Configure the connection between the source \(old) cluster and the target \(new) cluster.

    - Start MirrorMaker2 to perform data replication and checkpoint translation.

2. Offset Translation and Synchronization:

    - MirrorMaker2 translates the offset from the source cluster to the corresponding offset in the target cluster.

    - Consumer Groups in the target cluster can continue consuming from the last consumed position.

3. Switch Consumers to the New Cluster:

    - After completing the data migration and offset synchronization, disable the Consumer Group in the old cluster.

    - Start the Consumer Group in the new cluster, ensuring they consume from the correct offset.

## Issues with Flink State Management

After completing the above reassignment steps, starting Flink directly from the new cluster may pose some issues, as Flink's state information is saved in Checkpoint or Savepoint. This state information is typically based on the offsets of the old cluster. If a Flink task is initiated in the new cluster, the old offsets might not align with the data positions in the new cluster, leading to data processing confusion.

For example, assume you have a Flink task consuming real-time data from a Kafka cluster, and the last consumed message offset in a partition of the original cluster is 1050. After migrating to the new cluster, MirrorMaker2 translates the offsets so that the corresponding position of the consumer group in the new cluster is 950. If the Flink task is restored directly using a Checkpoint or Savepoint, Flink will attempt to consume from offset 1050. However, in the new cluster, offset 1050 might correspond to entirely different data. This can lead to the following scenarios:

1. Data Loss: If the new offset 1050 corresponds to data that has not yet been produced, Flink might skip some unprocessed data, leading to data loss.

2. Data Confusion:Due to the offset mismatch, the Flink task might process incorrect message sequences, resulting in confusing data processing outcomes.

This brings us to the challenge we face: How can we ensure that the Flink Connector can start consuming messages from the same point as before after reassigning the Kafka cluster, without missing any messages?

# Reassignment Solution

## Solution 1: Resetting the Offset by Modifying the Job's UID

#### Principle Explanation

In Flink, each operator has a UID that identifies its identity in state management. Savepoint and Checkpoint use the UID to manage the state of each operator. When we modify the UID of the Flink Kafka Consumer operator, Flink will treat it as a new operator, thereby ignoring the old state information. This allows the Flink Kafka Consumer to re-acquire the consumption offset from the new Kafka cluster, rather than relying on the offset information from the old Savepoint.

The advantage of this approach is that it allows for a quick reset of offsets and ensures that the Flink task starts consuming from the new offsets translated by MM2 in the new cluster, without being affected by the offsets of the old cluster. This way, we can conveniently reassign Kafka clusters without impacting the old data.

#### Applicable Scenarios

This method is particularly suitable for scenarios where Flink SQL-related operators are not used, and each Source and Sink operator in a Flink task is configured with a unique UID. It is ideal for situations where a quick reset of offsets is needed during the reassignment process. This approach minimizes the impact on old cluster data and is straightforward to execute.

## Solution 2: Resetting Offsets by Modifying Savepoint

Using Flink's State Processor API, Savepoints can be finely modified to reset offset information. This ensures that Flink tasks can correctly continue consuming data in the new Kafka cluster.

#### Principle Explanation

Flink's Savepoint is a snapshot of the job's state, preserving the state information of each operator. By using the State Processor API, we can delete or modify the state data of certain operators in the Savepoint. When we remove the state associated with the old operator UID and restart the job, Flink will not continue from the old state but will start consuming from the latest offset of the new Kafka cluster. Meanwhile, the states associated with other UIDs can still be loaded normally and will not be affected.

This method requires detailed operations on the Savepoint to ensure that the old state is correctly cleared or modified to avoid any data inconsistency issues. This approach is very flexible, allowing necessary state information to be retained while resetting the consumption offset.

#### Applicable Scenarios

This method is suitable for scenarios where offset submission is not enabled, UID is not configured, or complex scenarios involving SQL operators. Modifying the Savepoint is indeed a risky operation because improper handling may lead to state loss or data inconsistency. Therefore, this method requires precise management and adjustment of the Savepoint to ensure the correctness of each operator's state and the integrity of the data.

## Solution 3: Resetting Offset by Modifying the Topic Name

Directly modifying the Topic name is a simple and effective method. By ensuring that the Topic name in the new cluster is different from that in the old cluster, Flink jobs can start consuming data from a new position.

#### Principle Explanation

When we set a Topic name in the new cluster that is different from the old cluster, the Flink Kafka Consumer will treat this as a new data source and begin consuming data from the new Topic, without using the offset information in the SavePoint. This method avoids interference from the old consumption offset information and ensures that data consumption starts from the new correct position. Modifying the Topic name is a direct and effective method that does not require complex adjustments to the existing system.

#### Applicable Scenarios

This method is suitable for scenarios where subscription names can be flexibly adjusted. It is applicable to business scenarios such as data analysis and monitoring tasks, where the subscription configuration can be easily modified to adapt to new Topic names.

## Solution 4: Resetting Offsets by Reassigning Producers and Consumers

If there is no need to reassign retained data, you can choose to directly reassign producers and consumers. This approach can avoid dealing with the issue of offset mismatches.

#### Principle Analysis:

In this solution, the Job or client containing producer properties is first reassigned to the new Kafka cluster, so the new data will be written to the new Kafka cluster. Then, after the consumer has consumed all the data from the original cluster, the consumer is also reassigned to the new Kafka cluster for consumption.

This way, we can ensure that all new data is correctly written and consumed, while old data is ignored. To handle potential offset mismatch issues, we need to set the consumer's \`auto.offset.reset\` configuration to \`earliest\`. This way, when the Flink Kafka Consumer consumes messages, if the current maximum offset of the new cluster is less than the offset of the source cluster, the consumer will not be able to obtain messages through the source cluster offset and will automatically reset to the earliest offset to start consuming.

The advantage of this method is its simplicity and directness, without the need to handle complex offset and state management issues. However, its downside is that it cannot migrate retained data and is only applicable to the production and consumption of new data. Additionally, there is some downtime during the migration process.

#### Applicable Scenarios:

This method is suitable for scenarios where there is no need to migrate retained data and only new data production and consumption are concerned. For example, real-time data analysis and monitoring tasks usually only focus on the latest data and do not require processing historical data.

# The End

Migrating a Kafka cluster can be a complex and challenging task, but with proper planning and technical strategies, you can ensure continuity in data processing and high reliability.

Choosing the right solution can effectively address the issues of the Flink Connector correctly consuming messages after Kafka cluster reassignment, ensuring that Flink tasks run smoothly in the new cluster without data loss or processing errors. In practical applications, you can flexibly adjust and implement these solutions based on business requirements and technical conditions, allowing you to confidently handle the challenges brought by Kafka cluster reassignment.

We hope this article helps you understand and manage Flink checkpoints after Kafka cluster reassignment. If you have any questions or need further discussion, please feel free to contact us at any time.




