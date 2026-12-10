# Amazon Redshift

**Tags:** `#core` `#exam-tip`

全托管、**PB 级（petabyte-scale）** 云数据仓库，为 **OLAP**（分析和报表）优化。采用 **列式存储（columnar storage）** 和 **MPP（大规模并行处理，massively parallel processing）**，可与 S3、Glue、Athena、Kinesis 集成。

## 架构（Architecture）

```mermaid
flowchart TB
    Client[Client Apps / BI Tools] --> LN[Leader Node]
    LN --> CN1[Compute Node 1]
    LN --> CN2[Compute Node 2]
    LN --> CN3[Compute Node N]
    CN1 --> S1[Slice 1] & S2[Slice 2]
    CN2 --> S3[Slice 3] & S4[Slice 4]
```

| 组件 | 作用 |
|-----------|------|
| **领导节点（Leader Node）** | 解析 SQL、生成执行计划、协调计算节点 |
| **计算节点（Compute Nodes）** | 执行查询，每个节点有独立的 CPU/内存 |
| **切片（Slices）** | 计算节点内部的分区，用于并行处理 |

- 集群有 **2 个及以上计算节点** 时才会额外配一个领导节点
- 扩容方式：加节点、升级节点类型，或两者兼用
- 支持多种 **压缩编码（compression encoding）**，可降低存储成本并加快加载和查询

## 数据分布方式（Data Distribution Styles） `#important`

| 方式 | 说明 | 适用场景 |
|-------|-------------|----------|
| **AUTO** | Redshift 根据表大小自动选 KEY 或 ALL | 默认，让 Redshift 决定 |
| **KEY** | 键值相同的行放在同一个切片上 | 经常按该列做 join 的表 |
| **EVEN** | 轮询（round-robin）分布到所有切片 | 没有合适的 join 键，避免数据倾斜 |
| **ALL** | 每个节点都存一份完整表 | 小型维度表，避免 join 时的网络传输 |

## 数据加载与导出（Data Loading & Export）

### COPY 命令 `#exam-tip`
- 批量加载数据到 Redshift 的 **最快方式**
- 数据源：**S3、EMR、DynamoDB、通过 SSH 的远程主机**
- 格式：JSON、CSV、Avro、**Parquet**、ORC
- 需要：表名、数据源、**IAM 角色**（或 IAM 用户的访问密钥）
- 在各切片间 **并行处理**

```sql
COPY my_table
FROM 's3://bucket/data/'
IAM_ROLE 'arn:aws:iam::123456789012:role/RedshiftRole'
FORMAT AS PARQUET;
```

### UNLOAD 命令
- 把查询结果导出到 **S3**（文本、JSON、**Parquet**）
- 支持 SSE-S3、SSE-KMS 和客户端加密
- **Parquet** 导出最快、最省 S3 存储
- 需要 SELECT 权限 + S3 写入权限

```sql
UNLOAD ('SELECT * FROM my_table')
TO 's3://bucket/output/'
IAM_ROLE 'arn:aws:iam::123456789012:role/RedshiftRole'
FORMAT AS PARQUET;
```

## Redshift Spectrum

- **直接查询 S3** 中的数据，无需加载进 Redshift
- 支持结构化和半结构化数据（JSON、Parquet、ORC）
- 使用外部数据目录（AWS Glue、Athena、Hive metastore）
- 利用 MPP 快速执行
- 外部表 **不支持 UPDATE 操作**

## 联合查询（Federated Queries）

- 从 Redshift 查询 **外部数据库**（如 RDS PostgreSQL、Aurora）
- 无需移动或复制数据
- **不支持 Amazon Timestream** 作为联合查询数据源

## 数据共享（Data Sharing）

- 在 Redshift 集群 / Serverless 终端节点之间共享 **实时数据（live data）**
- 无需复制或拷贝数据
- 支持跨账户和跨区域

## Redshift Serverless

- 根据用量 **自动扩缩** 计算资源
- 空闲期间 **不收费**
- 适合 **零星、不可预测** 的负载（例如每隔几周只跑几小时）
- 无需管理集群

## 性能优化（Performance Optimization）

### 排序键（Sort Keys）
- 常用于 **WHERE、JOIN、ORDER BY** 的列 → 设为排序键
- 减少扫描的数据量 → 查询更快

### 物化视图（Materialized Views） `#exam-tip`
- 在 Redshift 中存储 **预先计算** 的查询结果
- 适合重复执行的复杂查询
- 可通过 **Query Editor v2** 的定时任务自动刷新（无需额外基础设施）
- 支持对大数据集做近实时分析

### Concurrency Scaling
- 为突发的读写需求自动添加 **临时集群（transient clusters）**
- 无论查询在哪个集群上执行，用户看到的都是最新数据
- 只为并发扩展集群实际运行的时间付费

### 结果缓存（Result Caching）
- 重复的相同查询直接从缓存返回
- 缓存命中不消耗计算费用

### Redshift Advisor
- 自动给出优化建议，例如调整分布方式、添加排序键等

### VACUUM 命令

| 命令 | 用途 |
|---------|---------|
| `VACUUM FULL` | 回收空间 + 重新排序（默认选项） |
| `VACUUM DELETE ONLY` | 只回收空间（会自动运行） |
| `VACUUM SORT ONLY` | 只重新排序，不回收空间 |
| `VACUUM REINDEX` | 分析交错排序键（interleaved sort key）+ 完整 vacuum |

> 注：旧资料写 `VACUUM FULL` 会"重建索引"不准确——Redshift 没有传统索引，VACUUM FULL 是排序 + 回收空间；重新分析交错排序键的是 `VACUUM REINDEX`。

## 工作负载管理（Workload Management, WLM）

- **自动 WLM（Automatic WLM）**（推荐）：Redshift 动态分配资源
- 优先执行 **短查询**，避免被长查询堵在队列里
- 决定查询在主集群执行还是路由到 **并发扩展集群（concurrency scaling cluster）**
- 用 **每秒查询数（queries per second）**（系统吞吐量）衡量 WLM 配置效果
- 可按 **用户组（user groups）** 或 **查询组（query groups）** 配置队列优先级

## 系统表与视图（System Tables & Views） `#exam-tip`

| 表/视图 | 用途 |
|------------|---------|
| **STL_ALERT_EVENT_LOG** | 找出优化器发现潜在性能问题的查询 |
| **STL_QUERY_METRICS** | 查询文本、开始/结束时间、执行时长 |
| **STL_WLM_QUERY** | CPU 时间、读取行数、磁盘溢出（spill） |
| **STL_USAGE_CONTROL** | WLM 配置变更、被暂停/取消的查询 |
| **STV_BLOCKLIST** | 被标记为删除的块（与 vacuum 相关） |
| **STV_TBL_PERM** | 永久表的磁盘空间使用情况 |
| **SVV** 视图 | 数据库对象信息（引用临时 STV 表） |
| **SYS** 视图 | 查询/工作负载监控（预置集群 + Serverless） |
| **SVCS** 视图 | 主集群 + 并发扩展集群上的查询 |

- **STL**：基于持久化到磁盘的日志，记录系统历史
- **STV**：基于内存的当前系统快照，不持久化
- **SVL**：主集群上的查询详情

## 锁（Locking） `#gotcha`

| 锁模式 | 由谁获取 | 阻塞 |
|-----------|-------------|--------|
| **AccessExclusiveLock** | DDL（ALTER、DROP、TRUNCATE） | 所有其他锁 |
| **AccessShareLock** | SELECT、UPDATE、DELETE、UNLOAD | 仅 AccessExclusive |
| **ShareRowExclusiveLock** | COPY、INSERT、UPDATE、DELETE | AccessExclusive + ShareRowExclusive |

- **表级锁（table-level locks）**（不像多数 RDBMS 那样是行级锁）
- TRUNCATE 卡住？→ 找到持锁会话的 PID，用 `pg_terminate_backend` 终止；不行再重启集群
- `LOCK` 命令可显式以 `ACCESS EXCLUSIVE` 模式锁表，其他会话的读写都要等待

## 存储过程（Stored Procedures）

- 封装数据转换、校验和业务逻辑，减少应用与数据库之间的往返
- 与 UDF 不同：可包含 **DDL 和 DML**，且 **不一定要有返回值**

## 安全与访问（Security & Access）

- **RBAC（基于角色的访问控制）：** 分层角色，可继承权限
- **行级安全（Row-level security）：** 按角色限制可访问的行
- **数据库组（Database groups）：** 在组级别管理权限
- **GRANT/REVOKE：** 对表/视图/schema 做细粒度授权
- **身份联合（federation）**：通过 IAM Identity Center 或外部 IdP（如 Okta、Microsoft Entra ID）单点登录

> 注：旧资料写的是"Amazon Cognito 集成"，Redshift 没有与 Cognito 的原生集成，已改为身份联合。
- **ODBC/JDBC** 连接第三方工具（客户端支持时一般优先 JDBC）
- **Data API：** 无需管理连接即可执行 SQL（异步，适合微服务）

## 日志与审计（Logging & Auditing）

| 日志 | 记录内容 |
|-----|---------|
| **Connection Log** | 身份验证尝试、连接、断开 |
| **User Log** | 数据库用户定义的变更 |
| **User Activity Log** | 用户执行的查询 |

- 日志存储在 **S3**——查看时只需 S3 权限，不需要数据库权限，也不增加数据库负载
- 集成 **CloudTrail**，记录 API 级别的审计轨迹

## 可靠性与扩展（Reliability & Scaling）

| 功能 | 说明 |
|---------|---------|
| **Multi-AZ** | 同时运行在多个 AZ（RA3） |
| **Cluster Relocation** | 一步把集群迁到另一个 AZ（RA3，免费） |
| **Elastic Resize** | 几分钟内增减节点或更换节点类型 |
| **Concurrency Scaling** | 自动添加临时集群应对突发查询 |
| **Automated Snapshots** | 免费，支持跨区域复制 |
| **RA3 Managed Storage** | 热数据放 SSD，冷数据自动卸载到 S3 |

- **Elastic Resize** 改变集群的实际规模，适合可预期的负载变化（如月末报表）；**Concurrency Scaling** 只临时增加处理能力，不改变集群配置
- 自动快照和 **恢复点（recovery points）** 可用于恢复整个集群或单张表

## Lambda UDF

- 可用任意 Lambda 支持的语言创建 **标量 UDF（scalar UDF）**
- 使用 `CREATE EXTERNAL FUNCTION` 关联 Lambda ARN
- 需要有 Lambda 调用权限的 IAM 角色

## 考试补充（Extras for Exam）

- **星型模型（Star schema）** = 事实表 + 维度表（非常适合 Redshift）
- **Streaming Ingestion**：从 Kinesis Data Streams 近实时摄取（高吞吐、低延迟）
- **MERGE** = 一次操作完成 INSERT + UPDATE

---

## 数据库选型指南（Database Selection Guide） `#exam-tip`

| 需求 | 服务 | 原因 |
|----------|---------|-----|
| **OLTP 关系型** | Amazon RDS / Aurora | 事务型负载，行存储 |
| **OLAP 分析** | **Amazon Redshift** | 列式、MPP、PB 级 |
| **键值/文档 NoSQL** | Amazon DynamoDB | Serverless，个位数毫秒延迟 |
| **兼容 MongoDB** | Amazon DocumentDB | 托管 MongoDB，JSON 文档 |
| **兼容 Cassandra** | Amazon Keyspaces | Serverless Cassandra，宽列 |
| **图关系** | Amazon Neptune | 数十亿条关系，毫秒级延迟 |
| **内存/缓存** | Amazon MemoryDB | 兼容 Redis，持久化，亚毫秒级 |
| **直接查询 S3** | Athena / Redshift Spectrum | 对 S3 数据做 Serverless SQL |
| **实时分析** | Redshift + Kinesis Streaming Ingestion | 从数据流近实时摄取 |
| **跨库分析** | Redshift Federated Queries | 在 Redshift 中查询 RDS/Aurora |
| **Zero-ETL 分析** | Aurora → Redshift Zero-ETL | 事务数据数秒内进入 Redshift |

## 考试要点（Exam Tips） `#exam-tip`

- **COPY** = 最快的批量加载；**UNLOAD** = 导出到 S3
- **Spectrum** = 不加载直接查 S3；外部表 **不能 UPDATE**
- **分布方式 KEY** = 让 join 的数据落在同一位置；**ALL** = 小维度表
- **Concurrency Scaling** = 应对突发查询；**Elastic Resize** = 改变节点数量
- 性能问题查 **STL_ALERT_EVENT_LOG**；查询分析看 **STL_QUERY_METRICS**
- **Serverless** = 最适合零星负载，空闲不收费
- **VACUUM** 会自动执行 DELETE ONLY（和后台排序）；大量变更后可手动执行 FULL/SORT ONLY
- **RA3 + Managed Storage** = 计算和存储独立扩展
- 推荐 **自动 WLM 模式**——优先处理短查询
- **Parquet** = COPY 和 UNLOAD 的首选格式（最快、最小）

## 易错点（Gotchas） `#gotcha`

- Redshift 使用 **表级锁**（不是行级锁）
- **Spectrum 不能 UPDATE** S3 外部表
- 联合查询 **不支持 Timestream**
- 引擎升级会导致 **停机**
- Redshift 会在后台自动执行 DELETE ONLY 和排序，但负载高时可能跟不上，需要手动执行 SORT ONLY 或 FULL
- **领导节点** 会自己处理不需要计算节点的查询——可能成为瓶颈
- 分布键选得不好会造成数据倾斜（data skew），拖慢性能

> 注：旧资料称 SORT ONLY 和 FULL 必须手动运行，已过时。Redshift 自 2019 年起支持自动 vacuum sort（automatic vacuum sort），会在后台对带排序键的表自动排序。

## 相关主题（Related Topics）

- [Amazon S3](../storage/amazon-s3.md)
- [AWS Glue](../analytics/aws-glue.md)
- [Amazon Athena](../analytics/amazon-athena.md)
- [Amazon QuickSight](../analytics/amazon-quicksight.md)
- [Amazon Kinesis Data Streams](../analytics/amazon-kinesis-streams.md)
- [AWS KMS](../security/aws-kms.md)
