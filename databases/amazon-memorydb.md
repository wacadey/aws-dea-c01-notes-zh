# Amazon MemoryDB

**Tags:** `#core` `#exam-tip`

全托管、**兼容 Redis**、具备 **持久性（durability）** 的 **内存数据库（in-memory database）**。**读取亚毫秒级（sub-millisecond）**，**写入个位数毫秒级**。与 ElastiCache 不同，MemoryDB 提供 **数据持久化**，可作为主数据库使用。

> 注：该服务原名 Amazon MemoryDB for Redis，2024 年起更名为 Amazon MemoryDB，同时支持 Valkey 和 Redis OSS 引擎。

## 核心功能（Key Features）

- **兼容 Redis**——可沿用现有 Redis 代码、客户端和命令
- **亚毫秒级** 读取延迟，个位数毫秒级写入
- **持久**——在 3 个 AZ 间 6 路复制 + 持续备份到 S3
- 可作 **主数据库**（不只是缓存）——数据持久存储
- **全托管**——自动扩展、打补丁、备份

## MemoryDB 与 ElastiCache 对比（MemoryDB vs ElastiCache） `#exam-tip`

| 特性 | MemoryDB | ElastiCache Redis |
|---------|----------|-------------------|
| **主要用途** | 持久化内存 **数据库** | 放在数据库前面的 **缓存** 层 |
| **持久性** | 有——6 路复制 + S3 备份 | 有限——重启可能丢数据 |
| **数据持久化** | 有——可作主数据库 | 无——临时缓存 |
| **延迟** | 读亚毫秒级，写个位数毫秒级 | 读写均为亚毫秒级 |
| **Multi-AZ** | 支持（3 个 AZ） | 支持 |

## 架构（Architecture）

- 由节点组成 **集群**：每个分片（shard）有 1 个主节点 + 若干只读副本
- 在 3 个 AZ 间 **6 路复制**，实现容错
- **持续备份** 到 S3 以保证持久性
- 数据可以在 **节点故障、重启乃至整个集群丢失** 后恢复

## 使用场景（Use Cases）

| 场景 | 为什么选 MemoryDB |
|----------|-------------|
| **会话存储（Session stores）** | 访问快，用户会话数据又能持久保存 |
| **游戏排行榜** | 实时更新分数，亚毫秒级读取 |
| **地理空间服务** | 高效存取地理空间数据（导航、配送追踪、地图） |
| **实时分析** | 对流式数据近乎即时访问 |
| **带持久性的缓存** | 重启后数据不丢失的缓存 |

## 安全（Security）

- **静态加密：** AWS KMS
- **传输加密：** TLS
- **网络隔离：** Amazon VPC
- **访问控制：** IAM、Redis ACL

## 计费（Pricing）

- **按用量付费**——按节点类型、节点数量和存储数据量计费
- 无前期承诺
- 全托管，运维开销低

## 考试要点（Exam Tips） `#exam-tip`

- **MemoryDB = 持久化内存数据库**（主数据库，不只是缓存）
- **ElastiCache = 临时缓存**，放在其他数据库（RDS、DynamoDB）前面
- 需要 **Redis + 持久性 + 主数据库** 时选 MemoryDB
- 需要 **读缓存** 来减轻数据库负载时选 ElastiCache
- 3 个 AZ 间 **6 路复制** 实现容错
- **兼容 Redis**——迁移 Redis 无需改代码
- 亚毫秒级延迟，适合读多的实时应用

## 易错点（Gotchas） `#gotcha`

- **不是缓存的替代品**——它是完整的数据库（比 ElastiCache 贵）
- 不要和 **ElastiCache** 混淆——使用场景不同
- Redis 兼容性并非 100%——部分命令可能有差异
- 不是 Serverless——需要自己选择 **节点类型和数量**

## 相关主题（Related Topics）

- [Amazon DynamoDB](./amazon-dynamodb.md)
- [Amazon RDS](./amazon-rds.md)
