# AWS Well-Architected Tool

**Tags:** `#core` `#exam-tip`

**AWS Well-Architected Tool** 是免费服务，按照 AWS **Well-Architected Framework**（六大支柱的最佳实践）评估你的工作负载（workload），并给出可执行的建议和改进计划。

## 六大支柱（Six Pillars） `#exam-tip`

| 支柱 | 关注点 |
|--------|-----------|
| **Operational Excellence（卓越运营）** | 运维自动化、响应事件、从故障中学习 |
| **Security（安全）** | 保护数据、系统和资产；最小权限 |
| **Reliability（可靠性）** | 从故障中恢复、满足需求、减少中断 |
| **Performance Efficiency（性能效率）** | 高效使用资源、合理选型（right-size） |
| **Cost Optimization（成本优化）** | 消除浪费、优化支出 |
| **Sustainability（可持续性）** | 尽量减少对环境的影响 |

## 工作流程（How It Works）

1. 在 AWS 环境中 **选择工作负载**
2. 针对六大支柱 **回答问题**
3. 对照最佳实践 **查看评估结果**
4. **获取报告**，包含建议、视频和文档
5. 通过交互式看板 **跟踪进度**

## 主要产出（Key Outputs）

| 产出 | 说明 |
|--------|-------------|
| **Improvement Plan** | 按优先级排列的改进项 |
| **Dashboard** | 直观展示优势与薄弱点 |
| **Reports** | 可下载的 PDF 评估报告 |
| **Milestones** | 快照，用于跟踪随时间的进展 |

## 最佳实践要点（Best Practice Highlights） `#exam-tip`

- **高安全级别数据** → 放在私有 VPC，禁止互联网访问，只能通过 VPN/Direct Connect 访问
- **最小权限（Least privilege）** → IAM 权限尽量最小
- **数据加密** → 静态 + 传输中
- **Multi-AZ** 提升可靠性
- **Auto Scaling** 提升性能效率

## Well-Architected Tool 与 Config 对比 `#exam-tip`

| 维度 | **Well-Architected Tool** | **AWS Config** |
|--------|--------------------------|----------------|
| **关注点** | 架构最佳实践 | 资源配置合规 |
| **方式** | 问卷式评审 | 规则自动评估 |
| **范围** | 工作负载整体评估 | 单个资源的配置 |
| **产出** | 建议 + 报告 | 合规状态 + 修复 |

## 考试要点（Exam Tips） `#exam-tip`

- Well-Architected Tool = **架构评审**（不是资源级合规）
- **免费** 服务，使用不收费
- 记住 **六大支柱** 的名称
- 题目问 **最佳实践评审** 或 **架构评估** → Well-Architected Tool
- 题目问 **资源合规** → AWS Config（不是这个工具）
- 支持 **自定义 Lens（custom lenses）**，用于行业特定的框架

## 易错点（Gotchas） `#gotcha`

- **不会** 自动修复，只提供建议
- 靠人工填问卷，不像 Config 那样自动扫描
- 评估的是 **架构设计**，不是运行时的资源配置
- 与 **Trusted Advisor** 不同（后者提供账户级的自动检查）

## 相关主题（Related Topics）
- [AWS CloudFormation](./aws-cloudformation.md) - 落地 IaC 最佳实践
- [Amazon CloudWatch](./amazon-cloudwatch.md) - 卓越运营中的监控
