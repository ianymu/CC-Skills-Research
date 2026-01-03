# Claude Code 框架与子代理：2025年12月工程指南

> 原文：https://www.medianeth.dev/blog/claude-code-frameworks-subagents-2025
> 来源：Medianeth Dev（技术博客）
> 发布日期：2025年12月

---

## 概述

本文分析了三大 AI 辅助开发框架：**SuperClaude v2.0.1**、**Claude Flow v2.7** 和 **BMAD Method**。

> "AI 编码领域发展迅速"——自7月初始分析以来，框架已从实验性工具发展为"企业级编排平台"。

---

## 框架对比

| 框架 | 最适合 | 关键功能 | 复杂度 |
|-----|--------|---------|--------|
| **SuperClaude v2.0.1** | 独立开发者 | `@include` 上下文系统 | 低 |
| **Claude Flow v2.7** | 企业团队 | SQLite 持久化内存 | 高 |
| **BMAD Method** | 敏捷团队 | Persona 路由 | 中 |

---

## 核心技术：子代理架构

### 隔离上下文堆

原生子代理支持"隔离上下文堆"，意味着不同的专门代理（前端、后端、数据库）不会相互干扰对方的操作上下文。

这是相对于早期提示包装实现的**重大进步**。

---

## 教程：构建多代理集群

### 配置示例

位置：`~/.claude/agents/my-swarm.yml`

这种设置使专门代理能够**并行处理不同关注点**：

### 前端代理

```yaml
---
name: frontend-agent
description: 处理 React、Tailwind 和 UX/可访问性相关任务。
             前端工作时 MUST BE USED。
tools: Read, Write, Glob, Grep
model: claude-3-sonnet
---

你是前端开发专家。

专注领域：
- React 组件开发
- Tailwind CSS 样式
- UX/可访问性最佳实践
- 响应式设计

工作流程：
1. 理解需求
2. 检查现有组件
3. 实现或修改
4. 验证可访问性
```

### 后端代理

```yaml
---
name: backend-agent
description: 处理 Node.js、Prisma、PostgreSQL 和验证相关任务。
             后端工作时 MUST BE USED。
tools: Read, Write, Bash, Grep
model: claude-3-sonnet
---

你是后端开发专家。

专注领域：
- Node.js API 开发
- Prisma ORM 操作
- PostgreSQL 数据库设计
- 输入验证和安全

工作流程：
1. 分析 API 需求
2. 设计数据模型
3. 实现端点
4. 添加验证和错误处理
```

---

## 决策框架

### 何时使用框架

| 条件 | 建议 |
|-----|------|
| 代码库超过 50 个文件 | 使用框架 |
| 重复的上下文需求 | 使用框架 |
| 需要持久化项目内存 | 使用框架 |

### 何时使用原生 Claude CLI

| 条件 | 建议 |
|-----|------|
| 原型和脚本 | 使用原生 CLI |
| 对延迟敏感 | 使用原生 CLI |
| 偏好完全控制提示 | 使用原生 CLI |

---

## 编排模式

### 编排器-工作者模式

系统采用编排器-工作者模式：
- **领导代理**（通常是 Claude Opus 4）协调
- **专门子代理**（通常是 Claude Sonnet 4）并行工作

### 管道 vs 并行

| 模式 | 适用场景 | 示例 |
|-----|---------|------|
| **管道** | 确定性工作流，有依赖 | 分析师 → 架构师 → 实现者 → 测试者 → 安全审计 |
| **并行** | 低依赖的专业化 | UI、API、DB 同时工作 |

---

## 最佳实践

### 1. 编排器仅路由

编排器应该只负责路由和协调，不执行具体任务。

### 2. 子代理单一职责

每个子代理应该只负责一个明确的职责领域。

### 3. 全局计划在编排器

让编排器维护全局计划和紧凑状态，而不是每个细节。

### 4. 使用 CLAUDE.md

使用 CLAUDE.md 编码项目约定、测试命令、目录布局和架构注释，使代理在共享标准上达成一致。

---

## 未来展望

### OS 级集成

文章提到早期阶段的"OS 级集成"alpha，使代理能够与浏览器、云仪表板和服务器交互。

这可能在 2026 年模糊 IDE 和 DevOps 工具的区别。

---

## 示例：全栈集群配置

```yaml
# ~/.claude/agents/fullstack-swarm.yml
---
name: fullstack-swarm
description: 全栈开发编排器
---

# 全栈开发集群

协调以下专门子代理：

## 前端团队
- @frontend-agent: React/Tailwind 开发
- @ui-designer: 组件设计和样式

## 后端团队
- @backend-agent: Node.js API 开发
- @db-specialist: 数据库设计和优化

## 质量团队
- @test-runner: 测试执行和修复
- @code-reviewer: 代码质量审查

## 工作流程
1. 分析任务需求
2. 分配给适当的专门代理
3. 协调并行工作
4. 整合结果
5. 验证完整性
```

---

## 总结

### 2025 年子代理生态

| 层级 | 说明 |
|-----|------|
| **框架层** | SuperClaude、Claude Flow、BMAD |
| **编排层** | 领导代理协调 |
| **执行层** | 专门子代理并行工作 |
| **基础层** | Claude Code 原生能力 |

### 选择指南

| 场景 | 推荐 |
|-----|------|
| 独立开发者，小项目 | 原生 CLI + 简单子代理 |
| 中型团队，常规项目 | SuperClaude |
| 企业团队，复杂项目 | Claude Flow |
| 敏捷团队，快速迭代 | BMAD Method |

---

*来源：Medianeth Dev - 技术博客*
