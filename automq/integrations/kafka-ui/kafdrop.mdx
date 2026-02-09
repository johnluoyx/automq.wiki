---
title: "Kafdrop"
description: "Enable real-time Kafka cluster monitoring with Kafdrop and AutoMQ's seamless integration, scalability, and cost efficiency. Learn to set up and manage your clusters efficiently."
---
<Tip>

The relevant code can be found in the [AutoMQ Labs](https://github.com/AutoMQ/automq-labs), including an AutoMQ and Kafdrop [integration example](https://github.com/AutoMQ/automq-labs/tree/main/opensource-examples/ui/kafdrop) for a straightforward setup experience.

</Tip>


## **Preface**

[Kafdrop](https://github.com/obsidiandynamics/kafdrop) \[1\] is a streamlined, intuitive, and powerful Web UI tool designed for Kafka. It enables developers and administrators to effortlessly view and manage key metadata of Kafka clusters, including topics, partitions, consumer groups, and their offsets. By providing a user-friendly interface, Kafdrop greatly simplifies the monitoring and management processes of Kafka clusters, allowing users to efficiently access cluster status information without relying on complex command-line tools.



Thanks to AutoMQ's full compatibility with Kafka, it can seamlessly integrate with Kafdrop. By leveraging Kafdrop, AutoMQ users also benefit from an intuitive user interface to monitor Kafka cluster status in real-time, covering crucial metadata such as topics, partitions, consumer groups, and their offsets. This monitoring capability not only boosts the efficiency of problem diagnostics but also aids in optimizing cluster performance and resource utilization.

This tutorial will guide you on how to start the Kafdrop service and pair it with an AutoMQ cluster to achieve cluster status monitoring and management.



<img alt="Kafdrop Interface" src="/automq/integrations/kafka-ui/kafdrop/1.png" />


## Prerequisites

- An available Kafdrop environment.

- An available AutoMQ cluster.

## Install and Start the AutoMQ Cluster

Refer to the official AutoMQ documentation for deploying an AutoMQ cluster: [Deploy Multi-Nodes Cluster on Linux▸](/automq/deployment/deploy-multi-nodes-cluster-on-linux) \[2\]

## Starting the Kafdrop Service

In the steps mentioned above, an AutoMQ cluster has already been set up, and you've obtained the addresses and ports on which the broker nodes are listening. The next step is to start the Kafdrop service.

> Note: Ensure that the location where the Kafdrop service is hosted can access the AutoMQ cluster; otherwise, you may encounter connection timeouts or other issues.


Kafdrop can be deployed via JAR package, Docker deployment, or using the protobuf method. Refer to the [official documentation](https://github.com/obsidiandynamics/kafdrop/blob/master/README.md#getting-started) \[3\].

In this example, we use the JAR package method to start the Kafdrop service. The steps are as follows:

- Clone the Kafdrop repository source code: [Kafdrop GitHub](https://github.com/obsidiandynamics/kafdrop) \[4\]

```bash
git clone https://github.com/obsidiandynamics/kafdrop.git
```

- Use Maven to compile and package Kafdrop locally to generate the JAR file. Execute the following in the root directory:

```bash
mvn clean compile package
```

- To start the service, you need to specify the addresses and ports of the AutoMQ cluster brokers:

```bash
java --add-opens=java.base/sun.nio.ch=ALL-UNNAMED \
    -jar target/kafdrop-<version>.jar \
    --kafka.brokerConnect=<host:port,host:port>,...
```

1. Replace ```kafdrop-<version>.jar``` with the specific version, such as ```kafdrop-4.0.2-SNAPSHOT.jar```.

2. Use ```--kafka.brokerConnect=<host:port,host:port>``` to specify the host and port for the specific cluster broker nodes.

Console startup effect is shown below:



<img src="/automq/integrations/kafka-ui/kafdrop/2.png" />


If not specified, `kafka.brokerConnect` defaults to `localhost:9092`.



**Note:** Starting from Kafdrop 3.10.0, a ZooKeeper connection is no longer required. All necessary cluster information is retrieved through the Kafka management API.

Open a browser and navigate to [http://localhost:9000](http://localhost:9000/). The port can be overridden by adding the following configuration:

```

--server.port=<port> --management.server.port=<port>

```

## Final Output

1. Complete Interface



<img src="/automq/integrations/kafka-ui/kafdrop/3.png" />


Displays the number of partitions, number of topics, and other cluster status information.

2. Create New Topic Feature



<img src="/automq/integrations/kafka-ui/kafdrop/4.png" />


3. Details on Broker Node



<img src="/automq/integrations/kafka-ui/kafdrop/5.png" />


4. Details on Topic



<img src="/automq/integrations/kafka-ui/kafdrop/6.png" />


5. Information on Messages Within Topic



<img src="/automq/integrations/kafka-ui/kafdrop/7.png" />




## Summary

This tutorial examines the key features and functionalities of Kafdrop and explains how to integrate it with AutoMQ clusters to easily monitor and manage those clusters. Utilizing Kafdrop not only aids teams in better understanding and controlling their data flows but also enhances development and operational efficiency, ensuring effective and stable data processing. We hope this tutorial offers valuable insights and assistance when using Kafdrop with AutoMQ clusters.

## References

\[1\] Kafdrop: https://github.com/obsidiandynamics/kafdrop

\[2\] Deploy in Cluster Mode on Linux Hosts | AutoMQ: https://docs.automq.com/automq/getting-started/cluster-deployment-on-linux

\[3\] Kafdrop Deployment Methods: https://github.com/obsidiandynamics/kafdrop/blob/master/README.md#getting-started

\[4\] Kafdrop project repository: https://github.com/obsidiandynamics/kafdrop






