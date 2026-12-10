# Amazon Neptune

**Tags:** `#core` `#exam-tip`

全托管 **图数据库（graph database）**，专为以 **毫秒级延迟** 存储和查询 **数十亿条关系** 而优化。支持 **属性图（property graph）**（Gremlin/openCypher）和 **RDF**（SPARQL）两种模型。

## 核心功能（Key Features）

- **专用图引擎**——为关联数据优化
- 可处理 **数十亿条关系**，查询亚秒级返回
- **Multi-AZ** 复制，自动故障转移
- 最多 **15 个只读副本**
- 持续备份到 **S3**，支持 PITR
- 支持 **Gremlin**、**openCypher** 和 **SPARQL** 查询语言

## 架构（Architecture）

| 组件 | 说明 |
|-----------|---------|
| **存储** | 3 个 AZ 共 6 份副本（Aurora 式） |
| **只读副本** | 最多 15 个，读请求负载均衡 |
| **备份** | 持续备份到 S3，支持 PITR |
| **扩展** | 存储自动扩展；加副本提升读吞吐 |

## 查询语言（Query Languages）

| 语言 | 图模型 | 适用场景 |
|----------|------------|----------|
| **Gremlin** | Property Graph | 基于遍历（traversal）的查询 |
| **openCypher** | Property Graph | 声明式模式匹配 |
| **SPARQL** | RDF（Resource Description Framework） | 语义网、关联数据 |

## 使用场景（Use Cases） `#important`

| 场景 | 为什么选 Neptune |
|----------|-----------|
| **推荐引擎** | 分析用户/商品之间的关联数据，做个性化推荐 |
| **欺诈检测** | 实时发现隐藏关系和异常模式 |
| **知识图谱** | 为搜索和发现建模复杂的实体关系 |
| **社交网络** | 支撑社交动态、好友关系、互动图 |
| **网络安全** | 绘制和分析网络拓扑与访问模式 |
| **药物研发** | 建模分子相互作用和生物通路 |

## 安全（Security）

- **静态加密：** AWS KMS
- **传输加密：** HTTPS/TLS
- **网络隔离：** Amazon VPC
- **访问控制：** IAM 身份验证
- **细粒度访问：** 针对 Neptune 资源的 IAM 策略

## 高可用（High Availability）

- **Multi-AZ** 自动复制
- **自动故障转移** 到只读副本
- **持续备份** 到 S3
- **时间点恢复（PITR）**：可恢复到保留期内任意一秒

## 考试要点（Exam Tips） `#exam-tip`

- **图数据库** = 题目提到关系、连接、模式时就想到它
- **欺诈检测、推荐、社交网络、知识图谱** → Neptune
- 支持 **Gremlin + openCypher**（属性图）和 **SPARQL**（RDF）
- **Aurora 式存储**——3 个 AZ 共 6 份副本，持续备份
- 最多 **15 个只读副本**
- **不适合通用 NoSQL**——键值/文档用 DynamoDB
- **不适合文档存储**——MongoDB 负载用 DocumentDB

## 易错点（Gotchas） `#gotcha`

- **不是通用数据库**——专门用于图负载
- 选 Gremlin/openCypher 还是 SPARQL 取决于 **数据模型**（属性图 vs RDF）
- 有 **Neptune Serverless** 选项，可按负载自动扩缩容
- 跨区域需使用 **Neptune Global Database**（一个主区域可写，次要区域只读）
- 不要和 **DocumentDB**（文档数据库）或 **DynamoDB**（键值）混淆

> 注：旧资料"Neptune 没有 Serverless 选项""没有内置全球复制"已过时。Neptune Serverless 于 2022 年 GA，Neptune Global Database 也于 2022 年推出。

## 相关主题（Related Topics）

- [Amazon DynamoDB](./amazon-dynamodb.md)
- [Amazon DocumentDB](./amazon-documentdb.md)
