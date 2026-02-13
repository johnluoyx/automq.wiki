







## Comparison Conclusion

### 100x Efficiency Improvement

- **300 Times Faster Partition Reassignment Compared to Apache Kafka®:** AutoMQ's partition reassignment speed is approximately 300 times faster than Apache Kafka®. AutoMQ transforms Kafka’s high-risk routine operational tasks into automated, low-risk operations with minimal impact.

- **4 Minutes from Zero to 1 GiB/s Elasticity:** AutoMQ clusters can automatically scale from 0 MiB/s to 1 GiB/s within just 4 minutes. This allows the system to quickly scale out and respond to sudden traffic spikes.

- **200 Times More Efficient Cold Read Compared to Apache Kafka®:** With AutoMQ's read-write separation, the sending time is reduced by 200 times compared to Apache Kafka®, and the catch-up throughput is increased by 5 times. AutoMQ can easily handle scenarios such as online message burst absorption and offline batch processing.

### 10x Cost Savings

- **Twice the Throughput Limit Compared to Apache Kafka®:** With the same hardware specifications, AutoMQ's maximum throughput is twice that of Apache Kafka®, and the P999 latency for sending is only 1/4 of Apache Kafka®. In real-time stream processing scenarios, using AutoMQ can achieve faster results at a lower cost.

- **1/11th the Billing Cost Compared to Apache Kafka®:** AutoMQ fully leverages Auto Scaling and object storage, achieving an 11-fold cost reduction compared to Apache Kafka®. With AutoMQ, there is no need to provision capacity for peak usage, enabling true pay-as-you-go computing and storage.

## Testing Preparation

The benchmark is enhanced based on the Linux Foundation's OpenMessaging Benchmark to simulate real user scenarios with dynamic workloads. All test scenarios and configurations can be found in the [Github repository](https://github.com/AutoMQ/openmessaging-benchmark/).

### Configuration Parameters

AutoMQ defaults to flushing data to disk before responding, with the following configuration:

```

acks=all
flush.message=1

```


AutoMQ ensures high data durability through the EBS underlying multi-replica mechanism, eliminating the need for multi-replica configuration on the Kafka side.



Apache Kafka version 3.6.0 was chosen, and based on Confluent's recommendations, flush.message = 1 is not set. Instead, a three-replica memory asynchronous flush to disk is used to ensure data durability (power failures in data centers can cause data loss), with the following configuration:

```

acks=all
replicationFactor=3
min.insync.replicas=2

```

### Machine Specifications

From a cost-effectiveness perspective, smaller instance types with EBS are more advantageous than larger instances with SSD.

Using the example of small-scale r6in.large + EBS vs. large-scale i3en.2xlarge + SSD:

- i3en.2xlarge, 8 vCPUs, 64 GB memory, network baseline bandwidth of 8.4 Gbps, comes with two 2.5 TB NVMe SSDs, maximum disk throughput of 600 MB/s; price $0.9040/h.

- r6in.large * 5 + 5 TB EBS, 10 vCPUs, 80 GB memory, network baseline bandwidth of 15.625 Gbps, EBS baseline bandwidth of 625 MB/s; price (compute) 0.1743 * 5 + (storage) 0.08 * 5 * 1024 / 24 / 60 = $1.156/h.

At first glance, the price and performance of both options are quite similar. Considering that in actual production, we aim to retain data for a longer period, using i3en.2xlarge would require horizontally scaling the compute nodes to increase the storage space of the cluster, wasting compute resources. If we use r6in.large + EBS, we only need to adjust the capacity of EBS.

Therefore, from a cost and performance perspective, both AutoMQ and Apache Kafka choose r6in.large as the smallest elastic unit for Brokers, with storage options being GP3 type EBS and Standard S3.

- r6in.large: 2 vCPUs, 16 GB memory, network baseline bandwidth of 3.125 Gbps, EBS baseline bandwidth of 156.25 MB/s; price $0.1743/h.

- GP3 EBS: free tier includes 3000 IOPS, 125 MB/s bandwidth; price for storage $0.08 per GB per month, additional bandwidth $0.040 per MB/s per month, additional IOPS $0.005 per IOPS per month.

AutoMQ and Apache Kafka have different positioning for EBS:

- AutoMQ uses EBS as a write buffer, so EBS only needs to be configured with 3 GB of storage, and IOPS and bandwidth can use the free tier.

- Apache Kafka data is stored on EBS, and the EBS space is determined by the traffic and retention time of the specific test scenario. Additional EBS bandwidth of 31 MB/s can be purchased to further improve the unit cost throughput of Apache Kafka.

## 100x Efficiency Improvement

### Second-level Partition Reassignment

In a production environment, a Kafka cluster typically serves multiple businesses. The fluctuations in business traffic and partition distribution may cause cluster capacity shortages or machine hotspots. Kafka operators need to expand the cluster and reassign the hot partitions to idle nodes to ensure the availability of the cluster's service.

The time for partition reassignment determines emergency response and operational efficiency.

- The shorter the partition reassignment time, the shorter the time from cluster expansion to meeting capacity demands, and the shorter the service disruption time.

- The faster the partition reassignment, the less observation time for operators, allowing for quicker operational feedback and subsequent actions.


300x efficiency improvement: AutoMQ compared to Apache Kafka reduces the 30 GiB partition reassignment time from 12 minutes to 2.2 seconds.



#### Testing

This test measures the reassignment time and impact of moving a 30 GiB partition from one node to another, where no replica of the partition exists, under regular send/consume traffic conditions for both AutoMQ and Apache Kafka. The specific test scenarios are:

1. Two r6in.large instances as brokers, on which:

    - Create a single-partition, single-replica Topic A with continuous read/write throughput of 40 MiB/s.

    - Create a four-partition, single-replica Topic B with continuous read/write throughput of 10 MiB/s as background traffic.

2. After 13 minutes, reassign the only partition of Topic A to another node, with a reassignment throughput limit of 100 MiB/s.


Each Apache Kafka broker additionally mounts a 320GB 156MiB/s gp3 EBS for data storage.



Driver files: [apache-kafka-driver.yaml](https://github.com/AutoMQ/openmessaging-benchmark/blob/main/driver-kafka/kafka-driver.yaml), [automq-for-kafka-driver.yaml](https://github.com/AutoMQ/openmessaging-benchmark/blob/main/driver-automq-for-kafka/driver.yaml)

Load file: [partition-reassignment.yaml](https://github.com/AutoMQ/openmessaging-benchmark/blob/main/driver-automq-for-kafka/workloads/partition-reassignment.yaml)

AutoMQ installation configuration file: [partition-reassignment.yaml](https://github.com/AutoMQ/openmessaging-benchmark/blob/main/driver-automq-for-kafka/amq-install/partition-reassignment.yaml.tpl)


| Comparison<br/> | AutoMQ<br/> | Apache Kafka<br/> |
| - | - | - |
| Reassignment duration<br/> | 2.2s<br/> | 12min<br/> |
| Reassignment impact<br/> | Maximum send latency 2.2s<br/> | Continuous send latency jitter 1ms ~ 90ms within 12min<br/> |


![](https://image.automq.com/wiki/docs/benchmarks/benchmark-automq-vs-apache-kafka/1.png)



#### Analysis

AutoMQ partition reassignment only requires uploading buffered data in EBS to S3 to safely open on the new node. Uploading 500 MiB of data typically completes within 2 seconds. The reassignment duration of an AutoMQ partition is independent of the partition's data size, averaging around 1.5 seconds. During reassignment, AutoMQ partitions return a *NOT_LEADER_OR_FOLLOWER* error code to the client. Once reassignment completes, the client updates to the new Topic routing table and internally retries sending to the new node, causing a temporary increase in send latency for that partition, which returns to normal levels post-reassignment.

Apache Kafka partition reassignment involves copying the partition replicas to new nodes. While copying historical data, it also needs to catch up with new incoming data. The reassignment duration is calculated as the partition data size divided by (reassignment throughput limit minus partition write throughput). In actual production environments, partition reassignment typically takes hours. For instance, in this test, reassigning a 30 GiB partition took 12 minutes. Besides the long reassignment duration, Apache Kafka reassignment requires reading cold data from the hard disk. Even with throttling set, it can still cause latency jitter by competing for page cache, affecting service quality, as indicated by the green curve fluctuations in the figure.

### 0 -> 1 GiB/s Extreme Elasticity

Kafka operators usually prepare Kafka cluster capacity based on historical experience. However, unexpected popular events and activities can cause a sudden surge in cluster traffic. In such cases, it is essential to quickly scale out the cluster and self-balance partitions to handle the sudden traffic spike.


Extreme Elasticity, AutoMQ cluster auto-emergency elasticity from 0 MiB/s to 1 GiB/s takes only 4 minutes.



#### Testing

The purpose of this test is to measure the emergency auto-scaling elasticity feature of AutoMQ, automatically scaling from 0 MiB/s to 1 GiB/s. The specific test scenario is as follows:

1. The cluster initially has only one Broker, with the auto-scaling emergency elasticity capacity set to 1 GiB/s, and a 1000-partition Topic is created.

2. Start OpenMessaging, directly setting the send traffic to 1 GiB/s.

Driver files: [apache-kafka-driver.yaml](https://github.com/AutoMQ/openmessaging-benchmark/blob/main/driver-kafka/kafka-driver.yaml), [automq-for-kafka-driver.yaml](https://github.com/AutoMQ/openmessaging-benchmark/blob/main/driver-automq-for-kafka/driver.yaml)

Load file: [emergency-scaling.yaml](https://github.com/AutoMQ/openmessaging-benchmark/blob/main/driver-automq-for-kafka/workloads/emergency-scaling.yaml)

AutoMQ installation configuration file: [emergency-scaling.yaml](https://github.com/AutoMQ/openmessaging-benchmark/blob/main/driver-automq-for-kafka/amq-install/emergency-scaling.yaml.tpl)


| Analysis Items<br/> | Monitoring and Alerting<br/> | Bulk Expansion<br/> | Auto Balancing<br/> | Total<br/> |
| - | - | - | - | - |
| 0 -\> 1 GiB/s Elasticity Time<br/> | 70s<br/> | 80s<br/> | 90s<br/> | 4min<br/> |


![](https://image.automq.com/wiki/docs/benchmarks/benchmark-automq-vs-apache-kafka/2.png)



#### Analysis

The cluster capacity of AutoMQ is typically maintained at 80% using the target tracking strategy of Auto Scaling. In unexpected traffic surge scenarios, the target tracking strategy may fail to meet capacity demands promptly. Auto Scaling provides an emergency strategy that elastically scales the cluster to the target capacity when the cluster water level exceeds 90%.

In this test, the emergency strategy of Auto Scaling scaled the cluster capacity to the target capacity in just 4 minutes:

- 70s: AWS CloudWatch monitoring has a maximum precision of 1 minute. It collects data indicating that the cluster's water level exceeds 90% and triggers an alarm.

- 80s: AWS scales out the nodes to the target capacity in batch mode, and the Broker completes node registration.

- 90s: AutoMQ's Auto Balancing detects traffic imbalance among nodes and completes automatic traffic self-balancing.

- The cluster capacity meets the requirement of 1 GiB/s, and the send latency returns to the baseline.

### Catch-up Read

Catch-up read is a common scenario in messaging and streaming systems:

- For messaging, messages are often used for decoupling and smoothing traffic spikes between services. Smoothing traffic spikes requires the message queue to buffer the data sent by upstream services, allowing downstream services to consume slowly. In this case, the downstream services are reading catch-up data, which is cold data not in memory.

- For streaming, periodic batch processing tasks need to start scanning and computing data from several hours or even a day ago.

- Additional failure scenarios include a consumer crashing and being offline for several hours before coming back online, and consumer logic issues that, once fixed, require replaying historical data.

Catch-up reads mainly focus on two points:

- Speed of catch-up reads: The faster the catch-up read speed, the quicker the consumer can recover from failure, and the quicker batch processing tasks can produce analytical results.

- Isolation of reads and writes: Catch-up reads should ideally not affect the production rate and latency.


200x efficiency improvement: AutoMQ’s read-write separation compared to Apache Kafka in catch-up read scenarios reduces the send latency from 800ms to 3ms and catch-up time from 215 minutes to 42 minutes.



#### Testing

This test measures the catch-up read performance of AutoMQ and Apache Kafka under the same cluster scale. The test scenario is as follows:

1. A cluster deployment of 20 Brokers, creating a Topic with 1000 partitions.

2. Continuously send data at a throughput of 800 MiB/s.

3. After sending 4 TiB of data, start the consumer to consume from the earliest offset.


Apache Kafka® attaches an additional 1000GB 156MiB/s gp3 EBS to each broker for data storage.



Driver files: [apache-kafka-driver.yaml](https://github.com/AutoMQ/openmessaging-benchmark/blob/main/driver-kafka/kafka-driver.yaml), [automq-for-kafka-driver.yaml](https://github.com/AutoMQ/openmessaging-benchmark/blob/main/driver-automq-for-kafka/driver.yaml)

Workload files: [catch-up-read.yaml](https://github.com/AutoMQ/openmessaging-benchmark/blob/main/driver-automq-for-kafka/workloads/catch-up-read.yaml)

AutoMQ installation configuration file: [catch-up-read.yaml](https://github.com/AutoMQ/openmessaging-benchmark/blob/main/driver-automq-for-kafka/amq-install/catch-up-read.yaml.tpl)


| Comparison Item<br/> | Latency during catch-up read<br/> | Impact on send throughput during catch-up read<br/> | Peak throughput during catch-up read<br/> |
| - | - | - | - |
| AutoMQ<br/> | Less than 3ms<br/> | Read-write isolation, maintains 800 MiB/s<br/> | 2500 ~ 2700 MiB/s<br/> |
| Apache Kafka<br/> | Approximately 800ms<br/> | Mutually affecting, dropping to 150 MiB/s<br/> | 2600 to 3000 MiB/s (at the cost of write throughput)<br/>


![](https://image.automq.com/wiki/docs/benchmarks/benchmark-automq-vs-apache-kafka/3.png)




![](https://image.automq.com/wiki/docs/benchmarks/benchmark-automq-vs-apache-kafka/4.png)





#### Analysis

- With the same cluster size, during catch-up reads, AutoMQ's send throughput remains unaffected, whereas Apache Kafka's send throughput drops by 80%. This is because Apache Kafka reads from disk during catch-up reads and lacks IO isolation, which occupies AWS EBS read/write bandwidth, reducing write bandwidth and consequently send throughput. In contrast, AutoMQ separates read and write operations; during catch-up reads, it reads from object storage rather than disk, thereby not occupying read/write bandwidth and not affecting send throughput.

- With the same cluster size, during catch-up reads, AutoMQ's average send latency increases by approximately 0.4 ms compared to sending only, while Apache Kafka's latency soars by approximately 800 ms. The reasons for the increased send latency in Apache Kafka are twofold: firstly, as previously mentioned, catch-up reads occupy AWS EBS read/write bandwidth, leading to reduced write throughput and increased latency; secondly, reading cold data from the disk during catch-up reads pollutes the page cache, similarly increasing write latency.

- It is worth noting that during catch-up reads of 4 TiB data, AutoMQ took 42 minutes, while Apache Kafka took 29 minutes. The shorter duration for Apache Kafka is due to two factors:

    - During catch-up reads, Apache Kafka's send throughput drops by 80%, reducing the amount of data it needs to catch up.

    - Apache Kafka lacks IO isolation, sacrificing send throughput to improve read throughput.

  Assuming Apache Kafka had IO isolation, i.e., performing reads while ensuring send throughput as much as possible, the calculation is as follows:

    - Assuming that the send rate of Apache Kafka® during a catch-up read is 700 MiB/s, considering the three-replica write takes up EBS bandwidth of 700 MiB/s * 3 = 2100 MiB/s.

    - The total EBS bandwidth in the cluster is 156.25 MiB/s * 20 = 3125 MiB/s.

    - The bandwidth available for reading is 3125 MiB/s - 2100 MiB/s = 1025 MiB/s.

    - In a scenario where reading and sending occur simultaneously during a catch-up read, reading 4 TiB of data would take 4 TiB * 1024 GiB/TiB * 1024 MiB/GiB / (1025 MiB/s - 700 MiB/s) / 60 s/min = 215 min.

  Apache Kafka® would need 215 minutes to catch up and read 4 TiB of data without significantly impacting the send operations, which is 5 times longer than AutoMQ.

## 10x Cost Savings

The cost of Kafka primarily consists of computation and storage. AutoMQ has theoretically optimized these two aspects to achieve the lowest cloud costs, resulting in a 10x cost saving compared to Apache Kafka®:

- Computation

    - Spot instances save up to 90%: AutoMQ benefits from broker statelessness, enabling large-scale use of spot instances to save on single-node computing costs.

    - High durability with EBS multi-replica saves up to 66%: AutoMQ ensures high data durability through EBS multi-replicas. Compared to ISR triple-replica, computing instances can perform up to 3x more efficiently.

    - Auto Scaling: AutoMQ uses target tracking policies to scale the cluster in real-time according to cluster traffic.

- Storage

    - Object storage saves up to 93%: AutoMQ stores almost all data in object storage, saving up to 93% on storage costs compared to triple-replica EBS.

### Fixed Size


AutoMQ's maximum throughput is 2x that of Apache Kafka, with P999 send latency being 1/4 of Apache Kafka's.



#### Testing

This test measures the performance and throughput limits of AutoMQ and Apache Kafka under the same cluster size but different traffic scales. The test scenarios are as follows:

1. Deploy a cluster with 23 Brokers and create a Topic with 1000 partitions.

2. Initiate 500 MiB/s and 1 GiB/s of 1:1 read-write traffic; additionally, test the maximum throughput for both (AutoMQ 2200 MiB/s, Apache Kafka 1100 MiB/s).

Each Apache Kafka broker additionally mounts a 500GB 156MiB/s gp3 EBS for data storage.

Driver files: [apache-kafka-driver.yaml](https://github.com/AutoMQ/openmessaging-benchmark/blob/main/driver-kafka/kafka-driver.yaml), [automq-for-kafka-driver.yaml](https://github.com/AutoMQ/openmessaging-benchmark/blob/main/driver-automq-for-kafka/driver.yaml)

Workload files: [tail-read-500m.yaml](https://github.com/AutoMQ/openmessaging-benchmark/blob/main/driver-automq-for-kafka/workloads/tail-read-500m.yaml), [tail-read-1024m.yaml](https://github.com/AutoMQ/openmessaging-benchmark/blob/main/driver-automq-for-kafka/workloads/tail-read-1024m.yaml), [tail-read-1100m.yaml](https://github.com/AutoMQ/openmessaging-benchmark/blob/main/driver-automq-for-kafka/workloads/tail-read-1100m.yaml), [tail-read-2200m.yaml](https://github.com/AutoMQ/openmessaging-benchmark/blob/main/driver-automq-for-kafka/workloads/tail-read-2200m.yaml)

AutoMQ installation configuration file: [tail-read.yaml](https://github.com/AutoMQ/openmessaging-benchmark/blob/main/driver-automq-for-kafka/amq-install/tail-read.yaml.tpl)


| Comparison Item<br/> | Maximum Throughput<br/> | 500 MiB/s Send Latency P999<br/> | 1 GiB/s Send Latency P999<br/> |
| - | - | - | - |
| AutoMQ<br/> | 2200 MiB/s<br/> | 13.829 ms<br/> | 25.492 ms<br/> |
| Apache Kafka<br/> | 1100 MiB/s<br/> | 55.401 ms<br/> | 119.033 ms<br/> |


![](https://image.automq.com/wiki/docs/benchmarks/benchmark-automq-vs-apache-kafka/5.png)




![](https://image.automq.com/wiki/docs/benchmarks/benchmark-automq-vs-apache-kafka/6.png)



Detailed data on transmission latency and E2E latency:

<table>
  
<thead><tr>
<th colspan="1" rowspan="1">Pub Latency(ms)<br/></th>
<th colspan="2" rowspan="1">500 MiB/s<br/></th>
<th colspan="2" rowspan="1">1 GiB/s<br/></th>
<th colspan="2" rowspan="1">Throughput Limit<br/></th>
</tr></thead>
<tbody>

<tr>
<td colspan="1" rowspan="1">Comparison Item<br/></td>
<td colspan="1" rowspan="1">AutoMQ<br/></td>
<td colspan="1" rowspan="1">Apache Kafka<br/></td>
<td colspan="1" rowspan="1">AutoMQ<br/></td>
<td colspan="1" rowspan="1">Apache Kafka<br/></td>
<td colspan="1" rowspan="1">AutoMQ 2200 MiB/s<br/></td>
<td colspan="1" rowspan="1">Apache Kafka 1100 MiB/s<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1">AVG<br/></td>
<td colspan="1" rowspan="1">2.116<br/></td>
<td colspan="1" rowspan="1">1.832<br/></td>
<td colspan="1" rowspan="1">2.431<br/></td>
<td colspan="1" rowspan="1">3.901<br/></td>
<td colspan="1" rowspan="1">5.058<br/></td>
<td colspan="1" rowspan="1">4.591<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1">P50<br/></td>
<td colspan="1" rowspan="1">1.953<br/></td>
<td colspan="1" rowspan="1">1.380<br/></td>
<td colspan="1" rowspan="1">2.118<br/></td>
<td colspan="1" rowspan="1">2.137<br/></td>
<td colspan="1" rowspan="1">3.034<br/></td>
<td colspan="1" rowspan="1">2.380<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1">P75<br/></td>
<td colspan="1" rowspan="1">2.271<br/></td>
<td colspan="1" rowspan="1">1.618<br/></td>
<td colspan="1" rowspan="1">2.503<br/></td>
<td colspan="1" rowspan="1">3.095<br/></td>
<td colspan="1" rowspan="1">3.906<br/></td>
<td colspan="1" rowspan="1">3.637<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1">P95<br/></td>
<td colspan="1" rowspan="1">2.997<br/></td>
<td colspan="1" rowspan="1">2.618<br/></td>
<td colspan="1" rowspan="1">3.859<br/></td>
<td colspan="1" rowspan="1">8.254<br/></td>
<td colspan="1" rowspan="1">9.555<br/></td>
<td colspan="1" rowspan="1">10.951<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1">P99<br/></td>
<td colspan="1" rowspan="1">6.368<br/></td>
<td colspan="1" rowspan="1">12.274<br/></td>
<td colspan="1" rowspan="1">8.968<br/></td>
<td colspan="1" rowspan="1">50.762<br/></td>
<td colspan="1" rowspan="1">37.373<br/></td>
<td colspan="1" rowspan="1">60.207<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1">P999<br/></td>
<td colspan="1" rowspan="1">13.829<br/></td>
<td colspan="1" rowspan="1">55.401<br/></td>
<td colspan="1" rowspan="1">25.492<br/></td>
<td colspan="1" rowspan="1">119.033<br/></td>
<td colspan="1" rowspan="1">331.729<br/></td>
<td colspan="1" rowspan="1">134.814<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1">P9999<br/></td>
<td colspan="1" rowspan="1">32.467<br/></td>
<td colspan="1" rowspan="1">76.304<br/></td>
<td colspan="1" rowspan="1">65.24<br/></td>
<td colspan="1" rowspan="1">233.89<br/></td>
<td colspan="1" rowspan="1">813.415<br/></td>
<td colspan="1" rowspan="1">220.280<br/></td>
</tr>

</tbody>

</table>


<table>
  
<thead><tr>
<th colspan="1" rowspan="1">E2E Latency(ms)<br/></th>
<th colspan="2" rowspan="1">1 GiB/s<br/></th>
<th colspan="2" rowspan="1">Throughput Limit<br/></th>
</tr></thead>
<tbody>

<tr>
<td colspan="1" rowspan="1">Comparison Item<br/></td>
<td colspan="1" rowspan="1">AutoMQ<br/></td>
<td colspan="1" rowspan="1">Apache Kafka<br/></td>
<td colspan="1" rowspan="1">AutoMQ 2200 MiB/s<br/></td>
<td colspan="1" rowspan="1">Apache Kafka 1100 MiB/s<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1">AVG<br/></td>
<td colspan="1" rowspan="1">4.405<br/></td>
<td colspan="1" rowspan="1">4.786<br/></td>
<td colspan="1" rowspan="1">6.858<br/></td>
<td colspan="1" rowspan="1">5.477<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1">P50<br/></td>
<td colspan="1" rowspan="1">3.282<br/></td>
<td colspan="1" rowspan="1">3.044<br/></td>
<td colspan="1" rowspan="1">4.828<br/></td>
<td colspan="1" rowspan="1">3.318<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1">P75<br/></td>
<td colspan="1" rowspan="1">3.948<br/></td>
<td colspan="1" rowspan="1">4.108<br/></td>
<td colspan="1" rowspan="1">6.270<br/></td>
<td colspan="1" rowspan="1">4.678<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1">P95<br/></td>
<td colspan="1" rowspan="1">10.921<br/></td>
<td colspan="1" rowspan="1">9.514<br/></td>
<td colspan="1" rowspan="1">12.510<br/></td>
<td colspan="1" rowspan="1">11.946<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1">P99<br/></td>
<td colspan="1" rowspan="1">26.610<br/></td>
<td colspan="1" rowspan="1">51.531<br/></td>
<td colspan="1" rowspan="1">34.350<br/></td>
<td colspan="1" rowspan="1">60.272<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1">P999<br/></td>
<td colspan="1" rowspan="1">53.407<br/></td>
<td colspan="1" rowspan="1">118.142<br/></td>
<td colspan="1" rowspan="1">345.055<br/></td>
<td colspan="1" rowspan="1">133.056<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1">P9999<br/></td>
<td colspan="1" rowspan="1">119.254<br/></td>
<td colspan="1" rowspan="1">226.945<br/></td>
<td colspan="1" rowspan="1">825.883<br/></td>
<td colspan="1" rowspan="1">217.076<br/></td>
</tr>

</tbody>

</table>

#### Analysis

1. Under the same cluster size, AutoMQ's maximum throughput is twice that of Apache Kafka.

AutoMQ ensures high data durability through multiple replicas based on EBS, without unnecessary replication at the upper layer, whereas Apache Kafka ensures data durability through ISR with three replicas. Assuming no CPU and network bottlenecks, both AutoMQ and Apache Kafka fully utilize disk bandwidth, and AutoMQ's theoretical throughput limit is three times that of Apache Kafka.

In this test, AutoMQ's CPU usage is higher than Apache Kafka's due to the need to upload data to S3, causing AutoMQ to hit the CPU bottleneck first. With 23 r6in.large instances, the total disk bandwidth limit is 3588 MB/s. Apache Kafka's theoretical maximum throughput with three replicas is 1196 MB/s, causing Apache Kafka to hit the disk bottleneck first. Ultimately, the maximum throughput tested shows AutoMQ is twice that of Apache Kafka.



2. Under the same cluster size and traffic (500 MiB/s), AutoMQ's P999 send latency is one-fourth of Apache Kafka's. Even at double the traffic (500 MiB/s to 1024 MiB/s), AutoMQ's P999 send latency is still half of Apache Kafka's.

- AutoMQ uses Direct IO to bypass the file system and write directly to EBS raw devices, eliminating file system overhead and providing more stable sending latency.

- Apache Kafka uses Buffered IO to write data to the page cache. Once the data is in the page cache, it is considered successfully written, and the operating system flushes dirty pages to the hard drive in the background. File system overhead, consumer cold reads, and page cache misses can all contribute to sending latency jitter.



When scaled to a throughput of 1 GiB/s, AutoMQ offers up to 20x computational cost savings and 10x storage cost savings compared to Apache Kafka.

- Computation: AutoMQ uses EBS solely as a write buffer for S3, uploading data to S3 during shutdown within 30 seconds. Therefore, AutoMQ can fully leverage Spot instances, which are up to 90% cheaper than On-Demand instances. Combined with AutoMQ's per-node throughput being twice that of Apache Kafka, AutoMQ can achieve up to 20x computational cost savings compared to Apache Kafka.

- Storage: Almost all data in AutoMQ is stored in S3, which charges based on the actual data stored. Apache Kafka, on the other hand, stores data with three hard drive replicas and typically reserves at least 20% additional hard drive space in production environments. This results in AutoMQ offering storage cost savings of up to 1 / (S3 unit price 0.023 / (3 replicas * 0.08 EBS unit price / 0.8 hard drive utilization)) = 13x compared to Apache Kafka. Adding the cost of S3 API calls, AutoMQ ultimately offers up to 10x storage cost savings compared to Apache Kafka.



Additionally, in extreme throughput tests, Apache Kafka maxes out hard drive bandwidth. In production environments, additional hard drive bandwidth must be reserved for partition reassignments and cold data catch-up reads, resulting in a lower write utilization limit. In contrast, AutoMQ reads catch-up data from S3 using network bandwidth, enabling a separation of read and write operations. This allows all hard drive bandwidth to be dedicated to writes, with the production write utilization limit matching that of the tests.

### Auto Scaling


With up to 11x extreme cost savings, AutoMQ fully utilizes Auto Scaling and object storage to achieve true pay-per-use for both computation and storage.



#### Testing

This test simulates production peak and valley loads, measuring the cost and performance of AutoMQ under an Auto Scaling target tracking policy. The test scenario is as follows:

1. Install the cluster on AWS using the AutoMQ Installer.

2. Create a Topic with 256 partitions and a retention time of 24 hours.

3. Perform load testing with dynamic traffic at a 1:1 read/write ratio as follows:

    1. Steady traffic at 40 MiB/s.

    2. Traffic increases from 12:00 to 12:30 to 800 MiB/s, and returns to 40 MiB/s by 13:00.

    3. Traffic increases from 18:00 to 18:30 to 1200 MiB/s, and returns to 40 MiB/s by 19:00.



Driver files: [apache-kafka-driver.yaml](https://github.com/AutoMQ/openmessaging-benchmark/blob/main/driver-kafka/kafka-driver.yaml), [automq-for-kafka-driver.yaml](https://github.com/AutoMQ/openmessaging-benchmark/blob/main/driver-automq-for-kafka/driver.yaml)

Load file: [auto-scaling.yaml](https://github.com/AutoMQ/openmessaging-benchmark/blob/main/driver-automq-for-kafka/workloads/auto-scaling.yaml)

AutoMQ installation configuration file: [auto-scaling.yaml](https://github.com/AutoMQ/openmessaging-benchmark/blob/main/driver-automq-for-kafka/amq-install/auto-scaling.yaml.tpl)



Cost comparison between AutoMQ and Apache Kafka under the same workload:


| Cost Category<br/> | Apache Kafka \(USD / month)<br/> | AutoMQ \(USD / month)<br/> | Multiplier<br/> |
| - | - | - | - |
| Compute<br/> | 3,054.26<br/> | 201.46<br/> | 15.2<br/> |
| Storage<br/> | 2,095.71<br/> | 257.38<br/> | 8.1<br/> |
| Total<br/> | 5,149.97<br/> | 458.84<br/> | 11.2<br/> |


![](https://image.automq.com/wiki/docs/benchmarks/benchmark-automq-vs-apache-kafka/7.png)





#### Analysis

This test was conducted on AWS East Coast with a cost bill calculated on a pay-as-you-go basis for both compute and storage:

- Compute: Compute nodes dynamically scale in and out based on cluster traffic under the Auto Scaling target tracking policy, maintaining the cluster utilization at 80% on a minute-level basis (AWS monitoring alerts progress on a minute-level basis, with monitoring delays resulting in a tracking accuracy of around 2 minutes).

- Storage: Most of the data is stored on S3, with storage costs primarily consisting of S3 storage fees and S3 API call fees. S3 storage fees are positively correlated with the amount of data written and the duration of data retention, while S3 API call fees are positively correlated with the amount of data written. Both S3 storage fees and S3 API call fees are billed on a pay-as-you-go basis.



If using Apache Kafka® to build a three-replica cluster to handle a daily peak traffic of 1 GiB/s, under the same traffic model, Apache Kafka® would cost at least the following per month:

- Compute: Difficulty in dynamic scaling requires preparing capacity for peak traffic, with Broker costs calculated as r6in.large at a rate of $0.17433 per hour * 730 hours per month * 23 instances = $2927.00.

- Storage:

    - Storage costs: (total data volume 6890.625 GB x 3 replicas / 80% disk utilization) x EBS rate $0.08/GB per month = $2067.19.

    - Storage bandwidth costs: Bandwidth rate $0.04/MB x additional purchased bandwidth 31MB/s x 23 EBS volumes = $28.52.

<table>
  
<thead><tr>
<th colspan="2" rowspan="1">Cost Category<br/></th>
<th colspan="1" rowspan="1">Apache Kafka (USD / month)<br/></th>
<th colspan="1" rowspan="1">AutoMQ (USD / month)<br/></th>
<th colspan="1" rowspan="1">Multiplier<br/></th>
</tr></thead>
<tbody>

<tr>
<td colspan="1" rowspan="3">Compute<br/></td>
<td colspan="1" rowspan="1">Controller<br/></td>
<td colspan="1" rowspan="1">127.26<br/></td>
<td colspan="1" rowspan="1">127.26<br/></td>
<td colspan="1" rowspan="1">1.0<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1">Broker<br/></td>
<td colspan="1" rowspan="1">2,927.00<br/></td>
<td colspan="1" rowspan="1">74.20<br/></td>
<td colspan="1" rowspan="1">39.4<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1">Total<br/></td>
<td colspan="1" rowspan="1">3,054.26<br/></td>
<td colspan="1" rowspan="1">201.46<br/></td>
<td colspan="1" rowspan="1">15.2<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="5">Storage<br/></td>
<td colspan="1" rowspan="1">EBS Storage<br/></td>
<td colspan="1" rowspan="1">2,067.19<br/></td>
<td colspan="1" rowspan="1">0.43<br/></td>
<td colspan="1" rowspan="1">-<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1">EBS Throughput<br/></td>
<td colspan="1" rowspan="1">28.52<br/></td>
<td colspan="1" rowspan="1">-<br/></td>
<td colspan="1" rowspan="1">-<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1">S3 Storage<br/></td>
<td colspan="1" rowspan="1">-<br/></td>
<td colspan="1" rowspan="1">158.48<br/></td>
<td colspan="1" rowspan="1">-<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1">S3 API<br/></td>
<td colspan="1" rowspan="1">-<br/></td>
<td colspan="1" rowspan="1">98.47<br/></td>
<td colspan="1" rowspan="1">-<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1">Total<br/></td>
<td colspan="1" rowspan="1">2,095.71<br/></td>
<td colspan="1" rowspan="1">257.38<br/></td>
<td colspan="1" rowspan="1">8.1<br/></td>
</tr>

<tr>
<td colspan="2" rowspan="1">Total<br/></td>
<td colspan="1" rowspan="1">5,149.97<br/></td>
<td colspan="1" rowspan="1">458.84<br/></td>
<td colspan="1" rowspan="1">11.2<br/></td>
</tr>

</tbody>

</table>

## Summary

This benchmark demonstrates the significant optimizations AutoMQ achieves in efficiency and cost savings after reshaping Kafka for the cloud:

1. 100x Efficiency Improvement:

    1. In partition reassignment scenarios, AutoMQ reduces the 30GB partition reassignment time from Apache Kafka's 12 minutes to just 2.2 seconds, achieving a 300x efficiency improvement.

    1. With extreme elasticity, AutoMQ can automatically scale-out from 0 to 1 GiB/s in just 4 minutes to meet the target capacity.

    1. In historical data catch-up read scenarios, AutoMQ's read-write separation optimizes average send latency by 200x, reducing it from 800ms to 3ms, and catch-up read throughput is 5 times that of Apache Kafka.

2. 10x Cost Savings:

    1. At a fixed scale, AutoMQ's throughput ceiling reaches up to 2200 MiB/s, which is double that of Apache Kafka. Additionally, the send time P999 is only 1/4 that of Apache Kafka.

    1. In dynamic load scenarios ranging from 40 MiB/s to 1200 MiB/s, AutoMQ's auto-scaling feature saves a significant amount of computing resources during off-peak periods. Real-world tests show that AutoMQ achieves an 11x reduction in billing costs compared to Apache Kafka.



## Additional Notes

- AutoMQ supports instances using AWS Graviton, and the performance comparison results are also applicable to Graviton-supported instances.


