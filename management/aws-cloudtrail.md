# AWS CloudTrail

**Tags:** `#core` `#exam-tip`

**AWS CloudTrail** 记录整个 AWS 环境中的 **所有 API 调用** 和账户活动，用于治理、合规和审计。可追踪来自控制台（Console）、CLI、SDK 以及 AWS 服务的操作。

## 事件类型（Event Types） `#exam-tip`

| 事件类型 | 记录内容 | 默认开启？ | 数据量 |
|-----------|----------------|----------|--------|
| **Management Events** | 对资源的操作（创建/修改/删除） | **是** | 低到中 |
| **Data Events** | 资源内部的活动（S3 对象、Lambda 调用） | **否** | 高 |
| **Insights Events** | 异常活动检测 | **否** | 低 |

### Management Events
- **读事件（Read Events）**：list/describe 等不修改资源的操作
- **写事件（Write Events）**：创建/删除/修改操作
- 示例：`IAM:AttachRolePolicy`、`EC2:CreateSubnet`、`CloudTrail:CreateTrail`

### Data Events `#exam-tip`
- 因数据量大，**默认不记录**
- S3 对象级：`GetObject`、`PutObject`、`DeleteObject`
- Lambda 函数：`Invoke` API
- 必须按资源类型显式开启

## CloudTrail Insights `#exam-tip`

- 分析 **写类型的 Management Events**，建立正常活动的基线（baseline）
- 检测异常：IAM 操作突增、触及服务限额、资源配置不准确、周期性维护活动中断
- 生成 **Insights Events** → 写入 S3 存储桶，并可选发送 **EventBridge** 事件
- 用于 **自动化的异常检测与修复（remediation）**

```mermaid
flowchart LR
    A[API Calls] --> B[CloudTrail]
    B --> C[Management Events]
    B --> D[Data Events]
    B --> E[Insights]
    C --> F[S3 Bucket]
    D --> F
    E --> F
    F --> G[Athena Queries]
    B --> H[CloudWatch Logs]
    H --> I[Metric Filters + Alarms]
    E --> J[EventBridge]
    J --> K[Automated Remediation]
```

## CloudTrail Lake

- 托管的 **数据湖**，集中存储和分析 CloudTrail 事件
- 保留期取决于计费方式 `#exam-tip`：
  - **一年可延长保留（one-year extendable）**：默认 366 天，最长 **3,653 天（约 10 年）**，超过 366 天按量付费
  - **七年保留（seven-year）**：最长 **2,557 天（约 7 年）**

> 注：旧资料只写了"最长 7 年"，那是七年保留计费方式的上限；一年可延长方式最长可到约 10 年。
- 数据转换为 **ORC 格式**，查询更高效
- **基于 SQL 的查询界面**：用 `eventTime` 限定范围以控制成本；可用示例查询入门
- **Event Channels**：与外部服务集成（Okta、LaunchDarkly、Clumio）

## 多区域与组织级 Trail（Multi-Region & Organization Trails） `#exam-tip`

- **多区域 Trail（Multi-region trail）**：采集 **所有 AWS 区域** 的日志 → 集中写入一个 S3 存储桶
- **组织 Trail（Organization trail）**：作用于 AWS Organizations 中的 **所有账户**
- 最佳实践：两者都开启，实现全面的安全监控

## 与其他服务集成

| 目标 | 用途 |
|------------|---------|
| **Amazon S3** | 日志长期存储 |
| **CloudWatch Logs** | 实时监控、Metric Filters、告警；可用 Logs Insights、Contributor Insights 分析 |
| **Athena** | 用 SQL 查询 S3 中的 CloudTrail 日志 |
| **EventBridge** | 对 API 事件自动响应 |

## 考试要点（Exam Tips） `#exam-tip`

- CloudTrail = **"谁在什么时候做了什么"**（API 审计）
- **Management Events** 默认开启；**Data Events** 需手动开启
- **Insights** 检测异常的 **写** API 模式
- **CloudTrail Lake** = 用 SQL 查询事件，最长保留约 7 年（七年计费）或约 10 年（一年可延长计费），ORC 格式
- **Organization trail** = 集中记录组织内所有账户
- CloudTrail 日志 → S3 → **Athena** 做临时排查
- 日志投递约有 15 分钟延迟（非实时）

## 易错点（Gotchas） `#gotcha`

- Data Events（S3、Lambda）**默认不开启**，常见考试陷阱
- CloudTrail 投递日志有 **约 15 分钟延迟**，不是实时的
- CloudTrail Lake 按摄入的数据量和查询量计费
- 控制台中的默认事件历史（Event history）只保留 **90 天**，更久需存到 S3

## 相关主题（Related Topics）
- [Amazon CloudWatch](./amazon-cloudwatch.md) - 监控，对 CloudTrail 日志做 Metric Filter
- [AWS Config](./aws-config.md) - 资源配置合规
- [Amazon S3](../storage/amazon-s3.md) - CloudTrail 日志存储
