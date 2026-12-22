---
title: "练习 4 - 自定义说明"
description: "添加自定义说明，让 Copilot CLI 遵循仓库的编码、测试和协作规则。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

自定义说明将项目规则提供给智能体，使后续实现遵循一致的约定。

## 创建说明

1. 在存储库根目录或相应位置创建说明文件。
2. 写明框架、测试、格式、提交和审查要求。
3. 包含精确的命名约定和禁止事项。

示例说明：

```markdown
- Use the existing test framework.
- Keep changes focused and add tests for new behavior.
- Run relevant checks before creating a pull request.
- Do not alter unrelated files.
```

说明应使用直接、可验证的语言，并避免与现有项目规则冲突。

## 验证说明

要求 Copilot 实现一个小改动，然后检查：

- 是否遵循项目框架。
- 是否新增了适当测试。
- 是否运行了相关检查。
- 是否只修改了相关文件。

如有偏差，请修正说明并重新运行任务。

## 总结和后续步骤

你已为智能体建立持久的项目上下文。接下来，[创建可复用的智能体技能][next-lesson]。

[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
