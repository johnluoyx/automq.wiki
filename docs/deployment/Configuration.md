







This article aims to explain the configuration parameters involved in the deployment of AutoMQ, including definitions, descriptions, setting ranges, and specifications, to assist developers in making necessary custom adjustments in a production environment.



AutoMQ is a storage-compute separated version of Apache Kafka®, so it supports all parameters of Apache Kafka® except for multi-replica storage. These parameters are not listed in this document; please refer to the [official configuration documentation](https://kafka.apache.org/documentation/#brokerconfigs).

## Public Configuration

### Elasticstream.enable


| List Item<br/> | Description<br/> |
| - | - |
| Configuration Description<br/> | Whether to start AutoMQ, this parameter must be set to true.<br/> |
| Value Type<br/> | boolean<br/> |
| Default Value<br/> | false<br/> |
| Legal Input Range<br/> | N/A<br/> |
| Importance Level<br/> | High, requires careful configuration<br/> |

### S3.endpoint


| List Item<br/> | Description<br/> |
| - | - |
| Configuration Description<br/> | The access point address for object storage. For example: https://s3.{region}.amazonaws.com.<br/> |
| Value Type<br/> | string<br/> |
| Default Value<br/> | null<br/> |
| Valid Input Range<br/> | N/A<br/> |
| Importance Level<br/> | High, requires careful configuration<br/> |

### S3.region


| List Item<br/> | Description<br/> |
| - | - |
| Configuration Description<br/> | Identifier for the region of the object storage service, refer to the documentation of cloud providers such as us-east-1.<br/> |
| Value Type<br/> | string<br/> |
| Default Value<br/> | null<br/> |
| Legal Input Range<br/> | N/A<br/> |
| Importance Level<br/> | High, requires careful configuration<br/> |

### S3.bucket


| List Item<br/> | Description<br/> |
| - | - |
| Configuration Description<br/> | Object storage bucket used for storing messages.<br/> |
| Value Type<br/> | string<br/> |
| Default Value<br/> | null<br/> |
| Valid Input Range<br/> | N/A<br/> |
| Importance Level<br/> | High, configure with caution<br/> |

### S3.path.style


| List Item<br/> | Description<br/> |
| - | - |
| Configuration Description<br/> | Whether to enable object storage path format. Must be set to true when using MinIO as the storage service.<br/> |
| Value Type<br/> | boolean<br/> |
| Default Value<br/> | false<br/> |
| Valid Input Range<br/> | N/A<br/> |
| Importance Level<br/> | High, configure with caution<br/> |

## S3Stream Configuration

### S3.wal.path


| Item<br/> | Description<br/> |
| - | - |
| Configuration Description<br/> | The mount path for block storage devices used to store local WAL, such as /dev/xxx or other paths.<br/> |
| Value Type<br/> | string<br/> |
| Default Value<br/> | null<br/> |
| Valid Input Range<br/> | N/A<br/> |
| Importance Level<br/> | High, configure with caution<br/> |

### S3.wal.capacity


| List Item<br/> | Description<br/> |
| - | - |
| Configuration Description<br/> | The size of AutoMQ's local WAL (Write-Ahead Logging). This configuration determines the maximum amount of data that can be written to the buffer before being uploaded to object storage. Larger capacity can tolerate more write jitter in the object storage.<br/> |
| Value Type<br/> | long, in bytes<br/> |
| Default Value<br/> | 2147483648<br/> |
| Legal Input Range<br/> | \[10485760, ...\]<br/> |
| Importance Level<br/> | Low, set relatively loosely<br/> |

### S3.wal.cache.size


| List Item<br/> | Description<br/> |
| - | - |
| Configuration Description<br/> | The WAL (Write-Ahead Logging) cache is a FIFO (First-In-First-Out) queue containing data that has not yet been uploaded to object storage, as well as data that has been uploaded but not yet evicted from the cache. When the cache data that has not yet been uploaded fills the entire capacity, storage will apply backpressure on subsequent requests until the data upload is completed. By default, it sets a reasonable value based on memory.<br/> |
| Value Type<br/> | long, in bytes<br/> |
| Default Value<br/> | -1, automatically set to an appropriate value by the program<br/> |
| Valid Input Range<br/> | \[1, ...\]<br/> |
| Importance Level<br/> | Low, with a relatively wide range<br/> |

### S3.wal.iops


| List Item<br/> | Description<br/> |
| - | - |
| Configuration Description<br/> | When data is written to the WAL, it is batched and then periodically persisted to the WAL disk. This configuration determines the frequency at which data is written to the WAL. Higher configuration values result in more writes per second and reduced latency. However, since the IOPS performance of different block storage devices varies, setting this value above the device's IOPS limit may lead to increased latency due to queuing.<br/> |
| Value Type<br/> | int, in IOPS<br/> |
| Default Value<br/> | 3000<br/> |
| Valid Input Range<br/> | \[1, ...\]<br/> |
| Importance Level<br/> | High, it is recommended to set it to the actual available IOPS value of the WAL disk<br/> |

### S3.wal.upload.threshold


| List Item<br/> | Description<br/> |
| - | - |
| Configuration Description<br/> | The threshold that triggers the WAL to upload to object storage. The configuration value needs to be less than s3.wal.cache.size. The larger the configuration value, the higher the data aggregation, and the lower the metadata storage cost. By default, it will set a reasonable value based on the memory.<br/> |
| Value Type<br/> | long, in bytes<br/> |
| Default Value<br/> | -1, the program automatically sets an appropriate parameter value<br/> |
| Valid Input Range<br/> | \[1, ...\]<br/> |
| Importance Level<br/> | Low, set relatively loosely<br/> |

### S3.block.cache.size


| List Item | Description |
| - | - |
| Configuration Description | s3.block.cache.size specifies the size of the block cache. The block cache is used to cache cold data read from object storage. It is recommended to set this configuration to greater than 4MB \* the number of concurrent cold reads per partition to achieve better cold read performance. By default, it will set a reasonable value based on memory. |
| Value Type | long, in bytes |
| Default Value | -1, automatically set by the program to an appropriate value |
| Valid Input Range | \[1, ...\] |
| Importance Level | Low, with a relatively broad setting |

### S3.stream.object.compaction.interval.minutes


| List Item | Description |
| - | - |
| Configuration Description | The interval period for stream object compaction. The larger the interval, the lower the cost of API calls, but it increases the scale of metadata storage. |
| Value Type<br/> | int, in minutes<br/> |
| Default Value<br/> | 30<br/> |
| Valid Input Range<br/> | \[1, ...\]<br/> |
| Importance Level<br/> | Low, set relatively broadly<br/> |

### S3.stream.object.compaction.max.size.bytes


| List Item<br/> | Description<br/> |
| - | - |
| Configuration Description<br/> | Stream object compaction allows the maximum size of synthesized objects. The larger this value, the higher the cost of API calls, but the smaller the scale of metadata storage.<br/> |
| Value Type<br/> | long, in bytes<br/> |
| Default Value<br/> | 1073741824<br/> |
| Legal Input Range<br/> | \[1, ...\]<br/> |
| Importance Level<br/> | Low, with relatively broad settings<br/> |

### S3.stream.set.object.compaction.interval.minutes


| List Item<br/> | Description<br/> |
| - | - |
| Configuration Description<br/> | Sets the interval for stream object compaction. The smaller this value, the smaller the scale of metadata storage, and the sooner the data becomes compact. However, the number of compactions that the resulting stream object undergoes will increase.<br/> |
| Value Type<br/> | int, in minutes<br/> |
| Default Value<br/> | 20<br/> |
| Legal Input Range<br/> | \[1, ...\]<br/> |
| Importance Level<br/> | Low, with relatively broad settings<br/> |

### S3.stream.set.object.compaction.cache.size


| List Item | Description |
| - | - |
| Configuration Description | The amount of memory available during the stream object compaction process. The larger this value, the lower the cost of API calls. |
| Value Type | long, in bytes |
| Default Value | 209715200 |
| Valid Input Range | \[1048576, ...\] |
| Importance Level | Low, with a relatively broad setting |

### S3.stream.set.object.compaction.stream.split.size


| List Item | Description |
| - | - |
| Configuration Description | During the Stream object compaction process, if the amount of data in a single Stream exceeds this threshold, the Stream's data will be directly split and written into a single Stream object. The smaller this value, the earlier the data will be split from the Stream set object, reducing the cost of subsequent API calls for Stream object compaction, but increasing the cost of split API calls. |
| Value Type<br/> | long, in bytes<br/> |
| Default Value<br/> | 8388608<br/> |
| Valid Input Range<br/> | \[1, ...\]<br/> |
| Importance Level<br/> | Low, set relatively lenient<br/> |

### S3.stream.set.object.compaction.max.num


| List Item<br/> | Description<br/> |
| - | - |
| Configuration Description<br/> | The maximum number of stream set objects that can be compressed at one time.<br/> |
| Value Type<br/> | int<br/> |
| Default Value<br/> | 500<br/> |
| Valid Input Range<br/> | \[1, ...\]<br/> |
| Importance Level<br/> | Low, set relatively wide<br/> |

### S3.network.baseline.bandwidth


| List Item<br/> | Description<br/> |
| - | - |
| Configuration Description<br/> | The total available bandwidth for object storage requests. This is used to prevent stream set object compaction and catch-up reads from occupying normal read and write traffic. Production and consumption will also consume ingress and egress traffic respectively.<br/>For example, if this value is set to 100MB/s and the normal read and write traffic is 80MB/s, then the available bandwidth for stream set object compaction is 20MB/s.<br/> |
| Value Type<br/> | long, in bytes per second (byte/s)<br/> |
| Default Value<br/> | 104857600<br/> |
| Valid Input Range<br/> | \[1, ...\]<br/> |
| Importance Level<br/> | Low, set relatively wide<br/> |

### S3.stream.allocator.policy


| List Item<br/> | Description<br/> |
| - | - |
| Configuration Description<br/> | S3Stream memory allocator policy. Please note that when configured to use DIRECT memory, you need to adjust the heap size (e.g., -Xmx) and the direct memory size (e.g., -XX:MaxDirectMemorySize) in the virtual machine options. You can set these through the environment variable KAFKA_HEAP_OPTS.<br/> |
| Value Type<br/> | string<br/> |
| Default Value<br/> | POOLED_HEAP<br/> |
| Legal Input Range<br/> | POOLED_HEAP, POOLED_DIRECT<br/> |
| Importance Level<br/> | Low, with relatively wide settings<br/> |

### S3.telemetry.metrics.enable


| List Item<br/> | Description<br/> |
| - | - |
| Configuration Description<br/> | Whether to enable the OTel metrics exporter.<br/> |
| Value Type<br/> | boolean<br/> |
| Default Value<br/> | true<br/> |
| Valid Input Range<br/> | true, false<br/> |
| Importance Level<br/> | Low, set relatively lenient<br/> |

### S3.telemetry.metrics.level


| List Item<br/> | Description<br/> |
| - | - |
| Configuration Description<br/> | Sets the level of Metrics recording.<br/>The "INFO" level includes metrics that most users should care about, such as throughput and latency of common stream operations. The "DEBUG" level includes detailed metrics helpful for diagnostics, such as latencies at different stages of writing to the underlying block device.<br/> |
| Value Type<br/> | string<br/> |
| Default Value<br/> | INFO<br/> |
| Valid Input Range<br/> | INFO, DEBUG<br/> |
| Importance Level<br/> | Low, relatively loose settings<br/> |

### S3.telemetry.metrics.exporter.type


| List Item<br/> | Description<br/> |
| - | - |
| Configuration Description<br/> | Metrics exporter type list:<br/><ul><li>The "otlp" type will use the OTLP protocol to export metrics to backend services.</li><li>The "prometheus" type will start a built-in HTTP server that allows the Prometheus backend to scrape metrics from it.</li></ul> |
| Value Type<br/> | list<br/> |
| Default Value<br/> | null<br/> |
| Valid Input Range<br/> | otlp, prometheus<br/> |
| Importance Level<br/> | Low, relatively loose settings<br/> |

### S3.telemetry.exporter.report.interval.ms


| Item<br/> | Description<br/> |
| - | - |
| Configuration Description<br/> | Set the time interval for exporting metrics.<br/> |
| Value Type<br/> | int, in milliseconds<br/> |
| Default Value<br/> | 30000<br/> |
| Valid Input Range<br/> | N/A<br/> |
| Importance Level<br/> | Low, relatively flexible setting<br/> |

### S3.telemetry.exporter.otlp.protocol


| Item<br/> | Description<br/> |
| - | - |
| Configuration Description<br/> | The transport protocol used by the OTLP exporter.<br/> |
| Value Type<br/> | string<br/> |
| Default Value<br/> | grpc<br/> |
| Valid Input Range<br/> | grpc, http<br/> |
| Importance Level<br/> | Low, set relatively broadly<br/> |

### S3.telemetry.exporter.otlp.endpoint


| List Item<br/> | Description<br/> |
| - | - |
| Configuration Description<br/> | The address exposed by the backend service when using the OTLP Exporter.<br/> |
| Value Type<br/> | string<br/> |
| Default Value<br/> | null<br/> |
| Legal Input Range<br/> | N/A<br/> |
| Importance Level<br/> | Low, set relatively lenient<br/> |

### S3.telemetry.exporter.otlp.compression.enable


| List Item<br/> | Description<br/> |
| - | - |
| Configuration Description<br/> | Whether the OTLP exporter enables data compression. If enabled, OTLP will use the gzip compression algorithm to compress Metrics.<br/> |
| Value Type<br/> | boolean<br/> |
| Default Value<br/> | false<br/> |
| Legal Input Range<br/> | true, false<br/> |
| Importance Level<br/> | Low, set relatively lenient<br/> |

### S3.metrics.exporter.prom.host


| List Item<br/> | Description<br/> |
| - | - |
| Configuration Description<br/> | The built-in Prometheus HTTP server address for exposing OTel Metrics.<br/> |
| Value Type<br/> | string<br/> |
| Default Value<br/> | null<br/> |
| Valid Input Range<br/> | N/A<br/> |
| Importance Level<br/> | Low, set relatively loosely<br/> |

### S3.metrics.exporter.prom.port


| List Item<br/> | Description<br/> |
| - | - |
| Configuration Description<br/> | The built-in Prometheus HTTP server port for exposing OTel Metrics.<br/> |
| Value Type<br/> | int<br/> |
| Default Value<br/> | 0<br/> |
| Valid Input Range<br/> | N/A<br/> |
| Importance<br/> | Low, set relatively broad<br/> |

## Continuous Self-balancing Configuration

### Metric.reporters


| List Item<br/> | Description<br/> |
| - | - |
| Configuration Description<br/> | A list of classes for metrics reporters. Implementing the org.apache.kafka.common.metrics.MetricsReporter interface allows for dynamic loading of new metrics. JmxReporter is always included to register JMX statistics. To enable auto-balancing, metric.reporters must include kafka.autobalancer.metricsreporter.AutoBalancerMetricsReporter.<br/> |
| Value Type<br/> | list<br/> |
| Default Value<br/> | ""<br/> |
| Valid Input Range<br/> | N/A<br/> |
| Importance<br/> | Low, set relatively loosely<br/> |

### Autobalancer.reporter.metrics.reporting.interval.ms


| List Item<br/> | Description<br/> |
| - | - |
| Configuration Description<br/> | The interval for Metrics Reporter to report data.<br/> |
| Value Type<br/> | long, in milliseconds<br/> |
| Default Value<br/> | 10000<br/> |
| Valid Input Range<br/> | \[1000, ...\]<br/> |
| Importance Level<br/> | High, requires careful configuration<br/> |

### Autobalancer.controller.enable


| List Item<br/> | Description<br/> |
| - | - |
| Configuration Description<br/> | Enable or disable self-balancing.<br/> |
| Value Type<br/> | boolean<br/> |
| Default Value<br/> | false<br/> |
| Valid Input Range<br/> | N/A<br/> |
| Importance Level<br/> | High, requires careful configuration<br/> |

### Autobalancer.controller.anomaly.detect.interval.ms


| List Item<br/> | Description<br/> |
| - | - |
| Configuration Description<br/> | The controller checks for the need to perform data self-balancing at minimum intervals. The actual time of the next self-balancing also depends on the number of partitions that have been reassigned. Reducing the minimum check interval can increase the sensitivity of data reassignment. This value should be greater than the broker metrics reporting interval to prevent the controller from missing recent reassignment results.<br/> |
| Value Type<br/> | long, in milliseconds<br/> |
| Default Value<br/> | 60000<br/> |
| Valid Input Range<br/> | \[1, ...\]<br/> |
| Importance Level<br/> | High, should be configured with caution<br/> |

### Autobalancer.controller.metrics.delay.ms


| List Item<br/> | Description<br/> |
| - | - |
| Configuration Description<br/> | When the controller performs load balancing, if the latest metrics delay of the broker exceeds the configured value, the broker will be excluded due to its lag in synchronization status. This configuration should not be less than the broker metrics reporting interval.<br/> |
| Value Type<br/> | long, in milliseconds<br/> |
| Default Value<br/> | 60000<br/> |
| Legal Input Range<br/> | \[1, ...\]<br/> |
| Importance<br/> | High, requires careful configuration<br/> |

### Autobalancer.controller.goals


| List Item<br/> | Description<br/> |
| - | - |
| Configuration Description<br/> | Goal settings for self-balancing optimization.<br/> |
| Value Type<br/> | list<br/> |
| Default Value<br/> | kafka.autobalancer.goals.NetworkInUsageDistributionGoal,kafka.autobalancer.goals.NetworkOutUsageDistributionGoal<br/> |
| Legal Input Range<br/> | N/A<br/> |
| Importance Level<br/> | High, requires careful configuration<br/> |

### Autobalancer.controller.network.in.usage.distribution.detect.threshold


| Item<br/> | Description<br/> |
| - | - |
| Configuration Description<br/> | The detection threshold for NetworkInUsageDistributionGoal. If a broker's write bandwidth is below this configuration value, then this broker will not be actively reassigned during self-balancing.<br/> |
| Value Type<br/> | long, in the unit of byte/s<br/> |
| Default Value<br/> | 1048576<br/> |
| Valid Input Range<br/> | \[1, ...\]<br/> |
| Importance Level<br/> | High, requires careful configuration<br/> |

### Autobalancer.controller.network.out.usage.distribution.detect.threshold


| Item<br/> | Description<br/> |
| - | - |
| Configuration Description<br/> | Detection threshold for NetworkOutUsageDistributionGoal. If a broker's read bandwidth is below this value, it will not be proactively rebalanced.<br/> |
| Value Type<br/> | long, measured in byte/s<br/> |
| Default Value<br/> | 1048576<br/> |
| Valid Input Range<br/> | \[1, ...\]<br/> |
| Importance Level<br/> | High, configure with caution<br/> |

### Autobalancer.controller.network.in.distribution.detect.avg.deviation


| List Item<br/> | Description<br/> |
| - | - |
| Configuration Description<br/> | This configuration defines the acceptable deviation range for average write bandwidth. The default value is 0.2, which means the expected network traffic range will be \[0.8 \* loadAvg, 1.2 \* loadAvg\].<br/> |
| Value Type<br/> | double<br/> |
| Default Value<br/> | 0.2<br/> |
| Valid Input Range<br/> | N/A<br/> |
| Importance Level<br/> | High, requires cautious configuration<br/> |

### Autobalancer.controller.network.out.distribution.detect.avg.deviation


| List Item<br/> | Description<br/> |
| - | - |
| Configuration Description<br/> | This configuration defines the acceptable deviation range for average read bandwidth. The default value is 0.2, which means the expected network traffic range will be \[0.8 \* loadAvg, 1.2 \* loadAvg\].<br/> |
| Value Type<br/> | double<br/> |
| Default Value<br/> | 0.2<br/> |
| Valid Input Range<br/> | N/A<br/> |
| Importance Level<br/> | High, requires careful configuration<br/> |

### Autobalancer.controller.exclude.topics


| Item<br/> | Description<br/> |
| - | - |
| Configuration Description<br/> | List of Topics to be excluded from self-balancing.<br/> |
| Value Type<br/> | list<br/> |
| Default Value<br/> | ""<br/> |
| Valid Input Range<br/> | N/A<br/> |
| Importance Level<br/> | High, requires careful configuration<br/> |

### Autobalancer.controller.exclude.broker.ids


| Item<br/> | Description<br/> |
| - | - |
| Configuration Description<br/> | List of Broker Ids to exclude from self-balancing.<br/> |
| Value Type<br/> | list<br/> |
| Default Value<br/> | ""<br/> |
| Valid Input Range<br/> | N/A<br/> |
| Importance Level<br/> | High, requires careful configuration<br/> |




