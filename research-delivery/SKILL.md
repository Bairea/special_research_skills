---
name: "research-delivery"
description: "将最终调研成果以适当格式交付给相关方。Invoke when research report is approved and ready for delivery to stakeholders."
---

# 成果交付 Skill

## 功能概述

本 Skill 负责将审核通过的调研成果以适当的格式和渠道交付给相关方。支持多格式输出、多渠道分发、访问控制和交付追踪，确保成果安全、及时、准确地送达目标受众。

## 输入规范

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| approvedReport | 对象 | 是 | 审核通过的调研报告 |
| reviewResults | 对象 | 是 | 质量审核结果 |
| formats | 字符串数组 | 是 | 交付格式：pdf/docx/html/pptx/json |
| recipients | 对象数组 | 是 | 接收方信息，含姓名、角色、联系方式 |
| channels | 字符串数组 | 是 | 交付渠道：email/portal/cloud/disk |
| embargo | 日期 | 否 | 解禁时间，用于控制发布时间 |

## 输出规范

| 字段 | 类型 | 说明 |
|------|------|------|
| documents | 对象数组 | 生成的文档列表，含格式、路径、大小 |
| presentations | 对象数组 | 演示文稿列表 |
| datasets | 对象数组 | 数据集包列表 |
| deliveryLog | 对象数组 | 交付日志，记录每次交付的时间、接收方、状态 |
| metadata.version | 字符串 | 版本信息 |
| metadata.deliveredAt | 日期时间 | 交付时间 |
| metadata.accessControl | 对象 | 访问控制策略 |
| metadata.retentionPolicy | 对象 | 数据保留策略 |

## 核心功能

### 1. 多格式生成
- 生成 PDF 格式（适合阅读和打印）
- 生成 Word 格式（适合编辑）
- 生成 HTML 格式（适合在线浏览）
- 生成 PPT 格式（适合演示汇报）
- 生成 JSON 格式（适合数据交换）

### 2. 演示文稿制作
- 从报告提取关键内容制作 PPT
- 设计专业的演示模板
- 优化图表和可视化效果
- 添加演讲者备注

### 3. 数据打包
- 整理原始数据集
- 生成数据字典和说明文档
- 打包为压缩文件
- 生成数据使用协议

### 4. 安全交付
- 根据接收方角色设置访问权限
- 执行加密传输
- 生成访问凭证
- 记录交付审计日志

### 5. 交付追踪
- 追踪交付状态
- 收集接收确认
- 记录访问日志
- 处理交付异常

## 扩展接口

| 扩展点 | 说明 | 输入 | 输出 |
|--------|------|------|------|
| 格式转换器 | 自定义格式转换 | 报告、目标格式 | 转换后文档 |
| 演示生成器 | 自定义 PPT 生成 | 报告、模板 | 演示文稿 |
| 交付渠道 | 自定义交付方式 | 接收方、内容 | 交付结果 |
| 访问控制 | 自定义权限管理 | 文档、策略 | 受控文档 |

## 错误处理机制

| 错误类型 | 触发条件 | 处理方式 |
|----------|----------|----------|
| 格式转换失败 | 文档转换过程中出错 | 尝试备用方案，记录错误 |
| 交付失败 | 邮件发送失败或上传失败 | 重试机制，通知管理员 |
| 权限错误 | 访问权限设置失败 | 检查权限配置，使用默认权限 |
| 接收方不可用 | 接收方邮箱无效或账号停用 | 标记异常，联系替代接收人 |
| 文件过大 | 生成的文件超出限制 | 分卷压缩，或使用云盘分享 |

## 使用示例

### 示例 1：技术报告交付

**输入：**
- approvedReport: 技术选型调研报告
- reviewResults: 审核通过结果
- formats: ["pdf", "pptx"]
- recipients: [
  {name: "技术委员会", role: "decision-maker", email: "tech@company.com"},
  {name: "架构团队", role: "implementer", email: "arch@company.com"}
]
- channels: ["email", "sharepoint"]

**输出：**
- documents: [
  {format: "pdf", path: "/deliverables/tech-report-v1.pdf", size: "2.5MB"},
  {format: "pptx", path: "/deliverables/tech-presentation-v1.pptx", size: "5.1MB"}
]
- deliveryLog: [
  {timestamp: "2024-01-15 10:00", recipient: "技术委员会", status: "delivered"},
  {timestamp: "2024-01-15 10:00", recipient: "架构团队", status: "delivered"}
]

### 示例 2：市场报告交付

**输入：**
- approvedReport: 市场分析报告
- formats: ["pdf", "json"]
- recipients: [{name: "战略部", role: "stakeholder"}]
- channels: ["portal"]
- embargo: "2024-02-01"

**输出：**
- documents: 生成的 PDF 和 JSON 文件
- datasets: 原始市场数据包
- metadata.accessControl: 受限访问，解禁后开放
- deliveryLog: 记录预定交付时间

## 交付标准

### 文档质量标准
- 格式正确，排版美观
- 内容完整，无遗漏
- 链接有效，图表清晰
- 元数据完整

### 安全标准
- 敏感信息已脱敏
- 访问权限设置正确
- 传输过程加密
- 审计日志完整

### 服务标准
- 按时交付
- 状态可追踪
- 问题及时响应
- 支持后续咨询

## 最佳实践

1. **提前确认**：交付前与接收方确认格式和渠道偏好
2. **版本管理**：清晰标识版本号，避免混淆
3. **备份机制**：保留交付物的备份副本
4. **权限最小化**：遵循最小权限原则设置访问控制
5. **及时通知**：交付后及时通知接收方
6. **反馈收集**：收集接收方反馈，持续改进

## 关联 Skill

- **上游 Skill**: research-quality-review（质量审核）
- **协作 Skill**: 可与 research-orchestrator 配合使用
