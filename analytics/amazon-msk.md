# Amazon MSK（Managed Streaming for Apache Kafka）

**Tags:** `#core` `#exam-tip`

全托管的 **Apache Kafka** 服务，用于构建实时流数据管道。Kafka broker 运行在 EC2 上，部署、扩缩容和打补丁都自动完成。完全兼容 Kafka API，从开源 Kafka 迁移无需改代码。

## 架构（Architecture） `#core`

```mermaid
graph LR
    Producers[Producers<br/>Kafka APIs] --> Brokers[MSK Brokers<br/>Multi-AZ]
    Brokers --> Consumers[Consumers<br/>Kafka APIs]
    Brokers --> Connect[MSK Connect<br/>S3, OpenSearch, etc.]
```

- **Broker** 运行在跨多个可用区的 EC2 实例上
- **Topic** 划分为多个 **分区（partition）**，分布在各 broker 上
- 数据跨可用区复制，保证持久性

## 核心功能（Key Features）

| 功能 | 说明 |
|---------|---------|
| **全托管** | 自动配置、打补丁、监控 |
| **多可用区复制** | 高可用、高持久性 |
| **兼容 Kafka API** | 沿用现有 Kafka 工具和代码 |
| **纵向 + 横向扩展** | 扩容期间不停机 |
| **消息大小可配置** | 默认 1 MB，可调大以支持更大的消息 |
| **MSK Connect** | 托管的 Kafka Connect，用于数据集成 |
| **MSK Serverless** | 无需管理集群，按吞吐量计费 |

## MSK Connect

- 部署 **托管的 Kafka 连接器（connector）** 来搬运数据
- 基于 Kafka Connect（最初为 v2.7.1）
- 主要集成：
  - **Amazon S3**：读写数据
  - **Amazon OpenSearch**：建立搜索索引
  - **Debezium**：从数据库做 CDC（变更数据捕获）
- 随负载 **自动扩缩容**
- **按用量付费（pay-as-you-go）**

> 注：MSK Connect 最初只支持 Kafka Connect 2.7.1，现已支持更新的版本（如 3.7.x），不再局限于 2.7.1。

## MSK Serverless `#exam-tip`

- **无需管理集群**：自动配置分区和计算资源
- **按吞吐量计费**：按需扩展
- 适合负载多变/不可预测的场景
- 仍然使用 Kafka API

## 安全（Security）

### 加密（Encryption）
| 类型 | 机制 |
|------|-----------|
| **传输中（In-transit）** | TLS（broker 之间、客户端与 broker 之间） |
| **静态（At-rest）** | AWS KMS（EBS 卷） |

### 网络安全（Network Security）
- 部署在 **VPC** 中，控制网络边界
- 用 **安全组（security group）** 控制对集群的网络访问

### 访问控制（Access Control）
| 方式 | 说明 |
|--------|-------------|
| **Kafka ACLs** | Topic 级别的读写权限 |
| **mTLS** | 双向 TLS 客户端认证 |
| **SASL/SCRAM** | 用户名/密码认证 |
| **IAM Access Control** | 用 AWS IAM 策略做认证授权 `#exam-tip` |

> 默认：`allow.everyone.if.no.acl.found = true`，没配 ACL 时所有人都能访问 `#gotcha`

- 典型场景：某个微服务收到了不该收的数据 → 用 ACL 限制每个 topic 的访问

## 监控（Monitoring）

| 级别 | 范围 |
|-------|-------|
| **Basic** | 集群级健康状况（CloudWatch） |
| **Enhanced** | Broker 级指标 |
| **Topic-level** | 每个 topic 的数据流指标 |

### 日志选项（Logging Options）
- **CloudWatch Logs**：集中分析日志
- **Amazon S3**：长期保存日志
- **Amazon Data Firehose**：流式投递日志

> 注：原笔记写的是 Kinesis Data Streams；MSK broker 日志的投递目标实际是 CloudWatch Logs、S3 和 Firehose。

### Prometheus 集成
- **JMX Exporter**：Java/Kafka 指标
- **Node Exporter**：CPU、磁盘等系统指标

## Kinesis Data Streams 与 Amazon MSK 对比 `#exam-tip`

| 特性 | Kinesis Data Streams | Amazon MSK |
|---------|---------------------|------------|
| **协议** | AWS 专有 | 开源 Apache Kafka |
| **扩展单位** | 分片（写 1 MB/s，读 2 MB/s） | 分区（可配置） |
| **消息大小** | 1 MB（固定） | 默认 1 MB，**可配置** |
| **数据保留** | 24 小时～365 天 | 可配置（用分层存储可无限期） |
| **扩缩容** | 分片拆分/合并或 On-Demand | 扩展 broker/分区 |
| **认证** | 只有 IAM | IAM、mTLS、SASL/SCRAM、ACL |
| **生态** | AWS 原生工具 | 完整 Kafka 生态（Connect、Schema Registry） |
| **Serverless 选项** | On-Demand 模式 | MSK Serverless |
| **适用场景** | AWS 原生管道 | Kafka 迁移、开源工具链 |
| **管理成本** | 很少（AWS 托管） | 配置更多（broker 设置、分区） |

### 如何选择（When to Choose Which） `#exam-tip`

**选 Kinesis Data Streams：**
- 构建 AWS 原生管道
- 希望运维负担最小
- 多个消费者需要 Enhanced Fan-Out
- 使用 KPL/KCL 库

**选 Amazon MSK：**
- 迁移现有 Kafka 负载
- 需要 Kafka 生态工具（Connect、Schema Registry）
- 需要更大的消息
- 想要开源的灵活性
- 需要 mTLS 或 SASL/SCRAM 认证

## 考试要点（Exam Tips） `#exam-tip`

- MSK = **托管 Kafka**：API 完全兼容，无需改代码
- **MSK Connect** = 托管 Kafka Connect，搭建数据管道（S3、OpenSearch、Debezium）
- **MSK Serverless** = 无需管理集群，自动扩缩容
- **Kafka ACL** 提供 topic 级访问控制
- MSK 支持 **mTLS、SASL/SCRAM 和 IAM**，认证方式比 Kinesis 多
- **多可用区复制** 自动完成
- 熟记 **KDS vs MSK 对比表**，非常常考

## 易错点（Gotchas） `#gotcha`

- 默认 ACL 设置允许 **所有人** 访问：必须配置 ACL 才安全
- MSK 比 Kinesis Data Streams 需要更多运维知识
- **MSK Connect** 连接器必须与所选的 Kafka Connect 版本兼容
- MSK 集群可以扩容，但比 Kinesis On-Demand **慢**
- MSK **默认不是 Serverless**：要显式选择 MSK Serverless

## 相关主题（Related Topics）
- [Amazon Kinesis Streams](./amazon-kinesis-streams.md) - AWS 原生流处理
- [Amazon Managed Flink](./amazon-managed-flink.md) - 流处理
- [AWS Glue](./aws-glue.md) - Serverless ETL
