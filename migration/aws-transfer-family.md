# AWS Transfer Family

**Tags:** `#core` `#exam-tip`

全托管服务，使用标准文件传输协议，安全地把 **文件** 传入/传出 **Amazon S3** 和 **Amazon EFS**。用于替代自建的 SFTP/FTP 服务器。

## 支持的协议（Supported Protocols） `#exam-tip`

| 协议 | 安全性 | 使用场景 |
|---|---|---|
| **SFTP** | SSH 加密 | **最常用** —— 安全文件传输 |
| **FTPS** | SSL/TLS 加密 | 使用 SSL 的旧系统 |
| **FTP** | **不加密** | 仅限内部/旧系统（不推荐） |
| **AS2** | 基于 HTTP/S 的 EDI | B2B 数据交换 |

## 架构（Architecture）

```mermaid
graph LR
    Users[External Users<br/>SFTP/FTPS/FTP] --> TF[AWS Transfer Family<br/>Managed Endpoint]
    TF --> S3[Amazon S3]
    TF --> EFS[Amazon EFS]
    TF --> CW[CloudWatch<br/>Monitoring]
    TF --> CT[CloudTrail<br/>Auditing]
```

## 核心功能（Key Features）

| 功能 | 说明 |
|---|---|
| **托管基础设施** | 无需管理服务器 —— 由 AWS 全托管 |
| **高可用** | **Multi-AZ** 部署 |
| **存储集成** | Amazon S3 和 Amazon EFS |
| **扩缩** | 自动 —— 可应对大量用户和传输 |
| **计费** | 按终端节点小时（endpoint-hour）+ 传输数据量（GB） |

## 身份验证方式（Authentication Options） `#exam-tip`

| 方式 | 说明 |
|---|---|
| **Service-managed** | 凭证存放在 Transfer Family 中 |
| **Microsoft AD** | 集成 Active Directory |
| **LDAP** | 轻量级目录访问协议 |
| **Amazon Cognito** | 托管用户池 |
| **Okta** | 集成 SSO 提供商 |
| **自定义 IdP** | 基于 Lambda 的自定义身份提供商 |

## 监控（Monitoring）
- **CloudWatch**：指标和告警
- **CloudTrail**：审计传输活动

## 何时使用 Transfer Family（When to Use） `#exam-tip`

| 场景 | 是否用 Transfer Family？ |
|---|---|
| 替代自建 SFTP 服务器 | **是** |
| 合作伙伴通过 SFTP 上传文件到 S3 | **是** |
| 旧的 FTP 系统与 AWS 集成 | **是** |
| B2B EDI 文件交换 | **是**（AS2） |
| 大规模文件迁移 | 否 —— 用 **DataSync** |
| 数据库迁移 | 否 —— 用 **DMS** |
| 实时流处理 | 否 —— 用 **Kinesis** |

## 考试要点（Exam Tips） `#exam-tip`

- **"SFTP"** 或 **"FTP 到 S3"** → **AWS Transfer Family**
- **"替换 FTP 服务器"** → Transfer Family
- **"文件传输协议"** → Transfer Family（SFTP、FTPS、FTP、AS2）
- 支持 **现有的身份验证** 系统（AD、LDAP、Cognito、Okta）
- Multi-AZ 实现 **高可用**
- 按 **终端节点小时** 和传输数据量付费

## 易错点（Gotchas） `#gotcha`

- **不适合批量迁移** —— 大规模文件传输用 DataSync
- **FTP 不加密** —— 要安全就用 SFTP 或 FTPS
- 即使空闲，也按 **终端节点小时** 计费
- **不适合数据库传输** —— 用 DMS
- 目标只能是 **S3 和 EFS**（不能是 Redshift、DynamoDB 等）

## 相关主题（Related Topics）
- [Amazon S3](../storage/amazon-s3.md) - 文件存储目标
- [Amazon EFS](../storage/amazon-efs.md) - 文件系统目标
