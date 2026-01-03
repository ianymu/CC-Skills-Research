# Claude Code 官方与核心文档汇总索引

> 生成日期：2026年1月3日
> 搜索范围：2025-2026年官方及核心技术网站
> 覆盖主题：CLAUDE.md、Skills、Subagent

---

## 📊 文档统计

| 主题 | 数量 | 来源类型 |
|-----|------|---------|
| CLAUDE.md | 4篇 | 官方 + 核心技术博客 |
| Skills | 5篇 | 官方 + 知名技术媒体 |
| Subagent | 5篇 | 官方 + 核心技术博客 |
| **总计** | **14篇** | - |

---

## 📁 CLAUDE.md 相关文档 (4篇)

### 官方/权威来源

| 序号 | 文件名 | 原文来源 | 核心内容 |
|-----|--------|---------|---------|
| 01 | `01-CLAUDE-MD-Guide-HumanLayer.md` | [HumanLayer Blog](https://www.humanlayer.dev/blog/writing-a-good-claude-md) | WHAT/WHY/HOW框架、渐进式披露、最佳实践 |
| 02 | `02-CLAUDE-MD-Prompt-Learning-Arize.md` | [Arize AI](https://arize.com/blog/claude-md-best-practices-learned-from-optimizing-claude-code-with-prompt-learning/) | Prompt Learning优化、性能提升数据 |
| 03 | `03-CLAUDE-MD-Overview-Official.md` | [Anthropic 官方文档](https://code.claude.com/docs/en/overview) | 官方概述、安装、核心能力 |
| 04 | `04-CLAUDE-MD-Best-Practices-Anthropic.md` | [Anthropic 工程博客](https://www.anthropic.com/engineering/claude-code-best-practices) | 官方最佳实践、调优方法、工作流程 |

### 核心知识点

- **WHAT/WHY/HOW 框架**：技术栈、项目目的、工作流程
- **渐进式披露**：主文件简洁，详细内容分离
- **指令限制**：150-200条指令是可靠遵循的上限
- **强调语法**：使用 "IMPORTANT" 和 "YOU MUST"
- **迭代优化**：使用 # 键快速添加指令

---

## 📁 Skills 相关文档 (5篇)

### 官方/权威来源

| 序号 | 文件名 | 原文来源 | 核心内容 |
|-----|--------|---------|---------|
| 05 | `05-Skills-Introduction-Official.md` | [Claude 官方博客](https://claude.com/blog/skills) | Skills介绍、四大特性、平台集成 |
| 06 | `06-Skills-Engineering-Anthropic.md` | [Anthropic 工程博客](https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills) | 渐进式披露架构、开发指南、安全考虑 |
| 07 | `07-Skills-Deep-Dive-Simon-Willison.md` | [Simon Willison's Weblog](https://simonwillison.net/2025/Oct/16/claude-skills/) | Skills vs MCP分析、跨平台优势 |
| 08 | `08-Skills-First-Principles-Deep-Dive.md` | [技术深度分析博客](https://leehanchung.github.io/blogs/2025/10/26/claude-skills-deep-dive/) | 架构原理、消息注入模式、执行生命周期 |
| 09 | `09-Skills-InfoQ-Analysis.md` | [InfoQ](https://www.infoq.com/news/2025/10/anthropic-claude-skills/) | 竞争定位、开发者反馈 |

### 核心知识点

- **三级渐进式披露**：元数据 → 核心内容 → 补充文件
- **SKILL.md 结构**：YAML frontmatter + Markdown 指令
- **自动发现**：基于 description 匹配
- **开放标准**：agentskills.io 跨平台规范
- **相比 MCP 优势**：低 token 消耗、简单创建

---

## 📁 Subagent 相关文档 (5篇)

### 官方/权威来源

| 序号 | 文件名 | 原文来源 | 核心内容 |
|-----|--------|---------|---------|
| 10 | `10-Subagent-Official-Guide.md` | [Anthropic 官方文档](https://docs.anthropic.com/en/docs/claude-code/sub-agents) | 官方指南、存储结构、工具访问 |
| 11 | `11-Subagent-InfoQ-Analysis.md` | [InfoQ](https://www.infoq.com/news/2025/08/claude-code-subagents/) | GA发布分析、模块化架构 |
| 12 | `12-Subagent-Frameworks-Guide-2025.md` | [Medianeth Dev](https://www.medianeth.dev/blog/claude-code-frameworks-subagents-2025) | 框架对比、多代理集群、编排模式 |
| 13 | `13-Subagent-SDK-Guide.md` | [PromptLayer Blog](https://blog.promptlayer.com/building-agents-with-claude-codes-sdk/) | SDK使用、安全治理、实际用例 |
| 14 | `14-Subagent-Agent-SDK-Anthropic.md` | [Anthropic 工程博客](https://www.anthropic.com/engineering/building-agents-with-the-claude-agent-sdk) | 代理循环、子代理深入、并行化 |

### 核心知识点

- **隔离上下文**：每个子代理独立上下文窗口
- **存储位置**：`.claude/agents/`（项目）或 `~/.claude/agents/`（用户）
- **YAML frontmatter**：name, description, tools, model
- **调用方式**：手动触发或自动编排
- **最小权限**：仅授予必要的工具权限

---

## 🔗 原文链接汇总

### CLAUDE.md
1. https://www.humanlayer.dev/blog/writing-a-good-claude-md
2. https://arize.com/blog/claude-md-best-practices-learned-from-optimizing-claude-code-with-prompt-learning/
3. https://code.claude.com/docs/en/overview
4. https://www.anthropic.com/engineering/claude-code-best-practices

### Skills
5. https://claude.com/blog/skills
6. https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills
7. https://simonwillison.net/2025/Oct/16/claude-skills/
8. https://leehanchung.github.io/blogs/2025/10/26/claude-skills-deep-dive/
9. https://www.infoq.com/news/2025/10/anthropic-claude-skills/

### Subagent
10. https://docs.anthropic.com/en/docs/claude-code/sub-agents
11. https://www.infoq.com/news/2025/08/claude-code-subagents/
12. https://www.medianeth.dev/blog/claude-code-frameworks-subagents-2025
13. https://blog.promptlayer.com/building-agents-with-claude-codes-sdk/
14. https://www.anthropic.com/engineering/building-agents-with-the-claude-agent-sdk

---

## 📚 GitHub 官方仓库

| 仓库 | 链接 | 说明 |
|-----|------|------|
| anthropics/skills | https://github.com/anthropics/skills | 官方 Skills 示例和模板 |

---

## 🎯 快速参考

### CLAUDE.md 模板

```markdown
# 项目名称

## 技术栈
- 语言/框架版本

## 项目结构
- 关键目录说明

## 常用命令
- 构建、测试、部署命令

## 代码约定
IMPORTANT: 关键约定

## 更多信息
- 见 docs/详细文档.md
```

### SKILL.md 模板

```yaml
---
name: skill-name
description: 何时使用此 skill 的描述
allowed-tools: Read, Write, Bash
---

# Skill 名称

当需要 [任务] 时：
1. 步骤一
2. 步骤二
3. 步骤三
```

### 子代理模板

```yaml
---
name: agent-name
description: 何时调用此子代理
tools: Read, Grep, Glob
model: claude-3-sonnet
---

你是 [角色] 专家。

处理任务时：
1. 分析需求
2. 执行操作
3. 返回结果
```

---

## 📋 来源可信度说明

| 来源类型 | 网站 | 可信度 |
|---------|------|--------|
| 官方 | anthropic.com, claude.com, code.claude.com | ⭐⭐⭐⭐⭐ |
| 知名技术媒体 | InfoQ | ⭐⭐⭐⭐⭐ |
| 知名技术博客 | simonwillison.net | ⭐⭐⭐⭐⭐ |
| AI 专业博客 | HumanLayer, Arize AI, PromptLayer | ⭐⭐⭐⭐ |
| 技术社区博客 | Medianeth Dev, 技术分析博客 | ⭐⭐⭐⭐ |

---

*所有文档均为官方或核心技术网站内容，经过筛选排除用户随意转载内容*
