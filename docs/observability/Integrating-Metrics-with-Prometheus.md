







Prometheus is a widely adopted service for monitoring, alerting, and time series data storage. It facilitates the collection, storage, and querying of metrics. This article outlines how to integrate AutoMQ with Prometheus to achieve seamless metrics data collection and querying.


The feature of integrating metrics into Prometheus is only available in the Business Edition of AutoMQ. If you need to evaluate or learn more about the Business Edition, [please fill out the form, and our product experts will contact you shortly.](https://www.automq.com/contact)

For more information on the differences between the Community Edition and the Business Edition, please refer to [Licensing▸](https://www.automq.com/docs/automq/what-is-automq/licensing).



## Metrics Integration

AutoMQ uses the OpenTelemetry SDK to implement metrics collection and export. It supports the exposure of Apache Kafka business metrics and underlying storage-related metrics. Both types of metrics are uniformly converted and exposed using the OTLP format.

![](https://image.automq.com/wiki/docs/observability/integrating-metrics-with-prometheus/1.png)



For the above figure, first select an appropriate metrics export solution to export metrics data to Prometheus. There are three methods to export metrics data:

- Using OpenTelemetry Collector

- Using Prometheus OTLP Receiver

- Directly Pulling Metrics from the Server

## Option 1: Using OpenTelemetry Collector

1. Start the OpenTelemetry Collector and configure the Prometheus Exporter to collect and export metrics data.

```

exporters:
  prometheus:
    endpoint: $endpoint_for_promehteus

```

2. When starting the Prometheus service, make sure to add the following configuration.

```

scrape_configs:
  - job_name: $job_name
    scrape_interval: 5s
    honor_labels: true # DO NOT CHANGE THIS
    static_configs:
      - targets: ["$endpoint_for_prometheus"]

```

3. Configure AutoMQ to push metrics data to the Collector.

```

s3.telemetry.metrics.exporter.type=otlp
s3.telemetry.exporter.otlp.protocol=grpc
s3.telemetry.exporter.otlp.endpoint=http://${endpoint}:4317

# Or with Http Protocol
# S3.telemetry.exporter.otlp.protocol=http
# S3.telemetry.exporter.otlp.endpoint=http://${endpoint}:4318/v1/metrics

```

## Option 2: Using Prometheus OTLP Receiver

### **Integration into Self-Managed Open Source Prometheus**

According to Prometheus's [version requirements](https://prometheus.io/docs/prometheus/latest/querying/api/#otlp-receiver), the user's Prometheus service needs to meet the following conditions:

- Prometheus version must be at least 2.47.

- Prometheus needs to enable feature flags: --enable-feature=otlp-write-receiver. Refer to the command below for enabling it.

```

./prometheus --config.file=prometheus.yml --enable-feature=otlp-write-receiver

```


If the current self-hosted Prometheus service is based on the [VictoriaMetrics](https://github.com/VictoriaMetrics/VictoriaMetrics) Business Edition, ensure that the version of [VictoriaMetrics](https://github.com/VictoriaMetrics/VictoriaMetrics) is at least 1.92.0, and configure the [access points](https://docs.victoriametrics.com/single-server-victoriametrics/#sending-data-via-opentelemetry) according to the relevant documentation.



### **Integrate into Cloud Provider's Prometheus Service**

If users are using the commercial version provided by Public Cloud providers, it is recommended to consult the cloud provider's technical support. For instance, Alibaba Cloud's Prometheus service offers out-of-the-box support for the OT protocol. Refer to the [OT protocol reporting data documentation](https://help.aliyun.com/arms/prometheus-monitoring/instructions-for-using-the-reporting-address-of-opentelemetry-indicator?spm=a2c4g.11186623.0.i1).

After starting the Prometheus service, configure AutoMQ to push metrics to Prometheus:

```

s3.telemetry.metrics.exporter.type=otlp
s3.telemetry.exporter.otlp.protocol=http
s3.telemetry.exporter.otlp.endpoint=http://${endpoint}:9090/api/v1/otlp/v1/metrics

# Or Use with Aliyun Prometheus OpenTelemetry Endpoint
# S3.telemetry.exporter.otlp.endpoint=https://${endpoint}/api/v1/metrics

```

## Solution Three: Pull Metrics Directly from the Server

In this mode, AutoMQ acts as a Prometheus HTTP Server, and users can configure scrape tasks on the Prometheus backend service to fetch Prometheus metrics from specific endpoints. The configuration method is as follows:

```

s3.telemetry.metrics.exporter.type=prometheus
s3.metrics.exporter.prom.host=127.0.0.1
s3.metrics.exporter.prom.port=9090 

```

## Metrics Visualization Dashboard

AutoMQ provides preset Grafana dashboard templates ([link](https://github.com/AutoMQ/automq-for-kafka/tree/main/docker/telemetry/grafana/provisioning/dashboards)). After exporting metrics to Prometheus, import the Grafana dashboard templates and configure the Grafana data source to the corresponding Prometheus to start monitoring AutoMQ.

The preset Grafana dashboard templates offer metrics monitoring from different dimensions:

- **Cluster Overview:** Provides cluster-level monitoring information, including the number of nodes, data size, cluster traffic, and other metrics. It also offers overview metrics for Topic, Group, and Broker dimensions, with drill-down capabilities to view detailed monitoring information.

![](https://image.automq.com/wiki/docs/observability/integrating-metrics-with-prometheus/2.png)



- **Broker Metrics:** Offers monitoring data for Brokers, covering metrics such as the number of connections, number of partitions, node traffic, and node requests.

![](https://image.automq.com/wiki/docs/observability/integrating-metrics-with-prometheus/3.png)



- **Topic Metrics:** Provides metrics monitoring for Topics, including message throughput, total data volume, number of partitions, and consumption latency.

![](https://image.automq.com/wiki/docs/observability/integrating-metrics-with-prometheus/4.png)



- **Group Metrics:** Offers metrics monitoring for Groups, including consumption rate and consumption latency.

![](https://image.automq.com/wiki/docs/observability/integrating-metrics-with-prometheus/5.png)



- **Detailed Metrics:** Provides detailed implementation-level metrics monitoring, helping developers in troubleshooting or gaining an in-depth understanding of AutoMQ's operational mechanisms.

![](https://image.automq.com/wiki/docs/observability/integrating-metrics-with-prometheus/6.png)




