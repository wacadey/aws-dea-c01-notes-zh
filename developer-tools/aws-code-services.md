# AWS Code Services

**Tags:** `#core` `#exam-tip`

AWS 提供一套全托管的 CI/CD 服务：**CodeCommit**（源码）、**CodeBuild**（构建）、**CodeDeploy**（部署）和 **CodePipeline**（编排），组合起来实现软件交付自动化。

---

## CI/CD 流水线概览

```mermaid
graph LR
    A[CodeCommit<br/>Source Control] -->|trigger| B[CodeBuild<br/>Build & Test]
    B -->|artifact| C[CodeDeploy<br/>Deploy]
    D[CodePipeline] -.->|orchestrates| A
    D -.->|orchestrates| B
    D -.->|orchestrates| C

    style A fill:#f9a825,stroke:#333,color:#000
    style B fill:#42a5f5,stroke:#333,color:#000
    style C fill:#66bb6a,stroke:#333,color:#000
    style D fill:#ab47bc,stroke:#333,color:#fff
```

**CodePipeline** 编排整个流程：**CodeCommit** 中的源码变更触发 **CodeBuild** 编译/测试，再由 **CodeDeploy** 发布到生产环境。

---

## AWS CodeCommit `#core`

**AWS CodeCommit** 是全托管、基于 Git 的源码管理服务，用于托管私有仓库。

> **注：** CodeCommit 曾于 2024 年 7 月 25 日起停止对新客户开放，AWS 当时建议迁移到 GitHub 等 Git 服务；2025 年 11 月 AWS 宣布恢复 CodeCommit 的正常可用。考题里 CodeCommit 和 GitHub 作为 CodePipeline 源都可能出现。

### 核心功能（Key Features）
- **私有 Git 仓库**：安全、可扩展、高可用
- **IAM 集成**：细粒度访问控制（用户/角色级权限）
- **加密**：静态加密（AWS KMS）和传输加密（HTTPS/SSH）
- **事件通知**：通过 SNS、Lambda 或 EventBridge（原 CloudWatch Events）触发
- **Pull Request**：带审批规则（approval rules）的代码评审流程

### 认证方式（Authentication Methods） `#exam-tip`
| 方式 | 协议 | 说明 |
|--------|----------|---------|
| **HTTPS（Git 凭证）** | HTTPS | IAM 生成的用户名/密码 |
| **SSH 密钥** | SSH | 将公钥上传到 IAM 用户 |
| **AWS CLI 凭证助手（credential helper）** | HTTPS | 直接使用 IAM 凭证 |

---

## AWS CodeBuild `#core`

**AWS CodeBuild** 是全托管、Serverless 的构建服务，负责编译代码、运行测试并生成可部署的产物（artifact）。

### 核心功能（Key Features）
- **全托管**：无需创建或管理服务器
- **自动扩展**：自动扩展以支持并发构建
- **按用量付费**：只按实际消耗的构建分钟计费
- **`buildspec.yml`**：定义构建命令、阶段、环境变量和产物
- **Docker 支持**：通过 Docker 镜像自定义构建环境
- **VPC 访问**：构建过程可访问 VPC 内的资源
- 每次构建在隔离环境中运行，保证安全

### buildspec.yml 结构 `#exam-tip`

```yaml
version: 0.2
phases:
  install:
    runtime-versions:
      python: 3.11
    commands:
      - pip install -r requirements.txt
  pre_build:
    commands:
      - echo "Running tests..."
      - pytest
  build:
    commands:
      - echo "Building artifact..."
      - zip -r app.zip .
  post_build:
    commands:
      - echo "Build complete"
artifacts:
  files:
    - app.zip
cache:
  paths:
    - '/root/.cache/pip/**/*'
```

### 构建阶段（Build Phases）
1. **SUBMITTED**：构建已提交排队
2. **PROVISIONING**：准备构建环境
3. **DOWNLOAD_SOURCE**：拉取源码
4. **INSTALL**：安装依赖
5. **PRE_BUILD**：构建前命令（测试、lint）
6. **BUILD**：主构建命令
7. **POST_BUILD**：构建后命令（通知、清理）
8. **UPLOAD_ARTIFACTS**：上传输出产物（S3）
9. **FINALIZING**：收尾清理

---

## AWS CodeDeploy `#core`

**AWS CodeDeploy** 自动将应用部署到 **EC2**、**Lambda**、**ECS** 和 **本地（on-premises）** 服务器。

### 核心功能（Key Features）
- **多种目标**：EC2、Lambda、ECS、本地服务器（适合混合云）
- **部署策略**：滚动（rolling）、蓝绿（blue/green）、就地（in-place）、金丝雀（canary）
- **回滚**：部署失败或触发 CloudWatch 告警时自动回滚
- **`appspec.yml`**：定义部署动作和生命周期钩子（lifecycle hooks）
- **CodeDeploy Agent**：EC2/本地实例上必须安装

### 部署策略（Deployment Strategies） `#exam-tip`

| 策略 | 目标 | 工作方式 | 停机 |
|----------|--------|--------------|----------|
| **In-Place（Rolling）** | EC2、本地 | 分批更新实例 | 每批短暂停机 |
| **Blue/Green** | EC2、ECS | 新建一套环境，再切换流量 | 无 |
| **Canary** | Lambda、ECS | 先把一定比例的流量切到新版本 | 无 |
| **Linear** | Lambda、ECS | 按相等增量逐步切换流量 | 无 |
| **All-at-Once** | Lambda | 立即切换 100% 流量 | 无（Lambda） |

### appspec.yml 生命周期钩子（EC2） `#exam-tip`

```
BeforeInstall → Install → AfterInstall → ApplicationStart → ValidateService
```

- **BeforeInstall**：安装前脚本（备份、清理）
- **AfterInstall**：安装后任务（配置、权限）
- **ApplicationStart**：启动应用服务
- **ValidateService**：验证部署是否健康

---

## AWS CodePipeline `#core`

**AWS CodePipeline** 是全托管的 CI/CD 编排服务，自动化构建、测试和部署流程。

### 核心功能（Key Features）
- **端到端自动化**：编排 源码 → 构建 → 测试 → 部署
- **多种源**：CodeCommit、GitHub、S3、Bitbucket、ECR
- **按阶段组织（Stage-based）**：定义串行或并行的阶段及其动作（action）
- **人工审批**：用人工评审卡住部署（SNS 通知）
- **跨区域/跨账户**：部署到多个账户和区域
- **EventBridge（原 CloudWatch Events）**：按计划或事件触发流水线
- **部署目标** 还包括 CloudFormation、Elastic Beanstalk、ECS 等；支持按条件执行（conditions）

### 流水线结构（Pipeline Structure） `#exam-tip`

```
Pipeline
├── Stage 1: Source (CodeCommit / GitHub / S3)
│   └── Action: PollForSourceChanges
├── Stage 2: Build (CodeBuild)
│   └── Action: Build & Test
├── Stage 3: Approval (Manual)
│   └── Action: SNS notification → Human review
└── Stage 4: Deploy (CodeDeploy / CloudFormation / ECS)
    └── Action: Deploy to production
```

### 产物流转（Artifact Flow）
- 每个阶段产出/消费的 **产物** 存放在 **S3**
- 产物通过流水线的 **artifact bucket** 在阶段间传递
- **输入产物（Input artifacts）**：被某个动作消费
- **输出产物（Output artifacts）**：由某个动作产出，传给下一阶段

---

## 服务对比（Service Comparison） `#exam-tip`

| 特性 | **CodeCommit** | **CodeBuild** | **CodeDeploy** | **CodePipeline** |
|---------|----------------|---------------|----------------|------------------|
| **用途** | 源码管理 | 构建与测试 | 部署 | 编排 |
| **类型** | Git 仓库 | 构建服务 | 部署服务 | 流水线服务 |
| **配置文件** | N/A | `buildspec.yml` | `appspec.yml` | 流水线 JSON/YAML |
| **计费** | 按活跃用户 | 按构建分钟 | EC2/Lambda/ECS 免费；本地服务器按实例更新次数计费 | V1 按活跃流水线/月；V2 按动作执行分钟 |
| **目标** | N/A | N/A | EC2、Lambda、ECS、本地 | 所有 Code* 服务 + 第三方 |
| **托管方式** | 全托管 | Serverless | 基于 Agent（EC2）/ 托管（Lambda） | 全托管 |
| **状态** | 不再对新客户开放 | 可用 | 可用 | 可用 |

> 注：旧资料写 CodeDeploy "Lambda/ECS 部署按次收费"，实际部署到 EC2、Lambda、ECS 均免费，只有部署到本地服务器按实例更新收费；CodePipeline 另有 V2 类型，按动作执行时长计费。

---

## 常见集成模式（Common Integration Patterns） `#exam-tip`

### 用 GitHub 作为源（替代 CodeCommit）
- CodePipeline 通过 **AWS CodeConnections**（原 CodeStar Connections）支持 **GitHub v2 连接**
- 也可用 GitHub Actions 替代 CodeBuild

> 注：AWS CodeStar Connections 已更名为 AWS CodeConnections。

### CloudFormation 部署
- CodePipeline 可通过 **CloudFormation 动作** 部署（创建/更新堆栈）
- 常用于基础设施变更与应用代码一起发布

### 多账户部署
- 在 CodePipeline 中使用 **跨账户角色（cross-account roles）**
- 依次部署到不同 AWS 账户中的 dev → staging → production

---

## 考试要点（Exam Tips） `#exam-tip`

- **`buildspec.yml`** = CodeBuild，**`appspec.yml`** = CodeDeploy：要分清哪个文件属于哪个服务
- **Blue/Green** 是最安全的部署策略：切回流量即可秒级回滚
- **CodePipeline** 是编排者，本身不负责构建或部署
- **CodePipeline 源**：CodeCommit、GitHub（通过 CodeConnections）、S3、ECR 都可以
- **人工审批** 阶段用 **SNS** 发通知
- **跨账户部署** 需要在目标账户中配置 IAM 角色
- **CodeBuild 可以在 VPC 内运行**：构建需要访问 RDS、ElastiCache 等时使用
- **Lambda 部署** 通过 CodeDeploy + 别名（alias）实现 **流量切换（traffic shifting）**（canary/linear）

## 易错点（Gotchas） `#gotcha`

- EC2/本地目标上必须安装并运行 **CodeDeploy Agent**；Lambda/ECS 不需要
- 默认情况下 **buildspec.yml 必须放在仓库根目录**（或在 CodeBuild 项目配置中指定路径）
- **CodePipeline 产物** 存在 S3 中，要确保存储桶策略和 KMS 密钥权限正确
- **CodeDeploy 回滚** 会创建一次 **新的** 部署（而不是撤销），重新部署上一个正常版本
- **流水线执行**：流水线运行期间有新提交，会排队等待下一次执行（不会取消当前执行）
- **CodeCommit 触发器**：每个仓库最多 10 个

## 相关主题（Related Topics）
- [AWS Developer Tools](./aws-developer-tools.md)
- [AWS CloudFormation](../management/aws-cloudformation.md)
- [AWS Lambda](../compute/aws-lambda.md)
- [Amazon ECS](../compute/amazon-ecs.md)
- [Amazon S3](../storage/amazon-s3.md)
- [AWS IAM](../security/aws-iam.md)
