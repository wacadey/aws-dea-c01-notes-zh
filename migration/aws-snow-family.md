# AWS Snow Family

**Tags:** `#core` `#exam-tip`

当通过互联网传输太慢、太贵或不可行时，用于 **离线数据传输（offline data transfer）** 和 **边缘计算（edge computing）** 的物理设备。经验法则：**如果在线迁移需要 >1 周，考虑 Snow 设备**。

> 注：Snow Family 设备阵容已有较大变化：**Snowmobile 已停用**；**Snowcone** 以及上一代 Snowball Edge（80 TB 存储优化型、旧款计算优化型）已 **停止新订购**，当前存储优化型为 **210 TB** 的新一代设备。下文保留旧设备内容以便应对考题中的经典说法，实际可订购的型号以 AWS 官网为准。

## 设备对比（Device Comparison） `#exam-tip`

| 特性 | Snowcone | Snowball Edge Storage Optimized | Snowball Edge Compute Optimized | Snowmobile |
|---|---|---|---|---|
| **存储** | 8 TB HDD / 14 TB SSD | **80 TB** HDD | 块存储 + 兼容 S3 的对象存储 | **100 PB** |
| **计算** | 有限 | 40 vCPU，1 TB SSD | **52 vCPU**，可选 GPU | N/A |
| **传输方式** | 寄送设备或 **DataSync** | 寄送设备 | 寄送设备 | **45 英尺集装箱** |
| **集群** | 否 | **是**（可机架安装） | **是** | 否 |
| **边缘计算** | 基础 | 支持 | **高级**（ML、视频） | 否 |
| **适用场景** | 小规模远程传输 | **大规模** 数据迁移 | 边缘计算 + 数据 | **EB 级**（单一地点 >10 PB） |

> 注：原表 Snowcone 存储写作"8-14 TB SSD"不准确，实际是 8 TB HDD 版和 14 TB SSD 版两种。

## Snowcone
- **最小** 的设备：8 TB HDD 或 14 TB SSD
- **离线**：把设备寄回 AWS
- **在线**：使用设备上的 **AWS DataSync** 代理
- 适合：偏远/断网地点、小规模传输

> 注：Snowcone 已停止新订购。

## Snowball Edge `#core`

### 存储优化型（Storage Optimized）
- **80 TB** 可用 HDD + 1 TB SSD
- 40 vCPU，最高 40 Gb 网络
- 大规模数据迁移、本地存储

> 注：80 TB 版已停止新订购，当前存储优化型设备为 210 TB。

### 计算优化型（Compute Optimized）
- 52 vCPU，可选 **GPU**（ML、视频分析）
- 块存储和兼容 S3 的对象存储
- 在断网环境中做高级边缘计算

### 关键细节（Key Details） `#exam-tip`
- 设备可 **机架安装并组成集群**
- 可在分散的多个地点迁移最多 **10 PB** 数据
- **不能直接传到 S3 Glacier** —— 必须先落到 S3，再用生命周期策略
- 可在边缘运行 **EC2 实例** 和 **Lambda 函数**

## Snowmobile
- 每个集装箱 **100 PB** —— **EB 级** 传输
- 由半挂卡车牵引的 **45 英尺加固集装箱**
- 用于单一地点 **10 PB 或以上** 的数据
- 较小/分散的数据集（<10 PB）→ 改用 **Snowball**

> 注：Snowmobile 已停用，不再提供。现在超大规模数据迁移可以用多台 Snowball Edge，或通过 Direct Connect 等在线方式传输。

## 推荐策略（Recommended Strategy） `#exam-tip`

```mermaid
graph LR
    Historical[Historical Data] -->|Snowball/Snowmobile| S3[Amazon S3]
    S3 -->|Lifecycle Policy| Glacier[S3 Glacier]
    RealTime[Real-Time Data] -->|After migration| Kinesis[Amazon Kinesis<br/>Data Streams]
```

1. 用 **Snowball** 把批量历史数据传到 S3
2. 迁移后用 **Kinesis** 接入实时数据
3. 用 **S3 生命周期策略** 归档到 Glacier

## Snow Family 选型指南（Selection Guide） `#exam-tip`

| 数据量 | 地点 | 网络连接 | 推荐 |
|---|---|---|---|
| < 14 TB | 偏远 | 受限/无 | **Snowcone** |
| 14 TB - 10 PB | 分散 | 受限 | **Snowball Edge** |
| > 10 PB | 单一地点 | 任意 | **Snowmobile** |
| 任意大小 | 任意 | 良好（>1 Gbps） | **DataSync**（在线） |

> 注：Snowcone 和 Snowmobile 已不可订购，上表仅反映传统考点；实际选型主要在 Snowball Edge 和在线传输（DataSync 等）之间。

## 安全（Security） `#important`
- **端到端加密**（256 位）
- **防篡改** 外壳
- 使用 **AWS KMS** 管理加密密钥
- 通过 E Ink 电子墨水运单标签跟踪 **监管链（chain of custody）**

## 考试要点（Exam Tips） `#exam-tip`

- **"离线传输"** 或 **"网络连接受限"** → **Snow Family**
- **"在线传输需要超过 1 周"** → Snow 设备
- **"EB 级"** → **Snowmobile**（已停用，见上方注）
- **"边缘计算"** 且需要 GPU → **Snowball Edge Compute Optimized**
- **不能直接传到 Glacier** —— 先到 S3，再用生命周期策略
- Snowcone 支持用 **DataSync** 做在线传输
- **10 PB 分界线**：以下用 Snowball，以上用 Snowmobile
- 历史数据走 Snowball + 实时数据走 Kinesis = **常见模式**

## 易错点（Gotchas） `#gotcha`

- **不能直接传到 S3 Glacier** —— 必须 S3 → 生命周期 → Glacier
- Snowcone **不支持** 集群
- Snowmobile 只适用于 **单一地点** 且 10 PB 以上
- **不适用于持续复制** —— 一次性或周期性传输
- 订购和寄送设备需要一定的前置时间
- Snowball Edge 存储优化型 ≠ 计算优化型 —— 规格不同

## 相关主题（Related Topics）
- [Amazon S3](../storage/amazon-s3.md) - 主要落地位置
- [AWS DataSync](./aws-datasync.md) - 在线替代方案
- [AWS DMS](./aws-dms.md) - 数据库迁移
