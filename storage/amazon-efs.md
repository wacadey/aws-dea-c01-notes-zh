# Amazon EFS

**Tags:** `#core` `#exam-tip`

全托管、Serverless 的 **NFS 文件系统**，自动扩缩容。可被多个 EC2 实例跨 AZ 共享访问。适合需要并发访问文件的负载：Web 服务、大数据、内容管理、开发环境。

## 核心功能（Key Features）

- **自动扩展（Auto-scaling）**：随数据量自动增减，无需预先配置容量
- **多 AZ（Multi-AZ）**：数据跨 AZ 复制；11 个 9 的持久性
- **NFS 协议**（NFSv4）：多个实例共享访问
- **仅支持 Linux**：不兼容 Windows（Windows 用 FSx for Windows）
- 支持 **数千个并发 NFS 连接**
- **按 GB 付费**：只为实际使用的存储付费

## 吞吐量模式（Throughput Modes） `#exam-tip`

| 模式 | 行为 | 适用场景 |
|---|---|---|
| **Bursting** | 吞吐量随文件系统大小增长 | 波动、突发型负载 |
| **Provisioned** | 固定吞吐量，与存储大小无关；可随时修改 | 存储量小但需要高吞吐 |
| **Elastic** | 自动扩展，最高 3 GiB/s 读、1 GiB/s 写 | 不可预测的负载 |

> 注：旧资料把 Bursting 标为默认模式；现在用控制台创建文件系统时默认是 **Elastic**，AWS 也推荐优先使用 Elastic。Elastic 的吞吐上限此后已多次提高，具体数值以官方文档为准。

## 存储类别（Storage Classes）

| 类别 | 成本 | 使用场景 |
|---|---|---|
| **EFS Standard** | 标准价格 | 频繁访问的文件 |
| **EFS Infrequent Access (IA)** | 最多便宜 92% | 很少访问；有取回费 |
| **EFS Archive** | 最低 | 长期冷存储 |

- **生命周期管理（Lifecycle Management）** 根据访问情况自动把文件转到 IA/Archive（例如 30 天未访问）
- 生命周期管理 **只移动文件，不删除文件**

## 安全与访问控制（Security & Access Control）

- **VPC 安全组（Security Groups）**：控制到挂载目标（mount target）的网络访问
- **IAM 策略**：控制谁能挂载/访问文件系统
- **POSIX 权限**：基于 UID/GID 的文件级访问控制
- **EFS Access Points**：为每个应用强制指定 UID/GID，实现细粒度访问
- **加密**：支持静态加密和传输加密

## EFS 与 Lambda `#exam-tip`

- Lambda 函数可以 **挂载 EFS** 作为持久共享存储
- Lambda 必须 **部署在 VPC 中** 才能访问 EFS
- 使用场景：多次调用间共享数据、加载机器学习模型
- 使用 EFS 可能会增加 **冷启动延迟**

## EBS 与 EFS 快速对比 `#exam-tip`

| 特性 | **EBS** | **EFS** |
|---|---|---|
| 类型 | 块存储 | 文件存储（NFS） |
| 访问 | 单个 EC2（io1/io2 可 Multi-Attach） | 多个 EC2，可跨 AZ |
| 容量 | 每卷最大 16 TiB | PB 级（自动扩展） |
| AZ | 单 AZ | 多 AZ |
| 操作系统 | Linux + Windows | **仅 Linux** |
| 计费 | 按 GB + IOPS | 按 GB + 吞吐量模式 |
| 协议 | 块设备 | NFS v4 |
| 使用场景 | 数据库、启动卷 | 共享存储、CMS、大数据 |

## 使用场景（Use Cases）

- **Web 服务与 CMS**：多个实例共享内容
- **大数据与分析**：共享数据集，高吞吐
- **开发环境**：CI/CD 中共享代码仓库/构建产物
- **媒体工作流**：协同编辑、渲染

## 考试要点（Exam Tips） `#exam-tip`

- **EFS = 跨 AZ 的共享文件存储**：多个 EC2 需要访问同一批文件时选它
- **仅支持 Linux**：Windows → 用 FSx for Windows File Server
- **Elastic 吞吐量** = 最适合不可预测的负载
- **生命周期管理** = 自动转到 IA 节省成本（最多 92%）
- **Access Points** = 按应用强制 UID/GID
- **Lambda + EFS** = 为 Serverless 提供持久存储（需要 VPC）
- **EFS vs EBS**：EFS = 多实例/多 AZ 共享；EBS = 单实例/单 AZ

## 易错点（Gotchas） `#gotcha`

- **仅支持 Linux**：不支持 Windows（常见陷阱题）
- **NFS 协议**：不是块存储，性能特征不同
- **IA 层有取回费**：访问不常用文件并不免费
- **生命周期管理不删除文件**，只在层级间移动
- **Lambda + EFS 会增加冷启动延迟**
- 任何变通方式都 **无法支持 Windows**，请用 **Amazon FSx**
- Bursting 吞吐量随 **文件系统大小** 增长，而不是随请求量增长

## 相关主题（Related Topics）

- [Amazon EBS](./amazon-ebs.md)：块存储
- [Amazon S3](./amazon-s3.md)：对象存储
- [Amazon EC2](../compute/amazon-ec2.md)：计算实例
- [AWS Lambda](../compute/aws-lambda.md)：Serverless 计算
- [AWS Backup](./aws-backup.md)：集中式备份管理
