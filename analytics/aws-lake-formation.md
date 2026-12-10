# AWS Lake Formation

**Tags:** `#core` `#exam-tip`

用于在 Amazon S3 上 **构建、保护和管理数据湖** 的托管服务。在 **AWS Glue Data Catalog** 之上提供 **集中式治理（centralized governance）**，支持列/行/单元格级的细粒度访问控制。

## 架构（Architecture） `#core`

```mermaid
graph TD
    LF[Lake Formation] --> GlueCatalog[Glue Data Catalog<br/>Metadata]
    LF --> S3[Amazon S3<br/>Data Storage]
    LF --> Permissions[Fine-Grained Permissions<br/>Column / Row / Cell]
    Athena[Athena] --> LF
    Redshift[Redshift Spectrum] --> LF
    EMR[EMR] --> LF
    Glue[Glue ETL] --> LF
```

- 构建 **在** Glue Data Catalog **之上**
- 统一管理 Athena、Redshift Spectrum、EMR、Glue 的权限
- 用 **统一的权限模型** 取代复杂的 S3 存储桶策略 + IAM 策略

## 细粒度访问控制（Fine-Grained Access Control） `#exam-tip`

| 级别 | 说明 | 示例 |
|-------|-------------|---------|
| **列级（Column-level）** | 限制访问特定列 | 对分析师隐藏 PII 列 |
| **行级（Row-level）** | 通过数据过滤器（data filter）过滤行 | 各团队只能看本区域数据 |
| **单元格级（Cell-level）** | 列 + 行限制组合 | 最细粒度，精确到具体单元格 |

- 在 Lake Formation 中定义（不是在 IAM 或 S3 策略里）
- 在 **所有集成服务** 中一致生效
- 行/单元格级限制使用 **数据过滤器（data filters）**

## 数据湖管理员角色（Data Lake Administrator Role）

- **注册 S3 位置** 作为数据湖存储
- **管理 Data Catalog**：数据库、表
- 为用户和角色 **授予/撤销权限**
- **运行工作流（workflow）** 做数据摄取和转换
- **查看 CloudTrail 日志** 满足审计合规

## 数据共享（Data Sharing） `#exam-tip`

- 跨 **AWS 账号** 和 **AWS Organizations** 共享数据集
- 支持 **外部联合身份（external federated identities）**
- 通过 **IAM 主体（principal）** + **数据过滤器** 控制
- 在列/行级别限制共享的数据
- 实现安全的跨账号分析

## 与 Glue Data Catalog 的集成

- Lake Formation 在 Glue Data Catalog 基础上 **扩展** 了安全策略
- 对 **Catalog 对象** 授权：表、列、分区
- **元数据治理** 与访问控制策略保持一致
- Lake Formation 权限 + 传统 IAM = **混合访问模式（hybrid access）**
- 混合访问模式便于 **逐步** 把权限迁移到 Lake Formation 管理

## 数据导入蓝图（Data Import Blueprints）

- 从数据库导入数据的预置模板：
  - **MySQL、PostgreSQL、SQL Server、MariaDB、Oracle**
  - 来源：Amazon RDS、EC2、本地（on-premises）
- 简化数据湖的初始数据填充

## Governed Tables（2025 年 1 月起弃用）

- 曾在 S3 数据上强制 **ACID 事务**
- **已弃用**：迁移到其他方案（如通过 Athena 使用 Apache Iceberg）
- Lake Formation 仍继续提供列/行/单元格级安全 `#gotcha`

## 安全与合规（Security & Compliance）

- **静态加密和传输加密**
- **IAM 集成** 做身份管理
- **CloudTrail** 记录审计日志
- 合规：**GDPR、HIPAA、SOC 2**
- 混合访问：Lake Formation 权限 + IAM 策略

## 考试要点（Exam Tips） `#exam-tip`

- **细粒度访问**（列/行/单元格）是考试中 Lake Formation 的头号考点
- Lake Formation **集中管理** 权限，不必再分别管理 S3 + IAM + Glue 策略
- **跨账号共享** 用 Lake Formation（不是 S3 存储桶策略）
- Lake Formation 位于 Glue Data Catalog **之上**，不是替代品
- **数据过滤器** 实现行级和单元格级安全
- **蓝图（Blueprints）** 简化从关系型数据库导入 S3
- 掌握 **数据湖管理员** 角色的职责

## 易错点（Gotchas） `#gotcha`

- 对 S3 的直接访问，Lake Formation 权限 **不能取代** S3 存储桶策略
- **Governed Tables 已弃用**（2025 年 1 月），考试中不要选它
- 必须先 **注册 S3 位置**，Lake Formation 才能管理
- 混合访问模式容易混淆：Lake Formation 和 IAM 策略同时生效
- Lake Formation ≠ Glue Data Catalog（Lake Formation 是在其之上加的治理层）

## 相关主题（Related Topics）
- [AWS Glue](./aws-glue.md) - ETL 与 Data Catalog
- [Amazon S3](../storage/amazon-s3.md) - 数据湖存储
- [AWS IAM](../security/aws-iam.md) - 身份与访问管理
- [Amazon Athena](./amazon-athena.md) - 用 SQL 查询 S3 数据
