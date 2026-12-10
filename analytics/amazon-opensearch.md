# Amazon OpenSearch Service

**Tags:** `#core` `#exam-tip`

全托管的 **搜索、分析和可视化** 服务（前身是 Amazon Elasticsearch Service）。用于实时日志分析、全文检索、应用监控和安全分析。自带 **OpenSearch Dashboards** 做可视化。

## 组件（Components） `#core`

| 组件 | 说明 |
|-----------|-------------|
| **Domain（域）** | 托管的 OpenSearch 集群 |
| **Documents（文档）** | JSON 对象，最基本的数据单元 |
| **Indices（索引）** | 相关文档的逻辑集合 |
| **Shards（分片）** | 索引的分区，分布在各节点上 |
| **Replicas（副本）** | 分片的副本，用于冗余 |
| **Nodes（节点）** | 集群中的实例（通常有 3 个主节点，master node） |

> **提示：** 遇到内存问题？通过 **删除旧索引** 来减少分片数 `#exam-tip`

## 存储层级（Storage Tiers） `#exam-tip`

| 层级 | 存储 | 成本 | 使用场景 |
|------|---------|------|----------|
| **Hot** | EBS（数据节点） | 最高 | 活跃查询、高吞吐 |
| **UltraWarm** | 基于 S3 | 中 | 读取不频繁、写入很少 |
| **Cold** | 基于 S3 | 最低 | 极少访问、取证分析 |

- 用 **Index State Management（ISM）** 策略让数据在各层级间流转
- **UltraWarm + Cold** 能大幅降低日志长期保存的成本

## 使用场景（Use Cases）

- **全文检索**：应用内搜索、自动补全
- **日志分析**：汇总、监控、排障
- **应用监控**：性能指标、实时健康状况
- **安全分析**：威胁检测、SIEM 集成
- **点击流分析**：用户行为分析

## 常见数据管道（Common Data Pipeline）

```mermaid
graph LR
    Logs[Application Logs] --> KDS[Kinesis Data Streams]
    KDS --> Firehose[Kinesis Firehose]
    Firehose --> OS[OpenSearch]
    OS --> Dashboards[OpenSearch Dashboards]
    Lambda[Lambda] --> OS
```

## 安全（Security）

| 功能 | 说明 |
|---------|-------------|
| **基于资源的策略（Resource-based policies）** | 直接附加在 OpenSearch domain 上 |
| **基于身份的策略（Identity-based policies）** | IAM 用户/角色的权限 |
| **基于 IP 的策略（IP-based policies）** | 按 IP 地址/CIDR 限制访问 |
| **VPC 部署** | 用安全组实现网络隔离 |
| **请求签名（Request signing）** | AWS Signature V4 认证 |
| **Amazon Cognito** | 为 **OpenSearch Dashboards** 提供用户认证 `#exam-tip` |

> 管理 OpenSearch Dashboards 的用户访问首选 **Cognito** `#exam-tip`

## 考试要点（Exam Tips） `#exam-tip`

- OpenSearch = **搜索 + 分析 + 可视化**（不只是搜索）
- **3 个存储层级**：Hot → UltraWarm → Cold（掌握成本优化）
- Dashboards 认证用 **Cognito** 集成
- 常见模式：**Kinesis Firehose → OpenSearch** 做日志分析
- **Lambda → OpenSearch** 做事件驱动的索引
- 前身是 Elasticsearch，考题可能用任一名称
- **分片** 决定数据如何分布；内存有压力时减少分片
- 用 **VPC 部署** 实现网络隔离

## 易错点（Gotchas） `#gotcha`

- **不是数据仓库**：结构化分析用 Redshift
- 分片太多 = 内存压力大；太少 = 热点
- **UltraWarm/Cold** 写入能力有限（以读为主）
- Cognito 用于 Dashboards 访问，不用于 API 访问（API 用 IAM/SigV4）
- 不配置生命周期策略的话，索引管理要手动完成
- OpenSearch Serverless 与托管 domain 是不同的部署方式（Serverless 用 collection，无需管理集群/节点）

> 注：原笔记写"OpenSearch ≠ OpenSearch Serverless（不同服务）"不够准确；OpenSearch Serverless 是 Amazon OpenSearch Service 的一种部署选项。

## 相关主题（Related Topics）
- [Amazon Kinesis Firehose](./amazon-kinesis-firehose.md) - 流数据投递
- [AWS Lambda](../compute/aws-lambda.md) - Serverless 计算
- [Amazon S3](../storage/amazon-s3.md) - 对象存储
