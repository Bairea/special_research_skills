---
name: "research-orchestrator"
description: "协调和管理完整的专题调研流程，串联各阶段 Skill 的执行。Invoke when a complete research project needs to be managed from start to finish."
---

# 调研流程协调器 Skill

## 功能概述

本 Skill 作为专题调研流程的总协调器，负责串联和管理从需求分析到成果交付的全流程。通过统一的流程控制、数据传递和状态管理，确保各阶段 Skill 有序执行，调研项目顺利推进。

## 输入规范

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| topic | 字符串 | 是 | 调研主题 |
| background | 文本 | 否 | 调研背景信息 |
| mode | 枚举 | 否 | 执行模式：sequential（顺序）/ parallel（并行）/ adaptive（自适应），默认 sequential |
| config | 对象 | 否 | 流程配置选项 |
| config.skipStages | 字符串数组 | 否 | 需要跳过的阶段 |
| config.customHandlers | 对象 | 否 | 自定义处理器 |
| stakeholders | 对象数组 | 否 | 利益相关方信息 |

## 输出规范

| 字段 | 类型 | 说明 |
|------|------|------|
| projectId | 字符串 | 项目唯一标识 |
| status | 枚举 | 项目状态：running / completed / failed / paused |
| currentStage | 字符串 | 当前执行阶段 |
| progress | 数值 | 整体进度百分比（0-100） |
| stages | 对象数组 | 各阶段执行状态和结果 |
| deliverables | 对象 | 最终交付物集合 |
| logs | 对象数组 | 执行日志 |
| metrics | 对象 | 执行指标统计 |

## 核心功能

### 1. 流程编排
- 定义标准调研流程（8个阶段）
- 支持顺序、并行、自适应执行模式
- 管理阶段间的依赖关系
- 支持流程分支和回退

### 2. 数据传递
- 管理阶段间的数据流转
- 数据格式转换和验证
- 中间结果缓存和版本控制
- 数据溯源和审计

### 3. 状态管理
- 跟踪各阶段执行状态
- 管理全局项目状态
- 处理异常和中断恢复
- 支持暂停和继续

### 4. 事件驱动
- 监听各阶段完成事件
- 触发下一阶段执行
- 处理异步任务协调
- 支持外部事件接入

### 5. 监控告警
- 监控执行进度
- 检测异常和超时
- 发送进度通知
- 生成执行报告

## 标准流程定义

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           专题调研标准流程                                   │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  Phase 1: 需求分析 (research-requirement-analysis)                          │
│     ↓                                                                       │
│  Phase 2: 调研规划 (research-planning)                                      │
│     ↓                                                                       │
│  Phase 3: 信息收集 (research-information-gathering)                         │
│     ↓                                                                       │
│  Phase 4: 信息处理 (research-information-processing)                        │
│     ↓                                                                       │
│  Phase 5: 分析研究 (research-analysis)                                      │
│     ↓                                                                       │
│  Phase 6: 报告撰写 (research-report-writing)                                │
│     ↓                                                                       │
│  Phase 7: 质量审核 (research-quality-review)                                │
│     ↓ [审核不通过时返回 Phase 6]                                             │
│  Phase 8: 成果交付 (research-delivery)                                      │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

## 门禁与回退策略（强制）

- Phase 4 门禁（信息处理完成后）：
  - 若 validationReport.coverageStatus=insufficient 或 unique methods 未达 requirementsDoc.coverageTargets.dataUniqueMethodsMin，则必须回退到 Phase 3（信息收集）补齐。
  - 若 paper_url 覆盖率不足或 URL 校验失败，则必须回退到 Phase 3 修复链接。
- Phase 7 门禁（质量审核完成后）：
  - 若 approvalStatus 不是 approved，则必须按 issues 列表回退到 Phase 6（报告撰写）或 Phase 3（信息收集），直至满足硬性检查项。

## 路径与工具调用规范（强制）

- 文件路径必须使用 Linux 绝对路径（以 / 开头），禁止反斜杠路径。
- 若需要编写脚本或处理路径，优先使用 Python 的 pathlib 表达路径拼接与规范化。

## 执行模式

### 顺序模式（Sequential）
- 各阶段按顺序依次执行
- 前一阶段完成后才启动下一阶段
- 适用于资源有限、需要严格控制的场景
- 默认模式

### 并行模式（Parallel）
- 支持无依赖的阶段并行执行
- 如：文献检索和专家访谈可同时进行
- 适用于时间紧迫、资源充足的场景
- 需要处理并发冲突

### 自适应模式（Adaptive）
- 根据执行反馈动态调整流程
- 如：发现数据不足时自动返回收集阶段
- 适用于复杂、不确定性高的调研
- 需要智能决策支持

## 扩展接口

| 扩展点 | 说明 | 输入 | 输出 |
|--------|------|------|------|
| 流程定义 | 自定义流程编排 | 阶段列表、依赖关系 | 可执行流程 |
| 数据转换器 | 自定义数据转换 | 阶段输出、目标格式 | 转换后数据 |
| 决策引擎 | 自定义流转决策 | 当前状态、上下文 | 下一步动作 |
| 监控适配器 | 自定义监控逻辑 | 执行事件 | 监控指标 |

## 错误处理机制

| 错误类型 | 触发条件 | 处理方式 |
|----------|----------|----------|
| 阶段执行失败 | 某阶段执行出错 | 重试、跳过或终止，根据配置决定 |
| 数据传递失败 | 阶段间数据转换出错 | 尝试修复，或回退到上一阶段 |
| 超时 | 阶段执行超过时限 | 告警，可选择强制继续或终止 |
| 依赖缺失 | 前置阶段未完成 | 等待或报错 |
| 资源不足 | 执行资源不够 | 排队等待或申请资源 |

## 使用示例

### 示例 1：标准技术调研

**输入：**
```yaml
topic: "企业级消息队列技术选型"
background: "公司现有系统需要引入消息队列..."
mode: "sequential"
stakeholders:
  - name: "技术委员会"
    role: "decision-maker"
  - name: "架构团队"
    role: "implementer"
```

**执行流程：**
1. 执行需求分析 → 输出需求文档
2. 执行调研规划 → 输出调研计划
3. 执行信息收集 → 输出收集数据
4. 执行信息处理 → 输出处理数据
5. 执行分析研究 → 输出分析结果
6. 执行报告撰写 → 输出报告初稿
7. 执行质量审核 → 审核通过
8. 执行成果交付 → 交付完成

**输出：**
- projectId: "research-2024-001"
- status: "completed"
- progress: 100
- deliverables: 报告PDF、PPT、数据集

### 示例 2：并行市场调研

**输入：**
```yaml
topic: "新能源汽车充电服务市场分析"
mode: "parallel"
config:
  parallelStages: ["information-gathering"]
```

**执行流程：**
- 阶段1-2：顺序执行需求分析和规划
- 阶段3：并行执行多个数据收集任务
  - 任务A：行业数据收集
  - 任务B：竞品分析
  - 任务C：用户调研
- 阶段4-8：顺序执行后续阶段

## 最佳实践

1. **明确目标**：启动前确保调研目标清晰明确
2. **合理规划**：根据资源和时间选择合适的执行模式
3. **监控进度**：定期检查执行进度，及时发现异常
4. **灵活调整**：根据实际情况调整流程和资源配置
5. **文档记录**：完整记录执行过程和决策依据
6. **复盘总结**：完成后进行复盘，持续改进流程

## 关联 Skill

- **协调 Skill**: 所有 research-* Skill
- **数据流**: 统一数据总线管理阶段间数据传递

## 流程配置示例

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
  
  # 自定义处理器
  customHandlers:
    beforeStage: "validateInput"
    afterStage: "saveCheckpoint"
    onError: "handleError"
```
