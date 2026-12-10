# Amazon SNS

**Tags:** `#core` `#exam-tip`

**Amazon Simple Notification Service (SNS)** —— 全托管的 **发布/订阅（pub/sub）** 消息服务，可把通知同时扇出（fan-out）给多个订阅者。

## 核心概念（Core Concepts） `#core`

- **Topic（主题）**：发布消息的中心通道
- **Publisher（发布者）**：向 topic 发送消息
- **Subscriber（订阅者）**：从 topic 接收消息
- **扇出（Fan-Out）**：一条消息 → 同时投递给多个订阅者

## 订阅者类型（Subscriber Types） `#exam-tip`

| 订阅者 | 使用场景 |
|---|---|
| **Amazon SQS** | 消息入队，异步处理 |
| **AWS Lambda** | 触发 Serverless 处理 |
| **HTTP/HTTPS** | 通过 Webhook 推送到 Web 服务器 |
| **Email/Email-JSON** | 邮件通知 |
| **SMS** | 短信告警 |
| **Amazon Data Firehose** | 投递到 S3、Redshift 等 |
| **Mobile Push** | FCM（原 GCM）、APNS、ADM |

> 注：Kinesis Data Firehose 已更名为 Amazon Data Firehose；Google GCM 已被 FCM（Firebase Cloud Messaging）取代。

- 移动推送流程：创建 platform application → 注册 platform endpoints → 向 endpoint 发布消息

## SNS + SQS 扇出模式（Fan-Out Pattern） `#exam-tip`

```mermaid
graph LR
    App[Application] --> SNS[SNS Topic]
    SNS --> SQS1[SQS Queue 1<br/>Order Processing]
    SNS --> SQS2[SQS Queue 2<br/>Analytics]
    SNS --> SQS3[SQS Queue 3<br/>Notifications]
    SNS --> Lambda[Lambda Function]
```

- 发布一次 → 投递到 **多个 SQS 队列**
- 每个队列独立处理（数据持久化、重试、延迟处理）
- SQS 队列的 **访问策略（access policy）** 必须允许 SNS 发送消息
- 订阅者可以随时动态增删

## 消息过滤（Message Filtering） `#exam-tip`

- 在订阅级别配置 **过滤策略（filter policy）**，可基于消息属性或消息体（payload）
- 订阅者 **只接收相关消息**
- 减少不必要的处理和网络流量

> 注：旧资料写的是仅支持基于属性的过滤；SNS 自 2022 年起也支持基于消息体（payload-based）的过滤。

## FIFO Topics `#exam-tip`

| 特性 | Standard | FIFO |
|---|---|---|
| **顺序** | 尽力而为（best effort） | **严格有序（按 Message Group ID）** |
| **去重** | 否 | **是（Deduplication ID 或基于内容去重）** |
| **吞吐量** | 高（每秒数百万条） | **300 msg/s**（批量可达 3,000） |
| **订阅者** | 所有类型 | **仅 SQS 队列** |

> 注：SNS FIFO topics 起初只能投递到 SQS FIFO 队列，现在也可投递到 SQS Standard 队列，但只有 FIFO 队列能保持顺序和去重。FIFO topics 还支持消息存档与重放（archive & replay）。

## 限制与扩展性（Limits & Scalability）

| 指标 | 数值 |
|---|---|
| **每个 topic 的订阅数** | 12,500,000 |
| **每个账户的 topic 数** | 100,000 |
| **消息大小** | 256 KB |

## S3 事件通知（S3 Event Notifications） `#exam-tip`
- S3 可向 SNS topic 发送事件通知（如对象创建）
- S3 **不会** 把数据写入 SNS，只发送事件元数据
- 常见模式：S3 → SNS → 多个 SQS 队列（扇出）

## 安全（Security）

| 功能 | 说明 |
|---|---|
| **传输中** | HTTPS 加密 |
| **静态** | AWS KMS 加密 |
| **访问控制** | IAM 策略 + topic 访问策略（可按源 IP、请求时间等条件限制） |
| **跨账户** | 通过 IAM 策略支持 |

## SNS vs SQS `#exam-tip`

| 特性 | SNS | SQS |
|---|---|---|
| **模式** | **发布/订阅**（推送） | **队列**（拉取） |
| **投递方式** | 推送给订阅者 | 消费者轮询队列 |
| **持久化** | 否（发完即忘，fire & forget） | **是**（最长保留 14 天） |
| **消费者** | 多个订阅者 | 通常是一个消费者组 |
| **使用场景** | **扇出**、通知 | **解耦**、缓冲 |
| **顺序** | 有 FIFO | 有 FIFO |

## 考试要点（Exam Tips） `#exam-tip`

- **"扇出"** 或 **"多个订阅者"** → **SNS**
- **"SNS + SQS"** = 经典解耦模式（考试非常常见）
- **S3 事件通知** 可以发到 SNS、SQS 或 Lambda
- **SNS FIFO** 只能扇出到 **SQS** 队列，要保证顺序必须用 **SQS FIFO**
- SNS **不持久化** 消息，需要持久性时搭配 SQS
- **消息过滤** 可减少下游处理量

## 易错点（Gotchas） `#gotcha`

- SNS **不会** 持久化消息：投递失败会按重试策略重试，最终仍失败则丢失（可配置 DLQ，或用 SQS 做持久化）
- **FIFO topics** 只支持 **SQS** 队列作为订阅者
- FIFO 吞吐量远低于 Standard（300 vs 每秒数百万）
- S3 发给 SNS 的是 **事件通知**，不是实际数据
- 消息大小上限：**256 KB**（大 payload 放 S3）

## 相关主题（Related Topics）
- [Amazon SQS](./amazon-sqs.md) - 消息队列
- [AWS Lambda](../compute/aws-lambda.md) - Serverless 计算目标
- [Amazon EventBridge](./amazon-eventbridge.md) - 事件驱动架构
