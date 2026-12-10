# AWS Lambda

**Tags:** `#core` `#exam-tip` `#important`

**Serverless 计算** 服务，由事件触发运行代码，无需创建服务器。自动扩缩，按使用付费（按调用次数 + 运行时长）。是事件驱动型数据管道的核心组件。

## 核心概念（Core Concepts）

- **事件驱动（Event-driven）**：可由 S3、DynamoDB、Kinesis、SQS、SNS、API Gateway、EventBridge 触发
- **最长执行时间：** 每次调用 **15 分钟**
- **内存：** 128 MB – 10,240 MB（CPU 按比例分配）
- **部署包：** 解压后最大 **250 MB**（含 Layers）
- **支持语言：** Python、Node.js、Java、Go、Ruby、C#，以及自定义运行时（custom runtimes）

```mermaid
flowchart LR
    S3[S3 Event] --> L[Lambda Function]
    DDB[DynamoDB Stream] --> L
    KIN[Kinesis Stream] --> L
    SQS[SQS Queue] --> L
    API[API Gateway] --> L
    L --> T1[Transform & Load]
    L --> T2[Trigger Step Functions]
    L --> T3[Write to DynamoDB/S3]
```

## VPC 集成（VPC Integration） `#exam-tip`

- 默认：运行在 **AWS 自有的 VPC** 中（可访问 S3、DynamoDB 等公共服务）
- **启用 VPC（VPC-enabled）：** 访问私有资源（RDS、ElastiCache、Redshift）时需要
  - 需要在你的 VPC 中创建 **ENI** → 需要足够的 **IP 地址**
  - 从 VPC 内访问互联网 → 需要在公有子网中配置 **NAT Gateway**
  - 使用 **多个 AZ** 的子网以提高容错性
- **专用租期（dedicated tenancy）的 VPC** → 无法直接连接；需与默认租期的 VPC 做对等连接（peering）

## 并发与扩缩（Concurrency & Scaling） `#exam-tip`

| 特性 | 说明 |
|---|---|
| **默认并发** | 每个账户每个区域 1,000（可申请提高配额） |
| **预留并发（Reserved concurrency）** | 为函数保证容量；同时限制其最大并发 |
| **预置并发（Provisioned concurrency）** | 预热实例 → **消除冷启动（cold start）** |
| **SnapStart** | 改善不常调用函数的冷启动（支持 Java、Python、.NET） |
| **限流（Throttling）** | 达到上限时返回 `429 TooManyRequestsException` |
| **EC2ThrottledException** | VPC 中 ENI/IP 地址不足 |

> **预置并发 vs SnapStart：** 预置并发 = 始终保持预热，延迟稳定。SnapStart = 基于快照，适合调用不频繁的函数，但延迟 **不如预置并发稳定**。

> 注：旧资料称 SnapStart 仅支持 Java，已过时；2024 年 11 月起 SnapStart 也支持 Python 和 .NET 运行时。

## Lambda Layers `#exam-tip`

- ZIP 压缩包，包含共享库/依赖/自定义运行时
- 每个函数最多 **5 个 Layer**
- 按指定顺序解压到 `/opt`（后面的 Layer 可覆盖前面的）
- 每个版本 **不可变（immutable）**；Layer 版本被删除后，已使用它的函数仍可正常运行（但不能再新建引用它的函数）
- 可通过基于资源的策略共享给指定账户、AWS Organizations 或所有账户
- 函数 + Layers **解压后总大小** 必须 **< 250 MB**

## 错误处理与重试（Error Handling & Retries）

- **异步调用（Asynchronous invocation）**（S3、SNS）：自动重试 2 次
- **基于流（Stream-based）**（Kinesis、DynamoDB）：一直重试，直到数据在流中过期
- **SQS：** 可见性超时（visibility timeout）后消息回到队列
- **死信队列（DLQ, Dead Letter Queue）：** 把失败事件发送到 SQS/SNS
- **Destinations：** 把成功/失败结果路由到 SQS、SNS、Lambda 或 EventBridge
- 函数超时后，事件源通常会按其重试策略重新调用
- 函数应保持 **幂等（idempotent）**，以安全应对重试

## Lambda + EFS `#exam-tip`

- 挂载 **Amazon EFS**，实现跨调用的持久共享存储
- Lambda 必须在 **VPC** 中才能访问 EFS
- 使用场景：ML 模型文件、共享数据处理
- **会增加冷启动延迟**

## S3 Object Lambda

- 把 Lambda 挂到 S3 GET 请求上 → **在读取时实时转换数据**
- 使用场景：PII 脱敏、动态调整图片尺寸、格式转换

## 成本管理（Cost Management）

- **计费依据：** 调用次数 + 运行时长（GB-秒）
- **超时：** 1 秒 – 15 分钟（不要设得过长，避免多余费用）
- 内存越大执行越快，但单价也越高；按实际需要设置
- 对 `ConcurrentExecutions` 和 `Invocations` 设置 **CloudWatch Alarms**
- 用 **AWS Budgets** 按天监控成本
- 可用 **rate 表达式** 或 **cron 表达式** 定时调度（最小间隔：每 1 分钟）

## 安全（Security）

- **执行角色（Execution role）**（IAM 角色）：访问 AWS 服务的权限
- **基于资源的策略（Resource-based policy）**：控制谁/什么可以调用该函数
- **最小权限（Least privilege）**：只授予必需的权限
- 访问私有资源时使用 **VPC + 私有子网**

## Lambda、Batch 与 Glue 对比（Lambda vs Batch vs Glue Comparison） `#exam-tip`

| 特性 | **Lambda** | **AWS Batch** | **AWS Glue** |
|---|---|---|---|
| **类型** | Serverless 函数 | 托管批处理计算 | Serverless ETL |
| **最长运行时间** | 15 分钟 | 无限制 | 无限制 |
| **计算** | 托管（按内存配置） | EC2/Spot（Docker 容器） | 托管 Spark/Python |
| **扩缩** | 自动（按调用） | 自动（按作业队列） | 自动（按 DPU） |
| **使用场景** | 短时、事件驱动任务 | 长时间运行的批处理 | ETL/数据集成 |
| **编排** | 事件触发、Step Functions | Step Functions、CloudWatch | Glue Workflows、Step Functions |
| **语言** | Python、Node.js、Java 等 | 任意（Docker） | Python、Scala（Spark） |
| **数据量** | 小到中 | 大 | 大 |
| **计费模式** | 按调用次数 + 时长 | 按 EC2/Spot 实例 | 按 DPU-小时 |

### 如何选择（When to Choose） `#exam-tip`

- **Lambda** → 短任务（<15 分钟）、事件驱动、实时处理
- **Batch** → 长时间运行、计算密集、基于 Docker 的批处理作业
- **Glue** → ETL/ELT、需要数据目录集成、基于 Spark 的转换

## 考试要点（Exam Tips） `#exam-tip`

- **最长 15 分钟** 执行时间 —— 超过就用 Batch、Glue 或 ECS/Fargate
- **预置并发** 消除冷启动（用于对延迟敏感的场景）
- **启用 VPC 的 Lambda** 访问互联网需要 NAT Gateway
- **Layers** 在函数间共享代码（最多 5 个，解压后总计 < 250 MB）
- 异步调用失败用 **DLQ/Destinations** 处理
- **幂等函数** —— 对基于流的重试（Kinesis、DynamoDB）至关重要
- **EC2ThrottledException** = VPC 中 ENI/IP 不足
- Lambda 可挂载 **EFS**，但需要 VPC 配置，并会增加冷启动延迟
- **S3 Object Lambda** = 转换 S3 GET 的返回内容，无需另存副本

## 易错点（Gotchas） `#gotcha`

- **15 分钟是硬限制** —— 无法延长
- **冷启动** —— 启用 VPC 和挂载 EFS 的函数更慢
- **部署包限制 250 MB**（解压后，含 Layers）
- **默认 1,000 并发** 按账户/区域计算 —— 由 **所有** 函数共享
- **预留并发** 会限制该函数，同时也 **占用** 容量（其他函数可用的并发池变小）
- 如果函数一直失败，基于流的重试可能导致 **无限重试循环**
- Lambda 在 **专用租期 VPC** 中无法工作 —— 必须与默认租期 VPC 对等连接
- **SnapStart** 的延迟稳定性不如预置并发（且只支持部分运行时）

## 相关主题（Related Topics）

- [Amazon API Gateway](../integration/amazon-api-gateway.md) — API 管理
- [Amazon SQS](../integration/amazon-sqs.md) — 消息队列
- [Amazon Kinesis](../analytics/amazon-kinesis-streams.md) — 实时流处理
- [Amazon DynamoDB](../databases/amazon-dynamodb.md) — NoSQL 数据库
- [AWS Step Functions](../integration/aws-step-functions.md) — 工作流编排
