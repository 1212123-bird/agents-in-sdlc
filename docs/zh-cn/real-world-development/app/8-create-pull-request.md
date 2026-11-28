---
title: "第 8 课 - 创建并合并功能 PR"
description: "一并审查筛选功能、指令、技能更新、QA 配置文件和测试，然后创建 PR 并使用 Agent Merge。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

筛选功能实现、指令更新、技能更新、质量保证 (QA) 配置文件和测试都已保存在同一分支上。现在一并审查这些内容并创建拉取请求。星级评分 PR 是您手动合并的；这一次将让 **Agent Merge** 管理该流程。

> [!NOTE]
> 正常情况下，功能、指令更新、技能更新和 QA 智能体应拆分到几个独立的 PR 中。为简化研讨会，筛选功能和质量工作流一直使用同一个会话和分支，所有更改都会放在这个 PR 中。

本课将学习如何：

- 了解 Agent Merge 及其如何自动化 PR 合并生命周期。
- 检查完整的功能 PR 和验证证据。
- 仅在审查后授权 Agent Merge，并确认 PR 已合并。

## 场景

在整个筛选功能工作流中，您使用 Copilot 规划、实现并验证了功能。现在，Tailspin Toys 希望自动完成剩余 PR 工作，同时由开发者掌控合并授权。

## 了解 Agent Merge

**Agent Merge** 可在 GitHub Copilot app 中自动完成合并拉取请求所需的剩余工作。启用后，app 会话会读取 PR 并处理阻止它合并的问题，包括修复失败的持续集成 (CI) 检查、响应审查评论，以及在需要时变基；GitHub 允许后，它会立即合并。Agent Merge 会在后台运行，app 重启后也会继续，并在 PR 合并后自动关闭。

到目前为止，都是由您手动选择 **Merge pull request**。Agent Merge 可以代为处理，但仍需您明确授权它编辑代码并合并。授予合并权限前，请先审查它可以执行的操作及工作内容。

## 使用 Agent Merge 管理 PR

所有代码都已创建并审查完毕，现在让 Agent Merge 管理 PR 流程。

1. 使用智能体选择器选择 **Default agent**。
2. 选择 **Create PR** 旁的下拉菜单。
3. 选择 **Agent Merge**。按钮会显示为 **Agent Merge**。
4. 选择 **Agent Merge** 按钮，启动流程。仅在下拉菜单中选择该选项并不会开始流程。

Agent Merge 随即开始工作，具体包括：

- 使用标题和说明创建拉取请求。
- 如果会话从议题启动，则在 PR 正文中引用相关议题。
- 对目标分支执行变基，或处理潜在的合并冲突。
- 监控 CI 流程，确保所有检查通过。
- 监控其他开发者或 Copilot 代码审查的反馈，并进行更新以解决评论。
- 可选择在所有检查成功后自动合并 PR。

现在让 Agent Merge 在所有检查通过后合并 PR。

5. 授予合并权限前，审查 PR 差异和验证证据。
6. 选择 **Agent Merge** 旁的下拉菜单。
7. 确认 **Merge pull request** 旁边有勾选标记。
8. 明确要求智能体合并：

    ```plaintext
    Merge the PR once all required checks and approvals pass. Do not bypass repository protections.
    ```

9. 跟进进度并处理报告的阻塞项。继续之前，确认 PR 状态为 **Merged**；启用了合并权限或智能体正在运行都不代表合并已经完成。

> [!IMPORTANT]
> Agent Merge 不会绕过存储库保护或缺失的权限。继续之前先解决这些阻塞项。

## 总结和下一步

您已自动完成开发流程中的多个环节，包括生成代码、测试和验证代码，以及处理拉取请求。本课中您：

- 了解了 Agent Merge 及其如何自动化合并生命周期。
- 检查了完整的功能 PR 和验证证据。
- 仅在审查后授权 Agent Merge，并确认 PR 已合并。

接下来，[使用现有画布并创建分类画布][next-lesson]，探索与智能体协作检查、规划和可视化工作的更多方式。

## 资源

- [使用 GitHub Copilot app 管理议题和拉取请求][managing-issues-prs]
- [关于 GitHub Copilot app][about-copilot-app]

[next-lesson]: ../9-canvases/
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
