---
title: "练习 2 - 添加星级评分：快速获得成果"
description: "使用 Copilot CLI 修改游戏卡片，在转发的浏览器中审查，并通过第一个拉取请求合并。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

现在你已安装 Copilot CLI 并尝试了对话，可以开始第一次项目修改。此次修改保持精简：游戏数据中已有星级评分，但主页的游戏卡片尚未显示它。你将要求智能体显示评分、审查更改，并通过第一个拉取请求合并。

在本课中，你将：

- 在功能分支上开始一次有明确目标的 Copilot 对话。
- 要求智能体对项目进行小幅修改。
- 使用 `/diff` 审查更改。
- 运行应用，并在转发的浏览器中确认更改。
- 创建并合并第一个拉取请求。

## 场景

Tailspin Toys 中的每款游戏都可以有星级评分，该评分已经显示在游戏详情页面。主页游戏卡片目前只显示标题、类别、出版商和说明。作为热身练习，你将让智能体在每张卡片上显示现有评分；这是一个适合首次会话的独立小改动。

## 开始对话并请求更改

1. 返回你的 Codespace。
2. 如果终端未打开，Mac 上按 <kbd>Control</kbd>+<kbd>\`</kbd>，Windows/Linux 上按 <kbd>Ctrl</kbd>+<kbd>\`</kbd>。
3. 如果尚未启动 Copilot，运行：

   ```bash
   copilot --yolo
   ```

4. 使用斜杠命令 `/new` 并按 <kbd>Enter</kbd>，确保已开始新会话。
5. 使用以下提示词请求更改：

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

## 审查 diff

即使改动很小，合并前也应审查所有 AI 生成的更改。

1. 输入 `/diff`并检查所有更改的文件。
2. 确信评分存在时卡片显示数字，`starRating` 为 `null` 时显示 `No rating yet`。
3. 确信测试覆盖这两种状态。
4. 审查 Copilot运行的检查结果，并要求修复失败项。
5. 完成审查后，按 <kbd>Esc</kbd>退出 diff 界面。

> [!NOTE]
> 与所有生成式 AI 工具一样，Copilot 的行为具有概率性而非确定性，具体代码可能有所不同。应审查行为，而不是期待唯一实现。

## 检查更改

不要只阅读代码就假定它能够工作。要求 Copilot 启动网站，以便在 Codespaces 转发的浏览器中检查更新后的界面。

1. 要求 Copilot 启动应用：

   ```plaintext
   Start the app so I can inspect the star-rating change in my browser. Tell me the URL and leave the server running.
   ```

2. Codespaces报告端口 `4321` 可用时，选择 **Open in Browser**。
3. 确信游戏卡片以五分制显示评分。
4. 回到 Copilot，并要求停止开发服务器。

## 打开并合并第一个拉取请求

1. 要求默认智能体提交更改，并提供恰当的提交消息。
2. 输入 `/pr create`。Copilot CLI 会在创建 PR 时推送现有提交并显示 PR URL。
3. 按住 <kbd>Command</kbd>（Mac）或 <kbd>Ctrl</kbd>（Windows/Linux），选择 Copilot CLI 显示的 URL。
4. 审查更改的文件和检查。
5. 准备就绪后，选择 **Merge pull request**，然后确认合并。
6. 返回 Codespace，使用 `/exit`退出 Copilot CLI。
7. 更新本地 `main`：

   ```bash
   git checkout main
   git pull
   ```

## 总结和后续步骤

你已使用 GitHub Copilot CLI 完成了第一项更改：在功能分支上开始对话、修改游戏卡片、审查 `/diff`、在转发的浏览器中确认星级评分，并合并第一个拉取请求。

接下来，[从筛选 issue 开始并使用 Plan 和 Autopilot 模式][next-lesson]构建更大的功能。

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
