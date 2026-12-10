# Amazon ECR

**Tags:** `#core` `#exam-tip`

**Amazon Elastic Container Registry (ECR)** 是全托管的 Docker 容器镜像仓库（registry）。用于存储、管理和部署容器镜像，与 **ECS** 和 **EKS** 深度集成。

## 核心功能（Key Features）

| 功能 | 说明 |
|---|---|
| **Private Repositories** | 私有仓库，通过 IAM 控制访问，存放内部镜像 |
| **Public Repositories** | 通过 [ECR Public Gallery](https://gallery.ecr.aws) 公开分享镜像 |
| **ECS/EKS 集成** | 任务定义（task definition）和 Pod 可直接拉取镜像 |
| **基于 S3** | 镜像存放在 S3 中，持久性和可用性高 |
| **IAM 访问控制** | 细粒度控制推送/拉取/管理权限 |
| **漏洞扫描（Vulnerability Scanning）** | 检测镜像中的已知安全问题 |
| **镜像版本与标签（Tags）** | 用标签管理多个镜像版本 |
| **生命周期策略（Lifecycle Policies）** | 按规则自动删除/归档旧镜像 |

## 工作原理（How It Works）

```mermaid
graph LR
    A[Developer] -->|docker push| B[Amazon ECR]
    B -->|docker pull| C[Amazon ECS]
    B -->|docker pull| D[Amazon EKS]
    B -->|docker pull| E[AWS Batch]
    B ---|Stored in| F[Amazon S3]
```

## 镜像生命周期策略（Image Lifecycle Policies） `#exam-tip`

- 按 **存在时间**、**标签** 或 **数量** 自动管理镜像生命周期
- 删除未打标签或过时的镜像以节省成本
- 示例：只保留最近 10 个已打标签的镜像；未打标签的镜像 7 天后删除

## 安全（Security）

- **IAM 策略**：控制谁能推送、拉取和管理镜像
- **加密**：镜像使用 **AWS KMS** 进行静态加密
- **漏洞扫描**：推送时扫描（on-push）或按需扫描（on-demand）
- **跨账户访问**：通过基于资源的策略（resource-based policy）共享仓库

## 考试要点（Exam Tips） `#exam-tip`

- ECR = AWS 容器服务的 **托管 Docker 镜像仓库**
- 镜像以 **S3** 为底层存储，持久性高
- **生命周期策略** 自动清理镜像、优化成本
- ECR 与 **ECS**、**EKS**、**Batch** 原生集成
- 用 **IAM** 做访问控制（不是 Docker Hub 凭证）
- **漏洞扫描** 有助于满足安全合规要求

## 易错点（Gotchas） `#gotcha`

- ECR 镜像是 **区域级（region-specific）** 的；需要时配置跨区域复制
- 公有仓库对 **所有人** 可见；敏感镜像要用私有仓库
- 生命周期策略只管理 ECR 中的镜像（不影响正在运行的容器）

## 相关主题（Related Topics）

- [Amazon ECS](./amazon-ecs.md)
- [Amazon EKS](./amazon-eks.md)
- [AWS Batch](./aws-batch.md)
