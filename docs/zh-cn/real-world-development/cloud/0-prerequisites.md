---
slug: zh-cn/real-world-development/cloud/0-prerequisites
title: "练习 0：先决条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

在开始 GitHub Copilot 云智能体练习之前，需要准备好环境。你将创建 Tailspin Toys 存储库的副本，并启动可用于编辑说明文件和审查云智能体成果的 [codespace][codespaces]。

## 设置实验存储库

使用 [模板存储库][template-repository]创建自己的副本。

1. 在新浏览器窗口中打开 [Tailspin Toys 模板][tailspin-template]。
2. 选择 **Use this template** 按钮，然后选择 **Create a new repository**。
3. 记下创建的存储库路径（**organization-or-user-name/repository-name**）。

![使用模板按钮](../../../_images/ex0-use-template.png)

## 创建 codespace

[GitHub Codespaces][codespaces] 是云端开发环境，可直接在浏览器中编写、运行和调试代码。

1. 打开新创建的存储库。
2. 选择绿色的 **Code** 按钮。
3. 选择 **Codespaces** 标签页，然后选择 **+** 创建新的 codespace。

> [!CAUTION]
> 后续练习会再次使用此 codespace；目前请将它保留在浏览器标签页中。

> [!NOTE]
> 本工作坊可在 codespace 或本地[开发容器][dev-containers]中运行。两者都会确保所需的前置工具已经就绪。

## 总结

你已经创建了实验存储库副本，并开始创建用于后续练习的 codespace。

## 下一步

继续[练习 1：自定义说明][next-lesson]。

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers
[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[next-lesson]: ../1-custom-instructions/
