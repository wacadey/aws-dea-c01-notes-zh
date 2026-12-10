# Amazon SageMaker

**Tags:** `#core` `#exam-tip`

**Amazon SageMaker** 是全托管的机器学习（ML）服务，用于大规模构建、训练和部署 ML 模型。覆盖从数据准备到生产推理（inference）的端到端 ML 工作流。

## SageMaker 组件 `#exam-tip`

| 组件 | 用途 | 关键点 |
|-----------|---------|------------|
| **Studio** | ML IDE（Web 版） | 协作环境，需要 IAM 执行角色（execution role） |
| **Data Wrangler** | 数据预处理 | 可视化界面，可从 S3/Redshift 导入 |
| **Canvas** | 无代码（no-code）ML | 不写代码即可构建模型 |
| **Feature Store** | 特征管理 | 集中式、带版本，支持批量 + 实时 |
| **Experiments** | 实验跟踪 | 对比模型的多次迭代 |
| **Model Monitor** | 生产监控 | 检测数据漂移/概念漂移 |
| **Debugger** | 训练调试 | 检测过拟合/欠拟合 |
| **Lineage Tracking** | 模型治理 | 完整的工件（artifact）依赖图 |

## SageMaker Canvas（无代码 ML） `#exam-tip`

| 模型类型 | 使用场景 | 示例 |
|-----------|----------|---------|
| **回归（Regression）** | 数值预测 | 房价 |
| **二分类（Binary Classification）** | 两个类别 | 客户是否流失（是/否） |
| **多分类（Multi-Class Classification）** | 多个类别 | 贷款状态 |
| **时间序列预测（Time Series Forecasting）** | 随时间预测 | 销量预测 |
| **图像分类（Image Classification）** | 给图片打标签 | 商品分类 |
| **文本分类（Text Classification）** | 对文本分类 | 情感分析 |

## SageMaker Lineage Tracking `#exam-tip`

- 跟踪 **完整的 ML 工件血缘（lineage）**：数据集、算法、参数、训练任务
- **Lineage Graph**：依赖关系的可视化展示
- 是 **模型治理（model governance）**、**可审计性（auditability）**、**可复现性（reproducibility）** 的关键
- 记录模型开发生命周期中的每一次变更和版本

## SageMaker Feature Store `#exam-tip`

- ML 模型的 **集中式** 特征仓库
- 同时支持 **批量**（训练用）和 **实时**（推理用）特征
- **版本管理**：跟踪不同模型版本对应的特征变化
- 保证训练与推理之间的 **特征一致性（feature consistency）** `#gotcha`
- 可跨团队、跨项目共享

## SageMaker Data Wrangler

- 用于数据导入、清洗、转换的 **可视化界面**
- 可从 **S3、Redshift、Athena** 等数据源导入
- **300+ 内置转换**
- 处理后的数据可导出到 S3、Feature Store 或 SageMaker Pipelines

## SageMaker Model Monitor

- 监控已部署模型的 **数据漂移（data drift）** 和 **概念漂移（concept drift）**
- 发现模型质量随时间下降
- 模型表现低于阈值时告警
- 支持用 **基线约束（baseline constraints）** 做自动对比

## SageMaker Studio

- 覆盖整个 ML 工作流的 **Web 版 IDE**
- 与 Lambda、S3、Glue 集成
- 访问资源需要 **IAM 执行角色** `#exam-tip`
- 支持协作：共享 notebook、实验和模型

## AWS 上的 ML 工作流 `#exam-tip`

```mermaid
flowchart LR
    A[Data Sources<br/>S3, Redshift, RDS] --> B[Data Wrangler<br/>Clean & Transform]
    B --> C[Feature Store<br/>Store Features]
    C --> D[Training<br/>Built-in/Custom Algos]
    D --> E[Experiments<br/>Track & Compare]
    E --> F[Deploy<br/>Endpoints]
    F --> G[Model Monitor<br/>Detect Drift]
    D --> H[Lineage Tracking<br/>Governance]
```

## 考试要点（Exam Tips） `#exam-tip`

- **Canvas** = 无代码 ML（面向非技术用户）
- **Data Wrangler** = 可视化数据准备（类似 Glue DataBrew，但面向 ML）
- **Feature Store** = 集中管理特征，保证训练与推理一致
- **Lineage Tracking** = 模型治理与审计轨迹
- **Model Monitor** = 检测生产模型的漂移
- **Experiments** = 对比多个模型版本（不是血缘）
- **Debugger** = 训练阶段问题（如过拟合），不是生产监控
- SageMaker Studio 需要 **IAM 执行角色**

## 易错点（Gotchas） `#gotcha`

- **Lineage Tracking** ≠ **Experiments**：血缘关注工件依赖；Experiments 关注迭代对比
- **Model Monitor** 只用于生产环境，训练阶段用 Debugger
- **Feature Store** 必须在训练 **和** 推理中都使用，才能避免 **训练-服务偏差（training-serving skew）**
- Canvas 无需写代码，但复杂场景不如 Studio 灵活
- SageMaker 训练 **不是 Serverless** 的，需要自己指定实例

## 相关主题（Related Topics）
- [Amazon S3](../storage/amazon-s3.md) - ML 数据存储
- [AWS Glue](../analytics/aws-glue.md) - ETL 与数据准备
- [Amazon Athena](../analytics/amazon-athena.md) - 为 ML 特征查询数据
