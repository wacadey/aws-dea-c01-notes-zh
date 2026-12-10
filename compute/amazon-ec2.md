# Amazon EC2

**Tags:** `#core` `#exam-tip`

**Amazon Elastic Compute Cloud (EC2)** 提供云上可弹性伸缩的虚拟服务器。属于 AWS 的 IaaS 服务，可完全控制操作系统、网络和存储。

## 架构概览（Architecture Overview）

```mermaid
graph TB
    subgraph VPC
        subgraph Public Subnet
            ALB[Application Load Balancer]
            NAT[NAT Gateway]
        end
        subgraph Private Subnet AZ-1
            EC2A[EC2 Instance]
            EBS1[EBS Volume]
            EC2A --- EBS1
        end
        subgraph Private Subnet AZ-2
            EC2B[EC2 Instance]
            EBS2[EBS Volume]
            EC2B --- EBS2
        end
    end
    ALB --> EC2A
    ALB --> EC2B
    EC2A --> EFS[Amazon EFS - Shared]
    EC2B --> EFS
    EC2A --> NAT --> Internet
```

## 实例类型（Instance Types） `#exam-tip`

| 实例族 | 系列 | 优化方向 | 使用场景示例 |
|---|---|---|---|
| **通用型（General Purpose）** | T 系列（t4g、t3）、M 系列（m6i、m5） | 计算/内存/网络均衡 | Web 服务器、小型数据库 |
| **计算优化型（Compute Optimized）** | C 系列（c7g、c5） | 高性能处理器 | 批处理、视频编码 |
| **内存优化型（Memory Optimized）** | R 系列（r6g、r5） | 大内存 | 内存缓存、实时分析 |
| **存储优化型（Storage Optimized）** | I 系列（i3、i3en） | 高顺序读写 | 数据仓库、分布式文件系统 |
| **加速计算型（Accelerated Computing）** | P 系列（p4d）、Inf1 | GPU/FPGA | ML 训练、HPC、深度学习推理 |

## Auto Scaling `#exam-tip`

- **扩缩容策略（Scaling Policies）**：根据指标（CPU、内存、自定义指标）增减实例
- **健康检查（Health Checks）**：EC2 状态检查（默认）+ ELB 健康检查
- **健康检查宽限期（Health Check Grace Period）**：宽限期内不会终止不健康的实例 `#gotcha`
- **Launch Templates**：定义 AMI、实例类型、密钥对、安全组等

### Launch Template 租期规则（Tenancy Rules）
- 模板租期 = **shared**（默认）+ VPC 租期 = **dedicated** → 启动 **dedicated** 实例
- 模板租期 = **dedicated** + VPC 租期 = **default** → 启动 **dedicated** 实例
- 启动后只能在 **dedicated ↔ host** 之间切换租期

## 网络（Networking）

### VPC 组件
- **子网（Subnets）**：公有子网和私有子网
- **安全组（Security Groups）**：有状态（stateful）、实例级防火墙（只有允许规则）
- **网络 ACL（Network ACLs）**：无状态（stateless）、子网级防火墙（允许 + 拒绝规则）

### 负载均衡器（Load Balancers） `#exam-tip`
| 类型 | 层级 | 适用场景 |
|---|---|---|
| **ALB**（Application） | 第 7 层 | HTTP/HTTPS，基于路径/主机的路由 |
| **NLB**（Network） | 第 4 层 | TCP，超高吞吐、低延迟 |
| **CLB**（Classic） | 第 4/7 层 | 旧版（不推荐） |

### Elastic IP（EIP）
- 静态 IPv4 地址，可在同一区域内重新关联
- 实例故障时可保持 IP 不变

## 存储选项（Storage Options） `#exam-tip`

| 存储 | 类型 | 持久性 | 使用场景 |
|---|---|---|---|
| **EBS** | 块存储（网络挂载） | 持久 | 数据库、启动卷 |
| **Instance Store** | 块存储（物理盘） | **临时（Ephemeral）** | 缓存、临时数据、缓冲区 |
| **S3** | 对象存储（API） | 持久 | 备份、数据湖、日志 |

- Instance Store = I/O 性能最高，但 **实例停止/终止后数据丢失** `#gotcha`

## 安全（Security）

- **安全组**：有状态；放行入站后，响应的出站流量自动放行
- **密钥对（Key Pairs）**：用于 SSH 访问，私钥要妥善保管
- **IAM 角色（IAM Roles）**：附加到 EC2 上访问其他 AWS 服务（无需在代码中写入凭证）
- **EBS 加密**：加密静态数据，以及 EC2 与 EBS 卷之间传输中的数据

> 注：旧资料写"VPC Endpoints 保护 EC2 与 EBS 之间的传输数据"不准确。EC2 与 EBS 之间的流量不经过 VPC Endpoint，传输中加密靠启用 EBS 加密实现；VPC Endpoint 用于私有访问 S3、DynamoDB 等服务。

## 计费模式（Pricing Models） `#exam-tip`

| 模式 | 折扣 | 承诺 | 适用场景 |
|---|---|---|---|
| **On-Demand** | 无 | 无 | 短期、不可预测的负载 |
| **Reserved Instances** | 最高 **72%**（Standard；Convertible 最高 66%） | 1 年或 3 年 | 稳定、可预测的负载 |
| **Spot Instances** | 最高 **90%** | 无（可能被中断） | 容错、灵活的负载 |
| **Savings Plans** | 最高 **72%**（EC2 Instance SP；Compute SP 最高 66%） | 1 年或 3 年 | 灵活或指定实例族的承诺 |

> 注：旧资料写 RI 最高 75%，AWS 官网现为 72%（Standard RI）。AWS 目前推荐优先用 Savings Plans，RI 主要用于 Savings Plans 尚未覆盖的服务。

### Spot Instance 详情
- **Spot Fleet**：管理一组 Spot Instance 以满足目标容量
- **Spot Blocks**：固定时长（1-6 小时）不被中断
  > 注：Spot Blocks 已于 2021 年 7 月停止对新客户开放，并于 2022 年底完全停用。
- 终止前有 **2 分钟警告** `#exam-tip`

### Savings Plans 类型
- **Compute Savings Plans**：任意实例、任意区域
- **EC2 Instance Savings Plans**：指定实例族 + 区域

## AWS Graviton `#exam-tip`

- AWS 自研的 ARM 架构处理器
- 性能 **最高为第一代 Graviton 的 7 倍**
- **性价比** 优于 x86 实例
- 覆盖通用型、计算优化型、内存优化型、存储优化型实例族
- 推荐用 **c6g.2xlarge** 做高性价比的数据处理

## 租期选项（Tenancy Options）

| 选项 | 说明 | 使用场景 |
|---|---|---|
| **Shared** | 默认；多租户共享硬件 | 大多数负载 |
| **Dedicated Instance** | 单租户硬件 | 合规要求 |
| **Dedicated Host** | 完全控制整台物理服务器 | 软件许可合规、监管要求 |

## AMI（Amazon Machine Image）

- 启动实例用的模板
- 包含：EBS 快照、启动权限、块设备映射（block device mapping）
- 分为 **EBS-backed** 和 **Instance Store-backed** 两种 AMI

## 考试要点（Exam Tips） `#exam-tip`

- **Spot Instances** = 最便宜，但可能被中断（提前 2 分钟警告）
- **Reserved Instances** = 稳定负载下节省最多
- **Graviton** 实例 = ARM 兼容负载的最佳性价比
- **Instance Store** = 临时存储，只用于缓存/临时数据
- **安全组** 有状态；**NACL** 无状态
- **Auto Scaling** 使用 Launch Template；默认健康检查 = EC2 状态检查
- **EBS 卷** 限定在单个 AZ；可通过快照跨 AZ 迁移

## 易错点（Gotchas） `#gotcha`

- Instance Store 数据在停止、终止或硬件故障时 **丢失**
- Auto Scaling 要等 **宽限期结束** 才会终止不健康实例
- EBS 根卷默认在实例 **终止时删除**
- 安全组只支持 **允许** 规则（没有拒绝规则）
- Spot Instance 可能 **随时** 被 AWS 回收
- 启动后不能把租期从 shared 改为 dedicated

## 相关主题（Related Topics）

- [Amazon EBS](../storage/amazon-ebs.md)
- [Amazon EFS](../storage/amazon-efs.md)
- [AWS Lambda](./aws-lambda.md)
- [Amazon ECS](./amazon-ecs.md)
