---
title: "练习 2 - 云智能体"
description: "将 GitHub issue 分配给 Copilot 云智能体，并监控异步工作。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

云智能体可异步处理编码任务。你需要提供明确的 issue、上下文和验收标准，然后监控智能体的进度。

## 分配 issue

1. 打开团队待办事项中的 issue。
2. 在 issue 页面中选择 Copilot 作为受理者，或使用仓库支持的分配方式。
3. 确信 issue 包含目标、约束和验证要求。

## 监控会话

在智能体工作时，查看：

- 访问的存储库和分支。
- 对话中的计划和已执行操作。
- 已修改的文件。
- 拉取请求或更新的状态。

如需澄清，可通过会话向智能体提供补充说明，但不要从多个会话引入冲突要求。

## 审查结果

智能体创建拉取请求后：

1. 查看每个更改的文件。
2. 棱查测试和检查结果。
3. 在 Codespace 或 PR 分支中运行必要验证。
4. 提供具体反馈并请求修正。

> [!IMPORTANT]
> 异步不代表无需审查。合并前必须确认行为、测试和意外改动。

## 总结和后续步骤

你已分配 issue 并审查云智能体的异步工作。接下来，[配置自定义智能体][next-lesson]。

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
