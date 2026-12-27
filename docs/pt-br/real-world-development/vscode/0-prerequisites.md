---
title: "Exercício 0: Pré-requisitos"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Antes de começar os exercícios do VS Code, prepare o ambiente. Você criará sua própria cópia do repositório Tailspin Toys, iniciará um [codespace][codespaces] para trabalhar e confirmará que o GitHub Copilot Chat está ativo no editor.

## Configuração do repositório do laboratório

Para criar uma cópia do repositório que usará no exercício, crie uma instância a partir do [modelo][template-repository]. A nova instância conterá todos os arquivos necessários para o laboratório e será usada durante os exercícios.

1. Em uma nova janela do navegador, acesse o [modelo Tailspin Toys][tailspin-template].
2. Crie sua própria cópia do repositório selecionando o botão **Usar este modelo** na página do repositório do laboratório. Depois, selecione **Criar um novo repositório**.

    ![Botão Usar este modelo](../../../_images/ex0-use-template.png)

3. Se estiver participando de um workshop conduzido pelo GitHub ou pela Microsoft, siga as instruções fornecidas pelas pessoas instrutoras. Caso contrário, crie o novo repositório em uma organização em que tenha acesso ao GitHub Copilot.

    ![Configurações do repositório criado a partir do modelo](../../../_images/ex0-repository-settings.png)

4. Anote o caminho do repositório criado (**nome-da-organizacao-ou-do-usuario/nome-do-repositorio**), pois você o usará durante o laboratório.

> [!NOTE]
> **Seu backlog está pronto**
>
> Quando você cria o repositório a partir do modelo, um backlog de issues do GitHub é criado automaticamente. Você trabalhará com essas issues durante todo o workshop — não precisa criar nenhuma.

## Criação de um codespace

Em seguida, você usará um codespace para concluir os exercícios.

O [GitHub Codespaces][codespaces] é um ambiente de desenvolvimento baseado na nuvem que permite escrever, executar e depurar código diretamente no navegador. Ele fornece um IDE completo com suporte a várias linguagens de programação, extensões e ferramentas.

1. Acesse o repositório recém-criado.
2. Selecione o botão verde **Código**.

    ![Selecione o botão Código](../../../_images/ex0-code-button.png)

3. Selecione a guia **Codespaces** e o botão **+** para criar um Codespace.

    ![Crie um codespace](../../../_images/ex0-create-codespace.png)

O codespace levará alguns minutos para ser criado, embora esse processo já seja bem mais rápido do que instalar manualmente todos os serviços. Aproveite esse tempo para explorar outros recursos do GitHub Copilot, que veremos em seguida.

> [!CAUTION]
> Você retornará ao codespace em um exercício futuro. Por enquanto, mantenha-o aberto em uma guia do navegador.

> [!NOTE]
> Este workshop foi criado para ser executado em um codespace ou em um [contêiner de desenvolvimento][dev-containers] local. Ambos garantem que o ambiente tenha todos os pré-requisitos necessários para uma experiência tranquila. Se preferir executar localmente, abra o repositório clonado no VS Code e selecione **Reabrir em Contêiner** quando solicitado — o VS Code criará o mesmo contêiner de desenvolvimento usado pelo codespace.

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers

## Uso do GitHub Copilot Chat e do modo de agente

Para acessar o modo de agente do GitHub Copilot Chat, você precisa ter a extensão GitHub Copilot Chat instalada no IDE, o que já deve estar acontecendo em um GitHub Codespace.

> [!TIP]
> Se não tiver a extensão GitHub Copilot Chat instalada, você pode [instalá-la pela Visual Studio Code Marketplace][copilot-chat-extension]. Ou abra a visualização Extensões no Visual Studio Code, procure por **GitHub Copilot Chat** e selecione **Instalar**.

Depois de instalar a extensão, pode ser necessário autenticar sua conta do GitHub para habilitá-la.

1. Volte ao codespace.
2. Se não vir o Copilot Chat à direita do editor, selecione o ícone do **Copilot Chat** na parte superior do codespace.
3. Digite uma mensagem como "Hello world" na janela do Copilot Chat e pressione Enter. Isso deve ativar o Copilot Chat.
4. Se você ainda não estiver autenticado, será solicitado que entre em sua conta do GitHub. Siga as instruções para autenticar.

    ![Exemplo de solicitação de autenticação do Copilot Chat](../../../_images/ex1-copilot-authentication.png)

5. Após a autenticação, a janela do Copilot Chat deverá aparecer.

## Resumo

Parabéns! Você criou uma cópia do repositório do laboratório e iniciou a criação do codespace que usará quando começar a escrever código.

## Próxima etapa

Vamos começar a colocar o Copilot para trabalhar. Continue no [Exercício 1 - Instruções personalizadas][next-lesson], em que você ensinará as convenções do projeto ao Copilot.

## Recursos

- [Visão geral do GitHub Codespaces][codespaces]
- [Criar um repositório a partir de um modelo][template-repository]
- [Introdução ao GitHub Codespaces][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[copilot-chat-extension]: https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-chat
[next-lesson]: ../1-custom-instructions/
