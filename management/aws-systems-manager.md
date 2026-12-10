# AWS Systems Manager

**Tags:** `#core` `#exam-tip`

**AWS Systems Manager（SSM）** 是一组用于管理 AWS 资源和应用的工具。考试重点：用于安全存储配置/密钥的 **Parameter Store**，以及用于自动打补丁的 **Patch Manager**。

## Parameter Store `#exam-tip`

安全的分层（hierarchical）存储，用于保存配置数据和密钥（secrets）。

### 核心功能（Key Features）

| 功能 | 说明 |
|---------|---------|
| **存储内容** | String、StringList、SecureString |
| **加密** | **SecureString** 类型可选 KMS 加密（AWS 托管密钥或自管 KMS 密钥） |
| **版本管理** | 跟踪参数变更，可取回旧版本 |
| **层级结构** | 用路径组织：`/app/prod/db-password` |
| **IAM 访问控制** | 按参数细粒度授权 |
| **EventBridge** | 参数变更时发送通知，可触发 Lambda 等 |
| **CloudFormation** | 参数可作为堆栈输入 |
| **免费额度** | Standard 参数免费；Advanced 参数 $0.05/个/月 |

### 参数类型（Parameter Types）
| 类型 | 说明 | 是否加密 |
|------|-------------|-----------|
| **String** | 纯文本值 | 否 |
| **StringList** | 逗号分隔的值 | 否 |
| **SecureString** | 用 KMS 加密 | **是** |

### 参数策略（Parameter Policies，Advanced） `#exam-tip`
- **TTL（Expiration）**：参数到期自动删除（强制轮换）
- **Notification**：通过 EventBridge 在到期前提醒
- 一个参数可设置 **多个策略**
- **仅 Advanced 层级支持**，Standard 层级不支持策略

### Parameter Store 与 Secrets Manager 对比 `#exam-tip`

| 特性 | **Parameter Store** | **Secrets Manager** |
|---------|-------------------|-------------------|
| **成本** | 免费（Standard）/ $0.05（Advanced） | **$0.40/个密钥/月** |
| **自动轮换** | 无内置轮换 | **有**（基于 Lambda） |
| **跨账户** | 仅 Advanced 参数可通过 AWS RAM 共享 | 支持（资源策略） |
| **KMS 加密** | 可选（SecureString） | 始终加密 |
| **最大大小** | 4KB（Std）/ 8KB（Adv） | 64KB |
| **CloudFormation** | 支持 | 支持 |
| **最适合** | 配置数据 + 基础密钥 | 需要轮换的数据库凭证 |

> 注：旧资料写 Parameter Store "不支持跨账户共享"已过时，自 2024 年起 Advanced 层级参数可通过 AWS RAM 跨账户共享。

> **考试经验法则**：需要 **自动轮换**？→ Secrets Manager；否则 → Parameter Store（免费） `#exam-tip`

### 常见使用场景
- 存储数据库密码、API Key 等敏感信息
- 管理按环境区分（dev/staging/prod）的配置
- 为 Lambda、CodePipeline、CloudFormation 等自动化流程提供输入参数

## Patch Manager

- 为 EC2 实例自动化操作系统和应用补丁
- 定义 **补丁基线（patch baselines）**：批准/拒绝哪些补丁
- 通过 **维护窗口（maintenance windows）** 按计划执行，也可按需执行
- 提供合规报告用于审计

## 其他 SSM 功能

| 工具 | 用途 |
|------|---------|
| **Session Manager** | 无需 SSH 密钥或堡垒机（bastion host）即可安全登录 EC2 |
| **Run Command** | 在一批实例上批量执行脚本/命令 |
| **State Manager** | 定义并维持期望的配置状态 |
| **Automation** | 常见运维任务的 Runbook |
| **Inventory** | 收集实例及已安装软件的元数据 |
| **OpsCenter** | 集中跟踪运维问题 |

## 考试要点（Exam Tips） `#exam-tip`

- **Parameter Store** = 免费的安全配置存储（考试常客）
- 需要 **自动轮换** → **Secrets Manager**；需要 **免费** → **Parameter Store**
- **SecureString** 使用 KMS 加密，需要相应的 KMS 权限
- **层级路径** 便于有组织地授权访问：`/prod/db/password`
- 所有 SSM 功能都要求 EC2 上安装 **SSM Agent**
- **Session Manager** = 不需要 SSH/堡垒机（更安全）
- **Patch Manager + Maintenance Windows** 实现自动化合规

## 易错点（Gotchas） `#gotcha`

- Parameter Store **不会自动轮换** 密钥，需手动或自定义 Lambda
- EC2 实例必须装 **SSM Agent**，并非所有 AMI 都默认预装
- Standard 层级最大 4KB；更大需要 Advanced 层级
- Advanced 参数要收费（$0.05/个/月）
- 参数策略（TTL）只在 **Advanced 层级** 可用

## 相关主题（Related Topics）
- [AWS Secrets Manager](../security/aws-secrets-manager.md) - 自动轮换密钥
- [Amazon CloudWatch](./amazon-cloudwatch.md) - 监控 SSM 操作
- [AWS CloudFormation](./aws-cloudformation.md) - 用 Parameter Store 作为堆栈输入
