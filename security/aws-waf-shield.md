# AWS WAF & Shield

**Tags:** `#core` `#exam-tip`

**AWS WAF** 防护第 7 层（HTTP）的 Web 应用攻击。**AWS Shield** 提供第 3/4 层的 DDoS 防护。两者结合，可同时抵御 Web 攻击和流量型攻击。

## AWS WAF（Web 应用防火墙）

### 概述（Overview）

- 工作在 **第 7 层**（HTTP/HTTPS）
- 防护：**SQL 注入**、**XSS**、**机器人攻击（bot attacks）**、**应用层 DDoS**
- 可部署在：**ALB**、**API Gateway**、**CloudFront**、**AppSync**、**Cognito User Pool**

### 关键组件（Key Components）

| 组件 | 说明 |
|-----------|------------|
| **Web ACL** | 一组规则，对 Web 请求执行 allow/block/count |
| **规则（Rules）** | 评估请求的条件（IP、请求头、请求体、URI） |
| **规则组（Rule Groups）** | 可在多个 Web ACL 间复用的规则集合 |
| **IP Set** | 最多 10,000 个 IP；更多就用多条规则 |
| **基于速率的规则（Rate-Based Rules）** | 封禁请求量超过阈值的 IP（缓解 DDoS） |

### WAF 规则类型（WAF Rule Types）

- **IP 匹配**：允许/阻止特定 IP 或 CIDR 范围
- **地理匹配（Geo-match）**：阻止来自特定 **国家** 的流量
- **字符串/正则匹配**：检查请求头、请求体、URI
- **大小约束（Size constraints）**：阻止过大的请求
- **基于速率**：限制每个 IP 在 5 分钟窗口内的请求数
- **托管规则（Managed Rules）**：AWS 和 Marketplace 提供的预置规则

> 注：基于速率的规则现在可配置评估窗口（1、2、5 或 10 分钟），5 分钟是默认值。

### 部署范围（Deployment Scope） `#exam-tip`

- 部署在 ALB、API Gateway、AppSync 上时是 **区域级（Regional）**
- 部署在 **CloudFront** 上时是 **全局（Global）**（在边缘站点生效）

## AWS Shield（DDoS 防护）

### Shield Standard（免费）

- 所有 AWS 账户 **自动开启**
- 防护常见的第 3/4 层攻击：SYN/UDP 洪水、反射攻击
- 覆盖：EC2、ELB、CloudFront、Route 53

### Shield Advanced（每个组织每月 $3,000）

- 增强防护，应对包括第 7 层在内的 **复杂 DDoS 攻击**
- 可 **7×24 小时** 联系 **DDoS 响应团队（DRT）**
- **费用保护（Cost protection）**：DDoS 攻击导致的用量激增费用可获补偿
- **近实时的攻击可视化** 和诊断
- 与 **AWS WAF** 配合，自动缓解第 7 层攻击
- 保护：**EC2、ELB、CloudFront、Global Accelerator、Route 53**
- 在合并账单（consolidated billing）下支持 **多账户**

## WAF 与 Shield 对比 `#exam-tip`

| 特性 | **AWS WAF** | **AWS Shield Standard** | **AWS Shield Advanced** |
|---------|-----------|----------------------|----------------------|
| **网络层** | 第 7 层（HTTP） | 第 3/4 层 | 第 3/4 层 + 第 7 层 |
| **防护对象** | SQL 注入、XSS、机器人 | 常见 DDoS | 复杂 DDoS |
| **费用** | 按请求付费 | **免费** | 每个组织每月 $3,000 |
| **部署位置** | CloudFront、ALB、API GW | 所有资源（自动） | EC2、ELB、CF、GA、R53 |
| **自定义规则** | 支持 | 不支持 | 支持（通过 WAF 集成） |
| **DRT 支持** | 无 | 无 | **有（7×24）** |
| **费用保护** | 无 | 无 | **有** |
| **配置方式** | 手动编写规则 | 自动 | 手动订阅 |

## AWS Firewall Manager `#exam-tip`

- 在 **多个账户** 之间 **集中管理** WAF 规则、Shield Advanced、安全组
- 需要 **AWS Organizations**
- 自动把规则应用到新资源
- 集成：WAF、Shield Advanced、VPC 安全组、Network Firewall

## 架构模式（Architecture Pattern）

```mermaid
graph LR
    Users["Users"] --> CF["CloudFront<br/>(Shield + WAF)"]
    CF --> ALB["ALB<br/>(WAF)"]
    ALB --> App["Application"]
    Attacker["Attacker"] -->|DDoS L3/4| CF
    Attacker -->|SQL Injection| CF
    CF -->|Shield blocks DDoS| X1["❌ Blocked"]
    CF -->|WAF blocks injection| X2["❌ Blocked"]
```

## 考试要点（Exam Tips） `#exam-tip`

- **"防护 SQL 注入或 XSS"** → AWS WAF
- **"DDoS 防护"** → Shield（Standard 免费，Advanced 收费）
- **"DDoS 期间的费用保护"** → Shield Advanced
- **"7×24 DDoS 响应团队"** → Shield Advanced
- **Shield Standard 始终开启**，无需任何操作
- **WAF 部署在 CloudFront 上** = 在边缘站点提供全局防护
- 跨 **多个 AWS 账户** 应用 WAF/Shield 规则 → **Firewall Manager**
- WAF 的 **基于速率的规则** 用于缓解应用层 DDoS
- **WAF + Shield Advanced** = 全面防护（第 3、4、7 层）

## 易错点（Gotchas） `#gotcha`

- **Shield Standard** 免费，但只覆盖基础的第 3/4 层攻击
- **单靠 WAF 无法防护** 第 3/4 层 DDoS，需要 Shield
- Shield Advanced **每个组织每月 $3,000**，投入不小
- **WAF 是区域级的**，部署在 CloudFront 上时除外（全局）
- WAF **IP Set 上限** 为 10,000 个 IP，超过需要多条规则
- **Firewall Manager 需要 AWS Organizations**，独立账户无法使用
- Shield Advanced 需要在每个账户上 **手动开启**

## 相关主题（Related Topics）

- [AWS IAM](./aws-iam.md)：访问控制策略
- [Amazon API Gateway](../integration/amazon-api-gateway.md)：用 WAF 保护 API
- [Amazon CloudWatch](../management/amazon-cloudwatch.md)：监控 WAF 指标
