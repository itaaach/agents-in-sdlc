---
title: "练习 6 - MCP 与 Playwright"
description: "连接 Playwright MCP服务器，并让 Copilot 在真实浏览器中测试实现。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

MCP（Model Context Protocol）允许 Copilot 连接外部工具。Playwright MCP 可让智能体浏览页面并执行交互式检查。

## 配置 MCP

1. 打开仓库中的 MCP 配置。
2. 添加 Playwright MCP服务器配置。
3. 重启或重新加载 Copilot CLI，以加载服务器。
4. 确信服务器出现在可用工具中。

## 使用浏览器验证

启动应用，并要求智能体：

- 打开目标页面。
- 使用筛选控件。
- 验证显示的卡片。
- 检查空状态和错误状态。
- 检查相关控制台错误。

```plaintext
Open the app in Playwright and verify filtering behavior. Test the empty result state and report any console errors.
```

## 审查测试

不要只接受“测试通过”的结论。检查智能体使用的选择器、执行的操作和发现的结果。必要时补充或修正自动化测试。

> [!NOTE]
> 浏览器检查是对代码和实现的补充，不应替代单元测试或集成测试。

## 总结和后续步骤

你已连接 MCP 工具，并使用真实浏览器验证应用。接下来，[使用质量智能体审查工作][next-lesson]。

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
