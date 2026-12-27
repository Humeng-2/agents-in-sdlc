---
title: "Exercício 3 - Testar a funcionalidade com o servidor Playwright MCP"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lição anterior: Modo agente][previous-lesson] · [Próxima lição: Agentes personalizados →][next-lesson]

Antes de abrir um pull request, confirme que a funcionalidade realmente funciona no navegador.

## Model Context Protocol (MCP)

O MCP permite que o Copilot converse com ferramentas externas. O servidor Playwright MCP fornece controle de navegador; o servidor GitHub MCP oferece acesso a APIs de repositórios e pull requests.

## Configurar o Playwright MCP

Adicione o servidor ao arquivo `.vscode/mcp.json`:

```json
{
  "servers": {
    "github": {
      "type": "http",
      "url": "https://api.githubcopilot.com/mcp/"
    },
    "playwright": {
      "command": "npx",
      "args": ["@playwright/mcp@latest", "--headless"]
    }
  }
}
```

Selecione **Start** acima da entrada `playwright` e confie na configuração.

## Testar a filtragem

Com o aplicativo em execução em `http://localhost:4321`, peça ao Copilot:

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

## Publicar e abrir o PR

No painel **Source Control**, revise e confirme as alterações, publique a branch `filtering-vscode` e peça ao Copilot que encontre a issue relacionada e crie o PR.

> [!NOTE]
> Não faça o merge até concluir a revisão.

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
