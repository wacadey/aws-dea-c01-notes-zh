# AWS Batch

**Tags:** `#core` `#exam-tip`

全托管的 **批处理计算（batch computing）** 服务。以 Docker 容器的形式在 EC2/Spot 实例上运行任意规模的批处理作业。无需管理集群，资源创建、扩缩和调度都由 AWS 负责。

## 核心概念（Core Concepts）

- **Jobs（作业）**：提交给 Batch 的工作单元（以 Docker 容器运行）
- **Job Definitions（作业定义）**：模板，指定 Docker 镜像、vCPU、内存、环境变量、IAM 角色
- **Job Queues（作业队列）**：作业在此排队等待计算资源；按优先级调度
- **Compute Environments（计算环境）**：托管或非托管的 EC2/Spot/Fargate 资源

## 核心功能（Key Features）

- **基于 Docker**：把作业打包成 Docker 镜像，可自定义运行环境
- **自动创建资源**：根据作业量和需求动态选择最合适的 EC2/Spot 实例类型和数量
- **支持 Spot Instance**：容错型负载可大幅节省成本
- **支持 Fargate**：Batch 的 Serverless 计算方式（无需管理 EC2）
- **只为作业执行期间使用的 EC2/Spot 实例付费**，空闲资源不收费
- **数组作业（Array jobs）**：并行运行同一作业的多个副本（如处理 1000 个文件）
- **作业依赖（Job dependencies）**：定义作业之间的执行顺序

## 集成方式（Integration Points） `#exam-tip`

| 服务 | 集成方式 |
|---|---|
| **AWS Step Functions** | 编排包含 Batch 作业的复杂多步工作流（含重试和错误处理） |
| **CloudWatch Events / EventBridge** | 按 cron/rate 表达式或事件触发调度批处理作业 |
| **Amazon S3** | 存放输入/输出数据 |
| **Amazon ECR** | 存放作业定义所用的 Docker 镜像 |
| **AWS Lambda** | 在事件驱动的工作流中触发 Batch 作业 |

## 计算环境（Compute Environments）

| 类型 | 说明 |
|---|---|
| **Managed** | AWS 自动创建和扩缩 EC2/Spot/Fargate 资源 |
| **Unmanaged** | 自己管理 EC2 实例；控制更多，工作量也更大 |

### 托管计算选项（Managed Compute Options）

- **EC2 On-Demand**：稳定可靠，价格可预测
- **EC2 Spot**：最高节省 90%；可能被中断
- **Fargate**：完全 Serverless，无需管理实例
- **Fargate Spot**：Serverless + Spot 价格

## AWS Batch 与 Glue 对比（AWS Batch vs Glue） `#exam-tip`

| 特性 | **AWS Batch** | **AWS Glue** |
|---|---|---|
| **用途** | 通用批处理计算 | 数据集成 / ETL |
| **计算** | EC2/Spot/Fargate（Docker） | Serverless Spark |
| **语言** | 任意（Docker 容器） | Python、Scala（Spark） |
| **使用场景** | HPC、渲染、仿真、数据处理 | ETL、数据目录、Schema 发现 |
| **编排** | Step Functions、EventBridge | Glue Workflows、Step Functions |
| **数据目录** | 无 | 内置 Data Catalog |
| **成本** | 按 EC2/Spot/Fargate 实例计费 | 按 DPU-小时计费 |

### 如何选择（When to Choose） `#exam-tip`

- **Batch** → 任意 Docker 负载、HPC、仿真、非 ETL 的数据处理、自定义运行时
- **Glue** → ETL/ELT、基于 Spark 的转换、需要数据目录集成、Schema 管理

## 考试要点（Exam Tips） `#exam-tip`

- **Batch = 基于 Docker 的批处理作业**，规模不限
- **无需管理集群**：资源创建和扩缩全托管
- 作业超过 **15 分钟** 时，选 **Batch 而不是 Lambda**
- 负载不是 ETL 或需要自定义 Docker 环境时，选 **Batch 而不是 Glue**
- Batch 中使用 **Spot Instance** → 容错型作业大幅省钱
- 用 **Step Functions** 编排多步 Batch 工作流
- **Fargate 计算** = Batch 作业无需管理 EC2
- **数组作业** 用于并行处理大量相互独立的数据项

## 易错点（Gotchas） `#gotcha`

- **默认不是 Serverless**：使用 EC2/Spot（选 Fargate 才是 Serverless）
- **Spot Instance 可能被中断**：作业要能容错或设置检查点（checkpoint）
- **没有内置数据目录**：不像 Glue，不做 Schema 发现
- **作业队列优先级** 很重要：优先级高的队列先被调度
- **必须使用 Docker**：作业必须容器化
- **计算环境** 有实例类型和 vCPU 上限

## 相关主题（Related Topics）

- [AWS Lambda](./aws-lambda.md) — Serverless 计算（短任务）
- [AWS Glue](../analytics/aws-glue.md) — Serverless ETL
- [AWS Step Functions](../integration/aws-step-functions.md) — 工作流编排
