# Amazon EBS

**Tags:** `#core` `#exam-tip`

为 Amazon EC2 提供的高性能 **块存储（block storage）**。卷是持久化的、限定在单个 AZ 内，适用于数据库、启动卷和事务型负载。数据在所在 AZ 内自动复制。

## 卷类型（Volume Types） `#exam-tip`

| 类型 | 类别 | 最大 IOPS | 最大吞吐量 | 使用场景 |
|---|---|---|---|---|
| **gp3**（General Purpose SSD） | SSD | 16,000 | 1,000 MiB/s | 默认选择；适合大多数负载 |
| **gp2**（General Purpose SSD） | SSD | 16,000 | 250 MiB/s | 上一代通用型 |
| **io2 Block Express** | SSD | 256,000 | 4,000 MiB/s | 关键业务，最高 IOPS |
| **io1**（Provisioned IOPS） | SSD | 64,000 | 1,000 MiB/s | 数据库、延迟敏感型应用 |
| **st1**（Throughput Optimized HDD） | HDD | 500 | 500 MiB/s | 大数据、数据仓库、日志 |
| **sc1**（Cold HDD） | HDD | 250 | 250 MiB/s | 不常访问的数据，成本最低 |

> **HDD（st1/sc1）不能作为启动卷**，只能用 SSD 类型。

- SSD 卷：适合需要低延迟、稳定 IOPS 的事务型负载（数据库、启动卷）
- HDD 卷：适合高吞吐的顺序读写（如大数据处理）

## 核心功能（Key Features）

- **限定在 AZ 内（AZ-scoped）**：卷和 EC2 实例必须在同一个 AZ
- **持久化（Persistent）**：实例停止/重启后数据仍在（与 instance store 不同）
- **Elastic Volumes**：在线修改容量、类型、IOPS，无需卸载卷，也无停机
- **加密（Encryption）**：由 KMS 管理；静态数据、实例与卷之间的传输数据、快照以及由快照创建的卷都会加密
- **自动复制（Auto-replication）**：在 AZ 内复制，防止硬件故障导致数据丢失

## Instance Store 与 EBS 对比 `#exam-tip`

| 特性 | **EBS** | **Instance Store** |
|---|---|---|
| 持久性 | 停止后数据保留 | **临时性（Ephemeral）**：停止/终止后丢失 |
| 连接方式 | 网络挂载（略有延迟） | 物理直连（延迟最低） |
| 使用场景 | 数据库、持久数据 | 缓存、临时数据、草稿空间 |
| 启动卷 | 可以 | 可以（但停止后数据丢失） |

> 默认情况下：根 EBS 卷在实例 **终止时被删除**（可修改此行为）。非根 EBS 卷会保留。

## EBS Multi-Attach `#exam-tip`

- **只支持 io1/io2** 卷
- 可挂载到 **同一 AZ** 内的 **多个基于 Nitro 的 Linux EC2 实例**
- 所有挂载的实例都能读写
- 使用场景：需要共享块存储的集群应用

## 快照与备份（Snapshots & Backups）

- **增量（Incremental）**：只保存变化的数据块
- 存储在 **S3** 中（由 AWS 管理）
- 支持 **时间点恢复（point-in-time recovery）**
- 使用 **Amazon DLM**（Data Lifecycle Manager）自动创建、保留和删除快照
- 也可用 [AWS Backup](./aws-backup.md) 集中管理 EBS 备份

> 注：旧资料写"自动备份最多保留 35 天"，这是 RDS 自动备份的限制，不适用于 EBS 快照。EBS 快照在手动删除前一直保留，DLM 可按数量或时间自定义保留策略。

## RAID 配置（RAID Configurations）

| 配置 | 目的 | 代价 |
|---|---|---|
| **RAID 0**（条带化，Striping） | 提升性能 | 无冗余 |
| **RAID 1**（镜像，Mirroring） | 容错 | 可用容量减少 |

- 容错比 I/O 性能更重要时，选 **RAID 1**

## CloudWatch 自动恢复（CloudWatch Recovery）

- CloudWatch 告警可以 **自动恢复受损的 EC2 实例**
- 恢复后的实例保留：实例 ID、私有 IP、弹性 IP（EIP）、公有 IPv4 地址、元数据；原实例在置放群组（placement group）中的，恢复后仍在其中
- 恢复过程中 **内存数据会丢失**（实例会重启）

## 考试要点（Exam Tips） `#exam-tip`

- **EBS = 单 AZ、单实例**（io1/io2 的 Multi-Attach 除外）
- **gp3** 是默认推荐：IOPS 和吞吐量可独立配置
- **io2 Block Express** 提供最高 IOPS（最高 256K），用于关键业务数据库
- **st1** 用于顺序吞吐（大数据）；**sc1** 用于冷数据
- **Elastic Volumes** = 不停机调整容量/类型
- **Instance Store** = 临时存储、I/O 最高；只用于缓存/临时数据
- **快照是增量的**，存在 S3 中
- **DLM** 自动管理快照生命周期，满足合规要求

## 易错点（Gotchas） `#gotcha`

- EBS 卷 **不能跨 AZ**，必须和 EC2 实例在同一 AZ
- **Multi-Attach 只支持** io1/io2，且只能用于基于 Nitro 的 Linux 实例
- 实例终止时 **默认删除根 EBS 卷**
- Instance Store 的数据在 **停止、终止或硬件故障时丢失**
- **HDD 卷（st1/sc1）不能做启动卷**
- 35 天保留上限是 **RDS 自动备份** 的限制，不要和 EBS 快照混淆
- **网络挂载** = 延迟略高于 instance store

## 相关主题（Related Topics）

- [Amazon EC2](../compute/amazon-ec2.md)：计算实例
- [Amazon EFS](./amazon-efs.md)：共享文件存储
- [Amazon S3](./amazon-s3.md)：对象存储
- [AWS Backup](./aws-backup.md)：集中式备份管理
