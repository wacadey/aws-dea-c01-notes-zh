# AWS CloudFormation

**Tags:** `#core` `#exam-tip`

**AWS CloudFormation** 使用 **JSON** 或 **YAML** 格式的声明式 **基础设施即代码（IaC, Infrastructure as Code）** 模板来创建 AWS 资源。只需定义期望状态，资源的创建、顺序和依赖由 CloudFormation 处理。

## 核心概念（Core Concepts）

### 堆栈（Stacks）
- **Stack** = 由一个模板创建和管理的一组 AWS 资源
- **创建堆栈**：创建模板中定义的全部资源
- **更新堆栈**：应用变更，自动处理依赖顺序
- **删除堆栈**：删除堆栈中的全部资源 `#gotcha`
- **StackSets**：用一个模板把堆栈部署到 **多个账户和多个区域** `#exam-tip`

### 模板结构（Template Structure） `#exam-tip`
| 部分 | 用途 |
|---------|---------|
| **Parameters** | 部署时由用户输入的参数 |
| **Mappings** | 键值查找表（如按环境区分的配置） |
| **Resources** | 要创建的 AWS 资源（**唯一必填的部分**） |
| **Outputs** | 导出的值（跨堆栈引用） |
| **Conditions** | 按条件创建资源 |

### Mappings
- 用键值对定义 **按环境区分** 的配置
- 一个模板 → 多个环境（dev/staging/prod）
- 例：EMR 集群规模随环境不同而变化

## 核心功能（Key Features）

- **声明式（Declarative）**：描述期望状态，而不是逐步操作过程
- **无需手动创建**：避免创建资源时的人为错误
- **成本跟踪**：按堆栈给资源打标签，部署前可从模板估算成本
- **自动化**：按计划创建/销毁环境（如晚上删除 dev 环境、早上重建）
- **可复用**：可直接使用 AWS 文档或社区中现成的模板
- **Custom Resources**：扩展到管理原生不支持的资源 `#exam-tip`

## CloudFormation 与其他 IaC 工具对比 `#exam-tip`

| 特性 | **CloudFormation** | **CDK** | **SAM** |
|---------|-------------------|---------|---------|
| **语言** | YAML/JSON | Python、TypeScript 等 | YAML（扩展语法） |
| **范围** | 所有 AWS 资源 | 所有 AWS 资源（生成 CFN 模板） | 专注 Serverless |
| **抽象层次** | 底层 | 高层 Construct | Serverless 简写语法 |
| **使用场景** | 完整的 IaC | 对开发者友好的 IaC | Lambda/API Gateway |

## 考试要点（Exam Tips） `#exam-tip`

- **StackSets** = 多账户、多区域部署
- 删除堆栈会删除 **全部** 资源；要保留特定资源用 **DeletionPolicy: Retain**
- **Mappings** 避免硬编码，用 `Fn::FindInMap` 获取按环境区分的值
- 不支持的资源用基于 Lambda 的 **Custom Resources**
- CloudFormation **偏差检测（drift detection）** 识别模板之外的手动修改
- **Change Sets** 可在应用前预览更新内容

## 易错点（Gotchas） `#gotcha`

- 删除堆栈会删除其全部资源（除非设置了 DeletionPolicy）
- 循环依赖会导致堆栈创建失败
- 有些资源无法原地更新，需要替换（会造成停机）
- 堆栈更新可能中途失败，使堆栈停在 **UPDATE_ROLLBACK_FAILED** 状态

## 相关主题（Related Topics）
- [AWS CDK](../developer-tools/aws-developer-tools.md) - 用编程语言写 IaC
- [AWS SAM](../compute/aws-sam.md) - Serverless Application Model
- [AWS Systems Manager](./aws-systems-manager.md) - 与 Parameter Store 集成
