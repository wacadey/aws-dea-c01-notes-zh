# AWS Certified Data Engineer - Associate（DEA-C01）中文笔记

> 面向 **AWS Certified Data Engineer - Associate（DEA-C01）** 考试的中文备考笔记。正文为中文，AWS 服务名和专业术语保留英文，方便和考题、控制台、官方文档对照。

本仓库译自并整理自 [rayyan21d/aws-data-engineer-associate-dea-c01-notes](https://github.com/rayyan21d/aws-data-engineer-associate-dea-c01-notes)（MIT License），感谢原作者。整理内容：
- 全部笔记翻译为中文，术语采用"中文（English）"写法
- 删除原仓库中重复的旧版目录，把旧版里独有的考点合并进对应笔记
- 修正部分已过时的内容（以 `> 注：` 标出），修复失效的交叉链接
- 按考试领域重新编排学习顺序

## 快速开始

1. 先读 [学习指南](./guides/study-guide.md)：考试概览和学习计划
2. 收藏 [速查表](./guides/cheat-sheet.md)：服务选型速查
3. 按下面的 [考试领域](#按考试领域学习) 顺序逐个学习服务笔记
4. 考前看 [考前速记](./guides/extras.md)

## 考试概览

| 考试领域 | 占比 | 重点服务 |
|----------|------|----------|
| **领域 1：数据摄取与转换**（Data Ingestion and Transformation） | 34% | Glue、Kinesis、EMR、MSK、Flink、Step Functions、MWAA |
| **领域 2：数据存储管理**（Data Store Management） | 26% | S3、Redshift、DynamoDB、RDS/Aurora、Athena、Lake Formation |
| **领域 3：数据运维与支持**（Data Operations and Support） | 22% | CloudWatch、CloudTrail、EventBridge、DMS、CI/CD、IaC |
| **领域 4：数据安全与治理**（Data Security and Governance） | 18% | IAM、KMS、VPC、Lake Formation、Macie、Secrets Manager |

## 按考试领域学习

⭐ = 高频考点，优先掌握。

### 领域 1：数据摄取与转换（34%）

**ETL 与批处理**
- ⭐ [AWS Glue](./analytics/aws-glue.md) - Serverless ETL、Data Catalog、Crawler、Job Bookmarks
- ⭐ [Amazon EMR](./analytics/amazon-emr.md) - 托管 Spark/Hadoop 集群
- [AWS Lambda](./compute/aws-lambda.md) - Serverless 计算、事件驱动处理
- [AWS Batch](./compute/aws-batch.md) - 托管批处理

**流式数据**
- ⭐ [Amazon Kinesis Data Streams](./analytics/amazon-kinesis-streams.md) - 实时数据流
- ⭐ [Amazon Data Firehose](./analytics/amazon-kinesis-firehose.md) - 近实时投递到 S3/Redshift/OpenSearch
- [Amazon Managed Service for Apache Flink](./analytics/amazon-managed-flink.md) - 实时流处理
- [Amazon MSK](./analytics/amazon-msk.md) - 托管 Apache Kafka

**编排与集成**
- ⭐ [AWS Step Functions](./integration/aws-step-functions.md) - Serverless 工作流编排
- ⭐ [Amazon MWAA](./integration/amazon-mwaa.md) - 托管 Apache Airflow
- [Amazon EventBridge](./integration/amazon-eventbridge.md) - 事件总线、定时调度
- [Amazon AppFlow](./integration/amazon-appflow.md) - SaaS 数据集成
- [Amazon SQS](./integration/amazon-sqs.md) - 消息队列
- [Amazon SNS](./integration/amazon-sns.md) - 发布/订阅消息
- [Amazon API Gateway](./integration/amazon-api-gateway.md) - 托管 API 服务
- [AWS Data Exchange](./integration/aws-data-exchange.md) - 第三方数据市场

**数据迁移与传输**
- ⭐ [AWS DMS](./migration/aws-dms.md) - 数据库迁移、CDC
- [AWS DataSync](./migration/aws-datasync.md) - 在线数据传输
- [AWS Snow Family](./migration/aws-snow-family.md) - 离线物理设备传输
- [AWS Transfer Family](./migration/aws-transfer-family.md) - 托管 SFTP/FTPS
- [AWS Application Discovery Service](./migration/aws-application-discovery.md) - 迁移规划
- [AWS Application Migration Service](./migration/aws-application-migration.md) - 直接迁移（lift-and-shift）

### 领域 2：数据存储管理（26%）

**数据湖与查询**
- ⭐ [Amazon S3](./storage/amazon-s3.md) - 对象存储，数据湖基础
- ⭐ [Amazon Athena](./analytics/amazon-athena.md) - 在 S3 上做 Serverless SQL 查询
- ⭐ [AWS Lake Formation](./analytics/aws-lake-formation.md) - 数据湖治理与细粒度权限

**数据库与数据仓库**
- ⭐ [Amazon Redshift](./databases/amazon-redshift.md) - PB 级数据仓库
- ⭐ [Amazon DynamoDB](./databases/amazon-dynamodb.md) - 托管 NoSQL 键值数据库
- [Amazon RDS](./databases/amazon-rds.md) - 托管关系型数据库
- [Amazon Aurora](./databases/amazon-aurora.md) - 高性能 MySQL/PostgreSQL 兼容数据库
- [Amazon DocumentDB](./databases/amazon-documentdb.md) - MongoDB 兼容文档数据库
- [Amazon Keyspaces](./databases/amazon-keyspaces.md) - 托管 Apache Cassandra
- [Amazon MemoryDB](./databases/amazon-memorydb.md) - Redis 兼容内存数据库
- [Amazon Neptune](./databases/amazon-neptune.md) - 图数据库

**分析与可视化**
- [Amazon OpenSearch Service](./analytics/amazon-opensearch.md) - 搜索与日志分析
- [Amazon QuickSight](./analytics/amazon-quicksight.md) - BI 仪表盘

**其他存储**
- [Amazon EBS](./storage/amazon-ebs.md) - EC2 块存储
- [Amazon EFS](./storage/amazon-efs.md) - 托管 NFS 文件系统
- [AWS Backup](./storage/aws-backup.md) - 集中式备份

### 领域 3：数据运维与支持（22%）

**监控与审计**
- ⭐ [Amazon CloudWatch](./management/amazon-cloudwatch.md) - 监控与可观测性
- ⭐ [AWS CloudTrail](./management/aws-cloudtrail.md) - API 调用审计
- [AWS Config](./management/aws-config.md) - 资源配置跟踪与合规
- [Amazon Managed Grafana](./management/amazon-grafana.md) - 托管 Grafana 仪表盘

**基础设施即代码与 CI/CD**
- [AWS CloudFormation](./management/aws-cloudformation.md) - 基础设施即代码（IaC）
- [AWS SAM](./compute/aws-sam.md) - Serverless 应用模型
- [AWS 开发者工具](./developer-tools/aws-developer-tools.md) - CLI、CDK、Cloud9
- [AWS Code 系列服务](./developer-tools/aws-code-services.md) - CodePipeline、CodeBuild、CodeDeploy、CodeCommit

**运维管理与其他**
- [AWS Systems Manager](./management/aws-systems-manager.md) - Parameter Store 与运维管理
- [AWS 成本管理](./management/aws-cost-management.md) - Budgets、Cost Explorer
- [AWS Well-Architected](./management/aws-well-architected.md) - 架构评审
- [Amazon SageMaker](./management/amazon-sagemaker.md) - 机器学习服务
- 计算与容器：[Amazon EC2](./compute/amazon-ec2.md)、[Amazon ECR](./compute/amazon-ecr.md)、[Amazon ECS](./compute/amazon-ecs.md)、[Amazon EKS](./compute/amazon-eks.md)

### 领域 4：数据安全与治理（18%）

- ⭐ [AWS IAM](./security/aws-iam.md) - 身份与访问管理
- ⭐ [AWS KMS](./security/aws-kms.md) - 密钥管理与加密
- [AWS Secrets Manager](./security/aws-secrets-manager.md) - 密钥/凭证存储与轮换
- [Amazon Macie](./security/amazon-macie.md) - 在 S3 中发现 PII 敏感数据
- [AWS WAF 与 Shield](./security/aws-waf-shield.md) - Web 防火墙与 DDoS 防护
- 网络：[Amazon VPC](./networking/vpc.md)、[AWS PrivateLink](./networking/aws-privatelink.md)、[AWS Direct Connect](./networking/aws-direct-connect.md)、[Amazon Route 53](./networking/amazon-route53.md)
- 数据湖权限见领域 2 的 [AWS Lake Formation](./analytics/aws-lake-formation.md)

### 学习资料

- [学习指南](./guides/study-guide.md) - **从这里开始**：考试策略与学习计划
- [速查表](./guides/cheat-sheet.md) - 服务选型与对比速查
- [考前速记](./guides/extras.md) - 考前快速回顾与助记
- [笔记模板](./guides/TEMPLATE.md) - 新增笔记时使用

## 标签说明

全文可搜索以下标签：

| 标签 | 含义 |
|------|------|
| `#core` | 核心考点（必须掌握） |
| `#exam-tip` | 考试技巧/常考点 |
| `#gotcha` | 易错点 |
| `#important` | 高优先级 |
| `#hands-on` | 建议动手练习 |

笔记中的代码块用于帮助理解服务用法和参数，不需要背语法。

## 目录结构

```
aws-dea-c01-notes-zh/
├── analytics/        # 分析：ETL、流处理、查询、BI（10）
├── databases/        # 数据库与数据仓库（8）
├── storage/          # 对象、块、文件存储（4）
├── compute/          # 计算与容器（7）
├── integration/      # 消息、编排、集成（8）
├── migration/        # 迁移与数据传输（6）
├── networking/       # 网络与连接（4）
├── security/         # 身份、加密与防护（5）
├── management/       # 监控、治理、IaC、成本（9）
├── developer-tools/  # 开发者工具与 CI/CD（2）
└── guides/           # 学习指南、速查表、考前速记、模板（4）
```

## 外部资源

- [DEA-C01 官方考试页面](https://aws.amazon.com/certification/certified-data-engineer-associate/)
- [AWS 官方文档](https://docs.aws.amazon.com/)
- [AWS Skill Builder](https://skillbuilder.aws/) - 官方练习题

## 许可

原笔记以 MIT License 发布，本中文整理版沿用 MIT License。
