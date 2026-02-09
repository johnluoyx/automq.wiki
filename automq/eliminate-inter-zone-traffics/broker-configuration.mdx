---
title: "Broker Configuration"
description: "Optimize AutoMQ's inter-zone routing and rack configurations to minimize costs and enhance performance. Benefit from cloud-native scalability and 100% Kafka compatibility."
---
## Enable Inter-Zone Routing

In clouds that charge fees for Inter-Zone traffic (such as AWS), configure `automq.zonerouter.channels` to enable Inter-Zone routing functionality. Once this feature is enabled, clients will connect only to AutoMQ nodes within the same zone for Produce and Consume operations. For example, in the diagram below, assume that a client in AZ2 wants to consume a partition located in AZ1:

- For Producers: AutoMQ in AZ2 will act as a proxy node for AutoMQ in AZ1, forwarding the Produce request via the Rack-Aware Router to AutoMQ in AZ1.

- For Consumers: AutoMQ in AZ2 will directly read the already written data from S3 and return it to the client.



<img src="/automq/eliminate-inter-zone-traffics/broker-configuration/1.png" />


 The format for configuring `automq.zonerouter.channels` is as follows:

```properties
automq.zonerouter.channels=0@s3://$bucket?region=$region[&endpoint=$endpoint][&pathStyle=$enablePathStyle][&authType=$authType][&accessKey=$accessKey][&secretKey=$secretKey][&batchInterval=250][&maxBytesInBatch=8388608]
```

Configuration consists of two parts:

- Channel connection details: ``` $bucket?region=$region[&endpoint=$endpoint][&pathStyle=$enablePathStyle][&authType=$authType][&accessKey=$accessKey][&secretKey=$secretKey] ```bash
- Channel Batching Settings: By default, the Proxy node batches Produce requests every 250ms (
``` batchInterval=250 ```) or when 8MiB (``` maxBytesInBatch=8388608 ```) of data is accumulated, routing them to the Main node. Increasing the configured value reduces the cost of S3 API calls but increases Inter-Zone write latency. Conversely, setting a smaller value increases S3 API call costs but decreases Inter-Zone write latency.

## Configuration Mapping Rules to Identify the Originating CIDR of the Client in the Rack

Due to the limitations of the Kafka protocol, the server cannot detect the specific rack a client belongs to. To address this issue and prevent cross-availability zone production and consumption, AutoMQ offers [Client Configuration▸](/automq/eliminate-inter-zone-traffics/client-configuration) as well as server-based rack configuration options. This section introduces a server-based dynamic configuration method, ``` automq.zone.cidr.blocks ```.

<Tip>

In a cloud environment, racks are typically defined by [ZoneId](https://docs.aws.amazon.com/ram/latest/userguide/working-with-az-ids.html). The concepts of rack and zone mentioned later can be used interchangeably.

</Tip>


 The configuration format for `automq.zone.cidr.blocks` is as follows:

```

# Ex. use1-az1@10.0.0.0/19,10.0.32.0/19<>use1-az2@10.0.64.0/19<>use1-az3@10.0.96.0/19

$zone1@$CIDRBlock1,$CIDRBlock2<>$zone2@$CIDRBlock3<>$zone3@$CIDRBlock4,$CIDRBlock5

```

- Configurations for different zones are separated by `< >`.

- Each zone's configuration starts with the zone identifier, followed by `@` as a delimiter, and then the current zone's CIDR list. CIDRs in the list are separated by `,`.

This configuration can be dynamically changed using `kafka-config.sh`. A sample command is as follows:

```bash
./bin/kafka-configs.sh --broker-defaults --add-config automq.zone.cidr.blocks=$config_value --alter  --bootstrap-server $bootstrap_server
```

AutoMQ determines the Zone each Client belongs to by matching the Client's IP address with CIDR. The server-side configuration ```automq.zone.cidr.blocks``` is ideal for situations where:

- The Zones where Clients reside have distinct CIDR ranges.

- Computational engines such as Flink, Spark, Presto, etc., face challenges in setting different Client configurations based on the Zone handling the load.

If both server-side and client-side configurations are set, the priority order is: ```client.id```  \>  ```automq.zone.cidr.blocks```  \> Consumer ```client.rack```.






