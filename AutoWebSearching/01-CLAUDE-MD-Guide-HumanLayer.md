# 如何编写优秀的 CLAUDE.md 文件

> 原文：https://www.humanlayer.dev/blog/writing-a-good-claude-md
> 来源：HumanLayer Blog（专业AI工具博客）

---

## 核心原则：LLM 是无状态的

LLM 在会话之间没有持久记忆。Claude 关于你代码库的唯一信息来自每次对话中提供的 token。由于 `CLAUDE.md` 会自动出现在与编码代理的每次交互中，它成为将 Claude 引入项目上下文的主要机制。

### 三个关键含义

1. 代理每次会话都以零代码库知识开始
2. 必须在每次会话开始时传达关键信息
3. `CLAUDE.md` 是实现这种知识传递的推荐载体

---

## 三个核心组件：WHAT、WHY、HOW

### WHAT（什么）
描述你的技术栈、项目结构和代码库组织。这对 monorepo 尤其重要——指定存在哪些应用程序和共享包及其用途。

### WHY（为什么）
解释项目的总体目的和不同组件的功能。

### HOW（如何）
详细说明实际工作流程，包括：
- 构建工具（如"使用 bun 而不是 node"）
- 测试程序
- 类型检查
- 编译步骤

---

## 被忽略的问题

Claude 经常忽略 `CLAUDE.md` 内容，因为系统包含这个提醒："此上下文可能与你的任务相关，也可能不相关。" Claude 会降低被认为与任务无关的信息的优先级，这使得**通用适用性**变得至关重要。

---

## 有效 CLAUDE.md 的最佳实践

### 1. 最小化指令数量

研究表明，前沿 LLM 可以可靠地遵循大约 **150-200 条指令**。Claude Code 的系统提示已经包含约 50 条指令，留给用户的空间有限。

| 模型类型 | 指令增加时的性能下降 |
|---------|-------------------|
| 较小模型 | 指数级下降 |
| 前沿模型 | 线性下降 |

### 2. 保持简洁和通用

- 保持文件在 **300 行以下**（HumanLayer 的不到 60 行）
- 仅包含通用适用的指导
- 避免关于数据库模式或不相关主题的任务特定指令

### 3. 实现渐进式披露

为专业指导创建单独的 markdown 文件：

```
项目根目录/
├── CLAUDE.md                    # 简洁的核心指导
├── docs/
│   ├── building_the_project.md  # 构建说明
│   ├── running_tests.md         # 测试说明
│   ├── code_conventions.md      # 代码约定
│   ├── service_architecture.md  # 服务架构
│   ├── database_schema.md       # 数据库模式
│   └── service_communication_patterns.md  # 通信模式
```

在 `CLAUDE.md` 中用简短描述引用这些文件，让 Claude 选择性地读取相关文件。使用 `file:line` 引用而不是代码片段以保持准确性。

### 4. 不要把 LLM 当作 Linter 使用

**永远不要**在 `CLAUDE.md` 中嵌入代码风格指南。与专用 linting 工具相比，LLM 既昂贵又慢。

**正确做法**：实现 Claude Code hooks 来运行格式化工具（如 Biome），然后让 Claude 解决问题。

### 5. 避免自动生成

`CLAUDE.md` 是工具链的"最高杠杆点"——影响每个工作流程阶段。

**手动精心编写每一行**，而不是使用 `/init` 或自动生成功能。糟糕的指导会在所有后续工作中产生连锁反应。

---

## 示例结构

```markdown
# 项目：MyApp

## 技术栈
- Node.js 20 + TypeScript 5.3
- React 18 + Vite
- PostgreSQL + Prisma

## 项目结构
- `src/` - 主应用代码
- `packages/` - 共享库
- `tests/` - 测试文件

## 常用命令
- `pnpm dev` - 启动开发服务器
- `pnpm test` - 运行测试
- `pnpm build` - 生产构建

## 工作流程
1. 更改前先运行测试
2. 使用 Conventional Commits
3. PR 需要通过 CI

## 更多信息
- 架构详情：见 docs/architecture.md
- API 规范：见 docs/api.md
```

---

## 总结

### 核心要点

| 原则 | 说明 |
|-----|------|
| 简洁 | 保持在 300 行以下 |
| 通用 | 只包含适用于所有任务的内容 |
| 渐进式 | 详细内容放在单独文件中 |
| 手动 | 不要依赖自动生成 |
| 分离 | 代码风格交给专用工具 |

### 关键洞察

> "CLAUDE.md 是工具链的最高杠杆点——影响每个工作流程阶段。"

有效的 `CLAUDE.md` 文件需要在完整性和简洁性之间取得平衡，专注于通用适用性，利用渐进式披露获取专业知识，将风格强制执行委托给工具，并通过深思熟虑的手动编写而非自动化来完成。

---

*来源：HumanLayer Blog - 专注于 AI 代理开发的专业博客*
