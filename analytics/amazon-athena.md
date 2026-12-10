# Amazon Athena

**Tags:** `#core` `#exam-tip`

Serverless 的交互式查询服务，**直接用 SQL 查询 Amazon S3 上的数据**。只按扫描的数据量付费（$5/TB）。与 **AWS Glue Data Catalog** 集成，用于管理表结构（schema）和元数据。

## 架构（Architecture） `#core`

```mermaid
graph LR
    S3[Amazon S3] --> GlueCatalog[Glue Data Catalog]
    GlueCatalog --> Athena[Amazon Athena]
    Athena --> QuickSight[QuickSight / BI Tools]
    Athena --> Federated[Federated Sources]
```

- **Serverless**：无需管理基础设施
- **Glue Data Catalog**：存储表定义、schema 和分区（partition）
- **Glue Crawlers**：自动发现 schema 并写入 Catalog
- 支持对 RDS、Redshift、DynamoDB 等数据源做 **联合查询（federated query）**

## 支持的数据格式（Supported Data Formats）

| 格式 | 类型 | 主要优势 |
|--------|------|-------------|
| **CSV/TSV** | 行式 | 简单、通用 |
| **JSON** | 半结构化 | 支持嵌套数据 |
| **Parquet** | 列式（columnar） | 查询性能最好、成本最低 |
| **ORC** | 列式 | 与 Parquet 类似，针对 Hive 优化 |
| **Avro** | 行式 | 支持 schema 演进，适合流式场景 |

> **最佳实践：** 用 **Parquet 或 ORC** 可获得最低成本和最佳性能 `#exam-tip`

- 查询 JSON 数据：用 **JSON SerDe** 库建表，即可直接查询（包括嵌套字段）

## 成本优化（Cost Optimization） `#exam-tip`

- **列式格式**（Parquet/ORC）：只扫描需要的列
- **压缩数据**：减少扫描字节数
- 在 S3 中 **对数据分区**（如按 `year/month/day`）：跳过无关分区
- **CTAS**（Create Table As Select）：转换格式、生成汇总表
- **查询结果复用（Query result reuse）**：缓存结果并设置过期时间
- **少量大文件 > 大量小文件**：性能更好

## 核心功能（Key Features）

### Workgroups
- 按工作组隔离用户、查询和 **成本控制**
- 可为每个 workgroup 设置 **数据扫描上限**，超限后自动停止查询 `#exam-tip`
- 查询历史和访问权限相互独立

### 联合查询（Federated Queries）
- 一条 SQL 跨 **多个数据源**（RDS、Redshift、DynamoDB、S3）查询
- 使用 **数据源连接器（data source connector）**（基于 Lambda）
- 无需 ETL，原地查询

### ACID 事务（Apache Iceberg）
- 支持对 S3 数据执行 **INSERT、UPDATE、DELETE、MERGE**
- **时间旅行查询（time travel）**：查看任意时间点的数据，可回滚到历史版本
- **Schema 演进（schema evolution）**：修改 schema 无需重写数据
- 用 `OPTIMIZE` 命令合并小文件

### Athena Notebooks
- 交互式 **Apache Spark** 环境（Python）
- SQL 查询 + 计算 + 可视化放在一起
- 适合迭代式数据探索

### 用户自定义函数（UDF, User Defined Functions）
- 通过 **AWS Lambda** 实现自定义函数
- 用自定义逻辑扩展 SQL（如地理空间索引）

### MSCK REPAIR TABLE
- 让分区元数据与 S3 实际目录结构保持同步
- 在 Glue 之外新增分区后需要执行 `#exam-tip`

## 安全（Security）

- **IAM** 策略控制查询和数据访问
- **S3 存储桶策略（bucket policy）** 控制数据层访问
- **静态加密（encryption at rest）**：SSE-S3、SSE-KMS、CSE
- **传输加密（encryption in transit）**：SSL/TLS
- **Lake Formation** 提供列/行/单元格级的细粒度安全控制

## 使用场景（Use Cases）

- **日志分析**：CloudTrail、VPC Flow Logs、ALB 日志
- **成本与用量报告**：查询 S3 中的 AWS 账单数据
- **BI 与报表**：与 QuickSight、Tableau 集成
- **数据湖探索**：对原始数据做即席（ad-hoc）查询
- **联合分析**：跨数据源查询，无需 ETL

## 考试要点（Exam Tips） `#exam-tip`

- Athena **按扫描的 TB 数计费**：列式 + 压缩 + 分区 = 成本最低
- **Workgroup 数据扫描上限** 防止查询成本失控
- 用 **MSCK REPAIR TABLE** 同步新分区
- **联合查询** 免去为跨源分析而搬移数据
- 格式转换和创建优化表首选 **CTAS**
- **Apache Iceberg** 为 S3 数据湖提供 ACID 事务
- Athena **不能** 直接查询 Kinesis Data Streams（用 Firehose → S3 → Athena）

## 易错点（Gotchas） `#gotcha`

- 小文件过多会降低性能：用 CTAS 或 Glue 合并
- CSV/JSON = 全量扫描 = 贵；尽量用列式格式
- 分区元数据必须在 Glue Catalog 中：S3 新增目录后要执行 `MSCK REPAIR TABLE` 或运行 crawler
- Workgroup 上限是按 workgroup 计，不是按单个查询
- 联合查询需要在自己账号中部署 Lambda 连接器

## 相关主题（Related Topics）
- [AWS Glue](./aws-glue.md) - Serverless ETL 与 Data Catalog
- [Amazon S3](../storage/amazon-s3.md) - 对象存储
- [AWS Lake Formation](./aws-lake-formation.md) - 数据湖治理
- [Amazon Redshift](../databases/amazon-redshift.md) - 数据仓库
