# Amazon Keyspaces

**Tags:** `#core` `#exam-tip`

全托管、**Serverless**、**兼容 Apache Cassandra** 的数据库。可以用现有的代码和工具运行 Cassandra 负载，无需预置服务器、打补丁或维护。

## 核心功能（Key Features）

- **Serverless**——表根据流量自动扩缩容
- 吞吐量和存储 **几乎无上限**
- **默认加密**（静态和传输中）
- **持续备份**，支持 PITR（最长 35 天）
- **按用量付费**——无前期费用
- 兼容 **CQL（Cassandra Query Language）**

## 架构（Architecture）

| 特性 | 说明 |
|---------|---------|
| **类型** | 宽列（wide-column）NoSQL（兼容 Cassandra） |
| **扩展** | 自动，Serverless |
| **存储** | 几乎无上限 |
| **吞吐量** | 每秒数千次请求 |
| **加密** | 默认静态加密 + 传输加密 |

## 容量模式（Capacity Modes）

| 模式 | 说明 |
|------|-------------|
| **On-Demand** | 按读写次数付费，自动扩展，无需容量规划 |
| **Provisioned** | 指定读写吞吐量，适合可预测的负载 |

## 与 AWS 服务集成（Integration with AWS Services）

| 服务 | 集成方式 |
|---------|-------------|
| **IAM** | 身份验证和授权 |
| **CloudWatch** | 性能监控、告警、自定义指标 |
| **AWS Lambda** | 基于表事件的 Serverless 事件驱动处理 |
| **AWS DMS** | 从自建 Cassandra 迁移 |

## 安全（Security）

- **静态加密：** AWS 托管密钥（默认）
- **传输加密：** TLS
- **访问控制：** IAM 角色和策略
- **VPC 支持：** 通过 VPC 终端节点（VPC endpoint）私有访问

## 计费（Pricing）

- **按需付费（pay-as-you-go）**——按容量、读写吞吐量和存储量计费
- 无前期费用，无长期承诺
- 适合 **负载波动大** 的场景，性价比高

## 考试要点（Exam Tips） `#exam-tip`

- **兼容 Cassandra** = 将 Cassandra 负载迁移到 AWS 时选它
- **Serverless** = 无需容量规划，自动扩缩容
- **默认加密**——这点和一些其他服务不同
- PITR 备份最长 **35 天**
- 可直接使用 **现有 CQL 代码** 和 Cassandra 驱动
- 与 **DynamoDB** 对比：需要兼容 Cassandra 选 Keyspaces；AWS 原生 NoSQL 选 DynamoDB

## 易错点（Gotchas） `#gotcha`

- **与 Cassandra 功能不完全一致**——部分 CQL 功能可能有差异
- 无法自行控制集群（全托管）
- 区域级服务——默认不跨区域（需显式配置 Multi-Region Replication）
- 新项目要和 DynamoDB 仔细比较（DynamoDB 与 AWS 服务的集成更丰富）

> 注：Keyspaces 自 2023 年起支持多区域复制（Multi-Region Replication，多活），但需要在建表/建 keyspace 时显式配置。

## 相关主题（Related Topics）

- [Amazon DynamoDB](./amazon-dynamodb.md)
- [AWS DMS](../migration/aws-dms.md)
