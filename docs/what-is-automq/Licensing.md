







The usage scenarios of AutoMQ can be categorized based on deployment forms as follows:

- **Self-deployed Community Edition:** You can independently deploy and maintain the AutoMQ Community Edition in a Private Cloud environment.

- **Purchasing the Business Edition:** By utilizing the Business Edition and services provided by the AutoMQ Team, you can receive technical support and operations services from the AutoMQ Team. The Business Edition comes in two forms:

    - **AutoMQ BYOC** 
    A fully managed cloud service version provided by the AutoMQ Team, particularly suitable for Public Cloud environments. AutoMQ will be deployed into your own VPC.

    - **AutoMQ Software** 
    A Business Edition software for Private Cloud, referred to as **AutoMQ Software.**

## Community Edition

The AutoMQ Community Edition is governed by the [Apache License 2.0](https://github.com/AutoMQ/automq/blob/main/LICENSE)



## Business Edition

The AutoMQ Business Edition is designed for enterprise-level needs, offering fully managed operations with an SLA commitment. Compared to the Community Edition, it features significant optimizations and improvements in critical areas such as fault recovery, disaster recovery, elasticity, and observability. The detailed comparison is as follows:

<table>
  
<thead><tr>
<th colspan="1" rowspan="1">-<br/></th>
<th colspan="1" rowspan="1">AutoMQ Community Edition<br/></th>
<th colspan="3" rowspan="1">AutoMQ Business Edition<br/></th>
</tr></thead>
<tbody>

<tr>
<td colspan="1" rowspan="1"><strong>Product Name</strong><br/></td>
<td colspan="1" rowspan="1"><strong>AutoMQ</strong><br/></td>
<td colspan="2" rowspan="1"><strong>AutoMQ Cloud</strong><br/></td>
<td colspan="1" rowspan="1"><strong> AutoMQ Software</strong><br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1"><strong>Service Type</strong><br/></td>
<td colspan="1" rowspan="1">Free Software<br/></td>
<td colspan="1" rowspan="1">SaaS Fully Managed Service [1]<br/></td>
<td colspan="1" rowspan="1">BYOC Fully Managed Service [2]<br/></td>
<td colspan="1" rowspan="1">Paid Software [3]<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1"><strong>Deployment Environment</strong><br/></td>
<td colspan="1" rowspan="1">Public Cloud or Private Cloud:<br/><ul><li>AWS</li><li>Alibaba Cloud</li><li>Tencent Cloud</li><li>Huawei Cloud</li><li>Baidu Cloud</li><li>Chinatelecom Cloud</li><li>MinIO</li><li>Ceph</li><li>CubeFS</li></ul></td>
<td colspan="2" rowspan="1">For Public Cloud, supported major cloud providers:<br/><ul><li>AWS</li><li>Azure</li><li>Google Cloud</li><li>Alibaba Cloud</li><li>Tencent Cloud</li><li>Huawei Cloud</li><li>Baidu Cloud</li><li>Chinatelecom Cloud</li></ul></td>
<td colspan="1" rowspan="1">For Private Cloud, supports the following storage technology stack:<br/><ul><li>MinIO</li><li>Ceph</li><li>CubeFS</li><li>HDFS</li></ul></td>
</tr>

<tr>
<td colspan="1" rowspan="1"><strong>Resource Ownership</strong><br/></td>
<td colspan="1" rowspan="1">IaaS resources owned by the user<br/></td>
<td colspan="1" rowspan="1">IaaS resources owned by AutoMQ Inc. cloud account<br/></td>
<td colspan="1" rowspan="1">IaaS resources owned by the user's cloud account<br/></td>
<td colspan="1" rowspan="1">IaaS resources owned by the user<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1"><strong>Data Sovereignty</strong><br/></td>
<td colspan="1" rowspan="1">100% private, data does not leave the user's private network<br/></td>
<td colspan="1" rowspan="1">100% secure, authorized AutoMQ Inc. cloud account management<br/></td>
<td colspan="1" rowspan="1">100% private, data remains within the user's VPC<br/></td>
<td colspan="1" rowspan="1">100% private, data remains within the user's private network<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1"><strong>Maintenance Method</strong><br/></td>
<td colspan="1" rowspan="1">Self-deployed and self-maintained<br/></td>
<td colspan="2" rowspan="1">One-click activation through cloud marketplace, official website, etc., fully managed services covering the following scenarios:<br/><ul><li>Deployment</li><li>Version upgrades (new features and bug fixes)</li><li>Parameter tuning</li><li>System alerts[4]</li><li>Online fault handling[5]</li></ul></td>
<td colspan="1" rowspan="1">All maintenance operations executed by the customer, with remote technical support provided by the AutoMQ Team<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1"><strong>Payment Method</strong><br/></td>
<td colspan="1" rowspan="1"><a href="https://www.automq.com/contact">[Optional] Subscribe to Technical Consultation</a><br/></td>
<td colspan="2" rowspan="1"><ul><li>Pay-as-you-go: Billed hourly based on usage</li><li>Subscription: Prepay for a specific term and resource allocation</li></ul></td>
<td colspan="1" rowspan="1"><ul><li>Annual Subscription: Pay annually for specified term and resource allocation</li><li>Perpetual License: One-time purchase for software usage rights</li></ul></td>
</tr>

<tr>
<td colspan="1" rowspan="1"><strong>Cost Structure</strong><br/></td>
<td colspan="1" rowspan="1"><ul><li>Machine resource costs (self-provided)</li><li>Operational and development manpower investment</li><li><strong>Commercial Technical Consultation (Optional)</strong></li></ul></td>
<td colspan="1" rowspan="1">Software Service Fee (pricing includes cloud resources)<br/></td>
<td colspan="1" rowspan="1"><ul><li>Software Service Fee (pricing excludes cloud resources)</li><li>Cloud resource costs (paid to cloud providers)</li></ul></td>
<td colspan="1" rowspan="1"><ul><li>Software Service Fee (pricing excludes machine resources)</li><li>Machine resource costs (self-provided)</li></ul></td>
</tr>

<tr>
<td colspan="1" rowspan="1"><strong>Technical Support</strong><br/></td>
<td colspan="1" rowspan="1"><ul><li>None</li><li>Community technical support</li></ul></td>
<td colspan="2" rowspan="1"><ul><li>Expert technical support</li><li>Online emergency response support</li></ul></td>
<td colspan="1" rowspan="1"><ul><li>Expert technical support</li><li>Online emergency response support</li></ul></td>
</tr>

<tr>
<td colspan="1" rowspan="1"><strong>Applicable Scenarios</strong><br/></td>
<td colspan="1" rowspan="1"><ul><li>Initial PoC testing</li><li>Production applications only recommended for customers with significant R&D team investment</li></ul></td>
<td colspan="1" rowspan="1">Default option for Public Cloud customers<br/></td>
<td colspan="1" rowspan="1">Some Public Cloud customers, who wish to leverage IaaS discounts, keep data within VPC, and accept maintenance authorization<br/></td>
<td colspan="1" rowspan="1">Applicable to financial and government enterprise customers who require complete data sovereignty and isolated environments.<br/></td>
</tr>

</tbody>

</table>

- [1] Refers to deploying both the control plane and data plane of AutoMQ Cloud entirely within AutoMQ Inc.'s main account independent VPC, interconnected with the customer's VPC through VPC PrivateLink or VPC Peering.

- [2] Refers to deploying both the control plane and data plane of AutoMQ Cloud within the customer's main account VPC.

- [3] Refers to deploying both the control plane and data plane of AutoMQ Software within the customer's Private Cloud, with the customer responsible for operations and maintenance, while AutoMQ Inc. provides technical support and version upgrades.

- [4] During the operation of AutoMQ Server, logs, metrics, and diagnostic data generated will be stored in a separate object storage bucket. The customer needs to grant cross-account authorization for this bucket to the main account of The AutoMQ Team. The AutoMQ SaaS platform will analyze the customer's cluster logs and metrics in real-time, ensuring the stable operation of the customer's cluster by AutoMQ's professional development team in the background.

- [5] AutoMQ Server is equipped with automatic fault recovery features, monitoring various performance metrics of the cluster in real-time and isolating any abnormal nodes to achieve fault recovery before the issue affects the application. This process is typically completed within minutes, after which AutoMQ Team's engineers will conduct a background analysis of the fault causes.



> If you need to evaluate or learn more about the Business Edition, [please fill out the form, and our product experts will contact you as soon as possible.](https://www.automq.com/contact)


## Product Capability Comparison List

<table>
  
<thead><tr>
<th colspan="1" rowspan="1"><strong>Capability Group</strong><br/></th>
<th colspan="1" rowspan="1"><strong>Capability Item</strong><br/></th>
<th colspan="1" rowspan="1"><strong>Community Edition</strong><br/></th>
<th colspan="1" rowspan="1"><strong>Business Edition</strong><br/></th>
</tr></thead>
<tbody>

<tr>
<td colspan="1" rowspan="3">Cloud-Native Architecture Design<br/></td>
<td colspan="1" rowspan="1">Second-Level Partition Reassignment<br/></td>
<td colspan="1" rowspan="1">✅<br/></td>
<td colspan="1" rowspan="1">✅<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1">Minute-Level Smooth Scaling<br/></td>
<td colspan="1" rowspan="1">✅<br/></td>
<td colspan="1" rowspan="1">✅<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1">100% Compatibility with Apache Kafka<br/></td>
<td colspan="1" rowspan="1">✅<br/></td>
<td colspan="1" rowspan="1">✅<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="4">Self-balancing<br/></td>
<td colspan="1" rowspan="1">Scheduling based on traffic throughput pressure<br/></td>
<td colspan="1" rowspan="1">✅<br/></td>
<td colspan="1" rowspan="1">✅<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1">Scheduling based on request call pressure<br/></td>
<td colspan="1" rowspan="1">❌<br/></td>
<td colspan="1" rowspan="1">✅<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1">Automatic identification of cold data reads<br/></td>
<td colspan="1" rowspan="1">❌<br/></td>
<td colspan="1" rowspan="1">✅<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1">Automatic identification of slow nodes<br/></td>
<td colspan="1" rowspan="1">❌<br/></td>
<td colspan="1" rowspan="1">✅<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="6">Disaster Recovery<br/></td>
<td colspan="1" rowspan="1">Self-healing for server crashes<br/></td>
<td colspan="1" rowspan="1">✅<br/></td>
<td colspan="1" rowspan="1">✅<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1">Proactive self-healing for node hangs<br/></td>
<td colspan="1" rowspan="1">❌<br/></td>
<td colspan="1" rowspan="1">✅<br/>Supports active scheduling and isolation recovery for various fault scenarios:<br/><ul><li>Network jitter isolation recovery</li><li>Server hang isolation recovery</li><li>FullGC isolation recovery</li><li>Slow request isolation recovery</li></ul></td>
</tr>

<tr>
<td colspan="1" rowspan="1">Multi-AZ disaster recovery<br/></td>
<td colspan="1" rowspan="1">❌<br/></td>
<td colspan="1" rowspan="1">✅Achieves cross-AZ scheduling and recovery based on Regional EBS<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1">Object storage disaster recovery<br/></td>
<td colspan="1" rowspan="1">❌<br/></td>
<td colspan="1" rowspan="1">✅Supports cross-region write disaster recovery for S3 with automatic failover<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1">Block storage disaster recovery<br/></td>
<td colspan="1" rowspan="1">❌<br/></td>
<td colspan="1" rowspan="1">✅Supports rapid hot data persistence to disaster recovery EBS<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1">Multi-cloud disaster recovery<br/></td>
<td colspan="1" rowspan="1">❌<br/></td>
<td colspan="1" rowspan="1">✅ Supports cross-cluster routing for disaster recovery, including message offset and consumer group state reassignment<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="7">Elasticity & Cost Optimization<br/></td>
<td colspan="1" rowspan="1">Storage Elasticity<br/></td>
<td colspan="1" rowspan="1">✅ Kernel natively supports pay-as-you-go with S3<br/></td>
<td colspan="1" rowspan="1">✅ Kernel natively supports pay-as-you-go with S3<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1">Traffic-following elasticity scaling<br/></td>
<td colspan="1" rowspan="1">❌<br/></td>
<td colspan="1" rowspan="1">✅<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1">Supports multiple EBS and multiple WAL<br/></td>
<td colspan="1" rowspan="1">❌<br/></td>
<td colspan="1" rowspan="1">✅<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1">Supports single cluster multi-bucket read/write<br/></td>
<td colspan="1" rowspan="1">❌<br/></td>
<td colspan="1" rowspan="1">✅<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1">Multi-Metric Elasticity<br/></td>
<td colspan="1" rowspan="1">❌<br/></td>
<td colspan="1" rowspan="1">✅Supports multi-metric elasticity, including CPU, memory, and network throughput, making it <strong>more adaptable to complex stress scenarios</strong><br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1">Scheduled Elastic Scaling<br/></td>
<td colspan="1" rowspan="1">❌<br/></td>
<td colspan="1" rowspan="1">✅Ready to use out-of-the-box<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1">Large-Scale Spot Instances<br/></td>
<td colspan="1" rowspan="1">❌<br/>Requires handling the risk of Spot instance termination<br/></td>
<td colspan="1" rowspan="1">✅Ready to use out-of-the-box, allows for custom allocation of Spot instance ratios and scaling based on business needs<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="2">GUI-Based Management<br/></td>
<td colspan="1" rowspan="1">Cluster Reassignment Tool<br/></td>
<td colspan="1" rowspan="1">❌<br/></td>
<td colspan="1" rowspan="1">✅ Provides a Managed Seamless Reassignment Tool<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1">Web Console<br/></td>
<td colspan="1" rowspan="1">❌<br/></td>
<td colspan="1" rowspan="1">✅ Offers an Out-of-the-Box Console<br/><ul><li>One-Click Cluster Scaling and Configuration Changes</li><li>Version Management, Supporting Upgrades and Rollbacks</li><li>CRUDL Management for Topics, Groups, and Clusters</li><li>Status Queries for Accumulation and Traffic Hotspots</li></ul></td>
</tr>

<tr>
<td colspan="1" rowspan="6">Observability<br/></td>
<td colspan="1" rowspan="1">JMX Metrics<br/></td>
<td colspan="1" rowspan="1">✅<br/></td>
<td colspan="1" rowspan="1">✅<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1">Prometheus<br/></td>
<td colspan="1" rowspan="1">❌<br/></td>
<td colspan="1" rowspan="1">✅ Provides a Custom Metrics Store Dumping Feature<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1">OTLP Integration<br/></td>
<td colspan="1" rowspan="1">❌<br/></td>
<td colspan="1" rowspan="1">✅<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1">Grafana Dashboard<br/></td>
<td colspan="1" rowspan="1">❌<br/></td>
<td colspan="1" rowspan="1">✅ Offers an Out-of-the-Box Visualization Dashboard<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1">Monitoring and Alerts<br/></td>
<td colspan="1" rowspan="1">❌<br/></td>
<td colspan="1" rowspan="1">✅ Offers out-of-the-box monitoring and alert templates for easy configuration<br/><ul><li>Operational anomaly alerts</li><li>Lagging alerts, etc.</li></ul></td>
</tr>

<tr>
<td colspan="1" rowspan="1">Audit Logs<br/></td>
<td colspan="1" rowspan="1">❌<br/></td>
<td colspan="1" rowspan="1">✅ Features out-of-the-box event auditing capabilities (utilizing operational S3 buckets)<br/><ul><li>Operational action events</li><li>Automatic self-balancing events</li><li>Anomaly events</li></ul></td>
</tr>

<tr>
<td colspan="1" rowspan="3">Integration<br/></td>
<td colspan="1" rowspan="1">Kafka Connect<br/></td>
<td colspan="1" rowspan="1">✅<br/></td>
<td colspan="1" rowspan="1">✅<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1">MirrorMaker2<br/></td>
<td colspan="1" rowspan="1">✅<br/></td>
<td colspan="1" rowspan="1">✅<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1">SSO/LDAP/AD Integration<br/></td>
<td colspan="1" rowspan="1">❌<br/></td>
<td colspan="1" rowspan="1">✅<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="4">DevOps Automation<br/></td>
<td colspan="1" rowspan="1">Kafka Admin API/CLI<br/></td>
<td colspan="1" rowspan="1">✅<br/></td>
<td colspan="1" rowspan="1">✅<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1">Kubernetes<br/></td>
<td colspan="1" rowspan="1">❌<br/></td>
<td colspan="1" rowspan="1">✅<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1">Terraform<br/></td>
<td colspan="1" rowspan="1">❌<br/></td>
<td colspan="1" rowspan="1">✅<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1">Cluster Management REST APIs<br/></td>
<td colspan="1" rowspan="1">❌<br/></td>
<td colspan="1" rowspan="1">✅<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="9">Supported Cloud Providers<br/></td>
<td colspan="1" rowspan="1">AWS<br/></td>
<td colspan="1" rowspan="1">✅<br/></td>
<td colspan="1" rowspan="1">✅<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1">Azure<br/></td>
<td colspan="1" rowspan="1">❌<br/></td>
<td colspan="1" rowspan="1">✅<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1">Google Cloud Platform<br/></td>
<td colspan="1" rowspan="1">❌<br/></td>
<td colspan="1" rowspan="1">✅<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1">Alibaba Cloud<br/></td>
<td colspan="1" rowspan="1">✅<br/></td>
<td colspan="1" rowspan="1">✅<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1">Tencent Cloud<br/></td>
<td colspan="1" rowspan="1">✅<br/></td>
<td colspan="1" rowspan="1">✅<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1">Huawei Cloud<br/></td>
<td colspan="1" rowspan="1">✅<br/></td>
<td colspan="1" rowspan="1">✅<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1">Baidu Cloud<br/></td>
<td colspan="1" rowspan="1">✅<br/></td>
<td colspan="1" rowspan="1">✅<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1">Chinatelecom Cloud<br/></td>
<td colspan="1" rowspan="1">✅<br/></td>
<td colspan="1" rowspan="1">✅<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1">China Mobile Cloud<br/></td>
<td colspan="1" rowspan="1">✅<br/></td>
<td colspan="1" rowspan="1">✅<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="4">Supported Storage Technology Stack<br/></td>
<td colspan="1" rowspan="1">MinIO<br/></td>
<td colspan="1" rowspan="1">✅<br/></td>
<td colspan="1" rowspan="1">✅<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1">Ceph<br/></td>
<td colspan="1" rowspan="1">✅<br/></td>
<td colspan="1" rowspan="1">✅<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1">CubeFS<br/></td>
<td colspan="1" rowspan="1">✅<br/></td>
<td colspan="1" rowspan="1">✅<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1">HDFS<br/></td>
<td colspan="1" rowspan="1">❌<br/></td>
<td colspan="1" rowspan="1">✅<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="3">Software Products<br/></td>
<td colspan="1" rowspan="1">Binary<br/></td>
<td colspan="1" rowspan="1">✅<br/></td>
<td colspan="1" rowspan="1">✅<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1">Docker<br/></td>
<td colspan="1" rowspan="1">✅<br/></td>
<td colspan="1" rowspan="1">✅<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1">Cloud Machine Image<br/></td>
<td colspan="1" rowspan="1">❌<br/></td>
<td colspan="1" rowspan="1">✅<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="2">Expert Services<br/></td>
<td colspan="1" rowspan="1">Support Channels<br/></td>
<td colspan="1" rowspan="1">Community Assistance<br/></td>
<td colspan="1" rowspan="1">Enterprise Ticket System<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1">Priority Support from Experts<br/></td>
<td colspan="1" rowspan="1">❌<br/></td>
<td colspan="1" rowspan="1"><ul><li>Product Integration Consultation</li><li>Business Architecture Consultation</li><li>Cluster Risk Assessment</li><li>Critical Business Window Support</li></ul></td>
</tr>

</tbody>

</table>

## Related Content

[Software Artifact▸](https://www.automq.com/docs/automq/releases/software-artifact)




