---
title: "练习 7 - 质量智能体"
description: "使用专门的智能体审查实现、测试和无障碍性。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

使用多个专门视角审查生成的代码，可以发现单一会话中容易忽略的问题。

## 创建审查任务

要求 Copilot 使用自定义智能体或明确角色审查当前更改：

```plaintext
Review the pull request changes for correctness, test coverage, accessibility, security, and unintended modifications. Return findings in priority order.
```

审查应区分阻断问题、建议和可选改进。不要要求智能体在没有证据时声明代码完全正确。

## 修复发现的问题

1. 按优先级检查每个发现。
2. 验证问题是否可在代码或测试中复现。
3. 要求智能体修复已确认的问题。
4. 重新运行测试和浏览器检查。

> [!IMPORTANT]
> 对自动化审查发现的问题保持批判性。必须结合仓库上下文和实际行为判断是否成立。

## 总结和后续步骤

你已使用专门视角审查实现，并修正了可复现的问题。接下来，[创建拉取请求][next-lesson]。

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
