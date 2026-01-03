# 使用 CLAUDE.md 文件：为代码库自定义 Claude Code

> 原文：https://claude.com/blog/using-claude-md-files

---

## 概述

本指南解释 CLAUDE.md 文件如何使开发者为 Claude 提供持久的项目上下文，消除重复解释并提高代码辅助质量。

---

## 什么是 CLAUDE.md 文件？

CLAUDE.md 文件是存在于仓库中的项目配置，为 Claude 提供代码库特定的上下文。

### 放置位置

| 位置 | 用途 |
|-----|------|
| 仓库根目录 | 项目级配置 |
| 父目录 | 适用于 monorepo |
| 主目录 | 全局通用配置 |

### 示例结构

```markdown
# Project Overview
[项目概述和上下文]

# Key Directories
[关键目录映射]

# Coding Standards
[编码标准和约定]

# Common Commands
[常用开发命令]

# Notes
[项目特定的注意事项]
```

---

## 使用 /init 快速开始

`/init` 命令通过分析项目结构自动创建 CLAUDE.md。

### 工作原理

> "Claude 检查你的代码库——读取包文件、现有文档、配置文件和代码结构——然后生成适合你项目的 CLAUDE.md。"

### 生成的内容

- 项目架构概述
- 依赖关系
- 构建和测试命令
- 代码约定

**重要**：生成的文件是基础，团队应根据实际工作流程审查和完善。

---

## 有效构建 CLAUDE.md

### 四个核心组件

#### 1. 项目架构图

目录结构和依赖关系帮助 Claude 高效导航代码库。

```markdown
# Architecture

## Directory Structure
- `src/` - Main source code
  - `components/` - React components
  - `services/` - Business logic
  - `utils/` - Utility functions
- `tests/` - Test files
- `docs/` - Documentation

## Key Dependencies
- React 18
- TypeScript 5
- Vite
```

#### 2. 工具集成

记录自定义工具、脚本和 MCP 服务器，附带使用示例。

```markdown
# Tools

## Custom Scripts
- `npm run dev` - Start development server
- `npm run test:unit` - Run unit tests
- `npm run lint:fix` - Auto-fix linting issues

## MCP Servers
- Postgres MCP for database queries
- GitHub MCP for PR management
```

#### 3. 标准工作流程

定义不同任务类型的流程（功能开发、调试、UI 更改）。

```markdown
# Workflows

## New Feature
1. Create feature branch from main
2. Write tests first (TDD)
3. Implement feature
4. Update documentation
5. Create PR with description

## Bug Fix
1. Reproduce the issue
2. Write failing test
3. Fix the bug
4. Verify test passes
```

#### 4. 开发命令

包含常用 bash 命令和测试程序。

```markdown
# Commands

## Development
npm run dev          # Start dev server
npm run build        # Production build

## Testing
npm test             # Run all tests
npm run test:watch   # Watch mode
npm run test:coverage # With coverage

## Database
npm run db:migrate   # Run migrations
npm run db:seed      # Seed data
```

### 重要原则

> "CLAUDE.md 每次都会添加到 Claude Code 的上下文中，所以保持简洁。"

---

## 高级技巧

### 1. 上下文管理

| 技巧 | 说明 |
|-----|------|
| 使用 `/clear` | 在不同任务之间重置累积上下文，同时保留 CLAUDE.md |
| 使用子代理 | 为需要不同分析视角的独立工作阶段 |
| 自定义斜杠命令 | 在 `.claude/commands/` 中创建重复提示的快捷方式 |

### 2. 最佳实践

✅ **应该做**：
- 从简单开始
- 基于工作中发现的摩擦点迭代添加
- 与代码库演进一起维护
- 大量信息拆分到单独的 markdown 文件

❌ **不应该做**：
- 包含敏感信息（API 密钥、凭证）
- 详细的安全漏洞评估
- 过度冗长的内容

---

## 工作流程集成

### 实施前四个问题

在 CLAUDE.md 中定义回答以下问题的标准流程：

1. **调查是否先于更改？**
   - 需要先理解代码再修改吗？

2. **实施是否需要详细规划？**
   - 复杂任务需要计划阶段吗？

3. **缺少什么额外上下文？**
   - 需要获取哪些外部信息？

4. **如何衡量成功？**
   - 测试？视觉验证？性能指标？

### 示例工作流程模板

```markdown
# Standard Workflow

## Before Any Code Change
1. Read relevant files to understand context
2. Identify all affected files
3. Consider edge cases

## For Features
1. Plan the approach
2. Write tests first
3. Implement incrementally
4. Verify with tests
5. Update docs if needed

## For Bug Fixes
1. Reproduce the issue
2. Identify root cause
3. Write test that catches the bug
4. Fix and verify
```

---

## 安全和范围考虑

### ⚠️ 不应包含的内容

| 类型 | 原因 |
|-----|------|
| API 密钥和密码 | 安全风险 |
| 数据库凭证 | 不应版本控制 |
| 详细漏洞评估 | 可能被利用 |
| 敏感部署信息 | 安全考虑 |

### 可以安全包含

- 项目结构和约定
- 公开的开发命令
- 代码风格指南
- 测试策略
- 工作流程描述

---

## 实践时间线

### 推荐方法

```
第1周：基础结构
├── 使用 /init 生成初始文件
├── 审查并调整核心信息
└── 添加最常用的命令

第2-4周：迭代完善
├── 根据实际摩擦点添加内容
├── 移除未使用的部分
└── 与团队分享并收集反馈

持续：维护
├── 与代码库变化同步
├── 定期审查有效性
└── 根据新需求调整
```

---

## 常见问题解答

### Q: CLAUDE.md 应该多长？

保持简洁。如果超过 500 行，考虑拆分到单独文件。

### Q: 多个 CLAUDE.md 文件如何工作？

Claude 会合并所有发现的文件，从主目录到当前工作目录。

### Q: 如何知道什么有效？

观察 Claude 的行为。如果它仍然犯同样的错误，CLAUDE.md 可能需要更强调或更清晰的指令。

### Q: 可以包含代码示例吗？

可以，简短的代码示例有助于展示期望的模式。

---

## 总结

### 核心要点

1. **CLAUDE.md 是项目记忆**：持久上下文，无需重复解释
2. **简洁是关键**：每次会话都会加载，避免冗长
3. **四大组件**：架构图、工具集成、工作流程、开发命令
4. **安全第一**：不包含敏感信息
5. **持续迭代**：随项目演进不断完善

### 快速开始清单

- [ ] 运行 `/init` 生成初始文件
- [ ] 审查并调整项目描述
- [ ] 添加常用开发命令
- [ ] 记录团队约定
- [ ] 测试效果并迭代

---

*CLAUDE.md 是提升 Claude Code 效率的最简单方式——从今天开始，让 Claude 真正理解你的项目。*
