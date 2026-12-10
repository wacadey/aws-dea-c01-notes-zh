# Amazon API Gateway

**Tags:** `#core` `#exam-tip`

全托管服务，用于在任意规模下 **创建、发布、维护和保护 API**。相当于应用访问后端数据和服务的"前门（front door）"。

## API 类型（API Types） `#exam-tip`

| 类型 | 协议 | 使用场景 |
|---|---|---|
| **REST API** | HTTP | 传统请求/响应，功能最全 |
| **HTTP API** | HTTP | 更简单、成本更低、延迟更低 |
| **WebSocket API** | WebSocket | 实时双向通信（聊天、实时通知等） |

- 可导入 **Swagger / OpenAPI** 定义快速创建 API

## 主要集成（Key Integrations） `#core`

| 后端 | 使用场景 |
|---|---|
| **AWS Lambda** | Serverless 计算，最常见 |
| **Amazon Kinesis** | 把数据写入数据流 |
| **Amazon DynamoDB** | 直接操作数据库 |
| **Amazon SQS** | 发送队列消息 |
| **AWS Step Functions** | 启动工作流执行 |
| **HTTP endpoints** | 本地（on-premises）或 ALB 后面的后端 |
| **任意 AWS 服务** | 通过 AWS 服务集成（service integration） |

- 在已有 HTTP 后端或 AWS 服务前加一层 API Gateway，可统一获得 **限流、缓存、用户认证、API Keys**
- 也常用作 **微服务** 的统一入口（反向代理）

## 认证与授权（Authentication & Authorization） `#exam-tip`

| 方式 | 适用场景 |
|---|---|
| **IAM Roles/Policies** | AWS 内部应用、跨账户访问 |
| **Amazon Cognito User Pools** | 外部用户（移动端、Web 应用） |
| **Lambda Authorizer** | 自定义认证逻辑（JWT、OAuth 等） |
| **API Keys** | 简单的访问控制 + 使用计划（usage plans） |

## 缓存（Caching） `#exam-tip`

- **API 缓存** 存储终端节点（endpoint）的响应
- **默认 TTL**：300 秒（最大 3600 秒）
- **TTL = 0**：关闭缓存
- 减少后端调用、降低延迟、节省成本

## 部署策略（Deployment Strategies） `#exam-tip`

| 策略 | 说明 |
|---|---|
| **Canary Release（金丝雀发布）** | 先发布给小比例流量，再逐步全量 |
| **Stages（阶段）** | 部署到 dev/staging/prod 等不同阶段 |
| **Versioning（版本管理）** | v1、v2 等，保持向后兼容 |

- 也支持 **蓝绿部署（Blue-Green）**，但成本和复杂度更高，Canary 通常更简单划算

## 限流与限制（Throttling & Limits）

- 采用 **令牌桶算法（token bucket algorithm）**
- 同时控制 **稳态（steady-state）** 速率和 **突发（burst）** 请求
- 防止后端过载
- 默认：10,000 requests/sec，突发 5,000

## 终端节点类型（Endpoint Types） `#exam-tip`

| 类型 | 说明 |
|---|---|
| **Edge-Optimized** | 经 CloudFront 路由。证书必须在 **us-east-1** |
| **Regional** | 面向同区域的客户端。证书放在 API Gateway 所在区域 |
| **Private** | 只能在 VPC 内通过 VPC endpoint 访问 |

## 自定义域名（Custom Domain Names）
- 通过 **AWS Certificate Manager (ACM)** 提供 HTTPS
- 在 **Route 53** 中配置 **CNAME** 或 **A-alias** 记录
- Edge-optimized：ACM 证书放在 **us-east-1**
- Regional：ACM 证书放在 **同一区域**

## 监控（Monitoring）
- 与 **Amazon CloudWatch** 集成，提供指标和日志
- 可配合 **AWS WAF** 防护 Web 攻击

## 数据工程常见模式（Common Patterns for Data Engineering） `#exam-tip`

| 模式 | 架构 |
|---|---|
| **Serverless 数据摄取** | API Gateway → Lambda → S3/DynamoDB |
| **流式摄取** | API Gateway → Kinesis Data Streams |
| **基于队列** | API Gateway → SQS → Lambda |
| **编排** | API Gateway → Step Functions |

## 考试要点（Exam Tips） `#exam-tip`

- **"Serverless API"** 或 **"用于数据摄取的 REST API"** → API Gateway + Lambda
- **"实时双向通信"** → WebSocket API
- **"对请求限流"** → API Gateway 限流（令牌桶）
- API 的 **"金丝雀部署"** → API Gateway canary release
- **Edge-Optimized** = CloudFront，证书在 **us-east-1**
- 外部用户认证用 **Cognito**，内部/跨账户用 **IAM**
- 自定义认证逻辑用 **Lambda Authorizer**

## 易错点（Gotchas） `#gotcha`

- 集成超时默认 **29 秒**（Lambda 必须在此时间内响应）
  > 注：自 2024 年 6 月起，Regional 和 Private REST API 可申请提高集成超时上限（超过 29 秒，可能需要相应降低限流配额）；HTTP API 上限为 30 秒。
- REST API **payload 上限 10 MB**
- Edge-Optimized 的证书 **必须** 在 us-east-1（即使 API 部署在其他区域）
- HTTP API 更便宜，但功能比 REST API 少
- 单靠 API Keys **不足以** 做授权，要配合使用计划（usage plans）
- WebSocket API 的 **计费方式** 与 REST/HTTP API 不同

## 相关主题（Related Topics）
- [AWS Lambda](../compute/aws-lambda.md) - 主要的 Serverless 后端
- [Amazon DynamoDB](../databases/amazon-dynamodb.md) - NoSQL 集成
- [AWS IAM](../security/aws-iam.md) - 认证与授权
- [AWS WAF](../security/aws-waf-shield.md) - Web 应用防火墙
