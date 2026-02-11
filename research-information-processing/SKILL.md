---
name: "research-information-processing"
description: "清洗、整理和结构化收集到的原始信息。Invoke after information gathering to prepare data for analysis."
---

# 信息处理 Skill

## 功能概述

本 Skill 负责对收集到的原始信息进行清洗、整理和结构化处理。通过去重、标准化、实体提取、关系构建等操作，将原始数据转化为可供分析研究的高质量结构化数据。

## 输入规范

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| collectedData | 对象 | 是 | 信息收集阶段输出的原始数据 |
| deduplication | 布尔 | 否 | 是否执行去重，默认 true |
| normalization | 布尔 | 否 | 是否执行标准化，默认 true |
| enrichment | 布尔 | 否 | 是否执行数据富化，默认 false |
| categorization | 布尔 | 否 | 是否执行分类，默认 true |

## 输出规范

| 字段 | 类型 | 说明 |
|------|------|------|
| cleaned.literature | 对象数组 | 清洗后的文献数据 |
| cleaned.data | 对象数组 | 清洗后的数据集 |
| cleaned.interviews | 对象数组 | 清洗后的访谈记录 |
| structured.methodRecords | 对象数组 | 去重、补全与规范化后的方法条目（对齐 researchPlan.targetDataSchema） |
| structured.entities | 对象数组 | 提取的实体及其属性 |
| structured.relationships | 对象数组 | 实体间的关系网络 |
| structured.taxonomy | 对象 | 分类体系和标签 |
| indexed.fullTextIndex | 对象 | 全文检索索引 |
| indexed.metadataIndex | 对象 | 元数据索引 |
| indexed.keywordIndex | 对象 | 关键词索引 |
| validationReport | 对象 | 字段完整率、URL 合法性、覆盖度与缺失原因统计 |
| qualityReport.originalCount | 整数 | 原始数据量 |
| qualityReport.processedCount | 整数 | 处理后数据量 |
| qualityReport.removedCount | 整数 | 移除的数据量 |
| qualityReport.qualityScore | 数值 | 质量评分（0-100） |

## 结构化与门禁规则（强制）

- 对齐规划：必须以 researchPlan.targetDataSchema 为结构模板输出 structured.methodRecords。
- 去重合并：
  - 方法名/别名去重合并（例如 Cellpose v2/v3）。
  - 同一论文多 URL 指向时，保留权威链接并记录重定向。
- URL 校验：paper_url 必须为 https URL；code_url 若存在也必须为 https URL。
- 覆盖度门禁：若 unique methods < requirementsDoc.coverageTargets.dataUniqueMethodsMin（默认 15），必须输出 validationReport.coverageStatus=insufficient，并要求流程回退到信息收集阶段补齐。

## 核心功能

### 1. 数据清洗
- 去除重复和冗余数据
- 识别并处理错误数据
- 填充缺失值或标记缺失
- 统一数据格式和单位

### 2. 格式标准化
- 统一日期时间格式
- 标准化命名规范
- 统一编码格式（UTF-8）
- 规范化文本内容

### 3. 实体提取
- 识别人名、机构、地点等命名实体
- 提取关键术语和概念
- 识别时间、数量等数值实体
- 建立实体属性档案

### 4. 关系构建
- 分析实体间的关联关系
- 构建关系网络图谱
- 识别层级和从属关系
- 标注关系类型和强度

### 5. 分类索引
- 建立主题分类体系
- 自动标注内容标签
- 构建多维度索引
- 支持全文检索

## 扩展接口

| 扩展点 | 说明 | 输入 | 输出 |
|--------|------|------|------|
| 清洗规则 | 自定义数据清洗逻辑 | 原始数据、规则配置 | 清洗后数据 |
| 实体提取器 | 自定义实体识别算法 | 文本内容 | 实体列表 |
| 关系识别器 | 自定义关系抽取逻辑 | 文本、实体列表 | 关系列表 |
| 分类器 | 自定义内容分类模型 | 内容、分类体系 | 分类结果 |

## 错误处理机制

| 错误类型 | 触发条件 | 处理方式 |
|----------|----------|----------|
| 数据格式异常 | 数据格式不符合预期 | 尝试自动修复，无法修复则标记并跳过 |
| 编码问题 | 文本编码不一致或损坏 | 统一转换为 UTF-8，失败则记录并跳过 |
| 实体识别失败 | 无法识别关键实体 | 使用规则匹配或人工标注补充 |
| 分类不明确 | 内容无法明确归类 | 标记为待分类，或归入综合类别 |
| 索引构建失败 | 索引创建过程中出错 | 分批次重试，记录失败项 |

## 使用示例

### 示例 1：技术文献处理

**输入：**
- collectedData: 收集到的技术论文和文档
- deduplication: true
- normalization: true
- categorization: true

**处理过程：**
1. 去重：识别并合并重复的论文引用
2. 标准化：统一作者姓名格式、日期格式
3. 实体提取：识别技术术语、产品名称、公司名称
4. 分类：按技术领域、应用场景分类

**输出：**
- cleaned.literature: 去重后的 45 篇文献
- structured.entities: 120+ 个技术实体
- structured.taxonomy: 技术分类体系
- qualityReport: 质量评分 92/100

### 示例 2：访谈记录处理

**输入：**
- collectedData: 专家访谈录音转录文本
- enrichment: true

**处理过程：**
1. 文本清洗：去除语气词、重复内容
2. 分段标记：按话题分段，标记时间戳
3. 要点提取：识别关键观点和结论
4. 实体标注：标记提及的人物、机构、数据

**输出：**
- cleaned.interviews: 结构化的访谈记录
- structured.entities: 访谈中提及的关键实体
- indexed: 可检索的访谈内容索引

## 最佳实践

1. **保留原始数据**：处理前备份原始数据，便于追溯
2. **可逆操作**：处理步骤应可记录和回滚
3. **渐进处理**：复杂处理分步骤执行，便于调试
4. **质量监控**：每个处理阶段都应输出质量报告
5. **人工审核**：关键数据应保留人工审核环节
6. **版本管理**：处理后的数据应版本化管理

## 关联 Skill

- **上游 Skill**: research-information-gathering（信息收集）
- **下游 Skill**: research-analysis（分析研究）
- **协作 Skill**: 可与 research-orchestrator 配合使用
