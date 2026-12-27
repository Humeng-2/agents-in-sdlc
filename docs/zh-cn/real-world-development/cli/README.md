---
slug: zh-cn/real-world-development/cli
title: "GitHub Copilot CLI"
description: "通过 Copilot CLI 的模式、自定义配置、MCP 工具和拉取请求自动化，在 Tailspin Toys 中构建、验证并交付两项变更。"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

**[GitHub Copilot CLI](https://docs.github.com/copilot/concepts/agents/about-copilot-cli)** 将 GitHub Copilot 作为代理式编码助手带入终端。它可以探索代码库、生成代码、运行命令，并连接外部工具——全部通过命令行完成，无需切换到图形化编辑器即可保持工作流畅。

本研讨会遵循一个连续的 Tailspin Toys 工作流：

1. 在 GitHub Codespaces 中准备项目、安装 Copilot CLI，并熟悉工作环境。
2. 快速完成星级评分变更，在浏览器中审查并手动合并第一个拉取请求（PR）。
3. 从筛选议题出发，在计划模式中确定方案，在全自动模式中构建，再在交互模式中审查。
4. 更新存储库说明，并将其应用到筛选功能。
5. 自定义现有的 `quality-checks` 技能并使用它运行项目检查。
6. 添加 Playwright 模型上下文协议（MCP）服务器，并在浏览器中检查筛选行为。
7. 创建质量保证（QA）自定义智能体，用它审查需求、覆盖范围和验证证据。
8. 审查完整的筛选变更，并使用 Agent Merge 合并筛选 PR。
9. 探索用于上下文、模型、共享和可选云委托的实用斜杠命令。

为保持研讨会重点明确，你将创建两个 PR：先实现星级评分，再实现筛选功能，同时包含说明更新、技能更新、QA 配置和测试。筛选和质量工作流共享同一会话和分支，方便在探索每个工具时持续构建。

## 练习

| 练习 | 主题 | 说明 |
|----------|-------|-------------|
| [0. 先决条件][ex0] | 设置 | 创建存储库和 codespace |
| [1. 安装 Copilot CLI][ex1] | 安装 | 安装并验证身份，然后熟悉环境 |
| [2. 添加星级评分：快速完成的变更][ex2] | 首次变更 | 显示现有评分和空值回退，然后合并第一个 PR |
| [3. 智能体模式：计划和全自动][ex3] | 智能体模式 | 根据议题制定方案，全自动构建，再在交互模式中审查 |
| [4. 使用自定义说明引导 Copilot][ex4] | 上下文 | 浏览并更新说明，然后应用到筛选功能 |
| [5. 自定义并使用 quality-checks 技能][ex5] | 可重复检查 | 浏览现有技能、更改报告格式并运行检查 |
| [6. 使用 Playwright MCP 验证功能][ex6] | 浏览器观察 | 在 CLI 中配置 MCP，并检查筛选行为 |
| [7. 创建并使用 QA 智能体][ex7] | 需求和覆盖范围 | 创建并选择专用配置，收集最终验证证据 |
| [8. 创建并合并功能 PR][ex8] | 审查和合并 | 审查完整变更、创建 PR，并使用 Agent Merge |
| [9. GitHub Copilot CLI 中的斜杠命令][ex9] | CLI 功能 | 浏览上下文、模型、共享以及可选的云委托 |
| [10. 总结和后续步骤][ex10] | 总结 | 回顾工作流、可复用自定义配置及更多资源 |
| [可选：集成 Foundry][foundry] | 托管智能体 | 准备模型、构建并部署基于目录的 Backer Concierge，并将其连接到网站 |

## 先决条件

参加本工作坊前，请确保已具备以下条件：

- [ ] 拥有 GitHub 账户，并已启用 **Copilot Student、Pro、Pro+、Business 或 Enterprise** 计划
- [ ] 对终端/命令行操作有基本了解
- [ ] 已安装并配置 Git

> [!TIP]
> 没有付费计划？已验证学生可通过 [GitHub Education][callout-student-plan-education] 免费使用 GitHub Copilot。**Copilot Student** 计划包含本工作坊所用的智能体、MCP、代码审查和 Copilot CLI 功能，因此可以完整完成所有路径。

[callout-student-plan-education]: https://github.com/education/students

> [!NOTE]
> 如果使用的是 Copilot Business 或 Copilot Enterprise，请确认管理员已启用 Copilot CLI。

## 开始

**[从练习 0：先决条件开始 →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-install-copilot-cli/
[ex2]: 2-add-star-rating/
[ex3]: 3-agent-modes/
[ex4]: 4-custom-instructions/
[ex5]: 5-agent-skills/
[ex6]: 6-mcp-playwright/
[ex7]: 7-qa-agent/
[ex8]: 8-create-pull-request/
[ex9]: 9-cli-power-tools/
[ex10]: 10-review/
[foundry]: 8-foundry-agent/
