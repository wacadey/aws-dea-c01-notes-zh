# AWS Secrets Manager

**Tags:** `#core` `#exam-tip`

**AWS Secrets Manager** 用于安全地存储、管理和 **自动轮换** 数据库凭证、API 密钥、令牌等机密信息（secrets）。机密由 **AWS KMS** 加密，通过 API/SDK 访问。

## 核心功能（Key Features）

- 通过 **AWS Lambda** 按可配置的周期 **自动轮换（automatic rotation）**
- **原生集成 RDS**：管理 MySQL、PostgreSQL、Aurora 的凭证
- **KMS 加密**：所有机密默认静态加密
- **多区域复制（Multi-Region replication）**：副本跨区域同步
- **版本控制（Versioning）**：跟踪机密的版本（AWSCURRENT、AWSPREVIOUS）
- **细粒度 IAM** 访问控制 + **CloudTrail** 审计

## 自动轮换（Automatic Rotation） `#exam-tip`

```mermaid
graph LR
    SM["Secrets Manager"] -->|Triggers| Lambda["Lambda Function"]
    Lambda -->|Updates| RDS["RDS Database"]
    Lambda -->|Stores new secret| SM
    App["Application"] -->|GetSecretValue| SM
```

- Lambda 函数依次执行 **create → set → test → finish** 四个轮换步骤
- 轮换周期：每 N 天一次（如每 30 天）
- **应用无需停机**：轮换过程中靠版本控制切换

## 多区域支持（Multi-Region Support）

- **副本（replica）** 与主机密保持同步
- 故障时：把副本提升为 **独立机密（standalone secret）**
- 使用场景：多区域应用、灾难恢复

## Secrets Manager 与 Parameter Store 对比 `#exam-tip`

| 特性 | **Secrets Manager** | **Systems Manager Parameter Store** |
|---------|-------------------|-----------------------------------|
| **主要用途** | 机密（密码、API 密钥、凭证） | 配置数据 + 部分机密 |
| **自动轮换** | **支持**（基于 Lambda） | **不支持**（只能手动） |
| **加密** | **始终** 加密（KMS） | 可选（明文或 KMS） |
| **RDS 集成** | **原生** | 无 |
| **多区域** | **支持**（副本） | **不支持**（仅区域级） |
| **费用** | 每个机密每月 $0.40 + API 调用费 | 标准参数 **免费**；高级参数 $0.05 |
| **最大大小** | 64 KB | 4 KB（标准）/ 8 KB（高级） |
| **版本控制** | 内置 | 内置（标签） |
| **何时使用** | 需要轮换、RDS 凭证、跨区域 | 配置数据、非敏感值、对成本敏感 |

> **考试套路**："数据库凭证自动轮换" → **Secrets Manager**。"存储应用配置值" → **Parameter Store**。

## 常见访问方式（Common Access Pattern）

```python
import boto3

client = boto3.client('secretsmanager')
response = client.get_secret_value(SecretId='prod/database/credentials')
secret = json.loads(response['SecretString'])
# Use secret['username'], secret['password']
```

## 考试要点（Exam Tips） `#exam-tip`

- 任何机密需要 **"自动轮换"** → Secrets Manager（不是 Parameter Store）
- **"RDS 凭证管理"** → Secrets Manager 有原生集成
- **Secrets Manager + Lambda** = 自动轮换的标准模式
- **多区域机密** 用于灾难恢复和全球化应用
- **费用**：每个机密每月 $0.40；非敏感配置用 Parameter Store 免费层更便宜
- 通过基于资源的策略实现 **跨账户访问**
- **CloudFormation 动态引用（dynamic references）** 可在部署时获取机密

## 易错点（Gotchas） `#gotcha`

- **费用会累积**：每个机密每月 $0.40，而 Parameter Store 有免费层
- 轮换用的 Lambda 需要能 **通过网络访问** 数据库（VPC 配置）
- 没有现成 Lambda 集成的服务，**无法开箱即用地轮换**
- 删除机密有 **7–30 天的恢复窗口**（默认 30 天）
- **Parameter Store** 也能用 KMS 加密，但 **不支持** 自动轮换
- 多区域复制是 **最终一致（eventually consistent）** 的

## 相关主题（Related Topics）

- [AWS KMS](./aws-kms.md)：机密的加密
- [AWS IAM](./aws-iam.md)：机密的访问控制
- [AWS Systems Manager](../management/aws-systems-manager.md)：替代方案 Parameter Store
