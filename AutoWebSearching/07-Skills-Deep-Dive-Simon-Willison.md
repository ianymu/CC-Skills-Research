# Claude Skills 深度分析：可能比 MCP 更重要

> 原文：https://simonwillison.net/2025/Oct/16/claude-skills/
> 来源：Simon Willison's Weblog（知名技术博客）
> 作者：Simon Willison

---

## 概述

Simon Willison 的分析揭示，Anthropic 的 Claude Skills 代表了比模型上下文协议 (MCP) 更重要的进步。Skills 作为"包含指令、脚本和资源的文件夹，Claude 可以在需要时加载"，实现专业任务执行。

---

## Skills 如何工作

### 优雅的简洁性

每个 skill 包含一个带有 YAML frontmatter 的 Markdown 文件和可选的配套脚本。Claude 在会话开始时扫描可用的 skills，读取简短描述——这是一种**仅消耗每个 skill 几十个 token** 的高效方法。完整详情仅在与用户请求相关时加载。

### 九月发布的文档能力

Claude 在九月发布的文档创建能力**完全使用 skills 实现**，现在在 Anthropic 的仓库中公开可用。

---

## 对编码环境的依赖

### 关键要求

> Skills 完全依赖于"模型能够访问文件系统、导航它的工具以及执行命令的能力"。

这一要求将 skills 与之前的能力扩展尝试（如 MCP 和 ChatGPT Plugins）区分开来。

### 示例：slack-gif-creator

Willison 用 slack-gif-creator skill 示例演示：Claude 编写导入 skill 库的 Python 代码，创建动画 GIF，并根据 Slack 的 2MB 限制验证文件大小——所有这些都通过 skill 框架内的可执行脚本完成。

---

## 相对于 MCP 的优势

### 实际优势

相对于 MCP 的实际优势是显著的：

| 问题 | MCP | Skills |
|-----|-----|--------|
| 上下文消耗 | GitHub 官方 MCP "消耗数万 token 的上下文" | 仅几十个 token 用于发现 |
| 功能发现 | 需要详细文档 | "LLM 知道如何调用 `cli-tool --help`" |
| 创建门槛 | 需要实现新的 CLI 工具 | 将 Markdown 文件放入文件夹 |

### 核心洞察

> "Skills 使开发者能够将 Markdown 文件放入文件夹，而不是实现新的 CLI 工具，大大降低了能力创建的门槛。"

---

## 真实世界应用

### 数据新闻自动化

Willison 设想了变革性的潜力：

> "想象一个充满 skills 的文件夹，涵盖以下任务...
> - 在哪里获取美国人口普查数据
> - 如何将不同格式的数据加载到 SQLite
> - 如何在线发布数据
> - 由经验丰富的数据记者定义的 skill
> - 如何构建干净、可读的数据可视化"

这种组合通过简单的文档而非复杂的工程创建专业代理——如数据新闻自动化。

---

## 为什么简洁性很重要

### 设计哲学

Willison 认为设计的极简主义是其最大优势。虽然有些人认为 skills "几乎算不上一个功能"，但他认为这种简洁性与 LLM 原则一致。

### MCP vs Skills 对比

| 方面 | MCP | Skills |
|-----|-----|--------|
| 规范 | "一个完整的协议规范，涵盖主机、客户端、服务器、资源、提示、工具、采样、根、引出和三种不同的传输" | "更接近 LLM 的精神——放入一些文本，让模型自己想办法" |
| 复杂性 | 协议驱动 | 文本驱动 |
| 实现 | 需要遵循规范 | 依赖 LLM 推理 |

---

## 未来影响

### Cambrian 大爆发

> "我预测 Skills 将出现一次 Cambrian 大爆发，让今年的 MCP 热潮相形见绌。"

### 跨平台兼容

特别是因为 skills 可以跨不同模型和工具工作——不仅限于 Claude 特定实现。

---

## Skills 的本质

### 不仅仅是提示

> "Skills 不仅仅是提示：仓库还包含数十个预编写的 Python 脚本来执行常见操作。例如 `pdf/scripts/fill_fillable_fields.py` 是一个自定义 CLI 工具，使用 pypdf 查找并填写一系列 PDF 表单字段。这是一套非常复杂的文档操作工具。"

### 能力组合

Skills 结合了：
1. **指令**：告诉 Claude 做什么
2. **脚本**：执行确定性操作
3. **资源**：提供额外上下文

---

## 总结

### 为什么 Skills 可能比 MCP 更重要

| 原因 | 说明 |
|-----|------|
| 低门槛 | Markdown 文件 vs 协议实现 |
| 高效率 | 几十个 token vs 数万 token |
| 自然发现 | LLM 原生理解 vs 需要文档 |
| 跨平台 | 不限于特定实现 |
| 可组合 | 简单文件夹组合 |

### 核心洞察

> "Claude Code 名称不当。它不仅仅是编码工具：它是通用计算机自动化工具。任何可以通过在计算机上输入命令实现的事情，现在都可以由 Claude Code 自动化。最好将其描述为通用代理。Skills 使这一点更加明显和显式。"

---

*来源：Simon Willison's Weblog - 知名技术博客作者*
