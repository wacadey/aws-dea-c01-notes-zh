# VPC

**Tags:** `#core` `#exam-tip`

**Amazon VPC** 让你在 AWS 中创建逻辑隔离的网络。IP 地址范围、子网、路由表和网关都由你控制，用来保护和划分资源。

## 架构概览（Architecture Overview） `#exam-tip`

```mermaid
graph TB
    subgraph VPC["VPC (10.0.0.0/16)"]
        subgraph AZ1["Availability Zone 1"]
            PubSub1["Public Subnet<br/>10.0.1.0/24"]
            PrivSub1["Private Subnet<br/>10.0.3.0/24"]
        end
        subgraph AZ2["Availability Zone 2"]
            PubSub2["Public Subnet<br/>10.0.2.0/24"]
            PrivSub2["Private Subnet<br/>10.0.4.0/24"]
        end
    end

    IGW["Internet Gateway"] --> PubSub1
    IGW --> PubSub2
    PubSub1 --> NAT["NAT Gateway"]
    NAT --> PrivSub1
    NAT --> PrivSub2

    PrivSub1 --> VPCE["VPC Endpoint<br/>(S3 / DynamoDB)"]
    VPNgw["Virtual Private<br/>Gateway"] --> PrivSub1
    VPNgw --> PrivSub2
```

## 子网（Subnets）

- **公有子网（Public Subnet）**：有到 **Internet Gateway（IGW）** 的路由；实例获得公有 IP
  - 使用场景：Web 服务器、ALB
- **私有子网（Private Subnet）**：没有直接到互联网的路由；出站流量走 **NAT Gateway**
  - 使用场景：数据库、后端服务

### CIDR 块（CIDR Blocks） `#exam-tip`

- 最小：`/28`（16 个 IP）；最大：`/16`（65,536 个 IP）
- 支持 **双栈（dual-stack）**（IPv4 + IPv6）
- AWS 在每个子网中保留 **5 个 IP**（前 4 个 + 最后 1 个）

## Internet Gateway（IGW）

- 让 VPC 与互联网互通
- **水平扩展**、高可用、无带宽限制
- 有到 IGW 路由的子网 = **公有子网**
- 实例还需要 **公有 IP 或弹性 IP（Elastic IP）** 并配好安全组规则

## NAT Gateway

- 允许 **私有子网 → 互联网**（仅出站）
- 创建在 **公有子网** 中，并绑定 **弹性 IP**
- 由 AWS **全托管**，无需打补丁
- **IPv6** 场景改用 **Egress-Only Internet Gateway**
- 按小时 + 按处理的 GB 数计费

## VPC 终端节点（VPC Endpoints） `#exam-tip`

| 类型 | 工作方式 | 支持的服务 | 费用 |
|------|-------------|----------|------|
| **Interface Endpoint** | 带私有 IP 的 ENI（基于 **PrivateLink**） | 大多数 AWS 服务 | 按小时 + 按流量 |
| **Gateway Endpoint** | 路由表条目 | **仅 S3 和 DynamoDB** | **免费** |

> **关键：** S3/DynamoDB 的 Gateway Endpoint 免费，通过路由表生效。Interface Endpoint 使用 ENI，需要付费。

## VPC 对等连接（VPC Peering）

- 两个 VPC 之间通过私有 IP 建立的私有连接
- **不可传递（NOT transitive）**：A↔B、A↔C 并不意味着 B↔C
- 中心辐射（hub-and-spoke）结构：使用 **AWS Transit Gateway**

## VPC 共享（VPC Sharing）

- 通过 **AWS Resource Access Manager（RAM）** 跨账户共享子网
- 参与者可以在共享子网中创建资源，但 **看不到其他参与者的资源**
- 必须在同一个 **AWS Organization** 内

## VPC 流日志（VPC Flow Logs）

- 在 VPC、子网或 ENI 级别捕获 IP 流量信息
- 存到 **S3**（用 **Athena** 查询）或 **CloudWatch Logs**
- 可用于监控 **Redshift** 的 COPY/UNLOAD 流量、排查连通性问题
- 不会捕获：发往 Route 53 的 DNS 流量、DHCP、元数据（169.254.169.254）

## VPN 连接（VPN Connection）

- 加密的 **IPsec** 隧道：本地数据中心 → AWS
- 组成：**Virtual Private Gateway** + **Customer Gateway**
- 几分钟即可建好、成本低，走公网
- 多个站点：**VPN CloudHub**（中心辐射模型）

## 安全组与 NACL 对比（Security Groups vs NACLs） `#exam-tip`

| 特性 | **安全组（Security Groups）** | **网络 ACL（Network ACLs）** |
|---------|-------------------|-----------------|
| **作用范围** | 实例级别 | 子网级别 |
| **有状态/无状态** | **有状态（Stateful）**（返回流量自动放行） | **无状态（Stateless）**（两个方向都要放行） |
| **规则** | **只能 Allow** | Allow 和 Deny 都可以 |
| **默认** | 出站全部允许，入站全部拒绝 | 双向全部允许 |
| **评估方式** | 所有规则一起评估 | **按顺序**，第一条匹配即生效 |
| **使用场景** | 控制到特定实例的流量 | 额外的子网级安全层 |

## 考试要点（Exam Tips） `#exam-tip`

- **S3 和 DynamoDB** 的 **Gateway Endpoint** 免费，这两个服务优先选它而不是 Interface Endpoint
- **VPC 对等连接不可传递**：多 VPC 互联用 Transit Gateway
- **安全组有状态**，NACL 无状态，非常常考
- **NAT Gateway** 放在公有子网，供私有子网上网，记得更新私有子网的路由表
- **CIDR /16 最大**（65,536 个 IP），`/28` 最小（16 个 IP）
- **VPC Flow Logs** → S3 + Athena 分析是常见考法
- **PrivateLink**（Interface Endpoint）用于跨 VPC 访问服务，且不暴露到互联网
- **每个子网保留 5 个 IP**：规划子网大小时要算进去

## 易错点（Gotchas） `#gotcha`

- VPC 对等连接要求 **CIDR 不能重叠**
- NAT Gateway **不支持** IPv6 出站，改用 **Egress-Only Internet Gateway**
- 安全组的修改 **立即生效**，作用于所有关联的实例
- Gateway Endpoint 只支持 **S3 和 DynamoDB**，其他服务都要用 Interface Endpoint
- VPC Flow Logs 有 **约 10 分钟延迟**，且不捕获所有流量类型（发往 Route 53 的 DNS、DHCP、元数据）

## 相关主题（Related Topics）

- [AWS Direct Connect](./aws-direct-connect.md)：专用网络连接
- [AWS PrivateLink](./aws-privatelink.md)：私有访问服务
- [AWS IAM](../security/aws-iam.md)：身份与访问管理
