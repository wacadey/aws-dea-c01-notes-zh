# Amazon EMR

**Tags:** `#core` `#exam-tip`

全托管的大数据平台，在 EC2 集群上运行 **Apache Spark、Hadoop、Hive、HBase、Presto**。适合大规模数据处理、ETL 和机器学习训练。支持 **临时（transient）** 和 **长期运行（long-running）** 两种集群模式。

## 集群架构（Cluster Architecture） `#core`

```mermaid
graph TD
    Master[Master Node<br/>Coordinates tasks] --> Core[Core Nodes<br/>Store data + compute]
    Master --> Task[Task Nodes<br/>Compute only]
    Core --> HDFS[HDFS / EMRFS]
    Task --> |No storage| Compute[Extra compute capacity]
```

> 注：AWS 文档现已将 Master Node 改称 **主节点（Primary Node）**，两种叫法指同一角色。

| 节点类型 | 作用 | 存数据？ | 能用 Spot 实例？ |
|-----------|------|:------------:|:---------------:|
| **Master** | 协调集群、分配任务 | 否 | 不推荐 |
| **Core** | 运行任务 + 存储 HDFS 数据 | 是 | 有风险（可能丢数据） |
| **Task** | 只提供额外计算能力 | 否 | **最适合用 Spot** `#exam-tip` |

## 存储选项（Storage Options）

| 存储 | 持久性 | 适用场景 |
|---------|:-----------:|---------|
| **HDFS** | 临时（集群终止即丢失） | 临时/中间数据 |
| **EMRFS (S3)** | 持久 | 主数据存储 `#exam-tip` |
| **Local FS** | 临时 | 缓存、临时文件 |

> **要点：** 用 **EMRFS (S3)** 做持久化存储，集群终止后数据仍在 `#exam-tip`

- HDFS 把数据切成块（通常 128 MB），并在集群内多个实例间复制以实现冗余

## 集群类型（Cluster Types）

| 类型 | 使用场景 | 成本模式 |
|------|----------|------------|
| **Transient** | 批量 ETL、周期性作业 | 只在执行期间付费 `#exam-tip` |
| **Long-Running** | 交互式分析、Notebook、常驻服务 | 持续产生费用 |

## 外部元数据存储（External Metastores） `#exam-tip`

默认的 Hive metastore（MySQL）放在主节点上，**集群终止即丢失**。应使用外部 metastore：

| 选项 | 优势 |
|--------|---------|
| **AWS Glue Data Catalog** | 与 Athena、Redshift Spectrum 共享；全托管 `#exam-tip` |
| **Amazon RDS / Aurora** | 传统的 MySQL 兼容 metastore |

- **MSCK REPAIR TABLE**：分区直接写入 S3/HDFS 后，用它同步 Hive 元数据

## 核心功能（Key Features）

### EMR Serverless
- 无需管理集群即可运行 **Spark 和 Hive**
- 资源配置、扩缩容和优化由 AWS 负责
- 按作业付费，没有集群空闲成本

### Graviton 实例
- 基于 ARM 的处理器：比 x86 **性价比最多高 40%**
- 适合对成本敏感的大数据负载

### Delta Lake on EMR
- S3 数据上的 **ACID 事务**
- 时间旅行（双时态查询，bi-temporal query）
- 可扩展的元数据处理

### Spark 内存开销（Memory Overhead）
- Spark 会在 driver/executor 申请的内存之外额外加 **约 10% 的开销**
- 配置时要算进去，否则容易 OOM `#gotcha`

## 故障排查（Troubleshooting）

- **Spark UI**：查看作业执行、任务指标、内存使用和 executor 性能
- **CloudWatch 指标**：监控集群健康
- **Step 日志**：在 S3 中排查失败的 step

## 最佳实践（Best Practices）

- **EMRFS + S3** 做持久化存储（存储与计算解耦）
- **Task 节点用 Spot 实例**：大幅省钱
- 批处理用 **Transient 集群**：作业完成即终止
- 用 **Glue Data Catalog** 做外部 metastore：多服务共享
- 用 **Graviton 实例** 优化性价比

## 考试要点（Exam Tips） `#exam-tip`

- **Task 节点** = 最适合用 Spot 实例（没有丢数据风险）
- **EMRFS (S3)** = 持久存储；HDFS = 临时存储
- **Transient 集群** = 批量 ETL 最省钱
- **Glue Data Catalog** 做外部 Hive metastore = 可与 Athena 共享
- **EMR Serverless** = 无需管理集群，按作业付费
- **Spark UI** = 首选排障工具
- **MSCK REPAIR TABLE** = 同步在 Hive 之外新增的分区
- **Graviton** = 性价比高 40%

## 易错点（Gotchas） `#gotcha`

- 默认 Hive metastore 在集群终止时 **会丢失**：务必使用外部 metastore
- HDFS 数据是 **临时的**：不适合持久化存储
- **Core 节点** 上的 Spot 实例被中断可能导致数据丢失
- Spark 的 **10% 内存开销** 没算进去会 OOM
- 集群扩容可能较慢：要提前规划容量

## 相关主题（Related Topics）
- [AWS Glue](./aws-glue.md) - Serverless ETL
- [Amazon S3](../storage/amazon-s3.md) - 对象存储
- [Amazon Athena](./amazon-athena.md) - Serverless 查询
- [Amazon Redshift](../databases/amazon-redshift.md) - 数据仓库
