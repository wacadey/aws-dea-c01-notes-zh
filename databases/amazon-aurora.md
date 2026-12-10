# Amazon Aurora

**Tags:** `#core` `#exam-tip`

全托管关系型数据库，兼容 **MySQL** 和 **PostgreSQL**。**计算与存储分离**，存储自动扩展，最高 **128 TiB**。吞吐量最高可达 **MySQL 的 5 倍**、**PostgreSQL 的 3 倍**。

## 核心功能（Key Features）

- 数据在 3 个 AZ 中保存 **6 份副本**（同步复制）
- 最多 **15 个只读副本（read replica）**，副本延迟低于 10 ms
- **持续备份（continuous backup）** 到 S3，不影响性能
- **Serverless** 选项，适合间歇性负载
- **Global Database**：跨区域容灾（DR）
- 与 Amazon Redshift 的 **Zero-ETL 集成**

## 架构（Architecture）

```mermaid
flowchart TB
    subgraph Compute
        W[Writer Instance]
        R1[Reader 1]
        R2[Reader 2]
        R3[Reader ...]
    end
    subgraph Storage["Shared Storage Volume (up to 128 TiB)"]
        S1[AZ1: 2 copies]
        S2[AZ2: 2 copies]
        S3[AZ3: 2 copies]
    end
    W --> Storage
    R1 --> Storage
    R2 --> Storage
    R3 --> Storage
```

- **没有备用实例（standby）**（与 RDS Multi-AZ 不同）——只读副本兼作故障转移（failover）目标
- 6 个存储节点位于 **存储层**，不是计算节点
- 一个集群始终只有一个主节点（writer）负责所有写入，它也能处理读请求

## 数据复制（Data Replication） `#important`

- 写入主实例 → **同步复制** 到 3 个 AZ 的 6 个存储节点
- 即使 **所有** 数据库实例都宕机，数据依然安全（存储独立于计算）
- 只读副本与主实例共享 **同一个底层存储卷**

## 只读副本（Read Replicas）

- 最多 **15** 个（RDS Oracle/SQL Server 为 5 个；RDS MySQL/MariaDB/PostgreSQL 现也支持 15 个）
- 新数据对副本 **异步** 可见（有轻微延迟）
- 可部署到 **其他区域（cross-region）**（Aurora MySQL）
- **两个用途：** 读扩展 + 自动故障转移

### 故障转移优先级（Failover Priority） `#exam-tip`

1. **层级编号（tier）最小**（0–15）的优先提升
2. 层级相同 → 选 **实例规格最大** 的
3. 仍然相同 → 在同一层级中任选一个

## 终端节点（Endpoints）

| 终端节点 | 用途 |
|----------|---------|
| **Cluster（Writer）** | 读写 → 主实例（执行 DDL 也连这里） |
| **Reader** | 在各副本间负载均衡的读请求 |
| **Custom** | 路由到部分实例（例如规格/配置不同的实例组） |
| **Instance** | 直连某个指定实例（排障、调优） |

## Aurora Serverless

- 按需 **自动启动/停止**，并按负载扩缩容
- 按活跃使用时间 **按秒计费**
- 适合：**不频繁、间歇性、不可预测** 的负载
- 可在控制台中在标准配置与 Serverless 之间切换

## Aurora Global Database `#important`

| 特性 | 说明 |
|---------|---------|
| **复制** | 跨区域，延迟通常 < 1 秒 |
| **RTO** | 分钟级 |
| **RPO** | 秒级（计划外），**0**（托管的计划内故障转移） |
| **Managed Planned Failover** | 切换前先同步次要集群，RPO = 0 |
| **Unplanned Failover** | 手动执行跨区域故障转移，RPO 为秒级（取决于当时的复制延迟） |

> 注：AWS 现已将 Managed Planned Failover 更名为 **Switchover**（切换），考试题中两种叫法都可能出现。

## 克隆与回溯（Cloning & Backtracking）

### 克隆（Cloning）
- 采用 **写时复制（copy-on-write）** 协议——快速、省空间
- 比手动快照快得多
- **仅限同一区域**，每个源最多 **15 个克隆**（包括基于克隆再建的克隆）
- 非常适合测试/开发环境

### 回溯（Backtracking） `#exam-tip`
- 将数据库集群 **倒回（rewind）** 到某个时间点（分钟级，而非小时级）
- **不会** 创建新集群（与 PITR 或快照恢复不同）
- 仅适用于 **Aurora MySQL**

## 备份与恢复（Backup & Restore）

- **持续、增量** 备份到 S3
- **保留期：** 1–35 天
- **最新可恢复时间（latest restorable time）：** 通常在当前时间前约 5 分钟内
- 备份窗口用于在保留期内生成每日系统备份
- 备份窗口 **不能与每周维护窗口重叠**；备份超出窗口时会继续执行直到完成
- 备份期间不影响性能

## Auto Scaling

- 根据负载自动增减只读副本
- 减少过度预置或预置不足带来的成本
- 无需人工干预

## 集成（Integrations）

| 服务 | 集成方式 |
|---------|-------------|
| **Amazon Redshift** | **Zero-ETL**——事务数据写入后数秒内即可在 Redshift 中查询 |
| **S3** | 持续备份、导出 |
| **CloudWatch** | 监控和告警 |
| **Secrets Manager** | 凭证轮换 |

## 限制（Limitations）

- 支持行级安全（row-level security），但 **没有与 Amazon Cognito 的原生集成** 来做身份验证
- 与 Redshift 的 Zero-ETL 是单向的（Aurora → Redshift）

## 考试要点（Exam Tips） `#exam-tip`

- **3 个 AZ 共 6 份副本**——RDS 各引擎中持久性最高
- **没有备用实例**——副本身兼两职（读 + 故障转移）
- **Backtracking** 分钟级回退且不建新集群（仅 Aurora MySQL）
- **Cloning** 采用写时复制，仅限同一区域
- **Global Database**：托管的计划内故障转移 = **RPO 0**
- **Zero-ETL 到 Redshift** = 对事务数据做近实时分析
- **Serverless** = 按秒计费，自动扩缩容，可缩到零
- 故障转移提升顺序：**最小层级 → 最大规格 → 任选**

## 易错点（Gotchas） `#gotcha`

- Backtracking **仅限 Aurora MySQL**，PostgreSQL 不支持
- Cloning **仅限同一区域**，最多 15 个克隆
- 只读副本共享存储，但 **读取有轻微延迟**（异步可见）
- Aurora **没有** RDS Multi-AZ 那样的备用实例——不要混淆
- Global Database 的计划外故障转移是 **手动** 的，不是自动的

## 相关主题（Related Topics）

- [Amazon RDS](./amazon-rds.md)
- [Amazon Redshift](./amazon-redshift.md)
- [AWS DMS](../migration/aws-dms.md)
- [AWS Secrets Manager](../security/aws-secrets-manager.md)
