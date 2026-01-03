# Claude Code 最佳实践：CLAUDE.md 深度指南

> 原文：https://www.anthropic.com/engineering/claude-code-best-practices
> 来源：Anthropic 官方工程博客
> 作者：Boris Cherny

---

## 概述

Claude Code 是 Anthropic 的命令行代理式编码工具，设计为灵活、无偏见的强大工具，提供"接近原始模型访问，不强制特定工作流程"。

---

## 一、创建 CLAUDE.md 文件

### 什么是 CLAUDE.md

CLAUDE.md 是一个特殊文件，Claude 会自动将其纳入上下文。这是记录以下内容的理想位置：

- **Bash 命令**：常用命令及其用途
- **核心文件和实用函数**：关键模块位置
- **代码风格指南**：团队编码约定
- **测试说明**：如何运行和验证测试
- **仓库约定**：分支命名、合并策略等
- **开发环境设置**：pyenv 使用、编译器要求
- **项目特有的警告或怪癖**

### 文件位置

| 位置 | 用途 |
|-----|------|
| 仓库根目录 | 最常见，签入 git 与团队共享 |
| CLAUDE.local.md | 本地版本，添加到 .gitignore |
| 父目录 | 适用于 monorepo |
| 子目录 | 按需拉入特定目录内容 |
| 主目录 (~/.claude/CLAUDE.md) | 全局应用于所有会话 |

---

## 二、调优 CLAUDE.md 文件

### 核心原则

> "你的 CLAUDE.md 文件成为 Claude 提示的一部分，所以它们应该像任何常用提示一样进行优化。常见错误是添加大量内容而不迭代其有效性。"

### 调优方法

#### 1. 使用 # 键快速添加

按 `#` 键给 Claude 一个指令，它会自动纳入相关的 CLAUDE.md。许多工程师在编码时频繁使用 `#` 来记录命令、文件和风格指南，然后将 CLAUDE.md 更改包含在提交中。

#### 2. 使用提示优化器

在 Anthropic，我们偶尔会通过提示优化器运行 CLAUDE.md 文件。

#### 3. 强调重要内容

调优指令时添加强调（如 "IMPORTANT" 或 "YOU MUST"）以提高遵守度。

### 示例 CLAUDE.md

```markdown
# 项目配置

## Bash 命令
- `npm run build` - 构建项目
- `npm run typecheck` - 类型检查
- `npm run lint` - 代码检查
- `npm test` - 运行测试

## 代码风格
IMPORTANT:
- 使用 ES 模块，不使用 CommonJS
- 解构导入
- 优先使用 const 和 let，避免 var
- 使用 TypeScript 严格模式

## 测试要求
YOU MUST:
- 每个新功能都需要测试
- 修改前运行完整测试套件
- 使用 Jest 进行单元测试

## 工作流程
1. 创建功能分支
2. 编写测试
3. 实现功能
4. 运行所有检查
5. 创建 PR
```

---

## 三、管理工具权限

### 默认行为

Claude 默认会请求系统修改操作的权限。

### 管理权限的方法

| 方法 | 说明 |
|-----|------|
| 会话中选择 | 选择"始终允许" |
| /permissions 命令 | 交互式管理权限 |
| 配置文件 | 编辑 `.claude/settings.json` 或 `~/.claude.json` |
| CLI 标志 | 使用 `--allowedTools` |

---

## 四、常用工作流程

### 探索、计划、编码、提交

这是推荐的四步工作流程：

| 步骤 | 操作 | 说明 |
|-----|------|------|
| 1 | 阅读相关文件 | 让 Claude 检查代码，暂不写任何内容 |
| 2 | 制定计划 | 使用扩展思考触发词 |
| 3 | 实施 | 编码时增量验证 |
| 4 | 提交 | 包括 README/changelog 更新 |

### 扩展思考触发词

按思考预算从低到高：
- `"think"` - 基础思考
- `"think hard"` - 更深入思考
- `"think harder"` - 更多思考
- `"ultrathink"` - 最大思考预算

### 测试驱动开发

1. 基于预期输入/输出编写测试
2. 运行测试确认失败
3. 提交测试
4. 编写代码使测试通过
5. 提交代码

> "Claude 在有明确目标可迭代时表现最佳——视觉模型、测试用例或其他输出形式。"

---

## 五、优化工作流程

### 指令要具体

**差**：`"add tests for foo.py"`

**好**：`"write a new test case for foo.py, covering the edge case where the user is logged out. avoid mocks."`

### 使用 /clear 命令

长会话期间，累积的对话和文件会降低性能。在任务之间频繁使用 `/clear`。

### 尽早且经常纠正

主动协作比自主自动接受模式产生更好的结果：

- 编码前请求计划，批准后再继续
- 按 `Escape` 在任何阶段中断
- 双击 `Escape` 回到历史记录探索替代方案
- 让 Claude 撤销更改

---

## 六、多 Claude 工作流程

### 分离编写和验证

一个 Claude 编写代码，另一个审查，使用 `/clear` 或单独终端保持隔离上下文。

### Git Worktrees

比检出更轻量，允许多个独立任务同时进行：

```bash
git worktree add ../project-feature-a feature-a
cd ../project-feature-a && claude
```

### 技巧

- 一致命名
- 每个 worktree 一个终端
- Mac 上使用 iTerm2 通知
- 单独 IDE 窗口
- 清理使用 `git worktree remove`

---

## 总结

### CLAUDE.md 核心最佳实践

| 实践 | 说明 |
|-----|------|
| 简洁 | 保持文件精简 |
| 迭代 | 像提示一样优化 |
| 强调 | 使用 IMPORTANT/YOU MUST |
| 结构化 | 清晰的章节划分 |
| 版本控制 | 与代码一起提交 |

### 工作流程最佳实践

| 实践 | 说明 |
|-----|------|
| 先规划 | 探索 → 计划 → 编码 |
| 测试驱动 | 给 Claude 明确目标 |
| 主动协作 | 尽早纠正 |
| 清理上下文 | 频繁使用 /clear |
| 并行工作 | 使用 worktrees 和多终端 |

---

*来源：Anthropic 官方工程博客 - Boris Cherny*
