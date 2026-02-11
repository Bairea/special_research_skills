# 专题调研 Skills 系统 - 完整流程说明文档

## 目录

1. [系统概述](#系统概述)
2. [工作流程](#工作流程)
3. [技能模块详解](#技能模块详解)
4. [数据流与衔接机制](#数据流与衔接机制)
5. [扩展与定制化](#扩展与定制化)
6. [使用指南](#使用指南)
7. [最佳实践](#最佳实践)

---

## 系统概述

### 什么是专题调研 Skills 系统

专题调研 Skills 系统是一套面向人工智能系统的模块化调研工具集，涵盖从需求分析到成果交付的完整调研生命周期。系统将调研流程分解为 8 个独立但衔接紧密的技能模块，通过统一的协调器进行流程管理。

### 核心设计理念

- **模块化**：每个阶段独立封装，职责清晰
- **可扩展**：支持自定义扩展和主题适配
- **可复用**：技能模块可在不同调研项目中复用
- **标准化**：统一的输入输出规范和数据格式
- **智能化**：支持自适应流程和智能决策

### 适用场景

- 技术选型与评估调研
- 市场分析与竞品研究
- 政策法规与行业研究
- 学术研究综述
- 用户需求与体验研究

---

## 工作流程

### 完整流程图

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         专题调研全生命周期流程                                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐  │
│  │ 1.需求分析   │───▶│ 2.调研规划   │───▶│ 3.信息收集   │───▶│ 4.信息处理   │  │
│  │   Skill     │    │   Skill     │    │   Skill     │    │   Skill     │  │
│  └─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘  │
│        │                  │                  │                  │           │
│        ▼                  ▼                  ▼                  ▼           │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐  │
│  │ 输入:主题    │    │ 输入:需求    │    │ 输入:规划    │    │ 输入:原始    │  │
│  │    背景      │    │    文档      │    │    方案      │    │    数据      │  │
│  │ 输出:需求    │    │ 输出:调研    │    │ 输出:结构化  │    │ 输出:清洗后  │  │
│  │    文档      │    │    计划      │    │    数据      │    │    数据      │  │
│  └─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘  │
│                                                                             │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐  │
│  │ 5.分析研究   │───▶│ 6.报告撰写   │───▶│ 7.质量审核   │───▶│ 8.成果交付   │  │
│  │   Skill     │    │   Skill     │    │   Skill     │    │   Skill     │  │
│  └─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘  │
│        │                  │                  │                  │           │
│        ▼                  ▼                  ▼                  ▼           │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐  │
│  │ 输入:清洗    │    │ 输入:分析    │    │ 输入:报告    │    │ 输入:审核    │  │
│  │    后数据    │    │    结果      │    │    草稿      │    │    通过报告  │  │
│  │ 输出:研究    │    │ 输出:调研    │    │ 输出:审核    │    │ 输出:最终    │  │
│  │    结论      │    │    报告      │    │    意见      │    │    成果      │  │
│  └─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘  │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 流程执行模式

#### 1. 顺序模式（Sequential）
- 各阶段依次执行，前一阶段完成后才启动下一阶段
- 适用于资源有限、需要严格控制的场景
- 默认执行模式

#### 2. 并行模式（Parallel）
- 支持无依赖的阶段并行执行
- 适用于时间紧迫、资源充足的场景
- 例如：文献检索和专家访谈可同时进行

#### 3. 自适应模式（Adaptive）
- 根据执行反馈动态调整流程
- 适用于复杂、不确定性高的调研
- 例如：发现数据不足时自动返回收集阶段

---

## 技能模块详解

### 模块清单

| 序号 | 技能名称 | 核心功能 | 触发条件 |
|------|----------|----------|----------|
| 1 | research-requirement-analysis | 需求分析 | 启动新调研项目时 |
| 2 | research-planning | 调研规划 | 需求明确后 |
| 3 | research-information-gathering | 信息收集 | 计划确定后 |
| 4 | research-information-processing | 信息处理 | 数据收集完成后 |
| 5 | research-analysis | 分析研究 | 数据处理完成后 |
| 6 | research-report-writing | 报告撰写 | 分析完成后 |
| 7 | research-quality-review | 质量审核 | 报告初稿完成后 |
| 8 | research-delivery | 成果交付 | 审核通过后 |
| 9 | research-orchestrator | 流程协调 | 需要全流程管理时 |

### 各模块详细说明

#### 1. 需求分析（research-requirement-analysis）

**功能**：分析调研需求，明确目标、范围和关键问题

**输入**：
- topic: 调研主题
- background: 背景信息
- stakeholders: 利益相关方
- constraints: 约束条件

**输出**：
- objectives: 调研目标
- scope: 调研范围
- keyQuestions: 关键问题
- successCriteria: 成功标准
- risks: 潜在风险

**关键特性**：
- 支持 SMART 目标提炼
- 自动识别范围边界
- 风险预警机制

#### 2. 调研规划（research-planning）

**功能**：制定详细的调研执行计划

**输入**：
- requirementsDoc: 需求文档
- availableMethods: 可用方法
- resources: 可用资源

**输出**：
- methodology: 研究方法
- workBreakdown: 工作分解
- schedule: 时间安排
- resourceAllocation: 资源分配

**关键特性**：
- 智能方法推荐
- 任务依赖管理
- 里程碑设定

#### 3. 信息收集（research-information-gathering）

**功能**：执行多渠道信息收集

**输入**：
- researchPlan: 调研计划
- dataSources: 数据源配置
- searchQueries: 搜索查询

**输出**：
- literature: 文献资料
- data: 结构化数据
- interviews: 访谈记录
- webContent: 网络内容

**关键特性**：
- 多源数据整合
- 来源自动记录
- 质量初步筛选

#### 4. 信息处理（research-information-processing）

**功能**：清洗、整理和结构化原始信息

**输入**：
- collectedData: 收集的原始数据
- processingConfig: 处理配置

**输出**：
- cleaned: 清洗后数据
- structured: 结构化数据
- indexed: 索引数据
- qualityReport: 质量报告

**关键特性**：
- 智能去重算法
- 实体关系提取
- 多维度索引

#### 5. 分析研究（research-analysis）

**功能**：深度分析，提取洞察和结论

**输入**：
- processedData: 处理后的数据
- techniques: 分析技术
- depth: 分析深度

**输出**：
- descriptive: 描述性分析
- diagnostic: 诊断性分析
- predictive: 预测性分析
- prescriptive: 规范性分析
- insights: 核心洞察

**关键特性**：
- 多维度分析方法
- 趋势预测能力
- 建议生成

#### 6. 报告撰写（research-report-writing）

**功能**：生成结构化的调研报告

**输入**：
- analysisResults: 分析结果
- requirementsDoc: 需求文档
- format: 报告格式

**输出**：
- report: 完整报告
- executiveSummary: 执行摘要
- sections: 各章节内容
- references: 参考文献

**关键特性**：
- 多格式输出
- 模板支持
- 版本管理

#### 7. 质量审核（research-quality-review）

**功能**：全面检查报告质量

**输入**：
- report: 待审核报告
- checkers: 检查项目
- criteria: 质量标准

**输出**：
- completeness: 完整性评分
- accuracy: 准确性评分
- consistency: 一致性评分
- clarity: 清晰度评分
- methodology: 方法论评分
- approvalStatus: 审核状态

**关键特性**：
- 多维度质量评估
- 问题分级管理
- 改进建议生成

#### 8. 成果交付（research-delivery）

**功能**：多格式交付和分发

**输入**：
- approvedReport: 审核通过的报告
- formats: 交付格式
- recipients: 接收方
- channels: 交付渠道

**输出**：
- documents: 生成文档
- presentations: 演示文稿
- datasets: 数据集
- deliveryLog: 交付日志

**关键特性**：
- 多格式生成
- 访问控制
- 交付追踪

---

## 数据流与衔接机制

### 统一数据总线

调研流程中各 Skill 通过标准数据格式进行数据传递：

| 数据类型 | 说明 | 主要字段 |
|----------|------|----------|
| RequirementDoc | 需求文档 | objectives, scope, keyQuestions, successCriteria, coverageTargets, seedMethods, searchKeywordGroups |
| ResearchPlan | 调研计划 | methodology, workBreakdown, schedule, resources, targetDataSchema, acceptanceCriteria |
| DataContainer | 数据容器 | raw, methodRecords, processed, validationReport, analyzed, metadata |
| ResearchReport | 调研报告 | metadata, content, findings, recommendations, methodsTable, references(含URL) |

### 阶段间数据传递

```
需求分析 ──[RequirementDoc]──▶ 调研规划
                                  │
                                  ▼
调研规划 ──[ResearchPlan]──▶ 信息收集
                                  │
                                  ▼
信息收集 ──[RawData]──▶ 信息处理
                           │
                           ▼
信息处理 ──[ProcessedData]──▶ 分析研究
                                 │
                                 ▼
分析研究 ──[AnalysisResults]──▶ 报告撰写
                                   │
                                   ▼
报告撰写 ──[ReportDraft]──▶ 质量审核
                               │
                               ▼
质量审核 ──[ApprovedReport]──▶ 成果交付
```

### 门禁与回退（质量闭环）

- 信息处理完成后：若覆盖度或 URL 校验不达标，回退到信息收集补齐。
- 质量审核完成后：若未通过硬性检查项，回退到报告撰写或信息收集，直至满足验收条款。

### 事件驱动机制

| 事件类型 | 触发时机 | 订阅者 |
|----------|----------|--------|
| 需求已分析 | 需求分析完成 | 调研规划 Skill |
| 计划已创建 | 调研计划完成 | 信息收集 Skill |
| 数据已收集 | 信息收集完成 | 信息处理 Skill |
| 数据已处理 | 信息处理完成 | 分析研究 Skill |
| 分析已完成 | 分析研究完成 | 报告撰写 Skill |
| 草稿已创建 | 报告初稿完成 | 质量审核 Skill |
| 审核已完成 | 质量审核完成 | 成果交付 Skill |
| 已交付 | 成果交付完成 | 外部系统 |

---

## 扩展与定制化

### 主题适配器模式

不同调研主题可通过适配器进行定制化配置：

| 适配器类型 | 适用场景 | 定制内容 |
|------------|----------|----------|
| 技术调研适配器 | 技术评估、选型 | 增加专利数据库、GitHub分析 |
| 市场调研适配器 | 市场分析、竞品 | 增加行业报告、消费者调研 |
| 政策调研适配器 | 政策分析、法规 | 增加政府数据源、法律数据库 |
| 学术调研适配器 | 学术研究、综述 | 增加学术数据库、引文分析 |

### 插件扩展机制

| 插件类型 | 功能说明 | 接入点 |
|----------|----------|--------|
| AI辅助插件 | 智能分析和内容生成 | 数据处理、报告撰写 |
| 可视化插件 | 高级图表和交互 | 分析研究、报告撰写 |
| 协作插件 | 团队协作和评审 | 全流程 |
| 自动化插件 | 任务自动执行 | 信息收集、成果交付 |

### 自定义扩展示例

```yaml
# 技术调研适配器配置
adapter: technology-research
config:
  dataSources:
    - arxiv
    - github
    - patents
    - tech-blogs
  analysisMethods:
    - trend-analysis
    - competitive-analysis
  reportTemplate: technical-assessment
```

---

## 使用指南

### 快速开始

#### 方式一：使用协调器（推荐）

```yaml
# 启动完整调研流程
topic: "企业级消息队列技术选型"
background: "公司现有系统需要引入消息队列..."
mode: "sequential"
stakeholders:
  - name: "技术委员会"
    role: "decision-maker"
```

#### 方式二：分阶段使用

```yaml
# 仅执行需求分析
stage: "research-requirement-analysis"
input:
  topic: "新能源汽车充电服务市场分析"
  background: "公司计划进入充电服务领域..."
```

### 配置选项

```yaml
# 完整配置示例
config:
  # 执行模式
  mode: "adaptive"
  
  # 跳过的阶段
  skipStages: []
  
  # 重试配置
  retry:
    maxAttempts: 3
    backoff: "exponential"
  
  # 超时配置
  timeout:
    requirement-analysis: "2d"
    planning: "1d"
    information-gathering: "5d"
    information-processing: "2d"
    analysis: "3d"
    report-writing: "3d"
    quality-review: "2d"
    delivery: "1d"
  
  # 通知配置
  notifications:
    onStageComplete: true
    onFailure: true
    onCompletion: true
```

### 常用命令

| 命令 | 说明 |
|------|------|
| `start research` | 启动完整调研流程 |
| `analyze requirements` | 执行需求分析 |
| `create plan` | 创建调研计划 |
| `gather information` | 收集信息 |
| `process data` | 处理数据 |
| `analyze data` | 分析数据 |
| `write report` | 撰写报告 |
| `review quality` | 质量审核 |
| `deliver` | 成果交付 |
| `check status` | 查看执行状态 |

---

## 最佳实践

### 流程管理

1. **明确目标**：启动前确保调研目标清晰明确
2. **合理规划**：根据资源和时间选择合适的执行模式
3. **监控进度**：定期检查执行进度，及时发现异常
4. **灵活调整**：根据实际情况调整流程和资源配置
5. **文档记录**：完整记录执行过程和决策依据
6. **复盘总结**：完成后进行复盘，持续改进流程

### 数据质量

1. **多源验证**：同一信息应从多个独立来源收集
2. **实时记录**：收集过程中实时记录来源和元数据
3. **质量优先**：宁可少收集，也要确保数据质量
4. **合法合规**：遵守数据使用协议和版权规定

### 报告撰写

1. **以读者为中心**：根据目标读者调整报告深度和表达方式
2. **金字塔结构**：重要内容前置，细节后置
3. **数据支撑**：观点必须有数据支撑，避免主观臆断
4. **可视化优先**：复杂数据用图表呈现，提高可读性

### 质量保障

1. **多轮审核**：重要报告应经过初审、复审、终审多轮审核
2. **交叉审核**：不同审核人员从不同角度审核
3. **问题分级**：区分关键、主要、次要问题，优先处理关键问题
4. **改进追踪**：建立问题改进追踪机制

---

## 附录

### A. 技能模块文件位置

```
skills/
├── research-requirement-analysis/SKILL.md
├── research-planning/SKILL.md
├── research-information-gathering/SKILL.md
├── research-information-processing/SKILL.md
├── research-analysis/SKILL.md
├── research-report-writing/SKILL.md
├── research-quality-review/SKILL.md
├── research-delivery/SKILL.md
└── research-orchestrator/SKILL.md
```

### B. 版本历史

| 版本 | 日期 | 更新内容 |
|------|------|----------|
| 1.0.0 | 2024-01 | 初始版本，包含8个核心技能模块 |

### C. 反馈与支持

如有问题或建议，请通过以下方式反馈：
- 提交 Issue
- 联系维护团队
- 参与社区讨论

---

**文档版本**: 1.0.0  
**最后更新**: 2024-01-15  
**维护团队**: AI Research Team
