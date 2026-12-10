# AWS Step Functions

**Tags:** `#core` `#exam-tip` `#important`

全托管的 **Serverless 工作流编排** 服务。用可视化的 **状态机（state machine）** 协调微服务和分布式系统，状态机用 **Amazon States Language (ASL)**（基于 JSON/YAML）定义。

## 核心概念（Core Concepts） `#core`

- **State Machine（状态机）**：工作流定义
- **State（状态）**：工作流中的每一步
- **Execution（执行）**：状态机的一次运行实例
- **ASL（Amazon States Language）**：定义工作流的 JSON/YAML 声明式语言

```mermaid
graph TD
    Start([Start]) --> Task1[Task: Extract Data]
    Task1 --> Choice{Choice: Data Valid?}
    Choice -->|Yes| Transform[Task: Transform]
    Choice -->|No| Fail([Fail])
    Transform --> Parallel[Parallel: Load to Multiple Targets]
    Parallel --> S3[Task: Load to S3]
    Parallel --> Redshift[Task: Load to Redshift]
    S3 --> Success([Succeed])
    Redshift --> Success
```

## 状态类型（State Types） `#exam-tip`

| 状态 | 用途 | 要点 |
|---|---|---|
| **Task** | 执行工作（Lambda、SDK、API） | 没有分支逻辑 |
| **Choice** | 条件分支 | 根据输入评估 Choice Rules |
| **Wait** | 延迟执行 | 固定时长或指定时间戳 |
| **Parallel** | 并发分支 | 汇总所有分支结果 |
| **Map** | 遍历集合 | 对每个元素批量/并行处理 |
| **Pass** | 直接透传（不做处理） | 用于测试/占位 |
| **Succeed** | 标记工作流成功 | 终止状态 |
| **Fail** | 标记工作流失败 | 终止状态，带错误信息 |

### 状态要点（Key State Details） `#exam-tip`
- **Choice**：唯一提供 **条件逻辑**（if/else）的状态
- **Map**：处理 S3 对象、CSV 行、JSON 数组，**数据工程重点**
- **Parallel**：同时运行相互独立的任务，**没有条件逻辑**
- **Task**：通过 SDK 集成 **200+ AWS 服务**，也可调用 API Gateway 终端节点和第三方 HTTP API

## 工作流类型（Workflow Types） `#exam-tip`

| 特性 | Standard | Express |
|---|---|---|
| **最长运行时间** | **1 年** | **5 分钟** |
| **执行语义** | 恰好一次（exactly-once） | 至少一次（异步）/ 至多一次（同步） |
| **计费** | 按状态转换（state transition） | 按执行次数 + 时长 + 内存 |
| **执行历史** | 完整审计记录（记录每步输入、输出和转换） | CloudWatch Logs |
| **使用场景** | 长时间运行、需审计 | 高并发、短时任务 |

## 错误处理（Error Handling） `#important`

- **Retry**：自动重试，可配置间隔、退避（backoff）和最大次数
- **Catch**：遇到特定错误时跳转到备用状态
- 内置错误类型：`States.ALL`、`States.Timeout`、`States.TaskFailed`

## 服务集成（Service Integrations） `#core`

- **AWS Lambda**：Serverless 计算
- **AWS Glue**：ETL 作业
- **Amazon ECS/Fargate**：容器任务
- **AWS Batch**：批量计算
- **Amazon DynamoDB**：读写操作
- **Amazon SQS/SNS**：消息
- **Amazon S3**：对象操作
- **Amazon SageMaker**：机器学习训练/推理
- 通过 **AWS SDK Integration** 支持 200+ 服务

## Step Functions vs MWAA `#exam-tip`

| 特性 | Step Functions | MWAA (Airflow) |
|---|---|---|
| **语言** | JSON/YAML (ASL) | **Python DAGs** |
| **形态** | Serverless | 托管基础设施 |
| **调度** | 需配合 EventBridge | **内置 cron 调度器** |
| **适用于** | Serverless 编排 | **复杂 ETL 管道** |
| **最长运行时间** | 1 年 / 5 分钟 | 基本无限制 |
| **开源** | 否 | **是（Apache Airflow）** |
| **外部系统** | AWS SDK 集成 | **SSH、API、丰富的插件** |
| **可视化设计器** | **有** | Airflow UI（偏监控） |
| **计费** | 按状态转换 | 环境 + workers |

## 考试要点（Exam Tips） `#exam-tip`

- **"编排"** + **"Serverless"** → **Step Functions**
- **"状态机"** 或 **"工作流可视化"** → Step Functions
- **Choice 状态** = 条件逻辑（if/else 分支）
- **Map 状态** = 遍历元素（批处理）
- **最长执行 1 年**（Standard），适合长时间运行的流程
- **"可视化工作流"** → Step Functions（不是 MWAA）
- 错误处理：**Retry + Catch**（考试很爱考）
- 集成 **200+ AWS 服务**

## 易错点（Gotchas） `#gotcha`

- **Express 工作流**：最长 **5 分钟**，别和 Standard（1 年）搞混
- Express = **至少一次** 投递，不是恰好一次
- **没有内置调度器**，cron 调度要配合 EventBridge
- **Parallel ≠ Choice**：Parallel 运行所有分支，Choice 只选一个
- Map ≠ Parallel：Map 遍历 **集合中的元素**，Parallel 运行 **固定的分支**
- **ASL 是 JSON/YAML**，不是 Python；MWAA 才用 Python

## 相关主题（Related Topics）
- [AWS Lambda](../compute/aws-lambda.md) - 常见任务目标
- [Amazon MWAA](./amazon-mwaa.md) - 另一种编排方案（Airflow）
- [AWS Glue](../analytics/aws-glue.md) - ETL 集成
- [AWS Batch](../compute/aws-batch.md) - 批量计算
