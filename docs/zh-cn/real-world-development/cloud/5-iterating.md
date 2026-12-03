---
title: "练习 5：迭代 GitHub Copilot 的工作"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：管理智能体][previous-lesson] |
|:--|

## 审查工作成果

在整个实验中，你与 GitHub Copilot 一起完成了多项任务，以改善用户体验并添加功能。你让 Copilot 为代码添加文档、构建供设计团队迭代的相关游戏功能，以及实现包含高对比度和浅色模式切换功能的无障碍体验。现在审查代码更改；如有需要，也可以向 Copilot 提供反馈，进一步改进结果。

### 场景

正如前面多次提到的，软件设计和 DevOps 的基本原则不会因生成式 AI 的加入而改变。我们始终需要审查生成的代码，并遵循常规 DevOps 流程。接下来审查 GitHub Copilot 为代码文档、相关游戏功能和无障碍功能生成的建议，然后再为团队其他成员启用审查。

## 安全与 GitHub Copilot cloud agent

由于 Copilot cloud agent 会在没有监督的情况下异步执行任务，因此系统设置了某些安全限制：

- Copilot 只能读取存储库，并且仅能写入它用于修改代码的分支。
- cloud agent 在 GitHub Actions 中运行，并创建一个独立的临时环境进行工作。
- 运行任何 GitHub Actions 工作流前，都必须由人工审批。
- 默认情况下，[对外部资源的访问受到限制](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)，MCP 服务器也包括在内。

## 审查生成的文档

先查看 GitHub Copilot cloud agent 创建的第一个拉取请求（PR），它为代码添加了文档。通过 GitHub.com 上的标准 PR 界面完成审查。

> [!NOTE]
> 查看 PR 时，可能会看到 GitHub Copilot 被防火墙阻止的警告。这是**预期行为**，因为默认情况下 Copilot 只能有限访问外部资源，包括外部 MCP 服务器。你也可以[自定义或禁用 Copilot cloud agent 的防火墙][agent-firewall]。

1. 返回 GitHub.com 上的存储库。
2. 选择 **Pull Requests**，打开拉取请求列表。
3. 打开标题类似 **Add missing documentation** 的 PR，也可能是其他更具体的标题。

> [!NOTE]
> 如果 Copilot 仍在处理任务，PR 标题会带有 **[WIP]** 标记。此时请等待 Copilot 完成工作。这可能需要几分钟，可以趁此休息一下或回顾学到的内容。

4. PR 准备就绪后，选择 **Files changed** 选项卡并审查更改。

    ![Files changed 选项卡](../../../_images/shared-pr-files-changed.png)

5. 查看更新后的代码，其中包含新建的 TSDoc 注释和其他文档。具体更改可能有所不同。

    查看代码时，留意 TSDoc 注释、TypeScript 约定和文件注释头。这些来自你在练习 2 开始时审查的自定义指令文件。

6. 审查更新并确认符合要求后，返回 **Conversation** 选项卡并向下滚动。
7. 查看是否有工作流等待审批的指示。
8. 如果有工作流等待审批，选择 **Approve and run workflows**。

   ![批准并运行等待审批的工作流](../../../_images/shared-approve-workflows.png)

9. 工作流应出现在 PR 检查区域的队列中。如果一切正常，单个 Astro 应用的项目检查将通过。此过程可能需要几分钟。

## 请求 GitHub Copilot 修改

与 Copilot 协作审查 PR 并非单向过程。你可以像对待团队成员一样，在 PR 评论或代码行内评论中提及 Copilot。Copilot 会读取评论，并启动新的会话来处理请求。由于结果具有非确定性，我们无法提供固定的提示文本。可以考虑让 Copilot：

- 在每个代码文件开头添加简短说明文件用途的注释。
- 为 TypeScript 和 Astro 文件添加 TSDoc 注释。
- 创建 README，介绍 Astro 应用的结构。

1. 添加评论，请求修改生成的文档，并像提及其他用户一样标记 **@copilot**。可以使用上面任意建议，或提出其他代码文档方面的请求。
2. 选择 **View Session**，观察 Copilot 执行工作。留意 Copilot 如何启动新会话进行更新。
3. 选择 **Back to pull request** 返回 PR。

    ![返回拉取请求按钮](../../../_images/ex7-back-to-pr.png)

4. Copilot 完成修改后，PR 中会出现新的提交。
5. 选择 **Files changed** 选项卡，审查更改。

你可以继续迭代，直到满意为止。完成后，可将 PR 从草稿转换为准备审查状态，再合并到 main 分支。

![将 PR 转为准备审查状态](../../../_images/ex7-ready-for-review.png)

## 审查相关游戏功能

返回 Copilot 为“在游戏详情页显示相关游戏”议题创建的 PR。

1. 返回 GitHub.com 上的存储库。
2. 选择 **Pull Requests** 选项卡。
3. 选择标题类似 **Show related games on the game details page** 的 PR，也可能是其他更具体的标题。
4. 选择 **Files changed** 选项卡，审查生成的代码。
5. 审查更新并确认符合要求后，返回 **Conversation** 选项卡并向下滚动。
6. 查看是否有工作流等待审批的指示。
7. 如果有工作流等待审批，选择 **Approve and run workflows**。

   ![批准并运行等待审批的工作流](../../../_images/shared-approve-workflows.png)

8. 工作流应出现在 PR 检查区域的队列中。如果一切正常，单个 Astro 应用的项目检查将通过。此过程可能需要几分钟。
9. **可选：**你也可以在 Codespace 中切换到该分支，手动测试相关游戏功能。进入 Codespace，打开终端，并运行以下命令（将 `<branch-name>` 替换为 Copilot 创建的分支名称，例如 **copilot/fix-8**）：

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

Copilot 已构建相关游戏功能！和之前一样，可以继续迭代并请求 Copilot 更新。例如，可以要求它调整显示的相关游戏数量，或添加文件注释头和 TSDoc 注释（请记住，分配此任务时，你还没有更新自定义指令）。与之前一样，可以在 **Conversation** 选项卡中发表评论，请求 Copilot 更新；它会读取评论并启动新会话。

## 审查无障碍功能

最后，审查使用无障碍自定义智能体实现的功能。此 PR 应同时包含练习 3 中分配的高对比度模式，以及练习 4 中在控制中心请求的浅色模式。

1. 返回 GitHub.com 上的存储库。
2. 选择 **Pull Requests** 选项卡。
3. 选择标题类似 **Add high contrast mode to website** 的 PR，也可能是其他更具体的标题。

> [!NOTE]
> 如果 Copilot 仍在处理任务，PR 标题会带有 **[WIP]** 标记。请等待 Copilot 完成工作，这可能需要几分钟。

4. 选择 **Files changed** 选项卡，审查生成的代码。
5. 审查实现时，重点检查：
   - 用于切换模式的 UI 组件。
   - 如何使用本地存储保留用户偏好。
   - 高对比度和浅色模式的 CSS 或样式更改。
   - 无障碍属性（ARIA 标签、键盘导航等）。
   - 管理模式切换的 JavaScript/TypeScript 代码。

6. 审查更新并确认符合要求后，返回 **Conversation** 选项卡并向下滚动。
7. 查看是否有工作流等待审批的指示。
8. 如果有工作流等待审批，选择 **Approve and run workflows**。

   ![批准并运行等待审批的工作流](../../../_images/shared-approve-workflows.png)

9. 工作流应出现在 PR 检查区域的队列中。如果一切正常，单个 Astro 应用的项目检查将通过。此过程可能需要几分钟。
10. **可选：**你也可以在 Codespace 中切换到该分支，手动测试无障碍功能。进入 Codespace，打开终端，并运行以下命令（将 `<branch-name>` 替换为 Copilot 创建的分支名称）：

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    然后启动应用，在浏览器中测试高对比度和浅色模式切换功能，并确认页面重新加载后设置仍然有效。

请留意无障碍自定义智能体如何引导 Copilot 按照无障碍最佳实践实现功能。如果发现无障碍方面的问题或改进点，可以像处理之前的 PR 一样，在评论中标记 **@copilot** 并请求更新。

## 可选练习 — 继续委派工作

cloud agent 最适合处理可以交给它、让你继续其他工作的真实待办事项。可以在自己的存储库中创建更多议题并分配给 Copilot，以培养这种工作习惯。以下是一些想法：

- 在游戏详情页创建支持者兴趣表单。
- 为游戏列表页添加分页。
- 为数据访问辅助函数添加输入验证和错误处理。

## 总结

你已完成 Cloud agent 练习环境。在这些课程中，你：

- **检查了此存储库中的自定义指令文件**，以便之后观察它们对 cloud agent 输出的影响。
- **将议题分配给 Copilot cloud agent**，并观察它如何设置环境、制定计划并异步执行。
- **创建并使用自定义智能体**实现无障碍功能，添加高对比度和浅色模式切换。
- **使用 Copilot agents 页面作为控制中心**，在无障碍会话进行期间监控并引导它。
- **审查并迭代 cloud agent 的拉取请求**，通过标记 `@copilot` 请求修改并审批工作流。

## 回顾与后续步骤

你已完成 Cloud agent 练习环境。若想继续学习，其他练习环境可以补充本课程所学内容：

- 🖥️ **[VS Code 练习环境](../../vscode/)** — 在 IDE 中使用 Copilot Chat 智能体模式和 MCP 集成。
- 💻 **[CLI 练习环境](../../cli/)** — 从终端交付两个经过审查的更改，学习 Plan 和 Autopilot 模式、智能体技能、自定义 QA 智能体、Playwright MCP、Agent Merge，以及可选的 `/delegate` 云智能体桥接。

在自己的存储库中，还可以尝试以下后续任务：

- 将重构或测试覆盖率议题分配给 cloud agent。
- 为其他领域创建自定义智能体。
- 为不同技术栈设置 `copilot-setup-steps.yml`。

## 资源

- [GitHub Copilot][github-copilot]
- [关于 Copilot 智能体][copilot-agents]
- [将 GitHub 议题分配给 Copilot][assign-issue]
- [Copilot cloud agent 设置工作流最佳实践][cloud-agent-best-practices]
- [配置 Copilot cloud agent 防火墙][agent-firewall]

---

| [← 上一课：管理智能体][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
