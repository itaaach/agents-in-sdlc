---
title: "练习 3 - MCP"
description: "在 Visual Studio Code 中配置 MCP服务器以连接外部工具和数据。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Model Context Protocol（MCP）允许 Copilot 使用外部工具和服务。

## 配置服务器

1. 打开 VS Code 的 MCP 配置。
2. 添加所需服务器及其传输方式。
3. 启动服务器并确认其状态。
4. 重启或重新加载 Copilot Chat，以显示可用工具。

## 使用工具

向智能体提供明确任务，例如：

```plaintext
Use the browser tool to open the app, test filtering, and report any console errors.
```

审查智能体调用的工具和参数，并确认结果与界面行为一致。

> [!NOTE]
> MCP 工具具有实际副作用。只授予完成任务所需的权限，并审查生成的操作。

## 总结和后续步骤

你已连接外部工具并用于验证任务。接下来，[创建自定义智能体][next-lesson]。

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
