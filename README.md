# Awesome-Prometheus-Metrics-Integration

# Top Prometheus Metrics Integration Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Remote Write Ingestion, Long-Term Storage & PromQL Compatibility*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Prometheus Metrics Integration**. These tools extend Prometheus beyond its local 15-day retention limit—ingesting metrics via remote write, storing them durably, and keeping PromQL as the query language. The category spans managed observability platforms that accept Prometheus data alongside their own agents (Dynatrace, Datadog, New Relic) and purpose-built long-term storage backends (Thanos, Mimir, VictoriaMetrics).

**Examples** include Dynatrace, Grafana Cloud (Mimir), Chronosphere, Datadog, New Relic, Sysdig, Thanos, Cortex, VictoriaMetrics, and Promscale, with their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **mature and crowded open-source landscape** for long-term Prometheus storage. **Thanos** and **VictoriaMetrics** are the most widely deployed self-hosted options, with Thanos emphasizing global query views across multiple Prometheus instances and VictoriaMetrics prioritizing performance and compression . **Cortex** and **Grafana Mimir** provide horizontally scalable, multi-tenant storage for platform teams . The critical caveat is **Promscale**: it was discontinued in April 2023 and receives no further updates—do not build new pipelines on it . The gap versus SaaS is operational ownership: running Thanos or Mimir at scale requires dedicated platform engineering, while Grafana Cloud and Chronosphere abstract that burden at per-series cost.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Grafana Cloud (Mimir)](https://grafana.com/docs/grafana-cloud/send-data/metrics/metrics-prometheus/prometheus-config-examples/integration-guide/)**  
  Managed Prometheus-compatible storage backed by **Mimir**, with PromQL as the native query language. Free tier includes **10,000 active series**; Pro adds a platform fee (~$19/month) plus series pricing (list ~$6.50 per 1,000 series). Three ingestion paths: no-collector Metrics Endpoint scraping, Grafana Alloy scraping, or direct `remote_write` from an existing Prometheus . **Strongest claim**: the open-source exit—dashboards are Grafana, metrics are PromQL, and you can self-host Mimir/Thanos/VictoriaMetrics and keep query muscle memory . **Caveat**: you own label cardinality; unbounded labels multiply series and cost regardless of host count .

- **[Dynatrace](https://docs.dynatrace.com/latest/ingest/k8s-guides/configure-monitoring/prometheus-scraping)**  
  Prometheus ingestion via three paths: Kubernetes annotations, Extensions 2.0 for non-Kubernetes sources, or OpenTelemetry Collector (recommended at scale) . The **PrometheusMonitoring** custom resource runs a target allocator, scraper pool, and gateway pool inside your cluster, reusing existing ServiceMonitor/PodMonitor/ScrapeConfig resources . **Critical caveat**: the Operator-managed scraping pipeline is **experimental and off by default**—the API may change in breaking ways between releases, and Dynatrace explicitly says **do not use it for production monitoring** . The recommended path for production is OTel Collector ingestion .

- **[Chronosphere](https://docs-xcor.paloaltonetworks.com/ingest/metrics-traces/collector/discover)**  
  Chronosphere Collector supports Prometheus-native service discovery via **ServiceMonitors** (recommended, deployed as DaemonSet) or Kubernetes annotations, plus push-based collection for Lambda and ephemeral jobs. Existing Prometheus Operator CRDs can be reused . Positioned as a managed alternative for teams wanting Prometheus compatibility without running storage infrastructure.

- **[Datadog](https://docs.datadoghq.com/containers/kubernetes/prometheus/)**  
  Scrapes Prometheus/OpenMetrics endpoints via the Datadog Agent using Autodiscovery (pod annotations or `DatadogInstrumentation` CRD). The Agent includes OpenMetrics and Prometheus checks; no separate exporter installation required . **Billing caveat**: scraped metrics are treated as **custom metrics** by default, and Datadog explicitly warns that enabling Prometheus scraping without scoping can cause "a significant increase in custom metrics, which can lead to billing implications" . You must configure metric allow-lists to control cost.

- **[New Relic](https://docs.newrelic.com/docs/infrastructure/prometheus-integrations/install-configure-remote-write/set-your-prometheus-remote-write-integration)**  
  Three integration paths: **remote_write** (one line of YAML from existing Prometheus, recommended if you already run Prometheus), Prometheus Agent for Kubernetes, or OpenMetrics integration for Docker . Remote write supports high-availability de-duplication on ingest. **Metric type inference caveat**: the remote write protocol does not include metric type metadata, so New Relic infers counter/gauge/histogram from naming conventions (`_total`, `_count`, `_bucket`)—non-standard names may be misclassified and require `write_relabel_configs` overrides .

- **[Sysdig](https://docs.sysdig.com/en/docs/sysdig-monitor/integrations/custom-integrations/collect-prometheus-metrics/)**  
  Embeds a lightweight Prometheus server directly in the Sysdig Agent. Supports PromQL querying and the Prometheus HTTP API, enabling Grafana connectivity. **Promscrape V2** (default on agent v12.5.0+) supports native Prometheus service discovery, relabeling, and metric relabeling . **Dynamic sampling** cycles through endpoints when series volume exceeds limits—but alerts on dynamically-sampled metrics inherit the sampling interval .

## Open-Source GitHub Projects

- **[Thanos](https://github.com/thanos-io/thanos)**  
  Open-source Prometheus long-term storage (Apache-2.0) with **unlimited retention via object storage** (S3, GCS), global query view across multiple Prometheus instances, and downsampling for cost-efficient historical analysis . Deployment typically uses a Thanos Sidecar alongside Prometheus or Thanos Receive for remote write ingestion. **Best for**: teams with multiple Prometheus servers needing a unified global query layer and indefinite retention.

- **[VictoriaMetrics](https://github.com/VictoriaMetrics/VictoriaMetrics)**  
  Fast, cost-effective time-series database (Apache-2.0) compatible with Prometheus remote write and read APIs. Emphasizes **high performance, low resource requirements, and high compression ratios** . Available as single-node or cluster versions. **Best for**: teams wanting Prometheus-compatible storage with minimal operational footprint—often the pragmatic choice when Thanos's multi-component architecture feels heavy.

- **[Grafana Mimir](https://github.com/grafana/mimir)**  
  Horizontally scalable, multi-tenant Prometheus-compatible storage (AGPL-3.0) and the engine behind Grafana Cloud's metrics offering . Requires multiple components (ingester, querier, compactor, store-gateway) plus Kafka for Mimir 3.0+ . **Best for**: large platform teams with dedicated engineering capacity for operating distributed systems.

- **[Cortex](https://github.com/cortexproject/cortex)**  
  Horizontally scalable, highly available, multi-tenant Prometheus solution (Apache-2.0) with query caching . The architectural predecessor to Mimir. **Best for**: organizations already invested in the Cortex ecosystem or requiring multi-tenant isolation at scale.

### Additional Strong Open-Source Options

- **Prometheus (local TSDB)** — The foundation itself. Default 15-day retention, good for recent data . Pair with a remote storage backend for long-term retention; remote write forwards samples while local retention continues for fast recent queries.
- **Telegraf + PostgreSQL/TimescaleDB** — The **replacement path for Promscale** (discontinued 2023): OTel Collector's Prometheus remote-write exporter → Telegraf `http_listener_v2` → PostgreSQL hypertable. Offers SQL as the primary query surface alongside PromQL . **Caveat**: requires assembling multiple components; not a maintained single product.

**Frameworks for building custom systems**: For **indefinite retention with global query**, **Thanos** is the standard—object storage for cold data, sidecar for seamless Prometheus integration . For **minimal operational footprint**, **VictoriaMetrics** delivers Prometheus compatibility with lower resource overhead . For **multi-tenant platform storage**, **Grafana Mimir** (the engine behind Grafana Cloud) or **Cortex** provide horizontal scalability at the cost of operational complexity . For **SQL-queryable long-term storage**, the Telegraf + PostgreSQL path replaces the discontinued Promscale . **Do not adopt Promscale**—it has been unmaintained since April 2023 .

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Promscale is discontinued**: Maintenance ended April 30, 2023. Timescale/Tiger Data explicitly does not recommend continued use and cannot guarantee compatibility with newer PostgreSQL/TimescaleDB versions . Migrate to the OTel Collector + Telegraf + PostgreSQL path if you need SQL-queryable metrics storage .
- **Dynatrace's Operator-managed Prometheus scraping is experimental**: Off by default, API may change in breaking ways, and Dynatrace says not to use it for production . Use the OTel Collector path for production ingestion .
- **Datadog treats scraped Prometheus metrics as custom metrics**: Unscoped scraping can cause significant billing increases. Configure metric allow-lists .
- **New Relic infers metric types from naming conventions**: Counters must end in `_total`, `_count`, or `_bucket`; otherwise they may be misclassified as gauges and require relabeling .
- **Cardinality is the cost driver on managed services**: Grafana Cloud bills by active series; unbounded labels multiply cost regardless of host count . Self-hosted storage shifts cost to infrastructure and engineering time, not per-series billing.

---

**Made for platform engineers, SREs, and observability architects evaluating Prometheus long-term storage and remote write integration options.**  
Let's make metrics infrastructure choices more open, cardinality-aware, and honestly scoped.
