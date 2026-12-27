---
title: "Lição 6 - Validar funcionalidades com Playwright MCP"
description: "Inspecione ou configure o Playwright MCP no Copilot CLI e use-o para explorar a funcionalidade de filtragem em um navegador."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Escrever código é apenas uma parte do trabalho. O Copilot também pode usar servidores Model Context Protocol (MCP) para acessar ferramentas externas e serviços.

Nesta lição, você vai:

- entender o MCP e como o Copilot CLI o utiliza;
- adicionar o servidor Playwright MCP, caso ele ainda não esteja disponível;
- pedir ao agente que use um navegador para explorar a funcionalidade de filtragem.

## Adicionar o servidor Playwright MCP

1. Digite `/mcp add` no Copilot CLI.
2. Em **name**, informe `playwright`.
3. Confirme o tipo `STDIO`.
4. Em **Command**, informe:

   ```plaintext
   npx -y @playwright/mcp@latest --headless --no-sandbox
   ```

5. Salve a configuração e saia do diálogo MCP.

## Explorar a funcionalidade com Playwright

Use este prompt:

```plaintext
Start the app and use Playwright MCP to check filtering against the issue and our plan. Tell me what works and what doesn't, without making changes. Stop the server you started when you're done.
```

O Copilot iniciará o servidor, navegará pela interface, testará a filtragem e entregará um relatório sem alterar a implementação.

## Resumo e próximos passos

Você configurou o Playwright MCP e o usou para validar a funcionalidade em um navegador real. Em seguida, você combinará essa capacidade com uma skill e um agente especializado de QA.
