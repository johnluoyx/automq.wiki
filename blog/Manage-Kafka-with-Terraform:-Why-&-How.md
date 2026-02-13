







# Overview

Terraform has become an essential tool for managing infrastructure as code, including Apache Kafka deployments. This blog explores why organizations are increasingly using Terraform to manage Kafka resources and how to implement this approach effectively.

![](https://image.automq.com/wiki/blog/manage-kafka-with-terraform-why-and-how/1.png)



## Why Use Terraform for Kafka Management

### Infrastructure as Code Benefits

Terraform allows you to define and manage your Kafka topics through code. This approach provides several key benefits:

- **Automation** : Terraform automates the workflow for managing environments, Apache Kafka clusters, topics, and other resources, reducing manual intervention\[1\]\[5\].

- **Consistency** : Ensure the same configuration across different environments, preventing configuration drift\[13\].

- **Version Control** : Infrastructure configurations can be versioned, making changes trackable and reversible\[9\].

- **Repeatability** : Create predictable, repeatable deployments across development, testing, and production environments\[11\].

As organizations deploy Kafka clusters across multiple use cases, manual management of topic configurations becomes challenging, leading to inefficiency, human error, and scalability issues\[5\]. Terraform addresses these challenges by providing a declarative approach to infrastructure management.

### Specific Advantages for Kafka

Using Terraform for Kafka management offers particular benefits:

- **Simplified Topic Management** : Automate topic provisioning with consistent configurations across all environments\[5\].

- **Multi-Cloud Support** : Deploy Kafka seamlessly across different cloud providers with the same configuration approach\[11\].

- **Reduced Operational Burden** : Focus on building applications instead of managing infrastructure, especially with managed services\[1\].

- **Standardized Deployments** : Ensure all Kafka resources follow organizational standards and best practices\[2\].

## How Terraform Works with Kafka

### Provider Ecosystem

Terraform relies on providers to interact with specific platforms. Several providers are available for managing Kafka:


| **Provider**<br/> | **Purpose**<br/> | **Key Features**<br/> |
| - | - | - |
| Confluent Provider<br/> | Manage Confluent Cloud resources<br/> | Environments, clusters, topics, ACLs, RBAC<br/> |
| AutoMQ Provider<br/> | Manage AutoMQ Kafka cluster<br/> | Control Plane & Data plane \( clusters, topics, ACLs, RBAC)<br/> |
| AWS MSK Provider<br/> | Manage Amazon MSK<br/> | Clusters, configuration, security groups<br/> |
| Conduktor Provider<br/> | Manage Conduktor products<br/> | Console and Gateway resources<br/> |
| Mongey/Kafka Provider<br/> | Manage self-hosted Apache Kafka<br/> | Topics, ACLs, quotas<br/> |

### Resource Types

Terraform defines various resource types for Kafka management:

- **Clusters** : Define Kafka clusters with specific configurations, versions, and infrastructure requirements.

- **Topics** : Manage topic properties, partitions, and replication factors.

- **Access Control** : Configure ACLs, RBAC, and service accounts.

- **Connectors** : Set up source and sink connectors for data integration.

For example, creating a Kafka topic with Terraform looks like this:

```

resource "confluent_kafka_topic" "orders" {
  kafka_cluster {
    id = confluent_kafka_cluster.inventory.id
  }
  topic_name = "orders"
  rest_endpoint = confluent_kafka_cluster.inventory.rest_endpoint
  credentials {
    key = confluent_api_key.admin.id
    secret = confluent_api_key.admin.secret
  }
}


```

### State Management

Terraform maintains state files to track the resources it manages. This is crucial for Kafka management, as it allows Terraform to know what resources exist and how they're configured\[6\]. Common state management issues include:

- **State File Conflicts** : When multiple team members update the state simultaneously\[6\].

- **State Drift** : When resources are modified outside of Terraform\[6\].

- **State File Loss** : Accidental deletion or corruption of state files\[6\].

To address these challenges, use remote state backends with locking \(such as AWS S3 with DynamoDB) to prevent concurrent updates and enable versioning to recover from state file loss\[6\].

## Setting Up Kafka with Terraform

### Provider Configuration

Different Kafka distributions require specific provider configurations:

### AutoMQ

[AutoMQ](http://www.automq.com) is 100% fully compatible with Apache Kafka. It also [provides](https://registry.terraform.io/providers/AutoMQ/automq/latest/docs) a provider that can manage all Kafka resources.

```

terraform {
  required_providers {
    automq = {
      source = "automq/automq"
    }
  }
}

provider "automq" {
  automq_byoc_endpoint      = var.automq_byoc_endpoint      # optionally use AUTOMQ_BYOC_ENDPOINT environment variable
  automq_byoc_access_key_id = var.automq_byoc_access_key_id # optionally use AUTOMQ_BYOC_ACCESS_KEY_ID environment variable
  automq_byoc_secret_key    = var.automq_byoc_secret_key    # optionally use AUTOMQ_BYOC_SECRET_KEY environment variable
}

variable "automq_byoc_endpoint" {
  type = string
}

variable "automq_byoc_access_key_id" {
  type = string
}

variable "automq_byoc_secret_key" {
  type = string
}

variable "automq_environment_id" {
  type = string
}

```

### Confluent Cloud

```

terraform {
  required_providers {
    confluent = {
      source = "confluentinc/confluent"
      version = "2.17.0"
    }
  }
}

provider "confluent" {
  cloud_api_key = var.confluent_cloud_api_key
  cloud_api_secret = var.confluent_cloud_api_secret
}


```

### Self-hosted Kafka

```

provider "kafka" {
  bootstrap_servers = ["localhost:9092"]
  ca_cert = file("../secrets/ca.crt")
  client_cert = file("../secrets/terraform-cert.pem")
  client_key = file("../secrets/terraform.pem")
  tls_enabled = true
}


```

### Creating Clusters

Creating a Kafka cluster depends on the platform you're using. For AutoMQ:

```

resource "confluent_kafka_cluster" "inventory" {
  display_name = "inventory"
  availability = "SINGLE_ZONE"
  cloud = "AWS"
  region = "us-east-2"
  standard {}
  environment {
    id = confluent_environment.tutorial.id
  }
}


```

For AutoMQ:

```

resource "automq_kafka_instance" "example" {
  environment_id = "env-example"
  name           = "automq-example-1"
  description    = "example"
  cloud_provider = "aws"
  region         = local.instance_deploy_region
  networks = [
    {
      zone    = var.instance_deploy_zone
      subnets = [var.instance_deploy_subnet]
    }
  ]
  compute_specs = {
    aku = "6"
  }
  acl = true
  configs = {
    "auto.create.topics.enable" = "false"
    "log.retention.ms"          = "3600000"
  }
}

variable "instance_deploy_zone" {
  type = string
}

variable "instance_deploy_subnet" {
  type = string
}

```

### Managing Topics and Access Control

Topics can be created and managed with specific configurations:

```

resource "automq_kafka_topic" "example" {
  environment_id    = "env-example"
  kafka_instance_id = "kf-gm4q8xxxxxxvkg2"
  name              = "example"
  partition         = 16
  configs = {
    "delete.retention.ms" = "86400"
  }
}

```

Access control can be managed through service accounts and role bindings:

```

resource "automq_kafka_acl" "example" {
  environment_id    = "env-example"
  kafka_instance_id = "kf-gm4xxxxxxxxg2"

  resource_type   = "TOPIC"
  resource_name   = "example-"
  pattern_type    = "PREFIXED"
  principal       = "User:automq_xxxx_user"
  operation_group = "ALL"
  permission      = "ALLOW"
}

```

## Best Practices

### Code Organization

Structure your Terraform code effectively:

- **Environment Separation** : Use separate configurations or workspaces for different environments\[16\].

- **Module Usage** : Create reusable modules for common Kafka patterns\[16\].

- **Consistent Naming** : Adopt a consistent naming convention throughout your code\[2\].

### Security Considerations

When managing Kafka with Terraform, security is paramount:

- **Secrets Management** : Never store API keys or secrets in plaintext within Terraform files\[2\].

- **API Key Rotation** : Implement secure rotation of API keys and secrets\[2\].

- **Encrypted State** : Use encrypted remote backends for state storage\[2\].

## Avoiding Common Pitfalls

### State Management Issues

- **Use Remote State** : Store state remotely rather than locally to enhance collaboration and reliability\[2\].

- **Implement Locking** : Prevent concurrent state modifications that can cause conflicts\[6\].

- **Regular State Refresh** : Keep the state in sync with the actual infrastructure using  ``` terraform refresh ``` \[2\].

### Configuration Best Practices

- **Avoid Hard-Coding** : Use variables instead of hard-coded values for flexibility\[2\].

- **Leverage Lifecycle Blocks** : Protect critical resources with  ``` prevent_destroy=true ``` \[2\].

- **Implement Validation** : Use validation blocks to enforce standards and prevent misconfiguration\[2\].

## Testing Infrastructure Code

Testing your Terraform configurations is crucial:

- **Use Terratest** : A Go library for testing Terraform code\[13\].

- **Implement CI/CD** : Automate testing and deployment of your Terraform configurations\[13\].

- **Plan Verification** : Review execution plans before applying changes\[12\].

## Implementation Examples

### Confluent Cloud with Terraform

Confluent Cloud is well-supported by Terraform, allowing you to manage environments, clusters, topics, and access controls:

```

resource "confluent_environment" "tutorial" {
  display_name = "Tutorial Environment"
}

resource "confluent_kafka_cluster" "inventory" {
  display_name = "inventory"
  availability = "SINGLE_ZONE"
  cloud = "AWS"
  region = "us-east-2"
  standard {}
  environment {
    id = confluent_environment.tutorial.id
  }
}

resource "confluent_service_account" "admin" {
  display_name = "admin"
  description = "Service account for Kafka cluster administration"
}


```

### AWS MSK with Terraform

For AWS MSK, you can manage clusters, configurations, and security:

```

resource "aws_msk_cluster" "kafka_cluster" {
  cluster_name = "my-kafka-cluster"
  kafka_version = "2.8.1"
  number_of_broker_nodes = 3
  encryption_info {
    encryption_at_rest_kms_key_arn = aws_kms_key.kafka_kms_key.arn
  }
  logging_info {
    broker_logs {
      cloudwatch_logs {
        enabled = true
        log_group = aws_cloudwatch_log_group.kafka_log_group.name
      }
    }
  }
}


```

### AutoMQ with Terraform

```

terraform {
  required_providers {
    automq = {
      source = "automq/automq"
    }
    aws = {
      source = "hashicorp/aws"
    }
  }
}

locals {
  vpc_id = "vpc-0xxxxxxxxxxxf"
  region = "us-east-1"
  az     = "us-east-1b"
}

provider "automq" {
  automq_byoc_endpoint      = var.automq_byoc_endpoint
  automq_byoc_access_key_id = var.automq_byoc_access_key_id
  automq_byoc_secret_key    = var.automq_byoc_secret_key
}

data "aws_subnets" "aws_subnets_example" {
  provider = aws
  filter {
    name   = "vpc-id"
    values = [local.vpc_id]
  }
  filter {
    name   = "availability-zone"
    values = [local.az]
  }
}

resource "automq_kafka_instance" "example" {
  environment_id = var.automq_environment_id
  name           = "automq-example-1"
  description    = "example"
  cloud_provider = "aws"
  region         = local.region
  networks = [
    {
      zone    = local.az
      subnets = [data.aws_subnets.aws_subnets_example.ids[0]]
    }
  ]
  compute_specs = {
    aku = "12"
  }
  acl = true
  configs = {
    "auto.create.topics.enable" = "false"
    "log.retention.ms"          = "3600000"
  }
}

resource "automq_kafka_topic" "example" {
  environment_id    = var.automq_environment_id
  kafka_instance_id = automq_kafka_instance.example.id
  name              = "topic-example"
  partition         = 16
  configs = {
    "delete.retention.ms" = "86400"
    "retention.ms"        = "3600000"
    "max.message.bytes"   = "1024"
  }
}

resource "automq_kafka_user" "example" {
  environment_id    = var.automq_environment_id
  kafka_instance_id = automq_kafka_instance.example.id
  username          = "kafka_user-example"
  password          = "user_password-example"
}

resource "automq_kafka_acl" "example" {
  environment_id    = var.automq_environment_id
  kafka_instance_id = automq_kafka_instance.example.id

  resource_type   = "TOPIC"
  resource_name   = automq_kafka_topic.example.name
  pattern_type    = "LITERAL"
  principal       = "User:${automq_kafka_user.example.username}"
  operation_group = "ALL"
  permission      = "ALLOW"
}


variable "automq_byoc_endpoint" {
  type = string
}

variable "automq_byoc_access_key_id" {
  type = string
}

variable "automq_byoc_secret_key" {
  type = string
}

variable "automq_environment_id" {
  type = string
}

```

### Dynamic Topic Management

For managing multiple topics with similar configurations:

```

locals {
  topics = {
    orders = { partitions = 6, retention_ms = 604800000 },
    users = { partitions = 3, retention_ms = 259200000 },
    events = { partitions = 12, retention_ms = 86400000 }
  }
}

resource "confluent_kafka_topic" "topics" {
  for_each = local.topics
  
  kafka_cluster {
    id = confluent_kafka_cluster.inventory.id
  }
  topic_name = each.key
  partitions_count = each.value.partitions
  config = {
    "retention.ms" = each.value.retention_ms
  }
}


```

## Conclusion

Managing Kafka with Terraform offers significant benefits through automation, consistency, and version control. By adopting infrastructure as code for your Kafka resources, you can streamline deployments, reduce human error, and improve scalability.

The ecosystem of Terraform providers for Kafka continues to evolve, with options for managing Confluent Cloud, AWS MSK, self-hosted Kafka, and specialty tools like Conduktor. By following best practices for state management, code organization, and security, you can build a robust infrastructure management approach.

As event-driven architectures become increasingly important, the combination of Terraform and Kafka provides a powerful foundation for building scalable, reliable, and maintainable streaming applications.



If you find this content helpful, you might also be interested in our product [AutoMQ](https://automq.com/). AutoMQ is a cloud-native alternative to Kafka by decoupling durability to S3 and EBS. 10x Cost-Effective. No Cross-AZ Traffic Cost. Autoscale in seconds. Single-digit ms latency. AutoMQ now is [source code available](https://github.com/AutoMQ/automq) on github. Big Companies Worldwide are Using AutoMQ. Check the following case studies to learn more:

- [Grab: Driving Efficiency with AutoMQ in DataStreaming Platform](https://www.youtube.com/watch?v=IB8sh639Rsg)

- [Palmpay Uses AutoMQ to Replace Kafka, Optimizing Costs by 50%\+](https://www.automq.com/blog/palmpay-uses-automq-to-replace-kafka)

- [AutoMQ help Geely Auto\(Fortune Global 500) solve the pain points of Kafka elasticity in the V2X scenario](https://www.automq.com/blog/automq-help-geely-auto-solve-the-pain-points-of-kafka-elasticity-in-the-v2x-scenario)

- [How Asia’s Quora Zhihu uses AutoMQ to reduce Kafka cost and maintenance complexity](https://www.automq.com/blog/how-asias-quora-zhihu-use-automq-to-reduce-kafka-cost-and-maintenance-complexity)

- [XPENG Motors Reduces Costs by 50%\+ by Replacing Kafka with AutoMQ](https://www.automq.com/blog/xpeng-motors-reduces-costs-by-50-by-replacing-kafka-with-automq)

- [Asia's GOAT, Poizon uses AutoMQ Kafka to build observability platform for massive data\(30 GB/s)](https://www.automq.com/blog/asiax27s-goat-poizon-uses-automq-kafka-to-build-a-new-generation-observability-platform-for-massive-data)

- [AutoMQ Helps CaoCao Mobility Address Kafka Scalability During Holidays](https://www.automq.com/blog/automq-helps-caocao-mobility-address-kafka-scalability-issues-during-mid-autumn-and-national-day)

- [JD.com](https://www.automq.com/blog/jdcom-automq-cubefs-trillion-scale-kafka-messaging)[ x AutoMQ x CubeFS: A Cost-Effective Journey at Trillion-Scale Kafka Messaging](https://www.automq.com/blog/jdcom-automq-cubefs-trillion-scale-kafka-messaging)

![](https://image.automq.com/wiki/blog/manage-kafka-with-terraform-why-and-how/2.png)



### References:

1. [Terraform Tutorial: Getting Started with Confluent Provider](https://developer.hashicorp.com/terraform/tutorials/applications/confluent-provider)

2. [Best Practices for the Confluent Terraform Provider](https://www.confluent.io/blog/best-practices-confluent-terraform-provider/)

3. [Conduktor Terraform Provider](https://github.com/conduktor/terraform-provider-conduktor)

4. [Redpanda vs Kafka Comparison](https://quix.io/blog/redpanda-vs-kafka-comparison)

5. [Automate Topic Provisioning and Configuration Using Terraform with Amazon MSK](https://aws.amazon.com/blogs/big-data/automate-topic-provisioning-and-configuration-using-terraform-with-amazon-msk/)

6. [Common Issues with Terraform State and How to Resolve Them](https://www.edureka.co/community/293127/what-some-common-issues-with-terraform-state-you-resolve-them)

7. [Reddit Discussion: Creating Kafka Topics in Homelab Using Terraform](https://www.reddit.com/r/Terraform/comments/1fmrep0/cannot_create_kafka_topics_on_my_homelab_using/)

8. [Issue \#35: Terraform Provider Kafka](https://github.com/Mongey/terraform-provider-kafka/issues/35)

9. [Terraform for Repeatable Topics](https://aiven.io/developer/terraform-for-repeatable-topics)

10. [Event-Driven Architecture with Kafka: Implementing MSK with Terraform and Python](https://www.cdiego.blog/event-driven-architecture-with-kafka-implementing-msk-with-terraform-and-python-680a5a637004)

11. [Confluent Cloud Terraform Provider Documentation](https://docs.confluent.io/cloud/current/clusters/terraform-provider.html)

12. [Google Cloud Managed Service for Apache Kafka: Terraform Guide](https://cloud.google.com/managed-service-for-apache-kafka/docs/terraform)

13. [Creating Kafka Topics Using Terraform and Testing with Terratest](https://devonblog.com/continuous-delivery/creating-kafka-topics-using-terraform-and-testing-with-terratest/)

14. [Basic Kafka ACLs Configuration Example](https://github.com/confluentinc/terraform-provider-confluent/blob/master/examples/configurations/basic-kafka-acls/main.tf)

15. [Mongey's Terraform Provider for Kafka](https://github.com/Mongey/terraform-provider-kafka)

16. [Best Practices When Using Terraform](https://stackoverflow.com/questions/33157516/best-practices-when-using-terraform-is-there-any-official-guide-to-it)

17. [Managing Kafka Consumer Groups with Terraform on Alibaba Cloud](https://www.alibabacloud.com/help/en/apsaramq-for-kafka/cloud-message-queue-for-kafka/developer-reference/use-terraform-to-manage-kafka-consumer-groups)

18. [Managing Kafka Instances with Terraform on Alibaba Cloud](https://help.aliyun.com/zh/apsaramq-for-kafka/cloud-message-queue-for-kafka/developer-reference/use-terraform-to-manage-instances)

19. [Google Cloud Managed Kafka Cluster Resource](https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/managed_kafka_cluster)

20. [Managing Kafka Topics with Terraform on Alibaba Cloud](https://help.aliyun.com/zh/apsaramq-for-kafka/cloud-message-queue-for-kafka/developer-reference/use-terraform-to-manage-kafka-topics)

21. [Terraform Guide for Kafka Topic Management](https://www.alibabacloud.com/help/tc/apsaramq-for-kafka/cloud-message-queue-for-kafka/developer-reference/use-terraform-to-manage-kafka-topics)

22. [Kafka Topic Resource Documentation](https://registry.terraform.io/providers/Mongey/kafka/latest/docs/resources/topic)

23. [Travis Jeffery's Terraform Provider for Kafka](https://github.com/travisjeffery/terraform-provider-kafka)

24. [Deploying Kafka: Streamlining Data Streaming Infrastructure with Terraform](https://anant.us/blog/deploying-kafka-terraform-streamlining-data-streaming-infrastructure/)

25. [Kafka Conduktor Integration Guide](https://aiven.io/docs/products/kafka/howto/kafka-conduktor)

26. [Redpanda Terraform Provider](https://github.com/redpanda-data/terraform-provider-redpanda)

27. [Terraform Best Practices Guide](https://www.terraform-best-practices.com/)

28. [Issue \#141: Confluent Terraform Provider](https://github.com/confluentinc/terraform-provider-confluent/issues/141)

29. [Terraform Confluent Kafka Cluster Example](https://github.com/mcolomerc/terraform-confluent-kafka-cluster)

30. [Conduktor Kafka Connect Resource Documentation](https://registry.terraform.io/providers/conduktor/conduktor/0.3.0/docs/resources/console_kafka_connect_v2)

31. [Redpanda Production Deployment Automation](https://docs.redpanda.com/current/deploy/deployment-option/self-hosted/manual/production/production-deployment-automation/)

32. [Kafka Terraform Tutorial](https://supergloo.com/kafka-tutorials/kafka-terraform/)

33. [Reddit Discussion: Biggest Problems with Terraform](https://www.reddit.com/r/Terraform/comments/17jupgk/what_is_the_biggest_problem_youve_found_with/)

34. [HashiCorp Terraform Tutorials](https://developer.hashicorp.com/terraform/tutorials)

35. [Issue \#67: Terraform Provider Kafka](https://github.com/Mongey/terraform-provider-kafka/issues/67)

36. [Complete AWS MSK Kafka Cluster Example](https://registry.terraform.io/modules/terraform-aws-modules/msk-kafka-cluster/aws/latest/examples/complete)

37. [Terraform Provider Kafka Issues](https://github.com/Mongey/terraform-provider-kafka/issues)

38. [Basic AWS MSK Kafka Cluster Example](https://registry.terraform.io/modules/terraform-aws-modules/msk-kafka-cluster/aws/latest/examples/basic)

39. [Reddit Discussion: Managing Kafka Topics with Terraform](https://www.reddit.com/r/apachekafka/comments/kq7jm4/managing_topics_with_terraform/)

40. [Managing Instances with Terraform on Alibaba Cloud](https://www.alibabacloud.com/help/en/apsaramq-for-kafka/use-terraform-to-manage-instances)

41. [Confluent Kafka Topic Resource Documentation](https://registry.terraform.io/providers/confluentinc/confluent/latest/docs/resources/confluent_kafka_topic)

42. [Google Cloud Provider Common Issues Guide](https://registry.terraform.io/providers/hashicorp/google-beta/latest/docs/guides/common_issues)

43. [Confluent Kafka Cluster Configuration Resource](https://registry.terraform.io/providers/confluentinc/confluent/latest/docs/resources/confluent_kafka_cluster_config)

44. [Google Cloud Managed Kafka Topic Resource](https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/managed_kafka_topic)

45. [Cloud Posse AWS MSK Apache Kafka Cluster Module](https://github.com/cloudposse/terraform-aws-msk-apache-kafka-cluster)

46. [Confluent Provider Sample Project Guide](https://registry.terraform.io/providers/confluentinc/confluent/latest/docs/guides/sample-project)

47. [Alibaba Cloud Kafka Terraform Reference](https://www.alibabacloud.com/help/tc/apsaramq-for-kafka/cloud-message-queue-for-kafka/developer-reference/terraform/)

48. [Kafka GitOps for Efficient Scaling](https://conduktor.io/blog/kafka-gitops-for-efficient-scaling)

49. [Dedicated VPC Peering with AWS Kafka ACLs Example](https://github.com/confluentinc/terraform-provider-confluent/blob/master/examples/configurations/dedicated-vpc-peering-aws-kafka-acls/main.tf)

50. [Conduktor Platform Terraform Reference](https://docs.conduktor.io/platform/reference/terraform-reference/)

51. [Redpanda vs Kafka vs Confluent Comparison](https://www.confluent.io/redpanda-vs-kafka-vs-confluent/)

52. [Video: Terraform with Apache Kafka](https://www.youtube.com/watch?v=GdIMYrxdpYo)


