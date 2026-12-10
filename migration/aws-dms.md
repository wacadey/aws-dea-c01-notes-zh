# AWS Database Migration Service (DMS)

**Tags:** `#core` `#exam-tip` `#important`

全托管服务，可快速、安全地把 **数据库迁移** 到 AWS，停机时间极短。支持 **同构（homogeneous）** 和 **异构（heterogeneous）** 迁移，并可通过 CDC 实现 **持续数据复制**。

## 迁移类型（Migration Types） `#exam-tip`

| 类型 | 示例 | Schema 工具 |
|---|---|---|
| **同构（Homogeneous）** | Oracle → Oracle、MySQL → MySQL | DMS 自动处理 |
| **异构（Heterogeneous）** | SQL Server → Aurora、Oracle → PostgreSQL | **AWS SCT**（Schema Conversion Tool） |

## 支持的源和目标（Supported Sources & Targets） `#core`

| 源 | 目标 |
|---|---|
| 本地：Oracle、SQL Server、MySQL、MariaDB、PostgreSQL、MongoDB、SAP、DB2 | AWS：RDS、Aurora、Redshift、DynamoDB、S3 |
| AWS：RDS（含 Aurora）、S3、DocumentDB | 流式：Kinesis、MSK（Kafka） |
| Azure：Azure SQL Database | 其他：OpenSearch、Neptune、Redis、Babelfish |
| EC2：上述任意自建数据库 | 本地：Oracle、SQL Server、MySQL 等 |

## 复制架构（Replication Architecture） `#exam-tip`

```mermaid
graph LR
    Source[Source DB<br/>On-prem / AWS / Azure] --> RI[Replication Instance<br/>EC2 in VPC]
    RI --> Target[Target DB<br/>AWS Service]
    Source -.->|CDC: Read DB logs| RI
    RI -.->|Full Load + Changes| Target
```

- **复制实例（Replication Instance）**：VPC 中执行迁移的 EC2 实例
- 迁移期间源数据库 **保持可用**（停机时间极短）

## 迁移任务（Migration Tasks） `#exam-tip`

| 任务类型 | 说明 |
|---|---|
| **Full Load** | 迁移全部现有数据 |
| **Full Load + CDC** | 迁移现有数据 + **复制持续发生的变更** |
| **CDC Only** | 只复制变更（在初始迁移之后） |

### 变更数据捕获（CDC, Change Data Capture） `#important`
- 从 **数据库事务日志（transaction logs）** 中捕获变更
- 使用源数据库引擎的 **原生 API**
- 实现 **近实时同步**
- 支持持续复制（不只是一次性迁移）

## Schema 转换（Schema Conversion） `#exam-tip`

| 负载 | 源 | 目标 | 工具 |
|---|---|---|---|
| **OLTP** | SQL Server、Oracle | MySQL、PostgreSQL、Aurora | **AWS SCT** |
| **OLAP** | Teradata、Oracle | **Amazon Redshift** | **AWS SCT** |
| **同构** | 任意 → 相同引擎 | 相同引擎 | DMS（内置） |

- **AWS SCT**（Schema Conversion Tool）在本地运行，在 DMS 迁移之前转换 Schema
- DMS 自动处理 **数据类型转换**

> 注：除了本地安装的 SCT，现在还可以在控制台中直接使用托管的 **DMS Schema Conversion** 完成异构迁移的 Schema 转换。

## 目标端细节（Target-Specific Details） `#exam-tip`

### 迁移到 S3
- 默认格式：**CSV**
- 可选：**Apache Parquet**（更紧凑，查询更快）
- 适合数据湖入湖

### 迁移到 Redshift
- 集群必须与复制实例在 **同一账户、同一区域**
- 数据流向：源 → S3 存储桶 → Redshift 表
- 两阶段过程（经 S3 中转）

## 高可用（High Availability） `#important`

| 功能 | 说明 |
|---|---|
| **Multi-AZ** | 在另一个 AZ 中有同步的备用副本 |
| **故障转移（Failover）** | 自动切换到备用副本 |
| **SSL** | 源与目标之间的加密连接 |

## DMS、DataSync 与 Snow Family 对比（DMS vs DataSync vs Snow Family） `#exam-tip`

| 特性 | DMS | DataSync | Snow Family |
|---|---|---|---|
| **用途** | **数据库迁移** | **文件/对象传输** | **离线批量传输** |
| **数据类型** | 数据库（Schema + 数据） | 文件（NFS、SMB、HDFS、S3） | 任意数据（物理设备） |
| **CDC/复制** | **是** | 定时同步 | 否 |
| **Schema 转换** | **是（配合 SCT）** | 否 | 否 |
| **网络** | 在线 | 在线（基于代理） | **离线**（寄送设备） |
| **速度** | 取决于数据库大小 | 最高 10 Gbps | 寄送设备 |
| **使用场景** | 数据库到数据库迁移 | 大规模文件传输 | 在线传输需 >1 周 |

## 考试要点（Exam Tips） `#exam-tip`

- **"数据库迁移"** → **DMS**
- **"异构迁移"** → DMS + **SCT**
- **"持续复制"** 或 **"CDC"** → DMS 持续复制
- **"迁移期间源库保持在线"** → DMS 的特性
- **"Teradata 迁移到 Redshift"** → SCT + DMS
- **"S3 作为目标"** → DMS 写入 CSV 或 **Parquet**
- **"Redshift 作为目标"** → 经 S3 中转，同一账户/区域
- 复制实例用 **Multi-AZ** 实现高可用

## 易错点（Gotchas） `#gotcha`

- **异构** 迁移需要 **先用 SCT** 转换 Schema
- Redshift 目标必须与复制实例在 **同一账户、同一区域**
- DMS 用于 **数据库** —— 文件传输用 DataSync
- CDC 读取 **事务日志** —— 源数据库必须开启相应日志
- 复制实例是 **EC2 实例** —— 规格大小很重要
  > 注：旧资料称 DMS "不是 Serverless"已过时；2023 年起有 **DMS Serverless**，可自动预置和扩缩容量，无需选择复制实例规格。
- **不能** 直接迁移到 S3 Glacier —— 先落到 S3，再用生命周期策略

## 相关主题（Related Topics）
- [Amazon RDS](../databases/amazon-rds.md) - 关系型数据库服务
- [Amazon Redshift](../databases/amazon-redshift.md) - 数据仓库目标
- [Amazon S3](../storage/amazon-s3.md) - 对象存储目标
- [Amazon Aurora](../databases/amazon-aurora.md) - 兼容 MySQL/PostgreSQL
