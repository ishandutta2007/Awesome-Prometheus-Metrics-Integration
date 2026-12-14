# Awesome-Prometheus-Metrics-Integration

## Top Prometheus Metrics Integration Ecosystem

<p align="center">
  <img src="assets/banner.svg" alt="Awesome Prometheus Metrics Integration Banner" width="100%">
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Prometheus-Metrics-Integration?style=flat-square&logo=github&color=gold" alt="GitHub_Stars" />
  <img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Prometheus-Metrics-Integration?style=flat-square&logo=github&color=blue" alt="GitHub Forks" />
  <img src="https://img.shields.io/github/issues/ishandutta2007/Awesome-Prometheus-Metrics-Integration?style=flat-square&logo=github&color=green" alt="GitHub Issues" />
  <img src="https://img.shields.io/github/license/ishandutta2007/Awesome-Prometheus-Metrics-Integration?style=flat-square&color=orange" alt="License" />
  <img src="https://img.shields.io/badge/Last%20Updated-March%202026-brightgreen?style=flat-square" alt="Last Updated" />
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow&style=flat-square" /></a>
</p>

**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Remote Write Ingestion, Long-Term Storage & PromQL Compatibility*  

**Last updated: March 2026**

---

This repository tracks notable **SaaS platforms** and **open-source projects** for **Prometheus Metrics Integration**. These tools extend Prometheus beyond its local 15-day retention limit—ingesting metrics via remote write, storing them durably, and keeping PromQL as the query language. The category spans managed observability platforms that accept Prometheus data alongside their own agents (Dynatrace, Datadog, New Relic) and purpose-built long-term storage backends (Thanos, Mimir, VictoriaMetrics).

**Examples** include Dynatrace, Grafana Cloud (Mimir), Chronosphere, Datadog, New Relic, Sysdig, Thanos, Cortex, VictoriaMetrics, and Promscale, with their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **mature and crowded open-source landscape** for long-term Prometheus storage. **Thanos** and **VictoriaMetrics** are the most widely deployed self-hosted options, with Thanos emphasizing global query views across multiple Prometheus instances and VictoriaMetrics prioritizing performance and compression. **Cortex** and **Grafana Mimir** provide horizontally scalable, multi-tenant storage for platform teams. The critical caveat is **Promscale**: it was discontinued in April 2023 and receives no further updates—do not build new pipelines on it. The gap versus SaaS is operational ownership: running Thanos or Mimir at scale requires dedicated platform engineering, while Grafana Cloud and Chronosphere abstract that burden at per-series cost.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents

- [Sector Overview & Market Dynamics](#sector-overview--market-dynamics)
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Support](#support)
- [Disclaimer](#disclaimer)
- [Star History](#star-history)

---

## Sector Overview & Market Dynamics

The **observability & monitoring market** is estimated at **$17–25B+ (2024)** and growing at ~12% CAGR, driven by cloud-native adoption, microservices complexity, and SRE/Platform Engineering maturation. The sector is **moderately concentrated** at the top (Datadog, Dynatrace, Grafana Labs, New Relic, Splunk/Cisco command ~50%+ combined share) but has a **long tail of specialized vendors** and a vibrant open-source ecosystem (Thanos, VictoriaMetrics, Mimir) that prevents pure winner-take-all dynamics—buyers retain meaningful choice across self-hosted vs. managed, per-series vs. per-host pricing, and PromQL-native vs. SQL-hybrid query surfaces.

---

## SaaS/Hosted Platforms

| Product | Company Size (Revenue/Valuation) | Pricing (Starting Tier) | Free Tier / Trial Limits | Key Details |
|---------|----------------------------------|-------------------------|---------------------------|-------------|
| **[Datadog](https://docs.datadoghq.com/containers/kubernetes/prometheus/)** | ~$2.4B ARR (2024), ~$45B market cap | **Custom metrics: $0.10/metric/month** (after 100 free); **Infrastructure: $15/host/month** (Pro) | **14-day free trial**; 100 custom metrics free forever; 5 hosts free on Infrastructure Pro | Scrapes Prometheus/OpenMetrics via Datadog Agent Autodiscovery. **Billing caveat**: scraped Prometheus metrics are treated as **custom metrics** by default—unscoped scraping causes significant cost spikes. Configure metric allow-lists. |
| **[Dynatrace](https://docs.dynatrace.com/latest/ingest/k8s-guides/configure-monitoring/prometheus-scraping)** | ~$1.5B ARR (2024), ~$14B market cap | **Host-based: ~$0.08–$0.12/metric/hour** (~$60–$90/host/month equivalent); **Davis AI units** for advanced features | **15-day free trial** (full platform); **No permanent free tier** for Prometheus ingestion | Three ingestion paths: K8s annotations, Extensions 2.0, or OTel Collector (recommended). **Critical caveat**: Operator-managed Prometheus scraping is **experimental and off by default**—do not use for production. Use OTel Collector path. |
| **[New Relic](https://docs.newrelic.com/docs/infrastructure/prometheus-integrations/install-configure-remote-write/set-your-prometheus-remote-write-integration)** | ~$1.0B ARR (2024), ~$7B market cap | **Ingest: $0.30/GB** (after 100 GB/month free); **Full-platform users: $49/user/month** (Pro) | **100 GB/month data ingest free forever**; **1 free full-platform user**; 30-day Pro trial | Three paths: remote_write (recommended), Prometheus Agent for K8s, OpenMetrics for Docker. **Caveat**: metric types inferred from naming (`_total`, `_count`, `_bucket`)—non-standard names misclassified as gauges. |
| **[Grafana Cloud (Mimir)](https://grafana.com/docs/grafana-cloud/send-data/metrics/metrics-prometheus/prometheus-config-examples/integration-guide/)** | ~$200M ARR (2024), ~$6B valuation (Grafana Labs) | **Pro: $19/mo base + $6.50/1,000 active series**; **Advanced: $299/mo + volume discounts** | **Free forever: 10,000 active series**, 50 GB logs, 50 GB traces, 14-day retention; **No trial expiry** | Managed Mimir backend, PromQL-native. Three ingestion paths: no-collector endpoint, Grafana Alloy, or direct remote_write. **Strongest claim**: open-source exit—self-host Mimir/Thanos/VM and keep dashboards/queries. **Caveat**: label cardinality = cost driver. |
| **[Chronosphere](https://docs-xcor.paloaltonetworks.com/ingest/metrics-traces/collector/discover)** | ~$150M ARR (est. 2024), acquired by Palo Alto Networks (~$3.5B valuation at acquisition) | **Custom quotes**; typically **$0.10–$0.20 per million samples** or per-host equivalent | **14-day free trial**; **No permanent free tier** | Collector supports ServiceMonitors (DaemonSet) or K8s annotations; push for Lambda/ephemeral jobs. Reuses Prometheus Operator CRDs. Managed Prometheus-compatible alternative. |
| **[Sysdig](https://docs.sysdig.com/en/docs/sysdig-monitor/integrations/custom-integrations/collect-prometheus-metrics/)** | ~$100M ARR (est. 2024), ~$1.2B valuation | **Monitor: ~$30–$50/host/month**; **Secure: ~$40–$60/host/month** | **30-day free trial**; **No permanent free tier** | Embeds lightweight Prometheus in agent. Promscrape V2 (agent v12.5+) supports native SD, relabeling. **Dynamic sampling** when series limits exceeded—alerts inherit sampling interval. |

> **Sorting**: By company size (revenue/valuation) descending. Datadog → Dynatrace → New Relic → Grafana Cloud → Chronosphere → Sysdig.

---

## Open-Source GitHub Projects

| Project | ⭐ GitHub_Stars | Description |
|---------|---------|-------------|
| **[Thanos](https://github.com/thanos-io/thanos)** | [![GitHub Repo stars](https://img.shields.io/github/stars/thanos-io/thanos?style=social&color=white)](https://github.com/thanos-io/thanos/stargazers) | Open-source Prometheus long-term storage (Apache-2.0) with **unlimited retention via object storage** (S3, GCS), global query view across multiple Prometheus instances, and downsampling for cost-efficient historical analysis. Deployment typically uses a Thanos Sidecar alongside Prometheus or Thanos Receive for remote write ingestion. **Best for**: teams with multiple Prometheus servers needing a unified global query layer and indefinite retention. |
| **[VictoriaMetrics](https://github.com/VictoriaMetrics/VictoriaMetrics)** | [![GitHub Repo stars](https://img.shields.io/github/stars/VictoriaMetrics/VictoriaMetrics?style=social&color=white)](https://github.com/VictoriaMetrics/VictoriaMetrics/stargazers) | Fast, cost-effective time-series database (Apache-2.0) compatible with Prometheus remote write and read APIs. Emphasizes **high performance, low resource requirements, and high compression ratios**. Available as single-node or cluster versions. **Best for**: teams wanting Prometheus-compatible storage with minimal operational footprint—often the pragmatic choice when Thanos's multi-component architecture feels heavy. |
| **[Grafana Mimir](https://github.com/grafana/mimir)** | [![GitHub Repo stars](https://img.shields.io/github/stars/grafana/mimir?style=social&color=white)](https://github.com/grafana/mimir/stargazers) | Horizontally scalable, multi-tenant Prometheus-compatible storage (AGPL-3.0) and the engine behind Grafana Cloud's metrics offering. Requires multiple components (ingester, querier, compactor, store-gateway) plus Kafka for Mimir 3.0+. **Best for**: large platform teams with dedicated engineering capacity for operating distributed systems. |
| **[Cortex](https://github.com/cortexproject/cortex)** | [![GitHub Repo stars](https://img.shields.io/github/stars/cortexproject/cortex?style=social&color=white)](https://github.com/cortexproject/cortex/stargazers) | Horizontally scalable, highly available, multi-tenant Prometheus solution (Apache-2.0) with query caching. The architectural predecessor to Mimir. **Best for**: organizations already invested in the Cortex ecosystem or requiring multi-tenant isolation at scale. |
| **[Prometheus](https://github.com/prometheus/prometheus)** | [![GitHub Repo stars](https://img.shields.io/github/stars/prometheus/prometheus?style=social&color=white)](https://github.com/prometheus/prometheus/stargazers) | The foundation itself. Default 15-day retention, good for recent data. Pair with a remote storage backend for long-term retention; remote write forwards samples while local retention continues for fast recent queries. |
| **[OpenTelemetry Collector](https://github.com/open-telemetry/opentelemetry-collector)** | [![GitHub Repo stars](https://img.shields.io/github/stars/open-telemetry/opentelemetry-collector?style=social&color=white)](https://github.com/open-telemetry/opentelemetry-collector/stargazers) | Vendor-neutral telemetry collection pipeline. Prometheus receiver/scraper + remote write exporter enables unified ingestion to any backend. Critical component for modern Prometheus integration architectures. |
| **[Telegraf](https://github.com/influxdata/telegraf)** | [![GitHub Repo stars](https://img.shields.io/github/stars/influxdata/telegraf?style=social&color=white)](https://github.com/influxdata/telegraf/stargazers) | Plugin-driven server agent for collecting & sending metrics. `http_listener_v2` + Prometheus remote-write exporter → PostgreSQL/TimescaleDB hypertable path (Promscale replacement). |
| **[TimescaleDB](https://github.com/timescale/timescaledb)** | [![GitHub Repo stars](https://img.shields.io/github/stars/timescale/timescaledb?style=social&color=white)](https://github.com/timescale/timescaledb/stargazers) | PostgreSQL extension for time-series data. Hypertable partitioning, continuous aggregates, compression. Used with Telegraf for SQL-queryable Prometheus metrics storage. |
| **[Loki](https://github.com/grafana/loki)** | [![GitHub Repo stars](https://img.shields.io/github/stars/grafana/loki?style=social&color=white)](https://github.com/grafana/loki/stargazers) | Log aggregation system inspired by Prometheus architecture. Often paired with Prometheus for unified metrics + logs. Not a metrics store but relevant in the ecosystem. |

> **Sorting**: By GitHub_Stars descending (approximate counts as of 2026). Stars_Badges link to each repo's stargazers page.

### Additional Strong Open-Source Options

- **Thanos** — For **indefinite retention with global query**: object storage for cold data, sidecar for seamless Prometheus integration.
- **VictoriaMetrics** — For **minimal operational footprint**: Prometheus compatibility with lower resource overhead.
- **Grafana Mimir** / **Cortex** — For **multi-tenant platform storage**: horizontal scalability at the cost of operational complexity.
- **Telegraf + PostgreSQL/TimescaleDB** — For **SQL-queryable long-term storage**: replaces the discontinued Promscale. **Do not adopt Promscale**—unmaintained since April 2023.

---

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful! ⭐

---

## Support

If you find this curated list helpful, please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing improvements
- 📢 **Sharing** with your team and network
- ☕ **Buying me a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

Your support helps keep this list updated and comprehensive for the Prometheus & observability community. Thank you! 🙏

---

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Promscale is discontinued**: Maintenance ended April 30, 2023. Timescale/Tiger Data explicitly does not recommend continued use and cannot guarantee compatibility with newer PostgreSQL/TimescaleDB versions. Migrate to the OTel Collector + Telegraf + PostgreSQL path if you need SQL-queryable metrics storage.
- **Dynatrace's Operator-managed Prometheus scraping is experimental**: Off by default, API may change in breaking ways, and Dynatrace says not to use it for production. Use the OTel Collector path for production ingestion.
- **Datadog treats scraped Prometheus metrics as custom metrics**: Unscoped scraping can cause significant billing increases. Configure metric allow-lists.
- **New Relic infers metric types from naming conventions**: Counters must end in `_total`, `_count`, or `_bucket`; otherwise they may be misclassified as gauges and require relabeling.
- **Cardinality is the cost driver on managed services**: Grafana Cloud bills by active series; unbounded labels multiply cost regardless of host count. Self-hosted storage shifts cost to infrastructure and engineering time, not per-series billing.

---

## Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Prometheus-Metrics-Integration&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Prometheus-Metrics-Integration&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Prometheus-Metrics-Integration&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Prometheus-Metrics-Integration&type=date&legend=top-left)

---

**Made for platform engineers, SREs, and observability architects evaluating Prometheus long-term storage and remote write integration options.**

Let's make metrics infrastructure choices more open, cardinality-aware, and honestly scoped. 🚀
