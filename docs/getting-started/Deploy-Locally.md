







Deploying AutoMQ in a single-node environment allows you to experience message sending, receiving, and partition reassignment features. It is important to note that this setup is only suitable for testing and learning purposes and is not recommended for production environments.

## Prerequisites

- Linux/Mac/Windows Subsystem for Linux

- Docker

- Docker Compose version > 2.22.0

- At least 8GB of free memory


If downloading container images is slow, refer to [Docker Hub Mirror Configuration▸](https://www.automq.com/docs/automq/reference/docker-hub-mirror-configuration)



## Installing and Starting the AutoMQ Cluster

Use the following command to create a test cluster with 3 AutoMQ nodes. This cluster uses Docker Compose to start AutoMQ and AWS LocalStack, automatically creating a bucket and assigning local files to replace EBS.

```

curl https://download.automq.com/community_edition/standalone_deployment/install_run.sh | bash

```

Upon successful startup, the address of the AutoMQ bootstrap server will be printed in the standard output, as shown below:

```

AutoMQ has been successfully installed. You can now access AutoMQ from the bootstrap server address.
localhost:9094,localhost:9095

```

## Run the Demo

After starting the AutoMQ cluster, you can run the following demo program to verify its functionality.

1. [Example: Produce & Consume Message▸](https://www.automq.com/docs/automq/getting-started/example-produce-consume-message)

2. [Example: Simple Benchmark▸](https://www.automq.com/docs/automq/getting-started/example-simple-benchmark)

3. [Example: Partition Reassignment in Seconds▸](https://www.automq.com/docs/automq/getting-started/example-partition-reassignment-in-seconds)

4. [Example: Self-Balancing When Cluster Nodes Change▸](https://www.automq.com/docs/automq/getting-started/example-self-balancing-when-cluster-nodes-change)

5. [Example: Continuous Data Self-Balancing▸](https://www.automq.com/docs/automq/getting-started/example-continuous-data-self-balancing)

## Stop and Uninstall the AutoMQ Cluster

After completing the feature tests, please run the following command to stop and uninstall the AutoMQ cluster.

```

curl https://download.automq.com/community_edition/standalone_deployment/stop_uninstall.sh | bash

```

## Related Content

- To download software artifacts, refer to [Software Artifact▸](https://www.automq.com/docs/automq/releases/software-artifact).

- For deploying an AutoMQ cluster in a production environment, please refer to:

    - [Cluster Deployment on Linux▸](https://www.automq.com/docs/automq/getting-started/cluster-deployment-on-linux)

    - [Cluster Deployment on Kubernetes▸](https://www.automq.com/docs/automq/getting-started/cluster-deployment-on-kubernetes)

- [Try AutoMQ Cloud on the Cloud Marketplace▸](https://www.automq.com/docs/automq/reference/try-automq-cloud-on-the-cloud-marketplace)




