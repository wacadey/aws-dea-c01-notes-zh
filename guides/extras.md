# 考前速记（Exam Quick Facts）

**Tags:** `#exam-tip` `#core`

AWS Data Engineer Associate（DEA-C01）考试的速查事实、记忆口诀和易错点，考前过一遍。

---

## 数据格式与存储（Data Formats & Storage） `#exam-tip`

| 格式 | 类型 | 可切分（Splittable） | Schema 演进 | 最适合 |
|--------|------|------------|------------------|----------|
| **Parquet** | 列式 | 是 | 是 | 分析、Athena、Redshift Spectrum |
| **ORC** | 列式 | 是 | 是 | Hive/EMR 工作负载 |
| **Avro** | 行式 | 是 | 是（最好） | Schema 演进、流处理 |
| **JSON** | 行式 | 是（按行分隔时） | 否 | API、半结构化数据 |
| **CSV** | 行式 | 是 | 否 | 简单的数据交换 |

- 在 S3 上做分析查询，**Parquet 是默认答案** `#exam-tip`
- 优先考虑 schema 演进时选 **Avro**
- **压缩：** Snappy（速度快）vs GZIP（体积小）—— Parquet 默认用 Snappy

---

## S3 速记（S3 Quick Facts） `#exam-tip`

- **对象大小：** 0 字节到 **50 TB**（2025 年 12 月由 5 TB 提高）；超过 5 GB 必须用分段上传（multipart upload）；超过 5 TB 的对象需用分段/范围 GET 读取
- **S3 Select / Glacier Select** —— 原地查询数据，无需完整取回
- **加密默认值：** 默认 SSE-S3；需要控制密钥用 SSE-KMS；客户自带密钥用 SSE-C
- **版本控制（Versioning）** —— 一旦启用，只能暂停（suspend），不能关闭
- **复制（Replication）** —— 源桶和目标桶都必须启用版本控制
- **S3 Lifecycle** —— 转换规则（按天数）+ 过期规则（删除）
- **S3 事件通知（Event Notifications）** —— 可触发 Lambda、SQS、SNS 或 EventBridge
- **S3 Inventory** —— 异步列出对象清单（大桶中代替 LIST API）

> 注：S3 Select 和 S3 Glacier Select 自 2024 年 7 月起不再对新客户开放，新方案可用 Athena 直接查询 S3。

---

## 必记限制（Key Limits to Know） `#exam-tip`

| 服务 | 限制项 | 值 |
|---------|-------|-------|
| **Lambda** | 超时 | 最长 15 分钟 |
| **Lambda** | 内存 | 128 MB - 10 GB |
| **Lambda** | 部署包大小 | 50 MB（压缩）/ 250 MB（解压） |
| **Kinesis Data Streams** | 记录大小 | 默认 1 MiB，可调到 10 MiB（2025-10 起） |
| **Kinesis Data Streams** | 单分片写入 | 1 MB/s 或 1,000 条记录/s |
| **Kinesis Data Streams** | 单分片读取 | 2 MB/s（共享）或每个消费者 2 MB/s（增强型扇出，Enhanced Fan-Out） |
| **Amazon Data Firehose** | 缓冲 | 0-900 秒 或 1-128 MB |
| **SQS Standard** | 吞吐量 | 无限制 |
| **SQS FIFO** | 吞吐量 | 批处理时 3,000 msg/s |
| **DynamoDB** | 数据项大小 | 最大 400 KB |
| **Redshift** | 节点类型 | RA3（托管存储）、DC2（SSD） |
| **Glue** | 默认 DPU | 10 DPUs（标准） |
| **Step Functions** | 执行时长 | 最长 1 年（Standard）、5 分钟（Express） |

> 注：Kinesis Data Firehose 已更名为 Amazon Data Firehose；其缓冲间隔原写作 1-15 分钟，现可配置为 0-900 秒（支持 0 秒缓冲）。

---

## 流处理选型速查（Streaming Decision Quick Reference） `#exam-tip`

- **实时 + 自定义处理** → Kinesis Data Streams
- **近实时 + 投递到 S3/Redshift** → Amazon Data Firehose
- **实时 + 流上的 SQL** → Managed Apache Flink
- **需要兼容 Kafka** → Amazon MSK
- **事件路由 + 过滤** → Amazon EventBridge
- **微服务解耦** → SQS
- **扇出（fan-out）通知** → SNS

> 注：旧资料写"实时 + 投递到 S3/Redshift → Firehose"，但 Firehose 是近实时，已改正。

---

## ETL/编排选型速查（ETL/Orchestration Decision Quick Reference） `#exam-tip`

- **Serverless ETL + Data Catalog** → AWS Glue
- **Spark/Hadoop 集群** → Amazon EMR
- **简单的工作流编排** → Step Functions
- **基于 DAG 的复杂编排** → Amazon MWAA (Airflow)
- **SaaS 数据集成** → Amazon AppFlow
- **大规模批处理** → AWS Batch
- **事件驱动的转换** → Lambda

---

## 数据库选型速查（Database Selection Quick Reference） `#exam-tip`

- **数据仓库 + SQL 分析** → Amazon Redshift
- **键值存储、毫秒级延迟** → DynamoDB
- **关系型、托管** → RDS
- **关系型、高性能** → Aurora
- **全文搜索 + 日志** → OpenSearch
- **图关系** → Neptune
- **文档存储（MongoDB）** → DocumentDB
- **宽列（Cassandra）** → Keyspaces
- **内存缓存 + 持久化** → MemoryDB for Redis

---

## 迁移速记（Migration Quick Facts） `#exam-tip`

| 场景 | 服务 |
|----------|---------|
| 数据库到数据库（含 schema 转换） | **DMS** + **SCT** |
| 本地文件到 S3/EFS | **DataSync** |
| PB 级离线传输 | **Snow Family**（Snowball Edge、Snowcone） |
| SFTP/FTPS 到 S3 | **Transfer Family** |
| 发现本地服务器 | **Application Discovery Service** |
| 直接迁移服务器（lift-and-shift） | **Application Migration Service** |

> 注：Snowcone 自 2024 年 11 月起停止销售，Snowmobile 已于 2024 年停止提供，目前 Snow Family 以 Snowball Edge 为主。

---

## 安全速记（Security Quick Facts） `#exam-tip`

- **IAM 策略评估顺序：** 显式拒绝（Explicit DENY）> 显式允许（Explicit ALLOW）> 隐式拒绝（Implicit DENY）
- **KMS 密钥类型：** AWS 托管密钥、客户托管密钥、AWS 拥有的密钥
- **KMS 轮换：** 客户托管密钥可开启自动轮换（默认每年，可自定义 90–2560 天）；AWS 托管密钥每年自动轮换
- **Secrets Manager** —— 自动轮换凭证（RDS、Redshift、DocumentDB）
- **Lake Formation** —— 列级、行级、单元格级安全 + LF-Tags
- **Macie** —— 基于机器学习发现 S3 中的 PII/敏感数据
- **S3 桶策略** —— 基于资源；IAM 策略是基于身份的
- **VPC 终端节点（VPC endpoint）** —— Gateway 类型（S3、DynamoDB）vs Interface 类型（其他所有服务）

> 注：旧资料写"KMS 自动轮换仅限客户托管密钥、每年一次"，不够准确：自 2024 年起客户托管密钥可自定义轮换周期，AWS 托管密钥也会每年自动轮换（不可关闭）。

---

## Glue 速记（Glue Quick Facts） `#exam-tip`

- **Glue Crawler** 自动填充 **Data Catalog**
- **DynamicFrame** —— 在 Spark DataFrame 基础上增加 schema 解析能力（`ResolveChoice`、`ApplyMapping`）
- **Glue Job Bookmarks** —— 跟踪已处理过的数据（避免重复处理）
- **Glue Schema Registry** —— 为 Avro、JSON Schema、Protobuf 做 schema 版本管理
- **Glue DataBrew** —— 可视化数据准备（无代码）
- **FindMatches ML transform** —— 模糊去重

> 注：旧资料列出的 Glue Elastic Views 一直停留在预览阶段，已停止开发，未正式发布，此处删除。

---

## Redshift 速记（Redshift Quick Facts） `#exam-tip`

- **COPY** 是加载数据最快的方式（从 S3、DynamoDB、EMR）
- **UNLOAD** 把查询结果导出到 S3
- **分布方式（Distribution styles）：** EVEN、KEY、ALL、AUTO
- **排序键（Sort keys）：** 复合（Compound，按前缀）vs 交错（Interleaved，各列权重相同）
- **Redshift Spectrum** —— 不加载进 Redshift 就能查询 S3 数据
- **Concurrency Scaling** —— 突发查询时自动增加集群
- **WLM（Workload Management，工作负载管理）** —— 按队列为查询分配优先级
- **Redshift Serverless** —— 无需管理集群，按实际使用的计算容量（RPU 小时）付费

> 注：旧资料写 Redshift Serverless "按查询付费"，实际是按 RPU 小时计费。

---

## Athena 速记（Athena Quick Facts） `#exam-tip`

- **分区（Partitioning）** —— 减少扫描数据量 = 降低成本（`WHERE year=2024 AND month=01`）
- **分桶（Bucketing）** —— 在分区内按哈希组织数据
- **CTAS**（CREATE TABLE AS SELECT）—— 把查询结果保存为新表
- **Workgroups** —— 隔离查询执行，强制成本控制
- **联合查询（Federated queries）** —— 通过 Lambda 连接器查询 RDS、DynamoDB、Redshift
- **计费** —— 每扫描 1 TB 收费 $5；用列式格式 + 分区来降低成本

---

## 常见考试陷阱（Common Exam Traps） `#gotcha`

- **Kinesis vs SQS** —— Kinesis 会保留数据（1-365 天），SQS 消息被消费后删除
- **Glue vs EMR** —— Glue 是 Serverless、更简单；EMR 用于需要完全掌控集群的复杂 Spark/Hadoop
- **Step Functions vs MWAA** —— Step Functions 用于 AWS 原生编排；MWAA 用于已有的 Airflow DAG
- **DynamoDB Streams vs Kinesis Data Streams for DynamoDB** —— DynamoDB Streams 只保留 24 小时；接入 Kinesis 可保留更久，并能用 KCL 消费
- **Redshift COPY vs INSERT** —— 批量加载永远优先用 COPY；INSERT 是逐行写入（慢）
- **S3 Standard-IA** —— 最短存储计费 30 天；最小对象计费 128 KB
- **Lambda@Edge vs CloudFront Functions** —— 复杂逻辑用 Lambda@Edge；简单的请求头处理用 CloudFront Functions
- **RDS 只读副本（Read Replicas）** —— 异步复制（不是强一致）；可提升为独立实例用于灾备（DR）

---

## 数字口诀（Number Mnemonics） `#exam-tip`

- **5** —— S3 对象最大大小（TB）
- **15** —— Lambda 最长超时（分钟）
- **400** —— DynamoDB 数据项最大大小（KB）
- **1** —— Kinesis 记录最大大小（MB）
- **10** —— Glue 默认 DPU 数
- **3000** —— SQS FIFO 批处理时的吞吐量（msg/s）
- **128** —— Firehose 最大缓冲大小（MB）
- **365** —— Kinesis Data Streams 最长保留期（天）

---

## 考试要点（Exam Tips） `#exam-tip`

- 读题抓 **关键词**："real-time（实时）" → Kinesis，"serverless ETL" → Glue，"SQL on S3" → Athena
- IAM 永远选 **最小权限（least privilege）**
- **成本优化** 题：找合理选型（right-sizing）、预留容量、S3 生命周期、Athena 分区
- **"Minimal operational overhead（最少运维开销）"** 通常意味着 Serverless（Glue、Lambda、Athena、Firehose）
- **"Existing Spark jobs（已有 Spark 作业）"** → EMR 或 Glue（两者都能跑 Spark）
- **"Schema evolution（schema 演进）"** → Avro 格式或 Glue Schema Registry
- **"Cross-account access（跨账户访问）"** → IAM 角色（assume role）、基于资源的策略或 Lake Formation

## 易错点（Gotchas） `#gotcha`

- Firehose 是 **近实时**（有缓冲）—— **不是** 实时
- Glue Crawler 如果配置不当，可能 **覆盖** 手动修改过的 schema
- DynamoDB 默认是 **最终一致性** 读 —— 需要强一致性时指定 `ConsistentRead=true`
- Redshift 批量加载后要执行 **VACUUM** 和 **ANALYZE** 以保证性能
- 如果资源之间有依赖或开启了删除保护，CloudFormation **删除堆栈（stack）** 可能失败

## 相关主题（Related Topics）
- [Study Guide](./study-guide.md)
- [Cheat Sheet](./cheat-sheet.md)
- [AWS Glue](../analytics/aws-glue.md)
- [Amazon Kinesis Data Streams](../analytics/amazon-kinesis-streams.md)
- [Amazon S3](../storage/amazon-s3.md)
- [Amazon Redshift](../databases/amazon-redshift.md)
- [Amazon Athena](../analytics/amazon-athena.md)
- [AWS IAM](../security/aws-iam.md)
- [AWS Lambda](../compute/aws-lambda.md)
