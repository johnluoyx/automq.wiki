







# Overview

Kafka Access Control Lists \(ACLs) provide a robust authorization framework that determines which authenticated users can perform specific operations on Kafka resources. This comprehensive guide explores Kafka ACL concepts, configuration approaches, management tools, and best practices for implementing effective authorization in your Kafka deployments.

## Understanding Kafka Authorization and ACLs

Kafka authorization determines what an authenticated entity can do once its identity has been verified. Similar to how an ATM allows you access only to your accounts after PIN verification, Kafka enables specific actions for authenticated clients based on their permissions\[17\]. Authorization in Kafka is implemented through Access Control Lists \(ACLs), which specify which users can perform which operations on specific resources.

![](https://image.automq.com/wiki/blog/kafka-acls-authorization-usage-best-practices/1.png)



## Core Authorization Concepts

![](https://image.automq.com/wiki/blog/kafka-acls-authorization-usage-best-practices/2.png)



The authorization framework in Kafka is pluggable and configured using the  ``` authorizer.class.name ```  property. Two primary authorizer implementations are available:

- **AclAuthorizer** : For ZooKeeper-based clusters, storing ACLs in ZooKeeper

- **StandardAuthorizer** : For KRaft-based clusters, storing ACLs in the cluster metadata\[18\]

Each ACL consists of five core components that together define a permission:

![](https://image.automq.com/wiki/blog/kafka-acls-authorization-usage-best-practices/3.png)



Additionally, ACLs can specify a host parameter \(IP address) to limit connections from specific locations, and pattern types \(LITERAL, PREFIX, or WILDCARD) to match resources\[17\].

![](https://image.automq.com/wiki/blog/kafka-acls-authorization-usage-best-practices/4.png)





### The Default Behavior

By default, if a resource has no associated ACLs, access is determined by the  ``` allow.everyone.if.no.acl.found ```  property. Amazon MSK sets this to true by default, meaning resources without explicit ACLs are accessible to all principals\[9\]. However, once you add ACLs to a resource, only authorized principals can access it.

## SASL Authentication with Kafka ACLs

Before authorization can occur, clients must be authenticated. Kafka commonly uses Simple Authentication and Security Layer \(SASL) mechanisms, which provide the authenticated identities that ACLs reference.

### SASL Mechanisms for Authentication

Kafka supports several SASL mechanisms, each with different security characteristics:

![](https://image.automq.com/wiki/blog/kafka-acls-authorization-usage-best-practices/5.png)



It's important to distinguish between SASL/PLAIN \(the authentication mechanism) and SASL_PLAINTEXT/SASL_SSL \(the security protocol). The former refers to username/password credentials, while the latter indicates whether the connection is encrypted with TLS.

## Configuring Kafka ACLs

Setting up ACLs involves both broker and client configuration steps.

### Broker Configuration

To enable ACL authorization on Kafka brokers, add the following to  ``` server.properties ``` :

```

# Enable ACL authorization
authorizer.class.name=kafka.security.authorizer.AclAuthorizer

# Default permission when no ACLs exist for a resource
allow.everyone.if.no.acl.found=true

# Enable SASL mechanisms
sasl.enabled.mechanisms=PLAIN,SCRAM-SHA-512

# Configure security protocol
listeners=SASL_SSL://hostname:9093
security.inter.broker.protocol=SASL_SSL


```

### JAAS Configuration

Java Authentication and Authorization Service \(JAAS) configuration is essential for SASL authentication. For brokers, JAAS configuration should be prefixed with the listener name and SASL mechanism\[13\]:

```

listener.name.sasl_ssl.plain.sasl.jaas.config=org.apache.kafka.common.security.plain.PlainLoginModule required \
    username="admin" \
    password="admin-secret" \
    user_admin="admin-secret" \
    user_alice="alice-secret";


```

### Client Configuration

Clients need corresponding configuration to authenticate to the broker:

```

bootstrap.servers=hostname:9093
security.protocol=SASL_SSL
sasl.mechanism=PLAIN
sasl.jaas.config=org.apache.kafka.common.security.plain.PlainLoginModule required \
    username="alice" \
    password="alice-secret";


```

## Managing Kafka ACLs

Various tools are available for creating, listing, and deleting ACLs in Kafka.

### Command-Line Tools

The primary tool for managing ACLs is the  ``` kafka-acls ```  command-line interface:

```

kafka-acls --bootstrap-server localhost:9092 \
  --command-config admin-client.properties \
  --add \
  --allow-principal User:alice \
  --operation Read \
  --operation Write \
  --topic orders


```

Redpanda provides  ``` rpk acl ```  commands for similar functionality:

```

rpk acl create \
  --allow-principal 'User:Charlie' \
  --operation all \
  --topic pings

```

Confluent Platform offers the  ``` confluent kafka acl ```  command suite with additional capabilities\[14\].

### GUI Tools

Conduktor provides a graphical interface for ACL management with views for visualizing relationships between principals and resources. It offers a wizard to simplify ACL creation based on common use cases and supports importing/exporting ACLs in CSV format\[7\].

### Importing and Exporting ACLs

For managing ACLs at scale, tools like Kafka Security Manager \(KSM) allow using external sources \(like GitHub repositories) as the source of truth for ACLs. This provides auditability, rollback capabilities, and prevents unauthorized ACL modifications directly in Kafka\[15\].

## Common Use Cases and ACL Patterns

Different scenarios require different ACL configurations:

### Producer Access

To grant a user write access to a topic:

```

kafka-acls --bootstrap-server localhost:9092 \
  --add \
  --allow-principal User:producer \
  --operation Write \
  --operation Create \
  --operation Describe \
  --topic orders


```

### Consumer Access

To grant a user read access to a topic and consumer group:

```

kafka-acls --bootstrap-server localhost:9092 \
  --add \
  --allow-principal User:consumer \
  --operation Read \
  --operation Describe \
  --topic orders \
  --group order-processors


```

### Admin Access

For administrative users who need cluster-wide permissions:

```

kafka-acls --bootstrap-server localhost:9092 \
  --add \
  --allow-principal User:admin \
  --operation All \
  --cluster


```

## KRaft Mode Considerations

When using KRaft mode \(ZooKeeper-less Kafka), some special considerations apply:

- KRaft-backed clusters cannot use SCRAM for controller-to-controller authentication

- SASL credentials should be created before brokers start running

- For KRaft with SASL/PLAIN, you need the configuration property  ``` sasl.mechanism.controller.protocol=PLAIN ``` \[3\]

## Best Practices for Kafka ACLs

Implementing the following practices can enhance security and manageability:

### Security Recommendations

- Always use TLS with SASL to encrypt credentials in transit

- Prefer SASL/SCRAM or SASL/GSSAPI over SASL/PLAIN in production environments

- Implement proper credential management and rotation procedures

- Configure ACLs with the principle of least privilege

- Regularly audit and review ACL assignments

### Mechanism Selection

Choose your SASL mechanism based on your existing infrastructure:

![](https://image.automq.com/wiki/blog/kafka-acls-authorization-usage-best-practices/6.png)



### Avoiding Common Issues

- Always use TLS with SASL/PLAIN to prevent credential exposure

- Ensure correct JAAS configuration for each listener and mechanism

- When using KRaft mode, set  ``` super.users ```  correctly to allow broker-to-controller communication

- Verify that client configurations match broker configurations for the selected mechanism\[13\]

### Troubleshooting Common ACL Issues

Common authorization and authentication issues include:

- **SaslAuthenticationException** : Verify correct credentials and SASL mechanism configuration

- **SSL handshake failed** : Check TLS certificates and truststore/keystore configuration

- **Could not find KafkaServer entry in JAAS configuration** : Ensure proper JAAS configuration for controllers in KRaft mode

- **Unexpected Kafka request during SASL handshake** : Verify client is properly configured for SASL authentication

## Conclusion

Kafka ACLs provide a flexible and powerful mechanism for controlling access to your Kafka resources. By understanding the core concepts, implementing appropriate authentication mechanisms, and following best practices, you can create a secure and well-managed Kafka deployment that balances security needs with operational requirements.

Remember that ACLs are just one component of a comprehensive security strategy for Kafka. Combining ACLs with proper network security, TLS encryption, and secure credential management creates a defense-in-depth approach that effectively protects your Kafka infrastructure and data.



If you find this content helpful, you might also be interested in our product [AutoMQ](https://automq.com/). AutoMQ is a cloud-native alternative to Kafka by decoupling durability to S3 and EBS. 10x Cost-Effective. No Cross-AZ Traffic Cost. Autoscale in seconds. Single-digit ms latency. AutoMQ now is [source code available](https://github.com/AutoMQ/automq) on github. Big Companies Worldwide are Using AutoMQ. Check the following case studies to learn more:

- [Grab: Driving Efficiency with AutoMQ in DataStreaming Platform](https://www.youtube.com/watch?v=IB8sh639Rsg)

- [Palmpay Uses AutoMQ to Replace Kafka, Optimizing Costs by 50%\+](https://www.automq.com/blog/palmpay-uses-automq-to-replace-kafka)

- [AutoMQ help Geely Auto\(Fortune Global 500) solve the pain points of Kafka elasticity in the V2X scenario](https://www.automq.com/blog/automq-help-geely-auto-solve-the-pain-points-of-kafka-elasticity-in-the-v2x-scenario)

- [How Asia’s Quora Zhihu uses AutoMQ to reduce Kafka cost and maintenance complexity](https://www.automq.com/blog/how-asias-quora-zhihu-use-automq-to-reduce-kafka-cost-and-maintenance-complexity)

- [XPENG Motors Reduces Costs by 50%\+ by Replacing Kafka with AutoMQ](https://www.automq.com/blog/xpeng-motors-reduces-costs-by-50-by-replacing-kafka-with-automq)

- [Asia's GOAT, Poizon uses AutoMQ Kafka to build observability platform for massive data\(30 GB/s)](https://www.automq.com/blog/asiax27s-goat-poizon-uses-automq-kafka-to-build-a-new-generation-observability-platform-for-massive-data)

- [AutoMQ Helps CaoCao Mobility Address Kafka Scalability During Holidays](https://www.automq.com/blog/automq-helps-caocao-mobility-address-kafka-scalability-issues-during-mid-autumn-and-national-day)

- [JD.com](https://www.automq.com/blog/jdcom-automq-cubefs-trillion-scale-kafka-messaging)[ x AutoMQ x CubeFS: A Cost-Effective Journey at Trillion-Scale Kafka Messaging](https://www.automq.com/blog/jdcom-automq-cubefs-trillion-scale-kafka-messaging)

![](https://image.automq.com/wiki/blog/kafka-acls-authorization-usage-best-practices/7.png)



### References:

1. [Kafka-ACLs CLI Error with Confluent Cloud Instance](https://www.reddit.com/r/apachekafka/comments/1hyh849/kafkaacls_cli_error_with_confluent_cloud_instance/)

2. [Kafka Security: Managing Consumer Groups Across](https://www.reddit.com/r/apachekafka/comments/m8ozga/kafka_security_managing_consumer_groups_across/)

3. [Migrating Security ACLs to New Cluster \(KRaft)](https://www.reddit.com/r/apachekafka/comments/16nfw23/migrating_security_acls_to_new_cluster_kraft/)

4. [Java KafkaAdminClient: Querying ACLs by Principal](https://www.reddit.com/r/apachekafka/comments/pmddcw/java_kafkaadminclient_querying_acls_by_principal/)

5. [KafkaTopical: The Kafka UI for Engineers and Admins](https://www.reddit.com/r/apachekafka/comments/1e72tvv/kafkatopical_the_kafka_ui_for_engineers_and_admins/)

6. [MirrorMaker Seems Too Complicated for What It Is](https://www.reddit.com/r/apachekafka/comments/1hsj8vm/mirrormaker_seems_to_complicated_for_what_it_is/)

7. [Kafka Access Control List \(ACL)](https://docs.conduktor.io/desktop/features/kafka-access-control-list-acl/)

8. [Built-in Security with ACLs](https://www.redpanda.com/blog/built-in-security-with-acls)

9. [Amazon MSK ACLs](https://docs.aws.amazon.com/msk/latest/developerguide/msk-acls.html)

10. [Kafka Demo: ACL Authorization](https://jaceklaskowski.gitbooks.io/apache-kafka/content/kafka-demo-acl-authorization.html)

11. [Access Management Authorization ACL](https://docs.arenadata.io/en/ADStreaming/current/how-to/kafka/access_management/authorization/acl.html)

12. [Simple ACL Authorization](https://docs.cloudera.com/csm-operator/1.0/kafka-security/topics/csm-op-authz-simple-acl.html)

13. [How to Manage Kafka ACLs for Enhanced Security](https://www.meshiq.com/how-to-manage-kafka-acls-for-enhanced-security/)

14. [Confluent Kafka ACL List](https://docs.confluent.io/confluent-cli/current/command-reference/kafka/acl/confluent_kafka_acl_list.html)

15. [Kafka Security Manager](https://github.com/conduktor/kafka-security-manager)

16. [Creating an ACL](https://docs.byteplus.com/en/docs/kafka/creating-an-ACL)

17. [Security Authorization](https://developer.confluent.io/courses/security/authorization/)

18. [ACLs Overview](https://docs.confluent.io/platform/current/security/authorization/acls/overview.html)

19. [Kafka ACL Management](https://www.instaclustr.com/support/documentation/kafka/using-kafka/kafka-acl-management/)

20. [How Can I Start Kafka with User Anonymous](https://www.reddit.com/r/apachekafka/comments/zep5i1/how_can_i_start_kafka_with_user_anonymous/)

21. [Kafka KRaft Authentication](https://www.reddit.com/r/apachekafka/comments/16xwqph/kafka_kraft_authentication/)

22. [AWS MSK ACL](https://www.reddit.com/r/apachekafka/comments/1auu6du/aws_msk_acl/)

23. [Gathering Opinions on Kafka Management Tools](https://www.reddit.com/r/devops/comments/q2qz6u/gathering_opinions_on_kafka_management_tools/)

24. [Company Decide to Use Kafka MSK](https://www.reddit.com/r/devops/comments/wwmou7/company_decide_to_use_kafka_msk/)

25. [What's the Most Complex Piece of Technology In](https://www.reddit.com/r/devops/comments/1dzzshs/whats_the_most_complex_piece_of_technology_in/)

26. [MSK Topic Level Security](https://www.reddit.com/r/aws/comments/p6o3fu/msk_topic_level_security/)

27. [How Do You Identify Producers Writing to Kafka](https://www.reddit.com/r/apachekafka/comments/1gvn845/how_do_you_identify_producers_writing_to_kafka/)

28. [AWS MSK Kafka ACL Infrastructure as Code](https://www.reddit.com/r/apachekafka/comments/1g9ps02/aws_msk_kafka_acl_infrastructure_as_code/)

29. [I Made a New GUI for Apache Kafka](https://www.reddit.com/r/apachekafka/comments/14xynyt/i_made_a_new_gui_for_apache_kafka/)

30. [A List of GUI Tools for Working with Apache Kafka](https://www.reddit.com/r/apachekafka/comments/x9sov2/a_list_of_gui_tools_for_working_with_apache_kafka/)

31. [Kafka Alternatives Most DE Job Descriptions Want](https://www.reddit.com/r/dataengineering/comments/qhwvns/kafka_alternatives_most_de_job_descriptions_want/)

32. [Manage Network Policies and Kafka ACLs in a](https://www.reddit.com/r/kubernetes/comments/yvzbja/manage_network_policies_and_kafka_acls_in_a/)

33. [Looking for Resources on Kafka/Confluent CI/CD Best](https://www.reddit.com/r/apachekafka/comments/ihlzts/looking_for_resources_on_kafkaconfluent_cicd_best/)

34. [ZooKeeper ACLs Kafka](https://docs.cloudera.com/runtime/7.3.1/zookeeper-security/topics/zookeeper-acls-kafka.html)

35. [Managing ACLs](https://docs.confluent.io/platform/current/security/authorization/acls/manage-acls.html)

36. [Access Control ACL](https://docs.confluent.io/cloud/current/security/access-control/acl.html)

37. [ACLs Advanced Insights](https://docs.conduktor.io/desktop/features/kafka-access-control-list-acl/acls-advanced-insights/)

38. [Secure Kafka Deployment Best Practices](https://www.confluent.io/blog/secure-kafka-deployment-best-practices/)

39. [Configuring Kafka](https://docs.redhat.com/en/documentation/red_hat_streams_for_apache_kafka/2.1/html/using_amq_streams_on_rhel/configuring_kafka)

40. [Confluent CLI Kafka ACL Index](https://docs.confluent.io/confluent-cli/current/command-reference/kafka/acl/index.html)

41. [What are the Necessary Kafka Permissions Required by Conduktor Console](https://support.conduktor.io/hc/en-gb/articles/18366618596753-What-are-the-necessary-Kafka-permissions-required-by-Conduktor-Console)

42. [Authorization ACL](https://docs.redpanda.com/current/manage/security/authorization/acl/)

43. [Essential Kafka Security Best Practices for 2024](https://www.meshiq.com/essential-kafka-security-best-practices-for-2024/)

44. [For Some Reason My Mirror Maker 2 Runs But Does](https://www.reddit.com/r/apachekafka/comments/1c5r0h8/for_some_reason_my_mirror_maker_2_runs_but_does/)

45. [Are Micro Services That Both Produce and Consume](https://www.reddit.com/r/apachekafka/comments/mcaure/are_micro_services_that_both_produce_and_consume/)

46. [Deep Dive into Apache Kafka Storage Internals](https://www.reddit.com/r/apachekafka/comments/rihts3/deep_dive_into_apache_kafka_storage_internals/)

47. [Why Kafka and Not FIFO Queues for Cloud Providers](https://www.reddit.com/r/dataengineering/comments/1iq85kx/why_kafka_and_not_fifo_queues_for_cloud_providers/)

48. [Keeping Track of Users](https://www.reddit.com/r/apachekafka/comments/qctzf1/keeping_track_of_users/)

49. [MirrorMaker2 Not Replicating Any Consumer Groups](https://www.reddit.com/r/apachekafka/comments/17l5nsn/mirrormaker2_not_replicating_any_consumer_groups/)

50. [What Do You Think is the Biggest Differences](https://www.reddit.com/r/aws/comments/17ibnp6/what_do_you_think_is_the_biggest_differences/)

51. [What Do You Do for Syslog](https://www.reddit.com/r/networking/comments/mvo423/what_do_you_do_for_syslog/)

52. [Configuring Security for Kafka is More](https://www.reddit.com/r/apachekafka/comments/f5qgf4/configuring_security_for_kafka_is_more/)

53. [What Can Linux Do That Windows Server Can't](https://www.reddit.com/r/sysadmin/comments/8705g0/what_can_linux_do_that_windows_server_cant/)

54. [Logging to Syslog Server](https://www.reddit.com/r/networking/comments/3ssf0l/logging_to_syslog_server/)

55. [Kafka vs RabbitMQ](https://www.reddit.com/r/devops/comments/tdcvq5/kafka_vs_rabbitmq/)

56. [A Deep Dive into Apache Kafka Challenges and Solutions](https://risingwave.com/blog/a-deep-dive-into-apache-kafka-challenges-and-solutions/)

57. [Apache Kafka Concepts: Authorization and ACLs Explained](https://community.getorchestra.io/apache-foundation/apache-kafka-concepts-authorization-and-acls-explained/)

58. [No Access Denied: Our Transition to Kafka ACLs](https://zendesk.engineering/no-access-denied-our-transition-to-kafka-acls-5905d29fb7cf)

59. [System Design Deep Dives: Kafka](https://www.hellointerview.com/learn/system-design/deep-dives/kafka)

60. [Improve Kafka Security with ACLs](https://www.gravitee.io/blog/improve-kafka-security-with-acls)

61. [Get Started with Kafka Architecture](https://developer.confluent.io/courses/architecture/get-started/)

62. [Confluent Platform Discussions](https://groups.google.com/g/confluent-platform/c/G-_aGYbTXZE)

63. [Kafka ACL Issues Using Java Code](https://codemia.io/knowledge-hub/path/kafka_acl_issue_using_java_code)

64. [Kafka Architecture Deep Dive](https://www.linkedin.com/pulse/kafka-architecture-deep-dive-diwakar-shukla-eaypc)

65. [Kafka Tools: Kafka ACLs](https://jaceklaskowski.gitbooks.io/apache-kafka/content/kafka-tools-kafka-acls.html)

66. [Deep Dive into Apache Kafka's Advanced Capabilities](https://celerdata.com/glossary/a-deep-dive-into-apache-kafkas-advanced-capabilities)

67. [Getting Started: Apache Kafka .NET](https://www.reddit.com/r/dotnet/comments/i4sfu7/getting_started_apache_kafka_net)

68. [Kafka in K8s](https://www.reddit.com/r/kubernetes/comments/16auq39/kafka_in_k8s_or)

69. [Blog on Multinode KRaft-based Kafka Cluster](https://www.reddit.com/r/apachekafka/comments/1icrjiz/blog_on_multinode_kraft_based_kafka_cluster_using)

70. [Jikkou: Declarative ACLs Configuration for Apache Kafka](https://www.reddit.com/r/apachekafka/comments/15kfrt0/jikkou_declarative_acls_configuration_for_apache)

71. [Suggestions for UI for AWS Managed Kafka](https://www.reddit.com/r/apachekafka/comments/16tdoiv/suggestions_for_ui_for_aws_managed_kafka)

72. [How We Reset Kafka Offsets on Runtime](https://www.reddit.com/r/apachekafka/comments/1i2jhzf/how_we_reset_kafka_offsets_on_runtime)

73. [Most Frustrating Parts of Kafka](https://www.reddit.com/r/apachekafka/comments/13cb5yk/what_are_the_most_frustrating_parts_of_kafka)

74. [Databricks and Snowflake: Social Media Discussion](https://www.reddit.com/r/dataengineering/comments/13wqhby/databricks_and_snowflake_stop_fighting_on_social)

75. [Integration Digest for February 2025](https://www.reddit.com/r/graphql/comments/1j2evhj/integration_digest_for_february_2025)

76. [Actively Maintained Official Golang Resources](https://www.reddit.com/r/golang/comments/yh6tq1/are_there_any_actively_maintained_or_official)

77. [Kafka Authentication Issue](https://www.reddit.com/r/apachekafka/comments/1dspxsd/kafka_authentication_issue)

78. [Building Data Warehouse Using Kafka](https://www.reddit.com/r/dataengineering/comments/y5n0oj/has_anyone_built_a_data_warehouse_primarily_using)

79. [No Access to Topic in Heroku Kafka](https://www.reddit.com/r/apachekafka/comments/13eipl1/no_access_to_topic_in_heroku_kafka)

80. [Kafka ACL Tutorial](https://supergloo.com/kafka-tutorials/kafka-acl/)

81. [Kafka Encryption and Security Best Practices](https://www.linkedin.com/pulse/kafka-encryption-security-best-practices-protecting-data-conduktor-lmqge)

82. [Security for Humans and Applications in Apache Kafka](https://conduktor.io/blog/security-for-humans-and-applications-in-apache-kafka)

83. [How to Set Up Redpanda Kafka](https://ask.atlan.com/hc/en-us/articles/7519675326735-How-to-set-up-Redpanda-Kafka)

84. [Kafka Security Best Practices Guide](https://conduktor.io/blog/kafka-encryption-and-security-best-practices-for-protecting-data)

85. [Kafka Architecture and Tools Guide](https://www.redpanda.com/guides/kafka-architecture-kafka-tools)

86. [Kafka Security Learning Guide](https://learn.conduktor.io/kafka/kafka-security/)

87. [Redpanda Cloud Documentation](https://nussknacker.io/documentation/cloud/redpanda/)

88. [Comprehensive Guide on Kafka Authentication and Authorization](https://www.codefro.com/2023/10/03/tackling-security-in-kafka-a-comprehensive-guide-on-authentication-and-authorization)

89. [Apache Kafka SASL/SSL Configuration Issues](https://www.reddit.com/r/apachekafka/comments/15qx1p7/apache_kafka_sasl_ssl_configure_failure)

90. [Software Architecture Hot Posts](https://www.reddit.com/r/softwarearchitecture/hot/)

91. [GraphQL New Posts](https://www.reddit.com/r/graphql/new/)

92. [EDI Rising Posts](https://www.reddit.com/r/edi/rising/)

93. [How to Get Current ACLs Details from Kafka Cluster](https://stackoverflow.com/questions/71257035/kafka-how-to-get-the-current-acls-details-from-the-kafka-cluster)

94. [Red Hat AMQ Streams: Configuring Kafka](https://docs.redhat.com/en/documentation/red_hat_amq/7.5/html/using_amq_streams_on_rhel/configuring_kafka)

95. [Configuring ACL for Kafka Topic](https://codemia.io/knowledge-hub/path/configuring_acl_for_kafka_topic)

96. [Kafka UI Access Control Lists](https://www.redpanda.com/blog/kafka-ui-access-control-lists)

97. [Lost Trying to Understand the Current State of .NET](https://www.reddit.com/r/dotnet/comments/hzcu89/lost_trying_to_understand_the_current_state_of_net/)

98. [EC2 Most Basic Ubuntu Server Becomes Unresponsive](https://www.reddit.com/r/aws/comments/17jvf7u/ec2_most_basic_ubuntu_server_becomes_unresponsive/)

99. [Web Development Has to be One of the Most](https://www.reddit.com/r/webdev/comments/1fcehwu/web_development_has_to_be_one_of_the_most/)

100. [Issues Adding ACLs in KRaft Mode Kafka Cluster](https://forum.confluent.io/t/issues-adding-acls-in-kraft-mode-kafka-cluster-no-authorizer-configured-error/37238)

101. [Kafka ACLs Preventing Client Connection](https://stackoverflow.com/questions/73395656/kafka-acls-preventing-client-connection)

102. [Kafka Service Broken After Applying ACL](https://stackoverflow.com/questions/74208674/kafka-service-broken-after-applying-acl)

103. [Kafka ACLs Unable to Describe Group or View Offsets](https://stackoverflow.com/questions/51538502/kafka-acls-unable-to-describe-group-or-view-offsets-in-kafka-tool-after-settin)

104. [Is Anyone Exposing Kafka Publicly?](https://www.reddit.com/r/apachekafka/comments/1gu1ym4/is_anyone_exposing_kafka_publicly/)

105. [Looking for Suggestions on the Definitive Guide v2](https://www.reddit.com/r/apachekafka/comments/vwtvse/looking_for_suggestions_on_the_definitive_guide_v2/)

106. [Protect Sensitive Data and Prevent Bad Practices](https://www.reddit.com/r/apachekafka/comments/1bmhol8/protect_sensitive_data_and_prevent_bad_practices/)

107. [I Built a Kafka GUI Client for Operating Kafka](https://www.reddit.com/r/apachekafka/comments/1hjv1vf/i_built_a_kafka_gui_client_for_operating_kafka/)

108. [I am Newly Joined in a Company and I was Given a](https://www.reddit.com/r/developersIndia/comments/1gwe86o/i_am_newly_joined_in_a_company_and_i_was_given_a/)

109. [IBM Developer](https://developer.ibm.com/learningpaths/develop-kafka-apps/more-resources/auth-kafka/)


