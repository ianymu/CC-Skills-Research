# Claude Code 官方概述与 CLAUDE.md 集成

> 原文：https://code.claude.com/docs/en/overview
> 来源：Anthropic 官方文档

---

## Claude Code 概述

Claude Code 是 Anthropic 的官方 CLI（命令行界面）工具，是一个直接在终端中运行的代理式编码工具。

---

## 30 秒快速开始

### 前提条件
- [Claude.ai](https://claude.ai) 账户（推荐）或 [Claude Console](https://console.anthropic.com/) 账户

### 安装选项

**macOS、Linux、WSL（原生安装 - 推荐）：**
```bash
curl -fsSL https://claude.ai/install.sh | bash
```

**Windows PowerShell：**
```powershell
irm https://claude.ai/install.ps1 | iex
```

**Homebrew：**
```bash
brew install --cask claude-code
```

**NPM（Node.js 18+）：**
```bash
npm install -g @anthropic-ai/claude-code
```

### 开始使用
```bash
cd your-project
claude
```

首次使用时会提示登录。Claude Code 自动保持更新。

---

## 核心能力

### 1. 根据描述构建功能

- 用自然语言告诉 Claude 你想构建什么
- 它会创建计划、编写代码并确保其工作

### 2. 调试和修复问题

- 描述错误或粘贴错误消息
- Claude Code 分析你的代码库并实施修复

### 3. 导航任何代码库

- 询问关于团队代码库的问题
- 保持对整个项目结构的感知
- 可以从网络获取最新信息
- 通过 MCP 可以从外部数据源拉取（Google Drive、Figma、Slack）

### 4. 自动化繁琐任务

- 修复 lint 问题
- 解决合并冲突
- 编写发布说明
- 在单个命令中运行或在 CI 中自动运行

---

## 开发者喜爱的原因

### 在终端中工作

- 无需单独的聊天窗口或 IDE
- 在你已经使用的工具中与你会面

### 采取行动

- 直接编辑文件
- 运行命令
- 创建提交
- MCP 集成使其能够读取设计文档、更新 Jira 工单、使用自定义开发者工具

### Unix 哲学

可组合且可脚本化：

```bash
# 监控日志并在异常时通知
tail -f app.log | claude -p "Slack me if you see any anomalies"

# CI 中自动翻译
claude -p "If there are new text strings, translate them into French and raise a PR"
```

### 企业就绪

- 使用 Claude API 或托管在 AWS/GCP
- 内置企业级安全、隐私和合规性

---

## CLAUDE.md 与 Claude Code 的集成

### 什么是 CLAUDE.md

CLAUDE.md 是一个特殊文件，Claude 在开始对话时会自动拉入上下文。它是向 Claude 提供持久项目上下文的主要机制。

### 放置位置

| 位置 | 用途 |
|-----|------|
| 仓库根目录 | 最常见，项目级配置 |
| 父目录 | 适用于 monorepo |
| 子目录 | 按需拉入特定目录内容 |
| 主目录 (`~/.claude/CLAUDE.md`) | 全局应用于所有会话 |

### 应该包含的内容

- **Bash 命令**：npm run build、npm run typecheck
- **核心文件和实用函数**：关键模块位置
- **代码风格指南**：使用 ES 模块、解构导入等
- **测试说明**：如何运行测试
- **仓库约定**：分支命名、合并策略
- **开发环境设置**：pyenv 使用、编译器要求
- **项目特有的警告或怪癖**

### 最佳实践

1. **保持简洁和人类可读**
2. **迭代优化**：像常用提示一样优化
3. **使用 # 键**：快速添加指令让 Claude 自动纳入
4. **强调重要内容**：使用 "IMPORTANT" 或 "YOU MUST"
5. **定期优化**：Anthropic 会通过提示优化器运行这些文件

### 使用 /init 初始化

```bash
claude
> /init
```

Claude 会自动生成适合你项目的 CLAUDE.md。这是起点，不是成品——需要根据团队实际做法进行审查和完善。

---

## 记忆和上下文策略

Claude Code 采用混合模型：

1. **CLAUDE.md 文件**：在上下文开始时天真地放入
2. **glob 和 grep 原语**：允许它导航环境并即时检索文件
3. **待办事项列表模式**：跟踪复杂任务的进度
4. **NOTES.md 文件**：维护跨工具调用的关键上下文和依赖关系

---

## 下一步

| 资源 | 说明 |
|-----|------|
| [快速开始](/docs/en/quickstart) | 通过实际示例查看 Claude Code 的操作 |
| [常见工作流程](/docs/en/common-workflows) | 典型任务的分步指南 |
| [故障排除](/docs/en/troubleshooting) | 常见问题的解决方案 |
| [IDE 设置](/docs/en/vs-code) | 将 Claude Code 添加到你的 IDE |

---

## 总结

### Claude Code 核心特点

| 特点 | 说明 |
|-----|------|
| 代理式 | 不仅建议，还采取行动 |
| 终端原生 | 在你已有的工作流中运行 |
| 可组合 | 遵循 Unix 哲学 |
| 企业就绪 | 安全、隐私、合规 |

### CLAUDE.md 的作用

> CLAUDE.md 是 Claude Code 的"记忆卡"——每次会话自动加载，提供持久的项目上下文。

---

*来源：Anthropic 官方 Claude Code 文档*
