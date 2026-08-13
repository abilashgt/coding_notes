# Prometheus project

Prometheus is an open-source systems monitoring and alerting toolkit and time-series database. It is a Cloud Native Computing Foundation (CNCF) project, written mainly in Go, and licensed under the Apache License 2.0.

Prometheus is designed to answer questions such as:

- Is a service healthy?
- How many requests is it receiving?
- What are the error rate and latency?
- Are CPU, memory, disk, or database resources becoming constrained?

## Core concepts

Prometheus stores measurements as time series. Each series has:

- A metric name, such as `http_requests_total`
- A timestamped numeric value
- Optional labels, such as `method="GET"`, `status="200"`, or `job="api"`

The labels create a multi-dimensional data model. Prometheus's query language, PromQL, can filter, aggregate, calculate rates, and combine time series.

## Architecture

```text
Applications / exporters
          │  HTTP metrics endpoints
          ▼
Prometheus server ──► local time-series database
          │
          ├──► PromQL / HTTP API / built-in graphing
          ├──► recording rules
          └──► alerting rules ──► Alertmanager ──► email, Slack, PagerDuty, etc.
```

Main components include:

- **Prometheus server** — discovers targets, scrapes metrics, stores samples, evaluates rules, and exposes the query API.
- **Client libraries** — instrument application code and expose metrics endpoints. Official libraries exist for languages such as Go, Java, Python, and Ruby.
- **Exporters** — translate metrics from systems that do not expose Prometheus metrics directly. `node_exporter`, for example, exposes machine-level metrics.
- **Alertmanager** — receives alerts from Prometheus, groups and deduplicates them, and sends notifications.
- **Pushgateway** — an optional intermediary for short-lived batch jobs. It should not replace normal pull-based scraping for long-running services.
- **Grafana** — a commonly used external dashboarding tool that queries Prometheus.

Prometheus normally uses a pull model: it periodically requests a `/metrics` endpoint from each target. Targets can be listed statically or found through service discovery, including Kubernetes and cloud-provider integrations.

## Typical workflow

1. Instrument an application or install an exporter.
2. Expose metrics over HTTP.
3. Add the target to `prometheus.yml`.
4. Start Prometheus and verify the target in the **Status → Targets** page.
5. Query the data with PromQL.
6. Add recording rules for frequently used calculations and alerting rules for important failure conditions.
7. Configure Alertmanager and dashboards for notification and visualization.

## Minimal configuration

```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: prometheus
    static_configs:
      - targets: ["localhost:9090"]

  - job_name: api
    static_configs:
      - targets: ["localhost:8080"]
```

Prometheus listens on port `9090` by default. A target must expose metrics in the Prometheus exposition format, commonly at `http://host:port/metrics`.

## Useful PromQL examples

```promql
# Current CPU usage by instance
100 * (1 - avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])))

# Requests per second by HTTP status
sum by (status) (rate(http_requests_total[5m]))

# Five-minute error ratio
sum(rate(http_requests_total{status=~"5.."}[5m]))
/
sum(rate(http_requests_total[5m]))
```

Common PromQL functions include `rate()` for counter growth, `increase()` for total counter growth over a range, `sum()` for aggregation, and label matchers for selecting series.

## Installation and local trial

Prometheus can be installed with a precompiled binary or run as a container:

```bash
docker run --name prometheus -d \
  -p 127.0.0.1:9090:9090 \
  prom/prometheus
```

For a production container deployment, mount a configuration file and use persistent storage for the `/prometheus` data directory. The Prometheus UI is then available at `http://localhost:9090`.

Useful commands when running from a downloaded binary:

```bash
./prometheus --config.file=prometheus.yml
promtool check config prometheus.yml
promtool check rules alerting_rules.yml
```

## Strengths and limitations

Prometheus works especially well for numeric metrics, infrastructure monitoring, microservices, and Kubernetes environments. Its standalone server is useful during incidents because it does not depend on distributed storage or another remote service to answer local queries.

Prometheus is not intended to be a billing or audit database requiring 100% complete per-event accuracy. Local storage is also not an unlimited long-term archive. For high availability, long retention, or global querying, deployments commonly add remote storage or a Prometheus-compatible long-term system such as Thanos, Cortex, or Grafana Mimir.

Be careful with label cardinality. Labels such as user IDs, request IDs, or unbounded URLs can create an excessive number of time series and increase memory and storage costs. Prefer bounded labels such as HTTP method, status class, service, and route templates.

## Project links

- [Official documentation](https://prometheus.io/docs/)
- [Prometheus overview](https://prometheus.io/docs/introduction/overview/)
- [Prometheus GitHub repository](https://github.com/prometheus/prometheus)
- [Prometheus client libraries](https://prometheus.io/docs/instrumenting/clientlibs/)
- [Exporters and integrations](https://prometheus.io/docs/instrumenting/exporters/)
- [Alertmanager](https://github.com/prometheus/alertmanager)
- [PromQL basics](https://prometheus.io/docs/prometheus/latest/querying/basics/)
