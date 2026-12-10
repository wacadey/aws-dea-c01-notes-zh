# Amazon EKS

**Tags:** `#core` `#exam-tip`

**Amazon Elastic Kubernetes Service (EKS)** 是全托管的 Kubernetes 服务，用于部署、管理和扩缩容器化应用。Kubernetes **与云厂商无关（cloud-agnostic）**，因此 EKS 很适合多云/混合云策略。

## 核心功能（Key Features）

- **托管 Kubernetes**：AWS 管理控制平面（control plane），运维负担小
- **EC2 + Fargate**：工作节点可跑在 EC2 上，也可用 Serverless 的 Fargate
- **多云兼容**：标准 Kubernetes，可从本地或其他云平台迁移过来
- **区域级部署**：一个集群部署在单个区域内，HA/DR 需按区域规划

## EKS 与 ECS 对比（EKS vs ECS） `#exam-tip`

| 特性 | **EKS** | **ECS** |
|---|---|---|
| **编排器** | Kubernetes（开源） | AWS 自有 |
| **可移植性** | 多云 / 混合云 | 仅限 AWS |
| **复杂度** | 较高（Kubernetes 生态） | 较低（上手简单） |
| **扩缩单位** | Pod | Task |
| **节点管理** | Managed/Self-managed/Fargate | EC2/Fargate |
| **适用场景** | Kubernetes 原生、多云、高级调度 | AWS 原生、较简单的容器负载 |

## 节点管理方式（Node Management Options） `#exam-tip`

| 类型 | 说明 | 管理方式 |
|---|---|---|
| **Managed Node Groups** | EKS 在 ASG 中创建和管理 EC2 节点 | 自动 |
| **Self-Managed Nodes** | 自己创建 EC2 并注册到集群 | 手动 |
| **Fargate** | Serverless，无节点需要管理 | 无需管理 |

- Managed Node Groups 支持 **On-Demand** 和 **Spot Instances**，可用于成本优化

## 存储集成（CSI） `#exam-tip`

| 存储 | 类型 | 是否兼容 Fargate |
|---|---|---|
| **Amazon EBS** | 块存储（持久卷） | 否 |
| **Amazon EFS** | 共享文件存储 | **是** |
| **FSx for Lustre** | 高性能文件系统 | 否 |
| **FSx for NetApp ONTAP** | 企业级存储 | 否 |

- 用 **StorageClass 清单（manifest）** 在集群中配置存储
- **临时卷（Ephemeral volumes）** 与 Pod 生命周期绑定，低延迟（可使用节点内存）

## 扩缩容（Scaling） `#exam-tip`

### Horizontal Pod Autoscaler（HPA）
- 根据 **CPU/内存** 指标自动调整 Pod 数量
- 流量高时扩容，流量低时缩容

### Karpenter
- 动态创建 **规格合适（right-sized）的节点**（GPU、内存优化型等）
- 让节点类型匹配负载需求，减少浪费

> 注：旧资料写"Karpenter（原名 Carpenter）"有误，Karpenter 没有用过 Carpenter 这个名字，它是 AWS 发起的开源 Kubernetes 节点自动扩缩工具。

### Cluster Autoscaler（ASG）
- 根据待调度 Pod 的资源请求扩缩 **EC2 节点数量**
- Pod 无法调度时增加节点；移除利用率低的节点

## 安全与访问控制（Security & Access Control） `#exam-tip`

### IAM Roles for Service Accounts（IRSA）
- 把 **IAM 角色直接分配给 Kubernetes Pod**
- 对 AWS 资源（S3、DynamoDB 等）实现细粒度、最小权限访问

> 注：2023 年底起还可以用 **EKS Pod Identity** 给 Pod 授予 IAM 权限，配置比 IRSA 更简单。

### 污点与容忍（Taints & Tolerations）
- 节点上的 **污点（Taints）** 会排斥大多数 Pod
- Pod 上的 **容忍（Tolerations）** 允许它被调度到有污点的节点
- 用于负载隔离和资源划分

## 监控（Monitoring）

- **CloudWatch Container Insights**：指标、日志、实时仪表板
- 自动从 EKS 集群采集数据
- 用于故障排查和性能优化

## 何时选择 EKS（When to Choose EKS） `#exam-tip`

- **Kubernetes 原生** 负载，团队已有 K8s 经验
- 从本地或多云 Kubernetes **迁移**
- 需要 **高级调度**（污点、容忍、亲和性规则）
- 需要特定 EC2 实例类型的 **GPU 负载**
- 用 **HPA** 实现基于指标的快速 Pod 扩缩

## 考试要点（Exam Tips） `#exam-tip`

- 题目提到 Kubernetes、多云或本地迁移 → 选 **EKS**
- 较简单的 AWS 原生容器负载 → 选 **ECS**
- **IRSA** = IAM 角色绑定到 Pod（而不是节点），实现最小权限
- **Fargate** 模式 = Serverless Kubernetes（无需管理节点）
- **EFS** = EKS 上唯一兼容 **Fargate** 的存储选项
- **Karpenter** = 智能创建节点（自动选择合适规格）
- **HPA** = Pod 级扩缩；**Cluster Autoscaler** = 节点级扩缩

## 易错点（Gotchas） `#gotcha`

- EKS 比 ECS 复杂，需要 Kubernetes 知识
- **EBS 卷** 限定在单个 AZ，且 **不兼容** Fargate
- EKS 上的 Fargate 有限制（不支持 DaemonSet，存储选项有限）
- 一个 EKS 集群只在单个区域内实现高可用（默认不跨区域）
- Self-managed 节点需要手动打补丁和升级

## 相关主题（Related Topics）

- [Amazon ECS](./amazon-ecs.md)
- [Amazon ECR](./amazon-ecr.md)
- [Amazon EC2](./amazon-ec2.md)
