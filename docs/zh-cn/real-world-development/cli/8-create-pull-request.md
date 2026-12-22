---
title: "练习 8 - 创建拉取请求"
description: "准备提交、创建拉取请求，并在合并前审查检查和更改。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

实现、测试和审查完成后，需要创建拉取请求（PR），将更改合并到项目中。

## 创建提交

要求默认智能体提交已审查的更改：

```plaintext
Commit the reviewed changes with an appropriate commit message.
```

检查提交中是否包含意外文件，并确认提交消息准确描述更改。

## 创建并审查 PR

1. 输入 `/pr create`。
2. 检查 PR 标题、说明和源分支。
3. 确信 PR 包含相关问题或需求链接。
4. 审查自动检查的状态。
5. 根据需要请求修复失败检查。

## 合并更改

1. 确信所有必需审查和检查都已完成。
2. 选择 **Merge pull request**。
3. 确信合并结果符合仓库策略。
4. 返回本地工作区并更新默认分支。

```bash
git checkout main
git pull
```

## 总结和后续步骤

你已创建并合并了经过审查的拉取请求。接下来，[使用 CLI 高级工具管理上下文和工作流][next-lesson]。

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
