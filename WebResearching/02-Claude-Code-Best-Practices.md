# Claude Code 最佳实践：代理式编码指南

> 原文：https://www.anthropic.com/engineering/claude-code-best-practices
> 作者：Boris Cherny

---

## 概述

Claude Code 是 Anthropic 的命令行代理式编码工具，设计为灵活、无偏见的强大工具，提供"接近原始模型访问，不强制特定工作流程"。本文概述了在各种代码库、语言和环境中经过验证的有效模式。

---

## 一、自定义设置

### 1. 创建 CLAUDE.md 文件

特殊文件，Claude 会自动纳入上下文。应记录：

- Bash 命令及其用途
- 核心文件和实用函数
- 代码风格指南
- 测试说明
- 仓库约定（分支、合并策略）
- 开发环境设置要求
- 项目特定的注意事项或警告

**放置位置**：
- 仓库根目录
- 父目录（适用于 monorepo）
- 子目录
- 主目录（全局应用）

### 2. 调优 CLAUDE.md 文件

这些文件成为提示的一部分，需要迭代优化。**常见错误**是添加大量内容而不迭代其有效性。

**技巧**：
- 按 `#` 让 Claude 自动纳入指令
- 使用强调语言如 "IMPORTANT" 或 "YOU MUST" 增强遵守度
- Anthropic 会定期通过提示优化器运行这些文件

### 3. 管理允许的工具

Claude 默认请求系统修改操作的权限。管理权限通过：
- 会话期间的"始终允许"选择
- `/permissions` 命令
- 手动编辑 `.claude/settings.json` 或 `~/.claude.json`
- `--allowedTools` CLI 标志

### 4. 安装 gh CLI

`gh` CLI 使 Claude 能够与 GitHub 交互，处理问题、PR 和评论。

---

## 二、赋予 Claude 更多工具

### 1. Bash 工具

继承你的 bash 环境，但需要明确指导自定义工具。告诉 Claude 工具名称和示例，建议运行 `--help`，在 CLAUDE.md 中记录常用工具。

### 2. MCP（模型上下文协议）

Claude Code 同时作为 MCP 服务器和客户端，通过以下方式连接多个服务器：
- 项目配置
- 全局配置
- 签入的 `.mcp.json` 文件（可跨团队共享）

使用 `--mcp-debug` 标志排查配置问题。

### 3. 自定义斜杠命令

在 `.claude/commands` 文件夹中存储 Markdown 格式的提示模板。使用 `$ARGUMENTS` 关键字进行参数化。

**示例**：
```
/project:fix-github-issue 1234
```

---

## 三、常用工作流程

### 1. 探索、计划、编码、提交

这是一个强调实施前规划的四步工作流程：

| 步骤 | 操作 | 说明 |
|-----|------|------|
| 1 | 阅读相关文件 | 让 Claude 检查代码，暂不写任何内容 |
| 2 | 制定计划 | 使用 "think"/"think hard"/"ultrathink" 触发扩展思考 |
| 3 | 实施 | 编码时增量验证解决方案的合理性 |
| 4 | 提交 | 包括 README/changelog 更新 |

**重要**：跳过步骤 1-2 会导致 Claude 直接跳到编码，降低解决方案质量。

### 2. 测试驱动开发

Anthropic 推荐的另一个工作流程：

1. 基于预期输入/输出对编写测试
2. 运行测试确认失败
3. 提交测试
4. 编写代码使测试通过（迭代直到全部通过）
5. 提交代码

> "Claude 在有明确目标可迭代时表现最佳——视觉模型、测试用例或其他输出形式。"

### 3. 视觉迭代

对于 UI 工作，通过以下方式提供视觉目标：
- 浏览器截图（使用 Puppeteer MCP 服务器或 iOS 模拟器 MCP）
- 设计稿（复制/粘贴或拖放）
- 让 Claude 实施、截图、迭代直到匹配设计稿

### 4. 安全 YOLO 模式

`claude --dangerously-skip-permissions` 绕过权限检查。

**警告**：这很危险，建议使用无互联网访问的容器化环境。

### 5. 代码库问答

像与同事配对编程一样向 Claude 提问。无需特殊提示。

**示例问题**：
- 日志系统如何工作？
- 如何创建 API 端点？
- Rust 语法问题
- 实现中的边缘情况
- API 设计原理

### 6. Git 操作

Claude 可处理 90%+ 的 git 交互：
- 搜索历史回答设计/实施问题
- 基于 diff 和上下文编写提交消息
- 复杂操作（回滚、rebase 冲突、补丁移植）

### 7. GitHub 交互

- 使用简写 "pr" 创建拉取请求
- 一次性修复代码审查评论
- 处理构建失败和 linter 警告
- 自动标签进行问题分类

### 8. Jupyter Notebooks

研究人员在 VS Code 中使用 Claude Code 处理 `.ipynb` 文件，解释包括图像在内的输出。明确请求"美观"的可视化有助于优化人类查看。

---

## 四、优化工作流程

### 1. 指令要具体

具体性显著提高首次尝试成功率。

**差**：`"add tests for foo.py"`
**好**：`"write a new test case for foo.py, covering the edge case where the user is logged out. avoid mocks."`

### 2. 提供图像

Claude 擅长处理视觉上下文：
- 截图（macOS: `cmd+ctrl+shift+4` 复制到剪贴板，`ctrl+v` 粘贴）
- 拖放图像
- 文件路径

### 3. 提及特定文件

使用 tab 补全引用文件和文件夹。

### 4. 提供 URL

在提示旁粘贴 URL；使用 `/permissions` 白名单域名。

### 5. 尽早且经常纠正

主动协作比自主自动接受模式产生更好的结果：
- 编码前请求计划，批准后再继续
- 按 Escape 在任何阶段中断
- 双击 Escape 回到历史记录探索替代方案
- 让 Claude 撤销更改

### 6. 使用 /clear 命令

长会话期间，累积的对话和文件会降低性能。在任务之间频繁使用 `/clear`。

### 7. 复杂工作流程使用清单

对于大型任务（代码迁移、大量 lint 修复），让 Claude 使用 Markdown 文件作为工作草稿和清单。

### 8. 向 Claude 传递数据

多种方法：
- 复制/粘贴（最常见）
- 管道传入（如 `cat foo.txt | claude`）
- 告诉 Claude 通过 bash、MCP 或自定义命令拉取
- 让 Claude 读取文件或获取 URL

---

## 五、Headless 模式用于基础设施

使用 `-p` 标志和 `--output-format stream-json` 实现非交互式使用，可用于 CI、pre-commit hooks 和构建脚本。

### 问题分类

通过 GitHub 事件自动标记新问题。

### Linting

Claude 提供超越传统 linting 的主观代码审查，捕获拼写错误、过时评论和误导性命名。

---

## 六、多 Claude 工作流程

### 1. 分离编写和验证

一个 Claude 编写代码，另一个审查，使用 `/clear` 或单独终端保持隔离上下文。

### 2. 多仓库检出

在不同终端标签中打开 3-4 个单独检出，循环检查进度和批准权限。

### 3. Git Worktrees

比检出更轻量，允许多个独立任务同时进行。

```bash
git worktree add ../project-feature-a feature-a
cd ../project-feature-a && claude
```

**技巧**：
- 一致命名
- 每个 worktree 一个终端
- Mac 上使用 iTerm2 通知
- 单独 IDE 窗口
- 清理使用 `git worktree remove`

### 4. Headless 与自定义工具

**扇出模式**（迁移/分析）：生成任务列表，循环调用 Claude，迭代优化提示。

**管道模式**（数据/处理工作流）：`claude -p "<prompt>" --json | your_command`

---

## 总结

### 核心最佳实践

1. **CLAUDE.md 是基础**：记录项目上下文、命令和约定
2. **工作流程要有结构**：探索 → 计划 → 编码 → 提交
3. **测试驱动**：给 Claude 明确的迭代目标
4. **主动协作**：尽早纠正比自动接受更好
5. **并行工作**：使用多 Claude、worktrees 和子代理
6. **上下文管理**：频繁使用 /clear，保持上下文干净

---

*作者：Boris Cherny，感谢 Daisy Hollman、Ashwin Bhat、Cat Wu 等 Anthropic 工程师的贡献*
