---
title: "练习 2 - 智能体模式"
description: "在 Visual Studio Code 中使用 Copilot Chat 智能体模式规划并实现更改。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

智能体模式可让 Copilot 探索工作区、编辑文件、运行工具并迭代修复问题。

## 开始任务

1. 打开 Copilot Chat。
2. 选择智能体模式。
3. 提供明确的目标、验收标准和相关约束。
4. 要求在编辑前创建简要计划。

```plaintext
Implement the filtering issue. Inspect the project, propose a short plan, then add focused tests and relevant checks.
```

## 审查更改

合并前检查：

- 使用源代码管理视图查看所有更改。
- 确信未修改无关文件。
- 审查测试覆盖的行为。
- 运行项目提供的检查。

## 验证界面

启动应用，并在集成浏览器或 Codespace 转发的浏览器中验证筛选行为。

> [!IMPORTANT]
> 不要只依赖聊天回复。应审查代码、测试和实际界面。

## 总结和后续步骤

你已使用智能体模式实现并验证更改。接下来，[连接 MCP服务器][next-lesson]。

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
