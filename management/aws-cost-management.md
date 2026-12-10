# AWS Cost Management

**Tags:** `#core` `#exam-tip`

AWS 主要提供两个成本管理工具：**AWS Budgets** 用于设置支出阈值和告警，**AWS Cost Explorer** 用于分析和预测成本。两者配合，可全面掌握并控制 AWS 支出。

## AWS Budgets

### 概述（Overview）
设置自定义预算，**超过阈值时收到告警**。可跟踪用量、成本、预留实例（Reservations）和 Savings Plans。

### 预算类型（Budget Types） `#exam-tip`

| 预算类型 | 跟踪对象 | 示例 |
|------------|--------|---------|
| **Cost Budget** | 金额支出 | 每月达到 $1,000 时告警 |
| **Usage Budget** | 资源用量 | EC2 运行达到 1,000 小时时告警 |
| **Reservation Budget** | RI 利用率/覆盖率 | RI 利用率 < 80% 时告警 |
| **Savings Plans Budget** | Savings Plans 使用情况 | 跟踪承诺用量的覆盖率 |

- Reservation Budget 适用于 EC2、ElastiCache、RDS、Redshift 等可预留的服务

### 核心功能（Key Features）
- **过滤器（Filters）**：按服务、关联账户、标签、区域、实例类型、可用区、购买选项、API 操作等
- **通知**：每个预算最多 **5 个 SNS 主题** `#exam-tip`
- **Budget Actions**：自动响应（如附加 IAM 策略来限制启动资源）
- **预测告警（Forecasted alerts）**：可基于预测支出告警，而不只是实际支出

### 计费（Pricing）
- 每个账户 **2 个免费预算**
- 额外预算：每个 **$0.02/天**（约 $0.62/月）

## AWS Cost Explorer

### 概述（Overview）
通过自定义报表对 AWS 成本和用量进行可视化、分析和 **预测**。

### 核心功能（Key Features） `#exam-tip`

| 功能 | 说明 |
|---------|---------|
| **自定义报表** | 按服务、账户、区域、资源、标签过滤 |
| **粒度** | 按月、按天或按小时 |
| **预测（Forecasting）** | 预测未来最多 **12 个月** 的成本 |
| **资源级（Resource-Level）** | 下钻到单个资源的成本 |
| **Savings Plans 建议** | 找出最合适的承诺方案 |
| **RI 建议** | 合理选择预留实例 |
| **历史数据** | 默认可查看过去 **13 个月**（可开启多年数据，最长 38 个月） |

> 注：旧资料写"历史数据最多 12 个月"，实际 Cost Explorer 默认提供 13 个月历史数据，并支持开启更长的多年数据。

### 常见使用场景
- 发现 **利用率低的资源**（闲置 EC2、规格过大的实例）
- 识别 **成本趋势** 和季节性规律
- 评估 **Savings Plans** 与按需（on-demand）的成本差异
- **预测** 下季度的预算需求

## Budgets 与 Cost Explorer 对比 `#exam-tip`

| 特性 | **AWS Budgets** | **Cost Explorer** |
|---------|----------------|------------------|
| **主要用途** | 设定阈值 + 告警 | 分析 + 可视化成本 |
| **告警** | 有（SNS、邮件） | 无（只做报表） |
| **预测** | 有（预算 vs 预测值） | 有（最多 12 个月） |
| **自动动作** | 有（自动响应） | 无 |
| **粒度** | 按天、月、季度、年 | 按月、按天、按小时 |
| **免费额度** | 2 个免费预算 | 控制台免费使用 |
| **最适合** | 事前成本控制 | 事后成本分析 |

> 注：旧资料写 Budgets 粒度仅"按月"，实际 Budgets 支持按天、按月、按季度、按年设置预算周期。

> **考试规则**："成本超过 X 时告警" → **Budgets**；"分析钱花在哪了" → **Cost Explorer** `#exam-tip`

## 成本优化策略（Cost Optimization Strategies） `#exam-tip`

```
Cost Question → Use This Tool
─────────────────────────────────────
"Am I overspending?"        → Budgets (set threshold)
"Where is money going?"     → Cost Explorer (analyze)
"What will I spend next?"   → Cost Explorer (forecast)
"Am I using my RIs?"        → Both (Budgets for alerts, CE for analysis)
"How to reduce spend?"      → Cost Explorer (Savings Plan recommendations)
```

## 考试要点（Exam Tips） `#exam-tip`

- **Budgets** = 主动型（在超支 **之前** 告警）
- **Cost Explorer** = 被动型（花钱 **之后** 分析）
- Cost Explorer 可预测未来 **12 个月**
- Budgets 支持 **自动动作**（附加 IAM 拒绝策略、停止实例）
- Cost Explorer 控制台 **免费**；Budgets **2 个免费**，之后 $0.02/天
- Cost Explorer 提供 **资源级** 数据，可做细粒度分析
- 两个工具都可配合 **成本分配标签（cost allocation tags）** 按部门/项目跟踪

## 易错点（Gotchas） `#gotcha`

- 除非配置了 Budget Actions，Budgets **不会自动阻止支出**
- Cost Explorer 数据有 **约 24 小时延迟**（非实时）
- Budgets 告警基于 **预估费用**，可能滞后于实际用量
- Cost Explorer 按小时粒度只提供 **最近 14 天** 的数据
- **Savings Plans** 建议需要足够的历史数据
- Cost Explorer 控制台免费，但通过 **API** 调用按请求收费（每次 $0.01）

## 相关主题（Related Topics）
- [Amazon CloudWatch](./amazon-cloudwatch.md) - 账单告警（Billing alarms，Budgets 的替代方案）
- [AWS Lambda](../compute/aws-lambda.md) - 自动化成本响应
