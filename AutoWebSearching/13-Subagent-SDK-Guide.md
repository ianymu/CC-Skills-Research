# 使用 Claude Code SDK 构建代理：子代理完全指南

> 原文：https://blog.promptlayer.com/building-agents-with-claude-codes-sdk/
> 来源：PromptLayer Blog（AI 工具博客）

---

## 概述

Claude Code SDK 使开发者能够在 headless 模式下使用 Anthropic 的代理框架创建 AI 代理。它暴露了驱动 Claude Code 的相同工具，允许构建者构建可重复、生产就绪的代理，无需重新实现工具调用。

---

## 相对于传统方法的关键优势

SDK 与专注于自动完成的助手有根本区别：

| 方面 | 传统方法 | Claude Code SDK |
|-----|---------|-----------------|
| 代码库索引 | 预索引 | 按需代理搜索 |
| 搜索方式 | RAG 管道 | grep、find、glob |
| 上下文管理 | 固定窗口 | 自动摘要的大上下文 |

---

## 核心能力

| 能力 | 说明 |
|-----|------|
| 文件操作 | read/write/grep/glob |
| Bash shell 命令 | 完整的命令行访问 |
| Web API 调用 | 通过 WebFetch |
| 多语言代码执行 | Python、Node.js 等 |
| Git 版本控制 | 完整的 git 操作 |

---

## 五个核心构建块

### 1. 工具 (Tools)

通过为每个任务指定 `allowed_tools` 实现**最小权限访问**，将功能限制在每个代理真正需要的范围内。

```python
options = ClaudeCodeOptions(
    allowed_tools=["Read", "Grep"],  # 仅读取权限
    permission_mode="manual"
)
```

### 2. MCP 扩展

模型上下文协议通过 `create_sdk_mcp_server()` 启用外部服务器和进程内工具，支持数据库、电子邮件和向量搜索。

### 3. 子代理 (Subagents)

在 `.claude/agents` 中使用带有 YAML frontmatter 的 Markdown 定义的专门代理，每个都有：
- 隔离上下文
- 受限工具集
- 角色特定的系统提示

### 4. 内存与上下文

`CLAUDE.md` 草稿本在会话之间维护持久状态，SDK 遵守仓库级配置。

### 5. 运行时管理

- 自动上下文压缩
- 流式响应
- 异步/同步操作
- 类型化错误处理

---

## 构建第一个代理：分步指南

### 步骤 1：定义角色

```python
from claude_code_sdk import ClaudeCodeOptions

options = ClaudeCodeOptions(
    system_prompt="你是一个专注于安全的 Python 代码审查员",
    cwd="/path/to/project"
)
```

### 步骤 2：设置操作参数

```python
options = ClaudeCodeOptions(
    allowed_tools=["Read", "Grep"],
    permission_mode="manual",
    max_turns=5
)
```

### 步骤 3：高级查询接口

```python
async for msg in query("Review main.py for security issues",
                       options=options):
    for block in msg.content:
        if block.type == "text":
            print(block.text)
```

### 步骤 4：多轮对话的持久客户端

```python
from claude_code_sdk import ClaudeSDKClient

async with ClaudeSDKClient(options=options) as client:
    await client.query("Find all SQL queries in the codebase")
```

### 步骤 5：自定义工具集成

```python
from claude_code_sdk import tool

@tool("security_scan", "Scan code for vulnerabilities",
      args_schema={"file": str})
async def security_scanner(args):
    file_path = args["file"]
    return {"content": [{"type": "text",
                        "text": f"Scanned {file_path}"}]}
```

### 步骤 6：子代理创建

创建 `.claude/agents/sql-expert.md`：

```yaml
---
name: sql-expert
description: 分析和优化 SQL 查询
allowed_tools: ["Read", "Grep"]
model: claude-3-sonnet
---

你是 SQL 优化专家。

分析 SQL 时：
1. 识别性能问题
2. 建议索引策略
3. 优化查询结构
4. 评估执行计划
```

---

## 安全与治理

### 权限模式

| 模式 | 说明 |
|-----|------|
| `manual` | 每个操作需要批准（默认） |
| `acceptEdits` | 自动批准文件更改 |
| `acceptAll` | 完全自主操作 |

### 实现安全钩子

```python
async def bash_safety_hook(event):
    if "rm -rf" in event.arguments.get("command", ""):
        return {"error": "Dangerous command blocked"}
    return None

options.hooks = [PreToolUseHook(bash_safety_hook,
                                tool_name="Bash")]
```

### 最佳实践

- 使用最小工具集的子代理
- 按领域维护独立上下文
- 设置适当的超时和最大轮次限制
- 启用全面的日志和监控
- 为敏感数据配置私有云部署

---

## 实际用例

### 开发自动化

- 重构
- 迁移
- 测试生成
- PR 审查
- 通过 GitHub Actions 触发的自动发布说明

### 多代理管道

复杂工作流如文档生成：

```
图表提取 → 图像生成 → 格式编译 → 编排
```

### 内容创建

链式工作流：

```
研究 → 草稿 → 编辑 → 视觉
```

通过 `CLAUDE.md` 指南维护风格一致性。

### 领域特定助手

- 法律条款查找
- 财务分析
- 技术文档提取
- 客户支持自动化

---

## 生产考虑

| 考虑 | 建议 |
|-----|------|
| API 速率限制 | 尊重限制，实现退避 |
| 提示缓存 | 启用以提高效率 |
| 诊断 | 使用 `claude doctor` 定期检查 |
| 重试逻辑 | 指数退避 |
| 子代理隔离 | 最小权限运行 |

---

## 核心理念

> 框架通过允许代理自主完成任务来消除样板代码。开发者定义目标而非微管理工具交互，无需维护 RAG 管道或手写代理循环。

---

## 总结

### SDK 子代理优势

| 优势 | 说明 |
|-----|------|
| 即用工具 | 无需重新实现 |
| 隔离上下文 | 防止污染 |
| 权限控制 | 最小权限原则 |
| 持久状态 | CLAUDE.md 支持 |
| 可组合 | 多代理协作 |

### 入门清单

- [ ] 安装 claude-code-sdk
- [ ] 配置认证
- [ ] 创建第一个简单代理
- [ ] 添加子代理用于专业任务
- [ ] 实现安全钩子
- [ ] 测试和迭代

---

*来源：PromptLayer Blog - AI 工具博客*
