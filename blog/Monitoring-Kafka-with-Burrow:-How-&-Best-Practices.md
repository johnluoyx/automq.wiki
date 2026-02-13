







# Overview

Kafka monitoring is essential for maintaining healthy data streaming ecosystems, and Burrow stands out as a purpose-built monitoring solution for tracking consumer lag without relying on arbitrary thresholds. Created by LinkedIn and released as open-source software, Burrow has become a crucial tool for organizations relying on Kafka for their streaming data needs. This comprehensive guide explores Burrow's architecture, setup process, configuration options, best practices, and integration capabilities to help you effectively monitor your Kafka infrastructure.

## Understanding Burrow and Its Importance

Burrow fundamentally transforms how we approach Kafka consumer monitoring by providing an objective view of consumer status based on offset commitments and broker state. Unlike traditional monitoring solutions that rely on fixed thresholds, Burrow evaluates consumer behavior over a sliding window, making it more effective at detecting real problems while reducing false alarms.

## Core Concepts of Burrow

Burrow operates by consuming the special internal Kafka topic to which consumer offsets are written, providing a centralized service that monitors all consumers across all partitions they consume. It examines several crucial factors:

1. Whether consumers are committing offsets

2. If consumer offset commits are increasing

3. Whether lag is increasing

4. If lag is increasing consistently or fluctuating

Based on this evaluation, Burrow assigns each partition a status \(OK, WARNING, or ERROR) and then distills these individual statuses into a single consumer group status, providing a holistic view of consumer health.

## Key Features of Burrow

Burrow offers a robust set of features that make it particularly valuable for Kafka monitoring:

![](https://image.automq.com/wiki/blog/monitoring-kafka-with-burrow-how-best-practices/1.png)



## Burrow Architecture and Components

Burrow employs a modular design that separates responsibilities into distinct subsystems, each handling a specific aspect of monitoring:

![](https://image.automq.com/wiki/blog/monitoring-kafka-with-burrow-how-best-practices/2.png)



### Clusters Subsystem

The Clusters subsystem runs Kafka clients that periodically update topic lists and track the current HEAD offset \(most recent offset) for every partition. This provides the baseline for measuring consumer lag.

### Consumers Subsystem

The Consumers subsystem fetches information about consumer groups from repositories like Kafka clusters \(consuming the  ``` __consumer_offsets ```  topic) or Zookeeper. This data includes details about which consumers are active and what offsets they've committed.

### Storage Subsystem

The Storage subsystem maintains all the information gathered by the Clusters and Consumers subsystems. It provides this data to other subsystems when requested for evaluation and notification purposes.

### Evaluator Subsystem

The Evaluator subsystem retrieves information from Storage for specific consumer groups and calculates their status following consumer lag evaluation rules. This is where Burrow's threshold-free approach is implemented.

### Notifier Subsystem

The Notifier subsystem periodically requests status information on consumer groups and sends notifications \(via Email, HTTP, or other methods) for groups meeting configured criteria. This enables proactive monitoring and alerts.

### HTTP Server Subsystem

The HTTP Server subsystem provides an API interface for retrieving information about clusters and consumers, making Burrow's data accessible to external systems and dashboards.

## Setting Up and Configuring Burrow

Setting up Burrow involves several steps, with multiple deployment options available depending on your environment and requirements.

### Using Docker Compose

The simplest way to get started with Burrow is using Docker Compose:

```

docker-compose up --build -d

```

This command uses the Docker Compose file to install Apache ZooKeeper, Kafka, and Burrow, with some test topics created by default.

### Building from Source with Go

As Burrow is written in Go, you can also build it from source:

1. Install Go on your system

2. Download Burrow from the GitHub repository

3. Configure Burrow using a YAML file

4. Build and run the binary:

```

export GO111MODULE=on
go mod tidy
go install
$GOPATH/bin/Burrow --config-dir /path/containing/config

```

### Basic Configuration

Burrow uses the viper configuration framework for Golang applications. A minimal configuration file might look like this:

```

zookeeper:
  servers:
    - "localhost:2181"
  timeout: 3

kafka:
  brokers:
    - "localhost:9092"

burrow:
  logdir: /var/log/burrow

storage:
  local:
    path: /var/lib/burrow

client-id: burrow-client
cluster-name: local

consumer-groups:
  - "burrow-test-consumer-group"

httpserver:
  address: "localhost:8000"


```

This configuration connects to a local Zookeeper and Kafka instance, specifies storage locations, and sets up a basic HTTP server.

### Advanced Configuration Options

For production deployments, you might want to configure additional features:

1. **Security settings**  for SASL and SSL

2. **Multiple Kafka clusters**  for centralized monitoring

3. **Notification configurations**  for alerts via email or HTTP

4. **Customized HTTP API settings**  for integration with other systems

## Interacting with Burrow

Once Burrow is running, you can interact with it in several ways to monitor your Kafka infrastructure.

### Using the REST API

Burrow exposes several REST API endpoints that provide information about Kafka clusters, consumer groups, and their status. Some key endpoints include:

![](https://image.automq.com/wiki/blog/monitoring-kafka-with-burrow-how-best-practices/3.png)



The most important endpoint for monitoring is the consumer group status endpoint, which returns detailed information about the status of a consumer group, including which partitions are lagging.

### Using Dashboard UIs

While Burrow itself doesn't include a dashboard, several open-source projects provide front-end interfaces:

1. **BurrowUI** : A simple dashboard that can be installed via Docker:

```

docker pull generalmills/burrowui
docker run -p 80:3000 -e BURROW_HOME="http://localhost:8000/v3/kafka" -d generalmills/burrowui

```

2. **Burrow Dashboard** : Another option that can be deployed with:

```

docker pull joway/burrow-dashboard
docker run --network host -e BURROW_BACKEND=http://localhost:8000 -d -p 80:80 joway/burrow-dashboard:latest

```

## Integration with Monitoring Tools

Burrow can be integrated with popular monitoring tools to enhance visibility and alerting capabilities.

### Prometheus and Grafana

Using Burrow Exporter, you can export Burrow metrics to Prometheus and visualize them in Grafana dashboards:

1. Install Burrow Exporter

2. Configure it to scrape metrics from Burrow

3. Set up Prometheus to collect metrics from the exporter

4. Create Grafana dashboards to visualize the metrics

### InfluxDB and Telegraf

The Burrow Telegraf Plugin allows integration with InfluxDB:

```

[[inputs.burrow]]
  servers = ["http://localhost:8000"]
  # api_prefix = "/v3/kafka"
  # response_timeout = "5s"
  # concurrent_connections = 20
  # clusters_include = []
  # clusters_exclude = []
  # groups_include = []
  # groups_exclude = []
  # topics_include = []
  # topics_exclude = []


```



This configuration enables Telegraf to collect Burrow metrics and write them to InfluxDB for visualization and alerting.

## Best Practices for Using Burrow

To maximize the effectiveness of Burrow in monitoring your Kafka infrastructure, consider the following best practices:

### Deployment Considerations

1. **High Availability** : Deploy Burrow with redundancy to avoid monitoring gaps.

2. **Resource Allocation** : Ensure Burrow has sufficient resources to monitor all your Kafka clusters.

3. **Security Configuration** : Properly secure Burrow's API endpoints, especially in production environments.

4. **Regular Updates** : Keep Burrow updated to support newer Kafka versions and fix security vulnerabilities.

### Monitoring Strategy

1. **Monitor All Consumer Groups** : Let Burrow automatically discover and monitor all consumer groups.

2. **Focus on Critical Groups** : Identify and prioritize consumer groups that are critical to your business.

3. **Set Appropriate Window Sizes** : Configure evaluation windows based on your message processing patterns.

4. **Implement Notification Filters** : Avoid alert fatigue by filtering notifications based on consumer group priority.

### Integration with Operations

1. **Centralize Monitoring** : Integrate Burrow with your existing monitoring systems for a unified view.

2. **Automate Responses** : Where possible, automate responses to common consumer lag issues.

3. **Document Recovery Procedures** : Create clear documentation for addressing different types of consumer lag problems.

4. **Regular Testing** : Periodically test your monitoring and alerting setup to ensure it works as expected.

## Common Issues and Troubleshooting

Despite its robust design, Burrow users may encounter certain issues that require troubleshooting.

### Kafka Version Compatibility

Burrow may stop emitting metrics after Kafka upgrades, as seen in the issue where it stopped working after upgrading from Kafka 3.6.x to 3.7.x[\[1\]](https://github.com/linkedin/Burrow/issues/827). If you experience this:

1. Check that Burrow's  ``` kafka-version ```  configuration matches your actual Kafka version

2. Review Burrow logs for errors like "failed to fetch offsets from broker" or "error in OffsetResponse"

3. Restart Burrow to reestablish connections to the Kafka cluster

### Consumer Lag Calculation Issues

If Burrow is unable to calculate consumer lag for some topics:

1. Verify that consumers are committing offsets correctly

2. Check if the low water mark is available for the partitions

3. Ensure that Burrow has the necessary permissions to access the  ``` __consumer_offsets ```  topic

### Performance Considerations

For large Kafka deployments with many topics and consumer groups:

1. Limit concurrent connections using the  ``` concurrent_connections ```  configuration

2. Filter which clusters, groups, or topics to monitor using include/exclude patterns

3. Adjust the response timeout to avoid timeouts during heavy load periods

## Alternative Monitoring Tools

While Burrow is powerful, other monitoring solutions might better suit specific needs:

![](https://image.automq.com/wiki/blog/monitoring-kafka-with-burrow-how-best-practices/4.png)



More Kafka tools can be found here: [Top 12 Free Kafka GUI Tools 2025](https://www.automq.com/blog/top-12-free-kafka-gui)

## Conclusion

Burrow represents a significant advancement in Kafka monitoring by eliminating arbitrary thresholds and providing a more nuanced view of consumer health. Its modular architecture, robust API, and integration capabilities make it a valuable tool for organizations relying on Kafka for their streaming data needs.

By following the setup procedures, configuration best practices, and integration strategies outlined in this guide, you can leverage Burrow to gain deep insights into your Kafka infrastructure, proactively address consumer lag issues, and ensure the reliability of your streaming data platform.

Whether you're running a small Kafka deployment or managing a large-scale streaming infrastructure, Burrow's objective monitoring approach and flexible configuration options make it an excellent choice for keeping your Kafka ecosystem healthy and performant.



If you find this content helpful, you might also be interested in our product [AutoMQ](https://automq.com/). AutoMQ is a cloud-native alternative to Kafka by decoupling durability to S3 and EBS. 10x Cost-Effective. No Cross-AZ Traffic Cost. Autoscale in seconds. Single-digit ms latency. AutoMQ now is [source code available](https://github.com/AutoMQ/automq) on github. Big Companies Worldwide are Using AutoMQ. Check the following case studies to learn more:

- [Grab: Driving Efficiency with AutoMQ in DataStreaming Platform](https://www.youtube.com/watch?v=IB8sh639Rsg)

- [Palmpay Uses AutoMQ to Replace Kafka, Optimizing Costs by 50%\+](https://www.automq.com/blog/palmpay-uses-automq-to-replace-kafka)

- [AutoMQ help Geely Auto\(Fortune Global 500) solve the pain points of Kafka elasticity in the V2X scenario](https://www.automq.com/blog/automq-help-geely-auto-solve-the-pain-points-of-kafka-elasticity-in-the-v2x-scenario)

- [How Asia’s Quora Zhihu uses AutoMQ to reduce Kafka cost and maintenance complexity](https://www.automq.com/blog/how-asias-quora-zhihu-use-automq-to-reduce-kafka-cost-and-maintenance-complexity)

- [XPENG Motors Reduces Costs by 50%\+ by Replacing Kafka with AutoMQ](https://www.automq.com/blog/xpeng-motors-reduces-costs-by-50-by-replacing-kafka-with-automq)

- [Asia's GOAT, Poizon uses AutoMQ Kafka to build observability platform for massive data\(30 GB/s)](https://www.automq.com/blog/asiax27s-goat-poizon-uses-automq-kafka-to-build-a-new-generation-observability-platform-for-massive-data)

- [AutoMQ Helps CaoCao Mobility Address Kafka Scalability During Holidays](https://www.automq.com/blog/automq-helps-caocao-mobility-address-kafka-scalability-issues-during-mid-autumn-and-national-day)

- [JD.com](https://www.automq.com/blog/jdcom-automq-cubefs-trillion-scale-kafka-messaging)[ x AutoMQ x CubeFS: A Cost-Effective Journey at Trillion-Scale Kafka Messaging](https://www.automq.com/blog/jdcom-automq-cubefs-trillion-scale-kafka-messaging)

![](https://image.automq.com/wiki/blog/monitoring-kafka-with-burrow-how-best-practices/5.png)



### References:

1. [Kafka Cluster Monitoring](https://www.reddit.com/r/apachekafka/comments/1i1x8an/kafka_cluster_monitoring/)

2. [Struggling to Get Into Kafka's The Castle](https://www.reddit.com/r/literature/comments/1d0qfri/struggling_to_get_into_kafkas_the_castle_what/)

3. [Kafka Minion Consumer Group Lag Calculation](https://www.reddit.com/r/apachekafka/comments/g11ffw/kafka_minion_consumer_group_lag_calculation/)

4. [Very Little of Franz Kafka's Works Were Published During His Lifetime](https://www.reddit.com/r/todayilearned/comments/yzai7l/til_very_little_of_franz_kafkas_works_were/)

5. [Horizontally Scaling Consumers](https://www.reddit.com/r/apachekafka/comments/1crtvpq/horizontally_scaling_consumers/)

6. [Kafka Lag Monitoring and Metrics at AppsFlyer](https://www.confluent.io/blog/kafka-lag-monitoring-and-metrics-at-appsflyer/)

7. [ShowAPI News Article](https://www.showapi.com/news/article/66fc57f04ddd79f11a56c399)

8. [Redpanda: A Kafka Alternative](https://github.com/redpanda-data/redpanda)

9. [Introducing Kafka Minion: A Prometheus Exporter](https://www.reddit.com/r/devops/comments/caaow2/introducing_kafka_minion_a_prometheus_exporter/)

10. [Gathering Opinions on Kafka Management Tools](https://www.reddit.com/r/devops/comments/q2qz6u/gathering_opinions_on_kafka_management_tools/)

11. [Burrow Wiki](https://github.com/linkedin/Burrow/wiki)

12. [Burrow Issue \#827](https://github.com/linkedin/Burrow/issues/827)

13. [Conduktor Platform Monitoring](https://docs.conduktor.io/platform/navigation/monitoring/)

14. [Monitoring Kafka Consumer Lag in Seconds](https://www.reddit.com/r/devops/comments/88u490/monitoring_kafka_consumer_lag_in_seconds/)

15. [Kafka Performance Optimization Guide](https://www.redpanda.com/guides/kafka-performance-kafka-optimization)

16. [Burrow: Kafka Consumer Monitoring Reinvented](https://engineering.linkedin.com/apache-kafka/burrow-kafka-consumer-monitoring-reinvented)

17. [Understanding Kafka Burrow Partition Lag](https://www.redpanda.com/guides/kafka-performance-kafka-burrow-partition-lag)

18. [InfluxDB Burrow Integration](https://www.influxdata.com/integration/burrow/)

19. [Setting Up Burrow Dashboard for Kafka Lag Monitoring](https://www.lionbloggertech.com/setting-up-burrow-dashboard-for-kafka-lag-monitoring/)

20. [Keeping Track of Kafka Users](https://www.reddit.com/r/apachekafka/comments/qctzf1/keeping_track_of_users/)

21. [Literary Greats Discussion](https://www.reddit.com/r/Camus/comments/1h0n0fi/greats/)

22. [Writing New Systems with Temporal](https://www.reddit.com/r/golang/comments/1f8eehe/writing_new_systems_from_scratch_with_temporal/)

23. [Auto-play Gaming Discussion](https://www.reddit.com/r/HonkaiStarRail/comments/15eiale/yall_just_ever_leave_your_game_on_autoplay_and/)

24. [Browser for Kafka Topics](https://www.reddit.com/r/apachekafka/comments/9u4nf3/browser_for_kafka_topics/)

25. [NY Giants Daily Discussion](https://www.reddit.com/r/NYGiants/comments/18l63dn/daily_discussion_december_18_2023/)

26. [Thoughts on Themes in Kafka](https://www.reddit.com/r/books/comments/1us63q/thoughts_on_themes_in_kafka/)

27. [UI for Tracking Debezium Postgres](https://www.reddit.com/r/dataengineering/comments/1j2tzkn/feedback_wanted_ui_for_tracking_debezium_postgres/)

28. [Rhodes Island Lounge Discussion](https://www.reddit.com/r/arknights/comments/1i5nqxy/rhodes_island_lounge_2001_2601/)

29. [Kafka's Personal Letters and Diaries](https://www.reddit.com/r/Kafka/comments/os14i1/i_think_kafkas_personal_letters_and_diaries/)

30. [Combat Theory: Vanguards](https://www.reddit.com/r/arknights/comments/l94nrt/combat_theory_vanguards_especially_dpkill/)

31. [Which Kafka's Works Should I Mainly Read in Order](https://www.reddit.com/r/Deleuze/comments/1ai9e49/which_kafkas_works_should_i_mainly_read_in_order/)

32. [Consumer Lag Evaluation Rules](https://github.com/linkedin/Burrow/wiki/Consumer-Lag-Evaluation-Rules)

33. [Kafka Monitoring with Burrow](https://dzone.com/articles/kafka-monitoring-with-burrow)

34. [Kafka Monitoring Using Burrow](https://stackoverflow.com/questions/38427861/kafka-monitoring-using-burrow)

35. [Burrow Issue \#642](https://github.com/linkedin/Burrow/issues/642)

36. [Conduktor Alternatives](https://stackshare.io/conduktor/alternatives)

37. [Is Redpanda Going to Replace Apache Kafka?](https://www.reddit.com/r/dataengineering/comments/13ahkh7/is_redpanda_going_to_replace_apache_kafka/)

38. [Burrow Issues](https://github.com/linkedin/burrow/issues)

39. [Burrow Consumer Lag Dashboard for Grafana](https://grafana.com/grafana/dashboards/10207-burrow-consumer-lag/)

40. [Monitoring Kafka Tools & Techniques](https://www.statsig.com/perspectives/monitoring-kafka-tools-techniques)

41. [Burrow Issue \#653](https://github.com/linkedin/Burrow/issues/653)

42. [Top 12 Free Kafka GUI Tools 2025](https://www.linkedin.com/pulse/top-12-free-kafka-gui-tools-2025-automq-fzajf)

43. [When to Choose Redpanda Instead of Apache Kafka](https://www.kai-waehner.de/blog/2022/11/16/when-to-choose-redpanda-instead-of-apache-kafka/)

44. [Burrow Issue \#701](https://github.com/linkedin/Burrow/issues/701)

45. [Is Monitoring Kafka Hard for You?](https://www.reddit.com/r/devops/comments/1d8pue6/is_monitoring_kafka_hard_for_you_looking_for/)

46. [Everyone Misses the Point of the Plan](https://www.reddit.com/r/harrypotter/comments/1bkaixg/everyone_misses_the_point_of_the_plan_in_the/)

47. [Help with F. Kafka](https://www.reddit.com/r/literature/comments/xlyrr/help_with_f_kafka/)

48. [Kafka Monitoring](https://www.reddit.com/r/apachekafka/comments/9sfg0o/kafka_monitoring/)

49. [Let's Play the Old Game: What Was an Easier/Smarter Way?](https://www.reddit.com/r/harrypotter/comments/1a0q5j/lets_play_the_old_game_what_was_an_easiersmarter/)

50. [A List of GUI Tools for Working with Apache Kafka](https://www.reddit.com/r/apachekafka/comments/x9sov2/a_list_of_gui_tools_for_working_with_apache_kafka/)

51. [Reading The Castle and...](https://www.reddit.com/r/Kafka/comments/1gud1i9/reading_the_castle_and/)

52. [Building Data Pipeline ETL](https://www.reddit.com/r/Kafka/comments/acvsye/building_data_pipeline_etl/)

53. [KafkaCTL: CLI for Apache Kafka Management](https://www.reddit.com/r/apachekafka/comments/a7n2gs/kafkactl_cli_for_apache_kafka_management/)

54. [Since I'm in Need of Some Practice](https://www.reddit.com/r/bleach/comments/15s3n6n/since_im_in_need_of_some_practice/)

55. [Kafka Monitoring Tools Guide](https://www.redpanda.com/guides/kafka-performance-kafka-monitoring-tools)

56. [Burrow Integration with MSK Kafka](https://stackoverflow.com/questions/61456346/burrow-integration-with-msk-kafka)

57. [Not Able to Find Any Consumer Group in Kafka While Using Burrow](https://stackoverflow.com/questions/39771090/not-able-to-find-any-consumer-group-in-kafka-while-using-burrow)

58. [Monitoring Kafka with Burrow - Part 1](https://community.cloudera.com/t5/Community-Articles/Monitoring-Kafka-with-Burrow-Part-1/ta-p/245987)

59. [Burrow Kafka Dashboard](https://github.com/ignatev/burrow-kafka-dashboard)

60. [Reason for Adding Console Consumer in Deny List in Burrow Configuration](https://stackoverflow.com/questions/69503773/reason-for-adding-console-consumer-in-deny-list-in-burrow-configuration)

61. [Conduktor Desktop Monitoring Features](https://docs.conduktor.io/desktop/features/monitoring/)

62. [Burrow Issue \#760](https://github.com/linkedin/Burrow/issues/760)

63. [Kafka Monitoring Tutorial](https://www.youtube.com/watch?v=XXLe0KNEbR4)

64. [LinkedIn Burrow](https://github.com/linkedin/Burrow)

65. [Apache Mailing List Discussion](https://lists.apache.org/thread/osm3cjcd9nzom36pxc9ws99gjrj8chsw)

66. [Monitoring Kafka Cluster with Nagios](https://www.reddit.com/r/apachekafka/comments/mvkkuh/monitoring_kafka_cluster_with_nagios/)

67. [PFF: Highest-Graded QBs Since Week 13](https://www.reddit.com/r/nfl/comments/10esajr/pff_highestgraded_qbs_since_week_13_joe_burrow/)

68. [DayZ Redditors: Why Do You Hate Bases?](https://www.reddit.com/r/dayz/comments/15kxy6t/dayz_redditors_why_do_you_hate_bases/)

69. [For Those of You Who Think a QB is the Solve](https://www.reddit.com/r/NYGiants/comments/18lg1zr/for_those_of_you_who_think_a_qb_is_the_solve/)

70. [Monitoring and Optimizing Kafka Consumers for Performance](https://www.axelerant.com/blog/monitoring-and-optimizing-kafka-consumers-for-performance)

71. [Monitoring Apache Kafka for Optimal Performance](https://www.linkedin.com/pulse/monitoring-apache-kafka-optimal-performance-managing-partition-joe-z-bvtic)

72. [Kafka Administration and Monitoring UI Tools](https://dev.to/guyshiloizy/kafka-administration-and-monitoring-ui-tools-hf4)

73. [List of General Hidden Items](https://www.reddit.com/r/CozyGrove/comments/na5doc/potential_spoilers_list_of_general_hidden_item/)

74. [Direct Burial POE Question](https://www.reddit.com/r/Ubiquiti/comments/13ruuqo/direct_burial_poe_question/)

75. [Is Kafka Boring or Do I Have No Culture?](https://www.reddit.com/r/literature/comments/wpneq/is_kafka_boring_or_do_i_have_no_culture/)

76. [Triple Banners Needs to Happen](https://www.reddit.com/r/Genshin_Impact/comments/1fgbygh/triple_banners_needs_to_happen_this_is_getting/)

77. [How Did Mahomes Get So Good?](https://www.reddit.com/r/NFLNoobs/comments/1b1tib7/how_did_mahomes_get_so_good/)

78. [Monitoring Kafka with Burrow - Part 2](https://community.cloudera.com/t5/Community-Articles/Monitoring-Kafka-with-Burrow-Part-2/ta-p/246185)


