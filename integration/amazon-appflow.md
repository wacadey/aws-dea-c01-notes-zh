# Amazon AppFlow

**Tags:** `#core` `#exam-tip`

全托管集成服务，用于 **在 SaaS 应用和 AWS 服务之间安全地传输数据**，无需自己开发 API 连接器。无代码/低代码，系统管理员和业务分析师也能直接用。

## 核心概念（Key Concepts） `#core`

- **数据源（Sources）**：Salesforce、SAP、Zendesk、Slack、ServiceNow 等 SaaS 应用
- **目标（Destinations）**：**Amazon S3**、**Amazon Redshift**、**Snowflake**、**Salesforce**
- **双向（Bidirectional）**：也能把数据写回 SaaS 目标

## Flow 触发方式（Flow Triggers） `#exam-tip`

| 触发类型 | 说明 |
|---|---|
| **On Demand** | 手动触发 |
| **On Event** | SaaS 端发生事件时自动运行（如 Salesforce 新增一条记录） |
| **On Schedule** | 按固定周期运行（每天、每周等） |

## 数据传输功能（Data Transfer Features）

### 增量传输（Incremental Transfers） `#exam-tip`
- 只传输上次成功运行以来 **新增或变更** 的记录
- 基于 **源端时间戳字段**（如 `CreatedDate`）
- 减少数据量和成本

### 数据转换（Data Transformation）
- 按条件 **过滤（Filter）** 数据
- 传输前 **校验（Validate）** 数据质量
- 内置功能，简单转换无需外部 ETL

## 安全（Security） `#important`

| 功能 | 说明 |
|---|---|
| **加密** | AWS 托管密钥或 **客户托管 KMS 密钥（customer-managed KMS keys）** |
| **传输** | 经公网加密传输，**或** 通过 **AWS PrivateLink** 私有传输 |
| **KMS 集成** | AppFlow 会给 KMS 密钥附加资源策略以获得访问权限 |

## 何时使用 AppFlow（When to Use AppFlow） `#exam-tip`

| 场景 | 用 AppFlow？ |
|---|---|
| SaaS 数据摄取到 S3/Redshift | **是**，主要用途 |
| Salesforce 数据进数据仓库 | **是** |
| 自定义 API 集成 | 否，用 Lambda 或 API Gateway |
| 实时流处理 | 否，用 Kinesis |
| 数据库到数据库迁移 | 否，用 DMS |

## 考试要点（Exam Tips） `#exam-tip`

- 题目出现 **"SaaS 到 AWS"** → **AppFlow**
- AppFlow 支持 **PrivateLink** 私有传输（不走公网）
- **增量传输** 能降低成本，可能和全量加载对比着考
- 无需写代码，这是和基于 Lambda 方案的区别
- 支持 **Snowflake** 作为目标（不只是 AWS 服务）

## 易错点（Gotchas） `#gotcha`

- AppFlow 用于 **SaaS 数据集成**，不是数据库迁移（那是 DMS）
- 不是实时流服务，流处理用 Kinesis
- 转换能力有限，复杂 ETL 用 **AWS Glue**
- 不能直接连接本地（on-premises）数据库

## 相关主题（Related Topics）
- [Amazon S3](../storage/amazon-s3.md) - 对象存储目标
- [Amazon Redshift](../databases/amazon-redshift.md) - 数据仓库目标
- [Amazon EventBridge](./amazon-eventbridge.md) - 事件驱动架构
