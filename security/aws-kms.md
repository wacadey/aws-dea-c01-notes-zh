# AWS KMS

**Tags:** `#core` `#exam-tip`

**AWS Key Management Service（KMS）** 是全托管服务，用于创建、管理和控制数据加密用的 **加密密钥（cryptographic keys）**。与大多数 AWS 服务集成，并可通过 **CloudTrail** 审计。

## 核心概念（Key Concepts）

- **信封加密（Envelope Encryption）**：KMS 加密 **数据密钥（data key）**，再由数据密钥加密你的数据（KMS 从不暴露明文主密钥）
- **明文密钥从不离开 KMS**：所有加解密操作都在服务内部完成
- 通过 API 支持 **加密、解密、重新加密、生成数据密钥**
- **区域级服务（Regional service）**：密钥属于特定区域 `#gotcha`

## KMS 密钥类型（KMS Key Types） `#exam-tip`

### 对称与非对称（Symmetric vs Asymmetric）

| 特性 | **对称（AES-256）** | **非对称（RSA/ECC）** |
|---------|------------------------|------------------------|
| **密钥** | 同一个密钥加密和解密 | 公钥 + 私钥对 |
| **访问** | 密钥不离开 KMS | 公钥可以下载 |
| **AWS 集成** | **所有** AWS 服务加密都用它 | 服务集成有限 |
| **使用场景** | 大多数加密的默认选择 | 跨平台、数字签名 |

### 密钥归属类型（Key Ownership Types）

| 密钥类型 | 管理方 | 费用 | 轮换 | 跨账户 |
|----------|-----------|------|----------|--------------|
| **AWS 拥有（AWS-Owned）** | AWS（如 SSE-S3） | **免费** | AWS 管理 | 不支持 |
| **AWS 托管（AWS-Managed）** | AWS（如 `aws/rds`） | **免费** | 每年自动轮换 | 不支持 |
| **客户托管（Customer-Managed, CMK）** | 你自己 | 每月 $1 + API 调用费 | 可配置（自动或按需） | **支持** |
| **导入的密钥（Imported Keys）** | 你自己（自带密钥） | 每月 $1 + API 调用费 | **只能手动**（通过别名） | 支持 |

> **考试套路**：题目说"由客户控制密钥轮换"或"跨账户加密" → **客户托管密钥（CMK）**。

## KMS 密钥策略（KMS Key Policies）

- 所有 KMS 密钥都 **必须** 有密钥策略（IAM 策略则是可选的）
- 作用类似 S3 存储桶策略，只是对象是密钥

| 策略类型 | 使用场景 |
|-------------|----------|
| **默认密钥策略（Default Key Policy）** | 授予账户 root 用户完全访问权限 |
| **自定义密钥策略（Custom Key Policy）** | 细粒度控制、跨账户访问、管理员与使用者分离 |

> 没有密钥策略时，**任何人** 都无法访问该密钥，IAM 策略也无法授予访问权限。

## 跨账户加密流程（Cross-Account Encryption Workflow） `#exam-tip`

1. 用 **客户托管密钥（CMK）** 创建加密快照
2. 在 **密钥策略** 中允许目标账户
3. 把快照共享给目标账户
4. 目标账户 **复制** 快照，并用自己的 CMK 重新加密
5. 用复制后的快照创建资源

## AWS 服务中的加密方式（Encryption Patterns in AWS Services）

| 服务 | 默认加密 | KMS 支持 |
|---------|-------------------|-------------|
| **S3** | SSE-S3（AWS 拥有的密钥） | SSE-KMS（AWS 托管密钥或 CMK） |
| **EBS** | 无（需手动开启） | KMS 静态加密 |
| **RDS** | 无（需手动开启） | KMS 加密存储 + 快照 |
| **Redshift** | 新建集群默认加密 | KMS 或 CloudHSM |
| **DynamoDB** | AWS 拥有的密钥 | 可用 KMS CMK |
| **CloudWatch Logs** | 默认服务端加密 | 支持 KMS 加密 |

> 注：旧资料写 Redshift 和 CloudWatch Logs 默认不加密，已过时。CloudWatch Logs 始终对静态日志数据做服务端加密，KMS 是可选的增强；Redshift 自 2025 年起新建的预置集群默认加密，Redshift Serverless 始终加密。

## 考试要点（Exam Tips） `#exam-tip`

- **对称密钥** 用于所有 AWS 服务集成，非对称密钥用于外部场景
- 需要以下任一项时用 **客户托管密钥**：控制轮换、跨账户、自定义策略或审计
- **密钥策略必不可少**：没有密钥策略，单靠 IAM 无法授予 KMS 访问权限
- **跨账户共享快照** 需要 CMK + 允许目标账户的密钥策略
- **CloudTrail** 记录每一次 KMS API 调用，用于审计密钥使用
- S3 使用 **SSE-KMS** 会受到 API 调用速率限制（每区域每秒 5,500–30,000 次请求）
- **自动轮换** = 每年生成新的密钥材料，旧材料保留用于解密
- **重新加密**（`ReEncrypt` API）可更换加密密钥而不暴露明文

## 易错点（Gotchas） `#gotcha`

- KMS 密钥是 **区域级** 的，不能把一个区域的密钥直接用在另一个区域
- **AWS 托管密钥** 不能用于跨账户访问，需要 CMK
- 删除 KMS 密钥有 **7–30 天的等待期**（默认 30 天，最少 7 天）
- 高吞吐负载下 **S3 SSE-KMS** 可能触发 API 速率限制，可考虑 S3 Bucket Keys
- **导入的密钥** 不支持自动轮换
- KMS 密钥 **永远无法导出**

> 注：如需跨区域使用同一密钥，可创建 **多区域密钥（multi-Region keys）**：各区域的副本共享相同的密钥材料和密钥 ID，但每个副本仍是独立的区域级资源。

## 相关主题（Related Topics）

- [AWS IAM](./aws-iam.md)：KMS 密钥的访问控制
- [Amazon S3](../storage/amazon-s3.md)：使用 KMS 的服务端加密
- [AWS Secrets Manager](./aws-secrets-manager.md)：用 KMS 加密密钥（secrets）
