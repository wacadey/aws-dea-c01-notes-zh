# AWS Config

**Tags:** `#core` `#exam-tip`

**AWS Config** 持续记录并评估 AWS 资源的配置。回答两个问题：*"我的资源在时间点 X 是什么样？"* 和 *"我的资源是否符合策略 Y？"*

## 核心概念（Core Concepts）

- **Configuration Recorder**：采集资源配置及其变更
- **Configuration Items（配置项）**：某个资源在某一时刻的配置快照
- **Configuration History**：某个资源的配置项时间线
- **区域级服务**：每个区域都要单独开启；支持 **跨区域/跨账户汇聚（aggregation）** `#exam-tip`

## 核心功能（Key Features）

| 功能 | 说明 |
|---------|-------------|
| **资源历史** | 跟踪资源配置及资源间关系随时间的变化 |
| **合规评估** | 按规则评估资源 |
| **Managed Rules** | 数百条 AWS 预置规则（如 ACM 证书即将过期、安全组允许不受限的 SSH） |
| **Custom Rules** | 基于 Lambda 的自定义逻辑规则 |
| **变更通知** | 配置变更时发送 SNS 通知 |
| **数据存储** | Config 数据 → S3；用 **Athena** 查询 |
| **汇聚（Aggregation）** | 跨区域、跨账户集中管理 |

> 注：旧资料写"75+ 条 Managed Rules"已过时，目前 AWS Config 提供数百条托管规则。

## Config Rules `#exam-tip`

### 评估触发方式
- **配置变更触发**：资源发生变更时评估
- **周期触发（Periodic）**：按计划评估（每天、每小时等）

### 规则类型
| 类型 | 说明 | 示例 |
|------|-------------|---------|
| **AWS Managed** | AWS 预置 | `s3-bucket-versioning-enabled` |
| **Custom (Lambda)** | 在 Lambda 中实现自定义逻辑 | 检查 EC2 实例类型是否为 `t2.micro`、EBS 卷类型是否为 `gp2` |

### 修复（Remediations） `#exam-tip`
- 通过 **SSM Automation Documents** 或 **Lambda** 自动修复
- 首次修复失败可设置 **修复重试（remediation retries）**
- **Config 不会阻止操作**，只在事后评估合规性 `#gotcha`

## CloudWatch、CloudTrail 与 Config 对比 `#exam-tip`

| 维度 | **CloudWatch** | **CloudTrail** | **Config** |
|--------|---------------|----------------|------------|
| **回答的问题** | "运行状况如何？" | "谁做了什么？" | "改了什么？" |
| **关注点** | 指标、日志、告警 | API 调用记录 | 资源配置 |
| **默认** | 始终开启 | 始终开启 | 需手动开启 |
| **保留期** | 可配置（1 天–10 年） | Event history 90 天 / Trail 投递到 S3 可自行设定 / Lake 最长约 10 年 | 最长 7 年 |
| **存储** | CloudWatch / S3 | S3 / CloudWatch Logs | S3（用 Athena 查询） |
| **规则** | 告警、Metric Filters | 无规则（仅记录） | Managed + Custom 规则 |
| **修复** | Lambda、Auto Scaling | EventBridge 触发 | SSM Automation、Lambda |
| **使用场景** | 性能监控 | 安全审计 | 合规跟踪 |

### 场景示例 `#exam-tip`
> **"我的 EC2 安全组是否允许 22 端口的 SSH？"**
> - **CloudWatch**：监控实例的性能
> - **CloudTrail**：记录是谁修改了安全组规则
> - **Config**：评估该安全组规则是否合规 + 跟踪配置历史

## 计费（Pricing）

- 每个区域每记录一个配置项 **$0.003**
- 每个区域每次规则评估 **$0.001**
- **没有免费套餐（free tier）** `#gotcha`

## 考试要点（Exam Tips） `#exam-tip`

- Config = **"改了什么、是否合规？"**
- Config **不会阻止** 不合规的变更，只做评估 `#gotcha`
- 自动修复用 **Config + SSM Automation**
- 多账户、多区域可视化用 **Config Aggregator**
- Config 数据存到 S3 → 用 **Athena** 做历史分析
- 熟记 **CloudWatch vs CloudTrail vs Config** 对比表

## 易错点（Gotchas） `#gotcha`

- Config **不会拦截** 不合规操作（属于检测型，不是预防型）
- 必须显式开启（不像 CloudWatch/CloudTrail 默认开启）
- 没有免费套餐，资源和规则多时成本会累积
- 区域级：需要在 **每个** 要监控的区域开启
- Config 只管资源配置历史与合规，**不提供** 架构最佳实践建议（那是 AWS Well-Architected Tool 的事）

## 相关主题（Related Topics）
- [Amazon CloudWatch](./amazon-cloudwatch.md) - 性能监控
- [AWS CloudTrail](./aws-cloudtrail.md) - API 调用审计
- [AWS Well-Architected Tool](./aws-well-architected.md) - 架构最佳实践评审
