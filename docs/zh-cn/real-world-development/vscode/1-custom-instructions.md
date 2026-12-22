---
title: "练习 1 - 自定义说明"
description: "为 Copilot Chat 和智能体模式配置项目级说明。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

自定义说明帮助 Copilot 在整个会话中遵循仓库约定。

## 创建说明

1. 在仓库中添加项目说明文件。
2. 描述框架、代码风格、测试、格式和提交要求。
3. 使用可验证的直接语句，并避免无关规则。

```markdown
- Use the existing framework.
- Add tests for changed behavior.
- Run relevant checks before completion.
- Do not modify unrelated files.
```

## 验证

在 Copilot Chat 中请求一个小改动，并检查：

- 是否遵循说明。
- 是否增加了测试。
- 是否运行了相关检查。
- 是否只修改了相关文件。

## 总结和后续步骤

你已建立 VS Code 中的持久项目上下文。接下来，[使用智能体模式处理任务][next-lesson]。

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
