---
title: "练习 1 - 自定义说明"
description: "为 GitHub Copilot 云智能体提供仓库规则和项目上下文。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

云智能体会读取仓库中的自定义说明，以遵循项目约定。说明应描述构建、测试、格式和协作规则。

## 添加说明

1. 在仓库中创建项目说明文件。
2. 写明框架、代码风格、测试命令和拉取请求要求。
3. 提交说明并确认智能体会读取默认分支中的版本。

示例：

```markdown
- Use the existing framework and package manager.
- Add tests for changed behavior.
- Run relevant checks before creating a pull request.
- Keep changes focused and describe tradeoffs.
```

## 验证

将一个小型 issue 分配给云智能体，并检查：

- 是否遵循说明。
- 是否只修改相关文件。
- 是否运行或说明了验证步骤。
- 拉取请求说明是否准确。

## 总结和后续步骤

你已建立云智能体的持久项目上下文。接下来，[将 issue 分配给云智能体][next-lesson]。

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
