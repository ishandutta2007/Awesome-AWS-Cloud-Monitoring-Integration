# Awesome-AWS-Cloud-Monitoring-Integration

# Awesome AWS Cloud Monitoring Integration [![Awesome](https://awesome.re)](https://awesome.re)

Top AWS Cloud Monitoring Integration (Opensource) 🌟 Star if you like it! 🌟

A curated list of the best open-source AWS cloud monitoring integration software, CloudWatch metrics exporters & OpenTelemetry AWS Distros (YACE / AWS Distro for OpenTelemetry), full-stack observability & log/trace analytics suites (Grafana / SigNoz / OpenSearch), AWS FinOps & cloud cost monitoring platforms (OpenCost / Komiser / Cloud Custodian alternatives), AWS security posture & CloudTrail auditing tools (Prowler / Steampipe), and commercial SaaS AWS monitoring platforms.

## Contents

- [Open-Source Software](#open-source-software)
  - [AWS CloudWatch Exporters & OpenTelemetry AWS Collectors](#aws-cloudwatch-exporters--opentelemetry-aws-collectors)
  - [Full-Stack Open-Source Observability & AWS Telemetry Suites (Datadog / New Relic Alternatives)](#full-stack-open-source-observability--aws-telemetry-suites-datadog--new-relic-alternatives)
  - [AWS Log Shippers, CloudTrail, VPC Flow Logs & S3 Analytics Pipelines](#aws-log-shippers-cloudtrail-vpc-flow-logs--s3-analytics-pipelines)
  - [AWS Cloud Cost Monitoring, FinOps & Resource Governance (CloudZero / Vantage Alternatives)](#aws-cloud-cost-monitoring-finops--resource-governance-cloudzero--vantage-alternatives)
  - [AWS Security Posture, Compliance & SQL Cloud Querying (Prowler / Steampipe)](#aws-security-posture-compliance--sql-cloud-querying-prowler--steampipe)
  - [AWS Local Emulation & Synthetic Monitoring Tools](#aws-local-emulation--synthetic-monitoring-tools)
- [SaaS / Hosted Platforms](#saas--hosted-platforms)
- [Contributing](#contributing)
- [License](#license)

---

## Open-Source Software

### AWS CloudWatch Exporters & OpenTelemetry AWS Collectors

* [YACE (Yet Another CloudWatch Exporter)](https://github.com) - High-performance open-source Prometheus exporter utilizing AWS GetMetricData APIs and tag-based auto-discovery to scrape CloudWatch metrics efficiently.
* [AWS Distro for OpenTelemetry (ADOT)](https://github.io) - AWS-supported, production-ready open-source distribution of OpenTelemetry collecting traces, metrics, and logs from EC2, ECS, EKS, and AWS Lambda. ([Source Code](https://github.com))
* [Prometheus CloudWatch Exporter](https://github.com) - Official open-source Prometheus exporter scraping Amazon CloudWatch metrics across EC2, RDS, ELB, S3, and SQS.
* [Grafana Alloy](https://grafana.com) - Open-source OpenTelemetry Collector distribution with native CloudWatch exporters, Prometheus scraping, Loki log shipping, and Pyroscope profiling. ([Source Code](https://github.com))
* [Telegraf (InfluxData AWS Plugins)](https://influxdata.com) - Plugin-driven open-source collection agent featuring native `cloudwatch`, `kinesis_consumer`, `ecs`, and `x509_cert` plugins for AWS telemetry. ([Source Code](https://github.com))

### Full-Stack Open-Source Observability & AWS Telemetry Suites (Datadog / New Relic Alternatives)

* [Grafana + Prometheus + Loki + Tempo](https://grafana.com) - Industry-standard open-source observability stack offering pre-built AWS CloudWatch, EC2, RDS, Lambda, and EKS dashboards and unified alerting. ([Source Code](https://github.com))
* [SigNoz](https://signoz.io) - Open-source OpenTelemetry APM, logs, metrics, and distributed tracing platform built on ClickHouse for monitoring EKS, ECS, and AWS Lambda microservices. ([Source Code](https://github.com))
* [OpenSearch](https://opensearch.org) - Community-driven open-source search, log analytics, and observability suite with native AWS integrations for CloudWatch Logs, CloudTrail, and Trace Analytics. ([Source Code](https://github.com))
* [Netdata](https://netdata.cloud) - Real-time, per-second infrastructure and container monitoring platform with zero-configuration collectors for EC2, RDS, EKS, and Linux kernel metrics. ([Source Code](https://github.com))
* [Uptrace](https://uptrace.dev) - Open-source OpenTelemetry APM tool providing distributed tracing, metrics, and logs across AWS serverless and containerized workloads. ([Source Code](https://github.com))

### AWS Log Shippers, CloudTrail, VPC Flow Logs & S3 Analytics Pipelines

* [Vector (Datadog)](https://vector.dev) - High-performance, memory-safe open-source observability pipeline written in Rust with native sources/sinks for AWS S3, CloudWatch Logs, Kinesis, SQS, and OpenSearch. ([Source Code](https://github.com))
* [Fluent Bit](https://fluentbit.io) - CNCF graduated ultra-fast log and metrics forwarder powering AWS FireLens for routing ECS, Fargate, and EKS container logs to CloudWatch, S3, and OpenSearch. ([Source Code](https://github.com))
* [Matano](https://matano.dev) - Open-source serverless security and observability lake for AWS ingesting CloudTrail, VPC Flow Logs, and S3 logs into Apache Iceberg tables. ([Source Code](https://github.com))

### AWS Cloud Cost Monitoring, FinOps & Resource Governance (CloudZero / Vantage Alternatives)

* [OpenCost](https://opencost.io) - CNCF open-source vendor-neutral cost monitoring tool for Amazon EKS and Kubernetes clusters allocating real-time compute, storage, and network spend. ([Source Code](https://github.com))
* [Cloud Custodian](https://cloudcustodian.io) - CNCF open-source rules engine for AWS fleet management, real-time CloudTrail event monitoring, automated cost-saving off-hours policies, and tag compliance. ([Source Code](https://github.com))
* [Komiser](https://komiser.io) - Open-source cloud-agnostic resource manager and FinOps dashboard providing visibility into AWS resource inventory, usage, and cost optimization opportunities. ([Source Code](https://github.com))
* [Infracost](https://infracost.io) - Open-source FinOps tool showing cloud cost estimates for Terraform AWS infrastructure changes directly inside pull requests. ([Source Code](https://github.com))

### AWS Security Posture, Compliance & SQL Cloud Querying (Prowler / Steampipe)

* [Prowler](https://prowler.com) - Leading open-source Cloud Security Posture Management (CSPM) platform performing hundreds of AWS security assessments, CIS/SOC2/HIPAA checks, and continuous monitoring. ([Source Code](https://github.com))
* [Steampipe & Powerpipe](https://steampipe.io) - Open-source SQL engine and dashboarding suite enabling engineers to query live AWS APIs (EC2, IAM, S3, RDS, CloudTrail) using standard SQL. ([Source Code](https://github.com))
* [CloudMapper](https://github.com) - Open-source tool developed by Duo Security for analyzing AWS accounts, auditing IAM/security posture, and generating network topology diagrams.

### AWS Local Emulation & Synthetic Monitoring Tools

* [LocalStack (Community Edition)](https://localstack.cloud) - Leading open-source cloud service emulator running a local AWS stack (CloudWatch, S3, Lambda, DynamoDB, SQS) in Docker for testing monitoring pipelines offline. ([Source Code](https://github.com))
* [Uptime Kuma](https://kuma.pet) - Self-hosted synthetic monitoring tool for tracking AWS Route 53, ALB, API Gateway, and CloudFront endpoint availability and latency. ([Source Code](https://github.com))

---

## SaaS / Hosted Platforms

* [Datadog AWS Integration](https://datadoghq.com) - Turnkey cloud observability integration ingesting metrics, logs, Lambda traces, EventBridge events, and Cloud Cost Management across 90+ AWS services with Watchdog AI.
* [Amazon CloudWatch & AWS X-Ray](https://amazon.com) - Native AWS observability and monitoring service collecting metrics, logs, distributed traces, synthetic canaries, and ML anomaly detection across AWS infrastructure.
* [New Relic AWS Integration](https://newrelic.com) - Cloud observability integration syncing AWS CloudWatch Metric Streams, Lambda telemetry, EKS metrics, and New Relic AI diagnostics in real time.
* [Dynatrace AWS Monitoring](https://dynatrace.com) - AI-powered AWS observability platform combining OneAgent instrumentation, CloudWatch metric streaming, Smartscape topology, and Davis AI root-cause analysis.
* [Grafana Cloud AWS Observability](https://grafana.comsolutions/aws/) - Managed observability solution featuring turnkey AWS dashboards, CloudWatch metric streaming, cost optimization controls, and Grafana Assistant AI.
* [Splunk Observability Cloud & Splunk App for AWS](https://splunk.com) - Enterprise monitoring and security analytics suite ingesting AWS CloudWatch, CloudTrail, VPC Flow Logs, and Kinesis Firehose streams at scale.
* [Sumo Logic AWS Observability](https://sumologic.com) - Cloud-native log management and observability solution delivering pre-built apps and hierarchical dashboards for EC2, ECS, EKS, RDS, Lambda, and CloudTrail.
* [LogicMonitor AWS Monitoring](https://logicmonitor.com) - Hybrid observability platform providing automated AWS resource discovery, CloudWatch metric ingestion, topology mapping, and Edwin AI alert correlation.
* [CloudZero](https://cloudzero.com) - Cloud cost intelligence and FinOps platform mapping AWS spend directly to engineering teams, products, features, and Kubernetes workloads with anomaly alerts.
