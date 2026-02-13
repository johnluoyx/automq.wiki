







AutoMQ is a next-generation Apache Kafka® distribution redesigned based on cloud-native concepts. It is compatible with the Apache Kafka® protocol and features. This article provides a detailed overview of the compatibility of different AutoMQ versions.



## Apache Kafka® Compatibility Overview

In terms of technical architecture, AutoMQ reuses the compute layer code of Apache Kafka® and only replaces minimal components at the storage layer. This ensures complete compatibility with relevant versions of Apache Kafka®. Applications based on Apache Kafka® can be seamlessly replaced with AutoMQ.

During the compatibility verification phase, AutoMQ used Apache Kafka® test case projects and successfully passed the relevant version tests. The specific data is as follows:

<table>
  
<thead><tr>
<th colspan="1" rowspan="1"><strong>Apache Kafka® Test Module</strong><br/></th>
<th colspan="1" rowspan="1"><strong>Passed Test Cases</strong><br/></th>
<th colspan="1" rowspan="1"><strong>Total Test Cases</strong><br/></th>
<th colspan="1" rowspan="1"><strong>Failed Test Cases</strong><br/></th>
<th colspan="1" rowspan="1"><strong>Reason for Failure</strong><br/></th>
</tr></thead>
<tbody>

<tr>
<td colspan="1" rowspan="1">sanity_check<br/></td>
<td colspan="1" rowspan="1">41<br/></td>
<td colspan="1" rowspan="1">48<br/></td>
<td colspan="1" rowspan="1">7<br/></td>
<td colspan="1" rowspan="7">Failure cases only apply to Zookeeper mode. Since AutoMQ runs in KRaft mode, these cases can be ignored.<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1">client<br/></td>
<td colspan="1" rowspan="1">37<br/></td>
<td colspan="1" rowspan="1">86<br/></td>
<td colspan="1" rowspan="1">49<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1">tools<br/></td>
<td colspan="1" rowspan="1">8<br/></td>
<td colspan="1" rowspan="1">9<br/></td>
<td colspan="1" rowspan="1">1<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1">benchmark<br/></td>
<td colspan="1" rowspan="1">58<br/></td>
<td colspan="1" rowspan="1">120<br/></td>
<td colspan="1" rowspan="1">62<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1">core<br/></td>
<td colspan="1" rowspan="1">95<br/></td>
<td colspan="1" rowspan="1">348<br/></td>
<td colspan="1" rowspan="1">253<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1">connect & streams<br/></td>
<td colspan="1" rowspan="1">100<br/></td>
<td colspan="1" rowspan="1">291<br/></td>
<td colspan="1" rowspan="1">191<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1">Total<br/></td>
<td colspan="1" rowspan="1">339<br/></td>
<td colspan="1" rowspan="1">902<br/></td>
<td colspan="1" rowspan="1">563<br/></td>
</tr>

</tbody>

</table>

The compatibility relationship between AutoMQ and Apache Kafka is as follows:

<table>
  
<thead><tr>
<th colspan="1" rowspan="1"><strong>AutoMQ</strong><br/></th>
<th colspan="1" rowspan="1"><strong> Apache Kafka Server</strong><br/></th>
<th colspan="1" rowspan="1"><strong> Kafka Client</strong><br/></th>
<th colspan="1" rowspan="1"><strong> Kafka Connector</strong><br/></th>
<th colspan="1" rowspan="1"><strong> HTTP Proxy</strong><br/></th>
</tr></thead>
<tbody>

<tr>
<td colspan="1" rowspan="1">v1.1.x (Upcoming release)<br/></td>
<td colspan="1" rowspan="1"><ul><li>Adapted: v3.7.x</li><li>Backward compatible: v0.9.x to v3.7.x</li></ul></td>
<td colspan="1" rowspan="1"><ul><li>Compatible: v0.9.x to v3.7.x</li></ul></td>
<td colspan="1" rowspan="2">Compatible<br/></td>
<td colspan="1" rowspan="2">Compatibility<br/></td>
</tr>

<tr>
<td colspan="1" rowspan="1">v1.0.x<br/></td>
<td colspan="1" rowspan="1"><ul><li>Adaptation: v3.4.x</li><li>Backward Compatibility: v0.9.x–v3.4.x</li></ul></td>
<td colspan="1" rowspan="1"><ul><li>Compatibility: v0.9.x–v3.4.x</li></ul></td>
</tr>

</tbody>

</table>

AutoMQ versions align directly with Apache Kafka versions, ensuring each AutoMQ version is compatible with Kafka Client, Connector, Proxy, and other components within the Apache Kafka ecosystem.


AutoMQ employs a micro-layer storage replacement method to adapt to Apache Kafka, enabling rapid updates to new community versions and supporting the latest Apache Kafka version updates as quickly as within T+1 month.






