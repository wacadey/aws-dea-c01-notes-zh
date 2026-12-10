# AWS DEA-C01 中文笔记：AI 助手说明

本仓库是 AWS Certified Data Engineer - Associate（DEA-C01）的中文备考笔记。

## 写作规范
- 正文用简体中文；AWS 服务名、功能名保留英文（如 Glue Crawler、Global Tables）。
- 核心概念第一次出现写成"中文（English）"，如"分区键（Partition Key）"。
- 代码、SQL、CLI、mermaid 图、指标名、API 名、数字和单位保持原样。
- 简洁、便于扫读：多用表格和要点，少写长段落。考试相关内容优先，重点写"何时用 X 而不是 Y"。
- 每个文件开头有 `**Tags:**` 行，可用标签：`#core` `#exam-tip` `#gotcha` `#important` `#hands-on`。
- 小节标题固定译法：核心功能、使用场景、考试要点、易错点、相关主题。新笔记参照 `guides/TEMPLATE.md`。
- 已过时或有误的内容直接改正，并用 `> 注：……` 说明。

## 目录与文件
- 按服务类别放入：analytics、databases、storage、compute、integration、migration、networking、security、management、developer-tools；学习资料放 guides。
- 文件名用 kebab-case 英文（如 `amazon-kinesis-streams.md`）。跨目录链接写 `../folder/file.md`。
- 单个文件超过 500 行时考虑拆分；避免跨文件重复。
- 新增或删除笔记后，同步更新 `README.md` 的"按考试领域学习"和"目录结构"两节；新增服务选型要点时同步更新 `guides/cheat-sheet.md`。

## Git
- 不要自动提交或推送，除非用户明确要求。
