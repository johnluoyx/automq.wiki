







# Overview

Deploying Apache Kafka on Kubernetes can be streamlined significantly through Helm charts, which package all the necessary Kubernetes resources into reusable templates. This comprehensive guide explores the landscape of Kafka Helm charts, including options from major providers, installation procedures, configuration options, and best practices for production deployments.

## Understanding Kafka Helm Charts and Deployment Options

Helm serves as a package manager for Kubernetes, similar to apt for Linux or Brew for macOS. Helm charts contain pre-configured Kubernetes resources \(Deployments, Services, StatefulSets, etc.) needed to deploy applications like Kafka on Kubernetes\[13\]. For those deploying Kafka on Kubernetes, two primary approaches exist: Helm charts and Kubernetes operators.

### Helm Charts vs. Operators

Helm charts provide a simpler, more flexible approach for deploying Kafka. You control Kafka through Helm commands and must handle day-to-day operations yourself. This offers considerable freedom in configuration but requires more manual management\[12\].

Operators, on the other hand, implement the Kubernetes operator pattern and provide more sophisticated automation. They not only handle installation but also manage day-2 operations like scaling, updates, and failures. As explained by Datadog, "Operators provide a more sophisticated and automated approach to managing applications by applying operational knowledge throughout their lifetime"\[15\].

The choice between them depends on your specific needs:

- Helm charts are best for simple deployments where you need flexibility and are comfortable managing Kafka

- Operators are ideal for complex environments requiring automated management and custom lifecycle operations\[15\]

## Major Kafka Helm Chart Providers

### Confluent Platform Helm Charts

Confluent, the company founded by Kafka's creators, offers Helm charts for deploying Confluent Platform components on Kubernetes. These charts enable developers to quickly provision Apache Kafka, ZooKeeper, Schema Registry, REST Proxy, and Kafka Connect\[2\].

Note that the original cp-helm-charts repository is now deprecated in favor of Confluent for Kubernetes \(CFK), their Kubernetes operator solution. The original charts were designed for development, test, and proof of concept environments\[4\].

![](https://image.automq.com/wiki/blog/kafka-helm-chart-download-usage-best-practices/1.png)



### Bitnami Kafka Helm Chart

Bitnami offers a well-maintained Kafka Helm chart that follows best practices for security, efficiency, and performance. It provides comprehensive configuration options for credentials management, persistence settings, and cluster deployment\[3\].



## Downloading and Installing Kafka Helm Charts

### Adding Repositories and Basic Installation

For most Kafka Helm charts, the installation process follows a similar pattern:

1. Add the chart repository to your Helm configuration

2. Update repositories

3. Install the chart with desired configurations

### Confluent Platform Example:

```

helm repo add confluentinc <https://confluentinc.github.io/cp-helm-charts/> helm repo update helm install my-confluent confluentinc/cp-helm-charts --version 0.6.0

```

Note that this installs the deprecated chart version. For new deployments, Confluent recommends using their Kubernetes operator.

### Bitnami Example:

To install Kafka using the Bitnami Helm chart, follow these steps:

1. **Add the Bitnami Helm Repository** :

```

helm repo add bitnami <https://charts.bitnami.com/bitnami>

```

2. **Update Helm Repositories** :

```

helm repo update

```

3. **Install the Kafka Chart** :

```

helm install my-kafka bitnami/kafka

```

You can customize the installation by specifying additional parameters. For example, to enable external access via a NodePort service:

```

helm install kafka bitnami/kafka \
 --set externalAccess.enabled=true \
 --set externalAccess.controller.service.type=NodePort \
 --set externalAccess.controller.service.ports.external=9094

```

This command installs Kafka with external access enabled and exposes the Kafka service on port 9094.

## Common Configurations and Customizations

### Persistence Configuration

Persistence configuration is crucial for Kafka deployments. Most Helm charts allow configuring:

1. Storage class

2. Volume size

3. Retention policies

In Bitnami's chart, for example, you'll encounter issues if you don't properly manage storage persistence. The chart typically creates PersistentVolumeClaims \(PVCs) that remain even after uninstalling the chart\[3\]\[11\].

### External Access Configuration

Providing external access to Kafka requires specific configuration. In the Redpanda Helm chart, you can set  ``` external.type ```  to either "NodePort" or "LoadBalancer" depending on your infrastructure needs\[9\].

### ZooKeeper Configuration

Many Kafka charts deploy ZooKeeper by default, but allow disabling it if you want to use an existing ZooKeeper ensemble:

```

helm install kafka rhcharts/kafka --set zookeeper.enabled=false --set zookeeper.url="your-zookeeper:2181"

```

### Broker Configuration

You can customize broker settings through the values file. Common configurations include:

- Replica count

- Resource limits \(CPU, memory)

- Log retention policies

- Authentication settings

## Best Practices for Kafka Helm Chart Deployment

### Using Separated Storage and Compute in Kafka for Better Operations and Scaling

Kubernetes is primarily designed for cloud-native stateless applications. The main challenge of running Kafka on Kubernetes lies in its architecture that couples compute and storage, with strong dependency on local disks. This makes Kafka difficult to manage and scale on Kubernetes. With the continuous evolution of the Kafka ecosystem, you can now choose next-generation storage-compute separated Kafka solutions like [AutoMQ](https://www.automq.com/). AutoMQ is built entirely on S3, with complete separation of compute and storage. The stateless Broker significantly reduces the management complexity of Kafka on Kubernetes.



![](https://image.automq.com/wiki/blog/kafka-helm-chart-download-usage-best-practices/2.png)



### Topic Configuration

For optimal Kafka performance, consider these topic best practices\[13\]:

1. **Partition Replication** : Maintain 2\+ replicas for each partition to ensure fault tolerance

2. **Partition Count** : Keep total partitions for a topic below 10 and cluster-wide below 10,000

3. **Message Size Control** : Messages should not exceed 1GB to avoid increased seek time

4. **Mission-Critical Topics** : Isolate high-throughput topics to the most performant brokers

5. **Cleanup Policy** : Establish clear policies for deleting unused topics

### Resource Allocation

Properly allocate resources to ensure Kafka performs optimally:

1. **CPU and Memory** : Allocate sufficient resources based on expected throughput

2. **Storage** : Provision adequate persistent storage for logs and data

3. **Network** : Ensure network policies allow required communication

### Monitoring and Metrics

Most Kafka charts support exposing metrics for monitoring. For example, the Conduktor Helm chart includes options for Prometheus metrics integration\[17\]:

 ``` textmetrics:   enabled: true   serviceMonitor:     enabled: true     interval: 30s ``` 

This configuration creates a ServiceMonitor resource for Prometheus to scrape metrics from Conduktor\[17\].

### Upgrade Considerations

When upgrading Kafka versions through Helm, follow a staged approach as demonstrated in Axual's documentation\[10\]:

1. Update configuration values first

2. Perform the Helm upgrade

3. Verify services are running correctly before proceeding

4. For major version upgrades, consider updating inter-broker protocol version in a separate step

## Troubleshooting Common Issues

### Persistence and Storage Issues

Storage issues are among the most common problems with Kafka on Kubernetes. If you're experiencing issues with the Bitnami Kafka chart:

1. Check storage provisioning and ensure PVCs are correctly bound

2. Monitor disk usage to avoid running out of space

3. Consider implementing proper log retention policies

4. For log persistence, use the  ``` logPersistence.size ```  parameter to adjust the volume size\[11\]

### Configuration Errors During Upgrades

When upgrading Helm chart releases with stateful applications like Kafka, credential errors can occur if you relied on Helm to generate random passwords. Best practices include:

1. Explicitly setting credentials in your values file

2. Using existing Secrets \(created before installation)

3. Never relying on random generation for production environments\[3\]

### Scaling and Performance Problems

If experiencing performance issues:

1. Check broker resource utilization

2. Monitor network throughput

3. Analyze topic partitioning strategy

4. Consider using a Kafka operator for complex scaling scenarios

### Debugging Tools

For troubleshooting Kafka issues, consider deploying auxiliary tools:

### Kafkacat for Event Viewing

The OpenCORD guide suggests deploying a kafkacat container for diagnostic purposes:

```

helm install -n kafkacat cord/kafkacat

```

Once deployed, you can exec into the pod to run commands like:

```

kafkacat -b kafka -L  # List topics kafkacat -b kafka -C -t your-topic  # Listen for events

```

This helps in debugging Kafka event flow issues\[8\].

## Conclusion

Helm charts provide a powerful way to deploy and manage Kafka on Kubernetes, offering flexibility and consistency across environments. While several options exist—from Confluent's platform to Bitnami's chart to newer alternatives like Redpanda—the choice depends on your specific requirements and comfort with Kubernetes operations.

For simpler deployments where customization is important, Helm charts offer an excellent solution. For complex, production-grade deployments requiring sophisticated automation, consider Kubernetes operators like Confluent for Kubernetes or Strimzi.

Regardless of your choice, following best practices for topic configuration, resource allocation, and monitoring will help ensure a stable, performant Kafka deployment on Kubernetes. Always consider your specific use case, expected throughput, and operational capabilities when choosing between deployment options.



If you find this content helpful, you might also be interested in our product [AutoMQ](https://automq.com/). AutoMQ is a cloud-native alternative to Kafka by decoupling durability to S3 and EBS. 10x Cost-Effective. No Cross-AZ Traffic Cost. Autoscale in seconds. Single-digit ms latency. AutoMQ now is [source code available](https://github.com/AutoMQ/automq) on github. Big Companies Worldwide are Using AutoMQ. Check the following case studies to learn more:

- [Grab: Driving Efficiency with AutoMQ in DataStreaming Platform](https://www.youtube.com/watch?v=IB8sh639Rsg)

- [Palmpay Uses AutoMQ to Replace Kafka, Optimizing Costs by 50%\+](https://www.automq.com/blog/palmpay-uses-automq-to-replace-kafka)

- [AutoMQ help Geely Auto\(Fortune Global 500) solve the pain points of Kafka elasticity in the V2X scenario](https://www.automq.com/blog/automq-help-geely-auto-solve-the-pain-points-of-kafka-elasticity-in-the-v2x-scenario)

- [How Asia’s Quora Zhihu uses AutoMQ to reduce Kafka cost and maintenance complexity](https://www.automq.com/blog/how-asias-quora-zhihu-use-automq-to-reduce-kafka-cost-and-maintenance-complexity)

- [XPENG Motors Reduces Costs by 50%\+ by Replacing Kafka with AutoMQ](https://www.automq.com/blog/xpeng-motors-reduces-costs-by-50-by-replacing-kafka-with-automq)

- [Asia's GOAT, Poizon uses AutoMQ Kafka to build observability platform for massive data\(30 GB/s)](https://www.automq.com/blog/asiax27s-goat-poizon-uses-automq-kafka-to-build-a-new-generation-observability-platform-for-massive-data)

- [AutoMQ Helps CaoCao Mobility Address Kafka Scalability During Holidays](https://www.automq.com/blog/automq-helps-caocao-mobility-address-kafka-scalability-issues-during-mid-autumn-and-national-day)

- [JD.com](https://www.automq.com/blog/jdcom-automq-cubefs-trillion-scale-kafka-messaging)[ x AutoMQ x CubeFS: A Cost-Effective Journey at Trillion-Scale Kafka Messaging](https://www.automq.com/blog/jdcom-automq-cubefs-trillion-scale-kafka-messaging)

![](https://image.automq.com/wiki/blog/kafka-helm-chart-download-usage-best-practices/3.png)



### References:

1. [Kafka Helm Chart by Ricardo Aires](https://ricardo-aires.github.io/helm-charts/charts/kafka/)

2. [Getting Started with Apache Kafka on Kubernetes](https://www.confluent.io/blog/getting-started-apache-kafka-kubernetes/)

3. [Bitnami Helm Chart Troubleshooting Guide](https://docs.bitnami.com/general/how-to/troubleshoot-helm-chart-issues/)

4. [Confluent Platform Helm Charts](https://github.com/confluentinc/cp-helm-charts)

5. [Redpanda Kubernetes Deployment Guide](https://docs.redpanda.com/current/deploy/deployment-option/self-hosted/kubernetes/k-deploy-connectors/)

6. [Conductor OSS for DPG Payment Hub](https://orkes.io/blog/using-conductor-oss-for-orchestrating-digital-public-goods-dpg-compliant-payment-hub/)

7. [Confluent Platform Kafka Chart Documentation](https://github.com/confluentinc/cp-helm-charts/blob/master/charts/cp-kafka/README.md)

8. [CORD Kafka Chart Guide](https://guide.opencord.org/cord-7.0/charts/kafka.html)

9. [Redpanda Helm Chart Reference](https://docs.redpanda.com/current/reference/k-redpanda-helm-spec/)

10. [Axual Helm Chart Upgrade Guide](https://docs.axual.io/operations/2022.1/upgrade/helm/perform-upgrade.html)

11. [Managing Bitnami Kafka Storage Persistence](https://serverfault.com/questions/1065135/how-to-manage-storage-persistence-overflow-in-bitnami-kafka-helm-chart)

12. [Kafka Operator vs Helm Chart Comparison](https://stackoverflow.com/questions/75695295/difference-between-kafka-operator-vs-kafka-helm-chart)

13. [Expert's Guide to Kafka on Kubernetes](https://portworx.com/wp-content/uploads/2020/04/experts-guide-kafka-kubernetes.pdf)

14. [Conduktor Public Helm Charts](https://github.com/conduktor/conduktor-public-charts)

15. [Datadog Operator and Helm Guide](https://www.datadoghq.com/blog/datadog-operator-helm/)

16. [Conduktor Kubernetes Installation Guide](https://docs.conduktor.io/platform/get-started/installation/get-started/kubernetes/)

17. [Conduktor Console Values Configuration](https://github.com/conduktor/conduktor-public-charts/blob/main/charts/console/values.yaml)

18. [Top 3 Challenges with Helm Charts](https://devtron.ai/blog/top-3-challenges-with-helm-charts/)

19. [Confluent Platform External Kafka Configuration](https://community.zenduty.com/t/configuring-external-kafka-cluster-with-confluent-platform-operator-helm-chart-limitations/1071)

20. [Redpanda Helm Charts Repository](https://github.com/redpanda-data/helm-charts)

21. [Using Helm with Strimzi](https://strimzi.io/blog/2018/11/01/using-helm/)

22. [Bitnami Kafka Chart Documentation](https://github.com/bitnami/charts/blob/main/bitnami/kafka/README.md)

23. [OpenShift Confluent External Connection Guide](https://stackoverflow.com/questions/74686433/external-connection-issue-on-openshift-4-with-confluent-helm-chart)

24. [Confluent for Kubernetes Deployment Guide](https://docs.confluent.io/operator/current/co-deploy-cfk.html)

25. [Configuring Redpanda Helm Chart](https://docs.redpanda.com/current/manage/kubernetes/k-configure-helm-chart/)

26. [Deploying Kafka UI with Helm Charts](https://blog.kodezi.com/how-to-deploy-kafka-ui-using-helm-charts-a-step-by-step-guide/)

27. [Kafka on Kubernetes Best Practices](https://www.meshiq.com/kafka-on-kubernetes-integration-strategies-and-best-practices/)

28. [Conduktor Helm Repository](https://helm.conduktor.io/)

29. [Bitnami Kafka Helm Package](https://artifacthub.io/packages/helm/bitnami/kafka)

30. [AWS Marketplace Kafka Solutions](https://aws.amazon.com/marketplace/seller-profile?id=cebc564a-ef52-4b68-8df9-9aad9d14ce34)

31. [Troubleshooting Confluent Platform Download Issues](https://stackoverflow.com/questions/73335624/confluent-platform-for-kubernetes-error-failed-to-download-confluentinc-conf)

32. [Exposing Redpanda Kafka Externally](https://learn.umh.app/course/exposing-redpanda-kafka-externally-in-umh/)

33. [Deploying Kafka on Kubernetes Guide](https://ultahost.com/knowledge-base/deploy-kafka-kubernetes/)

34. [Confluent Operator Troubleshooting Guide](https://docs.confluent.io/operator/current/co-troubleshooting.html)

35. [Getting Started with Redpanda in Kubernetes](https://dzone.com/articles/getting-started-with-redpanda-in-kubernetes?fromrel=true)

36. [Common Kafka Problems Discussion](https://www.reddit.com/r/apachekafka/comments/192mt1c/what_problems_do_you_most_frequently_encounter/)

37. [Confluent Platform Chart Issues](https://github.com/confluentinc/cp-helm-charts/issues/305)

38. [Redpanda Cloud Guide](https://www.redpanda.com/guides/kafka-cloud)

39. [Bitnami Charts Issue Tracker](https://github.com/bitnami/charts/issues/17459)

40. [Setting Kafka ZooKeeper Volume Sizes](https://stackoverflow.com/questions/76581812/set-kafka-zookeeper-volume-sizes-using-helm-bitnami-kafka-charts)

41. [Scaling Kafka Streams Applications](https://stackoverflow.com/questions/68904105/scaling-up-a-kafka-streams-application-deployment-in-kubernetes-using-helm)

42. [Kubernetes Operators vs Helm Comparison](https://konghq.com/blog/learning-center/kubernetes-operators-vs-helm)

43. [Bitnami Charts Discussion](https://github.com/bitnami/charts/issues/11755)

44. [Bitnami Charts Recent Issues](https://github.com/bitnami/charts/issues/29167)

45. [Why Use Kubernetes Operators](https://hazelcast.com/blog/operator-vs-helm-why-do-we-need-an-operator/)

46. [Kafka on Kubernetes Video Guide](https://www.youtube.com/watch?v=cuotKuVXL2I)

47. [Dapr Kubernetes Deployment Guide](https://docs.dapr.io/operations/hosting/kubernetes/kubernetes-deploy/)

48. [Troubleshooting Kafka-ZooKeeper Communication](https://devops.stackexchange.com/questions/11825/confluent-kafka-helm-chart-broker-pods-not-being-able-to-communicate-to-zookep)

49. [Debugging Kafka Message Reading Issues](https://stackoverflow.com/questions/77387244/unable-to-read-messages-from-kafka-server)

50. [Schema Registry WakeupException Solutions](https://stackoverflow.com/questions/52911291/kafka-with-confluent-kubernetes-helm-charts-schema-registry-wakeupexception)

51. [VMware Tanzu Best Practices Guide](https://techdocs2-prod.adobecqms.net/us/en/vmware-tanzu/application-catalog/tanzu-application-catalog/services/tac-doc/apps-tutorials-best-practices-hardening-charts-index.html)

52. [Kafka Local Persistent Volume Guide](https://www.codegravity.com/blog/kafka-local-persistent-volume-with-kubernetes)

53. [Apache Airflow Production Guide](https://airflow.apache.org/docs/helm-chart/stable/production-guide.html)

54. [Confluent Operator Overview](https://docs.confluent.io/operator/current/overview.html)


