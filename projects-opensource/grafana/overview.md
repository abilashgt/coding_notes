# Grafana project

Grafana is an open-source observability and data-visualization platform. It queries metrics, logs, traces, and other data sources, then presents the results through interactive dashboards, panels, alerts, and exploratory tools.

Grafana is commonly used with Prometheus, Loki, and Tempo, but it can also connect to many other systems, including Elasticsearch, InfluxDB, PostgreSQL, MySQL, cloud services, and other APIs. Grafana itself is usually the visualization and alerting layer; the data source generally stores the underlying telemetry.

The Grafana source repository is distributed primarily under the GNU Affero General Public License v3.0 (AGPL-3.0-only), with specified Apache-2.0 and other license exceptions. Check the repository licensing files before redistributing modified components.

## Core concepts

- **Data source** — A backend that Grafana queries, such as Prometheus, Loki, PostgreSQL, or Elasticsearch.
- **Dashboard** — A collection of panels arranged to provide an operational view of a system.
- **Panel** — A visualization or table backed by one or more queries.
- **Query** — A request written in the language supported by the selected data source, such as PromQL for Prometheus or LogQL for Loki.
- **Variables** — Dynamic values that let one dashboard switch between environments, services, hosts, or other dimensions.
- **Annotations** — Events displayed on a graph so incidents and deployments can be correlated with telemetry.
- **Alert rule** — A condition evaluated against query results that can create an alert instance.
- **Contact point** — A notification destination such as email, Slack, PagerDuty, or a webhook.

## Architecture

```text
Metrics ──► Prometheus / Mimir ──┐
Logs ─────► Loki ────────────────┤
Traces ───► Tempo / Jaeger ──────┤
SQL / APIs / cloud services ─────┘
              │
              ▼
        Grafana server
          │       │
          │       ├──► Dashboards, Explore, annotations
          │       ├──► Alert rules ──► contact points
          │       └──► Users, teams, authentication, permissions
          ▼
   Grafana database and configuration
```

Grafana can query data sources from the browser or through the Grafana server, depending on the data-source configuration. The server stores Grafana configuration such as users, dashboards, data-source definitions, folders, alerting configuration, and permissions. It does not normally store the metrics, logs, or traces shown in a dashboard.

## Splunk integration

Grafana can connect to Splunk through the official **Splunk data source plugin**. The plugin lets Grafana query Splunk Enterprise or Splunk Cloud with Splunk Processing Language (SPL) and use the results in dashboards and Explore.

Supported capabilities include:

- Visualizing Splunk logs and metrics
- Running SPL queries from Grafana panels or Explore
- Creating annotations from Splunk events
- Creating Grafana alert rules from Splunk queries
- Combining Splunk data with other Grafana data sources

The current plugin requirements include:

- Grafana 11.6.7 or later
- A Splunk Enterprise or Splunk Cloud instance
- Splunk REST API access on port `8089`
- A Splunk account using credentials or an authentication token

The Splunk data source is an Enterprise plugin. It is available with Grafana Cloud Pro or Advanced, or with a self-managed Grafana Enterprise license. It is not included with Grafana Cloud Free/Starter plans or a plain self-managed Grafana OSS installation.

To configure it, install or activate the `grafana-splunk-datasource` plugin, then go to **Connections → Add new connection**, select **Splunk**, and provide the Splunk URL, typically using the management port `8089`:

```text
https://splunk.example.com:8089
```

Grafana also provides a separate **Splunk Infrastructure Monitoring** data-source plugin for Splunk Infrastructure Monitoring, formerly SignalFx. This is different from the plugin used to query Splunk Enterprise or Splunk Cloud logs and metrics.

## Typical workflow

1. Install Grafana or use Grafana Cloud.
2. Add a data source and test its connection.
3. Create a dashboard and add panels.
4. Write queries using the selected data source's query language.
5. Add variables so the dashboard can be reused across services or environments.
6. Add annotations, links, and thresholds to make the dashboard useful during incidents.
7. Configure alert rules, notification policies, and contact points.
8. Provision dashboards and data sources from files or automate them through the HTTP API or infrastructure-as-code tools.

## Example Prometheus panel query

When Prometheus is configured as a data source, a Grafana panel can use PromQL such as:

```promql
sum by (status) (rate(http_requests_total[5m]))
```

This displays the request rate grouped by HTTP status. The query is executed against Prometheus; Grafana formats the returned time series as a graph, table, stat, or another panel type.

## Dashboards and provisioning

Dashboards can be created in the web UI, imported from the Grafana dashboard library, stored as JSON, or managed as code. Provisioning is useful when Grafana must be reproducible across development, staging, and production environments.

A typical provisioning layout is:

```text
provisioning/
├── datasources/
│   └── prometheus.yml
└── dashboards/
    ├── dashboards.yml
    └── service-overview.json
```

Provisioning keeps data-source connections and dashboards under version control. For larger installations, the Grafana HTTP API, Terraform provider, or Grafana provisioning tools can be used to automate changes.

## Alerting

Grafana Alerting evaluates alert rules and routes notifications through contact points. Notification policies can group related alerts, match labels, apply delays, and send alerts to different teams or systems.

Grafana can also visualize alerts generated by a data source or an external system. Avoid creating duplicate alerts in both Grafana and the underlying monitoring system unless the ownership and notification behavior are clear.

## Installation and local trial

Grafana can be installed from packages, binaries, containers, or Grafana Cloud. A simple Docker trial is:

```bash
docker volume create grafana-storage

docker run -d \
  --name grafana \
  -p 3000:3000 \
  --volume grafana-storage:/var/lib/grafana \
  grafana/grafana
```

Open `http://localhost:3000` after the container starts. Persisting `/var/lib/grafana` preserves the embedded database, plugins, and other instance data across container recreation.

For local development and small evaluations, Grafana can use SQLite by default. Production deployments commonly use PostgreSQL or MySQL, especially when high availability or larger workloads are required. Grafana instances behind a load balancer also need an appropriate session strategy, such as sticky sessions or a shared session store.

## Plugins and integrations

Grafana's plugin framework supports:

- **Data-source plugins** — Connect Grafana to additional backends.
- **Panel plugins** — Add visualization types.
- **App plugins** — Package larger Grafana experiences with pages, panels, and data-source integrations.

Plugins extend Grafana, but they also add operational and security considerations. Use trusted plugins, pin versions where possible, and review permissions and maintenance status before installing them in production.

## Strengths and limitations

Grafana is strong at combining data from different backends, exploring telemetry interactively, building reusable dashboards, and giving teams a shared operational view. Its dashboards and provisioning model also work well for Kubernetes and other infrastructure managed as code.

Grafana is not a replacement for a metrics, log, or trace storage system. Dashboard performance depends on the queried data source, query design, time range, and panel count. Avoid loading very large time ranges or excessive panels at once; use recording rules, appropriate aggregation, dashboard variables, and sensible refresh intervals to control query load.

## Project links

- [Grafana documentation](https://grafana.com/docs/grafana/latest/)
- [About Grafana](https://grafana.com/docs/grafana/latest/introduction/)
- [Grafana GitHub repository](https://github.com/grafana/grafana)
- [Getting started](https://grafana.com/docs/grafana/latest/getting-started/)
- [Data sources](https://grafana.com/docs/grafana/latest/datasources/)
- [Dashboards](https://grafana.com/docs/grafana/latest/dashboards/)
- [Grafana Alerting](https://grafana.com/docs/grafana/latest/alerting/)
- [Provision Grafana](https://grafana.com/docs/grafana/latest/administration/provisioning/)
