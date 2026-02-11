---
name: "research-analysis"
description: "对处理后的信息进行深度分析，提取洞察和结论。Invoke when processed data is ready and deep analysis is needed to generate insights."
---

# 分析研究 Skill

## 功能概述

本 Skill 负责对处理后的信息进行深度分析，运用描述性、诊断性、预测性和规范性分析方法，从数据中提取有价值的洞察，形成研究结论和建议。

## 输入规范

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| processedData | 对象 | 是 | 信息处理阶段输出的结构化数据 |
| techniques | 字符串数组 | 否 | 分析技术列表，如统计分析、文本挖掘、对比分析等 |
| depth | 枚举 | 否 | 分析深度：surface（表面）/ deep（深入）/ comprehensive（全面），默认 deep |
| focusAreas | 字符串数组 | 否 | 重点分析的领域或维度 |

## 输出规范

| 字段 | 类型 | 说明 |
|------|------|------|
| descriptive.statistics | 对象 | 描述性统计结果 |
| descriptive.patterns | 对象数组 | 识别出的模式和规律 |
| descriptive.trends | 对象数组 | 趋势分析结果 |
| diagnostic.rootCauses | 对象数组 | 根本原因分析 |
| diagnostic.correlations | 对象数组 | 相关性分析结果 |
| diagnostic.anomalies | 对象数组 | 异常检测结果 |
| predictive.forecasts | 对象数组 | 预测结果和置信区间 |
| predictive.scenarios | 对象数组 | 情景分析结果 |
| prescriptive.recommendations | 对象数组 | 建议方案 |
| prescriptive.actionPlans | 对象数组 | 行动计划 |
| insights.keyFindings | 对象数组 | 关键发现 |
| insights.implications | 对象数组 | 影响分析 |
| insights.limitations | 字符串数组 | 研究局限性说明 |

## 核心功能

### 1. 描述性分析
- 统计数据的集中趋势和离散程度
- 识别数据分布特征
- 发现数据中的模式和规律
- 可视化数据特征

### 2. 诊断性分析
- 分析问题的根本原因
- 识别变量间的相关性
- 检测数据异常和离群点
- 追溯问题来源

### 3. 预测性分析
- 基于历史数据预测未来趋势
- 构建情景分析模型
- 评估预测的不确定性
- 提供置信区间

### 4. 规范性分析
- 基于分析结果提出建议
- 制定可执行的行动计划
- 评估不同方案的优劣
- 提供决策支持

### 5. 洞察提炼
- 从分析结果中提取核心洞察
- 评估洞察的重要性和可信度
- 分析洞察的业务影响
- 形成 actionable 的结论

## 扩展接口

| 扩展点 | 说明 | 输入 | 输出 |
|--------|------|------|------|
| 分析算法 | 自定义分析方法和模型 | 数据、配置参数 | 分析结果 |
| 洞察生成器 | 自定义洞察提取逻辑 | 分析结果集合 | 洞察列表 |
| 可视化生成器 | 自定义图表和图形 | 分析结果 | 可视化对象 |
| 预测模型 | 自定义预测算法 | 历史数据 | 预测结果 |

## 错误处理机制

| 错误类型 | 触发条件 | 处理方式 |
|----------|----------|----------|
| 数据不足 | 数据量不足以支撑分析 | 降低分析深度，或建议补充数据收集 |
| 分析方法不适用 | 选定方法不适合数据特征 | 建议更换分析方法 |
| 计算错误 | 分析过程中出现计算异常 | 检查数据质量，重试或跳过 |
| 洞察不明确 | 无法形成清晰的洞察 | 深化分析或扩大数据范围 |
| 预测偏差大 | 预测结果与实际偏差过大 | 检查模型假设，考虑多模型对比 |

## 使用示例

### 示例 1：技术对比分析

**输入：**
- processedData: 结构化后的技术文献和测试数据
- techniques: ["对比分析", "性能评估", "趋势分析"]
- focusAreas: ["性能", "可靠性", "社区活跃度"]

**分析过程：**
1. 描述性分析：统计各技术的文档数量、版本迭代频率
2. 诊断性分析：分析性能差异的根本原因
3. 预测性分析：预测技术发展趋势
4. 规范性分析：给出选型建议

**输出：**
- descriptive.statistics: 各维度的统计数据
- diagnostic.rootCauses: 性能差异的原因分析
- predictive.trends: 技术发展趋势预测
- prescriptive.recommendations: 针对不同场景的选型建议
- insights.keyFindings: 5个关键发现

### 示例 2：市场分析

**输入：**
- processedData: 市场数据和竞品信息
- techniques: ["竞争分析", "SWOT分析", "趋势预测"]
- depth: "comprehensive"

**分析过程：**
1. 市场规模和增长率分析
2. 竞争格局和市场份额分析
3. 用户需求和痛点分析
4. 机会和威胁识别

**输出：**
- descriptive.patterns: 市场增长模式
- diagnostic.correlations: 因素相关性分析
- predictive.scenarios: 三种市场发展情景
- prescriptive.actionPlans: 市场进入策略
- insights.implications: 战略影响分析

## 最佳实践

1. **方法匹配**：选择与数据特征和分析目标匹配的方法
2. **多维度分析**：从多个角度分析问题，避免单一视角偏差
3. **数据验证**：分析结果应与原始数据交叉验证
4. **不确定性量化**：对预测和推断给出置信度评估
5. ** actionable**：洞察应转化为可执行的建议
6. **局限性说明**：明确分析的局限性和假设条件

## 关联 Skill

- **上游 Skill**: research-information-processing（信息处理）
- **下游 Skill**: research-report-writing（报告撰写）
- **协作 Skill**: 可与 research-orchestrator 配合使用
