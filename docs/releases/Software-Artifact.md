







AutoMQ is a cloud-native Kafka distribution fully developed in Java, supporting most Java platforms. For optimal performance, it is recommended to deploy on a Linux operating system, preferably with amd64 or arm64 architecture. For more deployment guidance, refer to [Cluster Deployment on Linux▸](https://www.automq.com/docs/automq/getting-started/cluster-deployment-on-linux).

## Versioning

AutoMQ follows the semantic versioning specification, with a format of {major version}.{minor version}.{patch version}, where 

- major version increments for significant upgrades or breaking changes

- minor version increments for new features that maintain backward compatibility

- patch version increments for bug fixes.

Each AutoMQ version is compatible with specific versions of Apache Kafka. Refer to the [release notes](https://github.com/AutoMQ/automq/releases) for historical versions and detailed version mappings to choose the appropriate AutoMQ version.

## Software Artifacts

### Community Edition

Referencing [Licensing▸](https://www.automq.com/docs/automq/what-is-automq/licensing), developers can deploy a cluster based on the AutoMQ Community Edition, which is free and open-sourced. You can find the source code for the AutoMQ Community Edition in the [GitHub repository](https://github.com/AutoMQ/automq).



<table>
  
<thead><tr>
<th colspan="1" rowspan="1">AutoMQ Version<br/></th>
<th colspan="1" rowspan="1">Apache Kafka Version<br/></th>
<th colspan="1" rowspan="1">Download Link<br/></th>
<th colspan="1" rowspan="1">Version Description<br/></th>
</tr></thead>
<tbody>

<tr>
<td colspan="1" rowspan="1"><a href="https://github.com/AutoMQ/automq/releases/tag/1.3.1">1.3.1</a><br/></td>
<td colspan="1" rowspan="2"><a href="https://github.com/apache/kafka/tree/3.9.0">3.9.0</a><br/></td>
<td colspan="1" rowspan="1"><a href="https://github.com/AutoMQ/automq/releases/download/1.3.1/automq-1.3.1_kafka-3.9.0.tgz">Download</a><br/></td>
<td colspan="1" rowspan="1"><strong>Recommended Version</strong>, Community Supported<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1"><a href="https://github.com/AutoMQ/automq/releases/tag/1.3.0">1.3.0</a><br/></td>
<td colspan="1" rowspan="1"><a href="https://github.com/AutoMQ/automq/releases/download/1.3.0/automq-1.3.0_kafka-3.9.0.tgz">Download</a><br/></td>
<td colspan="1" rowspan="1"><strong>Community support, recommended to upgrade to the advisable version</strong><br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1"><a href="https://github.com/AutoMQ/automq/releases/tag/1.2.1">1.2.1</a><br/></td>
<td colspan="1" rowspan="2"><a href="https://github.com/apache/kafka/tree/3.8.0">3.8.0</a><br/></td>
<td colspan="1" rowspan="1"><a href="https://github.com/AutoMQ/automq/releases/download/1.2.1/automq-1.2.1_kafka-3.8.0.tgz">Download</a><br/></td>
<td colspan="1" rowspan="1"><strong>Recommended Version</strong>, Community Supported<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1"><a href="https://github.com/AutoMQ/automq/releases/tag/1.2.0">1.2.0</a><br/></td>
<td colspan="1" rowspan="1"><a href="https://github.com/AutoMQ/automq/releases/download/1.2.0/automq-1.2.0_kafka-3.8.0.tgz">Download</a><br/></td>
<td colspan="1" rowspan="1">Community Supported, Upgrade to Recommended Version Suggested<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1"><a href="https://github.com/AutoMQ/automq/releases/tag/1.1.3">1.1.3</a><br/></td>
<td colspan="1" rowspan="4"><a href="https://github.com/apache/kafka/tree/3.7.0">3.7.0</a><br/></td>
<td colspan="1" rowspan="1"><a href="https://github.com/AutoMQ/automq/releases/download/1.1.3/automq-1.1.3_kafka-3.7.0.tgz">Download</a><br/></td>
<td colspan="1" rowspan="1"><strong>Recommended Version</strong>, Community Supported<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1"><a href="https://github.com/AutoMQ/automq/releases/tag/1.1.2">1.1.2</a><br/></td>
<td colspan="1" rowspan="1">Not Recommended<br/></td>
<td colspan="1" rowspan="1">Community Supported, Upgrade to Recommended Version Suggested<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1"><a href="https://github.com/AutoMQ/automq/releases/tag/1.1.1">1.1.1</a><br/></td>
<td colspan="1" rowspan="1">Not Recommended<br/></td>
<td colspan="1" rowspan="1">Community Supported, Upgrade to Recommended Version Suggested<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1"><a href="https://github.com/AutoMQ/automq/releases/tag/1.1.0">1.1.0</a><br/></td>
<td colspan="1" rowspan="1">Not Recommended<br/></td>
<td colspan="1" rowspan="1">Community Supported, Upgrade to Recommended Version Suggested<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1"><a href="https://github.com/AutoMQ/automq/releases/tag/1.0.5">1.0.5</a><br/></td>
<td colspan="1" rowspan="6"><a href="https://github.com/apache/kafka/tree/3.4.1">3.4.1</a><br/></td>
<td colspan="1" rowspan="1">Not Recommended<br/></td>
<td colspan="1" rowspan="1">No Longer Maintained<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1"><a href="https://github.com/AutoMQ/automq/releases/tag/1.0.4">1.0.4</a><br/></td>
<td colspan="1" rowspan="1">Not Recommended<br/></td>
<td colspan="1" rowspan="1">No Longer Maintained<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1">1.0.3<br/></td>
<td colspan="1" rowspan="1">Not Recommended<br/></td>
<td colspan="1" rowspan="1">No Longer Maintained<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1">1.0.2<br/></td>
<td colspan="1" rowspan="1">Not Recommended<br/></td>
<td colspan="1" rowspan="1">No Longer Maintained<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1">1.0.1<br/></td>
<td colspan="1" rowspan="1">Not Recommended<br/></td>
<td colspan="1" rowspan="1">No Longer Maintained<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1"><a href="https://github.com/AutoMQ/automq-for-kafka/releases/tag/1.0.0">1.0.0 </a><br/></td>
<td colspan="1" rowspan="1">Not Recommended<br/></td>
<td colspan="1" rowspan="1">No Longer Maintained<br/></td>
</tr>

</tbody>

</table>

AutoMQ provides binary packages as pure Java installations, requiring Java 17 or later to run. You can use the following download script to obtain and deploy the latest version. Java 17 can be downloaded via the following link: [Java 17 Download Link](https://www.oracle.com/java/technologies/javase-jdk17-downloads.html).

```

curl -O https://download.automq.com/community_edition/artifacts/automq-kafka-latest.tgz

```


You can use the following command to get the latest release version Docker image.

```

docker pull automqinc/automq:latest

```

For more historical versions, please visit [this link](https://hub.docker.com/r/automqinc/automq/tags).


### Business Edition

Referencing [Licensing▸](https://www.automq.com/docs/automq/what-is-automq/licensing), enterprise users can purchase the Business Edition provided by AutoMQ Inc., which includes technical support and maintenance services. If you need to evaluate or learn more about the Business Edition, [please fill out the form, and our product experts will contact you as soon as possible.](https://www.automq.com/contact)






