---
title: "练习 3 - 智能体模式"
description: "使用 Copilot CLI 的 Plan 和 Autopilot 模式规划并实现筛选功能。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

本练习从团队待办事项中的筛选 issue 开始。你将先规划更改，再让智能体在功能分支上实现并验证。

## 选择问题

1. 打开 GitHub 仓库中的 issues。
2. 选择筛选功能 issue，确认验收标准和现有约束。
3. 将 issue 的内容作为上下文提供给 Copilot CLI。

## 使用 Plan 模式

在实现前使用计划模式：

```plaintext
Implement the filtering issue. First inspect the project and create a plan. Do not edit files until I approve the plan.
```

审查计划，确认它涵盖数据来源、界面、测试和文档。批准后，要求智能体按计划实施。

## 使用 Autopilot 模式

对于较具体的任务，可以使用自主模式，让智能体连续执行实现、检查和修复操作。仍应审查 `/diff`，并在合并前运行相关测试。

> [!IMPORTANT]
> 不要将未审查的生成式更改直接合并。要检查业务规则、边界情况、测试和意外改动。

## 审查和提交

1. 使用 `/diff`检查所有更改。
2. 启动应用并验证筛选行为。
3. 根据检查结果修复失败项。
4. 提交更改并创建拉取请求。

## 总结和后续步骤

你已使用 Plan 和 Autopilot 模式规划并实现功能。接下来，[添加项目自定义说明][next-lesson]以固化仓库规则。

[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
