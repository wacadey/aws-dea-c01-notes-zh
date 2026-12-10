# AWS Glue

**Tags:** `#core` `#exam-tip`

基于 Apache Spark 的全托管 **Serverless ETL** 服务。自动完成数据发现、转换和加载。包含 **Glue Data Catalog**，即 Athena、EMR、Redshift Spectrum 和 Lake Formation 共用的中央元数据仓库。

## 核心组件（Core Components） `#core`

```mermaid
graph LR
    Sources[Data Sources<br/>S3, RDS, JDBC] --> Crawlers[Glue Crawlers]
    Crawlers --> Catalog[Glue Data Catalog]
    Catalog --> ETL[Glue ETL Jobs]
    ETL --> Targets[Targets<br/>S3, Redshift, RDS]
    Catalog --> Athena[Athena]
    Catalog --> Redshift[Redshift Spectrum]
```

| 组件 | 作用 |
|-----------|---------|
| **Data Catalog** | 中央元数据仓库（表、schema、分区） |
| **Crawlers** | 自动发现 schema，创建/更新 Catalog 中的表 |
| **ETL Jobs** | 基于 Spark 的数据转换（Python/Scala） |
| **Workflows** | 编排 crawler、作业和触发器（trigger） |
| **Schema Registry** | 校验流数据的 schema |
| **DataBrew** | 可视化（无代码）数据准备 |

## Glue Data Catalog `#exam-tip`

- 数据湖的 **中央元数据存储**
- 被 **Athena、EMR、Redshift Spectrum、Lake Formation** 使用
- **资源策略（resource policy）** 控制元数据访问（与 S3 数据策略相互独立）
- 存储内容：数据库、表、分区、schema、数据位置
- 支持 **分区索引（partition index）**，加快 `GetPartitions` 调用
- 可用 IAM 限制能执行哪些元数据操作（如 `GetDatabases`、`GetTables`、`CreateTable`）以及作用于哪些 Catalog 对象
- Catalog 中的元数据还可用于追踪 **数据血缘（data lineage）**

### Crawlers
- 扫描 S3（或 JDBC 数据源）→ 推断 schema → 创建/更新 Catalog 表
- 能检测 **schema 变化** 和新 **分区**
- 定期调度运行，保持 Catalog 最新

## ETL 作业（ETL Jobs）

### 作业类型（Job Types）

| 类型 | 引擎 | 使用场景 |
|------|--------|----------|
| **Spark** | Apache Spark | 大规模分布式 ETL |
| **Spark Streaming** | Spark Structured Streaming | 从 Kinesis/Kafka/MSK 做实时 ETL |
| **Ray** | Ray.io | 以 Python 为主的 ML/AI 负载 |
| **Python Shell** | Python | 轻量转换、简单脚本 |

- 流式 ETL 典型场景：处理 Web 服务器日志，数据到达后一分钟内即可用于分析
- **Interactive Sessions**：按需提供交互式 Spark 环境，用于开发和调试 ETL 脚本

### DPU（Data Processing Units，数据处理单元）
- 1 DPU = **4 vCPU + 16 GB 内存**
- 按消耗的 DPU 小时计费
- 用 **Job Run Monitoring** 确定合适的 DPU 数量
- **Auto-scaling** 动态调整 DPU
- 判断资源是否不足：**最大所需 executor 数** 明显高于 **活跃 executor 数** → 配置不足 → 调大 maximum capacity 参数（即增加 DPU）

### DynamicFrames
- 扩展了 Spark DataFrame，面向 **半结构化数据**
- 自动处理 schema 变化、嵌套结构和数组
- 处理前无需把复杂的 JSON/XML 展平 `#exam-tip`

### 关键转换（Key Transforms）

| 转换 | 作用 |
|-----------|---------|
| **ResolveChoice** | 处理同一列中含糊/混合的数据类型 |
| **FindMatches ML** | 用 ML 去重（不需要公共键） |
| **Pivot** | 行转列，便于分析 |
| **服务端过滤（Server-side filtering）** | 创建 DynamicFrame 时用分区谓词（partition predicate）先过滤 |

- **ResolveChoice** 的处理方式：强制转换为某一类型（cast）、按类型拆成多列、打包成 struct 或只保留一种类型
- **FindMatches** 需要先人工标注匹配/不匹配的样例来"训练"模型，再自动匹配其余数据

### Job Bookmarks `#exam-tip`
- 在多次运行之间记录已处理的数据
- 实现 **增量加载（incremental load）**：只处理新增/变化的数据
- 避免重新处理整个数据集

## Glue Data Quality
- 在 ETL 流程中定义 **自定义校验规则**
- 检测缺失值、重复、异常值和不一致
- 提供指标、告警和可视化，监控管道健康

## Glue Schema Registry
- 为流数据提供 **带版本控制的 schema**
- 按 schema 校验来自 Kinesis/Kafka 的记录
- 防止 schema 漂移（schema drift）造成数据损坏
- 支持 **KPL、KCL、Kafka SerDe**

## 敏感数据检测（Sensitive Data Detection）
- 用模式匹配 + ML 检测 **PII**
- 可按行或按列扫描
- 可调整抽样行比例，在性能和准确度之间权衡
- 对 PII 做 **掩码（mask）、删除或替换**
- 支持自定义实体
- 合规：GDPR、HIPAA `#exam-tip`

## DataBrew（可视化 ETL）
- **无代码** 数据准备，内置 250+ 种转换
- **数据画像（data profiling）**：自动生成统计信息，发现异常
- **自定义数据质量规则**：重复、取值范围、唯一性
- **PII 检测与掩码**：基于 ML
- 与 S3、Redshift、RDS 集成

## 安全（Security）

- **静态加密**：用 KMS 加密 Data Catalog 和作业输出
- **传输加密**：SSL/TLS
- **VPC 部署**：不经公网私有访问数据
- **JDBC/ODBC** 连接配合 **Secrets Manager** 管理凭证
- **Catalog 资源策略**：控制元数据访问（基于 IAM）

## 最佳实践（Best Practices）

- 按常用查询列（日期、区域）**对数据分区**
- **避免小文件**：Spark 性能会下降；做文件合并（compaction）
- **广播连接（broadcast join）**：把较小的 DataFrame 广播到各节点，避免 shuffle
- **分区索引**：加快 `GetPartitions` API 调用
- **分区投影（partition projection）**：根据表属性计算分区（比查元数据快），可加速 Athena 查询
- **CloudWatch 监控**：跟踪 DPU 使用、作业时长和错误

## Git 集成（Git Integration）
- 将 Glue 作业与 **GitHub、GitLab、Bitbucket** 同步
- 在 Glue Studio 中推送/拉取作业
- 支持对作业的数据源和目标参数化，便于跨环境部署
- 支持 ETL 开发的 **CI/CD 管道**

## 考试要点（Exam Tips） `#exam-tip`

- **Glue Data Catalog** = 整个数据湖的中央元数据存储
- **Crawlers** 自动发现 schema，要定期调度
- **Job Bookmarks** = 增量处理（避免全量重跑）
- **DynamicFrames** 无需定义 schema 即可处理半结构化数据
- **ResolveChoice** = 修复列中的混合数据类型
- **FindMatches ML** = 没有公共键时去重
- **Schema Registry** = 对流数据强制 schema
- **DataBrew** = 无代码可视化数据准备（考试可能和 Glue ETL 对比）
- **Catalog 资源策略** ≠ S3 数据策略（各管各的）
- **1 DPU = 4 vCPU + 16 GB**，用监控来确定合适规模

## 易错点（Gotchas） `#gotcha`

- **Catalog 策略** 控制元数据访问，**S3 策略** 控制数据访问：两者都要配置
- Glue Crawler 可能 **覆盖手工修改的 schema**：调度时要小心
- 小文件 = Spark 性能差：处理前先合并
- Python Shell 作业 **不是** 基于 Spark 的，只能单节点运行
- 流式 ETL 是 **至少一次（at-least-once）** 投递：要做幂等设计
- Job Bookmarks 不支持所有数据源：要确认兼容性

## 相关主题（Related Topics）
- [Amazon S3](../storage/amazon-s3.md) - 对象存储
- [Amazon Athena](./amazon-athena.md) - Serverless 查询
- [AWS Lake Formation](./aws-lake-formation.md) - 数据湖治理
- [Amazon Redshift](../databases/amazon-redshift.md) - 数据仓库
- [Amazon EMR](./amazon-emr.md) - 大数据处理
