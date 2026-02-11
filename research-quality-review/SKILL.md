---
name: "research-quality-review"
description: "对调研报告进行质量检查和审核。Invoke when a research report draft is ready and quality assurance is needed before delivery."
---

# 质量审核 Skill

## 功能概述

本 Skill 负责对调研报告进行全面的质量检查，从完整性、准确性、一致性、清晰度、方法论合规性等多个维度评估报告质量，确保最终交付的成果符合专业标准。

## 输入规范

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| report | 对象 | 是 | 待审核的调研报告 |
| checkers | 字符串数组 | 否 | 需要执行的检查项目列表 |
| criteria | 对象 | 否 | 质量标准和阈值 |
| reviewers | 字符串数组 | 否 | 审核人员列表 |

## 输出规范

| 字段 | 类型 | 说明 |
|------|------|------|
| completeness.score | 数值 | 完整性评分（0-100） |
| completeness.details | 对象数组 | 完整性检查详情 |
| accuracy.score | 数值 | 准确性评分（0-100） |
| accuracy.details | 对象数组 | 准确性检查详情 |
| consistency.score | 数值 | 一致性评分（0-100） |
| consistency.details | 对象数组 | 一致性检查详情 |
| clarity.score | 数值 | 清晰度评分（0-100） |
| clarity.details | 对象数组 | 清晰度检查详情 |
| methodology.score | 数值 | 方法论评分（0-100） |
| methodology.details | 对象数组 | 方法论检查详情 |
| ethics.score | 数值 | 伦理合规评分（0-100） |
| ethics.details | 对象数组 | 伦理检查详情 |
| issues.critical | 对象数组 | 关键问题列表 |
| issues.major | 对象数组 | 主要问题列表 |
| issues.minor | 对象数组 | 次要问题列表 |
| recommendations | 对象数组 | 改进建议 |
| metrics | 对象 | 覆盖度、链接覆盖率、字段完整率等量化指标 |
| toolsCallMapping | 对象数组 | 将发现的问题映射到 tools_call.md 问题类型的对照表 |
| approvalStatus | 枚举 | 审核状态：approved（通过）/ approved_with_conditions（有条件通过）/ rejected（驳回） |

## 本项目硬性检查项（强制）

- 覆盖度：
  - 报告表格中 major methods ≥ requirementsDoc.coverageTargets.reportMajorMethodsMin（默认 20）。
  - 数据层面 unique methods ≥ requirementsDoc.coverageTargets.dataUniqueMethodsMin（默认 45）。
- 链接：
  - paper_url 覆盖率 ≥ 90%，且必须为可访问 URL。
  - code_url 若缺失必须给出 reason，并统计缺失比例。
- 字段完整：year/type/inputs/citation 完整率 ≥ 95%。
- 闭环：每条 issues.* 必须标注 issueType，并在 toolsCallMapping 中映射到 tools_call.md 对应类别（覆盖度不足/链接缺失/格式不一致等）。

## 核心功能

### 1. 完整性检查
- 检查报告是否包含所有必需章节
- 验证是否覆盖需求文档中的所有需求点
- 确认数据和图表是否完整
- 检查参考文献是否齐全

### 2. 准确性验证
- 核实数据和事实的准确性
- 验证计算和统计结果
- 检查引用和来源的正确性
- 确认术语使用的准确性

### 3. 一致性审查
- 检查报告前后逻辑是否一致
- 验证数据在不同章节的一致性
- 确认术语和定义的统一性
- 检查格式和样式的一致性

### 4. 清晰度评估
- 评估表达的清晰程度
- 检查结构是否合理易读
- 验证图表的可理解性
- 评估摘要的简明性

### 5. 方法论审核
- 验证研究方法是否恰当
- 检查数据来源的可靠性
- 评估分析方法的合理性
- 确认结论与证据的匹配度

### 6. 伦理合规检查
- 检查是否涉及敏感信息
- 验证数据使用的合规性
- 确认引用的规范性
- 检查是否存在偏见

## 扩展接口

| 扩展点 | 说明 | 输入 | 输出 |
|--------|------|------|------|
| 检查规则 | 自定义质量检查规则 | 报告、标准 | 检查结果 |
| 评分算法 | 自定义评分逻辑 | 检查结果 | 综合评分 |
| 问题分类器 | 自定义问题归类 | 问题列表 | 分类后的问题 |
| 改进建议生成器 | 自定义建议生成 | 问题、上下文 | 改进建议 |

## 错误处理机制

| 错误类型 | 触发条件 | 处理方式 |
|----------|----------|----------|
| 检查规则冲突 | 多个检查规则产生矛盾结果 | 优先级裁决，人工介入 |
| 评分异常 | 评分结果超出合理范围 | 重新计算，检查算法 |
| 无法判定 | 某些项目无法自动判定 | 标记为需人工审核 |
| 标准缺失 | 某些领域缺乏检查标准 | 使用通用标准，记录例外 |

## 使用示例

### 示例 1：技术报告审核

**输入：**
- report: 技术选型调研报告
- checkers: ["completeness", "accuracy", "consistency", "methodology"]
- criteria: {minScore: 80}

**审核结果：**
- completeness.score: 95
- accuracy.score: 88
- consistency.score: 92
- methodology.score: 90
- issues.critical: []
- issues.major: ["第3.2节数据需要更新到最新版本"]
- issues.minor: ["部分图表标题不够清晰"]
- approvalStatus: "approved_with_conditions"

### 示例 2：市场报告审核

**输入：**
- report: 市场分析报告
- checkers: ["all"]
- reviewers: ["王经理", "李总监"]

**审核结果：**
- 各维度评分均在85分以上
- issues.critical: ["竞品数据涉及商业机密，需要脱敏处理"]
- recommendations: ["增加风险分析章节", "补充数据来源说明"]
- approvalStatus: "rejected"

## 审核标准

### 完整性标准
- 所有必需章节齐全
- 覆盖需求文档全部需求点
- 数据、图表、附录完整
- 参考文献格式规范

### 准确性标准
- 数据准确无误
- 引用来源正确
- 计算结果正确
- 术语使用准确

### 一致性标准
- 逻辑前后一致
- 数据前后一致
- 术语统一
- 格式统一

### 清晰度标准
- 表达清晰易懂
- 结构合理
- 图表清晰
- 摘要简明

### 方法论标准
- 方法选择恰当
- 数据来源可靠
- 分析合理
- 结论有据

## 最佳实践

1. **多轮审核**：重要报告应经过初审、复审、终审多轮审核
2. **交叉审核**：不同审核人员从不同角度审核
3. **问题分级**：区分关键、主要、次要问题，优先处理关键问题
4. **改进追踪**：建立问题改进追踪机制
5. **标准更新**：定期更新审核标准，适应新要求
6. **反馈闭环**：将审核发现反馈到流程改进

## 关联 Skill

- **上游 Skill**: research-report-writing（报告撰写）
- **下游 Skill**: research-delivery（成果交付）
- **协作 Skill**: 可与 research-orchestrator 配合使用
