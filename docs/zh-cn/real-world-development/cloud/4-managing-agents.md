---
title: "练习 4 - 管理智能体"
description: "监控多个云智能体会话，并协调拉取请求和审查反馈。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

管理智能体时，应明确每个会话的目标、状态和输出。

## 并行工作

对彼此独立的 issue，可以在合适时并行分配。避免让多个智能体编辑同一功能或文件，除非它们的职责明确且可以合并。

## 检查状态

定期检查：

- 会话是否仍在运行或等待反馈。
- 智能体是否遇到失败的检查。
- 拉取请求是否需要审查或附加说明。
- 更改是否超出原始 issue 范围。

## 协调反馈

提供具体、可操作的反馈：

```plaintext
The filtering state is not preserved after navigation. Add a test for back-navigation and fix the state initialization.
```

如反馈涉及冲突需求，先在仓库或 issue 中澄清，再继续。

## 总结和后续步骤

你已掌握监控和协调智能体工作的方法。接下来，[根据反馈迭代更改][next-lesson]。

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
