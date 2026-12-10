# Amazon MWAA

**Tags:** `#core` `#exam-tip` `#important`

**Amazon Managed Workflows for Apache Airflow (MWAA)** —— 在云上运行 **Apache Airflow** 的全托管编排服务。用 Python 编写的 **DAG**（有向无环图，Directed Acyclic Graph）自动化复杂的数据管道。

## 核心概念（Core Concepts） `#core`

- **Apache Airflow**：开源平台，用于编写、调度和监控 **面向批处理（batch-oriented）** 的工作流
- **DAG**：用 **Python 代码** 定义的工作流，任务是节点，边是依赖关系
- **Operators**：预置的任务类型（如 S3、Glue、EMR、Lambda operators），也可自定义
- **Hooks**：连接外部系统的连接器
- **Executors**：决定任务如何执行（MWAA 使用 Celery executor）

```mermaid
graph LR
    S3[S3 Bucket DAGs + Plugins] --> MWAA[MWAA Environment Scheduler + Workers]
    MWAA --> WebUI[Airflow Web UI]
    MWAA --> Glue[AWS Glue Jobs]
    MWAA --> EMR[EMR Clusters]
    MWAA --> Lambda[Lambda Functions]
    MWAA --> Redshift[Redshift Queries]
    MWAA --> Batch[AWS Batch Jobs]
```

## 架构（Architecture） `#important`

| 组件 | 说明 |
|---|---|
| **DAG 存储** | Python 脚本存放在 **Amazon S3** |
| **运行环境** | 运行在 **VPC** 内（Web UI 可选 private 或 public 访问端点） |
| **Web UI** | Airflow Web UI，用于监控、触发、暂停任务和查看日志 |
| **自动扩缩容** | Worker 根据队列深度和任务运行时长扩缩 |
| **依赖** | 通过 S3 中的 `requirements.txt` 管理 |

## 核心功能（Key Features）

### Worker 自动扩缩容（Auto-Scaling Workers） `#exam-tip`
- 自动扩缩 **Airflow workers**，依据：
  - 队列中的任务数
  - 任务平均运行时长
- 无需人工干预

### SSH 集成（SSH Integration）
- **SSHOperator** 可连接远程 EC2 实例
- 把 `.pem` 密钥上传到 S3 中的 DAGs 目录
- 通过 `requirements.txt` 安装 `apache-airflow-providers-ssh`
- 在 Airflow UI 中创建指向目标实例的 **SSH connection**，然后在 DAG 中使用

## AWS 服务集成（AWS Service Integrations） `#core`

| 类别 | 服务 |
|---|---|
| **存储** | S3、Redshift、DynamoDB、Athena |
| **ETL** | AWS Glue、EMR |
| **计算** | Lambda、AWS Batch、Fargate、EKS |
| **机器学习** | SageMaker |
| **流处理** | Kinesis |
| **消息** | SQS、SNS |

## 安全（Security）

- 用 **IAM roles** 控制工作流访问权限
- 用 **AWS Secrets Manager** 管理凭证/API 密钥
- 支持 **传输中和静态加密**
- 运行在 **VPC** 中，实现网络隔离

## MWAA vs Step Functions `#exam-tip`

| 特性 | MWAA (Airflow) | Step Functions |
|---|---|---|
| **语言** | **Python DAGs** | **JSON/YAML (ASL)** |
| **适用于** | 复杂 ETL、批处理管道 | Serverless 微服务编排 |
| **调度** | **内置调度器**（cron） | 需配合 EventBridge 调度 |
| **开源** | **是（Apache Airflow）** | 否（AWS 专有） |
| **UI** | **功能丰富的 Airflow Web UI** | 可视化工作流设计器 |
| **扩缩容** | Worker 自动扩缩 | 自动 |
| **最长运行时间** | 基本无限制 | 1 年（Standard）/ 5 分钟（Express） |
| **计费** | 环境 + workers | 按状态转换（state transition） |
| **外部系统** | **丰富**（SSH、API、数据库） | AWS SDK 集成 |
| **使用场景** | **数据工程管道** | Serverless 编排 |

## 考试要点（Exam Tips） `#exam-tip`

- **"Apache Airflow"** 或 **"DAG"** → **MWAA**
- 涉及多个服务的 **"复杂 ETL 编排"** → MWAA
- **"基于 Python 的工作流"** → MWAA（Step Functions 用 JSON ASL）
- **"托管 Airflow"**：AWS 负责基础设施，你只写 DAG
- DAG 存放在 **S3**，不在本地
- MWAA 运行在 **VPC** 中，网络类题目要注意
- **开源** 优势：没有厂商锁定，可迁移到自建 Airflow

## 易错点（Gotchas） `#gotcha`

- **不是 Serverless**：运行在托管基础设施上（简单工作流比 Step Functions 贵）
- DAG 必须放在 **S3**，不能通过 UI 上传
- **必须使用 VPC**，增加网络配置复杂度
- 不适合 **简单的线性工作流**，这种用 Step Functions
- Worker 扩容时有冷启动时间

## 相关主题（Related Topics）
- [AWS Step Functions](./aws-step-functions.md) - 另一种编排方案
- [AWS Glue](../analytics/aws-glue.md) - Serverless ETL
- [Amazon EMR](../analytics/amazon-emr.md) - 大数据处理
- [AWS Lambda](../compute/aws-lambda.md) - Serverless 计算
