---
name: "research-information-gathering"
description: "执行多渠道信息收集，包括文献检索、数据采集和专家访谈。Invoke when research plan is ready and data collection needs to begin."
---

# 信息收集 Skill

## 功能概述

本 Skill 负责执行多渠道信息收集工作，包括学术文献检索、网络信息采集、API数据获取、专家访谈等。确保收集到的信息全面、准确、可靠，为后续分析研究提供数据基础。

## 输入规范

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| researchPlan | 对象 | 是 | 调研计划文档，包含方法、任务、数据源等 |
| databases | 字符串数组 | 否 | 学术数据库列表，如知网、万方、IEEE、ACM等 |
| apis | 对象数组 | 否 | API配置信息，包含端点、认证、参数等 |
| websites | 字符串数组 | 否 | 目标网站列表 |
| experts | 对象数组 | 否 | 专家联系信息，含姓名、领域、联系方式 |
| searchQueries | 字符串数组 | 否 | 搜索查询关键词和语句 |

## 输出规范

| 字段 | 类型 | 说明 |
|------|------|------|
| literature.sources | 对象数组 | 文献来源信息，含标题、作者、出处、链接 |
| literature.citations | 对象数组 | 引用格式信息 |
| literature.fullText | 文本数组 | 全文内容（如可获取） |
| data.raw | 对象数组 | 原始数据集 |
| data.methodRecords | 对象数组 | 按 researchPlan.targetDataSchema 生成的方法条目（可包含缺失字段与缺失原因） |
| data.metadata | 对象 | 数据元信息，含来源、时间、格式等 |
| interviews.transcripts | 文本数组 | 访谈记录全文 |
| interviews.summaries | 文本数组 | 访谈要点摘要 |
| webContent.pages | 对象数组 | 网页内容，含URL、标题、正文、抓取时间 |
| collectionLog | 对象数组 | 收集日志，记录每次收集的时间、来源、状态 |

## 方法条目收集规则（强制）

- 以 researchPlan.targetDataSchema 为唯一字段标准：信息收集阶段必须直接产出 data.methodRecords，而不是仅给非结构化摘要。
- 以 requirementsDoc.seedMethods 与 requirementsDoc.searchKeywordGroups 为检索起点：
  - 对每个 seed method 至少完成 2 类检索：论文页（paper_url）与实现页（code_url）。
  - 对每个新发现的方法，必须补充到 methodRecords，并记录发现路径（来源 URL + 搜索关键词）。
- 可追溯性：每个 methodRecord 至少绑定 1 个可访问 paper_url；若 code_url 缺失，必须给出 missing_fields 与 reason。

## 性能与去重约束

- 去重：对 URL、方法名、论文标题进行去重，避免同一来源多次采集。
- 限幅：单方法检索轮次与每轮返回条目数需受控；当达到 coverageTargets 或收集到足够方法后停止扩展检索。

## 核心功能

### 1. 文献检索
- 在学术数据库中执行关键词检索
- 筛选相关度高的文献
- 提取文献元数据和引用信息
- 下载全文（如权限允许）

### 2. 网络采集
- 抓取目标网站的相关页面
- 解析页面结构提取内容
- 处理动态加载内容
- 遵守网站的 robots.txt 规则

### 3. API调用
- 调用第三方API获取结构化数据
- 处理认证和限流
- 数据格式转换和标准化
- 错误重试和容错处理

### 4. 专家访谈
- 协调访谈时间和方式
- 准备访谈提纲
- 记录访谈内容
- 整理访谈要点

### 5. 来源记录
- 详细记录所有数据来源
- 记录收集时间和方式
- 评估数据可靠性
- 建立数据溯源链

## 扩展接口

| 扩展点 | 说明 | 输入 | 输出 |
|--------|------|------|------|
| 检索策略 | 自定义搜索策略和算法 | 查询词、数据源列表 | 优化后的检索计划 |
| 数据抓取器 | 自定义网页抓取逻辑 | URL、抓取配置 | 结构化页面数据 |
| 数据验证器 | 自定义数据质量检查 | 原始数据 | 验证结果和评分 |
| 访谈模板 | 自定义访谈提纲模板 | 调研主题、专家领域 | 个性化访谈提纲 |

## 错误处理机制

| 错误类型 | 触发条件 | 处理方式 |
|----------|----------|----------|
| 数据源不可用 | 数据库/网站/API无法访问 | 记录错误，尝试备用数据源，通知用户 |
| 频率限制 | API请求过于频繁被限制 | 实施退避策略，降低请求频率，使用缓存 |
| 数据质量差 | 收集数据不符合质量标准 | 标记问题数据，触发重新收集或补充收集 |
| 权限不足 | 无法访问受保护资源 | 尝试替代方案，记录访问限制 |
| 专家访谈失败 | 无法联系到专家或访谈取消 | 寻找替代专家，调整访谈计划 |

## 使用示例

### 示例 1：技术文献收集

**输入：**
- researchPlan: 技术选型调研计划
- databases: ["IEEE Xplore", "ACM Digital Library", "arXiv", "Google Scholar"]
- searchQueries: ["message queue comparison", "Kafka vs RabbitMQ performance", "distributed messaging systems"]
- websites: ["Stack Overflow", "GitHub", "官方技术博客"]

**输出：**
- literature.sources: 50+ 篇相关论文和技术文档
- webContent.pages: 100+ 个技术讨论页面
- collectionLog: 详细的收集日志，记录每个来源的获取状态

### 示例 2：市场数据收集

**输入：**
- researchPlan: 市场分析调研计划
- apis: [{name: "行业数据API", endpoint: "...", auth: "..."}]
- websites: ["行业协会官网", "竞争对手网站", "新闻门户"]
- experts: [{name: "张教授", field: "产业经济", contact: "..."}]

**输出：**
- data.raw: 行业统计数据、市场份额数据
- interviews.transcripts: 3场专家访谈记录
- webContent.pages: 竞品分析报告、新闻报道

## 最佳实践

1. **多源验证**：同一信息应从多个独立来源收集，交叉验证
2. **实时记录**：收集过程中实时记录来源和元数据
3. **增量更新**：支持增量式收集，避免重复工作
4. **质量优先**：宁可少收集，也要确保数据质量
5. **合法合规**：遵守数据使用协议和版权规定
6. **备份机制**：重要数据应及时备份，防止丢失

## 关联 Skill

- **上游 Skill**: research-planning（调研规划）
- **下游 Skill**: research-information-processing（信息处理）
- **协作 Skill**: 可与 research-orchestrator 配合使用
