# Amazon SQS

**Tags:** `#core` `#exam-tip`

**Amazon Simple Queue Service (SQS)** —— 全托管消息队列服务，用于 **解耦（decoupling）** 和扩展微服务、分布式系统和 Serverless 应用。

## 队列类型（Queue Types） `#exam-tip`

| 特性 | Standard Queue | FIFO Queue |
|---|---|---|
| **吞吐量** | 近乎无限 | 300 msg/sec（批量可达 3,000） |
| **顺序** | 尽力而为（best-effort） | **严格有序（按 Message Group ID）** |
| **投递语义** | **至少一次（at-least-once）**（可能重复） | **恰好一次（exactly-once）** |
| **消息大小** | 256 KB | 256 KB |
| **命名** | 任意名称 | 必须以 **`.fifo`** 结尾（后缀计入 80 字符的队列名上限） |
| **去重** | 否 | 5 分钟去重窗口 |

> 注：Standard 队列的吞吐量官方说法是"近乎无限"，旧资料的约 15,000 msg/sec 并非上限。FIFO 队列开启高吞吐模式（high throughput mode）后，吞吐量可远超 300/3,000。2025 年 8 月起 SQS 消息大小上限提高到 1 MiB（考试题目中多仍按 256 KB）。

> **无法转换** Standard → FIFO，必须新建 FIFO 队列。

## 消息生命周期（Message Lifecycle） `#core`

```mermaid
graph LR
    Producer --> Queue[SQS Queue]
    Queue --> Consumer[Consumer polls]
    Consumer --> Process[Process message]
    Process --> Delete[Delete message]
    Process -.->|Failed| Visible[Message becomes visible again]
    Visible -.->|MaxReceiveCount exceeded| DLQ[Dead-Letter Queue]
```

## 关键配置（Key Configuration） `#exam-tip`

| 设置 | 默认值 | 最大值 | 说明 |
|---|---|---|---|
| **保留期（Retention）** | 4 天 | **14 天** | 消息在队列中保留多久 |
| **可见性超时（Visibility timeout）** | 30 秒 | **12 小时** | 被接收后对其他消费者隐藏 |
| **延迟队列（Delay queue）** | 0 秒 | **15 分钟** | 推迟投递（队列级 `DelaySeconds`） |
| **消息计时器（Message timer）** | 0 秒 | **15 分钟** | 单条消息的初始不可见时间 |
| **长轮询等待** | 0 秒 | **20 秒** | `ReceiveMessageWaitTimeSeconds` |

## 轮询机制（Polling Mechanisms） `#exam-tip`

| 类型 | 行为 | 成本 |
|---|---|---|
| **短轮询（Short Polling）** | 立即返回（即使队列为空） | **较高**（大量空响应） |
| **长轮询（Long Polling）** | 最多等待 20 秒直到有消息 | **较低**（API 调用更少） |

> **最佳实践**：始终使用 **长轮询** 来降低成本。

## 死信队列（DLQ, Dead-Letter Queues） `#exam-tip`

- 处理失败的消息在超过 **MaxReceiveCount** 后被移入 DLQ
- 默认 MaxReceiveCount：**10**
- **Redrive policy**：在源队列上配置，指定 DLQ 和阈值
- DLQ 必须与源队列 **类型相同**（Standard → Standard，FIFO → FIFO）
- 用于 **调试** 失败的消息

> DLQ **不能** 用来推迟投递，推迟请用延迟队列。

## 安全（Security）

| 功能 | 说明 |
|---|---|
| **传输中** | HTTPS 终端节点 |
| **静态** | **SSE-KMS**（只加密消息体，不加密元数据） |
| **访问控制** | IAM 策略 + 队列访问策略 |
| **VPC 访问** | 通过 AWS PrivateLink 的 **VPC endpoints**（不走公网） |

> 注：除 SSE-KMS 外还有 SQS 托管密钥的 SSE-SQS，新建队列默认启用 SSE-SQS。

## 基于 SQS 的 Auto Scaling `#exam-tip`

- 目标跟踪（target tracking）使用 **每实例积压量（backlog per instance）** 指标：
  - `Backlog per instance = ApproximateNumberOfMessages / InService instances`
  - 目标值 = 每个实例可接受的积压量
- **不要** 单独用 `ApproximateNumberOfMessagesVisible`（不会随实例数成比例变化）

**计算示例：**
- 10 个实例、队列 1,500 条消息 → 每实例 150 条
- 每条消息处理 0.1 秒 → 150 条需要 **15 秒**
- 要把处理时间降到 **10 秒** → 可接受积压量 = 100，实例数增加到 **15**

## SQS vs Kinesis Data Streams `#exam-tip`

| 特性 | SQS | Kinesis Data Streams |
|---|---|---|
| **模式** | 消息队列（拉取） | 实时数据流 |
| **顺序** | 仅 FIFO 有序 | **始终有序**（按分片） |
| **投递语义** | 至少一次 / 恰好一次 | 至少一次（消费端需幂等） |
| **保留期** | 4 天（最长 14 天） | 24 小时（最长 **365 天**） |
| **消息大小** | 256 KB | **1 MB** |
| **扩展** | 自动 | Provisioned 模式手动管理分片，或用 On-Demand 模式自动扩展 |
| **重放** | 否（消费后即删除） | **是**（支持多个消费者） |
| **DLQ** | **是** | 否 |
| **延迟** | <10 ms | 毫秒级 |
| **计费** | 按请求 | 按分片小时（shard-hour） |
| **使用场景** | 解耦、异步处理 | **流处理**、实时分析 |

> 注：旧资料写 Kinesis Data Streams 为"恰好一次"，实际是至少一次（生产者或消费者重试都可能产生重复记录）；Kinesis Data Streams 自 2021 年起提供 On-Demand 容量模式，不再只能手动管理分片。

## 最佳实践（Best Practices） `#important`

1. 处理完 **一定要删除消息**，否则会一直保留
2. 使用 **长轮询** 降低成本
3. 不同 **优先级** 的任务用不同队列
4. 敏感数据启用 **SSE-KMS**
5. 用 **DLQ** 处理失败消息

## 考试要点（Exam Tips） `#exam-tip`

- **"解耦"** 或 **"缓冲"** → **SQS**（如缓冲数据库写入的流量高峰）
- **"恰好一次处理"** → **SQS FIFO**
- **"长轮询"** → 降低成本（设置 `ReceiveMessageWaitTimeSeconds`）
- **"消息未删除"** → 可见性超时后会被再次处理
- **"Backlog per instance"** → SQS Auto Scaling 的正确指标
- **SNS + SQS 扇出** → 经典架构模式
- **FIFO 队列名** 必须以 `.fifo` 结尾

## 易错点（Gotchas） `#gotcha`

- Standard 队列 **无法转换** 为 FIFO，只能重建
- SSE 只加密 **消息体**，不加密元数据（ID、时间戳）
- FIFO 吞吐量明显更低（300 msg/s vs 近乎无限）
- **消息会一直保留** 直到显式删除，处理逻辑要设计成幂等（idempotent）
- DLQ 不能 **推迟** 投递，用延迟队列
- 单独用 `ApproximateNumberOfMessagesVisible` 做 Auto Scaling 是 **错误指标**

## 相关主题（Related Topics）
- [Amazon SNS](./amazon-sns.md) - 发布/订阅消息
- [AWS Lambda](../compute/aws-lambda.md) - Serverless 消费者
- [Amazon Kinesis Streams](../analytics/amazon-kinesis-streams.md) - 实时流处理
