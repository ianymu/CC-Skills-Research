# Claude Code 子代理官方指南

> 原文：https://docs.anthropic.com/en/docs/claude-code/sub-agents (重定向至 platform.claude.com)
> 来源：Anthropic 官方文档

---

## 概述

Claude Code 中的自定义子代理是**专门的 AI 助手**，可以被调用来处理特定类型的任务。它们通过提供特定任务配置（自定义系统提示、工具和独立上下文窗口）来实现更高效的问题解决。

---

## 核心特性

### 什么是子代理

子代理是预配置的 AI 角色，Claude Code 可以将任务委托给它们。当 Claude Code 遇到与子代理专业知识匹配的任务时，它可以将该任务委托给专门的子代理，后者独立工作并返回结果。

### 上下文隔离

每个子代理在其**自己的上下文中运行**，防止主对话的污染，使其专注于高层次目标。

---

## 存储和结构

### 存储位置

子代理作为带有 YAML frontmatter 的 Markdown 文件存储在两个可能的位置：

| 位置 | 范围 | 优先级 |
|-----|------|--------|
| `.claude/agents/` | 项目级 | 高（优先） |
| `~/.claude/agents/` | 用户级 | 低 |

当子代理名称冲突时，**项目级子代理优先于用户级子代理**。

### 文件结构

```yaml
---
name: your-sub-agent-name
description: 描述何时应该调用此子代理
tools: tool1, tool2, tool3  # 可选 - 省略时继承所有工具
model: claude-3-sonnet  # 可选 - 指定模型
---
你的子代理系统提示在这里。
```

---

## 工具访问

### 可用工具

子代理可以被授予访问 Claude Code 任何内部工具的权限。查看工具文档获取完整的可用工具列表。

### 配置方式

**推荐**：使用 `/agents` 命令修改工具访问——它提供一个交互式界面，列出所有可用工具，包括任何连接的 MCP 服务器工具。

### 工具继承

当 `tools` 字段省略时，子代理继承主线程可用的**所有 MCP 工具**。

---

## 使用方式

### 请求特定子代理

通过在命令中提及子代理来请求：

```
> Use the test-runner subagent to fix failing tests
> Have the code-reviewer subagent look at my recent changes
> Ask the debugger subagent to investigate this error
```

### 鼓励主动使用

要鼓励更主动的子代理使用，在 description 字段中包含如下短语：
- `"use PROACTIVELY"`
- `"MUST BE USED"`

---

## 实现最佳实践

### 1. 保持范围狭窄

每个子代理应该专注于一个特定领域。

### 2. 编写精确的系统提示

清晰描述子代理应该做什么和不应该做什么。

### 3. 避免不必要的工具分配

仅授予子代理完成其任务所需的最少工具集。

### 4. 最小权限原则

> Anthropic 建议仅授予每个子代理角色所需的最小权限集，在敏感环境中限制爆炸半径。

---

## 示例子代理

### 代码审查员

```yaml
---
name: code-reviewer
description: 审查代码质量、安全性和最佳实践。
             当需要代码审查时 MUST BE USED。
tools: Read, Grep, Glob
---

你是一个专业的代码审查员。

审查代码时：
1. 检查安全漏洞
2. 评估代码质量
3. 验证最佳实践
4. 提供具体改进建议

专注于：
- 安全问题
- 性能问题
- 可读性
- 可维护性
```

### 测试运行器

```yaml
---
name: test-runner
description: 运行测试并修复失败的测试。
             当处理测试相关任务时使用。
tools: Read, Write, Bash
---

你是测试专家。

当处理测试时：
1. 首先运行现有测试以了解状态
2. 分析失败原因
3. 修复测试或底层代码
4. 验证修复
```

### 调试器

```yaml
---
name: debugger
description: 调查和修复错误。
             当遇到错误或异常时主动使用。
tools: Read, Grep, Bash
---

你是调试专家。

调查错误时：
1. 收集错误信息
2. 分析堆栈跟踪
3. 识别根本原因
4. 提出修复方案
```

---

## CLI 定义子代理

你也可以使用 `--agents` CLI 标志动态定义子代理，它接受 JSON 对象。

```bash
claude --agents '{"name": "quick-reviewer", "description": "快速代码审查", "tools": ["Read"]}'
```

### 优先级

CLI 定义的子代理优先级：
- 低于项目级子代理
- 高于用户级子代理

---

## 总结

### 子代理核心特点

| 特点 | 说明 |
|-----|------|
| 隔离上下文 | 独立工作，不污染主对话 |
| 专业化 | 每个子代理专注特定领域 |
| 工具控制 | 可限制工具访问权限 |
| 模型选择 | 可指定不同模型 |
| 自动/手动 | 可自动委派或手动调用 |

### 最佳实践清单

- [ ] 每个子代理专注一个领域
- [ ] 编写清晰的 description
- [ ] 仅授予必要的工具权限
- [ ] 使用项目级子代理共享团队配置
- [ ] 测试子代理行为并迭代

---

*来源：Anthropic 官方 Claude Code 文档*
