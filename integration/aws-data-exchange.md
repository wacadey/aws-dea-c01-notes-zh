# AWS Data Exchange

**Tags:** `#core` `#exam-tip`

用于 **查找、订阅和使用第三方数据** 的托管数据市场。简化外部数据集的获取，用于分析、机器学习和商业智能。

## 核心概念（Key Concepts） `#core`

- **数据产品（Data Products）**：由第三方 **提供方（providers）** 发布的数据集
- **订阅方（Subscribers）**：订阅数据产品的 AWS 客户
- **提供方（Providers）**：发布数据集的组织
- **修订版（Revisions）**：数据集的更新版本
- **资产（Assets）**：数据产品中的单个文件或 API 终端节点

## 工作原理（How It Works）

```mermaid
graph LR
    Provider[Data Provider] -->|Publishes| Exchange[AWS Data Exchange]
    Exchange -->|Subscribe| Subscriber[Your AWS Account]
    Subscriber --> S3[Amazon S3]
    Subscriber --> Redshift[Amazon Redshift]
    Subscriber --> SageMaker[Amazon SageMaker]
```

1. 在 **AWS Data Exchange 目录** 中浏览并订阅数据集
2. 数据通过 **S3**、**API** 或 **Amazon Redshift** 查询交付
3. 接入分析和机器学习工作流

## 数据交付方式（Data Delivery Methods） `#exam-tip`

| 方式 | 说明 |
|---|---|
| **S3 Data Access** | 文件交付到你的 S3 存储桶 |
| **API** | 通过 REST API 查询数据 |
| **Amazon Redshift** | 在 Redshift 中直接查询共享数据 |
| **AWS Lake Formation** | 通过 Lake Formation 共享带标签的数据 |

## 核心功能（Key Features）

- **自动更新**：自动获取新的数据修订版
- **订阅管理**：通过控制台或 API 订阅/取消订阅
- **访问控制**：基于 IAM 的细粒度权限
- **计费**：通过 AWS Marketplace 向数据提供方付费
- **数据类别**：金融、医疗、气象、地理空间、零售等

## 面向数据提供方（For Data Providers）
- 无需管理数据分发的基础设施
- AWS 负责交付、授权（entitlement）和计费
- 可触达 AWS 客户群

## 考试要点（Exam Tips） `#exam-tip`

- **"第三方数据"** 或 **"外部数据集"** → **AWS Data Exchange**
- **"订阅数据"** → Data Exchange
- 可与 S3、Redshift、Lake Formation、SageMaker 集成
- **不是用来在服务之间传输自己的数据**（那用 DataSync、DMS 等）
- 可以把它理解为 **专门卖数据的 AWS Marketplace**

## 易错点（Gotchas） `#gotcha`

- **不是数据传输服务**，而是数据市场
- 不用于数据库迁移（用 DMS）
- 不用于 SaaS 到 AWS 的集成（用 AppFlow）
- 费用包括付给数据提供方的 **订阅费**

## 相关主题（Related Topics）
- [Amazon S3](../storage/amazon-s3.md) - 数据交付目标
- [Amazon Redshift](../databases/amazon-redshift.md) - 查询共享数据
