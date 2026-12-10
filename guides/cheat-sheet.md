# 速查表（Quick Reference Cheat Sheet）

**Tags:** `#important` `#exam-tip`

## AWS 服务选型（AWS Service Selection）

| 场景 | 服务 |
|----------|---------|
| 基于 Apache Spark 的 Serverless ETL | AWS Glue |
| 需要自定义配置的大规模 Spark/Hadoop | Amazon EMR |
| 用 SQL/Java 做实时流处理 | Amazon Managed Service for Apache Flink |
| 近实时投递到 S3/Redshift/OpenSearch | Amazon Data Firehose |
| 自定义实时流处理（KCL） | Kinesis Data Streams |
| 托管的 Apache Kafka | Amazon MSK |
| Serverless 事件驱动处理 | AWS Lambda |
| 大规模批处理 | AWS Batch |
| Serverless 工作流编排 | AWS Step Functions |
| 托管的 Apache Airflow（复杂 DAG） | Amazon MWAA |
| SaaS 数据集成（Salesforce 等） | Amazon AppFlow |
| AWS 服务之间的事件路由 | Amazon EventBridge |
| 数据湖对象存储 | Amazon S3 |
| 数据仓库（列式、PB 级） | Amazon Redshift |
| NoSQL 键值存储（毫秒级延迟） | Amazon DynamoDB |
| 托管关系型数据库 | Amazon RDS / Aurora |
| 在 S3 上跑 Serverless SQL | Amazon Athena |
| 数据湖治理（列/行级安全） | AWS Lake Formation |
| 搜索与日志分析 | Amazon OpenSearch |
| 兼容 MongoDB 的文档数据库 | Amazon DocumentDB |
| 兼容 Cassandra 的宽列数据库 | Amazon Keyspaces |
| 图数据库（关系查询） | Amazon Neptune |
| 兼容 Redis 的内存数据库 | Amazon MemoryDB for Redis |
| BI 仪表板与可视化 | Amazon QuickSight |
| 带 CDC 的数据库迁移 | AWS DMS |
| 文件/对象传输 | AWS DataSync |
| 离线传输海量数据 | AWS Snow Family |
| SFTP/FTPS 文件传输 | AWS Transfer Family |
| 检测 S3 中的 PII | Amazon Macie |
| 存储并轮换密钥/凭证（secrets） | AWS Secrets Manager |
| 加密密钥管理 | AWS KMS |

> 注：Kinesis Data Firehose 已更名为 Amazon Data Firehose（下方 mermaid 图中保留旧名）。

## 数据管道架构流程（Data Pipeline Architecture Flow）

```mermaid
graph LR
 subgraph sources [Data Sources]
  S1[Databases]
  S2[SaaS Apps]
  S3[Streams/Logs]
  S4[Files/Objects]
 end

 subgraph ingestion [Ingestion Layer]
  I1[DMS]
  I2[AppFlow]
  I3["Kinesis / MSK"]
  I4["DataSync / S3"]
 end

 subgraph processing [Processing Layer]
  P1[AWS Glue]
  P2[Amazon EMR]
  P3[Apache Flink]
  P4[Lambda]
 end

 subgraph storage [Storage Layer]
  ST1["S3 Data Lake"]
  ST2[Redshift]
  ST3[DynamoDB]
 end

 subgraph analytics [Analytics Layer]
  A1[Athena]
  A2[QuickSight]
  A3[OpenSearch]
 end

 S1 --> I1
 S2 --> I2
 S3 --> I3
 S4 --> I4

 I1 --> P1
 I2 --> P1
 I3 --> P3
 I4 --> P1

 P1 --> ST1
 P2 --> ST1
 P3 --> ST1
 P4 --> ST3

 ST1 --> A1
 ST2 --> A2
 ST1 --> A3
 ST1 --> ST2
```

## ETL 服务选型决策树（ETL Service Selection Decision Tree） `#exam-tip`

```mermaid
graph TB
 A[Need to Process Data] --> B{Batch or Streaming?}

 B -->|Batch| C{Serverless?}
 B -->|Streaming| D{Processing Complexity?}

 C -->|Yes| E{Data Size?}
 C -->|No| F[Amazon EMR - Full Spark/Hadoop control]

 E -->|Small files| G["Lambda + Python Shell"]
 E -->|Medium/Large| H{Need custom Spark?}

 H -->|Simple ETL| I["AWS Glue - Serverless Spark ETL"]
 H -->|Complex Spark| F

 D -->|Simple delivery to S3| J["Kinesis Data Firehose - Near real-time, no code"]
 D -->|SQL on streams| K["Managed Apache Flink - Real-time SQL/Java"]
 D -->|Custom consumers| L["Kinesis Data Streams - Custom KCL apps"]
 D -->|Need Kafka API| M["Amazon MSK - Managed Kafka"]

 A --> N{Orchestration Needed?}
 N -->|Simple sequential| O["AWS Step Functions - Serverless state machine"]
 N -->|Complex DAGs| P["Amazon MWAA - Managed Airflow"]
 N -->|Glue-only pipeline| Q["Glue Workflows - Integrated with Glue"]
```

## 数据库选型决策树（Database Selection Decision Tree） `#exam-tip`

```mermaid
graph TB
 A[Choose a Database] --> B{Data Model?}

 B -->|Relational SQL| C{Scale Requirements?}
 B -->|Key-Value| D["Amazon DynamoDB - Single-digit ms latency"]
 B -->|Document JSON| E["Amazon DocumentDB - MongoDB compatible"]
 B -->|Graph| F["Amazon Neptune - Relationship queries"]
 B -->|Wide-Column| G["Amazon Keyspaces - Cassandra compatible"]
 B -->|Search/Analytics| H["Amazon OpenSearch - Full-text search, logs"]
 B -->|In-Memory Cache| I["MemoryDB for Redis - Microsecond latency"]

 C -->|Standard workloads| J["Amazon RDS - MySQL, PostgreSQL, etc."]
 C -->|High performance, auto-scaling| K["Amazon Aurora - 5x MySQL, 3x PostgreSQL"]
 C -->|Data Warehouse petabyte-scale| L["Amazon Redshift - Columnar, MPP"]
```

## S3 存储类别决策树（S3 Storage Class Decision Tree） `#exam-tip`

```mermaid
graph TB
 A[S3 Storage Class?] --> B{Access Pattern?}

 B -->|Frequent access| C["S3 Standard - 99.99% availability"]
 B -->|Infrequent access| D{Multi-AZ needed?}
 B -->|Unknown/changing| E["S3 Intelligent-Tiering - Auto-tiering"]
 B -->|Archive| F{Retrieval Speed?}

 D -->|Yes| G["S3 Standard-IA - 99.9% avail, multi-AZ"]
 D -->|No, save cost| H["S3 One Zone-IA - Single AZ, 20% cheaper"]

 F -->|Milliseconds| I["Glacier Instant Retrieval"]
 F -->|Minutes to hours| J["Glacier Flexible Retrieval"]
 F -->|Hours to days, cheapest| K["Glacier Deep Archive - Lowest cost"]
```

## 流处理架构决策树（Streaming Architecture Decision Tree） `#exam-tip`

```mermaid
graph TB
 A[Need Streaming?] --> B{Requirements?}

 B -->|Simple delivery to S3/Redshift| C["Kinesis Data Firehose"]
 B -->|Custom real-time processing| D{Kafka ecosystem?}
 B -->|SQL on streaming data| E["Managed Apache Flink"]
 B -->|Event routing| F["Amazon EventBridge"]

 D -->|Yes, need Kafka API| G["Amazon MSK - Managed Kafka"]
 D -->|No, AWS-native| H["Kinesis Data Streams"]

 C --> C1["Min 60s buffer"]
 C --> C2["Built-in transforms"]
 C --> C3["Auto-scaling"]

 H --> H1["Manual shard mgmt"]
 H --> H2["KCL consumers"]
 H --> H3["7-day retention max"]

 G --> G1["Kafka topics/partitions"]
 G --> G2["Schema Registry"]
 G --> G3["Unlimited retention"]
```

> 注：图中部分说法已过时：Firehose 缓冲间隔现可配置为 0–900 秒（不再是最少 60 秒，但考试中仍按"近实时"看待）；Kinesis Data Streams 最长保留期是 **365 天**（默认 24 小时，不是最多 7 天）；Kinesis Data Streams 还有 On-Demand 模式，可自动扩缩容，无需手动管理分片。

## 迁移策略决策树（Migration Strategy Decision Tree） `#exam-tip`

```mermaid
graph TB
 A[Need to Migrate?] --> B{What are you migrating?}

 B -->|Database| C["AWS DMS"]
 B -->|Files/Objects| D{Online or Offline?}
 B -->|Application| E{Discovery or Migration?}

 C --> C1{Ongoing replication?}
 C1 -->|Yes| C2["DMS with CDC - Change Data Capture"]
 C1 -->|One-time| C3["DMS Full Load"]

 D -->|Online| F{Protocol?}
 D -->|Offline, huge data| G["AWS Snow Family"]

 F -->|NFS/SMB/S3| H["AWS DataSync - Automated transfer"]
 F -->|SFTP/FTPS| I["AWS Transfer Family"]

 G --> G1["Snowcone: 8-14 TB"]
 G --> G2["Snowball Edge: 80 TB"]
 G --> G3["Snowmobile: 100 PB"]

 E -->|Discover servers| J["Application Discovery Service"]
 E -->|Migrate servers| K["Application Migration Service"]
```

> 注：Snowmobile 已于 2024 年停止提供，Snowcone 自 2024 年 11 月起停止销售；目前 Snow Family 以 Snowball Edge 为主（Storage Optimized 机型容量为 210 TB）。

## 安全与加密决策树（Security and Encryption Decision Tree） `#exam-tip`

```mermaid
graph TB
 A[Security Decision?] --> B{What to secure?}

 B -->|Data at rest in S3| C{Key management?}
 B -->|Data in transit| D["TLS/SSL - HTTPS endpoints"]
 B -->|Database credentials| E["AWS Secrets Manager - Auto-rotation"]
 B -->|Data lake access| F["Lake Formation - Column/Row/LF-Tags"]
 B -->|API protection| G["WAF + Shield + API Gateway"]
 B -->|Detect sensitive data| H["Amazon Macie - PII scanning"]

 C -->|AWS fully manages| I["SSE-S3 - Default, AES-256"]
 C -->|Need audit trail, key control| J["SSE-KMS - CloudTrail logging"]
 C -->|Customer manages keys| K["SSE-C - Customer-provided keys"]
 C -->|Encrypt before upload| L["Client-Side Encryption"]
```

## 数据格式对比（Data Format Comparison） `#exam-tip`

| 格式 | 类型 | 压缩 | Schema | 可切分（Splittable） | 最适合 |
|--------|------|-------------|--------|------------|----------|
| **Parquet** | 列式 | Snappy、GZIP、LZO | 内嵌 | 是 | 分析、Athena、Redshift Spectrum |
| **ORC** | 列式 | Zlib、Snappy | 内嵌 | 是 | Hive 工作负载、EMR |
| **Avro** | 行式 | Deflate、Snappy | 内嵌，支持演进 | 是 | Schema 演进、流处理 |
| **JSON** | 行式 | GZIP | 无 | 按行分隔时可切分 | API、半结构化数据 |
| **CSV** | 行式 | GZIP | 无 | 是 | 简单的数据交换 |

**选型：** `#exam-tip`
- **分析/BI 查询** -> Parquet（默认选择）
- **Hive 生态** -> ORC
- **预计 schema 会变化** -> Avro
- **小文件、简单交换** -> CSV
- **API 数据、半结构化** -> JSON

## 流处理服务对比（Streaming Comparison Table） `#exam-tip`

| 特性 | Kinesis Data Streams | Amazon Data Firehose | Amazon MSK | Apache Flink |
|---------|---------------------|----------------------|------------|-------------|
| **延迟** | 实时（约 200ms） | 近实时（缓冲 0–900 秒） | 实时 | 实时 |
| **管理** | 需管理分片 | 全托管 | 需管理 broker | 全托管 |
| **扩缩容** | Provisioned 模式手动（分片拆分/合并）；On-Demand 模式自动 | 自动 | 手动（broker） | 自动 |
| **保留期** | 1-365 天 | 不保留（只负责投递） | 无限制 | 不适用（只做处理） |
| **消费方** | 自定义（KCL、Lambda） | S3、Redshift、OpenSearch、Splunk | Kafka 消费者 | 集成的 sink |
| **使用场景** | 自定义处理 | 简单投递 | Kafka 生态 | 流上的 SQL |
| **计费** | 按分片小时 | 按摄取的 GB | 按 broker 小时 | 按 KPU 小时 |

> 注：原表中 Firehose 延迟写作"60 秒以上"、Kinesis Data Streams 扩缩容只写"手动"，已按现状改正。

## 编排服务对比（Orchestration Comparison） `#exam-tip`

| 特性 | Step Functions | MWAA (Airflow) | Glue Workflows |
|---------|---------------|----------------|----------------|
| **类型** | 状态机 | 基于 DAG | ETL 工作流 |
| **Serverless** | 是 | 否（托管） | 是 |
| **复杂度** | 简单到中等 | 复杂 DAG | 仅限 Glue |
| **集成** | 200+ 个 AWS 服务 | 任意 Python operator | Glue 作业/Crawler |
| **最适合** | AWS 原生工作流 | 复杂依赖关系 | 纯 Glue 管道 |
| **计费** | 按状态转换次数 | 按环境小时 | 按作业运行 |

## 加密方式对比（Encryption Comparison） `#exam-tip`

| 方式 | 密钥管理 | 审计记录 | 成本 | 何时使用 |
|--------|---------------|-------------|------|----------|
| **SSE-S3** | AWS 全托管 | 无 | 免费 | 默认，无特殊要求 |
| **SSE-KMS** | AWS 托管或客户托管 | CloudTrail | $1/key/month | 合规、审计需求 |
| **SSE-C** | 客户每次请求时提供 | 由客户负责 | 免费 | 完全掌控密钥 |
| **客户端加密** | 客户在上传前加密 | 由客户负责 | 免费 | 端到端加密 |

## Redshift 速查（Redshift Quick Reference） `#exam-tip`

### 分布方式（Distribution Styles）

| 方式 | 何时使用 |
|-------|-------------|
| **KEY** | 经常做关联的大事实表（让关联键落在同一节点） |
| **EVEN** | 没有明确的关联键，均匀分布 |
| **ALL** | 小维度表（< 3M 行），广播到所有节点 |
| **AUTO** | 由 Redshift 决定（默认） |

### 常用命令

| 命令 | 用途 |
|---------|---------|
| `COPY` | 从 S3 加载数据到 Redshift（最高效） |
| `UNLOAD` | 把 Redshift 数据导出到 S3 |
| `MERGE` | Upsert：INSERT 或 UPDATE |
| `VACUUM` | 回收空间、重新排序行 |
| `ANALYZE` | 更新表统计信息 |

### 故障排查

| 问题 | 检查 |
|-------|-------|
| 查询失败 | `STL_ALERT_EVENT_LOG` |
| 查询慢 | `STL_QUERY`、分布键倾斜 |
| 空间问题 | `SVV_TABLE_INFO`，执行 VACUUM |
| 连接问题 | 安全组、VPC、Redshift 端口 5439 |

## DynamoDB 速查（DynamoDB Quick Reference） `#exam-tip`

| 概念 | 说明 |
|---------|---------|
| **分区键（Partition Key）** | 决定数据分布；只用分区键作主键时必须唯一（复合主键时"分区键 + 排序键"组合唯一） |
| **排序键（Sort Key）** | 可选，支持范围查询 |
| **GSI** | 替代主键，随时可建，独立的 RCU/WCU |
| **LSI** | 替代排序键，必须在建表时创建，最多 5 个 |
| **DAX** | 内存缓存，微秒级读取，可缓解热键（hot key）问题 |
| **Streams** | 捕获变更，保留 24 小时，可触发 Lambda |
| **TTL** | 自动删除过期数据项，降低存储成本 |
| **数据项最大大小** | 400 KB |
| **IAM DB Auth** | 支持 RDS MySQL/PostgreSQL，**不**适用于 DynamoDB |

> 注：旧资料写"分区键必须唯一"，只在简单主键时成立，已改正。

## Glue 速查（Glue Quick Reference） `#exam-tip`

| 概念 | 说明 |
|---------|---------|
| **DPU** | 每个单位 4 vCPU + 16 GB 内存 |
| **Job Bookmarks** | 跟踪已处理的数据，需要调用 `job.commit()` |
| **DynamicFrames** | 处理半结构化数据，schema 更灵活 |
| **Crawlers** | 自动发现 schema，更新 Data Catalog |
| **Schema Registry** | 为流数据（Kinesis/Kafka）做 schema 版本管理 |
| **Data Quality** | 集成到 ETL 中的校验规则 |
| **Glue for Ray** | 扩展 Python/AI 工作负载 |
| **FindMatches** | 基于机器学习的去重 |
| **Python Shell** | 用 pandas 处理小文件 |
| **DataBrew** | 无代码的可视化数据准备 |
| **Catalog Policies** | 控制元数据访问（与 S3 数据访问是分开的） |

## 常见考试场景（Common Exam Scenarios） `#exam-tip`

| 场景 | 解决方案 |
|----------|----------|
| 把 RDS 数据传到 S3 | AWS DMS |
| 发现数据库报表中的数据差异 | Glue DataBrew |
| Redshift 查询慢、数据倾斜 | 用 KEY 分布方式重新分布数据 |
| Lambda 需要访问 RDS | 同一 VPC + 安全组规则 |
| 实时处理文件 | Apache Flink + 滑动窗口（sliding window） |
| EMR 访问其他区域的 S3 | 迁到同一区域（避免延迟） |
| Athena 查询慢、分区很多 | Partition Projection + Data Catalog 索引 |
| 在 Athena 中使用 Spark | 为 Spark 配置 Athena Workgroup |
| 摄取时把 JSON 转成 Parquet | Amazon Data Firehose |
| Firehose 产生大量小文件 | 扩缩容问题；文件很大 = 源端积压 |
| S3 到 Redshift 实时 | Redshift 从 Kinesis 流式摄取 |
| 在 Redshift 中合并 INSERT/UPDATE | MERGE 语句 |
| 删除 S3 中的重复数据 | Glue FindMatches |
| 把 S3 文件加载到 Redshift | 暂存表（staging table）+ 每张表一次 COPY |
| 只查询 S3 对象的一部分 | S3 Select / 按字节范围获取（Byte Range Fetch） |
| 限制 Athena 扫描成本 | Workgroup 查询限制 |
| 合规归档敏感数据 | S3 Glacier Vault + Vault Lock |
| Glacier 中 300 GB 数据，每年查一次 | 恢复到 S3 Standard + S3 Select |
| 每个 S3 文件用不同的密钥加密 | SSE-C（客户提供的密钥） |
| SQS FIFO 吞吐上限 | 最多 3000 条消息/秒 |
| Job Bookmarks 不生效 | 缺少 `job.commit()`，或最大并发数 != 1 |
| 分析 Athena 执行计划 | EXPLAIN ANALYZE |
| 监控 Redshift 身份验证 | Redshift 审计日志（audit logging） |
| EC2 数据实时进入 Redshift | Amazon Data Firehose（不是 Data Streams） |
| SAM 不只部署 Lambda | 也能部署 S3 桶等其他资源 |
| Lambda 冷启动问题 | 预置并发（Provisioned Concurrency） |
| S3 事件触发 Glue Crawler | S3 通知 -> Lambda -> 启动 Crawler |
| Crawler 的 IAM 要求 | 附加 AWSGlueServiceRole |
| DMS 复制实例的位置 | 与目标在同一 AZ 和 VPC |
| QuickSight 访问私有数据 | 使用 Enterprise 版的 VPC 连接（VPC connection） |
| Athena 分桶（CTAS） | 用高基数列，分布更均匀 |
| Parquet vs ORC | Parquet 支持的复杂类型更多 |
| S3 一致性模型 | GET、PUT、LIST 都是强一致性 |
| DMS 空表 | DMS 不迁移空表 |

> 注：S3 Select 和 S3 Glacier Select 自 2024 年 7 月起不再对新客户开放，替代方案是用 Athena 查询或按字节范围获取；旧资料"QuickSight 不支持 VPC Connect"有误，QuickSight Enterprise 版支持 VPC 连接。

## 安全速查（Security Quick Reference） `#important`

### 加密选型矩阵

| 服务 | 静态加密 | 传输中加密 | 密钥服务 |
|---------|---------|------------|-------------|
| **S3** | SSE-S3、SSE-KMS、SSE-C | HTTPS (TLS) | KMS |
| **Redshift** | KMS 加密 | SSL 连接 | KMS |
| **DynamoDB** | KMS（默认） | TLS | KMS |
| **RDS** | KMS 加密 | SSL/TLS | KMS |
| **Kinesis** | KMS 加密 | TLS | KMS |
| **Glue** | Data Catalog 用 KMS 加密 | VPC、TLS | KMS |
| **EMR** | LUKS、S3 SSE | 传输中 TLS | KMS |

### IAM 速查

| 场景 | 解决方案 |
|----------|----------|
| 跨账户访问 S3 | 基于资源的策略或 IAM 角色 |
| 访问 Glue Data Catalog | Catalog 上的资源策略 |
| 细粒度数据湖访问 | Lake Formation + LF-Tags |
| 临时凭证 | STS AssumeRole |
| 服务之间的访问 | IAM 服务角色（service role） |
| 数据库身份验证 | IAM DB Auth（RDS MySQL/PostgreSQL） |

## 相关主题（Related Topics）
- [Study Guide](./study-guide.md) - 考试策略与 8 周学习计划
- [Template](./TEMPLATE.md) - 新建笔记用的模板
