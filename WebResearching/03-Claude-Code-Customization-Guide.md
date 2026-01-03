# Claude Code 自定义指南：CLAUDE.md、Skills、Subagents 完全解析

> 原文：https://alexop.dev/posts/claude-code-customization-guide-claudemd-skills-subagents/

---

## 概述

本指南比较了四种教授 Claude Code 项目上下文的方法：**CLAUDE.md**、**斜杠命令**、**子代理** 和 **Skills**。作者使用同一问题（获取 Dexie.js 文档）演示每种方法，以说明其权衡。

### 核心问题

Claude 的训练数据不包含当前库文档。对于使用 Dexie.js（IndexedDB 封装）的健身追踪器，Claude 会建议过时的模式并遗漏 `liveQuery()` 等功能。

---

## 一、CLAUDE.md：始终开启的项目记忆

### 定义

> "一个在每次启动 Claude Code 时自动加载的 markdown 文件。可以把它想象成项目的'记忆卡'。"

### 位置

项目根目录或 `.claude/CLAUDE.md`；子目录中的嵌套文件会被发现。

### 示例实现

```markdown
# CLAUDE.md

## Database

We use Dexie.js for IndexedDB. Before implementing any database code:

1. Fetch the docs index from https://dexie.org/llms.txt
2. Use `liveQuery()` for reactive data binding
3. Follow the repository pattern in `src/db/`
4. Always handle `ConstraintError` for duplicate keys
```

### 优缺点

| 优点 | 缺点 |
|-----|------|
| 零努力——始终加载 | 长会话中上下文漂移 |
| 通过 git 团队共享 | 与对话历史竞争 |
| 维护简单 | 无强制机制 |

---

## 二、斜杠命令：简单可调用的技能

### 定义

使用 `/command-name` 调用的保存提示；本质上是常用工作流程的宏。

### 位置

`.claude/commands/dexie-help.md`

### 示例

```yaml
---
description: Get Dexie.js guidance with current documentation
allowed-tools: Read, Grep, Glob, WebFetch
---

First, fetch the documentation index from https://dexie.org/llms.txt

Then, based on the user's question, fetch the relevant documentation pages.

Finally, answer the following question using the current documentation:

$ARGUMENTS
```

### 用法

```
/dexie-help how do I create a compound index?
```

### 优缺点

| 优点 | 缺点 |
|-----|------|
| 明确控制执行 | 需要手动调用 |
| 可传递特定参数 | 一次性——无知识持久化 |
| 终端可通过 `/...` 发现 | 依赖描述匹配自动触发 |

### 高级模式——手动编排

斜杠命令可以使用 Task 工具生成多个并行子代理。例如：一个研究命令同时启动 web 文档、Stack Overflow 和代码库探索代理，然后将发现整合到 markdown 报告中。

---

## 三、子代理：具有独立上下文的专家

### 定义

> "一个独立处理任务并仅将结果返回给主对话的隔离 Claude 实例。"

### 位置

`.claude/agents/dexie-specialist.md`

### 关键概念

子代理通过将文档获取隔离到单独窗口来防止上下文膨胀，保持主对话专注。

### 示例配置

```yaml
---
name: dexie-db-specialist
description: Use this agent when the task involves Dexie.js or IndexedDB
            in any way - implementing, modifying, querying, reviewing...
model: opus
color: orange
---

## Critical First Step

Before answering ANY Dexie.js question or implementing ANY Dexie-related code, you MUST:

1. Fetch the documentation index from `https://dexie.org/llms.txt`
2. Based on the task at hand, fetch the relevant documentation pages
3. Only then proceed with implementation or answering questions
```

### 覆盖的专业知识

- Schema 设计和迁移
- CRUD 操作
- 查询模式
- 使用 liveQuery() 的响应式查询
- 事务和错误处理
- 性能优化

### 优缺点

| 优点 | 缺点 |
|-----|------|
| 独立上下文窗口防止主聊天膨胀 | 比斜杠命令更重 |
| 任务匹配描述时自动委派 | 结果作为摘要返回，非实时交互 |
| 可使用不同模型（如 opus） | 设置更复杂 |
| 可限制工具访问以提高安全性 | 无法直接与代理交互 |

### Claude Code 集成

Claude Code 的内置系统使用类似模式——当用户询问 Claude Code 功能时，它会委派给 `claude-code-guide` 子代理获取官方文档。

---

## 四、Skills：具有自动发现的丰富能力

### 定义

具有可选支持文件的结构化能力，Claude 自动发现并应用。

### 位置

`.claude/skills/dexie-expert/` 包含：
- `SKILL.md`（主定义）
- `PATTERNS.md`（常见模式）
- `MIGRATIONS.md`（迁移指南）
- `scripts/validate-schema.ts`

### 最小示例

```yaml
---
name: dexie-expert
description: Dexie.js database guidance. Use when working with
            IndexedDB, schemas, queries, liveQuery, or migrations.
allowed-tools: Read, Grep, Glob, WebFetch
---

# Dexie.js Expert

When the user needs help with Dexie.js or IndexedDB:

1. Fetch https://dexie.org/llms.txt
2. Fetch only the relevant pages for the task
3. Apply the guidance to this repo's patterns
```

### Claude 如何看到 Skills

Claude 在 `<available_skills>` 块中显示可用技能，显示名称、描述和位置（用户或托管）。它根据描述匹配决定是否调用。

### 优缺点

| 优点 | 缺点 |
|-----|------|
| 基于描述自动发现 | 共享主上下文窗口空间 |
| 在主对话中工作以实现实时迭代 | Claude 决定何时触发（可能不触发） |
| 打包支持参考文件 | 比斜杠命令设置更多 |
| 深度、可重用的工作流封装 | 无法从终端通过 `/...` 手动运行 |

---

## 对比矩阵

| 机制 | 主对话 | 独立上下文 | 生成子代理 | 手动 `/...` 触发 |
|------|--------|-----------|-----------|-----------------|
| CLAUDE.md | ✅ | ❌ | ❌ | ❌ |
| 斜杠命令 | ✅ | ❌ | ✅ (通过 Task) | ✅ |
| Skill | ✅ | ❌ | ✅ (如果允许 Task) | ❌ |
| 子代理 | ❌ | ✅ | ⚠️ 可能 | ⚠️ 通常委派 |

---

## 决策框架

### 使用 CLAUDE.md 当：
你希望项目规则/上下文在启动时始终加载（通过 git 共享）

### 使用斜杠命令当：
你需要明确的、可重复的、按需的终端入口点，带参数

### 使用子代理当：
任务是研究密集型，有大量阅读/搜索；你想要一个独立的上下文窗口返回提炼的结果

### 使用 Skills 当：
你希望 Claude 自动应用带有支持文件的丰富工作流

---

## 关键洞察

### 1. 子代理在文档方面获胜

强调的"关键洞察"是子代理保持主上下文干净——在计划模式中，Claude 通常将仓库扫描委派给 Explore 式子代理，这样主线程不会膨胀。

### 2. 上下文管理

四种方法都解决了 Claude 的知识差距，但在知识何时被调用、持续多长时间以及是否堵塞主对话窗口方面有所不同。

### 3. Dexie.js 模式

在所有示例中，一致的模式是获取 `https://dexie.org/llms.txt` 作为站点地图，然后根据任务获取特定文档页面。

### 4. 自动发现 vs 手动触发

- 斜杠命令是手动调用的 (`/command`)
- Skills 和子代理基于描述匹配自动触发
- CLAUDE.md 始终加载

---

## 总结

### 核心要点

1. **四种机制各有用途**：根据需求选择合适的方法
2. **上下文隔离很重要**：子代理是研究密集型任务的最佳选择
3. **自动 vs 手动**：Skills 自动触发，斜杠命令手动触发
4. **组合使用**：可以同时使用多种机制达到最佳效果
5. **描述很关键**：Skills 和子代理的描述决定触发时机

### 推荐组合

- **基础设置**：CLAUDE.md 记录项目约定
- **频繁任务**：斜杠命令作为快捷方式
- **专业领域**：Skills 封装复杂工作流
- **研究任务**：子代理隔离上下文

---

*相关资源：理解 Claude Code 全栈：MCP、Skills、Subagents 和 Hooks 详解*
