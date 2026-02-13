







# Overview

As organizations seek more efficient and cost-effective alternatives to Apache Kafka, two prominent solutions have emerged: AutoMQ and Redpanda. Both platforms aim to address Kafka's challenges while offering improved performance, cost savings, and operational simplicity. This report provides a detailed comparison of these alternatives, analyzing their architectures, performance characteristics, compatibility, and cost-effectiveness.

# Architectural Foundations

## AutoMQ: Cloud-Native Storage Separation

AutoMQ represents a fundamental reimagining of Kafka's architecture for cloud environments. Inspired by Snowflake, AutoMQ decouples compute from storage, leveraging shared cloud storage systems like Amazon S3 alongside stateless brokers\[1\]\[14\].

This architectural approach allows AutoMQ to:

- Offload data persistence entirely to cloud storage services

- Maintain stateless brokers that can be quickly scaled

- Eliminate expensive broker replication

- Minimize cross-zone networking costs\[3\]

AutoMQ's architecture incorporates both Write-Ahead Logging \(WAL) storage and object storage, storing all data in object storage in near real-time\[13\]. This shared storage architecture makes the entire broker node completely stateless, enabling operations like second-level partition reassignment and automatic scaling\[13\].

![](https://image.automq.com/wiki/blog/kafka-alternative-automq-vs-redpanda/1.png)



## Redpanda: Modern C\+\+ Implementation

Redpanda takes a different approach, completely rewriting Kafka in C\+\+ while maintaining protocol compatibility\[10\]\[11\]. This implementation eliminates dependencies on JVM and ZooKeeper, resulting in:

- Thread-per-core parallelism with CPU core pinning

- Elimination of lock contention and context switching

- Removal of JVM garbage collection overhead

- Replacement of ZooKeeper with Raft consensus

- Single-binary deployment\[8\]\[17\]

Redpanda retains a more traditional architecture compared to AutoMQ, still relying primarily on local storage for performance, though its Enterprise edition offers tiered storage capabilities\[17\]\[18\].

# Performance Characteristics

## Latency and Throughput

Both systems claim significant performance improvements over Apache Kafka, but with different benchmarks:


| **Metric**<br/> | **AutoMQ**<br/> | **Redpanda**<br/> | **Apache Kafka**<br/> |
| - | - | - | - |
| Publisher Latency \(P99)<br/> | Single-digit ms\[13\]<br/> | Claims 10x faster than Kafka\[17\]<br/> | \>620ms \(under high load)\[13\]<br/> |
| Throughput Capacity<br/> | High with fewer machines\[14\]<br/> | Claims to handle 1GB/s with 3 nodes vs Kafka's 9 nodes\[17\]<br/> | Requires more nodes for equivalent throughput\[17\]<br/> |
| Resource Efficiency<br/> | Optimizes cloud resources<br/> | Maximizes hardware usage<br/> | Requires significant overprovisioning\[1\]\[17\]<br/> |

Redpanda's performance advantages stem primarily from its C\+\+ implementation and thread-per-core architecture, while AutoMQ achieves its performance through cloud-optimized storage separation and reduced network overhead\[8\]\[13\].

## Scalability and Elasticity

The platforms differ significantly in their approach to scaling:


| **Feature**<br/> | **AutoMQ**<br/> | **Redpanda**<br/> | **Apache Kafka**<br/> |
| - | - | - | - |
| Scale in/out<br/> | In seconds\[13\]<br/> | In hours \(Community), In seconds \(Enterprise)\[13\]\[15\]<br/> | In hours/days\[13\]<br/> |
| Partition Reassignment<br/> | In seconds\[13\]<br/> | In hours \(Community), In seconds \(Enterprise)\[13\]\[15\]<br/> | In hours/days\[13\]<br/> |
| Continuous Self-Balancing<br/> | Yes\[13\]<br/> | Yes\[17\]<br/> | No \(requires Cruise Control)\[13\]<br/> |
| Spot Instance Support<br/> | Yes\[13\]<br/> | Limited \(claimed)\[13\]\[15\]<br/> | No\[13\]<br/> |

AutoMQ's stateless broker architecture enables significantly faster scaling operations, while Redpanda's Enterprise edition provides more advanced scaling capabilities compared to its Community version\[13\]\[15\].

# Kafka Compatibility

Both solutions maintain compatibility with Kafka's API, but with important distinctions:

## AutoMQ: "Native Kafka" Implementation

AutoMQ maintains what it calls "Native Kafka" compatibility, extensively reusing Kafka's original code while modifying only the underlying storage layer to be S3-based\[6\]\[14\]. This approach ensures:

- 100% compatibility with Apache Kafka\[14\]

- No need for business systems to upgrade during migration

- Ability to leverage existing Kafka tooling and ecosystems\[6\]

## Redpanda: "Kafka Protocol" Compatibility

Redpanda implements the Kafka protocol from scratch in C\+\+, providing what it terms "Kafka Protocol" compatibility\[15\]. This means:

- Clients can connect to Redpanda using standard Kafka clients

- Existing Kafka applications can typically use Redpanda without modification

- Redpanda speaks "only Kafka" in terms of protocols\[7\]\[15\]

Both platforms strive to make migration from Kafka as seamless as possible, though AutoMQ's reuse of Kafka code potentially offers higher compatibility in edge cases.

# Cost-Effectiveness

## Infrastructure Costs

Both platforms claim significant cost savings compared to Apache Kafka, but through different mechanisms:


| **Cost Factor**<br/> | **AutoMQ**<br/> | **Redpanda**<br/> | **Apache Kafka**<br/> |
| - | - | - | - |
| Primary Storage Costs<br/> | Lower \(uses cheaper S3 storage)\[1\]\[3\]<br/> | Lower than Kafka \(more efficient resource usage)\[17\]<br/> | Higher \(requires local storage and replication)\[1\]<br/> |
| Compute Requirements<br/> | Lower \(stateless brokers)\[13\]<br/> | Lower than Kafka \(more efficient C\+\+ implementation)\[17\]<br/> | Higher \(requires more nodes)\[17\]<br/> |
| Cross-Zone Networking<br/> | No \(with S3 replication)\[13\]<br/> | Yes\[13\]<br/> | Yes\[13\]<br/> |
| Storage Efficiency<br/> | High \(separation of storage and compute)\[1\]<br/> | Medium \(improved with tiered storage in Enterprise)\[17\]<br/> | Low \(requires replication and over-provisioning)\[1\]<br/> |

AutoMQ claims up to a 10x cost advantage primarily through cloud storage efficiency and elimination of cross-zone networking costs\[1\]\[5\]. Redpanda claims up to 6x cost efficiency through more efficient resource utilization and simplified infrastructure\[17\]\[18\].

## Operational Costs

Beyond direct infrastructure costs, operational overhead represents a significant expense:


| **Operational Factor**<br/> | **AutoMQ**<br/> | **Redpanda**<br/> | **Apache Kafka**<br/> |
| - | - | - | - |
| Deployment Complexity<br/> | Low \(single service)\[13\]<br/> | Low \(single binary)\[17\]<br/> | High \(Kafka \+ ZooKeeper \+ tools)\[17\]<br/> |
| Monitoring Requirements<br/> | Reduced<br/> | Reduced<br/> | Extensive \(JVM, ZooKeeper, etc.)\[17\]<br/> |
| Scaling Complexity<br/> | Low \(automated)\[13\]<br/> | Medium \(Community), Low \(Enterprise)\[17\]<br/> | High \(manual balancing)\[17\]<br/> |
| FTE Requirements<br/> | Lower<br/> | Lower<br/> | Higher \(estimated 3-4x more)\[17\]<br/> |

According to Redpanda's analysis, administrative cost savings can be substantial, with a claimed reduction from $448,000 to $48,000 in FTE costs for a large workload\[17\].

# Key Feature Comparison

The following table summarizes the key differences between AutoMQ, Redpanda, and Apache Kafka:


| **Feature**<br/> | **AutoMQ**<br/> | **Redpanda**<br/> | **Apache Kafka**<br/> |
| - | - | - | - |
| Core Architecture<br/> | Cloud storage separation<br/> | Modern C\+\+ implementation<br/> | JVM-based with local storage<br/> |
| Kafka Compatibility<br/> | Native Kafka \(modified storage layer)\[13\]<br/> | Kafka Protocol \(from scratch)\[15\]<br/> | Original implementation<br/> |
| Broker State<br/> | Stateless\[13\]<br/> | Stateful\[13\]<br/> | Stateful<br/> |
| Primary Storage<br/> | Cloud storage \(S3, EBS)\[13\]<br/> | Local disks \(with tiered storage option)\[8\]<br/> | Local disks<br/> |
| Component Count<br/> | Broker\[13\]<br/> | Broker\[13\]<br/> | Broker \+ ZooKeeper<br/> |
| Durability<br/> | Guaranteed by cloud storage\[13\]<br/> | Guaranteed by Raft\[13\]<br/> | Guaranteed by ISR<br/> |
| Self-Balancing<br/> | Yes\[13\]<br/> | Yes \(Enterprise)\[17\]<br/> | No \(requires Cruise Control)<br/> |
| Source Availability<br/> | Open Source\[13\]<br/> | Open Source \(Community)\[13\]\[17\]<br/> | Open Source<br/> |

# Best Practices and Use Cases

## Ideal Use Cases

### Ideal Scenarios for AutoMQ

AutoMQ is particularly well-suited for:

1. Cloud-native deployments seeking to minimize infrastructure costs

2. Workloads requiring frequent scaling or elastic capacity

3. Organizations looking to reduce cross-zone networking costs

4. Use cases where data persistence in S3 provides additional benefits

5. Organizations with existing Kafka infrastructure seeking cloud optimization\[1\]\[3\]\[6\]

Best practices for AutoMQ deployment include:

- Leveraging cloud-native features like autoscaling groups

- Using regional cloud storage options for optimal performance

- Monitoring S3 costs and access patterns

- Configuring appropriate WAL storage based on performance needs\[5\]\[13\]

### Ideal Scenarios for Redpanda

Redpanda is particularly well-suited for:

1. Performance-critical applications requiring minimal latency

2. Organizations seeking operational simplicity

3. Self-hosted environments where hardware efficiency is paramount

4. Use cases requiring strong consistency guarantees

5. Environments where JVM overhead causes issues\[7\]\[11\]\[17\]

Best practices for Redpanda deployment include:

- Using Redpanda's Autotuner for hardware optimization

- Implementing regular maintenance mode for upgrades

- Leveraging tiered storage in Enterprise edition for cost optimization

- Taking advantage of Redpanda's data safety features\[17\]\[18\]

## Implementation Considerations

### Monitoring and Management

Both platforms require less monitoring than Apache Kafka but still benefit from proper observability:

- AutoMQ: Monitor S3 access patterns and costs; ensure proper WAL configuration

- Redpanda: Leverage built-in metrics; monitor hardware utilization

### Security

Both platforms support security features including:

- Authentication and authorization

- Encryption in transit

- Audit logging

### Migration Strategy

When migrating from Kafka:

1. Test compatibility with existing producers and consumers

2. Plan data migration strategy \(parallel processing or cutover)

3. Validate performance under expected load

4. Develop rollback procedures

# Conclusion

AutoMQ and Redpanda represent two distinct approaches to improving upon Apache Kafka. AutoMQ embraces cloud-native principles through storage separation, achieving cost efficiency and elasticity. Redpanda focuses on performance and operational simplicity through modern C\+\+ implementation and architectural improvements.

For cloud-native deployments prioritizing elasticity and cost optimization, AutoMQ offers compelling advantages. For performance-critical applications requiring minimal latency and operational simplicity, Redpanda presents an attractive option.

Organizations should evaluate these alternatives based on their specific requirements, weighing factors such as performance needs, existing cloud strategy, operational capabilities, and budget constraints. Both solutions significantly improve upon Apache Kafka's limitations while maintaining compatibility, making migration feasible for most organizations.



If you find this content helpful, you might also be interested in our product [AutoMQ](https://automq.com/). AutoMQ is a cloud-native alternative to Kafka by decoupling durability to S3 and EBS. 10x Cost-Effective. No Cross-AZ Traffic Cost. Autoscale in seconds. Single-digit ms latency. AutoMQ now is [source code available](https://github.com/AutoMQ/automq) on github. Big Companies Worldwide are Using AutoMQ. Check the following case studies to learn more:

- [Grab: Driving Efficiency with AutoMQ in DataStreaming Platform](https://www.youtube.com/watch?v=IB8sh639Rsg)

- [Palmpay Uses AutoMQ to Replace Kafka, Optimizing Costs by 50%\+](https://www.automq.com/blog/palmpay-uses-automq-to-replace-kafka)

- [AutoMQ help Geely Auto\(Fortune Global 500) solve the pain points of Kafka elasticity in the V2X scenario](https://www.automq.com/blog/automq-help-geely-auto-solve-the-pain-points-of-kafka-elasticity-in-the-v2x-scenario)

- [How Asia’s Quora Zhihu uses AutoMQ to reduce Kafka cost and maintenance complexity](https://www.automq.com/blog/how-asias-quora-zhihu-use-automq-to-reduce-kafka-cost-and-maintenance-complexity)

- [XPENG Motors Reduces Costs by 50%\+ by Replacing Kafka with AutoMQ](https://www.automq.com/blog/xpeng-motors-reduces-costs-by-50-by-replacing-kafka-with-automq)

- [Asia's GOAT, Poizon uses AutoMQ Kafka to build observability platform for massive data\(30 GB/s)](https://www.automq.com/blog/asiax27s-goat-poizon-uses-automq-kafka-to-build-a-new-generation-observability-platform-for-massive-data)

- [AutoMQ Helps CaoCao Mobility Address Kafka Scalability During Holidays](https://www.automq.com/blog/automq-helps-caocao-mobility-address-kafka-scalability-issues-during-mid-autumn-and-national-day)

- [JD.com](https://www.automq.com/blog/jdcom-automq-cubefs-trillion-scale-kafka-messaging)[ x AutoMQ x CubeFS: A Cost-Effective Journey at Trillion-Scale Kafka Messaging](https://www.automq.com/blog/jdcom-automq-cubefs-trillion-scale-kafka-messaging)

![](https://image.automq.com/wiki/blog/kafka-alternative-automq-vs-redpanda/2.png)



### References:

1. [AutoMQ: The Affordable Kafka Alternative](https://www.reddit.com/r/dataengineering/comments/1hgspq9/automq_the_affordable_kafka_alternative_to/)

2. [What's an Open Source or More Affordable Alternative to Kafka?](https://www.reddit.com/r/apachekafka/comments/11ayq06/whats_an_open_source_or_more_affordable/)

3. [How Hard Would It Really Be to Make Open-Source Kafka?](https://www.reddit.com/r/apachekafka/comments/1iyqst4/how_hard_would_it_really_be_to_make_opensource/)

4. [Apache Kafka vs Confluent](https://www.confluent.io/apache-kafka-vs-confluent/)

5. [AutoMQ Load Guide](https://doris.apache.org/zh-CN/docs/ecosystem/automq-load/)

6. [Which Kafka Solution Best Matches My Scenario?](https://www.reddit.com/r/dataengineering/comments/1bktex1/which_kafka_solution_best_match_my_scenario/)

7. [Is Anyone Using Redpanda in Production?](https://www.reddit.com/r/dataengineering/comments/1evwxmx/is_anyone_using_redpanda_in_production/)

8. [Comparison of Data Streaming Solutions](https://www.automq.com/blog/comparison-of-data-streaming-solutions)

9. [AutoMQ Documentation](https://www.automq.com/docs)

10. [Kafka Alternatives](https://www.reddit.com/r/apachekafka/comments/13ojejn/kafka_alternatives/)

11. [Guide to Kafka Alternatives](https://www.redpanda.com/guides/kafka-alternatives)

12. [Which One to Use: Kafka, RabbitMQ or NATS?](https://www.reddit.com/r/golang/comments/17aiudy/which_one_to_use_kafka_rabbit_or_nats_at_the/)

13. [AutoMQ GitHub README](https://github.com/AutoMQ/automq/blob/main/README.md)

14. [AutoMQ vs Apache Kafka](https://www.automq.com/blog/automq-vs-apache-kafka)

15. [Comparison of Different Stream Processing Solutions](https://www.reddit.com/r/dataengineering/comments/1ccodiy/comparison_of_different_stream_processing/)

16. [StarRocks AutoMQ Routine Load](https://docs.starrocks.io/docs/loading/automq-routine-load/)

17. [Comparing Performance & TCO of Redpanda vs Apache Kafka](https://cdn.prod.website-files.com/6659da8aecd70e0898c0d7ed/6761a6568d2b6d5f84b8dda1_comparing-performance-tco-of-redpanda-vs-apache-kafka_white-paper.pdf)

18. [Is Redpanda Better than Kafka? TCO Comparison](https://www.redpanda.com/blog/is-redpanda-better-than-kafka-tco-comparison)

19. [Multi Data Center Kafka Cluster](https://www.reddit.com/r/apachekafka/comments/1gv9c8g/multi_data_center_kafka_cluster/)

20. [Is Redpanda Going to Replace Apache Kafka?](https://www.reddit.com/r/dataengineering/comments/13ahkh7/is_redpanda_going_to_replace_apache_kafka/)

21. [How Do We Run Kafka 100% on Object Storage?](https://www.reddit.com/r/apachekafka/comments/1g8kf39/how_do_we_run_kafka_100_on_the_object_storage/)

22. [What Do You Think of New Kafka Compatible Engine?](https://www.reddit.com/r/apachekafka/comments/1cs3tav/what_do_you_think_of_new_kafka_compatible_engine/)

23. [Exploring MQTT & Kafka Alternatives for Edge](https://www.reddit.com/r/dataengineering/comments/166bedb/exploring_mqtt_kafka_alternatives_for_edge/)

24. [Most Primitive Lightweight Alternative to Kafka](https://www.reddit.com/r/selfhosted/comments/mw0r9g/most_primitive_lighweight_alternative_to_kafka/)

25. [Bufstream: Kafka at 10x Lower Cost](https://www.reddit.com/r/apachekafka/comments/1dz7ib5/bufstream_kafka_at_10x_lower_cost/)

26. [Alternatives to Upstash Kafka](https://www.reddit.com/r/apachekafka/comments/1fde59y/alternatives_to_upstash_kafka/)

27. [What Comes After Kafka?](https://www.reddit.com/r/apachekafka/comments/1d3hpmy/what_comes_after_kafka/)

28. [Kafka Alternative Discussion](https://www.youtube.com/watch?v=sFIqo1QUE_Y)

29. [Kafka Alternatives: Understanding Kafka's Limitations](https://www.redpanda.com/guides/kafka-alternatives-kafka-limitations)

30. [Apache Kafka vs Enterprise Service Bus \(ESB)](https://www.confluent.io/blog/apache-kafka-vs-enterprise-service-bus-esb-friends-enemies-or-frenemies/)

31. [Conduktor - Apache Kafka Development & Management Platform](https://conduktor.io)

32. [Redpanda vs Apache Kafka Comparison](https://www.redpanda.com/compare/redpanda-vs-kafka)

33. [Introducing AutoMQ: A Cloud-Native Replacement of Apache Kafka](https://github.com/AutoMQ/automq/wiki/Introducing-AutoMQ:-a-cloud-native-replacement-of-Apache-Kafka)

34. [Redpanda Alternatives & Competitors](https://www.g2.com/products/redpanda-data/competitors/alternatives)

35. [AutoMQ vs Other Streaming Platforms](https://github.com/AutoMQ/automq/wiki/AutoMQ-vs-Other-Streaming-Platforms)

36. [Apache Kafka vs Apache Pulsar](https://www.confluent.io/kafka-vs-pulsar/)

37. [What is Apache Kafka?](https://learn.conduktor.io/kafka/what-is-apache-kafka/)

38. [Understanding Kafka Throughput and Alternatives](https://www.redpanda.com/guides/kafka-alternatives-kafka-throughput)

39. [Top 12 Kafka Alternatives 2025: Pros & Cons](https://www.linkedin.com/pulse/top-12-kafka-alternative-2025-pros-cons-automq-ae6xe)

40. [Redpanda vs Kafka: A Detailed Comparison](https://quix.io/blog/redpanda-vs-kafka-comparison)

41. [Anyone Use Redpanda?](https://www.reddit.com/r/dataengineering/comments/10xn9l4/anyone_use_redpanda/)

42. [Kafka Provider Comparison: Benchmark All Kafka API](https://www.reddit.com/r/dataengineering/comments/1dfiv6t/kafka_provider_comparison_benchmark_all_kafka_api/)

43. [AutoMQ: Native Compatible with Apache Kafka](https://docs.automq.com/zh/automq/architecture/technical-advantage/native-compatible-with-apache-kafka)

44. [SASL/PLAIN Authentication Overview](https://docs.confluent.io/platform/current/security/authentication/sasl/plain/overview.html)

45. [Redpanda vs Kafka Performance Benchmark](https://www.redpanda.com/blog/redpanda-vs-kafka-performance-benchmark)

46. [How to Use Redpanda Console to Manage AutoMQ](https://github.com/AutoMQ/automq/wiki/How-to-use-Redpanda-Console-Manage-AutoMQ)

47. [Current 2022: The Next Generation of Kafka](https://www.confluent.io/events/current/2022/)

48. [Infrastructure as Code with Redpanda](https://www.redpanda.com/blog/ansible-terraform-chef-salt-puppet-cloud)

49. [Redpanda vs Kafka vs Confluent](https://www.confluent.io/redpanda-vs-kafka-vs-confluent/)

50. [Kafka Summit London 2023](https://www.confluent.io/events/kafka-summit-london-2023/)

51. [How Painful Was Log4j For You?](https://www.reddit.com/r/devops/comments/tjqnij/how_painful_was_log4j_for_you/)

52. [What's the Most Complex Piece of Technology in DevOps?](https://www.reddit.com/r/devops/comments/1dzzshs/whats_the_most_complex_piece_of_technology_in/)

53. [User Wanshao's Comments](https://www.reddit.com/user/wanshao/comments/)

54. [Which Kafka Solution Best Matches My Scenario?](https://www.reddit.com/r/dataengineering/comments/1bktex1/which_kafka_solution_best_match_my_scenario/?tl=it)

55. [Production Twitter on One Machine: 100Gbps NICs](https://www.reddit.com/r/programming/comments/105we3l/production_twitter_on_one_machine_100gbps_nics/)

56. [Consumer Reports on C and C\+\+](https://www.reddit.com/r/cpp/comments/10jzj2d/us_ngo_consumer_reports_also_reporting_on_c_and_c/)

57. [Has Anyone Built a Data Warehouse Using Kafka?](https://www.reddit.com/r/dataengineering/comments/y5n0oj/has_anyone_built_a_data_warehouse_primarily_using/)

58. [Getting Rid of Kafka Noisy Neighbors](https://www.reddit.com/r/apachekafka/comments/1h6oriu/getting_rid_of_kafka_noisy_neighbors_without/)

59. [Hologram Microcosm SEQ: Pedal Ideas](https://www.reddit.com/r/guitarpedals/comments/xgl7wy/hologram_microcosm_seq_any_ideas_on_pedals_that/)

60. [Using Pedals with Synths/Piano](https://www.reddit.com/r/guitarpedals/comments/i4qtfo/anybody_else_using_pedals_with_synthspiano_here/)

61. [AutoMQ Integration with Redpanda Console](https://dev.to/automq/automq-integration-with-redpanda-console-419p)

62. [Introducing AutoMQ: Cloud-Native Kafka Replacement](https://www.automq.net/blog/introducing-automq-cloud-native-replacement-of-apache-kafka)

63. [Setting Up Replication with Redpanda MirrorMaker](https://blog.stackademic.com/setting-up-replication-and-disaster-recovery-using-redpanda-mirrormaker-source-connector-e7f117f3f98c)

64. [AutoMQ Integration with Redpanda Console](https://docs.automq.com/automq/integrations/kafka-ui/redpanda-console)

65. [Redpanda Cloud](https://www.redpanda.com/redpanda-cloud)

66. [How AutoMQ Addresses Kafka's Disk Read Side Effects](https://github.com/AutoMQ/automq/wiki/How-AutoMQ-addresses-the-disk-read-side-effects-in-Apache-Kafka)

67. [Redpanda Benchmarking Guide](https://docs.redpanda.com/current/develop/benchmark/)

68. [Introducing AutoMQ: Cloud-Native Kafka Alternative](https://www.automq.com/blog/introducing-automq-cloud-native-replacement-of-apache-kafka)

69. [AutoMQ CloudCanal Integration Guide](https://www.automq.com/docs/automq/integrations/data-integration/cloudcanal)

70. [When to Choose Redpanda Instead of Apache Kafka](https://www.kai-waehner.de/blog/2022/11/16/when-to-choose-redpanda-instead-of-apache-kafka/)

71. [High Availability Software Deployment Patterns](https://www.redpanda.com/blog/high-availability-software-deployment-patterns-part-1)

72. [Redpanda Serverless](https://www.redpanda.com/product/serverless)

73. [Hacker News Discussion](https://news.ycombinator.com/item?id=40195195)

74. [Reviews on MSK in Production](https://www.reddit.com/r/aws/comments/oof5aw/looking_for_reviews_on_msk_in_production/)

75. [Confluent Cloud or MSK?](https://www.reddit.com/r/apachekafka/comments/1hkzm56/confluent_cloud_or_msk/)

76. [AutoMQ vs Kafka: Xiaohongshu's Evaluation](https://github.com/AutoMQ/automq/wiki/AutoMQ-vs-Kafka:-An-Independent-In-Depth-Evaluation-and-Comparison-by-Xiaohongshu)

77. [Experience with LLM Models](https://www.reddit.com/r/LocalLLaMA/comments/1e7pdig/this_sums_up_my_experience_with_all_llm/)

78. [Introducing AutoMQ: Cloud-Native Kafka Replacement](https://dev.to/automq/introducing-automq-a-cloud-native-replacement-of-apache-kafka-kkc)

79. [Redpanda Price Estimator](https://www.redpanda.com/price-estimator)

80. [XPENG Motors: 50% Cost Reduction with AutoMQ](https://github.com/AutoMQ/automq/wiki/XPENG-Motors-Reduces-Costs-by-50%25--by-Replacing-Kafka-with-AutoMQ)

81. [Redpanda vs Kafka: Simplifying High-Performance Stream Processing](https://risingwave.com/blog/redpanda-vs-kafka-simplifying-high-performance-stream-processing/)

82. [CodeDocs.nvim: My First Plugin - An Automatic Documentation Generator](https://www.reddit.com/r/neovim/comments/1hrdzsv/codedocsnvim_my_first_plugin_an_automatic/)

83. [Automatic Documentation of VHDL Using Sphinx](https://www.reddit.com/r/FPGA/comments/1e9cn1x/automatic_documentation_of_vhdl_using_sphinx/)

84. [What Automatic Documentation Generator Do You Use?](https://www.reddit.com/r/C_Programming/comments/9qh8xq/what_automatic_documentation_generator_do_you_use/)

85. [Scramble: Automatic API Documentation Generator](https://www.reddit.com/r/laravel/comments/xguqz0/scramble_automatic_api_documentation_generator/)

86. [APIFairy: Automatic OpenAPI Documentation for Flask](https://www.reddit.com/r/Python/comments/we6wo2/apifairy_automatic_openapi_documentation_for/)

87. [AutoMQ for Kafka On-Prem Service Usage Document](https://help.aliyun.com/zh/compute-nest/use-cases/automq-for-kafka-on-prem-service-usage-document)

88. [AutoMQ GitHub Repository](https://github.com/AutoMQ/automq)

89. [AutoMQ Terraform Provider Documentation](https://registry.terraform.io/providers/AutoMQ/automq/latest/docs)

90. [AutoMQ Kafka Instance Resource Documentation](https://registry.terraform.io/providers/AutoMQ/automq/latest/docs/resources/kafka_instance)

91. [Conduktor Now Available on AWS Marketplace to Complement MSK](https://conduktor.io/blog/conduktor-available-on-the-aws-marketplace-to-complement-msk)

92. [Migrating from Apache ZooKeeper to Kafka KRaft](https://www.redpanda.com/blog/migration-apache-zookeeper-kafka-kraft)

93. [New Release of FastKafka Supporting Redpanda](https://www.reddit.com/r/FastAPI/comments/124v5di/new_release_of_fastkafka_supporting_redpanda/)

94. [Schema Registry On-Premises Tutorial](https://docs.confluent.io/platform/current/schema-registry/schema_registry_onprem_tutorial.html)

95. [Conduktor Changelog](https://docs.conduktor.io/changelog/)

96. [RabbitMQ Alternative: Redpanda vs RabbitMQ](https://www.redpanda.com/blog/rabbitmq-alternative-redpanda-vs-rabbitmq)

97. [Should I Run Kafka on K8s?](https://www.reddit.com/r/apachekafka/comments/1h4xzhh/should_i_run_kafka_on_k8s/)

98. [Kafka Provider Comparison: Benchmark All Kafka API](https://www.reddit.com/r/apachekafka/comments/1dfj2in/kafka_provider_comparison_benchmark_all_kafka_api/)

99. [Self-hosted Redpanda Benchmarking](https://www.redpanda.com/blog/self-hosted-redpanda-benchmarking)

100. [Using Redpanda Console with AutoMQ](https://github.com/AutoMQ/automq/wiki/Redpanda-Console)

101. [Multi-region Stretch Clusters in Redpanda](https://www.redpanda.com/blog/multi-region-stretch-clusters)

102. [How to Use Redpanda Console to Manage AutoMQ](https://www.automq.com/blog/how-to-use-redpanda-console-manage-automq)

103. [Redpanda Official Website](https://www.redpanda.com/)

104. [AutoMQ Architecture Overview](https://github.com/AutoMQ/automq/wiki/Architecture:-Overview)

105. [Real-time Streaming Data: Kafka vs Redpanda](https://www.redpanda.com/blog/real-time-streaming-data-kafka-vs-redpanda)

106. [Kafka vs Redpanda Performance Part 1: 4 vs 50 Producers](https://jack-vanlightly.com/analyses/2023/5/15/kafka-vs-redpanda-performance-part-1-4-vs-50-producers)

107. [Do You Think We Need an Automatic Code? - JavaScript Discussion](https://www.reddit.com/r/javascript/comments/18bi1p1/askjs_do_you_think_we_need_an_automatic_code/)

108. [Do You Think We Need an Automatic Code? - Kotlin Discussion](https://www.reddit.com/r/Kotlin/comments/18cbygl/do_you_think_we_need_an_automatic_code/)

109. [Automatic C\+\+ Docs Discussion](https://www.reddit.com/r/cpp_questions/comments/1btxnao/automatic_c_docs/)

110. [Modern C\+\+ Automatic Documentation Tools](https://www.reddit.com/r/cpp_questions/comments/t4im0c/modern_c_automatic_documentation_tools/)

111. [Automatic Docs Generation from Variables - Ansible](https://www.reddit.com/r/ansible/comments/18j8dde/automatic_docs_generation_from_variables/)

112. [Apache Doris AutoMQ Load Documentation](https://doris.apache.org/docs/ecosystem/automq-load)

113. [AutoMQ Integration Guide - Guance](https://df-docs.guance.kone.cn/en/integrations/automq/)


