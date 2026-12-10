# Amazon RDS

**Tags:** `#core` `#exam-tip`

全托管关系型数据库服务，支持以下引擎：**Aurora、PostgreSQL、MySQL、MariaDB、Oracle、SQL Server**。负责资源预置、打补丁、备份和扩展。**不适合大数据（Big Data）** 负载。

> 注：RDS 自 2023 年底起还支持 **IBM Db2**，旧资料"六种引擎"的说法已不完整。

## 核心功能（Key Features）

- **托管服务**——用户无需给操作系统/数据库引擎打补丁
- **Multi-AZ** 实现高可用，**只读副本（Read Replicas）** 实现读扩展
- **自动备份** 到 S3，支持时间点恢复（PITR）
- **Storage Auto Scaling**——存储自动增长，零停机
- **只读副本数量因引擎而异**：MySQL/MariaDB/PostgreSQL 最多 15 个，Oracle/SQL Server 最多 5 个

> 注：旧资料"最多 5 个只读副本"已过时。自 2023 年起 RDS for MySQL、MariaDB、PostgreSQL 支持最多 15 个只读副本。

## 高可用（High Availability） `#important`

### Multi-AZ 部署（Multi-AZ Deployments）

- **同步** 复制到另一个 AZ 的备用实例（standby）
- 故障转移：**60–120 秒**，备用实例接管主实例的 DNS 名称
- 正常运行期间备用实例 **不能处理读写**
- **不支持跨区域 Multi-AZ**——改用跨区域只读副本（Cross-Region Read Replicas）

> 注：以上指传统的 Multi-AZ 实例部署（一个备用实例）。另有 **Multi-AZ DB Cluster** 部署（MySQL/PostgreSQL），包含两个 **可读** 的备用实例，故障转移通常更快。

### 只读副本（Read Replicas）

- **异步** 复制
- 可在同一区域或 **跨区域**
- 可 **提升（promote）** 为独立数据库，用于容灾（DR）
- 每个源实例的副本数上限见上文（5 或 15 个，取决于引擎）

```mermaid
flowchart LR
    A[Primary DB] -->|sync| B[Multi-AZ Standby]
    A -->|async| C[Read Replica 1]
    A -->|async| D[Read Replica 2]
    A -->|async cross-region| E[Cross-Region Replica]
```

## 备份与恢复（Backup & Recovery）

| 功能 | 说明 |
|---------|---------|
| **自动备份（Automated Backups）** | 默认开启，存于 S3，可 PITR 到保留期内任意一秒 |
| **手动快照（Manual Snapshots）** | 用户手动创建，删除前一直保留，可跨账户共享 |
| **跨区域备份（Cross-Region Backups）** | 自动备份和快照都可复制到其他区域 |
| **保留期** | 0–35 天（自动备份），无限期（手动快照） |

## 安全（Security）

- **静态加密：** AWS KMS（必须在创建时启用）
- **传输加密：** SSL/TLS（证书自动创建和安装）
  - **MySQL**：客户端用 `--ssl` 参数连接以加密连接
  - **PostgreSQL**：可强制所有连接使用 SSL
- **访问控制：** VPC 安全组（Security Groups）、IAM 角色
- **VPC 支持：** 支持——可放在私有子网中隔离

### 加密已有的未加密数据库（Encrypting an Existing Unencrypted DB） `#gotcha`

> 为未加密数据库创建快照 → **复制快照时启用加密** → 从加密快照恢复

## 扩展（Scaling）

| 方式 | 说明 |
|--------|-------------|
| **垂直扩展（Vertical）** | 更换实例类型（会有停机） |
| **水平扩展（Horizontal）** | 增加只读副本分担读流量 |
| **Storage Auto Scaling** | 自动，无停机 |

## 使用 ElastiCache 缓存（Caching with ElastiCache）

- 在 RDS 前面放置 **ElastiCache**（Redis/Memcached）
- 减轻读负载，降低延迟
- 对现有架构改动很小

## Aurora 与 RDS 对比（Aurora vs RDS）

- Aurora 在 3 个 AZ 保存 **6 份副本**，持久性高于普通 RDS
- Aurora 通过 **只读副本** 自动故障转移；RDS Multi-AZ 则转移到 **备用实例**
- Aurora 计算与存储分离，存储自动扩展且无停机

## 升级与维护（Upgrades & Maintenance） `#gotcha`

- **引擎版本升级需要停机**——主实例和备用实例会 **同时** 升级
- **操作系统补丁** 采用滚动方式：先给备用实例打补丁 → 提升为主实例 → 再给原主实例打补丁
- 把 **DNS TTL 设为 < 30 秒**，确保故障转移后能快速解析到新地址

> 注：如需尽量减少升级停机，可使用 **RDS Blue/Green Deployments**（在绿色环境升级后切换，通常停机约 1 分钟以内）。

## 容灾策略（DR Strategies）

| 策略 | RTO | 说明 |
|----------|-----|-------------|
| **Pilot Light** | 分钟到小时级 | AWS 上始终只运行最小化的核心系统 |
| **Warm Standby** | 分钟级 | 缩小规模但功能完整的环境一直在运行 |
| **Multi-Site** | 接近零 | AWS 与本地之间双活（active-active） |

## 最佳实践（Best Practices）

- 用 **CloudWatch** 监控（CPU、内存、副本延迟、存储），并设置告警
- 开启 **Enhanced Monitoring** 获取操作系统级指标
- 把备份安排在 **写 IOPS 低** 的时段
- **PostgreSQL：** 开启 `autovacuum`（自动执行 VACUUM 和 ANALYZE，回收死元组空间、更新统计信息）；支持 `LOCK` 命令；用 PostGIS 处理空间数据
- **MySQL/MariaDB：** 表接近 16 TiB 时做分区；每个实例的表总数保持在 10,000 以下

## 考试要点（Exam Tips） `#exam-tip`

- **Multi-AZ ≠ 读扩展**——备用实例只用于故障转移
- **只读副本 = 读扩展 + 容灾**（可提升为主库）
- **不能直接加密已有数据库**——必须快照 → 加密复制 → 恢复
- **RDS 用于 OLTP**，不适合大数据或 OLAP（这些用 Redshift）
- **Storage Auto Scaling** = 自动、无停机、无需人工干预
- 容灾用 **跨区域只读副本**，没有跨区域 Multi-AZ
- Aurora 吞吐量是标准 RDS 上 **MySQL 的 5 倍 / PostgreSQL 的 3 倍**

## 易错点（Gotchas） `#gotcha`

- Multi-AZ（实例部署）的备用实例 **不能处理读流量**
- 引擎版本升级 **即使开了 Multi-AZ 也会停机**
- 加密必须在 **创建时** 启用（变通方法：快照 + 加密复制）
- 只读副本是 **异步** 复制——可能有轻微延迟
- DNS 缓存会拖慢故障转移——TTL 设为 < 30 秒

## 相关主题（Related Topics）

- [Amazon Aurora](./amazon-aurora.md)
- [AWS DMS](../migration/aws-dms.md)
- [AWS IAM](../security/aws-iam.md)
- [AWS Secrets Manager](../security/aws-secrets-manager.md)
- [AWS KMS](../security/aws-kms.md)
