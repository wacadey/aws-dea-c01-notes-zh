# Amazon Managed Service for Apache Flink

**Tags:** `#core` `#exam-tip`

基于 Apache Flink 的全托管 **实时流处理（real-time stream processing）** 服务。前身是 **Amazon Kinesis Data Analytics**。支持有状态处理、窗口计算和复杂事件处理，可用 **Java、Scala、Python 或 SQL** 开发。

## 架构（Architecture） `#core`

```mermaid
graph LR
    KDS[Kinesis Data Streams] --> Flink[Managed Flink]
    MSK[Amazon MSK] --> Flink
    Flink --> S3[Amazon S3]
    Flink --> DDB[DynamoDB]
    Flink --> KDF[Kinesis Firehose]
    Flink --> CW[CloudWatch]
```

## 核心能力（Key Capabilities）

| 功能 | 说明 |
|---------|---------|
| **全托管** | 自动配置资源、扩缩容、容错 |
| **多可用区（Multi-AZ）** | 跨可用区部署，具备弹性 |
| **Auto-scaling** | 随负载动态调整计算资源 |
| **检查点（Checkpointing）** | 自动保存状态快照，用于容错 |
| **语言** | Java、Scala、Python、SQL |
| **数据源（Sources）** | Kinesis Data Streams、MSK、S3 |
| **输出（Sinks）** | S3、DynamoDB、Kinesis Firehose、CloudWatch |

## 窗口操作（Windowing Operations） `#exam-tip`

| 窗口类型 | 说明 | 使用场景 |
|-------------|-------------|----------|
| **Tumbling（滚动窗口）** | 固定、不重叠的时间区间 | 统计每分钟事件数 |
| **Sliding（滑动窗口）** | 重叠、连续的时间区间 | 最近一小时的移动平均 |
| **Session（会话窗口）** | 按活动间隔划分 | 用户会话分析 |

> **Tumbling** = 每个事件只属于一个窗口；**Sliding** = 事件可能属于多个窗口 `#exam-tip`

## 核心功能（Key Features）

### 有状态流处理（Stateful Stream Processing）
- 跨事件维护状态（如累计计数、聚合）
- 通过 **检查点** 保存状态
- 故障后利用检查点自动恢复
- 除自动检查点外，还支持手动 **快照（snapshot）** 做应用备份

### 复杂事件处理（CEP, Complex Event Processing）
- 在实时流中识别模式和关联
- 欺诈检测、异常检测、趋势识别

### 持续 SQL 查询（Continuous SQL Queries）
- 在流数据上运行 SQL，驱动实时仪表板
- 不写 Java/Scala 也能做时间序列分析

## 使用场景（Use Cases）

- **实时仪表板**：实时指标和 KPI
- **异常/欺诈检测**：对流做模式匹配
- **预测性维护**：分析 IoT 数据
- **时间序列分析**：金融、电信、医疗
- **ETL 数据增强**：入库前实时转换数据

## 考试要点（Exam Tips） `#exam-tip`

- 前身是 **Kinesis Data Analytics**，考题可能用任一名称
- 需要带复杂逻辑的 **实时流处理**（不只是投递）时使用
- **窗口**（tumbling vs sliding）是常见考点
- 数据源 **同时支持** Kinesis Data Streams 和 MSK
- **检查点** 实现容错的有状态处理
- 需要 **有状态处理** 或 **窗口计算** 时选 Flink 而不是 Lambda
- **SQL 支持** 让时间序列分析无需写代码

## 易错点（Gotchas） `#gotcha`

- **与 Firehose 不同**：Flink 负责处理，Firehose 负责投递
- 考试要求理解窗口概念
- 简单流处理用 Flink 比 Lambda 更复杂、更贵
- 改名（原 Kinesis Data Analytics）在考试中容易混淆

## 相关主题（Related Topics）
- [Amazon Kinesis Streams](./amazon-kinesis-streams.md) - 流数据源
- [Amazon MSK](./amazon-msk.md) - Kafka 流数据源
- [Amazon Kinesis Firehose](./amazon-kinesis-firehose.md) - 流数据投递
