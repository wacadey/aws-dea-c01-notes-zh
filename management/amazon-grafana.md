# Amazon Managed Grafana

**Tags:** `#core` `#exam-tip`

**Amazon Managed Grafana** 是全托管服务，用于可视化和分析来自 AWS 及外部数据源的指标和日志。基于开源 **Grafana**，自动扩展，内置安全能力并与 AWS 深度集成。

## 核心功能（Key Features）

| 功能 | 说明 |
|---------|---------|
| **托管服务** | 全托管、自动扩展，由 AWS 打补丁 |
| **身份认证** | **IAM Identity Center**（SSO）或 **SAML** |
| **加密** | 传输中 + 静态加密；可选用 **KMS** 管理密钥 |
| **Dashboards** | 可自定义、可交互、可共享 |
| **告警（Alerts）** | 基于自定义查询的告警 → SNS、邮件等 |
| **计费** | 按工作区（workspace）的 **活跃用户数** 计费（编辑者/查看者分别计价） |

> 注：旧资料写"按活跃用户 + 数据摄入量 + Dashboard 数量计费"，实际 Managed Grafana 按活跃用户（editor/viewer）许可计费。

## AWS 数据源（AWS Data Sources） `#exam-tip`

| 数据源 | 使用场景 |
|------------|----------|
| **CloudWatch** | AWS 资源指标和日志 |
| **OpenSearch** | 日志分析与搜索 |
| **Timestream** | IoT 和运维类时序数据 |
| **Athena** | 用 SQL 查询 S3 数据 |
| **Redshift** | 数据仓库分析 |
| **X-Ray** | 分布式应用追踪（tracing） |
| **Prometheus (AMP)** | 容器/Kubernetes 指标 |

## 外部集成（External Integrations）

- **云平台**：GitHub、Google Cloud、Azure Monitor
- **数据库**：MySQL、PostgreSQL、Redis
- **可观测性**：OpenTelemetry、JSON、Prometheus
- 支持 **50+ 数据源插件**

## 使用场景（Use Cases）

- **基础设施监控**：AWS 资源健康与性能看板
- **安全监控**：整合 CloudTrail、GuardDuty、Config 数据
- **应用监控**：X-Ray 追踪 + CloudWatch 指标
- **日志分析**：可视化 OpenSearch + CloudWatch Logs

## Grafana 与 CloudWatch Dashboards 对比 `#exam-tip`

| 维度 | **Managed Grafana** | **CloudWatch Dashboards** |
|--------|-------------------|-------------------------|
| **数据源** | 50+（AWS + 外部） | 仅 CloudWatch |
| **最适合** | 多数据源统一视图 | AWS 原生监控 |
| **身份认证** | IAM Identity Center / SAML | IAM |
| **成本** | 按活跃用户 | 按每个 Dashboard 每月 |

## 考试要点（Exam Tips） `#exam-tip`

- Grafana = **多数据源可视化**（不只是 AWS）
- 题目提到 **多个数据源** 或 **开源看板** → 选 Grafana
- 与 **Amazon Managed Service for Prometheus (AMP)** 集成做容器监控
- 用户管理用 **IAM Identity Center**（SSO），不是直接用 IAM 用户
- 只涉及 AWS 指标 → CloudWatch Dashboards 可能就够了

## 易错点（Gotchas） `#gotcha`

- 本身不是监控工具，只负责 **可视化** 其他来源的数据
- 按 **活跃用户** 计费，而不是按资源，大团队成本可能较高
- 必须用 IAM Identity Center 或 SAML，不能用 IAM 用户名/密码登录

## 相关主题（Related Topics）
- [Amazon CloudWatch](./amazon-cloudwatch.md) - 主要的 AWS 监控服务 + 数据源
- [Amazon OpenSearch](../analytics/amazon-opensearch.md) - 日志分析数据源
