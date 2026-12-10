# Amazon S3

**Tags:** `#core` `#exam-tip` `#important`

全托管的 **对象存储（object storage）**，提供 11 个 9 的持久性（durability）、无限扩展能力，并与 AWS 的分析、计算和机器学习服务深度集成。几乎所有数据工程管道的核心。

## 对象结构（Object Structure）

- **Key**：对象名（包含前缀的完整路径）
- **Value**：对象内容（单个对象最大 **50 TB**）

> 注：2025 年 12 月起 S3 单对象上限由 5 TB 提高到 50 TB；单次 GET 仍限 5 TB，更大的对象用范围（range）或分段 GET 读取。旧题里出现的"5 TB"指的是旧上限。
- **Version ID**：开启版本控制后，每个版本有唯一 ID；同一存储桶内 Key + Version ID 唯一确定一个对象
- **Metadata**：名称-值对（静态时 **不加密**）
- **Subresources**：ACL、存储类别信息等
- **一致性**：所有 GET、PUT、LIST 以及修改标签/ACL/元数据的操作都是 **强一致性（strongly consistent）**，写后即可读到，LIST 结果准确反映桶内内容

## 存储类别（Storage Classes） `#exam-tip`

| 类别 | 访问模式 | 最短存储期 | 取回 | AZ 数 | 说明 |
|---|---|---|---|---|---|
| **S3 Standard** | 频繁访问 | 无 | 即时 | ≥3 | 默认类别，成本最高 |
| **S3 Intelligent-Tiering** | 访问模式不可预测 | 无 | 即时 | ≥3 | 自动在层级间移动；按对象收监控费 |
| **S3 Standard-IA** | 不频繁访问 | 30 天 | 即时 + 取回费 | ≥3 | 存储成本更低 |
| **S3 One Zone-IA** | 不频繁访问、可重建的数据 | 30 天 | 即时 + 取回费 | 1 | 比 Standard-IA 便宜 20% |
| **Glacier Instant Retrieval** | 每季度访问一次 | 90 天 | 毫秒级 | ≥3 | 可即时访问的归档 |
| **Glacier Flexible Retrieval** | 很少访问 | 90 天 | 1-5 分钟 / 3-5 小时 / 5-12 小时 | ≥3 | 对应 Expedited / Standard / Bulk |
| **Glacier Deep Archive** | 极少访问（每年 1-2 次） | 180 天 | 12 小时 / 48 小时 | ≥3 | 成本最低 |

> 注：S3 Intelligent-Tiering 自 2021 年 9 月起已取消 30 天最短存储期；小于 128 KB 的对象不收监控费，也不会自动分层。

- **Glacier Flexible Retrieval** 即原来的 **S3 Glacier**
- Deep Archive 取回方式：Standard（12 小时）、Bulk（48 小时）

```mermaid
flowchart LR
    A[S3 Standard] -->|30 days| B[Standard-IA]
    A -->|30 days| C[One Zone-IA]
    A -->|30 days| D[Intelligent-Tiering]
    B -->|90 days| E[Glacier Flexible]
    C -->|90 days| E
    E -->|180 days| F[Glacier Deep Archive]
    A -->|90 days| G[Glacier Instant]
    style F fill:#1a5276,color:#fff
```

### S3 Analytics

- 分析访问模式 → 给出 **Standard → Standard-IA** 的转换建议
- **不适用于** One Zone-IA 或 Glacier

## 生命周期管理（Lifecycle Management） `#exam-tip`

- **转换规则（Transition rules）**：N 天后把对象移到更便宜的存储类别
- **过期规则（Expiration rules）**：N 天后自动删除对象
- 可按 **前缀（prefix）** 或 **标签（tag）** 配置
- 同一个存储桶可以同时存放 **多种存储类别** 的对象；既可直接上传到指定类别，也可用生命周期规则转换

## 加密（Encryption） `#core`

| 类型 | 密钥管理 | 说明 |
|---|---|---|
| **SSE-S3** | S3 管理（AES-256） | 默认方式，最简单 |
| **SSE-KMS** | AWS KMS 管理 | 有审计记录、支持密钥轮换和细粒度控制 |
| **SSE-C** | 客户提供 | 每次请求都要带上密钥；S3 不保存密钥 |
| **客户端加密（Client-Side）** | 客户端自己管理 | S3 收到的是已加密的数据 |

> **强制加密：** 在存储桶策略中拒绝所有不带 `x-amz-server-side-encryption` 请求头的 PUT 请求。

## 安全与访问控制（Security & Access Control）

- **存储桶策略（Bucket Policies）**：JSON 格式的基于资源的策略（最灵活）
- **ACL**：旧机制，较简单；优先使用存储桶策略或 IAM
- **S3 Access Points**：带独立策略的命名网络终端节点，简化共享数据集的访问控制；可通过 AWS Organizations 的 SCP 控制其使用
- **S3 Object Lock**：WORM（一次写入、多次读取）模型；分 Compliance 和 Governance 两种模式 `#exam-tip`
- **CloudTrail**：记录所有 S3 API 调用，用于审计
- **AWS Glue + SSE-KMS**：给 Glue 服务角色配置 KMS 权限，实现安全的 ETL

## 传输与性能优化（Transfer & Performance Optimization）

| 功能 | 使用场景 |
|---|---|
| **S3 Transfer Acceleration (S3TA)** | 通过 CloudFront 边缘站点加速远距离上传；只为被加速的传输付费 |
| **Multipart Upload** | 大文件（建议 >100 MB）；分片并行上传，每个分片用 MD5 校验 |
| **Range HTTP Header** | 按字节范围获取；可并行分段下载，重试更快 |
| **S3 Select** | 下推过滤（SQL），支持 CSV/JSON/Parquet；减少扫描数据量；用 `ScanRange` 并行扫描 |

> 注：S3 Select 和 S3 Glacier Select 自 2024 年 7 月起不再对新客户开放，新方案可改用 Athena 等服务。

- 从互联网传入 S3 的数据 **不收数据传输费**

## S3 Object Lambda `#exam-tip`

- 在 S3 GET 请求上挂接 Lambda，**实时转换返回的数据**
- 使用场景：**PII 脱敏（redaction）**、图片缩放、格式转换
- 无需保存派生副本

## 事件通知（Notifications）

- 目标：**SNS**、**SQS（只支持 Standard，不支持 FIFO）**、**Lambda**
- 也可把事件发到 **Amazon EventBridge**，再路由到更多目标
- 由对象创建/删除/恢复等事件触发
- 可在新文件上传时自动触发 **Glue DataBrew** 作业

## 数据复制（Data Replication） `#exam-tip`

| 类型 | 范围 | 说明 |
|---|---|---|
| **CRR（跨区域复制）** | 跨区域 | 默认只复制新对象；已有对象需用 **Batch Replication** |
| **SRR（同区域复制）** | 同一区域内 | 日志汇总、账户间实时复制 |
| **Batch Replication** | 已有对象 | 批量复制启用复制前已存在的对象或复制失败的对象（一次性补齐） |
| **Live Replication** | 实时 | 持续复制新增/修改的对象 |

> **源桶和目标桶都必须开启版本控制（Versioning）** 才能复制。

> 注：旧资料说已有对象的复制要联系 AWS Support；自 2022 年推出 S3 Batch Replication 后，可直接在控制台或通过 Batch Operations 完成，无需工单。

## 版本控制与删除标记（Versioning & Delete Markers）

- **存储桶级别** 的设置；一旦开启就不能关闭（只能暂停）
- 删除操作会创建 **删除标记（delete marker）**（软删除），对象可以恢复
- 每个版本都有 **唯一的 Version ID**

## CORS

- 一个域名上的 Web 应用访问另一个域名上的 S3 资源时需要配置
- 在 **接收跨域请求的 S3 存储桶** 上配置

## 数据工程最佳实践（Best Practices for Data Engineering） `#exam-tip`

- 在 S3 设 **暂存区（staging area）** → 先用 Glue 预处理再加载到下游
- **按** 日期/来源/区域 **分区** → Athena 查询更快、成本更低
- **列式格式**（Parquet、ORC）→ 查询更高效
- **Apache Iceberg / Delta Lake** → 支持事务性的 CDC 更新，无需整文件重写
- **敏感数据单独放一个存储桶**，便于治理

## S3、EBS、EFS 对比（S3 vs EBS vs EFS Comparison） `#exam-tip`

| 特性 | **S3** | **EBS** | **EFS** |
|---|---|---|---|
| **类型** | 对象存储 | 块存储（block storage） | 文件存储（NFS） |
| **访问方式** | API（HTTP） | 单个 EC2（io1/io2 可 Multi-Attach） | 多个 EC2 实例 |
| **最大容量** | 无限 | 每卷 16 TiB（io2 Block Express 可达 64 TiB） | PB 级（自动扩展） |
| **持久性** | 11 个 9，跨 ≥3 个 AZ | 在 1 个 AZ 内复制 | 跨多 AZ 复制 |
| **使用场景** | 数据湖、备份、静态网站托管 | 数据库、启动卷、单实例应用 | 共享存储、CMS、大数据 |
| **计费** | 按 GB + 请求数 | 按 GB + IOPS | 按 GB（+ 吞吐量模式） |
| **操作系统** | 任意（API） | Linux 和 Windows | 仅 Linux |
| **性能** | 靠并行实现高吞吐 | 最高 256K IOPS（io2） | Bursting / Provisioned / Elastic |
| **加密** | SSE-S3、SSE-KMS、SSE-C、客户端加密 | KMS（静态和传输中） | 静态和传输中 |

## `aws s3 sync`

- 只在存储桶之间复制 **有变化/新增的对象**（使用 `CopyObject` API）
- 只复制当前版本（不复制历史版本）
- 幂等：失败后可放心重跑

## 考试要点（Exam Tips） `#exam-tip`

- **S3 是数据湖的默认存储**：要清楚何时选 S3、Redshift 还是 DynamoDB
- **S3 Transfer Acceleration** → 只用于远距离上传；借助 CloudFront 边缘站点
- **S3 Select** → 在源头过滤，减少传输数据量（不是 Byte Range Fetch）
- **Object Lock** → WORM 合规；两种模式：Governance（有权限可覆盖）和 Compliance（任何人都不能覆盖）
- 需要审计记录和密钥轮换时用 **SSE-KMS**
- **Intelligent-Tiering** → 最适合访问模式不可预测的场景；没有取回费
- **Glacier Deep Archive** = 最便宜；取回 12-48 小时；最短存储 180 天
- **生命周期规则** 可以串联：Standard → IA → Glacier → Deep Archive
- **复制需要版本控制**；CRR 默认只复制新对象
- **S3 Object Lambda** → 转换 GET 响应（如 PII 脱敏），无需保存副本

## 易错点（Gotchas） `#gotcha`

- S3 **事件通知** 只支持 SQS **Standard**，**不支持 FIFO**
- **Metadata 静态时不加密**
- CRR **不会复制已有对象**，要用 Batch Replication
- AWS **从不保存** SSE-C 的密钥：密钥丢了，数据也就没了
- **One Zone-IA** 只存在一个 AZ，该 AZ 故障时数据会丢失
- S3 Analytics **不会推荐** 转到 Glacier 或 One Zone-IA
- 已有对象的复制通过 **S3 Batch Replication** 完成（不是在复制规则里自动处理）
- `aws s3 sync` **只复制当前版本**，不复制历史版本

## 相关主题（Related Topics）

- [AWS Glue](../analytics/aws-glue.md)：Serverless ETL
- [Amazon Athena](../analytics/amazon-athena.md)：用 SQL 查询 S3
- [Amazon Redshift](../databases/amazon-redshift.md)：数据仓库
- [AWS Lake Formation](../analytics/aws-lake-formation.md)：数据湖治理
- [AWS KMS](../security/aws-kms.md)：加密密钥管理
