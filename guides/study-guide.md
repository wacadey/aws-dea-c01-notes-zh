# AWS DEA-C01 考试学习指南

**Tags:** `#exam-tip` `#important`

## 考试概述（Exam Overview）

**AWS Certified Data Engineer - Associate (DEA-C01)**
- **时长：** 130 分钟
- **题型：** 65 道题（50 道计分，15 道不计分）—— 单选题和多选题
- **及格分数：** 720/1000
- **费用：** 150 美元
- **有效期：** 3 年
- **考试方式：** Pearson VUE 考试中心或线上监考

## 考试领域（Exam Domains）

| 领域 | 占比 | 权重 |
|--------|-----------|--------|
| **领域 1：** 数据摄取与转换（Data Ingestion and Transformation） | 34% | 最高 |
| **领域 2：** 数据存储管理（Data Store Management） | 26% | 高 |
| **领域 3：** 数据运维与支持（Data Operations and Support） | 22% | 中 |
| **领域 4：** 数据安全与治理（Data Security and Governance） | 18% | 中 |

## 领域 1：数据摄取与转换（34%）

### 核心主题
- 从批处理（batch）和流式（streaming）数据源摄取数据
- 数据转换与 ETL/ELT 管道
- 数据管道编排（orchestration）
- 数据处理相关的编程概念

### 重点服务
- **AWS Glue** - Serverless ETL、Data Catalog、Crawler、Job Bookmarks、DynamicFrames
- **Amazon Kinesis Data Streams** - 实时流式摄取
- **Amazon Data Firehose** - 近实时投递到 S3/Redshift/OpenSearch
- **Amazon Managed Service for Apache Flink** - 用 SQL/Java 做实时流处理
- **Amazon MSK** - 托管的 Apache Kafka
- **Amazon EMR** - 大规模 Spark/Hadoop/Hive 处理
- **AWS Step Functions** - Serverless 工作流编排
- **Amazon MWAA** - 托管的 Apache Airflow
- **AWS Lambda** - 事件驱动的 Serverless 计算
- **AWS Batch** - 大规模批处理

> 注：Kinesis Data Firehose 已更名为 Amazon Data Firehose，考试题目中两种名称都可能出现。

### 必须掌握的概念
- 用 Glue Job Bookmarks 实现增量加载
- Glue DynamicFrames 与 Spark DataFrames 的区别
- Kinesis Data Streams 的分片（shard）管理与扩缩容
- Firehose 的缓冲（buffering）与投递
- 用 Glue Schema Registry 处理 schema 演进（schema evolution）
- Parquet/ORC 与 CSV/JSON 的格式选择
- S3 数据的分区（partitioning）策略
- Redshift 中的 MERGE 操作
- Glue Crawler 与 Data Catalog 资源策略
- 编排选型：Step Functions vs MWAA vs Glue Workflows

### 常见考题 `#exam-tip`
- "摄取时把 JSON 转成 Parquet？" -> **Amazon Data Firehose**
- "用 SQL 实时处理流数据？" -> **Managed Apache Flink**
- "可自动扩展的 Serverless ETL？" -> **AWS Glue**
- "需要自定义配置的大规模 Spark 处理？" -> **Amazon EMR**
- "编排复杂的多步骤数据管道？" -> **Step Functions 或 MWAA**
- "ETL 作业只处理新增/变更数据？" -> **Glue Job Bookmarks + job.commit()**

## 领域 2：数据存储管理（26%）

### 核心主题
- 数据存储的选型与设计
- 数据建模与 schema 设计
- 数据生命周期管理
- 查询优化

### 重点服务
- **Amazon S3** - 对象存储，数据湖的基础
- **Amazon Redshift** - 数据仓库，列式存储
- **Amazon DynamoDB** - NoSQL 键值/文档数据库
- **Amazon RDS/Aurora** - 托管关系型数据库
- **AWS Lake Formation** - 数据湖治理与访问控制
- **Amazon Athena** - 对 S3 做 Serverless SQL 查询
- **Amazon OpenSearch** - 搜索与日志分析
- **Amazon Redshift Spectrum** - 从 Redshift 查询 S3 数据

### 必须掌握的概念
- S3 存储类别（storage class）与生命周期策略（lifecycle policy）
- S3 版本控制（versioning）、复制（CRR/SRR）、加密
- Redshift 分布方式（distribution style）：KEY、EVEN、ALL、AUTO
- Redshift 排序键（sort key）与压缩编码
- Redshift 从 Kinesis 流式摄取（streaming ingestion）
- DynamoDB 分区键、排序键、GSI、LSI
- DynamoDB 容量模式（Provisioned vs On-Demand）
- Athena 分区、分桶（bucketing）和 Workgroups
- Lake Formation 列级/行级/单元格级安全
- 数据格式：Parquet（应用最广）、ORC（Hive）、Avro（schema 演进）

### 常见考题 `#exam-tip`
- "不加载数据直接查询 S3？" -> **Amazon Athena**
- "需要复杂关联（join）的数据仓库？" -> **Amazon Redshift**
- "个位数毫秒延迟的键值存储？" -> **DynamoDB**
- "全文搜索和日志分析？" -> **OpenSearch**
- "按列管理数据湖权限？" -> **Lake Formation**
- "在 S3 存储类别之间迁移对象？" -> **S3 Lifecycle Policies**
- "Redshift 因数据倾斜（data skew）导致查询慢？" -> **更换分布键（distribution key）**

## 领域 3：数据运维与支持（22%）

### 核心主题
- 管道监控与告警
- 数据质量校验
- 数据管道故障排查
- 性能优化

### 重点服务
- **Amazon CloudWatch** - 指标、日志、告警、仪表板
- **AWS CloudTrail** - API 调用审计
- **AWS CloudFormation** - 基础设施即代码（IaC, Infrastructure as Code）
- **AWS Config** - 资源合规性监控
- **Amazon Managed Grafana** - 运维仪表板
- **CodePipeline/CodeBuild/CodeDeploy** - CI/CD 管道

### 必须掌握的概念
- Glue、Kinesis、Redshift、EMR 的 CloudWatch 指标
- 用 Glue Data Quality 定义校验规则
- Redshift 系统表：STL_ALERT_EVENT_LOG、STL_QUERY、SVV_TABLE_INFO
- EMR 集群监控与自动扩缩容
- Athena Workgroup 的查询限制与成本控制
- 用 CloudFormation 构建可重复部署的基础设施
- 用 Athena 的 EXPLAIN ANALYZE 优化查询

### 常见考题 `#exam-tip`
- "监控 Glue 作业进度？" -> **CloudWatch Logs + Glue 控制台指标**
- "Redshift 查询为什么失败？" -> **STL_ALERT_EVENT_LOG**
- "记录所有 API 调用用于审计？" -> **CloudTrail**
- "管道失败时发告警？" -> **CloudWatch Alarms + SNS**
- "确保资源符合合规要求？" -> **AWS Config rules**

## 领域 4：数据安全与治理（18%）

### 核心主题
- 身份验证与授权
- 数据加密（静态加密和传输中加密）
- 数据隐私与治理
- 网络安全

### 重点服务
- **AWS IAM** - 身份与访问管理
- **AWS KMS** - 加密密钥管理
- **AWS Secrets Manager** - 凭证管理
- **Amazon Macie** - 检测 S3 中的 PII/敏感数据
- **AWS Lake Formation** - 数据湖治理
- **AWS WAF** - Web 应用防火墙

### 必须掌握的概念
- IAM 策略：基于身份（identity-based）vs 基于资源（resource-based）
- S3 加密：SSE-S3、SSE-KMS、SSE-C、客户端加密
- KMS 密钥类型：AWS 托管密钥 vs 客户托管密钥
- Lake Formation 用 LF-Tags 实现基于标签的访问控制
- 用 VPC 终端节点（VPC endpoint）实现私有连接
- 用 Secrets Manager 管理数据库凭证（自动轮换）
- 用 Macie 扫描 S3 中的 PII
- 用 CloudTrail 做审计日志

### 常见考题 `#exam-tip`
- "每个 S3 文件用不同的密钥加密？" -> **SSE-C（客户提供的密钥）**
- "存储并轮换数据库密码？" -> **Secrets Manager**
- "查找 S3 桶中的 PII？" -> **Amazon Macie**
- "对数据湖的列做细粒度访问控制？" -> **Lake Formation**
- "强制通过 HTTPS 访问 S3？" -> **在桶策略中使用 `aws:SecureTransport`**
- "Lambda 需要访问 RDS？" -> **放在同一 VPC + 配置安全组规则**

## 高频考点（High-Frequency Exam Topics） `#important`

### 必须掌握的 Top 20
1. **AWS Glue** - ETL、Data Catalog、Crawler、Bookmarks、DynamicFrames、Schema Registry
2. **Amazon S3** - 存储类别、生命周期、加密、版本控制、复制
3. **Amazon Kinesis** - Data Streams vs Firehose vs Flink（各自何时使用）
4. **Amazon Redshift** - 分布方式、排序键、COPY、UNLOAD、Spectrum、流式摄取
5. **Amazon Athena** - 分区、分桶、Workgroups、CTAS、Spark 集成
6. **AWS Lake Formation** - 列/行级安全、LF-Tags、跨账户共享
7. **Amazon DynamoDB** - 分区键、GSI/LSI、Streams、DAX、容量模式
8. **AWS DMS** - 迁移、CDC、源/目标终端节点
9. **Amazon EMR** - Spark、Hive、集群模式、EMRFS、自动扩缩容
10. **AWS Step Functions** - 工作流编排模式
11. **Amazon MSK** - Kafka 主题（topic）、分区、消费者组（consumer group）
12. **S3 加密** - SSE-S3 vs SSE-KMS vs SSE-C vs 客户端加密
13. **IAM** - 策略、角色、跨账户访问
14. **CloudWatch** - 用于管道监控的指标、日志、告警
15. **数据格式** - Parquet vs ORC vs Avro vs JSON
16. **分区** - S3 分区、Athena Partition Projection、Hive 风格分区
17. **Amazon MWAA** - Airflow DAG、Operator、Sensor
18. **AWS DataSync** - 文件/对象传输（数据库迁移则用 DMS）
19. **Snow Family** - 离线数据传输（Snowcone、Snowball、Snowmobile）
20. **KMS** - 静态加密、密钥管理

> 注：Snowmobile 已于 2024 年停止提供，Snowcone 自 2024 年 11 月起停止销售，目前 Snow Family 以 Snowball Edge 为主。

### 常见陷阱（Common Traps） `#gotcha`
- **DMS 不迁移空表** —— 只迁移有数据的表
- **Glue Job Bookmarks 需要调用 job.commit()** —— 不调用的话书签不会更新
- **Firehose 不是实时的** —— 是近实时（缓冲间隔可配置为 0–900 秒，默认按 300 秒 / 5 MB 缓冲）
- **S3 复制只对新对象生效** —— 已有对象不会被复制（需要用 S3 Batch Replication）
- **Athena 慢 = 小文件太多或分区太多** —— 使用 Partition Projection
- **Redshift 事件通知针对的是集群事件** —— 不是数据变更事件
- **DMS 复制实例应与目标在同一 VPC/AZ** —— 网络位置很重要
- **QuickSight 访问 VPC 内的私有数据** —— 需要 Enterprise 版的 VPC 连接（VPC connection）
- **KCL 用 DynamoDB 保存检查点（checkpoint）** —— 每个 KCL 应用一张表
- **Glue for Ray** —— 专门用于大规模 Python/AI 工作负载
- **S3 Batch Operations** —— 对已有对象做大规模批量操作
- **CodeDeploy 不适用于 EMR** —— 使用 EMR 专用的部署方式

> 注：旧资料写的是"Firehose 最小缓冲 60 秒"和"QuickSight 不支持 VPC 连接"，均已过时：Firehose 自 2023 年底起支持 0 秒缓冲（zero buffering），QuickSight Enterprise 版支持 VPC 连接。

## 学习策略（Study Strategy）

### 第 1-2 周：数据摄取（重点领域 1）
- 深入学习 AWS Glue（ETL、Data Catalog、Crawler、DynamicFrames）
- Kinesis 生态（Data Streams、Firehose、Flink）
- Amazon MSK 与流处理模式
- Lambda 与事件驱动架构

### 第 3-4 周：数据存储（重点领域 2）
- Amazon S3（存储类别、加密、生命周期、性能）
- Amazon Redshift（架构、调优、Spectrum）
- DynamoDB（数据建模、索引、Streams）
- Athena（在 S3 上跑 SQL、优化）
- Lake Formation（治理）

### 第 5-6 周：运维与安全（领域 3-4）
- 各服务的 CloudWatch 监控
- CloudTrail 审计
- IAM 策略与角色
- KMS 加密模式
- VPC 与网络安全
- 用 CodePipeline 做 CI/CD

### 第 7 周：迁移与集成
- DMS（数据库迁移、CDC）
- DataSync、Snow Family、Transfer Family
- EMR 集群管理
- Step Functions 与 MWAA 编排

### 第 8 周：练习与复习
- 做模拟题（目标 85% 以上）
- 复习速查表
- 复习标记过的/薄弱的主题
- 对不清楚的概念做动手实验
- 重点练服务选型题

## 动手实验（必做！） `#hands-on`

### 必做实验
1. **AWS Glue** - 创建 Crawler、运行 ETL 作业、使用 Data Catalog
2. **Amazon Athena** - 建表、查询分区后的 S3 数据、CTAS
3. **Amazon Redshift** - COPY 数据、建表、跑查询、查看 STL 系统表
4. **Kinesis Data Streams** - 创建数据流，生产/消费记录
5. **Amazon Data Firehose** - 带转换地把数据投递到 S3
6. **Amazon S3** - 生命周期策略、版本控制、加密、复制
7. **AWS Lake Formation** - 搭建数据湖，配置列级权限
8. **DynamoDB** - 建表、GSI/LSI、启用 Streams
9. **AWS DMS** - 用 CDC 迁移数据库
10. **Step Functions** - 为数据管道构建状态机（state machine）

### AWS Free Tier 可用的服务
- S3（12 个月内 5GB 存储）
- DynamoDB（25GB 存储、25 WCU/RCU，永久免费）
- Lambda（每月 100 万次请求，永久免费）
- Glue（Data Catalog 中 100 万个对象，12 个月）
- Athena（部分账户每月前 1TB 扫描量）
- CloudWatch（10 个自定义指标、10 个告警）

> 注：自 2025 年 7 月 15 日起，新注册账户的 Free Tier 改为额度（credits）制，上面"12 个月免费"类项目不再适用于新账户；"永久免费"项目仍保留。

## 考试当天技巧（Exam Day Tips）

### 时间管理
- 130 分钟 / 65 道题 = 每题 2 分钟
- 难题先标记，稍后再回来做
- 任何一道题都不要花超过 3 分钟

### 答题策略
- 先排除明显错误的选项
- 抓关键词："cost-effective（成本最优）" -> S3 生命周期、Spot 实例
- "Real-time（实时）" -> Kinesis Data Streams、Flink（**不是** Firehose）
- "Near real-time（近实时）" -> Amazon Data Firehose
- "Serverless ETL" -> Glue
- "大规模 Spark" -> EMR
- "数据湖治理" -> Lake Formation
- 仔细读题：注意 "NOT" 和 "EXCEPT" 类题目

### 常见题型
- "……应该用哪个服务？" -> 服务选型
- "如何优化……的成本？" -> 存储类别、Spot、Serverless
- "数据管道慢是因为……？" -> 分区、格式、数据倾斜
- "如何保护数据……？" -> 加密、IAM、Lake Formation、VPC
- "如何迁移……？" -> DMS、DataSync、Snow Family
- "实时还是批处理……？" -> Kinesis vs Glue/EMR

## 最终检查清单（Final Checklist）

考前一周：
- [ ] 复习每个领域文件夹里的所有笔记
- [ ] 仔细复习速查表
- [ ] 重做模拟题（目标 85% 以上）
- [ ] 复习标记过的/薄弱的主题
- [ ] 对不清楚的概念做动手实验
- [ ] 通读常见考试场景
- [ ] 考前一晚睡个好觉！

## 更多资源（Additional Resources）

### AWS 官方
- [DEA-C01 Exam Guide](https://docs.aws.amazon.com/aws-certification/latest/examguides/data-engineer-associate-01.html)
- [AWS Skill Builder - Official Practice Questions](https://explore.skillbuilder.aws/learn/course/external/view/elearning/16985/)
- [AWS Data Engineer Certification Page](https://aws.amazon.com/certification/certified-data-engineer-associate/)

### 课程
- [Stephane Maarek & Frank Kane - AWS Data Engineer Associate (Udemy)](https://www.udemy.com/course/aws-data-engineer/)

### 模拟题
- [Tutorials Dojo - DEA-C01 Practice Exams](https://tutorialsdojo.com/courses/aws-certified-data-engineer-associate-dea-c01-practice-exams/)
- [Tutorials Dojo - Study Guide eBook (300+ pages)](https://portal.tutorialsdojo.com/product/study-guide-ebook-aws-certified-data-engineer-associate-dea-c01/)

### 速查表
- [MyDataEngineering.com - DEA Cheat Sheet](https://mydataengineering.com/posts/AWSDataEngineerCert/)

祝 AWS DEA 认证考试顺利！
