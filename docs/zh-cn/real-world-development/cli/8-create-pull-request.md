---
title: "第 8 课 - 创建并合并功能 PR"
description: "一起审查筛选功能、指令、技能更新、QA 配置文件和测试，然后创建 PR 并使用 Agent Merge。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

筛选功能实现、指令更新、技能更新、质量保证 (QA) 配置文件和测试都已保存在同一分支上。现在一起审查并创建拉取请求。星级评分拉取请求 (PR) 是您手动合并的；这一次将使用 **Agent Merge** 管理合并流程。

> [!NOTE]
> 正常情况下，功能、指令更新、技能更新和 QA 智能体应拆分到几个独立的 PR 中。为简化本研讨会，筛选功能和质量工作流一直使用同一个对话和分支，所有更改都会放在这个 PR 中。

本课将学习如何：

- 了解 Agent Merge 及其如何自动化 PR 合并生命周期。
- 检查完整的功能更改和验证证据。
- 创建筛选功能 PR。
- 审查完成后启用 Agent Merge，并确认 PR 已合并。

## 场景

在筛选功能开发过程中，您使用 Copilot 规划、实现并验证了功能。现在 Tailspin Toys 希望自动完成剩余 PR 工作，同时由开发者掌控合并授权。

## 了解 Agent Merge

**Agent Merge** 可自动完成合并拉取请求所需的剩余工作。启用后，Copilot 会处理阻止 PR 合并的问题，例如修复失败的持续集成 (CI) 检查、响应审查评论，以及在需要时变基；随后，在存储库允许的情况下启用 GitHub 自动合并。

到目前为止，都是由您手动选择 **Merge pull request**。Agent Merge 可以代为处理。在启用它之前，请先审查工作并确认已准备好合并。

## 使用 Agent Merge 管理 PR

代码已创建完毕，现在一起审查、创建 PR，并让 Agent Merge 管理剩余流程。

1. 返回 Codespace。
2. 输入 `/agent` 打开智能体对话框。
3. 从选项列表中选择 **Default**，然后按 <kbd>Enter</kbd>。
4. 输入 `/pr create` 创建新的 PR。
5. 输入 `/pr agentmerge` 启用 Agent Merge。
6. Copilot 将监控 PR 的持续集成流程。所有检查成功后，它会执行合并。
7. 确认看到 Copilot 发出的类似 `"PR #14 was squash-merged successfully."` 消息。

> [!IMPORTANT]
> Agent Merge 不会绕过必需审批、分支保护、合并队列、存储库设置或权限限制。如果合并受阻，请查看报告的原因，并在存储库允许时手动完成审查后的合并。

## 总结和下一步

您已自动完成开发流程中的多个环节，包括生成代码、测试和验证代码，以及处理拉取请求。本课中您：

- 了解了 Agent Merge 及其如何自动化 PR 合并生命周期。
- 检查了完整的功能更改和验证证据。
- 创建了筛选功能 PR。
- 审查完成后启用了 Agent Merge，并确认 PR 已合并。

接下来，[探索更多 GitHub Copilot CLI 斜杠命令][next-lesson]，管理上下文、模型、共享和可选的云智能体委派。

## 资源

- [使用 Copilot CLI 管理拉取请求][manage-prs]
- [Copilot CLI 命令参考][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
