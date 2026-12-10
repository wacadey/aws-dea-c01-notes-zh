# Amazon DynamoDB

**Tags:** `#core` `#exam-tip`

全托管、**Serverless 的 NoSQL** 数据库，在任意规模下都能提供 **个位数毫秒级（single-digit millisecond）** 延迟。支持 **键值（key-value）** 和 **文档（document）** 两种数据模型。可与 Lambda、S3、CloudWatch、IAM 和 Auto Scaling 集成。

## 核心功能（Key Features）

- **Serverless**：无需管理服务器
- 两种容量模式：**On-Demand** 或 **Provisioned**
- **Global Tables**：多区域、多活（multi-active）复制
- **DynamoDB Streams**：变更数据捕获（CDC, Change Data Capture）
- **DAX**（DynamoDB Accelerator）：微秒级读取
- 支持 **PartiQL**（兼容 SQL 的查询语法）
- **TTL**：数据项（item）自动过期删除

## 容量模式（Capacity Modes） `#important`

| 模式 | 适用场景 | 计费方式 |
|------|----------|----------|
| **On-Demand** | 流量不可预测、波动大 | 按请求付费 |
| **Provisioned** | 流量稳定、可预测 | 按 RCU/WCU 付费 |

### 容量单位计算（Capacity Unit Calculations） `#exam-tip`

| 单位 | 容量 |
|------|------|
| **1 RCU** | 每秒 1 次强一致性读（最大 4 KB），**或** 每秒 2 次最终一致性读 |
| **1 WCU** | 每秒 1 次写入（最大 1 KB） |

**计算示例：**
- 每秒 9 次强一致性读 × 4 KB = **9 RCUs**
- 每秒 16 次最终一致性读 × 12 KB = 16 × (12/4) / 2 = **24 RCUs**
- 每秒 10 次写入 × 2 KB = **20 WCUs**
- 每秒 6 次写入 × 4.5 KB（向上取整为 5 KB）= **30 WCUs**
- 控制台自带 **Capacity Calculator**，可按需求估算 RCU/WCU

## 主键与索引（Primary Keys & Indexes）

### 主键类型
- **简单主键（Simple）**：只有分区键（Partition Key）
- **复合主键（Composite）**：分区键（Partition Key）+ 排序键（Sort Key）

### 二级索引（Secondary Indexes）

| 特性 | GSI（Global，全局） | LSI（Local，本地） |
|------|-------------|-------------|
| **分区键** | 与基表不同 | 与基表相同 |
| **排序键** | 与基表不同 | 与基表不同 |
| **创建时机** | 随时可建 | **只能在建表时创建** |
| **容量** | 独立的 RCU/WCU | 与基表共享容量 |
| **每表上限** | 20 | 5 |

- GSI 支持按非主键属性查询，**可添加到已有表**
- LSI 可投影（project）额外的非键属性，提高查询效率

## 数据分布与热分区（Hot Partitions） `#gotcha`

- 数据按 **分区键（Partition Key）** 分布到各个分区
- 流量集中在少数分区键上时，就会出现 **热分区**
- 使用 **高基数（high-cardinality）的键** 让负载均匀分布
- 因果链：键设计不当 → 限流（throttling） → 报 `ProvisionedThroughputExceededException`

## Auto Scaling

- 根据使用率指标自动调整 RCU/WCU
- **不是即时生效**：流量激增到扩容完成之间有延迟
- **可预测的流量高峰**（如促销活动）：使用 **Application Auto Scaling 的定时操作（scheduled actions）**

## DAX（DynamoDB Accelerator） `#important`

- **内存缓存（in-memory cache）**：微秒级读取延迟
- **Item Cache**：按主键缓存（对应 GetItem）
- **Query Cache**：缓存 Query/Scan 的结果集
- 由多个节点组成集群（一个主节点 + 多个只读副本）
- DAX 出现限流 → **增加节点** 或加入重试逻辑

```mermaid
flowchart LR
    App[Application] --> DAX[DAX Cluster]
    DAX -->|cache miss| DDB[DynamoDB Table]
    DAX -->|cache hit| App
```

## Global Tables `#important`

- **多区域、多活（multi-region, multi-active）** 复制
- 冲突处理规则：**最后写入者胜出（last-writer-wins）**
- 用 CloudWatch 的 `ReplicationLatency` 指标监控复制延迟（单位毫秒，按每对源区域/目标区域上报，指标保存在源区域）
- **TTL**：在一个区域配置后会自动复制到其他区域；TTL 删除在源表 **不消耗** WCU，但在复制目标表 **会消耗** WCU
- 每个 Global Table 副本都有自己的 **DynamoDB Stream**，包含所有区域的写入（含复制过来的写入）
- 只想处理本区域写入：给每个数据项加自定义的 Region 属性，再用 **Lambda 事件过滤（event filter）** 只处理本区域的写入

> 注：2025 年起 Global Tables 还支持 **多区域强一致性（MRSC）** 模式；last-writer-wins 适用于默认的多区域最终一致性（MREC）模式。

## DynamoDB Streams

- 数据项级别变更（新增、更新、删除）的 **有序数据流**
- 每条记录 = 一次单个数据项的修改，包含被修改项的主键属性，带有 **序列号（sequence number）**
- 可在建表时开启，也可对 **已有表** 开启/关闭或修改设置
- 记录按 **分片（shard）** 组织（自动管理）
- 记录保留 **24 小时**
- 可触发 **AWS Lambda** 函数做实时处理
- **异步**：不影响表的性能
- 使用独立的 **DynamoDB Streams 终端节点（endpoint）**（与表的终端节点不同）

## 读一致性（Read Consistency）

| 类型 | 行为 | 消耗 |
|------|------|------|
| **强一致性（Strongly Consistent）** | 能读到之前所有的写入 | 每 4 KB 消耗 1 RCU |
| **最终一致性（Eventually Consistent）** | 可能读不到最近的写入 | 每 4 KB 消耗 0.5 RCU |

## 考试要点（Exam Tips） `#exam-tip`

- **RCU/WCU 计算** 经常考，必须掌握公式
- 流量波动选 **On-Demand**，流量可预测选 **Provisioned**
- **DAX** = 微秒级读取（不是 ElastiCache，ElastiCache 用于 RDS 等场景）
- **Global Tables** = 多区域双活（active-active），last-writer-wins
- **Streams** = 保留 24 小时，可触发 Lambda，同一数据项的变更有序
- **GSI** = 灵活，随时可建；**LSI** = 只能建表时创建，共享容量
- **热分区** → 使用高基数的分区键
- 可预测的流量高峰用 **定时扩缩容（scheduled scaling）**（单靠 Auto Scaling 不够）
- **PartiQL** 提供类 SQL 语法来操作 DynamoDB

## 易错点（Gotchas） `#gotcha`

- **LSI 必须在建表时定义**，之后无法添加
- Auto Scaling 有 **延迟**，不适合突发的大规模流量激增
- DAX **只能用于 DynamoDB**（不是通用缓存）
- Streams 记录 **24 小时** 后过期
- Global Tables 使用 **last-writer-wins**，不能自定义冲突处理
- TTL 删除在源表免费，但在 Global Table 的复制目标上 **会消耗 WCU**
- 最终一致性读可能返回 **过期数据（stale data）**

## 相关主题（Related Topics）

- [Amazon S3](../storage/amazon-s3.md)
- [AWS Lambda](../compute/aws-lambda.md)
- [Amazon Kinesis Data Streams](../analytics/amazon-kinesis-streams.md)
- [AWS DMS](../migration/aws-dms.md)
