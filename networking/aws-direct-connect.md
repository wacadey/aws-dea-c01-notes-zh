# AWS Direct Connect

**Tags:** `#core` `#exam-tip`

**AWS Direct Connect** 在本地数据中心与 AWS 之间建立 **专用的私有网络连接**，不经过公网，网络性能稳定、延迟更低。

## Site-to-Site VPN 概述

- 走 **公网** 的加密 **IPsec** 隧道
- 组成：**Virtual Private Gateway（VGW）** → **VPN 隧道** → **Customer Gateway**
- 每个连接有 **两条隧道**，保证高可用
- 几分钟即可建好，成本较低
- **VPN CloudHub**：多个远程站点的中心辐射（hub-and-spoke）模型

## AWS Direct Connect 概述

- **私有专线**：不经过互联网
- 带宽：**50 Mbps 到 100 Gbps**
- **默认不加密**：需要加密时叠加 VPN
- 开通时间：**1 个月以上** `#gotcha`
- 可关联：
  - **Transit Gateway**：同一区域内的多个 VPC
  - **Virtual Private Gateway**：单个 VPC

> 注：部分位置的 10 Gbps / 100 Gbps 专用连接支持 **MACsec**（二层加密）；但考试中"Direct Connect 默认不加密，需要加密就叠加 VPN"仍是标准答案。

### 连接类型（Connection Types）

| 类型 | 带宽 | 开通周期 |
|------|-----------|-----------|
| **Dedicated（专用）** | 1 Gbps、10 Gbps、100 Gbps | 数周到数月 |
| **Hosted（托管）** | 50 Mbps – 10 Gbps | 数天到数周 |

### 虚拟接口（VIFs, Virtual Interfaces）

| VIF 类型 | 用途 |
|----------|---------|
| **Public VIF** | 访问 AWS 公共服务（S3、DynamoDB） |
| **Private VIF** | 通过私有 IP 访问 VPC 资源 |
| **Transit VIF** | 通过 Transit Gateway 访问 VPC |

## VPN 与 Direct Connect 对比 `#exam-tip`

| 特性 | **Site-to-Site VPN** | **AWS Direct Connect** |
|---------|---------------------|----------------------|
| **连接方式** | 基于互联网，IPsec 加密 | 专用私有链路 |
| **带宽** | 受限于互联网带宽 | 50 Mbps – 100 Gbps |
| **延迟** | 较高（走公网路由） | **较低**（私有路径） |
| **加密** | **内置**（IPsec） | **无**，需叠加 VPN |
| **开通时间** | 几分钟 | **1 个月以上** |
| **成本** | 较低（利用现有网络） | 较高（专用线路） |
| **可靠性** | 取决于 ISP | 更稳定 |
| **适用场景** | 备份链路、中低带宽 | 高带宽、低延迟 |
| **冗余** | 双隧道 | 双连接 |

## 高可用模式（High Availability Patterns）

```mermaid
graph LR
    DC["On-Premises<br/>Data Center"] -->|Primary| DX1["Direct Connect<br/>Connection 1"]
    DC -->|Backup| VPN["Site-to-Site VPN<br/>(over internet)"]
    DX1 --> AWS["AWS VPC"]
    VPN --> AWS
```

- **生产环境**：在不同位置建两条 Direct Connect 连接
- **高性价比**：Direct Connect（主）+ VPN（备）
- **Direct Connect + VPN** = 加密的私有连接（兼得两者优点）

## 考试要点（Exam Tips） `#exam-tip`

- 题目出现 **"网络性能稳定（consistent network performance）"** 或 **"专用连接（dedicated connection）"** → Direct Connect
- 题目出现 **"快速建立（quick setup）"** 或 **"备份连接（backup connection）"** → Site-to-Site VPN
- **Direct Connect 不加密**：需要加密就叠加 VPN
- **开通要一个多月**：不能用于紧急迁移
- Direct Connect 连接多个 VPC 用 **Transit Gateway**
- 多个远程办公室通过 AWS 互通用 **VPN CloudHub**
- 一条连接访问多个区域的 VPC 用 **Direct Connect Gateway**

## 易错点（Gotchas） `#gotcha`

- Direct Connect **没有内置加密**，常见考试陷阱
- 开通需要 **数周到数月**，不适合紧急需求
- 题目提到 **"立即（immediately）"** 或 **"快速（quickly）"** → 选 VPN，不选 Direct Connect
- 单条 Direct Connect 连接是 **单点故障**，一定要规划冗余
- **Hosted 连接** 比 Dedicated 连接开通更快

## 相关主题（Related Topics）

- [VPC](./vpc.md)：虚拟私有云
- [AWS PrivateLink](./aws-privatelink.md)：私有访问服务
