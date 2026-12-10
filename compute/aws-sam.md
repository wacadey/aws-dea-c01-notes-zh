# AWS SAM

**Tags:** `#core` `#exam-tip`

开源的 **基础设施即代码（IaC, Infrastructure as Code）** 框架，用于构建 Serverless 应用。在 CloudFormation 基础上扩展，用简化的 YAML 语法定义 Lambda、API Gateway、DynamoDB 等 Serverless 资源。

## 核心概念（Core Concepts）

- **SAM Template**：简化的 YAML（扩展自 CloudFormation），定义 Serverless 资源
- **SAM CLI**：在本地和 AWS 上构建、测试、调试和部署
- **SAM Project**：由 `sam init` 创建，包含模板和函数代码

## 常用命令（Key Commands） `#exam-tip`

| 命令 | 用途 |
|---|---|
| `sam init` | 创建新的 SAM 项目 |
| `sam build` | 处理模板，并把代码和依赖一起打包 |
| `sam deploy` | 上传到 S3，创建 CloudFormation 变更集（change set），部署堆栈 |
| `sam local invoke` | 在本地测试 Lambda 函数（基于 Docker） |
| `sam local start-api` | 在本地运行 API Gateway |
| `sam sync` | **快速同步**：推送代码变更，无需完整部署（绕过 CloudFormation） |
| `sam validate` | 校验 SAM 模板 |

## 核心功能（Key Features）

- **简写 YAML**：定义 Serverless 资源比原生 CloudFormation 行数少
- **完全兼容 CloudFormation**：支持 Outputs、Mappings、Parameters、Resources
- **本地测试**：`sam local invoke` 在本地 Docker 容器中运行 Lambda
- **本地 API Gateway**：`sam local start-api` 模拟 API Gateway
- **CodeDeploy 集成**：Lambda 函数的蓝绿部署（blue/green deployment）
- **SAM Accelerate**：优化部署，缩短迭代等待时间
- **`sam sync`**：直接更新 Lambda，不经过 CloudFormation；迭代最快

## 部署流程（Deployment Flow）

```mermaid
flowchart LR
    A[sam init] --> B[Write Lambda Code]
    B --> C[Define SAM Template]
    C --> D[sam build]
    D --> E[sam deploy]
    E --> F[Upload to S3]
    F --> G[CloudFormation Change Set]
    G --> H[Stack Created/Updated]
```

## 调试与 IDE 支持（Debugging & IDE Support）

- **SAM CLI 调试**：在本地模拟 Lambda 运行时，可设置断点
- 通过 AWS Toolkits 进行 **单步调试（step-through debugging）**，支持：
  - VS Code、PyCharm、IntelliJ、Cloud9
- **AWS Toolkits**：在 IDE 中构建、测试、调试、部署 Lambda

> 注：AWS Cloud9 自 2024 年 7 月起不再对新客户开放。

## SAM、CDK 与 CloudFormation 对比（SAM vs CDK vs CloudFormation） `#exam-tip`

| 特性 | **SAM** | **CDK** | **CloudFormation** |
|---|---|---|---|
| **侧重** | Serverless 应用 | 所有 AWS 基础设施 | 所有 AWS 基础设施 |
| **语法** | 简化的 YAML | 编程语言（TS、Python、Java） | YAML / JSON |
| **抽象层次** | 高（Serverless） | 高（constructs） | 低（原始模板） |
| **本地测试** | `sam local invoke` ✅ | 有限 | 无 |
| **部署** | `sam build` → `sam deploy` | `cdk synth` → `cdk deploy` | 手动上传模板 |
| **学习曲线** | 简单（Serverless） | 中等（需编程） | 陡峭（模板冗长） |
| **使用场景** | Lambda + API Gateway + DynamoDB | 复杂、动态的基础设施 | 任意 AWS 基础设施 |

### 如何选择（When to Choose） `#exam-tip`

- **SAM** → Serverless 应用（Lambda、API Gateway、DynamoDB）；需要本地测试
- **CDK** → 需要编程逻辑（循环、条件）的复杂基础设施
- **CloudFormation** → 完全控制、已有模板、非 Serverless 负载

## 支持的服务（Supported Services）

Lambda、API Gateway、DynamoDB、Step Functions、S3、SNS、SQS、EventBridge、Kinesis、CloudFormation、CodeDeploy、IAM

## 考试要点（Exam Tips） `#exam-tip`

- **SAM = Serverless 的 IaC**，使用简化的 YAML 语法
- **`sam local invoke`** = 在本地 Docker 中测试 Lambda
- **`sam sync`** = 迭代最快（仅代码变更时绕过 CloudFormation）
- SAM 模板会 **转换为 CloudFormation** —— 完全兼容
- **CodeDeploy 集成** 支持 Lambda 蓝绿部署
- **SAM vs CDK：** SAM = 面向 Serverless 的 YAML；CDK = 用编程语言定义所有基础设施
- 记住 **命令顺序：** `sam init` → `sam build` → `sam deploy`

## 易错点（Gotchas） `#gotcha`

- **主要面向 Serverless** —— 简写语法不覆盖 EC2、ECS 等非 Serverless 资源
  > 注：SAM 模板本质上是 CloudFormation，非 Serverless 资源也可以用标准 CloudFormation 语法写在同一模板里，只是没有简写。
- **YAML 语法** —— 没有编程逻辑（循环/条件），需要时用 CDK
- `sam local invoke` **需要 Docker** —— 本地必须安装 Docker
- **`sam sync` 绕过 CloudFormation** —— 堆栈可能与实际状态出现漂移（drift）
- SAM 模板底层 **仍是 CloudFormation** —— CloudFormation 的限制同样适用
- **简化能力仅限 Serverless 资源** —— 复杂基础设施还是用 CloudFormation/CDK

## 相关主题（Related Topics）

- [AWS Lambda](./aws-lambda.md) — Serverless 计算
- [AWS CloudFormation](../management/aws-cloudformation.md) — 基础设施即代码
- [AWS CDK](../developer-tools/aws-developer-tools.md) — 用编程语言写 IaC
