







# Overview

SASL \(Simple Authentication and Security Layer) authentication provides robust security mechanisms for Apache Kafka clusters, enabling secure communication between clients and brokers. This comprehensive guide explores SASL authentication in Kafka, including its mechanisms, implementation details, configuration options, and best practices for production environments.

![](https://image.automq.com/wiki/blog/kafka-sasl-authentication-usage-best-practices/1.png)



## Understanding SASL Authentication in Kafka

SASL is a framework that provides authentication and data security in network protocols. In Kafka, SASL is used to authenticate clients \(producers and consumers) and brokers using various mechanisms. Each mechanism offers different security features and complexity levels, allowing organizations to choose the one that best fits their requirements.

## Key Concepts

KafkaPrincipal represents the identity of a user or service interacting with the Kafka cluster. When clients attempt to connect, they present their KafkaPrincipal, which Kafka verifies before allowing access to resources\[16\]. This principal is then used for subsequent authorization checks through Access Control Lists \(ACLs).

## SASL vs. Other Authentication Methods

Kafka supports multiple authentication methods:

![](https://image.automq.com/wiki/blog/kafka-sasl-authentication-usage-best-practices/2.png)



## SASL Mechanisms Supported by Kafka

Kafka supports several SASL mechanisms, each with distinct characteristics:

![](https://image.automq.com/wiki/blog/kafka-sasl-authentication-usage-best-practices/3.png)



## SASL Authentication Mechanisms in Detail

![](https://image.automq.com/wiki/blog/kafka-sasl-authentication-usage-best-practices/4.png)



### SASL/PLAIN

SASL/PLAIN is a simple username/password authentication mechanism. While straightforward to implement, it transmits credentials in plaintext, making it vulnerable if not used with TLS encryption\[7\].

PLAIN should not be confused with PLAINTEXT, which refers to the absence of transport encryption. Configuration parameters such as  ``` sasl.enabled.mechanisms ```  may be set to use the SASL mechanism PLAIN, whereas parameters like  ``` security.inter.broker.protocol ```  may be configured to use SASL_PLAINTEXT \(SASL authentication without encryption) or SASL_SSL \(SASL authentication with TLS encryption)\[7\].

### SASL/SCRAM

SCRAM \(Salted Challenge Response Authentication Mechanism) addresses security concerns with traditional mechanisms like PLAIN by:

1. Protecting against password sniffing on networks

2. Preventing dictionary attacks on password files

3. Storing authentication information in salted form to protect against database compromises\[18\]

Confluent Platform supports both SCRAM-SHA-256 and SCRAM-SHA-512 variants, storing credentials in KRaft or ZooKeeper\[18\].

### SASL/GSSAPI \(Kerberos)

GSSAPI with Kerberos provides ticket-based authentication, eliminating the need to transmit passwords. It requires a functioning Kerberos infrastructure and is more complex to set up but offers strong security guarantees\[6\].

### SASL/OAUTHBEARER

OAUTHBEARER leverages OAuth tokens for authentication, allowing integration with external identity providers. Users must provide custom code to acquire and verify credentials\[19\].

## How SASL Authentication Works in Kafka

The SASL authentication process follows these general steps:

1. Client initiates connection to Kafka broker

2. Broker responds with supported SASL mechanisms

3. Client selects a mechanism and begins authentication handshake

4. Credentials are exchanged according to the mechanism's protocol

5. Broker verifies credentials and either allows or denies the connection

6. If successful, the client's KafkaPrincipal is used for subsequent authorization

## Configuring SASL Authentication

### JAAS Configuration

Kafka uses the Java Authentication and Authorization Service \(JAAS) for SASL configuration. There are two approaches to configuring JAAS:

1. Using the  ``` sasl.jaas.config ```  property \(recommended)

2. Passing a JAAS configuration file via the  ``` java.security.auth.login.config ```  system property\[17\]

For brokers, JAAS configuration should be prefixed with the listener name and SASL mechanism:

```

listener.name.<listenerName>.<saslMechanism>.sasl.jaas.config

```

### Broker Configuration

The following example shows a broker configuration for SASL/PLAIN:

```

# Enable SASL mechanisms
sasl.enabled.mechanisms=PLAIN

# Configure security protocol
listeners=SASL_SSL://hostname:9093
advertised.listeners=SASL_SSL://hostname:9093
security.inter.broker.protocol=SASL_SSL

# Set mechanism for inter-broker communication
sasl.mechanism.inter.broker.protocol=PLAIN

# JAAS configuration for the listener
listener.name.sasl_ssl.plain.sasl.jaas.config=org.apache.kafka.common.security.plain.PlainLoginModule required \
    username="admin" \
    password="admin-secret" \
    user_admin="admin-secret" \
    user_alice="alice-secret";


```

### Client Configuration

For clients, you can embed JAAS configuration directly in the properties:

```

bootstrap.servers=hostname:9093
security.protocol=SASL_SSL
sasl.mechanism=PLAIN
sasl.jaas.config=org.apache.kafka.common.security.plain.PlainLoginModule required \
    username="alice" \
    password="alice-secret";


```

### Enabling Multiple SASL Mechanisms

Kafka brokers can support multiple SASL mechanisms simultaneously, while each client must choose one. Configure each mechanism with its own JAAS configuration\[17\]:

```

sasl.enabled.mechanisms=SCRAM-SHA-512,GSSAPI

listener.name.sasl_ssl.gssapi.sasl.jaas.config=com.sun.security.auth.module.Krb5LoginModule required \
    useKeyTab=true \
    storeKey=true \
    keyTab="/var/lib/secret/kafka.key" \
    principal="kafka/kafka.host@REALM";

listener.name.sasl_ssl.scram-sha-512.sasl.jaas.config=org.apache.kafka.common.security.scram.ScramLoginModule required \
    username="admin" \
    password="admin-secret";


```

## SASL with KRaft Mode

KRaft mode allows running Kafka without ZooKeeper. While SASL authentication can be used with KRaft, there are some considerations:

1. KRaft-backed clusters cannot use SCRAM for controller-to-controller authentication, though Confluent Server brokers can use SCRAM to authenticate to controllers and other brokers\[18\]

2. SASL credentials should be created before brokers are running

3. For KRaft with SASL/PLAIN, you need the configuration property  ``` sasl.mechanism.controller.protocol=PLAIN ``` \[1\]

## Best Practices for SASL Authentication

### Security Recommendations

1. Always use TLS with SASL to encrypt credentials in transit

2. For production environments, prefer SASL/SCRAM or SASL/GSSAPI over SASL/PLAIN\[19\]

3. Implement proper credential management and rotation procedures

4. Separate quorum members from brokers in KRaft mode for better fault tolerance\[4\]

5. Configure ACLs to restrict access to sensitive topics and operations\[2\]

### Mechanism Selection

Choose your SASL mechanism based on your existing infrastructure and security requirements:

![](https://image.automq.com/wiki/blog/kafka-sasl-authentication-usage-best-practices/5.png)



### Avoiding Common Issues

1. Always use TLS with SASL/PLAIN to prevent credential exposure

2. Ensure the correct JAAS configuration for each listener and mechanism

3. When using KRaft mode, ensure you've set  ``` super.users ```  correctly to allow broker-to-controller communication\[2\]

4. Verify that client configurations match broker configurations for the selected mechanism

## Common Issues and Troubleshooting

### SaslAuthenticationException

This error indicates authentication failure, typically due to incorrect credentials or misconfiguration\[12\]. Check:

- Username and password correctness

- SASL mechanism configuration

- JAAS configuration

### SSL handshake failed

This occurs when TLS is misconfigured. Ensure:

- Correct TLS certificates are in place

- Client and broker truststores/keystores are properly configured

- The client is connecting to the correct port\[14\]

### Could not find KafkaServer entry in JAAS configuration

In KRaft mode, this indicates JAAS configuration issues. Ensure:

- Proper JAAS configuration for controllers

- Setting  ``` sasl.mechanism.controller.protocol=PLAIN ```  for SASL/PLAIN\[1\]

### Unexpected Kafka request of type metadata during sasl handshake

This error suggests the client is not configured for SASL authentication while the server expects it\[5\]. Verify client configuration matches server expectations.

## Conclusion

SASL authentication provides flexible security options for Kafka deployments, from simple username/password authentication to more sophisticated mechanisms like SCRAM and Kerberos. By following the configuration guidelines and best practices outlined in this guide, you can secure your Kafka cluster while meeting your organization's specific security requirements.

Remember that authentication is just one aspect of a comprehensive security strategy for Kafka. Consider combining SASL authentication with TLS encryption, authorization through ACLs, and proper network security measures to create a robust security posture for your Kafka deployment.



If you find this content helpful, you might also be interested in our product [AutoMQ](https://automq.com/). AutoMQ is a cloud-native alternative to Kafka by decoupling durability to S3 and EBS. 10x Cost-Effective. No Cross-AZ Traffic Cost. Autoscale in seconds. Single-digit ms latency. AutoMQ now is [source code available](https://github.com/AutoMQ/automq) on github. Big Companies Worldwide are Using AutoMQ. Check the following case studies to learn more:

- [Grab: Driving Efficiency with AutoMQ in DataStreaming Platform](https://www.youtube.com/watch?v=IB8sh639Rsg)

- [Palmpay Uses AutoMQ to Replace Kafka, Optimizing Costs by 50%\+](https://www.automq.com/blog/palmpay-uses-automq-to-replace-kafka)

- [AutoMQ help Geely Auto\(Fortune Global 500) solve the pain points of Kafka elasticity in the V2X scenario](https://www.automq.com/blog/automq-help-geely-auto-solve-the-pain-points-of-kafka-elasticity-in-the-v2x-scenario)

- [How Asia’s Quora Zhihu uses AutoMQ to reduce Kafka cost and maintenance complexity](https://www.automq.com/blog/how-asias-quora-zhihu-use-automq-to-reduce-kafka-cost-and-maintenance-complexity)

- [XPENG Motors Reduces Costs by 50%\+ by Replacing Kafka with AutoMQ](https://www.automq.com/blog/xpeng-motors-reduces-costs-by-50-by-replacing-kafka-with-automq)

- [Asia's GOAT, Poizon uses AutoMQ Kafka to build observability platform for massive data\(30 GB/s)](https://www.automq.com/blog/asiax27s-goat-poizon-uses-automq-kafka-to-build-a-new-generation-observability-platform-for-massive-data)

- [AutoMQ Helps CaoCao Mobility Address Kafka Scalability During Holidays](https://www.automq.com/blog/automq-helps-caocao-mobility-address-kafka-scalability-issues-during-mid-autumn-and-national-day)

- [JD.com](https://www.automq.com/blog/jdcom-automq-cubefs-trillion-scale-kafka-messaging)[ x AutoMQ x CubeFS: A Cost-Effective Journey at Trillion-Scale Kafka Messaging](https://www.automq.com/blog/jdcom-automq-cubefs-trillion-scale-kafka-messaging)

![](https://image.automq.com/wiki/blog/kafka-sasl-authentication-usage-best-practices/6.png)



### References:

1. [Kafka KRaft SASL Plaintext](https://www.reddit.com/r/apachekafka/comments/z4nak8/kafka_kraft_sasl_plaintext/)

2. [How can I start Kafka with user anonymous?](https://www.reddit.com/r/apachekafka/comments/zep5i1/how_can_i_start_kafka_with_user_anonymous/)

3. [Kafka topics not showing up with the command but they exist](https://www.reddit.com/r/apachekafka/comments/t995bu/kafka_topics_not_showing_up_with_the_command_but/)

4. [Kafka cluster without Zookeeper](https://www.reddit.com/r/apachekafka/comments/1aqit55/kafka_cluster_without_zookeeper/)

5. [I have did the setup Kafka SASL/Kerberos on a cluster](https://www.reddit.com/r/apachekafka/comments/1cm7v9c/i_have_did_the_setup_kafka_saslkerberos_on_a/)

6. [Configuring SASL authentications in Apache Kafka](https://www.ibm.com/docs/en/zcdp/5.1.0?topic=encryption-configuring-sasl-authentications-apache-kafka)

7. [SASL/PLAIN Authentication](https://docs.confluent.io/platform/current/security/authentication/sasl/plain/overview.html)

8. [Kafka KRaft Authentication](https://www.reddit.com/r/apachekafka/comments/16xwqph/kafka_kraft_authentication/)

9. [Configure Authentication for Kafka](https://docs.confluent.io/operator/current/co-authenticate-kafka.html)

10. [Gain visibility into your Amazon MSK cluster by deploying the Conduktor Platform](https://aws.amazon.com/blogs/big-data/gain-visibility-into-your-amazon-msk-cluster-by-deploying-the-conduktor-platform/)

11. [Authentication in Redpanda](https://docs.redpanda.com/current/manage/security/authentication/)

12. [Kafka Topic SaslAuthenticationException](https://drdroid.io/stack-diagnosis/kafka-topic-saslauthenticationexception)

13. [Kafka Connection Configuration](https://docs.mia-platform.eu/docs/fast_data/bucket_storage_support/configuration/kafka_connection_configuration)

14. [Getting SSL handshake failed when creating Kafka producer and consumer](https://stackoverflow.com/questions/76016127/getting-ssl-handshake-failed-when-creating-kafka-producer-and-consumer)

15. [Apache Kafka SASL Authentication Sequence](https://www.getorchestra.io/guides/apache-kafka-sasl-authentication-sequence)

16. [Kafka Authentication Guide](https://www.redpanda.com/guides/kafka-cloud-kafka-authentication)

17. [Authentication Using SASL](https://docs.confluent.io/platform/7.5/kafka/authentication_sasl/index.html)

18. [SASL/SCRAM Authentication](https://docs.confluent.io/platform/current/security/authentication/sasl/scram/overview.html)

19. [Secure Kafka Deployment Best Practices](https://www.confluent.io/blog/secure-kafka-deployment-best-practices/)

20. [Issue with Azure Function \(Java) and Kafka Trigger](https://www.reddit.com/r/AZURE/comments/1i1b5lz/issue_with_azure_function_java_and_kafka_trigger/)

21. [Kafkatopical: The Kafka UI for Engineers and Admins](https://www.reddit.com/r/apachekafka/comments/1e72tvv/kafkatopical_the_kafka_ui_for_engineers_and_admins/)

22. [Yozefu: A TUI for exploring data of a Kafka cluster](https://www.reddit.com/r/apachekafka/comments/1hcgl6d/yozefu_a_tui_for_exploring_data_of_a_kafka_cluster/)

23. [What are the most frustrating parts of Kafka?](https://www.reddit.com/r/apachekafka/comments/13cb5yk/what_are_the_most_frustrating_parts_of_kafka/)

24. [MSK Topic Level Security](https://www.reddit.com/r/aws/comments/p6o3fu/msk_topic_level_security/)

25. [Apache Kafka SASL SSL Configure Failure](https://www.reddit.com/r/apachekafka/comments/15qx1p7/apache_kafka_sasl_ssl_configure_failure/)

26. [What tools do you use for visualizing Kafka?](https://www.reddit.com/r/apachekafka/comments/1dcet0g/what_tools_do_you_use_for_visualizing_kafka/)

27. [Read/Write Kafka with SQL and Proton](https://www.reddit.com/r/apachekafka/comments/16ppk8u/readwrite_kafka_with_sql_and_proton_a_single/)

28. [Integrating Kafdrop with Kafka](https://www.reddit.com/r/apachekafka/comments/16675kz/integrating_kafdrop_with_kafka/)

29. [Unable to connect to broker using TLS librdkafka](https://www.reddit.com/r/apachekafka/comments/1bct7fi/unable_to_connect_to_broker_using_tls_librdkafka/)

30. [Confluent local Kafka start doesn't work](https://www.reddit.com/r/apachekafka/comments/1aphde9/confluent_local_kafka_start_doesnt_work/)

31. [Beat Connection Error: Error while reading from](https://www.reddit.com/r/django/comments/pa4xo8/beat_connection_error_error_while_reading_from/)

32. [Kafka-acls CLI Error with Confluent Cloud Instance](https://www.reddit.com/r/apachekafka/comments/1hyh849/kafkaacls_cli_error_with_confluent_cloud_instance/)

33. [Help Please\! Not able to connect to Kafka on AWS](https://www.reddit.com/r/apachekafka/comments/lr5eva/help_please_not_able_to_connect_to_kafka_on_aws/)

34. [Authentication Using SASL](https://docs.confluent.io/platform/7.3/kafka/authentication_sasl/index.html)

35. [Azure Kafka OAuth Bearer](https://github.com/conduktor/azure-kafka-oauthbearer)

36. [Authentication in Kubernetes](https://docs.redpanda.com/current/manage/kubernetes/security/authentication/k-authentication/)

37. [Issue with SASL mechanism in Kafka](https://stackoverflow.com/questions/71936120/issue-with-sasl-mechanism-in-kafka)

38. [Kafka Authentication](https://www.scaler.com/topics/kafka-tutorial/kafka-authentication/)

39. [SASL Authentication Overview](https://docs.confluent.io/platform/current/security/authentication/sasl/overview.html)

40. [Connecting to a Secure Kafka](https://docs.conduktor.io/desktop/kafka-cluster-connection/setting-up-a-connection-to-kafka/connecting-to-a-secure-kafka/)

41. [Redpanda Issue \#8095](https://github.com/redpanda-data/redpanda/issues/8095)

42. [SASL/PLAIN for client connection configuration problems](https://forum.confluent.io/t/sasl-plain-for-client-connection-configuration-problems/3553)

43. [Essential Kafka Security Best Practices for 2024](https://www.meshiq.com/essential-kafka-security-best-practices-for-2024/)

44. [Kafka Security Tutorial](https://www.youtube.com/watch?v=_PmEs8xEz8g)

45. [Kafka Security Implementation](https://www.youtube.com/watch?v=MB6nYX_YRYQ)

46. [Cloud Authentication in Redpanda](https://docs.redpanda.com/redpanda-cloud/security/cloud-authentication/)

47. [Spring Native Issue \#1416](https://github.com/spring-projects-experimental/spring-native/issues/1416)

48. [Reddit User Golden-Trash_Number](https://www.reddit.com/user/Golden-Trash_Number/)

49. [AWS MSK: Understanding Kafka Clusters Behavior](https://www.reddit.com/r/apachekafka/comments/loiy0m/aws_msk_understanding_kafka_clusters_behavior/)

50. [Connecting to AWS MSK from Rails Application](https://www.reddit.com/r/ruby/comments/1chh0u3/connecting_to_aws_msk_from_rails_application/)

51. [Is anyone exposing Kafka publicly?](https://www.reddit.com/r/apachekafka/comments/1gu1ym4/is_anyone_exposing_kafka_publicly/)

52. [Authentication and Authorization in Microservices](https://www.reddit.com/r/microservices/comments/1iuj01f/authentication_and_authorization_in_microservices/)

53. [ServiceNow vs QRadar and Apache Kafka](https://www.reddit.com/r/QRadar/comments/1hydmxk/servicenow_vs_qradar_and_apache_kafka/)

54. [Go Zookeeper Client](https://www.reddit.com/r/golang/comments/18s38ub/go_zookeeper_client/)

55. [How do you identify producers writing to Kafka?](https://www.reddit.com/r/apachekafka/comments/1gvn845/how_do_you_identify_producers_writing_to_kafka/)

56. [Kafka client metrics through JMX configuration](https://www.reddit.com/r/apachekafka/comments/zr5cwj/kafka_client_metrics_through_jmx_configuration/)

57. [Kafka SASL Plaintext Authentication Setup](https://www.reddit.com/r/apachekafka/comments/14u0f7s/kafka_sasl_plaintext_authentication_setup/)

58. [Apache Kafka Authentication using SASL](https://www.getorchestra.io/guides/apache-kafka-authentication-using-sasl)

59. [Plain SASL set up is not working](https://forum.confluent.io/t/plain-sasl-set-up-is-not-working/6126)

60. [Securing Kafka](https://www.danielsobrado.com/blog/securing-kafka/)

61. [SASL Authentication in Kafka](https://help.salesforce.com/s/articleView?id=001117204&language=en_US&type=1)

62. [Kafka SASL SCRAM Failed Authentication](https://stackoverflow.com/questions/61594103/kafka-sasl-scram-failed-authentication)

63. [Authentication Basics](https://developer.confluent.io/courses/security/authentication-basics/)

64. [Kafka Deployment Guide](https://docs.confluent.io/platform/current/kafka/deployment.html)

65. [librdkafka Issue \#2959](https://github.com/edenhill/librdkafka/issues/2959)

66. [Best Practices for Securing Kafka Real-Time Data](https://www.linkedin.com/pulse/best-practices-securing-kafka-real-time-data-brindha-jeyaraman-pgzwc)

67. [Introduction to Kafka Topics](https://forum.huawei.com/enterprise/en/introduction-to-kafka-topics/thread/667284203651350528-667213860102352896)

68. [Kafka Security](https://learn.conduktor.io/kafka/kafka-security/)

69. [Best Practices for Gateway Cases](https://support.conduktor.io/hc/en-gb/articles/22458553229969-Best-Practices-for-Gateway-Cases)

70. [Kafka Authentication](https://docs.conduktor.io/gateway/configuration/kafka-authentication/)

71. [What is the best way to download and install?](https://www.reddit.com/r/apachekafka/comments/1fxfaff/what_is_the_best_way_to_download_and_install/)

72. [Kafka Authentication Issue](https://www.reddit.com/r/apachekafka/comments/1dspxsd/kafka_authentication_issue/)

73. [Kowl: Open Source WebUI for Kafka](https://www.reddit.com/r/devops/comments/ju4v2j/kowl_open_source_webui_for_kafka/)

74. [Apache Kafka Documentation](https://kafka.apache.org/documentation/)

75. [Apache Kafka 2.4 Documentation](https://kafka.apache.org/24/documentation.html)

76. [Apache Kafka Troubleshooting Guide](https://learn.microsoft.com/en-us/azure/event-hubs/apache-kafka-troubleshooting-guide)

77. [Unable to connect to Kafka with SASL SSL SCRAM](https://discuss.airbyte.io/t/unable-to-connect-to-kafka-with-sasl-ssl-scram/1577)

78. [MSK SASL SCRAM Issues](https://repost.aws/knowledge-center/msk-sasl-scram-issues)

79. [Getting Started Apache Kafka .NET](https://www.reddit.com/r/dotnet/comments/i4sfu7/getting_started_apache_kafka_net/)

80. [How can I configure Kafka SSL with NestJS?](https://www.reddit.com/r/node/comments/rjvaju/how_can_i_configure_kafka_ssl_with_nestjs/)

81. [Best Practices for Kafka Security](https://www.velotio.com/engineering-blog/best-practices-for-kafka-security)

82. [Apache Kafka Security Best Practices](https://developer.confluent.io/learn-more/podcasts/apache-kafka-security-best-practices/)

83. [Unexpected Kafka request of type METADATA during SASL handshake](https://codemia.io/knowledge-hub/path/unexpected_kafka_request_of_type_metadata_during_sasl_handshake)

84. [New release of FastKafka improves testability](https://www.reddit.com/r/Python/comments/12isl07/new_release_of_fastkafka_improves_testability/)

85. [Apache Kafka Concepts: SASL Authentication Sequence Explained](https://community.getorchestra.io/apache-foundation/apache-kafka-concepts-sasl-authentication-sequence-explained/)

86. [Kafka Authentication and Authorization](https://developer.ibm.com/tutorials/kafka-authn-authz/)

87. [Exploring Apache Kafka Internals and Codebase](https://www.reddit.com/r/apachekafka/comments/1h9uts0/exploring_apache_kafka_internals_and_codebase/)

88. [Recommended fairly new courses for Kafka](https://www.reddit.com/r/apachekafka/comments/1cvv1jg/recommended_fairly_new_courses_for_kafka_with/)

89. [Apache Kafka 3.9 Documentation](https://kafka.apache.org/39/documentation.html)

90. [Configuring Connection to Apache Kafka with SASL](https://docs.webmethods.io/on-premises/webmethods-adapter-for-apache-kafka/en/9.6.0/webhelp/kafka-webhelp/ta-config_conn_apac_kafka_prod_sasl.html)

91. [KafkaJS Configuration Documentation](https://kafka.js.org/docs/configuration)

92. [Red Hat Streams for Apache Kafka: Configuration Properties](https://docs.redhat.com/en/documentation/red_hat_streams_for_apache_kafka/2.2/html-single/kafka_configuration_properties/index)

93. [Using AMQ Streams on RHEL: Configuring Kafka](https://docs.redhat.com/en/documentation/red_hat_amq/7.2/html/using_amq_streams_on_red_hat_enterprise_linux_rhel/configuring_kafka)

94. [Kafka Exporter: SASL Authentication Issue](https://github.com/danielqsj/kafka_exporter/issues/36)

95. [Apache Kafka 0.10.0.0 Release Notes](https://archive.apache.org/dist/kafka/0.10.0.0/RELEASE_NOTES.html)

96. [librdkafka: SASL PLAIN Authentication Issue](https://github.com/edenhill/librdkafka/issues/3022)

97. [StreamSets: HTTP to Kafka Origin](https://docs.streamsets.com/portal/controlhub/3.10.x/onpremhelp/datacollector/UserGuide/Origins/HTTPtoKafka.html)

98. [How to Set Up SASL Authentication with Kafka](https://docs.decodable.co/howto/how-to-set-up-sasl-authentication-with-kafka.html)

99. [Kafka Producer - SASL Authentication](https://ballerina.io/learn/by-example/kafka-producer-sasl/)

100. [SpiceAI Community](https://www.reddit.com/r/spiceai/)

101. [MSK Tutorial Troubleshooting](https://www.reddit.com/r/aws/comments/10l5pe9/msk_tutorial_does_not_seem_to_work_specific/)

102. [Creating Users and ACLs in MSK](https://www.reddit.com/r/aws/comments/11mcbin/creating_users_and_acls_in_msk/)

103. [Oracle: Configurations for SASL Authentication](https://docs.oracle.com/cd/F26413_61/books/SystAdm/c-Configurations-for-SASL-Authentication.html)

104. [Kafka SASL Configuration for Clients Only](https://stackoverflow.com/questions/54435968/kafka-sasl-configuration-is-it-possible-to-enable-it-for-only-clients)

105. [Multiplatform Kafka Desktop Client Release](https://www.reddit.com/r/apachekafka/comments/of1yls/weve_released_our_multiplatform_kafka_desktop/)

106. [Kafka CLI Usage Best Practices](https://www.automq.com/blog/kafka-command-line-interface-usage-best-practices)

107. [Kafka Clients Usage Best Practices](https://www.automq.com/blog/kafka-clients-usage-best-practices)

108. [Setting Up a Connection to Kafka in Conduktor](https://docs.conduktor.io/desktop/kafka-cluster-connection/setting-up-a-connection-to-kafka/)

109. [Kafka Security Manager](https://github.com/conduktor/kafka-security-manager)

110. [MirrorMaker2 Consumer Groups Replication Issue](https://www.reddit.com/r/apachekafka/comments/17l5nsn/mirrormaker2_not_replicating_any_consumer_groups/)

111. [AutoMQ SASL Security Authentication Guide](https://www.automq.com/blog/automq-sasl-security-authentication-configuration-guide)

112. [Kafka Broker SASL Connection Issues with Zookeeper](https://community.cloudera.com/t5/Support-Questions/Kafka-broker-SASL-connection-failing-with-Zookeeper/td-p/302460)

113. [AWS Lambda Kafka Troubleshooting Guide](https://docs.aws.amazon.com/lambda/latest/dg/with-kafka-troubleshoot.html)

114. [How to Backup Kafka Clusters](https://www.reddit.com/r/apachekafka/comments/yxyky2/how_do_you_backup_your_clusters/)

115. [Identifying Kafka Clients with Fetch Leaks](https://www.reddit.com/r/apachekafka/comments/muxjh6/how_to_identify_kafka_clients_that_leak_fetch/)

116. [Best Practices for Kafka Data Security](https://www.codefro.com/2023/10/03/best-practices-for-ensuring-data-security-in-kafka-deployments/)

117. [Apache Kafka Security Best Practices](https://www.openlogic.com/blog/apache-kafka-best-practices-security)

118. [Unexpected Metadata Request During SASL Handshake](https://stackoverflow.com/questions/78564432/unexpected-kafka-request-of-type-metadata-during-sasl-handshake-when-connecting)

119. [Kafka Authentication: SSL and SASL/SSL](https://developer.confluent.io/courses/security/authentication-ssl-and-sasl-ssl/)

120. [Apache Kafka Protocol Guide](https://kafka.apache.org/protocol.html)

121. [Aiven Kafka SASL Authentication Guide](https://aiven.io/docs/products/kafka/howto/kafka-sasl-auth)

122. [How to Enable SASL Mechanism Locally](https://stackoverflow.com/questions/71478607/how-to-enable-sasl-mechanism-in-kafka-locally)

123. [Troubleshooting Topic Message Visibility](https://www.reddit.com/r/apachekafka/comments/zp9i2s/cant_see_messages_written_to_topic_by_cmd/)

124. [Red Hat Kafka Connect Configuration Properties](https://docs.redhat.com/en/documentation/red_hat_streams_for_apache_kafka/2.5/html/kafka_configuration_properties/kafka-connect-configuration-properties-str)

125. [Double Cloud: Connecting to Kafka Cluster](https://double.cloud/docs/en/managed-kafka/step-by-step/cluster-connect)

126. [Understanding Kafka SASL Authentication](https://www.lydtechconsulting.com/blog-kafka-sasl-authentication.html)

127. [Troubleshooting Slow SASL Handshake](https://stackoverflow.com/questions/51249835/kafka-sasl-handshake-takes-too-long)


