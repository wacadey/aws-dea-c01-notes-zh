# AWS Developer Tools

**Tags:** `#core` `#exam-tip`

**AWS CLI**、**AWS Cloud9** 和 **AWS CDK** 是以编程方式操作 AWS、在 AWS 上开发以及创建基础设施的基础开发工具。

---

## AWS CLI `#core`

**AWS 命令行界面（CLI, Command Line Interface）** 可以直接在命令行 shell 中调用 AWS 服务的 API。

### 核心功能（Key Features）
- **直接调用 API**：覆盖所有 AWS 公开服务 API
- **开源** 工具（[GitHub](https://github.com/aws/aws-cli)）
- **脚本与自动化**：自动化重复任务（启动 EC2、管理 S3、配置 IAM）
- **SSH 访问**：可直接从终端连接 EC2 实例
- **替代控制台**：适合自动化、CI/CD 和无图形界面（headless）的环境

### 常用 CLI 写法 `#exam-tip`

```bash
# Configure credentials
aws configure

# S3 operations
aws s3 cp localfile.txt s3://bucket-name/
aws s3 sync ./local-dir s3://bucket-name/prefix/

# Lambda invocation
aws lambda invoke --function-name my-func output.json

# Glue job management
aws glue start-job-run --job-name my-etl-job

# IAM role assumption (cross-account)
aws sts assume-role --role-arn arn:aws:iam::123456789012:role/RoleName
```

### CLI 凭证解析顺序（Credential Resolution Order） `#exam-tip`
1. **命令行选项**（`--region`、`--profile`）
2. **环境变量**（`AWS_ACCESS_KEY_ID`、`AWS_SECRET_ACCESS_KEY`）
3. **CLI 凭证文件**（`~/.aws/credentials`）
4. **CLI 配置文件**（`~/.aws/config`）
5. **容器凭证**（ECS 任务角色）
6. **实例配置文件（Instance profile）**（EC2 实例角色）

---

## AWS Cloud9 `#core`

**AWS Cloud9** 是基于云的 IDE，任何浏览器都能访问，内置 AWS 工具。

> 注：AWS Cloud9 自 2024 年 7 月起不再对新客户开放，现有客户可继续使用。

### 核心功能（Key Features）
- **浏览器 IDE**：代码编辑器、终端、调试器（断点、调用栈、变量查看）集于一体
- **预装** AWS SDK、CLI 和 SAM CLI
- **实时协作**：可与团队成员结对编程
- **多语言支持**：Python、JavaScript、PHP、Ruby、Go 等
- **内置终端**：直接运行 AWS CLI 命令
- **运行在 EC2 上**：使用托管实例或连接已有实例

### 使用场景（Use Cases） `#exam-tip`
- **Serverless 开发**：与 Lambda 和 SAM 紧密集成
- **远程开发**：无需本地环境配置
- **团队协作**：共享环境实时写代码
- **快速原型**：预装工具，开发上手快

> **注意：** Cloud9 环境运行在 EC2 实例上，费用包含 EC2 实例费用。

---

## AWS CDK `#core`

**AWS 云开发工具包（CDK, Cloud Development Kit）** 用熟悉的编程语言定义云基础设施，最终编译成 **CloudFormation** 模板。

### 核心功能（Key Features）
- **支持语言：** TypeScript、JavaScript、Python、Java、C#/.NET、Go
- **Constructs**：可复用的高层组件，代表 AWS 资源
- **编译为 CloudFormation**：底层生成 JSON/YAML 模板
- **基础设施 + 应用代码一起部署**：适合 Lambda 函数、ECS/EKS 容器
- **支持所有 AWS 服务**：对基础设施有完全的灵活性

### Construct 层级 `#exam-tip`
| 层级 | 名称 | 说明 |
|-------|------|-------------|
| **L1** | CFN Resources | 与 CloudFormation 资源 1:1 对应（底层） |
| **L2** | Curated | 更高层，带合理默认值和辅助方法 |
| **L3** | Patterns | 多资源组合的架构（如 LambdaRestApi） |

### CDK 工作流

```bash
# Initialize a CDK project
cdk init app --language typescript

# Synthesize CloudFormation template
cdk synth

# Deploy stack
cdk deploy

# Compare deployed vs local
cdk diff

# Destroy stack
cdk destroy
```

---

## CDK、SAM 与 CloudFormation 对比 `#exam-tip`

| 特性 | **AWS CDK** | **AWS SAM** | **AWS CloudFormation** |
|---------|-------------|-------------|------------------------|
| **类型** | 命令式（代码） | 声明式（YAML/JSON） | 声明式（YAML/JSON） |
| **语言** | TypeScript、Python、Java、C#、Go | 仅 YAML/JSON | 仅 YAML/JSON |
| **范围** | 所有 AWS 服务 | 专注 Serverless（Lambda、API GW、DynamoDB） | 所有 AWS 服务 |
| **抽象层次** | 高层 Construct | 简化的 Serverless 语法 | 底层资源定义 |
| **本地测试** | 有限 | `sam local invoke`、`sam local start-api` | 无 |
| **学习曲线** | 需要编程能力 | Serverless 场景更容易 | 最陡，模板冗长 |
| **最适合** | 复杂的多服务基础设施 | 快速搭建 Lambda/API Gateway | 细粒度控制资源 |
| **底层引擎** | 生成 CloudFormation | 扩展 CloudFormation | 原生引擎 |

### 何时使用（When to Use What） `#exam-tip`
- **CloudFormation**：需要完全控制、合规模板，团队已熟悉 YAML/JSON
- **SAM**：纯 Serverless 应用，需要本地测试 Lambda
- **CDK**：基础设施复杂，想用编程语言，需要循环/条件逻辑

---

## 考试要点（Exam Tips） `#exam-tip`

- **CLI 凭证链**：掌握解析顺序（命令行 > 环境变量 > 凭证文件 > 配置文件 > 容器 > 实例配置文件）
- **CDK synth** 生成 CloudFormation 模板：CDK 不是 CloudFormation 的替代品，而是生成它
- **SAM 是 CloudFormation 的扩展**：SAM 模板就是带额外 Transform 的合法 CloudFormation 模板
- **Cloud9 运行在 EC2 上**：不免费，要为底层实例付费
- **CLI `--dry-run`**：检查是否有权限而不真正执行操作（仅部分命令支持，主要是 EC2）
- **CLI `--query`**：用 JMESPath 过滤 JSON 输出（写脚本很有用）
- **CDK 引导（Bootstrapping）**：首次部署前，每个账户/区域需执行一次 `cdk bootstrap`

## 易错点（Gotchas） `#gotcha`

- **CLI 分页**：部分命令结果分页返回；大数据集用 `--no-paginate` 或 `--page-size`
- **CDK context 值**：缓存在 `cdk.context.json` 中，过期的值可能导致偏差（drift）
- **Cloud9 超时**：闲置后环境自动休眠，省钱但可能中断运行中的进程
- **SAM local ≠ 生产环境**：本地测试无法复现 IAM 权限或 VPC 配置
- **CDK 版本不一致**：所有 CDK construct 库必须使用相同版本

## 相关主题（Related Topics）
- [AWS CloudFormation](../management/aws-cloudformation.md)
- [AWS SAM](../compute/aws-sam.md)
- [AWS Code Services](./aws-code-services.md)
- [AWS IAM](../security/aws-iam.md)
- [AWS Lambda](../compute/aws-lambda.md)
