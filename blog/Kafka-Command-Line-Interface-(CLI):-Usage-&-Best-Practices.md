







# Overview

The Kafka Command Line Interface \(CLI) is an interactive shell environment that provides developers and administrators with a powerful set of tools to manage Apache Kafka resources programmatically. As the fastest and most efficient interface for interacting with a Kafka cluster, the CLI offers essential functionality for creating and configuring topics, producing and consuming messages, managing consumer groups, and monitoring cluster health. This comprehensive guide explores the Kafka CLI's capabilities, common use cases, configuration options, best practices, and troubleshooting approaches to help you effectively leverage this versatile toolset.



![](https://image.automq.com/wiki/blog/kafka-command-line-interface-usage-best-practices/1.png)



## Understanding Kafka CLI Tools

Kafka CLI tools consist of various shell scripts located in the  ``` /bin ```  directory of the Kafka distribution. These scripts provide a wide range of functionality for interacting with Kafka clusters, managing topics, producing and consuming messages, and handling administrative tasks. The CLI is particularly valuable for quick testing, troubleshooting, and automation without requiring code development.

## Essential Kafka CLI Commands

The following table presents the most commonly used Kafka CLI commands organized by function:

![](https://image.automq.com/wiki/blog/kafka-command-line-interface-usage-best-practices/2.png)



Let's examine each of these categories in more detail with their specific usage patterns.

### Topic Management Commands

Topic management is one of the most common uses of the Kafka CLI. Here are detailed commands for managing Kafka topics:

```

# Create a topic with 3 partitions and replication factor of 1
bin/kafka-topics.sh --bootstrap-server localhost:9092 --create --topic my-topic --partitions 3 --replication-factor 1

# List all topics in the cluster
bin/kafka-topics.sh --bootstrap-server localhost:9092 --list

# Describe a specific topic
bin/kafka-topics.sh --bootstrap-server localhost:9092 --describe --topic my-topic

# Add partitions to an existing topic
bin/kafka-topics.sh --bootstrap-server localhost:9092 --alter --topic my-topic --partitions 6

# Delete a topic (if delete.topic.enable=true)
bin/kafka-topics.sh --bootstrap-server localhost:9092 --delete --topic my-topic


```

These commands allow administrators to create, monitor, modify, and remove topics as needed\[1\]\[2\].

### Producer and Consumer Commands

The CLI provides tools for producing messages to topics and consuming messages from topics:

```

# Start a console producer to send messages to a topic
bin/kafka-console-producer.sh --bootstrap-server localhost:9092 --topic my-topic

# Start a console consumer to read messages from a topic
bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic my-topic

# Consume messages from the beginning of a topic
bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic my-topic --from-beginning

# Consume messages as part of a consumer group
bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic my-topic --group my-group


```

These commands enable interactive testing of message production and consumption, which is valuable for debugging and verification\[3\].

### Consumer Group Management

Consumer groups can be managed and monitored using these commands:

```

# List all consumer groups
bin/kafka-consumer-groups.sh --bootstrap-server localhost:9092 --list

# Describe a consumer group (shows partitions, offsets, lag)
bin/kafka-consumer-groups.sh --bootstrap-server localhost:9092 --describe --group my-group

# Reset offsets for a consumer group
bin/kafka-consumer-groups.sh --bootstrap-server localhost:9092 --reset-offsets --group my-group --topic my-topic --to-earliest --execute

# Delete a consumer group
bin/kafka-consumer-groups.sh --bootstrap-server localhost:9092 --delete --group my-group


```

These commands help in monitoring consumer progress, diagnosing performance issues, and managing consumer offsets\[2\].

## Common Use Cases for Kafka CLI

The Kafka CLI serves several important use cases that make it an essential tool for Kafka administrators and developers.

### Testing and Verification

The CLI is ideal for quickly testing Kafka cluster functionality. For example, you can verify that messages can be successfully produced and consumed:

```

# Terminal 1: Start a consumer
bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic test-topic

# Terminal 2: Produce test messages
bin/kafka-console-producer.sh --bootstrap-server localhost:9092 --topic test-topic


```

### Data Backfilling

When you need to import historical data into Kafka, the console producer can read data from files:

```

# Import data from a file to a Kafka topic
cat data.json | bin/kafka-console-producer.sh --bootstrap-server localhost:9092 --topic my-topic


```

This approach is useful for one-time data imports or testing with sample datasets\[3\].

### Shell Scripting and Automation

The Kafka CLI can be incorporated into shell scripts to automate operations, such as monitoring logs or performing scheduled administrative tasks. For example:

```

#!/bin/bash
while true
do
  sleep 60
  new_checksum=$(md5sum $LOGFILE | awk '{ print $1 }')
  if [ "$new_checksum" != "$checksum" ]; then
    # Produce the updated log to the security log topic
    kafka-console-producer --topic full-security-log --bootstrap-server localhost:9092 < security_events.log
  fi
done


```

This makes it easy to incorporate Kafka operations into broader automation workflows\[3\].

## Configuration and Setup

### Installation and Basic Setup

To use Kafka CLI tools, you need to have Apache Kafka installed:

1. Download Kafka from the Apache Kafka website

2. Extract the downloaded file:  ``` tar -xzf kafka_2.13-3.1.0.tgz ```

3. Navigate to the Kafka directory:  ``` cd kafka_2.13-3.1.0 ```

4. Set up environment variables \(optional but recommended):

```

export KAFKA_HOME=/path/to/kafka
export PATH=$PATH:$KAFKA_HOME/bin


```

### Starting the Kafka Environment

For a basic development environment, you need to start ZooKeeper \(if using ZooKeeper mode) and then Kafka:

```

# Start ZooKeeper (if using ZooKeeper mode)
bin/zookeeper-server-start.sh config/zookeeper.properties

# Start Kafka
bin/kafka-server-start.sh config/server.properties


```

## Secure Connections

For secure Kafka clusters, additional configuration is needed. Common authentication methods include:

### SASL Authentication

```

bin/kafka-topics.sh --bootstrap-server kafka:9092 --command-config client.properties --list

```

Where  ``` client.properties ```  contains:

```

security.protocol=SASL_SSL
sasl.mechanism=PLAIN
sasl.jaas.config=org.apache.kafka.common.security.plain.PlainLoginModule required username="user" password="password";

```

### SSL Configuration

```

bin/kafka-console-producer.sh --bootstrap-server kafka:9093 --producer.config client-ssl.properties --topic my-topic


```

These security configurations ensure that CLI tools can connect to secured Kafka clusters\[4\].

## Best Practices for Kafka CLI

### General Best Practices

1. **Use scripts for repetitive tasks** : Create shell scripts for common operations to ensure consistency.

2. **Set default configurations** : Use configuration files with the  ``` -command-config ```  parameter to avoid typing the same options repeatedly.

3. **Test in development first** : Always test commands in a development environment before executing in production.

4. **Document commands** : Maintain documentation of frequently used commands and their parameters.

### Production Environment Considerations

1. **Limit direct access** : Restrict access to production Kafka CLI tools to authorized administrators only.

2. **Use read-only operations** : Prefer read-only operations \(like  ``` -describe ```  and  ``` -list ``` ) when possible.

3. **Double-check destructive commands** : Carefully verify commands that modify or delete data before executing them.

4. **Handle encoded messages carefully** : When working with encoded messages, ensure consumers use the same schema as producers\[3\].

### Performance Optimization

1. **Batch operations** : When possible, batch related operations to minimize connections to the Kafka cluster.

2. **Be careful with **  ``` -from-beginning ``` : Avoid using this flag on large topics as it may overload the system.

3. **Use specific partitions** : When debugging, specify partitions directly to limit the amount of data processed.

4. **Monitor resource usage** : Keep an eye on CPU and memory usage when running resource-intensive CLI commands.

## Troubleshooting Common Issues

When working with Kafka CLI, you may encounter various issues. Here are some common problems and their solutions:

### Broker Connectivity Issues

**Problem** : Unable to connect to Kafka brokers

**Solutions** :

- Verify that broker addresses in  ``` -bootstrap-server ```  are correct

- Check network connectivity and firewall rules

- Ensure the Kafka brokers are running

- Verify that security configuration matches broker settings\[5\]

### Topic Management Issues

**Problem** : Topic creation failing

**Solutions** :

- Check if the Kafka cluster has sufficient resources

- Verify that topic configuration is valid

- Ensure you have necessary permissions

- Check if a topic with the same name already exists\[5\]

### Consumer Group Issues

**Problem** : Consumer group not working properly

**Solutions** :

- Use  ``` kafka-consumer-groups.sh ```  to verify current status

- Check consumer configurations

- Verify permissions for the consumer group

- Ensure the topic exists and has messages\[6\]

## Conclusion

The Kafka CLI provides a powerful and efficient way to interact with Kafka clusters, offering essential functionality for developers and administrators. By understanding the available commands, following best practices, and knowing how to troubleshoot common issues, you can effectively leverage the CLI for various Kafka operations.

For simple tasks and administrative operations, the CLI remains the fastest and most direct approach. For more complex scenarios or when a graphical interface is preferred, alternative tools like Conduktor, Redpanda Console, or Confluent Control Center can complement the CLI experience.

Whether you're testing a new Kafka setup, troubleshooting issues, or automating operations, mastering the Kafka CLI is essential for anyone working with Kafka in development or production environments.



If you find this content helpful, you might also be interested in our product [AutoMQ](https://automq.com/). AutoMQ is a cloud-native alternative to Kafka by decoupling durability to S3 and EBS. 10x Cost-Effective. No Cross-AZ Traffic Cost. Autoscale in seconds. Single-digit ms latency. AutoMQ now is [source code available](https://github.com/AutoMQ/automq) on github. Big Companies Worldwide are Using AutoMQ. Check the following case studies to learn more:

- [Grab: Driving Efficiency with AutoMQ in DataStreaming Platform](https://www.youtube.com/watch?v=IB8sh639Rsg)

- [Palmpay Uses AutoMQ to Replace Kafka, Optimizing Costs by 50%\+](https://www.automq.com/blog/palmpay-uses-automq-to-replace-kafka)

- [AutoMQ help Geely Auto\(Fortune Global 500) solve the pain points of Kafka elasticity in the V2X scenario](https://www.automq.com/blog/automq-help-geely-auto-solve-the-pain-points-of-kafka-elasticity-in-the-v2x-scenario)

- [How Asia’s Quora Zhihu uses AutoMQ to reduce Kafka cost and maintenance complexity](https://www.automq.com/blog/how-asias-quora-zhihu-use-automq-to-reduce-kafka-cost-and-maintenance-complexity)

- [XPENG Motors Reduces Costs by 50%\+ by Replacing Kafka with AutoMQ](https://www.automq.com/blog/xpeng-motors-reduces-costs-by-50-by-replacing-kafka-with-automq)

- [Asia's GOAT, Poizon uses AutoMQ Kafka to build observability platform for massive data\(30 GB/s)](https://www.automq.com/blog/asiax27s-goat-poizon-uses-automq-kafka-to-build-a-new-generation-observability-platform-for-massive-data)

- [AutoMQ Helps CaoCao Mobility Address Kafka Scalability During Holidays](https://www.automq.com/blog/automq-helps-caocao-mobility-address-kafka-scalability-issues-during-mid-autumn-and-national-day)

- [JD.com](https://www.automq.com/blog/jdcom-automq-cubefs-trillion-scale-kafka-messaging)[ x AutoMQ x CubeFS: A Cost-Effective Journey at Trillion-Scale Kafka Messaging](https://www.automq.com/blog/jdcom-automq-cubefs-trillion-scale-kafka-messaging)

![](https://image.automq.com/wiki/blog/kafka-command-line-interface-usage-best-practices/3.png)



### References:

1. [Klient: A native, statically-compiled command line](https://www.reddit.com/r/golang/comments/10z4lzy/klient_a_native_staticallycompiled_command_line/)

2. [Getting an error when trying to consume](https://www.reddit.com/r/apachekafka/comments/wlvvfz/confluent_getting_an_error_when_trying_to_consume/)

3. [Kafka topics not showing up with the command](https://www.reddit.com/r/apachekafka/comments/t995bu/kafka_topics_not_showing_up_with_the_command_but/)

4. [Need help installing Confluent Platform](https://www.reddit.com/r/apachekafka/comments/i5wnve/need_help_installing_confluent_platform_unknown/)

5. [Do you skip the service layer?](https://www.reddit.com/r/golang/comments/1e7fc7b/do_you_skip_the_service_layer/)

6. [Kafka UI for AWS MSK](https://www.reddit.com/r/devops/comments/1c6fsaz/kafka_ui_for_aws_msk/)

7. [Conduktor Platform CLI Reference](https://docs.conduktor.io/platform/reference/cli-reference/)

8. [Kafka Tools](https://docs.confluent.io/kafka/operations-tools/kafka-tools.html)

9. [Kafka-acls CLI error with Confluent Cloud instance](https://www.reddit.com/r/apachekafka/comments/1hyh849/kafkaacls_cli_error_with_confluent_cloud_instance/)

10. [Kafka CLI Commands](https://hevodata.com/learn/kafka-cli-commands/)

11. [Apache Kafka CLI Cheat Sheet](https://www.webhat.in/article/devops/apache-kafka-cli-cheat-sheet-essential-commands/)

12. [Kafka Tutorial: Kafka Cheat Sheet](https://www.redpanda.com/guides/kafka-tutorial-kafka-cheat-sheet)

13. [Kafka Server Setup and CLI Tutorial](https://myknowtech.com/blog/code-vault/kafka-server-setup-and-cli-tutorial/)

14. [Troubleshooting and Debugging in Kafka](https://www.danielsobrado.com/blog/troubleshooting-and-debugging-in-kafka/)

15. [Confluent CLI Command Reference](https://docs.confluent.io/confluent-cli/current/command-reference/overview.html)

16. [Web User Interface Tools for Kafka](https://www.redpanda.com/blog/web-user-interface-tools-kafka)

17. [Redpanda Console](https://github.com/redpanda-data/console)

18. [Kafka Tutorial: Kafka Console Producer](https://www.redpanda.com/guides/kafka-tutorial-kafka-console-producer)

19. [CLI tool for viewing/writing to and from Kafka](https://www.reddit.com/r/golang/comments/i54dnl/cli_tool_for_viewingwriting_to_and_from_kafka/)

20. [MonKafka: Building a Kafka broker from scratch](https://www.reddit.com/r/apachekafka/comments/1hnkrzi/monkafka_building_a_kafka_broker_from_scratch/)

21. [MSK tutorial does not seem to work](https://www.reddit.com/r/aws/comments/10l5pe9/msk_tutorial_does_not_seem_to_work_specific/)

22. [How do I cleanup zombie consumer groups on Kafka?](https://www.reddit.com/r/apachekafka/comments/1f32ncm/how_do_i_cleanup_zombie_consumer_groups_on_kafka/)

23. [Struggling to create a S3 sink connector](https://www.reddit.com/r/dataengineering/comments/12vo2mm/struggling_to_create_a_s3_sink_connector_with/)

24. [User pwarnock comments](https://www.reddit.com/user/pwarnock/comments/)

25. [Do you use Kafka mostly via the CLI?](https://www.reddit.com/r/apachekafka/comments/1gs5tcu/do_you_use_kafka_mostly_via_the_cli/)

26. [Kafka CLI Cheat Sheet: The Coding Interface](https://www.reddit.com/r/apachekafka/comments/t0utvu/kafka_cli_cheat_sheet_the_coding_interface/)

27. [How to list all active connections on Kafka?](https://www.reddit.com/r/apachekafka/comments/x48sbo/how_to_list_all_active_connections_on_kafka/)

28. [What are your top frustrations with Kafka?](https://www.reddit.com/r/apachekafka/comments/p1e7fy/what_are_your_top_frustrations_with_kafka/)

29. [A few starter questions: What is a good setup for...](https://www.reddit.com/r/apachekafka/comments/srr3xf/a_few_starter_questions_what_is_a_good_setup_for/)

30. [Need help with receiving messages from multiple...](https://www.reddit.com/r/apachekafka/comments/1bvk1ic/need_help_with_receiving_messages_from_multiple/)

31. [Messages Behind in Confluent Cloud Kafka S3 Sink](https://www.reddit.com/r/apachekafka/comments/199n8tz/messages_behind_in_confluent_cloud_kafka_s3_sink/)

32. [Getting Started with Kafka Command Line Tools](https://www.danielsobrado.com/blog/getting-started-with-kafka-command-line-tools/)

33. [12 Kafka Best Practices: Run Kafka Like the Pros](https://www.instaclustr.com/education/12-kafka-best-practices-run-kafka-like-the-pros/)

34. [Apache Kafka CLI Tutorial](https://www.youtube.com/watch?v=7CNuOeXIEuU)

35. [Common Kafka Errors and How to Resolve Them](https://www.meshiq.com/common-kafka-errors-and-how-to-resolve-them/)

36. [Create Kafka Environment Using Confluent Cloud CLI](http://www.javanibble.com/create-kafka-environment-using-confluent-cloud-cli/)

37. [Best Practices for Console Cases](https://support.conduktor.io/hc/en-gb/articles/24669827507217-Best-Practices-for-Console-Cases)

38. [Redpanda vs Kafka Comparison](https://quix.io/blog/redpanda-vs-kafka-comparison)

39. [Kafka Consumer CLI Tutorial](https://learn.conduktor.io/kafka/kafka-consumer-cli-tutorial/)

40. [AWS CLI Command Reference - Kafka](https://docs.aws.amazon.com/cli/latest/reference/kafka/)

41. [Kafka CLI Tutorial](https://learn.conduktor.io/kafka/kafka-cli-tutorial/)

42. [Troubleshooting Kafka: Common Issues and Their Resolutions](https://www.codefro.com/2023/08/05/troubleshooting-kafka-common-issues-and-their-resolutions-in-kafka-applications/)

43. [Install and Use Confluent CLI](https://www.alibabacloud.com/help/tc/apsaramq-for-kafka/cloud-message-queue-confluent-edition/install-and-use-confluent-cli)

44. [Confluent Cloud vs Kafka Open Source](https://www.reddit.com/r/apachekafka/comments/o393gd/confluent_cloud_vs_kafka_open_source/)

45. [Great Resources to Learn and Master Kafka](https://www.reddit.com/r/apachekafka/comments/17elhxq/great_resources_to_learn_and_master_kafka/)

46. [Anyone Managed to Get Knative Working with Kafka?](https://www.reddit.com/r/kubernetes/comments/1bijy10/anyone_managed_to_get_knative_working_with/)

47. [Completely Confused About KRaft Mode Setup](https://www.reddit.com/r/apachekafka/comments/1iizee6/completely_confused_about_kraft_mode_setup_for/)

48. [Needed Help for Troubleshooting AWS MSK](https://www.reddit.com/r/aws/comments/1h11qqt/needed_help_for_troubleshooting_aws_msk/)

49. [What Big Problems with Apache Kafka Do You Have?](https://www.reddit.com/r/apachekafka/comments/spbj8r/what_big_problems_with_apache_kafka_do_you_have/)

50. [Which Kafka Client Library Should I Use?](https://www.reddit.com/r/golang/comments/12ij4jn/which_kafka_client_library_should_i_use/)

51. [Does Anyone Know Good Tutorials for Kafka?](https://www.reddit.com/r/apachekafka/comments/1bsjgsb/does_anyone_know_good_tutorials_for_kafka/)

52. [Great Resources to Learn and Master Kafka](https://www.reddit.com/r/apachekafka/comments/17elhxq/great_resources_to_learn_and_master_kafka/?tl=it)

53. [Kafka Introduction with CLI Commands](https://blog.knoldus.com/kafka-introduction-with-cli-commands/)

54. [Conduktor CTL](https://github.com/conduktor/ctl)

55. [QuestDB: Third Party Tools - Redpanda](https://questdb.com/docs/third-party-tools/redpanda/)

56. [Kafkactl](https://github.com/fgrosse/kafkactl)

57. [Getting Started with Apache Kafka](https://www.youtube.com/watch?v=HQYSapbr5J4)

58. [Step by Step Guide to Redpanda Console for Kafka](https://risingwave.com/blog/step-by-step-guide-to-redpanda-console-for-kafka/)

59. [Common Kafka Commands and Core Concepts](https://dev.to/truongpx396/common-kafka-commands-and-core-concepts-4ol2)

60. [Kafka Tutorial: Consumer Configuration](https://www.redpanda.com/guides/kafka-tutorial-kafka-consumer-config)

61. [Kafka ETL Tool: Is There Any?](https://www.reddit.com/r/apachekafka/comments/1125ulo/kafka_etl_tool_is_there_any/)

62. [Terminal UI for Kafka: KafUI](https://www.reddit.com/r/apachekafka/comments/1ftvcvw/terminal_ui_for_kafka_kafui/)

63. [State Store Data: Confluent Kafka Table](https://www.reddit.com/r/apachekafka/comments/1ebuy1l/state_store_data_confluent_kafka_table/)

64. [How Are You All Handling Config Files?](https://www.reddit.com/r/Python/comments/w1utza/how_are_you_all_handling_config_files/)

65. [Should I Run Kafka on K8s?](https://www.reddit.com/r/apachekafka/comments/1h4xzhh/should_i_run_kafka_on_k8s/)

66. [Properly Setting Advertised Listeners for Docker](https://www.reddit.com/r/apachekafka/comments/1bnry4f/properly_setting_advertised_listeners_for_docker/)

67. [Looking for Reviews on MSK in Production](https://www.reddit.com/r/aws/comments/oof5aw/looking_for_reviews_on_msk_in_production/)

68. [What is the Right Way to Create Topics in Kafka?](https://www.reddit.com/r/apachekafka/comments/qv0bs6/what_is_the_right_way_to_create_topics_in_kafka/)

69. [Is Redpanda Going to Replace Apache Kafka?](https://www.reddit.com/r/dataengineering/comments/13ahkh7/is_redpanda_going_to_replace_apache_kafka/)

70. [Kafka Advanced Use Cases](https://techdocs.broadcom.com/us/en/ca-enterprise-software/devops/devtest-solutions/10-6/reference/test-step-descriptions/apache-kafka-steps/kafka-advanced-use-cases.html)

71. [Kafka Producer CLI Tutorial](https://learn.conduktor.io/kafka/kafka-producer-cli-tutorial/)

72. [AWS CLI Command Reference - Kafka](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/kafka/index.html)

73. [Kafka Post-Deployment](https://docs.confluent.io/platform/current/kafka/post-deployment.html)

74. [Using Kafka with the Command Line](https://www.instaclustr.com/support/documentation/kafka/using-kafka/use-kafka-with-the-command-line/)

75. [Apache Kafka Best Practices: Security](https://www.openlogic.com/blog/apache-kafka-best-practices-security)

76. [Kafka Topics CLI Tutorial](https://learn.conduktor.io/kafka/kafka-topics-cli-tutorial/)

77. [Apache Kafka Quickstart](https://kafka.apache.org/quickstart)

78. [Which Kafka Go Client Are You Using?](https://www.reddit.com/r/golang/comments/1hvou9m/which_kafka_go_client_are_you_using_what_do_you/)

79. [How a Docker Container Connects Kafka in Local](https://www.reddit.com/r/apachekafka/comments/1c01mvq/how_a_docker_container_connects_kafka_in_local/)

80. [How to Start Debugging Flush](https://www.reddit.com/r/apachekafka/comments/maohjt/how_to_start_debugging_flush/)

81. [Confluent Kafka Go Client](https://github.com/confluentinc/confluent-kafka-go)

82. [Redpanda Console Configuration](https://github.com/redpanda-data/console/blob/master/docs/config/console.yaml)

83. [Do You Rely on an Enterprise-backed Kafka Version?](https://www.reddit.com/r/apachekafka/comments/14ukbj4/do_you_rely_on_an_enterprisebacked_kafka_version/)

84. [Crates Recommendations for CLI Apps](https://www.reddit.com/r/rust/comments/bywri0/crates_recommendations_for_cli_apps/)

85. [Best Practices for Kafka Clients](https://docs.aws.amazon.com/msk/latest/developerguide/bestpractices-kafka-client.html)


