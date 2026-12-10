# Amazon Kinesis Data Streams

**Tags:** `#core` `#exam-tip`

实时流数据服务，用于采集、处理和分析 **高吞吐数据**（点击流、日志、IoT）。基于分片（shard）的架构，容量可配置。支持 **毫秒级延迟**，数据最长保留 **365 天**。

## 架构（Architecture） `#core`

```mermaid
graph LR
    Producers[Producers<br/>SDK / KPL / Agent] --> Shards[Kinesis Shards]
    Shards --> Consumers[Consumers<br/>KCL / Lambda / Flink]
    Shards --> EFO[Enhanced Fan-Out<br/>Dedicated throughput]
```

### 分片（Shards）
- **1 个分片** = 写入 1 MB/s + 读取 2 MB/s
- 数据按 **分区键（partition key）** 分配 → 相同的键进入同一个分片
- 记录 **在单个分片内有序**（跨分片不保证顺序）
- 单条记录默认最大 **1 MiB**，可按流调高到 **10 MiB**

> 注：2025 年 10 月起，可通过 `UpdateMaxRecordSize` 把单条记录上限调到最高 10 MiB；分片吞吐仍是写 1 MB/s、读 2 MB/s，大记录靠突发容量写入，不适合持续大量写入大记录。

### 容量模式（Capacity Modes）

| 模式 | 适用场景 | 扩缩容 |
|------|----------|---------|
| **Provisioned** | 负载可预测 | 手动管理分片 |
| **On-Demand** | 流量不可预测 | 自动扩缩容量 `#exam-tip` |

## 生产者（Producers）

| 生产者 | 适用场景 | 关键特性 |
|----------|----------|-------------|
| **AWS SDK** | 自定义应用 | `PutRecord` / `PutRecords`（批量最多 500 条） |
| **KPL** | 高吞吐 Java 应用 | 自动批处理、缓冲、重试 |
| **Kinesis Agent** | 采集日志文件（Linux） | 监控文件、自动处理日志轮转 |

- `PutRecords` 单次调用上限：**500 条记录或 10 MiB**（先到者为准）

> 注：原为 5 MB，2025 年 10 月随大记录支持提高到 10 MiB。
- Kinesis Agent 也可以把数据发送到 Firehose

### KPL 细节
- **RecordMaxBufferedTime**：控制记录发送前的缓冲时长（毫秒）
  - 值小 = 延迟低
  - 值大 = 吞吐高、API 调用少
- 默认异步发送
- 把多条记录聚合到一次 API 调用中

## 消费者（Consumers）

### 标准消费者（Standard Consumers）
- 每个分片的 **2 MB/s 由所有消费者共享**
- `GetRecords` API：每次最多 10 MB，**每分片每秒 5 次调用** 上限
- 超限 → `ProvisionedThroughputExceededException` → 使用 **退避策略（backoff）**

### Enhanced Fan-Out `#exam-tip`
- **每个消费者在每个分片上独享 2 MB/s**
- 每个注册的消费者拥有独立吞吐
- 使用 **SubscribeToShard**（推送模式，HTTP/2）
- 同一个流有 **多个消费者** 时至关重要

### Kinesis Client Library (KCL)
- 在多个 worker 间分布式处理
- **1 个分片 = 1 个 worker**（最多）
- 通过 DynamoDB 做 **检查点（checkpointing）**，记录处理进度
- worker 故障时自动重新均衡
- 检查点太频繁 → DynamoDB WCU 成本升高 `#gotcha`

### Lambda 集成
- Serverless 消费者，自动轮询流
- 随分片数扩展
- **Parallelization Factor**：每个分片可并发多个调用
- **Event Source Mapping**：有新记录时自动触发
- **死信队列（DLQ, Dead-Letter Queue）**：捕获处理失败的事件

## 扩缩容（Scaling）

| 操作 | 目的 |
|-----------|---------|
| **Shard Splitting（分片拆分）** | 增加容量（1 个分片 → 2 个） |
| **Shard Merging（分片合并）** | 降低成本（2 个分片 → 1 个） |
| **Enhanced Fan-Out** | 每个消费者独享吞吐 |
| **Resharding（重新分片）** | 增加分片以应对 `ProvisionedThroughputExceededException` |

- 扩缩容可能要 **数小时**：要提前规划
- 先处理完 **父分片（parent shard）的数据** 再处理子分片，以保证顺序 `#exam-tip`
- On-Demand 模式自动处理扩缩容

## 数据可靠性（Data Reliability）

### 去重策略（Deduplication）
- **生产者端**：网络重试可能导致重复发送
  - 方案：**唯一记录 ID** + 幂等写入（idempotent write）
- **消费者端**：失败重试可能重复处理记录
  - 方案：在目标数据存储中使用 **唯一键**

## 考试要点（Exam Tips） `#exam-tip`

- **1 个分片** = 写入 1 MB/s、读取 2 MB/s（必背）
- **Enhanced Fan-Out** = 每个消费者独享吞吐（多个消费者时使用）
- **On-Demand** = 自动扩缩容，无需管理分片
- **KCL** 用 DynamoDB 存检查点：注意 WCU 限流
- **分区键设计** 很关键：键设计差 = 热分片（hot shard）
- Lambda 的 **Parallelization Factor** 提高每个分片的并发
- **ProvisionedThroughputExceededException** → 重新分片或退避重试
- 数据保留：默认 24 小时，最长 **365 天**
- **IteratorAge** 指标 = 消费者落后多少

## 易错点（Gotchas） `#gotcha`

- 标准消费者 **共享** 每分片 2 MB/s：多个消费者时用 Enhanced Fan-Out
- KCL：**每个分片最多 1 个 worker**，worker 多于分片 = 有 worker 闲置
- KCL 检查点写 DynamoDB 太频繁会导致 **WCU 限流**
- 分片拆分/合并 **很慢**（数小时），在 Provisioned 模式下不会自动进行
- 分区键设计不当造成 **热分片**，引发限流
- 记录 **只在分片内有序**，没有全局顺序
- 保留期内可以重放数据，但没有内置去重

## 相关主题（Related Topics）
- [Amazon Kinesis Firehose](./amazon-kinesis-firehose.md) - 流数据投递
- [Amazon MSK](./amazon-msk.md) - 托管 Kafka 替代方案
- [Amazon Managed Service for Apache Flink](./amazon-managed-flink.md) - 流处理
- [AWS Lambda](../compute/aws-lambda.md) - Serverless 计算
