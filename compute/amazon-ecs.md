# Amazon ECS

**Tags:** `#core` `#exam-tip` `#important`

**Amazon Elastic Container Service (ECS)** 是全托管的容器编排服务，可在 **EC2** 上运行 Docker 容器，也可通过 **AWS Fargate** 以 Serverless 方式运行。

## 核心组件（Core Components）

| 组件 | 说明 |
|---|---|
| **Cluster** | 集群，EC2 实例或 Fargate 任务的逻辑分组 |
| **Task Definition** | 任务定义，即蓝图：容器镜像、CPU、内存、端口、环境变量、卷、日志 |
| **Task** | 任务，任务定义的运行实例（包含一个或多个容器） |
| **Service** | 服务，维持期望的任务数量；可与负载均衡器集成 |
| **ECS Agent** | 运行在 EC2 实例上，负责把实例注册到 ECS 集群 |

## 启动类型（Launch Types） `#exam-tip`

| 特性 | **EC2 启动类型** | **Fargate 启动类型** |
|---|---|---|
| **基础设施** | 自己创建和管理 EC2 实例 | AWS 全部托管（Serverless） |
| **ECS Agent** | 每台 EC2 实例都需要 | 不需要 |
| **扩缩容** | EC2 Auto Scaling Groups | 任务级扩缩容 |
| **计费** | 按 EC2 实例计费 | 按每个任务的 vCPU + 内存计费 |
| **控制程度** | 完全控制基础设施 | 控制少，运维负担也少 |
| **使用场景** | 定制需求、GPU、成本优化 | Serverless、尽量少运维 |

## IAM 角色（IAM Roles） `#exam-tip`

| 角色 | 作用范围 | 用途 |
|---|---|---|
| **EC2 Instance Profile** | 仅 EC2 启动类型 | ECS Agent → 拉取 ECR 镜像、推送 CloudWatch 日志、访问 Secrets Manager/SSM |
| **ECS Task Role** | 每个任务 | 任务 → 访问 S3、DynamoDB 等 AWS 服务 |

- 每个服务定义 **不同的 Task Role**，实现细粒度访问控制 `#exam-tip`

## 负载均衡器集成（Load Balancer Integration） `#exam-tip`

| 负载均衡器 | 适用场景 |
|---|---|
| **ALB**（Application） | 大多数 ECS 负载；路径/主机路由，支持 WebSocket |
| **NLB**（Network） | 高吞吐、低延迟；可配合 **PrivateLink** |
| **CLB**（Classic） | 仅旧系统；**不推荐** |

## 数据卷：EFS 集成（Data Volumes - EFS Integration） `#exam-tip`

- 给 ECS 任务挂载 **Amazon EFS**，获得 **持久的共享存储**
- **EC2 和 Fargate** 两种启动类型都支持
- **Fargate + EFS = Serverless 持久存储** `#exam-tip`
- 多 AZ 共享存储，适合 CMS、媒体处理、数据管道
- **S3 不能作为文件系统挂载** 到 ECS 任务上 `#gotcha`

## Auto Scaling

- **Service Auto Scaling**：根据 CPU/内存指标调整任务数量
- **Cluster Auto Scaling**：通过 Auto Scaling Groups 扩缩 EC2 实例
- 使用 **容量提供程序（capacity providers）** 把集群扩缩容和服务扩缩容联动起来

## 监控：CloudWatch Container Insights `#exam-tip`

- 实时监控 ECS 任务和集群
- 自动生成仪表板：CPU、内存、任务状态
- 与 **CloudWatch Logs** 集成，集中管理日志
- 可为内存耗尽、任务失败等设置自定义告警

## 故障排查（Troubleshooting）

- **任务失败**：查看 CloudWatch Logs + 指标，确认是否资源耗尽（CPU/内存）
- **ECS Agent 日志**：排查注册和调度问题
- **节点问题**：检查 EC2 实例指标，确保规格合适
- 检查 **安全组**、**IAM 角色** 和 **VPC 配置**

## 与其他服务集成（Integration with Other Services）

| 服务 | 集成方式 |
|---|---|
| **Step Functions** | 编排包含 ECS 任务的多步工作流 |
| **S3** | 读取输入 / 写入输出数据 |
| **RDS / DynamoDB** | 有状态应用访问数据库 |
| **ECR** | 拉取容器镜像 |
| **CloudWatch** | 日志、指标、告警、Container Insights |

## 考试要点（Exam Tips） `#exam-tip`

- **Fargate** = Serverless 容器，无需管理 EC2
- **EC2 启动类型** = 完全控制，支持 GPU、自定义 AMI
- **Task Role** = 任务级 IAM（最小权限）；**Instance Profile** = ECS Agent 的权限
- **ALB** = 大多数 ECS 负载的首选（第 7 层路由）
- **EFS + Fargate** = Serverless 持久存储
- S3 **不能挂载** 为 ECS 的文件系统，用 EFS 代替
- **Container Insights** = 容器化应用的监控
- ECS Service 会自动维持 **期望任务数**

## 易错点（Gotchas） `#gotcha`

- **S3 不能挂载** 为 ECS 任务的文件系统
- EC2 启动类型要求每台实例都运行 **ECS Agent**
- CLB **不支持** Fargate
- 修改 Task Definition 会生成新的 **修订版本（revision）**（不能原地更新）
- Fargate 灵活性不如 EC2（不支持 GPU、不能用自定义 AMI）
- ECS Agent 需要 **正确的 IAM 权限** 才能从 ECR 拉取镜像

## 相关主题（Related Topics）

- [Amazon ECR](./amazon-ecr.md)
- [Amazon EKS](./amazon-eks.md)
- [AWS Lambda](./aws-lambda.md)
- [Amazon EC2](./amazon-ec2.md)
