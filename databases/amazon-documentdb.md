# Amazon DocumentDB

**Tags:** `#core` `#exam-tip`

全托管、**兼容 MongoDB** 的文档数据库。可以沿用 MongoDB 的驱动、工具和应用代码。基于 **Aurora 式架构**，计算与存储解耦。

## 核心功能（Key Features）

- **兼容 MongoDB**——可从 MongoDB 平滑迁移
- 每个集群最多 **16 个实例**（1 个主实例 + 15 个只读副本）
- 存储按 **10 GB 增量** 自动扩展，最高 **128 TiB**
- 在 3 个 AZ 间 **6 路复制（6-way replication）**（Aurora 存储层）
- 持续备份到 **S3**，支持 PITR（时间点恢复）
- **区域级服务（Regional service）**——集群运行在单个 AWS 区域内

## 架构（Architecture）

```mermaid
flowchart TB
    App[Application] --> CE[Cluster Endpoint<br/>Read-Write]
    App --> RE[Reader Endpoint<br/>Load-Balanced Reads]
    CE --> Primary[Primary Instance]
    RE --> R1[Replica 1]
    RE --> R2[Replica 2]
    RE --> R3[Replica ...]
    subgraph Storage["Cluster Volume (6 copies, 3 AZs)"]
        S1[AZ1] & S2[AZ2] & S3[AZ3]
    end
    Primary --> Storage
    R1 --> Storage
```

| 组件 | 说明 |
|-----------|---------|
| **主实例（Primary Instance）** | 处理所有读写操作 |
| **只读副本（Read Replicas）** | 最多 15 个，只读，可作故障转移目标 |
| **集群卷（Cluster Volume）** | 共享存储，3 个 AZ 共 6 份副本 |
| **Cluster Endpoint** | 路由到主实例（读写） |
| **Reader Endpoint** | 在各副本间负载均衡（只读） |

## 高可用（High Availability）

- **自动故障转移** 到其他 AZ 中的某个副本（最多 15 个）
- 没有副本时 → DocumentDB 会 **自动新建一个实例**
- 调整计算/内存规格几分钟内完成

## 安全（Security）

- **静态加密：** AWS KMS
- **传输加密：** TLS（MongoDB 线路协议）
- **网络隔离：** Amazon VPC
- **访问控制：** 基于 IAM 的身份验证
- 备份、快照和副本在集群内 **同样加密**

## 备份与恢复（Backup & Recovery）

| 功能 | 说明 |
|---------|---------|
| **持续备份** | 自动备份到 S3 |
| **PITR** | 可恢复到保留期内任意一秒（最近可到 5 分钟前） |
| **保留期** | 最长 **35 天** |
| **快照** | 支持手动快照 |

## TTL（Time to Live）

- 在 **日期（Date）类型字段** 上建 TTL 索引（与 MongoDB 用法相同），文档过期后 **自动删除**
- 清理过期数据，让数据库保持精简

> 注：旧资料写的"Unix 纪元秒数""删除不产生写入费用"是 DynamoDB TTL 的特点。DocumentDB 的 TTL 字段是日期类型，删除操作按 I/O 计费。

## 实例类型（Instance Classes）

- 每个实例的内存/计算能力由实例类型决定
- 可随负载变化 **修改**
- 并非所有类型在每个区域都可用

## 考试要点（Exam Tips） `#exam-tip`

- **兼容 MongoDB** = 将 MongoDB 迁移到 AWS 时选它
- **Aurora 式存储** = 3 个 AZ 共 6 份副本，计算存储解耦
- 最多 **15 个只读副本**，支持自动故障转移
- 存储自动扩展，最高 **128 TiB**
- **区域级服务**——跨区域需要额外配置 Global Clusters，不像 DynamoDB Global Tables 那样多活
- PITR 保留期最长 **35 天**
- TTL 字段是 **日期类型**（DynamoDB TTL 才用 Unix 纪元秒数）

## 易错点（Gotchas） `#gotcha`

- 集群本身是 **区域级** 的；跨区域复制需使用 **Global Clusters**（一个主区域可写，次要区域只读）
- 并非所有实例类型在所有区域都可用
- MongoDB 兼容性 **并非 100%**——部分功能可能有差异
- 别和 DynamoDB 混淆：DocumentDB 的 TTL 用 **日期字段**，不是 Unix 纪元秒数

> 注：旧资料写"没有内置跨区域复制"已过时。DocumentDB 自 2021 年起支持 Global Clusters（跨区域复制，用于容灾和就近读取）。

## 相关主题（Related Topics）

- [Amazon DynamoDB](./amazon-dynamodb.md)
- [AWS DMS](../migration/aws-dms.md)
