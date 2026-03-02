# OpenCode Skill 指南

本仓库用于记录 OpenCode 的使用方法和技巧。

## 目录

- [基础用法](#基础用法)
- [OpenCode Controller](#opencode-controller)
- [命令参考](#命令-reference)
- [常见问题](#常见问题)

---

## 基础用法

### 安装 OpenCode

```bash
npm install -g opencode
```

### 常用命令

| 命令 | 说明 |
|------|------|
| `opencode` | 启动交互式 TUI |
| `opencode web` | 启动网页版 |
| `opencode pr <number>` | 拉取 PR 并开始编码 |
| `opencode stats` | 查看 token 使用 |
| `opencode models` | 列出可用模型 |
| `opencode serve` | 启动无头服务器模式 |

---

## OpenCode Controller

这是一个用于通过 Slash Commands 控制 OpenCode 的 Skill。

### 核心规则

- Clawdbot 不写代码
- 所有规划和编码都在 OpenCode 内完成

### 会话管理

使用 `/sessions` 打开会话选择器

### Agent 模式控制

使用 `/agents` 切换 Agent 模式：
- **Plan** - 规划模式，只分析任务和制定计划
- **Build** - 构建模式，执行代码实现

### 模型选择

使用 `/models` 选择 AI 模型提供商

### 工作流程

1. 选择 AI 提供商
2. 启动/选择会话
3. 使用 Plan 模式分析任务
4. 确认计划后切换到 Build 模式实现
5. 重复 Plan → Build 循环直到完成

### 参考文档

- [command-cheatsheet.md](references/command-cheatsheet.md) - 命令速查表
- [workflow.md](references/workflow.md) - 完整工作流
- [session-management.md](references/session-management.md) - 会话管理
- [plan-vs-build.md](references/plan-vs-build.md) - Plan vs Build 模式
- [model-selection.md](references/model-selection.md) - 模型选择
- [question-handling.md](references/question-handling.md) - 问题处理
- [failure-handling.md](references/failure-handling.md) - 失败处理

---

## 命令 Reference

更多命令请参考 `opencode --help`

---

## 常见问题

> 建设中...
