# Amazon EventBridge

**Tags:** `#core` `#exam-tip`

**Serverless 事件总线（event bus）**，用于构建事件驱动架构。把来自 AWS 服务、SaaS 应用和自定义应用的事件，按规则过滤后路由到目标。

## 事件源（Event Sources） `#core`

| 事件源类型 | 说明 |
|---|---|
| **AWS 服务** | 90+ 原生集成（无需额外配置） |
| **SaaS 应用** | Zendesk、Stripe、Datadog 等，**EventBridge 独有** |
| **自定义应用** | 通过 AWS SDK 发布事件 |

## 事件路由（Event Routing）

- 事件为 **JSON 格式**，结构固定
- **规则（Rules）** 按事件属性过滤并路由到目标
- 两类规则：
  - **事件模式（Event Patterns）**：响应特定事件（如 EC2 状态变化）
  - **定时事件（Scheduled Events）**：类似 cron 的调度（如每小时一次）

### 目标（Targets） `#exam-tip`
- **15+ 种 AWS 服务目标**：Lambda、SQS、SNS、Kinesis Data Streams、Amazon Data Firehose、Step Functions、CodePipeline 等
  > 注：Kinesis Data Firehose 已更名为 Amazon Data Firehose。
- 一条规则可以路由到 **多个目标**
- 典型场景：CloudTrail 记录的 API 事件经规则转发到 Kinesis Data Streams 做实时日志分析

## 事件总线类型（Event Bus Types） `#exam-tip`

| 总线类型 | 用途 |
|---|---|
| **Default** | AWS 服务事件（自动创建） |
| **Custom** | 自己应用的事件 |
| **SaaS** | 第三方 SaaS 合作伙伴事件 |

### 跨账户事件路由（Cross-Account Event Routing） `#important`
- 通过 **基于资源的策略（resource-based policies）** 共享事件总线
- 把 **多个 AWS 账户** 的事件汇总到一个中心账户
- 在整个 **AWS Organization** 范围汇总，做集中监控

## 高级功能（Advanced Features）

### 事件存档与重放（Event Archive and Replay） `#exam-tip`
- **Archive**：存储全部或过滤后的事件，可永久保留或设定保留期
- **Replay**：重新处理已存档的事件，用于调试、测试或重新处理
- 对 **灾难恢复** 和 **故障排查** 很关键

### Schema Registry 与 Schema Discovery
- **自动发现** 总线上事件的结构（schema）
- **Schema Registry**：存储、版本化和管理 schema
- **代码绑定（Code bindings）**：自动生成应用处理事件所需的代码

## 性能（Performance）

| 指标 | 数值 |
|---|---|
| **延迟** | 约 0.5 秒 |
| **吞吐量** | 有默认限额，可通过 AWS Support 提升 |

## 安全（Security）
- 用 **IAM 策略** 控制发布/订阅权限
- 用 **基于资源的策略** 实现跨账户访问
- 事件 **传输中加密**（HTTPS）

## EventBridge vs SNS vs SQS `#exam-tip`

| 特性 | EventBridge | SNS | SQS |
|---|---|---|---|
| **模式** | 事件总线 + 规则 | 发布/订阅（Pub/sub） | 消息队列 |
| **SaaS 集成** | **是（原生）** | 否 | 否 |
| **内容过滤** | **高级（JSON）** | 基于属性或消息体 | 否 |
| **Schema 发现** | **是** | 否 | 否 |
| **存档与重放** | **是** | 仅 FIFO topics | 仅 DLQ |
| **目标** | 15+ 种服务 | 订阅者 | 消费者 |
| **使用场景** | 事件路由/编排 | 扇出（fan-out）通知 | 解耦/缓冲 |

> 注：SNS 自 2022 年起支持基于消息体（payload）的过滤，不再只是基于消息属性；SNS FIFO topics 自 2023 年起支持消息存档与重放。

## 考试要点（Exam Tips） `#exam-tip`

- **"事件驱动"** + **"SaaS 集成"** → **EventBridge**
- **"Cron 调度"** 或 **"定时触发 Lambda"** → EventBridge 规则
- **"跨账户汇总事件"** → EventBridge 跨账户
- **"重放事件"** → EventBridge Archive and Replay
- **"Schema 发现"** → EventBridge Schema Registry
- EventBridge 取代了 **CloudWatch Events**（底层是同一个服务）

## 易错点（Gotchas） `#gotcha`

- 不用于 **直接的消息排队**，那是 SQS 的事
- 延迟约 0.5 秒，不适合亚毫秒级要求
- 有默认吞吐限额，高流量需申请提升
- **不保证顺序**，严格有序用 SQS FIFO

## 相关主题（Related Topics）
- [AWS Lambda](../compute/aws-lambda.md) - 常见事件目标
- [Amazon SQS](./amazon-sqs.md) - 消息队列
- [Amazon SNS](./amazon-sns.md) - 发布/订阅消息
- [AWS Step Functions](./aws-step-functions.md) - 工作流编排
