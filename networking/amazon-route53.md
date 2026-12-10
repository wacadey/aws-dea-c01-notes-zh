# Amazon Route 53

**Tags:** `#core` `#exam-tip`

**Amazon Route 53** 是高可用、可扩展的 **DNS Web 服务**。负责把域名解析为 IP 地址，并提供健康检查、流量路由和域名注册。

## 记录类型（Record Types） `#exam-tip`

| 记录 | 指向 | 可用于区域顶点（Zone Apex）？ | 费用 | 说明 |
|--------|---------|-----------|------|-------|
| **A** | 域名 → **IPv4** 地址 | 可以（作为 Alias） | 收费 | 标准 DNS 记录 |
| **AAAA** | 域名 → **IPv6** 地址 | 可以（作为 Alias） | 收费 | A 记录的 IPv6 版本 |
| **CNAME** | 域名 → **另一个域名** | **不可以** | 收费 | 不能用于区域顶点 |
| **Alias** | 域名 → **AWS 资源** | **可以** | **免费**（指向 AWS 资源时） | AWS 特有的扩展 |

> **Alias 与 CNAME**：Alias 记录可以用于 **区域顶点（zone apex）**（如 `example.com`），指向 AWS 资源时 **免费**。CNAME 不能用于区域顶点。

## 托管区域（Hosted Zones）

| 类型 | 解析对象 | 可访问范围 |
|------|-------------|----------------|
| **公有（Public）** | 面向互联网的域名 | 互联网上任何地方 |
| **私有（Private）** | VPC 内部的域名 | 仅限关联的 VPC |

### 私有托管区域的前提条件 `#exam-tip`

- `enableDnsHostnames` = **true**
- `enableDnsSupport` = **true**
- VPC 上 **两项设置都必须开启**

## 路由策略（Routing Policies） `#exam-tip`

| 策略 | 说明 | 使用场景 |
|--------|------------|----------|
| **Simple** | 单一资源，无健康检查 | 基础路由 |
| **Weighted** | 按权重分配流量 | A/B 测试、逐步发布 |
| **Latency** | 路由到延迟最低的区域 | 对速度要求高的全球应用 |
| **Geolocation** | 按用户地理位置路由 | 内容本地化、合规 |
| **Geoproximity** | 按位置 + 偏置值（bias）路由 | 在区域之间调整流量 |
| **Failover** | 主备模式（active-passive），配合健康检查 | 灾难恢复 |
| **Multivalue** | 返回多个健康的 IP | 简单负载均衡 |

## 健康检查与故障转移（Health Checks & Failover）

- 监控终端节点健康状况 → 只把流量路由到 **健康的资源**
- **主备（Active-Passive）**：主资源处理流量，备用资源待命
- **双活（Active-Active）**：所有资源都在服务，不健康的会被移出
- 与 **Elastic Load Balancing（ELB）** 集成

## DNS Resolver

- 默认的 **VPC DNS 服务器** 可解析公有和私有域名
- **入站终端节点（Inbound Endpoints）**：本地 DNS → Route 53（查询 **进入** AWS）
- **出站终端节点（Outbound Endpoints）**：Route 53 → 本地 DNS（查询 **出** AWS）
- **Resolver 规则（Resolver Rules）**：把特定域名转发到目标解析器

## TTL（Time to Live）

- 控制 DNS 解析器 **缓存** 记录的时长
- **TTL 长** = 查询少、成本低、变更生效慢
- **TTL 短** = 变更生效快、查询多、成本高
- 修改 DNS **之前** 先把 TTL 调低

## 考试要点（Exam Tips） `#exam-tip`

- 在区域顶点指向 AWS 资源（CloudFront、S3、ALB）时，答案是 **Alias 记录**
- **CNAME 不能用于区域顶点**，经常考
- **私有托管区域** 需要同时开启 `enableDnsHostnames` 和 `enableDnsSupport`
- **Weighted 路由** 用于 A/B 测试或蓝绿部署
- 题目提到 "fastest response time" 或 "lowest latency" → **Latency 路由**
- 灾难恢复场景 → **Failover 路由**
- 合规 / 数据驻留要求 → **Geolocation 路由**
- 指向 AWS 资源的 Alias 记录 **免费**，CNAME 查询收费

## 易错点（Gotchas） `#gotcha`

- **区域顶点不能用 CNAME**，改用 Alias
- VPC 上两项 DNS 设置没全开，私有托管区域 **无法工作**
- 健康检查要额外收费，并且从 **VPC 外部** 发起监控
- Route 53 是 **全局服务**，不属于某个区域
- **TTL 缓存** 导致 DNS 变更不会立即生效，要提前规划

## 相关主题（Related Topics）

- [VPC](./vpc.md)：私有托管区域所需的 DNS 设置
- [Amazon CloudWatch](../management/amazon-cloudwatch.md)：监控与告警
