# Amazon CloudWatch

**Tags:** `#core` `#exam-tip`

**Amazon CloudWatch** 是 AWS 的监控与可观测性（observability）服务。收集各 AWS 服务的指标（metrics）、日志（logs）和事件（events），用于实时性能监控、告警和自动化操作。

```mermaid
flowchart TB
    subgraph Sources
        EC2[EC2 Instances]
        Lambda[Lambda Functions]
        ECS[ECS Containers]
        VPC[VPC Flow Logs]
        CT[CloudTrail]
        R53[Route 53]
        Custom[Custom Metrics]
    end
    subgraph CloudWatch
        Metrics[CW Metrics]
        Logs[CW Logs]
        Alarms[CW Alarms]
        Dash[Dashboards]
        Insights[Logs Insights]
    end
    subgraph Actions
        SNS[Amazon SNS]
        ASG[Auto Scaling]
        EC2Act[EC2 Actions]
        LambdaAct[Lambda Triggers]
    end
    Sources --> Metrics
    Sources --> Logs
    Metrics --> Alarms
    Metrics --> Dash
    Logs --> Insights
    Logs --> Dash
    Alarms --> SNS
    Alarms --> ASG
    Alarms --> EC2Act
    Alarms --> LambdaAct
```

## CloudWatch Metrics

### EC2 标准指标（内置）
- **CPU Utilization**、**Network In/Out**、**Disk Read/Write**
- 采集间隔：**5 分钟**（基础监控，basic）或 **1 分钟**（详细监控，detailed monitoring）

### 自定义指标（Custom Metrics） `#exam-tip`
- **内存使用率** 和 **磁盘空间** **不是** 默认指标，需要安装 **CloudWatch Agent** `#gotcha`
- **高分辨率（High-resolution）**：最低 **10 秒** 间隔（或 60 秒的整数倍）
- 通过 `PutMetricData` API 推送

### CloudWatch Agent `#exam-tip`
| Agent 类型 | 指标 | 日志 |
|-----------|---------|------|
| **Logs Agent**（旧版） | 否 | 是 |
| **Unified Agent** | 是（CPU、内存、磁盘、swap） | 是 |

> 考试中 **一律选 Unified Agent**：指标和日志都能采集
- EC2 默认 **不会** 把日志发到 CloudWatch，必须安装并配置 Agent（EC2 和本地服务器都适用）

### Dashboards
- 在一个统一视图里展示多个指标和告警，实时可视化运行状况

## CloudWatch Alarms

### 告警状态（Alarm States）
| 状态 | 含义 |
|-------|---------|
| **OK** | 指标在阈值范围内 |
| **ALARM** | 指标超出阈值 |
| **INSUFFICIENT_DATA** | 数据不足，无法评估 |

### 告警动作（Alarm Actions） `#exam-tip`
- **Stop/Terminate** EC2：停掉闲置实例以节省成本
- **Reboot** EC2：用于 **实例状态检查（instance health check）** 失败
- **Recover** EC2：用于 **系统状态检查（system health check）** 失败（迁移到新硬件）
- **Auto Scaling**：根据指标扩缩容
- **SNS 通知**：通知相关团队
- 重启 EC2 优先用 CloudWatch 原生的 **Reboot 告警动作**，比通过 Lambda 或 EventBridge 触发更省事、更省资源

### Composite Alarms `#exam-tip`
- 用 **AND/OR** 条件组合多个告警
- 减少 **告警噪音（alarm noise）**：多个条件同时满足才触发
- 例：只有 CPU 高 **且** 内存高时才告警

### 配置项
- **Period**：评估窗口（秒）
- **Evaluation Periods**：连续多少个周期超阈值才告警
- **Datapoints to Alarm**：N 个周期中需有 M 个超阈值
- 可选统计方式（如 Maximum、Minimum、百分位数等）

## CloudWatch Logs

### 日志层级
- **Log Groups**：逻辑分组（按应用/服务）
- **Log Streams**：组内的单个日志来源（如某台 EC2 实例、某个容器）

### 日志来源
- EC2 实例、Lambda、ECS、Elastic Beanstalk
- VPC Flow Logs、CloudTrail、Route 53 DNS 查询

### 保留期与加密（Retention & Encryption）
- 保留期：**1 天到 10 年**（或永不过期）
- 默认加密；可选 **KMS 加密**

### 订阅过滤器（Subscription Filters） `#exam-tip`
- **实时** 将日志流式发送到：
  - **Kinesis Data Streams** / **Amazon Data Firehose**
  - **AWS Lambda**
  - **OpenSearch Service**
- 可用于跨账户日志汇聚

> 注：Kinesis Data Firehose 已更名为 Amazon Data Firehose。

## CloudWatch Logs Insights `#exam-tip`

- 用 **类 SQL 的查询语言** 分析日志数据
- 可跨 **多个 Log Group** 和 **多个账户** 查询
- 支持过滤、排序、聚合；查询可保存，结果可加入 **Dashboards**
- 面向 **历史分析**，**不是** 实时处理 `#gotcha`
- 需要实时处理 → 用 **Kinesis** 或 **Lambda**

## 指标过滤器（Metric Filters） `#exam-tip`

- 用过滤模式从日志数据中提取指标
- 例：统计日志中 `ERROR` 出现次数 → 创建告警
- CloudTrail 日志 → Metric Filter → 对特定 API 调用告警

## 考试要点（Exam Tips） `#exam-tip`

- CloudWatch = **性能监控**（指标、日志、告警）
- **内存/磁盘** 指标需要 **CloudWatch Unified Agent**
- **Composite Alarms** = 用 AND/OR 逻辑减少告警噪音
- **Logs Insights** = 历史日志分析（非实时）
- **Subscription Filters** = 实时将日志流式发送到 Kinesis/Lambda/OpenSearch
- **Metric Filters** = 从日志模式中提取自定义指标
- 实例状态检查失败用 **Reboot**；系统状态检查失败用 **Recover**
- 高分辨率自定义指标最低 **10 秒**

## 易错点（Gotchas） `#gotcha`

- EC2 **内存和磁盘空间** 不是默认指标，这是最常见的考试陷阱
- Logs Insights 用于 **历史** 查询，不是实时处理
- 旧版 CloudWatch Logs Agent **不** 采集指标，要用 Unified Agent
- EC2 默认监控间隔 5 分钟；开启 **详细监控** 才是 1 分钟
- 跨账户日志汇聚需要配置 Subscription Filter + 目标（destination）

## 相关主题（Related Topics）
- [AWS CloudTrail](./aws-cloudtrail.md) - API 审计（可接入 CloudWatch）
- [Amazon SNS](../integration/amazon-sns.md) - 告警通知
- [AWS Lambda](../compute/aws-lambda.md) - 对告警自动响应
