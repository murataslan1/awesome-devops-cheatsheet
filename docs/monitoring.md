# 📊 Monitoring & Observability

[← Back to Main](../README.md)

## Table of Contents
- [Prometheus & PromQL](#prometheus--promql)
- [OpenTelemetry](#opentelemetry)
- [Grafana](#grafana)
- [Alerting](#alerting)
- [Logging](#logging)

---

## Prometheus & PromQL

### Basic Queries

```promql
# Instant vector (current value)
http_requests_total

# Range vector (over time)
http_requests_total[5m]

# Filter by label
http_requests_total{status="200"}
http_requests_total{status=~"2.."}  # Regex match
http_requests_total{status!="500"}  # Not equal
```

### Rate & Increase

```promql
# Per-second rate (most common)
rate(http_requests_total[5m])

# Increase over time period
increase(http_requests_total[1h])

# For slow-moving counters
irate(http_requests_total[5m])
```

### Aggregations

```promql
# Sum across all instances
sum(rate(http_requests_total[5m]))

# Sum by label
sum(rate(http_requests_total[5m])) by (method)
sum(rate(http_requests_total[5m])) by (instance, method)

# Average
avg(rate(http_requests_total[5m])) by (method)

# Count instances
count(up == 1)

# Top 5
topk(5, sum(rate(http_requests_total[5m])) by (endpoint))
```

### Histograms & Percentiles

```promql
# 99th percentile latency
histogram_quantile(0.99,
  sum(rate(http_request_duration_seconds_bucket[5m])) by (le)
)

# 50th percentile (median) by endpoint
histogram_quantile(0.50,
  sum(rate(http_request_duration_seconds_bucket[5m])) by (le, endpoint)
)
```

### Common SLI Queries

```promql
# Request Rate (Throughput)
sum(rate(http_requests_total[5m]))

# Error Rate (%)
sum(rate(http_requests_total{status=~"5.."}[5m])) 
/ 
sum(rate(http_requests_total[5m])) * 100

# Availability (%)
sum(rate(http_requests_total{status!~"5.."}[5m])) 
/ 
sum(rate(http_requests_total[5m])) * 100

# Latency P99
histogram_quantile(0.99,
  sum(rate(http_request_duration_seconds_bucket[5m])) by (le)
)

# Saturation (CPU)
100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)

# Saturation (Memory)
(1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)) * 100
```

---

## OpenTelemetry

### OTel Collector Configuration

```yaml
# otel-collector-config.yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318
  prometheus:
    config:
      scrape_configs:
        - job_name: 'otel-collector'
          scrape_interval: 10s
          static_configs:
            - targets: ['localhost:8888']

processors:
  batch:
    timeout: 10s
    send_batch_size: 1024
  memory_limiter:
    check_interval: 1s
    limit_mib: 1000
  attributes:
    actions:
      - key: environment
        value: production
        action: insert

exporters:
  otlp:
    endpoint: "tempo:4317"
    tls:
      insecure: true
  prometheus:
    endpoint: "0.0.0.0:8889"
  logging:
    verbosity: detailed

service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [memory_limiter, batch]
      exporters: [otlp, logging]
    metrics:
      receivers: [otlp, prometheus]
      processors: [memory_limiter, batch]
      exporters: [prometheus]
```

### Instrumentation (Node.js)

```javascript
// tracing.js
const { NodeSDK } = require('@opentelemetry/sdk-node');
const { OTLPTraceExporter } = require('@opentelemetry/exporter-trace-otlp-grpc');
const { getNodeAutoInstrumentations } = require('@opentelemetry/auto-instrumentations-node');

const sdk = new NodeSDK({
  traceExporter: new OTLPTraceExporter({
    url: 'http://otel-collector:4317',
  }),
  instrumentations: [getNodeAutoInstrumentations()],
});

sdk.start();
```

---

## Grafana

### Dashboard JSON Structure

```json
{
  "dashboard": {
    "title": "Service Dashboard",
    "panels": [
      {
        "title": "Request Rate",
        "type": "graph",
        "targets": [
          {
            "expr": "sum(rate(http_requests_total[5m])) by (service)",
            "legendFormat": "{{service}}"
          }
        ]
      }
    ]
  }
}
```

### Common Panel Queries

| Metric | PromQL |
|--------|--------|
| Request Rate | `sum(rate(http_requests_total[5m]))` |
| Error Rate % | `sum(rate(http_requests_total{status=~"5.."}[5m])) / sum(rate(http_requests_total[5m])) * 100` |
| P99 Latency | `histogram_quantile(0.99, sum(rate(http_request_duration_seconds_bucket[5m])) by (le))` |
| Memory Usage | `container_memory_usage_bytes / container_spec_memory_limit_bytes * 100` |
| CPU Usage | `rate(container_cpu_usage_seconds_total[5m]) * 100` |

---

## Alerting

### Prometheus Alert Rules

```yaml
# prometheus-rules.yaml
groups:
  - name: service-alerts
    rules:
      - alert: HighErrorRate
        expr: |
          sum(rate(http_requests_total{status=~"5.."}[5m])) 
          / 
          sum(rate(http_requests_total[5m])) > 0.05
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "High error rate detected"
          description: "Error rate is {{ $value | humanizePercentage }} for the last 5 minutes"

      - alert: HighLatency
        expr: |
          histogram_quantile(0.99, 
            sum(rate(http_request_duration_seconds_bucket[5m])) by (le)
          ) > 1
        for: 10m
        labels:
          severity: warning
        annotations:
          summary: "High latency detected"
          description: "P99 latency is {{ $value }}s"

      - alert: PodCrashLooping
        expr: rate(kube_pod_container_status_restarts_total[15m]) > 0
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "Pod {{ $labels.pod }} is crash looping"
```

---

## Logging

### Log Queries (Loki/LogQL)

```logql
# Basic filter
{namespace="production"} |= "error"

# Regex match
{app="nginx"} |~ "status=[45].."

# JSON parsing
{app="api"} | json | level="error"

# Rate of errors
rate({app="api"} |= "error" [5m])

# Top error messages
topk(10, sum by (message) (
  rate({app="api"} | json | level="error" [1h])
))
```

### Journalctl

```bash
# Follow service logs
journalctl -u nginx -f

# Since time
journalctl -u nginx --since "1 hour ago"

# Priority filter (err and above)
journalctl -p err

# JSON output
journalctl -u nginx -o json

# Disk usage
journalctl --disk-usage

# Vacuum old logs
journalctl --vacuum-time=7d
```

---

[← Back to Main](../README.md) | [Previous: CI/CD](cicd.md) | [Next: Security →](security.md)
