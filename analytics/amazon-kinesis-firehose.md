# Amazon Data Firehose（原 Amazon Kinesis Data Firehose）

**Tags:** `#core` `#exam-tip`

> 注：Amazon Kinesis Data Firehose 已于 2024 年 2 月更名为 **Amazon Data Firehose**，功能不变；考题和旧资料里两种名字都可能出现。

全托管的 **流式数据加载** 服务，把数据送进各类数据存储。**近实时（near real-time）** 投递（通常 60 秒～15 分钟延迟）。自动扩缩容，无需管理分片（shard）。是把流数据送进 S3、Redshift、OpenSearch 或 HTTP 端点最简单的方式。

## 架构（Architecture） `#core`

```mermaid
graph LR
    Sources[Sources<br/>SDK / KDS / MSK] --> Firehose[Kinesis Firehose]
    Firehose --> Transform[Lambda Transform<br/>Optional]
    Transform --> Buffer[Buffer<br/>Size + Time]
    Buffer --> Dest[Destinations<br/>S3 / Redshift / OpenSearch / HTTP]
    Buffer --> Backup[S3 Backup<br/>Original data]
```

## 核心功能（Key Features）

| 功能 | 说明 |
|---------|---------|
| **全托管** | 无需管理基础设施，随数据量自动扩缩容 |
| **缓冲（Buffering）** | 按 **大小（MB）** 和 **时间间隔（秒）** 配置 |
| **转换（Transformation）** | 用 Lambda 函数在传输途中转换数据 |
| **压缩** | GZIP、Snappy、Zip，降低存储成本 |
| **加密** | 静态数据 SSE 加密 |
| **格式转换** | JSON → Parquet/ORC（使用 Glue Data Catalog 中的 schema） `#exam-tip` |
| **备份** | 把原始（转换前）数据存到 S3 |

## 投递目标（Destinations）

| 目标 | 说明 |
|-------------|-------|
| **Amazon S3** | 最常用；支持格式转换 |
| **Amazon Redshift** | 经 S3 中转（COPY 命令） |
| **Amazon OpenSearch** | 近实时搜索/分析 |
| **HTTP 端点** | 自定义 API、Datadog、Splunk 等 |
| **第三方合作伙伴** | MongoDB、Dynatrace 等 |

> **Lambda 不是投递目标**，只用于数据转换 `#exam-tip`

## 缓冲配置（Buffering Configuration） `#exam-tip`

- **Buffer size**：1–128 MB（S3），不同目标取值不同
- **Buffer interval**：0–900 秒（默认 300 秒）
- 任一阈值先达到就触发投递
- **缓冲大** = 文件少而大 → 更利于 Spark 处理
- **缓冲小** = 投递延迟更低

> 注：原笔记写的最小间隔是 60 秒；自 2023 年 12 月起 Firehose 支持零缓冲（interval 可设为 0 秒），但整体仍按"近实时"定位，与 Kinesis Data Streams 的毫秒级不同。

## Streams 与 Firehose 对比 `#exam-tip`

| 特性 | Kinesis Data Streams | Kinesis Data Firehose |
|---------|---------------------|----------------------|
| **延迟** | 毫秒级（实时） | 60 秒～15 分钟（近实时） |
| **管理方式** | 基于分片，手动扩容 | 全托管，自动扩缩容 |
| **消费者** | 多个（KCL、Lambda、Flink） | **单一目标** |
| **数据保留** | 24 小时～365 天 | 不保留（只有缓冲） |
| **数据重放（replay）** | 支持（保留期内） | 不支持 |
| **处理能力** | 自定义代码、Lambda、Flink | 只有 Lambda 转换 |
| **扩缩容** | 手动（Provisioned）或自动（On-Demand） | 始终自动 |
| **计费模式** | 按分片小时 + 数据量 | 按摄入的 GB 数 |
| **适用场景** | 实时分析、多个消费者 | ETL 入库、日志投递 |

## 使用场景（Use Cases）

- 把 **日志投递** 到 S3/OpenSearch 做分析
- **流式 ETL**：转换 + 格式转换 + 投递到 S3
- **数据仓库**：持续加载到 Redshift
- **点击流（clickstream）** 投递到分析平台
- **IoT 数据** 采集与存储

## 考试要点（Exam Tips） `#exam-tip`

- Firehose = 把流数据加载到 S3/Redshift/OpenSearch **最简单** 的方式
- **近实时**：不是 Kinesis Data Streams 那样的实时
- 每个 delivery stream 只有 **单一目标**（KDS 支持多个消费者）
- **Lambda 用于转换**，不是投递目标
- **格式转换**（JSON → Parquet/ORC）是关键差异点
- 可以把 **Kinesis Data Streams** 作为数据源（KDS → Firehose → S3）
- **不支持数据重放**：数据投递后不保留
- **自动扩缩容**：无需容量规划

## 易错点（Gotchas） `#gotcha`

- **不是实时**：有缓冲延迟（见上方关于零缓冲的注）
- **Lambda 不是投递目标**，只用于传输途中转换
- 每个 delivery stream **只有一个目标**；需要多个目标或多个消费者？用 KDS
- 应用不能直接从 Firehose 消费数据，它只负责投递到存储
- **不保留、不能重放**：投递完就从 Firehose 里消失了
- 缓冲设置直接决定 S3 中的文件大小：太小会产生大量小文件
- 投递到 Redshift 要 **先经过 S3**（COPY 命令），不是直接写入

## 相关主题（Related Topics）
- [Amazon Kinesis Streams](./amazon-kinesis-streams.md) - 实时流处理
- [Amazon S3](../storage/amazon-s3.md) - 对象存储
- [Amazon Redshift](../databases/amazon-redshift.md) - 数据仓库
- [Amazon OpenSearch](./amazon-opensearch.md) - 搜索与分析
