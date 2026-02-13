







AutoMQ usage scenarios are divided based on deployment formats as follows:

- **Self-built Community Edition:** You can independently deploy and maintain the AutoMQ Community Edition in a Private Cloud environment.

- **Purchase Business Edition:** Utilize the Business Edition and services provided by the AutoMQ Team to obtain technical support and operational services. The Business Edition comes in two forms:

    - **AutoMQ Cloud** 
    A fully-managed cloud service version provided by the AutoMQ Team, ideal for Public Cloud environments.

    - **AutoMQ Enterprise** 
    A Business Edition software tailored for Private Cloud, referred to as **AutoMQ Enterprise.**

## Community Edition

AutoMQ Community Edition is governed by the [AutoMQ BSL License](https://github.com/AutoMQ/automq/blob/main/LICENSE), and all related feature source code can be viewed in the [GitHub repository](https://github.com/AutoMQ/automq).


**Note:** 

Any user can freely access the code and software artifacts of the AutoMQ Community Edition. Please note that providing commercial services such as message queuing and stream storage to third parties requires commercial licensing from AutoMQ Inc.

Each Community Edition source code governed by the [BSL](https://github.com/AutoMQ/automq/blob/main/LICENSE) license automatically converts to the [Apache V2.0 license](https://www.apache.org/licenses/LICENSE-2.0) four years after release.

"The AutoMQ Team" or "AutoMQ Inc." refers to the legal entity AutoMQ HK Limited and its subsidiaries.



## Business Edition

The AutoMQ Business Edition is tailored for enterprise-level needs, providing fully managed operations and committed SLAs. Compared to the Community Edition, it offers significant improvements and optimizations in areas such as disaster recovery, fault tolerance, scalability, and observability. The detailed comparison is as follows:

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
<td colspan="1" rowspan="1"><strong> AutoMQ Enterprise</strong><br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1"><strong>Service Model</strong><br/></td>
<td colspan="1" rowspan="1">Free Software<br/></td>
<td colspan="1" rowspan="1">SaaS Fully Managed Service [1]<br/></td>
<td colspan="1" rowspan="1">BYOC Fully Managed Service [2]<br/></td>
<td colspan="1" rowspan="1">Paid Software[3]<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1"><strong>Deployment Environment</strong><br/></td>
<td colspan="1" rowspan="1">Public Cloud or Private Cloud:<br/><ul><li>AWS</li><li>Alibaba Cloud</li><li>Tencent Cloud</li><li>Huawei Cloud</li><li>Baidu Cloud</li><li>Chinatelecom Cloud</li><li>MinIO</li><li>Ceph</li><li>CubeFS</li></ul></td>
<td colspan="2" rowspan="1">For Public Cloud, Supported Mainstream Cloud Providers:<br/><ul><li>AWS</li><li>Azure</li><li>Google Cloud</li><li>Alibaba Cloud</li><li>Tencent Cloud</li><li>Huawei Cloud</li><li>Baidu Cloud</li><li>Chinatelecom Cloud</li></ul></td>
<td colspan="1" rowspan="1">For Private Cloud, Supported Storage Technology Stack:<br/><ul><li>MinIO</li><li>Ceph</li><li>CubeFS</li><li>HDFS</li></ul></td>
</tr>

<tr>
<td colspan="1" rowspan="1"><strong>Resource Ownership</strong><br/></td>
<td colspan="1" rowspan="1">IaaS resources owned by the user<br/></td>
<td colspan="1" rowspan="1">IaaS resources owned by the AutoMQ Inc. cloud account<br/></td>
<td colspan="1" rowspan="1">IaaS resources owned by the user's cloud account<br/></td>
<td colspan="1" rowspan="1">IaaS resources owned by the user<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1"><strong>Data Sovereignty</strong><br/></td>
<td colspan="1" rowspan="1">100% private, data stays within the user's subnet<br/></td>
<td colspan="1" rowspan="1">100% secure, trusted to AutoMQ Inc.'s cloud account management<br/></td>
<td colspan="1" rowspan="1">100% private, data stays within the user's VPC<br/></td>
<td colspan="1" rowspan="1">100% private, data stays within the user's subnet<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1"><strong>Operation method</strong><br/></td>
<td colspan="1" rowspan="1">Self-deployment and operation<br/></td>
<td colspan="2" rowspan="1">One-click activation via cloud marketplace, official website, etc., with fully-managed service, covering the following scenarios:<br/><ul><li>Deployment</li><li>Version upgrades (new features and bug fixes)</li><li>Parameter tuning</li><li>System alerts [4]</li><li>Online incident handling [5]</li></ul></td>
<td colspan="1" rowspan="1">All operations are executed by the customer, with remote technical support provided by the AutoMQ Team<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1"><strong>Payment method</strong><br/></td>
<td colspan="1" rowspan="1"><a href="https://automq66.feishu.cn/share/base/form/shrcnoqxslhYkujx6ULiMxOqkGh">[Optional] Subscribe to Technical Consultation</a><br/></td>
<td colspan="2" rowspan="1"><ul><li>Pay-as-you-go: Pay by the hour based on usage</li><li>Subscription: Prepay for specified specifications and benefits annually or monthly</li></ul></td>
<td colspan="1" rowspan="1"><ul><li>Annual subscription: Pay annually based on a yearly cycle for specified specifications and benefits</li><li>Perpetual license: One-time purchase of software usage license</li></ul></td>
</tr>

<tr>
<td colspan="1" rowspan="1"><strong>Cost Structure</strong><br/></td>
<td colspan="1" rowspan="1"><ul><li>Machine resource costs (self-provided)</li><li>DevOps personnel investment</li><li><strong>Commercial paid technical consultation (optional)</strong></li></ul></td>
<td colspan="1" rowspan="1">Software Service Fee (Pricing Includes Cloud Resources)<br/></td>
<td colspan="1" rowspan="1"><ul><li>Software Service Fee (Pricing Excludes Cloud Resources)</li><li>Cloud Resource Fee (Payable to Cloud Providers)</li></ul></td>
<td colspan="1" rowspan="1"><ul><li>Software Service Fee (Pricing Excludes Machine Resources)</li><li>Machine Resource Fee (Self-Provided)</li></ul></td>
</tr>

<tr>
<td colspan="1" rowspan="1"><strong>Technical Support</strong><br/></td>
<td colspan="1" rowspan="1"><ul><li>None</li><li>Community Technical Support</li></ul></td>
<td colspan="2" rowspan="1"><ul><li>Expert technical support</li><li>Online emergency response support</li></ul></td>
<td colspan="1" rowspan="1"><ul><li>Expert technical support</li><li>Online emergency response support</li></ul></td>
</tr>

<tr>
<td colspan="1" rowspan="1"><strong>Applicable Scenarios</strong><br/></td>
<td colspan="1" rowspan="1"><ul><li>Initial PoC testing</li><li>Recommended for production applications with significant investment in their own R&D teams</li></ul></td>
<td colspan="1" rowspan="1">Default option for Public Cloud customers<br/></td>
<td colspan="1" rowspan="1">Some Public Cloud customers expect to leverage IaaS discounts by keeping data within their VPC, and they accept operation and maintenance authorization.<br/></td>
<td colspan="1" rowspan="1">Applicable for financial and government enterprise customers who require complete data sovereignty and environment isolation.<br/></td>
</tr>

</tbody>

</table>

- \[1\] This refers to deploying both the control plane and data plane of AutoMQ Cloud to AutoMQ Inc.'s primary account's independent VPC, and integrating with the customer's VPC through VPC PrivateLink or VPC Peering.

- \[2\] This refers to deploying both the control plane and data plane of AutoMQ Cloud to the customer's primary account VPC.

- \[3\] This refers to deploying both the control plane and data plane of AutoMQ Enterprise to the customer's Private Cloud, where the customer is responsible for operations and maintenance, with AutoMQ Inc. providing technical support and version upgrades.

- \[4\] During the operation of the AutoMQ Server, generated logs, metrics, and diagnostic data are stored in a separate object storage bucket. Customers need to grant cross-account access to this bucket to the main account of the AutoMQ Team. The AutoMQ SaaS platform analyzes customer cluster logs and metrics in real-time, ensuring the stable operation of customer clusters backed by the AutoMQ professional development team.

- \[5\] AutoMQ Server is equipped with automatic fault recovery capabilities. It monitors various performance metrics of the cluster in real-time and automatically isolates any abnormal nodes. This prevents faults from impacting applications and achieves recovery within minutes. Subsequently, engineers from the AutoMQ Team will analyze the root cause of the fault in the background.



> If you need to evaluate or understand the Business Edition, [please fill out the form, and our product experts will contact you shortly.](https://www.automq.com/contact)


## Product Capability Comparison List

<table>
  
<thead><tr>
<th colspan="1" rowspan="1"><strong>Capability Group</strong><br/></th>
<th colspan="1" rowspan="1"><strong>Capability Items</strong><br/></th>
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
<td colspan="1" rowspan="1">100% Compatible with Apache Kafka®<br/></td>
<td colspan="1" rowspan="1">✅<br/></td>
<td colspan="1" rowspan="1">✅<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="4">Self-Balancing Data<br/></td>
<td colspan="1" rowspan="1">Traffic Throughput-Based Scheduling<br/></td>
<td colspan="1" rowspan="1">✅<br/></td>
<td colspan="1" rowspan="1">✅<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1">Request Pressure-Based Scheduling<br/></td>
<td colspan="1" rowspan="1">❌<br/></td>
<td colspan="1" rowspan="1">✅<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1">Automated Recognition of Cold Data Reads<br/></td>
<td colspan="1" rowspan="1">❌<br/></td>
<td colspan="1" rowspan="1">✅<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1">Automated Detection of Slow Nodes<br/></td>
<td colspan="1" rowspan="1">❌<br/></td>
<td colspan="1" rowspan="1">✅<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="6">Disaster Recovery<br/></td>
<td colspan="1" rowspan="1">Self-Healing for Server Crashes<br/></td>
<td colspan="1" rowspan="1">✅<br/></td>
<td colspan="1" rowspan="1">✅<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1">Proactive Self-Healing for Node Hangs<br/></td>
<td colspan="1" rowspan="1">❌<br/></td>
<td colspan="1" rowspan="1">✅<br/>Supports proactive scheduling, isolation, and recovery capabilities for the following fault scenarios:<br/><ul><li>Network jitter isolation and recovery</li><li>Server quasi-death isolation and recovery</li><li>FullGC isolation and recovery</li><li>Slow request isolation and recovery</li></ul></td>
</tr>

<tr>
<td colspan="1" rowspan="1">Multi-AZ disaster recovery<br/></td>
<td colspan="1" rowspan="1">❌<br/></td>
<td colspan="1" rowspan="1">✅ Enables cross-AZ scheduling recovery based on Regional EBS<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1">Object storage disaster recovery<br/></td>
<td colspan="1" rowspan="1">❌<br/></td>
<td colspan="1" rowspan="1">✅ Supports cross-region backup for S3 with automatic switching<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1">Block storage disaster recovery<br/></td>
<td colspan="1" rowspan="1">❌<br/></td>
<td colspan="1" rowspan="1">✅ Supports rapid hot data persistence to disaster recovery EBS<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1">Multi-cloud disaster recovery<br/></td>
<td colspan="1" rowspan="1">❌<br/></td>
<td colspan="1" rowspan="1">✅ Supports cross-cluster routing disaster recovery, including message offset and consumption state reassignment<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="7">Elasticity & Cost Optimization<br/></td>
<td colspan="1" rowspan="1">Elastic Storage<br/></td>
<td colspan="1" rowspan="1">✅ Kernel natively supports pay-as-you-go S3<br/></td>
<td colspan="1" rowspan="1">✅ Kernel natively supports pay-as-you-go S3<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1">Traffic follows elastic scaling<br/></td>
<td colspan="1" rowspan="1">❌<br/></td>
<td colspan="1" rowspan="1">✅<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1">Supports multiple EBS and multiple WAL<br/></td>
<td colspan="1" rowspan="1">❌<br/></td>
<td colspan="1" rowspan="1">✅<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1">Supports single cluster multi-Bucket read and write<br/></td>
<td colspan="1" rowspan="1">❌<br/></td>
<td colspan="1" rowspan="1">✅<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1">Multi-metric interactive elasticity<br/></td>
<td colspan="1" rowspan="1">❌<br/></td>
<td colspan="1" rowspan="1">✅ Supports multi-metric interactive elasticity for CPU, memory, and network throughput, with stronger adaptability to <strong>complex stress scenarios</strong><br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1">Scheduled elastic scaling<br/></td>
<td colspan="1" rowspan="1">❌<br/></td>
<td colspan="1" rowspan="1">✅ Ready-to-use out of the box<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1">Large-scale Spot Instances<br/></td>
<td colspan="1" rowspan="1">❌<br/>The risk of Spot reclamation needs to be addressed<br/></td>
<td colspan="1" rowspan="1">✅Out-of-the-box solution to tailor the proportion and scale of Spot instances based on business needs<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="2">GUI-Based Management<br/></td>
<td colspan="1" rowspan="1">Cluster reassignment tool<br/></td>
<td colspan="1" rowspan="1">❌<br/></td>
<td colspan="1" rowspan="1">✅ Provides managed smooth reassignment tools<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1">Web Console<br/></td>
<td colspan="1" rowspan="1">❌<br/></td>
<td colspan="1" rowspan="1">✅ Offers an out-of-the-box console<br/><ul><li>One-click cluster scaling and configuration changes</li><li>Version management, supports upgrades and rollbacks</li><li>CRUDL management for topics, groups, and clusters</li><li>Status queries, including stack buildup and traffic hotspot distribution</li></ul></td>
</tr>

<tr>
<td colspan="1" rowspan="6">Observable<br/></td>
<td colspan="1" rowspan="1">JMX Metrics<br/></td>
<td colspan="1" rowspan="1">✅<br/></td>
<td colspan="1" rowspan="1">✅<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1">Prometheus<br/></td>
<td colspan="1" rowspan="1">❌<br/></td>
<td colspan="1" rowspan="1">✅ Provides custom metrics store dump functionality<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1">OTLP integration<br/></td>
<td colspan="1" rowspan="1">❌<br/></td>
<td colspan="1" rowspan="1">✅<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1">Grafana Dashboard<br/></td>
<td colspan="1" rowspan="1">❌<br/></td>
<td colspan="1" rowspan="1">✅ Provides out-of-the-box visualization dashboard<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1">Monitoring and Alerts<br/></td>
<td colspan="1" rowspan="1">❌<br/></td>
<td colspan="1" rowspan="1">✅ Provides out-of-the-box monitoring and alert templates, simplifying configuration<br/><ul><li>Operations anomaly alerts</li><li>Accumulation alerts, etc.</li></ul></td>
</tr>

<tr>
<td colspan="1" rowspan="1">Audit Logs<br/></td>
<td colspan="1" rowspan="1">❌<br/></td>
<td colspan="1" rowspan="1">✅ Provides out-of-the-box event auditing features (based on AWS S3 bucket)<br/><ul><li>Operations events</li><li>Self-balancing events</li><li>Exception events</li></ul></td>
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
<td colspan="1" rowspan="1">Cluster management REST APIs<br/></td>
<td colspan="1" rowspan="1">❌<br/></td>
<td colspan="1" rowspan="1">✅<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="9">Supported Cloud providers<br/></td>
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
<td colspan="1" rowspan="4">Supported Storage Stack<br/></td>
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
<td colspan="1" rowspan="3">Software Artifacts<br/></td>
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
<td colspan="1" rowspan="1">Community Support<br/></td>
<td colspan="1" rowspan="1">Enterprise Ticket Service<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1">Expert Key Support<br/></td>
<td colspan="1" rowspan="1">❌<br/></td>
<td colspan="1" rowspan="1"><ul><li>Product Integration Consultation</li><li>Business Architecture Consultation</li><li>Cluster Risk Assessment</li><li>Key Business Window Support</li></ul></td>
</tr>

</tbody>

</table>

## Related Content

[Software Artifact▸](https://www.automq.com/docs/automq/releases/software-artifact)




