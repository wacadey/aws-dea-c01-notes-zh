# AWS IAM

**Tags:** `#core` `#exam-tip`

**AWS Identity and Access Management（IAM）** 为 AWS 服务和资源提供细粒度的访问控制。它定义了谁（身份验证，authentication）可以对哪些资源做什么（授权，authorization）。

## IAM 身份（IAM Identities）

| 身份 | 说明 | 凭证 |
|----------|------------|-------------|
| **用户（Users）** | 单个人员或应用 | 长期凭证（密码、访问密钥） |
| **组（Groups）** | 共享策略的用户集合 | 无（权限来自所附策略） |
| **角色（Roles）** | 为服务/用户提供临时凭证 | 短期凭证（STS 令牌） |

### 角色的主要使用场景 `#exam-tip`

- **服务角色（Service Roles）**：Lambda 访问 S3、Glue 访问 Data Catalog
- **跨账户角色（Cross-Account Roles）**：AWS 账户之间的安全交互
- **实例配置文件（Instance Profiles）**：把角色附加到 EC2（每个实例配置文件只能有 1 个角色，此限制不可提高）

## IAM 策略结构（JSON） `#exam-tip`

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::example-bucket",
      "Condition": {
        "StringEquals": {
          "aws:RequestTag/Environment": "Production"
        }
      }
    }
  ]
}
```

| 字段 | 作用 | 示例 |
|-------|---------|---------|
| **Effect** | Allow 或 Deny | `"Allow"` |
| **Action** | API 操作 | `"s3:PutObject"`、`"*"` |
| **Resource** | 目标 ARN | `"arn:aws:s3:::bucket/*"` |
| **Condition** | 可选的限制条件 | IP 范围、标签、MFA、时间 |

### S3 存储桶访问：跨账户示例

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "AWS": "arn:aws:iam::123456789012:role/DataEngineer" },
      "Action": ["s3:GetObject", "s3:ListBucket"],
      "Resource": [
        "arn:aws:s3:::data-lake-bucket",
        "arn:aws:s3:::data-lake-bucket/*"
      ]
    }
  ]
}
```

## 策略类型（Policy Types） `#exam-tip`

| 策略类型 | 附加对象 | 关键特点 |
|-------------|------------|-------------|
| **基于身份（Identity-Based）** | 用户、组、角色 | 最常用；授予权限 |
| **基于资源（Resource-Based）** | 资源（S3、KMS、SQS） | 实现 **跨账户访问** |
| **权限边界（Permissions Boundary）** | 用户和角色（**不能**用于组） | 设定 **最大** 权限 |
| **SCP（Service Control Policy，服务控制策略）** | 组织 / OU | 连成员账户的 root 用户也受其 **约束** |
| **ACL** | S3、VPC | 网络层/资源层的权限 |
| **会话策略（Session Policy）** | STS 会话 | 临时缩小权限范围 |

> **权限评估顺序**：显式 **Deny** 永远优先 → 然后是 SCP → 然后是权限边界 → 最后是基于身份 + 基于资源的策略。

## IAM 数据库身份验证（IAM Database Authentication） `#exam-tip`

- 适用于 RDS 上的 **MySQL** 和 **PostgreSQL**
- 使用 **IAM 令牌**（有效期 15 分钟）代替密码
- 通过 **AWS Signature Version 4** 生成
- 数据库中不保存凭证，由外部统一管理
- 流量使用 **SSL** 加密

## IAM 工具（IAM Tools）

| 工具 | 用途 |
|------|---------|
| **Credential Report** | 账户级报告，列出所有用户及其凭证状态（密码、密钥、MFA） |
| **Access Analyzer** | 识别资源被意外的外部访问；扫描策略 |
| **Access Advisor** | 显示每个用户/角色各项服务权限的最近访问时间 |

## 只有 root 用户能做的操作（Root User-Only Tasks） `#gotcha`

- 修改账户名称、邮箱、root 密码
- 更改 AWS **支持计划（support plan）**
- 开启 S3 的 **MFA Delete**
- 创建 **CloudFront 密钥对（key pairs）**
- 注册 **AWS GovCloud**
- 关闭 AWS 账户

## 最佳实践（Best Practices）

- **最小权限（Least privilege）**：只授予必需的权限
- **开启 MFA**：尤其是 root 和高权限用户
- 定期 **轮换访问密钥**
- **用角色** 代替长期访问密钥
- **用 SCP** 设置组织级的防护栏（guardrails）
- 用 Credential Report + Access Analyzer 做 **审计**

## 考试要点（Exam Tips） `#exam-tip`

- **显式 Deny 永远优先**：即使其他策略允许也一样
- **SCP** 限制成员账户能做什么：对成员账户的 root 用户也生效，但不影响服务关联角色（service-linked roles）
- **权限边界** = 允许的最大权限（与身份策略取交集）
- **基于资源的策略** 无需切换角色即可实现跨账户访问
- **IAM DB Auth** 用于 RDS MySQL/PostgreSQL，令牌 15 分钟过期
- **实例配置文件** = 把角色附加到 EC2 的方式（每个配置文件 1 个角色）
- 跨账户访问和临时凭证用 **STS AssumeRole**
- 账户之间 **"不暴露到互联网"** 的数据访问 → 基于资源的策略或 PrivateLink

## 易错点（Gotchas） `#gotcha`

- **组不能嵌套**：一个组不能包含其他组
- **权限边界** 不能用于组，只能用于用户和角色
- **SCP 不授予权限**，只做限制；仍然需要身份策略
- 只有 **管理账户（management account）** 中的 root 用户不受 SCP 约束
- 实例配置文件 **只能有 1 个角色**，限制不可提高
- IAM 是 **全局服务**，不属于某个区域

## 相关主题（Related Topics）

- [AWS KMS](./aws-kms.md)：密钥管理与加密
- [AWS Secrets Manager](./aws-secrets-manager.md)：密钥存储与轮换
- [VPC](../networking/vpc.md)：用安全组做网络安全
- [Amazon S3](../storage/amazon-s3.md)：存储桶策略与访问控制
