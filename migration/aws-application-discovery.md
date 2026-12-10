# AWS Application Discovery Service

**Tags:** `#core` `#exam-tip`

用于 **迁移规划（migration planning）** 的服务，收集本地服务器和数据库的配置与使用情况数据。与 **AWS Migration Hub** 集成，集中跟踪。

## 发现方式（Discovery Methods） `#exam-tip`

| 特性 | 无代理发现（Agentless Discovery） | 基于代理发现（Agent-Based Discovery） |
|---|---|---|
| **部署方式** | 在 VMware vCenter 中部署 **Agentless Collector** | 在每台 VM/服务器上安装 **Discovery Agent** |
| **适用环境** | 仅 VMware vCenter | Windows 和 Linux（任意环境） |
| **安装工作量** | 低（单个设备） | 较高（每台服务器装一个代理） |
| **静态数据** | 主机名、IP、MAC、磁盘分配、数据库版本 | 主机名、IP、系统配置 |
| **性能数据** | CPU、内存、磁盘 I/O（平均值 + 峰值） | CPU、内存、磁盘使用情况 |
| **网络数据** | 否 | **是**（入站/出站连接） |
| **运行中的进程** | 否 | **是** |
| **数据库发现** | **是**（引擎版本、Schema） | 否 |
| **适用场景** | VMware 环境的 **快速盘点** | 需要分析依赖关系的 **详细规划** |

## 工作原理（How It Works）

```mermaid
graph LR
    OnPrem[On-Premises Data Center] --> Agent[Discovery Agent<br/>or Agentless Collector]
    Agent --> ADS[Application Discovery Service]
    ADS --> MigHub[AWS Migration Hub<br/>Centralized Dashboard]
    MigHub --> Plan[Migration Planning<br/>Group & Track]
```

## 主要集成（Key Integrations）

| 服务 | 用途 |
|---|---|
| **AWS Migration Hub** | 集中视图，把服务器分组为应用，跟踪迁移进度 |
| **AWS DMS Fleet Advisor** | 评估数据库迁移方案 |
| **AWS Application Migration Service** | 执行实际迁移 |

## 无代理发现详情（Agentless Discovery Details）
- 在 VMware vCenter 中部署 **Agentless Collector** 设备
- 识别虚拟机、主机及其配置
- 无需在每台服务器上安装即可收集 **利用率指标**
- 支持发现数据库和分析服务器

## 基于代理发现详情（Agent-Based Discovery Details）
- 在每台服务器上安装 **AWS Application Discovery Agent**
- 持续采集 **细粒度的性能指标**
- 跟踪 **网络连接** —— 这是理解依赖关系的关键
- 同时支持 **物理机和虚拟机**

## 考试要点（Exam Tips） `#exam-tip`

- **"迁移规划"** 或 **"发现本地资源"** → **Application Discovery Service**
- **"VMware vCenter"** → **无代理发现**
- **"网络依赖"** 或 **"运行中的进程"** → **基于代理发现**
- **"Migration Hub"** → 集中跟踪已发现的资产
- Discovery = **规划阶段**，Migration Service（MGN）= **执行阶段**
- **不执行实际迁移** —— 只收集数据用于规划

## 易错点（Gotchas） `#gotcha`

- **不迁移** 任何东西 —— 只做发现和数据收集
- 无代理方式 **只适用于 VMware vCenter** —— 不支持物理机或非 VMware 环境
- 基于代理方式更详细，但要 **在每台服务器上安装**
- 使用前必须在 Migration Hub 中设置 **主区域（home region）**
- 数据存放在 **Migration Hub** 中 —— 不是直接存到 S3

## 相关主题（Related Topics）
- [AWS Application Migration](./aws-application-migration.md) - 执行 lift-and-shift 迁移
- [AWS DMS](./aws-dms.md) - 执行数据库迁移
