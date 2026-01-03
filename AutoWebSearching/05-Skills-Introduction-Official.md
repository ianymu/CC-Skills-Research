# Agent Skills 官方介绍

> 原文：https://claude.com/blog/skills (原 https://www.anthropic.com/news/skills)
> 来源：Anthropic/Claude 官方博客
> 发布日期：2025年10月

---

## 概述

Anthropic 推出了 **Agent Skills**，这是一项使 Claude 能够提升专业任务表现的新功能。Skills 是包含指令、脚本和资源的文件夹，Claude 会在与用户请求相关时动态加载。

---

## 核心特性

### 四大关键特性

| 特性 | 说明 |
|-----|------|
| **可组合** | 多个 skills 自动协同工作，Claude 识别哪些与当前任务匹配 |
| **可移植** | 相同的 skill 格式在 Claude 应用、Claude Code 和 API 中都能工作 |
| **高效** | 仅在需要时加载必要信息 |
| **强大** | Skills 可以包含可执行代码，用于传统编程优于 token 生成的任务 |

---

## 产品集成

### Claude Apps

- **可用性**：Pro、Max、Team 和 Enterprise 订阅者
- **预建 Skills**：文档创建（PowerPoint、Excel、Word、PDF）
- **自定义 Skills**：可构建自定义 skills
- **Skill Creator**：交互式引导创建流程的 skill

### Claude Developer Platform

- **新端点**：`/v1/skills` 提供对自定义 skill 版本的编程控制
- **要求**：Skills 需要 Code Execution Tool beta
- **管理**：开发者可以通过 Claude Console 管理 skills

### Claude Code

- **插件市场**：通过 anthropics/skills 插件安装 skills
- **自动加载**：相关时自动加载
- **手动安装**：添加到 `~/.claude/skills`

---

## 使用场景

### 合作伙伴案例

| 公司 | 应用场景 |
|-----|---------|
| **Box** | 将存储文件转换为遵循组织标准的格式化演示文稿和电子表格 |
| **Canva** | 自定义代理并扩展代理工作流程能力 |
| **Notion** | 使 Claude 能够更高效地从问题过渡到可操作的结果 |
| **Rakuten** | 简化会计工作流程，将多电子表格分析从几天减少到几小时 |

---

## Skill 结构

### 基本结构

```
my-skill/
├── SKILL.md           # 主定义文件（必需）
├── scripts/           # 可执行脚本（可选）
├── references/        # 参考文档（可选）
└── assets/            # 资源文件（可选）
```

### SKILL.md 格式

```yaml
---
name: my-skill
description: 描述何时使用此 skill
allowed-tools: Read, Write, Bash
---

# Skill 指令

当用户需要 [任务] 时：

1. 首先，[步骤1]
2. 然后，[步骤2]
3. 最后，[步骤3]
```

---

## 渐进式披露

Skills 使用渐进式披露模型减少上下文消耗：

### 三级加载

| 级别 | 内容 | 加载时机 |
|-----|------|---------|
| 第一级 | 元数据（name + description） | 会话开始时 |
| 第二级 | 完整 SKILL.md | skill 被激活时 |
| 第三级 | 补充文件 | 特定任务需要时 |

这种设计使每个 skill 仅消耗几十个 token 用于发现，完整详情仅在相关时加载。

---

## 开源标准

### agentskills.io

Agent Skills 规范作为开放标准发布在 agentskills.io。这意味着：

- 你创建的 skills 不局限于 Claude
- 相同的 skill 格式可在采用该标准的 AI 平台和工具中工作
- 促进跨平台的互操作性

---

## 安全考虑

### ⚠️ 重要警告

| 风险 | 建议 |
|-----|------|
| 信任来源 | 仅使用来自 Anthropic 或你自己创建的 skills |
| 代码审计 | 彻底审查不熟悉的 skills |
| 权限控制 | 限制 skill 的工具访问权限 |
| 网络指令 | 警惕指向外部源的指令 |

> Skills 通过指令和代码为 Claude 提供新能力，虽然这使它们强大，但也意味着恶意 Skill 可以指示 Claude 以不符合 Skill 声明目的的方式调用工具或执行代码。

---

## 入门资源

| 资源 | 链接 |
|-----|------|
| 用户指南 | Claude 帮助中心 |
| API 文档 | Claude Developer Platform |
| Claude Code 文档 | code.claude.com/docs |
| 示例 Skills | github.com/anthropics/skills |

---

## 总结

### Skills 的价值

| 价值 | 说明 |
|-----|------|
| 专业化 | 将通用代理转变为领域专家 |
| 可重用 | 一次创建，多次使用 |
| 可共享 | 团队和社区共享 |
| 高效 | 渐进式加载减少上下文消耗 |
| 开放 | 作为开放标准发布 |

### 核心要点

1. Skills 是包含指令、脚本和资源的文件夹
2. Claude 自动识别何时使用相关 skills
3. 支持 Claude Apps、Claude Code 和 API
4. 作为开放标准发布，跨平台可用
5. 仅从可信来源使用 skills

---

*来源：Anthropic/Claude 官方博客*
