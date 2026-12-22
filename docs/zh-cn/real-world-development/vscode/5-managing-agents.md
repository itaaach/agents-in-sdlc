---
title: "练习 5 - 管理智能体"
description: "组织 VS Code 中的智能体会话，并协调并行交付工作。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

每个智能体会话都应有明确目标、范围和可验证结果。

## 管理会话

- 使用独立会话处理相互无关的任务。
- 在开始前记录验收标准。
- 定期审查未提交更改。
- 避免让多个会话同时编辑同一文件。

## 协调工作

如需并行执行，可将任务拆分为独立的分支或工作区。合并前检查：

- 分支是否基于最新主分支。
- 是否存在冲突。
- 是否运行了相关测试。
- 拉取请求是否准确描述更改。

## 提供反馈

反馈应具体且可验证：

```plaintext
The empty state does not announce its status to screen readers. Add a test and update the UI accordingly.
```

要求智能体修复已确认的问题并重新运行检查。

## 总结和后续步骤

你已了解如何组织和审查智能体会话。接下来，[根据反馈迭代实现][next-lesson]。

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
