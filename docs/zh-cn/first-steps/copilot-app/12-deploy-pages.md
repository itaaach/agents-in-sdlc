---
title: "练习 12 - 部署到 GitHub Pages"
description: "将你的 Copilot 应用发布为可在 GitHub Pages 上访问的站点，并验证部署后的应用。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

现在，你已经创建并测试了应用。接下来将通过 GitHub Pages 部署应用，以便他人可以通过公开网址访问。

## 准备部署

在部署之前，请确认应用的构建过程能够正常运行，并且所有更改都已提交到存储库。

1. 在 Copilot Chat 中要求智能体检查构建配置。
2. 运行项目提供的构建命令。
3. 查看可能导致部署失败的环境变量或构建错误。

## 配置 GitHub Pages

1. 打开存储库的 **Settings**。
2. 在左侧导航中选择 **Pages**。
3. 在 **Build and deployment** 下，将 **Source** 设置为 **GitHub Actions**。
4. 使用项目使用的框架生成或选择工作流。

> [!NOTE]
> 部署使用的分支、构建目录和工作流取决于你的应用框架。不要修改或删除命名为环境变量的配置值。

## 部署并验证

1. 提交部署配置并推送到默认分支。
2. 打开存储库的 **Actions** 页面，监控工作流运行。
3. 工作流成功完成后，重新打开 **Settings > Pages**，复制显示的网站 URL。
4. 在浏览器中打开该 URL，验证页面、资源和交互均可正常运行。

## 总结和后续步骤

你已将应用配置为通过 GitHub Pages 部署，并验证了构建后的版本。接下来，继续[审查并总结所学内容][next-lesson]。

[previous-lesson]: ../11-canvas/
[next-lesson]: ../13-review/
