# AWS DataSync

**Tags:** `#core` `#exam-tip`

全托管的 **在线数据传输（online data transfer）** 服务，用于在 AWS 存储之间、以及本地与 AWS 之间复制大规模数据集。使用专门设计的网络协议，比命令行工具 **快 10 倍**。

## 传输场景（Transfer Scenarios） `#exam-tip`

| 场景 | 是否需要代理？ | 说明 |
|---|---|---|
| **本地 → AWS** | **需要**（部署代理） | NFS、SMB、HDFS、自建对象存储 |
| **其他云 → AWS** | **需要**（部署代理） | 协议同本地 |
| **AWS → AWS** | **不需要** | 在 AWS 存储服务之间传输 |

## 支持的存储（Supported Storage） `#core`

| 源/目标 | 协议/服务 |
|---|---|
| **Amazon S3** | 所有存储类别（包括 **Glacier** 和 **Glacier Deep Archive**） |
| **Amazon EFS** | Elastic File System |
| **Amazon FSx** | Windows File Server、Lustre、OpenZFS、NetApp ONTAP |
| **本地** | NFS、SMB、HDFS、自建对象存储 |

## 核心功能（Key Features）

| 功能 | 说明 |
|---|---|
| **速度** | 单个代理可跑满 **10 Gbps** 网络链路 |
| **带宽控制** | 可限制带宽，控制网络占用 |
| **数据完整性** | 传输过程中和传输后自动校验 |
| **保留元数据** | 保留 NFS POSIX 和 SMB 文件权限 |
| **重试/弹性** | 内置处理短暂的网络问题 |
| **调度** | 按小时、天或周自动执行任务 |
| **监控** | CloudWatch 指标、事件和日志 |

## DataSync + Storage Gateway 组合模式 `#exam-tip`

```mermaid
graph LR
    OnPrem[On-Premises<br/>NFS/SMB] -->|Initial Migration| DataSync[AWS DataSync]
    DataSync --> S3[Amazon S3]
    OnPrem -->|Ongoing Access| SGW[Storage Gateway<br/>File Gateway]
    SGW --> S3
```

**AWS 推荐做法**：用 DataSync 做 **初始迁移**，之后用 **Storage Gateway File Gateway** 让本地持续访问已迁移的数据。

## 安全（Security）
- **传输加密**（传输中和静态）
- 与 **CloudWatch** 和 **CloudTrail** 集成，用于审计

## DataSync 与其他传输服务对比（DataSync vs Other Transfer Services） `#exam-tip`

| 特性 | DataSync | Snow Family | DMS | Transfer Family |
|---|---|---|---|---|
| **用途** | 文件/对象传输 | **离线** 批量传输 | **数据库** 迁移 | **SFTP/FTPS/FTP** 到 S3/EFS |
| **网络** | 在线 | 寄送设备 | 在线 | 在线 |
| **速度** | 最高 10 Gbps | 寄送物理设备 | 取决于数据库 | 取决于协议 |
| **代理** | 仅本地需要 | 否 | 复制实例 | 否 |
| **调度** | **是**（内置） | 否 | 持续 CDC | 否 |
| **元数据** | **保留** 权限 | 否 | Schema + 数据 | 否 |
| **适用场景** | 大规模文件迁移 | 在线传输需 >1 周 | 数据库到数据库 | 传统 SFTP 工作流 |

## 考试要点（Exam Tips） `#exam-tip`

- **"把文件迁移到 S3/EFS"** → **DataSync**
- **"NFS 或 SMB 到 AWS"** → DataSync（需代理）
- **"比 CLI 工具快 10 倍"** → DataSync
- **"保留文件权限"** → DataSync（保留 POSIX/SMB 元数据）
- **"AWS 到 AWS 传输"**（如 S3 → EFS）→ DataSync（无需代理）
- **"先初始迁移，再持续访问"** → DataSync + Storage Gateway
- **"传输到 Glacier"** → DataSync 支持所有 S3 存储类别
- **文件类** 传输用 DataSync；**数据库** 迁移用 DMS

## 易错点（Gotchas） `#gotcha`

- **不适用于数据库** —— 不处理 Schema、不支持 CDC、没有 JDBC/ODBC（用 DMS）
- 本地/其他云传输 **需要代理**
- **不适用于离线** 传输 —— 网络受限或无网络时用 Snow Family
- **只针对文件** —— 不处理结构化的数据库数据
- 单个代理可跑 10 Gbps —— 但前提是网络带宽充足
- **不能替代** Storage Gateway（DataSync = 迁移，Gateway = 持续的混合云访问）

## 相关主题（Related Topics）
- [Amazon S3](../storage/amazon-s3.md) - 主要目标
- [Amazon EFS](../storage/amazon-efs.md) - 文件存储目标
- [AWS Snow Family](./aws-snow-family.md) - 离线替代方案
