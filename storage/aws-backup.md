# AWS Backup

**Tags:** `#core` `#exam-tip`

全托管的 **集中式备份服务**，用于在多个 AWS 服务和账户之间自动化、统一管理备份。支持跨区域、跨账户备份，满足灾难恢复（DR）和合规需求。

## 支持的服务（Supported Services） `#exam-tip`

| 类别 | 服务 |
|---|---|
| **计算** | EC2、EBS |
| **存储** | S3、EFS、Storage Gateway（Volume Gateway） |
| **数据库** | RDS（所有引擎）、Aurora、DynamoDB、DocumentDB、Neptune |
| **文件系统** | FSx（Lustre 和 Windows File Server） |

## 核心功能（Key Features）

- **集中管理（Centralized management）**：在一个地方管理所有服务/账户的备份策略，无需自写脚本
- **跨区域备份（Cross-Region backup）**：把备份复制到另一个区域，用于 DR
- **跨账户备份（Cross-Account backup）**：备份到另一个 AWS 账户，实现隔离
- **基于标签的策略（Tag-based policies）**：按资源标签自动备份
- **PITR**（Point-In-Time Recovery，时间点恢复）：恢复到指定时间点（限支持的服务）
- **按需 + 定时备份**：触发方式灵活

## 备份计划组成（Backup Plan Components）

| 组成部分 | 选项 |
|---|---|
| **频率（Frequency）** | 每小时、每 12 小时、每天、每周、每月、cron 表达式 |
| **备份窗口（Backup Window）** | 指定备份运行的时间窗口 |
| **转入冷存储（Cold Storage Transition）** | 自动把较旧的备份转入冷存储（按天/周/月/年） |
| **保留期（Retention Period）** | 几天到几年，或"永久（always）" |

> 注：旧资料写最高频率为每 12 小时，现在 AWS Backup 已支持按小时备份。

## 备份库与 Vault Lock（Backup Vaults & Vault Lock） `#exam-tip`

- **备份库（Backup Vaults）**：存放备份的安全容器，支持细粒度访问控制和标签
- **Vault Lock**：强制执行 **WORM**（一次写入、多次读取）策略
  - **连 root 用户也无法删除** 被锁定的备份
  - 禁止修改保留期设置
  - 防止误删或恶意删除
  - 对 **合规**（金融、医疗、监管）场景至关重要

> 注：Vault Lock 分 **Governance** 和 **Compliance** 两种模式。Governance 模式下有相应 IAM 权限的用户仍可移除锁；"root 也无法删除、不可撤销"指的是 Compliance 模式（冷却期结束后生效）。

## 合规与灾难恢复（Compliance & Disaster Recovery）

- **数据驻留（Data residency）**：指定备份存放的区域，满足法规要求
- **多账户管理**：通过 AWS Organizations 集中控制
- **DR 策略**：跨区域 + 跨账户备份，确保区域故障时备份仍可用

## 考试要点（Exam Tips） `#exam-tip`

- **AWS Backup = 集中式备份管理**：一个服务满足所有备份需求
- **Vault Lock = WORM**：root 也无法删除；合规类题目的关键
- **跨区域 + 跨账户** = 灾难恢复最佳实践
- **基于标签的策略** = 按资源标签自动备份
- RDS、DynamoDB 等支持的服务可用 **PITR**
- 要熟悉 **支持的服务列表**，常考

## 易错点（Gotchas） `#gotcha`

- Compliance 模式的 **Vault Lock 不可撤销**，一旦生效无法移除
- 并非所有服务都支持 **PITR**，需按服务确认
- **转入冷存储** 按时间触发，不是按访问情况
- 跨账户备份需要 **AWS Organizations**
- 备份计划按 **标签** 选择资源时，没打标签的资源可能漏备
- Vault Lock 之后 **保留期** 被强制执行，不能缩短

## 相关主题（Related Topics）

- [Amazon S3](./amazon-s3.md)：对象存储
- [Amazon RDS](../databases/amazon-rds.md)：关系型数据库
- [Amazon DynamoDB](../databases/amazon-dynamodb.md)：NoSQL 数据库
- [Amazon EBS](./amazon-ebs.md)：块存储
- [Amazon EFS](./amazon-efs.md)：文件存储
