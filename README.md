<div align="center">

![Awesome AWS Cloud Monitoring Integration Banner](assets/banner.svg)

# ☁️ Awesome AWS Cloud Monitoring Integration

<p>
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

**A curated list of the best open-source AWS cloud monitoring integrations, CloudWatch metrics exporters, OpenTelemetry AWS collectors, full-stack observability suites, AWS FinOps & cost monitoring tools, cloud security posture (CSPM) platforms, and commercial SaaS AWS monitoring solutions.** 🌟 *Star this repo if you find it useful!* 🌟

</div>

---

## 📑 Contents

- [🛠️ Open-Source Software](#️-open-source-software)
  - [📡 AWS CloudWatch Exporters & OpenTelemetry AWS Collectors](#-aws-cloudwatch-exporters--opentelemetry-aws-collectors)
  - [🔭 Full-Stack Open-Source Observability & AWS Telemetry Suites](#-full-stack-open-source-observability--aws-telemetry-suites)
  - [🪵 AWS Log Shippers, CloudTrail, VPC Flow Logs & S3 Analytics Pipelines](#-aws-log-shippers-cloudtrail-vpc-flow-logs--s3-analytics-pipelines)
  - [💰 AWS Cloud Cost Monitoring, FinOps & Resource Governance](#-aws-cloud-cost-monitoring-finops--resource-governance)
  - [🛡️ AWS Security Posture, Compliance & SQL Cloud Querying](#️-aws-security-posture-compliance--sql-cloud-querying)
  - [🧪 AWS Local Emulation & Synthetic Monitoring Tools](#-aws-local-emulation--synthetic-monitoring-tools)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
  - [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)
- [🤝 Contributing](#-contributing)
- [📄 License](#-license)

---

## 🛠️ Open-Source Software

> *All open-source repositories below are sorted by GitHub Stars_Count (descending).*

### 📡 AWS CloudWatch Exporters & OpenTelemetry AWS Collectors

* **[Telegraf (InfluxData AWS Plugins)](https://www.influxdata.com/time-series-platform/telegraf/)** [![GitHub_Stars](https://img.shields.io/github/stars/influxdata/telegraf?style=social&color=white)](https://github.com/influxdata/telegraf/stargazers) - Plugin-driven open-source collection agent featuring native `cloudwatch`, `kinesis_consumer`, `ecs`, and `x509_cert` plugins for AWS telemetry.
* **[OpenTelemetry Collector](https://opentelemetry.io/docs/collector/)** [![GitHub_Stars](https://img.shields.io/github/stars/open-telemetry/opentelemetry-collector?style=social&color=white)](https://github.com/open-telemetry/opentelemetry-collector/stargazers) - Vendor-agnostic open-source telemetry pipeline receiving, processing, and exporting AWS metrics, logs, and traces across EC2, ECS, EKS, and Lambda.
* **[Grafana Alloy](https://grafana.com/oss/alloy-opentelemetry-collector/)** [![GitHub_Stars](https://img.shields.io/github/stars/grafana/alloy?style=social&color=white)](https://github.com/grafana/alloy/stargazers) - Open-source OpenTelemetry Collector distribution with native CloudWatch exporters, Prometheus scraping, Loki log shipping, and Pyroscope profiling.
* **[YACE (Yet Another CloudWatch Exporter)](https://github.com/nerdswords/yet-another-cloudwatch-exporter)** [![GitHub_Stars](https://img.shields.io/github/stars/nerdswords/yet-another-cloudwatch-exporter?style=social&color=white)](https://github.com/nerdswords/yet-another-cloudwatch-exporter/stargazers) - High-performance open-source Prometheus exporter utilizing AWS `GetMetricData` APIs and tag-based auto-discovery to scrape CloudWatch metrics efficiently.
* **[Prometheus CloudWatch Exporter](https://github.com/prometheus/cloudwatch_exporter)** [![GitHub_Stars](https://img.shields.io/github/stars/prometheus/cloudwatch_exporter?style=social&color=white)](https://github.com/prometheus/cloudwatch_exporter/stargazers) - Official open-source Prometheus exporter scraping Amazon CloudWatch metrics across EC2, RDS, ELB, S3, and SQS.
* **[AWS Distro for OpenTelemetry (ADOT)](https://aws-otel.github.io/)** [![GitHub_Stars](https://img.shields.io/github/stars/aws-observability/aws-otel-collector?style=social&color=white)](https://github.com/aws-observability/aws-otel-collector/stargazers) - AWS-supported, production-ready open-source distribution of OpenTelemetry collecting traces, metrics, and logs from EC2, ECS, EKS, and AWS Lambda.

### 🔭 Full-Stack Open-Source Observability & AWS Telemetry Suites

* **[Netdata](https://www.netdata.cloud/)** [![GitHub_Stars](https://img.shields.io/github/stars/netdata/netdata?style=social&color=white)](https://github.com/netdata/netdata/stargazers) - Real-time, per-second infrastructure and container monitoring platform with zero-configuration collectors for EC2, RDS, EKS, and Linux kernel metrics.
* **[Grafana + Prometheus + Loki + Tempo](https://grafana.com/)** [![GitHub_Stars](https://img.shields.io/github/stars/grafana/grafana?style=social&color=white)](https://github.com/grafana/grafana/stargazers) - Industry-standard open-source observability stack offering pre-built AWS CloudWatch, EC2, RDS, Lambda, and EKS dashboards and unified alerting.
* **[SigNoz](https://signoz.io/)** [![GitHub_Stars](https://img.shields.io/github/stars/SigNoz/signoz?style=social&color=white)](https://github.com/SigNoz/signoz/stargazers) - Open-source OpenTelemetry APM, logs, metrics, and distributed tracing platform built on ClickHouse for monitoring EKS, ECS, and AWS Lambda microservices.
* **[OpenSearch](https://opensearch.org/)** [![GitHub_Stars](https://img.shields.io/github/stars/opensearch-project/OpenSearch?style=social&color=white)](https://github.com/opensearch-project/OpenSearch/stargazers) - Community-driven open-source search, log analytics, and observability suite with native AWS integrations for CloudWatch Logs, CloudTrail, and Trace Analytics.
* **[Coroot](https://coroot.com/)** [![GitHub_Stars](https://img.shields.io/github/stars/coroot/coroot?style=social&color=white)](https://github.com/coroot/coroot/stargazers) - Open-source eBPF-based observability and APM platform delivering automated root-cause analysis, service maps, and SLO tracking for EKS and EC2 workloads.
* **[Uptrace](https://uptrace.dev/)** [![GitHub_Stars](https://img.shields.io/github/stars/uptrace/uptrace?style=social&color=white)](https://github.com/uptrace/uptrace/stargazers) - Open-source OpenTelemetry APM tool providing distributed tracing, metrics, and logs across AWS serverless and containerized workloads.

### 🪵 AWS Log Shippers, CloudTrail, VPC Flow Logs & S3 Analytics Pipelines

* **[Vector (Datadog)](https://vector.dev/)** [![GitHub_Stars](https://img.shields.io/github/stars/vectordotdev/vector?style=social&color=white)](https://github.com/vectordotdev/vector/stargazers) - High-performance, memory-safe open-source observability pipeline written in Rust with native sources/sinks for AWS S3, CloudWatch Logs, Kinesis, SQS, and OpenSearch.
* **[Fluent Bit](https://fluentbit.io/)** [![GitHub_Stars](https://img.shields.io/github/stars/fluent/fluent-bit?style=social&color=white)](https://github.com/fluent/fluent-bit/stargazers) - CNCF graduated ultra-fast log and metrics forwarder powering AWS FireLens for routing ECS, Fargate, and EKS container logs to CloudWatch, S3, and OpenSearch.
* **[Matano](https://www.matano.dev/)** [![GitHub_Stars](https://img.shields.io/github/stars/matanolabs/matano?style=social&color=white)](https://github.com/matanolabs/matano/stargazers) - Open-source serverless security and observability lake for AWS ingesting CloudTrail, VPC Flow Logs, and S3 logs into Apache Iceberg tables.

### 💰 AWS Cloud Cost Monitoring, FinOps & Resource Governance

* **[Infracost](https://www.infracost.io/)** [![GitHub_Stars](https://img.shields.io/github/stars/infracost/infracost?style=social&color=white)](https://github.com/infracost/infracost/stargazers) - Open-source FinOps tool showing cloud cost estimates for Terraform AWS infrastructure changes directly inside pull requests.
* **[OpenCost](https://www.opencost.io/)** [![GitHub_Stars](https://img.shields.io/github/stars/opencost/opencost?style=social&color=white)](https://github.com/opencost/opencost/stargazers) - CNCF open-source vendor-neutral cost monitoring tool for Amazon EKS and Kubernetes clusters allocating real-time compute, storage, and network spend.
* **[Cloud Custodian](https://cloudcustodian.io/)** [![GitHub_Stars](https://img.shields.io/github/stars/cloud-custodian/cloud-custodian?style=social&color=white)](https://github.com/cloud-custodian/cloud-custodian/stargazers) - CNCF open-source rules engine for AWS fleet management, real-time CloudTrail event monitoring, automated cost-saving off-hours policies, and tag compliance.
* **[Komiser](https://www.komiser.io/)** [![GitHub_Stars](https://img.shields.io/github/stars/tailwarden/komiser?style=social&color=white)](https://github.com/tailwarden/komiser/stargazers) - Open-source cloud-agnostic resource manager and FinOps dashboard providing visibility into AWS resource inventory, usage, and cost optimization opportunities.

### 🛡️ AWS Security Posture, Compliance & SQL Cloud Querying

* **[Prowler](https://prowler.com/)** [![GitHub_Stars](https://img.shields.io/github/stars/prowler-cloud/prowler?style=social&color=white)](https://github.com/prowler-cloud/prowler/stargazers) - Leading open-source Cloud Security Posture Management (CSPM) platform performing hundreds of AWS security assessments, CIS/SOC2/HIPAA checks, and continuous monitoring.
* **[Steampipe](https://steampipe.io/)** [![GitHub_Stars](https://img.shields.io/github/stars/turbot/steampipe?style=social&color=white)](https://github.com/turbot/steampipe/stargazers) - Open-source SQL engine and dashboarding suite enabling engineers to query live AWS APIs (EC2, IAM, S3, RDS, CloudTrail) using standard SQL.
* **[CloudQuery](https://www.cloudquery.io/)** [![GitHub_Stars](https://img.shields.io/github/stars/cloudquery/cloudquery?style=social&color=white)](https://github.com/cloudquery/cloudquery/stargazers) - High-performance open-source ELT framework syncing AWS cloud asset inventory and security configurations into PostgreSQL, Snowflake, or BigQuery for posture analytics.
* **[CloudMapper](https://github.com/duo-labs/cloudmapper)** [![GitHub_Stars](https://img.shields.io/github/stars/duo-labs/cloudmapper?style=social&color=white)](https://github.com/duo-labs/cloudmapper/stargazers) - Open-source tool developed by Duo Security for analyzing AWS accounts, auditing IAM/security posture, and generating network topology diagrams.

### 🧪 AWS Local Emulation & Synthetic Monitoring Tools

* **[Uptime Kuma](https://uptime.kuma.pet/)** [![GitHub_Stars](https://img.shields.io/github/stars/louislam/uptime-kuma?style=social&color=white)](https://github.com/louislam/uptime-kuma/stargazers) - Self-hosted synthetic monitoring tool for tracking AWS Route 53, ALB, API Gateway, and CloudFront endpoint availability and latency.
* **[LocalStack (Community Edition)](https://www.localstack.cloud/)** [![GitHub_Stars](https://img.shields.io/github/stars/localstack/localstack?style=social&color=white)](https://github.com/localstack/localstack/stargazers) - Leading open-source cloud service emulator running a local AWS stack (CloudWatch, S3, Lambda, DynamoDB, SQS) in Docker for testing monitoring pipelines offline.

---

## ☁️ SaaS / Hosted Platforms

### 📊 Sector Overview & Market Dynamics

The global cloud monitoring market is valued at approximately **$4.3B–$4.5B in 2026** (up from ~$3.7B in 2025), while the broader enterprise observability platforms market reaches **$10.4B–$11.9B**. The sector exhibits **moderate concentration with a consolidated top tier**—led by hyperscalers (AWS, Azure, GCP) and major platforms (Datadog, Cisco/Splunk, Dynatrace, New Relic)—while remaining **fragmented at the specialized edge** with niche FinOps, data observability, and OpenTelemetry-native tools.

| Platform | Description | Starting Paid Pricing | Free Tier / Trial Limits | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| [Amazon CloudWatch & AWS X-Ray](https://aws.amazon.com/cloudwatch/) | Native AWS observability and monitoring service collecting metrics, logs, distributed traces, synthetic canaries, and ML anomaly detection across AWS infrastructure. | $0.30/custom metric/month & $0.50/GB log ingestion (pay-as-you-go, no platform fee) | Permanent free tier: 10 custom metrics, 10 alarms, 5 GB log ingestion/storage, 1M API requests, 3 dashboards/month | ~$100B+ AWS annual revenue (Amazon market cap ~$2T+) |
| [Datadog AWS Integration](https://www.datadoghq.com/) | Turnkey cloud observability integration ingesting metrics, logs, Lambda traces, EventBridge events, and Cloud Cost Management across 90+ AWS services with Watchdog AI. | $15/host/month (Infrastructure Pro, billed annually; $18 on-demand) | Permanent free tier: up to 5 hosts, 1-day metric retention, 100 custom metrics | ~$40B–$50B+ market cap; ~$4.3B ARR (2026) |
| [Splunk Observability Cloud & Splunk App for AWS](https://www.splunk.com/) | Enterprise monitoring and security analytics suite ingesting AWS CloudWatch, CloudTrail, VPC Flow Logs, and Kinesis Firehose streams at scale. | $15/host/month (Infrastructure Monitoring, billed annually; $60/host APM + Infra) | Permanent Free Edition: up to 15 hosts with core observability features (no time limit) | $28B acquisition by Cisco; ~$3.9B–$4.2B ARR |
| [Dynatrace AWS Monitoring](https://www.dynatrace.com/) | AI-powered AWS observability platform combining OneAgent instrumentation, CloudWatch metric streaming, Smartscape topology, and Davis AI root-cause analysis. | ~$0.04/host-hour (~$29/host/month for Infrastructure Monitoring) | 15-day free trial (no permanent free tier) | ~$11.5B–$13.6B enterprise value; ~$2.02B FY26 revenue |
| [Grafana Cloud AWS Observability](https://grafana.com/solutions/aws/) | Managed observability solution featuring turnkey AWS dashboards, CloudWatch metric streaming, cost optimization controls, and Grafana Assistant AI. | $19/month platform fee + usage (Pro tier) | Permanent free tier: 10,000 active metric series, 50 GB each of logs/traces/profiles/month, 14-day retention, 3 active users | $9B valuation (Series E, 2026); ~$400M–$600M ARR |
| [New Relic AWS Integration](https://newrelic.com/) | Cloud observability integration syncing AWS CloudWatch Metric Streams, Lambda telemetry, EKS metrics, and New Relic AI diagnostics in real time. | $10/month (1st full platform user, Standard Edition) + $0.40/GB ingest overage | Permanent free tier: 100 GB/month data ingest, 1 full platform user, unlimited basic users, 8-day retention | $6.5B PE buyout valuation; ~$1.0B annual revenue |
| [LogicMonitor AWS Monitoring](https://www.logicmonitor.com/) | Hybrid observability platform providing automated AWS resource discovery, CloudWatch metric ingestion, topology mapping, and Edwin AI alert correlation. | $16/hybrid unit/month (LM Essentials; $27/unit LM Advanced) | 15-day free trial across all plan tiers (no permanent free tier) | ~$2.4B valuation; ~$200M+ estimated annual revenue |
| [Sumo Logic AWS Observability](https://www.sumologic.com/) | Cloud-native log management and observability solution delivering pre-built apps and hierarchical dashboards for EC2, ECS, EKS, RDS, Lambda, and CloudTrail. | ~$2.00–$3.14/TB scanned (Cloud Flex credit-based model) | Permanent free tier: 500 MB/day, 3 users, 4–7 days retention (plus 30-day trial up to 1 GB/day, 20 users) | $1.7B PE buyout valuation; ~$300M annual revenue |
| [CloudZero](https://www.cloudzero.com/) | Cloud cost intelligence and FinOps platform mapping AWS spend directly to engineering teams, products, features, and Kubernetes workloads with anomaly alerts. | $19/month per $1K of monitored cloud spend (~1.9% of monitored AWS spend) | 30-to-60 day guided PoC/pilot for qualified buyers (no permanent free tier) | $118M total funding ($56M Series C; valuation undisclosed) |

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-AWS-Cloud-Monitoring-Integration&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-AWS-Cloud-Monitoring-Integration&type=date&legend=top-left)

---

## 💖 Support

Thank you for visiting **Awesome AWS Cloud Monitoring Integration**! 🙏 If this curated list helped you discover the right AWS observability, CloudWatch, or FinOps tool:

- ⭐ **Star** this repository to help others find it
- 🍴 **Fork** it to customize your own monitoring stack
- 📢 **Share** it with your DevOps, SRE, and Cloud Engineering teams
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)** to support ongoing maintenance and research!

---

## 🤝 Contributing

Contributions are always welcome! Feel free to open a pull request or submit an issue to add new open-source AWS monitoring tools, update Stars_Counts, or improve documentation.

---

## 📄 License

This repository is licensed under the terms of the [LICENSE](LICENSE) file.
