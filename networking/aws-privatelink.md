# AWS PrivateLink

**Tags:** `#core` `#exam-tip`

**AWS PrivateLink** 让 VPC 与 AWS 服务（或第三方服务）之间实现私有连接，**不经过公网**。流量完全留在 AWS 网络内。

## 工作原理（How It Works）

```mermaid
graph LR
    subgraph Consumer["Consumer VPC"]
        App["Application"] --> ENI["Interface Endpoint<br/>(ENI with private IP)"]
    end
    ENI -->|AWS Network| NLB["Network Load<br/>Balancer"]
    subgraph Provider["Provider VPC"]
        NLB --> Service["Service"]
    end
```

- **服务提供方 VPC（Service Provider VPC）**：通过 **Network Load Balancer（NLB）** 暴露服务
- **服务使用方 VPC（Service Consumer VPC）**：创建 **Interface Endpoint**（ENI）来访问服务
- 不需要 VPC 对等连接、VPN 或 Internet Gateway
- 使用带私有 IP 的 **弹性网络接口（ENI, Elastic Network Interface）**

## 关键特性（Key Characteristics）

- 流量 **始终不离开 AWS 网络**
- 支持 **跨账户** 和 **跨 VPC**
- 支持 **AWS 服务**、**自建服务** 和 **第三方 SaaS**
- **无需修改路由表**（与 Gateway Endpoint 不同）
- 自动扩展，无带宽限制

## VPN、Direct Connect、PrivateLink 对比 `#exam-tip`

| 特性 | **Site-to-Site VPN** | **AWS Direct Connect** | **AWS PrivateLink** |
|---------|---------------------|----------------------|-------------------|
| **用途** | 本地连接到 AWS | 到 AWS 的专用私有链路 | 私有访问特定服务 |
| **连接方式** | 走公网（IPsec） | 专用物理线路 | AWS 内部网络 |
| **范围** | 网络到网络 | 网络到网络 | **服务到服务** |
| **加密** | 内置 IPsec | 默认无 | 在 AWS 内部加密 |
| **延迟** | 不稳定（公网） | 低（私有） | 低（AWS 骨干网） |
| **成本** | 低 | 高 | 按终端节点 + 流量付费 |
| **开通** | 几分钟 | 1 个月以上 | 几分钟 |

## 使用场景（Use Cases）

- **跨 VPC 访问服务**：把微服务暴露给其他 VPC，无需公有 IP
- **私有访问 AWS 服务**：访问 S3、DynamoDB 等，无需 Internet Gateway
- **第三方 SaaS**：许多厂商提供支持 PrivateLink 的集成
- **合规**：流量不走公网，满足监管要求
- **ECS 在一个 VPC、应用在另一个 VPC**：用 NLB + PrivateLink（服务提供方模式）

## 考试要点（Exam Tips） `#exam-tip`

- **"不暴露到互联网（no internet exposure）"** + **"访问另一个 VPC 中的服务"** → PrivateLink
- PrivateLink 使用 **Interface Endpoint（ENI）**，不是 Gateway Endpoint
- 提供方需要 **Network Load Balancer（NLB）**
- PrivateLink 用于 **访问服务**，不是 **网络到网络** 的连接（那是 VPN/Direct Connect）
- S3/DynamoDB 用 **Gateway Endpoint**（免费），其他服务用 **PrivateLink**（收费）
- 支持 **跨 AWS 账户**

## 易错点（Gotchas） `#gotcha`

- PrivateLink **不等于** VPC 对等连接，它提供的是单向的服务访问
- **提供方** 必须配置 NLB，不能随便对任意服务使用 PrivateLink
- Interface Endpoint 有 **按小时费用 + 数据处理费用**
- PrivateLink **不支持** 传递路由（transitive routing）
- 跨区域访问：PrivateLink 现已原生支持 **跨区域（cross-Region）** 连接终端节点服务

> 注：旧资料写"只能在同一区域内使用（除非借助跨区域对等连接）"已过时；AWS 自 2024 年 11 月起支持 PrivateLink 原生跨区域连接。

## 相关主题（Related Topics）

- [VPC](./vpc.md)：虚拟私有云与终端节点
- [AWS Direct Connect](./aws-direct-connect.md)：专用网络连接
