# Amazon Macie

**Tags:** `#core` `#exam-tip`

**Amazon Macie** 是全托管的数据安全服务，使用 **机器学习** 和 **模式匹配（pattern matching）** 在 **Amazon S3** 中发现、分类和保护 **敏感数据**。

## 核心功能（Key Features）

- **自动检测 PII**：姓名、地址、信用卡号、SSN 等
- **持续监控 S3**：评估存储桶策略、加密和访问情况
- **自定义数据标识符（Custom data identifiers）**：用正则定义组织特有的数据类型
- **敏感数据发现作业（Data discovery jobs）**：针对指定 S3 存储桶的定向扫描
- **集成 AWS Security Hub**：集中管理发现结果（findings）
- **集成 EventBridge**：自动化修复流程

## 工作原理（How It Works）

```mermaid
graph LR
    S3["S3 Buckets"] --> Macie["Amazon Macie"]
    Macie -->|Findings| SH["Security Hub"]
    Macie -->|Events| EB["EventBridge"]
    EB --> Lambda["Lambda<br/>(auto-remediate)"]
    EB --> SNS["SNS<br/>(notifications)"]
```

1. Macie 对账户内所有 S3 存储桶建立 **清单（inventory）**
2. 评估 **安全状况**（加密、公开访问、共享情况）
3. 运行 **敏感数据发现作业**，扫描对象中的敏感数据
4. 生成按严重程度分级的 **发现结果（findings）**

## 可检测的敏感数据类型（Sensitive Data Types Detected）

| 类别 | 示例 |
|----------|---------|
| **PII** | 姓名、地址、电话号码、护照号码 |
| **金融** | 信用卡号、银行账号 |
| **凭证** | AWS 秘密访问密钥、私钥、令牌 |
| **健康** | 病历号（与 HIPAA 相关） |
| **自定义** | 通过正则定义的组织特有模式 |

## 发现结果类型（Finding Types）

| 发现结果 | 说明 |
|---------|------------|
| **策略发现结果（Policy findings）** | 存储桶级问题（公开访问、未加密、对外共享） |
| **敏感数据发现结果（Sensitive data findings）** | 在 S3 对象中发现的具体敏感数据类型 |

## 使用场景（Use Cases）

- **法规合规**：GDPR、HIPAA、PCI DSS 相关的数据发现
- **降低风险**：发现配置错误的 S3 存储桶（公开、未加密）
- **审计与报告**：为合规审计提供详细的发现结果
- **数据治理**：搞清楚数据湖中敏感数据存放在哪里
- **自动修复**：EventBridge → Lambda 自动处理问题

## 多账户支持（Multi-Account Support）

- 在 AWS Organizations 中设置 **委派管理员（delegated administrator）**
- 集中管理所有成员账户的 Macie
- 在单个账户中汇总发现结果

## 考试要点（Exam Tips） `#exam-tip`

- **"在 S3 中发现敏感数据"** 或 **"检测 PII"** → Amazon Macie
- **只支持 S3**：Macie 只能用于 Amazon S3
- **机器学习 + 模式匹配**：两种检测方式
- **集成 Security Hub**，集中管理发现结果
- 用 **EventBridge** 自动响应发现结果
- 组织特有的敏感数据用 **自定义数据标识符**
- 通过 AWS Organizations 委派管理员实现 **多账户** 管理
- Macie 属于 **Domain 4: Data Security and Governance**（占考试 18%）

## 易错点（Gotchas） `#gotcha`

- Macie **只支持 S3**，不能扫描 EBS、RDS、DynamoDB 等
- **费用取决于** 评估的 S3 存储桶数量 + 扫描的数据量
- **不是实时的**：发现作业按计划运行，不会在每次上传对象时触发
- 自定义数据标识符使用 **正则**，需要自己定义模式
- 必须 **按区域开启**，不会自动全局生效

> 注：除手动创建的发现作业外，Macie 还提供 **自动敏感数据发现（automated sensitive data discovery）**，每天对存储桶抽样评估；它仍然不是"上传即扫描"的实时检测。

## 相关主题（Related Topics）

- [Amazon S3](../storage/amazon-s3.md)：Macie 的主要数据源
- [AWS IAM](./aws-iam.md)：Macie 的访问控制
- [AWS Lake Formation](../analytics/aws-lake-formation.md)：数据湖治理
