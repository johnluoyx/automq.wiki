







# Overview

Kafka has become the central nervous system for many organizations, handling mission-critical data and serving as a single source of truth. With such importance comes the responsibility to properly secure the platform. This blog explores the essential concepts of Kafka security, configuration approaches, and best practices to help you implement a robust security framework.

## Understanding Kafka Security Fundamentals

Kafka security encompasses multiple interconnected layers that work together to ensure data protection. The key components include authentication, authorization, encryption, and auditing. Prior to version 0.9, Kafka lacked built-in security features, but modern versions offer comprehensive security capabilities that address the needs of enterprise deployments.

## Security Components Overview

Security in Kafka consists of three fundamental pillars, each addressing different aspects of data protection:

**Authentication** : Verifies the identity of clients \(producers and consumers) and brokers to ensure only legitimate entities can connect to the cluster. Kafka uses the concept of KafkaPrincipal to represent the identity of users or services interacting with the cluster. Even when authentication is not enabled, Kafka associates the principal "ANONYMOUS" with requests.

**Authorization** : Determines what actions authenticated entities can perform on Kafka resources \(topics, consumer groups, etc.). This prevents unauthorized access to sensitive data and operations.

**Encryption** : Protects data confidentiality during transmission between clients and brokers \(data-in-transit) and when stored on disk \(data-at-rest).

According to Aklivity, these components are crucial because "Kafka often serves as a central hub for data within organizations, encompassing data from various departments and applications. By default, Kafka operates in a permissive manner, allowing unrestricted access between brokers and external services"\[11\].

![](https://image.automq.com/wiki/blog/kafka-security-all-you-need-to-know-and-best-practices/1.png)



## Authentication

Authentication is the first line of defense in Kafka security. It ensures that only known and verified clients can connect to your Kafka cluster.

### Supported Authentication Methods

Kafka supports several authentication protocols, each with its own strengths and use cases:

**SSL/TLS Client Authentication** : Uses certificates to verify client identity. Clients present their certificates to brokers, which validate them against a trusted certificate authority.

**SASL \(Simple Authentication and Security Layer)** : A framework supporting various authentication mechanisms:

- SASL/PLAIN: Simple username/password authentication \(requires SSL/TLS for secure transmission)

- SASL/SCRAM: More secure password-based mechanism with salted challenge-response

- SASL/GSSAPI: Integrates with Kerberos authentication

- SASL/OAUTHBEARER: Uses OAuth tokens for authentication

As noted in a Reddit discussion, the best practice is to "look at what the business requirements are and configure Kafka to adhere to them. It supports sasl/scram/gssapi/mtls/etc/etc so pick the one that your organization uses/supports. Each has its pros and cons"\[1\].

### Configuring Listeners and Protocols

Listeners are network endpoints that Kafka brokers use to accept connections. Each listener can be configured with different security protocols.

```

# Example configuration for multiple listeners with different security protocols
listeners=PLAINTEXT://:9092,SSL://:9093,SASL_SSL://:9094
listener.security.protocol.map=PLAINTEXT:PLAINTEXT,SSL:SSL,SASL_SSL:SASL_SSL


```

According to a Reddit explanation, "PLAINTEXT is the name of the socket 'listener' which is using port 9092. It could be any port above 1024. PLAINTEXT is used in all caps for readability and so the listener name easily lines up with the security protocol map, since they will use the same term for crystal clear readability"\[2\].

The available security protocols are:

- PLAINTEXT: No security \(not recommended for production)

- SSL: Encryption using SSL/TLS

- SASL_PLAINTEXT: Authentication without encryption

- SASL_SSL: Authentication with encryption \(recommended for production)

## Authorization

Once clients are authenticated, authorization controls what they can do within the Kafka ecosystem.

### Access Control Lists \(ACLs)

ACLs define permissions at a granular level, allowing administrators to control read/write access to topics, consumer groups, and other Kafka resources.

For example, to allow a client to read from input topics and write to output topics, you would use commands like:

```

# Allow reading from input topics
bin/kafka-acls --add --allow-principal User:team1 --operation READ --topic input-topic1

# Allow writing to output topics
bin/kafka-acls --add --allow-principal User:team1 --operation WRITE --topic output-topic1

```

# Allow writing to output topics

bin/kafka-acls --add --allow-principal User:team1 --operation WRITE --topic output-topic1\`

### Role-Based Access Control \(RBAC)

For more complex environments, especially those using Confluent Platform, Role-Based Access Control provides a more manageable way to handle permissions through predefined roles.

The following table shows common RBAC roles and their purposes:

![](https://image.automq.com/wiki/blog/kafka-security-all-you-need-to-know-and-best-practices/2.png)



### Super Users

Super users have unlimited access to all resources, regardless of ACLs. This is crucial for administrative operations:

```

# Setting super users in server.properties
super.users=User:admin,User:operator

```

As indicated in a Reddit thread discussing secure Kafka setup, "since you deny access if no ACLs are defined, the admin user will have to be whitelisted, you can use wildcards to make life easy"\[5\].

## Encryption

Encryption protects data from unauthorized viewing, both during transmission and at rest.

![](https://image.automq.com/wiki/blog/kafka-security-all-you-need-to-know-and-best-practices/3.png)



### Data-in-Transit Encryption

SSL/TLS encryption secures communication between clients and brokers. According to Dattell, "using a communications security layer, like TLS or SSL, will chip away at throughput and performance because encrypting and decrypting data packets requires processing power. However, the performance cost is typically negligible for an optimized Kafka implementation"\[8\].

A basic SSL client configuration looks like this:

```

security.protocol=SSL
ssl.truststore.location=/path/to/kafka.client.truststore.jks
ssl.truststore.password=secret

```

For mutual TLS \(mTLS), where clients also authenticate to the server:

```

security.protocol=SSL
ssl.truststore.location=/path/to/kafka.client.truststore.jks
ssl.truststore.password=secret
ssl.keystore.location=/path/to/kafka.client.keystore.jks
ssl.keystore.password=secret
ssl.key.password=secret

```

### Data-at-Rest Encryption

Kafka itself doesn't provide built-in encryption for data at rest. Instead, you should use disk-level or file system encryption options:

- Transparent Data Encryption \(TDE)

- Filesystem-level encryption

- Cloud provider encryption services like AWS KMS or Azure Key Vault

## Security Best Practices

Implementing these best practices will help maintain a secure Kafka environment.

### Authentication Best Practices

1. **Use strong authentication methods** : Prefer SASL_SSL with SCRAM-SHA-256 or mTLS over simpler methods.

2. **Avoid PLAINTEXT listeners in production** : Always encrypt authentication credentials.

3. **Rotate credentials regularly** : Change passwords and certificates before they expire or if compromised.

4. **Use secure credential storage** : Use secure vaults like HashiCorp Vault, AWS Secrets Manager, or Azure Key Vault to securely store and access secrets\[17\].

### Authorization Best Practices

1. **Follow the principle of least privilege** : Grant only the permissions necessary for each client.

2. **Use prefixed ACLs for applications** : For example, use  ``` -resource-pattern-type prefixed --topic app-name- ```  to cover all topics with a common prefix.

3. **Document and review ACLs regularly** : Maintain an inventory of who has access to what.

4. **Set allow.everyone.if.no.acl.found=false** : Deny by default and explicitly grant permissions.

### Encryption Best Practices

1. **Enable TLS 1.2 or higher** : Older protocols have known vulnerabilities.

2. **Use strong cipher suites** : Configure secure ciphers and disable weak ones.

3. **Implement proper certificate management** : Monitor expiration dates and have a renewal process.

4. **Secure private keys** : Restrict access to key material and use proper permissions.

### Monitoring and Auditing

1. **Enable audit logging** : Track authentication attempts, configuration changes, and resource access.

2. **Monitor broker metrics** : Watch for unusual patterns in connection attempts.

3. **Implement alerting** : As Dattell suggests, "with either machine learning based alerting or threshold based alerting, you can have the system notify you or your team in real-time if abnormal behavior is detected"\[8\].

4. **Retain logs appropriately** : According to Confluent, you should "retain audit log data for longer than seven days" to meet "requirements for administrative, legal, audit, compliance, or other operational purposes"\[14\].

## Common Security Configurations

The following example shows a comprehensive broker security configuration with SASL and SSL:

```

# Broker security configuration
listeners=SASL_SSL://public:9093,SSL://internal:9094
advertised.listeners=SASL_SSL://public.example.com:9093,SSL://internal.example.com:9094
listener.security.protocol.map=SASL_SSL:SASL_SSL,SSL:SSL

# Authentication
sasl.enabled.mechanisms=SCRAM-SHA-256
sasl.mechanism.inter.broker.protocol=SCRAM-SHA-256

# Authorization
authorizer.class.name=org.apache.kafka.metadata.authorizer.StandardAuthorizer
allow.everyone.if.no.acl.found=false
super.users=User:admin

# SSL configuration
ssl.keystore.location=/var/private/ssl/kafka.server.keystore.jks
ssl.keystore.password=keystore-secret
ssl.key.password=key-secret
ssl.truststore.location=/var/private/ssl/kafka.server.truststore.jks
ssl.truststore.password=truststore-secret
ssl.client.auth=required


```

For Java clients connecting to a secure Kafka cluster:

```

Properties props = new Properties();
props.put(CommonClientConfigs.BOOTSTRAP_SERVERS_CONFIG, "public.example.com:9093");
props.put(CommonClientConfigs.SECURITY_PROTOCOL_CONFIG, "SASL_SSL");
props.put(SaslConfigs.SASL_MECHANISM, "SCRAM-SHA-256");
props.put(SaslConfigs.SASL_JAAS_CONFIG, "org.apache.kafka.common.security.scram.ScramLoginModule required username=\"user\" password=\"password\";");
props.put(SslConfigs.SSL_TRUSTSTORE_LOCATION_CONFIG, "/path/to/truststore.jks");
props.put(SslConfigs.SSL_TRUSTSTORE_PASSWORD_CONFIG, "truststore-password");


```

## Kafka Security in Multi-Tenant Environments

Multi-tenancy introduces additional security considerations as multiple users or applications share the same Kafka infrastructure.

### Tenant Isolation

1. **Topic Naming Conventions** : Establish clear naming patterns that include tenant identifiers.

2. **Resource Quotas** : Prevent resource hogging by setting quotas on throughput and connections.

3. **Separate Consumer Groups** : Ensure each tenant uses distinct consumer group IDs.

As noted in Axual's Kafka Compliance Checklist, it's important to "know your topics" and "know your owners" in a multi-tenant environment: "Identifying a topic by name alone can be hard, especially if you haven't standardized topic naming. Including descriptive data on your topics, topic metadata, is extremely helpful"\[19\].

## Security Compliance and Governance

Meeting regulatory requirements often requires specific security controls.

### Compliance Considerations

1. **Data Protection Regulations** : GDPR, CCPA, and other privacy laws may require encryption and access controls.

2. **Industry-Specific Requirements** : Financial \(PCI DSS), healthcare \(HIPAA), and government sectors have unique requirements.

3. **Audit Capabilities** : Maintain comprehensive logs for compliance auditing.

### Security Governance

1. **Security Policies** : Establish clear policies for Kafka security configurations.

2. **Regular Reviews** : Periodically assess security settings against evolving threats.

3. **Change Management** : Document security-related changes and approvals.

## Conclusion

Kafka security is multifaceted, requiring attention to authentication, authorization, and encryption. By following the concepts and best practices outlined in this guide, you can establish a robust security framework that protects your data while maintaining the performance and reliability that make Kafka valuable.

Remember that security is not a one-time setup but an ongoing process. Regularly review and update your security measures as new threats emerge and as your Kafka deployment evolves. The extra effort invested in properly securing your Kafka environment will pay dividends in protected data, regulatory compliance, and organizational peace of mind.



If you find this content helpful, you might also be interested in our product [AutoMQ](https://automq.com/). AutoMQ is a cloud-native alternative to Kafka by decoupling durability to S3 and EBS. 10x Cost-Effective. No Cross-AZ Traffic Cost. Autoscale in seconds. Single-digit ms latency. AutoMQ now is [source code available](https://github.com/AutoMQ/automq) on github. Big Companies Worldwide are Using AutoMQ. Check the following case studies to learn more:

- [Grab: Driving Efficiency with AutoMQ in DataStreaming Platform](https://www.youtube.com/watch?v=IB8sh639Rsg)

- [Palmpay Uses AutoMQ to Replace Kafka, Optimizing Costs by 50%\+](https://www.automq.com/blog/palmpay-uses-automq-to-replace-kafka)

- [AutoMQ help Geely Auto\(Fortune Global 500) solve the pain points of Kafka elasticity in the V2X scenario](https://www.automq.com/blog/automq-help-geely-auto-solve-the-pain-points-of-kafka-elasticity-in-the-v2x-scenario)

- [How Asia’s Quora Zhihu uses AutoMQ to reduce Kafka cost and maintenance complexity](https://www.automq.com/blog/how-asias-quora-zhihu-use-automq-to-reduce-kafka-cost-and-maintenance-complexity)

- [XPENG Motors Reduces Costs by 50%\+ by Replacing Kafka with AutoMQ](https://www.automq.com/blog/xpeng-motors-reduces-costs-by-50-by-replacing-kafka-with-automq)

- [Asia's GOAT, Poizon uses AutoMQ Kafka to build observability platform for massive data\(30 GB/s)](https://www.automq.com/blog/asiax27s-goat-poizon-uses-automq-kafka-to-build-a-new-generation-observability-platform-for-massive-data)

- [AutoMQ Helps CaoCao Mobility Address Kafka Scalability During Holidays](https://www.automq.com/blog/automq-helps-caocao-mobility-address-kafka-scalability-issues-during-mid-autumn-and-national-day)

- [JD.com](https://www.automq.com/blog/jdcom-automq-cubefs-trillion-scale-kafka-messaging)[ x AutoMQ x CubeFS: A Cost-Effective Journey at Trillion-Scale Kafka Messaging](https://www.automq.com/blog/jdcom-automq-cubefs-trillion-scale-kafka-messaging)

![](https://image.automq.com/wiki/blog/kafka-security-all-you-need-to-know-and-best-practices/4.png)



### References:

1. [Kafka KRaft Authentication](https://www.reddit.com/r/apachekafka/comments/16xwqph/kafka_kraft_authentication/)

2. [Kafka Broker Config Properties](https://www.reddit.com/r/apachekafka/comments/114xofr/kafka_broker_config_properties/)

3. [Suggestions for UI for AWS Managed Kafka](https://www.reddit.com/r/apachekafka/comments/16tdoiv/suggestions_for_ui_for_aws_managed_kafka/)

4. [Which One to Use: Kafka, Rabbit or NATS](https://www.reddit.com/r/golang/comments/17aiudy/which_one_to_use_kafka_rabbit_or_nats_at_the/)

5. [How Can I Start Kafka with User Anonymous](https://www.reddit.com/r/apachekafka/comments/zep5i1/how_can_i_start_kafka_with_user_anonymous/)

6. [KRaft with SCRAM-SHA512 Docker](https://www.reddit.com/r/apachekafka/comments/177agsp/kraft_with_scramsha512_docker/)

7. [Apache Kafka Security: Authorization, Authentication, Encryption](https://www.confluent.io/blog/apache-kafka-security-authorization-authentication-encryption/)

8. [Kafka Optimization: Kafka Security Checklist](https://dattell.com/data-architecture-blog/kafka-optimization-kafka-security-checklist/)

9. [Kafka Security Tutorial](https://www.scaler.com/topics/kafka-tutorial/kafka-security/)

10. [Pentesting Apache Kafka 101](https://www.syncubes.com/pentesting-apache-kafka-101)

11. [Apache Kafka Security Models Rundown](https://www.aklivity.io/post/apache-kafka-security-models-rundown)

12. [Kafka Streams Security Guide](https://docs.confluent.io/platform/current/streams/developer-guide/security.html)

13. [AutoMQ SASL Security Authentication Configuration Guide](https://www.automq.com/blog/automq-sasl-security-authentication-configuration-guide)

14. [Audit Logging Best Practices](https://docs.confluent.io/cloud/current/monitoring/audit-logging/best-practices.html)

15. [Confluent Platform Security Overview](https://docs.confluent.io/platform/current/security/overview.html)

16. [Connecting to a Secure Kafka](https://docs.conduktor.io/desktop/kafka-cluster-connection/setting-up-a-connection-to-kafka/connecting-to-a-secure-kafka/)

17. [Kafka Cloud Authentication Guide](https://www.redpanda.com/guides/kafka-cloud-kafka-authentication)

18. [Apache Kafka Security Best Practices](https://www.openlogic.com/blog/apache-kafka-best-practices-security)

19. [Governing Your Data: The Kafka Compliance Checklist](https://axual.com/blog/governing-your-data-the-kafka-compliance-checklist)

20. [What Kind of Monitoring Tools Are People Using](https://www.reddit.com/r/apachekafka/comments/se8wi2/what_kind_of_monitoring_tools_are_people_using/)

21. [MSK Topic Level Security](https://www.reddit.com/r/aws/comments/p6o3fu/msk_topic_level_security/)

22. [Kafka-ACLs CLI Error with Confluent Cloud Instance](https://www.reddit.com/r/apachekafka/comments/1hyh849/kafkaacls_cli_error_with_confluent_cloud_instance/)

23. [Collaborative Kafka Development Platform](https://www.reddit.com/r/apachekafka/comments/1c1d7f4/collaborative_kafka_development_platform/)

24. [Configuring Kafka Connect for All Topics](https://www.reddit.com/r/apachekafka/comments/yqiede/configuring_kafka_connect_for_all_of_the_topics/)

25. [Kafka Producer Message Signing](https://www.reddit.com/r/apachekafka/comments/pbv6yw/kafka_producer_message_signing/)

26. [rdkafka Security Protocol SASL Error](https://www.reddit.com/r/rust/comments/vw2iqz/rdkafka_security_protocol_sasl_error/)

27. [Kafka Learning](https://www.reddit.com/r/kubernetes/comments/17wzpo1/kafka_learning/)

28. [How to Handle Unresponsive Message Brokers: Kafka](https://www.reddit.com/r/programming/comments/1azxxdi/how_to_handle_unresponsive_message_brokers_kafka/)

29. [Key to Confluent](https://www.reddit.com/r/apachekafka/comments/1244o4a/key_to_confluent/)

30. [What Tools Do You Use for Visualizing Kafka](https://www.reddit.com/r/apachekafka/comments/1dcet0g/what_tools_do_you_use_for_visualizing_kafka/)

31. [Aiven and Redpanda](https://www.reddit.com/r/apachekafka/comments/18zhreo/aiven_and_redpanda/)

32. [Authorization and Microservices](https://www.reddit.com/r/devops/comments/mw9bte/authorization_and_micro_services/)

33. [Kafka KRaft SASL Plaintext](https://www.reddit.com/r/apachekafka/comments/z4nak8/kafka_kraft_sasl_plaintext/)

34. [Securing Kafka](https://www.danielsobrado.com/blog/securing-kafka/)

35. [Essential Kafka Security Best Practices for 2024](https://www.meshiq.com/essential-kafka-security-best-practices-for-2024/)

36. [Apache Kafka Security](https://www.youtube.com/watch?v=YLJpFAGMMCg)

37. [Kafka Security Manager](https://github.com/conduktor/kafka-security-manager)

38. [Redpanda Security Documentation](https://docs.redpanda.com/current/manage/security/)

39. [Kafka Authentication Tutorial](https://www.scaler.com/topics/kafka-tutorial/kafka-authentication/)

40. [Apache Kafka SASL Authentication Guide](https://www.ibm.com/docs/sl/SS42VS_DSM/com.ibm.dsm.doc/t_dsm_guide_Apache_Kafka_SASL_auth.html)

41. [Introduction to Kafka Security](https://developer.confluent.io/courses/security/intro/)

42. [Best Practices for Securing Kafka Real-Time Data](https://www.linkedin.com/pulse/best-practices-securing-kafka-real-time-data-brindha-jeyaraman-pgzwc)

43. [Apache Kafka Security Tutorial](https://www.youtube.com/watch?v=fRXDv3J84RQ)

44. [Kafka Security Setup Guide](https://www.youtube.com/watch?v=gEyyr_EKc5o)

45. [Connecting to Kafka with Redpanda](https://docs.aklivity.io/zilla/latest/how-tos/connecting-to-kafka/redpanda)

46. [Securing Access to AMQ Streams on OpenShift](https://docs.redhat.com/en/documentation/red_hat_amq/2021.q2/html/using_amq_streams_on_openshift/assembly-securing-access-str)

47. [Configuring Kafka SASL SSL](https://help.hcl-software.com/unica/Journey/en/12.1.7/Journey/AdminGuide/Config_kafka_SASL_SSL.html)

48. [Kafka Security: Authorization, Authentication and Encryption](https://www.confluent.io/en-gb/blog/apache-kafka-security-authorization-authentication-encryption/)

49. [Learn Kafka Security](https://learn.conduktor.io/kafka/kafka-security/)


