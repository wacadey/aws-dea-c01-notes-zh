# AWS Application Migration Service (MGN)

**Tags:** `#core` `#exam-tip`

自动化的 **lift-and-shift（重新托管，rehost）** 迁移服务，把物理机、虚拟机或其他云上的服务器迁移到 AWS，**停机时间极短**，无需改代码。

## 工作原理（How It Works） `#core`

```mermaid
graph LR
    Source[Source Servers<br/>Physical / Virtual / Cloud] -->|Continuous Replication| MGN[AWS MGN<br/>Replication Agent]
    MGN -->|Auto-convert & launch| AWS[AWS EC2 Instances]
    AWS --> Modernize[Post-Migration<br/>Replatform / Refactor]
```

1. 在源服务器上安装 **复制代理（replication agent）**
2. **持续的块级复制（block-level replication）** 到 AWS
3. **自动转换**，使其能在 AWS 上原生运行
4. **启动** 测试实例或切换（cutover）实例
5. 迁移后：利用 AWS 服务做 **平台优化（replatform）** 或 **重构（refactor）**

## 核心功能（Key Features）

| 功能 | 说明 |
|---|---|
| **迁移类型** | **Lift-and-shift**（rehost） |
| **源支持** | 物理机、虚拟机（VMware、Hyper-V）、云服务器 |
| **操作系统** | Windows、Linux |
| **复制方式** | 持续块级复制 |
| **转换** | 自动转换服务器以适配 AWS |
| **停机时间** | 切换窗口 **极短** |
| **规模** | 大规模（数百/数千台服务器） |

## Discovery 与 Migration 对比（Discovery vs Migration） `#exam-tip`

| 方面 | Application Discovery Service | Application Migration Service (MGN) |
|---|---|---|
| **阶段** | **规划** | **执行** |
| **用途** | 发现并收集本地数据 | 把服务器迁移到 AWS |
| **产出** | 服务器清单、依赖关系、指标 | 在 AWS 上运行的服务器 |
| **动作** | 收集信息 | **迁移负载** |
| **集成** | Migration Hub | Migration Hub |

## 迁移策略（6 Rs） `#exam-tip`

| 策略 | 说明 | 工具 |
|---|---|---|
| **Rehost**（lift-and-shift） | 原样搬到 AWS | **MGN** |
| **Replatform** | 少量优化 | MGN + AWS 服务 |
| **Refactor** | 为云重新设计架构 | 手动 / 现代化工具 |
| **Repurchase** | 改用 SaaS | N/A |
| **Retire** | 下线 | N/A |
| **Retain** | 保留在本地 | N/A |

> 注：AWS 现在通常讲 **7 Rs**，在上表基础上多了 **Relocate**（如把 VMware 负载整体迁到 VMware Cloud on AWS）。

## 考试要点（Exam Tips） `#exam-tip`

- **"Lift-and-shift"** 或 **"rehost"** → **AWS Application Migration Service (MGN)**
- **"把服务器迁到 AWS"** 且改动最小 → MGN
- **"停机时间最短"** 的服务器迁移 → MGN（持续复制）
- **Discovery**（规划）与 **Migration**（执行）—— 要分清
- MGN → **先 rehost**，再做现代化（replatform/refactor）
- 支持 **物理机、虚拟机和云服务器**

## 易错点（Gotchas） `#gotcha`

- MGN 用于 **服务器/应用迁移**，不是数据库迁移（数据库用 DMS）
- **不用于数据传输** —— 文件/数据用 DataSync 或 Snow Family
- 需要在源服务器上安装 **复制代理**
- **只做 lift-and-shift** —— 不会自动重构代码
- 迁移后的现代化是 **另外的工作**
- 取代了旧的 **AWS Server Migration Service (SMS)** —— SMS 已于 2022 年停用

## 相关主题（Related Topics）
- [AWS Application Discovery](./aws-application-discovery.md) - 迁移规划
- [AWS DMS](./aws-dms.md) - 数据库迁移
- [Amazon EC2](../compute/amazon-ec2.md) - 目标计算实例
