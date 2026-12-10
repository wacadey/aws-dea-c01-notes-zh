# Amazon QuickSight

**Tags:** `#core` `#exam-tip`

全托管、Serverless 的 **商业智能（BI, Business Intelligence）** 服务。可以创建交互式仪表板、做即席分析，并把分析功能嵌入应用。由 **SPICE** 内存引擎驱动，可视化速度快。

## 架构（Architecture） `#core`

```mermaid
graph LR
    Sources[Data Sources<br/>Athena, Redshift, S3, RDS] --> SPICE[SPICE Engine<br/>In-Memory Cache]
    SPICE --> Dashboards[Interactive Dashboards]
    Sources --> DirectQuery[Direct Query Mode]
    DirectQuery --> Dashboards
```

## 数据源（Data Sources）

| 数据源类型 | 示例 |
|-------------|---------|
| **AWS 服务** | Athena、Redshift、RDS、S3、Aurora |
| **数据库** | PostgreSQL、MySQL、SQL Server、Snowflake |
| **文件** | CSV、Excel、TSV |
| **SaaS** | Salesforce、Jira 等 |

> **不支持：** Amazon Kinesis Data Streams，QuickSight 不能直接读取 KDS `#gotcha`

## SPICE 引擎 `#exam-tip`

- **S**uper-fast, **P**arallel, **I**n-memory **C**alculation **E**ngine（超快并行内存计算引擎）
- 以优化过的内存格式缓存数据
- 查询不必访问源数据库，速度快
- **定时刷新（scheduled refresh）** 提供近实时数据
- 需要真正实时可用 **Direct Query** 模式（性能会打折扣）

> 注：原笔记写"最多每小时刷新一次"已不准确；Enterprise Edition 支持 **增量刷新（incremental refresh）**，最短每 15 分钟一次，完整刷新最快每小时一次。仍然不是实时。

| 模式 | 延迟 | 成本 | 适用场景 |
|------|---------|------|----------|
| **SPICE** | 最快 | SPICE 容量费用 | 仪表板、报表 |
| **Direct Query** | 取决于数据源 | 数据源的查询成本 | 实时需求 |

## 核心功能（Key Features）

### ML 驱动的洞察（ML-Powered Insights）
- **Auto-Narratives**：用自然语言生成（NLG）为可视化自动生成文字摘要
- **异常检测（Anomaly Detection）**：用 ML 识别异常模式
- **预测（Forecasting）**：基于历史数据预测趋势

### 行级安全（RLS, Row-Level Security） `#exam-tip`
- 按用户/组在 **行级别** 限制数据可见性
- 用户只能看到自己有权限的数据
- 通过数据集规则配置（用户/组 → 过滤条件）

### 仪表板与共享（Dashboards & Sharing）
- **交互式仪表板**：筛选、下钻（drill-down）、参数
- **嵌入（Embedding）**：嵌入到应用、门户、网站
- **移动端支持**：任意设备访问
- **即席分析（ad-hoc analysis）**：自由探索数据
- 可视化类型：柱状图、折线图、饼图、热力图、地理空间图、透视表

## 安全与访问（Security & Access）

| 功能 | 说明 |
|---------|---------|
| **IAM 集成** | 基于用户/角色的访问控制 |
| **Active Directory** | Enterprise Edition 支持联合认证 |
| **行级安全** | 按用户/组过滤数据 |
| **加密** | 静态加密和传输加密 |
| **VPC 连接** | 私有访问数据源 |

## 使用场景（Use Cases）

- **销售与营销分析**：营销活动效果、客户洞察
- **运营仪表板**：实时运营指标
- **财务报表**：预算、收入、支出跟踪
- **产品分析**：产品使用和采用趋势
- **嵌入式分析**：在面向客户的应用中提供 BI
- **管理层仪表板**：KPI 和高层指标

## 考试要点（Exam Tips） `#exam-tip`

- **SPICE** = 内存缓存引擎（记住缩写）
- SPICE **定时刷新** = 近实时，不是真正的实时
- **Direct Query** = 实时，但比 SPICE 慢
- **行级安全（RLS）** = 按用户/组限制数据
- QuickSight **不能** 读取 Kinesis Data Streams
- **ML 洞察**（异常检测、预测、Auto-Narratives）是内置功能
- 在应用中 **嵌入** 仪表板是关键功能
- QuickSight 是 **Serverless** 的，无需管理基础设施

## 易错点（Gotchas） `#gotcha`

- **不能用 Kinesis Data Streams** 作为数据源：改用 Athena 查 S3 或 Redshift
- SPICE 有 **容量限制**：需要购买 SPICE 容量
- SPICE 刷新 **不是实时的**（见上方关于刷新频率的注）
- Direct Query 的性能取决于 **源数据库** 的性能
- RLS 按 **数据集（dataset）** 配置，而不是按仪表板
- Active Directory 集成需要 Enterprise Edition

## 相关主题（Related Topics）
- [Amazon Athena](./amazon-athena.md) - 用 SQL 查询 S3 数据
- [Amazon Redshift](../databases/amazon-redshift.md) - 数据仓库
- [Amazon S3](../storage/amazon-s3.md) - 对象存储
