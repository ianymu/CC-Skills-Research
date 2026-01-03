# 为真实世界装备代理：Agent Skills 工程指南

> 原文：https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills
> 来源：Anthropic 官方工程博客
> 发布日期：2025年12月18日

---

## 概述

随着模型能力的提升，Anthropic 现在可以构建与完整计算环境交互的通用代理。Claude Code 例如可以使用本地代码执行和文件系统跨领域完成复杂任务。

这促使 Anthropic 创建了 **Agent Skills**：代理可以动态发现和加载的有组织的指令、脚本和资源文件夹，以在特定任务上表现更好。

---

## 什么是 Agent Skills

### 定义

> "Skills 是有组织的指令、脚本和资源文件夹，代理可以动态发现和加载，以在特定任务上表现更好。"

### 核心作用

Skill 是包含 SKILL.md 文件的目录，其中包含有组织的指令、脚本和资源，为代理提供额外能力。

---

## 渐进式披露架构

### 设计原则

**渐进式披露**是使 Agent Skills 灵活且可扩展的核心设计原则。

> "像一本组织良好的手册，从目录开始，然后是具体章节，最后是详细附录，skills 让 Claude 仅在需要时加载信息。"

### 三级结构

| 级别 | 内容 | 加载时机 |
|-----|------|---------|
| **第一级** | 元数据 (YAML frontmatter) | 启动时加载到系统提示 |
| **第二级** | 完整 SKILL.md | skill 被确定相关时 |
| **第三级** | 补充文件 | 特定任务需要时 |

### 示例结构

```
.claude/skills/pdf-expert/
├── SKILL.md           # 第一级 + 第二级
├── reference.md       # 第三级：按需加载
├── forms.md           # 第三级：按需加载
└── scripts/
    └── extract.py     # 辅助脚本
```

---

## 实际示例：PDF Skills

Anthropic 展示了一个 PDF 操作 skill，使 Claude 能够填写表单——这是其默认能力之外的任务。

### 工作原理

1. **Skill 包含 Python 脚本**：用于确定性操作，如提取表单字段
2. **避免上下文膨胀**：无需将整个文档加载到上下文窗口
3. **精确操作**：脚本处理精确任务，Claude 处理理解和推理

---

## 开发指南

### 1. 从评估开始

```
运行代表性任务 → 识别能力差距 → 增量构建 skills
```

通过在代表性任务上运行代理并观察它们在哪里挣扎或需要额外上下文来识别代理能力的具体差距。然后增量构建 skills 来解决这些缺陷。

### 2. 为规模而结构化

| 情况 | 建议 |
|-----|------|
| SKILL.md 变得笨重 | 分割内容到单独文件并引用 |
| 互斥或很少一起使用的上下文 | 保持路径分离以减少 token 使用 |

### 3. 从 Claude 的角度思考

- 监控 Claude 如何在真实场景中使用你的 skill
- 基于观察进行迭代
- 特别注意 skill 的 **name** 和 **description**

### 4. 与 Claude 迭代

与模型协作，将成功的方法捕获到可重用的 skill 组件中。

---

## 安全考虑

### ⚠️ 重要警告

**强烈建议仅使用来自可信来源的 Skills**：你自己创建的或从 Anthropic 获得的。

| 检查项 | 说明 |
|-------|------|
| 代码依赖 | 审计所有捆绑的脚本 |
| 资源文件 | 检查所有包含的文件 |
| 网络指令 | 警惕指向外部源的指令 |
| 工具权限 | 验证 allowed-tools 列表 |

---

## 平台支持

Agent Skills 在以下平台支持：

- ✅ Claude.ai
- ✅ Claude Code
- ✅ Claude Agent SDK
- ✅ Claude Developer Platform

---

## 未来方向

### 扩展生命周期

Anthropic 计划扩展 skills 生命周期：创建、编辑、发现、共享

### MCP 集成

探索与模型上下文协议 (MCP) 服务器的互补集成

### 自主 Skills

长期愿景包括使代理能够自主创建、编辑和评估自己的 skills

---

## SKILL.md 模板

```yaml
---
name: my-skill-name
description: 清晰描述何时以及为什么使用此 skill。
             这是 Claude 决定是否激活 skill 的主要信号。
allowed-tools: Read, Write, Bash, WebFetch
---

# Skill 名称

## 何时使用
描述此 skill 适用的场景。

## 核心指令
1. 第一步操作
2. 第二步操作
3. 第三步操作

## 重要注意事项
IMPORTANT: 关键要求或约束

## 示例
提供使用示例帮助 Claude 理解预期行为。
```

---

## 总结

### 核心要点

| 要点 | 说明 |
|-----|------|
| 渐进式披露 | 仅加载需要的内容 |
| 从评估开始 | 识别差距再构建 |
| 结构化内容 | 大文件分割成多个 |
| 安全第一 | 仅信任来源 |
| 持续迭代 | 与 Claude 协作优化 |

### 最佳实践清单

- [ ] 运行代表性任务识别能力差距
- [ ] 增量构建 skills
- [ ] 保持 SKILL.md 简洁
- [ ] 大内容分割到单独文件
- [ ] 使用脚本处理确定性操作
- [ ] 仅授予必要的工具权限
- [ ] 从可信来源安装 skills
- [ ] 监控使用模式并迭代

---

*来源：Anthropic 官方工程博客*
