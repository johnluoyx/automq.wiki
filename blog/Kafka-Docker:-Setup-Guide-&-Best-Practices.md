







## Overview

Deploying Apache Kafka using Docker offers a streamlined way to manage and scale Kafka clusters. This guide covers the setup process, best practices, and common configurations for running Kafka on Docker using both Bitnami and Apache Kafka Docker images.

## Prerequisites

Before setting up Kafka on Docker, ensure you have:

- **Docker Engine**  installed on your system.

- **Docker Compose**  for managing multiple containers.

- A basic understanding of Docker concepts \(containers, images, volumes).

## Setting Up Kafka on Docker

### Using Bitnami Kafka Image

In this example, we will create an Apache Kafka client instance that will connect to the server instance that is running on the same docker network as the client.

Step 1: Create a network

```

docker network create app-tier --driver bridge

```

Step 2: Launch the Apache Kafka server instance

Use the  ``` --network app-tier ```  argument to the  ``` docker run ```  command to attach the Apache Kafka container to the  ``` app-tier ```  network.

```

docker run -d --name kafka-server --hostname kafka-server \
    --network app-tier \
    -e KAFKA_CFG_NODE_ID=0 \
    -e KAFKA_CFG_PROCESS_ROLES=controller,broker \
    -e KAFKA_CFG_LISTENERS=PLAINTEXT://:9092,CONTROLLER://:9093 \
    -e KAFKA_CFG_LISTENER_SECURITY_PROTOCOL_MAP=CONTROLLER:PLAINTEXT,PLAINTEXT:PLAINTEXT \
    -e KAFKA_CFG_CONTROLLER_QUORUM_VOTERS=0@kafka-server:9093 \
    -e KAFKA_CFG_CONTROLLER_LISTENER_NAMES=CONTROLLER \
    bitnami/kafka:latest

```

Step 3: Launch your Apache Kafka client instance

Finally we create a new container instance to launch the Apache Kafka client and connect to the server created in the previous step:

```

docker run -it --rm \
    --network app-tier \
    bitnami/kafka:latest kafka-topics.sh --list  --bootstrap-server kafka-server:9092

```

### Using Apache Kafka Image

Apache Kafka provides official Docker images for Kafka and ZooKeeper. Here's how to set up a Kafka cluster using these images.

Start a Kafka broker:

```

docker run -d --name broker apache/kafka:latest

```

Open a shell in the broker container:

```

docker exec --workdir /opt/kafka/bin/ -it broker sh

```

A *topic* is a logical grouping of events in Kafka. From inside the container, create a topic called  ``` test-topic ``` :

```

./kafka-topics.sh --bootstrap-server localhost:9092 --create --topic test-topic

```

Write two string events into the  ``` test-topic ```  topic using the console producer that ships with Kafka:

```

./kafka-console-producer.sh --bootstrap-server localhost:9092 --topic test-topic

```

This command will wait for input at a  ``` > ```  prompt. Enter  ``` hello ``` , press  ``` Enter ``` , then  ``` world ``` , and press  ``` Enter ```  again. Enter  ``` Ctrl\+C ```  to exit the console producer.

Now read the events in the  ``` test-topic ```  topic from the beginning of the log:

```

./kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic test-topic --from-beginning

```

You will see the two strings that you previously produced:

```

hello
world

```

The consumer will continue to run until you exit out of it by entering  ``` Ctrl\+C ``` .

When you are finished, stop and remove the container by running the following command on your host machine:

```

docker rm -f broker

```



## Best Practices for Kafka on Docker

1. Resource Management

Ensure your host machine has sufficient resources. For production environments, consider at least **16GB RAM**  and **4 CPU cores** .

![](https://image.automq.com/wiki/blog/kafaka-docker-setup-guide-best-practices/1.png)



2. Persistence Configuration

Use Docker volumes for persistent storage to avoid data loss when containers restart:

```

volumes:
  - ./kafka-data:/var/lib/kafka/data


```

3. Network Configuration

Configure listeners correctly to enable external access:

```

KAFKA_ADVERTISED_HOST_NAME: your-host-ip
KAFKA_ADVERTISED_PORT: 9092


```

4. Security

Implement security measures such as SSL/TLS encryption and SASL authentication:

```

KAFKA_LISTENER_SECURITY_PROTOCOL_MAP: PLAINTEXT:PLAINTEXT,SSL:SSL


```

5. Monitoring and Logging

```

volumes:
  - ./prometheus.yml:/etc/prometheus/prometheus.yml


```

6. Scalability

For multi-broker setups, ensure unique hostnames and ports:

```

kafka1:
  ...
  hostname: kafka1
  ports:
    - "9092:9092"

kafka2:
  ...
  hostname: kafka2
  ports:
    - "9093:9093"


```

## Conclusion

Deploying Kafka on Docker provides a flexible and scalable way to manage messaging systems. By following best practices for resource management, persistence, network configuration, security, and monitoring, you can ensure a robust Kafka setup. For complex environments, consider using Redpanda or Confluent's Kubernetes operator for enhanced performance and automation. Always monitor your Kafka cluster's performance and adjust configurations as needed to maintain optimal throughput and latency.



If you find this content helpful, you might also be interested in our product [AutoMQ](https://automq.com/). AutoMQ is a cloud-native alternative to Kafka by decoupling durability to S3 and EBS. 10x Cost-Effective. No Cross-AZ Traffic Cost. Autoscale in seconds. Single-digit ms latency. AutoMQ now is [source code available](https://github.com/AutoMQ/automq) on github. Big Companies Worldwide are Using AutoMQ. Check the following case studies to learn more:

- [Grab: Driving Efficiency with AutoMQ in DataStreaming Platform](https://www.youtube.com/watch?v=IB8sh639Rsg)

- [Palmpay Uses AutoMQ to Replace Kafka, Optimizing Costs by 50%\+](https://www.automq.com/blog/palmpay-uses-automq-to-replace-kafka)

- [AutoMQ help Geely Auto\(Fortune Global 500) solve the pain points of Kafka elasticity in the V2X scenario](https://www.automq.com/blog/automq-help-geely-auto-solve-the-pain-points-of-kafka-elasticity-in-the-v2x-scenario)

- [How Asia’s Quora Zhihu uses AutoMQ to reduce Kafka cost and maintenance complexity](https://www.automq.com/blog/how-asias-quora-zhihu-use-automq-to-reduce-kafka-cost-and-maintenance-complexity)

- [XPENG Motors Reduces Costs by 50%\+ by Replacing Kafka with AutoMQ](https://www.automq.com/blog/xpeng-motors-reduces-costs-by-50-by-replacing-kafka-with-automq)

- [Asia's GOAT, Poizon uses AutoMQ Kafka to build observability platform for massive data\(30 GB/s)](https://www.automq.com/blog/asiax27s-goat-poizon-uses-automq-kafka-to-build-a-new-generation-observability-platform-for-massive-data)

- [AutoMQ Helps CaoCao Mobility Address Kafka Scalability During Holidays](https://www.automq.com/blog/automq-helps-caocao-mobility-address-kafka-scalability-issues-during-mid-autumn-and-national-day)

- [JD.com](https://www.automq.com/blog/jdcom-automq-cubefs-trillion-scale-kafka-messaging)[ x AutoMQ x CubeFS: A Cost-Effective Journey at Trillion-Scale Kafka Messaging](https://www.automq.com/blog/jdcom-automq-cubefs-trillion-scale-kafka-messaging)

![](https://image.automq.com/wiki/blog/kafaka-docker-setup-guide-best-practices/2.png)



### References

1. [Bitnami Kafka Docker Container Guide](https://github.com/bitnami/containers/blob/main/bitnami/kafka/README.md)

2. [Kafka Docker Setup Guide - Baeldung](https://www.baeldung.com/ops/kafka-docker-setup)

3. [Apache Kafka Docker Examples](https://github.com/apache/kafka/blob/trunk/docker/examples/README.md)

4. [Bitnami Kafka Docker Setup Guide - UnoGeeks](https://unogeeks.com/bitnami-kafka-docker/)

5. [How to Deploy Kafka on Docker - Hostinger Tutorial](https://www.hostinger.com/tutorials/how-to-deploy-kafka-on-docker)

6. [Top 10 Security Practices for Confluent Kafka with AWS ECS](https://www.limepoint.com/blog/top-10-security-practices-for-confluent-kafka-with-aws-elastic-container-service)

7. [Kafka Monitoring Guide - OpenObserve](https://openobserve.ai/articles/kafka-monitoring/)

8. [Confluent Platform Docker Quick Start Guide](https://docs.confluent.io/platform/6.2/quickstart/ce-docker-quickstart.html)

9. [Getting Started with Conduktor Platform on Docker](https://docs.conduktor.io/platform/get-started/installation/get-started/docker/)

10. [Redpanda Quick Start Guide](https://docs.redpanda.com/current/get-started/quick-start/)

11. [Confluent Platform Docker Development Guide](https://docs.confluent.io/platform/current/installation/docker/development.html)

12. [Simplifying Kafka Development with Redpanda and Testcontainers](https://www.atomicjar.com/2022/10/simplify-development-of-kafka-applications-with-redpanda-and-testcontainers/)

13. [Setting Up Kafka & Zookeeper Locally Using Docker](https://www.linkedin.com/pulse/setting-up-kafka-zookeeper-locally-using-docker-nassuf-sefdine-wlaqe)

14. [Kafka 101: Getting Started with Confluent Kafka](https://acosom.com/en/blog/kafka-101-getting-started-with-confluent-kafka/)

15. [Conduktor Kafka Stack Docker Compose Guide](https://github.com/conduktor/kafka-stack-docker-compose/blob/master/README.md)

16. [Running Bitnami Kafka in Docker](https://nodogmablog.bryanhogan.net/2025/01/running-bitnami-kafka-in-docker/)

17. [Official Docker Guide for Kafka](https://docs.docker.com/guides/kafka/)

18. [Bitnami Kafka Cluster Docker Compose Example](https://github.com/bitnami/containers/blob/main/bitnami/kafka/docker-compose-cluster.yml)

19. [Apache Kafka Official Docker Image](https://hub.docker.com/r/apache/kafka)

20. [Bitnami Kafka Container Solutions](https://bitnami.com/stack/kafka/containers)

21. [Apache Kafka Quick Start Guide](https://kafka.apache.org/quickstart)

22. [Docker Kafka](https://www.cnblogs.com/wangguishe/p/16731337.html)

23. [Conduktor Kafka Stack Docker Compose Repository](https://github.com/conduktor/kafka-stack-docker-compose)

24. [Bitnami Kafka Docker Image](https://hub.docker.com/r/bitnami/kafka)

25. [How to Start Kafka Using Docker - Conduktor Guide](https://learn.conduktor.io/kafka/how-to-start-kafka-using-docker/)

26. [Docker Compose CLI Reference](https://docs.docker.com/reference/cli/docker/compose/)

27. [Creating Kafka Topics with Docker Compose - Baeldung](https://www.baeldung.com/ops/kafka-new-topic-docker-compose)

28. [Confluent Platform Docker Security Guide](https://docs.confluent.io/platform/current/installation/docker/security.html)

29. [Confluent Platform Docker Monitoring Guide](https://docs.confluent.io/platform/current/installation/docker/operations/monitoring.html)

30. [Best Practices for Running Kafka on Docker Containers](https://www.confluent.io/kafka-summit-sf17/best-practices-for-running-kafka-on-docker-containers/)

31. [Apache Kafka Security Best Practices](https://www.openlogic.com/blog/apache-kafka-best-practices-security)

32. [Confluent Platform 7.0 Docker Monitoring Guide](https://docs.confluent.io/platform/7.0/installation/docker/operations/monitoring.html)

33. [Kafka Rack Configuration in Bitnami Docker Image](https://stackoverflow.com/questions/66989479/kafka-rack-config-in-bitnami-docker-image)

34. [Kafka Docker Security ACLs Examples](https://github.com/directcsd/kafka-docker-security-acls)

35. [Complete Guide to Kafka Monitoring](https://middleware.io/blog/kafka-monitoring/)

36. [Running Apache Kafka on Containers](https://dev.to/aws-builders/running-apache-kafka-on-containers-2ing)

37. [Docker Container Kafka Local Connection Guide](https://www.reddit.com/r/apachekafka/comments/1c01mvq/how_a_docker_container_connects_kafka_in_local/)

38. [Redpanda and Tyk Integration Guide](https://tyk.io/blog/redpanda-tyk-integration/)

39. [Confluent Kafka Docker Parameters Guide](https://stackoverflow.com/questions/60854790/confluent-kafka-docker-using-confluent-image-total-kafka-docker-parameters)

40. [When to Choose Redpanda Instead of Apache Kafka](https://www.kai-waehner.de/blog/2022/11/16/when-to-choose-redpanda-instead-of-apache-kafka/)

41. [Getting Confluent Kafka Working with Docker Desktop on Linux](https://nodogmablog.bryanhogan.net/2024/12/getting-confluent-kafka-working-in-linux-with-docker-desktop/)

42. [Apache Kafka Docker Setup Tutorial](https://www.youtube.com/watch?v=7jx__lP9O7M)

43. [AutoMQ Kafka UI Integration with Redpanda Console](https://docs.automq.com/automq/integrations/kafka-ui/redpanda-console)

44. [Docker Compose Kafka Setup with Confluent Cloud](https://limascloud.com/2022/01/02/docker-compose-kafka-setup-confluent-cloud/)

45. [Kafka Install](https://www.lixueduan.com/posts/kafka/01-install/)

46. [Confluent Developer Tutorial: Kafka on Docker](https://developer.confluent.io/confluent-tutorials/kafka-on-docker/)

47. [Kafka Docker Compose Setup Guide](https://insertafter.com/en/blog/kafka_docker_compose)

48. [How to Use Kafka with Docker Compose](https://www.confluent.io/blog/how-to-use-kafka-docker-composer/)

49. [Confluent Platform 7.3 Docker Security Guide](https://docs.confluent.io/platform/7.3/installation/docker/security.html)

50. [Monitoring Kafka in Docker with Prometheus](https://www.robustperception.io/monitoring-kafka-in-a-docker-container-using-prometheus)

51. [QuestDB Integration with Redpanda](https://questdb.com/docs/third-party-tools/redpanda/)


